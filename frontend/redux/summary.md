# Redux 常见面试题总结

> 一句话概括：Redux 面试考的从来不是"背 API"，而是"你能不能为 **单向数据流 + 纯函数 reducer + 不可变更新**这套模型说清楚它**为什么这样设计、在哪里会失效、代价由谁承担**"。

预计阅读时间：大约 90 分钟

本文按面试真实提问顺序组织：基础认知 → store 与 reducer → 不可变更新 → 中间件与异步副作用 → react-redux 绑定 → Redux Toolkit 工程化 → RTK Query 与 server state → 性能优化与规范化 → 选型与生态演进 → 工程踩坑与场景设计 → 快问快答。每题给出**一句话结论 + 展开要点 + 追问方向**，机制深挖（源码走读、迁移清单、缓存生命周期）交给对应专题（相对链接），方便临场组织语言。

版本基线（2026-11 实测 npm latest，均已对照 registry 核实）：@reduxjs/toolkit 2.16.0、react-redux 9.3.1（要求 React 18+，订阅基于 useSyncExternalStore 家族 API——v9 的 useSelector 走 `use-sync-external-store/with-selector.js` 变体）、legacy redux 核心包 5.0.1、reselect 5.3.0、Immer 11.x（RTK 内置自己的 Immer，随 RTK 打包）、redux-saga 1.6.0（多年无新版本，遗留维护）、React 19.3（React 主题统一基线）。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"useSelector 为什么总是重渲染"，答"因为 state 变了"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> `useSelector` 默认做**严格 `===` 引用比较**：store 一变就重跑你的 selector，新旧结果引用相同就跳过渲染。**所以 selector 每次返回新对象/新数组必重渲染**——`state => ({ a: state.a, b: state.b })`、`state => state.list.filter(...)` 都是典型事故源；这是与 `connect` 的历史差异（后者对 mapState 结果默认浅比较）。解法三选一：把 selector 收窄到原始值、用 `createSelector` 记忆化、或传 `shallowEqual` 作第二参数。我们排查过一个"任意 action 都让表格重渲染"的页面，根源就是未记忆化的 filter selector，收窄输入 + `createSelector` 后只在数据真变时重算。

同一套四段式也适用于"applyMiddleware 原理"：① 结论——中间件是对 dispatch 的函数式增强链；② 机制——`mw = ({getState, dispatch}) => next => action => ...` 三层柯里化，`compose` 把链包回一个 dispatch；③ 边界——链内的 `next` 只走下一层，`dispatch` 会从链首重放全链，混用会产生日志重复；④ 实践——logger 放链尾贴近真实 dispatch，重放类逻辑（打点、埋点）放链首。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | createSlice 怎么定义、dispatch 怎么发 | 熟悉 RTK 全家桶写法 |
| 懂不懂原理 | applyMiddleware 怎么实现、useSelector 为什么严格比较 | 能讲清洋葱链、订阅与引用比较 |
| 能不能扛事 | 重渲染事故怎么排查、请求缓存怎么分层、legacy 怎么迁 RTK | 有排查思路和工程预案 |
| 有没有判断力 | 这个项目该不该用 Redux、server state 放哪 | 能说"不该用"的理由 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.1、3.1~3.2、6.1~6.3、7.1、11 快问快答 |
| 中级（1~3 年） | 2、4、5 全部，6.4~6.5、8.1~8.2 |
| 高级（3 年+） | 4.3~4.4、7.2~7.4、8.3~8.4、9.4、10 全部 |
| 选型/架构 | 1.4、7.5、9 全部，重点看每节的"边界"段落 |

### 0.4 本主题专题目录

本主题按「一份总结 + 若干专题」组织，本文给结论与展开要点，机制深挖见下表（专题文档开头有回本文的链接）：

| 文档 | 内容 |
| --- | --- |
| [核心三原则与 store 机制](core-principles-and-store.md) | 三原则动机、createStore/combineReducers 源码走读、store enhancer、不可变更新与 Immer、时间旅行 |
| [中间件与副作用管理](middleware-and-side-effects.md) | applyMiddleware/compose 洋葱链源码、thunk/saga/listenerMiddleware、竞态治理 |
| [react-redux 绑定层](react-redux-binding.md) | Provider 与 useSelector 订阅机制、connect 对比、v8→v9 useSyncExternalStore 演进、重渲染事故 |
| [Redux Toolkit 2.x 工程化](redux-toolkit-deep-dive.md) | createSlice/createAsyncThunk/configureStore、TypeScript 集成、样板治理 |
| [RTK Query 与 server state](rtk-query-and-server-state.md) | createApi、缓存生命周期与 tag 失效、乐观更新、vs TanStack Query |
| [性能优化与状态规范化](performance-and-normalization.md) | Reselect 记忆化、createEntityAdapter 规范化、重渲染排查与工程组织 |
| [生态演进与选型](ecosystem-evolution-and-selection.md) | 从 Flux 到 RTK 演进史、2026 选型判断、SSR/RSC 工程账、迁移路径 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

本文目录：

1. 基础认知
2. store 与 reducer
3. 不可变更新
4. 中间件与异步副作用
5. react-redux 绑定
6. Redux Toolkit 工程化
7. RTK Query 与 server state
8. 性能优化与规范化
9. 选型与生态演进
10. 工程踩坑与场景设计
11. 快问快答 40 题
12. 面试答题模板与反问
13. 参考资料

---

## 1. 基础认知

### 1.1 Redux 是什么、解决什么问题

**结论**：Redux 是一个**与框架无关的 JS 状态容器库**，用「单一 store + 只读 state + 纯函数 reducer」三个约束，把"应用状态如何变化"从散落在各处的赋值语句，收敛成**可记录、可回放、可预测的事件流**。

它诞生的背景决定了它的价值观（2015 年，Dan Abramov 综合 Facebook Flux 架构与 Elm 语言思想而作）：

| 当年的问题 | Redux 的回答 |
| --- | --- |
| 状态变化散落在组件里，出了 bug 不知道谁改的 | 每次变更 = dispatch 一个 action（描述"发生了什么"）+ 一个 reducer（纯函数计算新状态），变更链路唯一 |
| 多个组件共享状态靠层层 props 透传（prop drilling） | 全局一棵状态树，组件按需订阅切片 |
| 异步逻辑（请求、定时）与 UI 更新混在一起 | 副作用收进中间件层，reducer 保持纯函数 |

代价也由此而来：**样板代码**（旧写法要手写 action type/creator/reducer 三件套）、**心智约束**（必须遵守纯函数与不可变）、**规模错配**（小项目用它是杀鸡用牛刀）。这三条代价分别由 RTK（第 6 章）、Immer（第 3 章）与"什么时候不该用"（9.3）来回应。

### 1.2 三原则与单向数据流

**结论**：官方三条原则——**单一数据源（single source of truth）**、**state 只读**、**纯函数变更**——每一条都不是哲学口号，而是被下游机制依赖的工程约定。

| 原则（官方口径） | 依赖它的机制 |
| --- | --- |
| 全局状态存在单一 store 的一棵对象树里 | DevTools 全局视图与时间旅行、跨模块共享、`combineReducers` 的分治 |
| 改变 state 的唯一方式是 dispatch 一个描述"发生了什么"的 action | 变更可审计（action 日志）、可序列化、可回放 |
| 变更由纯函数 reducer 完成（同输入必同输出、无副作用） | 可单元测试、可重放（replay）、时间旅行不出错 |

```mermaid
flowchart LR
    ST["State<br/>（单一 store，只读）"] --> UI["UI"]
    UI -->|"用户交互"| ACT["dispatch(action)<br/>plain object 描述发生了什么"]
    ACT --> MW["中间件链<br/>（副作用住在这里）"]
    MW --> RED["reducer（纯函数）<br/>(state, action) => newState"]
    RED --> NEW["新 State（不可变替换，新引用）"]
    NEW --> SUB["store 同步通知订阅者"]
    SUB --> US["useSelector 引用比较<br/>变了才重渲染"]
    US --> UI
```

这张图是全篇的地图：第 2 章讲 store 这条回路本身，第 3 章讲"不可变替换"为什么必须，第 4 章讲中间件这层扩展点，第 5 章讲 react-redux 怎么把"订阅"接到 React 上。

**追问：这三原则在 RTK 时代还成立吗？** 成立——官方文档明确"RTK 仍然是 Redux"：还是一个 store、还是 dispatch action、还是 reducer 不可变更新，只是把样板压缩了。面试里能主动补这句，说明你分得清"机制"与"写法"。

### 1.3 Redux 与 React 的关系：Redux 本身不依赖 React

**结论**：redux 核心包是一个纯 JS 库，零 React 依赖——它的"官方绑定层"是 react-redux；这也是"Redux 是不是 React 的东西"这个陷阱题的标准答案。

| 包 | 角色 | 当前版本（2026-11 实测） |
| --- | --- | --- |
| redux | 核心：createStore/combineReducers/applyMiddleware/compose | 5.0.1（legacy，官方不建议直接安装） |
| react-redux | React 绑定：Provider/useSelector/useDispatch/connect | 9.3.1（要求 React 18+） |
| @reduxjs/toolkit | 官方全家桶：内含 redux 核心并 re-export 全部 API | 2.16.0 |

三个推论常被拿来当考题：

- **RTK 用户不需要安装 redux 核心包**——RTK 包装它并 re-export 全部方法与类型（官方迁移指南原文）；
- **useReducer + Context 能搭出"本地 Redux"**（reducer 管变更、Context 管分发），合法但有上限——Context 是广播不是订阅，性能模型不同（详见 [React 状态管理与选型](../react/state-management.md) 第 2 章）；
- **react-redux 9.x 基于内置 `useSyncExternalStore`**（React 18+），这是外部 store 接入并发渲染的标准协议——防撕裂的机制属于 React 层，见 5.2 与 [React 主题总结](../react/summary.md) 第 10 章。

