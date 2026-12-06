# React 常见面试题总结

> 一句话概括：React 面试考的从来不是"背 API"，而是"你能不能为 **UI=f(state) + Fiber 可中断渲染**这套模型说清楚它**如何工作、在哪里会失效、代价是什么**"。

预计阅读时间：大约 85 分钟

本文按面试真实提问顺序组织：基础认知 → JSX 与虚拟 DOM → Fiber 与渲染流程 → Diff 与 key → 组件与通信 → Hooks 用法与原理 → useEffect 与副作用 → 性能优化 → 事件系统与表单 → 状态管理 → 并发特性与 React 19 → SSR 与 RSC → 工程踩坑与场景设计 → 版本演进 → 快问快答。每题给出**一句话结论 + 展开要点 + 追问方向**，机制深挖交给对应专题（相对链接），方便临场组织语言。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"setState 是异步的吗"，答"是异步的"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> setState **不是异步 API，是调度语义**：调用后更新进入该 Hook 的更新队列（update queue），React 把这次重渲染作为一个调度任务排入优先级队列，当前代码同步执行完、任务被调度时才真正开始 render——所以"看起来异步"。**React 18 起所有场景自动批处理**（promise、setTimeout、原生事件里多次 setState 合并为一次渲染），此前只有 React 事件处理器内批处理；要立即同步渲染用 `flushSync` 显式退出。我们做过表单联动：一个 onChange 里连续 set 三个状态，必须理解它们合并成一次渲染，否则会以为中间状态能被读到——读到的永远是本轮闭包里的旧快照，要拿最新值就用函数式更新 `setX(prev => ...)`。

同一套四段式也适用于"为什么不能在条件语句里写 Hooks"：① 结论——Hook 链表按调用顺序索引；② 机制——`renderWithHooks` 里 `workInProgressHook` 指针沿链表前移，每个 Hook 占一个固定槽位；③ 边界——条件调用导致槽位错位，读到别的 Hook 的状态，React 只能在开发期报错兜底；④ 实践——`eslint-plugin-react-hooks` 强制开启，代码评审把它当硬规则。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | useState/useEffect 怎么写、key 是什么 | 熟悉常用 Hook 与组件写法 |
| 懂不懂原理 | 为什么不能条件调用 Hooks、diff 怎么跑 | 能讲清 Fiber、Hook 链表、两轮循环 |
| 能不能扛事 | 长列表卡了怎么查、Effect 死循环怎么排查 | 有排查思路和工程预案 |
| 有没有判断力 | 这个页面要不要上 RSC、该不该引状态库 | 能说"不该用"的理由 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.1~2.2、4.3、5.1、6.1~6.4、7.1~7.2、15 快问快答 |
| 中级（1~3 年） | 3、4.1~4.2、5.2~5.4、6.5、7.3~7.4、8.1~8.3、9、11.1~11.2 |
| 高级（3 年+） | 3.3~3.4、8.4~8.5、10、11 全部、12 全部、13 |
| 选型/架构 | 1.4、8.5、10.4、12.1、12.3~12.4、14，重点看每节的"边界"段落 |

### 0.4 本主题专题目录

本主题按「一份总结 + 若干专题」组织，本文给结论与展开要点，机制深挖见下表：

| 文档 | 内容 |
| --- | --- |
| [JSX 本质与虚拟 DOM](jsx-and-virtual-dom.md) | JSX 编译产物与 jsx-runtime、ReactElement 结构与 `$$typeof`、虚拟 DOM 是什么与不是什么 |
| [Fiber 架构与渲染调度](fiber-architecture.md) | Fiber 节点结构与双缓冲、render/commit 两阶段源码走读、lanes 优先级与时间切片 |
| [Diff 算法与 key](diff-and-keys.md) | 三大 diff 策略、单节点与多节点两轮循环源码、key 与 index 反例逐个分析 |
| [Hooks 机制与 setState 调度](hooks-mechanics.md) | Hook 链表与调用顺序、useState 批处理与函数式更新源码、setState 的调度语义 |
| [useEffect 与副作用管理详解](effects-and-lifecycle.md) | 三种 Effect 执行时机与调度、依赖数组与 stale closure、cleanup 与死循环排查、"你可能不需要 Effect" |
| [React 性能优化：从 bailout 到 Compiler](performance-optimization.md) | memo 三件套与 bailout 失效清单、Context 拆分、不可变性代价、React Compiler v1.0 |
| [事件系统与受控表单](event-system-and-forms.md) | 合成事件与委托位置演进、事件优先级、stopPropagation 语义、受控/非受控边界 |
| [组件通信与设计模式](component-patterns.md) | 通信方式全表、HOC/render props/Hook 演进、ErrorBoundary、Portal、lazy 与代码分割 |
| [React 状态管理与选型](state-management.md) | useSyncExternalStore 契约、Redux/RTK 原理、Zustand/Jotai 机制、TanStack Query、选型决策 |
| [React 19 与并发特性](react19-and-concurrency.md) | useTransition/useDeferredValue、Suspense 协调、use()、Actions、Activity/ViewTransition |
| [SSR 与 Server Components](ssr-and-server-components.md) | SSR/SSG/ISR 全景、水合与 mismatch、RSC 心智模型、Server Actions、Next.js App Router |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

### 0.5 本文目录

1. 基础认知
2. JSX 与虚拟 DOM
3. Fiber 与渲染流程
4. Diff 与 key
5. 组件与通信
6. Hooks 用法与原理
7. useEffect 与副作用
8. 性能优化
9. 事件系统与表单
10. 状态管理
11. 并发特性与 React 19
12. SSR 与 RSC
13. 工程踩坑与场景设计
14. 版本演进时间线（16 → 17 → 18 → 19 → 19.3）
15. 快问快答 40 题
16. 面试答题模板与反问
17. 参考资料

---

## 1. 基础认知

### 1.1 React 是什么

**结论**：React 是一个以 **声明式 UI（UI=f(state)）** 和 **组件化** 为核心的**用户界面库**，它只负责两件事：根据状态计算出 UI 描述，以及把这个描述高效地落到宿主环境（DOM、Native、SSR 字符串）。

三个关键词各自对应一片考点：

| 特征 | 含义 | 引出的面试题 |
| --- | --- | --- |
| 声明式 | 描述"UI 在给定状态下长什么样"，不手写"从上一个状态怎么变过去" | 虚拟 DOM、diff、不可变更新 |
| 组件化 | UI 由组件树组成，状态沿树单向流动 | 通信方式、状态提升、Context |
| 跨平台 | 核心只产出"UI 描述"，宿主渲染由 renderer 决定 | Fiber 架构、React Native、RSC |

**React 是库不是框架**：路由、数据获取、状态管理都是生态的事（React Router、TanStack Query、Redux）。这个定位也是 React 19 转向"框架优先"（把 RSC/Actions 交给 Next.js 这类框架承载）的背景。

**追问：React 为什么大？** 因为它自带一层虚拟 DOM 抽象与运行时调度（Fiber），而 Vue/Svelte 的编译时方案能把更多工作移出运行时——这是第 1.4 节对比的主线。

### 1.2 UI=f(state)：声明式心智模型

**结论**：React 的核心约定是 **UI 是状态的纯函数**——同样的 props/state 必须渲染出同样的输出；开发者只声明"状态对应的视图"，状态的流转与 UI 的更新交给 React。

由此推出三条硬规则，违反任何一条都会成为面试题：

- **渲染必须是纯函数**：render 过程里不能改外部变量、不能直接操作 DOM、不能发请求——副作用全部收敛到 Effect（见第 7 章）；
- **状态不可变更新**：不直接改对象/数组，而是返回新引用——React 用 `Object.is` 比较，引用没变就跳过更新；
- **Props 向下、事件向上**：数据单向流动，"双向绑定"是受控组件模拟出来的（见 9.3）。

**追问：渲染期间能发请求吗？** 不能。render 要可重入、可中断、可丢弃（并发渲染下可能跑多次），有副作用的代码在丢弃重来时会重复执行。这是"渲染必须纯"的根本原因，也是 StrictMode 开发期双执行检测的依据。

### 1.3 渲染两阶段总览

**结论**：一次更新分为 **render 阶段**（可中断，计算变化）与 **commit 阶段**（同步不可中断，执行 DOM 变更），中间隔着"是否有更高优先级更新进来"的判断。

```mermaid
flowchart LR
    A["触发更新<br/>setState / useReducer 等"] --> B["调度：按优先级入队<br/>lanes 模型"]
    B --> C["render 阶段（可中断）<br/>beginWork 自上而下构建新 Fiber 树<br/>completeWork 冒泡聚合 subtreeFlags"]
    C --> D{"被更高优先级<br/>打断？"}
    D -- 是 --> B
    D -- 否 --> E["commit 阶段（同步）<br/>mutation：操作 DOM<br/>layout：useLayoutEffect<br/>paint 后：passive useEffect"]
    E --> F["浏览器绘制"]
```

- **render 可中断**：因为只是"算出新的 Fiber 树"，丢弃重来没有副作用；
- **commit 不可中断**：因为 DOM 已经改了一半，中断会出现"改了一半的 UI"，用户直接看到破图；
- 副作用（Effect）不在 commit 的 mutation 段执行，`useEffect` 被推迟到 paint 之后异步调度，`useLayoutEffect` 在 paint 前同步执行（见 7.1）。

这条总览是第 3、7、11 章的地图：Fiber 讲数据结构，Effect 讲时机，并发讲调度策略。

### 1.4 React 与 Vue / Svelte 的取舍

**结论**：三者都实现了声明式 UI，分歧在**"变化如何被感知、更新粒度多大、编译时做多少事"**——React 选了运行时 + 不可变 + 全量子树 diff，Vue 选了响应式依赖追踪 + 编译时优化，Svelte 把框架本身编译掉。

