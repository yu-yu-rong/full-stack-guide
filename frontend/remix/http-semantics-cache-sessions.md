# HTTP 语义实践：缓存头、Cookie 与会话

> 一句话概括：Remix 把「框架层」从缓存与状态里撤了出来——缓存还给你的 `Cache-Control`/`ETag` 和 CDN，会话还给你的 cookie 与 `createXxxSessionStorage`。本文讲清这套「Web 标准」实践的真实机制：headers 导出的合并语义、document/data 两类请求对 Set-Cookie 的不同处理、签名 cookie 与三种 session 存储的取舍、登录与 OAuth 的标准落法，以及 CSRF/安全头这些 v2 留给你自己做的事。

预计阅读时间：大约 70 分钟

所属主题：[Remix 常见面试题总结](summary.md)

**版本基线（全篇统一）**：以 **Remix v2（最终维护版线 2.17.x）** 为 API 基线；Remix v2 已于 **2026-06-17 随 React Router v8 发布宣布 EOL**，其框架特性已合并进 **React Router 7+ Framework Mode**（v7 2024-11-22 发布；v8 2026-06-17 发布）；**Remix 3 是不基于 React 的全新框架**，3.0.0 stable 已于 2026-10-01 Remix Jam 前夜发布（官方渠道 Newsletter #47，博客无单独 GA 文），本文不展开。`createCookie`/`createCookieSessionStorage` 等工具在 RR7+ 已并入 `react-router` 包（文件存储依赖运行时文件系统，按部署环境提供），关键处单独注明 RR7/8 对应写法。源码锚点均已对照 GitHub tag `remix@2.17.5` 核实路径与导出；未能核实到文件级的降级为包级锚点并标注。经典 v2 与 RR7+ 的缓存/会话心智一致，差异集中在：single fetch 下 `headers()` 同时作用于文档与数据请求、CSRF 校验进入框架层。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1~2.2、3.1、4.1~4.2、8 | headers 怎么设、cookie 怎么建、session 三种存储长什么样、速记 |
| 中级（1~3 年） | 全部，重点 1.2~1.4、2.3~2.5、3.3~3.4、4.3~4.4、5 | 两类请求的头合并差异、签名边界、flash 模式、登录与 OAuth 全流程 |
| 高级（3 年+） | 1.4、2.5、3.3、4.4、6、7 全部 + 各节「边界」 | 流式与 Set-Cookie 时机、CDN 协同易错点、CSRF 版本归属、安全清单 |
| 选型/架构 | 2.5、4.1 对照表、5.2、6.4 | 缓存策略归属、session 存储选型、JWT 存放与 BFF、secret 治理 |

目录：

1. Remix 的 HTTP 客户端-服务端模型：Request/Response 与两类请求
2. headers 导出与缓存：合并语义、Cache-Control、ETag、CDN 协同
3. Cookie：createCookie 与签名边界
4. Session：三种内置存储与 flash 模式
5. 认证模式：cookie session 登录、JWT 存放、OAuth
6. 安全清单：CSRF、XSS/CSP、cookie 属性、secret 管理
7. 高频追问集
8. 参考资料

---

## 1. Remix 的 HTTP 客户端-服务端模型：Request/Response 与两类请求

### 1.1 设计立场：不造缓存轮子，把 HTTP 语义还给你

**结论**：loader 收到的是标准 Fetch API 的 `Request`，返回的可以是标准 `Response`（或经 `json()`/普通对象包装的数据）——Remix 刻意不提供内建数据缓存层，缓存决策通过 `Cache-Control`/`ETag` 这些 HTTP 头交给浏览器与 CDN。这是它与 Next.js 内建多层缓存的核心分歧（对比见 [remix-vs-nextjs-selection.md](remix-vs-nextjs-selection.md)）。

- 你能用的都是 Web 标准：`request.headers.get("Cookie")`、`request.url`、`new Response(body, { status, headers })`；
- 框架只做「搬运」：把 loader/action 返回的头合进最终响应（1.3、2.1），把 cookie/session 做成纯函数 API（第 3、4 章）；
- 代价与边界：**缓存正确性完全归你**——哪些响应可共享、失效时机、个性化页面别进共享缓存，框架不做默认保护，设错就是安全事故或数据串号（6.1 之外的 2.5 专讲）。

**追问：为什么 Remix 坚持「不用抽象缓存层」？** 官方立场：缓存正确性依赖业务语义（哪些可共享、何时失效），框架猜不准就默认不猜；HTTP 缓存是二十年沉淀的标准接口，CDN、监控、运维工具全部原生认它。面试时可对举 Next.js 的立场——「默认替你缓存换取默认性能」，两边没有绝对优劣，考的是你能否说清自己团队需要哪种默认。

### 1.2 document request 与 data request：headers/cookie 的不同影响

**结论**：v2 里一个「页面」实际由两类 HTTP 请求构成——**文档请求**（直接访问/刷新 URL，返回 HTML）与**数据请求**（客户端导航时为 loader 单独发出的请求）。两类请求的头处理规则不同，这是「cookie/缓存设了没生效」类 bug 的第一排查维度。

| 维度 | v2 classic（`?_data=` 时代） | single fetch（v2.13 稳定 flag / RR7 默认） |
| --- | --- | --- |
| 客户端导航的请求形态 | 每个 loader 一个请求：`GET /path?_data=routes%2Fpath`，各自独立响应 | 合并为单个请求：`GET /path.data?_routes=routes/a,routes/b`，一个响应 |
| 数据响应的 headers 来源 | loader 返回的 `Response` 自带头**直接生效**于该响应；`headers()` 导出**不参与**数据请求 | `headers()` 导出**同时作用于文档与数据请求**，负责聚合所有 loader/action 的头 |
| 单个 loader 设 Cache-Control | 只影响自己那条数据响应 | 无法再「各管各的」——必须在 `headers()` 里为全部路由给出统一的缓存决策（官方迁移指南原文明确警告此点） |
| Set-Cookie | 各数据响应自带 Set-Cookie；文档请求由框架聚合（1.3，仅字符串去重、同名 last-wins） | 全部进同一响应，经 `headers()` 与框架聚合（同名 last-wins，语义不合并） |
| CDN 缓存键 | 每条数据请求 URL 独立可缓存 | `?_routes=` 参数把重验范围放进 URL，通常无需为 CDN 配置 `Vary`（以部署实测为准） |

```text
v2 classic 客户端导航 GET /courses/42：
  GET /courses/42?_data=root                      → 独立响应（root loader 头直接生效）
  GET /courses/42?_data=routes%2Fcourses          → 独立响应
  GET /courses/42?_data=routes%2Fcourses.$courseId → 独立响应

single fetch：
  GET /courses/42.data?_routes=root,routes/courses,routes/courses_42 → 单响应
```

**边界与代价**：

- 给数据请求设置了较长 `max-age`，浏览器 HTTP 缓存可能在后续导航直接命中旧数据——表象是「loader 没重跑/数据不刷新」。数据请求默认应当 `no-store` 或极短 TTL，除非你明确要浏览器缓存它；
- `?_data=` 请求的 URL 形态意味着 CDN 可以把它们当独立资源缓存——公开数据适合（省回源），私有数据严禁（2.5）；
- RR7/8 中 single fetch 是唯一形态，「两类请求头规则不同」的记忆要收敛为「`headers()` 统一聚合」。

