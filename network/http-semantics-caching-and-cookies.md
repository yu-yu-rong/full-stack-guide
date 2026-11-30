# HTTP 语义、缓存与 Cookie：报文、方法、状态码与浏览器缓存

> 一句话概括：HTTP 的“语义”本质上是一组契约——方法承诺副作用与可重试性，状态码承诺结果与下一步动作，缓存头承诺响应可以被谁复用多久，Cookie 承诺状态属于哪个站点；把这四份契约读对，才能在浏览器、CDN 与源站之间解释“为什么改了没生效”“为什么登录态丢了”“为什么用户看到的是别人的页面”。

预计阅读时间：大约 85 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

本文基线：HTTP 语义以 RFC 9110 为准，缓存以 RFC 9111（并参考 RFC 5861、RFC 8246、RFC 9211）为准，Cookie 以 RFC 6265 与 draft-ietf-httpbis-rfc6265bis-22（2025-12-01，截至 2026 年 11 月仍停留在 RFC Editor 队列、未分配 RFC 号）为准；浏览器行为以 2026 年 11 月 Chrome、Safari、Firefox 稳定版为基线。涉及第三方 Cookie 政策的段落会标注具体时间点，因为这块在 2024～2025 年出现过反复。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 2、3、5.1～5.4、6.1～6.3 | 方法与状态码别用错，知道强缓存和协商缓存是什么 |
| 中级（1～3 年） | 1、4、5 全部、6 全部 | 报文定界、Vary、新鲜度计算、Cookie 属性组合 |
| 高级（3 年+） | 5.6～5.9、8、9 | 缓存故障定位、CDN 与源站头部博弈、Cookie 政策与安全边界 |
| 选型/架构 | 3.5、5.10、6.8、7、9 | 状态码约定、缓存分层策略、Session 与 Token 取舍 |

目录：

1. 报文结构：一行一帧之间的语义
2. 方法与语义：安全、幂等与条件请求
3. 状态码：三组最易混的辨析
4. 内容协商与表示：Vary、压缩与 Range
5. 缓存机制：从缓存键到 CDN 失效
6. Cookie：作用域、属性与第三方现状
7. 认证与状态：无状态协议上的会话
8. 边界与故障：缓存污染、431 与 BREACH
9. 工程实践：一套可复用的头部模板
10. 高频追问集
11. 参考资料
12. 附：一页速记

---

## 1. 报文结构：一行一帧之间的语义

**结论**：HTTP/1.1 报文只有四段——起始行、头部字段、空行、消息体。真正定义“消息到哪里结束”的不是空行，而是 `Content-Length` 与 `Transfer-Encoding` 两套互斥的定界规则；所有请求走私（request smuggling）漏洞，都源于这两套规则在不同设备上被解释成了不同的边界。

### 1.1 起始行、字段与空行

一个最小的请求长这样：

```http
POST /api/orders HTTP/1.1
Host: api.example.com
Content-Type: application/json
Content-Length: 27
Authorization: Bearer eyJhbGciOi...

{"sku":"A-1","count":1}
```

- **请求行**：`method SP request-target SP HTTP-version`。`request-target` 有四种形态：直接访问用 origin-form（`/api/orders?x=1`），走代理用 absolute-form（`http://host/path`），`CONNECT` 用 authority-form（`host:port`），`OPTIONS *` 用 asterisk-form。
- **状态行**：`HTTP-version SP status-code SP reason-phrase`。`reason-phrase` 从 RFC 7230 起就明确“客户端应当忽略”，HTTP/2 起干脆取消，只剩 `:status` 伪头。
- **字段**：`field-name ":" OWS field-value`。字段名大小写不敏感；同名普通字段可用逗号合并，但 `Set-Cookie` 是例外，只能一条一个头；跨行折行（obs-fold）已被废弃，收到应拒绝或替换为空格。
- **空行**：标志头部结束。空行之后是否还有字节，由 1.2 的定界规则决定。

工程上还要记住一条：**头部有大小上限**。Nginx 默认 `large_client_header_buffers 4 8k`，Apache 请求行上限 8190 字节，Go `net/http` 默认 `MaxHeaderBytes` 1 MB，Node 默认 16 KB。超过上限时，Nginx 往往返回 `400 Request Header Or Cookie Too Large`，部分网关与 CDN 返回 `431`，URI 单独超限则是 `414`。这就是“Cookie 塞太多会 431/400”的根源。

### 1.2 消息定界：Content-Length 与 Transfer-Encoding

RFC 9112 §6 的规则可以压缩成一张判定表：

| 情形 | 定界方式 | 备注 |
| --- | --- | --- |
| 1xx、204、304 响应 | 无消息体 | 即使带了 `Content-Length` 也不能读体 |
| 对 `HEAD` 的响应 | 无消息体 | 可以带 `Content-Length`，表示对应 GET 的大小 |
| 有 `Transfer-Encoding: chunked` | chunked 分块 | 必须忽略 `Content-Length`；chunked 必须是最后一个编码 |
| 只有 `Content-Length` | 按字节数读 | 长度非法（负数、非数字、多值不一致）应拒绝 |
| 请求既无 TE 也无 CL | 长度为 0 | 请求不能靠关闭连接定界 |
| 响应既无 TE 也无 CL | 读到连接关闭 | 连接不可复用，HTTP/1.0 风格 |
| 同时有 TE 与 CL | 应视为错误（SHOULD） | 拒绝或忽略 CL，并关闭连接 |

看起来很清楚，但现实里前后端经常不按同一张表执行：

- **CL.CL**：前端取第一个 `Content-Length`，后端取最后一个，或者相反。攻击者构造两个不同的值，让前半段被前端当成一个请求、后端当成另一个请求的开头。
- **TE.CL**：前端认 `Transfer-Encoding`，后端只认 `Content-Length`（或反之），于是一段 body 在后端眼里成了下一个请求的起始行。
- **TE.TE**：用 `Transfer-Encoding: chunked`、`Transfer-Encoding: xchunked`、大小写与空白变形，让一端认为“有 chunked”、另一端认为“不认识而忽略”。

危害不是“请求失败”，而是**请求边界错位**：攻击者的后半段会被拼到下一个真实用户的请求前面，从而绕过前端鉴权、命中后端管理接口，或者把响应投毒给下一个用户。HTTP/2 到 HTTP/1.1 的降级（H2.CL、H2.TE）也会重新引入这类问题。防御没有银弹，只有几条硬约束：

1. 前后端使用同一套解析实现或同一版本，避免“前端 Nginx、后端 Tomcat”各解释一套；
2. 对同时出现 TE 与 CL 的请求优先拒绝，对 `Transfer-Encoding` 只接受 `chunked`；
3. 拒绝字段名中含空白、含非法字符的请求；
4. 能不降级就不降级，HTTP/2 用 `END_STREAM` 定界，天然没有 chunked 歧义。

IETF HTTP WG 在 2025 年 11 月的 IETF 124 上仍在讨论 HTTP/1.1 请求走私的系统性防御，说明这不是历史问题，而是长期存在的协议债。

### 1.3 chunked 与 Trailer

chunked 的格式是“长度（十六进制）CRLF 数据 CRLF”，以长度 0 的 chunk 结束，之后可以跟 trailer 字段：

```http
HTTP/1.1 200 OK
Content-Type: text/plain
Transfer-Encoding: chunked
Trailer: Digest

1a
This is a 26-byte chunk!!!
0
Digest: sha-256=:...
```

Trailer 的设计初衷是“生成 body 之前还不知道的元数据”，典型用例是内容摘要（RFC 9530 的 `Digest`）、`Server-Timing`、gRPC 的 `grpc-status`。但它有三个现实约束：

- 必须先用 `Trailer` 头声明，客户端要发 `TE: trailers` 表示愿意接收；
- 很多代理、CDN、WAF 会直接丢弃 trailer，或者不会把它们合并进最终头部；
- 浏览器 `fetch` 基本不向 JS 暴露 trailer，前端拿不到。

所以 trailer 更适合服务间通信（gRPC 就是重度用户），不适合作为 Web API 的通用返回通道。

### 1.4 HTTP/2 之后：这些概念去哪了

| HTTP/1.1 概念 | HTTP/2 中的映射 |
| --- | --- |
| 请求行 | `HEADERS` 帧里的 `:method`、`:scheme`、`:authority`、`:path` 伪头 |
| 状态行 | `HEADERS` 帧里的 `:status`，没有 reason phrase |
| 头部字段 | `HEADERS` + `CONTINUATION` 帧，HPACK 压缩，字段名必须小写 |
| 消息体 | 一个或多个 `DATA` 帧，`END_STREAM` 标志结束 |
| `Transfer-Encoding: chunked` | 不存在；帧自带长度。RFC 9113 规定 `TE` 只允许值 `trailers` |
| `Content-Length` | 仍可出现，作为元数据与一致性校验；与实际 DATA 字节数不符属于协议错误 |
| `Connection`、`Keep-Alive`、`Upgrade` | 禁止出现，连接管理交给协议本身 |
| Trailer | 末尾再发一个带 `END_STREAM` 的 `HEADERS` 帧，比 HTTP/1.1 可靠 |

一句话：**HTTP/2 把“定界”从文本规则变成了帧长度，走私面大幅缩小，但只要还存在到 HTTP/1.1 的降级，旧规则就仍然生效**。协议演进细节见 [HTTP 演进与性能优化](http-evolution-and-performance.md)。

### 1.5 真实报文：一次 103 与 200

环境：macOS 26.3（darwin 25.3.0 arm64），curl 8.7.1（nghttp2 1.68.0），2026-11-30 16:53 CST，出口新加坡。

```console
$ curl -sI https://www.cloudflare.com/ | head -12   # 输出有节选
HTTP/2 103
link: </fonts/Kunst%20Grotesk%20Regular.woff2>; as=font; crossorigin; rel=preload, ...

HTTP/2 200
date: Mon, 30 Nov 2026 08:53:54 GMT
content-type: text/html; charset=utf-8
cache-control: no-store
vary: accept-encoding
strict-transport-security: max-age=31536000; includeSubDomains
set-cookie: __cf_bm=...; HttpOnly; SameSite=None; Partitioned; Secure; Path=/; Domain=www.cloudflare.com; Expires=Mon, 30 Nov 2026 09:23:54 GMT
```