| 维度 | React | Vue 3 | Svelte 5 |
| --- | --- | --- | --- |
| 感知变化 | 显式 setState，不可变比较 | Proxy 自动追踪依赖 | 编译期响应式（runes 信号） |
| 更新粒度 | 默认自组件根向下全量子树 | 组件级 diff + 依赖精准更新 | 信号粒度，精确到表达式 |
| Virtual DOM | 有（Fiber 树） | 有（编译时做 patch flag 优化，跳过静态节点） | 无（编译成直接更新 DOM 的代码） |
| 运行时开销 | 最大（调度、diff、GC） | 中 | 最小 |
| 心智负担 | 不可变 + 防 stale closure | 双向绑定 + 响应式规则 | 接近原生 JS |
| 生态位 | 生态最全、跨平台（RN/RSC） | 模板表达力强、上手快 | 极致体积与性能 |

React 的取舍逻辑：**把"什么变了"这个难题交给运行时的 diff 与调度**，换来不可变模型的简单可预测——这对并发渲染（可中断、可丢弃重来）和大规模团队协作是刚需。代价是**天然多渲染、依赖 memo 或 React Compiler 兜底**（见第 8 章）。

**追问：React 为什么不学 Svelte 做编译时？** 部分做了——React Compiler（2025-10 v1.0）就是编译期自动 memo；但"完全编译时"与 React 的运行时并发调度模型冲突：可中断渲染需要在运行时保留 Fiber 结构与优先级队列。

### 1.5 class 组件还要学吗

**结论**：Hooks（React 16.8，2019-02）是现在的标准写法，新代码一律函数组件；但面试仍会考 class 生命周期映射、ErrorBoundary（目前仍必须用 class 写）与"为什么转向 Hooks"。

| class 生命周期 | 函数组件对应 |
| --- | --- |
| componentDidMount + componentDidUpdate + componentWillUnmount | useEffect |
| getSnapshotBeforeUpdate + componentDidUpdate | useLayoutEffect |
| shouldComponentUpdate | React.memo |
| componentDidCatch | ErrorBoundary（仍需 class）或 root 的 onCaughtError（React 19） |
| getDerivedStateFromProps / state | 渲染期间直接计算 + useMemo（官方已不推荐"从 props 派生 state"） |

**为什么转向 Hooks**：① 逻辑复用从 HOC/render props 的嵌套地狱变成自定义 Hook 的平铺组合；② 相关逻辑内聚（生命周期把同一关注点拆散到多个方法）；③ class 的 this 语义与代码压缩优化不友好。React 19 起 `ref` 成为普通 prop——`forwardRef` 未在 19.0 移除，官方参考页已加 Deprecated 徽标，原话是"将在未来版本弃用并移除"——API 在持续向函数组件收敛。

---

## 2. JSX 与虚拟 DOM

### 2.1 JSX 的本质

**结论**：JSX 是**语法糖**，Babel/SWC 把它编译成对 jsx 运行时函数的调用，**运行时不存在"JSX"这个东西**，只有 JS 对象（ReactElement）。

| 编译方案 | 版本归属 | 编译产物 |
| --- | --- | --- |
| `React.createElement` | React 17 之前唯一方案 | `React.createElement(Comp, props, ...children)`，需手动 `import React` |
| 自动 JSX transform（`react/jsx-runtime`） | **React 17（2020-10）引入**，React 19 起强制要求 | `jsx(Comp, props, key)` / `jsxs(...)`，无需导入 React，包体积更小、编译更快 |

**追问：JSX 和模板语言（Vue template）谁更有表达力？** JSX 是完整的 JS 表达式能力（map、三元、函数调用随便用），代价是"没有约束就写出难 diff 的结构"；模板的约束换来编译时可静态分析（Vue 的 patch flag、 hoisting）。这是两种设计哲学的直接体现。

### 2.2 ReactElement 结构

**结论**：`jsx()` 返回一个**描述 UI 的普通 JS 对象**，不含任何 DOM 引用；React 拿着它去和上一棵 Fiber 树做 diff，再决定怎么操作 DOM。

```js
// <div className="a" onClick={f}>text</div> 编译后近似：
{
  $$typeof: Symbol.for('react.transitional.element'),  // 防注入标记（JSON 对象没有这个 Symbol）；React 16~18 为 Symbol.for('react.element')，控制台显示 Symbol(react.element)
  type: 'div',                      // 宿主标签字符串 / 函数 / class 组件
  key: null,
  ref: null,
  props: { className: 'a', onClick: f, children: 'text' },
}
```

高频细节：

- **children 就是一个 prop**：写在 JSX 里是嵌套语法糖，`children` 可以是字符串、元素、数组、函数（render props）、组件；
- **小写开头 = 宿主元素字符串，大写开头 = 组件**：`<div>` 的 `type` 是 `'div'` 字符串，`<Div>` 的 `type` 是变量指向的函数。大写开头是 JSX 自始的约定——小写 tag 会被编译成字符串 type，指向未知元素时开发态告警（"The tag `<xxx>` is unrecognized in this browser"）；PascalCase 的强制检查来自 eslint-plugin-react 等第三方规则（`jsx-pascal-case`），不是 React 19 新增约束；
- `key` 写在 `jsx()` 的第三个参数上，不在 props 里（`props.key` 拿不到，`element.key` 才有）；
- 机制深挖（`$$typeof` 防 XSS、Element 与 Fiber 的关系）见 [JSX 本质与虚拟 DOM](jsx-and-virtual-dom.md)。

### 2.3 虚拟 DOM 是什么、不是什么

**结论**：虚拟 DOM（在 React 里就是 Fiber 树）是 **UI 的内存态描述层**，它解决的是**编程模型问题**，不是"性能银弹"。

它是什么：

- 声明式的桥梁——"状态 → 描述 → 与上次描述 diff → 最小 DOM 操作"，把手工 DOM 命令式更新的复杂度接管过来；
- 跨平台抽象——同一套组件代码，`react-dom` 渲染到 Web，React Native 渲染到原生，SSR 渲染成字符串。

它不是什么：

- **不是"比直接操作 DOM 快"**——diff + 全量比较的开销通常大于精细的手写 DOM 操作；React 官方博客长期立场是虚拟 DOM 的价值在于"让你可维护地写 UI，React 再尽力让它够快"。真快的手段是 **bailout（跳过无需更新的子树）**、**编译时优化** 与 **优先级调度**，而不是 diff 本身；
- 不等于 Fiber——Fiber 是虚拟 DOM 在 React 16 后的具体形态（带调度信息的工作单元），虚拟 DOM 是更宽泛的概念。

**追问：既然如此，为什么 React 不去掉虚拟 DOM？** 去掉等于放弃"运行时按优先级调度、可中断"的能力——这正是并发渲染的地基。Svelte 能去是因为它放弃了运行时调度模型。

### 2.4 JSX 语法高频细节

| 点 | 结论 | 追问方向 |
| --- | --- | --- |
| 条件渲染 | `{cond && <A/>}`；小心 `count && <A/>` 在 `count===0` 时渲染出 `0`（0 是合法 ReactNode） | 为什么 `false/null/undefined` 合法而 `0/NaN` 会渲染出来 |
| 列表渲染 | `map` + `key`；key 必须稳定唯一（见第 4 章） | key 用 index 的三个坑 |
| 属性命名 | `class` → `className`、`for` → `htmlFor`、事件 `onClick`（合成事件，见第 9 章） | 为什么不直接用 HTML 属性名（预留 JS 保留字与统一大小写） |
| style | 接收对象 `{ color: 'red' }`，camelCase，不做单位补全 | 为什么不是字符串（避免解析开销，便于与内联对象比较） |
| 注释与 Fragments | `{/* */}` 注释；多元素无包裹用 `<></>`，需要 key/属性时用 `<Fragment key>` | Fragment 为什么可以省略包裹 div |
| 注入 HTML | `dangerouslySetInnerHTML`，名字本身是警示 | React 怎么防 XSS（文本默认转义 + `$$typeof` 标记） |
| 展开属性 | `{...props}` 透传；注意显式写的属性在后覆盖 | 透传后怎么剔除内部属性（解构剩余） |

---

## 3. Fiber 与渲染流程

### 3.1 Fiber 节点与双缓冲

**结论**：Fiber 是 React 16（2017-09）重写内核引入的**可中断渲染架构**，fiber 节点既是**虚拟 DOM 元素**，也是**一次渲染的工作单元**——它携带 type、props、state、副作用标记与调度优先级。

- **链表结构**：每个 fiber 通过 `child` / `sibling` / `return` 三个指针构成链表树，替代了旧架构不可中断的递归栈——**可中断的本质是"递归改链表遍历"，随时可以停下并记住位置**；
- **双缓冲（double buffering）**：内存里同时存在两棵树——`current`（当前显示）与 `workInProgress`（正在构建）。render 阶段在 workInProgress 上工作，commit 完成后 root 指针切换，两棵树通过 `alternate` 字段互相引用，下一轮更新复用上一棵作为新树基底；
- **副作用标记（flags + subtreeFlags）**：`completeWork` 阶段给有变更的节点打上 Placement/Update/Deletion 等 flags，并自下而上冒泡聚合进祖先的 subtreeFlags 位图——commit 阶段按 subtreeFlags 只下钻有副作用的分支，不重扫全树（React 18 起这套机制取代了旧的 effectList 链表）。

**追问：为什么 class 组件和函数组件都是 fiber？** fiber 是统一的渲染单元，class 的实例挂在 `fiber.stateNode`，函数组件的 Hook 状态挂在 `fiber.memoizedState`（Hook 链表，见 6.1）。

### 3.2 render 与 commit 两阶段

**结论**：render 阶段（`beginWork` 自上而下构建 + `completeWork` 自下而上补全）**可中断、可丢弃、可重入**，因此必须纯；commit 阶段（`commitRoot`）**同步不可中断**，分 mutation → layout → passive 三段。

| 阶段 | 做什么 | 能否中断 | 用户可见性 |
| --- | --- | --- | --- |
| render | diff 出新树、收集副作用 | 可（被更高优先级插队） | 不可见 |
| commit.mutation | 遍历副作用清单，执行 DOM 插/删/改 | 不可 | 改完才可见 |
| commit.layout | 同步执行 useLayoutEffect、更新 ref | 不可 | paint 之前 |
| commit.passive | 异步调度 useEffect（paint 之后） | 可（低优先级任务） | paint 之后 |

