# 部署形态与运行时：Vercel、self-hosting 与环境配置

> 一句话概括：Next.js 应用「跑在哪」决定了「能用什么」——部署目标（Vercel / Node.js server / 静态导出）圈定能力边界，运行时（Node.js / Edge）圈定 API 边界，环境变量体系圈定「构建期还是运行期」的取值边界；self-hosting 之所以是面试高频话题，是因为 Vercel 帮你默默做掉的事（缓存共享、图片优化、版本对齐、优雅停机）在这里全都要自己负责。

预计阅读时间：大约 70 分钟

所属主题：[Next.js 常见面试题总结](summary.md)

本文以 **Next.js 16（2025-10-21 GA，Active LTS 16.4.x）** 为基线，版本归属单独标注：Next.js 15.x 已于 16 发布当日起进入 Maintenance LTS，安全维护经官方延期至 **2027-01-31**；middleware → proxy 改名、Turbopack 默认化、Build Adapters（16 alpha → 16.2 stable）、缓存模型 cacheComponents 均为 16 系变化。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」组织；缓存模型本身（`use cache`/Data Cache/失效）见 [缓存系统](caching-system.md)，渲染形态（SSG/ISR/PPR）见 [渲染策略](rendering-strategies.md)，本文只讲「部署出去之后」的事。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.3、4.1~4.3、5.1、9 | 四种部署形态各丢什么、`NEXT_PUBLIC_` 为什么改了不生效 |
| 中级（1~3 年） | 全部，重点 2.1~2.2、3、4.4、6.1 | cache handler 多实例共享、运行时选型、instrumentation 接观测 |
| 高级（3 年+） | 2.3~2.6、5.2、6.3、7 全部 | 多实例一致性、version skew、优雅停机、安全公告节奏与升级 SLA |
| 选型/架构 | 1.1~1.4、2.5、3.4、7.1、7.3 | 部署目标决策、Build Adapters 与平台生态、版本支持策略 |

目录：

1. 部署目标矩阵：Vercel、Node.js server、静态导出与混合形态
2. Self-hosting 工程实践
3. 运行时选择：Node.js runtime 与 Edge runtime
4. 环境变量体系（必考）
5. next.config 常用配置速查
6. 可观测性与运维
7. 安全与升级纪律
8. 高频追问集
9. 参考资料

---

## 1. 部署目标矩阵：Vercel、Node.js server、静态导出与混合形态

### 1.1 官方部署形态对照表

**结论**：官方按「功能支持度」而非厂商划分部署目标——Node.js server 与 Docker 支持全部特性，静态导出受限，第三方平台取决于 Adapter 实现程度。选部署目标本质是在回答一个问题：**这个应用需要多少「服务端运行时能力」**。

官方部署文档的原文表格：

| Deployment Option | Feature Support | 典型载体 |
| --- | --- | --- |
| Node.js server | **All** | 任意支持 Node.js 的托管（云主机、K8s、Railway 等），`next build` + `next start` |
| Docker container | **All** | Kubernetes、各云容器平台；`output: 'standalone'` 产出最小化镜像 |
| Static export | **Limited** | 任何能伺服静态文件的 Web 服务器（S3、Nginx、GitHub Pages） |
| Adapters | **Varies** | 第三方平台经 Adapter API 接入；「verified adapters」（Vercel、Bun）跑完整兼容性测试套件 |

**机制**：`next start` 启动的是一个完整功能的 Node.js 服务器——ISR 再生、Image Optimization 运行时变换、Server Actions、Route Handlers 的动态逻辑全在这里发生。静态导出则把「服务端」压缩为「构建期」：`output: 'export'` 下 Server Component 在 `next build` 时执行并落成 HTML 文件，之后不再有服务端。Vercel 这类平台托管是第三条路：能力上等同 Node.js server（All），但缓存、再生、图片变换被收敛到平台统一基础设施，应用侧不再各自为政——后文多处安全公告中「self-hosted 才受影响、Vercel 不受影响」的表述正是这条分界线的直接证据。

**边界与代价**：

- 「All」不是免费的：Node.js server / Docker 自托管意味着 **可用性、扩缩容、缓存一致性、安全补丁全部自己扛**（第 2、7 章）；
- 「Limited」丢的是服务端运行时本身（1.3 详列）；
- 「Varies」的第三方平台要逐项核对适配器支持面，官方只对 verified adapters 的测试套件背书。

**实践/追问**：决策顺序建议「先看特性需求，再看运维能力」：需要 ISR/Server Actions/Image 变换 + 不想管基础设施 → 平台托管；需要全部特性 + 有容器基础设施与运维人力 → Docker/self-host；纯内容站 + 构建期可完成一切 → 静态导出。

```mermaid
flowchart TD
    A["应用需要服务端运行时吗？<br/>（ISR / Server Actions / Image 运行时变换 / 动态 Route Handler）"] -->|"不需要，构建期可完成"| B["静态导出 output: 'export'"]
    A -->|"需要"| C{"谁负责基础设施？"}
    C -->|"平台托管（不想管缓存/扩缩容/补丁）"| D["Vercel 等平台<br/>（verified adapter，能力=All）"]
    C -->|"自己有 K8s/云主机与运维"| E["Node.js server / Docker<br/>（next start 或 standalone 镜像，能力=All）"]
    E --> F["第 2 章：缓存共享、多实例一致性、<br/>观测与优雅停机都要自己实现"]
```

### 1.2 Vercel：平台托管把哪些事「收走了」

**结论**：Vercel 作为 Next.js 的官方平台与首个 verified adapter，核心价值不在「多几个功能」，而在把 self-host 章节里的四件难事——**缓存与失效的统一、ISR 再生调度、Image Optimization 运行时、部署间版本对齐**——收敛到平台层，应用代码不再感知「多实例」。

**机制**（对照第 2 章逐条成立）：self-host 下要写 cache handler 才能跨实例共享 Full Route Cache/Data Cache（2.2），平台上缓存与失效天然统一；self-host 下滚动发布要处理 version skew（2.3），平台上由部署 ID 与 CDN 层处理；self-host 下 Image Optimization 依赖 sharp 与磁盘缓存（2.4），平台上由平台图像服务承担。官方安全公告多次以「Applications deployed on Vercel are not affected」界定 self-hosted-only 漏洞（如 2026-09 公告的 SSG/ISR 缓存投毒），佐证缓存层职责归属不同。

**边界与代价**：

- 平台托管 = 把运行时控制权换出去：自定义 Node 服务行为、进程内状态、特定合规部署形态受限；
- 成本模型与流量绑定，重流量站点的账本要自己算；
- 「零配置」仅指框架能力开箱即用，企业级治理（自定义 WAF、合规审计）仍要平台内配置。

**实践/追问**：面试中「Vercel 和自托管怎么选」的正确答法不是罗列优缺点，而是回答「**缓存一致性与版本对齐这两件事，你的团队想不想自己负责**」——技术特性两边都能拿到，差别在运维责任归属（见 8.4）。

### 1.3 静态导出：`output: 'export'` 的能力清单

**结论**：静态导出把 Next.js 当「多页 SSG 生成器」用——`next build` 后每个路由落成一个 HTML 文件进 `out/` 目录，可部署到任何静态服务器。代价是**所有需要 Node.js 服务器或构建期无法计算的动态逻辑全部不可用**，官方明确列出 13 项不支持清单。

不支持清单（官方文档逐项）：

