# 表单与变更：渐进增强、fetcher 与乐观 UI

> 一句话概括：Remix 的「写」不是 `onSubmit + fetch + setState` 的组件级发明，而是把 **HTML 表单提交、HTTP 动词与 PRG 重定向**这三样 Web 原语增强成框架 API——`<Form>` 在 JS 未加载时就是原生表单（渐进增强的落点），`useNavigation`/`useFetcher` 把「提交中」建模为可渲染的状态，`fetcher.formData` 让乐观 UI 不需要本地状态先行、失败时自动回落到服务端真值。读完你应能说清：无 JS 链路为什么成立、Form 与 fetcher 的分工、乐观 UI 的回滚为什么不写代码，以及 React 19 `useOptimistic` 与 React Router 的集成到哪一步了。

预计阅读时间：大约 80 分钟

所属主题：[Remix 常见面试题总结](summary.md)

本文以 Remix v2（最终维护版线 2.17.x）为 API 基线，版本归属单独标注：Remix v2 已于 2026-06-17 随 React Router v8 发布宣布 EOL，其框架特性已合并进 React Router 7+ Framework Mode（v7 于 2024-11-22 发布；v8 于 2026-06-17 发布，转入年度 major 节奏）；`useOptimistic` 集成相关：RR 7.11.0（2025 年秋，#14524）引入 `unstable_useTransitions`，7.15.0 更名为 `useTransitions`，**8.0.0 文档中未开启时仍只是 `startTransition` 包装、`useOptimistic` 表面化仍是 opt-in**（官方解释页曾宣布「计划在 v8 转默认」，但 8.0.0 文档未体现，以官方文档为准）；Remix 3 是不基于 React 的全新框架（3.0.0 stable 已于 2026-10-01 发布——Remix Jam 2026 于 10-02 举行，「Jam 前夜」即 10-01；官方渠道 Newsletter，博客无单独 GA 文），涉及处单独注明。源码锚点用 `包名/路径#导出名` 形式，v2 对照 GitHub remix-run/remix tag `remix@2.17.5`——注意 `packages/remix-react/` 在该 tag 下**没有**独立的 `form.tsx`/`fetchers.ts`（早期版本结构），`Form`/`useFetcher`/`useActionData` 定义在 `components.tsx`，`useNavigation`/`useSubmit`/`useFetchers`/`useRevalidator` 由 `react-router-dom` 转发（`index.tsx` 导出清单核实）。本文不复述 React 合成事件与受控组件基础（见 [合成事件系统与表单处理](../react/event-system-and-forms.md)）与 `useOptimistic` 本身（见 [React 19 与并发特性](../react/react19-and-concurrency.md)），只在框架集成处交叉引用。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.3、3.1、4.1~4.2、7 的 Q1 | Form 与原生 form 的两层行为、action 怎么接、三态状态机、Form vs fetcher 怎么选 |
| 中级（1~3 年） | 全部，重点 2.4、3.2~3.3、4.3~4.5、5.1~5.3、6.2 | actionData 生命周期、提交明细字段、fetcher 并发与 key、乐观 UI 回滚机制、错误结构约定 |
| 高级（3 年+） | 1.2、3.4、5.3~5.4、6.1、7 全部 | 无 JS 链路的端点生成、RR7/8 的 transitions 与 fetcher 语义差异、useOptimistic 集成边界、重复提交防线 |
| 选型/架构 | 1.3、2.3、5.5、7 的 Q5 | 渐进增强的成本收益、PRG 与幂等、什么操作不该乐观、与 Next.js Server Actions 的心智差异 |

目录：

1. 渐进增强：`<Form>` 是 HTML form 的增强替身
2. action 语义：变更端点、useActionData 与 PRG
3. useNavigation：全局提交状态与 Pending UI
4. useFetcher：导航之外的并行变更
5. 乐观 UI：提交期数据驱动的即时渲染
6. 表单校验、文件上传与多提交按钮
7. 高频追问集
8. 参考资料
- 附：一页速记

---

## 1. 渐进增强：`<Form>` 是 HTML form 的增强替身

### 1.1 两层行为：原生提交与 fetch 接管

**结论**：`<Form>` 不是「模拟提交的组件」，而是**原生 `<form>` 的增强替身**——同一个 JSX 写法在 JS 缺席与就绪两种状态下都工作，差别只是提交由谁管理。官方 v2 文档的两句原话把两层行为说尽了：

> "Because it uses the HTML form API, server-rendered pages are interactive at a basic level before JavaScript loads. Instead of Remix managing the submission, the browser manages the submission as well as the pending states (like the spinning favicon). After JavaScript loads, Remix takes over enabling web application user experiences."

组件文档对 JS 层的定义：

> "A progressively enhanced HTML `<form>` that submits data to actions via `fetch`, activating pending states in `useNavigation`… After a form's action completes, all data on the page is automatically revalidated from the server to keep the UI in sync with the data."

| 层 | 提交者 | 请求形态 | 用户看到的反馈 | 提交后 |
| --- | --- | --- | --- | --- |
| JS 未加载 | 浏览器原生表单 | 文档级 POST（整页请求） | 浏览器自带反馈（地址栏转圈 favicon） | 整页响应：action → redirect → 新 HTML |
| JS 就绪 | Remix 路由（`preventDefault` + `fetch`） | 数据请求（fetch，走路由数据协议） | `useNavigation`/组件里自己声明的 pending UI | action → 自动 revalidation → 局部渲染 |

**机制**：JS 层，`<Form>` 在 submit 事件上 `preventDefault`，把 `FormData` 交给路由的提交机制（底层是 `@remix-run/router` 的提交状态机，v2 数据请求以 `?_data=路由id` 参数协议发往服务端；RR7 single fetch 后合并为单请求 turbo-stream——数据流细节见 [loader/action 与数据流](loader-action-data-flow.md)）。服务端侧，**每条导出了 `action` 的路由在部署适配器上就是一个真实的 POST 端点**——JS 提交与无 JS 文档提交打的是同一份 action 代码，这是「无 JS 也能用」能成立的服务端前提。

源码锚点：`@remix-run/react` `packages/remix-react/components.tsx#Form`（tag `remix@2.17.5` 中 `Form` 为本包实现，`forwardRef` 包装；提交状态机在 `@remix-run/router`，包级锚点）。RR7/8 中同 API 从 `react-router` 导入（组件定义在 `packages/react-router/lib/components.tsx`）。

### 1.2 无 JS 链路如何成立

**结论**：「没有 JS 也能下单」由一条完全标准的 HTTP 链路支撑——**文档级 POST → action → redirect → 302 → 重新 GET → 新 HTML**，每一跳都是浏览器与 HTTP 协议的原生行为，不需要任何客户端脚本。

```mermaid
sequenceDiagram
    participant B as 浏览器（JS 未加载）
    participant S as Remix 服务器
    B->>S: POST /products（原生表单的文档请求）
    Note over S: 路由 action 执行（与 JS 提交共用同一份代码）
    S->>B: 302 Location: /products/42
    B->>S: GET /products/42（浏览器自动跟随跳转）
    Note over S: loader 执行，服务端渲染
    S->>B: 200 HTML（已含创建后的数据）
    Note over B: 用户已看到新页面——提交、跳转、展示新数据全程无 JS
```

**机制**三个环节分别对应：

- **端点存在**：action 不是前端约定的虚构函数，服务端真的按路由表暴露 POST 端点（1.1）；
- **PRG 内建**：action 里 `throw redirect("/products/42")` 返回的是 3xx 响应，浏览器无论有没有 JS 都会跟随跳转并重新 GET（详见 2.3）；
- **HTML 先行**：响应是服务端渲染的完整文档（SSR 管线见 [SSR、水合与流式渲染](ssr-hydration-and-streaming.md)），数据已经画在页面上。

**边界与代价**：这条链路的体验上限就是 Web 1.0——整页往返、浏览器自带 pending 反馈、没有乐观 UI、没有 fetcher、没有行内校验。渐进增强的目标是「下限可用」而不是「无 JS 也能达到同等体验」，这条边界后面每个机制都会反复出现。

