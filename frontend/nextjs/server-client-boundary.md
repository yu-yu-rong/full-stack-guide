# Server/Client 边界工程实践详解

> 一句话概括：App Router 的 Server/Client 边界在框架层落地为四条硬规则——模块图按 `'use client'` 进入点切分、跨界数据必须可序列化、`server-only` 等护栏决定「代码归属」、`NEXT_PUBLIC_` 变量在构建期被静态内联——本文讲这些规则的工程用法：边界下沉、第三方库与 Provider 的包装模式、server 回调的三条正确路径，以及迁移时的度量手段。

预计阅读时间：大约 65 分钟

所属主题：[Next.js 常见面试题总结](summary.md)

本文以 Next.js 16（2025-10-21 GA，官方 Support Policy 中 16.x 为 Active LTS，当前 16.4.x）为基线：16.0 起 Turbopack 成为默认打包器（`next build --webpack` 可退回），App Router 搭载 React Canary（16.0 公告口径含 React 19.2 特性；16.4 起跟进 React 19.3）。版本差异单独标注。机制层（模块图切分、RSC Payload、可序列化白名单、`use(browser())`）已在 [SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md) 详述，本文是框架层的工程实践篇：机制只留三句话，实践展开到位。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.2、3.1、4.1、7.2、9 | 哪些代码会进 bundle、内置组件怎么用、server-only 怎么装、NEXT_PUBLIC_ 为什么改了不生效 |
| 中级（1~3 年） | 全部，重点 2.3、4.2~4.3、5.1、6.2 | `ssr: false` 的合法位置、库的薄包装模式、Provider 薄壳 + children 穿透、server 回调的三条正确路径 |
| 高级（3 年+） | 3.3、5.2~5.3、6.1、8.1~8.2 | 四个指令/护栏的辨析、19.3 直接渲染 Context、报错文本对照、owner/parent 与 bundle 度量 |
| 选型/架构 | 2.1、5、7.3、8.3 | root layout 形态、全局状态方案、构建期 vs 运行期变量、按目录渐进迁移 |

目录：

1. 回顾：三句话版心智模型
2. Next.js 特有的边界形态
3. server-only / client-only：防误引的编译期护栏
4. 第三方库工程实践
5. Context/Provider 模式
6. Props 序列化在 Next.js 的落地
7. 环境隔离：密钥、NEXT_PUBLIC_ 与构建期快照
8. 迁移与度量
9. 高频追问集
10. 参考资料

---

## 1. 回顾：三句话版心智模型

**结论**：React 专题已经讲透了边界机制（模块图切分、RSC Payload、序列化白名单，见 [SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md)），站在 Next.js 的工程视角只需要三句话：

1. **默认都是 server**：官方口径 "By default, layouts and pages are Server Components"——App Router 里唯一需要显式写的声明是 `'use client'`，它标记的是**模块图切分的进入点**：该文件 import 的一切（连同全部子孙）都进入 client 模块图并进 bundle。
2. **client 组件两端都执行**：先在服务端随 RSC 渲染参与首屏 HTML 预渲染，再在浏览器水合获得交互——「client」说的是代码归属与可交互性，不是「只在浏览器跑」。
3. **跨界规则**：数据从上往下走可序列化 props（或 Promise 让 client `use()` 接）；代码的引用只能单向——server 图 import client 组件得到的是引用，client 图**不能 import server 图**；server 组件作为 children/props 从上往下「穿进来」是唯一的穿插形态。

机制全景（Next.js 边界文档口径："Each component's module belongs to the server module graph, the client module graph, or both"）：

```mermaid
flowchart TB
    subgraph SG["server 模块图"]
      P["layout / page（默认 server）"]
      SEC["数据层、密钥、server-only 模块"]
    end
    subgraph CG["client 模块图"]
      E["'use client' 进入点"]
      C1["它 import 的全部子孙"]
    end
    P -->|"import，拿到 client 引用"| E
    E --> C1
    P -.->|"RSC Payload：引用 + 可序列化 props"| CG
    E -.->|"client 图不能 import server 图"| SEC
```

**边界与代价**：两条图各自编译——"Next.js compiles a module used by both graphs separately for each environment"（两端共用的模块被编译两份），所以「边界越碎越好」不成立；切分粒度是 bundle 体积与模块数量的权衡（8.1）。

**实践/追问**：路由段（layout/page/loading）的组成与流式输出属于路由体系，见 [App Router 与导航](app-router-and-navigation.md)；本文聚焦「代码与数据的归属规则」本身。

---

## 2. Next.js 特有的边界形态

### 2.1 root layout 默认 server

**结论**：root layout（`app/layout.tsx`）是整棵组件树的 server 根：可以写成 async、可以直连数据源与密钥、负责输出 `<html>`/`<body>`。全局 Provider 想放这里，必须以「client 薄壳」的形态存在（第 5 章），而不是把 layout 整个标成 client。

**机制**：路由段（layout、page、loading 等）先全部进入 server 模块图；渲染按路由段分块进行并流式输出（官方口径："The rendering work is split into chunks, by individual route segments"），段级机制见 [App Router 与导航](app-router-and-navigation.md)。

**边界与代价**：把 `'use client'` 标到 root layout 上，等于把所有路由段的 UI 都抬进 client 图——server 组件的取数优势、流式分块、静态优化全部失效。官方给 Provider 的建议正是 "render providers as deep as possible in the tree"：壳只包 `{children}`，连 `<html>` 都不要包，"This makes it easier for Next.js to optimize the static parts of your Server Components"。

**实践/追问**：root layout 保持 server 是默认纪律；需要全局交互状态时，先问「这个状态真的需要跨所有路由共享吗」——多数答案是把 Provider 下沉到使用它的路由段。

### 2.2 内置组件自带边界

**结论**：`next/image`、`next/script`、`next/link` 都是「自带进入点」的组件（实现上以 `'use client'` 指令发布，源码口径，可在 `node_modules/next/dist` 下验证；官方文档以行为而非边界归属来描述它们）——**可以直接在 server 组件里渲染，不需要自己包一层**。统一的例外是函数类 props：只要从 server 组件传函数（`onLoad`、`onClick`……），就要求**所在文件**是 client 组件，因为要序列化的是「你这一侧」的函数。