**为什么 commit 不能中断**：DOM 半改状态对用户不可接受；且 mutation 段操作的是真实世界，没有"重来"的余地。**为什么 render 必须纯**：并发渲染下 render 可能执行多次或被丢弃——这也是 StrictMode 开发期故意双执行 render 的原因（见 7.2）。

源码走读（`beginWork`/`completeWork`/`commitRoot` 的分工）见 [Fiber 架构与渲染调度](fiber-architecture.md)。

### 3.3 lanes 优先级与时间切片

**结论**：React 用 **lanes 位图**表示 31 个优先级通道，配合 **scheduler 包**（用 `MessageChannel` 宏任务模拟 requestIdleCallback）实现时间切片——把长渲染拆成 5ms 左右的工作循环片段，片间检查是否让路。

- **lanes 模型**取代旧的 expirationTime：批量标记优先级组（如 SyncLane 给离散用户输入、TransitionLane 给 startTransition），支持"一次更新占多个 lane"与按 lane 批量跳过（bailout）；
- **优先级决定打断关系**：用户输入（Discrete）> 连续事件（Continuous）> Transition > Offscreen；高优先级更新可以把 render 中的低优先级工作打断重来（这也正是"stale closure"与" tearing "问题的来源场景）；
- **时间切片只对 concurrent 更新生效**：`createRoot` 下的默认更新走并发调度；`flushSync`、legacy 模式渲染仍然同步一口气跑完。

**追问：为什么不用 `requestIdleCallback`？** 兼容性（Safari 长期不支持）+ 频率不稳定（低频设备回调太稀疏）+ 无法保证优先级顺序；`MessageChannel` 宏任务既能等 paint 又能保持稳定触发。

### 3.4 一次更新的完整链路

把 3.1~3.3 串成一条线（源码函数名对应 facebook/react v19.3.0）：

```text
setState(value)
 → requestUpdateLane：按事件优先级 / transition 上下文确定本次更新的 lane
 → dispatchSetState（ReactFiberHooks.js）：创建 update
   → eager 判定：fiber 未处于渲染中且能确定性计算新值时提前比较——值相同直接跳过（不产生调度），不同则走急切路径提前发起调度
   → render 期间调用按 render-phase update 处理（入队并标记本轮需要重渲染），常规情况挂入该 Hook 的更新队列
 → scheduleUpdateOnFiber：把 lane 合入 root.pendingLanes
 → ensureRootIsScheduled：比较已有任务优先级，决定是否向 scheduler 排新任务
 → scheduler 按 lane 权重给回调（performConcurrentWorkOnRoot）
 → performUnitOfWork：beginWork（复用 current 或重建子 fiber）
   → completeUnitOfWork：打 flags、向祖先冒泡聚合 subtreeFlags
 → commitRoot：mutation（DOM）→ layout（useLayoutEffect）→ paint
 → passive 阶段异步执行 useEffect
```

面试价值在于**能回答"setState 之后发生了什么"且每一步都说得出"为什么这样设计"**。逐行源码见 [Hooks 机制与 setState 调度](hooks-mechanics.md) 与 [Fiber 架构与渲染调度](fiber-architecture.md)。

---

## 4. Diff 与 key

### 4.1 三大 diff 策略

**结论**：React 的 diff 是启发式算法，把 O(n³) 的树 diff 降为 O(n)。官方原文为两条假设，社区常概括为三条策略（下表），完整口径见 [Diff 算法与 key](diff-and-keys.md)：

| 策略 | 含义 | 代价 |
| --- | --- | --- |
| 同层比较 | 只对同层级元素 diff，不跨层移动 | 跨层移动 = 旧子树销毁重建（v-if 包一层 div 就触发） |
| type 判定 | type 不同 → 直接销毁旧子树重建，不再比较内部 | 包裹组件改名/换标签导致整棵子树重挂 |
| key 标识 | 同层同 type 的多个元素靠 key 匹配身份 | key 不稳定时状态错绑（见 4.3） |

### 4.2 单节点与多节点 diff

**结论**：单节点只比 type 和 key；多节点走**两轮循环**——第一轮从左到右按位置顺序复用，遇到"key 不同或 type 不同"停下；第二轮处理剩余节点，按 key 映射复用、标记移动或删除。

```text
第一轮：for (old[i], new[i]) 同序比对
  key 和 type 都相同 → 复用 fiber，继续
  否则 → break，进入第二轮
第二轮：把剩余 oldFiber 放入按 key 索引的 Map
  new 里剩余节点逐个按 key 查 Map：
    查到且 type 相同 → 复用，标记 Placement（移动）
    查不到 → 标记新建
  最后把没被复用的 oldFiber 标记 Deletion
```

面试要点：**"第一轮顺序、第二轮按 key"**这个顺序决定了"key 稳定 + 顺序稳定"时性能最好，乱序越多越走第二轮 Map 查找。逐行源码（`ReactChildFiber.js#reconcileChildFibers`）见 [Diff 算法与 key](diff-and-keys.md)。

### 4.3 key 的要求与反例

**结论**：key 的作用是**让 React 在两次渲染间认出"这是同一个东西"**，要求是**兄弟之间稳定且唯一**——不需要全局唯一。

三个经典反例：

| 反例 | 后果 | 根因 |
| --- | --- | --- |
| key 用 index + 列表插入/删除/排序 | 删除中间项后，后面的元素全部"错位复用"：非受控组件状态（输入框内容、滚动位置）错绑，受控组件出现闪烁 | 身份对不上，React 把"原来第 3 项"当成"现在第 3 项" |
| key 用 `Math.random()` | 每次渲染 key 全变，所有元素卸载重建，性能崩 + 状态全丢 | key 必须跨渲染稳定 |
| 有状态子组件列表用 key 重排 "强制重置" | 这是**合法技巧**（`<ResetOnUserChange key={userId}/>`），但要知道代价：整棵子树销毁重建 | key 变化 = 显式声明"身份变了" |

**追问：key 用 index 什么时候安全？** 列表**纯静态、不会重排/插入/删除**，且元素无内部状态时，index 与稳定 id 等价——但这依赖未来不变化的假设，团队规范一般统一禁止。

---

## 5. 组件与通信

### 5.1 通信方式全表

**结论**：React 是单向数据流，"任何通信"最终都能归到"数据从上往下、事件从下往上"这两条通道，再加三条逃逸通道（Context、ref、外部 store）。

| 方式 | 方向 | 适用 | 边界 |
| --- | --- | --- | --- |
| props / children | 父→子 | 默认方式；children/插槽让子树由父组装 | 层级深时逐层透传（prop drilling） |
| 回调函数 | 子→父 | onChange/onSubmit 类事件 | 事件颗粒度设计（参数给足，别让父反复读 ref） |
| 状态提升 | 父级持有 | 两个兄弟共享状态 | 提到过高层级会让大子树跟着渲染（配合 8.2） |
| Context | 跨层下发 | 主题、locale、当前用户等**低频全局值** | value 变化通知所有消费者（性能见 8.3）；不是状态管理工具 |
| ref / useImperativeHandle | 父→子命令式 | 焦点、滚动、播放器等 imperative API | React 19 起 ref 是普通 prop，`forwardRef` 参考页已标 Deprecated（未来版本弃用并移除）；能声明式就别命令式 |
| Portal | DOM 位置逃逸 | 弹层、Toast | React 树关系不变，事件仍按 React 树冒泡 |
| 外部 store（Redux/Zustand） | 任意 | 高频复杂共享状态 | 见第 10 章，Context 不适合高频更新 |
| URL（路由参数） | 可分享可回退 | 列表筛选、分页、tab | 是"最被低估的状态层"：可分享、可收藏、SEO 友好 |

**追问：五层组件要传一个值给第五层怎么办？** 先问"这个值属于谁"——属于全局环境用 Context/store；属于业务流（如选中行 id）就考虑 URL 或状态提升；只是组件组合问题就用 children/composition 把层级摊平。

### 5.2 HOC → render props → Hook 的演进

**结论**：这是"逻辑复用"方案的三代演进，动力是**消除嵌套与 this 约束**，终点是自定义 Hook。

| 方案 | 写法 | 缺陷 |
| --- | --- | --- |
| HOC（高阶组件） | `withAuth(MyComponent)` 返回包装组件 | 嵌套地狱（多层包装后 props 来源不明）、props 重名覆盖、ref 转发要配合 forwardRef、静态方法丢失、ESM 下常见 HOC 无法 tree-shake |
| render props | `<DataProvider render={data => <List data={data}/>}/>` | 逻辑嵌套在 JSX 里同样形成金字塔；创建闭包的额外渲染开销 |
| 自定义 Hook | `useAuth()` | 无嵌套（每次调用就是普通函数执行）、状态独立（两个 useState 互不干扰）、无 this；代价是要遵守 Hooks 规则与闭包语义 |

**追问：自定义 Hook 之间"共享状态"吗？** 不共享——每次调用产生独立状态；要共享要么提升到共同父级，要么上外部 store（第 10 章）。这一点常被用来设计陷阱题。

### 5.3 ErrorBoundary

**结论**：ErrorBoundary 是**捕获子树渲染期错误的兜底组件**——目前**只能用 class 组件**实现（`static getDerivedStateFromError` 渲染降级 UI，`componentDidCatch` 记日志）；React 19 在 root 上新增 `onCaughtError`/`onUncaughtError` 选项，但没有内置函数式 Boundary。

| 场景 | 会被捕获吗 |
| --- | --- |
| 子组件 render 错误、生命周期/Hook 内错误 | 捕获 |
| 事件处理器错误、异步回调（promise/定时器）错误、SSR 错误 | **不捕获**（事件错误 try/catch 自己管；异步用 .catch） |
| ErrorBoundary 自身错误 | 不捕获（就近上层兜） |
| React 19 render 期未被 Boundary 捕获的错误 | 上报 `window.reportError`，Boundary 捕获的走 `console.error`（行为变化点） |