三个细节值得注意：

1. `103 Early Hints`（RFC 8297）是**临时响应**，用来提前推送 preload 提示，后面还会跟最终响应。curl 会把两段头部都打印出来，所以看到两个状态行不是 bug。
2. 首页 HTML 用了 `Cache-Control: no-store`，`Vary: accept-encoding` 仍然存在——因为 CDN 可能对 HTML 做压缩协商，即使不缓存也要声明变体维度。
3. `Set-Cookie` 的 `SameSite=None; Partitioned; Secure` 是 2026 年第三方嵌入场景的标准组合，第 6 节展开。

---

## 2. 方法与语义：安全、幂等与条件请求

**结论**：**安全（safe）** 说的是“客户端没有请求状态变更”，**幂等（idempotent）** 说的是“执行一次和执行 N 次的服务端效果相同”。这两个性质不是学术分类，而是客户端、网关、消息队列决定“能不能自动重试”的唯一依据。

### 2.1 九个方法的性质

| 方法 | 安全 | 幂等 | 可缓存 | 典型语义 |
| --- | --- | --- | --- | --- |
| GET | 是 | 是 | 是 | 获取资源表示 |
| HEAD | 是 | 是 | 是 | 只取头部，等价于无 body 的 GET |
| POST | 否 | 否 | 仅限显式新鲜度 + 同 URI 的 `Content-Location` | 处理请求，通常创建子资源 |
| PUT | 否 | 是 | 否 | 用请求体完整替换目标资源 |
| PATCH | 否 | 否（一般） | 否 | 局部修改，语义由媒体类型定义 |
| DELETE | 否 | 是 | 否 | 删除目标资源 |
| OPTIONS | 是 | 是 | 否 | 查询通信选项，CORS 预检也用它 |
| TRACE | 是 | 是 | 否 | 回显请求，诊断用 |
| CONNECT | 否 | 否 | 否 | 建立隧道，代理转发 HTTPS 用 |

几个容易答错的点：

- **POST 的“可缓存”**：RFC 9110 §9.3.3 允许 POST 响应被缓存，但前提是带显式新鲜度且 `Content-Location` 与请求 URI 相同。实践中浏览器和 CDN 基本不缓存 POST，面试时说“默认不缓存”即可，但要知道规范留了口子。
- **PATCH 不幂等**：`PATCH` 的幂等性取决于补丁格式。JSON Merge Patch（RFC 7396）重复应用结果相同，JSON Patch（RFC 6902）里的 `add` 操作重复执行就可能出错。所以网关不能无条件重试 PATCH。
- **DELETE 幂等但可能 404**：第二次删除返回 404 不代表不幂等，最终状态一致。
- **TRACE 被浏览器禁用**：它可被用于 XST 读取 `HttpOnly` Cookie，服务器通常也应关闭。

### 2.2 GET 与 POST 的真实差异

“GET 传参、POST 传 body”只是表象，真正的差异在下面这张表：

| 维度 | GET | POST |
| --- | --- | --- |
| 语义 | 取表示，安全 | 处理请求，可能改变状态 |
| 缓存 | 浏览器、CDN 默认可缓存 | 默认不缓存 |
| 历史/书签/分享 | URL 可收藏、可分享 | 刷新会触发“是否重新提交表单” |
| 参数位置 | URL query，只能 ASCII + 百分号编码 | body，可用任意编码与 `multipart/form-data` |
| 长度限制 | 规范无限制；受浏览器与服务器请求行上限约束 | 受服务器 `client_max_body_size` 等配置约束 |
| 幂等/自动重试 | 可自动重试 | 需幂等键或人工确认 |
| 泄露面 | 进访问日志、`Referer`、浏览器历史 | body 不进 URL，但仍需 TLS |
| CSRF 触发难度 | 可被 `<img>`、`<script>` 等跨站触发 | 需表单或预检请求，难度更高但不等于安全 |

三个常见误区：

1. **“GET 最多 2 KB”**：HTTP 规范没有任何长度限制。限制来自实现：Chrome 地址栏 URL 可到约 2 MB，Apache 请求行 8190 字节，Nginx 默认 8 KB 头部缓冲。反过来说，超过 8 KB 的 URL 在 Nginx 上会直接 414。
2. **“POST 比 GET 安全”**：两者在明文 HTTP 下都可被嗅探；POST 只是不把参数写进 URL，降低日志与 Referer 泄露，不提供任何加密。
3. **“GET 不能带 body”**：RFC 9110 没有禁止，但语义未定义，很多服务器、代理会丢弃，`fetch` 也会拒绝带 body 的 GET。不要依赖它。

### 2.3 幂等性为什么对网关重要

假设订单服务部署了 3 个实例，网关配置了“连接失败重试 2 次”。如果请求是 `POST /orders`，网关重试就可能创建两笔订单；如果是 `PUT /orders/123`，重试最多把同一份内容写两遍，结果一致。

工程上的做法分两层：

- **协议层**：只对安全或幂等方法自动重试；非幂等请求要么不重试，要么带幂等键。
- **业务层**：`POST` 创建类接口接受 `Idempotency-Key` 头（IETF httpapi 工作组有专门草案，Stripe 等厂商已实践多年），服务端用“键 + 请求指纹”做去重，重复请求返回首次结果。

这条线在分布式系统里会展开成“业务幂等表 + 唯一索引 + 状态机”，详见 [幂等与去重：分布式系统的正确性防线](../distributed-systems/idempotency-and-dedup.md)。

### 2.4 条件请求：把“版本”放进协议

条件请求是 HTTP 自带的乐观并发控制：

| 请求头 | 适用方法 | 比较方式 | 失败结果 |
| --- | --- | --- | --- |
| `If-None-Match` | GET、HEAD | 弱比较（weak comparison） | 匹配则 `304 Not Modified` |
| `If-Modified-Since` | GET、HEAD | 日期比较，秒级 | 未修改则 `304` |
| `If-Match` | PUT、PATCH、DELETE | 强比较（strong comparison） | 不匹配则 `412 Precondition Failed` |
| `If-Unmodified-Since` | 任意 | 日期比较 | 已修改则 `412` |
| `If-Range` | GET（Range） | 强比较 ETag 或日期 | 不匹配则返回完整 `200` 而非 `206` |

规则细节：

- `If-None-Match` 的优先级高于 `If-Modified-Since`，同时出现时后者被忽略；
- `If-Match: *` 表示“只要资源存在即可”，常用于“不存在则创建”的 PUT；
- `If-Match` 只能用强 ETag，弱 ETag（`W/"..."`）永远不满足强比较；
- `If-Modified-Since` 只对 GET/HEAD 有意义，且因为秒级精度，同一秒内的修改会漏判。

一个防“丢失更新”的例子：

```http
GET /articles/42
→ 200 OK
  ETag: "v3"

PUT /articles/42
If-Match: "v3"
Content-Type: application/json

{"title":"新标题"}
```

如果另一个编辑先提交成了 `v4`，这次 PUT 就会收到 `412`，前端提示“内容已被他人修改”，而不是静默覆盖。这比在 body 里塞一个 `version` 字段更标准，也更难被漏掉。

---

## 3. 状态码：三组最易混的辨析

**结论**：状态码是给机器看的契约，reason phrase 是给人看的装饰。选码的标准不是“哪个词更贴切”，而是“收到这个码的一方应该做什么”：重试、换凭证、跳转、还是放弃。

### 3.1 家族与默认可缓存性

| 家族 | 含义 | 默认可缓存的成员（RFC 9110 §15.1） |
| --- | --- | --- |
| 1xx | 临时响应，不是最终结果 | 无 |
| 2xx | 成功 | 200、203、204、206 |
| 3xx | 重定向或未修改 | 300、301、308 |
| 4xx | 客户端错误 | 404、405、410、414 |
| 5xx | 服务端错误 | 501 |

注意两个反直觉点：`302`、`307` 默认**不**可缓存；`404`、`410` 默认**可**缓存。这意味着如果你把 404 页面做成“临时故障提示”，用户可能长时间看到缓存版本。

### 3.2 301/302/303/307/308：方法与 body 是否保留

| 状态码 | 语义 | 方法/body 变化 | 默认可缓存 | 典型场景 |
| --- | --- | --- | --- | --- |
| 301 Moved Permanently | 永久迁移 | 历史实现会把 POST 改成 GET；规范允许这种改写 | 是 | HTTP→HTTPS、域名迁移、去尾斜杠 |
| 302 Found | 临时跳转 | 历史实现会把 POST 改成 GET | 否 | 登录后临时跳转、A/B 分流 |
| 303 See Other | 去另一个 URI 取结果 | **总是**改成 GET（HEAD 除外） | 否 | POST/Redirect/GET，表单提交后防重复 |
| 307 Temporary Redirect | 临时跳转 | **保持**方法与 body | 否 | 临时把写请求转到另一个机房 |
| 308 Permanent Redirect | 永久跳转 | **保持**方法与 body | 是 | 永久迁移且不能丢 POST/PUT |

历史包袱要讲清楚：RFC 2616 原本要求 301/302 不得改变方法，但 1990 年代的浏览器普遍把 POST 改成 GET，最终 RFC 7231/9110 向现实妥协，写成“可以改写”。303 就是为了给“明确改成 GET”一个无歧义的选择，307/308 则是为了给“明确保留方法”一个无歧义的选择。

实践建议：

- 表单提交后用 `303` 跳到结果页，避免刷新重复提交；
- 需要保留方法的临时跳转用 `307`，永久迁移用 `308`；
- 不要用 `301` 做“可能回滚”的跳转——浏览器会把 301 缓存很久，回滚后用户仍然被带到旧地址。若必须用，配上 `Cache-Control: max-age=86400` 限制缓存时间；
- SEO 上 301/308 表示永久，权重传递更明确；302/307 表示临时，搜索引擎保留原 URL。

### 3.3 304 与 412：一个不是错误，一个是错误