### 1.3 method 映射与渐进增强边界

**结论**：`<Form method>` 支持五种 HTTP 动词，但**只有 GET 和 POST 能走无 JS 路径**——这是原生 HTML 的限制，Remix 选择如实暴露而不是发明兼容层。

v2 文档原文：

> "This determines the HTTP verb to be used: `DELETE`, `GET`, `PATCH`, `POST`, and `PUT`. The default is `GET`."
> "Native `<form>` only supports `GET` and `POST`, so you should avoid the other verbs if you'd like to support progressive enhancement."

| method | 有 JS（fetch 提交） | 无 JS（原生提交） | 命中的路由导出 |
| --- | --- | --- | --- |
| `get` | 客户端导航，表单数据序列化进查询参数 | 原生 GET 提交 | `loader` |
| `post` | fetch 提交（数据协议请求） | 原生 POST 文档请求 | `action` |
| `put` / `patch` / `delete` | fetch 提交，动词保留 | **不可用**：原生表单不认识这些值，按 HTML 规范的 invalid value default 回落为 GET | `action` |

**机制**：GET 提交的语义是「查询」，框架把它当导航处理（不执行 action、URL 变化、触发 loader），这是 URL 即状态模式的标准入口（见 [loader/action 与数据流](loader-action-data-flow.md) 3.6）；非 GET 提交的语义是「变更」，进 action。PUT/PATCH/DELETE 在 JS 层动词会真实保留（路由 action 可读 `request.method` 分支处理），但无 JS 时浏览器对 `method="delete"` 的处理是按 HTML 规范回落为 GET——请求会打到 loader 而不是 action，这是一个静默失效，不会报错。

**实践/追问**：需要渐进增强的写路径一律用 `method="post"`，动词语义放查询参数（如 `?_intent=delete` 或提交按钮 name/value，见 6.4）；确定 JS 必在（后台管理工具、SPA mode）才用 PUT/DELETE。面试被问「为什么 Remix 不像老 Rails 那样塞 `_method` 隐藏域做动词伪装」时，可以答：Remix 的立场是把「动词」留给 HTTP、把「意图」留给表单数据，渐进增强路径统一收敛为 POST + 数据表达意图，避免隐藏域带来的缓存层语义混乱。

### 1.4 默认 action 与 `?index` 消歧

**结论**：`<Form>` 的 `action` 省略时**默认指向「渲染它的那个路由」**，而不是原生 `<form>` 的「当前 URL」——嵌套路由下两者不同，这是 `<Form>` 推荐替代原生 `<form>` 的核心理由之一。

v2 文档原文：

> "If `undefined`, this defaults to the closest route in context. If a parent route renders a `<Form>` but the URL matches deeper child routes, the form will post to the parent route. Likewise, a form inside the child route will post to the child route. This differs from a native `<form>` that will always point to the full URL."

**机制**：索引路由与父路由共享同一 URL（`/accounts` 同时匹配 `accounts.tsx` 与 `accounts._index.tsx`），框架用 `?index` 查询参数消歧——文档原文："Because index routes and their parent route share the same URL, the `?index` param is used to differentiate between them"。`<Form action="/accounts?index" method="post">` 命中 `accounts._index.tsx` 的 action，`/accounts` 命中 `accounts.tsx` 的。`fetcher.load` 加载索引路由 loader 时同样要带 `?index`（见 4.5）。

**边界**：显式写 `action` 时记得这条规则同样影响相对路径解析（splat 路由下的相对 action 受 `future.v3_relativeSplatPath` 影响）；另一个相关 prop 是 `reloadDocument`——「If true, it will submit the form with the browser instead of client side routing. The same as a native `<form>`」——显式放弃 JS 接管走整页提交，用于提交后需要整页重建的场景（如登出、下载跳转）。

**代价清单**（1.1~1.4 的汇总，也是面试「渐进增强的代价是什么」的答案素材）：

| 有 JS 才有的能力 | 无 JS 时的替代 |
| --- | --- |
| `useNavigation`/`fetcher.state` 的 pending UI | 浏览器原生反馈（favicon 转圈） |
| 乐观 UI（`fetcher.formData`） | 无——只能等整页响应 |
| fetcher 并行变更 | 无——一次一个整页提交 |
| 行内校验（actionData 回传展示） | 整页重渲染后展示 |
| PUT/PATCH/DELETE 动词 | 回落 GET（打到 loader），必须避免 |
| revalidation 的局部性（`shouldRevalidate`） | 整页响应天然全量 |

---

## 2. action 语义：变更端点、useActionData 与 PRG

### 2.1 读写分离：action 只接非 GET

**结论**：action 是路由模块的**服务端写函数**，只在 POST/PUT/PATCH/DELETE 提交时执行；GET 提交与导航归 loader。「读与写分属两个函数」是 HTTP 语义的直译，也是 Remix 数据模型的骨架之一。

执行矩阵（`fetcher.submit` 与 `<Form>` 同一套规则，v2 文档原文）：

> "If the method is `GET`, then the route `loader` is being called and with the `formData` serialized to the url as `URLSearchParams`. If `DELETE`, `PATCH`, `POST`, or `PUT`, then the route `action` is being called with `formData` as the body."

| 提交方式 | method | 服务端执行 | 数据到达形式 |
| --- | --- | --- | --- |
| `<Form method="get">` / `fetcher.submit(fd, { method: "get" })` | GET | `loader` | 查询参数（`request.url`） |
| `<Form method="post">` / `fetcher.submit(fd)` | POST | `action` | `await request.formData()` |
| `<Form method="put|patch|delete">`（仅 JS） | 对应动词 | `action` | 同上，`request.method` 可分支 |

**机制与交叉引用**：action 与 loader 一样只在服务端运行、共享序列化边界与重计算陷阱；action 完成后**默认重验证页面上所有活跃 loader**，精确豁免用 `shouldRevalidate` 导出——这套执行时序与并发取消机制是 [loader/action 与数据流](loader-action-data-flow.md) 的主题，本文不重复展开。这里只强调与表单直接相关的一条：**fetcher 提交同样触发全局 revalidation**（fetcher 的 `loading` 态定义就是"loaders for the routes are being reloaded after an action submission"），所以任何一次行内变更都会刷新整页 loader 数据——这是乐观 UI 能自动落地的前提（第 5 章）。

### 2.2 返回值：useActionData

**结论**：action 的返回值是「给这次提交的应答」——校验错误、业务提示经 `useActionData()` 回到触发提交的路由组件；它**只拿本路由的 action 数据**，拿不到父/子路由的。

v2 文档原文：

> "Returns the serialized data from the most recent route `action` or `undefined` if there isn't one. This hook only returns action data from the route in context — it cannot access data from other parent or child routes."

```jsx
export async function action({ request }: ActionFunctionArgs) {
  const fd = await request.formData();
  const name = String(fd.get("name") ?? "").trim();
  if (!name) {
    // 表单内联报错：返回 data + 4xx，不打断页面（推荐默认）
    return json({ errors: { name: "名称不能为空" } }, { status: 400 });
  }
  await db.product.create({ name });
  return redirect("/products");
}

export default function NewProduct() {
  const data = useActionData<typeof action>();
  return (
    <Form method="post">
      <input name="name" aria-invalid={data?.errors?.name ? true : undefined} />
      {data?.errors?.name ? <p>{data.errors.name}</p> : null}
      <button>创建</button>
    </Form>
  );
}
```

**边界与代价**：两种失败出口按「错误是否值得打断页面」选择——返回 data（含 4xx 状态码）走内联展示；`throw new Response(..., { status })` 进路由 ErrorBoundary（错误边界机制见 [错误边界与降级](error-boundaries.md)）。**版本注记**：v2 用 `json()` 辅助；开 `future.v3_singleFetch` 或 RR7 起直接返回普通对象，RR7 另有 `data({ errors }, { status: 400 })` 表达「带状态码的数据但不打断渲染」。

