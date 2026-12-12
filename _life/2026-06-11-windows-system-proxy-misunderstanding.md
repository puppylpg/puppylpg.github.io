---
layout: post
title: "Windows 系统代理不等于全局代理：v2ray 与 Zero Omega 的正确配置"
date: 2026-06-11 02:53:30 +0800
categories: [life, windows, v2ray, proxy, network]
tags: [v2ray, proxy, zero-omega, git, windows, network]
description: "Windows 系统代理不等于全局代理，大多数命令行工具根本不认它。本文厘清代理分层机制，给出 v2ray + Zero Omega 的正确配置方案。"
math: true
mermaid: true
---

1. Table of Contents, ordered
{:toc}

## 两个矛盾的发现

一次配置代理时，我遇到了两个看似矛盾的现象：

1. **v2ray 开了 PAC 模式，SwitchyOmega 也设了国内网站 Direct，但访问豆瓣依然很慢。**
2. **v2ray 开了"自动配置系统代理"，按理说所有流量都被接管了，但 Git 克隆 GitHub 仓库依然很慢，必须显式给 Git 配置 `http.proxy` 才变快。**

如果"系统代理"真的接管了系统上所有软件，这两个现象都不该出现。问题出在对"系统代理"这个名字的理解上。

## 核心误区：系统代理 ≠ 全局代理

Windows 的"系统代理"设置，本质上是操作系统贴出的一张**告示**，告诉应用程序："建议你们走这个代理"。但它**不是命令**，程序完全可以不理。

### 哪些程序会自动走系统代理？

| 程序类型 | 是否自动走系统代理 | 原因 |
|---------|------------------|------|
| Chrome / Edge | ✅ 会 | 浏览器自动读取系统代理 |
| 部分 UWP / 微软系应用 | ✅ 可能会 | 使用 WinHTTP / WinINET 网络栈 |
| **Git** | ❌ **默认不会** | 使用 libcurl，默认直连 |
| **Docker** | ❌ **默认不会** | 有自己的网络栈和配置 |
| Python / pip / npm | ❌ 默认不会 | 需要单独配置环境变量或配置文件 |
| PowerShell / CMD curl | ❌ 默认不会 | 取决于具体实现 |

这就是 Git 仍然很慢的原因：**它根本不 care Windows 的系统代理设置**，除非你用 `git config --global http.proxy` 亲口告诉它。

## 代理的三层结构

要理解为什么 SwitchyOmega 设了 Direct 国内网站还是慢，需要看清代理决策的三个层级：

```mermaid
flowchart TD
    User([用户访问豆瓣]) --> ZO{Zero Omega<br/>规则判断}

    ZO -->|匹配代理| ProxyPath[走 SOCKS5<br/>到 v2ray] --> Internet1[出国服务器]

    ZO -->|默认 Direct| DirectPath[Zero Omega 认为<br/>这是 Direct]
    DirectPath --> SysProxy{系统代理<br/>是否开启?}

    SysProxy -->|✅ 是| v2rayIntercept[v2ray 拦截<br/>PAC判断 / DNS解析] --> Internet2[豆瓣服务器<br/>⚠️ 变慢]
    SysProxy -->|❌ 否| RealDirect[真正直连<br/>不经过任何代理] --> Internet3[豆瓣服务器<br/>⚡ 快]

    style ProxyPath fill:#e3f2fd
    style RealDirect fill:#e8f5e9
    style v2rayIntercept fill:#fff3bf
```

当 v2ray 开启"自动配置系统代理"时，它实际上是在**第二层**接管了系统代理设置。此时：

- SwitchyOmega 选择"Direct"，意思是**把请求交给系统代理的 Direct 通道**
- 但系统代理的通道本身就是 v2ray 在管
- v2ray 拿到请求后，还要做 PAC 判断、DNS 解析、路由分析
- 国内网站本来可以直达，现在却被 v2ray "过一手"，DNS 可能被劫持到远端解析，或路由逻辑拖慢了握手

**SwitchyOmega 的 Direct 不等于绕过 v2ray**，它只是把请求扔进了 v2ray 掌管的系统代理管道里。

