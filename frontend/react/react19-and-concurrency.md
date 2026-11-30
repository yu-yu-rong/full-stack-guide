# 并发特性与 React 19 详解

> 一句话概括：并发渲染没有让 React 变快，而是让它学会分轻重缓急——紧急更新随时打断慢渲染、慢结果保住已显示的内容；React 19 在这套调度之上补齐了「写」的原语（Actions）、`use()` 资源读取与声明式资源加载，19.1~19.3 又补上保活（Activity）、动画（ViewTransition）与调试（Owner Stacks）。本文按版本精确归属，讲清每个机制的原理、边界与代价。

预计阅读时间：大约 80 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 React 19.3（2026-09-09 GA，最新稳定版）为基线，所有特性的版本归属均对照 react.dev 官方博客、发布说明与 API 参考核实（2026-11）；无法核实之处在正文明确标注。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、3.1~3.2、3.4、4.1~4.2、5.1、6.1~6.3、11 | 会用 startTransition/useDeferredValue、知道 Suspense 怎么配数据、表单提交怎么写 |
| 中级（1~3 年） | 全部，重点 2.2、3.3、3.5、4.3~4.5、5.2~5.4、6.4~6.6、7 | 机制与边界：可中断渲染不省总工作量、use() 的缓存要求、Actions 全链路与回滚时机 |
| 高级（3 年+） | 4.3、6.4、7.6、8 全部、9、10 | Activity 语义细节、ViewTransition 与并发更新的联动、错误链路、排查手段 |
| 选型/架构 | 1、6.6、7.4、8.4、9、10 | 版本升级路径、Actions 与 Query 体系分工、Compiler 评估、什么场景不该上并发 |

目录：

1. 版本基线：特性时间线与归属
2. 并发渲染心智模型：紧急与非紧急
3. startTransition 与 useDeferredValue
4. Suspense 深入
5. use()：React 19 的通用资源读取
6. React 19 Actions 体系
7. React 19 的其他改变
8. React 19.1~19.3 的新特性
9. React Compiler 概述
10. 边界与代价：什么时候不该用并发特性
11. 高频追问集
12. 参考资料

---

## 1. 版本基线：特性时间线与归属

并发特性是 React 18 引入的底座，React 19.x 是在其上的连续演进。**版本归属是面试高频扣分点**：把 React 19 的 Actions 说成「React 18 并发特性」，或把实验性的 API 说成已稳定，都暴露出没有跟进官方发布节奏。

| 版本 | 发布日期 | 关键特性 | 在并发体系中的位置 |
| --- | --- | --- | --- |
| React 18.0 | 2022-03-08 | `createRoot`、并发渲染器、`startTransition` / `useTransition` / `useDeferredValue`、Suspense 服务端流式 | 并发底座：可中断渲染 + 优先级 |
| React 19.0 | 2024-12-05 | Actions（`useActionState` / `useFormStatus` / `useOptimistic`）、`use()`、ref as prop、`<Context>` 直接作为 Provider、document metadata、资源预加载 API、ref cleanup、`onCaughtError` / `onUncaughtError`、RSC 与 Server Actions 稳定 | 并发从「读」扩展到「写」：Actions 本质是 async Transition |
| React 19.1 | 2025-03-28 | Owner Stacks / `captureOwnerStack`（仅开发环境） | 调试：定位「谁渲染了这个组件」 |
| React 19.2 | 2025-10-01 | `<Activity/>`、`useEffectEvent` 稳定、SSR Suspense 批量 reveal、Partial Pre-rendering、Performance Tracks、`cacheSignal`、Node 端 Web Streams | 保活/预渲染原语 + 可观测性 |
| React 19.3 | 2026-09-09 | `<ViewTransition/>` 与 Fragment Refs 转稳定、`browser()`、Trusted Types、Server Components 直接渲染 `<Context>` | 并发动画与并发 SSR 收尾 |
| React Compiler v1.0 | 2025-10-07 | 构建期自动 memoization（React 17+ 兼容） | 让重渲染成本默认由编译器接管 |

补充三点归属细节（本文表中日期均指 npm 发布日）：

- React 19 同步**移除**了一批 legacy API（`ReactDOM.render`、字符串 ref、legacy Context 等，见官方 Upgrade Guide）——升级 19 不是「加特性」，而是换渲染入口。
- `preinitModule` 没有出现在 19.0 发布博客的正文里，但它是 react-dom 资源 API 家族的正式成员（见官方 preload/preinit 参考），本文按「React 19 资源加载 API」统一描述。
- 发布口径冲突的取舍：React 18.0 的官方博客《React v18.0》发布于 2022-03-29（npm 为 2022-03-08）；React 19.2 博客开头称 "React 19.1 in June"，与 GitHub tag（v19.1.0，2025-03-28）及 react.dev/versions 页冲突——本文两处均以 npm 发布日/GitHub tag 为准。

---

## 2. 并发渲染心智模型：紧急与非紧急

### 2.1 紧急更新 vs 过渡更新

**结论**：React 把更新分为两类——**紧急（urgent）**：用户的直接操作（打字、点击、拖拽），必须立即响应，晚一帧都是「卡」；**过渡（transition）**：紧急操作的**结果呈现**（搜索结果列表、tab 内容、页面切换），晚几百毫秒无感。并发渲染的全部 API（`startTransition`、`useDeferredValue`、Suspense reveal、`<ViewTransition>`）都在操作这条分界线。

**机制**：React 18 的并发渲染器为每个更新赋予优先级（内部用 lanes 表示，机制细节见 [Fiber 架构](fiber-architecture.md)），由独立的 Scheduler 按优先级调度渲染任务：低优先级渲染**可以被高优先级打断**，被打断的已完成工作直接丢弃，等高优先级做完后用最新状态重渲染。渲染工作以小切片推进并让出主线程（time slicing）。

```mermaid
sequenceDiagram
    participant I as 用户输入（紧急）
    participant R as React 渲染（非紧急 Transition）
    I->>R: setQuery("a") 紧急更新，立即渲染输入框
    R->>R: 后台渲染列表（进行中…）
    I->>R: 又敲一个字（高优先级）
    R->>R: 打断列表渲染，先处理输入
    Note over R: 旧的半成品工作作废<br/>用最新 query 从头重渲染列表
    R-->>I: 列表最终一次到位地切换
```

**边界与代价**：可中断渲染**不减少总工作量**。同样一棵树、同样要渲染完，只是把「先渲染紧急部分」排在前面、把半成品作废重来。总 CPU 时间不降反可能略升（作废重试的 beginWork），换来的是**响应性**（输入延迟、INP）的下降幅度。把 transition 当成「性能优化、能让页面变快」是常见误解——它优化的是「什么时候慢」，不是「慢不慢」。

**实践/追问**：为什么受控输入不能用 transition？官方文档明确 Transition 不能包裹受控输入的更新——输入必须立即回显，否则光标位置与文本内容会滞后错位。「输入用紧急更新、输入的**结果**用过渡更新」是并发特性的固定用法（见 3.2）。

### 2.2 收益边界：优化什么、不优化什么

**机制**：JS 主线程与浏览器渲染（样式计算、布局、绘制）互斥——长任务会卡渲染，这是 [事件循环](../javascript/event-loop.md) 一章的底层结论。可中断渲染在此之上做三件事：

| 手段 | 优化目标 | 不解决什么 |
| --- | --- | --- |
| 低优先级渲染可中断 | 输入永远插队，INP 不被大列表渲染拖垮 | 总渲染耗时 |
| Transition 保持已显示内容 | 切换 tab/页面不闪 fallback，旧 UI 可继续交互 | 数据到达速度 |
| 渲染切片让出主线程 | 长渲染不再独占一帧 | 单次紧急更新的渲染本身 |

**边界与代价**：这三件事都要求 React 能「安全地暂停和丢弃一次渲染」。前提是渲染函数是**纯函数**——渲染期间不能有副作用、不能依赖渲染次数。React Compiler 能自动 memoization 的前提也是这套纯函数约定（见第 9 章）；违反约定的代码在并发模式下会表现出「随机的重复执行」。

**追问：可中断渲染是并发还是并行？** 都不是「多线程」。JS 依旧单线程，「并发」指多个更新在调度层面共存（分优先级、可插队、可作废），不是同一时刻渲染多棵树。

---

## 3. startTransition 与 useDeferredValue

