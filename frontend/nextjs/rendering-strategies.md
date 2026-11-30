# 渲染策略详解：静态、动态、ISR、流式与 Cache Components

> 一句话概括：Next.js 的渲染策略回答的是「这条路由的 HTML 在什么时候、由谁生成、多快过期」——上一代模型用段配置在「构建期静态」与「每请求动态」之间二选一，ISR 与流式分别补上新鲜度和 TTFB 两个缺口；Next 16 的 Cache Components 用「`'use cache'` 显式缓存 + 静态壳先行 + Suspense 动态洞」把四个模式统一成一个模型，`dynamic`/`revalidate`/`fetchCache` 段配置随之退场。

预计阅读时间：大约 75 分钟

所属主题：[Next.js 常见面试题总结](summary.md)

本文以 Next.js 16（2025-10-21 GA）为基线，Cache Components 语义以 16.4（2026-10-06）为准，版本归属单独标注：fetch 默认不缓存（Next 15，2024-10）；`dynamic`/`dynamicParams`/`revalidate`/`fetchCache` 在 cacheComponents 启用后移除（v16.0.0）；Partial Prefetching（随 16.3 发布，2026-08-03；预览公告 2026-06-25）；`ensureStatic` 与 create-next-app 默认开启（16.4）。React 层机制——`renderToPipeableStream` 流式输出、水合、RSC Payload、PPR 的 `prerender`/`resume` API——已在 [SSR 与 Server Components](../react/ssr-and-server-components.md) 详述，本文只讲 Next.js 框架层的配置与判定落地，机制细节交叉链接、不重复展开。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」组织。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、3.1、5.1、6.1、9 | 静态/动态怎么判定、`loading.js` 是什么、`'use cache'` 怎么标 |
| 中级（1~3 年） | 全部，重点 2.2~2.3、4、5.2~5.3、6.2~6.4 | 段配置语义与优先级、ISR 时序、Suspense 划分、`cacheLife`/`cacheTag` |
| 高级（3 年+） | 3.4、4.3、6.4~6.7、7、8.2 | PPR 机制、多实例缓存、`ensureStatic` 档位、迁移与静默回退 |
| 选型/架构 | 1.1、6.1、7.2、8 全部、9 | 五模式决策表、新模型默认化节奏、迁移策略与坑 |

目录：

1. 模式全景：五种模式与 HTML 生成时机
2. 静态与动态的判定规则（上一代模型）
3. generateStaticParams：动态路由的静态化
4. ISR：增量静态再生
5. 流式渲染落地：loading.js 与 Suspense
6. Cache Components：Next 16 的新模型
7. PPR：静态壳与动态洞
8. 选型矩阵与迁移
9. 高频追问集
10. 参考资料

---

## 1. 模式全景：五种模式与 HTML 生成时机

### 1.1 五模式对照表

**结论**：React 专题的六形态表（CSR/SSG/SSR/ISR/Streaming SSR/PPR，见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 1.1）回答的是「HTML 何时由谁生成」的机制问题；本节从 Next.js 视角回答「怎么配置得到它、判定发生在哪」。关键认知：**Next.js 没有为每种模式提供独立开关——模式是判定结果，由代码在渲染中触碰了什么决定**，配置项只是干预这个判定。

| 模式 | 在 Next.js 中如何获得 | HTML 生成时机 | 新鲜度 | 服务器成本 | 典型场景 |
| --- | --- | --- | --- | --- | --- |
| Static（SSG） | 不触碰动态 API，取数可缓存或无取数 | `next build` 时一次 | 部署前不变（可按需失效） | 极低（CDN 直出） | 文档、营销页 |
| Dynamic（SSR） | 触碰 `cookies()`/`headers()`/`searchParams`，或未缓存取数（旧模型可 `force-dynamic` 显式声明） | 每次请求 | 实时 | 高（每请求计算） | 个性化首页、搜索结果 |
| ISR | `revalidate` 段配置或 fetch 级 `next.revalidate`（新模型：`use cache` + `cacheLife`） | 构建时 + 到期后首个请求触发后台再生 | 有滞后窗口（可按需消除） | 低~中 | 电商列表、内容站 |
| Streaming | `loading.js` 或手写 `<Suspense>` | 请求时先发 shell，慢边界随流补齐 | 实时（每边界独立） | 中 | 取数速度参差的内容页 |
| PPR | Cache Components（静态壳 + 动态洞） | 构建期产出壳；洞在请求时填充 | 壳恒定，洞实时 | 低~中 | 静态骨架 + 个性化区块 |

**边界与代价**：这张表的「如何获得」在两种模型下读法不同——上一代模型是「无动态 API 则静态、有则动态」的隐式判定；Cache Components 是「默认动态、显式缓存」的显式声明。同一条路由在两边的答案可能相反（迁移时的静默回退见 8.2）。

### 1.2 一条路由的判定链路

```mermaid
flowchart TD
    A["next build 开始预渲染路由"] --> B{"渲染中触及<br/>Request-time API？<br/>cookies() / headers() / draftMode() / searchParams"}
    B -- 否 --> C{"取数是否全部可缓存？<br/>（未缓存 fetch、no-store、直连 ORM）"}
    C -- 是 --> D["完全静态：构建期产出 HTML，CDN 直出"]
    C -- 否 --> E["动态渲染：每请求执行"]
    B -- 是 --> F["从触碰点起转为动态：<br/>auto 模式下触碰点之前的<br/>可缓存 fetch 仍在构建期执行并预渲染"]
    D -.->|"revalidate 到期或按需失效"| G["ISR：后台再生，替换缓存"]
```

**机制**：上一代模型下，预渲染从路由根部开始推进，一旦遇到「预渲染期无法确定值」的操作（2.1 的清单），路由从该点切换为动态渲染。判定是**位置敏感**的：官方对默认行为的描述是「未设置 `cache` 选项的 fetch，若在任何 Request-time API 之前可达，会在 `next build` 时执行一次；在 Request-time API 之后才发现的请求则每次请求执行」——即同一条路由可以「前半段静态、后半段动态」。

**边界与代价**：判定依赖静态分析的可达性，运行期条件分支（`if (flag) await cookies()`）可能逃过构建期判定；这也是 Cache Components 改为「运行时标记 + dev 期校验」的原因（6.3~6.4）。

**实践/追问**：面试答「什么时候静态」不要背清单，答判定逻辑——「预渲染时能算出全部输出就静态；任何一个值要等请求才知道，从那个值开始动态」。

---

## 2. 静态与动态的判定规则（上一代模型）

本章口径为**未启用 cacheComponents** 的模型（Next 15/16 默认）。多数存量应用仍运行它，面试深挖也集中于此；Cache Components 下的语义变化见第 6 章。

### 2.1 哪些操作触发动态渲染

**结论**：官方把这一类操作统称为 Request-time APIs——预渲染期无法确定值、必须等请求才有的读取。触碰它们（或未缓存取数）即从触碰点起转为动态渲染。

| 触发项 | 为什么预渲染不了 | 备注 |
| --- | --- | --- |
| `cookies()` | 值随请求变化 | `force-static` 下返回空值 |
| `headers()` | 请求头逐请求不同 | 同上 |
| `draftMode()` | 读草稿态 Cookie | CMS 预览入口，同属动态 API |
| `searchParams` | 页面 props 中访问，或客户端 `useSearchParams()` | URL 查询参数是请求数据；`useSearchParams` 在静态渲染中还要求 Suspense 边界（见 [server-client-boundary](server-client-boundary.md)） |
| 未缓存取数 | `cache: 'no-store'`、`next.revalidate: 0`，或绕过 fetch 直连 ORM | Next 15 起 fetch 默认不缓存 |
| `export const revalidate = 0` | 显式声明「每次都动态」 | 即使没有其他动态 API 也生效 |

**机制**：判定按渲染推进顺序生效。以默认 `fetchCache = 'auto'` 为例：Request-time API 之前可达的可缓存 fetch 在构建期执行并进入预渲染产物；之后才执行的 fetch（以及触碰动态 API 的组件）进入每请求路径。

