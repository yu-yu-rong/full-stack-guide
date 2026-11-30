# Remix vs Next.js：心智模型对比与选型判断

> 一句话概括：两个框架的功能清单高度重叠——都能 SSR、都能在服务端取数、都能写表单提交——真正的分歧在于把哪条第一性原理贯彻到底：**Remix 把「路由 = HTTP 端点」贯彻到底**（Web 标准地基、loader/action 显式数据流、框架不内建缓存、渐进增强），**Next.js 把「组件 = 渲染单元」贯彻到底**（React 服务器优先、数据内嵌组件、内建多层缓存原语、平台深度集成）。本文逐层对齐两边的数据层、缓存层、渲染能力与生态，最终给出能落地的选型判断——包括一个反直觉的结论：**React Router 7/8 出来之后，Next.js 用户也不应该迁移**。

预计阅读时间：大约 60 分钟

所属主题：[Remix 常见面试题总结](summary.md)

**版本基线（全篇统一）**：Remix 侧以 **Remix v2（最终维护版线 2.17.x）** 为 API 基线讲述经典 Remix；Remix v2 已于 **2026-06-17 随 React Router v8 发布宣布 EOL**，其框架特性（loader/action、嵌套路由、文件约定）已合并进 **React Router 7+ Framework Mode**（v7 于 2024-11-22 发布，v8 于 2026-06-17 发布，下文简称 RR7/RR8）；**Remix 3 是不基于 React 的全新框架**，3.0.0 stable 已于 2026-10-01 Remix Jam 前夜发布（官方渠道 Newsletter #47，博客无单独 GA 文），涉及处单独注明。Next.js 侧以 **App Router 现行为准**：当前主版本线为 Next 16（2025-10-21 GA），缓存语义以 **Next 15 起「fetch 默认不缓存、Client Router Cache page 段 staleTime 0」与 Next 16 的 `cacheComponents`（`use cache`）** 为准，缓存机制深挖见 [Next.js 缓存体系](../nextjs/caching-system.md)，易变点以官方文档为准。对比时一律注明两边版本归属，禁止拿旧版行为对比新版。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.2 的对比表、7 快问快答 | 两个框架各自长什么样、同一个功能两边怎么写、最大区别的一句话 |
| 中级（1~3 年） | 2 全部、3.1、4.1、5.1 | 读/写路径逐项对照、缓存层各自怎么声明与失效、渲染形态矩阵 |
| 高级（3 年+） | 3 全部、4.2、5.2、6.2~6.4 | 缓存心智负担与踩坑清单、RSC 支持现状、Hydrogen 演进、迁移判断的论据 |
| 选型/架构 | 1.2、4 全部、5 全部、6 全部 | 先看第 6 章决策图与场景表，再回读 2/3/4 各章的「边界」段校准理由 |

目录：

1. 心智模型对比：两条第一性原理
2. 数据层对比：loader vs RSC async component
3. 缓存对比：显式 HTTP vs 内建多层缓存（高频考点）
4. 渲染能力对比：SSR/SSG/ISR/PPR/RSC 与类型安全路由
5. 生态与托管：Vercel、多运行时与 Shopify Hydrogen
6. 选型判断：决策图、场景表与迁移判断
7. 高频追问集
8. 参考资料
附：一页速记

---

## 1. 心智模型对比：两条第一性原理

### 1.1 各自把什么贯彻到底

**结论**：Remix 的骨架是 **Web 标准**——URL、HTML 表单、HTTP 缓存、HTTP 状态码，框架 API 是这些标准之上的薄语法糖，任何特性都能推回某个标准行为；Next.js App Router 的骨架是 **React 服务器优先**——组件树是组织的中心，数据获取内嵌在组件里（RSC），缓存与部署由框架/平台内建。功能可以互相模仿，第一性原理模仿不了，这是所有具体差异的源头。

| 维度 | Remix v2 / RR7+ Framework Mode | Next.js App Router |
| --- | --- | --- |
| 框架的隐喻 | 路由 = HTTP 端点：每个路由模块是一组 `loader`/`action`/`headers` 导出 | 组件 = 渲染单元：每个路由段是一棵 RSC 树，取数内嵌其中 |
| 数据获取的单位 | 路由段（loader 按段组织） | 组件（async Server Component 各自 await） |
| 变更的单位 | 路由的 `action`（每路由一个写入口 + fetcher 旁路） | `'use server'` 函数（任意粒度、任意位置声明） |
| 缓存的归属 | 框架不内建——HTTP 语义（Cache-Control/ETag）+ CDN + 自选缓存层 | 框架内建多层原语——fetch 缓存/Router Cache/ISR/`use cache` |
| 错误的建模 | 路由级 ErrorBoundary，HTTP 状态码是一等公民（`throw new Response`） | 路由段级 `error.tsx`/`not-found.tsx`，状态码心智靠后 |
| 无 JS 行为 | 渐进增强：`<Form>` 就是原生表单提交 | Server Function 的 `<form action>` 渐进增强；函数式调用无此路径 |
| 学习材料的组织 | 按「数据流模型」组织（loader/action/revalidation） | 按「文件约定」组织（page/layout/route handler） |
| 部署的关系 | 多运行时中立：适配器接 Node/Cloudflare/Deno/Bun | Vercel 深度优化：可自托管但特性向平台倾斜 |

**边界与代价**：两条原理各有一条失效线——Remix 的「Web 标准地基」不覆盖纯客户端富交互（数据粒度最细只到路由段，组件级数据裁剪要靠 fetcher 自己拼）；Next 的「组件即数据层」不提供统一的服务端写入口（Server Function 散落在各处，缺少「这个路由有哪些变更」的全局视图）。选型时先判断哪条失效线离你的场景更远。

### 1.2 「显式 HTTP vs 隐式缓存」：哲学差异的准确表述

**结论**：两边的核心分歧不是「有没有缓存」（Next 15 起默认也不缓存了），而是**缓存语义的控制权放在哪**——Remix 把它交给 HTTP 标准与 CDN 治理，Next 把它放进框架原语并一度做进默认值。

**机制**（各自的立场与历史）：

| | Remix v2 / RR7+ | Next.js App Router |
| --- | --- | --- |
| 声明方式 | 路由模块导出 `headers`，写标准 `Cache-Control`/`ETag`，框架不做任何解释，直接进响应 | fetch options / `'use cache'` 指令 / `cacheLife`/`cacheTag`，框架解析并落实为多层缓存 |
| 失效方式 | 没有内建失效 API——失效 = CDN purge + 自建缓存层治理 | 内建全家桶：`revalidateTag`/`updateTag`/`revalidatePath`/`refresh` |
| 默认值 | 唯一默认：不缓存。要缓存必须显式写 | 两度反转：13/14「缓存一切」→ 15（2024-10）默认全部不缓存 → 16 `cacheComponents` 显式声明才缓存 |
| 框架的角色 | 传导 HTTP 语义 | 解释并代管缓存 |

