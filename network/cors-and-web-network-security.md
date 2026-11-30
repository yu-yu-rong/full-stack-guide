# 同源策略、CORS 与常见网络攻击

> 一句话概括：同源策略是浏览器划的一条「谁能读谁」的线，CORS 是这条线上唯一被标准化的「申请通道」，而 CSRF、XSS、点击劫持、SSRF 这些攻击恰恰都长在这条线的缝隙里——本文把「线画在哪、通道怎么开、缝隙怎么补」讲到能直接落配置。

预计阅读时间：大约 90 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

**版本基线**：本文以 **Fetch Living Standard**（CORS 协议的定义处）、**RFC 9110**（HTTP 语义）、**RFC 6265bis**（Cookie 草案，仍是 Internet-Draft）为规范基线，浏览器行为以 **2026 年 11 月的 Chrome / Firefox / Safari 稳定版**为准。浏览器安全策略是过去五年变动最频繁的领域之一，文中涉及具体版本的数字都标了出处，落地前请再用 MDN 与 caniuse 复核一遍。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.4、2.1~2.4、4.1~4.2、9 | 同源怎么算、简单请求与预检的区别、SameSite 三个值、面试怎么答 |
| 中级（1~3 年） | 全部，重点 2.5~2.8、4.3~4.6、5、8.2 | 预检逐头、credentials 三条约束、CSRF 防御组合、安全响应头清单 |
| 高级（3 年+） | 2.8、3、5.6、6、7、8.1 | 配置错误全景、ORB/COOP/COEP、DNS 重绑定、SSRF 与请求走私 |
| 选型/资深 | 2.7、3.4~3.5、8.3~8.6 | CORS 该在哪一层解决、SameSite 与 token 的取舍、WAF 与零信任边界 |

目录：

1. 同源策略：边界到底画在哪
2. CORS：浏览器放行跨源读取的唯一标准通道
3. 跨源隔离与浏览器的新边界
4. 凭证与 CSRF：Cookie 自动携带的代价
5. 前端与网络交界的攻击
6. 传输层与基础设施攻击
7. 服务端网络攻击
8. 纵深防御与选型
9. 高频追问集
10. 参考资料
11. 附：一页速记

---

## 1. 同源策略：边界到底画在哪

### 1.1 同源的精确定义

**结论**：两个 URL 同源，当且仅当 **scheme、host、port 三元组完全相同**。三者任一不同就是跨源，没有「差不多同源」这种状态。

| 对比 | 是否同源 | 原因 |
| --- | --- | --- |
| `https://example.com/a` vs `https://example.com/b` | 同源 | 路径不参与判定 |
| `https://example.com` vs `https://example.com:443` | 同源 | 默认端口会被规范化 |
| `http://example.com` vs `https://example.com` | **跨源** | scheme 不同 |
| `https://example.com` vs `https://api.example.com` | **跨源** | host 不同，子域也算不同 |
| `https://example.com` vs `https://example.com:8443` | **跨源** | 端口不同 |
| `https://EXAMPLE.com` vs `https://example.com` | 同源 | host 大小写不敏感，比较前统一小写 |

几个容易被忽略的细节：

- **默认端口规范化**在解析阶段完成：`https://a.com` 实际端口是 443，写不写都一样；但 `https://a.com:443` 与 `http://a.com:80` 依然是跨源，因为 scheme 不同。
- **IDN 会先转 punycode** 再比较，`https://例子.中国` 与 `https://xn--fsqu00a.xn--fiqs8s` 同源。
- **不透明源（opaque origin）** 序列化后是字符串 `null`：`sandbox` iframe 不加 `allow-same-origin`、`data:` URL、Chrome 下的 `file:` 页面都属于这一类。`null` 与任何源都不同源，包括另一个 `null`。
- `about:blank` 与 `blob:` 继承创建者的源（`blob:https://a.com/uuid` 的源就是 `https://a.com`），这是很多「沙箱逃逸」类问题的根源。

**边界与代价**：同源判定只看 URL 字面，**不看 IP**。这正是 DNS 重绑定能成立的原因（见 5.6）：域名不变、解析结果从攻击者 IP 换成 `127.0.0.1`，浏览器仍认为是同一个源。

**追问：`http://localhost:3000` 和 `http://127.0.0.1:3000` 同源吗？** 不同源——host 字符串不同。本地开发时前端写 `localhost`、后端 CORS 白名单写 `127.0.0.1`，就是最常见的「本地能跑、联调 401」来源之一。

### 1.2 同源与同站：两个粒度

**结论**：**源（origin）** 是最细粒度，用于 JS 权限、DOM 访问、存储隔离、CORS；**站（site）** 是较粗粒度，用于 Cookie 的 `SameSite`、第三方 Cookie 判定、CHIPS 分区键。站 = scheme + **eTLD+1**（可注册域名），端口不参与。

| 概念 | 组成 | 端口 | 子域 | 典型用途 |
| --- | --- | --- | --- | --- |
| 源 origin | scheme + host + port | 参与 | 不合并 | 同源策略、CORS、`localStorage`、`document.cookie` 可见性 |
| 站 site | scheme + eTLD+1 | **不参与** | **合并** | `SameSite`、第三方 Cookie、CHIPS 分区、存储分区 |

```text
https://app.example.com:8443   ─┐
https://admin.example.com      ─┼─ 互不同源，但同站（example.com）
https://example.com:443        ─┘

http://example.com   vs  https://example.com
  → 跨源，且按 schemeful same-site 也算跨站
```

要点：

- eTLD+1 依赖 **Public Suffix List**。`https://a.github.io` 与 `https://b.github.io` 是**跨站**，因为 `github.io` 在 PSL 里是公共后缀；`https://a.example.co.uk` 的 eTLD+1 是 `example.co.uk` 而不是 `co.uk`。
- **schemeful same-site**：Chrome/Edge 与 Firefox 已把 `http` 与 `https` 视为不同站，所以「HTTP 页面打 HTTPS API」在 `SameSite=Lax` 下也算跨站。老资料里「同站不看 scheme」的说法已过时。
- Cookie 的 `Domain` 属性与「同站」是两套体系：`Domain=.example.com` 决定 Cookie 能发给哪些 host，`SameSite` 决定跨站请求带不带，二者正交。

**追问：为什么 SameSite 用「站」而不是「源」？** 期望答案：如果按源判定，`a.example.com` 与 `b.example.com` 之间的正常跳转都会丢 Cookie，几乎不可用；按站判定才能在安全与可用之间取平衡。代价是同站子域被攻陷（或被第三方托管）后，SameSite 挡不住。

### 1.3 同源策略保护什么、不保护什么

**结论**：同源策略约束的是**「读取」**，不是「发送」。它管三件事：跨源窗口的 DOM 读取、跨源网络响应的读取、按源隔离的存储；它**不管**请求能不能发出去、Cookie 会不会被带上、资源能不能被嵌入。

| 行为 | 同源策略是否阻止 | 说明 |
| --- | --- | --- |
| 读取跨源 iframe/window 的 DOM | **阻止** | 只能拿到极少数属性（如 `window.length`、`location` 的写权限），其余抛 `SecurityError` |
| 读取 `fetch`/XHR 的跨源响应体 | **阻止** | 需要 CORS 放行；预检失败时请求根本不发 |
| 读取跨源 `<img>`/`<video>` 的像素 | **阻止** | canvas 被「污染」（tainted），`getImageData` 抛异常 |
| 向跨源发请求（表单、`<img>`、`<script>`、简单 `fetch`） | **不阻止** | 请求照发，只是响应读不到 |
| 跨源请求携带目标站 Cookie | **不阻止** | Cookie 按 host/domain/path/SameSite 判定，与同源无关 |
| 嵌入跨源 iframe、脚本、样式、图片 | **不阻止** | 这是 Web 的组装模型；限制由 CSP/CORP/XFO 另行施加 |
| 按源隔离 `localStorage`/IndexedDB/Cache | **阻止跨源访问** | 同源内共享；分区机制另见 CHIPS |
| DNS 解析、TCP 连接、服务端到服务端调用 | **完全无关** | 同源策略只存在于浏览器 |

这张表解释了两个最常见的误解：

1. **「跨源请求发不出去」是错的**。CSRF 的前提恰恰是「请求能发出去，且自动带 Cookie」。CORS 失败只发生在「读响应」这一步。
2. **「同源策略保护了接口」是错的**。用 `curl` 直接请求，服务端照样返回数据——同源策略保护的是「别的站点里的 JS 读不到你的响应」，不是「别人拿不到你的数据」；接口鉴权必须自己做。

**边界与代价**：同源策略不防侧信道。响应体读不到，但**耗时、尺寸、缓存命中、连接数**都能被跨源观测，这类问题统称 XS-Leaks，需要 `Cross-Origin-Opener-Policy`、`COOP`、缓存分区、`no-store` 等额外手段（见第 3 章）。

### 1.4 跨源嵌入与跨源读取

**结论**：浏览器把跨源交互分成两种模式——**嵌入（embed）** 与 **读取（read）**。嵌入是被允许的，读取默认被禁止；CORS、CORP、ORB 都是在「读取」这一侧加条件。

| 模式 | 例子 | 默认 | 放行机制 |
| --- | --- | --- | --- |
| 跨源嵌入 | `<img>`、`<script>`、`<link rel=stylesheet>`、`<iframe>`、`<video>` | 允许 | CSP 可收紧；CORP 可拒绝被嵌入 |
| 跨源读取（CORS 模式） | `fetch(url, {mode:'cors'})`、XHR | 禁止 | 服务端返回匹配的 `Access-Control-Allow-*` |
| 跨源读取（no-cors 模式） | `fetch(url, {mode:'no-cors'})`、`<img>` 加载后的 `naturalWidth` | 只能拿到 opaque 响应 | 永远读不到响应体；ORB 还会主动拦截敏感类型 |
| 跨源窗口访问 | `iframe.contentWindow.document` | 禁止 | `postMessage` 或改成同源 |
| 跨源存储访问 | 读写对方的 `localStorage` | 禁止 | 无合法通道；只能服务端中转 |

```js
// 嵌入可以，读取不行：图片能显示，但画到 canvas 后就「污染」了
const img = new Image();
img.src = 'https://cdn.other.example/private.png';
img.onload = () => {
  const ctx = canvas.getContext('2d');
  ctx.drawImage(img, 0, 0);
  ctx.getImageData(0, 0, 1, 1); // SecurityError: tainted canvas
};
```

