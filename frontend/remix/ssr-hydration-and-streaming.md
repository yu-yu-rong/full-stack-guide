# SSR、水合与流式渲染：从 defer 到 single fetch

> 一句话概括：Remix 的 SSR 管线把「嵌套路由并行 loader → React 流式渲染 → 数据内嵌 → 客户端水合」焊成一条链路，而流式数据方案经历两代——v1~v2 经典的 `defer()`（HTML 与数据各补各的）与 v2.9+ 的 single fetch（全部数据合并为单个 `.data` 请求、turbo-stream 序列化、裸 Promise 直传，RR7 起默认）；理解链路两端的契约——`entry.server` 的 shell 语义（响应头与状态码随 shell 固化）与 `entry.client` 的水合语义（`__remixContext` 内嵌数据、mismatch 排查），以及流式之外还有 SPA mode / 预渲染 / API-only mode 四条渲染形态——就是 Remix 渲染层面试的全部底层。

预计阅读时间：大约 75 分钟

所属主题：[Remix 常见面试题总结](summary.md)

**版本基线**：本文以 **Remix v2（最终维护版线 2.17.x）** 为 API 基线；Remix v2 已于 **2026-06-17 随 React Router v8 发布宣布 EOL**，其框架特性已合并进 **React Router 7+ Framework Mode**（v7 于 2024-11-22 发布，v8 于 2026-06-17 发布）；**Remix 3 是不基于 React 的全新框架**，3.0.0 stable 已于 2026-10-01（Remix Jam 2026 于 10-02 举行）前夜发布（官方渠道 Newsletter，博客无单独 GA 文）。本文流式方案的版本归属：`defer()`（v1~v2 默认形态）→ `future.unstable_singleFetch`（**v2.9.0** 引入）→ `future.v3_singleFetch`（**v2.13.0** 稳定）→ RR7 起开箱即用。源码锚点对照 GitHub remix-run/remix tag `remix@2.17.5` 与 remix-run/react-router 仓库，个别未能逐字核实的项已就地标注；RR7/8 对应写法在关键处注明（`RemixServer`→`ServerRouter`、`RemixBrowser`→`HydratedRouter`、`window.__remixContext`→react-router context stream）。与 React 通用机制重叠的部分（`renderToPipeableStream` 本身、选择性水合、RSC Payload）已在 [SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md) 展开，本文只做一句话衔接，不再复述。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.4、2.1、3.1~3.2、5.5、7 | 一次文档请求的完整链路、水合是什么、`defer` 怎么用、「v2 只有 SSR 吗」的正确回答 |
| 中级（1~3 年） | 1.2、2.2~2.3、3.3~3.5、4.1~4.2、6 | `entry.server` 默认模板逐行读、single fetch 行为变化、turbo-stream 能力表、mismatch 排查 |
| 高级（3 年+） | 3.3、4 全部、5、6.2、7 | 单往返语义的精确表述、headers/status 固化、late redirect、CDN 缓存与 `.data` 请求、序列化类型系统 |
| 选型/架构 | 1.5、5、6.2、7 | 渲染形态矩阵（SSR / SPA mode / 预渲染 / API-only / RSC preview）、defer→single fetch 迁移清单、类型策略 |

目录：

1. Document request 全管线：从适配器到水合
2. 水合机制：`__remixContext` 与 mismatch 排查
3. 流式渲染两代方案：defer 与 single fetch（重点）
4. 流式的边界与代价
5. 渲染形态：SPA mode、静态预渲染与 API-only mode
6. 数据序列化边界与 typed responses
7. 高频追问集
8. 参考资料

---

## 1. Document request 全管线：从适配器到水合

### 1.1 管线全景

**结论**：一次文档请求（document request）的链路是——**部署适配器收请求 → 匹配嵌套路由、并行执行所有 loader → `entry.server` 用 React 流式渲染器渲染 `<RemixServer>` → HTML shell 先行发出、慢内容随流补齐 → 数据以 `window.__remixContext` 内嵌下发 → `entry.client` 用 `hydrateRoot` 水合**。这条链路是「loader 并行模型」（数据层）与「React 流式渲染」（渲染层）的接合处。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant A as 部署适配器<br/>(@remix-run/express 等)
    participant H as StaticHandler<br/>(remix-server-runtime)
    participant R as entry.server<br/>renderToPipeableStream
    participant C as entry.client<br/>hydrateRoot

    B->>A: GET /concerts/salt-lake-city（文档请求）
    A->>H: createRequestHandler({ build }).request
    H->>H: 匹配嵌套路由，并行执行<br/>loader(root/list/detail)
    Note over H: 全部 loader settle；redirect 在此阶段生效（3xx）
    H->>R: EntryContext + status + headers
    R->>B: onShellReady → HTML shell<br/>（含 __remixContext 首段 + Suspense fallback）
    Note over B: 立即绘制已就绪部分（FCP）
    R->>B: 流内补齐：HTML 片段 +<br/>deferred 数据内嵌脚本
    Note over B: 服务端脚本替换占位、写入 __remixContext
    B->>B: 加载路由 chunk
    B->>C: hydrateRoot(document, <RemixBrowser/>)
    Note over C: 从 __remixContext 认领数据<br/>不重复发数据请求
    B->>A: 后续客户端导航：单个 .data 请求<br/>（single fetch；v2 经典为多个 ?_data=）
```

**机制**：分层的职责边界很清晰——适配器只做「平台请求/响应 ↔ Web 标准 Request/Response」的翻译（`createRequestHandler({ build })` 一行接入）；`remix-server-runtime` 的静态处理器负责路由匹配、loader/action 执行与错误语义；`entry.server` 是用户可定制的渲染出口（可省略，框架有默认实现）；`entry.client` 是水合入口（同样可省略）。客户端导航不再走这条管线，而是发数据请求后由客户端路由局部渲染。

**边界与代价**：全匹配 loader 并行执行意味着「等最慢者」——不开流式时一个慢 loader 拖住整页 TTFB，这正是第 3 章流式方案要解决的问题（并行模型的代价分析见 [loader-action-data-flow.md](loader-action-data-flow.md)）。

### 1.2 `entry.server`：默认模板逐行读

**结论**：v2 Node 默认模板（`remix-dev/config/defaults/entry.server.node.tsx`，已逐行核对 `remix@2.17.5`）有三个设计点必须能讲出来：**爬虫分流（bot render）、`onAllReady` 与 `onShellReady` 两种就绪时机、`ABORT_DELAY` 渲染中止**。

```tsx
// 摘自 packages/remix-dev/config/defaults/entry.server.node.tsx @ remix@2.17.5
import { PassThrough } from "node:stream";
import { createReadableStreamFromReadable } from "@remix-run/node";
import { RemixServer } from "@remix-run/react";
import * as isbotModule from "isbot";
import { renderToPipeableStream } from "react-dom/server";

const ABORT_DELAY = 5_000;

