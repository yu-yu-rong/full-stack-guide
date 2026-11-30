# loader 与 action 数据流：执行模型、重新校验与并发导航

> 一句话概括：Remix 把「数据从哪来、什么时候重新取、并发导航怎么取舍」做成了路由器的职责——loader 只在服务端执行、导航时自动发数据请求并自动取消过期的请求、写操作归 action、action 之后按默认规则重新校验全部页面数据；把这套执行模型讲清楚，Remix 的数据流就全部讲清楚了。

预计阅读时间：大约 75 分钟

所属主题：[Remix 常见面试题总结](summary.md)

**版本基线**：本文以 Remix v2（最终维护版线 2.17.x，最终发布 2.17.5）为 API 基线。Remix v2 已于 2026-06-17 随 React Router v8 发布宣布 EOL（官方原话："we are officially marking React Router v6 and Remix v2 as End of Life (EOL) so they will no longer be receiving security updates"），其框架特性已合并进 React Router 7+ Framework Mode（v7 2024-11-22 发布；v8 2026-06-17 发布）；Remix 3 是不基于 React 的新框架（2026-08-31 RC，2026-10-01 发布 3.0.0），涉及处单独注明。一处与常见说法不同的事实需要先纠正：**Client Data APIs（`clientLoader`/`clientAction`/`HydrateFallback`）不是 RR7 首创**——Remix v2 已提供：Client Data 能力于 v2.4.0（2023-12-13）引入，SPA Mode 能力线 v2.5.0（2024-01-11）以 unstable 形式加入、v2.7.0（2024-02-20）转正。源码锚点用 `包名/路径#导出名` 形式，对照 GitHub remix-run/remix tag `remix@2.17.5`（`@remix-run/router` 数据路由核心、`packages/remix-server-runtime/data.ts`、`packages/remix-react/components.tsx` 等），关键处注明 RR7/8 对应写法（RR7 的 `Route.LoaderArgs`/`Route.ClientLoaderArgs` 类型化、RR8 移除 `AppLoadContext` 改用 RouterContextProvider）。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.2、2.1、4、8 | loader 在哪执行、`useLoaderData` 怎么用、哪些时机数据会重新取、URL 状态怎么写 |
| 中级（1~3 年） | 全部，重点 1.3~1.5、2.2、3、5 | 跨网络类型与反序列化、BFF/`AppLoadContext`、`shouldRevalidate` 签名、并发导航与取消 |
| 高级（3 年+） | 1.5、2.2~2.3、3.1、7、8 | single fetch 下的 revalidate 语义变化、数据请求级中断与幂等、Client Data APIs 的执行时序 |
| 选型/架构 | 1.4、2.3、4、7、8 Q5、9 | BFF 边界与密钥治理、loader 与客户端取数库的分工、RR7/8 迁移口径 |

目录：

1. loader 语义：只在服务端执行的数据函数
2. 执行时机与重新校验（revalidation）
3. 并发导航与取消：路由器级别的竞态治理
4. URL 即状态：searchParams 驱动的数据流
5. 跨路由读数据：`useRouteLoaderData`/`useMatches`/`useOutletContext`
6. redirect、redirectDocument 与 data()
7. Client Data APIs：`clientLoader`/`clientAction`/`HydrateFallback`
8. 高频追问集
9. 参考资料

---

## 1. loader 语义：只在服务端执行的数据函数

### 1.1 两种触发路径：document request 与 `?_data=` 数据请求

**结论**：loader 是路由模块导出的服务端数据函数，**只在服务端执行**。它有两种触发路径：首次访问走 SSR 文档请求（document request），之后的客户端导航由 Remix 从浏览器发 `fetch` 调服务端 loader——默认模式下每个需要数据的路由一个 `?_data=` 请求，开启 single fetch 后聚合为一个 `.data` 请求。

官方 loader 文档的原话就是这条铁律：

> "This function is only ever run on the server. On the initial server render, it will provide data to the HTML document. On navigations in the browser, Remix will call the function via `fetch` from the browser."（v2.remix.run/docs/route/loader）

**机制**（两种触发路径的完整时序）：

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as Remix 服务器
    Note over B,S: 路径一：首次访问（document request）
    B->>S: GET /invoices/123（HTML 文档请求）
    S->>S: 匹配链上所有 loader 并行执行（root → 父 → 叶）
    S->>B: HTML 文档（loader 数据已序列化进文档）
    Note over B: hydrateRoot 水合，首屏无需再发数据请求
    Note over B,S: 路径二：客户端导航（CSR）
    B->>B: 点击 <Link to="/invoices/124">
    B->>S: GET /invoices/124?_data=routes%2Finvoices.%24invoiceId
    Note over S: 只执行服务端 loader，不做任何渲染
    S->>B: JSON 响应（single fetch 下为 turbo-stream）
    B->>B: 已水合的 React 树用新数据重渲染
```

- **`?_data=` 请求由路由器自动构造**：源码在 `@remix-run/react`（`packages/remix-react/links.ts#getDataLinkHrefs`）：`searchParams.set("_data", match.route.id)`——route id（如 `routes/invoices.$invoiceId`）经 `URLSearchParams` 序列化后 `/` → `%2F`、`$` → `%24`，即 `?_data=routes%2Finvoices.%24invoiceId`；该链接同时以 `<link rel="prefetch" as="fetch">` 形式服务预取。只为 `hasLoader && !hasClientLoader` 的路由生成数据请求；
- **默认模式一个路由一个请求**：官方 single fetch 文档原话——"Remix will make a single HTTP call to your server on client-side transitions, **instead of multiple HTTP calls in parallel (one per loader)**"；
- **single fetch（`future.unstable_singleFetch`，v2.9.0 引入；`future.v3_singleFetch`，v2.13.0 稳定）聚合为一个请求**：形如 `GET /a/b/c.data?_routes=routes/a,routes/b`，序列化改用 turbo-stream（见 2.3）；
- 服务端侧的入口是 `@remix-run/server-runtime`（`packages/remix-server-runtime/data.ts#callRouteLoader`）：调用用户 loader 前会把 `_data`/`_routes`/`index` 等路由器内部参数从 request 上剥掉，再带上 `context` 与 `params` 调用。

React Router 7/8 Framework Mode 沿用同一语义，官方文档表述几乎逐字相同："When server rendering, `loader` is used for both initial page loads and client navigations. Client navigations call the loader through an automatic `fetch` by React Router from the browser to your server."（reactrouter.com/start/framework/data-loading）——RR7 的数据请求格式即 single fetch 的 `.data` 形态。

**边界与代价**：

- loader 与组件渲染是两个阶段、两次「机器上的执行」：数据在服务端取好、序列化、再在客户端反序列化——所以 `useLoaderData` 的类型要理解序列化语义（1.3），Date 这类值在默认模式下会变成字符串；
- 嵌套路由的每层 loader 相互独立、并行执行，**loader 之间没有执行期的数据共享**（父 loader 的结果不能直接传给子 loader 用）——这是 Remix「并行取数」收益的另一面，需要数据联动时用资源路由或父级组合数据（见 [嵌套路由与资源路由](nested-routing-and-resources.md)）；
- SSR 文档请求期间 loader 会拖住 TTFB：慢 loader 应配 `defer()`/返回 Promise 流式下发（机制见 [SSR、水合与流式渲染](ssr-hydration-and-streaming.md)），React 渲染层不复述（见 [SSR 与 Server Components](../react/ssr-and-server-components.md)）。