**边界与代价**：`no-cors` 是很多「看起来能用」的跨源请求的来源——它能发出去、能触发副作用，但响应是 opaque 的（`status` 为 0、`body` 为空）。用它做「心跳」或「日志上报」没问题，用它做业务数据读取一定失败。

### 1.5 `document.domain` 的废弃

**结论**：`document.domain` 的 setter 是历史上唯一的「同源放宽」后门：把 `a.example.com` 与 `b.example.com` 都设成 `example.com` 后，两者互相可读 DOM。它已被标记废弃，且在新模式下**直接失效**。

**机制**：

- 两个页面都设为共同父域后，同源判定用「放宽后的域」比较，端口约束被抹平（置 `null`）。
- 现代浏览器把「源」与「agent cluster」绑定。页面进入 origin-keyed agent cluster（`Origin-Agent-Cluster: ?1`）或跨源隔离（`COOP: same-origin` + `COEP: require-corp`）后，**`document.domain = ...` 变成 no-op**。
- Chrome 自 115 起把 setter **渐进改为 immutable**：赋值不抛异常，只是不再生效（并非仅警告）。确需旧行为的站点可让相关文档全下发 `Origin-Agent-Cluster: ?0`，或用企业策略 `OriginAgentClusterDefaultEnabled=false`（以官方博客为准）。Firefox 与 Safari 同样标注为废弃，版本以 MDN 兼容表为准。

```js
// 旧世界：两个子域互相「认亲」
document.domain = 'example.com';           // 已废弃，且在新模式下无效
// 新世界：显式消息传递，或干脆让两个页面同源
otherWindow.postMessage({ type: 'PING' }, 'https://b.example.com');
```

**边界与代价**：设 `document.domain` 会削弱隔离——同站任意子域都能读你的 DOM，这正是废弃它的原因。替代按优先级：**同源部署** > `postMessage` > 共享父域的 CORS + `credentials: 'include'`。

**追问：`document.domain = document.domain` 有意义吗？** 在 Chrome 115+ 是 no-op（setter 已 immutable）；旧实现里它**不是** no-op——会把源端口置为 `null` 进入「放宽模式」，反让没做同样赋值的同源页面变成跨源。见到这行可直接判定为历史遗留。

---

## 2. CORS：浏览器放行跨源读取的唯一标准通道

### 2.1 先纠正最大的误区

**结论**：CORS 不是「服务端授权某个站点访问」，而是**浏览器核对服务端是否声明「允许这个源读取」**：简单请求发出后核对响应头，非简单请求先预检、通过后才发真实请求。它约束的是浏览器里的读取行为，对 `curl`、Postman、服务端之间的 HTTP 调用**完全没有约束力**。

**机制**：

```bash
# 服务端视角：不带 Origin 也照样返回 200 和完整数据
curl -s -D - -o /dev/null https://api.example.com/orders
# HTTP/1.1 200 OK
# Content-Type: application/json
# {"orders":[...]}  ← 数据在这儿，CORS 一个字都没提

# 带一个恶意 Origin，服务端如果不做校验，依然 200
curl -s -D - -o /dev/null https://api.example.com/orders \
  -H 'Origin: https://evil.example'
# HTTP/1.1 200 OK
# 没有 Access-Control-Allow-Origin：浏览器会拦，curl 不会
```

**边界与代价**：所以「接口加了 CORS 就安全了」是错的：它只防「别的站点借用户浏览器偷读响应」，不防直连、爬虫与服务端调用；访问控制靠认证与授权（token、签名、mTLS）。

**追问：那为什么后端还要配 CORS？** 因为浏览器是唯一会「自动带 Cookie 又执行第三方 JS」的环境；不配，正常前端就读不到响应。CORS 是**可用性配置**，不是安全边界——这句话在面试里说出来，基本就区别于「背八股」的答案了。

### 2.2 简单请求与预检请求的判定

**结论**：跨源请求分两条路径。满足全部「简单请求」条件时直接发出，浏览器事后校验响应头；否则先发一个 `OPTIONS` 预检，通过了才发真实请求。

注意术语：Fetch 规范已不用 "simple request"，但社区与 MDN 仍沿用「简单请求」。判定条件如下：

| 维度 | 简单请求的要求 | 超出即触发预检 |
| --- | --- | --- |
| 方法 | `GET`、`HEAD`、`POST` | `PUT`、`DELETE`、`PATCH`、自定义方法 |
| 请求头 | 只能有 CORS 安全列表头：`Accept`、`Accept-Language`、`Content-Language`、`Content-Type`、`Range`（单区间） | `Authorization`、`X-Requested-With`、`X-CSRF-Token` 等 |
| `Content-Type` | 仅 `application/x-www-form-urlencoded`、`multipart/form-data`、`text/plain`（只校验 MIME essence，即 type/subtype；`charset`、`boundary` 等参数不参与判定） | `application/json`、`text/xml`、`application/graphql` |
| 其他 | 不使用 `ReadableStream`；XHR 未注册 `upload` 事件监听 | 任一不满足 |

```mermaid
flowchart TD
    A["发起跨源 fetch"] --> B{"方法是 GET HEAD POST"}
    B -- 否 --> P["先发 OPTIONS 预检"]
    B -- 是 --> C{"只带安全列表请求头"}
    C -- 否 --> P
    C -- 是 --> D{"Content-Type 是三种之一"}
    D -- 否 --> P
    D -- 是 --> S["直接发实际请求"]
    S --> E{"响应含匹配的 ACAO"}
    E -- 是 --> F["脚本可读响应"]
    E -- 否 --> G["浏览器拦截 脚本收到 TypeError"]
    P --> H{"预检响应放行"}
    H -- 是 --> S2["发实际请求"]
    H -- 否 --> G
```

**边界与代价**：这张图里最重要的分支是 `Content-Type: application/json` → 预检。它带来一个副作用友好的安全结论：**规范的 JSON API 天然对 CSRF 免疫**，因为跨站表单发不出 JSON 的 Content-Type（详见 4.6）。反过来，如果服务端「宽容」到 `text/plain` 也解析 JSON，这道天然防线就没了。

**实践**：排查 CORS 时先看 DevTools Network 里有没有那条 `OPTIONS`。**有预检且失败** → 查预检响应头；**没有预检但报 CORS** → 查实际响应的 `Access-Control-Allow-Origin` 与 `credentials` 设置。

### 2.3 预检的请求与响应头逐项

**机制**：预检是一次真实的 HTTP 请求，浏览器自动生成，页面 JS 无法干预其内容（除了它会如实反映即将发出的方法和头）。

```http
OPTIONS /api/orders HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: content-type,x-csrf-token
```

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, X-CSRF-Token
Access-Control-Allow-Credentials: true
Access-Control-Max-Age: 7200
Vary: Origin, Access-Control-Request-Method, Access-Control-Request-Headers
```

| 头 | 方向 | 作用 | 坑 |
| --- | --- | --- | --- |
| `Origin` | 请求 | 浏览器自动加，页面 JS 无法伪造或修改 | 服务端若「反射任意 Origin」等于关掉同源策略 |
| `Access-Control-Request-Method` | 预检请求 | 真实请求将使用的方法 | 服务端需在 `Allow-Methods` 中显式包含 |
| `Access-Control-Request-Headers` | 预检请求 | 真实请求将携带的非安全列表头，小写逗号分隔 | 大小写不敏感，但响应里常写成首字母大写 |
| `Access-Control-Allow-Origin` | 响应 | `*` 或**单个**源 | **不能写多个源**，逗号列表无效；带尾斜杠也无效 |
| `Access-Control-Allow-Methods` | 预检响应 | 允许的方法列表 | 漏 `OPTIONS` 本身通常无妨，但漏实际方法必挂 |
| `Access-Control-Allow-Headers` | 预检响应 | 允许的请求头 | 漏 `Authorization` 是 JWT 项目第一坑 |
| `Access-Control-Allow-Credentials` | 响应 | 是否允许带凭证 | 与 `*` 互斥，见 2.5 |
| `Access-Control-Max-Age` | 预检响应 | 预检结果缓存秒数 | 各浏览器有上限，见 2.6 |
| `Access-Control-Expose-Headers` | 真实响应 | 额外暴露给 JS 的响应头 | 默认只能读 7 个安全列表响应头，见下 |
| `Vary` | 响应 | 告诉缓存「响应随这些请求头变化」 | 动态 `ACAO` 不加 `Vary: Origin` 会串源 |

**默认可读的响应头**只有七个：`Cache-Control`、`Content-Language`、`Content-Length`、`Content-Type`、`Expires`、`Last-Modified`、`Pragma`。`X-Request-Id`、`Content-Disposition`、`ETag`、`X-Total-Count` 这些想给前端读，**必须**列进 `Access-Control-Expose-Headers`——这就是「配了 CORS 却读不到分页总数」的经典原因。

```bash
curl -i -X OPTIONS 'https://api.example.com/orders' \
  -H 'Origin: https://app.example.com' \
  -H 'Access-Control-Request-Method: PUT' \
  -H 'Access-Control-Request-Headers: content-type,x-csrf-token'
```

**边界与代价**：预检请求**不带 Cookie、不带客户端证书**（Fetch 规定其 credentials mode 为 `same-origin`）。所以任何「要求登录后才放行」的网关/中间件，如果对 `OPTIONS` 也做会话校验，会直接返回 401，预检全挂——这是 SPA 接企业网关时最高频的故障。

### 2.4 credentials 模式的三条硬约束

**结论**：一旦请求进入 credentials 模式（`fetch(url, { credentials: 'include' })` 或 `xhr.withCredentials = true`），服务端必须放弃所有通配符，且必须显式声明允许凭证。

**三条约束**：

1. `Access-Control-Allow-Origin` **必须是请求的精确源**，不能是 `*`；否则浏览器拦截，且响应里的 `Set-Cookie` 也不生效。
2. `Access-Control-Allow-Headers`、`Access-Control-Allow-Methods`、`Access-Control-Expose-Headers` **都不能是 `*`**，必须给显式列表。
3. 响应必须包含 `Access-Control-Allow-Credentials: true`；哪怕是一个「简单请求」的跨源 GET，缺这个头浏览器也会拒绝把响应交给 JS。

```js
// 前端：带上 Cookie 与 HTTP 认证信息
const res = await fetch('https://api.example.com/me', {
  credentials: 'include',          // 默认是 'same-origin'
  headers: { 'X-Request-Id': crypto.randomUUID() },
});
```

```http
# 正确：显式源 + 显式头 + 允许凭证
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
Access-Control-Expose-Headers: X-Request-Id, X-Total-Count
Vary: Origin

