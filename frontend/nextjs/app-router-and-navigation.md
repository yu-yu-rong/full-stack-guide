# App Router 路由系统与导航机制详解

> 一句话概括：App Router 把「路由」变成了「文件系统里的组件树」——七个约定文件（layout/page/loading/error/not-found/template/default.js）决定每一段的 UI 与边界，导航的本质是一条软导航协议：只向服务器请求目标路由的 RSC payload、复用未变化的 layout、按段合并进客户端树。把「渲染层级、预取分层、边界行为」三层记牢，路由系统的一切问题都能落到机制上。

预计阅读时间：大约 75 分钟

所属主题：[Next.js 常见面试题总结](summary.md)

本文以 Next.js 16（2025-10-21 GA，16.x 为 Active LTS，当前补丁线 16.4.x）为基线，版本归属单独标注：params/searchParams 异步化（Next 15，2024-10）；同步 params/searchParams 移除、并行路由强制 `default.js`、prefetch 缓存重写（layout 去重 + 增量预取）、Turbopack 成为默认打包器（Next 16.0，2025-10-21）；`error.js` 的 `retry` prop 稳定与 Instant Navigations / Partial Prefetching（Next 16.3，2026-08-03）。水合与 RSC Payload 的序列化机制属于 React 层，本文只给路由落地视角并交叉链接 [SSR 与 Server Components](../react/ssr-and-server-components.md)，不重复展开。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、4.1、5.1、6.1、7.1、9.1、11 | 七个约定文件各管什么、三种动态段怎么写、Link 和 a 标签区别、loading/error/not-found 谁兜谁 |
| 中级（1~3 年） | 全部，重点 1.3、2、3、5、6.2~6.3、7.2~7.4、8.1~8.2 | 渲染层级谁包谁、template remount 语义、params 为什么是 Promise、并行路由 default.js、prefetch 分层 |
| 高级（3 年+） | 4.2~4.3、6.2、8.3~8.4、9.2、10 | 路由冲突与 build error、缓存组件模型对路由的约束、Enhanced Routing 与 Instant Navigations、导航期间边界行为 |
| 选型/架构 | 2.2、6、7、8.4、10 | URL 为真相源的边界设计、并行/拦截路由的工程成本、从 Pages Router 迁移的口径、升级 16 的破坏性变更清单 |

目录：

1. 文件约定全家桶：七个特殊文件的职责与渲染层级
2. 嵌套 layout：复用与状态保留
3. template vs layout：remount 语义
4. 动态路由：三种段、优先级与 generateStaticParams
5. params/searchParams 异步化：Next 15 引入、Next 16 移除同步访问
6. 路由组、并行路由与拦截路由
7. 导航 API 全景：Link / useRouter / redirect / notFound
8. 软导航时序与预取策略：RSC payload、优先级分层与 Next 16 增强
9. loading.js 与导航期间的边界行为
10. 边界与代价：URL 为真相源、导航丢状态、级联成本
11. 高频追问集
12. 参考资料

---

## 1. 文件约定全家桶：七个特殊文件的职责与渲染层级

### 1.1 七个文件一张表

**结论**：App Router 的路由系统由目录（段）+ 七个约定文件组成——目录定义 URL 层级，文件定义每一段的 UI 与「失败/等待/重挂载」行为。七个文件不是七个 API，而是一棵树上的七个插槽。

| 文件 | 角色 | 关键规则 |
| --- | --- | --- |
| `layout.js` | 段级共享 UI，嵌套容器 | 必须接收 `children`；root layout 必须含 `<html>`/`<body>`；跨导航持久、不重渲染 |
| `page.js` | 段的「路由生效文件」 | 没有它该段不对外可访问；URL 的叶子由它决定 |
| `loading.js` | 段级瞬时加载 UI | 自动把 page 及以下包进 `<Suspense>`（第 9 章）；同时是动态路由预取的截断点（8.2） |
| `error.js` | 段级错误边界 | 必须 `'use client'`；抓不到同段 `layout.js`/`template.js` 的错误 |
| `not-found.js` | 段级 404 UI | `notFound()` 抛出时命中最近边界 |
| `template.js` | 每次导航重挂载的包装层 | 被赋予 unique key；与 layout 相对的 remount 语义（第 3 章） |
| `default.js` | 并行路由 slot 的兜底 UI | **Next 16 起所有 slot 必须显式提供，缺失即 build 失败**（6.2） |

补充两个不在「七个」之列但常考的约定：`route.js` 定义 Route Handler（API 端点，与 `page.js` 同级冲突互斥）；`global-error.js` 接管 root layout 的错误并自带 `<html>`/`<body>`（9.2）。

### 1.2 渲染层级：谁包谁、谁不包谁

**结论**：同一目录内，七个文件的嵌套顺序是固定的：`layout → template → error → loading(Suspense) → { page / not-found / 下一级 layout }`。记牢「谁不在谁之内」，就能推知任何错误或加载状态落在哪个边界。

```mermaid
flowchart TD
    L["layout.js（本段）<br/>跨导航持久、不重渲染"] --> T["template.js（本段）<br/>unique key，段变化即重挂载"]
    T --> E["error.js（本段）<br/>Client Error Boundary"]
    E --> S["loading.js（本段）<br/>自动包一层 Suspense"]
    S --> NF["not-found.js"]
    S --> P["page.js"]
    S --> NL["下一级段 layout<br/>（递归以上全部结构）"]
```

**机制**（官方文件约定页原文口径）：

- loading：*"In the component hierarchy, `loading.js` wraps `not-found.js`, `page.js`, and nested `layout.js` files in a `<Suspense>` boundary. It does **not** wrap the `layout.js`, `template.js`, or `error.js` in the same segment."*
- error：*"`error.js` wraps `loading.js`, `not-found.js`, `page.js`, and nested `layout.js` files in a React error boundary. It does **not** wrap the `layout.js` or `template.js` above it in the same segment. To handle errors in the root layout, use `global-error.js`."*
- template：*"`template.js` renders between `layout.js` and `error.js`. It wraps `error.js`, `loading.js`, `not-found.js`, and `page.js`, but does **not** wrap the `layout.js` in the same segment."*

**边界与代价**：同段 `layout.js`/`template.js` 出错不会被本段 `error.js` 抓住——error 在 template 内层，错误只能向上冒泡到父段边界，root layout 的错误由 `global-error.js` 接管。这意味着「layout 里读了一个会抛错的接口」没有本段兜底，设计 layout 取数时要自行考虑 try/catch 与降级（2.2）。

### 1.3 not-found 与 default 的特殊地位

**结论**：两个文件是「兜底型」约定，行为与「最近边界」规则绑定，且 `default.js` 在 Next 16 成为强制项。

- `notFound()` 抛出 `NEXT_HTTP_ERROR_FALLBACK;404` 后命中**最近的** `not-found` 边界；缺失则向上找父级，最终回退 Next.js 内置 404。root 级 `app/not-found.js` 同时承担全应用未匹配 URL 的兜底（官方 not-found 约定页口径）。
- `default.js` 是并行路由 slot 在「无法恢复激活状态」时的渲染兜底。Next 16 行为变更（16.0 公告 Behavior Changes 原文）：*"All parallel route slots now require explicit `default.js` files; builds fail without them. Create `default.js` that calls `notFound()` or returns `null` for previous behavior."* —— 以前可以不写、行为隐式，现在必须显式表达「slot 没匹配上时渲染什么」。