**版本注记**：`future.v3_singleFetch` 于 v2.9 引入（unstable）、v2.13 稳定；RR7 起默认且 `json()`/`defer()` deprecated，loader 直接返回普通对象，带状态码/头返回用 `data()`（深挖见 [ssr-hydration-and-streaming.md](ssr-hydration-and-streaming.md)）。

### 1.3 Set-Cookie 的两条合并路径（源码级）

**结论**：文档请求中，**Remix 会自动把所有匹配路由 loader/action 产生的 `Set-Cookie` 聚合进最终响应**——你不需要手动把 loader 的 cookie 拼进 `headers()`；`headers()` 自己返回的 Set-Cookie 也会一起追加（只做字符串去重）。其余头（`Cache-Control` 等）则**只认最深路由 `headers()` 的返回值**。这条不对称规则写在源码里：

```ts
// packages/remix-server-runtime/headers.ts#getDocumentHeaders（remix@2.17.5，节选）
// 有 headers 导出的路由：以 headers() 返回值为基础，再自动补 Set-Cookie
let headers = new Headers(routeModule.headers({ loaderHeaders, parentHeaders, actionHeaders, ... }));

// Automatically preserve Set-Cookie headers from bubbled responses, loaders, errors, and parent routes
prependCookies(actionHeaders, headers);
prependCookies(loaderHeaders, headers);
prependCookies(parentHeaders, headers);

// 无 headers 导出的路由：直接继承 parentHeaders，同样补 Set-Cookie
// prependCookies：拆分 Set-Cookie（splitCookiesString），只按完整字符串去重后 append
```

**推论与边界**：

- **聚合 ≠ 合并会话状态**：`prependCookies` 只按完整 Set-Cookie 字符串去重；同名不同值的 Set-Cookie 会两条都 append，浏览器后写覆盖先写。因此 cookie session 的「读—改—写」必须在同一 loader/action 内完成，或把会话写口收敛到唯一入口；
- **`Cache-Control` 没有这种待遇**：loader 里 `return json(data, { headers: { "Cache-Control": ... } })` 的头只进 `loaderHeaders`，最终响应是否携带它取决于你的 `headers()` 导出有没有把它取出来（2.1）——「我明明设了缓存头」类 bug 大多死在这里；
- 错误路径同样聚合：loader 抛出的 Response 头以 `errorHeaders` 形式进入渲染边界路由的 `headers()`，且其 Set-Cookie 在叶子渲染路由自动保留（`error-boundaries.md` 的状态码视角）。

聚合的三个边界：

1. **只有本次实际执行的路由贡献头**：single fetch 下 `loaderHeaders` 只含 `_routes` 选中、真正执行的 loader，被过滤掉的不贡献；
2. **同名 cookie last-wins**：同名不同值的 Set-Cookie 会全部进响应，浏览器按后写覆盖先写采用最后一条；
3. **`headers()` 的 Set-Cookie 一起 append**：`headers()` 返回的 Set-Cookie 与 loader/action 的 Set-Cookie 一起追加，只做字符串去重、语义不合并。

### 1.4 Set-Cookie 的时机陷阱：流一旦开始，头已发出

**结论**：HTTP 响应头只在响应开始时发送一次——**一旦响应体（HTML 或流式数据）开始下发，就不能再改头**。在 Remix 里这变成两个具体陷阱：

1. **流式渲染之后**：文档请求开了 `defer`/single fetch 流式后，`entry.server.tsx` 的 `handleRequest` 把响应 pipe 出去的那一刻头就定了。loader 的头必须在此之前由框架收齐合并——框架保证了「所有 loader 完成后才定头」，但**你自己**若把「Set-Cookie」寄托在流内补发的代码上（如自定义 `handleDataRequest`/流回调里改头），会在生产静默失效（SSR 管线见 [ssr-hydration-and-streaming.md](ssr-hydration-and-streaming.md)）；
2. **多存储同时 commit**：两个 loader 分别 `commitSession`（不同 cookie 名）时，两条 Set-Cookie 都必须进同一响应——自动聚合（1.3）负责追加；但同名 session cookie 的后写会覆盖先写，写口要收敛。若你在 `entry.server` 自定义实现里手动重建 `Headers` 又漏掉 `Set-Cookie` 拆分逻辑，就会丢 cookie。自定义 entry 时逐条 `headers.getSetCookie()` 处理，不要 `headers.get("Set-Cookie")` 一把抓（多条 cookie 会被逗号拼接破坏）。

**实践/追问**：排查「登录成功但没种上 cookie」：① 确认 `commitSession` 的返回值放进了响应头（loader/`action`/`redirect` 的 `headers` 字段）；② 确认该请求是文档请求或 single fetch——classic 数据请求各响应自带头，问题多出在「头设在了 A 响应、页面读的是 B 响应后的状态」；③ 确认没有自定义 entry 吞掉 Set-Cookie；④ 确认 cookie 名没被部署平台剥离（4.4 的 `__` 前缀平台语义）。

---

## 2. headers 导出与缓存：合并语义、Cache-Control、ETag、CDN 协同

### 2.1 headers 导出的合并语义

**结论**：路由模块可导出 `headers` 函数，签名 `({ actionHeaders, errorHeaders, loaderHeaders, parentHeaders })`；**最终响应的非 Set-Cookie 头 = 渲染链上最深（含边界路由）的 `headers()` 返回值**——不自动合并、父头不自动叠加，只有 `parentHeaders` 被传进来供你手动合并。

```ts
import type { HeadersFunction } from "@remix-run/node"; // RR7+：从 react-router 导入类型

export const headers: HeadersFunction = ({ loaderHeaders, parentHeaders }) => ({
  // loader 响应头由你决定怎么用：数据往往比路由模块更知道缓存期该多长
  "Cache-Control": loaderHeaders.get("Cache-Control") ?? parentHeaders.get("Cache-Control") ?? "no-store",
});
```

| 入参 | 内容 | 典型用途 |
| --- | --- | --- |
| `parentHeaders` | 父路由 `headers()` 的返回值（逐层下传） | 取两者更保守的 `Cache-Control` |
| `loaderHeaders` | 本路由 loader 返回的 Response 头 | 数据驱动的缓存期、ETag 透传 |
| `actionHeaders` | 本路由 action 返回的 Response 头 | 提交相关头（如提交后限流提示头） |
| `errorHeaders` | 抛出 Response 渲染边界时的头 | 子路由抛 4xx 时父边界仍能带上其头 |

合并规则与官方建议：

- **最深者胜（deepest wins）**：`/users/123/profile` 三个嵌套路由都有 `headers` 时，只有 `users.$userId.profile.tsx` 的返回值生效；子路由没有导出则向上回退，直到找到有导出的祖先；
- 由此得到官方点名的脚炮：「不要在子路由给出比父路由更激进的 `Cache-Control`」——Remix 原话是 "Remix has given you a huge gun with which to shoot your foot"。官方推荐两条出路：**只在叶子路由定义 headers**（可直访的布局都配 index 路由），或用 `parse-cache-control` 取父子更保守值（2.3）；
- 全局兜底头（`X-Frame-Options`、`Content-Security-Policy` 等）放 `entry.server.tsx` 的 `handleRequest` 里设置——注意它只作用**文档请求**，数据请求要用 `handleDataRequest`（v2 classic）或收敛进 `headers()`（single fetch/RR7+，见 [vite-and-engineering.md](vite-and-engineering.md) 的 entry 定制）。