**实践/追问**：`?_data=` 是「Remix 没有 client bundle 数据层」的直接证据——导航取数不是组件里的 `fetch`，而是路由器发的、带 route id 的专用请求。面试被问「导航时数据从哪来」，答这条 URL 格式 + 「服务端只跑 loader 不渲染」即可。

### 1.2 参数与返回值：request/params/context，Response 与裸对象

**结论**：v2 loader 接收一个对象参数 `{ request, params, context }`；返回值官方口径是 Fetch Response（`json()`/`defer()`/`redirect()`/`new Response`），实践中直接返回裸对象也支持——非 single fetch 模式下 Remix 会自动包成 JSON Response，single fetch 下按 turbo-stream 原样序列化。还可以 `throw` Response（redirect/错误响应）打断调用栈。

**机制**：

| 参数 | 官方口径（v2.remix.run/docs/route/loader） | 典型用途 |
| --- | --- | --- |
| `request` | Fetch Request 实例 | 读 `request.headers.get("Cookie")`、`new URL(request.url).searchParams` |
| `params` | 路由文件名 `$invoiceId` 段对应 URL 值（`/invoices/123` → `params.invoiceId === "123"`） | 按 ID 查记录 |
| `context` | "the context passed in to your server adapter's `getLoadContext()` function"，官方注明 "This API is an escape hatch, it's uncommon to need it" | 注入 DB 连接/会话（1.4） |

```ts
// app/routes/invoices.$invoiceId.tsx —— v2 典型写法
import { json, redirect } from "@remix-run/node";
import { useLoaderData } from "@remix-run/react";

export async function loader({ request, params }: LoaderFunctionArgs) {
  const invoice = await fakeDb.getInvoice(params.invoiceId);
  if (!invoice) {
    throw new Response("", { status: 404 });        // 抛给最近的 ErrorBoundary
  }
  const user = await requireUserSession(request);   // 未登录内部 throw redirect("/login", 302)
  return json({ invoice, viewer: user.email });
}

export default function Invoice() {
  const { invoice } = useLoaderData<typeof loader>();
  // ...
}
```

返回值的三种形态（源码证据：`packages/remix-server-runtime/data.ts#callRouteLoader`，tag `remix@2.17.5`）：

```ts
// Allow naked object returns when single fetch is enabled
if (singleFetch) {
  return result;                                  // single fetch：裸对象原样返回
}
return isResponse(result) ? result : json(result); // 默认模式：非 Response 自动 json() 包装
```

- 这段源码同时回答了一个高频误解：「v2 loader 必须返回 Response」——官方 loader 文档确实写 "You need to return a Fetch Response"，但运行时对裸对象会自动 `json()` 包装；single fetch 迁移文档也反向印证："Naked objects returned from `loader` and `action` functions are **no longer** automatically converted into a JSON `Response`"（"no longer" 说明此前一直会自动转换）；
- 另一条源码硬约束：loader 返回 `undefined` 会直接抛错（"You defined a loader for route \"…\" but didn't return anything…"）——框架拦的是「没有返回值」，**不会拦「返回了值但带了副作用」**（1.5）；
- `defer()` 让 loader 返回值里的 Promise 随流下发、前端用 `<Await>` 消费——慢数据不拖 TTFB（机制与 `streamTimeout` 见 [SSR、水合与流式渲染](ssr-hydration-and-streaming.md)）。

**边界与代价**：官方安全提示必须记住——"whatever you return from your `loader` will be exposed to the client, even if the component doesn't render it. Treat your `loader`s with the same care as public API endpoints."（loader 返回的一切都会下发到客户端，哪怕组件不渲染它）。字段级脱敏要在 loader 里做完，不能指望「组件没用就不发」。

**实践/追问**：`json(data, { status, headers })` 能带状态码与响应头；这些头在数据请求（`?_data=`）下就是 HTTP 响应头本身，在文档请求下则要经路由模块的 `headers` 导出（见 8 Q3）。

### 1.3 `useLoaderData`：跨网络类型安全与反序列化

**结论**：`useLoaderData<typeof loader>()` 把「服务端返回值」的类型直接接到组件上——类型系统知道数据经过了网络序列化，所以 `json` 下发的 Date 在类型上就是 `string`。这是「类型安全跨网络」而不是「把对象原样搬过网络」。

**机制**（官方原文口径）：

> "You can get type safety over the network for your `loader` and component with `useLoaderData<typeof loader>`."
> "When data is fetched for client transitions, the values are serialized over the network with `JSON.stringify`, and the types are aware of that."

- 默认模式下数据请求走 JSON：Date → string、Map/Set → 普通对象或丢失、undefined 字段消失；`SerializeFrom<T>`（`@remix-run/react` 的类型包装，源码 `packages/remix-react/components.tsx`——`useLoaderData`/`useRouteLoaderData`/`useMatches` 都是对 react-router-dom 同名 hook 的 `SerializeFrom` 泛型包装）正是「按线上传输形态推导类型」的工具类型；
- single fetch 下改用 turbo-stream：BigInt/Date/Error/Map/Promise/RegExp/Set/Symbol/URL 可原样序列化（函数不可，序列化为 undefined；类实例只保留可序列化字段）——「裸对象 + turbo-stream」是 RR7 时代「loader 返回值 ≈ Server Component props 序列化白名单」的雏形，白名单明细见 [SSR 与 Server Components](../react/ssr-and-server-components.md)；
- `useLoaderData` 只读**叶子路由自己的** loader 数据；跨路由读父级用 `useRouteLoaderData`/`useMatches`（第 5 章）。

**边界与代价**：类型对齐是编译期约定，不是运行时校验——loader 返回了「类型上不该有」的字段照样会下发（呼应 1.2 的安全边界）；默认模式下「Date 变 string」是最高频的坑，single fetch 后才真正保型。

**实践/追问**：`useLoaderData<typeof loader>()` 的写法本身就是面试答案——它同时说清了「数据在服务端取」「类型在编译期接上」「运行时经过 JSON 序列化」三件事。

### 1.4 BFF 模式：密钥不出服务器与 AppLoadContext

**结论**：loader 是 Remix 的 BFF（Backend For Frontend）落点——loader 代码不进浏览器 bundle，可以直连数据库、用 server-only 的 API 密钥；跨请求的基础设施（DB 连接、会话）经 server adapter 的 `getLoadContext()` 注入为 `context` 参数，用 `AppLoadContext` 接口声明合并来补类型。

官方原文：

> "This means you can talk directly to your database, use server-only API secrets, etc. Any code not used to render the UI will be removed from the browser bundle."（v2.remix.run/docs/route/loader）

**机制**（v2 两件套）：