**实践/追问**：升级 16 后 build 失败报缺 `default.js`，处理方式二选一：返回 `null`（模拟旧行为：什么都不渲染）或调用 `notFound()`（显式 404）。这一条是「Next 16 路由层破坏性变更」的必考记忆点。

---

## 2. 嵌套 layout：复用与状态保留

### 2.1 结论与机制

**结论**：layout 是路由树的骨架层：父子 layout 通过 `children` 组合成嵌套结构，**软导航中 layout 保留状态、保持可交互、不重渲染**。这是 App Router 与 Pages Router 体验差异最大的一点。

官方原文（layouts-and-pages 页）：*"A layout is UI that is shared between multiple pages. On navigation, layouts preserve state, remain interactive, and do not rerender."*

**机制**：layout 的嵌套是文件夹层级天然形成的——`app/blog/layout.js` 通过 `children` 包住 `app/blog/[slug]/page.js`，root layout（`app/layout.js`）包住一切且必须含 `<html>`/`<body>`。导航到 `/blog/hello` 时，客户端收到的是目标路由的 RSC payload（8.1），路由器按段对账：只有「变化的段」被替换渲染，未变段的 layout fiber 原样保留——所以 layout 里的 `useState`、Context、音频播放器、滚动位置在软导航中都活着。layout 同样可访问所在动态段的 `params`（嵌套在动态段内的 layout）。

**实践/追问**：把「跨页面存活」的东西放 layout（导航栏、侧边栏、播放器、Provider 壳），把「随页面换」的东西放 page——这不是风格偏好，而是决定哪些状态能在导航中幸存的机制边界。

### 2.2 边界与代价

**边界与代价**：「不重渲染」的承诺有两个代价点：

1. **layout 读运行时数据会卡住导航**。官方 loading 文档明确：若 layout 访问 `cookies()`/`headers()` 或未缓存取数，`loading.js` 不会为该 layout 显示 fallback——不开 cacheComponents 时导航会阻塞到 layout 渲染完；开启 cacheComponents 后 layout 里的运行时数据必须显式包 `<Suspense>`，否则直接报 build 错误。官方建议：把未缓存取数从 layout 挪进 page，或在 layout 内为运行时数据自行包 Suspense。
2. **cacheComponents 下 layout 顶层 `await params` 会阻止该 layout 被预渲染**（官方 dynamic-routes 页口径）——应把 params 的 promise 传下去、由 page 或更内层去 await。

另有一个容易忽略的结构性代价：使用路由组定义**多个 root layout** 时，跨 root layout 的导航触发整页 reload（官方 route-groups 页原文明确此 caveat）——「需要软导航连续性」的页面必须落在同一个 root layout 之内。

---

## 3. template vs layout：remount 语义

**结论**：`template.js` 与 `layout.js` 的唯一区别是挂载语义——layout 跨导航持久，template 被赋予 unique key、其段每次变化即整体重挂载，子组件状态清零。

官方原文（template 约定页）：*"Unlike layouts that persist across routes and maintain state, templates are given a unique key, meaning children Client Components reset their state on navigation."*

渲染形态就是一行 React 代码——key 绑定路由段：

```jsx
<Layout>
  {/* template 被赋予 unique key */}
  <Template key={routeParam}>{children}</Template>
</Layout>
```

| 维度 | `layout.js` | `template.js` |
| --- | --- | --- |
| 跨导航 | 持久（persist） | 每次其段变化即重挂载 |
| 子组件 client state | 保留 | 重置（清零） |
| Effect | 不重新挂载 | 随 remount 重新同步（re-synchronize） |
| DOM | 复用 | 完全重建（fully recreated） |
| Suspense fallback | 仅首次加载显示 | **每次导航都显示** |
| `searchParams` 变化 | —— | 不触发 remount |

**机制**：remount 的粒度是「段」——官方工作示例显示：`/blog` → `/blog/first-post` 时 root template 不动、blog 级 template 重挂载；更深层段变化不会重挂载上层 template；`searchParams` 变化不触发任何 template remount。

**边界与代价**：template 是「强制失去状态」的开关。放错位置的代价极大：template 放在 root 级等于每次导航全应用 remount（状态全丢、动画全重放）。它的合理用例只有三类：进出场动画（每次导航重放 CSS animation）、每次导航都应显示的加载占位（官方原文点名的差异：*"Suspense boundaries inside layouts only show a fallback on first load, while templates show it on every navigation"*）、每次导航重跑的埋点 Effect。

---

## 4. 动态路由：三种段、优先级与 generateStaticParams

### 4.1 三种段与 params 形状

**结论**：方括号文件夹即动态段：`[slug]` 单段、`[...slug]` 一段或多段（catch-all）、`[[...slug]]` 零段或多段（optional catch-all，额外匹配父路径本身）。

| 语法 | 匹配 URL | `params` 形状 |
| --- | --- | --- |
| `app/blog/[slug]` | `/blog/a`、`/blog/b` | `{ slug: string }` |
| `app/shop/[...slug]` | `/shop/a`、`/shop/a/b/c`（不含 `/shop`） | `{ slug: string[] }` |
| `app/shop/[[...slug]]` | `/shop`、`/shop/a`、`/shop/a/b/c` | `{ slug?: string[] }`（`/shop` 时 `undefined`） |

params 类型被官方固定为 `string` / `string[]` / `undefined` 三种——URL 是用户输入，值运行时才确定，TypeScript 侧用 `PageProps<'/blog/[slug]'>` 全局助手（`next dev`/`next build`/`next typegen` 生成）获得精确类型；对 `[locale]` 这类受限参数，官方建议运行时校验收窄、非法值调 `notFound()`。

### 4.2 优先级与冲突

**结论**：同一 URL 能被多个路由匹配时，按「更具体者优先」：**静态段 > 动态段 `[slug]` > catch-all `[...slug]` > optional catch-all `[[...slug]]`**。例如 `/blog/new` 命中 `app/blog/new/page.js` 而非 `app/blog/[slug]/page.js`；`/docs/intro` 命中 `[slug]`，`/docs/guides/intro` 落入 `[...slug]`。

需要诚实地标注核验状态：**现行 App Router 官方文档没有把这条优先级集中写进某一个参考页**（dynamic-routes 参考页只描述三种段的匹配形状与 params 表）。该顺序是 Next.js 长期不变的匹配约定、被官方示例与升级文档遵循，也见于社区对官方行为的一致归纳；本文按「长期约定」口径收录，不作为单页可引用的官方原文。

官方明确写进文档的是另一面——**冲突即报错**：

| 冲突场景 | 结果 |
| --- | --- |
| 同层两个不同名动态段（`[id]` 与 `[slug]`） | 报错（匹配同一批 URL，无法决策） |
| optional catch-all 与同路径 `page.js`（`app/shop/[[...slug]]` 与 `app/shop/page.js` 都处理 `/shop`） | 报错 |
| 两个路由组解析到同一 URL（`(marketing)/about` 与 `(shop)/about`） | 报错（6.1） |

**实践/追问**：静态段永远赢——想给 `/blog/new` 一个特殊页面，直接建 `app/blog/new/page.js`，不需要任何配置；catch-all 是「本层的最后兜底」，用它之前先确认没有更具体的兄弟段在抢流量。

### 4.3 generateStaticParams 与 dynamicParams

**结论**：`generateStaticParams` 是 App Router 对 Pages Router `getStaticPaths` 的替代：构建期为动态段生成已知参数清单，清单内路径预渲染成静态；段配置 `dynamicParams` 决定清单外的参数怎么办——默认 `true` 按需渲染，`false` 直接 404。

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map((post) => ({ slug: post.slug }));
}