### 2.3 redirect 与 PRG：把防重复提交交给 HTTP

**结论**：写成功的标准收尾是 `throw redirect("/目标路径")`——这正是 **PRG（Post/Redirect/Get）** 模式：提交后用 302 把浏览器引导到一次全新的 GET，**刷新重放的是 GET 而不是 POST**，重复提交在 HTTP 层被结构性消除，不依赖前端 disabled 按钮。

```mermaid
flowchart LR
    A["POST /products<br/>action 写库"] --> B["302 Location: /products/42"]
    B --> C["GET /products/42<br/>loader 读库渲染"]
    C --> D["用户刷新 = 重放 GET<br/>不会二次写入"]
    A --> E["不 redirect 直接渲染?<br/>刷新会重放 POST → 重复创建"]
```

**机制**：

- `redirect("/path")` 返回 302（浏览器历史可回退）；需要**替换**历史栈时用 `replace()`（如登录后不想让「返回」回到登录页）；需要浏览器**整页跳转**（跳出 SPA）用 `redirectDocument()`——三者都是 `@remix-run/node`（RR7 起 `react-router`）导出；
- redirect 会被客户端路由接管：JS 就绪时框架在 fetch 层跟随跳转并继续导航，语义与无 JS 的 302 一致；
- PRG 同时解决「提交后 URL 停留在表单页」的体验问题——详情页、列表页都可分享、可刷新。

**边界与代价**：PRG 治的是「重放」，治不了「连点」——用户在响应返回前连点两次提交按钮，仍是两次 POST（防线见第 7 章 Q3）；「提交后不 redirect、原地渲染成功态」的写法牺牲了刷新安全性，只在交互型局部工具（如弹窗表单）可接受。

### 2.4 actionData 的生命周期与闪存提示

**结论**：`useActionData` 的数据**绑定在「最近一次提交导航」上**——提交成功并 redirect 后，跟随的 GET 是一次新导航，actionData 不会跟过去：目标页面的 `useActionData()` 是 `undefined`。这恰恰是 PRG 想要的语义（成功态不该再显示错误），但「想跨页面闪一条成功提示」就不能用 actionData，要用 session flash。

**机制**（行为说明）：actionData 存放在路由提交状态中、随提交导航存续；redirect 使导航推进到新位置，旧提交的 actionData 被清空。**核实状态**：v2 与 RR7 的官方文档均未单列 redirect 后 actionData 的行为（本文已核对 `v2.remix.run/docs/hooks/use-action-data/` 与 `reactrouter.com/7.11.0/api/hooks/useActionData`，两者只写 "or undefined if there isn't one"），上述行为以源码机制与实测为准——面试可答「redirect 后丢失」，但要注明这不是文档明文。

| 想要的效果 | 正确工具 |
| --- | --- |
| 校验错误显示在表单页 | action 返回 `{ errors }` → `useActionData`（2.2） |
| 成功后跳转页闪一条提示 | `session.flash(key, value)`：读一次即失效（见 [HTTP 语义、缓存与 Session](http-semantics-cache-sessions.md)） |
| 提交中的即时反馈 | `useNavigation`/fetcher pending UI（第 3、4 章） |
| 提交前乐观预览结果 | `fetcher.formData`（第 5 章） |

**实践/追问**：被问「为什么我的成功提示在跳转后消失了」，第一分叉就是这条：提示写在 action 返回值里，而 action 返回值随 redirect 蒸发——把提示搬进 flash session。

---

## 3. useNavigation：全局提交状态与 Pending UI

### 3.1 三态状态机

**结论**：`useNavigation()` 描述「当前的页面级导航」——它的 `state` 只有三个值，非 GET 提交比普通导航多经过一态 `submitting`（action 执行中），这是「写比读多一步」在状态机上的直接体现。

v2 文档定义与时序（原文）：

| state | 定义 |
| --- | --- |
| `idle` | "There is no navigation pending." |
| `submitting` | "A route action is being called due to a form submission using POST, PUT, PATCH, or DELETE" |
| `loading` | "The loaders for the next routes are being called to render the next page" |

```text
普通导航与 GET 提交：  idle → loading → idle
POST/PUT/PATCH/DELETE： idle → submitting → loading → idle
```

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> loading: Link/navigate/GET 提交
    idle --> submitting: Form 非 GET 提交
    submitting --> loading: action 完成，revalidation 开始
    loading --> idle: loader 就绪，渲染新页面
```

**机制**：`submitting → loading` 的转折点就是 action 完成、revalidation 开始的时刻；`loading` 覆盖「为渲染下一页而跑 loader」的阶段。fetcher 有一个同构但独立的状态机（`fetcher.state`，见 4.2），二者互不干扰。

### 3.2 提交明细字段：formData / formMethod / formAction / formEncType

**结论**：`navigation` 对象除了状态，还携带**正在进行的提交的明细**——这是文档级提交做乐观 UI 与精准 pending 的原料。

| 字段 | 内容 | 备注 |
| --- | --- | --- |
| `navigation.formData` | 本次非 GET 提交的 `FormData` 实例 | 文档原文标注用途："primarily useful to build 'Optimistic UI' with the `submission.formData` `FormData` object"；**GET 提交时为空**——"In the case of a `GET` form submission, `formData` will be empty and the data will be reflected in `navigation.location.search`" |
| `navigation.formMethod` | 提交动词（`get/post/put/...`） | — |
| `navigation.formAction` | 提交目标 URL | 精准 pending 的判据（3.3） |
| `navigation.formEncType` | 提交编码（urlencoded/multipart 等） | v2 文档正文未单列该字段，但它是 `Navigation` 类型的一部分（底层 `@remix-run/router`），使用时以类型定义为准 |
| `navigation.location` | 即将到达的 Location | GET 提交的查询参数在这里 |

**机制**：这些字段的存在窗口与 `state !== "idle"` 一致——导航结束即清空。`navigationType`（PUSH/POP/REPLACE）不在 `useNavigation` 对象上，而是独立的 `useNavigationType()` 钩子。

### 3.3 全局进度条与精准 pending

**结论**：文档级提交的反馈分两层——**全局指示器**（任何导航都在转）与**精准 pending**（只对「提交到某个 action」的导航显示骨架/禁用），官方明确建议全局指示器常驻。

官方 pending UI 讨论页原文：

> "While localized indicators on links are nice, they are incomplete. There are many other ways a navigation can be triggered: form submissions, back and forward button clicks in the browser, action redirects, and imperative `navigate(path)` calls, so you'll typically want a global indicator to capture everything."

全局进度条（放 root 路由，一次声明覆盖所有导航来源）：

```jsx
// app/root.tsx
import { useNavigation } from "@remix-run/react";