### 1.4 RTK 是"今天的 Redux"

**结论**：官方文档的立场非常明确——"我们特别建议用户使用 Redux Toolkit（@reduxjs/toolkit 包），今天**任何新的 Redux 代码都不应再直接使用 legacy redux 核心包**"。面试答 Redux，先报 RTK 再讲底层机制，是 2026 年的正确姿势。

RTK 一次性解决旧 Redux 的三大痛点：

| 痛点 | RTK 的回应 |
| --- | --- |
| store 配置繁琐（thunk、DevTools、中间件要手动接） | `configureStore` 一行，默认带齐 thunk + DevTools + 开发期防错检查 |
| action type/creator/reducer 三处手写、靠字符串对齐 | `createSlice` 一处定义，自动生成 action creator 与 type |
| 手写不可变更新易错（忘展开、误 mutate） | 内置 Immer，"可变语法"产出不可变快照 |

它还内置了 `createAsyncThunk`（异步请求三段式）、`createListenerMiddleware`（响应式副作用）、`createEntityAdapter`（状态规范化）、Reselect（记忆化选择器）与 RTK Query（数据请求缓存），覆盖第 4、7、8 章的全部考点。

---

## 2. store 与 reducer

### 2.1 dispatch 的完整时序

**结论**：`dispatch(action)` 是全库唯一的状态变更入口，内部三步全部**同步**执行：校验 → 跑 reducer → 通知订阅者，最后返回 action 本身。

```mermaid
sequenceDiagram
    participant C as 组件 / 中间件
    participant S as store.dispatch
    participant R as rootReducer
    participant L as listeners
    C->>S: dispatch(action)
    S->>S: 校验 plain object、action.type 为字符串
    S->>R: current = reducer(current, action)（同步执行）
    R-->>S: 返回新 state（不可变替换）
    S->>L: 对监听器列表的副本逐个同步回调
    L-->>C: useSelector 订阅回调 → 重跑 selector → 引用比较 → 决定渲染
    S-->>C: 返回 action
```

三个高频细节：

- **reducer 在 dispatch 内同步执行**，`getState()` 返回的是当前 state 的引用——dispatch 之后立刻 getState 能拿到新值（但 React 组件里"立刻读到"与"立刻重渲染"是两回事，见 5.2）；
- **reducer 里不能 dispatch**：dispatch 期间再触发 dispatch 会直接抛错（"Reducers may not dispatch actions"）——这是纯函数约束的运行时兜底；
- **通知是同步遍历监听器快照**：通知过程中新订阅/退订不影响本轮——redux 5 源码里监听器容器是 Map，增删只写 `nextListeners`（copy-on-write），通知前先 `currentListeners = nextListeners` 转正快照再 forEach（源码走读见 [核心三原则与 store 机制](core-principles-and-store.md)）。

**追问：dispatch 返回什么？** 返回 action 本身。看似无用，实则支撑了 thunk 的写法（`dispatch(addTodo(x))` 返回值可继续用）。

### 2.2 subscribe 与通知语义

**结论**：store 是观察者模式的最小实现——`subscribe(listener)` 注册回调并返回退订函数；通知发生在**每次 dispatch 之后、同步**，listener 里 `getState()` 拿到的已经是新 state。

要点：

- 通知**不携带 action**：listener 拿不到"刚才发生了什么"，想知道就得对比前后 state 或读 DevTools——react-redux 内部正是自己包了一层订阅、用通知时机去跑 selector；
- 同一批次里多次 dispatch（如 React 18 自动批处理场景）会触发多次通知，但 React 的批处理会把对应渲染合并成一次——**"多次通知"与"一次渲染"不矛盾**（react-redux 9.0.3 起已移除对 `unstable_batchedUpdates` 的依赖，因为 React 18 全场景自动批处理后它成了 no-op）；
- RTK 2.0 起 `configureStore` 默认启用 `autoBatchEnhancer`：把连续的"低优先级 action"（RTK Query 内部 action 多属此类）的通知延迟合并，减少无意义的 UI 更新。

### 2.3 combineReducers：状态树的分治

**结论**：`combineReducers({ users: usersReducer, posts: postsReducer })` 把根 reducer 拆成若干 slice reducer，每个只收到**自己 key 对应的 state 分片**与完整 action——关心谁的事就归谁管。

机制要点：

- 首次 dispatch 一个内部 INIT action（`@@redux/INIT...`）驱动各 slice 用 `initialState` 初始化；
- **slice reducer 对不认识的 action 返回原 state（引用不变）**——combineReducers 会保留该分片的旧引用，这是"无关 action 不触发该切片订阅者重渲染"的底层保障；
- 某个 slice 返回 `undefined` 会直接报错（防止"reducer 写错把 state 清空"）；
- 顶层 state 形状 = combineReducers 的 key 结构，**浅合并**——嵌套更深的状态组织交给 `createSlice` + `createEntityAdapter`（8.3）。

**追问：为什么需要"返回原引用"这个约定？** 因为下游所有的变更检测（useSelector、React.memo、Reselect）都是引用比较。引用不变 = 没变，这套 O(1) 判断的全链路都建立在 reducer 纪律上。

### 2.4 action 为什么必须是 plain object

**结论**：核心 dispatch 只接受可序列化的 plain object（且 `action.type` 必须是字符串，Redux 5 强制）——因为 action 是"已发生事件的记录"，要能进 DevTools、能持久化、能跨端传输、能时间旅行回放。

边界正是考点：**plain object 是 store.dispatch 的约束，不是整个数据流的约束**——thunk 中间件在 action 进入 store 之前就拦截了函数并执行它，所以"dispatch 一个函数"在 thunk 体系下合法，但落到 store 的永远是 plain object。非序列化值（函数、Promise、Symbol、class 实例）塞进 state 或 action，开发期会被 RTK 的序列化检查中间件警告（见 6.4）。

**追问：action 里该放什么、不该放什么？** 放"发生了什么"所需的最小数据（id、参数、payload）；不该放"该做什么"（指令式字段会让 reducer 退化成过程式代码）、不该放回调函数（无法序列化）。

### 2.5 多个 store 行不行

**结论**：技术上可以 `createStore` 任意多个 store，但工程上官方与社区立场一致：**一个应用一棵状态树**——多 store 会让 DevTools 断裂、跨模块共享要手工桥接、时间旅行失去全局语义。

合理的例外与变体：

| 场景 | 做法 |
| --- | --- |
| 模块过大想要"逻辑分片" | 不是拆 store，而是 combineReducers / combineSlices（6.5） |
| 微前端/多应用宿主 | 每个子应用各自 store 是现实选择，跨应用用事件或自定义桥接 |
| SSR（Next.js） | **每个请求一个 store 实例**——这不是"多 store 设计"，是服务端隔离刚需（9.4） |

**追问：为什么当年有人拆 store？** 早期 reducer 文件膨胀后想"物理隔离"，正确解法是模块化组织代码而不是拆运行时；这个回答能展示你对"代码组织"与"运行时结构"的区分。

---

## 3. 不可变更新

### 3.1 为什么强制不可变

**结论**：Redux 强制不可变不是函数式洁癖，是为了把"变没变"的判断降到 **O(1) 引用比较**——这是 `useSelector`、`React.memo`、`useMemo` 依赖数组、Reselect 记忆化全部能工作的共同前提。

| 收益 | 依赖它的机制 |
| --- | --- |
| 变更检测 O(1) | selector 引用比较、memo/依赖数组 |
| 时间旅行调试 | 每个快照不可变 → 可保留、可回放（Redux DevTools） |
| 变更可追溯 | 每次变更 = 一个 action + 一棵新树，历史天然可审计 |
| 结构共享省内存 | 未变化的子树引用直接复用，不必深拷贝 |

反面结论同样重要：**直接 mutate 后引用没变，所有比较全部失效**——"我改了 state 界面不更新"的第一大根因。RTK 的不可变检查中间件在开发期专门抓这个（6.4）。

### 3.2 Immer："可变语法"的边界

**结论**：Immer 用 Proxy 实现"写起来可变、产出不可变"——`createSlice` 的 reducer 拿到的是 draft 代理，你像改普通对象一样写 `state.value += 1`，produce 结束时基于修改路径生成结构共享的新快照。

```js
// createSlice 内部等价于 Immer 的 produce：
reducers: {
  incremented: (state) => { state.value += 1 },   // state 是 Proxy draft
  // ↑ 看似 mutate，实际产出 { ...原树, value: 新值 }，未动子树引用复用
}
```

四个必考边界：

1. **"可变语法"只在 produce/createSlice 的 reducer 函数体内合法**——函数外对象照旧不可变；不要把 draft 存到闭包里跨异步使用（produce 结束后 draft 被 revoke，访问直接报错）；
2. **不能既改 draft 又 return 新值**：要么只改 draft，要么 return 一个全新对象，混用会抛错——这是 Immer 最经典的报错之一；
3. **开发期快照默认被冻结（autoFreeze）**：produce 之后任何后续写入都会抛错，配合不可变检查中间件构成双重防线，这是故意的防错设计而非 bug；
4. **RTK 打包了自己依赖的 Immer 版本**（RTK 2.0 起为 Immer 10.0），用户不需要单独安装或升级 Immer。

**追问：为什么 saga/老项目里常看到手写展开？** legacy redux 没有 Immer，深嵌套只能 `...state.a.b.c` 三层展开——这正是 RTK 用 Immer 治理"不可变更新可读性崩坏"的原因。

