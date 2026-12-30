---
title: "Agent Runtime 到底是什么？顺着 Claude Code 和 Codex 的 SDK 往下看"
date: 2026-12-30 16:42:21 +0800
categories: [tech]
tags: [agent, agent-loop, runtime, sdk, sandbox, mcp, claude-code, codex, openai]
description: "JRE 是运行环境，JRE 自己又跑在哪儿？拆开 Claude Agent SDK 和 Codex SDK 的安装包，再看 OpenAI 的模型 API、Agents API 和 Agents SDK v0、v1，追一追到底是谁在执行 Agent Loop。"
---

1. Table of Contents, ordered
{:toc}

Agent Runtime 到底指什么？是 Claude Code、Codex 里执行 Agent Loop 的那段程序，还是底下的 sandbox？

我一直觉得 runtime 就是程序运行的环境。那说到 Agent 的运行环境，我第一反应当然是沙箱。代码在里面改，命令在里面跑，连能不能上网都由它决定。

后来拿 JRE 一类比，我就想明白了。**JRE 就是 Java 的运行环境。那 JRE 自己跑在哪儿？**

```text
Java 应用                      Agent 应用
    ↓                              ↓
JRE                            Agent Runtime
├── 字节码执行                 ├── Agent Loop
├── 内存管理                   ├── 上下文管理
├── 垃圾回收                   ├── 模型调用
└── 线程管理                   └── 工具调度
    ↓                              ↓
操作系统 / 容器 / 虚拟机       操作系统 / 容器 / 虚拟机
```

站在 Java 应用的角度，JRE 是它的运行环境。站在 JVM 进程的角度，操作系统又是它的运行环境。**上层程序眼里的运行环境，本身也可以是个跑在下层环境里的程序。**

从使用者的角度看，**Agent Runtime 就是负责执行 Agent Loop 的那部分软件。** 它管理上下文、调用模型、调度工具。每次工具执行完，它把结果放回上下文，再交给模型，直到任务结束。

比如我让 Codex 修一个跑不过的单测。我只说了一句“帮我修一下”，它却可能读了好几个文件，改了两次代码，跑了三遍 `pytest`。第一遍没跑过，我也没再说一句话，它怎么知道接着改？

第一遍 `pytest` 跑完，Codex 的 Runtime 就把报错放回上下文，接着问模型。模型看到了这次失败的原因，提出新的改法，Runtime 再调用工具改文件、跑测试。

[沙箱](/ai/2026/08/06/cubesandbox-agent-infrastructure/)管的是另一件事。跑 `pytest` 的时候，测试代码能读写哪些目录，能不能访问网络？我可以只把 `pytest` 放进沙箱，也可以把整个 Codex 都装进去。后一种情况下，**Agent Runtime 自己也跑在沙箱里**。