Next.js 默认值的两度反转（13/14→15、15→16）本身就是最有力的论据：框架替你决定缓存，收益是开箱合理的默认，代价是**行为不可预期**——第三方库内部的一次 fetch 也被缓存、失效排查变成玄学，「我的数据为什么不更新」一度是社区第一抱怨；15/16 的方向恰好是在向 Remix 的立场收敛（显式声明、默认动态）。这段历史版本归属见 [Next.js 缓存体系](../nextjs/caching-system.md) 第 6 章。

**边界与代价**：Remix 立场的代价是**天花板在团队而不是框架**——CDN 治理、缓存键设计、失效链路（变更 → purge → 全网生效）都要自己建；Next 立场的代价是**复杂度进了框架内部**——多层各自的键、生命周期与失效矩阵必须懂，版本升级时默认值漂移还可能静默改变行为。

**实践/追问**：面试讲这个差异时，不要说「Remix 符合标准所以更先进」，而要说「两种默认的适用团队不同」：缓存治理能力弱、要开箱合理的默认 → Next 的立场顺；有明确缓存治理体系（CDN 团队、失效链路成熟）、要语义可控 → Remix 的立场顺。能讲出「Next 15/16 在向 Remix 的方向收敛」这一层，说明你跟的是机制而不是阵营。

### 1.3 同一个功能在两边的样子（场景示例）

**结论**：心智模型差异落到代码上，就是「同一个功能，数据的入口、变更的入口、缓存的声明位置完全不同」。用一个最常见的场景对齐：商品详情页 + 点赞按钮。

Remix v2 版本（RR7 中概念一一对应，import 换成 `react-router`）：

```jsx
// app/routes/products.$id.tsx（Remix v2）
import { useLoaderData, useFetcher } from "@remix-run/react";
import { json } from "@remix-run/node";

export async function loader({ params }) {
  const product = await getProduct(params.id);        // 服务端执行，可直连 DB
  if (!product) throw new Response("Not Found", { status: 404 }); // 状态码是一等公民
  return json(product);                               // RR7 起：直接 return product
}

export async function action({ request, params }) {    // 本路由的唯一写入口
  const form = await request.formData();
  await likeProduct(params.id);
  return json({ ok: true });
}

export function headers() {                            // 缓存 = HTTP，交给 CDN
  return { "Cache-Control": "public, max-age=60, s-maxage=300" };
}

export default function Product() {
  const product = useLoaderData();
  const fetcher = useFetcher();
  const likes = product.likes + (fetcher.state !== "idle" ? 1 : 0); // 乐观 UI
  return (
    <>
      <h1>{product.name}</h1>
      <fetcher.Form method="post">                     {/* JS 未加载也是原生表单 */}
        <button>赞 {likes}</button>
      </fetcher.Form>
    </>
  );
}
```

Next.js App Router 版本（Next 16，`PageProps` helper 见 4.3）：

```tsx
// app/products/[id]/page.tsx（Server Component：组件即数据层）
import { notFound } from "next/navigation";
import { LikeButton } from "./like-button";

export default async function Product({ params }: PageProps<'/products/[id]'>) {
  const { id } = await params;
  const product = await getProduct(id);               // 渲染中取数，无独立 loader
  if (!product) notFound();
  return (
    <>
      <h1>{product.name}</h1>
      <LikeButton id={product.id} likes={product.likes} />
    </>
  );
}

// app/products/[id]/actions.ts
'use server';
import { revalidateTag } from "next/cache";

export async function likeProduct(id: string) {
  await db.products.like(id);
  revalidateTag(`product-${id}`, 'max');             // 缓存什么、失效什么——显式声明
}
```

```tsx
// app/products/[id]/like-button.tsx（'use client'：交互下沉到叶子）
'use client';
import { useOptimistic, useTransition } from "react";
import { likeProduct } from "./actions";

export function LikeButton({ id, likes }) {
  const [optimisticLikes, addLike] = useOptimistic(likes, (n) => n + 1);
  const [isPending, startTransition] = useTransition();
  return (
    <form action={() => {
      startTransition(async () => {
        addLike();                                   // 客户端在 transition 中先写入乐观值
        await likeProduct(id);                       // 再调用 Server Action
      });
    }}>
      <button disabled={isPending}>赞 {optimisticLikes}</button>
    </form>
  );
}
```

同一功能，两边逐项对齐：

| 关注点 | Remix v2 | Next.js App Router |
| --- | --- | --- |
| 数据在哪取 | 路由模块 `loader`（服务端函数，与 UI 分离） | Server Component 内 `await`（与 UI 同体） |
| 404 怎么抛 | `throw new Response(..., { status: 404 })` → ErrorBoundary 收到 4xx | `notFound()` → `not-found.tsx` |
| 变更走哪 | 路由 `action`，Form/fetcher 提交 | `'use server'` 函数，`<form action>`/事件调用 |
| 提交后 UI 怎么更新 | 框架默认重验证本页活跃 loader——**提交即刷新** | 必须显式 `revalidateTag`——**漏了 tag 就是旧数据** |
| 缓存谁管 | `headers` 导出 + CDN | 框架多层缓存 + `use cache` 显式声明 |
| 乐观 UI | `fetcher.formData` / React 19 `useOptimistic` | React 19 `useOptimistic`（通用原语） |
| 无 JS 时 | 原生表单 POST 到 action 端点 | `<form action={serverFn}>` 原生提交（事件调用无此路径） |
| 错误去哪 | `useActionData`（内联 4xx data）或抛 Response 进 ErrorBoundary | `useActionState` 返回值，或抛错进 `error.tsx` |

**边界与代价**：两份代码的体量相近，但**出错的位置完全不同**——Remix 版最常见的 bug 是 `headers` 缓存窗口内数据陈旧（CDN 层）；Next 版最常见的 bug 是忘了 `revalidateTag` 或 tag 没被分配（框架缓存层）。排查路径的差异（见 3.1）比写法的差异更影响团队。

---

## 2. 数据层对比：loader vs RSC async component

### 2.1 读路径：独立 loader vs 组件内 await

**结论**：Remix 把取数收敛到**路由段**（loader 与 UI 分离，框架控制执行时机与并行）；Next 把取数内嵌到**组件**（async Server Component，React 控制挂起与续跑）。粒度与控制权的差异派生出两者全部的读路径差别。

| 维度 | Remix v2 / RR7+（loader） | Next.js App Router（RSC async component） |
| --- | --- | --- |
| 取数位置 | 独立导出的服务端函数，服务端专属、不进客户端 bundle | 组件体内 `await`，同样服务端执行（client 组件不能 async） |
| 与 UI 的关系 | 数据与 UI 分离：loader 跑完 → `useLoaderData` 消费 | 数据与 UI 同体：渲染即取数，React 挂起/续跑 |
| 并行策略 | **框架保证**：同级 loader 天然并行执行 | **默认串行**：父组件 await 完才轮到子组件；兄弟组件各自 await 也互不并行 |
| 瀑布处理 | 嵌套路由按段并行；RR7 起合并单请求（turbo-stream）；慢数据随流补发 | `request memoization` 去重 + 流式 SSR；消除瀑布靠「传 Promise 不 await」+ `use()` 接收 |
| 跨层共享数据 | `useRouteLoaderData` 读父段数据；RR7+ middleware/类型安全 Context | React `cache()` 包函数做请求内去重；或经 props 下传 |
| 客户端取数扩展 | `clientLoader` + `useFetcher`（导航语义的旁路取数） | client 组件自由接 SWR/React Query（RSC 不覆盖交互期取数） |
| 序列化边界 | loader 返回值跨网络：v2 默认 JSON（丢 Date/Map/Set），single fetch/RR7 起 turbo-stream 原样保留 | RSC Payload props 白名单：Promise/Map/Set/Date 可传，函数/类实例不行 |
| 类型来源 | RR7 typegen 自动生成 loader 数据类型（默认开启） | 组件返回值 TS 直接推断（跨 RSC 边界的 props 白名单靠运行时约束） |

