---
title: "Memos 如何通过 S3 接口读写 Cloudflare R2 上的照片"
date: 2026-11-30 02:27:59 +0800
categories: [tech]
tags: [s3, cloudflare, r2, memos, sqlite, http]
description: "跟踪 Memos 26.11.2 读写 Cloudflare R2 的 S3 请求，再以 46 个历史附件的迁移为例，看 SQLite 怎样记录对象位置、保留原链接，以及如何验证文件完整性。"
---

1. Table of Contents, ordered
{:toc}

我在自托管笔记应用 Memos 里上传了三张 HEIC 照片。Cloudflare R2 的 `memos` 桶里多了三个对象，再次打开笔记时，浏览器请求的图片地址却仍然属于 Memos。以第一张照片为例，下文把它的附件编号（UID）简写为 `photo75`。

**上传时**，Memos 先把文件写入 R2，再把存储位置记入 SQLite。**打开时**，浏览器向 Memos 请求 `photo75`，Memos 查到位置、检查读者权限，再从 R2 取回原图。

```mermaid
---
config:
  sequence:
    useMaxWidth: false
    width: 90
    actorMargin: 24
    mirrorActors: false
    diagramMarginX: 8
---
sequenceDiagram
    participant B as 浏览器
    participant M as Memos
    participant D as SQLite
    participant R as Cloudflare R2
    Note over B,R: 写入 · 上传照片
    B->>M: 上传 HEIC 文件
    M->>D: 查默认存储与模板
    M->>M: 生成对象键
    M->>R: PutObject 写入文件
    R-->>M: 写入成功
    M->>D: 记录 UID 与存储位置
    M-->>B: 返回附件信息
    Note over B,R: 读取 · 打开照片
    B->>M: GET 附件 photo75
    M->>D: 查附件与所属笔记
    M->>M: 鉴权并选取配置
    M->>R: GetObject 取原图
    R-->>M: 照片字节流
    M-->>B: 200 OK，image/heic
```

这些记录取自 Memos **26.11.2**。照片的文件名、字节数和数据库行号保留实测值，存储配置 ID 简写为 `s3-main`。HTTP 示例依据实例配置和这个版本的 SDK 还原，域名和账号以占位符表示。

## 上传照片，先写 R2，再记附件

浏览器把文件名 `1795973480352.heic` 和照片内容交给 Memos。服务端要决定文件写进哪个桶、在桶里叫什么，以及写完后笔记怎样引用它。

### 选择默认存储