| 不支持 | 原因 |
| --- | --- |
| ISR | 没有服务端就没有「按周期再生」 |
| Server Actions | 没有端点可接收提交 |
| Proxy | 同上（16 起的文件约定，见 [proxy 与 Route Handlers](proxy-and-route-handlers.md)） |
| Image Optimization 的默认 loader | 运行时变换需要服务端；改用自定义 loader（如 Cloudinary）绕行，官方提醒「images are optimized at runtime, not during the build」 |
| Rewrites / Redirects / Headers | 这三个配置依赖服务器在请求期介入 |
| Cookies / Draft Mode | 请求期状态 |
| 依赖 Request 的 Route Handlers | 仅支持 `GET` 且必须 `export const dynamic = 'force-static'`，在构建期落成静态文件 |
| 动态路由 `dynamicParams: true` / 未配 `generateStaticParams` | 构建期无法穷举的路由不存在 |
| Intercepting Routes | 依赖请求期路由逻辑 |

**机制**：静态导出下 Server Components「will run during the build, similar to traditional static-site generation」，组件渲染为静态 HTML + 客户端导航用的静态 payload；客户端取数退回 SPA 模式（如 SWR）。启用不支持特性时行为「similar to setting the `dynamic` option to `'error'` in the root layout」——官方原句限定 `next dev` 期直接报错而非静默降级（build 期行为官方未明示，以当版文档为准）。

**边界与代价**：静态导出丢掉的不只是 ISR/Actions 这几个「功能名」，而是**整个运行时**——任何「请求时才能确定」的东西（个性化、A/B、按请求取数）都不存在。RSC 的价值（server 组件不进 bundle）仍然保留，因为那部分发生在构建期。

**实践/追问**：适用场景收窄为文档站、营销页、纯内容博客；一旦出现「登录态头部」「评论区」这类动态洞，就该回到 Node server 或平台托管（Partial Pre-rendering 思路，见 [渲染策略](rendering-strategies.md)）。

### 1.4 混合形态：CDN + origin

**结论**：生产环境的 Node server / Docker 形态几乎从不裸奔——前面永远有 CDN 或反向代理。混合形态的关键是**让 CDN 缓存「该缓存的」（静态资产与 ISR 页），把「不能缓存的」（动态页）原样回源**，而 Next.js 已经替你把 Cache-Control 头按页面类型自动设好。

**机制**（self-hosting 指南口径）：

- 含内容哈希的静态资产：`public, max-age=31536000, immutable`，且 **不可覆盖**（"It cannot be overridden"）——CDN 放心长缓存；
- ISR 页：`s-maxage: <revalidate>, stale-while-revalidate`——CDN 按 revalidate 周期缓存并在后台再生；`revalidate: false` 时默认一年缓存；
- 动态渲染页（触碰 cookies/headers 等动态 API）：`private, no-cache, no-store, max-age=0, must-revalidate`——CDN 不许缓存。

**边界与代价**：这套自动头生效的前提是「your CDN/reverse proxy must respect these directives and cache-key variability」——不尊重 `s-maxage` 或混淆缓存键的 CDN 会绕过缓存或串页；另一侧，流式响应要求代理关闭缓冲（nginx 加 `X-Accel-Buffering: no`，2.1 展开），否则 Streaming SSR/PPR 的 shell 先行优势被代理吃掉。静态资产可用 `assetPrefix` 分流到独立域/CDN，代价是额外的 DNS+TLS 握手时间。

**实践/追问**：排查「CDN 不缓存我的页面」时先看响应头属于上表哪一类——大概率是页面误触了动态 API，导致整页被打成 `private, no-store`（这也是 [缓存系统](caching-system.md) 中「静默回退为每请求取数」的 HTTP 层镜像）。

---

## 2. Self-hosting 工程实践

### 2.1 官方 self-hosting 指南的基线

**结论**：官方 self-hosting 指南的基线很朴素：`next start` 即完整功能服务器，但官方明确建议**不要把它直接暴露到公网**——前置一台反向代理（推荐 nginx）承担请求校验与安全职责，让 Next 进程专心渲染。

**机制**：

- 反向代理的官方理由：拦截畸形请求、慢连接攻击、限制 payload 大小、限流等，"letting Next.js dedicate its resources to rendering rather than request validation"；
- **流式响应必须在代理层关缓冲**：nginx 类代理默认缓冲上游响应，会破坏 Streaming SSR 的逐步到达。官方给出的姿势是在 next.config 里给响应加 `X-Accel-Buffering: no` 头：

```js
// next.config.js —— 让 nginx 不缓冲流式响应
module.exports = {
  async headers() {
    return [
      {
        source: '/:path*{/}?',
        headers: [{ key: 'X-Accel-Buffering', value: 'no' }],
      },
    ];
  },
};
```

- 端到端要求：负载均衡器须支持 chunked transfer encoding 或 HTTP/2 streaming（部分云 LB 默认缓冲，如 AWS ALB + Lambda 集成），LB 与 Next 之间的每一跳代理都须透传 chunked 响应；使用 PPR 时流式支持是硬要求。

**边界与代价**：self-hosting 指南**没有**给出 gzip/brotli 压缩层的配置细节——「压缩在代理层统一做（brotli/gzip）、避免与 Node 侧 `compress` 双重压缩」属于工程惯例，落地时以所用代理与 next.config `compress` 配置的文档为准；缓存头配合则反之，是官方明确展开的内容（1.4）。

**实践/追问**：一条 nginx 配置至少核对四件事——转发 Host/X-Forwarded-* 头、关闭 `proxy_buffering`（或响应头 X-Accel-Buffering）、尊重 `Cache-Control`/`s-maxage`、超时大于应用最慢页面的渲染时间。

### 2.2 ISR 与缓存共享：多实例的高频踩坑

**结论**：**默认情况下，ISR 再生与缓存的存储是「每实例各一份」的**——官方原文："Caching and revalidating pages (with Incremental Static Regeneration) use the same Next.js server cache. By default, this cache is stored on the local filesystem (on disk) of each Next.js server instance." 多实例部署时不做改造，就会出现「实例 A 上 `revalidateTag` 了、实例 B 还在发旧页」的经典事故。

**机制**：

- 默认缓存 = 进程内内存（默认上限 50MB，`cacheMaxMemorySize` 可调）+ 本实例磁盘；Kubernetes 下"each pod will have a copy of the cache"；
- 解法是把缓存外置：`cacheHandler` 指向自定义 handler 类（实现 `get` / `set` / `revalidateTag` / `resetRequestCache` 四个方法），配合 `cacheMaxMemorySize: 0` 关掉内存缓存：

```js
// next.config.js —— 缓存外置到共享存储
module.exports = {
  cacheHandler: require.resolve('./cache-handler.js'),
  cacheMaxMemorySize: 0, // disable default in-memory caching
};
```

```mermaid
flowchart LR
    subgraph 未改造["默认：各实例独立"]
      A1["实例 A<br/>内存+本地磁盘缓存"] -->|"revalidateTag 只失效本实例"| A1
      A2["实例 B<br/>自己的缓存副本"] -->|"继续发旧页"| U["用户"]
      A1 --> U
    end
    subgraph 改造后["cacheHandler 外置共享存储（Redis/S3）"]
      B1["实例 A"] --> H["cache-handler.js<br/>get/set/revalidateTag/refreshTags"]
      B2["实例 B"] --> H
      H --> S[("共享存储<br/>按 tag 建索引")]
      B1 -->|"revalidateTag 全实例生效"| S
    end
```