> 做 Agent 平台时，Runtime 这个词还有一层意思。比如把一个用 LangGraph 写的 Agent 部署到 AWS，[LangGraph Runtime](https://docs.langchain.com/oss/python/langgraph/pregel) 负责执行图，决定接下来跑哪个节点。[AWS AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html) 负责把整个应用跑起来，给不同会话提供隔离的环境。一个 Agent 可以同时用上这两个 Runtime。至于进程挂了以后怎么恢复任务，可以看[AI 知识地图](/wiki/ai-llm-agent/#agent-工程本板块当前的主线)里的例子。

下文说的 Agent Runtime，都指负责跑循环的那部分软件。讨论这套循环怎么设计、给模型哪些工具、怎么组织上下文时，还经常会碰到另一个词，Harness。

## JRE 对应 Runtime，JDK 对应 SDK。那 SDK 比 Runtime 多了什么？

我原来想，既然 JRE 能对上，剩下的应该更好对了。

JDK 本来就是 Java 的 SDK。按 [Java 8 的分法](https://docs.oracle.com/javase/8/docs/index.html)，JDK 里有 JRE，还多了[编译、调试、打包这套工具](https://docs.oracle.com/javase/8/docs/technotes/tools/)。

```text
JDK
├── JRE
│   ├── JVM
│   └── 核心类库、运行时支持文件
└── 开发工具
    ├── javac       编译
    ├── jdb         调试
    ├── jar         打包
    ├── javadoc     生成文档
    └── javap       查看字节码
```

`Hello.java` 用 `javac` 编译成 `Hello.class`，把 `.class` 文件拿到另一台机器上，有合适的 JRE 就能跑。`javac` 留在开发机上好了。

换成 Claude Agent SDK 试试。假设我在一个 Python 异步函数里写了这么几行。

```python
from claude_agent_sdk import ClaudeSDKClient

async with ClaudeSDKClient() as client:
    await client.query("帮我修一下这个跑不过的单测")
    async for message in client.receive_response():
        print(message)
```

写完代码，把 SDK 从服务器上删了，行吗？

第一行 `import` 就过不去。哪怕服务器上早就装好了 Claude Code，我在终端里敲 `claude` 用得好好的，也没用。运行到 `client.query()`，总得有段 Python 代码把这句话发给 Claude Code。等 Claude Code 回了消息，又得有人把消息解析成 `message` 给我。

`javac` 编译完就可以留在开发机上，`ClaudeSDKClient` 却要跟着我的程序一起上线。**SDK 里的东西，完全可以是运行时依赖。**

那还有个问题。这里只装了一个 `claude-agent-sdk`，也没见我先在旁边开个终端敲 `claude`。到底是谁把 Claude Code 启动起来的？既然是本地调用，干吗不把它和 SDK 放在一起？

## 本地的 Agent 是谁启动的？

### Claude Code 原来就在 SDK 里

我在虚拟环境里装的是 `claude-agent-sdk==0.2.189`。进到 `site-packages`，最底下有个平时不会去翻的目录。

```text
claude_agent_sdk/
├── client.py                     ClaudeSDKClient
├── query.py                      query()
├── types.py                      消息、配置等类型
├── _internal/
│   └── transport/
│       └── subprocess_cli.py      启动进程、收发消息
└── _bundled/
    └── claude                     366 MiB
```

最后这个 `claude`，光一个文件就有 366 MiB。我直接拿它跑了个 `--version`。

```console
$ ./claude_agent_sdk/_bundled/claude --version
2.1.332 (Claude Code)
```

就是 Claude Code。翻一下[打包脚本](https://github.com/anthropics/claude-agent-sdk-python/blob/v0.2.189/scripts/download_cli.py#L336-L372)，还能看到它是怎么进来的。下载对应平台的程序，用 `shutil.copy2()` 拷进 `_bundled` 目录。

再回去看刚才那几行 Python。进入 [`async with ClaudeSDKClient()`](https://github.com/anthropics/claude-agent-sdk-python/blob/v0.2.189/src/claude_agent_sdk/client.py#L623) 时，SDK 建立连接，默认先去找这份 `claude`，然后在 [`subprocess_cli.py`](https://github.com/anthropics/claude-agent-sdk-python/blob/v0.2.189/src/claude_agent_sdk/_internal/transport/subprocess_cli.py#L828-L850) 里调用 `anyio.open_process()`。

```text
┌──────────────────────────────────────────────┐
│ Python 进程                                  │
│   业务代码                                   │
│       ↓                                      │
│   Claude Agent SDK                           │
│       ├── 找到 _bundled/claude，启动子进程   │
│       ├── 发送问题                           │
│       └── 把收到的 JSON 解析成 Python 对象   │
└─────────────────┬────────────────────────────┘
                  │ stdin / stdout，逐行 JSON
                  ▼
┌─────────────────┴────────────────────────────┐
│ Claude Code 子进程                           │
│   构造上下文 → 调用模型 → 执行工具           │
│        ↑                     │               │
│        └───── 回填工具结果 ──┘               │
└──────────────────────────────────────────────┘
```

把 SDK 拿掉，我得自己起子进程，照协议往标准输入里写 JSON，再一行行读标准输出，分清哪条是助手消息、哪条是工具请求、哪条表示这次任务结束。愿意自己写这段代码，当然也能调 Claude Code。

反过来，如果只留那几个 Python 文件，把机器上的 `claude` 都删了呢？`client.query()` 还在，可它能把问题发给谁？

所以这里有两个循环。**我写的 `async for` 在读消息，Claude Code 里面那个 Agent Loop 在推进任务。** 这两个循环分处两个进程，等我想给 Claude Code 加个工具的时候，区别就出来了。

### 查个本地订单，怎么还用上 MCP 了？

我在 [agent-runtimes](https://github.com/puppylpg/agent-runtimes/blob/afc709a1e8d7aea3e7433325bf3224f5a07a76d8/shared/orders.py#L53-L55) 里写了个查订单的函数，订单就存在一个 Python 字典里。想知道 DEMO-1001 多少钱，一行 `get_order("DEMO-1001")` 就查到了。结果一翻 [Claude Agent SDK 的文档](https://code.claude.com/docs/en/agent-sdk/custom-tools)，还得给它建个 MCP Server。我都能直接调这个函数了，干吗还要起个服务？

先看我自己写 Agent Loop 会怎么做。假设已经把工具名、用途和参数格式发给了模型，模型也回了，要求查一下 DEMO-1001。把中间调工具的几行单拎出来，大概就是这样。

```python
from shared.orders import get_order

tools = {"get_order": get_order}

# 从模型回复里解析出来的工具名和参数
name = "get_order"
args = {"orderId": "DEMO-1001"}
result = tools[name](**args)
```

留意 `tools = {"get_order": get_order}` 里两个长得几乎一样的 `get_order`。**带引号的那个是名字，可以发给模型。不带引号的那个是函数，留在我的 Python 进程里。** 模型把名字和参数发回来，我就能用左边的名字找到右边的函数。查完把结果带上，再问一次模型。

我用 Google ADK 搭的那个循环也是这么干的。[注册时传入 `FunctionTool(get_order)`](https://github.com/puppylpg/agent-runtimes/blob/afc709a1e8d7aea3e7433325bf3224f5a07a76d8/frameworks/google-adk/framework/loop.py#L35-L36)，等模型回复，再[从 `request.tools_dict` 里按名字取出来调用](https://github.com/puppylpg/agent-runtimes/blob/afc709a1e8d7aea3e7433325bf3224f5a07a76d8/frameworks/google-adk/framework/loop.py#L70-L77)。**循环和函数在同一个进程里，调工具这一步用不着跨进程通信，也用不着 MCP。** 模型在远端并不影响这件事。

换成 Claude Agent SDK，收到模型回复的是 `claude` 子进程。它就算知道要查哪笔订单，上哪儿找那个不带引号的 `get_order`？字典在我这个 Python 进程里，连同字典里的函数对象，它都访问不到。哪怕把 `claude` 换成另一个独立启动的 Python 程序，问题也一样。

要调用我进程里的这个函数，`claude` 就得把名字和参数发回来。**两个进程得通信，至于消息怎么写，双方约好就行。** Claude Code 本来就能接 [MCP（Model Context Protocol）](https://modelcontextprotocol.io/docs/learn/architecture) 服务。它用 `tools/list` 询问有哪些工具、每个工具要传什么参数，再用 `tools/call` 指定工具名和参数发起调用。Python SDK 也按这套协议回答，Claude Code 就能用同一套办法调用我写的函数和外部服务提供的工具。

再看我建的那个“服务”。把[回调函数](https://github.com/puppylpg/agent-runtimes/blob/afc709a1e8d7aea3e7433325bf3224f5a07a76d8/sdks/claude-sdk/claude_mcp.py#L13-L29)和[注册它的地方](https://github.com/puppylpg/agent-runtimes/blob/afc709a1e8d7aea3e7433325bf3224f5a07a76d8/sdks/claude-sdk/agent.py#L49-L55)放到一起，省掉几个配置项。

```python
import json
from claude_agent_sdk import ClaudeAgentOptions, create_sdk_mcp_server, tool
from shared.orders import get_order

@tool("get_order", "根据订单号查订单，金额单位为分", {"orderId": str})
async def claude_get_order(args):
    result = get_order(args["orderId"])
    return {
        "is_error": "error" in result,
        "content": [{"type": "text", "text": json.dumps(result, ensure_ascii=False)}],
    }

orders = create_sdk_mcp_server(name="orders", tools=[claude_get_order])
options = ClaudeAgentOptions(
    mcp_servers={"orders": orders},
    allowed_tools=["mcp__orders__get_order"],
)
```

前面创建客户端的地方改成 `ClaudeSDKClient(options=options)` 就行了。`mcp_servers` 告诉 Claude Code 去哪儿找工具，`allowed_tools` 让它查订单时不用再问我同不同意。注意这版 SDK 还有个很容易让人误会的 `ClaudeAgentOptions.tools`，它用来选 Claude Code 的内置工具，往里面塞个 Python 函数可不行。

那文档说的“进程内 MCP Server”跟刚才说的“跨进程通信”矛盾吗？**得看跟谁在同一个进程里。** 这个 MCP Server 跟我的 Python 应用在一起，没开 HTTP 端口，也没再起第三个进程。跟它通信的 Claude Code 在另一个进程里。

为了看清来回传的究竟是什么，我把模型接口换成本地模拟服务，让它第一轮固定要求查 DEMO-1001。SDK、Claude Code 子进程和查订单的函数都照常跑。省略初始化握手，这次调用是这样的。

```mermaid
sequenceDiagram
    participant P as Python 应用与 SDK
    participant C as Claude Code 子进程
    participant M as 模型接口（模拟）
    Note over P: orders 服务和 get_order 都在这里
    P->>C: DEMO-1001 多少钱？
    C->>P: tools/list，有哪些工具？
    P-->>C: get_order，参数为订单号
    C->>M: 问题和工具定义
    M-->>C: 请求调用 mcp__orders__get_order
    C->>P: stdout 发来 tools/call，调用 get_order
    P->>P: get_order("DEMO-1001")
    P-->>C: stdin 回传订单，金额 29900 分
    C->>M: 带上查到的订单再次请求
    M-->>C: 299 元
    C-->>P: 299 元
```

注意图中间那两根接连往左的箭头，连工具名都变了。模型看到的是 `mcp__orders__get_order`，里面有服务名 `orders`。等 Claude Code 向 `orders` 发起 `tools/call`，工具名就变成了 `get_order`，参数是 `{"orderId": "DEMO-1001"}`。**第一根箭头是模型返回的工具调用请求，第二根箭头才是 MCP 调用。**

Claude Code 把 MCP 消息包在 [`mcp_message` 控制请求](https://github.com/anthropics/claude-agent-sdk-python/blob/v0.2.189/src/claude_agent_sdk/_internal/query.py#L711-L743)里，从自己的标准输出发出来，等 Python 把结果写回它的标准输入。

再往下翻 SDK 源码，居然又看到了[那个字典](https://github.com/anthropics/claude-agent-sdk-python/blob/v0.2.189/src/claude_agent_sdk/__init__.py#L604-L633)。SDK 用 `tools_by_name.get(tool_name)` 找到工具，校验完参数，执行 `await tool_def.handler(arguments)`。进到我写的 `claude_get_order` 里，第一行就是 `get_order(args["orderId"])`。

我在提问和查订单的地方分别用 `os.getpid()` 打印了进程号，两次果然一样。**查订单一直是一次普通的函数调用。多出来的这一趟，是为了让另一个进程里的 Agent Loop 也能调到它。**

### Codex 的可执行文件又在哪儿？

再用 [Codex Python SDK](https://github.com/openai/codex/tree/rust-v0.172.0/sdk/python) 跑一遍前面修单测的例子。

```python
from openai_codex import AsyncCodex

async with AsyncCodex() as codex:
    thread = await codex.thread_start()
    turn = await thread.turn("帮我修一下这个跑不过的单测")
    async for event in turn.stream():
        print(event.method)
```

在 `openai_codex/` 下面找不到几百兆的 `codex`。往上退一级，它在隔壁。

```text
site-packages/
├── openai_codex/                 openai-codex 0.172.0
│   ├── api.py
│   └── client.py
└── codex_cli_bin/                openai-codex-cli-bin 0.172.0
    └── bin/
        └── codex
```

Anthropic 把可执行文件装进自己的 wheel。OpenAI 单独做了个 [`openai-codex-cli-bin`](https://github.com/openai/codex/tree/rust-v0.172.0/sdk/python-runtime)，让 Python SDK 依赖同版本的这个包。安装 SDK 的时候，包管理器顺便就把它装了。

[进入 `async with`](https://github.com/openai/codex/blob/rust-v0.172.0/sdk/python/src/openai_codex/api.py#L322-L341) 时，SDK 也会[启动子进程](https://github.com/openai/codex/blob/rust-v0.172.0/sdk/python/src/openai_codex/client.py#L241-L264)。命令稍微长一点。

```bash
codex app-server --listen stdio://
```

```text
┌──────────────────────────────────────────────┐
│ Python 进程                                  │
│   业务代码                                   │
│       ↓                                      │
│   Codex SDK                                  │
│       ├── 找到 codex，启动 app-server        │
│       ├── thread/start，turn/start           │
│       └── 接收本轮的事件                     │
└─────────────────┬────────────────────────────┘
                  │ stdin / stdout，JSON-RPC
                  ▼
┌─────────────────┴────────────────────────────┐
│ codex app-server 子进程                      │
│   App Server 处理协议、管理会话              │
│       ↓                                      │
│   Codex Core 推进 Agent Loop                 │
└──────────────────────────────────────────────┘
```

**安装时一起交付，运行时分成两个进程。** 这两件事完全可以同时成立。

所以，想知道 SDK 比 Runtime 多了什么，可以问得再具体一点。注册工具、设置回调、提交问题、把事件变成 Python 对象，这些是 SDK 暴露给我的接口。什么时候调用工具、怎么拼下一次请求、这轮任务什么时候结束，得去运行时里找。至于这两部分代码放在几个安装包、几个进程里，都有得选。

## SDK 里的 bin，就是我在终端敲的那个 CLI 吗？

是同一款程序。至于是不是同一个文件，我在自己机器上找了一圈，光 Claude Code 就找出了三个版本。

| | 终端的 `PATH` 里能找到的版本 | 上面这两个 Python SDK 带的版本 |
| --- | --- | --- |
| `claude` | `2.1.223`、`2.1.311` | `2.1.332` |
| `codex` | `0.180.0-alpha.5.1` | `0.172.0` |

直接运行 `_bundled/claude`，打开的也是那个熟悉的交互界面。那 SDK 启动它，为什么我的终端里没有再弹出一个 Claude Code？

看看 SDK [拼出来的参数](https://github.com/anthropics/claude-agent-sdk-python/blob/v0.2.189/src/claude_agent_sdk/_internal/transport/subprocess_cli.py#L523)就明白了。只留跟输入输出有关的几项，大概是这样。

```bash
claude --output-format stream-json --verbose --input-format stream-json
```

```text
             同一款可执行程序
                    │
         ┌──────────┴──────────┐
         ▼                     ▼
    人在终端里用            程序通过 SDK 用

    claude                 claude … stream-json
    codex                  codex app-server …
         │                     │
    键盘、终端界面          标准输入输出、结构化消息
         │                     │
         └──────────┬──────────┘
                    ▼
           各自的 Agent 核心
```

我之前说“CLI 和 SDK 都是套在 Runtime 上的一层壳”，说着说着自己就糊涂了。既然 CLI 是个壳，SDK 怎么还得去调这个壳？

**我说的两个 CLI，其实指的东西不一样。** 说“CLI 是个壳”，指的是人操作的那层终端界面。说“SDK 里带了 CLI”，指的是硬盘上那个完整的可执行文件。SDK 启动这个文件，选的是给程序用的入口，根本不需要去操作终端界面。Codex 的[命令行入口 `main.rs`](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/cli/src/main.rs)就干了分派入口这件事。

### 已经装了 CLI，为什么还得跟着 SDK 再装一份？

真可以不带。Claude Agent SDK 的 [`0.1.8` 更新记录](https://github.com/anthropics/claude-agent-sdk-python/blob/v0.2.189/CHANGELOG.md#018)里就有这一条，从这个版本起，Python 包默认附带 Claude Code，以前得单独装。现在想指定自己装的版本，还可以传 `ClaudeAgentOptions(cli_path=...)`。Codex 对应的是 `CodexConfig(codex_bin=...)`。

想想我这台机器。如果 SDK 每次都去 `PATH` 里找 `claude`，我哪天把两个目录的顺序对调一下，什么 Python 代码都没改，底下的程序就从 `2.1.223` 换成了 `2.1.311`。万一 SDK 新加了一个参数，旧版 CLI 不认识呢？再把应用部署到一台压根没装过 Claude Code 的服务器上呢？

随包带一份，解决的是安装和版本配套问题。以前装 Java 桌面软件，安装目录里也经常能翻出一份 JRE。

至于把核心单独做成一个程序，有另一个好处。Python 和 TypeScript 各写一份通信代码，模型调完工具之后怎么继续、对话太长了怎么压缩、执行命令前什么时候要审批，这些逻辑就可以共用。也可以把核心编译成库，直接加载进 Python 进程。OpenAI 后来两种办法都用了。

## Claude Code 核心闭源，那 GitHub 上的 claude-code 是什么？

我一开始也怀疑，莫非正因为核心不开源，SDK 才只带一个编译好的 bin？可 Codex 也是这么发的，它连核心循环都开源了。想想 OpenJDK，源码谁都能看，平时装的照样是编译好的 JDK。

倒是把两个项目的 GitHub 仓库打开，差别一下就出来了。

### 在 Claude Code 这边，顺着源码能追到哪儿？

[anthropics/claude-code](https://github.com/anthropics/claude-code) 是 Anthropic 的官方仓库。要安装产品、看[新版本](https://github.com/anthropics/claude-code/releases)、提 [Issue](https://github.com/anthropics/claude-code/issues)，都可以来这里。仓库里也确实有代码。

```text
anthropics/claude-code/
├── README.md         产品介绍和安装方法
├── CHANGELOG.md      每一版改了什么
├── examples/         Hooks、网关等示例
├── mods/             随产品发布的部分扩展
│   ├── diff/
│   └── agents-md/
├── scripts/          仓库维护脚本
└── LICENSE.md
```

例如想看 `/diff` 怎么展示改动，或者怎么支持 `AGENTS.md`，可以进 [`mods/`](https://github.com/anthropics/claude-code/tree/main/mods) 看。但把整个仓库 clone 下来，也编译不出前面那个 366 MiB 的 `claude`。**Claude Code 的完整 Agent Loop、上下文压缩、内置工具调度和终端界面实现没有开源。** 仓库的 [LICENSE.md](https://github.com/anthropics/claude-code/blob/main/LICENSE.md) 指向 Anthropic 的商业条款。

那另外几个仓库呢？

| 仓库 | 打开能看到什么 |
| --- | --- |
| [claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python/tree/v0.2.189) | MIT 许可的 Python 封装。从 `query()` 到创建子进程、读写消息、处理 MCP 回调，都能往下跟。随包的 `claude` 另有许可 |
| [claude-agent-sdk-typescript](https://github.com/anthropics/claude-agent-sdk-typescript) | 有使用示例和更新记录，公开仓库里没有完整的 TypeScript SDK 实现 |
| [claude-agent-sdk-demos](https://github.com/anthropics/claude-agent-sdk-demos) | 用 SDK 写出来的示例应用 |
| [anthropic-sdk-python](https://github.com/anthropics/anthropic-sdk-python) 和 [anthropic-sdk-typescript](https://github.com/anthropics/anthropic-sdk-typescript) | 调用 Anthropic API 的客户端。用它们调一次 Messages API，无需启动 Claude Code |

读 Python SDK 的源码，追到 `anyio.open_process()`，能知道它选中了磁盘上的哪个文件。再往后，能看到子进程发回了什么消息。至于子进程里面为什么在这个时候决定压缩上下文，翻遍 `claude-agent-sdk-python` 也找不到那段实现。

### 在 Codex 这边，可以一直跟到那个循环

[openai/codex](https://github.com/openai/codex) 把 SDK、终端界面和核心程序都放在一个仓库里，采用 [Apache 2.0](https://github.com/openai/codex/blob/rust-v0.172.0/LICENSE) 许可。挑跟前面几行代码有关系的目录看。

```text
openai/codex/
├── sdk/
│   ├── python/             Python SDK
│   ├── typescript/         TypeScript SDK
│   └── python-runtime/     给 Python 打包可执行文件
├── codex-cli/              npm 启动器
└── codex-rs/
    ├── cli/                解析命令行，选择启动模式
    ├── tui/                直接敲 codex 看到的界面
    ├── exec/               codex exec
    ├── app-server/         对程序提供 JSON-RPC 接口
    └── core/               Rust 核心
        └── src/
            ├── session/turn.rs
            ├── tools/
            └── compact.rs
```

一个很容易走错的地方是 [`sdk/python-runtime/`](https://github.com/openai/codex/tree/rust-v0.172.0/sdk/python-runtime)。名字就叫 Runtime，点进去一看，干的是把编译好的 Codex 打包成 Python 依赖的活儿。真想看 Runtime 怎么跑，得回到 [`codex-rs/core/`](https://github.com/openai/codex/tree/rust-v0.172.0/codex-rs/core)。

沿着 `thread.turn()` 往下找，[Python 客户端](https://github.com/openai/codex/blob/rust-v0.172.0/sdk/python/src/openai_codex/api.py#L724) 发出请求，[App Server](https://github.com/openai/codex/tree/rust-v0.172.0/codex-rs/app-server) 接过来，最后能找到 [`session/turn.rs` 里的 `run_turn()`](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/core/src/session/turn.rs)。模型要用工具，去看[工具路由](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/core/src/tools/router.rs)。想知道上下文快满了怎么办，去看 [`compact.rs`](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/core/src/compact.rs)。

所以，Codex 的 Python 和 TypeScript SDK、终端界面、App Server、底下的 Agent Loop 都开源了。[官方清单](https://developers.openai.com/codex/open-source/)也写了哪些没开源，包括 IDE 扩展和 Codex Cloud 服务。

## 换成远程调用，谁来启动 Agent？

我在本机用 Claude Code 或 Codex，本来就要通过网络调用模型。那我调的算不算一个远程 Agent？

得看我发出去的请求是什么。OpenAI 恰好把两种接口都做了，甚至能用同一个 Python 客户端调用。

```python
from openai import OpenAI

client = OpenAI()

# Responses API
client.responses.create(...)

# Agents API
client.beta.agents.sessions.create(...)
```

先看第一种。假设我把一个自己写的 `get_order` 函数的说明发给模型。模型返回“请调用 `get_order` 查一下这个订单”，**这次模型请求就可以结束了**。谁去查？查完谁再请求一次模型？按 [Responses API 的自定义函数调用流程](https://developers.openai.com/api/docs/guides/function-calling)，这几步得由我的应用安排。内置的搜索等工具则可以由服务端执行。

再看第二种。[Agents API](https://openai.com/index/introducing-the-agents-api/) 把跑循环这件事也托管了。OpenAI 负责部署、启动和管理云端的 Codex Harness。我的程序提交任务，等它往回发事件。工具可以在云端，也可以留在我这里。

```mermaid
sequenceDiagram
    participant P as 本地 Python 应用
    participant A as 托管的 Agent
    participant M as 模型
    Note over A,M: OpenAI 云端
    P->>A: 创建会话，提交问题
    A->>M: 问题和工具定义
    M-->>A: 请求调用 get_order
    A->>P: 发回工具调用事件
    P->>P: get_order("DEMO-1001")
    P-->>A: 回传订单，金额 29900 分
    A->>M: 带上查到的订单再次请求
    M-->>A: 299 元
    A-->>P: 299 元
```

跟前面 Claude Code 那张图对照着看。查订单的函数还在我的电脑上，负责第二次请求模型的 Agent 已经跑到云端去了。

所以，把调用远程 Agent 的 SDK 理解成一个封装了 HTTP 协议的客户端，没什么问题。只是一次任务可能持续很久，中途要收流式事件、回传工具结果，甚至等用户审批。对调用方来说可以是一次方法调用，底下未必只有一来一回。

[OpenAI 的快速入门](https://developers.openai.com/api/docs/guides/agents-api/quickstart)里有个查客户资料的例子。Python 客户端用 `tool_handlers` 注册本地函数，云端 Agent 要查资料时，客户端替你执行并回传结果。有意思的是，创建会话时写的是 `environment={"type": "none"}`。连沙箱都没开，云端的 Agent 还在照常跑。

这样就有两个方向相反的例子了。用 Claude Agent SDK 启动本地 Claude Code，可以请求远程模型。用 OpenAI Agents API 调用云端 Agent，也可以回头执行本地函数。光看模型或者工具在哪儿，都猜不出循环在哪儿。

Anthropic 也有对应的两种用法。上面那个 `ClaudeSDKClient` 会在本机找 `claude`。用 [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)，启动和管理 Agent 的活儿就交给了 Anthropic。

## OpenAI API、Agents API、Agents SDK，到底哪个算框架？

注意看刚才那两个调用。调 Agents API 的时候，`import` 的也是 `openai`。只装这一个包就够了。

[OpenAI API](https://developers.openai.com/api/docs/guides/agents) 是一组服务接口的总称。Responses API、Agents API 都是其中的接口。平时说“我用 Python 调 OpenAI API”，装的 [`openai`](https://github.com/openai/openai-python) 才是客户端 SDK。它把 HTTP 请求、鉴权、流式消息、数据类型这些东西封装起来，让我能写 `client.responses.create()`。

还有个名字非常像的包，[`openai-agents`](https://github.com/openai/openai-agents-python)。有意思的是，项目名叫 OpenAI Agents **SDK**，[v0 的 README](https://github.com/openai/openai-agents-python/blob/v0.26.1/README.md) 第一句就管自己叫 **framework**。

这两个叫法并不冲突。比如我要写一个客服，让它先判断意图，遇到退款交给售后 Agent。谁接手、能用哪些工具、哪些输入要拦下来，我用它提供的 `Agent`、`handoffs`、`function_tool`、`guardrails` 这些组件来搭。搭好以后调 `Runner.run()`，接下来轮到它按流程回调我写的函数。这里的框架管的是程序怎么组织、什么时候回调我的代码。把这套组件、默认实现和编程接口一起发给开发者，就是一套 SDK。

同样是调一次 Python 方法，下面这些写法叫起来很像，实际干的事差挺多。

| 安装的包 | 代码里常见的写法 | 我拿它干什么 |
| --- | --- | --- |
| [`openai`](https://github.com/openai/openai-python) | `client.responses.create()` | 调模型接口，自己组织后续步骤 |
| 还是 `openai` | `client.beta.agents.sessions.create()` | 操作云端托管的 Agent 会话 |
| `openai-agents` v0 | `from agents import Agent, Runner` | 用框架组件搭 Agent，可以用它的 Python 循环，也可以自己写 |
| `openai-agents` v1 Alpha 新入口 | `from openai_agents import Agent` | 定义自己的 Agent，交给内嵌的 Codex Core 执行 |
| [`openai-codex`](https://github.com/openai/codex/tree/rust-v0.172.0/sdk/python) | `from openai_codex import AsyncCodex` | 在应用里操作 Codex 的会话和任务 |

`v0`、`v1` 说的是 `openai-agents` 这个包的版本。即便在 Agents API 的请求头里又看见 `agents=v1`，也没法据此判断本机装了哪一版 Agents SDK。

## OpenAI 已经有 Agents SDK 了，为什么还要单独写个 Codex？

把 v0 和 Codex SDK 画在一起，我也觉得有点重复。两边都要调模型、执行工具、回填结果，怎么各写了个循环？

```text
OpenAI Agents SDK v0              Codex Python SDK
         │                               │
         ▼                               ▼
   Python Runner                   Python Client
         │                               │ 启动子进程
         │                               ▼
         │                        Codex App Server
         ▼                               ▼
  Python Agent Loop                Rust Agent Loop
         │                               │
         ▼                               ▼
       模型 API                        模型 API
```

先后顺序还挺有意思。OpenAI 在 [2025 年 3 月 11 日发布 Agents SDK](https://openai.com/index/new-tools-for-building-agents/)，[4 月 16 日发布 Codex CLI](https://openai.com/index/introducing-o3-and-o4-mini/)，到 [10 月 6 日才发布 Codex SDK](https://openai.com/index/codex-now-generally-available/)，最先提供的还是 TypeScript 版。最早的 Agents SDK 想调 Codex SDK，也没得调。

那反过来呢，晚一个月发布的 Codex，为什么没用现成的 Agents SDK 搭？

我没找到 OpenAI 对当初这个选型的直接解释。能查到的是，最初的 Agents SDK 用 Python 写，Codex CLI 用 TypeScript 写，Codex 团队当年 5 月底还[公布了用 Rust 重写 CLI 的考虑](https://github.com/openai/codex/discussions/1174)。装一个命令行工具，能不能不要求用户先装指定版本的 Node.js？怎么直接用操作系统的沙箱能力？其他语言怎么接进来？

跟前面那个客服 Agent 比，光是为了让人在一个陌生代码仓库里放心地跑一条命令，Codex 就得处理工作目录、子进程、文件权限、审批和沙箱。通用框架给了我一个注册 `run_shell` 的地方，这些事还是得有人实现。至于两套循环后来能不能合并，倒有个现成的答案。

### 到了 v1，OpenAI 真把 Codex 拿来用了

[2026 年 11 月 20 日发布的 Python v1 Alpha 1](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.1) 直接把 Codex Core 编进了 Python 的 wheel。打开 [Alpha 7 的 `Cargo.toml`](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.7/native/codex/Cargo.toml#L18-L32)，`codex-core` 的 Git 地址就指向 `openai/codex`，版本锁在 `rust-v0.173.0`。

```text
  OpenAI Agents SDK v1 新入口           Codex Python SDK
              │                               │
              ▼                               ▼
          Python API                    Python Client
              │                               │
              │ PyO3                          │ JSON-RPC
              │                               ▼
              │                        Codex App Server
              ▼                               ▼
    ┌─────────────────────────────────────────────────┐
    │                 Codex Core (Rust)               │
    │                                                 │
    │    Agent Loop       工具调度       上下文管理   │
    │    会话管理         权限控制       上下文压缩   │
    └─────────────────────────────────────────────────┘
```

图底下画成一个框，表示两边复用同一套源码。运行时各有各的实例，版本也可以不同。左边通过 PyO3 在 Python 进程里直接调 Rust 库，右边用的还是前面那个 `codex app-server` 子进程。

**为什么复用 Codex Core，不直接让 Agents SDK 调 Codex SDK？** [第一版 Alpha 的发布说明](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.1)说得挺明白，直接调 Core 就省去了启动 App Server 和 JSON-RPC 通信。[Why Codex?](https://openai.github.io/openai-agents-python/beta/v1/#why-codex) 还提到，CLI、桌面应用和 IDE 已经在用这套循环，长对话压缩、跨工具调用保留推理上下文等能力也可以一起复用。

前面 Claude Agent SDK 把 `claude` 装进了 Python 包，运行时还得把它作为另一个程序启动。这里连执行循环的 Rust 代码都加载到 Python 进程里来了。更有意思的是，Alpha 7 的依赖里也能找到 `openai-codex-cli-bin`。光看安装包里有没有 bin，还真猜不出循环跑在哪儿。

## 底下都是 Codex Core，我写代码的时候有什么区别？

如果要在自己的 IDE 里加一个 Codex 侧边栏，我可能先关心昨天聊到一半的那个会话能不能接着用，用户点了“停止”该中断哪一轮，一条命令正在执行还是执行完了。Codex SDK 给我的对象正合适。

```text
Codex
└── Thread          跟 Codex 的一次会话
    └── Turn        提一个问题，到这轮处理结束
        ├── Item    一条消息
        ├── Item    一次工具调用
        └── Item    ……
```

要是我手里已经有个 `get_order` 函数，想写个订单助手，一上来找的多半是“函数往哪儿传”。[Agents SDK v1](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.7/src/openai_agents/codex/agent.py) 这边可以这么写。`lookup_order` 是现成的业务函数，`provider` 配好了模型服务地址和凭据。

```python
from openai_agents import Agent, codex

@codex.function_tool
def get_order(orderId: str) -> dict:
    """根据订单号查询商品、金额和订单状态，金额单位为分。"""
    return lookup_order(orderId)

agent = Agent(
    instructions="先查订单再回答，展示时把分换算成元。",
    model=model,
    provider=provider,
    tools=[get_order],
    tool_mode="direct",
    subagents=False,
    skills=[],
    load_project_instructions=False,
)
result = await agent.run(question, environment=None, max_turns=6)
```

我可以换指令、加工具、给输入输出加检查，还可以用 `agent.as_tool()` 把这个助手交给另一个 Agent 调用。前面用 Codex SDK 操作的是一条 Codex 会话，这里我定义的是一个能在许多会话里反复使用的订单助手。

两边当然有重叠。Codex 也能换模型、改指令、接工具，Agents SDK 也能管理会话、流式收消息、中断执行。拿同一个 `get_order` 看具体差别更直观。下面是我在 [agent-runtimes](https://github.com/puppylpg/agent-runtimes) 里试的三种接法。

```text
Claude Agent SDK
  Python 应用 ──→ claude 子进程
      ↑                │
      └── MCP 请求 ────┘      回到应用里执行 get_order

Codex SDK
  Python 应用 ──→ codex app-server ──→ 订单 MCP 服务
                                        在第三个进程执行 get_order

Agents SDK v1
  Python 应用 ──→ Codex Core ──→ get_order
  └──────────── 同一个进程 ────────────┘
```

假设我在 `get_order` 里打了个断点，调试器只挂在最初那个 Python 进程上。用 Claude Agent SDK，能停住。用 Agents SDK v1，也能停住。用中间这个 Codex 示例，订单都查完了，程序也没在断点处停下来。[我给 Codex 配的](https://github.com/puppylpg/agent-runtimes/blob/afc709a1e8d7aea3e7433325bf3224f5a07a76d8/sdks/codex-sdk/agent.py#L20-L32)是一条启动命令 `python -m shared.order_mcp`，得把调试器挂到[跑订单服务的那个 Python 进程](https://github.com/puppylpg/agent-runtimes/blob/afc709a1e8d7aea3e7433325bf3224f5a07a76d8/shared/order_mcp.py#L18-L32)上才行。

### 只要底下是个独立的 CLI，就只能用 MCP 注册工具吗？

Codex 自己就有另一种接法。我装的 `0.172.0` 里，App Server 协议已经有实验性的 [`dynamicTools`](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L154-L160)。客户端先把工具定义告诉它，需要执行时，App Server 发一条 [`item/tool/call`](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/app-server-protocol/src/protocol/common.rs#L1964-L1968) 请求，让客户端调完函数把结果交回来。双方直接用已有的 JSON-RPC 连接就能办到。

我这版 Python SDK 还没把它封装成传函数的接口。[Codex 主分支的示例](https://github.com/openai/codex/blob/main/sdk/python/docs/python-tools.md)已经能写 `codex.with_tools(tools=[get_order])` 了。看着跟前面自己搭循环时传函数差不多，底下却仍然要来回发消息。**能直接把函数传给 SDK，和 Agent Loop 能直接调用这个函数，是两回事。**

回头看 v1 的 `environment=None` 就更有意思了。Codex Core 也是编译好的 Rust 代码，加载到 Python 进程里，照样能直接回调 Python 函数。连跑命令的沙箱都没给它配，订单也查到了。这个函数用的就是应用进程自己的权限。

### 用 v1 还能自己写 Agent Loop 吗？

这里得把“控制”说具体一点。我用 `deepseek-v4-pro` 问了订单助手这么一个问题。

> 请查询 DEMO-1001 和 DEMO-1002，分别说明商品、金额和订单状态，并计算两笔订单的合计金额。

[两笔演示订单](https://github.com/puppylpg/agent-runtimes/blob/afc709a1e8d7aea3e7433325bf3224f5a07a76d8/shared/orders.json)在本地。这次我只调了一次 `agent.run()`，DeepSeek 在第一次回复里请求调用两次 `get_order`，分别查出机械键盘 299 元、待发货，无线鼠标 129 元、已发货。等引擎把结果送回去，第二次模型响应给出了合计 **428 元**。

假设底下查的是数据库，我嫌查两次浪费。能不能把模型这次提出的两个 `get_order` 合并成一条 SQL，查完再分成两份还给模型？

换成 [v0 的手写循环](https://github.com/puppylpg/agent-runtimes/blob/afc709a1e8d7aea3e7433325bf3224f5a07a76d8/frameworks/openai-agents-sdk/framework/loop.py)，很好改。`Model.get_response()` 返回的时候，模型已经说完了，工具一个都还没执行。下面是把原来逐个调用的地方改成批量查询的示意，假设已经校验过这一批全是查单请求。

```python
response = await model.get_response(input=history, **options)
history.extend(response.to_input_items())
calls = [item for item in response.output if item.type == "function_call"]

# 两个调用一起拿到了，先按订单号批量查一次。
ids = [json.loads(call.arguments)["orderId"] for call in calls]
orders = await batch_get_orders(set(ids))

# 再按模型原来的调用 ID 分别回填。
for call, order_id in zip(calls, ids):
    output = json.dumps(orders[order_id], ensure_ascii=False)
    history.append(ItemHelpers.tool_call_output_item(call, output))
```

哪怕模型把同一个订单问了两遍，数据库也可以只查一次。但两个 `call_id` 各得有一份结果。写下一次 `model.get_response()` 的人是我，当然可以在这之前做完这些事。

换回 v1 的 `Agent.run()`。等我写的 `get_order(orderId)` 被调起来时，引擎已经把这一批调用分发下来了。我一次只能拿到一个订单号。可以在工具服务里另做一层合并，也可以干脆给模型提供一个接收订单号列表的工具。要像上面那样直接改掉循环里分发整批调用的几行，**v1 的 Codex 入口没有把这一段交给应用**。

那我把 `max_turns` 设成 1 呢？它调完一次模型就把结果交给我，我自己再写个 `while`，行不行？

我用 SDK 自带的模拟服务固定了第一次模型响应，让它一次发出两个 `get_order`，底下还是真正的 Codex Core 和 Python 函数。结果是这样的。

| `max_turns` | 实际请求模型 | 实际调用 `get_order` | 最后拿到什么 |
| --- | ---: | ---: | --- |
| 6 | 2 次 | 2 次 | 最终回答 |
| 1 | 1 次 | 2 次 | `MaxTurnsExceeded` 异常 |

**两笔订单都已经查完了。** 到要发第二次模型请求时，那个 1 才起作用。`agent.run(question, max_turns=1)` 和 `model.get_response()` 差的恰恰就是中间这两次工具执行。要是换成退款，等捕获到异常才想起来问用户批不批准，就晚了。

### 那 v1 给我留了哪些地方可以改？

```text
        Codex Core
             │
         构造上下文
             ├── model_input_filter    改这次给模型看的内容
             ▼
          请求模型
             │
         收到工具调用
             ├── 工具审批              先决定允不允许执行
             ▼
          执行工具
             │
          回填结果
             ├── stop_after_step       做完这步先停下
             ▼
         再次请求模型
```

比如想在每次主模型请求前删减一段上下文，API Key 模式下能用 [`model_input_filter`](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.7/src/openai_agents/codex/model_input.py) 改当次请求的副本，保存的历史仍然保留原样。如果只是想记个日志，用 [`RunHooks`](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.7/src/openai_agents/codex/hooks.py) 就行。在观察回调里改一改收到的对象，改不到真正发出去的请求。

任务跑到一半想补一句话，有 [`session.steer()`](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.7/src/openai_agents/codex/session.py)。等手头的工具执行完再停，用 `stop_after_step()`。想立即请求中断，还有 `interrupt()`。同时能跑几个 Python 函数，也能用 `max_function_tool_concurrency` 限制。

v1 甚至有实验性的 [`model_steps`](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.7/src/openai_agents/experimental/model_steps.py)，可以把每次推理交给自己的工作流系统调度，记录执行结果，以便重放。翻开实现，那个 `while` 还是 SDK 写的。调度器接到的是一份要原样交给 `run_model_step` 的请求，工具分发和结果配对还归 SDK 管。

真想自己写 `while`，v1 包里还留了条老路。

```text
openai-agents 0.x
└── agents                    Python Runner，也能单独用 Model

openai-agents 1.0.0a7
├── openai_agents.codex       Agent.run() → Rust Codex Core
└── openai_agents.classic     原来的 Python Runner 和 Model
```

在 v0 里，`from agents import Agent, Runner`，可以让 [`Runner.run()`](https://github.com/openai/openai-agents-python/blob/v0.26.1/src/agents/run.py) 跑整个循环，也可以单独拿 `Model` 和 `FunctionTool` 自己搭。换到 v1 的 [Classic](https://openai.github.io/openai-agents-python/beta/v1/migration/)，从 `openai_agents.classic` 导入，[`Model.get_response()`](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.7/src/openai_agents/classic/models/interface.py#L90-L125) 还在。迁移指南也说了，Classic 在 v1.x 主要修重大问题和安全漏洞，以后计划移除。

所以问“Agents SDK 是框架还是 SDK”，得说清楚打算拿它做什么。用 v1 的新入口，我照样能搭自己的 Agent。要连执行 Agent 的循环也用现成组件拆开重写，选 v0 或 Classic 更顺手。如果本来就只想要一次模型响应，直接用模型 API 的客户端也行。