**机制**：并行差异值得展开一句——Remix 的并行是**结构性**的（URL 各段对应的 loader 同时开跑，UI 等最慢者），Next 的并行是**要自己构造**的：async Server Component 里 `await` 会沿组件树形成瀑布，官方姿势是把 Promise 作为 props 传下去、在 Suspense 边界内用 `use()` 解开。两条流式取数的完整机制，React 侧见 [SSR 与 Server Components](../react/ssr-and-server-components.md)，Remix 侧见 [SSR、水合与流式](ssr-hydration-and-streaming.md)，此处不重复。

**边界与代价**：

| | Remix 的边界 | Next 的边界 |
| --- | --- | --- |
| 粒度 | 数据粒度最细只到路由段：同一页面内两个组件要不同数据，只能一个 loader 全取或 fetcher 拆 | 组件级裁剪是天然优势，但 await 埋得越深 shell 越慢 |
| 依赖 | loader 之间不可依赖彼此数据（同时开跑）；共享靠下沉或 RR middleware | 父子组件数据可顺路共享，代价是隐式串行 |
| 心智 | 「数据契约」显式可见（loader 签名即接口） | 取数分散在各组件，全局视图靠约定与审查 |

**实践/追问**：React Query 在两边的位置不同——Remix 里它是 loader 之外「交互期取数」的补充（轮询、无限滚动），服务端首屏数据归 loader；Next 里它一样只管 client 组件的交互期取数，且衔接模式更常见（server 取数 → `initialData` 注入 → Query 接管）。两边一致的判断标准：**首屏与 SEO 相关的数据走服务端，交互期的实时性数据走客户端库**。

### 2.2 写路径：action vs Server Action

**结论**：写路径最尖锐的差异在**提交之后的更新语义**——Remix 是「提交即重验证」（action 完成后框架默认重跑本页活跃 loader，UI 自动对齐），Next 是「缓存什么失效什么」（Server Action 完成后必须显式失效对应缓存，漏了就是旧数据）。前者把正确性做进默认，后者把成本换成精度。

| 维度 | Remix v2 / RR7+（action） | Next.js App Router（Server Action） |
| --- | --- | --- |
| 声明 | 路由模块导出 `action`：每路由一个写入口，全局视图清晰 | `'use server'`：任意粒度、任意文件，灵活但分散 |
| 调用入口 | `<Form method="post">` / `fetcher.submit`（HTML 表单语义） | `<form action={fn}>` / `useActionState` / 事件与 Effect 直接调用 |
| 渐进增强 | 一等公民：JS 未加载就是原生表单 POST | `<form action={serverFn}>` 渐进增强；函数式调用无此路径 |
| 提交后更新 | **默认重验证本页所有活跃 loader**（`shouldRevalidate` 精细豁免） | **必须显式失效**：`revalidateTag`（Next 16 起两参）/`updateTag`/`revalidatePath` |
| 乐观 UI | `fetcher.formData` 先渲染预期值，失败自动回滚 | React 19 `useOptimistic`（通用原语，两边均可用） |
| 验证错误 | `useActionData` 读 4xx data 内联展示；或抛 Response 进 ErrorBoundary | `useActionState` 返回值内联展示；抛错进 `error.tsx` |
| 防重复提交 | `navigation.state`/`fetcher.state`（idle/submitting/loading） | `useFormStatus`/`useActionState` 的 pending |
| 端点安全 | action 是路由 POST 端点；v2.17.2 及以前无内建 CSRF（官方 recipe 自建），RR 7.12.0 引入 origin 校验、7.13.0 修正 400 与 glob、7.18.0 修反代 host、RR8 默认启用 | Server Action 是公网 HTTP 端点（官方口径"treated with the same security assumptions"）：action ID 加密轮换 + 死代码消除 + Origin/Host 对比（反代场景配 `allowedOrigins`）；鉴权仍必须自查 |

**机制**：把「点赞后页面发生什么」在两边走一遍——Remix：action 返回 → 框架按 revalidation 规则重跑本页 loader → 组件拿到新数据重渲染，全程无需写失效代码；Next：Server Action 返回 → 什么都不会自动发生 → 必须在 action 里 `revalidateTag`/`updateTag`，且要懂失效矩阵（`revalidateTag(tag, 'max')` 不清客户端缓存、`updateTag` 仅 Server Action 可调等，见 [Next.js 缓存体系](../nextjs/caching-system.md) 第 9 章）。Remix 侧的完整语义（含 `shouldRevalidate` 与并发提交边界）见 [loader/action 数据流](loader-action-data-flow.md)。

**边界与代价**：Remix 的「提交即刷新」在复杂页面上是双刃剑——默认重验证所有活跃 loader 意味着昂贵的父级 loader 也会重跑，豁免要靠 `shouldRevalidate` 自律；Next 的显式失效把复杂度从「运行时行为」挪到「缓存键设计」，正确性依赖开发者对 tag 的规划，这是它高频踩坑（改了数据页面没刷新）的根源。

**实践/追问**：安全语义两边同源——**每个 action/Server Function 都是公网可达的 POST 端点，参数完全受客户端控制**，鉴权与校验必须写在函数体内，不能指望「只有我的 UI 会调用」。差异在框架兜底面：Next 的 action ID/origin 对比是内建的，Remix v2 要按官方 recipe 自建（RR8 起框架层补齐）。

---

## 3. 缓存对比：显式 HTTP vs 内建多层缓存（高频考点）

### 3.1 两张缓存地图

**结论**：Remix 的缓存地图只有两层——**文档响应的 HTTP 缓存**（你声明、CDN 执行）与**框架管理的导航数据**（内存态、跟随导航语义）；Next 的缓存地图在旧模型下是四层并存（Request Memoization/Data Cache/Full Route Cache/Client Router Cache），在 `cacheComponents` 下收敛为「预渲染产物 + 共享存储 + 浏览器」三处存储。地图越复杂，键与失效的矩阵越大。