### 3.1 startTransition 与 isPending：优先级降级语义

**结论**：`startTransition(fn)` 把 `fn` **同步执行期间**调度的状态更新标记为非紧急；`isPending` 从第一次调用开始为 `true`，直到**所有相关更新完成且最终状态上屏**才变回 `false`。

```jsx
import { useState, useTransition } from 'react';

function SearchPage({ data }) {
  const [query, setQuery] = useState('');
  const [list, setList] = useState(data);
  const [isPending, startTransition] = useTransition();

  function handleChange(e) {
    setQuery(e.target.value);                  // 紧急：输入框立即跟手
    startTransition(() => {
      setList(filterHugeList(e.target.value)); // 非紧急：列表渲染可被打断
    });
  }

  return (
    <>
      <input value={query} onChange={handleChange} />
      <div style={{ opacity: isPending ? 0.6 : 1 }}>
        <BigList list={list} />
      </div>
    </>
  );
}
```

**机制**：几个容易答错的行为细节（均来自官方 useTransition 参考）：

- 传入的函数**立即执行**，不像 `setTimeout` 那样被推迟；只有它在同步区间内调度的更新被标记。`setTimeout` 回调里的更新不会被标记；`await` 之后的更新会丢失 Transition 标记，需要**再包一层 `startTransition`**——这是 async 作用域丢失的已知限制，官方等 AsyncContext 落地后移除。
- Transition 更新不会把**已显示的 UI** 退回 Suspense fallback（「保持已显示内容」语义，见 4.3）；但新渲染的边界仍然立即显示 fallback。
- 多个进行中的 Transition 在参考文档中标注为「目前会被合并批处理」；19.3 的 changelog 显示已改进为**独立渲染**——慢的 Transition 不再拖住无关的 Transition。
- `isPending` 与 `useOptimistic` 可配合使用——官方文档仅说明两者可配合（Transition 期间用 `useOptimistic` 提供即时反馈），两者的乐观/pending 状态都遵循「Transition 期间生效、结束即收敛」的语义。
- `startTransition` 身份稳定，可以安全地不进 Effect 依赖数组。

**边界与代价**：受控输入不能用（2.1）；`startTransition` 包裹的更新虽然低优先级，**仍会占用主线程**——极慢的同步计算不会因为加了 transition 就消失，只是让出输入。

### 3.2 非阻塞输入：搜索框 + 大列表

**结论**：并发特性最经典的场景是「输入框跟手 + 大列表后台过滤」。直接 `setState` 的版本里，每一次按键都要同步渲染整棵列表，输入延迟随列表规模线性恶化；拆成紧急/非紧急后，输入永远走快路径。

| 写法 | 输入框 | 列表 | 问题 |
| --- | --- | --- | --- |
| 直接 setState | 跟手 | **同步阻塞**：每敲一字渲染整棵树 | 输入延迟随列表变大而恶化，键入丢帧 |
| 全部包进 startTransition | **滞后**（输入也被降级） | 后台渲染 | 输入框回显延迟，光标错位 |
| 拆开（推荐） | 跟手（紧急） | 后台渲染，可用 `isPending` 弱化提示 | 代价：列表多渲染若干「作废」版本 |

**实践/追问**：`isPending` 的正确用法是给**非紧急部分**做视觉弱化（透明度、旧数据淡化），而不是全屏转圈——全屏 loading 反而抹掉了「保住已显示内容」的价值。

### 3.3 async transition：从 startTransition 到 Actions

**结论**：React 19 起 `startTransition` 支持 async 函数：请求立即发出、`isPending` 覆盖整个请求期、期间 UI 保持可交互。**「约定俗成地把使用 async transition 的函数称为 Action」**——这是 React 19 Actions 体系的命名来源（官方博客定义），第 6 章的表单/乐观更新全部建立在这个语义上。

**机制**：async transition 的执行模型是「同步部分立即执行 → await 期间 isPending 保持 → resolve 后的更新收敛」。这解决了以前「手动 `setIsPending(true)` / finally 里 `setIsPending(false)`」的模板代码，也把「pending 状态」从开发者手里收归调度器。

**边界与代价**：错误处理有明确契约——**传给 `startTransition` 的函数抛错或返回 rejected Promise，都会显示最近 Error Boundary 的 fallback**（官方 Usage 章节原文）。两个例外值得记住：`react` 包导出的独立 `startTransition`（见官方 `/reference/react/startTransition`）不与组件关联，其 Transition 的错误无法被 Error Boundary 处理；以及若在 Action 内自行 try/catch，错误就不会到达 boundary，由你决定如何呈现。完整错误链路见 7.6。

### 3.4 useDeferredValue：旧值 + 后台渲染新值

**结论**：`const deferred = useDeferredValue(value)` 是「值驱动的 transition」：当 `value` 变化时，React **先用旧值立即重渲染**（保证紧急内容不卡），随后**用新值做一次低优先级的后台渲染**，完成后切换。它不需要你手里有「更新的代码」，只需要值。

```jsx
import { useState, useDeferredValue, memo } from 'react';

const BigList = memo(function BigList({ query }) {
  const items = filterHugeList(query);   // 重计算只发生在后台渲染里
  return <ul>{items.map(i => <li key={i.id}>{i.name}</li>)}</ul>;
});

function SearchPage() {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;   // 后台渲染尚未追上输入

  return (
    <>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      <div style={{ opacity: isStale ? 0.6 : 1 }}>
        <BigList query={deferredQuery} />
      </div>
    </>
  );
}
```

**机制**：与 debounce 的本质区别是**驱动源不同**：

| 维度 | debounce | useDeferredValue |
| --- | --- | --- |
| 驱动源 | **时间**：固定延迟窗口 | **渲染节拍**：跟随 React 的调度，无固定延迟 |
| 延迟量 | 手选参数（100ms？300ms？） | 自适应：设备快则几乎无延迟，慢则自动更多后台渲染 |
| 中间态 | **丢弃**（停手才更新） | **全做但重排优先级**（每个输入都渲染，慢的排后面） |
| 语义 | 网络层节流，减少请求次数 | 渲染层调度，优化响应性 |
| 代码侵入 | 需要防抖工具函数 | 一行，且是数据流的一部分 |

两者**正交而非替代**：deferred value 管渲染节奏，debounce/throttle 管请求频率——搜索框场景常见组合是「deferred 管列表渲染 + debounce 管网络请求」。debounce 属于防抖节流的通用话题，机制细节见 [作用域、闭包与执行上下文](../javascript/scope-closures-and-execution-context.md) 中的手写防抖一节。

**边界与代价**（官方文档明确的两个）：

1. **传新对象/新函数引用会失效**：如果每次渲染都传入 `useDeferredValue({ query })` 这类新引用，React 认为「值变了」，立即重渲染，后台渲染无从谈起。必须保证引用稳定（见高频追问 Q2）。
2. **只对「被 memo 的子组件」省时间**：deferred value 的收益来自「旧值版本与后台版本可以复用 memo 过的子树」。把重计算留在**同一个组件**里内联执行（不拆子组件 + `memo`），延迟值什么也省不了——该用 `useMemo` 管计算，两个工具分工明确。

**实践/追问**：React 19.0 给 `useDeferredValue` 加了 `initialValue` 参数——初始（水合）阶段直接用 initial 值渲染，之后才进入 deferred 语义，避免首屏就出现「两版渲染」。

### 3.5 选型表：startTransition vs useDeferredValue vs debounce

| 场景 | 用什么 | 理由 |
| --- | --- | --- |
| 点击 tab/路由切换、弹窗开关 | `startTransition` | **你手里有更新代码**，显式标记这次更新可以慢 |
| 发请求的提交动作 | async transition（Action） | pending 状态自动覆盖请求期，见第 6 章 |
| 组件接到一个「可能很慢的值」（props/状态） | `useDeferredValue` | **值驱动**：不控制更新来源的库组件/通用组件首选 |
| 减少网络请求次数 | debounce | 渲染层工具管不了网络层 |
| 受控输入框本身 | 都不用 | 输入必须紧急更新 |

一句话记忆：**有事件代码用 startTransition，只有值用 useDeferredValue，管网络用 debounce。**

---

## 4. Suspense 深入

### 4.1 边界与 fallback：它到底捕获什么

**结论**：Suspense 是「声明这部分树还没准备好」的原语：子树渲染期间挂起（suspend）时，边界渲染 `fallback`；数据/代码就绪后重试渲染、替换内容。它**不是**「异步组件加载器」那么简单（见 4.5）。