## 正确的配置方案

既然分层结构搞清楚了，解决方案就很简单：**让各层各司其职，不要重复决策**。

### v2ray：只做本地代理服务器

把 v2ray 的系统代理关掉，让它安静地做一个本地 SOCKS5 服务：

- **v2rayN**：底部状态栏切换为 **"不改变系统代理"**
- **Clash Verge**：关闭"系统代理"（System Proxy）开关
- **原生 v2ray-core**：本身就没有系统代理功能，无需改动

此时 v2ray 仍然在监听本地端口（默认 `127.0.0.1:10808`），随时待命，但不主动干涉任何程序的网络请求。

**路由策略仍然建议选择"绕过大陆"（Bypass LAN & China）**。虽然 Zero Omega 已经在浏览器层做了精分流，但 v2ray 端保留路由策略有两层价值：

1. **兜底防漏**：万一 Zero Omega 漏了某个国内 CDN（如 `*.bdstatic.com`、`*.alicdn.com`），被误发到 v2ray，"绕过大陆"会把它纠正回直连。
2. **命令行刚需**：Git、Docker、npm 这些无脑走代理的工具，全靠 v2ray 这层路由策略来避免国内流量绕路。

| v2ray 路由策略 | Git 克隆 GitHub | Git 克隆 Gitee | 效果 |
|---------------|----------------|---------------|------|
| **绕过大陆** | 走代理出国 ✅ | 直连 ⚡ | 各走各路 |
| **全局** | 走代理出国 ✅ | 也走代理出国 🐢 | 国内流量被拖累 |

因此，**"不改变系统代理"只是改变流量怎么进入 v2ray，进入后的路由规则依然生效**，保持"绕过大陆"是最稳妥的选择。

### Zero Omega：全权负责浏览器分流

在 Zero Omega 中创建一个代理情景模式：

| 设置 | 值 |
|------|-----|
| 协议 | SOCKS5 |
| 服务器 | 127.0.0.1 |
| 端口 | 10808 |

然后在 AutoSwitch 中按需配置：

```text
*.youtube.com proxy
*.google.com proxy
*.github.com proxy
*.openai.com proxy
# ... 其他需要代理的域名

* direct
```

**注意语法**：Zero Omega 的规则格式是 `域名 情景模式名`，不需要 `+` 前缀。`+proxy` 是 Surge/Clash 的语法，在 Zero Omega 里不识别。

### 分流后的流量路径

```mermaid
flowchart LR
    subgraph 海外网站 ["🌍 海外网站"]
        direction LR
        Y1[YouTube] --> Y2[Zero Omega<br/>代理规则] --> Y3[SOCKS5<br/>127.0.0.1:10808] --> Y4[v2ray<br/>出国服务器] --> Y5[YouTube ✅]
        style Y5 fill:#e3f2fd
    end

    subgraph 国内网站 ["🏠 国内网站"]
        direction LR
        D1[豆瓣] --> D2[Zero Omega<br/>默认 direct] --> D3[真正直连<br/>不经过 v2ray] --> D4[豆瓣 ✅]
        style D4 fill:#e8f5e9
    end
```

## 命令行工具怎么办？

浏览器由 Zero Omega 接管了，但 Git、Docker、npm 这些工具仍然需要手动告知：

```bash
# Git
git config --global http.proxy socks5h://127.0.0.1:10808
git config --global https.proxy socks5h://127.0.0.1:10808

# 当前 Shell 会话（影响 curl、wget、python requests 等）
export HTTP_PROXY=socks5h://127.0.0.1:10808
export HTTPS_PROXY=socks5h://127.0.0.1:10808

# Docker Desktop
# 在 Settings → Resources → Proxies 中填入 http://127.0.0.1:10809（需开启 v2ray 的 HTTP 代理端口）
```

这些工具**各自为政**，没有统一的"系统代理"能让它们全部自动遵从。

## 系统代理的另一个坑：.local 域名必须在进入代理之前拦下

### 现象

Windows 开着系统代理（比如 PandaFan 监听 `127.0.0.1:10080`）时，Chrome 访问 `http://raspberrypi.local/` 直接失败；把系统代理关掉改直连，立刻恢复。