export default function App() {
  const navigation = useNavigation();
  return (
    <html lang="zh-CN">
      <body className={navigation.state !== "idle" ? "busy" : ""}>
        <div className={navigation.state !== "idle" ? "progress-bar" : undefined} />
        <Outlet />
      </body>
    </html>
  );
}
```

精准 pending（官方模式的要点是**校验 formAction**，原文："important to check you're submitting to the action for the pending UI, not just any action"）：

```jsx
function CreateProject() {
  const navigation = useNavigation();
  const isCreating =
    navigation.formAction === "/create-project" &&
    navigation.state === "submitting";
  return (
    <Form method="post" action="/create-project">
      <fieldset disabled={isCreating}>{/* 表单字段 */}</fieldset>
      <button>{isCreating ? "创建中…" : "创建"}</button>
    </Form>
  );
}
```

**边界与代价**：全局条把「快导航」也闪一下，弱网下体验好、快网下可能显得抖——常见微调是延迟显示（如 200ms 内完成的导航不显示条）；`disabled={isCreating}` 防连点的代价是无法在提交中途修改表单，对长表单可改为只禁用提交按钮。

### 3.4 RR7/8 差异：transitions、fetcher persist 与 fetcher.reset

**结论**：v2 的这套状态 API 在 RR7/8 中概念不变（`useNavigation`/`useFetcher`/三态），差异集中在三处——**fetcher 持久化转默认、`fetcher.reset()` 新增、React 19 transitions 集成**（版本归属均已核实）。

| 差异点 | v2 | RR7/8 |
| --- | --- | --- |
| fetcher 持久化 | `future.v3_fetcherPersist` flag（可选）：fetcher 完成前不从内部状态摘除，卸载组件不影响进行中的提交 | 默认行为，flag 移除 |
| 重置 fetcher | 无公开 API | `fetcher.reset()`（RR 7.9.2 `fetcher.unstable_reset()` → 7.10.0 稳定）：手动把 fetcher 拉回初始 idle 态 |
| React transitions | 提交状态更新直接生效 | **v7 起所有 router 状态更新已包 `React.startTransition`**；7.11.0（2025 年秋，#14524）新增 `unstable_useTransitions`，设为 `true` 时 `<Link>`/`<Form>` 导航包进 async Transition，且导航期的 `navigation`/`revalidation`/`actionData`/`fetchers` 经 **`React.useOptimistic`** 表面化（须 React 19）；7.15.0 更名 `useTransitions` |
| 导入来源 | `@remix-run/react` | `react-router`（同名 API） |

**核实说明（重要）**：RR 7.11 官方解释页曾宣布「plan to make the opt-in behavior the default in React Router v8」，但 **8.0.0 的 BrowserRouter 文档对 `useTransitions` 未传时的描述仍是「all router state updates are wrapped in `React.startTransition`」**，`useOptimistic` 表面化仍写在 `true` 分支——即截至 8.0.0 文档，增强行为仍是 opt-in。写答案时说「RR7 通过 flag opt-in、v8 计划转默认（以官方文档为准）」，不要说成「v8 已默认」。

---

## 4. useFetcher：导航之外的并行变更

### 4.1 语义：旁路提交

**结论**：`useFetcher` 是「与服务器交互但不导航」的通道——不改 URL、不进历史栈、不打断阅读位置，且**多个 fetcher 同时提交互不干扰**。v2 文档一句话定义："A hook for interacting with the server outside of navigation."

| 维度 | `<Form>`（导航提交） | fetcher（旁路提交） |
| --- | --- | --- |
| URL 与历史 | 变化、入栈（或 `replace`） | 不变 |
| 页面结构 | 提交 → revalidation → 可整页换内容 | 停留原地、URL/路由树不变，但 action 后仍触发全局 loader 重验 |
| 并发 | 一次一个导航（新导航取消旧的） | 多个 fetcher 并行，互不取消 |
| 状态读取 | `useNavigation()`（全局） | `fetcher.state`（实例级） |
| 典型场景 | 登录、创建、删除后跳列表 | 行内点赞/勾选、弹窗内提交、多行并行操作 |

**机制**：fetcher 提交同样走「action → revalidation」全链路（4.2 的 `loading` 态定义即此），与导航提交共享服务端 action 代码；差别只在客户端——不产生导航意图，因此不参与导航取消、不改变路由树。

### 4.2 API 面：Form、submit、load、data、state

**结论**：一个 fetcher 实例 = 一套组件（`fetcher.Form`）+ 两个方法（`submit`/`load`）+ 一组可读状态（`state`/`data`/`formData`/…）。

| API | 说明 | 关键细节（v2 文档核实） |
| --- | --- | --- |
| `<fetcher.Form method="post" action="/x">` | "Just like `<Form>` except it doesn't cause a navigation" | 同样支持 `encType="multipart/form-data"` 等表单属性 |
| `fetcher.submit(data, options)` | 编程式提交 | 接受 `FormData` / `HTMLFormElement` / 普通对象；对象默认转 FormData，传 `encType: "application/json"` 则序列化为 JSON 提交 |
| `fetcher.load(href)` | 调用指定路由的 loader，数据进 `fetcher.data` | 索引路由要带 `?index`；支持 `options.flushSync`（默认 `React.startTransition`，文档警告 flushSync "de-optimizes React"） |
| `fetcher.state` | `idle` / `submitting` / `loading` | 与 `useNavigation` 三态同义，但作用域是本 fetcher |
| `fetcher.data` | 最近一次 load/submit 的返回值 | "Once the data is set, it persists on the fetcher even through reloads and resubmissions" |
| `fetcher.formData` / `formAction` / `formMethod` | 进行中提交的明细 | `formData` 是乐观 UI 的原料（第 5 章） |

`useFetcher` 的 `key` 选项（v2 文档原文）："If you want to identify a fetcher with your own key such that you can access it from elsewhere in your app, you can do that with the `key` option."——默认情况下每个组件拿到独立实例，"it may be looked up in `useFetchers()` while in-flight"。

源码锚点：`@remix-run/react` `packages/remix-react/components.tsx#useFetcher`（v2.17.5 中是对 react-router-dom `useFetcher` 的薄包装，返回 `FetcherWithComponents`）；`useFetchers`/`useSubmit`/`useNavigation` 由 `react-router-dom` 转发（`packages/remix-react/index.tsx` 导出清单）。RR7/8 从 `react-router` 导入。

### 4.3 并发模型：多个 fetcher 互不取消

**结论**：导航提交参与「新意图取消旧意图」的竞态防护（框架 abort 旧 loader 请求），fetcher 提交**不参与**——它们语义上就是并行的独立变更。列表页每行一个 fetcher 删行、批量勾选多条待办，全部同时进行、各自维护状态。

**机制与边界**：

- 并行的收益：慢接口不再互相阻塞，UI 上每行有独立的 pending/乐观状态；
- 并行的代价是**乱序风险自担**：两个 fetcher 先后写同一条记录，完成顺序不保证——要么按行隔离数据（每行只写自己的字段），要么后端幂等/版本号兜底（与 [loader/action 与数据流](loader-action-data-flow.md) 3.5 的结论同源）；
- 同一 fetcher 实例重复 `submit`：新提交覆盖旧提交的状态（一个实例同时只有一次进行中提交），需要真并行就用多个实例（列表行的场景天然如此——每行组件各调一次 `useFetcher()`）。

### 4.4 fetcherKey 与 useFetchers：跨组件共享进行中的提交

**结论**：`useFetchers()` 返回**所有 in-flight fetcher 的只读快照**——给「没发起提交的组件」参与乐观 UI 用（全局徽标、汇总条）。官方原文："Returns an array of all in-flight fetchers"，"This is useful for components throughout the app that didn't create the fetchers but want to use their submissions to participate in an optimistic UI."

**机制**与两个边界：

- 列表外的组件（如顶栏「待办剩余数」）读 `useFetchers()` 统计进行中的勾选，实现「整批同时乐观」的聚合效果；
- 快照**只有状态没有方法**（原文："The fetchers don't contain `fetcher.Form`, `fetcher.submit`, or `fetcher.load`, only the states like `fetcher.formData`, `fetcher.state`, etc."）——它是观察窗，不是遥控器；
- "in-flight" 的窗口默认到提交完成、组件按需消费为止；v2 开 `v3_fetcherPersist`（RR7 默认）后进行中的 fetcher 即使组件卸载也不被摘除，快照更稳定。**跨组件稳定共享用 `useFetcher({ key: "xxx" })`**（4.2）——key 实例不随组件卸载消失，官方例子是列表里的 `AddToBagButton` 与顶栏 `CartCount` 共用同一个 key、由顶栏从 `fetcher.formData` 算乐观数量。

### 4.5 fetcher.load vs useRevalidator

**结论**：两者都「拉新数据」，差别是**拉谁的**——`fetcher.load(href)` 把指定路由 loader 的数据装进自己的 `fetcher.data`（不影响该路由的 `useLoaderData`）；`useRevalidator().revalidate()` 重跑当前页面活跃的 loader（刷新所有 `useLoaderData`）。

