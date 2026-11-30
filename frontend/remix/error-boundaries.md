# 错误边界：路由级错误模型、状态码与排查

> 一句话概括：Remix 把「loader/action 抛的响应」和「渲染抛的异常」统一建模为**路由树的状态**——错误交给最近的导出 `ErrorBoundary` 的路由（含出错路由自身），边界只替换该分支的 `<Outlet/>` 内容、父级布局与兄弟分支存活，document 响应的状态码随边界内抛出的 Response 走（404/401 直达 SEO、CDN 与监控）。本文讲清这套模型的传播规则、类型收窄、v1→v2 边界演进、HTTP 语义与排查手法。

预计阅读时间：大约 65 分钟

所属主题：[Remix 常见面试题总结](summary.md)

本文以 **Remix v2（最终维护版线 2.17.x）** 为 API 基线：Remix v2 已于 **2026-06-17 随 React Router v8 发布宣布 EOL**，其框架特性已合并进 **React Router 7+ Framework Mode**（v7 2024-11-22 发布；v8 2026-06-17 发布）；Remix 3 是不基于 React 的全新框架（3.0.0 stable 已于 2026-10-01 发布——Remix Jam 2026 于 10-02 举行，「Jam 前夜」即 10-01；官方渠道为 Newsletter、博客无单独 GA 文），涉及处单独注明。`useRouteError`/`isRouteErrorResponse` 在 React Router 7/8 中位于 `react-router` 包内**同名导出**，单 `ErrorBoundary` 模型沿用。源码锚点用 `包名/路径#导出名` 形式，v2 对照 GitHub `remix-run/remix` 仓库 tag `remix@2.17.5`；React Router 6.4+ 的数据路由引擎 `@remix-run/router` 源码在 `remix-run/react-router` 仓库维护。总结文档第 6 章给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开；个别未能逐行核实的版本细节在文中显式标注。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.2、2.1~2.2、3.1、6 | 错误交给谁、`useRouteError` 怎么收窄、v1 双边界去哪了、追问集 |
| 中级（1~3 年） | 全部，重点 1.3、1.4、2.3、3.2~3.3、4.1 | 三层边界结构、生产错误清洗、状态码管线、单边界的好处 |
| 高级（3 年+） | 1.4、2.4、4.2~4.4、5 全部 | 数据请求错误形态、single fetch 聚合、`handleError`/`onError` 双通道、排查决策树 |
| 选型/架构 | 3.3、4.4、5.2~5.3、6 | 边界层级设计、观测体系（服务端 + 客户端）、v2→RR7 迁移时的错误处理动作 |

目录：

1. 错误模型：错误是路由状态的一部分
2. `useRouteError` 与类型收窄
3. v1→v2：从双边界到单边界
4. 状态码与 HTTP 语义
5. 排查手册：错误去哪了、为什么没被接住
6. 高频追问集
7. 参考资料
- 附：一页速记

---

## 1. 错误模型：错误是路由状态的一部分

### 1.1 六类错误源与统一出口

**结论**：Remix 官方口径是「自动捕获**大多数**错误，渲染离出错位置最近的边界」。捕获范围覆盖**六类**：浏览器渲染、服务端渲染、初始 SSR document 请求中的 loader/action、客户端导航中的 loader/action。SPA 里「数据请求失败要自己在组件里 try/catch」的职责，在 Remix 中被上提到了框架层。

v2 官方文档（`v2.remix.run/docs/guides/errors`）原文列举：

> "Remix will automatically catch errors and render the nearest error boundary for errors thrown while:
>
> - rendering in the browser
> - rendering on the server
> - in a `loader` during the initial server-rendered document request
> - in an `action` during the initial server-rendered document request
> - in a `loader` during a client-side transition in the browser (Remix serializes the error and sends it over the network to the browser)
> - in an `action` during a client-side transition in the browser"

| 错误源 | 发生位置 | 错误如何到达边界 |
| --- | --- | --- |
| 浏览器渲染错误 | 客户端组件渲染期 | React 错误边界机制（框架内部 `RenderErrorBoundary`）捕获 |
| 服务端渲染错误 | SSR 渲染期 | 服务端直接把边界渲染进 HTML |
| document 请求的 loader/action | SSR 数据获取期 | 引擎把错误放进 `StaticHandlerContext`，渲染时由边界接管 |
| 客户端导航的 loader/action | 浏览器数据请求 | 服务端以错误响应返回（序列化），客户端路由器重建后交给边界 |
| 渲染期流式补发错误（defer/流内段；官方六类之外的补充场景） | SSR 后半段 | 边界内注入错误 UI（见 [ssr-hydration-and-streaming.md](ssr-hydration-and-streaming.md)） |

注意官方用的是 "**most** errors" 而非 "all"——event handler 与异步回调中的错误不在捕获范围（见 5.1）。

### 1.2 传播规则：就近接住，父级布局存活

**结论**：路由树里**每个路由都是潜在边界**。规则按两条执行：

1. 出错路由**自身导出了 `ErrorBoundary`** → 自己的边界接，渲染在该段组件的位置、嵌在父级路由内；
2. 自身没导出 → 错误**向上冒泡到最近的、导出了边界的祖先路由**，一路到 root；root 也没写就用框架默认边界。

边界渲染时**只替换该边界之下的分支**：父级布局 UI 存活、兄弟分支不受影响、用户已积累的客户端状态不丢。官方两段原话把这两件事说尽了：

> "When there is an error in your route component, the `ErrorBoundary` will be rendered in its place, nested inside any parent routes. `ErrorBoundary` components also render when there is an error in the `loader` or `action` functions for a route, so all errors for that route may be handled in one spot."（`v2.remix.run/docs/route/error-boundary`）

> "If a nested route exports an error boundary, then any errors below it will be caught and rendered there. This means that the rest of the surrounding UI in the parent routes _continue to render normally_ so the user is able to click another link and not lose any client-side state they might have had." / "If a route doesn't have an error boundary, the error 'bubbles up' to the closest error boundary, all the way to the root."（`v2.remix.run/docs/guides/errors`）

**机制**（源码级，两段接力）：

第一段在**路由引擎**：loader/action 抛错时，错误不是记在出错路由名下就完事，而是被归到「最近的有边界的路由」名下——引擎按 `findNearestBoundary(matches, 出错路由id)` 向上找带 `hasErrorBoundary` 的 match（`@remix-run/router` 引擎——React Router 仓库的独立包，未在本仓库核验；action 错误、GET 提交 pendingError、splat 发现失败等路径均走该函数）。URL 完全未匹配时走 `handleNavigational404`，直接在根边界挂 404 错误。