- 官方给 handler 列了**五条生产硬性要求**：① 存到每实例都可达的存储（进程内 `Map` 等于没改）；② 用 TTL 或容量淘汰限制规模；③ 实现必须支持 `Buffer`（如 `rscData`）与 `Map`（如 `segmentData`）的序列化——`JSON.stringify` 直接会踩出 `segmentData.get is not a function` 或 `failed to pipe response`；④ 按 tag 建索引且索引放共享存储：页面/路由的 tag 在响应头 `x-next-cache-tags`（`data.headers`），`fetch` 条目的 tag 在 `ctx.tags`，保证一个实例上的失效覆盖所有实例；⑤ 处理存储故障（超时、断连）；
- **跨实例 tag 协调**：官方原文 "By default, calling `revalidateTag()` on one instance only invalidates the cache on that instance."——handler 里实现 `refreshTags()`（每次请求前被调用，从共享存储同步 tag 状态）才能让失效广播化；
- Next 16 的 cacheComponents 体系对应升级：为 `'use cache'` 配后端用 `cacheHandlers`（复数）配置，配合 `'use cache: remote'` 声明远程缓存（self-hosting 指南口径）；社区有 Redis 版生产实现（官方 `examples/cache-handler-redis` 及社区包）。

**边界与代价**：cache handler 只解决「缓存条目放哪、失效如何广播」；**失效语义仍由应用代码决定**——`revalidatePath` 本质是「以特殊默认 tag 调 `revalidateTag`」的便捷层，跨实例正确性依赖共享索引（见 [缓存系统](caching-system.md) 的失效清单）。改造后每次读缓存多一跳网络（Redis 毫秒级），TTFB 换一致性，通常划算但不免费。

**实践/追问**：面试高频追问「ISR 多实例为什么不一致」——标准答案是「默认缓存绑定实例的本地内存/磁盘，失效又只发生在收到调用那个实例」（8.2）。改造验收标准：在实例 A 触发写操作 + `revalidateTag`，立刻反复请求并命中实例 B，观察是否还能拿到旧页。

### 2.3 多实例一致性：加密密钥、deploymentId 与 version skew

**结论**：多实例/滚动发布的第二类坑与缓存无关，而是**「构建产物」与「运行实例」之间的版本错位（version skew）**——用户浏览器里跑着旧 build 的 JS，请求打到新 build 的服务器上。

**机制**（三项官方设施）：

| 设施 | 解决什么 | 做法 |
| --- | --- | --- |
| `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` | Server Function 加密密钥默认**每次构建随机生成**，多实例跑不同 build 会报 "Failed to find Server Action" | 构建时注入固定密钥（base64、AES 16/24/32 字节），"The key is embedded in the build output and used automatically at runtime" |
| `deploymentId` | version skew 的三类表现：Missing assets（请求已不存在的 JS/CSS）、Server Function mismatches（旧 build ID 调用）、Navigation failures（旧预取数据与新服务器不兼容） | 配置后静态资产带 `?dpl=<deploymentId>`、导航请求带 `x-deployment-id` 头，服务端比对不一致即触发 **hard navigation（整页刷新）** 兜底 |
| `generateBuildId` | 同一 build 要能被多个容器启动（回滚/扩容场景） | 返回 git hash 等稳定 ID；注意配置 `deploymentId` 后改由 deployment ID 检测 skew |

**边界与代价**：hard navigation 是「不出错」的代价——"there may be a loss of application state… component state like `useState` would be lost"（URL 与 localStorage 保留）；`supportsImmutableAssets` 配不可变静态资产可让资产跨部署共享，从根上减少 skew 场景，免去反向代理层追踪部署 ID 或蓝绿发布。

**实践/追问**：滚动发布的验收清单：固定 Server Function 密钥 → 配置 `deploymentId` → 发版期间用自动化点检「旧页面上点新链接」是否平滑降级为整页刷新而非白屏/报错。

### 2.4 Image Optimization 自托管：sharp 与磁盘缓存

**结论**：`next/image` 的运行时变换在 `next start` 自托管下"works self-hosted with zero configuration"——但零配置不等于零职责：优化后的图片与 ISR 缓存一样落在**实例本地磁盘**，且图像库 sharp 的版本直接进入你的安全面（7.2 的 2026-10 SVG RCE 就在这条链上）。

**机制与要点**：

- 想把图片变换拆成独立服务/上第三方：配自定义 image `loader`（静态导出下这是唯一姿势）；
- 缓存 TTL 由 `minimumCacheTTL` 控制（Next 16 起默认值从 60 秒提高到 **4 小时**，16 公告口径：降低无 cache-control 头图片的再验证成本；完整 Image 机制见 [图片、字体与 Metadata](images-fonts-and-metadata.md)）；
- glibc 系 Linux 上官方提醒可能需要额外配置防止内存占用过高（指向 sharp 的 Linux 内存分配器文档）；
- 也可以 `unoptimized` 整体关掉优化、保留 `next/image` 的其余收益（布局防 CLS 等）。

**边界与代价**：磁盘缓存在多实例下同样是「每实例一份」——不同实例各自优化同一张图，首次访问各自回源一次；实例磁盘是临时的（容器重建即失），缓存命中率被压低。把 `/_next/image` 流量视为**公网攻击面**：SVG 解码历史上有 RCE 前科（7.2），`dangerouslyAllowSVG` 保持默认关闭、`remotePatterns` 最小化。

**实践/追问**：自托管图片优化的巡检项：`npm ls sharp` 核对版本、磁盘缓存目录的容量与清理策略、CDN 是否缓存了 `/_next/image` 的变换结果（缓存对了能挡掉绝大多数变换请求）。

### 2.5 Build Adapters API：平台适配的官方通道

**结论**：第三方平台要正确托管 Next.js，需要介入构建流程并处理构建产物——官方为此提供了 **Adapters API**：Next 16 中以 `experimental.adapterPath` 引入（alpha），**16.2 起转 stable**（官方原文："Adapters are now stable. This is a new API that allows platforms to customize the build process."）。

**机制**：

- 配置项为 `adapterPath`，由"deployment platforms or custom build integrations that need to modify the Next.js configuration or process the build output"使用；
- 官方维护 **verified adapters** 名单：Vercel 与 Bun（"open source, run the full Next.js compatibility test suite, and are hosted under the Next.js GitHub organization"）；Cloudflare 与 Netlify 的 verified adapter 官方标注为开发中；
- 16.2 同步发布公开 adapter 测试套件与工作组（blog 索引口径："a public adapter test suite, and a working group for more consistent deployment across platforms"），用于约束各平台行为一致。

**边界与代价**：Adapters API 解决的是「平台如何忠实运行 Next.js 16 的特性集」（含 proxy.ts 等新约定），不改变部署形态矩阵——平台能力仍是 "Varies"，未验证适配器的支持面要逐项确认。OpenNext 等社区适配器项目在此生态中活跃，但其对 proxy.ts 与 Next 16 特性的具体支持范围**未经官方页面核实**，以各项目文档为准。

**实践/追问**：选第三方平台时的三个核验问题：是否 verified adapter（或自证跑通测试套件）、ISR 与 `use cache` 的后端由谁提供、proxy.ts 是否被正确执行。

### 2.6 优雅停机：SIGTERM 之后的 10~30 秒

**结论**：自托管进程会收到 `SIGINT`/`SIGTERM`，Next.js 服务器的行为是官方承诺的："finish in-flight requests and execute any pending `after()` callbacks before exiting"——但**排空窗口要平台配合给够**。

**机制**：官方建议平台提供 **10~30 秒**的可配置排空期；`after()` 在 `next start` 下 fully supported，意味着「响应已发出、回调还在跑」的任务（写审计日志、发事件）也有机会完成。

**边界与代价**：排空期 < 最长在途请求时间时会截断请求；K8s 下还要配 `terminationGracePeriodSeconds` 与 preStop 延迟，避免 endpoint 摘除与 SIGTERM 之间的竞态。