export default function handleRequest(
  request, responseStatusCode, responseHeaders, remixContext, loadContext
) {
  // 爬虫或 SPA 模式：禁止乱序流式，走全页缓冲
  let prohibitOutOfOrderStreaming =
    isBotRequest(request.headers.get("user-agent")) || remixContext.isSpaMode;

  return prohibitOutOfOrderStreaming
    ? handleBotRequest(...)      // onAllReady：整页就绪后一次性发出
    : handleBrowserRequest(...); // onShellReady：shell 先发、内容流式补齐
}
// handleBrowserRequest 内核：
//   onShellReady() → new Response(createReadableStreamFromReadable(body), { status, headers }); pipe(body);
//   onShellError() → reject（还有机会整页 500）
//   onError()      → responseStatusCode = 500（仅在 shell 尚未发出时生效）
//                    console.error 仅在 shellRendered 后执行，避免与 onShellError 重复打日志
//   setTimeout(abort, ABORT_DELAY)
```

三个点的展开：

- **爬虫分流**：`isbot` 判定 UA，爬虫走 `onAllReady`——等全部 Suspense 边界就绪、整页 HTML 缓冲完成后一次性发出。原因：乱序流式（先发 fallback 再内联脚本替换）依赖浏览器执行脚本，爬虫不执行注入脚本，拿到的是骨架而非内容。这是「流式不影响 SEO」的框架侧实现证据（4.3 展开）。
- **两种就绪时机**：`onShellReady` 时 resolve Response 并 `pipe`——此刻状态码与响应头就已随响应固化（4.1 的边界由此而来）；`onShellError` 时 reject，适配器还有机会整页 500。
- **`ABORT_DELAY`**：5 秒后 abort 渲染器，防止慢挂请求拖死服务器。开启 single fetch 后另有一个 `streamTimeout`（默认 4950ms，故意比 5000 小），先取消 turbo-stream 处理、让 pending Promise 的 rejection 流回客户端，再轮到 React 侧中止（3.3）。

**边界与代价**：官方文档明确——`handleError` 只负责 shell 渲染错误；流开始后的渲染错误要自己在 `onError` 回调里处理（「Remix server has already sent the Response by that point」）。另外模板没有手动拼 `<!DOCTYPE html>`，文档骨架由 root 路由提供。

**实践/追问**：平台差异体现在渲染器选择——Node 用 `renderToPipeableStream`（Node Streams），Cloudflare/Deno 等 Web Streams 环境用 `renderToReadableStream`（默认模板 `entry.server.cloudflare.tsx`）。`npx remix reveal` 可显式生成 `entry.server.tsx` 定制 CSP nonce、bot 逻辑或 Sentry 上报。`entry.server` 还可导出 `handleDataRequest`（改写数据请求响应头）与 `handleError`（统一错误上报，注意跳过被 abort 的请求——并发导航取消会产生大量 abort）。

### 1.3 root.tsx 与 Layout 导出

**结论**：`root.tsx` 是唯一渲染整份 HTML 文档（`<html>`/`<head>`/`<body>` + `<Links/>`/`<Meta/>`/`<Scripts/>`/`<Outlet/>`）的路由；v2.7.0（2024-02-20）新增可选的 `Layout` 导出，用来包住路由组件、`ErrorBoundary` 与 `HydrateFallback` 三者。

- 动机：没有 `Layout` 时，错误边界一渲染整页就换壳，`<html>` 外壳在正常态与错误态之间可能不一致；`Layout` 让 `Component`/`ErrorBoundary`/`HydrateFallback` 三种状态共享应用外壳；
- RR7 沿用该约定（且 RSC Framework Mode 下另有 `ServerLayout`，7.16.0 引入）。

**边界与代价**：`root.tsx` 参与**每一次**文档请求与水合——放进 root 的任何东西（Context Provider、全局组件）都进关键路径；root loader 失败会走 root 的 ErrorBoundary（整页兜底），错误边界机制见 [error-boundaries.md](error-boundaries.md)。

### 1.4 `entry.client` 与水合入口

**结论**：默认 `entry.client` 只做一件事——在 `startTransition` 里对**整个 document** 调 `hydrateRoot`：

```tsx
// v2 默认形态
import { RemixBrowser } from "@remix-run/react";
import { startTransition } from "react";
import { hydrateRoot } from "react-dom/client";

startTransition(() => {
  hydrateRoot(document, <RemixBrowser />);
});
```

两个常被忽略的细节：**水合的容器是 `document` 而不是某个 div**（Remix 管理整份 HTML，包括 `<head>` 的 meta/links diff）；**`startTransition` 包裹**是开启 single fetch 的硬性要求（v2 single fetch 指南原文：应用必须用流式渲染器、`hydrateRoot` 必须 wrapped in `startTransition`，`renderToString` 直接不可用）——流式数据包在 Suspense 边界里下发，`hydrateRoot` 需要包 `startTransition`；可中断是伴随效果，不是要求的原因。通用水合过程与选择性水合机制见 [SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md) 第 2、3 章。

### 1.5 v2 与 RR7 的 entry 组件对照表

| 环节 | Remix v2 | RR7/8 Framework Mode |
| --- | --- | --- |
| 服务端渲染组件 | `RemixServer`（`@remix-run/react`） | `ServerRouter`（`react-router`） |
| 客户端水合组件 | `RemixBrowser`（`@remix-run/react`） | `HydratedRouter`（`react-router/dom`） |
| 水合调用 | `hydrateRoot(document, <RemixBrowser/>)` | `hydrateRoot(document, <HydratedRouter/>)` |
| 数据内嵌 | `window.__remixContext`（JSON；single fetch 下经 turbo-stream 编码） | `window.__reactRouterContext` + 流式 context（增量脚本写入） |
| stream 工具 | `createReadableStreamFromReadable` 等（`@remix-run/node`） | 同形（`@react-router/node`）；RR 另将 turbo-stream v2 直接 vendor 进 `react-router` |
| 流超时 | `ABORT_DELAY`（5000ms）+ single fetch 的 `streamTimeout`（默认 4950ms） | `streamTimeout`（默认 4950ms，从 `entry.server` 导出可改） |
| 默认模板位置 | `remix-dev/config/defaults/entry.server.node.tsx`（`remix@2.17.5` 已核对全文） | `remix-run/react-router` 仓库模板（结构同构，组件换名） |

源码锚点：`remix-dev/config/defaults/entry.server.node.tsx#handleRequest`、`remix-react/components.tsx#RemixServer`（组件文件路径以仓库为准，目录未逐字复核）；RR 侧 `react-router` 包源码 `packages/react-router/lib/dom/ssr/`（`components.tsx`/`server.tsx`/`hydration.tsx`/`single-fetch.tsx`，目录列表已核实，`ServerRouter`/`HydratedRouter` 的具体归属文件未逐字核实）。

---

## 2. 水合机制：`__remixContext` 与 mismatch 排查

### 2.1 `window.__remixContext`：文档请求的数据内嵌

**结论**：v2 文档请求把 loader 数据、action 数据与路由匹配状态以 JSON 形式内嵌进 `window.__remixContext`，水合时客户端**直接认领**这份数据——首屏不发任何数据请求。RR7 起改名为 `window.__reactRouterContext`，且从「一次性 JSON」演进为「流式 context」（开启 single fetch 后内嵌数据本身也用 turbo-stream 编码，随流增量写入）。

**机制**：

- `entry.server` 接到的 `remixContext`（类型 `EntryContext`）经 `<RemixServer context={...}>` 渲染，框架在其中注入内嵌脚本：首段是 `window.__remixContext = {...}`（loader 数据 JSON + matches + errors）；
- 经典 `defer` 模式下，流式补的数据以**追加的内联脚本**流入——官方流式指南原话："Streaming works by inserting script tags into the DOM as deferred promises resolve"，脚本把已 resolve 的值写进 context，客户端水合时读到的是完整数据；
- 这就是「补 HTML + 补数据」的双通道：React 负责补 DOM（Suspense 边界内容替换），Remix 负责补数据（context 增量写入），两者在同一个响应流里交错；
- 版本注记：RR7 起 context 名变为 `window.__reactRouterContext`，数据以 react-router context stream 形式下发，机制同构、载体换代。

**边界与代价**：内嵌数据=HTML 体积。整页大对象（全量列表、大 JSON）会同时撑大 HTML 与水合输入；敏感字段一旦进 loader 返回值就会出现在页面源码里（loader 代码不进 bundle ≠ 返回数据不落地浏览器）。

### 2.2 水合与 `HydrateFallback`：服务端 shell + 客户端补数的混合模式