第二段在**渲染循环**：渲染时若 `state.errors` 非空，匹配树**从出错位置截断**——react-router 6.30 `lib/hooks.tsx#_renderMatches`（Remix v2 复用同一渲染循环）：

```ts
// If we have data errors, trim matches to the highest error boundary
let errorIndex = renderedMatches.findIndex(
  (m) => m.route.id && errors?.[m.route.id] !== undefined
);
renderedMatches = renderedMatches.slice(
  0,
  Math.min(renderedMatches.length, errorIndex + 1)
);
```

每个有边界的 match 外面都包一层内部 `RenderErrorBoundary`（类组件），注释原话交代了渲染错误的冒泡方向：

```ts
// Only wrap in an error boundary within data router usages when we have an
// ErrorBoundary/errorElement on this route.  Otherwise let it bubble up to
// an ancestor ErrorBoundary/errorElement
```

所以两类错误的接力路径略有差别：**数据错误**（loader/action）由引擎直接记到最近边界名下、渲染循环截树渲染；**渲染错误**由 `RenderErrorBoundary` 的 `getDerivedStateFromError` 沿组件树向上冒到最近的有边界 match。殊途同归：**「最近的、有边界的路由」渲染 `ErrorBoundary`，其下整支替换**。

```mermaid
flowchart TB
    E["loader/action/渲染抛错<br/>（路由 X）"] --> Q{"X 自己导出<br/>ErrorBoundary？"}
    Q -- 是 --> B1["X 的边界渲染<br/>（替代 X 的组件，嵌在父级里）"]
    Q -- 否 --> B2["引擎 findNearestBoundary<br/>沿匹配链向上查找"]
    B2 --> N{"存在带边界的祖先？"}
    N -- 是 --> B3["祖先 Y 的边界渲染<br/>替代 Y 的 <Outlet/> 分支"]
    N -- 否 --> ROOT["root 边界兜底<br/>（root 没写 → 框架默认边界，整页接管）"]
    B1 --> R["边界之下的分支整支替换<br/>父级布局与兄弟分支存活"]
    B3 --> R
```

**边界与代价**：

- 边界路由自己的组件/布局**不**被替换——被替换的是它 `<Outlet/>` 里的内容（若边界就是出错路由自身，则替换其默认导出组件）。「错误整页换掉」只在错误冒到 root 时发生；
- 子段没导边界时错误会被父段「接走」——错误对象本身不丢（父段边界里 `useRouteError` 拿到的就是原始错误），丢的是你预期的「就近 UI」；这是 5.1 排查的第一大坑；
- 边界渲染时 `<Links>`/`<Meta>` 的匹配树同样截断：`remix-react/components.tsx#getActiveMatches` 按第一个带错误的 match 截取（注释："When an error boundary is rendered, we slice off matches up to the boundary"），错误页的 meta/links 只来自边界路由及其祖先。

**实践/追问**：嵌套路由模型（段 = 数据单元 = UI 单元 = 错误单元）的完整展开见 [nested-routing-and-resources.md](nested-routing-and-resources.md)；React 裸 error boundary 的通用机制（捕获范围、恢复手段）属 React 语义，见 [React 常见面试题总结](../react/summary.md)，本文不复述。

### 1.3 三层边界结构：路由边界 → root 边界 → 框架文档级兜底

**结论**：生产级应用应该按三层设计边界，每一层的职责不同。

| 层次 | 写在哪 | 职责 | 拿到什么 |
| --- | --- | --- | --- |
| 路由级边界 | 各路由模块导出 `ErrorBoundary` | 就近降级：4xx 文案、分支级重试 UI | `useRouteError()`；可读路由上下文 |
| root 边界 | `app/root.tsx` 导出 `ErrorBoundary` | 整页兜底（用户最后看到的东西） | `useRouteError()`；**必须渲染 `<Links/>` `<Meta/>` `<Scripts/>`** |
| 框架默认边界 | 无需写（`remix-react/errorBoundaries.tsx#RemixRootDefaultErrorBoundary`） | 没写 root 边界时的默认错误页 | 控制台 `console.error` + 默认 UI |

root 边界的官方要求（`v2.remix.run/docs/guides/errors`）：

> "You'll want to make sure to still render the `Links`, `Meta`, and `Scripts` components because the whole document will mount and unmount when the root error boundary is rendered."

```jsx
// app/root.tsx —— 整页兜底边界
export function ErrorBoundary() {
  const error = useRouteError();
  console.error(error); // 客户端侧最低限度的可见性
  const status = isRouteErrorResponse(error) ? error.status : 500;
  return (
    <html lang="zh-CN">
      <head>
        <title>{status === 404 ? "页面不存在" : "出错了"}</title>
        <Meta />
        <Links />
      </head>
      <body>
        {/* 品牌化降级 UI；404 与 5xx 分支 */}
        <Scripts />
      </body>
    </html>
  );
}
```

**机制**（框架默认边界长什么样，`remix-react/errorBoundaries.tsx` @ remix@2.17.5）：

- `RemixRootDefaultErrorBoundary` 对 thrown Response 统一渲染 `status statusText`（无逐状态码分支），对其他值先归一化为 `Error` 再渲染 "Application Error" + 红底 `<pre>` stack，并附带一段面向开发者的 💿 提示脚本（指向官方 errors 指南）；
- 外层还有一整个 app 级的 `RemixErrorBoundary` 类边界：当错误从 root 的 `Layout` 渲染中冒出来时，以 `isOutsideRemixApp` 模式渲染**完整 `<html>` 文档**——源码注释解释了为什么：此时若再往 `document` 里塞 `<div>` 会抛错并循环 React；
- v2 的 root 路由若导出了 `Layout`，`getRouteComponents`（`remix-react/routes.tsx`）会把 root 边界包进 `<Layout>` 内：**Layout 自身抛错则越过这一切、落到外层文档级兜底**——Layout 顶层不要放不可靠操作（见 Q5）。

**边界与代价**：root 边界里拿不到失败段的 loaderData（loader 都失败了）；需要降级数据的段应该在 loader 内部 try/catch 兜底返回，而不是指望边界。成功执行的**祖先段**数据在错误渲染期仍可经 `useRouteLoaderData(routeId)` 读取（如 root 的用户信息），这是错误页保留导航壳的常用手法。