```ts
// ① server adapter 注入 context（express 适配器示例，官方文档同款）
import { createRequestHandler } from "@remix-run/express";
import { prisma } from "./db.server";   // 模块级 PrismaClient 单例

createRequestHandler({
  build,
  getLoadContext(req, res) {
    return { expressUser: req.user, prisma };   // 从 adapter 的请求/响应世界桥接到 Remix
  },
});

// ② 声明合并补类型：AppLoadContext 本体是空索引签名接口
//    （源码：packages/remix-server-runtime/data.ts —— export interface AppLoadContext { [key: string]: unknown }）
declare module "@remix-run/node" {
  interface AppLoadContext {
    expressUser: ExpressUser;
    prisma: PrismaClient;
  }
}

// ③ loader 里直接用
export async function loader({ context }: LoaderFunctionArgs) {
  return json(await context.prisma.user.findMany());
}
```

RR7/8 的对应写法：loader 参数统一为 `Route.LoaderArgs` 类型（含 `request`/`params`/`context`），context 类型经框架 typegen（`.react-router/types` 的 `Route` 类型）与声明对齐，`useLoaderData` 多被 `Route.ComponentProps` 的 `loaderData` prop 取代；**RR8 起移除了 `AppLoadContext` 类型导出**——"Remove the obsolete AppLoadContext type export accidentally left over from v7 now that middleware is always enabled and server request context is provided through RouterContextProvider"（RR 8.0.1 changelog），即 RR8 的 server request context 走 middleware/RouterContextProvider 体系。写库、事务、鉴权等「桥接层怎么设计」的工程细节见 [Vite 与工程化](vite-and-engineering.md)。

**边界与代价**：

- BFF 不是内网豁免：loader 就是公网可达的 HTTP 端点（`?_data=` 请求任何人都能直接构造），鉴权与校验要在每个 loader 内显式做。官方甚至明确否定了「父 loader 兜底」："it is not possible for a parent loader to 'protect' child route loaders or actions via authentication checks"（reactrouter.com/start/framework/data-loading）——root 里校验登录 ≠ 子路由数据被保护；
- `getLoadContext` 是 adapter 级的 escape hatch，官方自己都注明 "it's uncommon to need it"——简单应用直连 DB 即可，context 留给「adapter 世界与 Remix 世界需要桥接」的场景（如把 Express 的 req.user 带进来）。

**实践/追问**：面试答「Remix 怎么做 BFF」的完整版 = loader 直连数据源（免一层自建 API）+ 密钥不出服务器 + `AppLoadContext` 注入基础设施 + 返回值按公开 API 标准脱敏。

### 1.5 loader 禁忌：为什么写库属于 action

**结论**：loader 应当只读、无副作用——写库、发邮件、扣款这类操作属于 action。这是**约定而非运行时强制**：框架不会拦截 loader 里的写操作（它只拦「返回 undefined」），要靠 HTTP GET 语义、revalidation 机制与代码评审来保证。

**机制**（为什么这条约定成立）：

1. **重新校验会不可预期地多跑 loader**：action 提交、search params 变化、`useRevalidator` 都会重跑 loader（第 2 章）——写操作混进去会被重复执行；
2. **HTTP GET 必须安全**：loader 的数据请求是 GET（`?_data=`），浏览器预取（`<link rel="prefetch" as="fetch">`）就会替你「执行」它——预取阶段触发一次写库，就是生产事故；GET 的安全/幂等语义与缓存约束见 [HTTP 语义、缓存与会话](http-semantics-cache-sessions.md)；
3. **并发导航会取消请求**：请求被 abort 只是客户端不再消费响应，**服务端已经开始的事务不会回滚**（3.1）——写操作放在会被随时取消的 GET 里，天然不可靠；
4. **写操作的正确位置是 action**：POST/PUT/DELETE 提交 → action 执行 → 之后由路由器按规则重新校验页面数据（第 2 章）。action 的执行模型、表单与 fetcher 提交、乐观更新见 [表单、fetcher 与乐观 UI](forms-fetchers-optimistic-ui.md)；loader/action 抛出的 Response 如何落到 ErrorBoundary 见 [错误边界](error-boundaries.md)。

**边界与代价**：这条边界是「语义约定」不是「运行时沙箱」——面试的正确说法是「Remix 靠模型设计引导你把写放 action（写库不会被重新校验随机重跑、不会被并发导航取消），而不是框架禁止你在 loader 里写库」。

---

## 2. 执行时机与重新校验（revalidation）

### 2.1 触发时机清单

**结论**：v2 的默认口径是「**能精确就精确，不能判断就全量**」：param 变化只跑受影响的路由；search params 变化、action 提交、手动重验都按全量处理（"Remix doesn't know which routes need to be reloaded, so it reloads them all to be safe"）。

| 触发 | v2 默认（非 single fetch）行为 | 说明 |
| --- | --- | --- |
| 初始 document request | 匹配链上**所有** loader 服务端执行（并行） | HTML 文档请求，数据序列化进文档 |
| 客户端 GET 导航，param 变化 | 只重跑 **param 变化的路由** loader | 官方原话："only loaders with changing params are called"（如 `/projects/123/tasks/abc` → `/tasks/def`，`projects/123` 的 loader 不重跑） |
| 客户端 GET 导航，仅 search params 变化 | **全部重跑** | "like form submissions or search param changes, Remix doesn't know which routes need to be reloaded, so it reloads them all to be safe" |
| action 提交后的 revalidation | **全部 active loader 重跑**（4xx/5xx 状态也不跳过） | v2 默认口径；RR6 时代专门给了 `v7_skipActionStatusRevalidation` future flag 才能把 4xx/5xx 排除——反证 v2 默认不排除 |
| `useRevalidator().revalidate()` | **全部重跑**（手动触发） | 定时刷新、WebSocket 推送后同步数据的出口 |
| `fetcher.load` | 只跑 fetcher 指定 URL 的 loader；其重验默认也只在 action 提交与 `useRevalidator` 后发生 | 官方原话："fetcher.load's only revalidate by default after action submissions and explicit revalidation requests via useRevalidator" |
| SPA Mode（`ssr: false`） | **没有运行时 loader**：`loader`/`action` 导出直接构建报错，`serverLoader`/`serverAction` 运行时抛错 | SPA Mode（v2.5.0 unstable、v2.7.0 转正）只允许 Client Data APIs，构建期仅预渲染 root 的 `index.html` |

**机制**：这张表的本质是路由器替你维护「数据依赖图」——URL（path/params/search）是依赖声明，路由器在每次导航时 diff 出「哪些 loader 的依赖变了」。「数据获取离 UI 一跳」的架构动机（loader 与组件同请求周期、免客户端瀑布）见 [Remix 哲学与演进](philosophy-and-evolution.md)。

**边界与代价**：

- 「param 变化才重跑」对跨页共享的父级数据是好事，但对「父级数据其实也过期了」的场景要自己判断（例如父级 loader 含登录态快照）——需要时用 `shouldRevalidate` 主动返回 true；
- 全量重验是默认策略而不是失误：action 可能改了任何数据，Remix 选择「宁全勿错」，优化交给 `shouldRevalidate` 显式做；
- RR7/8 口径：默认策略与 v2 的 single fetch 口径一致（action 后全量 revalidate，4xx/5xx 默认跳过），路由器另在 dataStrategy 上暴露 `unstable_initiator` 枚举（`"initialization" | "navigation" | "fetcher" | "revalidation" | "static"`）标识本次执行的动因——「reason」这个词在 RR 体系里的真正出处是这里，而**不是** v2 `shouldRevalidate` 的参数（见 2.2）。

