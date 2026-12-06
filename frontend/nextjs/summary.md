# Next.js 常见面试题总结

> 一句话概括：Next.js 面试考的从来不是"背文件约定"，而是"你能不能为 **React 元框架 = 路由 + 渲染策略 + 数据获取 + 构建部署**这套整合说清楚它**怎么协作、默认语义经历过怎样的反转、代价是什么**"。

预计阅读时间：大约 75 分钟

本文按面试真实提问顺序组织：基础认知 → 路由与导航 → 渲染策略 → Server/Client 边界 → 数据获取与 Server Actions → 缓存体系 → 请求处理链 → 资产与 SEO → 构建 → 部署与运行时 → Pages vs App Router 与版本时间线 → 工程踩坑与场景设计 → 快问快答。每题给出**一句话结论 + 展开要点 + 追问方向**。React 层的机制（水合、RSC Payload、序列化白名单、Server Functions 协议）不重复展开，只给一句话结论并交叉链接 [SSR 与 Server Components](../react/ssr-and-server-components.md)。

版本基线：**Next.js 16（2025-10-21 GA，16.x 为 Active LTS，当前 minor 线 16.4.x）**，App Router 搭配 React 19.2（16.4 起随 React 19.3）；缓存语义在 Next 13 → 15 → 16 之间发生过两次方向性反转，**版本差异单独注明**——这本身就是 Next.js 面试的最高频考点。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"Next.js 里 fetch 请求默认缓存吗"，答"缓存"或"不缓存"都只能拿到 30 分——正确答案是"看版本"。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断（含版本口径） | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> fetch **现在默认不缓存——Next.js 15（2024-10）起 fetch 请求、GET Route Handler、客户端导航三类默认值全部反转为"不缓存"**，要缓存必须显式声明（`cache: 'force-cache'` 或 Cache Components 的 `use cache`）；Next 13/14 时代"默认缓存一切"的语义已被彻底推翻。**机制**：13/14 沿用 App Router 初版的"缓存一切"启发式（fetch 近似 force-cache、GET Handler 静态、Client Router Cache 长缓存）；15 把三类默认值全部 no-store 化；16 的 Cache Components 走得更远——`cacheComponents: true` 后所有动态代码默认请求时执行，缓存完全 opt-in，段配置 `dynamic`/`revalidate`/`fetchCache` 被 `use cache` 体系取代。**边界**：升级的最大风险是"静默回退"——依赖旧默认缓存的页面不报错，而是每次请求真实取数，流量与延迟成本悄悄翻倍。**实践**：升级前审计全部 fetch 调用点并显式声明缓存意图，构建产物里核对哪些路由仍是静态；写操作后用 `revalidateTag`/`updateTag` 精准失效。

同一套四段式也适用于"'use client' 到底标了什么"：① 结论——它是 client 模块图的**进入点**，不是文件属性；② 机制——以该文件为根的整个 import 子图都进 client bundle，server 组件可作为 children 从上面穿进来；③ 边界——client 组件同样要经历服务端预渲染，"client"指代码进 bundle、可交互，而不是"只在浏览器跑"；④ 实践——边界下沉到叶子，把 `'use client'` 标在最小交互单元上。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | page/layout 怎么写、`<Link>` 怎么用、params 怎么拿 | 熟悉文件约定与常用 API |
| 懂不懂原理 | fetch 缓存到哪一层、RSC Payload 是什么、静态/动态怎么判定 | 能讲清四层缓存、模块图切分、渲染管线 |
| 能不能扛事 | 升级 15 后接口被打爆怎么查、并行路由 build 失败怎么办 | 有迁移清单和排查预案 |
| 有没有判断力 | 这个页面该静态还是动态、要不要上 Cache Components、该不该用 Next.js | 能说"不该用"的理由 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.1~2.3、4.1、5.2、8.1、13 快问快答 |
| 中级（1~3 年） | 2.4、3.1~3.2、4.2、5.1、6 全部、7.1~7.2、8.2~8.3、9.1、11.1~11.2 |
| 高级（3 年+） | 3.3~3.4、7.3~7.4、9、10 全部、11.3~11.4、12 全部 |
| 选型/架构 | 1.3~1.5、3.3、6.2、10.1、11 全部，重点看每节的"边界"段落 |

### 0.4 本主题专题目录

本主题按「一份总结 + 若干专题」组织，本文给结论与展开要点，机制深挖见下表：

| 文档 | 内容 |
| --- | --- |
| [App Router 路由系统与导航机制详解](app-router-and-navigation.md) | 文件约定全表、动态/并行/拦截路由、导航 API 与 prefetch、soft navigation 时序 |
| [渲染策略详解：静态、动态、ISR、流式与 Cache Components](rendering-strategies.md) | 静态/动态判定、SSG/ISR/流式、PPR 与 Cache Components 实操 |
| [缓存体系全景：四层缓存、use cache 与演进](caching-system.md) | 四层缓存机制、失效工具箱、13→15→16 默认语义演进 |
| [数据获取与 Server Actions 工程详解](data-fetching-and-server-actions.md) | 取数位置决策、fetch memoization、Actions 模式与安全 |
| [Server/Client 边界工程实践详解](server-client-boundary.md) | 模块图切分、边界下沉、第三方库包装、状态库位置 |
| [请求处理链：proxy、middleware 与 Route Handlers](proxy-and-route-handlers.md) | proxy.ts 与 middleware 演进、Edge/Node runtime、Route Handler 缓存语义 |
| [资产优化与元数据：next/image、next/font 与 Metadata API](images-fonts-and-metadata.md) | 图片管线与 16 默认变更、字体零偏移、SEO 元数据与 OG 图 |
| [构建体系：Turbopack、SWC 与 React Compiler](turbopack-and-build.md) | Turbopack 架构与默认化、SWC 编译层、Compiler 接入 |
| [部署形态与运行时：Vercel、self-hosting 与环境配置](deployment-and-runtimes.md) | 部署差异清单、Build Adapters、env 边界与密钥治理 |
| [Pages Router vs App Router：对比、迁移与取舍](pages-router-vs-app-router.md) | 双 router 对照、渐进迁移策略、版本时间线 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

### 0.5 本文目录

1. 基础认知
2. 路由与导航
3. 渲染策略
4. Server/Client Components
5. 数据获取与 Server Actions
6. 缓存体系（必考）
7. proxy、middleware 与请求处理链
8. 资产优化与 SEO
9. 构建体系
10. 部署与运行时
11. Pages Router vs App Router 与版本时间线
12. 工程踩坑与场景设计
13. 快问快答 40 题
14. 面试答题模板与反问
15. 参考资料

---

## 1. 基础认知

### 1.1 Next.js 是什么

**结论**：Next.js 是一个以 React 为核心的**元框架（meta-framework）**——React 只负责"UI=f(state)"的渲染模型，路由、渲染策略、数据获取、构建工具、部署形态这些"生产一个真实应用还缺的东西"，全部由 Next.js 整合并给出约定。

| 它整合的四件事 | 提供什么 | 关键 API/机制 |
| --- | --- | --- |
| 路由 | 文件系统路由（App Router） | `app/` 目录约定、layout/page、并行/拦截路由 |
| 渲染策略 | SSG/SSR/ISR/流式/PPR，页面与段级混用 | 静态/动态判定、`loading.js`、Cache Components |
| 数据获取 | RSC 服务端直连 + Server Functions | async server 组件、Server Actions、`use cache` |
| 构建与部署 | 一体化 dev/build 工具链与部署契约 | Turbopack/SWC、React Compiler、Build Adapters |

两个定位级事实，面试时值得先摆出来：

- **React 官方把 RSC 的落地托付给框架**：react.dev 明确建议用框架（Next.js 等）承载 RSC 与 Server Functions——RSC 的 bundler 集成 API 不受 semver 保护，自研集成是高危动作（背景见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 1.1、[React 常见面试题总结](../react/summary.md) 12.4）；
- **Next.js 是 Vercel 主导的开源项目**，版本节奏约一年一个大版本（15→16→17），安全发布自 2026-07 起正式化（月度节奏 + 预告制）。

### 1.2 它解决 SPA 的哪些问题

**结论**：裸 React（Vite + React Router 的纯 CSR）的所有结构性短板，Next.js 都给了框架级答案——每一条都对应一类面试题。