**边界与代价**：`cookies()` 这类读取会**把整段渲染拖入动态**，而多数页面只有头部用户名是真正个性化的——这正是旧模型「全有或全无」的痛点，PPR/Cache Components 用「洞」解决（6.3、7）。

**实践/追问**：排查「页面为什么变动态了」按清单倒查——新增的 `searchParams` 读取、第三方组件里藏着的 `cookies()`、某次依赖升级把 fetch 默认值改了，都常见。

### 2.2 段配置 `dynamic` 的四值语义

**结论**：`dynamic` 是对整个路由段渲染模式的强制声明，四值语义如下（官方对照原文见表注）。

| 值 | 语义 | 官方给出的等价描述 |
| --- | --- | --- |
| `'auto'`（默认） | 尽可能缓存，不阻止任何组件 opting into dynamic | 判定链路（1.2）按默认规则走 |
| `'force-dynamic'` | 强制每请求渲染，路由内所有 fetch 强制不缓存 | 等价于「每个 fetch 设 `{ cache: 'no-store', next: { revalidate: 0 } }` + `fetchCache = 'force-no-store'`」 |
| `'error'` | 强制预渲染：任何组件使用 Request-time API 或未缓存数据即报错 | 等价于 Pages Router 的 `getStaticProps`；每个 fetch 设 `cache: 'force-cache'`；`fetchCache = 'only-cache'` |
| `'force-static'` | 强制预渲染：**让 `cookies()`、`headers()`、`useSearchParams()` 返回空值** | 仍可被 `revalidate`/`revalidatePath`/`revalidateTag` 失效 |

**机制与陷阱**：`'error'` 与 `'force-static'` 都「强制静态」，区别在失败行为——前者报错（Fail Fast，适合 CI 把关），后者静默给空值（**个性化数据悄悄消失**，Cookie 驱动的布局在它下面会渲染成未登录态）。`'force-static'` 的空值语义是它的最大陷阱：本意是「我知道这页不需要请求数据」，实际效果可能是「请求相关的值全变空」。

**边界与代价**：段配置作用于**整段**（layout 级声明会罩住所有子页面）。一个根 layout 上的 `force-dynamic` 会把全站打回每请求渲染，而页面作者未必知道这个导出存在。

**实践/追问**：新代码里 `force-dynamic` 基本不该出现——默认判定已经「有动态 API 就动态」，显式声明只在与默认判定冲突时才有意义；它的正名场景是把「隐式静态」明确压回动态，例如防止营销页被未来误加的缓存意外固化。

### 2.3 `revalidate` 与 `fetchCache`：语义与优先级

**结论**：`revalidate` 控制「缓存多久后可再生」，`fetchCache` 批量改写路由内 fetch 的缓存默认值。两者都有明确的优先级规则，是高频考点。

**`revalidate` 的三层规则**（全部为官方原文口径）：

| 规则 | 原文/语义 |
| --- | --- |
| fetch 级覆盖段默认 | 段配置「does not override the `revalidate` value set by individual `fetch` requests」——段值是默认，fetch 级 `next: { revalidate: n }` 更精确者生效 |
| 路由级取最低 | 「The lowest `revalidate` across each layout and page of a single route will determine the revalidation frequency of the *entire* route」；单个 fetch 也可以设更低值来提高整条路由的再生成频率 |
| 值必须静态可分析 | `revalidate = 600` 合法；`revalidate = 60 * 10` **不合法**（构建期无法求值） |

值语义：`false`（默认）≈ `Infinity` 的启发式——缓存所有 opt-in 缓存的 fetch；`0` 强制每次动态渲染（并把未显式声明的 fetch 默认改为 `no-store`，但保留显式 `force-cache`/正数 revalidate）；正数 n 为秒。

**`fetchCache` 的七值与三档优先级**：

| 档位 | 值 | 对 fetch 显式 `cache` 选项的作用 |
| --- | --- | --- |
| 供默认 | `'auto'`（默认）、`'default-cache'`、`'default-no-store'` | 显式选项优先；未显式时才填默认值 |
| 强制覆盖 | `'force-cache'`、`'force-no-store'` | 无视显式选项，全部改写（`force-no-store` 下「即使提供 `force-cache` 也每请求重取」） |
| 校验冲突 | `'only-cache'`、`'only-no-store'` | 填默认值之外，发现冲突的显式选项直接报错 |

跨段组合规则（官方原文口径）：`force-cache` 压过 `only-cache`（`force-no-store` 同理压过 `only-no-store`）；同一路由内 `only-cache` + `only-no-store`、`force-cache` + `force-no-store` 均不允许；父段不得是 `default-no-store` 而子段为 `'auto'` 或 `*-cache`（同一 fetch 会出现两种行为）；官方建议共享父 layout 保持 `'auto'`，在分歧的子段定制。

**边界与代价**：这套优先级体系复杂到官方自己标注 `fetchCache` 是「仅在确需覆盖默认行为时使用的 advanced option」。复杂度正是 Next 16 用 `'use cache'` 体系整体替换它的动机（6.7 的映射表）。

**版本归属**：以上语义在未启用 cacheComponents 的 Next 16 中继续有效（官方为此保留专门的旧模型指南）；**一旦启用 cacheComponents，`dynamic`、`dynamicParams`、`revalidate`、`fetchCache` 四个导出在 v16.0.0 被移除，继续导出会直接报错**。

### 2.4 Next 15 的默认翻转与静默回退

**结论**：Next 15（2024-10）把 fetch 默认值从缓存改为不缓存——「静态」变得更难达成，升级最大风险是**静默回退**。

**机制**：Next 13~14 时代 fetch 默认近似 `force-cache`，大量页面因此「碰巧静态」；Next 15 起默认 `no-store` 化。依赖旧默认的页面升级后不会报错，而是变成每请求真实取数——流量与延迟成本悄悄上涨。

**实践/追问**：升级审计三件事——列出全部 fetch 调用点并显式声明缓存意图；`next build` 产物里核对哪些路由仍带预渲染标记（○/ƒ 符号）；对关键路由压测比对升级前后的上游取数量。缓存体系全貌见 [caching-system](caching-system.md)。

---

## 3. generateStaticParams：动态路由的静态化

### 3.1 基本语义与 dynamicParams

**结论**：`generateStaticParams` 在**构建期**为动态路由（`[slug]`、`[category]/[product]`）生成参数清单，把「请求时才知道的 URL」提前变成静态产物；`dynamicParams`（默认 `true`）决定清单之外的路径怎么处理。