### 2.2 shouldRevalidate：默认语义与 opt-out

**结论**：`shouldRevalidate` 是路由级 opt-out 钩子：Remix 每次要重跑某个 loader 前都先问它，返回 false 则跳过。v2 签名带 10 个字段（**没有 `reason` 字段**），推荐写法是「自己的优化判断返回 false，其余一律回落到 `defaultShouldRevalidate`」。

**机制**（v2 完整签名，来源 v2.remix.run/docs/route/should-revalidate）：

```ts
import type { ShouldRevalidateFunction } from "@remix-run/react";

export const shouldRevalidate: ShouldRevalidateFunction = ({
  actionResult,          // 提交触发的重验：action 的返回值（或错误）
  currentParams,         // 导航起点 URL params
  currentUrl,            // 导航起点 URL
  defaultShouldRevalidate, // Remix 默认优化后的结论（true = 按默认应重跑）
  formAction,            // 触发提交的 <Form action>
  formData,              // 提交的数据
  formEncType,           // 提交编码（签名中存在，文档正文未单列说明）
  formMethod,            // "GET" / "POST" 等
  nextParams,            // 导航目标 URL params（非导航场景与 currentParams 相同）
  nextUrl,               // 导航目标 URL
}) => {
  return defaultShouldRevalidate; // 官方推荐：先做自己的优化返回 false，其余回落默认
};
```

| 字段 | 用它判断什么 |
| --- | --- |
| `formMethod`/`formData` | 这次重验是不是提交引起的：普通 Link 导航 `formMethod` 为 `undefined`；GET 表单提交为 `"GET"`；`useRevalidator` 触发时没有表单字段（`formData` 为 null 或空） |
| `actionResult` | 提交结果内容（可按结果决定是否需要重验） |
| `currentUrl`/`nextUrl` | search params 是否变化（全量重验的主要来源） |
| `currentParams`/`nextParams` | param 变化检测（默认已据此优化过） |
| `defaultShouldRevalidate` | Remix 默认结论——官方强调 "It's safest to always return `defaultShouldRevalidate` after you've done your specific optimizations that return `false`, otherwise your UI might get out of sync with your data on the server" |

官方对「直接返回自定义布尔」的定性是："This is more dangerous, but YOLO"——跳过重验的代价是 UI 与服务端数据脱钩，责任自负。

**高频追问里的「reason」怎么办**：v2 的 `shouldRevalidate` **没有** `reason` 参数，判断动因只能从 `formMethod`/`formData`/`actionResult`/`currentUrl vs nextUrl` 推断。带枚举 reason 的机制在 RR 体系是另一处 API：dataStrategy 的 `unstable_initiator`（取值 `"initialization"`/`"navigation"`/`"fetcher"`/`"revalidation"`/`"static"`，reactrouter.com/how-to/data-strategy）——如果面试官问「shouldRevalidate 怎么知道是导航还是提交」，v2 答字段推断 + RR7+ 答 initiator/`shouldRevalidateArgs`，两套口径不要混。

**边界与代价**：`shouldRevalidate` 是「额外优化」，官方原话 "This feature is an _additional_ optimization… When you use this feature, you risk your UI getting out of sync with your server. Use with caution!"——只对「重验成本明确过高」的路由用（如重 IO 的看板父级），且必须回落 `defaultShouldRevalidate`。

### 2.3 single fetch 之后的 revalidate 口径

**结论**：single fetch（`future.v3_singleFetch`）不改变 `_routes` 的细粒度机制（有路由 opt-out 或含 clientLoader 时仍可带 `_routes=` 限定），但改变了默认重验集合——GET 导航复用祖先路由从「默认不重跑」翻转为「默认重跑」，action 返回/抛出 4xx/5xx 时默认不重验；请求形态上则把 N 个并行 `?_data=` 请求**聚合为一个 `.data` 请求**。

**机制**（官方 single fetch 文档口径）：

| 维度 | v2 默认 | single fetch（v3_singleFetch） |
| --- | --- | --- |
| 请求形态 | 每 loader 一个并行 `GET /path?_data=<routeId>` | 单个 `GET /path.data`，必要时 `?_routes=routes/a,routes/b` |
| GET 导航，复用祖先路由 | 默认**不**重跑，需 `shouldRevalidate` opt-in | "Now, Remix will re-run those by default"——默认也重跑（opt-out） |
| 精细化退路 | 每路由独立请求天然精细 | 任一活跃路由有 `shouldRevalidate`/`clientLoader` → 退化为带 `_routes` 的请求（源码：`packages/remix-react/components.tsx` 中 `foundOptOutRoute` → `url.searchParams.set("_routes", …)`） |
| action 后重验 | 全量重跑（4xx/5xx 也跑） | 仍全量重验、聚合单请求；但 "if an `action` returns or throws a `Response` with a `4xx/5xx` status code, Remix will not revalidate loaders by default"（需要时在 `shouldRevalidate` 里按新增的 `actionStatus` 参数返回 true） |
| 序列化 | JSON（`json()`/`defer()`） | turbo-stream（裸对象保型：Date/Map/Set/Promise 等） |
| `headers` 导出作用域 | 仅文档请求 | "the `headers` export will now also apply to `loader`/`action` data requests" |

**边界与代价**：single fetch 的默认变化是行为迁移点——升级时「复用祖先默认重跑」会让父级 loader 的调用量上升（这正是 RR7 之后的常态口径）；需要旧行为时按官方指引在父路由写返回 false 的 `shouldRevalidate`。future flag 的开启方式与工程迁移见 [Vite 与工程化](vite-and-engineering.md)。

---

## 3. 并发导航与取消：路由器级别的竞态治理

### 3.1 新导航打断旧导航

**结论**：连续快速导航时，Remix 路由器会让**新导航打断旧导航**：中断进行中的数据请求（`AbortController`）、丢弃过期结果、以最后一次导航为准渲染。竞态在路由器层被系统性解决，而不是每个组件自己防。

**机制**（时序）：

```mermaid
sequenceDiagram
    participant U as 用户
    participant R as 路由器（@remix-run/router）
    participant S as 服务器
    U->>R: 导航 A：/list?q=a
    R->>S: GET /list?q=a&_data=…（请求 A in-flight）
    U->>R: 导航 B：/list?q=b（A 尚未返回）
    R->>R: 中断 A：abort 进行中的数据请求、丢弃 A 的结果
    R->>S: GET /list?q=b&_data=…（请求 B）
    S->>R: 响应 B
    R->>U: 提交 B 的数据，navigation 回到 idle
    S-->>R: 响应 A 迟到（已被 abort，结果不消费）
```

- 打断的实现是数据请求层面的取消：导航被新导航取代时，路由器 abort 未完成的 loader 请求（loader 内拿到的 `request.signal` 正是这条链路的服务端入口）；响应到达时若导航已变，结果直接丢弃；
- 这套能力在数据路由核心 `@remix-run/router`（React Router 仓库的独立包，未在本仓库核验）的 `createRouter`/导航逻辑里；行为口径以官方文档与 react-router 源码为准，见 9；
- **关键边界**：abort 只取消「响应的消费」，不回滚服务端已经开始的副作用——这也是 1.5「写操作放 action」的并发侧依据；
- 与手写竞态的对比：`useEffect` 里自己 fetch 的旧答案要手动比对「请求是否还是最新一次」（机制见 [React 状态管理](../react/state-management.md) 中 TanStack Query 的竞态处理），Remix 把这一层收进了路由器。

