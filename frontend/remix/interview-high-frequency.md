# Remix 高频面试题速记（80% 面试场景）

> 一句话定位：把 Remix 面试里真正会被追问的 17 道题压成一页结论——只覆盖约 80% 面试场景的高频题，面试前 15 分钟速览用；完整深挖版见 [summary.md](summary.md)。

预计阅读时间：大约 15 分钟

## 高频考点速查表

| 考点 | 一句话答案（可直接背） | 常见追问方向 |
| --- | --- | --- |
| Q1 · 现在说 Remix 指什么 | 三个：v2 已 EOL、RR7 是继任、Remix 3 不用 React | 简历怎么写、三个包名 |
| Q2 · Remix 的核心哲学 | Web 标准、渐进增强、server-first、URL 即状态，四条能推出所有 API | 举例落地、2026 是否成立 |
| Q3 · 和 React Router 7 什么关系 | RR7 就是原计划作为 Remix v3 发布的内容；v2 存量迁 RR7，概念不换 | 迁移步骤、RR8 变化 |
| Q4 · 嵌套路由解决什么 | URL 每段对应组件树、数据树、错误单元，子导航只换子树 | 与 Next layout 差异、Outlet |
| Q5 · loader 什么时候执行 | 文档请求、客户端导航、action 后重验证、手动 revalidate，同刻并行 | 能否互相依赖、single fetch |
| Q6 · loader 的服务端边界 | 只在服务端跑、不进 bundle；不能碰浏览器 API，返回值要可序列化 | 密钥是否安全、类型丢失 |
| Q7 · 快速导航的竞态怎么处理 | 新导航自动 abort 旧 loader 请求，只渲染最新意图的数据 | AbortController、fetcher 并发 |
| Q8 · action 与提交后行为 | 仅非 GET；提交后默认重验所有活跃 loader，可精细豁免 | 页面没刷新怎么查、redirect |
| Q9 · Form 和 fetcher 怎么选 | Form 改 URL；fetcher 不改 URL 可并发；useSubmit 编程式 | 行内点赞、并发竞态 |
| Q10 · 没有 JS 表单还能用吗 | 能，原生 POST 到该路由 action 端点，水合后升级为局部提交 | 覆盖边界、怎么验证 |
| Q11 · 乐观 UI 怎么做 | 用 formData 先渲染预期值，revalidation 后换真值 | React 19 useOptimistic、适用场景 |
| Q12 · SSR 管线与水合 | 适配器→并行 loader→服务端渲染→HTML 内嵌数据→水合 | mismatch 排查、HydrateFallback |
| Q13 · 为什么演进到 single fetch | 导航数据合并成单请求加 turbo-stream 序列化，RR7 起默认 | 与 middleware 关系、流式边界 |
| Q14 · 错误边界怎么工作 | 最近一个有边界的路由接住、父布局存活，按状态码或异常分两类渲染 | 404 状态码、拿不到 loaderData |
| Q15 · 缓存与 session 怎么做 | headers 声明 Cache-Control 交 CDN；session 纯函数存储 | deepest-wins、CSRF |
| Q16 · 和 Next.js 最大分歧 | 数据心智：路由即 HTTP 端点且不内建缓存，对比 RSC 加多层缓存 | 缓存模型、部署绑定 |
| Q17 · 什么场景不用 Remix | 重交互仪表盘、客户端 JS 要极致小、只想用 Vercel 全家桶 | 那什么时候用、存量怎么办 |

## 高频问答

### 一、开场定位：先把「Remix」这个词说准

#### Q1. 2026 年说「Remix」，到底指哪一个？

**一句话结论**：现在必须先分三个：Remix v2 是已 EOL 的经典框架，React Router 7+ Framework Mode 是它的继任者，Remix 3 是不基于 React 的新框架。

**展开要点**：