**机制**：官方参考列出的**全部**激活条件（渲染期间可感知的挂起源）：

| 挂起源 | 说明 |
| --- | --- |
| `React.lazy` | 代码分片加载 |
| `use(promise)` | 渲染中读 Promise（含流式 RSC 数据） |
| `<link rel="stylesheet" precedence>` | 样式表加载（阻塞至超时） |
| 流式 SSR | 等待边界对应的 HTML 块 |
| `<img>` / `@font-face` | **仅**在 `<ViewTransition>` 揭示场景生效（至多 500ms） |
| `<Suspense defer>` | 实验性：CPU 渲染本身很贵的边界 |

**边界与代价**：Suspense **不感知** Effect 与事件处理器里的 fetch——在那儿发起的请求对它不存在。这决定了「数据获取必须发生在渲染路径上」（渲染期间抛出 promise 或 `use(promise)`），是所有 Suspense 数据框架的共同设计约束。

### 4.2 嵌套边界与「早显示早交互」

**结论**：挂起时显示**最近的父边界**的 fallback；把边界嵌套摆放，就能得到「哪块先加载哪块先上屏」的加载序列——这就是「早显示早交互」。

**机制**（官方参考的标准示例）：`Biography` 未就绪时外层大 spinner 顶替整个内容区；`Biography` 就绪后先上屏；`Albums` 未就绪时只有它自己（连同其父 Panel）被 `AlbumsGlimmer` 顶替；最后 `Albums` 上屏。两个关键规则：

- 边界包裹的整棵子树是一个**单元**：单元内任意一处挂起，整单元一起被 fallback 替换、一起出现。
- 组件不必是边界的直接子节点——最近的边界负责协调；把两块内容包进同一个组件再放到同一边界下，它们就共享一次揭示。

**边界与代价**：边界**不是越多越好**。官方口径：「边界的粒度不应超过你希望用户经历的加载序列粒度」——每个额外边界都是一次潜在的 fallback 闪烁与布局跳动。需要按导航重置边界状态时，给边界加 `key`。

### 4.3 揭示节奏与 revealOrder 的真实现状

**结论**：稳定版 Suspense 的揭示节奏由固定规则决定，**没有**可供配置的 revealOrder API。

**机制**：

- **fallback 自身挂起** → 激活**最近的父边界**（fallback 也可以是异步内容，由上一级兜底）。
- **已显示内容再次挂起**：fallback 会立刻回来——**除非**这次更新来自 `startTransition` 或 `useDeferredValue`，此时 React 保持已显示内容、只等避免隐藏它所需的最短时间（这就是 3.1「保持已显示内容」的出处）。
- **揭示速率**：React **至多每 300ms 揭示一次**（从上次揭示起算），同一窗口内就绪的边界**一起**出现，避免逐块闪烁——官方 `<Suspense>` 参考 Caveats 原文："React reveals suspended content at most once every 300ms, measured from the last reveal."（注意区分：19.2 博客的 SSR 批量 reveal 仅表述为 "for a short time"，未给具体数字。）19.2 把这一节奏同步到了 SSR 流式场景，并内置启发式：接近 LCP 2.5s 阈值时停止批量、立即揭示以保护 Core Web Vitals。

**归属标注（本节唯一无法完全对齐任务清单的项）**：react.dev 稳定版 `<Suspense>` 参考只有 `children`、`fallback` 与实验性的 `defer` 三个 prop，**不存在 `revealOrder`**。`revealOrder="forwards" | "backwards" | "together"` 与 `tail` 属于**实验性 `<SuspenseList>`**（canary 中的 unstable 组件），截至 React 19.3 未进入稳定 API（2026-11 对照官方文档核实）。网上把 `revealOrder` 写在 `<Suspense>` 上的资料，多为把实验组件当成了稳定 API——面试中可以主动纠正这一点。

### 4.4 与数据获取框架的配合

**结论**：Suspense 数据获取的两大主流路径——客户端缓存框架与 RSC 流式——都只是「把 promise 塞进渲染路径」的不同包装。

| 路径 | 机制 | 代表 |
| --- | --- | --- |
| 客户端缓存层 | 查询命中缓存即返回 promise，组件渲染中读它并挂起；框架负责去重（同一 key 只发一次请求）与失效重取（配合 `startTransition` 让重取不闪 fallback） | TanStack Query 的 `useSuspenseQuery` |
| RSC payload | 服务端组件直接 await 数据，把 Suspense 边界变成**流边界**：shell（含 fallback）先到，各边界内容就绪后流式替换 | Next.js 等全栈框架 |

**边界与代价**：两条路径都依赖「promise 必须被缓存复用」这一底层约束（客户端层由框架的查询缓存承担，RSC 由请求作用域的 `cache()` 承担）；绕开框架直接在渲染里 `fetch`，就会得到「反复挂起、内容永远出不来」的经典 bug——这是 `use()` 一章的核心边界（5.3）。

**实践**：RSC 流式与 payload 结构的完整机制见 [SSR 与 Server Components](ssr-and-server-components.md)。

### 4.5 Suspense 不是「异步组件加载器」那么简单

**结论**：把 Suspense 理解为「包一层 lazy 组件的工具」至少丢掉两个层次。它的完整语义是三层递进：

| 层次 | 内容 | 认知 |
| --- | --- | --- |
| 代码加载 | `lazy` 组件加载中显示 fallback | 最浅：这只是激活源之一 |
| 数据获取 | 渲染中读 promise，未就绪显示 fallback | 与代码加载同一套机制 |
| **渲染协调** | 声明「哪里可以先上、哪里必须一起上、哪里不该打扰已显示内容」 | **价值所在**：加载序列布局 + 与 transition 的联动 |

**追问：为什么说 Suspense 是「并发特性」？** 因为它的行为由调度决定：揭示节奏（300ms 批量）、transition 保持已显示内容、SSR 批量 reveal，全部是并发渲染器的调度产物，而不是「加载中显示 loading」这种静态语义。

---

## 5. use()：React 19 的通用资源读取

### 5.1 语法与两类资源

**结论**：`use(resource)` 在渲染期间读取两种资源——Promise（返回 resolve 值，未就绪则挂起给 Suspense）与 Context（等价 `useContext`）。它是 React 19.0 的新 API。

```jsx
import { use } from 'react';

function Message({ messagePromise }) {
  const message = use(messagePromise);   // 未 resolve 则挂起给最近 Suspense
  return <p>{message}</p>;
}
```

**机制**：Promise 侧的三条硬性约束（官方参考原文级）：

1. **Promise 必须跨渲染缓存同一实例**——渲染期间现创建的 promise 每次渲染都是新的，React 反复挂起，内容永远出不来；
2. **不能包在 try-catch 里**——`use` 内部通过 throw 与 Suspense 集成（Suspense Exception「这不是真错误」），catch 会吞掉控制流；rejected 时应交给最近的 **Error Boundary**；
3. 不要直接读 `promise.status`/`promise.value` 绕过 `use`（库作者可自行附带 status/value 字段跳过一次额外渲染，普通代码应一律走 `use`）。

### 5.2 唯一能在条件与循环中调用的「Hook」

**结论**：官方参考原话：「尽管名字叫 use，**它不是 Hook**。与 Hooks 不同，它可以在循环和条件语句（如 `if`）中调用。」这使它成为唯一能在条件/循环/提前 return 之后调用的 React API。

**机制**：为什么普通 Hook 不行、`use` 行？普通 Hook 的实现依赖**调用顺序绑定**：渲染时按调用顺序在 fiber 的 hook 链表上逐位取状态槽，条件调用会导致槽位错位（机制见 [Hooks 机制](hooks-mechanics.md)）。`use` 不占顺序槽位——它绑定的是**资源本身**（promise 实例或 context），就绪读值、未就绪挂起，与「第几次调用」无关，因此条件调用是安全的。

**边界与代价**：官方保留的约束有三条：`use` 必须在组件或 Hook 内调用；不要**根据 promise 自身的 resolve 结果**去条件调用 `use(promise)`；以及 Server Component 中不支持用 `use` 读 context。19.3 起对「在条件中错误使用 `use`」增加了开发期警告。