**实践/追问**：验收方式：压测中发 `SIGTERM`，观察在途请求全部拿到完整响应、`after()` 回调日志完整、进程在窗口内自行退出。

---

## 3. 运行时选择：Node.js runtime 与 Edge runtime

### 3.1 两种运行时对照

**结论**：Next.js 官方定义两种服务端运行时——**Node.js runtime（默认，拥有全部 Node.js API，承担应用渲染）** 与 **Edge runtime（API 受限的子集，面向网络边缘的轻逻辑）**。选型不是「哪个快」，而是「这段代码需要哪些 API、离用户多近」。

官方 Edge Runtime 文档口径："The **Node.js Runtime** (default), which has access to all Node.js APIs and is used for rendering your application. The **Edge Runtime** which contains a more limited set of APIs, used in Proxy."

| 维度 | Node.js runtime | Edge runtime |
| --- | --- | --- |
| API 面 | 全部 Node.js API（fs、net、原生模块） | Web API 子集：`fetch`/`Request`/`Response`/`Headers`、Streams、`crypto`/SubtleCrypto、`TextEncoder` 等；**原生 Node API 不支持**（官方："you can't read or write to the filesystem"） |
| ISR | 支持 | **不支持**（官方 caveats 原文） |
| 模块形态 | CommonJS/ESM 皆可 | 仅 ESM，直接 `require` 不允许；node_modules 须为 ESM 且不用原生 API |
| 动态求值 | 无限制 | `eval`、`new Function`、`WebAssembly.compile/instantiate` 不可用；不可达代码可用 `unstable_allowDynamic` glob 放宽（执行到仍会抛错） |
| 冷启动/体积 | 常驻进程，启动慢于边缘 | 轻量、近用户，冷启动快 |
| 流式渲染 | 支持 | 依赖部署适配器（"Both runtimes can support streaming depending on your deployment adapter"） |

### 3.2 Edge 的能力边界与 Next 16 的定位收敛

**结论**：Edge runtime 在 Next.js 16 的官方定位进一步收窄——**proxy.ts 固定运行在 Node.js runtime**，Edge 的现存出口只剩仍可用的（已弃用的）`middleware.ts`。官方 16 公告原文："`proxy.ts` replaces `middleware.ts` and makes the app's network boundary explicit. `proxy.ts` runs on the Node.js runtime." 以及 "The `middleware.ts` file is still available for Edge runtime use cases, but it is deprecated and will be removed in a future version."

**机制与边界**：

- Edge 不支持 ISR、不支持原生 Node API，意味着依赖这些能力的页面/路由**无法**简单搬到 Edge；
- 第三方包在 Edge 下「能用」的标准是 ESM 且无原生绑定——重依赖 Node 生态的库（ORM、加密原生模块）直接出局；
- 16 的 Edge Runtime 文档把 Edge 的用途锚在 Proxy 一类网络边界场景，而 proxy 主体已转 Node——文档同时保留 Edge API 参考与 caveats，说明 Edge 并未移除，而是从「通用段选项」收敛为「特定网络边界场景」；历史上路由段可用 `export const runtime = 'edge'` 声明，现行文档已标 deprecated——仍可写但官方建议移除该导出（`experimental-edge` 值 15.0 已废弃；现行口径以 [proxy 与 Route Handlers](proxy-and-route-handlers.md) 6.1 与官方 runtime 配置页为准）。

**实践/追问**：存量代码里 `middleware.ts` + Edge 的组合不必恐慌性迁移——它是「deprecated 但可用」；真正要规划的是它最终移除时的去向：鉴权/重写逻辑迁入 `proxy.ts`（Node runtime，逻辑不变），确需边缘部署的轻逻辑交给平台侧边缘产品或 CDN 层。

### 3.3 选型判断

**结论**：两条硬规则——**依赖数据库直连、Node API、ISR 的代码留在 Node.js runtime；确有「全球近用户 + 极轻逻辑」诉求（会话粗判、A/B 分流、Header 改写）才考虑 Edge**。

| 信号 | 结论 |
| --- | --- |
| 用了 ORM/数据库驱动、`fs`、原生模块 | 只能 Node runtime |
| 页面用 ISR / `use cache` 持久缓存 | Node runtime（Edge 不支持 ISR） |
| 逻辑只是读 cookie/header、改写 URL、302 | Edge 可用且延迟最低（但 16 起 proxy 主路径已固定 Node，先看 proxy 是否够用） |
| 依赖 `eval` 或动态 require 的老库 | Edge 直接不可用（除非 `unstable_allowDynamic` 且运行期不触达） |

**边界与代价**：Edge 的「快」是拿 API 面换的——运行时选型的错误通常在 CI 早期就暴露（打包报错），但也存在「本地 dev 正常、边缘部署才崩」的尾部场景，关键路径上要有一条 Edge 形态的集成测试。

---

## 4. 环境变量体系（必考）

### 4.1 加载优先级：五层查找序

**结论**：Next.js 按固定顺序查找环境变量、**找到即停**（官方："Environment variables are looked up in the following places, in order, stopping once the variable is found"）——越靠前优先级越高，`process.env` 里已有的值永远压过 `.env` 文件。

| 优先级 | 来源 | 说明 |
| --- | --- | --- |
| 1 | `process.env` | 宿主环境已注入的变量（Docker/K8s/CI 注入走这里，最优先） |
| 2 | `.env.$(NODE_ENV).local` | 如 `.env.production.local` |
| 3 | `.env.local` | **`NODE_ENV=test` 时不加载**（保证测试结果跨机器一致） |
| 4 | `.env.$(NODE_ENV)` | 如 `.env.development` / `.env.production` |
| 5 | `.env` | 全环境默认值 |

**机制与边界**：

- `NODE_ENV` 未显式赋值时，`next dev` 自动为 `development`，其余命令（含 `next build`/`next start`）为 `production`——所以「构建时读 `.env.production`、本地 dev 读 `.env.development`」是默认行为而非配置出来的；
- `/src` 目录项目：`.env*` 文件**只从项目根加载**，不放 `src/` 里；
- 变量值支持引用展开（`TWITTER_URL=https://x.com/$TWITTER_USER`），字面 `$` 要转义为 `\$`；
- Next 运行时之外（ORM CLI、测试 runner）要复现同一套加载逻辑，用 `@next/env` 的 `loadEnvConfig(projectDir)`——官方内部同款；
- 测试环境：`.env.test` 应入库、`.env.test.local` 不入库，`.env.development`/`.env.production` 在 test 下不加载。

**实践/追问**：`.env.local`「最高优先级的本地覆盖」这一定位是双刃剑：它能救急（临时覆盖远端配置），也能让「本地好好的、CI 上就崩」——排查环境差异时先 `process.env` 再逐层查 `.env*` 文件，顺序与表一致。

### 4.2 `NEXT_PUBLIC_`：构建期内联机制

**结论**：`NEXT_PUBLIC_` 前缀的本质是**把值在 `next build` 时硬编码进客户端 JS**——官方原文："Next.js can 'inline' a value, at build time, into the js bundle that is delivered to the client, replacing all references to `process.env.[variable]` with a hard-coded value." 所以「改了环境变量但线上没变」不是 bug，是机制。

**机制**：

```js
// 构建前
setupAnalyticsService(process.env.NEXT_PUBLIC_ANALYTICS_ID);
// 构建后（16 起默认由 Turbopack，此前由 SWC 编译层完成静态替换）
setupAnalyticsService('abcdefghijk');
```

两类写法**不会被内联**（官方示例）：

```js
// 动态索引：不内联
const varName = 'NEXT_PUBLIC_ANALYTICS_ID';
process.env[varName];
// 先取对象再取属性：不内联
const env = process.env;
env.NEXT_PUBLIC_ANALYTICS_ID;
```