| 组件 | 在 server 组件中直接用 | 函数类 props | 版本注记 |
| --- | --- | --- | --- |
| `next/image` | ✅（文档示例均无 `'use client'`） | `loader`/`onLoad`/`onError`/`onLoadingComplete`：官方口径 "Using props like onLoad, which accept a function, requires using Client Components to serialize the provided function" | 16 起 `priority` 弃用 → 改用 `preload` 或 `loading="eager"` |
| `next/script` | ✅（`beforeInteractive` 的文档示例直接写在 root layout） | `onLoad`/`onReady`/`onError`："does not yet work with Server Components and can only be used in Client Components" | `beforeInteractive` 必须放 root layout、注入初始 HTML 且 "their execution does not block page hydration"；`afterInteractive` 为默认 |
| `next/link` | ✅ | 同一规则——从 server 组件传 `onClick` 会触发函数序列化报错 | `prefetch` 默认 `auto`；"Prefetching is only enabled in production" |

**机制**：`'use client'` 对 node_modules 与内置包同样生效（官方对库作者的口径："add the 'use client' directive to entry points that rely on client-only features"）。内置组件把指令放进了自己的发布入口，消费方因此免于包装——这与 4.1 的第三方库规则是同一条机制。

**边界与代价**：「自带边界」省掉的是包装代码，不省 bundle——组件与其依赖照常进 client 图。另外文档从不以「是否 client 组件」描述它们（`next/link` 的口径是 "a React component that extends the HTML a element to provide prefetching and client-side navigation"），面试时说「内置组件帮你把边界画好了」比背「它们是不是 client」更有价值。

**实践/追问**：为什么 server 组件里 `<Image onLoad={...}>` 会报错？——不是 Image 的身份问题，而是函数 props 要跨越序列化边界（报错原文见 6.1 对照表）。

### 2.3 `next/dynamic` 与 `ssr: false`

**结论**：App Router 里 `next/dynamic` 是 "a composite of React.lazy() and Suspense"；`ssr: false` 表示该组件不参与 `next build` 的预渲染（默认 client 组件都会被 prerender），但**这个选项只能写在 client 组件内**——官方口径："ssr: false option will only work for Client Components, move it into Client Components ensure the client code-splitting working properly"。

| 维度 | Pages Router | App Router（本文基线） |
| --- | --- | --- |
| `ssr: false` 的合法位置 | 任意文件 | 仅 `'use client'` 文件内；server 组件中构建报错 |
| server 组件中的 `dynamic()` | — | 允许，但只起「预加载静态资源（如 CSS）」作用；"When a Server Component dynamically imports a Client Component, automatic code splitting is currently not supported" |
| 默认行为 | SSR 开启 | client 组件默认参与预渲染（"Client components are prerendered during next build"） |
| 动机差异 | 省 SSR 开销 | 圈住依赖浏览器 API 的库（官方举例 "third-party libraries that rely on browser APIs like window or document"） |

```tsx
// components/chart/chart-wrapper.tsx —— 薄壳持有 ssr:false（正确的位置）
'use client';
import dynamic from 'next/dynamic';

const Chart = dynamic(() => import('./chart-impl'), {
  ssr: false,
  loading: () => <div style={{ height: 320 }} />,   // 占位撑住布局，避免 CLS
});
export function ChartWrapper(props: ChartProps) {
  return <Chart {...props} />;
}

// app/page.tsx —— server 组件照常渲染薄壳、照常取数
import { ChartWrapper } from '@/components/chart/chart-wrapper';
export default async function Page() {
  const series = await getSeries();
  return <ChartWrapper series={series} />;
}
```

**边界与代价**：`ssr: false` 的组件首屏没有 HTML——爬虫只见 loading 占位；动态 import 默认解析默认导出，命名导出要自己接一段：`dynamic(() => import('pkg').then(mod => mod.Chart))`——否则拿到的模块对象没有 default，渲染为空且症状酷似水合不匹配，排查方向会跑偏。

**实践/追问**：`ssr: false` 与 React 19.3 的 `use(browser())` 怎么选？前者是「这段 UI 根本不在服务端渲染」（库初始化即炸），后者是「服务端挂起、客户端恢复」（首次渲染依赖浏览器环境但不炸）——对比表见 4.3。

---

## 3. server-only / client-only：防误引的编译期护栏

### 3.1 机制与报错

**结论**：在模块顶部 `import 'server-only'`（副作用导入）声明「该模块属于 server 图」；此后它被任何 client 模块图引用时**构建期直接报错**——官方口径："if you try to import the module into a Client Component, there will be a build-time error"。`client-only` 反向同理："can be used to mark modules that contain client-only logic like code that accesses the window object"。

```ts
// lib/data.ts —— import 'server-only'
import 'server-only';

export async function getData() {
  const res = await fetch('https://external-service.com/data', {
    headers: { authorization: process.env.API_KEY },
  });
  return res.json();
}
```

**机制**（为什么它防得住）：它防的是官方所称的 environment poisoning——两端共享的模块可能被 client 误引。上面这个 `getData()` 若被 client 组件 import，不报错、而是「正常执行」：`API_KEY` 在 client bundle 里被替换为空串（"If variables are not prefixed, Next.js replaces them with an empty string"），请求带着空密钥静默失败。护栏把这个静默错误提前到构建期。实现层面，Next.js 内部处理这两个包的导入（"Next.js handles server-only and client-only imports internally"），npm 包本体只是在错误环境下运行时抛错的兜底；Next.js 还为 `noUncheckedSideEffectImports` 场景自带了这两个包的类型声明。注意机制是构建期报错（Next 编译器拦截），不依赖 ESLint 规则。

**边界与代价**：

- 安装是**可选**的："In Next.js, installing server-only or client-only is optional"，但装上可以消除 lint 对「未使用依赖」的告警噪音（官方口径）；
- 它只防「import 方向」，不防「值外泄」——把密钥写进传给 client 组件的 props，护栏不会拦你，payload 里明文可见（6.3 与 React 专题 8.3 的 network boundary）；
- 粒度是模块级：一个文件只能有一个归属，需要两端共用的逻辑拆独立文件。

### 3.2 在多层目录中的使用位置

**结论**：护栏写在「模块的真实归属地」。两个通用落点：数据/外部服务层（被 client 误引 = 密钥走空串的静默故障）与浏览器 API 封装层（被 server 图误引 = SSR 阶段炸）。