**结论**：水合是客户端 React「认领」服务端 DOM 的过程（认领语义与 mismatch 的通用机制见 [SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md) 2.3~2.4 节）。Remix 层面的增量是 `HydrateFallback`：**v2.4.0（2023-12-13，PR #8173）与 `clientLoader`/`clientAction` 一同引入**，标记「水合期间、`clientLoader.hydrate` 完成前」渲染的占位。

```tsx
// 混合模式：服务端出 shell，客户端补细节数据
export async function loader() { return { shell: await getShellData() }; }

export async function clientLoader({ serverLoader }: ClientLoaderFunctionArgs) {
  const details = await getHeavyDetails();   // 只在浏览器执行的补充取数
  return { ...(await serverLoader()), details };
}
clientLoader.hydrate = true;                 // 声明：水合期间要跑 clientLoader

export function HydrateFallback() {
  return <p>Loading…</p>;                    // hydrate=true 的 clientLoader 未完成前渲染
}

export default function Component() {
  const { shell, details } = useLoaderData<typeof clientLoader>();
  return <Page shell={shell} details={details} />;
}
```

**机制**：`clientLoader.hydrate = true` 表示该路由在水合阶段同步执行 `clientLoader`，执行期间该路由渲染 `HydrateFallback`（水合完成后换真实组件）；不声明 `hydrate` 时 `clientLoader` 只在后续客户端导航中生效。RR7 沿用同一套 API。

**边界与代价**：`hydrate=true` 的路由水合被拉长（要等 clientLoader 完成），核心内容别走这条路；`HydrateFallback` 里若渲染依赖 loader 数据的内容必然 mismatch——它存在的意义就是「未就绪态」。SPA mode 下它的职责升级为「构建期预渲染进 index.html 的初始 UI」（5.2）。

**实践/追问**：什么时候用混合模式？——首屏骨架必须来自服务端（SEO/快），但某段数据强依赖浏览器环境（localStorage、IndexedDB、地理位置）或需按屏幕尺寸裁剪时，让它走 `clientLoader` + `HydrateFallback`，而不是整页退回 CSR。

### 2.3 hydration mismatch：Remix 场景下的成因清单与排查步骤

**结论**：mismatch 的通用成因（日期/随机数/locale、浏览器 API、`typeof window` 条件分支、非法 HTML 嵌套、浏览器扩展）与 React 19 的 diff 报错已在 [React 专题](../react/ssr-and-server-components.md) 2.4 节展开，此处只补 Remix 特有项与排查入口。`suppressHydrationWarning` 的适用范围也一并复述边界：**只对浅层文本/属性差异生效、只压制告警不修复 DOM**，仅用于第三方脚本注入类场景。

| 成因 | Remix 特有场景 | 修复方向 |
| --- | --- | --- |
| `clientLoader.hydrate` 返回值与服务端渲染输入不一致 | `hydrate=true` 但组件直接渲染了尚未合并的数据 | 组件只在 `clientLoader` 完成后渲染最终态，中间态交给 `HydrateFallback` |
| SPA mode 构建期的构建期 SSR 撞浏览器 API | `ssr:false` 仍会在构建期服务端渲染 root，`document`/`window` 在模块顶层被触碰即炸 | 浏览器依赖移入 `entry.client` import 或 `React.lazy`（官方 SPA 指南口径） |
| `<Scripts/>` 位置错误 | root 里手写 HTML 结构与框架注入脚本的顺序冲突 | 保持 `<Scripts/>` 在 `<body>` 尾部；用 `Layout` 导出统一外壳（v2.7.0 起） |
| `__remixContext` 被改写 | 客户端代码手动赋值 `window.__remixContext` | context 是框架私有协议，只读 |
| 经典通用项 | `Date.now()`/`Math.random()`/locale/`typeof window`/非法嵌套/扩展注入 | 见 React 专题 2.4 的成因表与官方解法（19.3 `use(browser())`） |

**排查步骤**（结合两类信号）：

1. dev 下读 React 的 mismatch 报错与 `+`/`-` diff 定位节点（React 19 起是单条带 diff 的错误）；
2. 无痕窗口复现，先排除浏览器扩展；
3. 检查该节点是否触碰 `window`/`document`/随机/时间/locale，以及条件分支两端是否同值；
4. Remix 特有：确认该路由是否 `clientLoader.hydrate=true`、数据是否在水合完成前被组件消费；
5. 生产侧在 `entry.client` 的 `hydrateRoot` options 里传 `onRecoverableError` 上报——它的放量是「新代码引入 mismatch」的仪表盘；
6. `suppressHydrationWarning` 只作最后的浅层逃生舱，不当常规手段。

---

## 3. 流式渲染两代方案：defer 与 single fetch（重点）

### 3.1 为什么需要流式：并行 loader 的「等最慢者」

**结论**：嵌套路由让所有 loader 并行执行，但渲染必须等**全部** loader settle——React Router 官方口径："React Router waits for all loaders to settle (via `Promise.all`) before it begins streaming the response"。当页面里有一段天然慢的数据（评论区、推荐位、个人进度），阻塞整页是不合理的，流式方案的本质是**把慢数据从关键路径摘出来**。

### 3.2 第一代：`defer()` + `<Await>` + Suspense

**结论**：v1~v2 经典模式下，loader 用 `defer()` 返回「关键数据 + 未 await 的 Promise」，关键数据照常阻塞渲染，Promise 经 `<Await>` + `<Suspense>` 流式补发——**补的是 HTML 和内嵌数据两路**。

```tsx
export async function loader({ params }: LoaderFunctionArgs) {
  // 👇 先发起慢请求，再 await 快请求（顺序反了就失去流式意义）
  const reviewsPromise = db.getReviews(params.productId);
  const product = await db.getProduct(params.productId);
  return defer({ product, reviews: reviewsPromise });
}

export default function Product() {
  const { product, reviews } = useLoaderData<typeof loader>();
  return (
    <>
      <ProductPage data={product} />
      <Suspense fallback={<ReviewsSkeleton />}>
        <Await resolve={reviews} errorElement={<ReviewsError />}>
          {(reviews) => <ProductReviews data={reviews} />}
        </Await>
      </Suspense>
    </>
  );
}
```

**机制**：

- `defer({ product, reviews })` 中 `product` 是已就绪值，`reviews` 是未 await 的 Promise——loader 对框架而言「立即 resolve」，静态处理器随即开始渲染，Promise 的结果随响应流补发；
- 客户端两路消费：`<Await>` 内的 children（render prop）或 `useAsyncValue()`；错误用 `<Await errorElement>` + `useAsyncError()`，或组件内 `isRouteErrorResponse` 区分 HTTP 语义响应与异常（衔接 [error-boundaries.md](error-boundaries.md) 6.2）；
- 服务端两路补发：React 流补 HTML 片段（Suspense 边界替换，机制见 React 专题 2.2），Remix 同时把 resolve 结果以追加内联脚本写入 `__remixContext`（2.1）——水合后的客户端导航不会为这段数据再发请求；
- CSP 代价：流式依赖注入内联脚本，严格 CSP 需配 nonce（`<Scripts nonce>`、`renderToPipeableStream` options、`Content-Security-Policy` 头三处同步，官方指南口径）。

**边界与代价**：

- **反模式「低效流式」**（官方指南原话 "Avoid Inefficient Streaming"）：`const product = await ...; const reviewsPromise = getReviews()` ——先 await 再发起慢 Promise，慢数据的等待时间被叠加在关键数据之后，流式收益归零。正确姿势是**先发起所有 Promise 再按需 await**；
- 序列化仍是 JSON 体系：deferred 数据经自定义流式格式包装，但 Promise 内的值仍受 JSON 限制（`Date` 变字符串等，见第 6 章）；
- 经典模式每个 loader 仍是独立 HTTP 数据请求（`?_data=` 参数，源码证据：`remix-server-runtime/data.ts#callRouteLoader` 内 `stripDataParam` 剥离 `_data`）——请求多、每请求独立处理 headers/缓存。