- v2 最终维护线 2.17.x，2026-06-17 随 RR8 发布同日 EOL，不再有安全更新。
- RR7 于 2024-11-22 发布，官方定位「原计划作为 Remix v3 发布」。
- Remix 3 走 web primitives、单依赖，3.0.0 于 2026-10-01 稳定。
- 包名记忆：`@remix-run/*` → `react-router` / `@react-router/*` → `remix`。
- 边界：简历只写「Remix」不写版本是高风险，面试官可能默认你在说已 EOL 的 v2。

**常见追问**：

- 追问：简历上怎么写最稳？→ 应对：写「React Router 7 Framework Mode（原 Remix）」，别只写 Remix。
- 追问：被问 Remix 3 要不要跟？→ 应对：明说不基于 React、是另一条技术栈，React 团队优先 RR7/8。
- 追问：为什么 Remix 3 也叫 Remix？→ 应对：官方把名字留给新框架，v2 的后继是 RR7/8；先说清这点就不乱。

#### Q2. Remix 的设计哲学是什么？能推出哪些 API？

**一句话结论**：四条：Web 标准、渐进增强、server-first、URL 即状态；面试里任何 Remix 特性都能回溯到它们。

**展开要点**：

- Web 标准：表单、HTTP 缓存、Fetch、URL 直接当骨架。
- 渐进增强：JS 没加载，表单仍是能提交的原生表单。
- server-first：取数与变更默认放服务端，客户端只做增强。
- URL 即状态：筛选、分页、Tab 进查询参数，可分享可回退。
- 最容易被忽略的是 URL 即状态：状态塞进 useState，可分享与可恢复立刻消失。

**常见追问**：

- 追问：这套哲学在 2026 年还成立吗？→ 应对：被 RR7/8 继承；Remix 3 放弃的是 React 这层载体，不是哲学。
- 追问：举一个落到代码的例子？→ 应对：`headers` 导出就是把缓存决策交回 HTTP，而不是框架自造缓存。
- 追问：哪一条最容易在项目里破功？→ 应对：渐进增强，表单一旦依赖 JS 状态就退化，守住 Form 语义才不破。

#### Q3. Remix 和 React Router 7 是什么关系？存量 v2 怎么办？

**一句话结论**：RR7 就是把 Remix 并回 React Router 的产物，是 v2 的继任者；存量 v2 应迁 RR7，别等 Remix 3。

**展开要点**：

- v2 已 EOL，停在原地不是选项，风险在安全不在功能。
- 迁移三步：开齐 future flags、跑官方 codemod、改 import 与构建配置。
- 概念不换：loader/action/Form/fetcher 全部保留。
- 迁完拿到 typegen、显式 `routes.ts`、middleware。
- 对应关系：`json` 改成直接返回普通对象，`useLoaderData` 类型由 typegen 推。

**常见追问**：

- 追问：v2 和 RR7 差在哪？→ 应对：包名、路由表、middleware 与类型；数据模型没变，所以叫 non-breaking。
- 追问：RR8 又改了什么？→ 应对：年度 major、ESM-only、middleware 默认开，基线 Node 22.22+/React 19.2.7+/Vite 7+。
- 追问：迁移要停机吗？→ 应对：不用，官方定位非破坏升级，可以分模块推进，先开 flag 消化行为差异。

### 二、路由与数据：loader 为什么是核心

#### Q4. 嵌套路由到底解决了什么问题？

**一句话结论**：URL 每一段对应一个路由模块，模块同时是数据单元、UI 单元、错误单元，三层靠 `Outlet` 对齐。

**展开要点**：

- 从 `/concerts/a` 到 `/concerts/b`，父布局不重挂、父 loader 不重跑。
- 子导航只替换子树，这是「切页不闪」的第一原因。
- `useOutletContext` 负责下发非数据依赖。
- 错误与 pending 状态都是路由级，只影响对应分支。
- 索引路由 `_index` 是父路由的默认子页面，自己不占 URL 段。

**常见追问**：