直觉的修法是把 `raspberrypi.local` 加进代理客户端自己的“不走代理”域名列表（分流规则里的直连名单）。**但这样做没有任何效果。**

### 为什么代理客户端内部的“直连”救不了它

浏览器使用 HTTP 代理时，**自己并不解析域名**，而是把主机名字符串原样交给代理客户端（发一个 `CONNECT raspberrypi.local:80`），解析和连接都由代理客户端负责。所以请求一旦进入代理客户端，分流到哪里都一样：

- **判定走代理**：远端服务器去解析 `raspberrypi.local`，它当然不认识你家局域网里的树莓派，失败；
- **判定走直连**：代理客户端自己去解析，但它用的是普通的 DNS 查询流程。而 `.local` 域名不靠 DNS 服务器解析，靠的是**操作系统的 mDNS 组播**在局域网里喊话“谁是 raspberrypi”——代理客户端的 DNS 流程不做这件事，照样失败。

代理客户端里的“直连”意思是“客户端自己直接连”，**不是“把请求还给操作系统”**。分流规则决定的是请求进门之后走哪条通道，而解析失败发生在进门后的第一步，两条通道都走不通。

### 例外列表的隐藏规则：`<local>` 不匹配带点的主机名

正确的拦截位置是 **Windows 系统代理的例外列表**（设置 → 网络和 Internet → 代理 →“请勿对以下地址使用代理服务器”；对应注册表 `HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings` 的 `ProxyOverride`）。命中例外的地址，Windows 会直接告诉 Chrome“这个不用代理”，Chrome 自己请操作系统解析，mDNS 正常工作。

但这里有个坑：例外列表的默认值是 `<local>`，它**只匹配不含点的单段主机名**（比如 `http://raspberrypi/`）。`raspberrypi.local` 带着一个点，被 Windows 当成普通域名，照样发给代理。所以需要显式补上：

```text
<local>;*.local;192.168.31.*
```

`192.168.31.*` 是顺手加的：用 IP 访问内网服务（路由器的管理页、NAS 的 Web 界面等）同样不该经过代理。改完后 Chrome 一般立刻生效，不生效就重启浏览器让它重新读取系统代理设置。

两种路径的对比如下：

```mermaid
sequenceDiagram
    participant C as Chrome
    participant W as Windows（mDNS）
    participant P as 代理客户端
    participant R as 树莓派

    Note over C,R: 命中系统代理例外列表（修复后）
    C->>W: raspberrypi.local 是谁？
    W->>R: mDNS 组播询问
    R-->>W: 我是 192.168.31.219
    C->>R: 直接访问 ✅

    Note over C,R: 未命中例外（修复前）
    C->>P: CONNECT raspberrypi.local:80
    P->>P: 用自己的 DNS 解析（不做 mDNS）
    P-->>C: 解析失败 ❌<br/>分流规则根本轮不到执行
```

### 通用结论

只有本机或局域网才认识的名字——`.local`（mDNS）、hosts 文件里的自定义名、内网 IP 段——**必须在系统代理层就拦下来**，不能指望代理软件内部的分流规则。因为一旦请求被交给代理客户端，域名解析就由它接手，而这些名字只有操作系统的解析器才认识。

## 总结

1. **Windows 系统代理只是一张"告示"**，不是强制命令。浏览器会看，Git 等工具不看。
2. **v2ray 的系统代理和浏览器插件不要同时管分流**，否则两层规则会打架，国内网站反而被拖累。
3. **最佳实践**：v2ray 只做本地 SOCKS5 服务器，浏览器分流完全交给 Zero Omega，命令行工具各自单独配置。
4. 代理配置烦人，正是因为**每个程序都有自己的网络栈和配置方式**，没有一键全局的银弹。
5. **只有操作系统能解析的名字**（`.local`、hosts 自定义名、内网 IP）要写进系统代理的例外列表。代理客户端内部的“直连”规则帮不上忙——请求进门之后，域名就由客户端自己解析了，而这些名字它解析不了。