### 3.3 不可变的代价账

**结论**：不可变更新每次都分配新对象，代价与三件事成正比——**状态树大小、变更频率、嵌套深度**；RTK 用结构共享把代价压到"变更路径上的对象"级别，但两类场景仍要绕开 store。

| 代价 | 缓解 |
| --- | --- |
| 高频更新 GC 压力（拖拽轨迹、鼠标移动、动画帧） | 这类数据**不进 store**：用 `useRef`、事件回调、或 store 订阅回调直接处理，不触发渲染 |
| 大数组增删（十万行级列表） | 数据规范化（8.3）+ 按 id 定点 update，避免整表 map/spread |
| 深层嵌套更新的心智成本 | Immer 解决；组织上用 `createEntityAdapter` 把嵌套摊平成 `{ids, entities}` |

**追问：既然有代价，MobX 那种可变+自动追踪是不是更优？** 是另一条路线的取舍（隐式依赖追踪换显式纪律），不是谁更优——对比口径见 [React 状态管理与选型](../react/state-management.md) 第 5 章。

---

## 4. 中间件与异步副作用

### 4.1 applyMiddleware：dispatch 的洋葱链

**结论**：中间件是对 `dispatch` 的**函数式包装链**：每个中间件形如 `({ getState, dispatch }) => next => action => ...`，`applyMiddleware` 用 `compose` 把 `[a, b, c]` 组合成 `a(b(c(store.dispatch)))`——请求从外层进、从内层出，reducer 永远处在链的最末端、保持纯函数。

```mermaid
flowchart LR
    A["dispatch(action)"] -->|"进入链首"| T["thunk 中间件<br/>action 是函数？→ 执行它"]
    T -->|"next"| L["logger 中间件<br/>next 前后打日志"]
    L -->|"next"| D["真正的 store.dispatch<br/>→ 校验 → reducer → 通知"]
    D -->|"逐层返回"| L
    L --> T
    T -->|"返回 action"| A
```

源码级三个关键点（逐行走读见 [中间件与副作用管理](middleware-and-side-effects.md)）：

- **middlewareAPI 的 dispatch 是闭包转发**：`dispatch: (...args) => dispatch(...args)` 指向**组装后的最终 dispatch**——中间件内部再 dispatch 会**从链首重放全链**，而 `next` 只交给下一层；这两个语义的区别是源码题的胜负手；
- **三段式柯里化**：第一段注入环境（getState/dispatch）、第二段注入 next、第三段才是处理 action 的函数——这个形状让中间件互相独立、可自由组合；
- **applyMiddleware 返回的是 store enhancer**，与 DevTools 等 enhancer 用 `compose` 再组合一层——"middleware 管 action 流，enhancer 管 store 创建"是两层不同的扩展点。

**追问：中间件的顺序有讲究吗？** 有。链首最先看到 action（适合埋点、重放），链尾最贴近真实 dispatch（适合 logger、thunk 这类"最终放行"逻辑）；RTK 里 listener middleware 官方建议 `prepend` 到链首——它自身的 add/remove listener action 携带函数，必须走在序列化检查中间件之前（action creator 误用检查是另一个中间件的职责）。

### 4.2 redux-thunk：最小的副作用方案

**结论**：thunk 中间件的逻辑一句话说完——action 是函数就执行它（注入 `dispatch` 与 `getState`），否则放行给下一层。它把"异步逻辑"表达成一个返回函数的 action creator。

```js
const fetchUser = (id) => async (dispatch, getState, extra) => {
  dispatch(usersLoading());
  const res = await api.getUser(id);
  dispatch(userLoaded(res.data));
};
```

| 定位 | 说明 |
| --- | --- |
| 优点 | 零概念负担，就地 async/await，RTK 默认内置（`createAsyncThunk` 就是对它的封装） |
| 边界 | 取消、竞态、编排全靠手写；逻辑分散在各 thunk 里，缺乏统一的"监听/响应"模型 |
| 适用 | 大多数应用的请求类副作用；编排复杂度上来才考虑下一节 |

**追问：thunk 的第三个参数 extra 是什么？** configureStore 里传入的注入项（API 客户端、服务实例），让 thunk 不直接 import 单例、便于测试。

### 4.3 saga vs listenerMiddleware：副作用的两代方案

**结论**：redux-saga 用 **Generator + 声明式 effects**（`take`/`fork`/`call`/`put`/`takeLatest`）把副作用组织成可测试的独立任务，是上一代复杂副作用的标准答案；RTK 的 `createListenerMiddleware` 是官方给出的**轻量替代**——监听 action/state 变化后执行 effect 回调，附带 `take`/`condition`/`fork` 等原语覆盖大部分 saga 场景。

| 维度 | redux-saga（1.6.0） | createListenerMiddleware（RTK 内置） |
| --- | --- | --- |
| 形态 | Generator 任务，独立"线程"模型 | 中间件 + listener 注册表 |
| 声明式程度 | 高（yield effects，可逐值断言测试） | 中（effect 是普通函数，`take`/`condition` 原语声明触发点） |
| 触发方式 | `takeEvery`/`takeLatest`/`takeLeading`/`debounce` 等 effect | `type`/`actionCreator`/`matcher`/`predicate` 四选一 |
| 执行时机 | 由 saga 引擎调度 | **root reducer 处理完 action、state 更新之后**（因此提供 `getOriginalState`） |
| 取消/竞态 | 内建（task、race、takeLatest） | `cancelActiveListeners()`、`AbortSignal`、`fork` 子任务 |
| 心智与体积 | 一套 DSL + 引擎，学习成本高、运行时重 | 与 thunk 同级复杂度，随 RTK 附带 |
| 2026 定位 | 遗留系统维护为主（npm latest 1.6.0，多年无新版） | 官方推荐的新默认，数据请求类场景仍首推 RTK Query |

listener middleware 的必考细节（均已对照官方 API 文档核实）：

- **四种触发方式必须恰选其一**：`type`（字符串）、`actionCreator`、`matcher`（如 `isAnyOf(a, b)`）、`predicate`（可纯做状态对比——"state.x 变了吗"不需要 action 参与）；
- effect 回调拿到 `listenerApi`：`dispatch/getState/getOriginalState/extra`，加 `take`、`condition`、`delay`、`fork`、`cancelActiveListeners`、`signal`；
- 官方定位原话："sagas 与 observables 的轻量替代……足以实现 takeLatest、takeLeading、debounce 等常见 saga 模式的等价物，虽然这些方法没有直接内置"。

**追问：saga 的可测试性好在哪？** Generator 的 effects 是**数据**而非执行——`yield call(api, id)` 只产出描述，测试时逐个 `expect(gen.next().value)` 断言即可，不需要 mock 网络。这是它相比 thunk 最有说服力的优势，也是它当年统治复杂后台的原因。

### 4.4 竞态处理：慢请求覆盖新请求

**结论**：竞态的本质是"同一资源的两个请求乱序返回"，Redux 各层都有对应解法——**治理点要么在发起前（条件守卫），要么在返回后（丢弃过期结果）**。

| 方案 | 做法 |
| --- | --- |
| 手写 thunk | 模块级 requestId/latest 标记守卫 + `AbortController` 取消旧请求 |
| createAsyncThunk | `condition: (arg, { getState }) => boolean` 发起前守卫（去重、背压）；`thunkAPI.abort()` 触发 rejected |
| redux-saga | `takeLatest` 自动取消上一个未完成任务 |
| listenerMiddleware | effect 内 `cancelActiveListeners()` / `take` + `debounce` 模式 |
| RTK Query | 自动：每个 `queryCacheKey` 独立管理请求与订阅，重取自动带取消 |

通用判断：**能交给 RTK Query 的竞态不要手写**（第 7 章）；必须手写的（如非请求类异步）优先用"latest 标记丢弃过期结果"而不是"取消旧请求"——取消不一定真能阻止服务端处理，丢弃才是最终防线。

---

## 5. react-redux 绑定

### 5.1 Provider 存什么

**结论**：`<Provider store={store}>` 往 React Context 里放的是 **store 实例本身，不是 state**——store 实例在应用生命周期内引用不变，Context value 永不变化，所以 Provider 这层不引发任何重渲染。

这个设计是理解 react-redux 的钥匙：**数据更新不走 Context 传播，走 store 订阅**。如果 Context 里放 state，就退回了"Context 广播"的性能模型（5.4）；放实例，则把"变化检测"完全交给 5.2 的订阅 + selector 机制。`useDispatch`/`useStore` 只是"从 Context 把实例取出来"的便捷 hooks。

**追问：多套 store 能不能用多个 Provider？** 能——Provider 接受自定义 context（`createStoreHook`/`createSelectorHook` 工厂），微前端隔离场景会用；默认全应用共享一个 `ReactReduxContext`。

### 5.2 useSelector：订阅与严格比较

**结论**：`useSelector(selector, equalityFn?)` 每次调用建立**独立订阅**（基于 React 18 内置 `useSyncExternalStore`），store 变化时重跑 selector 并做**默认严格 `===` 引用比较**——结果引用变了才重渲染组件。

官方文档原文要点（已核实）：

- "useSelector 使用严格的 `===` 引用比较，**默认不是浅比较**"；
- "每次调用 useSelector 都创建对 store 的**独立订阅**"（同一组件多次调用是多次订阅，靠 React 批处理合并渲染）；
- "**每次都返回新对象的 selector 默认必然强制重渲染**"。

机制时序（与 2.1 衔接）：dispatch → reducer → store 通知 → 每个 `useSelector` 的订阅回调执行 → 各自重跑 selector → `===` 比较 → 不相等才标记该组件重渲染。**订阅粒度由 selector 决定**，这是 Redux 体系重渲染治理的全部原理。