`304 Not Modified` 是对条件 GET/HEAD 的“省略 body”响应，它有三个硬约束：

1. **不能有消息体**；可以带 `Content-Length`，但值必须等于对应 200 响应体的字节数（RFC 9110 §8.6）；
2. **必须回带**那些在 200 里会出现的缓存相关头：`ETag`、`Cache-Control`、`Vary`、`Date`、`Expires`、`Content-Location`；
3. 缓存收到 304 后，用新头部**更新**已存条目，body 继续用旧的（RFC 9111 §4.3.4）。

`412 Precondition Failed` 则是条件不满足的业务失败，通常出现在 `If-Match` 冲突或 `If-Unmodified-Since` 失败时。规范未强制响应体，但建议带 body 说明冲突原因，客户端应重新读取最新版本再重试。

一句话区分：**304 是“你没变，我省流量”，412 是“你变了，我不能写”。**

### 3.4 401、403 与 407

| 状态码 | 含义 | 是否带 `WWW-Authenticate` | 客户端下一步 |
| --- | --- | --- | --- |
| 401 Unauthorized | 没有有效凭证，或凭证已失效 | 必须带 | 重新登录/刷新 token 后重试 |
| 403 Forbidden | 身份已识别，但无权访问 | 不应带 | 换账号或申请权限，重试无意义 |
| 407 Proxy Authentication Required | 需要代理认证 | 带 `Proxy-Authenticate` | 向代理提供凭证 |

常见错误是“token 过期返回 403”。这会让前端无法区分“该刷新 token”还是“该提示无权限”，也会让监控把鉴权失败误判为权限问题。正确做法：凭证缺失/无效/过期一律 401，并在 `WWW-Authenticate` 里用 `error="invalid_token"` 说明原因；已认证但无权才用 403。

### 3.5 404、410、429 与 5xx

- **404 vs 410**：410 表示“曾经存在、永久删除”，默认可缓存；404 表示“现在找不到”。410 会泄露资源曾经存在，且不利于后续恢复，多数 API 直接用 404 即可。
- **429 Too Many Requests**：应配合 `Retry-After`（秒数或 HTTP 日期；RFC 6585 中它是 MAY，不是强制），否则客户端只能盲目重试。社区草案的 `RateLimit-*` 头可以提供限额与剩余量，但尚未成为正式 RFC，别把它当唯一契约。
- **500**：应用内部异常，通常是代码 bug 或未捕获异常。
- **502 Bad Gateway**：网关从上游收到了无效响应，或连接在响应头之前被重置。Nginx 里常见于上游进程崩溃、返回了非法 HTTP。
- **503 Service Unavailable**：服务暂时不可用（过载、维护、限流），应带 `Retry-After`。
- **504 Gateway Timeout**：网关等待上游响应超时，Nginx 对应 `proxy_read_timeout`。
- **499**：Nginx 私有状态码，表示客户端在响应前主动断开，只出现在 access log；暴增通常意味着前端超时设得太短。

用一张表记住网关侧的对应关系：

| 现象 | 常见状态码 | 首查位置 |
| --- | --- | --- |
| 上游进程挂了/端口不通 | 502 | 上游存活、端口、防火墙 |
| 上游处理太慢 | 504 | 上游耗时、连接池、慢 SQL |
| 上游主动限流/摘流 | 503 | 限流配置、发布中的摘流 |
| 客户端提前断开 | 499（仅日志） | 前端超时、接口 P99 |
| 应用抛异常 | 500 | 应用日志、trace |

### 3.6 API 设计中的选码

| 场景 | 推荐码 | 备注 |
| --- | --- | --- |
| 创建成功 | 201 + `Location` | 返回新资源 URI |
| 异步任务已接受 | 202 | 配合任务查询 URI |
| 删除成功且无返回 | 204 | 不要带 body |
| 参数格式错误 | 400 | 字段级错误放 body |
| 语义校验失败 | 422 | 与 400 的边界团队内统一即可 |
| 资源冲突（唯一键） | 409 | 不要用 400 |
| 版本冲突 | 412 | 配合 `If-Match` |
| 媒体类型不支持 | 415 | 同时回 `Accept` 提示 |
| body 过大 | 413 | Nginx 对应 `client_max_body_size` |
| URI 过长 | 414 | 常见于把大量参数塞进 query |

---

## 4. 内容协商与表示：Vary、压缩与 Range

**结论**：同一个 URL 可以有多个“表示”（语言、编码、媒体类型）。服务器选完之后，必须通过 `Vary` 告诉缓存“我是按哪些请求头选的”，否则缓存会把 A 用户的表示发给 B 用户。

### 4.1 协商头与 q 值

| 请求头 | 作用 | 示例 |
| --- | --- | --- |
| `Accept` | 可接受的媒体类型 | `text/html, application/json;q=0.9, */*;q=0.1` |
| `Accept-Encoding` | 可接受的内容编码 | `gzip, deflate, br, zstd` |
| `Accept-Language` | 可接受的自然语言 | `zh-CN,zh;q=0.9,en;q=0.8` |
| `Accept-Charset` | 字符集 | 已基本废弃，默认 UTF-8 |

q 值范围 0～1，默认 1，`q=0` 表示不可接受。最具体的匹配范围决定 q 值：`text/html` 同时匹配 `text/*` 与 `text/html`，取更具体的 0.1；`text/plain` 只匹配 `text/*`，取 0.9。所以 `Accept: text/*;q=0.9, text/html;q=0.1` 下，若两种表示都在，应优先 `text/plain`。特异性只决定 q 的归属，不代表具体类型优先。

实际系统很少返回 `406 Not Acceptable`，更常见的是“忽略 q 值，返回默认表示”。这不算优雅，但比让浏览器显示错误页好。

### 4.2 Vary：缓存的第二把钥匙

缓存的主键是“方法 + URI”，`Vary` 列出的请求头构成**次级键**。例如：

```http
Vary: Accept-Encoding, Accept-Language
```

表示同一个 URL 要按“编码 + 语言”分别存储。三类典型问题：

1. **漏写 Vary**：服务器按 `Accept-Encoding` 返回了 brotli，但没写 `Vary`，缓存把 brotli 版本发给了只支持 gzip 的客户端，浏览器直接解码失败。
2. **Vary 过宽**：`Vary: User-Agent` 会让每个 UA 一个副本，命中率趋近于 0；`Vary: Cookie` 更狠，等于对每个会话禁用共享缓存。
3. **`Vary: *`**：表示“任何请求头都可能影响响应”，缓存无法判断复用，等价于不可缓存。

`Vary` 的值在比较前应做归一化：`Accept-Encoding` 的顺序、大小写、空白都不应影响匹配；`Accept-Language` 的 q 值排序也应归一化。CDN 实现差异很大，最稳妥的做法是把变体维度控制在 1～2 个，并保证源站与 CDN 对归一化的理解一致。

### 4.3 Content-Type、Content-Encoding 与 Transfer-Encoding

这三个头经常被混为一谈：

| 头部 | 回答的问题 | 示例 |
| --- | --- | --- |
| `Content-Type` | 原始媒体类型是什么 | `text/html; charset=utf-8` |
| `Content-Encoding` | 在媒体类型之上又压了什么 | `br`、`gzip`、`zstd` |
| `Transfer-Encoding` | 传输过程中如何分块 | `chunked`（仅 HTTP/1.1） |

解码顺序是反的：先按 `Transfer-Encoding` 拆帧，再按 `Content-Encoding` 解压，最后按 `Content-Type` 解释字节。三层各管一件事，不能互相替代。

`Content-Type` 的常见坑：JSON 的字符集固定是 UTF-8，`application/json; charset=utf-8` 里的 charset 没有语义；HTML 不带 charset 时浏览器会嗅探，可能被诱导执行脚本，所以应显式声明并加 `X-Content-Type-Options: nosniff`。

### 4.4 压缩：gzip、br、zstd

| 编码 | 规范 | 特点 | 浏览器支持（2026-11） |
| --- | --- | --- | --- |
| gzip | RFC 1952 | 兼容性最好，压缩率一般 | 全支持 |
| br | RFC 7932 | 内置静态字典，文本压缩率最好 | Chrome 50+、Firefox 44+、Safari 11+ |
| zstd | RFC 8878，HTTP 映射 RFC 9659 | 压缩速度接近 gzip、压缩率接近 br | Chrome/Edge 123+、Firefox 126+、Safari 26.0+ 仅 partial（iOS 26.3 起完整），桌面端不能依赖 |

几个工程结论：

- **静态资源预压缩**：构建时用 brotli q11 生成 `.br`，同时保留 gzip 兜底，Nginx `brotli_static on` 直接发文件，避免每次请求现压。
- **动态响应**：用 zstd level 3 或 brotli q4～q5，CPU 与收益平衡更好。Cloudflare 2024 年 Q3 的测试里，zstd 平均压缩耗时 0.848 ms，brotli 1.544 ms，压缩率则是 brotli 略胜。
- **zstd 的 8 MB 窗口**：RFC 9659 要求 HTTP 解码器至少支持 8 MB 窗口，编码器不得要求更大，否则浏览器解码失败。用 `zstd --ultra -22` 预压缩大文件时要特别小心。
- **不要压缩已压缩内容**：JPEG、PNG、MP4、woff2 再压往往变大，还浪费 CPU。Nginx `gzip_types` 默认只压文本类型是有道理的。
- **Chrome 只在 HTTPS 上宣告 zstd**：明文 HTTP 下不会出现 `zstd`，这不是 bug，是防篡改的保守策略。

压缩还有一个安全边界：**BREACH**。当响应里同时包含“攻击者可控的输入”和“秘密（如 CSRF token）”，并且启用了 HTTP 压缩时，攻击者可以通过密文长度变化逐字节猜出秘密。防御手段包括：对含秘密的响应关闭压缩、每次响应随机化 token、把 token 与用户输入隔离到不同响应、限制请求次数。TLS 层的 CRIME 是同一思路的早期版本，现代 TLS 已禁用压缩。

### 4.5 Range：断点续传与视频拖动