### 2.2 Cache-Control 实践表

**结论**：按「内容是否含个性化状态」划第一条分界线——登录态页面一律不进任何共享缓存，公开内容页才谈 `s-maxage`/`stale-while-revalidate`。

| 内容类型 | 推荐头 | 说明 |
| --- | --- | --- |
| 含登录态/个性化 HTML | `private, no-store` | 任何缓存都不许存；`private` 还挡住共享缓存 |
| 公开内容页（列表/详情/文章） | `public, max-age=0, s-maxage=300, stale-while-revalidate=86400` | 浏览器每次再验证，CDN 缓存 5 分钟、过期后先回旧值再后台刷新 |
| 客户端导航数据请求（single fetch `.data`） | 与所属页面一致，经 `headers()` 统一给出 | 1.2：single fetch 后两类请求共用一套决策 |
| 公开且低频变化的数据接口 | `public, max-age=60` | 短 TTL，牺牲新鲜度换吞吐 |
| 构建产物静态资源 | `public, max-age=31536000, immutable` | 指纹文件名的资源可永久缓存（通常由静态托管层处理，非 loader） |

三个必考细节：

- `s-maxage` **只作用于共享缓存**（CDN/反向代理），浏览器只看 `max-age`；写成 `s-maxage=3600` 而没有 `max-age=0`，浏览器仍会自行缓存——「为什么用户刷新看不到更新」多半是这个；
- `stale-while-revalidate` 允许缓存过期后**先回旧值、后台异步刷新**，是「内容页 + CDN」组合的默认良配；`immutable` 则告诉浏览器重验证都不必做；
- 这些头在 Remix 里只是普通字符串——框架不解析、不校验、不帮你保守化，写错值的行为由浏览器/CDN 决定。

### 2.3 保守合并：取父子更小的 max-age

**结论**：嵌套路由各层数据动态性不同时，官方示例的模式是解析父子 `Cache-Control` 取**更保守**（更小 `max-age`）的值——宁可少缓存，不可串数据。

```ts
import type { HeadersFunction } from "@remix-run/node";
import parseCacheControl from "parse-cache-control";

export const headers: HeadersFunction = ({ loaderHeaders, parentHeaders }) => {
  const loaderCache = parseCacheControl(loaderHeaders.get("Cache-Control"));
  const parentCache = parseCacheControl(parentHeaders.get("Cache-Control"));

  // take the most conservative between the parent and loader, otherwise
  // we'll be too aggressive for one of them.
  const maxAge = Math.min(loaderCache["max-age"], parentCache["max-age"]);

  return { "Cache-Control": `max-age=${maxAge}` };
};
```

**边界**：这个模式要求每一层 loader 都给出可解析的 `Cache-Control`，缺一层就 `NaN`。工程上更省心的仍是官方建议——布局层不导出 `headers`、只在叶子路由管缓存。

### 2.4 ETag/If-None-Match：loader 里手写 304

**结论**：Remix 不代管条件请求——要 304 就在 loader 里自己算 ETag、比对 `If-None-Match`、返回 304 Response。这对「大列表/重计算」的数据请求收益直接：省的是响应体与下游计算，不是请求本身。

```ts
import { createHash } from "node:crypto";
import { json } from "@remix-run/node";
// RR7+（single fetch）：用 data() 替代 json()，其余不变

export async function loader({ request }: LoaderFunctionArgs) {
  const courses = await getCourseList();          // 重计算/大列表
  const body = JSON.stringify(courses);
  const etag = `W/"${createHash("sha256").update(body).digest("base64url")}"`;

  if (request.headers.get("If-None-Match") === etag) {
    // 304 不允许携带响应体
    return new Response(null, { status: 304, headers: { ETag: etag } });
  }
  return json(courses, { headers: { ETag: etag } });
}
```

**边界与代价**：

- **fetch 也会参与 HTTP 缓存**：`fetch` 默认遵循 HTTP 缓存，可缓存响应过期后浏览器会自动发条件请求；Remix 的数据请求通常没有缓存头、因而未被缓存，这才是它「看起来不参与条件请求」的真实原因——loader 手写 ETag 的主要受益方仍是 CDN 与文档请求；
- 算 ETag 本身有成本：哈希前先要序列化全量数据，「序列化 + 哈希」比「直接返回」还贵时（小列表），304 不划算；
- 304 响应与 ETag 头同样要过 `headers()` 合并（文档请求），别在导出里把它覆盖掉。

### 2.5 CDN 协同：四个高频易错点

**结论**：Remix 的缓存模型是「loader 给头、CDN 执行」——但 CDN 按自己的规则解读头，以下四个错位最常见：

| 易错点 | 现象 | 正解 |
| --- | --- | --- |
| 私有页误配 `public`/无 `private` | 登录用户的页面被 CDN 缓存后串给其他用户 | 个性化页一律 `private, no-store`；共享缓存可缓存的前提是响应与请求都无个性化 |
| 请求带 `Cookie` 头，CDN 直接绕过 | 配了 `s-maxage` 公开页命中率却为 0 | 会话 cookie 全站下发时，CDN 默认不缓存带 Cookie 的请求；要么把会话与内容分域/分路径，要么用 CDN 侧规则忽略 Cookie（需内容确实公开） |
| `Vary: Cookie` 滥用 | 每个用户的 cookie 值都不同 → 缓存键爆炸，命中率归零 | `Vary` 只对「值域有限」的头有意义；个性化内容的答案是 `private`，不是 `Vary` |
| 数据请求与文档请求混用一套 TTL | `.data`/`?_data=` 响应被 CDN 长缓存，页面 HTML 却是新的 | 数据请求单独决策（短 TTL/no-store），single fetch 的 `?_routes=` 已把重验范围放进 URL，通常无需 `Vary` 配合（以部署实测为准） |

**实践/追问**：上线前用 `curl -I` 分别打文档 URL 与 `.data` URL，核对两类响应的 `Cache-Control`、`Set-Cookie`、`CDN-Cache-Status`——这是「缓存问题排查三分钟出结论」的最小动作集。

---

## 3. Cookie：createCookie 与签名边界

### 3.1 createCookie：选项与默认值

**结论**：`createCookie(name, options)` 造出「逻辑 cookie 容器」：`serialize(value)` 产出 `Set-Cookie` 头、`parse(cookieHeader)` 解出值，两者都是 async。默认 `path: "/"`、`sameSite: "lax"`、**不签名**（源码默认 `secrets = []`，`isSigned === secrets.length > 0`）。

```js
import { createCookie } from "@remix-run/node"; // RR7+：from "react-router"

export const userPrefs = createCookie("user-prefs", {
  // 全部可选，可在 serialize 时按次覆盖：cookie.serialize(value, { sameSite: "strict" })
  maxAge: 604_800,      // 一周（秒）；maxAge 与 expires 同时给出时 Max-Age 优先
  httpOnly: true,       // JS 不可读，防 XSS 窃取
  sameSite: "lax",      // 默认值；跨站 POST 不携带
  secure: true,         // 仅 HTTPS
  secrets: ["s3cret1"], // 有 secrets 即自动签名
  path: "/",
});
```

