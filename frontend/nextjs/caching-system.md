# 缓存体系全景：四层缓存、use cache 与演进

> 一句话概括：Next.js 的缓存从来不是一个缓存，而是发生在四个位置的组合——请求内的 fetch 去重（Request Memoization）、跨请求的数据缓存（Data Cache）、构建期的路由静态化（Full Route Cache）、客户端导航的 RSC Payload 内存缓存（Client Router Cache）；Next 15 把默认值全部改向「不缓存」，Next 16 又用 `cacheComponents` 把「缓存什么」变成显式声明（`use cache`）。面试真正考的是：每一层的键是什么、活多久、谁能让它失效——以及答不出「revalidateTag 为什么没生效」时的失分点。

预计阅读时间：大约 70 分钟

所属主题：[Next.js 常见面试题总结](summary.md)

本文以 Next.js 16（2025-10-21 GA，Active LTS 线 16.4.x，App Router 搭载 React 19.2）为基线，版本归属单独标注：Client Router Cache 与 `staleTimes`（14.2 引入 experimental）、Next 15 缓存默认值破坏性变更（2024-10）、`use cache` 实验引入（15.0）、`use cache`/`cacheLife`/`cacheTag` 转正与 `cacheComponents`（16.0）、失效 API 新签名（16）、缓存安全事件（2026-11-03，修复于 16.4.5 / 15.5.29）。一个必须先建立的口径：**官方文档现在把缓存分成两个模型**——「旧模型」（Previous Model，Next 15 默认、16 未开启 flag 时仍适用）与「Cache Components 模型」（`cacheComponents: true`，16 起 opt-in，新项目 `create-next-app` 默认开启）；「四层缓存」是旧模型沉淀下来的通行心智模型，Cache Components 模型下官方改用「三个存储位置」的口径（见 1.4）。两条线并行讲清，是本文的组织方式。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开；缓存语义总览（fetch memoization、版本演进、revalidate 手段）的速查表见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 6.1~6.3 节，本文是该主题的完整深挖版，不重复其整表。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2、3.1、5.1~5.2、6.2、12 | 四层各是什么、fetch 为什么不再缓存、导航后为什么是旧数据 |
| 中级（1~3 年） | 全部，重点 1.3、4.2、6.3、7.1~7.2、9.1~9.3 | 失效 API 矩阵、use cache 的键、三件破坏性变更的迁移风险 |
| 高级（3 年+） | 7.3~7.6、8、9.4~9.6、10、11 | 序列化边界、cacheLife 三元组与预渲染阈值、嵌套缓存、缓存键安全 |
| 选型/架构 | 1.4、6、7.5、10.3、11.3 | 两个模型怎么选、跨部署持久性、CDN 分层、安全升级策略 |

目录：

1. 全景：四层缓存与失效矩阵
2. Request Memoization：请求内去重
3. Data Cache：跨请求的数据缓存
4. Full Route Cache：路由静态化与预渲染
5. Client Router Cache：客户端导航缓存
6. 版本演进主线：13 → 14 → 15 → 16
7. `'use cache'` 深挖
8. `cacheLife`：stale / revalidate / expire 三元组
9. 失效 API 全对比
10. 安全：缓存键设计纪律与 2026-11 事件
11. 排查实践
12. 高频追问集
13. 参考资料
附：一页速记

---

## 1. 全景：四层缓存与失效矩阵

### 1.1 四层缓存全景图

**结论**：一次服务端请求从外到内会穿过「路由静态化 → fetch 去重 → 数据缓存」三层，客户端导航再多一层「路由器缓存」；四层各自的键、生命周期、失效方式完全独立——把它们当成「一个缓存」来回答问题是本考点最大的失分来源。

```mermaid
flowchart TB
    U["用户请求 / 客户端导航"] --> CRC["第 4 层 Client Router Cache<br/>浏览器内存中的 RSC Payload<br/>page 段 staleTime 0（15 起）<br/>layout 段持续缓存"]
    CRC -->|"命中：不发生网络请求"| U
    CRC -->|"未命中/过期：向服务器请求 Payload"| FRC
    FRC["第 3 层 Full Route Cache<br/>构建期静态化的 HTML + RSC Payload<br/>ISR 按 revalidate 周期再生"]
    FRC -->|"静态路由命中"| U
    FRC -->|"未命中或再生：执行服务端渲染"| RENDER["服务端渲染组件树"]
    RENDER --> RM["第 1 层 Request Memoization<br/>同一渲染 pass 内相同 GET fetch 去重<br/>（React 层机制，与缓存策略无关）"]
    RM -->|"第一次出现：真正发出请求"| DC
    RM -->|"重复出现：直接复用（不跨请求、不经过 Data Cache）"| U
    DC["第 2 层 Data Cache<br/>fetch 结果跨请求持久缓存<br/>force-cache / revalidate / tags"]
    DC -->|"命中"| RENDER
    DC -->|"未命中：请求上游"| UP["上游 API / 数据库"]
    UP --> DC
```

编号顺序（1~4）沿用官方文档的经典排序：Request Memoization、Data Cache、Full Route Cache、Client Router Cache。注意一个容易混淆的层次关系：**第 1 层不是可选缓存，而是 React 层的渲染去重**——只要在组件树里发起相同 GET fetch 就会发生，与「你想不想缓存」无关（见第 2 章）。

### 1.2 四层速查表：键、生命周期、失效

| 维度 | ① Request Memoization | ② Data Cache | ③ Full Route Cache | ④ Client Router Cache |
| --- | --- | --- | --- | --- |
| 缓存什么 | 单次渲染内相同 GET fetch 的响应 | fetch 响应（跨请求） | 路由的 HTML + RSC Payload | 客户端导航用的 RSC Payload |
| 存储位置 | 请求内存（React 层） | 服务器持久存储（serverless 为跨实例存储） | 服务器磁盘/平台存储 | 浏览器内存 |
| 键 | 序列化的 URL + fetch options | 序列化的 URL + fetch options | 路由路径（含动态段取值） | 路由段 / URL |
| 生命周期 | 一次渲染 pass，请求结束即消失 | 由 `cache`/`revalidate`/`tags` 决定 | 构建期生成，ISR 周期再生 | `staleTimes` 决定（见第 5 章） |
| Next 15+ 默认 | 始终开启（去重行为，非持久缓存） | **不缓存**（需 `force-cache` 显式开启） | 无动态 API 的路由默认静态化 | page 段 `0`、layout 段缓存 |
| 失效方式 | 无需失效（天然短命） | `next.revalidate`、`revalidateTag`、`revalidatePath`、重新部署 | 段配置 `revalidate`、`revalidatePath`/`revalidateTag`、重新部署 | 自身过期淘汰、`updateTag`/`refresh` 清除（见 1.3 矩阵） |

**边界与代价**：表中「Next 15+ 默认」一列是版本演进的果（第 6 章是因）；「失效方式」一列的详细矩阵在 1.3——这也是高频考点最密集的一格。

### 1.3 失效 API × 缓存层作用矩阵（高频考点）

**结论**：`revalidateTag` / `updateTag` / `revalidatePath` / `refresh` / `router.refresh()` 五个 API 的作用范围各不相同——**谁能清到客户端缓存、谁只动服务端、谁是「立即过期」谁是「先旧后新」**，构成了 Next.js 面试最常出现的一张对比表。以下矩阵全部按 Next 16 官方文档核实。

