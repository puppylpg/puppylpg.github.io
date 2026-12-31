---
title: "Claude Agent SDK 分步入门"
date: 2026-12-31 01:33:51 +0800
categories: [tech]
tags: [claude-code, claude-agent-sdk, agent, agent-loop, mcp, python, deepseek]
description: "用 Python 写一个查订单的 Agent，跟着一次提问看 Claude Code 怎样调用工具、把结果交回模型，再用同一个客户端继续追问。"
---

> 请查询 DEMO-1001 和 DEMO-1002，分别说明商品、金额和订单状态，并计算两笔订单的合计金额。

两笔订单要查两次，查完还得把结果交给模型。打开 [`main.py`](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/main.py#L91-L102)，只看到一次 `await run_order_agent(...)`。再往这个函数里翻，连 `get_order()` 都找不到。谁在查订单？谁在拿着结果第二次请求模型？

我们就沿着 [agent-runtimes 里的订单查询 Demo](https://github.com/puppylpg/agent-runtimes/tree/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk)，一步步学 Claude Agent SDK。

| 步骤 | 学习内容 | 对应代码 |
|---|---|---|
| 01 | 如何发起一次 Agent 调用 | [`agent.py`](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/agent.py#L68-L91) |
| 02 | 如何配置 Agent，为什么能使用 DeepSeek | [`ClaudeAgentOptions`](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L2430) |
| 03 | 如何定义和注册自己的工具 | [`claude_mcp.py`](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/claude_mcp.py#L14-L32) |
| 04 | Agent 如何自动执行工具、多轮调用模型 | Claude Code 运行机制 |
| 05 | 如何接收和处理执行过程中的消息 | [`show_event()`](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/main.py#L27-L41) |
| 06 | 如何获取最终结果、处理异常和多轮会话 | [`ResultMessage`](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L1766) |

1. Table of Contents, ordered
{:toc}

示例使用 Python 3.12，[项目锁定的 Python SDK](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/pyproject.toml) 是 0.2.189，随包附带 [Claude Code 2.1.332](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_cli_version.py#L3)。下面的代码大多是从函数中摘出的片段，带 `await` 的片段放在 `async def` 里读。最后有一份可以连问两次的完整例子。

想边看边试，可以在仓库根目录执行下面几行。

```bash
cd sdks/claude-sdk
uv sync --locked
uv run --locked python main.py --mock_llm
```

`--mock_llm` 只检查配置和进程内的订单工具，跳过了 Claude Code 和模型。要看到完整问答，先按[运行说明](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/docs/running.md#配置-deepseek)配置 DeepSeek，再去掉 `--mock_llm`。真实请求会把问题和查到的订单数据发给模型服务，并消耗 API 额度。示例中的订单都是虚构的。

## 第一步　如何发起一次 Agent 调用

先打开 [main.py:92](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/main.py#L92)。

```python
config = load_deepseek()
prompt = " ".join(args.prompt).strip() or SCENARIO["defaultPrompt"]

async with asyncio.timeout(180):
    result = await run_order_agent(
        prompt,
        api_key=config.api_key,
        model=config.model,
        base_url=config.anthropic_base_url,
        on_message=show_event,
    )
```

这里的 `run_order_agent` 是我们自己封装的函数。真正调用 SDK 的地方在 [agent.py:84](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/agent.py#L84)。

先去掉业务逻辑，剩下 SDK 最核心的用法。

```python
from claude_agent_sdk import ClaudeSDKClient

async with ClaudeSDKClient(options=options) as client:

    await client.query("帮我查询 DEMO-1001 订单")

    async for message in client.receive_response():
        print(message)
```

就这三步。

### 1.1 创建客户端

```python
async with ClaudeSDKClient(options=options) as client:
    ...
```

进入 `async with` 时，SDK 会在本地启动一个 Claude Code 子进程，并建立通信连接。

退出时自动关闭连接、清理子进程。至于它启动的是哪一份 `claude`，可以看[从安装包里找 Claude Code 的过程](/posts/2026/12/30/agent-runtime-sdk-sandbox/)。

这里的 `options` 决定了使用什么模型、有哪些工具、系统提示词是什么，我们下一步讲。

### 1.2 发送问题

```python
await client.query("帮我查询 DEMO-1001 订单")
```

这里有一个非常重要的细节。

**`client.query()` 只负责提交问题，返回值是 `None`。**

提交之后，Claude Code 就可以开始执行任务了。

### 1.3 接收消息

```python
async for message in client.receive_response():
    print(message)
```

一次 Agent 调用会产生多条消息。

以查询订单为例，简化后的消息流可能是这样。

```text
SystemMessage       → Agent 初始化完成
AssistantMessage    → 模型决定调用 get_order
UserMessage         → 工具返回订单数据
AssistantMessage    → 模型生成自然语言回答
ResultMessage       → 本次任务结束，返回结果和统计信息
```

`receive_response()` 会持续接收消息，直到收到 `ResultMessage`，包括这条消息本身。[官方 SDK 文档](https://code.claude.com/docs/en/agent-sdk/python#claudesdkclient)

### 1.4 一次提问，谁在做什么？

```mermaid
sequenceDiagram
    participant App as 你的 Python 代码
    participant SDK as Claude Agent SDK
    participant CC as Claude Code 子进程
    participant LLM as DeepSeek

    App->>SDK: 进入 ClaudeSDKClient 会话
    SDK->>CC: 启动子进程，建立连接
    App->>SDK: client.query(prompt)
    SDK->>CC: 提交问题
    App->>SDK: 遍历 client.receive_response()

    loop Agent 执行循环
        CC->>LLM: 请求模型
        LLM-->>CC: 返回回答或工具调用请求
        CC->>CC: 按需调度工具
        CC-->>SDK: 返回过程消息
        SDK-->>App: 逐条交给应用
    end

    CC-->>SDK: ResultMessage
    SDK-->>App: 交出 ResultMessage，结束迭代
```

在这个 Demo 中，三个角色的职责是分开的。

- **Claude Agent SDK** 让你的 Python 程序能够控制 Claude Code。
- **Claude Code** 负责 Agent 的执行循环、工具调度和上下文管理。
- **DeepSeek** 负责模型推理，决定调用什么工具、如何回答。

这也是为什么我们使用的是 Claude Agent SDK，底层模型却可以是 DeepSeek。

**第一步先记住一个核心用法。**

```python
async with ClaudeSDKClient(options=options) as client:
    # 发送问题
    await client.query(prompt)

    # 接收消息
    async for message in client.receive_response():
        ...
```

即使完成任务需要请求模型三次、调用工具两次，你的业务代码也只需要调用一次 `client.query()`。

### 1.5 只等 ResultMessage，能不能不调 receive_response()？

读到这里很容易有个疑问。调用 `receive_response()` 只是为了展示中间过程吗？如果我只想等最后那个 `ResultMessage` 呢？

**可以只关心最终结果，但仍然需要有人读取消息流。**

我们直接看 SDK 0.2.189 中 [`receive_response()` 的源码](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/client.py#L602-L605)，它的核心实现只有四行。

```python
async for message in self.receive_messages():
    yield message
    if isinstance(message, ResultMessage):
        return
```

看到这里就很清楚了。

| 名称 | 作用 |
|---|---|
| `client.query()` | 提交问题，返回 `None` |
| `client.receive_messages()` | 持续接收会话中的消息 |
| `client.receive_response()` | 接收本次回复的消息，遇到 `ResultMessage` 后结束 |
| `ResultMessage` | 表示本次回复结束的消息对象 |
| `show_event()` | 我们自己写的进度展示函数 |

`ResultMessage` 就在这条流里。这个版本的 `ClaudeSDKClient` 没有提供类似 `await client.get_result()` 的方法，也不能直接 `await ResultMessage`。你可以自己遍历 `receive_messages()`，在收到 `ResultMessage` 时结束。`receive_response()` 已经替你做了这一步。

所以，如果你只关心最终结果，可以这样写。

```python
async with ClaudeSDKClient(options=options) as client:
    await client.query(prompt)

    async for message in client.receive_response():
        if isinstance(message, ResultMessage):
            result = message
```

中间消息全部忽略即可。

而我们的 `run_order_agent()` 已经把这个逻辑封装好了，所以在业务层，你甚至可以直接这样写。

```python
result = await run_order_agent(
    prompt,
    api_key=config.api_key,
    model=config.model,
    base_url=config.anthropic_base_url,
)

print(result.result)
```

省掉 `on_message=show_event` 就行。内部仍然在读消息。如果只提交问题就退出 `async with`，客户端会断开连接，调用方也拿不到回答。

## 第二步　如何配置一个 Agent

现在打开 [agent.py:20](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/agent.py#L20)。

还记得上一步创建客户端的代码吗？

```python
async with ClaudeSDKClient(options=options) as client:
    ...
```

这里的 `options` 就是 Agent 的运行配置。

我们把项目中的配置精简一下，先看核心参数。

```python
from claude_agent_sdk import ClaudeAgentOptions

options = ClaudeAgentOptions(
    # 1. 模型配置
    model=model,
    env={
        "ANTHROPIC_BASE_URL": base_url,
        "ANTHROPIC_AUTH_TOKEN": api_key,
    },

    # 2. 系统提示词
    system_prompt=SCENARIO["systemPrompt"],

    # 3. 工具配置
    mcp_servers={"orders": create_order_server()},
    tools=[],
    allowed_tools=["mcp__orders__get_order"],
    permission_mode="dontAsk",

    # 4. 运行限制
    max_turns=6,
    max_budget_usd=0.5,
)
```

我们可以将这些配置分成四类。

### 2.1 模型配置

```python
model=model,
env={
    "ANTHROPIC_BASE_URL": base_url,
    "ANTHROPIC_AUTH_TOKEN": api_key,
},
```

这里可能是整个 Demo 最值得理解的地方。

为什么使用 Claude Agent SDK，却可以调用 DeepSeek？

因为 **Claude Code 使用 Anthropic Messages 协议请求模型，而 DeepSeek 提供了兼容这个协议的接口。**

```mermaid
flowchart LR
    A[Python 应用] --> B[Claude Agent SDK]
    B -->|启动并传入环境变量| C[Claude Code]
    C -->|Messages API| D[DeepSeek]
```

项目默认使用 `https://api.deepseek.com`。如果平时用 OpenAI 兼容接口，地址末尾可能还带有 `/v1`。用这个例子看一下转换关系。

| 项目配置 | Claude Code 子进程配置 |
|---|---|
| `DEEPSEEK_API_KEY` | `ANTHROPIC_AUTH_TOKEN` |
| `DEEPSEEK_MODEL` | `model` |
| `https://api.deepseek.com/v1` | `https://api.deepseek.com/anthropic` |

Claude Code 会在根地址后追加 `/v1/messages`。

```http
POST https://api.deepseek.com/anthropic/v1/messages
```

地址转换逻辑就在 [deepseek_config.py:31](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/shared/deepseek_config.py#L31)。

```python
@property
def anthropic_base_url(self) -> str:
    return self.base_url.removesuffix("/v1") + "/anthropic"
```

这也是为什么这里专门有一个 `anthropic_base_url` 属性。[DeepSeek 官方兼容协议说明](https://api-docs.deepseek.com/zh-cn/guides/anthropic_api/)

### 2.2 系统提示词

```python
system_prompt=SCENARIO["systemPrompt"],
```

这里传入的是我们在 [scenario.json](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/shared/scenario.json) 中定义的提示词，开头两句是这样的。

> 你是一个用于演示 Agent SDK 的订单查询助手，请用中文回答。涉及订单事实时，必须先调用 get_order 工具，并且只根据工具结果回答。

它定义了 Agent 的角色和行为要求。

注意区分两个参数。

| 参数 | 内容 | 什么时候传入 |
|---|---|---|
| `system_prompt` | 你是一个订单查询助手 | 创建客户端时 |
| `prompt` | 帮我查询 DEMO-1001 | 调用 `query()` 时 |

### 2.3 工具配置

```python
mcp_servers={"orders": create_order_server()},
tools=[],
allowed_tools=["mcp__orders__get_order"],
permission_mode="dontAsk",
```

这四个参数很容易混淆。

| 参数 | 作用 |
|---|---|
| `mcp_servers` | 注册外部或进程内的 MCP 工具服务 |
| `tools` | 配置 Claude Code 的内置工具，空列表表示关闭内置工具 |
| `allowed_tools` | 预先批准指定工具的调用 |
| `permission_mode` | 决定如何处理工具调用权限 |

这里有一个值得注意的细节。

**注册工具和授权工具是两件独立的事情。**

`mcp_servers` 让 Agent 知道有哪些工具，`allowed_tools` 让指定工具可以免确认执行。`dontAsk` 则拒绝未经批准、需要询问的操作。

所以我们可以关闭 Claude Code 自带的 Bash、Read、Write 等工具，同时保留自己注册的订单查询工具。[官方参数说明](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions)

### 2.4 运行限制

```python
max_turns=6,
max_budget_usd=0.5,
```

| 参数 | 含义 |
|---|---|
| `max_turns` | 给一次提问设置 6 轮的上限 |
| `max_budget_usd` | 按 Claude Code 的费用估算限制预算 |

另外，[`main.py`](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/main.py#L95-L100) 中还设置了整个任务的时间限制。

```python
async with asyncio.timeout(180):
    ...
```

这三个参数分别从轮次、费用、时间三个角度限制 Agent 的执行。使用 DeepSeek 时，Claude Code 的费用估算不能精确代表实际账单。

### 2.5 把配置和调用放在一起

```python
# 1. 定义 Agent
options = ClaudeAgentOptions(
    model=...,
    system_prompt=...,
    mcp_servers=...,
    allowed_tools=...,
    max_turns=6,
)

# 2. 启动 Agent
async with ClaudeSDKClient(options=options) as client:

    # 3. 提交任务
    await client.query(prompt)

    # 4. 获取结果
    async for message in client.receive_response():
        if isinstance(message, ResultMessage):
            result = message
```

接下来最值得深入的就是这一行。

```python
mcp_servers={"orders": create_order_server()}
```

一个普通的 Python 函数，是怎么变成大模型可以发现和调用的工具的？先回头看一眼第一步那四行 SDK 源码，里面还有个容易忘的 Python 关键字。

## 插一问　yield 和 return 有什么区别？

`receive_response()` 里既有 `yield`，又有 `return`。如果 `return` 负责结束函数，那最后的 `ResultMessage` 到底是哪一行交给调用方的？

`yield` 是 Python 里用来实现**生成器（Generator）**的关键字。

你可以先这样理解它和 `return` 的区别。

- **`return`** 结束函数执行。普通函数可以在这里返回一个值。
- **`yield`** 交出一个结果，暂停函数执行，保留当前执行现场，下次可以从暂停的地方继续。

### 1. 先看一个简单的例子

```python
def demo():
    print("开始执行")
    yield 1

    print("继续执行")
    yield 2

    print("再次执行")
    yield 3

    print("执行结束")
```

当函数中出现了 `yield`，这个函数就变成了生成器函数。

```python
g = demo()
```

此时函数体还没有执行，只是创建了一个生成器对象。

接下来我们分几次调用它。

```python
print(next(g))
```

```text
开始执行
1
```

函数执行到 `yield 1`，把 `1` 交给调用方，然后暂停。

接着取第二个值。

```python
print(next(g))
```

```text
继续执行
2
```

注意，**它从上次暂停的位置继续执行**，所以这次只打印了“继续执行”和 `2`。

再取第三个值。

```python
print(next(g))
```

```text
再次执行
3
```

最后再调用一次 `next(g)`，就会打印“执行结束”，并抛出 `StopIteration`，表示生成器已经结束。

### 2. 为什么经常看到 yield 和 for 一起使用？

因为 `for` 循环会自动帮你调用 `next()`，并在生成器结束时停止循环。

用一个 `for` 循环就能把三个值都取出来。

```python
for item in demo():
    print(item)
```

整个执行过程如下。

```mermaid
sequenceDiagram
    participant A as 调用方
    participant G as demo 生成器

    A->>G: next()
    G->>G: 执行到 yield 1
    G-->>A: 返回 1，暂停
    A->>A: 处理 1

    A->>G: next()
    G->>G: 恢复执行到 yield 2
    G-->>A: 返回 2，暂停
    A->>A: 处理 2

    A->>G: next()
    G->>G: 恢复执行到 yield 3
    G-->>A: 返回 3，暂停
    A->>A: 处理 3

    A->>G: next()
    G-->>A: 执行结束
    A->>A: 退出循环
```

### 3. 回到 Claude Agent SDK 的源码

现在再看这段代码。

```python
async def receive_response(self):
    async for message in self.receive_messages():
        yield message
        if isinstance(message, ResultMessage):
            return
```

这里是一个**异步生成器（Async Generator）**，原理和刚才一样，只是支持异步等待消息。

结合我们的调用代码一起看。

```python
async for message in client.receive_response():
    print(message)
```

假设 SDK 收到了四条消息。

```mermaid
sequenceDiagram
    participant A as 你的应用代码
    participant R as receive_response()
    participant M as receive_messages()

    A->>R: 请求下一条消息
    R->>M: 等待消息
    M-->>R: SystemMessage
    R-->>A: yield SystemMessage
    A->>A: 处理消息

    A->>R: 请求下一条消息
    R->>M: 等待消息
    M-->>R: AssistantMessage
    R-->>A: yield AssistantMessage
    A->>A: 处理消息

    A->>R: 请求下一条消息
    R->>M: 等待消息
    M-->>R: UserMessage
    R-->>A: yield UserMessage
    A->>A: 处理消息

    A->>R: 请求下一条消息
    R->>M: 等待消息
    M-->>R: ResultMessage
    R-->>A: yield ResultMessage
    A->>A: 保存最终结果

    A->>R: 请求下一条消息
    R->>R: 判断是 ResultMessage
    R-->>A: return，结束迭代
    A->>A: 退出 async for 循环
```

### 4. 为什么要先 yield 再判断？

注意源码中这两行的先后顺序。

```python
yield message

if isinstance(message, ResultMessage):
    return
```

假设我们把顺序反过来。

```python
if isinstance(message, ResultMessage):
    return

yield message
```

那么当收到 `ResultMessage` 时，生成器就直接结束了，调用方永远拿不到这条最终消息。

所以 SDK 的设计是先把每条消息交给调用方，再判断是否应该结束。

这里的 `return` 没有携带任何返回值。[Python 异步生成器](https://docs.python.org/zh-cn/3.12/reference/simple_stmts.html#the-return-statement)也不允许使用 `return message` 这样的带值返回。

**最终结果其实也是通过 `yield` 交给你的，`return` 仅仅负责告诉调用方，这次回复读完了。**

## 第三步　如何把一个 Python 函数变成 Agent 的工具

我们接着第二步的配置，看看 [agent.py:50](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/agent.py#L50) 中的这行代码。

```python
mcp_servers={"orders": create_order_server()},
```

先建立一个整体认识。Claude Agent SDK 通过 MCP（Model Context Protocol，模型上下文协议）接入自定义工具，整个过程分为三步。

```mermaid
flowchart TD
    A["普通 Python 函数<br/>get_order()"]
    B["@tool 装饰器<br/>定义工具名称、描述、参数"]
    C["create_sdk_mcp_server()<br/>创建 MCP 服务并注册工具"]
    D["ClaudeAgentOptions<br/>将 MCP 服务接入 Agent"]
    E["模型可以发现并请求调用工具"]

    A --> B --> C --> D --> E
```

我们从最底层开始看。

### 3.1 定义一个普通的业务函数

打开 [shared/orders.py:53](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/shared/orders.py#L53)。

```python
def get_order(orderId: str) -> dict:
    """根据订单号（如 DEMO-1001）查询演示订单的商品、数量、金额和状态，金额单位为分。"""
    return lookup_order(orderId, ORDERS)
```

这是一个非常普通的 Python 函数。

传入一笔订单的编号。

```python
result = get_order("DEMO-1001")
```

这笔订单的数据如下。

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

到这一步，它和大模型、Agent、MCP 都没有关系。

那么，如何让大模型知道这个函数的存在，并且知道怎么调用它？

### 3.2 使用 `@tool` 定义工具

打开 [claude_mcp.py:14](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/claude_mcp.py#L14)。

我们先省略几个非核心参数。

```python
import json

from claude_agent_sdk import tool
from shared.orders import get_order

@tool(
    "get_order",
    get_order.__doc__,
    {"orderId": str},
)
async def claude_get_order(args: dict) -> dict:
    result = get_order(args["orderId"])

    return {
        "is_error": "error" in result,
        "content": [
            {
                "type": "text",
                "text": json.dumps(result, ensure_ascii=False)
            }
        ],
    }
```

这里分两部分来看。

#### 第一部分，告诉模型这个工具是什么

```python
@tool(
    "get_order",
    get_order.__doc__,
    {"orderId": str},
)
async def claude_get_order(args):
    ...
```

| 参数 | 含义 | 作用 |
|---|---|---|
| `"get_order"` | 工具名称 | 模型通过名称指定调用哪个工具 |
| `get_order.__doc__` | 工具描述 | 模型根据描述判断什么时候使用它 |
| `{"orderId": str}` | 输入参数定义 | 模型知道调用时需要提供什么参数 |

还记得 2.2 节的系统提示词吗？

```text
涉及订单事实时，必须先调用 get_order 工具。
```

系统提示词告诉模型什么时候应该查询订单，工具定义则进一步告诉模型如何查询。

我通过本地 MCP 客户端执行了 `list_tools()`，实际获取到的工具定义整理后如下。

```json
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
    }
}
```

如果你用过 Function Calling，应该很熟悉这样的工具定义。SDK 帮我们把 Python 类型转换成了 JSON Schema。

#### 第二部分，告诉 SDK 这个工具如何执行

```python
async def claude_get_order(args: dict) -> dict:
    result = get_order(args["orderId"])

    return {
        "is_error": "error" in result,
        "content": [
            {
                "type": "text",
                "text": json.dumps(result, ensure_ascii=False)
            }
        ],
    }
```

假设模型决定查询订单，它会生成类似这样的工具调用请求。

```json
{
    "type": "tool_use",
    "id": "toolu_001",
    "name": "mcp__orders__get_order",
    "input": {
        "orderId": "DEMO-1001"
    }
}
```

经过 Claude Code 和 SDK 的分发，里面的 `input` 就会成为我们函数里的 `args`。

```python
args = {"orderId": "DEMO-1001"}
```

随后执行实际业务逻辑。

```python
result = get_order(args["orderId"])
```

最后将查询结果转换成 MCP 工具要求的返回格式。

```python
{
    "is_error": False,
    "content": [
        {
            "type": "text",
            "text": "订单查询结果的 JSON 字符串"
        }
    ]
}
```

#### `@tool` 装饰器内部到底做了什么？

这里稍微深入一下 SDK 源码。

我看了当前项目使用的 0.2.189 版本，[`@tool` 的实现](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/__init__.py#L277-L363)简化后大致如下。

```python
def tool(name, description, input_schema):

    def decorator(handler):
        return SdkMcpTool(
            name=name,
            description=description,
            input_schema=input_schema,
            handler=handler,
        )

    return decorator
```

也就是说，经过装饰之后，`claude_get_order` 实际上已经变成了一个包含工具定义和执行函数的对象。

```python
SdkMcpTool(
    name="get_order",
    description="根据订单号查询……",
    input_schema={"orderId": str},
    handler=原来的异步函数
)
```

我也在本地验证了这一点。

```python
print(type(claude_get_order).__name__)
# SdkMcpTool

print(claude_get_order.handler.__name__)
# claude_get_order
```

**工具的描述信息和工具的执行逻辑，被封装在了同一个对象里。**

模型需要的是前者，SDK 执行工具时需要的是后者。

### 3.3 创建 MCP Server

接着看 [claude_mcp.py:29](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/claude_mcp.py#L29)。

```python
from claude_agent_sdk import create_sdk_mcp_server

def create_order_server():
    return create_sdk_mcp_server(
        name="orders",
        version="1.0.0",
        tools=[claude_get_order],
    )
```

这一步非常简单。

| 参数 | 含义 |
|---|---|
| `name` | MCP 服务名称 |
| `version` | 服务版本 |
| `tools` | 该服务提供的工具列表 |

假设以后我们还需要支持取消订单、查询物流，就可以继续扩展。

```python
return create_sdk_mcp_server(
    name="orders",
    version="1.0.0",
    tools=[
        claude_get_order,
        claude_cancel_order,
        claude_get_logistics,
    ],
)
```

当然，这几个新增工具也需要分别定义。

#### 为什么不用单独启动一个 MCP Server？

我们平常接触的 MCP Server，通常是一个独立运行的服务，通过 stdio 或 HTTP 与 MCP Client 通信。

而 Claude Agent SDK 提供了一种叫作 **In-process MCP Server（进程内 MCP 服务）** 的实现。[官方文档](https://code.claude.com/docs/en/agent-sdk/custom-tools)

它的结构是这样的。

```mermaid
flowchart TB
    subgraph Python["Python 应用进程"]
        App["你的业务代码"]
        SDK["Claude Agent SDK"]
        subgraph MCP["进程内 MCP Server · orders"]
            T["claude_get_order"]
            F["get_order 业务函数"]
            T --> F
        end
        App --> SDK
        SDK <--> MCP
    end

    subgraph CLI["独立子进程"]
        CC["Claude Code"]
    end

    LLM["DeepSeek 模型服务"]

    SDK <-->|"stdin / stdout"| CC
    CC <-->|"Messages API"| LLM
```

注意这张图中的进程边界。

- Python 应用和 MCP Server 在同一个进程里。
- Claude Code 在独立的子进程里。
- DeepSeek 在远程服务器上。

因此，我们定义工具时，无须额外启动 HTTP 服务、监听端口或者单独管理一个 MCP Server 进程。

### 3.4 将 MCP Server 注册给 Agent

现在终于回到了 [agent.py:48](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/agent.py#L48)。

```python
options = ClaudeAgentOptions(
    mcp_servers={
        "orders": create_order_server()
    },
    tools=[],
    allowed_tools=[
        "mcp__orders__get_order"
    ],
    permission_mode="dontAsk",
)
```

这里还有一个细节，为什么工具名称突然变长了？

```text
mcp__orders__get_order
```

这是 Claude Code 对 MCP 工具的命名规则。

```text
mcp__{服务注册名}__{工具名称}
```

| 服务注册名 | 工具名称 | Claude Code 中的完整名称 |
|---|---|---|
| orders | get_order | `mcp__orders__get_order` |
| orders | cancel_order | `mcp__orders__cancel_order` |
| users | get_user | `mcp__users__get_user` |

这样，即使不同 MCP 服务提供了同名工具，Claude Code 也能区分它们。

### 3.5 回头看看 main.py 中的离线测试

现在你应该能理解 [main.py:60](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/main.py#L60) 这段代码了。

```python
import json
from mcp import Client

server = options.mcp_servers["orders"]
async with Client(server["instance"], mode="legacy") as client:

    catalog = await client.list_tools()

    result = await client.call_tool(
        "get_order",
        {"orderId": "DEMO-1001"}
    )
    payload = json.loads(result.content[0].text)
```

这里用本地 MCP 客户端代替 Claude Code，真正执行了工具发现和工具调用。客户端已经连到 `orders` 服务，所以调用时只需要短名称 `get_order`。

| MCP 操作 | 作用 |
|---|---|
| `list_tools()` | 发现有哪些工具，以及每个工具的参数定义 |
| `call_tool()` | 根据工具名称和参数执行指定工具 |

从离线检查里挑一个查得到的订单号和一个不存在的订单号，结果如下。

| 订单号 | is_error | 返回结果 |
|---|---|---|
| DEMO-1001 | False | 机械键盘，299 元，待发货 |
| DEMO-9999 | True | ORDER_NOT_FOUND |

整个过程没有启动 Claude Code，也没有请求大模型。

这也说明了为什么我们可以独立测试 Agent 的工具。

### 3.6 从函数到工具用到了哪三个 API？

到这里，我们已经搞清楚了三个核心 API。

```python
# 1. 定义工具
@tool("get_order", "查询订单", {"orderId": str})
async def claude_get_order(args):
    ...

# 2. 将工具注册到 MCP Server
server = create_sdk_mcp_server(
    name="orders",
    tools=[claude_get_order],
)

# 3. 将 MCP Server 接入 Agent
options = ClaudeAgentOptions(
    mcp_servers={"orders": server},
    allowed_tools=["mcp__orders__get_order"],
)
```

不过，到这里其实还留下了一个非常有意思的问题。

**Claude Code 明明运行在另一个进程里，而我们的工具函数定义在 Python 进程里。Claude Code 是怎么跨进程找到并执行这个 Python 函数的？**

再看一眼应用代码。

```python
await client.query(prompt)

async for message in client.receive_response():
    print(message)
```

根本没有任何主动执行工具的代码。

## 第四步　Agent 是如何自动执行工具的？

我们先回到 [agent.py:84](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/agent.py#L84)。

```python
async with ClaudeSDKClient(options=options) as client:

    await client.query(prompt)

    async for message in client.receive_response():
        if on_message is not None:
            on_message(message)

        if isinstance(message, ResultMessage):
            result = message
```

这段代码中，我们没有编写任何工具调度逻辑，也没有编写反复请求大模型的循环。

那么，这些工作到底是谁做的？

为了看到完整的通信过程，我做了一个实验。Python SDK、Claude Code 子进程和订单工具都照常运行，只把模型地址指向本地的模拟服务。服务第一次按 Messages 协议返回 `tool_use`，第二次检查请求里有没有订单结果，再返回预设的回答。

这和第三步的 `--mock_llm` 有个区别。这次真的启动了 Claude Code，可以同时观察进程间的消息和发给模型的 HTTP 请求。下面几节的模型回复都是预设的，工具查到的商品、金额和状态都来自项目里的演示订单。

有个小插曲。示例沿用了项目默认的模型名 `deepseek-flash`，Claude Code 打印了 `unrecognized_model` 提示，随后照常把请求发给了本地服务。实验验证了消息怎么传递。要连接 DeepSeek，请把 `DEEPSEEK_MODEL` 设成自己实际可用的模型名。

我们跟着这次实验，逐步分析。

### 4.1 进入 async with 时，SDK 启动了后台任务

还记得这行代码吗？

```python
async with ClaudeSDKClient(options=options) as client:
    ...
```

之前我们说，进入 `async with` 时会启动 Claude Code 子进程。

实际上，它还做了一件非常重要的事情。

打开 SDK 的 [client.py 源码](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/client.py#L207-L244)，核心逻辑简化如下。

```python
# 创建用于处理通信的对象
self._query = Query(
    transport=self._transport,
    sdk_mcp_servers=sdk_mcp_servers,
    # 省略其余参数
)

# 启动后台消息读取任务
await self._query.start()

# 完成初始化
await self._query.initialize()
```

再进入 [`Query.start()`](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L419-L422)。

```python
async def start(self) -> None:
    if self._read_task is None:
        self._read_task = spawn_detached(
            self._read_messages()
        )
```

看到了吗？

**SDK 在后台启动了一个异步任务 `_read_messages()`，持续读取 Claude Code 发来的消息。**

所以，客户端初始化完成之后，整个程序的运行结构实际上是这样的。

```mermaid
flowchart TB
    subgraph Python["Python 进程"]
        subgraph App["业务协程"]
            A["client.query()"]
            B["client.receive_response()"]
        end

        subgraph SDK["SDK 后台任务"]
            C["_read_messages()"]
            D["消息队列"]
            E["工具请求处理"]
        end

        F["MCP Server"]
        G["get_order()"]

        C -->|普通消息| D
        D --> B
        C -->|工具控制请求| E
        E <--> F
        F <--> G
    end

    subgraph CLI["Claude Code 子进程"]
        H["Agent 执行循环"]
    end

    A -->|stdin| H
    H -->|stdout| C
    E -->|stdin 回传工具结果| H

    H <-->|Messages API| I["DeepSeek"]
```

这里有两类可以并发运行的任务。

| 任务 | 职责 |
|---|---|
| 业务协程 | 提交问题、读取消息、展示进度、获取最终结果 |
| SDK 后台任务 | 持续监听 Claude Code，分发消息、处理工具请求 |

理解这一点，后面的事情就容易理解了。

### 4.2 Claude Code 如何知道有哪些工具？

第三步，我们把 `orders` 注册到客户端。

```python
mcp_servers={
    "orders": create_order_server()
}
```

但是 Python 函数存在于 Python 进程的内存中，Claude Code 是另一个进程，无法直接访问这个函数。

所以 SDK 在启动 Claude Code 时，会将 MCP 服务的配置信息传递过去。

省略其他配置，留下传给子进程的部分。

```json
{
    "mcpServers": {
        "orders": {
            "type": "sdk",
            "name": "orders"
        }
    }
}
```

注意，真正的 MCP Server 实例仍然保留在 Python 进程中。[对应源码](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/transport/subprocess_cli.py#L616-L637)

随后 Claude Code 会向 Python SDK 发起 MCP 工具发现请求。

```mermaid
sequenceDiagram
    participant C as Claude Code
    participant S as Python SDK
    participant M as MCP Server

    C->>S: initialize
    S->>M: 初始化 MCP 会话
    M-->>S: 服务能力
    S-->>C: 初始化完成

    C->>S: tools/list
    S->>M: 获取工具列表
    M-->>S: get_order 的名称、描述、参数
    S-->>C: 返回工具定义
```

只看 MCP 相关消息，实验中捕获到的通信顺序是这样的。

```text
CLI → SDK   mcp_message  initialize
SDK → CLI   control_response  success

CLI → SDK   mcp_message  notifications/initialized
SDK → CLI   control_response  success

CLI → SDK   mcp_message  tools/list
SDK → CLI   control_response  success
```

至此，Claude Code 就知道自己有一个可以查询订单的工具了。

### 4.3 第一次请求大模型

这次只查一笔订单。

```text
请帮我查 DEMO-1001 的商品和金额。
```

应用把问题提交给 Claude Code。

```python
await client.query(prompt)
```

Claude Code 随后向模型发起第一次请求。

假设使用项目配置的 DeepSeek，请求经过简化后如下。

```json
{
    "model": "deepseek-flash",
    "system": "你是一个订单查询助手，涉及订单事实时必须先调用工具。",
    "messages": [
        {
            "role": "user",
            "content": "请帮我查 DEMO-1001 的商品和金额。"
        }
    ],
    "tools": [
        {
            "name": "mcp__orders__get_order",
            "description": "根据订单号查询商品、数量、金额和状态",
            "input_schema": {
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
```

模型此时获取到了三类信息。

- 系统提示词，定义自己的职责。
- 用户问题，明确要完成什么任务。
- 工具定义，明确可以借助哪些能力。

模拟服务按模型的回复格式，返回一个工具调用请求。

```json
{
    "role": "assistant",
    "content": [
        {
            "type": "tool_use",
            "id": "toolu_demo1",
            "name": "mcp__orders__get_order",
            "input": {
                "orderId": "DEMO-1001"
            }
        }
    ],
    "stop_reason": "tool_use"
}
```

**大模型到这里仅仅表达了调用工具的意图。真正的工具执行还没有发生。**

### 4.4 Claude Code 如何跨进程执行 Python 函数？

这是最关键的一步。

Claude Code 收到模型的 `tool_use` 后，发现它属于 `orders` 这个 SDK MCP 服务。

于是通过 stdout 向 Python SDK 发送一条控制请求。

下面是根据实际通信结构简化后的消息。

```json
{
    "type": "control_request",
    "request_id": "request_001",
    "request": {
        "subtype": "mcp_message",
        "server_name": "orders",
        "message": {
            "jsonrpc": "2.0",
            "id": 1,
            "method": "tools/call",
            "params": {
                "name": "get_order",
                "arguments": {
                    "orderId": "DEMO-1001"
                }
            }
        }
    }
}
```

你会发现这里有两层协议。

| 层次 | 协议 | 作用 |
|---|---|---|
| 外层 | Claude Agent SDK 控制协议 | Claude Code 和 Python SDK 之间的进程通信 |
| 内层 | MCP 的 JSON-RPC 协议 | 指定调用哪个工具、传入什么参数 |

还记得 4.1 中启动的后台任务 `_read_messages()` 吗？

它此时就派上用场了。

#### 第一步，后台任务接收并分发消息

SDK [\_internal/query.py 源码](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L442-L472)简化后如下。

```python
async def _read_messages(self):

    async for message in self.transport.read_messages():

        msg_type = message.get("type")

        if msg_type == "control_request":
            self._spawn_control_request_handler(message)
            continue

        # 普通消息进入消息队列
        await self._message_send.send(message)
```

这里做了一个非常重要的分流。

```mermaid
flowchart TD
    A["Claude Code 发来的消息"] --> B["_read_messages()"]
    B --> C{"消息类型"}

    C -->|control_request| D["启动控制请求处理任务"]
    C -->|普通消息| E["写入消息队列"]

    D --> F["处理 MCP 工具调用"]
    F --> G["执行 Python 函数"]
    G --> H["回传 Claude Code"]

    E --> I["receive_messages()"]
    I --> J["receive_response()"]
    J --> K["业务代码 async for"]
```

这里为了突出主线，省略了其他控制消息的处理。

**你在 `receive_response()` 中读取到的消息，和 SDK 用来执行工具的控制请求，是两类不同的消息。**

#### 第二步，找到 MCP Server

SDK 收到 `mcp_message` 后，先从请求里取出服务名。

```python
server_name = "orders"
```

然后根据注册的服务名找到对应的 MCP Server，通过[内存中的一对消息流](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/sdk_mcp_bridge.py#L139-L151)把 JSON-RPC 请求交给它。

相关实现见 [query.py:711](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L711-L729)。

#### 第三步，执行 Python 函数

终于到了真正执行工具的地方。

SDK 的 [\_\_init\_\_.py:625](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/__init__.py#L620-L638) 中，核心逻辑如下。

```python
tool_def = tools_by_name.get(tool_name)

result = await tool_def.handler(arguments)
```

还记得上一节讲过的 `SdkMcpTool` 吗？

```python
SdkMcpTool(
    name="get_order",
    description="根据订单号查询订单",
    input_schema={"orderId": str},
    handler=原来的异步函数
)
```

现在这个 `handler` 终于被调用了。

```python
async def claude_get_order(args):
    result = get_order(args["orderId"])
    ...
```

这就是我们的业务函数真正执行的地方。

#### 第四步，将结果返回给 Claude Code

SDK 将工具执行结果封装为 [`control_response`](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L734-L743)，带上原来的 `request_id`，写回 Claude Code 的 stdin。

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant SDK as Python SDK
    participant MCP as MCP Server
    participant F as get_order()

    CC->>SDK: control_request（mcp_message）
    SDK->>MCP: tools/call
    MCP->>F: get_order("DEMO-1001")
    F-->>MCP: 机械键盘，29900 分
    MCP-->>SDK: MCP 工具结果
    SDK-->>CC: control_response
```

整个过程都由 SDK 和 Claude Code 自动完成。

### 4.5 第二次请求大模型

现在 Claude Code 已经拿到了订单工具返回的数据。

它会将工具调用请求和工具结果加入上下文，再次请求模型。

第二次请求中的 `messages` 核心内容如下。为方便阅读，这里把 `tool_result.content` 里的订单 JSON 简写成一句中文。

```json
{
    "messages": [
        {
            "role": "user",
            "content": "请帮我查 DEMO-1001 的商品和金额。"
        },
        {
            "role": "assistant",
            "content": [
                {
                    "type": "tool_use",
                    "id": "toolu_demo1",
                    "name": "mcp__orders__get_order",
                    "input": {
                        "orderId": "DEMO-1001"
                    }
                }
            ]
        },
        {
            "role": "user",
            "content": [
                {
                    "type": "tool_result",
                    "tool_use_id": "toolu_demo1",
                    "content": "商品：机械键盘，金额：29900 分"
                }
            ]
        }
    ]
}
```

这里有两个值得留意的细节。

**第一，工具调用和工具结果通过 ID 关联。**

```text
tool_use.id             = toolu_demo1
tool_result.tool_use_id = toolu_demo1
```

这样即使模型一次请求调用多个工具，也可以准确匹配各自的结果。

**第二，工具结果使用的是 `user` 角色。**

所以单独拿出 [main.py:37](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/main.py#L37-L41) 的分支，就能看懂它为什么在 `UserMessage` 里找结果了。

```python
if isinstance(message, UserMessage) and isinstance(message.content, list):
    for block in message.content:
        if isinstance(block, ToolResultBlock):
            ...
```

这也是 Anthropic Messages 协议的设计。

拿到工具返回的订单数据后，模型就可以生成最终回答了。

```text
订单 DEMO-1001 的商品是机械键盘，金额为 299 元。
```

如果模型认为还需要调用其他工具，Claude Code 就会继续执行上述循环，直到任务结束或达到运行限制。

这就是通常所说的 **Agent Loop**。[官方运行循环说明](https://code.claude.com/docs/en/agent-sdk/agent-loop)

### 4.6 回到之前关于 yield 和 receive_response 的问题

如果 `yield` 把消息交给应用后就暂停了，那有没有可能，应用不去取下一条，订单工具也跟着停了？

我让业务协程拿到 `ToolUseBlock` 后先异步等待，暂时不取下一条消息。这个等待会把执行机会让给事件循环，SDK 的后台任务还可以跑。

实际上观察到的执行顺序如下。

```text
[应用] 收到 AssistantMessage / ToolUseBlock

[应用] 暂停读取下一条消息
          ↓
[Claude Code] 发出 MCP tools/call 请求
[Python SDK] 执行 get_order("DEMO-1001")
[Python SDK] 返回订单数据
[Claude Code] 发起第二次模型请求
          ↓
[应用] 恢复读取消息

[应用] 收到 UserMessage / ToolResultBlock
[应用] 收到 AssistantMessage / TextBlock
[应用] 收到 ResultMessage
```

我又做了第二次实验，提交问题之后，甚至暂时不进入 `receive_response()` 的循环。

工具依然正常执行了，第二次模型请求也成功发出。

**暂停的是 `receive_response()` 这个异步生成器。SDK 的后台任务仍然能收到控制请求，Claude Code 也能继续推进 Agent 循环。**

`receive_response()` 负责把执行过程中产生的消息交给应用。

当然，实际使用时仍然应该持续消费消息，因为这个版本的 [SDK 消息队列最多缓存 100 条消息](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/query.py#L258-L261)，长时间不读取可能阻塞后台任务。退出客户端也会关闭连接。

### 4.7 完整的 Agent 执行过程

现在把前面四步串起来。图中按一次正常完成的顺序画出主要消息。应用什么时候从队列里把消息取走，取决于应用自己的读取进度。

```mermaid
sequenceDiagram
    participant App as 业务代码
    participant SDK as Python SDK
    participant MCP as Python 订单工具
    participant CC as Claude Code
    participant LLM as 大模型

    App->>SDK: ClaudeSDKClient(options)
    SDK->>CC: 启动子进程
    SDK->>SDK: 启动后台消息读取任务

    CC->>SDK: MCP tools/list
    SDK-->>CC: 返回工具定义

    App->>SDK: client.query(prompt)
    SDK->>CC: 提交问题

    CC->>LLM: 第一次请求（问题 + 工具定义）
    LLM-->>CC: tool_use

    CC-->>SDK: AssistantMessage
    SDK-->>App: yield AssistantMessage

    CC->>SDK: control_request（tools/call）
    SDK->>MCP: 执行 get_order()
    MCP-->>SDK: 订单数据
    SDK-->>CC: control_response

    CC-->>SDK: UserMessage
    SDK-->>App: yield UserMessage

    CC->>LLM: 第二次请求（带上工具结果）
    LLM-->>CC: 最终回答

    CC-->>SDK: AssistantMessage
    SDK-->>App: yield AssistantMessage

    CC-->>SDK: ResultMessage
    SDK-->>App: yield ResultMessage
    SDK-->>App: 结束迭代
```

把这次实验中的调用次数列在一起。

| 项目 | 次数 |
|---|---:|
| 业务代码调用 `client.query()` | 1 |
| Claude Code 请求模拟模型服务 | 2 |
| Python 订单工具执行 | 1 |
| `ResultMessage.num_turns` | 2 |

实验使用了真实 SDK 和 Claude Code，模型回复由本地服务模拟，没有消耗 DeepSeek API 额度。

### 4.8 如果自己写这个循环

到这里，应该能理解为什么 Claude Agent SDK 的业务代码如此简洁了。

假设让我们自己实现一个 Agent，通常需要编写类似这样的循环。

```python
# 示意代码
while True:
    response = await llm.call(messages, tools)

    messages.append(response)

    if response.has_tool_calls:
        for call in response.tool_calls:
            result = await execute_tool(call)
            messages.append(result)
    else:
        break
```

而使用 Claude Agent SDK 后，这部分循环就交给 Claude Code 和 SDK 管理了。

```python
await client.query(prompt)

async for message in client.receive_response():
    print(message)
```

**Claude Code 负责推进任务，Python SDK 负责通信和本地工具执行，我们的业务代码负责定义能力、提交任务和消费结果。**

## 第五步　如何接收和处理 Agent 的消息

现在回到最开始的 [main.py:27](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/main.py#L27-L41)。把打印格式简化一下。

```python
def show_event(message: Message) -> None:

    if isinstance(message, SystemMessage) and message.subtype == "init":
        print(f"[Agent 已启动] model={message.data.get('model', '?')}")

    elif isinstance(message, AssistantMessage):
        for block in message.content:
            if isinstance(block, ToolUseBlock):
                print(f"[调用工具] {block.name} {block.input}")

    elif isinstance(message, UserMessage) and isinstance(message.content, list):
        for block in message.content:
            if isinstance(block, ToolResultBlock):
                print(f"[工具结果] {block.content}")
```

这段代码看起来有很多 `isinstance`，实际上只需要理解两个概念。

- **Message** 表示这是一条什么类型的消息。
- **Block** 表示这条消息里的一块具体内容。

### 5.1 先看一次真实的 SDK 消息流

还是用第四步的本地模拟模型服务，这次多查一笔订单。

这次使用项目的默认问题。

> 请查询 DEMO-1001 和 DEMO-1002，分别说明商品、金额和订单状态，并计算两笔订单的合计金额。

模拟模型在第一次请求中同时返回两个工具调用。

最终，`receive_response()` 实际产出了 **7 条消息**。

```mermaid
flowchart TD
    A["① SystemMessage<br/>Agent 初始化"]

    B["② AssistantMessage<br/>ToolUseBlock · 查询 DEMO-1001"]
    C["③ AssistantMessage<br/>ToolUseBlock · 查询 DEMO-1002"]

    D["④ UserMessage<br/>ToolResultBlock · 机械键盘 299 元"]
    E["⑤ UserMessage<br/>ToolResultBlock · 无线鼠标 129 元"]

    F["⑥ AssistantMessage<br/>TextBlock · 两笔订单合计 428 元"]

    G["⑦ ResultMessage<br/>任务结束、最终结果、运行统计"]

    A --> B --> C --> D --> E --> F --> G

    style A fill:#e2e8f0,stroke:#64748b,color:#1e293b
    style B fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style C fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style D fill:#fef3c7,stroke:#d97706,color:#78350f
    style E fill:#fef3c7,stroke:#d97706,color:#78350f
    style F fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style G fill:#dcfce7,stroke:#16a34a,color:#14532d
```

这里列的是 `receive_response()` 交给应用的全部消息。`show_event()` 只打印启动、工具调用和工具结果。第 ⑥ 条文本和第 ⑦ 条结束消息也都经过这个回调，但要等 `run_order_agent()` 返回，[主函数](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/main.py#L97-L102)才打印最终回答和轮数。

### 5.2 SystemMessage　系统运行消息

先看第一条消息。下面用 Python 对象的形式展示主要字段，省略了构造对象时还需要传的其他参数。

```python
SystemMessage(
    subtype="init",
    data={
        "model": "deepseek-flash",
        "session_id": "...",
        "tools": ["mcp__orders__get_order"],
        # 略去其余字段
    }
)
```

这里省略了部分初始化信息。

它主要用于告诉应用当前 Agent 的运行状态和环境信息。

- 使用了什么模型。
- 当前会话 ID 是什么。
- 有哪些工具可以使用。
- MCP 服务的连接情况。

所以我们在代码中这样处理。

```python
if isinstance(message, SystemMessage):
    if message.subtype == "init":
        print(message.data.get("model"))
```

这里注意区分两个容易混淆的概念。

| 概念 | 含义 |
|---|---|
| `system_prompt` | 我们提供给模型的系统提示词 |
| `SystemMessage` | Claude Code 在运行过程中产生的系统消息 |

两者是完全不同的东西。

### 5.3 AssistantMessage　助手消息

这是我们最需要理解的一种消息。

打开 SDK 的 [types.py 源码](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L1438-L1450)，精简后如下。

```python
@dataclass
class AssistantMessage:
    content: list[ContentBlock]
    model: str
    error: AssistantMessageError | None = None
    usage: dict | None = None
    message_id: str | None = None
    stop_reason: str | None = None
```

注意 `content` 的类型。

```python
content: list[ContentBlock]
```

为什么要设计成一个列表？直接用字符串不行吗？

因为大模型一次回复中可能包含多种不同类型的内容。

例如，模型先说一句话，然后连续调用两个工具。

```text
我先帮你查询这两笔订单。

调用 get_order("DEMO-1001")

调用 get_order("DEMO-1002")
```

把这些内容组织成一条消息，数据结构可能是下面这样。

```python
AssistantMessage(
    model="deepseek-flash",
    content=[
        TextBlock(
            text="我先帮你查询这两笔订单。"
        ),
        ToolUseBlock(
            id="toolu_1001",
            name="mcp__orders__get_order",
            input={"orderId": "DEMO-1001"}
        ),
        ToolUseBlock(
            id="toolu_1002",
            name="mcp__orders__get_order",
            input={"orderId": "DEMO-1002"}
        )
    ]
)
```

这就是为什么 SDK 要引入 Block 这一层抽象。

```mermaid
flowchart TD
    A["AssistantMessage"]
    A --> B["model"]
    A --> C["content 列表"]
    A --> D["usage"]
    A --> E["message_id"]

    C --> F["TextBlock"]
    C --> G["ToolUseBlock"]
    C --> H["ToolUseBlock"]

    F --> I["我先帮你查询这两笔订单"]
    G --> J["DEMO-1001"]
    H --> K["DEMO-1002"]
```

#### 同一次模型回复，可以拆成几条 AssistantMessage？

前面的七条消息里，第 ② 和第 ③ 条有同一个 `message_id`。我又试了一次，让模拟服务在两个工具调用前先说一句话。这样，一次模型回复里就有三个 Block。

```text
TextBlock + ToolUseBlock + ToolUseBlock
```

实际 Python SDK 收到的却是这样的。

```text
AssistantMessage
    message_id = msg_demo_1
    content = [TextBlock(...)]

AssistantMessage
    message_id = msg_demo_1
    content = [ToolUseBlock(...)]

AssistantMessage
    message_id = msg_demo_1
    content = [ToolUseBlock(...)]
```

三条 `AssistantMessage` 的 `message_id` 相同。这一版 [Python 客户端](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/client.py#L260-L270)逐条解析 Claude Code 发来的消息，没有把它们合并。

也就是说，**一次模型回复可能被 Claude Code 拆分为多条 SDK 消息，每条 SDK 消息的数据结构又允许包含多个 Block。**

因此，我们在业务代码中需要同时考虑两层遍历。

```python
# 第一层：遍历消息
async for message in client.receive_response():

    if isinstance(message, AssistantMessage):

        # 第二层：遍历消息中的内容块
        for block in message.content:

            ...
```

### 5.4 Block 都有哪些类型？

当前版本 SDK 的 [`ContentBlock` 类型定义](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L1317-L1324) 如下。

```python
ContentBlock = (
    TextBlock
    | ThinkingBlock
    | ToolUseBlock
    | ToolResultBlock
    | ServerToolUseBlock
    | ServerToolResultBlock
)
```

我们先关注最常见的四种。

| Block 类型 | 含义 | 核心字段 |
|---|---|---|
| `TextBlock` | 模型输出的文本 | `text` |
| `ThinkingBlock` | 模型接口返回的思考内容块 | `thinking`、`signature` |
| `ToolUseBlock` | 模型请求调用工具 | `id`、`name`、`input` |
| `ToolResultBlock` | 工具执行结果 | `tool_use_id`、`content`、`is_error` |

#### TextBlock

最简单的一种内容块。

```python
TextBlock(
    text="两笔订单的合计金额为 428 元。"
)
```

如果你想在执行过程中打印模型产生的文本，就可以这样写。

```python
if isinstance(block, TextBlock):
    print(block.text)
```

#### ToolUseBlock

这是这次实验中实际收到的对象。

```python
ToolUseBlock(
    id="toolu_1001",
    name="mcp__orders__get_order",
    input={
        "orderId": "DEMO-1001"
    }
)
```

所以我们的代码可以直接获取工具名称和入参。

```python
if isinstance(block, ToolUseBlock):
    print(block.name)
    print(block.input)
```

```text
mcp__orders__get_order
{'orderId': 'DEMO-1001'}
```

注意，上一节已经讲过了，这里只需要观察工具调用。SDK 的后台任务会负责真正的工具执行。

### 5.5 UserMessage　为什么工具结果在用户消息里？

这是第一次使用 Claude Agent SDK 时比较容易困惑的地方。

按直觉，可能会把三种消息分成这样。

```text
UserMessage       用户发来的问题
AssistantMessage  模型生成的回答
ToolMessage       工具执行结果
```

但是 Anthropic Messages 协议将工具执行结果放在 `user` 角色的消息中。

在 Python 里，收到的对象大致长这样。

```python
UserMessage(
    content=[
        ToolResultBlock(
            tool_use_id="toolu_1001",
            content=[
                {
                    "type": "text",
                    "text": '{"product":"机械键盘","totalAmountCents":29900}'
                }
            ],
            is_error=None
        )
    ]
)
```

这是根据实验中实际收到的消息精简后的结构。这里的 `is_error` 是 `None`，所以示例用 `if block.is_error` 判断是否失败。

注意这里又出现了一个 `content`。

```mermaid
flowchart TD
    A["UserMessage"]
    A --> B["content 列表"]
    B --> C["ToolResultBlock"]

    C --> D["tool_use_id"]
    C --> E["is_error"]
    C --> F["content"]

    F --> G["text 内容块"]
    G --> H["订单数据 JSON 字符串"]
```

为什么要嵌套这么多层？

因为工具本身也可能返回多个内容项，例如文本、图片等。我们的订单工具只返回了一项文本内容。

#### 如何获取真正的订单数据？

以我们这个订单工具的返回格式为例，可以这样写。

```python
if isinstance(message, UserMessage):
    if isinstance(message.content, list):

        for block in message.content:
            if isinstance(block, ToolResultBlock):

                if isinstance(block.content, list) and block.content:
                    text = block.content[0]["text"]
                    order = json.loads(text)

                    print(order)
```

这样就可以获取到 Python 字典了。

```python
{
    "orderId": "DEMO-1001",
    "product": "机械键盘",
    "totalAmountCents": 29900,
    # 略去其余字段
}
```

这里的解析方式针对我们自己定义的订单工具。其他工具的 [`content`](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/types.py#L1268-L1274) 也可能直接是字符串或者为空。

回头看第三步的离线测试，那里写的是 `result.content[0].text`。离线客户端拿到的是 MCP 返回的对象。这里拿到的是 Claude Code 发给 SDK 的 `ToolResultBlock`，里面那项文本已经变成字典，所以用 `block.content[0]["text"]`。

#### 为什么要判断 `isinstance(message.content, list)`？

看一下 SDK 的类型定义就明白了。

```python
@dataclass
class UserMessage:
    content: str | list[ContentBlock]
```

用户消息允许两种形式。

一种是普通文本。

```python
UserMessage(
    content="帮我查询订单"
)
```

另一种是结构化内容。

```python
UserMessage(
    content=[
        ToolResultBlock(...)
    ]
)
```

所以要先判断类型，再决定怎么处理。

### 5.6 如何将工具调用和工具结果关联起来？

假设模型同时查询了两笔订单。

```mermaid
flowchart LR
    A["ToolUseBlock<br/>id = toolu_1001<br/>查询 DEMO-1001"]
    B["ToolUseBlock<br/>id = toolu_1002<br/>查询 DEMO-1002"]

    C["ToolResultBlock<br/>tool_use_id = toolu_1001<br/>机械键盘"]
    D["ToolResultBlock<br/>tool_use_id = toolu_1002<br/>无线鼠标"]

    A -->|ID 匹配| C
    B -->|ID 匹配| D
```

如果你在开发一个 Agent 平台，希望像 Claude Code 一样，在前端展示每次工具调用的输入和输出，就可以通过这两个 ID 进行关联。

```python
# 在开始读取消息之前创建，供同一次问答中的所有消息共用
tool_calls = {}


def record_block(block):
    # 收到工具调用请求
    if isinstance(block, ToolUseBlock):
        tool_calls[block.id] = {
            "name": block.name,
            "input": block.input,
            "status": "running",
        }

    # 收到工具执行结果
    elif isinstance(block, ToolResultBlock):
        call = tool_calls.get(block.tool_use_id)

        if call:
            call["output"] = block.content
            call["status"] = "failed" if block.is_error else "success"
```

最终就可以在前端展示类似这样的效果。

```text
✓ get_order                         执行成功
  输入  DEMO-1001
  输出  机械键盘，299 元，待发货

✓ get_order                         执行成功
  输入  DEMO-1002
  输出  无线鼠标，129 元，已发货
```

即使两个工具的完成顺序发生变化，也能正确匹配。

### 5.7 ResultMessage　任务结束消息

最后，我们会收到一条 `ResultMessage`。

这次实验的返回结果精简如下。

```python
ResultMessage(
    subtype="success",
    is_error=False,
    num_turns=3,
    result="两笔订单合计 428 元。",
    stop_reason="end_turn",
    # 略去其余字段
)
```

这里有一个很自然的问题。

**前面的 `AssistantMessage` 明明已经包含了模型的最终文本，为什么还要再返回一个 `ResultMessage`？**

因为它们的职责不同。

| | AssistantMessage | ResultMessage |
|---|---|---|
| 表示什么 | 模型产生的内容 | 整次任务的执行结果 |
| 一次问答的数量 | 可能有多条 | 通常一条 |
| 文本字段 | `content` 中的 `TextBlock.text` | `result` |
| 工具调用信息 | 有 | 不承载具体调用内容 |
| 任务成功或失败 | 无法单独确定 | `subtype`、`is_error` |
| 整体运行统计 | 不完整 | 轮次、耗时、用量、费用等 |

比如，模型在查询订单之前可能先说一句。

```text
我先帮你查询一下这两笔订单。
```

这也是一个 `TextBlock`，但任务显然还没有结束。

所以在我们的 Demo 中，最终回答统一从 `ResultMessage` 中获取，可以避免将中间文本误认为最终回答。

把两笔订单的几组数字放在一起看，会发现一个细节。

| 指标 | 本次实验 |
|---|---:|
| 业务代码提交问题 | 1 次 |
| 模型 HTTP 请求 | 2 次 |
| 工具执行 | 2 次 |
| SDK 消息 | 7 条 |
| `ResultMessage.num_turns` | 3 |

因此，在当前 SDK 0.2.189 和 Claude Code 2.1.332 的这次实验中，不能直接把 `num_turns` 等同于模型 HTTP 请求次数。SDK 的 [Python 解析器](https://github.com/anthropics/claude-agent-sdk-python/blob/6c1b03f920981a5e93efae884a31fadbfabb9418/src/claude_agent_sdk/_internal/message_parser.py#L313-L321)直接读取了 CLI 返回的统计值。加上工具调用前的那句说明，消息从 7 条变成 8 条，HTTP 请求仍是 2 次，`num_turns` 仍是 3。仅凭这几次观察还推不出 CLI 的通用计数规则。

### 5.8 顺便说一下，流式输出是什么意思？

看一下我们接收消息的这段代码。

```python
async for message in client.receive_response():
    ...
```

这确实是一种流式接收方式，但目前接收的是**消息级别的流**。

实际开发中，你可能还希望实现类似 ChatGPT 的逐段文字输出效果。

在创建客户端之前，利用 `dataclasses.replace()` 沿用已有的配置，只打开增量消息。

```python
from dataclasses import replace

options = replace(options, include_partial_messages=True)
```

然后处理 `StreamEvent`。

```python
from claude_agent_sdk import StreamEvent

async for message in client.receive_response():

    if isinstance(message, StreamEvent):
        event = message.event

        if event["type"] == "content_block_delta":
            delta = event["delta"]

            if delta["type"] == "text_delta":
                print(delta["text"], end="", flush=True)
```

两种方式的区别如下。

| 配置 | 可以接收到的内容 |
|---|---|
| `include_partial_messages=False`，默认 | 完整内容块对应的消息、工具调用、工具结果等 |
| `include_partial_messages=True` | 在上述消息基础上额外接收增量事件 |

例如模型要输出一句话。

默认方式下可能收到一整块文本。

```text
TextBlock("两笔订单的合计金额为 428 元。")
```

开启增量输出后，还可能依次收到这些片段。

```text
text_delta("两笔订单")
text_delta("的合计")
text_delta("金额为")
text_delta(" 428")
text_delta(" 元。")
```

完整消息仍然会到达，因此做前端展示时要注意避免重复输出。[官方流式输出文档](https://code.claude.com/docs/en/agent-sdk/streaming-output)

### 5.9 把消息处理写回 show_event()

把上面讲到的几种消息都放进去，`show_event()` 可以扩展成下面这样。

```python
def show_event(message):

    # 系统初始化
    if isinstance(message, SystemMessage):
        ...

    # 模型输出
    elif isinstance(message, AssistantMessage):
        for block in message.content:

            # 模型生成文本
            if isinstance(block, TextBlock):
                ...

            # 模型请求调用工具
            elif isinstance(block, ToolUseBlock):
                ...

    # 工具执行结果
    elif isinstance(message, UserMessage):
        if isinstance(message.content, list):
            for block in message.content:
                if isinstance(block, ToolResultBlock):
                    ...

    # 增量输出
    elif isinstance(message, StreamEvent):
        ...

    # 任务结束
    elif isinstance(message, ResultMessage):
        ...
```

到这里，我们已经掌握了 Claude Agent SDK 的主要使用流程。

| 步骤 | 内容 | 状态 |
|---|---|---|
| 01 | 发起一次 Agent 调用 | ✅ |
| 02 | 配置 Agent 和模型 | ✅ |
| 03 | 定义和注册工具 | ✅ |
| 04 | Agent 执行循环与跨进程通信 | ✅ |
| 05 | 消息处理和流式输出 | ✅ |
| 06 | 最终结果、异常处理和多轮会话 | 下一步 |

## 第六步　多轮会话、最终结果与异常处理

假设用户与 Agent 进行了如下对话。

```text
用户：帮我查询 DEMO-1001。

Agent：这笔订单是机械键盘，金额 299 元，目前待发货。

用户：那它什么时候发货？

Agent：这笔订单目前待发货，暂时没有具体的发货时间。
```

第二次提问没有提供订单号，Agent 怎么知道用户在问哪笔订单？

这就涉及 **Session（会话）和上下文管理**。

### 6.1 先看看我们当前的代码是否支持多轮对话

打开 [agent.py:80](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/agent.py#L80-L91)，只保留和客户端生命周期有关的部分。

```python
async def run_order_agent(prompt, **settings):
    result = None

    with TemporaryDirectory() as config_dir:

        options = create_agent_options(config_dir=config_dir, **settings)

        async with ClaudeSDKClient(options=options) as client:

            await client.query(prompt)

            async for message in client.receive_response():
                if isinstance(message, ResultMessage):
                    result = message

    return result
```

假设我们连续调用两次这个函数。

```python
settings = dict(
    api_key=config.api_key,
    model=config.model,
    base_url=config.anthropic_base_url,
)
result1 = await run_order_agent("帮我查询 DEMO-1001", **settings)

result2 = await run_order_agent("那它什么时候发货？", **settings)
```

第二次调用能记住第一次的内容吗？

**按照我们当前的实现，不能。**

原因很简单，每次调用 `run_order_agent()`，都会重新创建一个客户端，启动一个新的 Claude Code 子进程。

```mermaid
sequenceDiagram
    participant App as Python 应用
    participant C1 as Claude Code 进程 A
    participant C2 as Claude Code 进程 B
    participant LLM as 大模型

    App->>C1: 创建客户端
    App->>C1: 查询 DEMO-1001
    C1->>LLM: 发送问题
    LLM-->>C1: 工具调用及回答
    C1-->>App: ResultMessage
    App->>C1: 退出 async with，关闭进程

    App->>C2: 创建新客户端
    App->>C2: 那它什么时候发货？
    C2->>LLM: 发送问题，不包含之前的对话
    LLM-->>C2: 请提供订单号
    C2-->>App: ResultMessage
```

虽然我们使用的是支持多轮会话的 `ClaudeSDKClient`，但是当前 Demo 将它封装成了单次问答。

### 6.2 如何实现多轮对话？

实际上非常简单。

**在同一个客户端生命周期内，多次调用 `client.query()` 即可。**

```python
async with ClaudeSDKClient(options=options) as client:

    # 第一轮对话
    await client.query("帮我查询 DEMO-1001")

    async for message in client.receive_response():
        if isinstance(message, ResultMessage):
            print(message.result)

    # 第二轮对话
    await client.query("那它什么时候发货？")

    async for message in client.receive_response():
        if isinstance(message, ResultMessage):
            print(message.result)
```

和之前相比，最大的变化就是把两次提问放在了同一个 `async with` 中。

```mermaid
sequenceDiagram
    participant App as Python 应用
    participant SDK as Claude Agent SDK
    participant CC as Claude Code
    participant LLM as 大模型

    App->>SDK: 创建 ClaudeSDKClient
    SDK->>CC: 启动子进程，创建 Session

    rect rgba(80, 144, 220, 0.12)
        Note over App,LLM: 第一轮用户对话
        App->>SDK: query("帮我查询 DEMO-1001")
        SDK->>CC: 提交问题
        CC->>LLM: 发送问题，随后带工具结果再次请求
        LLM-->>CC: 机械键盘，299 元，待发货
        CC->>CC: 保留会话上下文
        CC-->>SDK: ResultMessage
        SDK-->>App: 第一轮回答
    end

    rect rgba(52, 180, 105, 0.12)
        Note over App,LLM: 第二轮用户对话
        App->>SDK: query("那它什么时候发货？")
        SDK->>CC: 提交追问
        CC->>LLM: 历史上下文 + 当前问题
        LLM-->>CC: 暂无具体发货时间
        CC-->>SDK: ResultMessage
        SDK-->>App: 第二轮回答
    end

    App->>SDK: 退出 async with
    SDK->>CC: 关闭子进程
```

还记得我们之前讨论的 `receive_response()` 和 `ResultMessage` 吗？

现在可以更深入地理解它们了。

- `ResultMessage` 表示当前这次提问的执行已经结束。
- `receive_response()` 结束当前这次回复的消息迭代。
- `ClaudeSDKClient` 仍然保持连接，可以接受下一次提问。
- 退出 `async with` 才会关闭客户端和子进程。

**一次回复可以结束，会话还在。** 所以第二次提问之前，不需要把上一次的消息再手工拼一遍。

### 6.3 上下文到底是谁维护的？

这里有一个很重要的架构问题。

假设我们直接使用大模型 API 实现多轮对话，通常需要自己维护一个 `messages` 列表。

```python
messages = []

# 第一轮
messages.append({
    "role": "user",
    "content": "查询 DEMO-1001"
})

response = await llm.call(messages)

messages.append({
    "role": "assistant",
    "content": response.text
})

# 第二轮
messages.append({
    "role": "user",
    "content": "那它什么时候发货？"
})

response = await llm.call(messages)
```

但是使用 Claude Agent SDK 时，我们完全没有写这些代码。

因为这些上下文由 **Claude Code 运行时维护和组织**。

我使用本地模拟模型服务，实际捕获了第二次提问时 Claude Code 发出的请求。

省略无关字段，把工具返回的订单 JSON 简写成一句中文，第二次提问时的上下文大致如下。

```json
{
    "messages": [
        {
            "role": "user",
            "content": "帮我查询 DEMO-1001。"
        },
        {
            "role": "assistant",
            "content": [
                {
                    "type": "tool_use",
                    "id": "toolu_demo1",
                    "name": "mcp__orders__get_order",
                    "input": {
                        "orderId": "DEMO-1001"
                    }
                }
            ]
        },
        {
            "role": "user",
            "content": [
                {
                    "type": "tool_result",
                    "tool_use_id": "toolu_demo1",
                    "content": "机械键盘，299 元，待发货"
                }
            ]
        },
        {
            "role": "assistant",
            "content": "DEMO-1001 是机械键盘，299 元，待发货。"
        },
        {
            "role": "user",
            "content": "那它什么时候发货？"
        }
    ]
}
```

可以看到，在这次短对话中，之前的工具调用和工具结果也被保留了。

模型通过这些上下文，就可以理解用户所说的“它”指的是哪笔订单。

随着对话不断增长，Claude Code 还可以进行上下文压缩等管理操作，因此长会话不一定永久保留每条原始消息。

### 6.4 如果进程已经关闭，还能继续之前的对话吗？

可以，前提是第一次运行时已经把会话历史保存下来，第二次还能找到它。这个 Demo 默认关闭持久化，下面先看启用持久化的情况。

Claude Agent SDK 返回的 `ResultMessage` 中有一个非常重要的字段。

```python
result.session_id
```

```python
async for message in client.receive_response():
    if isinstance(message, ResultMessage):

        previous_session_id = message.session_id
        print(previous_session_id)
        print(message.result)
```

我们可以将这个 Session ID 保存起来。

下次创建客户端时，通过 `resume` 参数恢复之前的会话。

```python
from dataclasses import replace

# 两次启动都使用已启用持久化、能访问同一份历史的配置
resumed_options = replace(options, resume=previous_session_id)

async with ClaudeSDKClient(options=resumed_options) as client:

    await client.query("那它什么时候发货？")

    async for message in client.receive_response():
        print(message)
```

整个过程如下。

```mermaid
sequenceDiagram
    participant App as 业务应用
    participant C1 as Claude Code 进程 A
    participant Store as 会话存储
    participant C2 as Claude Code 进程 B

    App->>C1: 发起第一次提问
    C1->>Store: 保存会话历史
    C1-->>App: ResultMessage + session_id
    App->>App: 保存 session_id
    App->>C1: 关闭客户端

    Note over App,C2: 一段时间后

    App->>C2: 创建客户端，传入 resume
    C2->>Store: 根据 session_id 加载历史
    Store-->>C2: 恢复会话上下文
    App->>C2: 发起第二次提问
    C2-->>App: 返回回答
```

#### 几个相关的配置参数

| 参数 | 作用 |
|---|---|
| `resume` | 恢复指定 ID 的历史会话 |
| `continue_conversation=True` | 继续当前工作目录最近的一次会话 |
| `fork_session=True` | 基于恢复的历史创建一个新的会话分支 |
| `session_id` | 指定新会话使用的 UUID |

其中 `session_id` 和 `resume` 容易混淆。

如果想恢复已有会话，应该使用 `resume`。[官方 Session 管理文档](https://code.claude.com/docs/en/agent-sdk/sessions)

#### 为什么我们当前的 Demo 无法直接恢复会话？

因为在 [agent.py:64](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/agent.py#L64) 中，我们显式关闭了会话持久化。

```python
extra_args={
    "no-session-persistence": None
}
```

再看工作目录的生命周期。

```python
with TemporaryDirectory() as config_dir:
    ...
```

每次运行时使用临时配置目录和工作目录，运行结束后自动清理。

这是 Demo 有意做的隔离设计，保证每次实验相互独立。

如果要支持跨进程恢复，就需要允许保存会话历史，并确保后续进程能够访问之前的会话存储。

**仅仅保存一个 Session ID 是不够的。**

#### 同一句追问，换三种方式发送

我分别验证了三种方式。第一种保留项目原有的临时目录和关闭持久化的设置，两次提问都在同一连接里。第二种连续调用两次原样的 `run_order_agent()`。第三种在实验期间保留同一个目录，移除 `no-session-persistence`，退出前一次调用后，再通过 `resume` 恢复。

| 实验场景 | 第二次请求包含之前的问题 | 包含之前的工具结果 | Session ID 相同 |
|---|---|---|---|
| 复用同一个 `ClaudeSDKClient` | ✅ | ✅ | ✅ |
| 连续调用两次当前的 `run_order_agent()` | ❌ | ❌ | ❌ |
| 开启持久化后，通过 `resume` 恢复 | ✅ | ✅ | ✅ |

实验使用项目锁定的 SDK 0.2.189 和 Claude Code 2.1.332。能不能续聊，直接看第二次提问时发给模拟服务的请求里有没有带上历史。至于具体哪天发货，哪怕历史全在，订单工具也只提供了“待发货”这个状态，推不出一个日期。

### 6.5 `query()` 和 `ClaudeSDKClient` 有什么区别？

这里还有一个之前没有展开讲的知识点。

Claude Agent SDK 提供了[两种常用的调用方式](https://code.claude.com/docs/en/agent-sdk/python#choosing-between-query-and-claudesdkclient)。

#### 方式一　直接使用 `query()`

```python
from claude_agent_sdk import query

async for message in query(
    prompt="帮我查询 DEMO-1001",
    options=options
):
    print(message)
```

是不是比我们现在的代码还要简单？

它在内部帮你管理了客户端的创建、连接、消息接收和资源释放。

#### 方式二　使用 `ClaudeSDKClient`

```python
from claude_agent_sdk import ClaudeSDKClient

async with ClaudeSDKClient(options=options) as client:

    await client.query("帮我查询 DEMO-1001")

    async for message in client.receive_response():
        print(message)
```

两种方式的区别如下。

| 能力 | `query()` | `ClaudeSDKClient` |
|---|---|---|
| 单次任务 | ✅ | ✅ |
| 自动工具调用 | ✅ | ✅ |
| 接收消息流 | ✅ | ✅ |
| 显式恢复历史会话 | ✅ | ✅ |
| 同一连接内连续追问 | 不适合 | ✅ |
| 运行过程中主动中断 | 无直接客户端接口 | ✅ |
| 运行过程中切换模型 | 无直接客户端接口 | ✅ |
| 连接生命周期 | SDK 自动管理 | 应用可以主动管理 |
| 适用场景 | 独立任务、批处理、自动化脚本 | 聊天应用、交互式 Agent |

还有一个容易忽略的细节。

这两个 `query` 虽然名字相同，但返回形式不同。

```python
# 顶层函数，返回异步消息流
async for message in query(prompt="你好"):
    ...
```

```python
# 客户端方法，只提交问题，返回 None
await client.query("你好")

# 再单独读取消息流
async for message in client.receive_response():
    ...
```

这里又和我们前面讲的 Python 异步生成器联系起来了。

### 6.6 如何正确判断 Agent 是否执行成功？

现在回到 [agent.py:93](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/agent.py#L93)。

```python
if result is None:
    raise RuntimeError("Agent 已结束，但没有返回最终结果")

if result.subtype != "success" or result.is_error:
    detail = (
        result.result
        or "；".join(result.errors or [])
        or "未提供错误详情"
    )

    raise RuntimeError(
        f"Agent 未完成任务（{result.subtype}）：{detail}"
    )

return result
```

为什么判断成功需要这么多条件？

因为 Agent 的执行可能以不同的方式结束。下面几种 `ResultMessage` 都只摘出判断时要看的字段。

#### 情况一　正常完成

```python
ResultMessage(
    subtype="success",
    is_error=False,
    result="订单金额为 299 元。"
)
```

#### 情况二　超过最大运行轮次

```python
ClaudeAgentOptions(
    max_turns=1
)
```

在原有选项里把 `max_turns` 改为 1。模型第一轮请求调用工具，后续还需要结合工具结果生成回答，但已经达到轮次上限。

这次测试收到的结束消息里，`subtype` 变了。

```python
ResultMessage(
    subtype="error_max_turns",
    is_error=True,
    result=None
)
```

#### 情况三　模型 API 请求失败

这次测试中，我让本地模型接口返回 HTTP 400。

实际收到了一个很有意思的结果。

```python
ResultMessage(
    subtype="success",
    is_error=True,
    result="API Error: 400 local fixture invalid input"
)
```

注意这里的 `subtype` 仍然是 `success`。

这也解释了为什么我们要同时检查两个字段。[官方错误处理说明](https://code.claude.com/docs/en/agent-sdk/agent-loop)

```python
if result.subtype != "success" or result.is_error:
    raise RuntimeError(...)
```

#### 情况四　整个任务执行超时

在 [main.py:96](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/main.py#L96) 中还有一层限制。

```python
async with asyncio.timeout(180):
    result = await run_order_agent(prompt, **settings)
```

如果整个任务超过 180 秒，Python 会取消当前任务，并在超时上下文外抛出 `TimeoutError`。

我使用本地模拟接口阻塞请求，并将实验超时缩短为 4 秒，验证了这种情况下会抛出 `TimeoutError`，没有收到 `ResultMessage`。

所以完整的判断流程是这样的。

```mermaid
flowchart TD
    A["执行 Agent"] --> B{"是否抛出异常？"}

    B -->|是| C{"是否超时？"}
    C -->|是| D["处理 TimeoutError"]
    C -->|否| E["处理连接、进程等异常"]

    B -->|否| F{"收到 ResultMessage？"}
    F -->|否| G["缺少最终结果"]
    F -->|是| H{"subtype 为 success？"}

    H -->|否| I["轮次上限等执行失败"]
    H -->|是| J{"is_error 为 True？"}

    J -->|是| K["模型 API 等错误"]
    J -->|否| L["获取最终回答"]

    style L fill:#dcfce7,stroke:#16a34a,color:#14532d
    style D fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style I fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style K fill:#fee2e2,stroke:#dc2626,color:#991b1b
```

还有一点需要注意，Agent 执行成功只说明运行过程正常结束。回答内容是否正确、业务目标是否达成，还需要业务层进一步判断。

### 6.7 把六步放在一起，连问两次

把下面这段代码保存为 `sdks/claude-sdk/chat.py`，按前面的说明配置好 DeepSeek，就可以在这个目录下执行 `uv run --locked python chat.py`。它和 `main.py` 共用订单工具，在同一个会话里连问两次。

```python
import asyncio
from tempfile import TemporaryDirectory

from claude_agent_sdk import (
    ClaudeAgentOptions,
    ClaudeSDKClient,
    ResultMessage,
)

from claude_mcp import create_order_server
from shared.deepseek_config import load_deepseek
from shared.orders import SCENARIO


def make_options(config_dir):
    config = load_deepseek()

    # 定义 Agent
    return ClaudeAgentOptions(
        model=config.model,
        env={
            "ANTHROPIC_BASE_URL": config.anthropic_base_url,
            "ANTHROPIC_AUTH_TOKEN": config.api_key,
            "ANTHROPIC_API_KEY": "",
            "CLAUDE_CODE_OAUTH_TOKEN": "",
            "CLAUDE_CONFIG_DIR": config_dir,
        },
        system_prompt=SCENARIO["systemPrompt"],
        mcp_servers={
            "orders": create_order_server()
        },
        tools=[],
        allowed_tools=["mcp__orders__get_order"],
        permission_mode="dontAsk",
        setting_sources=[],
        strict_mcp_config=True,
        cwd=config_dir,
        max_turns=6,
        extra_args={"no-session-persistence": None},
    )


# 封装一次提问
async def ask(client, prompt):
    result = None

    async with asyncio.timeout(180):
        await client.query(prompt)

        async for message in client.receive_response():

            if isinstance(message, ResultMessage):
                result = message

    if result is None:
        raise RuntimeError("缺少最终结果")

    if result.subtype != "success" or result.is_error:
        raise RuntimeError(result.result or result.subtype)

    return result


# 多轮会话
async def main():

    with TemporaryDirectory() as config_dir:
        options = make_options(config_dir)

        async with ClaudeSDKClient(options=options) as client:
            first = await ask(client, "查询 DEMO-1001")
            print(first.result)

            second = await ask(client, "那它什么时候发货？")
            print(second.result)


asyncio.run(main())
```

这里把 `ClaudeAgentOptions` 展开写了一遍，方便对照第二步。项目里的 [`create_agent_options()`](https://github.com/puppylpg/agent-runtimes/blob/df9e88bbc87c5f1bbf509d0cf347ee3e6178b903/sdks/claude-sdk/agent.py#L12-L65) 还处理了模型别名和从父进程继承的其他服务配置。实际接入时可以直接复用它。

## 最后，从架构角度重新认识 Claude Agent SDK

如果站在我们做 Agent 平台的视角，我认为这次学习最有价值的，是分清楚下面四层的职责。

```mermaid
flowchart TB
    subgraph L1["业务应用层"]
        A["业务逻辑"]
        B["工具定义"]
        C["会话管理"]
        D["消息展示"]
    end

    subgraph L2["Claude Agent SDK"]
        E["客户端管理"]
        F["进程通信"]
        G["消息解析"]
        H["MCP 工具执行"]
    end

    subgraph L3["Claude Code Runtime"]
        I["Agent Loop"]
        J["上下文管理"]
        K["工具调度"]
        L["权限管理"]
        M["Session 持久化"]
    end

    subgraph L4["模型服务"]
        N["模型推理"]
        O["工具选择"]
        P["回答生成"]
    end

    L1 <--> L2
    L2 <--> L3
    L3 <--> L4
```

| 层次 | 主要职责 |
|---|---|
| 业务应用层 | 定义业务能力、组织交互、管理用户会话 |
| Claude Agent SDK | 提供编程接口，连接应用与运行时 |
| Claude Code Runtime | 管理 Agent 的执行循环、上下文、工具调度、权限和会话 |
| 大模型 | 理解任务、推理决策、选择工具、生成回答 |

**Claude Agent SDK 最核心的价值，就是让开发者能够通过编程接口复用 Claude Code 已经实现的整套 Agent 运行时。**

这也是为什么我们这个 `agent.py` 只有不到 100 行代码，就能够构建一个具备工具调用、多轮推理、消息流、权限控制和运行限制的 Agent。

回到开头的两笔订单。想换一种方式展示工具进度，就改 `show_event()`。想把演示数据换成自己的订单系统，就改 `get_order()`。想让用户接着问，就把两次提问放进同一个客户端。沿着这几个位置，能把[Agent 工程里常说的运行时、工具和会话](/wiki/ai-llm-agent/)一一对应到代码里。
