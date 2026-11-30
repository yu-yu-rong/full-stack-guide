# 数据获取与 Server Actions 工程详解

> 一句话概括：App Router 把「取数的位置」从客户端 Effect 里拉回了服务端——Server Component 直连是「读」的默认答案，Server Actions 是「写」的默认答案，Route Handler 只在「端点有第二个消费方、需要独立 HTTP 语义」时出场；这三者的成本与风险边界（waterfall、缓存默认值演进、公网端点安全）才是真正区分工程能力的地方。

预计阅读时间：大约 80 分钟

所属主题：[Next.js 常见面试题总结](summary.md)

本文以 Next.js 16（2025-10-21 GA，Active LTS 16.4.x）为基线，版本差异单独标注：Route Handlers 引入（13.2）；GET Handler 与组件树内 fetch 的缓存默认值反转（15.0）；`cookies`/`headers`/`params` 异步化（15.0，16 彻底移除同步访问）；`updateTag`/`refresh` 新增、`revalidateTag` 双参数化、`cacheComponents` 转正（16.0）；Cache Components 成为官方推荐、create-next-app 默认开启并宣布 Next 17 起成为默认（16.4）。Server Functions 的协议层——`'use server'` 语义、序列化白名单、渐进增强协议——已在 [React 专题第 5 章](../react/ssr-and-server-components.md) 详述，本文只讲 Next.js 框架层的工程实践，协议细节不重复。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、3.1、4.1~4.3、7 | 取数写在哪个文件、async 组件怎么写、表单怎么提交 |
| 中级（1~3 年） | 全部，重点 2.2~2.4、3.3、4.4~4.5、5.1~5.3 | waterfall 与并行化、GET 缓存演进、redirect 陷阱、失效 API 选择 |
| 高级（3 年+） | 2.3、3.4~3.5、4.6~4.7、5 全部 | 流式边界、客户端调度模型与幂等、威胁模型、CSRF 机制 |
| 选型/架构 | 1 全部、3.5、6、7 | 三个位置的决策链、与 REST 并存的判断标准、缓存升级迁移 |

目录：

1. 取数版图：三个位置与一条决策链
2. Server Component 直连：读的默认答案
3. Route Handlers：Web 标准端点
4. Server Actions 工程化：写的默认答案
5. 安全：每个 Action 都是公网端点
6. 模式与选型：Query、SWR 与 REST 的并存
7. 高频追问集
8. 参考资料
附：一页速记

---

## 1. 取数版图：三个位置与一条决策链

### 1.1 三种取数位置对照表

**结论**：App Router 的取数决策只有三个候选位置——Server Component 直连、Route Handler、客户端库（TanStack Query/SWR）。先把「谁消费这份数据、读还是写」答清楚，位置几乎是唯一的；大多数「该用哪种」的争论，都源于把这三者当成可互换的口味问题。

| 维度 | Server Component 直连 | Route Handler（route.ts） | Client 端（TanStack Query/SWR） |
| --- | --- | --- | --- |
| 执行位置 | 服务器渲染期间 | 服务器，独立 HTTP 端点 | 浏览器 |
| 消费方 | 只有自家 React 树 | 任意（多端、三方、自家 client fetch） | 只有自家客户端组件 |
| 首屏 | 数据直接进 HTML，SEO 友好 | 不直接服务首屏 | 拿不到（要等 JS） |
| 密钥/直连 DB | 安全（代码不进 bundle） | 安全 | 不可能（代码进 bundle） |
| 交互期重取 | 不适用（每次导航重新渲染） | 手写 fetch | 缓存/重试/轮询/乐观读标准化 |
| 写操作 | 不适用 | HTTP 方法级（POST/PUT/…） | 走 Server Actions |
| 典型误用 | 给「临时需要独立 URL」的接口硬写 page | 给自家 UI 套一层只为 `res.json()` 的中转 | 把首屏数据放进 useEffect |

**边界与代价**：客户端取数不是「过时方案」——它付出的首屏延迟，换来的是交互期缓存语义（请求去重、失效重试、轮询、读侧乐观更新），这些 Server Component 直连不提供（每段导航都是一次全新渲染）。何时值得换地盘，判断清单见第 6 章。

### 1.2 决策链

```mermaid
flowchart TD
    A["要取数还是要写数？"] --> B{"消费方只有自家 React 树吗？"}
    B -- "否：外部服务 / webhook / 多端" --> C["Route Handler<br/>Web 标准端点，自管鉴权与缓存"]
    B -- "是" --> D{"读还是写？"}
    D -- "读" --> E{"只在交互期反复取吗？<br/>轮询 / 失效重试 / 读侧乐观更新"}
    E -- "否，首屏渲染就要" --> F["Server Component 直连<br/>async/await + ORM/DB"]
    E -- "是" --> G["Client 端 TanStack Query / SWR"]
    D -- "写" --> H{"需要独立 URL，或请求体超 1MB？"}
    H -- "否" --> I["Server Action<br/>form action / useActionState"]
    H -- "是" --> C
```

**实践/追问**：两个高频误判——①「要在客户端用，就得先写 Route Handler」：不成立，Server Action 可以被 client 组件直接 import 调用；Route Handler 的门槛是「第二个消费方/独立 URL」，不是「客户端要调」。②「Server Component 直连 = 不用写后端」：直连只是把 controller 薄化，鉴权、校验、归属判断、事务这些后端关注点一个不少（第 5 章）。

### 1.3 版本基线：缓存口径的三个时代

Next.js 取数行为的演进几乎全由「缓存默认值」驱动，本文涉及的口径汇总如下（缓存体系全貌见 [缓存系统详解](caching-system.md)）：

| 时代 | 组件树内 fetch | GET Route Handler | 说明 |
| --- | --- | --- | --- |
| 13.2 ~ 14（2022-10 ~ 2024-10） | 默认缓存（近似 force-cache） | 默认缓存（handler 未触碰动态 API 时） | 「缓存一切」的默认值，后来大量争议的来源 |
| 15（2024-10 起） | 默认不缓存（`cache: 'force-cache'` 显式开启） | 默认动态（`dynamic = 'force-static'` 显式开启） | 破坏性变更：依赖旧默认的页面静默回退为每请求取数 |
| 16 + cacheComponents | `use cache` 显式声明（`cacheLife`/`cacheTag` 配置） | 与 UI 路由同一模型：默认请求时执行，不碰未缓存/运行时数据即可预渲染 | 16.4 起官方推荐所有应用启用，17 将成为默认 |

**追问：16.4 之后还要学旧口径吗？** 要——存量项目大量停留在 15/14 模型，且未启用 cacheComponents 时行为与 15 相同；面试里能对照三个时代讲清「为什么从隐式缓存退到显式声明」，比背单个版本行为更值钱。

---

## 2. Server Component 直连：读的默认答案

### 2.1 async/await 与 ORM/DB 直连

**结论**：Server Component 本身可以是 async 函数，渲染中 `await` 任意异步 I/O——`fetch`、ORM、数据库客户端都行；因为代码不进浏览器 bundle，凭据与查询逻辑天然不出服务器。这是 App Router 里「读」的默认姿势，为自家 UI 取数不需要先搭一层 API。

```tsx
// app/blog/page.tsx —— fetch 直连
export default async function Page() {
  const data = await fetch('https://api.vercel.app/blog');
  const posts = await data.json();
  return (
    <ul>
      {posts.map((post) => <li key={post.id}>{post.title}</li>)}
    </ul>
  );
}
```

```tsx
// app/dashboard/page.tsx —— ORM/DB 直连：凭据不出服务器
import { db, posts } from '@/lib/db';

export default async function Page() {
  const allPosts = await db.select().from(posts);
  return <PostList posts={allPosts} />;
}
```

**机制**（官方口径两条）：