**实践/追问**：错误也是路由状态的一部分——「哪段出错、由谁的边界渲染」可以用 `useMatches()` 对照 URL 分段推断；这是面试里区分「背过 API」和「理解路由树」的好问题。

### 1.4 与 React 裸 error boundary 的关系

**结论**：Remix 的 `ErrorBoundary` 路由导出**不是** React 类错误边界本身，而是框架在其上扩展的一层「数据 + 渲染错误」统一处理层。

| 错误类别 | React 裸边界能不能接 | Remix 怎么做 |
| --- | --- | --- |
| 子树渲染错误 | 能（class boundary / `componentDidCatch`） | 框架在每个有边界的 match 外包内部 `RenderErrorBoundary`，捕获后渲染路由的 `ErrorBoundary` 导出 |
| loader/action 错误 | **不能**（不在渲染管道里） | 路由引擎主动捕获、作为路由状态记入 `state.errors`，渲染循环把边界当作该路由的 errorElement 渲染 |
| event handler / 异步回调错误 | 不能 | 同样不能——需代码内 try/catch（5.1） |
| SSR 渲染错误 | 不能（React 边界只在客户端生效） | 框架在服务端渲染循环中处理，边界直接进 HTML |

一句话：**loader/action 错误能进边界这件事，本身就是 Remix 对 React 语义的扩展**——错误被当成「路由数据获取的结果之一」处理，而不是靠 React 的捕获机制。这也是「Remix 把错误建模为路由状态」这个说法的技术含义。

---

## 2. `useRouteError` 与类型收窄

### 2.1 `useRouteError` 返回「抛出来的任何东西」

**结论**：`useRouteError(): unknown`。它不是「拿错误对象」的 API，而是「拿这段路由最近一次失败时被抛出的值」的 API——值可能来自 loader/action 的抛出，也可能来自渲染异常。**类型收窄是使用者的责任**，标准顺序是：`isRouteErrorResponse` → `instanceof Error` → unknown 兜底。

**机制**（react-router `lib/hooks.tsx#useRouteError`，v2 同源）：

```ts
export function useRouteError(): unknown {
  let error = React.useContext(RouteErrorContext);
  // ...
  // If this was a render error, we put it in a RouteError context inside
  // of RenderErrorBoundary
  if (error !== undefined) {
    return error;
  }
  // Otherwise look for errors from our data router state
  return state.errors?.[routeId];
}
```

两个来源按优先级取值：渲染错误来自 `RenderErrorBoundary` 塞进 `RouteErrorContext` 的值；数据错误来自 `state.errors[当前路由id]`。注意 `routeId` 是**当前上下文路由**——在父段边界里拿到的就是被引擎归到父段名下的那个错误（1.2）。

**收窄对照表**：

| loader/action 里的写法 | 边界里 `useRouteError()` 收到 | 典型场景 |
| --- | --- | --- |
| `throw new Response("Not Found", { status: 404 })` | `ErrorResponse`：`{ status: 404, statusText: "Not Found", data: "Not Found" }` | 资源不存在 |
| `throw data({ reason }, { status: 422 })` | `ErrorResponse`，`data` 为结构化对象 | 需要带结构化 payload 的 4xx；**必须是 `throw`**——`return data(...)` 只是带状态码的正常数据、不进边界（版本归属见 2.2） |
| `throw new Error("boom")` | `Error` 实例；**生产环境被清洗**（2.3） | 非预期异常 |
| `throw redirect("/login")` | **不是错误**：框架执行 302，边界不参与 | 鉴权跳转 |
| `throw "字符串"` / 任意值 | 原样到达，只能走 unknown 兜底 | 反模式：错误值不可控 |

官方对 Response 的处理描述（`v2.remix.run/docs/route/error-boundary`）：

> "When a `Response` is thrown, it will be automatically unwrapped into an `ErrorResponse` instance with status/statusText/data fields so that you don't need to bother with `await response.json()` in your component. To differentiate thrown `Response`'s from thrown `Error`'s you can use the `isRouteErrorResponse` utility."

**边界与代价**：`throw` 的值越随意，边界里的收窄链越脆弱。工程约定：**loader/action 只抛两种东西**——`Response`（或 `data()`）与 `Error`；其余类型一律先包装。

### 2.2 `isRouteErrorResponse`：只认「引擎包装的 ErrorResponse」

**结论**：`isRouteErrorResponse` 判定的是路由引擎把 thrown Response **unwrap 后重建的 `ErrorResponse` 实例**（引擎内部类 `ErrorResponseImpl`），而不是「长得像响应的对象」。直接 `throw { status: 404 }` 这类普通对象不会被判定为 Response 错误。

**机制**：

- v2 的 `remix-react` 不自己实现判定——`errorBoundaries.tsx` 顶部直接 `import { isRouteErrorResponse } from "react-router-dom"`（RR 7/8 中为 `react-router` 包内同名导出）；
- 引擎侧证据：`remix-server-runtime/server.ts#handleDocumentRequest` 在入口渲染抛出 Response 时做同样的 unwrap——`new ErrorResponseImpl(error.status, error.statusText, data)`，并注释 "If they threw a response, unwrap it into an ErrorResponse like we would have for a loader/action"；
- `ErrorResponse` 除公开的 `status/statusText/data` 外还挂有内部 `error` 字段存原始异常（`server.ts#errorResponseToJson` 中 `errorResponse.error || new Error("Unexpected Server Error")` 可证）——这正是 `handleError` 能区分「预期 Response」与「引擎内部错误」的依据（4.4）。

**标准写法**（可运行示例）：

```ts
// app/routes/concerts.$city.tsx
import { json, redirect } from "@remix-run/node"; // RR7: from "react-router"

export async function loader({ params }: LoaderFunctionArgs) {
  const city = await getCity(params.city);
  if (!city) {
    throw new Response("Not Found", { status: 404 });        // 预期错误：进边界，HTTP 404
  }
  const user = await requireUser();                          // 未登录内部跳 redirect("/login")
  if (!user.canView(city)) {
    throw new Response("Forbidden", { status: 403 });
  }
  return json(await getSchedule(city));                      // 正常数据
}

export function ErrorBoundary() {
  const error = useRouteError();
  if (isRouteErrorResponse(error)) {
    return <h1>{error.status} {error.statusText}</h1>;       // ① 引擎包装的 Response
  }
  if (error instanceof Error) {
    return <h1>{error.message}</h1>;                          // ② Error（生产已被清洗，见 2.3）
  }
  return <h1>Unknown Error</h1>;                              // ③ unknown 兜底
}
```