| SPA 痛点 | Next.js 解法 | 对应章节 |
| --- | --- | --- |
| 首屏白屏、SEO 弱（HTML 靠 JS 生成） | SSR/SSG/流式/PPR，HTML 提前到 | 第 3 章 |
| 组件代码全量进 bundle | RSC：server 组件零 JS 下发 | 第 4 章 |
| 取数瀑布（useEffect 串行请求） | server 组件 async/await 直连数据源 + 请求内去重 | 第 5 章 |
| 路由/数据/缓存要自己拼装 | 文件约定 + 统一缓存体系 | 第 2、6 章 |
| 密钥与隐私逻辑防不住 | server-only 边界、密钥不出服务器 | 第 4、10 章 |
| 状态持久化（跨路由保留布局/滚动） | 嵌套 layout 跨导航不重挂 | 第 2 章 |

**边界与代价**：这些解法不是免费的——SSR 需要服务器计算成本，RSC 引入"两台计算机"的心智负担与序列化约束，缓存体系的历史包袱（13→15→16 语义反转）抬高了升级成本。**判断"该不该用 Next.js"时，先判断这些代价你的场景付不付得起**。

### 1.3 与 Remix / React Router 7 / 裸 Vite+React 的取舍

**结论**：三者都是"React + 路由"，分歧在**渲染模型与代码归属**——Next.js 走 RSC 路线（server 组件不进 bundle），React Router 7（Remix 已并入其中）走 loader/action + SSR 路线（组件仍全量进 bundle），裸 Vite+React 是纯 CSR 自装一切。

| 维度 | Next.js（App Router） | React Router 7（framework mode） | Vite + React 裸写 |
| --- | --- | --- | --- |
| 渲染模型 | RSC + 流式 SSR + PPR | SSR/SSG（loader 预载，无 RSC） | CSR |
| 数据获取 | server 组件直连 + Server Actions | loader/action，POST 提交 | 自选（TanStack Query 等） |
| 缓存 | 框架缓存体系（`use cache`） | HTTP 语义为主 | 自己管 |
| 组件代码 | server 部分不进 bundle | 全量进 bundle | 全量进 bundle |
| 生态位 | 全栈框架，部署契约丰富 | 库起家、框架化，迁移自 SPA 顺滑 | 最轻，一切自己拼 |

选型立场：**从 SPA 渐进升级选 React Router 7 成本最低**（心智模型连续）；**新项目要 RSC/Server Actions/Cache Components 这条路线选 Next.js**；**纯静态内容站两个都不如 Astro**（岛屿架构，交互 JS 更少）。

**追问：React Router 7 也会做 RSC 吗？** 在推进（实验性支持），但它不掌握 Next.js 这种"框架 + 部署平台"的整合深度；RSC 的完整体验依赖 bundler 与框架的深度协作。

### 1.4 什么场景不该用 Next.js

**结论**：Next.js 的价值来自"整合"，如果场景吃不到整合的价值，就要付多余的成本。

| 场景 | 为什么不必用 | 更合适的方案 |
| --- | --- | --- |
| 纯静态营销页/文档站 | 用不到 SSR/RSC，框架约束是负担 | Astro / 纯静态生成 |
| 内网重交互后台（无 SEO 诉求） | SSR 成本白付，CSR 足够 | Vite + React SPA |
| 对外 API 服务 | Route Handler 不是 API 框架定位（无版本化/网关治理生态） | Express/NestJS/Hono |
| 移动端 Hybrid 强控 WebView | 框架的预渲染与缓存协议帮不上 | 裸 React + 原生桥 |
| 团队无 Node.js 运维能力且不能上 Vercel | self-hosting ISR/图片优化要自己搭 | 纯 CSR 或传统 SSR 框架 |

**追问：那"既有营销页又有重后台"怎么办？** 常见做法是 Next.js 承载营销/商品/内容（吃 SEO 与渲染红利），后台部分整体划进 client 边界（等效 SPA），或者干脆分仓——**框架选型按页面形态分层，不必一刀切**。

### 1.5 版本基线与支持政策

**结论**：Next.js 官方采用两阶段 LTS 模型——**当前 16.x 是 Active LTS（2025-10-21 发布，收新特性与安全补丁）；15.x 是 Maintenance LTS（只收关键修复与安全更新，安全支持已从原定的 2026-10-21 延长至 2027-01-31）；14.x 及以下已停止支持**。

| 版本 | 状态 | 面试要点 |
| --- | --- | --- |
| 16.x | Active LTS | 新特性（Cache Components、proxy.ts）都在这里 |
| 15.x | Maintenance LTS（至 2027-01-31） | 存量项目主力；补丁以 semver-minor 形式发布（15.5.x） |
| ≤14.x | EOL | 不再收安全补丁，生产风险项 |

2026 年的安全发布节奏值得知道：7 月起进入"预告 + 按期发布"的正式流程；**2026-10-14 发布 16.4.1/15.5.28（修复两枚 Critical RCE 与一枚 High DoS），2026-11-03 发布 16.4.5/15.5.29（七枚中高危缓存类漏洞）**——面试聊到"你怎么管理框架升级"时，这是现成的素材（详见 11.4）。

---

## 2. 路由与导航

### 2.1 文件约定：App Router 的地基

**结论**：App Router 用 `app/` 目录结构定义路由——**目录是 URL 段，`page.js` 才让目录成为可访问路由**；其余文件都是"给这个路由段挂能力"。

| 文件 | 作用 | 高频考点 |
| --- | --- | --- |
| `page.js` | 路由唯一入口 | 没有 page 的目录不可访问 |
| `layout.js` | 共享布局，**跨导航持久、不重挂** | 根 layout 必须含 `<html>/<body>`；嵌套 layout 状态保留 |
| `template.js` | 布局但**每次导航重建实例** | 入场动画场景；与 layout 的区别是经典题 |
| `loading.js` | 即时加载 UI | 本质是该段的 Suspense/流式边界（见 3.2） |
| `error.js` | 路由段级错误兜底 | 必须是 client 组件；`global-error.js` 兜根 |
| `not-found.js` | 404 UI | 服务端 `notFound()` 抛出后渲染最近的 not-found |
| `route.js` | API 端点（Route Handler） | 与 page 不能同段共存 |
| `default.js` | 并行路由 slot 的回退 UI | **16 起所有 slot 必须显式提供，否则 build 失败** |
| `proxy.ts` | 请求进入应用前的统一入口 | 16 起取代 middleware.ts（见第 7 章） |

### 2.2 动态路由与特殊约定

**结论**：动态段用方括号写，特殊结构用括号/`@`/`.` 前缀表达——**括号类型决定"参与不参与 URL"，`@` 与 `.` 决定"并行与拦截"**。

| 写法 | 含义 | 典型场景 |
| --- | --- | --- |
| `[id]` | 动态段 | `/posts/[id]` |
| `[...slug]` | catch-all | 多级路径兜底 |
| `[[...slug]]` | optional catch-all（含自身为空） | 根级文档站 |
| `(marketing)` | 路由组：参与组织、不参与 URL | 同一 URL 不同布局分组 |
| `@modal` | 并行路由 slot：同 URL 同时渲染多 pane | 弹窗与页面并存、可独立回退 |
| `(.)photo` | 拦截路由：软导航时拦截成 modal，硬导航仍走原页 | 列表点图弹层、直链进全页 |

三个高频细节：

- **16 起（破坏性变更）并行路由所有 slot 必须提供 `default.js`**，否则构建直接失败——迁移时按提示补一个调用 `notFound()` 或返回 `null` 的文件即可还原旧行为；
- 动态段参数一律 **`await params`** 拿值（15 异步化、16 全量移除同步访问，见 6.2 与 11.3 的版本口径）；
- 根级动态段（如 `[lang]`）的参数以前要逐层透传，**16.3 起可用 `next/root-params` 的 root params 在任意 Server Component 直接读取**（且可在 `use cache` 作用域内使用）。

### 2.3 导航 API 怎么选

**结论**：按"谁发起、在哪层"选——**声明式跳转用 `<Link>`，客户端事件逻辑用 `useRouter`，服务端决策用 `redirect`/`notFound`**。