| 维度 | 语义 |
| --- | --- |
| 调用时机 | dev 期导航到路由时调用；`next build` 期在对应 Layout/Page 生成**之前**调用；**ISR 再生成时不会再次调用** |
| 返回格式 | 对象数组，每个对象填满该路由的动态段；catch-all 段值为数组（`{ slug: ['a', '1'] }`） |
| `dynamicParams = true`（默认） | 未生成的路径在**首次请求时按需生成**——这是动态路由能配 ISR 的前提（4.1） |
| `dynamicParams = false` | 只有清单内的路径可服务，清单外 404（catch-all 则不匹配） |

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetch('https://api.example.com/posts').then((r) => r.json());
  return posts.map((post) => ({ slug: post.slug }));   // [{ slug: 'hello-world' }, ...]
}
```

**边界与代价**：清单来自构建期取数——数据源在构建期不可达会导致构建失败或空清单；清单越长构建越慢（与 6.6 的「不是每条路由都值得预渲染」呼应）。

### 3.2 嵌套布局的生成规则

**结论**：多层动态段有两个方向——**bottom-up**（页面级一个函数生成全部段）与 **top-down**（父段生成自己的段，子函数**按父的每组参数各执行一次**）。方向规则：「可以为当前 layout/page **之上**的动态段生成参数，不能为之下方的」。

```tsx
// top-down：app/products/[category]/[product]/page.tsx
// 父 layout 或本页先给出 category；本函数对每个 category 各执行一次
export async function generateStaticParams({
  params: { category },
}: {
  params: { category: string };
}) {
  const products = await fetch(`https://api.example.com/products?category=${category}`).then((r) => r.json());
  return products.map((p) => ({ product: p.id }));
}
```

**机制**：官方口径是「若路由中多个动态段都用了 `generateStaticParams`，子函数会为父函数生成的**每组** params 各执行一次」，且「`params` 参数可以同步访问、只包含父段的参数」。最终产物是父参数 × 子参数的笛卡尔积，而不是两个数组的简单拼接。

**实践/追问**：面试常把「嵌套生成」答成「两个数组合并」——正确表述是**逐组执行、笛卡尔组合**；`[category]` layout 只能生成 `[category]`，想补 `[product]` 必须下移到 page。

### 3.3 与 ISR 的组合

**结论**：动态路由想要运行期再生成（ISR），必须满足「所有路径都在运行期可达」——官方规则：「必须返回空数组或使用 `dynamic = 'force-static'`，才能在运行期 revalidate 路径」。构建期生成的条目到期后按 4.1 的时序再生；首次请求到达的未生成路径按需渲染并进入 ISR 缓存。

**边界与代价**：`generateStaticParams` 在再生成时不再调用——再生成只是「用同一份数据获取逻辑重渲染」，若数据源结构变了（新字段），再生成结果反映的是新数据而非新清单。

### 3.4 Cache Components 下的变化

**结论**：新模型重写了三个规则（版本归属 v16.0.0 起）：

| 规则 | 旧模型 | Cache Components |
| --- | --- | --- |
| 空清单 | 合法（= 全部路径运行期生成） | **构建报错**（`empty-generate-static-params`）——必须至少返回一组参数，供框架预渲染并校验「路由不会在壳里访问 `cookies()` 等」 |
| 构建期不知道参数 | 返回 `[]` | 返回占位参数（如 `[{ slug: '__placeholder__' }]`）配合 `notFound()`；官方提示这会削弱构建期校验，可能引发运行期错误 |
| `dynamicParams` | 可配置 true/false | **不支持**，导出即随其他段配置一并报错；未列出的路径天然「壳先行 + 后台升级」（6.6） |

**实践/追问**：新模型下 `generateStaticParams` 的定位从「白名单」变成「优化清单」——官方明确「未返回的路径仍会在请求时服务」。挑热门页与可预测内容预渲染，长尾交给运行期，是官方推荐姿势。

---

## 4. ISR：增量静态再生

### 4.1 时间再生的 stale-while-revalidate 时序

**结论**：ISR = SSG + 到期后台再生，行为就是 HTTP 的 stale-while-revalidate：**到期后的第一个请求拿到的仍是旧页（立即返回，不等待），同时后台开始生成新版本；新版本生成成功后，之后的请求才拿到新页**。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant N as Next.js 服务器
    Note over N: 构建期：页面已预渲染入缓存
    B->>N: 请求 /blog（缓存内）
    N->>B: 缓存页（HIT）
    Note over N: revalidate = 60 计时到期
    B->>N: 请求 /blog
    N->>B: 立即返回旧页（STALE）
    N->>N: 后台再生新版本
    Note over N: 再生成功，替换缓存
    B->>N: 下一个请求
    N->>B: 新页（HIT）
```

**机制**（官方七步口径的压缩版）：`generateStaticParams` 使动态路由具备 ISR 资格 → 构建期为每条路径预渲染 → 请求全部命中缓存瞬时返回 → `revalidate` 到期后首个请求仍拿旧页，缓存同时失效、后台开始再生 → 再生成功后替换缓存 → 清单外路径首次请求按需生成（`dynamicParams` 语义，3.1）。

**边界与代价**：

- **滞后窗口**是 ISR 的本质代价——「最多旧一个 revalidate 周期 + 一次再生耗时」；
- **再生失败不回滚**：官方口径「再生成抛错时，最后成功生成的数据继续从缓存服务；下一个请求会重试再生成」——不会出现「再生失败导致页面空白」，但也意味着坏数据可能多滞留一个周期；
- 官方建议「把 revalidate 设高（1 小时而不是 1 秒）；要更精准用按需再生成；要实时就换动态渲染」；
- 多条 fetch 的 revalidate 不同时取**最低值**作为路由的 ISR 频率（2.3）。

**实践/追问**：面试必考「到期后第一个请求是旧是新」——**旧**。ISR 的快就是拿这个窗口换的，与 CDN 的 stale-while-revalidate 指令同构。

### 4.2 按需再生成：revalidatePath / revalidateTag

**结论**：时间窗口解决不了「写操作后立刻可见」，按需失效有两把钥匙——按路径（`revalidatePath`）与按标签（`revalidateTag`）。机制细节（缓存键如何构成、标签如何关联）见 [caching-system](caching-system.md)，本文给行为口径。

| 手段 | 行为 | 注意 |
| --- | --- | --- |
| `revalidatePath('/posts')` | 使该路由的缓存条目失效 | 官方明确「失效发生在下一次请求」——不是立即再生成（eager regeneration 在 App Router 尚无通用方法） |
| `revalidateTag('posts')` | 使同标签的全部缓存失效 | fetch 级 `next: { tags: ['posts'] }` 打标；ORM/数据库取数用 `unstable_cache` 包裹打标（16 起单参废弃，见下段） |
| 调用位置 | Server Action 或 Route Handler | 典型姿势：写操作的 Server Action 末尾调用（见 [data-fetching-and-server-actions](data-fetching-and-server-actions.md)） |

**版本差异**：`revalidatePath` 语义不变；**Next 16 起 `revalidateTag` 全局要求第二个参数**（不限 cacheComponents，单参 TS 报错）——传 cacheLife profile（如 `revalidateTag('posts', 'max')`，语义从「立即失效」变为「标记过期 + stale-while-revalidate」）；新增 `updateTag(tag)`——「用户必须立刻看到自己写入的结果」（read-your-own-writes）用它在 Server Action 中让下一次请求等待新数据（仅限 Server Action 内调用，别处调用抛错）。

### 4.3 CDN 与多实例部署行为

**结论**：ISR 的性能承诺依赖缓存层的部署形态，三个生产环境要点。

| 要点 | 官方口径 |
| --- | --- |
| 观测 | 响应头 `x-nextjs-cache`：`HIT`（命中）/ `STALE`（命中旧页、后台再生中）/ `MISS`（未命中、现渲染）/ `REVALIDATED`（按需再生完成） |
| 多实例 | 默认文件系统缓存是**每实例独立**的——按需失效只影响接到调用的那个实例；跨实例协调需配置共享的自定义 cache handler（自托管细节见 [deployment-and-runtimes](deployment-and-runtimes.md)） |
| 成本与限制 | 后台再生跑在接到触发请求的实例上，按请求计费的平台算额外算力；ISR 仅支持 Node.js runtime；静态导出（static export）不支持 ISR；按需 ISR 请求不经过 Proxy（rewrite 后的路径要 revalidate 原始路径） |

**实践/追问**：`STALE` 大量出现 = 到期窗口设得太短或再生太慢；多实例下「为什么有的实例还是旧数据」= 默认 per-instance 缓存 + 失效单点——上共享 cache handler，或接受「最旧一个周期的收敛时间」。

---

## 5. 流式渲染落地：loading.js 与 Suspense

### 5.1 loading.js：隐式 Suspense 边界

**结论**：`loading.js` 是路由段的**隐式 `<Suspense>` 边界**——在文件夹里放一个 `loading.tsx`，Next.js 就自动把该段的页面内容包进 Suspense：导航立即显示 fallback，内容随流补齐后自动换入。

**包裹规则**（官方原文口径）：

| 被 `loading.js` 包裹 | 不被包裹（同一段内） |
| --- | --- |
| `page.js` | `layout.js` |
| 同段之下嵌套的 `layout.js` | `template.js` |
| `not-found.js` | `error.js` |

**机制**：边界位于**同段 `layout.js` 之内**、覆盖 page 及全部子内容。三个导航行为由官方明确：fallback 会被预取（导航即时）；导航可中断（不等内容加载完即可跳往别处）；共享 layout 在新段加载期间保持可交互。React 层的流式机制（shell 先发、边界内容以「HTML 片段 + 内联脚本」补齐、补 HTML 不依赖客户端 JS）见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 2.2。