Memos 在 SQLite 的 `system_setting` 表里保存了名为 `STORAGE` 的配置。它的 `value` 是一段 JSON，其中的 `defaultStorageId` 决定新上传的文件交给哪个后端。本例的值是 `s3-main`，在同一份配置的 `storages` 数组里找到这个 ID，就拿到了 R2 的 endpoint、桶名和签名用的凭据。[存储配置查找实现](https://github.com/usememos/memos/blob/26.11.2/store/storage.go#L329-L347)

这行配置同时列出了 S3 和 Database 两种后端。下面摘录上传需要的字段，访问密钥以占位符表示。

```json
{
  "defaultStorageId": "s3-main",
  "filepathTemplate": "assets/{timestamp}_{filename}",
  "storages": [
    {
      "id": "s3-main",
      "type": "STORAGE_TYPE_S3",
      "s3Config": {
        "endpoint": "https://<account-id>.r2.cloudflarestorage.com",
        "region": "auto",
        "bucket": "memos",
        "accessKeyId": "<access-key-id>",
        "accessKeySecret": "<secret-access-key>"
      }
    },
    { "id": "database", "type": "STORAGE_TYPE_DATABASE" }
  ]
}
```

实际接入 R2 时，可以在控制台为 `memos` 桶创建一组具有 **Object Read & Write** 权限的 S3 凭据。把这对密钥和账号的 S3 API endpoint 填入 Memos，将区域设为 `auto`，再把这项存储设为默认，新附件就会用到它。[Cloudflare R2 凭据说明](https://developers.cloudflare.com/r2/api/tokens/)

### 用路径模板按年月整理照片

选中桶以后，Memos 用路径模板生成**对象键（key）**，也就是文件在桶内的完整名字。第 75 号照片上传时的模板是 `assets/{timestamp}_{filename}`，其中 `1795973498` 是写入时的 Unix 秒数，`1795973480352.heic` 是原文件名。由于模板里没有 `{uuid}`，Memos 在扩展名前追加附件 UID，避免同一秒上传的同名文件互相覆盖。[对象键生成逻辑](https://github.com/usememos/memos/blob/26.11.2/server/api/attachment_service_storage.go#L142-L169)

在 R2 控制台里找某个月上传的照片时，`assets/1795973498_1795973480352_photo75.heic` 这样的名字需要人先辨认时间戳。如果平时会按月盘点或下载照片，可以把 Memos 的路径模板设为 `assets/{year}/{month}/{filename}`。假设第 75 号附件当时就用了这个模板，它的对象键会是 `assets/2026/11/1795973480352_photo75.heic`。年月取服务端的上传时间，月份补足两位，所以补传的旧照片也归入上传当月。若要按天取一批文件，可在月份后加一层 `{day}/`。只在 Memos 正文里看图时，沿用原模板就够了。[Memos 模板展开实现](https://github.com/usememos/memos/blob/26.11.2/server/api/attachment_service_storage.go#L310-L338)

**斜杠是对象键的一部分，共同前缀可以直接用于查询。** 假设桶里有 `assets/2026/10/a.heic` 和 `assets/2026/11/b.heic` 两张照片，浏览月份、列出文件和下载原图分别对应下面的请求。

| 想做的事 | 对 `memos` 桶发起的操作 | 会得到什么 |
| --- | --- | --- |
| 看 2026 年哪些月份有照片 | `ListObjectsV2(Prefix="assets/2026/", Delimiter="/")` | 在 `CommonPrefixes` 里看到 `assets/2026/10/` 和 `assets/2026/11/` |
| 找出 11 月上传的全部照片 | `ListObjectsV2(Prefix="assets/2026/11/")` | 分页列出此前缀下的对象键、大小等元数据 |
| 下载其中一张 | `GetObject(Key="assets/2026/11/b.heic")` | 这一张照片的文件字节 |

按年、月逐层展开的效果来自列表接口按分隔符归组。R2 对外提供扁平的对象键空间，单凭这种浏览方式无法判断底层索引是否采用前缀树。改模板只影响此后写入的对象。下面这次实际上传仍使用原模板生成的时间戳键。[R2 的对象与前缀](https://developers.cloudflare.com/r2/objects/#prefixes-and-folders) · [S3 ListObjectsV2 示例](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectsV2.html#API_ListObjectsV2_Examples)

### 用 PutObject 写入 R2

桶名和对象键齐备，Memos 就可以通过 R2 的 S3 兼容接口写入文件。Memos 把桶名、对象键、内容类型和文件字节传给 AWS SDK 的 `PutObject` 方法。SDK 将它们组成一条 HTTPS 请求，主要部分如下。[Memos 的 S3 驱动](https://github.com/usememos/memos/blob/26.11.2/provider/storage/s3/s3.go#L142-L155) · [R2 的 S3 兼容接口](https://developers.cloudflare.com/r2/api/s3/api/)

```http
PUT /assets/1795973498_1795973480352_photo75.heic?x-id=PutObject HTTP/1.1
Host: memos.<account-id>.r2.cloudflarestorage.com
Content-Type: image/heic
Authorization: AWS4-HMAC-SHA256 …

<645388 字节的 HEIC 文件内容>
```

这里能看出 **Use Path Style** 开关的作用。这个实例关闭了它，桶名 `memos` 出现在主机名的最前面。打开它，桶名就移到路径的第一段。两种写法都能表达同一个对象，表中以 `<key>` 代表上面完整的对象键。[Amazon S3 的桶寻址方式](https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html) · [Cloudflare R2 的两种 URL 示例](https://developers.cloudflare.com/r2/api/s3/presigned-urls/#sdk-examples)

| 寻址方式 | R2 请求 URL 的结构 |
| --- | --- |
| Virtual-hosted-style（本例） | `https://memos.<account-id>.r2.cloudflarestorage.com/<key>` |
| Path-style | `https://<account-id>.r2.cloudflarestorage.com/memos/<key>` |

R2 还需要确认发起请求的账号有权写这个桶。SDK 取配置中的凭据和区域值 `auto`，按 AWS Signature Version 4 为这次请求计算签名，把结果放进 `Authorization` 头。Secret Access Key 留在服务端。URL 末尾的 `x-id=PutObject` 只是这个版本的 SDK 添加的操作名。[客户端配置](https://github.com/usememos/memos/blob/26.11.2/provider/storage/s3/s3.go#L58-L88) · [SDK 的 PUT 请求格式](https://github.com/aws/aws-sdk-go-v2/blob/service/s3/v1.107.2/service/s3/serializers.go#L8446)

### 把存储位置记入附件表

R2 确认写入成功后，Memos 才向 SQLite 的 `attachment` 表插入记录，并向浏览器返回附件信息。下表是第 75 号 HEIC 上传后的快照。第 74 行对应更早上传的 PNG，当时文件还在 SQLite 里，文末的迁移会再次用到它。[附件入库顺序](https://github.com/usememos/memos/blob/26.11.2/server/api/attachment_service.go#L249-L270) · [Memos 自托管与 SQLite 部署记录](/life/2026/09/01/memos-docker-upgrade-api-mcp/)

| 实际字段 | 第 74 行 · 切换前的 PNG | 第 75 行 · 切换后的 HEIC |
| --- | --- | --- |
| `memo_id`（所属笔记的内部编号） | `506` | `1295` |
| `type` / `size` | `image/png` / 2,568,728 字节 | `image/heic` / 645,388 字节 |
| `storage_type` | 空字符串 | `S3` |
| `blob`（二进制内容） | 长度为 2,568,728 字节 | `NULL` |
| `reference` | 空字符串 | 空字符串 |
| `payload` | `{}` | 包含 `s3Object.storageId` 和 `s3Object.key` |

取旧 PNG 时，查到附件行就已经拿到了图片字节。首次盘点时，实例中原有的 70 条附件都是这种 **Database** 存储。Memos 另有一种叫 **Local** 的文件系统存储，会把文件写到磁盘，在 `reference` 中记路径。这个实例里没有用这种方式保存的附件。[三种后端的写入代码](https://github.com/usememos/memos/blob/26.11.2/server/api/attachment_service_storage.go#L129-L176)

第 75 行的 `payload` 里是取回原件所需的两个值。

```json
{
  "s3Object": {
    "storageId": "s3-main",
    "key": "assets/1795973498_1795973480352_photo75.heic"
  }
}
```

`storageId` 把附件与 `STORAGE` 配置里的 `s3-main` 条目关联起来，起着应用层外键的作用。SQLite 没有为这个 JSON 字段声明外键约束。`key` 则保存了上传时生成的完整对象键。笔记正文只需要引用 Memos 分配给附件的 UID。

## 打开笔记，一张照片经过两次 GET

第 1295 号笔记的正文用 `/file/attachments/photo75` 引用这张照片。浏览器请求这个地址时只知道附件 UID，接下来的查表和 S3 读取都由 Memos 完成。

### 按附件 UID 查记录并鉴权

第一个 GET 的目标是 Memos 的附件地址。

```http
GET /file/attachments/photo75 HTTP/1.1
Host: memos.example.net
```

Memos 按 UID 找到第 75 行，从 `memo_id = 1295` 得知照片属于哪条笔记，并检查当前读者是否有权访问。鉴权通过后，服务端用附件自己的 `storageId` 找回 R2 配置。即使管理员后来更换了默认存储，这次读取依然会选中上传时的后端。[文件路由与权限检查](https://github.com/usememos/memos/blob/26.11.2/server/fileserver/fileserver.go#L153-L204)

### 用 GetObject 取回文件

第二个请求由 Memos 使用 R2 凭据签名。它从第 75 行的 `payload` 取出完整对象键，直接调用 `GetObject`，省去了按前缀列举文件的步骤。[SDK 的 GET 请求格式](https://github.com/aws/aws-sdk-go-v2/blob/service/s3/v1.107.2/service/s3/serializers.go#L4297)

```http
GET /assets/1795973498_1795973480352_photo75.heic?x-id=GetObject HTTP/1.1
Host: memos.<account-id>.r2.cloudflarestorage.com
Authorization: AWS4-HMAC-SHA256 …
```

Memos 把 R2 返回的数据流转发给浏览器。这种访问方式允许桶保持私有，附件 API 的 `externalLink` 可以为空。如果采用预签名 URL，签名参数会进入 URL，持有者可在有效期内直接找 R2 取文件。这个版本的 Memos 让浏览器每次从自己的文件路由取图，方便在笔记可见性变化后按新的权限处理请求。[Memos 的 S3 流式读取](https://github.com/usememos/memos/blob/26.11.2/server/fileserver/fileserver.go#L405-L447) · [托管附件的链接策略](https://github.com/usememos/memos/blob/26.11.2/server/api/attachment_service_storage.go#L39-L48)

这个例子里，浏览器实际收到 `200 OK`、`image/heic` 和完整的 645,388 字节。即使照片在某个浏览器里显示成破图，也可以把排查范围缩到图片解码和预览。**对象成功取回**和**浏览器成功显示**，在这条链上是两个可以分别验证的结果。

以后若把默认存储切回 Database，新上传的文件会进入 SQLite，第 75 行仍然指向原来的 R2 配置。备份这条笔记也需要保全两端。SQLite 保存正文、附件关系和存储配置，R2 保存对象键所指的原文件。[Memos 存储与备份说明](https://usememos.com/docs/configuration/storage#named-storage-configurations)

## 从一次历史附件迁移看 Memos 的存储设计

清理旧附件后，实例里还有 60 个附件，全部关联到现存笔记。56 个文件存在 SQLite 的 `attachment.blob` 里，另外 4 个已经在 R2。我想把最小的 10 个留在 SQLite，让旧笔记里的图片继续从原地址打开。按 `size` 从小到大排序，同大小按 `id` 排序，最小的 10 个恰好都在 SQLite，因此实际要搬的是 **46 个文件，共 113,203,746 字节**。

### 从第 74 行算出历史对象键

第 74 行就是前面那张 2,568,728 字节的 PNG。它属于第 506 号笔记，`attachment.created_ts` 记录的上传时间是北京时间 **2026 年 5 月 25 日 17:17:34**。迁移时，实例已经把路径模板调成了 `assets/{year}/{month}/{filename}`。直接走普通上传，Memos 会按服务器当前时间展开模板，旧图就会被归入迁移当月。

迁移工具因此取**每个附件自己的 `created_ts`** 展开年月，用原文件名和原 UID 生成对象键。第 74 行得到 `assets/2026/05/ig_038b…d734_photo74.png`（长文件名在文中省略中段，UID 简写为 `photo74`）。目标桶和配置 ID 从 `system_setting` 表已有的 `STORAGE` 配置读取。原先就在 R2 的 4 个附件继续使用各自记录里的键，包括第 75 行的时间戳键。

### 先写入 R2，让旧链接在复制期间继续可读

一次 SQLite 事务只能原子地修改数据库，无法一并提交 R2 的上传。整个迁移因此有一个刻意保留的中间状态：**R2 已有完整副本，Memos 仍从 SQLite 读取**。

```mermaid
stateDiagram-v2
    state "Memos 读 SQLite 中的 blob" as DB
    state "R2 副本已校验，Memos 仍读 blob" as Both
    state "Memos 按对象键读 R2" as R2
    [*] --> DB
    DB --> Both : 上传原件并读回校验
    Both --> R2 : 提交附件表事务
```

1. **备份并列清单。** 用 SQLite 在线备份接口取得一致性快照，执行 `PRAGMA integrity_check`，再从快照读取附件。清单记下每个文件的 ID、UID、笔记编号、原大小和目标键，供切换时核对。[SQLite 在线备份机制](https://www.sqlite.org/backup.html)
2. **上传并读回原件。** 把 `blob` 的原始字节作为 `PutObject` 的请求体，把附件的 `type` 作为 `Content-Type`。请求带上 `If-None-Match: *`，避免覆盖已有同名对象。无论新写入还是遇到已有对象，都用 `GetObject` 完整读回，核对内容类型、字节数和 SHA-256。写入或校验失败时，原附件行仍能提供文件，重试也能核对上次留下的副本。[R2 对条件写入的支持](https://developers.cloudflare.com/r2/api/s3/conditional-operations/)
3. **切换读取位置。** 46 个对象全部通过校验后，先在数据库副本上演练，再对线上 SQLite 执行 `BEGIN IMMEDIATE`。在同一个写事务中重新核对候选行、文件摘要和存储配置，然后逐行更新并一次提交。若复制期间有人替换了图片或改了关联，核对失败就回滚，避免让旧副本覆盖新记录。

### 同一条附件记录，哪些字段决定从哪里读

这次迁移在业务表里只更新了 **`attachment` 的 46 条已有记录**。以第 74 行为例，写事务涉及下面四个字段。表中沿用简写的 UID 和存储配置 ID。[Memos 26.11.2 的附件表定义](https://github.com/usememos/memos/blob/26.11.2/store/migration/sqlite/LATEST.sql#L84-L98)

| `attachment` 字段 | 切换前 | 切换后 |
| --- | --- | --- |
| `storage_type` | 空字符串（这批旧行的 Database 存储） | `S3` |
| `payload` | `{}` | `{"s3Object":{"storageId":"s3-main","key":"assets/2026/05/ig_038b…d734_photo74.png"}}` |
| `blob` | 2,568,728 字节的 PNG | `NULL` |
| `reference` | 空字符串 | 空字符串。R2 对象键存放在 `payload` 中 |

工具先读出原有 `payload`，填入 `s3Object`，把整段 JSON 作为参数传回。事务里对每个候选附件执行同一条参数化更新，要求恰好命中一行。下面用命名参数表示绑定值。

```sql
UPDATE attachment
SET storage_type = 'S3', reference = '', payload = :payload, blob = NULL
WHERE id = :id AND uid = :uid
  AND storage_type = '' AND blob IS NOT NULL;
```

第 506 号笔记仍关联第 74 行，浏览器仍请求 `/file/attachments/photo74`。这两个关系分别靠 `attachment.memo_id` 和 `attachment.uid` 维持。迁移沿用原行的 `id`、`uid`、`memo_id`、`creator_id`、文件名、类型、大小和两个时间戳，所以无需重写 `memo` 表里的正文，也无需修改 `system_setting` 里的桶配置。现在 Memos 查到同一个 UID，会从 `payload.s3Object` 取出配置 ID 和键，去 R2 读取这张 PNG。

| 文件内容的位置 | 迁移前 | 迁移后 |
| --- | ---: | ---: |
| SQLite 的 `blob` | 56 个，109.92 MiB | 10 个，1.96 MiB |
| R2 的 `memos` 桶 | 4 个，4.97 MiB | 50 个，112.92 MiB |

提交后再通过 **Memos 原来的附件地址**完整下载全部 60 个文件，逐一核对字节数和 SHA-256。上传后的第一次校验证明 R2 收到了完整原件。这次校验还经过了 Memos 的鉴权、附件查表和后端选择，能发现对象上传正确、数据库却指错键的问题。表中统计的是附件内容大小，清空 `blob` 释放的 SQLite 页可以被后续写入复用，数据库文件在磁盘上的大小可能暂时不变。[SQLite 的空闲页与 VACUUM](https://www.sqlite.org/lang_vacuum.html)