- 组件树内相同 URL + options 的 `fetch` 默认按请求去重（memoization），所以官方推荐「组件在需要数据的地方自己取」，不必层层 props 钻透；
- ORM/DB 直连安全的前提是 "credentials and query logic will not be included in the client bundle"，但文档同时强调 "You should still ensure requests are properly authenticated and authorized"——**bundle 不泄漏 ≠ 免鉴权**（5.2 展开）。

**边界与代价**：

- `await` 在渲染路径上，慢取数直接拖住 TTFB——「该配 Suspense 就配 Suspense」是硬规则（2.3）；
- 组件树内 fetch 默认**不缓存**（15 起），且官方明言它 "will block the page from rendering until the request is complete"——要缓存用 `use cache`（16）或 `force-cache`（15），要流式就包 Suspense；
- server 组件中不能用 state/交互 API，交互下沉到 client 子组件（边界机制见 [Server 与 Client 边界专题](server-client-boundary.md)）。

**实践/追问**：非 fetch 的数据访问（ORM、文件系统）用 `React.cache` 包一层实现请求内去重——"Multiple components can then call the function within the same request while sharing one result"，且 "React.cache is scoped to the current request only"，跨请求不共享。

### 2.2 waterfall：成因与三条并行化路径

**结论**：waterfall 的成因是「上一个 `await` 串行阻塞了下一个请求的**发起时机**」——解法不是把代码写快，而是把「发起请求」与「等待结果」分离。官方把布局与页面默认并行渲染（"By default, layouts and pages are rendered in parallel"），但组件内部多个顺序 `await` 依然是串行。

**机制**（三条路径，按数据关系选择）：

① **同层无依赖取数**：先发起、再统一 await。文档原话："Start multiple requests by calling fetch, then await them with Promise.all. Requests begin as soon as fetch is called."

```tsx
// ❌ 串行：albums 等 artist 完成后才开始
const artist = await getArtist(username);
const albums = await getAlbums(username);

// ✅ 并行：fetch 在调用处即刻发出，Promise.all 只负责等
const artistData = getArtist(username);
const albumsData = getAlbums(username);
const [artist, albums] = await Promise.all([artistData, albumsData]);
```

文档同时提醒："If one request fails when using Promise.all, the entire operation will fail. To handle this, you can use the Promise.allSettled method instead."——非关键数据用 `allSettled`，避免一损俱损。

② **慢取数用「Promise 下发」摘出渲染路径**：Server Component 不 await，把 Promise 直接作为 prop 传给 client 组件，客户端用 `use()` 消费、挂起交给最近 Suspense。

```tsx
// app/page.tsx（server）—— 不 await，把 Promise 传下去
import Posts from '@/ui/posts';

export default function Page() {
  return (
    <Suspense fallback={<PostsSkeleton />}>
      <Posts posts={getPosts()} />          {/* Promise，未 await */}
    </Suspense>
  );
}
```

```tsx
// ui/posts.tsx（client）
'use client';
import { use } from 'react';

export default function Posts({ posts }: { posts: Promise<Post[]> }) {
  const allPosts = use(posts);   // 渲染期读 promise，挂起走 Suspense
  return <ul>{allPosts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

Promise 能穿越 server/client 边界，靠的是 Flight 序列化对 Promise 的一等支持——机制在 [React 专题 4.3](../react/ssr-and-server-components.md)；Next.js 落地要点只有两句：页面里**不要 await**，client 组件外层**包 Suspense**。

③ **渲染前的其他工作里提前发起（preload 模式）**：在真正渲染取数组件之前把请求发出去，与阻塞工作并行跑。

```tsx
// lib/item.ts —— preload 与正式读取共享同一份请求级去重
import { cache } from 'react';
export const getItem = cache(async (id: string) => { /* 慢取数 */ });
export const preload = (id: string) => { void getItem(id); };
```

```tsx
// app/page.tsx
import { getItem, preload, checkIsAvailable } from '@/lib/item';

export default async function Page({ params }) {
  const { id } = await params;
  preload(id);                                      // 先发起
  const isAvailable = await checkIsAvailable(id);   // 渲染间隙并行跑
  const item = await getItem(id);                   // 命中去重，不再发新请求
}
```

**时序对比**：

```mermaid
sequenceDiagram
    participant S as 服务器（渲染 page）
    Note over S: 串行 waterfall：发起时机被上一个 await 拖住
    S->>S: await getArtist（60ms）
    S->>S: await getAlbums（60ms，此刻才开始）
    Note over S: 总等待 ≈ 120ms
    Note over S: 并行：先发起、后 await
    S->>S: artistP = getArtist()（立即发出）
    S->>S: albumsP = getAlbums()（立即发出）
    S->>S: await Promise.all（只等最慢者）
    Note over S: 总等待 ≈ 60ms
