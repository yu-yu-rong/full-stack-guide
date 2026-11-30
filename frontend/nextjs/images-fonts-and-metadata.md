# 资产优化与元数据：next/image、next/font 与 Metadata API

> 一句话概括：Next.js 把「网页的门面」——图片、字体、第三方脚本、SEO 元数据——全部做成了框架级优化层：图片走 `/_next/image` 按需变换 + 内容寻址缓存，字体在构建期自托管实现零请求零偏移，脚本按策略调度，元数据则从「手写 `<head>` 标签」升级为可合并、可流式、可静态生成的 Metadata API。面试考的不是这几个 API 怎么写，而是你能不能说清**每层优化省掉了什么、代价是什么、在什么场景必须关掉**。

预计阅读时间：大约 80 分钟

所属主题：[Next.js 常见面试题总结](summary.md)

本文以 Next.js 16（2025-10-21 GA；截至 2026-11，16.x 线最新为 16.4，发布于 2026-10-06）为基线，API 形态与默认值均对照 nextjs.org 官方文档（`next/image`、`next/font`、`next/script`、`generate-metadata`、`sitemap`、`robots`、`image-response`）与 Next.js 16/16.4 发布博客核实（2026-11）；无法核实之处在正文明确标注。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开，版本差异用「Next 16 起」「15.x 及以前」标出。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.3~2.5、3.1~3.2、4.1~4.2、5.1、5.4、9 | 会用 `<Image>` 的 `sizes`/`fill`、`next/font` 两种加载器、`metadata` 对象与 `title.template` |
| 中级（1~3 年） | 全部，重点 2.1~2.2、2.7~2.8、3.3~3.4、5.2~5.3、5.6~5.7、6、8 | 优化管线与缓存、Next 16 breaking 变更、`metadataBase`、OG 图与文件约定 |
| 高级（3 年+） | 2.7、3.5、4.3、5.8、7 全部、8、9 | SSRF 防护与安全边界、流式元数据、Cache Components 下的元数据修复、`ensureStatic` |
| 选型/架构 | 1.2、2.6、2.8、4.2、7.3、8 | 自托管/静态导出的取舍、第三方脚本治理、SEO 工程化方案、升级影响面 |

目录：

1. 全景：资产优化与元数据各管什么
2. next/image：按需变换的图片优化管线
3. next/font：构建期自托管字体
4. next/script：第三方脚本的加载调度
5. Metadata API：从手写标签到声明式 `<head>`
6. SEO 工程化：sitemap、robots、canonical 与 JSON-LD
7. 与 Cache Components 的交互：generateMetadata 与即时导航
8. 边界与代价汇总
9. 高频追问集
10. 参考资料

---

## 1. 全景：资产优化与元数据各管什么

### 1.1 四件套分工

**结论**：Next.js 的「资产层」由四个正交机制组成，各自解决一类资源在加载时机、体积与正确性上的问题：

| 机制 | 管什么 | 核心手段 | 典型收益 |
| --- | --- | --- | --- |
| `next/image` | 位图（jpg/png/webp/avif） | 运行期按需缩放/压缩/转格式 + 内容寻址缓存 + 预加载 | LCP 下降、带宽下降、防布局偏移 |
| `next/font` | 字体（Google / 本地 woff2 等） | **构建期**下载并自托管 + 回退字体度量校正 | 零外部请求、零布局偏移（CLS） |
| `next/script` | 第三方脚本（统计、广告、客服） | 四种加载策略 + 生命周期钩子 | 主线程不被三方脚本抢占 |
| Metadata API | `<head>` 元数据（title、OG、canonical、sitemap…） | 声明式导出、逐段合并、文件约定、静态生成 | SEO 与分享卡片不出错、免手写标签 |

四者共用的底层思想只有一条：**把「什么时候加载」和「加载什么」从开发者手里收走，用框架的默认值替代容易写错的手工配置**。面试时先立这条主线，再逐个展开。

### 1.2 构建期 vs 运行期的分界

**结论**：这层优化最容易混淆的就是「哪个动作发生在什么时候」。`next/font` 与静态图片导入的**元数据**（尺寸、blur 占位图）在构建期完成；`next/image` 的**像素变换**（缩放、压缩、转格式）在运行期按需完成；Metadata 的静态对象与 `sitemap.ts`/`robots.ts` 在构建期求值（可预渲染时），`generateMetadata` 则可能延伸到请求期。

| 动作 | 发生时机 | 产物 |
| --- | --- | --- |
| 静态导入图片的宽高与 blurDataURL | 构建期 | 注入到 JS 模块的元数据 |
| 图片缩放/压缩/转格式 | 运行期首次请求时 | `/_next/image` 产物 + 磁盘缓存 |
| Google 字体下载、子集裁剪、度量校正 CSS | 构建期 | 自托管的 woff2 + `@font-face` |
| 静态 `metadata` 对象、`sitemap.ts`/`robots.ts` | 构建期（可预渲染时） | HTML `<head>` / `robots.txt` / `sitemap.xml` |
| `generateMetadata`（依赖运行时数据时） | 请求期（或流式补齐） | HTML `<head>`（可能延迟到达） |

**边界与代价**：这条分界线直接决定部署形态——静态导出（`output: 'export'`）没有服务器，就没有运行期图片优化，必须 `unoptimized`（见 2.6）；构建期下载字体意味着 CI 必须能访问 Google Fonts（见 3.5）。机制总览见 [渲染策略](rendering-strategies.md)。

---

## 2. next/image：按需变换的图片优化管线

### 2.1 一张图从 src 到响应：`/_next/image` 的完整链路

**结论**：`<Image>` 组件在 HTML 里输出的**不是源图地址**，而是指向 `/_next/image` 优化端点（`images.path` 配置，默认 `/_next/image`）的 URL，带上 `url`（源图）、`w`（目标宽度）、`q`（质量）参数；优化端点按需做 sharp 变换并缓存结果。**变换是运行期、按需、一次性的**——同一个（源图, 宽度, 质量, 格式）组合只算一次。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant O as /_next/image 优化端点
    participant U as 源图（本地 public/ 或远程）
    participant C as 磁盘缓存（内容寻址）
    B->>O: GET /_next/image?url=…&w=1080&q=75
    O->>O: 校验：源是否在白名单、quality 是否合法、重定向 ≤ maximumRedirects
    O->>C: 以（源图, 宽度, 质量, 输出格式）派生缓存键查询
    alt 缓存命中
        C-->>B: 直接返回产物（带 Cache-Control）
    else 未命中
        O->>U: 拉取源图（本地读文件 / 远程 fetch）
        U-->>O: 原始字节
        O->>O: sharp：缩放到 w、压缩到 q、转 formats 首个匹配格式
        O->>C: 写入缓存（TTL 见 2.2）
        O-->>B: 返回优化图
    end
