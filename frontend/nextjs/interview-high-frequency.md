# Next.js 高频面试题速记（80% 面试场景）

> 一句话定位：Next.js 面试真正考的不是"背文件约定"，而是"路由 + 渲染策略 + 数据获取 + 缓存 + 部署"这套整合怎么协作、每个默认值怎么被重新谈判过、代价是什么"。本文只覆盖约 80% 面试场景的高频题，面试前 15 分钟速览用；完整深挖版见 [summary.md](summary.md)。版本口径以 Next.js 16（2025-10-21 GA，16.x 为 Active LTS）为基线，15.x 是 Maintenance LTS（支持至 2027-01-31），≤14 已 EOL；凡涉及默认值都标版本。

预计阅读时间：大约 15 分钟

## 高频考点速查表

| 考点 | 一句话答案（可直接背） | 常见追问方向 |
| --- | --- | --- |
| Q1 · Next.js 是什么 | React 元框架：把路由、渲染策略、数据获取、构建部署整合成一套约定 | 与 React 分工、解决 SPA 什么、代价 |
| Q2 · App Router 还是 Pages Router | 新项目直接上 App Router；存量按路由渐进迁移，双 router 可共存 | 心智差异、迁移成本、混搭禁忌 |
| Q3 · layout 与 template | layout 跨导航持久不重挂、状态保留；template 每次导航重建实例 | loading 本质、error 必须 client、根 layout |
| Q4 · 动态与并行路由 | 方括号即动态段，`@` 并行、`(.)` 拦截，16 起 slot 要补 default | 路由组、拦截失效、params 异步 |
| Q5 · 导航为什么不整页刷新 | 只取 RSC Payload 调和 DOM，layout 不重挂、状态保留 | prefetch 默认、refresh 边界、redirect 机制 |
| Q6 · 静态还是动态渲染 | 碰动态 API 或请求时数据即动态，否则构建时预渲染成静态 | 判定清单、强制配置、静默回退 |
| Q7 · SSR/SSG/ISR/CSR | SSG 构建成型，ISR 后台周期再生，SSR 每请求渲染，CSR 浏览器取数 | ISR 旧值、流式定位、成本对比 |
| Q8 · Server 与 Client 边界 | 默认 server，只有要 state、事件、浏览器 API 的最小叶子才标 client | 第三方库包装、Provider 穿 children、序列化 |
| Q9 · `'use client'` 标了什么 | 标的是 client 模块图入口：该文件及全部 import 子图进 bundle | 两端都执行、props 限制、标记位置 |
| Q10 · 数据在哪一层取 | 首屏与隐私数据 server 直连，交互期 client 取，写操作走 Action | 取数瀑布、memoization、为谁写接口 |
| Q11 · Server Actions | `'use server'` 的服务端 RPC 端点，公网可达，必须显式鉴权校验 | 与 REST 分工、渐进增强、缓存失效 |
| Q12 · fetch 默认缓存吗 | 13/14 缓存，15 起不缓存，16 起用 use cache 显式声明 | GET Handler 默认、为何反转、升级风险 |
| Q13 · 四层缓存 | 请求内去重、Data Cache、整页路由缓存、客户端路由缓存 | 各自失效、刷新不清缓存、新模型关系 |
| Q14 · 缓存怎么失效 | 按标签失效，16 起 revalidateTag 必须传双参 | 单参为何废弃、粒度、与 refresh 区别 |
| Q15 · Route Handler | 标准 HTTP 端点；15 起 GET 默认动态，force-static 才静态 | 与 Action 分工、鉴权位置、特殊路由 |
| Q16 · middleware 与 proxy.ts | 16 起 proxy.ts 取代 middleware.ts，跑 Node runtime | Edge 限制、入口层职责、鉴权分层 |
| Q17 · 图片与字体优化 | image 管格式尺寸懒加载防位移；font 构建时自托管消除偏移 | 16 默认收紧、远程图白名单、CLS |
| Q18 · metadata 与 SEO | 静态 metadata 导出，或 generateMetadata 按参数生成 | params 异步、浅合并、OG 代码生成 |

## 高频问答

