---
title: "Postman 使用教程：请求、变量、环境与脚本"
date: 2026-12-04 11:22:33 +0800
categories: [tech, tools]
tags: [postman, api, mcp, debugging]
description: "以读取文档的 HTTP MCP 请求为例，学习在 Postman 中发送请求、复用环境配置、就地修改变量，以及查看和编写请求前脚本。"
---

1. Table of Contents, ordered
{:toc}

用 Postman 验证文档接口时，最直接的操作是填入地址、Token 和文档 ID，再点击 Send。请求逐渐增多以后，地址和 Token 需要统一维护，文档 ID 却经常只想临时改一次。把这两类参数放在合适的位置，调试才会顺手。

本文以一个读取文档的 HTTP MCP 请求贯穿操作。地址、ID 和返回正文均为示例，不包含真实凭证；使用时替换成自己有权限访问的服务。

## 先看清一次请求由什么组成

Postman 的请求编辑页把一次 HTTP 调用拆成方法、URL、认证、请求头和请求体。先让一个具体请求跑通，再提取需要复用的配置，比较容易判断问题出在哪里。

### 建立文档读取请求

新建一个 Collection，命名为 `Document MCP`，在里面添加 **HTTP Request**，命名为 `readContent`。Collection 是请求的集合，既方便归档，也能给子请求提供公共配置。

这里使用普通 HTTP 请求发送 JSON-RPC。示例服务沿用 **MCP 2025-11-25**，并假设已经完成该版本要求的初始化：`initialize` 成功后发送 `notifications/initialized`，后续请求携带协商的协议版本；若服务分配了会话 ID，还要携带 `Mcp-Session-Id`。这些是服务接入的前提，不能省略后直接把所有错误归因于 Postman。具体交互见 [MCP 生命周期](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)。其他协议版本应按目标服务的约定配置。

在请求页填写：

| 位置 | 示例配置 | 用途 |
| --- | --- | --- |
| Method | `POST` | 发送 JSON-RPC 消息 |
| URL | `https://mcp.example.com/mcp` | 示例 MCP 服务入口，需要替换 |
| Authorization | Bearer Token | 填自己的 Token，输入框中不加 `Bearer ` |
| Headers | `Content-Type: application/json` | 声明请求体格式 |
| Headers | `Accept: application/json, text/event-stream` | 接受 JSON 或 SSE 响应 |
| Headers | `MCP-Protocol-Version: 2025-11-25` | 此例已协商的协议版本 |
| Body | **raw → JSON** | 编辑下面的请求体 |

```json
{
  "jsonrpc": "2.0",
  "id": "read-1",
  "method": "tools/call",
  "params": {
    "name": "readContent",
    "arguments": {
      "resourceId": "10001",
      "appId": 4
    }
  }
}
```

`tools/call` 是 MCP 调用工具的方法；`readContent` 是目标服务提供的业务工具名，`resourceId` 和 `appId` 是它自己的参数。**工具名、参数类型和必填项要以该服务 `tools/list` 返回的 `inputSchema` 为准**，并不是每个 MCP 服务都有这个工具。协议中的这两种操作见 [MCP Tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)。

这个例子中，`resourceId` 是字符串，`appId` 是数字。调试另一篇文档时，直接把 `"10001"` 改成 `"10002"` 即可；业务参数不必全部做成变量。

### 保存请求，保留可重复操作的入口

点击 **Save** 保存请求，再点击 **Send** 发送。以后可以从 Collection 中重新打开它，修改参数后再次发送。请求页的名称只是便于识别的标签；服务端执行什么，取决于实际发送的 URL、Headers 和 Body。

接下来添加 `tools/list` 等请求时，它们通常仍然 POST 到同一个 MCP 地址，只是 Body 中的 `method` 不同。这时，每个请求都手动维护地址和 Token 就开始重复了。

## 把重复配置放进环境

Environment 保存一组可以切换的变量。地址和 Token 放进环境以后，请求只保留变量名；切换环境，就可以让同一组请求使用另一套配置。

{% raw %}
### 创建并选中环境

在 **Environments** 中创建 `Document MCP · Dev`，添加以下变量，然后在请求页右上角选中这个环境：

| 变量名 | 示例值 | 适用范围 |
| --- | --- | --- |
| `mcp_url` | `https://mcp.example.com/mcp` | 多个请求共用服务地址 |
| `mcphub_token` | 自己的 MCP Hub Token | 访问同一授权服务的凭证 |
| `cooper_resource_id` | `10001` | 可选，多个请求共同操作同一篇文档时使用 |

这里的 Token 应使用服务要求的凭证。**变量名不会赋予凭证新的权限**，也不能因为两个服务都支持 MCP，就认定它们接受同一个 Token。

