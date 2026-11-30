# 嵌套路由与并行加载：路由模型、文件约定与资源管理

> 一句话概括：Remix 把「路由」从一个「URL → 组件」的映射表升级成了「URL 段树」——每一段同时是布局（`<Outlet/>`）、数据单元（loader）与错误边界，嵌套因此成为布局、数据、错误三者同构的地基；平行于这棵树，各段 loader 并行执行，资源导出按层级生效（links 按匹配链合并、meta 由最后一个导出的路由接管、handle 透传），整个框架的工程模型都从这棵树长出来。

预计阅读时间：大约 60 分钟

所属主题：[Remix 常见面试题总结](summary.md)

本文以 Remix v2（最终维护版线 2.17.x）为 API 基线：Remix v2 已于 2026-06-17 随 React Router v8 发布宣布 EOL，其框架特性已合并进 React Router 7+ Framework Mode（RR7 2024-11-22 发布；RR8 2026-06-17 发布）；Remix 3 是不基于 React 的新框架（2026-08-31 RC，与本文讨论的 React 路由模型是两条线，涉及处单独注明）。关键处注明 RR7/8 对应写法：v2 默认文件约定路由，RR7+ 默认 `routes.ts` 配置化路由、由 `@react-router/fs-routes` 保留文件约定。源码锚点用 `包名/路径#导出名` 形式，v2 源码对照 GitHub remix-run/remix 仓库 tag `remix@2.17.5`（路由匹配核心 `@remix-run/router` 是 React Router 仓库的独立包，不在该仓库内，涉及处单独标注）。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、4.1、4.4、5.1、7 | flat routes 怎么命名、`<Outlet/>` 怎么嵌套、meta 怎么写、prefetch 四个值 |
| 中级（1~3 年） | 全部，重点 1.4、2.2~2.4、3、4.2~4.3、5.2 | document request 与 client 导航的差异、folder routes、并行加载的代价、manifest 与 Fog of War |
| 高级（3 年+） | 1.3、3.2~3.3、5.2~5.3、6.2~6.3、7 | 与 v3 时代嵌套的本质差异、loader 间不能传数据的架构后果（middleware 的由来）、ScrollRestoration 与 location key |
| 选型/架构 | 1.2、2.4、3.2、5.3、7 的 Q4 | 嵌套 vs 平面路由 + 组件组合、routes.ts 迁移路径、与 Next.js 的瀑布对比、RR7/8 演进 |

目录：

1. 嵌套路由模型：路由树即 URL 段树
2. 文件约定（flat routes）
3. 并行加载
4. Route module 资源导出族
5. 预取与懒加载
6. 导航细节
7. 高频追问集
8. 参考资料

---

## 1. 嵌套路由模型：路由树即 URL 段树

### 1.1 路由树与 `<Outlet/>`：布局、数据、错误边界三同构

**结论**：Remix 的路由模型是一棵「URL 段树」——URL 的每一段对应一个 route module，一次导航匹配出从根到叶的一条链（matches），每个 match 同时贡献三样东西：**布局**（渲染在父级 `<Outlet/>` 里）、**数据**（自己的 loader）、**错误边界**（自己的 ErrorBoundary）。嵌套不是「页面包含页面的写法技巧」，而是数据加载与错误处理的空间划分方式。

以官方文档的演唱会例子（`app/routes/concerts.$city.tsx` 匹配 `/concerts/salt-lake-city`）为例，渲染结果是三层组件的嵌套：

```mermaid
flowchart TD
    A["root.tsx<br/>loader + <Links/> <Meta/> <Scripts/> <ScrollRestoration/>"] --> B["concerts.tsx<br/>loader + 侧栏/列表布局"]
    B --> C["concerts.$city.tsx<br/>loader + 城市详情"]
    C -.->|"渲染进"| O1["concerts.tsx 的 <Outlet/>"]
    B -.->|"渲染进"| O0["root.tsx 的 <Outlet/>"]
```

```tsx
// app/root.tsx：所有路由的根布局
import { Links, Meta, Outlet, Scripts, ScrollRestoration } from "@remix-run/react";

export default function Root() {
  return (
    <html lang="en">
      <head>
        <Links />
        <Meta />
      </head>
      <body>
        <Outlet />
        <ScrollRestoration />
        <Scripts />
      </body>
    </html>
  );
}

// app/routes/concerts.tsx：/concerts 段的布局
export default function Concerts() {
  return (
    <div style={{ display: "grid", gridTemplateColumns: "200px 1fr" }}>
      <Nav />          {/* 常驻侧栏：子路由切换时不会重建 */}
      <Outlet />       {/* 子路由渲染在这里 */}
    </div>
  );
}
```

**机制**：一次导航时路由器做三件事，全部按 matches 链进行——① 匹配出从 `root.tsx` 到叶子的完整路由链；② 为链上每个 route module 执行 loader（并行，见第 3 章）；③ 自顶向下渲染组件树，每个父级组件用 `<Outlet/>` 标注「我的子路由渲染在哪」。因为数据、布局、错误边界都锚定在同一个 route module 上，三者天然同构：某个段的数据失败，只降级该段所在的 `<Outlet/>` 区域——前提是该路由自身导出了 `ErrorBoundary`，否则冒泡到最近祖先的错误边界（机制详见 [错误边界专题](error-boundaries.md)），不影响兄弟段和祖先段。

**边界与代价**：嵌套把「布局复用」和「数据复用」绑在了一起，这是双刃剑——想复用布局就必须接受父级 loader 参与本次导航（哪怕子页面用不到它的数据）；反过来，如果 URL 的层级和 UI 的层级不一致，就要靠下文的 pathless 路由（`_auth.login.tsx`）解耦。

**实践/追问**：判断「这段 UI 要不要做成嵌套路由」的标准是看 URL——URL 段能表达层级（`/concerts/:city`）就嵌套，URL 不变的复合页面（仪表盘三块面板）用单路由 + 组件组合（见 7 的 Q4）。

### 1.2 为什么嵌套是 Remix 的核心

**结论**：Remix 官方哲学里，嵌套路由是「Web 的本源模型」的重新工程化：浏览器原生就支持嵌套（HTML 文档 → iframe），Remix 把这个模型扩展到「数据加载、代码分割、错误处理」三个原本各自为政的维度上。

嵌套在框架层面同时解决了四个问题，且四者共享同一棵树：

| 维度 | 嵌套带来的能力 | 反面（无嵌套模型的做法） |
| --- | --- | --- |
| 布局 | 父布局常驻，子路由切换只重渲染 `<Outlet/>` 区域 | 每个「页面」复制粘贴侧栏，切换时全页重建 |
| 数据 | 各段 loader 各管各的数据，子路由切换只重跑变化的段 | 每次进入页面重新拉一遍全部数据 |
| 错误 | 段级 ErrorBoundary，一坏只坏局部 | 一个组件抛错整页白屏 |
| 资源 | links 按匹配链合并；meta 由最后一个带 `meta` 导出的路由完全接管 | 全局一张表，页面间互相覆盖 |