**实践/追问**：`defer` 的价值边界是「页面骨架先行、慢数据后补」；所有数据都快时，流式反而多付占位与内联脚本成本。面试讲 defer 一定带上「先发起后 await」这个工程细节，它是「用过」与「看过教程」的分水岭。

### 3.3 第二代：single fetch（v2.9 → v2.13 → RR7 默认）

**结论**：single fetch 把「一次导航的所有 loader 数据」合并为**一个** HTTP 请求，用 turbo-stream 序列化，`?_data=` 消失、取而代之的是 `{pathname}.data` 后缀；`defer()` 包装不再必要，裸 Promise 直接返回。版本线：**v2.9.0（2024-04-23）以 `future.unstable_singleFetch` 引入；v2.13.0（2024-10-11）稳定为 `future.v3_singleFetch`；RR7（2024-11-22）起默认且无 flag**。

```text
经典模式（v2 默认）：                       single fetch（v3 flag / RR7 默认）：
导航 /a/b/c → 并发 3 个请求                 导航 /a/b/c → 1 个请求
  GET /a/b/c?_data=root                     GET /a/b/c.data
  GET /a/b/c?_data=routes/a                 → turbo-stream：{root:…, routes/a:…, routes/c:…}
  GET /a/b/c?_data=routes/c
action 提交 → POST + N 个重验证请求          action 提交 → POST {path}.data（action）
  POST /a/b?_data=…                         + GET {path}.data?_routes=root,child（重验证合并单请求）
```

**机制**（每条均有官方文档/源码依据）：

- **请求格式**：数据请求 URL 为 `GET /a/b/c.data`，细粒度重验证用 `?_routes=` 限定子集（官方示例：`GET /a/b/c.data?_routes=routes/a,routes/b`）；`_routes` 的解析见源码 `remix-server-runtime/single-fetch.ts#singleFetchLoaders`（`searchParams.get("_routes")?.split(",")`）；`useFetcher` 会自动追加 `.data` 后缀，纯资源路由被外部 `curl` 访问时 v2 保持 JSON 兼容（带 deprecation 警告）；
- **裸 Promise**：`return { tasks, lazyStuff }` 即可——"You can include a `Promise` anywhere in a naked object and pick it up on `useLoaderData().whatever`"，`json()`/`defer()` 在 single fetch 下 deprecated（v2 期内仍可用）；`<Await>` 用法不变，RR7 另可直接 `React.use(promise)`；
- **单往返语义（精确表述）**：单请求合并的是**同一阶段**的 loader 数据——导航的 loader 全家一次往返、action 后的重验证 loader 全家一次往返（`?_routes=` 控制）；action 本身仍是独立 POST。提交路径从经典模式的「1 个 POST + N 个 `?_data=` 重验证」变为「1 个 POST + 1 个 GET」；
- **重验证默认值翻转**：GET 导航从「复用路由默认不重跑、`shouldRevalidate` 主动开启」变为「默认重跑、`shouldRevalidate` 返回 false 豁免」——因为单请求下「父 loader 顺带重跑」的边际成本远低于多次独立请求；导出 `shouldRevalidate`/`clientLoader` 的路由会触发带 `_routes` 的细粒度调用；
- **action 4xx/5xx 不再自动重验证**：经典模式提交后无条件重验证所有 loader；single fetch 起 4xx/5xx 默认**不**重验证（理由：没改数据就不必刷），要重验证就返回 2xx 或在 `shouldRevalidate` 里返回 true（新增 `actionStatus` 参数可按状态码决策）；
- **headers 导出语义扩展**：single fetch 下 `headers()` **同时作用于文档请求与数据请求**——只剩一个合并响应，header 合并逻辑必须覆盖全部路由（官方特别提醒：缓存头要按「所有路由」审视）；
- **`streamTimeout`**：默认 4950ms，到点取消 turbo-stream 处理、把 pending Promise 以 rejection 流回客户端（源码 `single-fetch.ts#encodeViaTurboStream`：`new Error("Server Timeout")`）；可从 `entry.server` 导出覆盖，且官方建议与 React 渲染器的 abort 阈值解耦（后者应更大，给 rejection 留出下流时间）；
- **运行时前置**：要求 Node 20+ 原生 fetch 或 `installGlobals({ nativeFetch: true })`（undici）；类型侧需 augment `Future` 接口（`v3_singleFetch: true`）让 `useLoaderData` 拿到富类型（第 6 章）；
- 源码锚点：`single-fetch.ts#SINGLE_FETCH_REDIRECT_STATUS`（常量 **202**）、`#SingleFetchRedirectSymbol`、`#getSingleFetchDataStrategy`、`#singleFetchAction`（内含 `throwIfPotentialCSRFAttack(request.headers)`，衔接 [http-semantics-cache-sessions.md](http-semantics-cache-sessions.md)）、`#SerializeFrom`。

**边界与代价**：flag 语义即「v3 行为预演」——它在 v2 里同时改了序列化、重验证默认值与 headers 行为，属于「最小开启、迭代消化」的设计（官方原话 "low effort up-front … adopt all breaking changes iteratively"）。RR7 起这些行为就是默认值，v2 存量项目**先开齐 flag 再迁 RR7** 是迁移量最小的路径（衔接 [vite-and-engineering.md](vite-and-engineering.md) 8.3）。

### 3.4 turbo-stream：序列化能力的代际差

**结论**：turbo-stream 是 single fetch 的底层序列化格式，把「JSON + 自定义 defer 流」换成了一等支持流式与富类型的编码。v2 官方指南列明的可直接流式类型：**`BigInt`、`Date`、`Error`（含有全局构造器的子类如 `TypeError`）、`Map`、`Promise`、`RegExp`、`Set`、`Symbol`、`URL`**。

| 能力 | v2 经典 JSON | single fetch（turbo-stream） |
| --- | --- | --- |
| `Date` | 变字符串 | 原样 `Date` |
| `undefined` 值 | `JSON.stringify` 静默丢弃 | 保留 |
| `Map`/`Set`/`BigInt`/`RegExp`/`URL` | 不可用（报错或失真） | 原样 |
| `Promise` | 须 `defer()` 包装 | 裸放对象任意层 |
| `Error` 及子类 | 只剩 message | 结构化还原（生产模式下 message/stack 被框架 sanitize——源码 `encodeViaTurboStream` 的 `SanitizedError` 插件） |
| 函数 | 报错 | 序列化为 `undefined`（官方："functions cannot be reliably sent over the network"） |
| 类实例 | 报错 | 方法丢弃、瘦身为可序列化属性（`SingleFetchClassInstance` post-plugin） |
| 循环引用 | 不可 | 支持※（turbo-stream README 列明；本文未在线复核，标注） |

**机制**：v2 的 `encodeViaTurboStream` 用 turbo-stream 的 `encode` 加自定义 plugins 完成三类特殊编码：Error 脱敏、ErrorResponse（`data()`/抛 Response 的结构化还原）、重定向（`SingleFetchRedirectSymbol`，见 4.2）。RR 侧把 turbo-stream v2 直接 vendor 进 `react-router` 包（RR 8.2.0 changelog："Remove recursion from vendored turbo-stream v2 implementation allowing for encoding/decoding of large payloads"）。

**边界与代价**：富类型 ≠ 任意类型——函数仍不可、类实例被瘦身、`Symbol` 仅限全局注册；`Date` 直传后 `useLoaderData` 的类型与运行时终于一致（`{ date: Date }` 而非 `{ date: string }`），这是「序列化格式升级」反哺「全栈类型」的典型案例。

### 3.5 defer → single fetch 迁移清单