**边界与代价**：一个关键限制——**若 layout 本身访问了未缓存或运行时数据（`cookies()`、`headers()`、未缓存 fetch），`loading.js` 不会为它显示 fallback**：旧模型下导航会阻塞到 layout 渲染完；Cache Components 下这是构建期报错，要求把动态读取显式包进 `<Suspense>`。修法是官方给的：把未缓存取数从 layout 移入 page，或在 layout 内为动态读取单独包 Suspense。

**实践/追问**：`loading.js` 适合「整段一个骨架屏」；页内多个区块想各自骨架屏、各自就绪各自显示，用手写 `<Suspense>`（5.2）。

### 5.2 shell 划分原则与慢取数下移

**结论**：流式的收益取决于 shell 里放了什么。原则一句话：**shell 必须不依赖任何慢取数**——慢的东西要么下移进 `<Suspense>` 边界（随流补齐），要么换更快的取数路径。

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';

export default function Page() {
  return (
    <section>
      <Header />                                   {/* 快，进 shell */}
      <Suspense fallback={<FeedSkeleton />}>
        <PostFeed />                               {/* 慢：随流补齐 */}
      </Suspense>
      <Suspense fallback={<WeatherSkeleton />}>
        <Weather />                                {/* 慢：随流补齐 */}
      </Suspense>
    </section>
  );
}
```

**机制**：Suspense 边界是流的调度单元——边界外先渲染先发送，边界内就绪后由 React 注入替换（React 层时序图见 React 专题 2.2）。两个边界的取数**并行**发起，各自就绪各自显示；不包 Suspense 的慢取数则会拖住 shell，把「伪流式」变成整页等待。

**边界与代价**：

- 粒度是产品决策——「用户先看到什么」决定边界切在哪（正文 vs 评论，不是按组件技术属性切）；
- 每个 fallback 都会先出现在静态产物里，取数失败时 Error Boundary 兜底；`loading.js` fallback 与页内 fallback 同时存在时，先看到段级骨架、再看到区块级骨架是正常嵌套行为。

**实践/追问**：判断 shell 好坏的方法：把最慢的取数注释掉看首屏是否变化——不变说明 shell 划分正确。`loading.js` 与手写 Suspense 的取舍见 9 的 Q3。

### 5.3 状态码、SEO 与流式的边界

**结论**：流式一旦开始，响应头已发出——状态码语义要提前知道。

| 现象 | 官方口径 |
| --- | --- |
| 流式响应以 `200` 开头 | 「流式页面响应以 200 状态码开始」——首段响应头固定整个响应的状态 |
| 流内 404/403/401 | 未开始流式时，`notFound()` 等中断仍可返回真实状态码；已经开始流式则只能流式注入 404 UI，并附 `<meta name="robots" content="noindex">` 防搜索引擎把 200 当索引目标（爬虫可能标记为 soft 404） |
| 需要「真 404」 | 把检查提前到流式开始之前；或用 Proxy 检查 slug 后 rewrite/返回 404（Proxy 要快，别取全量内容） |
| SEO | 流式是服务端渲染，不影响 SEO；对不能执行 JS 的爬虫（如 Twitterbot），`generateMetadata` 会在流式 UI 之前解析并进首段 `<head>`；其余按 UA 自动选择阻塞或流式 |
| 浏览器缓冲 | 部分浏览器对小于 1024 字节的流式响应有缓冲，实际应用不受影响 |

**版本差异**：Cache Components 下「先发壳」是默认行为——即使壳没有可见 UI 也以 200 起步，并在首段预加载 CSS/字体/图片资源；请求期检查若发生在壳发送之后，状态保持 200。

---

## 6. Cache Components：Next 16 的新模型

### 6.1 开启方式与模型定位

**结论**：Cache Components 是 Next 16（2025-10-21 GA）引入的新编程模型：**取数默认动态、缓存完全显式**（`'use cache'` 指令声明），并把 PPR（静态壳 + 动态洞）作为 App Router 的默认渲染行为。16.4 起成为官方推荐给所有应用的默认选择，create-next-app 默认开启，并将在 Next 17 成为框架默认。

```ts
// next.config.ts —— 16.0 手动开启的姿势
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,   // 16.3 引入；官方要求显式设置，未设会告警
};

export default nextConfig;
```

**版本归属**（全部经官方页面核实）：

| 版本 | 事件 |
| --- | --- |
| 16.0（2025-10-21） | `cacheComponents` 转正（官方升级指南口径：由 `experimental.dynamicIO` 演化而来，`useCache`/`ppr` 并入），一个开关统一了 `ppr`/`useCache`/`dynamicIO` 三个旧实验旗标；**开启后 `dynamic`/`dynamicParams`/`revalidate`/`fetchCache` 导出报错**；`experimental.ppr` 与 `experimental_ppr` 移除 |
| 16.3（2026-08-03） | Partial Prefetching（预取每路由的可复用 shell；预览公告 2026-06-25）；「Instant Navigations」系列；未列出参数的路由开始以 App Shell 即时服务 |
| 16.4（2026-10-06） | `ensureStatic` 引入；**create-next-app 默认开启 cacheComponents + partialPrefetching**；官方宣布 Cache Components 将在 Next 17 成为默认；React 19.3 |
| — | `runtime` 段配置不被支持（含 `runtime = 'nodejs'` 也要删）——模型要求 Node.js 运行时；导航改用 React `<Activity>` hidden 模式保留离开路由的组件状态 |

**边界与代价**：这是一个**breaking 的编程模型切换**，不是性能优化开关——16.0 官方说明它「要求 Node.js 运行时、其他服务端运行时无保证」，且「Next 16 的 PPR 行为与 15 canary 不同，正在用 15 PPR 的应用应留在原 canary」。生产采用前按 8.3 的节奏走。

### 6.2 `'use cache'`：页面/组件/函数级缓存

**结论**：`'use cache'` 把「缓存什么」变成代码里的显式声明：加在页面、组件或 async 函数上的指令，编译器**自动生成缓存键**，命中则直接复用产物，未命中则执行并写入缓存。

```tsx
// 函数级：最常用——取数函数整体进缓存
import { cacheLife, cacheTag } from 'next/cache';

async function getPosts() {
  'use cache';
  cacheLife('hours');          // 生命周期 profile（内置：'default'/'seconds'/'minutes'/'hours'/'days'/'weeks'/'max'，可在 next.config 自定义/重定义）
  cacheTag('posts');           // 失效标签，供 revalidateTag/updateTag 按需失效
  return db.query('SELECT * FROM posts');
}