| API（16 签名） | 允许的调用位置 | 服务端数据缓存（Data Cache / `use cache` 条目） | 客户端缓存（预取 + 前进/后退 + 当前路由） | 语义 |
| --- | --- | --- | --- | --- |
| `revalidateTag(tag, 'max')` | Server Action、Route Handler | 该 tag 的条目**标记 stale**，下次访问触发后台再生 | **不清除**（非零 expire 不触发客户端效果） | stale-while-revalidate（推荐默认） |
| `revalidateTag(tag, { expire: 0 })` | 同上 | **立即过期**，下一个请求阻塞等新数据 | Server Action 中触发与 `updateTag` 相同的客户端清除 | 立即失效（webhook 场景替代 `updateTag`） |
| `revalidateTag(tag)`（单参，**16 起废弃**） | 同上 | 行为等同 `{ expire: 0 }` | 同上 | 迁移到两参或 `updateTag` |
| `updateTag(tag)` | **仅 Server Action**（别处调用抛错） | **立即过期**（read-your-writes） | **重渲染当前路由 + 清除所有预取路由 + 前进/后退缓存数据**（不区分是否使用该 tag） | 用户必须立刻看到自己的写入 |
| `revalidatePath(path[, type])` | Server Action、Route Handler | 该路径的全部缓存数据失效 | Server Action：立即更新当前 UI；`('/', 'layout')` 清整个 Client Cache；另有临时行为（见下） | 按路径失效 |
| `refresh()` | **仅 Server Action** | **不失效**服务端缓存数据，只重跑当前路由的动态工作 | **只清除前进/后退保留的页面**，保留其他预取路由 | 刷新当前路由的未缓存数据 |
| `router.refresh()` | 客户端组件 | **不失效**服务端缓存数据 | 重取当前路由的 RSC Payload 并重渲染（保留客户端状态） | 客户端发起的刷新 |

`revalidatePath` 的三个细节坑：

1. **临时行为**：在 Server Function 中调用时，当前**会导致所有此前访问过的页面在再次导航时刷新**——官方注明这是临时行为，未来将改为仅作用于特定路径；
2. **rewrites 必须传目标路径**：`/blog` → `/news` 的 rewrite 要写 `revalidatePath('/news')`，因为缓存条目按**渲染它的路由文件**打标，写 source 路径不会命中；
3. **type 参数**：`path` 含动态段（如 `/blog/[slug]`）时 `type`（`'page'` | `'layout'`）必填；`'page'` 只失效匹配的 page 本身，`'layout'` 连同其下所有嵌套页面一起失效。

**边界与代价**：官方最佳实践是**优先 tag 式失效**（`revalidateTag`/`updateTag`）——tag 精确命中服务端缓存数据，避免过度失效；`revalidatePath` 的客户端失效范围更广。「全部失效手段」还包括时间维度的 `next.revalidate`（旧模型）与 `cacheLife`（新模型，见第 8 章），以及最粗暴的两把刷子：重新部署（`use cache` 条目因键含 build id 全部失效）与开发模式（页面始终按需渲染、从不缓存）。

**实践/追问**：`revalidateTag('max')` 之后客户端**不会**被清——这就是「管理端改了数据、用户端导航还是旧内容」的最常见根因之一，见 12 节 Q2。

### 1.4 Next 16 的新口径：三个存储位置

**结论**：开启 `cacheComponents` 后，官方文档不再按「四层」组织，而是按**缓存产物存在哪**分三处描述——这不是推翻四层模型，而是换了一幅地图：Request Memoization 属于渲染期行为（不在存储之列），Data Cache 与 `use cache` 条目合并进「共享存储」，Full Route Cache 演化为「预渲染产物 + App Shell」。

| 存储位置 | 存什么 | 特点 |
| --- | --- | --- |
| Prerendered output | 预渲染的 HTML + RSC Payload（静态壳） | 自托管存磁盘、托管平台存 CDN 后的持久存储；访问拿 HTML、客户端导航拿 Payload |
| Shared store | `use cache` 条目 | **默认每实例内存**（serverless 上随实例销毁）；`'use cache: remote'` 提升为跨实例持久 |
| Browser | 随导航/预取下发的 Payload | 浏览器按 `cacheLife` 的 `stale` 窗口保鲜；`'use cache: private'` 的结果**只**在这一层 |

所有存储都被限定在**单次部署**内：新部署重新构建预渲染、`use cache` 条目不迁移（键含 build id，见 7.2）。

---

## 2. Request Memoization：请求内去重

### 2.1 结论与机制

**结论**：同一次服务端渲染的组件树内，相同 URL + options 的 `fetch` 会被 React 去重——layout、page、兄弟组件、`generateMetadata` 各自调用同一接口，实际只发出一次请求。它是 React 层的渲染优化，**解决的是「一次渲染内的重复劳动」，不是缓存**。

**机制**（官方口径要点）：

- 只对 **GET** 请求生效；POST 等其他方法不去重（语义上也不该去重——写操作重复执行是事故）；
- 生命周期是「一次请求的组件树渲染期间」：渲染 pass 内首次 fetch 发出真实请求并记下结果，同 pass 内重复调用直接复用；**不跨请求共享**，请求结束结果即弃，因此天然无需失效；
- 覆盖范围是**组件树内**的调用点：Layout、Page、`generateMetadata` 等；**Route Handlers 不在组件树渲染 pass 内，不享受 memoization**；
- 不用 fetch 的取数（ORM、数据库直连、SDK）可包一层 React 的 `cache()` 获得同 render pass 内的去重——注意这是**React 的请求内去重**，与框架的 Data Cache 是两回事：

```ts
import { cache } from 'react'
import 'server-only'

export const getItem = cache(async (id: string) => {
  return db.items.find(id)   // 同一次渲染内重复调用只查一次库
})

// 预加载模式：把慢取数提前发起，后续 await 命中同一份结果
export const preload = (id: string) => { void getItem(id) }
```

### 2.2 边界与代价

| 边界 | 说明 |
| --- | --- |
| 仅 GET | 写请求不去重，避免副作用重复执行 |
| 仅组件树内 | Route Handler、独立脚本中的 fetch 不去重 |
| 仅单次渲染 pass | 不跨请求——「去重」≠「缓存」，别指望它扛并发流量 |
| 键是「URL + options 全序列化」 | headers、body 等任一 option 不同即视为不同请求，去重失效 |

**实践/追问**：面试常把 fetch memoization 和 Data Cache 放在一起考（12 节 Q1）。一句话区分：**memoization 问的是「这次渲染里同一个请求发几次」，Data Cache 问的是「这个数据下次请求还要不要重新取」**——前者是 React 层行为，后者是框架层存储，失效策略完全不同。

---

## 3. Data Cache：跨请求的数据缓存

### 3.1 机制（旧模型）

**结论**：Data Cache 是框架为 `fetch` 提供的**跨请求持久缓存**：命中时直接复用上次的响应、不发网络请求。Next 15 起**默认不缓存**，一切持久化都要显式声明。

```ts
// 默认（Next 15+）：不缓存，每次请求真实取数
const res = await fetch('https://api.example.com/posts')

// 显式缓存 + 数据源级 TTL（60 秒后台再生）
const res = await fetch('https://api.example.com/posts', {
  cache: 'force-cache',
  next: { revalidate: 60, tags: ['posts'] },
})
```

三个旋钮各管一件事：

| 旋钮 | 语义 | 层级 |
| --- | --- | --- |
| `cache: 'force-cache'` | 是否进入 Data Cache | 单个请求 |
| `next: { revalidate: n }` | 缓存多少秒后后台再生（ISR 语义） | 单个请求 |
| `next: { tags: [...] }` | 给条目打标签，供 `revalidateTag`/`updateTag` 按需失效 | 单个请求 |
| `unstable_cache(fn, keyParts, { tags, revalidate })` | 非 fetch 函数（ORM/DB 查询）进入同一套缓存体系 | 函数级 |

非 fetch 数据的缓存示例（`unstable_cache`，键手动给 keyParts）：

```ts
import { unstable_cache } from 'next/cache'

const getCachedUser = unstable_cache(
  async (id: string) => db.users.find(id),
  ['user'],                          // cache key prefix
  { tags: ['user'], revalidate: 3600 }
)
```

时间再生的合并规则：**整条路由取各 layout/page 与各 fetch 中最小的 `revalidate`**——任何一个数据源声明了更短的 TTL，整条路由的再生频率就被拉高。段配置 `export const revalidate = 60` 只是默认值，不覆盖单个 fetch 的显式声明；且该值必须**静态可分析**（`revalidate = 600` 合法，`revalidate = 60 * 10` 构建期报错）。

### 3.2 边界与代价

- **键的粒度是 URL + options 全量序列化**：动态拼接的 URL 少拼一个查询参数就是另一条缓存；带 `Authorization` 头的请求按 header 序列化分键，不同用户天然不同条目——但这依赖调用点自律，多租户键设计见第 10 章；
- **serverless 环境下「持久」由平台保证**：Data Cache 的设计目标是跨 serverless 实例存活（官方明确：fetch Data Cache 跨部署、跨 serverless 实例持久——这与 `use cache` 形成关键对比，见 7.5）；
- Next 16 + `cacheComponents` 下，fetch 的位置由 `use cache` 作用域接管：**作用域内的 fetch 自动缓存**（`cache`/`next` 选项迁移为 `cacheLife`/`cacheTag`），作用域外的 fetch 默认不缓存。