**边界与代价**：路由器保证的是「最后赢」，不保证「每个请求都被消费」——对写提交（action）来说，被取消的提交其服务端执行可能已完成，幂等设计仍是应用层的责任（8 Q4）。

### 3.2 router 状态机与 useNavigation

**结论**：导航过程是路由器状态机的一次迁移：`idle → submitting（提交中）→ loading（提交完成、loader 取数中）→ idle`。`useNavigation` 把它暴露给组件做 pending UI，`navigation.state`/`navigation.formData` 是两个核心字段。

**机制**：

```ts
const navigation = useNavigation();
// navigation.state: "idle" | "loading" | "submitting"
// navigation.formData: 提交中的 FormData（submitting/loading 阶段可读）
// navigation.location: 目标 Location（还没切过去）
```

| 字段 | 语义 | 典型用法 |
| --- | --- | --- |
| `navigation.state` | 整页级导航/提交进度 | 全局顶部进度条、禁用重复提交按钮 |
| `navigation.formData` | 正在提交的数据 | 提交期间在输入框里「保持」用户输入（配合乐观 UI） |
| `navigation.location` | 即将到达的 URL | 预渲染目标页的 loading 骨架 |

路由器内部同构的状态还有 `revalidation`（`"idle" | "loading"`，对应 `useRevalidator().state`）与 fetcher 自己的 `fetcher.state`（同一套取值）——前者是「action 后的重验进行中」，后者是 fetcher 局部进度（fetcher 全量机制见 [表单、fetcher 与乐观 UI](forms-fetchers-optimistic-ui.md)）。

**边界与代价**：`useNavigation` 是**全局**状态（当前导航），不区分是哪个组件发起的；局部无导航语义的取数用 `fetcher.load`，各自读各自的 `fetcher.state`。把「页面级进度」误绑到某个按钮上、或用 `useNavigation` 判断局部请求，是常见误用。

---

## 4. URL 即状态：searchParams 驱动的数据流

**结论**：列表筛选、分页、tab 这类「该被分享、该能后退」的状态，正确位置是 URL search params——GET 表单提交即导航，导航即重跑 loader，loader 读 `request.url` 的 searchParams 返回对应数据。组件 state 不需要参与，整条链路是「URL 是输入，loader 是纯函数」。

**机制**（可运行示例）：

```tsx
// app/routes/products._index.tsx
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import { Form, useSearchParams } from "@remix-run/react";

export async function loader({ request }: LoaderFunctionArgs) {
  const url = new URL(request.url);
  const q = url.searchParams.get("q") ?? "";
  const page = Number(url.searchParams.get("page") ?? 1);
  return json(await searchProducts({ q, page }));   // URL → loader 的纯函数输入
}

export default function Products() {
  const [searchParams] = useSearchParams();
  return (
    <>
      {/* GET 表单提交 = 一次导航 → search params 变化 → loader 重跑 */}
      <Form method="get">
        <input name="q" defaultValue={searchParams.get("q") ?? ""} />
        <button type="submit">搜索</button>
      </Form>
      {/* 分页：setSearchParams 同样是导航 */}
    </>
  );
}
```

- **GET form 是「URL 即状态」的最小闭环**：`<Form method="get">` 提交产生的就是一次普通导航（URL 变化 → 2.1 表格中「search params 变化 → 全部 loader 重跑」分支），无 JS 时浏览器原生提交、有 JS 时由路由器接管——渐进增强语义与 POST 侧（action）见 [表单、fetcher 与乐观 UI](forms-fetchers-optimistic-ui.md)；
- `useSearchParams` 适合事件驱动的修改（点击分页按钮、切 tab），`setSearchParams` 产生导航，`useNavigation.state` 自动可用；
- URL 可表达的状态清单（筛选、排序、分页、tab、关键词）之外的状态才考虑 state 库——分工总表见 [React 状态管理](../react/state-management.md)。

**为什么 URL 状态优于组件 state**（这节本身就是面试答案）：

| 维度 | 组件 state | URL searchParams |
| --- | --- | --- |
| 可分享/可收藏 | ❌ 刷新即丢 | ✅ URL 即完整状态 |
| 后退/前进 | ❌ 需要自己接 history | ✅ 浏览器历史原生工作 |
| SSR 可渲染 | ❌ 服务端不知道 | ✅ loader 从 `request.url` 直接读到，首屏即正确结果 |
| 深链与回跳恢复 | 需手写持久化 | 天然支持 |

**边界与代价**：URL 状态是「字符串序列化」的——复杂对象塞 searchParams 会失控；高频输入（搜索框逐键）会制造导航风暴，需要防抖或走 fetcher/客户端缓存；「哪些状态进 URL」是信息架构决策，不是技术默认值。

**实践/追问**：loader 读 `request.url` 而不是 `useLocation`——数据层的输入必须来自请求，组件层的 URL 读取才是 hook；这条「服务端从 request 读、客户端从 router 读」的分层是 Remix 与 SPA 心智的根本区别之一。

---

## 5. 跨路由读数据：useRouteLoaderData/useMatches/useOutletContext

**结论**：嵌套路由下子组件读父级 loader 数据，首选 `useRouteLoaderData(routeId)`（精确到路由）；要遍历整条匹配链（面包屑、元信息）用 `useMatches()`；纯组件层的父子传值用 `<Outlet context>` + `useOutletContext`。三者都有隐式耦合代价，能 props 下传就不上这些 API。

**机制**（v2 三个 API 的分工）：

| API | 读取什么 | 典型场景 | 耦合点 |
| --- | --- | --- | --- |
| `useRouteLoaderData<T>(routeId)` | 指定路由 id 的 loader 数据（类型化，`SerializeFrom<T>`） | 子组件读父级的登录用户、权限快照 | route id 是**字符串**：文件改名就断，且类型上无保护 |
| `useMatches()` | 当前匹配链全部 match（`id`/`pathname`/`params`/`data`/`handle`） | 面包屑、动态标题、按 `handle` 收集元信息 | 遍历整链意味着对整棵路由树的结构耦合 |
| `useOutletContext()` | 父组件经 `<Outlet context={…}>` 下发的值 | 父布局向子路由组件传非 loader 值 | 组件树层级耦合（不是数据层） |

```tsx
// root.tsx 的 loader 提供登录用户
import { json } from "@remix-run/node";

export async function loader() {
  return json({ currentUser: await getUser() });
}

// 任意子路由组件：精确读取 root 的数据
const { currentUser } = useRouteLoaderData<typeof import("#app/root").loader>("root");

// useMatches：handle 元数据驱动的面包屑
export const handle = { crumb: (match: any) => `订单 ${match.params.orderId}` };
const matches = useMatches();
// matches.map(m => m.handle?.crumb?.(m)) ……
```

**边界与代价**：