### 一、开场定位与选型

#### Q1. Next.js 是什么？它到底解决了 SPA 的哪些问题？

**一句话结论**：Next.js 是 React 元框架，把路由、渲染策略、数据获取、构建部署四件事收进一套约定；它解决的正是纯 CSR 的结构性短板。

**展开要点**：

- 路由：`app/` 目录即 URL 段，`page.js` 才让目录成为可访问路由。
- 渲染：SSG/SSR/ISR/流式，按段混用，能静态就静态。
- 数据：server 组件 async 直连数据源，写操作走 Server Actions。
- 收益：HTML 提前到、server 组件零 JS 下发、取数瀑布消失。
- 代价：SSR 要服务器成本，RSC 有"两台计算机"的心智与序列化约束。

**常见追问**：

- 追问：它和裸 React 的分界在哪？→ 应对：React 只管 UI=f(state)，路由、缓存、构建、部署契约全是框架补的。
- 追问：那和 React Router 7 的区别？→ 应对：Next 走 RSC（server 代码不进 bundle），RR7 是 loader/action + SSR，组件全量进 bundle。
- 追问：什么场景不该用？→ 应对：纯静态站、内网重交互后台、对外 API 服务、不能 self-host 又上不了 Vercel。

#### Q2. 新项目该上 App Router 还是 Pages Router？存量要迁吗？

**一句话结论**：新项目直接 App Router；存量按路由渐进迁移，两套 router 可同仓共存。迁移最贵的从来不是路由改写，而是缓存语义对齐。

**展开要点**：

- App Router：段级渲染、默认 server 组件、嵌套 layout、统一缓存体系。
- Pages Router：整页级 getServerSideProps/getStaticProps，组件全是 client。
- 迁移量集中在 async API 改写（params、cookies 都要 await）与缓存默认值反转。
- 官方不建议"Pages 跑 React 18 + App 跑 React 19"的混搭。
- 共存期 `_app` 与根 layout 的全局逻辑要各维护一份，别指望自动共享。

**常见追问**：

- 追问：迁移顺序怎么排？→ 应对：先搬低风险静态页，再搬依赖缓存的业务页，鉴权与入口最后动。
- 追问：怎么验证没退化？→ 应对：比对构建产物的静态路由清单与首屏 TTFB，再压一轮接口 QPS。
- 追问：Pages Router 会废弃吗？→ 应对：仍是支持状态，官方路线是共存加渐进，不是强制重写。

### 二、路由与布局

#### Q3. layout、template、loading 到底怎么区分？

**一句话结论**：layout 跨导航持久不重挂，template 每次导航重建实例，loading 本质是该路由段的 Suspense/流式边界。

**展开要点**：

- layout 保留组件状态与滚动位置，是"壳"，逐层包裹下游 page。
- template 用在需要入场动画、或必须随路由变化重置状态的场景。
- loading 先发 shell，慢数据随流补齐，等价于手写的 Suspense 边界。
- error 必须是 client 组件；global-error 兜根 layout 的错。
- 根 layout 必须含 html/body；跨 root layout 导航会退化成整页 reload。

**常见追问**：

- 追问：在 layout 里 await 慢接口会怎样？→ 应对：拖住整条 shell 的 TTFB，应下放到 loading/Suspense 或加 use cache。
- 追问：layout 能拿 params 吗？→ 应对：能拿本段，拿不到子段；跨层透传可用 16.3 起的 root params。
- 追问：page 和 route 能同目录吗？→ 应对：不能，同一路由段只能二选一。

#### Q4. 动态路由、路由组、并行路由、拦截路由分别解决什么？

**一句话结论**：括号类型决定"参不参与 URL"，`@` 与 `.` 决定"并行与拦截"——四类约定分别解决多级路径、分组布局、同页多 pane、软导航弹层。

**展开要点**：

- `[id]` 动态段、`[...slug]` catch-all、`[[...slug]]` 连自身为空也匹配。
- `(group)` 路由组只做组织、不进 URL，可让不同分组挂不同 layout。
- `@slot` 并行路由同一 URL 渲染多块，各自有独立 loading 与 error 回退。
- `(.)` 拦截路由：软导航弹层，硬导航或直链仍进完整页。
- 16 起所有并行 slot 必须显式 default.js，否则构建直接失败。