# 错误：浏览器直接拦，且 Set-Cookie 被丢弃
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
```

**边界与代价**：`credentials: 'include'` 还会受**第三方 Cookie 策略**约束：Safari 的 ITP、Firefox 的 Total Cookie Protection 默认阻止第三方 Cookie，Chrome 自 2025 年 4 月放弃淘汰第三方 Cookie 后标准模式仍允许，但隐身模式阻止。服务端配得再对，Cookie 也可能压根没发出去——这类问题要在 DevTools 的 Cookie 面板里看「是否被阻止」，而不是只看响应头。

**追问：为什么 `credentials` 下不允许 `*`？** 期望答案：`*` 的语义是「任何源都能读」，而带凭证意味着「以用户身份读」。两者组合等于让任意站点用用户身份读取私有数据，与同源策略的初衷直接冲突，所以规范从根上禁止。这是**规范级**的互斥，不是浏览器实现差异。

### 2.5 预检缓存与 `Vary: Origin`

**结论**：预检结果由浏览器缓存，键大致是「源 + URL + 方法 + 请求头集合 + credentials 模式」。缓存时长取 `Access-Control-Max-Age`，但各浏览器有自己的上限，写再大也没用。

| 浏览器 | `Access-Control-Max-Age` 上限 | 说明 |
| --- | --- | --- |
| Chrome / Chromium | **7200 秒（2 小时）** | Chromium 76 起从 600 秒提高到 7200 秒 |
| Firefox | **86400 秒（24 小时）** | MDN 明确给出 |
| Safari | 文档未明确公开上限 | 历史行为约 2 小时量级，按 2 小时设计最稳 |
| 缺省（未下发） | **5 秒** | 等于几乎不缓存 |

两个工程结论：

- **按 2 小时设计**：写 `86400` 在 Chrome 上只生效 2 小时，写 `7200` 在全平台行为一致。预检本身很便宜（一个 204），真正贵的是「每个请求都多一个 RTT」，2 小时缓存已足够。
- **权限变更后的滞后**：预检缓存期间，即使服务端撤掉了某个源的许可，浏览器仍会按旧结果放行最长 2 小时。所以 CORS 白名单不适合做「紧急封禁」手段，撤权要靠 token 失效或网关规则。

`Vary` 是另一半：

```http
# 动态回显 Origin 时，必须告诉缓存「这个响应因 Origin 而异」
Access-Control-Allow-Origin: https://app.example.com
Vary: Origin
```

漏掉 `Vary: Origin` 的后果非常严重：CDN 把给 `app.example.com` 的响应缓存下来，下一个 `evil.example.com` 的请求直接命中缓存，拿到 `ACAO: https://app.example.com`——浏览器比对不上，功能坏了；如果缓存的是 `ACAO: https://evil.example.com`，则是**真实的数据泄漏**。业界叫它「CORS 缓存投毒」。

**实践**：共享缓存场景（CDN、Nginx proxy_cache）下，`Vary` 至少写 `Origin`；预检响应再加 `Access-Control-Request-Method`、`Access-Control-Request-Headers`。更好的做法是**别缓存带 `ACAO` 的响应**（`Cache-Control: private` 或按 Origin 做缓存键）。

### 2.6 常见配置错误清单

| 错误 | 现象 | 根因 | 修法 |
| --- | --- | --- | --- |
| `ACAO: *` + `credentials` | 浏览器报 CORS 错，`Set-Cookie` 不生效 | 规范禁止 | 回显精确源 + `Allow-Credentials: true` + `Vary: Origin` |
| 反射任意 `Origin` | 功能正常，但任意站点可读 | 把 `Origin` 直接写回 | 白名单校验后再回显 |
| 多个源写进一个头 | 全部失败 | `ACAO` 只接受单值 | 按请求回显其一 |
| 缺 `Expose-Headers` | 前端读不到 `X-Total-Count` | 默认只暴露 7 个头 | 显式列出 |
| 网关吞 `OPTIONS` / 返回 405 | 预检失败，`PUT` 全挂 | 路由未注册 OPTIONS | 网关层直接短路 204，或放行到应用 |
| 鉴权中间件拦 `OPTIONS` | 预检 401 | 预检不带 Cookie | 对 `OPTIONS` 跳过会话校验 |
| 302 重定向 | `Redirect is not allowed for a preflight request` | 预检不跟随重定向 | 去掉尾斜杠/协议跳转，预检直达终点 |
| 只配 `ACAO` 不配 `ACAH` | 带 `Authorization` 就挂 | 预检头未放行 | 补 `Access-Control-Allow-Headers` |
| 开发用 Vite/Webpack proxy | 本地正常，生产挂 | 代理把跨源变成同源 | 生产环境真实联调一次 |
| 动态 `ACAO` 无 `Vary` | 偶发串源/串数据 | 缓存键不含 Origin | 加 `Vary: Origin` |

**边界与代价**：这些错误里有三条属于**安全漏洞**而非功能问题：反射任意 Origin、`Vary` 缺失、以及把 `ACAO` 配成 `null`。最后一条尤其隐蔽——`null` 源可以被 `data:` URL、`sandbox` iframe、`file:` 页面制造，等于对任何能注入这类载体的人开放。

**追问：预检失败时，真实请求发出去了吗？** 没有。预检不通过，浏览器不会发真实请求，所以「预检保护的接口」不会被 CSRF 利用——这也是 `Content-Type: application/json` + 自定义头能防 CSRF 的机制基础。

---

## 3. 跨源隔离与浏览器的新边界

### 3.1 COOP、COEP 与 `SharedArrayBuffer`

**结论**：`SharedArrayBuffer` 能构造高精度计时器，是 Spectre 类侧信道攻击的放大器，所以浏览器要求页面进入**跨源隔离（cross-origin isolated）**状态才允许使用。进入的条件是两个响应头同时满足。

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

| 头 | 取值 | 作用 |
| --- | --- | --- |
| `Cross-Origin-Opener-Policy` | `same-origin` / `same-origin-allow-popups` / `unsafe-none` | 切断 `window.opener` 引用，把顶层窗口放进独立 browsing context group |
| `Cross-Origin-Embedder-Policy` | `require-corp` / `credentialless` / `unsafe-none` | 要求所有跨源子资源显式声明可被嵌入（CORP 或 CORS） |
| `Cross-Origin-Resource-Policy` | `same-origin` / `same-site` / `cross-origin` | 资源方声明「谁可以嵌入我」 |

```js
if (crossOriginIsolated) {
  const sab = new SharedArrayBuffer(1024);   // 可用
} else {
  // 只能用 ArrayBuffer + postMessage 拷贝
}
```

**边界与代价**：`require-corp` 是「严格模式」，页面上任何一个没配 CORP 的第三方图片、脚本、字体都会加载失败，所以上线前要盘清所有第三方资源。`credentialless` 是折中：不需要 CORP，但请求不带 Cookie（Chrome 支持，Firefox/Safari 未跟进），适合「图片 CDN 不配合改头」的场景。截至 2026 年 11 月，`credentialless` 仍属有限可用，跨浏览器方案还是 `require-corp` + CORP。

**实践**：需要 `SharedArrayBuffer` 的典型场景是 WASM 多线程（FFmpeg、SQLite、图像处理）、`performance.measureUserAgentSpecificMemory()`。普通业务页面不需要跨源隔离，别为了「安全」盲目开 `require-corp`——它会让页面变脆。

### 3.2 ORB：不用 CORS 也要管的跨源读取

**结论**：ORB（Opaque Response Blocking，CORB 的继任者）让浏览器在 `no-cors` 跨源子资源加载时，**主动嗅探并阻断「不该被当资源用」的响应**，即使攻击者用 `<script>`、`<img>` 这类不受 CORS 约束的标签也读不到数据。

**机制**（Chrome 117 起默认启用 ORB v0.2）：

- 对 `no-cors` 的跨源请求，浏览器检查响应的 `Content-Type` 与实际内容。
- 若响应是「数据型」内容（HTML、JSON、XML 等）而请求的 destination 是脚本/图片/媒体，则**阻断并把响应变成网络错误**（v0.2 与 CORB 的差异：CORB 注入空响应，ORB 抛错）。
- 合法的脚本、图片、音视频、字体不受影响；`text/plain`、`application/octet-stream` 等「模糊类型」按内容嗅探决定。
- 资源方可以用 `X-Content-Type-Options: nosniff` + 正确的 `Content-Type` 明确表态，避免被误判，也避免被嗅探利用。

```http
# 正确：资源方明确类型，既不被 ORB 误杀，也不给嗅探留口子
Content-Type: application/javascript; charset=utf-8
X-Content-Type-Options: nosniff
```

**边界与代价**：ORB 是**启发式**防御，不是规范强保证，Firefox/Safari 的实现程度与 Chrome 不完全一致（Firefox 有类似的 CORB 行为但策略不同）。它防的是「把 JSON 当 script 引入后靠报错/侧信道泄漏」，不能替代 CORS 与鉴权。另一个副作用：历史上靠 JSONP 跨域的老代码会被 ORB 打断，迁移到 CORS 是唯一出路。

### 3.3 Fetch Metadata：让服务端看见「请求从哪来」

**结论**：浏览器自动附加一组 `Sec-Fetch-*` 请求头，服务端据此判断请求是「同源导航」「跨站子资源」还是「跨站 fetch」，是 CSRF 防御里成本最低的一层。

| 头 | 取值 | 含义 |
| --- | --- | --- |
| `Sec-Fetch-Site` | `same-origin` / `same-site` / `cross-site` / `none` | 发起方与目标的关系，`none` 表示用户直接输入地址 |
| `Sec-Fetch-Mode` | `cors` / `no-cors` / `navigate` / `same-origin` / `websocket` | 请求模式 |
| `Sec-Fetch-Dest` | `script` / `image` / `document` / `empty` … | 请求的用途 |
| `Sec-Fetch-User` | `?1` | 是否由用户激活（点击/回车）触发 |

```http
POST /api/transfer HTTP/1.1
Origin: https://evil.example
Sec-Fetch-Site: cross-site
Sec-Fetch-Mode: no-cors
Sec-Fetch-Dest: empty
```

**边界与代价**：这些头由浏览器强制写入，页面 JS 无法伪造（属于 forbidden header），所以比 `Referer` 可靠得多——`Referer` 会被 `Referrer-Policy` 裁掉，`Origin` 在某些 GET 导航里不发送。但**老浏览器可能不发**，策略必须是「缺失时回退到 Origin/Referer 校验」，不能「缺失即放行」。另外它只能区分「站」，同站子域攻击仍需 token。