Range 让客户端只取资源的一部分：

```http
GET /video.mp4 HTTP/1.1
Range: bytes=0-1023
```

服务器若支持，返回 `206 Partial Content`：

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-1023/4372373
Content-Length: 1024
Accept-Ranges: bytes
ETag: "42b795-4867d5fcac1c0"
```

真实抓包（环境同上，2026-11-30 16:54 CST）：

```console
$ curl -s -D - -o /dev/null -H 'Range: bytes=0-99' https://nginx.org/download/nginx-1.27.5.tar.gz
HTTP/1.1 206 Partial Content
Server: nginx/1.31.8
Date: Mon, 30 Nov 2026 08:54:33 GMT
Content-Type: application/octet-stream
Content-Length: 100
Last-Modified: Wed, 16 Apr 2025 12:07:36 GMT
ETag: "67ff9d88-138793"
Content-Range: bytes 0-99/1279891
```

要点：

- `Accept-Ranges: bytes` 是服务器声明支持；没有它不代表一定不支持，但客户端不应假设。
- 范围越界返回 `416 Range Not Satisfiable`，并带 `Content-Range: bytes */总长度`。
- 多个范围用 `multipart/byteranges`，实践中很少用，CDN 支持也参差。
- `If-Range` 用 ETag 或日期判断“资源没变才给部分内容”，变了就返回完整 200，避免把两个版本的字节拼在一起。
- 视频拖动依赖 206；如果 CDN 忽略 Range 或者把 206 缓存成 200，播放器会出现拖动失败、重复下载。
- Range 也能被滥用：大量 1 字节范围请求可以放大后端开销，网关应对单请求范围数量与总请求数做限制。

### 4.6 分块与流式响应

HTTP/1.1 用 chunked 实现“边生成边发送”，SSE、大文件导出、LLM 流式输出都依赖它。三个实践坑：

三个实践坑：Nginx 默认 `proxy_buffering on` 会攒够再发，SSE 需 `proxy_buffering off` 或 `X-Accel-Buffering: no`；gzip 中间件也会缓冲，需显式 `flush`；长连接要发心跳，避免被 LB 按空闲超时切断。

SSE 与 WebSocket 的取舍见 [WebSocket、SSE 与实时通信](websocket-sse-and-realtime.md)。

---

## 5. 缓存机制：从缓存键到 CDN 失效

**结论**：HTTP 缓存只做一件事——判断“本地这份响应还能不能直接复用”。判断依据是两个量：**新鲜度寿命**（能活多久）和**当前年龄**（已经活了多久）。所有 `Cache-Control` 指令，本质上都在改这两个量，或者改“过期之后怎么办”。

### 5.1 缓存键与缓存层次

主缓存键 = **请求方法 + 目标 URI**；次级键 = `Vary` 列出的请求头值。URI 比较时，scheme/host 大小写、默认端口会被归一化，但 **query 的顺序不会**：`?a=1&b=2` 与 `?b=2&a=1` 是两个键。

| 层次 | 私有/共享 | 典型实现 | 特点 |
| --- | --- | --- | --- |
| 浏览器内存缓存 | 私有 | Chrome Memory Cache | 最快，进程内，关闭标签即失效 |
| 浏览器磁盘缓存 | 私有 | Chrome Disk Cache | 跨会话，受磁盘配额限制 |
| Service Worker | 私有 | Cache API | 由 JS 完全控制，可离线 |
| BFCache | 私有 | 浏览器会话历史 | 整页快照，不是 HTTP 缓存 |
| CDN 边缘节点 | 共享 | Cloudflare、Akamai | 按 POP 分布，`Age` 可见 |
| 反向代理 | 共享 | Nginx `proxy_cache`、Varnish | 可做请求合并 |
| 正向代理 | 共享 | 企业网关 | 受 `private` 限制 |

缓存键设计错误是 CDN 事故的高发区：忽略 query 会导致“所有筛选条件返回同一页”；把 `User-Agent` 全量入键会导致命中率崩塌；把 `Cookie` 入键等于没有共享缓存。

### 5.2 新鲜度：两个时钟的算法

RFC 9111 定义的新鲜度寿命：

```
shared:  s-maxage 存在 → 用 s-maxage
         否则 max-age 存在 → 用 max-age
         否则 Expires - Date
private: max-age 存在 → 用 max-age
         否则 Expires - Date
         都没有 → 启发式
```

当前年龄的计算（RFC 9111 §4.2.3）：

```
apparent_age          = max(0, response_time - date_value)
corrected_age_value   = age_value + response_delay
corrected_initial_age = max(apparent_age, corrected_age_value)
resident_time         = now - response_time
current_age           = corrected_initial_age + resident_time
```

翻译成人话：

- `Date` 是源站生成响应的时刻，`Age` 是沿途缓存已经存了多久；
- 两个值取较大者，避免“源站时钟慢”导致年龄被低估；
- 加上在本地缓存里停留的时间，才是“现在多大”。

`fresh` 当且仅当 `freshness_lifetime > current_age`。这就是为什么 `Age` 头很重要：一个 `max-age=60` 的响应，如果 CDN 返回 `Age: 55`，浏览器只剩 5 秒新鲜期。

### 5.3 强缓存：max-age、s-maxage、immutable 与 Expires

| 指令 | 作用域 | 语义 | 常见用法 |
| --- | --- | --- | --- |
| `max-age=N` | 私有 + 共享 | 从生成时刻起 N 秒内新鲜 | `max-age=31536000` |
| `s-maxage=N` | 仅共享 | 覆盖 `max-age`，并隐含 `proxy-revalidate` | CDN 比浏览器缓存更久或更短 |
| `immutable` | 私有 + 共享 | 新鲜期内即使用户刷新也不校验 | 带 hash 的静态资源 |
| `Expires` | 私有 + 共享 | 绝对时间，HTTP/1.0 遗留 | 仅作兼容兜底 |

`Expires` 的三个缺陷：依赖源站与客户端时钟一致；绝对时间写错就永久缓存或立即过期；`Expires: 0`、`Expires: -1` 属于非法日期，按“已过期”处理。所以现代响应一律用 `max-age`。

`s-maxage` 的价值在于“浏览器短、CDN 长”：HTML 可以 `max-age=0, s-maxage=600`，浏览器每次都问 CDN，CDN 十分钟内直接回，源站压力下降一个数量级。反过来也可以“CDN 短、浏览器长”，用于需要快速全网失效的资源。

`immutable` 只应该配“URL 变了内容才会变”的资源。`/app.3f9c2a.js` 配 `max-age=31536000, immutable` 是标准做法；`/app.js` 配 `immutable` 是事故。

### 5.4 协商缓存：Last-Modified 与 ETag

| 验证器 | 生成方式 | 精度 | 主要缺陷 |
| --- | --- | --- | --- |
| `Last-Modified` | 资源修改时间 | 秒 | 同一秒内多次修改无法区分；时钟漂移；代理可能改写 |
| `ETag` 强 | 内容哈希、inode+mtime+size | 字节级 | 集群各节点算法不一致会漂移 |
| `ETag` 弱 | 语义等价的标记，前缀 `W/` | 语义级 | 不能用于 `If-Match` 等强比较场景 |

关键规则：

- `If-None-Match` 用**弱比较**：`W/"abc"` 与 `"abc"` 视为匹配；
- `If-Match` 用**强比较**：弱 ETag 永远不匹配，这是为了防止“语义等价但字节不同”的表示被误用于并发控制；
- 同时有 ETag 与 Last-Modified 时，ETag 优先；
- 304 必须回带 ETag，否则缓存无法更新验证器，下次还会拿旧的去问。

`Last-Modified` 的秒级问题在真实系统里很常见：一秒钟内发布两次，客户端拿到的 `If-Modified-Since` 与源站时间相同，源站回 304，用户看不到第二次修改。ETag 用内容哈希就没有这个问题，代价是每次要算哈希（静态文件可在构建时算好）。

ETag 的集群不一致更隐蔽：Nginx 默认用 `mtime + size` 生成 ETag，多台机器文件同步时间不同，同一个文件会有不同 ETag。表现是 304 命中率骤降（每次都回 200），流量和源站压力上升。解决办法是构建时生成内容哈希，或者关闭动态 ETag 改用 `Last-Modified`，或者保证文件 mtime 在发布时统一。

### 5.5 指令的精确语义

| 指令 | 能否存储 | 过期后行为 | 常见误解 |
| --- | --- | --- | --- |
| `no-store` | 否 | 不适用 | 以为只是“不读缓存”，其实连写都不允许 |
| `no-cache` | 是 | 每次复用前必须成功校验 | 以为等于不缓存 |
| `must-revalidate` | 是 | 过期后禁止使用 stale，必须校验成功 | 以为只约束共享缓存，其实私有缓存也约束 |
| `proxy-revalidate` | 是 | 同上，但只约束共享缓存 | 浏览器可忽略 |
| `public` | 是 | 正常新鲜度 | 以为“公开资源”才需要，实际用于允许缓存带 Authorization 的响应 |
| `private` | 是 | 正常新鲜度，但只允许私有缓存 | CDN 必须不存 |
| `stale-while-revalidate=N` | 是 | 过期后 N 秒内可先回 stale，同时后台校验 | 不是所有 CDN 都支持 |
| `stale-if-error=N` | 是 | 源站 5xx/超时时 N 秒内可回 stale | 不能突破 `must-revalidate` 等禁止 stale 的约束 |
| `no-transform` | 是 | 禁止代理转换/压缩 | 运营商转码场景用 |
| `only-if-cached` | 请求指令 | 只接受已缓存响应，否则 504 | 用于离线优先策略 |

最重要的两组辨析：

**`no-cache` vs `no-store`**：`no-cache` 允许把响应存下来，但每次用之前必须向源站（或上游缓存）校验；`no-store` 是“任何缓存都不得存储”。所以“含用户隐私的接口”应该用 `no-store`，而“每次都想要最新但允许 304 省流量”的 HTML 应该用 `no-cache`。

**`must-revalidate` 的意义**：没有它，缓存过期后在“源站不可达”时可以按实现策略返回 stale（很多浏览器会弹“离线副本”）；有了它，过期后必须校验成功才能用，否则返回 504。对金额、库存、权限这类不能吃旧数据的接口，`no-cache, must-revalidate` 是最低要求。

`stale-while-revalidate`（RFC 5861）是性能与一致性的折中：`max-age=60, stale-while-revalidate=30` 表示 60 秒内新鲜，60～90 秒内可以先返回旧值，同时异步回源刷新。它把“过期瞬间的等待”转移到了后台，适合列表页、商品详情这类“晚 30 秒可接受”的内容。注意它只对共享缓存和部分浏览器生效，且不能与 `must-revalidate` 同时表达“必须最新”。

### 5.6 缓存决策流程

```mermaid
flowchart TD
    A[请求到达缓存] --> B{有匹配的存储条目}
    B -- 否 --> M[回源取回并存储]
    B -- 是 --> C{方法可缓存且缓存键匹配}
    C -- 否 --> M
    C -- 是 --> D{请求要求跳过新鲜缓存}
    D -- 是 --> E[发条件请求校验]
    D -- 否 --> F{当前年龄小于新鲜度寿命}
    F -- 是 --> G[直接返回缓存副本]
    F -- 否 --> H{允许 stale 且在允许窗口内}
    H -- 是 --> I[先返回旧值并后台刷新]
    H -- 否 --> E
    E --> J{源站返回 304}
    J -- 是 --> K[用 304 头部更新条目并返回缓存副本]
    J -- 否 --> M