实践：Boundary 按业务区块划分（侧栏、主内容各包一层），降级 UI 提供重试；配合 `captureOwnerStack`（React 19.1，dev-only）定位"这个组件是谁渲染出来的"。

### 5.4 Portal、lazy 与 Suspense

- **Portal**（`createPortal(children, domNode)`）：让子树渲染到任意 DOM 节点，**React 树关系不变**——Context 正常传递、事件按 React 树冒泡（这解释了"Modal 里的事件还能被 React 父级 stopPropagation 拦住"）；典型用途是弹层脱离 `overflow: hidden` 容器。
- **`React.lazy` + `Suspense`**：`lazy(() => import('./X'))` 把动态 import 变成组件，配合 `<Suspense fallback>` 声明加载态，实现路由级/组件级代码分割；SSR 场景 `lazy` 支持有限，Next.js 用自己的 next/dynamic 包装。
- **Suspense 的本质**是一种"组件可以声明'我还没准备好'"的协议，React 18 起同时服务代码分割（lazy）、数据获取（`use()`）与流式 SSR（12.2），是并发特性版图的中枢（见 11.3）。

---

## 6. Hooks 用法与原理

### 6.1 为什么不能在条件语句里写 Hooks

**结论**：函数组件的 Hook 状态存在 **fiber.memoizedState 指向的单向链表**上，React **不靠 Hook 的名字、只靠调用顺序**对齐状态——条件/循环调用会让链表槽位错位，A Hook 读到 B Hook 的状态。

- render 时 `renderWithHooks` 把 `workInProgressHook` 指针指向链表头，每调用一个 Hook 就沿链表走一步：`useState` 拿到自己的 queue，`useEffect` 拿到自己的 effect 对象；
- 两次渲染调用顺序不同 → 指针错位 → 状态错乱，React 开发期抛 "Rendered fewer hooks than expected" 类错误兜底；
- 所以规则写成"只在顶层调用、只在组件/自定义 Hook 里调用"，`eslint-plugin-react-hooks` 的 exhaustive-deps 规则与之配套。
- **唯一例外是 `use()`**：官方明确允许在条件与循环里调用——它读取的是 context 或外部 promise，不需要按顺序维护自己的状态槽位（机制见 [Hooks 机制与 setState 调度](hooks-mechanics.md)）。

### 6.2 setState 的调度语义："异步"还是"批处理"

**结论**：setState **不是异步 API**——它同步执行"把 update 挂入队列 + 发起调度"两件事，只是**不立即渲染**；多次 setState 会合并成一次渲染（批处理），读到的一直是本轮闭包快照。

| 问题 | 答案 |
| --- | --- |
| 为什么"看起来异步" | 渲染被调度到当前任务结束后的批次执行，而不是调用处内联渲染 |
| 怎么拿到"上一个状态" | 函数式更新 `setCount(c => c + 1)`，函数在 render 阶段按序重放队列 |
| 什么时候真的同步 | `flushSync(fn)` 强制同步 flush（会打断批处理，慎用） |
| 对象式 `setState({...})` 合并吗 | useState 不合并（整对象替换）；class 的 this.setState 浅合并——迁移时的经典差异点 |
| 传入函数 `setX(fn)` 与 `setX(x)` 的区别 | 函数式更新入队"重放指令"，天然免疫批处理合并与闭包旧值 |

### 6.3 批处理的版本演进

**结论**：批处理范围在 React 18 扩到**所有场景**，这是 18 最容易被忽略的行为变化。

| 版本 | 批处理范围 |
| --- | --- |
| ≤17 | 仅 React 事件处理器内；setTimeout/promise/原生事件里**每次 setState 立即渲染** |
| 18+（automatic batching） | **所有更新来源**（promise、setTimeout、原生事件、微任务）默认批处理 |
| 19 | 沿用 18 语义；Actions（async transition）把"提交前的乐观更新"也纳入协调（见 11.4） |

被合并的前提是"同一批次内多次调用"——真正的渲染被交给调度器，批次结束后统一 flush（同步 lane 在当前任务的微任务中 flush，并发 lane 经 scheduler 宏任务排队）；**依赖"setState 后立刻能读到新 state"的代码都是错的**——要基于新值做后续动作，放进 Effect 或函数式更新里。

### 6.4 闭包陷阱（stale closure）

**结论**：函数组件每次渲染是一次**函数执行**，事件回调捕获的是**那次渲染的 props/state 快照**；把回调存进 setTimeout/事件监听器/依赖数组不全的 Effect 后，执行时读到的可能是旧值。

三种解法（按推荐排序）：

1. **函数式更新**：`setCount(c => c + 1)` 不引用外部快照；
2. **useRef**：可变值用 ref 存读（`ref.current` 始终最新），适合"要读最新值但不想触发渲染"的场景；
3. **useEffectEvent**（React 19.2 稳定）：Effect 专用，声明"这是一次事件而非响应数据"，内部总能读到最新 props/state 且**不进入依赖数组**（见 7.3）。

**追问：setInterval 计数为什么总是 0？** `setCount(count + 1)` 的 `count` 被 Effect 的空依赖闭包永久捕获为 0——每秒都执行 `setCount(0 + 1)`。改函数式更新即可，一行代码讲清闭包 + 批处理两个考点。

### 6.5 其余高频 Hook 一句话结论

| Hook | 结论 |
| --- | --- |
| useReducer | "本地 store"：dispatch → reducer → 新 state，适合多子值/复杂转移逻辑；是 Redux 心智的本地版 |
| useRef | 跨渲染的可变盒子 + DOM 引用；改它**不触发渲染** |
| useMemo / useCallback | 缓存计算结果/函数引用，前提是"下游有人做引用比较"（见 8.2） |
| useContext | 订阅 Context，value 变化强制消费方重渲染；React 19 起可直接 `<Context value>` 当 Provider |
| useImperativeHandle | 定制"父级 ref 拿到什么"，配合 forwardRef（19 起直接 ref prop） |
| useId | 生成 SSR 安全的稳定 id（19.1 起格式 `«r123»`，官方称适配 CSS 选择器；19.2 起改为 `_r_`，为满足 view-transition-name 与 XML 1.0 名称合法性）；不是列表 key 的替代品 |
| useSyncExternalStore | 订阅外部 store 的标准 API，防撕裂（见 10.1） |
| useTransition / useDeferredValue / useOptimistic / useActionState | 并发与 Actions 家族，见第 11 章 |
| use (React 19) | 渲染期读 promise/Context，可条件调用；promise 必须来自可缓存来源（见 11.4） |

---

## 7. useEffect 与副作用

### 7.1 三种 Effect 的时机与 class 映射

**结论**：Effect 的全部复杂度来自三件事——**什么时候跑、依赖谁、怎么退出**；React 提供三种 Effect 对应三个执行窗口。

| API | 执行窗口 | 典型用途 | 风险 |
| --- | --- | --- | --- |
| useLayoutEffect | commit layout 段，DOM 更新后、**paint 前**同步执行 | 测量 DOM 后同步再调整（tooltip 定位），避免闪烁 | 阻塞绘制，滥用伤 FCP |
| useEffect | **paint 之后**异步调度（低优先级任务） | 订阅、定时器、日志、数据请求 | 竞态、死循环、清理遗漏 |
| useInsertionEffect | DOM 变更后、layout Effect 之前 | CSS-in-JS 库注入样式 | 仅库作者用 |

对照 class：`useEffect` ≈ componentDidMount + componentDidUpdate + componentWillUnmount 三合一（靠依赖数组决定"每次都跑/条件跑/只跑一次"），`useLayoutEffect` ≈ getSnapshotBeforeUpdate + componentDidUpdate。机制与调度源码（passive effect 如何被排进 paint 之后的任务）见 [useEffect 与副作用管理详解](effects-and-lifecycle.md)。

### 7.2 依赖数组与 cleanup

**结论**：依赖数组是"声明 Effect 依赖了哪些响应式值"的**诚实清单**，React 用 `Object.is` 逐项浅比较决定是否重跑；cleanup 在"下一次 Effect 执行前 + 组件卸载时"运行。

高频结论：

- **省略数组**：每次渲染后都跑（开发期学习用，生产慎用）；**空数组**：只在挂载后跑一次（但要理解"一次"指的闭包是首次快照）；**部分依赖**：被省略的值就是 stale 风险；
- **对象/数组/函数作为依赖**：每次渲染都是新引用 → 每次都跑。解法：把依赖收敛成原始值（如 `deps: [obj.id]`），或用 useMemo 稳定引用，或用 `useEffectEvent` 把"读值但不响应"的逻辑挪出去；
- **cleanup 必须对称**：订阅/取消订阅、定时器/清除、请求/abort（`AbortController`）；漏掉 cleanup 是内存泄漏第一来源；
- **StrictMode（开发期）**故意 mount → unmount → remount 一次并双执行 Effect，专门暴露"cleanup 没写对称"的组件——**生产环境不双执行**，别把它当 bug。

### 7.3 stale closure 与 useEffectEvent（React 19.2）

**结论**：Effect 的"事件逻辑"（弹通知、上报埋点）读的 props/state 不该让 Effect 重跑——**useEffectEvent** 把这部分逻辑摘出来：内部总是读到最新值，且不进入依赖数组。

```js
const onConnected = useEffectEvent(() => {
  showNotification('Connected!', theme);   // theme 不进依赖数组
});

useEffect(() => {
  const conn = createConnection(roomId);
  conn.on('connected', () => onConnected());
  conn.connect();
  return () => conn.disconnect();
}, [roomId]);   // theme 变化不再重连
```

规则：Effect Event 只能声明在与它配套的 Effect 所在组件/自定义 Hook 内；它是"语义工具"而不是"绕过 lint 的后门"。竞态处理（旧请求回来覆盖新结果）与完整机制见 [useEffect 与副作用管理详解](effects-and-lifecycle.md)。

### 7.4 你可能不需要 Effect