```

**边界与代价**：`Promise.all` 把「并行」与「全成全败」绑在一起——关键路径用它、旁路数据用 `allSettled`；Promise 下发模式的取数脱离了渲染路径的优先级控制，且 promise 的结果会撑大下发 payload，不要把万条列表这么传。

### 2.3 loading.js 与 Suspense 的粒度

**结论**：流式有粒度两种——`loading.js` 以整页为界（自动在 page 外包一层 Suspense），`<Suspense>` 以组件为界；慢取数离哪个边界越近，骨架就越精准。

**机制与边界**：

- `loading.js` 嵌套在 layout 内、包裹 page 及其子级，整页先出骨架；
- 高频坑：**layout 自己访问了动态 API（cookies/headers、未缓存 fetch）时，同段 loading.js 不生效**——官方原话 "it blocks navigation until the layout finishes rendering"；解法是把动态访问包进自己的 `<Suspense>` 或下移到 page；
- 官方建议 "using `<Suspense>` closer to the runtime or uncached data access is recommended"——边界贴近慢数据本身；
- 爬虫例外："Next.js waits for data fetching to finish and sends the fully rendered page instead of streaming it progressively"——SEO 无损，但监控里「bot 请求没有流式」不是 bug。

**实践/追问**：`loading.js` 是「路由段级骨架」的零成本方案；一旦发现某区块特别慢，把它圈进自己的 `<Suspense>`，别让整页为一块慢数据陪绑。渲染形态与时序全景见 [渲染策略详解](rendering-strategies.md)。

### 2.4 请求内去重与跨请求缓存：别混为一谈

**结论**：请求内去重（fetch memoization / `React.cache`）解决「同一次渲染里多处取同一数据」，跨请求缓存（`use cache` / Data Cache）解决「多次请求之间不重复取」——生命周期与失效策略完全不同（缓存体系全貌见 [缓存系统详解](caching-system.md)）。

| 手段 | 生命周期 | 覆盖范围 | 失效方式 |
| --- | --- | --- | --- |
| fetch memoization | 单次渲染期间 | 组件树内 GET fetch（layout/page/generateMetadata） | 随请求结束消失，无需失效 |
| `React.cache` | 单次渲染期间 | 任意异步函数（含 ORM 调用） | 同上 |
| `use cache`（16） | 跨请求持久 | 函数/组件/页面级，`cacheLife` 定 TTL、`cacheTag` 定标签 | `updateTag`/`revalidateTag`/`revalidatePath`（4.5） |
| 段配置 `revalidate` | 跨请求持久 | 整个路由段 | 时间到期 |

**边界与代价**：cacheComponents 下读取 cookies/headers 的缓存函数要用 `'use cache: private'`——按用户隔离，不能进共享缓存。升级 13→15 的最大工程风险是静默回退（1.3），升级审计时逐个 fetch 调用点过一遍。

---

## 3. Route Handlers：Web 标准端点

### 3.1 route.ts 约定与 HTTP 方法

**结论**：`route.ts` 是 App Router 里最低层的路由原语——用 Web 标准 `Request`/`Response` 写自定义 handler，不参与 layout 与客户端导航；它与 `page.tsx` 在同一段层级互斥（"Each route.js or page.js file takes over all HTTP verbs for that route"）。

```ts
// app/api/status/route.ts
export async function GET(request: Request) {
  return Response.json({ status: 'ok' });
}
```

**机制**：

- 支持 `GET`/`POST`/`PUT`/`PATCH`/`DELETE`/`HEAD`/`OPTIONS`；未定义的方法返回 405；未定义 `OPTIONS` 时 Next 自动实现并按其余方法给出 `Allow` 头；
- `request` 可标为 `NextRequest`（在 Web `Request` 上扩展 `cookies` 与解析好的 `nextUrl`），响应用 `NextResponse` 便于设头；
- 与 `page.js` 同段冲突（`app/page.js` + `app/route.js` ✗），放子段则合法（`app/api/route.js` ✓）——这也是把 API 挂到 `/api/*` 子树的习惯来源；
- handler 不在 React 组件树内，**不享受组件树的 fetch memoization**，缓存语义独立（3.3）。

**边界与代价**：route.ts 没有 layout、没有 loading、没有 Error Boundary——它就是纯端点；需要 UI 编排的内容请回到 page。

### 3.2 动态段与 params await

**结论**：动态段的 `params` 是 Promise（15.0 起，16 彻底移除同步访问），必须 `await`；类型由 `next typegen`/`next dev`/`next build` 生成，配合全局 `RouteContext` 助手拿到字面量安全类型。

```ts
// app/users/[id]/route.ts
export async function GET(_req: NextRequest, ctx: RouteContext<'/users/[id]'>) {
  const { id } = await ctx.params;    // 15 起必须 await
  return Response.json({ id });
}
```

**边界与代价**：漏 await 在 15 运行时拿到的是 Promise 对象、属性读取得 undefined（静默错误），16 移除同步访问后生成的 Promise 类型会在编译期暴露此类错误；query 参数在 handler 内走 `request.nextUrl.searchParams`，同样没有「同步 props」一说。

### 3.3 GET 缓存语义的版本演进：13 缓存 → 15 默认动态 → 16 显式

**结论**：GET Route Handler 的默认值走了「缓存 → 不缓存 → 显式声明」三段，方向与组件树内 fetch 完全一致：把缓存决定权从框架默认值还给代码中的显式声明。

| 版本 | GET Handler 默认 | opt-in 手段 |
| --- | --- | --- |
| 13.2 ~ 14 | 缓存（静态；handler 未使用 cookies/headers 等动态 API 时） | `dynamic = 'force-dynamic'` 转动态 |
| 15（官方版本表："The default caching for GET handlers was changed from static to dynamic"） | 不缓存 | `export const dynamic = 'force-static'` 开缓存 |
| 16 + cacheComponents | 请求时执行（"run at request time by default"）；不访问未缓存/运行时数据即可被预渲染 | handler 体内不能直接写 `use cache`，抽成辅助函数；"Cached responses revalidate according to cacheLife" |

**机制**：cacheComponents 模型下 GET handler 与 UI 路由同规则——预渲染在 handler 访问 `request.url`/`request.headers`/`request.cookies`/`request.body`、`cookies()`/`headers()`/`connection()` 或非确定性操作（如 `Math.random()`）时停止，退回请求时渲染。

**边界与代价**：非 GET 方法（POST/PUT/…）**任何版本都不缓存**（官方原文 "Other supported HTTP methods are not cached"）——「写了 POST 却怀疑被缓存」的排查方向应该是代理/CDN 层而非 Next。

### 3.4 cookies/headers 与流式响应

**结论**：Route Handler 里读请求态走 `next/headers` 的 `cookies()`/`headers()`（15 起均需 await），写 `Set-Cookie` 用 `NextResponse` 或 `cookies().set`；流式响应用 Web `ReadableStream` 直出——AI/LLM 场景（token 逐段下发）是官方给的标准场景。

```ts
// app/api/chat/route.ts —— 流式响应示意
import { headers } from 'next/headers';

export async function POST(request: NextRequest) {
  const h = await headers();                       // 15 起 async
  const ua = h.get('user-agent');

  const stream = new ReadableStream({ /* async generator 逐块 push 编码后的 chunk */ });
  return new Response(stream);                     // Web 流直接作为响应体
}
```

**边界与代价**：handler 里访问任何请求态 API 都会（cacheComponents 下）阻止预渲染——「静态端点」与「读 cookies」互斥；流一旦开始就不能再改响应头（cookies 写入受同一 HTTP 约束，见 4.6）。

### 3.5 何时用 Route Handler 而非 Server Action

**结论**：判断标准就一条（引用 [React 专题 5.4](../react/ssr-and-server-components.md) 的口径）——**这个端点有没有第二个消费方**。Route Handler 是面向 HTTP 世界的门面：对外 API、webhook 回调、RSS/OG 元数据、代理第三方隐藏密钥、LLM 流式转发；Server Action 只服务自家 React 树。

| 场景 | 选 Route Handler | 选 Server Action |
| --- | --- | --- |
| 对外开放 API（多端/三方） | ✅（URL 契约、可版本化、可挂 CDN 缓存头） | ❌（引用随 Payload 下发，无法外发） |
| webhook 回调（Stripe/GitHub） | ✅（验签、任意 HTTP 方法、无需 body 解析配置） | ❌（没有稳定 URL 语义） |
| 自家 UI 的表单写入 | ❌（多一跳、无渐进增强、CSRF 自己做） | ✅（类型端到端 + 返回值 + 内置源校验） |
| 隐藏密钥的服务端代理 | ✅（客户端 fetch 本地路径，密钥留服务器） | ✅（同样可行，看是否需要 URL） |
| LLM/长任务流式 | ✅（`ReadableStream`/SSE 语义自由） | ❌（Action 响应被 Flight 流格式占用） |
| 超大请求体（文件上传） | ✅（Action 默认 1MB 上限，见 5.5） | ❌ |

**实践/追问**：两者可以混用——webhook 收到事件想立即刷新自家页面缓存，就在 Route Handler 里调 `revalidateTag(tag, 'max')`（4.5）；`middleware.ts` 这层网络边界（16 起改名 `proxy.ts`，转 Node.js 运行时）与 Route Handler 的分工见 [Proxy 与 Route Handlers 专题](proxy-and-route-handlers.md)。

---

## 4. Server Actions 工程化：写的默认答案

### 4.1 'use server' 两形式与执行模型

**结论**：Next.js 官方定义 Server Action 是 "a React Server Function invoked through React's action mechanisms, such as `<form action>`, `<button formAction>`, or a client-side transition"。`'use server'` 有两种放置形式：**async 函数体第一行**（单函数）与**模块顶部**（该文件所有导出都是 Action；要从 client 代码 import 就必须用模块级形式）。编译期框架把 client bundle 里的函数实现替换成「action ID + dispatcher」的引用，调用即 POST 回服务器。

```tsx
// app/actions/posts.ts —— 模块级：业务 Action 的推荐组织方式
'use server';