- 追问：和 Next.js 的 layout 嵌套有什么区别？→ 应对：Remix 每段有显式 loader/action 生命周期；Next 的数据内嵌在组件树里。
- 追问：父路由一定要有 loader 吗？→ 应对：不一定要，没有数据诉求就只当布局，别为了「对齐」硬加。
- 追问：pathless layout 用来干嘛？→ 应对：`_auth.login.tsx` 这类共享布局但不进 URL 的段，登录页最典型。

#### Q5. loader 什么时候执行？为什么能消灭数据瀑布？

**一句话结论**：loader 在文档请求、客户端导航、action 后 revalidation、手动 revalidate 四类时机执行；同一时机所有匹配 loader 并行。

**展开要点**：

- 文档请求时服务端并行跑完再渲染，UI 等最慢那个。
- 客户端导航只重跑发生变化的子段 loader。
- v2 每段一个数据请求（带 `_data`），single fetch 起合并，RR7 默认单请求。
- 并行的代价：loader 之间不能互相依赖，同时开跑。
- 一个慢 loader 会拖住整页，除非用流式把慢数据后置。

**常见追问**：

- 追问：子路由怎么拿父 loader 的数据？→ 应对：公共数据下沉到高层 loader，再用 `useRouteLoaderData` 读。
- 追问：middleware 为什么 v2 做不出来？→ 应对：各 loader 是独立请求、无共享上下文；单请求后才有，7.9.0 转正。
- 追问：prefetch 会预取 action 吗？→ 应对：不会，只预取下一段的 loader 数据与路由 chunk，变更不预取。

#### Q6. loader 只能跑在服务端，边界和代价是什么？

**一句话结论**：loader 只在服务端执行、不进客户端 bundle，能读 DB 和环境变量；代价是返回值必须可序列化，浏览器 API 全不可用。

**展开要点**：

- 不能碰 `window`、`localStorage`、DOM，也拿不到组件 props。
- v2 默认 JSON：`Date` 变字符串，`Map`/`Set`/`BigInt`/循环引用会丢或报错。
- single fetch 与 RR7 用 turbo-stream，多数结构化类型原样保留。
- 密钥安全，但返回给浏览器的数据会下发，密钥本身不能进返回值。
- 反例：为了省事把密钥拼进返回值，服务端隔离立刻失效。

**常见追问**：

- 追问：能在 loader 里读 localStorage 吗？→ 应对：不能，放 `clientLoader` 或组件里取。
- 追问：序列化悄悄丢字段怎么排查？→ 应对：先确认是否开了 single fetch，再查返回值里的类实例与循环引用。
- 追问：clientLoader 和 loader 怎么配合？→ 应对：loader 给首屏，clientLoader 在浏览器补数据，注意 hydrate/server 参数。

#### Q7. 快速连续导航时，请求竞态怎么处理？

**一句话结论**：Remix 的客户端导航天然防竞态：新导航启动时会中断未完成的旧 loader 请求，只渲染最新意图的数据。

**展开要点**：

- 底层是 AbortController，业务代码不用再手写「回来时是否还是最新」。
- 快速连点两个城市：旧请求被 abort，慢响应不会覆盖新页面。
- 提交后立刻改筛选：同一导航池中较新的意图获胜。
- 边界：框架只保证导航意图层面的取消，fetcher 的并发提交不互相取消。
- 那类并行变更的乱序落库，要靠后端幂等或前端串行控制。

**常见追问**：

- 追问：这个取消要自己写吗？→ 应对：不用，导航层面框架自动 abort，这正是它比手写 Effect 省心的地方。
- 追问：fetcher 并发为什么不能靠取消？→ 应对：语义上就是并行的独立变更，强行取消会丢用户操作，只能幂等或串行。
- 追问：提交后马上改筛选会怎样？→ 应对：同一导航池里较新意图获胜，旧响应不会把新状态盖回去。

### 三、表单与变更：action 与渐进增强

#### Q8. action 什么时候执行？提交之后框架做了什么？

**一句话结论**：action 只在非 GET 提交时执行；提交完成后默认重验证页面上所有活跃 loader，再渲染新 UI。

**展开要点**：