| 选项 | 作用 | 备注 |
| --- | --- | --- |
| `secrets` | HMAC 签名密钥数组；`serialize` 用第一个签名，`parse` 依次尝试全部 | 轮换见 3.3；**不存在 `sign` 布尔选项**——签名由 secrets 是否非空驱动（常见误记，源码 `CookieOptions` 无此项） |
| `expires` | 绝对过期时间 | 官方警告：建在模块顶层的 `new Date(Date.now() + …)` 只随部署更新，框架会对这种写法发一次性警告（源码 `warnOnceAboutExpiresCookie`） |
| `maxAge` | 相对过期（秒） | 优先于 `expires` |
| `domain` | 生效域 | 设置后放弃 `__Host-` 前缀资格（6.3） |
| `httpOnly`/`secure`/`sameSite`/`path` | 标准属性 | 语义以 MDN 为准，Remix 透传 |

值编码机制（源码 `encodeCookieValue`）：`JSON.stringify` → 百分号编码 → base64 →（有 secrets 时）HMAC 签名。**推论**：cookie 值是 JSON，任何可序列化值都能放，但总量受浏览器 4KB 限制；对象签名失败/解析失败时 `parse` 返回 `null`（JSON 坏了返回 `{}`），调用方要按可空处理。

### 3.2 会话 cookie 与持久 cookie

**结论**：不设 `expires`/`maxAge` 就是会话 cookie（浏览器关闭即失效），设了就是持久 cookie——登录「记住我」开关就是这一个字段的选择。

```js
// 同一容器，按次决定生命周期
await userPrefs.serialize({ theme: "dark" });                        // 会话 cookie
await userPrefs.serialize({ theme: "dark" }, { maxAge: 604_800 });   // 持久 cookie
```

- `expires: new Date("2030-01-01")` 这种**固定日期**等价于「所有用户同时过期」，生产别用；
- 服务端无法主动让一个纯 cookie「提前失效」——只能轮换 `secrets`（旧值签名验证失败整体作废，颗粒度过粗）或改值。需要「服务端说了算的失效」就该换 session 存储方案（第 4 章）。

### 3.3 签名 cookie 的防篡改边界：只防改，不防抄、不防重放

**结论**：`secrets` 签名保证的是**完整性**（内容未被第三方篡改）与**可轮换性**；它**不加密**（内容 base64 任何人可读）、**不防重放**（原样拷贝整个 cookie 依旧有效）、**不防注销**（服务端没有状态可吊销）。

| 能防 | 不能防 | 对策 |
| --- | --- | --- |
| 用户手改 cookie 值（`userId=1` → `userId=2`） | 抄走整条 cookie 在别处重放（会话窃取） | 传输层 `secure`；高敏操作二次校验；缩短有效期 |
| 内容被篡改后签名对不上（`parse` 返回 `null`） | 内容本身泄露（未加密） | 敏感数据不进 cookie；httpOnly 挡 XSS 读取 |
| 旧密钥签的旧 cookie（轮换期内仍可用） | 泄露的密钥（所有签名全作废） | 密钥不进代码库（6.4）；泄露即全量轮换 + 强制重登 |

轮换机制（官方文档口径）：新密钥**加在数组前面**——`secrets: ["n3wsecr3t", "olds3cret"]`；`serialize` 永远用第一个签新 cookie，`parse` 依次尝试旧密钥、老用户无感迁移，等旧 cookie 自然过期后删掉旧密钥。

### 3.4 cookie 在 loader/action/headers 三处的用法

**结论**：读 cookie 在 loader/action 里 `request.headers.get("Cookie")` + `cookie.parse()`；写 cookie 是「产出 `Set-Cookie` 头、放进响应的 `headers`」——三个位置都收：

```js
// loader：读取 + 放进数据响应
export async function loader({ request }: LoaderFunctionArgs) {
  const prefs = (await userPrefs.parse(request.headers.get("Cookie"))) ?? {};
  return json({ theme: prefs.theme ?? "light" });
}

// action：改值 + 随提交响应写回
export async function action({ request }: ActionFunctionArgs) {
  const prefs = (await userPrefs.parse(request.headers.get("Cookie"))) ?? {};
  return json({ ok: true }, {
    headers: { "Set-Cookie": await userPrefs.serialize({ ...prefs, theme: "dark" }) },
  });
}

// redirect 时同样带 headers
throw redirect("/done", {
  headers: { "Set-Cookie": await userPrefs.serialize({ done: true }) },
});
```

- 文档请求下这条 `Set-Cookie` 会经 1.3 的自动聚合进最终响应；classic 数据请求下直接进那条数据响应；
- 官方建议把 cookie 实例定义在 `*.server.ts` 文件里再 import——借编译器把它从浏览器 bundle 剪掉（深挖见 [vite-and-engineering.md](vite-and-engineering.md) 的服务端专属代码处理）。

---

## 4. Session：三种内置存储与 flash 模式

### 4.1 存储位置与适用场景对照

**结论**：Remix 的 session 有两族——**cookie session**（全部状态在签名 cookie 里，无服务端存储）与 **server session**（cookie 只放 session id，状态在服务端）。选型就一个问题：**失效控制权归谁**。

| 存储 | 状态在哪 | 体积 | 服务端吊销 | 部署约束 | 适用 |
| --- | --- | --- | --- | --- | --- |
| `createCookieSessionStorage` | 签名 cookie | ≤4KB（超限 `commitSession` 抛错） | ❌ 注销不即时失效 | 无（边缘友好） | 低敏偏好、无状态边缘部署、轻量登录态 |
| `createMemorySessionStorage` | 进程内存 | 不限 | ✅ 但重启即失 | 官方明示**仅开发用** | 本地调试 |
| `createFileSessionStorage` | 磁盘文件 | 不限（>4KB 场景官方点名） | ✅ 删文件即吊销 | 需可写持久盘（Node/Deno；serverless 通常要额外配置） | 传统 Node 服务器 |
| `createWorkersKVSessionStorage` | Cloudflare KV | KV 限制内 | ✅ | Cloudflare | 边缘部署 |
| `createArcTableSessionStorage` | DynamoDB | 表内 | ✅ | Architect | AWS |
| `createSessionStorage`（自定义） | 任意（实现 `createData`/`readData`/`updateData`/`deleteData`） | 任意 | ✅ 自己实现 | 自管 | DB session、Redis 等主流生产解 |

三种主流方案统一返回 `{ getSession, commitSession, destroySession }`，官方建议集中定义在 `app/sessions.server.ts`。**版本注记**：RR7+ 这些工厂改从 `react-router` 导入（文件/平台存储依赖运行时提供），API 形状不变。

### 4.2 session API：没有中间件替你 commit

**结论**：session 对象是纯键值容器——`get`/`set`/`has`/`unset`/`flash`；`getSession(request.headers.get("Cookie"))` 从请求解出会话，`commitSession(session)`/`destroySession(session)` 产出 `Set-Cookie` 头。**框架没有自动写回**：每次修改都必须 `commitSession` 并把返回值放进响应头，漏一次丢一次（官方原话强调这不同于 Express 那类自动 commit 的中间件模型）。