| 维度 | Remix v2 / RR7+ | Next.js App Router（15/16） |
| --- | --- | --- |
| 缓存单位 | 文档响应（HTML）一个 | 数据条目、整条路由产物、浏览器 Payload 多层并存 |
| 声明位置 | 路由模块 `headers` 导出（Cache-Control/ETag/Vary） | fetch options / `'use cache'` 指令 / `cacheLife`/`cacheTag` |
| 框架内建数据缓存 | **无** | 有：Data Cache（旧模型）→ `use cache`（cacheComponents） |
| 失效原语 | **无内建**——CDN purge + 自建缓存层治理 | `revalidateTag`/`updateTag`/`revalidatePath`/`refresh` 全家桶 |
| 客户端导航数据 | 框架内存态：导航即重跑变化段 loader，无跨导航持久缓存 | Client Router Cache：page 段 staleTime 0（15 起）、layout 段与前进/后退仍缓存 |
| 默认值 | 唯一默认「不缓存」 | 13/14 缓存一切 → 15 默认不缓存 → 16 显式 `use cache` |
| 个性化内容 | `private`/`Vary` 自己写进 headers | 动态 API（`cookies()` 等）触发动态渲染；`'use cache: private'` 是请求内复用 + 可选浏览器 stale 窗口缓存，不跨请求落服务端缓存 |
| 与 CDN 的关系 | **CDN 是缓存主角**，框架只传导语义 | 框架缓存层在 CDN 之下，两层语义独立、要分开设计 |

**机制**：Remix 侧两个最容易混的点——① 客户端导航的 loader 数据请求是框架发起的 fetch，**不走**你声明的 HTTP 缓存语义，所以「CDN 缓存 HTML + 客户端导航缓存」是两套机制，要分开设计（深挖见 [HTTP 语义与缓存](http-semantics-cache-sessions.md)）；② 没有 `revalidateTag` 类原语不是缺失而是立场——失效的正确性依赖业务，Remix 把它还给 HTTP 与运维。Next 侧的对应物是四层各自的键/生命周期/失效矩阵与 Next 15/16 的默认值演进，机制级展开见 [Next.js 缓存体系](../nextjs/caching-system.md)，本文不复述其整表。

**边界与代价**（两边的高频踩坑清单）：

| | Remix 系的坑 | Next.js 的坑 |
| --- | --- | --- |
| 陈旧数据 | CDN 窗口内内容陈旧：`headers` 写太长、忘了个性化路由 `private`/`Vary` | 忘 `revalidateTag`/tag 拼错或超 256 字符从未分配/`updateTag` 用错位置 |
| 双轨混淆 | 「HTML 被缓存了」≠「导航数据被缓存了」：两套机制各设计一次 | 框架缓存与 CDN 缓存两层语义独立：`revalidateTag` 只再生 Next 层，CDN 顶着的旧 HTML 不会被它穿透 |
| 升级风险 | v2→RR7 行为变化集中在已废弃 API（`json`/`defer`），面窄 | 默认值漂移静默改行为：15 升级后依赖旧默认缓存的页面每请求真实取数，流量悄悄翻倍 |
| 平台耦合 | 低（HTTP 语义到处一致） | serverless 上 `use cache` 默认每实例内存、不跨部署（键含 build id），要 `'use cache: remote'` |

**实践/追问**：同一个内容页（CMS 驱动、webhook 失效）在两边怎么写——Remix：`headers` 声明 `s-maxage` + `stale-while-revalidate`，webhook 调 CDN purge API（如 Cloudflare/FASTLY 的 purge 端点），失效链路是自建的；Next：`'use cache'` + `cacheTag('posts')`，webhook 里 `revalidateTag('posts', 'max')`（stale-while-revalidate 语义），失效原语开箱即用。**失效原语的有无，是两边缓存工程量的主要差值**。

### 3.2 「谁的缓存心智更重」

**结论**：不是「Remix 没有缓存所以更简单」——是复杂度换了位置：Remix 把它还给 **HTTP 与 CDN 治理**，Next 把它放进 **框架内部机制**。两边都要交学费，只是科目不同。

| | Remix 系 | Next.js |
| --- | --- | --- |
| 学习曲线 | 平缓但前置知识偏运维：HTTP 缓存语义、CDN 行为 | 需要懂框架内部：多层键、生命周期、失效矩阵 |
| 排查路径 | 先看响应头与 CDN 行为（标准工具可观测） | 先判断是哪一层（四层三存储），再查键与失效（框架内部知识） |
| 失效控制力 | 精度取决于自建链路：CDN purge 可以做到秒级全网 | 原语丰富但矩阵复杂：选错 API（如 `'max'` 不清客户端）就「失效了个寂寞」 |
| 团队依赖 | 依赖 CDN/运维协作 | 依赖框架版本与部署形态（serverless/自托管行为不同） |

**边界与代价**：面试若被问「哪个缓存设计更好」，正确答案是**拒绝二选一**——Next 15/16 的演进方向（默认动态、显式声明）本身就是向 Remix 立场收敛的证据，而 Remix 系团队也常自建 Redis 缓存层补失效原语的缺口；分歧的真实价值在于**让团队对照自己的缓存治理能力选默认**，而不是比较两个实现的优劣。

---

## 4. 渲染能力对比：SSR/SSG/ISR/PPR/RSC 与类型安全路由

### 4.1 渲染形态支持矩阵

**结论**：渲染能力是两边**功能差距最大**的一层——Remix 系把 SSR 与流式做到位后，把 SSG/ISR/PPR 留给了生态位不同的方案；Next 把全谱系渲染形态做成了产品能力。选型时这一层经常一票定音。

| 能力 | Remix v2 | RR7+ Framework Mode | Next.js 16 App Router |
| --- | --- | --- | --- |
| SSR + 流式 | ✅ defer → single fetch（v2.9 flag/v2.13 稳定） | ✅ 单请求 + turbo-stream 默认 | ✅ streaming SSR + Suspense |
| SSG（构建期预渲染） | ❌ 无内建（社区脚本） | ✅ `prerender` 配置：构建期产出 `.html` + `.data` | ✅ `generateStaticParams` |
| ISR（运行时再生） | ❌ | ❌（预渲染产物无再生，更新靠重新部署） | ✅ `revalidate` / `cacheLife.revalidate` |
| PPR（静态壳 + 动态洞） | ❌ | ❌ | ✅ `cacheComponents`（16 移除 `experimental_ppr`） |
| RSC | ❌ | ⚠️ unstable（见 4.2） | ✅ 一等公民 |
| 纯 SPA 形态 | ✅ SPA mode（`ssr: false`，v2.5+） | ✅ `ssr: false` | ✅ `output: 'export'`（特性限制多） |
| 服务端中间件 | ❌ | ✅ middleware（7.9.0 stable，RR8 默认） | ✅ proxy.ts（Node runtime 新入口；middleware.ts 在 Next 16 仍存在但已弃用，面向 Edge 场景） |
| 类型安全路由 | ❌ | ✅ typegen 默认开启 | ✅ typedRoutes（15.5 stable，opt-in） |

**机制**：RR7 的 `prerender` 是「把 SSR 搬到构建期」——同一个 loader 在构建时执行、产出 `.html`（文档请求）与 `.data`（客户端导航）两类文件，部署时由静态服务器/CDN 直出；它与 Next 的 SSG 思路同源，但**没有运行时再生**——内容更新要么重新部署，要么放弃预渲染回到 SSR + HTTP 缓存。Next 的 ISR 是「预渲染 + 周期/on-demand 再生」，`cacheComponents` 下再演化出 PPR（静态壳秒回、动态洞按需填充）。渲染形态的完整机制（ISR/PPR 内部细节）见 [Next.js 渲染策略](../nextjs/rendering-strategies.md)；Remix 流式管线见 [SSR、水合与流式](ssr-hydration-and-streaming.md)。