```

**机制**：注意构建期**不**预生成任何尺寸变体——`next build` 只为静态导入的图片算出固有宽高与 blur 占位图（见 2.5），真正的位图变换全部推迟到首次被请求时。这是「按需变换（on-demand）」设计：一张 4000px 原图被 1080w、750w、640w 三种设备请求，就只生成三种产物，不会为不存在的设备宽度买单。

**边界与代价**：按需意味着**第一次访问某个宽度组合的用户要承担变换延迟**（sharp 通常几十毫秒级，但大图 + 冷启动会放大）；同时变换结果对参数极其敏感——改一个 `quality` 值就是一条新缓存项（这也是 Next 16 把 qualities 收敛为 `[75]` 的动机之一，见 2.8）。

**实践/追问**：追问「为什么不在构建期把所有尺寸都切好？」——动态远程图（CMS 里的图）构建期根本不存在；即使本地图，srcset 变体数 = 源图数 × 宽度档位 × 格式数，构建期全量生成会让构建时间与产物体积爆炸。按需 + 缓存是这两者间的折中。

### 2.2 内容寻址缓存与 minimumCacheTTL

**结论**：`/_next/image` 的产物存在服务端磁盘缓存里，键由源图标识、目标宽度、质量、输出格式共同派生（内容寻址）；缓存过期时间取 `minimumCacheTTL` 与**上游源图响应的 `Cache-Control`** 中的较大者。Next 16 起默认 `minimumCacheTTL` 从 **60 秒提高到 4 小时（14400 秒）**。

**机制**：过期逻辑是「两者取大」而不是覆盖：上游给了 `Cache-Control: max-age=86400`，即使 `minimumCacheTTL: 60`，这条缓存也至少活一天；上游没给缓存头，就退到 `minimumCacheTTL` 兜底。官方文档明确：**目前没有主动失效缓存条目的机制**（"There is no mechanism to invalidate the cache at this time"）——想换图只能换 URL（换文件名/加版本参数），或等 TTL 自然过期。Next 16.1 又补了两个运维旋钮：`maximumResponseBody`（默认单张源图最多拉 50 MB）与 `maximumDiskCacheSize`（启动时按可用磁盘的 50% 估算上限，`0` 关闭磁盘缓存）。

**边界与代价**：这套缓存是「变了不自动失效」的强约定。16.0 把 TTL 从 60s 提到 4h 的官方理由正是：大量源图**没有 Cache-Control 头**，导致优化端点每 60 秒重新向上游拉图、重新变换，CPU 开销白付（升级指南原文："This reduces revalidation cost for images without cache-control headers"）。反方向的风险是：图真的更新了，而源站又没给缓存头时，最长 4 小时内用户看到的还是旧产物——所以「内容更新频繁的图」必须用内容寻址的 URL（文件名带 hash）而不是固定路径覆盖写。

**实践/追问**：这套「派生键 + TTL + 无主动失效」的思路与 Next 的整体缓存体系（Full Route Cache、Data Cache）同构，对照着记：[缓存系统](caching-system.md)。

### 2.3 LCP：preload（原 priority）与 loading

**结论**：`next/image` 省 LCP 靠三件事的组合：① 首屏关键图用 `preload={true}` 让 `<link rel="preload">` 进 `<head>`，把图片请求提前到 CSS/JS 解析之后、渲染之前；② 其余图默认 `loading="lazy"`，不与 LCP 图抢带宽；③ 输出的图尺寸正确、格式更优，同样的下载量渲染更快。

**机制**：Next 16 的 props 变化必须精确记：**`preload` 是 16.0 新增的 prop（默认 `false`，`true` 时在 `<head>` 注入 `<link rel="preload">`），`priority` 自 16 起被弃用**（官方建议改用 `preload`；如果只想取消懒加载、不需要预加载，用 `loading="eager"`）。默认 `loading="lazy"`、`decoding="async"`。15.x 及以前只有 `priority`，语义等价于现在的 `preload + eager`。

**边界与代价**：预加载是双刃剑——给非 LCP 图加 `preload` 会抢占带宽，反而拖慢真正的 LCP。判定标准只有一个：**「这图是不是当前路由的 LCP 元素」，是才 preload**。懒加载也有代价：`loading="lazy"` 的图进入视口才请求，首屏图误设 lazy 会直接变成 LCP 元素等待网络——这是「图片拖慢 LCP」的第一大原因，Lighthouse 报警通常就指这里。

**实践/追问**：追问「preload 和浏览器自己发现的 img 请求差在哪？」——浏览器要等预加载扫描器扫到 `<img>` 标签（且不被同步 JS 阻塞）才能发请求；`<link rel="preload">` 在 `<head>` 里更早出现，且带 `imagesrcset`/`imagesizes`，能和响应式选择联动。追问「怎么确认优化生效？」——用 DevTools 的 Performance/Lighthouse 看 LCP 元素的请求发起时间，以及 `<img>` 实际命中哪个 srcset 档位。

### 2.4 sizes 与响应式 srcset

**结论**：`<Image>` 的响应式能力 = `deviceSizes`/`imageSizes` 两张档位表 + `sizes` 描述的「这张图实际占多宽」。**不写 `sizes` 时浏览器按 `100vw` 猜**，大概率下载过大的图——这是 `next/image` 面试里最常考的使用细节。

**机制**：`srcset` 的生成规则分三种（官方文档口径）：

| 场景 | 生成的 srcset |
| --- | --- |
| 固定尺寸图（给了 width，没给 sizes） | 有限的 `1x`/`2x` 描述符，适合固定大小场景 |
| `fill` 且没给 sizes | 仅按 `deviceSizes` 生成，视作图占满视口 |
| 给了 `sizes` | 完整的 `640w, 750w, …` 宽度描述符，按响应式布局优化 |

两张默认档位表（Next 16 起）：`deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840]`，`imageSizes: [32, 48, 64, 96, 128, 256, 384]`。**`imageSizes` 只服务于给了 `sizes` 的图**；`srcSet` 属性不允许直接传，要改档位只能改这两张表。

**边界与代价**：档位越多，srcset 字符串越长、缓存变体越多（每档一条缓存项，见 2.2）。Next 16 从 `imageSizes` 默认值里删掉了 `16`：官方给的依据是请求分析里只有 4.2% 的项目在用 16px 宽度，且 `devicePixelRatio: 2` 的视网膜屏实际取的是 32px 档，16px 档几乎纯冗余——删掉它直接缩短 srcset、减少 API 变体。这是「用数据砍默认值」的典型决策案例，面试可以引用。

**实践/追问**：写法模板——卡片里的图占半屏就写 `sizes="(max-width: 768px) 100vw, 50vw"`；追问「sizes 写大了会怎样？」——浏览器选更高档位，多下载字节；写小了则模糊。它是「声明布局意图」而不是「声明图片尺寸」，必须与 CSS 实际表现一致。

### 2.5 fill、静态导入与布局稳定

**结论**：`next/image` 防布局偏移（CLS）靠「尺寸信息先于像素到达」：静态导入自动获得固有宽高，动态图必须显式给 `width`/`height`（它们描述的是**纵横比而非渲染尺寸**），未知尺寸的图用 `fill` + 父容器定位。

**机制**：三个分支——

- **静态导入**：`import hero from './hero.png'` 后直接 `<Image src={hero} alt="…">`，Next.js 构建期读文件自动设置 width/height，且 jpg/png/webp/avif（非动图）自动附 `blurDataURL`（配 `placeholder="blur"` 出模糊占位）。不需要时可用 `images.disableStaticImages` 关闭该能力。
- **动态图**：必须同时给 `width` 和 `height`，浏览器据其计算 `aspect-ratio` 预留空间；渲染尺寸交给 CSS（配 `style={{ height: 'auto' }}` 做响应式）。
- **`fill`**：图撑满父元素，**父元素必须有 `position: relative/fixed/absolute`**（`<img>` 自身默认 `position: absolute`）；配合 `objectFit: 'contain' | 'cover'` 控制裁切。文档未专门描述 `aspect-ratio` 的组合用法，但社区标准做法是在父容器上写 `aspect-ratio`（或让内容本身撑出高度）来预留空间——这是实践层面的惯用法，不是官方 API 约定。

**边界与代价**：文档明确标注一个兼容性边界——`width`/`height` 撑出的 `aspect-ratio` 预留空间依赖较新的浏览器行为，**Safari < 15 不支持**，会产生布局偏移。另外 `fill` 图没给 `sizes` 时按「占满视口」生成 srcset（见 2.4），小卡片里误用 `fill` 会拿到超规格的大图。

**实践/追问**：追问「blur 占位图的实现原理？」——构建期把原图缩到极小（约 8px 级）base64 进 CSS，`placeholder="blur"` 先渲染它、真图解码完替换；远程图没有构建期分析，要手工给 `blurDataURL`。

### 2.6 unoptimized：什么时候必须关掉优化

**结论**：`unoptimized`（组件 prop，或全局 `images.unoptimized: true`）让 `<img>` 直接输出源图、完全绕过优化端点。**必须开启**的场景：静态导出（`output: 'export'`，没有服务端就没有优化端点）、带鉴权头的图片（默认 loader 不转发请求头，源站校验会失败）、外接自建 CDN/loader 的管线、以及本就不该被变换的图（< 1KB 小图、SVG、动图 GIF）。

**机制**：`unoptimized` 是 prop 级可覆盖的全局开关：全局开了之后单张图还能用 `unoptimized={false}` 局部关回。以 `.svg` 结尾的 src 会被自动按 unoptimized 处理（SVG 不做位图变换）；远程 SVG 源默认直接被拒（见 2.7）。自托管场景的另一个相关决策是 sharp：14 起内置的 squoosh 降级被移除，sharp 是唯一的生产优化实现，自托管要保证运行环境里 sharp 可用（多数安装方式下 sharp 随 next 依赖自动就位）——自托管细节见 [部署与运行时](deployment-and-runtimes.md)。

**边界与代价**：全局 `unoptimized` 等于放弃这层优化的全部收益（LCP 预加载的 srcset 联动也没了），是部署形态约束下的妥协而不是性能手段。反过来的坑：为了「省事」把整个站点 unoptimized，然后抱怨图片大——正确路径通常是给静态导出配自定义 loader（如图片 CDN），而不是裸奔原图。

**实践/追问**：追问「静态导出为什么做不了图片优化？」——`output: 'export'` 的产物是纯静态文件，没有 `/_next/image` 这个运行时端点可请求；这再次呼应 2.1 的「变换在运行期」结论。

### 2.7 安全边界：remotePatterns、localPatterns、SVG、本地 IP 与重定向

**结论**：优化端点本质上是「服务器替任意外网地址做代理变换」，天然是 SSRF（服务端请求伪造）的高危面。Next.js 用一组默认收紧的配置把它堵住，**Next 16 一次加齐了三条安全收紧**。

| 防线 | 作用 | Next 16 的变化 |
| --- | --- | --- |
| `remotePatterns` | 远程源白名单（protocol/hostname/port/pathname/search，支持 `*`/`**` 通配） | 无变化；`images.domains` 已弃用（14 起），统一迁到 remotePatterns |
| `localPatterns` | 本地源白名单 | **16 起本地 src 带查询串必须显式配置**（防枚举攻击，如 `/img?v=1`、`/img?v=2` 穷举） |
| `dangerouslyAllowLocalIP` | 本地/私网 IP 源开关 | **16 新增，默认 `false`**：`src` 指向 localhost/私网 IP 默认返回 400，私网部署（如 VPC 内 split-horizon DNS）需显式 `true`，且要自行承担 SSRF 风险 |
| `maximumRedirects` | 源站重定向跳数 | **16 起默认从无限改为 3**；`0` 禁用重定向；重定向目标无需满足 remotePatterns（这条要注意：白名单约束的是首跳） |
| `dangerouslyAllowSVG` | 远程 SVG 源开关 | 默认 `false` 直接拒 SVG；**16 未变更此语义**（升级指南无此条目），但开启时官方要求配 `contentDispositionType: 'attachment'` + `contentSecurityPolicy`，防止 SVG 内嵌脚本执行 |

**机制**：SVG 被特殊对待的原因值得记：SVG 是 XML 文档，可内嵌 `<script>`，一旦走优化端点内联返回就等于开了一个「上传即执行」的口子；所以默认拒绝、且 15 起优化端点对优化产物默认下发 `Content-Disposition: attachment`（`contentDispositionType` 15.0 改为 `attachment`），让浏览器不把响应当作页面内资源直接渲染。

**边界与代价**：这些默认值升级后**第一症状是线上 400**——私有网络源图、带 query 的本地图、超过 3 跳的重定向链都会突然挂掉。排查顺序：先看响应 400 的具体原因，再对照 `localPatterns`/`dangerouslyAllowLocalIP`/`maximumRedirects` 三个开关，最后才考虑放宽默认。

### 2.8 Next 16 默认值变更速查（必考）

**结论**：`next/image` 是 Next 16 breaking changes 最集中的区域，下表每一条都是「升级后行为静默改变」的陷阱题：

| 配置/行为 | 15.x 及以前 | Next 16 起 | 恢复旧行为 |
| --- | --- | --- | --- |
| `images.qualities` 默认值 | 允许 1~100 任意值 | **`[75]`**；prop 传列表外的值会被 **coerce 到最近档**（如配 `[50,75,100]` 时 `quality={80}` → 75，开发期有告警）；直接请求 `/_next/image?q=80` 返回 **400** | `images: { qualities: [50, 75, 100] }` 按需声明 |
| `images.minimumCacheTTL` 默认值 | 60 秒 | **4 小时（14400 秒）** | `minimumCacheTTL: 60` |
| `images.imageSizes` 默认值 | 含 `16` | **移除 `16`**（仅 4.2% 项目在用，dpr=2 实际取 32px 档） | `imageSizes: [16, 32, 48, 64, 96, 128, 256, 384]` |
| 本地 IP 源 | 允许 | **默认屏蔽**（新增 `dangerouslyAllowLocalIP`，默认 `false`） | `dangerouslyAllowLocalIP: true`（私网才开） |
| 源站重定向 | 无限制 | **最多 3 跳**（新增 `maximumRedirects`，默认 3，0 为禁用） | `maximumRedirects: N` |
| 本地 src 带查询串 | 允许 | **必须配置 `images.localPatterns.search`**（防枚举攻击） | `localPatterns: [{ pathname: '/assets/**', search: '?v=1' }]` |
| `priority` prop | 可用 | **弃用**，改用 `preload`（16 新增，默认 false）或 `loading="eager"` | — |
| `next/legacy/image`、`images.domains` | 可用 | **弃用**（迁到 `next/image` 与 `remotePatterns`） | — |

**机制**：`quality` 的 coerce 语义要精确：组件 prop 层是「就近取整 + 开发期警告」，但**绕过组件直接构造 `/_next/image?q=…` 的请求是 400**——这意味着读代码时看不出问题、抓包时才炸，是升级审查的盲区。

**边界与代价**：这批变更的共同动机是收敛缓存变体（2.2）、砍掉无效档位（2.4）和堵 SSRF（2.7），没有一条是纯「为了安全而牺牲功能」；面试时能顺着动机讲，比背表格高一档。

---

## 3. next/font：构建期自托管字体

### 3.1 机制：为什么零请求、零布局偏移

**结论**：`next/font` 在**构建期**把字体文件（Google Fonts 或本地文件）下载、裁剪子集，并作为静态资产与应用一起自托管——**浏览器不会向 Google 发任何请求**；同时为每个字体自动生成带度量校正的回退字体，让回退字体与真字体的占位尺寸一致，从而**零布局偏移（CLS）**。

**机制**：对比三条传统路线的差异就懂它的位置：

| 路线 | 外部请求 | 布局偏移 | 问题 |
| --- | --- | --- | --- |
| `<link href="fonts.googleapis.com…">` | 有（CSS + 字体文件，跨域） | 常见 | 隐私 + 额外往返 + FOUT 偏移 |
| 手动下载字体放 `public/` | 无 | 常见 | 尺寸/行高度量不一致时文本跳动 |
| `next/font` | **无** | **≈0** | 构建期需要网络（Google 源），见 3.5 |

构建期产出的每个字体调用是一组自托管 `@font-face` + 预加载链接：字体声明 `preload`（默认 `true`）时，按 `subsets` 生成预加载；**预加载范围跟随组件树**——写在根 layout 里全站预加载，写在某个 layout/page 里只有对应路由预加载（文档口径：unique page → 该页路由，layout → 其包裹的所有路由）。

**边界与代价**：「零偏移」依赖度量校正开关开着（见 3.3），且回退字体可用；字体文件本身仍是下载成本，多字体就是多请求（官方建议保守使用多字体）。

### 3.2 next/font/google 与 next/font/local

**结论**：两个加载器共享同一套 props 面板，差别只在「字体文件从哪来、要哪些描述信息」。

| 能力 | `next/font/google` | `next/font/local` |
| --- | --- | --- |
| 字体来源 | 构建期从 Google Fonts 下载 CSS + 字体文件 | 仓库内文件（`src` 必填，相对调用处路径） |
| `subsets`/`axes` | 支持（子集裁剪；`axes` 加变量轴，默认只含 weight 轴） | 不适用（文件已经是裁剪好的） |
| `weight` | 变量字体可省略；非变量字体**必填**（单值/范围 `'100 900'`/数组） | 单值或数组，按文件声明 |
| `style` | 默认 `'normal'`，非变量字体可数组 | 默认 `'normal'`，可数组 |
| `display` | 默认 `'swap'`（可选 auto/block/fallback/optional） | 同左 |
| `preload` | 默认 `true` | 同左 |
| `adjustFontFallback` | 默认 `true`（自动生成度量校正回退） | 默认 `'Arial'`（可选 `'Times New Roman'` 或 `false`） |
| `variable` | CSS 变量名 | 同左 |
| `declarations` | 无 | 额外 `@font-face` 描述符（见 3.3） |

可变字体（variable font）是官方推荐：一个文件覆盖全 weight 范围，`weight` 可省略，体积与灵活性双优。多词字体名用下划线导入（`Roboto Mono` → `Roboto_Mono`）。

**机制**：一个重要收敛规则——**每次调用字体加载器，该字体就成为应用中一个独立的托管实例**；同一字体要在多处用，就集中到 `app/fonts.ts` 一处定义、到处 import，否则同字体被重复打包成多份 `@font-face`。

**实践/追问**：追问「`display: 'swap'` 和自动回退是什么关系？」——`swap` 允许先用回退字体渲染、真字体到了再换（FOUT）；`next/font` 的价值在于换的那一瞬间不引起位移，因为回退字体被度量校正过了。两者是正交的两层：`display` 管「要不要等」，校正管「等的时候长什么样」。

### 3.3 度量校正：adjustFontFallback 与 size-adjust

**结论**：`next/font` 防布局偏移的核心武器是**给回退字体生成一套覆盖了度量描述符的 `@font-face`**——`size-adjust`（缩放字号让 x 高度对齐）、`ascent-override`/`descent-override`/`line-gap-override`（对齐上下伸部与行高），使回退字体在真字体加载前占据**几乎相同的排版空间**。

**机制**：开发者侧只有一个开关：`adjustFontFallback`（google 默认 `true`；local 默认 `'Arial'`）。开关背后生成的 CSS 长这样（示意，实际值由构建期按字体度量计算）：

```css
/* next/font 自动生成的回退字体（示意） */
@font-face {
  font-family: '__Inter_Fallback_abc123';
  src: local('Arial');
  size-adjust: 107.64%;
  ascent-override: 90.20%;
  descent-override: 22.48%;
  line-gap-override: 0%;
}
```

需要手工控制时走 `local` 的 `declarations` prop，可以直接写任意 `@font-face` 描述符，例如 `declarations: [{ prop: 'ascent-override', value: '90%' }]`。

**边界与代价**：校正只对「回退字体替换瞬间」负责——真字体加载完成后的再布局、以及完全禁用校正（`adjustFontFallback: false`）的场景仍有偏移可能。另外官方 font 参考页只文档化了 `adjustFontFallback` 开关本身；「生成 size-adjust 等 override」是其实际产物，以构建输出的 CSS 为准，文档未逐字承诺内部实现细节。

**实践/追问**：追问「为什么回退字体是 Arial/Times New Roman？」——它们是几乎所有操作系统都有的系统字体，`size-adjust` 需要一个真实存在的字体做基底；`fallback` prop（默认无，数组）可追加额外回退链（如 `['system-ui', 'arial']`），但参与度量校正的主回退由 `adjustFontFallback` 决定。

### 3.4 CSS 变量模式与 Tailwind

**结论**：字体注入有三种方式——`className`（直接用）、`style`（只读样式对象）、**CSS 变量**（`variable: '--font-inter'`）。跨组件树、特别是配合 Tailwind 时，只能用变量模式。

**机制**：变量模式下 `.variable` 类名挂到 `<html>`（或 `<body>`），字体名进入 CSS 自定义属性，下游用 `var()` 引用。Tailwind 两种版本的接法：

```tsx
// app/layout.tsx
const inter = Inter({ subsets: ['latin'], variable: '--font-inter' })
const robotoMono = Roboto_Mono({ subsets: ['latin'], variable: '--font-roboto-mono' })

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={`${inter.variable} ${robotoMono.variable}`}>
      <body>{children}</body>
    </html>
  )
}
```

```css
/* Tailwind v4：global.css */
@import 'tailwindcss';