**边界与代价**：嵌套模型对 URL 提出了要求——框架数据加载的粒度是「路由段」，如果业务上某块 UI 需要随交互频繁独立取数，那不属于路由层的事，放进 loader 之外的 fetcher（机制见 [表单、Fetcher 与乐观 UI](forms-fetchers-optimistic-ui.md)）或客户端状态管理，不要为了「复用数据加载」硬造 URL 段。

**追问：嵌套和「组件组合」是竞争关系吗？** 不是，是分工：URL 层级交给路由嵌套（可分享、可直达、错误边界按 URL 划分），组件树的复用交给 React 组合（props/children）。两者都用 `<Outlet/>` 与 children 表达，但前者改变 URL，后者不变。

### 1.3 与 React Router v3 时代嵌套的差异

**结论**：嵌套路由不是 Remix 发明——React Router v3 时代就有 `<Route>` 组件嵌套，但那时嵌套只是「布局嵌套」；Remix 把它升级成「布局 + 数据 + 错误 + 文档请求」四位一体的完整模型，这才是质的差异。

| 维度 | React Router v3 时代的嵌套 | Remix v2 的嵌套 |
| --- | --- | --- |
| 定义方式 | JSX 里链式嵌套 `<Route path="concerts"><Route path=":city"/></Route>` | 文件名点分（`concerts.$city.tsx`）→ 自动生成路由配置 |
| 布局复用 | 有（`this.props.children` / `<Outlet/>` 前身） | 有（`<Outlet/>`） |
| 数据加载 | **路由不管数据**，组件里自己 fetch，父组件不等待子组件 | 路由段自带 loader，服务端文档请求时全部并行执行 |
| 错误边界 | 路由不管错误，全靠组件树上的 ErrorBoundary | 每段 route module 可导出 ErrorBoundary，按段降级 |
| 文档请求 | 无此概念（纯客户端路由） | 每个 URL 是一个真实 HTTP 文档请求，服务端渲染整条 matches 链 |
| meta/links | 无内建机制 | route module 导出：links 按匹配链合并，meta 由最后一个导出 meta 的路由接管 |

**机制上的关键一跃**：v3 的嵌套只存在于「渲染树」里，数据是组件的私事；Remix 把「取数」从组件提升到路由，让框架在渲染前就**知道**整条链需要什么数据——并行加载（第 3 章）与 SSR 文档请求才成为可能。这段演进（Remix 的 router 在 RR 6.4+ 被吸收回 react-router，RR7 起「Remix 特性 = Framework Mode 特性」）的完整脉络见 [Remix 的哲学与演进](philosophy-and-evolution.md)。

**追问：RR7/8 里还要学这套吗？** 要——RR7 Framework Mode 的 loader/action/ErrorBoundary/文件约定（经 `@react-router/fs-routes`）就是本文这套模型的原样迁移，差异集中在路由定义入口（`routes.ts` 配置，见 2.4）与若干行为升级（如 middleware、single fetch）。

### 1.4 两种导航形态：document request 与 client navigation

**结论**：同一棵嵌套树在两种形态下行为不同——**document request**（首次进入、刷新、直达 URL）是一次真实 HTTP 请求，服务端渲染整条 matches 链、执行**全部** loader；**client navigation**（站内点击 `<Link>`）由客户端路由器接管，只执行**发生变化的路由段**的 loader，未变化的父布局既不重渲染也不重取数。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as Remix 服务器
    Note over B,S: 形态一：document request（直达 /concerts/salt-lake-city）
    B->>S: GET /concerts/salt-lake-city
    S->>S: 匹配 root→concerts→city，三个 loader 并行执行
    S->>B: 整页 HTML（含全部段的渲染结果）
    Note over B,S: 形态二：client navigation（站内从 /concerts 点进 /concerts/salt-lake-city）
    B->>B: 路由器只发现 city 段是新增的
    B->>S: ?_data=routes%2Fconcerts.%24city（仅 city 段的数据请求；路由 id 的 $ 按 URLSearchParams 编码为 %24）
    S->>B: city loader 的 JSON
    B->>B: 只有 <Outlet/> 区域重渲染，侧栏不动
```

**机制**：client navigation 的「增量」来自路由树的结构化信息——路由器知道哪些段复用、哪些段新增（新增段才需要 loader 数据与 JS 模块），所以侧栏不闪烁、父级 loader 不重跑。父级 loader 何时重跑由 `shouldRevalidate` 决定：默认按 pathname/params 判断，参数未变的父布局不重跑；search params 变化默认全量重跑；single fetch 下祖先默认也重跑。完整的数据流与 revalidate 语义见 [Loader、Action 与数据流](loader-action-data-flow.md)。

**边界与代价**：增量导航是「站内跳转」的福利，不是「刷新」的——一旦发生 document request（刷新、直达、外链），服务端无法复用任何客户端状态，全部 loader 照跑（高频追问 7.1 会展开这个点的面试答法）。

---

## 2. 文件约定（flat routes）

### 2.1 全量约定速查

**结论**：v2 默认使用 flat routes 文件约定——`app/routes/` 下的文件名即路由定义，核心规则只有三条：**点分（`.`）造层级**、**`$` 造动态段**、**下划线管布局参与权**。以下全部规则均经官方文档（v2.remix.run）核实。

| 文件名 | URL | 语义 |
| --- | --- | --- |
| `_index.tsx` | `/` | index 路由：父段 URL 本身渲染的内容 |
| `about.tsx` | `/about` | 静态段 |
| `concerts.$city.tsx` | `/concerts/:city` | 动态段，`params.city` 取值 |
| `concerts.tsx` + `concerts._index.tsx` | `/concerts` | 父布局 + index 子路由 |
| `concerts_.mine.tsx` | `/concerts/mine` | **尾下划线**：URL 有此段，但**不嵌套进 `concerts.tsx` 的布局**（直接挂在 root 下） |
| `_auth.login.tsx` | `/login` | **头下划线（pathless/layout route）**：`_auth` 不出现在 URL，只作为布局参与嵌套 |
| `($lang)._index.tsx` | `/` 与 `/:lang` | 可选段：括号包裹，段可缺席 |
| `$.tsx` | 其余所有 URL | splat：匹配剩余全部路径（含 `/`），`params["*"]` 取值 |
| `sitemap[.]xml.tsx` | `/sitemap.xml` | `[]` 转义：让 `.`、`$`、`_index` 等约定字符回到字面义 |

**机制**：点分命名在内部会转换成路由配置——`concerts.$city.tsx` 与目录形态 `concerts/$city.tsx`（目录 + 子文件）生成的路由**完全等价**，两种风格可混用；`_index` 是「父 URL 的 index 子路由」这一语义的文件表达。动态段取值用 `useParams()`（route module 内 `loader({ params })` 直接收参；splat 的值在 `params["*"]`）。

**边界与代价**：两个高频坑——① **可选段的贪婪匹配**：官方文档明确指出「optional segments match eagerly」，`($lang)._index.tsx` 与 `($lang).$productId.tsx` 并存时，单段 URL `/american-flag-speedo` 会先匹配可选段 `/:lang` 而非 `/:productId`，需要在 loader 里校验 `params.lang` 是否合法语言码并 redirect；② **尾下划线 vs 头下划线**方向相反：`concerts_` 是「我不进父布局」，`_auth` 是「我是布局但我不占 URL 段」，混记是最高频错误。

### 2.2 folder routes 与 co-location

**结论**：任何点分路由都可以改写为「目录 + `route.tsx`」形态，目录内其余文件不成为路由——这是官方推荐的规模化组织方式（co-location：路由专属模块放在路由旁边）。

```text
# 以下两两等价：
app/routes/app.tsx                    ⇔ app/routes/app/route.tsx
app/routes/app._index.tsx             ⇔ app/routes/app._index/route.tsx