**结论**：官方文档用整章篇幅划这条边界——**Effect 是"与外部系统同步"的工具，不是"生命周期钩子"**，更不是"状态变化的 watch"。

| 场景 | 不该用 Effect，该用什么 |
| --- | --- |
| 根据 props/state 派生展示值 | 渲染期间直接计算（+ useMemo 当计算昂贵） |
| 事件引发的多状态变化 | 事件处理器里直接一次性 setState（渲染纯函数保证一致） |
| 订阅外部数据源 | useSyncExternalStore |
| 请求数据 | 框架层方案（Next.js loader / TanStack Query），Effect 里手写要处理竞态、cleanup、StrictMode 双跑 |
| "A 变了就改 B" | 多数是"派生"或"事件"，两者都不是 Effect |

面试价值：能把"Effect 三问"（它在同步什么外部系统？它的输入是谁？不跑会怎样？）说清楚，通常直接进入"有没有判断力"层次。

---

## 8. 性能优化

### 8.1 优化三层模型

**结论**：React 性能优化就三层——**渲染得少**（让无关子树不进 render）、**渲染得快**（单次 render 变便宜）、**不挡交互**（低优先级让路），先测量再动手。

| 层次 | 手段 |
| --- | --- |
| 渲染得少 | 状态下放（状态放最小的公共父级）、组合代替 prop drilling、memo 三件套、Context 拆分、虚拟列表 |
| 渲染得快 | 减少单组件计算量（useMemo）、不可变结构共享、避免深层对象 diff、列表项稳定 key |
| 不挡交互 | useTransition/useDeferredValue 把大更新降优先级（见 11.2）、时间切片（框架自动）、代码分割 lazy |

**先测后优**：React DevTools Profiler 找"谁在渲染、为什么渲染"，19.2 起 Chrome DevTools 的 **React Performance Tracks**（Scheduler/Components 轨道）能直接看到每个更新由谁调度、什么优先级、何时被阻塞。

### 8.2 memo 三件套与 bailout 失效清单

**结论**：`React.memo`（浅比较 props 跳过子树渲染）、`useMemo`（缓存计算）、`useCallback`（缓存函数引用）是一个**组合拳**——memo 的前提是"传进来的 props 引用稳定"，否则浅比较永远失败。

bailout（跳过渲染）失效的五个高频场景：

| 场景 | 原因 |
| --- | --- |
| 子组件没包 memo，父组件重渲染 | 默认自顶向下全量渲染 |
| props 传了内联对象/数组/函数且没用 useMemo/useCallback | 每次渲染新引用，memo 浅比较失败 |
| `children` 是 JSX 字面量 | 每次渲染新 Element（引用不同）——children 也要稳定 |
| Context value 变化 | **绕过 memo**：所有消费者强制重渲染（value 本身要 memo，消费者自身可 memo） |
| 组件自身调用了 useContext 且 value 变了 | 与 memo 无关，订阅即更新 |

**追问：useMemo/useCallback 是不是越多越好？** 不是——比较本身有成本、缓存占内存、还可能因依赖写错引入 bug。官方立场：只在"确有下游引用比较"或"计算确实昂贵"时使用；**React Compiler v1.0 之后这类手写记忆化大多可以交给编译器**（见 8.5）。

### 8.3 Context 的性能边界

**结论**：Context 是"注入"机制不是"订阅"机制——value 变化会通知**所有消费者**，且能穿透 memo；优化靠三招：**拆分 Context**（高频与低频分开）、**记忆 value**（`useMemo` 包 value）、**派生值下放**（provider 只放原值，派生逻辑放消费端）。

**追问：为什么"用 Context 实现全局状态管理"在面试里是减分项？** 高频更新会让所有消费者跟着渲染，且 Context 没有选择器（selector）粒度、没有中间件与 DevTools 生态；它是**依赖注入**，状态管理见第 10 章。

### 8.4 不可变性：为什么与代价

**结论**：不可变更新是 React diff 的输入约定——**引用变了才比较，内容变了但引用没变会被静默忽略**；这是"为什么我改了数据界面不更新"的第一大根因。

- 常规做法：`[...arr, item]`、`arr.map/filer` 返回新数组、`{...obj, k: v}`、Immer 的 `produce`（写法可变、产出不可变）；
- **代价**：深结构更新是 O(n) 拷贝——大结构频繁更新用**结构共享**（Immer 内置，或 immutable-js）；Redux 里 reducer 必须纯且不可变，否则 `useSelector` 的引用比较失效；
- **边界**：把"可变引用"藏进 ref（`useRef`）或外部 store 是合法逃生门，前提是订阅机制（useSyncExternalStore/selector）保证 UI 能感知。

### 8.5 React Compiler（v1.0，2025-10）

**结论**：React Compiler 是**编译期自动记忆化**工具（babel 插件 / ESLint 插件形态），v1.0 于 2025-10-07 发布：分析组件与 Hook 的数据流，自动插入 memo 化，目标是"把 memo 三件套从人工纪律变成编译产物"。

| 点 | 结论 |
| --- | --- |
| 前提 | 组件遵守 Rules of React（渲染纯、Hook 顺序稳定）——违规代码编译器选择"放弃优化该组件"而不是出错 |
| 收益 | 手写 useMemo/useCallback/memo 大幅减少；对象/数组依赖不再需要手工稳定 |
| 落地路径 | Compiler 规则已并入 `eslint-plugin-react-hooks` 的 recommended / recommended-latest 预设（v1.0 起），独立的 `eslint-plugin-react-compiler` 包可移除；用其扫违规代码 → 渐进按目录启用 → 对照 Profiler 验证收益 |
| 边界 | 不优化违反规则的代码；不替代"减少渲染次数"的架构手段（状态下放等） |

**追问：有了 Compiler 还要学 memo 原理吗？** 要——面试考的是"为什么需要 memo"（引用比较的渲染模型），Compiler 只是把这个成本转移给编译器；存量项目、第三方库代码仍然依赖手写纪律。

机制深挖见 [React 性能优化：从 bailout 到 Compiler](performance-optimization.md)。

---

## 9. 事件系统与表单

### 9.1 合成事件与委托位置演进

**结论**：React 不把事件直接绑在元素上，而是**把事件统一委托到根容器**，再以"模拟捕获/冒泡"的方式沿 Fiber 树派发 **SyntheticEvent**（合成事件）——抹平浏览器差异、统一收口调度与优先级。

| 版本 | 委托位置 | 影响 |
| --- | --- | --- |
| ≤16 | 委托到 `document` | 多个 React 版本共存时事件互相干扰；`stopPropagation` 无法阻止 document 级监听 |
| **17 起** | 委托到 **root 容器**（createRoot 的挂载点） | 支持多版本共存与渐进升级；`e.stopPropagation()` 语义更符合直觉 |
| 18/19 | 沿用 root 委托 + 优先级标注 | 离散事件（click）以同步 lane 渲染，连续事件（wheel/pointermove）更低优先级 |

高频细节：

- `e.nativeEvent` 拿原生事件；`e.stopPropagation()` 是**合成层面的**（在 root 委托层模拟冒泡），绝大多数场景等价于原生语义；
- `onTouchStart`/`onTouchMove`/`onWheel` 默认挂 **passive** 监听（性能优化，不能在里面 `preventDefault`）；
- `event` 对象：React ≤16 被池化复用，事件处理器结束后失效、不能异步使用（需 `e.persist()`）；React 17 起移除事件池，可以异步使用，`e.persist()` 已随事件池一并移除。

### 9.2 事件优先级

**结论**：并发渲染下，**事件类型决定更新的优先级**——click/keydown 等离散输入走最高 lane（同步渲染，用户必须立刻看到反馈），mousemove/scroll 等连续事件走较低 lane，`startTransition` 内的更新再降一级。

这个体系把"什么更新该让路"从开发者手动节流/防抖变成了**框架级优先级调度**：同一轮里"输入框打字（离散）"永远压过"搜索结果列表更新（Transition）"。细节见 [事件系统与受控表单](event-system-and-forms.md)。

### 9.3 受控与非受控

**结论**：受控组件 = **value 由 state 驱动 + onChange 回写**（数据流单一真相源）；非受控 = **DOM 自己持有值，React 只在需要时读**（defaultValue + ref）。

| 维度 | 受控 | 非受控 |
| --- | --- | --- |
| 真相源 | React state | DOM |
| 即时校验/联动 | 天然支持 | 难（要监听再读 DOM） |
| 性能 | 每次输入一次 render | 零 render |
| file input | **只能非受控**（浏览器安全限制，value 只读） | 唯一选项 |
| 迁移建议 | 表单库（react-hook-form）内部是非受控 + 订阅 | 简单一次性表单直接非受控 |

**追问：受控组件传了 value 但没传 onChange 会怎样？** 输入被冻结（state 永远不变），React 会警告——这题考"value 是数据流还是初始化值"的理解。

### 9.4 React 19 的表单 Actions

**结论**：React 19 把"提交一个表单"变成一等公民——`<form action={serverOrAsyncFn}>` 接受函数，配套 `useActionState`（拿返回值 + pending）、`useFormStatus`（子组件读父表单 pending，像读 Context）、`useOptimistic`（乐观更新 + 失败自动回滚）。

```js
const [error, submit, isPending] = useActionState(
  async (prev, formData) => updateName(formData.get('name')), null
);
<form action={submit}>
  <button disabled={isPending}>保存</button>
</form>
```

价值在于把 `isPending/error/表单重置` 这套模板代码收进框架；传给 `action` 的函数如果在 Server Components 环境（`"use server"`）就成了 Server Action（见 12.3）。

---

## 10. 状态管理

### 10.1 状态分层与 useSyncExternalStore

**结论**：先分**server state**（请求缓存：TanStack Query）与 **client state**（UI/业务状态），client state 里再分"局部（useState）→ 跨层（Context/提升）→ 全局（store）"；React 18 起外部 store 的标准接入方式是 **useSyncExternalStore**。

```js
const snapshot = useSyncExternalStore(store.subscribe, store.getSnapshot, store.getServerSnapshot);
```