**data() 的版本归属**（重要注记）：`data()` 是 Single Fetch 体系下替代 `json()/defer()` 的「带状态码/响应头返回数据」工具。版本已核实——**Remix v2.11.0**（2024-08-01，#9769）引入 `unstable_data()`（`@remix-run/node` CHANGELOG："Single Fetch: Add a new `unstable_data()` API as a replacement for `json`/`defer` when custom `status`/`headers` are needed"），**v2.13.0**（2024-10-11）稳定为 `data()`（Stabilized APIs：`unstable_data → data`）；**React Router 6.25.0** 同步引入 `unstable_data()`，RR7 起为稳定 API。需要给表单返回 422 结构化错误但不打断渲染的场景见 [forms-fetchers-optimistic-ui.md](forms-fetchers-optimistic-ui.md)。

**边界与代价**：`isRouteErrorResponse` 为 true 只说明「这是一次 HTTP 语义的预期失败」，**不代表可以安全渲染 `error.data`**——data 是你抛出去的任意值，类型得自己保证。

### 2.3 生产环境的错误清洗：Error 给开发者，Response 给用户

**结论**：生产模式下，服务端非预期异常到达浏览器前会被清洗——`error.message` 变为 `"Unexpected Server Error"`、`stack` 被剥掉。**想让用户在边界里看到具体信息，唯一通道是抛 Response/`data()`**。这是「预期错误用 thrown Response、非预期错误用 throw Error」分工的根本原因。

官方原话（`v2.remix.run/docs/guides/errors`）：

> "In production mode, any errors that happen on the server are automatically sanitized to prevent leaking any sensitive server information (such as stack traces) to the client. This means that the `Error` instance you receive from `useRouteError` will have a generic message and no stack trace… If you want to trigger an error boundary and display a specific message or data in the browser, then you can throw a `Response` from a `action`/`loader` with that data instead."

**机制**：`remix-server-runtime/server.ts` 在 document 渲染前执行 `context.errors = sanitizeErrors(context.errors, serverMode)`；数据请求侧同理由 `serializeError` 按 `serverMode` 决定是否携带 stack。

**边界与代价**：

- dev 模式保留完整 message/stack，**生产却只剩通用文案**——依赖 `error.message` 做业务分支（如判断错误类型）的代码上线即翻车；要区分错误类别用 `data()` 的结构化字段，不要用 message 文本；
- 清洗只针对「Error 实例」通道；thrown Response 的 `data` 本来就是你主动下发的，不受清洗影响——这是它适合承载用户文案的原因，但**也意味着别把敏感信息塞进 `data`**（它是按你要给用户看的东西设计的）。

### 2.4 404 的两种来源：loader 抛出与未匹配路由

**结论**：404 有两条进入边界的路径，语义不同：

1. **loader 主动抛**：`throw new Response(null, { status: 404 })`——「路由匹配上了，但资源不存在」，状态码直达 document 响应（4.1）；
2. **URL 未匹配任何路由**：引擎 `handleNavigational404` 直接在根边界挂一条引擎自造的 404 `ErrorResponse`（`@remix-run/router` 引擎，RR 6.4+ 同源）。工程上更常用 splat 路由（`app/routes/$.tsx`）导出自己的 404 边界接管兜底 UI，而不是用框架默认页。

**边界与代价**：splat 路由是嵌套树里的「catch-all 段」，它自己的边界会**先于** root 接住未匹配错误；如果你在某个父路由下定义了更具体的 splat（如 `concerts/$.tsx`），就近原则同样生效。

---

## 3. v1→v2：从双边界到单边界

### 3.1 v1 的双边界模型

**结论**：v1 用两个导出、两条独立的就近链处理两类错误：`CatchBoundary` 接**抛出的 Response**（组件里用 `useCatch()` 取），`ErrorBoundary` 接**其余异常**（错误经 **props** 传入）。「预期错误」与「非预期错误」在 v1 是两套心智。

| | v1 `CatchBoundary` | v1 `ErrorBoundary` |
| --- | --- | --- |
| 接什么 | thrown Response | 其他一切异常 |
| 取错误 | `useCatch()` | props：`function ErrorBoundary({ error })` |
| 没写时 | 冒泡到最近的祖先 CatchBoundary | 冒泡到最近的祖先 ErrorBoundary |

### 3.2 v2 合一：`future.v2_errorBoundary` 的考证

**结论**：单一边界在 v1 后期以 future flag 预演，**v2 起移除 flag、成为唯一行为**——「默认开启的版本」就是 Remix v2.0 本身（2023-09-15）。

版本考证（均已对照官方文档核实）：

- **v1.16.0 文档**（`remix.run/docs/en/1.16.0/route/error-boundary-v2`）已提供 `future.v2_errorBoundary` 选择性开启："You can opt-in to the new ErrorBoundary API with a future flag"；
- **v2 升级指南**（`remix.run/docs/en/main/start/v2`）明确了合并语义：

> "In v1, a thrown Response rendered the closest CatchBoundary while all other unhandled exceptions rendered the ErrorBoundary. In v2 there is no CatchBoundary and all unhandled exceptions will render the ErrorBoundary, response or otherwise. Additionally, the error is no longer passed to ErrorBoundary as props but is accessed with the useRouteError hook."

**迁移动作**：删 `CatchBoundary` 与 `useCatch()`；`ErrorBoundary({ error })` 改为零 props + `useRouteError()`；对原 CatchBoundary 内容用 `isRouteErrorResponse(error)` 分支承接。RR7/8 沿用单边界模型（`errorElement`/`ErrorBoundary` 路由属性同名），迁移中错误处理层几乎零改动——完整迁移路径见 [philosophy-and-evolution.md](philosophy-and-evolution.md)。

### 3.3 单一边界模型的好处（面试表达）

**结论**：合并不是省事，而是把「错误的分类学」从**边界层**移到了**类型收窄层**。

1. **心智收敛**：v1 要先回答「这是 Response 还是异常」才能决定看哪个边界；v2 里所有错误进同一个组件，开发者只写一条收窄链（2.1），分类成本从「选边界」变成「`isRouteErrorResponse` 一行」；
2. **状态码语义统一**：4xx/5xx 与异常共用同一条传播规则（就近边界 + 状态码直达 document 响应），不再有「CatchBoundary 链」与「ErrorBoundary 链」两套就近逻辑可能分叉的问题；
3. **为 single fetch 铺路**：单请求模型下每个路由段的结果可能是数据也可能是错误，统一的「边界即路由状态」模型让流内错误编码（4.3）无需区分双通道。