**实践**：状态变更接口的守卫可以写成——`Sec-Fetch-Site` 不是 `same-origin`/`same-site` 就拒绝；头缺失时退回 `Origin` 白名单；两者都缺失时对非 GET 请求拒绝。

### 3.4 Private Network Access 的结局：Local Network Access

**结论**：PNA（Private Network Access）那套「公网页面访问内网要先发预检、由设备 opt-in」的方案已被放弃，取而代之的是 **Local Network Access（LNA）**：直接向用户弹权限，像 App 申请本地网络权限一样。

时间线（以 Chrome Platform Status 与 Chrome 开发者博客为准）：

| 版本 | 变化 |
| --- | --- |
| Chrome 138（2025-06） | 通过 `chrome://flags/#local-network-access-check` 可选开启 |
| **Chrome 142（2025-10-28）** | **默认开启**：公网页面访问本地/环回地址需用户授权 |
| Chrome 145 | 单一权限拆成 `local-network` 与 `loopback-network` |
| Chrome 146 | 新增企业管理策略（IP 段覆盖、默认开关） |
| Chrome 147 | 扩展到 WebSocket 与 WebTransport |
| Chrome 156（2026-10-20） | 移除临时企业 opt-out 策略，进入硬约束阶段 |

**边界与代价**：LNA 目前是 **Chrome 独有**，Firefox/Safari 未实现；它只覆盖「公网 → 私网/环回」方向，不覆盖「私网 → 公网」。对开发的直接影响：本地起的前端从公网域名访问 `http://localhost:8080` 会被拦，需要用户点授权，或用隧道/反向代理把它变成公网地址——但「隧道绕过」只是把内网服务暴露到公网，安全上是另一笔账。

**追问：LNA 和 SSRF 什么关系？** 它把「浏览器里的 SSRF」堵住了：恶意网页不能再借用户浏览器扫描 `192.168.x.x` 或打 `127.0.0.1` 上的管理后台（DNS 重绑定也因此受限）。但**服务端侧 SSRF 完全不受影响**（第 7 章），两者要分开治。

### 3.5 CHIPS：把第三方 Cookie 分区

**结论**：CHIPS（Cookies Having Independent Partitioned State）用 `Partitioned` 属性把第三方 Cookie 按「顶层站点」双键存储——同一个嵌入组件在 A 站与 B 站拿到两份互不相通的 Cookie，既保留「嵌入组件需要状态」的能力，又切断跨站追踪。

```http
Set-Cookie: __Host-widget_sid=...; Path=/; Secure; SameSite=None; Partitioned
```

**机制**：普通 Cookie 只按 host 存一份，嵌入方能在所有宿主站读到同一个值，这是跨站追踪的基础。`Partitioned` 把存储键改成「顶层站点的 site + 设置方 host」，分区键取顶层 URL 的 **scheme + eTLD+1**。因此同一宿主站的不同子域共享分区（按站而非按源），换一个顶层站就是另一份 Cookie。

**边界与代价**：

- `Partitioned` 必须与 `Secure` 同时出现；跨站 iframe 场景还要 `SameSite=None`，否则 `Lax` 只放行顶层导航，iframe 里的请求带不上 Cookie。
- 分区不等于隔离：分区键是顶层站点，所以同一嵌入组件在同一顶层站的不同页面之间仍共享状态；跨顶层站才隔离，同站内的关联也依然存在。
- 兼容性：MDN 标注 CHIPS 于 2025 年 12 月进入 Baseline「newly available」，Chrome 114 起支持；Firefox 走的是「全量存储分区」而非 opt-in 的 CHIPS，Safari 以 caniuse 为准。
- 与第三方 Cookie 政策的关系：Chrome 2025 年 4 月宣布不再淘汰第三方 Cookie，标准模式仍允许；但 Safari ITP、Firefox TCP 默认阻止，所以第三方嵌入想要有状态，仍得靠 `Partitioned` 或 Storage Access API。

---

## 4. 凭证与 CSRF：Cookie 自动携带的代价

### 4.1 CSRF 的根因只有三条

**结论**：CSRF（Cross-Site Request Forgery）成立需要三个条件同时满足——**Cookie 自动携带**、**跨站请求可以被发起**、**服务端只凭 Cookie 认人**。缺一条，攻击就不成立。

```mermaid
flowchart LR
    A["用户已登录 bank.example"] --> B["访问 evil.example"]
    B --> C["页面自动提交隐藏表单<br/>POST bank.example/transfer"]
    C --> D["浏览器按 host 自动带上会话 Cookie"]
    D --> E["服务端只校验 Cookie"]
    E --> F["以受害者身份执行转账"]
```

关键点：攻击者**不需要读到响应**，只需要「让请求发生」。所以 CORS 对 CSRF 毫无作用——CORS 管的是读取，CSRF 利用的是写入。

**边界与代价**：CSRF 的危害取决于接口语义。转账、改密码、绑邮箱是灾难；「点赞」「加购物车」是骚扰。风险评估要按「最坏情况下这个接口能干什么」来定，而不是按「是不是 POST」。

### 4.2 SameSite：三个值与默认值

**结论**：`SameSite` 控制跨站请求是否携带 Cookie，是现代浏览器对抗 CSRF 的第一道默认防线。**不写该属性时，Chrome 与 Firefox 默认按 `Lax` 处理**。

| 值 | 同站请求 | 跨站顶层导航（GET 链接） | 跨站子资源/`fetch`/iframe | 跨站 POST 表单 |
| --- | --- | --- | --- | --- |
| `Strict` | 携带 | **不携带** | 不携带 | 不携带 |
| `Lax`（默认） | 携带 | 携带 | 不携带 | 不携带 |
| `None` | 携带 | 携带 | **携带** | 携带 |

```http
# 会话 Cookie 的推荐写法
Set-Cookie: __Host-sid=...; Path=/; Secure; HttpOnly; SameSite=Lax
```

要点：

- `SameSite=None` 必须同时有 `Secure`，否则 Chrome 直接拒收该 Cookie。这是「本地 HTTP 调试跨站 Cookie 失败」的头号原因（`localhost` 例外）。
- Chrome 80 起默认 `Lax`，并保留一个 **2 分钟的「Lax + POST」宽限**：属性**缺省**时，刚设置不超过 2 分钟的 Cookie 允许随跨站顶层 POST 发送。这是为了兼容 OAuth/支付回跳，但也意味着「登录后立刻被 CSRF」的窗口存在。显式写 `SameSite=Lax` 没有这个宽限。
- Firefox 自 103 起对全部用户默认 `Lax`。Safari 长期默认阻止第三方 Cookie（ITP），`SameSite` 的影响相对小，但 `None` 同样要求 `Secure`。
- `SameSite` 按**站**判定，所以 `a.example.com` 打 `b.example.com` 属于同站，Cookie 照带——子域被接管时 SameSite 救不了。

**边界与代价**：`Lax` 挡住了「跨站 POST」，但挡不住四类场景：同站子域攻击、`SameSite=None` 的第三方嵌入、GET 型副作用接口、以及**登录 CSRF**（不需要既有 Cookie）。所以它只能当「默认防线」，不能当唯一防线。

**追问：`SameSite=None` 为什么必须 `Secure`？** 期望答案：`None` 意味着 Cookie 会随任意跨站请求发送，暴露面最大；若还允许明文 HTTP，同网络的中断者可以直接窃取会话。强制 `Secure` 至少把「跨站 + 明文」这个最差组合排除掉。注意 `Secure` 只保证传输加密，不防 XSS 读取（那要靠 `HttpOnly`）。

### 4.3 CSRF token：同步器与双重提交

**结论**：Token 的思路是「让攻击者构造不出正确的请求体」——他在 `evil.example` 上无法读取受害者在 `bank.example` 的 token（同源策略挡住），也就无法伪造。

| 方案 | 机制 | 优点 | 弱点 |
| --- | --- | --- | --- |
| 同步器 token（Synchronizer） | 会话建立时服务端生成随机 token，存 session；表单/请求头回传，服务端比对 | 最强，不依赖 Cookie 属性 | 需要服务端存储；多标签页/多实例要共享 |
| 双重提交（Double Submit） | token 同时放 Cookie 与请求体/头，服务端比对两者是否相等 | 无状态，易横向扩展 | 子域可写 Cookie（cookie tossing）；未签名时可被覆盖 |
| 签名双重提交 | 双重提交 + HMAC 签名，服务端验签 | 无状态且抗篡改 | 需要密钥管理 |
| 自定义头 | 要求 `X-CSRF-Token` 或 `X-Requested-With` | 触发预检，跨站发不出 | 仅对「预检生效」的请求有效；`text/plain` 表单仍可发 |

```http
POST /api/transfer HTTP/1.1
Host: bank.example
Origin: https://bank.example
Cookie: __Host-sid=...; __Host-csrf=8f14e45fceea167a
X-CSRF-Token: 8f14e45fceea167a
Content-Type: application/json
```

**边界与代价**：双重提交的经典弱点是「子域可写父域 Cookie」——攻击者若拿下 `evil.example.com`，可以给 `.example.com` 种一个同名 Cookie 覆盖 token。用 `__Host-` 前缀（要求 `Secure`、`Path=/`、无 `Domain`）能阻止子域覆盖；再加 HMAC 签名可防「攻击者自造一对相同值」。同步器方案则要注意多实例部署时 token 存储要共享（Redis/DB），否则负载均衡一漂移就 403。

**实践**：token 放在**请求头**而不是表单隐藏域，好处是不进 URL、不进访问日志、不被 Referer 泄漏；前端从 `Cookie`（非 HttpOnly 的那份）或引导接口读取，框架层统一注入。

### 4.4 Origin / Referer 校验

**结论**：对状态变更请求校验 `Origin`（缺失时退回 `Referer`）是成本最低的 CSRF 防线，因为它不需要服务端状态。

```java
// 伪代码：状态变更请求的来源校验
if (!"GET".equals(method) && !"HEAD".equals(method)) {
    String origin = request.getHeader("Origin");
    if (origin == null) {
        // 老客户端可能只带 Referer；两者都缺失则拒绝
        String referer = request.getHeader("Referer");
        if (referer == null || !allowed(referer)) return 403;
    } else if (!allowedOrigin(origin)) {
        return 403;
    }
}
```

**边界与代价**：

