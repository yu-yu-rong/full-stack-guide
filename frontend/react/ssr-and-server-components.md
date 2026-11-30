# SSR 与 Server Components 深度解析

> 一句话概括：SSR 解决的是「HTML 早点到」——但组件代码仍要全量进 bundle、水合时全量再跑一遍；Server Components 解决的是「哪些代码根本不必进 bundle」——server 组件只在服务端执行，以序列化的 RSC Payload 下发，不下载、不水合。两者是正交问题，且可以组合：App Router 里每个路由都是「RSC 渲染 + Streaming SSR 输出 + client 组件水合」的组合体。

预计阅读时间：大约 60 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 React 19.3（2026-09-09 GA，最新稳定版）为基线，版本归属单独标注：流式 SSR 与 `renderToPipeableStream`、选择性水合（React 18，2022-03；npm 发布 2022-03-08、官方博客 2022-03-29）；RSC 与 Server Actions 正式支持（React 19，2024-12）；水合错误信息改进（19.0）；Partial Pre-rendering 的 `prerender`/`resume` API（19.2）；RSC 中直接渲染 `<Context>`（19.3）。Next.js 缓存语义以 Next 15+ 为准。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、2.3、4.1、7.1、9 | 六种渲染形态长什么样、水合是什么、`'use client'` 怎么标、SSR 与 RSC 的一句话区别 |
| 中级（1~3 年） | 全部，重点 2.2、2.4、3、4.3~4.4、5.1 | 流式渲染时序、水合不匹配排查、RSC Payload、序列化白名单、Server Functions 执行模型 |
| 高级（3 年+） | 2.4、3.2、4.4、6.2~6.3、8、9 | 水合失败的降级路径、Next 15+ 缓存语义演进、network boundary、RSC 反序列化漏洞教训 |
| 选型/架构 | 1.1~1.3、5.4、6.4、7.2、8 | 形态选型矩阵、Server Functions 与 REST/GraphQL 分工、客户端状态库在 RSC 时代的位置、迁移与安全策略 |

目录：

1. 渲染形态全景：CSR、SSR、SSG、ISR、Streaming SSR、Partial Pre-rendering
2. SSR 机制：从 `renderToString` 到流式渲染
3. 选择性水合与优先级
4. RSC 心智模型：React 运行在两台计算机上
5. Server Functions（`'use server'`）：服务端 RPC
6. RSC 时代的数据流与缓存
7. SSR vs RSC：必考对比
8. 工程实践与安全边界
9. 高频面试追问集
10. 参考资料

---

## 1. 渲染形态全景：CSR、SSR、SSG、ISR、Streaming SSR、Partial Pre-rendering

### 1.1 六种形态对照表

**结论**：这六种形态回答的是同一个问题——「HTML 在什么时候、由谁生成」。差别只在生成时机（构建时 / 每次请求 / 分块流式 / 预渲染 + 按需填充）与生成位置（CDN / 应用服务器），由此派生出首屏、SEO、服务器成本、动态性四个维度的差异。

| 形态 | HTML 何时生成 | 首屏 | SEO | 服务器成本 | 动态性 | 典型场景 |
| --- | --- | --- | --- | --- | --- | --- |
| CSR | 浏览器下载并执行 JS 后 | 慢（等 bundle） | 弱（需额外方案） | 极低（纯静态托管） | 最高 | 重交互后台、内网工具 |
| SSG | 构建时一次 | 快（CDN 直出） | 强 | 极低 | 内容静态，交互靠水合 | 博客、文档、营销页 |
| SSR | 每次请求时 | 中（TTFB 受取数拖累） | 强 | 高（每请求计算） | 完全动态 | 个性化首页、搜索结果页 |
| ISR | 构建时 + 后台按周期再生 | 快 | 强 | 低~中 | 准动态（有滞后窗口） | 电商列表、内容站 |
| Streaming SSR | 请求时先发 shell，其余流式补齐 | 快（shell 先到） | 强 | 中 | 完全动态 | 取数速度参差不齐的内容页 |
| Partial Pre-rendering | 静态壳预渲染直出，动态「洞」按需填充 | 最快 | 强 | 低~中 | 完全动态 | 静态骨架 + 个性化区块（登录态头部、推荐位） |

**边界与代价**：没有「全面最优」的形态——SSG 的快是拿动态性换的，SSR 的动态是拿服务器成本换的，Streaming SSR 的快是拿 payload 体积换的。选型时先回答「这段 UI 的内容在什么时刻确定」，再从表里对号入座，比背指标更可靠。

### 1.2 核心指标与形态的关联

**结论**：TTFB、FCP、INP 三个指标分别对应三层机制——网络与服务器（TTFB）、绘制（FCP）、水合与主线程（INP）。不同形态优化的层次不同，混为一谈是常见错误。

| 指标 | 含义 | 主要受什么影响 | 哪些形态/机制改善它 |
| --- | --- | --- | --- |
| TTFB | 首字节到达时间 | 服务器渲染耗时、网络往返 | SSG/ISR/PPR 最直接（CDN 直出）；Streaming SSR 先发 shell 也改善感知 |
| FCP | 首次内容绘制 | HTML 是否早到、内容是否完整 | Streaming SSR 让 shell 立即绘制，慢取数部分先出 fallback |
| INP | 交互到下一次绘制的延迟（2024-03 起取代 FID 成为 Core Web Vital） | 水合是否完成、bundle 体积、主线程长任务 | 与「形态」关系最小、与「bundle 体积」关系最大；选择性水合（第 3 章）与 RSC 的减包（第 4 章）才是对症药 |

**边界与代价**：SSR 的固有缺口是「FCP 与可交互之间的空窗」——HTML 早到了，但 JS 还要下载、解析、水合，期间点击无响应。RSC 缩小的是 bundle（减少要下载和水合的代码），选择性水合缩短的是水合完成时间，PPR 缩短的是 TTFB——三者治的是不同的病。

**追问：SSR 不是比 CSR 慢吗（多了服务器渲染）？** 看 TTFB/FCP：SSR 首屏更快、SEO 更好；看可交互时间：SSR 要等 bundle + 水合，纯 CSR 在小应用上可能反而先可交互。所以答案是「哪个指标重要」决定形态，而不是「SSR 一定更好」。

### 1.3 演进主线：每一步都在补上一步的缺口