它存在的原因是**撕裂（tearing）**：并发渲染可中断，如果 store 更新发生在 render 中断之间，同一棵树的两个组件可能读到不同版本的数据。useSyncExternalStore 强制"同一渲染批次内快照一致"，并把 getSnapshot 缓存到引用级别。这是面试"为什么不用 useEffect + useState 订阅 store"的完整答案（旧写法有三个问题：订阅时机晚、并发下撕裂、getSnapshot 不稳定导致死循环）。

### 10.2 Redux / Redux Toolkit

**结论**：Redux 的模型是**单一 store + dispatch(action) → 纯 reducer 产出新 state → subscribe 通知订阅者**；react-redux 的 `useSelector` 用"订阅 + 引用比较"做细粒度更新——store 变了先跑 selector，返回值引用没变就不渲染。

| 点 | 结论 |
| --- | --- |
| 为什么 reducer 必须纯且不可变 | 可回放（time-travel）、可比较（selector 引用判断） |
| 中间件原理 | 对 dispatch 做函数式增强：`dispatch = compose(m1, m2)(baseDispatch)`，thunk/logger/saga 都由此插入 |
| RTK 的意义 | Redux 官方"现代化套件"：createSlice（样板消除）+ 内置 Immer（可变写法产出不可变）+ thunk 默认集成 + DevTools 默认开启；**新项目用 RTK，别裸写 Redux** |
| 何时该用 | 大型应用、大量跨模块共享状态、需要严格的变更追踪与团队规范 |
| 代价 | 心智与样板成本、selector 设计纪律、SSR 下还要处理 store 生命周期（Next.js 有专门方案） |

### 10.3 Zustand / Jotai 与 Recoil 的兴衰

**结论**：轻量派两条路线——**Zustand 是"模块级外部 store"**（store 在模块作用域创建，组件用 `useStore(selector)` 订阅，底层 useSyncExternalStore），**Jotai 是"原子化依赖图"**（atom 自底向上组合，自动追踪依赖，粒度最细）。

| 维度 | Zustand 5.x | Jotai 3.x（2026 发布） |
| --- | --- | --- |
| 模型 | 单一 store + selector | 多 atom + 依赖派生 |
| 更新粒度 | selector 决定 | atom 级，天然细粒度 |
| 上手 | 最接近"全局 useState" | 概念多（atom/derive/write） |
| 适用 | 中小型全局状态、替代 Context | 复杂派生链、细粒度更新 |

**Recoil 已于 2025-01-01 被 Meta 归档**（仓库转只读）——面试里"Recoil 和 Jotai 像吗"的加分回答：像，且 Recoil 已死，新项目别选。各库版本线、Redux 与 Zustand 的 selector 实现差异、SSR 兼容对照见 [React 状态管理与选型](state-management.md)。

### 10.4 TanStack Query 与选型

**结论**：**请求结果不是"状态"，是"缓存"**——TanStack Query（v5）用"key → 缓存条目 + staleTime/gcTime + 失效重取"管理 server state，把 loading/error/竞态/重试/分页全部标准化；它不能替代 Redux/Zustand，解决的是另一层问题。

选型一句话立场：

| 场景 | 建议 |
| --- | --- |
| 只有服务端数据展示 | TanStack Query（或框架层方案），**不需要状态库** |
| 少量跨层 UI 状态 | useState + 组合，必要时 Context |
| 中小型全局状态 | Zustand |
| 复杂派生/细粒度 | Jotai |
| 大型团队、严格规范、重 DevTools | Redux Toolkit |
| URL 可表达的状态（筛选/分页） | 路由参数优先 |

机制深挖（useSyncExternalStore 契约、防撕裂时序、各库对比）见 [React 状态管理与选型](state-management.md)。

---

## 11. 并发特性与 React 19

### 11.1 并发渲染是什么

**结论**：并发渲染（React 18 起）是**"渲染过程可中断、可暂停、可丢弃重来，并按优先级交错处理多个更新"**的能力——**不是多线程**，JS 仍是单线程，"并发"指的是渲染任务与交互任务的调度关系。

| 术语 | 含义 |
| --- | --- |
| 紧急更新（urgent） | 用户输入直接引起的更新，走同步 lane |
| 过渡更新（transition） | `startTransition` 标记的更新，可被紧急更新打断、可丢弃重来 |
| 撕裂（tearing） | 中断的 render 两侧读到不一致快照——lanes + useSyncExternalStore 是解药 |

**追问：并发渲染让页面更快吗？** 不一定——它让**交互更快**（紧急更新不被大计算阻塞），总渲染量可能更多（低优先级可能被丢弃重来）。这是"响应性 vs 吞吐"的取舍。

### 11.2 useTransition 与 useDeferredValue

**结论**：两者都是"降低更新优先级"，区别是**包更新动作还是包值**。

| API | 用法 | 典型场景 |
| --- | --- | --- |
| useTransition | `const [isPending, startTransition] = useTransition(); startTransition(() => setList(next))` | 大列表/tab 切换：输入保持即时，结果区延后渲染，`isPending` 驱动进度态 |
| useDeferredValue | `const deferred = useDeferredValue(value)` | 搜索框：保留上一帧结果渲染新版，值变化触发"先显示旧值 → 后台渲染新值" |

两者都**不防抖**（每次都渲染，只是低优先级），要节流还得自己加；它们与 Suspense 配合可避免"旧 UI 闪 fallback"（见 11.3）。React 19.3 起 transition 可以独立渲染——**慢 transition 不再阻塞无关 transition**。

### 11.3 Suspense

**结论**：Suspense 是**"组件声明自己未就绪 → 边界展示 fallback → 就绪后揭示"**的统一协议，服务三件事：代码分割（lazy）、数据获取（`use()`）、流式 SSR；React 会尽量复用旧 UI，并对 fallback 揭示做节流以避免快速抖动（具体阈值以官方文档为准）。

关键行为：嵌套时**子边界先揭示**（"自上而下的瀑布"要靠把数据获取上提解决）；配合 `startTransition` 可以"内容好了再切，等的时候留在旧界面"。SSR 场景的流式揭示与 selective hydration 见 12.2。

### 11.4 use() 与 Actions（React 19）

**结论**：React 19（2024-12-05）把"异步"从 Effect 里前移到渲染模型中——**`use()` 允许在渲染期读取 promise/Context**（读 promise 时挂起，交给最近的 Suspense；Context 可条件读取，是 Hook 规则的唯一例外）；**Actions** 把"异步提交 + pending + 乐观更新 + 错误回滚"收进框架（9.4）。

| API | 一句话 |
| --- | --- |
| use(promise) | 渲染期读 promise；promise 必须来自可缓存的来源（库/框架/Server Component 传入），**不能在 render 里现场 new 一个**（每次渲染新 promise 会无限挂起） |
| use(context) | 条件读 Context（早返回后也能读） |
| useActionState | 包装 async action：`[state, submit, isPending]` |
| useOptimistic | 渲染期乐观值，请求完成/失败自动落回真值 |
| useFormStatus | 子组件读父表单 pending（react-dom） |

### 11.5 Activity 与 ViewTransition（React 19.2 / 19.3）

**结论**：两个 API 补齐了"状态保留"与"过渡动画"两块长期短板。

| API | 版本 | 解决什么 |
| --- | --- | --- |
| `<Activity mode="visible"|"hidden">` | **19.2（2025-10-01）** | 切走的页面**保留状态但卸载 Effect**（hidden 模式），回来时恢复——替代"display:none hack"和手写 keep-alive；隐藏时更新被推迟到空闲，适合预渲染用户下一步要看的路由 |
| `<ViewTransition>` | **19.3（2026-09-09）** | 用浏览器 View Transition API 声明动画：仅在 startTransition/Suspense reveal/useDeferredValue 驱动的更新时触发 enter/exit/update/share 四类动画（默认 cross-fade，`addTransitionType` 区分动画原因）；当前仅支持 DOM |

**追问：Activity 的 hidden 和 v-show 有什么区别？** hidden 模式下 Effect 被卸载（定时器/订阅停掉）、更新降级到空闲时段——它是**渲染协议**，不只是 CSS 可见性。

React 19 完整特性与迁移见 [React 19 与并发特性](react19-and-concurrency.md)。

---

## 12. SSR 与 RSC

### 12.1 CSR / SSR / SSG / ISR 全景

**结论**：渲染发生在哪、发生在什么时候，定义了这四种模式；现代框架（Next.js）把它们做成了**页面/组件级混用**。

| 模式 | 渲染时机 | 优势 | 代价 |
| --- | --- | --- | --- |
| CSR | 浏览器下载 JS 后 | 部署最简单、交互后无服务器依赖 | 首屏慢、SEO 弱 |
| SSR | 每次请求时服务器渲染 HTML | 首屏快、SEO 好 | 服务器成本、TTFB 依赖后端 |
| SSG | 构建时生成静态 HTML | 最快、CDN 直接发 | 内容静态，构建时长随页面数增长 |
| ISR | 构建时生成 + 后台按间隔再生 | 兼顾静态速度与新鲜度 | 有陈旧窗口、按页面粒度 |

React 18/19 的流式 SSR（`renderToPipeableStream` + Suspense 边界）改变了 SSR 的形态：**HTML 按边界流式输出、先发的部分先水合（selective hydration）、未就绪的部分先显示 fallback**——不再"整页等最慢的数据"。

### 12.2 水合与 mismatch

**结论**：水合（hydration）是把事件监听与状态**接回**服务端渲染出的静态 HTML 的过程——React 不重新创建 DOM，而是拿着客户端 render 的 Fiber 树去"认领"已有 DOM 节点；**mismatch 即服务端与客户端渲染结果不一致**。

常见原因：`Date.now()`/`Math.random()`/locale 时间格式在两端不一致、依赖 window 的分支、无效 HTML 嵌套（如 `<p>` 里放 `<div>`，浏览器会改写 DOM）、浏览器扩展注入节点。手段：两端一致的值（如相对时间改客户端渲染后显示）、`suppressHydrationWarning`（仅一层文本）、把浏览器专属逻辑挪进 Effect。**React 19 把水合错误日志改成单条 diff 输出**（标出服务端/客户端差异树），并且对第三方脚本注入的意外标签直接跳过而不是报错。