**边界与代价**：单边界把两类错误挤进一个组件，如果收窄链写得不完整（漏 unknown 兜底），两类错误的处理会互相干扰——这是 v2 代码审查中最高频的错误边界问题。

---

## 4. 状态码与 HTTP 语义

### 4.1 document 请求：状态码从哪来

**结论**：SSR document 请求的 HTTP 状态码**不是** entry.server 里随手写的 200，而是取自路由渲染上下文的 `statusCode`——边界内抛出的 Response 的 status 就是响应状态码，未捕获异常是 500。这是「loader 抛 404 → 浏览器收到 404」的机制根源，也是 Remix 与「SPA 永远 200」方案的分水岭（SEO、CDN、监控都认状态码）。

**机制**（源码链，全部对照 `remix@2.17.5` 核实）：

1. `remix-server-runtime/server.ts#handleDocumentRequest`：调用 entry.server 的 `handleRequest` 时传入 `context.statusCode`——`handleDocumentRequestFunction(request, context.statusCode, headers, entryContext, loadContext)`；
2. 出错时引擎先做第二遍渲染：`getStaticContextFromError(...)`（`@remix-run/router` 引擎），源码注释即 "Get a new StaticHandlerContext that contains the error at the right boundary"——错误被放到最近边界的位置，statusCode 随错误内容确定（thrown Response → 其 status；非预期异常 → 500）；
3. 默认 `entry.server.node.tsx`（`remix-dev/config/defaults/entry.server.node.tsx`）直接以该值构造响应：`new Response(stream, { status: responseStatusCode })`；
4. `NO_BODY_STATUS_CODES`（100/101/204/205/304）返回无 body 响应；
5. 双重兜底：`staticHandler.query` 本身抛错 → `new Response(null, { status: 500 })`；entry.server 渲染函数自己抛错 → `returnLastResortErrorResponse`（`"Unexpected Server Error"`、text/plain、500）。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant A as 适配器/entry.server
    participant E as 路由引擎
    B->>A: GET /concerts/nowhere（document 请求）
    A->>E: staticHandler.query(request)
    E->>E: loader 抛 404 Response<br/>findNearestBoundary → 放入边界
    E->>E: getStaticContextFromError<br/>context.statusCode = 404
    E-->>A: context（含错误与 statusCode）
    A->>B: new Response(HTML, { status: 404 })
    Note over B: 边界 UI + 真实 404 状态码<br/>SEO/CDN/监控直接可用
```

**边界与代价**：状态码只在**响应头发出前**有效——流式渲染中 shell 已发出后发生的错误，`onError` 回调把 `responseStatusCode` 改成 500 也来不及了（响应已 resolve）。这与 React SSR「响应头不可撤回」的约束一致（机制见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 的流式渲染一节与 [ssr-hydration-and-streaming.md](ssr-hydration-and-streaming.md)）。

**实践/追问**：`headers` 导出与缓存头合并发生在同一条链路上（`getDocumentHeaders(build, context)`）；错误页的 `Cache-Control` 要单独考虑——4xx 页面被 CDN 缓存通常是事故。

### 4.2 数据请求（`?_data=`）的错误形态

**结论**：客户端导航的 loader/action 错误没有 HTML 载体——数据请求以「错误响应」返回，客户端路由器**据此重建错误**，交给与 SSR 完全相同的「最近边界」渲染。这就是 `isRouteErrorResponse` 在客户端导航同样成立的原因。

| 请求 | 错误形态 | 状态码 |
| --- | --- | --- |
| document 请求 | 错误边界渲染进 HTML | 边界内 thrown Response 的 status；异常 500（4.1） |
| `?_data=` 数据请求 | JSON 错误体 + `X-Remix-Error: yes` 响应头 | `ErrorResponse` 的 status（异常 500） |
| single fetch 单请求 | 错误编码进 turbo-stream 流，按路由分发（4.3） | 单响应，状态码语义见 4.3 |

**机制**（`remix-server-runtime/server.ts#errorResponseToJson`）：数据请求的错误响应以 `status/statusText` 取自 `ErrorResponse`、body 为 `serializeError(errorResponse.error || new Error("Unexpected Server Error"), serverMode)`，并携带 `X-Remix-Error` 头标识错误通道——生产模式下 body 中的 message 已被清洗（2.3）。thrown Response 的 `status` 在这条链路上保留；其 data 如何在响应体内编码（客户端重建 `ErrorResponse` 的确切 wire 格式）**未能逐行核实**，此处以「状态码保留 + 客户端按 ErrorResponse 重建」为准。

**边界与代价**：数据请求错误对用户不可见（除非边界渲染降级 UI），对**监控**却是最该抓的信号——`X-Remix-Error` 头与响应状态码可直接做接入层告警规则。

### 4.3 single fetch 下的错误聚合

**结论**：开启 `future.v3_singleFetch`（v2.9 引入 unstable、v2.13 稳定；RR7 起默认）后，所有 loader/action 的结果与错误合并进**一条 turbo-stream 流**：错误不再体现为「某一路由的独立失败请求」，而是在流内按路由编码、客户端按 `routeId` 重建，最终仍走同一套「最近边界」渲染规则。错误模型没变，变化的是**传输与聚合层**。

已核实的三个要点（`v2.remix.run/docs/guides/single-fetch`）：

- turbo-stream 原生携带错误对象："The following data types can be streamed down directly via turbo-stream: BigInt, Date, **Error**, Map, Promise, RegExp, Set, Symbol, and URL. Subtypes of Error are also supported as long as they have a globally available constructor on the client"；
- 流超时先于渲染器 abort：`streamTimeout` 默认 4950ms（"a value that was chosen to be just under the current 5000ms ABORT_DELAY"）——先取消 turbo-stream、"automatically reject any pending promises and stream up those errors to the client"，再轮到 React 渲染器 abort，保证拒绝能流上去而不是整页 500；
- **action 4xx/5xx 默认不再触发 loader revalidation**（"if an `action` returns or throws a `Response` with a 4xx/5xx status code, Remix will _not revalidate_ loaders by default"）——表单验证失败后页面数据保持原样的行为变化。