export default async function Page() {
  const posts = await getPosts();
  return <List items={posts} />;
}
```

| 机制点 | 官方口径 |
| --- | --- |
| 缓存键 | 由编译器自动生成——从函数入参、闭包引用等推导，不再需要 `unstable_cache` 的手写 key-parts 数组 |
| 嵌套作用域 | 内层 `'use cache'` 可嵌套；外层未显式 `cacheLife` 时有特殊规则，官方建议外层显式设 `cacheLife('default')` 或更长 |
| 存储默认值 | **默认内存缓存：实例销毁即丢失，且限定单次部署**——与旧 fetch Data Cache「跨部署、跨 serverless 实例持久」语义不同；需要持久用 `'use cache: remote'` 或自定义 cache handler，且「即使持久存储，新部署后缓存值也会重算」 |
| 请求内共享 | `'use cache: private'`：结果跨 React cache 作用域共享但**不跨生产请求存储**（个人化数据的缓存姿势） |
| 时间语义 | `cacheLife` profile 三元组 `stale`/`revalidate`/`expire`（stale 内直接用缓存；revalidate 到期后台刷新；expire 到期彻底重算），数值见 [caching-system](caching-system.md) |

**边界与代价**：`'use cache'` 作用域内必须是**可确定性重放**的代码——不触碰 `cookies()` 等运行时 API；`setTimeout`/随机数这类非确定逻辑会破坏缓存语义。它缓存的是「执行结果」而非「HTTP 响应」，所以同一个函数可以同时服务页面渲染与 Route Handler（Route Handler 的 GET 不能直接标指令，要调用缓存 helper，见 6.7）。

### 6.3 动态 API 在新模型下的语义变化

**结论**：运行时数据（`cookies()`、`headers()`、`searchParams`、未缓存取数）没有被禁止，而是被**重新定位**——它们必须待在 `<Suspense>` 边界内成为「洞」，否则开发期直接报 Insight。

| 场景 | 旧模型行为 | Cache Components 行为 |
| --- | --- | --- |
| `cookies()`/`headers()`/`searchParams` 在 Suspense 外 | 整条路由转为动态渲染 | **`blocking-prerender-runtime` Insight**（导航无法瞬时完成的阻塞点报错）；移进 `<Suspense>` 包裹的子组件即解决 |
| 同上在 Suspense 内 | 同样转动态 | 合法：静态壳包含 fallback，运行时值随流填充（洞） |
| `force-static` 的「返回空值」 | `cookies()` 等返回空值 | 语义移除——运行时 API 永远读到**真实请求值**，想要静态就用 `use cache` + `ensureStatic`（6.5） |
| 同步 IO（`new Date()`、`Date.now()`、`Math.random()`、`crypto.randomUUID()`） | 可能造成两端不一致 | **预渲染期直接构建报错**，且 `instant = false` 不能豁免——官方修法：包 `<Suspense>` 并在调用前 `await connection()`，或移入 Client Component |
| `unstable_noStore` | 声明「不要缓存我」 | 不再需要——「不加 `use cache` 就没有缓存」；要强制请求时执行就 `connection()` + `<Suspense>` |

**机制**：`connection()` 是新模型的「动态标记」原语，三个角色：① 消除同步 IO 的构建报错；② 替代 `unstable_noStore` 声明请求时执行；③ 作为 DynamicMarker 解决 `generateMetadata` 无法包 Suspense 的问题——页面上渲染一个 `<Suspense><Connection /></Suspense>`（内部 `await connection(); return null`），静态内容照常预渲染，元数据随流补齐。

**边界与代价**：一个典型踩坑——根 layout 里用 Cookie 值驱动 `<html>` 的 `lang`/`data-theme` 属性：读取发生在根节点，没有子组件可包 Suspense，整棵子树被拖成请求绑定。官方修法是在 `<head>` 里放一段内联脚本于绘制前设置属性，保住静态壳。

### 6.4 即时导航校验：dev 期的阻塞点报错

**结论**：Cache Components 的迁移由「即时导航校验」驱动——**dev 期验证每条路由能否瞬时渲染**，把会阻塞导航的代码以 error/insight 形式报出来。这是新模型与旧模型最大的工程体验差异：问题从「上线后性能劣化」前移到「开发期当轮报错」。

| Insight 名称 | 含义 | 修法 |
| --- | --- | --- |
| `blocking-prerender-dynamic`（Cache 卡片） | 未缓存取数阻塞预渲染 | 给组件/取数加 `'use cache'` |
| `blocking-prerender-dynamic`（Stream 卡片） | 慢取数未划进流 | 包 `<Suspense>` |
| `blocking-prerender-runtime` | `cookies()`/`headers()`/`searchParams` 在 Suspense 外 | 移入边界内 |
| `blocking-prerender-client-hook` | Client Component 在 Suspense 外读 URL 数据 | 包边界 |
| `empty-generate-static-params` | `generateStaticParams` 返回空数组 | 至少返回一组参数（3.4） |

**机制**：官方给了三选一的决策框架（16.3 发布文的「Stream, Cache, or Block」）——路由里 await 了数据时：**Stream**（包 Suspense，导航瞬时、内容随流）、**Cache**（`'use cache'`，用户立刻看到上次的缓存 UI）、**Block**（接受阻塞，用 `instant = false` 显式标记该段允许阻塞）。

`instant = false` 的精确语义（官方原文口径）：「把该段标记为*允许阻塞*；它**不会强制路由动态**——真正可预渲染的路由仍然产出静态壳；也不能豁免同步 IO 的构建报错」。配套 codemod 一键给未就绪路由打标：`npx @next/codemod@canary cache-components-instant-false ./app`，逐路由修复后再移除标记。

**边界与代价**：Insight 不进 HTTP 响应——dev 期违规路由照样返回 200 与 HTML，问题只在 dev overlay/dev 日志/MCP 工具里可见。这保证了开发不被阻塞，但也意味着**必须主动看 Insight，别把「页面能跑」当成「迁移完成」**。

### 6.5 ensureStatic（16.4+）：静态产物的强制档位

**结论**：`ensureStatic` 是 16.4 新增的段配置（`'auto' | 'shell' | 'prefetch' | 'navigation' | false`，默认 `'auto'`），用来**声明「这个导航阶段必须保持静态」**，防止后续改动悄悄加入请求时渲染。它只在 cacheComponents 启用时可用（否则构建失败）。

| 档位 | 必须静态的产物 | 说明 |
| --- | --- | --- |
| `'auto'`（默认） | 无额外要求 | 等价于不导出 |
| `'shell'` | App Shell | 壳可含静态/缓存内容与 Suspense fallback；Shell 阶段不校验构建（运行时请求静态产物） |
| `'prefetch'` | App Shell + 每链接预取 | `<Link prefetch={true}>` 的预取产物也必须静态 |
| `'navigation'` | **完整服务端渲染路由**（首访与客户端导航都用静态产物） | 最严格：dev 与 build 双期完整校验 |

**与旧 `dynamic = 'force-static'` 的本质区别**（官方迁移指南口径）：`force-static` 让请求 API **返回空值**；`ensureStatic` 不改值——若请求相关的服务端工作阻碍预渲染，**直接报错**。语义从「欺骗」变成「校验」。

**`'navigation'` 的校验清单**（即便包了 Suspense 或 `instant = false` 也不豁免）：

- 未缓存数据（无 `use cache` 的 fetch/数据库调用、`connection()`）；
- 运行时数据（`cookies()`、`headers()`、服务端 `searchParams`）；
- `use cache` 作用域过期太快的（`expire` < 5 分钟、`stale` < 30 秒、或 `revalidate = 0`）；
- 把请求相关数据的 Promise 传给 Client Component（无论组件读没读）。

**组合规则**：根 layout 上的档位罩全站；子段只能设**更严**不能设更弱（违反报 `A child segment cannot override a parent segment with a less-constrained ensureStatic`）；并行路由槽位必须一致。`false` 表示本段不参与静态化，且会**拒绝**别的段把档位强加到这条路由。

**实践/追问**：`ensureStatic` 解决的是「静态产物会退化」的工程问题——今天静态的导航页，三个月后某人加了一行 `cookies()` 就静默变动态；`'navigation'` 把这种退化变成构建失败。

### 6.6 ISR 在新模型下的形态：App Shell + 参数级预渲染

**结论**：Cache Components 把 ISR 从「整页粒度」改成「壳 + 参数粒度」：构建期产出两部分——**App Shell**（不依赖 URL 的可复用部分）与**参数级预渲染**（`generateStaticParams` 列出的 URL 的完整产物）；未列出参数的访问先拿到 Shell，后台用已知参数升级为完整页并存入 ISR 缓存，后续访问直接命中升级结果。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant N as Next.js
    Note over N: 构建期：产出 App Shell +<br/>已列参数的完整预渲染页
    B->>N: 首次访问 /tops/overshirt（参数未列出）
    N->>B: App Shell 即时返回<br/>（category 已渲染，product 位置是 fallback）
    N->>N: 后台以已知参数升级：渲染完整页入 ISR 缓存
    Note over B: 内容随流补齐
    B->>N: 再次访问 /tops/overshirt
    N->>B: 命中升级结果，跳过 Shell
```

**机制**（官方口径）：升级过程「把静态边界沿组件树尽量下推」——若全部取数已缓存且参数已解析，升级出**完全静态页**；若仍有运行时读取（在 Suspense 内），升级出**带 fallback 的缓存页**，未缓存部分请求时随流填充。`<Link prefetch={true}>` 会在链接进入视口时就启动后台升级，点击时落在升级结果上。