// app/blog/[slug]/page.tsx —— 清单外参数的行为开关（默认 true）
export const dynamicParams = true; // false：未列出的 slug 一律 404

export default async function Page({ params }: PageProps<'/blog/[slug]'>) {
  const { slug } = await params;
  return <h1>{slug}</h1>;
}
```

**机制与边界**：

- `dynamicParams` 接管了 `getStaticPaths` 的 `fallback: true / false / 'blocking'` 三态：`true` ≈ `fallback: true`（先渲染、页面落盘），`false` ≈ `fallback: false`（404）；
- **cacheComponents 模式下 `dynamicParams` 不可用**；`generateStaticParams` 必须至少返回一个参数（空数组 build 失败）；没有 `generateStaticParams` 时 params 属于运行时数据，读取处必须包 Suspense（官方 dynamic-routes 页 Cache Components 节口径）；
- 多级动态段可在子段组合生成（子段函数拿到父段 params、返回自己的数组）；也给 Route Handler 静态化 API 响应。

**实践/追问**：面试口径一句话——「generateStaticParams 决定哪些路径在构建时是静态的，dynamicParams 决定其余路径是按需渲染还是 404；Pages Router 的 fallback 语义被它一分为二」。

---

## 5. params/searchParams 异步化：Next 15 引入、Next 16 移除同步访问

**结论**：`params` 与 `searchParams` 现在是 Promise——server 侧 `await`，client 侧用 React `use()` 或 hooks；同步访问 Next 15 起弃用，**Next 16 全量移除**。

| 版本 | 行为 |
| --- | --- |
| Next 14 及以前 | 同步 prop：`params.slug` 直接可用 |
| **Next 15（2024-10）** | 变为 Promise：`await params` / `use(params)`；兼容期允许同步访问并给出弃用提示（官方原文：*"In version 14 and earlier, `params` was a synchronous prop. To help with backwards compatibility, you can still access it synchronously in Next.js 15, but this behavior will be deprecated in the future."*） |
| **Next 16（2025-10-21）** | **移除**（16.0 公告 Removals 表：*"Sync `params`, `searchParams` props access — Must use async: `await params`, `await searchParams`"*；同步 `cookies()`/`headers()`/`draftMode()` 同批移除） |

```tsx
// Server Component：await
export default async function Page({ params }: PageProps<'/blog/[slug]'>) {
  const { slug } = await params;
  return <h1>{slug}</h1>;
}

// Client Component：use() 或 useParams
'use client';
import { use, useParams } from 'react';
import { useParams as useNavParams } from 'next/navigation';