**边界与代价**：错误聚合是「传输层合并、语义层不分」——边界粒度仍是路由段；排查时要适应「一个请求里混合了 N 个路由的成功与失败」的网络面板形态。

### 4.4 错误观测：`handleError` 与 `onError` 双通道

**结论**：`ErrorBoundary` 是 UI 降级组件，不是观测通道——RR 官方原话："`ErrorBoundary` isn't sufficient for logging and reporting errors"。完整观测 = **服务端 `handleError`**（entry.server 导出）+ **客户端 `onError`**（RR7 的 `RouterProvider`/`HydratedRouter` prop）。

| | `handleError`（v2 全系 + RR7） | `onError`（RR7） |
| --- | --- | --- |
| 位置 | `app/entry.server.tsx` 导出 | `<RouterProvider onError>` / `<HydratedRouter onError>` |
| 接什么 | 服务端捕获的**非预期错误**；**不含** thrown Response | 客户端 loader/action/渲染错误 |
| 签名 | `(error: unknown, { request, params, context }: LoaderFunctionArgs | ActionFunctionArgs)` | `(error, { location, params, pattern, errorInfo })`，`errorInfo` 仅渲染错误携带（来自 `componentDidCatch`） |
| 版本 | v2 即有（docs `file-conventions/entry.server#handleerror`） | 以 `unstable_onError` 引入（引入小版本未能核实：7.5.0 changelog 尚无、7.9.5 文档已有）；**7.11.0（2025-12-17）转正为 `onError`** |

**`handleError` 的四条已核实语义**（v2 docs + `remix-server-runtime/server.ts`）：

1. **接管默认日志**："By default, Remix will log encountered server-side errors to the console… export an optional `handleError` function which will give you control (**and will disable the built-in error logging**)";
2. **不接 thrown Response**："this does not handle thrown `Response` instances from your `loader`/`action` functions… If you are detecting a scenario and throwing a 401/404/etc. `Response` in your `loader`/`action` then it's an expected flow handled by your code. If you also wish to log or send those to an external service, that should be done at the time you throw the response."——源码佐证：`server.ts` 仅对 `!isRouteErrorResponse(err) || err.error` 调用 `handleError`（引擎自造的内部错误，如未匹配路由的 404，因携带内部 error 字段仍会进入）；
3. **中断请求不上报**：Remix 的取消与竞态处理会大量 abort 请求，模板统一用 `if (!request.signal.aborted)` 守卫；
4. **流式渲染的边界**："your own `handleError` implementation will only handle errors encountered during the initial shell render. If you encounter a rendering error during subsequent streamed rendering, you will need to handle these errors manually"——流中错误要在 `renderToPipeableStream` 的 `onError` 回调里处理，用 `onShellReady` 切换 boolean 区分 shell 前/后。

```ts
// app/entry.server.tsx —— 双通道的服务端一侧
export function handleError(
  error: unknown,
  { request, params, context }: LoaderFunctionArgs | ActionFunctionArgs
) {
  if (!request.signal.aborted) {           // ③ 中断请求不上报
    sendErrorToErrorReportingService(error, { url: request.url, params });
    console.error(error);                  // 文档要求：仍保留 console 可见性
  }
}
```

**实践/追问**：v2 无客户端全局钩子，客户端非预期错误的上报靠边界内代码（root 边界的 `console.error`/上报 SDK）兜底——迁到 RR7 后应把这条链路升级为 `onError`，实现「服务端 + 客户端」非预期错误的全量捕获。

---

## 5. 排查手册：错误去哪了、为什么没被接住

### 5.1 错误「消失」的五种原因

**结论**：排查 Remix 错误的第一分叉是「**哪一段抛的、被谁的边界接的**」——因为「最近的、有边界的路由」未必是你以为的那一段。

| 现象 | 机制 | 排查动作 |
| --- | --- | --- |
| 「我以为错误在我段，结果整块布局被换掉了」 | 出错子段没导出边界 → 引擎 `findNearestBoundary` 把错误归给父段，父段边界替代其 `<Outlet/>` 分支（1.2） | 确认渲染的是哪个路由的边界；给每个边界写上所属路由标识；该就近的就近导出 |
| 「错误压根没进边界」 | event handler / `useEffect` / 异步回调的错误不经过渲染管道，React 边界与 Remix 边界都接不到 | 代码内 try/catch + 手动上报；异步任务错误不可指望边界 |
| 「边界里 error 是 undefined / 丢了信息」 | 抛了非 Error 非 Response 的裸值（走 unknown 兜底）；或生产清洗剥掉了 message/stack（2.3） | 补全收窄链；区分错误类别改用 `data()` 结构化字段 |
| 「错误页丢了样式/脚本/白屏」 | root 边界没渲染 `<Links/>`/`<Meta/>`/`<Scripts/>`（整份文档会重新挂载）；或错误发生在 root `Layout` → 落到框架默认文档级兜底，你的 `<Layout>` 不参与（1.3） | root 边界自带完整文档壳；Layout 顶层不放不可靠操作 |
| 「水合报错怎么没进边界」 | hydration mismatch 不走 `ErrorBoundary`：React 的恢复路径是丢弃服务端 DOM、客户端重渲染（React 语义，见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 第 2 章） | dev 看带 diff 的水合告警；生产观测在 `hydrateRoot` 的 `onRecoverableError`（需自定义 entry.client，机制同 React 侧） |

**区分两类「客户端报错」**：hydration 错误的特征是 dev 下出现 mismatch 警告且页面往往能自愈（整树重建）；运行时渲染错误直接把边界换上来且不恢复。「能自愈的是水合问题、换 UI 的是渲染错误」是最快的现场判别法。

### 5.2 日志上报最佳实践：双通道 + 三不要

**结论**：双通道 = 服务端 `handleError`（原始、未清洗、只收非预期错误）+ 客户端侧（v2：边界内上报；RR7：`onError`）。三不要：

1. **不要上报 abort**——Remix 的导航取消会制造大量「正常中断」，用 `request.signal.aborted` 守卫（4.4）；
2. **不要把 thrown Response 当异常上报**——预期错误（404/401/表单 4xx）应在**抛出点**按需记录，`handleError` 收不到它们（4.4 第 2 条），监控里的「错误率」应把预期 4xx 分开统计；
3. **不要只在 `ErrorBoundary` 里做上报**——边界是 UI 组件，导航切换等场景下可能根本不渲染；观测钩子（`handleError`/`onError`）才是保底通道。

### 5.3 排查决策树