```ts
import { createCookieSessionStorage } from "@remix-run/node"; // RR7+：from "react-router"

type SessionData = { userId: string };
type FlashData = { error: string };

export const { getSession, commitSession, destroySession } =
  createCookieSessionStorage<SessionData, FlashData>({
    cookie: {
      name: "__session",
      httpOnly: true,
      maxAge: 60 * 60 * 24 * 7,
      path: "/",
      sameSite: "lax",
      secrets: [process.env.SESSION_SECRET!],
      secure: true,
    },
  });
```

两个源码级细节：

- cookie session 未配置 `secrets` 时框架会在运行时警告（源码 `sessions.ts#warnOnceAboutSigningSessionCookie`）——未签名的 session cookie 等于把「登录态」交给任何人可改的明文；
- cookie session 里 cookie 本身就是真相源，没有服务端 session id——要追踪唯一会话得自己 `session.set("id", …)`。

### 4.3 flash message：POST → redirect → 读一次即焚

**结论**：`session.flash(key, value)` 写入「下一次请求被读走即删」的值，是 PRG（Post/Redirect/Get）链路上带提示的标准做法——action 处理提交、flash 带上结果、redirect 到目标页、目标页 loader 读出展示。

```ts
// action：删除课程 → flash 结果 → redirect 回列表
export async function action({ request }: ActionFunctionArgs) {
  const session = await getSession(request.headers.get("Cookie"));
  const form = await request.formData();

  await archiveCourse(form.get("courseId") as string);
  session.flash("courseMessage", "课程已归档");

  return redirect("/courses", {
    headers: { "Set-Cookie": await commitSession(session) }, // flash 也要 commit！
  });
}

// /courses 的 loader：读走即焚
export async function loader({ request }: LoaderFunctionArgs) {
  const session = await getSession(request.headers.get("Cookie"));
  const message = session.get("courseMessage");
  return json(
    { message, courses: await getCourses() },
    { headers: { "Set-Cookie": await commitSession(session) } }, // 读 flash 后必须 commit 才会真正删掉
  );
}
```

**边界**：官方文档点名的竞态——嵌套路由下多个 loader 并行构建同一页面，若两个 loader 都读同一个 flash key，读与删会互相竞争。规则：**每个 loader 用自己的 flash key**，或保证整页只有一个 loader 读 flash。另外「读 flash 后要 commit」最易漏：不 commit 则 flash 下次请求还在，提示变常驻。

### 4.4 文件 session 的生产注意点

**结论**：`createFileSessionStorage({ dir, cookie })` 把状态写进 `dir` 下的文件、cookie 只带 session id——绕开 4KB 限制、可即时吊销，代价是**磁盘与拓扑**。

**安全前提**：v2.17.2 修复了未签名 cookie 导致 `createFileSessionStorage` 越权读文件的问题——文件存储必须配置 `cookie.secrets`（否则 cookie 里的 session id 可被伪造，进而读写任意会话文件）。

| 注意点 | 说明 |
| --- | --- |
| 磁盘清理 | 过期 session 文件不会自动清理（cookie 过期后文件仍在）；要用 session 过期时间做定时清扫，否则磁盘慢性泄漏 |
| 多实例不共享 | 本地磁盘跨机器不互通——负载均衡多实例下，A 实例建的会话 B 读不到；必须黏滞会话或换共享存储（DB/Redis/KV） |
| serverless 无持久 FS | 官方明示 serverless 平台通常没有持久文件系统，需要额外配置才有； Lambdas 各写各的盘等于没 session |
| 目录权限 | `dir` 必须可写；session 文件含登录态，目录权限与备份策略按敏感数据处理 |

**实践/追问**：生产主路径建议「cookie session 放不下的/要即时吊销的 → 自定义 `createSessionStorage` 接 DB 或 Redis」，文件存储留给单机自托管；cookie 里永远只放 id，状态在服务端——这就是「server session」的本质，Remix 只是把它做成了可插拔策略（`createSessionStorage` 四个回调与 cookie 过期时间的对应关系见官方 sessions 文档）。

---

## 5. 认证模式：cookie session 登录、JWT 存放、OAuth

### 5.1 cookie session 登录完整示例

**结论**：Remix 官方推荐 session-based 认证——登录 action 校验口令哈希、`session.set("userId", …)`、`commitSession` 写回；受保护路由的 loader 第一行 `requireUserId` 守卫，未登录 `throw redirect("/login")`。守卫是函数约定（v2 无 middleware；RR7.9+ 可用 middleware 收口到路由树，见 [philosophy-and-evolution.md](philosophy-and-evolution.md)）。

```ts
// app/auth.server.ts —— 守卫 + 口令校验
import { redirect } from "@remix-run/node";
import bcrypt from "bcryptjs";
import { getSession, commitSession, destroySession } from "~/sessions.server";

export async function requireUserId(request: Request): Promise<string> {
  const session = await getSession(request.headers.get("Cookie"));
  const userId = session.get("userId");
  if (!userId) throw redirect("/login");
  return userId;
}

export async function login(username: string, password: string) {
  const user = await db.user.findUnique({ where: { username } });
  if (!user) return null;                                  // 用户不存在与口令错误返回一致，防枚举
  const ok = await bcrypt.compare(password, user.passwordHash);
  return ok ? user : null;
}
```

```ts
// app/routes/login.tsx
import { json, redirect } from "@remix-run/node";
import { Form, useLoaderData } from "@remix-run/react";
import { getSession, commitSession } from "~/sessions.server";
import { login } from "~/auth.server";

export async function loader({ request }: LoaderFunctionArgs) {
  const session = await getSession(request.headers.get("Cookie"));
  if (session.has("userId")) return redirect("/");
  const error = session.get("error");                       // 读走 action 留下的 flash
  return json({ error }, { headers: { "Set-Cookie": await commitSession(session) } });
}

export async function action({ request }: ActionFunctionArgs) {
  const session = await getSession(request.headers.get("Cookie"));
  const form = await request.formData();
  const user = await login(form.get("username") as string, form.get("password") as string);

  if (!user) {
    session.flash("error", "Invalid username/password");    // 失败：flash + 回登录页
    return redirect("/login", { headers: { "Set-Cookie": await commitSession(session) } });
  }
  session.set("userId", user.id);                           // 成功：登录态落地
  return redirect("/", { headers: { "Set-Cookie": await commitSession(session) } });
}

export default function Login() {
  const { error } = useLoaderData<typeof loader>();        // 失败走 redirect + flash，error 由 loader 读出
  return (
    <Form method="post">
      <input name="username" required />
      <input name="password" type="password" required />
      <button>登录</button>
      {error ? <p role="alert">{error}</p> : null}
    </Form>
  );
}
```

```ts
// 登出：官方明确要求放在 action —— loader 属于 GET，会被预取/跨站触发，即 CSRF 攻击面
export async function action({ request }: ActionFunctionArgs) {
  const session = await getSession(request.headers.get("Cookie"));
  return redirect("/login", { headers: { "Set-Cookie": await destroySession(session) } });
}
```

