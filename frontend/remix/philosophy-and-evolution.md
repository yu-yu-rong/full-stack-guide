# Remix 哲学与版本演进：Web 标准路线、React Router 7/8 与 Remix 3

> 一句话概括：Remix 的差异化从来不是「又一个 SSR 框架」，而是把 Web 标准（HTML 表单、HTTP 语义、URL）当作框架的第一等 API；这条路线的宿命是——框架特性最终被合并进 React Router 7/8 的 Framework Mode（Remix v2 于 2026-06-17 EOL），而「Remix」这个名字被交给一个不基于 React 的全新框架（Remix 3，3.0.0 已于 2026-10 发布 stable）。读完后你应能说清这条路线的设计动机、完整演进时间线、v2 EOL 的迁移路径，以及「Remix 3 是不是 Remix v2 的下一版」这道必考题（不是，是重写）。

预计阅读时间：大约 60 分钟

所属主题：[Remix 常见面试题总结](summary.md)

本文以 Remix v2（最终维护版线 2.17.x）为 API 基线，版本归属单独标注：Remix v2 已于 2026-06-17 随 React Router v8 发布宣布 EOL，其框架特性自 2024-11-22 起合并进 React Router 7+ Framework Mode（v7 于 2024-11-22 发布；v7.9.0 起 middleware 稳定；v8 于 2026-06-17 发布，自 v8 起采用年度 major 节奏）；Remix 3 是不基于 React 的全新框架（2026-04-30 beta preview、2026-08-31 RC；3.0.0 stable 于 2026-10-01 Remix Jam 前夜发布，官方渠道为 Newsletter #47、博客无单独 GA 文，截至 2026-11 npm latest 为 3.3.0），涉及处单独注明。关键日期与公告原文已尽量对照 remix.run 官方博客索引、React Router 官方升级文档与 GitHub changelog 核实，细节以第 8 节链接为准。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.2、2.1、3.1、5.1、7 的 Q1/Q2 | Remix 的三个核心约定、演进时间线全景、三种模式、新项目该选什么 |
| 中级（1~3 年） | 全部，重点 1.3~1.4、3.2~3.4、4.2~4.3 | server-first 与 client-first 的路线分歧、up-merge、future flags 机制、迁移清单 |
| 高级（3 年+） | 2.1~2.2、3.3、4.1、5.3~5.5、7 | EOL 的安全含义、unbundling 资产模型、frames、与 RSC 路线的关系 |
| 选型/架构 | 1.3~1.4、4、5.5、6、7 | 路线分歧与合并动机、迁移决策、Remix 3 押注评估、年度 major 的治理启示 |

目录：

1. Remix 哲学：把 Web 标准当框架 API
2. 演进时间线：从付费产品到两条产品线
3. React Router 7/8 Framework Mode：Remix v2 的技术续作
4. Remix v2 EOL：意味着什么与怎么迁
5. Remix 3：不基于 React 的全新框架
6. 选型与升级决策
7. 高频追问集
8. 参考资料
- 附：一页速记

---

## 1. Remix 哲学：把 Web 标准当框架 API

### 1.1 三个核心约定：loader 在服务端、form 提交 URL、URL 即状态

**结论**：Remix 把「全栈应用的数据与状态问题」拆回 Web 平台已有的三个原语——数据在服务端取（loader）、变更走表单提交（action）、可分享的状态放 URL——框架只做编排，不发明新协议。官方博客对定位的原话是「Get good at Remix, get better at the web」（学会 Remix，就是学得更懂 Web，《Not Another Framework!》，2022-01-26）。

**机制**（以 v2 为基线，三个约定落在同一个路由模块里）：

- **loader 只在服务端跑**：loader 是路由模块导出的异步函数，请求到达时在服务端执行，返回可序列化数据；组件树仍是普通 React 组件、全量进客户端 bundle（这是它与 RSC 的根本差异，见第 7 章 Q6）。文档请求时数据内嵌在 HTML 里随页面下发，客户端导航时经 fetch 下发，水合时不再重跑。
- **form 提交到 URL**：`<Form method="post">` 在 JS 未加载时就是原生 HTML 表单 POST 到当前 URL，由该路由的 `action` 处理；JS 加载后被路由接管为 fetch 提交，完成后自动 revalidate loaders。同一份写法，两层行为。
- **URL 即状态**：筛选、分页、tab、选中行等「值得分享」的状态放 searchParams/params 而不是组件 state 或 store——刷新不丢、可分享、可回退，且天然是 loader 的输入。

```jsx
// app/routes/products._index.tsx —— Remix v2：三个约定在一个路由模块里
export async function loader({ request }: LoaderFunctionArgs) {
  const url = new URL(request.url);
  const q = url.searchParams.get('q') ?? '';          // URL 即状态：查询词是 loader 的输入
  return json({ products: await db.product.search(q) });
}

export async function action({ request }: ActionFunctionArgs) {
  const fd = await request.formData();                // 原生 FormData，无 JS 也能提交到这里
  await db.product.create({ name: fd.get('name') });
  return redirect('/products');
}

export default function Products() {
  const { products } = useLoaderData<typeof loader>();
  return (
    <>
      <Form method="get">                {/* GET 提交 = 改 URL = 触发 loader */}
        <input name="q" /> <button>搜索</button>
      </Form>
      <ProductList products={products} />
    </>
  );
}
```

**边界与代价**：

- 路由模块约定是「全或无」的心智切换：数据不经过组件 props 自由传递，而是绑在路由上——跨路由共享数据靠父路由 loader 与 `useMatches`，粒度粗于组件级取数；
- URL 状态有上限：高频瞬态（拖拽中间态、输入框草稿）写 URL 只会制造噪音；URL 表达的是「刷新后可重现的状态」；
- loader 抛错由嵌套路由的错误边界就近兜底，不再整页崩——错误边界与降级机制见 [错误边界与降级](error-boundaries.md)；嵌套路由与资源路由见 [嵌套路由与资源路由](nested-routing-and-resources.md)，loader/action 的执行时序见 [loader/action 与数据流](loader-action-data-flow.md)。

**实践/追问**：判断一个状态放不放 URL，只问一句——「用户把这个链接发给同事，对方能不能看到一样的页面」。能，放 URL；不能（登录态快照、购物车本地态），再考虑其他层。

### 1.2 渐进增强：no-JS 仍可交互的价值与代价