将请求 URL 改成 `{{mcp_url}}`。在 Collection 的 **Authorization → Bearer Token** 中填 `{{mcphub_token}}`，让子请求选择继承父级认证；常见界面文案为 **Inherit auth from parent**，部分版本显示在 **Inherited** 分区。Postman 会自动生成带 `Bearer ` 前缀的请求头，Token 变量中保存裸 Token 即可。详见 [Bearer Token 配置](https://learning.postman.com/docs/use/send-requests/authorization/authorization-types/#bearer-token)与[认证继承](https://learning.postman.com/docs/use/send-requests/authorization/specifying-authorization-details/#inherit-authorization)。

如果多个请求要共用文档 ID，再把 Body 中的这一行改为：

```json
"resourceId": "{{cooper_resource_id}}"
```

发送前，Postman 会把占位符解析为当前有效值。环境里的 `cooper_resource_id` 为 `10001` 时，服务端收到的仍然是 `"resourceId": "10001"`，不会收到变量名。

**双花括号替换是 Postman 内置能力，不需要自己写脚本。** `cooper_resource_id`、`resource_id` 都只是名称；改名时，定义和引用必须一起改。变量也能用在请求头、查询参数等位置，见 [Postman 使用变量](https://learning.postman.com/latest-v-12/docs/use/send-requests/variables/use-variables)。

### 环境与集合分别保存什么

Collection 中也有 **Variables**。它适合保存这组请求的默认值；Environment 更适合保存随目标环境变化的配置。两者都不是从 Body 自动生成的清单，需要主动定义或添加变量。

例如，集合里把 `cooper_resource_id` 默认设为 `10001`，开发环境里将同名变量设为 `20001`。选中开发环境后，环境值优先，请求实际使用 `20001`。只要其他请求引用同名变量并使用这个环境，也会取得同一个值。

因此，环境适合“改一次，让多个请求一起变化”。如果某个 ID 只服务于当前请求，直接写在 Body 中通常更清楚。

## 留在请求页修改参数

变量让配置可复用，但不应该让一次临时调试变成反复切换页面。Postman 的右侧面板和请求前脚本，分别提供了就地编辑与临时覆盖的入口。

### 右侧 Variables 是编辑入口，不是新作用域

打开 `readContent`，点击右侧 **Variables**。**Variables in request** 会展示当前请求引用的变量，包括 URL、Headers、Body 等位置的占位符；**All variables** 可以查看当前请求可用的其他变量。

找到 `cooper_resource_id` 后，点击它的值，或空值旁的 **Enter value**，就可以直接输入 ID。这里有两种不同的情况：

| 变量当前状态 | 在右侧输入值的含义 |
| --- | --- |
| 已定义在 Environment、Collection 或 Globals 中 | 编辑它在原作用域下的本地值，其他引用该值的请求也可能受影响 |
| 只在请求中写了占位符，尚未分配作用域 | 设置当前请求的临时值；关闭请求标签页或退出登录后清空 |

要让第二种变量持久复用，需要显式选择 **Add to**，把它加入某个集合、环境或全局作用域。添加到环境时，还需要选择或创建环境。**Postman 会发现请求中的变量引用，但不会因为发现了引用就自动创建 Environment。** 具体界面行为见[查看变量](https://learning.postman.com/latest-v-12/docs/use/send-requests/variables/view-variables)和[定义变量](https://learning.postman.com/latest-v-12/docs/use/send-requests/variables/define-variables)。

这里的“环境变量的本地值”描述的是值的保存方式，变量仍属于 Environment；它与下面的 Local 作用域不是同一概念。

### 为当前请求保留单独的覆盖值

如果希望 Body 一直保留变量，而这个请求固定读取一篇文档，可以打开 **这个请求自己的 Scripts → Before request**，填写：

```javascript
// 本次执行使用这个 ID，不改写 Environment 中保存的值。
pm.variables.set("cooper_resource_id", "10002");
```

脚本会在每次发送这个请求前执行。它创建的值属于 **Local 作用域**，单次请求结束后不会持久写回环境。脚本本身保存在请求中，所以下次发送时会重新设置。本例针对手动 Send；在 Collection Runner 中，这个 Local 值也可能影响后续请求，直至被改写、删除或本次集合运行结束。

同名变量的优先级从高到低是：

**Local → Data → Environment → Collection → Global**。

Data 来自集合运行时传入的 CSV、JSON 等迭代数据。日常手动发送请求时，最常遇到的是 Local 覆盖 Environment、Environment 覆盖 Collection。`pm.variables.get()` 按上述优先级读取有效值；写入时，`pm.variables.set()` 设置临时 Local 值，`pm.environment.set()` 则修改环境变量。详见[变量作用域](https://learning.postman.com/docs/use/send-requests/variables/variables/)和[脚本变量 API](https://learning.postman.com/latest-v-12/docs/tests-and-scripts/write-scripts/postman-sandbox-reference/pm-variables)。

当“环境里明明改过 ID，发送时却还是旧值”时，就先检查当前请求和父级脚本是否设置了同名 Local 变量。

## 看清请求前脚本的自动执行过程

局部覆盖只是请求前脚本的一种用途。已有 Collection 还可能在脚本中统一生成认证头、请求编号等内容，所以请求页面上可见的静态字段并不一定是最终发送的全部信息。

### 公共脚本在集合层级查看

点击左侧 **Collection 名称 → Scripts → Before request**，可以查看和编辑集合的请求前脚本。官方文档常称这个入口为 **Pre-request**；它和单个请求里的同名入口属于不同层级。

执行顺序是 **集合 → 文件夹 → 请求**。集合脚本会在每个子请求发送前执行，不是整个集合只执行一次。下面按一次请求展示主要顺序；没有文件夹脚本时跳过该步。参见 [Postman 脚本执行顺序](https://learning.postman.com/docs/tests-and-scripts/write-scripts/intro-to-scripts/)。

```mermaid
sequenceDiagram
    actor U as 使用者
    participant P as Postman
    participant V as 变量作用域
    participant S as HTTP 服务
    U->>P: 点击 Send
    P->>P: 集合 → 文件夹 → 请求的前置脚本
    P->>V: 读取有效值，解析请求中的变量引用
    V-->>P: 地址、Token、文档 ID
    P->>S: 发送完成配置的 HTTP 请求
    S-->>P: 状态码、响应头、响应体
    P->>P: 执行响应后脚本并展示检查结果
```

因此，自动执行对日常操作可以是无感的，但脚本本身始终可查看。需要排查时，可以沿着这三个层级检查。

### 认证脚本如何引用 Token

标准 Bearer Token 使用前面的 Authorization 配置即可。如果已有集合通过脚本管理认证，例如需要兼容“裸 Token”和“已经带 Bearer 前缀的值”，会看到类似代码：

```javascript
// 按作用域优先级读取名为 mcphub_token 的变量。
const token = String(pm.variables.get("mcphub_token") || "").trim();

// 兼容两种输入，避免重复拼接 Bearer 前缀。
if (token) {
  const authorization = /^Bearer\s+/i.test(token)
    ? token
    : "Bearer " + token;

  // 为本次请求添加或更新 Authorization 请求头。
  pm.request.headers.upsert({
    key: "Authorization",
    value: authorization
  });
}
```

这段脚本的引用位置是 `pm.variables.get("mcphub_token")`。变量并没有出现在 Body 中，而且“脚本读取某个名称”也不等于请求里有 `{{mcphub_token}}` 占位符，所以不能只看 **Variables in request** 就判断它是否被使用。应检查脚本，或到 **All variables / Environment** 查看定义。

采用脚本管理 Authorization 时，让认证辅助配置使用 **No Auth**，并移除手工添加的重复 Authorization 头；采用内置 Bearer 认证时，则移除这段脚本里的认证逻辑。**让一个地方负责生成认证头**，才便于判断实际发送了什么。

这里的 No Auth 只表示不使用 Postman 的认证辅助配置，脚本添加的 Authorization 请求头仍会发送。不要把真实 Token 写进教程、截图或准备共享的导出文件。
{% endraw %}

## 用实际响应完成一次验证

请求配置好以后，还要核对服务返回的业务结果。HTTP 成功、协议成功和读取到正确文档，分别回答不同的问题。

例如，下面是一个简化的工具响应：

```json
{
  "jsonrpc": "2.0",
  "id": "read-1",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "这里是文档 10002 的示例正文。"
      }
    ],
    "isError": false
  }
}
```

检查时可以沿着这条顺序：

1. **HTTP 层**：请求是否成功到达服务，是否出现 401、403 等失败状态。
2. **JSON-RPC 层**：响应 `id` 是否对应请求，是否存在顶层 `error`。
3. **工具层**：`result.isError` 是否为 `true`，返回的文档与正文是否符合预期。

`200 OK` 不能单独证明工具执行成功，`isError: false` 也不能证明读到的是你想要的文档。集合里的检查全部通过，只能证明它实际编写的那些断言通过。

如果响应的 `Content-Type` 是 `text/event-stream`，看到的是 SSE 事件，需要查看 `data:` 中承载的 JSON-RPC 消息；不能直接把整个响应文本当成单个 JSON。JSON 与 SSE 都是这个版本允许的返回方式，见 [Streamable HTTP 传输规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)。

实际操作时，把地址和授权配置放进选中的环境；一次性文档 ID 直接改 Body；需要多个请求共同读取同一篇文档时，再用变量复用。出现结果不符时，先确认变量最终取值与实际发送内容，再检查服务的业务返回。Postman Console 可以辅助查看请求，但其中可能包含认证头，分享日志前应移除凭证。

这类独立于模型的请求验证，也能为 [Agent 工具接入与验收](/wiki/ai-llm-agent/)提供可重复检查的依据。