| 步骤 | 动作 | 说明 |
| --- | --- | --- |
| ① 开 flag | `future.v3_singleFetch: true`（Vite 插件） | v2.13.0 起；同时 augment `Future` 接口开启新类型 |
| ② 运行时 | Node 20+ 或 `installGlobals({ nativeFetch: true })` | undici 依赖 |
| ③ 去 `json()`/`defer()` | 裸对象返回 | 需要自定义 status/headers 的改用 `data()`（v2.13.0 由 `unstable_data` 转正） |
| ④ 审查 headers 导出 | 合并逻辑覆盖文档+数据两类请求 | 缓存头重点复查（CDN 命中面变化） |
| ⑤ 审查重验证 | GET 导航默认重跑父 loader；4xx/5xx 提交默认不重跑 | 用 `shouldRevalidate`（含 `actionStatus`）恢复旧行为或做精细控制 |
| ⑥ entry.server | `ABORT_DELAY` 之外导出 `streamTimeout` | 与 React abort 阈值解耦 |
| ⑦ CSP | `<RemixServer nonce>` + 渲染器 options.nonce | single fetch 内嵌脚本同样需要 nonce |
| ⑧ 清理 `?_data=` 依赖 | Service Worker/日志/监控里按 `_data` 识别数据请求的逻辑改为 `.data` 后缀 | 源码 TODO 亦注明参数剥离破坏 SW 场景 |

**一句话**：迁移的难点从来不是 `defer` 的写法（`<Await>` 原样可用），而是**三组行为默认值的变化**——序列化、重验证、headers——逐条对照上表审查即可。

---

## 4. 流式的边界与代价

### 4.1 shell 发出后，headers 与 status 不再可改

**结论**：`entry.server` 在 `onShellReady` 时用固定 status/headers resolve 出 Response 并 `pipe`——**此后整条流里任何代码都无法再改状态码或响应头**。这不是实现细节而是 HTTP 语义：流式响应的头部必须先于正文发出。

**机制**（源码证据）：默认模板中 `new Response(stream, { status: responseStatusCode, headers: responseHeaders })` 发生在 `onShellReady` 回调里；`onError` 里改 `responseStatusCode` 只在 shell 尚未发出时生效（模板注释原话：shell 后的错误"the Remix server has already sent the Response"）。

**边界与代价**：

- loader 想按数据内容设置 `Set-Cookie`/缓存头时，若该 loader 在流式边界之后才完成，头会丢失——重验证与头的合并都发生在 shell 之前（single fetch 下 `headers()` 导出在文档与数据请求上都如此）；
- `streamTimeout` 之后 rejection 虽能流入客户端，但状态码永远是 shell 的那个。

**实践/追问**：必须在流式边界后设置头的场景（登录态刷新、A/B 分流 cookie），把该逻辑上提到 shell 之前的 loader，或改用文档请求加载后由客户端脚本写 cookie。

### 4.2 late redirect：流中重定向的两种去向

**结论**：loader 阶段（shell 发出前）`throw redirect()` 照常返回 3xx；但**流开始后**出现的重定向不可能再改响应头——single fetch 的解法是把重定向**编码进数据载荷**回传，由客户端路由执行。v2 经典 defer 模式下流中 rejection 一律按错误处理（进 `<Await errorElement>`/ErrorBoundary），重定向没有专属通道。

**机制**（源码证据，`single-fetch.ts`）：

- 数据请求中的重定向以 `SingleFetchRedirectSymbol` 标记、状态码 `SINGLE_FETCH_REDIRECT_STATUS = 202` 返回——官方注释：用 202 而非 3xx，"so `fetch()` won't auto-follow"，且不被当作可缓存重定向；
- 客户端解码后由路由层执行导航，等效于服务端重定向的客户端续接；
- document 请求流中的 Promise rejection（含重定向未命中专属通道的场景）：官方口径是"Once streaming has started, React Router catches subsequent rejections of your streamed promises and surfaces them to your `<Await>` (or `React.use`) error UI"——落到错误 UI，不再有 3xx。

**边界与代价——一个必须知道的坑**：早于全部 loader settle 的 streamed Promise rejection 会变成 Node 的 **unhandledRejection 直接崩进程**（RR 官方指南 "Handling early rejections (Node)" 一节的原话与示例），解法是 `process.on("unhandledRejection", ...)` 兜底注册。deferred Promise 里抛 `redirect()` 在经典 v2 下同样会以错误身份落入 `errorElement`——「把鉴权重定向写进 deferred 数据」是真实事故模式，鉴权判断必须留在 shell 之前的 loader 同步段。

**实践/追问**：排查「流式页面没跳转反而报错」时先问一句：这个 redirect 是在 loader 顶部（shell 前，能 3xx）还是在 deferred Promise 里（流中，进错误 UI）？

### 4.3 流式对 SEO 与 CDN 缓存的影响

**结论**：Remix 用「爬虫分流」把流式对 SEO 的影响压到了接近零，但 CDN/代理层仍有两个真实的坑：宿主不支持流式、以及 `.data` 请求的缓存语义。

| 影响面 | 事实 | 依据 |
| --- | --- | --- |
| 爬虫拿到什么 | bot UA（isbot）走 `onAllReady` 全页缓冲，拿到一次性完整 HTML，无 fallback、无乱序注入 | 默认模板 `prohibitOutOfOrderStreaming = isBotRequest(...) \|\| remixContext.isSpaMode`（已核对源码） |
| 宿主是否流式 | 部分托管平台缓冲整个响应，流式退化为伪流式 | v2 流式指南原话："Ensure your hosting provider supports streaming; not all of them do" |
| CDN 缓存 HTML | 文档请求照常可用 `headers()` 导出声明 `Cache-Control`；注意流式响应（chunked）与个性化内容需 `private`/`Vary` | 衔接 [http-semantics-cache-sessions.md](http-semantics-cache-sessions.md) |
| CDN 缓存数据请求 | 经典模式每路由一个 `?_data=` 请求、头来自各 loader Response；single fetch 后 `.data` 单请求且 `headers()` 同样生效——"your `headers` function needs to return the proper headers/caching behavior for *all* routes" | v2 single fetch 指南 |
| SPA fallback 与 404 | 静态托管下 fallback 配置不当会把「应 404 的路径」变成 200 软 404，对 SEO 是负资产 | 5.2/5.3 展开 |

**边界与代价**：爬虫分流是「兜底」而非「银弹」——非爬虫但也不执行 JS 的消费方（某些社交卡片抓取器、阅读器）仍可能拿到含 fallback 的首段；对流式首屏语义敏感的页面，把 meta 描述这类 SEO 关键内容放进 shell（root/布局 loader）最稳。

### 4.4 Suspense fallback 的首屏语义

**结论**：流式页面的首屏是「shell + 各边界 fallback」的组合——fallback 不是加载动画，而是**被产品确认过的首屏内容**。设计含义有三：fallback 应占据最终内容的版位（避免流到时布局跳动）；关键路径数据（导航、首屏文案）绝不放进 Suspense；fallback 频繁出现的边界说明该数据不该流式（直查缓存或改阻塞）。

**边界与代价**：每个流式边界都伴随占位 DOM + 内联替换脚本，payload 略增（通用机制与选择性水合的衔接见 [SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md) 2.2、3.1）；`<Await>` 里嵌 `<Await>` 可以但 UX 上会出现「骨架闪两次」，官方提示 "beware of potential UX implications"。

---

## 5. 渲染形态：SPA mode、静态预渲染与 API-only mode

### 5.1 形态总览

**结论**：「Remix = SSR 框架」只对了一半。v2 有 SSR 与 SPA mode 两态；RR7 加入了可组合的静态预渲染；RR8 加入 API-only mode（unstable）；RSC Framework Mode 在 RR7/8 仍是 experimental。四个形态可以按「HTML 何时何地生成」一张表看清。