**常见追问**：

- 追问：动态参数怎么读？→ 应对：一律 await params；15 异步化、16 全量移除同步访问。
- 追问：升级 16 后 build 报 slot 错怎么修？→ 应对：补一个 default.js，返回 null 或调 notFound() 即还原旧行为。
- 追问：并行路由值得用的场景？→ 应对：弹窗与列表并存、仪表盘多 pane 独立流式，别为了炫技上。

#### Q5. 点站内链接为什么"不刷新整页"？prefetch 做了什么？

**一句话结论**：App Router 导航默认是 soft navigation——客户端只取目标路由的 RSC Payload 并调和 DOM，共享 layout 不重挂、client 状态保留、历史照常入栈。

**展开要点**：

- Payload = server 渲染结果 + client 组件占位与引用 + 传递的 props。
- 静态路由 prefetch 全量 Payload；动态路由只预取到最近的 loading 边界。
- `<Link>` 是默认选择，事件逻辑用 useRouter，服务端决策用 redirect/notFound。
- redirect 靠抛框架特殊错误中断渲染（307，Action 内 303），不能被自己的 try/catch 吞掉。
- router.refresh() 只重跑当前路由的 server 树并最小调和，client 状态全留。

**常见追问**：

- 追问：为什么刷新数据不用 location.reload()？→ 应对：reload 丢掉全部状态；refresh 保留状态，但不清服务端缓存。
- 追问：prefetch 太激进怎么控？→ 应对：`prefetch={false}` 关掉，或 16.3 起用 Partial Prefetching 精确控制预取多少。
- 追问：前进后退还会发请求吗？→ 应对：优先走 Client Router Cache；15 起 page 段 staleTime 为 0，loading 段仍约 5 分钟。

### 三、渲染策略

#### Q6. 一个页面到底是静态还是动态，怎么判定？

**一句话结论**：按段判定——碰到动态 API 或请求时数据就动态渲染，否则构建时预渲染；传统模型下这是"全有或全无"，一个动态 API 会让整段变动态。

**展开要点**：

- 动态 API：cookies()、headers()、draftMode()、connection()。
- 请求时数据：未缓存的取数、searchParams、useSearchParams()。
- 静态：纯静态内容加显式缓存的数据，构建期产出 HTML 与 Payload。
- 段配置 `dynamic` 可强制静态或动态；cacheComponents 下被 use cache 取代。
- 升级 15 后最危险的是静默回退：不报错，只是每请求真实取数。

**常见追问**：

- 追问：怎么快速确认某路由是静态的？→ 应对：看 15+ dev 的静态路由指示器，再对构建产物里的静态路由清单。
- 追问：首页一半静态一半个性化怎么办？→ 应对：静态壳用 use cache，个性化部分留成动态洞，即 PPR 的效果。
- 追问：为什么升完级构建产物里的静态路由变少了？→ 应对：cacheComponents 下未声明 use cache 的段全部转动态，属预期。

#### Q7. SSR、SSG、ISR、CSR 分别什么时候用？

**一句话结论**：SSG 构建时一次成型，ISR 构建时生成加后台按周期再生，SSR 每请求渲染，CSR 浏览器取数；流式是交付形态，可与它们叠加。

**展开要点**：

- SSG 适合内容稳定、SEO 重要的页面：文档、营销页、落地页。
- ISR 用段配置 revalidate 或数据源 next.revalidate；过期先返旧值、后台再生。
- SSR 适合强个性化又必须实时的首屏，代价是每请求都算一次。
- CSR 适合登录后的重交互后台，SEO 为零时不必硬套 RSC。
- 流式：loading 即边界，先发 shell，慢的部分随流补齐。

**常见追问**：

- 追问：ISR 在自建部署上最容易踩什么？→ 应对：多实例要共享 cache handler 与再生态，否则各实例各存一份。
- 追问：为什么不能 SSR 一把梭？→ 应对：成本随流量线性涨；能静态就静态，个性化部分再动态化。
- 追问：ISR 的"旧值"能旧多久？→ 应对：由 revalidate 周期决定，cacheComponents 下改用 cacheLife 档位表达。