- `Origin` 在跨源 `fetch`/XHR/表单 POST 中由浏览器强制添加，页面 JS 改不了；但**同源 GET 导航不带 `Origin`**，所以只能用于非 GET。
- `Referer` 会被 `Referrer-Policy` 裁剪（`no-referrer` 时完全没有），也会被隐私插件清除，只能当兜底。
- 二者都缺失时必须**拒绝**，不能默认放行——这是最常见的实现漏洞。
- `Origin: null` 要格外小心：`sandbox` iframe、`data:` 页面都会发 `null`，除非业务确实需要，否则不应放行。

### 4.5 GET 不应有副作用

**结论**：`GET`/`HEAD` 必须是安全方法（RFC 9110），这不是风格问题，而是 CSRF 防御的结构性前提——`Lax` 允许跨站顶层 GET 导航带 Cookie，一个「GET 就能改状态」的接口等于对 CSRF 完全敞开。

```http
# 反例：任何 <a href> 或 <img src> 都能触发
GET /api/email/unsubscribe?uid=123&token=abc HTTP/1.1

# 正例：GET 只读，变更走 POST + token
POST /api/email/unsubscribe HTTP/1.1
```

**边界与代价**：现实里「退订链接」常用 GET，因为邮件客户端不支持 POST。折中方案是「GET 打开确认页，POST 执行变更」，或使用一次性、高熵、与用户绑定的签名 token（此时 token 本身就是凭证，CSRF 不再是主要威胁）。另外要注意**预取/预渲染**：浏览器与 CDN 会预取 GET 链接，有副作用的 GET 会被「提前执行」。

### 4.6 JSON API 与 `Content-Type` 预检的关系

**结论**：`application/json` 不在 CORS 安全列表里，跨站表单**无法**构造出这个 `Content-Type`，因此规范的 JSON API 天然免疫传统 CSRF。前提是服务端**严格**按 `Content-Type` 选择解析器。

```html
<!-- 攻击者能构造的三种表单 enctype，全部不触发预检 -->
<form method="POST" action="https://api.example.com/transfer"
      enctype="application/x-www-form-urlencoded">...</form>
<form method="POST" enctype="multipart/form-data">...</form>
<form method="POST" enctype="text/plain">
  <input name='{"to":"attacker","amount":1000,"x":"' value='"}'>
</form>
```

第三种是「`text/plain` 夹带 JSON」：表单编码后请求体长这样——

```http
POST /api/transfer HTTP/1.1
Content-Type: text/plain

{"to":"attacker","amount":1000,"x":""}
```

如果服务端「不管 Content-Type 一律按 JSON 解析」，这个请求就会被当成合法 JSON 执行。Spring 默认的 `MappingJackson2HttpMessageConverter` 只认 `application/json`，会返回 415，这是安全默认值；但一旦有人为了「兼容」把 `text/plain` 加进 supported media types，或在前置 Filter 里手动 `readValue`，防线就破了。

**边界与代价**：这条防线的三个前提缺一不可——① 服务端严格校验 `Content-Type`；② 不接受 `text/plain`/`application/x-www-form-urlencoded` 承载 JSON；③ 没有其他「简单请求」通道能触发同一逻辑（如 `GET` 查询参数、`multipart` 上传）。另外，**同站**子域发起的请求仍会被浏览器视为同站，`Content-Type` 一样能设——所以它防的是跨站，不防同站。

### 4.7 登录 CSRF

**结论**：登录接口本身也需要 CSRF 防护，因为攻击者可以「把受害者登进攻击者的账号」——之后受害者的所有操作（保存地址、上传文件、绑定支付）都落在攻击者账号里，形成数据外泄或后续诈骗。

**机制**：登录请求通常不需要既有会话 Cookie，所以 `SameSite` 完全不起作用；攻击者只需要一个自动提交的表单，把 `username=attacker&password=...` POST 到目标站。受害者浏览器随后拿到攻击者账号的会话 Cookie。

**边界与代价**：防御手段与普通 CSRF 相同（token、Origin 校验），但更强调**登录成功后重置会话 ID**（防会话固定）以及敏感操作二次认证。这类攻击在「邀请链接」「第三方登录回跳」场景里尤其常见。

---

## 5. 前端与网络交界的攻击

### 5.1 XSS：从源内部绕过同源策略

**结论**：XSS 是「绕过同源策略」的终极方式——脚本一旦在目标源内执行，它就是同源代码，读 DOM、读 `localStorage`、带着 Cookie 发请求全部合法，CORS 在这一刻毫无意义。

**机制**：同源策略区分的是「谁写的代码」，不是「代码想干什么」。注入的脚本与站点自己的脚本享有完全相同的权限，所以：

- 可以直接 `fetch('/api/me')` 读私有数据（同源，不需要 CORS）；
- 可以读 `document.cookie`（除非 `HttpOnly`）；
- 可以向任意跨源地址 POST（简单请求），把数据外带；
- 可以改写页面、劫持表单、发起 CSRF。

**边界与代价**：所以「有 CORS 就不怕 XSS」是彻底的反向理解。防御重点在**输出编码、CSP、Trusted Types**，机制细节见 [HTML 与前端安全：转义、CSP 与 iframe 隔离](../frontend/html/html-and-security.md)。本文只需记住一条分界线：**XSS 是「代码注入」，CSRF 是「请求伪造」；前者让同源策略失效，后者利用同源策略允许的请求发送**。

**追问：`HttpOnly` 能防什么？** 防「XSS 直接读 Cookie」，但不防「XSS 用 Cookie 发请求」——脚本不需要看到 Cookie，浏览器会自动带。所以 `HttpOnly` 降低会话被窃取的持久风险，但不阻止 XSS 以用户身份操作。

### 5.2 点击劫持

**结论**：点击劫持不需要读任何跨源数据，只需要**把目标页面嵌进透明 iframe 并诱导点击**。防御是声明「谁能嵌入我」，且必须走响应头。

```http
Content-Security-Policy: frame-ancestors 'self' https://partner.example.com
X-Frame-Options: SAMEORIGIN
```

**边界与代价**：`frame-ancestors` 不支持 `<meta>` 下发；`X-Frame-Options: ALLOW-FROM` 已被现代浏览器放弃。两者同时下发是兼容做法（新浏览器看 CSP，老浏览器看 XFO）。sandbox token 组合、`allow-scripts + allow-same-origin` 的自毁问题见 [HTML 与前端安全](../frontend/html/html-and-security.md) 第 5 章。

### 5.3 开放重定向

**结论**：开放重定向是「可信域名的跳板」：`https://trusted.example/login?next=https://evil.example` 会把用户送到钓鱼站，更重要的是它能**绕过基于域名的白名单**。

**机制与危害链**：

1. **钓鱼可信度**：链接前半段是真实域名，用户与邮件网关都容易放过。
2. **OAuth/OIDC 令牌泄漏**：若 `redirect_uri` 校验只做「前缀匹配」或「包含 trusted.example」，攻击者可构造 `https://trusted.example.evil.example/cb` 或 `https://trusted.example/redirect?to=evil` 把 `code`/`token` 带到自己域。
3. **SSRF 白名单绕过**：服务端「只允许访问 trusted.example」的下载器，被 302 到内网地址（见 7.1）。
4. **CSP 绕过**：某些 CSP 白名单域上存在开放重定向，可用来加载任意脚本（JSONP 时代的老技巧）。

```java
// 防御：只接受相对路径，或对绝对 URL 做「协议 + 精确 host + 路径前缀」白名单
String next = request.getParameter("next");
if (next == null || !next.startsWith("/") || next.startsWith("//")) {
    next = "/";
}
response.sendRedirect(next);
```

**边界与代价**：`//evil.example` 是协议相对 URL，`startsWith("/")` 挡不住，必须额外拒绝双斜杠与反斜杠变体（`\/\/`、`%2f%2f`）。绝对 URL 白名单要**解析后比较 host**，不能用字符串 `contains`。

### 5.4 `postMessage` 的 origin 校验

**结论**：`postMessage` 是跨源窗口通信的唯一标准通道，安全规则是双向的：发送方指定精确 `targetOrigin`，接收方校验 `event.origin` 白名单。

```js
// 发送：不要用 '*'
iframe.contentWindow.postMessage({ type: 'SYNC' }, 'https://widget.example.com');

// 接收：origin 是第一道，数据形状是第二道
window.addEventListener('message', (e) => {
  if (e.origin !== 'https://host.example.com') return;
  if (e.source !== expectedWindow) return;
  const msg = parseShape(e.data);
  if (!msg) return;
  handle(msg);
});
```

**边界与代价**：`'*'` 发送会把消息广播给任意嵌入者；只校验 `event.source` 不校验 `origin` 可被伪造引用绕过；把 `event.data` 直接 `innerHTML` 会把跨源消息变成 XSS source。`event.origin === 'null'`（沙箱 iframe、`data:` 页面）绝不能放行。完整时序与克隆对象问题见 [HTML 与前端安全](../frontend/html/html-and-security.md) 5.3。

### 5.5 WebSocket 跨站劫持（CSWSH）

**结论**：WebSocket 握手是 HTTP `GET` + `Upgrade`，**不经过 CORS**——没有预检、没有 `Access-Control-Allow-Origin` 校验。浏览器会自动带上目标站的 Cookie 和 `Origin` 头，所以「跨站页面连你的 WebSocket」是可行的，服务端**必须自己校验 `Origin`**。

```http
GET /ws HTTP/1.1
Host: api.example.com
Upgrade: websocket
Connection: Upgrade
Origin: https://evil.example
Cookie: __Host-sid=...
Sec-WebSocket-Key: ...
Sec-WebSocket-Version: 13
```

```java
// 服务端握手阶段：Origin 白名单，不通过直接 403
if (!ALLOWED_ORIGINS.contains(request.getHeader("Origin"))) {
    response.setStatus(403);
    return;
}
```

**边界与代价**：

- `SameSite=Lax` 的 Cookie 在跨站 WS 握手中不会发送（现代 Chrome 按 SameSite 规则处理），这削弱了 CSWSH；但 `SameSite=None` 的会话 Cookie、或同站子域发起的连接，仍然会带 Cookie，所以 Origin 校验不可省。
- 除了 `Origin`，还可以在握手时要求一次性 ticket（URL 参数或子协议），让攻击者无法凭空构造。
- 反向代理要**透传 `Upgrade`/`Connection` 并保留 `Origin`**，否则要么连不上，要么校验形同虚设。
- 协议细节见 [WebSocket、SSE 与实时通信](websocket-sse-and-realtime.md)。

### 5.6 DNS 重绑定