```
app/
  layout.tsx  page.tsx              # server（默认，不写护栏）
components/
  chart-wrapper.tsx                 # 'use client'（进入点，见 4.2）
  use-media-query.ts                # 'use client' + import 'client-only'
lib/
  data.ts                           # import 'server-only'（fetch + 密钥）
  format.ts                         # 两端共用，不写护栏
services/
  payment-gateway.ts                # import 'server-only'（第三方 SDK + 密钥）
```

| 模块类型 | 护栏 | 理由 |
| --- | --- | --- |
| 数据访问层（db / fetch / 密钥 / server 侧 SDK） | `server-only` | 被 client 误引 = 环境污染，且错误是静默的 |
| 浏览器 API 封装（localStorage / matchMedia / 观察器） | `client-only` | 被 server 图误引会在预渲染阶段抛错或造成水合不一致 |
| 纯函数工具（格式化、纯计算） | 不写 | 两端都可能合法使用 |
| `'use server'` 模块（Server Functions） | 不写 | 它本来就该被 client 引用（作为引用），护栏语义相反 |

### 3.3 与 `'use server'` 的区别

**结论**：`server-only` 是「防误引的护栏」，`'use server'` 是「把函数变成可跨越边界的引用」——两者方向相反，写在同一个文件里属于语义混乱。

| | `'use client'` | `'use server'` | `server-only` | `client-only` |
| --- | --- | --- | --- | --- |
| 声明对象 | client 子树进入点 | async 函数（函数体首行或模块顶部导出） | 任意 server 侧模块 | 任意 client 侧模块 |
| 效果 | 该文件及其 import 全部进入 client 图 | 函数变为 Server Function 引用：随 Payload 下发、可被 client 调用（RPC 端点） | 被 client 图引用 → 构建期报错 | 被 server 图引用 → 构建期报错 |
| 移动的是什么 | **代码**（进 bundle） | **执行**（固定在服务端） | 什么都不移动，只校验归属 | 同左 |
| 典型位置 | 交互组件入口 | `app/actions.ts`、表单提交函数 | 数据层、密钥相关模块 | 浏览器 API 封装 |

**实践/追问**：Server Functions 的执行模型、渐进增强与安全边界（每个引用都是公网端点，参数 "fully client-controlled"）见 [数据获取与 Server Actions](data-fetching-and-server-actions.md) 与 React 专题第 5 章；本文只强调归属规则这一面。

---

## 4. 第三方库工程实践

### 4.1 node_modules 库只需入口包装

**结论**：库**不需要**（通常也做不到）逐文件标 `'use client'`——官方 getting-started 用 `acme-carousel` 举例：库模块没写指令，在 client 组件里直接用完全正常；要在 server 组件里用，包一层薄壳即可。

```tsx
// app/gallery.tsx —— 'use client'：入口标了，库的全部依赖自动进入 client 图
'use client';
import { useState } from 'react';
import { Carousel } from 'acme-carousel';

export default function Gallery() {
  const [isOpen, setIsOpen] = useState(false);
  return (
    <div>
      <button onClick={() => setIsOpen(true)}>View pictures</button>
      {isOpen && <Carousel />}
    </div>
  );
}
```

**机制**：进入点语义对 node_modules 一视同仁——「你 import 它的那个文件标了即可，其全部依赖自动进入 client 模块图」。RSC 时代的规范库会把指令放进发布入口（官方对库作者的口径），这类库在 server 组件里可直接用；没标的库按上面 Gallery 的方式在 client 侧消费，或走 4.2 的薄壳。

**边界与代价**：两个容易混淆的配置——`transpilePackages` 解决的是库的**编译格式**问题（非标准 ESM、含 JSX/CSS 的包），与边界无关；「库入口没标指令且其代码在 server 渲染时读 `window`」是另一个问题，解法是薄壳 + `ssr: false`（4.2~4.3），不是 transpile。

### 4.2 薄 wrapper 模式

**结论**：「入口包装」的工程化形态——一个只做 `'use client'` + 转发 props 的薄壳，把重依赖圈进 client 图的最小范围，业务侧全程只 import 这个壳。

```tsx
// components/chart/chart-wrapper.tsx —— 薄壳：唯一职责是声明边界
'use client';
import dynamic from 'next/dynamic';

const ChartImpl = dynamic(() => import('./chart-impl'), {
  ssr: false,                                        // 库初始化依赖 canvas
  loading: () => <div className="chart-skeleton" />, // 占位撑住布局
});

export function ChartWrapper(props: ChartWrapperProps) {
  return <ChartImpl {...props} />;
}

// components/chart/chart-impl.tsx —— 真正 import 重库的文件
'use client';
import { Chart } from 'heavy-chart-lib';   // 到这里才进 client 图并被加载
export default function ChartImpl({ series }: { series: Series[] }) {
  return <Chart series={series} />;
}
```

| 库类型 | 典型库 | 薄壳要点 | 首屏策略 |
| --- | --- | --- | --- |
| 图表 | echarts、recharts | `dynamic` + `ssr: false`（canvas / 容器测量依赖） | 固定高度占位防 CLS |
| 地图 | leaflet、mapbox-gl | `ssr: false` 必选（初始化读 `window`） | 静态封面图或灰块占位 |
| 富文本 | tiptap、slate | 编辑器实例在 `useEffect` 创建，渲染层与编辑层分离 | 服务端先渲染只读态 |

**边界与代价**：薄壳本身进入 client 图（很轻，可接受）；但 props 转发同样受序列化限制——不能把 server 侧的回调穿进壳里（6.2）；包装解决「代码进哪个图」，不解决「库能否参与首屏」。

### 4.3 不支持 SSR 的库：三种处理

**结论**：按「库在服务端渲染时会不会炸」分三档，能用第一档就不上第三档。

| 手段 | 适用 | 首屏表现 | 版本注记 |
| --- | --- | --- | --- |
| 默认预渲染 | 库支持 SSR（多数 UI 组件库） | 首屏有真实 HTML | App Router 默认行为，无需配置 |
| `dynamic` + `ssr: false` | 库初始化即读 `window`/`document`，server 渲染必炸 | 无首屏 HTML，浏览器加载 chunk 后挂载 | 只能写在 `'use client'` 文件内（2.3） |
| React 19.3 `use(browser())` | 首次渲染依赖浏览器环境（视口、时区）但不炸 server | server 端 suspend → 最近 Suspense 的 fallback，客户端恢复 | React 19.3（2026-09）；官方提醒 "crawlers that don't execute JavaScript see the fallback" |