### 四、Server 与 Client 边界

#### Q8. Server Component 和 Client Component 的边界怎么划？

**一句话结论**：默认一切都是 server 组件，只有需要 state、事件、浏览器 API 的最小叶子才标 `'use client'`——默认 server 的意义就是逼你把边界推到最靠近交互的叶子。

**展开要点**：

- server 组件：可 async 直连数据源、零 bundle，但不能用 useState/useEffect。
- client 组件：两端都执行（SSR 预渲染一次加水合），代码计入 bundle。
- 三条实践：叶子优先、第三方库薄包装、Provider 穿 children。
- 跨边界 props 必须可序列化：Promise/Map/Set/Date 可以，函数与类实例不行。
- client 组件不能 import server 组件，只能由上层通过 children/props 传进去。

**常见追问**：

- 追问：图表库这种只能在浏览器跑的怎么放？→ 应对：单独一个 `'use client'` 薄包装文件，依赖随该入口进 client 图，业务树不受污染。
- 追问：Provider 为什么能穿 children？→ 应对：children 在服务端已渲染完，client 收到的是渲染结果，不是组件。
- 追问：整页都要交互怎么办？→ 应对：交互收敛进一个 client 壳，数据仍由上层 server 组件取好传参。

#### Q9. `'use client'` 到底标了什么？标错位置有什么后果？

**一句话结论**：它标的是 client 模块图的"进入点"，不是文件属性——以该文件为根的整棵 import 子图都会进 client bundle。

**展开要点**：

- 标记位置直接决定 bundle 边界，标在入口组件等于把整个业务树抬进 client。
- client 组件仍会在服务端跑一次（SSR 预渲染），"client"指进 bundle、可水合交互。
- server 组件不重渲染、没有客户端实例，所以状态与副作用都无处安放。
- React 19.3 起 server 可直接渲染 client 模块的 Context，低频全局值免 Provider 壳。
- 边界下沉买到的是 JS 体积，付出的是跨边界传参的心智成本。

**常见追问**：

- 追问：同一个文件里未标 'use client' 的子组件也要再标吗？→ 应对：不用，整张子图自动继承；只有另起模块图才需要。
- 追问：client 组件里能读密钥吗？→ 应对：不能，代码会进浏览器 bundle，密钥必须留在 server 侧。
- 追问：把 'use client' 标在 layout 上会怎样？→ 应对：整站布局及其子树进 client 图，通常是反模式。

### 五、数据获取与写操作

#### Q10. 数据到底该在哪一层取？

**一句话结论**：先问"这份数据服务谁、何时被消费"——首屏与 SEO 数据在 server 组件直连，交互期数据在 client 取，给第三方消费的才写 Route Handler，写操作走 Server Action。

**展开要点**：

- server 直连：首屏、SEO、隐私数据（密钥不出服务器），重接口配 Suspense 防拖 TTFB。
- client 取数：分页、轮询、失败重试等交互期场景，用 TanStack Query 或 SWR。
- Route Handler：webhook、第三方消费方、非 React 客户端。
- Server Action：提交、变更、删除等写操作。
- 同一次服务端渲染内相同 URL 与 options 的 GET fetch 自动去重，生命周期仅限该请求。

**常见追问**：

- 追问：为什么自家 UI 不该调自己的 Route Handler？→ 应对：多一跳网络，且它不在组件树内，拿不到 fetch 去重。
- 追问：去重会跨请求吗？→ 应对：不会，随请求结束消亡，所以这一层不需要失效策略。
- 追问：layout 和 page 都要同一份数据会重复请求吗？→ 应对：同 URL 同 options 自动去重，不用手动缓存一份。

#### Q11. Server Actions 是什么？为什么说它是个"公网端点"？

**一句话结论**：`'use server'` 把 async 函数声明成可从客户端调用的服务端 RPC，客户端调用就是一次序列化参数的 POST——参数完全受客户端控制，鉴权与校验必须在函数体内显式做。