**结论**：渐进增强（progressive enhancement）是 Remix 哲学里最「反潮流」的一条——JS bundle 尚未加载（甚至被禁用）时，页面已经可以导航、提交表单、完成业务闭环；**JS 是增强，不是依赖**。

**机制**：以 `<Form method="post">` 为例，同一份代码有三层行为：

| 层 | 时机 | 行为 |
| --- | --- | --- |
| 基线层 | JS 未加载 | 原生表单 POST → action → 整页跳转，业务闭环成立 |
| 增强层 | 水合后 | 提交被接管为 fetch，出现 pending 态，完成后自动 revalidate |
| 体验层 | fetcher 增强下 | 乐观更新、并发提交、可中断——纯增强，失败自动回退 |

**边界与代价**：

- 价值一侧：弱网/低端设备在首字节后即可完成交互闭环（对电商、内容站是真实的转化数据）；SEO 天然成立；测试也多了一条不依赖 JS 的真实路径；
- 代价一侧：基线层的体验是「2000 年代的」——整页跳转、无即时校验；编辑器、拖拽看板、实时协作等强依赖 JS 的产品形态，渐进增强对它们意义有限；开发时要分清「不假设 JS 存在的代码」（`<Form>`）与「只能 JS 的代码」（fetcher、乐观 UI）——分层细节见 [表单、fetcher 与乐观 UI](forms-fetchers-optimistic-ui.md)。

**追问：2026 年还有人为「无 JS 能用」买单吗？** 买单的从来不是「无 JS」本身，而是「JS 到达前就能交互」这个区间——它把可交互时间前移到了 FCP。有 Web 收入的产品在意，内部后台往往不在意。这也是区分 Remix 与 client-first 方案时的第一问。

### 1.3 server-first vs client-first：两条框架路线

**结论**：Remix 是 server-first 路线的代表——默认假设「取数发生在服务端、代码下发到客户端」；client-first 路线（SPA + 客户端数据层）假设相反。分歧点不在「要不要服务端渲染」，而在「默认把哪一侧当可信边界、把复杂度放在哪一侧」。

| 维度 | Remix v2（server-first） | client-first（SPA + 数据层） | RSC 路线（Next.js App Router） |
| --- | --- | --- | --- |
| 取数默认位置 | 路由 loader（服务端） | useEffect / TanStack Query（客户端） | Server Component 内 await（服务端） |
| 下发产物 | HTML + 序列化 loader 数据 | 空 shell + 全量 JS | RSC Payload + 预渲染 HTML |
| 客户端 JS | 全部组件进 bundle | 全部组件进 bundle | server 组件不进 bundle |
| 缓存抽象 | 直接用 HTTP 缓存（1.4） | 客户端缓存层（Query） | 框架缓存体系（`use cache` 等） |
| 表单/变更 | action + 渐进增强 | API 端点 + 客户端提交 | Server Functions |

RSC 的机制（Payload、序列化边界、`'use client'`）已在 [SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md) 展开，不赘述；Remix 与 Next.js 的逐项选型对比见 [Remix vs Next.js 选型](remix-vs-nextjs-selection.md)。

**边界与代价**：server-first 把「数据从哪来」收敛到服务端，换来密钥不落客户端与缓存语义统一；代价是每次路由交互都过服务器（弱网下导航延迟可见，靠 `prefetch="intent"` 这类按悬停/聚焦的预取缓解），且纯客户端复杂交互不如 SPA 顺手——所以 v2 提供 `clientLoader`/`clientAction`/`HydrateFallback` 作为逃生舱（v2.4.0，2023-12 引入）。

### 1.4 「不做抽象缓存层，直接用 HTTP 缓存」的设计选择

**结论**：Remix v2 没有框架级数据缓存 API（对比 Next.js 的多级缓存体系），官方立场是把缓存交给 HTTP 本身：路由的 `headers` 导出输出 `Cache-Control`，由浏览器与 CDN 按标准语义缓存响应；缓存失效语义就是 HTTP 失效语义，框架不另造一套。

**机制**：缓存语义由标准的 `Cache-Control`/`ETag` 表达——「缓存哪些、缓存多久、如何失效」就是 Web 标准本身，学习成本与 1.1 的哲学完全一致。但 `headers` 导出的作用域随版本变化：v2 classic 下 `headers()` 只作用于 document request，data request 的响应头来自对应 loader/action 返回的 `Response`（全局头用 `handleDataRequest`）；single fetch / RR7 起 `headers()` 同时覆盖 document 与 data request。

**边界与代价**：

- HTTP 缓存以「请求」为单位，而 loader 的粒度是「路由」：想按「数据源」精细失效（如「这个用户的数据变了」）时，纯 HTTP 语义表达力不足，要么粗化 TTL、要么在应用层自建键控缓存——这正是后来 Next.js 等框架引入 tag 失效体系要解决的问题；
- 数据请求是否被缓存，取决于它自己的响应头：v2 classic 下 `headers()` 管不到 data request，需要在 loader/action 里返回带 `Cache-Control` 的 `Response`（或用 `handleDataRequest` 统一加头）；且缓存以 URL 为粒度而非数据源，控制比想象中细碎；
- 与 HTTP 语义、Cookie/Session 的完整展开见 [HTTP 语义、缓存与会话](http-semantics-cache-sessions.md)。

**实践/追问：那 Remix 应用怎么做「写后读一致」？** 写操作走 action，action 返回后框架自动 revalidate 当前路由树的 loader——用「重新取数」代替「失效缓存条目」。这是 server-first 的典型取舍：不维护缓存失效协议，直接重拉。

---

## 2. 演进时间线：从付费产品到两条产品线

### 2.1 时间线总表（逐节点含证据）

**结论**：Remix 的五年史是三次身份转换：付费框架 → 开源框架（2021）→ Shopify 旗下框架（2022）→「React Router 的 Framework Mode + 独立的新 Remix」两条产品线（2024-2026）。每个节点都有官方公告日期，可对照核查。