```tsx
// use(browser())：处理「首屏可以晚一点」的浏览器依赖，而不是整段跳过 SSR
'use client';
import { use } from 'react';
import { browser } from 'react-dom';

function TimeZoneBadge() {
  use(browser());   // server：suspend → fallback；client：正常渲染
  return <span>{Intl.DateTimeFormat().resolvedOptions().timeZone}</span>;
}
```

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务器
    Note over S: next build 预渲染阶段：跳过 ssr:false 组件
    S->>B: HTML shell（含 loading 占位）+ 其余 RSC Payload
    B->>B: 绘制占位（固定尺寸，无 CLS）
    B->>B: 触发 dynamic import，下载 chart chunk
    Note over B: 库初始化（canvas/window 均可用）
    B->>B: 组件挂载，替换占位，可交互
```

**边界与代价**：三档的代价递增——默认档零代价；`ssr: false` 档损失首屏内容与 SEO 可见性；`use(browser())` 档对爬虫只显示 fallback。选择依据是「这段 UI 缺席首屏可不可以」，而不是「出了水合报错就上 `ssr: false`」。

### 4.4 CSS-in-JS 库的注意事项

**结论**：App Router 中 CSS-in-JS 库的支持面是「**Client Components**」——官方支持清单（styled-components、styled-jsx、ant-design、chakra-ui、@mui/material、pandacss、stylex、vanilla-extract、tamagui、tss-react 等）都限定在 client 侧使用；`emotion` 仍在 "currently working on support"。官方同时给出警告："Using CSS-in-JS with newer React features like Server Components and Streaming requires library authors to support the latest version of React, including concurrent rendering"。

**机制**：以 styled-components（6+）为例，接入三步——`compiler.styledComponents: true` 开启编译支持；建一个基于 `ServerStyleSheet` + `StyleSheetManager` 的样式 registry，用 `useServerInsertedHTML` 在内容之前注入 SSR 期间收集到的规则；在 root layout 的 children 外包上这个 client registry（官方口径："a Client Component wrapping the app with the registry during initial SSR"）。

**边界与代价**：registry 是 client 组件、包在 root layout 下方——这正是 5.1 薄壳模式的真实应用；运行时注入样式意味着样式运行时代码进 bundle。server 优先的架构下，Tailwind/CSS Modules 这类零运行时方案的摩擦显著更小，新项目选型时值得把这一点计入。

---

## 5. Context/Provider 模式

### 5.1 全局 Provider：`'use client'` 薄壳 + children 穿透

**结论**：全局 Provider 的正确形态是「client 薄壳 + children 穿透」：壳里只有 Context 与交互状态，children 是 server 组件从上往下传入的**已渲染输出**——布局的其余部分照常留在 server 图。

```tsx
// app/providers.tsx —— 薄壳：唯一职责是持有 Context 与交互状态
'use client';
import { createContext, useContext, useState } from 'react';

type ThemeContextValue = { theme: 'light' | 'dark'; toggleTheme: () => void };
const ThemeContext = createContext<ThemeContextValue | null>(null);

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme 必须在 <Providers> 内使用');
  return ctx;
}