- GET 提交走 loader，读写分属两个函数，这是 HTTP 语义。
- 返回值用 `useActionData` 读，验证错误与业务提示都走这里。
- 跳转用 `throw redirect`，需要整页跳用 `redirectDocument`。
- 不需要的重跑用 `shouldRevalidate` 豁免，比如全局配置 loader。
- action 保持短平快，重计算与发消息下沉到下游任务。

**常见追问**：

- 追问：提交后页面没刷新怎么查？→ 应对：先看 `shouldRevalidate` 是否拦截，再确认数据是否真的变了。
- 追问：fetcher 提交也会全局 revalidate 吗？→ 应对：会，这是默认行为，所以行内操作也会刷新相关 loader。
- 追问：能 return 一个重定向吗？→ 应对：跳转用 `throw redirect`，别返回 302 让前端自己处理。

#### Q9. Form、useFetcher、useSubmit 怎么选？

**一句话结论**：三者都触发 action，差别在是否改变 URL、能否并发；Form 是导航语义，fetcher 是旁路提交。

**展开要点**：

- `Form` 改 URL、历史入栈，用于登录、下单这类文档级变更。
- fetcher 不改 URL、不整页跳，多个实例可并发、各自管状态。
- `useSubmit` 是编程式提交，用于回车搜索、拖拽落点。
- 状态三态 `idle | submitting | loading`：导航看 `useNavigation`，fetcher 看自己。
- fetcher 还能读 `fetcher.data` 拿 action 返回值，行内提示不用整页刷新。

**常见追问**：

- 追问：行内点赞为什么不该用 Form？→ 应对：会改 URL、打断阅读位置，也做不到多实例并发。
- 追问：多个 fetcher 并发有竞态吗？→ 应对：框架不互相取消，乱序落库要靠后端幂等或前端串行。
- 追问：一次提交要更新两处 UI 怎么办？→ 应对：拆成两个 fetcher 各自负责，或提交后用 revalidation 一起刷新。

#### Q10. 没有 JS 的时候表单还能用吗？

**一句话结论**：能。JS 未加载时 `<Form method="post">` 就是原生 HTML 表单，直接 POST 到该路由的 action 端点，服务端返回新页面。

**展开要点**：

- 框架为带 action 的路由生成真实服务端端点，与 SPA 行为共用同一份 action。
- 水合完成后，同一表单升级为 fetch 提交加局部更新。
- 收益：弱网首屏可用，无障碍与语义免费获得。
- 边界：只覆盖文档级交互，拖拽、实时预览不适用也不需要。
- 表单的 `name` 就是提交字段名，服务端用 FormData 直接读。

**常见追问**：

- 追问：渐进增强等于 SSR 吗？→ 应对：不是，SSR 管首屏 HTML，渐进增强管「没有 JS 也能完成交互闭环」。
- 追问：怎么验证真的能降级？→ 应对：E2E 直接打文档请求路径，或关掉 JS 跑一遍关键流程。
- 追问：无 JS 表单的 CSRF 怎么防？→ 应对：同源校验加 session token 藏进隐藏字段，服务端比对。

#### Q11. 乐观 UI 怎么做？失败了怎么回滚？

**一句话结论**：提交瞬间就能读到待提交数据，先用它渲染「提交后应该长成的样子」，revalidation 落地后换回真值，失败回旧值。

**展开要点**：

- v2 经典模式读 `fetcher.formData` 或 `useNavigation().formData`。
- 渲染时叠加预期值，成功后服务端真值覆盖，失败不再叠加。
- React 19 的 `useOptimistic` 是通用原语，但要自己衔接 revalidation 与回滚。
- 适合大概率成功且能可视化回滚的变更：点赞、置顶、收藏。
- 支付、审批这类强一致操作不要乐观。

**常见追问**：

- 追问：失败提示谁负责？→ 应对：框架只负责用真实数据覆盖，toast 与文案要自己给。
- 追问：乐观值和真实值冲突怎么办？→ 应对：以 revalidation 后的 loader 数据为唯一真值，别在本地长期留存。
- 追问：乐观 UI 和 loading 骨架怎么取舍？→ 应对：结果可预测且快就用乐观，结果不确定就用 pending 骨架。