**展开要点**：

- 配 useActionState、useOptimistic，pending、错误、乐观更新都收进框架。
- `<form action={fn}>` 在 JS 未加载时仍可原生提交，天然具备渐进增强。
- 写操作后在同一处调 updateTag 或 revalidateTag，做到"读你所写"。
- 与 Route Handler 的分界只有一条：这个端点有没有第二个消费方。
- 它能被直接扫接口调用，"内部调用所以不用鉴权"是彻头彻尾的错。

**常见追问**：

- 追问：什么时候必须写成 Route Handler？→ 应对：要被第三方或非 React 客户端调用、需要标准 HTTP 契约时。
- 追问：Action 里能 redirect 吗？→ 应对：能，跳转语义是 303，同样靠在渲染中抛特殊错误实现。
- 追问：怎么防 Action 被滥用？→ 应对：函数体内鉴权加输入校验，按调用方身份限流，别依赖"只有我的按钮会触发"。

### 六、缓存体系（必考）

#### Q12. fetch 在 Next.js 里默认缓存吗？

**一句话结论**：看版本——13/14 默认缓存（近似 force-cache），15 起反转为不缓存（要缓存得显式 force-cache），16 起缓存完全 opt-in、用 use cache 声明。

**展开要点**：

- 15 反转的不只 fetch：GET Handler 转动态、page 段 staleTime 归零。
- 16 的 Cache Components 走得更远：cacheComponents 开启后所有动态代码默认请求时执行。
- 官方理由：旧默认不可预期（第三方库里的 fetch 也被缓存），且与按需缓存的模型冲突。
- 升级最危险的是静默回退：页面不报错，只是每请求真实取数、接口 QPS 翻倍。
- 迁移动作是审计所有 fetch 调用点，逐个显式声明缓存意图。

**常见追问**：

- 追问：现在新项目默认是什么？→ 应对：16.4 起 create-next-app 默认开 cacheComponents，官方宣布 17 将成框架默认。
- 追问：为什么改了 NEXT_PUBLIC_ 变量必须重新构建？→ 应对：它在构建时被内联进产物，不是运行时读取。
- 追问：段配置 revalidate 还能用吗？→ 应对：cacheComponents 下被 use cache 加 cacheLife/cacheTag 取代。

#### Q13. 四层缓存分别缓存什么、又怎么失效？

**一句话结论**：请求内 memoization、Data Cache、Full Route Cache、Client Router Cache——每层缓存什么、活多久、怎么失效都不同，必须一口气说全。

**展开要点**：

- Request Memoization：同请求内重复 GET fetch，随请求结束消亡，无需失效。
- Data Cache：fetch 结果跨请求持久化，靠标签、路径或周期 revalidate 失效。
- Full Route Cache：路由级 HTML 加 RSC Payload，随段内数据失效或重新部署。
- Client Router Cache：浏览器内存里的已导航 Payload，按 staleTime 计。
- Cache Components 下前三层被 use cache 加 cacheLife、cacheTag 统一抽象。

**常见追问**：

- 追问：router.refresh() 会清哪一层？→ 应对：一层都不清，只重跑当前路由的 server 树。
- 追问：重新部署会清缓存吗？→ 应对：会，Full Route Cache 与 Data Cache 都随部署重建，这是最粗暴的失效。
- 追问：多实例部署下失效怎么同步？→ 应对：需共享 cache handler 与失效广播，否则实例间口径不一致。

#### Q14. revalidateTag、updateTag、refresh 到底怎么选？

**一句话结论**：按"作用范围加调用位置"选——revalidateTag 按标签失效（16 起双参启 SWR），updateTag 在 Action 内做"读你所写"，refresh 只刷未缓存数据。

**展开要点**：

- `revalidateTag(tag, profile)`：16 起必须双参，官方推荐 profile 用 `'max'`。
- `updateTag(tag)`：只在 Server Action 内，本次响应立刻反映新值。
- `revalidatePath(path)`：路径级整段失效，粒度最粗，最容易打穿回源。
- `refresh()`：Action 内使用，完全不动缓存，只刷新未缓存数据。
- `router.refresh()`：客户端重渲染，和 revalidatePath 的区别是高频送分题。