**边界与代价**：

- 构建完成后应用"will no longer respond to changes to these environment variables"——官方明确点名两个经典场景：Heroku pipeline 的 slug 跨环境 promote、**单一 Docker 镜像部署到多个环境**——"all `NEXT_PUBLIC_` variables will be frozen with the value evaluated at build time"；
- 静态替换要求**静态字面量访问**，动态访问静默失效（拿到 `undefined`），这是「构建能过、运行时炸」的典型来源；
- 内联即公开：值进入交付给浏览器的 JS，任何带前缀的值都应视为公开信息。

**实践/追问**：CI 纪律——`NEXT_PUBLIC_` 变量必须在 **build 阶段**注入（`docker build --build-arg` / CI 环境变量），而不是 run 阶段；环境相关的运行期值改走「服务端读 + 下发」（4.3）。

### 4.3 构建期 vs 运行期：单一 Docker 镜像的正确姿势

**结论**：非前缀变量**只在服务端可见**（官方："Non-`NEXT_PUBLIC_` environment variables are only available in the Node.js environment"），且在**动态渲染路径**中是运行期求值——这是「一套镜像、多环境 promote」的官方正解。

**机制**：服务端代码在动态渲染中读 `process.env` 即为运行期求值：

```tsx
import { connection } from 'next/server';

export default async function Component() {
  await connection();   // 或 cookies()/headers() 等 Request-time API，显式进入动态渲染
  const value = process.env.MY_VALUE;   // 运行期求值，构建时不固化
  // ...
}
```

官方对这种写法的评价正是部署视角的："This allows you to use a singular Docker image that can be promoted through multiple environments with different values."

| 变量类型 | 何时求值 | 谁可见 | 镜像策略 |
| --- | --- | --- | --- |
| 无前缀 | 静态渲染路径：构建期；动态渲染路径：运行期 | 仅服务端 | 单一镜像多环境可行（运行期注入） |
| `NEXT_PUBLIC_` | 一律构建期内联 | 客户端 bundle（= 公开） | 每环境各建一次镜像，或值与环境无关 |

**边界与代价**：把「运行期才确定的值」交给客户端只有一个官方通道——"you'll have to set up your own API to provide them to the client (either on demand or during initialization)"，即自建配置下发接口；没有免费的「运行时 NEXT_PUBLIC」。

### 4.4 可见性边界与 `.env` 入库纪律

**结论**：可见性边界一句话：**不带前缀 = 服务端专属；带 `NEXT_PUBLIC_` = 等同公开**。`.env` 文件的入库纪律按官方现行口径执行：**几乎所有 `.env` 都不该进 git**。

**机制**：

- 官方环境变量文档的 Warning："The default `create-next-app` template ensures all `.env` files are added to your `.gitignore`. You almost never want to commit these files to your repository."——现行模板把全部 `.env*` 忽略，例外仅测试域：`.env.test` 建议入库、`.env.test.local` 不入库（`.env*.local` 一律 gitignore）；
- 密钥、连接串、第三方 API key 一律无前缀 + 服务端读取；确需暴露给浏览器的只有「公开且与环境相关」的少量值（如公开的 Analytics ID），此时才用前缀；
- 需要给团队共享「非敏感默认值」时，用入库的示例文件（如 `.env.example`）承载键名而非真实值——这是工程惯例，官方文档未展开。

**边界与代价**：前缀机制不提供「事后撤回」——误把敏感值加了前缀并构建发布，值已经进了历史 bundle 与 CDN 缓存，只能按泄漏处理（轮换密钥、清缓存），而不是删变量。

---

## 5. next.config 常用配置速查

### 5.1 速查表

| 配置项 | 作用 | 部署/运行时要点 |
| --- | --- | --- |
| `output: 'standalone'` | 产出仅含必需运行时文件的最小化产物 | Docker 自托管首选，"minimal, production-ready Docker image"（部署文档口径）；与 `'export'` 互斥 |
| `output: 'export'` | 静态导出到 `out/` | 丢服务端运行时（1.3 清单） |
| `basePath` / `assetPrefix` | 路径前缀 / 静态资产分流域 | `assetPrefix` 上 CDN 时付出 DNS+TLS 额外开销 |
| `redirects()` / `rewrites()` | 构建期静态注册的重定向/改写 | 与 proxy.ts 分工：**确定的、构建期可知的规则进配置；需要每请求动态判断（读 cookie/地理信息）的进 proxy**（见 [proxy 与 Route Handlers](proxy-and-route-handlers.md)） |
| `serverExternalPackages` | 将依赖排除出打包，运行时由 Node 直接引入 | 带原生绑定/期望保持 node_modules 形态的库（重型 ORM 等）常用 |
| `images` | `remotePatterns`（替代已弃用的 `domains`）、`minimumCacheTTL`（16 起默认 4 小时）、`qualities`（16 起默认 `[75]`）、`localPatterns`（16 起本地带查询串的 src 必须配置） | 自托管的磁盘缓存与安全面（2.4） |
| `turbopack` | Turbopack 配置 | **16 起上移顶层**（原 `experimental.turbopack` 位置移除）；16 公告原文 "Config moved to top-level `turbopack`"；构建机制见 [Turbopack 与构建](turbopack-and-build.md) |
| `cacheComponents` | 16 的显式缓存模型开关（顶层级，由 `experimental.dynamicIO` 演化） | 16.0 显式 opt-in；**16.4（2026-10-06）起 create-next-app 新应用默认开启**，Next 17 将成框架默认；`'use cache'`/PPR 体系见 [缓存系统](caching-system.md) |
| `reactCompiler` | React Compiler | 16 起 stable 但**默认不启用**；官方提醒依赖 Babel、会拉高编译耗时 |
| `deploymentId` | version skew 保护（2.3） | 滚动发布必备 |
| `cacheHandler` / `cacheMaxMemorySize` | 缓存外置与内存缓存开关（2.2） | 多实例 self-host 必备 |
| `compress` | Node 侧 gzip 压缩开关 | 压缩职责已交给前置代理时按需关闭，避免双重压缩（工程惯例，官方 self-hosting 指南未展开） |

### 5.2 `experimental` 标志的使用纪律

**结论**：`experimental` 下的能力是「官方明示未承诺」的——**stable 之前不上生产**，这是唯一可执行的纪律。

**机制与边界**：experimental 标志意味着行为随时可变甚至被移除——16 自己就是样本：`experimental.turbopack` 位置被移除、`experimental.dynamicIO` 改名 `cacheComponents`、`experimental.ppr` 直接移除（"PPR flag removed; evolving into Cache Components programming model"）。Turbopack 文件系统缓存的演进是纪律的正面样本：16.0 为 beta 需手动开启，16.1 起 dev 稳定且默认开启，16.3 起 build 也默认开启（详见 [构建体系](turbopack-and-build.md)）——仍处 experimental 的例子则可看 `turbopackLazyDynamicImports`（16.4 起默认 false 的实验旗标）。

**实践/追问**：评审 checklist 三问——这个 experimental 项的稳定化路径官方是否公开（roadmap/公告）？关闭它的降级方案是否验证过？锁版本策略能否保证「标志行为」与「文档/公告口径」一致？三问有一个答不上，就不进生产。

---

## 6. 可观测性与运维

### 6.1 `instrumentation.ts`：服务启动钩子与 OpenTelemetry 接入

**结论**：`instrumentation.ts`（项目根目录或 `src/` 内，不在 `app`/`pages` 里）是服务端生命周期的官方入口：导出的 `register()` 在**每个新服务器实例启动时调用一次**，且"must complete before the server is ready to handle requests"——初始化观测 SDK、连接池预热等启动期工作都挂在这里。