@theme inline {
  --font-sans: var(--font-inter);
  --font-mono: var(--font-roboto-mono);
}
```

```js
// Tailwind v3：tailwind.config.js
theme: {
  extend: {
    fontFamily: {
      sans: ['var(--font-inter)'],
      mono: ['var(--font-roboto-mono)'],
    },
  },
},
```

**边界与代价**：为什么 Tailwind 场景必须用变量而不是 `className`？——`className` 产生一个具体字体类，只能挂在单一元素上；Tailwind 的 `font-sans` 工具类要能全局生效，必须映射到变量。代价是变量值不经过 Tailwind 的主题系统校验，拼错变量名只会静默回退到浏览器默认字体，排查要靠 DevTools 的 computed styles。

### 3.5 边界与代价

**结论**：`next/font` 的代价集中在**构建期**：Google 字体在构建时下载，意味着 CI/构建机必须能访问 Google Fonts；产物体积、子集选择都要在构建期定死。

**机制**：由此推出三条工程约束：① 离线/内网构建环境对 Google Fonts 不友好——官方 font 参考页**未描述构建期网络不可用时的具体降级行为**（业界经验是失败或回退系统字体并告警，此处标注为未核实项，以实际版本行为为准）；不可访问时改用 `next/font/local` 是确定的解法。② 子集裁剪在构建期完成，运行期不能按用户 locale 动态补子集——多语言站要么引入多个 subset，要么用 local 字体自管。③ 字体产物进入构建哈希体系，字体文件更新 = 重新构建（对比 `<link>` 方案的「Google 侧静默更新」，这也是一种确定性收益：字体渲染结果构建期定死，不会哪天被上游改了）。

**实践/追问**：构建期下载与打包的关系、Turbopack 构建管线见 [Turbopack 与构建](turbopack-and-build.md)。追问「SSR 场景字体请求会不会阻塞渲染？」——自托管字体作为静态资产走强缓存 + 预加载，且 `display: 'swap'` 保证文本先渲染，链路上不存在「字体阻塞首屏」的经典问题。

---

## 4. next/script：第三方脚本的加载调度

### 4.1 四种策略与执行时机

**结论**：`next/script` 的全部价值在 `strategy`——它把「这个第三方脚本到底多重要」变成一个显式声明，由框架决定注入位置与执行时机。**默认 `afterInteractive`**。

| 策略 | 注入/执行时机 | 可用位置 | 官方示例场景 |
| --- | --- | --- | --- |
| `beforeInteractive` | 注入到服务端初始 HTML 的 `<head>` 中（无论组件写在哪），**先于任何 Next.js 模块**下载；但执行**不阻塞水合** | **仅根 layout**（全站级） | Bot 检测、Cookie 同意管理器 |
| `afterInteractive` | 客户端注入，**部分或全部水合完成后**加载（**默认**） | 任意 page/layout | 标签管理器、统计分析 |
| `lazyOnload` | 浏览器**空闲时**，等页面所有资源取完 | 任意 page/layout | 客服插件、社交分享挂件 |
| `worker` | 卸载到 **Web Worker**（实验性，需 `experimental.nextScriptWorkers: true`，**App Router 不支持**，仅 `pages/`） | 仅 pages/ | 高级用例，不保证兼容所有三方脚本 |

```mermaid
flowchart LR
    A[HTML 到达] --> B["beforeInteractive<br/>（head 内、先于 Next 代码执行）"]
    B --> C[水合开始]
    C --> D["afterInteractive（默认）<br/>部分水合后加载"]
    D --> E[页面资源加载完毕]
    E --> F["lazyOnload<br/>浏览器空闲时"]