```

图中“请求要求跳过新鲜缓存”包括：请求头 `Cache-Control: no-cache`、`max-age=0`、`Pragma: no-cache`，以及浏览器的普通刷新行为。

### 5.7 浏览器刷新、BFCache 与 DevTools

| 操作 | 主文档 | 子资源 | 说明 |
| --- | --- | --- | --- |
| 地址栏回车/新标签打开 | 按正常规则 | 按正常规则 | 强缓存可直接命中 |
| 普通刷新 F5 / Cmd+R | 强制走一次校验 | 通常仍可命中强缓存 | 浏览器一般附带 `Cache-Control: max-age=0` |
| 强制刷新 Ctrl+Shift+R | 绕过 HTTP 缓存 | 绕过 HTTP 缓存 | 仍可能命中 CDN 与 Service Worker |
| DevTools 勾选 Disable cache | 请求加 `Cache-Control: no-cache` 与 `Pragma: no-cache` | 同左 | 仅 DevTools 打开时生效 |
| 前进/后退 | 可能从 BFCache 恢复 | 不发请求 | 与 HTTP 缓存无关 |

BFCache（Back/Forward Cache）是把整个页面（含 JS 堆）冻结在内存里，后退时瞬间恢复，**不经过 HTTP 缓存，也不会重新校验**。所以：

- `Cache-Control: no-cache` 的页面照样可能从 BFCache 恢复，恢复时不会发请求；
- 页面应监听 `pageshow` 的 `event.persisted`，在恢复时刷新登录态或重新拉数据；
- `unload` 事件会让 Chrome/Firefox 桌面版禁用 BFCache，应改用 `pagehide`；
- `Cache-Control: no-store` 过去会禁用 BFCache。Chrome 从 2025 年 3～4 月起对 `no-store` 页面也允许进入 BFCache，但会在 Cookie/授权信息变化时驱逐，且超时从 10 分钟缩短到 3 分钟；Firefox、Safari 仍可能按旧规则处理。这意味着 **`no-store` 不再等于“后退一定重新请求”**，敏感页面要在 `pageshow` 里自行校验。

DevTools 的 Size 列会显示 `(memory cache)`、`(disk cache)`、`(ServiceWorker)`，这些是浏览器面板的固定文案，不是服务器返回的头。看到 `304` 说明发起了请求并完成了校验；看到 `(disk cache)` 说明根本没发请求。

### 5.8 CDN 与源站头部的博弈

CDN 不是“透明转发”，它会改写、忽略、甚至覆盖源站头部：

| 现象 | 原因 | 排查 |
| --- | --- | --- |
| `Age` 很大但内容已更新 | CDN TTL 比源站 `max-age` 长 | 看 CDN 缓存规则是否覆盖源站 |
| 源站 `no-store` 仍被缓存 | CDN 忽略该指令或规则强制缓存 | 查 CDN 的 bypass 规则 |
| 带 `Set-Cookie` 的响应被缓存 | CDN 未配置“含 Set-Cookie 不缓存” | 在边缘剥离 `Set-Cookie` |
| 不同语言串页 | 源站没写 `Vary: Accept-Language` | 补 Vary 或按路径分语言 |
| 304 后浏览器仍显示旧内容 | 304 没回带新的 `Cache-Control` | 检查 304 的头部合并 |

常见诊断头：

- `Age`：响应在缓存中已存了多少秒；
- `X-Cache: HIT/MISS`：Varnish/Fastly 风格；
- `CF-Cache-Status: HIT/MISS/EXPIRED/REVALIDATED/DYNAMIC/BYPASS`：Cloudflare；
- `Cache-Status`（RFC 9211）：结构化表达每一跳缓存的命中与存储状态，逐渐替代各家私有头。

真实例子（jsDelivr，2026-11-30 16:54 CST）：

```console
$ curl -sI https://cdn.jsdelivr.net/npm/react@19.2.0/index.js
HTTP/2 200
date: Mon, 30 Nov 2026 08:54:00 GMT
content-type: application/javascript; charset=utf-8
cache-control: public, max-age=31536000, s-maxage=31536000, immutable
etag: W/"ba-549f29f28bca1289"
age: 998856
x-cache: MISS, HIT
vary: Accept-Encoding
cf-cache-status: HIT
```

`age: 998856` 秒约 11.6 天，远小于一年的 `max-age`，所以浏览器直接命中强缓存；`x-cache: MISS, HIT` 说明两级缓存中第一级未命中、第二级命中；`etag` 是弱 ETag，表示语义等价、字节可能因压缩编码不同而不一致。

同一条目带 `If-None-Match` 再请求，得到 304：

```console
$ curl -sI -H 'If-None-Match: W/"ba-549f29f28bca1289"' \
    https://cdn.jsdelivr.net/npm/react@19.2.0/index.js
HTTP/2 304
date: Mon, 30 Nov 2026 08:54:20 GMT
cache-control: public, max-age=31536000, s-maxage=31536000, immutable
etag: W/"ba-549f29f28bca1289"
vary: Accept-Encoding
age: 998875
cf-cache-status: HIT
```

注意这条 304 里没有 `content-type`、`content-length`（304 允许带与 200 等长的 `Content-Length`，但不会有 body），而 `cache-control`、`etag`、`vary` 都在——这正是 RFC 9111 要求的“头部更新，body 复用”。

### 5.9 HTTP 层的穿透、雪崩与污染

应用层的 Redis 缓存问题，在 HTTP 缓存层有同构表现：

| 问题 | HTTP 层表现 | 缓解 |
| --- | --- | --- |
| 穿透 | 请求不存在的 URL，每次都打到源站 | 对 404 做短 TTL 负缓存；但注意别把“临时缺失”缓存成永久 404 |
| 击穿 | 单个热点对象过期瞬间，大量请求同时回源 | `proxy_cache_lock`、CDN collapsed forwarding、`stale-while-revalidate` |
| 雪崩 | 大量对象同一时刻过期，或 CDN 节点整体失效 | TTL 加随机抖动；多级缓存；源站限流与降级 |
| 污染 | 攻击者让缓存存下错误内容，发给所有用户 | 严格的缓存键；禁止未键控头影响响应；`Vary` 完整 |

HTTP 层特有的两个攻击面：

- **缓存投毒（cache poisoning）**：源站把 `X-Forwarded-Host` 回显到重定向或 canonical 链接里，而 CDN 不把这个头计入缓存键，攻击者一次请求就能让全国用户跳到恶意域名。
- **缓存欺骗（cache deception）**：攻击者访问 `/account/profile.css`，源站返回用户隐私页，CDN 按 `.css` 规则缓存成静态资源，攻击者再匿名访问就能拿到别人的数据。

防御思路一致：**缓存键要覆盖所有影响响应的输入；源站不要回显未键控头；静态资源路径与动态路由严格分离；对 `Set-Cookie`、`Authorization` 响应默认不缓存。**

### 5.10 一套可复用的头部模板

| 资源类型 | `Cache-Control` | 验证器 | 说明 |
| --- | --- | --- | --- |
| HTML 入口 | `no-cache` | ETag | 每次校验，304 省流量 |
| 带 hash 的 JS/CSS | `public, max-age=31536000, immutable` | 可选 | URL 变内容才变 |
| 不带 hash 的 JS/CSS | `public, max-age=300, must-revalidate` | ETag | 短 TTL 兜底 |
| 公开 API GET | `public, s-maxage=60, stale-while-revalidate=30` | ETag | CDN 承担主要流量 |
| 登录后 API | `private, no-cache` | ETag | 只允许浏览器缓存 |
| 敏感响应 | `no-store` | 无 | 金融、医疗、后台详情 |
| 301 跳转 | `max-age=86400` | 无 | 给回滚留余地 |
| 404 页面 | `public, max-age=60` | 无 | 负缓存，防止穿透 |

一个 Nginx 示例（注意 `add_header` 默认只对 2xx/3xx 生效，4xx/5xx 要加 `always`）：

```nginx
location /assets/ {
    add_header Cache-Control "public, max-age=31536000, immutable" always;
    etag on;
}

location = /index.html {
    add_header Cache-Control "no-cache" always;
    etag on;
}

location /api/ {
    add_header Cache-Control "private, no-cache" always;
}
```

---

## 6. Cookie：作用域、属性与第三方现状

**结论**：Cookie 是“服务器让浏览器替它记住的一小段状态”，浏览器按**域、路径、Secure、SameSite、分区键**五个维度决定要不要在某个请求里带上它。它从来不是安全存储，也不是跨站身份的唯一方案。

### 6.1 Set-Cookie 的语法与属性

```http
Set-Cookie: session=abc123; Path=/; Domain=example.com; Max-Age=3600;
            Secure; HttpOnly; SameSite=Lax