export function ClientPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = use(params);        // 从 props 的 Promise 解包
  const navSlug = useNavParams().slug; // 或在树的任意位置读
  return <h1>{slug}</h1>;
}
```

**机制（为什么必须 async）**：同步 props 的隐含前提是「框架拿到 URL 后才开始渲染整棵树」——这堵死了部分预渲染的路：如果不知道 `slug` 也能预渲染页面骨架，那么「读参数」就必须变成一个可以挂起的点。Promise 语义让 params 成为运行时数据、让读取处成为 Suspense 可接管的挂起点，这是 PPR / cacheComponents（`use cache`）模型的前置条件。同一逻辑也解释了 16.3 Instant Navigations 的 Stream/Cache/Block 三选一（8.4）：每个 `await` 都要回答「等待期间用户看什么」。

**边界与代价**：迁移期的坑在「静默降级」——升级 15 的应用同步访问只是警告；升 16 后是硬错误。官方提供 codemod 批量迁移（升级指南 version-15/16，`npx @next/codemod`）。类型上 `params` 是 Promise 会让「在模块顶层解构」的写法全部失效，Review 时重点看 layout：顶层 `await params` 会阻止 layout 预渲染（2.2）。

**实践/追问**：`searchParams` 侧多一条规则——使用它会把 page 显式带入动态渲染（官方原文：*"Using `searchParams` opts your page into **dynamic rendering**"*）；client 侧 `useSearchParams()` 在预渲染期间会让渲染走到最近 Suspense 边界转为 CSR，所以消费它的 client 组件必须被 Suspense 包住（10.1）。

---

## 6. 路由组、并行路由与拦截路由

### 6.1 路由组 `(group)`：组织不影响 URL

**结论**：`(folderName)` 把文件夹变成纯组织单位——**不进入 URL**。`app/(marketing)/about/page.js` 的 URL 是 `/about`。

官方原文：*"This convention indicates the folder is for organizational purposes and should **not be included** in the route's URL path."*

三个官方用途：按团队/关注点组织文件、定义多个 root layout、让部分段共享 layout 而其他段除外。

**边界与代价**（官方写明的三条 caveat）：

| Caveat | 内容 |
| --- | --- |
| 路径冲突 | 不同组不得解析到同一 URL（`(marketing)/about` 与 `(shop)/about` 同为 `/about` → 报错） |
| 跨 root layout 导航 | 两个不同 root layout 之间的导航触发**整页 reload**（仅多 root layout 场景） |
| 无顶层 layout | 使用多 root layout 且没有顶层 `layout.js` 时，首页 `/` 必须定义在某个组内（如 `app/(marketing)/page.js`） |

注意一个常见误传：官方**没有**「每个路由组必须有自己的 layout」这条规则——layout 在组内是可选的，只有在多 root layout 场景下才有结构性要求。

### 6.2 并行路由 `@slot`：一个 layout 渲染多个子页面

**结论**：`@folder` 定义命名 slot，让一个 layout 同时（或按条件）渲染多个「子页面」——dashboard、社交 feed、modal 的基础设施。slot 作为 props 传入父 layout；**slot 不是路由段、不影响 URL**；`children` 是隐式 slot（`app/page.js` 等价于 `app/@children/page.js`）。

```jsx
// app/dashboard/layout.js —— slot 以文件夹名（去掉 @）作为 prop
export default function Layout({ children, team, analytics }) {
  return (
    <>
      {children}
      {team}
      {analytics}
    </>
  );
}
```

**机制**：每个 slot 是独立的渲染单元，可独立流式、独立配置 loading/error；软导航中路由器做**部分渲染**——官方原文：*"During client-side navigation, Next.js will perform a partial render, changing the subpage within the slot, while maintaining the other slot's active subpages, even if they don't match the current URL."* 在 slot 内部读激活子页用 `useSelectedLayoutSegment('slot')`（如 `@auth` 下的 `login` 页返回 `"login"`）。

**default.js 与导航回退问题**（高频坑）：slot 的激活状态只在软导航中可恢复。官方原文：*"**Hard Navigation**: After a full-page load (browser refresh), Next.js cannot determine the active state for the slots that don't match the current URL. Instead, it will render a `default.js` file for the unmatched slots, or `404` if `default.js` doesn't exist."* —— 刷新 `/settings`（该 URL 只被 `@team` 匹配）时，`@analytics` 渲染 `default.js`；不写就 404。`children` 同为隐式 slot，父页面状态无法恢复时同样需要 `default.js`。**Next 16 起所有 slot 强制显式 `default.js`**（1.3）：

```jsx
// app/dashboard/@analytics/default.js —— 16 的显式表达：slot 没匹配上就不渲染
export default function Default() {
  return null;
  // 或 notFound()：显式 404，对应旧行为
}
```

**边界与代价**：两个容易翻车的点：

1. **条件渲染不等于条件执行**。官方原文：*"Both slots render on the server, regardless of which one the layout returns."* —— layout 里 `role === 'admin' ? admin : user` 只是决定展示谁，`@admin` 的取数照样执行、输出照样下发；鉴权必须做在每个 slot 的页面内部或 Data Access Layer。
2. **软导航残留**。导航到不再匹配某 slot 的路由后，该 slot 内容**保持可见**（这是部分渲染语义的一部分）。modal 场景里这意味着「关不掉」——官方 modal 模式的解法是给 slot 配一个返回 `null` 的 catch-all 页（`@modal/[...catchAll]/page.js` return null），导航到任何不匹配路径时 slot 渲染 null、modal 关闭。

**实践/追问**：并行路由不是「多个 page 并排」的语法糖，而是一套独立的子路由系统——每个 slot 有自己的 page/layout/loading/error/default 层级。用它换到的是「同一 URL 下多区域独立导航」的能力，付出的是 default.js 纪律与状态恢复的心智成本。

### 6.3 拦截路由 `(.)` `(..)` `(...)`：modal 场景

**结论**：拦截路由让「另一部分的应用路由」被加载进**当前 layout**——典型场景：feed 里点图，图片以 modal 覆盖在 feed 上，URL 地址栏同步更新为图片路由但不切走。四个约定：

| 约定 | 匹配层级 |
| --- | --- |
| `(.)` | 同级段 |
| `(..)` | 上一级段 |
| `(..)(..)` | 上两级段 |
| `(...)` | `app` 根目录 |

**机制（软/硬导航的行为分裂是特性）**：

- **软导航（站内点击）才拦截**：官方原文——*"when clicking on a photo in a feed, you can display the photo in a modal, overlaying the feed. In this case, Next.js intercepts the `/photo/123` route, masks the URL, and overlays it over `/feed`."*
- **硬导航（分享链接、刷新）不拦截**：*"when navigating to the photo by clicking a shareable URL or by refreshing the page, the entire photo page should render instead of the modal. No route interception should occur."*

这个分裂正是 modal 的四个经典问题的官方解：URL 可分享（分享出去打开完整页）、刷新保留上下文（或不保留，取决于设计）、后退关 modal、前进重开 modal。

**边界与代价（深层拦截的坑）**：`(..)` 的层级按**路由段**数、不按文件系统数——官方原文：*"The `(..)` convention is based on *route segments*, not the file-system. For example, it does not consider `@slot` folders in Parallel Routes."* 典型例子：`@modal` slot 下建 `(..)photo` 能拦截 `/photo`，因为 `@modal` 是 slot 不算段，`photo` 路由实际只高一层「段」。深层目录结构里很容易数错层级，实践中尽量把拦截目标设计在 `(.)` 一层（官方 nextgram 示例即如此），复杂场景用 `(...)` 直指根。

**实践/追问**：拦截路由几乎总是与并行路由成对出现——`@modal` slot 提供挂载点、`(.)photo` 提供被拦截内容、`@modal/[...catchAll]`（return null）负责关闭、`default.js` 兜硬导航。单用拦截不用并行，modal 没有稳定的容器；单用并行不用拦截，URL 直接跳走、丢上下文。

---

## 7. 导航 API 全景：Link / useRouter / redirect / notFound

### 7.1 一张表

| API | 可用位置 | 行为 | 关键细节 |
| --- | --- | --- | --- |
| `<Link href>` | server/client 均可 | 声明式软导航 | 渲染 `<a>`；进入视口自动预取；默认滚动到顶（`scroll={false}` 关闭） |
| `router.push(href)` | client（`useRouter`） | 入栈导航 | `scroll` 选项；16 起支持 `transitionTypes`（传给 React `addTransitionType`，配合 View Transitions） |
| `router.replace(href)` | client | 替换栈顶，不新增历史项 | 选项同 push |
| `router.back()` / `router.forward()` | client | 浏览器历史栈 | 官方明确：不触发 View Transition 动画 |
| `router.refresh()` | client | 重取当前路由数据、重渲染 Server Components | 合并 payload **不丢** client state 与滚动；清当前路由 Client Cache，**不清**服务端缓存 |
| `router.prefetch(href)` | client | 手动预取 | 15.4.0 起 `onInvalidate` 回调（预取数据失效时触发） |
| `redirect(path, type?)` | server 渲染期 / Server Function / Route Handler / client 渲染期 | 抛 `NEXT_REDIRECT` 终止渲染并跳转 | 默认 307；Server Function 内默认 `push`；无 JS 表单提交 303 |
| `permanentRedirect()` | 同上 | 308 永久重定向 | 官方口径：prefer 308 over 307 时使用 |
| `notFound()` | Server Component / Server Function / Route Handler | 抛 `NEXT_HTTP_ERROR_FALLBACK;404` | 最近 `not-found` 边界接管 + 注入 `<meta name="robots" content="noindex">` |

**一句话分工**：页面间跳转用 `<Link>`；事件回调里的编程式跳转用 `useRouter`；渲染管线里的「发现异常状态」用 `redirect`/`notFound`（它们靠抛错工作，是渲染流程的一部分，不是命令式指令）。

### 7.2 `<Link>` 与 prefetch 语义

**结论**：Link 的预取在**进入视口**时触发、**只在 production 生效**，`prefetch` prop 的三个值对应三种「预取到哪一层」的策略：

官方文档原文口径：

- `"auto"` / `null`（默认）：*"Prefetch behavior depends on whether the route is static or dynamic. For **static routes**, the full route will be prefetched (including all its data). For **dynamic routes**, the **partial route down to the nearest segment with a `loading.js` boundary** will be prefetched."*
- `true`：*"The full route is prefetched for both static and dynamic routes."*（Partial Prefetching 开启时，语义变为预取 App Shell + 与该 URL 相关的缓存内容）
- `false`：*"Prefetching will never happen both on entering the viewport and on hover."*

| 值 | 静态路由 | 动态路由 |
| --- | --- | --- |
| `false` | 不预取（视口与 hover 都不发） | 不预取 |
| `"auto"`/`null`（默认） | 全量（含数据） | **到最近 `loading.js` 边界为止**（骨架） |
| `true` | 全量 | 全量（Partial Prefetching 下为 App Shell + URL 相关缓存） |

**机制**：过期重预取——*"If the prefetched data has expired by the time the user hovers over a `<Link />`, Next.js will attempt to prefetch it again."* 15.4.0 起 `"auto"` 成为默认行为的别名。动态路由默认只预取到 loading 边界意味着：骨架先到、点击秒开，真实数据点击后随流补齐——loading.js 因此有了第二个身份：**预取的截断点**（8.2 展开）。

**边界与代价**：预取不是免费的——`prefetch={true}` 会把动态路由全量 payload 拉进客户端，列表页几十个 `true` 就是几十次全量请求（16.0 的 layout 去重缓解了传输体积，8.3）；开发环境不预取，别在 dev 里用 Network 面板验证预取行为。

### 7.3 `useRouter`（next/navigation）与 Pages Router 的差异

**结论**：App Router 的 `useRouter` 是纯导航控制器——**没有** `query`、没有 `pathname`、没有 `router.events`；读 URL 的职责全部拆给了独立 hooks。

| Pages Router（`next/router`） | App Router 替代 |
| --- | --- |
| `router.pathname` | `usePathname()` |
| `router.query` | `useSearchParams()`（查询参数）/ `useParams()`（动态段） |
| `router.events` | 组合 hooks：`useEffect` 监听 `usePathname`/`useSearchParams` 变化 |

官方迁移文档口径：*"The `pathname` string has been removed and is replaced by `usePathname()`"*、*"The `query` object has been removed and is replaced by `useSearchParams()`"*。Pages Router 全面对照见 [Pages Router vs App Router](pages-router-vs-app-router.md)，本文不重复。

**机制**：`router.refresh()` 的行为官方原文：*"Making a new request to the server, re-fetching data requests, and re-rendering Server Components. The client will merge the updated React Server Component payload without losing unaffected client-side React (e.g. `useState`) or browser state (e.g. scroll position). This clears the [Client Cache] for the current route, but does **not** invalidate the server-side cache."* —— 与 `revalidatePath`/`revalidateTag` 的分工（一个动客户端缓存、一个动服务端缓存）见 [缓存系统专题](caching-system.md)。

**边界与代价**：官方安全提示值得背下来——*"You must not send untrusted or unsanitized URLs to `router.push` or `router.replace`"*：`javascript:` URL 会在页面上下文执行，这是 XSS 入口。另外官方推荐优先 `<Link>`：*"Use the `<Link>` component for navigation unless you have a specific requirement for using `useRouter`."*

### 7.4 `redirect()` / `permanentRedirect()` / `notFound()`：靠抛错工作

**结论**：这三个函数都是「渲染管线内的控制流」：内部抛出特定错误、终止当前段渲染，由框架捕获后转换成跳转/404 UI。**因此不能被业务代码的 try/catch 捕获。**

**机制**（官方原文）：

- redirect：*"Invoking the `redirect()` function throws a `NEXT_REDIRECT` error and terminates rendering of the route segment in which it was thrown."* 以及 *"redirect throws an error so it should be called **outside** the `try` block when using `try/catch` statements."*
- notFound：*"Invoking `notFound()` throws a `NEXT_HTTP_ERROR_FALLBACK;404` error and terminates rendering of the route segment where it was thrown. Next.js also injects a `<meta name="robots" content="noindex" />` tag."*

两者都返回类型为 `never`——不需要 `return redirect()`，且 TypeScript 能据此做控制流收窄（`if (!user) { notFound() }` 之后 `user` 非空）。

```tsx
export default async function Profile({ params }: PageProps<'/user/[id]'>) {
  const { id } = await params;
  const user = await fetchUser(id);
  if (!user) notFound();          // 404 UI + noindex
  if (!user.isActive) redirect('/login'); // 307 跳转
  return <ProfileView user={user} />;
}