### 四、渲染、错误与 HTTP：接住一层追问

#### Q12. 一次文档请求的 SSR 管线是怎样的？水合在做什么？

**一句话结论**：适配器收请求 → 匹配路由并行跑 loader → 服务端渲染 React 树 → HTML 带内嵌数据下发 → 客户端 `hydrateRoot` 水合。

**展开要点**：

- 数据内嵌在 `window.__remixContext`，RR7 改名 `__reactRouterContext`，首屏不再重复请求。
- 水合是客户端 React 认领服务端 DOM，不重建，只接事件与状态。
- mismatch 常见源：`Date.now`、随机数、locale、依赖 `window` 的分支、非法 HTML 嵌套。
- `HydrateFallback`（v2.4.0）做路由级占位，配合 `clientLoader` 做服务端 shell 加客户端补数据。
- 两个 entry 都可省略，框架有默认实现，定制才是显式写出的理由。

**常见追问**：

- 追问：水合报错怎么排查？→ 应对：先定位第一个 mismatch 的组件，再比服务端与客户端的分支差异。
- 追问：SSR 的边界是什么？→ 应对：HTML 提前了但 JS 一点没少，水合成本随应用体积增长。
- 追问：entry.server 什么时候必须自定义？→ 应对：要控制流式、head 注入或 status/headers 时才写，默认够用。

#### Q13. 流式数据为什么从 defer 演进到 single fetch？

**一句话结论**：核心是把导航数据合并成一个请求、用 turbo-stream 序列化，减少往返并保住类型；RR7 起成为默认。

**展开要点**：

- v2 每段 loader 一个请求，痛点一是请求数，二是 JSON 序列化丢类型。
- v2.9 引入 single fetch，v2.13 稳定；RR7 起单请求加 turbo-stream 默认。
- turbo-stream 能直传 `Date`/`Map`/`Set`/Promise，是 RR7 全栈类型链路的前置。
- `json`/`defer` 在 RR7 标记 deprecated，直接返回普通对象。
- 流式只在「骨架先行、慢数据后补」时有明显收益。

**常见追问**：

- 追问：所有数据都很快还需要流式吗？→ 应对：不需要，反而多一次往返。
- 追问：为什么说 single fetch 是 middleware 的前置？→ 应对：单请求才有父子共享的请求上下文。
- 追问：defer 现在还能用吗？→ 应对：v2 仍可用；single fetch/RR7 后 deprecated，新代码直接返回含 Promise 的普通对象。

#### Q14. 错误边界怎么工作？404 这类状态码怎么给？

**一句话结论**：错误是路由树的本地状态：最近的、导出了 `ErrorBoundary` 的路由接住，父布局继续存活。

**展开要点**：

- 出错路由自己导出边界就接自己的错，没导出则向上冒泡到最近的有边界祖先。
- v2 把 v1 的 `CatchBoundary` 与 `ErrorBoundary` 合并成一个。
- `useRouteError` 拿到抛出的任何东西，用 `isRouteErrorResponse` 区分 HTTP 响应与真实异常。
- loader 里 `throw new Response(..., { status: 404 })` 才有正确状态码；返回空数据是 200 空页面。
- 边界里拿不到 loaderData，降级数据要在 loader 内 try/catch 兜底。

**常见追问**：

- 追问：root 的边界是干嘛的？→ 应对：最后防线，整页兜底，别再往下冒泡。
- 追问：每个 loader 都 try/catch 返回 null 行不行？→ 应对：反模式，状态码、边界、监控会全部失效。
- 追问：事件处理里的异常边界能接吗？→ 应对：不能，它只管 loader/action 与渲染；事件里自己 try/catch。

#### Q15. 缓存和 session 在 Remix 里怎么做？

**一句话结论**：缓存用 `headers` 导出声明 Cache-Control 交给 CDN；session 用存储原语做纯函数 API；框架不内建数据缓存。