export async function createPost(formData: FormData) { /* ... */ }
export async function deletePost(id: string) { /* ... */ }
```

```tsx
// app/post-card.tsx —— 函数级：内联动作（闭包变量会被加密下发，见 5.5）
export function DeleteButton({ id }: { id: string }) {
  async function remove() {
    'use server';
    await db.post.delete({ where: { id } });
  }
  return (
    <form action={remove}>
      <button type="submit">删除</button>
    </form>
  );
}
```

**机制**（一次 Action 调用的完整链路）：

```mermaid
sequenceDiagram
    participant C as 客户端（React）
    participant S as 服务器（Next.js）
    C->>C: form 提交 / 事件里调用 Action 引用
    Note over C: bundle 里只有「action ID + dispatcher」，没有实现
    C->>S: POST：action ID + 序列化参数 + Origin 头
    S->>S: Origin 与 Host（或 X-Forwarded-Host）比对（5.4）
    S->>S: 执行函数体：鉴权 → 校验 → 写库 → 失效/重定向
    Note over S: cookies 写入或 updateTag 触发当前路由重渲染
    S->>C: 同一个 Flight 响应 = 返回值 + 重渲染后的当前路由 RSC Payload
    C->>C: useActionState 提交返回值；新 UI 以「seeded navigation」应用
```

官方口径：一次请求里 Action 与重渲染合并——"one HTTP request runs the action then re-renders the current route"，Flight 流同时携带 "The action's return value" 与 "A newly rendered RSC Payload for the current route, which the client commits as a seeded navigation"。这解释了 Action「写完即看到新 UI」的体验从哪来：不是客户端再发一轮导航请求，而是同一个响应顺手带了回来。

**边界与代价**：Action 只能是 async 函数；参数与返回值受 Flight 序列化白名单约束（函数/类实例不可跨边界，细则见 [React 专题 4.3/5.1](../react/ssr-and-server-components.md)）；未使用的 Action 会被 dead code elimination 从 client bundle 剔除——"unused Server Functions are stripped from client bundles so they have no public endpoint"，这是最小暴露面的免费收益。

### 4.2 form action 与渐进增强

**结论**：`<form action={serverAction}>` 在客户端 JS 尚未加载时也能工作——浏览器原生表单提交直达服务端端点；JS 加载后 React 接管为增强流（pending 态、乐观更新、返回值）。「最小交互闭环不依赖 bundle」是它与手写 AJAX 提交的本质区别。

```tsx
// app/new-post/page.tsx —— Server Component：无 JS 也可提交
import { createPost } from '@/app/actions/posts';

export default function NewPost() {
  return (
    <form action={createPost}>
      <input name="title" required />
      <textarea name="body" required />
      <button type="submit">发布</button>
    </form>
  );
}
```

**机制**：渐进增强路径下的重定向走 HTTP 语义——官方原话 "For progressive enhancement form submissions, it serves a 303 HTTP redirect response"（303 强制浏览器以 GET 跟随跳转，正确处理了 POST→GET 的语义转换）；JS 可用时 `redirect` 表现为客户端导航，无整页刷新。

**边界与代价**：无 JS 路径下 pending 态、乐观更新、`useActionState` 的返回值都不存在——渐进增强页面要保证「纯 HTML 提交 + redirect」也能完成业务闭环；`<button formAction>` 多提交目标在无 JS 时同样成立（原生 HTML 属性）。

### 4.3 Actions 三件套完整示例：发评论（乐观渲染 → 服务端校验 → 失败回滚）

**结论**：`useActionState`（返回值 + pending）、`useFormStatus`（子组件读父表单 pending）、`useOptimistic`（乐观值 + 自动回滚）各管一段，组合起来覆盖「提交一次写操作」的全部状态表达。API 层机制（async transition、乐观态的优先级）在 [React 19 专题](../react/react19-and-concurrency.md) 与 [React 总结 9.4/11.4](../react/summary.md)，下面给 Next.js 的完整落地。

```tsx
// app/actions/comments.ts —— 模块级 'use server'：本文件所有导出都是 Action
'use server';

import { z } from 'zod';
import { updateTag } from 'next/cache';
import { db } from '@/lib/db';
import { auth } from '@/lib/auth';

const CommentSchema = z.object({
  postId: z.string().min(1),
  body: z.string().trim().min(1, '评论不能为空').max(500, '最长 500 字'),
});

export type CommentResult = { ok: true } | { ok: false; error: string };

export async function createComment(formData: FormData): Promise<CommentResult> {
  const session = await auth();                        // ① 鉴权在函数体内（5.2）
  if (!session) return { ok: false, error: '请先登录' };

  const parsed = CommentSchema.safeParse({             // ② zod 只查形状（5.3）
    postId: formData.get('postId'),
    body: formData.get('body'),
  });
  if (!parsed.success) return { ok: false, error: parsed.error.issues[0].message };

  const post = await db.post.findUnique({ where: { id: parsed.data.postId } });
  if (!post || post.status !== 'published')            // ③ 状态按 ID 重读，不信客户端
    return { ok: false, error: '文章不存在或已下线' };

  await db.comment.create({
    data: { postId: parsed.data.postId, authorId: session.userId, body: parsed.data.body },
  });
  // ④ 立即失效（页面读评论的 use cache 函数已打上 cacheTag(`comments-${postId}`)），
  //    Action 响应将携带重渲染后的评论列表
  updateTag(`comments-${parsed.data.postId}`);
  return { ok: true };
}
```

```tsx
// app/blog/[id]/comment-thread.tsx —— client 组件
'use client';

import { useActionState, useOptimistic } from 'react';
import { createComment, type CommentResult } from '@/app/actions/comments';
import { SubmitButton } from './submit-button';

type Comment = { id: string; body: string; author: string; pending?: boolean };

export function CommentThread({ postId, comments }: { postId: string; comments: Comment[] }) {
  // 乐观层：在真数据之上叠加一条 pending 评论
  const [list, addOptimistic] = useOptimistic(
    comments,
    (cur, draft: string) => [
      ...cur,
      { id: `optimistic-${Date.now()}`, body: draft, author: '我', pending: true },
    ],
  );

  // 提交层：useActionState 提供返回值与 pending（其 action 天然运行在 transition 内）
  const [result, submit, isPending] = useActionState<CommentResult, FormData>(
    async (_prev, formData) => {
      addOptimistic(String(formData.get('body') ?? ''));   // 先乐观渲染
      return createComment(formData);                      // 后真实提交；失败 → 自动回滚
    },
    { ok: true },
  );

  return (
    <section>
      <ul>
        {list.map((c) => (
          <li key={c.id}>
            {c.body}
            {c.pending && <span>发布中…</span>}
          </li>
        ))}
      </ul>
      <form action={submit}>
        <input type="hidden" name="postId" value={postId} />
        <textarea name="body" maxLength={500} required />
        <SubmitButton>发布</SubmitButton>
      </form>
      {!result.ok && <p role="alert">{result.error}</p>}
    </section>
  );
}
```

```tsx
// app/blog/[id]/submit-button.tsx —— useFormStatus：子组件读父表单 pending
'use client';

import { useFormStatus } from 'react-dom';