**与 Pages Router 的映射**（官方对照表）：

| Pages Router | Cache Components 等价物 |
| --- | --- |
| `getStaticPaths` 的 `fallback: true` | Cache Components + Partial Prefetching：先见 fallback，完成后存缓存 |
| `fallback: 'blocking'` | 无 Partial Prefetching：在 Suspense 外 await `params`，首个请求等完整渲染后再缓存 |
| `getStaticProps` + `revalidate` | `'use cache'` + `cacheLife` |
| `router.isFallback` | 不再需要——预渲染天然产出带 fallback 的壳 |

**边界与代价**：壳的未知参数只能出现在**末段**（URL 不可能有中间未知段，所以不存在 `/[category]/tee` 这样的壳）；不是每条路由都值得预渲染——官方明确「每预渲染一页都增加构建工作量与部署存储，很多路由在你的下次部署前可能永远不会被访问」；想退回「阻塞式首访」用 `ensureStatic = 'navigation'`。

### 6.7 新旧模型的缓存 API 对照

**结论**：新模型不是增删几个 API，而是把「路由级配置 + fetch 级选项」两个体系合并为「作用域级指令」一个体系。迁移映射全部来自官方迁移指南：

| 旧模型 | Cache Components | 关键差异 |
| --- | --- | --- |
| `export const dynamic = 'force-dynamic'` | **删除**（未缓存数据与运行时 API 本来就每请求执行） | 新模型动态是默认值，无需声明 |
| `export const dynamic = 'force-static'` | 删除 + `'use cache'` + `cacheLife('max')`；要强制校验再加 `ensureStatic` | 运行时 API 不再返回空值，读到的是真实值 |
| `export const dynamic = 'error'` | 删除；fetch 不再继承该缓存默认，取数改 `use cache` | 校验诉求改用 `ensureStatic` 表达 |
| `export const revalidate = 3600` | 取数/UI 包 `'use cache'` + `cacheLife('hours')` | 内置 profile：`'default'/'seconds'/'minutes'/'hours'/'days'/'weeks'/'max'` |
| `export const revalidate = 0` | 删除（数据留在 `use cache` 作用域外即每请求执行） | — |
| `export const fetchCache = ...` | 删除，缓存决策下沉到数据源 | `default-cache`/`only-cache`/`force-cache` → 包 `use cache`；`*-no-store` → 留在作用域外 |
| `fetch(url, { cache: 'force-cache', next: { revalidate: 3600, tags: ['data'] } })` | 函数加 `'use cache'` + `cacheLife` + `cacheTag` | `fetch` 的 `cache`/`next` 选项整体移交 |
| `revalidateTag('posts')` | `revalidateTag('posts', 'max')`（**profile 必填**） | 语义为 stale-while-revalidate；`updateTag` 负责 read-your-own-writes |
| `unstable_cache(fn, keys, opts)` | 可留用（跨部署持久）；迁移后 key 自动推导 | `'use cache'` 默认内存存储、限定单次部署 |
| `unstable_noStore` | 删除 | 用 `connection()` + `<Suspense>` |

**GET Route Handler 的姿势**：指令不能直接标在 `GET` 导出上，要调用缓存 helper：

```ts
// app/api/products/route.ts
export async function GET() {
  const products = await getProducts();
  return Response.json(products);
}

async function getProducts() {
  'use cache';
  cacheLife('hours');
  return db.query('SELECT * FROM products');
}
```

**边界与代价**：`generateMetadata`/`generateViewport` 受同套规则约束——依赖外部数据就 `'use cache'`；依赖运行时数据会报错（要显式选择：DynamicMarker 模式让元数据随流）。新模型下 GET Handler 与页面遵循同一预渲染模型——「不碰未缓存/运行时数据即可预渲染」。

---

## 7. PPR：静态壳与动态洞

### 7.1 机制：prerender 产出壳，resume 填洞

**结论**：Partial Pre-rendering 的本质是**把「静态 or 动态」的二选一拆成「壳 + 洞」**：静态壳在预渲染期产出（HTML 直出、CDN 可直接服务、不回源），动态洞在请求时填充。React 层由 19.2（2025-10-01）的 `prerender`/`resume` API 承载，机制细节（postponed 状态、resume 只渲染缺口）见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 1.1/2.2，本文不重复。

**Next.js 层的落点**：

| 问题 | 答案 |
| --- | --- |
| 壳是什么 | 「初始页面加载的 HTML + 客户端导航用的序列化 RSC Payload」——两种消费场景共用一份壳 |
| 洞怎么声明 | `<Suspense>` 边界内的运行时数据/未缓存取数——边界 fallback 进壳，内容请求时随流填充 |
| 壳怎么服务 | 官方口径「每个静态壳都可以直接从 CDN 服务，不经过上游服务器」 |
| 与 Cache Components 的关系 | **PPR 是 cacheComponents 启用后的默认渲染行为**（官方原文），不再是需要单独开启的实验特性 |

**边界与代价**：壳与洞的划分由渲染推进自动决定——推进到运行时数据点即截断为洞；所以「洞的粒度 = Suspense 边界粒度」，划分原则与 5.2 完全一致。壳也占构建产物与部署存储（6.6 的「不是每条路由都值得预渲染」同样适用）。

### 7.2 版本归属：从 2023 实验特性到 16 的默认行为

| 时间 | 事件 |
| --- | --- |
| 2023 | PPR 首次引入（Next.js 博客口径「first introduced in 2023」），长期以 `experimental.ppr` + `experimental_ppr` 段配置存在于 15 的 canary |
| 2025-10-01 | React 19.2 发布面向框架的 `prerender`/`resume` API |
| 2025-10-21（Next 16 GA） | `experimental.ppr` 与 `experimental_ppr` **移除**，PPR 并入 Cache Components 成为默认行为；官方提示「16 的 PPR 与 15 canary 行为不同，现用 15 PPR 者应留在原 canary」 |

**实践/追问**：面试常问「PPR 和 Cache Components 什么关系」——**PPR 是渲染行为（壳 + 洞），Cache Components 是编程模型（`'use cache'` + 即时导航校验 + PPR 默认化）**；16 起 PPR 不再独立存在，讨论它就是在讨论 Cache Components 的渲染结果。

### 7.3 完整时序

```mermaid
sequenceDiagram
    participant CDN as CDN
    participant B as 浏览器
    participant N as Next.js 服务器
    Note over N: 构建期：prerender 推进到运行时数据点<br/>产出静态壳（含各洞的 Suspense fallback）
    B->>CDN: GET /dashboard
    CDN->>B: 静态壳（含 CSS/字体/图片 preload）
    Note over B: 立即绘制静态骨架；个性化区块显示 fallback
    B->>N: 洞的填充请求（RSC Payload / 流）
    N->>N: resume：只渲染洞（运行时数据 + 边界内内容）
    N->>B: 流式补齐各洞
    Note over B: fallback 换成真实内容；client 组件水合
```

**边界与代价**：与「整页流式 SSR」的区别在**壳的来源**——流式 SSR 的 shell 是每请求渲染的，PPR 的壳是预渲染产物直接从 CDN 服务，TTFB 不再依赖服务器计算；与「整页静态」的区别在洞——个性化内容不用为快而牺牲。

---

## 8. 选型矩阵与迁移

### 8.1 决策表：什么内容用什么模式

**结论**：选型先回答一个问题——「这段 UI 的内容在什么时刻确定」。答案决定模式，再按新鲜度要求加失效策略。

| 内容何时确定 | 模式 | 失效策略 |
| --- | --- | --- |
| 构建期就确定（文档、营销文案） | 静态 | 部署即更新；需要热更就加按需失效 |
| 数据源变化、可容忍分钟级滞后（列表、详情页） | ISR / `use cache` + `cacheLife` | 时间 profile；写操作后 `revalidateTag` 消除窗口 |
| 用户写入后必须立刻可见 | 缓存 + 按需失效 | 新模型用 `updateTag`（read-your-own-writes）；旧模型 Server Action 里 `revalidateTag` |
| 每个用户都不同、且在页面骨架上（登录态头部） | PPR 的洞（Suspense 内运行时 API） | 无需失效——每请求填充 |
| 强实时（搜索结果、监控大屏） | 动态渲染 + 流式 | 不缓存；用 Suspense 保住 shell |
| 客户端交互期数据（分页、轮询） | 不属于服务端渲染策略 | TanStack Query 等客户端缓存（见 [data-fetching-and-server-actions](data-fetching-and-server-actions.md)） |