| API | 所在层 | 语义 | 典型场景 |
| --- | --- | --- | --- |
| `<Link href>` | 客户端，声明式 | 视口内自动 prefetch + soft navigation | 一切站内跳转的默认选择 |
| `router.push/replace` | 客户端，命令式 | 编程式导航（push 入栈 / replace 换栈） | 登录成功后跳首页（replace 防回退回登录页） |
| `router.refresh()` | 客户端 | 重取当前路由的 server 组件树并调和 | 写操作后刷新数据，**不清服务端缓存**（见 6.3） |
| `router.back/forward` | 客户端 | 浏览器历史 | 关弹层回列表 |
| `redirect(path)` | 服务端（组件/Action） | 抛特殊错误中断渲染，改发 307（Action 中 303） | 权限不足跳登录、Action 后跳详情 |
| `permanentRedirect(path)` | 服务端 | 308 永久重定向 | URL 结构迁移 |
| `notFound()` | 服务端 | 渲染最近 not-found UI | 数据不存在 |

**追问：redirect 是怎么"跳转"的？** 它不是返回值控制流，而是**抛出一个框架特殊错误**让渲染中断——所以不能被自己的 try/catch 吞掉，这也是"redirect 之后还要 return null"的原因。

### 2.4 soft navigation 与 prefetch

**结论**：App Router 的导航默认是 **soft navigation**——客户端只向服务器请求目标路由的 **RSC Payload**（不是整页 HTML），DOM 按 Payload 调和更新，共享 layout 不重挂、client 状态保留、浏览器历史入栈。RSC Payload 的结构与序列化白名单见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 4.3，这里只记一句话：**Payload = server 渲染结果 + client 组件占位与引用 + 传递的 props**。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务器
    Note over B: 点击 <Link>
    B->>S: 请求目标路由的 RSC Payload（非整页 HTML）
    S->>S: 目标段 server 组件树渲染
    S->>B: 返回 RSC Payload
    Note over B: 按 Payload 调和更新 DOM<br/>共享 layout 不重挂、client 状态保留
    B->>B: history.pushState 入栈（可前进/后退）
```

prefetch 的默认行为（`<Link prefetch>` 未设置时）：

| 目标路由 | 预取内容 |
| --- | --- |
| 静态路由 | 完整 RSC Payload（点了直接切换） |
| 动态路由 | 只预取到**最近的 `loading.js` 边界**（部分 Payload），点了先出 loading 壳 |
| 显式 `prefetch={true}` | 强制完整预取（代价是带宽） |

三个演进节点，按时间线背：

- **Next 16**：导航增强——layout 去重与增量 prefetching，无需改代码生效；
- **Next 16.3**：**Instant Navigations**（opt-in 套件，见 3.4）中的 **Partial Prefetching**——框架可从任意路由提取可复用的 loading shell，`<Link prefetch={true}>` 可精确控制预取目标页的多少内容；配套 Navigation Inspector（暂停在 shell 检查导航序列）与 Playwright 回归测试助手；
- **方向**：官方明示 Instant Navigations 的行为会在未来大版本转为默认——"dynamic by default, with no hidden or implicit caching"。

**追问：为什么刷新数据用 `router.refresh()` 而不是 `location.reload()`？** refresh 只重跑当前路由的 server 组件树并最小化调和，client 状态全部保留；reload 丢掉一切。高频陷阱是**误以为 refresh 会清服务端缓存**——它不会（见 6.3）。

---

## 3. 渲染策略

### 3.1 静态还是动态：判定规则

**结论**：App Router 按**段（segment）**判定——**触发了"动态 API"或依赖请求时数据 → 动态渲染；否则构建时预渲染（静态）**。

| 信号 | 结果 |
| --- | --- |
| 使用 `cookies()`/`headers()`/`draftMode()`/`connection()` 等动态 API | 该段动态渲染 |
| 使用未缓存的动态取数（`searchParams`/`useSearchParams()` 等） | 动态渲染 |
| 仅静态内容 + 显式缓存的数据 | 构建时预渲染 |
| `export const dynamic = 'force-static'/'force-dynamic'` | 段配置强制（cacheComponents 下被 `use cache` 取代） |

传统模型下这个判定是"全有或全无"（一个动态 API 让整段动态），这是 PPR 要解决的问题（见 3.3）。

### 3.2 SSG / ISR / 流式

**结论**：三者共享"静态优先"的思路，差别在**再生时机与交付形态**——SSG 构建时一次成型，ISR 构建时生成 + 后台按周期再生，流式是**交付形态**（HTML 按边界分块输出），可与前两者叠加。

| 手段 | 机制 | 版本口径 |
| --- | --- | --- |
| SSG | 构建时预渲染整段 | 基础能力 |
| ISR | `export const revalidate = 60`（段配置）或数据源 `next: { revalidate }`；后台再生、过期先返回旧值 | cacheComponents 下改用 `cacheLife` 档位表达 |
| 流式 | `loading.js` 即该段的 Suspense 边界；先发 shell，慢的部分随流补齐 | React 18+ 能力，机制见 react 专题 2.2 |
| PPR | 静态壳预渲染直出 + 动态"洞"请求时填充 | React 19.2 提供 `prerender`/`resume` 底层 API；Next 侧由 Cache Components 落地 |

一句话记住关系：**SSG/ISR 管"HTML 何时生成"，流式管"HTML 怎么到"，PPR 管"一段 UI 能否部分静态部分动态"**。六形态对比与水合机制见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 第 1~3 章。

### 3.3 Cache Components：16 的缓存新模型（必考）

**结论**：Cache Components 是 Next.js 16 引入的**显式缓存模型**——开启 `cacheComponents: true` 后，**所有动态代码默认请求时执行，缓存完全 opt-in**（官方原话 "caching with Cache Components is entirely opt-in"），用 `'use cache'` 指令声明"这段 UI/数据要缓存"，取代旧的 experimental PPR 开关与段配置。

| 要素 | 作用 |
| --- | --- |
| `cacheComponents: true` | 总开关；**16.4（2026-10）起 create-next-app 新应用默认开启，官方宣布 Next.js 17 将成为框架默认** |
| `'use cache'` | 页面/组件/函数级缓存指令 |
| `cacheLife(profile)` | 缓存生命周期档位（`'max'`/`'hours'`/`'days'` 等内置 profile） |
| `cacheTag(tag)` | 打标签，供 `revalidateTag`/`updateTag` 精准失效 |
| `updateTag()` / `refresh()` | Server Action 内使用：前者"读你所写"式失效，后者只刷新未缓存数据 |
| `ensureStatic`（16.4） | 声明"该路由的 shell/prefetch/navigation 必须静态"，防止动态组件意外混入 |

它同时取代了三类旧机制：

1. **`experimental.ppr` 开关**（16 中移除）——PPR 不再是独立实验特性，而是 `use cache` + Suspense 组合自然产生的"静态壳 + 动态洞"；
2. **段配置 `dynamic`/`revalidate`/`fetchCache`**——被 `'use cache'` + `cacheLife`/`cacheTag` 显式声明取代；
3. **`experimental.dynamicIO`**——就是它的前身（16 中改名转正）。

**边界与代价**：心智模型从"框架帮我缓存"变成"我声明哪里缓存"——写惯 13/14 的团队要整体换脑子；未声明 `use cache` 的页面全部动态渲染，构建产物里"静态路由清单"会肉眼可见地缩短，这是迁移后必须核对的第一件事。

### 3.4 Instant Navigations（16.3）

**结论**：16.3（2026-08）发布的 opt-in 导航套件，目标原话是"把 client-driven SPA 的响应速度带给 Next.js，同时不牺牲 server-driven 模型的好处"——组成：Instant Insights（慢导航自动暴露）、Partial Prefetching（见 2.4）、改进的 ISR（构建时被省略的 URL 可对首访者即时返回 loading 壳）、Navigation Inspector、Playwright 助手。

面试价值不在背清单，而在**说清动机**：Server Components 省了 JS 但让导航"感觉变慢"、旧缓存模型隐式难懂、prefetch 过激——Instant Navigations 与 Cache Components 是同一轮"简化回本质"的两面。

---

## 4. Server/Client Components

### 4.1 边界一句话与能力对照

**结论**：App Router 中**默认一切都是 Server Component**，`'use client'` 是唯一的显式声明——它标记 client 模块图的**进入点**，不是文件属性。机制细节（模块图切分、RSC Payload、序列化白名单、Server Functions 协议）已由 [SSR 与 Server Components](../react/ssr-and-server-components.md) 第 4~5 章详述，这里只放速查结论：

| 能力 | Server 组件 | Client 组件 |
| --- | --- | --- |
| useState/useEffect/浏览器 API | ❌ | ✅ |
| async/await 直连数据源 | ✅ | ❌（用 `use()`/Effect） |
| 客户端 bundle 占用 | **零** | 计入 |
| 运行位置 | 仅服务端 | **两端都执行**（"client"指进 bundle 可交互） |
| 跨边界 props | 必须可序列化（Promise/Map/Set/Date 可以，函数/类实例不行） | 同左 |

React 19.3 起还有一条：server 组件可直接渲染从 `'use client'` 模块导入的 `<Context>`（创建仍只能在 client 模块）——从 server 向下注入低频全局值不再需要手写 Provider 壳。

**追问：'use client' 文件里的组件会在服务端跑吗？** 会——SSR 预渲染时它在服务端执行一次，水合后在浏览器执行；这是"SSR 与 RSC 可组合"的前提。

### 4.2 边界怎么划：三条工程实践

**结论**：默认 server 的意义是**逼你把交互边界推到最靠近交互的叶子**，让 bundle 只装真正需要交互的代码。

1. **叶子优先**：从子树中找出真正需要 state/event/browser API 的最小单元标 `'use client'`，宁可多标小文件，不要把整棵业务树抬进 client 图；
2. **第三方库薄包装**：浏览器专用库（图表、地图、富文本）用一个 `'use client'` 的薄包装文件包住——库的全部依赖随入口文件进入 client 图，业务树其余部分不受影响；
3. **Provider 穿 children**：带状态的 Provider 保持薄壳，server 内容作为 `children` 从上面穿进来——children 在服务端已渲染完毕，client 收到的是结果。

完整清单与反模式见专题 [Server/Client 边界工程实践详解](server-client-boundary.md) 与 react 专题 8.1~8.2。

---

## 5. 数据获取与 Server Actions

### 5.1 取数位置决策

**结论**：先问"这份数据服务谁、何时被消费"，再选位置——**首屏与 SEO 数据在 server 组件直连取，交互期数据在 client 取，给第三方/非 React 消费方的才写 Route Handler，写操作走 Server Action**。

| 位置 | 适用 | 代价/边界 |
| --- | --- | --- |
| Server 组件 `async/await` | 首屏、SEO、隐私数据（密钥不出服务器） | `await` 在 shell 必经路径会拖 TTFB——该配 Suspense 就配 |
| Client（TanStack Query/SWR） | 分页加载、轮询、失效重试等交互期取数 | 进 bundle；注意请求瀑布 |
| Route Handler（`route.js`） | webhook、第三方消费方、非 React 客户端 | 自家 UI 走它多一跳；**不在组件树内，不享受 fetch memoization** |
| Server Action | 写操作（提交/变更/删除） | 公网端点，必须鉴权校验（见 5.2） |

**fetch memoization 一句话**：同一次服务端渲染内相同 URL + options 的 GET fetch 自动去重——解决 layout/page/兄弟组件重复请求，生命周期仅限单次请求、无需失效（机制与边界见 react 专题 6.1）。

### 5.2 Server Actions：写操作的一等公民

**结论**：`'use server'` 把 async 函数声明为可从客户端调用的服务端端点——客户端调用即发起一次序列化参数的 POST；与 `useActionState`/`useFormStatus`/`useOptimistic` 组合后，`<form action={fn}>` 的 pending 态、错误处理、乐观更新全部收进框架，且 JS 未加载时表单仍可原生提交（渐进增强）。

最小可用形态（`useActionState` 管 pending 与返回值，表单无 JS 也能提交）：

```jsx
// actions.js
'use server';
export async function createPost(formData) {
  await db.posts.create({ title: formData.get('title') });
  updateTag('posts');            // 读你所写：本次响应立刻反映新值（见 6.3）
  return { ok: true };
}
```

```jsx
// new-post.jsx（client 组件）
'use client';
import { useActionState } from 'react';
import { createPost } from './actions';