# co-location：路由专属组件/服务端模块与 route.tsx 同目录
app/routes/
├── app.projects/
│   ├── route.tsx               # 路由模块本体
│   ├── get-projects.server.ts  # 仅服务端（.server.ts 保证不进客户端 bundle）
│   └── project-card.tsx        # 路由专属 UI
└── app.tsx                     # 或写作 app/route.tsx
```

**机制**：目录名（含点分）完全决定路由路径，`route.tsx` 决定路由模块；官方 file conventions 的口径是「路由文件夹内只有 `route.tsx` 是路由模块」——`app/routes/about/header/route.tsx` 这类更深层的目录不会被当作独立路由注册。官方规模化建议是「每个路由都做成目录，路由专属模块进目录，共享模块放 `routes/` 外」——好处是改路由专属代码不会牵连他人、共享模块一眼可辨。

**边界与代价**：`route.tsx` 这个文件名是目录形态的魔法入口，搜索代码时容易漏；团队约定上要么全用点分文件、要么全用目录，半混用会让路由表难以脑内重建。

### 2.3 `_folder` landing 模式

**结论**：`_landing.tsx`（pathless 布局）+ `_landing._index.tsx` 的组合是官方文档给出的「营销落地页」模式——让首页与 about/contact 等页面共享一套**与应用主体不同的布局**（如无侧栏的大图头），且都不占 URL 段。

```text
app/routes/
├── _landing.tsx           # pathless 布局：URL 无痕迹，承载营销页公共头部/尾部
├── _landing._index.tsx    # 首页 /（在 _landing 布局内渲染）
├── _landing.about.tsx     # /about
├── _auth.tsx              # 另一套 pathless 布局：登录注册页
├── _auth.login.tsx        # /login
├── dashboard.tsx          # /dashboard（应用主体布局，直挂 root）
└── dashboard.$id.tsx      # /dashboard/:id
```

**机制**：同一层 URL 空间可以按布局切成多个 pathless 组（`_landing.*`、`_auth.*`），嵌套关系看文件名的**布局前缀**而不是 URL——`/about` 与 `/login` 都在根 URL 层级，但分属两个互不相干的布局树。`_auth.tsx` 自身可以没有组件导出（纯布局），其 loader 也能为整组子路由服务（如登录态检查）。

**边界与代价**：pathless 组让 URL 与布局彻底解耦，但路由表不再「URL 排序即文件排序」；route id（如 `routes/_landing.about`）会出现在 `useMatches`、`meta` 的 `matches` 参数与单数据请求的 `?_data=` 参数里，排查线上请求时按这个口径对号。

### 2.4 routes.ts：v3_routeConfig 与 RR7+ 的配置化路由

**结论**：v2 后期引入了 `routes.ts` 配置化路由作为向 RR7 迁移的桥：`future.unstable_routeConfig` 于 **2.14.0** 加入，**2.15.0** 稳定为 `future.v3_routeConfig`；启用后 Remix 内建文件路由被关闭，改由 `routes.ts` 声明。RR7+ 起配置化路由是**默认**，文件约定降级为可选包 `@react-router/fs-routes`（v2 侧的对应包 `@remix-run/fs-routes` 与其 API 一致）。

```ts
// vite.config.ts（v2，Vite 插件形态）
remix({ future: { v3_routeConfig: true } });

// app/routes.ts —— 最小迁移形态：保留文件约定（v2.15.0 stable 写法：default export）
import { flatRoutes } from "@remix-run/fs-routes";
import type { RouteConfig } from "@remix-run/route-config";

export default flatRoutes() satisfies RouteConfig;
```

版本归属注意：`export const routes` 是 **2.14.0 `unstable_routeConfig`** 时代的写法；**2.15.0** 稳定为 `v3_routeConfig` 后，`routes.ts` 必须 `default export`（如上例），官方文档与迁移指南均以 default export 为准。

**机制**：`routes.ts` 默认导出路由配置数组（`index()`/`route()`/`layout()`），文件约定被翻译成同一份数据结构——所以迁移到 RR7 时 `flatRoutes()` 原样保留、手写配置的换成 `@react-router/fs-routes` 或原生 `route()` 即可。该 flag 需要 Vite 插件（v2 后期主推 Vite，经典编译器不支持）。

**边界与代价**：注意版本归属——**v2 默认仍是文件约定，`routes.ts` 是迁移桥不是 v2 主路径**；面试或文档里把 routes.ts 说成 Remix v2 原生行为是常见错置。混合团队的建议：新项目直接 RR7+；存量 v2 项目按官方迁移指南先开 flag、再平移。

---

## 3. 并行加载

### 3.1 嵌套树上的 loader 并行执行

**结论**：一次导航匹配出的整条 matches 链，其 loader **同时开始执行、互不等待**——服务端 document request 如此，客户端导航亦然。loader 的执行顺序是「谁慢谁说了算」，总耗时约等于最慢的那个，而不是各段之和。

```mermaid
sequenceDiagram
    participant R as Router（@remix-run/router createRouter）
    participant L1 as root loader（300ms）
    participant L2 as concerts loader（200ms）
    participant L3 as city loader（500ms）
    Note over R: 匹配出 3 段，立即同时发起 3 个 loader
    R->>L1: start
    R->>L2: start
    R->>L3: start
    L2-->>R: 200ms 完成（先等）
    L1-->>R: 300ms 完成（先等）
    L3-->>R: 500ms 完成 → 整条链渲染
    Note over R: 总耗时 ≈ 500ms（max），而非 1000ms（sum）