**机制**：

```ts
// instrumentation.ts —— OpenTelemetry 官方示例形态
import { registerOTel } from '@vercel/otel';

export function register() {
  registerOTel('next-app');
}
```

- `register` 在**所有运行时环境**被调用，不支持特定运行时的代码要条件加载（官方推荐把 import 放进 `register` 内）：

```ts
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    await import('./instrumentation-node');
  }
  if (process.env.NEXT_RUNTIME === 'edge') {
    await import('./instrumentation-edge');
  }
}
```

- 配套的 `onRequestError` 钩子用于把服务端请求错误上报给 Sentry 等 APM（见官方 instrumentation 文件约定参考）；OpenTelemetry 完整接入以官方 `with-opentelemetry` 示例为准。

**边界与代价**：`register` 未完成前服务器不接请求——在里面做慢操作（同步拉远程配置）会直接拖高冷启动；它也不解决「运行期」观测，请求级指标仍需 APM 自身的中间件/埋点。

**实践/追问**：自托管接入观测的最小组合：`register` 里初始化 OTel exporter → `onRequestError` 上报错误 → 日志聚合收集 stdout——三者齐了才有第 7 章安全响应的「快速定位受影响面」能力。

### 6.2 16 系的日志与调试改进

**结论**：16 系把「构建/开发期日志」当作产品能力持续投入，self-host 团队可以直接受益而无需自研埋点。

| 版本 | 改进 | 用途 |
| --- | --- | --- |
| 16 | 终端输出重设计：开发请求日志拆分 **Compile 与 Render** 耗时；构建日志逐步显示各阶段耗时 | 区分「编译慢」与「渲染慢」，是构建性能治理的第一手数据 |
| 16.2 | 开发期 **Server Function 日志**（函数名、参数、耗时、定义文件）；`next start --inspect` 支持（attach Node 调试器到生产服务器） | Server Function 慢调用定位；生产 CPU/内存 profiling |

**边界与代价**：`--inspect` 打开的是生产进程的调试端口，只用于排障窗口期，常开会扩大攻击面；开发期日志的参数打印对敏感入参要做脱敏治理。

### 6.3 Health check 端点

**结论**：容器编排（K8s probe、负载均衡健康检查）需要一个稳定的 HTTP 探针，官方文档未规定固定端点，工程惯例是用一个 Route Handler 暴露 `/healthz`。

```ts
// app/healthz/route.ts —— 最小存活探针
export const dynamic = 'force-static';   // 纯静态 200，不触发动态渲染

export async function GET() {
  return new Response('ok', { status: 200 });
}
```

**边界与代价**：存活探针（liveness）要极轻——不查数据库，避免「依赖抖动导致重启风暴」；依赖健康应放就绪探针（readiness）或独立诊断端点。注意探针路径会出现在访问日志里，别把真实依赖状态码原样透出给公网。

---

## 7. 安全与升级纪律

### 7.1 版本支持策略：Active LTS 与 Maintenance LTS

**结论**：Next.js 官方支持策略（nextjs.org/support-policy）：大版本发布即进入 LTS；**Active LTS 持续到下一个大版本发布为止**（享受新功能、常规修复、性能改进、安全补丁），随后转入 **Maintenance LTS 两年**（仅关键 bug 修复与必要安全更新，且"updates will land as semver-minor releases, even if they are breaking changes"）。

| 版本线 | 状态 | 发布日期 | 备注 |
| --- | --- | --- | --- |
| 16.x | **Active LTS** | 2025-10-21 | 当前主线，16.4.x 为现行 minor 线 |
| 15.x | **Maintenance LTS** | 2024-10-21 | 安全版本发布经官方延期至 **2027-01-31**（原定 2026-10-21） |
| 14.x 及更早 | **不再支持** | 2023-10-26（14.x） | 例外：官方声明"depending on the severity of the underlying bug"可补丁超策略版本 |

**机制**：发布节奏为「每日 canary → 稳定大版本 → LTS」，官方建议生产使用最新 Active 或 Maintenance LTS；Maintenance 期间「破坏性变更也走 semver-minor」意味着 **15.x 上的补丁升级同样可能带行为变化**，升级前要看变更说明而非只看版本号位数。

**边界与代价**：停在 unsupported 版本线的应用在 2026 年的公告节奏下（7.2）等于没有补丁通道——10 月两个 critical RCE 的修复只覆盖 15.5.28+/16.4.1+，13/14 没有官方修复版本。

### 7.2 2026 年安全事件节奏：两次必须记住的发布

**结论**：2026 年 Next.js 安全发布进入「**月度节奏、提前预告**」（官方 AI 安全博客口径："Releases now come out roughly once a month and are announced in advance"）；年度公告数从 2024 年 6 个、2025 年 14 个增长到 **2026 年的 51 个（截至 2026-11-17）**。其中 10 月与 11 月两次发布直接定义了「部署与运行时」章节的考点。

**2026-10-14：Next.js Security Update for Upstream Vulnerabilities**（修复于 **16.4.1** / **15.5.28**）

| 漏洞 | 标识 | 严重度 | 条件 | 修复/缓解 |
| --- | --- | --- | --- | --- |
| `use cache` 函数返回多个 TypedArray → 未认证 RCE | GHSA-673q-mjm6-r5xr | Critical（CVSS 9.5） | App Router + Cache Components；无已知绕行，官方要求"upgrade immediately even if your application does not have similar functions" | 16.4.1（16.0.0~16.4.0 受影响） |
| Image Optimization 处理 SVG → 未认证 RCE | CVE-2026-96889 / GHSA-2464-fhr4-w9xw | Critical（CVSS 9.5） | sharp 捆绑的 librsvg 内存缺陷（use-after-free），glibc 系 Linux | 15.5.28 / 16.4.1；临时缓解"ensure the version of sharp used by Next.js is 0.35.5 or later" |
| Server Actions 精构请求 → CPU 打满 DoS | GHSA-p3m5-59mp-jv5r | High（CVSS 8.2） | App Router 且至少一个 Server Action；Pages Router 或无 Server Actions 不受影响 | 15.5.28 / 16.4.1 |

（官方说明其中两项修复因上游依赖延误从 9 月安全发布顺延——「上游 sharp/librsvg 属于你的安全面」正是 2.4 的论据。）

**2026-11-03：November 2026 Security Release**（修复于 **16.4.5** / **15.5.29**，七项：1 High + 6 Medium）

| 漏洞 | 严重度 | 要点 |
| --- | --- | --- |
| `unstable_cache` 与 `use cache` 组合 → 跨租户缓存泄漏 | **High** | Cache Components 下同一公共 `use cache` 函数既被直接调用又在 `unstable_cache` 内调用、且读取根参数（如租户标识）时，冷缓存并发填充可把**另一请求的结果**存储并继续服务——根参数隔离租户即泄漏租户数据（GHSA-mfr8-8qww-v76h；`use cache` 模型机制与失效清单见 [缓存系统](caching-system.md)） |
| 嵌套 `use cache` 函数 → 跨根参数内容错发 | Medium | 内层函数读根参数、外层不等慢值先落缓存，租户/站点/locale 内容跨边界复用 |
| 二进制参数（`Uint8Array`/`Blob`）→ 缓存身份碰撞与投毒 | Medium | 不同二进制实参产生相同缓存键，跨用户串缓存 |
| 自托管应用共享 shell 缓存投毒 | Medium | self-hosted 场景，精构 URL 污染共享页面 shell |
| 过期压缩响应的帧错位 → 跨客户端响应注入/泄漏 | Medium | HTTP/1.1 复用连接的代理 + 原样转发 fetch Response 时可能串响应 |
| Edge 路由内部响应头暴露 Cookie 值 | Medium | `NextResponse.cookies.set()` 写的 HttpOnly cookie 值可被同源 JS 读取 |
| Image Optimization 的 SVG 拒绝被绕过 | Medium | 绕过 `dangerouslyAllowSVG: false` 的判定——紧贴 10 月 SVG RCE 的攻击面 |