**追问：`use(promise)` 和手写 `.then` + setState 的区别？** 前者把「数据未就绪」表达为渲染状态（挂起 → Suspense 接管），后者把同一件事表达为 Effect 状态（loading state + 重渲染）——前者让加载序列交给边界布局协调，后者要自己维护每处 loading。

### 5.3 与 Suspense 配合的数据流

**结论**：`use` + Suspense 的推荐数据流是「promise 在高处创建、在低处 `use`」——谁 `use` 谁挂起，只让那一小片树等数据。

```jsx
// Server Component：创建 promise 并作为 prop 传下去（值需可序列化）
async function Page() {
  return (
    <Suspense fallback={<Spinner />}>
      <Comments commentsPromise={fetchComments()} />
    </Suspense>
  );
}

// Client Component：不能 await，用 use 解包
'use client';
function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);
  return <ul>{comments.map(c => <li key={c.id}>{c.text}</li>)}</ul>;
}
```

**机制**：这带来两种官方明确的支持形态：RSC 到 Client Component 的 **promise 直传**（SSR 阶段就能开始流式注入）；以及 **deferred unwrapping**——promise 可以继续向树深处传，在任意深度解包，组件树的其他部分完全不被阻塞。适合 popover、tooltip 这类「交互后才需要数据」的内容。

**边界与代价**：没有框架的缓存层时，「promise 缓存」要自己做（模块级 Map / 请求作用域 `cache()`）；把 promise 放进 context 高层传递时，重取需要重新执行设置 context 的那一层（官方 troubleshooting 提示）。

### 5.4 与 async 组件的关系

**结论**：**Server Components 可以是 async 函数**（渲染期间 `await`）；**Client Component 不能**在渲染中 await，解包 promise 的唯一方式就是 `use()`。这是两条渲染路径的能力边界，不是风格偏好。

**机制**：Server Component 运行在服务端，await 期间整个组件在服务器上等待并随流输出；Client Component 在浏览器渲染，React 必须随时可中断重放渲染，async 函数无法满足「可中断、可重试」的并发渲染契约，因此被禁止——这正是 2.2 纯函数约束的另一面。

**实践/追问**：需要「只在浏览器渲染」的 Client Component 内容（依赖 `window`、本地时区），React 19.3 提供了官方出口 `use(browser())`（见 8.7）——它同样以「挂起给 Suspense」的形式表达「服务端没准备好」。

---

## 6. React 19 Actions 体系

### 6.1 `<form action>` 与渐进增强

**结论**：React 19 起 `action` 是表单提交的**首选 API**：传函数时 React 在一个 Transition（Action 模式）里调用它，表单可以是完全非受控的；当这个函数是 **Server Function**（`'use server'`）时，表单具备**渐进增强**能力——JS 未加载甚至被禁用时也能原生提交。

```jsx
'use client';
import { useActionState } from 'react';
import { submitOrder } from './actions';   // 内部 'use server'

function OrderForm() {
  const [error, submitAction, isPending] = useActionState(
    async (prevState, formData) => {
      const err = await submitOrder(formData);
      return err ?? null;                  // 返回值成为新的 state
    },
    null
  );

  return (
    <form action={submitAction}>
      <input name="sku" defaultValue="A-100" />
      <SubmitButton />
      {error && <p>{error}</p>}
    </form>
  );
}
```

**机制**（官方 `<form>` 参考逐条核实）：函数形式下——收到单个 `FormData` 参数；允许 async；`method` 被忽略（恒为 POST）；`<button formAction>` 可覆盖表单级 action（发布/存草稿多个提交目标）；`onSubmit` 先执行（除非 `preventDefault`）；**Action 成功后自动重置未受控字段**（失败不重置）；抛错传播到最近 Error Boundary。渐进增强的原理：Server Function 提交时 React 会附带隐藏字段，浏览器按原生表单 POST 走完整个提交（与传 URL 的行为一致）——**注意：普通浏览器函数没有这个能力**，必须等 JS 加载。

**边界与代价**：函数 action 的副作用之一是「提交成功即清空表单」，返回校验错误也会触发 reset——想保留输入需用 `defaultValue` + 状态（官方 troubleshooting 给了完整方案清单）；`requestFormReset` 可手动控制重置。

**实践/追问**：事件系统与表单受控/非受控的取舍见 [事件系统与表单](event-system-and-forms.md)；渐进增强是 Server Actions 的特性而非 React 19 表单 API 的特性——别答混。

### 6.2 useActionState：表单状态与返回值

**结论**：`const [state, formAction, isPending] = useActionState(action, initialState, permalink?)` 把「Action 的返回值 + pending + 绑定到表单」打包成一个 Hook：`action(prevState, formData)` 的返回值成为新的 `state`，可以直接存放校验错误、成功提示或任意结果。

**机制**：它是 19.0 中从 `ReactDOM.useFormState` **改名**而来（旧名已弃用）——版本归属与旧资料对照时注意。`initialState` 让「上一次提交的返回值」在预水合/水合完成前的提交中也可用（配 permalink 用于水合前的服务端渲染场景）。

**边界与代价**：`useActionState` 管的是**这一次表单的状态流**，不是全局状态；多处需要同一份提交结果时仍要上提到公共父级或走状态管理（见 [状态管理](state-management.md)）。

### 6.3 useFormStatus：子组件读父表单状态

**结论**：`const { pending, data, method, action } = useFormStatus()` 来自 `react-dom`，让**渲染在 `<form>` 内部的后代组件**无需 props 透传就能感知所在表单的提交状态。

```jsx
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button type="submit" disabled={pending}>{pending ? '提交中…' : '下单'}</button>;
}
```

**机制**：它读取的是**最近的父级 `<form>`** 的 status context——按钮组件必须在 `<form>` 元素内部渲染（不能是渲染 `<form>` 的那个组件自己）。这解决了「通用提交按钮组件嵌在任何表单里都自动获得 pending」的复用问题。

**边界与代价**：只在函数 action 的提交流程中生效；组件挪到 `<form>` 外就静默拿不到状态——这是使用时的第一排查项。

### 6.4 useOptimistic：乐观更新与回滚机制

**结论**：`const [optimisticState, setOptimistic] = useOptimistic(value, reducer?)` 的乐观状态**存活期 = 包住它的 Transition**：Action 进行中显示乐观值；Transition 结束时乐观值与真实 `value` **在同一次渲染中收敛**（没有单独的「清除渲染」）；Action 抛错时 Transition 照样结束、显示当前 `value`——由于真实状态只在成功时更新，**失败即自动回滚**。

```jsx
'use client';
import { useOptimistic } from 'react';
import { addItemToCart } from './actions';

function Cart({ items }) {
  const [optimisticItems, addOptimisticItem] = useOptimistic(
    items,
    (current, item) => [...current, item]
  );

  async function addToCartAction(formData) {
    addOptimisticItem({ id: formData.get('id'), name: formData.get('name') }); // 立即上屏
    await addItemToCart(formData);    // 失败抛错 → Transition 结束 → 列表自动回滚
  }

  return (
    <>
      <ul>{optimisticItems.map(i => <li key={i.id}>{i.name}</li>)}</ul>
      <form action={addToCartAction}>
        <input name="id" />
        <input name="name" />
        <button type="submit">加入购物车</button>
      </form>
    </>
  );
}
```

**机制**：三个精确语义（官方参考原文级）：

- `set` **必须在 Action（Transition）内调用**：在 Transition 外调用会收到警告，乐观状态短暂渲染后立即回滚（没有 Transition 「托住」它）。
- 收敛目标永远是 `value`：如果 Action 把真实状态更新成了 `'c'`，收敛结果就是 `'c'` 而不是当初的乐观值 `'b'`——乐观值从不「固化」，**成功路径必须由父级在 Action 内更新真实状态**。
- updater 函数只能看到 **Transition 开始时**的状态；渲染期间调用 `set` 直接报错（Cannot update optimistic state while rendering）。

**边界与代价**：回滚是「回到旧值」，但用户已经看到过乐观值——失败提示要自己补（catch 后 toast/重试）；乐观 UI 对「写后立刻读」的接口要小心真实值与乐观值不一致的窗口。

**追问：回滚发生在请求失败的那一刻吗？** 不是。回滚发生在** Transition 结束**时：请求失败抛错后，Transition 收尾、乐观值消失——时序上紧邻，但语义上是「Transition 生命周期」而非「promise 状态」，这正是它与手写乐观更新的本质区别。