// 反例：try/catch 会吞掉控制流
try {
  await mutate();
  redirect('/done');  // ❌ NEXT_REDIRECT 被 catch 吞掉，跳转失效
} catch (e) {
  report(e);
}
// 正解：redirect 放 try 外；必须在 catch 附近处理时用 unstable_rethrow 先放行框架错误
```

**边界与代价**：

| 细节 | 官方口径 |
| --- | --- |
| 状态码 | redirect 默认 307（保留请求方法，如 POST）；`permanentRedirect` 308；Server Function 渐进增强表单提交 303 |
| `type` 参数 | `'replace'`（渲染期默认）/ `'push'`（Server Function 内默认）；**Server Components 中无效** |
| 可用位置 | Server/Client Component **渲染期**、Server Function、Route Handler；client **事件处理器不可用**（用 `useRouter`）；渲染前重定向用 `next.config` 或 proxy |
| client 渲染期 redirect | SSR 首载时表现为服务端重定向 |
| 404 时序 | `notFound()` 在响应流开始前 → 真 404 状态码；已在流中（Suspense 内）→ 保持 200 + noindex |
| 被吞风险 | try/catch 抑制后 not-found UI 不渲染；开发期日志报 `unhandledRejection: NEXT_HTTP_ERROR_FALLBACK;404` |

---

## 8. 软导航时序与预取策略

### 8.1 软导航：只请求目标路由的 RSC payload

**结论**：软导航（站内 Link/`router.push`）不发整页 HTML——路由器只请求目标路由的 RSC payload，与客户端现有树按段对账：变化的段替换渲染，未变的 layout 原样保留。序列化协议与 payload 结构（server 渲染结果 + client 组件占位与 JS 引用 + props）见 [SSR 与 Server Components](../react/ssr-and-server-components.md)，本文只看路由层的时序。

```mermaid
sequenceDiagram
    participant U as 用户
    participant R as App Router（客户端）
    participant C as 预取缓存（Router Cache）
    participant S as 服务器
    U->>R: 点击 <Link href="/blog/hello">
    R->>C: 查询预取缓存
    alt 缓存命中
        C->>R: 返回已预取的各段 payload（骨架或全量）
    else 未命中
        R->>S: 请求目标路由 RSC payload
        S->>R: 按段返回（复用段不重发）
    end
    R->>R: 按段对账：变化段合并、未变 layout 保留（状态不丢）
    R->>U: URL 更新，页面渲染（无整页 HTML）