```mermaid
flowchart TD
    ERR["线上错误反馈"] --> Q1{"哪类请求？"}
    Q1 -- document 请求 --> S1["看 HTTP 状态码"]
    S1 -- 4xx --> S1a["预期错误：loader 抛的 Response<br/>查抛出点逻辑与用户输入"]
    S1 -- 500 --> S1b["非预期异常：服务端日志/handleError<br/>看 dev 模式完整 stack"]
    Q1 -- 客户端导航 --> S2["网络面板看 ?_data= 请求<br/>状态码 + X-Remix-Error 头"]
    S2 --> S2a{"错误进边界了吗？"}
    S2a -- 进了但段落不对 --> S2b["确认渲染的是谁的边界<br/>（1.2 就近规则）"]
    S2a -- 没进 --> S2c["event handler/异步错误？<br/>或收窄链漏了 unknown 兜底"]
    Q1 -- 渲染期 --> S3["RR7 onError / v2 边界内上报<br/>errorInfo.componentStack 定位组件"]
    Q1 -- 水合告警 --> S4["不走边界：<br/>按水合 mismatch 流程排查"]
```

**实践**：把「每个边界首行打印错误 + 路由标识」固化为代码规约，比线上还原传播路径便宜得多。

---

## 6. 高频追问集

**Q1：loader 抛 404，为什么边界里必须用 `isRouteErrorResponse` 才能识别？**
期望答案：loader 抛出的 `Response` 不会原样到达边界——路由引擎把它 unwrap 重建为 `ErrorResponse` 实例（`status/statusText/data`），`useRouteError` 的返回类型是 `unknown`，`isRouteErrorResponse` 是判定「这是引擎包装的响应」的唯一可靠手段；`Error` 实例走另一分支。若不收窄而直接读 `error.status`，会把裸值/普通对象误判为响应。加分点：引擎在服务端与客户端导航两条链路上做的是同一件事（服务端 `new ErrorResponseImpl(...)`，客户端按错误响应重建），所以同一套收窄链两端通用。

**Q2：错误边界会捕获 `useEffect` 里的错误吗？**
期望答案：不会。React 错误边界只捕获子树渲染、生命周期方法、构造函数中的错误；Effect 回调是渲染提交后独立的异步任务，其抛错不经过渲染管道。Remix 边界同样接不到。需要本地 try/catch + 手动上报。加分点：loader/action 错误之所以**能**进边界，恰恰因为 Remix 在渲染之外用路由引擎主动捕获、把错误当路由状态渲染——这是框架对 React 语义的扩展，不是 React 边界的能力。

**Q3：子路由错误会把整页换掉吗？**
期望答案：不会。错误交给最近的导出边界的路由（含出错路由自身），只替换该边界之下的分支；官方原话是父级 "surrounding UI … continue to render normally"，用户可点击其他链接、客户端状态保留。整页接管只发生在错误冒到 root 边界时。

**Q4：single fetch 下错误如何随单请求聚合返回？**
期望答案：单请求 + turbo-stream：每个路由段的结果（数据或错误）在流内按 routeId 编码，`Error` 及其子类可直传；客户端重建后仍按「最近边界」渲染，错误模型不变。两个附带语义：`streamTimeout`（默认 4950ms，刻意小于渲染器 5000ms abort）先取消 pending promise 并把拒绝流上去；action 抛/返回 4xx/5xx 时默认不再 revalidation loaders。

**Q5：root error boundary 之外再错（比如 root 的 Layout 本身抛错）会怎样？**
期望答案：错误冒出路由渲染循环，落到框架最外层的 `RemixErrorBoundary`（`isOutsideRemixApp` 模式），渲染框架默认的**完整 `<html>` 文档**错误页（thrown Response 显示 status/statusText，其余显示 "Application Error" + stack）——不会白屏，但你的品牌 UI 全部丢失。之所以必须输出完整文档，源码注释解释过：此时若再往 `document` 追加 `<div>` 会抛错循环 React。实践：Layout 顶层不放不可靠操作。

**Q6：v2 里 `CatchBoundary` 去哪了？**
期望答案：v2 合并为单一 `ErrorBoundary`：v1 的双边界（CatchBoundary 接 Response + `useCatch()`；ErrorBoundary 接异常 + props）→ v2 一个边界 + `useRouteError()` + `isRouteErrorResponse` 收窄。`future.v2_errorBoundary` 只存在于 v1 迁移期（v1.16.0 文档可见），v2 起无 flag、合并行为是唯一行为；RR7/8 沿用单边界模型。

**Q7：`handleError` 会收到 loader 抛的 404 吗？**
期望答案：默认不会。文档明确它不处理 thrown Response——那是预期流程，应在抛出点记录；源码佐证是 `server.ts` 只对 `!isRouteErrorResponse(err) || err.error` 的错误调用它（引擎自造的内部错误如未匹配路由 404 携带内部 error 字段，仍会进入）。另外注意流式渲染期（shell 之后）的错误也收不到，需在渲染器 `onError` 里手动处理。

**Q8：为什么说 `ErrorBoundary` 不是监控上报的正确位置？**
期望答案：它是 UI 降级组件，执行与否取决于边界是否渲染（导航切换、流式时序都可能让它不执行）；RR 官方口径 "ErrorBoundary isn't sufficient for logging and reporting errors"。正确架构：服务端 `handleError` + 客户端 `onError`（RR7；v2 用边界内上报兜底），边界只负责降级 UI；预期 4xx 在抛出点单独统计，不混入异常错误率。

---

## 7. 参考资料

**Remix v2 官方文档**

- 错误处理指南（六类错误源、root 边界、清洗、handleError 指引）：<https://v2.remix.run/docs/guides/errors>
- ErrorBoundary 文件约定（useRouteError/isRouteErrorResponse）：<https://v2.remix.run/docs/route/error-boundary>
- entry.server 与 handleError（签名、abort、流式边界）：<https://v2.remix.run/docs/file-conventions/entry.server>
- Single Fetch 指南（data()、turbo-stream 错误直传、streamTimeout、action 4xx 不 revalidate）：<https://v2.remix.run/docs/guides/single-fetch>
- data() 工具：<https://v2.remix.run/docs/utils/data>
- v2 升级指南（CatchBoundary 合并语义原文）：<https://remix.run/docs/en/main/start/v2>
- v1.16.0 的 ErrorBoundary (v2)（future flag 考证）：<https://remix.run/docs/en/1.16.0/route/error-boundary-v2>