### 6.5 pending 状态的全链路

```mermaid
sequenceDiagram
    participant U as 用户提交表单
    participant A as Action（async 函数）
    participant T as Transition（React 调度）
    participant S as 服务器 / API
    U->>T: form action 触发（isPending = true）
    T->>A: 执行 Action，收到 FormData
    A->>T: 调用 useOptimistic 的 set → 乐观状态立即上屏
    A->>S: await 请求（期间 UI 可交互、乐观值保持）
    alt 成功
        S-->>A: 结果
        A->>T: 更新真实状态（父级 value）
        T->>T: 同一次渲染收敛：乐观值与真实值一致
    else 失败
        S-->>A: 抛错
        T->>T: Transition 结束 → 自动回滚到旧 value
        A->>U: 最近 Error Boundary / catch 提示
    end
    T-->>U: isPending = false
```

**结论**：pending 是全链路统一的：`useTransition` 的 `isPending`、`useActionState` 的第三个返回值、`useFormStatus` 的 `pending` 观察的都是同一件事——**包裹更新的 Transition 是否还在进行**。三者分别在「发起方」「Action 持有方」「表单后代」三个位置读同一个状态。

### 6.6 与 REST/Query 体系的分工

**结论**：Actions 管**写**的编排，Query/TanStack 管**读**的缓存，两者不是竞争关系。

| 关注点 | Actions 体系 | Query/TanStack |
| --- | --- | --- |
| 职责 | pending/乐观/回滚/表单 reset 的**状态编排** | 缓存、去重、重试、失效、后台刷新 |
| 数据来源 | 可以是 Server Action（本质是一次带序列化协议的 RPC），也可以是普通 REST 调用 | REST/GraphQL 客户端 |
| 与 Suspense | 配合点在「读」侧（`use(promise)` / `useSuspenseQuery`） | `useSuspenseQuery` 直接接管读路径 |
| 典型组合 | Server Action 提交 + 路由刷新（RSC 框架） | REST 提交 + `invalidateQueries` 重取 |

**边界与代价**：Server Action 不是「免费的后端」——它仍然是网络请求，没有缓存语义（每次调用都执行），跨请求的读写一致性仍要服务端设计兜底；REST 项目引入 `useActionState` + Query 的组合完全成立，不必为了用 Actions 迁移到 RSC。

---

## 7. React 19 的其他改变

### 7.1 ref as prop 与 forwardRef 的弃用路径

**结论**：React 19 中函数组件可以直接把 `ref` 当普通 prop 接收；**`forwardRef` 在 19.0 仍然可用、尚未弃用**——官方博客的原话是「未来版本将弃用并移除 `forwardRef`」，升级指南建议新代码直接用 ref as prop。

```jsx
// React 19：ref 就是 props.ref
function MyInput({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}
// 旧写法仍可用：forwardRef((props, ref) => ...)
```

**边界与代价**：类组件的 ref 语义不变；迁移是渐进的——库作者通常保持 `forwardRef` 写法直到官方弃用落地，业务代码新写直接用 ref prop。这与 7.2 一样属于「19 提供新写法、旧写法标记未来移除」的双轨期。

### 7.2 `<Context>` 直接作为 Provider

**结论**：`<ThemeContext value={theme}>` 取代 `<ThemeContext.Provider value={theme}>`；`Context.Provider` 写法同样被标记为未来弃用。React 19.3 进一步允许 **Server Components 直接渲染 `<Context>`**（从 `'use client'` 模块导入 context 后可直接当元素用）——原来必须包一层 Provider 组件的场景消失，对「只为了把服务端数据传给客户端树」的 context 是净减样板。

### 7.3 document metadata：title/meta/link 提升

**结论**：在任意组件里直接渲染 `<title>`、`<meta>`、`<link>`，React 会自动把它们**提升到 `<head>`**——客户端与流式 SSR 都生效。这取代了 react-helmet 一类第三方库的通用理由。

**边界与代价**：提升的是这三类「元数据」标签；`<style>` 的处理走 7.4 的样式表优先级体系。多入口重复渲染同名标签时的去重行为以官方文档为准，不要自己基于 DOM 查询做去重。

### 7.4 资源预加载 API 与样式表/异步脚本支持

**结论**：React 19 把「加载意图」变成可从组件树**声明**的东西：`prefetchDNS` / `preconnect` / `preload` / `preinit`（以及 `preinitModule`，见第 1 章注）从 `react-dom` 导入，渲染到即发出指令，而不是等 Effect 挂载后再触发。

```jsx
import { preload, preinit } from 'react-dom';

function App() {
  preload('/api/user.json', { as: 'fetch' });       // 高优先级预取数据
  preinit('/styles/theme.css', { as: 'style' });    // 提前取并插入样式
  preinit('/main.js', { as: 'script' });            // 提前取并执行脚本
  return <Dashboard />;
}
```

**机制**：配套的还有样式表 `<link rel="stylesheet" precedence="...">` 的优先级管理（渲染期间可挂起等待）与 `<script async>` 支持——这三者共同构成 19.0 博客中「样式表 / 异步脚本 / 资源预加载」三条改进，目标一致：**把资源加载时序从 Effect 里解放出来**，让 SSR 流式场景能更早发出关键资源请求。

**边界与代价**：这些 API 表达的是「意图」，不等于「保证」——网络策略、缓存头仍由服务端决定；在 Effect 里预加载的老代码迁移时要避免双重触发。

### 7.5 ref cleanup 函数

**结论**：ref 回调现在可以**返回一个清理函数**，替代旧的「依赖 React 以 `null` 回调 ref」约定；React 19 起 ref 回调**不再以 `null` 调用**。

```jsx
<input ref={(node) => {
  const conn = node ? subscribe(node) : null;
  return () => { conn?.close(); };   // cleanup：DOM 移除或 ref 变化时执行
}} />
```

**机制**：cleanup 在 DOM 移除、依赖变化时运行，语义与 Effect cleanup 对齐。与 `useEffect` 的区别（同步性、执行阶段）与迁移建议见 [Effects 与生命周期](effects-and-lifecycle.md)——带副作用的重 ref 回调从此有了规范出口，旧约定（回调里判断 null）被取代。

### 7.6 错误处理选项：onCaughtError / onUncaughtError / onRecoverableError

**结论**：`createRoot` / `hydrateRoot` 新增两个根级选项，与原有的 `onRecoverableError` 一起构成完整错误链路：

| 选项 | 捕获什么 | 典型用途 |
| --- | --- | --- |
| `onCaughtError` | 被 **Error Boundary** 捕获的错误 | boundary 内错误统一上报（此前要在每个 boundary 里手写） |
| `onUncaughtError` | 未被捕获的错误 | 全局兜底日志；配合 Owner Stack（8.1）定位组件归属 |
| `onRecoverableError` | SSR/水合期间**自动恢复**的错误 | 水合不一致的监控 |

**机制**：与 3.3 的契约串起来看，React 19 的错误路径是收敛的：Action/Transition 抛错 → 最近 Error Boundary → 根级 `onCaughtError`；未被 boundary 包住的 → `onUncaughtError`。**实践**：把这三个选项当成错误监控的统一接入点（Sentry 等的 React 19 集成走这里），业务组件里不再各自埋上报。

---

## 8. React 19.1~19.3 的新特性

### 8.1 Owner Stacks（React 19.1，2025-03-28）

**结论**：Owner Stack 是**仅开发环境**可用的堆栈，回答「**谁渲染了这个组件**」；与之相对的 Component Stack 回答「组件层级链上有什么」。19.1 提供 `captureOwnerStack()`（返回 `string | null`）。

| 维度 | Owner Stack | Component Stack |
| --- | --- | --- |
| 回答的问题 | 谁通过 JSX **直接**创建了这个组件 | 从报错点向上经过的组件层级 |
| 可用环境 | 仅开发构建（生产 `captureOwnerStack` 返回 `null`） | 生产可用（错误信息里） |
| 获取方式 | `captureOwnerStack()`：渲染、Effects、React 事件处理器、根级错误选项中可调用 | `errorInfo.componentStack` 等 |

**边界与代价**：在 `setTimeout` 回调、fetch 之后、自定义 DOM 事件处理器里调用会拿到 `null`（不在 React 控制的执行流中）；生产构建里 `captureOwnerStack` 是 `undefined`，命名空间导入时需条件访问。

