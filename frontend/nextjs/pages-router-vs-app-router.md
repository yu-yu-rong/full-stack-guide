# Pages Router vs App Router：对比、迁移与取舍

> 一句话概括：Pages Router 的世界是「一个页面 = 一个数据函数 + 一次整页渲染」——数据获取收敛在 `getServerSideProps`/`getStaticProps` 这几个页面级函数里，props 注入组件树，整页水合；App Router 把粒度下放到组件：Server Component 直接 `await` 取数、文件系统嵌套布局、Suspense 边界级流式输出、只水合 client 组件。两代路由在 Next.js 16 里并存且都受支持，真正的考题不是「哪个新」，而是「范式差异是什么、迁移怎么切、各自的代价在哪」。

预计阅读时间：大约 85 分钟

所属主题：[Next.js 常见面试题总结](summary.md)

本文以 Next.js 16（2025-10-21 GA，Active LTS 为 16.x、当前 minor 线 16.4.x，截至 2026-11-30 检索）为基线，版本归属单独标注：`getServerSideProps`/`getStaticProps` 引入（9.3，2020-02）；App Router beta（13，2022-10-25）→ stable（13.4，2023-05-04）；`params`/`searchParams`/`cookies()`/`headers()` 变 Promise（15.0，2024-10-21）；fetch 与 GET Route Handler 默认不缓存（15.0）；Cache Components、proxy.ts 与 Turbopack 默认化（16.0，2025-10-21）。RSC Payload、`'use client'` 边界、水合与 Server Actions 的 React 层机制已在 [SSR 与 Server Components](../react/ssr-and-server-components.md) 详述，本文只讲 Next.js 框架层与迁移工程，机制细节交叉链接、不重复展开。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」组织。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1~2.2、3.1、5.1、9 | 两代路由各是什么、gSSP 和组件内 await 的区别、useRouter 差异 |
| 中级（1~3 年） | 全部，重点 2.3~2.6、3.2~3.4、4、5.2~5.4 | 两代取数 API 完整对照、布局模式演进、交互 API 迁移表 |
| 高级（3 年+） | 2.5~2.6、6、7 全部、8.1~8.2 | 渲染行为差异、迁移顺序与坑、缓存语义演进与争议 |
| 选型/架构 | 1.3、2.3、4、7.2、8 全部 | 并存支持现状、API 层选型、渐进迁移路线、什么时候不迁 |

目录：

1. 两代路由的定位与时间线
2. 数据获取范式对比（核心）
3. 布局与状态
4. API 层演进：API Routes、Route Handlers 与 Server Actions
5. 交互 API 差异表
6. 渲染行为差异：整页三选一 vs 组件级流式
7. 迁移策略
8. 取舍与争议
9. 高频追问集
10. 参考资料
11. 附：一页速记

---

## 1. 两代路由的定位与时间线

### 1.1 定位对照

**结论**：两代路由是同一个框架下的两套并行体系——Pages Router 是「页面为中心」的第一代模型，围绕 `pages/` 目录与页面级数据函数构建；App Router 是「组件为中心」的第二代模型，围绕 `app/` 目录、RSC 与流式构建。它们共享组件生态与构建产物，但路由解析、数据获取、布局、水合的机制完全不同。

| 维度 | Pages Router | App Router |
| --- | --- | --- |
| 目录约定 | `pages/`，文件名即路由 | `app/`，`page.tsx`/`layout.tsx` 等约定文件 |
| 数据获取 | 页面级函数：`getInitialProps`（legacy）、`getStaticProps`/`getStaticPaths`/`getServerSideProps` | 组件内直接 `await`（Server Component）、`generateStaticParams`、`use cache` |
| 数据进入 UI 的方式 | 函数返回 `props` → 注入页面组件 | 取数结果就是渲染中的变量，无中间 props 层 |
| 布局 | `_app` 全局壳 + `getLayout` HOC 模式 | root layout + 文件系统嵌套 layout，导航间保持状态 |
| `<html>`/`<head>` 定制 | `_document` + `next/head` | root layout 直接写 `<html>`/`<body>`；Metadata API |
| 端点层 | `pages/api/*`（API Routes） | `app/**/route.ts`（Route Handlers）+ Server Actions |
| 渲染粒度 | 整页三选一：静态 / 每请求 / 客户端 | 组件级：server/client 混排 + Suspense 流式 |
| 水合 | 整页全量水合 | 只水合 client 组件（见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 7.1） |
| React 版本基线 | 长期运行在 React 18 时代的服务端模型（`renderToString` 式同步渲染） | Next 16 起 App Router 运行在含 React 19.2 特性的 React Canary 上（官方博客口径） |
| 服务端模型 | React 18 之前的传统 SSR 模型：数据函数先执行完 → 整棵树渲染为 HTML | RSC + Streaming SSR + Server Functions 的组合体 |

**边界与代价**：这张表是「能力对照」，不是「优劣对照」。Pages Router 的模型更简单、更线性；App Router 的模型更强大，但引入了 server/client 边界（见 [Server 与 Client 边界](server-client-boundary.md)）与多层缓存（见 [缓存系统](caching-system.md)）两块新的复杂度。

### 1.2 引入与稳定时间线

**结论**：App Router 从 beta 到 stable 用了约七个月（2022-10 beta → 2023-05 stable），到 Next 16 时已稳定两年半以上；Pages Router 始终没有被废弃，官方多次承诺长期支持。

| 时间 | 版本 | 事件 |
| --- | --- | --- |
| 2020-02 | 9.3 | `getServerSideProps`/`getStaticProps` 引入（官方版本历史口径），取代此前的 `getInitialProps` 主流用法 |
| 2022-10-25 | 13 | `app/` 目录 beta 发布（官方博客原文："The `app` directory is currently in beta and we do not recommend using it in production yet"）；同篇明确 **"The `pages` directory will continue to be supported for the foreseeable future"** |
| 2023-05-04 | 13.4 | App Router stable（官方博客原文："Next.js 13.4 is a foundational release, marking stability for the App Router"）；FAQ 承诺 **"committed to supporting `pages/` development, including bug fixes, improvements, and security patches, for multiple major versions moving forward"**，并称两目录并用生产可用 "is supported and encouraged" |
| 2024-10-21 | 15 | 缓存默认值反转（fetch、GET Route Handler、Client Router Cache 默认不缓存）；`params`/`cookies()` 等变 Promise；App Router 用 React 19、Pages Router 可兼容 React 18（官方不推荐两版本混用） |
| 2025-10-21 | 16 | Turbopack 成为默认打包器；Cache Components（`'use cache'` 显式缓存模型）；`middleware.ts` 改名 `proxy.ts`；create-next-app 模板默认含 App Router（官方博客口径）；Node.js 最低 20.9 |

**机制**：App Router 不是「Next 13 换了个路由库」，而是把 React 18/19 的 RSC、流式、Server Functions 三项底层能力落到文件系统约定上。所以它的演进节奏跟 React 主线绑定：Next 16 官方博客明确 "The App Router in Next.js 16 uses the latest React Canary release"——App Router 的特性窗口始终比 Pages Router 靠前。

**边界与代价**：两代 API 大量同名不同义（最典型的是 `useRouter`，见第 5.1 节），并存期团队内极易混淆；这也是社区「心智负担」批评的主要来源之一（8.2）。

### 1.3 并存现状与官方口径

**结论**：Next 16 仍然完整支持 Pages Router——官方文档持续维护 `/docs/pages/` 全套章节，两目录可在同一应用并存、按路由逐页迁移；官方的推荐方向通过「默认值」而非「强制令」表达：create-next-app 新模板默认含 App Router，新特性（Cache Components、PPR、Server Actions、View Transitions 等）只在 App Router 落地。

**机制**（官方口径逐条）：

- 并存：迁移指南原文 "The `app` directory is intentionally designed to work simultaneously with the `pages` directory to allow for incremental page-by-page migration"；
- 支持承诺：13.4 FAQ 的 "for multiple major versions moving forward"（截至本文写作，官方博客与文档中没有比这更晚、更具体的 Pages Router 生命周期声明——这是需要留意的事实边界）；
- 跨路由代价：迁移指南原文 "When navigating between routes served by the different Next.js routers, there will be a hard navigation. Automatic link prefetching with `next/link` will not prefetch across routers"——并存期两个路由体系之间的链接是硬导航。

**边界与代价**：并存不是零成本的。「每个 URL 只能归一个路由体系」（`pages/` 与 `app/` 不允许同一URL 冲突），且跨体系导航退化为 MPA 式整页跳转——所以并存期要按业务边界切分路由，而不是随机混布。

**实践/追问**：面试被问「Pages Router 会被移除吗」，标准答案是「官方从未宣布废弃计划，承诺多个大版本内持续支持；但所有新增能力都在 App Router，新项目默认值已经表态」。加分点：能指出官方推荐的表达方式是 create-next-app 默认模板与特性落地位置，而非一纸「Pages 不再推荐」的声明。