| 形态 | 版本归属 | HTML 生成 | 服务器形态 | loader/action |
| --- | --- | --- | --- | --- |
| 经典 SSR | v1~v2 / RR7 默认 | 每请求 | 常驻服务端 | 服务端执行，随 HTML 内嵌 |
| SPA mode | v2.5.0（`ssr:false`，2.7.0 转正）/ RR7 `ssr:false` | 构建期渲染 root 出 `index.html`，运行时无服务端 | 纯静态托管 | 仅 `clientLoader`/`clientAction` |
| 静态预渲染 | RR7 `prerender` | 构建期逐路径出 `[url].html` + `[url].data` | 静态托管（可组合 SPA fallback） | 预渲染路径的 loader 构建期执行 |
| API-only mode | RR 8.5.0 `ssr:"unstable_api-only"`（unstable） | 构建期出选中路径 HTML + SPA fallback；运行时无文档渲染 | 静态 CDN + 独立 origin 的数据服务 | 服务端 loader/action 全路由可用 |
| RSC Framework Mode | RR7.9.x 起 unstable，RR8 仍 experimental | RSC Payload + HTML | Vite RSC 插件链 | RSC 语义（ServerComponent 等） |

### 5.2 SPA mode：`ssr:false` 的另一种 Remix

**结论**：SPA mode（**v2.5.0 引入，RFC #7638**）不是 future flag，而是 **Remix Vite 插件配置 `ssr: false`**（初名 `unstable_ssr`，v2.7.0 随 Vite 插件转正改名）——构建时在服务端「预渲染 root 路由」产出 `build/client/index.html`，运行时完全没有 Remix 服务器，但保留 `clientLoader`/`clientAction` 的架构写法。

**机制**：

- 构建期调用 root 路由的 server handler 渲染出 `index.html`（初始渲染不含 root 以外的路由，因此该文件可对任意路径做水合）；v2 里 root 不能导出 `loader`/`action`/`headers`（构建报错），root 只能导出 `HydrateFallback`；**RR7/8 起 root loader 允许**（构建期执行，可为应用壳提供数据），其余路由 loader 仍禁止（除非预渲染）；
- `HydrateFallback` 成为 index.html 的初始 UI 来源；
- 部署需配置 SPA fallback：所有未命中路径回退到 `index.html`（如 `sirv-cli build/client --single`）；
- 限制表：`headers`/`loader`/`action` 导出 → **构建报错**（含 root；RR7/8 起 root loader 例外）；`clientLoader` 里调 `serverLoader`/`serverAction` → **运行时报错**（没有服务端可托付）。

**边界与代价**：`ssr:false` 只是禁用**运行时** SSR——构建期仍有一次服务端渲染，所以路由仍须 SSR 安全（官方 SPA 指南特别强调这点）；无 SEO、无服务端秘密；好处是「以后想开回 SSR，UI 一行不改」。

### 5.3 RR7 静态预渲染与 SPA fallback 组合

**结论**：RR7 把「预渲染」做成一等配置：`react-router.config.ts` 里 `prerender` 与 `ssr` 组合出连续谱——从全 SSR 到全静态。产物为每路径两个文件：`[url].html`（文档请求）与 `[url].data`（客户端导航数据）。

```ts
import type { Config } from "@react-router/dev/config";

export default {
  ssr: false,                 // 无运行时 SSR
  prerender: ["/", "/blog", ...slugs.map((s) => `/blog/${s}`)],
} satisfies Config;
// prerender: true → 预渲染全部静态路径；async ({ getStaticPaths }) => [...] → 复杂逻辑；
// { paths, concurrency: 4 } → 并行预渲染
```

**机制**：

- `ssr:true` + `prerender`：选中路径构建期直出，未选中路径运行时照常 SSR；
- `ssr:false` + `prerender`：选中路径静态直出，**其余路径回退 SPA fallback**——`/` 未预渲染时 fallback 写到 `build/client/index.html`，`/` 已预渲染时写到 `build/client/__spa-fallback.html`（部署层需显式配 fallback 规则）；
- 导出校验：`ssr:false` 下 `action`/`headers` 全路由禁止；无 `prerender`（SPA Mode）时 v2 连 root 的 loader 也禁止（root 只能导出 `HydrateFallback`），RR7/8 起 root loader 允许（构建期执行）、其余路由仍禁止；有 `prerender` 时被预渲染路径匹配的路由可有 loader——因为它们的 loaderData 会在构建期确定并烧进 `.data` 文件。

**边界与代价**：预渲染的 loader 是**构建期**执行——内部若依赖运行时数据（登录态、实时库存）就烧死了；动态路径必须显式枚举（`prerender: true` 不含 `/blog/:slug` 这类参数路由）。

### 5.4 RR8 API-only mode（unstable）

**结论**：RR **8.5.0** 引入 `ssr: "unstable_api-only"`（官方标注 unstable/experimental）：生产环境不再服务端渲染文档，静态 HTML（含预渲染产物与 SPA fallback）部署在 CDN 的一个 origin，而 loader/action/重验证/懒路由发现仍由运行时服务器承载——**可以部署在另一个 origin**（`unstable_apiServerOrigin` 配置，需自配 CORS 与 `allowedActionOrigins`）。

- 语义：预渲染页面用构建期数据水合；走 SPA fallback 的页面在初始化时拉取服务端 loader 数据；服务端 loader/action 对**全部**路由可用（含未预渲染路径），常规 loader 重验证保留；默认采用懒路由发现；
- 边界：RSC Framework Mode 下被显式拒绝（二者互斥）；名字里带 `unstable_` 就意味着 minor/patch 也可能变。

**追问预答**：这与「自己写个 SPA + 独立 API」的区别在于——路由级数据协议（`.data`/turbo-stream）、重验证、类型生成、错误边界仍是框架的，相当于把 SSR 的「渲染」剥离、保留「数据」。

### 5.5 「Remix v2 只有 SSR 一条路吗」的准确回答

**结论**：不准确。v2 默认且主打 SSR，但 **2.5.0 起有 SPA mode**（`ssr:false` 出纯静态 SPA，保留数据架构）；v2 **没有** RR7 那种任意路径组合的 `prerender` 配置（v2 SPA mode 只在构建期渲染 root 一份 `index.html`）；RSC、PPR、API-only mode 均为 RR7/8 时代的演进。完整答法是按 5.1 的表分层：说清 v2 的两态、RR7 的预渲染谱系、RR8 的 API-only（注明 unstable），最后补一句「渲染形态与数据架构是两个正交决策——SPA mode 保架构弃 SSR，这正是它存在的意义」。

---

## 6. 数据序列化边界与 typed responses

### 6.1 v2 经典 JSON 序列化的三宗罪

**结论**：v2 经典模式用 `JSON.stringify` 序列化 loader/action 返回值（single fetch 指南原话："Previously, Remix used `JSON.stringify` to serialize your loader/action data over the wire"），代价集中在类型失真：

| 问题 | 现象 | 根源 |
| --- | --- | --- |
| `Date` → 字符串 | `useLoaderData` 拿到 `string`，类型与运行时双输 | `toJSON` 序列化 |
| `undefined` 丢弃 | 对象属性静默消失，`undefined` 数组元素变 `null` | `JSON.stringify` 语义 |
| `Map`/`Set`/`BigInt`/循环引用 | 报错或数据丢失 | JSON 无对应表示 |
| `json(data, { status, headers })` 的隐式协议 | 返回值必须是 `json()` 包装才能带头/状态码 | Response 中心设计 |

官方同时给过对照口径：即便开启 single fetch，**仍返回 `json()` 的路由保持 JSON 行为**（`Date` 仍是字符串），裸对象/defer 才走 turbo-stream（`Date` 是 `Date`）——序列化行为由返回值类型决定，不是全局开关。

### 6.2 single fetch 之后的改进与 typed responses