**展开要点**：

- `headers` 签名含 `loaderHeaders`/`parentHeaders`，多个路由导出时 deepest-wins。
- v2 classic 只作用于文档请求，data 请求头来自 loader 返回的 Response；single fetch/RR7 两者都管。
- session 两形态：cookie session 无服务端存储但注销不能即时失效；file/DB session 可吊销但多一层存储。
- 认证走 session-based：`requireUserId` 守卫，未登录 `throw redirect`。
- CSRF 别只靠 `sameSite`，v2 早期用 session token，末期才回填框架级 origin 校验。

**常见追问**：

- 追问：为什么框架不做数据缓存？→ 应对：缓存正确性依赖业务，框架猜不准；HTTP 缓存是现成的标准接口。
- 追问：cookie session 有什么坑？→ 应对：体积受限、不能即时吊销；Firebase Hosting 只保留 `__session`。
- 追问：个性化页面怎么缓存？→ 应对：用 private 加 Vary，别让 CDN 把用户态当公共内容缓存。

### 五、选型判断：什么时候不用它

#### Q16. Remix 和 Next.js 的最大分歧是什么？

**一句话结论**：最大分歧在数据心智：Remix 把「路由 = HTTP 端点」贯彻到底，Next 把「组件 = 渲染单元」贯彻到底。

**展开要点**：

- Remix 独立导出 loader/action，状态码与 headers 是一等公民。
- Next 在 Server Component 里直接 await/fetch，变更走 Server Actions。
- 缓存：Remix 不内建数据缓存；Next 有四类缓存，默认替你做决定。
- 渲染：Next 的 RSC 成熟；RSC 到 RR8 在 Remix 侧仍是 unstable。
- 部署：Remix 适配器多平台中立，Next 深度优化 Vercel。

**常见追问**：

- 追问：到底谁性能更好？→ 应对：分场景，不是一个量级的比较；看团队需要哪种默认。
- 追问：学 Remix 会不会白学？→ 应对：数据心智可迁移，这套已进 RR7/8，不是沉没成本。
- 追问：两边能混用吗？→ 应对：一个仓库混两套框架成本很高，按应用边界拆，别按页面拆。

#### Q17. 什么场景不该用 Remix？

**一句话结论**：重交互、要组件级服务端数据裁剪、客户端 JS 要极致小的场景不适合；只想用 Vercel 全家桶的团队也不适合。

**展开要点**：

- 重交互仪表盘、大量客户端状态：Next 的 RSC 生态更顺。
- 纯客户端工具页：要的是 SPA mode，或者干脆不上全栈框架。
- 团队没有服务端运维能力：SSR 的部署、监控、扩容都是成本。
- 不想绑 React：可以看 Remix 3，但生态尚新，先小项目验证。
- 已有 TanStack Router 加 Vite 的自洽栈：换框架等于换数据心智，先评估。

**常见追问**：

- 追问：那 Remix 适合什么？→ 应对：内容、电商、表单主导，强 SEO，要 HTTP 语义与渐进增强。
- 追问：存量 v2 项目怎么办？→ 应对：迁 RR7，别停在已 EOL 的版本上。
- 追问：小团队没服务端人手怎么办？→ 应对：先用 SPA mode 或 `ssr:false`，保留按路由的数据架构。

## 经典对比与选型

### Remix 系 vs Next.js App Router

| 维度 | Remix 系（v2 / RR7+） | Next.js App Router | 怎么选 |
| --- | --- | --- | --- |
| 数据入口 | 独立导出 loader/action | 组件内 await/fetch + Server Actions | 想把取数当 HTTP 端点设计，选 Remix |
| 路由与布局 | URL 段 = 数据 + UI + 错误单元 | layout 嵌套，数据内嵌组件树 | 嵌套页面数据强相关，选 Remix |
| 缓存 | 不内建，headers + CDN | 四类缓存内建，默认替你做 | 团队能管缓存正确性，选 Remix 立场 |
| 渲染 | 经典 SSR 加水合，RSC 仍 unstable | RSC 优先，选择性水合成熟 | 要组件级服务端裁剪，选 Next |
| 部署 | 适配器多平台中立 | Vercel 深度优化 | 自托管或多平台边缘，选 Remix |
| 状态码与 SEO | 一等公民，throw Response 即状态码 | 存在但心智靠后 | SEO 与转化敏感，选 Remix |
| 学习成本 | 先懂 HTTP 与表单语义 | 先懂 RSC 与缓存分层 | 团队已有 RSC 经验，选 Next |