**结论**：DNS 重绑定利用「同源判定只看 host、不看 IP」这一点：攻击者让自己的域名先解析到自己的服务器（投放恶意 JS），再把 TTL 设为 0、切换解析到 `127.0.0.1`，浏览器仍认为是同一个源，于是恶意 JS 可以读写用户内网服务。

```mermaid
sequenceDiagram
    participant V as 受害者浏览器
    participant D as 攻击者 DNS
    participant A as 攻击者服务器
    participant L as 内网服务 127.0.0.1
    V->>D: 解析 rebind.evil.example
    D-->>V: 1.2.3.4 TTL 0
    V->>A: 加载恶意页面与脚本
    V->>D: 脚本再次请求同一域名
    D-->>V: 127.0.0.1
    V->>L: 同源请求 携带内网 Cookie
    L-->>V: 内网数据
    V->>A: 脚本把数据外带
```

**边界与代价**：

- 浏览器有 DNS pinning（同一连接复用、缓存），但攻击者可以用「连接失败重试」「多 A 记录轮换」「关闭 keep-alive」等方式提高成功率；这不是可靠防线。
- 内网服务的正确防御是**校验 `Host` 头**（只接受预期域名）、要求认证与自定义头（自定义头触发预检，跨源被拦）、以及绑定 `127.0.0.1` 时仍做 token 校验。
- Chrome 142 起的 LNA 把「公网页面访问环回/私网」放到用户授权之后，大幅压缩了这条路；但 Firefox/Safari 尚未跟进，且「用户点了允许」之后仍要靠 Host 校验。
- 与服务端 SSRF 是同一类问题的两面：都是「信任了不该信任的地址」，只是一个在浏览器里，一个在服务器上。

**追问：为什么 DNS 重绑定能绕过同源策略，却绕不过 CORS？** 它绕过的只是「源」的判定（host 没变）。如果内网服务返回的响应没有 `Access-Control-Allow-Origin`，攻击者用 `fetch` 仍然读不到——但攻击者可以用 `no-cors` 发「盲请求」触发副作用（改路由器密码），或用表单提交。所以 Host 校验与认证才是根防。

---

## 6. 传输层与基础设施攻击

### 6.1 中间人与 TLS 剥离

**结论**：TLS 解决的是「链路上没人能读改」，但前提是**用户真的走了 HTTPS**。TLS 剥离（SSL stripping）就是在用户第一次访问时把 `https://` 降级为 `http://` 并代理转发，之后所有流量对攻击者明文。

**机制**：用户输入 `bank.example`（无 scheme）→ 浏览器先发 HTTP → 攻击者拦截，与服务器建立 HTTPS，与用户保持 HTTP，双向转发。用户看到的是 `http://bank.example`，如果不注意地址栏就中招。

**防御**：HSTS。

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

| 指令 | 作用 | 注意 |
| --- | --- | --- |
| `max-age` | 浏览器在该时长内强制 HTTPS | 回滚要等过期，先短后长 |
| `includeSubDomains` | 所有子域一并强制 | 有 HTTP-only 子域时会把它们打死 |
| `preload` | 申请加入浏览器内置 HSTS 列表 | 要求 `max-age ≥ 1 年`、含 `includeSubDomains`、HTTP 能 301 到 HTTPS；**移除要数月** |

**边界与代价**：HSTS 只在「用户成功收到过一次 HTTPS 响应」后生效，**首次访问仍有窗口**；`preload` 是唯一能覆盖首访的手段，但代价是不可快速撤销。HSTS 对 IP 地址、非 80/443 端口、以及证书错误后的点击「继续访问」场景无效。TLS 握手与证书链细节见 [HTTPS 与 TLS](https-and-tls.md)。

### 6.2 DNS 劫持与缓存投毒

**结论**：DNS 是控制面——改掉解析结果就等于改掉流量终点，且用户无感。攻击分两类：**缓存投毒**（骗 resolver）与**劫持**（改权威/改链路/改本地配置）。

| 攻击 | 原理 | 主要缓解 |
| --- | --- | --- |
| 缓存投毒（Kaminsky 类） | 抢在真实响应前伪造大量响应，猜 TXID + 源端口 | 源端口随机化、TXID 随机、0x20 大小写编码、限制递归查询 |
| 本地劫持 | 改 hosts、改路由器 DNS、恶意 DHCP | DoH/DoT、系统完整性、路由器固件治理 |
| 权威服务器沦陷 | 直接改区文件 | DNSSEC、注册商锁、多因子 |
| 路径劫持 | 在运营商/骨干侧拦截 53 端口 | DoH/DoT（加密到 resolver）、VPN |

**边界与代价**：DNSSEC 能验证「答案未被篡改」，但**不提供机密性**（查询内容仍可见），且部署率参差、配置错误会导致整域不可解析；DoH/DoT 加密了「客户端到 resolver」这一段，却把信任集中到了 resolver 提供商，且**不验证答案本身**。两者互补，不是替代。DNS 机制与 CDN 调度见 [DNS、CDN 与负载均衡](dns-cdn-and-load-balancing.md)。

### 6.3 ARP 欺骗与局域网中间人

**结论**：ARP 无认证，攻击者在同一广播域内可以声称「网关的 IP 对应我的 MAC」，把流量引到自己这里。这是「咖啡厅 Wi-Fi 中间人」的底层手法。

**缓解**：交换机 Dynamic ARP Inspection、端口安全、802.1X、静态 ARP 绑定；终端侧靠 TLS/HSTS 保证即使被中间人也读不到明文。**边界**：ARP 欺骗只影响二层可达范围，跨网段要靠路由劫持；对已建立 TLS 的连接，攻击者只能做阻断或降级尝试，不能解密。

### 6.4 BGP 劫持

**结论**：BGP 默认「相信邻居宣告」，一个错误配置或恶意宣告就能把大段前缀的流量引走（路由劫持）或引向黑洞（路由泄漏）。

**机制**：攻击者宣告「我更短/更具体的路径」→ 上游优选 → 流量到达攻击者 → 可丢弃、可分析（TLS 下只能看元数据）、可再转发（隐蔽监听）。

**缓解**：RPKI + Route Origin Validation（ROV）能验证「这个 AS 是否有权宣告这个前缀」，但需要沿途 AS 都启用才有意义，截至 2026 年仍在推进中；MANRS 之类的行业规范、前缀过滤、max-prefix 限制是工程手段。**边界**：BGP 安全问题最终靠**端到端加密**兜底——TLS 保证即使流量被引走也读不到内容。

经典案例：2008 年巴基斯坦电信宣告 YouTube 前缀导致全球访问中断；2018 年 Amazon Route 53 的路由泄漏影响大量服务。这类事件的教训是「控制面可以被误配置摧毁」，监控与快速回滚比预防更现实。

### 6.5 SYN flood 与 DDoS

**结论**：SYN flood 利用三次握手的「半开连接」状态耗尽 backlog；防御的核心是**不为其分配状态**（SYN cookies）或**在更外层吸收**（Anycast、清洗中心）。

**机制**：

- 攻击者伪造源 IP 发大量 SYN，服务端回 SYN-ACK 并占用半连接队列，队列满后正常用户无法接入。
- **SYN cookies**（RFC 4987）：不保存半连接状态，把连接参数编码进 SYN-ACK 的序列号；收到 ACK 时再还原。代价是丢失 SYN 包里的一些选项（如窗口缩放、SACK），所以现代内核只在队列压力大时启用。
- 更外层：Anycast 把流量分散到全球 PoP、CDN/清洗中心做流量清洗、四层限流（每源 SYN 速率）、七层挑战（JS challenge、验证码）。

| DDoS 类型 | 例子 | 特征 | 主要对策 |
| --- | --- | --- | --- |
|  volumetric | UDP flood、DNS 放大 | 打满带宽 | Anycast + 清洗中心 + 上游黑洞 |
| 协议层 | SYN flood、ACK flood | 打满连接表/CPU | SYN cookies、限流、四层防护 |
| 应用层 | HTTP flood、慢速攻击 | 打满 worker/连接池 | 七层识别、挑战、限流、超时收紧 |

**边界与代价**：SYN cookies 会让部分 TCP 选项失效，极端情况下影响性能；应用层 DDoS 与「真实用户高峰」难以区分，误杀与放过的权衡只能靠业务指标调。**实践**：把「超时、连接上限、请求体大小、并发」当作安全参数配置，而不是只当性能参数。

### 6.6 反射放大

**结论**：反射放大 = 伪造源 IP 发一个小请求，让第三方服务器把大响应打给受害者。放大倍数取决于协议。

| 协议/服务 | 端口 | 典型放大倍数 | 备注 |
| --- | --- | --- | --- |
| DNS（ANY/NS） | 53/UDP | 数十倍 | 响应越大倍数越高；RRL 可缓解 |
| NTP monlist | 123/UDP | 数百倍 | `monlist` 已在新版中移除 |
| memcached | 11211/UDP | **数万倍** | 2018 年 GitHub 遭 1.35 Tbps 攻击即此 |
| SSDP | 1900/UDP | 数十倍 | 家用路由器/UPnP 设备 |
| CLDAP | 389/UDP | 数十倍 | AD 环境常见 |

**防御**：关闭不必要的 UDP 服务、限制响应大小、启用响应速率限制（RRL）、**BCP 38 入向源地址过滤**（从根上阻止伪造源 IP）。**边界**：BCP 38 需要运营商配合，端到端只能靠「不暴露 UDP 服务 + 上游清洗」。

### 6.7 证书与供应链的边界

证书链信任、OCSP/CRL、CT 日志属于 TLS 专题（见 [HTTPS 与 TLS](https-and-tls.md)）；这里只强调与 Web 安全交界的两点：

- **证书签发是信任委托**：任何一家公共 CA 被攻陷或误签，都会影响所有站点。CT（Certificate Transparency）让误签可被发现，CAA 记录限制谁能签发。
- **前端供应链**：第三方脚本（统计、客服、A/B 测试）以你的源执行，等同 XSS 权限；CDN 上的包被投毒（event-stream、ua-parser-js 事件）会直接进入构建产物。手段是 SRI、lockfile、依赖审计、私有 registry、最小化第三方脚本。

**边界与代价**：供应链防御没有「一次配置永久有效」，它是持续运营（依赖更新、告警、可回滚）。

---

## 7. 服务端网络攻击

### 7.1 SSRF：让服务器替你访问内网

**结论**：SSRF（Server-Side Request Forgery）是「服务端把用户可控的 URL 当作请求目标」。它绕过的是**网络边界**——服务器通常能访问内网、元数据服务、本机端口，而攻击者在外面。