**React Router 官方文档与发布记录**

- Error Reporting（onError 签名与 handleError 对应写法）：<https://reactrouter.com/how-to/error-reporting>
- RouterProvider（unstable_onError 文档，7.9.5）：<https://reactrouter.com/7.9.5/api/data-routers/RouterProvider>
- React Router CHANGELOG v7.11.0（2025-12-17，onError 转正）：<https://reactrouter.com/7.13.0/start/changelog>
- Remix Newsletter #22（v2.11.0 引入 unstable_data；RR 6.25.0 同步）：<https://remix.run/newsletter/22>
- Remix Newsletter #38（v7.11.0~7.12.0 概览，onError 转正）：<https://remix.run/newsletter/38>

**源码锚点**（v2 对照 tag `remix@2.17.5`；React Router 对照 tag `react-router@6.30.0`）

- `@remix-run/react（remix-react）/errorBoundaries.tsx#RemixErrorBoundary` / `#RemixRootDefaultErrorBoundary` / `#BoundaryShell`（默认边界行为、文档级兜底壳）
- `@remix-run/react/routes.tsx#getRouteComponents`（root Layout 包裹边界；路由 `ErrorBoundary` 导出 → 路由对象）
- `@remix-run/react/components.tsx#getActiveMatches`（边界渲染时 `<Links>/<Meta>` 匹配树截断）
- `@remix-run/server-runtime/server.ts#handleDocumentRequest` / `#getStaticContextFromError 调用` / `#sanitizeErrors` / `#errorResponseToJson`（状态码链路、清洗、数据请求错误形态）
- `@remix-run/dev/config/defaults/entry.server.node.tsx#onError`（流中错误 → 500、shellRendered 日志开关）
- `react-router@6.30.0 packages/react-router/lib/hooks.tsx#_renderMatches` / `#useRouteError` / `#RenderErrorBoundary`（错误就近渲染、上下文截断、错误来源两通道）
- `@remix-run/router` 引擎（React Router 仓库独立包，未在本仓库核验）：`findNearestBoundary`、`handleNavigational404`、`ErrorResponseImpl`、`getStaticContextFromError`

**兄弟专题**：[Remix 常见面试题总结](summary.md)、[嵌套路由与资源管理](nested-routing-and-resources.md)、[loader/action 数据流](loader-action-data-flow.md)、[表单与乐观 UI](forms-fetchers-optimistic-ui.md)、[SSR/水合与流式](ssr-hydration-and-streaming.md)、[哲学与演进](philosophy-and-evolution.md)、[React SSR 与 Server Components](../react/ssr-and-server-components.md)

---

## 附：一页速记

**错误模型**
1. 六类错误源（浏览器/服务端渲染、document 与导航中的 loader/action）统一出口：最近的、导出 `ErrorBoundary` 的路由——含出错路由自身；没导出就向上冒泡到最近祖先边界，直到 root。
2. 边界只替换该边界之下的分支：父级布局、兄弟分支、客户端状态全部存活；整页接管只发生在 root。
3. 引擎把 loader/action 错误记到 `findNearestBoundary` 找到的路由名下；渲染循环把匹配树截到该边界（`_renderMatches` 的 `errorIndex` 截断）。
4. loader/action 错误能进边界是框架对 React 语义的扩展（引擎捕获、非 componentDidCatch）；event handler / `useEffect` / 异步回调错误永远进不了边界。

**类型收窄**
5. `useRouteError(): unknown`，两个来源：渲染错误（`RouteErrorContext`）优先、数据错误（`state.errors[routeId]`）其次。
6. 收窄链：`isRouteErrorResponse` → `instanceof Error` → unknown 兜底；thrown Response 被引擎 unwrap 成 `ErrorResponse`（status/statusText/data），判它不判普通对象。
7. 生产清洗：非预期异常 message 变 "Unexpected Server Error"、stack 剥掉（`sanitizeErrors`）——给用户看的东西用 Response/`data()` 的 data 传。
8. `throw redirect()` 不是错误；404 两条来源：loader 抛出 vs 未匹配路由（引擎 `handleNavigational404` → 根边界）。

**版本演进**
9. v1：CatchBoundary（Response + `useCatch`）与 ErrorBoundary（异常 + props error）双链；v2（2023-09）合并为单 `ErrorBoundary` + `useRouteError`，`v2_errorBoundary` flag 只存在于 v1 迁移期（v1.16.0 文档可见），v2 起无 flag。
10. `data()`：v2.11.0 引入 `unstable_data`（#9769）→ v2.13.0 转正；RR 6.25.0 同步引入，RR7 稳定。
11. RR7 的 `onError`（客户端观测）：`unstable_onError` → **7.11.0（2025-12-17）转正**；v2 无此钩子，客户端靠边界内上报兜底。

**HTTP 语义**
12. document 状态码 = `context.statusCode`（引擎随错误确定：thrown Response → 其 status，异常 500）→ entry.server 原样构造响应；loader 抛 404 → 浏览器真收到 404。
13. `?_data=` 错误：JSON 错误体 + `X-Remix-Error` 头 + `ErrorResponse` 的 status；生产 body 被清洗。
14. single fetch：错误按 routeId 编码进 turbo-stream 单流；`streamTimeout` 4950ms 先于渲染器 5000ms abort 把拒绝流上去；action 4xx/5xx 默认不 revalidate。
15. 流式 shell 发出后错误无法改状态码——响应头不可撤回。

**观测与排查**
16. `handleError`（entry.server）：只收非预期错误（thrown Response 不进；引擎内部错误进）；接管默认 console 日志；abort 用 `request.signal.aborted` 守卫；只覆盖 shell 前渲染，流中错误用渲染器 `onError`。
17. 双通道 = 服务端 `handleError` + 客户端 `onError`（RR7）；`ErrorBoundary` 是 UI 降级不是观测通道。
18. 排查第一分叉：错误被谁的边界接了（子段没导边界会被父段接走）；水合 mismatch 不走边界（React 整树重建恢复）。

**一句话**
> Remix 的错误处理 = 「把错误当路由状态」：引擎就近归责（`findNearestBoundary`）、渲染就近替换（截断匹配树、父布局存活）、类型就近收窄（`isRouteErrorResponse` → `Error` → unknown）、HTTP 就近取值（边界内的 status 就是响应码）——四件「就近」加上双通道观测（`handleError`/`onError`），就是这套模型的全貌。