| 演进步骤（版本归属） | 解决的缺口 |
| --- | --- |
| SSR / SSG（CSR 时代之后，框架层普及） | CSR 首屏慢、SEO 弱 |
| Streaming SSR + 选择性水合（React 18，2022-03） | SSR 必须等全部取数完成才能发 HTML；水合全有或全无 |
| RSC + Server Actions（React 19，2024-12 正式支持） | SSR/CSR 的组件代码全量进 bundle；取数必须离 UI 一跳 |
| Partial Pre-rendering（React 19.2 引入的面向框架集成的 `prerender`/`resume` API，2025-10；官方未标 experimental，框架侧由 Next.js cacheComponents 落地） | 「静态壳也要每次请求在服务器计算」的成本 |

**一句话**：渲染形态的演进史，就是「把 HTML 早点送出去」和「把 JS 少送一点」两条主线交替推进的历史；RSC 是第二条主线上的决定性一步。

---

## 2. SSR 机制：从 `renderToString` 到流式渲染

### 2.1 `renderToString` 的同步局限

**结论**：`renderToString` 把整棵 React 树同步渲染成一个 HTML 字符串后才返回——不支持流式、不支持等待数据。它已被官方归入 Legacy Server APIs（「environments that don't support streams」专用）。

```jsx
// server.js —— renderToString：整棵树渲染完才拿到字符串
import { renderToString } from 'react-dom/server';

const html = renderToString(<App />);
res.send(html);   // App 里任何一个慢取数都会拖住这一行
```

**机制**（react.dev 原文口径）：

- "`renderToString` does not support streaming or waiting for data"——返回值是一个字符串，天然没有「边渲染边发」的能力；
- "`renderToString` has limited Suspense support. If a component suspends, `renderToString` immediately sends its fallback as HTML"——Suspense 边界不会等数据，立刻输出 fallback，真实内容要等客户端代码加载后才补上，等于把成本推回浏览器。

**边界与代价**：慢取数直接劣化 TTFB；Suspense 在它手里形同虚设。实践上只有两类场景还有理由用它：不支持流的极简环境，以及把 React 当纯字符串模板做静态页生成（即便如此，静态预渲染官方也推荐 `react-dom/static` 的 `prerenderToNodeStream`/`prerender`）。

### 2.2 `renderToPipeableStream`：流式输出与 shell 先行

**结论**：React 18（2022-03）引入流式渲染：Node.js Streams 环境用 `renderToPipeableStream`，Web Streams 环境（Deno、现代 edge runtime、浏览器）用 `renderToReadableStream`。HTML 按块流出：**shell（不需要等待任何数据就能确定的部分）先发**，各 Suspense 边界内的内容在服务端就绪后由 React 自动注入补齐——补 HTML 这一步不依赖客户端 JS。

```jsx
// server.js
import { renderToPipeableStream } from 'react-dom/server';

const { pipe } = renderToPipeableStream(<App />, {
  onShellReady() {
    res.setHeader('Content-Type', 'text/html');
    pipe(res);            // shell 就绪，立刻开始流出
  },
  onShellError(error) {   // shell 本身出错：还有机会整页降级
    res.statusCode = 500;
    res.send('<h1>服务暂不可用</h1>');
  },
  onError(error) {        // Suspense 边界内出错：不影响已发出的 shell
    console.error(error);
  },
});
```

```jsx
// App.jsx：Suspense 边界把慢取数圈在流的后半段
export default function App() {
  return (
    <Layout>
      <Article />                          {/* 快，进 shell */}
      <Suspense fallback={<ReviewsSkeleton />}>
        <Reviews />                        {/* 慢，随流补齐 */}
      </Suspense>
    </Layout>
  );
}
```

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as Node 服务器
    Note over S: shell 渲染完成（不含慢取数）
    S->>B: HTML shell + Reviews 的 fallback
    Note over B: 立即绘制导航与骨架，FCP 提前
    Note over S: Reviews 数据就绪，继续渲染该边界
    S->>B: 流内补齐：HTML 片段 + 内联替换脚本
    Note over B: 服务端注入的脚本把骨架换成真实内容
    S->>B: 剩余资源（client JS chunk）
    Note over B: hydrateRoot 水合，整页可交互
```

**机制**：Suspense 边界是流式的调度单元。渲染过程中组件 suspend 不再阻塞整棵树，React 先产出边界外的内容，边界内就绪后再以「HTML 片段 + 内联脚本」的形式流入，脚本负责把占位 DOM 换成真实内容。Fiber 层面这是「可中断渲染 + 多个输出队列」的组合，机制见 [Fiber 架构](fiber-architecture.md)。

**边界与代价**：

- 流一旦发出，响应头与已发 HTML 不可撤回——只有 shell 渲染失败（`onShellError`）还有机会整页 500，边界内错误只能注入错误 UI 或走 Error Boundary；
- shell 划分不当（把慢取数写进了 shell 的必经路径）会退化为「伪流式」，TTFB 依旧被拖住；
- 每个流式补齐都伴随占位 DOM 与一段内联脚本，payload 比整页输出略大。

**实践/追问**：Suspense 边界的粒度就是「用户先看到什么」的产品决策——按页面区块（正文 vs 评论）切，不按组件技术属性切。

### 2.3 `hydrateRoot` 与水合过程

**结论**：水合（hydration）不是「重新渲染」，而是 React 在服务端产出的 DOM 上「认领」已有节点：逐节点比对两端输出、绑定事件、接入 state。

| 维度 | `createRoot().render()` | `hydrateRoot()` |
| --- | --- | --- |
| 初始 DOM | 清空容器、从零构建 | 复用服务端已有的 DOM，只补事件与状态 |
| 前提 | 无 | 服务端用同一棵组件树经 ReactDOMServer 渲染过 |
| 两端不一致时 | 无此概念 | 报 hydration mismatch（见 2.4） |

**机制**（四步）：

1. 浏览器先展示服务端 HTML（非交互预览）；
2. 下载并执行 bundle；
3. `hydrateRoot(container, <App />)` 按 Fiber 树逐节点比对服务端 DOM 与客户端首次渲染结果（水合过程贯穿 reconciler 的工作循环，见 [Fiber 架构](fiber-architecture.md)）；
4. 一致 → 绑定事件监听、接入 state；不一致 → 进入不匹配处理。

```jsx
// client.js
import { hydrateRoot } from 'react-dom/client';
hydrateRoot(document.getElementById('root'), <App />);
```

**边界与代价**：

- 水合前事件全部无效——这是 1.2 中「FCP 与可交互之间的空窗」的直接原因；
- 水合是一次同步遍历长任务，树越大越久（INP 恶化）；
- 不要在水合前手动修改 React 渲染的 DOM（服务端产出的节点上私加属性会引发不一致或被覆盖）；
- react.dev 同时提醒：React 能从某些水合错误中自动恢复，「但必须像 bug 一样去修」——最好情况是性能损失，最坏情况事件绑到了错误的元素上。

### 2.4 水合不匹配：成因清单与排查

**结论**：hydration mismatch = 同一棵组件树在服务端与客户端渲染出了不同输出。React 19.0 改进了错误信息：把原来多条无上下文的报错合并为**一条带 diff 的错误**（React 19 博客原文："We now log a single message with a diff of the mismatch"），并明确后果——"this tree will be regenerated on the client"（整棵树丢弃、客户端重渲染）。

| 成因 | 典型例子 | 修复方向 |
| --- | --- | --- |
| 浏览器扩展改 DOM | 翻译、广告拦截、暗色模式插件注入节点 | React 19 起 `<head>`/`<body>` 中的意外标签会被跳过；本地排查用无痕窗口复现 |
| 日期/时间/随机数 | `new Date()`、`Math.random()`、时区相关格式化 | 服务端把时间戳/随机种子作为 prop 下发，两端渲染同一值 |
| 浏览器-only API 参与渲染 | `window.innerWidth`、`matchMedia`、`localStorage` | 两段式渲染（首屏渲染与 server 一致的占位）或 React 19.3 的 `use(browser())`（见下） |
| 条件渲染依赖运行环境 | `typeof window !== 'undefined' ? <A/> : <B/>` | 官方文档明确列为常见成因；两端走同一分支 |
| 非法 HTML 嵌套 | `<table>` 直接放 `<div>`、`<p>` 套 `<p>` | 浏览器解析时会静默纠正 DOM，两端基线从此不同；修嵌套本身 |
| 取数结果不一致 | 服务端与客户端各自 fetch 到不同数据 | 数据只在服务端取、经 props 下发（也是 RSC 的默认姿势） |

**排查步骤**（实践）：

1. 读 React 19 的单条错误与 `+`/`-` diff，定位不匹配节点；
2. 无痕窗口/禁用扩展复现，先排除浏览器扩展；
3. 检查该节点是否触碰 `window`/`document`/`Math.random()`/`Date`；
4. 检查条件渲染的分支条件在两端是否同值；
5. 逃生舱 `suppressHydrationWarning`：只对浅层文本/属性生效、不做修复，仅用于第三方注入类场景，禁止当常规手段。

**19.3 的官方解法**：浏览器-only 组件不再需要手写 `mounted` state——`use(browser())` 在服务端渲染时挂起（走最近 Suspense 的 fallback）、客户端恢复渲染，等于把「这段只在浏览器渲染」表达成了 Suspense 语义：

```jsx
import { use } from 'react';
import { browser } from 'react-dom';