```

**机制**：并行能力的地基在路由器内核 `@remix-run/router` 的 `createRouter`（React Router 仓库中的独立包，不在 remix 仓库 `packages/` 下，本文未在 v2 仓库内核验其内部路径）：`createRouter` 在导航时先匹配出完整 matches 数组，随后不按嵌套顺序逐层 await，而是同时启动各段的 loader（服务端由 Remix 的 document request 入口做同样的事）。因为每段 loader 的输入只依赖 URL 与自身参数、**不依赖父级 loader 的结果**，并行在契约上是安全的。数据从 loader 到组件的单向管道（`useLoaderData`、`json`/`defer`）见 [Loader、Action 与数据流](loader-action-data-flow.md)。

**边界与代价**：并行的前提是「loader 之间没有数据依赖」，这个前提**由你维护**而非框架检查——如果子段数据其实依赖父段结果，并行不会报错，只会逼你把依赖逻辑挪进子 loader 重复查询（3.3）。

**实践/追问**：Loader 里不要写「先取父级数据、再取子级数据」的串行逻辑来"配合"并行——那会把瀑布搬进单个 loader；真有依赖就拆段或用 `defer` 流式返回非关键数据（SSR 流式细节见 [SSR、水合与流式渲染](ssr-hydration-and-streaming.md)）。

### 3.2 与 Next.js Pages Router「父先于子」瀑布的对比

**结论**：Remix 的标志性卖点是「按嵌套路由并行取数」；Next.js Pages Router 的取数模型恰恰相反——`_app` 的数据先于页面数据**串行**执行，形成框架强制的瀑布。App Router 修正了这一点（layout 与 page 并行渲染取数），这一对比也是两框架选型的核心论据之一（完整选型见 [Remix vs Next.js 选型](remix-vs-nextjs-selection.md)）。

| 模型 | 取数顺序 | 总耗时模型 | 框架态度 |
| --- | --- | --- | --- |
| Remix v2 / RR7+（loader 模型） | 整条 matches 链并行 | ≈ max(各段) | 嵌套树驱动，框架编排 |
| Next.js Pages Router | `_app.getInitialProps` → `page.getInitialProps` 串行 | ≈ sum(父 + 子) | 框架顺序固定，开发者无法并行化两者 |
| Next.js App Router | layout 与 page 并行（RSC 渲染模型内） | ≈ max（受段内 await 影响） | RSC 数据流，机制见 [React SSR 与 Server Components](../react/ssr-and-server-components.md) |

**机制**：Pages Router 的瀑布是结构性的：页面渲染依赖 `_app` 完成注入 props，`_app.getInitialProps` 不结束，页面的取数无从开始；Remix 把「URL → 需要哪些数据」在渲染前就解析成 matches 链，取数与渲染树解耦，才得以并发。这也是 Remix 博客长期论证「框架知道得越多，瀑布越少」的原始论据。

**边界与代价**：并行快在「无依赖」场景；若业务天然串行（A 的输出是 B 的输入），并行模型反而要绕路（见 3.3）——此时框架不会自动退化成瀑布模型，需要开发者自行组织。

### 3.3 代价：loader 之间不能传数据、不能基于数据短路

**结论**：并行加载的结构性代价有二——① loader 之间**没有数据通道**：子 loader 拿不到父 loader 的结果，共享数据只能各自查询（或抽共享层）；② 父 loader **不能基于自己的数据**决定「不跑子 loader」：框架没有 loader 级的执行短路 API，鉴权拦截这类「父级否决」需求正是 middleware 要解决的问题。

| 需求 | 并行模型下的现实 | 出路 |
| --- | --- | --- |
| 子页面展示父级刚查过的数据 | 子 loader 拿不到，需重复查询或抽 `cache`/请求级缓存 | 共享数据层（模块级缓存、请求级记忆化） |
| 父级鉴权失败，子 loader 不该执行 | 无法「先看父级结果再决定」；子 loader 在并行模型下已同时启动 | 子路由各自鉴权；细粒度短路用 RR7+ Framework Mode 的 **middleware（RR 7.9 起 stable）** |
| 父子 loader 共享请求上下文 | loader 签名内没有彼此引用 | `context`（服务端）或 URL 参数显式传递 |

**机制**：这不是实现偷懒而是设计取舍——loader 一旦可以互相依赖，就必须串行执行，并行性与「数据路由」的简洁契约同时失效。Remix 时代的答案是「共享数据下放给基础设施，路由层保持平行」；RR 7.9 stable 的 middleware 补的是另一面：它提供了一个**有序、可短路**的执行层（auth/logging/重写类横切关注点），与 loader 的并行层正交。注意版本归属：**middleware 是 React Router 7.9+（Framework Mode）的能力，Remix v2 没有**。

**追问：既然不能短路，父 loader 里 redirect 有用吗？** 有——loader 返回 `redirect()` 会终止本次导航并重定向（这是并行的少数例外出口），所以「父级发现未登录 → redirect 到 /login」仍常见于入口层校验。但并行模型下子 loader 已同时启动：redirect 只终止导航/渲染，不能保证子 loader 未执行，也不能保护子路由的数据——子路由必须各自鉴权，细粒度短路见 RR7+ middleware。

---

## 4. Route module 资源导出族

### 4.1 meta：叶子路由完全接管，合并靠自己

**结论**：v2 的 `meta` 导出遵循「**最后匹配到的、带 `meta` 导出的路由完全接管**」——不是逐键智能合并。叶子路由写了 `meta`，父路由的 `meta` 整体失效（包括 title 与 og: 标签）；官方文档原话：*"Remix will take the last matching route with a `meta` export and use that"*，且给出理由 *"there is no obvious default"*（没有一种默认合并能满足所有场景，所以把合并权完全交给开发者）。

| 参数 | 内容 | 典型用途 |
| --- | --- | --- |
| `data` | 本路由 loader 的返回值 | title/description 带上页面数据 |
| `params` | 本路由的动态参数 | 拼接「城市名 - 演唱会」类标题 |
| `location` | 当前 `Location` 对象 | 按 `location.search` 定向输出标签 |
| `matches` | 整条匹配链（含各段 meta 输出） | **手动合并父级 meta 的唯一入口** |
| `error` | 触发错误边界的异常 | 错误页 title（meta 在 ErrorBoundary 场景仍会执行） |

**机制**：叶子「完全接管」意味着 `/projects/123` 若只有叶子写了 `meta`，父级的 `viewport`、og:image 全部消失——这是「为什么我的 SEO 标签丢了」的第一大根因。官方推荐的合并写法（additive + 去重 title）：

```tsx
export const meta: MetaFunction = ({ matches }) => {
  // 1) 收集所有父级 meta（additive）
  const parentMeta = matches.flatMap((match) => match.meta ?? []);
  // 2) 过滤父级 title，让叶子 title 能覆盖（仅 additive 合并时父 title 会残留）
  return [
    ...parentMeta.filter((meta) => !("title" in meta)),
    { title: "Projects | MyApp" },
  ];
};
```

`MetaDescriptor` 的渲染规则（官方口径）：默认渲染 `<meta>`，两个例外——`{ title: ... }` 渲染 `<title>`；`{ "script:ld+json": {...} }` 渲染结构化数据的 `<script type="application/ld+json">`（值会被序列化注入）。`{ tagName: "link", rel: "canonical", href: ... }` 可渲染 `<link>`，但样式表/图标类资源链接应使用 `links` 导出（4.2）。

**边界与代价**：完全接管是「无默认」的设计选择：智能合并（父级作底、子级覆盖）无法表达「子级想删掉父级的 og:image」这类需求，索性全权下放。工程对策：① 全局性标签（`viewport`、`charset`）直接写在 `root.tsx` 的 `<head>` 里，**不进 meta 导出**，天然免合并；② 把合并 helper 抽成共享函数（官方提供 merge-meta 思路的 gist），不要每个叶子复制一遍 flatMap。

**追问：父路由不放 meta、只在叶子放行不行？** 官方文档给的两个解法之一（另一个就是上面①）：父级干脆不导出 meta、把通用 meta 放在 index 路由——叶子接管语义下，父级 meta 一旦存在就必须被叶子显式合并。

### 4.2 links：样式、预加载与 PageLinkDescriptor

**结论**：`links` 导出声明「访问该路由时要注入哪些 `<link>` 标签」，返回两类描述符——**HtmlLinkDescriptor**（等价于普通 `<link {...props}/>`，任意标准属性）与 **PageLinkDescriptor**（`{ page: "/users/123" }`，预取目标页面的 JS 模块、loader 数据与样式表）。组件侧由 `root.tsx` 的 `<Links/>` 汇总渲染整条匹配链的 links。

```tsx
import type { LinksFunction } from "@remix-run/node";
import stylesHref from "../styles/concerts.css?url";