| 维度 | `fetcher.load` | `useRevalidator` |
| --- | --- | --- |
| 数据去向 | `fetcher.data`（实例私有） | 各路由的 `useLoaderData` |
| 触发 | 手动（轮询、websocket 回调、交互） | 手动（同左） |
| 自动重跑 | "revalidate by default after action submissions and explicit revalidation requests via `useRevalidator`" | 是它自己定义了「显式重验证」 |
| 随 URL 变化重跑 | 否——"Because `fetcher.load` loads a specific URL they don't revalidate on changes to route param or URL search param" | 导航本身会重跑 |
| 典型场景 | 某个小组件要另一路由的补充数据（如下拉的城市列表） | 推送通知「数据变了」后整页刷新 |

**实践**：webhook/websocket 推送「订单状态变了」用 revalidator；一个重量下拉菜单的数据不想每次进 loader，用 `fetcher.load("/cities")` 按需取。注意 `fetcher.submit` 带 GET 等价于 load（数据序列化进 URL 打 loader），语义上少一个钩子，公开 API 优先用 `fetcher.load`。

---

## 5. 乐观 UI：提交期数据驱动的即时渲染

### 5.1 原理：为什么不需要「本地状态先行」

**结论**：Remix 乐观 UI 的原料是**提交瞬间客户端就已有的两样东西**——提交的 `FormData`（要变成什么）与 loader 数据（现在是什么）。做法是「提交期先渲染提交后的样子，服务端数据落地后自动接管」；**不引入本地 state，因此也不需要手写回滚**。

```mermaid
flowchart LR
    A["用户勾选/点击<br/>fetcher.submit"] --> B["fetcher.state = submitting<br/>fetcher.formData 可读 → 乐观渲染"]
    B --> C["action 在服务端执行"]
    C --> D["revalidation：loader 重跑"]
    D --> E["fetcher 回到 idle<br/>formData 清空 → UI 落到服务端真值"]
    C --> F["action 失败 / 校验错误"]
    F --> G["loader 数据未变<br/>formData 清空 → UI 自动回落旧值<br/>错误经 fetcher.data 展示"]
```

**机制**：`fetcher.formData` 的存在窗口由框架管理——进入 `submitting` 出现、回到 `idle` 消失。组件里只写一条渲染规则（官方 star 例子的注释原话）："use optimistic value if submitting" : "fall back to the database state"。成功与失败走同一条规则，**没有 if-failed 分支**：失败时（classic 下 revalidation 结束、single fetch 下 4xx/5xx 不重验）loader 数据没变、formData 消失，UI 自动回到旧值。

**对照 SPA 手写乐观更新的样板**（面试的价值点）：`useState(optimistic) → fetch 失败 catch → setState(回滚) → 还要处理竞态（旧响应覆盖新状态）与排队`——这套逻辑在 Remix 里被「框架管理提交窗口 + revalidation 是唯一数据刷新通道」取代。代价是**必须接受 revalidation 模型**：乐观 UI 的正确性依赖「提交后 loader 数据会刷新」，绕过 revalidation 只写本地 state 的「乐观」在 Remix 里是反模式。

### 5.2 完整示例：待办勾选

**结论**：待办勾选是乐观 UI 的标准教材——勾选必须立刻响应（否则像卡顿），而落库慢一点无感。

```jsx
// app/routes/todos._index.tsx（节选）
import { useFetcher } from "@remix-run/react";

export function TodoItem({ todo }: { todo: { id: string; title: string; done: boolean } }) {
  const fetcher = useFetcher<typeof action>();

  // 乐观值：提交期用「刚勾选的值」，其余时候用服务端真值
  const done = fetcher.formData
    ? fetcher.formData.get("done") === "1"
    : todo.done;

  return (
    <fetcher.Form method="post" action={`/todos/${todo.id}/toggle`}>
      <label>
        <input
          type="checkbox"
          name="done"
          value="1"
          checked={done}
          disabled={fetcher.state !== "idle"}
          onChange={(e) => fetcher.submit(e.currentTarget.form)}
        />
        <span style={done ? { textDecoration: "line-through" } : undefined}>
          {todo.title}
        </span>
      </label>
      {fetcher.state !== "idle" ? <small>保存中…</small> : null}
      {fetcher.data?.errors ? <small>保存失败，已还原</small> : null}
    </fetcher.Form>
  );
}

export async function action({ params, request }: ActionFunctionArgs) {
  const fd = await request.formData();
  // 勾选框选中才发送 done=1；未选中时字段缺省，统一按布尔解析
  await db.todo.update(params.id, { done: fd.get("done") === "1" });
  return json({ ok: true });
}
```

要点逐条对应机制：

- `onChange` 里 `fetcher.submit(e.currentTarget.form)`——`submit` 接受 `HTMLFormElement`（4.2 表格），复用表单内全部字段，不用手工拼 FormData；
- `checked={done}` 由数据驱动而非用户输入直写——勾选框的视觉状态永远来自「乐观值或真值」，与 React 受控组件一致性原则同源（见 [合成事件系统与表单处理](../react/event-system-and-forms.md)）；
- revalidation 完成后 `todos` loader 重跑，`todo.done` 已是真值，`fetcher.formData` 消失，两种来源汇合；
- **支持连续快速点击的变体**：官方 star 例子刻意**不 disable**，而是用乐观值计算下一次提交的 value（"use optimistic value to allow interruptions"）——把 `disabled` 换成 `value={done ? "0" : "1"}` 的按钮即可支持打断式交互。

### 5.3 失败回滚：服务端数据是单一事实源

**结论**：Remix 乐观 UI 的回滚不是一段代码，而是一个**结构性事实**——UI 渲染的数据永远以「服务端 loader 数据」为单一事实源，乐观值只是提交期的临时投影，投影消失时画面自然回到事实。

**机制**（失败路径逐步）：

1. action 返回 4xx/错误（或抛 Response 进边界）；
2. 提交状态机走完：fetcher 回到 `idle`，`fetcher.formData` 清空；
3. 失败后的数据来源：classic（非 single fetch）下 revalidation 已让 loader 重跑——数据没有变更，`todo.done` 仍是旧值；single fetch 下 action 返回/抛出 4xx/5xx 默认不重验，UI 回落靠 `fetcher.formData` 清空后渲染回**保留的旧 loader 数据**——结果相同，只是少了这次请求；
4. 组件按 5.2 的渲染规则回落旧值；错误信息从 `fetcher.data`（fetcher 提交）或 `useActionData`（导航提交）读取展示。

**边界与代价**：

- 「自动回滚」回滚的是**展示**，不回滚副作用——action 已经执行的半截写库（如先扣库存再失败）要靠事务，框架不管；
- revalidation 是全页 loader 级的，提交一个小勾选也会重跑列表 loader——重 loader 场景用 `shouldRevalidate` 精确豁免（交叉：[loader/action 与数据流](loader-action-data-flow.md) 3.4）；
- 断网/超时的失败同样走这条路径（fetch 失败 → 状态机回落），但要区分「可重试」与「不可重试」错误，前者可给重试按钮，后者直接提示。

### 5.4 React 19 useOptimistic 与 React Router 的集成

**结论**：`useOptimistic` 是 React 的通用乐观原语（Transition 期间显示乐观值、结束后回落真实值），而 React Router 自 7.11.0 起通过 `unstable_useTransitions`（7.15.0 更名 `useTransitions`）把**路由状态接入这个体系**——导航与提交的状态更新可以经 `React.useOptimistic` 表面化，让 `useNavigation()`/`useFetcher()` 在 Transition 里呈现「乐观中的状态」。**版本归属（全部核实）**：