function TimeZone() {
  use(browser());                        // server：suspend → fallback；client：正常渲染
  return <p>{Intl.DateTimeFormat().resolvedOptions().timeZone}</p>;
}
```

---

## 3. 选择性水合与优先级

### 3.1 为什么需要选择性水合

**结论**：React 18 之前水合是全有或全无——bundle 到齐前整棵树不可交互，到齐后一次性同步水合。React 18（2022-03）把流式 SSR 与水合打通：**水合以 Suspense 边界为单位进行，可以只水合「已就绪的部分」，并与用户交互对齐优先级**。

**机制**（概述，React 18 的 stream + selective hydration）：

- 内容按 Suspense 边界分块到达（2.2 的流式输出）；
- 对已就绪的边界，React 可以先行水合，不必等整棵树的数据/代码就绪；
- **交互优先**：用户点击了尚未水合的区域时，React 把该边界的水合提到最高优先级、同步完成，然后立即派发该次交互——点击不会因为「还没水合完」而丢失。

**边界与代价**：选择性水合缓解的是「水合完成时间」与「水合期间丢交互」，不减少要下载的 JS 总量——bundle 体积问题要靠 RSC（第 4 章）解决；两者经常被混为一谈，注意区分。

### 3.2 `onRecoverableError` 与降级路径

**结论**：`hydrateRoot` 的 `onRecoverableError` 回调接收「React 自动恢复」的错误——最典型的就是水合不匹配后整树回退客户端渲染。它是生产环境感知「用户实际拿到的是降级体验」的钩子。

**机制**：`hydrateRoot` 的 options 包含 `onCaughtError`、`onUncaughtError`、`onRecoverableError`（回调入参为 `error` + 含 `componentStack` 的 `errorInfo`；部分恢复错误带 `error.cause` 原始异常）。

| 失败情形 | React 行为 | 感知途径 |
| --- | --- | --- |
| 水合不匹配 | 丢弃服务端 DOM，客户端重渲染（dev 下报带 diff 的单条错误） | dev 控制台；生产接 `onRecoverableError` 上报 |
| 水合过程中抛错 | 回退到客户端渲染 | `onRecoverableError` |
| shell 渲染失败 | `onShellError`：整页 500 | 服务端日志 |
| Suspense 边界内失败 | 流式注入错误 UI / Error Boundary | 局部降级，不拖垮整页 |

**实践/追问**：`onRecoverableError` 的上报量是「服务端 HTML 质量的仪表盘」——放量往往意味着新代码引入了不匹配（新加了 `Math.random()`、日期格式化、或某组件开始读 `window`）。

---

## 4. RSC 心智模型：React 运行在两台计算机上

### 4.1 两种组件与编译期切分

**结论**：RSC（React Server Components，React 19 起正式稳定）的第一性原理：组件树不再必须活在一台机器上。Server Component 在服务端渲染、代码不进浏览器 bundle；Client Component 在**两端都执行**——这是理解后面一切规则的地基。

Next.js 边界文档的官方表格：

| | On the server | In the browser |
| --- | --- | --- |
| Server Component | Yes | No |
| Client Component | Yes | Yes |

**关键推论**：`'use client'` 这个名字有误导性——client 组件**照样要经历一次 server 渲染**（这正是 RSC 与 SSR 能组合的前提）；「client」指的是它的代码会进浏览器 bundle、可以在浏览器水合后交互。同理，Next.js App Router 中默认一切都是 Server Component，`'use client'` 是唯一需要显式写的声明。

### 4.2 Server Component 的能力与限制

| 维度 | Server Component | Client Component |
| --- | --- | --- |
| `useState`/`useReducer`/`useEffect`/refs | ❌（官方口径：不能使用 "interactive APIs like `useState`"） | ✅ |
| 浏览器 API（`window`/`localStorage`） | ❌（根本不在浏览器运行） | ✅ |
| async/await 直接取数 | ✅（渲染中 `await`，React 挂起、就绪后续跑） | ❌（客户端不支持 async 组件；用 `use()`/`useEffect`） |
| 直连数据库、文件系统、使用密钥 | ✅（代码不进 bundle，密钥不出服务器） | ❌（代码进 bundle，写进去的一切用户都看得到） |
| 作为 children/props 穿越 `'use client'` 边界 | ✅（4.4） | — |
| Context | 不能创建；19.3 起可直接渲染 `'use client'` 模块导出的 `<Context>` | ✅ |

**19.3 的 `<Context>` 直接渲染**（React 19.3，2026-09）：此前 server 组件要把值传进 Context，必须在 client 模块里包一层 `Provider` 组件；19.3 起可以直接渲染从 `'use client'` 模块导入的 Context（注意：**创建**仍只能在 client 模块）：

```jsx
// user-context.js —— 'use client'
'use client';
import { createContext } from 'react';
export const UserContext = createContext(null);