export function NewPost() {
  const [state, submit, isPending] = useActionState(createPost, null);
  return (
    <form action={submit}>
      <input name="title" required />
      <button disabled={isPending}>发布</button>
      {state?.error && <p>{state.error}</p>}
    </form>
  );
}
```

协议层机制（参数序列化限制、与 REST 分工、安全模型）已在 [SSR 与 Server Components](../react/ssr-and-server-components.md) 第 5 章详述，工程侧记三条硬规则：

1. **每个 Server Action 都是公网 HTTP 端点**：参数完全受客户端控制，鉴权与校验必须在函数体内显式做，不存在"内部调用所以不用查"；
2. **Action 里是改缓存的最佳位置**：写完数据接着调 `revalidateTag`/`updateTag`/`refresh`（见 6.3），读你所写；
3. **与 Route Handler 的分工**：只有自家 UI 消费的写操作用 Action；需要被第三方调用的才写成 Handler。

### 5.3 与 REST 的分工一句话

**判断标准就一条——这个端点有没有第二个消费方**：没有，用 Server Action（类型端到端、同仓库部署）；有，走 REST/GraphQL（契约可驱动多端）。完整对照表见 react 专题 5.4。

---

## 6. 缓存体系（必考）

### 6.1 四层缓存一句话版

**结论**：传统 App Router 模型（cacheComponents 之前）有四层缓存，**每层的"缓存什么、活多久、怎么失效"都不同**——面试要求一口气说全：

| 层 | 缓存什么 | 存活范围 | 失效方式 |
| --- | --- | --- | --- |
| Request Memoization | 同一请求内重复的 GET fetch | 单次请求的组件树渲染期 | 随请求结束自然消亡，无需失效 |
| Data Cache | fetch 结果跨请求持久化 | 从缓存写入到显式失效/重新部署 | `revalidateTag`/`revalidatePath`、周期 revalidate |
| Full Route Cache | 路由级 HTML + RSC Payload | 构建时静态化，直到段内数据失效 | 段级 revalidate、标签失效、重新部署 |
| Client Router Cache | 客户端已导航路由的 Payload | 浏览器内存，按 staleTime | 15 起 page 段 staleTime 0；loading 段约 5 分钟 |

Cache Components 模型下，前三层被 `'use cache'` 统一抽象（声明式指定缓存什么、`cacheLife` 定时长、`cacheTag` 定失效），Client Router Cache 的职责部分转移给 Partial Prefetching。机制深挖见专题 [缓存体系全景](caching-system.md)。

### 6.2 13 → 15 → 16 默认语义演进（最高频考点）

**结论**：主线是**"默认缓存一切" → "默认动态、显式缓存" → "缓存完全 opt-in"**——两次反转都发生在默认值上，这是 Next.js 面试最容易翻车、也最能拉开差距的地方。

| 版本 | fetch 默认 | GET Route Handler | Client Router Cache | 模型 |
| --- | --- | --- | --- | --- |
| 13~14（2022~2023） | 缓存（近似 force-cache） | 缓存 | 长缓存 | "缓存一切"启发式 |
| **15（2024-10，破坏性）** | **不缓存**（`force-cache` 显式开启） | **动态**（`force-static` 显式开启） | **page 段 staleTime 0**（loading 段仍约 5 分钟，前进/后退仍走缓存） | "默认动态、显式缓存" |
| **16（2025-10）** | `use cache` 显式声明 | 同一模型（不碰未缓存/运行时数据即可预渲染） | Partial Prefetching 接管 | "缓存完全 opt-in"（cacheComponents） |
| 16.4（2026-10） | create-next-app 默认 cacheComponents；**17 将框架默认** | 同左 | 同左 | 显式模型成为默认 |

**15 为什么敢把默认全改掉**（官方口径）：App Router 初版的缓存默认是"为了最优性能的启发式"，但社区反馈它不可预期——第三方库里的 fetch 也被缓存、行为随调用位置变化，且与 PPR 的"按需缓存"模型冲突。**这个"为什么"比"改了什么"更常被追问**。

**边界与代价**：升级 15+ 最危险的坑是**静默回退**——依赖旧默认的页面不报错，而是每请求真实取数；`force-dynamic` 在 15 起还会给 fetch 设 `no-store`。迁移清单见 0.1 的例子。

### 6.3 失效工具箱

**结论**：失效有五把钥匙，按"作用范围 + 调用位置"记：

| 工具 | 作用范围 | 关键口径 |
| --- | --- | --- |
| `revalidateTag(tag, profile)` | 同标签的所有缓存 | **16 起需要第二个参数（`cacheLife` profile，官方推荐 `'max'`）启用 SWR 行为，单参形式已废弃** |
| `updateTag(tag)` | 同标签（Server Action 内） | "读你所写"：本次响应立刻反映新值 |
| `refresh()` | Server Action 内 | 只刷新**未缓存**数据，完全不动缓存 |
| `revalidatePath(path)` | 路径级 | 整路径服务端缓存失效 |
| `router.refresh()` | 客户端 | 重渲染当前路由段，**不清 Data Cache/Full Route Cache**——与 `revalidatePath` 的区别是高频题 |

**追问：`revalidateTag` 为什么从单参变双参？** 单参只做"立即失效"，双参引入 stale-while-revalidate 语义——失效后旧值可继续服务、后台再生，把"失效即卡顿"变成"失效但无感"。记住推荐值 `'max'`。

---

## 7. proxy、middleware 与请求处理链

### 7.1 请求处理链全景

**结论**：一个请求进入 Next.js 应用，先过 **proxy.ts**（16 起，原 middleware 位置），再按 URL 分流到 **Route Handler** 或**页面渲染管线**——proxy 是唯一能"改写请求方向"的层。

```mermaid
flowchart LR
    A["浏览器请求"] --> B["proxy.ts<br/>（Node.js runtime）<br/>鉴权/重写/分流/A-B"]
    B -- "改写/短路响应" --> E["响应"]
    B -- "放行" --> C{"URL 匹配"}
    C -- "route.js" --> D1["Route Handler<br/>REST 语义"]
    C -- "page" --> D2["页面渲染管线<br/>layout/page + RSC + 流式"]
    D1 --> E
    D2 --> E