```

| 属性 | 作用 | 关键细节 |
| --- | --- | --- |
| `Expires` | 绝对过期时间 | HTTP/1.0 遗留，受时钟影响 |
| `Max-Age` | 相对过期秒数 | 优先于 `Expires`；`0` 或负数表示删除 |
| `Domain` | 允许发送的域 | 省略则是 host-only；写了则包含子域；前导点被忽略；公共后缀被拒绝 |
| `Path` | 允许发送的路径前缀 | 默认是请求路径的目录；按 `/` 边界匹配；**不是安全边界** |
| `Secure` | 只在 HTTPS 发送 | localhost 例外；不阻止 JS 读取 |
| `HttpOnly` | 禁止 `document.cookie` 读取 | 防 XSS 窃取，不防 CSRF，也不防 XSS 发请求 |
| `SameSite` | 跨站发送策略 | `Lax`（默认）、`Strict`、`None` |
| `Partitioned` | 按顶层站点分区 | CHIPS，必须配合 `Secure` |
| `Priority` | 驱逐优先级 | Chrome 支持 `Low`/`Medium`/`High` |

真实响应里的组合（Cloudflare 首页，2026-11-30）：

```http
set-cookie: __cf_bm=...; HttpOnly; SameSite=None; Partitioned; Secure;
            Path=/; Domain=www.cloudflare.com; Expires=Mon, 30 Nov 2026 09:23:54 GMT
```

这是典型的“第三方反爬 Cookie”：`SameSite=None` 允许跨站发送，`Partitioned` 让它按顶层站点隔离，`Secure` 是 `None` 与 `Partitioned` 的硬性前提，`HttpOnly` 防止脚本读取，30 分钟过期。

### 6.2 作用域与发送规则

浏览器发送某个 Cookie 需要同时满足：

1. **域匹配**：host-only Cookie 只发给精确的主机；带 `Domain` 的 Cookie 发给该域及其子域；
2. **路径匹配**：请求路径以 Cookie 的 `Path` 为前缀，且边界在 `/`；
3. **未过期**：`Max-Age`/`Expires` 未到；
4. **Secure**：请求是 HTTPS（localhost 例外）；
5. **SameSite**：跨站请求符合 Lax/Strict/None 规则；
6. **分区匹配**：`Partitioned` Cookie 只在同一顶层站点的分区内可见。

两个常见误解：

- **`Path` 能隔离权限**：不能。它只控制“发给哪些路径”，同一域下任何路径的页面都能通过 JS 读取同域非 HttpOnly Cookie（如果 Path 匹配）。真正的隔离靠 Origin 与 HttpOnly。
- **`Domain=example.com` 能覆盖所有子域**：能，但也意味着任何子域都能读写它。一个被攻陷的 `blog.example.com` 可以给 `example.com` 种下伪造的会话 Cookie，这叫 **cookie tossing**。`__Host-` 前缀就是为此设计的。

### 6.3 SameSite：默认值、Lax 与 Strict 的代价

“站点”（site）指 scheme + 可注册域（eTLD+1），与“源”（origin，scheme + host + port）不同。`https://a.example.com` 与 `https://b.example.com` 是**同站不同源**，SameSite 视为同站。

| 值 | 跨站子请求/iframe/XHR | 跨站顶层 GET 导航 | 跨站顶层 POST 导航 |
| --- | --- | --- | --- |
| `Strict` | 不发送 | 不发送 | 不发送 |
| `Lax`（Chrome/Edge 默认） | 不发送 | 发送 | 不发送 |
| `None` | 发送（必须 `Secure`） | 发送 | 发送 |

`Lax` 在 Chromium 系（Chrome/Edge 自 80 起）是默认值，挡掉大量跨站子请求 CSRF；Firefox 发行版未启用该默认（`network.cookie.sameSite.laxByDefault` 关闭，103 默认的是 Total Cookie Protection），Safari 也不采用，二者靠 ETP/ITP 限制跨站。所以不能把“默认 Lax”当跨浏览器保险，会话 Cookie 应显式写 `SameSite`。显式设置后还有两个问题：

1. **`SameSite=None` 不带 `Secure` 会被拒绝**。Chrome 与 Firefox（131 起）会丢弃这条 `Set-Cookie`，表现为“登录接口明明返回了 Set-Cookie，浏览器里却没有”；Safari 不强制该要求，但不能依赖这个缺口。原因很简单：允许不安全通道设置跨站 Cookie，等于把 Cookie 暴露给任何网络中间人。
2. **`Strict` 会破坏站外入口**。用户从邮件、搜索引擎、合作方链接点进来，第一次顶层导航是跨站的，`Strict` Cookie 不发送，看起来像“未登录”；等用户在站内点一下，第二次请求才带上。所以会话 Cookie 通常用 `Lax`，只有高风险操作（支付、后台）才用 `Strict`。

还有一个 Chrome 的历史兼容行为叫 **Lax + POST**：对于“刚设置不超过 2 分钟”的 Cookie，允许在跨站顶层 POST 中发送，给老旧的 SSO 流程留迁移窗口。新系统不应依赖它。

### 6.4 第三方 Cookie 的 2026 现状

这块必须按时间线讲，因为 2024～2025 年发生了明确反转：

| 时间 | 事件 |
| --- | --- |
| 2020-01 | Google 宣布两年内淘汰 Chrome 第三方 Cookie，推出 Privacy Sandbox |
| 2024-01 | Chrome 对 1% 用户做第三方 Cookie 限制测试 |
| 2024-07-22 | Google 宣布**不再按原计划淘汰**第三方 Cookie，改为“用户知情选择” |
| 2025-04-22 | Google 放弃独立的选择提示，改为保留 Chrome 设置页里的现有控制 |
| 2025-10-17 | Google 宣布退役大部分 Privacy Sandbox 技术（Topics、Protected Audience、Attribution Reporting 等），保留 CHIPS、FedCM、Private State Tokens |
| 2026-01 起 | Chrome 144 开始按计划弃用相关 API，目标 Chrome 150（2026-07）移除 |

截至 2026 年 11 月，三大浏览器的实际行为：

| 浏览器 | 第三方 Cookie | 说明 |
| --- | --- | --- |
| Chrome | 默认允许，用户可在设置中阻止，隐身模式默认阻止 | 无移除时间表；不再有全屏选择提示 |
| Safari | 默认阻止（ITP），并对跨站存储做分区 | 第三方 Cookie 基本不可用 |
| Firefox | 默认按顶层站点隔离（Total Cookie Protection），不是完全阻止 | 同一个第三方在不同顶层站点下看到不同 Cookie |

结论很明确：**不能假设任何浏览器都有可用的第三方 Cookie**。需要跨站状态时，优先用第一方 Cookie + 服务端会话、OAuth 重定向、CHIPS 分区 Cookie，或者干脆把嵌入内容做成独立的一方页面。

这里要谨慎的两点：Google 的政策已经反复过一次，未来仍可能变；而“Chrome 默认允许”不等于“多数用户实际可用”——隐私插件、企业策略、隐身模式都会让第三方 Cookie 消失。

### 6.5 Cookie 前缀：`__Secure-` 与 `__Host-`

| 前缀 | 强制要求 | 防御的问题 |
| --- | --- | --- |
| `__Secure-` | 必须带 `Secure`，且来自安全源 | 防止明文通道覆盖安全 Cookie |
| `__Host-` | 必须带 `Secure`、`Path=/`、且**不能有 `Domain`** | 防止子域伪造/覆盖父域 Cookie |

`__Host-` 的约束最严格：它只能是 host-only，不能共享给子域。用 `__Host-session=` 存放会话 ID，可以挡住“子域被攻陷后给父域种 Cookie”的一大类攻击。代价是如果你有多个子域需要共享登录态，就不能用它，只能退到 `__Secure-` 加严格的子域治理。

### 6.6 大小限制与请求头膨胀

RFC 6265 §6.1 要求实现至少支持：单条 Cookie 4096 字节（name + value + 属性）、每域 50 条、总共 3000 条。Chrome 实际每域上限约 180 条，单条仍是 4 KB 左右。

超限的后果不是“静默丢弃”这么简单：

- 请求头超过服务器缓冲（Nginx 默认 8 KB/行）会返回 400 或 431；
- 每个请求都带全部匹配 Cookie，包括静态资源请求，移动网络下 RTT 成本明显；
- HTTP/2 的 HPACK 能压缩重复头，但首次请求仍要传全量。

治理手段：静态资源放独立域名（cookieless domain，但要权衡连接复用——HTTP/2 的连接合并要求同 IP 且证书覆盖这些域名，拆成独立域后可能多一次握手）；把大对象放服务端，Cookie 只存 ID；定期清理旧域遗留 Cookie；监控 `Cookie` 请求头大小。

### 6.7 Cookie 与 CDN 缓存

`Set-Cookie` 不参与缓存键，这是很多事故的根源：

- 源站返回 `Cache-Control: public, max-age=600` 且带 `Set-Cookie: session=...`，CDN 可能把“包含 A 用户 Set-Cookie 的响应”缓存下来发给 B 用户，造成会话串号或 CSRF token 泄露；
- 反过来，`Vary: Cookie` 会让缓存按整个 Cookie 头分桶，等于禁用共享缓存。

正确做法：

1. 含 `Set-Cookie` 的响应默认不缓存，或由 CDN 在边缘剥离 `Set-Cookie` 后再缓存公共部分；
2. 认证相关响应统一 `Cache-Control: private`，只允许浏览器缓存；
3. 不要把 `Vary: Cookie` 当解决方案，它是“用命中率换正确性”的粗暴手段。

### 6.8 Session 与 JWT 的取舍