| 节点 | 内容 |
| --- | --- |
| React 19 | 新增 async Transition 与 `useOptimistic`：Router 文档原话 "React 19 has added a new `startTransition(() => Promise)` API as well as a new `useOptimistic` hook to surface updates during Transitions" |
| RR 7.x 起 | 所有 router 状态更新默认包在 `React.startTransition` 中（"In v7, that became the default behavior"） |
| **RR 7.11.0**（2025 年秋，#14524，Newsletter #37 同步宣布） | 新增 `unstable_useTransitions`：`true` = `<Link>`/`<Form>` 导航包进 async Transition + 导航期状态经 `useOptimistic` 表面化（须 React 19）；`false` = 完全关闭 transitions（`useSyncExternalStore` 等不兼容场景的逃生舱）；`undefined` = 维持 v7 默认（startTransition 包装但**不**做 useOptimistic 表面化） |
| RR 7.15.0 | `unstable_useTransitions` 更名 `useTransitions`（stabilization，#14999） |
| RR 8.0.0 | prop 名为 `useTransitions`；**未传时的文档描述仍是「all router state updates are wrapped in `React.startTransition`」**，useOptimistic 表面化仍在 `true` 分支（见 3.4 核实说明） |

表面化的字段清单（官方解释页原文摘要）：开启时 `state.navigation`（`useNavigation`）、`state.revalidation`（`useRevalidator`）、`state.actionData`（`useActionData`）、`state.fetchers`（`useFetcher`/`useFetchers`）会以乐观值呈现；**当前 location 相关状态不 surface**（`useLocation`/`useMatches`/`useLoaderData`/`useRouteError` 等）。另一个易错点：自动包 Transition 的只有 `<Link>` 与 `<Form>`，"For everything else, you need to wrap the operation in `startTransition` yourself"——`navigate()`/`submit()` 要配合 `useNavigate`/`useSubmit` 返回的 promise 手动包裹。

| 维度 | `fetcher.formData` 模式（v2 经典） | `useOptimistic` 模式（React 19） |
| --- | --- | --- |
| 数据源 | 提交的 FormData + loader 数据 | 组件自己传入的乐观值与回退值 |
| 回滚责任 | 框架（formData 窗口结束自动回落） | 开发者（Transition 结束自动回落，但要保证「真实值」正确注入） |
| 与 revalidation 的关系 | 强绑定（落地依赖 loader 刷新） | 无关（纯客户端原语，可独立使用） |
| 无 JS | 天然无乐观（安全回落） | 不存在（纯客户端） |
| 适用 | Remix 数据流的表单/变更 | 组件内局部瞬时状态、或配合 RR `useTransitions` 的框架级集成 |

**实践**：Remix 数据流内的乐观 UI 优先 `fetcher.formData`（免费获得回滚与落地）；`useOptimistic` 的位置是「React 层的通用原语」——RR 开启 `useTransitions` 后两者开始合流（路由状态成为乐观状态的一部分），深度机制见 [React 19 与并发特性](../react/react19-and-concurrency.md)。

### 5.5 边界：什么时候不要乐观

**结论**：官方 pending UI 讨论页给出乐观 UI 的三个适用条件，可以直接当 checklist 用——"Next State Predictability"（下一状态可预测）、"Error Handling"（错误可被稳妥处理）、"URL Stability"（"The action does not result in a change of the URL"）。三者缺一，退回 busy indicator（pending 态）。

| 操作 | 是否乐观 | 理由 |
| --- | --- | --- |
| 勾选待办、点赞、收藏、置顶、改名 | ✅ | 状态翻转可预测、失败可回落、不改 URL |
| 创建记录 | ❌（官方口径） | 原文："It's typically best to wait for a record to be created instead of using an optimistic UI since things like IDs and other fields are unknown until it completes" |
| 支付、审批、库存扣减等强一致写 | ❌ | 乐观展示可能诱导重复操作；失败代价高，必须等待权威结果 |
| 提交后要跳转（URL 变化） | ❌ | 违反 "URL Stability"；用导航 pending + PRG |

---

## 6. 表单校验、文件上传与多提交按钮

### 6.1 服务端校验是唯一权威

**结论**：action 内的服务端校验是**唯一可信校验**——客户端的 `required`/`pattern` 只是体验优化，任何请求都可能绕过浏览器校验直接打到 action（action 是公网端点）。这与 Server Function 的安全口径同源（对照 [SSR 与 Server Components](../react/ssr-and-server-components.md) 5.1："Arguments to Server Functions are fully client-controlled"）。

**机制**：校验失败的标准动作是「返回 4xx data + 错误结构」，让表单页内联展示；值得打断页面的错误（未登录、越权、404）才 `throw Response` 进 ErrorBoundary。CSRF 与鉴权属 action 的前置守卫，见 [HTTP 语义、缓存与 Session](http-semantics-cache-sessions.md)。

### 6.2 多字段错误结构与渲染约定

**结论**：多字段表单的错误返回需要一个**团队级结构约定**（框架不规定 schema），常见约定是「字段级错误 map + 表单级错误」二元结构；渲染侧配合 `aria-invalid`/`aria-describedby` 让错误可被无障碍工具感知。

```jsx
// 约定：{ fieldErrors: { [field]: message }, formError?: message }
export async function action({ request }: ActionFunctionArgs) {
  const fd = await request.formData();
  const title = String(fd.get("title") ?? "").trim();
  const due = String(fd.get("due") ?? "");
  const fieldErrors: Record<string, string> = {};
  if (!title) fieldErrors.title = "标题必填";
  if (due && Number.isNaN(Date.parse(due))) fieldErrors.due = "日期格式不合法";
  if (Object.keys(fieldErrors).length > 0) {
    return json({ fieldErrors }, { status: 400 });
  }
  await db.task.create({ title, due });
  return redirect("/tasks");
}
```

```jsx
// 渲染侧：每个字段 aria-invalid + 就近提示
const data = useActionData<typeof action>();
<input name="title" aria-invalid={data?.fieldErrors?.title ? true : undefined}
       aria-describedby={data?.fieldErrors?.title ? "title-error" : undefined} />
{data?.fieldErrors?.title ? <p id="title-error">{data.fieldErrors.title}</p> : null}
```

**边界与代价**：这个约定是「显示层协议」，不是框架 API——换 schema 可以，但全仓必须一致，否则 `useActionData` 的消费方各自猜测结构；错误聚焦（失败后把焦点移到第一个错误字段）需要自己用 refs 实现，框架不代劳。

### 6.3 文件上传：multipart

**结论**：文件上传就是**原生表单能力的直通**——`<Form encType="multipart/form-data">`（无 JS 也成立），action 里 `request.formData()` 直接拿到 Web 标准的 `File` 对象。

v2 文档原文：`encType` — "The encoding type to use for the form submission… Defaults to `application/x-www-form-urlencoded`, use `multipart/form-data` for file uploads."

```jsx
<Form method="post" encType="multipart/form-data">
  <input type="file" name="attachment" accept="image/*" />
  <button>上传</button>
</Form>
```

```ts
export async function action({ request }: ActionFunctionArgs) {
  const fd = await request.formData();
  const file = fd.get("attachment");
  if (!(file instanceof File) || file.size === 0) {
    return json({ fieldErrors: { attachment: "请选择文件" } }, { status: 400 });
  }
  const buffer = Buffer.from(await file.arrayBuffer());
  await storage.put(`uploads/${crypto.randomUUID()}`, buffer);
  return redirect("/uploads");
}
```

**机制与边界**：无 JS 路径同样完整可用（multipart 是 HTML 原生能力，渐进增强不受损）；代价与任何服务端上传一致——请求体大小受部署平台限制（适配器/平台各不同）、大文件不建议经应用服务器中转（优先直传对象存储 + 预签名 URL）；`fetcher.submit` 传 FormData 时同样可以 multipart，但上传通常配导航提交（成功后跳转详情，PRG 语义）。

### 6.4 多提交按钮：submitter 的 name/value

**结论**：一个表单里的多个提交按钮，用 **button 自身的 `name`/`value`** 表达意图——HTML 原生规则是「被点击的那个 submitter 按钮的 name/value 会进入 FormData」，action 读这个字段分流；无 JS 下同样成立（这是原生行为，不是 Remix 增强）。

```jsx
<Form method="post">
  <input name="title" />
  <button name="intent" value="save">保存草稿</button>
  <button name="intent" value="publish">直接发布</button>
  <button name="intent" value="delete" formAction="/tasks/delete">删除</button>
</Form>
```