export const links: LinksFunction = () => [
  { rel: "icon", href: "/favicon.png", type: "image/png" },
  // 本地样式表：?url 拿到 Vite 处理后的 URL，生产环境带 hash 便于长缓存
  { rel: "stylesheet", href: stylesHref },
  // 资源预加载（字体注意 crossOrigin，否则二次下载）
  { rel: "preload", href: "/fonts/inter.woff2", as: "font", type: "font/woff2", crossOrigin: "anonymous" },
  // 预取用户可能去的页面资源
  { page: "/concerts/trending" },
];
```

**机制**：Vite 下 links 引用本地 CSS 需要 `?url` 后缀拿到资源 URL（Vite 对产物做内容指纹以支撑生产缓存）；裸 import（`from "./x.css"`）是 classic 编译器的语义，只有 classic 才直接返回 URL。另一条路径是 CSS side-effect import（`import "./styles.css"` 不接返回值），由 Vite 完成打包与提取，不必再走 links 导出（工程细节见 [Vite 与工程化专题](vite-and-engineering.md)）。`rel: "preload"`/`"prefetch"` 是普通 HTML link 属性透传，字体预加载必须带 `crossOrigin`（否则浏览器会以不同模式二次下载）——这是 HTML 层语义，Remix 不做包装。

**边界与代价**：`PageLinkDescriptor` 与 `<Link prefetch="render">`（5.1）能力重叠，官方提示后者通常更顺手；且两者都要节制——「为用户可能永远不去的页面下载大量 JS/数据」正是官方文档给出的反模式警告。

### 4.3 handle + useMatches：路由元数据通道

**结论**：`handle` 是 route module 的一个自由导出（任意可序列化数据），通过 `useMatches()` 在组件侧拿到**整条匹配链**（root → layout → … → 叶子，每项含 `id`/`pathname`/`params`/`data`/`handle`）——它是「把路由静态信息暴露给全局 UI 或埋点」的官方通道。

```tsx
// app/routes/dashboard.tsx
export const handle = { breadcrumb: "工作台", i18n: "dashboard" };

// app/root.tsx 的面包屑组件
import { useMatches, Link } from "@remix-run/react";