**边界与代价**：注意两次公告的分布规律——11 月七项里多项是 **self-hosted 专属**或 **Cache Components 专属**；「平台托管 vs 自托管」「用不用 `use cache`」直接决定自己的暴露面，读公告要对着自己的部署形态逐条过，而不是「都升级就完事」。

**实践/追问**：RSC 反序列化漏洞主线（2025-12 起）与框架升级纪律的完整展开在 [SSR 与 Server Components](../react/ssr-and-server-components.md) 第 8.3 节，本文不重复；本文补充部署视角的两条：① Image Optimization 的 sharp/librsvg 链路意味着**锁 `next` 版本还不够，`npm ls sharp` 也要进巡检**（15.5.28 的 lockfile 可能仍解析到旧版 sharp，必要时用 overrides 强制 ≥0.35.5）；② 16.4 起 `next dev`/`next build` 会对受影响版本直接告警（官方 AI 安全博客口径），把「构建期版本巡检」变成了框架内建能力。

### 7.3 团队升级 SLA 与依赖锁定纪律

**结论**：在「月度安全发布 + 年度 51 个公告」的节奏下，升级纪律要固化成 SLA，而不是每次公告临时开会。

**机制（可直接抄的团队纪律）**：

1. **安全补丁 SLA**：安全 minor（如 16.4.x → 16.4.y）按公告最高严重度定窗口——Critical 72 小时内进预发、一周内全量；High/Medium 按月度发布节奏随车升级；
2. **依赖锁定**：lockfile 提交、精确版本（不用 `^` 浮动 major）；升级 `next` 时连带核对 `react`、`react-server-dom-*`、`sharp` 的解析版本（`npm ls` 输出进 PR 描述）；
3. **构建即巡检**：CI 里跑 `npm audit` + 版本断言（受影响版本直接 fail build），配合 16.4 起的内建告警；
4. **缓存善后**：涉缓存类漏洞（11 月的跨租户泄漏）升级后要**再验证与清空共享缓存**——错误条目可能存活到升级之后（11 月公告机制推断的必要动作，社区实践一致）；
5. **大版本升级**：Active LTS 内紧跟 minor（16.4.x），大版本（16 → 17）在下一个大版本发布后规划，用官方 codemod（`npx @next/codemod@canary upgrade latest`）承接破坏性变更。

**边界与代价**：SLA 的成本是真实的（每次月度发布都要回归）；省下这笔成本的代价在 2026-10-14 已经量化——两个 CVSS 9.5 的未认证 RCE，「升级是唯一控制手段」（`use cache` RCE 无绕行方案）。

---

## 8. 高频追问集

**Q1：Docker 部署 Next.js 怎么划分 stage？**
期望答案：三段式——deps（装依赖）→ builder（`next build`，环境变量在**这一阶段**注入，`NEXT_PUBLIC_` 才会被内联）→ runner（基于 `output: 'standalone'` 产物 + 静态资产 + public 目录的最小运行镜像，只带运行期变量）。要点有二：① standalone 是官方部署文档点名的 Docker 形态（"minimal, production-ready Docker image with only the required runtime files and dependencies"），多阶段划分本身是 Docker 官方 Next.js 指南与官方示例仓库承载的通用实践（部署文档正文未展开 stage 划分）；② 试图在 run 阶段注入 `NEXT_PUBLIC_` 是经典错误——值在 build 时已冻结（4.3）。多环境共用镜像的正规解法是「非前缀变量 + 动态渲染」或自建配置下发接口。

**Q2：ISR 多实例为什么不一致？怎么解？**
期望答案：因为默认缓存绑定**实例本地**——内存（默认 50MB 上限）+ 本地磁盘，`revalidateTag()` 又"only invalidates the cache on that instance"（官方原文）。K8s 每个 pod 一份缓存副本，A pod 再生了 B pod 不知道。解法：`cacheHandler` + `cacheMaxMemorySize: 0` 把条目外置到 Redis/S3 等共享存储，handler 实现 `get/set/revalidateTag/resetRequestCache` 并用 `refreshTags()` 在每次请求前同步 tag 状态；工程要求包括 Buffer/Map 的序列化、按 `x-next-cache-tags` 与 `ctx.tags` 建 tag 索引、存储故障处理。cacheComponents 体系对应 `cacheHandlers` 与 `'use cache: remote'`。

**Q3：`NEXT_PUBLIC_` 为什么运行时改了不生效？**
期望答案：因为它不是「运行时读环境变量」，而是构建期的**静态内联**——打包器把代码里所有 `process.env.NEXT_PUBLIC_X` 字面量引用替换为 `next build` 时环境里的值（"replacing all references ... with a hard-coded value"）。构建产物已固化，运行期改变量自然无效；且动态访问（`process.env[varName]`）不内联、拿到 `undefined`。要运行期值：服务端读（动态渲染路径）+ 自建接口下发，或每环境重新构建。

**Q4：该选 Vercel 还是自托管？**
期望答案：先答「两件事想不想自己负责」——**缓存一致性与失效广播**（2.2 的 cache handler 体系）和**版本对齐**（2.3 的密钥/deploymentId/version skew）；再答特性边界——两边都能拿到全部框架特性，差别在运维责任与成本模型；最后答约束——合规要私有部署、深度定制 Node 服务、已有容器平台走自托管，团队无运维带宽、要 preview deployment 工作流走平台。加分项：引用公告里的「self-hosted 才受影响」条目说明平台把哪些安全面收走了（7.2）。

**Q5：proxy.ts 和 next.config 里的 redirects/rewrites 怎么分工？**
期望答案：配置里的 redirects/rewrites 是**构建期静态注册**的规则表，适合确定性规则（旧路径 301、固定前缀改写）；proxy.ts 是**每请求执行**的代码（16 起固定 Node runtime），适合需要读 cookie/header/做外部判断的动态逻辑。默认答案「静态规则进配置」，因为配置路径不经应用代码热路径、可被构建期校验；proxy 里只放真正动态的少量逻辑。

**Q6：Edge runtime 什么时候用？为什么 16 把 proxy 挪回 Node？**
期望答案：Edge 的卖点是近用户与快冷启动，代价是 API 子集（无 Node 原生 API、无 ISR、仅 ESM、禁动态求值）。16 把 proxy.ts 固定到 Node runtime 并弃用 `middleware.ts`，官方理由是让"network boundary explicit"——proxy 承载的逻辑（鉴权预判、改写）越来越需要 Node 生态与一致性语义，Edge 的轻量优势覆盖不了这些需求；Edge 仍保留给确需边缘部署的轻逻辑与平台侧边缘产品。选型信号表见 3.3。

**Q7：静态导出丢哪些能力？什么场景还值得用？**
期望答案：丢整个服务端运行时——ISR、Server Actions、proxy、默认 loader 的 Image Optimization、rewrites/redirects/headers、cookies/Draft Mode、依赖请求的 Route Handler、未穷举的动态路由（1.3 全表）。还值得用的场景：内容在构建期完全确定的文档站/营销页/博客，且能接受客户端取数退化为 SPA（SWR）。Image 可用自定义 loader 上第三方变换服务绕行，但记住官方提醒"images are optimized at runtime, not during the build"——换的是「谁在运行时变换」，不是取消变换。