**结论**：内容、表单、SEO 主导且团队能治理缓存，选 Remix 系，新项目直接落 RR7/8 Framework Mode；要 RSC、组件级数据裁剪、Vercel 全家桶，选 Next。别拿「生态大小」当唯一理由。

### loader 取数 vs useEffect + fetch

| 维度 | Remix loader | useEffect + fetch | 怎么选 |
| --- | --- | --- | --- |
| 请求时机 | 路由匹配后、渲染前 | 组件挂载后 | 首屏要数据，用 loader |
| 并行单位 | 按路由段并行 | 组件树逐层串行，天然瀑布 | 多层数据依赖，用 loader |
| 首屏 | SSR 把数据写进 HTML | 先空壳再请求，会闪 | 有 SEO 诉求，用 loader |
| 竞态 | 导航级自动 abort 旧请求 | 手写「是否最新」判断 | 快速切换列表，用 loader |
| 状态归属 | URL 即状态，可分享可回退 | useState，刷新即丢 | 筛选分页，用 loader |
| 错误与状态码 | 抛 Response，边界接住 | 组件内 try/catch，常常永远 200 | 要正确 404/500，用 loader |
| 缓存 | 响应头决定，可被 CDN 复用 | 组件内自己管，容易漏 | 想复用 CDN，用 loader |

**结论**：页面级数据、要 SEO 与可恢复状态，一律 loader；纯客户端交互、依赖浏览器 API 的补充数据，留 useEffect 或 clientLoader。

### Remix v2 vs React Router 7/8 Framework Mode

| 维度 | Remix v2 | RR7/8 Framework Mode | 怎么选 |
| --- | --- | --- | --- |
| 维护状态 | 2026-06-17 EOL，无安全更新 | 仍收安全更新，年度 major | 新项目一律 RR7/8 |
| 包名 | `@remix-run/*` | `react-router` / `@react-router/*` | 迁移主要改 import |
| 路由表 | flat routes 文件约定 | `app/routes.ts` 显式配置 | 想要路由表可见可控，选 RR |
| 类型 | 靠约定与手写 | typegen 全栈类型 | 类型安全诉求强，选 RR |
| 请求上下文 | 没有 middleware | middleware 加类型安全 Context | 鉴权要收口到路由树，选 RR |
| 序列化与请求数 | JSON、每段一个请求 | turbo-stream、单请求默认 | 已默认拿到红利 |
| 迁移成本 | 停在原地风险最高 | codemod 加 flag，非破坏 | 有存量就排期迁 |

**结论**：v2 只用来读存量代码与维护过渡；新项目与新迁移的落点都是 RR7/8 Framework Mode。Remix 3 是另一条技术栈，不参与这个选择。

## 场景题速答

### 场景一：登录表单提交，要留在原地显示错误

- 用 `<Form method="post">` 打到当前路由 action，保持文档级语义。
- action 内做服务端校验，失败 `return json({ errors }, { status: 400 })`（RR7 用 data），成功 `throw redirect`。
- 组件读 `useActionData` 内联报错，用 `navigation.state` 禁用按钮防重复提交。
- 未登录访问受保护路由：loader 第一行 `requireUserId`，直接 `throw redirect("/login")`。
- 要回跳就带 `redirectTo` 查询参数，登录成功后跳回来源页。

### 场景二：列表点赞要立刻有反馈