```mermaid
flowchart TD
    A["攻击者"] --> B["图片抓取接口 url 参数"]
    B --> C{"服务端直接发起请求"}
    C --> D["http://169.254.169.254/latest/meta-data/iam/"]
    D --> E["云元数据返回临时凭证"]
    E --> F["攻击者接管云账号"]
    C --> G["http://127.0.0.1:6379"]
    G --> H["本机 Redis 未授权访问"]
```

**高价值目标**：

| 云 | 元数据端点 | 访问条件 |
| --- | --- | --- |
| AWS IMDSv1 | `http://169.254.169.254/latest/meta-data/` | 无附加条件 |
| AWS IMDSv2 | 同上 | 先 `PUT /latest/api/token` 取 token，再带 `X-aws-ec2-metadata-token` |
| GCP | `http://metadata.google.internal/` 或 `169.254.169.254` | 必须带 `Metadata-Flavor: Google` |
| Azure | `http://169.254.169.254/metadata/instance` | 必须带 `Metadata: true` |
| 阿里云 | `http://100.100.100.200/latest/meta-data/` | 无附加条件 |

除元数据外，SSRF 还能打：本机未授权服务（Redis、Elasticsearch、Docker API）、内网管理后台、云厂商内部 API、以及用 `gopher://`/`file://` 等协议扩展攻击面（例如向 Redis 写入 crontab）。

**绕过手法**（防御方必须知道）：

| 手法 | 例子 | 说明 |
| --- | --- | --- |
| 进制/简写 | `http://2130706433/`、`http://0x7f000001/`、`http://127.1/` | 解析器会把它们还原成 127.0.0.1 |
| IPv6 映射 | `http://[::ffff:127.0.0.1]/` | 绕过基于 IPv4 字符串的过滤 |
| 域名指向内网 | `http://internal.attacker.example` → A 记录 10.0.0.5 | 只查字符串白名单必挂 |
| DNS 重绑定 | 第一次解析公网、第二次解析内网 | 校验与连接之间有时间差（TOCTOU） |
| 302 跳转 | 允许的 URL 302 到内网 | 只校验首跳 |
| URL 解析差异 | `http://allowed.example@evil.example/` | 不同库对 userinfo 的解析不一致 |
| 协议 | `gopher://`、`file://`、`dict://` | 不只 HTTP 能打 |

**防御**（分层，缺一不可）：

```js
// 防御示例：协议白名单 + 域名白名单 + 解析后校验 IP + 固定连接地址 + 禁重定向
const allowHosts = new Set(['images.example.com']);
const u = new URL(userInput);
if (u.protocol !== 'https:' || !allowHosts.has(u.hostname)) throw new Error('blocked');

const { address } = await dns.promises.lookup(u.hostname);
if (isPrivateOrReserved(address)) throw new Error('blocked');   // 10/8、172.16/12、192.168/16、127/8、169.254/16、::1 …

// 关键：连接到已校验的 IP，而不是再次按域名解析（否则可被 DNS 重绑定）
await httpRequest({ host: address, servername: u.hostname, path: u.pathname, redirect: 'manual' });
```

工程清单：

1. **协议与端口白名单**：只允许 `https`，只允许 443/80。
2. **域名白名单**优于「黑名单内网段」；黑名单永远漏（IPv6、云厂商新增段、CGNAT）。
3. **解析后校验 IP，并固定连接到该 IP**（防 TOCTOU/重绑定）。
4. **禁止或逐跳校验重定向**；`redirect: 'manual'`。
5. **出网代理/egress allowlist**：让请求只能从专用出口走，网络层兜底。
6. **元数据加固**：AWS 强制 IMDSv2 并把 hop limit 设为 1；GCP/Azure 依赖必需头（但仍需防 header 注入）。
7. **不要回显原始响应**：blind SSRF 也能通过时间/错误码探测内网，日志要记录出站目标。
8. **最小权限**：能访问元数据的角色不应同时拥有高权限。

**边界与代价**：只做「URL 字符串黑名单」几乎必被绕过；只做「解析一次 IP 校验」仍会被重绑定打穿；只靠网络隔离（如禁止出网）会误伤正常业务。**纵深**才是答案：应用层校验 + 出口代理 + 网络策略 + 云侧元数据加固。

**追问：为什么 `169.254.169.254` 这么危险？** 它是链路本地地址，云厂商用它暴露实例元数据，其中常含临时凭证。任何能发 HTTP 请求的 SSRF 都能读到它——除非实例强制 IMDSv2（需要先 PUT 拿 token，而多数 SSRF 只能发 GET）。

### 7.2 HTTP 请求走私（CL/TE）

**结论**：当前端代理与后端服务器对「请求边界」的理解不一致时，攻击者可以把第二个请求「藏」在第一个请求体里，让后端把它当成下一个用户请求处理——这就是请求走私（HTTP Request Smuggling）。

**机制**：请求边界由 `Content-Length`（CL）或 `Transfer-Encoding: chunked`（TE）确定。若两者同时出现且两端选择不同，就产生了歧义：

| 类型 | 前端 | 后端 | 效果 |
| --- | --- | --- | --- |
| CL.TE | 信 CL | 信 TE | 前端按 CL 转发全部字节，后端把剩余部分当新请求 |
| TE.CL | 信 TE | 信 CL | 前端按 chunked 解析，后端按 CL 读取，剩余字节被当成新请求 |
| TE.TE | 都信 TE，但对混淆头（如 `Transfer-Encoding: xchunked`）处理不同 | — | 一方忽略 TE，退回 CL |

```http
POST / HTTP/1.1
Host: victim.example
Content-Length: 13
Transfer-Encoding: chunked

0

GET /admin HTTP/1.1
```

**危害**：绕过前端访问控制（直接访问 `/admin`）、污染下一个用户的响应（缓存投毒）、窃取他人请求（含 Cookie）。**防御**：

- 遵循 RFC 9112：同时收到 CL 与 TE 时**拒绝**请求（或统一以 TE 为准并删除 CL）；拒绝重复的 CL、非法 chunk 扩展。
- 前后端使用同一套严格解析器；升级到 HTTP/2 端到端（但 h2→h1 降级处仍要严格）。
- 关闭不必要的连接复用、限制请求体大小与超时。
- 网关/WAF 只能缓解已知变体，**语义一致**才是根治。

**边界与代价**：走私的利用依赖连接复用与排队，条件苛刻但一旦成立危害极大；调试时抓包看「一个 TCP 连接里出现了几个请求」最直观。

### 7.3 Host 头攻击

**结论**：`Host` 是客户端可控的，任何「用 Host 拼绝对 URL」的逻辑都会被攻击者利用。

| 场景 | 攻击方式 | 后果 |
| --- | --- | --- |
| 密码重置链接 | 请求带 `Host: evil.example`，服务端用它拼重置链接 | 重置 token 发到攻击者域 |
| 缓存投毒 | 投毒缓存键含 Host 的响应 | 全站被替换 |
| 虚拟主机路由 | `Host: internal.admin` | 访问到内网 vhost |
| 绝对 URI 请求行 | `GET http://internal/ HTTP/1.1` | 代理按绝对 URI 转发 |

**防御**：维护 Host 白名单并在入口拒绝不匹配的请求；绝对 URL 从配置读，不从请求头拼；`X-Forwarded-Host` 只在可信代理后使用；缓存键不要包含未校验的 Host。

### 7.4 开放代理

**结论**：把正向代理（尤其是支持 `CONNECT` 的）暴露在公网，等于给攻击者一个「用你的 IP 做任何事」的出口——扫描、撞库、发垃圾邮件、绕过地域限制，日志与责任都落在你头上。

**防御**：代理只监听内网、强制认证、限制目标端口（只允许 443）、禁用 `CONNECT` 到任意主机、出站审计。**边界**：很多 SSRF 的本质就是「应用内嵌了一个开放代理」，两条防线要一起看。

---

## 8. 纵深防御与选型

### 8.1 CSP：声明式资源闸门

**结论**：CSP 是「白名单化资源加载」的声明式策略，能显著缩小 XSS 的爆炸半径，但**不能替代输出转义**。

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-<random>'; object-src 'none'; base-uri 'none'; frame-ancestors 'self'
```

部署难点（详见 [HTML 与前端安全](../frontend/html/html-and-security.md) 第 4 章）：

- **内联脚本**：老页面大量 `onclick=`、内联 `<script>`，只能靠 nonce（每请求随机）或 hash（内容固定）放行；`'unsafe-inline'` 等于放弃。
- **第三方脚本**：统计、客服、支付 SDK 往往再加载别的脚本，需要 `'strict-dynamic'` 让 nonce 信任沿调用链传播。
- **迁移路径**：先 `Content-Security-Policy-Report-Only` 收集违规，再逐条收敛，最后切强制模式；没有 report 数据的「一把梭」上线必然打断业务。
- **`frame-ancestors` 只能走响应头**，`<meta>` 不支持。

### 8.2 安全响应头清单

| 头 | 推荐值 | 防什么 | 备注 |
| --- | --- | --- | --- |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` | TLS 剥离、降级 | 先短 max-age 验证，再上 preload |
| `X-Content-Type-Options` | `nosniff` | MIME 嗅探导致的脚本执行 | 与正确 `Content-Type` 配套 |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | URL 中的敏感信息外泄 | 现代浏览器默认值 |
| `Content-Security-Policy` | 见 8.1 | XSS、资源注入、点击劫持 | 分阶段上线 |
| `X-Frame-Options` | `DENY` 或 `SAMEORIGIN` | 点击劫持 | 与 `frame-ancestors` 并配 |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | 敏感 API 滥用 | 旧名 `Feature-Policy` 已废弃 |
| `Cross-Origin-Opener-Policy` | `same-origin` | 跨窗口引用、XS-Leaks | 需要隔离时配 |
| `Cross-Origin-Resource-Policy` | `same-origin` | 资源被跨源嵌入 | 静态资源服务端配 |
| `Cache-Control` | 敏感响应 `no-store` | 缓存泄漏 | 与 CDN 缓存策略一起看 |

### 8.3 SameSite 与 CSRF token 该选哪个

**结论**：不是二选一，而是**默认 + 兜底**。`SameSite=Lax` 是零成本的默认防线；token 是覆盖面更全的兜底；`Origin`/`Sec-Fetch-Site` 校验是最便宜的即时拦截。