**常见追问**：

- 追问：revalidateTag 为什么从单参变双参？→ 应对：单参只能立即失效；双参引入 stale-while-revalidate，把"失效即卡顿"变成"失效但无感"。
- 追问：商品详情页该用哪个？→ 应对：数据侧打 cacheTag('products')，CMS 发布时在 Action 里精准失效该标签。
- 追问：为什么不能用 revalidatePath 一把梭？→ 应对：失效粒度决定回源成本，粗粒度等于把静态站退回动态站。

### 七、请求链、运行时与资产

#### Q15. Route Handler 和 Server Action 该怎么分工？

**一句话结论**：route.js 是标准 HTTP 端点，给"有第二个消费方"的接口；只有自家 UI 用的读写走组件直连或 Server Action。

**展开要点**：

- 15 起 GET Route Handler 默认动态不缓存，要静态必须显式 force-static。
- 它不在组件树内，因此不享受 fetch memoization。
- sitemap、robots、OG image 这类特殊 metadata 路由仍默认静态。
- 与 page 不能同段共存，一个路由段只能二选一。
- webhook、第三方回调、非 React 客户端是它的主场。

**常见追问**：

- 追问：全站鉴权重定向放哪层？→ 应对：粗粒度拦截放 proxy 入口，页面级条件跳转放组件里 redirect。
- 追问：GET 为什么要改成默认动态？→ 应对：与 15 的整体口径一致，默认值统一往不缓存反转，缓存必须显式。
- 追问：Handler 里读 cookies 会影响缓存吗？→ 应对：会，读了就是动态，别再指望它被静态化。

#### Q16. middleware 和 proxy.ts 有什么区别？Edge 还是 Node？

**一句话结论**：16 起 proxy.ts 取代 middleware.ts 并跑在 Node.js runtime；middleware.ts 降级为 Edge 用例专用且已废弃。默认运行时是 Node，Edge 只是受限的可选项。

**展开要点**：

- proxy.ts 可用完整 Node API，导出函数名也叫 proxy；迁移就是改名加改导出名。
- Edge Runtime 是受限 JS 运行时，多数数据库驱动与 fs 不可用，换来毫秒级冷启动。
- 入口层只做"快决策"：鉴权粗判、重写、分流、A/B、bot 检测。
- 重逻辑（连库、查密钥库）必须退回 Node 侧，别搬进入口。
- `export const runtime = 'edge'` 官方已标注 deprecated，重心回到 Node。

**常见追问**：

- 追问：为什么在 middleware 里连数据库会挂？→ 应对：Edge 下驱动不可用，只能绕 HTTP；迁到 proxy.ts 才解除限制。
- 追问：proxy 里能做细粒度权限吗？→ 应对：只做粗粒度，细粒度留给页面与服务端组件，避免两处维护。
- 追问：全站鉴权到底写在哪？→ 应对：入口统一拦截加页面内 redirect 兜底，两层分工写清楚。

#### Q17. next/image 和 next/font 各自解决什么？16 改了什么默认？

**一句话结论**：image 负责格式转换、尺寸适配、懒加载、防布局偏移四件事；font 在构建时下载并自托管字体，自动消除字体切换带来的布局偏移。

**展开要点**：

- 16 收紧默认：qualities 只留 75、图片缓存 TTL 提到 4 小时、尺寸档去掉 16。
- 16 默认屏蔽本地 IP 优化、重定向上限 3 次，本地 src 带查询串要 localPatterns。
- 远程图必须配 remotePatterns（images.domains 已废弃），sharp 需不低于 0.35.5。
- font 构建时自托管，无第三方请求，自动 size-adjust 加 preload。
- 两者的共同点是"把首屏指标（LCP、CLS）的常见坑收进框架"。

**常见追问**：

- 追问：为什么默认 quality 只留 75？→ 应对：绝大多数项目只产出一个档位，白名单收敛后变体数显著减少。
- 追问：图片优化有安全成本吗？→ 应对：有，优化器就是攻击面；2026-10 那轮修复的要求就是 sharp 升级。
- 追问：字体优化消除了哪三个坑？→ 应对：外链延迟、布局偏移、字体闪烁，靠自托管加 size-adjust 一次解决。