```ts
export async function action({ request }: ActionFunctionArgs) {
  const intent = await request.formData().then((fd) => fd.get("intent"));
  switch (intent) {
    case "save":    /* ... */ break;
    case "publish": /* ... */ break;
    default: throw new Response("Bad Intent", { status: 400 });
  }
  return redirect("/tasks");
}
```

**机制与边界**：`formAction` 属性可以让单个按钮改投别的端点（原生 HTML，同样无 JS 可用）；`<Form>` 的 `action` prop 与按钮的 `formAction` 并存时以按钮为准——注意 1.4 的「默认最近路由」规则只作用于省略 action 的 `<Form>`。**版本注记**：RR7/8 中这套行为不变；Next.js Server Actions 侧对应的是 `<form action={fn}>` 每表单一函数、多意图靠隐藏域或分表单——对比见 [Remix vs Next.js 选型](remix-vs-nextjs-selection.md)。官方还有 "Multiple Forms and Single Button Mutations" 视频专门讲这个模式。

---

## 7. 高频追问集

**Q1：`<Form>` 和 `useFetcher` 什么时候用哪个？**
期望答案：按「是否导航语义」分——**要改变 URL / 进历史栈 / 提交后换页面内容的提交用 `<Form>`**（登录、创建后跳详情、删除后回列表，配合 PRG）；**停留在原地、只改一块数据的提交用 fetcher**（行内点赞/勾选、弹窗内提交、列表并行操作）。fetcher 不产生导航意图，所以 URL 不变、可多实例并发、状态实例私有（`fetcher.state`）；Form 是导航提交，状态全局共享（`useNavigation`）。加分点：`<Form navigate={false}>` 是 v2 文档提供的折中——"essentially a shorthand for `useFetcher()` + `<fetcher.Form>` where you don't care about the resulting data and only want to kick off a submission and access the pending state via `useFetchers()`"。

**Q2：为什么乐观 UI 推荐 fetcher（`fetcher.formData`）而不是本地 state？**
期望答案：因为**服务端 loader 数据是单一事实源，fetcher 模式让乐观值只是提交期的临时投影**——`fetcher.formData` 的出现/消失由框架管理（submitting 进入、idle 消失），成功时 revalidation 已把真值刷进 UI，失败时数据未变、投影消失即自动回落，回滚代码为零。本地 state 方案要手写乐观 set、失败回滚、竞态防护三件套，且与 revalidation 的数据形成双份真相。加分点：`fetcher.load` 默认随 action 提交与显式 revalidate 重跑，保证投影与真值最终汇合；代价是必须接受 revalidation 模型（全页 loader 级刷新）。

**Q3：表单重复提交怎么防？**
期望答案：分层答。① **PRG 是结构性防线**（2.3）：成功后 redirect 到 GET，刷新重放的是 GET，天然不会二次写入；② **响应期防连点**：`navigation.state !== "idle"` 时 disable 按钮/fieldset（精准判定用 `navigation.formAction`），fetcher 用 `fetcher.state !== "idle"`——或者反过来支持打断式交互（用乐观值计算下一次提交，见 5.2 变体）；③ **幂等键兜底连点与重试**：表单内嵌 UUID 随 FormData 提交，服务端按唯一约束去重——这是唯一能防「两次真实 POST 都到达服务端」的手段；④ fetcher 并发本身互不取消，写同一记录要靠幂等或按行隔离。

**Q4：action 返回 redirect 后，`useActionData` 还有值吗？**
期望答案：没有。actionData 绑定在「最近一次提交导航」上，redirect 让导航推进到目标页的全新 GET，actionData 不随之携带，目标页 `useActionData()` 为 `undefined`——这正是 PRG 的语义（成功后错误态自然消失）。想要跨页面的成功提示用 `session.flash`（读一次即失效）。核实状态：官方文档未明文写这条（v2 与 RR7 的 useActionData 文档均只写 "or undefined if there isn't one"），行为以源码/实测为准——面试时主动注明这点比背结论更加分。

**Q5：渐进增强在真实业务里值得吗？**
期望答案：值得，但理由要说对——**它的成本几乎为零**：写 `<Form>` 而不是 `<form onSubmit>` + 手写 fetch，服务端 action 本来就要写，得到的是「JS 未加载时整条提交链路照常工作」的下限保障，换来的收益是弱网/慢设备的可用性、表单在 JS 加载前可交互、语义与无障碍天然正确。真实业务里它不是「为无 JS 用户做双份开发」——同一份 action 代码两层复用；需要的是约束：写路径统一 POST、动词语义进数据、E2E 测一条禁用 JS 的路径。不值得的场景也直说：纯客户端交互工具（SPA mode、后台拖拽型界面）本来就没有文档级渐进增强的诉求。加分点：把「无 JS 可用」当作 SSR 数据管线的副产品来论证（HTML 先行 + 真实 POST 端点），而不是当作额外成本。

**Q6：fetcher.load 和 useRevalidator 有什么区别？**
期望答案：数据去向不同——`fetcher.load(href)` 把指定路由 loader 的数据装进 `fetcher.data`（不更新该路由的 `useLoaderData`），`useRevalidator().revalidate()` 重跑当前页面活跃 loader、刷新所有 `useLoaderData`。自动重跑语义：`fetcher.load` "revalidate by default after action submissions and explicit revalidation requests via `useRevalidator`"，但不随路由参数/查询参数变化重跑（它锁定的是具体 URL）。场景：组件级补充数据用 load，推送驱动的整页刷新用 revalidator。

**Q7：`useNavigation` 和 `useFetchers` 怎么配合做全局 pending？**
期望答案：`useNavigation` 只覆盖导航类活动（Link/navigate/文档级 Form），覆盖不了 fetcher——行内提交的进行中状态要从 `useFetchers()` 读（"Returns an array of all in-flight fetchers"，只读快照、无方法）。全局反馈的完整形态：导航活动用 `useNavigation().state`，fetcher 活动聚合 `useFetchers()` 里 `state !== "idle"` 的数量/内容（如顶栏徽标从 `fetcher.formData` 算乐观值）；需要稳定跨组件共享单个 fetcher 时用 `useFetcher({ key })` 而不是翻快照。

**Q8：为什么 GET 提交不进 action？乐观 UI 与 GET 提交有什么关系？**
期望答案：GET 的语义是「查询」——Remix 把 `<Form method="get">` 当导航处理：数据序列化进查询参数、URL 变化、触发 loader，action 只接非 GET（HTTP 读写分离）。GET 提交没有乐观 UI 一说——查询参数会反映在 `navigation.location.search`（formData 为空），反馈靠 pending 态；而且 GET 本来就该快（可缓存、可 prefetch），不需要乐观。这条题在考「method 语义与状态机的对应」：`idle → loading`（GET）与 `idle → submitting → loading → idle`（写提交）的分叉点。

---

## 8. 参考资料

**Remix v2 官方文档（v2.remix.run，本文行为口径主要来源）**

- `<Form>` 组件（渐进增强两层行为、method 动词清单与 no-JS 警告、默认最近路由、`?index`、`reloadDocument`/`navigate`/`fetcherKey`/`encType`）：<https://v2.remix.run/docs/components/form/>
- `useFetcher`（语义定义、`key` 选项、`fetcher.state`/`data`/`formData`、`submit` 数据类型与 `encType: "application/json"`、`load` 的 revalidate 语义与 `flushSync`）：<https://v2.remix.run/docs/hooks/use-fetcher/>
- `useNavigation`（三态定义与时序、`formData` 与 GET 提交为空的告警）：<https://v2.remix.run/docs/hooks/use-navigation/>
- `useActionData`（本路由限定、undefined 条件）：<https://v2.remix.run/docs/hooks/use-action-data/>
- `useFetchers`（in-flight 快照、只读无方法）：<https://v2.remix.run/docs/hooks/use-fetchers/>
- Pending and Optimistic UI 讨论页（busy/optimistic/skeleton 三分法、选乐观的三条件、star 例子、`formAction` 精准 pending）：<https://v2.remix.run/docs/discussion/pending-ui>（原 optimistic-ui 指南页重定向至此）