// layout.js —— Server Component
import { UserContext } from './user-context';
export async function Layout({ children }) {
  const currentUser = await getCurrentUser();
  return (
    <UserContext value={currentUser}>
      {children}
    </UserContext>
  );
}
```

**边界与代价**：async 组件的 `await` 会让 React 在该处挂起——放在 shell 必经路径上会拖住 TTFB，该配 Suspense 就配 Suspense（规则与 2.2 一致）。

### 4.3 序列化规则与 RSC Payload

**结论**：server 组件与 client 组件之间隔着一个网络边界，跨越它的 props 必须可序列化。服务端渲染 Server Component 树的产物不是 HTML，而是 **RSC Payload**——Next.js 官方定义：「a compact, serialized representation of the rendered React Server Components tree」，内容为三部分：

1. Server Components 的渲染结果；
2. Client Components 的占位与对应 JS 文件的引用；
3. Server Component 传给 Client Component 的 props。

首次访问时，Next.js 用 Payload + client 组件 JS 预渲染出 HTML（所以首屏仍是 HTML，SEO 不受影响）；后续导航则直接以 Payload 更新 DOM，不再有整页 HTML。

**可序列化白名单**（react.dev `use-client` 的 serializable types 清单；Server Function 返回值同口径）：

| 可跨越边界 | 不可跨越边界 |
| --- | --- |
| 字符串/数字/boolean/null、数组与普通对象 | 函数（除非是 Server Function 引用） |
| `BigInt` | 类实例（`new Foo()` 出来的对象） |
| `Promise`（可在服务端创建、客户端 `use()` 接收——「把慢取数摘出 shell」的官方姿势） | 未全局注册的 `Symbol` |
| `Map`、`Set`、`Date`、TypedArray/ArrayBuffer | JSX/React 元素作为 Server Function 的参数（返回 JSX 是允许的，那是 Payload 本身） |
| client 组件引用、Server Function 引用 | 「任意对象 + 其方法」当远程对象用——没有这种机制 |

**边界与代价**：Payload 不是免费的——把整页大对象（全量 markdown、万条列表）当 props 下发会让 Payload 膨胀，Vercel 的优化指南将其列为独立优化项；给 client 组件传 Promise 的本质是「让取数绕过 shell、随流到达」，不是省掉取数本身。

**追问：既然产物是 Payload，HTML 从哪来？** 两者都在：server 渲染出 Payload 之后，框架再用 Payload + client 组件的 JS 在服务端预渲染 HTML；两条流（HTML + Payload）一起下发，分别服务首屏展示与树调和。

### 4.4 `'use client'` 是进入点，不是文件属性

**结论**：`'use client'` 标记的是**模块图切分的进入点**：该文件成为 client 子树的根，它 import 的一切（连同全部子孙）都进入 client 模块图；反之，client 组件不能 import server 组件——但 server 组件可以作为 `children`/props 从上面「穿进来」。

**机制**（Next.js 边界文档口径："Each component's module belongs to the server module graph, the client module graph, or both"；server 图不 import client 图，而是通过 Payload 把 client 引用与序列化 props 递给 client 图）：

```mermaid
flowchart TB
    subgraph SG["Server 模块图"]
      P["Page（Server）"]
      F["marked / sanitize-html<br/>只存在于 server 图，0 字节进 bundle"]
    end
    subgraph CG["Client 模块图（Gallery 是进入点，其后全是 client）"]
      G["Gallery（'use client'）"]
      C1["Carousel（client）"]
      C2["Thumb（client）"]
    end
    P -->|"children/props 穿过边界"| G
    G --> C1 --> C2
    P -.->|"RSC Payload：引用 + 可序列化 props"| G
```

```jsx
// page.jsx —— Server Component
import Gallery from './Gallery';      // 'use client' 进入点
import Caption from './Caption';      // Server Component

export default function Page() {
  return (
    <Gallery>
      <Caption text="..." />          {/* server 组件作为 children 穿过 client 边界 */}
    </Gallery>
  );
}
```

三个高频误区：

| 误区 | 真相 |
| --- | --- |
| 「一个文件标了 `'use client'`，整个应用都变 client」 | 只有以该文件为根的子树进入 client 图；父级 server 树不受影响 |
| 「client 组件里不能有 server 组件」 | 不能 **import**，但可以作为 children/props **传入**——server 组件在服务端就渲染完毕，client 收到的是渲染结果 |
| 「Server Component 要标 `'use server'`」 | 官方明确：**不存在 Server Components 的指令**，`'use server'` 是给 Server Functions 用的（React 19 博客原文："A common misunderstanding is that Server Components are denoted by `"use server"`"） |

模块图切分与 ESM 的静态结构直接相关（bundler 才能在编译期确定两边各包含哪些模块），背景见 [模块系统：CommonJS 与 ESM](../javascript/modules-commonjs-and-esm.md)。

---

## 5. Server Functions（`'use server'`）：服务端 RPC

### 5.1 本质：服务端端点

**结论**：`'use server'` 把一个 async 函数声明为可从客户端调用的服务端端点：框架自动生成函数引用并随 Payload 下发，客户端调用即发起网络请求——参数序列化上传，返回值序列化下发（react.dev 原文："any arguments passed will need to be serializable"；返回值白名单与 serializable props 相同）。

```jsx
// actions.js —— 模块级 'use server'：所有导出都是 Server Functions
'use server';

export async function updateName(name) {
  await db.users.update(name);   // 直连数据库，密钥不出服务器
  revalidatePath('/profile');    // Next.js 提供的缓存失效（见 6.3）
}
```

```jsx
// profile.jsx —— client 组件里像普通函数一样调用
'use client';
import { updateName } from './actions';