| 日期 | 事件 | 证据（官方来源） | 一句话意义 |
| --- | --- | --- | --- |
| 2021-10-11 | 种子轮融资公告，宣布转向免费开源 | [remix.run/blog/seed-funding-for-remix](https://remix.run/blog/seed-funding-for-remix) | 从付费产品转向开源 |
| 2021-11-03 | React Router v6 发布 | remix.run/blog | 同团队的底层路由库 |
| 2021-11-22 | Remix v1.0 发布（GA） | [remix.run/blog/remix-v1](https://remix.run/blog/remix-v1) | 官方表述 "production ready and completely free and open source" |
| 2022-03-23 | 《Remixing React Router》 | remix.run/blog | 首次宣布 Remix 特性将回流 React Router |
| 2022-09-13 | React Router 6.4 发布 | remix.run/blog | data loading/mutation/pending/error APIs「from Remix to every React Router app」 |
| 2022-10-31 | Shopify 收购 Remix | [remix.run/blog/remixing-shopify](https://remix.run/blog/remixing-shopify) | 官方标题 "Remix is joining Shopify" |
| 2023-03-17 | 《Future Proofing Your Remix App》 | remix.run/blog | future flags 机制启用：「give you a smooth upgrade path」 |
| 2023-09-15 | Remix v2 发布 | remix.run/blog | 「The second major release of Remix is stable today」 |
| 2023-10-31 | 《Remix ❤️ Vite》 | remix.run/blog | Vite 支持以 unstable 形态进入 v2.2.0 |
| 2024-02-20 | Vite 插件 stable（v2.7.0） | remix.run/blog《Remix Vite is Now Stable》+ v2 changelog | "support for Vite is now stable in Remix `2.7.0`!" |
| 2024-04-23 | v2.9.0 引入 Single Fetch（unstable flag） | v2 changelog | `future.unstable_singleFetch` |
| 2024-05-15 | 《Merging Remix and React Router》 | remix.run/blog | 改道公告第一弹 |
| 2024-05-21 | 《Incremental Path to React 19: React Conf Follow-Up》 | remix.run/blog | 「Remix v3 改道 React Router 7」：升级对 RR v6 与 Remix v2 均不破坏 |
| 2024-10-11 | v2.13.0 将 single fetch flag 定名 `v3_singleFetch` | v2 changelog | 为 RR v7 发布做准备，仍需 opt-in |
| 2024-11-22 | React Router v7 发布（Framework Mode） | [remix.run/blog/react-router-v7](https://remix.run/blog/react-router-v7) | RR7 = Remix v2 与 RR6 的下一个 major |
| 2025-05-28 | 《Wake up, Remix!》：Remix 3 公告、六原则与 Preact fork 起点 | [remix.run/blog/wake-up-remix](https://remix.run/blog/wake-up-remix) | 「not even React」：新框架与 React 路线分岔 |
| 2025-07-25 | v2.17.0：Remix v2 进入维护模式 | v2 changelog | create-remix 重定向到 create-react-router，「Remix v2 is in maintenance mode」 |
| 2025-09-12 / 09-17 | middleware 稳定（RR 7.9.0 发布；博客 09-17） | reactrouter.com changelog + remix.run/blog | 移除 `unstable_` 前缀，「Middleware is now stable in React Router!」 |
| 2026-04-30 | Remix 3 Beta Preview | [remix.run/blog/remix-3-beta-preview](https://remix.run/blog/remix-3-beta-preview) | "This is still a pre-release. It is not production ready yet."；`npx remix@next new` |
| 2026-06-17 | React Router v8 发布；宣布 RR v6 与 Remix v2 EOL | [remix.run/blog/react-router-v8](https://remix.run/blog/react-router-v8) | ESM-only、Node 22.22+、年度 major；v2 无安全更新 |
| 2026-08-31 | Remix 3 RC | remix.run/blog | 「A full-stack JavaScript framework built on web primitives and shipped as a single dependency」 |
| 2026-10-01 | Remix 3.0.0 stable 发布（Remix Jam 前夜 shipped） | Newsletter #47（2026-10）：「Remix 3 is officially stable! We shipped `remix@3.0.0` the night before Remix Jam」 | 3.0 stable 但生态尚新；截至 2026-11 npm latest 为 3.3.0 |

```mermaid
timeline
    title Remix 生态演进 2021 → 2026
    2021 : 10-11 宣布开源转向
         : 11-03 React Router v6 发布
         : 11-22 Remix v1 GA
    2022 : 09-13 RR 6.4 引入 data APIs
         : 10-31 Shopify 收购 Remix
    2023 : 03-17 future flags 机制启用
         : 09-15 Remix v2 发布
         : 10-31 Vite 支持（unstable）
    2024 : 02-20 Vite 插件 stable（2.7.0）
         : 04-23 Single Fetch flag（2.9.0）
         : 05-15 与 05-21 改道公告（合并进 RR7）
         : 11-22 React Router v7 发布
    2025 : 05-28 Wake up Remix（Remix 3 公告）
         : 07-25 Remix v2 进入维护模式
         : 09-12 middleware 稳定（RR 7.9.0）
    2026 : 04-30 Remix 3 Beta Preview
         : 06-17 React Router v8 发布与 Remix v2 EOL
         : 08-31 Remix 3 RC
         : 10-01 Remix 3.0.0 stable（Jam 前夜）
```

### 2.2 三个关键转折的细节

**转折一：Remix 特性回流 React Router（2022-03 → 2022-09）**。《Remixing React Router》（2022-03-23）宣布意图，React Router 6.4（2022-09-13）把 loader/action/pending navigation/error handling 这套 Remix 数据 API 原样搬进 React Router。这是「Remix 是 React Router 的全栈形态」叙事的起点，也是 2024 年合并的技术前提——两边代码本来就在互相流动。

**转折二：改道公告（2024-05）**。2024-05-15《Merging Remix and React Router》宣布合并；一周后（05-21）《Incremental Path to React 19》给出路线图：原计划作为 Remix v3 发布的全栈特性集改由 React Router v7 承载，且「Upgrading to React Router v7 is non-breaking for both React Router v6 and Remix v2」。社区当时的主要抱怨是「丢了 Remix 这个名字」——官方后来在 Newsletter #38 里承认了这一点（"Some folks didn't like this. They thought we made the wrong decision because 'Remix is a cooler name for a project'."），并在 2025 年把名字留给了 Remix 3（见 5.5）。

**转折三：up-merge 与双线并行（2024-11 → 2026）**。RR7 发布后 Remix v2 进入维护模式（2.17.0 起 create-remix 都重定向到 create-react-router），团队精力转向两条线：React Router（React 路线，年度 major）与 Remix 3（非 React 路线）。Newsletter #38 对合并动机的原话有两句：「Remix and React Router were so similar that maintaining two projects unnecessarily split our user base and slowed our productivity」（两项目重复维护）与「Our team as a whole was not entirely happy with some of the direction React had taken in the past few years, and felt like Remix either needed to conform to or compete with its core dependency」（团队与 React 方向的分歧）——前者用合并解决，后者用独立的 Remix 3 解决。

---

## 3. React Router 7/8 Framework Mode：Remix v2 的技术续作

### 3.1 三种模式

**结论**：React Router v7 起官方把产品分成三种模式（modes）——同一个 `react-router` 包、三种用法，其中 Framework Mode 就是「Remix v2 的全部框架能力」在 React Router 名下的延续。

| 模式 | 入口 | 是什么 | 适合 |
| --- | --- | --- | --- |
| Declarative Mode | `<BrowserRouter>` | 传统路由：URL ↔ 组件映射，无数据 API | 纯客户端小应用、嵌入既有应用 |
| Data Mode | `createBrowserRouter(routes)` | 加上 loader/action/pending/error 等 data APIs（库形态，bundler 与渲染方案自选） | 想自搭全栈、只要路由数据层 |
| Framework Mode | `create-react-router` + Vite 插件 + `react-router.config.ts` | 完整框架：编译、SSR、typegen、routes.ts、HMR——Remix v2 的直系后裔 | 大多数全栈 React 应用 |

证据：RR7 发布博客原文「do you want to use React Router as just a library and bring the rest of the pieces yourself? Or do you want a full framework, ala Remix?」。另外 RR 自 2025-05 起提供 unstable 的 RSC 支持（2025-09-18 发布 Framework Mode 预览）——React 路线并未放弃 RSC，只是优先级靠后；与 [SSR 与 Server Components](../react/ssr-and-server-components.md) 的 RSC 体系对照阅读。

### 3.2 up-merge：代码上提与单一支持线

**结论**：RR7 不是「像 Remix 的 React Router」，而是 Remix v2 的代码被**上提（up-merge）**进 React Router——bundler（原 `@remix-run/dev` 的 Vite 插件）与 server runtime 直接搬进 React Router v7，使 v7 同时成为两个项目的下一个 major。

**机制**：

- 对使用者：依赖从 `@remix-run/*` 改名为 `react-router` / `@react-router/*`（见 4.3），API 面基本不变；RR7 发布博客对 v2 用户的增量描述是「type safety 的改进、routes.ts 配置化路由与静态预渲染」；
- 对项目治理：两条支持线并成一条——RR6 与 Remix v2 共享同一批 deprecation 与 future flags，v7 是它们的共同出口；
- 术语辨析（高频混淆）：up-merge 强调方向——Remix 的代码流向 React Router，而不是 React Router 变成 Remix 的子包。此后「Remix v2 的技术续作」是 React Router Framework Mode，**不是** Remix 3。

### 3.3 future flags：boring major 的实现机制

**结论**：future flags 是「把 breaking change 变成可逐个 opt-in 的小步升级」的机制：下一个 major 的破坏性行为先以 `future.*` flag 在旧 major 里落地，用户逐个开启并清理 deprecation 告警，major 发布日只是把已验证的行为翻转成默认——官方刻意把「boring（乏味）的升级」当工程目标，这是有意的机制设计而非运气。

**机制**（三步，v1→v2 与 v7→v8 两次得到验证）：

1. **flag 出现**：2023-03-17 future flags 机制启用；v2.9 的 `unstable_singleFetch` 在 v2.13 定名 `v3_singleFetch`；RR7 时代出现 `v8_*` 系列；
2. **用户 opt-in**：v2 升级文档原文「All v2 APIs and behaviors are available in v1 with Future Flags... After you have enabled all flags, upgrading to v2 should be a non-breaking upgrade」；
3. **major 发布翻转默认**：RR8 的四个 `v8_*` flag 行为转正并移除（`v8_splitRouteModules` 则升为顶层 `splitRouteModules` 配置项，默认开启）。

RR8 博客原文：「with our future flags we've released multiple boring upgrades, and we're on track for our most boring one yet」；升级文档同口径：「By adopting all opt-in APIs and future flags while still on v7, you should be able to update to React Router v8 with minimal changes.」

**边界与代价**：

- 过渡期代码里新旧 API 并存，需要团队纪律（「新代码必须走已开启的 flag」），否则 major 到来时技术债更重；
- flag 数量本身是认知负担（v2 有 `v2_*`/`v3_*` 两代十余个 flag），文档必须维护「哪些已默认」的矩阵；
- 启示（高频追问）：大版本升级的风险应前置到 minor 里消化，major 发布日应是「最安静的一天」。React 的 StrictMode 双执行检测、Next.js 的 codemod 迁移都是同一思想的不同实现。

### 3.4 React Router v8 变化要点（2026-06-17）

**结论**：v8 是年度 major 节奏的第一个版本（官方宣布自 v8 起每年一个 major），变化集中在基线上移与 flag 转正——在 v7 时代开齐 future flags 的项目几乎无感。

| 变化 | 内容 | 说明 |
| --- | --- | --- |
| 基线 | Node ≥ 22.22.0、React ≥ 19.2.7、Vite ≥ 7 | 注意是 22.22.0 这个具体小版本号起 |
| ESM-only | 包以 ESM 发布，tsconfig target/lib 提到 ES2022 | CJS 构建移除，是老构建链的硬断点 |
| react-router-dom 移除 | 从 `react-router` 导入；DOM 专用 API 从 `react-router/dom` | 它只是 v6→v7 的过渡镜像包，v8 无 8.x 版本 |
| `v8_*` flags 转默认 | `v8_middleware`、`v8_viteEnvironmentApi`、`v8_trailingSlashAwareDataRequests`、`v8_passThroughRequests` | 四个 flag 在 v8 移除并转为默认行为；middleware 恒开 |
| splitRouteModules 转顶层配置 | `v8_splitRouteModules` 升为顶层 `splitRouteModules` 配置项，默认开启 | 可设 `"enforce"` 强制全部路由可拆分 |
| 治理 | 年度 major；RR v6 与 Remix v2 EOL；RR v7 仍收安全更新 | 官方原话「no longer be receiving security updates」 |
| Agent 友好 | 文档随 node_modules 分发；`create-react-router` 安装官方 Agent Skill（可退出） | 2026 年的新变量（Newsletter #44） |

**边界与代价**：升级的最大风险不在 API 而在基线——Node/React/Vite 三个基线必须先在 v7 上到位（如 Vite 7+ 需要 `future.v8_viteEnvironmentApi`）；middleware 转默认意味着请求管线行为变化，用 `react-router-serve` 的项目无感、自托管服务器的项目要核对中间件链。Vite 环境与插件层细节见 [Vite 与工程化](vite-and-engineering.md)。

---

## 4. Remix v2 EOL：意味着什么与怎么迁

### 4.1 EOL 的确切含义

**结论**：EOL ≠「不能用」。v2 的代码与构建产物照常运行，但官方停止发布安全补丁——已知漏洞不再修。对一个网络可达的 SSR 框架，这是生产安全风险，不只是技术债。

**机制**（三段式时间线）：

| 阶段 | 时点 | 特征 |
| --- | --- | --- |
| 维护模式 | 2025-07-25（2.17.0） | 只修 bug 不加功能；不再创建新应用（create-remix 重定向） |
| 停止发布 | 维护期 | 版本线停在 2.17.x（据 npm 注册表数据，最后发布 2.17.5，2026-06-01） |
| EOL | 2026-06-17（随 RR8 官宣） | 安全更新也停止：「no longer be receiving security updates」 |

**边界与代价**：

- 判断「必须升」的标准是安全而非功能：一旦出现影响 v2 的公开 CVE 且补丁只发在 v7/v8 线（v7 线自身也持续发安全修复），停留在 v2 等于带着已知漏洞上线；
- 参照系：2025-12 的 React `react-server-dom-*` 反序列化 RCE（CVE-2025-55182，CVSS 10.0）证明了「框架层漏洞 + 不再更新的框架」的现实代价——机制与教训见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 第 8.3 节；
- EOL 只约束官方支持；社区 fork 是可能的，但意味着自行承担安全响应与升级跟进。

### 4.2 官方升级路径

**结论**：官方路径是「先开齐 future flags，再跑 codemod」，目标是把 v2 → RR7 变成一次 boring upgrade；RR7 → RR8 则几乎只剩基线升级。

```bash
# ① 在 v2 应用里开启全部 future flags（v3_singleFetch、v3_routeConfig、v3_fetcherPersist、v3_lazyRouteDiscovery 等）
# ② 跑官方 codemod（覆盖依赖改名、脚本改名、entry 改名等大部分步骤，提交前先 commit 以便回退）
npx codemod remix/2/react-router/upgrade
# ③ npm install 后按 4.3 清单逐项核对
```

### 4.3 迁移要点清单（v2 → RR7，官方升级指南口径）

前置：Node ≥ 20、React/react-dom ≥ 18；先开齐全部 future flags。

| 类别 | Remix v2 | React Router v7 |
| --- | --- | --- |
| 依赖改名 | `@remix-run/react` → `react-router`；`@remix-run/node` → `@react-router/node`；`@remix-run/dev` → `@react-router/dev`；`@remix-run/serve` → `@react-router/serve`（其余 `@remix-run/*` 同规则改名） | 通用 API（`redirect`/`json` 等）收口到 `react-router` 单包，运行时专属 API 仍留运行时包 |
| 脚本改名 | `remix vite:dev` → `react-router dev`；`remix vite:build` → `react-router build`；`typecheck` → `react-router typegen && tsc` | `react-router-serve` 命令不变 |
| 路由配置 | 文件约定或 `v3_routeConfig` | `app/routes.ts` 统一入口（`flatRoutes()` 保留文件约定；配置式路由为默认形态） |
| 应用配置 | `vite.config.ts` 里 `remix({ ssr: true, ... })` 的选项 | 新建 `react-router.config.ts` 导出 `{ ssr: true } satisfies Config` |
| Vite 插件 | `vitePlugin as remix`（`@remix-run/dev`） | `reactRouter`（`@react-router/dev/vite`），并移除 vite 配置中的 future flags |
| entry.server | `RemixServer`（`@remix-run/react`） | `ServerRouter`（`react-router`） |
| entry.client | `RemixBrowser` | `HydratedRouter`（`react-router/dom`） |
| 类型 | `@remix-run/node` 全局类型 | `.react-router/types` + typegen；tsconfig include `.react-router/types/**/*` 并设 `rootDirs` |
| context | `AppLoadContext`（全局声明合并） | 先用 module augmentation 兼容，再逐路由迁到 `Route.LoaderArgs`/`Route.ActionArgs` 的 `context`（typegen 生成） |

`AppLoadContext` 的两段式迁移（官方推荐姿势）：

```ts
// env.ts —— 第一段：按 v2 习惯声明，存量 loaders 继续用 LoaderFunctionArgs
declare module "react-router" {
  interface AppLoadContext { db: Database; }
  interface LoaderFunctionArgs { context: AppLoadContext; }
  interface ActionFunctionArgs { context: AppLoadContext; }
}
export {};

// 逐路由迁移到 typegen 之后，删除上面的临时增强：
import type { Route } from "./+types/my-route";
export function loader({ context }: Route.LoaderArgs) {
  // context: { db: Database } —— 由 typegen 按路由生成，类型精确到字段
}
```

**边界与代价**：

- Single Fetch 是迁移中行为差异最大的一项：一次导航的多个 loader 请求合并为一个，loader 可直接返回裸 Promise（随流式渲染下发，`json`/`defer` 工具随之 deprecated），`headers`/`meta`/`useLoaderData` 的类型签名有调整——开 `v3_singleFetch` 后要预留类型修正时间；流式下发机制见 [SSR、水合与流式渲染](ssr-hydration-and-streaming.md)；
- 社区迁移失败三巨头是「wrong mode / missing plugin / stale Remix imports」：忘了换 Vite 插件、`@remix-run` 残留导入、配置没搬——codemod 跑完后全局搜 `@remix-run` 与 `remix vite` 前缀；
- 完整分步与 diff 以官方指南为准：<https://reactrouter.com/upgrading/remix>。

---

## 5. Remix 3：不基于 React 的全新框架

### 5.1 定位与起点

**结论**：Remix 3 不是 Remix v2 的下一版，而是一个以「Remix」命名的新框架：不基于 React（从 Preact fork 起步、目标自有组件模型），目标是全栈单包。节点：2025-05-28 公告（《Wake up, Remix!》）→ 2026-04-30 beta preview → 2026-08-31 RC → 2026-10-01 3.0.0 stable（Remix Jam 前夜 shipped，官方渠道 Newsletter #47、博客无单独 GA 文）；截至 2026-11 npm latest 为 3.3.0。

三条官方原文作为定位证据：

- 「That means no critical dependencies, not even React. We're starting with a fork of Preact... we're building our own component model that feels closer to the web than anything we've seen before.」（Wake up, Remix!，2025-05-28）
- 「This is still a pre-release. It is not production ready yet.」（Remix 3 Beta Preview，2026-04-30）
- 「React Router is our React meta-framework, and we're taking Remix in a different direction.」（React Router v8 博客，2026-06-17）

**边界**：「Preact fork」是 2025-05 公告时的起步描述；beta 产物并不直接以 `preact` 为 npm 依赖（`remix@3.0.0-beta.*` 无该依赖）。把它理解为「自有渲染层的演化起点」更准确——面试里不要把「Remix 3 基于 Preact」说死。

### 5.2 六原则

**结论**：官方在《Wake up, Remix!》列出六条开发原则（2025-10 Remix Jam Recap 亦逐条复述），Remix 3 的 API 设计决策都能回溯到它们。

| 原则（官方原文） | 一句话解读 |
| --- | --- |
| Model-First Development | 为 LLM 优化源码/文档/工具链/抽象；同时为「产品内使用模型」提供抽象——「AI 能预测的框架」是显式设计目标 |
| Build on Web APIs | Web API + JavaScript 是唯一的全栈生态；共享抽象减少人与机器两端的上下文切换 |
| Religiously Runtime | 坚持运行时优先：API 设计不依赖 bundler 与编译期约定（对照：RSC 的 `'use client'` 边界正是编译期约定） |
| Avoid Dependencies | 外部包被视为临时方案，「the goal is zero」 |
| Demand Composition | 抽象必须单一职责、可独立工作、可替换 |
| Distribute Cohesively | 以单一 `remix` 包整体发行，内部保持可组合 |

**追问：Model-First 是噱头吗？** 从 API 形状看不是：组件状态用普通变量 + 显式更新命令（渲染原因写在代码页面上，不需要脑内模拟 reconciler 规则）、路由集中在 routes、控制器返回标准 `Response`——每一条都对应「LLM 不用模拟构建管线就能预测输出」。它是否真成立，要等 stable 后生产案例的检验（官方已把自家的 Remix Store 从 React Router 7 迁到 Remix 3 作为首个标杆，见 Newsletter #47）。

### 5.3 零依赖与 unbundling 的资产模型

**结论**：Remix 3 的资产模型是「运行时即真相源」：没有围绕 bundler 的编译期语义，`import` 语句没有特殊含义；发行侧以单一 `remix` 伞包收口，内部由单一职责的小包组成。

官方原文（Beta Preview）：「The runtime is the source of truth... There are no special semantics around `import` statements.」；「Remix 3 is built from small, composable packages that can stand on their own. But when you're building an app, you shouldn't have to spend your time stitching together a dozen unrelated dependencies.」

**边界与代价**：

- unbundling 交换掉的是编译期优化空间（tree-shaking、编译时变换）；在 HTTP/2+ 与细粒度原生 ESM 下可行，但「不依赖 bundler」对大型应用的加载策略是新课题；
- 零依赖的隐含承诺范围极大——框架自带数据库驱动、UI 组件库（Reach UI 复活）、会话、认证、上传、测试等；GA 前的成熟度是主要风险；
- 全栈范围的自我描述（Beta Preview）：「Not just routing. Not just rendering. Not just data. The whole thing: routes, request handlers, responses, middleware, sessions, auth, forms, uploads, assets, data and database management, UI components, theming, networking, tests ... everything.」

### 5.4 frames 与 hydrated()

**结论**：Remix 3 的两个招牌原语把「服务端所有权」做成 UI 单位：**frames** 是「带 src 的服务端渲染 UI」，可被客户端独立加载/导航/重载；**hydrated()** 是选择性水合的声明（对应 React 世界的 `'use client'`）。

官方原文（Beta Preview）：「A frame is server-rendered UI with a `src`. The client can load it, navigate it, or reload it independently while the server keeps rendering HTML. It's server/client communication that feels like the web: URLs, requests, responses, and markup instead of a separate RPC layer.」

与既有机制对照：

| 机制 | 粒度 | 通信形态 | 归属 |
| --- | --- | --- | --- |
| iframe | 整文档 | postMessage | 浏览器原生 |
| RSC Payload | 组件树 | 序列化协议 | React |
| Remix 3 frame | 页面内区域（fragment） | URL/请求/响应/markup | Remix 3 |
| hydrated() | 组件 | 声明「这段在客户端执行」 | Remix 3（类比 `'use client'`） |

直觉例子：购物车角标是「server-owned cart fragment」，页面其余部分导航时它不跟着重取。这与 [SSR 与 Server Components](../react/ssr-and-server-components.md) 中「按边界做局部更新」的思路同源，但通信形态回到「URL + markup」而不是 RPC。

### 5.5 双线并行；v2 → Remix 3 是重写

**结论**：两条产品线各自演进、互为保险：React Router 是 React 世界的 meta-framework（官方列举其驱动 Shopify、X.com、GitHub、ChatGPT、Linear 等生产应用；开放治理；年度 major），Remix 3 是团队对「不押注 React」方向的独立下注。**Remix v2 应用没有通往 Remix 3 的迁移路径——官方升级指南把 v2 指向 React Router 7，而非 Remix 3；v2 → Remix 3 是重写。**

```mermaid
flowchart LR
    V1["Remix v1<br/>2021-11-22 GA"] --> V2["Remix v2<br/>2023-09-15"]
    V2 -->|"2024-05 改道<br/>up-merge"| RR7["React Router v7<br/>2024-11-22 Framework Mode"]
    RR7 --> RR8["React Router v8<br/>2026-06-17 · React 路线现役"]
    V2 -->|"2025-05 重新立项<br/>非 React 全新框架"| R3["Remix 3<br/>2026-04-30 beta → 08-31 RC → 10-01 stable"]
    V2 -.->|"2026-06-17 EOL<br/>无安全更新"| EOL["停止支持"]
```

依据：

- 官方从未提供 v2 → Remix 3 的迁移工具或指南；v2 的官方出口只有 RR7（codemod，见 4.2）；
- 技术上不可平滑迁移：渲染层从 React 换成自有运行时（组件模型、状态模型不同），路由/请求/资产模型全部重造（Fetch API routes、frames）；
- 官方口径直白：「This isn't just a new version, it's a new direction.」——new direction，不是 next version。

---

## 6. 选型与升级决策

**结论**：2026 年末的决策树很简单：React 全栈新项目选 React Router v8（求稳选 v7，它仍收安全更新）；存量 Remix v2 尽快迁 RR7/8（安全 SLA 驱动）；Remix 3 保守评估（3.0.0 已 stable 但生态尚新，先小规模试点）；要成熟 RSC 生态看 Next.js。

| 情形 | 建议 | 理由 |
| --- | --- | --- |
| 新 React 全栈项目 | RR8 Framework Mode | 官方现役、年度 major、Remix 哲学的完整继承者 |
| 已有 RR6 项目 | 升 v7 → 开齐 future flags → 升 v8 | 升级路径官方目标是 boring |
| 存量 Remix v2 | 立即规划迁移（4.2/4.3） | EOL 后无安全更新，CVE 是硬风险 |
| 探索 RSC / 要成熟生态 | Next.js App Router | RSC 生态最成熟；RR 的 RSC 仍是 unstable |
| 想评估 Remix 3 | stable + 小型试点 | 3.0.0 已 stable（2026-10）但生态尚新；观察生产案例、招聘信号与 minor 节奏后再扩大采用 |
| 团队与招聘 | React Router / React 路线人才池最大 | Remix 3 要求掌握非 React 组件模型的新学习成本 |

（与 Next.js 的逐项对比展开见 [Remix vs Next.js 选型](remix-vs-nextjs-selection.md)。）

---

## 7. 高频追问集

**Q1：现在开新项目，还该用 Remix 吗？**
期望答案：先分清术语——「Remix v2」已 EOL，不选；React 全栈项目的现役答案是 React Router v7/8 Framework Mode（它就是 Remix v2 的技术续作，loader/action/嵌套路由/渐进增强全在）；Remix 3 与 React 无关，不能当 v2 的升级目标。加分点：说出三模式（Declarative/Data/Framework）与「v7 仍收安全更新、v8 起年度 major」。

**Q2：Remix v2 应用必须升级吗？什么时候必须？**
期望答案：功能上不必——v2 应用照常运行；但 2026-06-17 起无安全更新，出现影响 v2 的公开 CVE 且补丁只发新线时就必须升级（此时升级是安全事件响应，不是技术优化）。正确姿势是提前按官方路径迁：开齐 future flags → `npx codemod remix/2/react-router/upgrade`，把安全风险前置。

**Q3：Remix 3 值得押注吗？**
期望答案：3.0.0 已 stable（2026-10-01，Remix Jam 前夜 shipped）但生态尚新、生产案例少（官方 Remix Store 从 RR7 迁到 Remix 3 是首个标杆）、要求团队掌握非 React 组件模型——生产项目不应贸然押注；作为技术观察与原型值得，六原则与 frames 代表了「后 React」方向一次严肃的尝试。给出观察清单：生产案例、招聘市场信号、minor 版本节奏（截至 2026-11 npm latest 为 3.3.0）、与 React Router 的团队资源分配。

**Q4：为什么官方把 Remix 合并进 React Router？**
期望答案：两个官方原话级理由——① 两项目高度相似，v2 已是 React Router 的薄包装，「maintaining two projects unnecessarily split our user base and slowed our productivity」；② 团队对 React 近年方向不满，「Remix either needed to conform to or compete with its core dependency」。up-merge 到 RR7 解决前者；把「Remix」名字留给非 React 的 Remix 3 解决后者。两者是同一焦虑的两个解，而不是「Remix 失败了」。

**Q5：future flags 设计对大版本升级有什么启示？**
期望答案：把 breaking change 拆成 minor 里可逐个 opt-in 的 flag，让用户在旧 major 完成迁移与验证，major 发布日只翻转默认值——风险前置、迁移可并行、回滚简单（关 flag）。代价是过渡期双轨并存与 flag 认知负担。这是 React Router「boring upgrades」口号的机制基础；可对比 React StrictMode 的双执行检测、Next.js 的版本迁移指南。

**Q6：Remix 的 loader 与 RSC 的 Server Component 有什么区别？**
期望答案：loader 是路由级数据函数，返回可序列化数据，组件树仍是普通 React 组件、全量进 bundle；Server Component 是组件级「在服务端渲染」，其代码不进 bundle、直接产出 UI 描述（Payload）。前者保持传统 SSR 模型，后者把「代码归属」也划到服务端。React Router 自身在推进 unstable 的 RSC 支持——两条路线在合流而非对立。

**Q7：「URL 即状态」的边界在哪？**
期望答案：URL 放「可分享、刷新可重现」的状态（筛选、分页、tab、选中行）；不放高频瞬态（拖拽中间态、草稿）与个人上下文（登录态快照）。机制红利：URL 是 loader 的输入，导航、分享、回退天然触发正确的取数。

**Q8：single fetch 解决了什么问题？**
期望答案：v2.9 引入（`unstable_singleFetch`）、v2.13 定名 `v3_singleFetch`：把一次导航的多个 loader 请求合并为一个（原先每 loader 一请求），loader 可直接返回裸 Promise（流式下发，`json`/`defer` 工具随之 deprecated），数据请求的 HTTP 状态码语义也更正确。它是 v2 → RR7 迁移中行为差异最大的一项。

**Q9：up-merge 是什么？对使用者意味着什么？**
期望答案：Remix v2 的代码（Vite 插件、server runtime）整体上提进 React Router 仓库，RR7 同时作为两个项目的下一个 major；使用者获得单一支持线与清晰出口（v2 → RR7 codemod），不再面对「Remix 与 React Router 功能重复但版本不同步」的局面。

**Q10：Remix 3 的 frame 是什么？解决了什么？**
期望答案：服务端渲染的、带 `src` 的页面内区域，客户端可独立加载/导航/重载它，而服务器持续渲染 HTML——通信用 URL/请求/响应/markup 而非 RPC。对应「页面某个区域（如购物车角标）独立于整页更新」的需求；与 iframe（整文档 + postMessage）和 RSC Payload（组件树序列化协议）对照记忆。

---

## 8. 参考资料

**Remix 官方博客与公告（本文时间线的主证据源）**

- 博客索引（全部日期的对照基准；注意 3.0.0 stable 的公告渠道是 Newsletter 而非博客）：<https://remix.run/blog>
- Remix v1（2021-11-22）：<https://remix.run/blog/remix-v1>；Seed Funding for Remix（2021-10-11）：<https://remix.run/blog/seed-funding-for-remix>
- React Router v7（2024-11-22）：<https://remix.run/blog/react-router-v7>
- Wake up, Remix!（2025-05-28，六原则与「not even React」）：<https://remix.run/blog/wake-up-remix>
- Remix 3 Beta Preview（2026-04-30，frames/unbundling/single package）：<https://remix.run/blog/remix-3-beta-preview>
- Remix Jam 2025 Recap（2025-10-20，六原则复述与 hydrated()/Frame 演示）：<https://remix.run/blog/remix-jam-2025-recap>
- React Router v8（2026-06-17，含 Remix v2 EOL 宣布与年度 major）：<https://remix.run/blog/react-router-v8>
- Remix Newsletter #38（up-merge 动机原话、2025 年度回顾）：<https://remix.run/newsletter/38>；Newsletter #44（RR8 摘要与 Remix 3 beta 进展）：<https://remix.run/newsletter/44>；Newsletter #47（2026-10，Remix 3.0.0 stable 与 Remix Jam 回顾）：<https://remix.run/newsletter/47>

**React Router 官方文档**

- 从 Remix v2 升级（本文 4.3 的分步依据）：<https://reactrouter.com/upgrading/remix>
- v7 → v8 升级指南（future flags 与新基线）：<https://reactrouter.com/upgrading/v7>
- Future Flags（API 开发策略）：<https://reactrouter.com/upgrading/future>
- Changelog（v7.9.0「Stable Middleware and Context APIs」条目）：<https://reactrouter.com/main/changelog>
- Middleware 文档：<https://reactrouter.com/how-to/middleware>

**Remix v2**

- v2 升级指南（v1 → v2 与 future flags 的先例）：<https://remix.run/docs/en/2.0.1/start/v2>
- v2 changelog（2.7.0/2.9.0/2.13.0/2.17.0 条目）：<https://github.com/remix-run/remix/blob/remix%402.17.0/CHANGELOG.md>

**第三方交叉核实**

- InfoQ：React Router v8 报道（ESM-only、middleware 默认、splitRouteModules 默认开启）：<https://www.infoq.com/news/2026/08/react-route-v8/>

**兄弟专题**：[Remix 常见面试题总结](summary.md)、[嵌套路由与资源路由](nested-routing-and-resources.md)、[loader/action 与数据流](loader-action-data-flow.md)、[表单、fetcher 与乐观 UI](forms-fetchers-optimistic-ui.md)、[SSR、水合与流式渲染](ssr-hydration-and-streaming.md)、[错误边界与降级](error-boundaries.md)、[Vite 与工程化](vite-and-engineering.md)、[HTTP 语义、缓存与会话](http-semantics-cache-sessions.md)、[Remix vs Next.js 选型](remix-vs-nextjs-selection.md)、[SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md)

---

## 附：一页速记

**哲学**

1. 三个约定：loader 在服务端、form 提交 URL（action）、URL 即状态——Web 标准就是框架 API。
2. 渐进增强：无 JS 也能完成业务闭环；价值在「JS 到达前可交互」，代价是基线层体验与两层心智。
3. server-first vs client-first：分歧在默认取数位置与可信边界；RSC 是第三条路（组件级服务端化）。
4. 不做框架缓存抽象，直接 HTTP 缓存（`headers` 导出 `Cache-Control`）；写后读一致靠 action 后自动 revalidate（重拉而非失效）。

**时间线**

5. 2021-11-22 v1 GA → 2022-09-13 RR6.4 data APIs → 2022-10-31 Shopify 收购 → 2023-09-15 v2 → 2024-02-20 Vite stable（2.7.0）→ 2024-04-23 single fetch flag（2.9.0）→ 2024-05 改道公告 → 2024-11-22 RR7 → 2025-05-28 Remix 3 公告 → 2025-09-12 middleware stable（7.9.0）→ 2026-04-30 Remix 3 beta → 2026-06-17 RR8 与 v2 EOL → 2026-08-31 Remix 3 RC → 2026-10-01 Remix 3.0.0 stable（Remix Jam 前夜）。
6. single fetch 版本归属：v2.9 unstable flag → v2.13 定名 `v3_singleFetch`（仍需 opt-in）。

**React Router 7/8**

7. 三模式：Declarative / Data / Framework；Framework Mode = Remix v2 的续作（up-merge，代码上提）。
8. future flags = 把 breaking change 变成可 opt-in 的小步升级；major 发布日只翻转默认（boring major）。
9. RR8：Node 22.22+ / React 19.2.7+ / Vite 7+、ESM-only、react-router-dom 移除、四个 `v8_*` flag（trailingSlashAwareDataRequests / passThroughRequests / middleware / viteEnvironmentApi）移除转默认 + `v8_splitRouteModules` 转顶层 `splitRouteModules` 配置项、默认开启；年度 major 节奏。

**EOL 与迁移**

10. EOL = 无安全更新（不是不能用）；维护模式自 2.17.0（2025-07-25）开始，版本线停在 2.17.x。
11. 迁移路径：开齐 future flags → `npx codemod remix/2/react-router/upgrade` → 依赖/脚本改名 → `routes.ts` + `react-router.config.ts` → `reactRouter()` 插件 → typegen → `ServerRouter`/`HydratedRouter` → `AppLoadContext` → `Route.LoaderArgs` 的 `context`。
12. 最大坑：基线（Node/React/Vite）与 stale Remix imports；行为差异最大的是 Single Fetch。

**Remix 3**

13. 不基于 React（Preact fork 起点）；2025-05-28 公告、2026-04-30 beta、2026-08-31 RC、2026-10-01 3.0.0 stable（截至 2026-11 npm latest 3.3.0）。
14. 六原则：Model-First Development、Build on Web APIs、Religiously Runtime、Avoid Dependencies、Demand Composition、Distribute Cohesively。
15. 运行时即真相源（无 bundler 语义）+ 单一 `remix` 伞包；frames = 带 src 的服务端 UI 片段；hydrated() ≈ `'use client'` 的 Remix 版。
16. v2 → Remix 3 没有迁移路径，是重写；v2 的官方出口是 React Router 7。

**一句话**

> Remix 的历史，是一条「把 Web 标准当框架 API」的路线如何在 React 生态里活下来、被合并、再独立的故事：技术遗产活在 React Router Framework Mode 里，名字与野心交给了一个不基于 React 的 Remix 3——面试里答这道题，第一步永远是分清你在谈哪一个「Remix」。