function Breadcrumbs() {
  const matches = useMatches();
  const crumbs = matches
    .filter((m) => (m.handle as any)?.breadcrumb)
    .map((m) => ({ path: m.pathname, label: (m.handle as any).breadcrumb }));
  return (
    <nav>
      {crumbs.map((c, i) => (
        <Link key={c.path} to={c.path}>{i > 0 && " / "}{c.label}</Link>
      ))}
    </nav>
  );
}
```

**机制**：`useMatches` 每项的 `data` 是该段 loader 的结果——所以 handle + data 组合能做出「分析埋点带路由数据」「i18n 命名空间随路由下发」这类模式；matches 自根向叶有序，天然适配面包屑、进度条（NProgress 类）等「需要知道你在树中哪一层」的 UI。

**边界与代价**：handle **不参与响应式更新契约**——它是路由配置的静态部分，放函数进去要自己保证闭包安全；放敏感数据则等于把服务端信息发往客户端（handle 随路由模块代码进入客户端，是网络上的东西）。

### 4.4 root.tsx 的组件家族与「并没有 scripts 导出」

**结论**：`root.tsx` 是文档壳，四个专用组件各司其职——`<Links/>` 渲染匹配链全部 links、`<Meta/>` 渲染最终接管路由的 meta、`<Scripts/>` 注入客户端入口与路由清单、`<ScrollRestoration/>` 管滚动恢复（6.2）；同时要澄清一个常见误解：**route module 没有 `scripts`/`noscripts` 导出**——脚本注入是 `<Scripts/>` 组件与构建产物的职责，不属于路由导出族。

| 组件 | 位置 | 职责 | 缺失后果 |
| --- | --- | --- | --- |
| `<Links/>` | `<head>` 内 | 渲染各路由 `links` 导出汇总 | 样式表/预加载全部消失 |
| `<Meta/>` | `<head>` 内 | 渲染最终接管路由的 meta 描述符 | SEO 标签消失 |
| `<Scripts/>` | `<body>` 末尾 | 注入 manifest 与客户端 bundle，接管后续导航 | 页面只有 SSR HTML，无交互、无客户端路由 |
| `<ScrollRestoration/>` | `<Scripts/>` 之前 | 导航后按策略恢复滚动位置 | 返回上一页总是回到顶部 |

**机制**：route module 的完整导出族是：`default`（组件）、`loader`、`clientLoader`（v2.4.0）、`action`、`clientAction`（v2.4.0）、`meta`、`links`、`handle`、`headers`、`shouldRevalidate`、`ErrorBoundary`、`HydrateFallback`（v2.4.0）、`Layout`（v2.7.0，root 可选）——「资源类」导出只有 meta/links/handle 三个，其余属于数据与行为。`<Scripts/>` 之所以必须放 body 末尾、`<ScrollRestoration/>` 必须在其之前，是官方文档的明确摆放约定。

---

## 5. 预取与懒加载

### 5.1 `<Link prefetch>`：四种触发时机

**结论**：`<Link>` 的 `prefetch` 属性控制「数据 + 模块」的预取时机，四个值对应四种用户体验/流量权衡：`none`（默认）、`intent`（hover/focus）、`render`（渲染即取）、`viewport`（进入视口）。

| 取值 | 触发时机 | 适用 | 代价 |
| --- | --- | --- | --- |
| `none` | 不预取（默认） | 长列表、低频目标 | 点击时才开始加载，导航有等待 |
| `intent` | 用户 hover 或 focus 链接 | 桌面端列表/导航的主流选择 | hover 频繁时产生大量请求 |
| `render` | 链接渲染时 | 关键 CTA（几乎必点的目标） | 页面上每个这类链接都立刻消耗带宽 |
| `viewport` | 链接进入视口 | 移动端（没有 hover）网格/卡片流 | 视口内全部触发，移动流量敏感场景慎用 |

**机制**：预取的实现是「在链接之后插入 HTML `<link rel="prefetch">` 标签」（官方文档口径），预取内容覆盖目标路由的 JS 模块与 loader 数据。一个文档明确标注的实现细节：由于这些 `<link>` 是**条件渲染**的，CSS 选择器里对最后一个子元素用 `nav :last-child` 会随预取标签的插入/移除而失效，需改用 `nav :last-of-type` 类写法。

**边界与代价**：预取的收益与「清单大小」直接冲突——页面渲染的链接越多，`render`/`viewport` 的即时预取 payload 越大；这也是 5.2 路由清单问题的组件版。预取只对**渲染出的 `<Link>`** 生效，编程式 `navigate()` 没有预取概念；预取也不执行 `action`（那是写操作，见 [表单、Fetcher 与乐观 UI](forms-fetchers-optimistic-ui.md)）。

### 5.2 route manifest 与 Fog of War（v3_lazyRouteDiscovery）

**结论**：v2 默认在首屏下发**完整路由清单**（`/assets/manifest-[hash].js`：所有路由的路径、模块 URL、是否含 loader 等元信息），换取点击链接时的**同步匹配**；清单随路由数增长会变成首屏负担，`v3_lazyRouteDiscovery`（Fog of War）把它改为「按导航逐步下发」。

| 阶段 | 版本归属 | 行为 |
| --- | --- | --- |
| 完整清单（默认） | v2 全线 | 首屏发全量 manifest；点击同步匹配、立即发数据/模块请求 |
| Fog of War 实验 | `future.unstable_lazyRouteDiscovery`（v2.10.0，初名 `unstable_fogOfWar`，v2.11.0 改名） | 首屏只含已 SSR 路由；导航按需拉取清单增量 |
| Fog of War 稳定 | `future.v3_lazyRouteDiscovery`（**v2.13.0** 稳定） | 同上，flag 定名 |

**机制**：开启 Fog of War 后有一个关键的瀑布对冲：渲染时页面上所有 `<Link>`/`<NavLink>` 会被**批量收集**，发起一次「eager discovery」请求让服务端把当前页面涉及的路由清单一次性返回——官方的解释是用户通常不会在头几百毫秒内点击链接，批量发现大概率赶在点击之前完成；单个链接可用 `discover="none"` 退出（默认 `discover="render"`）。代价是官方文档承认的：若用户在发现请求完成前点击，路由匹配退化为异步，引入一次瀑布。

**边界与代价**：Fog of War 不是安全特性——官方文档明确「不能用来对外隐藏 URL」，按需清单的端点仍能枚举全部路由。另外注意 RR 版本对应：React Router 7.5 起改进了懒加载路由的性能（框架模式的路由懒加载更快，见 reactrouter.com 7.5.0 发布说明），RR7+ 的 lazy loading 语义与 v2 的 flag 属同一演进线。

**追问：manifest 里有什么？** 模块的 URL 与元信息（是否含 loader/action、CSS 依赖等），**不含路由模块的实现代码**——代码本体按路由段 code split（5.3），按需加载。

### 5.3 按路由段的 code splitting

**结论**：Remix 的代码分割粒度就是嵌套路由的段——每个 route module 是一个独立 chunk，导航只加载**新增段**的模块；共享模块由构建器提取去重。这是「嵌套模型」在 bundle 维度的直接投影。

**机制**：客户端入口 + 路由清单先行加载，路由模块按匹配增量加载（`<Scripts/>` 注入 manifest 后，导航到新段才取对应 chunk）；结合 5.1 的 `prefetch` 可以把「模块加载」提前到点击前。CSS 同理按段注入（4.2），Vite 构建下的分包、共享 chunk 提取与产物分析属于工程化细节，见 [Vite 与工程化专题](vite-and-engineering.md)。

**边界与代价**：按段分割意味着「跨路由复用的大依赖」会被各自 chunk 重复引入或依赖提取质量——把大库挂在共享入口（`root.tsx`）等于全局负担，挂在叶子模块才是按需；这是路由级 code split 最常见的误用。

---

## 6. 导航细节

### 6.1 NavLink 的 active 匹配：isActive / isPending / end

**结论**：`<NavLink>` 是 `<Link>` 的 active 态特化：默认**前缀匹配**（URL 比 `to` 长也算 active），`end` 收紧为「完全匹配到 `to` 的末尾」；回调里同时可拿 `isPending`（目标段 loader 未完成）与 `isTransitioning`（配合 `viewTransition`）。

```tsx
<NavLink
  to="/messages"
  className={({ isActive, isPending }) =>
    isPending ? "pending" : isActive ? "active" : ""
  }
>
  Messages
</NavLink>
```

**机制**（官方文档口径，均经核实）：active 时自动加 `aria-current="page"` 与 `.active` class，pending 加 `.pending`；`end` 的语义是 *"If the URL is longer than `to`, it will no longer be considered active"*；`<NavLink to="/">` 是特例——因为所有 URL 都匹配 `/`，它**忽略 `end`**，只在根路由时 active。

| 写法 | 当前 URL | isActive |
| --- | --- | --- |
| `<NavLink to="/tasks">` | `/tasks/123` | true（前缀匹配） |
| `<NavLink to="/tasks" end>` | `/tasks/123` | false |
| `<NavLink to="/tasks" end>` | `/tasks` | true |

**实践/追问**：导航栏里「列表入口」要 `end`（否则进入详情后列表项永远高亮），「区块入口」不要 `end`（区块内所有子页都该高亮）——面试里能主动说出 `/` 特例与 aria-current，通常意味着真用过。

### 6.2 ScrollRestoration：等 loader 完成再恢复滚动

**结论**：`<ScrollRestoration/>` 在**导航的 loader 全部完成后**才恢复滚动位置——这是它与浏览器原生行为的唯一差异点，也是它存在的理由：原生恢复可能在数据未到、内容未渲染时就执行，恢复到一个还不存在的位置。

**机制**（官方文档口径）：组件模拟浏览器原生的滚动恢复语义，且"after `loader`s have completed"才执行；实现骨架是「内联 `<script>` 防止滚动闪烁 + 等待 loader 完成」（因此提供 `nonce` 属性配合 CSP），位置映射与历史接管等具体机制以源码为准，见文末核实标注。恢复键由 `getKey` 决定，**默认 `location.key`**——完全模拟浏览器：同一个 URL 的两次不同历史条目各自记忆位置；改成 `location.pathname` 则「同一 URL 永远恢复到同一位置」。

```tsx
// 混合策略：会话型页面按 pathname，其余按历史条目（官方示例）
<ScrollRestoration
  getKey={(location, matches) =>
    ["/home", "/notifications"].includes(location.pathname)
      ? location.pathname
      : location.key
  }