```

**机制**：`beforeInteractive` 有两个容易漏记的细节：① 它每**文档**只执行一次——客户端路由切换（哪怕根参数变化如 `/en` → `/fi`，根 layout 不变）不会重跑；② 事件回调受限：`onLoad`/`onError` 不能与 `beforeInteractive` 同用（需要的话用 `onReady`），且三个回调都只能在 Client Component 里使用。`onLoad` 首次加载后触发一次；`onReady` 是「首次加载 + 之后每次组件重挂载」都触发——依赖脚本初始化 DOM 的场景（如重挂载后重建 Google Maps 实例）必须用 `onReady` 而不是 `onLoad`。

**边界与代价**：`beforeInteractive` 是「尽快加载」不是「阻塞渲染」——它不阻塞水合，这是与直接往 `<head>` 手写 `<script>` 的关键差异。`worker` 策略依赖把脚本跑进 worker 的代理环境，DOM 访问类脚本（大多数广告/统计 SDK）天然不兼容，官方明说「不保证支持所有第三方脚本」。

### 4.2 场景选型

**结论**：选型问一个的问题：「**用户没等到它，损失了什么？**」按答案映射策略：

| 脚本类型 | 策略 | 理由 |
| --- | --- | --- |
| Cookie 同意、Bot 防护 | `beforeInteractive` | 必须在一切业务代码前生效 |
| 统计/标签管理器 | `afterInteractive`（默认） | 要早、但没必要先于水合 |
| 客服挂件、A/B 测试、社交挂件 | `lazyOnload` | 晚几秒无感，主线程优先给业务 |
| 广告 SDK | 视变现敏感度：首页竞价类 `afterInteractive`，长尾页 `lazyOnload` | 与 LCP/INP 权衡 |
| 实验性：可完全离线的重逻辑 | `worker` | 主线程零占用，但兼容性风险高 |

**实践/追问**：治理清单——每个三方脚本应有 `id`（inline 脚本必填 id，去重与生命周期依赖它）；埋点初始化代码放 `onReady` 而非 `onLoad`（路由切换重挂载时要重新初始化）；追问「能不能全用 beforeInteractive 求稳？」——不能，它挤占首屏带宽与主线程，等价于把第三方脚本提到一等公民优先级，三方脚本恰恰是最不可信的代码。

### 4.3 与 React 19 元素提升的分工

**结论**：React 19 让任意组件里渲染的 `<title>`/`<meta>`/`<link>` 自动提升到 `<head>`（客户端与流式 SSR 都生效），并把**异步脚本 `<script async>` 提升到 head 且去重**——但这套机制解决的是「**写在哪、重复了怎么办**」；「**什么时候加载、以什么优先级加载**」仍是 `next/script` 的职责，两者分工正交。

**机制**：React 专题的口径是：document metadata 提升覆盖 `<title>`/`<meta>`/`<link>` 三类标签（见 [React 19 与并发特性](../react/react19-and-concurrency.md) 第 7.3 节），异步脚本支持属于其资源加载 API 家族（同文 7.4）。对第三方脚本来说，React 19 的 `<script async>` 提升给了「组件树里直接写脚本标签」一个可用的底线行为（去重 + 进 head），而 `next/script` 在其上提供策略调度（四个时机档位）与生命周期钩子（`onLoad`/`onReady`/`onError`）。

**边界与代价**：直接在组件里写裸 `<script>`（非 async）不会被提升，行为等同普通 HTML——同步脚本仍会阻塞解析。因此结论不是「React 19 之后 next/script 没用了」：只要还需要「等水合」「等空闲」「进 worker」这类**时机控制**，`next/script` 就不可替代。

### 4.4 边界与代价

**结论**：`next/script` 的代价面在兼容性与调试：worker 策略不兼容多数 SDK；`beforeInteractive` 仅限根 layout 且不重跑；三方脚本的执行错误不会进 React 错误边界——监控要靠 `onError` 与全局错误上报。

**实践/追问**：追问「统计脚本为什么不该用 beforeInteractive？」——统计天然可以晚，早加载只增加阻塞概率；追问「SPA 内路由切换后脚本为什么没重新执行？」——除 `onReady` 的重挂载触发外，`beforeInteractive` 是每文档一次；需要按路由重执行的逻辑要自己在组件里驱动。第三方脚本整体治理（Consent Mode、分区加载）是超出框架层的工程题，框架给的是原语而不是方案。

---

## 5. Metadata API：从手写标签到声明式 `<head>`

### 5.1 两条路径：静态对象与 generateMetadata

**结论**：元数据有且只有两条定义路径——静态 `export const metadata: Metadata = {...}` 与动态 `export async function generateMetadata() {...}`；**同一 route segment 只能二选一**，且都只能在 Server Component 中导出。

**机制**：

```tsx
// 动态路径：params/searchParams 是 Promise，必须 await（Next 15 起类型如此，16 起同步访问彻底移除）
type Props = { params: Promise<{ slug: string }> }