**边界与代价**：同一条路由可以混合多档——壳静态、正文 ISR、头部动态洞。这正是新模型的核心卖点：**选型从「页面级」下沉到「边界级」**。

### 8.2 从段配置迁到 use cache：策略与坑

**结论**：迁移的映射关系见 6.7 的对照表；真正的难点不是映射而是三个坑——**静默回退、存储语义变化、校验前移**。

| 坑 | 表现 | 防线 |
| --- | --- | --- |
| 静默回退 | 依赖旧默认缓存的页面开启后变成每请求真实取数——不报错，流量与延迟成本悄悄上涨 | 官方迁移路径第一步就是「替换段配置 + 保留既有 `fetch`/`unstable_cache` 缓存（继续生效）」；对原本靠 `force-static` 固化的取数，显式补 `'use cache'` |
| 存储语义变化 | `use cache` 默认**内存存储、限定单次部署**——serverless 实例销毁即丢，而旧 fetch Data Cache 跨部署跨实例持久 | 高频/重算成本高的数据用 `'use cache: remote'` 或自定义 cache handler；并接受「新部署后缓存重算」 |
| 校验前移 | 同步 IO（`new Date()` 等）从「水合不一致隐患」升级为**构建报错**；`instant = false` 不能豁免 | 迁移清单里单独一步「Fix synchronous IO. It can't be deferred」（官方原文）：包 Suspense + `connection()`，或移入 Client Component |

**其他易漏点**：`runtime` 导出必须删除（含 `'nodejs'`）；`generateStaticParams` 空清单从合法变报错（3.4）；`useSearchParams` **永远**需要 Suspense 边界（否则构建失败）；导航行为变化——离开的路由不再卸载而是 `<Activity>` hidden 保留状态，依赖「返回时重置表单/弹层」的代码要显式重置。

### 8.3 迁移步骤（官方节奏）

1. **先升 Next 16**（Cache Components 要求 16 起）；
2. 开启 `cacheComponents: true`（16.4 前手动开启；16.4 起 create-next-app 默认），显式设置 `partialPrefetching`；
3. **替换全部段配置导出**（`dynamic`/`revalidate`/`fetchCache`——留着就是报错）；仍可瞬时渲染的路由无需任何工作；
4. 未就绪的路由用 codemod 一键 `instant = false` 退出校验，**一个特性一个 PR** 地逐路由修复；
5. 每条路由：移除 `instant = false` → 按 dev 期 Insight 修复（`use cache` 或 `<Suspense>`）→ 用构建产物核对壳的产出；
6. 全部路由完成后移除 `instant = false` 标记。

官方同时提供 agent 化工具（adoption skill 与 `next upgrade --agent`），增量迁移与直接迁移两条路线可选——这本身就是「校验驱动迁移」设计的佐证：错误信息足够定位，迁移可以完全由 Insight 驱动。

---

## 9. 高频追问集

**Q1：`force-dynamic` 和「每请求 SSR」有什么区别？**
期望答案：`force-dynamic` 是上一代模型的段配置，作用是「把路由从预渲染优化中排除 + 强制所有 fetch 不缓存」——它等价于每个 fetch 设 `no-store` + `fetchCache = 'force-no-store'`，是一种**显式声明**；「每请求 SSR」是渲染事实。Cache Components 下没有这个配置：动态本来就是默认值，未缓存数据与运行时 API 天然每请求执行，静态/缓存的部分照常预渲染——所以新模型的答案是「删掉这个配置，什么都不用写」。

**Q2：ISR 页面到期后的首次访问，拿到的是旧页还是新页？**
期望答案：旧页。stale-while-revalidate 语义——旧页立即返回保证响应速度，新版本在后台生成，生成成功后替换缓存，之后的请求才拿新页。构建后首次访问拿到的是构建期版本。再生失败时继续服务最后成功的版本并在下一请求重试，不会出现空白页。加分点：`x-nextjs-cache: STALE` 头可观测这个状态；想消除窗口用 `updateTag`/`revalidateTag` 按需失效。

**Q3：有了 `loading.js` 还需要手写 `<Suspense>` 吗？**
期望答案：需要。`loading.js` 只在**段边界**建一个边界——包裹该段 page 与子内容，粒度是整页；页内多个慢取数想并行流出（正文、评论各自骨架各自就绪）必须手写 `<Suspense>`。两个高频坑：`loading.js` 不包裹同段 `layout.js`/`template.js`/`error.js`；layout 自身访问未缓存/运行时数据时 `loading.js` 的 fallback 不会出现（Cache Components 下直接构建报错）。Cache Components 下两者的差异还体现在壳的产出：边界内的洞有 fallback 进壳。

**Q4：cacheComponents 模型下，「延迟几秒再显示动态内容」怎么写？**
期望答案：先识别需求属于哪一类——①**延后补齐**（先壳后内容）：不需要任何延迟技巧，把读 `cookies()`/慢取数的组件放进 `<Suspense>`，它天然成为洞、随流填充；旧社区流传的「用 setTimeout 推迟动态 API 读取以保住 shell」的 hack 在新模型里既不必要也不可靠，显式原语是边界 + `connection()`。②**时间性新鲜度**（内容隔一段时间才更新）：用 `cacheLife` 的 `stale`/`revalidate` 表达，不是在前端定时。③**客户端定时刷新**：`router.refresh()` 或到期的 `revalidateTag`。注意 `setTimeout` 这类非确定逻辑进 `'use cache'` 作用域会破坏缓存语义。

**Q5：PPR 和 Cache Components 是什么关系？**
期望答案：PPR 是**渲染行为**（静态壳 + 动态洞，React 19.2 `prerender`/`resume` API 承载），Cache Components 是**编程模型**（`'use cache'` 显式缓存 + 即时导航校验 + 运行时 API 语义重定义）。16 起后者把前者作为默认渲染行为——`experimental.ppr`/`experimental_ppr` 已移除，PPR 不再是独立开关。讨论「怎么开 PPR」的正确答案就是「开 `cacheComponents`」。

**Q6：`'use cache'` 默认存在哪里？和 fetch Data Cache 什么区别？**
期望答案：默认**内存缓存，限定单次部署、实例销毁即丢**；fetch Data Cache（旧模型）跨部署、跨 serverless 实例持久。要持久用 `'use cache: remote'` 或自定义 cache handler，且即使持久存储，新部署后也会重算。加分点：`'use cache: private'` 用于个人化数据——跨 React cache 作用域共享但不跨生产请求存储；缓存键由编译器自动生成，不再需要手写 key-parts。

**Q7：cacheComponents 开启后，原来 `dynamic = 'force-static'` 的页面会怎样？**
期望答案：先构建报错——段配置导出在 v16.0.0 被移除。迁移后注意两点行为差异：①运行时 API 不再返回空值，读到的是真实请求值——原来靠空值「侥幸静态」的页面（如 Cookie 驱动的头部）要么删掉动态依赖，要么把读取移进 Suspense 接受洞；②fetch 不再继承 `force-static` 的缓存默认，取数要显式 `'use cache'`，否则静默回退为每请求执行。要保住「必须静态」的工程约束，用 `ensureStatic`（16.4+）替代——它不欺骗值，只做校验报错。

**Q8：Next 16 为什么要移除段配置体系？**
期望答案：三层原因——①语义混乱：`fetchCache` 七值三档优先级、`force-static` 让 API 返回空值这类规则复杂到官方自标 advanced，认知成本高；②粒度错位：段配置作用于整段，「页面里只有一块个性化」被迫整页动态，PPR 需要的是边界粒度；③默认值不可持续：Next 15 把 fetch 默认改 no-store 后，段配置的「默认缓存」假设已经塌了。新模型把决策下沉到代码位置本身（指令加在哪，缓存就在哪），默认动态 + dev 校验把「静默回退」变成「当轮报错」。

