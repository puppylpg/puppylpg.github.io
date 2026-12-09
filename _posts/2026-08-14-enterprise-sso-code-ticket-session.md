---
title: "从原理到实操：企业 SSO 的角色、配置与完整登录流程"
date: 2026-08-14 20:00:33 +0800
categories: [tech, security]
tags: [sso, authentication, oidc, session, security]
description: "从酒店入住、泳馆入场和短信领房卡理解企业单点登录，再沿实际请求看一次性 Code 如何兑换 Ticket、业务后端如何校验身份并建立 Session。"
---

1. Table of Contents, ordered
{:toc}

## 从住酒店理解单点登录
{: id="先看类比时序身份登记中心如何通知业务系统"}

### 办一次入住，为什么泳馆和健身房都能认出你？

假设你订了三晚酒店，附近的泳馆和健身房都对住客开放。你在酒店前台出示过身份证，下午去游泳、晚上去健身，还要分别登记两次吗？两家场馆都认可酒店的入住记录，就可以请酒店确认你的住客身份。

> 员工在统一认证中心登录一次，只要这次登录仍然有效，报表系统和考勤系统都可以向它确认员工身份。这就是 **SSO（Single Sign-On，单点登录）**。企业可以集中管理密码、多因素认证、账号停用和登录审计。
>
> 你在报表系统点“登录”，浏览器把你带到 SSO，由 SSO 核验你的企业账号和密码。**就身份认证而言，你实际登录的是 SSO。**
>
> 报表后端从 SSO 取得属于本系统的身份凭据（Ticket）和用户标识，为你建立本地会话。你访问报表时，后端拿 Ticket 向 SSO 核验，确认这次请求属于哪位员工。**这就是业务上所说的“你登录了报表系统”。**
>
> 即使你从未用过考勤系统，只要刚才的 SSO 登录仍然有效，考勤后端也能取得自己的 Ticket，为你建立考勤系统的会话。整个过程只需在 SSO 登录一次。

酒店确认你是住客。至于你的房型是否包含免费游泳，由泳馆按自己的规则决定。

> 对应到报表系统，**身份认证**由 SSO 完成，业务后端据此知道当前登录的是哪位员工。**访问授权**由报表后端负责。员工打开某张报表时，后端按该员工的角色和数据权限决定是否返回报表内容。

### 泳馆为什么需要一张有期限的 Ticket？

你去游泳时，泳馆只需问酒店一句“这位客人现在还住在这里吗？”假设你订了三晚，酒店按预订日期给了三天有效的票，你却住了一晚就退了房。如果泳馆只看票面日期，剩下两天你照样能以住客身份游泳。

把票的有效期缩短，泳馆凭旧票继续放行的时间也会缩短。要在你退房后第一次回来游泳时就发现变化，酒店可以在退房时撤销这张票。泳馆再拿票一问，酒店就会答复“这位客人已经退房”。

> **Ticket 是业务系统向 SSO 核实这次登录是否仍然有效时使用的凭据。** 到期是它能用的最晚时间，SSO 也可以提前撤销它。本文的报表后端在每次受保护请求上都向 SSO 校验 Ticket，因此能在撤销后的下一次请求上发现它已经失效。

### Ticket 的期限为什么又不能太短？

再看正常入住的情形。你上午游了一次，午饭后又回来，仍然住在酒店。如果上午那张票还有效，泳馆拿它向酒店核实一次，你就能入场。如果票只有一分钟有效，泳馆下午就得先请酒店重发一张。住客身份没有变化，却多了一次领票手续。

> 你在报表系统花两分钟看完第一页，点击“下一页”。如果 Ticket 一分钟就到期，按本文的登录流程，浏览器要再跳到 SSO 并返回，后端拿到新票才能继续处理请求。只要 SSO 仍然记得你，这一趟就可以免输密码。**让 Ticket 覆盖一段正常使用时间，后端就能拿同一张票逐次校验，省下反复领票的往返。**

### 后端能从 Ticket 里看出几点到期吗？
{: id="ticket-contents-and-expiry"}

酒店可以只给泳馆一个票号，把住客姓名和到期时间留在前台登记簿里。它也可以把住客、适用场馆和到期时间都写在票上，再盖章。泳馆拿到前一种票，要问前台才知道几点到期。拿到后一种票，当场就能读到。