**边界与代价**：矩阵的三个格子决定了一批选型——内容资讯站要看 ISR 格子（Remix 系没有，Next 有）；个性化营销页要看 PPR 格子（同上）；后台工具看 SPA mode 格子（两边都有，RR 的 SPA mode 保留 clientLoader/clientAction 的按路由数据架构是差异化优势）。

### 4.2 RSC 支持现状（已核实的版本注记）

**结论**：截至 2026-11（React Router 最新 8.5.x），RR 的 **RSC Framework Mode 仍是 unstable/experimental**——官方 how-to 文档标注"experimental and subject to breaking changes in minor/patch releases"，Vite 插件导出名为 `unstable_reactRouterRSC`，且依赖 experimental 的 `@vitejs/plugin-rsc`。RSC 支持同时存在于 Framework 与 Data 两种 Mode，路由模块以 `ServerComponent` 导出替代 `default`。

**选型含义**：RSC 在 RR 系是「未来的选项」，在 Next 是「今天的现实」。任何以「我们要用 RSC 减客户端 JS」为核心诉求的团队，当下的答案是 Next；RR 系团队若暂无 RSC 硬需求，经典 SSR + 水合路径（配合代码分割与 fetcher）仍是稳定主径。RSC 机制本身（Payload、序列化边界、`'use client'` 切分）见 [SSR 与 Server Components](../react/ssr-and-server-components.md)，本文不复述。

**边界与代价**：RSC 在 RR 是 experimental，官方明确 minor/patch 都可能破坏 API——采用意味着锁版本、逐版跟进 changelog，并接受对 experimental `@vitejs/plugin-rsc` 与相关插件生态的依赖；团队要预留「实验路径不可行时回退经典 SSR + 水合」的兜底。

### 4.3 类型安全路由对比

**结论**：两边都已有稳定的类型化路由，但**覆盖面不同**——RR typegen 生成的是**数据链路类型**（params/loader 数据/action 返回值的端到端契约），Next typedRoutes 生成的是**导航路径类型**（`<Link href>`/`router.push` 的字符串字面量校验），Next 15.5 又补了 `PageProps`/`LayoutProps`/`RouteContext` 全局类型与 `next typegen` 命令。

| 维度 | RR7+ typegen | Next.js typedRoutes（15.5 stable） |
| --- | --- | --- |
| 开启方式 | Framework Mode 默认生成（`.react-router/types`） | opt-in：`typedRoutes: true` |
| 覆盖面 | params、loader 数据、action 返回值、`useNavigate` 目标——**数据契约全链路** | `Link`/`push`/`replace`/`prefetch` 的 href 路径 + 动态段（非字面量需 `as Route`）；页面 props 走 `PageProps` 等 helper |
| 数据类型 | loader 返回什么类型，组件就收什么类型——改 loader 签名，组件侧编译报错 | Server Component 返回值 TS 推断，但「页面 ↔ 数据」无统一的生成契约 |
| 现状注记 | RR7 起稳定，是 RR7 对 v2 的工程化红利之一 | 13.2 beta → 15.5（2025-08-18）stable；`next typegen` 可脱离 dev/build 单独跑 |

**边界与代价**：把两者说成「同一件事」是常见错误——RR 的 typegen 解决「数据从哪来、是什么形状」，Next 的 typedRoutes 解决「链接能不能编译期点出来」；对全栈类型契约要求高的团队前者更对症，对多页面导航密集的应用后者更对症。Next 的类型体系细节见 [Next.js 常见面试题总结](../nextjs/summary.md)。

---

## 5. 生态与托管：Vercel、多运行时与 Shopify Hydrogen

### 5.1 部署形态：平台一等 vs 运行时中立

**结论**：Next 的部署优化以 Vercel 为一等目标（可自托管但特性倾斜），Remix 系的部署模型是**运行时中立**的适配器矩阵——同一份应用代码用 Web 标准 `Request`/`Response` 接口，接上 Node/Express、Cloudflare Workers、Deno、Bun 等任何运行时。

| 维度 | Next.js（App Router） | Remix v2 / RR7+ |
| --- | --- | --- |
| 一等目标 | Vercel：ISR/PPR/图片优化/Analytics 平台级整合 | 无一等平台；适配器等权 |
| 自托管 | 成熟：standalone 输出、16.2 起稳定 Adapter API 与公开适配器测试套件 | `@react-router/serve`/Express `createRequestHandler` 一行接入 |
| 多运行时 | 渲染运行时与平台特性耦合：Cache Components 仅 Node.js 运行时；边缘主要是 middleware/proxy 层 | Web 标准 API 一等：Cloudflare Workers/Deno/Bun 都是完整渲染目标 |
| 自托管代价 | 高级缓存特性（PPR/`use cache`/`cacheLife`）在非 Vercel 平台需自行补存储与失效链路 | 代价换成运维：CDN、进程管理、扩缩容自己来 |

**边界与代价**：「Next 可自托管」与「Next 自托管体验等同 Vercel」是两句话——平台深度特性（图片优化、ISR 再生存储、PPR 产物分发）在自托管侧要按官方 self-hosting 指南补齐；反过来 Remix 系的「中立」也有代价：没有任何平台替你把缓存、图片、分析做好，工程自主权与工程负担同源。部署细节见 [Next.js 部署与运行时](../nextjs/deployment-and-runtimes.md) 与 [Vite 与工程化](vite-and-engineering.md)。

### 5.2 Shopify Hydrogen 现状（已核实的版本注记）

**结论**：Hydrogen 是 Remix 团队（Shopify）的官方 storefront 方案，其底座已经完成「Remix v2 → React Router 7」的更替，且 **2026-10 起从「框架」降级为「库」**——应用自己拥有 server entry、router 与 build，Hydrogen 提供的是可组合的部分：Storefront API 客户端、cart/customer account 的请求处理、以及 Shopify 托管路由的 handler。

| 时间 | Hydrogen 形态 |
| --- | --- |
| ~2022-10（Remix 被收购）起 | Hydrogen 2 以 Remix 为底座，Oxygen 边缘托管 |
| 2025-05 | 升级 RR7：peer 依赖 `react-router` 7.6.0，拿到 typegen 类型与 middleware |
| 2025-07/09 | 跟进 RR 7.9.2：middleware/typegen 修正，新增 `createHydrogenContext` 帮助接入 |
| 2026-10 起 | **库化**：官方迁移指南（Migrate from legacy Hydrogen）明确「storefront stays on React Router；若还在 Remix，则顺手迁到 RR7」——legacy（≤2026-04）框架形态进入迁移通道 |

**解读**：Shopify 用脚投票的结果是——loader/action 心智（RR7）继续承载其 commerce 基建，「Remix 框架」这个载体让渡给 RR；同时 Shopify 面向下一代押注的是 Remix 3（官方已在 Newsletter 中提及 Shopify Editions 使用 Remix 3，以官方原文为准）。两条信号并存：**思想在 RR7 上延续，激进实验在 Remix 3 上进行**，商业生态的主流入口是前者。