export function NameEditor() {
  return <button onClick={() => updateName('Ada')}>改名</button>;
}
```

**机制**：

- `'use server'` 可以放在 **async 函数体第一行**（单函数）或**模块顶部**（全文件导出；要从 client 代码 import 则必须用模块级形式）；
- 只能用于 async 函数（底层是网络调用）；只能写在 server 侧文件；
- 参数限制：不能传 JSX/React 元素、函数、类实例；返回值走 4.3 的白名单；
- 版本归属与术语：Server Actions 随 React 19（2024-12）转正；react.dev 现行文档多称 **Server Functions**，功能相同，Next.js 文档沿用 Server Actions 的叫法。

**边界/代价**：每个 Server Function 都是一个公网可达的 HTTP 端点。react.dev 的安全口径非常直白："Arguments to Server Functions are fully client-controlled"——必须像写 public API 一样做鉴权与校验（8.3 展开）。

### 5.2 渐进增强

**结论**：`<form action={serverFn}>` 在 JS 尚未加载时也能工作——浏览器原生表单提交直达服务端端点，服务端处理提交并返回结果。这是 Server Functions 与传统 AJAX 提交的本质区别：交互的最小闭环不依赖 bundle。

```jsx
// 服务端组件中的表单：无 JS 也可提交
import { createPost } from './actions';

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

**边界与代价**：依赖渐进增强的路径不能假设客户端状态存在（pending 态、乐观更新都是 JS 加载后的增强）；`useFormStatus`/`useActionState` 等在 JS 就绪前后的行为不同——「无 JS 能用，有 JS 更顺滑」是设计目标而不是两套代码。

### 5.3 与客户端 Actions 的配合

Server Function 负责「在服务端执行」，客户端 Actions 体系负责把这次执行的**过程状态**表达出来：`useActionState` 包装 Action 拿到返回值与 pending 态，`useOptimistic` 做乐观更新，`useFormStatus` 读父表单状态。React 19 Actions（async transitions）的完整机制、优先级与并发行为见 [React 19 与并发特性](react19-and-concurrency.md)，本文不重复展开。

### 5.4 与 REST/GraphQL 的分工

| 维度 | Server Functions | REST / GraphQL |
| --- | --- | --- |
| 消费方 | 只有自家 React 树（引用随 Payload 下发，不可外发） | 任意客户端、三方、开放生态 |
| 契约 | TypeScript 端到端，无独立 schema 层 | OpenAPI / GraphQL schema，可驱动多端生成 |
| 版本化演进 | 与组件树同仓库同部署，通常无版本协商 | 需要版本化与向后兼容纪律 |
| 缓存语义 | 与 RSC 缓存体系耦合（`use cache`/`revalidateTag`） | HTTP 缓存语义原生 |
| 适合 | 产品内「组件 → 服务端」的粘合层 | 对外 API、多端消费、需要网关治理的场景 |

**结论**：不是取代关系。Server Functions 替代的是「自家 UI 专用的 BFF 端点」，对外 API 依然走 REST/GraphQL；真实系统里两者并存，判断标准就一条——**这个端点有没有第二个消费方**。

---

## 6. RSC 时代的数据流与缓存

### 6.1 fetch memoization：请求内去重

**结论**：同一次服务端渲染内，相同 URL + options 的 `fetch` 会被 React 去重（memoization），解决 layout/page/兄弟组件重复请求同一接口的问题。

**机制与边界**（Next.js 缓存文档口径）：

- 只对 GET 生效；生命周期是「一次请求的组件树渲染期间」——不跨请求共享，因此也无需失效；
- 只覆盖组件树内的 fetch（Layout/Page/generateMetadata 等）；**Route Handlers 不在组件树内，不享受 memoization**；
- fetch memoization ≠ Data Cache：前者是请求内去重（React 优化），后者是跨请求的持久缓存（框架数据缓存），失效策略完全不同。

### 6.2 Next.js App Router 缓存语义演进

**结论**：方向是「默认动态、显式缓存」——把「缓存哪些」的决定权从框架默认值还给代码中的显式声明。

| 阶段 | fetch 默认 | GET Route Handler | Client Router Cache | 说明 |
| --- | --- | --- | --- | --- |
| Next 13~14 | 缓存（近似 force-cache） | 缓存 | 缓存 | 「缓存一切」的默认值是后来大量争议的来源 |
| **Next 15（2024-10，破坏性变更）** | **不缓存**（`cache: 'force-cache'` 显式开启） | **不缓存**（`export const dynamic = 'force-static'` 开启） | Page 段 `staleTime: 0`（loading 段仍缓存） | fetch 请求、GET Route Handlers、客户端导航三类默认全部 no-store 化 |
| Next 16（cacheComponents 模型） | `use cache` 显式缓存，`cacheLife`/`cacheTag` 配置 | 同一模型：不碰未缓存/运行时数据即可预渲染 | — | 官方迁移文档明确：段配置 `dynamic`/`revalidate`/`fetchCache` 被 `use cache` 体系取代 |

**边界与代价**：升级到 Next 15+ 最危险的坑是「静默回退」——依赖旧默认缓存的页面不会报错，而是变成每请求真实取数，流量与延迟成本悄悄翻倍。迁移清单：审计全部 `fetch` 调用点、显式声明 `force-cache`/`use cache`、用构建产物核对哪些路由仍是静态。

### 6.3 revalidate 与缓存失效

**结论**：失效有两把钥匙——按时间（`revalidate`）与按标签（`revalidateTag`）。

| 手段 | 作用范围 | 典型写法 |
| --- | --- | --- |
| `fetch(url, { next: { revalidate: 60 } })` | 单个数据源 | 数据源级 TTL |
| `export const revalidate = 60`（段配置） | 整个路由段 | 页面级 TTL |
| `revalidateTag('posts')`（在 Server Function 中调用） | 同标签的所有缓存 | 写操作后精准失效；**Next 16 起签名改为 `revalidateTag(tag, profile)`（第二参传 cacheLife profile），单参已废弃**，详见 Next.js 主题缓存专题 |
| `router.refresh()` | 仅客户端：重渲染当前路由段，**不清** Data Cache / Full Route Cache | 与 `revalidatePath` 的区别是高频考点：后者清服务端缓存，前者不清 |

### 6.4 TanStack Query / Redux 在 RSC 时代的位置

**结论**：RSC 没有消灭客户端状态库，而是把边界重新画了——服务端数据的获取与缓存归 RSC 缓存体系，客户端交互状态仍归客户端工具。

| 状态类型 | 归属 | 常用工具 |
| --- | --- | --- |
| 服务端数据（列表、详情、首屏） | Server | RSC 直连数据源 + `use cache`/`revalidate` |
| 客户端交互期取数（分页加载、轮询、失效重试） | Client | TanStack Query |
| 全局 UI/业务状态（主题、权限快照、购物车本地态） | Client | Redux / Zustand（见 [状态管理](state-management.md)） |
| 表单与提交 | 两侧协作 | Server Functions + `useActionState` |