**追问：水合为什么"贵"？** 客户端仍然要下载并执行整棵树的组件代码——**HTML 提前到了，JS 一点没少**，这正是 RSC 要解决的问题。

### 12.3 RSC 心智模型与 Server Actions

**结论**：React Server Components（React 19 稳定）是**在服务器上运行、输出序列化 UI 描述（RSC payload）、不进客户端 bundle 的组件**；`"use client"` 划出客户端边界，边界两侧靠 props 序列化通信。

| 维度 | Server Component | Client Component |
| --- | --- | --- |
| 运行位置 | 服务器，一次渲染 | 客户端，可交互可重渲染 |
| 能用 useState/useEffect/浏览器 API | **不能**（不能交互，直接调用浏览器 API 报错） | 能 |
| async/await | **能**（组件本身可以 async） | 不能（用 use() 读传入的 promise） |
| bundle 体积 | **零 JS**（重量级依赖留在服务端） | 计入 bundle |
| `"use server"` | 不是它的标记 | 不是——**该指令属于 Server Actions**（高频混淆点） |

**Server Actions**（`"use server"` 标记的异步函数）：客户端调用它 = 发起一个序列化参数的 POST，框架负责端点与重放；与 Actions API（useActionState/useOptimistic）组合后，表单提交可以完全不写手写 fetch。**SSR 与 RSC 是正交的两件事**：SSR 解决"首屏 HTML 从哪来"，RSC 解决"客户端 JS 传多少"——Next.js App Router 两者同时启用。

### 12.4 Next.js 与 Partial Pre-rendering

**结论**：Next.js App Router 的本质是 **RSC + 流式 SSR + 文件系统路由**的组合；React 19.2 在底层补齐 **Partial Pre-rendering（部分预渲染）**——面向框架集成的 API（官方未标 experimental）：`prerender` 先产出静态壳并保存 postponed 状态，请求时 `resume`/`resumeAndPrerender` 系列只动态渲染缺口，框架侧由 Next.js 的 cacheComponents 落地，应用开发者不直接触达这套底层 API。

选型立场：**用 RSC 就应该用框架**（Next.js/RedwoodJS 等）——RSC 的 bundler 集成 API 在 React 19.x 的小版本间不受 semver 保护，自研集成是高危动作；Next.js 之外还有 Remix/React Router 7（loader + SSR，不做 RSC）等路线。RSC 安全事件（2025-12 官方两次安全公告）说明"关注框架升级节奏"也是工程素养的一部分。

SSR 模式对比、水合时序图与 mismatch 全清单见 [SSR 与 Server Components](ssr-and-server-components.md)。

---

## 13. 工程踩坑与场景设计

### 13.1 高频踩坑清单

| # | 坑 | 根因 | 修复 |
| --- | --- | --- | --- |
| 1 | 改了 state 界面不更新 | 直接 mutate 对象/数组，引用没变 | 不可变更新（8.4） |
| 2 | 列表插入后输入框内容错乱 | key 用 index（4.3） | 稳定业务 id |
| 3 | setState 后立刻读 state 是旧值 | 调度语义 + 闭包快照（6.2/6.4） | 函数式更新 / Effect |
| 4 | Effect 无限循环 | 依赖里有每次渲染新引用的对象/函数 | 依赖收敛为原始值 / useMemo / useEffectEvent |
| 5 | 切换路由后定时器还在跑 | Effect cleanup 漏写 | 订阅/定时器/abort 对称清理（7.2） |
| 6 | Context 一变全页重渲染 | value 未 memo 或未拆分 | 拆 Context + useMemo value（8.3） |
| 7 | memo 组件照样渲染 | props 传内联对象/函数/children | 三件套配套使用（8.2） |
| 8 | 水合 mismatch 警告 | 两端渲染不一致（12.2） | 两端一致化 / suppressHydrationWarning |
| 9 | 直接操作 DOM 后界面"回退" | React 的下一次渲染覆盖手改 | 用 state 表达、或 uncontrolled + ref |
| 10 | useEffectEvent 不存在报错 | React 版本 < 19.2 | 升级或用 ref 过渡方案 |

### 13.2 场景设计对照表

| 需求 | 方案 | 关键点 |
| --- | --- | --- |
| 万行列表流畅滚动 | 虚拟列表（react-window 等）+ 稳定 key + 行组件 memo | 行高不定时测量；滚动容器与窗口监听的选择 |
| 大表单（几十字段） | 非受控 + react-hook-form（内部订阅、按字段隔离渲染） | 别把每个输入都做成受控全局 state |
| 搜索框联动大列表 | useDeferredValue/useTransition + TanStack Query 缓存 | 紧急更新（输入框）与过渡更新（列表）分离 |
| 弹层/Toast | Portal + 状态收敛（Provider 单实例） | 事件仍按 React 树冒泡；动画退出期保留 DOM |
| 错误兜底与上报 | 按业务区块包 ErrorBoundary + root onCaughtError 上报 + captureOwnerStack（dev） | 事件与异步错误自行 try/catch / .catch |
| 微前端多 React 版本共存 | React 17+ root 级事件委托是前提；共享依赖（externals）优先 | document 级委托的旧版本会互相干扰 |
| 权限与主题下发 | Context（低频）或路由级状态；高频数据走 store | Context 不是状态库（10.1） |

### 13.3 排查工具箱

| 工具 | 用途 |
| --- | --- |
| React DevTools Profiler | 记录 commit：谁渲染了、耗时多少、props 变化原因 |
| React Performance Tracks（19.2+，Chrome DevTools） | Scheduler/Components 轨道：更新由谁调度、什么优先级、是否被阻塞 |
| `why-did-you-render` | 开发期打印"这个 memo 组件为什么又渲染了" |
| `eslint-plugin-react-hooks`（v6 起 flat config 默认） | Hooks 规则与依赖数组的第一道防线 |
| React Compiler 的 ESLint 插件 | 扫描违反 Rules of React 的代码，为启用 Compiler 做准备 |

---

## 14. 版本演进时间线（16 → 17 → 18 → 19 → 19.3）

| 版本 | 时间 | 关键特性 | 面试价值 |
| --- | --- | --- | --- |
| React 16（16.0） | 2017-09 | **Fiber 重写**（可中断渲染的架构地基）、ErrorBoundary、Portals、Fragment；16.6 加 memo/lazy/Suspense | 架构转向的起点 |
| React 16.8 | 2019-02 | **Hooks** | 函数组件时代的开端 |
| React 17 | 2020-10 | "零新特性"版本：**事件委托 document → root 容器**、新 JSX transform（jsx-runtime）、支持多版本渐进升级 | 讲清"为什么没有特性反而是重点" |
| React 18 | 2022-03（npm 发布 03-08，官方博客 03-29） | **并发渲染**：createRoot、自动批处理全场景化、useTransition/useDeferredValue、Suspense 流式 SSR、useSyncExternalStore/useId/useInsertionEffect、StrictMode 双执行 | 并发模型必考 |
| React 19.0 | 2024-12-05 | **Actions**（useActionState/useFormStatus/useOptimistic）、`use()`、**ref 作为 prop**（forwardRef 未移除，参考页标 Deprecated）、ref cleanup 函数、RSC/Server Actions 稳定、`<title>/<meta>` 元数据提升、水合错误 diff 化；移除 legacy API（ReactDOM.render、字符串 ref、旧 Context 等） | 现代基线 |
| React 19.1 | 2025-03-28 | **Owner Stacks / captureOwnerStack**（dev-only 调试栈）、Suspense/水合调度优化、React.act 从生产构建移除 | 调试能力加分项 |
| React 19.2 | 2025-10-01 | **Activity**（hidden 保留状态卸载 Effect）、**useEffectEvent** 稳定、React Performance Tracks、cacheSignal、Partial Pre-rendering resume API、useId 前缀改 `_r_` | 状态保留与调试新解法 |
| React Compiler v1.0 | 2025-10-07 | 编译期自动 memo 化正式发布（Beta 于 2024-10） | 性能模型转折点 |
| React 19.3 | 2026-09-09 | **ViewTransition** 组件与 **Fragment Refs**（FragmentInstance：监听/焦点/观察器作用于一组 DOM 子节点）转正、`use(browser())` 声明式退出服务端渲染、Trusted Types 支持、**transition 独立渲染**（慢 transition 不阻塞无关 transition） | 最新特性储备题 |

组织侧里程碑：React 基金会于 2025-10 宣布、**2026-02-24 正式成立**（Linux Foundation 托管，React/React Native/JSX 脱离 Meta 独立治理）。

**能说清"17 为什么没有新特性（事件委托与 transform 是为渐进升级铺路）"和"18 的并发到底改了什么（可中断 render + 优先级 + 批处理范围）"，就已经超过大多数候选人。**

---

