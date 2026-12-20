---
title: "DeepSeek Harness 插件的发现与安装"
date: 2026-12-20 20:50:45 +0800
categories: [ai, tools]
tags: [deepseek, dsh, harness, plugin, npm, pnpm]
description: "没加索引源，DSH 为什么也能装插件？从 Maven 和 npm 说起，看看几个插件市场有什么区别，以及 DSH 怎么把 Agent 主循环也做成了插件。"
---

1. Table of Contents, ordered
{:toc}

我给 DeepSeek Harness（DSH）装 [dsh-context](https://github.com/bowenliang123/dsh-context) 时，“插件 → 发现”里连一个索引源都没加。直接敲下面这行命令，居然就装上了。

```bash
dsh plugin --profile web add dsh-context
```

- **没告诉 DSH 去哪个市场找，它怎么知道上哪儿下载？** `dsh-context` 本身就是 npm 包名，拿着名字就能去 npm 仓库下载。
- **命令执行成功了，怎么桌面版里没这个插件？** `--profile web` 把插件装到了 Web 版。要装到桌面版，得写 `--profile desktop`。

## 已经知道包名，还需要插件市场吗？

写 Java 的时候，我经常去 [MVN Repository](https://mvnrepository.com/) 搜一个库，找到 Maven 坐标，把依赖声明复制进 `pom.xml`。Maven 拿着坐标去配置好的仓库下载 JAR。下次在另一个项目里用同一个库，直接复制那段 XML 就行，根本用不着再打开搜索网站。

DSH 装插件也是这个道理。

| 要做的事 | Java 项目 | DSH 插件 |
|---|---|---|
| 去哪里搜 | MVN Repository | 原生“发现”、社区插件市场 |
| 怎么指定要装的包 | Maven 坐标 | npm 包名和版本，如 `dsh-context@0.94.0` |
| 去哪里下载 | Maven Central、公司私服等 | npm registry、镜像或私服 |
| 谁负责下载、解析依赖 | Maven | DSH 调用的 pnpm |

所以在 DSH 里，要分清两种“源”。

- **插件索引源**提供一份可以搜索的目录。比如我想看看每次调用模型时，哪些内容占了最多的 token。只知道这个需求，得先去市场里搜，才知道有个插件叫 `dsh-context`。
- **npm registry** 是存放包的仓库。拿着 `dsh-context` 这个名字，包管理器就能去仓库查版本、下载代码。

**插件市场解决的是怎么发现插件。** 别人直接把包名告诉我，DSH 就能调用包管理器 pnpm 去下载、安装。

```mermaid
flowchart TB
    A("不知道包名") --> B("在市场里搜，选中插件")
    C("知道包名") --> D("在命令里写包名")
    B --> E("DSH 调用 pnpm")
    D --> E
    E --> F("从 npm 仓库获取包")
    F --> G("安装到指定的 profile")
    style E fill:#dbeafe,stroke:#2563eb
```

## 同一台电脑，为什么要装两次？

只用桌面版的话，**给桌面版装一次就够了**，也用不着启动 `dsh web`。

这里的 profile 就是一套应用配置。Web 和桌面版各有一套，各自记录装了哪些插件、启用了哪些插件。

[桌面版](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/desktop/README.zh.md)用 Electron 显示界面，自己会启动一个本地后端。再执行 `dsh web`，就会多启动一个后端。浏览器连的是这个新进程。

```mermaid
flowchart TB
    A("浏览器") --> B("Web 后端")
    C("桌面 App") --> D("桌面版后端")
    B -->|加载| E("web 的插件")
    B -->|读写| S[("会话记录")]
    D -->|读写| S
    D -->|加载| F("desktop 的插件")
    style S fill:#dbeafe,stroke:#2563eb
```

两边默认共用 `~/.dsh/sessions/` 里的会话记录。所以我在桌面版里开的会话，Web 里也能看到。当时我只给 Web 装了 `dsh-context`，同一段会话在 Web 里打开，“轨迹”旁边就多了“上下文”和“编队”。

**会话是共用的，插件是各装各的。**

### 把插件装到桌面版

直接在桌面版点“插件 → 添加插件”，填 `dsh-context`，装完点“立即启用”就行。这里也不用先加索引源。

如果用命令行，macOS 上要用[桌面应用自带的 `dsh`](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/desktop/README.zh.md#bundled-command-runtime)。先打开一次桌面版，让它初始化 `desktop`。等手头的任务跑完，完全退出应用，再执行下面的命令。

```bash
# 安装插件
dsh plugin --profile desktop add dsh-context

# 检查桌面版装了哪个版本
dsh plugin --profile desktop list dsh-context --depth 0
```

重新打开桌面版，到“插件 → 已安装”里检查开关。再打开一段会话，看看“轨迹”旁边有没有“上下文”。

> 如果终端提示 `command not found: dsh`，在桌面版的应用菜单里选“管理 dsh 命令…”，装好后新开一个终端。装过多个版本的话，可以用 `type -a dsh` 看看终端调用的是哪一个，用 `dsh --version` 查看版本。

有些插件的安装命令里还多了个 `-w`，比如 [IM 机器人](https://github.com/xmanrui/dsh-im)。

```bash
dsh plugin --profile desktop add -w @xmanrui/dsh-im
```

[DSH 会把 `add` 后面的参数交给 pnpm](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/cli/README.zh.md)。`-w` 是 pnpm 的 `--workspace-root`，表示装到工作区根项目。决定装到桌面版的还是 `--profile desktop`。

## npm 和 pnpm，第二次安装到底省了什么？

两个 Java 项目依赖同一版本的库，通常可以共用 Maven [本地仓库](https://maven.apache.org/guides/introduction/introduction-to-repositories.html)（`~/.m2/repository`）里的同一个 JAR。npm 和 pnpm 呢？

这里说的 `npm` 是终端里用的那条命令。它和 [pnpm（performant npm）](https://pnpm.io/faq#what-does-pnpm-stand-for) 都是包管理器，都能从 npm 仓库装包。

- **npm** 可以复用[缓存里的压缩包](https://docs.npmjs.com/cli/v11/commands/npm-cache/)，通常还要往每个项目的 `node_modules` 里各解压一份。
- **pnpm** 把解压后的文件放进[本机的共享存储](https://pnpm.io/motivation)，多个项目可以复用这些文件。这一点更像 Maven。

![两个项目安装同一版 dsh-context。npm 通常各解压一份，pnpm 可以让两个项目复用底层文件。](/assets/img/ai/dsh-plugins/npm-pnpm-storage.svg){: .w-100 }

我用两个空项目试了一下，缓存齐全时，npm 和 pnpm 都能离线完成第二次安装。**两者都能省掉重复下载，pnpm 还可以让不同项目共用解压后的文件。**

我给 Web 和桌面版装的 `dsh-context` 版本一样。第二次安装时，pnpm 打印了这么一行。

```text
Progress: resolved 2, reused 2, downloaded 0, added 2, done
```

下载了 0 个包，怎么还新增了 2 个？插件本身算一个，它依赖的 `zod` 算另一个。这两个包本机都有了，直接复用就行。对桌面版来说，它们又确实是新装的。

所以，**卸载 Web 版的 `dsh-context` 不影响桌面版**。就像两个项目共用本地仓库，从一个项目的 `pom.xml` 里删掉一条依赖，另一个项目照样能用。

```bash
# 只卸载 Web 版的插件
dsh plugin --profile web remove dsh-context
```

## 一个“发现”，两个“插件市场”

装完 DSH Market 和 DSH Plugin Hub，我的桌面版里有三个地方能找插件。“插件”页里并排放着“发现”和“插件市场”，点开“设置”，里面还有个“插件市场”。

**Awesome DSH Plugin 负责整理插件目录，DSH Market 负责把这份目录做成好用的市场界面。** DSH Plugin Hub 是另一家市场，有自己的目录。

这几个项目都由社区维护。DeepSeek 官方提供的是[“发现”这个入口和索引格式](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/plugin-market.zh.md)。我用的桌面版 0.3.0-rc.4 没有预置索引源。

```mermaid
---
config:
  flowchart:
    nodeSpacing: 22
    rankSpacing: 40
    padding: 9
---
flowchart TB
    A("DeepSeek Harness") --> B("官方内置<br/>发现")
    A --> C("社区插件<br/>DSH Market")
    A --> D("社区插件<br/>Plugin Hub")
    B -->|订阅| F("DSH.SO")
    B -->|订阅| E("Awesome<br/>DSH Plugin")
    C -->|读取| E
    D -->|读取| G("dsh-plugin.org")
    style A fill:#dbeafe,stroke:#2563eb
    style B fill:#dbeafe,stroke:#2563eb
    style C fill:#d1fae5,stroke:#059669
    style D fill:#d1fae5,stroke:#059669
    style E fill:#fef3c7,stroke:#d97706
```

| 桌面版入口 | 怎么用 |
|---|---|
| 插件 → 发现 | 在“实验性插件”中启用“自定义插件索引”，再添加 [Awesome 的索引](https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json)或 [DSH.SO 的索引](https://cdn.dsh.so/market/index.json) |
| 插件 → 插件市场 | 安装 [`dshmarket`](https://github.com/dsh-market/dsh-market/blob/main/README.zh.md) 并启用 |
| 设置 → 插件市场 | 安装 [`dsh-plugin`](https://github.com/dshplugin/dsh-plugin-hub) 并启用 |

DSH Market 在 GitHub 上的仓库叫 `dsh-market`，在“添加插件”里填的包名是 **`dshmarket`**，中间没有连字符。

安装 DSH Market 时，只会装上 `dshmarket` 和它的依赖。市场里列出来的几千个插件，要等你点了安装才会下载。

### 都用 Awesome，为什么 DSH Market 更好逛？

假如我已经知道要装 `dsh-context`，在哪儿搜都差不多。但要是没想好装什么，想先看看大家都在用哪些插件，**谁排在前面就很重要了**。这跟在 GitHub 上找开源项目时按 Star 排序是一个道理。

我从 [Awesome 2026 年 12 月 20 日发布的目录包（.tgz）](https://registry.npmjs.org/dsh-plugin-catalog/-/dsh-plugin-catalog-2026.1220.38020.tgz)里挑了四个自己装过的插件，分别按两个入口的默认规则排了一次。

![四个插件按索引顺序和近 30 天下载量排列。对话回退从四个中的第一个变成最后一个，dsh-context 按下载量排在最前面。](/assets/img/ai/dsh-plugins/awesome-sorting.svg){: .w-100 }

同样四个插件，`dsh-rewind-plugin` 在左边排第一，到了右边却排最后。解开 [Awesome 的目录包](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)就知道为什么了。里面有两个 JSON 文件，两个入口各读一份。

| 对比项 | 原生“发现”加 Awesome 索引 | DSH Market |
|---|---|---|
| 读哪个文件 | `index.json` | [`plugins.json`](https://github.com/dsh-market/dsh-market/blob/v1.88.5/src/regions.ts#L103-L178) |
| 默认怎么排 | 沿用索引里的顺序 | 近 30 天下载量从高到低 |
| 还能按什么排 | 发布时间 | GitHub Star、收录时间 |

我一开始以为“发现”是按包名字母顺序排的。可要真按字母排，`dsh-context` 应该在 `dsh-rewind-plugin` 前面。实际上，谁在索引文件里排得靠前，谁就先显示。

**原生“发现”其实也能按 Star 排。** [官方索引规范](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/plugin-market.zh.md#index-format)允许维护者自己声明排序项。可我拿到的 Awesome 索引里，`sortKeys` 是空的。要是维护者把 Star 加进去，再填上每个插件的 Star 数，同一个“发现”页面就能按 Star 排了。

DSH Market 读的完整目录里有这些数据。我装的 1.88.5 版[默认按近 30 天下载量排](https://github.com/dsh-market/dsh-market/blob/v1.88.5/src/client/sort-preference.ts#L38)，合计了 npm 和 npmmirror 的记录。输入关键词以后，[搜索相关性优先](https://github.com/dsh-market/dsh-market/blob/v1.88.5/src/client/market-data.ts#L990-L1044)。

下载量和 Star 可以分开选。比如 `dsh-mnemon` 的下载量比 `@xmanrui/dsh-im` 高，Star 却少得多，只有 1,289 个，后者有 4,147 个。换个排序方式，两者的位置就反过来了。

所以我装了 DSH Market 之后，就把 Awesome 从“发现”里移除了。**“发现”里取消了订阅，DSH Market 照样能读 Awesome 的目录。** 我在“发现”里只留了 [DSH.SO](https://www.dsh.so/zh/about/)。它是另一家独立的社区项目，会对插件做安装验证和安全审计。

### 为什么还留着 Plugin Hub？

因为我拿 Awesome 和 Plugin Hub 对了一下，两边各有一半左右的包，在另一家搜不到。

下面是 2026 年 12 月 13 日那次统计的结果。我用的是 [Awesome 的原生索引](https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json)和 [Plugin Hub 的中文目录](https://api.dsh-plugin.org/plugins.zh.json)。后者按当时客户端的规则只取已验证的条目、排除市场自身，两边都按 npm 包名去重。

| 在哪儿能搜到 | 包名数 | 例子 |
|---|---:|---|
| 两边都有 | 3,887 | `dsh-context` |
| 只在 Awesome 索引里 | 4,307 | `dsh-plan-note` |
| 只在 Plugin Hub 目录里 | 3,935 | `dsh-synapse` |

这次统计里，Awesome 有 8,194 个包名，Plugin Hub 有 7,822 个。合起来去重，一共 12,129 个。**一个市场搜不到，换一家试试。** 即使两家都没收录，只要作者发布了能安装的 npm 包，拿到包名照样可以装。

那能不能把 Plugin Hub 的目录也加到原生“发现”里，少装一个市场插件？我拿上面那份中文目录试过，DSH 校验没通过。它的最外层是数组，DSH 要求的是带 `format` 和 `plugins` 字段的对象。都是 JSON，格式却不一样。[Plugin Hub 的维护者也解释过这个问题](https://github.com/dshplugin/dsh-plugin-hub/issues/657#issuecomment-6701559669)。

### 静态索引怎样更新

“发现”里加的 Awesome 索引，确实就是一份提前生成好的 JSON 文件。以我之前订阅的 [dshmarket.com 镜像](https://dshmarket.com/index.json)为例，摘一条记录，省略描述、分类等字段，大致长这样。

```json
{
  "format": 1,
  "title": "Awesome DSH Plugin",
  "metadata": { "sortKeys": {} },
  "plugins": [
    {
      "name": "dsh-context",
      "versions": [{
        "version": "0.94.1",
        "publishTimestamp": 1797099445,
        "source": { "type": "npm" }
      }]
    }
  ]
}
```

里面有包名、版本、发布时间和下载来源，插件代码还在 npm 仓库里。2026 年 12 月 14 日我读到的那份镜像有 8,194 条记录，解压后大约 6.7 MB，压缩传输只要 2 MB 左右。下载一次，搜索、筛选、排序就都能在本地完成。

代价是 npm 上已经有了新版，“发现”里可能还看不到。

1. [Awesome 定时检查更新](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/blob/main/.github/workflows/build-site.yml)，重新生成索引。
2. [dshmarket.com 的镜像](https://github.com/dsh-market/dsh-market/blob/main/.github/workflows/build-site.yml)再从 Awesome 同步这份文件。
3. [DSH 本地还会缓存 10 分钟](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/boot/plugin-market/README.zh.md)。点“刷新”能跳过本地缓存，但如果镜像上的文件还没变，刷多少次都一样。

**刷新索引只会更新目录。** 要升级已经装到本机的插件，还得去“已安装”里操作。

## DSH 的“一切皆插件”，连 Agent 主循环也算吗？

**DSH 把 Agent 自己的主循环也做成了插件。** 模型调用、工具管理、会话存储，也都可以通过插件组合起来。

比如模型说要读一个文件，DSH 就调用工具去读，把读到的内容发回给模型。模型可能又要调用别的工具。负责一轮轮驱动这个过程的插件，就叫 [`dsh-agent-loop`](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/agent-loop/README.zh.md)。

它和前面装的 `dshmarket` 有什么区别？一个是预装的，一个是后来从 npm 下载的。**运行起来，两个插件用的是同一套插件框架 Cordis。**

```mermaid
---
config:
  flowchart:
    nodeSpacing: 16
    rankSpacing: 33
    padding: 9
---
flowchart LR
    A("DSH 的插件框架<br/>Cordis")
    A --> B("预装组合包<br/>dsh-base")
    A --> C("额外安装的<br/>组合包")
    B --> D("dsh-agent-loop<br/>Agent 主循环")
    B --> E("会话存储")
    B --> F("工具管理")
    B --> G("模型调用")
    C --> H("dsh-context<br/>上下文分析")
    C --> I("dshmarket<br/>插件市场")
    C --> J("dsh-im<br/>IM 机器人")
    style A fill:#dbeafe,stroke:#2563eb
    style B fill:#fef3c7,stroke:#d97706
    style C fill:#d1fae5,stroke:#059669
    style D fill:#fef3c7,stroke:#d97706
```

| 对比项 | `dsh-agent-loop` | `dshmarket` |
|---|---|---|
| 谁提供 | DeepSeek 官方 | 社区 |
| 怎么装 | 随 DSH 一起安装 | 额外安装 npm 包 |
| 干什么 | 驱动 Agent 运行 | 浏览、安装和更新插件 |
| 少了它会怎样 | 没有替代实现时，无法创建或恢复 Agent | 少了一个市场，仍然能聊天、用工具 |

预装的插件也有可选的。比如前面用到的[自定义插件索引](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/plugin-market.zh.md#turn-on)就随 DSH 一起提供。关掉它，“发现”页签会消失，Agent 还是能照常运行。

### Plugin 和 Bundle 有什么关系？

我在桌面版的 `~/.dsh/profiles/desktop/package.json` 里搜了一下。`dsh.profile.bundles` 里能找到 `dshmarket` 和 `@deepseek-ai/dsh-base`，却找不到 `dsh-agent-loop`。

因为这里列的是 Bundle。

- **Plugin（插件）** 是实际干活的代码，比如驱动 Agent 运行的主循环。
- **[Bundle（组合包）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/publish.zh.md#L10-L16)** 是带有 `dsh.bundle` 声明的 npm 包。它通过一份配置告诉 DSH 要加载哪些插件，或者怎样调整已有插件。

**一个 Bundle 可以引入多个 Plugin。** 打开桌面版自带的 [`dsh-base` 的 `cordis.patch.yml`](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/bundle/base/cordis.patch.yml#L551-L554)，就能找到主循环这一项。

```yaml
- id: agent-loop
  name: '@deepseek-ai/dsh-agent-loop'
```

再看 [`dshmarket` 的 `cordis.patch.yml`](https://github.com/dsh-market/dsh-market/blob/v1.88.5/cordis.patch.yml)，它只加了一个插件。

```yaml
- insert:
    - id: dsh-market
      name: 'dshmarket'
```

对比一下 `name` 就很清楚了。`dsh-base` 加载了另一个包里的 `dsh-agent-loop`。`dshmarket` 加载的就是它自己，**一个 npm 包同时提供了组合包配置和插件代码**。

### 主循环也能换掉吗？

可以。用 Java 来类比，就是接口和实现类的关系。

DSH 把 Agent 拆成了[两个包](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/core.zh.md)。

- **`dsh-agent`** 定义 Agent 的公共接口。
- **`dsh-agent-loop`** 提供默认实现，负责创建 Agent、驱动主循环。

```mermaid
---
config:
  flowchart:
    nodeSpacing: 26
    rankSpacing: 50
    padding: 11
---
flowchart TB
    A("聊天服务") --> D
    B("子 Agent 管理插件") --> D
    C("其他扩展插件") --> D
    D("Agent 公共接口<br/>dsh-agent")
    D -->|默认实现| E("官方主循环<br/>dsh-agent-loop")
    D -.->|可替换实现| F("自定义 Agent Loop")
    style D fill:#dbeafe,stroke:#2563eb
    style E fill:#d1fae5,stroke:#059669
    style F fill:#fef3c7,stroke:#d97706
```

比如一个插件想创建子 Agent，调用 `ctx.agents.create()` 就行。它依赖的是 `dsh-agent` 提供的公共接口。只要接口不变，底下换一套主循环，这行代码也不用改。

默认情况下，`dsh-agent-loop` 会注册一个 `AgentFactory`，负责创建和恢复 Agent。[同一个注册表只能有一个工厂](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/agent/src/index.ts#L411-L475)。所以自己写了一个主循环，要在组装 DSH 时用它换掉默认实现。两个一起注册会报错。

这也是我觉得 DSH 的“一切皆插件”最有意思的地方。装一个工具插件，可以让 Agent 多做一件事。**换掉主循环，连 Agent 做事的方式都能改。**

更多关于 Agent 如何调用工具、恢复会话的讨论，见 [AI 知识地图](/wiki/ai-llm-agent/)。