- `useRouteLoaderData("root")` 的字符串 route id 与 `useMatches()` 的 `handle` 都是「跨路由契约」——没有编译期保护，重构路由文件时容易静默失效；建议把 route id 抽成常量、`handle` 形状收敛到统一类型；
- 读父级数据 ≠ 共享父级执行：父 loader 不会因为子组件读了它的数据而少跑或晚跑，父子 loader 依旧并行（1.1）；
- `useMatches()` 返回的 `data` 是 `SerializeFrom` 序列化形态（1.3），默认模式下 Date 同样是 string。

**实践/追问**：区分三个「跨层」：**数据层**跨路由读用 `useRouteLoaderData`；**结构层**元信息用 `handle` + `useMatches`；**组件层**传值用 `useOutletContext`。面试里能分清这三层，说明真的写过嵌套路由应用。

---

## 6. redirect、redirectDocument 与 data()

**结论**：重定向与「带状态码的数据响应」都是 loader/action 返回 Response 的特例：`redirect()` 默认 302、在 SPA 内表现为客户端导航；`redirectDocument()` 强制文档级跳转；`data()` 是 single fetch 下替代 `json()` 的「带 status/headers 的裸数据」工具。

**机制**（三者对照）：

| API | 语义 | 典型场景 | 版本归属 |
| --- | --- | --- | --- |
| `redirect(url, statusOrInit)` | 30x 响应快捷方式（默认 302），可 `throw` 打断调用栈；客户端导航接管 | 提交后跳详情页、未登录跳登录 | v1 起即有 |
| `redirectDocument(url, statusOrInit)` | 对 redirect 的薄封装："trigger a **document-level redirect** to the new location instead of a **client-side navigation**" | 同域名下从 Remix 应用跳到非 Remix 应用（客户端路由接不了的外部页面） | v2 工具集 |
| `data(data, init)` | 裸数据 + 可选 status/headers（替代 `json()`；裸对象不再需要包装） | single fetch 下需要 404/401 状态或附加头的数据响应 | `unstable_data` v2.11.0（2024-08-01，#9769）→ `data()` v2.13.0（2024-10-11）转正（Stabilized APIs：`unstable_data → data`）。RR 6.25.0 同步引入 `unstable_data`，RR7 中 `data` 为稳定导出 |

```ts
// redirect：action/loader 通用，可返回可抛出
export async function action() {
  if (!userSession) throw redirect("/login", { headers: { "Set-Cookie": await commitSession(session) } });
  return redirect(`/orders/${order.id}`, 303);   // 303 See Other：PRG 模式常用
}

// redirectDocument：跳出客户端路由管辖
return redirectDocument("/legacy-admin/users");

// data：single fetch 下带状态码的数据响应
import { data } from "@remix-run/node";
throw data({ error: "Unauthorized" }, { status: 401 });  // 落到 ErrorBoundary（error-boundaries 机制见兄弟专题）
```

**边界与代价**：

- `redirect` vs `redirectDocument` 的差异只在「谁来消费 Location」：前者数据路由内部处理（无整页刷新），后者让浏览器发起完整文档请求——「为什么跳过去的页面丢了客户端状态」多半是把该用 redirectDocument 的地方写成了 redirect；
- 状态码语义属于 HTTP 层：303/307/308 与 PRG 模式、缓存可缓存性的约束见 [HTTP 语义、缓存与会话](http-semantics-cache-sessions.md)；
- `throw` Response 与 `return` Response 的区别是「谁渲染」：throw 走最近的 ErrorBoundary（渲染分支与 `useRouteError` 判定见 [错误边界](error-boundaries.md)），return 正常进数据流。

---

## 7. Client Data APIs：clientLoader/clientAction/HydrateFallback

**结论**：Client Data APIs 在 Remix v2 就已存在（v2.4.0 引入「Client Data」能力；SPA Mode 能力线 v2.5.0 unstable、v2.7.0 转正）——`clientLoader` 是只在客户端执行的路由级取数函数，可与 server `loader` 并存或取代之；RR7/8 把它转正为 Framework Mode 核心约定并补上类型化（`Route.ClientLoaderArgs`）。**「v2 没有 clientLoader」是流传最广的错误口径**。

**机制**（v2 官方语义，v2.remix.run/docs/route/client-loader）：

1. **默认不在水合时执行**："By default, `clientLoader` will not execute for the route during hydration of your Remix app on the initial SSR document request"——默认假设它不改变 server 数据的 shape，只是后续客户端导航的优化（读客户端缓存、直连自有 API 绕过 BFF）；
2. **`clientLoader.hydrate = true` 显式开启水合期执行**：无 `HydrateFallback` 时组件先按 server 数据 SSR、水合后 clientLoader 结果就地更新；配 `HydrateFallback` 则 SSR 阶段渲染 fallback、水合期 clientLoader 跑完才渲染真组件——水合期细节见 [SSR、水合与流式渲染](ssr-hydration-and-streaming.md)；
3. **无 server loader 时自动视同 `hydrate = true`**："If a route exports a `clientLoader` and does not export a server `loader`, then `clientLoader.hydrate` is automatically treated as `true`"；
4. **`serverLoader()` 是回到服务端单路由数据的通道**：客户端导航时向 server loader 发 fetch；已 opt-in 水合执行时直接返回服务端已加载的数据（`Promise.resolve`）；
5. **`clientAction`** 对应客户端侧提交（语义对称）；SPA Mode（`ssr: false`）下整套 API 是唯一的数据出口（1.1 时机表末行）。

```ts
// v2：server loader + clientLoader 缓存组合（官方示例模式，伪代码）
export async function loader() { return json(await slowServerData()); }

export const clientLoader = async ({ params, serverLoader }: ClientLoaderFunctionArgs) => {
  const key = `invoice:${params.id}`;          // 缓存键由业务定义
  const cached = cache.get(key);
  if (cached) return cached;
  const data = await serverLoader();
  cache.set(key, data);
  return data;
};

// RR7/8 对应写法：参数类型化 + hydrate 显式标注
export async function clientLoader({ serverLoader, params }: Route.ClientLoaderArgs) {
  const serverData = await serverLoader();
  const extra = await fetch(`/api/extra/${params.id}`).then(r => r.json());
  return { ...serverData, ...extra };
}
clientLoader.hydrate = true as const;
export function HydrateFallback() { return <div>Loading…</div>; }
```

**何时用**（官方列出的四类）：

| 场景 | 用法 |
| --- | --- |
| 全客户端路由（SPA Mode、无服务端） | 只导出 clientLoader，不导出 loader |
| 绕过 BFF 直连自有 API（第三方 SDK 依赖 window、或后端已提供面向前端的 API） | clientLoader 直接 fetch，跳过 server loader |
| 在 mutation 后失效客户端缓存 | clientLoader 维护缓存，clientAction 里清缓存 |
| 给服务端数据补充客户端侧信息（localStorage 偏好等） | clientLoader 合并 `serverLoader()` 结果与客户端数据 |

**边界与代价**：