**边界与代价**：库化让 Hydrogen 与 RR 版本绑定更紧——应用自己拥有 server entry、router 与 build，升级 RR 时要自行对齐 peer 依赖与构建配置（2026-10 测得的基线是 RR 7.15.1）；从 legacy 框架形态迁到库形态是一次真实工程改造（entry、路由配置、context 接线），不是换个包版本。

### 5.3 社区体量与 AI 工具生态

**结论**：Next 在社区体量、教程存量、组件库适配与招聘市场上是 React meta-framework 的事实标准（npm 下载量级差距显著，具体数字以 npm 实时数据为准）；Remix 系社区小而专注，但 RR7 合并把 loader/action 心智带给了全部 RR 用户——**学这套模式的人数反而在扩大**。

| 维度 | Next.js | Remix 系（RR Framework Mode） |
| --- | --- | --- |
| 教程/模板/组件库适配 | 最厚：几乎全部 UI 库有 App Router 示例 | 变厚中：RR7 后通用 RR 生态即 Remix 生态 |
| 招聘市场 | 事实标准，JD 出现频率最高 | 小池子，但「loader/action 全栈经验」是稀缺标签 |
| AI 编程工具适配 | 训练语料存量占优：脚手架、报错样本、示例多 | typegen + 显式数据契约对 AI 生成的类型收敛有利；语料存量在追赶 |
| 演进节奏 | 月度 minor（16.x），默认值语义曾两度反转 | 年度 major（RR8 起），语义以 future flag 预告 |

**边界与代价**：AI 适配差异正在缩小且方向对 RR 系有利（显式契约 > 隐式约定），但「AI 生成代码的默认形态是 Next」短期内仍是招聘与外包场景的实际优势——评估这条时把它当**当前现实**而不是**长期论据**。

---

## 6. 选型判断：决策图、场景表与迁移判断

### 6.1 决策流程图

**结论**：选型的第一分叉不是「Remix 还是 Next」，而是「要不要 meta-framework」——没有 SEO/服务端渲染诉求的应用，两个都不该是默认答案。

```mermaid
flowchart TD
    A["新项目：React 全栈框架选型"] --> B{"内容以静态为主<br/>交互为辅？"}
    B -->|是| C["Astro：内容站主场<br/>（islands，交互按需加载）"]
    B -->|否| D{"需要 SEO /<br/>服务端渲染？"}
    D -->|否| E["纯 SPA：Vite + React Router<br/>declarative mode<br/>（不上 meta-framework）"]
    D -->|是| F{"深度绑定 Vercel 一站式，<br/>或需要 RSC 组件级收益 /<br/>ISR / PPR？"}
    F -->|是| G["Next.js App Router"]
    F -->|否| H{"全栈 TS 团队、BFF 模式、<br/>自托管/多运行时成本敏感、<br/>不要缓存魔法、渐进增强是需求？"}
    H -->|是| I["Remix 系：新项目直接<br/>RR7/8 Framework Mode"]
    H -->|否| J{"非 React 技术栈？"}
    J -->|是| K["SvelteKit / Nuxt"]
    J -->|否| L["维持现状，按上面四问<br/>复盘后再动"]
```

### 6.2 三个选型清单

**选 Remix / RR Framework Mode 的信号**：

1. 全栈 TypeScript 小团队，前端仓库 + BFF 合一，loader/action 的「路由即端点」让接口层几乎零额外设计；
2. 自托管/多运行时是硬需求：已有 Node 集群、或要上 Cloudflare Workers 边缘、成本敏感不想绑平台；
3. 缓存治理已有体系（CDN 团队、purge 链路成熟），不需要也不想要框架代管缓存；
4. 渐进增强是真实需求：弱网市场、表单主导的转化链路、无障碍优先；
5. 存量是 Remix v2——EOL 后迁 RR7 是官方主路径/最小阻力路径（codemod 路径，见 [philosophy-and-evolution.md](philosophy-and-evolution.md)）。

**选 Next.js App Router 的信号**：

1. RSC 收益场景成立：重交互页面里大块服务端渲染、客户端 JS 敏感（仪表盘、内容平台）；
2. 内容/商品页需要 ISR 或 PPR：CMS webhook 驱动的按需失效（`revalidateTag`）是一等能力；
3. Vercel 生态是真实收益而非沉没成本：一站式图像/分析/预览部署；
4. 团队招聘按「App Router 经验」市场定价，要最大候选人池；
5. AI 辅助开发强度高，需要最大语料存量与模板默认值。

**两边都不选的信号**：

1. 纯静态内容站（文档、博客、营销页）：Astro 的 islands 模型交付成本更低；
2. 无 SEO 的后台/工具：Vite + React Router declarative mode（或 RR 的 SPA mode，保留 clientLoader/clientAction 的按路由数据架构）最轻；
3. 非 React 团队：SvelteKit/Nuxt 各自生态内是更顺的答案；
4. 已在 TanStack Router + Vite 自建栈上运行良好：迁移要换的是数据心智，收益不保证为正。

### 6.3 四个典型场景的选型与理由

| 场景 | 建议 | 理由 | 什么时候不成立 |
| --- | --- | --- | --- |
| Shopify 生态电商 storefront | Hydrogen（RR7 底座）+ Oxygen | cart/customer 的服务端 handler、Storefront API 客户端、结账表单渐进增强都是现成组合；2026-10 库化后底座明确是 RR7 | 自建电商（非 Shopify 生态）→ 用下一行判断 |
| 自建电商（强 SEO + 表单结账） | 按缓存失效治理能力分：商品价/库存高频变更、要 on-demand 失效 → Next（ISR + `revalidateTag`）；变更低频 + 弱网移动端结账链路 → RR 系（CDN `s-maxage` + 渐进增强下单） | 两边都能做出合格电商，分歧在「失效原语开箱 vs CDN 治理自主」 | 团队两头都缺（既无 CDN 治理又不想学缓存矩阵）→ 先补能力再选框架 |
| 内容资讯站 | Next.js | ISR/PPR/图片优化/Metadata API 全部为此设计；CMS webhook → `revalidateTag` 按需失效是一等路径 | 全站极静态、更新可接受「重新部署」→ Astro 更便宜；团队 RR 栈强 → SSR + `headers`（s-maxage + SWR）+ CDN purge 也能做，工程量自担 |
| 内部中台/后台 | 通常都不上 meta-framework：纯 SPA（Vite + RR declarative）成本最低 | 无 SEO，SSR/ISR/PPR 全部用不上；RR 的 SPA mode（`ssr:false`）适合「想要 loader/action 架构但不要 SSR」的中台 | 中台需要服务端聚合多下游（BFF 属性强）→ RR Framework Mode 的 loader/action 收敛比 Next 的「Route Handler + RSC 混合」更直观；已是 Next 团队 → 别为「标准」重写 |
| 出海边缘部署 | 看边缘指什么：Cloudflare Workers 全球边缘跑应用逻辑 → RR 系（Web 标准 API + Cloudflare 适配器一等，cookie session 天然适配边缘）；Vercel 全球边缘 → Next 是主场 | RR 的运行时中立在多边缘平台上是结构性优势；Next 的边缘优势与 Vercel 绑定 | 自建 K8s 多地域 → Next standalone 也成熟，此时「边缘」优势两边趋同，回到团队栈判断 |