**Q8：安全公告这么多，团队升级 SLA 怎么定？**
期望答案：固定月度节奏（官方安全发布每月一次、提前预告）+ 按严重度分级窗口（Critical 72h 预发/一周全量，其余随月度车）+ 依赖锁定（lockfile 提交、`npm ls` 巡检 `next`/`react`/`react-server-dom-*`/`sharp`）+ CI 版本断言（16.4 起框架内建受影响版本告警）+ 缓存类漏洞升级后的缓存清理动作。关键认知：2026-10 的 `use cache` RCE 无绕行方案，升级是唯一控制手段；Maintenance LTS 的补丁也可能带破坏性变更（semver-minor 直发），升级要读变更说明。

---

## 9. 参考资料

**官方文档**

- 部署形态与 verified adapters： <https://nextjs.org/docs/app/getting-started/deploying>
- Self-hosting 指南（缓存共享、多实例、X-Accel-Buffering、Cache-Control、优雅停机）： <https://nextjs.org/docs/app/guides/self-hosting>
- 静态导出（`output: 'export'` 与不支持清单）： <https://nextjs.org/docs/app/guides/static-exports>
- 环境变量（加载优先级、`NEXT_PUBLIC_` 内联、运行时读取）： <https://nextjs.org/docs/app/guides/environment-variables>
- 版本支持策略（Active/Maintenance LTS、15 延期至 2027-01-31）： <https://nextjs.org/support-policy>
- Instrumentation（`register` 与 OpenTelemetry）： <https://nextjs.org/docs/app/guides/instrumentation>；文件约定参考（含 `onRequestError`）：<https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation>
- Edge Runtime（API 子集与 caveats）： <https://nextjs.org/docs/app/api-reference/edge>
- Adapters API（`adapterPath`，16.2 stable）： <https://nextjs.org/docs/app/api-reference/config/next-config-js/adapterPath>

**官方博客**

- Next.js 16（2025-10-21：Turbopack 默认、proxy.ts、cacheComponents、Node 20.9+、Adapters alpha）： <https://nextjs.org/blog/next-16>
- Next.js 16.2（Adapters stable、Server Function 日志、`--inspect`）： <https://nextjs.org/blog/next-16-2>
- Next.js 16.4（lazy compilation、React 19.3 特性、Cache Components 改进）： <https://nextjs.org/blog/next-16-4>
- 2026-10-14 安全更新（两个 Critical RCE + Server Actions DoS）： <https://nextjs.org/blog/nextjs-security-update-october-14-2026>
- 2026-11-03 安全发布（七项公告，含 `use cache` 跨租户泄漏 High）： <https://nextjs.org/blog/november-2026-security-release>
- 2026-09-30 安全发布（self-hosted SSG/ISR 缓存投毒等）： <https://nextjs.org/blog/september-2026-security-release>
- 如何用 AI 提升 Next.js 安全（公告数 6→14→51、月度发布节奏、16.4 内建告警）： <https://nextjs.org/blog/how-were-using-ai-to-make-nextjs-more-secure>

**兄弟专题**：[Next.js 常见面试题总结](summary.md)、[缓存系统](caching-system.md)、[渲染策略](rendering-strategies.md)、[proxy 与 Route Handlers](proxy-and-route-handlers.md)、[图片、字体与 Metadata](images-fonts-and-metadata.md)、[Turbopack 与构建](turbopack-and-build.md)、[Server 与 Client 边界](server-client-boundary.md)、[SSR 与 Server Components（React）](../react/ssr-and-server-components.md)

---

## 附：一页速记

**部署目标**

1. 官方矩阵：Node.js server / Docker = All；静态导出 = Limited；Adapters = Varies（verified：Vercel、Bun，跑完整测试套件）。
2. 静态导出 `output: 'export'` 丢整个服务端运行时：ISR、Server Actions、proxy、默认 Image 变换、rewrites/redirects/headers、cookies、Draft Mode 全不在；Route Handler 仅 `GET` + `force-static`。
3. 混合形态靠自动 Cache-Control：静态资产 `immutable`（不可覆盖）、ISR `s-maxage + stale-while-revalidate`、动态页 `private, no-store`——CDN 必须尊重这些头。

**Self-hosting**

4. 反向代理前置是官方建议；流式响应必须关代理缓冲（`X-Accel-Buffering: no`）。
5. 多实例缓存默认各一份（内存 50MB + 本地磁盘），`revalidateTag` 只失效本实例；解法 `cacheHandler` + `cacheMaxMemorySize: 0` + 共享存储 + `refreshTags()`；cacheComponents 用 `cacheHandlers` / `'use cache: remote'`。
6. 多实例一致性三件套：固定 `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`、配置 `deploymentId`（skew 时 hard navigation 兜底、丢组件状态）、`generateBuildId` 稳定构建 ID。
7. Image 自托管零配置但要管 sharp 版本与磁盘缓存；`minimumCacheTTL` 16 起默认 4 小时。
8. Build Adapters：16 alpha → 16.2 stable（`adapterPath`）；OpenNext 等社区适配器的支持面未经官方页面核实。
9. 优雅停机：SIGTERM 后完成在途请求与 `after()` 回调，平台给 10~30 秒排空期。

**运行时**

10. Node.js runtime 默认且全 API；Edge 是 Web API 子集——无文件系统、无 ISR、仅 ESM、禁 `eval`/`new Function`（逃生舱 `unstable_allowDynamic`）。
11. 16 起 `proxy.ts` 固定 Node runtime；`middleware.ts` 仍可用于 Edge 场景但已弃用、将被移除。
12. 选型：数据库直连/Node API/ISR → Node；近用户轻逻辑才考虑 Edge。

**环境变量**

13. 优先级：`process.env` > `.env.$(NODE_ENV).local` > `.env.local`（test 不加载）> `.env.$(NODE_ENV)` > `.env`，找到即停；`/src` 项目 `.env*` 只放根目录。
14. `NEXT_PUBLIC_` = 构建期内联（静态字面量引用才替换；动态访问拿 `undefined`）；构建后变量冻结——Docker run 阶段注入无效，经典坑。
15. 运行期值的官方正解：非前缀变量 + 动态渲染（`await connection()`），实现单一镜像多环境 promote；客户端要运行期值只能自建接口下发。
16. 可见性：无前缀仅服务端；带前缀等同公开（进了 bundle 就收不回）。

**运维与安全**

17. `instrumentation.ts` 的 `register()` 每实例启动调一次、完成前不接请求；按 `NEXT_RUNTIME` 条件加载；OTel 经 `@vercel/otel` 接入；`onRequestError` 上报错误。
18. 16 日志改进：dev 请求拆 Compile/Render 耗时；16.2 起 Server Function 日志与 `next start --inspect`。
19. LTS：16.x Active（2025-10-21 起）、15.x Maintenance 至 2027-01-31（补丁以 semver-minor 直发，可能带破坏性）；14 及更早不支持。
20. 2026 事件节奏：月度安全发布、年度公告 6→14→51；2026-10-14 两个 Critical RCE（`use cache` TypedArray、sharp/librsvg SVG）+ Server Actions DoS，修复 16.4.1/15.5.28；2026-11-03 七项（含 `unstable_cache`×`use cache` 跨租户泄漏 High），修复 16.4.5/15.5.29——升级后清共享缓存、巡检 `npm ls sharp`。

**一句话**

> 部署形态、运行时、环境变量是三条互相独立的边界线：形态决定「能用什么特性」，运行时决定「代码能用什么 API」，环境变量决定「值在构建期还是运行期确定」——把三个问题分开回答，Vercel vs 自托管的选型题就从背优缺点变成了讲清责任归属。
