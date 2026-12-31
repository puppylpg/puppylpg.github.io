---
title: "Codex SDK 分步入门"
date: 2026-12-31 17:21:05 +0800
categories: [tech]
tags: [codex, codex-sdk, agent, agent-loop, mcp, python, rust, deepseek]
description: "用 Python 写一个查订单的 Agent，从 thread.turn() 追到 Codex 的 Rust 源码，看谁执行工具、写回上下文并再次请求模型，最后对比 Claude Agent SDK 和 Codex SDK 的架构。"
---

> 请查询 DEMO-1001 和 DEMO-1002，分别说明商品、金额和订单状态，并计算两笔订单的合计金额。

打开 [订单助手的 `agent.py`](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L119-L153)，我们只向 Codex 提交了一次问题。

```python
turn = await thread.turn(prompt)

async for event in turn.stream():
    ...
```

两笔订单要查两次，查完还得把结果交给模型。这几件事都发生在 `async for` 里吗？如果停在第一行，先不进入这个循环，订单还会不会查？

我们就沿着 [agent-runtimes 里的订单查询示例](https://github.com/puppylpg/agent-runtimes/tree/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk)，一步步看 Codex SDK 是怎么用的。先从使用者的角度看，再逐渐深入 SDK 内部。

1. **认识 Codex SDK 的基本用法**
2. 初始化 Codex，配置 DeepSeek
3. 创建 Thread，设置角色和权限
4. 注册 MCP 工具
5. 提交问题，接收流式事件
6. 深入源码，看看谁在驱动 Agent Loop

最后再回到上一篇[《Claude Agent SDK 分步入门》](/posts/2026/12/31/claude-agent-sdk-step-by-step/)，[从外到内对比两套 SDK 背后的架构](#compare-with-claude-agent-sdk)。

1. Table of Contents, ordered
{:toc}

示例使用 Python 3.12，[Python SDK 和配套的 Codex 可执行文件](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/uv.lock#L364-L381)都锁定在 `0.172.0`。文中大部分代码是从函数里摘出来的片段，`...` 表示略去的代码，带 `await` 的部分放在 `async def` 里读。想边看边试，可以在示例仓库根目录执行下面几行。

```bash
cd sdks/codex-sdk
uv sync --locked
uv run --locked python main.py --mock_llm
```

这个示例的 `--mock_llm` 只验证配置和本地 MCP 工具。要真正提问，先按[运行说明](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/docs/running.md#配置-deepseek)配置 DeepSeek，再运行 `uv run --locked python main.py`。真实请求会把问题和工具查到的数据发给模型服务，并消耗 API 额度。两笔订单都是虚构的。

第四步开始有几组单独的实验。为了看清每次 HTTP 请求里有什么，我在本机模拟了模型的 Responses API，保留真实的 Codex 和订单服务。这样也能控制模型一次要求查几笔订单。

## 第一步　认识 Codex SDK 的基本用法

先看入口文件里的 [main.py:101](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/main.py#L101)。

```python
answer = asyncio.run(
    run_with_timeout(
        prompt,
        deepseek.model,
        deepseek.responses_base_url,
        codex_bin,
    )
)
```

`main.py` 主要负责解析命令行参数、读取配置和打印结果。真正使用 Codex SDK 的代码在 [agent.py](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L93)。

我们先把配置、异常处理、超时控制和流式事件全部拿掉，看看最简单的 SDK 用法。

### 1.1 最小示例

```python
from openai_codex import AsyncCodex

async def main():
    async with AsyncCodex() as codex:
        thread = await codex.thread_start()
        result = await thread.run("你好，你是谁？")
        print(result.final_response)
```

使用默认模型和认证配置时，核心就这么几行。把这段代码保存成脚本时，在末尾加上 `import asyncio` 和 `asyncio.run(main())` 就可以调用它。也可以对照 [Codex SDK 官方文档](https://developers.openai.com/codex/sdk)。

这里有三个核心概念。

| 概念 | 含义 | 类比你现在使用的 Codex |
|---|---|---|
| `Codex` | 控制 Codex 运行时的客户端 | 打开 Codex |
| `Thread` | 一段拥有上下文的会话 | 新建一个聊天窗口 |
| `Turn` | 用户提交一次问题后，Agent 完成这次任务的整个过程 | 发送一条消息，等待执行完毕 |

### 1.2 Thread 和 Turn 是什么关系？

假设我们在同一个会话里连问三个问题。

```python
async with AsyncCodex() as codex:
    thread = await codex.thread_start()

    # 第一轮
    result = await thread.run("查询 DEMO-1001")

    # 第二轮
    result = await thread.run("它发货了吗？")

    # 第三轮
    result = await thread.run("再帮我查一下 DEMO-1002")
```

这三次提问共享同一个会话上下文。

```text
Codex
 └── Thread
      ├── Turn 1：查询 DEMO-1001
      ├── Turn 2：它发货了吗？
      └── Turn 3：再帮我查一下 DEMO-1002
```

第二轮模型能够知道“它”指的是第一轮查询的订单。这里假设会话已经配置好订单工具，第四步会把这部分代码补齐。

### 1.3 一个 Turn 可以包含多次模型调用

这是理解 Codex SDK 非常关键的地方。

拿项目里的默认问题来试试。

> 请查询 DEMO-1001 和 DEMO-1002，分别说明商品、金额和订单状态，并计算两笔订单的合计金额。

应用层只需要调用一次 `run()`。

```python
result = await thread.run(prompt)
```

把这一个 Turn 展开，里面可能发生这么多事。

```text
Turn 1
 ├── 第一次请求 DeepSeek
 │    └── 模型决定调用两次工具
 ├── 执行 get_order("DEMO-1001")
 │    └── 机械键盘，299 元
 ├── 执行 get_order("DEMO-1002")
 │    └── 无线鼠标，129 元
 ├── 将工具结果加入上下文
 ├── 第二次请求 DeepSeek
 │    └── 模型生成最终回答，合计 428 元
 └── Turn 结束
```

**一次 Turn 可以包含多次 LLM 调用和多次工具调用。**

整个 Agent Loop 由 Codex 运行时负责推进。

### 1.4 为什么我们的代码里没有 `thread.run()`？

回到 [agent.py:120](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L120)，我们把提交问题和读取事件拆开了。

```python
thread = await codex.thread_start(**thread_options(directory, model))

turn = await thread.turn(prompt)

async for event in turn.stream():
    ...
```

因为我们还想观察工具调用过程。

SDK 提供了两种使用方式。

**只关心最终结果**

```python
result = await thread.run(prompt)
print(result.final_response)
```

**还想观察中间过程**

```python
turn = await thread.turn(prompt)

async for event in turn.stream():
    print(event.method)
```

看一下项目锁定的 [`openai-codex==0.172.0` 源码](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L687)，就会发现 `thread.run()` 把这两步封装在了一起。

```python
async def run(self, input):
    turn = await self.turn(input)
    return await turn.run()
```

后面的 `turn.run()` 会自动消费事件流，收集最终结果。

---

第一步先理解这三个对象就够了。

下一步要读的是 [agent.py:100](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L100) 这行代码。

```python
codex = AsyncCodex(
    runtime_config(directory, home, model, base_url, codex_bin)
)
```

这里有个很值得深入的问题。

**我们明明安装的是一个 Python SDK，为什么还需要一个 `codex_bin`？这个 SDK 和我们平时在终端里使用的 Codex 究竟是什么关系？**

## 第二步　初始化 Codex，配置 DeepSeek

把 [`agent.py` 中创建客户端的这一行](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L100) 再展开看看。

```python
codex = AsyncCodex(
    runtime_config(directory, home, model, base_url, codex_bin)
)
```

先把配置提取出来，写成更容易理解的形式。

```python
from openai_codex import AsyncCodex, CodexConfig

config = CodexConfig(...)

async with AsyncCodex(config) as codex:
    ...
```

这里有一个非常重要的设计，理解了它，后面的很多配置就顺理成章了。

### 2.1 Codex SDK 和 Codex CLI 是什么关系？

平时在终端里启动 Codex，只需敲一条命令。

```bash
codex
```

这时屏幕上会出现一个可以交互的界面。

使用 Python SDK 时，SDK 也会启动一个 Codex 进程。这回命令多了几个参数。

```bash
codex app-server --listen stdio://
```

两者的区别可以用下面这张图理解。

```mermaid
flowchart TB
    subgraph A["直接使用 Codex CLI"]
        U[用户] <-->|终端交互| TUI[Codex TUI]
        TUI <--> C1[Codex Core]
    end

    subgraph B["使用 Codex Python SDK"]
        P[你的 Python 应用] <--> SDK[Codex Python SDK]
        SDK <-->|stdio / JSON-RPC| AS[Codex App Server]
        AS <--> C2[Codex Core]
    end

    C1 <--> M1[大模型]
    C2 <--> M2[大模型]
```

Codex Core 是用 Rust 实现的，负责上下文管理、模型调用、工具调度、Agent Loop 等核心逻辑。

**Python SDK 提供了一套以编程方式控制 Codex 的接口。**

原来是你坐在终端前输入问题、观察执行过程，现在换成了你的 Python 程序来做这些事情。

这也解释了为什么一个 Python SDK 会需要一个可执行文件 `codex_bin`。

### 2.2 Python SDK 真的启动了一个子进程吗？

我们直接看 SDK 源码。

[openai_codex/api.py:316](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L316) 中，`AsyncCodex` 的构造函数简化后如下。

```python
class AsyncCodex:

    def __init__(self, config=None):
        self._client = AsyncCodexClient(config=config)
        self._initialized = False

    async def __aenter__(self):
        await self._ensure_initialized()
        return self

    async def __aexit__(self, exc_type, exc, tb):
        await self.close()
```

进入 `async with` 时，`__aenter__()` 会调用 `_ensure_initialized()`。

```python
async def _ensure_initialized(self):
    ...
    await self._client.start()
    payload = await self._client.initialize()
    ...
```

这里有两次 `await`，分别等什么？

1. `start()` 启动 Codex 进程。
2. `initialize()` 与 Codex 进程完成协议握手。

再往下追到 [openai_codex/client.py:242](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/client.py#L242)，就能看到熟悉的 Python 代码了。

```python
args = [str(codex_bin)]

for kv in self.config.config_overrides:
    args.extend(["--config", kv])

args.extend(["app-server", "--listen", "stdio://"])

self._proc = subprocess.Popen(
    args,
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True,
    encoding="utf-8",
    cwd=self.config.cwd,
    env=env,
    bufsize=1,
)
```

确实就是 `subprocess.Popen()`。

SDK 通过标准输入向子进程发送请求，通过标准输出接收响应和事件。双方使用 [JSON-RPC 协议](https://developers.openai.com/codex/app-server/)通信。

我在项目的虚拟环境里实际验证了一下这个过程，使用临时目录和虚构密钥，没有调用模型。

| 执行阶段 | Codex 子进程状态 |
|---|---|
| `codex = AsyncCodex(config)` | 尚未启动 |
| `await codex.__aenter__()` | 已启动并完成握手 |
| `await codex.close()` | 已退出 |

所以正常使用时，直接用 `async with` 管理生命周期就可以了。

项目里手动调用 [`__aenter__()`](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L100-L104)，是为了把启动过程也放进 `try` 里。即使初始化时超时取消，[`finally` 中的清理逻辑](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L154-L162)也会执行。

### 2.3 这个 Codex 可执行文件从哪里来？

看一下项目的 [pyproject.toml](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/pyproject.toml)。

```toml
dependencies = [
    "agent-demo-shared[mcp]",
    "openai-codex==0.172.0",
]
```

我们明明只安装了一个 Codex Python 包。

但是查看 [uv.lock](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/uv.lock#L364)，会发现它有一个传递依赖。

```text
openai-codex                 0.172.0
└── openai-codex-cli-bin     0.172.0
```

后者负责分发编译好的 Codex 可执行文件。

在这个示例的 Python 3.12 虚拟环境里，可以找到这两个目录。

```text
.venv/lib/python3.12/site-packages/
├── openai_codex/
│   ├── api.py
│   ├── async_client.py
│   ├── client.py
│   └── ...
└── codex_cli_bin/
    └── bin/
        └── codex
```

这样做的好处是 SDK 和 Codex 运行时可以保持版本一致。

所以使用 SDK 时，你甚至不需要提前在电脑上安装全局 Codex CLI。

再回头看处理 `CODEX_BIN` 的 [main.py:98](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/main.py#L98)。

```python
codex_bin = os.environ.get("CODEX_BIN", "").strip() or None
```

这是我们这个示例自己提供的扩展能力。

- 不设置 `CODEX_BIN`，使用 SDK 配套的 Codex。
- 设置 `CODEX_BIN`，使用指定路径下的 Codex。

---

### 2.4 CodexConfig 到底配置了什么？

现在回到 [agent.py:35](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L35) 的 `runtime_config()`。

先只保留最外层的四个参数。

```python
config = CodexConfig(
    codex_bin=codex_bin,
    cwd=directory,
    env={"CODEX_HOME": home},
    config_overrides=(
        ...
    ),
)
```

结合前面看到的 `subprocess.Popen()`，这几个参数就非常容易理解了。

| 参数 | 作用 |
|---|---|
| `codex_bin` | 启动哪个可执行文件 |
| `cwd` | 子进程在哪个工作目录运行 |
| `env` | 子进程额外设置或覆盖哪些环境变量 |
| `config_overrides` | 启动 Codex 时传入哪些配置 |

其中有两个目录值得单独说一下。

```python
with (
    TemporaryDirectory(prefix="order-workspace-") as directory,
    TemporaryDirectory(prefix="order-codex-home-") as home,
):
    ...
```

为什么要创建两个临时目录？

| 目录 | 用途 | 对应平时使用 Codex 的场景 |
|---|---|---|
| `directory` | 工作目录 | 你打开的代码仓库 |
| `home` | Codex 自身的配置和数据目录 | `~/.codex/` |

我们希望这个订单助手拥有一个干净的运行环境，避免个人的 Codex 配置、MCP 服务、项目指令等影响实验结果。

因此把这两个目录都临时创建出来，用完销毁。

### 2.5 如何让 Codex 使用 DeepSeek？

这是 `config_overrides` 中最核心的部分。

```python
PROVIDER = "deepseek_demo"
prefix = f"model_providers.{PROVIDER}"

config_overrides=(
    f'model_provider="{PROVIDER}"',
    f'model={json.dumps(model)}',

    f'{prefix}.name="DeepSeek"',
    f'{prefix}.base_url={json.dumps(base_url)}',
    f'{prefix}.wire_api="responses"',
    f'{prefix}.env_key="DEEPSEEK_API_KEY"',
    f'{prefix}.requires_openai_auth=false',
    f'{prefix}.supports_websockets=false',
)
```

这一堆字符串看起来有点乱，我们把它还原成等价的 TOML 配置就清楚了。

```toml
model_provider = "deepseek_demo"
model = "deepseek-flash"

[model_providers.deepseek_demo]
name = "DeepSeek"
base_url = "https://api.deepseek.com"
wire_api = "responses"
env_key = "DEEPSEEK_API_KEY"
requires_openai_auth = false
supports_websockets = false
```

其实就是在给 Codex 配置一个自定义的模型供应商。

如果你平时使用 Codex CLI，也可以在 `config.toml` 中配置类似的内容。

这里我们通过 SDK 在启动时动态传入。

再看一遍 SDK 拼接参数的两行代码。

```python
for kv in self.config.config_overrides:
    args.extend(["--config", kv])
```

把模型名和地址代进去，省略几个无关参数，就能看清它实际启动了什么。

```bash
codex \
  --config 'model_provider="deepseek_demo"' \
  --config 'model="deepseek-flash"' \
  --config 'model_providers.deepseek_demo.name="DeepSeek"' \
  --config 'model_providers.deepseek_demo.base_url="https://api.deepseek.com"' \
  --config 'model_providers.deepseek_demo.wire_api="responses"' \
  --config 'model_providers.deepseek_demo.env_key="DEEPSEEK_API_KEY"' \
  ... \
  app-server --listen stdio://
```

其中有两个配置尤其重要。

#### `wire_api` 决定使用什么模型协议

```toml
wire_api = "responses"
```

它告诉 Codex 使用 OpenAI Responses API 协议与模型交互。

按这个示例的配置，Codex 会向下面的地址发请求。

```http
POST https://api.deepseek.com/responses
```

这里要区分两段完全不同的通信。

```mermaid
flowchart LR
    A[Python SDK] <-->|JSON-RPC<br/>本机 stdio| B[Codex App Server]
    B <-->|Responses API<br/>HTTPS| C[DeepSeek]
```

- Python SDK 和 Codex 之间使用 JSON-RPC。
- Codex 和 DeepSeek 之间使用 Responses API。

真正向 DeepSeek 发起 HTTP 请求的是 Codex 子进程。

#### `env_key` 决定从哪里读取密钥

```toml
env_key = "DEEPSEEK_API_KEY"
```

再看看 [main.py:101](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/main.py#L101) 传给 `run_with_timeout()` 的参数。

```python
run_with_timeout(
    prompt,
    deepseek.model,
    deepseek.responses_base_url,
    codex_bin,
)
```

我们传了模型名称、模型地址，却没有传 `deepseek.api_key`。

那 Codex 怎么拿到 API Key 的？

答案就在 SDK 启动子进程的代码里，见 [client.py:258](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/client.py#L258)。

```python
env = os.environ.copy()

if self.config.env:
    env.update(self.config.env)
```

子进程继承了 Python 进程的环境变量。

```text
终端
  export DEEPSEEK_API_KEY=***
    │
    │ 继承环境变量
    ▼
Python 进程
    │
    │ 继承环境变量，额外覆盖 CODEX_HOME
    ▼
Codex 子进程
    │
    │ 根据 env_key 读取 DEEPSEEK_API_KEY
    ▼
DeepSeek API
```

所以只需要告诉 Codex 去哪个环境变量里取密钥即可，密钥值也不会出现在启动命令中。[官方配置参考](https://developers.openai.com/codex/config-reference/)

### 2.6 剩下的配置是干什么的？

```python
'project_doc_max_bytes=0',
'web_search="disabled"',
'features.shell_tool=false',
'features.hooks=false',
'features.goals=false',
'features.view_image=false',
'features.apps=false',
'features.plugins=false',
'features.multi_agent=false',
'features.memories=false',
'skills.include_instructions=false',
'skills.bundled.enabled=false',
```

这些配置是为了关闭本次实验用不到的能力。

Codex 本身具备很多面向编程任务的功能，例如执行 Shell 命令、读取项目指令、使用 Skills、调用子 Agent 等。

但我们现在要构建的是一个订单查询助手，只需要让它使用我们提供的 `get_order` 工具。

因此尽量减少这些额外能力的干扰。

---

### 2.7 完成握手后，模型收到问题了吗？

我们已经执行到了 `async with` 里面。

```python
config = CodexConfig(...)

async with AsyncCodex(config) as codex:
    # 我们现在走到了这里
    ...
```

顺着这张图看，哪些连接已经建立了？

```mermaid
flowchart LR
    subgraph P["Python 进程"]
        A[订单助手] --> B[AsyncCodex]
    end

    subgraph C["Codex 子进程"]
        D[App Server] --> E[Codex Core]
        E --> F[DeepSeek Provider 配置]
    end

    B <-->|已经完成握手| D
    F -.->|尚未请求| G[DeepSeek]
```

我们已经启动了一个独立的 Codex 运行时，配置好了模型供应商，并建立了通信连接。

但此时还没有创建会话、提交问题，也没有调用大模型。

接下来要读的是 [agent.py:120](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L120)。

```python
thread = await codex.thread_start(
    **thread_options(directory, model)
)
```

这里又有一个很有意思的问题。

**既然我们已经通过 `CodexConfig` 配置了工作目录、模型和模型供应商，为什么创建 Thread 的时候还要再配置一遍？**

这就涉及 Codex 的进程级配置和会话级配置了。

## 第三步　创建 Thread，设置角色和权限

上一步，我们已经启动了一个 Codex 进程，并且配置好了 DeepSeek。

现在来看 [agent.py:120](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L120)。

```python
thread = await codex.thread_start(
    **thread_options(directory, model)
)
```

把 [thread_options()](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L78) 展开之后，完整的调用如下。

```python
thread = await codex.thread_start(
    cwd=directory,
    model=model,
    model_provider="deepseek_demo",
    developer_instructions=SCENARIO["systemPrompt"],
    sandbox=Sandbox.read_only,
    approval_mode=ApprovalMode.deny_all,
    ephemeral=True,
    config=thread_config(),
)
```

这几个参数我们挨个来看。

### 3.1 为什么需要再次配置模型和工作目录？

上一节我们已经配置过了。

```python
config = CodexConfig(
    cwd=directory,
    config_overrides=(
        'model_provider="deepseek_demo"',
        'model="deepseek-flash"',
        ...
    ),
)
```

这里为什么又配置了一遍？

```python
thread = await codex.thread_start(
    cwd=directory,
    model="deepseek-flash",
    model_provider="deepseek_demo",
    # 省略其他会话参数
)
```

原因在于，**一个 Codex 进程可以同时管理多个 Thread，每个 Thread 可以拥有自己的配置。**

比如，我们可以在同一个进程中创建三个助手。

```python
async with AsyncCodex(config) as codex:

    order_thread = await codex.thread_start(
        developer_instructions="你是一个订单查询助手",
        sandbox=Sandbox.read_only,
    )

    coding_thread = await codex.thread_start(
        developer_instructions="你是一个 Python 编程助手",
        sandbox=Sandbox.workspace_write,
    )

    translation_thread = await codex.thread_start(
        developer_instructions="你是一个翻译助手",
        sandbox=Sandbox.read_only,
    )
```

对应的结构如下。

```mermaid
flowchart TD
    C["Codex App Server<br/>默认模型、模型供应商、工作目录"]

    C --> T1["Thread 1<br/>订单查询助手<br/>只读权限"]
    C --> T2["Thread 2<br/>编程助手<br/>工作区读写权限"]
    C --> T3["Thread 3<br/>翻译助手<br/>只读权限"]

    T1 --> A1[Turn 1]
    T1 --> A2[Turn 2]
    T2 --> B1[Turn 1]
    T3 --> D1[Turn 1]
    T3 --> D2[Turn 2]
```

这些 Thread 共享同一个 Codex 进程，各自维护独立的对话上下文。

因此 SDK 提供了不同层级的配置能力。

| 配置层级 | 配置入口 | 作用范围 |
|---|---|---|
| 进程级 | `CodexConfig()` | Codex 进程及其默认配置 |
| 会话级 | `codex.thread_start()` | 当前会话 |
| 单轮级 | `thread.turn()` | 当前轮次可单独指定的参数 |

例如，`model` 在这三个层级都可以指定。

#### 那我们这个例子里重复配置有必要吗？

我用项目锁定的 `0.172.0` 版本做了一次实际验证，在同一个 Codex 进程里连续创建了四个 Thread。

| Thread | 创建时传入的参数 | 实际生效的模型 | 实际生效的供应商 |
|---|---|---|---|
| 1 | 与进程配置相同 | deepseek-flash | deepseek_demo |
| 2 | 省略三个参数 | deepseek-flash | deepseek_demo |
| 3 | 指定其他模型、供应商和目录 | test-model | other_demo |
| 4 | 再次省略三个参数 | deepseek-flash | deepseek_demo |

工作目录也表现出相同的继承和覆盖行为。实验使用了虚构的模型服务配置，只创建会话，没有调用大模型。

所以，在我们这个示例里，**这三个参数确实可以省略**。

```python
thread = await codex.thread_start(
    developer_instructions=SCENARIO["systemPrompt"],
    sandbox=Sandbox.read_only,
    approval_mode=ApprovalMode.deny_all,
    ephemeral=True,
    config=thread_config(),
)
```

当前代码显式指定了它们，并且 [main.py:43](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/main.py#L43) 的离线检查也会验证两层模型配置是否一致。

### 3.2 `developer_instructions`　设置 Agent 的角色

```python
developer_instructions=SCENARIO["systemPrompt"]
```

打开我们共享的 [scenario.json](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/shared/scenario.json)，就能看到这段提示词。

> 你是一个用于演示 Agent SDK 的订单查询助手，请用中文回答。涉及订单事实时，必须先调用 get_order 工具，并且只根据工具结果回答。所有订单均为虚构的演示数据。金额单位为分，展示时换算为元。订单不存在时明确告知；缺少订单号时请用户补充。不要编造物流等未提供的信息。

这就是我们给 Agent 设置的业务行为规范。

把这段话拆开看，每一句都有具体的作用。

| 内容 | 作用 |
|---|---|
| 订单查询助手 | 角色定义 |
| 请用中文回答 | 输出要求 |
| 必须先调用 get_order | 工具使用要求 |
| 只根据工具结果回答 | 信息来源约束 |
| 金额单位为分，展示时换算为元 | 业务规则 |
| 不存在时明确告知 | 异常处理 |

这里有一个细节。

我们的共享配置中，字段名叫 `systemPrompt`，而 Codex SDK 接收它的参数叫 `developer_instructions`。

这是因为 Codex 本身已经有一套基础指令，用来定义 Codex 如何工作、如何使用工具等。应用开发者可以通过 `developer_instructions` 补充自己的业务要求。

把模型看到的几层指令和问题放在一起，就容易理解了。

```text
Codex 基础指令
    你是 Codex……
    如何执行任务、如何使用工具……

Developer Instructions
    你是一个订单查询助手……
    必须先调用 get_order……

User Message
    请查询 DEMO-1001 和 DEMO-1002……
```

这样，同一个 Codex 运行时就可以承担不同的业务角色。

另外，提示词中的“必须先调用 `get_order` 工具”属于对模型的行为要求。要从程序层面严格保证调用过工具，还需要检查执行事件或增加业务校验。

### 3.3 `sandbox`　设置执行权限

```python
sandbox=Sandbox.read_only
```

Codex 原本是一个编程 Agent，具有执行命令、修改文件等能力。

所以它需要提供一种机制，限制 Agent 能够操作哪些资源。

我们看一下 SDK 的 [_sandbox.py](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/_sandbox.py)。

```python
class Sandbox(str, Enum):
    read_only = "read-only"
    workspace_write = "workspace-write"
    full_access = "full-access"
```

当前版本提供了三种预设。

| 模式 | 文件系统权限 | 典型场景 |
|---|---|---|
| `read_only` | 允许读取，限制写入 | 代码分析、知识问答 |
| `workspace_write` | 允许在工作区等指定目录写入 | 编程、修改代码 |
| `full_access` | 解除文件系统沙箱限制 | 需要完整访问权限的任务 |

我们的订单助手只需要查询订单，选择只读权限即可。

这里需要特别注意一点。

**Codex 的沙箱权限与 MCP 工具自身的执行权限是两个不同的问题。**

假设我们有一个 MCP 服务，里面提供了两个工具。

```python
get_order(order_id)
delete_order(order_id)
```

假设我们给 Codex 设置了只读沙箱。

```python
sandbox=Sandbox.read_only
```

仅凭这一项设置，无法保证 MCP 服务没有删除数据库订单的能力。MCP 服务是独立进程，拥有自己的执行环境、数据库连接和访问权限。

所以我们的示例还限制了订单服务对 Codex 开放的工具。

```python
{"enabled_tools": ["get_order"]}
```

这里的列表只包含查询工具。

下一步讲 MCP 的时候，我们再展开这个问题。

### 3.4 `approval_mode`　设置审批策略

```python
approval_mode=ApprovalMode.deny_all
```

这个名字很容易让人产生疑问。

既然都 `deny_all` 了，为什么还能调用 `get_order`？

我们看 SDK 的 [_approval_mode.py](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/_approval_mode.py)。

```python
class ApprovalMode(str, Enum):
    deny_all = "deny_all"
    auto_review = "auto_review"
```

当前版本支持两种模式。

| 模式 | 含义 |
|---|---|
| `deny_all` | 拒绝需要额外审批的操作 |
| `auto_review` | 将需要审批的操作交给自动审核机制 |

看看选择 `deny_all` 时 SDK 发给 Codex 的协议字段。

```json
{
  "approvalPolicy": "never"
}
```

把审批判断画成流程图，就容易理解了。

```mermaid
flowchart TD
    A[Agent 请求执行操作] --> B{是否需要额外审批}
    B -->|否| C[执行操作]
    B -->|是| D{审批模式}
    D -->|deny_all| E[拒绝执行]
    D -->|auto_review| F[自动审核]
    F -->|通过| C
    F -->|拒绝| E
```

再来看我们的 [shared/order_mcp.py:18](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/shared/order_mcp.py#L18)。

```python
@server.tool(
    description=orders.get_order.__doc__,
    annotations=ToolAnnotations(
        readOnlyHint=True,
        destructiveHint=False,
        openWorldHint=False,
    ),
)
def get_order(orderId: str) -> CallToolResult:
    ...
```

我们在注册 MCP 工具时，明确声明了它是一个只读、无破坏性的工具。

在本例使用的默认 MCP 工具审批规则下，Codex 可以根据这些声明判断该工具无需额外审批。对应的判断逻辑可以在 [Codex Rust 源码](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/mcp_tool_call.rs#L2893-L2920) 中看到。

因此，即使配置了 `deny_all`，依然可以正常查询订单。

当然，`readOnlyHint` 是工具提供者给出的声明，实际的只读约束仍然需要工具服务自身保证。

### 3.5 `ephemeral`　是否持久化会话

```python
ephemeral=True
```

`ephemeral` 的意思是短暂的、临时的。

平时我们使用 Codex，关闭客户端后，还可以打开之前的聊天记录，继续之前的任务。

这是因为 Codex 支持持久化 Thread。

SDK 也提供了相应的接口。

```python
# 创建会话并完成一次提问
thread = await codex.thread_start(ephemeral=False)
await thread.run("你好")

# 记录会话 ID
thread_id = thread.id
```

保存好 ID 之后，只要能访问同一份持久化记录，就可以通过 [`thread_resume()`](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L466) 恢复会话。

```python
thread = await codex.thread_resume(thread_id)
```

我们的订单助手每次运行只完成一次独立任务，可以把会话设为临时会话。

```python
ephemeral=True
```

这样 Codex 会在内存中维护当前会话，无需把它保存为可恢复的历史会话。这个例子还把 `CODEX_HOME` 放进了临时目录。要跨进程恢复会话，除了打开持久化，还得让两次启动都使用同一个保留下来的 `CODEX_HOME`。

注意，**临时会话依然支持多轮对话**。

```python
thread = await codex.thread_start(ephemeral=True)

await thread.run("查询 DEMO-1001")
await thread.run("它多少钱？")
await thread.run("它发货了吗？")
```

只要这个 Thread 仍然存在，前面的上下文就可以继续使用。

### 3.6 `thread_start()` 底层究竟做了什么？

配置看完了，我们再回到 SDK 的实现。

[api.py:393](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L393) 中的逻辑简化后如下。

```python
async def thread_start(self, *, model=None, model_provider=None, cwd=None,
                       developer_instructions=None, ephemeral=None, config=None,
                       sandbox=None, **other_options) -> AsyncThread:
    await self._ensure_initialized()

    params = ThreadStartParams(
        model=model,
        model_provider=model_provider,
        cwd=cwd,
        developer_instructions=developer_instructions,
        sandbox=_sandbox_mode(sandbox),
        ephemeral=ephemeral,
        config=config,
        # 省略权限等其他参数
    )

    started = await self._client.thread_start(params)

    return AsyncThread(self, started.thread.id)
```

继续追到 [client.py:478](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/client.py#L478)。

```python
def thread_start(self, params):
    return self.request(
        "thread/start",
        _params_dict(params),
        response_model=ThreadStartResponse,
    )
```

这里就用到了上一节讲的 JSON-RPC。

Python SDK 将创建会话的请求发送给 Codex App Server。简化后的请求如下。

```json
{
  "id": 1,
  "method": "thread/start",
  "params": {
    "model": "deepseek-flash",
    "modelProvider": "deepseek_demo",
    "cwd": "/tmp/order-workspace-xxx",
    "developerInstructions": "你是一个订单查询助手……",
    "sandbox": "read-only",
    "approvalPolicy": "never",
    "ephemeral": true,
    "config": {
      "mcp_servers": {
        "orders": {}
      }
    }
  }
}
```

Codex App Server 创建会话后，返回一份响应。这里同样省略部分字段。

```json
{
  "id": 1,
  "result": {
    "thread": {
      "id": "thread-xxx",
      "ephemeral": true,
      "turns": []
    },
    "model": "deepseek-flash",
    "modelProvider": "deepseek_demo"
  }
}
```

接下来，SDK 只取出了这份响应里的会话 ID。

```python
return AsyncThread(self, started.thread.id)
```

这个地方非常有意思。

我们再看一下 [AsyncThread 的定义](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L680)。

```python
@dataclass
class AsyncThread:
    _codex: AsyncCodex
    id: str
```

整个对象只有两个成员变量。

一个是 Codex 客户端，一个是会话 ID。

**那对话历史、系统提示词、工具配置、模型上下文都存在哪里？**

答案是 Codex 子进程里。

```mermaid
flowchart LR
    subgraph P["Python 进程"]
        SDK[AsyncCodex]
        T["AsyncThread<br/>_codex<br/>id"]
        T --> SDK
    end

    subgraph R["Codex 子进程"]
        AS[App Server]
        TM[Thread Manager]
        AS --> TM
        TM --> S["会话实例<br/>模型配置<br/>开发者指令<br/>权限配置<br/>工具配置<br/>对话上下文"]
    end

    SDK <-->|JSON-RPC| AS
```

Python 中的 `AsyncThread` 实际上是一个会话句柄。后续操作时，SDK 将会话 ID 发送给 Codex，由 Codex 找到对应的会话并执行操作。

手写 Agent 时我们经常要维护一个 `messages` 列表。

```python
messages = []

messages.append({"role": "user", "content": "..."})
messages.append({"role": "assistant", "content": "..."})
messages.append({"role": "tool", "content": "..."})
```

这些上下文管理工作已经由 Codex 接管了。

---

### 3.7 回头看这个 Thread 里有什么

```python
async with AsyncCodex(config) as codex:

    thread = await codex.thread_start(
        cwd=directory,
        model=model,
        model_provider="deepseek_demo",
        developer_instructions=SCENARIO["systemPrompt"],
        sandbox=Sandbox.read_only,
        approval_mode=ApprovalMode.deny_all,
        ephemeral=True,
        config=thread_config(),
    )

    # 我们现在走到了这里
```

我们顺着代码做了六件事。

- 启动 Codex 运行时。
- 配置 DeepSeek 模型。
- 创建独立的会话。
- 设置订单助手的角色和行为规范。
- 设置沙箱和审批策略。
- 设置会话生命周期。

还剩下最后一个参数没有展开。

```python
config=thread_config()
```

**我们写了一个普普通通的 Python 函数 `get_order()`，怎么才能让另一个进程里的 Codex 知道这个函数的存在、理解它的用途，并且在需要的时候调用它？**

这就是第四步要讲的 MCP 工具注册与调用机制。

## 第四步　注册 MCP 工具

我们继续看 [agent.py:89](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L89) 中最后一个还没讲的参数。

```python
thread = await codex.thread_start(
    # 省略其他会话参数
    config=thread_config(),
)
```

我们最终想实现的事情很简单，就是让 Agent 能够调用 [shared/orders.py](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/shared/orders.py#L53) 中的这个 Python 函数。

```python
def get_order(orderId: str) -> dict:
    """根据订单号（如 DEMO-1001）查询演示订单的商品、数量、金额和状态，金额单位为分。"""
    return lookup_order(orderId, ORDERS)
```

但这里有一个问题。

### 4.1 为什么需要 MCP？

如果我们自己用 Python 实现一个 Agent Loop，那么调用工具非常简单。

```python
from shared.orders import get_order

tools = {
    "get_order": get_order,
}

# 假设模型返回了工具调用请求
tool_name = "get_order"
arguments = {"orderId": "DEMO-1001"}

# 直接调用 Python 函数
result = tools[tool_name](**arguments)
```

因为 Agent Loop 和工具函数都在同一个 Python 进程中。

但上一节我们已经知道，Codex 的 Agent Loop 是在另一个 Rust 进程中运行的。

```mermaid
flowchart LR
    subgraph P["Python 进程"]
        A[main.py]
        B[Codex SDK]
        C["get_order()"]
        A --> B
    end

    subgraph R["Rust 进程"]
        D[Codex App Server]
        E[Agent Loop]
        D --> E
    end

    B <-->|JSON-RPC| D
    E -.->|如何调用？| C
```

Rust 进程无法直接访问 Python 进程内存中的函数对象。

因此需要一种跨进程的工具调用机制。

MCP（Model Context Protocol）把下面几个问题的处理方式统一起来了。

- 如何发现对方提供了哪些工具？
- 如何知道每个工具的用途和参数？
- 如何指定工具名称和参数发起调用？
- 如何获取工具执行结果？

我们的项目使用 MCP 将订单工具包装成一个独立的服务，供 Codex 调用。

最终就形成了三个进程。

```mermaid
flowchart LR
    subgraph P1["进程一 · Python"]
        A[main.py]
        B[Codex SDK]
        A --> B
    end

    subgraph P2["进程二 · Rust"]
        C[Codex App Server]
        D[Codex Core]
        E[MCP Client]
        C --> D
        D --> E
    end

    subgraph P3["进程三 · Python"]
        F[FastMCP Server]
        G["get_order()"]
        H[(orders.json)]
        F --> G
        G --> H
    end

    B <-->|stdio<br/>App Server 协议| C
    E <-->|stdio<br/>MCP 协议| F
    D <-->|Responses API| M[DeepSeek]
```

注意这里的两个 Python 进程。

- 第一个 Python 进程负责使用 SDK 控制 Codex。
- 第二个 Python 进程负责提供订单查询服务。

而 Codex 在这两段通信中扮演了不同的角色。

| 通信 | Client | Server |
|---|---|---|
| App Server 协议 | Python SDK | Codex |
| MCP 协议 | Codex | Python 订单服务 |

这也是理解整个架构的关键。

### 4.2 如何将 Python 函数包装成 MCP 工具？

打开 [shared/order_mcp.py](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/shared/order_mcp.py)。

这个文件很短，我们从头开始看。

#### 第一步，创建 MCP Server

```python
from mcp.server.fastmcp import FastMCP

server = FastMCP("orders", log_level="ERROR")
```

创建一个名叫 `orders` 的 MCP 服务。

`FastMCP` 封装了 MCP 协议的底层实现。我们只需要关心提供什么工具。

#### 第二步，注册工具

```python
@server.tool(
    description=orders.get_order.__doc__,
    annotations=ToolAnnotations(
        readOnlyHint=True,
        destructiveHint=False,
        openWorldHint=False,
    ),
)
def get_order(orderId: str) -> CallToolResult:
    result = orders.get_order(orderId)

    return CallToolResult(
        isError="error" in result,
        content=[
            TextContent(
                type="text",
                text=json.dumps(result, ensure_ascii=False),
            )
        ],
    )
```

先忽略返回值的包装，核心代码其实只有几行。

```python
@server.tool()
def get_order(orderId: str):
    return orders.get_order(orderId)
```

这个 `@server.tool()` 装饰器会将函数注册为 MCP 工具。

FastMCP 可以利用 Python 函数的信息，自动生成工具定义。

| Python 中的信息 | MCP 工具定义 |
|---|---|
| 函数名 `get_order` | `name` |
| 函数文档字符串 | `description` |
| 参数名 `orderId` | 参数名称 |
| 类型注解 `str` | 参数类型 `string` |
| 没有默认值 | 必填参数 |

我们这里显式复用了原始业务函数的文档字符串。

```python
description=orders.get_order.__doc__
```

这样工具描述只需要维护一份。

#### 第三步，启动服务

```python
if __name__ == "__main__":
    server.run(transport="stdio")
```

这里指定了 `stdio` 作为通信方式。

选择 `stdio` 后，MCP Server 就按下面的方式收发消息。

- 从标准输入 `stdin` 读取请求。
- 向标准输出 `stdout` 写入响应。
- 把调试日志写到标准错误 `stderr`。

不需要监听 HTTP 端口，也不需要部署一个 Web 服务。

这也是为什么 [order_mcp.py](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/shared/order_mcp.py#L3) 文件开头专门提醒，调试日志要写到标准错误。随意使用 `print()` 输出到标准输出，可能会破坏协议消息。

### 4.3 如何告诉 Codex 我们有一个 MCP 服务？

现在回到 [agent.py:20](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L20)。

```python
def thread_config() -> dict:
    orders = {
        "command": sys.executable,
        "args": ["-m", "shared.order_mcp"],
        "enabled": True,
        "enabled_tools": ["get_order"],
        "required": True,
    }

    return {
        "mcp_servers": {
            "orders": orders
        }
    }
```

这段代码告诉 Codex 如何启动和使用订单服务。

| 参数 | 含义 |
|---|---|
| `command` | 启动 MCP 服务的可执行文件 |
| `args` | 启动参数 |
| `enabled` | 启用这个 MCP 服务 |
| `enabled_tools` | 允许使用的工具白名单 |
| `required` | 要求这个服务启动成功，否则会话初始化失败 |

其中最重要的是前两个参数。

```python
{
    "command": sys.executable,
    "args": ["-m", "shared.order_mcp"],
}
```

`sys.executable` 指向当前 Python 解释器的绝对路径。

假设示例仓库位于 `/path/to/agent-runtimes`，把解释器和参数拼在一起就得到了这条命令。

```bash
/path/to/agent-runtimes/sdks/codex-sdk/.venv/bin/python \
    -m shared.order_mcp
```

为什么不直接写 `"command": "python"`？

因为我们需要确保启动 MCP 服务时使用的是当前项目的虚拟环境，其中安装了 `mcp` 依赖和 `shared` 包。

另外，这里有一个容易忽略的细节。

```python
{"enabled_tools": ["get_order"]}
```

这个参数的作用是过滤工具列表。它本身没有提供工具的描述、参数定义和执行代码。

那 Codex 是怎么知道这些信息的？

### 4.4 Codex 如何发现工具？

这就涉及 MCP 协议的工具发现机制了。

我在订单 MCP 服务前加了一层临时的消息观察程序，记录了执行 `thread_start()` 时的通信过程。

我依次观察到了三条消息。

```text
initialize
notifications/initialized
tools/list
```

这三条消息都发生在创建会话的过程中。

```python
thread = await codex.thread_start(
    **thread_options(directory, model)
)
```

把它们放回启动过程里看。

```mermaid
sequenceDiagram
    participant P as Python SDK
    participant C as Codex
    participant S as 订单 MCP Server

    P->>C: thread/start，包含 MCP 配置
    C->>S: 启动 python -m shared.order_mcp

    C->>S: initialize
    S-->>C: 协议版本和服务能力
    C->>S: notifications/initialized

    C->>S: tools/list
    S-->>C: get_order 工具定义

    C-->>P: 返回 Thread
```

其中最值得关注的是 `tools/list`。

Codex 发送一条请求，询问 MCP Server 提供了哪些工具。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list"
}
```

下面是我实际从订单 MCP 服务读取到的工具定义，省略了部分辅助字段。

```json
{
  "tools": [
    {
      "name": "get_order",
      "description": "根据订单号（如 DEMO-1001）查询演示订单的商品、数量、金额和状态，金额单位为分。",
      "inputSchema": {
        "type": "object",
        "properties": {
          "orderId": {
            "type": "string"
          }
        },
        "required": ["orderId"]
      },
      "annotations": {
        "readOnlyHint": true,
        "destructiveHint": false,
        "openWorldHint": false
      }
    }
  ]
}
```

是不是非常眼熟？

这和我们平时使用大模型 Function Calling 时定义的工具 Schema 非常相似。

读完这份工具定义，Codex 就拿到了四项信息。

- 有一个名叫 `get_order` 的工具。
- 它可以根据订单号查询订单。
- 它需要一个字符串类型的 `orderId` 参数。
- 它声明自己是一个只读工具。

整个过程还没有向 DeepSeek 提交用户问题。

[Codex MCP 配置文档](https://developers.openai.com/codex/mcp/)和 [MCP Tools 协议规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)中都有相应的定义。

### 4.5 大模型是怎么知道这些工具的？

现在 Codex 知道了工具的存在。

但最终决定是否调用工具的是大模型，所以 Codex 还需要将工具定义传递给 DeepSeek。

这里我额外做了一个实验。

我在本地启动了一个模拟 DeepSeek Responses API 的服务，让项目中真实的 Codex 运行时连接它，从而可以观察 Codex 实际发出的 HTTP 请求。

实验使用的 Python SDK、Codex 子进程和订单 MCP 服务都是真实的，只有模型响应是模拟的。

接下来向这个会话提交一次问题。

```python
turn = await thread.turn(prompt)
```

Codex 向模型发出的第一次请求中，`tools` 字段实际包含了下面的内容。

```json
{
  "tools": [
    {
      "type": "namespace",
      "name": "mcp__orders",
      "description": "Tools in the mcp__orders namespace.",
      "tools": [
        {
          "type": "function",
          "name": "get_order",
          "description": "根据订单号（如 DEMO-1001）查询演示订单的商品、数量、金额和状态，金额单位为分。",
          "strict": false,
          "parameters": {
            "type": "object",
            "properties": {
              "orderId": {
                "type": "string"
              }
            },
            "required": ["orderId"]
          }
        }
      ]
    }
  ]
}
```

对比上一节 MCP Server 返回的工具定义，可以看到 Codex 做了一次协议转换。

| MCP 工具定义 | Responses API 工具定义 |
|---|---|
| 服务名 `orders` | 命名空间 `mcp__orders` |
| `name` | `name` |
| `description` | `description` |
| `inputSchema` | `parameters` |
| `annotations` | 供 Codex 判断审批等行为使用 |

这里还出现了一个 `namespace`，即命名空间。

假设我们同时注册了两个 MCP 服务，而且恰好都提供了 `get_order` 工具。

```text
mcp__orders
    └── get_order

mcp__refunds
    └── get_order
```

通过命名空间，Codex 就能够区分模型想要调用哪个服务的工具。

这也解释了[项目 README](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/README.md#L15) 中为什么专门提到，自建模型网关需要兼容 Responses API 的 `namespace` 功能。

**大模型只需要理解工具定义和 Function Calling 协议。如何启动 MCP 服务、如何与 MCP 服务通信，都是 Codex 负责的。**

### 4.6 大模型决定调用工具之后，发生了什么？

假设模型返回了下面的工具调用请求。

```json
{
  "type": "function_call",
  "namespace": "mcp__orders",
  "name": "get_order",
  "arguments": "{\"orderId\":\"DEMO-1001\"}",
  "call_id": "call_0"
}
```

Codex 就可以根据命名空间找到对应的 MCP Server，然后发送一条 MCP `tools/call` 请求。

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_order",
    "arguments": {
      "orderId": "DEMO-1001"
    }
  }
}
```

FastMCP 收到请求后，找到之前注册的 Python 函数并执行。

```python
get_order(orderId="DEMO-1001")
```

最终调用到我们的业务代码，查询 [orders.json](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/shared/orders.json)。

返回的数据如下。

```json
{
  "orderId": "DEMO-1001",
  "product": "机械键盘",
  "quantity": 1,
  "totalAmountCents": 29900,
  "currency": "CNY",
  "status": "待发货",
  "isDemo": true
}
```

订单 MCP Server 将结果包装成 `CallToolResult` 返回给 Codex，Codex 再将结果转换成 Responses API 的 `function_call_output`，交给模型。

完整流程如下。

```mermaid
sequenceDiagram
    participant P as Python SDK
    participant C as Codex
    participant M as DeepSeek
    participant S as MCP Server
    participant F as get_order 函数

    P->>C: turn/start，提交用户问题

    C->>M: 用户问题 + 工具定义
    M-->>C: function_call，查询 DEMO-1001

    C->>S: tools/call
    S->>F: get_order("DEMO-1001")
    F-->>S: 订单数据
    S-->>C: CallToolResult

    C->>M: function_call_output，携带查询结果
    M-->>C: 最终回答

    C-->>P: 回答和执行事件
```

回头看图的最左边，Python 主程序做了什么？

**这次问答中，Python 主程序从始至终都没有亲自调用 `get_order()`。**

它只负责把 MCP 服务的启动方式告诉 Codex。工具发现、工具选择、工具执行、结果回填分别由 Codex、模型和 MCP 服务协作完成。

### 4.7 回头看 `main.py` 中的 `check_mcp()`

现在再看入口文件中的 [main.py:54](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/main.py#L54)，应该就很好理解了。

```python
async def check_mcp(server: dict, cwd: str) -> int:
    from mcp import ClientSession, StdioServerParameters
    from mcp.client.stdio import stdio_client

    params = StdioServerParameters(
        command=server["command"],
        args=server["args"],
        cwd=cwd,
    )

    async with stdio_client(params) as (read, write):
        async with ClientSession(read, write) as session:

            await session.initialize()

            catalog = await session.list_tools()

            result = await session.call_tool(
                "get_order",
                {"orderId": "DEMO-1001"},
            )
```

这里摘出了检查过程中的一次成功调用，省略了断言、错误分支和合计。它手动模拟了 Codex 作为 MCP Client 时所做的事情。

| Python MCP SDK 调用 | 底层 MCP 协议 |
|---|---|
| `stdio_client(params)` | 启动子进程，建立通信管道 |
| `session.initialize()` | `initialize` 和 `notifications/initialized` |
| `session.list_tools()` | `tools/list` |
| `session.call_tool()` | `tools/call` |

再看入口处的离线检查命令。

```bash
uv run main.py --mock_llm
```

和正常运行相比，离线检查缩短了调用路径。

```mermaid
flowchart LR
    subgraph A["正常运行"]
        direction LR
        P1[Python 应用] --> C[Codex]
        C <-->|MCP| S1[订单服务]
        C <--> M[DeepSeek]
    end

    subgraph B["--mock_llm 离线检查"]
        direction LR
        P2[Python 应用] --> MC[MCP ClientSession]
        MC <-->|MCP| S2[订单服务]
    end
```

离线检查通过时，我们会看到这行输出。

```text
[检查通过] Python SDK 配置、真实 MCP 子进程、错误路径、合计 428 元。未启动 Codex 或调用模型。
```

这个项目里的 `--mock_llm` 跳过了整个 Codex 运行时。前面为了观察模型请求而做的模拟 Responses API 实验，则保留了完整的 Codex 执行过程。

---

### 4.8 把订单服务放进会话配置

```python
async with AsyncCodex(config) as codex:

    thread = await codex.thread_start(
        developer_instructions=SCENARIO["systemPrompt"],
        sandbox=Sandbox.read_only,
        approval_mode=ApprovalMode.deny_all,
        ephemeral=True,
        config={
            "mcp_servers": {
                "orders": {
                    "command": sys.executable,
                    "args": ["-m", "shared.order_mcp"],
                    "enabled_tools": ["get_order"],
                    "required": True,
                }
            }
        },
    )

    # 我们现在走到了这里
    turn = await thread.turn(prompt)
```

到这里，运行时、模型、会话、提示词、权限、工具都已经准备好了。

下一步终于要正式提交用户问题了。

```python
turn = await thread.turn(prompt)

async for event in turn.stream():
    ...
```

这两行代码也引出了一个值得深入理解的问题。

**既然 Codex 已经接管了整个 Agent Loop，为什么我们的 Python 代码里还有一个 `async for` 循环？这个循环究竟在做什么？**

## 第五步　提交问题，接收流式事件

经过前面四步，我们已经准备好了一个具备订单查询能力的 Agent。

```python
async with AsyncCodex(config) as codex:
    thread = await codex.thread_start(
        **thread_options(directory, model)
    )
```

现在终于到了 [agent.py:123](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L123)。

```python
turn = await thread.turn(prompt)

async for event in turn.stream():
    ...
```

这两行代码各自做了什么？

- `thread.turn(prompt)` 向 Codex 提交任务。
- `turn.stream()` 从当前 Turn 的订阅中读取执行事件。

至于请求大模型、执行工具、更新上下文、再次请求大模型，全部由 Codex 自己完成。

我们一步步验证这个结论。

---

### 5.1 thread.turn() 做了什么？

我们继续用同一个问题。

```python
prompt = (
    "请查询 DEMO-1001 和 DEMO-1002，"
    "分别说明商品、金额和订单状态，并计算两笔订单的合计金额。"
)
```

把这段文字交给 `thread.turn()`。

```python
turn = await thread.turn(prompt)
```

我们直接看 SDK 的 [api.py:724](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L724)。

简化后的实现如下。

```python
async def turn(self, input) -> AsyncTurnHandle:
    wire_input, tool_output = _to_wire_turn_input(input)

    params = TurnStartParams(
        thread_id=self.id,
        input=wire_input,
        # 省略其他参数
    )

    turn, subscription = await self._codex._client._start_turn(
        self.id,
        wire_input,
        params=params,
        for_handle=True,
    )

    return AsyncTurnHandle(
        self._codex,
        self.id,
        turn.turn.id,
        _subscription=subscription,
    )
```

继续追到 [client.py:678](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/client.py#L678)。

```python
started = self.request(
    "turn/start",
    payload,
    response_model=TurnStartResponse,
)
```

又是一次 JSON-RPC 请求。

我实际捕获了这次请求，省略具体 ID 后如下。

```json
{
  "id": 2,
  "method": "turn/start",
  "params": {
    "threadId": "thread-xxx",
    "input": [
      {
        "type": "text",
        "text": "请查询 DEMO-1001 和 DEMO-1002，分别说明商品、金额和订单状态，并计算两笔订单的合计金额。"
      }
    ]
  }
}
```

Codex App Server 随后返回一份[启动响应](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/app-server/src/request_processors/turn_processor.rs#L789-L804)，简化后如下。

```json
{
  "id": 2,
  "result": {
    "turn": {
      "id": "turn-xxx",
      "status": "inProgress",
      "items": []
    }
  }
}
```

注意这个状态。

```json
{"status": "inProgress"}
```

此时任务刚刚开始执行。

再看一次这里的 `await`。

```python
turn = await thread.turn(prompt)
```

这个 `await` 等待的是 Codex 确认任务已经启动。我们拿到的返回值是一个可以操作当前任务的句柄 `AsyncTurnHandle`。

### 5.2 AsyncTurnHandle 是什么？

看一下它的 [源码定义](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L847)。

```python
class AsyncTurnHandle:
    _codex: AsyncCodex
    thread_id: str
    id: str
    _subscription: _TurnSubscription
```

和上一节讲过的 `AsyncThread` 很相似。

它记录了客户端、会话 ID、当前轮次 ID，以及当前轮次的事件订阅。

这个对象提供了几个非常有用的方法。

| 方法 | 作用 |
|---|---|
| `turn.stream()` | 逐个读取执行事件 |
| `await turn.run()` | 等待当前轮次结束并收集结果 |
| `await turn.interrupt()` | 请求中断正在执行的任务 |
| `await turn.steer(input)` | 在当前任务执行过程中追加输入 |

例如，你可以在 Agent 仍在执行时补充一个展示要求。

```python
turn = await thread.turn("帮我查询两笔订单")

await turn.steer("最后用表格展示结果")
```

要提前停止任务，可以调用 `interrupt()`。

```python
await turn.interrupt()
```

这就和我们使用 Codex 客户端时，可以在任务执行过程中继续补充要求、点击停止按钮的操作对应起来了。

### 5.3 turn.stream() 读取的是什么？

现在来看第二行。

```python
async for event in turn.stream():
    print(event.method)
```

如果你以前使用过大模型的流式接口，可能写过这样一个循环。

```python
async for chunk in response:
    print(chunk.choices[0].delta.content)
```

但 Codex SDK 的事件流包含了更丰富的信息。

因为我们现在观察的是一个 Agent 执行任务的完整过程，其中既有模型生成的文字，也有工具调用、工具结果、任务状态等信息。

先认识三个概念。

| 概念 | 含义 |
|---|---|
| Thread | 一段完整的会话 |
| Turn | 用户提交一次问题后的执行过程 |
| Item | 一轮执行中的一个具体内容或动作 |

只看用户消息、两次查单和最终回答，这次提问就能拆成四个 Item。

```text
Thread
 └── Turn
      ├── Item 1：userMessage
      │   └── 请查询两笔订单……
      │
      ├── Item 2：mcpToolCall
      │   └── get_order("DEMO-1001")
      │
      ├── Item 3：mcpToolCall
      │   └── get_order("DEMO-1002")
      │
      └── Item 4：agentMessage
          └── 两笔订单合计 428 元。
```

每个 Item 都可能经历开始、执行中、完成几个阶段。

Codex 会在这些阶段向 SDK 发送事件通知。

### 5.4 实际跑一次，看看有哪些事件

我继续使用本地模拟的 DeepSeek Responses API，运行了真实的 Codex SDK、Codex 子进程和订单 MCP 服务。

我给模拟模型设定了两次响应。

- 第一次请求返回两个工具调用。
- 第二次请求根据工具返回的金额生成两段回答文本。

下面是实际捕获的事件流，省略了无关字段，保留了事件顺序。

```text
turn/started

item/started             userMessage
item/completed           userMessage

item/started             mcpToolCall    DEMO-1002
item/started             mcpToolCall    DEMO-1001

item/completed           mcpToolCall    DEMO-1002
item/completed           mcpToolCall    DEMO-1001

item/started             agentMessage
item/agentMessage/delta  两笔订单合计
item/agentMessage/delta  428 元。
item/completed           agentMessage   两笔订单合计428 元。

turn/completed           completed
```

这就是我们 `async for` 循环实际读取的内容。

把它画成时序图，可以更直观地看到事件是从哪里来的。

```mermaid
sequenceDiagram
    participant P as Python 应用
    participant C as Codex
    participant M as 模型
    participant S as MCP 服务

    P->>C: turn/start
    C-->>P: 返回 Turn ID

    C-->>P: turn/started
    C-->>P: item/started · userMessage
    C-->>P: item/completed · userMessage

    C->>M: 第一次模型请求
    M-->>C: 两个 function_call

    par 查询 DEMO-1001
        C-->>P: item/started · mcpToolCall
        C->>S: get_order(DEMO-1001)
        S-->>C: 299 元
        C-->>P: item/completed · mcpToolCall
    and 查询 DEMO-1002
        C-->>P: item/started · mcpToolCall
        C->>S: get_order(DEMO-1002)
        S-->>C: 129 元
        C-->>P: item/completed · mcpToolCall
    end

    C->>M: 第二次模型请求，携带工具结果
    M-->>C: 流式回答

    C-->>P: item/started · agentMessage
    C-->>P: item/agentMessage/delta
    C-->>P: item/agentMessage/delta
    C-->>P: item/completed · agentMessage
    C-->>P: turn/completed
```

注意图中 Python 应用所处的位置。

它提交了一次任务，之后不断接收 Codex 发来的通知。

中间的模型请求、工具执行、结果回填，都发生在另外三个参与者之间。

### 5.5 如何解析这些事件？

现在回到我们自己的 [agent.py:128](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L128)。

```python
async for event in turn.stream():
    if event.method not in {
        "item/started",
        "item/completed",
        "turn/completed",
    }:
        continue
```

Codex 会产生很多种事件，我们的示例只关心其中三种。

| 事件 | 我们关心的内容 |
|---|---|
| `item/started` | 开始调用哪个工具、参数是什么 |
| `item/completed` | 工具返回了什么、模型回答了什么 |
| `turn/completed` | 整个任务是否成功完成 |

取出事件的具体内容，要看下面两行。

```python
payload = event.payload.model_dump(
    mode="json",
    by_alias=True,
)

item = payload.get("item", {})
```

这里的 `event.payload` 是 SDK 使用 Pydantic 解析出来的协议对象。

`model_dump()` 将它转换成 Python 字典，`by_alias=True` 保留协议中的字段名。

然后就可以根据事件和 Item 类型分别处理了。

#### ① 工具开始执行

```python
if (
    event.method == "item/started"
    and item.get("type") == "mcpToolCall"
):
    print(
        f"[调用工具] {item['tool']} "
        f"{json.dumps(item.get('arguments'), ensure_ascii=False)}"
    )
```

实际捕获的 Item 如下，省略了时间戳。

```json
{
  "type": "mcpToolCall",
  "id": "call_0",
  "server": "orders",
  "tool": "get_order",
  "arguments": {
    "orderId": "DEMO-1001"
  },
  "status": "inProgress",
  "readOnlyHint": true
}
```

这条事件对应终端里的一行日志。

```text
[调用工具] get_order {"orderId": "DEMO-1001"}
```

这里有一个特别容易犯的错误。

如果你以前手写过 Agent Loop，可能会习惯性地在这里调用工具。

```python
if item["type"] == "mcpToolCall":
    result = get_order(**item["arguments"])
```

这样就会导致工具重复执行。

因为 Codex 已经负责调用这个工具了。我们收到的是一条执行通知。

对于查询订单来说，重复执行可能只是浪费一次查询。如果是发送邮件、创建订单、扣款等工具，后果就严重得多。

#### ② 工具执行完成

```python
if event.method == "item/completed":
    if item.get("type") == "mcpToolCall":
        print(
            f"[工具结果] "
            f"{json.dumps(item.get('result') or item.get('error'), ensure_ascii=False)}"
        )
```

此时 Item 中包含了工具返回值。

下面只保留与结果有关的几个字段。

```json
{
  "type": "mcpToolCall",
  "id": "call_0",
  "tool": "get_order",
  "status": "completed",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"orderId\":\"DEMO-1001\",\"totalAmountCents\":29900}"
      }
    ]
  }
}
```

注意这里的 `id`。

```json
{"id": "call_0"}
```

同一次工具调用的开始和完成事件里，`item.id` 相同，因此即使多个工具并发执行、完成顺序发生变化，也可以准确关联每次调用和结果。

#### ③ 收到模型的最终回答

```python
# 接着上面的 item/completed 分支
if item.get("type") == "mcpToolCall":
    ...
elif (
    item.get("type") == "agentMessage"
    and item.get("phase") in (None, "final_answer")
):
    final_response = item.get("text", "")
```

完整的助手消息中可以读到 `phase` 和 `text` 两个字段。

```json
{
  "type": "agentMessage",
  "id": "msg_demo",
  "phase": "final_answer",
  "text": "两笔订单合计428 元。"
}
```

为什么还要检查 `phase`？

因为 Codex 在执行过程中也可能先说这样一句话。

> 我先查询一下这两笔订单的详细信息。

这类消息可以通过 `commentary` 阶段标识。

而最终回答则可以通过 `final_answer` 标识。代码也兼容了没有标注阶段的消息。

#### ④ 确认整个 Turn 成功结束

最后来看 [agent.py:144](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L144)。

```python
if event.method == "turn/completed":
    status = payload["turn"]["status"]

    if status != "completed":
        error = payload["turn"].get("error") or {}
        raise RuntimeError(
            f"Codex 执行失败（{status}）："
            f"{error.get('message', '未完成')}"
        )

    completed = True
```

这里很有意思。

既然事件已经叫 `turn/completed` 了，为什么还要判断一次 `status`？

因为 `turn/completed` 表示本轮执行已经结束，具体以什么状态结束，还要看 `status`。

| status | 含义 |
|---|---|
| `inProgress` | 正在执行 |
| `completed` | 成功完成 |
| `failed` | 执行失败 |
| `interrupted` | 被中断 |

我又做了一次实验。两笔订单都查完、模型还没生成最终回答时，我调用了 `turn.interrupt()`。

```python
await turn.interrupt()
```

看看这次实验最后几条事件的顺序。

```text
item/completed    mcpToolCall    DEMO-1001
item/completed    mcpToolCall    DEMO-1002
turn/completed                   interrupted
```

确实依然收到了 `turn/completed`。

所以示例在返回前还要确认任务成功并且回答非空。

```python
if not completed or not final_response:
    raise RuntimeError("Codex 没有返回完整的最终回答。")

return final_response
```

只有确认成功结束并且拿到了回答，才会将结果返回给调用方。

---

### 5.6 如何实现类似 ChatGPT 的逐字输出？

我们的示例为了方便观察工具调用过程，只打印完整的最终回答。

如果你想实现流式打字效果，其实非常简单。

前面我们已经看到了这种事件。

```text
item/agentMessage/delta  两笔订单合计
item/agentMessage/delta  428 元。
```

只要把这些增量文本接着打印出来就行了。

```python
turn = await thread.turn(prompt)

async for event in turn.stream():
    if event.method == "item/agentMessage/delta":
        print(event.payload.delta, end="", flush=True)
```

这样随着模型生成文字，终端就会逐渐显示内容。

这里的 `delta` 表示增量文本。

而 `item/completed` 中的 `text` 包含完整消息。

如果两者都打印，就可能出现重复内容。

因此可以根据应用场景选择不同的事件。

| 应用需求 | 关注的事件 |
|---|---|
| 实时展示生成文字 | `item/agentMessage/delta` |
| 展示正在调用的工具 | `item/started` + `mcpToolCall` |
| 展示工具结果 | `item/completed` + `mcpToolCall` |
| 获取完整回答 | `item/completed` + `agentMessage` |
| 判断任务最终状态 | `turn/completed` |

这也是为什么 Codex SDK 可以用于构建自己的 Agent 客户端。你可以根据这些事件，渲染自己的聊天窗口、工具执行卡片和任务状态。

---

### 5.7 如果 Python 暂时不读事件，会发生什么？

现在回到这一节最开始的问题。

```python
turn = await thread.turn(prompt)

async for event in turn.stream():
    ...
```

这里也有一个循环。

如果我们暂时不执行这个循环，Codex 还会继续调用模型、执行工具吗？

为了验证这一点，我特意做了一个实验。

用 `sleep` 就能模拟一下应用暂时不读事件的情况。

```python
turn = await thread.turn(prompt)

# 暂时不读取事件，保持客户端和会话存活
await asyncio.sleep(2)

# 稍后再开始读取
async for event in turn.stream():
    print(event.method)
```

实际实验中，我通过观察 SDK 后台接收线程，在它收到整轮结束通知后才开始消费事件流。

下面是这次本地模拟模型实验记录的真实时间线。

| 时间 | 发生的事情 |
|---:|---|
| 0 ms | Python 发送 `turn/start` |
| 17 ms | `await thread.turn()` 返回 |
| 60 ms | Codex 第一次请求模拟模型 |
| 77 ms | 两笔订单已经查询完成，Codex 发起第二次模型请求 |
| 81 ms | SDK 后台收到 `turn/completed` |
| 81 ms | Python 应用开始执行 `async for` |
| 82 ms | Python 应用读取完全部事件 |

这里的耗时只用于展示执行顺序，模拟模型没有真实模型的推理延迟。

结果非常明确。

**当我们的应用还没有进入 `async for` 循环时，Codex 已经完成了整个 Agent Loop。**

那为什么之前的事件没有丢失？

因为 Python SDK 内部还有一个后台读取线程。

看 [client.py:855](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/client.py#L855)。

```python
self._reader_thread = threading.Thread(
    target=self._reader_loop,
    daemon=True,
)

self._reader_thread.start()
```

它会持续读取 Codex 子进程的标准输出。

下面只保留接收事件的分支。

```python
def _reader_loop(self):
    while True:
        msg = self._read_message()

        if "method" in msg and "id" not in msg:
            self._router.route_notification(
                self._coerce_notification(
                    msg["method"],
                    msg.get("params"),
                )
            )
```

SDK 在发出 `turn/start` 前就开始缓存事件，拿到 Turn ID 后再[绑定订阅](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/_message_router.py#L144-L175)。后台线程按照 Turn ID 分发通知，应用可以稍后再读。

我们在应用层调用的 [turn.stream()](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L879)，做的事情要简单得多。

```python
async def stream(self):
    while True:
        event = await asyncio.to_thread(
            self._subscription.next
        )

        yield event

        if event.method == "turn/completed":
            break
```

整个结构如下。

```mermaid
flowchart LR
    subgraph R["Codex 子进程"]
        LOOP[Agent Loop]
        LOOP --> M[调用大模型]
        M --> T[执行工具]
        T --> U[更新上下文]
        U --> LOOP
    end

    subgraph P["Python 进程"]
        subgraph SDK["Codex SDK"]
            READER[后台读取线程]
            Q[按 Turn ID 缓存事件]
            READER --> Q
        end

        subgraph APP["我们的应用"]
            F["async for event in turn.stream()"]
            UI[打印日志 / 更新界面]
            F --> UI
        end

        Q --> F
    end

    LOOP -->|stdout 事件通知| READER
```

这张图里其实有三个循环。

| 循环 | 所在位置 | 职责 |
|---|---|---|
| Agent Loop | Codex Rust 运行时 | 推进任务，调用模型和工具 |
| `_reader_loop()` | Python SDK 后台线程 | 持续接收 Codex 发来的消息 |
| `async for event` | 我们的 Python 应用 | 消费事件、展示进度、提取回答 |

虽然它们都在循环，但职责完全不同。

退出读取循环只会停止消费事件。要请求 Codex 中断任务，可以调用 `interrupt()`。

```python
await turn.interrupt()
```

---

### 5.8 如果我只想要最终结果呢？

现在再回顾一下第一节讲过的最简写法。

```python
result = await thread.run(prompt)

print(result.final_response)
```

经过这一节的讲解，我们已经可以完全理解它的实现了。

[AsyncThread.run()](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L687) 简化后如下。

```python
async def run(self, input):
    turn = await self.turn(input)
    return await turn.run()
```

而 [AsyncTurnHandle.run()](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L895) 会打开同一个事件流。

```python
async def run(self):
    stream = self.stream()

    return await _collect_async_turn_result(
        stream,
        turn_id=self.id,
    )
```

继续往下看 [_collect_async_turn_result()](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/_run.py#L102)，又能看到熟悉的 `async for` 了。

```python
async for event in stream:
    ...
```

它帮我们收集事件，提取最终回答，并封装成一个 `TurnResult` 对象。

这个对象还包含很多有用的信息。这个版本在 Turn 失败时会[抛出异常](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/_run.py#L60-L65)，被中断时则可能返回 `status` 为 `interrupted` 的结果，所以还要看状态和回答是否为空。

```python
result = await thread.run(prompt)

print(result.id)              # Turn ID
print(result.status)          # 执行状态
print(result.final_response)  # 最终回答
print(result.items)           # 已完成的 Items
print(result.usage)           # Token 使用情况
print(result.duration_ms)     # 执行耗时
```

所以日常使用时，可以根据需求选择。

```python
# 方式一：等待最终结果
result = await thread.run(prompt)
```

```python
# 方式二：自己处理执行事件
turn = await thread.turn(prompt)

async for event in turn.stream():
    ...
```

这两种方式底层使用的是同一套事件机制。对同一个 Turn 句柄，选择一种方式消费即可。`turn.run()` 和 `turn.stream()` 共用同一份订阅，读完事件流再调用 `turn.run()`，就没有第二份事件供它收集了。

---

### 5.9 把 SDK 的四个动作放在一起

回过头来看，使用 Codex Python SDK 实现一个 Agent，核心代码其实非常简洁。

```python
from openai_codex import AsyncCodex

async with AsyncCodex(config) as codex:

    thread = await codex.thread_start(
        **thread_options(directory, model)
    )

    turn = await thread.turn(prompt)

    async for event in turn.stream():
        ...
```

每一行都能对应到一个具体动作。

| Python SDK | 底层操作 |
|---|---|
| `AsyncCodex` + `async with` | 启动 Codex 子进程，完成握手 |
| `thread_start()` | 创建会话，配置角色、权限和工具 |
| `thread.turn()` | 提交任务 |
| `turn.stream()` | 接收执行事件 |

至此，我们已经从 SDK 使用者的角度，把整个示例过了一遍。

最后还有一个最核心的问题没有深入源码确认。

**Codex 究竟在哪里实现了 Agent Loop？**

我们一直在说 Rust 运行时负责推进任务，那么在 Rust 源码里，究竟是哪段代码做了下面这些事情？

```python
while True:
    response = call_llm(messages, tools)

    if response.has_tool_calls:
        results = execute_tools(response.tool_calls)
        messages.extend(results)
        continue

    return response.final_answer
```

下一步我们就离开 Python SDK，进入 Codex 的 Rust 源码，沿着 `turn/start` 请求一路追到真正的 Agent Loop。

## 第六步　深入 Rust 源码，找到真正的 Agent Loop

前面五步，我们已经从使用者的视角，把 Codex Python SDK 过了一遍。

现在我们要回答整个示例中最核心的一个问题。

应用只调用了一次 `thread.turn()`。

```python
turn = await thread.turn(prompt)
```

为什么 Codex 能够自主完成下面这一系列操作？

1. 第一次请求 DeepSeek。
2. 根据模型的要求调用两次 `get_order`。
3. 将两笔订单的结果加入上下文。
4. 第二次请求 DeepSeek。
5. 获得最终回答，结束任务。

我们之前一直说，这个 Agent Loop 由 Codex Runtime 负责。

这一节，我们直接去源码里找到它。

下面的 Rust 源码都来自项目锁定的 [Codex rust-v0.172.0](https://github.com/openai/codex/tree/3d86e43b075adeba2193ec5c22ac92f55afd82e6)，对应提交 `3d86e43b07`。

---

### 6.1 从 turn/start 进入 Rust 世界

上一节我们已经追到了 Python SDK 的这行代码。

```python
started = self.request(
    "turn/start",
    payload,
    response_model=TurnStartResponse,
)
```

现在我们跨过进程边界，进入 Rust 实现的 Codex App Server。

先看一下完整的调用路径。

```mermaid
flowchart TD
    subgraph Python["Python SDK"]
        A["thread.turn(prompt)"]
        B["client.request('turn/start')"]
        A --> B
    end

    subgraph Server["Rust · App Server"]
        C["MessageProcessor"]
        D["turn_start()"]
        E["thread.start_or_steer_turn()"]
        C --> D --> E
    end

    subgraph Core["Rust · Codex Core"]
        F["处理用户输入"]
        G["spawn_task(RegularTask)"]
        H["RegularTask::run_turns()"]
        I["run_turn()"]
        F --> G --> H --> I
    end

    B -->|JSON-RPC| C
    E --> F

    style I fill:#d4edda,stroke:#28a745,stroke-width:3px
```

我们先快速经过前面的几层，重点看最后的 `run_turn()`。

#### App Server 接收请求

源码在 [app-server/src/request_processors/turn_processor.rs:722](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/app-server/src/request_processors/turn_processor.rs#L722-L741)。

简化后如下。

```rust
let submission = thread
    .start_or_steer_turn(
        TurnInputRequest::new(input)
            .with_thread_settings(thread_settings)
            ...
    )
    .await;
```

这里将用户输入以及本轮配置提交给对应的 Codex Thread。

为什么叫 `start_or_steer_turn`？

因为当前 Thread 可能处于不同状态。

- 当前没有正在执行的 Turn，可以启动一个新 Turn。
- 当前已有正在执行的 Turn，可以在满足条件时向其追加输入。

我们的订单示例是一个刚刚创建的 Thread，走第一条路径。

#### 创建一个异步任务

继续追到 [core/src/session/turn_input.rs:577](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn_input.rs#L563-L580)。

```rust
Ok(session
    .spawn_task(
        turn_context,
        task_input,
        RegularTask::new(),
    )
    .await)
```

Codex 创建了一个 `RegularTask`，负责处理这次普通用户任务。

再进入 [core/src/tasks/mod.rs:529](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/tasks/mod.rs#L529-L556)。

```rust
let handle = tokio::spawn(
    storage_originator.scope(task_future)
);
```

如果你不熟悉 Rust，想想 Python 里用 `asyncio.create_task()` 启动后台任务的写法。

```python
task = asyncio.create_task(run_agent())
```

它将任务交给异步运行时调度。

随后，Core 返回已经启动的任务 ID，App Server 向 Python SDK 返回 `inProgress` 状态。

这就解释了上一节的实验现象。

```python
turn = await thread.turn(prompt)
```

这行代码返回时，Codex 已经在后台独立执行任务了。

#### 进入 run_turn()

接着看 [core/src/tasks/regular.rs:154](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/tasks/regular.rs#L138-L177)。

```rust
let last_agent_message = Box::pin(run_turn(
    Arc::clone(&sess),
    Arc::clone(&ctx),
    next_input,
    &mut mcp_startup_requirements,
    prewarmed_client_session.take(),
    cancellation_token.child_token(),
))
.await?;
```

终于到了我们要找的地方。

**`run_turn()` 就是这次订单查询中，负责推进 Agent Loop 的核心函数。**

---

### 6.2 找到真正的 Agent Loop

打开这个文件。

**[codex-rs/core/src/session/turn.rs](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L204-L225)**

整个文件接近四千行，而 `run_turn()` 一个函数就有八百多行。

不过不用紧张，我们只看主干逻辑。

函数开头有一段注释，翻译过来大意如下。

> 接收用户的初始输入，然后进入循环。每次请求模型时，模型可能返回函数调用请求，也可能返回助手消息。
>
> 如果模型请求调用函数，就执行函数，并在下一次模型请求中将结果发送给模型。
>
> 如果模型只返回助手消息，就将消息记录到会话历史中，并认为本轮任务完成。

这就是我们熟悉的 Agent Loop。

#### 先把八百多行代码简化一下

去掉上下文压缩、Hooks、Token 预算、重试、取消控制等逻辑，保留我们这个订单示例经过的关键步骤，可以得到下面这段 Rust 伪代码。

```rust
async fn run_turn(sess, turn_context, input) {

    // 将用户输入加入会话历史
    record_inputs(input).await;

    loop {
        // 1. 获取当前会话上下文
        let history = sess.clone_history().await;

        // 2. 请求大模型，并处理模型返回的工具调用
        let output = run_sampling_request(
            sess,
            history,
            ...
        ).await;

        // 3. 判断是否需要继续
        let needs_follow_up =
            output.needs_follow_up || has_pending_input;

        // 4. 不需要继续，结束循环
        if !needs_follow_up {
            last_agent_message = output.last_agent_message;
            break;
        }

        // 5. 进入下一次循环
        continue;
    }

    return last_agent_message;
}
```

这里的 `loop` 就相当于 Python 的 `while True`。

我们把其中几个最重要的位置标记出来。

| 源码位置 | 作用 |
|---|---|
| [turn.rs:458](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L458-L468) | 记录用户输入 |
| [turn.rs:555](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L545-L569) | 进入 Agent Loop |
| [turn.rs:658](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L657-L675) | 获取上下文，发起模型请求 |
| [turn.rs:737](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L722-L739) | 判断是否需要继续 |
| [turn.rs:852](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L852-L865) | 进入正常结束处理 |
| [turn.rs:965–967](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L962-L968) | `break` 或 `continue` |

整体逻辑如下。

```mermaid
flowchart TD
    A[收到用户问题] --> B[记录到会话历史]
    B --> C[读取当前上下文]
    C --> D[run_sampling_request]
    D --> E[请求大模型]
    E --> F{模型返回了什么}

    F -->|工具调用| G[执行工具]
    G --> H[将工具结果写入上下文]
    H --> I[needs_follow_up = true]

    F -->|最终回答| J[记录助手消息]
    J --> K[needs_follow_up = false]

    I --> L{是否需要继续}
    K --> L

    L -->|是| C
    L -->|否| M[结束 Turn]

    style C fill:#dbeafe,stroke:#2563eb
    style H fill:#fef3c7,stroke:#d97706
    style L fill:#d4edda,stroke:#28a745
```

现在还有三个问题值得继续深入。

1. 大模型请求具体在哪里发出去？
2. 工具具体在哪里执行？
3. 工具结果具体在哪里写回上下文？

---

### 6.3 第一次请求模型

先看 [turn.rs:657](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L657-L675)。

```rust
let sampling_request_input = sess
    .clone_history()
    .instrument(...)
    .await;

run_sampling_request(
    Arc::clone(&sess),
    Arc::clone(&step_context),
    ...
    sampling_request_input,
    ...
)
.await
```

这里出现了一个经常能在大模型源码中看到的词。

**Sampling，采样。**

这里可以将一次 sampling request 理解为请求模型根据当前输入生成下一批内容。

这些内容可能是自然语言，也可能是工具调用。

#### Session 中保存了什么？

我们前面讲 Python SDK 时曾经提到，Python 中的 `AsyncThread` 只有客户端和会话 ID 两个成员变量。

对话上下文保存在 Rust 进程中。

现在终于看到了它。

先看 [core/src/session/mod.rs:5557](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/mod.rs#L5557-L5560) 里的 `clone_history()`。

```rust
pub(crate) async fn clone_history(&self) -> ContextManager {
    let state = self.state.lock().await;
    state.clone_history()
}
```

再进入 [core/src/state/session.rs:215](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/state/session.rs#L215-L217)。

```rust
pub(crate) fn clone_history(&self) -> ContextManager {
    self.history.clone()
}
```

看到了吗？

```rust
self.history
```

这就是 Codex 维护的会话历史。

如果用 Python 手写 Agent，最简单的会话历史可以用一个列表表示。

```python
class Session:
    def __init__(self):
        self.history = []
```

当然，Codex 实际使用的 `ContextManager` 要复杂得多，还需要处理上下文窗口、Token 统计、消息裁剪等问题。

#### 构建模型请求

继续进入 [run_sampling_request()](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L2063-L2094)。

```rust
let mut prompt_input = history
    .for_prompt(...)
    .await;

let mut prompt = build_prompt(
    prompt_input,
    step_context.as_ref(),
    base_instructions.clone(),
    incremental_tools,
);
```

这里会把历史消息、基础指令和可用的工具定义组织成模型请求。

接下来进入 [try_run_sampling_request()](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L3093-L3128)。

```rust
let send = client_session
    .open_model_response(
        prompt,
        &step_context.settings.model_info,
        ...
    );
```

再往下进入 [core/src/client.rs:2865](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/client.rs#L2865-L2914)。

这里要用到第二步设置的两个参数。

```toml
wire_api = "responses"
supports_websockets = false
```

所以这里会走 Responses API 的 HTTP 调用路径。

```rust
ResponsesHttpExecutor::new(&self.client)
    .stream_responses_http(
        ...
        prompt,
        model_info,
        ...
    )
    .await
```

到这里，第一次模型请求终于发出去了。

换回示例的真实模型配置，这次请求会发到下面的地址。

```http
POST https://api.deepseek.com/responses
```

请求体简化如下。

```json
{
  "model": "deepseek-flash",
  "instructions": "Codex 的基础指令……",
  "input": [
    {
      "role": "developer",
      "content": "你是一个订单查询助手……"
    },
    {
      "role": "user",
      "content": "请查询 DEMO-1001 和 DEMO-1002……"
    }
  ],
  "tools": [
    {
      "type": "namespace",
      "name": "mcp__orders",
      "tools": [
        {
          "type": "function",
          "name": "get_order"
        }
      ]
    }
  ],
  "stream": true
}
```

---

### 6.4 模型返回工具调用，谁来执行？

假设模型第一次返回了两个工具调用。

```json
[
  {
    "type": "function_call",
    "namespace": "mcp__orders",
    "name": "get_order",
    "arguments": "{\"orderId\":\"DEMO-1001\"}",
    "call_id": "call_0"
  },
  {
    "type": "function_call",
    "namespace": "mcp__orders",
    "name": "get_order",
    "arguments": "{\"orderId\":\"DEMO-1002\"}",
    "call_id": "call_1"
  }
]
```

Codex 在处理模型响应流时，会收到 `ResponseEvent::OutputItemDone` 事件。

源码在 [turn.rs:3334](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L3334)。

对于每一个已经生成完毕的输出 Item，都会交给 [handle_output_item_done()](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L3457-L3475) 处理。

```rust
let output_result = handle_output_item_done(
    &mut ctx,
    item,
    ...
).await;
```

进入这个函数。

源码在 [core/src/stream_events_utils.rs:351](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/stream_events_utils.rs#L351-L423)。

简化后的逻辑非常值得看一下。

```rust
match ctx.step_context.tool_router.build_tool_call(item.clone()) {

    // 模型返回了工具调用
    Ok(Some(call)) => {

        // 将工具调用请求记录到历史
        record_completed_response_item(...).await;

        // 准备执行工具
        output.tool_future = Some(
            ...
            runtime.handle_tool_call(call, cancellation_token)
            ...
        );

        // 标记还需要继续请求模型
        output.needs_follow_up = true;
    }

    // 普通消息
    Ok(None) => {
        ...
    }
}
```

这里做了三件极其重要的事情。

#### 第一件事，记录模型发出的工具调用

```rust
record_completed_response_item(...).await;
```

此时加入历史的是模型发出的 `function_call`。

用 Python 的写法来看，我们在历史里追加了一条调用请求。

```python
messages.append({
    "type": "function_call",
    "name": "get_order",
    "arguments": '{"orderId":"DEMO-1001"}',
    "call_id": "call_0"
})
```

注意，工具结果此时还没有回来。

#### 第二件事，调度工具执行

```rust
runtime.handle_tool_call(call, cancellation_token)
```

这里的 `runtime` 是 `ToolCallRuntime`。

它负责调度工具执行，最终由不同的 Handler 处理不同类型的工具。

```mermaid
flowchart TD
    A[模型返回 FunctionCall] --> B[ToolRouter]
    B --> C[ToolCallRuntime]
    C --> D{工具类型}

    D --> E[Shell Handler]
    D --> F[Apply Patch Handler]
    D --> G[MCP Handler]
    D --> H[其他 Handler]

    G --> I[MCP Client]
    I --> J[订单 MCP Server]
    J --> K["get_order()"]

    style G fill:#d4edda,stroke:#28a745
    style K fill:#d4edda,stroke:#28a745
```

我们的订单工具会进入 [core/src/tools/handlers/mcp.rs:315](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/tools/handlers/mcp.rs#L315-L353)。

```rust
let result = Box::pin(handle_mcp_tool_call(
    ...
    call_id.clone(),
    ...
    tool_name,
    ...
))
.await;
```

最终通过 [MCP Client](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/rmcp-client/src/rmcp_client.rs#L1113-L1137) 发送 `tools/call` 请求。

接下来就是上一节已经讲过的 Python MCP Server 执行过程了。

#### 第三件事，标记需要继续请求模型

这可能是整个函数中最值得关注的一行代码。

关键分支在 [stream_events_utils.rs:421](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/stream_events_utils.rs#L421)。

```rust
output.needs_follow_up = true;
```

当模型要求调用工具时，Codex 就知道这次任务还需要继续。

为什么？

因为模型目前只知道自己想查询订单，还不知道订单查询的结果。

拿到工具结果后，还需要再次请求模型，让模型根据真实的订单数据生成回答。

这个布尔值就是连接前后两次模型请求的关键之一。

---

### 6.5 多个工具调用是如何执行的？

这里还有一个值得关注的细节。

我们一次查了两笔订单，这两个工具调用究竟是串行的还是并行的？

回到 [turn.rs:3148](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L3148-L3151)。

```rust
let mut in_flight = FuturesOrdered::new();
let mut needs_follow_up = false;
```

Codex 创建了一个容器，用于管理正在执行的异步工具任务。

然后在 [turn.rs:3469](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L3469-L3475)。

```rust
if let Some(tool) = output_result.tool_future {
    in_flight.push_back(tool);
}

needs_follow_up |= output_result.needs_follow_up;
```

可以把它粗略理解成下面这段 Python 代码。

```python
tasks = []

for item in model_response:
    if item.type == "function_call":
        tasks.append(execute_tool(item))
        needs_follow_up = True

results = await asyncio.gather(*tasks)
```

Codex 还会根据工具自身的特性决定能否并行执行。

例如我们之前在 [shared/order_mcp.py:20](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/shared/order_mcp.py#L20) 中声明了工具的只读属性。

```python
ToolAnnotations(
    readOnlyHint=True,
    destructiveHint=False,
    openWorldHint=False,
)
```

现在又看到了这个配置的另一个用途。

打开 [MCP Handler 的源码](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/tools/handlers/mcp.rs#L187-L199)。

```rust
fn supports_parallel_tool_calls(&self) -> bool {
    self.definition.tool_info.supports_parallel_tool_calls
        || self
            .definition
            .tool_info
            .tool
            .annotations
            .as_ref()
            .and_then(|annotations| annotations.read_only_hint)
            .unwrap_or(false)
}
```

声明为只读的 MCP 工具可以参与并行调度。

当模型在同一次响应中要求查询两笔订单时，Codex 可以并发调度这两个调用。

```mermaid
sequenceDiagram
    participant C as Codex
    participant S as 订单 MCP Server

    par 查询订单一
        C->>S: get_order(DEMO-1001)
        S-->>C: 机械键盘 299 元
    and 查询订单二
        C->>S: get_order(DEMO-1002)
        S-->>C: 无线鼠标 129 元
    end

    Note over C: 收集两份工具结果
```

这里的 `FuturesOrdered` 还允许异步任务以不同顺序完成，同时按入队顺序收集结果。

这就解释了上一节中工具事件的顺序为什么可能发生变化。

---

### 6.6 工具结果究竟在哪里写回上下文？

**这是我认为整个源码分析中最值得关注的地方。**

如果自己实现 Agent Loop，执行完工具后通常要把结果追加到 `messages` 里。

```python
result = execute_tool(tool_call)

messages.append({
    "type": "function_call_output",
    "call_id": tool_call.call_id,
    "output": result,
})
```

那么 Codex 中对应的 `messages.append()` 在哪里？

#### 第一步，将 MCP 结果转换成模型能够理解的格式

打开 [core/src/tools/context.rs:210](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/tools/context.rs#L210-L215)。

```rust
fn to_response_item(
    &self,
    call_id: &str,
    _payload: &ToolPayload,
) -> ResponseInputItem {

    ResponseInputItem::FunctionCallOutput {
        call_id: call_id.to_string(),
        output: self.response_payload(),
    }
}
```

这几乎和我们手写的 Python 代码一一对应。

```python
{
    "type": "function_call_output",
    "call_id": call_id,
    "output": result,
}
```

注意这里使用了原始工具调用的 `call_id`，这样模型才能知道这份结果对应之前的哪次调用。

#### 第二步，收集工具结果

回到 [turn.rs:3938](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L3928-L3940)。

```rust
let mut outputs =
    futures::stream::iter(completed_tools).chain(in_flight);

drain_in_flight(
    &mut outputs,
    Arc::clone(&sess),
    &step_context,
).await;
```

进入 [drain_in_flight()](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L2976-L3003)。

```rust
while let Some(res) = in_flight.next().await {
    match res {
        Ok(envelope) => {
            ...
            sess.record_annotated_conversation_items(
                turn_context,
                &step_context.settings.model_info,
                vec![envelope],
            )
            .await;
        }
        ...
    }
}
```

这个函数收集工具执行的结果，并调用 Session 的方法将其记录到会话中。

#### 第三步，真正修改会话历史

继续往下追，经过 [session/inject.rs:181](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/inject.rs#L181-L197)，就能找到实际更新历史的位置。

**[core/src/session/mod.rs:4273](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/mod.rs#L4269-L4274)**

```rust
state.history.record_annotated_items(&mut items, policy);
```

这就是我们一直在找的那行代码。

手写 Agent Loop 时，我们用下面这行代码做同一件事。

```python
messages.append(tool_result)
```

现在让我们观察一下整个上下文是如何变化的。

```mermaid
flowchart TD
    subgraph S1["第一次模型请求前"]
        A1[基础指令与开发者指令]
        A2[User：查询两笔订单]
        A1 --> A2
    end

    subgraph S2["第一次模型返回后"]
        B1[已有上下文]
        B2[FunctionCall：DEMO-1001]
        B3[FunctionCall：DEMO-1002]
        B1 --> B2 --> B3
    end

    subgraph S3["工具执行完成后"]
        C1[已有上下文]
        C2[FunctionCallOutput：299 元]
        C3[FunctionCallOutput：129 元]
        C1 --> C2 --> C3
    end

    A2 --> B1
    B3 --> C1
    C3 --> D[第二次请求模型]

    style B2 fill:#dbeafe,stroke:#2563eb
    style B3 fill:#dbeafe,stroke:#2563eb
    style C2 fill:#d4edda,stroke:#28a745
    style C3 fill:#d4edda,stroke:#28a745
```

到目前为止，新增到会话历史中的内容有四条。

| 类型 | call_id | 内容 |
|---|---|---|
| `function_call` | call_0 | 查询 DEMO-1001 |
| `function_call` | call_1 | 查询 DEMO-1002 |
| `function_call_output` | call_0 | 机械键盘，299 元 |
| `function_call_output` | call_1 | 无线鼠标，129 元 |

接下来，就看谁负责发起第二次模型请求了。

---

### 6.7 谁决定再次请求模型？

现在我们从 `try_run_sampling_request()` 返回最外层的 `run_turn()`。

还记得之前的这行代码吗？

```rust
output.needs_follow_up = true;
```

工具调用发生后，这个标记会逐层向上传递。

最终来到 [turn.rs:687](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L687-L697)。

```rust
let SamplingRequestResult {
    needs_follow_up: model_needs_follow_up,
    ...
} = sampling_request_output;
```

再往下看 [turn.rs:737](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L737)。

```rust
let needs_follow_up =
    model_needs_follow_up || has_pending_input;
```

这里有两个判断条件。

| 条件 | 含义 |
|---|---|
| `model_needs_follow_up` | 本次模型交互还需要后续处理，例如模型要求调用工具 |
| `has_pending_input` | 执行期间又收到了新的待处理输入，例如用户追加了要求 |

把第一次模型调用完成后的两个条件代进去看看。

```python
model_needs_follow_up = True
has_pending_input = False

needs_follow_up = True
```

然后走到 [turn.rs:852–967](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L852-L967)。

先跳过其他分支，看看循环末尾的 `break` 和 `continue`。

```rust
if !needs_follow_up {
    ...
    break;
}

continue;
```

于是，程序回到了 [第 555 行的 `loop`](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L555)。

本轮还没结束。Python 没有再调用 `thread.turn()`。Rust 在同一个 `run_turn()` 里重新读取历史，再次执行 `run_sampling_request()`。

```rust
let sampling_request_input = sess
    .clone_history()
    .await;

run_sampling_request(
    ...
    sampling_request_input,
    ...
)
.await
```

**同样的代码，第二次执行时读到了不同的上下文。**

因为上一轮已经将两笔订单的查询结果写入了 `state.history`。

第二次请求就是这样发出去的。用户只问了一次，`run_sampling_request()` 已经执行了两次。

#### 第二次请求到底发送了什么？

我用真实的 Codex Runtime 配合本地模拟模型，再次捕获了第二次 HTTP 请求。

下面保留了实际请求中与工具有关的四条输入，简化了内容格式。

```json
{
  "input": [
    {
      "type": "function_call",
      "name": "get_order",
      "arguments": "{\"orderId\":\"DEMO-1001\"}",
      "call_id": "call_0"
    },
    {
      "type": "function_call",
      "name": "get_order",
      "arguments": "{\"orderId\":\"DEMO-1002\"}",
      "call_id": "call_1"
    },
    {
      "type": "function_call_output",
      "call_id": "call_0",
      "output": "机械键盘，29900 分，待发货"
    },
    {
      "type": "function_call_output",
      "call_id": "call_1",
      "output": "无线鼠标，12900 分，已发货"
    }
  ]
}
```

此时模型终于拥有了回答用户问题所需的全部信息。

---

### 6.8 模型返回最终回答，Agent Loop 如何结束？

第二次请求，模型返回了普通的助手消息。

```json
{
  "type": "message",
  "role": "assistant",
  "phase": "final_answer",
  "content": [
    {
      "type": "output_text",
      "text": "两笔订单合计 428 元。"
    }
  ]
}
```

这条消息仍然会交给前面的 `handle_output_item_done()` 处理。

只不过这一次走的是另外一个分支。

关键分支在 [stream_events_utils.rs:423](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/stream_events_utils.rs#L423-L468)。

```rust
match tool_router.build_tool_call(item.clone()) {

    Ok(Some(call)) => {
        // 工具调用
        ...
        output.needs_follow_up = true;
    }

    Ok(None) => {
        // 普通消息
        ...
        output.last_agent_message = ...;
    }
}
```

这次没有新的工具调用，也没有用户追加输入。两个条件都为假。

```python
model_needs_follow_up = False
has_pending_input = False

needs_follow_up = False
```

在本例的正常执行路径下，`run_turn()` 完成结束处理后退出循环。

```rust
break;
```

最终在 [turn.rs:1074](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L1074) 可以看到函数的返回值。

```rust
Ok(last_agent_message)
```

随后 Codex Core 产生 [TurnComplete 事件](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/tasks/mod.rs#L1082-L1097)，App Server 将它转换成 [TurnCompleted 通知](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/app-server/src/bespoke_event_handling.rs#L1434-L1447)。

Python SDK 收到的最后一条通知里，状态已经变成了 `completed`。

```json
{
  "method": "turn/completed",
  "params": {
    "turn": {
      "status": "completed"
    }
  }
}
```

至此，整个 Turn 执行完毕。

这里还有一个非常值得区分的地方。

| 事件 | 所属协议 | 含义 |
|---|---|---|
| `response.completed` | Responses API | 一次模型请求结束 |
| `turn/completed` | Codex App Server | 整个 Agent 任务结束 |

在我们的订单示例中，前者发生了两次，后者只发生了一次。

---

### 6.9 再做一个实验，验证这个循环

之前我们一直假设，模型第一次就决定同时查询两笔订单。

那如果模型第一次只要求查询一笔订单，拿到结果之后才决定查询第二笔呢？

是否需要修改我们的 Python 代码？

我设计了两组对照实验，使用相同的用户问题、相同的 Codex SDK、相同的订单工具，只改变本地模拟模型返回工具调用的方式。

#### 实验一　模型一次要求查询两笔订单

```mermaid
sequenceDiagram
    participant P as Python
    participant C as Codex
    participant M as 模拟模型
    participant T as MCP 工具

    P->>C: turn/start

    C->>M: 第一次请求
    M-->>C: 两个 function_call

    C->>T: 查询 DEMO-1001
    T-->>C: 299 元
    C->>T: 查询 DEMO-1002
    T-->>C: 129 元

    C->>M: 第二次请求，携带两笔结果
    M-->>C: 合计 428 元

    C-->>P: turn/completed
```

#### 实验二　模型分两次要求查询订单

```mermaid
sequenceDiagram
    participant P as Python
    participant C as Codex
    participant M as 模拟模型
    participant T as MCP 工具

    P->>C: turn/start

    C->>M: 第一次请求
    M-->>C: 查询 DEMO-1001
    C->>T: get_order
    T-->>C: 299 元

    C->>M: 第二次请求，携带第一笔结果
    M-->>C: 查询 DEMO-1002
    C->>T: get_order
    T-->>C: 129 元

    C->>M: 第三次请求，携带两笔结果
    M-->>C: 合计 428 元

    C-->>P: turn/completed
```

#### 实际运行结果

| 指标 | 实验一 | 实验二 |
|---|---:|---:|
| Python 提交问题次数 | 1 | 1 |
| `turn/start` 次数 | 1 | 1 |
| 模型 HTTP 请求次数 | 2 | 3 |
| MCP 工具调用次数 | 2 | 2 |
| 最终金额 | 428 元 | 428 元 |
| Turn 状态 | completed | completed |

两组实验中，Python 应用提交任务的代码完全相同。

```python
turn = await thread.turn(prompt)
```

Codex 根据模型每次返回的内容，自主决定这个循环还需要执行多少次。

这也说明了，Agent Loop 的循环次数并没有硬编码在我们的业务应用里。

---

### 6.10 用 Python 重新表达一下 Codex 的核心逻辑

现在我们已经完整读过了 Rust 的核心实现。

如果把其中与这个订单示例有关的逻辑重新用 Python 表达，大致就是下面这样。

```python
class CodexRuntime:

    def __init__(self, model, tools):
        self.model = model
        self.tools = tools
        self.history = []

    async def run_turn(self, prompt):

        # 记录用户输入
        self.history.append({
            "role": "user",
            "content": prompt,
        })

        while True:

            # 使用最新的上下文请求模型
            response = await self.model.generate(
                input=self.history,
                tools=self.tools,
            )

            needs_follow_up = False
            tasks = []

            for item in response.output:

                # 记录模型输出
                self.history.append(item)

                if item.type == "function_call":

                    # 调度工具
                    tasks.append(
                        self.execute_tool(item)
                    )

                    needs_follow_up = True

                elif item.type == "message":
                    final_answer = item.text

            # 收集工具结果，写回上下文
            results = await asyncio.gather(*tasks)

            for result in results:
                self.history.append(result)

            # 判断是否继续请求模型
            if not needs_follow_up:
                return final_answer

    async def execute_tool(self, call):

        result = await self.tools.call(
            call.namespace,
            call.name,
            json.loads(call.arguments),
        )

        return {
            "type": "function_call_output",
            "call_id": call.call_id,
            "output": result,
        }
```

这是教学用的简化伪代码，省略了 Codex 的权限控制、工具并发限制、追加输入、上下文压缩、错误恢复等机制。

但最核心的逻辑已经保留了下来。

而我们之前一直在使用的 SDK，相当于在这个运行时之外又提供了一层客户端。

```python
async with AsyncCodex(config) as codex:
    thread = await codex.thread_start(...)
    result = await thread.run(prompt)
```

---

## 回头看，Codex SDK 到底是什么？

经过这六步，我们终于可以从全局视角重新看一下这个订单助手了。

```mermaid
flowchart TB
    subgraph APP["Python 应用"]
        MAIN["main.py<br/>接收用户问题"]
        AGENT["agent.py<br/>配置模型、角色、权限和工具"]
        SDK["Codex Python SDK<br/>管理 Thread 和 Turn，接收事件"]
        MAIN --> AGENT --> SDK
    end

    subgraph CODEX["Codex Rust 运行时"]
        AS["App Server<br/>JSON-RPC 接口"]
        TM["Thread Manager<br/>会话管理"]
        LOOP["run_turn()<br/>Agent Loop"]
        HISTORY["ContextManager<br/>上下文管理"]
        MODEL["ModelClient<br/>模型调用"]
        TOOL["ToolCallRuntime<br/>工具调度"]
        MCP["MCP Client"]

        AS --> TM --> LOOP
        LOOP <--> HISTORY
        LOOP <--> MODEL
        LOOP <--> TOOL
        TOOL <--> MCP
    end

    subgraph SERVICE["Python MCP 服务"]
        SERVER[FastMCP]
        ORDER["get_order()"]
        DB[(orders.json)]
        SERVER --> ORDER --> DB
    end

    SDK <-->|stdio / JSON-RPC| AS
    MODEL <-->|Responses API| DS[DeepSeek]
    MCP <-->|stdio / MCP| SERVER

    style LOOP fill:#d4edda,stroke:#28a745,stroke-width:3px
    style HISTORY fill:#dbeafe,stroke:#2563eb
```

各个组件的职责现在就非常清晰了。

| 组件 | 职责 |
|---|---|
| Python 业务应用 | 定义 Agent 要解决什么问题 |
| Codex Python SDK | 以编程方式控制 Codex |
| Codex App Server | 对外提供会话、任务和事件接口 |
| Codex Core | 管理上下文、推进 Agent Loop、调度工具 |
| DeepSeek | 根据上下文决定下一步行动，生成回答 |
| MCP Server | 提供可执行的业务工具 |
| `get_order()` | 完成实际的订单查询 |

最后，回到我们这个 `agent-runtimes` 仓库一直在研究的那个问题。

**如何判断一个 Agent 系统的 Runtime 究竟在哪里？**

拿这个查订单的例子来说，观察模型第一次返回工具调用之后的事情就可以了。

- 谁负责调度工具执行？
- 谁负责将工具结果写回上下文？
- 谁负责发起第二次模型请求？
- 谁负责判断整个任务是否结束？

在 Codex SDK 这个示例里，我们甚至已经找到了对应的源码行。

| 核心能力 | 源码 |
|---|---|
| 调度工具 | [stream_events_utils.rs:390](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/stream_events_utils.rs#L390) |
| 写回上下文 | [session/mod.rs:4273](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/mod.rs#L4273) |
| 再次请求模型 | [turn.rs:658–663](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L658-L663) |
| 判断是否继续 | [turn.rs:737](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L737) |

它们全部位于 Codex 的 Rust Core 中。

这也是为什么即使我们把底层大模型换成了 DeepSeek，把工具换成了自己编写的 Python 订单查询函数，**我们使用的 Agent Runtime 依然是 Codex。**

## Claude Agent SDK 和 Codex SDK，哪些设计相同，哪些不同？
{: #compare-with-claude-agent-sdk }

把[上一篇的 Claude Agent SDK](/posts/2026/12/31/claude-agent-sdk-step-by-step/) 换成 Codex SDK，有件事挺有意思。**最外面提交问题、接收消息的代码要改，最里面的业务函数可以一行不动。连中间跑着的模型都可以是同一个。**

那我们到底换掉了什么？

先把[上一篇的架构图](/posts/2026/12/31/claude-agent-sdk-step-by-step/#最后从架构角度重新认识-claude-agent-sdk)和[这篇的架构图](#回头看codex-sdk-到底是什么)放在一起，沿着运行时对外的三条连接看。

| 从哪里看 | 同在哪里 | 异在哪里 |
|---|---|---|
| 应用怎样控制 Agent | 都由运行时执行任务，应用可以在执行中和它交互 | Claude 围绕客户端和消息组织交互。Codex 用 Thread、Turn 和 Item 分别表示会话、任务和其中的执行项 |
| 运行时怎样调用工具 | 都选了 MCP，遵循同一套工具发现和调用规范 | 上一篇让 Claude Code 回调应用里的工具服务，本文让 Codex 启动独立的工具服务 |
| 运行时怎样请求模型 | 都要把工具定义翻译给模型，把执行结果带回下一次请求 | Claude Code 适配 Messages，Codex 适配 Responses。指令怎么组合、工具怎么命名、结果怎么表示都有差别 |

仔细看下去，**“同”还有不同的来由**。`tools/list` 是 MCP 规范约定的操作。两套 SDK 都在后台接收消息，是因为都要解决多个调用方共用一条连接的问题。至于退出后都没有留下可恢复的会话，原因就简单多了。我们在两个示例里都关掉了历史记录的持久化。

怎么分辨？换个支持工具的 MCP 客户端，列工具还得用 `tools/list`。换个 SDK，接收消息的办法就可以变。想保留会话，连 SDK 都不用换，让应用开启持久化并保留会话目录就行。

### 应用能控制什么？从一次调用到一段会话

两边都把**提交输入、观察进度、取得结果、中途干预**分开了。一次普通函数调用可以等到返回再处理。Agent 可能运行几分钟，中途还可能反过来等用户做决定。应用得有办法在任务结束前就和它打交道。

| 应用想做什么 | Claude Agent SDK | Codex SDK |
|---|---|---|
| 简化调用 | 顶层 [`query()`](/posts/2026/12/31/claude-agent-sdk-step-by-step/#65-query-和-claudesdkclient-有什么区别) 替你管理一次连接，仍然交回消息流 | [`thread.run()`](#58-如果我只想要最终结果呢) 替你消费事件，整理出最终结果 |
| 保留控制权 | 在 [`ClaudeSDKClient`](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/client.py#L28-L46) 上发送输入、读取回复 | 在 Thread 上提交输入，拿到[可以单独操作的 Turn](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/docs/api-reference.md#L260-L287) |
| 继续对话 | 复用客户端，下一次回复仍在同一个会话里 | 复用 Thread，上一轮结束后可以在其中开启新 Turn |
| 停止当前工作 | 让 [`client.interrupt()`](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/client.py#L308-L312) 中断当前回复 | 让 [`turn.interrupt()`](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L865-L877) 中断指定任务 |

**Claude 的快捷入口省掉了连接管理，Codex 的快捷入口省掉了事件汇总。** 所以用 `query()` 提交一次独立任务，仍然可以边跑边读。用 `run()` 直接拿到结果，也可以复用原来的 Thread 接着聊。

**用户在执行中又发来一句话，这句话该算在哪次任务里？** 两边都允许追加输入，应用可以从两个方向确认它的归属。

- Claude 的流式输入可以给消息附上 UUID。收到结果时，应用可以[回看本轮接收了哪些带标识的输入](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L1798-L1824)。这很适合回答“刚才连发的几句话，哪些被一起处理了”。直接传字符串时没有这些 UUID。
- Codex 的 `steer()` 在发送时就指定目标 Turn。任务 A 结束、任务 B 接着启动，给 A 的那条补充要求迟到了怎么办？Core [发现目标和当前任务不一致就拒绝追加](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn_input.rs#L1029-L1045)。只知道会话 ID，分不清同一会话里的 A 和 B。

围绕一个客户端组织交互，写连续对话很自然。把任务显式交给应用管理，多了一个要保存的对象，也方便一个界面同时跟踪多个任务。一个关心**哪些输入被这次执行接收了**，另一个还能限定**这条输入只准交给哪次执行**。

### 为什么都要启动一个程序？哪些东西值得让不同客户端共用？

如果 Python SDK、TypeScript SDK、终端和 IDE 各写一份 Agent Loop，改一次上下文压缩、工具审批或者任务中断逻辑，就得让几份实现一起改，还得保证行为一致。

[Anthropic 把 Claude Code 已经实现的工具、上下文管理和执行循环开放给 SDK](https://code.claude.com/docs/en/agent-sdk/overview)。[OpenAI 介绍 App Server 的由来时](https://openai.com/index/unlocking-the-codex-harness/)也提到，起点就是让不同产品复用同一套 Codex。

这是两家共同的工程决定。再看它们怎么把这套运行时交到 Python 开发者手里。

| 设计问题 | Claude Agent SDK | Codex SDK |
|---|---|---|
| 用户装了 SDK，到哪儿找可执行文件 | [包里自带 Claude Code](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/README.md#L11-L18)，可以另选本地程序 | [安装配套版本的 CLI 二进制包](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/uv.lock#L364-L381)，也可以指定路径 |
| 本地怎样启动 | [启动 `claude` 子进程](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/transport/subprocess_cli.py#L828-L836)，用标准输入输出收发逐行 JSON | [启动 `codex app-server` 子进程](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/client.py#L246-L281)，在标准输入输出上收发 JSON-RPC 消息 |
| 第一次握手做什么 | [登记回调等配置，并确认运行时支持相应行为](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L374-L417) | [声明客户端能力，取得运行时版本，确认初始化完成](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/client.py#L304-L325) |
| 为什么连接要能双向发请求 | Claude Code 可能反过来要求 Python 执行工具、调用钩子或询问权限 | App Server 除了回答请求和推送事件，也可以[主动向客户端发出需要答复的请求](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/client.py#L863-L879) |

**把运行时做成可执行文件，解决了跨语言接入和本地部署两个问题。** 约定好消息格式，Python 就能调用另一种语言写的程序。用户也不用先部署一个常驻服务。代价是 SDK 要处理进程启动、版本匹配、序列化和意外退出。随包提供配套程序、启动时先握手，正好能减少版本不匹配带来的问题。

**复用运行时和单独启动进程，又是两件事。** Python 启动的那个 `codex` 进程里，[App Server 接收请求，Core 负责执行](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/app-server/src/message_processor.rs#L381-L394)。App Server 把客户端请求转换成 Core 的操作，再把内部事件转成对外通知。多了这一层转换，Core 调整内部实现时，各个界面就不必跟着改。

同一版本里，[Rust 写的终端界面和 `codex exec` 可以在进程内接入 App Server](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/app-server-client/README.md#L3-L43)，连线从标准输入输出换成了内存通道，管理会话和任务的那套接口照样可以复用。

### 进程、会话和历史，哪些能共用，哪些必须分开？

两篇的业务代码都没有自己维护一份 `messages` 列表。用户继续提问时，由运行时把前面的交互组织进下一次模型请求。应用不用每轮重传历史，但要弄清楚**复用什么才能接着聊，退出后还能不能接着聊**。

| 要保留什么 | Claude Agent SDK | Codex SDK |
|---|---|---|
| 会话默认配置 | 把[角色、工具和权限策略](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/claude-sdk/agent.py#L48-L65)集中交给客户端 | 进程提供默认值，各个 Thread 可以[分别覆盖模型、目录和执行策略](#31-为什么需要再次配置模型和工作目录) |
| 现在还在聊的上下文 | [同一客户端连续追问](/posts/2026/12/31/claude-agent-sdk-step-by-step/#63-上下文到底是谁维护的)，由 Claude Code 维护历史 | 一个 App Server 可以同时管理多个 Thread，复用进程时仍然能分开保存各段对话 |
| 退出后还要用的历史 | 用 [`resume`](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L2495-L2507) 找回已有会话 | 用 [`thread_resume()`](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L466-L486) 恢复已有 Thread |
| 从同一段历史尝试另一条路 | 恢复时可以[分叉成一个新会话](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L2711-L2724) | 可以[从已有 Thread 分叉](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L507-L529)，得到新的 Thread |

客户端和一段对话放在一起管理，创建和清理都直观。多段对话共用一个进程，可以摊薄启动开销，配置却要分清作用范围。比如想给每段对话换一个工作目录，就不适合只改进程的默认值。**会话历史彼此独立，也不意味着操作系统给它们划了不同的权限。**

两篇还故意做了同一个选择。[Claude 示例关闭了会话持久化](/posts/2026/12/31/claude-agent-sdk-step-by-step/#为什么我们当前的-demo-无法直接恢复会话)，[Codex 示例创建了临时 Thread](#35-ephemeral是否持久化会话)。这样每次实验从空白开始。当前进程里照样能连续追问，进程退出、历史被清理之后，手里只有一个 ID 就没法恢复了。

再往前想一步。分叉能让两段对话从同一段历史出发，但已经调用过的外部系统不会跟着分叉。**会话能恢复的是对话历史，工具造成的业务变更要由业务系统自己管理。**

### 工具接入，哪些是 MCP 定下来的，哪些可以自己选？

两边都用 MCP，是为了让运行时不必为每个业务函数写一套专用的调用逻辑。选了 MCP 之后，有些地方就应该长得一样。

| 在两篇文章里都看到了什么 | 这里的“同”从哪里来 |
|---|---|
| 正式调用前先交换版本和能力 | [MCP 的初始化流程](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)规定了双方怎样建立会话。前一次握手是 SDK 和运行时协商控制能力，这一次是运行时和 MCP 服务协商工具能力。两次握手甚至可以走同一条物理管道 |
| 能列出工具，拿到名称、说明和参数定义 | [MCP 工具规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)定义了 `tools/list` 和 `inputSchema`。这里用了 JSON Schema，所以服务端用什么语言实现，客户端不需要知道 |
| 调用时传工具名和参数，服务端用统一的结果格式答复 | 同一份规范定义了 `tools/call`。服务端的函数怎么注册、在哪个进程里执行，留给实现选择 |

#### 谁来维护工具的参数定义？

上一篇用 [`@tool`](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/claude-sdk/claude_mcp.py#L14-L26) 显式声明参数，SDK [按生成的 Schema 校验后把参数字典交给函数](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/__init__.py#L620-L641)。好处是对外的工具接口可以单独设计，代价是参数声明和函数实现要保持一致。

这一篇让 [FastMCP 从 Python 函数签名生成参数定义](#第二步注册工具)。类型写一次，既用于本地函数，也用于向外描述工具。省掉了重复声明，改动函数参数名却可能同时改掉模型看到的接口。

**模型拿到的是工具名称、说明和参数定义，函数对象留在真正执行它的进程里。**

#### 同样用 MCP，为什么一边有两个进程，另一边有三个？

```mermaid
flowchart TB
    subgraph A["上一篇 · 进程内 MCP"]
        direction TB
        P["① Python 应用<br/>SDK 和 MCP 服务"]
        C["② Claude Code<br/>Agent Loop 和 MCP 客户端"]
        P -->|启动| C
        C -.->|通过 SDK 回调工具| P
    end
    subgraph B["本文 · stdio MCP"]
        direction TB
        Q["① Python 应用<br/>SDK"]
        R["② Codex App Server<br/>Core 和 MCP 客户端"]
        S["③ 工具进程<br/>MCP 服务"]
        Q -->|启动| R
        R -->|启动| S
        R -.->|直接调用工具| S
    end
```

看注册时交出去的东西，就知道该沿哪条箭头找工具了。

- **上一篇交给 SDK 的是[服务实例](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/client.py#L169-L174)。** Python 函数和它引用的对象都留在应用进程里。Claude Code 用自己的[控制请求包装 MCP 消息](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L711-L743)，通过原来的连接回调 Python。省掉了独立的工具进程，Claude Code 和 Python 之间仍有一次来回。
- **本文交给 Codex 的是[启动命令](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L20-L32)。** 这里选择了 MCP 的 [stdio 传输方式](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports#stdio)。一旦选了这种方式，规范就约定由客户端启动服务子进程，沿管道收发消息。于是 Codex 又启动了第三个进程。同一个服务可以连续处理多次调用。

**进程内的好处是复用应用状态。** [工具可以直接使用应用里的对象](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/__init__.py#L517-L527)，比如已经建好的连接池和缓存。部署、调试都方便。相应地，工具和应用共享运行环境，执行期间 [SDK 还得一直能响应回调](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L1096-L1106)。

**把工具独立出来，方便复用的是工具本身。** 看一下[服务开头的注释](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/shared/order_mcp.py#L1-L5)，Codex、DeepSeek Harness 和 Pi 用的就是同一个程序。工具可以自己选语言和依赖，代价是要管理额外进程的启动、退出和故障，依赖的状态也要显式传入或者自行获取。

[Claude 也能启动外部 MCP 服务](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/README.md#L183-L197)，[Codex 也能连接已有的 HTTP 服务](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/codex-mcp/src/rmcp_client.rs#L1506-L1558)。所以，**两篇里进程数的差别来自接入方式。** 想直接使用应用里的对象，进程内接法更方便。想让多个运行时共用同一个工具，独立服务更容易复用。

还有一个反过来的问题。既然 MCP 足以让 Agent 调用工具，为什么应用控制 Agent 还要专门做一套接口？OpenAI 最早确实试过[把 Codex 当作 MCP 服务接给 VS Code](https://openai.com/index/unlocking-the-codex-harness/)。调用一个工具，应用通常关心参数和返回值。把整个 Agent 嵌入 IDE，应用还要管理会话、展示每个动作、接受审批、向指定任务追加要求。这些概念直接做成 App Server 接口，客户端用起来就自然得多。

### 模型接入，同一个工具为什么到了模型面前又变了样？

从 MCP 服务拿到工具定义，运行时还得把它翻译成模型接口认识的形式。模型选中工具以后，再沿相反方向翻译回来。两边都做了这两次转换。

| 运行时要解决的问题 | Claude Code | Codex Core |
|---|---|---|
| 模型请求发给谁 | 本例[配置 Claude Code 使用的模型地址和凭据](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/claude-sdk/agent.py#L20-L35)，发 Messages 请求 | 本例[定义模型提供方、地址、凭据来源和协议](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L49-L59)，发 Responses 请求 |
| 业务要求怎么和基础指令组合 | 上一篇传入自定义 `system_prompt`。SDK 也支持[沿用默认提示词并追加内容](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L2455-L2467) | 本文用 [`developer_instructions`](#32-developer_instructions设置-agent-的角色) 在 Codex 基础指令上补充业务要求 |
| 两个服务恰好有同名工具怎么办 | [把服务名拼进工具名](/posts/2026/12/31/claude-agent-sdk-step-by-step/#43-第一次请求大模型)，得到 `mcp__orders__get_order` | [保留服务命名空间](#45-大模型是怎么知道这些工具的)，在 `mcp__orders` 下定义 `get_order` |
| 多个结果怎么和原调用配对 | [`tool_use` 的 ID 和 `tool_result` 的 `tool_use_id`](/posts/2026/12/31/claude-agent-sdk-step-by-step/#45-第二次请求大模型) 相同 | [`function_call` 和 `function_call_output`](#第二次请求到底发送了什么) 沿用同一个 `call_id` |

两种接法对应用的要求也不同。上一篇用的模型服务已经兼容 Messages，给 Claude Code 换一组环境变量就能接入。本文在 Codex 里给模型提供方起了一个名字，多写了一段配置，后面就能按名字选用这组地址、协议和凭据来源。

再看工具重名的问题。把服务名拼进去，可以用一张扁平的工具表。用命名空间，可以保留工具的分组，但中间的模型网关也得理解这层结构。**MCP 约定的是工具服务交给运行时什么，模型接口决定运行时再交给模型什么。**

再看最后一行。**同一个工具连续调用两次，光看工具名，谁知道哪个结果该交给哪次调用？** 所以两个模型接口都保留了调用 ID。沿途还能碰到别的 ID。MCP 的请求 ID 把工具服务的答复配给请求，模型的调用 ID 把工具结果配给模型提出的调用。运行时得把这两件事都办好。

这样一来，即使用同一个 DeepSeek 模型、同一段业务提示词、同一批 MCP 工具，最后送到模型面前的内容仍然可能不同。换模型服务时，只测一问一答能否跑通远远不够。还得看工具定义能否发出去，模型返回的调用能否找到正确的工具，结果又能否带进下一次请求。

### 同样写着“只读”，到底是谁在限制谁？

从模型给出调用意图，到程序真的访问数据，中间还有几道判断。两边都把这些判断拆开了，因为负责做决定的人不一样。

| 谁在做决定 | Claude 这边 | Codex 这边 |
|---|---|---|
| 应用给模型提供哪些选择 | [选择内置工具、注册 MCP 服务](/posts/2026/12/31/claude-agent-sdk-step-by-step/#23-工具配置) | 本例通过 [`enabled_tools`](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/codex-sdk/agent.py#L24-L32) 筛选服务开放的工具 |
| 运行时是否直接放行 | [`allowed_tools` 预先批准指定调用](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L2433-L2448)，其余按权限策略处理 | 按工具和策略[判断是否需要额外审批](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/mcp_tool_call.rs#L2893-L2920)，再看审批策略允许怎么处理 |
| 执行代码能访问什么资源 | 进程内工具共享 Python 应用的执行环境，实际能力还取决于工具拿到的凭据 | [沙箱限制本地命令](#33-sandbox设置执行权限)，独立的 MCP 服务还要按自己的身份和资源权限执行 |

这就能解释为什么把 `allowed_tools` 直接翻译成 `enabled_tools` 会出错。一个解决“能否免确认”，另一个解决“能否选到”。也能解释为什么两篇都把角色要求写进提示词，又都另外配了工具和权限。模型可以遵循指令，真正访问资源的程序还得执行授权检查。

这里还有一个很有意思的交叉点。两个示例都给工具标了 `readOnlyHint`。

- **规范约定了含义。** [MCP 明确把它定义为提示](https://modelcontextprotocol.io/specification/2025-11-25/schema#toolannotations)。工具提供方声明自己只读，并不能阻止代码写入数据。
- **运行时选择怎么用。** [Claude Code](https://code.claude.com/docs/en/agent-sdk/agent-loop#parallel-tool-execution) 和 [Codex Core](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/tools/handlers/mcp.rs#L187-L199) 都能据此允许只读调用并发执行。本文的 Codex 默认审批逻辑还会参考它来判断[是否需要额外确认](#34-approval_mode设置审批策略)。

同一个标记，在工具协议里是一项声明，在调度器里影响并发，在审批逻辑里又可能影响放行。它始终代替不了数据源真正的只读权限。

### 都有流式输出，为什么一边读消息，一边订阅事件？

两边都有文本增量，也都能观察完整的工具调用。真正影响应用怎么写的，是各自用什么单位来组织执行过程。

| 要展示什么 | Claude Agent SDK | Codex SDK |
|---|---|---|
| 一段对话 | [Message 表示消息，Block 表示其中的内容](/posts/2026/12/31/claude-agent-sdk-step-by-step/#54-block-都有哪些类型)。同一次模型回复可能拆出多条消息 | [Thread 包含多次 Turn，一次 Turn 包含多个 Item](#54-实际跑一次看看有哪些事件)。每个 Item 代表这段执行过程中的一项工作或产出 |
| 工具进度 | 把助手消息里的调用和后续消息里的结果[按调用 ID 配起来](/posts/2026/12/31/claude-agent-sdk-step-by-step/#56-如何将工具调用和工具结果关联起来) | [按 Item ID 更新同一项的开始和完成状态](#55-如何解析这些事件) |
| 逐字生成的回答 | [启用部分消息](/posts/2026/12/31/claude-agent-sdk-step-by-step/#58-顺便说一下流式输出是什么意思)，单独读取流事件 | [订阅文本增量](#56-如何实现类似-chatgpt-的逐字输出)，完成时还能拿到完整消息 |

Claude 的表达贴近对话，顺着消息往下读，很容易看出模型说了什么、工具反馈了什么。想画一张持续更新的任务卡片，应用要把不同消息配起来。Codex 的表达贴近任务进度，更新卡片很顺手。想还原一段干净的对话，就要把同一个 Item 的多次更新合并起来，避免把增量和全文打印两遍。

#### 同一条管道里，谁该读哪条消息？

假如应用在读回答，SDK 又在等审批回复，两边同时去读子进程的标准输出，谁也不能保证下一行恰好是自己要的。**两个 SDK 都安排了一个后台读取者，再把消息分给不同的接收方。**

- Claude SDK 用[后台异步任务](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L419-L422)读消息。[控制请求单独处理](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L466-L472)，[普通消息交给应用](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L559-L560)。即使界面只想展示最终回答，SDK 也能响应 Claude Code 发回来的工具请求。
- Codex SDK 用[后台线程统一读取](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/client.py#L855-L879)，[按请求 ID 找到等待答复的调用方，按 Turn ID 找到进度订阅者](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/_message_router.py#L69-L76)。还得处理一个先后顺序问题。刚提交任务，应用还没拿到 Turn ID，进度已经到了怎么办？SDK [从发出请求时就开始缓存，等 ID 回来再绑定订阅](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/_message_router.py#L145-L175)。

这就能解释两篇里做过的实验了。[上一篇让应用暂时不读消息](/posts/2026/12/31/claude-agent-sdk-step-by-step/#46-回到之前关于-yield-和-receive_response-的问题)，[本文让应用暂时不读事件](#57-如果-python-暂时不读事件会发生什么)，两边的工具都照常执行了。应用可以暂缓展示，代价是 SDK 得管好队列和连接。比如 Claude SDK 的[这条队列有容量上限](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L258-L261)，一直不读也可能把后台任务堵住。

### Agent Loop 里面，模型和运行时各自做哪些决定？

在两套系统里，应用都可以只提交一次问题。模型每次只看当时收到的上下文，决定要回答还是调用工具。**运行时掌握的状态更多。它知道哪些操作获准了、哪些调用还没回来、用户有没有追加输入，也知道什么时候应该停。**

把 [Claude Code 的执行过程](/posts/2026/12/31/claude-agent-sdk-step-by-step/#47-完整的-agent-执行过程) 和 [Codex Core 里的循环](#62-找到真正的-agent-loop)叠在一起，有几处很值得细看。

#### 工具能不能并发，结果又按什么顺序写回？

两边都允许满足条件的只读工具并发执行。原因很直接，两个互不依赖的查询没必要互相等。涉及修改状态时，并发却可能改变结果，所以运行时还要考虑工具的性质。

**执行顺序和写回顺序又可以分开设计。** Codex 在这条路径上[并发调度符合条件的调用，按入队顺序收集结果](#65-多个工具调用是如何执行的)。这样模型看到的历史比较稳定，代价是后一个结果即使先回来，也可能要等前一个结果才能写回。Claude 的公开说明能确认[并发规则](https://code.claude.com/docs/en/agent-sdk/agent-loop#parallel-tool-execution)，单凭 SDK 收到消息的顺序，还看不出它内部怎样排列结果。

#### 工具返回的内容，下一次模型请求能看到多少？

拿到一个工具结果后，有三份内容很容易被当成同一份。工具实际返回了什么，应用能看到什么，模型下一次能读到什么？

| 要解决的问题 | Claude Code | Codex Core |
|---|---|---|
| 单次工具返回的内容太大 | 按[官方说明](https://code.claude.com/docs/en/mcp#mcp-output-limits-and-warnings)，成功且不含图片的超限结果会保存到文件，在对话里留下路径 | 本文的 [MCP 结果处理逻辑](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/tools/context.rs#L242-L277)可以把原始结果交给工具钩子，写进模型上下文前则按 token 预算裁剪 |
| 很多次交互累积起来太长 | [自动压缩较早的对话](https://code.claude.com/docs/en/agent-sdk/agent-loop#automatic-compaction)，消息流里会标出压缩发生的位置 | [检查当前窗口用量和是否还要继续执行](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L787-L819)，在满足条件时压缩历史 |
| 应用要回看历史 | SDK 能[读取已保存的会话](https://code.claude.com/docs/en/agent-sdk/sessions)，也能[单独查看当前上下文各部分占用](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/client.py#L504-L519) | [恢复 Thread 时是否把历史返回给客户端](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/api.py#L482-L486)，与 [Core 怎样从历史构造模型输入](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L2063-L2094)分开控制 |

留一个文件路径，可以在有读取能力时按需取回细节。直接裁剪能限制当次请求的开销，但被裁掉的内容就不在这次输入里了。压缩历史也可能丢失早期细节。**所以看到界面上还留着原文，不能据此判断模型这次也看到了原文。**

#### 模型已经回答了，运行时还会继续吗？

两边的正常路径都很相似。工具执行完，运行时把结果写回上下文，再请求模型。模型给出回答、没有待处理的工作，这次执行就可以结束了。

两个方向的例外最能说明为什么要把这个决定留给运行时。

- **模型还想继续，运行时可以停。** Claude Code 可以按[轮次和预算限制](https://code.claude.com/docs/en/agent-sdk/agent-loop#turns-and-budget)结束执行。[上一篇的轮次上限实验](/posts/2026/12/31/claude-agent-sdk-step-by-step/#情况二超过最大运行轮次)里，工具已经被请求了，模型还来不及根据结果生成回答，任务就结束了。
- **模型刚回答完，运行时也可能还要继续。** 回到开头的 `steer()`。用户在任务执行中追加了要求，Codex 接收时要核对 Turn ID，准备结束时还会[检查有没有已经收到、尚未处理的输入](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/session/turn.rs#L722-L737)。外面看只是 SDK 多了一个操作，里面却可能因此多走一轮循环。

再看两篇里都有的 `turn` 这个词。Claude 的结果里有运行时报告的 `num_turns`，Codex 的 Turn ID 标识应用正在跟踪的那次任务。[同一个 Codex Turn 里，模型可以被请求两次，也可以被请求三次](#69-再做一个实验验证这个循环)。要比较模型调用次数，直接数模型服务收到的请求，拿消息条数、工具次数或者两边名字相似的字段来比，都会混淆这些不同的工作单位。

### 谁来判定失败？工具、任务和业务结果各有一层

两套系统都可能查不到某个对象，也都可能在工具已经成功执行之后，整轮任务仍然失败。把这些情况统统变成一个异常，应用就很难决定该向用户解释、交给模型修正，还是结束执行。

| 哪一层在报告问题 | 两边怎样处理 | 为什么分开 |
|---|---|---|
| 工具正常执行，但业务上没有结果 | [上一篇的函数返回 `is_error`](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/sdks/claude-sdk/claude_mcp.py#L20-L26)，[SDK 把它转成 MCP 的 `isError`](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/__init__.py#L633-L639)。[本文的服务直接返回 `isError`](https://github.com/puppylpg/agent-runtimes/blob/e7ab9dcb1a7e556aaeebf74488e1f3a70e76f566/shared/order_mcp.py#L22-L28)。两边都把业务原因放进工具结果 | 调用方能读到具体原因，模型还有机会解释或者调整参数 |
| 调用工具的过程出了问题 | [MCP 区分协议错误和工具执行错误](https://modelcontextprotocol.io/specification/2025-11-25/server/tools#error-handling)。Claude 的[进程内实现](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/__init__.py#L620-L641)会把参数校验失败和处理函数异常转成工具错误结果。Codex Core [分别处理收到失败结果和调用本身出错](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/codex-rs/core/src/mcp_tool_call.rs#L1243-L1253) | “工具明确返回失败”和“没拿到可用的工具响应”需要不同的排查和恢复方式 |
| 整次任务结束 | Claude Code 发来 [`ResultMessage`](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L1766-L1797)。Codex 发来 [`turn/completed`](#-确认整个-turn-成功结束)，SDK 还可以[把事件汇总成 `TurnResult`](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/_run.py#L102-L135) | 执行结束、拿到文字和任务成功是三个判断 |

两边各有一个很容易误判的地方。上一篇模拟模型返回 HTTP 400 时，[`subtype` 仍然是 `success`，但 `is_error` 为真](/posts/2026/12/31/claude-agent-sdk-step-by-step/#情况三模型-api-请求失败)。本文中断任务时，工具已经执行完，也收到了 `turn/completed`，里面的状态却是 `interrupted`。如果走 `run()` 这条聚合路径，Codex SDK 还会[把 `failed` 转成异常](https://github.com/openai/codex/blob/3d86e43b075adeba2193ec5c22ac92f55afd82e6/sdk/python/src/openai_codex/_run.py#L60-L65)。

最后还有一个判断，两个运行时都替不了应用。任务顺利结束，回答里确实有个金额，能不能就认定算对了？要是业务要求每一笔金额都可追溯，应用还得核对工具返回的数据和最终回答。

回头再看，前面好几处差异其实是连在一起的。

**Claude Agent SDK 把一段对话交给应用。** 在同一个客户端上接着发消息，顺着消息读到工具调用和结果，要打断就中断当前回复。**Codex SDK 还把对话里正在执行的那次任务单独交给了应用。** 有了 Turn，进度就有了订阅对象，中断和追加输入就有了明确的目标。再往下一层，有了 Item，界面就知道该更新哪一项工作。这些 API 放到一起，比单独看任何一个方法都更能说明两套 SDK 的设计取向。

到了 Agent Loop 里面，两边又要回答同样的问题。**模型根据上下文提出下一步，运行时决定能否执行、怎样调度、把多少结果带回去、还要不要再问一次模型。** MCP 让工具可以跨运行时复用，却没有规定这些决定该怎么做。这也就解释了开头那个现象。模型和业务函数都可以不换，换掉中间这套运行时，Agent 的行为仍然可能改变。