**实践/追问**：`unstable_cache` 至今保持 `unstable_` 前缀且在 Cache Components 下**无需迁移可继续用**；但 2026-11 安全事件（10.1）恰恰出在它与 `use cache` 的混用上——保留可以，混用要谨慎。

---

## 4. Full Route Cache：路由静态化与预渲染

### 4.1 机制（旧模型）

**结论**：构建期，不含动态 API（`cookies`/`headers`/`searchParams`）与未缓存取数的路由会被**静态化**：Next 把渲染结果以「HTML + RSC Payload」双份产物存下来——直接访问回 HTML、客户端导航回 Payload——后续请求不再执行渲染。这就是 SSG/ISR 在 App Router 里的落地层。

- 动态参数路由靠 `generateStaticParams` 枚举预渲染值；未枚举的取值按 `dynamicParams` 决定请求时渲染还是 404；
- `export const revalidate = n` 让静态路由按周期后台再生（ISR）：请求先拿到旧 HTML，同时后台重新渲染并替换产物；
- 段配置 `dynamic` 控制整条路由的渲染策略（`'auto'` | `'force-static'` | `'force-dynamic'` | `'error'`），跨段有兼容性约束（父子段的配置必须兼容，`'force-cache'` 与 `'force-no-store'` 同路由冲突会构建失败）。

渲染策略专题（SSG/ISR/流式的完整对照）见 [渲染策略](rendering-strategies.md)，本章只讲缓存视角。

### 4.2 Cache Components 模型：PPR 成为默认行为

**结论**：`cacheComponents: true` 后，「全有或全无」的路由级静态化升级为 **Partial Prerendering**：页面被拆成**静态壳**（构建期预渲染、请求时直出）与**动态洞**（请求时在 Suspense 边界内填充）；`use cache` 的产出只要生命周期不过短就**贡献进静态壳**。ISR 的语义也随之变化：动态 URL 先秒回 App Shell，参数确定后在后台升级出完整内容并缓存给下一个访客。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as Next 服务器
    Note over S: 构建期：静态壳（layout + use cache 内容 + 各 fallback）已预渲染
    B->>S: GET /post/42（首次访问）
    S-->>B: 立即返回 App Shell（含 loading fallback）
    Note over B: 静态部分立即可见
    Note over S: 后台：以已知 params 渲染动态洞并缓存
    S-->>B: 流式补齐动态内容
    Note over S: 下一个访问 /post/42 的请求直接命中缓存产物
```

两个模型下的行为细节：

- **爬虫（按 User-Agent 识别）跳过静态壳、请求时动态渲染**——若动态渲染抛错，爬虫拿到 500，SEO 页要留意这条路径；
- 预渲染期间 `new Date()`、`Math.random()`、`crypto.randomUUID()` 这类非确定性调用会**构建报错**（insight：`blocking-prerender-random` 等），修法是 `connection()` + `<Suspense>`（每请求唯一）或 `use cache`（全体共享一个值）；
- 旧模型的 `experimental_ppr` 与 `experimental.ppr` 在 16 已**移除**，PPR 的入口收敛为 `cacheComponents`。

**边界与代价**：静态壳最大化的一条工程原则——**异步工作在组件树里埋得越深，能预渲染的部分越多**：layout 不要 async、不要在壳里 await `params`，把 Promise 往下传、在 Suspense 内解构。

---

## 5. Client Router Cache：客户端导航缓存

### 5.1 机制

**结论**：客户端导航（`<Link>`/`router.push`）不发整页 HTML，只交换 **RSC Payload**；这些 Payload 按路由段缓存在浏览器内存里，命中时连服务器都不用问。它解释了大量「导航后数据没刷新」的现象。

缓存什么、缓存多久（Next 15+ 默认）：

| 段类型 | 缓存行为 | 版本归属 |
| --- | --- | --- |
| page 段（dynamic） | **`staleTimes.dynamic` 默认 0 秒：`<Link>`/`push` 导航不复用，每次向服务器请求新 Payload** | v15.0.0 从 30s 改为 0（14.2 引入 experimental） |
| page 段（static / `prefetch={true}` / `router.prefetch`） | `staleTimes.static` 默认 **5 分钟**内复用 | 同上 |
| loading 边界 | 按 `static` 时长复用 | 同上 |
| 共享 layout | **不随导航自动重新获取**，只有变化的 page 段被替换（partial rendering 语义，不受 `staleTimes` 影响） | 一直如此 |
| 浏览器前进/后退 | **始终复用缓存**（防布局抖动、保滚动位置，`staleTimes` 不改变此行为） | 一直如此 |

另有两条 16 起的导航层优化（无需改代码）：**layout 去重**——预取共享同一 layout 的多个 URL 时 layout 只下载一次；**增量预取**——只预取缓存中没有的部分而不是整页。

### 5.2 服务端缓存内容在客户端的保鲜

**结论**：Cache Components 模型下，服务端缓存内容随 Payload 下发时带一个保鲜窗口——`cacheLife` 的 **`stale`** 决定浏览器内多久不发生校验请求，通过 `x-nextjs-stale-time` 响应头传递；客户端路由器**强制最小 30 秒** stale time（与配置无关），以保证预取的链接在点击前不过期。

**边界与代价**：`staleTimes` 至今仍是 **experimental** 配置；它的 `stale` 与 `cacheLife` 的 `stale` 是两个旋钮——前者作用于所有路由的段缓存时长，后者按函数/路由精细配置。导航与预取的完整机制见 [App Router 与导航](app-router-and-navigation.md)。

---

## 6. 版本演进主线：13 → 14 → 15 → 16（必考）

### 6.1 Next 13~14：「缓存一切」与争议

**结论**：App Router 早期把「快」做成了默认值——fetch 默认缓存、GET Route Handler 默认缓存、客户端导航段默认缓存 30 秒。缓存收益立竿见影，代价是**行为不可预期**：第三方库内部的一次 `fetch` 也被静默缓存、失效排查变成玄学，「我的数据为什么不更新」成为社区第一抱怨。这段历史正是后续两次转向的动机，也是面试里「为什么 Next 15 要改默认值」的标准答案素材。

### 6.2 Next 15（2024-10）：破坏性变更三件事

| # | 变更 | 原文口径 | 恢复旧行为的方式 |
| --- | --- | --- | --- |
| 1 | fetch 默认不缓存 | "fetch requests are no longer cached by default." | 单请求 `cache: 'force-cache'`；段级 `export const fetchCache = 'default-cache'` |
| 2 | GET Route Handler 默认不缓存 | "GET functions in Route Handlers are no longer cached by default." | handler 文件 `export const dynamic = 'force-static'` |
| 3 | Client Router Cache page 段默认 0 | `<Link>`/`useRouter` 导航时 page 段不再从 Client Cache 复用；前进/后退与共享 layout 仍复用 | `experimental.staleTimes` 配置 |

官方给出的 `staleTimes` 示例为 `dynamic: 30, static: 180`——注意这只是**示例**，默认值是 `dynamic: 0`、`static: 5 分钟`（以配置参考页为准）。

**迁移风险（必考）**：升级 Next 15 最危险的坑是**静默回退**——依赖旧默认缓存的页面不报任何错，只是变成每请求真实取数：流量、上游压力、延迟悄悄翻倍，只有在账单或监控里才发现。迁移清单：审计全部 `fetch` 调用点（含 node_modules 里库内的）、显式声明 `force-cache`/`use cache`、用构建产物核对哪些路由仍是静态（见 11.2）。

### 6.3 Next 16（2025-10）：cacheComponents 全显式化

**结论**：`cacheComponents`（替代 `experimental.dynamicIO`/`experimental.useCache`，同时接管被移除的 `experimental.ppr`）把「缓存什么」彻底显式化：**不加 `use cache` 就什么都不缓存**；段配置 `dynamic`/`revalidate`/`fetchCache` 在开启后**直接报错**，取代它们的迁移映射：

| 旧段配置 | 迁移方式 |
| --- | --- |
| `dynamic = 'force-dynamic'` | 删除——未缓存数据与运行时 API 本来就在请求时执行 |
| `dynamic = 'force-static'` | 删除并显式缓存（`use cache` + `cacheLife`）；注意原先被强制返回空值的 `cookies()`/`headers()` 会读到真实值 |
| `dynamic = 'error'` | 删除，fetch 不再继承缓存默认，需要缓存的包 `use cache` |
| `revalidate > 0` | 换 `cacheLife` |
| `revalidate = 0` | 删除，数据留在 `use cache` 作用域外即可每请求执行 |
| `fetchCache` | 删除，缓存决策下沉到数据源（作用域内 = 缓存，作用域外 = 不缓存） |

配套变化：`dynamicParams` 不再支持、`generateStaticParams` 返回空数组报错（`empty-generate-static-params`）、`runtime` 段配置不再支持（Cache Components 仅 Node.js 运行时）、开发期新增**即时导航校验**——每个路由能否「秒开」在 dev 阶段直接给出 insight 报错，而不是等上线后用户感知。未就绪的路由可临时 `export const instant = false` opt-out（它只表示「允许阻塞」，不强制动态）；16.4 起另有 `ensureStatic` 可强制静态并报出阻碍项。

**版本全景表**：

| 阶段 | fetch 默认 | GET Route Handler | Client Router Cache | 缓存声明方式 | 版本归属 |
| --- | --- | --- | --- | --- | --- |
| Next 13~14 | 缓存 | 缓存 | page 段 30s（14.2 起 `staleTimes` 可调） | 隐式默认 + `next` 选项微调 | 「缓存一切」 |
| Next 15（2024-10） | **不缓存** | **不缓存** | **page 段 0s**，layout/loading/前进后退不变 | `force-cache`/`fetchCache`/`staleTimes` 显式恢复 | 默认动态化 |
| Next 16（2025-10，cacheComponents） | 作用域外不缓存、作用域内自动缓存 | 同一预渲染模型（`GET` 导出不能直接标 `use cache`，经缓存 helper 中转） | 沿用 15 + 客户端最小 30s stale | **`use cache` + `cacheLife` + `cacheTag` 全显式**，段配置报错 | 显式缓存 + PPR |

### 6.4 追问：为什么官方两度改默认值？

三段式回答模板：① 13~14 的默认缓存与 PPR「按需缓存」的模型冲突——PPR 要求页面显式声明哪些部分可静态化，隐式默认没法拆；② 默认值影响第三方库行为（库里的一次 fetch 也被缓存），显式声明把决定权还给调用点；③ 迁移代价真实存在（静默回退），官方用「新项目默认开启、存量渐进迁移 + `instant = false` 兜底」来降损，并预告两个 flag（`cacheComponents`/`partialPrefetching`）将在下一个大版本默认开启。

---

## 7. `'use cache'` 深挖

### 7.1 指令与作用域

**结论**：`'use cache'` 把一个 async 函数、组件或整条路由标记为可缓存：首次执行算出返回值并存储，之后相同输入直接复用——同一次 render pass 内复用，也**跨请求**复用，直到条目被再验证或淘汰。它是 Cache Components 模型下唯一的缓存入口。

```tsx
import { cacheLife, cacheTag } from 'next/cache'