官方文档在这段下的安全批注值得原文记住："It's important that you log out (or perform any mutation for that matter) in an `action` and not a `loader`."

### 5.2 token/JWT 的存放：HttpOnly cookie vs localStorage

**结论**：浏览器侧 token 只有一个安全答案——**HttpOnly cookie**；localStorage 能被任何 XSS 读走，这是无争议的对比题。真正的工程分歧在后端状态：无状态 JWT（网关自验签） vs 服务端 session（可吊销）。

| 方案 | XSS 防窃取 | CSRF 暴露面 | 服务端吊销 | 适用 |
| --- | --- | --- | --- | --- |
| JWT in HttpOnly cookie | ✅ JS 读不到 | 有（自动随请求发送，需 CSRF 对策） | 难（签发后即有效到过期；要吊销得维护黑名单） | 已有 JWT 网关的后端体系 |
| JWT in localStorage | ❌ 一个 XSS 脚本全拿 | 无（手动携带，跨站不可伪造请求携带） | 同上 | 仅当接受 XSS 即失守的取舍时 |
| 服务端 session + cookie（Remix 默认推荐） | ✅ | 有（同 cookie） | ✅ 删会话即失效 | 默认首选；5.1 即此方案 |

**BFF 是两种哲学的缝合点**：Remix 应用本身就是一层 BFF——把第三方 JWT 放在**服务端**（session 或服务端存储里），浏览器只见自己的会话 cookie；loader/action 在服务端把 Authorization 头加到对下游的调用上：

```ts
export async function loader({ request }: LoaderFunctionArgs) {
  const userId = await requireUserId(request);
  const token = await getTokenForUser(userId);        // 服务端取 token，永不下发浏览器
  const res = await fetch(`${process.env.API_URL}/orders`, {
    headers: { Authorization: `Bearer ${token}` },
  });
  return json(await res.json());                      // 只回数据，不回凭证
}
```

收益：浏览器面收敛为一条同源会话 cookie（好管、可吊销）；下游 token 不暴露给前端 JS；跨域/CORS 问题整体消失。代价：所有下游调用过一跳自家服务端。

### 5.3 OAuth 登录流程

**结论**：OAuth 在 Remix 里是「loader 负责跳、callback 路由负责换、session 负责落地」三段式——authorization 状态（state/nonce）本身放进 session，回调时比对防 CSRF。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant R as Remix 服务端
    participant P as OAuth Provider

    B->>R: GET /auth/github（登录按钮）
    R->>R: loader 生成 state，session.set("oauth:state", state)
    R-->>B: redirect(provider?client_id&redirect_uri&state)
    B->>P: 授权页 → 用户同意
    P-->>B: redirect(/auth/github/callback?code&state)
    B->>R: GET /auth/github/callback
    R->>R: loader/session 校验 state 与 session 中一致（防 CSRF）
    R->>P: POST access_token（code + client_secret，服务端完成）
    P-->>R: access_token + 用户信息
    R->>R: 查/建本地用户，session.set("userId", id)
    R-->>B: redirect("/", Set-Cookie: commitSession(session))
```

```ts
// app/routes/auth.github.callback.tsx（callback 路由骨架）
export async function loader({ request }: LoaderFunctionArgs) {
  const url = new URL(request.url);
  const code = url.searchParams.get("code");
  const state = url.searchParams.get("state");
  const session = await getSession(request.headers.get("Cookie"));

  if (!code || state !== session.get("oauth:state")) {
    return redirect("/login");                            // state 不匹配：直接拒绝
  }
  const profile = await exchangeCodeForUser(code);        // 服务端换 token + 拉用户
  const userId = await findOrUpsertUser(profile);
  session.unset("oauth:state");
  session.set("userId", userId);
  return redirect("/", { headers: { "Set-Cookie": await commitSession(session) } });
}
```

- callback 的**换 token 必须在服务端**（带 `client_secret`，永不进浏览器）——loader/action 天然满足；
- 用第三方库（如 remix-auth 生态）时落地机制相同：终点的 `success` 回调里仍是 `session.set + commitSession`；
- 开发期回调 URL 是 `http://localhost:3000/auth/xxx/callback`，provider 后台要配齐环境差异。

---

## 6. 安全清单：CSRF、XSS/CSP、cookie 属性、secret 管理

### 6.1 CSRF：v2 靠你自己，RR 7.12+ 进框架层

**结论**：**Remix v2.17.2 及以前没有内建 CSRF 保护**——官方立场是 SameSite cookie（默认 `lax`）挡住大部分跨站 POST，其余靠官方 recipe 自己做：**action 生成随机 token 存 session、表单埋隐藏字段、提交时比对**。这条 recipe 的价值不在代码量，而在理解 CSRF 的本质：攻击者能「让浏览器带上你的 cookie 发请求」，防的是「请求来源是否可信」，比对的是「服务端状态 vs 请求携带的凭证」。

```ts
// 生成（渲染表单的 loader）：token 存 session，值进表单
export async function loader({ request }: LoaderFunctionArgs) {
  const session = await getSession(request.headers.get("Cookie"));
  const csrf = crypto.randomUUID();
  session.set("csrf", csrf);
  return json({ csrf }, { headers: { "Set-Cookie": await commitSession(session) } });
}

// 校验（action）：表单 token 与 session token 比对
const form = await request.formData();
if (form.get("csrf") !== session.get("csrf")) {
  throw json({ message: "Invalid CSRF token" }, { status: 400 });
}
```

**版本归属（已对照 React Router changelog 核实）**：框架层的 action origin 校验自 RR 7.12.0 起就存在，时间线与 v2 的回填如下——

| 版本 | 内容 |
| --- | --- |
| RR **7.12.0**（2026-01-07） | UI route 的 action 提交做 origin 校验、拒绝外部源提交（#14708）；新增 `allowedActionOrigins` 配置放行指定外部源 |
| RR 7.13.0（2026-01-23） | 校验失败从 500 改为 **400**（#14737）；修正 `allowedActionOrigins` 的 glob 匹配（#14722） |
| RR 7.18.0 | CSRF 判定逻辑修复（官方称 "breaking bug fix"）：改为比对请求 URL 的 host 而非 HTTP 头——反代场景若适配器没把正确 host 写进请求 URL，需把内部 host 加进 `allowedActionOrigins`（`@react-router/serve`/`express` 未开 `trust proxy` 最易命中） |
| RR 8 | 默认启用 origin 校验（#15419） |

v2 侧同期回填了同一校验：**v2.17.3（2026-01-07）** 对 UI 路由的外部源提交做 origin 校验（"rejecting submissions to UI routes from external origins"）；**v2.17.5（2026-06-01）** 将校验扩展到 PUT/PATCH/DELETE document requests；**v2 没有 `allowedActionOrigins` 配置项**。

- SameSite 边界要会说清：`lax` 只挡**跨站非顶层导航的 POST**——同站子域、顶层 GET 导航携带、以及老浏览器不支持 SameSite 的场景都不在防护内，所以 RR 层校验与自定义 token 仍是纵深；
- **不要把 CSRF token 校验写在 loader 的守卫里跳过**：mutation 只允许发生在 action（5.1），GET 语义的请求永远不该有副作用——这条纪律本身就是 CSRF 防线的一半。