### 6.4 迁移判断：Next 用户要不要迁 RR7/8？——不要

**结论**：RR7 合并后，「Next.js 会不会被 Remix 系取代、要不要趁早迁」成了真实的架构讨论题。答案是否定的：**对已在 Next 上运行的团队，迁 RR Framework Mode 的成本收益为负**。

| 论据 | 内容 |
| --- | --- |
| ① 迁移是重写不是升级 | App Router 与 Framework Mode 是两套心智：RSC/Server Actions/缓存体系 → loader/action/headers，文件约定、数据流、失效模型全换；v2→RR7 有官方 codemod，Next→RR **没有** |
| ② 收益面窄 | RR 的差异化优势（自托管可移植、HTTP 显式语义、无缓存魔法）对已用 Next 的团队不是痛点；而 Next 独有的 ISR/PPR/成熟 RSC 在 RR 侧不存在或 unstable（4.2）——迁移是用「有的」换「想要的」 |
| ③ 无停更风险 | Next 持续高频演进（16.x 月度 minor），RR8 进入年度 major 节奏；两边都不存在「再不迁就断粮」的压力，迁移的时间窗口价值为零 |
| ④ 组织成本 | 招聘池与生态默认值在 Next 侧；双框架并行期的代码评审、依赖维护、踩坑知识不共享 |

**边界与例外**：两种情形下迁移可以成立——① 团队明确要摆脱平台锁定 + 全栈 TS + 应用规模可控，按「新项目重写」而不是「迁移」立项评估；② 存量根本不是 Next 而是 Remix v2（EOL）或更老的 CRA/自建 webpack 栈——前者迁 RR7（codemod 路径），后者新项目按 6.1 决策图重选。**真正该动的是存量 v2，不是 Next 存量。**

**实践**：如果既想要「保留双向迁移的选项」，工程动作是把数据访问层抽薄——loader/action 或 Server Component 都只调同一层 service/数据模块，框架特性（缓存声明、失效调用、错误边界）留在路由模块壳层。这不是抽象洁癖，而是两边共享 React 与客户端生态、差异集中在数据层与缓存层的直接推论。

---

## 7. 高频追问集

**Q1：一句话说清 Remix 和 Next.js 的最大区别。**
期望答案：两者功能高度重叠，分歧在把哪条第一性原理贯彻到底——Remix 把「路由 = HTTP 端点」贯彻到底：loader/action 显式数据流、headers 导出、状态码一等公民、框架不内建缓存、渐进增强；Next.js 把「组件 = 渲染单元」贯彻到底：RSC 优先、数据内嵌组件、内建多层缓存原语、Vercel 深度集成。加分的第二句：「显式 HTTP vs 隐式缓存」的控制权之争，且 Next 15/16 的默认值演进正在向 Remix 的立场收敛。

**Q2：「Next.js 有内建缓存所以性能更好」——对吗？**
期望答案：不对，要分层反驳。① 性能上限不由「有没有内建缓存」决定：Remix 的 `headers` + CDN `s-maxage` 直出是边缘命中、可不回源，与 Next 服务端缓存是两条路径，前者上限不低；② 「有缓存」≠「缓存语义可控」：Next 13/14 默认缓存制造过大规模正确性问题（第三方库 fetch 被缓存、失效玄学），15 反转默认、16 全显式化——框架代管缓存有代价，这正是两次默认值反转的动因；③ 真实瓶颈常在取数拓扑而非缓存：Remix 按段并行/RR7 单请求 vs RSC + Suspense 流式，各有解法；④ 结论：默认性能好 ≠ 你的场景性能好，对比必须落到具体页面类型与团队缓存治理能力上。

**Q3：场景题——电商 storefront 怎么选？**
期望答案：先看生态。Shopify 生态：Hydrogen + Oxygen（2026-10 起是构建在 RR7 之上的库）——cart/customer 服务端 handler、Storefront API 客户端、结账渐进增强都是现成的，几乎没有第二选项的理由。自建电商：两边都能做，判断轴是缓存失效治理——商品价格/库存高频变更、需要 on-demand 失效 → Next（ISR + `revalidateTag`）；变更低频、弱网移动端结账链路是转化关键 → RR 系（CDN 缓存 + 渐进增强表单）。能说出「判断轴是失效治理能力」即可区分背诵与理解。

**Q4：场景题——内容资讯站怎么选？**
期望答案：Next.js 主场。ISR/PPR、`next/image`、Metadata API、CMS webhook → `revalidateTag` 按需失效全部为此设计。Remix 系可行但要接受能力缺口：RR7 的 `prerender` 无运行时再生（更新靠重新部署），或走 SSR + `headers`（`s-maxage` + `stale-while-revalidate`）+ 自建 CDN purge——功能可达，工程量自担。反方：全站极静态、更新可接受重新部署时，Astro 成本更低。

**Q5：场景题——内部中台/后台怎么选？**
期望答案：通常两个都不选。无 SEO 诉求，SSR/ISR/PPR 的核心卖点全部失效——纯 SPA（Vite + React Router declarative mode）成本最低；若中台需要 BFF（服务端聚合多个下游系统），RR Framework Mode 的 loader/action 把接口层收敛在路由上，比 Next 的「Route Handler + RSC 组件取数」混合形态更直观；RR 的 SPA mode（`ssr:false`）适合「要 loader/action 架构、不要 SSR」的中间态。已是 Next 团队则别为「架构洁癖」重写。

**Q6：场景题——出海边缘部署怎么选？**
期望答案：先定义「边缘」。要应用逻辑跑在 Cloudflare Workers 这类多边缘运行时 → RR 系的结构性主场：Web 标准 `Request`/`Response`、Cloudflare 适配器一等、cookie session 天然适配边缘（无服务端存储依赖）。要 Vercel 的全球边缘网络与一站式 → Next 主场，但注意自托管非 Node 平台上 Cache Components 不支持（仅 Node.js 运行时）、边缘层主要是 proxy/middleware。自建 K8s 多地域部署时两边趋同，回到团队栈与招聘判断。

**Q7：RR7/RR8 合并之后，「Remix」还值得学吗？**
期望答案：值得——学的是思想不是包名。loader/action/嵌套路由/渐进增强已通用化为 React Router Framework Mode 的默认形态，RR 用户群体即这套心智的传播面；v2 的 API 与 RR7 基本一一对应，工程改动集中在 import、entry 与路由配置。同时这套思想正在被更广的生态吸收（TanStack Router/Start 同类模型）。反过来说「Remix 过时了」混淆了两个事实：包名 `@remix-run/*` 停更（v2 EOL）与数据心智持续演进（RR8）——把「项目存续」与「理念延续」分开讲，是本题材最高级的答法（背景见 [philosophy-and-evolution.md](philosophy-and-evolution.md)）。

---

## 8. 参考资料

**Remix / React Router 官方**