**实践**：典型用法是增强自研错误面板/给 `console.error` 打补丁补 Owner Stack——生产排查仍靠 Component Stack + Source Map。

### 8.2 `<Activity/>`（React 19.2，2025-10-01）：受控的保活

**结论**：`<Activity mode="visible" | "hidden">` 让你「隐藏并恢复」子树的 UI 与内部状态——**官方提供的 keep-alive 原语**，替代 `{isVisible && <Page />}` 的卸载式写法。

```jsx
<Activity mode={activeTab === 'home' ? 'visible' : 'hidden'}>
  <Home />
</Activity>
```

**机制**（官方参考原文级）：`hidden` 模式下，React 用 `display: "none"` 视觉隐藏 children、**销毁（清理）它们的所有 Effects**、**保留状态与 DOM**，并且隐藏子树仍响应 props 重渲染、只是优先级更低（延迟到空闲）；`visible` 时恢复状态、重建 Effects。初始渲染即 hidden 的边界构成**预渲染**：children 会被渲染（低优先级、不挂 Effects），可提前加载代码与 `use()` 可感知的数据——注意 Effect 里发起的请求依然不被感知。

**与两种手工方案的对比**：

| 维度 | `{visible && <Page/>}` 卸载 | 手动 `display: none` | `<Activity hidden>` |
| --- | --- | --- | --- |
| React 状态 | 丢失 | 保留 | 保留 |
| DOM | 销毁重建 | 保留 | 保留 |
| Effects | 卸载 | **继续运行**（定时器/订阅照跑） | **清理**，visible 时重建 |
| 更新优先级 | — | 与可见内容相同 | 低于可见内容 |
| 预渲染 / 选择性水合 | 无 | 无 | 支持（边界天然划分独立水合单元） |

**边界与代价**：官方建议「概念上把 hidden 当成已卸载」来写清理逻辑——隐藏不会带走 DOM 上的副作用：`<video>`/`<audio>` 会继续播，要用 `useLayoutEffect` 的 cleanup 暂停（用 layout effect 是因为清理与「视觉隐藏」绑定，普通 effect 可能被重新挂起的 Suspense 或 View Transition 推迟）；只返回文本的组件在 hidden 时**不产出任何 DOM**。19.3 补齐了两处：Activity 兼容 Flight（RSC 流）；在 `<ViewTransition>` 内显隐会触发 enter/exit 动画。

**实践/追问**：适用场景——返回导航保留输入与滚动、tab 草稿不丢、预渲染下一个可能去往的页面、借助边界划分加速选择性水合。

### 8.3 useEffectEvent 稳定（React 19.2）：事件逻辑与响应性分离

**结论**：`useEffectEvent` 把「Effect 内部触发的、**非响应式**的逻辑」拆出去：这些函数总是读到**最新**的 props/state，且**不进入 Effect 依赖数组**——Effect 不再因为引用了 `theme` 这类非响应式值而反复重连。

```jsx
function ChatRoom({ roomId, theme }) {
  const onConnected = useEffectEvent(() => {
    showNotification('Connected!', theme);   // 永远读到最新 theme
  });

  useEffect(() => {
    const conn = createConnection(serverUrl, roomId);
    conn.on('connected', onConnected);
    conn.connect();
    return () => conn.disconnect();
  }, [roomId]);   // ✅ theme 不需要进依赖数组
}
```

**机制与边界**：Effect Event 只能被**定义它的同一个组件或 Hook 里**的 Effect 调用（lint 强制）；不能放进依赖数组（需配合最新版 eslint-plugin-react-hooks）；官方明确反对用它「消灭 lint 报错」——判断标准是这段逻辑是不是概念上的「事件」。它与 7.5 的 ref cleanup、与受控输入的关系等完整展开见 [Effects 与生命周期](effects-and-lifecycle.md)。

### 8.4 Partial Pre-rendering、Performance Tracks 与 cacheSignal（React 19.2）

**结论**：19.2 对服务端与工具链补了三块：静态壳预渲染、渲染可观测性、请求作用域缓存的终止信号。

- **Partial Pre-rendering**：先 `prerender` 出静态部分（prelude）与 postponed 状态（可存 CDN），请求到达时 `resume` 恢复动态部分继续流式渲染。新 API：`resume` / `resumeToPipeableStream`（react-dom/server）、`resumeAndPrerender` / `resumeAndPrerenderToNodeStream`（react-dom/static）。定位：19.2 官方发布、面向框架集成的 API（官方未标 experimental），框架侧由 Next.js cacheComponents 落地；RSC 流式渲染的整体机制见 [SSR 与 Server Components](ssr-and-server-components.md)。
- **Performance Tracks**：Chrome DevTools 性能面板的 React 自定义轨道——**Scheduler ⚛**（各优先级在做什么：blocking vs transition、渲染何时发生、何时被更高优先级阻塞、何时在等绘制）与 **Components ⚛**（正在渲染/跑 Effects 的组件树，带 Mount/Blocked 标签）。排查并发特性问题的第一手段：transition「没生效」先看 Scheduler 轨道。
- **`cacheSignal`（仅 RSC）**：返回请求作用域 `cache()` 生命周期结束（渲染完成、中止或失败）的 AbortSignal，让服务端 fetch 能及时 abort，避免渲染已作废而请求还在跑。

### 8.5 `<ViewTransition/>`（React 19.3 稳定）：并发更新驱动的动画

**结论**：`<ViewTransition>` 把浏览器 View Transition API 接进并发渲染：**只有被标记为 Transition 的更新**才会触发动画——`startTransition` 内的更新、Suspense reveal、`useDeferredValue` 的更新；紧急更新永远直接呈现、不动画。19.3 由实验转稳定（2025 年曾以实验 API 分享）。

```jsx
import { ViewTransition, useState, startTransition } from 'react';

function Component() {
  const [showItem, setShowItem] = useState(false);
  return (
    <>
      {showItem && (
        <ViewTransition>
          <Video />
        </ViewTransition>
      )}
      <button onClick={() => startTransition(() => setShowItem(p => !p))}>
        {showItem ? '➖' : '➕'}
      </button>
    </>
  );
}
```

**机制**：React 按树的变化自动选择四种动画：

| 动画 | 触发 |
| --- | --- |
| `enter` | `<ViewTransition>` 被添加 |
| `exit` | `<ViewTransition>` 被移除 |
| `update` | 子内容样式/内容变化 |
| `share` | 命名（`name`）的 `<ViewTransition>` 一处移除、另一处添加 |

配套 API：`addTransitionType`（在 `startTransition` 内标记更新原因，如轮播的 `'next'` / `'previous'`，同一状态变化可配不同动画）；props 上可用字符串或「TransitionType → 类名」对象定制 `enter`/`exit`/`update`/`default` 的 CSS（`::view-transition-new(...)`）；`onEnter`/`onExit`/`onShare`/`onUpdate` 事件挂 Web Animations API 做命令式动画；默认行为是平滑 cross-fade。与 Suspense 的官方推荐姿势：fallback **立即出现不动画**、fallback→内容用 `update` 动画、非挂起内容立即出现——防缓存内容过度动画的写法是 `<ViewTransition update="auto" default="none">`。

**边界与代价**：目前**仅 DOM 平台**（React Native 等支持进行中）；enter/exit 动画要求 `<ViewTransition>` 是其子树中**第一个渲染的东西**（在任何 DOM 节点之前）；`name` 全局同一时刻必须唯一；自行检查 `prefers-reduced-motion` 尊重系统设置。

### 8.6 Fragment Refs（React 19.3 稳定）

**结论**：`<Fragment>` 可以直接接 `ref`，拿到 `FragmentInstance`——对「一组兄弟 DOM」做 focus、事件、观察器、测量等操作，**不添加任何包装 DOM**，也不要求子组件转发 ref。

```jsx
import { Fragment, useRef } from 'react';

function Toolbar() {
  const actionsRef = useRef(null);
  return (
    <Fragment ref={actionsRef}>
      <button>保存</button>
      <button>预览</button>
      <button>发布</button>
    </Fragment>
  );
  // actionsRef.current.focus() 等操作整组节点
}
```

**机制**：`FragmentInstance` 的方法面（19.3 发布博客列出的完整清单）：