开发期防错（dev only，可经 Provider props 或 `devModeChecks` 选项配置；`stabilityCheck` 为 v8.1.0 引入、`identityFunctionCheck` 为 v9.0.0 引入——v9 前名为 `noopCheck`）：

| 检查 | 抓什么 |
| --- | --- |
| `stabilityCheck` | selector 同输入跑两次返回不同引用 → 警告（不稳定 selector 是重渲染事故第一来源） |
| `identityFunctionCheck` | `state => state` 整树订阅 → 警告（等价于把所有变化都接到自己组件上） |

**追问：它和 React 的 `useSyncExternalStore` 什么关系？** react-redux v8 开始把内部订阅管理迁移到 `useSyncExternalStore`（当时靠 shim 兼容 React 16/17），v9 起要求 React 18、直接用内置实现省掉 shim——防撕裂（tearing）协议由 React 保证：并发渲染中断期间外部 store 变化，提交前会复查快照、不一致就同步重渲染（机制详见 [React 状态管理与选型](../react/state-management.md) 第 3 章）。

### 5.3 connect vs hooks

**结论**：hooks 是现在的主流写法，connect 在两类场景仍有工程价值；两者的核心差异在**比较算法与渲染隔离**。

| 维度 | connect(mapState) | useSelector |
| --- | --- | --- |
| 比较算法 | mapState 结果**默认浅比较**（可自定义） | **默认严格 `===`**（可选传 equalityFn） |
| 订阅次数 | **每个组件一次订阅**，mapState 一次算完 | 每次调用独立订阅 |
| 父组件引起的重渲染 | 能拦截（内部 shouldComponentUpdate 跳过） | **不拦截**——hooks 组件照常被父级渲染波及，需要自己包 `React.memo` |
| 形态 | HOC 包裹，props 注入 | Hook，函数组件内灵活取值 |
| 迁移趋势 | 存量代码兼容维护 | 官方现代默认 |

选型口径：新代码一律 hooks；高频重渲染的大组件、从 class 时代迁移的存量树、需要把"多个字段的合并比较"集中管理的场景，connect 的浅比较模型反而更省事。

**追问：connect 的 shallowEqual 为什么默认浅比较而 hooks 不？** 历史：connect 时代（2016）mapState 常返回合并对象，浅比较是必要默认；hooks API（7.1，2019）选择了更严格、更可预测的默认，把"要不要浅比较"变成显式决策——两个默认值的差异本身就是面试爱考的"API 设计权衡"案例。

### 5.4 为什么不用 Context 直接传 state

**结论**：Context 是"传值"机制不是"订阅"机制——value 引用一变，**所有消费者全量重渲染**，没有 selector 粒度、没有比较函数、没有 DevTools 时间旅行；而 selector 订阅的重渲染面是 O(用到该字段的组件数)。

React 官方对 Context 的定位是低频全局值（主题、locale、当前用户）；高频共享状态用 Context 的正确替代物就是"外部 store + 订阅"，react-redux 的架构（Context 只放实例）本身就是这个结论的最佳注释。完整机制分析、手写最小 store 对照、Zustand 与 react-redux 的实现差异，见 [React 状态管理与选型](../react/state-management.md) 第 2、3 章——那是 React 主题的领地，本文不重复。

---

## 6. Redux Toolkit 工程化

### 6.1 为什么必须用 RTK

**结论**：官方立场（已核实原话）："我们特别建议用户使用 Redux Toolkit……今天**任何新的 Redux 代码都不应再直接使用 legacy redux 核心包**"——RTK 已经不是"可选优化"，而是 Redux 的标准写法。

除了 1.4 的三大痛点治理，RTK 还带来工程级收益：

- **防错内建**：开发期自动抓 mutate、非序列化值、action creator 误用（6.4）；
- **样板收敛**：action type 不再靠字符串常量文件对齐，重命名由工具链保障；
- **生态默认**：DevTools、Reselect、Immer、thunk 全部零配置接入；
- **版本现代化**：RTK 2.0（2023-12-04，与 Redux 核心 5.0、react-redux 9.0、Reselect 5.0、redux-thunk 3.0 同批发布）完成 TS 重写、ES2020 产物、ESM/CJS 双包。

**追问：存量项目"还在用裸 redux"该直接重写吗？** 不该一步重写——渐进迁移路径见 10.3；官方甚至建议"哪怕只把 createStore 换成 configureStore"，开发期检查也能立刻兜住存量代码的隐患。

### 6.2 createSlice：一处定义状态分片

**结论**：`createSlice({ name, initialState, reducers })` 一次生成 reducer、action creators 与 action types——`reducers` 里每个函数的函数名就是 action type（`counter/incremented`），Immer 让你用可变语法写不可变更新。

```ts
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0, lastAction: '' },
  reducers: {
    incremented: (state) => { state.value += 1 },
    setByAmount: {
      // prepare 回调：调用处给"业务参数"，这里加工成 payload
      reducer: (state, action: PayloadAction<number>) => { state.value = action.payload },
      prepare: (amount: number) => ({ payload: amount * 100 }),
    },
  },
  // extraReducers：响应"别处 dispatch 的 action"（如 createAsyncThunk 三段式）
  extraReducers: (builder) => {
    builder.addCase(fetchCount.fulfilled, (state, action) => { state.value = action.payload });
  },
});
// counterSlice.actions.incremented() / counterSlice.reducer 自动生成
```

要点：

- **reducers vs extraReducers**：前者管"本切片自己的动作"（自动生成 action），后者管"外部动作"（不生成 action、纯响应）——边界题最爱；
- `prepare` 回调把"调用参数"与"payload 结构"解耦，是收敛散落格式化逻辑的正规位置；
- slice 还支持 `selectors` 字段集中定义切片选择器（内部用 Reselect）。

**追问：name 字段干什么用？** 生成 action type 前缀（`counter/incremented`）——DevTools 里按前缀分组、避免多切片 type 撞名。

### 6.3 createAsyncThunk：请求三段式

**结论**：`createAsyncThunk(type, payloadCreator)` 把"请求前/中/后 dispatch"这个标准模式固化成 **pending / fulfilled / rejected 三个自动生成的 action**，切片用 `extraReducers` 消费；thunkAPI 提供 `requestId`、`signal`、`rejectWithValue`、`getState`、`dispatch`、`abort`。

| 能力 | 用法 |
| --- | --- |
| 竞态守卫 | `condition: (arg, { getState }) => boolean`，返回 false 则请求根本不发 |
| 取消 | `thunkAPI.abort(reason)` 或组件侧 `dispatch(thunk).abort()`，触发 rejected |
| 错误语义 | `rejectWithValue(x)` 把业务错误放进 `action.payload`（配 `isRejectedWithValue` matcher 区分网络错误与业务错误） |
| 状态机 matcher | `isPending`/`isFulfilled`/`isRejected`/`isRejectedWithValue` 直接当 matcher 用 |

```ts
const fetchUser = createAsyncThunk(
  'users/fetchOne',
  async (id: string, { signal, rejectWithValue }) => {
    const res = await api.getUser(id, { signal });   // signal 接 AbortController，取消真生效
    return res.data;
  },
  { condition: (id, { getState }) => !getState().users.loadingIds.includes(id) },
);
```

**追问：既然有 createAsyncThunk，为什么还需要 RTK Query？** thunk 解决"请求前后发 action"的样板，但**缓存语义**（去重、失效、过期、重试）仍然全手写——那是 RTK Query 的领地（第 7 章），两者的分界线是"发请求"与"管缓存"。

### 6.4 configureStore 与默认中间件

**结论**：`configureStore({ reducer })` 一行完成"合并 reducer + applyMiddleware + DevTools + 开发期防错"，默认中间件已核对官方 `getDefaultMiddleware` 文档：**生产环境只有 `[thunk]`；开发环境额外插入三个检查中间件**。

| 中间件 | 环境 | 抓什么 |
| --- | --- | --- |
| `actionCreatorInvariant`（action creator 检查） | 仅 dev | 误把 action creator（函数）当 action dispatch ——打印其 action type 警告 |
| `immutableStateInvariant`（不可变检查） | 仅 dev | 对 dispatch 前后的 state 做引用追踪 + 变更检测抓 mutate，报错并给出修改的 key path |
| `thunk` | dev + prod | 副作用基础方案 |
| `serializableStateInvariant`（序列化检查） | 仅 dev | state/action 里的非序列化值（函数、Promise、Symbol…） |

另有两个默认行为：**DevTools 自动连接**（dev 默认开启，`trace: true` 可在 DevTools 里看 action 的调用栈）；**autoBatchEnhancer 默认启用**（RTK 1.9 引入该 enhancer、RTK 2.0 起 configureStore 默认加上，合并低优先级 action 的订阅通知）。

自定义中间件必须用**回调形式**（RTK 2.0 起强制）：`middleware: (getDefault) => getDefault().concat(myMw)` 或 `.prepend(listenerMiddleware.middleware)`——回调保证默认检查不被你无意覆盖掉。

**追问：这些检查为什么只在 dev 跑？** 深比较与非序列化检查都有运行时开销，生产带上等于给每次 dispatch 上税——这也是面试里"RTK 会不会让生产变慢"的标准答案。

### 6.5 TypeScript 集成

**结论**：RTK 2.x 是 TS 重写的代码库，类型是跟着 API 推断的；工程里要做的只有两件事——**导出全局类型、收敛类型化 hooks**，其余交给 createSlice 的推断。