---

## 2. 数据获取范式对比（核心）

### 2.1 两种范式的心智模型：页面级函数 vs 组件内 await

**结论**：Pages Router 把「取数」从组件树里拎出来，收敛到页面文件导出的几个特定函数里，执行完再把结果作为 `props` 灌回去；App Router 把「取数」放回组件树内部——Server Component 本身就是 async 函数，取数、计算、渲染在同一处完成。这是两代路由最本质的差异，其余差异大多是它的推论。

**机制**：

- Pages：`getServerSideProps`/`getStaticProps` 是**框架按约定识别的页面级函数**，只在页面文件顶层导出才生效；执行时机在组件渲染之前，产物经序列化后注入 props。页面内部拿到的永远是「已经准备好的数据」，组件树与数据源之间隔着一层函数契约；
- App：`async function Page()` 直接 `await db.products.find(id)`，取数过程参与 React 的挂起/恢复（Suspense 语义），数据不需要「先取完再渲染」，可以「边渲染边等」，慢的部分圈进 Suspense 边界随流补齐；
- 两代模型的执行时序差异直接决定了 TTFB 形态：gSSP 必须等**页面全部取数**完成才渲染整棵树，任何一个慢请求拖住整个页面；App Router 的慢取数可以被 Suspense 边界隔离成「洞」（6 章展开）。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务器
    Note over B,S: Pages Router：getServerSideProps
    B->>S: GET /products/42
    Note over S: gSSP 执行：product + reviews 全部取完<br/>→ 再渲染整棵组件树为 HTML
    S->>B: 完整 HTML + 全量页面 JS
    Note over B: 整页水合后才可交互
    Note over B,S: App Router：Server Component + 流式
    B->>S: GET /products/42
    Note over S: page 组件 await 快取数（product）<br/>Reviews 边界挂起，不拖住 shell
    S->>B: shell（标题/详情）+ Reviews 的 fallback
    Note over B: 立即绘制；reviews 随流补齐
    S->>B: RSC Payload + client 组件 chunk
    Note over B: 只水合 client 组件
```

**边界与代价**：页面级函数的「隔离」是双刃剑——好处是数据契约显式（props 就是接口）、组件保持纯函数；代价是无法组件级复用与流式。组件内 await 的代价是渲染与取数耦合，服务端组件里要克制 await 的位置（shell 必经路径上的慢 await 拖 TTFB，规则与 React 专题 2.2 相同）。

**实践/追问**：面试答「gSSP 和 Server Component 取数的区别」，先答范式（页面级函数 + props 注入 vs 组件内 await），再答时序（数据齐才渲染 vs 边渲染边等），最后答序列化边界不同（2.6）。

### 2.2 getServerSideProps vs Server Component 直接 await

**结论**：两者都解决「每次请求都要新鲜数据」，但 `getServerSideProps` 是「每次请求先执行函数、序列化 props、再渲染页面」的三步流程，Server Component 是「渲染过程中直接 await、结果即变量」的一步流程。

**机制**（`getServerSideProps` 官方参考口径）：

- 执行时机："Next.js will prerender this page on each request using the data returned by `getServerSideProps`"——每个请求执行一次；
- 返回值三选一：`props`（必须 "be serialized with `JSON.stringify`" 的可序列化对象）、`notFound: true`（返回 404）、`redirect: { destination, permanent }`；
- 请求上下文：`context` 参数携带 `req`（IncomingMessage，含 `cookies`）、`res`、`query`（含动态路由参数）、`params`、`draftMode`、`resolvedUrl`、`locale` 等；请求头通过 `req.headers` 取；
- 服务端性：官方明确 "Imports used will not be bundled for the client-side… you can write server-side code directly in `getServerSideProps`, including fetching data from your database"。

对应的 App Router 写法逐项映射：

| 关注点 | getServerSideProps | App Router |
| --- | --- | --- |
| 每次请求执行 | 导出函数即声明 | 不触发静态化即每请求执行：组件内 `await cookies()`/`headers()`，或 fetch 默认不缓存（15 起）；显式 `force-dynamic` |
| 读 cookie/header | `context.req.cookies` / `req.headers` | `await cookies()` / `await headers()`（`next/headers`，只读，15 起是异步 API） |
| 动态路由参数 | `context.params.id` | `const { id } = await params`（15 起 params 是 Promise） |
| query string | `context.query` | `searchParams`（page 的 Promise prop）或客户端 `useSearchParams()` |
| 返回 404 | `return { notFound: true }` | 调 `notFound()`（`next/navigation`） |
| 重定向 | `return { redirect: {...} }` | 调 `redirect()`（`next/navigation`） |
| 传给 UI | `props` 对象注入页面组件 | 就是渲染中的局部变量 |

**边界与代价**：

- gSSP 的 `context` 是完整 HTTP 上下文（能拿到 `req`/`res`），能力上限更高，但也更容易把业务代码写成「处理请求」而不是「渲染数据」；App Router 把能力收窄为只读的 `headers()`/`cookies()`，写响应头要去 Route Handler/proxy 层；
- App Router 的 `params`/`searchParams`/`cookies()` 全部是 Promise（15.0 破坏性变更），存量代码里同步读 `params.id` 会直接编译报错——这是迁移第一梯队要处理的点（7.4）；
- gSSP 的 props 注入意味着**整页数据都要在渲染前齐备**；App Router 可以把慢取数下沉到子组件 + Suspense，这是结构性优势，不是调参能追平的。

**实践/追问**：追问「gSSP 里能设置响应头吗」——能（`context.res`），App Router 里不能；追问「App Router 里怎么读 cookie」——`await cookies()`，注意它是只读 API，写 cookie 用 Server Action 里的 `cookies().set` 或 Route Handler。

### 2.3 getStaticProps/getStaticPaths vs generateStaticParams 与 use cache

**结论**：静态化的对应关系是 `getStaticProps` → 组件内 fetch + 缓存声明（旧模型 `cache: 'force-cache'`/`next.revalidate`，新模型 `'use cache'`），`getStaticPaths` → `generateStaticParams`；`fallback` 语义映射为 `dynamicParams`。

**机制**：

| Pages 概念 | App Router 对应 | 差异 |
| --- | --- | --- |
| `getStaticProps`（构建期取数、注入 props） | Server Component 内取数 + 缓存声明 | 取数从「页面级函数」移到「组件内」；缓存声明从「函数返回值字段」（`revalidate`）移到「fetch 选项/段配置/`use cache`」 |
| `getStaticProps` + `revalidate: 60`（ISR） | `fetch(url, { next: { revalidate: 60 } })` 或段配置 `export const revalidate = 60`（旧模型）；`'use cache'` + `cacheLife`（Cache Components） | 机制细节见 [渲染策略详解](rendering-strategies.md) 4 与 [缓存系统](caching-system.md) |
| `getStaticPaths` 返回 `paths` | `generateStaticParams` 返回参数对象数组 | 返回结构不同：`[{ id: '42' }]`，不是 `{ params: { id: '42' } }` |
| `fallback: true`（未列出参数按需生成 + 客户端 fallback 渲染） | `dynamicParams` 默认 `true`（按需生成，无 fallback UI 阶段） | 官方迁移指南：`fallback: 'blocking'` 不再单列，"its difference from `true` is negligible with streaming" |
| `fallback: false`（未列出的 404） | `export const dynamicParams = false` | 语义一致 |
| `getStaticProps` 的 `notFound`/`redirect` 返回值 | `notFound()`/`redirect()` 调用 | 从「函数返回值」变「命令式调用」 |

```jsx
// pages/products/[id].js —— Pages Router 静态化
export async function getStaticPaths() {
  const featured = await db.products.listFeatured();
  return {
    paths: featured.map((p) => ({ params: { id: String(p.id) } })),
    fallback: 'blocking',   // 未预渲染的 id：首次请求时 SSR，随后缓存
  };
}

export async function getStaticProps({ params }) {
  const product = await db.products.find(params.id);
  if (!product) return { notFound: true };
  return { props: { product }, revalidate: 60 };   // ISR：60 秒后台再生
}
```

```tsx
// app/products/[id]/page.tsx —— App Router 静态化（Cache Components 模型）
import { cacheLife, cacheTag } from 'next/cache';

async function getProduct(id: string) {
  'use cache';                    // 显式声明缓存：不碰 cookies()/headers() 即可参与预渲染
  cacheTag(`product-${id}`);      // 按需失效：revalidateTag(`product-${id}`)
  cacheLife('hours');             // 缓存档位
  return db.products.find(id);
}