| 维度 | 服务端 Session | JWT / Token |
| --- | --- | --- |
| 传输 | Cookie 自动携带 | `Authorization: Bearer` 或 Cookie |
| 存储 | 服务端（Redis/DB） | 客户端（Cookie、内存、localStorage） |
| 撤销 | 删除即失效 | 需黑名单/短过期+刷新令牌 |
| 横向扩展 | 需要共享存储或粘性会话 | 无状态，天然易扩展 |
| 体积 | Cookie 只存 ID，很小 | Token 可达数 KB，注意头部膨胀 |
| CSRF | Cookie 自动携带，需 SameSite/CSRF token | 放 Authorization 头可规避 CSRF，但需防 XSS |
| XSS | HttpOnly 可防读取 | localStorage 可被 JS 读取 |

选型不是“谁更先进”，而是“谁能接受什么代价”：需要即时踢人、权限频繁变更，用服务端 Session；跨域、多端、服务间调用多，用短期 JWT + 刷新令牌，并接受“撤销有延迟”。

### 6.9 Cookie 的替代与边界

- `Authorization: Bearer`：不自动携带，天然免 CSRF，但需要 JS 管理，XSS 下更危险；
- Web Storage（localStorage/sessionStorage）：仅 JS 可读，XSS 直接失守，且不自动发送；
- 内存变量：刷新即失，适合短期 access token；
- IndexedDB：容量大，适合离线数据，不适合作为凭证唯一存储。

没有一种客户端存储能同时满足“防 XSS、防 CSRF、可跨域、可撤销”。工程上的常见组合是：HttpOnly + Secure + SameSite=Lax 的短期会话 Cookie，配合 CSRF token 与严格的 CSP。

---

## 7. 认证与状态：无状态协议上的会话

**结论**：HTTP 本身无状态，所谓“登录态”是应用在无状态协议上搭出来的一层约定。理解这一点，才能解释为什么“Cookie 删了但服务端会话还在”“CDN 缓存了带用户信息的页面”这类问题。

### 7.1 Basic 与 Bearer

```http
GET /admin HTTP/1.1
Authorization: Basic dXNlcjpwYXNz
```

Basic（RFC 7617）是 `base64(username:password)`，**不是加密**，必须配 TLS。401 响应要带：

```http
HTTP/2 401
WWW-Authenticate: Basic realm="Fake Realm", charset="UTF-8"
```

真实抓包（httpbin，2026-11-30 16:54 CST）：

```console
$ curl -s -D - -o /dev/null https://httpbin.org/basic-auth/user/passwd
HTTP/2 401
content-length: 0
www-authenticate: Basic realm="Fake Realm"
```

Bearer（RFC 6750）用于 token：

```http
HTTP/2 401
WWW-Authenticate: Bearer realm="api", error="invalid_token",
                  error_description="The access token expired"
```

`error` 取值有 `invalid_request`、`invalid_token`、`insufficient_scope`，客户端可以据此决定“刷新 token”还是“重新授权”。

### 7.2 401 的完整流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 资源服务器
    participant A as 授权服务器
    C->>S: 请求受保护资源
    S-->>C: 401 + WWW-Authenticate
    C->>A: 用 refresh token 或密码换 access token
    A-->>C: access token
    C->>S: 带 Authorization 重试
    S-->>C: 200
```

关键点：401 是“挑战—响应”模型的一部分，`WWW-Authenticate` 告诉客户端“用什么方案、哪个 realm”。没有这个头，客户端不知道该怎么认证，只能把 401 当成普通错误。

### 7.3 无状态本质与会话恢复

服务端要“记住”用户，只有三条路：

1. **客户端保存全部状态**（JWT）：服务端验签即可，代价是无法即时撤销；
2. **客户端保存 ID，服务端保存状态**（Session）：需要共享存储（Redis）或粘性会话；
3. **两者混合**：短期 JWT + 服务端刷新令牌，兼顾扩展性与可控性。

粘性会话的坑：扩容或实例故障时会话丢失，灰度时新旧实例也不共享。生产上要么共享存储，要么无状态 token，不要依赖单机内存 Session。

### 7.4 认证响应的缓存规则

RFC 9111 §3.5 规定：**共享缓存不得复用对带 `Authorization` 请求的响应**，除非响应里有允许共享缓存的指令——该节明确列出 `must-revalidate`、`public`、`s-maxage` 三个。浏览器这类私有缓存可以存，但通常也应加 `private`，避免中间代理缓存。

实践模板：

```http
Cache-Control: private, no-cache
Vary: Authorization
```

`Vary: Authorization` 不是标准要求，但在多层网关里能防止“不同 token 共用一份缓存”。更稳妥的是直接 `private, no-store`（敏感接口）或 `private, no-cache`（允许 304）。

退出登录时，除了删除 Cookie（`Max-Age=0`），还应：

- 服务端销毁会话或把 token 加入黑名单；
- 返回 `Clear-Site-Data: "cache", "cookies", "storage"` 清理浏览器侧数据；
- 注意 BFCache 可能恢复旧页面，前端在 `pageshow` 时校验登录态。

---

## 8. 边界与故障：缓存污染、431 与 BREACH

**结论**：HTTP 层的故障大多不是“协议不会用”，而是“多个缓存层对同一份头部的理解不一致”。排查时先确定“谁缓存了它”，再确定“它按什么键缓存”。

### 8.1 缓存污染的三种典型

| 类型 | 触发条件 | 现象 | 修复 |
| --- | --- | --- | --- |
| 未键控头注入 | 源站回显 `X-Forwarded-Host`、`X-Original-URL`，CDN 不计入键 | 全站跳转到恶意域 | 不回显；把影响响应的头加入缓存键 |
| Vary 缺失 | 按 `Accept-Language` 返回不同语言但没写 Vary | 中文用户看到英文页 | 补 `Vary`；或按路径分语言 |
| 缓存欺骗 | 动态路由被当作静态资源缓存 | 匿名用户拿到他人页面 | 静态/动态路径隔离；校验扩展名与实际内容 |

排查缓存污染的标准动作：用两个不同的请求头各发一次，看响应是否相同；看 CDN 的缓存键配置；在响应里加 `Cache-Status` 观察命中层级。

### 8.2 304 之后实体头丢失

一个常见 bug：源站只在 200 里设置 `Cache-Control`，304 分支直接 `return 304`，没带 `ETag`/`Cache-Control`。缓存收到 304 后没有新头部可合并，继续用旧的新鲜度，于是“改了配置但缓存时间没变”。

修复原则：**304 必须回带所有会影响缓存决策的头**，包括 `ETag`、`Cache-Control`、`Vary`、`Expires`、`Date`、`Content-Location`。很多框架的 `notModified()` 只自动带 ETag，需要手动补 Cache-Control。

### 8.3 ETag 集群不一致

前面提到过 Nginx 用 `mtime + size` 生成 ETag。多实例部署时：

- 文件内容相同、mtime 不同 → ETag 不同 → 客户端每次校验都 200，缓存形同虚设；
- 更糟的是内容不同、mtime + size 恰好相同 → ETag 相同 → 客户端拿到 304，继续用旧内容。

解决：构建产物用内容哈希命名并生成稳定 ETag；或者关闭 ETag，只用 `Last-Modified` 并保证发布时间统一；或者在 CDN 层统一重写 ETag。

### 8.4 Cookie 过大导致 431

症状：部分用户登录后所有请求 400/431，清 Cookie 就好。原因通常是：

- 同一域下积累了历史 Cookie（旧系统、埋点、A/B 测试）；
- 单个 Cookie 超过 4 KB 被截断或拒绝；
- 请求头总大小超过 Nginx `large_client_header_buffers`。

排查：DevTools → Application → Cookies 按 Size 排序；`curl -v` 看实际 `Cookie` 头长度；检查是否有多个 Path/Domain 变体重复。治理：静态资源独立域名并评估连接复用代价、清理旧 Cookie、把大对象移到服务端。

### 8.5 SameSite 导致跨站登录失效

典型场景：OAuth 回调、支付回跳、iframe 嵌入。

- 如果回调是跨站 **POST**，`SameSite=Lax` 不发送 Cookie，服务端认为未登录；
- 如果嵌入在 iframe 里，`Lax`/`Strict` 都不发送，必须 `SameSite=None; Secure`；
- 如果用了 `Strict`，用户从外部链接第一次进入时是“未登录”状态。

修复顺序：优先把回调改成顶层 GET 重定向（符合 Lax）；确实需要跨站子请求时用 `None; Secure`；再不行用 CHIPS 分区 Cookie 或服务端一次性 code 换票。

### 8.6 压缩与 BREACH

BREACH 的前提是三个条件同时成立：HTTP 压缩开启、响应含秘密、响应含攻击者可控输入。攻击者通过比较不同输入下密文长度，逐字节恢复 secret。

防御：

- 对含 CSRF token、会话信息的响应禁用压缩，或用 `no-transform` 阻止中间代理压缩；
- 每次响应随机化 token（masking），把秘密放在独立响应或独立压缩上下文，让长度变化不可推断；
- 限制请求频率，增加攻击成本。

注意：这不是“不要用 gzip”的理由，而是“不要把秘密和用户输入放进同一个压缩响应”的理由。

### 8.7 排查手册

| 症状 | 第一条命令 | 看什么 |
| --- | --- | --- |
| 改了 JS 用户还是旧版 | `curl -sI https://site/app.js` | `Cache-Control`、`ETag`、`Age`、`cf-cache-status` |
| 登录后仍 401 | DevTools → Network → 请求头 | 有没有 `Cookie`；`SameSite` 是否阻止 |
| 页面串语言 | `curl -sI -H 'Accept-Language: en' URL` | `Vary` 是否包含 `Accept-Language` |
| 304 不生效 | `curl -sI -H 'If-None-Match: "..."' URL` | 返回 200 还是 304；ETag 是否一致 |
| 502/504 | 查网关 access log 与上游日志 | upstream 状态、耗时、连接池 |
| 431/400 | `curl -v` 看请求头大小 | `Cookie` 总长度、单条大小 |
| 跨站 iframe 登录失败 | DevTools → Application → Cookies | `SameSite=None`、`Secure`、`Partitioned` |

---

## 9. 工程实践：一套可复用的头部模板

把前面的结论落成一张“发布前检查表”：