### 6.2 XSS 与 CSP：nonce 与 UNSAFE_ 前缀

**结论**：Remix 服务端渲染的 HTML 默认转义、`<Scripts>` 注入的框架脚本是主要白名单对象；上 CSP 时用 **nonce** 方案——`entry.server.tsx` 生成 nonce、写进 `Content-Security-Policy` 头、透传给 `<Scripts nonce={nonce}>`，框架内联脚本带上同一 nonce；第三方 `UNSAFE_` 前缀导出（如 `UNSAFE_DataRouterContext` 类内部上下文）是「不受 semver 承诺的内部 API」标记，依赖它们等于放弃升级保障，尤其是绕过正规 API 直接操作文档/路由上下文时会把 CSP 与 XSS 防线一起绕掉。

- nonce 的传递链是「响应头 ↔ DOM 属性」的一致性问题：头里允许的 nonce 必须与每个内联脚本标签上的 nonce 相同，任何一端写死/复用旧值都会整页被 CSP 拦截；
- `httpOnly` cookie 是 XSS 的止损（偷不走会话），不是 XSS 的防线（DOM 还是被篡改）——防线在 CSP + 输出转义 + 依赖治理。

### 6.3 cookie 属性安全组合

**结论**：登录态 cookie 的默认组合是 `HttpOnly + Secure + SameSite=Lax + Path=/`；能上 `__Host-` 前缀就上——它让浏览器**强制** Secure、Path=/、且**禁止** Domain 属性（杜绝子域写入同域 cookie）。

| 场景 | 组合 | 说明 |
| --- | --- | --- |
| 默认登录态 | `__Host-session; HttpOnly; Secure; SameSite=Lax; Path=/` | 浏览器层面锁定：仅 HTTPS、仅本路径、子域不可伪造 |
| 确需跨子域共享 | `Domain=.example.com`（放弃 `__Host-`） | 攻击面扩大到所有子域——任一子域被攻破即可写主站会话 cookie |
| 开发环境 | 本地 HTTP 下 `Secure` 与 `__Host-` 不可用 | `secure: false` 仅限 dev，用环境变量切换，别提交成默认值 |
| 第三方嵌入场景 | `SameSite=None; Secure` | 必须显式声明，否则现代浏览器默认按 Lax 处理直接不带 cookie |

平台注意：`__` 开头的 cookie 名在部分平台有特殊语义（如 Firebase Hosting 只透传 `__session`、剥离其他 cookie）——部署前查平台文档，别把「本地好使、线上 cookie 消失」的问题留到上线夜。

### 6.4 secret 管理

**结论**：签名密钥与 OAuth client secret 一律来自环境变量、不进代码库；`secrets` 是数组就是为了**轮换**——新密钥放最前，旧密钥留后面消化存量 cookie，全部存量过期后移除旧密钥。

- 密钥进过代码库就视为已泄露：历史、fork、CI 缓存都在，正确动作是立刻轮换而非删提交；
- 多环境（dev/staging/prod）密钥必须隔离，prod 密钥泄露的爆炸半径按「全量用户会话可伪造」评估；
- RR7/8 没有改变这些实践；变化的只是 import 来源与框架层多做的 origin 校验。

---

## 7. 高频追问集

**Q1：为什么 loader 里 Set-Cookie 有「时机陷阱」？**
期望答案：两层。① 合并层：文档请求的 `Set-Cookie` 由框架自动聚合所有 loader/action 的头（`getDocumentHeaders` + `prependCookies`），不需要也无法在 `headers()` 里手拼；classic 数据请求各响应自带头、`headers()` 根本不参与——同一个写法在两类请求下路径不同。② HTTP 层：响应一旦开始流式下发，头就已发出、不可再改——defer/single fetch 流式场景里任何「流内补 Set-Cookie」的设计都会静默失效。排查口诀：先看 cookie 设在哪个响应上，再看流是否已开。

**Q2：cookie session 与 server session 怎么选？**
期望答案：一句话——失效控制权归谁。cookie session（`createCookieSessionStorage`）状态全在签名 cookie：无服务端存储、边缘部署友好，但 ≤4KB、注销不能即时失效、每次 commit 都要 Set-Cookie；server session（file/KV/DB，cookie 只放 id）可随时吊销、体积不限，但多一跳存储与部署约束（文件存储多实例不共享、serverless 无持久盘）。默认低敏偏好用 cookie session，登录态+要登出即失效用 server session（生产常见落地是自定义 `createSessionStorage` 接 DB/Redis）。加分点：能说出 cookie session 的 cookie 本身是真相源、id 都要自己 set。

**Q3：JWT 放 cookie 还是 localStorage？**
期望答案：HttpOnly cookie，没有悬念——localStorage 被任何 XSS 读走，cookie 至少止损会话凭证。真正的权衡在 CSRF 与吊销：cookie 自动随请求发送，暴露面转向 CSRF（SameSite + RR7.12+ origin 校验 + token recipe）；无状态 JWT 难吊销，要即时吊销就回到服务端 session 或黑名单。高分答法是把「存放位置」与「凭证体系」两个变量分开：JWT 也应放 HttpOnly cookie，或干脆走 BFF——token 只活在我方服务端，浏览器只见自己的会话 cookie。

**Q4：CSRF 在 Remix 里要自己做吗？**
期望答案：按版本分层答。Remix v2（2.17.2 及以前）：是，框架零内建——默认 SameSite=lax 挡大头 + 官方 recipe（session 存 token、表单比对、mutation 只进 action）自己补；v2.17.3（2026-01-07）起回填 origin 校验，v2.17.5（2026-06-01）扩展到 PUT/PATCH/DELETE document requests，但 v2 没有 `allowedActionOrigins`。React Router 7.12.0（2026-01-07）起框架对 UI route 的 action 做 origin 校验、可配 `allowedActionOrigins`（7.13.0 把失败从 500 改 400、修正 glob，7.18.0 修复反代 host 判定、RR8 默认启用）；但它校验的是「来源」，SameSite 失效场景（老浏览器、同站子域）仍需 token 类纵深。维护 v2 存量尤其要强调「没有免费午餐」。

**Q5：Cache-Control 与 session 会冲突吗？**
期望答案：会，而且是最危险的缓存错配——个性化页面被共享缓存。会话页响应通常带 `Set-Cookie`/依赖 `Cookie` 请求头，若再标了 `public` 或没标 `private`，CDN 可能把 A 用户的页面缓存给 B 用户（数据串号事故）。规则：有登录态一律 `private, no-store`；公开页才允许 `s-maxage`。配套细节：`Vary: Cookie` 不是解药（cookie 值域无限，缓存键爆炸），正确分层是「公开内容走 CDN 缓存、个性化区块走数据请求/客户端补齐」。顺带能说出 deepest-wins 合并下「子路由覆盖父路由缓存头」这个 Remix 特有的脚炮。