export function SubmitButton({ children }: { children: React.ReactNode }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? '发布中…' : children}
    </button>
  );
}
```

**机制**（三段式如何闭环）：

1. **乐观渲染**：`addOptimistic` 必须在 action 内调用（这里就是 `useActionState` 的 action，运行于 transition）；乐观值是「action 进行期间的临时态」，叠加在真数据之上；
2. **服务端校验**：Action 内鉴权 → zod → 按 ID 重读状态 → 写库 → `updateTag` 立即失效；
3. **自动回滚**：action 结束时 React 丢弃乐观态、回到真值——**成败都会回滚**，差别在「真值是否接得住」：成功路径上 `updateTag` 让 Action 响应携带重渲染后的评论列表（官方口径 "Next.js re-renders the current route and sends the updated UI in the action's response, whether or not the route uses the tag"），`comments` prop 已含新评论，乐观项被无缝替换；失败路径上无失效、真值未变，乐观项消失，`result.error` 给出原因。**失败不抛错、走返回值**，是 `useActionState` 的推荐契约。

**边界与代价**：

- `useFormStatus` 必须渲染在 `<form>` 内部（读的是最近父表单的状态），放在表单外永远 pending=false；按钮深埋子树时用它免 props 钻透，按钮与表单同层时 `useActionState` 的 `isPending` 就够；
- 乐观项的 `id` 用时间戳在本例可行——key 只需在「乐观态存在期间」稳定，真实数据到达后整条替换；
- 乐观更新不承诺成功——用户看到「发布中…」期间导航走、或服务端超时，都以回滚收场，UI 必须有失败态。

**实践/追问**：为什么不用 try/catch 传错误？Action 抛出的自定义错误经网络序列化后到客户端只剩 message（还可能带堆栈泄漏风险）——返回判别联合（`{ ok, error }`）是更稳的契约；`redirect`/`notFound` 这类控制流异常除外（4.4）。

### 4.4 redirect 与 permanentRedirect：NEXT_REDIRECT 机制与 try/catch 陷阱

**结论**：`redirect()` 的实现是**抛出一个 `NEXT_REDIRECT` 控制流异常**（官方原话 "Invoking the redirect() function throws a NEXT_REDIRECT error and terminates rendering of the route segment in which it was thrown"），由框架捕获后转成跳转——因此它永远没有返回值（TS `never` 类型），且**必须放在 try 块外**，否则被自己的 catch 吞掉。

```tsx
'use server';
import { redirect } from 'next/navigation';
import { updateTag } from 'next/cache';

export async function createPost(formData: FormData) {
  const post = await db.post.create({ /* ... */ });
  updateTag('posts');                 // 失效调用放在 redirect 之前
  redirect(`/posts/${post.id}`);      // 此行抛 NEXT_REDIRECT，之后的代码不执行
}
```

```tsx
// ❌ 经典陷阱：catch 把控制流异常当业务错误吞掉，跳转静默失效
try {
  redirect('/dashboard');
} catch (e) {
  logger.error(e);
}
```

**机制**：

- 官方行为条款原文："In Server Actions and Route Handlers, redirect should be called **outside** the try block when using try/catch statements."——`finally` 同理会先于跳转执行，别在里面做依赖跳转的假设；
- 跳转类型：Server Action 内默认 `push`（其余场景默认 `replace`），可用 `RedirectType.push`/`replace` 显式指定（Server Component 中 type 参数无效果）；
- HTTP 语义：默认 307（保留请求方法；比 302 更符合预期——302 会把 POST 改写成 GET）；渐进增强表单提交发 303（强制 POST→GET）；`permanentRedirect` 对应 308 永久重定向；
- 流式场景：渲染已开始后再 redirect，只能注入 meta 标签由客户端执行跳转——这也是「重定向判断要放在取数之前」的原因；
- `notFound()` 同为控制流异常（404），try/catch 约束相同。

**边界与代价**：正因为 redirect 是异常，「跳转 + 返回值」不能兼得——需要带回结果时先返回数据、由客户端决定导航（`router.push`）；「失效调用写在 redirect 之后」是最常见 bug：那几行永远不会执行。

### 4.5 缓存失效与刷新：updateTag / revalidateTag / revalidatePath / refresh（16 口径）

**结论**：写操作之后让读操作看到新数据，是 Action 的闭环责任。16 的失效 API 按「失效强度 × 可调用位置」分成四个，选错强度是 16 迁移期最常见的新坑。

| API（16 基线） | 语义 | 可调用位置 | 客户端效果 |
| --- | --- | --- | --- |
| `updateTag(tag)` | **立即过期**：下一次读等待新数据（read-your-own-writes，"expiring and immediately reading fresh data"） | 仅 Server Actions（"cannot be used in Route Handlers, Client Components, or any other context"） | 响应携带当前路由重渲染；并清掉所有预取路由与往返导航的客户端缓存（不限该标签） |
| `revalidateTag(tag, profile)` | **SWR**：先回 stale、后台再验证；`'max'`（一年窗口）为官方推荐值 | Server Functions + Route Handlers | `expire` 非 0 时**不**触发重渲染与客户端清缓存；`{ expire: 0 }` 在 Action 内等价 updateTag 效果 |
| `revalidatePath(path, type?)` | 按路径失效（page/layout 粒度；layout 会连同其下嵌套布局与页面） | Server Functions + Route Handlers | Server Function：正在看的 UI 立即更新；Route Handler：**下次访问该路径才失效** |
| `refresh()` | 只刷新**未缓存**数据，完全不碰缓存 | 仅 Server Actions | 轻量「重跑动态部分」 |

**机制**：

- 标签要先打上：`fetch(url, { next: { tags: ['posts'] } })`，或 `'use cache'` 函数内 `cacheTag('posts')`；
- `revalidateTag` 的单参数形式**已废弃**（16 起，行为等同 `{ expire: 0 }`）——迁移口诀：「Action 内要读自己写的用 `updateTag`；webhook/API 侧或要 SWR 用 `revalidateTag(tag, 'max')`」；
- SWR 的再验证由**下一次请求**触发（官方原话 "A revalidation is triggered by a request, not by the revalidateTag call"），所以内容型失效（博客、商品目录）适合 `revalidateTag`，用户自己刚写的操作适合 `updateTag`；
- 与 redirect 的配合顺序：失效 API "none of these throw"（不像 redirect 那样抛异常），可以正常拿到返回值，但放在 `redirect` **之前**才保证目标页拿到新数据（4.4）。

**边界与代价**：`updateTag`/`revalidateTag(expire: 0)` 的客户端副作用很强——清掉**所有**预取路由的客户端缓存，后续导航重新拉取；高频写操作（点赞、浏览计数）用它会让预取缓存反复失效。这类「写后不强求立刻可见」的场景应该用 `revalidateTag(tag, 'max')` 甚至不主动失效，靠下次导航自然更新。

### 4.6 cookies：Action 内可写与版本差异

**结论**：`cookies()`（`next/headers`）15 起是 async API（`await cookies()`）；读取在 Server Components / Server Functions / Route Handlers 均可，**写入只在 Server Functions（Action）与 Route Handlers**——官方原话 "Setting cookies is not supported during Server Component rendering"。

```tsx
'use server';
import { cookies } from 'next/headers';