// 数据层：缓存取数函数
export async function getProducts() {
  'use cache'
  cacheLife('hours')
  cacheTag('products')
  return db.query('SELECT * FROM products')
}

// UI 层：缓存整个组件（含其内部的取数与计算）
async function BlogPosts() {
  'use cache'
  cacheLife('hours')
  cacheTag('posts')
  return <List items={await getPosts()} />
}
```

作用域规则清单（全部经官方参考页核实）：

| 位置 | 行为 |
| --- | --- |
| 函数体第一行 | 缓存该函数返回值；函数必须 async |
| 组件体第一行 | 缓存组件渲染输出；组件必须 async |
| 文件顶部 | 文件内**所有导出函数**都被缓存（含 `generateMetadata` 等，均须 async）；非函数导出（常量等）对客户端不可见，导入会构建失败——共享值放无指令文件 |
| 整条路由 | `page`、`layout` 与所有 parallel route slot 的文件顶部**各自**加指令，缺一段则该段不进预渲染 |
| Route Handler | **不能直接标在 `GET` 导出上**——把数据访问挪进带指令的 helper 再调用 |
| Proxy（原 middleware） | **无效**：Proxy 不应用指令转换，函数按普通函数执行；在其中调用 `cacheLife`/`cacheTag` 抛错 |

### 7.2 缓存键：编译器自动生成什么

**结论**：`use cache` 不需要手写 key——编译器把函数的**输入序列化后组成缓存键**，四要素如下。这也是第 10 章所有安全事件的分析基础。

| 键组成 | 内容 | 说明 |
| --- | --- | --- |
| Build ID | 每次构建唯一 | 键里含它 ⇒ **新部署全量失效**；配置 `deploymentId` 可覆盖之 |
| Function ID | 函数**代码位置 + 签名**的安全哈希 | 改名/挪文件/改签名 = 新键 |
| Serializable arguments | 组件 props / 函数参数 | 参数不同 ⇒ 条目不同 |
| HMR refresh hash | 仅开发环境 | 热更新时使缓存失效 |

两条派生规则同样进键：

- **闭包捕获值自动绑定为参数**——缓存函数读外层作用域变量时，编译器把该变量捕获为隐式参数：

```tsx
async function Component({ userId }: { userId: string }) {
  const getData = async (filter: string) => {
    'use cache'
    // 键 = userId（闭包捕获）+ filter（参数），两个维度各自分条目
    return fetch(`https://api.example.com/users/${userId}/data?filter=${filter}`)
  }
  return getData('active')
}
```

- **root params 按「实际读取」进键**：缓存函数读取 root 参数（如 tenant/locale 类参数）时，只有**它真正读到的那些**才进入键——这正是嵌套缓存泄漏漏洞的机制根源（10.2）。

### 7.3 序列化约束与 pass-through

**结论**：参数与返回值走**两套序列化系统**，且参数一侧更严格：返回 JSX 合法，接收 JSX 不行（除非 pass-through）。

| 类别 | 参数（入） | 返回值（出） |
| --- | --- | --- |
| 基础类型 / 纯对象 / 数组 | ✅ | ✅ |
| `Date` / `Map` / `Set` / TypedArray / ArrayBuffer | ✅ | ✅ |
| JSX 元素 | 仅 pass-through（不读取不修改） | ✅ |
| 类实例、函数、`Symbol`、`WeakMap`/`WeakSet`、`URL` | ❌ | ❌ |

pass-through 是 `children` 与 Server Action 穿过缓存组件的合法通道——**只要不内省**（不读取、不调用、不修改）：

```tsx
async function CachedWrapper({ children }: { children: ReactNode }) {
  'use cache'
  return <div className="wrapper"><header>缓存头部</header>{children}</div>
}
```

### 7.4 不能读运行时 API：三种解法

**结论**：被缓存函数**不能**访问 `cookies()`/`headers()`/`searchParams` 等请求时 API，且限制**沿调用栈传播**（它调的 helper 读了同样失败，报 `next-request-in-use-cache`）；动态路由上该错误在**运行时**才暴露——可能通过 `next build` 却在 `next start` 崩。三种正规解法：

```tsx
// 解法 ①：作用域外读，值作参数传入（最常用）
async function Page() {
  const session = await cookies()
  return <CachedContent sessionId={session.id} />   // sessionId 进入缓存键
}

// 解法 ②：'use cache: private'——函数直接读运行时 API，
// 结果只缓存在浏览器（随 per-link 预取），不进服务端共享缓存
async function UserPrefs() {
  'use cache: private'
  const theme = (await cookies()).get('theme')
  return <p>{theme?.value ?? 'light'}</p>
}

// 解法 ③：根本不缓存——<Suspense> 包裹，请求时渲染
<Suspense fallback={<Skeleton />}>
  <LiveScore />   {/* 内部读 headers()/新鲜接口 */}