## 15. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | React 核心心智模型 | UI=f(state)：声明式描述 + 状态单向流动 |
| 2 | JSX 本质 | 语法糖，编译成 jsx-runtime 的 jsx() 调用，产出 ReactElement 对象 |
| 3 | ReactElement 是什么 | 描述 UI 的普通 JS 对象：type/props/key/ref（children 在 props 里） |
| 4 | 虚拟 DOM 的价值 | 声明式编程模型 + 跨平台描述层，不是"比手写 DOM 快"的性能银弹 |
| 5 | Fiber 是什么 | 可中断渲染架构；fiber 是带链表指针与调度信息的工作单元 |
| 6 | 双缓冲是什么 | current 与 workInProgress 两棵树交替，commit 后指针互换 |
| 7 | render 和 commit 区别 | render 可中断可丢弃必须纯；commit 同步不可中断（DOM 半改不可接受） |
| 8 | 时间切片靠什么实现 | scheduler 包 + MessageChannel 宏任务 + 每片约 5ms 检查让路 |
| 9 | lanes 是什么 | 31 位位图优先级模型，取代 expirationTime，支持按 lane 批量 bailout |
| 10 | diff 三大策略 | 同层比较、type 不同整子树重建、key 标识身份 |
| 11 | 多节点 diff 怎么跑 | 两轮循环：第一轮同序复用，第二轮按 key 查 Map 处理剩余 |
| 12 | key 为什么不能用 index | 插入/删除时身份错位，状态错绑，丢移动优化 |
| 13 | key 的要求 | 兄弟间稳定唯一，无需全局唯一 |
| 14 | 组件通信方式 | props/回调/提升/Context/ref/Portal/外部 store/URL |
| 15 | HOC 的缺点 | 嵌套地狱、props 冲突、ref 转发麻烦、静态方法丢失 |
| 16 | Hook 为什么不能条件调用 | 状态存链表按调用顺序对齐，错位就读到别的 Hook 的状态 |
| 17 | setState 是异步的吗 | 不是异步 API，是调度语义：入队 + 批处理，调用后不立即渲染 |
| 18 | 18 的自动批处理 | promise/setTimeout/原生事件里也合并渲染；flushSync 强制同步 |
| 19 | 函数式更新的作用 | 按序重放队列，免疫闭包旧值与批处理合并 |
| 20 | 闭包陷阱三解法 | 函数式更新、useRef、useEffectEvent |
| 21 | useLayoutEffect vs useEffect | paint 前同步 vs paint 后异步调度 |
| 22 | 依赖数组语义 | Object.is 浅比较；省略 = 每次都跑；对象/函数依赖要稳定引用 |
| 23 | StrictMode 双执行 | 仅开发期，检测副作用不纯/清理不对称；生产不执行 |
| 24 | useEffectEvent | 19.2 稳定：Effect 内读最新值、不进依赖数组的事件逻辑 |
| 25 | memo 三件套关系 | memo 靠 props 浅比较生效，useMemo/useCallback 提供引用稳定 |
| 26 | memo 何时失效 | 内联引用 props、children 未稳定、Context 变化穿透 |
| 27 | React Compiler | 编译期自动 memo 化，v1.0 于 2025-10；要求遵守 Rules of React |
| 28 | 合成事件 | 统一委托 + 包装的跨浏览器事件系统，抹平差异并接优先级调度 |
| 29 | React 17 事件委托变化 | document 改到 root 容器，支持多版本共存与渐进升级 |
| 30 | 受控 vs 非受控 | value+onChange 驱动 vs defaultValue+ref；file input 只能非受控 |
| 31 | useSyncExternalStore | 外部 store 标准订阅 API，解决并发渲染下的撕裂 |
| 32 | Redux 数据流 | dispatch(action) → 纯 reducer 产新 state → subscribe 通知 |
| 33 | 中间件原理 | 函数式增强 dispatch：compose(中间件)(原 dispatch) |
| 34 | Zustand vs Jotai | 外部 store + selector vs 原子化依赖图（Recoil 已归档） |
| 35 | TanStack Query 管什么 | server state：key 缓存 + staleTime + 失效重取，不是全局状态库 |
| 36 | useTransition | 把更新标记为可打断的 transition，isPending 提供进度态 |
| 37 | use() | 渲染期读 promise/Context，可条件调用；promise 必须可缓存 |
| 38 | Activity | 19.2：hidden 模式保留状态但卸载 Effect，空闲时才处理更新 |
| 39 | RSC 是什么 | 服务器运行、零客户端 JS、不交互的组件；"use client" 划边界 |
| 40 | 水合 mismatch 常见原因 | 时间/随机/locale 两端不一致、无效嵌套、浏览器扩展注入 |

---

## 16. 面试答题模板与反问

### 16.1 万能结构：背景 → 方案 → 权衡 → 结果

问"你做过什么 React 性能优化"：

> **背景**：交易列表页（千行级）在筛选联动时输入卡顿，Profiler 显示输入框每次按键都触发整表重渲染。
> **方案**：三层拆解——输入框更新与列表更新分离（列表 setState 包进 startTransition）；行组件 memo + 稳定 id 作 key，单元格数据用 TanStack Query 缓存；筛选状态放 URL（可分享 + 天然防抖语义）。
> **权衡**：没有上虚拟列表——真实数据量千级，memo + transition 已达标，虚拟列表的行高测量与无障碍成本不值得；预留了接入方案。
> **结果**：输入延迟从 200ms+ 降到 16ms 帧预算内；沉淀了"紧急/过渡更新分离 + 行级 memo"的团队规范。

### 16.2 不会答时怎么办

不要编。可以说：

- "这块我没有生产实践过，我的理解是……（讲机制层面），如果落地我会先写最小 demo 验证。"
- 把问题拉回相邻领域："这个和 useEffect 依赖数组的问题同源，本质都是引用稳定性……"

面试官更怕"张口就来"，不怕"知道边界"。

### 16.3 可以反问的问题

- 团队现在用 React 多少版本？React Compiler 和 RSC 有规划吗？
- 状态管理选了什么、为什么？server state 用的是 TanStack Query 还是框架方案？
- 性能有预算吗（INP/LCP）？Renderer 侧用什么监控（Profiler / Performance Tracks / Sentry）？

这些问题能让面试官感觉你维护过真实的 React 工程，而不是只写过 demo。

---

## 17. 参考资料

- React 官方文档：<https://react.dev/learn>（声明式、渲染纯函数、状态管理思想）与 <https://react.dev/reference/react>（全部 Hook 与 API 精确定义）
- React 官方博客：<https://react.dev/blog>（版本特性以官方博客为准，本文版本口径的主要来源）
  - *React v19*（2024-12-05）、*React 19.2*（2025-10-01）、*React 19.3*（2026-09-09）、*React Compiler v1.0*（2025-10-07）、*React v18.0*（2022-03-29）、*The React Foundation*（2026-02-24）
- Dan Abramov，*A Complete Guide to useEffect*：<https://overreacted.io/a-complete-guide-to-useeffect/>（Effect 心智模型的源头长文）
- 关键源码锚点（facebook/react 仓库 v19.3.0，`文件#函数`）：
  - `packages/react/src/jsx/ReactJSXElement.js`：jsx-runtime 元素创建
  - `packages/react-reconciler/src/ReactFiberWorkLoop.js#performConcurrentWorkOnRoot`：并发渲染主循环与时间切片入口
  - `packages/react-reconciler/src/ReactFiberBeginWork.js`：beginWork 与子节点分发
  - `packages/react-reconciler/src/ReactChildFiber.js#reconcileChildFibers`：多节点 diff 两轮循环
  - `packages/react-reconciler/src/ReactFiberHooks.js#renderWithHooks`：Hook 链表与 dispatchSetState
  - `packages/react-reconciler/src/ReactFiberLane.js`：lanes 优先级模型
  - `packages/scheduler/src/Scheduler.js`：MessageChannel 时间切片调度
  - `packages/react-dom-bindings/src/events/ReactDOMEventListener.js`：root 级事件委托
- 《React 设计原理》卡颂 —— Fiber 架构与并发渲染的中文系统讲解
- React 版本归档：<https://react.dev/versions>（各版本 release 记录与博客索引）

---

## 附：一页速记

**模型层**
1. UI=f(state)；渲染必须纯，副作用进 Effect；状态不可变更新。
2. JSX → jsx-runtime → ReactElement（type/props/key/ref）；虚拟 DOM 是编程模型不是性能银弹。
3. Fiber = 可中断渲染：链表工作单元 + 双缓冲；render 可中断纯计算，commit 同步不可打断。

**Diff 层**
4. 同层比较、type 不同重建、key 定身份；多节点两轮循环（先顺序后按 key）。
5. key 用 index 的三个坑：插入删除错位、状态错绑、丢移动优化。

**Hooks 层**
6. Hook 状态存链表按调用顺序对齐——所以不能条件调用；`use()` 是唯一例外。
7. setState 不是异步是调度：入队 + 批处理；18 起全场景批处理，flushSync 强制同步。
8. 闭包陷阱三解法：函数式更新、useRef、useEffectEvent（19.2）。
9. useEffect paint 后异步、useLayoutEffect paint 前同步；cleanup 对称；StrictMode 开发期双跑。

**性能层**
10. 优化三层：渲染得少（状态下放/memo/拆 Context）、渲染得快（不可变/useMemo）、不挡交互（transition）。
11. memo 三件套是组合拳：引用不稳定全白搭；Context 变化穿透 memo。
12. React Compiler v1.0（2025-10）：编译期自动 memo，前提是遵守 Rules of React。

**事件与表单层**
13. 合成事件委托在 root 容器（17 起）；离散事件同步 lane、连续事件低 lane。
14. 受控 = state 驱动 + onChange；非受控 = defaultValue + ref；file input 只能非受控。
15. React 19 表单 Actions：useActionState/useFormStatus/useOptimistic 收编模板代码。

**状态层**
16. server state ≠ client state；外部 store 标准订阅是 useSyncExternalStore（防撕裂）。
17. Redux：dispatch → 纯 reducer → subscribe，中间件是 dispatch 增强；新项目用 RTK。
18. Zustand 是外部 store，Jotai 是原子依赖图；Recoil 已归档；TanStack Query 管"缓存"不管"全局状态"。

**并发与 19 层**
19. 并发渲染 = 可中断 + 优先级 + 可丢弃重来，不是多线程；useTransition 包动作、useDeferredValue 包值。
20. use() 渲染期读 promise/Context；Actions 收编异步提交；Activity 保留状态卸载 Effect（19.2）；ViewTransition/Fragment Refs 转正（19.3）。

**SSR 层**
21. SSR 首屏 HTML，RSC 省客户端 JS，两者正交；水合 mismatch 源于两端渲染不一致。
22. Server Actions 的 `"use server"`；RSC 不需要它——这是最高频混淆点。

**一句话**
> React 的所有面试题，最终都指向同一个判断：**你知不知道自己正在用"运行时 diff + 调度"换取声明式与并发能力，并且清楚这套交换在哪里失效——引用稳定性、渲染纯度、Effect 边界——代价由谁来承担。**