| 场景 | SameSite | Token | 理由 |
| --- | --- | --- | --- |
| 传统服务端渲染表单 | `Lax` 足够 | 建议加（同步器） | 表单 POST 跨站被 Lax 挡住；token 防同站子域 |
| SPA + 同站 API | `Lax` 可用 | 建议加 | 前后端同站时 Lax 不碍事 |
| 跨站 API（`api.example.com` 与 `app.example.com` 不同站） | 必须 `None; Secure` | **必须** | Lax 会丢 Cookie；`None` 下 CSRF 面最大 |
| 第三方嵌入（iframe 内） | `None; Secure` + `Partitioned` | **必须** | CHIPS 分区后仍要防 CSRF |
| 纯 Bearer token（Authorization 头） | 不适用 | 不需要 | 浏览器不会自动带 Authorization，CSRF 不成立 |

**决策要点**：只要「身份凭证是浏览器自动携带的 Cookie」，就必须假设 CSRF 存在；`SameSite` 缩小入口，token 保证正确性。**别用「自定义头」当唯一防线**——它依赖预检，而预检在某些网关配置下会被放过。

### 8.4 分层防御矩阵

| 攻击 | 网络层 | 传输层 | 浏览器策略 | 应用层 |
| --- | --- | --- | --- | --- |
| CSRF | — | — | `SameSite`、`Sec-Fetch-Site` | token、Origin 校验、GET 无副作用 |
| XSS | — | — | CSP、Trusted Types | 输出编码、sanitize |
| 点击劫持 | — | — | `frame-ancestors`、XFO | 关键操作二次确认 |
| 开放重定向 | — | — | — | 相对路径/白名单/签名 |
| SSRF | 出网策略、VPC | — | — | 白名单、解析后校验、禁重定向、IMDSv2 |
| 请求走私 | 网关严格解析 | — | — | 同版本解析器、拒绝 CL+TE |
| 中间人 | — | TLS + HSTS | HSTS preload | 证书监控、CAA |
| DDoS | Anycast、清洗 | — | — | 限流、超时、降级 |
| 供应链 | — | SRI | CSP | lockfile、审计、私有源 |

### 8.5 WAF 与 API 网关的边界

**结论**：WAF 是「已知攻击模式的过滤器」，不是「语义正确性」的替代品。

- WAF 擅长：已知 CVE 的虚拟补丁、常见注入特征、爬虫与 CC 攻击、地理/频率限制。
- WAF 不擅长：业务逻辑漏洞（越权、价格篡改）、编码/分块/HTTP/2 变体绕过、需要上下文的判断（「这个请求该不该带 token」）。
- 网关的正确职责：统一 TLS、Host 校验、请求体大小限制、超时、认证前置、CORS 统一收口、日志与追踪。
- 典型反模式：把 CORS 全交给网关「一把配 `*`」，应用层再配一遍，两边不一致导致预检失败或权限过宽。

### 8.6 零信任与 mTLS

**结论**：零信任的核心是「不因为在内网就信任」，每次访问都要认证与授权；mTLS 是服务间身份的手段，适合**东西向**流量，不适合替代面向用户的 OAuth/OIDC。

| 场景 | 适用 | 不适用 |
| --- | --- | --- |
| 服务网格内服务互调 | mTLS + SPIFFE 身份 + 短证书 | 用 mTLS 替代用户登录 |
| 合作伙伴 API | mTLS 双向认证 + IP 白名单 | 公开 Web 前端 |
| 多租户 SaaS | OAuth2/OIDC + 租户隔离 | 只靠网络分区 |
| 遗留内网系统 | 逐步加认证代理、最小权限 | 「内网所以安全」的假设 |

**边界与代价**：mTLS 的运维成本在证书轮换与信任根管理；零信任的落地难点在「老系统没有身份概念」，通常用身份感知代理（IAP）过渡。

---

## 9. 高频追问集

**Q1：CORS 是前端解决还是后端解决？**
后端。跨源许可只能由服务端用响应头声明；前端能做的只是「用对 `credentials`、别触发不必要的预检、开发期用同源代理」。说「前端配 CORS」基本等于没做过。

**Q2：预检请求什么时候发？**
方法不是 GET/HEAD/POST，或带了非安全列表请求头（`Authorization`、`X-*`），或 `Content-Type` 不是三种表单类型之一（如 `application/json`），或用了 `ReadableStream`。任一满足就发 `OPTIONS`。

**Q3：预检请求会带 Cookie 吗？**
不会。Fetch 规定预检的 credentials mode 是 `same-origin`，跨源预检不带 Cookie 与客户端证书。所以网关对 `OPTIONS` 做登录校验必然导致预检 401。

**Q4：`Access-Control-Allow-Origin: *` 和 `credentials` 为什么不能一起用？**
`*` 表示「任何源可读」，带凭证表示「以用户身份读」，组合等于任意站点可读用户私有数据。规范直接禁止，浏览器会拦截响应并丢弃 `Set-Cookie`。

**Q5：`Access-Control-Max-Age` 写 86400 有用吗？**
Chrome 上限 7200 秒，Firefox 86400 秒，Safari 未公开。写 7200 时 Chrome/Firefox 一致；Safari 按约 2 小时设计最稳；更大只在 Firefox 确定生效。

**Q6：有了 CORS 为什么还有 CSRF？**
CORS 管「读响应」，CSRF 只需要「发请求」。表单、`<img>`、简单 `fetch` 都能跨站发出并自动带 Cookie，响应读不到也无所谓——攻击者要的是副作用。

**Q7：`SameSite=Lax` 能完全防住 CSRF 吗？**
不能。它挡跨站 POST 与非顶层导航，但挡不住同站子域、`SameSite=None` 场景、GET 型副作用接口、登录 CSRF，以及不支持该属性的老客户端。要配 token 或 Origin 校验。

**Q8：为什么 `SameSite=None` 必须 `Secure`？**
`None` 让 Cookie 随任意跨站请求发送，暴露面最大；强制 `Secure` 至少排除「跨站 + 明文」的组合，避免同网络攻击者直接窃取。

**Q9：JSON API 为什么天然抗 CSRF？**
`application/json` 不在 CORS 安全列表，跨站表单构造不出来，`fetch` 会触发预检而被拦。前提是服务端严格按 `Content-Type` 解析，不把 `text/plain` 也当 JSON。

**Q10：SSRF 怎么防？**
四层：协议/域名白名单 → 解析后校验 IP 并固定连接地址 → 禁重定向或逐跳校验 → 出网代理与网络策略；云上再加固元数据（IMDSv2、hop limit 1）。只做字符串黑名单必被绕过。

**Q11：为什么 `document.domain` 被废弃？**
它让同站任意子域互相可读 DOM，子域被接管就等于整站失守；而且它破坏 agent cluster 隔离、影响 `SharedArrayBuffer` 等新特性。替代是 `postMessage` 或同源部署，`Origin-Agent-Cluster: ?1` 下 setter 直接失效。

**Q12：CORS 配置里最容易漏的是什么？**
`Vary: Origin`。动态回显 `Origin` 却不加 `Vary`，CDN 会把 A 站的许可缓存给 B 站，轻则功能异常，重则跨源数据泄漏。

---

## 10. 参考资料

- Fetch Living Standard — CORS protocol：<https://fetch.spec.whatwg.org/#http-cors-protocol>
- RFC 9110《HTTP Semantics》：<https://www.rfc-editor.org/rfc/rfc9110>
- RFC 9112《HTTP/1.1》（请求边界、CL/TE）：<https://www.rfc-editor.org/rfc/rfc9112>
- RFC 6265bis（Cookie 草案）：<https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/>
- RFC 6797《HTTP Strict Transport Security》：<https://www.rfc-editor.org/rfc/rfc6797>
- RFC 4987《TCP SYN Flooding Attacks and Common Mitigations》：<https://www.rfc-editor.org/rfc/rfc4987>
- MDN — Cross-Origin Resource Sharing (CORS)：<https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS>
- MDN — `Access-Control-Max-Age`：<https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Max-Age>
- MDN — `Set-Cookie` 与 SameSite：<https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie>
- MDN — Cross-Origin-Embedder-Policy：<https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy>
- MDN — Partitioned cookies (CHIPS)：<https://developer.mozilla.org/en-US/docs/Web/Privacy/Guides/Third-party_cookies/Partitioned_cookies>
- Chrome for Developers — Local Network Access：<https://developer.chrome.com/blog/local-network-access>
- Chrome Platform Status — Opaque Response Blocking：<https://chromestatus.com/feature/5166834424217600>
- OWASP — Cross-Site Request Forgery Prevention Cheat Sheet：<https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html>
- OWASP — Server-Side Request Forgery Prevention Cheat Sheet：<https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html>
- OWASP — Clickjacking Defense Cheat Sheet：<https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html>
- OWASP Top 10（2021）：<https://owasp.org/Top10/>

---

## 附：一页速记

```text
同源 = scheme + host + port，三者全同；子域算跨源，路径不算
同站 = scheme + eTLD+1，端口不算；SameSite/第三方 Cookie 用这个粒度

同源策略管「读」不管「发」：
  DOM 读 ✗  响应体读 ✗  存储隔离 ✗  请求发出 ✓  Cookie 自动带 ✓  嵌入 ✓

CORS 是浏览器强制的「读取许可」，curl / 服务端调用不受限：
  简单请求 = GET/HEAD/POST + 安全列表头 + 三种 Content-Type
  其余先 OPTIONS 预检；预检不带 Cookie，3xx 直接失败
  credentials：ACAO 必须精确源，ACAH/ACAM/ACAE 都不能 *
  Max-Age：Chrome 7200s，Firefox 86400s；动态 ACAO 必须 Vary: Origin

SameSite：Lax 默认（Chrome/Firefox），None 必须 Secure，Strict 最严
CSRF = Cookie 自动带 + 跨站可发 + 只认 Cookie
  防线：SameSite → Origin/Sec-Fetch-Site → token → GET 无副作用
  application/json 触发预检，跨站表单造不出来 → JSON API 天然抗 CSRF

绕过同源的四条路：XSS（源内执行）、点击劫持（嵌入）、DNS 重绑定（同 host）、CSWSH（WS 不走 CORS）

SSRF 四层：协议/域名白名单 → 解析后校验 IP 并固定连接 → 禁重定向 → 出网代理
  元数据 169.254.169.254；AWS 用 IMDSv2，GCP 要 Metadata-Flavor，Azure 要 Metadata: true

头清单：HSTS、nosniff、Referrer-Policy、CSP、XFO/frame-ancestors、Permissions-Policy、COOP/COEP/CORP
WAF 过滤已知模式，不替代语义；mTLS 管东西向，不管用户登录
```