**结论**：turbo-stream 让「返回值类型 = 客户端拿到类型」成立，配合 `SerializeFrom` 类型工具与 `Future` 接口增强，Remix v2（flag 下）已具备端到端类型；RR7 的 typegen（`.react-router/types`）把 params/-loader/组件 props 全链路类型补完，是这条线的终态。

```tsx
// 开启 v3_singleFetch 类型后（v2 官方示例）
export function loader() {
  return { planet: "world", date: new Date() };
}
export default function Component() {
  const data = useLoaderData<typeof loader>();
  //    ^? { planet: string, date: Date }   —— 而非 { date: string }
}
```

**机制**：

- 类型开启方式：augment `@remix-run/node`（或 cloudflare 等）的 `Future` 接口声明 `v3_singleFetch: true`（与插件 flag 同名、分置两处）；
- 需要自定义状态码/响应头时用 `data(value, init)`——v2.13.0 由 `unstable_data` 转正，RR7 延续；`return data(value, { status })` 是带状态码的正常数据、不进边界，`throw data(...)` 等价于 `throw Response`、会进入最近边界（衔接 [error-boundaries.md](error-boundaries.md)）；
- 源码锚点：`remix-server-runtime/single-fetch.ts#SerializeFrom`（客户端序列化类型的类型层投影）；
- json/defer 的实际定义在 `remix-server-runtime/responses.ts`（`json`/`defer`/`redirect` 等；`data.ts` 里是 `callRouteLoader`/`callRouteAction` 等执行器与 `AppLoadContext`）。

**边界与代价**：类型系统覆盖的是「loader 返回 → 组件消费」这条链；`clientLoader` 与 `serverLoader` 的合并返回需要自己保证类型一致（`SerializeFrom` 按 server/client 函数分别推导）；RR7+ 的 typegen 才把路由参数与 matches 类型补齐——「v2 有 single fetch 类型、RR7 有全栈类型」是精确的版本表述。

---

## 7. 高频追问集

**Q1：Remix 为什么一直没有 RSC？现在是什么状态？**
期望答案：Remix 的数据心智是「loader/action 独立于组件树的数据边界」，而 RSC 把数据获取内嵌进服务端组件——两者是竞争性抽象，所以 v2 时代官方明确不跟。合并进 React Router 后路线转向：2025-05-15 发布 RSC Preview（Parcel 原型）、2025-07-16 发文《React Router and React Server Components: The Path Forward》、v7.7.0（2025-07-16）落 Data Mode unstable API（`unstable_RSCHydratedRouter` 等）、**v7.9.x（2025-09/10，Remix Jam 2025 前后）首次放出 RSC Framework Mode unstable**（`unstable_reactRouterRSC` Vite 插件 + 实验性 `@vitejs/plugin-rsc`），7.16.0（2025-11-13）补齐预渲染与 SPA mode 支持，RR8 时代官方文档仍标注 "experimental and subject to breaking changes"。答到「Philosophy：RSC 下 Framework Mode 底层被 React 接管、变得更简单」这一层是加分项。通用 RSC 机制见 [SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md)。

**Q2：hydration mismatch 在 Remix 项目里怎么排查？**
期望答案：① dev 读 React 的单条 diff 报错定位节点；② 无痕窗口排除扩展；③ 查 `window`/`Date`/随机/locale 与 `typeof window` 分支；④ Remix 特有三查——该路由是否 `clientLoader.hydrate=true` 且组件消费了未就绪数据、是否 SPA mode 构建期 SSR 撞浏览器 API、`__remixContext` 是否被业务代码改写；⑤ 生产在 `entry.client` 的 `hydrateRoot` 传 `onRecoverableError` 上报放量；⑥ `suppressHydrationWarning` 只作浅层逃生舱。

**Q3：defer 与 single fetch 的关键差异，说三点。**
期望答案：① **请求模型**——经典模式一次导航 N 个 `?_data=` 请求，single fetch 合并为 1 个 `{path}.data`（重验证由 `?_routes=` 细粒度控制）；② **序列化**——JSON+DeferredData 包装变为 turbo-stream，裸 Promise 直传，`Date`/`Map`/`Set`/`BigInt`/`Error`/`URL` 原样保留，`json()`/`defer()` deprecated；③ **响应语义**——headers 导出同时作用于文档与数据请求、GET 导航重验证默认值从 opt-in 翻转为 opt-out、action 4xx/5xx 默认不重验证（`shouldRevalidate` 新增 `actionStatus`）、统一 `streamTimeout`（4950ms）与 202 载荷重定向。加分点：`<Await>` 用法不变，RR7 可改 `React.use`。

**Q4：流式渲染对 SEO 有影响吗？**
期望答案：框架层面几乎没有——v2 默认 `entry.server` 用 isbot 分流，爬虫走 `onAllReady` 拿一次性完整 HTML（源码 `prohibitOutOfOrderStreaming`），普通用户才走 `onShellReady` 流式。真实风险在两处：托管平台缓冲响应导致伪流式（体验问题非 SEO 问题）；SPA fallback 配置不当产生软 404（RR7 静态形态下）。另外社交卡片类不执行 JS 的抓取器可能拿到 fallback，SEO 关键 meta 放 shell 最稳。

**Q5：SPA mode 什么时候选？**
期望答案：无 SEO 诉求但想保留 loader/action 架构的应用——内网工具、后台面板、需要登录态的运营系统。要点：数据层写法不变（`clientLoader`/`clientAction`）、构建期仍服务端渲染 root（路由须 SSR 安全）、`HydrateFallback` 成为初始 UI、以后开回 SSR 无需改 UI。有 SEO 但只要部分页面的，RR7 用 `ssr:false + prerender` 组合而非全 SPA。

**Q6：shell 发出去之后还能 redirect 或改 status 吗？**
期望答案：不能——headers/status 随 `onShellReady` 时的 Response 固化。解法分层：鉴权等必须重定向的判断放 loader 同步段（shell 前照常 3xx）；流中的重定向在 single fetch 下经 202 + `SingleFetchRedirectSymbol` 编码进载荷由客户端路由执行；流中的普通 rejection 落 `<Await errorElement>`/错误 UI；另注意早于 loader 全 settle 的 rejection 会成 unhandledRejection 崩 Node 进程，要注册顶层兜底。

**Q7：v2 经典 JSON 序列化会丢什么？single fetch 后呢？**
期望答案：`Date` 变字符串、`undefined` 属性丢弃、`Map`/`Set`/`BigInt`/循环引用不可用、函数/类实例报错；single fetch 后 turbo-stream 保 `Date`/`Map`/`Set`/`BigInt`/`RegExp`/`Error`/`URL`/`undefined`/裸 Promise，函数变 `undefined`、类实例瘦身；需自定义 status/headers 用 `data()`；类型侧 augment `Future` 接口后 `useLoaderData` 与运行时一致，RR7 typegen 补全链路。注意 `json()` 包着的返回值即使开了 flag 也仍是 JSON 行为。

---

## 8. 参考资料

**Remix v2 官方文档**

- Single Fetch 指南（版本线、`.data`/`_routes`、turbo-stream 类型清单、行为变化）：<https://v2.remix.run/docs/guides/single-fetch/>
- Streaming 指南（defer、CSP、ABORT_DELAY）：<https://v2.remix.run/docs/guides/streaming/>
- SPA mode 指南（`ssr:false`、HydrateFallback、构建产物）：<https://v2.remix.run/docs/guides/spa-mode/>
- Future flags（v3_singleFetch 背景与启用）：<https://remix.run/docs/en/2.13.1/start/future-flags>
- entry.server 约定（handleDataRequest/handleError、流式错误处理）：<https://v2.remix.run/docs/file-conventions/entry.server/>
- 版本变更记录：v2.9.0（unstable_singleFetch）<https://remix.run/docs/en/2.10.2/start/changelog>；v2.13.0（v3_singleFetch、`data()` 转正）<https://remix.run/docs/en/2.13.0/start/changelog>