| 方法 | 行为 |
| --- | --- |
| `addEventListener` / `removeEventListener` / `dispatchEvent` | 管理第一层子节点的事件 |
| `focus` / `focusLast` / `blur` | 按深度优先顺序管理嵌套子节点的焦点 |
| `observeUsing` / `unobserveUsing` | 接入 `IntersectionObserver` / `ResizeObserver` |
| `getClientRects` / `getRootNode` / `compareDocumentPosition` / `scrollIntoView` | 测量与滚动 |

**边界与代价**：**简写 `<>...</>` 不能接 ref**，必须显式写 `<Fragment>`；事件只覆盖第一层子节点，焦点按深度优先遍历。解决的老问题：「只为挂个 ref 而加一层 `<div>`」会破坏布局与兄弟选择器；子组件不暴露 ref 时原本无解。Fragment 与 JSX 的关系见 [JSX 与虚拟 DOM](jsx-and-virtual-dom.md)。

### 8.7 `browser()`、Trusted Types 与 19.3 其他变化

**结论**：19.3 的两个「小而准」的补丁：

- **`browser()`**（来自 `react-dom`）：`use(browser())` 让组件**只在浏览器渲染**——服务端渲染时触发最近 Suspense（fallback 进入 HTML），客户端水合后不挂起。取代 `typeof window !== 'undefined'` 与 `useState + useEffect` 的 mounted 模式。硬性约束：服务端必须有 Suspense 边界（否则 SSR 失败）；RSC 应用中须在 Client Component 里调用；与其他 `use` 一样可条件调用。
- **Trusted Types**：CSP `require-trusted-types-for 'script'` 场景下，React 不再把 `TrustedHTML` / `TrustedScript` / `TrustedScriptURL` 值强转为字符串，**原样透传**给 DOM——此前 `'' + value` 会把受信对象打回字符串、被浏览器策略拒绝。行为变更，无新 API。

**其他值得知道的 19.3 变化**：多个 Transition 独立渲染（慢的 Transition 不再阻塞无关的，对应 3.1 的旧限制）；水合阶段 Strict Mode 双调用 Effects（与客户端根一致）；`Error.cause` / `AggregateError.errors` 随 RSC 传输到客户端；`useActionState` 错误信息从 "form state" 更名为 "action state"。

---

## 9. React Compiler 概述

**结论**：React Compiler 是**构建期**的自动 memoization 工具，v1.0 于 2025-10-07 GA；日常代码中手写 `useMemo` / `useCallback` / `React.memo` 的理由大幅收窄，兼容 React 17+（低于 19 需配套 `react-compiler-runtime`）。

**机制**：

- 编译器静态分析组件与 Hook 的数据流，在产物中按需插入缓存——等价于自动化的 memo 三件套，且粒度更细（官方示例：连 early return **之后**计算的值都能覆盖，这是 Hook 语法上做不到的）。
- 对无法静态论证的代码（渲染期可变性、动态属性访问等）**保守 bail out**：跳过该组件的优化而不是产出错误结果。
- lint 规则并入 `eslint-plugin-react-hooks`（v6 起 flat config 的 recommended 预设带 Compiler 规则）；逃生舱是 `'use no memo'` 指令。

**边界与代价**：编译器的全部收益建立在 **Rules of React（纯函数渲染）** 之上——历史上「碰巧没坏」的可变对象、不稳定引用，开启后会变成真 bug；DevTools 的 Memo 徽标只说明组件被编译器**处理过**，不代表优化成功。官方口径的收益（Quest Store 初次加载与页面切换至多 12% 改善）是 Meta 内部数据，「结果因应用而异」，必须自己量。

**实践**：迁移顺序官方建议为「先上 lint 规则 → 开编译 → 审计第三方库（内部可变性的库是重灾区）」；手动 memo 从日常手段降级为逃生舱。机制细节与度量方法见 [性能优化](performance-optimization.md)。

---

## 10. 边界与代价：什么时候不该用并发特性

### 10.1 不受益的场景

| 场景 | 为什么不受益 | 该用什么 |
| --- | --- | --- |
| 全同步的小应用（渲染毫秒级完成，无 lazy、无数据获取） | Transition 的两个收益源（可中断、保住已显示内容）都无从发挥，只剩「紧急/非紧急」的心智负担 | 直接 setState |
| 受控输入 | Transition 禁止包裹受控输入 | 紧急更新 |
| 静态营销页、无流式数据 | Suspense 无内容可协调 | 按 4.5 评估再上 |
| 复杂同步编排（已有 RxJS/状态机体系） | Actions 解决的是「写」的 UI 编排，不是流程编排 | 维持现有方案 |

### 10.2 成本账

| 阶段 | 成本 |
| --- | --- |
| 心智 | 「紧急 vs 非紧急」成为新的代码审查维度；deferred value 需要理解「两版渲染」 |
| 运行时 | deferred value 多渲染一版（memo 化才划算）；作废重试的渲染工作 |
| 排查 | 揭示节奏（300ms 批量）、SSR 批量 reveal、水合时 Strict Mode 双 Effects 都会让「时序类 bug」更隐蔽——先看 Performance Tracks（8.4）再猜 |
| 生态 | 旧版直接操作 DOM/滚动/焦点的库可能与并发模式失配，需逐一验证 |

**一句话判断**：并发特性优化的是**响应性与加载协调**，不是吞吐与首屏。先用 Performance Tracks / INP 量出「哪里慢、慢在调度还是计算」，再决定上哪一层——能主动说「这个页面不需要」和能说「这里该用」同样值钱。

---

## 11. 高频追问集

**Q1：startTransition 里抛错怎么处理？**
期望答案：传给 `startTransition` 的函数同步抛错或返回 rejected Promise，都会命中**最近 Error Boundary** 的 fallback；`react` 包导出的独立 `startTransition` 不关联组件，其错误无法被 boundary 处理。生产选择两条路：让错误冒泡给 boundary（整块 UI 兜底），或在 Action 内 try/catch 转成 UI 状态（局部提示）——前者省事后者可控，按错误的影响面选。

**Q2：useDeferredValue 传入新对象为什么失效？**
期望答案：每次渲染传入新引用（如 `useDeferredValue({ query })`），React 视为「值已变化」，立即重渲染，后台渲染与「旧值先行」语义无从谈起。修法：deferred 的值必须是**稳定引用**（基础类型或 memo 过的对象）；同时收益只在 `memo` 化的子组件上兑现，同一组件内的重计算要交给 `useMemo`。

**Q3：Activity 和 keep-alive 是什么关系？**
期望答案：`<Activity hidden>` 就是 React 官方的 keep-alive 原语，但语义比「不销毁」精细：状态与 DOM 保留（`display: none`），**Effects 被清理**（订阅/定时器暂停，visible 时重建），隐藏子树的重渲染被降级到空闲。对照 Vue 的 `<keep-alive>`（activated/deactivated 钩子）可类比哲学、不可类比 API。DOM 上的副作用（video 播放等）不随隐藏消失，需要 cleanup 显式处理。

**Q4：useOptimistic 的回滚时机？**
期望答案：**Transition 结束时**，不是请求失败的那一刻——语义上是乐观状态的存活期等于包裹它的 Transition。Transition 结束时乐观值与真实 `value` 同一次渲染收敛：成功（父级更新了 value）收敛到新值；失败（value 未变）即自动回滚。`set` 必须在 Action 内调用，乐观值从不固化。

**Q5：什么时候不该用并发特性？**
期望答案：全同步的小应用（渲染毫秒级、无 lazy/数据获取）——可中断与保住已显示内容两个收益源都不存在，只剩心智成本；受控输入禁用 transition；静态页面没有 Suspense 可协调。并发优化的是响应性与加载协调，不是吞吐；先测量（Performance Tracks/INP）再引入。

**Q6：use() 为什么能在条件语句里调用？**
期望答案：官方定义它「不是 Hook」：普通 Hook 靠调用顺序绑定 fiber 状态槽，条件调用会错位；`use` 不占顺序槽位，绑定的是资源本身（promise 实例/context），就绪读值、未就绪挂起，与调用次序无关。约束：必须在组件或 Hook 内调用、不能包 try-catch、不要依据 promise 的结果条件调用。

**Q7：Suspense fallback 闪一下又回来是怎么回事？**
期望答案：三种典型成因：已显示内容再次挂起且更新是紧急的（fallback 立即回来——transition 更新会保住它）；300ms 揭示节奏内的批量揭示让个别边界短暂露出又统一替换；fallback 自身挂起时会切到父边界。排查顺序：确认更新是否在 startTransition 里 → 检查边界粒度 → 看是否触发了新的数据请求。