```

### 7.2 proxy.ts 取代 middleware.ts（16）

**结论**：Next.js 16 用 `proxy.ts` 取代 `middleware.ts`，官方定位是"让应用的 network boundary 显式"——**proxy.ts 跑在 Node.js runtime**；middleware.ts 降级为"Edge 用例专用"但已废弃、未来移除。

| 维度 | proxy.ts（16+，推荐） | middleware.ts（废弃保留） |
| --- | --- | --- |
| 运行时 | Node.js（完整 Node API） | Edge Runtime（受限 API 子集） |
| 文件/导出 | `proxy.ts`，导出函数名 `proxy` | `middleware.ts`，导出函数名 `middleware` |
| 迁移成本 | 改名文件 + 改导出名，逻辑不变 | —— |
| 前途 | 主线 | 未来版本移除 |

### 7.3 Edge Runtime 的边界

**结论**：Edge Runtime 是"受限的 JavaScript 运行时"——**部分 Node API 不可用**（多数数据库驱动、fs 全家连不上），换来毫秒级冷启动与全球边缘部署；适合重写、A/B、地理分流、bot 检测这类"轻决策"，重逻辑（连库、密钥库）必须放 Node 侧。

middleware 时代的经典坑就是"在 middleware 里连数据库"——Edge 下要么报错要么只能走 HTTP 服务；proxy.ts 回到 Node runtime 后这类限制解除，但**入口层的职责仍是"快决策"，别把业务逻辑搬进来**。

### 7.4 Route Handlers 的语义

**结论**：`route.js` 是标准 HTTP 端点，**15 起 GET 默认动态（不缓存）**，要静态用 `export const dynamic = 'force-static'`；sitemap/robots/OG image 这类特殊 metadata 路由仍默认静态。它不在组件树内，所以不享受 fetch memoization（react 专题 6.1 的边界）。

分工口诀：**给自家 UI 的读写用 Server Action/组件直连，给别人的才写 Handler**。

**追问：全站鉴权重定向放哪一层？** 入口统一拦截放 proxy（一次写全站生效、可改写可短路）；页面内条件跳转（如"无权看这篇"）放组件里 `redirect`；两者都做时注意 proxy 只做粗粒度、细粒度留给页面，避免双重维护。

---

## 8. 资产优化与 SEO

### 8.1 next/image 与 16 的默认变更

**结论**：next/image 负责"格式转换、尺寸适配、懒加载、防布局偏移"四件事；**Next.js 16 收紧了一组默认值**——方向是减少无意义的变体数量、堵住枚举与 SSRF 类风险：

| 变更项 | 16 的默认 | 旧默认 |
| --- | --- | --- |
| `images.qualities` | `[75]`（quality 会被收敛到允许值） | `[1..100]` |
| `images.minimumCacheTTL` | **4 小时**（14400s） | 60s |
| `images.imageSizes` | 移除 `16` | 含 16 |
| 本地 IP 优化 | 默认屏蔽（`dangerouslyAllowLocalIP` 才放开） | 允许 |
| `maximumRedirects` | 3 次 | 无限 |
| 本地 src 带查询串 | 需显式 `images.localPatterns` | 直接可用 |

配套口径：远程图片用 `images.remotePatterns`（`images.domains` 已废弃）、`next/legacy/image` 已废弃、优化器依赖 sharp（**≥0.35.5**，见下方安全事件）。另有两个高频问法：

- **为什么默认 quality 只留 75？** 绝大多数项目实际只产出一个 quality 档（75），白名单收敛后 srcset 与优化变体数量显著减少；
- **2026-10-14 安全更新**：图片优化 API 在 glibc Linux + SVG 场景下存在上游库内存缺陷导致的未认证 RCE（CVE-2026-96889），修复随 16.4.1/15.5.28 发布、要求 sharp ≥ 0.35.5——聊"图片优化为什么不是免费的"时这是现成论据。

### 8.2 next/font

**结论**：next/font 在**构建时**下载并自托管字体（无第三方请求）、自动 `size-adjust` 消除字体切换的布局偏移（CLS）、自动声明 preload——它把"字体三坑"（外链延迟、布局偏移、FOUC）一次性打包解决。

### 8.3 Metadata API

**结论**：SEO 元数据有两种写法——**静态 `metadata` 导出**（简单场景）与 **`generateMetadata`**（按 params/searchParams 动态生成），覆盖 title/description/OG/canonical 等；配文件约定 `sitemap.ts`/`robots.ts`/`opengraph-image.tsx`（用 `ImageResponse` 代码生成 OG 图）。

细节口径：`generateMetadata` 的 `params` 同样是异步的（16 起）；15 起这些特殊 metadata 路由默认静态。

**追问：OG 图为什么用代码生成而不是切图？** 一份模板吃遍全站动态文案（标题/作者/价格），且随构建更新——`ImageResponse`（JSX 转 PNG）是 Vercel 开源的方案，已成为事实标准。

---

## 9. 构建体系

### 9.1 Turbopack：16 起 dev + build 默认

**结论**：Turbopack 是 Rust 实现的增量 bundler，**Next.js 16 起 dev 与生产构建默认使用**（`next dev --webpack`/`next build --webpack` 显式退出）；官方数字：生产构建快 2~5 倍、Fast Refresh 快至 10 倍。

| 节点 | 内容 |
| --- | --- |
| Next 15（2024-10） | Turbopack **dev** 转稳定（build 仍 webpack） |
| Next 16（2025-10） | dev + **build** 双默认；文件系统缓存 beta |
| Next 16.3（2026-08） | dev 内存占用大幅下降（长会话最高省 90%）、可复用的持久构建缓存、TS 7 类型检查、`import.meta.glob` |
| Next 16.4（2026-10） | **lazy compilation**：lazy server HMR（默认，按需编译服务端模块）、lazy dynamic imports（实验，`turbopackLazyDynamicImports`）；Bundle Analyzer 增强（16.1 已引入） |

自定义 webpack 配置是"必须退回 --webpack"的第一原因——迁移评估时先盘点 webpack 插件依赖。

### 9.2 SWC 与 React Compiler

**结论**：SWC（Rust）承担 JSX/TS 编译与压缩，替代 Babel；**React Compiler 在 Next 16 中已稳定支持**——`next.config.ts` 里 `reactCompiler: true` 开启（默认关闭），编译期自动 memo 化；16.3/16.4 提供实验性的 Rust 版 Compiler（编译更快、内存更省）。Compiler 的原理与边界见 [React 性能优化](../react/performance-optimization.md) 7。

### 9.3 其他构建口径（16 破坏性变更清单）

| 变更 | 说明 |
| --- | --- |
| `next lint` 移除 | 直接用 ESLint/Biome；`next build` 不再跑 lint |
| AMP 移除 | 全部 AMP API 与配置删除 |
| Node ≥ 20.9、TS ≥ 5.1 | 浏览器基线 Chrome/Edge/Firefox 111+、Safari 16.4+ |
| `serverRuntimeConfig`/`publicRuntimeConfig` 移除 | 改用环境变量（见 10.3） |
| 自动 `scroll-behavior: smooth` 移除 | 需要时显式 `data-scroll-behavior="smooth"` |

---

## 10. 部署与运行时

### 10.1 Vercel vs self-hosting

**结论**：Next.js 的能力集默认按 Vercel 设计，self-hosting 完全可行但**要自己补齐"平台托管的部分"**——ISR 再生协调、图片优化缓存、部署间缓存一致性是三大差异点。

| 能力 | Vercel | self-hosting |
| --- | --- | --- |
| 部署单元 | 构建产物全量部署 + 边缘分发 | Docker / node server / OpenNext 适配 |
| ISR 再生协调 | 平台托管 | 多实例需共享 cache handler 与再生态 |
| 图片优化 | 平台托管（含上游 sharp 治理） | 自管 sharp 版本与磁盘缓存（见 8.1 安全项） |
| 缓存失效广播 | 平台内建 | 需要共享 revalidate token/secret |
| 适配层 | 原生 | **16.2 起 Build Adapters API stable** + OpenNext 社区适配 |

面试表达：**"Next.js 16.2 把 Adapter API 转稳定并配套公开的适配测试套件，self-hosting 从'社区方案拼装'进入'官方契约'阶段"**——这体现的是对部署生态的关注。

### 10.2 运行时选择

**结论**：默认 Node.js runtime；需要毫秒级冷启动与全球分发的轻逻辑可按段指定 Edge runtime（`export const runtime = 'edge'`，官方已标注 deprecated）——API 受限是代价（见 7.3）。proxy.ts 的 Node 化（16）说明官方的重心在**把入口层拉回 Node 全能力**，Edge 退为可选项。

### 10.3 env 边界与密钥治理

**结论**：`NEXT_PUBLIC_` 前缀的变量在**构建时内联进客户端产物**——任何 `NEXT_PUBLIC_` 变量用户都看得到，密钥绝不能用它；服务端密钥只在 server 代码引用，`server-only` 包提供编译期防线（client 代码 import 它直接报错）。

三条规则：

1. 密钥只出现在 server 组件/Server Action/Route Handler/`next.config.ts` 的服务端 env；
2. 需要下发客户端的值显式经 props 传递（最小暴露面），不要图省事加 `NEXT_PUBLIC_`；
3. 旧配置 `serverRuntimeConfig`/`publicRuntimeConfig` 在 16 已移除——统一走 env。

**追问：为什么改了 `NEXT_PUBLIC_` 变量必须重新构建？** 内联发生在构建期——它不是运行时读取，而是被字面替换进 bundle。

---

## 11. Pages Router vs App Router 与版本时间线

### 11.1 双 Router 对照

**结论**：两套路由体系在仓库中可共存（渐进迁移的基础），但心智模型不同——**Pages 是"整页为单位的数据获取 + 全 client 组件"，App 是"段为单位 + 默认 server 组件 + 统一缓存体系"**。

| 维度 | Pages Router | App Router |
| --- | --- | --- |
| 数据获取 | `getServerSideProps`/`getStaticProps`（页面级、序列化透传） | server 组件 `async/await`（组件级、直连） |
| 渲染粒度 | 整页二选一（SSR/SSG） | 段级混用 + 流式 + PPR |
| 布局 | 单一 `_app` 嵌套 | 嵌套 layout，跨导航保留状态 |
| 组件模型 | 全部 client 组件 | 默认 server + `'use client'` |
| 数据变更 | API Routes | Server Actions |
| React 版本 | React 18/19 兼容 | 16 搭 React Canary（19.2 特性；16.4 起 19.3） |
| 缓存 | 无框架缓存层 | 四层缓存 / `use cache` |

### 11.2 迁移策略

**结论**：官方路线是**渐进式**——两个 router 同应用共存，按路由逐个搬迁，配合 codemod（`next-async-request-api`、升级助手 `next upgrade`）。两个提醒：官方不建议"Pages 跑 React 18 + App 跑 React 19"的混搭；迁移的最大工作量从来不在路由本身，而在**缓存语义对齐**（6.2）与 async API 改写。

### 11.3 版本演进时间线（必背）

| 版本 | 时间 | 关键节点 |
| --- | --- | --- |
| Next 13 | 2022-10-25 | App Router（beta）发布：文件系统路由 + RSC 落地开端 |
| Next 13.4 | 2023-05 | **App Router 转稳定** |
| Next 14 | 2023-10-26 | Server Actions 稳定、Partial Prerendering 预览、Turbopack 接近稳定（官方宣布 stable 留待后续 minor） |
| Next 15 | 2024-10-21 | **缓存默认反转**（fetch/GET Handler/Client Router Cache）、请求 API 异步化、React 19 |
| Next 16 | 2025-10-21 | **Turbopack dev+build 默认、Cache Components、proxy.ts、异步 API 强制**、image 默认收紧、Node 20.9+ |
| Next 16.2 | 2026-03-18 | **Build Adapters API stable** |
| Next 16.3 | 2026-08-03 | **Instant Navigations**（Partial Prefetching）、root params、dev 内存/构建缓存优化 |
| Next 16.4 | 2026-10-06 | lazy compilation、**create-next-app 默认 cacheComponents**（17 将框架默认）、React 19.3 |
| 16.4.1 / 16.4.5 | 2026-10-14 / 2026-11-03 | 两轮安全发布（详见 11.4） |

### 11.4 LTS 与安全发布节奏

**结论**： LTS 口径见 1.5；**安全发布自 2026-07 起正式化**（"预告 → 按期发布 → 补丁落在两条 LTS 线"的月度节奏）。2026 年两轮关键发布：

| 时间 | 补丁版本 | 内容 |
| --- | --- | --- |
| 2026-10-14 | **16.4.1**（Active LTS）/ 15.5.28 | ① `use cache` 函数返回多个 TypedArray 的未认证 RCE（上游 React 缺陷，Critical）；② 图片优化 API + SVG 的未认证 RCE（CVE-2026-96889，glibc Linux，sharp ≥ 0.35.5）；③ Server Actions DoS（High） |
| 2026-11-03 | **16.4.5** / 15.5.29 | 七枚中高危：`unstable_cache` 与 `use cache` 组合的跨租户缓存泄露、嵌套 `use cache` 根参数泄露、二进制参数缓存投毒、self-host 壳缓存投毒、压缩响应帧错配、`x-middleware-set-cookie` 头泄露 cookie、SVG 拒绝绕过 |

面试价值：这组事实支撑两个高频问题——"你怎么管理框架安全升级"（答：盯 LTS 线 + 预告制排升级窗口 + 安全补丁进 SLA）与"缓存体系为什么是安全面"（答：缓存键与租户隔离是同一件事的两面，2026-11 那轮清一色是缓存类漏洞）。

---

## 12. 工程踩坑与场景设计

### 12.1 高频踩坑清单

| # | 坑 | 根因 | 修复 |
| --- | --- | --- | --- |
| 1 | `params`/`cookies()` 拿到 Promise，属性读出 undefined | 15 异步化、16 全量移除同步访问 | `await params` / `await cookies()`；codemod 批量改 |
| 2 | 页面莫名变慢、接口 QPS 翻倍 | 升级 15 后依赖旧默认缓存的页面**静默回退**为每请求取数 | 审计 fetch 调用点，显式 `force-cache`/`use cache` |
| 3 | `'use client'` 标在入口组件 | 把整棵子树抬进 client bundle | 边界下沉到叶子（4.2） |
| 4 | `revalidateTag('x')` 单参调用告警/行为不符预期 | 16 起单参废弃，需 `cacheLife` profile | `revalidateTag('x', 'max')` 或 Action 内改 `updateTag` |
| 5 | 并行路由 build 失败 | 16 起所有 slot 必须显式 `default.js` | 补 `default.js`（`notFound()` 或 `null`） |
| 6 | middleware 里连数据库报错 | Edge Runtime API 受限 | 迁到 `proxy.ts`（Node runtime）；重逻辑下沉 |
| 7 | 密钥泄漏进 bundle | 用了 `NEXT_PUBLIC_` | server-only 边界 + props 下发（10.3） |
| 8 | Server Action 被扫接口直调 | 它就是公网 HTTP 端点 | 函数体内显式鉴权与校验（5.2） |
| 9 | 远程图片不渲染 | 16 默认收紧：本地 IP 屏蔽、查询串需 `localPatterns` | 按需配置 `remotePatterns`/`localPatterns` |
| 10 | 客户端组件 import server 组件报错 | 只能 children/props 从上向下穿 | 把 server 部分作为 children 传入 |
| 11 | layout 里 `await` 重取数拖住整站 TTFB | await 在 shell 必经路径 | 下放 `loading.js`/Suspense 或 `use cache` |
| 12 | 水合 mismatch 警告 | 两端渲染不一致 | 见 react 专题 2.4（时间/随机/浏览器 API 清单） |

### 12.2 场景设计对照表

| 需求 | 方案 | 关键点 |
| --- | --- | --- |
| 电商商品列表（量大、更新频繁） | ISR / `use cache` + `cacheTag('products')`，写操作后精准失效 | 别全站 `revalidatePath`；失效粒度决定回源成本 |
| 个性化首页（登录态头部 + 静态正文） | Cache Components：正文 `use cache`，头部留动态洞（PPR 效果） | shell 静态直出，动态部分流式补 |
| 重交互管理后台 | 整体 client 边界 + 客户端状态库，server 只做壳与鉴权 | 不硬套 RSC；SEO 诉求为零 |
| 全站鉴权与灰度分流 | proxy.ts 统一拦截 + 页面级 `redirect` 细化 | proxy 只做快决策（7.4） |
| 内容站 SEO | SSG + Metadata API + sitemap/robots + OG 图代码生成 | `generateMetadata` 按 params 出全文 SEO |
| 高频实时数据（行情/协作文档） | 客户端 WebSocket/TanStack Query，绕开请求级缓存 | 请求-响应缓存模型本就不为高频流式数据设计 |
| 多租户 SaaS 的缓存隔离 | 缓存键显式含租户标识，`use cache` 函数参数不可依赖隐式闭包 | 2026-11 安全发布的七枚漏洞清一色是缓存类跨租户/跨用户泄露——缓存键设计与租户隔离是同一件事（11.4） |

### 12.3 排查工具箱

| 工具 | 用途 |
| --- | --- |
| 静态路由指示器（15+ dev） | 当场标出当前路由是静态还是动态——核对"静默回退"的第一工具 |
| dev 日志 Compile/Render 分列（16+） | 区分编译耗时与渲染耗时 |
| Turbopack Bundle Analyzer（16.1 引入 `next experimental-analyze`，16.4 起转正为 `next analyze` 并增强） | 客户端 bundle 构成、最大路由、快照 diff |
| Instant Insights / Navigation Inspector（16.3，cacheComponents） | 自动暴露慢导航、暂停在 shell 检查预取序列 |
| DevTools MCP（16+） | AI agent 辅助调试（devtools 暴露 MCP 接口） |
| React DevTools Profiler / Performance Tracks | 水合与 client 渲染层，见 react 专题 |

---

## 13. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | Next.js 是什么 | React 元框架：路由 + 渲染策略 + 数据获取 + 构建部署的整合 |
| 2 | 解决 SPA 什么问题 | 首屏/SEO（SSR/SSG/PPR）、减 JS（RSC）、取数瀑布（服务端直连）、拼装成本（约定） |
| 3 | 与 React Router 7 的区别 | Next 走 RSC 路线（server 代码不进 bundle）；RR7 是 loader/action + SSR，组件全量进 bundle |
| 4 | 当前版本口径 | 16.x Active LTS（2025-10-21 GA）；15.x Maintenance LTS 至 2027-01-31；≤14 EOL |
| 5 | App Router 入口 | `app/` 目录：目录是 URL 段，`page.js` 使目录成为路由 |
| 6 | layout 与 template 区别 | layout 跨导航持久不重挂；template 每次导航重建实例 |
| 7 | loading.js 的本质 | 该路由段的即时加载 UI + Suspense/流式边界 |
| 8 | 并行路由 slot 的 16 变化 | 所有 slot 必须显式 `default.js`，否则 build 失败 |
| 9 | 动态路由三种写法 | `[id]`、`[...slug]` catch-all、`[[...slug]]` optional catch-all |
| 10 | soft navigation | 客户端导航只取 RSC Payload 调和 DOM；layout 不重挂、client 状态保留、历史入栈 |
| 11 | prefetch 默认行为 | 视口内 Link：静态路由全量预取；动态路由只到最近 loading 边界 |
| 12 | router.refresh 清缓存吗 | 不清——只重渲染当前路由段，服务端缓存原样 |
| 13 | redirect 是什么机制 | 抛框架特殊错误中断渲染并改发 307/303；不能被自己的 try/catch 吞掉 |
| 14 | 静态/动态怎么判定 | 触发动态 API（cookies/headers 等）或依赖请求时数据 → 动态；否则构建时预渲染 |
| 15 | ISR 是什么 | 构建时生成 + 后台按 revalidate 周期再生，过期先回旧值 |
| 16 | Cache Components 是什么 | `cacheComponents: true` 的显式缓存模型：全部动态代码默认请求时执行，缓存靠 `'use cache'` opt-in |
| 17 | use cache 配套 API | `cacheLife`（时长档位）/`cacheTag`（失效标签）；Action 内 `updateTag`/`refresh` |
| 18 | Cache Components 取代了什么 | experimental_ppr 开关、段配置 `dynamic`/`revalidate`/`fetchCache`、experimental.dynamicIO |
| 19 | 四层缓存 | Request Memoization / Data Cache / Full Route Cache / Client Router Cache |
| 20 | fetch 默认缓存吗 | 13/14 缓存；15 起不缓存；16 起 `use cache` 显式声明（版本口径必答） |
| 21 | GET Route Handler 默认 | 15 起动态不缓存，`force-static` 显式开启 |
| 22 | Client Router Cache 的 15 变化 | page 段 staleTime 0；loading 段仍约 5 分钟；前进/后退仍走缓存 |
| 23 | revalidateTag 的新签名 | 第二参传 `cacheLife` profile（推荐 `'max'`）启用 SWR；单参已废弃 |
| 24 | updateTag vs refresh | updateTag 读你所写（失效缓存）；refresh 只刷新未缓存数据、不动缓存（均在 Action 内） |
| 25 | params 还能同步读吗 | 不能——15 异步化、16 全量移除同步访问，必须 `await` |
| 26 | 'use client' 标记什么 | client 模块图的进入点：该文件及其全部 import 子图进 bundle |
| 27 | client 组件在服务端跑吗 | 跑——SSR 预渲染时执行；"client"指进 bundle、可水合交互 |
| 28 | server 组件能用 useState 吗 | 不能——无客户端实例、不重渲染；代码也不进 bundle |
| 29 | 跨边界 props 的要求 | 可序列化：Promise/Map/Set/Date/BigInt 可以；函数（Server Function 引用除外）/类实例不行 |
| 30 | Server Action 是什么 | `'use server'` 的服务端 RPC 端点：公网可达、参数完全受客户端控制、必须显式鉴权 |
| 31 | Server Action vs Route Handler | 自家 UI 的粘合层（无第二消费方） vs 通用 HTTP API（有第二消费方） |
| 32 | proxy.ts 是什么 | 16 起 Node.js runtime 的请求入口层，取代 middleware.ts（Edge、废弃保留） |
| 33 | Edge Runtime 的边界 | 部分 Node API 不可用，换毫秒级冷启动；重逻辑（连库/密钥）必须回 Node |
| 34 | next/image 的 16 默认变更 | qualities `[75]`、minimumCacheTTL 4h、imageSizes 去 16、本地 IP 屏蔽、重定向上限 3 |
| 35 | next/font 解决什么 | 构建时自托管 + size-adjust 消除布局偏移 + 自动 preload |
| 36 | Metadata API 两种写法 | 静态 `metadata` 导出；动态 `generateMetadata`（params 异步） |
| 37 | Turbopack 现状 | 16 起 dev + build 默认 bundler（`--webpack` 退出）；16.4 有 lazy compilation |
| 38 | React Compiler 怎么开 | `reactCompiler: true`（stable，默认关闭）；16.3/16.4 有实验性 Rust 版 |
| 39 | NEXT_PUBLIC_ 的本质 | 构建时内联进客户端产物——改它要重新构建，且绝不能放密钥 |
| 40 | self-hosting 要自己补什么 | ISR 再生协调、图片优化缓存、跨实例缓存失效（16.2 起 Build Adapters API stable） |

---

## 14. 面试答题模板与反问

### 14.1 万能结构：背景 → 方案 → 权衡 → 结果

问"你做过什么 Next.js 相关的治理/迁移"：

> **背景**：营销站 + 商品详情还是 Pages Router，首屏数据靠 `getServerSideProps`，升级需求是统一到 App Router 并治理缓存成本——当时接口成本里约 40% 来自"默认缓存一切"时代的过度缓存与失效缺失。
> **方案**：按路由渐进迁移（双 router 共存）；server 组件直连数据源消灭一跳 BFF；商品页 `use cache` + `cacheTag('products')`，CMS 发布动作在 Server Action 里 `updateTag` 精准失效；营销页保持纯静态。
> **权衡**：没有一步到位上全量 Cache Components——存量页先显式 `force-cache` 对齐语义，`cacheComponents` 只在新页面开启；图片优化默认收紧后补了 `remotePatterns` 白名单。
> **结果**：失效从"整路径"收敛到"标签级"，回源量降约 60%；构建产物静态路由清单成为上线检查项；升级 16.4.5 的安全补丁纳入了常规发布流程。

### 14.2 不会答时怎么办

不要编。可以说：

- "这个默认值的版本我记不准，但我知道它经历过 13→15→16 的语义反转，我可以讲清楚演进逻辑……"
- 把问题拉回相邻领域："这个和 React 层的水合/序列化问题同源……"

面试官更怕"张口就来"，不怕"知道边界"。**版本口径答不准时，主动给出"我以哪个版本为基线"反而加分**。

### 14.3 可以反问的问题

- 团队现在 Next.js 什么版本？升级策略是跟 Active LTS 还是压版本？
- `cacheComponents` 开了吗？缓存语义是 `use cache` 还是段配置混用？
- 部署在 Vercel 还是 self-hosting？ISR/图片优化谁在管？
- Server Action 的鉴权与校验怎么做统一收口？

这些问题能让面试官感觉你维护过真实的 Next.js 工程，而不是只写过 demo。

---

## 15. 参考资料

- Next.js 官方博客（版本事实的主要来源）：<https://nextjs.org/blog>
  - *Next.js 15*（2024-10-21，缓存语义破坏性变更）：<https://nextjs.org/blog/next-15>
  - *Next.js 16*（2025-10-21，Turbopack 默认/Cache Components/proxy.ts）：<https://nextjs.org/blog/next-16>
  - *Next.js 16.2*（2026-03-18，Adapters）：<https://nextjs.org/blog/next-16-2>
  - *Next.js 16.3*（2026-08-03，Instant Navigations）：<https://nextjs.org/blog/next-16-3>
  - *Next.js 16.4*（2026-10-06，lazy compilation/create-next-app 默认 cacheComponents）：<https://nextjs.org/blog/next-16-4>
  - 安全更新（2026-10-14）：<https://nextjs.org/blog/nextjs-security-update-october-14-2026>；安全发布（2026-11-03）：<https://nextjs.org/blog/november-2026-security-release>
- 支持政策（Active/Maintenance LTS 与 15 延期口径）：<https://nextjs.org/support-policy>
- 升级指南：v16 <https://nextjs.org/docs/app/guides/upgrading/version-16>、v15 <https://nextjs.org/docs/app/guides/upgrading/version-15>
- 缓存指南：<https://nextjs.org/docs/app/guides/caching>；迁移到 Cache Components：<https://nextjs.org/docs/app/guides/migrating-to-cache-components>；保持页面静态：<https://nextjs.org/docs/app/guides/keeping-pages-static>
- Server/Client 边界：<https://nextjs.org/docs/app/getting-started/server-and-client-components>
- React 侧兄弟专题（水合/RSC Payload/序列化白名单/Server Functions 的机制深挖）：
  - [SSR 与 Server Components](../react/ssr-and-server-components.md)（本文交叉链接最多的机制来源）
  - [React 常见面试题总结](../react/summary.md)、[React 19 与并发特性](../react/react19-and-concurrency.md)、[React 性能优化](../react/performance-optimization.md)、[React 状态管理与选型](../react/state-management.md)
- 版本口径说明：版本归属以 nextjs.org 官方博客与 support-policy 页为准；13.4 稳定化、14 特性归属等历史节点以官方升级指南与发布记录复核为准。

---

## 附：一页速记

**定位层**
1. Next.js = React 元框架：路由（文件约定）+ 渲染（SSG/SSR/ISR/流式/PPR）+ 数据（RSC/Actions）+ 构建（Turbopack/SWC）。
2. RSC 落地托付给框架：Next.js 是 React 官方推荐的 RSC 载体。
3. 版本：16.x Active LTS；15.x Maintenance LTS 至 2027-01-31；≤14 EOL。

**路由层**
4. 目录是 URL 段，`page.js` 才是路由；layout 持久、template 重建、loading 是流式边界。
5. 16 起并行路由 slot 必须 `default.js`（build 失败）；params 一律 `await`。
6. 导航选型：`<Link>` 声明式、`useRouter` 命令式、`redirect` 服务端（抛错机制）。
7. soft navigation 只取 RSC Payload；prefetch：静态全量、动态到最近 loading 边界。

**渲染层**
8. 动态判定：动态 API 或请求时数据 → 动态；否则构建时预渲染。
9. SSG/ISR 管"何时生成"，流式管"怎么到"，PPR 管"动静混合"。
10. Cache Components：`cacheComponents: true` + `'use cache'`/`cacheLife`/`cacheTag`；取代 experimental_ppr 与段配置；16.4 起 create-next-app 默认、17 框架默认。

**边界层**
11. 默认 server；`'use client'` 是模块图进入点，子孙全进 bundle；client 组件两端都执行。
12. 边界下沉到叶子；第三方库薄包装；Provider 穿 children。

**数据层**
13. 取数位置：首屏 server 直连、交互期 client、给别人才写 Route Handler、写操作走 Action。
14. Server Action = 公网端点：显式鉴权 + 显式校验；`<form action>` 渐进增强。

**缓存层（必考）**
15. 四层缓存：Request Memoization（请求内）/ Data Cache（跨请求）/ Full Route Cache（路由级）/ Client Router Cache（浏览器）。
16. 13/14 默认缓存一切 → 15 全部反转（fetch/GET Handler/Client Router Cache）→ 16 缓存完全 opt-in。
17. 失效：`revalidateTag(tag, profile)`（单参废弃）、`updateTag`（读你所写）、`refresh`（只刷未缓存）、`router.refresh` 不清服务端缓存。

**请求链**
18. proxy.ts（Node runtime）取代 middleware.ts（Edge、废弃保留）；Edge API 受限、重逻辑回 Node。
19. GET Route Handler 15 起默认动态；`force-static` 显式开启。

**资产与构建层**
20. next/image 16 默认收紧（qualities [75]、TTL 4h、去 16px、屏蔽本地 IP）；sharp ≥ 0.35.5 是安全底线。
21. next/font：构建时自托管 + 零布局偏移；Metadata API：静态导出 / `generateMetadata`。
22. Turbopack 16 起 dev+build 默认（`--webpack` 退出）；React Compiler `reactCompiler: true` 稳定支持。
23. 16 移除：`next lint`、AMP、`serverRuntimeConfig`/`publicRuntimeConfig`；Node 20.9+ / TS 5.1+。

**部署层**
24. self-hosting 自补三件事：ISR 再生协调、图片优化缓存、跨实例失效广播；16.2 起 Build Adapters stable。
25. `NEXT_PUBLIC_` 构建时内联——密钥禁用；server-only 是编译期防线。

**一句话**
> Next.js 的所有面试题，最终都指向同一个判断：**你知不知道它的每个"默认值"都在 13 → 15 → 16 之间被重新谈判过——缓存、异步 API、bundler、入口层——并且能说清每个反转背后的动机、迁移的静默风险，以及什么场景根本不该用这套整合。**