- Remix v2 文档：<https://remix.run/docs>（loader/action、headers、session 各章）
- React Router 文档（Framework Mode 起点）：<https://reactrouter.com/start/essential>
- Pre-rendering（`prerender` 配置与 `ssr:false`）：<https://reactrouter.com/how-to/pre-rendering>
- React Server Components（experimental 注记、`unstable_reactRouterRSC`）：<https://reactrouter.com/how-to/react-server-components>
- Changelog（v7/v8 全部 release 记录）：<https://reactrouter.com/changelog>
- React Router v8 发布公告（2026-06-17，含 Remix v2 EOL 口径）：<https://remix.run/blog/react-router-v8>
- Merging Remix and React Router（2024-05-15）：<https://remix.run/blog/merging-remix-and-react-router>
- Remix Newsletter #47（Remix 3.0.0 stable，2026-10）：<https://remix.run/newsletter>

**Next.js 官方**

- Next.js 15 发布公告（缓存默认值反转，2024-10）：<https://nextjs.org/blog/next-15>
- Next.js 15.5（typedRoutes 转 stable、`next typegen`，2025-08-18）：<https://nextjs.org/blog/next-15-5>
- 缓存指南（旧模型四层）：<https://nextjs.org/docs/app/guides/caching>
- 缓存（Cache Components 模型）：<https://nextjs.org/docs/app/getting-started/caching>
- Server Actions 与 Mutations（安全：公网端点、action ID、Origin 对比）：<https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations>
- Data Security 指南（`allowedOrigins`）：<https://nextjs.org/docs/app/guides/data-security>
- typedRoutes 配置参考：<https://nextjs.org/docs/app/api-reference/config/next-config-js/typedRoutes>
- 升级到 Next 16（`cacheComponents`、PPR 入口收敛）：<https://nextjs.org/docs/app/guides/upgrading/version-16>

**Shopify Hydrogen 官方**

- Hydrogen 文档：<https://shopify.dev/docs/storefronts/hydrogen>
- Migrate from legacy Hydrogen（2026-10 库化口径）：<https://shopify.dev/docs/storefronts/hydrogen/migrate>
- Hydrogen updates（RR7 跟进、typegen 与 middleware）：<https://hydrogen.shopify.dev/updates>

**兄弟专题**：[Remix 常见面试题总结](summary.md)、[philosophy-and-evolution.md](philosophy-and-evolution.md)（版本时间线）、[nested-routing-and-resources.md](nested-routing-and-resources.md)（嵌套路由与并行）、[loader-action-data-flow.md](loader-action-data-flow.md)（revalidation 语义）、[forms-fetchers-optimistic-ui.md](forms-fetchers-optimistic-ui.md)（渐进增强与乐观 UI）、[ssr-hydration-and-streaming.md](ssr-hydration-and-streaming.md)（流式管线）、[error-boundaries.md](error-boundaries.md)（错误边界）、[http-semantics-cache-sessions.md](http-semantics-cache-sessions.md)（HTTP 缓存深挖）、[vite-and-engineering.md](vite-and-engineering.md)（工程化）、[SSR 与 Server Components](../react/ssr-and-server-components.md)（RSC 机制）、[Next.js 缓存体系](../nextjs/caching-system.md)（Next 缓存机制）

---

## 附：一页速记

**心智层**

1. 功能重叠，原理分叉：Remix = 「路由即 HTTP 端点」（Web 标准、显式数据流、无内建缓存、渐进增强）；Next = 「组件即渲染单元」（RSC 优先、数据内嵌、内建多层缓存、平台集成）。
2. 「显式 HTTP vs 隐式缓存」：Next 13/14 缓存一切 → 15（2024-10）默认反转 → 16 `cacheComponents` 全显式——Next 正向 Remix 的立场收敛；分歧的价值是让团队按缓存治理能力选默认。
3. 同一功能的错位：Remix 版 bug 多在 CDN 缓存窗口，Next 版 bug 多在失效原语用错。

**数据层**

4. 读路径：loader = 路由段粒度、框架保证并行、数据契约显式；RSC async component = 组件粒度、默认串行（消瀑布要「传 Promise + `use()`」）、裁剪更细。
5. 写路径：action 提交即默认重验证（`shouldRevalidate` 豁免）；Server Action 必须显式 `revalidateTag`/`updateTag`——「提交即刷新」vs「缓存什么失效什么」。
6. 两边的 action/Server Function 都是公网 POST 端点：鉴权校验写在函数体内；Next 有 action ID + Origin/Host 对比兜底，Remix v2 自建（RR8 起框架层 origin 校验默认开）。

**缓存层**

7. Remix 两层地图：HTTP 缓存（headers/CDN）+ 框架导航数据（内存态）；无内建数据缓存、无失效原语——失效 = CDN purge + 自建。
8. Next 四层→三存储：键、生命周期、失效矩阵是考点核心；15 起 page 段 staleTime 0；`use cache` 默认每实例内存、不跨部署。
9. 心智负担不是有无之差而是位置之差：Remix 交学费给 HTTP/CDN 治理，Next 交学费给框架内部矩阵。

**渲染层**

10. 功能差距最大的一层：RR 系无 ISR/PPR（`prerender` 无再生），RSC 到 RR 8.5.x 仍 unstable/experimental；Next 全谱系（SSR/SSG/ISR/PPR/RSC 一等）。
11. 类型安全路由：RR typegen = 数据契约全链路（默认开）；Next typedRoutes = 导航路径类型（15.5 stable，opt-in）+ `PageProps` helper。

**生态层**

12. 部署：Next 一等目标是 Vercel（自托管成熟但特性倾斜，Cache Components 仅 Node.js 运行时）；Remix 适配器矩阵跨 Node/Cloudflare/Deno/Bun，代价换成运维。
13. Hydrogen：底座已从 Remix v2 更替为 RR7，2026-10 起降为「库」（应用拥有 server entry/router/build）；Shopify 面向下一代押注 Remix 3。
14. 社区与 AI：Next 是事实标准（招聘池最大、语料最厚）；RR7 合并后 loader/action 心智的传播面反而在扩大。

**选型层**

15. 第一分叉是「要不要 meta-framework」：无 SEO → 纯 SPA；纯静态 → Astro；非 React → SvelteKit/Nuxt。
16. 要 RSC/ISR/PPR 或 Vercel 一站式 → Next；要 BFF/自托管/多运行时/Web 标准可移植/不要缓存魔法 → RR Framework Mode（新项目直接 RR7/8）。
17. 迁移判断：Remix v2 存量 → 迁 RR7（codemod，EOL 后官方主路径）；**Next 存量 → 不迁**——重写成本、收益面窄、无停更风险、组织成本四条论据。
18. 保留双向选项的工程动作：数据访问层抽薄，框架特性留在路由壳层。

**一句话**

> Remix vs Next.js 的所有对比题，最终都指向同一个判断：**这不是「哪个框架更好」之争，而是「缓存语义的控制权放在 HTTP 与 CDN 还是放在框架原语、数据契约显式收敛在路由还是内嵌进组件」之争——你能按团队的能力与场景把这两个变量说清楚，选型题就赢了；而版本口径（Remix v2 EOL、RR7/8 继承、Remix 3 换赛道、Next 15/16 缓存语义反转）是所有论述的地基。**