export async function generateStaticParams() {
  const featured = await db.products.listFeatured();
  return featured.map((p) => ({ id: String(p.id) }));
}
// dynamicParams 默认 true：未列出的 id 按需生成（等价 fallback: 'blocking'）
// export const dynamicParams = false 则等价 fallback: false
```

**边界与代价**：

- 旧模型（未启用 cacheComponents）的静态/动态判定是**隐式**的——「没触碰动态 API 就静态」，fetch 缓存默认值还经历了一次反转（13/14 默认 `cache: 'force-cache'` → 15 起默认不缓存，官方迁移指南在 13 时代明确写过 "App Router `fetch()` defaults to `cache: 'force-cache'`"）。迁移时最危险的是静默回退：依赖旧默认缓存的页面不报错，只是悄悄变成每请求取数（8.1 展开）；
- Cache Components 模型（16）把判定翻转为「默认动态、`'use cache'` 显式缓存」，`dynamic`/`revalidate`/`fetchCache` 段配置随之退场——同一份代码在两种模型下的静态判定结果可能相反；
- `generateStaticParams` 的取数发生在构建期：数据源必须在构建环境可达，且数据量大时直接拖长构建。

**实践/追问**：追问「fallback: 'blocking' 去哪了」——答「streaming 之下它与 true 的差异可忽略，官方收编为 `dynamicParams: true`」；追问「ISR 还在吗」——在，旧模型 `revalidate` 段配置仍在，新模型用 `'use cache'` + `cacheLife` 表达（机制见 [渲染策略详解](rendering-strategies.md)）。

### 2.4 getInitialProps：历史包袱

**结论**：`getInitialProps` 是 9.3 之前唯一的取数通道，现在是官方明确点名的 legacy API；它同时具备「整页级 + 双端执行 + 禁用静态优化」三个时代局限，App Router 完全不支持它。

**机制**（官方参考口径）：

- 执行位置："can only be used in `pages/` top level files, and not in nested components"——只挂在页面（及 `_app`）顶层，组件级取数不存在；
- 执行时机："For the initial page load, `getInitialProps` will run on the server only. `getInitialProps` will then also run on the client when navigating to a different route"——首载在服务端、客户端导航时**又在客户端执行一次**，一次取数逻辑要保证两端行为一致；
- 序列化限制："Ensure the returned object from `getInitialProps` is a plain `Object`, and not using `Date`, `Map` or `Set`"；
- 安全提示：官方明确 props 会出现在初始 HTML 里供水合使用，"Make sure that you don't pass any sensitive information"；
- 官方态度："**`getInitialProps` is a legacy API. We recommend using `getStaticProps` or `getServerSideProps` instead**"。9.3（2020-02）拆出 gSP/gSSP 就是为了把「每次请求执行」和「构建期执行」分成两个语义清晰的函数。

**边界与代价**：

- 它在 `_app` 中使用时会关闭自动静态优化，整站退化为每请求执行——历史项目性能问题的高发原因；
- 迁移指南对它的处理只有一句 "getServerSideProps, getStaticProps and getInitialProps have been replaced with a simpler API"——App Router 没有一对一迁移路径，组件内 await 就是替代品；重度依赖 `getInitialProps`（比如在 `_app` 里做全局鉴权）的存量项目，迁移前要先把这些逻辑拆到 layout/中间件层。

**实践/追问**：面试问「为什么说 getInitialProps 是包袱」，按三层答：API 设计层面（一个函数同时承担 SSG/SSR/CSR 导航三种语义，只能靠运行时行为区分）、性能层面（在 `_app` 使用即禁用静态优化）、架构层面（页面级、不可组合、App Router 无对应物）。

### 2.5 同一商品详情页的两代完整写法对照

**结论**：把「商品详情页（含个性化评论区）」在两代各写一遍，所有范式差异（取数位置、props 层、慢取数处理、头部标签、404/cookie 读取）都有具体着落。

**Pages Router 版**：

```jsx
// pages/products/[id].js
import Head from 'next/head';

export default function ProductPage({ product, reviews }) {
  return (
    <>
      <Head>
        <title>{product.name}</title>
        <meta name="description" content={product.summary} />
      </Head>
      <main>
        <h1>{product.name}</h1>
        <ReviewList reviews={reviews} />
      </main>
    </>
  );
}

export async function getServerSideProps({ params, req }) {
  // 直连 DB：这里的 import 不会进客户端 bundle（官方口径）
  const product = await db.products.find(params.id);
  if (!product) return { notFound: true };
  // 透传用户 cookie 才能取到个性化数据：只能手动转发请求头
  const res = await fetch(`${process.env.API_ORIGIN}/products/${params.id}/reviews`, {
    headers: { cookie: req.headers.cookie ?? '' },
  });
  if (res.status === 401) return { redirect: { destination: '/login', permanent: false } };
  const reviews = await res.json();
  return { props: { product, reviews } };   // 必须能过 JSON.stringify
}
```

**App Router 版**：

```tsx
// app/products/[id]/page.tsx
import { Suspense } from 'react';
import { notFound } from 'next/navigation';
import type { Metadata } from 'next';
import Reviews from './reviews';        // server 组件，慢取数随流补齐

export async function generateMetadata({ params }): Promise<Metadata> {
  const { id } = await params;          // 15 起 params 是 Promise
  const product = await db.products.find(id);
  return { title: product?.name ?? '商品不存在' };
}

export default async function ProductPage({ params }) {
  const { id } = await params;
  const product = await db.products.find(id);   // 组件内直连 DB，无中间 props 层
  if (!product) notFound();                     // 等价 return { notFound: true }
  return (
    <main>
      <h1>{product.name}</h1>
      <Suspense fallback={<ReviewsSkeleton />}>
        <Reviews productId={id} />
      </Suspense>
    </main>
  );
}
```

```tsx
// app/products/[id]/reviews.tsx —— 慢取数独立成边界，不拖住 shell
import { cookies } from 'next/headers';

async function fetchReviews(id: string) {
  const cookie = (await cookies()).toString();   // 15 起异步 API，只读
  return fetch(`${process.env.API_ORIGIN}/products/${id}/reviews`, {
    headers: { cookie },                          // 15 起默认 no-store，每请求真实取数
  }).then((r) => r.json());
}