```

**机制**：对账的最小单位是「段」——`app/blog/[slug]` 下从 `/blog/a` 导航到 `/blog/b` 时，root layout 与 blog layout 都不重渲染，只有 `[slug]` 段被替换（2.1 的官方口径）。这也是「layout 里放持久化 UI」能成立的原因。

**边界与代价**：软导航的一切便利都以「两端都是 React 树」为前提——`<a>` 原生跳转、跨 root layout 导航（6.1）、硬刷新都会退回完整请求路径。

### 8.2 预取优先级分层：静态全量 / 动态到 loading 边界

**结论**：默认（`"auto"`）预取天然分两层——静态路由预取全量 payload，动态路由只预取到最近 `loading.js` 边界。分层的目的：让「点击瞬间必有东西可显示」的成本对静态页是全量秒开、对动态页是骨架秒开 + 数据随流。

**机制**：动态路由的骨架能「先到」是因为 `loading.js` 产出的 fallback UI 可以独立于动态数据被预渲染和预取（官方 loading 页：*"The fallback UI is **prefetched**, making navigation immediate unless prefetching has not completed."*）。点击后 payload 到达，Suspense 边界内的真实内容流式补齐——与首次访问的流式 SSR 是同一套机制，只是触发点从「HTML 流」换成「payload 合并」。

**边界与代价**：分层的盲区在 layout——若目标路由的 layout 含未缓存取数，骨架预取挡不住 layout 渲染（9.1 的 layout 数据 caveat）；此时导航退化成「等服务器」，Instant Navigations 的 Stream/Cache 模型就是为这类页面设计的（8.4）。

### 8.3 Next 16 Enhanced Routing：layout 去重与增量预取

**结论**：Next 16 重写了预取缓存（官方口径 *"Complete rewrite with layout deduplication and incremental prefetching"*），无需改代码、全应用受益。

| 机制 | 官方描述 |
| --- | --- |
| Layout deduplication | *"When prefetching multiple URLs with a shared layout, the layout is downloaded once instead of separately for each Link. For example, a page with 50 product links now downloads the shared layout once instead of 50 times."* |
| Incremental prefetching | *"Next.js only prefetches parts not already in cache, rather than entire pages."* 且：链接离开视口**取消请求**；hover 或重回视口时**提高优先级**；数据失效时**重新预取** |
| 与 Cache Components 协同 | *"Works seamlessly with upcoming features like Cache Components."* |

**边界与代价**：官方明说的 trade-off——*"You may see more individual prefetch requests, but with much lower total transfer sizes."* 单请求数上升、总传输下降；监控告警如果按「请求数」配额，升级 16 后要重新校准基线。

### 8.4 Instant Navigations（16.3）：Stream / Cache / Block 与 Activity 状态保留

**结论**：Next 16.3（2026-08-03 stable；预览公告 2026-06-25）引入 Instant Navigations——一组 **opt-in** 行为，让服务端驱动的应用获得 SPA 式瞬时导航。开启需要两个 flag：

```ts
// next.config.ts
const nextConfig: NextConfig = {
  cacheComponents: true,     // 16.0 起由 experimental.dynamicIO 更名而来
  partialPrefetching: true,  // Partial Prefetching
};
```

**机制（Stream / Cache / Block）**：路由里有 `await` 时，开发者三选一，让点击瞬间「必有东西可显示」：

| 选项 | 声明方式 | 用户看到的 |
| --- | --- | --- |
| Stream | 慢取数包进 `<Suspense>` | 立即出现 loading shell，内容随流补齐 |
| Cache | `'use cache'` 标记可缓存取数 | 立即复用上次缓存的 UI，无加载态 |
| Block | `export const instant = false`（page 或 layout） | 维持「等服务器」的导航——官方明示的 opt-out（如博客文章不想闪骨架） |

配套能力：**Instant Insights**（DevTools 自动暴露「不够 instant」的导航）、**Partial Prefetching**（每路由一个可复用 shell——20 个同路由链接从 20 次预取请求变 1 个 shell）、ISR 的未预渲染 URL 可对首个访问者直接给 loading shell、`instant()` Playwright 测试助手防回退。官方明确：*"The behaviors behind Instant Navigations will become the default in a future major version."*

**状态保留（cacheComponents + React Activity）**：`useRouter` 文档官方口径——*"When `cacheComponents` is enabled, the App Router preserves Client Component state across navigations using React `<Activity>`."* 被移出视口的路由以 Activity 的 hidden 状态保留客户端实例，后退/前进时状态原样恢复。配套的 `router.bfcacheId`（随段刷新、back/forward 与 refresh 时不变）用于「新导航要重置、历史导航要保留」的键控——官方把它定位为迁移逃生舱：*"prefer resetting state explicitly in an event handler ... Use `bfcacheId` only as a last resort."*

**边界与代价**：Instant Navigations 是 16.3 的 opt-in 行为集，16.0~16.2 的默认行为不变；依赖它做状态保留意味着绑定 cacheComponents 模型（渲染与缓存策略全面迁移，见 [渲染策略专题](rendering-strategies.md) 与缓存专题）——按路由逐步采纳，而不是全局一把开。

---

## 9. loading.js 与导航期间的边界行为

### 9.1 loading.js = 约定化的 Suspense 边界

**结论**：`loading.js` 就是 React Suspense 边界的文件约定封装：同段内它嵌在 `layout.js` 里，自动把 `page.js`、`not-found.js` 与嵌套 `layout.js` 包进一个 `<Suspense>`；**不包**同段的 `layout.js`/`template.js`/`error.js`（1.2）。

```tsx
// app/blog/[slug]/loading.tsx —— server 组件即可，不接收任何 props
export default function Loading() {
  return <PostSkeleton />;
}
```

**机制**（官方 loading 页口径）：导航期间该边界的行为有三条——fallback **可被预取**（导航瞬时，除非预取未完成）；导航**可中断**（改变目标不需要等上一路由加载完）；**共享 layout 在新段加载期间保持可交互**。手动 `<Suspense>` 提供更细粒度的 fallback 控制，两者可组合；React 层的边界揭示节流与粒度设计见 [组件模式专题（7.3）](../react/component-patterns.md)。

**边界与代价**：`loading.js` 的盲区正是 1.2 的层级规则——同段 layout/template 出错它管不了（error.js 在内层负责 page 侧），layout 自身的运行时数据它也挡不住（2.2 的 layout 数据 caveat）。一个 `loading.js` 只保证「page 及以下」的瞬时反馈。

### 9.2 导航期间的 error / not-found 行为

**结论**：导航中触达目标段时，四类边界各司其职——normal 内容、等待、404、错误分别落在 page、loading、not-found、error；同一张表也能回答「谁抓不到谁」。

| 导航中发生的事 | 落点 | 行为 |
| --- | --- | --- |
| 正常渲染 | `page.js` | payload 合并、Suspense 内流式补齐 |
| 数据/代码未就绪 | `loading.js`（或更近的手动 Suspense） | 显示 fallback；fallback 已预取则瞬时 |
| 业务判定资源不存在 | `notFound()` → 最近 `not-found` 边界 | 404 UI + noindex（流开始后保持 200） |
| 渲染抛错（page/嵌套 layout） | 最近 `error.js` 边界 | 显示错误 UI；`retry()`（16.3 稳定）重取并重渲染边界内 children，`reset()` 仅清错误态重渲染（官方建议优先 retry） |
| 同段 `layout.js`/`template.js` 抛错 | **不被本段 error 抓住** → 冒泡父段边界，root 级由 `global-error.js` 接管 | global-error 自带 `<html>`/`<body>`、替换 root layout 渲染，不支持 metadata 导出 |

**机制**：`error.js` 必须 `'use client'`（官方注释原文 *"Error boundaries must be Client Components"*）；server 组件抛出的错误以脱敏后的 `Error` 送达客户端（防泄漏），`error.digest` 是与服务器日志对账的哈希；在 error 组件内重新 `throw` 可把错误手动冒泡给父边界（官方口径）。React 层 ErrorBoundary 的捕获范围（渲染管线内 vs 异步回调）见 [组件模式专题（6.2）](../react/component-patterns.md)。

**实践/追问**：生产排查路径——客户端错误面板拿 `error.digest` → 服务端日志按 digest 找原始异常 → 定位段 → 检查该段是否有本段 error.js（layout 错误会跳过它）。root 之外每个「会失败的数据段」配一个 `error.js` 是最经济的兜底密度。

---

## 10. 边界与代价：URL 为真相源、导航丢状态、级联成本

### 10.1 URL 为真相源：searchParams 驱动的列表

**结论**：筛选、分页、排序这类「用户会分享、会后退、会刷新」的视图状态应写进 URL（searchParams），由 URL 驱动渲染；代价是该 page 进入动态渲染，且 client 侧读取需要 Suspense 包裹。

```tsx
// app/products/page.tsx —— server：URL 为真相源，可分享可 SSR
export default async function ProductsPage({
  searchParams,
}: {
  searchParams: Promise<{ page?: string; tag?: string }>;
}) {
  const { page = '1', tag } = await searchParams;
  const items = await getProducts({ page: Number(page), tag });
  return <List items={items} page={page} tag={tag} />;
}
```

```tsx
// client 交互组件：改 URL 而不是改本地 state（软导航走 searchParams）
'use client';
import { useRouter, usePathname, useSearchParams } from 'next/navigation';