#### Q18. metadata 和 SEO 该怎么做？

**一句话结论**：两条路——静态 metadata 导出用于简单场景，generateMetadata 按 params/searchParams 动态生成；再配 sitemap、robots、OG 图的文件约定。

**展开要点**：

- 覆盖 title、description、OG、canonical 等字段，两者在同一路由段只能二选一。
- title 有 default/template/absolute：模板只套子段，且必须配 default。
- generateMetadata 的 params 也是异步的，且只能写在 server 组件里。
- 元数据自根段向页逐段解析，是浅合并：openGraph 整段替换，子段只写 title 会丢父段描述。
- OG 图用 ImageResponse 代码生成，一份模板吃遍全站动态文案。

**常见追问**：

- 追问：为什么 OG 图不切图而用代码生成？→ 应对：标题、价格、作者每页都不同，代码生成才覆盖长尾且随构建更新。
- 追问：metadata 写进慢查询会怎样？→ 应对：它就是页面渲染的一部分，等于给 TTFB 直通车，该缓存就 use cache。
- 追问：只写 metadata 就算 SEO 做完了吗？→ 应对：不够，还要选对渲染策略，保证 HTML 里真有内容。

## 经典对比与选型

**表一：Pages Router 与 App Router**

| 维度 | Pages Router | App Router | 怎么选 |
| --- | --- | --- | --- |
| 数据获取 | getServerSideProps/getStaticProps，页面级 | server 组件 async/await，组件级直连 | 新代码一律用 App |
| 渲染粒度 | 整页二选一（SSR 或 SSG） | 段级混用加流式 | 要动静混合必须 App |
| 布局 | 单一 _app 嵌套 | 嵌套 layout，跨导航保状态 | 有持久布局诉求选 App |
| 组件模型 | 全部是 client 组件 | 默认 server 加 use client | 团队不熟 RSC 先小范围试点 |
| 数据变更 | API Routes | Server Actions | 新的写操作走 Action |
| 缓存 | 无框架缓存层 | 四层缓存与 use cache | 要精细缓存治理才值得迁 |

结论：新项目直接 App Router；存量按路由渐进迁移，先对齐缓存语义再动入口。

**表二：Server Component 与 Client Component**

| 维度 | Server Component | Client Component | 怎么选 |
| --- | --- | --- | --- |
| 能力 | async 取数、直连数据源 | state、effect、事件、浏览器 API | 需要交互才 client |
| bundle | 零占用 | 计入客户端体积 | 边界越靠叶子越好 |
| 运行位置 | 仅服务端 | 两端（SSR 加水合） | 要用浏览器 API 必须 client |
| 跨边界 | 只能传可序列化 props | 同样不能传函数 | 传不了就用 children 穿 |
| 典型场景 | 列表、详情、SEO 正文 | 表单、弹窗、图表 | 一页通常两者混用 |

结论：默认写 server，把 `'use client'` 精确点在交互叶子上，别在入口或 layout 上标。

**表三：静态渲染与动态渲染**

| 维度 | 静态渲染（SSG/ISR） | 动态渲染（SSR） | 怎么选 |
| --- | --- | --- | --- |
| HTML 生成 | 构建时或周期再生 | 每个请求 | 能静态就不要动态 |
| 首屏延迟 | 最快，可直接走 CDN | 取决于服务端计算与依赖 | 营销与内容页选静态 |
| 数据新鲜度 | revalidate 周期内可能是旧值 | 永远最新 | 库存、行情类走动态 |
| 成本 | 一次构建摊薄 | 随流量线性增长 | 大流量页先想静态化 |
| 典型场景 | 文档、营销页、商品列表 | 购物车、个人中心 | 同站混用，按段划边界 |

结论：默认静态，个性化与实时部分用 Suspense 或动态段切开，而不是整页退化成 SSR。

## 场景题速答

**场景一：首屏慢，要从哪几个方向优化？**