- 用 `fetcher.Form` 打到点赞子路由 action，不改 URL、不打断阅读。
- 渲染时叠加 `fetcher.formData` 的预期值，先 +1。
- `fetcher.state` 非 idle 时禁用按钮，避免连点叠加。
- 失败时框架用真实数据覆盖，同时 toast 提示，不回滚动画硬拗。
- 多个点赞并发互不取消，后端按用户与目标幂等。

### 场景三：鉴权与 session 怎么落地

- 登录 action 校验通过后写 cookie session，`commitSession` 设置 Set-Cookie。
- 每个受保护 loader/action 第一行调 `requireUserId`，未登录直接 redirect。
- cookie session 无服务端存储、适合边缘，但体积受限且不能即时吊销；要吊销就换 file 或 DB session。
- 注销用 `destroySession`；登录后提示用 `session.flash` 一次性消息。
- CSRF 双保险：`sameSite: "lax"` 加 token 或同源校验，别单押一个。

### 场景四：某个模块挂了，怎么只坏一块

- 该段路由自己导出 `ErrorBoundary`，接住自己的 loader 与渲染错误。
- 用 `useRouteError` 加 `isRouteErrorResponse` 分状态码与真实异常。
- 父布局保持存活，只替换出错分支，用户还能切走。
- 4xx 给可操作提示，5xx 上报监控并给重试按钮。
- root 的边界兜整页；不要用 try/catch 吞错返回 null。

### 场景五：筛选和分页状态刷新就丢

- 把筛选、分页、Tab 写进查询参数，不要用 useState 存。
- loader 从 `request.url` 读 `searchParams`，在服务端直接过滤。
- 用 `<Form method="get">` 改参数命中 loader，URL 即状态闭环。
- 翻页链接带新参数，配 `prefetch="intent"` 提前取下一段。
- 高频草稿类状态（输入框内容）仍留组件内，别什么都塞 URL。

## 易错点

- **「Remix 已经没了，别用了」** → 正确口径：EOL 的是 v2 这个包名，loader/action 那套心智并进了 RR7/8 Framework Mode，仍在演进。
- **「loader 里也能用 window，本地跑得通」** → 正确口径：loader 只在服务端执行、不进客户端 bundle，浏览器 API 全部不可用；客户端取数用 clientLoader。
- **「提交后页面没刷新就是框架 bug」** → 正确口径：先查 `shouldRevalidate` 是否拦截，再查数据是否真的变了，最后才怀疑 revalidation。
- **「Form 和 fetcher 只是写法不同」** → 正确口径：Form 是导航语义，会改 URL 入历史；fetcher 是旁路提交，不改 URL、可多实例并发。
- **「框架会帮我缓存 loader 数据」** → 正确口径：Remix 不内建数据缓存，缓存靠 `headers` 声明的 HTTP 语义交给 CDN 或浏览器。

## 文末速记

1. 三个 Remix：v2 已 EOL（2.17.x）、RR7/8 Framework Mode 是继任、Remix 3 不基于 React。
2. 四条哲学：Web 标准、渐进增强、server-first、URL 即状态，所有 API 都能回溯。
3. 嵌套路由让 URL 每段同时是数据单元、UI 单元、错误单元，子导航只换子树。
4. loader 四个时机、同刻并行；导航级自动 abort 旧请求，代价是等最慢的那个。
5. loader 服务端专属：密钥安全但返回值会下发；v2 JSON 丢类型，single fetch 用 turbo-stream。
6. action 只接非 GET，提交后默认全局 revalidate，`shouldRevalidate` 做精细豁免。
7. Form 改 URL、fetcher 不改且可并发；状态统一三态 idle、submitting、loading。
8. 渐进增强是真能跑：没有 JS 时表单就是原生 POST，水合后升级为局部提交。
9. 错误按路由隔离，最近边界接住、父布局存活；404 要真抛状态码，别返回空数据。
10. 缓存交 HTTP、session 交纯函数存储；选型看数据心智，新项目落 RR7/8。

> 本文是 80% 场景速记版，完整深挖版见 [Remix 常见面试题总结](summary.md)。