export async function generateMetadata({ params }: Props, parent: ResolvingMetadata): Promise<Metadata> {
  const { slug } = await params
  const post = await getPost(slug)
  const previousImages = (await parent).openGraph?.images || []
  return {
    title: post.title,
    openGraph: { images: [post.cover, ...previousImages] },
  }
}
```

关键规则（官方文档口径）：`parent` 是「父段已解析元数据的 Promise」，await 它才能**继承**而不是覆盖父段字段；`searchParams` 只在 `page.js` 可用；`generateMetadata` 里可以用 `redirect()`/`notFound()`；元数据内部用的 `fetch` 与页面、`generateStaticParams` 之间的**同 URL fetch 自动去重（memoized）**，非 fetch 数据源用 React `cache()` 手工去重。**不依赖请求信息的元数据应当用静态对象**——静态对象是构建期可确定的，为 `generateMetadata` 能省则省。

**边界与代价**：`generateMetadata` 是页面渲染的一部分（见 5.8 与第 7 章），里面写慢查询等于给 TTFB 加直通车；它还不能出现在 Client Component 里——客户端动态 title 的正解是 React 19 的 `<title>` 提升（见 4.3），不是把整个元数据体系搬到客户端。

### 5.2 解析与合并规则

**结论**：元数据自根段向页段逐段解析（layout → layout → page），段间是**浅合并**：顶层字段后者覆盖前者，`openGraph`、`robots` 这类**嵌套对象也是整体替换**——子段只写了 `openGraph.title`，父段的 `openGraph.description` 就丢了。

**机制**：

```ts
// 把公共嵌套字段抽出来 spread，避免被整段覆盖
export const openGraphImage = { images: ['https://acme.com/og.png'] }

// 子段使用：
export const metadata = {
  openGraph: { ...openGraphImage, title: 'About' },
}
```

**边界与代价**：浅合并是 Metadata API 最常见的线上事故来源——父 layout 配了完整 OG 卡片，子页面加一行 `openGraph: { title: … }`，分享卡片瞬间丢图。没有深合并配置项，纪律只能靠约定（公共字段抽对象 + lint/CR 检查）。

### 5.3 metadataBase 与相对 URL

**结论**：`metadataBase` 给所有需要绝对 URL 的元数据字段提供基准前缀，一般在根 layout 设置一次；**URL 型字段写相对路径而未配置 `metadataBase` 会导致构建错误**（"Using a relative path in a URL-based metadata field without configuring a metadataBase will cause a build error"）。

**机制**：组合规则偏「开发者意图」——字段里的路径一律相对 `metadataBase` 解析，`/payments`、`./payments` 甚至 `../payments` 都解析为 `https://acme.com/payments`，而不是按目录遍历语义替换整条路径；字段给了绝对 URL 则 `metadataBase` 被忽略；`metadataBase` 与相对路径之间的重复斜杠会归一。

| 字段写法（metadataBase = `https://acme.com`） | 解析结果 |
| --- | --- |
| `/`、`./` | `https://acme.com` |
| `payments`、`/payments`、`./payments`、`../payments` | `https://acme.com/payments` |
| `https://beta.acme.com/payments` | 原样保留 |

**边界与代价**：启用 Cache Components（`'use cache'`）后缓存函数返回值必须可序列化，**`URL` 实例不被支持**——`metadataBase` 要以字符串形式返回（`url.toString()`）。追问「为什么没有 metadataBase 会构建报错而不是运行期猜？」——OG 图、canonical 的域名猜错是 SEO 事故（重复内容、卡片失效），构建期报错把这个错误类别彻底消灭。

### 5.4 title 体系：default / template / absolute

**结论**：`title` 支持字符串或对象 `{ default, template, absolute }`：`default` 是子段未定义 title 时的兜底；`template`（如 `'%s | Acme'`）给**子段**的 title 统一加前后缀；`absolute` 无视父段 template 直出。

**机制**：

```ts
// app/layout.tsx
export const metadata: Metadata = {
  title: { default: 'Acme', template: '%s | Acme' },
}
// app/about/page.tsx
export const metadata: Metadata = { title: 'About' }
// → <title>About | Acme</title>
```

三条精确规则（文档原文口径）：template **只作用于子段**，对定义它的同段不生效（layout 里的 template 不套同段 page 的 title）；`page.js` 是终止段，在里面定义 template 无效果；创建 template 时**必须同时给 default**。

**边界与代价**：模板拼接发生在段解析时，多级 layout 各带 template 时只有离页面最近生效链路的组合可预期——复杂层级里别层层加模板，通常根 layout 一条足矣。

### 5.5 viewport 与 themeColor 的分离

**结论**：`viewport`、`themeColor`、`colorScheme` **自 Next.js 14 起从 `metadata` 中弃用**，改为独立的 `viewport` 静态导出或 `generateViewport()` 函数——因为它们是「视口/呈现」语义，不是 SEO 语义，且 `themeColor` 需要支持媒体查询的复杂结构。

**机制**：

```tsx
export const viewport: Viewport = {
  width: 'device-width',
  initialScale: 1,
  themeColor: [
    { media: '(prefers-color-scheme: dark)', color: 'black' },
    { media: '(prefers-color-scheme: light)', color: 'white' },
  ],
}
```

无任何导出时，Next 始终注入 `<meta charset="utf-8">` 与默认 viewport 标签，可被自定义导出覆盖。

**边界与代价**：这是高频「版本归属」题：14 弃用的是 **metadata 内的字段**；15/16 的变化是 params 异步化与流式元数据，别混。迁移成本极低（平移字段），但旧代码里 `metadata.viewport` 在 16 已是事实错误写法。