```ts
// store.ts：两个全局类型是整个 Redux 生态的 TS 地基
export const store = configureStore({ reducer: rootReducer });
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

// typed hooks：杜绝"用错 dispatch 类型"与"裸写 RootState"
export const useAppDispatch: () => AppDispatch = useDispatch;
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

要点：

- Redux 5 起弃用 `AnyAction`、全面改用 `UnknownAction`——手写 reducer 的 action 参数类型要跟上；
- **代码分割**（按路由懒加载 slice）用 RTK 2.0 的 `combineSlices` + `.inject()` + `.withLazyLoadedSlices()`：slice 在 chunk 里定义、加载后运行时注入 reducer（官方迁移指南核实的新能力）；
- createSlice 的 reducer/state 类型全部自动推断，payload 类型用 `PayloadAction<T>` 标注——不要再手写 slice reducer 的完整类型签名。

**追问：combineSlices 和 combineReducers 什么关系？** combineSlices 生成器内部仍调 combineReducers（以 slice.name 为 key），额外附上 `.inject()` 注入能力——是 combineReducers 的 RTK 增强，不是替代品。

---

## 7. RTK Query 与 server state

### 7.1 请求缓存为什么不该手写进 store

**结论**：把接口数据塞进普通 slice，你只是存了"某一刻的快照"；server state 真正需要的是**缓存语义**——过期判断、同请求去重、失效与重取、重试、竞态取消、后台刷新、缓存回收。这七件事手写一遍就是一个简陋版的 RTK Query。

| 手写进 slice | RTK Query 给的 |
| --- | --- |
| loading/error 布尔值满天飞 | 每个查询自带 `isLoading/isFetching/isError/error` 状态机 |
| 两个组件同请求发两次 | 同 endpoint + 参数（同 `queryCacheKey`）自动去重 |
| 不知道数据旧不旧 | 缓存生命周期与订阅计数统一管理（7.2） |
| 改完数据手动刷新相关列表 | **tag 失效自动重取**（7.3） |
| 竞态覆盖 | 由库按缓存条目保证 |

官方对 RTK Query 的定位：让你"不再需要为管理数据请求写任何 thunk、reducer、action creator 或 effect hook"。分层口径与 TanStack Query 一致：**server state 的真相源在后端，前端持有的是缓存副本**——这与 [React 状态管理与选型](../react/state-management.md) 第 6 章的"请求不是状态库的事"是同一个结论的两家实现。

### 7.2 createApi 与缓存生命周期

**结论**：`createApi({ baseQuery, tagTypes, endpoints })` 定义一次 API，自动产出 React hooks、reducer 与中间件；缓存条目按 **`queryCacheKey`（endpoint + 参数序列化）** 组织，订阅计数归零后回收。

```mermaid
flowchart TB
    A["组件挂载 useGetPostsQuery(arg)"] --> B{同 queryCacheKey<br/>缓存条目存在？}
    B -->|"有"| C["返回缓存数据<br/>订阅计数 +1"]
    B -->|"无"| D["发请求 → 存入缓存<br/>登记 providesTags"]
    D --> E["mutation 完成<br/>invalidatesTags 命中该条目"]
    E --> F{条目仍有活跃订阅？}
    F -->|"是"| G["自动 refetch，登记新 tags"]
    F -->|"否"| H["缓存条目移除"]
    C -.->|"refetchOnMount / onFocus / onReconnect 等行为开关"| G