**Q6：headers 导出为什么「最深者胜」？怎么避免父子的缓存头打架？**
期望答案：嵌套路由一次渲染对应一个响应，多个 `headers()` 必须决胜——Remix 选了「渲染链最深（含边界路由）的返回值」这条简单规则，父头只经 `parentHeaders` 传入供手动合并。避免打架的官方推荐：只在叶子路由定义 headers（可直访布局都配 index 路由）；必须分层时用 `parse-cache-control` 取父子更保守的 `max-age`。要能对比：Set-Cookie 自动聚合（仅按完整字符串去重、同名 last-wins，不等于合并会话状态），其余头不聚合——这条不对称是源码 `getDocumentHeaders` 里的显式设计。

---

## 8. 参考资料

**官方文档**

- Remix v2 Cookies：<https://v2.remix.run/docs/utils/cookies/>（createCookie 选项、secrets 轮换、parse/serialize）
- Remix v2 Sessions：<https://v2.remix.run/docs/utils/sessions/>（五种内置存储、flash、登出必须在 action、4KB 限制与竞态警告）
- Remix v2 Route headers：<https://v2.remix.run/docs/route/headers/>（签名、deepest-wins、parentHeaders、parse-cache-control 示例、entry.server 全局头与 handleDataRequest）
- Remix v2 Single Fetch：<https://v2.remix.run/docs/guides/single-fetch>（`headers()` 同时作用于文档与数据请求、`.data`/`?_routes=` 请求形态、缓存行为迁移警告）
- React Router changelog（CSRF 版本归属）：v7.12.0/#14708、v7.13.0/#14737/#14722、v7.18.0、RR8/#15419，见 <https://reactrouter.com/changelog>；Remix v2 changelog（v2.17.3 回填 origin 校验、v2.17.5 扩展方法范围）：<https://github.com/remix-run/remix/blob/v2/CHANGELOG.md>
- React Router Framework Mode（cookie/session 工具并入 `react-router` 包）：<https://reactrouter.com/start/essential>

**源码锚点（均已对照 GitHub tag `remix@2.17.5` 核实路径与导出）**

- `@remix-run/react/components.tsx#Form`、`components.tsx#useFetcher`：Form（`React.forwardRef`）与 useFetcher 包装的所在文件
- `@remix-run/server-runtime/cookies.ts#createCookieFactory`：cookie 构造（公开 API `createCookie` 由 runtime 注入 sign/unsign 后导出）；同文件 `CookieOptions`（确认**无 `sign` 布尔选项**，签名由 `secrets` 驱动）、`encodeCookieValue`（JSON + base64 + HMAC 编码链）
- `@remix-run/server-runtime/sessions.ts#Session`、`#createSessionStorageFactory`、`#warnOnceAboutSigningSessionCookie`：session 接口与「未签名会话 cookie」运行时警告
- `@remix-run/server-runtime/sessions/cookieStorage.ts#createCookieSessionStorageFactory`：cookie session 实现
- `@remix-run/node/sessions/fileStorage.ts#createFileSessionStorage`：文件存储实现（源码包目录为 `packages/remix-node/`，公开导入名为 `@remix-run/node`）
- `@remix-run/server-runtime/headers.ts#getDocumentHeaders`、`#prependCookies`：文档请求 Set-Cookie 自动聚合与去重的实现
- 内存存储实现为 `createSessionStorageFactory` 的绑定（内存 Map），未在文件级逐一核实，按包级锚点对待

**兄弟专题**：[Remix 常见面试题总结](summary.md)、[哲学与演进](philosophy-and-evolution.md)、[loader/action 数据流](loader-action-data-flow.md)、[表单与乐观 UI](forms-fetchers-optimistic-ui.md)、[SSR 与流式](ssr-hydration-and-streaming.md)、[错误边界](error-boundaries.md)、[Vite 与工程化](vite-and-engineering.md)、[选型对比](remix-vs-nextjs-selection.md)

---

## 附：一页速记

**模型层**

1. loader 进标准 `Request`、出标准 `Response`；框架不内建数据缓存，`Cache-Control`/`ETag` + CDN 就是缓存层。
2. 两类请求：文档请求（HTML）与数据请求。classic 每 loader 一个 `?_data=` 响应、`headers()` 不参与；single fetch 合并成 `.data` 单请求、`headers()` 两类通吃、`?_routes=` 把 revalidation 留在 URL。
3. Set-Cookie 与其余头不对称：文档请求里 cookie 自动聚合、仅按完整字符串去重（同名 last-wins，不是会话合并；`getDocumentHeaders`），其余头只认最深 `headers()` 的返回值。
4. 流一开始头就发完——流内补 Set-Cookie 必然失效。

**headers 与缓存**

5. `headers({ actionHeaders, errorHeaders, loaderHeaders, parentHeaders })`；deepest wins；父子打架取更保守 `max-age` 或干脆只写在叶子路由。
6. 登录态页 `private, no-store`；公开页 `max-age=0, s-maxage, stale-while-revalidate`；`s-maxage` 只管共享缓存；`Vary: Cookie` 不是解药。
7. 304 要自己写：loader 算 ETag、比对 `If-None-Match`、返回无 body 的 304 Response；浏览器只对文档导航自动条件请求。

**Cookie**

8. `createCookie`：默认 `path=/`、`sameSite=lax`、不签名；签名由 `secrets` 驱动（**没有 `sign` 选项**），值是 JSON+base64，4KB 封顶。
9. 签名防篡改不防重放/不保密/不防注销；轮换 = 新密钥放数组最前，`serialize` 用第一个、`parse` 尝试全部。
10. `maxAge` 优先于 `expires`；模块顶层写死 `expires` 会被框架警告。

**Session 与认证**

11. 存储选型一句话：失效控制权归谁。cookie session（≤4KB、不可吊销、边缘友好）vs file/KV/DB session（可吊销、有部署约束）；memory 仅开发用。
12. 每次改 session 都要 `commitSession` 并放进响应头；flash 读一次即焚，**读后也要 commit**；嵌套路由下每 loader 一个 flash key。
13. 登录：action 验 `bcrypt.compare` → `session.set("userId")` → `commitSession` → redirect；守卫 `requireUserId` 放 loader/action 第一行。
14. 登出与一切 mutation 只进 action（loader 是 GET = CSRF 面）；token/JWT 放 HttpOnly cookie，最稳是 BFF——token 只活在我方服务端。
15. OAuth 三段式：loader 生成 state 进 session 并跳 provider → callback 校验 state、服务端换 token → session 落地。

**安全**

16. CSRF：v2.17.2 及以前零内建（SameSite + session token recipe 自己补）；v2.17.3 回填 origin 校验、v2.17.5 扩到 PUT/PATCH/DELETE document requests（v2 无 `allowedActionOrigins`）；RR 7.12.0 起框架 origin 校验 + `allowedActionOrigins`，7.13.0 改 400，7.18.0 修反代 host 判定，RR8 默认启用。
17. 登录态 cookie 组合：`__Host-` 前缀 + HttpOnly + Secure + SameSite=Lax + Path=/；跨子域才用 `Domain`（放弃 `__Host-`）。
18. secret 只来自环境变量；进过代码库即视为泄露，立刻轮换。

**一句话**

> Remix 把缓存与会话从「框架魔法」降维成「HTTP 语义」：你要能说清每条头进的是哪个响应（文档还是数据、流前还是流后）、每条 cookie 谁能读谁能改谁可吊销——框架只搬运不兜底，正确性就是你的 KPI。