### 5.6 OG/Twitter 卡片与文件约定

**结论**：分享卡片有两条并行的定义路径：`metadata.openGraph`/`twitter` 对象，与**文件约定**（`opengraph-image.(jpg|png|tsx)`、`twitter-image.*`、`icon.*`、`apple-icon.*`、`favicon.ico`）。同段或父段的**显式对象字段优先于文件约定产物**。

**机制**：文件约定把「资产与路由放在一起」：把 `opengraph-image.png` 放进某个路由段目录，该段（及其子段）自动获得正确的 OG 标签；`favicon.ico`、`icon.png`、`apple-icon.png` 同理自动生成对应 `<link>`。官方明确建议：图标与 OG 图**优先用文件约定**——省去「配置导出与真实文件同步」的负担。对象路径则胜在动态：`generateMetadata` 里按数据拼 `openGraph.images`。另外 `openGraph.type: 'article'` 会额外输出 `article:publishedTime` 等 article 命名空间标签。

**边界与代价**：文件约定的图是静态的；对「每篇文章一张卡片图」要用 `opengraph-image.tsx` + `ImageResponse`（见 5.7）或 `generateImageMetadata`。注意 **Next 16 起 OG 图路由（`opengraph-image`/`twitter-image`/`icon`/`apple-icon`）的 `params` 也是 Promise**，`generateImageMetadata` 返回的 `id` 变为 `Promise<string>`——升级清单必查项。

### 5.7 ImageResponse：动态 OG 图

**结论**：`ImageResponse`（`next/og` 导出）用 **JSX + CSS 生成 PNG**，底层是 Satori（把 React 元素转 SVG）+ Resvg（SVG 转 PNG），在 `opengraph-image.tsx`/`twitter-image.tsx` 文件约定或 Route Handler 里使用，可在构建期或请求时生成图。

**机制**：

```tsx
// app/blog/[slug]/opengraph-image.tsx
import { ImageResponse } from 'next/og'

export const alt = '文章卡片'
export const size = { width: 1200, height: 630 }
export const contentType = 'image/png'

export default async function Image({ params }) {
  const { slug } = await params          // Next 16 起 params 为 Promise
  const post = await getPost(slug)
  return new ImageResponse(
    (
      <div style={{ display: 'flex', width: '100%', height: '100%', fontSize: 48 }}>
        {post.title}
      </div>
    ),
    { ...size }
  )
}
```

选项与限制（文档口径）：默认 `1200×630`（OG 标准尺寸）；`emoji` 默认 `twemoji`；`debug` 开渲染辅助；自定义字体经 `fonts` 数组传入，**只支持 ttf/otf/woff**（ttf/otf 解析更快），字体不依赖请求数据时应**在模块作用域读一次**（Node 环境用 `node:fs/promises` 的 `readFile`）；**整包体积上限 500KB**（含 JSX、CSS、字体、图片资产），超限要拆运行时拉取。CSS 只有 **flexbox 与绝对定位等子集**，`display: grid` 等高级布局不支持。

**边界与代价**：请求时生成意味着这张图走的是 Route Handler 算力——分享爬虫并发抓取时就是图片渲染的流量峰，大站会给 OG 图加 CDN 缓存或改构建期生成。字体 500KB 限制是中文场景最常见的坑：全量中文字体远超 500KB，必须预子集化（只打包卡片会用到的字符集）。另外官方 ImageResponse 参考页**未声明运行时归属**（历史认知里 satori 方案以 Edge 运行时著称，文档示例则使用 Node 的 `fs`——以你所部署的版本实测为准），运行时细节见 [部署与运行时](deployment-and-runtimes.md)。

**实践/追问**：追问「为什么 OG 图不用浏览器截图？」——截图方案要维护无头浏览器池，冷启动秒级；satori 把「渲染」压到毫秒级 JSX→SVG，代价是 CSS 子集。这是典型的「限制换速度」权衡。

### 5.8 流式元数据

**结论**：Next.js 15.2 起 `generateMetadata` 支持**流式**：框架先发初始 UI、不等元数据，解析完的标签**追加到 `<body>`**；对无法执行 JS 的受限爬虫（按 User-Agent 识别，如 `facebookexternalhit`，可用 `htmlLimitedBots` 配置覆盖）则仍等待元数据放进 `<head>`。

**机制**：收益是 TTFB 与 LCP 不被慢元数据拖住；风险是「元数据后到」。浏览器对后到的 `<title>`/`<meta>` 能正确更新，但依赖 UA 判断的分流意味着**新爬虫如果不在 htmlLimitedBots 列表里，可能拿到 body 追加的标签**——正则 `htmlLimitedBots: /.*/` 可整体关闭流式、回到「等元数据再发 HTML」的老行为。

**边界与代价**：流式与否取决于元数据是否引入动态行为：可预渲染且无动态访问的元数据直接进初始 HTML；依赖运行时数据的才流式。这条规则在 Cache Components 下变得更严格（第 7 章）。

---

## 6. SEO 工程化：sitemap、robots、canonical 与 JSON-LD

### 6.1 sitemap.ts 与 robots.ts

**结论**：`app/sitemap.ts` 与 `app/robots.ts` 是两个**用代码生成 SEO 基础文件**的文件约定，返回类型分别是 `MetadataRoute.Sitemap` 与 `MetadataRoute.Robots`；静态文件（`sitemap.xml`/`robots.txt`）与代码生成二选一，代码生成才能接数据库。

**机制**：