**Q9：`revalidatePath` 和 `router.refresh()` 有什么区别？**
期望答案：`revalidatePath` 是服务端缓存失效（清缓存，下一次请求触发再生成）；`router.refresh()` 只重渲染当前路由段、**不清**服务端缓存。要「写完立刻见新数据」且数据在缓存里，用前者（新模型配 `updateTag`）；要「客户端重新拉一遍服务端渲染」用后者。完整对照见 [caching-system](caching-system.md)。

**Q10：多实例部署下，按需失效为什么有的实例还是旧数据？**
期望答案：ISR 默认文件系统缓存是每实例独立的，`revalidatePath`/`revalidateTag` 只失效接到调用那个实例的缓存。解法是配置共享的自定义 cache handler 协调跨实例；或接受「最旧一个 revalidate 周期的收敛时间」。加分点：后台再生跑在接到触发请求的实例上，按请求计费平台算额外算力；自托管缓存架构见 [deployment-and-runtimes](deployment-and-runtimes.md)。

---

## 10. 参考资料

**Next.js 官方发布文**

- Next.js 16 发布公告（2025-10-21；Cache Components、Turbopack 默认、段配置与 PPR 旗标移除）：<https://nextjs.org/blog/next-16>
- Next.js 16.4（2026-10-06；ensureStatic、create-next-app 默认开启、Cache Components 将在 17 默认化）：<https://nextjs.org/blog/next-16-4>
- Next.js 16.3: Instant Navigations（2026-08-03 随 16.3 发布；预览公告 2026-06-25；Partial Prefetching、Stream/Cache/Block、即时导航校验）：<https://nextjs.org/blog/next-16-3>

**Next.js 官方文档**

- cacheComponents 配置参考（PPR 默认化、Node.js runtime 要求、Activity 导航）：<https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents>
- Migrating to Cache Components（段配置迁移映射、`instant = false`、`ensureStatic`、同步 IO）：<https://nextjs.org/docs/app/guides/migrating-to-cache-components>
- Route Segment Config 参考（v16.0.0 移除清单、`ensureStatic` 档位）：<https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config> 与 <https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/ensureStatic>
- Caching and Revalidating (Previous Model)（`dynamic`/`fetchCache`/`revalidate` 旧模型语义与优先级）：<https://nextjs.org/docs/app/guides/caching-without-cache-components>
- ISR 指南（旧模型；stale-while-revalidate 时序、按需失效、`x-nextjs-cache`、多实例 caveat）：<https://nextjs.org/docs/app/guides/incremental-static-regeneration>；Cache Components 版：<https://nextjs.org/docs/app/guides/incremental-static-regeneration-cache-components>
- generateStaticParams 参考（嵌套生成规则、Cache Components 变化）：<https://nextjs.org/docs/app/api-reference/functions/generate-static-params>
- loading.js 参考（隐式 Suspense 包裹规则、流式状态码）：<https://nextjs.org/docs/app/api-reference/file-conventions/loading>
- Caching 入门（Cache Components 视角的预渲染与壳）：<https://nextjs.org/docs/app/getting-started/caching>
- 升级到版本 16（`experimental.dynamicIO`/`useCache`/`ppr` 迁移）：<https://nextjs.org/docs/app/guides/upgrading/version-16>

**React 侧交叉参考**

- React 19.2 发布公告（2025-10-01；PPR 的 `prerender`/`resume` API）：见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 参考资料节

**兄弟专题**：[Next.js 常见面试题总结](summary.md)、[App Router 与导航](app-router-and-navigation.md)、[缓存系统](caching-system.md)、[数据获取与 Server Actions](data-fetching-and-server-actions.md)、[Server/Client 边界](server-client-boundary.md)、[部署与运行时](deployment-and-runtimes.md)、[SSR 与 Server Components（React）](../react/ssr-and-server-components.md)

---

## 附：一页速记

**判定层（上一代模型）**

1. 判定逻辑一句话：预渲染期能算出全部输出就静态；任何一个值要等请求才知道，从那个值开始动态。
2. 触发动态：`cookies()`/`headers()`/`draftMode()`/`searchParams`、未缓存取数、`revalidate = 0`；位置敏感——Request-time API 之前的可缓存 fetch 仍进构建产物。
3. `dynamic` 四值：`auto` 判定、`force-dynamic` 全 no-store、`error` 碰动态即报错、`force-static` 让请求 API **返回空值**（最大陷阱）。
4. `revalidate`：fetch 级覆盖段默认；整条路由取最低值；值必须静态可分析（`600` 合法、`60*10` 不合法）。
5. `fetchCache` 三档：`default-*` 供默认、`force-*` 强制覆盖、`only-*` 冲突报错；`force-cache` 压过 `only-cache`。

**generateStaticParams 与 ISR**

6. 构建期生成参数清单；`dynamicParams = true`（默认）清单外首访按需生成、`false` 404；嵌套生成是「子函数按父的每组参数执行」，笛卡尔积不是数组拼接。
7. ISR = SSG + 后台再生：到期后**第一个请求拿旧页**，同时后台再生；失败继续服务旧值并重试。
8. 按需失效：`revalidatePath` 失效后等下一请求再生成；`revalidateTag` 按标签精准失效；多实例要共享 cache handler。
9. `x-nextjs-cache`：HIT / STALE / MISS / REVALIDATED。

**流式层**

10. `loading.js` = 段级隐式 Suspense：包 page/嵌套 layout/not-found，**不包**同段 layout/template/error；layout 有未缓存数据时 fallback 不出现。
11. shell 划分原则：shell 不依赖任何慢取数；慢取数下移进 `<Suspense>`，边界粒度 = 用户先看到什么。
12. 流式响应 200 起步；流内 404 带 noindex；真状态码要在流式开始前给出。

**Cache Components 层（Next 16，16.4 起默认）**

13. `cacheComponents: true` + `partialPrefetching: true`：默认动态、缓存显式；16.4 起 create-next-app 默认开启，Next 17 框架默认。
14. `'use cache'` 三级（页面/组件/函数），编译器自动缓存键；`cacheLife` 内置 `default/seconds/minutes/hours/days/weeks/max`；`cacheTag` 供按需失效。
15. 存储：默认**内存、限定单次部署**；持久用 `'use cache: remote'`/cache handler；个人化数据用 `'use cache: private'`。
16. 运行时 API 语义：进 `<Suspense>` 是洞（合法）、在外面报 `blocking-prerender-*` Insight；同步 IO（`new Date()`/`Math.random()`）构建报错且 `instant = false` 不豁免；`connection()` 是动态标记原语。
17. `ensureStatic`（16.4+）：`shell`/`prefetch`/`navigation` 三档强制静态，与 `force-static` 的区别是**报错而不是返回空值**；子段只能更严不能更弱。
18. 新 ISR：App Shell + 参数级预渲染；未列出参数壳先行 + 后台升级入缓存；16.3 起壳即时服务。

**PPR 与迁移**

19. PPR = 静态壳（构建期产出、CDN 直出）+ 动态洞（请求时 resume 填充）；React 19.2 `prerender`/`resume` 承载；16 起并入 cacheComponents 为默认行为。
20. 迁移三坑：静默回退（旧默认缓存变每请求取数）、存储语义（`use cache` 默认不跨部署）、校验前移（同步 IO 变构建错误）。
21. 迁移步骤：升 16 → 开旗标 → 替换段配置 → codemod `instant = false` → 逐路由按 Insight 修复 → 移除标记。

**一句话**

> 渲染策略的所有面试题最终指向同一个判断——「这段内容的 HTML 什么时候确定、过期了怎么办」：旧模型用段配置在页面粒度上回答，答案藏在判定规则与优先级表里；Cache Components 把问题下沉到边界粒度，答案是三个动词——**cache（`'use cache'`）、stream（`<Suspense>`）、block（`instant = false` 或 `ensureStatic`）**。