**Q8：forwardRef 现在还能用吗？**
期望答案：React 19 中仍可用、**尚未弃用**——官方博客明确「未来版本将弃用并移除」。19 的推荐写法是 ref 直接作为 prop 接收；库作者保持兼容写法直到弃用落地，业务新代码直接用新写法。`<Context.Provider>` 同理（新写法 `<Context value>`）。

**Q9：`<form action>` 的渐进增强靠什么实现？**
期望答案：只有当 action 是 **Server Function**（`'use server'`）时成立：React 渲染时附带隐藏字段，JS 未加载/禁用时浏览器按原生表单 POST 完成提交，水合前提交的返回值（经 `useActionState`）也能出现在服务端响应里。普通浏览器函数 action 没有这个能力——必须等 JS 加载。

**Q10：ViewTransition 为什么只在 startTransition/Suspense/useDeferredValue 里动画？**
期望答案：设计自洽：动画属于「非紧急结果」的呈现，紧急更新（输入、点击回显）必须立即反映、不能等动画帧。ViewTransition 恰好复用了并发渲染的「非紧急」判定，而不是另造一套触发条件——这也是它 19.3 才稳定的原因之一：需要与 transition 调度、Suspense reveal、SSR 批量 reveal 全部对齐。

---

## 12. 参考资料

**官方博客（版本归属的权威来源）**

- React v18.0（npm 2022-03-08，博客 2022-03-29）：<https://react.dev/blog/2022/03/29/react-v18>
- React v19（2024-12-05）：<https://react.dev/blog/2024/12/05/react-19>
- React 19.1 发布说明（v19.1.0，2025-03-28）：<https://github.com/facebook/react/releases/tag/v19.1.0>
- React 19.2（2025-10-01）：<https://react.dev/blog/2025/10/01/react-19-2>
- React Compiler v1.0（2025-10-07）：<https://react.dev/blog/2025/10/07/react-compiler-1>
- React 19.3（2026-09-09）：<https://react.dev/blog/2026/09/09/react-19-3>

**API 参考（本文行为细节的核实来源）**

- `use`：<https://react.dev/reference/react/use>
- `<Suspense>`：<https://react.dev/reference/react/Suspense>
- `useTransition`：<https://react.dev/reference/react/useTransition>
- `useDeferredValue`：<https://react.dev/reference/react/useDeferredValue>
- `useActionState` / `useOptimistic` / `useFormStatus`：<https://react.dev/reference/react/useActionState> · <https://react.dev/reference/react/useOptimistic> · <https://react.dev/reference/react/useFormStatus>
- `<Activity>` / `<ViewTransition>` / `<Fragment>`：<https://react.dev/reference/react/Activity> · <https://react.dev/reference/react/ViewTransition> · <https://react.dev/reference/react/Fragment>
- `<form>` / `browser` / `captureOwnerStack`：<https://react.dev/reference/react-dom/components/form> · <https://react.dev/reference/react-dom/browser> · <https://react.dev/reference/react/captureOwnerStack>
- 资源预加载（preload/preinit）： <https://react.dev/reference/react-dom/preload> · <https://react.dev/reference/react-dom/preinit>
- React 19 Upgrade Guide：<https://react.dev/blog/2024/04/25/react-19-upgrade-guide>

**源码锚点**（facebook/react 仓库，包内路径）

- `packages/react-reconciler/src/ReactFiberWorkLoop.js`：`performConcurrentWorkOnRoot` —— 并发渲染入口，可中断渲染循环
- `packages/react-reconciler/src/ReactFiberHooks.js`：`renderWithHooks` 与 `use` 的实现 —— Hook 顺序绑定 vs `use` 的资源绑定
- `packages/react-reconciler/src/ReactFiberBeginWork.js`：`beginWork` 与 Offscreen/Activity 处理（Activity 内部即 Offscreen fiber，19.3 changelog 中错误信息仍引用内部 `<Offscreen>` 类型）
- `packages/scheduler/src/Scheduler.js`：优先级调度与时间切片

**兄弟专题**

- [React 常见面试题总结](summary.md) · [Fiber 架构](fiber-architecture.md) · [Hooks 机制](hooks-mechanics.md) · [Effects 与生命周期](effects-and-lifecycle.md) · [性能优化](performance-optimization.md) · [SSR 与 Server Components](ssr-and-server-components.md) · [事件系统与表单](event-system-and-forms.md) · [JSX 与虚拟 DOM](jsx-and-virtual-dom.md) · [状态管理](state-management.md)

---

## 附：一页速记

**并发底座（React 18，2022-03）**
1. 并发渲染 = 可中断渲染 + 优先级；优化**响应性**（输入永远插队），不减少总工作量。
2. 紧急更新：输入/点击；过渡更新：结果呈现。受控输入永远紧急。

**Transition 与 DeferredValue**
3. `startTransition(fn)`：fn 同步区间的更新降级；await 后要再包一层；抛错 → 最近 Error Boundary；19 起支持 async（= Action）。
4. `useDeferredValue(value)`：先旧值立即渲染，再新值后台渲染；跟随渲染节拍、无固定延迟；与 debounce 正交（网络节流用 debounce）。
5. 失效场景：传新引用立即重渲染；收益只落在 memo 化的子组件上。

**Suspense**
6. 激活源：lazy、`use(promise)`、precedence 样式表、流式 SSR、（ViewTransition 下的）img/字体；不感知 Effect 里的 fetch。
7. 最近边界生效；边界粒度 = 期望的加载序列粒度；揭示至多每 300ms 一次；transition 保住已显示内容。
8. `revealOrder` 是实验性 `<SuspenseList>` 的 API，稳定版 `<Suspense>` 没有（截至 19.3）。

**use()（19.0）**
9. 读 promise/context；「不是 Hook」：不占顺序槽位、可条件调用；promise 必须缓存、不能 try-catch、rejected 走 Error Boundary。
10. Server Component 可 async，Client Component 用 `use`；promise 可从服务端直传客户端、在树深处解包。

**Actions（19.0）**
11. `<form action={fn}>`：非受控、FormData、Transition 内执行、成功自动 reset、错误进 Error Boundary；Server Function 才有渐进增强（无 JS 可提交）。
12. `useActionState` 管返回值 + pending；`useFormStatus`（react-dom）让 form 内后代读 pending；pending 三处同源。
13. `useOptimistic`：乐观状态存活期 = Transition；结束即与 value 同渲染收敛；失败 = value 未变 = 自动回滚；set 必须在 Action 内。

**React 19 其他**
14. ref 直接作为 prop（forwardRef 19.0 未弃用、未来移除）；`<Context value>` 取代 Provider；`<title>/<meta>/<link>` 自动提升 head。
15. 资源 API：prefetchDNS/preconnect/preload/preinit（+preinitModule）；ref 回调返回 cleanup、不再以 null 调用。
16. 根级错误三选项：onCaughtError（boundary 捕获）/ onUncaughtError（未捕获）/ onRecoverableError（水合恢复）。

**19.1~19.3**
17. 19.1：Owner Stacks / `captureOwnerStack`（仅开发环境，答「谁渲染了它」）。
18. 19.2：`<Activity>`（hidden = display:none + 清理 Effects + 保状态 + 低优先级，官方 keep-alive）；`useEffectEvent` 稳定（非响应式事件逻辑、不进依赖数组）；SSR Suspense 批量 reveal；Partial Pre-rendering（官方发布、面向框架集成，Next.js cacheComponents 落地）；Performance Tracks；`cacheSignal`（RSC）。
19. 19.3：`<ViewTransition>` 稳定（enter/exit/update/share，仅 Transition 类更新动画，DOM 平台 only）；Fragment Refs 稳定（`FragmentInstance`：focus/事件/observer/测量）；`browser()`（服务端挂起给 Suspense）；Trusted Types 透传；Server Components 可直接渲染 `<Context>`。
20. Compiler v1.0（2025-10-07）：构建期自动 memoization，违反 Rules of React 的代码被保守跳过；手动 memo 降级为逃生舱。

**一句话**
> 并发渲染改变了「什么时候慢」，React 19 改变了「谁负责等」——把 pending、乐观、回滚、保活、动画全部收进调度器的语义里；理解每条 API 背后那同一个 Transition 生命周期，这一族特性就只剩一张表。