**React Router 7/8（RR 对应写法与 transitions 集成）**

- React Transitions 解释页（`unstable_useTransitions` 三档语义、`useOptimistic` 表面化字段清单、"plan to make the opt-in behavior the default in v8" 原文）：<https://reactrouter.com/7.11.0/explanation/react-transitions>
- RR 8.0.0 `BrowserRouter`（`useTransitions` prop、undefined 默认语义）：<https://reactrouter.com/8.0.0/api/declarative-routers/BrowserRouter>
- RR 7.15.0 changelog（`unstable_useTransitions → useTransitions` 更名，#14999）：<https://reactrouter.com/7.15.0/changelog>
- `useActionData`（RR7 侧口径）：<https://reactrouter.com/7.11.0/api/hooks/useActionData>
- Remix Newsletter #37（RR 7.11.0 `unstable_useTransitions` 的发布口径）：<https://remix.run/newsletter/37>
- React Router 7.9.2 / 7.10.0 changelog（`fetcher.unstable_reset()` → `fetcher.reset()` 稳定）：<https://reactrouter.com/7.10.0/changelog>

**源码锚点（v2 对照 GitHub remix-run/remix tag `remix@2.17.5`）**

- `@remix-run/react` `packages/remix-react/components.tsx#Form` —— Form 组件本体（本文 1.1 两层行为的实现载体；注意该 tag 下无独立 `form.tsx`）
- `@remix-run/react` `packages/remix-react/components.tsx#useFetcher` / `#useActionData` —— fetcher 包装与 action 数据读取
- `@remix-run/react` `packages/remix-react/index.tsx` —— 导出清单：`useNavigation`/`useSubmit`/`useFetchers`/`useRevalidator` 自 `react-router-dom` 转发，其余为本包实现
- `@remix-run/router`（包级锚点）—— 提交状态机与 revalidation 调度（`idle/submitting/loading` 三态与导航取消的底层实现）
- RR7/8：`react-router` `packages/react-router/lib/components.tsx`（Form 等组件定义，出处为该文件文档自动生成注释中的仓库路径）

**兄弟专题**：[Remix 常见面试题总结](summary.md)、[Remix 哲学与版本演进](philosophy-and-evolution.md)、[嵌套路由与资源路由](nested-routing-and-resources.md)、[loader/action 与数据流](loader-action-data-flow.md)、[SSR、水合与流式渲染](ssr-hydration-and-streaming.md)、[错误边界与降级](error-boundaries.md)、[Vite 与工程化](vite-and-engineering.md)、[HTTP 语义、缓存与 Session](http-semantics-cache-sessions.md)、[Remix vs Next.js 选型](remix-vs-nextjs-selection.md)、[合成事件系统与表单处理](../react/event-system-and-forms.md)、[React 19 与并发特性](../react/react19-and-concurrency.md)、[SSR 与 Server Components](../react/ssr-and-server-components.md)

---

## 附：一页速记

**渐进增强层**

1. `<Form>` = 原生 `<form>` 的增强替身：JS 未加载是原生表单（文档级 POST，浏览器管理提交与 pending），JS 就绪后 `preventDefault` + fetch 接管（`useNavigation` 状态 + 自动 revalidation）。
2. 无 JS 链路成立的三件事：真实 POST 端点（action 部署在路由上）→ redirect 302 → 浏览器跟随 GET 渲染新 HTML——全是标准 HTTP，无脚本参与。
3. method 五动词：GET→loader，POST/PUT/PATCH/DELETE→action；**无 JS 只有 GET/POST 可用**（PUT/PATCH/DELETE 回落 GET、静默打 loader），写路径渐进增强一律 POST + 数据表达意图。
4. Form 默认 action 是「最近路由」而非当前 URL（与原生 form 的差异点）；索引路由用 `?index` 消歧；`reloadDocument` 显式退回整页提交。

**action 语义层**

5. 读 loader / 写 action：GET 查询参数进 loader，非 GET body 进 `request.formData()`；action 后默认全局 revalidation。
6. 错误两个出口：`return json({ errors }, { status: 400 })` 内联展示（`useActionData`），`throw Response` 进 ErrorBoundary；RR7 起直接返回对象或 `data()`。
7. PRG：`throw redirect()` → 302 → GET → 刷新重放的是 GET——重复提交的结构性防线；`replace()`/`redirectDocument()` 是变体。
8. actionData 绑定「最近一次提交导航」：redirect 后目标页拿不到（文档未明文，机制如此）；跨页提示用 `session.flash`。

**状态层**

9. `useNavigation().state`：`idle → submitting → loading → idle`（写提交多一个 submitting）；`formData`/`formMethod`/`formAction` 是提交明细；GET 提交 formData 为空、数据在 `location.search`。
10. 全局进度条放 root（覆盖一切导航来源）；精准 pending 校验 `navigation.formAction`。
11. RR7/8 差异：fetcher persist 转默认、`fetcher.reset()`（7.9.2 `unstable_reset` → 7.10.0 稳定）新增、`useTransitions`（7.11.0 unstable→7.15.0 更名）可把导航/提交状态经 React `useOptimistic` 表面化——**v8.0.0 文档中仍为 opt-in**。

**fetcher 层**

12. fetcher = 不导航的服务端交互：URL 不变、可并行多实例、状态实例私有；提交同样触发全局 revalidation。
13. `fetcher.Form`/`submit`/`load`；`submit` 接 FormData/HTMLFormElement/对象（`encType: "application/json"` 提交 JSON）；`data` 完成后持久。
14. 并发不互斥也互不取消——乱序落库靠按行隔离或幂等；`useFetcher({ key })` 跨组件共享，`useFetchers()` 是 in-flight 只读快照（无方法）。
15. `fetcher.load` 装数据进 `fetcher.data`（不动 `useLoaderData`，不随 URL 变化重跑）；`useRevalidator` 刷新全页 loader 数据。

**乐观 UI 层**

16. 原料是提交瞬间已有的数据：`fetcher.formData`（要变成什么）+ loader 数据（现在是什么）；渲染规则只有一条——提交期用乐观值，其余用真值。
17. 回滚不写代码：失败时 formData 消失、UI 自动回落（classic 靠 revalidation 确认数据未变；single fetch 下 4xx/5xx 不重验、直接保留旧 loader 数据）；服务端数据是单一事实源，乐观值只是投影。
18. 乐观三条件（官方）：下一状态可预测、错误可处理、URL 不变；创建不乐观（ID 未知）、支付/审批不乐观。
19. React 19 `useOptimistic`：RR 7.11.0 起 `unstable_useTransitions`（7.15.0→`useTransitions`）把导航/提交状态接入 optimistic 体系（须 React 19）；自动包 Transition 的只有 `<Link>`/`<Form>`。

**表单工程层**

20. 服务端校验是唯一权威；错误结构约定 `{ fieldErrors, formError }` + `aria-invalid`/`aria-describedby`；值得打断的错误才 throw。
21. 上传：`encType="multipart/form-data"`（无 JS 也可用）+ `request.formData()` 拿 `File`；大文件直传对象存储。
22. 多提交按钮：submitter 的 `name`/`value` 进 FormData（原生 HTML、无 JS 成立），action 按 `intent` 分流。

**一句话**

> 表单与变更这道题的答法是三层递进：**最底下是 Web 标准**（原生表单、HTTP 动词、PRG——所以无 JS 也能用、重复提交被 302 结构性消除）；**中间是框架状态机**（`useNavigation`/fetcher 的 idle-submitting-loading 把网络活动建模成可渲染状态）；**最上面才是乐观 UI**（提交期数据驱动即时渲染、失败自动回落真值）——能说清「为什么回滚不用写代码」的人，才算真懂 Remix 的数据流。