</Suspense>
```

选型口诀：**全体共享**（所有人看一样的值）用 `'use cache'`；**按会话私有**（读 cookie/header 但想要预取提速）用 `'use cache: private'`；**每请求必须新鲜**用 `<Suspense>` + `connection()`。附带的 `draftMode()` 特例：Draft Mode 开启时**所有**缓存函数每请求重执行且不写缓存，且作用域内只允许读 `isEnabled`。

### 7.5 存储语义：内存、remote 与跨部署边界

**结论**：`use cache` 条目**默认存在每实例内存里**——serverless 上实例随请求生灭，条目可能「缓存了个寂寞」；要跨实例持久用 `'use cache: remote'`（经 cache handler 落 Redis/KV 等共享存储，一次网络往返，高命中率才划算）。两条存储纪律：

| 维度 | `'use cache'`（默认内存） | `'use cache: remote'` | fetch Data Cache / `unstable_cache` |
| --- | --- | --- | --- |
| serverless 跨请求 | 通常不持久（换实例即失） | 持久（共享 handler） | 持久 |
| 跨部署 | ❌（键含 build id，部署即全失效） | ❌ 同左 | ✅ 可跨部署存活 |
| 适用 | 单机长驻 / 想吃构建期预填 | 高命中热点数据 | 必须扛住「发版不清缓存」的数据 |

自托管可用 `cacheMaxMemorySize` 调内存上限；托管平台可替换 cache handler，个别实现运行时完全不存 `use cache` 输出（只复用预渲染期算好的值）。

### 7.6 嵌套 `use cache`：生命周期传播与依赖记录

**结论**：缓存函数内部调用另一个缓存函数是完全合法（且推荐）的组合方式——内层有自己的键与条目，外层的输出包含内层的结果。生命周期的合并规则与依赖记录的时机，是理解 16.4.5 修复前两个漏洞的钥匙。

生命周期传播规则（外层显式 `cacheLife` 永远优先）：

- 外层**未显式**设置 `cacheLife` 时套用 `default`（15 分钟 revalidate），内层更短的生命周期会**缩短**外层，更长的**不能延长**外层；
- 内层是短命缓存（`revalidate: 0` 或 `expire` < 5 分钟）而外层没显式 `cacheLife` ⇒ **预渲染期构建报错**——防止短生命周期经嵌套间接扩散。

依赖记录规则与陷阱：嵌套调用的 **root 参数依赖要等内层执行到才会被记录进外层的缓存身份**——如果外层不等内层的慢分支完成就提前存条目，内层读到的 root 参数（租户、locale）就**没进外层的键**（10.2 的 GHSA-vc7v-qv4w-wrv8 正是这个窗口）。工程侧纪律：嵌套缓存函数**把隔离维度（租户 ID、locale）显式作为参数逐层传下去**，不要依赖「内层读了、外层自动记得」。

另一个跨边界陷阱：`React.cache` 的作用域在每个 `use cache` 边界内**隔离**——外部经 `React.cache` 存的值在缓存作用域内读不到，传数据只能用参数。排障期还有一条 50 秒构建超时：缓存函数 await 了「在缓存边界外创建、resolve 到未缓存/运行时数据」的 Promise（经 props/闭包/共享 Map 传入）会报 `Filling a cache during prerender timed out`。

---

## 8. `cacheLife`：stale / revalidate / expire 三元组

### 8.1 内置 profile 速查

**结论**：`cacheLife` 用一个三元组描述缓存的生命周期，推荐每个 `use cache` 作用域都显式配一个（不配则套隐式 `default`）。内置 profile 与数值如下（16 官方参考页核实）：

| profile | 用途 | `stale`（客户端保鲜） | `revalidate`（服务端后台再生） | `expire`（最迟同步再生） |
| --- | --- | --- | --- | --- |
| `default` | 标准内容 | 5 分钟（300s） | 15 分钟（900s） | 永不 |
| `seconds` | 实时数据（股价、比分） | 30 秒 | 1 秒 | 1 分钟 |
| `minutes` | 高频更新（feed、新闻） | 5 分钟 | 1 分钟 | 1 小时 |
| `hours` | 每天多次更新（库存、天气） | 5 分钟 | 1 小时 | 1 天 |
| `days` | 每天更新（博客） | 5 分钟 | 1 天 | 1 周 |
| `weeks` | 每周更新（newsletter） | 5 分钟 | 1 周 | 30 天 |
| `max` | 极少变化（法务、归档） | 5 分钟 | 30 天 | 1 年 |

```tsx
'use cache'
cacheLife('hours')                                    // 内置 profile
cacheLife({ stale: 3600, revalidate: 900, expire: 86400 })  // 内联，一次性
cacheLife({ revalidate: post.revalidateSeconds ?? 3600 })   // 运行时动态（省略字段继承 default）
```

### 8.2 三字段语义与预渲染阈值

**结论**：三个字段分别管「客户端多久不问你」「服务端多久后台换一次」「超过多久必须同步等新的」。

| 字段 | 作用层 | 语义 |
| --- | --- | --- |
| `stale` | 客户端（经 `x-nextjs-stale-time` 下发） | 窗口内导航直接用缓存、零请求；**强制最小 30 秒**（保证预取可用），仅作用于时间过期 |
| `revalidate` | 服务端 | 到期后来请求 → 先回旧内容 → 后台再生 → 更新条目（ISR 语义） |
| `expire` | 服务端 | `revalidate` 之外的最长容忍：超时后无流量，再来的请求**阻塞**等新内容；必须 **> revalidate**，否则配置报错 |

生命周期长短还决定内容**能不能进预渲染产物**（这是 Cache Components 与旧模型最不一样的地方）：

| 条件 | 后果 |
| --- | --- |
| `revalidate: 0` 或 `expire` < 5 分钟 | 排除出预渲染，成为请求时解析的 **dynamic hole**（内置 profile 中只有 `seconds` 触线） |
| `stale` < 30 秒 | 排除出预渲染（预取会在点击前过期，没意义） |
| `stale` ≥ 30 秒且 < 5 分钟 | 进预渲染、但排除出路由的 **App Shell** |

### 8.3 自定义与覆盖

| 方式 | 写法 | 说明 |
| --- | --- | --- |
| 覆盖内置 profile（含 `default`） | `next.config.ts` 的 `cacheLife: { default: {...} }` | 名称保留自动补全；`staleTimes.static` 的变更会同步改 `default` 的 `stale`；团队要在内部文档注明「`hours` 在本项目的实际值」 |
| 自定义命名 profile | `cacheLife: { biweekly: {...} }` → `cacheLife('biweekly')` | 省略的字段继承 `default` |
| 内联对象 | `cacheLife({...})` | 只作用于当前函数；空对象等价套 `default` |
| 条件式 | 同一函数不同分支调用不同 profile | 每次调用只执行一个分支 |

**实践/追问**：`cacheLife` 与 `cacheTag` 的组合是「**时间兜底 + 事件精准失效**」的标准姿势——极少变化的内容给 `max` + tag，CMS webhook 触发 `revalidateTag`，避免无谓的周期再生；频繁变化的内容给 `hours` 纯靠时间。

---

## 9. 失效 API 全对比

### 9.1 `revalidateTag(tag, profile)`：stale-while-revalidate

**结论**：Next 16 起 `revalidateTag` **必须**带第二个参数（cacheLife profile 或 `{ expire }` 对象），单参形式废弃（TS 报错；行为等同 `{ expire: 0 }`）。推荐 `revalidateTag(tag, 'max')`：把该 tag 的条目标记为 stale，旧内容立刻可服务，新内容后台再生——这是内容型数据（博客、商品目录、文档）的默认选择。

```ts
import { revalidateTag } from 'next/cache'