**衔接模式**：server 取数 → 经 props 注入 client → TanStack Query 以 `initialData`（或 hydration API）起步接管交互期取数。这样首屏数据走服务端（快、且不进 bundle），交互期数据走 Query（有缓存语义），互不抢地盘。

---

## 7. SSR vs RSC：必考对比

### 7.1 一张表说清

| 维度 | 传统 SSR（含 React 18 Streaming SSR） | RSC |
| --- | --- | --- |
| 服务端产出 | HTML（整棵树，含 client 组件的服务端预渲染） | RSC Payload（序列化 UI 描述）+ 由它预渲染的 HTML |
| 客户端 bundle | **全部组件代码进 bundle**——在 server 上渲染的仍是 client 组件 | server 组件代码**不进 bundle、不下载、不水合** |
| 水合 | 整棵树水合（18 起可按边界选择性水合） | 只水合 client 组件 |
| 组件状态 | 组件可携带 state | server 组件无 state，交互下沉到 client 组件 |
| 取数 | useEffect 客户端取数，或 SSR 时取数透传 | server 组件 `async/await` 直连数据源（离数据最近） |
| SEO | 好 | 同样好（Payload + 预渲染 HTML 双流） |
| 缓存语义 | HTTP 缓存语义自由（Cache-Control/CDN 策略自己掌控） | 与 RSC 缓存体系耦合（`use cache`/`revalidate`，见 6.2~6.3） |
| 解决的主要矛盾 | HTML 早点到（TTFB/FCP） | bundle 尺寸 + 取数位置 |

**一句话结论**：SSR 决定「第一次 HTML 什么时候到、怎么变成可交互」；RSC 决定「哪些代码与数据根本不用到浏览器」。SSR 输出 HTML 所以必须水合（客户端仍要跑全部组件 JS）；RSC 输出序列化 UI 描述所以 server 组件不水合。两者不互斥——App Router 的每个路由都是 RSC 渲染、流式输出、client 水合的组合体。

### 7.2 组合后的完整时序

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务器
    S->>S: Server Component 树渲染 → RSC Payload
    S->>S: Payload + Client 组件 JS → 预渲染 HTML
    S->>B: HTML（首屏）+ RSC Payload + Client 组件 chunk
    Note over B: HTML 立即展示（非交互预览）
    Note over B: Payload 调和 server/client 两棵树
    B->>B: 仅水合 Client 组件（server 组件不参与）
    Note over B: 后续导航：只取 RSC Payload，不再有整页 HTML
```

**追问：RSC 会取代 SSR 吗？** 不会——RSC 之上依然要做 SSR（client 组件的首屏 HTML 就是 SSR 产出的）。被 RSC 淘汰的是「所有组件代码全量进 bundle」的旧模式，不是「服务端渲染 HTML」这件事本身。

---

## 8. 工程实践与安全边界

### 8.1 App Router 默认 server 的迁移策略

**结论**：默认 server 的意义不是「把一切都标回 `'use client'`」，而是逼你按「叶子优先」把交互边界推到最靠近交互的叶子，让 bundle 只装真正需要交互的代码。

实践清单：

1. 入口（layout/page/数据组件）保持 server，取数集中在 server 组件；
2. 从子树中找出真正需要 state/event/browser API 的**叶子**才标 `'use client'`，宁可多标小文件，不要把整棵业务树抬进 client 图；
3. 纯浏览器依赖（地图、图表、富文本）用动态 import + `'use client'` 薄包装（8.2），并配 Suspense 处理首屏空窗；
4. Provider 层不整体 `'use client'`：纯传值的 Context 在 19.3 起可直接由 server 组件渲染（4.2）；带状态的 Provider 保持薄壳、用 children 穿透（4.4）；
5. 迁移度量：client bundle 增量、水合耗时（19.2 起 DevTools 提供 Scheduler/Components Performance Tracks，可直接观察水合长任务）。

### 8.2 第三方库的 `'use client'` 包装

**结论**：node_modules 里的组件库不需要每个文件都标 `'use client'`——你 import 它的那个入口文件标了即可，其全部依赖自动进入 client 模块图。

```jsx
// chart-wrapper.jsx —— 库的薄包装
'use client';
import { Chart } from 'heavy-chart-lib';   // 重依赖只进 client 图