export default async function Reviews({ productId }: { productId: string }) {
  const reviews = await fetchReviews(productId);
  return <section>{/* 渲染评论；「写评论」按钮才是 client 组件 */}</section>;
}
```

**逐项对照**：

| 关注点 | Pages Router | App Router |
| --- | --- | --- |
| 取数位置 | 页面文件导出的 `getServerSideProps` | `page.tsx`/`reviews.tsx` 组件体内 |
| 数据进入 UI | `props: { product, reviews }` 注入 | 局部变量直接用；子组件各自取数 |
| 慢取数（reviews） | 拖住整个页面的 TTFB | 圈进 Suspense，shell 先发、随流补齐 |
| 读用户 cookie | 手动从 `req.headers.cookie` 转发 | `await cookies()`（只读上下文） |
| 404 / 重定向 | 返回值对象 `{ notFound }`/`{ redirect }` | 调 `notFound()`/`redirect()` |
| `<head>` | 每页手写 `next/head` | `generateMetadata` 导出（或 `metadata` 常量） |
| 交互组件 | 整页都在 client bundle | 只有标了 `'use client'` 的叶子（如「写评论」按钮）进 bundle |

**边界与代价**：App 版的「组件内取数」让 page 组件不再是纯展示组件——取数逻辑的复用要靠抽函数（如 `getProduct`）而不是抽组件；同时 server 组件里每个 `await cookies()` 都会把这条路由推向动态渲染，静态诉求的页面要避免（判定规则见 [渲染策略详解](rendering-strategies.md) 2）。

**实践/追问**：这组对照是面试「讲讲两代路由差异」的最佳展开素材——先摆代码，再按表逐行讲，最后落到「props 层的消失」和「流式边界」两个结构性收益。

### 2.6 序列化边界：两代口径不同

**结论**：Pages Router 的 props 序列化是严格的 JSON 口径；App Router 跨 server/client 边界的 props 是 RSC 序列化口径，白名单明显更宽（`Date`/`Map`/`Set`/`Promise`/`BigInt` 都能过）。同一段数据在两代的「能不能传给页面」答案可能不同。

| 维度 | Pages Router（gSSP/gSP props） | App Router（跨 `'use client'` 边界的 props） |
| --- | --- | --- |
| 口径 | 官方要求 "could be serialized with `JSON.stringify`" | RSC Payload 序列化（react.dev serializable types 清单） |
| `Date` | ❌（`JSON.stringify` 丢时区语义，`getInitialProps` 文档点名禁用 `Date`/`Map`/`Set`） | ✅ |
| `Map`/`Set`/`BigInt` | ❌ | ✅ |
| `Promise`（服务端创建、客户端 `use()` 接收） | ❌ | ✅（「把慢取数摘出 shell」的官方姿势） |
| 函数 | ❌ | ❌（Server Function 引用除外） |

**机制**：Pages 的 props 要写入初始 HTML 并在客户端水合时原样恢复，只能走 JSON；App Router 的 RSC Payload 是专门的序列化协议，宽口径是协议能力的一部分（清单与机制见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 4.3）。

**实践/追问**：迁移时这是「隐藏收益」——存量代码里为过 JSON 序列化做的 `createdAt.toISOString()` 手工转换、数组化 Map 等套路可以逐步拆除；但要警惕反向误解：宽口径只覆盖 **server→client 的 props**，Server Action 的参数/返回值仍按白名单走（函数/类实例不能传）。

---

## 3. 布局与状态

### 3.1 _app 全局壳 vs root/嵌套 layout

**结论**：Pages Router 的全局 UI 只有一个挂点——`pages/_app.js` 包住所有页面，全局 Provider、全局样式、页面布局都要挤进这一个文件；App Router 把「壳」变成文件系统的层级：root layout 必须定义 `<html>`/`<body>`，每一层目录都可以有自己的 layout，天然嵌套。

**机制**：

- `_app` 接收 `{ Component, pageProps }`，是整站唯一的包裹层；页面级的差异化布局只能靠 `_app` 里读配置（`Component.getLayout`）实现；
- App Router 的 layout 是**目录级约定**：`app/layout.tsx` 是 root layout（官方迁移指南："The root layout must define `<html>` and `<body>`"），`app/blog/layout.tsx` 只包住 `app/blog/**`；官方对导航行为的承诺（13 博客原文）："On navigation, layouts preserve state, remain interactive, and do not re-render"；
- 并存期的关键坑（迁移指南原文）："Styles in `app/layout.tsx` will **not** apply to `pages/*`"——root layout 的全局样式管不到还没迁移的 Pages 页面。

**边界与代价**：`_app` 是单点——任何一页要不同布局都要经过它；嵌套 layout 是分治——但「层级即结构」意味着布局结构和目录结构绑定，纯视觉上的包裹（不跟随路由层级的）要用路由组（机制见 [App Router 与导航机制](app-router-and-navigation.md)）。

**实践/追问**：迁移 `_app` 的标准动作是「全局 Provider 抽成 `'use client'` 薄壳组件、放进 root layout，children 从服务端树穿进来」（Provider 本身不能是 server 组件，官方迁移指南明确 "React Context providers must be moved into a Client Component"；边界机制见 [Server 与 Client 边界](server-client-boundary.md)）。

### 3.2 getLayout HOC 模式 vs 文件系统嵌套布局

**结论**：Pages Router 时代为了「布局不重挂载」发明了 `getLayout` 静态属性模式——它是对 `_app` 单点模型的补丁；App Router 的嵌套 layout 从机制上取代了这个模式。

**机制**：

```jsx
// Pages Router：getLayout 模式
// pages/_app.js
export default function MyApp({ Component, pageProps }) {
  const getLayout = Component.getLayout ?? ((page) => page);
  return getLayout(<Component {...pageProps} />);   // 布局由页面自己声明
}

// pages/products/[id].js
ProductPage.getLayout = function getLayout(page) {
  return <ProductLayout>{page}</ProductLayout>;
};
```

- `getLayout` 能保住布局状态的原理是 React 调和语义：`_app` 每次导航都重渲染，但只要布局组件的**类型和位置**在两次渲染间保持一致（同一个 `getLayout` 函数引用），React 就不会卸载它——布局里的输入框焦点、滚动位置得以保留；跨到另一个布局则必然重挂载；
- App Router 里同样的诉求就是写一个 `layout.tsx`：布局在导航间不重渲染、不丢状态是框架承诺（3.1 引文），不需要任何模式补丁；布局的「层级切换」（比如详情页从全局布局切到沉浸式布局）通过把它放进不同目录层级表达。

**边界与代价**：`getLayout` 把布局决策耦合在页面组件上（静态属性挂载），类型支持要额外声明；嵌套 layout 的代价是布局与目录绑定，且布局嵌套链上的每层都是 RSC 渲染的一部分——「页面专属布局」放错层级会导致整段子树重渲染（导航级布局机制见 [App Router 与导航机制](app-router-and-navigation.md)）。

### 3.3 _document 定制 vs `<html>` 标签约定

**结论**：Pages Router 用 `pages/_document.js` 定制文档结构（`<html>` 属性、`<body>` class、字体预加载等），它只在服务端运行、没有交互；App Router 用 root layout 直接写 `<html>`/`<body>`，`_document` 被整体取消。

**机制**：

| 定制点 | Pages Router | App Router |
| --- | --- | --- |
| `<html lang>`、`<body>` class | `_document.js` 里改 `Html`/`Body` 组件属性 | root layout 直接写 JSX 标签 |
| head 内固定标签（字体、图标） | `_document` 的 `<Head>` | root layout 的 `<head>`（React 19 支持组件树提升 head 标签）+ Metadata API |
| 错误页 | `_error.js` / `pages/404.js` | `error.js` / `not-found.js`（按段粒度，迁移指南口径） |
| 每页动态 head | 每页写 `next/head` | `metadata`/`generateMetadata` 导出 |

**边界与代价**：`_document` 里做过的「全局脚本注入」（统计、埋点）在 App Router 要换成 root layout 里的 `<Script>`；`_document` 不参与水合，而 root layout 是 RSC 树的一部分——把本该静态的东西放进 root layout 会影响整条路由的渲染路径，迁移时注意区分「文档结构定制」和「全局 UI」。

### 3.4 状态保留行为差异

**结论**：两代路由在导航间的状态保留规则完全不同：Pages 默认每次导航整页重渲染（连 `_app` 都重跑），状态保留靠 React 类型一致的技巧（3.2）；App Router 的默认行为就是「共享布局与 server 树保持、client 叶子局部更新」。

**机制**：

- Pages：导航 = 新页面的 gSSP/gSP 执行 → 新 props → `_app` 以新 `Component` 重渲染。兄弟页面共享的 `_app` 层组件（Provider、全局导航）因类型一致而保留；页面组件必然重建。另外官方 useRouter 文档明确：导航到同一页面不会重置组件状态，要手动 `key={router.asPath}`；
- App：导航按段级 diff——URL 变化只命中变化的最低层级段，其上的 layout 与 server 组件树不重渲染；`router.refresh()` 则是反向操作：重新请求当前路由的 RSC Payload、重渲染 server 组件但**保留 client 状态**（官方 useRouter 参考口径："Merges the updated RSC payload without losing client state/scroll… This clears the Client Cache for the current route, but does not invalidate the server-side cache"）。

**实践/追问**：这是迁移后最容易「意外感知」的差异——Pages 里靠 `_app` 重渲染「顺便」重置的全局状态（比如导航时清搜索词），App Router 下不再自动发生，要显式管理；反过来，`router.refresh()` 的「保 client 状态刷新 server 数据」是 Pages 时代做不到的能力。

---

## 4. API 层演进：API Routes、Route Handlers 与 Server Actions

**结论**：三者不是互相替代，而是「对外端点」与「内部 RPC」的分工：`pages/api` 是 Pages 的对外端点，`route.ts` 是 App 的对外端点，Server Actions 是 App 里组件树专用的服务端函数。选择标准一句话：**这个端点有没有第二个消费方**。

| 维度 | `pages/api/*`（API Routes） | `app/**/route.ts`（Route Handlers） | Server Actions（`'use server'`） |
| --- | --- | --- | --- |
| 归属路由体系 | Pages Router | App Router | App Router 专属 |
| 编程模型 | Node.js `req`/`res`（IncomingMessage/ServerResponse） | Web 标准 `Request`/`Response` | async 函数，参数/返回值自动序列化 |
| 调用方 | 任意 HTTP 客户端 | 任意 HTTP 客户端 | 仅自家 React 树（引用随 RSC Payload 下发） |
| 缓存语义 | 无内置缓存 | GET 默认不缓存（15 起）；sitemap/OG 等特殊路由默认静态 | 与 RSC 缓存体系配合（`revalidateTag`/`updateTag`） |
| 典型用途 | 存量端点兼容、通用 API | 对外 API、Webhook、OG 图、sitemap | 表单提交、组件内变更、写操作后的缓存失效 |

**机制**：

- 迁移指南口径："API Routes in `pages/api/*` continue to work, but are replaced in `app` by `route.js` Route Handlers"——并存期两套端点同时可用；
- 编程模型从 Node 私有对象换成 Web 标准 Request/Response，是同一迁移在端点层的映射（16 又把 `middleware.ts` 收敛改名 `proxy.ts` 并固定 Node.js runtime，请求拦截层的演进见同主题专题）；
- Server Actions 不是「另一种 API Routes」：它是对「定义处所在路由」的 POST、由框架生成引用，没有独立 URL 契约，机制与安全边界见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 5；
- 缓存行为差异直接沿用第 15/16 章的语义反转：GET Route Handler 从默认缓存（13/14）到默认不缓存（15），是升级期最容易踩的静默变更之一。

**边界与代价**：

- `pages/api` 的 `req`/`res` 模型写惯了，迁到 `route.ts` 要换整个心智（拿 header 是 `request.headers.get`，返回是 `new Response()`）；
- Server Actions 的类型端到端与渐进增强是收益，但「每个函数都是公网端点」的安全责任（鉴权、校验、参数完全受客户端控制）不因 API 形态简化而消失。

**实践/追问**：选型答题模板——「对外、多端消费、需要版本化契约 → Route Handlers（或独立 BFF）；产品内组件 → 服务端的粘合 → Server Actions；存量 pages/api 不急着迁，它是 Pages Router 的一部分，跟随页面迁移节奏走」。

---

## 5. 交互 API 差异表

### 5.1 useRouter 与路由钩子

**结论**：两代各有一个 `useRouter`，同名不同物——Pages 版（`next/router`）是「路由状态全量对象 + 事件总线」，App 版（`next/navigation`）是「精简的编程导航方法集」；读路径与事件分别被 `usePathname`/`useParams`/`useSearchParams` 与 hooks 组合替代。

| 能力 | Pages Router（`next/router`） | App Router（`next/navigation`） |
| --- | --- | --- |
| 当前路径 | `router.pathname`（**路由模板**，如 `/products/[id]`）、`router.asPath`（浏览器实际地址含 query） | `usePathname()`（实际路径，含动态段已填充值，不含 query）；**路由模板不再暴露** |
| 查询参数与动态段 | `router.query` 一个对象**混装**动态段 + query string（官方："including dynamic route parameters"；非 SSR 页面预渲染期为 `{}`） | 拆开：动态段 `useParams()`，query string `useSearchParams()` |
| 导航方法 | `push`/`replace`/`prefetch`/`back`/`reload` + `beforePopState` | `push`/`replace`/`prefetch`/`back`/`forward`/`refresh`；**无 `reload`、无 `beforePopState`** |
| 导航事件 | `router.events`：`routeChangeStart/Complete/Error`、`beforeHistoryChange`、`hashChangeStart/Complete` | **无等价 API**（官方："router.events has been replaced"）——用 `usePathname`/`useSearchParams` 组合 + `useEffect` 模拟 |
| 服务端刷新 | 无（只能 `router.reload()` 整页刷新） | `router.refresh()`：重取 RSC Payload、保 client 状态（4 章/3.4 已述） |

**机制**：`router.query` 的三合一设计源于「URL 是页面组件的唯一输入」——动态段和 query 都进 props 灌进来；App Router 把 URL 拆成三个独立 hook，代价是各 hook 有独立约束：官方明确 `useSearchParams()` "causes client-side rendering up to the closest `Suspense` boundary during prerendering"——读 query string 的组件必须包 Suspense，否则构建期把边界以下推成客户端渲染。

**边界与代价**：

- `router.asPath` 在 SSR 下有水合不匹配风险（官方提醒等 `isReady` 再用）；App Router 的 `usePathname()` 无此问题但拿不到 query——两件事拆成两个 hook 后，「路径 + 参数一起读」的老代码要重组；
- 「迁移期兼容 hook」是官方给的过渡方案：`next/compat/router` 在两代目录里都能用、未挂载 Pages Router 时返回 `null`——并存期共享组件里读路由的标准姿势。

**实践/追问**：追问「App Router 里怎么监听路由变化」——答「没有事件总线；在 client 组件里 `useEffect([pathname, searchParams])` 组合模拟，并记住 useSearchParams 的 Suspense 约束」。

### 5.2 next/head vs Metadata API

**结论**：Pages Router 每页手写 `<Head>` 组件；App Router 用声明式 Metadata API——`layout`/`page` 导出 `metadata` 常量或 `generateMetadata` 函数，支持模板化（`title.template`）与按段继承。

**机制**：迁移指南把 "Migrate `next/head` to the Metadata API" 列为独立步骤；`generateMetadata` 同样吃 15.0 的 async 化（`params` 是 Promise）。静态元数据用常量导出，需要读数据/参数的用函数——这本身就是「页面级函数 → 组件级导出」范式的缩影。

**边界与代价**：`<Head>` 是命令式的「组件即标签」，灵活但每页重复；Metadata API 是声明式的，覆盖 90% 场景（title/description/openGraph/icons/robots），高度定制的标签（如条件渲染的 script）仍可在 layout/page 里直接写 `<head>` 内容。

### 5.3 next/dynamic 与 ssr: false

**结论**：`next/dynamic` 在两代目录里行为一致（官方 lazy-loading 指南原文："It behaves the same way in the `app` and `pages` directories to allow for incremental migration"），唯一的硬差异是 `ssr: false`：**Server Components 里不允许使用**。

**机制**（官方原文）："ssr: false option is not supported in Server Components… Please move it into a Client Component"——因为 server 组件本身就在服务端渲染，「禁用服务端渲染」在 server 侧是语义矛盾。Pages Router 里 `dynamic(() => import('...'), { ssr: false })` 禁用该组件的 SSR 是常用逃生舱（绕开 `window` 依赖的水合不匹配）；App Router 里等价做法是把目标组件包进一个 `'use client'` 薄壳，在壳内 `ssr: false`。

**边界与代价**：App Router 下「只在浏览器渲染」的首选方案升级为 Suspense 语义（React 19.3 的 `use(browser())`，见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 2.4）；`ssr: false` 薄壳只用于确需跳过 SSR 的浏览器依赖。

### 5.4 全局 CSS 引入规则

**结论**：Pages Router 全局 CSS 只能在 `_app.js` 引入；App Router 放宽到 **app 目录内任意 layout/page/component 都可引入**——但官方随即给出使用告诫。

**机制**（官方 App Router CSS 指南原文）："Global styles can be imported into any layout, page, or component inside the `app` directory. However, since Next.js uses React's built-in support for stylesheets to integrate with Suspense, this currently does not remove stylesheets as you navigate between routes which can lead to conflicts."——放宽是配合 Suspense 样式处理的产物，代价是导航不清除样式表，全局样式放错位置会产生跨页污染。

**实践/追问**：迁移要点——全局样式收敛到 root layout（官方建议 "Import global styles and Tailwind stylesheets in the root of your application"）；组件样式用 CSS Modules；这条规则在并存期尤其重要（`_app` 与 root layout 各管一边，互不生效）。

---

## 6. 渲染行为差异：整页三选一 vs 组件级流式

**结论**：Pages Router 的渲染形态是**整页粒度的一次性决定**——一个页面要么构建期静态（无取数函数或 gSP）、要么每请求 SSR（gSSP）、要么纯 CSR（跳过预渲染），页面内所有组件共享这一个决策、整页一次性水合；App Router 把决策下放到组件与段：server/client 混排、Suspense 边界独立流式、只有 client 组件参与水合。

**机制**：

- Pages 的水合是整页的：所有组件代码都进客户端 bundle、`hydrateRoot` 认领整棵树（React 18 之后理论上可配合流式，但取数仍以页面为单位收口——gSSP 的数据必须全部就绪才进入渲染，慢取数无法在框架层分块）；
- App Router 的每条路由是「RSC 渲染 + Streaming SSR + client 水合」的组合体：RSC Payload 与 HTML 双流下发，server 组件不进 bundle 不水合，Suspense 边界是流式与水合的公共调度单元——机制已在 [SSR 与 Server Components](../react/ssr-and-server-components.md) 7.1~7.2 完整展开，此处只对比路由层的差异；
- 缓存与渲染判定联动：Pages 用「选哪个数据函数」表达形态；App Router 用「触碰了什么」判定（旧模型）或「`'use cache'` 声明了什么」（Cache Components），判定规则见 [渲染策略详解](rendering-strategies.md) 1~2 与 6。

| 维度 | Pages Router | App Router |
| --- | --- | --- |
| 渲染决策粒度 | 整页（页面级函数决定） | 组件/段级（触碰点决定） |
| 慢取数 | 拖住整页 TTFB | Suspense 边界隔离，随流补齐 |
| 水合 | 整页全量水合 | 只水合 client 组件 |
| bundle | 全部页面组件进 bundle | server 组件不进 bundle（RSC 收益的主体） |
| 形态表达 | 「三选一」显式选函数 | 隐式判定 + 显式缓存声明两代模型 |

**边界与代价**：App Router 的能力以复杂度为代价——server/client 边界、多层缓存、async 参数都是新概念税；Pages Router 的整页模型简单可预测，小项目上「简单」本身就是性能与可维护性优势。**实践/追问**：面试答这题的框架——「Pages 是页面即单位的时代答案，App 是组件即单位的时代答案；差异的本质是 React 18/19 把流式与 RSC 交给框架后，路由层必须重新划分粒度」。

---

## 7. 迁移策略

### 7.1 渐进迁移路线与共享层

**结论**：官方迁移指南的基调就是渐进——两目录并存、按路由逐页迁移、`_app`/`_document` 保留到最后；迁移的骨架是「先立共享层，再逐页搬家」。

**机制**（官方指南步骤整理）：

1. **升级先行**：升级 next/react（`npm install next@latest react@latest react-dom@latest`）并跑 `npx @next/codemod upgrade latest`（自动升级 + 按版本跑 codemod）；
2. **创建 `app/` 目录与 root layout**（要求 ≥13.4）：把 `_app` 的全局样式与 Provider 迁入（Provider 抽 `'use client'` 薄壳），此时 `pages/*` 不受影响；
3. **迁移 `next/head` → Metadata API**；
4. **逐页两步迁移**（官方指南原文）："Step 1: Move the default exported Page Component into a new Client Component. Step 2: Import the new Client Component into a new `page.js` file inside the `app` directory"——先把整页搬成 client 组件保证行为不变，再按 server/client 边界逐步下沉；
5. **迁移路由钩子**（`useRouter`→`next/navigation` 全家桶）与**数据获取**（gSSP/gSP→组件内取数）；
6. **迁移样式**（Tailwind content 路径加 `app` 目录、全局样式进 root layout）；
7. **`pages/` 清空后删除 `_app`/`_document`**（迁移指南："You should keep `_app`/`_document` while migrating to prevent your `pages/*` routes from breaking. Once fully migrated, you can then safely delete them"）。

```mermaid
flowchart TD
    A["升级 next/react<br/>npx @next/codemod upgrade latest"] --> B["创建 app/ 与 root layout<br/>全局样式 + Provider 薄壳迁入"]
    B --> C["next/head → Metadata API"]
    C --> D["按路由逐页迁移（leaf 先行）：<br/>① 整页抽成 client 组件<br/>② app/ 下新 page.js 引入"]
    D --> E{"该页依赖路由信息？"}
    E -- 是 --> F["router.query → useParams/useSearchParams<br/>router.events → hooks 组合"]
    E -- 否 --> G["迁移数据获取：gSSP → 组件内 await<br/>gSP → 缓存声明 + generateStaticParams"]
    F --> G
    G --> H["样式迁移 + 共享组件复用"]
    H --> I{"pages/ 是否清空？"}
    I -- "否，继续下一页" --> D
    I -- 是 --> J["删除 _app/_document，并存期结束"]
```

**边界与代价**：并存期的结构性代价（官方口径）——跨路由体系的导航是 hard navigation、`next/link` 预取不跨路由；root layout 样式不作用于 `pages/*`；Next 15 起两代可分别跑在 React 18/19 上但官方明确 "we don't recommend this setup"。所以迁移期要把「同一导航流内的路由」尽量迁到同一侧。

**实践/追问**：共享组件库策略——业务组件按「是否依赖路由 API」分三类：无路由依赖的直接复用；用 Pages `useRouter` 的改造成 `next/compat/router` 兼容版或双实现；耦合页面级取数的（吃 gSSP props 的）随页面一起迁。

### 7.2 迁移顺序：leaf 页面先行

**结论**：先迁叶子路由（低耦合、低风险、高收益验证），后迁根路由与全局层——顺序错误是迁移失控的主因。

**机制**：

- **leaf 先行**：详情页、独立活动页这类「只被链接进入」的页面，迁移只影响自身，且能最快验证两代并存的基础设施（root layout、样式、组件复用）；
- **列表页随行**：列表 → 详情的导航链整体迁到同一侧，避免跨路由 hard navigation 撕裂浏览体验；
- **高耦合页殿后**：依赖 `_app` 全局状态、`getInitialProps` 全局鉴权、深度使用 `router.events` 的页面放最后，因为它们需要全局层先完成改造；
- **每页内部也遵循 leaf 优先**：官方两步法先整页搬成 client 组件（行为零变化），再从子树里把真正需要 server 能力的部分抽回 server 组件——边界下沉到叶子，而不是在入口标 `'use client'`（原则与 [SSR 与 Server Components](../react/ssr-and-server-components.md) 8.1 一致）。

**边界与代价**：leaf 先行意味着较长并存期，工程上要接受：两套路由语义并存的心智成本（8.2）、双份 head/样式入口、跨体系导航退化。规避方式是把并存期当作「周级冲刺」而不是「季度常态」。

### 7.3 codemod 清单

**结论**：官方 codemod 能处理「版本升级内的破坏性变更」，**不存在一键 pages→app 的迁移 codemod**——页面迁移靠指南的两步法手工完成；把「跑 codemod」当成「迁移完成」是常见误解。

**机制**（`npx @next/codemod <transform> <path>`，官方 codemod 清单已核实）：

| transform | 版本 | 作用 | 与迁移的关系 |
| --- | --- | --- | --- |
| `new-link` | 13.0 | `<Link>` 内嵌 `<a>` 清理 | 升级到 13 后 Pages/App 都需要 |
| `next-image-to-legacy-image` / `next-image-experimental` | 13.0 | image 组件行为迁移 | 存量 Pages 项目先做 |
| `next-async-request-api` | 15.0 | `cookies()`/`headers()`/`params`/`searchParams` 自动改 await/`use()` | **App Router 迁移最常用**，自动化不了的加 `@next-codemod-error` 注释标记 |
| `middleware-to-proxy` | 16.0 | `middleware.ts`→`proxy.ts` 及配置改名 | 16 升级用 |
| `cache-components-instant-false` | 16.3 | 启用 cacheComponents 时批量加 `instant = false` 过渡 | Cache Components 采用用 |
| （元命令）`upgrade` | 全版本 | 升级 Next 并自动按版本跑 codemod | 每次大版本升级的第一步 |

**边界与代价**：codemod 只覆盖语法与 API 形态，不覆盖语义（缓存默认值、状态保留行为、跨路由导航）——语义变更只能靠回归测试与 7.4 的清单人工核对。

### 7.4 常见坑清单

**结论**：迁移事故集中在五个语义变更点：异步化、缓存反转、路由钩子拆分、全局层搬移、静态化补齐。逐条给症状与修法：

| # | 坑 | 症状 | 修法 |
| --- | --- | --- | --- |
| 1 | `params`/`searchParams`/`cookies()`/`headers()` 变 Promise（15.0） | 同步读 `params.id` 编译报错 | `await` 或 `React.use()` 解包；跑 `next-async-request-api` codemod |
| 2 | 缓存默认值反转（15：fetch/GET Handler 默认不缓存） | 页面不报错但延迟与上游 QPS 翻倍（静默回退） | 审计全部 fetch 调用点，显式 `force-cache`/`use cache`；对照构建产物核对静态路由清单 |
| 3 | `router.query` 拆分 | 迁移后读不到参数；构建期整段边界变客户端渲染 | 动态段用 `useParams()`、query 用 `useSearchParams()`；读 query 的组件包 Suspense |
| 4 | `_app` 全局 Provider 直接搬进 root layout | server 组件里用 Context 报错 | Provider 抽 `'use client'` 薄壳，children 从服务端树穿入（3.1） |
| 5 | 动态路由没写 `generateStaticParams` | 本该静态的详情页全部退化为按需生成 | 补齐参数清单；确认 `dynamicParams` 语义等价旧 `fallback`（2.3） |
| 6 | gSSP 写响应头/直接操作 `res` | App Router 无对应能力 | 挪到 Route Handler 或 proxy 层 |
| 7 | root layout 样式不作用于 `pages/*` | 并存期 Pages 页面样式丢失 | 迁移期两套样式入口并存（`_app` 管旧页），最后统一删 |
| 8 | 跨路由体系导航 | 迁到一半的站点「部分链接秒开、部分白屏整刷」 | 同一导航流内路由同侧迁移；跨体系链接预期为硬导航（1.3） |
| 9 | `getInitialProps` 全局鉴权逻辑 | App Router 无对应物，迁移卡住 | 拆到 layout（取会话）+ proxy（重定向）+ Server Action（校验） |
| 10 | `preview`/`draftMode` 口径 | 预览模式失效 | `preview`/`previewData` 已弃用，改 `await draftMode()`（gSSP 参考口径） |

**实践/追问**：给面试官的加分答法是第 2 条——「迁移最大的坑不是报错，是静默回退：报错点会逼你修，缓存语义变化不会；我们按『构建产物静态路由清单 vs 迁移前清单』做 diff 当验收标准」。

---

## 8. 取舍与争议

### 8.1 缓存黑盒史：13~14 默认缓存 → 15/16 修正

**结论**：App Router 最集中的社区批评是缓存——13/14「默认缓存一切」的多层缓存曾被广泛抱怨为不可推理的黑盒，官方用两个大版本把方向修正为「默认动态、显式缓存」。这段历史本身就是最好的面试素材：它演示了一个框架如何在真实反馈中修正默认值。

| 阶段 | 缓存语义 | 口径来源 |
| --- | --- | --- |
| Next 13~14 | App Router fetch 默认 `cache: 'force-cache'`（官方迁移指南原文）；GET Route Handler 默认缓存；Client Router Cache 缓存 | 13 时代官方默认值 |
| Next 15（2024-10，破坏性变更） | 官方博客原文：**"fetch requests, `GET` Route Handlers, and client navigations are no longer cached by default"**；Page 段 `staleTime: 0` | 15 发布博客 "Caching Semantics (Breaking)" |
| Next 16（2025-10，Cache Components） | 官方博客原文：**"Unlike the implicit caching found in previous versions of the App Router, caching with Cache Components is entirely opt-in"**——`'use cache'` 显式声明，段配置 `dynamic`/`revalidate`/`fetchCache` 退场 | 16 发布博客 |

**机制**：批评的火力点集中在四类——① 默认值不可预期（第三方库里的 fetch 也被缓存）；② 缓存层太多（fetch 记忆化/Data Cache/Full Route Cache/Router Cache 四层叠加，排查困难）；③ 默认值中途反转造成的升级事故（静默回退）；④ 文档与实现不同步期的心智混乱。官方的回应路径就是 15 的默认值反转 + 16 的显式模型（`use cache`/`cacheLife`/`cacheTag`），把「缓存哪些」的决定权从框架默认值还给代码。分层机制的现状见 [缓存系统](caching-system.md)。

**边界与代价**：修正本身又制造了一代人的迁移成本——13~14 写的「依赖默认缓存」的代码在 15+ 静默失效。客观评价：方向正确（显式优于隐式），但「三年两次默认值反转」是 App Router 信任成本的主要来源。

### 8.2 学习曲线与两代并存的心智负担

**结论**：App Router 的概念密度显著高于 Pages Router；两代 API 并存（且同名不同义）让「会 Next.js」变成「会哪一代的 Next.js」，这是社区批评的第二焦点。

**机制**：

- 概念税清单：server/client 边界（`'use client'` 的模块图语义）、RSC Payload、async params、多层缓存、Metadata API、Segment 配置、Server Actions——每一项在 Pages Router 时代都不存在；
- 同名陷阱：两个 `useRouter`（import 源不同、能力不同）、两代 `Head` 语义、`pages/api` vs `route.ts`——团队 code review 与 AI 辅助编码都要先问「这是哪一代」；
- 官方文档长期维持 pages/app 两棵目录树，搜索答案时混查两代文档是新人踩坑高频来源。

**边界与代价**：这些成本是真实的，但属于「一次性学习成本 + 过渡期并存成本」：学习成本随团队经验摊薄；并存成本随迁移完成消失。真正长期存在的是概念本身（server/client 边界是 React 方向而非 Next.js 的一时设计，React 19 已把 RSC 收进官方模型，见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 4）。

### 8.3 什么场景仍选 Pages Router

**结论**：以下场景选 Pages 依然是理性决策，官方支持承诺也为其背书：

| 场景 | 理由 |
| --- | --- |
| 存量大型 Pages 项目（数十到数百页面） | 迁移收益 < 迁移成本 + 回归风险；官方承诺多个大版本持续支持 |
| 无 RSC/流式诉求的内容站、营销站 | 整页 SSG/ISR 模型简单可靠，性能瓶颈不在 bundle 水合 |
| 重度依赖 Pages 专属机制 | `getInitialProps` 全局鉴权、`_document` 深度定制、围绕 `req`/`res` 的 pages/api 生态 |
| 团队稳定性优先（低迭代频率） | App Router 的破坏性变更节奏（async 化、缓存反转）对低频维护项目是纯风险 |
| 教学与快速原型 | 单页一个数据函数的心智模型，五分钟能讲清 |

**边界与代价**：选 Pages 的代价是「特性冻结线」——新能力（Cache Components、PPR、View Transitions、Server Actions）只落地在 App Router，Pages 路线只能享受跨两代的通用改进（Turbopack、image 等）。这不是被废弃，但「能力上限」的差异会随时间放大。

### 8.4 新项目默认 App Router 的理由

**结论**：默认 App Router 的论据不是「新就是好」，而是三条结构性理由：

1. **特性落点**：React 19 的 RSC/Actions 官方模型、Next 16 的 Cache Components/PPR、增量预取等全部只在 App Router——选 Pages 等于放弃框架的演进主线（16 博客："The new template includes the App Router by default"）；
2. **架构上限**：组件级流式与按组件切分 bundle 的能力，是整页模型原理上给不了的（6 章）；
3. **React 主线**：React 官方已把 Server Components 纳入正式模型，App Router 是其最成熟的框架实现——「学 App Router」学的是 React 未来十年的服务端模型，而非某个框架的临时 API。

**边界与代价**：默认 App 也要付出「从第一天就理解 server/client 边界」的教学成本；极小项目（几个静态页）上 App Router 的概念密度是净负担——「新项目默认 App」的完整表述应当是「默认 App，除非项目小到 Pages 的简单性收益大于演进收益」。

### 8.5 决策速查

| 你的处境 | 建议 |
| --- | --- |
| 新项目，中等以上规模 | App Router（默认值 + 特性上限） |
| 新项目，纯静态小站、团队无 RSC 经验 | 都可；求简单选 Pages，求演进选 App |
| 存量 Pages 项目，有 bundle/流式痛点 | 渐进迁移：leaf 先行（7.2） |
| 存量 Pages 项目，稳定运行、低迭代 | 不迁，跟版本升级 + codemod 即可 |
| 只需要给页面加个提交接口 | 先问消费方数量（4 章）：自家组件用 Server Actions，对外用 Route Handler |
| 需要精细控制 HTML 文档结构/全局脚本 | 两代都支持，但实现位置完全不同（3.3） |

---

## 9. 高频追问集

**Q1：getServerSideProps 和 Server Component 里直接 fetch，本质区别是什么？**
期望答案：范式区别——gSSP 是页面级函数，先执行完、序列化 props、再渲染组件（三步，数据齐才渲染，任何一个慢请求拖住整页 TTFB）；Server Component 是渲染中 await，取数参与挂起/恢复，慢的部分可用 Suspense 边界隔离成流式补齐的洞。配套差异：序列化口径（JSON 白名单 vs RSC 白名单，2.6）、请求上下文（完整 req/res vs 只读 headers()/cookies()）、能力位置（页面级 vs 组件级可组合）。加分点：gSSP 的 import 不进客户端 bundle 与 server 组件不进 bundle 是同一个「服务端代码不下发」诉求的两代实现。

**Q2：App Router 还支持 getServerSideProps 吗？**
期望答案：不支持。gSSP/gSP/getInitialProps 都是 Pages Router 专属约定，App Router 的对应物是「组件内 await + 缓存声明 + generateStaticParams」。Pages Router 目录里它们继续可用且受支持（官方承诺多个大版本）。常见误区：把 gSSP 写在 `app/` 下的文件里——框架根本不会识别它。

**Q3：为什么官方说 App Router 是未来，却没有废弃 Pages Router？**
期望答案：因为「未来」的表达方式是特性落点与默认值，不是废弃公告——所有新能力只在 App Router、create-next-app 默认模板含 App Router；而 Pages Router 承载着海量存量应用，官方明确承诺 "for multiple major versions moving forward" 持续修 bug 与安全补丁。这是一个「主线转移 + 存量兼容」的双轨策略。加分点：能对比 React 生态同期做法（React 19 直接把 RSC 收进官方模型）说明方向的一致性。

**Q4：迁移最大的坑是什么？**
期望答案：不是会报错的 API 变更，而是静默语义变更——最典型是缓存默认值反转：15 起 fetch/GET Handler 默认不缓存，依赖旧默认的页面不报错、只是每请求真实取数，延迟与上游流量悄悄翻倍。验收标准要用「构建产物静态路由清单 diff」而不是「编译通过」。次级大坑：两代并存的跨路由 hard navigation（用户体验感知明显）与 root layout 样式不作用于 pages/*（样式回归）。

**Q5：_app 里的全局 Provider 怎么迁到 root layout？**
期望答案：Provider 组件必须标 `'use client'`（Context 创建只能在 client 模块），作为薄壳包在 root layout 里，children 从服务端树作为 props 穿进来——这样 Provider 之下的整棵 server 树仍是服务端渲染。官方迁移指南明确 "React Context providers must be moved into a Client Component"。加分点：纯传值的 Context 在 React 19.3 起 server 组件可直接渲染 client 模块导出的 `<Context>`，进一步收窄 client 壳的范围。

**Q6：App Router 里怎么读 URL 参数？和 router.query 差在哪？**
期望答案：动态段 `useParams()`、query string `useSearchParams()`，两者拆开不再混装；server 侧则是 page props 的 `await params`/`await searchParams`。关键差异：`router.query` 是动态段 + query 的合并对象且非 SSR 页面预渲染期为空对象；`useSearchParams()` 在预渲染期会把最近 Suspense 边界以下推为客户端渲染，必须包 Suspense。路由模板（`/products/[id]`）在 App Router 不再暴露。

**Q7：pages/api 会被移除吗？API 层三者怎么选？**
期望答案：pages/api 是 Pages Router 的一部分，跟随 Pages 的支持承诺，不单独废弃。选型按消费方：有第二个消费方（多端、三方、开放 API）→ Route Handler（Web 标准 Request/Response）；只有自家组件树消费 → Server Actions（类型端到端 + 渐进增强）；存量端点留在 pages/api 随页面节奏迁。

**Q8：Pages Router 的整页水合和 App Router 的只水合 client 组件，差在哪？**
期望答案：Pages 所有组件代码都进 bundle、整棵树水合，页面越大水合长任务越久；App Router server 组件不进 bundle 不水合，只有 `'use client'` 子树参与水合，水合粒度还与 Suspense 边界对齐（选择性水合）。收益主体是 bundle 尺寸与水合时长，不是首屏 HTML（首屏两者都有）。机制细节见 React 专题 7.1。

**Q9：getInitialProps 为什么被淘汰？**
期望答案：一个函数同时承担「首载服务端取数 + 客户端导航取数」两种语义、只能页面顶层使用、在 `_app` 使用即禁用整站静态优化、序列化受限（plain Object 禁 Date/Map/Set）——9.3 拆出 gSP/gSSP 就是修正它，App Router 的组件内 await 是第二轮修正。存量项目里深度耦合 `_app` 鉴权的 getInitialProps 是迁移最难解耦的部分（7.4 第 9 条）。

**Q10：两目录并存有什么代价？**
期望答案：跨路由体系导航是 hard navigation、`next/link` 预取不跨路由；root layout 样式与全局 Provider 管不到 pages/*；Next 15 起两代可分别跑 React 18/19 但官方不推荐（行为与类型不一致）；团队与文档心智双轨。所以并存期应按业务边界切分、尽快收敛，而不是长期混布。

---

## 10. 参考资料

**Next.js 官方博客（时间线与版本口径）**

- Next.js 13 发布公告（2022-10-25；app 目录 beta、pages 持续支持承诺）： <https://nextjs.org/blog/next-13>
- Next.js 13.4 发布公告（2023-05-04；App Router stable、两目录并用 "supported and encouraged"）： <https://nextjs.org/blog/next-13-4>
- Next.js 15 发布公告（2024-10-21；缓存默认值反转、React 19）： <https://nextjs.org/blog/next-15>
- Next.js 16 发布公告（2025-10-21；Turbopack 默认、Cache Components、proxy.ts、create-next-app 默认 App Router）： <https://nextjs.org/blog/next-16>

**官方文档：迁移与升级**

- App Router 迁移指南（并存、_app/_document、gSSP/gSP 映射、两步迁移法）： <https://nextjs.org/docs/app/guides/migrating/app-router-migration>
- Codemods 官方清单（`next-async-request-api`、`middleware-to-proxy` 等；**无** pages→app 一键迁移 codemod）： <https://nextjs.org/docs/app/guides/upgrading/codemods>

**官方文档：Pages Router API 参考**

- `getServerSideProps`（每次请求执行、props 序列化、context 结构）： <https://nextjs.org/docs/pages/api-reference/functions/get-server-side-props>
- `getInitialProps`（legacy API 口径、双端执行、序列化限制）： <https://nextjs.org/docs/pages/api-reference/functions/get-initial-props>
- Pages Router `useRouter`（query 混装动态段、router.events 清单）： <https://nextjs.org/docs/pages/api-reference/functions/use-router>

**官方文档：App Router API 参考**

- `useRouter`（next/navigation；pathname/query/events 的替代方案）： <https://nextjs.org/docs/app/api-reference/functions/use-router>
- Lazy Loading（`next/dynamic` 两代一致性、`ssr: false` 不支持 Server Components）： <https://nextjs.org/docs/app/guides/lazy-loading>
- CSS（app 目录全局样式规则与官方告诫）： <https://nextjs.org/docs/app/getting-started/css>

**同库交叉参考**

- [SSR 与 Server Components](../react/ssr-and-server-components.md)：RSC Payload、`'use client'` 边界、水合与选择性水合、Server Functions 机制
- [App Router 与导航机制](app-router-and-navigation.md)：layout/路由组/段级导航机制深挖
- [渲染策略详解](rendering-strategies.md)：静态/动态判定、ISR、Cache Components
- [数据获取与 Server Actions](data-fetching-and-server-actions.md)：App Router 取数模式完整展开
- [缓存系统](caching-system.md)：四层缓存与 15/16 语义演进
- [Server 与 Client 边界](server-client-boundary.md)：`'use client'` 模块图与 Provider 薄壳模式

---

## 附：一页速记

**定位与时间线**

1. 两代路由 = 页面为中心（pages/ + 数据函数）vs 组件为中心（app/ + RSC）；共享组件生态，路由/取数/布局/水合机制完全不同。
2. 时间线：9.3（2020-02）gSP/gSSP 取代 getInitialProps → 13（2022-10-25）app beta → 13.4（2023-05-04）stable → 15（2024-10-21）缓存反转 + params 异步化 → 16（2025-10-21）Cache Components + Turbopack 默认。
3. Next 16 仍完整支持 Pages；官方承诺 "multiple major versions" 持续维护；新特性只在 App Router；create-next-app 默认 App Router。
4. 并存期：跨路由体系 = hard navigation，`next/link` 预取不跨路由；root layout 样式不作用于 pages/*。

**数据获取**

5. gSSP：每请求先执行函数 → props 注入 → 再渲染；props 必须过 JSON.stringify；context 有 req/res/query/params/draftMode。
6. App Router：组件内 await，无 props 层；`await params`/`await cookies()`（15 起全异步、只读）；`notFound()`/`redirect()` 命令式调用。
7. gSP → fetch 缓存声明（旧模型 force-cache/revalidate，新模型 `'use cache'` + `cacheLife`/`cacheTag`）；getStaticPaths → generateStaticParams；fallback → dynamicParams（'blocking' 被收编）。
8. getInitialProps 是官方点名的 legacy API：页面级、双端执行、_app 中使用禁用整站静态优化、禁 Date/Map/Set。
9. 序列化口径两代不同：Pages props 严格 JSON；RSC 边界允许 Date/Map/Set/Promise/BigInt。

**布局与状态**

10. `_app` 单点全局壳 + getLayout HOC 补丁 vs root/嵌套 layout（导航间保状态、不重渲染是框架承诺）。
11. `_document` → root layout 直接写 `<html>`/`<body>`；`_error`/`404` → `error.js`/`not-found.js`。
12. 导航语义：Pages 整页重渲染（靠类型一致保布局状态）；App 段级 diff + `router.refresh()`（保 client 状态刷 server 数据，不清服务端缓存）。

**API 层与交互 API**

13. pages/api（Node req/res）→ route.ts（Web Request/Response，对外）→ Server Actions（组件树内部 RPC，App 专属）；选型看消费方数量。
14. 两个 useRouter 同名不同物：`next/router`（query 混装 + events 总线）vs `next/navigation`（usePathname/useParams/useSearchParams + refresh/forward）。
15. App Router 无 router.events——用 hooks 组合模拟；useSearchParams 要包 Suspense；路由模板不再暴露。
16. next/head → Metadata API（metadata 常量 / generateMetadata 函数，按段继承）。
17. next/dynamic 两代行为一致，但 `ssr: false` 在 Server Components 里禁止——挪进 client 薄壳。
18. 全局 CSS：Pages 只能 _app；app 目录内任意位置可引，但导航不清除样式表，官方建议收敛到 root layout。

**迁移与取舍**

19. 迁移顺序：升级 + codemod → root layout → Metadata → leaf 页两步法（整页先搬 client 组件，再下沉边界）→ 钩子/取数/样式 → 最后删 _app/_document。
20. 官方没有 pages→app 一键 codemod；最常用的是 `next-async-request-api`（15 异步化）。
21. 最大坑 = 静默回退（缓存默认值反转），验收靠静态路由清单 diff，不是编译通过。
22. 缓存黑盒史：13/14 默认缓存 → 15 默认不缓存（"Caching Semantics (Breaking)"）→ 16 Cache Components "entirely opt-in"；方向 = 显式优于隐式，代价 = 两次默认值反转的信任成本。
23. 仍选 Pages：存量大型项目、无 RSC 诉求、依赖 _document/getInitialProps/pages/api 生态；代价是特性冻结线。
24. 新项目默认 App：特性落点（React 19 RSC / Cache Components / PPR）、架构上限（组件级流式）、React 主线三条理由。

**一句话**

> Pages Router 回答「这个页面用哪种渲染」，App Router 回答「这个组件在哪台机器上跑、哪些代码不必到浏览器」——对比两代路由，就是在对比「页面」和「组件」谁才是架构的基本单位；迁移的难度不在 API 替换，而在默认值与状态语义的静默变化。