/>
```

**边界与代价**：默认按键是「每条历史一个位置」，所以「A → B → 回退 A」能恢复，但「重复进入同一 URL」产生的是**不同 key**（见 6.3），不会复用旧位置；不需要恢复的导航（如翻页保持位置）用 `<Link preventScrollReset>` / `<Form preventScrollReset>` 在入口处退出。

### 6.3 Location key 与重复导航、replace 的边界

**结论**：`location.key` 标识**一条历史条目**而非一个 URL——`navigate("/a")` 两次会产生两个 key、两条历史；`replace: true` 则替换当前条目不新增。这个差异同时影响滚动恢复（6.2）与「返回」行为。

| 场景 | 默认 push | `replace: true` |
| --- | --- | --- |
| 登录后跳转首页 | 返回会回到登录页（死循环风险） | 返回跳过登录页 |
| 筛选/分页参数更新 | 每次筛选一条历史 | 用户预期「返回 = 离开列表」时更合理 |
| 重复点击同一链接 | 每次都新增条目（key 不同） | replace 不解决语义问题，通常该用默认 |

**机制**：`useLocation().key` 每次导航都是新值，可作「本次导航实例」的标识（如按导航实例重置组件状态）；`<Link replace>` 与 `navigate(to, { replace: true })` 同义。prefetch 与 replace 正交：预取管「点击前的准备」，replace 管「点击后的历史写法」。

**边界与代价**：最常见的误用是「用 replace 修表单重复提交」——那是 action/redirect 语义的事（POST-redirect-GET，见 [HTTP 语义、缓存与会话](http-semantics-cache-sessions.md)），replace 只改历史栈，不改请求语义。

---

## 7. 高频追问集

**Q1：为什么子路由刷新整页时，父 loader 也会跑？**
期望答案：刷新/直达 URL 是 document request——服务端收到的是一个全新的 HTTP 请求，没有客户端路由状态可复用，只能对 URL 重新匹配并渲染**整条 matches 链**，链上所有 loader 自然全部执行。父 loader 「不跑」的优化只存在于 client navigation（增量数据请求、`shouldRevalidate` 默认跳过参数未变的父布局）。加分点：这也是 SSR 框架的共性——服务端不知道你 5 分钟前来过，状态less 渲染的代价；缓解手段是 loader 层的 HTTP 缓存语义（见 [HTTP 语义、缓存与会话](http-semantics-cache-sessions.md)）。

**Q2：并行加载和 waterfall 哪个好？**
期望答案：没有绝对优劣，取决于**段间有没有数据依赖**。并行：总耗时 ≈ max，布局统一由框架编排；代价是 loader 无数据通道、不能按父级结果短路。瀑布（串行）：每步可依赖上一步结果，总耗时 ≈ sum，适合天然依赖链。Remix 的立场是「取数契约里禁止 loader 相互依赖，换并行与简洁」；确需依赖时把共享查询下沉到数据层，或用 RR7+ middleware（7.9 stable）做有序的横切处理。能主动给出「并行是设计取舍不是性能免费午餐」的候选人通常加分。

**Q3：meta 如何不丢父级的 title？**
期望答案：v2 语义是「最后一个带 meta 导出的路由完全接管」，叶子导出 meta 后父级（含 title）整体失效。合并靠 `matches.flatMap((m) => m.meta ?? [])` 收集父级，再 `.filter((meta) => !("title" in meta))` 去掉父级 title 后追加叶子 title——只 additive 不过滤 title 时，渲染出的 title 取决于数组顺序，会出现父级 title 残留/重复。全局性标签（viewport/charset）直接写 root.tsx 的 `<head>`，绕开合并问题。

**Q4：什么时候不该用嵌套路由？**
期望答案：URL 表达不了层级时。典型反例是仪表盘：三块面板共享页面但 URL 不变——硬做成嵌套只会造出三个 pathless 段和三个 loader，错误边界与数据边界却被 URL 层级绑架。此时用**平面路由 + 组件组合**：单 route module + 普通组件分块 + fetcher/客户端取数处理局部刷新。判断标准一句话：**层级进 URL 才进路由**；组件复用永远走 React 组合，不要为了复用 loader 造 URL 段。

**Q5：`_index.tsx`、`_auth.login.tsx`、`concerts_.mine.tsx` 三个下划线分别是什么？**
期望答案：`_index` 是 index 路由（父 URL 本身渲染的内容，渲染进父级 `<Outlet/>`）；`_auth` 头下划线是 pathless layout（不占 URL 段、只为子路由提供布局）；`concerts_` 尾下划线是「URL 保留该段但退出嵌套」（`/concerts/mine` 直接挂在 root 下）。方向口诀：**头下划线管布局不占 URL，尾下划线占 URL 不进布局**。

**Q6：prefetch="viewport" 在移动端为什么有用，又有什么代价？**
期望答案：移动端没有 hover，`intent` 失效，`viewport` 是「用户看到链接就预取」的替代；代价是视口内所有链接同时触发预取，流量与后端压力随清单/链接数线性增长——列表页要配合分页/懒渲染控制进入视口的链接数量，关键路径才用 `render`。

**Q7：Fog of War 解决什么问题，引入什么新风险？**
期望答案：全量路由 manifest（`/assets/manifest-[hash].js`）随路由数膨胀成为首屏负担，Fog of War（`v3_lazyRouteDiscovery`，v2.13.0 稳定）改为按导航增量下发，并用「渲染时批量发现当前页面链接」对冲点击时差；新风险是官方承认的——用户在发现请求完成前点击，会引入一次路由匹配瀑布。它不能隐藏 URL（发现端点仍可枚举路由）。

**Q8：`useMatches` 和 `meta` 里的 `matches` 是一回事吗？**
期望答案：结构同源（都是匹配链，含 id/pathname/params/data/handle），但 `meta` 参数里的 matches **额外携带各段 meta 函数的输出**（供合并）；`useMatches` 是组件侧运行时 hook，用于 handle 驱动的 UI（面包屑、埋点）。两者都按 root → 叶子有序。

---

## 8. 参考资料

**Remix v2 官方文档（v2.remix.run，本文事实核对的主体来源）**

- Route File Conventions（flat routes 全量规则）： <https://v2.remix.run/docs/file-conventions/routes>
- Route Configuration（路由目录与嵌套示例）： <https://v2.remix.run/docs/discussion/routes/>
- meta 导出（接管语义与合并示例）： <https://v2.remix.run/docs/route/meta>
- links 导出（HtmlLinkDescriptor/PageLinkDescriptor）： <https://v2.remix.run/docs/route/links>
- `<Link prefetch>`： <https://v2.remix.run/docs/components/link>
- `<NavLink>`（end/isActive/aria-current）： <https://v2.remix.run/docs/components/nav-link/>
- `<ScrollRestoration>`（getKey 与恢复时机）： <https://v2.remix.run/docs/components/scroll-restoration>
- `useMatches`： <https://v2.remix.run/docs/hooks/use-matches>
- Lazy Route Discovery（Fog of War，v2.10/2.13 版本线）： <https://v2.remix.run/docs/guides/lazy-route-discovery/>
- Future Flags（v3_routeConfig 等）： <https://v2.remix.run/docs/start/future-flags/>
- Changelog（2.14.0 unstable_routeConfig → 2.15.0 v3_routeConfig；2.17.0 维护模式）： <https://v2.remix.run/docs/start/changelog/>

**React Router（RR7/8 对应口径）**

- Framework Mode 路由配置（routes.ts 默认）： <https://reactrouter.com/start/framework/routing>
- 文件约定包 @react-router/fs-routes： <https://reactrouter.com/how-to/file-route-conventions>
- Middleware（RR 7.9 起 stable，本文版本口径来源为 7.9.0 发布说明）： <https://reactrouter.com/how-to/middleware>
- RR 7.5.0 懒加载性能改进（发布说明）： <https://github.com/remix-run/react-router/blob/main/CHANGELOG.md>

**源码锚点（GitHub remix-run/remix，tag `remix@2.17.5`；`包名/路径#导出名`）**