```

要点：

- hooks 返回 `{ data, error, isLoading, isFetching, isSuccess, isError }` 一组状态机字段——`isLoading`（首次无缓存）与 `isFetching`（含后台刷新）的区别是细节题；
- `fetchBaseQuery` 是内置的 fetch 封装，需要拦截器/鉴权刷新时包一层自定义 `baseQuery`；
- refetch 触发点（挂载、窗口聚焦、断线重连）都有开关，默认行为要能说出口。

### 7.3 tag 失效：声明式的缓存联动

**结论**：RTK Query 用"缓存标签"系统自动化重取——**query 用 `providesTags` 给缓存贴标签，mutation 用 `invalidatesTags` 声明作废哪些标签**；mutation 完成后，命中的缓存条目若有活跃订阅就自动 refetch，没有就直接移除。

匹配规则（官方文档核实）：

| 规则 | 含义 |
| --- | --- |
| 失效 `'Post'`（只有 type） | 作废该 type 下**所有** provided tag（带不带 id 都作废） |
| 失效 `{ type: 'Post', id: 1 }` | 只作废**恰好**提供这个 type+id 的条目 |
| 跨 type | 永不匹配；id 以字符串比较（`1` 与 `'1'` 相等） |

工程上最重要的模式是 **LIST id**：列表查询同时提供 `[...items.map(item => ({type:'Post', id: item.id})), { type: 'Post', id: 'LIST' }]`——新增/删除只失效 `'LIST'`（列表重取、详情不重取），单条编辑失效 `{type:'Post', id}`（详情重取、列表靠每条的 tag）。反过来若直接失效裸 `'Post'`，所有 Post 详情条目全部重取，"一次编辑引发一百个请求"就是这么来的（官方文档专门警告了这个坑）。

进阶用法：失败请求也能 provide tag（`UNAUTHORIZED`/`UNKNOWN_ERROR`），让"登录成功 → 作废 UNAUTHORIZED → 重试之前失败的查询"变成纯声明。

**追问：tag 失效和手动 invalidateQueries 有什么区别？** RTK Query 的失效是**声明在 endpoint 定义上**的（provides/invalidates 两端契约写死在 API 层），TanStack Query 的失效是**调用点上**的（`invalidateQueries` 在回调里手动触发）——前者更集中，后者更灵活，这是两家 API 哲学的核心分歧。

### 7.4 乐观更新

**结论**：RTK Query 的乐观更新标准姿势是在 mutation 的 `onQueryStarted` 里：发起时用 `dispatch(api.util.updateQueryData(...))` **先打缓存补丁**，`queryFulfilled` 成功则对账、失败则执行 updateQueryData 返回的 **undo patch 回滚**。

```ts
async onQueryStarted(patch, { dispatch, queryFulfilled }) {
  const undo = dispatch(
    api.util.updateQueryData('getPosts', undefined, (draft) => {
      Object.assign(draft.byId[patch.id], patch.changes);   // draft 仍是 Immer
    }),
  );
  try {
    await queryFulfilled;               // 服务端确认
  } catch {
    undo();                             // 失败回滚到乐观前
  }
},
```

两种流派的取舍：**乐观 patch**（上面这种，交互即时，适合点赞、拖拽排序）与**失效重取**（7.3，数据可靠，适合写后必须看到服务端真值的场景）；官方文档明确两者都支持，按"能不能乐观、错了要不要紧"选。不适合乐观的场景：结果由服务端计算、失败率高、用户需要看到真实确认。

### 7.5 vs TanStack Query

**结论**：两者解决同一组缓存语义，决策只看一句——**已深度使用 Redux 的团队选 RTK Query（不引第二个库、缓存进 DevTools 时间线），否则 TanStack Query 是生态默认**。

| 维度 | RTK Query | TanStack Query v5 |
| --- | --- | --- |
| 依赖前提 | Redux store（reducer + middleware 接入） | 无状态库依赖 |
| 失效模型 | 声明式 tag 契约（集中在 endpoint 定义） | 调用点 `invalidateQueries`（按 key 前缀） |
| 乐观更新 | `updateQueryData` + undo patch | `onMutate` 快照回滚 |
| 调试 | DevTools 里看完整 action 时间线（RTK Query 面板） | 自家 devtools |
| 手感 | hooks 由 endpoint 定义自动生成 | hooks 手动调用 `useQuery({queryKey, queryFn})` |

共同的错误答案只有一个："因为用了 Redux，所以把请求写成 thunk 塞 store"——那是在手写简陋版缓存系统。机制细节、缓存生命周期源码与逐项对比见 [RTK Query 与 server state](rtk-query-and-server-state.md) 与 [React 状态管理与选型](../react/state-management.md) 第 6 章。

---

## 8. 性能优化与规范化

### 8.1 Reselect：记忆化选择器

**结论**：`createSelector(...inputs, combiner)` 缓存"输入引用 → 输出"的映射——所有输入选择器的返回值与上次**引用相同**时，直接返回上次的组合结果，不重算；这把"派生计算 + 新对象输出"这两个重渲染源头一次性解决。

```js
const selectVisibleTodos = createSelector(
  [selectTodos, selectFilter],                  // 输入 selector：引用稳定是前提
  (todos, filter) => todos.filter(t => t.status === filter),  // 只在输入真变时重算
);
```

要点（Reselect 5.x，已核实）：

- **输入必须稳定**：输入 selector 自己返回新对象 → 每次都缓存 miss → 组合函数每次重跑——记忆化的前提链条要从最底层输入开始维护；
- **Reselect 5.0（随 RTK 2.0 发布）换了默认 memoizer**：`createSelector` 默认改用 `weakMapMemoize`（对动态参数、多组输入更稳），旧的 `defaultMemoize` 改名为 `lruMemoize`（需要 LRU 缓存上限语义时显式选用）；
- RTK 场景用 `createDraftSafeSelector`：即使输入是 Immer draft 也能安全记忆化（实体适配器的选择器默认就是它）；
- selector 定义在组件外（模块级），让缓存生命周期与组件渲染解耦。

**追问：Reselect 缓存几层？** 默认单层（最近一次输入组合）；需要"在多个输入组间切换"的场景（tab 切换回旧筛选）用 `weakMapMemoize`（5.0 默认）或 `lruMemoize({ maxSize })`——这正是 5.0 换默认 memoizer 的动机。

### 8.2 useSelector 优化三板斧

**结论**：useSelector 层的优化就三招——**收窄到原始值、浅比较、记忆化**，按成本从低到高依次尝试。

| 手段 | 写法 | 适用 |
| --- | --- | --- |
| 收窄 | `useSelector(s => s.user.name)`（返回 string） | 默认首选，比较成本为零 |
| 浅比较 | `useSelector(sel, shallowEqual)` | 需要一次取多个字段 |
| 记忆化 | `useSelector(selectVisibleTodos)`（createSelector 产物） | 派生计算 + 返回新数组/对象 |

配套纪律：不要 `state => state`（identityFunctionCheck 会警告）；多个 `useSelector` 独立订阅、粒度互不影响（同组件多次调用靠批处理合并渲染）；父组件引起的重渲染与订阅无关，子组件要 `React.memo`。完整事故清单见 10.1。

### 8.3 createEntityAdapter：状态规范化

**结论**：`createEntityAdapter` 为"一类实体"生成 CRUD reducer 与记忆化 selector，把状态规范化成 **`{ ids: [], entities: {} }`** 形状——ids 是有序 id 数组，entities 是 id 到实体的查找表；这是 Redux 官方对"列表页该怎么组织 state"的标准答案（源自 NgRx entity 的移植）。

| API | 说明 |
| --- | --- |
| `selectId` | id 取法，默认 `entity => entity.id`（字段名不同必须给） |
| `sortComparer` | 提供后 ids 按比较器保持有序（仅经 CRUD 方法变更时排序） |
| CRUD | `addOne/addMany`（已存在则**不动**）、`setOne/setAll`（**整条替换**）、`upsertOne/upsertMany`（**浅合并**）——三族语义差异是细节题 |
| `updateOne/Many` | `{ id, changes }` **浅更新**：嵌套对象整体被替换，最好配规范化数据（无深嵌套） |
| `getInitialState(extra)` | `{ids, entities}` 起始态，可合并 loading 等附加字段 |
| `getSelectors(selector?)` | 生成 `selectIds/selectEntities/selectAll/selectTotal/selectById/selectByIds`（基于 createSelector 记忆化；传状态选择器则全局化，不传则吃实体分片） |

价值链条：**按 id 定点 update 不必遍历数组**（写路径）、**selectAll/order 等派生全部记忆化**（读路径）、**与 RTK Query 的响应天然对齐**（响应本来就是 id 集合）。注意 RTK Query 本身**不做**响应规范化——返回什么存什么，实体层要不要摊平由业务决定。

**追问：为什么 ids 和 entities 分开存？** ids 管"顺序与存在性"（排序/增删只动 ids），entities 管"O(1) 查找"（按 id 读不遍历）——一个数组一个字典各司其职，这是规范化状态形状的经典设计。

### 8.4 重渲染排查工具箱

**结论**：Redux 体系的重渲染排查有固定打法——**先看"谁在渲染"（React 侧），再看"为什么渲染"（Redux 侧）**，两边的证据对上再动手。

| 工具 | 用途 |
| --- | --- |
| Redux DevTools | action 时间线、每次 action 的 state diff、`trace: true` 看 dispatch 调用栈 |
| react-redux devModeChecks | 控制台警告不稳定 selector / 整树订阅（6.4 的两个检查） |
| React DevTools Profiler | commit 记录：哪个组件因什么 props/state 渲染了多久 |
| 自定义比较日志 | 临时在订阅回调里打印新旧 selector 结果，定位"引用为什么变了" |

排查顺序模板：Profiler 锁定组件 → 看它订阅的 selector 是否返回新引用（对象/数组/函数）→ 不稳定就收窄/浅比较/记忆化 → 还有渲染就看父组件是否未 memo。更多工程组织与案例见 [性能优化与状态规范化](performance-and-normalization.md)。

---

## 9. 选型与生态演进

### 9.1 从 Flux 到 RTK：演进时间线

| 时间 | 事件 | 面试价值 |
| --- | --- | --- |
| 2014-05 | Facebook 在 F8 提出 **Flux** 架构（单向数据流思想源头） | Redux 的思想前身 |
| 2015 年中 | Dan Abramov 发布 **Redux**（Flux + Elm 思想） | "可预测状态容器"的起点 |
| 2018-04 | Redux 4.0 | 生态巅峰期的基线 |
| 2019-11 | **RTK 1.0** 发布 | "样板治理"成为官方路线 |
| 2021 | `createStore` 弃用标记与 `legacy_createStore` 别名（4.2 起）；RTK 补齐 createAsyncThunk abort、createListenerMiddleware | 新写法收编 |
| 2023-12-04 | **RTK 2.0 + Redux 5.0 + react-redux 9.0 + Reselect 5.0 + redux-thunk 3.0** 同批发布 | 全家桶大版本（见 6.1/6.4 的明细） |
| 2026-11 | RTK 2.16.0 / react-redux 9.3.1 / reselect 5.3.0（npm latest 实测） | 当前基线 |

**能说清"RTK 为什么出现（样板与防错）、2.0 那一波大版本为什么一起发（打包与 TS 现代化联动）"，就超过了大多数候选人。**

### 9.2 vs Context / Zustand / Jotai

**结论**：Redux Toolkit 的生态位是"大团队、强规范、复杂变更流"，轻量派赢在体量与心智成本——选型的第一刀永远是"状态规模与团队规范需求"，不是性能（四者的订阅粒度模型都能做到字段级）。

| 维度 | Redux Toolkit | Context（+useReducer） | Zustand | Jotai |
| --- | --- | --- | --- | --- |
| 体量 | ~15KB 级全家桶 | 内置 | ~1KB | ~3KB |
| 心智 | action → reducer 单向流 + 中间件 | 广播传值 | hook 即 store | 原子依赖图 |
| 规范与审计 | 最强（action 日志、时间旅行、约定密集） | 弱 | 弱（容易写散） | 中 |
| 订阅粒度 | selector + Reselect | 整个 value（广播） | selector | atom 级 |
| 中间件/副作用 | 中间件链、thunk/listener | 无 | 中间件少量 | 少量 |
| 适用 | 大团队/强规范/重 DevTools | 低频少量全局值 | 中小规模快速迭代 | 细粒度联动 |

机制层面的深度对比（useSyncExternalStore 契约、Zustand 的 provider-free 原理、SSR 兼容账）属于 React 主题，见 [React 状态管理与选型](../react/state-management.md) 第 5、7 章——面试里主动说"这部分我有单独的对比笔记"是好习惯。

### 9.3 什么时候不该用 Redux

**结论**：状态大多来自服务端、跨组件共享的客户端状态少、团队小——这三条命中任何一条，Redux 都不是默认答案；2026 年的主流默认组合是 **TanStack Query（server state）+ Zustand 或 Context（client state）+ URL（导航筛选）**。

不该用的信号清单：

- server state 占大头，手写 thunk 管"缓存"等于重造轮子（7.1）；
- 全局客户端状态只有用户信息、主题这类低频值——Context 就够；
- 表单、弹窗这类局部状态被塞进 store（状态该活在离使用处最近的地方）；
- 团队没有维护"action/reducer 纪律"的人力，Redux 的规范优势兑现不了。

反过来，这些信号出现时 Redux 仍是好选择：大量跨模块共享的复杂客户端状态、变更需要可审计（action 时间线）、多人协作需要强约定、已有 Redux 投资且团队心智成熟。

### 9.4 SSR/RSC 下的 per-request store

**结论**：服务端渲染下 **store 不能是模块级单例**——所有请求共享同一棵状态树会把 A 用户的登录态泄漏给 B 用户；正确形态是 **store 工厂 + 每请求新实例**，客户端边界内再包 `<Provider>`。

```ts
// Next.js App Router 的官方模式（with-redux 模板同款）
export const makeStore = () => configureStore({ reducer: rootReducer });
```

要点：

- 服务端请求生命周期内：`makeStore()` → server 侧 dispatch（含 RTK Query 的 prefetch，等请求完成）→ 把 state 快照随 HTML 传给客户端 → 客户端用同一快照重建 store，避免二次请求；
- **react-redux 9.0 提供 RSC 兼容产物**：在 React Server Component 文件里 import react-redux API 并调用会直接 throw（官方故意做的快速失败），提示你把相关组件划进 `"use client"` 边界；
- RTK Query 服务端取数走 store.dispatch（非 hooks），这是它与 TanStack Query 在 RSC 场景的共性约束：**RSC 内服务端组件直接 await，客户端组件才需要缓存库**；
- Zustand/Jotai 同样有 per-request 隔离要求——这条纪律对一切"模块级全局状态"成立，与后端"单例 Service 不能存请求状态"是同一条工程原则。

### 9.5 2026 新项目怎么选

**结论**：给一句可直接复述的立场——**默认 TanStack Query + Zustand/Context；出现"大团队、强规范、重审计、已有 Redux 投资"四个信号中的两个以上，才上 Redux Toolkit（配 RTK Query 管 server state）**。

| 信号 | 倾向 |
| --- | --- |
| MVP/小团队/内容展示为主 | TanStack Query + Zustand，甚至 Context |
| 中后台大表单、细粒度联动 | Jotai/Zustand 优先 |
| 多人协作的复杂中后台、变更需审计、有 DevTools 工作流 | Redux Toolkit + RTK Query |
| 存量 Redux 大型项目 | 继续用，迁移 RTK（10.3），server state 评估 RTK Query |

演进史、选型决策树与迁移清单的完整版见 [生态演进与选型](ecosystem-evolution-and-selection.md)。

---

## 10. 工程踩坑与场景设计

### 10.1 高频踩坑清单

| # | 坑 | 根因 | 修复 |
| --- | --- | --- | --- |
| 1 | selector 返回 `{a, b}`/`filter(...)` 导致任意 action 都重渲染 | 默认严格 `===`，新引用必不相等 | 收窄 / `createSelector` / `shallowEqual` |
| 2 | 直接 mutate state，界面不更新 | 引用没变，比较全部失效 | createSlice + Immer；dev 中间件兜底 |
| 3 | `useSelector(state => state)` 整树订阅 | 每个变化都接到自己身上 | 收窄切片；identityFunctionCheck 警告 |
| 4 | `dispatch(fetchUser)` 忘了调用 | action creator 是函数，被 thunk 当函数执行了 | actionCreatorInvariant 中间件 dev 警告 |
| 5 | reducer 里发请求/写日志 | 破坏纯函数：重放、时间旅行全出错 | 副作用进 thunk/listener/RTK Query |
| 6 | 函数、Promise、class 实例进了 state | 不可序列化，DevTools/持久化/回放断裂 | 序列化检查 dev 警告；id 引用或序列化快照 |
| 7 | 高频 action（拖拽轨迹）进 store | 每帧一次 dispatch + 全局通知，拖垮渲染 | `useRef`/事件回调/订阅回调直接处理，不进渲染路径 |
| 8 | 期望"dispatch 后立刻重渲染" | 通知与渲染是两段（批处理合并） | useEffect 里基于 state 反应，而非 dispatch 返回值 |
| 9 | 一次编辑引发几十个请求重取 | 失效裸 tag（如 `'Post'`）命中所有条目 | LIST id 模式（7.3） |
| 10 | RTK Query 缓存不刷新/串数据 | queryKey/参数设计漏了依赖项 | 参数全部进 endpoint 入参，确保 key 完整 |
| 11 | 升级 RTK 2.0 后 extraReducers 编译错 | 2.0 移除对象语法 | 改 builder 回调 |
| 12 | 自定义 middleware 写成数组传参 | RTK 2.0 强制回调形式 | `(getDefault) => getDefault().concat(x)` |
| 13 | takeEvery 双请求重复执行 | saga 任务重复 fork | takeLatest/takeLeading 或业务幂等 |
| 14 | SSR 数据串用户 | store 模块级单例跨请求共享 | per-request 工厂（9.4） |

### 10.2 场景设计对照表

| 需求 | 方案 | 关键点 |
| --- | --- | --- |
| 大表单（几十字段） | 表单库/本地 state；提交才进 store | 别把每次击键都 dispatch 成全局 action |
| 列表页（筛选 + 分页） | URL 持筛选，RTK Query 按 endpoint + 参数缓存 | URL 变 = 缓存 key 变，刷新/分享语义不丢 |
| 实时高频数据（行情/光标） | 订阅回调/`useRef` 直写 DOM 或局部 state，不进 store | 渲染路径与数据路径分离（10.1 #7） |
| 请求缓存 | RTK Query（已在 Redux 内）或 TanStack Query | 不手写缓存（7.1） |
| 权限/菜单 | 登录后一次性 dispatch 进 slice + createSelector 派生 | 低频全局值是 Redux 的舒适区 |
| 跨标签页同步 | `BroadcastChannel` + 中间件桥接 action | action 可序列化让跨 tab 重放成为可能（2.4 的收益兑现） |
| 离线/持久化 | 持久化中间件（社区方案，如 redux-persist）白名单切片 | 只持久化可序列化切片，注意版本迁移字段 |

### 10.3 legacy → RTK 迁移路径

**结论**：迁移是**渐进替换**不是重写——每一步独立可回滚，官方迁移指南明确"大多数项目改很少的代码就能升级"。

| 步骤 | 动作 | 风险 |
| --- | --- | --- |
| 1 | 安装 RTK，`createStore` → `configureStore`（reducer 原样传入） | 立刻获得 dev 检查；dev 期可能暴露存量 mutate |
| 2 | 过渡期兼容：`import { legacy_createStore as createStore } from 'redux'`（弃用别名，先消告警再替换） | 无 |
| 3 | thunk 不用动：RTK 默认内置 redux-thunk | 无 |
| 4 | 逐个 reducer 迁 `createSlice`：switch 逻辑平移，删 action type 常量与 creator | 注意 extraReducers 对象语法已移除，统一 builder |
| 5 | 手写 reducer/combineReducers 留守的部分：`createReducer` + Immer 或继续 switch | AnyAction → UnknownAction 类型修正 |
| 6 | middleware 配置改回调形式；重新核对 DevTools 配置 | RTK 2.0 强制回调 |
| 7 | 收尾：删除 redux 核心包直接依赖（RTK re-export 全部 API）、TS 类型化 hooks 收敛 | 纯收益 |

迁移清单与逐项 breaking change 见 [生态演进与选型](ecosystem-evolution-and-selection.md)；官方口径见参考资料中的 *Migrating to RTK 2.0 and Redux 5.0*。

---

## 11. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | Redux 三原则 | 单一 store、state 只读、纯函数 reducer |
| 2 | Redux 与 React 的关系 | redux 核心零 React 依赖，react-redux 是绑定层 |
| 3 | dispatch 之后发生了什么 | 同步跑 reducer → 更新 current → 同步通知 listeners → 返回 action |
| 4 | reducer 里能 dispatch 吗 | 不能，dispatch 期间嵌套 dispatch 直接抛错 |
| 5 | combineReducers 做什么 | 按 key 把 state 分片给各 slice reducer，各自只管自己的切片 |
| 6 | action 为什么必须是 plain object | 可序列化：DevTools、时间旅行、持久化、跨端回放的前提 |
| 7 | "state 没变"怎么判定 | 内容不变引用不变；一切比较都基于 `===` 引用 |
| 8 | 为什么强制不可变 | O(1) 引用比较是 useSelector/memo/Reselect 的共同前提 |
| 9 | Immer 是什么 | Proxy 实现"可变语法写、不可变快照出"，RTK 内置 |
| 10 | createSlice 的 reducer 能直接 push 吗 | 能，操作的是 draft 代理，产出仍是结构共享的新树 |
| 11 | 不可变的代价 | 每次更新分配新对象、深层展开难读、高频更新 GC 压力 |
| 12 | applyMiddleware 原理 | compose 把 `mw({getState,dispatch})(next)(action)` 链包回一个 dispatch |
| 13 | 中间件里 next 与 dispatch 的区别 | next 走下一层；dispatch 从链首重放全链 |
| 14 | redux-thunk 是什么 | action 是函数就执行并注入 dispatch/getState，否则放行 |
| 15 | thunk vs saga | 就地 async 直白 vs Generator 声明式可测、内建 takeLatest 取消竞态 |
| 16 | 2026 还该选 saga 吗 | 1.6.0 后多年未发版，遗留维护为主；新项目 listenerMiddleware/RTK Query |
| 17 | createListenerMiddleware 定位 | RTK 内置的 saga/observables 轻量替代 |
| 18 | listener 的 effect 何时执行 | root reducer 处理完 action、state 更新之后 |
| 19 | 请求竞态怎么治 | thunk 手写守卫/Abort、takeLatest、cancelActiveListeners、RTK Query 自动 |
| 20 | createAsyncThunk 生成哪些 action | pending / fulfilled / rejected 三段式 |
| 21 | Provider 的 Context 里存什么 | store 实例（生命周期内引用不变），不存 state |
| 22 | useSelector 默认怎么比较 | 严格 `===` 引用比较，返回新对象必重渲染 |
| 23 | 多个 useSelector 是几次订阅 | 每次调用独立订阅，靠 React 批处理合并渲染 |
| 24 | useSelector 与 connect 的比较差异 | hooks 严格 `===` vs connect mapState 默认浅比较 |
| 25 | connect 的优势还在吗 | 一次订阅合并 mapState + SCU 拦截父级渲染；hooks 胜在灵活 |
| 26 | 为什么不用 Context 直接传 state | Context 是广播（全消费者重渲染、无 selector），不是订阅 |
| 27 | RTK 为什么是"今天的 Redux" | 官方推荐：configureStore/createSlice/Immer/thunk/DevTools 内置防错 |
| 28 | configureStore 默认中间件 | 生产 `[thunk]`；dev 加 actionCreator/不可变/序列化三项检查 |
| 29 | extraReducers 干什么 | 响应别处 dispatch 的 action（如异步 thunk 的三段式），不生成 action |
| 30 | RTK 2.0 的破坏性变更 | extraReducers 对象语法移除、middleware 必须回调、TS 重写 ES2020 产物 |
| 31 | combineSlices 干什么 | 运行时 `.inject()` 注入 slice reducer，支持代码分割懒加载 |
| 32 | RTK Query 解决什么 | server state 缓存：去重、失效、重取、竞态，免写取数样板 |
| 33 | RTK Query 的 tag 失效怎么工作 | query providesTags、mutation invalidatesTags，完成后自动 refetch |
| 34 | LIST tag 模式是什么 | 列表提供 `{type, id:'LIST'}`，增删只失效 LIST，不逐条重取 |
| 35 | RTK Query 乐观更新怎么做 | onQueryStarted 里 updateQueryData 打补丁，失败执行 undo patch 回滚 |
| 36 | RTK Query vs TanStack Query | 深度用 Redux 选前者（不引第二个库）；否则后者是生态默认 |
| 37 | createSelector 记忆化的前提 | 所有输入选择器返回稳定引用，否则每次缓存 miss 重算 |
| 38 | Reselect 5.0 变了什么 | createSelector 默认 memoizer 换 weakMapMemoize，defaultMemoize 改名 lruMemoize |
| 39 | createEntityAdapter 的 state 形状 | `{ ids: [], entities: {} }` + CRUD 方法 + 记忆化 selectors |
| 40 | SSR 下 store 怎么办 | per-request 工厂创建，不能模块级单例；RSC 文件 import react-redux 会 throw |

---

## 12. 面试答题模板与反问

### 12.1 万能结构：背景 → 方案 → 权衡 → 结果

问"你做过什么 Redux 相关的优化或治理"：

> **背景**：中后台列表页在任意操作（打开弹窗、切换 tab）后表格都重渲染，Profiler 显示一个"已选行"组件被频繁波及。
> **排查**：Redux DevTools 的 action diff 显示相关 action 根本没改该组件的数据 → 锁定 selector：`state => state.list.filter(...)` 每次返回新数组，严格比较必不相等；另有一处 `state => state` 整树订阅。
> **方案**：派生计算迁到模块级 `createSelector` 并把输入收窄为 `state.list` 与筛选 id；整树订阅改为按字段拆分；配套补了 devModeChecks 的控制台告警规范。
> **权衡**：没有为了这点渲染量重构成 connect——hooks + 收窄 selector 已达标，迁移 HOC 的维护成本不值得。
> **结果**：无关 action 的重渲染归零；沉淀了"selector 返回新对象必须记忆化或浅比较"的评审检查项。

### 12.2 不会答时怎么办

不要编。可以说：

- "这块机制我理解到 XX 层（讲你确定的部分），生产实践我没有做过，如果落地我会先在开发环境把 RTK 的检查中间件全开验证。"
- 把问题拉回相邻领域："这个和 React 的 useSyncExternalStore 快照契约是同一件事，本质都是引用稳定性……"

面试官更怕"张口就来"，不怕"知道边界"。

### 12.3 可以反问的问题

- 团队的 Redux 用到 RTK 哪些能力？RTK Query 还是自己维护请求层？
- server state 和 client state 有没有明确的分层规范？请求缓存进不进 store？
- 存量代码里 legacy 写法（手写 action type/switch reducer）占比多少，迁移计划是什么？
- 有没有 Redux DevTools 的团队工作流（action 审计、时间旅行复现 bug）？

这些问题能让面试官感觉你维护过真实的 Redux 工程，而不是只写过 counter demo。

---

## 13. 参考资料

**官方文档（本文版本与机制口径的主要来源）**

- Redux 官方文档：<https://redux.js.org/>（Three Principles、Store、Reducers 各页；三原则原文出自 *Understanding > Thinking in Redux > Three Principles*）
- Why Redux Toolkit is How To Use Redux Today：<https://redux.js.org/introduction/why-rtk-is-redux-today>（"不要对新代码使用 legacy redux 核心包"的官方立场原文）
- Redux Toolkit API：configureStore 与 getDefaultMiddleware（默认中间件清单）、createListenerMiddleware、createEntityAdapter：<https://redux.js.org/toolkit/api/>
- RTK Query：自动重取与 tag 失效（匹配规则、LIST 模式原文）：<https://redux.js.org/toolkit/rtk-query/usage/automated-refetching>
- react-redux hooks API（useSelector 严格比较、独立订阅、devModeChecks 原文）：<https://redux.js.org/react-redux/api/hooks>
- 迁移指南 *Migrating to RTK 2.0 and Redux 5.0*：<https://redux.js.org/usage/migrations/migrating-rtk-2>（RTK 2.0/Redux 5.0/react-redux 9.0/Reselect 5.0 的变更清单、combineSlices、Immer 10、autoBatchEnhancer 默认化）
- Redux Toolkit：<https://redux-toolkit.js.org/>（旧域名，301 至 redux.js.org/toolkit/）
- React · useSyncExternalStore：<https://react.dev/reference/react/useSyncExternalStore>（外部 store 订阅协议与防撕裂）

**版本实测（2026-11，npm registry latest 核验）**

- @reduxjs/toolkit 2.16.0、react-redux 9.3.1（要求 React 18+）、redux 5.0.1、reselect 5.3.0、Immer 11.2.14、redux-saga 1.6.0
- 已核实：RTK 2.16.0 的 dependencies 为 `immer: ^11.2.14`（registry 实测；RTK 打包自己的 Immer，用户无需单独安装）。未核事项：redux-saga 官方 README 未标注 maintenance mode，"遗留维护"的判断依据是 npm latest 长期停在 1.6.0 与官方文档将其归入重方案对比项；Flux F8 提出与 Redux 早期发布时间为社区公认口径，未逐一对照一手资料

**源码锚点**

- `redux/src/createStore.ts`：dispatch（校验 → reducer → 同步通知）与 subscribe 的最小实现
- `redux/src/applyMiddleware.ts`：middlewareAPI 闭包、chain 组装、compose 包裹
- `redux/src/combineReducers.ts`：分片分发、原引用保留、INIT action
- `react-redux` v9：useSelector 基于内置 `useSyncExternalStore` 的订阅与比较实现
- `reselect`：createSelector 与 weakMapMemoize/lruMemoize（5.0）
- `@reduxjs/toolkit/src`：createSlice（Immer 集成）、createAsyncThunk（三段式与 abort）、listenerMiddleware

**兄弟主题与专题**

- [React 常见面试题总结](../react/summary.md) · [React 状态管理与选型](../react/state-management.md)（Context 局限、useSyncExternalStore 契约、TanStack Query 对比的完整版）
- 本主题专题：[核心三原则与 store 机制](core-principles-and-store.md) · [中间件与副作用管理](middleware-and-side-effects.md) · [react-redux 绑定层](react-redux-binding.md) · [Redux Toolkit 2.x 工程化](redux-toolkit-deep-dive.md) · [RTK Query 与 server state](rtk-query-and-server-state.md) · [性能优化与状态规范化](performance-and-normalization.md) · [生态演进与选型](ecosystem-evolution-and-selection.md)

---

## 附：一页速记

**模型层**
1. 三原则：单一 store、state 只读、纯函数 reducer——分别支撑 DevTools/时间旅行、变更审计、可测试可回放。
2. dispatch = 校验 → 同步跑 reducer → 同步通知订阅者 → 返回 action；reducer 里 dispatch 直接报错。
3. action 是可序列化的 plain object（type 必为字符串）——thunk 拦截函数发生在进 store 之前。

**不可变层**
4. 不可变 = O(1) 引用比较，是 useSelector/memo/Reselect 的地基；mutate 引用不变 = 全链路失效。
5. Immer：draft 代理"可变语法写、不可变快照出"；只改 draft 或只 return，不能混用；开发期 autoFreeze 冻结快照。
6. 高频数据（拖拽/鼠标轨迹）不进 store——ref/回调/订阅处理，别让渲染路径背数据频率。

**中间件层**
7. applyMiddleware：`mw({getState,dispatch})(next)(action)` 三层柯里化 + compose 组链；next 下一层、dispatch 重放全链。
8. thunk：RTK 默认副作用方案；createAsyncThunk 是它的三段式封装（pending/fulfilled/rejected + condition/abort）。
9. saga（遗留）→ listenerMiddleware（RTK 内置轻量替代）：四种触发方式四选一，effect 在 reducer 之后跑。
10. 竞态治理：能交给 RTK Query 就不手写；手写优先"latest 标记丢弃过期结果"。

**绑定层**
11. Provider 的 Context 只存 store 实例；数据更新走订阅不走 Context。
12. useSelector：独立订阅 + 默认严格 `===`；新对象必重渲染 → 收窄/shallowEqual/createSelector。
13. connect：默认浅比较 + 一次订阅合并 + 能拦截父级渲染；hooks 胜在灵活，官方现代默认。

**RTK 层**
14. configureStore：生产 `[thunk]`，dev 加 actionCreator/不可变/序列化三检查；autoBatchEnhancer 默认开。
15. createSlice 自动生成 action；extraReducers 响应外部 action（builder 写法，2.0 起唯一合法）。
16. TS 两件套：`RootState = ReturnType<typeof store.getState>` + typed hooks；代码分割用 combineSlices.inject()。

**RTK Query 层**
17. server state 是缓存不是状态：过期/去重/失效/重试/竞态七件事别手写。
18. tag 契约：providesTags 贴标签、invalidatesTags 作废；裸 type 全作废、type+id 精确作废；列表用 LIST id。
19. 乐观更新：updateQueryData 打补丁 + undo patch 回滚；服务端计算结果、高失败率场景改失效重取。
20. 选型：已深度用 Redux 选 RTK Query，否则 TanStack Query；"请求写成 thunk 进 store"永远是错误答案。

**性能与规范化层**
21. Reselect：输入引用稳定是前提；5.0 默认 weakMapMemoize、旧 defaultMemoize 改名 lruMemoize。
22. entityAdapter：`{ids, entities}`；add 不动/set 替换/upsert 浅合并；update 浅更新嵌套整体替换。
23. 排查顺序：Profiler 找"谁渲染" → DevTools 找"哪个 action" → devModeChecks 抓不稳定 selector。

**选型层**
24. 2026 默认：TanStack Query + Zustand/Context；大团队、强规范、重审计、已有投资四个信号占两个以上才上 RTK。
25. SSR/RSC：store 必须 per-request 工厂；react-redux 9 在 RSC 文件里 import 调用会直接 throw。
26. 迁移 legacy：渐进替换（configureStore → createSlice 逐个 → 删常量文件），thunk 天然兼容。

**一句话**
> Redux 的所有面试题，最终都指向同一个判断：**你知不知道自己正在用"不可变 + 纯函数 + 显式事件流"换取可预测与可审计，并且清楚这套交换在哪里失效——引用稳定性、纯函数边界、缓存分层——代价由谁来承担。**