- clientLoader 数据不过网络序列化（single fetch 下裸对象直传），但混合使用时 `useLoaderData` 的类型要同时理解两种形态——类型标注不全时推断会退化为宽类型（官方提示需标注 `ClientLoaderFunctionArgs` 参数类型）；
- 与 React 渲染分层的关系：clientLoader 是**路由级**的客户端取数，不是组件级 hook——组件级细粒度取数/轮询仍归客户端数据库（8 Q5）；
- RR7/8 口径：`Route.ClientLoaderArgs`、`clientLoader.hydrate as const`、`HydrateFallback` 均为 Framework Mode 标准约定（reactrouter.com/start/framework/data-loading）；Remix 3 不基于 React，其数据 API 形态独立演进，本文不展开。

---

## 8. 高频追问集

**Q1：loader 会在客户端跑吗？**
期望答案：不会。v2 官方口径 "This function is only ever run on the server"——SSR 文档请求在服务端跑，客户端导航是路由器从浏览器发 `?_data=` fetch、服务端跑 loader。例外两条：① SPA Mode 没有运行时 loader（导出即构建报错，数据全走 Client Data APIs）；② `clientLoader` 是另一个函数、只在客户端执行，不改变 server loader 的归属。RR7/8 语义不变（"Client navigations call the loader through an automatic `fetch` by React Router from the browser to your server"），clientLoader 转正为显式客户端层。加分点：`<link rel="prefetch" as="fetch">` 预取的也是服务端 loader。

**Q2：action 提交后哪些 loader 会重跑？**
期望答案：v2 默认**全部 active loader**（不管 param 有没有变、不管 action 结果是 200 还是 4xx/5xx——RR6 时代要靠 `v7_skipActionStatusRevalidation` flag 才排除 4xx/5xx，反证 v2 默认不排除）；这是「宁全勿错」的默认策略，优化用 `shouldRevalidate` 显式 opt-out。single fetch 下仍全量重验但聚合为单个 `.data` 请求，且 4xx/5xx 的 action 响应默认不再触发重验（`actionStatus` 可 opt-in）。`fetcher` 提交同样触发重验。

**Q3：loader 里能 set-cookie 吗？**
期望答案：分两种请求。数据请求（`?_data=`/`.data`）：loader 返回的 Response 头就是 HTTP 响应头本身，`json(data, { headers: { "Set-Cookie": … } })` 直接生效（浏览器对 fetch 响应同样应用 Set-Cookie）；文档请求：loader/action 的头以 `loaderHeaders`/`actionHeaders` 传入路由的 `headers` 导出（默认取最深路由的结果，Remix 不自动合并——"We don't want surprise headers in your responses, so it's your job to merge them"），必须经 `headers` 导出透传；「默认无 headers 导出时 loader 响应头是否自动透传到文档响应」官方页面没有一句明确结论（未能核实），生产写法一律显式 `export const headers = ({ loaderHeaders }) => loaderHeaders`。single fetch 后 `headers` 导出开始同时作用于数据请求。会话机制（commitSession/destroySession、Cookie 属性）见 [HTTP 语义、缓存与会话](http-semantics-cache-sessions.md)。

**Q4：并发提交怎么处理幂等？**
期望答案：路由器的取消（3.1）只保证客户端「不消费过期响应」，不保证服务端「没执行」——被 abort 的提交，其服务端事务可能已完成甚至已提交。所以：① 写接口按幂等键设计（唯一约束/请求 ID 去重）；② 前端用 `useNavigation.state`/`fetcher.state` 禁用重复提交；③ PRG 模式（303 重定向）避免刷新重复提交；④ 乐观 UI 的失败回滚策略见 [表单、fetcher 与乐观 UI](forms-fetchers-optimistic-ui.md)。把「路由器会取消旧请求」当成服务端幂等保障是本题的陷阱。

**Q5：loader 与 React Query/SWR 谁管数据？**
期望答案：分工而不是替代——**首屏与导航级**数据归 loader（服务端执行、SEO/首屏正确、URL 驱动、竞态由路由器治理）；**交互期细粒度**数据（轮询、无限滚动分页、客户端缓存失效）归 React Query/SWR，衔接方式是 server loader 取数 → `initialData` 注入 Query → 交互期由 Query 接管。判断标准：这个数据的生命周期是「一次路由导航」还是「一段组件交互」。选型层面的框架对比见 [Remix 与 Next.js 选型](remix-vs-nextjs-selection.md)，客户端缓存机制见 [React 状态管理](../react/state-management.md)。

**Q6：shouldRevalidate 怎么知道这次重验的原因？**
期望答案：v2 不知道——签名里没有 reason 字段，只能从 `formMethod`/`formData`（是不是提交）、`actionResult`（提交结果）、`currentUrl` vs `nextUrl`（search params 是否变化）推断。带枚举动因的机制在 RR 体系是 dataStrategy 的 `unstable_initiator`（`"initialization"`/`"navigation"`/`"fetcher"`/`"revalidation"`/`"static"`）。把「reason」说成 v2 shouldRevalidate 的参数是常见错误口径。

**Q7：loader 之间能共享数据吗？**
期望答案：执行期不能——嵌套路由各层 loader 并行、互不可见（父 loader 的结果无法直接传给子 loader）。三条出路：子路由自己再查（可接受的重复）；把数据组合上提到父 loader 用 `useRouteLoaderData` 读；数据形态本身是 HTTP 响应时做成资源路由（无 default export 的路由，机制见 [嵌套路由与资源路由](nested-routing-and-resources.md)）。注意「子组件读父 loader 数据」（useRouteLoaderData）是执行完成后的读取，不是执行期共享。

**Q8：`?_data=` 请求到底是什么？**
期望答案：客户端导航时 Remix 自动发出的数据请求：`GET /path?_data=<routeId>`（route id 经 URLSearchParams 编码，如 `?_data=routes%2Finvoices.%24invoiceId`），服务端只执行对应 loader 并返回 JSON（single fetch 下为 `.data` 单请求 + turbo-stream）。源码在 `packages/remix-react/links.ts#getDataLinkHrefs`，同一函数也生成预取链接。它是「导航取数不经过组件、由路由器收口」的直接证据。

---

## 9. 参考资料

**官方文档（Remix v2）**

- loader（服务端执行、参数、Response、BFF、安全提示）：<https://v2.remix.run/docs/route/loader>
- shouldRevalidate（签名、defaultShouldRevalidate 语义、fetcher 重验口径）：<https://v2.remix.run/docs/route/should-revalidate>
- Single Fetch（v2.9.0 `unstable_singleFetch` → v2.13.0 `v3_singleFetch`、`.data`/`_routes`、turbo-stream、4xx/5xx 不重验、headers 作用域）：<https://v2.remix.run/docs/guides/single-fetch>
- clientLoader（hydrate、serverLoader、HydrateFallback）：<https://v2.remix.run/docs/route/client-loader>；Client Data 总览：<https://v2.remix.run/docs/guides/client-data>
- SPA Mode（loader/action 构建报错、仅 root 预渲染、v2.5.0 unstable / v2.7.0 转正）：<https://v2.remix.run/docs/guides/spa-mode>
- redirect / redirectDocument / data：<https://v2.remix.run/docs/utils/redirect>、<https://v2.remix.run/docs/utils/redirectDocument>、<https://v2.remix.run/docs/utils/data>
- headers（默认最深路由、parentHeaders、不自动合并、entry.server 头不作用于数据请求）：<https://v2.remix.run/docs/route/headers>

**官方文档与公告（React Router / 版本口径）**