export function TagFilter() {
  const router = useRouter();
  const pathname = usePathname();
  const params = useSearchParams();

  return (
    <select
      value={params.get('tag') ?? ''}
      onChange={(e) => {
        const next = new URLSearchParams(params);
        e.target.value ? next.set('tag', e.target.value) : next.delete('tag');
        router.push(`${pathname}?${next}`); // URL 是唯一真相源
      }}
    />
  );
}
```

**边界与代价**：官方口径的两条约束——page 使用 `searchParams` 即 opts into dynamic rendering（4 章第 5 节）；client 的 `useSearchParams()` 在预渲染期间会让渲染走到最近 Suspense 边界转 CSR，所以消费它的 client 组件要被 Suspense 包住，否则整页静态渲染失效。与「本地 state 驱动」的取舍：URL 驱动换来可分享/可后退/SSR 一致，换来的是每次筛选一次服务器往返——重交互的筛选面板可以本地 state + 防抖后同步 URL（URL 仍是可分享快照）。

### 10.2 导航丢状态：四种处理策略

**结论**：软导航中「page 级状态丢失」不是 bug 而是结构——新 page 是新挂载的组件实例。处理策略按代价从低到高：

| 策略 | 适用 | 说明 |
| --- | --- | --- |
| URL 为真相源 | 列表、筛选、tab | searchParams 恢复视图（10.1） |
| 状态上移 layout | 跨页面共享的 UI 状态 | layout 不重渲染（2.1），状态天然幸存 |
| cacheComponents + Activity | 重交互页面保留输入/滚动 | 16.3 线能力，跨导航隐藏保留实例（8.4） |
| `router.bfcacheId` | 迁移期逃生舱 | 官方明示 last resort（8.4） |

**边界与代价**：template 是反面工具——它会主动清状态（第 3 章），出现在「想保留状态」的路径上就是事故。

### 10.3 嵌套 layout 的级联成本

**结论**：「layout 不重渲染」限定在软导航的段对账内；layout 的成本在四个别处：

1. layout 读运行时数据 → 导航阻塞或 cacheComponents 下 build error（2.2）；
2. cacheComponents 下顶层 `await params` → 阻止 layout 预渲染（2.2）；
3. 多 root layout 跨组导航 → 整页 reload，软导航连续性断裂（6.1）；
4. layout 子树过大 → payload 中该段体积与对账成本上升——layout 的取数应少而重（认证态、导航数据），不做列表级取数。

**实践/追问**：升级 Next 16 的路由层破坏性变更清单（build 必现）：同步 params/searchParams/cookies/headers 移除、并行路由 slot 强制 `default.js`、prefetch 缓存行为重写（无需改码但请求数上升）、Turbopack 成为默认打包器。升级指南：`/docs/app/guides/upgrading/version-16`。

---

## 11. 高频追问集

**Q1：Link 和 a 标签的区别？**
期望答案：Link 渲染的就是 `<a>`，但接管了点击：拦截默认跳转改为软导航——只请求目标路由的 RSC payload、按段合并、复用未变 layout（状态保留），并进入视口自动预取；`<a>` 每次都是整页请求、整页重建，React 状态全丢。加分点：Link 默认滚动到顶（`scroll={false}` 关闭）；外链与不需要软导航的场景就该用 `<a>`。

**Q2：prefetch 什么时候不发请求？**
期望答案：四种不发：① 开发环境（预取只在 production 生效）；② `prefetch={false}`（视口与 hover 都不发）；③ 默认行为下动态路由只预取到最近 `loading.js` 边界、边界之后的部分不预取；④ 16.0 起链接离开视口取消进行中的预取请求（incremental prefetching）。加分点：hover 时若预取数据已过期会重新预取。

**Q3：为什么 params 要 await？**
期望答案：params 从「编译期可知的同步 prop」变成「运行时数据」——只有把读参数变成可挂起的 Promise 点，框架才能在不知道 URL 参数的情况下预渲染页面骨架（PPR/cacheComponents 的前提），也让 Suspense 能接管「读参数之后」的渲染。时间线：14 及以前同步 → 15 Promise + 兼容同步 → 16 移除同步访问（`await params` / `use(params)`）。迁移用官方 codemod，重点检查 layout 顶层 await（阻止预渲染）。

**Q4：并行路由刷新后 slot 丢失/404 怎么办？**
期望答案：刷新（硬导航）时 Next 无法从 URL 恢复不匹配 slot 的激活状态——这是机制不是 bug：软导航做部分渲染保留各 slot 状态，硬导航只能按 URL 匹配。处理：给每个 slot 写 `default.js`（Next 16 起强制，缺失 build 失败），返回 `null`（不渲染）或 `notFound()`（显式 404）；children 也是隐式 slot，同样需要 default.js 兜底。

**Q5：template 和 layout 的区别？**
期望答案：一个 key 的事——layout 跨导航持久、状态保留；template 被赋予 unique key（`<Template key={routeParam}>`），其段每次变化即重挂载：子组件 client state 清零、Effect 重跑、DOM 重建、Suspense fallback 每次导航都显示。用例：进出场动画、每次导航的加载占位、导航埋点。风险：放 root 级 = 每次导航全应用 remount；searchParams 变化不触发 remount，深层段变化不重挂上层 template。

**Q6：软导航时 layout 会重新渲染吗？**
期望答案：不会——官方口径 "layouts preserve state, remain interactive, and do not rerender"。机制是 RSC payload 按段对账，只有变化的段替换渲染。两个例外要说清：layout 读运行时数据会让导航阻塞（cacheComponents 下还要求显式 Suspense）；跨多个 root layout（路由组）导航会退化为整页 reload。

**Q7：redirect 为什么不能放 try/catch 里？**
期望答案：redirect/notFound 靠抛错工作（`NEXT_REDIRECT` / `NEXT_HTTP_ERROR_FALLBACK;404`），终止所在段渲染、由框架捕获转换——业务 try/catch 会先吞掉它，跳转/404 失效。正解：调用放 try 外；必须在 catch 附近处理时用 `unstable_rethrow` 先放行框架控制流错误。加分点：返回类型 `never`，TypeScript 自动收窄；Server Function 渐进增强表单提交发 303，其余默认 307/308。

**Q8：router.refresh() 和 revalidatePath() 有什么区别？**
期望答案：`refresh()` 动客户端：重取当前路由数据、重渲染 server 组件、合并 payload（保留 client state 与滚动），清当前路由的 Client Cache 但**不清**服务端缓存；`revalidatePath`/`revalidateTag` 动服务端：失效 Data Cache/Full Route Cache。写了数据库之后要「读己之写」，通常两者都要（Action 内调 revalidateTag + 前端状态自然随 payload 合并）。详见缓存系统专题。

**Q9：拦截路由为什么刷新就「失效」？**
期望答案：拦截只在软导航发生——站内点击才把目标路由装进当前 layout 并遮蔽 URL；直接访问 URL 或刷新渲染完整页面。这是设计而非缺陷：它让 modal 内容有可分享、可刷新的真实 URL，同时后退关 modal、前进重开。实现要点：`(..)` 按「路由段」数层级、slot 不算段；与并行路由 + catchAll-null 页 + default.js 配套使用。

**Q10：searchParams 驱动的列表页要注意什么？**
期望答案：① page 用 searchParams 即进入动态渲染（预渲染不再适用）；② client 侧 `useSearchParams()` 必须被 Suspense 包住，否则预渲染期间 CSR 化、破坏静态化；③ URL 为真相源换交互时要 push 新 searchParams 而不是改本地 state；④ 筛选高频场景本地 state 防抖 + 同步 URL 折中。加分点：Next 16.3 的 Partial Prefetching 下，URL 相关缓存内容会随 `prefetch={true}` 预取。

**Q11：Next 16 路由层有哪些破坏性变更？**
期望答案：① 同步访问 `params`/`searchParams`/`cookies()`/`headers()`/`draftMode()` 移除；② 并行路由所有 slot 强制 `default.js`（build 失败）；③ prefetch 缓存重写（layout 去重 + 增量预取，请求数上升但总传输下降）；④ Turbopack 默认打包器（`next build --webpack` 可退回）；⑤ `middleware.ts` 弃用改 `proxy.ts`。基线：16.0 于 2025-10-21 GA，16.x 为 Active LTS。

---

## 12. 参考资料

**Next.js 官方文档（文件约定与路由）**

- Layouts and Pages：<https://nextjs.org/docs/app/getting-started/layouts-and-pages>
- `layout.js` / `page.js` / `loading.js` / `error.js` / `template.js` / `default.js` / `not-found.js` 约定： <https://nextjs.org/docs/app/api-reference/file-conventions/layout>（其余同路径：`/loading`、`/error`、`/template`、`/default`、`/not-found`）
- 动态路由（三种段与 params Promise）： <https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes>
- Route Groups：<https://nextjs.org/docs/app/api-reference/file-conventions/route-groups>
- Parallel Routes（slot、default.js、部分渲染与硬导航）： <https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes>
- Intercepting Routes（`(.)`/`(..)`/`(...)` 约定与软/硬导航行为）： <https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes>

**Next.js 官方文档（导航 API）**

- `<Link>`（prefetch 三值语义、视口预取）： <https://nextjs.org/docs/app/api-reference/components/link>
- `useRouter`（push/replace/back/forward/refresh/prefetch、bfcacheId 与 Activity）： <https://nextjs.org/docs/app/api-reference/functions/use-router>
- `redirect`（NEXT_REDIRECT、307/303、try/catch 口径）： <https://nextjs.org/docs/app/api-reference/functions/redirect>
- `notFound`（`NEXT_HTTP_ERROR_FALLBACK;404`、noindex、状态码时序）： <https://nextjs.org/docs/app/api-reference/functions/not-found>

**Next.js 官方博客与支持策略**

- Next.js 16 发布公告（2025-10-21；Removals/Behavior Changes/Enhanced Routing）： <https://nextjs.org/blog/next-16>
- Next.js 16.3（2026-08-03；Instant Navigations、Partial Prefetching）： <https://nextjs.org/blog/next-16-3>
- Instant Navigations 专文（2026-06-25 预览；Stream/Cache/Block）： <https://nextjs.org/blog/next-16-3-instant-navigations>
- Support Policy（Active LTS / Maintenance LTS）： <https://nextjs.org/support-policy>
- 升级指南： <https://nextjs.org/docs/app/guides/upgrading/version-16>

**示例与兄弟专题**

- 官方 modal 示例仓库（并行路由 + 拦截路由）： <https://github.com/nextjs/nextgram>
- [Next.js 常见面试题总结](summary.md)、[渲染策略](rendering-strategies.md)、[缓存系统](caching-system.md)、[数据获取与 Server Actions](data-fetching-and-server-actions.md)、[Server/Client 边界](server-client-boundary.md)、[Pages Router vs App Router](pages-router-vs-app-router.md)
- React 层机制：[SSR 与 Server Components](../react/ssr-and-server-components.md)（水合、RSC Payload）、[组件模式（Suspense/lazy/错误边界）](../react/component-patterns.md)

---

## 附：一页速记

**文件约定**

1. 七个约定文件 = 一棵树上的七个插槽：`layout → template → error → loading(Suspense) → {page, not-found, 嵌套 layout}`；同段 layout/template 不在 error/loading 的包裹范围内，root layout 必须含 `<html>`/`<body>`。
2. layout 跨导航持久：preserve state、remain interactive、do not rerender——「跨页面存活」的 UI 放 layout。
3. template = unique key 的 layout：段变化即重挂载、状态清零、fallback 每次导航都显示；searchParams 不触发 remount；放 root 级 = 全应用每次导航 remount。
4. Next 16 强制并行路由 slot 显式 `default.js`（缺失 build 失败）：返回 `null` 或 `notFound()`；children 是隐式 slot 同样要兜。

**动态路由与参数**

5. 三种段：`[slug]`（单段）/ `[...slug]`（≥1 段）/ `[[...slug]]`（≥0 段，含父路径）；params 类型只有 `string`/`string[]`/`undefined`。
6. 匹配优先级：静态 > `[slug]` > `[...slug]` > `[[...slug]]`（长期约定）；官方明确的是冲突即报错（同名冲突、optional catch-all 与同路径 page、跨组同 URL）。
7. `generateStaticParams` 替代 `getStaticPaths`；`dynamicParams`（默认 true）决定清单外参数按需渲染或 404；cacheComponents 下 dynamicParams 不可用、generateStaticParams 至少返回一个参数。
8. params/searchParams 是 Promise：14 同步 → 15 Promise（兼容同步）→ 16 移除同步；原因：让读参数变成可挂起点，预渲染骨架（PPR/cacheComponents）才可能。
9. 用 searchParams 即动态渲染；client 读 `useSearchParams` 要 Suspense 包住。

**路由组 / 并行 / 拦截**

10. `(group)` 不进 URL；跨不同 root layout 导航 = 整页 reload；两组同 URL 报错。
11. `@slot` 并行路由：slot 是 prop 不是段、不影响 URL；软导航部分渲染保留 slot 状态，硬导航渲染 `default.js` 或 404；条件渲染不等于条件执行（两个 slot 都会在 server 跑取数）。
12. 拦截路由 `(.)`/`(..)`/`(...)` 只在软导航拦截、遮蔽 URL；刷新/分享渲染完整页——URL 可分享是设计目标；`(..)` 按「路由段」数，slot 不算段。

**导航 API**

13. Link = 接管点击的 `<a>`：软导航 + 视口预取 + 默认滚动到顶；prefetch：`false` 不发 / 默认（auto/null）静态全量、动态到最近 loading 边界 / `true` 全量（Partial Prefetching 下为 App Shell）；仅 production 预取。
14. useRouter（next/navigation）：push/replace/back/forward/refresh/prefetch；`pathname`/`query`/`events` 已移除，用 `usePathname`/`useSearchParams`/组合 hooks 替代；push/replace 喂不可信 URL = XSS。
15. `refresh()`：重取当前路由、保留 client state 与滚动、清当前路由 Client Cache 不清服务端缓存；与 revalidatePath/revalidateTag 分工 = 客户端 vs 服务端。
16. `redirect()`（`NEXT_REDIRECT`，307 默认/Action 内默认 push/无 JS 表单 303）与 `notFound()`（`NEXT_HTTP_ERROR_FALLBACK;404` + noindex）都靠抛错工作：不能被 try/catch 吞，`never` 返回类型自动收窄；流开始后 notFound 保持 200。
17. client 事件处理器里不能调 `redirect()`——用 `useRouter`。

**导航时序与预取**

18. 软导航只请求目标路由 RSC payload、按段对账、复用未变 layout；loading.js 既是 Suspense 边界又是动态路由预取的截断点。
19. Next 16 Enhanced Routing：layout 去重（50 个链接共享 layout 下载 1 次）+ 增量预取（缓存外才取、离屏取消、hover 提优先级、失效重预取）；代价 = 单请求数上升。
20. Next 16.3 Instant Navigations（opt-in：`cacheComponents` + `partialPrefetching`，未来 major 变默认）：Stream（Suspense）/ Cache（`use cache`）/ Block（`instant = false`）；cacheComponents 下用 React `<Activity>` 跨导航保留 client 状态，`bfcacheId` 是迁移逃生舱。

**一句话**

> App Router 的路由系统 = 文件约定的静态结构 + 「只取 payload、按段对账」的软导航协议 + 三层兜底（loading/error/not-found）+ 预取分层；回答任何路由问题时，先定位「这是哪个文件、哪个边界、哪一层预取」的机制问题，答案自然落地。