- 先定位：分清是 TTFB、LCP 还是水合慢，用 16+ dev 日志的 Compile/Render 分列看。
- 静态化：能 SSG/ISR 的页面别走 SSR，营销页不该按请求渲染。
- 拆 await：layout/page 里的重取数下放到 loading/Suspense，或加 use cache。
- 减 JS：边界下沉到叶子，第三方库薄包装，图片走 next/image。

**场景二：数据改了但页面不更新，怎么查缓存失效？**

- 先确认版本口径：15+ 默认不缓存，问题常是"以为缓存了"或"以为失效了"。
- 分层排查：是 Data Cache 没失效，还是 Client Router Cache 还捧着旧 Payload。
- 换工具：整路径 revalidatePath 收敛成标签级，或 Action 内 updateTag。
- 多实例：确认 cache handler 与失效广播是否真的共享。

**场景三：全站鉴权该落在哪一层？**

- 入口：proxy.ts 做登录态粗判与重定向，一次写完全站生效。
- 页面：细粒度权限在 server 组件里 redirect，数据层再校验一次。
- 写操作：每个 Server Action 函数体内独立鉴权，它是公网端点。
- 禁忌：别把数据库查询与重业务逻辑搬进入口层。

**场景四：出现水合（hydration）报错怎么定位？**

- 定位：两端首屏渲染结果不一致，常见是时间、随机数、直接读浏览器 API。
- 修法：把非确定性值挪到 useEffect 之后再渲染，或让该段只在客户端出。
- 排查：按 React 专题的水合清单逐项比对，别只看控制台第一行。
- 注意：水合不一致不只是警告，会让交互与首屏指标一起变差。

**场景五：升级到 16 后构建失败或页面变慢怎么办？**

- build 失败：先查并行路由 slot 是否缺 default.js。
- 报异步警告：params、cookies 没 await，用官方 codemod 批量改。
- 页面变慢：审计 fetch 是否因默认值反转静默回退成每请求取数。
- 图片不显示：补 remotePatterns 与 localPatterns 白名单。

## 易错点

- **"fetch 默认缓存"** → 正确口径：那是 13/14 的语义；15 起默认不缓存，16 起缓存完全 opt-in，答之前先报版本基线。
- **"router.refresh() 会清服务端缓存"** → 正确口径：它只重跑当前路由的 server 树并最小调和，Data Cache 与 Full Route Cache 一个都不动。
- **"'use client' 的组件只在浏览器执行"** → 正确口径：SSR 预渲染时它在服务端也执行一次，"client"指代码进 bundle、可水合交互。
- **"Server Action 是内部调用，不用鉴权"** → 正确口径：它是公网可达的 POST 端点，参数完全受客户端控制，鉴权与校验必须写在函数体内。
- **"middleware 里可以直接连数据库"** → 正确口径：Edge Runtime 下多数驱动不可用；16 起迁到 proxy.ts（Node runtime），但入口层仍只该做快决策。

## 文末速记

1. Next.js 是元框架，卖的是"路由 + 渲染 + 数据 + 构建部署"的整合，代价要跟着说。
2. 新项目直接 App Router；迁移最贵的是缓存语义对齐与 async API 改写。
3. 目录是 URL 段，page 才是路由；layout 持久、template 重建、loading 是流式边界。
4. 16 起并行路由 slot 必须显式 default.js，params 一律 await。
5. 静态还是动态，看有没有碰动态 API 与请求时数据；一个动态 API 会让整段动态。
6. SSG/ISR 管何时生成，流式管怎么到达，PPR 管一段 UI 能否动静混合。
7. 默认 server；`'use client'` 是模块图入口，标在叶子上，client 组件两端都执行。
8. 缓存必答版本：13/14 缓存一切、15 全部反转、16 完全 opt-in。
9. 失效按范围选：revalidateTag（16 起双参）、updateTag（读你所写）、refresh（只刷未缓存）。
10. 写操作走 Action、给别人用走 Handler；密钥不进 NEXT_PUBLIC_，重逻辑不进 Edge 入口。

> 本文是 80% 场景速记版，完整深挖版见 [Next.js 常见面试题总结](summary.md)。