- `@remix-run/router`（React Router 仓库的独立包，不在 remix@2.17.5 仓库 `packages/` 下，本文未在该仓库内核验其内部路径）：路由匹配与导航调度的核心入口 `createRouter`；嵌套链 loader 的并行启动（dataStrategy 并发调度）——**注：并行启动行为有官方文档与生态共识支撑，但本文未能逐行核对源码行号，行级细节以源码为准**
- `@remix-run/react/packages/remix-react/scroll-restoration.tsx#ScrollRestoration`：滚动恢复的实现（内联脚本 + 等待 loader 完成；具体机制以源码为准，未逐行核实）
- `@remix-run/react/packages/remix-react/components.tsx#Links/#Meta/#Scripts`：root.tsx 资源组件的渲染实现
- `@remix-run/fs-routes`：v2 侧文件约定适配包（与 `@react-router/fs-routes` API 对齐）

**兄弟专题**：[Remix 常见面试题总结](summary.md)、[Remix 的哲学与演进](philosophy-and-evolution.md)、[Loader、Action 与数据流](loader-action-data-flow.md)、[表单、Fetcher 与乐观 UI](forms-fetchers-optimistic-ui.md)、[SSR、水合与流式渲染](ssr-hydration-and-streaming.md)、[错误边界](error-boundaries.md)、[Vite 与工程化](vite-and-engineering.md)、[HTTP 语义、缓存与会话](http-semantics-cache-sessions.md)、[Remix vs Next.js 选型](remix-vs-nextjs-selection.md)、[React SSR 与 Server Components](../react/ssr-and-server-components.md)

---

## 附：一页速记

**路由模型**

1. 路由树 = URL 段树；每段 route module 同时是布局（`<Outlet/>`）+ 数据（loader）+ 错误边界，三同构是 Remix 的地基。
2. document request 跑全部 loader（服务端无状态），client navigation 只跑变化的段（`shouldRevalidate` 管父级重跑）。
3. 与 RR v3 时代差异的本质：取数与错误处理从「组件的私事」提升到「路由的契约」。

**文件约定**

4. 点分造层级、`$` 造动态段、`params["*"]` 收 splat、`[]` 转义约定字符。
5. 头下划线 `_auth`：布局不占 URL；尾下划线 `concerts_`：占 URL 不进布局；`_index`：父 URL 的内容。
6. 可选段 `($lang)` 贪婪匹配——单段 URL 先中可选段，loader 里校验再 redirect。
7. `app.tsx` ⇔ `app/route.tsx`；目录内 co-location；规模化建议「每路由一目录」。
8. v2.15.0 稳定 `v3_routeConfig`（`routes.ts` 迁移桥）；RR7+ 默认配置化，`@react-router/fs-routes` 保留文件约定。

**并行加载**

9. 整条 matches 链的 loader 同时启动，总耗时 ≈ max；契约前提是 loader 互不依赖。
10. 代价：loader 无数据通道、父级不能按数据短路子级——横切关注点归 RR 7.9+ middleware（不是 v2 能力）。
11. 对比 Pages Router：`_app` → page 串行瀑布（sum）；App Router 已改为并行。

**资源导出**

12. meta 完全接管：叶子覆盖父级，合并靠 `matches.flatMap` + filter title；全局标签写 root `<head>`。
13. links：HtmlLinkDescriptor（样式/预加载，字体带 crossOrigin）+ PageLinkDescriptor；Vite 下 links 引用 CSS 需 `?url`，side-effect import 是另一条路径（classic 编译器裸 import 才返回 URL）。
14. handle + useMatches：面包屑/埋点的路由元数据通道；matches 链 root → 叶子有序。
15. route module 没有 `scripts`/`noscripts` 导出；`<Links/> <Meta/> <Scripts/> <ScrollRestoration/>` 是 root.tsx 的职责，顺序固定。

**预取与导航**

16. prefetch 四值：none/intent（hover）/render/viewport（移动端）；实现是插入 `<link rel="prefetch">`，注意 `:last-child` 失效。
17. 全量 manifest（`assets/manifest-[hash].js`）换同步匹配；Fog of War（v2.13.0 稳定）增量下发 + 批量发现，点击太早仍有瀑布，且不能藏 URL。
18. code split 按路由段：大库挂 root 等于全局负担，挂叶子才是按需。
19. NavLink 默认前缀匹配，`end` 收紧，`to="/"` 忽略 `end` 只在根 active；active 加 `aria-current="page"`。
20. ScrollRestoration 等 loader 完成再恢复；默认按 `location.key`（每条历史一位置），`getKey` 可改 pathname 策略；`replace` 管历史栈不管请求语义。

**一句话**

> Remix 的路由模型可以压缩成一句话：**URL 段树上的每个节点，同时声明「长什么样、要什么数据、坏了怎么办、带什么资源」——于是布局复用、并行取数、段级降级、资源合并全部共享同一棵树；理解了树，一切都顺理成章，绕开树（该平面时平面）也是从这棵树上推导出来的判断。**