```ts
// app/sitemap.ts
import type { MetadataRoute } from 'next'

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getPosts()
  return [
    { url: 'https://acme.com', lastModified: new Date(), changeFrequency: 'daily', priority: 1 },
    ...posts.map(p => ({
      url: `https://acme.com/blog/${p.slug}`,
      lastModified: p.updatedAt,
      alternates: { languages: { es: `https://acme.com/es/blog/${p.slug}` } },
    })),
  ]
}
```

```ts
// app/robots.ts
import type { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      { userAgent: 'Googlebot', allow: '/', disallow: '/private/' },
      { userAgent: ['Applebot', 'Bingbot'], disallow: '/' },
    ],
    sitemap: 'https://acme.com/sitemap.xml',
    host: 'https://acme.com',
  }
}
```

要点：sitemap 字段含 `url`/`lastModified`/`changeFrequency`/`priority`/`alternates.languages`（生成 `hreflang` 的 `xhtml:link`）及 `images`/`videos` 扩展；`changeFrequency`/`priority` 自 13.4.14 支持，本地化自 14.2。大站点用 `generateSitemaps()` 分片，产物挂在 `/.../sitemap/[id].xml`，每片 ≤ 50000 URL（Google 上限）；**Next 16 起分片函数收到的 `id` 是 `Promise<string>`**。`robots` 的 `rules` 可以是单对象或数组（数组时 `userAgent` 必填，同 userAgent 数组展开为多个块）；非标准指令（如 `Request-Rate`）16.3 起经 `other` 字段下发。这两个特殊 Route Handler **默认被缓存**，除非内部用了请求期 API 或动态配置。

**边界与代价**：`priority`/`changefreq` 对 Google 已基本不作为抓取依据（Google 官方立场），别把它们当调度手段，真实信号是 `lastModified` 与内链结构。

### 6.2 canonical 与多语言 hreflang

**结论**：canonical 与 hreflang 都走 `alternates` 字段：`canonical` 声明规范 URL（相对路径按 `metadataBase` 解析），`languages` 输出 `<link rel="alternate" hreflang="…">`；多语言站的标准做法是「`generateMetadata` + i18n 路由段」按当前 locale 生成对应元数据。

**机制**：

```tsx
// app/[lang]/layout.tsx
export async function generateMetadata({ params }: { params: Promise<{ lang: string }> }): Promise<Metadata> {
  const { lang } = await params
  return {
    alternates: {
      canonical: './',                       // 每个语言段的规范 URL
      languages: { 'en-US': '/en-US', 'de-DE': '/de-DE' },
    },
  }
}
```

**边界与代价**：hreflang 的常见错误是「每页互相指向不全」——Google 要求双向成对的互指，漏一条整组失效；sitemap 的 `alternates.languages`（6.1）可以在 sitemap 层集中声明，比散在页面更易审计。canonical 别指向「重定向后的最终地址」以外的东西，与实际渲染 URL 不一致会被搜索引擎忽略。

### 6.3 JSON-LD 结构化数据

**结论**：JSON-LD（Google 富结果的结构化数据）在 Next.js 里**没有专用 API**，官方推荐的方式就是**在页面/布局里直接渲染一段 `<script type="application/ld+json">`**，内容用 `JSON.stringify` 注入。

**机制**：

```tsx
export default async function Page({ params }) {
  const { slug } = await params
  const post = await getPost(slug)
  const jsonLd = {
    '@context': 'https://schema.org',
    '@type': 'BlogPosting',
    headline: post.title,
    image: post.cover,
    datePublished: post.createdAt,
  }
  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
      />
      {/* 页面内容 */}
    </>
  )
}
```

**边界与代价**：不要用 `next/script` 装 JSON-LD——它没有 `src`、无需策略调度，`next/script` 的机制全部用不上；也不要走 React 19 的脚本提升预期（`<script type="application/ld+json">` 不是 async 脚本，不参与提升，就地渲染进 HTML 正是需要的）。注入用户生成内容时要对字符串做转义，防止 `</script>` 提前闭合构造 XSS。

---

## 7. 与 Cache Components 的交互：generateMetadata 与即时导航

### 7.1 问题的来源

**结论**：Cache Components（`cacheComponents: true`，Next 16 由 `experimental.dynamicIO`/PPR 演化而来）把「动态访问」变成显式声明：`generateMetadata` 若读取了运行时数据（`cookies()`/`headers()`/`params`/`searchParams` 或未缓存的 fetch），该部分就**推迟到请求期渲染**；如果页面其余部分本可完整预渲染，构建会直接报错，要求你显式选择修复方案。完整的渲染模型见 [渲染策略](rendering-strategies.md)。

**机制**：为什么元数据会被单独点名？因为「即时导航」目标下，一次导航要等到元数据才能完整渲染——慢的 `generateMetadata`（典型：每请求查 CMS 取 title）会阻塞整个导航路径的静态化收益。官方迁移指南给出的判断口径：元数据访问运行时数据 → defer 到请求期；页面其余可预渲染 → 报错强制显式化。

### 7.2 三种修复选项

**结论**：修复选项按「元数据是否真的需要每次请求都新鲜」排序：

| 选项 | 写法 | 适用 |
| --- | --- | --- |
| 缓存元数据 | `generateMetadata` 内加 `'use cache'`（可配 `cacheLife` 档位） | 元数据可跨请求/跨访客共享（绝大多数内容站） |
| 改用静态对象 | `export const metadata = {...}` | 元数据本就不依赖请求信息 |
| 页面加动态标记 | 在**页面**里放入含 `await connection()`（或动态读取）且被 `<Suspense>` 包裹的组件，元数据流式补齐 | 元数据真需要请求期数据 |

**机制**：第三个选项有一个精确的官方禁忌：**不能用 `<Suspense>` 包 `generateMetadata` 本身**——正确形态是「页面加动态标记组件，静态内容照常预渲染，元数据流式补齐」。同时官方警告：不要为解决元数据问题把 `await connection()` 直接写进页面主体——那会让静态壳内容也失去预渲染。

### 7.3 ensureStatic（16.4+）

**结论**：Next.js 16.4（2026-10-06）新增路由段配置 `ensureStatic`：从 page/layout 导出，**强制选定的导航阶段必须是静态的**，一旦后续改动引入动态内容则**构建失败**——把「页面悄悄变动态」从线上成本问题变成构建期错误。取值 `'auto'`（默认，无额外要求）/ `'shell'`（App Shell 必须静态）/ `'prefetch'`（Shell + 显式 prefetch 内容必须静态）/ `'navigation'`（整个服务端渲染的路由必须静态）/ `false`（取消要求并阻止子段再设置）。**仅在 `cacheComponents` 开启时可用**，Client Component 里导出会报错；层级规则为「子段只能更严格，不能更松」。

**机制**：它对元数据的含义是一个兜底闸门：`ensureStatic = 'navigation'` 的路由上，`generateMetadata` 里任何未缓存 fetch / `connection()` / 请求期 API 都会让构建失败（官方错误页：`Next.js encountered uncached data in generateMetadata() on a route that must be fully static`），修复路径就是 7.2 的选项表。与旧的 `dynamic = 'force-static'` 不同，它**不会**把请求期 API 的返回值伪装成空值，而是直接报错——语义是「合约校验」而非「强制转换」。根 layout 上设 `ensureStatic = 'navigation'` 可一站兜住全站导航静态化。

**边界与代价**：动态路由配合 `ensureStatic = 'navigation'` 时必须导出至少含完整参数集的 `generateStaticParams()`，否则构建失败；这是「全静态站」的严格合约，内容驱动、参数不可枚举的站点不适用。

---

## 8. 边界与代价汇总

**结论**：这一层的四个机制都不是无条件的白给，下表是「什么时候不该用/必须关」的完整清单：

| 机制 | 不适用/必须关闭的场景 | 原因 | 替代 |
| --- | --- | --- | --- |
| `next/image` 优化 | 静态导出（`output: 'export'`）；带鉴权头的图；< 1KB 小图、SVG、动图；自建图片 CDN 管线 | 无运行时端点；loader 不转发请求头；变换无收益或已由 CDN 承担 | `unoptimized`（prop/全局）；自定义 `loader` |
| `next/image` 默认值 | 依赖非 75 质量、16px 档、私网源图、>3 跳重定向的存量业务 | Next 16 全部收紧（见 2.8 表） | 显式配置 `qualities`/`imageSizes`/`dangerouslyAllowLocalIP`/`maximumRedirects` |
| `next/font` | 离线构建环境（Google 源不可达，行为未文档化）；需要运行期动态子集的多语言站 | 构建期网络依赖；子集构建期定死 | `next/font/local` |
| `next/script` 策略 | App Router 下的 `worker`；路由级重执行的 `beforeInteractive` | App Router 不支持 worker；beforeInteractive 每文档一次 | 落回 `afterInteractive`/`lazyOnload` + `onReady` |
| Metadata 自动化 | 客户端动态 title（纯 CSR 组件）；`<style>` 等不支持字段 | 元数据导出仅限 Server Component | React 19 `<title>` 提升；布局层直接渲染 |
| `generateMetadata` | Cache Components 下未缓存的运行时读取 | 阻塞即时导航、构建报错 | `'use cache'` / 静态对象 / 页面动态标记（7.2） |
| `ensureStatic` | 参数不可枚举的动态路由；未开 `cacheComponents` | 构建失败即合约不满足 | 维持 `'auto'` |

---

## 9. 高频追问集

**1. next/image 为什么能省 LCP？**
三段式回答：① 预加载——LCP 图加 `preload`（16 前 `priority`），`<link rel="preload">` 先于渲染发起请求；② 尺寸正确——srcset + sizes 让设备只下载所需档位，不浪费带宽；③ 格式与压缩——默认转 webp、quality 75，同画质更小。前提是别犯两个错：LCP 图误设 `loading="lazy"`、`sizes` 缺失导致按 100vw 取图。

**2. quality 默认 75 的视觉效果如何？**
75 是主流图片编码的「视觉无感损」甜点：人眼对 JPEG/WebP 在 70~80 区间的差异不敏感，而 90+ 的体积增长接近线性、收益趋近于零。Next 16 干脆把 `qualities` 默认收敛为 `[75]`——prop 传别的值会被就近 coerce，直接打 `/_next/image?q=` 的非白名单值是 400。要其他档位显式配 `images.qualities`。

**3. unoptimized 什么时候必须开？**
四类：静态导出（无优化端点）；鉴权图（loader 不转发请求头，源站 401）；自建 CDN/图片服务接管变换（自定义 loader 或干脆 unoptimized）；本无收益的图（< 1KB、SVG、动图——后两者前者框架对 SVG 本就按 unoptimized/拒绝处理）。

**4. generateMetadata 和页面渲染的执行顺序？**
元数据解析是页面渲染的一部分：可预渲染且无动态访问时随 HTML 首包输出；否则 15.2 起流式——先发 UI、元数据后到（追加 `<body>`，受限爬虫除外）。Cache Components 下更进一步：元数据读运行时数据就 defer 到请求期，页面其余可静态时构建报错（7.2 修复表）。

**5. OG 图为什么用 satori/ImageResponse 渲染，而不是截图？**
截图依赖无头浏览器，冷启动与并发成本高；satori 把 JSX → SVG → PNG 压到毫秒级，代价是只支持 flexbox 子集与 500KB 资产包。中文场景注意字体必须预子集化，否则塞不进 500KB。

**6. minimumCacheTTL 为什么从 60s 提到 4h？**
因为大量源图没有 Cache-Control 头，60s TTL 导致优化端点每分钟重新拉源、重新变换，CPU 纯浪费；TTL 取「上游缓存头与 minimumCacheTTL 较大者」，提高默认值兜底了无头场景。代价是换图必须换 URL。

**7. imageSizes 为什么删掉 16？**
官方请求分析：仅 4.2% 项目用到，且 dpr=2 的视网膜屏实际请求 32px 档；删掉缩短 srcset、减少缓存变体。属于「用数据收敛默认值」的决策样板。

**8. sizes 不写会怎样？**
浏览器按 `100vw` 猜——移动端可能碰巧对，桌面端几乎必然取过大档位。固定尺寸图不写 sizes 是 1x/2x 描述符，`fill` 不写 sizes 则按 deviceSizes 全档生成。

**9. title.template 对定义它的段本身生效吗？**
不生效：template 只套**子段**；`page.js` 是终止段，里面写 template 无效果；配 template 必须同时给 default。要直出完整标题用 `title.absolute`。

**10. viewport/themeColor 为什么从 metadata 拆出去？**
语义不同（呈现 vs SEO）且 `themeColor` 需要按媒体查询给多值的数据结构。14 起弃用 metadata 内字段，独立 `viewport` 导出/`generateViewport()`。

**11. next/font 和手写 Google Fonts `<link>` 的差距在哪？**
① 零跨域请求（构建期下载自托管，浏览器不请求 Google）；② 零布局偏移（回退字体经 size-adjust/ascent-override 度量校正）；③ 预加载按路由树精确生效。代价是构建期网络依赖与字体更新需重新构建。

**12. JSON-LD 为什么不用 next/script？**
JSON-LD 无 src、无需策略调度，直接 `<script type="application/ld+json" dangerouslySetInnerHTML>` 就地渲染进 HTML；它也不是 async 脚本，不参与 React 19 的脚本提升。

**13. 直接渲染 `<script>` 和 next/script 的区别？（React 19 之后）**
React 19 会把任意组件里的 `<script async>` 提升到 head 并去重（见 [React 19 与并发特性](../react/react19-and-concurrency.md)），但只解决「放哪/去重」；「等水合/等空闲/进 worker」的时机调度与 onLoad/onReady/onError 钩子仍是 `next/script` 的独占能力。

**14. 升级 Next 16 后图片开始 400，怎么排查？**
按 2.7/2.8 的顺序：带 query 的本地图 → `localPatterns.search`；私网/localhost 源 → `dangerouslyAllowLocalIP`；重定向链 → `maximumRedirects`；非 75 质量 → `qualities`。先看响应体报错，再放宽对应开关。

---

## 10. 参考资料

- [next/image 组件参考](https://nextjs.org/docs/app/api-reference/components/image)（props 默认值、srcset 生成规则、16 版本变更）
- [Next.js 16 发布博客](https://nextjs.org/blog/next-16)（2025-10-21；images 五项 breaking、Turbopack 默认、Cache Components）
- [Next.js 16 升级指南](https://nextjs.org/docs/app/guides/upgrading/version-16)（image 变更逐条口径、元数据图路由异步 params、sitemap 异步 id）
- [next/font 组件参考](https://nextjs.org/docs/app/api-reference/components/font)（google/local props、display/preload/adjustFontFallback）
- [next/script 组件参考](https://nextjs.org/docs/app/api-reference/components/script)（四种策略、onLoad/onReady/onError 约束）
- [generate-metadata 参考](https://nextjs.org/docs/app/api-reference/functions/generate-metadata)（metadataBase、title.template、浅合并、流式元数据、Cache Components 行为）
- [sitemap 文件约定](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap) / [robots 文件约定](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/robots)（MetadataRoute 类型、generateSitemaps、16 异步 id）
- [ImageResponse 参考](https://nextjs.org/docs/app/api-reference/functions/image-response)（satori/resvg、CSS 子集、500KB 上限、字体格式）
- [Next.js 16.4 发布博客](https://nextjs.org/blog/next-16-4)（2026-10-06；ensureStatic）与 [ensureStatic 路由段配置](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/ensureStatic)、[Keeping pages static 指南](https://nextjs.org/docs/app/guides/keeping-pages-static)
- [迁移到 Cache Components 指南](https://nextjs.org/docs/app/guides/migrating-to-cache-components)（generateMetadata 三种修复选项、Suspense 禁忌）
- 本仓库交叉参考：[渲染策略](rendering-strategies.md)、[缓存系统](caching-system.md)、[Turbopack 与构建](turbopack-and-build.md)、[部署与运行时](deployment-and-runtimes.md)、[React 19 与并发特性](../react/react19-and-concurrency.md)

---

## 附：一页速记

**next/image**
- `<img>` → `/_next/image?url&w&q`：运行期按需 sharp 变换，构建期只出尺寸元数据与 blurDataURL。
- 缓存键 =（源图, 宽度, 质量, 格式）；TTL = max(minimumCacheTTL, 上游 Cache-Control)，Next 16 默认 4h，无主动失效，换图换 URL。
- LCP：LCP 图 `preload`（16 前 `priority`，已弃用），其余默认 `loading="lazy"`。
- sizes 三态：不写 = 100vw；固定尺寸 = 1x/2x；写了 = 全量 srcset。`imageSizes` 只服务写了 sizes 的图。
- `fill` 要父级 `position: relative` + `objectFit`；静态导入自动宽高 + blur；动态图必给 width/height（定纵横比）。
- 必开 `unoptimized`：静态导出 / 鉴权图 / 自建 CDN / 小图 SVG 动图。
- Next 16 五连收紧：qualities `[75]`（coerce/400）、TTL 4h、imageSizes 去 16、本地 IP 默认屏蔽（dangerouslyAllowLocalIP）、重定向 ≤3；本地 src 带 query 要 localPatterns。

**next/font**
- 构建期下载、子集裁剪、自托管：浏览器零请求 Google。
- 零偏移 = 回退字体度量校正（size-adjust / ascent-override…），开关 `adjustFontFallback`（google 默认 true / local 默认 'Arial'）。
- `display` 默认 `'swap'`，`preload` 默认 true，预加载范围跟 layout 树。
- 同字体只调用一次（fonts.ts 收敛）；Tailwind 走 `variable` CSS 变量 + `@theme inline`（v4）/ `fontFamily` extend（v3）。
- 代价：构建期要能访问 Google Fonts（未文档化降级行为，稳妥用 local）。

**next/script**
- `beforeInteractive`（根 layout、head、先于 Next 代码、不阻塞水合、每文档一次）→ `afterInteractive`（默认，水合后）→ `lazyOnload`（空闲）→ `worker`（实验性、仅 pages/）。
- 回调全在 Client Component；beforeInteractive 不能配 onLoad/onError，重挂载重初始化用 `onReady`。
- React 19 提升 `<title>/<meta>/<link>` 与 `<script async>`（去重）；next/script 管时机，两者分工正交。

**Metadata API**
- 二选一：`metadata` 对象（静态）或 `generateMetadata`（动态，`await params/searchParams`，`await parent` 继承）；仅 Server Component。
- 合并是**浅合并**，openGraph/robots 整段覆盖；公共字段抽对象 spread。
- 相对 URL 无 `metadataBase` = 构建报错；组合偏开发者意图（`/payments` ≈ `./payments`）。
- title：default 兜底 / template 套子段（必须配 default）/ absolute 无视模板。
- viewport/themeColor：14 起独立导出。
- OG/Twitter：对象或文件约定（opengraph-image / icon / apple-icon / favicon），显式对象优先文件；16 起图路由 params 是 Promise。
- ImageResponse（next/og）：satori + resvg，flexbox 子集，1200×630，ttf/otf/woff、模块作用域读字体，包 ≤500KB（中文要预子集）。
- 流式元数据（15.2+）：先发 UI、标签追加 body；htmlLimitedBots 控制；`/.*/` 关闭流式。
- SEO：`sitemap.ts`/`robots.ts`（MetadataRoute；16 起 sitemap id 为 Promise；分片 /sitemap/[id].xml ≤5 万 URL）；canonical/hreflang 走 `alternates`；JSON-LD 直接 `<script type="application/ld+json">` 注入。
- Cache Components：generateMetadata 读运行时数据 → 构建报错；修复 = `'use cache'` / 静态对象 / 页面动态标记（不能 Suspense 包元数据本身）；`ensureStatic = 'navigation'`（16.4+）把「变动态」变成构建失败。