> **不透明票据**可以是一串随机字符。后端拿到的是完整票号，用户、所属应用、过期时间和撤销状态由认证中心关联保存。后端无法从字符本身推算期限，但认证中心可以在签发时单独返回有效期。例如，OAuth 的兑换响应若包含 `expires_in: 3600`，表示这次签发的访问令牌（Access Token）有效一小时，后端在收到响应时就能算出预定到期时间。[OAuth 令牌响应](https://www.rfc-editor.org/rfc/rfc6749.html#section-5.1)
>
> **签名 JWT（JSON Web Token）** 通常是用点号分隔的三段字符串，依次为头部、载荷和签名。以 OpenID Connect 用来确认登录身份的 ID Token 为例，后端可以读到谁签发了它（`iss`）、用户是谁（`sub`）、发给哪个应用（`aud`）、何时签发（`iat`）以及何时到期（`exp`）。常见的仅签名 JWT 可以直接解码读取。后端验证签名、签发方、接收方和有效期后，才能信任这些内容。HTTPS 保护的是传输过程。[OpenID Connect 的 ID Token 定义](https://openid.net/specs/openid-connect-core-1_0.html#IDToken)

### 提前退房后，旧票还能用多久？
{: id="ticket-revocation-window"}

假设酒店 10:00 签发泳票，住客 10:01 就退了房，酒店当即撤销他的票。泳馆如果收的是一张短期票，可以只认票面的时限。它也可以收一张期限较长的票，但隔一段时间就向前台确认一次。两种做法放到报表系统里，区别如下。

> 员工读取报表 API 时，后端可以根据请求携带的 Access Token 验票。这类访问令牌也可以采用签名 JWT 格式。下面比较认证中心不主动通知撤销时的两种做法。[JWT 格式的 OAuth 访问令牌](https://www.rfc-editor.org/rfc/rfc9068.html#section-2.2)
>
> | 后端怎样验票 | 10:01 撤销以后会发生什么 | 代价 |
> |---|---|---|
> | **短票，本地验签**。签名令牌在 10:10 到期，后端每次请求都检查签名、归属和期限。 | 签名仍然有效。后端看不到 10:01 的撤销，旧票可能再用 9 分钟，到 10:10 才会被拒绝。 | 请求无需在线查票，但合法用户也要更频繁地领新票。 |
> | **长票，在线查状态**。票在 15:00 到期，上次验票成功是 10:00，后端只信任这个结果 2 分钟。 | 10:02 起的第一笔请求必须先向认证中心查票。若员工直到 10:30 才回来，就在 10:30 验票并拒绝，中间无需运行定时任务。 | 领票次数少了，但需要查状态的请求多一次网络往返，也依赖认证中心可用。 |
>
> **本地验签**能确认票由可信方签发、内容完整。**在线验票**还能查到签发后的撤销记录。仅做本地检查时，旧票最多能用到票面到期。每次请求都在线查票时，撤销后的下一笔请求就会被拒绝。缓存验票结果时，后端最晚在缓存到期后的第一笔请求上重新查票，缓存时长也不能超过票的剩余寿命。[OAuth 在线查票与缓存](https://www.rfc-editor.org/rfc/rfc7662.html#section-4)
>
> 短票增加的是换票次数。支持刷新令牌（Refresh Token）时，后端可以在用户无感的情况下换取新的 Access Token。若目的是停用账号，认证中心还要拒绝为该账号续发新票。这些期限只有落实到业务请求上才管用。如果报表后端只在登录时验证一次 ID Token，之后一直信任自己的 Session，缩短 ID Token 的期限也不会让已建立的业务会话跟着到期。[OAuth 刷新令牌](https://www.rfc-editor.org/rfc/rfc6749.html#section-6) · [OpenID Connect 的 ID Token 有效期](https://openid.net/specs/openid-connect-core-1_0.html#IDToken)

### 去泳馆的路上，为什么带 Code？
{: id="为什么先给-code再用它领-ticket"}

现在你还在酒店前台，准备第一次去泳馆。酒店已经确认你是住客，怎样把 Ticket 交给泳馆？最省事的办法似乎是把票递给你，让你顺路捎过去。可这张票要供泳馆反复使用。万一路上掉了，捡到的人手里就有了一份仍然有效的住客凭据。

酒店可以给你一张**一次性取票码（Code）**。到了泳馆，你把码交给前台。泳馆通过它和酒店之间的“私密通道”报上自己的身份和取票码，酒店核对后，直接把 Ticket 交给泳馆保管。这样，需要长期保存这张票的是泳馆，路上需要你帮忙带的只有取票码。

> 在报表系统里，住客捎票对应的是**浏览器跟随重定向，把凭据带回业务系统**。假设 SSO 直接把 Ticket 放进回调地址，浏览器会看到下面这次跳转（示例值均为占位符）。
> {: id="能反复使用的-ticket-如果泄露了呢"}
>
> ```text
> SSO → 浏览器
> HTTP/1.1 302 Found
> Location: https://app.example.com/auth/callback?ticket=DEMO_TICKET
>
> 浏览器 → 报表后端
> GET /auth/callback?ticket=DEMO_TICKET HTTP/1.1
> Host: app.example.com
> ```
>
> 两处 `ticket=` 后面都是完整票值。HTTPS 会加密网络传输，但浏览器仍能读到这个 URL，接收请求的网关也可能把它写进访问日志。泳馆和酒店之间的“私密通道”，对应的就是**报表后端与 SSO 之间经过应用身份验证的 HTTPS 通信**。SSO 可以在这条通道上直接把 Ticket 返回给报表后端，全程无需经过浏览器。

### 取票码也可能丢，为什么可以让住客带？

你走到泳馆，前台就能当场领票。Ticket 要覆盖后面多次游泳，**Code 只需撑过从酒店到泳馆的这一趟**。假设路上掉的是取票码，过了取票时间，它就作废。如果泳馆已经领走了票，即使码上写的时限还没到，别人再捡到它也领不到第二张。

> 浏览器收到 Code 后就会跳回报表系统，后端随即发起兑换，所以 Code 的有效期可以设得很短。SSO 验证应用身份、确认 Code 签给该应用，并在兑换成功时**一次性核销**。这样，已经用过的 Code 即使泄露也无法再兑换。尚未使用的 Code 在到期前仍然敏感，回调时还应核对它对应的是当前浏览器发起的那次登录。
> {: id="为什么不能直接把-code-当成-ticket"}
>
> ```text
> 1. SSO → 浏览器：把 Code 放进已登记的回调地址
> HTTP/1.1 302 Found
> Location: https://app.example.com/auth/callback?code=DEMO_CODE
>
> 2. 浏览器 → 报表后端：跟随跳转，递交同一个 Code
> GET /auth/callback?code=DEMO_CODE HTTP/1.1
> Host: app.example.com
>
> 3. 报表后端 → SSO：通过 HTTPS 提交 Code 和应用凭据
> POST /api/code/exchange HTTP/1.1
> Host: sso.example.com
> Content-Type: application/x-www-form-urlencoded
>
> app_id=report&app_key=DEMO_APP_KEY&code=DEMO_CODE
>
> 4. SSO → 报表后端：核销 Code，把 Ticket 返回给兑换方
> HTTP/1.1 200 OK
> Content-Type: application/json
>
> {"success":true,"data":{"ticket":"DEMO_TICKET","username":"demo-user"}}
> ```
>
> 这四条报文只列与兑换有关的字段。Code 随浏览器进入报表系统，Ticket 只出现在 SSO 发给报表后端的响应里。
>
> OAuth 2.0 将这种**通过浏览器传递授权码，再由客户端兑换访问令牌**的标准流程称为**授权码模式（Authorization Code Grant）**。本文的自研 SSO 借用了这种兑换方式，得到的是本协议的 Ticket。[OAuth 2.0 授权码模式](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1)

### 再看一下授权码模式在现实中的一种实际应用

有些酒店支持用短信验证码领取电子房卡。以 Entrava Key 为例，住客在 App 里输入入住时登记的手机号，会收到一个三分钟内有效的验证码。填入验证码，酒店签发的电子房卡就会绑定到这部手机。住客只在领卡时使用验证码，之后每次开门都使用电子房卡，直到约定的退房时间。[Entrava Key 手机房卡说明](https://openkeyhelp.zendesk.com/hc/en-us/articles/30870140832269-Entrava-Key-App-FAQ-Hotel)
{: id="再看酒店的电子房卡"}

## 正式流程：登录、再次访问与统一退出
{: id="正式流程从访问页面到获得-ticket"}

以员工打开 `/workspace/report?id=42` 为例，先从一次[没有 Ticket 的登录](#sso-login)走到报表成功显示。员工第二天再来，走的是[已有 Ticket 的访问流程](#sso-ticket-access)。点击退出时，才会发起[统一退出](#sso-logout)。
{: id="第-2-步按本地是否有-ticket-分流"}

| 组件或凭据 | 酒店和泳馆里的对应物 | 在一次报表访问中做什么 |
|---|---|---|
| <span id="浏览器在几个地址之间搬运请求和响应">浏览器</span> | 在酒店与泳馆之间递送取票码的住客 | 跟随 `302` 跳转，向各自的域名发送 Cookie，把 Code 交到业务系统的回调地址 |
| <span id="统一入口把同一个公开地址分发给正确服务">统一入口</span> | 泳馆对外的接待处 | 接收同一业务域名的 HTTPS 请求，将静态资源交给前端，将业务 API、回调和退出请求交给后端，透传查询参数、Cookie 和跳转响应 |
| <span id="后端系统完成协议闭环并建立本地登录态">报表后端与业务 Session</span> | 泳馆及其保存的本场馆记录 | 为当前浏览器建立本地会话，从会话中找到 Ticket，核验员工身份并检查报表权限 |
| <span id="sso作为统一身份的权威来源">SSO 与统一登录会话</span> | 酒店前台及入住记录 | 认证员工并记住这次登录，供多个接入系统确认同一身份 |
| Code / Ticket | 住客递送的取票码 / 泳馆领到的票 | Code 随浏览器返回，Ticket 由报表后端兑换、保存并提交校验 |
{: id="换成各方视角每个参与者在各阶段做了什么"}

下文使用脱敏地址，时序图省略统一入口的转发。

### 第 0 步：接入注册——登记系统身份与回调地址
{: id="第-0-步接入注册先留下系统身份和电话号码"}

业务系统接入前，先在对应环境的 SSO 注册中心登记应用。

| 配置 | 谁保管 | 在流程中如何使用 |
|---|---|---|
| SSO App ID | SSO 和业务后端，可出现在浏览器 URL 中 | 登录、兑换、校验和退出时标识接入应用 |
| SSO App Key | SSO 和业务后端 | 后端兑换 Code 时从安全配置读取，用于验证应用身份 |
| Callback URL | SSO 注册中心、统一入口和业务后端 | SSO 按登记地址回跳，统一入口将请求交给后端 |
| Homepage URL | SSO 注册中心 | 缺少具体 Return URL 时的默认落点 |

**注册 Callback，就是告诉 SSO 登录成功后该让浏览器把 Code 送到哪里。** 例如，报表系统预先登记 `https://app.example.com/auth/callback`。浏览器携带 `code` 和 `return_to` 访问这个固定地址，报表后端的 Callback 处理器取出 Code，调用 SSO 的兑换接口。SSO 负责校验 Code 和应用身份，成功后向报表后端返回 Ticket 和用户标识。
{: id="sso-callback-purpose"}

**Callback 还负责送用户回到原页面。** 假设员工原本要看 42 号报表，`return_to` 解码后就是 `/workspace/report?id=42`。后端确认这个地址在允许的范围内，兑换成功并建立本地会话后，在同一个响应中通过 `Set-Cookie` 设置会话 Cookie，再用 `302 Location` 指向这张报表。若未提供 `return_to`，则按接入约定回到默认主页。

业务后端还需配置 **SSO Base URL**。测试、生产环境各用自己的一套 App ID、App Key、Callback 与接口地址。App Key 只保存在服务端，前端代码、浏览器 URL 和公开日志均不应包含它。本文协议要求注册固定的 Callback 路径，不预置查询参数。

### 第一组：没有 Ticket，从发起登录到回到原页面
{: id="sso-login"}

#### 第 1 步：访问受保护页面——后端先找本地 Ticket

浏览器请求报表。

```text
GET https://<public-entry>/workspace/report?id=42
```

统一入口将请求和 Cookie 转发给后端。后端从 Cookie 中取出随机 Session ID，查找服务端记录。

```text
Session ID → Ticket + Username + 本地用户信息
```

这次请求没有业务 Cookie，或会话里没有对应的 Ticket。后端进入第 2 步。直接访问受保护 API 时，后端也会先查这条记录。

#### 第 2 步：没有 Ticket，发起 SSO 登录
{: id="sso-step-2a"}

后端把 SSO 登录地址放入跳转响应。
{: id="第-3-步没有有效-ticket302-跳转到-sso-登录入口"}

```http
HTTP/1.1 302 Found
Location: https://<sso-host>/<login-endpoint>
  ?app_id=<SSO_APP_ID>
  &return_to=<encoded-original-url>
```

`app_id` 取自后端配置，`return_to` 取自本次请求的原页面地址，包含 `?id=42`。后端将整个原地址编码为一个查询参数。原地址若包含浏览器端的 `#fragment`，需由浏览器保留并编码传递，服务器收到的 HTTP 请求不含片段部分。浏览器随后按 `Location` 访问 SSO。

**还没登录 SSO。** 员工第一次打开报表，浏览器到达 SSO 时也没有有效的统一登录会话。SSO 展示企业登录页，员工提交凭据后，浏览器才收到回调地址。

```mermaid
sequenceDiagram
    actor B as 浏览器
    participant App as 报表后端
    participant SSO as 企业 SSO
    B->>App: 请求报表
    App-->>B: 302 到 SSO 登录入口
    B->>SSO: 发起登录，携带 app_id 和 return_to
    SSO-->>B: 显示企业登录页
    B->>SSO: 提交登录凭据
    SSO-->>B: 认证成功，302 到固定 Callback<br/>携带 code 和 return_to
```

**已经登录过其他系统。** 员工上午用这台电脑登录考勤系统时，已经在 SSO 输入过用户名和密码，浏览器也保存了 SSO 域名下的 Cookie。下午第一次打开报表，报表后端仍然找不到自己的 Ticket，于是把浏览器引到 SSO。浏览器这时才向 SSO 发送已有的 Cookie。只要对应的统一登录会话仍然有效，SSO 就认得这位员工，直接为报表系统签发一个新的 Code。

```mermaid
sequenceDiagram
    actor B as 浏览器
    participant App as 报表后端
    participant SSO as 企业 SSO
    B->>App: 请求报表
    App-->>B: 302 到 SSO 登录入口
    B->>SSO: 携带 app_id=report、return_to 和 SSO Cookie
    SSO-->>B: 复用统一登录态，302 到报表 Callback<br/>携带报表的新 Code 和原来的 return_to
```

**员工省掉的是再次填写用户名、密码并点击登录的操作。** 浏览器仍会自动把新 Code 送到报表的 Callback，报表后端仍要向 SSO 兑换自己的 Ticket，再为员工建立报表会话。从员工的角度看，点开报表就进去了。从报表后端的角度看，这位员工刚刚完成了在报表系统的第一次登录。

这两种情况都转到[第 3 步](#第-3-步sso-登录成功回到固定-callback)，由浏览器把 Code 送到同一个 Callback。

#### 第 3 步：SSO 登录成功——回到固定 Callback

SSO 验证用户凭据或复用已有 SSO Session 后，按 App ID 取出登记的 Callback，并返回跳转响应。
{: id="第-4-步sso-登录成功回到固定-callback"}

```http
HTTP/1.1 302 Found
Location: https://<public-entry>/auth/callback
  ?code=<ONE_TIME_CODE>
  &return_to=<encoded-original-url>
```

浏览器跟随 `Location` 访问报表系统的 `/auth/callback`。**从这里开始，后端用 `code` 发起第 4 步的 Ticket 兑换，并把 `return_to` 留作第 5 步的跳转目标。** 后端先校验目标的 Origin 和路径，确保只能跳回本系统认可的地址。也可以在服务端保存原地址，在跳转中携带随机状态 ID，回调时凭 ID 取回。

#### 第 4 步：Callback 收到 Code——后端兑换 Ticket

Callback 处理器从查询参数读取 Code，从本环境的安全配置读取 App ID 和 App Key，向 SSO 发起 HTTPS 请求。
{: id="第-5-步callback-收到-code后端兑换-ticket"}

```mermaid
sequenceDiagram
    actor B as 浏览器
    participant App as 报表后端
    participant SSO as 企业 SSO
    B->>App: GET /auth/callback<br/>携带 code 和 return_to
    App->>SSO: POST 兑换 Ticket<br/>携带 App ID、App Key 和 Code
    SSO-->>App: 返回 Ticket 和 Username
```

```text
POST https://<sso-host>/<code-exchange-endpoint>

app_id=<SSO_APP_ID>
app_key=<SSO_APP_KEY>
code=<ONE_TIME_CODE>
```

SSO 验证应用身份、Code 归属和有效状态。成功响应的 `data` 中包含 Ticket 和用户标识，下面只列出这两个字段。

```json
{
  "ticket": "<TICKET>",
  "username": "<USERNAME>"
}
```

**同一位员工可以复用同一次 SSO 登录，两个系统各自取得的 Code 和 Ticket 仍然不同。** 以上午打开考勤、下午打开报表为例，SSO 在两次跳转时分别签发一次性 Code，兑换时再按 App ID 签发各自的 Ticket。

| 员工打开的系统 | 浏览器带回的 Code（示意） | 该系统后端兑换并保存的 Ticket（示意） |
|---|---|---|
| 上午的考勤系统 | `C1`，签发给考勤 | `T1`，供考勤后端验票 |
| 下午的报表系统 | `C2`，签发给报表 | `T2`，供报表后端验票 |

如果报表后端提交考勤的 `C1`，SSO 会因 App ID 不匹配而拒绝兑换。Code 过期、已经用过或应用身份验证失败时，兑换同样失败，后端无法为这次回调建立已登录的 Session。

#### 第 5 步：保存 Ticket——建立业务系统自己的 Session

后端创建本地 Session，保存 Ticket 和 Username，然后在 Callback 响应中同时设置 Cookie 和跳转地址。
{: id="第-6-步保存-ticket建立业务系统自己的-session"}

```http
HTTP/1.1 302 Found
Location: https://<public-entry>/workspace/report?id=42
Set-Cookie: session=...; Path=/; HttpOnly; SameSite=Lax; Secure
```

浏览器保存 `Set-Cookie` 中的 Session ID，再按 `Location` 打开原报表。`HttpOnly` 限制页面脚本读取 Cookie，`Secure` 要求通过 HTTPS 发送。

如果省略了 Return URL，某些协议会传回 `index` 等默认标记。后端按约定将它映射到本系统的 Homepage URL。

#### 第 6 步：回到原页面——再次验证 Ticket

浏览器按 Callback 响应中的 `Location` 再次请求 `/workspace/report?id=42`，这次带上新的业务 Cookie。后端用它找到刚保存的 Ticket，向 SSO 校验成功，并确认员工有权查看 42 号报表后，返回 `200 OK` 和报表内容。至此，员工已经回到最初打开的页面。
{: id="第-7-步回到原页面再次验证-ticket"}

#### 登录流程总览：从打开报表到回到原页面
{: id="sso-login-summary"}

假设报表系统已在第 0 步登记。沿着图中的 `return_to` 看，员工最初打开的报表地址从登录请求一路传到 Callback，最终成为回跳目标。图中用 `R` 代表 `/workspace/report?id=42`，放入查询参数时会进行 URL 编码。窄屏可横向滑动查看整张图。

```mermaid
%%{init: {"sequence": {"useMaxWidth": false, "width": 110, "actorMargin": 32}}}%%
sequenceDiagram
    actor B as 浏览器
    participant App as 报表后端
    participant SSO as 企业 SSO

    B->>App: 第 1 步 · 访问报表<br/>GET R
    App->>App: 查业务会话，未找到 Ticket

    App-->>B: 第 2 步 · 302 到 SSO /login<br/>app_id=report，return_to=R
    B->>SSO: GET /login<br/>app_id=report，return_to=R<br/>如有 SSO Cookie，一并携带
    opt 没有有效的 SSO 会话
        SSO-->>B: 返回企业登录页
        B->>SSO: 提交企业登录凭据
    end

    SSO-->>B: 第 3 步 · 302 到固定 Callback<br/>/auth/callback<br/>code=C，return_to=R
    B->>App: GET /auth/callback<br/>code=C，return_to=R
    App->>App: 校验并保留回跳地址 R

    App->>SSO: 第 4 步 · 兑换 Code<br/>POST /api/code/exchange<br/>app_id=report，app_key，code=C
    SSO-->>App: 核销 C 并返回<br/>ticket=T、username=U

    App->>App: 第 5 步 · 建立业务会话 S<br/>保存 Ticket T 和用户 U
    App-->>B: 302 Location: R<br/>Set-Cookie: session=S

    B->>App: 第 6 步 · 再次 GET R<br/>Cookie: session=S
    App->>SSO: POST /api/ticket/validate<br/>app_id=report，ticket=T
    SSO-->>App: Ticket 有效
    App->>App: 检查用户 U 的报表权限
    App-->>B: 200 OK，返回 42 号报表
```

### 第二组：已有 Ticket，再次访问受保护页面
{: id="sso-ticket-access"}

员工刷新报表或请求下一页时，浏览器会带上已有的业务 Cookie。报表后端从会话中找到 Ticket，就可以直接向 SSO 校验。
{: id="sso-step-2b"}

校验请求带上这张 Ticket 和报表系统的 App ID。
{: id="第-2-步已有-ticket向-sso-校验是否仍然有效"}

```text
POST https://<sso-host>/<ticket-validation-endpoint>

app_id=<SSO_APP_ID>
ticket=<TICKET>
```

**Ticket 有效。** 刷新已打开的报表时，SSO 确认 Ticket 属于当前应用且仍然有效。后端检查本地权限，有权访问就返回报表，本次请求到这里结束。

```mermaid
sequenceDiagram
    actor B as 浏览器
    participant App as 报表后端
    participant SSO as 企业 SSO
    B->>App: 请求报表，携带业务 Cookie
    App->>SSO: POST 校验 Ticket，携带 App ID 和 Ticket
    SSO-->>App: Ticket 有效
    App->>App: 检查该用户的报表权限
    App-->>B: 有权访问，返回报表（200）
```

**Ticket 已失效。** 浏览器带来的业务 Cookie 仍能找到旧票，但 SSO 已将它判为无效。后端清除本地映射，回到[第一组的第 2 步](#sso-step-2a)重新发起登录。是否需要重新输入凭据，取决于此时的 SSO 会话。

```mermaid
sequenceDiagram
    actor B as 浏览器
    participant App as 报表后端
    participant SSO as 企业 SSO
    B->>App: 请求报表，携带业务 Cookie
    App->>SSO: POST 校验 Ticket，携带 App ID 和旧 Ticket
    SSO-->>App: Ticket 无效
    App->>App: 清除失效的本地映射
    App-->>B: 302 到 SSO 登录入口
```

### 第三组：退出登录时，哪些 Ticket 会被撤销？
{: id="sso-logout"}

沿用上面的例子，员工在同一台电脑上登录了考勤和报表，现在点击报表里的“退出”。**按本文的退出策略，SSO 只撤销这次报表登录的 `T2`，考勤已经拿到的 `T1` 仍然有效。**
{: id="第-7-步统一退出同时清除两层登录状态"}

浏览器先请求报表的 `/auth/logout`。报表后端删除本地 Session 及其中保存的 Ticket，再让浏览器访问 SSO 的退出入口。SSO 从自己的 Cookie 找到当前登录会话，从 `app_id=report` 知道员工退出了哪个应用，据此撤销 `T2`，并结束这个浏览器的统一登录会话。
{: id="第-8-步统一退出同时清除两层登录状态"}

```mermaid
sequenceDiagram
    actor B as 浏览器
    participant App as 报表后端
    participant SSO as 企业 SSO
    B->>App: GET /auth/logout，携带报表 Cookie
    App->>App: 删除本地会话和保存的 T2
    App-->>B: 302 到 SSO /logout，携带 app_id=report
    B->>SSO: GET /logout，携带 app_id=report 和 SSO Cookie
    SSO->>SSO: 撤销本次报表登录的 T2<br/>结束当前浏览器的 SSO 会话
    SSO-->>B: 302 回报表主页
```

报表后端发给浏览器的跳转响应如下。

```http
HTTP/1.1 302 Found
Location: https://<sso-host>/<logout-endpoint>?app_id=<SSO_APP_ID>
```

此时刷新考勤页面，考勤后端拿 `T1` 向 SSO 校验，仍然能通过。再打开报表，报表后端需要重新领票，而这个浏览器的 SSO 会话已经结束，员工要先在 SSO 重新认证。

#### 从一张票到一台设备，再到整个账号

假设员工的电脑和手机都登录了考勤和报表。SSO 签发每张 Ticket 时，会记录它属于哪个账号、哪个应用，以及源自哪次登录会话。设备管理也保存设备与登录会话的对应关系。这样，SSO 就能按不同的范围撤销 Ticket。

| 发生了什么 | SSO 撤销哪些 Ticket | 对员工的影响 |
|---|---|---|
| 在电脑的报表系统点击“退出” | 当前电脑会话下的报表 Ticket | 电脑上的考勤仍可使用自己的票，手机上的登录也保持有效。 |
| 电脑丢了，员工用手机在设备管理里把这台电脑踢下线 | 结束这位员工在丢失电脑上的登录会话，撤销这些会话签发的全部 Ticket，包括考勤和报表的票 | 电脑上的两个系统下次验票都会失败，也无法借原会话自动领新票。手机及其他设备上的登录照常使用。 |
| 安全部门要求该员工全端下线，或因离职、封禁而停用账号 | 结束该账号在所有设备上的 SSO 会话，撤销它在所有系统的 Ticket | 每台设备上的考勤、报表都会在下次验票时拒绝旧票。账号停用期间，SSO 也会拒绝新的登录。 |

**撤销后，旧 Ticket 永久失效。** 如果账号仍允许登录，员工要恢复访问，就要再走一遍[第一组的登录流程](#sso-step-2a)。SSO 确认身份后签发新的 Code，业务后端兑换新的 Ticket，再建立本地会话。如果账号已经停用，则要先恢复账号，才能重新领票。

## SSO 服务端接口详解
{: id="sso-api"}

本文的企业 SSO 协议提供五个接口。浏览器访问登录、退出两个地址，按响应中的 `Location` 跳转。报表后端通过 HTTPS 调用另外三个接口，提交 `application/x-www-form-urlencoded` 表单，读取 JSON 响应。下文沿用报表示例。报表系统的 App ID 是 `report`，本次登录的 Code 是 `C2`，兑换得到的 Ticket 是 `T2`。
{: id="站在-sso-服务端能力最终体现为哪些接口"}

| SSO 接口 | 谁来调用 | 成功时拿到什么 |
|---|---|---|
| [`GET /login`](#接口一统一登录) | 浏览器 | 指向报表 Callback 的跳转地址，附带一次性 Code |
| [`POST /api/code/exchange`](#接口二用-code-兑换-ticket) | 报表后端 | 本次报表登录的 Ticket 和员工账号 |
| [`POST /api/ticket/validate`](#接口三校验-ticket) | 报表后端 | 这张 Ticket 当前是否有效 |
| [`POST /api/ticket/user`](#接口四查询-ticket-对应的用户) | 报表后端 | 这张 Ticket 对应的用户资料 |
| [`GET /logout`](#接口五统一退出) | 浏览器 | 本次应用 Ticket 撤销、当前 SSO 会话结束后的回跳地址 |
{: id="接口全景两类前台跳转三类后台-api"}

`/auth/callback` 由报表后端提供。它接收第一个接口经浏览器送来的 Code，再调用第二个接口兑换 Ticket。各次跳转与后端请求的先后顺序见[登录流程总图](#sso-login-summary)。
{: id="先串起来接口参数不是凭空出现的"}

### 统一登录 · `GET /login`
{: id="接口一统一登录"}

浏览器按报表后端给出的地址访问 SSO。必填的 `app_id` 用来查找注册时登记的固定 Callback。可选的 `return_to` 记录登录后要打开的业务页面，作为一个完整的 URL 参数编码。若接入时约定了协议版本，后端也在登录地址中附上 `version`。

```http
GET /login?app_id=report&return_to=%2Fworkspace%2Freport%3Fid%3D42&version=1.0 HTTP/1.1
Host: sso.example.com
```

浏览器若带有有效的 SSO 会话 Cookie，SSO 可以直接签发 Code。缺少有效会话时，SSO 先展示登录页。身份确认后，SSO 为 `report` 签发 `C2`。响应的 `Location` 指向登记的 Callback，并带回原来的 `return_to`。

```http
HTTP/1.1 302 Found
Location: https://app.example.com/auth/callback?code=C2&return_to=%2Fworkspace%2Freport%3Fid%3D42
```

报表后端校验回跳地址后，才会在建立业务会话时使用它。这个例子会回到 `/workspace/report?id=42`。省略 `return_to` 时，按本文约定回到登记的主页。

### 兑换 Ticket · `POST /api/code/exchange`
{: id="接口二用-code-兑换-ticket"}

报表后端从 Callback 取得 `code`，从服务端配置读取 `app_id` 和 `app_key`。三个表单字段都必填，App Key 只在后端与 SSO 之间传递。

```http
POST /api/code/exchange HTTP/1.1
Host: sso.example.com
Content-Type: application/x-www-form-urlencoded

app_id=report&app_key=DEMO_APP_KEY&code=C2
```

SSO 验证应用身份，确认 `C2` 签发给 `report`、仍在有效期内且尚未使用。兑换成功时，SSO 核销 `C2` 并签发 `T2`。即使两个请求同时兑换同一个 Code，也至多有一个成功。

```json
{"success": true, "data": {"ticket": "T2", "username": "demo-user"}}
```

后端用 `data.ticket` 和 `data.username` 建立本地会话。SSO 保留 Ticket 与用户、App ID、来源 SSO 会话的关联，供后续验票、查询与撤销使用。
{: id="这些接口背后sso-必须维护四类状态"}

本例把 `T2` 当作[不透明票据](#ticket-contents-and-expiry)。兑换响应单独返回了用户名，未返回到期时间。后端拿 `T2` 调用下面的验票接口，可以得知此刻是否有效。

Code 过期或已使用时，失败响应示例为 `{"success":false,"error":"invalid_or_expired_code"}`，后端需要重新发起登录以取得新 Code。App Key 错误、Code 属于其他应用时，SSO 同样拒绝兑换。

### 校验 Ticket · `POST /api/ticket/validate`
{: id="接口三校验-ticket"}

报表后端处理受保护请求时，从本地 Session 取出 `T2`，连同自己的 `app_id` 一起提交。两个字段都必填。SSO 检查这张票是否存在、属于报表系统、尚未到期且未被撤销。

```http
POST /api/ticket/validate HTTP/1.1
Host: sso.example.com
Content-Type: application/x-www-form-urlencoded

app_id=report&ticket=T2
```

| 调用结果 | 报表后端如何处理 |
|---|---|
| `{"success":true,"valid":true}` | 从本地 Session 取出已确认的员工身份，再检查这位员工是否有权访问该报表。 |
| `{"success":true,"valid":false}` | SSO 已判定这张票无效。清理本地映射，重新发起登录。 |
| 超时或接口报错 | 本次未取得验票结论。本文按请求在线校验，后端须在验票成功后才能放行。 |

采用固定有效期时，验票成功不会延长票的寿命。若协议支持滑动续期，需要约定续期条件和最晚到期时间。示例中的 `valid` 只表示当前状态。若要[缓存验票结果](#ticket-revocation-window)，协议还应提供到期时间，或由 SSO 告知不超过票据剩余寿命的可缓存时长。

### 查询用户资料 · `POST /api/ticket/user`
{: id="接口四查询-ticket-对应的用户"}

首次关联本地账号或刷新员工资料时，报表后端向此接口提交同样两个必填字段 `app_id=report` 和 `ticket=T2`。SSO 校验票的归属和有效性后，从统一用户目录返回对应记录。旧票已被撤销或票属于其他应用时，查询失败。

```json
{
  "success": true,
  "data": {
    "subject": "employee-42",
    "username": "demo-user",
    "display_name": "示例员工",
    "email": "demo-user@example.com"
  }
}
```

本例用稳定标识 `subject` 关联本地员工记录，`display_name` 和 `email` 用于展示或联系。日常请求只需判断 Ticket 是否有效时，调用验票接口即可。

### 统一退出 · `GET /logout`
{: id="接口五统一退出"}

浏览器从报表系统跳到 SSO 的退出地址时，会带上 SSO 域名下的 Cookie。必填的 `app_id` 指明退出哪个应用，Cookie 定位当前 SSO 会话。可选的 `return_to` 指定退出后的落点，省略时使用登记的主页。

```http
GET /logout?app_id=report HTTP/1.1
Host: sso.example.com
Cookie: sso_session=DEMO_SESSION
```

按本文约定，SSO 撤销该会话下的报表 Ticket `T2`，结束当前 SSO 会话，再以 `302 Location` 跳回允许的地址。考勤已取得的 `T1` 仍可独立验票。远程踢掉丢失的设备、停用整个账号各有不同的撤销范围，见[退出场景对照表](#从一张票到一台设备再到整个账号)。

如果员工随后又退出考勤，原来的 SSO 会话已经结束，SSO 单凭考勤的 App ID 无法定位 `T1`。若协议支持后台逐票撤销，考勤后端可以在清理本地记录前，以自己的应用身份请求 SSO 撤销 `T1`。

## 前后端分离时，Callback URL 应该填哪个地址？
{: id="前后端分离时callback-应该填在哪里"}

员工打开 42 号报表时，浏览器先加载前端页面 `/workspace/report?id=42`，再由页面请求 `/api/reports/42` 取得报表数据。下面用三种 HTTPS 部署来访问同一张报表，后端都在 Callback 中用 Code 换 Ticket，建立本地 Session，并设置 `SameSite=Lax` 的会话 Cookie。

### 跨站取数时，为什么登录成功了还是看不到报表？

假设前端在 `domain1.com`，后端在 `domain2.com`。**Callback URL 填 `https://domain2.com/auth/callback`**，因为接收 Code、兑换 Ticket 的接口部署在后端。接下来看浏览器发出的三次请求。

1. **去后端办登录。** SSO 让浏览器带着 Code 访问 `domain2.com/auth/callback`。后端兑换 Ticket，把它保存在编号为 `S42` 的 Session 里，然后让浏览器保存会话 Cookie，跳回原来的报表页面。

    ```http
    HTTP/1.1 302 Found
    Set-Cookie: session=S42; Path=/; HttpOnly; Secure; SameSite=Lax
    Location: https://domain1.com/workspace/report?id=42
    ```

2. **回前端打开页面。** 浏览器按 `Location` 打开 `https://domain1.com/workspace/report?id=42`。地址栏现在显示 `domain1.com`。前端可以正常返回页面，员工也能看到报表的页面框架。
3. **页面向后端取数据。** 页面里的 JavaScript 在后台请求 `https://domain2.com/api/reports/42`。此时员工仍在看 `domain1.com`，发给另一个站点 `domain2.com` 的这次 `fetch` 就是**跨站请求**。浏览器发出了请求，却按 `SameSite=Lax` 规则留下了那枚 Cookie。

**Callback 已经成功，Ticket 和 Session 都还有效。** 但第 3 步到达后端的请求缺了 `Cookie: session=S42`。后端知道有人想看 42 号报表，却无法判断这次请求属于哪个已登录的员工，于是返回 `401 Unauthorized`。

浏览器为什么区别对待这两种访问？如果员工在地址栏直接打开同一个 API 地址，浏览器会在这次顶层 GET 导航中带上 Cookie。而当员工正在浏览另一个站点时，`Lax` 限制那个站点的页面在后台借用员工的登录身份。即使前端设置了 `credentials: "include"`，这条限制依然生效。要让 Cookie 用于跨站取数，需要 `SameSite=None; Secure`，还取决于浏览器是否允许第三方 Cookie。[MDN 对跨站 Cookie 的说明](https://developer.mozilla.org/en-US/docs/Web/Privacy/Guides/Third-party_cookies#limiting_third-party_cookies_with_samesite)

### 同站不同子域时，页面怎样带上 API 的 Cookie？

现在把前端放在 `app.domain1.com`，后端放在 `api.domain1.com`。**Callback URL 填 `https://api.domain1.com/auth/callback`**。后端兑换 Ticket 后，Cookie 仍只属于设置它的主机 `api.domain1.com`，浏览器随后跳回 `app.domain1.com` 显示报表页面。

这次页面在后台请求 `https://api.domain1.com/api/reports/42` 时，前端和 API 都使用 HTTPS，且属于同一个可注册域名 `domain1.com`，所以这次取数是**同站**的，`SameSite=Lax` 允许发送 Cookie。页面本身无需拿到这枚 Cookie，浏览器在请求 API 时会把它交回设置它的后端。

两个子域的主机名不同，所以取数请求仍然**跨源**。前端用 `fetch(url, { credentials: "include" })` 要求浏览器携带凭据，后端用以下 CORS 响应头允许这个前端读取响应。两边配合，后端就能从 Cookie 找到 `S42`，在验票和权限检查通过后返回报表数据。[MDN 对跨源请求携带凭据的说明](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#including_credentials)

```http
Access-Control-Allow-Origin: https://app.domain1.com
Access-Control-Allow-Credentials: true
```

### 同一域名做反向代理时，页面、回调和 API 共用入口

前端和后端还可以部署在不同的内网 IP，由一个反向代理对外提供 `app.domain1.com`。**Callback URL 填 `https://app.domain1.com/auth/callback`**。浏览器访问这个公开地址时，代理会把请求转给真正处理 Code 的后端。

```mermaid
flowchart LR
    Browser["浏览器"] --> Gateway["反向代理<br/>app.domain1.com"]
    Gateway -->|"/workspace/*"| Frontend["前端服务"]
    Gateway -->|"/auth/callback、/api/*"| Backend["报表后端"]
```

代理把 Callback 响应里的 `Set-Cookie` 传回浏览器，因此浏览器把 `session=S42` 保存在 `app.domain1.com` 下。跳回报表页面后，前端直接用相对地址 `fetch("/api/reports/42")` 取数。**从浏览器看，页面和 API 完全同源**，请求默认会带上这枚 Cookie。代理再把请求连同 Cookie 转给后端，后端就能找到刚才建立的 Session。