**React Router（RR7/8）官方文档与博客**

- Streaming with Suspense（裸 Promise、`React.use`、streamTimeout、early rejection）：<https://reactrouter.com/how-to/suspense>
- Pre-rendering（`ssr`/`prerender`/SPA fallback/API-only 预渲染）：<https://reactrouter.com/how-to/pre-rendering>
- SPA（`ssr:false`、root 构建期预渲染、HydrateFallback）：<https://reactrouter.com/how-to/spa>
- React Server Components（experimental 现状、`unstable_reactRouterRSC`）：<https://reactrouter.com/how-to/react-server-components>
- RSC Preview 博客（2025-05-15）：<https://remix.run/blog/rsc-preview>；Path Forward（2025-07-16）：<https://remix.run/blog/react-router-and-react-server-components>；Newsletter #35（RSC Framework Mode unstable，2025-10）：<https://remix.run/newsletter/35>
- 版本变更记录：RSC FM unstable（7.9.x）<https://reactrouter.com/7.9.3/start/changelog>；7.16.0（RSC 预渲染/SPA、Server 组件导出）<https://reactrouter.com/7.16.0/start/changelog>；8.2.0（vendor turbo-stream v2）<https://reactrouter.com/8.2.0/start/changelog>；**8.5.0（API-only Mode unstable、`unstable_apiServerOrigin`）**<https://reactrouter.com/8.5.0/changelog>

**源码锚点**（tag：remix-run/remix `remix@2.17.5`；RR7+ 对照 remix-run/react-router 仓库）

- `remix-server-runtime/single-fetch.ts#SINGLE_FETCH_REDIRECT_STATUS`（=202）、`#SingleFetchRedirectSymbol`、`#encodeViaTurboStream`（4950ms 默认超时、SanitizedError/ErrorResponse/SingleFetchRedirect 插件）、`#getSingleFetchDataStrategy`（`_routes` 过滤）、`#singleFetchAction`（含 CSRF 校验）、`#SerializeFrom`
- `remix-server-runtime/data.ts#callRouteLoader` / `#callRouteAction`（`_data`/`_routes` 参数剥离；`json`/`defer` 实际定义在 `remix-server-runtime/responses.ts`）
- `remix-dev/config/defaults/entry.server.node.tsx#handleRequest`（bot 分流、onAllReady/onShellReady、ABORT_DELAY——全文已核对）与 `entry.server.cloudflare.tsx`（`renderToReadableStream` 版）
- `remix-react/components.tsx#RemixServer`（文件路径以仓库为准，目录未逐字复核）；RR 侧 `react-router` 包 `packages/react-router/lib/dom/ssr/`（`components.tsx`/`server.tsx`/`hydration.tsx`/`single-fetch.tsx`，目录已核实；`ServerRouter`/`HydratedRouter` 归属文件未逐字核实）
- turbo-stream：<https://www.npmjs.com/package/turbo-stream>（类型清单以 v2 官方指南引述为准；「循环引用」条目来自其 README，未在线复核）

**兄弟专题**：[Remix 常见面试题总结](summary.md)、[philosophy-and-evolution.md](philosophy-and-evolution.md)、[nested-routing-and-resources.md](nested-routing-and-resources.md)、[loader-action-data-flow.md](loader-action-data-flow.md)、[forms-fetchers-optimistic-ui.md](forms-fetchers-optimistic-ui.md)、[error-boundaries.md](error-boundaries.md)、[vite-and-engineering.md](vite-and-engineering.md)、[http-semantics-cache-sessions.md](http-semantics-cache-sessions.md)、[remix-vs-nextjs-selection.md](remix-vs-nextjs-selection.md)、[SSR 与 Server Components（React 专题）](../react/ssr-and-server-components.md)

---

## 附：一页速记

**管线层**

1. 文档请求 = 适配器 → 并行 loader → `renderToPipeableStream(<RemixServer>)` → shell 先发 → `__remixContext` 内嵌 → `hydrateRoot(document, <RemixBrowser/>)`；RR7 换名：`ServerRouter`/`HydratedRouter`/`__reactRouterContext`。
2. 默认 entry.server 三设计点：isbot 爬虫走 `onAllReady` 全页缓冲；真人走 `onShellReady` 流式；`ABORT_DELAY`（5000ms）兜底中止。
3. root.tsx 管整份 HTML；v2.7.0 起可导 `Layout` 统一正常/错误/水合三种外壳。

**水合层**

4. 首屏数据零请求：`__remixContext` 内嵌（defer 数据以内联脚本增量写入）；`clientLoader.hydrate=true` + `HydrateFallback` = 服务端 shell + 客户端补数（v2.4.0 引入）。
5. mismatch 排查四步：diff 报错 → 无痕排除扩展 → 查 window/Date/随机/locale → 查 hydrate=true 数据消费与 SPA 构建期 SSR；生产靠 `onRecoverableError`；`suppressHydrationWarning` 只作浅层逃生舱。

**流式层**

6. 渲染等全部 loader settle（`Promise.all`）；defer 把慢数据摘出关键路径——**先发起 Promise 再 await**，顺序反了流式失效。
7. defer = `defer({ critical, lazyPromise })` + `<Await>`/`useAsyncValue` + Suspense；补 HTML（React）+ 补数据（内联脚本）双通道；CSP 需 nonce。
8. single fetch：v2.9.0 unstable → v2.13.0 `v3_singleFetch` → RR7 默认；`?_data=` → `{path}.data`，重验证 `?_routes=`；action 4xx/5xx 默认不重验证；GET 导航重验证翻为默认重跑；headers 导出覆盖文档+数据请求。
9. turbo-stream：`Date`/`Map`/`Set`/`BigInt`/`RegExp`/`Error`/`URL`/`undefined`/裸 Promise 直传；函数→`undefined`、类实例瘦身；`streamTimeout` 4950ms；Node 20+/undici 前置；`data()`（v2.13.0 转正）管带状态的返回。

**边界层**

10. shell 发出后 headers/status 永不可改：鉴权 redirect 必须在 loader 同步段；流中重定向 single fetch 走 202+载荷由客户端执行；流中 rejection 进 Await error UI；早 rejection 可崩 Node 进程，须顶层 `unhandledRejection` 兜底。
11. SEO：爬虫拿完整缓冲 HTML（bot 分流），风险在宿主缓冲响应与 SPA fallback 软 404；fallback 是产品确认过的首屏，不是加载动画。

**形态层**

12. SPA mode = `ssr:false` 配置（**不是 future flag**；v2.5.0 引入/2.7.0 转正）：构建期渲 root 出 `index.html`，`loader`/`action`/`headers` 构建报错，仅 `clientLoader`/`clientAction`。
13. RR7 `prerender`：每路径出 `[url].html` + `[url].data`；`ssr:false` + 部分预渲染时 SPA fallback 写 `index.html`（`/` 未预渲染）或 `__spa-fallback.html`（已预渲染）。
14. RR 8.5.0 API-only mode（`ssr:"unstable_api-only"`，unstable）：CDN 静态 HTML + 独立 origin 数据服务（`unstable_apiServerOrigin`）；「v2 只有 SSR」是错的说法——v2 有 SSR 与 SPA mode 两态，预渲染谱系是 RR7 的增量。

**一句话**

> Remix 渲染层的全部考点可以压缩成一句因果：**嵌套路由的并行 loader 决定了「等最慢者」的默认形态，defer 与 single fetch 是对它先后两代的修正——但 shell 一旦发出，HTTP 的头、状态码与重定向就再也不受你控制；2026 年的答案是把这套心智连同 flag 一起迁进 React Router Framework Mode。**