- React Router v8 发布与 Remix v2 EOL（2026-06-17）：<https://remix.run/blog/react-router-v8>
- Remix Newsletter #43（Remix v2 最终安全版本 2.17.5、RR8 pre-release、`unstable_useRouterState`）：<https://remix.run/newsletter/43>；#44（RR8 正式发布、Remix 3 beta 进展）：<https://remix.run/newsletter/44>
- React Router Framework Mode 数据加载（loader/clientLoader/hydrate/HydrateFallback、父 loader 不能保护子 loader）：<https://reactrouter.com/start/framework/data-loading>
- dataStrategy 与 `unstable_initiator` 枚举：<https://reactrouter.com/how-to/data-strategy>
- RR6 future flag `v7_skipActionStatusRevalidation`（4xx/5xx 不重验的来源）：<https://reactrouter.com/en/main/upgrading/future>
- RR6 6.28.0 changelog（json/defer 弃用警告、unstable API 稳定批次）：<https://reactrouter.com/6.30.2/start/changelog>
- RR8.0.1 changelog（移除 AppLoadContext，middleware/RouterContextProvider）：<https://reactrouter.com/8.0.1/start/changelog>

**源码锚点**（对照 GitHub remix-run/remix tag `remix@2.17.5`，`包名/路径#导出名`）

- `@remix-run/server-runtime` / `packages/remix-server-runtime/data.ts#callRouteLoader`：loader 调用入口——剥离 `_data`/`_routes`/`index` 内部参数、裸对象自动 `json()` 包装（single fetch 下原样返回）、`undefined` 返回报错、`AppLoadContext`/`AppData` 类型定义（已核实原文）
- `@remix-run/server-runtime` / `packages/remix-server-runtime/responses.ts`：`json`/`defer`/`redirect`/`isResponse`/`isRouteErrorResponse` 的实现（由 data.ts 的 import 语句核实到 `./responses`；文件内容未逐行抓取）
- `@remix-run/router`（React Router 仓库的独立包，未在本仓库核验）/ `createRouter`：数据路由核心——导航、提交、中断与重验调度（本次未定位其内部文件路径，行为口径以官方文档与 react-router 源码为准，未核实项已如实标注）
- `@remix-run/react` / `packages/remix-react/links.ts#getDataLinkHrefs`：`?_data=<routeId>` URL 构造与预取链接生成（已核实原文）
- `@remix-run/react` / `packages/remix-react/components.tsx#useLoaderData`/`useRouteLoaderData`/`useMatches`：react-router-dom 同名 hook 的 `SerializeFrom` 类型化包装；single fetch `_routes` 退路逻辑（已核实原文）
- `@remix-run/react` / `useNavigation`/`useRevalidator`：由 react-router-dom 提供、`@remix-run/react` 再导出（components.tsx 中未见定义，出自包入口再导出）

**兄弟专题**：[Remix 常见面试题总结](summary.md)、[Remix 哲学与演进](philosophy-and-evolution.md)、[嵌套路由与资源路由](nested-routing-and-resources.md)、[表单、fetcher 与乐观 UI](forms-fetchers-optimistic-ui.md)、[SSR、水合与流式渲染](ssr-hydration-and-streaming.md)、[错误边界](error-boundaries.md)、[Vite 与工程化](vite-and-engineering.md)、[HTTP 语义、缓存与会话](http-semantics-cache-sessions.md)、[Remix 与 Next.js 选型](remix-vs-nextjs-selection.md)、[SSR 与 Server Components](../react/ssr-and-server-components.md)、[React 状态管理](../react/state-management.md)

---

## 附：一页速记

**执行模型**

1. loader 只在服务端执行：document request 给 HTML 提供数据；客户端导航由路由器发 `?_data=<routeId>`（single fetch 后聚合为 `.data` 单请求），服务端只跑 loader 不渲染。
2. 参数 `{ request, params, context }`；返回 Response（`json`/`defer`/`redirect`/`new Response`），裸对象非 single fetch 自动 `json()` 包装、single fetch 按 turbo-stream 保型；返回 `undefined` 报错——但副作用没人拦。
3. `useLoaderData<typeof loader>()`：类型跨网络、值过 JSON——默认模式 Date 变 string；single fetch（v2.9.0 unstable → v2.13.0 `v3_singleFetch`）后 turbo-stream 保型。
4. BFF：loader 直连 DB/密钥不出服务器、代码不进 bundle；`AppLoadContext`（`getLoadContext` 注入）补基础设施；RR7 用 `Route.LoaderArgs` typegen，RR8 移除 AppLoadContext 改 RouterContextProvider。

**时机与重验**

5. 默认口径「能精确就精确」：param 变化只跑受影响路由；search params 变化、action 提交、useRevalidator 全部全量重跑；`fetcher.load` 只跑目标 URL 且只在 action/useRevalidator 后重验。
6. `shouldRevalidate` 是 opt-out 钩子：10 字段签名、**无 reason 字段**（RR 的动因枚举在 dataStrategy `unstable_initiator`）；推荐「自己优化返回 false，其余回落 `defaultShouldRevalidate`」。
7. single fetch 不改 `_routes` 细粒度机制、但改默认重验集合：N 并行 → 1 个 `.data`（必要时 `_routes=`）；GET 导航复用祖先默认也重跑；action 4xx/5xx 默认不重验。

**并发与 URL**

8. 新导航打断旧导航：abort in-flight 数据请求、丢过期结果、最后赢；`request.signal` 是服务端入口；abort 不回滚服务端副作用——写操作归 action、提交要幂等。
9. 状态机：`navigation.state` idle → submitting → loading → idle；`formData`/`location` 做 pending UI；`useRevalidator.state` 管 action 后重验。
10. URL 即状态：GET form 提交即导航、loader 读 `request.url`；可分享/可后退/SSR 可渲染；URL 放不下的状态才进状态库。

**跨路由与重定向**

11. `useRouteLoaderData(routeId)` 精确读父级数据（route id 字符串耦合）；`useMatches` + `handle` 做面包屑；`useOutletContext` 是组件层传值；loader 之间执行期不共享。
12. `redirect`（默认 302，客户端导航）vs `redirectDocument`（文档级跳转，跨应用）；`data()`（v2.11.0 `unstable_data` → v2.13.0 转正，RR 6.25.0 同步引入）给裸数据带 status/headers；throw Response 走 ErrorBoundary。

**Client Data**

13. clientLoader/clientAction/HydrateFallback **v2 已有**（v2.4.0 引入 Client Data；SPA Mode v2.5.0 unstable、v2.7.0 转正）；clientLoader 默认不在水合期执行，`hydrate = true` 显式开启，无 server loader 时自动开启；`serverLoader()` 回服务端取单路由数据。
14. 用途四类：全客户端路由、绕过 BFF 直连自有 API、mutation 后失效客户端缓存、补充客户端侧数据；RR7/8 转正为 Framework Mode 标准约定并类型化。

**一句话**

> Remix 的数据流可以压缩成一句话：URL 是输入、loader 是服务端纯函数、action 是唯一的写入口、路由器负责「什么时候重取」与「并发时谁赢」——把执行时机表和 shouldRevalidate 签名讲清楚，这场数据流的面试就赢了。