export default function ChartWrapper(props) {
  return <Chart {...props} />;
}
```

**边界与代价**：包装解决的是「代码进哪个图」，不解决「库能否参与首屏」——纯浏览器库在 server 渲染可能是空壳，配 Suspense 或 `use(browser())`（2.4）兜底；本身支持 SSR 的库仍可贡献首屏 HTML。

### 8.3 安全边界：network boundary 与漏洞教训

**结论**：server 代码不进 bundle ≠ 可以随便用密钥、随便信任输入。要把两道边界分开看：

| 边界 | 生效时机 | 防什么 | 防不了什么 |
| --- | --- | --- | --- |
| bundle boundary | 编译期 | server 模块不出现在客户端产物（防泄漏） | 运行期伪造请求 |
| network boundary | 运行期 | ——它恰恰是攻击面：RSC Payload 与 Server Function 参数都是「网络上的东西」 | 编译期的泄漏问题（payload 里发了敏感字段照样泄） |

**2025-12 RSC 反序列化漏洞事件**（以下均经 react.dev 官方公告核实）：

| 时间 | CVE | 类型 | 严重度 | 修复版本 |
| --- | --- | --- | --- | --- |
| 2025-12-03 披露（11-29 报告） | CVE-2025-55182 | 未认证 RCE：攻击者构造恶意请求打向 Server Function 端点，payload 被 React 反序列化时在服务端执行代码 | CVSS 10.0 | `react-server-dom-*` **19.0.1 / 19.1.2 / 19.2.1**；对应 Next.js 补丁（14.2.35、15.0.8、15.1.12、15.2.9、15.3.9、15.4.11、15.5.10、16.0.11、16.1.5 等） |
| 2025-12-11 追加披露 | CVE-2025-55184、CVE-2025-67779 | 拒绝服务 | CVSS 7.5 | `react-server-dom-*` **19.0.4 / 19.1.5 / 19.2.4**（CVE-2025-55184 首轮修复不完整，见下） |
| 2025-12-11 追加披露 | CVE-2025-55183 | 源码泄露 | CVSS 5.3 | `react-server-dom-*` **19.0.4 / 19.1.5 / 19.2.4** |
| 2026-01-26 追加 | CVE-2026-23864 | 拒绝服务 | CVSS 7.5 | `react-server-dom-*` **19.0.4 / 19.1.5 / 19.2.4** |

影响面：受影响包为 `react-server-dom-webpack` / `-parcel` / `-turbopack` 的 19.0、19.1.0、19.1.1、19.2.0；受影响框架含 **next、react-router、waku、@parcel/rsc、@vitejs/plugin-rsc、rwsdk**。特别注意官方原话：**即使应用没有实现任何 Server Function 端点，只要支持 RSC 就可能受影响**——漏洞在 `react-server-dom-*` 的解码层，不在你的业务代码。首轮 RCE 修复（19.0.1/19.1.2/19.2.1）对 RCE 始终有效（官方原话 "The patch for React2Shell remains effective"），但 2025-12-11 公告的受影响版本清单一直列到 19.0.3/19.1.4/19.2.3，并明示「The patches published earlier are vulnerable. If you already updated for the previous vulnerabilities, you will need to update again」——对 CVE-2025-55184 的完整修复是 19.0.4/19.1.5/19.2.4（"Versions 19.0.4, 19.1.5, 19.2.4 are safe"）。

**教训**（实践）：

1. RSC/Flight 引入了一个经典的新攻击面：**反序列化器本身就是服务的入口**——把网络字节流还原成对象的地方历来是漏洞高发区（JSON API、Java 反序列化皆同理），要做的是升级与最小化暴露面，而不是假设「框架帮我安全了」；
2. 升级纪律：安全补丁版本（19.x.y 的第三位）进 SLA；`react-server-dom-*` 与框架版本锁定一起升，不允许依赖树里留旧版——本轮事件就是实证：对 CVE-2025-55184 的首轮修复不完整，19.0.1/19.1.2/19.2.1 乃至 19.0.3/19.1.4/19.2.3 均在官方受影响清单中，「已升级者仍需再次升级」，完整修复要到 19.0.4/19.1.5/19.2.4——「升过一次」不等于「修复完成」；
3. 输入校验不豁免：Server Function 参数完全受客户端控制（5.1），鉴权、校验、脱敏在函数体内显式做，不存在「内部调用所以不用查」；
4. 最小暴露面：不把用户不可见的敏感字段放进下发 Payload；React 提供了实验性的 taint API（`experimental_taintUniqueValue`/`experimental_taintObjectReference`）在框架层阻止敏感值流向客户端。

---

## 9. 高频面试追问集

**Q1：Server Component 能用 useState 吗？为什么？**
期望答案：不能。server 组件只在服务端渲染、代码不进浏览器 bundle——没有客户端实例就无处存放 state，也不存在重渲染；官方口径是不能使用 "interactive APIs like `useState`" 一类的交互 API。需要交互就把子树下移为 client 组件，或把 server 组件作为 children 穿过边界。加分点：server 组件同样不能创建 Context，但 19.3 起可直接渲染 `'use client'` 模块导出的 `<Context>`。

**Q2：一个文件标了 `'use client'`，整个子树都进 bundle 吗？**
期望答案：是。`'use client'` 是模块图切分的**进入点**：该文件 import 的一切（连同全部子孙）都进入 client 模块图并进 bundle。但父级 server 树不受影响；server 组件可以作为 children/props 从上面穿进来（在服务端已渲染完，client 收到的是结果）。所以工程原则是边界下沉到叶子，而不是在入口标 `'use client'`。

**Q3：RSC Payload 是什么？和 HTML 什么关系？**
期望答案：Server Component 树渲染出的紧凑序列化 UI 描述（Next.js 官方定义），内容是 server 组件渲染结果 + client 组件占位与 JS 引用 + 传递的 props。首次访问时 Payload 与 client 组件 JS 一起在服务端预渲染出 HTML（首屏与 SEO 不受影响），Payload 同时下发用于调和两棵树；后续导航只拿 Payload、不再有整页 HTML。

**Q4：SSR 和 RSC 会互相取代吗？**
期望答案：不会，二者正交。SSR 管的是「HTML 什么时候到、如何变可交互」，RSC 管的是「哪些代码/数据不必到浏览器」；RSC 输出的 Payload 还要靠 SSR 预渲染出首屏 HTML。App Router 里两者始终组合使用。被淘汰的是「全量组件代码进 bundle」的模式，不是服务端渲染 HTML 本身。

**Q5：水合报错的排查步骤？**
期望答案：① 读 React 19 起的单条错误与 `+`/`-` diff 定位节点；② 无痕窗口/禁扩展复现排除浏览器扩展；③ 检查节点是否触碰 `window`/`document`/`Math.random()`/`Date`/时区；④ 检查 `typeof window` 类条件渲染两端是否同分支；⑤ 非法 HTML 嵌套也要查（浏览器静默纠错导致两端基线不同）。生产侧在 `hydrateRoot` 的 `onRecoverableError` 上报，`suppressHydrationWarning` 只作浅层逃生舱。

**Q6：Server Function 和自己写个普通 API 有什么区别？**
期望答案：类型端到端（无需手写 client 调用层）、与组件树同仓库同部署、渐进增强（`<form action>` 无 JS 可用）、可直接调用 `revalidateTag` 等 RSC 缓存 API；同时它就是公网 HTTP 端点，参数完全受客户端控制，鉴权校验不可省。对外 API、多端消费仍应走 REST/GraphQL。

**Q7：为什么 Next.js 15 把 fetch 默认改成不缓存？**
期望答案：Next 13~14「缓存一切」的默认值让缓存行为不可预期（第三方库里的 fetch 也被缓存），与 PPR 的按需缓存模型冲突。Next 15 起默认动态（fetch、GET Route Handler、Client Router Cache 全部不缓存），Next 16 的 cacheComponents 进一步以 `use cache`/`cacheLife`/`cacheTag` 显式声明取代段配置。迁移风险是依赖旧默认的页面静默回退为每请求取数。

**Q8：选择性水合里，用户点击了未水合的区域会发生什么？**
期望答案：React 18 起该交互会提升包含目标的 Suspense 边界的水合优先级、同步完成水合并派发这次交互，点击不会丢失。它缓解的是水合完成时间与水合期间的交互丢失，不减少下载总量——bundle 体积要靠 RSC 解决。

---

## 10. 参考资料

**React 官方文档与公告**

- React 19.3 发布公告（2026-09-09；`<Context>` 直接渲染、`use(browser())`、Trusted Types）：<https://react.dev/blog/2026/09/09/react-19-3>
- React 19.2 发布公告（2025-10-01；Partial Pre-rendering 的 prerender/resume API）：<https://react.dev/blog/2025/10/01/react-19-2>
- React 19 发布公告（2024-12-05；RSC/Server Actions、水合错误 diff 改进）： <https://react.dev/blog/2024/12/05/react-19>
- RSC 安全公告（CVE-2025-55182 等，修复版本 19.0.1/19.1.2/19.2.1）：<https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components>
- 追加漏洞公告（DoS 与源码泄露，修复版本 19.0.4/19.1.5/19.2.4）：<https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components>
- Server 渲染 API 参考： <https://react.dev/reference/react-dom/server>（`renderToString` 局限见 <https://react.dev/reference/react-dom/server/renderToString>）
- `hydrateRoot`（options 与 `onRecoverableError`）： <https://react.dev/reference/react-dom/client/hydrateRoot>
- Server Components 参考： <https://react.dev/reference/rsc/server-components>
- `'use server'`（Server Functions）： <https://react.dev/reference/rsc/use-server>；可序列化类型清单见 `'use client'`：<https://react.dev/reference/rsc/use-client>

**Next.js 官方文档**

- Next.js 15 发布公告（缓存语义破坏性变更，2024-10）： <https://nextjs.org/blog/next-15>
- 升级到 Next 15： <https://nextjs.org/docs/app/guides/upgrading/version-15>
- 缓存指南（memoization/Data Cache/Full Route Cache）： <https://nextjs.org/docs/app/guides/caching>
- Server and Client Components（RSC Payload 定义）： <https://nextjs.org/docs/app/getting-started/server-and-client-components>
- The Server and Client Boundary（模块图与边界）： <https://nextjs.org/docs/app/guides/server-and-client-boundary>
- Migrating to Cache Components（Next 16 的 `use cache` 模型）： <https://nextjs.org/docs/app/guides/migrating-to-cache-components>

**源码/协议锚点**

- Flight 序列化协议的服务端/客户端绑定包：`react-server-dom-webpack` / `react-server-dom-turbopack` / `react-server-dom-parcel`（facebook/react 仓库；2025-12 漏洞即在包的解码层，修复对应 19.0.1/19.1.2/19.2.1）
- SSR 流式渲染入口：`react-dom/server` 的 `renderToPipeableStream`（Node Streams）与 `renderToReadableStream`（Web Streams）；静态预渲染入口：`react-dom/static` 的 `prerender`/`prerenderToNodeStream`（19.2 PPR 所用）
- 说明：React 仓库的文件级路径随版本变动较大，本文源码锚点统一到包/模块级；行为口径以 react.dev 参考页为准。

**兄弟专题**：[React 常见面试题总结](summary.md)、[JSX 与虚拟 DOM](jsx-and-virtual-dom.md)、[Fiber 架构](fiber-architecture.md)、[Hooks 机制](hooks-mechanics.md)、[Effects 与生命周期](effects-and-lifecycle.md)、[性能优化](performance-optimization.md)、[事件系统与表单](event-system-and-forms.md)、[组件模式](component-patterns.md)、[状态管理](state-management.md)、[React 19 与并发特性](react19-and-concurrency.md)、[事件循环](../javascript/event-loop.md)、[模块系统](../javascript/modules-commonjs-and-esm.md)

---

## 附：一页速记

**渲染形态**

1. 六种形态 = 「HTML 何时由谁生成」：CSR（浏览器）/ SSG（构建时）/ SSR（每请求）/ ISR（构建 + 周期再生）/ Streaming SSR（shell 先行 + 流式补齐）/ PPR（静态壳直出 + 动态洞填充）。
2. TTFB 看服务器与网络（SSG/ISR/PPR 最优），FCP 看 HTML 是否早到（Streaming SSR 的 shell），INP 看水合与主线程（bundle 体积是关键）。
3. SSR 的固有缺口：FCP 与可交互之间的空窗——HTML 早到，JS 仍要下载 + 水合。

**SSR 机制**

4. `renderToString`：同步字符串、不支持流式与等待数据、Suspense 只会立刻出 fallback（Legacy API）。
5. `renderToPipeableStream`（React 18，2022-03）：shell 先发，Suspense 边界内容随流补齐，补 HTML 不依赖客户端 JS；Node 用 Pipeable，Web Streams/Deno/edge 用 Readable。
6. 水合 = 在服务端 DOM 上认领节点 + 绑事件 + 校验两端一致；不匹配 → 整树丢弃、客户端重渲染。
7. 不匹配四类成因：扩展改 DOM、日期/随机数、浏览器 API 参与渲染、`typeof window` 条件分支（外加非法嵌套与两端取数不一致）；19.0 起单条错误带 diff；19.3 的 `use(browser())` 是浏览器-only 组件的官方解法。
8. 选择性水合（18）：按 Suspense 边界水合，用户点击可将目标边界提到最高优先级并重放交互；`onRecoverableError` 是生产降级感知的钩子。

**RSC 与 Server Functions**

9. Server Component：服务端渲染、不进 bundle、可 async/await 直连数据源；无 state/交互 API；client 组件在两端都执行。
10. RSC Payload = server 渲染结果 + client 占位与 JS 引用 + 传递的 props；跨边界 props 必须可序列化（Promise/Map/Set/Date/BigInt 可以，函数/类实例不行）。
11. `'use client'` 是进入点：子孙全进 client 图；server 组件可作 children/props 穿进来；没有「Server Component 指令」，`'use server'` 属于 Server Functions。
12. Server Functions = 服务端 RPC：引用由框架生成、参数/返回值序列化、`<form action>` 渐进增强；每个端点都是公网入口，参数「fully client-controlled」。
13. 与 REST/GraphQL 分工：无第二个消费方用 Server Functions，对外 API 仍走 REST/GraphQL。

**数据流与安全**

14. fetch memoization 是请求内去重（仅 GET、仅组件树内、不跨请求）；Data Cache 才是持久缓存。
15. Next 15 起默认 no-store 化（fetch/GET Handler/Client Router Cache）；Next 16 的 cacheComponents 用 `use cache`/`cacheLife`/`cacheTag` 显式声明取代段配置；升级最大风险是静默回退为每请求取数。
16. 两道边界：bundle boundary 防泄漏（编译期），network boundary 是攻击面（运行期）——payload 别塞敏感字段，Server Function 必做鉴权校验。
17. CVE-2025-55182（2025-12 披露，CVSS 10.0 RCE，漏洞在 `react-server-dom-*` 解码层）：修复版本 **19.0.1 / 19.1.2 / 19.2.1**；安全补丁版本必须进升级 SLA。后续披露的 DoS/源码泄露（CVE-2025-55184/-67779/-55183、CVE-2026-23864）修复于 **19.0.4 / 19.1.5 / 19.2.4**，首轮补丁不完整、已升级者需二次升级。

**一句话**

> SSR 与 RSC 不是竞争者：SSR 决定第一次 HTML 怎么早点到、怎么变可交互，RSC 决定哪些代码与数据根本不必到浏览器——把「渲染时机」和「代码归属」当作两个独立变量来回答，这道必考题就赢了。