export function Providers({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  const toggleTheme = () => setTheme(t => (t === 'light' ? 'dark' : 'light'));
  return <ThemeContext value={{ theme, toggleTheme }}>{children}</ThemeContext>;
}

// app/layout.tsx —— server 根：壳只包 children，不包 <html>
import { Providers } from './providers';

export default async function RootLayout({ children }: { children: React.ReactNode }) {
  const currentUser = await getCurrentUser();   // server 侧取数不受影响
  return (
    <html lang="zh-CN" suppressHydrationWarning>
      <body>
        <Providers>
          <Sidebar user={currentUser} />   {/* server 组件：穿过 client 壳，服务端已渲染完 */}
          {children}
        </Providers>
      </body>
    </html>
  );
}
```

**机制**：`children` 是「穿过边界的已渲染输出」——官方口径："Server Components are rendered on the server ahead of time, even when passed as props to Client Components"。壳的 state 变化只重渲染壳自己与消费 Context 的 client 子孙，children 里 server 组件的输出不会被重新渲染（它不是壳 import 的代码）。官方同时建议 "render providers as deep as possible in the tree"：壳包 `{children}` 而不是整个 `<html>`，让静态部分的 server 优化更容易生效。

**边界与代价**：server 子树在壳内部是静态快照——壳的 state 变化不能触发 server 组件重新取数（需要的话走 Server Function + 缓存失效，见 [缓存体系](caching-system.md)）；跨路由全局状态引入水合成本，能用 URL（params/searchParams）或局部 state 表达的就别放全局 Context——路由参数体系见 [App Router 与导航](app-router-and-navigation.md)。

**实践/追问**：客户端状态库（Redux/Zustand/TanStack Query）在 RSC 时代的位置与「server 取数 → props 注入 → 客户端库接管」的衔接模式，见 React 专题 [状态管理](../react/state-management.md) 与其 6.4 节——同样的「薄壳 + children」模式原样适用。

### 5.2 React 19.3：server 组件直接渲染 client 模块导出的 Context

**结论**：React 19.3（2026-09-09 GA）起，server 组件可以直接渲染从 `'use client'` 模块导入的 Context——「只读快照型」的全局值（当前用户、权限位、i18n 消息）不再需要专门写一层 Provider 壳。**创建**仍只能在 client 模块（机制与版本归属见 React 专题 4.2）。

```tsx
// user-context.tsx —— 'use client'：创建 Context
'use client';
import { createContext } from 'react';
export const UserContext = createContext<User | null>(null);

// app/layout.tsx —— server：直接渲染，无需 Provider 壳
import { UserContext } from '@/user-context';

export default async function RootLayout({ children }) {
  const user = await getCurrentUser();
  return <UserContext value={user}>{children}</UserContext>;
}
```

**边界与代价**：从 server 侧提供的 `value` 与 props 同口径——走 RSC Payload 序列化（5.3）；带 `setState` 的交互型 Context 仍然走 5.1（server 组件不能创建带回调的 value）。两个模式并存：**只读快照用 5.2，可交互状态用 5.1**。

### 5.3 Context value 的序列化限制

**结论**：判断「value 要不要过序列化关」看**值从哪来**：server 侧提供的 value（5.2 的直渲染、或 server 取数经 props 传进 5.1 的壳）要序列化；纯 client 壳内部自产自销的 value（如 5.1 里的 `theme` 状态）只活在浏览器，不受约束。

| 场景 | 是否受序列化约束 | 依据 |
| --- | --- | --- |
| 19.3 server 渲染 `<Context value={serverData}>` | ✅ 受约束（与 props 同白名单） | value 随 RSC Payload 下发 |
| server 取数经 props 传入 client 薄壳 | ✅ 受约束 | "Props passed to Client Components need to be serializable by React" |
| client 壳内部 `useState` 的 value | ❌ 不受约束 | 从未跨越服务端渲染边界 |
| value 里放回调 / 类实例 | ❌ 报错 | 函数仅 Server Function 引用可过界；类实例转普通对象 |

**实践/追问**：只读快照型 Context（权限位、feature flags）在 5.2 模式下最省事；一旦 value 需要「server 计算 + client 可变」，就拆成两个 Context——server 提供初始值（props 传入），client 壳持有可变状态。

---

## 6. Props 序列化在 Next.js 的落地

### 6.1 白名单与报错对照

**结论**：官方口径只有一句："Props passed to Client Components need to be serializable by React"；边界文档补充机制描述："Passing a function as a prop from a Server Component to a Client Component throws. An event handler like onClick cannot cross. A Server Function marked with 'use server' crosses as a reference." 完整白名单以 React 专题 4.3 为准，下表给 Next.js 工程视角的「报错对照」版：

| 你想传的 | 能否过界 | Next.js 的行为 / 报错原文 | 正确姿势 |
| --- | --- | --- | --- |
| 字符串/数字/boolean/null、数组、普通对象 | ✅ | — | — |
| `Date`/`Map`/`Set`/`BigInt`/TypedArray | ✅（React 白名单） | — | 注意时区一致性，防水合不匹配（React 专题 2.4） |
| `Promise`（server 创建） | ✅ | client 用 `use()` 接收 | 把慢取数摘出 shell（React 专题 4.3） |
| 类实例（db row、Decimal 等） | ❌ | "Only plain objects can be passed to Client Components from Server Components" | 映射成普通对象再传 |
| 内联箭头函数 / `onClick` | ❌ | "Event handlers cannot be passed to Client Component props … If you need interactivity, consider converting part of this to a Client Component." | 交互下沉（6.2 姿势 A） |
| 普通 server 函数引用 | ❌ | "Functions cannot be passed directly to Client Components unless you explicitly expose it by marking it with \"use server\"" | `'use server'` 化（姿势 B）或 children（姿势 C） |
| Server Function 引用 | ✅ | 作为引用下发，调用即 RPC | 参数与返回值同样要可序列化 |
| client 组件引用 / JSX 渲染结果 | ✅ | 渲染结果是可序列化数据 | slot 模式 |
| 未全局注册的 `Symbol` | ❌ | — | 用字符串 key |

**机制**：这些 props 会随 RSC Payload 下发——所以 props 同时是**性能项**（payload 膨胀，6.3）与**安全项**（"Props are serialized and sent to the browser"，边界文档要求 "be deliberate about what you pass to Client Components"）。

**实践/追问**：TypeScript 插件会辅助检查函数 props——官方边界文档口径：名字为 `action` 或以 `Action` 结尾的函数 props 会被放行（按惯例它们承载 Server Function 引用），其余函数 props 会被标记。

### 6.2 「server 回调传下去」的错误做法与正确姿势

**结论**：server 组件想把「逻辑」传给 client 组件时，有三条正确路径，没有第四条：

```tsx
// ❌ 错误：server 组件里定义回调传下去
export default async function Page() {
  const handleArchive = () => { /* ... */ };
  return <ArchiveButton onClick={handleArchive} />;   // 构建报错（6.1 对照表）
}

// ✅ 姿势 A：交互下沉——handler 与状态都定义在 client 组件内
// components/archive-button.tsx
'use client';
import { useState } from 'react';
import { archiveItem } from '@/app/actions';

export function ArchiveButton({ itemId }: { itemId: string }) {
  const [archived, setArchived] = useState(false);
  return (
    <button onClick={() => { setArchived(true); archiveItem(itemId); }}>
      {archived ? '已归档' : '归档'}
    </button>
  );
}

// ✅ 姿势 B：逻辑必须跑在 server（写库、调第三方）→ 'use server'
// app/actions.ts
'use server';
export async function archiveItem(id: string) {
  await db.items.update(id, { archived: true });
  revalidateTag('items', 'max'); // 缓存失效见 caching-system.md（16 起需 profile 第二参）
}

// ✅ 姿势 C：server 决定 client 里渲染什么 → children/slot，而不是 render prop
// page（server）：
<Modal>            {/* client 壳，管理开合 */}
  <CartSummary />  {/* server 组件：渲染结果作为 children 传入 */}
</Modal>
```

| 需求 | 错误姿势 | 正确姿势 |
| --- | --- | --- |
| client 交互触发 server 写库 | server 传 `onClick` | 姿势 B：Server Function 引用 |
| client 交互改变自身 UI | server 传「setState 类」回调 | 姿势 A：状态与 handler 都放 client |
| server 决定 client 内部渲染什么 | 传 `renderXxx` 函数（render prop） | 姿势 C：children/命名 prop 传渲染结果 |
| client 操作后刷新服务端缓存 | server 传 `refresh` 函数 | 姿势 B：Server Function 里调 `revalidateTag`（[缓存体系](caching-system.md)） |

**边界与代价**：姿势 B 的每个 Server Function 都是公网端点，鉴权与参数校验在函数体内显式做（React 专题 5.1/8.3）；姿势 C 传入的是「渲染好的输出」，server 子树不会因 client 状态变化而重渲染——需要按 client 状态重取数的场景，走姿势 B + 缓存失效。

### 6.3 大对象 payload 膨胀

**结论**：传给 client 组件的所有 props 都进 RSC Payload——全量列表、整篇 markdown、大配置树都会变成网络体积与水合前的解析成本。Vercel 的优化指南将「传给 client 组件的数据量」列为独立优化项（React 专题 4.3 已提）。

**实践**：

1. 只传渲染所需的最小字段集（id + 展示字段），不要把整个 ORM 返回行直接透传；
2. 大数据保持 server 侧，把「server 渲染结果」作 children 下发（姿势 C 的性能收益）；
3. 交互期才需要的数据交给客户端方案按需加载（[数据获取与 Server Actions](data-fetching-and-server-actions.md)）；
4. payload 优化与 Data Cache / Full Route Cache 是两层——缓存缩短的是服务端计算，payload 大小不变（[缓存体系](caching-system.md)）。

**边界与代价**：拆小字段有维护成本（DTO 映射）；「先整个对象传下去、以后再优化」是最常见的 payload 膨胀来源，度量手段见 8.2。

---

## 7. 环境隔离：密钥、NEXT_PUBLIC_ 与构建期快照

### 7.1 server 密钥不进 bundle 的机制

**结论**：密钥不出服务器靠两层机制叠加——**bundle boundary**（server 模块不进 client bundle，编译期生效）+ **环境变量隔离**（"only environment variables prefixed with NEXT_PUBLIC_ are included in the client bundle. If variables are not prefixed, Next.js replaces them with an empty string"）。这就是 server 组件「直连数据源与密钥」成为默认安全姿势的框架基础。

**机制**：两类失效方式都要防——(a) 密钥模块被 client 误引（3.1 的 environment poisoning，护栏 `server-only`）；(b) 密钥值被手滑放进 props/Payload（护栏拦不住，靠 review 与 React 专题 8.3 的最小暴露面纪律）。

### 7.2 NEXT_PUBLIC_ 的构建期内联

**结论**：`NEXT_PUBLIC_` 变量在**构建期**被静态替换为字面量——官方口径："In order to make the value of an environment variable accessible in the browser, Next.js can 'inline' a value, at build time, into the js bundle that is delivered to the client, replacing all references to process.env.[variable] with a hard-coded value"；并明确后果："After being built, your app will no longer respond to changes to these environment variables"。SWC（webpack 构建）与 Turbopack 都在编译期完成替换。

```ts
// 构建前源码
console.log(process.env.NEXT_PUBLIC_ANALYTICS_ID);
// 构建后的 client bundle 中（值已被写死）
console.log('UA-XXXXXXX-1');
```

**边界与代价**：进了 bundle 就不是秘密——`NEXT_PUBLIC_` 的「public」是契约：任何用户打开 DevTools 都能看到。它适合埋点 ID、公开 API 域名、feature flag 快照；不适合任何需要保密的值。构建期快照换来「产物可静态分发」，代价是每次改值都要重新构建（追问见第 9 章第 4 条）。

### 7.3 动态 key 的坑与运行期变量

**结论**：静态引用才会被内联，**动态取 key 不会被替换**——官方明确："Note that dynamic lookups will *not* be inlined"，client 端运行时拿到的是空值。

```ts
// ❌ 都不会被内联（client 端运行时为空）
const varName = 'NEXT_PUBLIC_ANALYTICS_ID';
setupAnalyticsService(process.env[varName]);
const env = process.env;
setupAnalyticsService(env.NEXT_PUBLIC_ANALYTICS_ID);

// ✅ 静态字面量引用才会被内联
setupAnalyticsService(process.env.NEXT_PUBLIC_ANALYTICS_ID);
```

**运行期变量**：server 侧需要「部署后才确定」的值时，用 `connection()` 把路由推向动态渲染后读取——官方示例 `await connection()` 后读 `process.env.MY_VALUE` 在请求时求值，"This allows you to use a singular Docker image that can be promoted through multiple environments with different values"。构建期与运行期变量的完整部署影响（单镜像多环境、`.env` 文件加载顺序、`v9.4.0` 引入 `NEXT_PUBLIC_` 的历史）见 [部署与运行时](deployment-and-runtimes.md)。

```mermaid
flowchart LR
    EV["环境变量"]
    EV -->|"NEXT_PUBLIC_* 前缀"| INL["编译期静态替换<br/>硬编码进 client bundle<br/>（构建期快照，改值需重建）"]
    EV -->|"无前缀"| SRV["仅 server 端 process.env<br/>bundle boundary 挡在编译期"]
    SRV -->|"默认：构建时求值"| ST["静态渲染/缓存可用"]
    SRV -->|"await connection() 后读取"| RT["每请求求值（动态渲染）<br/>单镜像多环境"]
```

**边界与代价**：运行期读取把路由推向动态渲染——静态化、CDN 直出与缓存优化全部让位（代价见 [缓存体系](caching-system.md)）；「能用构建期就别用运行期」是默认次序。

---

## 8. 迁移与度量

### 8.1 边界下沉（叶子优先）与 owner/parent

**结论**：官方口径就是策略本身："To reduce the size of your client JavaScript bundles, add 'use client' at the top of the files that define your interactive components instead of marking large parts of your UI as Client Components"——把边界推到叶子。判断「某组件代码属于哪侧」用 **owner/parent** 区分（边界文档口径）："Because Cart's owner is a Server Component, Cart renders on the server. Modal is only the parent, so Modal receives Cart's output to place but not its code to run"——**import 你的那个文件决定你的归属**，而不是「谁把我渲染在屏幕上」。

```mermaid
flowchart TB
    P["page（server，owner）"] -->|"import"| CART["Cart（server）"]
    P -->|"import"| MODAL["Modal（'use client'）"]
    CART -->|"渲染结果作 children 穿过边界"| MODAL
    MODAL -.->|"只拿到输出，不拿到代码"| CART
```

**实践清单（下沉五步）**：

1. `'use client'` 尽量不标在 page/layout 级文件；
2. 交互组件单独成文件——宁可多一个小文件，不把业务树整体抬进 client 图；
3. 共享组件保持文件不动，用 client wrapper 标边界——官方口径："To leave a shared component unchanged, create a Client Component wrapper that imports it and place the directive on the wrapper"；
4. 复合组件（`Menu.Item` 式静态成员）跨边界会失效："A Server Component that imports a Client Component receives a client reference instead of the function. As a result, Menu.Item is undefined, and React throws 'Element type is invalid'"——改用命名导出；
5. 每次下沉后核对 bundle 增量（8.2）。

**边界与代价**：下沉不是越碎越好——"Next.js compiles a module used by both graphs separately for each environment"，两端共用的模块编译两份；过度碎片化推高模块数与编译时间。目标是「交互代码的最小闭包」，不是「client 组件数量最少」。

### 8.2 client bundle 度量

**结论**：度量的目标是「增量归因」——每次改动后 First Load JS 的变化是否合理，而不是追求绝对数字。

| 手段 | 观察什么 | 说明 / 版本注记 |
| --- | --- | --- |
| `next build` 路由表 | 每条路由的 First Load JS | 最直接的回归信号；16 起默认 Turbopack 构建 |
| `@next/bundle-analyzer` | client/server 两侧的模块级占比 | 社区官方插件；基于构建产物统计，Turbopack 支持情况以插件文档为准（必要时 `next build --webpack` 出报告） |
| `source-map-explorer` 扫 `.next/static/chunks` | 单 chunk 内各模块占比 | 与打包器无关的通用手段 |
| DevTools Performance/Scheduler track | 水合长任务与交互延迟 | React 19.2+ 提供 track（React 专题 8.1） |
| CI 中 diff First Load JS | 回归拦截 | 把 `next build` 输出落盘做前后对比 |

**边界与代价**：First Load JS 不含懒加载 chunk（`dynamic` 拆出去的部分）——度量时把「初始」与「交互后」两组数字分开看，别被拆分掩盖了真实下载量。

### 8.3 按目录渐进迁移

**结论**：存量「client 为主」的应用按目录切片迁移，每片都可构建、可度量；迁移期间新旧形态在不同路由段并存。

**迁移清单**：

1. **先立护栏**：`npm install server-only client-only`，给数据层补齐 `import 'server-only'`——先把「哪些代码不能进 client」钉死；
2. **审计 `'use client'` 分布**：page/layout 级的 `'use client'` 逐个下沉（8.1 五步），优先处理带取数的；
3. **取数上移**：client 组件里的 `useEffect` 取数上移到 server 组件 + props/Promise（[数据获取与 Server Actions](data-fetching-and-server-actions.md)）；
4. **库统一走薄壳**：按 4.2 模式收口，重依赖不再散落在业务组件里；
5. **环境变量分类**：密钥去 `NEXT_PUBLIC_` 前缀（若有）、真公开值补前缀（7.2/7.3）；
6. **每片迁移跑 8.2 度量**：First Load JS 与水合耗时前后对比。

**边界与代价**：Pages Router 与 App Router 的渐进共存是另一条迁移线（官方 Migration 指南覆盖）；切片迁移的最大风险与 React 专题 6.2 相同——静默行为变化（缓存默认值、水合差异），每片都要用 `onRecoverableError` 上报量与实际渲染抽查验收。

---

## 9. 高频追问集

**Q1：为什么不能把 onClick 传给 client 组件？**
期望答案：server 与 client 之间是序列化边界，props 以 RSC Payload 形式下发，函数无法序列化——"An event handler like onClick cannot cross"（边界文档原文），运行时报错 "Event handlers cannot be passed to Client Component props"。三条正确路径：交互下沉到 client 组件内定义 handler；逻辑需要跑 server 就传 Server Function 引用（`'use server'`，跨界的是引用不是函数体）；需要「server 决定渲染什么」就传 children。加分点：TypeScript 插件对名为 `action`/`*Action` 的函数 props 放行，因为按惯例它们承载 Server Function 引用。

**Q2：Provider 为什么不能整体 'use client' 放在数据层？**
期望答案：`'use client'` 是进入点——标了之后该文件 import 的一切（包括取数、数据转换、状态管理逻辑）全部进 client 图：取数代码变成浏览器代码（server-only 护栏失效）、bundle 膨胀、layout 的静态优化失效。正确形态是薄壳 Provider（只含 Context 与交互状态）+ children 穿透，官方建议 "render providers as deep as possible in the tree"；只读快照型 Context 在 React 19.3 起可由 server 组件直接渲染，连壳都不用写。

**Q3：server 组件能不能 import client 组件的函数？**
期望答案：import 拿到的是 **client reference**（占位引用），把它当函数调用会失败——引用只能在 JSX 里渲染。典型陷阱是复合组件静态成员："A Server Component that imports a Client Component receives a client reference instead of the function. As a result, Menu.Item is undefined, and React throws 'Element type is invalid'"，解法是从 client 模块改用命名导出。加分点：反向（client import server 组件）同样不行——client 图不 import server 图，server 组件只能作为 children/props 穿进来。

**Q4：NEXT_PUBLIC_ 变量改了为什么不生效？**
期望答案：`NEXT_PUBLIC_` 在构建期被静态替换成字面量，"After being built, your app will no longer respond to changes to these environment variables"——改环境变量后必须重新 `next build`；CI 复用了旧 `.next` 产物或构建缓存时尤其容易踩。需要部署后才确定的值走 server 侧运行期读取（`await connection()` 后读 `process.env`），代价是路由转为动态渲染。

**Q5：client 组件也会在服务端预渲染，为什么读不到密钥？**
期望答案：预渲染确实发生在 server，但产物是进 bundle 的 client 模块编译结果——非 `NEXT_PUBLIC_` 变量在 client bundle 中被替换为空串（getting-started 原文），所以「预渲染时读得到、构建产物里没有」。这正是 environment poisoning 难以发现的原因（请求静默失败而非报错），`import 'server-only'` 把它提前到构建期报错。

**Q6：`ssr: false`、`use(browser())`、mounted state 怎么选？**
期望答案：按「缺席首屏的容忍度」分层——库初始化即炸（读 `window`）用 `dynamic` + `ssr: false`（只能写在 client 组件内）；首次渲染依赖浏览器环境但 server 不炸，用 React 19.3 的 `use(browser())`（server 挂起 → Suspense fallback → 客户端恢复，爬虫只见 fallback）；简单防闪烁场景 mounted state 仍可用，但属于手写版 `use(browser())`。三档代价递增，能用默认预渲染就不下沉。

**Q7：为什么 node_modules 里的库不用标 'use client'？**
期望答案：进入点语义对依赖图一视同仁——你 import 库的那个 client 文件就是边界，库的全部依赖自动进 client 图。规范库由作者把指令放进发布入口（官方对库作者的口径），server 组件可直接用；没标的库在 server 组件里用时要包 `'use client'` 薄壳。加分点：`transpilePackages` 解决编译格式问题，与边界无关。

**Q8：传给 client 组件的 props 用户能看到吗？**
期望答案：能——"Props are serialized and sent to the browser"（边界文档），RSC Payload 在网络与 DevTools 里明文可见，密钥或敏感字段一旦进 props 等于公开。纪律：最小暴露面（只传渲染所需字段）+ 敏感值留在 server 侧消费；React 提供实验性 taint API（`experimental_taintUniqueValue` 等）在框架层阻止敏感值流向 client（React 专题 8.3）。

---

## 10. 参考资料

**Next.js 官方文档与公告**

- Support Policy（16.x Active LTS，2025-10-21 发布；15.x Maintenance LTS 延长至 2027-01-31）： <https://nextjs.org/support-policy>
- Next.js 16 发布公告（2025-10-21；Turbopack 默认、Cache Components、React 19.2 特性）： <https://nextjs.org/blog/next-16>
- Server and Client Components（默认 server、RSC Payload、environment poisoning、provider 建议）： <https://nextjs.org/docs/app/getting-started/server-and-client-components>
- The Server and Client Boundary（模块图、owner/parent、复合组件陷阱）： <https://nextjs.org/docs/app/guides/server-and-client-boundary>
- Lazy loading（`next/dynamic` 与 `ssr: false` 语义）： <https://nextjs.org/docs/app/guides/lazy-loading>
- Environment Variables（构建期内联、动态 key、运行期读取）： <https://nextjs.org/docs/app/guides/environment-variables>
- CSS-in-JS（支持清单、styled-components registry）： <https://nextjs.org/docs/app/guides/css-in-js>
- 组件 API：[next/image](https://nextjs.org/docs/app/api-reference/components/image)（16 起 `priority` → `preload`）、[next/script](https://nextjs.org/docs/app/api-reference/components/script)（`beforeInteractive` 放 root layout）、[next/link](https://nextjs.org/docs/app/api-reference/components/link)（prefetch 默认值）
- 报错参考：[Event handlers cannot be passed to Client Component props](https://nextjs.org/docs/messages/event-handlers-cannot-be-passed-to-client-component-props)、[Functions cannot be passed directly to Client Components](https://nextjs.org/docs/messages/functions-cannot-be-passed-directly-to-client-components)
- Data Security（props 下发的安全口径）： <https://nextjs.org/docs/app/guides/data-security>

**React 官方文档**

- `'use client'`（可序列化类型清单）： <https://react.dev/reference/rsc/use-client>
- `'use server'`（Server Functions）： <https://react.dev/reference/rsc/use-server>
- React 19.3 发布公告（2026-09-09；server 组件直接渲染 `<Context>`、`use(browser())`）： <https://react.dev/blog/2026/09/09/react-19-3>

**npm 包**

- [server-only](https://www.npmjs.com/package/server-only) / [client-only](https://www.npmjs.com/package/client-only)（Next.js 内部处理导入，安装可选）

**兄弟专题**：[Next.js 常见面试题总结](summary.md)、[App Router 与导航](app-router-and-navigation.md)、[数据获取与 Server Actions](data-fetching-and-server-actions.md)、[缓存体系](caching-system.md)、[部署与运行时](deployment-and-runtimes.md)、[SSR 与 Server Components 深度解析](../react/ssr-and-server-components.md)

---

## 附：一页速记

**边界形态**

1. 默认 server（"layouts and pages are Server Components"）；`'use client'` 是进入点——该文件 import 的一切进 client 图。
2. client 组件两端都执行：server 预渲染 + 浏览器水合；「client」指代码归属与可交互性。
3. 数据跨界走可序列化 props / Server Function 引用；代码引用单向：server 图 import client 得到引用，client 图不能 import server 图；server 组件作 children 穿进来。
4. root layout 保持 server；Provider 用薄壳 + children，官方建议 "render providers as deep as possible"。
5. 内置组件（next/image、next/script、next/link）自带进入点，server 组件可直接用；函数类 props 一律要求所在文件是 client。
6. `next/dynamic` = React.lazy + Suspense；`ssr: false` 只能写在 client 组件内。

**护栏与库**

7. `import 'server-only'`：被 client 图引用 → 构建期报错；`client-only` 反向；安装可选、Next 内部处理。
8. 四件套辨析：`'use client'` 移动代码、`'use server'` 固定执行、`server-only`/`client-only` 只校验归属。
9. node_modules 库只需入口包装；重依赖用「`'use client'` 薄壳 + dynamic」收口；默认预渲染 / `ssr: false` / `use(browser())` 按代价递增选。
10. CSS-in-JS 支持面是 Client Components（styled-components 需 `compiler.styledComponents` + registry；emotion 未支持）。

**Provider 与 props**

11. 只读快照 Context：React 19.3 起 server 组件直接渲染 client 模块导出的 `<Context>`；可交互 Context 走薄壳。
12. value 是否受序列化约束看值从哪来：server 提供的受约束，client 壳内部状态不受。
13. server 回调三条正确路径：交互下沉、Server Function 引用、children/slot；报错原文两件套（event handlers / functions cannot be passed）。
14. props 全部进 Payload：最小字段集 + 大数据留 server 侧；payload 与缓存是两层。

**环境与迁移**

15. 密钥隔离 = bundle boundary + 无前缀变量替换为空串；`server-only` 把静默污染提前到构建期报错。
16. `NEXT_PUBLIC_` 是构建期快照（静态替换、改值需重建、不是秘密）；动态 key 不内联；运行期读取用 `await connection()`（代价：动态渲染）。
17. 边界下沉到叶子；owner 决定代码归属；复合组件跨边界改命名导出；两端共用模块编译两份，不是越碎越好。
18. 度量：`next build` First Load JS 回归 + bundle analyzer + 水合 track；迁移按目录切片、护栏先行、每片度量。

**一句话**

> Server/Client 边界的工程功夫不在「记住哪些不能用」，而在三条落地纪律：边界下沉到交互叶子、护栏（server-only/薄壳）先把代码归属钉死、`NEXT_PUBLIC_` 当构建期快照用——剩下的报错，只是边界画错了位置的提示。