export async function setTheme(theme: string) {
  const store = await cookies();               // 15 起必须 await（14 为同步 API）
  store.set('theme', theme, { path: '/', maxAge: 60 * 60 * 24 * 365 });
}
```

**机制与版本差异**：

- 14→15 的行为差异点是 **API 从同步变异步**（官方版本表："cookies is now an async function. A codemod is available"；15 内同步访问暂兼容、已标记将来废弃）。「Action 内可写」自 Server Actions 引入即支持，两版一致；
- 写入限制来自 HTTP 而非框架："HTTP does not allow setting cookies after streaming starts, so you must use .set in a Server Function or Route Handler"——流开始后响应头已发出；
- 在 Action 里 set/delete 后，Next 把「新 UI + 新数据」装进同一响应（官方口径 "The UI is not unmounted, but effects that depend on data coming from the server will re-run"）；要让**缓存**数据也刷新，还需在函数里调 `revalidatePath`/`revalidateTag`；
- `delete` 有同域/同协议约束；`path` 是唯一有默认值的选项（默认 `/`）。

**实践/追问**：session 类 cookie 在登录 Action 里写——「登录后首页立即变登录态」不需要 `router.refresh()`：响应已携带重渲染后的 UI。`router.refresh()` 与失效 API 的区别（前者不清服务端缓存）见 [缓存系统详解](caching-system.md)。

### 4.7 客户端调度模型：单 Action 串行与幂等边界

**结论**：Next.js 客户端把 Server Actions **串行派发**——官方原话 "Next.js dispatches Server Actions one at a time per client... do not rely on Promise.all to parallelize Server Actions from the client"；且串行只是客户端派发器的属性——"The server does not queue Server Actions"：服务端不排队，也不提供幂等保证。

**机制**：连续触发三个 Action，第二个等第一个完成、第三个等第二个——这消除了「双击按钮发出两个竞态写请求」这类客户端竞态。但**串行 ≠ 幂等**：

| 风险 | 串行派发能否防住 | 对策 |
| --- | --- | --- |
| 同一组件双击连点 | ✅（第二个排队等待） | 仍建议 pending 时 disable（更清晰的 UX，也防未来行为变化） |
| 重试/超时后的重复提交 | ❌ | 数据库唯一约束（幂等 token 列 + unique index） |
| 多标签页/多设备并发 | ❌ | 同上 + 乐观锁（版本号/条件更新） |
| 脚本直打端点重放 | ❌ | 鉴权 + 限流 + 关键写操作审计 |

**实践/追问**：官方文档没有提供幂等机制（指南对失败的建议只是 "Surface the error as a retry path in the UI rather than a hard failure"）——工程上把「写操作设计成可安全重试」当作默认要求：要么天然幂等（upsert），要么带幂等键。支付类操作尤其如此。

---

## 5. 安全：每个 Action 都是公网端点

### 5.1 威胁模型：参数完全客户端可控

**结论**：官方口径一句话——"Treat every action as an untrusted entry point."。Action 的执行入口是公网 POST 端点，参数来自 HTTP 请求体，「谁在 UI 里点了什么」完全不可信；安全标准与写 public API 相同，不因为「函数长得像内部调用」而打折。

**机制**（攻击面拆解）：

| 攻击面 | 意味着什么 |
| --- | --- |
| 参数伪造 | 客户端可以把 `price: 0`、`role: 'admin'`、别人的 `postId` 直接写进请求 |
| 越权（IDOR） | 不校验行归属，拿到任意 ID 就能读改删别人的数据 |
| 端点枚举 | action ID 随 Payload 下发、对客户端可见，脚本可枚举调用未在当前 UI 暴露的 Action |
| 返回值泄漏 | 返回原始 DB 记录会把内部字段（哈希、内部价格）送进公网响应 |

**边界与代价**：bundle boundary（server 代码不进 bundle）防的是**泄漏**，防不了**伪造请求**——两道边界别混（概念全景见 [React 专题 8.3](../react/ssr-and-server-components.md)）。

### 5.2 鉴权在函数体内：渲染期门禁不是边界

**结论**：每个 Action 函数体的第一段业务代码应该是会话校验。官方对「只在已登录页才渲染按钮」这类做法的评价是——"Render-time gating (only rendering a form on an authenticated page) is not a security boundary, because requests can be sent without going through the UI."：不渲染按钮挡不住 curl。

```tsx
'use server';
export async function deleteComment(formData: FormData) {
  const session = await auth();
  if (!session) return { ok: false, error: '请先登录' };   // 函数体内显式鉴权

  const id = String(formData.get('id'));
  const comment = await db.comment.findUnique({ where: { id } });
  if (!comment || comment.authorId !== session.userId)      // 行归属校验：防 IDOR
    return { ok: false, error: '无权删除' };

  await db.comment.delete({ where: { id } });
  updateTag(`comments-${comment.postId}`);
  return { ok: true };
}
```

**边界与代价**：鉴权材料是 session，session 在 cookie 里——`cookies()` 在渲染期与 Action 内都可读，材料总是拿得到，没有理由跳过。错误信息面向用户不面向攻击者：不回显 SQL、内部路径与堆栈。

### 5.3 输入校验：zod 只查形状，归属要按 ID 重读

**结论**：官方对 schema 校验的定位极其清晰——"Schema validation (zod or similar) only checks the shape of the input. A well-formed Item object can still refer to a row the caller does not own."；正确姿势是 "Send a reference (typically an ID) plus the user's change, and re-read the rest from a trusted source using the session."。

| 层 | 防什么 | 手段 |
| --- | --- | --- |
| 形状校验 | 类型、长度、格式 | zod/valibot 在 Action 入口 `safeParse` |
| 归属校验 | 操作对象是否属于调用者 | 按 ID 从 DB 重读 + 与 session 比对 |
| 内容信任 | 价格/角色/库存等敏感字段 | **绝不从请求收**，服务端按 ID 重读权威值 |

**实践/追问**：反例——把 `{ id, title, price }` 整个收下来直接 update；正例——只收 `{ id, title }`，price 从 DB 读。一句话记忆点：**收引用 + 收变更，其余服务端重读**。

### 5.4 CSRF：内置 same-origin 校验的机制与边界

**结论**：Next.js 为 Server Actions 内置了源校验——官方原话 "The request's Origin is compared to the Host (or X-Forwarded-Host). Mismatches are rejected."。恶意站点诱导用户浏览器发起跨站 POST 时，浏览器携带的 Origin 与目标 Host 不同，请求被拒。这项保护默认开启、无配置。

**机制与边界**：

| 边界情形 | 说明 |
| --- | --- |
| 代理/CDN 改写 Host | 需配置 `experimental.serverActions.allowedOrigins`，否则合法请求会被拒 |
| 依赖浏览器行为 | 防护建立在「浏览器在跨站 POST 时如实携带 Origin」上——对非浏览器客户端（脚本直打）无效，那是鉴权与限流的职责 |
| 同站重放 | Origin 校验挡的是跨站伪造，不挡已认证用户/同站脚本的有意重复请求（幂等对策见 4.7） |
| Route Handler | **没有**这层内置校验——webhook 验签、CORS、token 由你自己做（3.5 的代价面） |

**边界与代价**：不要把「Next 帮我防了 CSRF」扩大成「Action 天然安全」——它只覆盖跨站伪造这一个面；鉴权、归属校验、限流、幂等仍要自己做。

### 5.5 其余边界：1MB body、返回值收敛、闭包加密与 ID 轮换

**结论**：Action 还有四个容易被忽视的工程边界，逐条有明确对策：

| 边界 | 事实（官方口径） | 对策 |
| --- | --- | --- |
| 请求体上限 | "Action requests are capped at 1MB by default" | 大文件/长文本走 Route Handler（可流式） |
| 返回值泄漏 | "Action returns are serialized to the client. Shape them to what the UI renders, not raw database records." | 返回判别联合/DTO，不返回 ORM 行对象 |
| 闭包变量 | "Variables captured by an inline action are encrypted before being sent to the client."（多实例需统一 `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`） | 敏感值不放进闭包——按 ID 服务端重读（5.3） |
| action ID 轮换 | ID 最多每 14 天轮换一次（源码未变也换），旧客户端报 "Failed to find Server Action" | 部署后引导刷新；监控对该报错单独分类 |

**边界与代价**：闭包加密防的是网络明文暴露，不是「可以把密钥写进闭包」的许可——密钥随部署产物分发，见码即见钥；它真正解决的是内联 Action 捕获的引用参数（如行 ID）不宜明文进 bundle 的问题。

### 5.6 幂等与重放（实践综述）

**结论**：把 4.7 与 5.4 合起来看，Server Actions 的重放防护 = **内置源校验（挡跨站）+ 你的幂等设计（挡同站重复）+ 你的限流（挡脚本）**；三层各挡一类，缺任何一层都别宣称「写接口安全」。

**实践清单**：

1. 写操作入口统一返回 `{ ok, error }`，错误信息不泄漏内部细节；
2. 关键写操作（支付、扣库存）数据库层兜底：唯一约束、条件更新（`WHERE version = ?`）；
3. 对 `Failed to find Server Action`、405、Origin 拒绝分别建监控指标——它们分别指向「部署错位」「扫描」「伪造」三类流量；
4. 团队规范把「每个 Action 第一段是 auth + safeParse」写成 review 硬规则。

---

## 6. 模式与选型：Query、SWR 与 REST 的并存

### 6.1 TanStack Query 与 RSC 的衔接

**结论**：RSC 与 TanStack Query 的地盘划分（[React 专题 6.4](../react/ssr-and-server-components.md) 已给表）：服务端数据的**首屏获取**归 Server Component，**交互期获取**（分页、筛选、轮询、失效重试）归 Query。衔接的最小模式是 `initialData`：server 取数 → props 注入 → Query 接管后续。

```tsx
// app/dashboard/page.tsx —— 首屏走 server（快、不进 bundle）
import { getStats } from '@/lib/queries';
import StatsPanel from '@/ui/stats-panel';