1. **HTML 入口**：`Cache-Control: no-cache`，带 ETag；不要给 HTML 长 `max-age`，否则发版后用户拿不到新资源引用。
2. **静态资源**：文件名带内容哈希，`max-age=31536000, immutable`；不要对无哈希文件用 `immutable`。
3. **API**：
   - 公开只读：`public, s-maxage=60, stale-while-revalidate=30`；
   - 登录后：`private, no-cache`；
   - 敏感：`no-store`。
4. **重定向**：临时用 302/307，永久用 301/308 并配短 `max-age` 留回滚余地。
5. **错误页**：404 可短缓存，5xx 不要缓存（默认也不缓存）。
6. **Cookie**：`Secure; HttpOnly; SameSite=Lax; Path=/`；跨站场景才用 `None`，并加 `Partitioned`。
7. **压缩**：静态预压缩 br + gzip，动态 zstd/gzip；含秘密的响应不压缩。
8. **验证器**：静态资源用内容哈希 ETag；动态接口用版本号或内容哈希；多实例保证一致。
9. **CDN**：确认缓存键覆盖 query 与 Vary；含 `Set-Cookie` 的响应不进共享缓存；上线前用 `curl -I` 与 `Cache-Status` 验证。

---

## 10. 高频追问集

**Q1：强缓存和协商缓存有什么区别？**

强缓存是“新鲜期内直接用本地副本，不发请求”，由 `max-age`/`s-maxage`/`Expires` 控制；协商缓存是“过期后带验证器问源站，没变就 304 复用 body”，由 `ETag`/`Last-Modified` 控制。强缓存省掉一次 RTT，协商缓存保证内容不过期。实践中两者配合：静态资源长强缓存 + 哈希文件名，HTML 用 `no-cache` 走协商。

**Q2：301 和 302 对 POST 有什么影响？**

历史上浏览器会把 301/302 的 POST 改成 GET 并丢弃 body，RFC 9110 承认了这种改写。要“明确改成 GET”用 303，要“明确保留方法和 body”用 307（临时）或 308（永久）。所以表单提交后跳结果页用 303，API 临时迁移用 307。

**Q3：`no-cache` 和 `no-store` 到底差在哪？**

`no-cache` 允许存储，但每次复用前必须校验；`no-store` 禁止任何缓存存储。前者用于“想省流量但要最新”，后者用于“不能被任何中间层留下”。另外 `no-store` 在 Chrome 2025 年后不再阻止 BFCache，所以敏感页面还要在 `pageshow` 里校验。

**Q4：为什么改了 JS，用户还是旧版本？**

按可能性排序：HTML 被缓存导致引用旧文件名；JS 文件名没变且被强缓存；CDN 边缘未刷新；Service Worker 返回了旧缓存；用户从 BFCache 恢复。排查用 `curl -I` 看 `Age`/`ETag`，DevTools 看 Size 列是 `disk cache` 还是 304，再查 CDN 刷新记录。根治是哈希文件名 + HTML `no-cache`。

**Q5：`SameSite=None` 为什么必须配 `Secure`？**

因为 `None` 允许跨站发送，如果不要求安全通道，网络中间人就能给任意站点种下跨站 Cookie，等于绕过了同源边界。Chrome 与 Firefox（131 起）会拒绝不带 `Secure` 的 `SameSite=None`，表现为“Set-Cookie 发了但没存上”；Safari 不强制，但不能依赖。

**Q6：304 没有 body，缓存怎么知道内容没变？**

304 是对条件请求的响应，语义就是“你手里的副本仍然有效”。缓存用 304 里的 `ETag`、`Cache-Control`、`Vary` 等头更新元数据，body 继续用本地副本。所以 304 必须回带这些头，否则缓存的新鲜度不会更新。

**Q7：强 ETag 和弱 ETag 有什么区别？**

强 ETag 表示字节级完全一致，可用于 `If-Match` 做并发控制；弱 ETag（`W/` 前缀）表示语义等价但字节可能不同（比如经过压缩转换），只能用于 `If-None-Match` 的弱比较，不能用于 `If-Match`。CDN 压缩后的资源常用弱 ETag。

**Q8：为什么 `Vary: *` 等于不可缓存？**

`Vary: *` 表示“任何请求头都可能影响响应”，缓存无法判断两个请求能否复用同一副本，只能每次都回源。同理，`Vary: Cookie` 或 `Vary: User-Agent` 会让副本数量爆炸，命中率趋近于零。

**Q9：502、503、504 怎么区分？**

502 是网关收到上游的无效响应或连接异常；503 是服务主动表示“暂时不可用”（过载、维护、限流），应带 `Retry-After`；504 是网关等上游超时。502/504 查上游进程与耗时，503 查限流与发布摘流。

**Q10：Cookie 和 JWT 怎么选？**

需要即时撤销、权限频繁变更、单体或共享会话存储，选服务端 Session；跨域、多端、服务间调用多，选短期 JWT + 刷新令牌。不要把长期 JWT 放 localStorage，也不要把 Session ID 放 URL。两者都可以放在 HttpOnly Cookie 里，区别在状态存在哪。

**Q11：为什么后端设了 `no-store`，前端还是命中缓存？**

可能命中的不是 HTTP 缓存：Service Worker、BFCache、CDN 覆盖规则、或者前端框架自己的内存缓存。先用 DevTools 看 Size 列与 `from ServiceWorker` 标记，再看 CDN 的 `Cache-Status`，最后确认响应头是否真的到达浏览器（有些网关会重写）。

**Q12：401 和 403 的区别是什么？**

401 是“你没有有效身份”，必须带 `WWW-Authenticate`，客户端应重新认证；403 是“身份有效但无权”，重新认证没用。把 token 过期返回 403 会让前端无法正确刷新 token，是常见的 API 设计错误。

---

## 11. 参考资料

RFC：

- RFC 9110: HTTP Semantics — https://www.rfc-editor.org/rfc/rfc9110
- RFC 9111: HTTP Caching — https://www.rfc-editor.org/rfc/rfc9111
- RFC 9112: HTTP/1.1 — https://www.rfc-editor.org/rfc/rfc9112
- RFC 9113: HTTP/2 — https://www.rfc-editor.org/rfc/rfc9113
- RFC 9114: HTTP/3 — https://www.rfc-editor.org/rfc/rfc9114
- RFC 5861: `stale-while-revalidate` / `stale-if-error` — https://www.rfc-editor.org/rfc/rfc5861
- RFC 8246: `immutable` — https://www.rfc-editor.org/rfc/rfc8246
- RFC 9211: `Cache-Status` — https://www.rfc-editor.org/rfc/rfc9211
- RFC 6265: HTTP State Management Mechanism — https://www.rfc-editor.org/rfc/rfc6265
- draft-ietf-httpbis-rfc6265bis-22（2025-12-01，RFC Editor 队列）— https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/
- RFC 6750: Bearer Token — https://www.rfc-editor.org/rfc/rfc6750
- RFC 7617: Basic Authentication — https://www.rfc-editor.org/rfc/rfc7617
- RFC 8297: 103 Early Hints — https://www.rfc-editor.org/rfc/rfc8297
- RFC 8878: Zstandard — https://www.rfc-editor.org/rfc/rfc8878
- RFC 9659: zstd Content-Encoding — https://www.rfc-editor.org/rfc/rfc9659
- RFC 5789: PATCH — https://www.rfc-editor.org/rfc/rfc5789
- RFC 7538: 308 Permanent Redirect — https://www.rfc-editor.org/rfc/rfc7538
- RFC 9530: Digest Fields — https://www.rfc-editor.org/rfc/rfc9530

MDN 与工程文档：

- MDN: HTTP caching — https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching
- MDN: `Cache-Control` — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control
- MDN: `Set-Cookie` — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie
- MDN: `Vary` — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Vary
- web.dev: Back/forward cache — https://web.dev/articles/bfcache
- Chrome: bfcache for `Cache-Control: no-store` — https://developer.chrome.com/docs/web-platform/bfcache-ccns
- Chrome Privacy Sandbox 2025-10 更新 — https://privacysandbox.com/news/update-on-plans-for-privacy-sandbox-technologies/
- IETF HTTP WG（6265bis 状态）— https://datatracker.ietf.org/wg/httpbis/documents/

---

## 12. 附：一页速记

- **报文**：起始行 + 头 + 空行 + body；定界靠 `Content-Length` 或 `Transfer-Encoding: chunked`，两者同时出现应拒绝并关闭连接；HTTP/2 用帧长定界。
- **方法**：GET/HEAD/OPTIONS/TRACE 安全；GET/HEAD/PUT/DELETE/OPTIONS/TRACE 幂等；POST/PATCH 不幂等，重试要幂等键。
- **条件请求**：`If-None-Match` → 304（弱比较）；`If-Match` → 412（强比较）。
- **跳转**：301 永久但可能改 POST 为 GET；302 临时、同样可能改写；303 明确改 GET；307 保留方法；308 永久且保留方法。
- **缓存**：新鲜度 = `s-maxage` > `max-age` > `Expires - Date`；年龄 = `max(Date 差, Age)` + 本地停留时间；`no-cache` 可存必校验，`no-store` 不可存。
- **验证器**：ETag 优先于 Last-Modified；强 ETag 用于 `If-Match`，弱 ETag 只能弱比较；304 必须回带 ETag/Cache-Control/Vary。
- **Vary**：缓存次级键；漏写会串变体，`Vary: *` 等于不可缓存，`Vary: Cookie` 等于禁用共享缓存。
- **Cookie**：`Max-Age` 优先于 `Expires`；`Domain` 省略即 host-only；`Path` 不是安全边界；`SameSite` 在 Chrome/Edge 默认 Lax（Firefox/Safari 未采用），`None` 必须 `Secure`（Safari 不强制）；`__Host-` 要求 Secure + Path=/ + 无 Domain。
- **第三方 Cookie 2026**：Chrome 默认允许、无移除时间表，Safari 默认阻止，Firefox 按顶层站点隔离；跨站方案优先 CHIPS / 第一方会话。
- **认证**：401 带 `WWW-Authenticate` 表示“缺有效凭证”，403 表示“无权”；认证响应用 `private`，共享缓存默认不复用带 `Authorization` 的响应。