// Server Action 或 Route Handler
revalidateTag('posts', 'max')          // 旧内容先顶上，后台刷新，最长 stale 窗口
revalidateTag('posts', { expire: 0 })  // 立即消失，下一请求阻塞等新数据（webhook 场景）
```

机制三要点：① **失效由请求触发，不由调用触发**——调用只是打标，各页面在被访问时才逐个再生（不会一次性重建全部）；② 只读取 profile 的 **`expire`** 字段（决定 stale 服务窗口长度），`'max'` 的 1 年 expire 等于「刷新期间永远有旧内容可回」；③ tag 大小写敏感、上限 256 字符，**超限的 tag 永远不会被分配给缓存数据，revalidate 它不会有任何效果**——这是「revalidateTag 不生效」的隐蔽成因之一。

### 9.2 `updateTag(tag)`：read-your-writes

**结论**：Server Action 专用（在 Route Handler 等处调用直接抛错）：**立即过期**该 tag 的缓存，下一个请求**等待**新数据而非回旧内容——用户改完立刻看到自己写的值。它同时重渲染当前路由并清理客户端缓存，范围**不限于使用该 tag 的路由**：清除所有预取路由与前进/后退保留的数据。

```ts
'use server'
import { updateTag } from 'next/cache'

export async function createPost(formData: FormData) {
  const post = await db.post.create({ /* ... */ })
  updateTag('posts')                    // 列表页
  updateTag(`post-${post.id}`)          // 详情页
  redirect(`/posts/${post.id}`)
}
```

被 `Activity`（React 19.2，hidden 模式）保留的页面保持挂载与客户端状态，其服务端数据在导航回来时刷新。

### 9.3 `revalidatePath`：按路径失效

签名 16 未变：`revalidatePath(path: string, type?: 'page' | 'layout')`——**注意与 `revalidateTag` 不同，它没有新增 profile 参数**（这是两兄弟 API 在 16 最容易被搞混的差异点）。语义是「不知道这条路径挂了哪些 tag 时」的兜底：失效该路径的全部缓存数据，路径下次访问时再生。调用位置与细节见 1.3 矩阵与三条坑（临时全量刷新、rewrites 传目标路径、动态段必传 type）。`revalidatePath('/', 'layout')` 是最重的一档：清整个 Client Cache 并失效所有缓存数据。

### 9.4 `refresh()` 与 `router.refresh()`：只刷新、不失效

**结论**：两者都「重跑当前路由的动态工作」但都不碰服务端缓存数据；区别在位置与客户端清除范围。

| | `refresh()`（16 新增） | `router.refresh()` |
| --- | --- | --- |
| 调用位置 | 仅 Server Action | 客户端组件 |
| 服务端缓存 | 不失效 | 不失效 |
| 客户端效果 | 清**前进/后退**保留的页面；**保留**其他预取路由 | 重取当前路由 Payload，保留客户端状态 |

适用场景：action 完成后想刷新当前页的未缓存数据、但不想波及服务端缓存与其他路由——比 `updateTag` 轻。若变更会影响别的路由用的缓存数据，该用的还是 `updateTag`/`revalidatePath`。

### 9.5 「revalidateTag 为什么有时不生效」的完整答案

按命中率排序的排查顺序：

1. **客户端缓存没清**：`revalidateTag(tag, 'max')` 不清除任何客户端缓存——预取路由与前进/后退照旧，用户端要等 stale 窗口过期；需要立即见效时在 Server Action 里用 `updateTag` 或 `revalidateTag(tag, { expire: 0 })`；
2. **期望错了语义**：`'max'` 是 stale-while-revalidate——「生效」表现为旧内容被标记、访问时后台换新，而不是「下一次请求拿到新内容」；
3. **tag 从没被分配**：拼写/大小写不一致，或 tag 超 256 字符——超限 tag 永远不进缓存身份；
4. **调用位置不对**：`updateTag` 只能在 Server Action 里；Server Action 之外（webhook）用 `revalidateTag(tag, { expire: 0 })`；
5. **跨实例协调缺失**：多实例部署下失效事件需要 Distributed Tag Coordination（依赖 cache handler 配置），自托管裸跑时另一实例可能仍持有旧条目。

### 9.6 `unstable_cache` 与 `use cache` 的关系与混用风险

**结论**：`unstable_cache` 是旧模型的「非 fetch 数据」缓存入口（手动 keyParts、`{ tags, revalidate }` 选项），在 Cache Components 下**无需迁移可继续用**，且是「缓存必须跨部署存活」的少数合法手段之一。但它与 `use cache` **共用一套 tag 空间却各自拥有独立缓存身份**——同一个公开 `use cache` 函数既被直接调用、又从 `unstable_cache` 内部被调用时，冷缓存填充的并发窗口会让 `unstable_cache` 侧拿到**未经 root 参数校验的他人结果**并持久化（10.1 的 High 级漏洞）。迁移方向：`use cache` 的键由参数自动派生，keyParts 不再需要；`options.tags` → `cacheTag`、`options.revalidate` → `cacheLife`。迁移完成前，遵守一条纪律：**同一个函数不要既在 `use cache` 又在 `unstable_cache` 两条路径上被调用**。

---

## 10. 安全：缓存键设计纪律与 2026-11 事件

### 10.1 事件全景（2026-11-03 发布，修复 16.4.5 / 15.5.29）

**结论**：这是一次以**缓存正确性**为主角的 security release——七个漏洞里四个直接与缓存身份/缓存内容相关。公告未发布 CVE 编号，以 GHSA 编号披露；无配置级缓解措施，唯一行动项是升级。

| # | 漏洞 | 编号 | 严重度 | 触发条件（官方口径要点） |
| --- | --- | --- | --- | --- |
| 1 | `unstable_cache` + `use cache` 混用致**跨租户缓存泄漏** | GHSA-mfr8-8qww-v76h | **High** | 开启 Cache Components；同一公开 `use cache` 函数既被直接调用又被 `unstable_cache` 内调用，且该函数读 root 参数（如租户标识）；冷缓存填充时并发调用未经 root 参数校验即复用他人结果并持久化 |
| 2 | 嵌套 `use cache` **跨 root 参数泄漏** | GHSA-vc7v-qv4w-wrv8 | Medium | 内层缓存函数读 root 参数且「早返回快值 + 慢值异步补」；外层不等慢值完成就存条目 ⇒ 内层 root 参数依赖未记录进外层键，租户/站点/locale 内容跨边界复用 |
| 3 | **binary 参数缓存键碰撞** | GHSA-rhh4-g77r-r9qj | Medium | 不同的二进制参数生成相同缓存身份；应用用该参数区分用户/账号且共享条目 ⇒ 拿到他人结果或自己结果被他人拿到 |
| 4 | 自托管**共享 shell 缓存投毒** | 未列 GHSA | Medium | 自托管 `next start` + Cache Components 开启 + Partial Prefetching 未启用；特定路由形态下构造 URL 可把请求时专属值写进共享 shell，导致错误内容或持续 404 |
| 5 | 过期压缩响应分帧的跨客户端注入/泄漏 | GHSA-pc58-hwjq-p385 | Medium | 自托管 + 攻击者可控的上游 Response 原样回传 + 特定 HTTP/1.1 反代管线行为 |
| 6 | Edge 路由经内部响应头泄漏 cookie | GHSA-f3mh-rxg3-f5g2 | Medium | `NextResponse.cookies.set()` 的序列化 cookie 出现在可被同源 JS 读取的 `x-middleware-set-cookie` 头（Node.js handler 与 `cookies().set()` 不受影响） |
| 7 | 图片优化 SVG 拒绝绕过 | GHSA-7qx7-33qx-rqx2 | Medium | 允许源的可控图片被误判为 AVIF，绕过 `dangerouslyAllowSVG: false` |

### 10.2 三个缓存漏洞的机制复述（面试深挖材料）

**漏洞 1（High）**：键的身份分属两套体系——`unstable_cache` 的键是手写 keyParts，`use cache` 的键含 root 参数；混用路径绕过了「root 参数必须校验」这一步。它把「缓存键不完整」从正确性问题升级成了**跨租户数据泄漏**。

**漏洞 2**：7.6 讲的「依赖记录时机」问题的安全面：外层条目在**内层 root 参数依赖被记录之前**就落库，缓存身份从此缺了一个隔离维度。攻击者不注入任何内容——**应用自己生成了错误复用的内容**，这类「无注入的泄漏」在缓存体系里格外隐蔽。

**漏洞 3**：序列化碰撞——二进制参数的序列化表示可能不同输入同键。教训：**不要把安全语义寄托在框架序列化的单射性上**，安全显著的参数显式参与键（可先哈希成字符串再传）。

### 10.3 缓存键设计纪律清单

1. **隔离维度必须显式进键**：tenant/org ID、locale、站点 ID 一律作为 `use cache` 函数的**参数**逐层传递，不依赖闭包捕获或 root 参数自动记录；
2. **升级纪律**：缓存类安全补丁（本次 16.4.5 / 15.5.29）进升级 SLA；下一版修复前的过渡期，避免 `unstable_cache` 与 `use cache` 混用同一函数；
3. **先审再缓存**：写 `'use cache'` 前问一句「这个函数的键里有没有用户/租户语义的输入」——没有就补参数，有争议就别缓存；
4. **自托管开启 Partial Prefetching** 或升级后复核共享 shell 的路由形态（漏洞 4 的触发条件含「Partial Prefetching 未启用/未设置」）；
5. 键参数避免裸二进制；确需传二进制先做规范化哈希。

---

## 11. 排查实践

### 11.1 「缓存一直生效 / 一直失效」排查清单

**一直生效（改了数据页面不变）**：

| 检查点 | 命中后处理 |
| --- | --- |
| Client Router Cache：layout 段与前进/后退不随导航刷新 | 用 `router.refresh()` 或 action 内 `refresh()`/`updateTag` |
| `revalidateTag(tag, 'max')` 不清客户端缓存（9.5 第 1 条） | 改用 `updateTag` / `{ expire: 0 }` |
| `use cache` 的 `stale` 窗口（最小 30s）内浏览器直接用缓存 | 调低 `stale` 或接受窗口 |
| 旧模型 fetch 被 `force-cache` 且没打 tag | 补 tag 或 `revalidate` |
| 静态路由没被再验证：`revalidate` 值从未到期，或静态分析失败构建时被忽略 | 核对构建产物路由表（11.2） |
| CDN/浏览器 HTTP 缓存层（`Cache-Control`）在 Next 之上 | 分层核对（11.3） |
| 开发模式**永远**按需渲染不缓存 ⇒ 「dev 里不缓存、生产缓存」的反向困惑 | 对照生产构建验证 |

**一直失效（缓存命中率为零）**：

| 检查点 | 命中后处理 |
| --- | --- |
| fetch 没写 `cache: 'force-cache'`（15+ 默认不缓存）/ 没进 `use cache` 作用域 | 显式声明 |
| 渲染路径触碰动态 API（`cookies`/`headers`/`searchParams`）导致路由全动态 | 数据取数与动态读取分层（Suspense 拆洞） |
| serverless 下 `use cache` 默认内存条目随实例销毁 | `'use cache: remote'` 或换 fetch Data Cache |
| 每次部署清空：键含 build id | 必须跨部署的用 `unstable_cache`/fetch 缓存 + `deploymentId` 评估 |
| URL/options 序列化不稳定（时间戳、随机 id 拼进 URL 或 options） | 键规范化 |
| Draft Mode 开启：所有缓存函数每请求重执行 | 预期行为，验收时关 Draft |

### 11.2 构建产物核对静态路由

- `next build` 输出的路由表标注每条路由的渲染方式（静态 ○ / 动态 ƒ）——**Next 16 起不再输出 `size` 与 `First Load JS` 列**，但静态/动态标注仍在，迁移后逐条核对「预期静态的路由是否真的静态」；
- Cache Components 模式下打开 dev 即得**即时导航校验**：insight 只出现在 dev overlay / dev server 日志 / MCP `get_errors`，HTTP 层面仍然 200——「页面能开」不代表「没有阻塞项」；
- 缓存命中详细日志：`NEXT_PRIVATE_DEBUG_CACHE=1 npm run dev`（也覆盖 ISR 等其他缓存机制）；dev 下被缓存函数的 console 输出带 `Cache` 前缀；
- 预渲染期缓存填充有 **50 秒超时**：见到 `Filling a cache during prerender timed out` 先查「有没有把运行时 Promise 传进缓存作用域」。

### 11.3 Data Cache 与 CDN 的分层

**结论**：Next 的缓存层在 CDN 之下，两者语义独立、必须分开设计——把 `use cache` 的 `stale` 当成 `Cache-Control` 是常见误读。

| 层 | 管什么 | 控制方式 |
| --- | --- | --- |
| CDN / 浏览器 HTTP 缓存 | HTML、静态资源、图片 | 标准 `Cache-Control`/`s-maxage`/SWR 头 |
| Next 预渲染产物（静态壳/ISR） | 路由级 HTML + Payload | `cacheLife`/`revalidate`/`revalidateTag` |
| Data Cache / `use cache` | 数据与函数返回值 | 同上 + tags |
| Client Router Cache | 导航 Payload | `staleTimes` + `cacheLife.stale`（`x-nextjs-stale-time`，非 `Cache-Control`） |

失效顺序铁律：**变更要能穿透到最外层**——`revalidateTag` 只重生成 Next 层产物，若 CDN 还按旧 `Cache-Control` 顶着旧 HTML，用户拿到的仍是旧页；反向地，CDN 命中会让请求根本不达 Next 服务器，服务端缓存日志里「零命中」不等于缓存坏了。托管平台（Vercel 类）把预渲染产物放 CDN 后的持久存储并自动处理失效；自托管（Nginx/自建 CDN）要自己设计 purge 链路，详见 [部署与运行时](deployment-and-runtimes.md)。

---

## 12. 高频追问集

**Q1：fetch memoization 和 Data Cache 的区别？**
期望答案：层次、范围、生命周期三个维度都不同。memoization 是 React 层行为：仅 GET、仅组件树渲染 pass 内、不跨请求、无需失效，解决「一次渲染重复请求」；Data Cache 是框架持久缓存：跨请求复用 fetch 结果，Next 15 起默认关闭需 `force-cache` 显式开启，靠 `revalidate`/tags 失效。一句话：前者「这次渲染发几次」，后者「下次请求还取不取」。

**Q2：revalidateTag 为什么有时不生效？**
期望答案：先问「在哪看」。① `revalidateTag(tag, 'max')` 是 stale-while-revalidate：服务端条目标记 stale、访问时后台再生，但**不清任何客户端缓存**——预取路由与前进/后退照旧，要立即见效得用 `updateTag` 或 `{ expire: 0 }`；② 失效由**请求触发**而非调用触发，没人访问就不再生；③ tag 超过 256 字符或大小写不一致时从未被分配，revalidate 无效；④ `updateTag` 只能在 Server Action 调用；⑤ 多实例部署缺 Distributed Tag Coordination 时其他实例仍持旧条目。

**Q3：为什么导航后还是旧数据？**
期望答案：三个客户端缓存源叠加：① layout 段不随导航重新获取（partial rendering 语义）；② 浏览器前进/后退始终复用缓存；③ 服务端缓存内容按 `cacheLife.stale`（最小 30 秒）在浏览器保鲜。page 段 staleTime 自 Next 15 起为 0，普通导航每次都拉新 Payload——所以「旧数据」多半来自上面三个源或服务端缓存本身没失效，而不是 page 段缓存。

**Q4：`'use cache'` 函数里读 `cookies()` 会怎样？**
期望答案：报 `next-request-in-use-cache` 错误，且限制沿调用栈传播（调用的 helper 读了同样失败）；动态路由上构建期可能不报、运行时才崩。正规解法三选一：作用域外读、值作参数传入（进缓存键）；`'use cache: private'`（直接读运行时 API，结果只缓存在浏览器随预取下发）；或干脆不缓存、`<Suspense>` + `connection()` 请求时渲染。

**Q5：升级 Next 15 后服务器流量翻倍，为什么？**
期望答案：三件破坏性变更的静默回退——fetch 默认 no-store、GET Route Handler 默认动态、Client Router Cache page 段 staleTime 0。依赖旧默认缓存的页面不报错、只是每请求真实取数；客户端导航也不再复用 page 段 Payload。修复：审计全部 fetch 调用点、显式 `force-cache`/`use cache`、构建产物核对静态路由。能讲出「静默回退」这个词本身就是加分项。

**Q6：`updateTag`、`revalidateTag`、`revalidatePath` 怎么选？**
期望答案：按「谁触发、要不要立刻看到」选。Server Action 里用户写完必须立刻看到 → `updateTag`（立即过期 + 重渲染当前路由 + 清客户端缓存）；内容型可容忍短暂滞后或 webhook/Route Handler 场景 → `revalidateTag(tag, 'max')`（SWR）；不知道路径挂了哪些 tag、或要连客户端一起清 → `revalidatePath`（注意临时全量刷新行为与 rewrites 传目标路径的坑）。官方倾向 tag 式：精确、不过度失效。

**Q7：`refresh()` 和 `router.refresh()` 的区别？**
期望答案：都是「重跑当前路由动态工作、不失效服务端缓存」。`refresh()` 是 16 新增的 Server Action 侧 API，只清前进/后退保留的页面、保留其他预取路由；`router.refresh()` 在客户端组件里调用，重取当前路由 Payload 并保留客户端状态。需要波及缓存数据时它们都不够，要 `updateTag`/`revalidatePath`。

**Q8：Cache Components 下还有 ISR 吗？**
期望答案：语义还在、形态变了。时间再生由 `cacheLife.revalidate/expire` 承担（ISR 式「先旧后新」）；动态参数 URL 的行为是「先秒回 App Shell、参数确定后后台升级并缓存给下一个访客」——相当于把 ISR 的粒度从「整页」降到「洞」。爬虫走动态渲染路径，渲染抛错会拿 500，SEO 页需关注。

**Q9：哪些缓存跨部署存活？**
期望答案：fetch Data Cache 与 `unstable_cache` 可跨部署、跨 serverless 实例持久；`use cache`（含 `remote`）不跨部署——键含 build id，每次发版全量失效，可用 `deploymentId` 覆盖调整。所以「发版后缓存被清空」对 `use cache` 是设计内行为，需要跨部署的数据走 fetch 缓存或 `unstable_cache`。

**Q10：serverless 上 `use cache` 「没效果」，为什么？**
期望答案：默认存储是**每实例内存**——serverless 请求可能落在不同实例，条目不跨请求持久，还可能每请求重算。解法：`'use cache: remote'`（经 cache handler 落共享存储，网络往返，高命中才划算）；或数据本身走 fetch Data Cache；或自托管常驻实例吃内存 LRU（`cacheMaxMemorySize` 可调）。能顺着讲出「默认内存 → remote → fetch 缓存」这条存储阶梯即为完整答案。

---

## 13. 参考资料

**Next.js 官方文档（本文行为口径与数值的核验来源，均为 2026-11 抓取口径）**

- Caching and Revalidating（Previous Model，`lastUpdated 2026-08-18`）：<https://nextjs.org/docs/app/guides/caching>
- Caching（Cache Components，`lastUpdated 2026-11-18`）：<https://nextjs.org/docs/app/getting-started/caching>
- Revalidating（Cache Components）：<https://nextjs.org/docs/app/getting-started/revalidating>
- Migrating to Cache Components：<https://nextjs.org/docs/app/guides/migrating-to-cache-components>
- 升级到 Next 16（`revalidateTag` 新签名、`updateTag`/`refresh`、`cacheComponents`）：<https://nextjs.org/docs/app/guides/upgrading/version-16>
- 升级到 Next 15（三件破坏性变更）：<https://nextjs.org/docs/app/guides/upgrading/version-15>
- `'use cache'` 指令参考（缓存键四要素、序列化、约束）：<https://nextjs.org/docs/app/api-reference/directives/use-cache>
- `cacheLife` 参考（内置 profile 数值、三字段语义、预渲染阈值）：<https://nextjs.org/docs/app/api-reference/functions/cacheLife>
- `revalidateTag` / `updateTag` / `revalidatePath` / `refresh` API 参考：<https://nextjs.org/docs/app/api-reference/functions/revalidateTag> 、<https://nextjs.org/docs/app/api-reference/functions/updateTag> 、<https://nextjs.org/docs/app/api-reference/functions/revalidatePath> 、<https://nextjs.org/docs/app/api-reference/functions/refresh>
- `staleTimes` 配置（dynamic 默认 0 的版本变更）：<https://nextjs.org/docs/app/api-reference/config/next-config-js/staleTimes>

**安全公告**

- November 2026 Security Release（2026-11-03；GHSA-mfr8-8qww-v76h 等，修复 16.4.5 / 15.5.29）：<https://nextjs.org/blog/november-2026-security-release>

**兄弟专题**：[Next.js 常见面试题总结](summary.md)、[渲染策略](rendering-strategies.md)、[数据获取与 Server Actions](data-fetching-and-server-actions.md)、[App Router 与导航](app-router-and-navigation.md)、[部署与运行时](deployment-and-runtimes.md)、[SSR 与 Server Components](../react/ssr-and-server-components.md)（缓存语义速查表见其 6.1~6.3 节）

---

## 附：一页速记

**四层与键**

1. 四层 = 请求内去重（React 层、GET、单渲染 pass）→ Data Cache（跨请求 fetch 持久）→ Full Route Cache（构建期 HTML+Payload、ISR）→ Client Router Cache（浏览器内存 Payload）。
2. memoization 管「这次渲染发几次」，Data Cache 管「下次还取不取」——前者不是缓存。
3. Client Router Cache：page 段 staleTime **0**（15 起，原 30s）、layout/loading 与前进/后退仍缓存；`staleTimes` 至今 experimental。

**演进**

4. 13~14「缓存一切」→ 15（2024-10）三件破坏性变更（fetch / GET Handler / page 段全 no-store 化，风险是静默回退）→ 16 `cacheComponents` 全显式（不加 `use cache` 即不缓存，段配置 `dynamic`/`revalidate`/`fetchCache` 报错）。
5. 16 移除 `experimental.ppr`；PPR 入口收敛为 `cacheComponents`，静态壳 + dynamic hole 成为默认渲染行为。

**use cache**

6. 键四要素：build id（新部署全失效，`deploymentId` 可覆盖）+ 函数位置/签名哈希 + 序列化参数 + HMR hash；闭包捕获值、实际读取的 root params 自动进键。
7. 缓存函数不能读 `cookies()`/`headers()`/`searchParams`（限制沿调用栈传播）——外读传参 / `use cache: private`（结果只在浏览器）/ Suspense 三选一。
8. 存储：默认每实例内存（serverless 易失效）→ `remote` 跨实例持久 → fetch Data Cache / `unstable_cache` 才跨部署。
9. `cacheLife` 三元组：`stale`（客户端保鲜，最小 30s）≥ … `revalidate`（服务端后台再生）< `expire`（超时同步等新）；`revalidate: 0` 或 `expire` < 5 分钟 ⇒ 排除出预渲染成 dynamic hole。
10. 嵌套 `use cache`：外层显式 `cacheLife` 优先，内层短命缩短外层、长命不延长；root 参数依赖在内层执行到才被记录——隔离维度务必显式传参。

**失效矩阵（背这张）**

11. `revalidateTag(tag, 'max')`（16 起第二参必填，单参废弃）：SWR、**不清客户端**、请求触发再生。
12. `updateTag(tag)`：仅 Server Action、立即过期（read-your-writes）、重渲染当前路由 + 清全部预取与前进/后退。
13. `revalidatePath(path, type?)`：签名未变（无 profile 参数）；`('/', 'layout')` 清 Client Cache；rewrites 传目标路径；临时全量刷新行为。
14. `refresh()` / `router.refresh()`：只刷新当前路由动态工作，不碰服务端缓存；前者仅 Server Action、只清前进/后退。

**安全与排查**

15. 2026-11-03 事件（修复 16.4.5/15.5.29）：`unstable_cache` × `use cache` 混用跨租户泄漏（High）、嵌套 `use cache` root 参数泄漏、binary 键碰撞——共性根因是**缓存身份缺隔离维度**；tenant/locale 必须显式进键。
16. 排查三板斧：`NEXT_PRIVATE_DEBUG_CACHE=1` 看命中、构建路由表核对静态（16 无 size 列）、dev 即时导航校验看 insight（HTTP 层永远 200）。
17. 缓存分层：CDN（`Cache-Control`）→ 预渲染产物 → 数据缓存 → 客户端缓存；`stale` 不是 `Cache-Control`，失效要能穿透到最外层。

**一句话**

> Next.js 的缓存题，本质是「身份 × 生命周期 × 失效路径」三连问——每一层缓存的键里有什么、活多久、谁能穿透它；答出「`use cache` 的键里没有租户参数」这类一句判断，比背十个 API 更能证明你维护过真实系统。