export default async function Page() {
  const stats = await getStats();
  return <StatsPanel initial={stats} />;
}
```

```tsx
// ui/stats-panel.tsx —— 交互期（轮询）归 Query
'use client';
import { useQuery } from '@tanstack/react-query';

export default function StatsPanel({ initial }: { initial: Stats }) {
  const { data } = useQuery({
    queryKey: ['stats'],
    queryFn: fetchStats,
    initialData: initial,          // 首帧直接有数据，不发首请求
    refetchInterval: 30_000,       // 轮询：Query 的强项，server 直连没有
  });
  return <StatsView data={data} />;
}
```

**机制与边界**：

- 多 query/复杂树用 `dehydrate`/`hydrate` API（server 上建好 client 缓存快照整体下发）；`initialData` 适合单块数据；
- 官方对客户端库的定位："A community library like SWR or React Query... have their own semantics for caching, streaming, and other features"——框架不重复造这层；
- Query 缓存与 Next 服务端缓存是两套体系：前者在浏览器内存、随页面生命周期；后者在服务器、靠 `use cache`/失效 API 管理，互不感知。写操作想同时刷新两侧：Action 内 `updateTag` + 客户端 `queryClient.invalidateQueries`。

### 6.2 SWR / 轮询场景的判断

**结论**：出现以下任一信号，就该把这块数据从 server 直连迁到 Query/SWR：交互期**反复**取同一 key、需要**轮询/焦点重取**、需要**无限滚动**、需要读侧**乐观更新**（点赞数 +1）。

| 信号 | 用什么 |
| --- | --- |
| 首屏一次性渲染 | Server Component 直连（2.1） |
| 搜索/筛选联动、tab 切换 | Query（key 随参数变化，缓存 + 去重免费） |
| 实时仪表盘、通知列表 | Query `refetchInterval` 或 SWR `refreshInterval` |
| 无限滚动 | `useInfiniteQuery`（Query） |
| 消息/协作文档 | WebSocket/SSE（Route Handler 或独立服务），HTTP 取数只做初始化 |

### 6.3 与 REST/GraphQL 并存的判断标准

**结论**：Server Actions 替代的是「自家 UI 专用的 BFF 端点」，对外 API 依然走 REST/GraphQL——判断标准就一条（[React 专题 5.4](../react/ssr-and-server-components.md)）：**这个端点有没有第二个消费方**。第二个消费方出现（小程序、开放平台、第三方集成）的那天，就该把该能力沉到 Route Handler 或独立服务，Action 直接调它即可（Action 里可以 fetch 自己的 BFF）。

**实践/追问**：两个反模式——「为了将来可能的多端」提前给所有内部操作写 REST（第二消费方是假设不是需求，先付了契约维护成本）；以及把对外 API 用 Action 凑合（契约不可版本化、无法挂 CDN 缓存头）。两者并存、按消费方分界，是当前 Next.js 全栈项目的常态。

### 6.4 选型总表

| 需求 | 位置 | 工具/约定 | 失效/缓存 |
| --- | --- | --- | --- |
| 首屏读（列表/详情/聚合） | Server Component 直连 | async/await + ORM/fetch + Suspense | `use cache` + `cacheTag`；写侧 updateTag |
| 自家 UI 写操作 | Server Action | 模块级 'use server' + zod + 函数体内鉴权 | updateTag / revalidatePath |
| 对外 API / webhook | Route Handler | route.ts + Web Request/Response + 自管鉴权验签 | revalidateTag(tag, profile) |
| 交互期读（筛选/分页/轮询） | Client 组件 | TanStack Query（initialData 衔接） | Query 缓存 + invalidateQueries |
| 大文件上传 / LLM 流式 | Route Handler | `ReadableStream` | 不缓存 |
| 登录态/偏好写入 | Server Action | `cookies().set` | 响应自动携带新 UI |

---

## 7. 高频追问集

**Q1：Server Action 和 API 路由（Route Handler）怎么选？**
期望答案：判断标准是「第二个消费方」。只被自家 React 树消费的写操作 → Action（类型端到端、渐进增强、内置源校验、单响应带回新 UI）；对外 API、webhook、需要独立 URL/HTTP 缓存语义/流式 → Route Handler。两者并存不冲突，Action 里也能 fetch 自己的 BFF。

**Q2：useOptimistic 什么时候回滚？失败也会回滚吗？**
期望答案：action 结束（无论成败）React 都丢弃乐观态、回到真值——回滚是无条件且自动的。成败的差别在「真值是否接得住」：成功时失效 API（如 updateTag）让 Action 响应携带含新数据的重渲染，真值里已有乐观项对应的内容（无缝替换）；失败时无失效、真值未变，乐观项消失，用返回的 error 展示失败态。所以「失败回滚」不是一段特殊代码，是乐观态生命周期 + 服务端失效的合成结果。

**Q3：Action 里 redirect 为什么不能被 try/catch 包住？**
期望答案：redirect 的实现是抛出 `NEXT_REDIRECT` 控制流异常、由框架捕获转成跳转；包进 try 会被自己的 catch 吞掉，跳转静默失效。官方行为条款明确 "redirect should be called outside the try block when using try/catch statements"；同理失效调用要放在 redirect 之前（异常抛出后代码不执行）。加分点：Action 内默认 push、渐进增强表单 303、其余 307 保留请求方法、permanentRedirect 308。

**Q4：GET 数据用 Route Handler 还是 Server Component 直连？**
期望答案：自家 UI 的读直接在 Server Component 里 await——Route Handler 中转是 Pages Router 时代的惯性，白多一跳，还失去组件树的请求级去重。需要独立 URL（对外/webhook/RSS/OG）、要给第三方消费、或客户端 fetch 要隐藏密钥时才写 Route Handler。加分点：GET Handler 的缓存默认值 15 起已反转为动态，16 起与 UI 路由同模型。

**Q5：升级 Next 15/16 后页面为什么变慢了？**
期望答案：13~14 依赖「fetch/GET Handler 默认缓存」的页面，升级后静默回退为每请求取数——不报错、只变慢。迁移清单：审计全部 fetch 调用点、显式声明 `force-cache`/`use cache`、用构建产物核对哪些路由仍是静态；16 的 cacheComponents 把段配置（dynamic/revalidate/fetchCache）换成 `use cache` 体系。

**Q6：Server Action 的参数能信任吗？zod 校验了还不够吗？**
期望答案：不能信任——官方原话 "Arguments to Server Functions are fully client-controlled"（React 层口径）。zod 只查形状，"A well-formed Item object can still refer to a row the caller does not own"；所以是三件套：鉴权（函数体内 session 校验）→ 形状校验（zod）→ 归属/内容校验（按 ID 从 DB 重读权威值，敏感字段绝不从请求收）。

**Q7：连续快速触发三个 Action 会并行吗？后果是什么？**
期望答案：不会——客户端派发器逐个串行派发（第二个等第一个完成），这是客户端属性，服务端不排队。后果：① 客户端不产生写竞态，但也不能指望 Promise.all 加速 Action；② 串行 ≠ 幂等，重试/多标签页/脚本重放仍会重复执行，关键写操作要有 DB 层幂等（唯一约束/幂等键/条件更新）。

**Q8：cookies().set 在哪些位置能用？14→15 变了什么？**
期望答案：写只能在 Server Functions（Action）与 Route Handlers；Server Component 渲染期只读——"Setting cookies is not supported during Server Component rendering"，且 HTTP 不允许流开始后再写响应头。14→15 的差异是 API 同步变异步（`await cookies()`），「Action 内可写」两版一致。加分点：Action 内 set/delete 后同一响应携带重渲染 UI，无需客户端再刷新。

**Q9：updateTag、revalidateTag(tag,'max')、revalidatePath 怎么选？**
期望答案：用户刚写的操作（要立刻看到自己改的内容）→ `updateTag`（仅 Action 可用，立即过期、下一次读等新数据）；webhook/Route Handler 侧或内容型失效（容忍短暂陈旧换吞吐）→ `revalidateTag(tag, 'max')`（SWR，先回旧值后台再验证）；只想按页面路径失效、不想建标签体系 → `revalidatePath`。16 起单参数 revalidateTag 已废弃。注意 updateTag/expire:0 的副作用是清所有预取路由的客户端缓存，高频写慎用。

**Q10：生产环境报 "Failed to find Server Action" 是什么问题？**
期望答案：客户端 bundle 与服务端部署错位——action ID 最多每 14 天轮换一次（源码未变也换），服务端重新部署后，旧标签页带着已轮换的 ID 调用即报此错。对策：部署后引导刷新、监控对该错误单独分类、升级期间提示用户刷新。

---

## 8. 参考资料

**Next.js 官方文档（本文 API 行为的主要核验来源）**

- 取数（Server Components / 并行 / 流式 / Promise 下发 / preload）：<https://nextjs.org/docs/app/getting-started/fetching-data>
- Server Actions 指南（执行模型、调度、安全、CSRF）： <https://nextjs.org/docs/app/guides/server-actions>
- Route Handlers（约定/方法/缓存）：<https://nextjs.org/docs/app/getting-started/route-handlers>
- route.js 文件约定（版本演进表、流式、params）： <https://nextjs.org/docs/app/api-reference/file-conventions/route>
- `redirect`（NEXT_REDIRECT、try/catch 条款、307/303/308）： <https://nextjs.org/docs/app/api-reference/functions/redirect>
- `updateTag` / `revalidateTag` / `revalidatePath`（16 失效语义）：<https://nextjs.org/docs/app/api-reference/functions/updateTag>、<https://nextjs.org/docs/app/api-reference/functions/revalidateTag>、<https://nextjs.org/docs/app/api-reference/functions/revalidatePath>
- `cookies`（异步化版本表、读写位置约束）： <https://nextjs.org/docs/app/api-reference/functions/cookies>
- Next.js 16 发布公告（2025-10-21；cacheComponents / updateTag / revalidateTag 双参 / proxy.ts）： <https://nextjs.org/blog/next-16>
- Next.js 16.4（2026-10-06；Cache Components 全量推荐、create-next-app 默认开启、宣布 17 成为默认）： <https://nextjs.org/blog/next-16-4>
- 支持策略（Active LTS / Maintenance LTS）： <https://nextjs.org/support-policy>
- Backend-for-Frontend 指南： <https://nextjs.org/docs/app/guides/backend-for-frontend>

**React 侧（协议层与 Actions API 口径，本文不重复）**

- [SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md)：第 4 章序列化白名单、第 5 章 Server Functions 协议、8.3 安全边界
- [React 19 与并发特性](../react/react19-and-concurrency.md)：Actions / useActionState / useOptimistic 机制
- react.dev：[`'use server'`](https://react.dev/reference/rsc/use-server)、[`useActionState`](https://react.dev/reference/react/useActionState)、[`useFormStatus`](https://react.dev/reference/react-dom/hooks/useFormStatus)、[`useOptimistic`](https://react.dev/reference/react/useOptimistic)

**兄弟专题**：[Next.js 常见面试题总结](summary.md)、[缓存系统详解](caching-system.md)、[渲染策略详解](rendering-strategies.md)、[Server 与 Client 边界](server-client-boundary.md)、[Proxy 与 Route Handlers](proxy-and-route-handlers.md)

**核验说明**：本文 API 行为对照 nextjs.org/docs/app（fetching-data、guides/server-actions、getting-started/route-handlers、api-reference/file-conventions/route、functions/redirect、functions/updateTag、functions/revalidateTag、functions/revalidatePath、functions/cookies、blog/next-16、blog/next-16-4、support-policy）核实于 2026-11-30；`useActionState`/`useFormStatus`/`useOptimistic` 的机制口径引自 react.dev 与本仓库 React 专题，未在 Next.js 侧单独重验；`experimental.serverActions.allowedOrigins` 与 `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` 出自 Server Actions 指南原文，其配置项命名以对应版本文档为准。

---

## 附：一页速记

**取数位置**

1. 三个候选：Server Component 直连（读的默认）、Server Action（写的默认）、Route Handler（有第二个消费方/要独立 URL 才出场）；交互期反复取数交给 Query/SWR。
2. waterfall 解法 = 分离「发起」与「等待」：Promise.all（关键路径）/ allSettled（旁路）/ Promise 下发 + `use()` + Suspense（慢取数摘出渲染路径）/ preload 提前发起。
3. 请求内去重（fetch memoization / React.cache）与跨请求缓存（use cache）是两回事；升级 15/16 的最大风险是依赖旧默认缓存而静默回退。

**Route Handlers**

4. route.ts 与 page.tsx 同段互斥；七种方法，未定义 405、OPTIONS 自动实现；不参与 layout/导航、不享受组件树去重。
5. params 是 Promise（15 起），必须 await；`RouteContext<'/users/[id]'>` 类型助手配 typegen。
6. GET 缓存演进：13 缓存 → 15 默认动态（`force-static` 开缓存）→ 16 与 UI 路由同模型（`use cache` 要抽函数）；非 GET 从不缓存。

**Server Actions**

7. 'use server' 两形式（函数级/模块级）；编译期把实现换成 action ID + dispatcher，调用即 POST；响应 = 返回值 + 当前路由重渲染。
8. form action 无 JS 可用（渐进增强、303 跳转）；useActionState 管返回值 + pending；useFormStatus 是 form 子组件读 pending；useOptimistic 乐观态在 action 结束时无条件回滚，成败差别在失效与否。
9. redirect 抛 NEXT_REDIRECT：try/catch 外调用、失效先于 redirect；307 保方法、渐进增强 303、permanentRedirect 308。
10. 失效四件套（16）：updateTag（Action 专属、read-your-writes）/ revalidateTag(tag, profile)（SWR，'max' 推荐）/ revalidatePath（按路径）/ refresh（只刷未缓存）；单参 revalidateTag 已废弃。

**安全**

11. "Treat every action as an untrusted entry point"：鉴权在函数体内，渲染期门禁不是边界；zod 只查形状，归属按 ID 重读，敏感字段不从请求收。
12. 内置 CSRF = Origin 与 Host（或 X-Forwarded-Host）比对；挡跨站伪造，不挡同站重放与脚本直打；代理改写 Host 要配 allowedOrigins。
13. 其他边界：1MB body 上限、返回值别回 DB 原始记录、闭包加密不是放密钥的许可、action ID 14 天轮换（"Failed to find Server Action"）。
14. 客户端串行派发 ≠ 服务端幂等：写操作按「可安全重试」设计（唯一约束/幂等键/条件更新）。

**一句话**

> 取数与写入的位置选择，本质是在「数据消费方有几个、首屏要快还是交互要顺、信任边界画在哪」三个问题上做交换——Server Component 直连、Server Actions、Route Handler 各占一格，把格子的边界讲清楚，Next.js 全栈的数据层面试题就答完了。
