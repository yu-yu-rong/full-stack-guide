# React 状态管理与选型

> 一句话概括：React 状态管理的全部考题，都可以还原成一个问题——「这段状态的真相源在哪、谁该订阅它、变化怎么传播」；
> 本文按「分层心智模型 → 内置方案极限 → 外部 store 标准 API → Redux/轻量派/Server state 三条产品线 → 选型决策」讲清每个方案的机制、边界与代价。

预计阅读时间：大约 60 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 **React 19.3**（2026-09-09 GA，当前最新稳定版）为基线；生态库注明当前主流版本线：Redux Toolkit 2.x（实测 npm latest 2.16.0，2026-11）、react-redux 9.x（9.3.1，要求 React 18+）、Zustand 5.x（5.1.0）、TanStack Query v5（5.108.x）、MobX 7.x 已是当前主线（npm latest 7.1.8；7.x 相对 6.x 的具体变化细节待核，主流资料仍以 6.x 语义描述）。**Jotai 已于 2026 年发布 3.0**（npm latest 3.0.2，ESM-only；存量项目仍大量使用 2.x）——这比常见面试资料说的「Jotai 2.x」更新，注意口径。Recoil 已于 **2025-01-01 被 Meta 归档**（仓库转只读），详见 5.3。`useSyncExternalStore`（React 18 引入）是外部 store 订阅的标准 API，也是本文机制讲解的核心锚点。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、4.1、6.1、7.1、8 | 状态分几层、内置三件套怎么选、Redux 数据流长什么样、请求该用什么管 |
| 中级（1~3 年） | 全部，重点 2.2、3、4.2~4.4、5.1~5.2 | Context 性能局限、useSyncExternalStore 契约、useSelector 订阅、Zustand/Jotai 机制 |
| 高级（3 年+） | 3.2~3.3、4.5、5.4、6.2~6.3、8 | getSnapshot 缓存坑、防撕裂时序、不可变更新的代价账、乐观更新 |
| 选型/架构 | 1.2、5.5、7 全部、9 | 什么场景不需要状态库、SSR/RSC 兼容账、URL 作为第一等状态 |

目录：

1. 状态分层心智模型：server state 不是 client state
2. React 内置方案：useState / useReducer / useContext 的极限
3. useSyncExternalStore：外部 store 的标准订阅 API
4. Redux 原理：单向数据流的完整闭环
5. 轻量派：Zustand、Jotai、MobX 与 Recoil 的兴衰
6. Server state：TanStack Query / SWR 与「请求不是状态库的事」
7. 选型决策：规模、心智、SSR 与 URL
8. 高频追问集
9. 参考资料

---

## 1. 状态分层心智模型：server state 不是 client state

### 1.1 四层状态与各自的真相源

**结论**：面试里一上来就问「项目里用什么状态管理」，先答分层再答选型——状态按「真相源（source of truth）」分四层，每层有自己的默认方案，选错层比选错库代价大得多。

| 层 | 真相源 | 典型例子 | 默认方案 |
| --- | --- | --- | --- |
| 组件局部状态 | 组件自己 | 输入框草稿、弹窗开关、hover | `useState` / `useReducer` |
| URL 状态 | 浏览器地址栏 | 列表筛选、分页、tab | 路由 API（`useSearchParams` 等），见 7.3 |
| 全局客户端状态 | 前端应用 | 登录用户、主题、侧边栏折叠、跨页面的 UI 偏好 | Context（低频）/ Zustand / Redux / Jotai |
| 服务端状态（server state） | **后端数据库** | 列表数据、详情、缓存、分页 | TanStack Query / RTK Query / SWR，见第 6 章 |

```mermaid
flowchart TB
    subgraph U["URL：导航与筛选状态（真相源 = 地址栏）"]
        U1["?tab=price&page=2&q=react"]
    end
    subgraph C["客户端状态（真相源 = 前端自己）"]
        C1["组件局部<br/>useState / useReducer"]
        C2["跨组件共享<br/>Context / Zustand / Redux / Jotai"]
    end
    subgraph S["服务端状态（真相源 = 后端）"]
        S1["远端数据缓存<br/>TanStack Query / RTK Query / SWR"]
    end
    U1 -->|"解析进组件"| C1
    C2 -.->|"提交数据后触发刷新"| S1
```

**server state 与 client state 的本质区别**（TanStack Query 文档反复强调的心智模型）：客户端状态是**同步的、前端独占的**，你改了它就变；服务端状态是**远程持有的缓存副本**——它异步到达、可能在你不知情时被别人改掉、天然带「过期、去重、失效、重试、竞态」这五件事。这五件事是缓存问题，不是状态管理问题，把列表数据塞进 Redux store 的团队最终都会手写一遍简陋版的缓存系统（见 6.1）。

### 1.2 「你可能不需要状态库」的判断

**结论**：状态库解决的是「跨组件共享 + 变更传播」，先穷尽 React 内置手段，再考虑上库。判断顺序：

1. **只在两三个组件间用？** 先提升到最近公共父组件（lifting state up），用 props 传递——React 官方文档至今的推荐起点。
2. **中间层组件只是搬运 props？** 先考虑组合：把子组件作为 `children` / render prop 传下去，让中间层不感知状态（组件模式的展开见 [组件模式专题](component-patterns.md)）。
3. **确实跨路由、跨远距离组件共享，且变更频繁？** 这才是全局客户端状态的领地——Context（低频）或 Zustand/Redux/Jotai（高频），见 2.2 的分界线。
4. **数据来自后端？** 一律走 server state 库或 RSC 数据获取，**不进** client state 库。

```tsx
// 组合优先的典型例子：中间的 <PageLayout> 不需要知道 toggle 状态
function App() {
  const [open, setOpen] = useState(false);
  return (
    <PageLayout sidebar={<Sidebar open={open} />}>
      <Content onToggle={() => setOpen(o => !o)} />
    </PageLayout>
  );
}
// 若用 Context，则 PageLayout 及其所有中间层都被迫成为 Context 消费者
// ——重渲染面反而扩大（见 2.2）
```

**边界与代价**：「先提升再上库」不是教条——提升的代价是 props 层级变深、父组件重渲染面变大；当提升导致「顶层组件变成状态垃圾桶」时，就该上库了。真正的错误是反向的：**用全局状态库存本该局部的状态**（把表单输入、弹窗开关塞进 Redux），状态永远不清理、组件无法复用。

---

## 2. React 内置方案：useState / useReducer / useContext 的极限

### 2.1 内置三件套的分工

| API | 定位 | 适用 | 不适用 |
| --- | --- | --- | --- |
| `useState` | 单值局部状态 | 原子的小状态 | 多子字段联动（写起来散） |
| `useReducer` | 本地状态机 | 多子字段、变更规则复杂、下一个状态依赖上一个状态 | 跨组件共享 |
| `useContext` | **跨层传值**（依赖注入） | 主题、locale、当前用户等低频全局值 | 高频变更的状态容器（见 2.2） |

`useReducer` + `useContext` 组合起来确实能搭出一个「迷你 Redux」：reducer 管变更规则，Context 负责分发。**这是合法的，但有明确的上限**——上限不在功能，在性能模型。

### 2.2 Context 作状态管理的性能局限

**结论**：Context 是「传值」机制不是「订阅」机制——Provider 的 `value` 变化时，**所有消费该 Context 的组件全量重渲染**，无论它们用到 value 里的哪个字段，也没有 selector 可以只订阅一部分。

**机制**：Context 变化沿 fiber 树传播时，React 用 `Object.is` 比较 `value` 的新旧引用；引用变了，**所有**读到这个 Context 的消费者都标记重渲染。`value` 通常是一个大对象，任何字段更新都产生新引用 → 所有消费者重渲染。细粒度的重渲染治理手段（memo、selector 订阅、依赖图）见 [性能优化专题](performance-optimization.md)，这里只给结论：**Context 的订阅粒度是「整个 value」，这是设计使然，不是 bug**。

```tsx
// ❌ 反例：把高频状态放进 Context
const AppState = createContext(null);

function App() {
  const [state, dispatch] = useReducer(reducer, { user, theme, cursor: 0 });
  // cursor 每 100ms 更新一次 → 所有 use(AppState) 的组件每 100ms 重渲染
  return <AppState value={{ state, dispatch }}>...</AppState>;
}
```

```tsx
// ✅ 拆分 + 隔离：低频状态才进 Context，高频状态用稳定引用隔离
const UserContext = createContext(null);
const ThemeContext = createContext(null);
// dispatch 引用稳定（useReducer 保证），单独放一个 Context 不触发重渲染
const DispatchContext = createContext(null);
```

**边界与代价**：Context 的三个公认边界——

| 边界 | 说明 | 兜底 |
| --- | --- | --- |
| 全量重渲染 | value 引用一变，所有消费者重渲染 | 拆分 Context、value 引用稳定化（memo 化的 value）、把组件隔离到子树 |
| 不能按字段订阅 | 没有 selector 概念 | 需要字段级订阅就是该用 Zustand/Jotai 的信号 |
| 状态与渲染耦合 | Context 状态死了就没了，且默认不是「外部」数据 | 需要脱离 React 生命周期的状态 → 外部 store（第 3 章） |

**追问：为什么官方不再推荐 Context 存高频状态？** React 官方文档对 Context 的定位原文是「让组件能**接收**变化」的低频场景（主题、语言）；高频状态用 Context 的重渲染面是 O(消费组件数) 的，而 selector 订阅的重渲染面是 O(用到该字段的组件数)。这也解释了 react-redux 为什么不直接把 state 放 Context 里传播（见 4.3：Context 只存 store 实例，数据更新走订阅）。

### 2.3 状态提升与组合优先

**结论**：内置方案的推荐使用顺序是「`useState` → 提升/组合 → `useReducer` → Context（低频）」，越靠后越要谨慎。`useReducer + Context` 组合的合理上限是：**变更频繁度低 + 消费者少 + 字段全消费**（如主题切换）。超过这条线，性能模型从「订阅」退化成「广播」，第 3 章的外部 store 才是正解。

---

## 3. useSyncExternalStore：外部 store 的标准订阅 API

### 3.1 为什么需要它：并发渲染与撕裂读（torn read）

**结论**：React 18 引入并发渲染后，一次渲染可能被中断、分片，甚至以低优先级「预演」。如果状态存在 React 外部（模块变量、第三方库、`window` 上的对象），React 渲染期间读外部 store 就可能出现**撕裂**：同一个 store，不同组件在同一帧读到了不同版本。`useSyncExternalStore` 就是 React 给外部 store 提供的官方订阅协议，Zustand、react-redux 9、Jotai 内部全部构建在它之上。

**机制**（防撕裂时序，依据 react.dev 官方文档）：

```mermaid
sequenceDiagram
    participant R as React（transition 渲染）
    participant S as 外部 store
    Note over R: 组件渲染开始，getSnapshot() 返回 v1
    S->>S: 渲染尚未提交时 store 被修改
    R->>S: 提交 DOM 前，React 再调一次 getSnapshot()
    S-->>R: 返回 v2（≠ v1）
    Note over R: 检测到不一致：放弃本次渲染结果，<br/>以 blocking（同步）模式从头重渲染
    Note over R: 保证屏幕上每个组件读到同一版本的 store
```

官方文档的表述：对每个 transition 更新，React 会在「应用 DOM 变更之前」再次调用 `getSnapshot`，若与首次调用结果不同，则**放弃 transition、改以阻塞更新从头渲染**，「以确保屏幕上所有组件反映的是 store 的同一个版本」。没有这个协议，用普通 `subscribe + useState` 手写外部订阅的库在并发渲染下都会出现撕裂——这就是 React 18 时代所有状态库必须迁移的原因。

### 3.2 API 契约与 getSnapshot 缓存坑

```js
const snapshot = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)
```

| 参数 | 契约 | 违反后果 |
| --- | --- | --- |
| `subscribe` | 注册回调到 store，返回取消订阅函数；**引用必须稳定**（定义在组件外或 `useCallback`） | 内联定义 → 每次渲染都是新函数 → React 每次渲染都重新订阅 |
| `getSnapshot` | 返回组件需要的 store 快照；**store 未变时重复调用必须返回同一引用**（React 按 `Object.is` 判断） | 每次返回新对象 → 重渲染 → 再返回新对象 → **无限循环**，报错 "The result of getSnapshot should be cached" |
| `getServerSnapshot` | 服务端渲染与 hydration 期间使用的快照，客户端与服务端必须一致 | 省略且组件参与 SSR → 服务端渲染直接抛错 |

**getSnapshot 缓存坑**是本 API 的第一大坑，也是理解 Zustand `useShallow`、react-redux `shallowEqual` 的地基：

```tsx
// ❌ 每次调用返回新对象 → 无限循环
useSyncExternalStore(store.subscribe, (state) => ({ count: state.count }));
// ✅ 方式一：selector 直接返回 store 里的既有引用（推荐，成本为零）
useSyncExternalStore(store.subscribe, (state) => state.count);
// ✅ 方式二：返回组合对象时，缓存上次快照——store 没变就返回同一个引用
```

**边界与代价**：两条官方注意事项——(1) 不要在 `useSyncExternalStore` 读到的 store 值上挂起（suspend）：外部 store 的变更不能标记为 transition，会把已渲染内容顶成 Suspense fallback；(2) React 官方立场是**能用 `useState`/`useReducer` 就别用这个 API**——它是给「对接既有非 React 代码」准备的桥，不是日常状态管理的首选。理解它的价值在两点：读懂 Zustand 的实现（3.3），以及排查「订阅类」重渲染问题。

### 3.3 手写最小 store：selector 订阅（Zustand 的骨架）

下面这份 60 行实现就是 Zustand 的骨架——模块级 store + `useSyncExternalStore` + selector：

```tsx
import { useSyncExternalStore } from 'react';

function createStore(initialState) {
  let state = initialState;
  const listeners = new Set();
  return {
    getState: () => state,
    getInitialState: () => initialState,          // 供 getServerSnapshot 使用
    setState: (partial) => {
      // 不可变替换：新引用是 React 判断「变了」的唯一依据
      state = { ...state, ...(typeof partial === 'function' ? partial(state) : partial) };
      listeners.forEach((l) => l());              // 变了 → 通知所有订阅者
    },
    subscribe: (listener) => {
      listeners.add(listener);
      return () => listeners.delete(listener);    // 返回取消订阅函数
    },
  };
}

const store = createStore({ count: 0, text: '' });

// selector 订阅：只有「选中的切片」变化才重渲染
function useStore(selector) {
  return useSyncExternalStore(
    store.subscribe,                              // 模块级引用，永不重订阅
    () => selector(store.getState()),
    () => selector(store.getInitialState()),      // SSR/hydration 快照
  );
}

// 用法
function Counter() {
  const count = useStore((s) => s.count);         // text 变化不会让 Counter 重渲染
  return <button onClick={() => store.setState((s) => ({ count: s.count + 1 }))}>
    {count}
  </button>;
}
```

**机制要点**：重渲染的粒度由 `useSyncExternalStore` 的 `Object.is` 判断决定——`selector` 返回 `s.count`（number）时，只有 count 真的变了才重渲染。这正是「selector 粒度订阅」的全部秘密：**没有魔法，就是把比较粒度从「整个 state」缩到「你选的切片」**。

**边界与代价**：这个最小实现缺了三样东西，也正是真实库补齐的部分——(1) selector 返回新对象时的**快照缓存/浅比较**（Zustand 的 `useShallow`、react-redux 的 `shallowEqual`，本质都是给比较加一层缓存）；(2) **撕裂安全**的边界情况（Zustand 文档自称处理了 zombie children 与 context loss）；(3) SSR 时**每请求独立的 store**（模块级单例会在服务端跨请求泄漏，见 7.2）。对照 Zustand 源码：`zustand/react.ts#useStore` 正是 `useSyncExternalStore(api.subscribe, () => selector(api.getState()), () => selector(api.getInitialState()))`，与上面的手写版一一对应。

---

## 4. Redux 原理：单向数据流的完整闭环

### 4.1 核心闭环：dispatch → reducer（纯函数）→ 新 state

**结论**：Redux 只有三条原则——**单一 store**（整个应用一棵状态树）、**state 只读**（唯一改变方式是 dispatch 一个 action）、**变更由纯函数 reducer 完成**（`(state, action) => newState`，同输入必同输出，不许有副作用）。面试答 Redux，先画闭环再谈生态：

```mermaid
flowchart LR
    UI["UI 组件"] -->|"事件 → dispatch(action)"| MW["中间件链<br/>thunk / logger / saga"]
    MW --> R["rootReducer<br/>（纯函数）"]
    R --> NS["新 state<br/>（不可变替换，新引用）"]
    NS --> SUB["store 通知订阅者"]
    SUB --> US["useSelector 引用比较<br/>变了才重渲染"]
    US --> UI
```

**机制**（源码级，`redux/src/createStore.ts` 简化）：`createStore` 内部就是「一个变量 + 一个监听器集合」：

```js
// redux/src/createStore.ts（简化）
let currentState = preloadedState;
let listeners = [];

function dispatch(action) {
  if (!isPlainObject(action)) throw new Error('Actions must be plain objects');
  currentState = currentReducer(currentState, action);  // 纯函数算出新 state
  listeners.slice().forEach((l) => l());                // 通知所有订阅者
  return action;
}
function subscribe(listener) {
  listeners.push(listener);
  return () => { listeners = listeners.filter((l) => l !== listener); };
}
function getState() {
  return currentState;                                  // 返回当前引用
}
```

几十行核心代码解释了 Redux 的一切行为：reducer 在 `dispatch` 内同步执行；`getState` 返回的是引用；通知是同步遍历 listeners。**Redux 本身与 React 无关**——它是一个状态容器库，React 靠 react-redux 这层绑定接入（4.3）。

### 4.2 中间件链：applyMiddleware 的洋葱结构

**结论**：中间件是对 `dispatch` 的包装链，`applyMiddleware` 用 `compose` 把 `[a, b, c]` 组合成 `a(b(c(store.dispatch)))`——请求从外层进、从内层出，典型洋葱结构；副作用（异步请求、日志、路由跳转）全部住在中间件里，reducer 保持纯函数。

```js
// redux/src/applyMiddleware.ts（简化）
const middlewareAPI = { getState: store.getState, dispatch: (...args) => dispatch(...args) };
const chain = middlewares.map((mw) => mw(middlewareAPI));   // 每个中间件拿到同一套 API
dispatch = compose(...chain)(store.dispatch);               // 逐层包裹 dispatch
```

```mermaid
flowchart LR
    A["dispatch(action)"] --> T["thunk 中间件<br/>action 是函数？→ 执行它"]
    T --> L["logger 中间件<br/>next 前后打日志"]
    L --> D["真正的 store.dispatch<br/>→ reducer 执行"]
```

两个必考中间件的定位差异：

| 维度 | redux-thunk | redux-saga |
| --- | --- | --- |
| 形态 | 函数（action creator 返回函数） | Generator，独立运行的任务 |
| 副作用组织 | 就地 async/await，直白 | `take`/`fork`/`call` 声明式监听，可测试性强 |
| 取消/竞态 | 手写（AbortController 等） | 内建（`takeLatest`/`takeEvery`） |
| 心智负担 | 低，多数项目够用 | 高（一套 DSL），复杂后台编排时才值得 |
| RTK 时代定位 | RTK 内建默认（`createAsyncThunk` 封装了它） | 非主流，遗留项目维护 |

**边界与代价**：中间件的灵活性是 Redux 历史上「action 到底该放什么」长期混乱的根源。RTK 的态度是把最常见的 thunk 内建、其余场景给 `createListenerMiddleware`（响应式副作用）——**生态在收敛，saga 在遗留系统之外已很少新上**。

### 4.3 react-redux：Provider 与 useSelector 的订阅机制

**结论**：react-redux 的关键设计是「**Context 只存 store 实例，不存 state**」——数据更新走 store 订阅而非 Context 传播，因此避开了 2.2 的 Context 全量重渲染问题。

**机制**：

1. `<Provider store={store}>` 把 store 实例放进 React Context。store 实例生命周期内引用稳定，Context 的 value 永不变，所以 Provider 这层不引发重渲染。
2. `useSelector(selector)` 内部基于 `useSyncExternalStore` 家族 API 建立订阅（v8 起迁移到该家族；v9 的 `useSelector` 实际调用 `use-sync-external-store/with-selector.js` 的 `useSyncExternalStoreWithSelector`——其内部基于 React 18 内置实现，不再带兼容 shim；官方迁移文档原文：「v8 switched from internal subscription management to React's new useSyncExternalStore hook… React-Redux v9 switches to requiring React 18」）。**每次调用 `useSelector` 都是独立订阅**。
3. store 变化时订阅回调执行，React 重跑 selector 并做**引用比较**：新结果与旧结果 `===` 不同才重渲染。官方文档原文：「`useSelector()` will do a reference comparison of the previous selector result value and the current result value. If they are different, the component will be forced to re-render」——默认是**严格 `===`**，不是浅比较（这是与 `connect` 的 mapState 用浅比较的历史差异）。
4. 开发期检查（v8.1+）：`stabilityCheck` 警告「同输入返回不同引用」的 selector，`identityFunctionCheck` 警告 `state => state` 整树订阅——两个都是重渲染事故的常见源头。

**重渲染排查清单**（中级面试最爱）：

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| selector 返回 `{ a, b }` 每次都重渲染 | 每次返回新对象，`===` 必不相等 | 拆成多次 `useSelector` 各取一个字段；或 `createSelector`（Reselect）记忆化；或 `useSelector(sel, shallowEqual)` |
| 父组件渲染导致子组件重渲染 | `useSelector` 不拦截来自父级的渲染（与 `connect` 的差异） | 子组件包 `React.memo` |
| dispatch 无关 action 也重渲染 | selector 返回整树或新引用 | 收窄 selector；看 DevTools 里该组件实际订阅的切片 |
| 转瞬即逝的「僵尸子组件」读取到过期数据 | 旧版订阅模型在并发渲染下的经典问题 | v8+ 基于 `useSyncExternalStore` 已根治 |

### 4.4 Redux Toolkit 2.x 与 RTK Query

**结论**：官方文档明确「今天写任何 Redux 逻辑都应该用 Redux Toolkit（RTK），不应再直接用 legacy `redux` 核心包」。RTK 2.x（npm latest 2.16.0）把样板代码压缩到接近 Zustand 的水平。

```tsx
import { configureStore, createSlice, createAsyncThunk } from '@reduxjs/toolkit';

// ① createSlice：自动生成 action creator 与 action type；基于 Immer，
//    允许「可变语法」写法，产出仍是不可变更新
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    incremented: (state) => { state.value += 1 },      // 看似可变，Immer 代理产出新树
  },
  // 异步三段式：pending / fulfilled / rejected 自动生成
  extraReducers: (builder) => {
    builder.addCase(fetchCount.fulfilled, (state, action) => { state.value = action.payload });
  },
});

// ② createAsyncThunk：抽象「请求前/后 dispatch」的标准模式
const fetchCount = createAsyncThunk('counter/fetch', async (amount: number) => {
  const res = await api.fetchCount(amount);
  return res.data;
});

// ③ configureStore：自动合并 reducer、内建 thunk 中间件、接 DevTools、
//    开发期自动加入「可变性/序列化检查」中间件
export const store = configureStore({ reducer: { counter: counterSlice.reducer } });
```

**RTK Query** 是 RTK 内建的「数据获取 + 缓存」方案（`@reduxjs/toolkit/query` 入口）：定义 endpoint，自动生成 React hooks、reducer 与中间件，接管 loading/缓存/失效——官方原话是「可以让你不再为管理请求写任何 thunk、reducer、action creator 或 effect hook」。缓存失效用 **tag 机制**：查询声明 `providesTags`，变更声明 `invalidatesTags`，变更成功后相关查询自动重新拉取。对已在 Redux 生态内的团队，RTK Query 兼做 server state 是「不引入第二个库」的合理路线（与 TanStack Query 的取舍见 6.1 与 Q7）。

### 4.5 不可变更新的意义与代价

**结论**：Redux 强制不可变不是为了哲学，是**为了让「变没变」的判断降到 O(1)**——`===` 比较两个引用即可，这正是 `useSelector`、`React.memo`、Reselect 记忆化能工作的前提。

| 收益 | 依赖它的机制 |
| --- | --- |
| 变更检测 O(1) | `useSelector` 引用比较、`React.memo`、`useMemo`/`useEffect` 依赖数组 |
| 时间旅行调试 | 每个快照不可变 → 可保留、可回放（Redux DevTools） |
| 变更可追溯 | 每次变更 = 一个 action + 一棵新树，历史天然可审计 |

**代价账**：手写展开运算符在深层嵌套下可读性崩坏（`...state.a.b.c` 三层起步）；Immer 用 Proxy 让你写「可变语法」但产出不可变快照，代价是每次更新多一层代理开销与心智换算（「写的是可变，拿到的是不可变」）。**边界**：不可变更新意味着每次变更都产生新对象，超大状态树高频更新时的 GC 压力是真实存在的——这也是 MobX 路线（5.4）存在的理由。

---

## 5. 轻量派：Zustand、Jotai、MobX 与 Recoil 的兴衰

### 5.1 Zustand：provider-free 的 selector 订阅

**结论**：Zustand（npm latest 5.1.0，约 0.5~1KB gzip）的核心主张是「**hook 即 store**」——`create` 返回一个 hook，store 是模块级单例，**不需要 Provider**，任意组件直接调用。3.3 节的手写实现就是它的骨架，真实库在此之上补了快照缓存、中间件与并发安全。

```tsx
import { create } from 'zustand';
import { useShallow } from 'zustand/react/shallow';

const useBearStore = create((set) => ({
  bears: 0,
  fish: 0,
  increase: () => set((s) => ({ bears: s.bears + 1 })),   // set 默认浅合并
}));

function BearCounter() {
  const bears = useBearStore((s) => s.bears);             // 只订阅 bears
  return <button onClick={useBearStore.getState().increase}>{bears}</button>;
}

// selector 返回新对象时必须浅比较，否则每次渲染都重渲染（与 3.2 同坑）
const { bears, fish } = useBearStore(useShallow((s) => ({ bears: s.bears, fish: s.fish })));
```

**机制**：provider-free 的原理是 store 不放 Context 里，而是**模块作用域变量**——`useStore` 内部调 `useSyncExternalStore(api.subscribe, () => selector(api.getState()), () => selector(api.getInitialState()))`，`api` 从闭包里来，与组件树位置无关（源码锚点 `zustand/react.ts#useStore`）。selector 粒度订阅由 `Object.is` 免费提供（3.3）。

| 能力 | API | 说明 |
| --- | --- | --- |
| 瞬时订阅（不渲染） | `useBearStore.subscribe(selector, cb)` | 高频状态（鼠标轨迹、动画值）绕过渲染直接回调；注意内置 `subscribe` 只收监听器，**带 selector 的 subscribe 需要挂 `subscribeWithSelector` 中间件** |
| 持久化 | `persist` 中间件 | localStorage/AsyncStorage 透明同步，支持版本迁移 |
| DevTools | `devtools` 中间件 | 接入 Redux DevTools |
| 脱离 React | `zustand/vanilla` | 同一 store 在非 React 代码里用 `getState/setState/subscribe` |
| 中间件清单 | `redux` / `devtools` / `subscribeWithSelector` / `combine` / `persist` | 仓库 `src/middleware.ts` 实际导出就这些 |

**边界与代价**：没有 action 命名规范与强制单向流，团队大了容易写散（「改状态的地方到处都是」）；跨模块循环依赖 store 时容易踩初始化顺序问题；SSR 下模块级 store 跨请求共享，必须做每请求隔离（7.2）。

### 5.2 Jotai：原子派生模型

**结论**：Jotai 的模型是「**atom（最小状态单元）+ 派生 atom（依赖其他 atom 计算）**」，运行时自动追踪 atom 之间的依赖图——只有真正依赖了变化 atom 的组件才重渲染，适合状态天然呈细粒度依赖图的场景（复杂表单联动、编辑器）。

```tsx
import { atom, useAtomValue, useSetAtom } from 'jotai';

const countAtom = atom(0);
// 派生 atom：只声明依赖，更新与重算自动沿依赖图传播
const doubledAtom = atom((get) => get(countAtom) * 2);

function Double() {
  const doubled = useAtomValue(doubledAtom);   // 只订阅 doubledAtom 及其依赖
  const setCount = useSetAtom(countAtom);
  return <button onClick={() => setCount((c) => c + 1)}>{doubled}</button>;
}
```

**机制**：每个 atom 是一个带依赖记录的节点，`useAtomValue` 底层同样走 `useSyncExternalStore` 订阅该 atom 的变更事件；派生 atom 变更时只通知其订阅者，未受影响的 atom 链不重算。异步 atom 直接把 getter 写成 async（配合 Suspense），这是它比 Zustand 优雅的地方。

**版本注意（时效信息，已核实）**：Jotai **3.0 已于 2026 年发布**（npm latest 3.0.2），改为 ESM-only、部分 API（如 `atomFamily`）拆分到子包；2.x（最后版本 2.20.3）仍是下载量最大的存量主线。面试说「Jotai 2.x」可以，说「Jotai 3 已发布」更准。

### 5.3 Recoil：Meta 已归档，新项目禁用

**结论**：Recoil（Meta 出品的原子模型先行者，2020 发布）**仓库已于 2025-01-01 被 Meta 归档转只读**，核心维护者更早已离开 Meta，长期停在 0.x、未到 1.0。新项目禁用；存量项目的主流迁移路线是 **Jotai**（同为原子模型，API 心智几乎平移：atom/selector 对应）或 Zustand（共享状态 + selector 订阅）。社区分叉 `recoil-community` 在维护 React 18/19 兼容，但选新分叉不如直接迁移。Recoil 的历史价值在于把「原子 + 派生」模型带火，Jotai 是它的精神后继者。

### 5.4 MobX：可观察对象 vs 不可变快照

**结论**：MobX 走的是与 Redux 相反的路线——**可变 + 自动依赖追踪**：state 是可观察对象（proxy），直接改属性，MobX 记录「谁在渲染中读了哪些属性」，属性变了只通知读过它的组件。没有 dispatch、没有 reducer、没有不可变快照。

| 维度 | Redux（不可变快照） | MobX（可观察对象） |
| --- | --- | --- |
| 变更方式 | dispatch action，纯函数产出新树 | 直接赋值 `store.count++` |
| 变更检测 | `===` 引用比较（O(1)，但每次更新分配新对象） | 属性级依赖追踪（读取时收集，写入时触发） |
| 渲染粒度 | selector 粒度（要写 selector） | 属性粒度（自动，无需 selector） |
| 调试 | 时间旅行、action 日志一流 | 变更分散、日志弱 |
| 心智 | 函数式、显式 | OOP、隐式 |
| 与 TS/装饰器 | 平常 | `makeAutoObservable` 现代用法为主 |

**边界与代价**：MobX 的隐式依赖追踪在「渲染期间读了什么」这个层面是魔法——重渲染不直观、测试依赖运行时行为；React 19 函数式组件 + RSC 的主流方向与 OOP 风格亲和度低，MobX 在新项目的份额持续萎缩，但在遗留大型中后台里依然稳定。版本线注意：MobX 7.x 已是当前主线（npm latest 7.1.8，实测核实）；据报道 7.x 去掉了非 Proxy 回退与遗留装饰器支持，**具体变化细节未对照官方 changelog 核实，引用时注明**。

### 5.5 与 Redux 的取舍总表

| 维度 | Redux Toolkit | Zustand | Jotai | MobX |
| --- | --- | --- | --- | --- |
| 包体（gzip 约） | ~15KB | ~1KB | ~3KB | ~15KB |
| 心智模型 | 单向流 action→reducer | hook 即 store | 原子依赖图 | 响应式对象 |
| 样板 | 低（RTK 后） | 极低 | 低 | 低 |
| 强规范/可审计 | 最强（action 日志） | 弱 | 中 | 弱 |
| DevTools | 一流（时间旅行） | 中间件接入 Redux DevTools | 扩展 | 一般 |
| 生态/团队普及 | 最大装机量 | 2025-2026 新项目调查中推荐度最高 | 细粒度场景强 | 存量为主 |
| 适用团队 | 大团队、强规范、复杂变更流 | 中小团队、快速迭代 | 细粒度联动状态 | OOP 遗留/游戏编辑器类 |

---

## 6. Server state：TanStack Query / SWR 与「请求不是状态库该干的事」

### 6.1 为什么「请求不是状态库该干的事」

**结论**：把接口数据塞进 Redux/Zustand，你只是存了「某一刻的快照」，而 server state 真正需要的是**缓存语义**：过期判断（stale）、同 key 去重、失效与重新验证、重试、竞态取消、后台刷新、分页缓存回收。这七件事手写一遍就是一个简陋的 TanStack Query——**「存请求结果」是状态库能干的，「管缓存」不是**。

| 手写进状态库 | TanStack Query v5 给的 |
| --- | --- |
| loading/error 布尔值满天飞 | 每个查询自带 `isPending/isError/data` 状态机 |
| 两个组件同请求发两次 | 同 `queryKey` 的并发请求**自动去重**，共享同一次 in-flight Promise |
| 不知道数据旧不旧 | `staleTime`（多久内算新鲜）与 `gcTime`（缓存多久回收）分离 |
| 改了数据手动刷新所有相关列表 | `invalidateQueries` 按 key 前缀失效，自动重新验证 |
| 切回标签页不刷新 | 窗口聚焦自动重新验证（可关） |
| 竞态覆盖（慢请求覆盖新请求） | 按 key 管理，取消与顺序由库保证 |

### 6.2 缓存、去重、失效与乐观更新

```tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

// ① 同一 queryKey 全应用共享缓存：N 个组件挂载只发一次请求
const { data, isPending, isError } = useQuery({
  queryKey: ['todos', filter],                 // key 变了 = 不同的缓存条目
  queryFn: () => api.fetchTodos(filter),
  staleTime: 30_000,                           // 30s 内视为新鲜，不重发
});

// ② 乐观更新：先改缓存再发请求，失败回滚快照
const qc = useQueryClient();
const mutation = useMutation({
  mutationFn: api.addTodo,
  onMutate: async (newTodo) => {
    await qc.cancelQueries({ queryKey: ['todos'] });          // 防竞态
    const prev = qc.getQueryData(['todos']);                  // 快照
    qc.setQueryData(['todos'], (old) => [...old, newTodo]);   // 乐观写入
    return { prev };                                          // 传给 onError
  },
  onError: (_err, _v, ctx) => qc.setQueryData(['todos'], ctx.prev),  // 回滚
  onSettled: () => qc.invalidateQueries({ queryKey: ['todos'] }),    // 最终对账
});
```

```mermaid
flowchart TB
    A["组件 A 挂载 useQuery(['todos'])"] --> B{缓存中有同 key 条目？}
    B -->|"有且未过期 staleTime 内"| C["直接返回缓存，不发请求"]
    B -->|"有但已过期"| D["先返回旧数据<br/>后台重新验证"]
    B -->|"无"| E["发起请求，条目进入缓存"]
    F["组件 B 同时挂载，同 key"] --> G["不重复请求<br/>共享同一 in-flight Promise"]
    H["invalidateQueries(['todos'])"] --> D
```

**机制**：TanStack Query 本质是一个**外部 store + 缓存字典**——`queryKey` 是缓存键，每个条目自带 Promise、时间戳与订阅者列表，组件通过 `useSyncExternalStore` 类机制订阅条目状态（内部 `queryCache` 通知）。SWR 是同思想的轻量实现（stale-while-revalidate 命名来源），API 更小，但去重、失效、乐观更新的工程化程度 Query 更全。**边界与代价**：Query 的代价是「缓存即状态」的心智——调试时要区分「组件状态」与「缓存条目状态」；key 设计错误（漏了依赖参数）是最高频事故，表现为「数据不刷新」。

### 6.3 与 React 19 use() / Suspense 的关系

**结论**：React 19 把「读 Promise」内建了——`use(promise)` 可以在组件里直接消费 Promise 并配合 Suspense（机制详见 [React 19 与并发专题](react19-and-concurrency.md)），这解决了「数据到达前显示什么」的**渲染编排**问题；但**缓存、去重、失效**依然是 React 不提供的——`use()` 不会帮你去重两次相同请求，也不会在焦点回归时刷新。两者是互补而非替代：

| 关注点 | `use()` + Suspense（React 内建） | TanStack Query / RTK Query |
| --- | --- | --- |
| 数据到达前显示什么 | Suspense fallback 编排 | 也支持（`useSuspenseQuery`） |
| 同请求去重 | 手写（Promise 缓存层） | 内建（queryKey/endpoint） |
| 失效与重新验证 | 无 | 内建 |
| RSC 场景 | 服务端组件直接 `await`，**不需要**这两个库 | 仅客户端组件需要 |

工程组合建议：RSC 里服务端直接 fetch + `use()`；客户端交互数据（轮询、失效、乐观更新）交给 TanStack Query；两层的桥接用 Query 的 prefetch/hydration（`dehydrate/hydrate`）把服务端取好的数据注入客户端缓存，避免客户端二次请求。SSR/RSC 的整体架构见 [SSR 与 Server Components 专题](ssr-and-server-components.md)。

---

## 7. 选型决策：规模、心智、SSR 与 URL

### 7.1 决策表

**结论**：2026 年的主流默认组合是 **TanStack Query（server state）+ Zustand 或 Context（client state）+ URL（导航与筛选）**；Redux Toolkit 适合「大团队 + 强规范 + 已有投资」，而非每个新项目的起点。

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 状态基本局部 | `useState`/`useReducer` + 提升/组合 | 零依赖，先穷尽内置（1.2） |
| 少量低频全局客户端状态 | Context（拆分 value） | 内置、够用，重渲染面可控 |
| 中小型、高频全局客户端状态 | **Zustand** | provider-free、1KB、selector 订阅、学习成本最低 |
| 状态天然细粒度联动（表单/编辑器） | **Jotai** | 原子依赖图最小化重渲染 |
| 大团队、强规范、需要时间旅行审计 | **Redux Toolkit** | 单向流 + DevTools 生态 + 团队心智成熟 |
| 服务端数据 | **TanStack Query**（或已用 Redux 则 RTK Query） | 缓存语义（6.1），别手写 |
| 导航/筛选/分页 | **URL**（7.3） | 可分享、可回退、可刷新 |
| 存量 Recoil | 迁移 Jotai/Zustand | Recoil 已归档（5.3） |

### 7.2 SSR/RSC 兼容：Next.js App Router 的账

**结论**：App Router 下所有状态库都要回答「**服务端每个请求的状态隔离**」——模块级单例 store 在服务端会跨请求泄漏用户数据。

| 库 | App Router 适配成本 | 要点 |
| --- | --- | --- |
| Context | 最低 | RSC 可渲染 Context（19.3 起 Server Components 可直接渲染来自 'use client' 模块的 Context，不再需要 Provider 包装组件） |
| Zustand | 低 | provider-free 最顺；但 SSR 必须用「每请求 createStore + 包一层 Context 传入」的官方模式，避免模块单例跨请求泄漏 |
| Redux Toolkit | 中 | store 不能模块级单例：需 per-request store 工厂 + 客户端边界里包 `<Provider>`；RTK Query 有官方 Next.js 集成指引 |
| Jotai | 低~中 | 客户端有默认 store；SSR 场景官方同样建议每请求 Provider 隔离 |
| TanStack Query | 中 | RSC 里不需要（服务端直接 await）；客户端部分需 `QueryClient` 每请求实例化 + `dehydrate/hydrate` 传递 |

通用规则：**任何模块级状态（store 单例）在服务端都是每请求的隐患**——这与后端「单例 Service 不能存请求状态」是同一条纪律（对照 [Spring 单例 ≠ 线程安全](../../backend/java/spring/ioc-and-aop.md) 的坑一）。RSC 能把「数据获取」整体上移到服务端后，客户端状态库的负担显著变轻——选型时先问「这页有多少状态真的需要活到客户端」。

### 7.3 URL 是第一等状态

**结论**：能从界面读出来的状态（tab、筛选、分页、排序、搜索词），放进 URL 而不是组件 state 或 store——它天然获得**可分享、可刷新、可前进后退、可回滚**四个能力，且真相源唯一。

```tsx
import { useSearchParams } from 'react-router';

function FilterBar() {
  const [params, setParams] = useSearchParams();
  const q = params.get('q') ?? '';
  return (
    <input
      value={q}
      onChange={(e) => setParams({ q: e.target.value, tab: params.get('tab') ?? 'all' })}
    />
  );
}
```

**边界**：不是所有状态都该进 URL——高频连续变化（拖拽位置）、隐私信息、超过 URL 长度限制的复杂对象留在组件/localStorage；进 URL 的标准是「**用户会想分享或回退到它吗**」。URL 状态与 server state 是天然搭档：URL 变 → queryKey 变 → 缓存条目跟着 URL 走，刷新/分享后数据语义不丢。

---

## 8. 高频追问集

**Q1：Redux 为什么强制不可变？**
期望答案：让「变没变」的判断降为 O(1) 引用比较——`useSelector`、`React.memo`、`useEffect` 依赖、Reselect 记忆化全部建立在这个前提上；同时换来时间旅行与变更可追溯。代价是深层嵌套手写展开困难（RTK 用 Immer 以「可变语法」产出不可变快照解决）与高频更新的 GC 压力。

**Q2：useSelector 总是重渲染，怎么排查？**
期望答案：先查 selector 是否每次返回新对象（默认 `===` 比较，新对象必不相等）——拆成多次 `useSelector` 各取单字段、或 `createSelector` 记忆化、或传 `shallowEqual`；再查是否 `state => state` 整树订阅（v8.1+ 有 `identityFunctionCheck` 警告）；父组件引起的重渲染 `useSelector` 不拦截，需 `React.memo`。工具：React Profiler 看渲染原因、Redux DevTools 看 action 与订阅切片。

**Q3：Zustand 怎么做到不用 Provider？**
期望答案：store 是模块作用域单例，`create` 返回的 hook 通过闭包持有 api，不依赖组件树位置；订阅用 `useSyncExternalStore(api.subscribe, () => selector(api.getState()))`。对比 react-redux：Context 只存 store 实例、数据走订阅；Zustand 连 Context 都省了。代价是 SSR 下模块单例跨请求泄漏，需每请求工厂模式。

**Q4：多组件共享一个请求怎么去重？**
期望答案：三选一——TanStack Query/SWR：同 queryKey/key 自动共享 in-flight Promise；RTK Query：同 endpoint + 参数自动去重；裸写 thunk：需要模块级 Promise 缓存 + requestId 守卫 + 竞态取消（AbortController），本质上是在手写 Query 的去重层——所以默认答案是用 server state 库。

**Q5：为什么官方不再推荐 Context 存高频状态？**
期望答案：Context 是广播不是订阅——value 引用一变，所有消费者全量重渲染，没有字段级 selector；订阅粒度是「整个 value」。官方定位是低频场景（主题/语言/用户）。高频状态的正确路径是外部 store + `useSyncExternalStore` 的 selector 订阅，粒度从 O(消费者) 缩到 O(用到该字段的组件)。

**Q6：tearing（撕裂读）是什么，谁解决了它？**
期望答案：并发渲染下同一外部 store 在同一帧被不同组件读到不同版本。`useSyncExternalStore` 是官方解法：transition 提交前再调一次 `getSnapshot`，结果不一致就放弃并以 blocking 模式重渲染，保证全屏一致。React 18 后所有状态库迁移到该 API 的原因即此。

**Q7：RTK Query 和 TanStack Query 怎么选？**
期望答案：已深度使用 Redux 的团队选 RTK Query（不引第二个库、缓存进 DevTools）；否则 TanStack Query（生态默认、功能更全、无 Redux 依赖）。两者都解决同一组缓存语义；关键错误是「因为用了 Redux 所以把请求手写成 thunk 塞 store」——那是在手写简陋版缓存。

**Q8：乐观更新怎么做，什么时候不做？**
期望答案：`onMutate` 先取消在途查询、快照旧数据、乐观写入缓存；失败在 `onError` 用快照回滚；`onSettled` 无条件 `invalidateQueries` 对账。不适合：结果由服务端计算（无法乐观）、失败率高、或用户需要看到真实确认的场景。

**Q9：server state 为什么不放进 Redux store？**
期望答案：server state 的真相源在后端，前端持有的只是缓存副本，需要过期/去重/失效/重试/竞态五件事，reducer 单向流没有这些语义；放进去等于手写缓存系统。正确分层：Redux 只管真正的客户端状态，数据走 RTK Query 或独立 server state 库。

**Q10：React 19 的 use() 会取代 TanStack Query 吗？**
期望答案：不会，定位不同。`use()` + Suspense 解决「数据到达前的渲染编排」，不提供缓存去重、失效、焦点刷新；RSC 场景服务端直接 await 数据、两者都不需要；客户端交互数据（轮询/失效/乐观更新）仍是 Query 的领地。组合姿势：RSC 直接取数，客户端用 Query + dehydrate/hydrate 桥接。

---

## 9. 参考资料

**官方文档**

- React · useSyncExternalStore：<https://react.dev/reference/react/useSyncExternalStore>（getSnapshot 缓存要求、防撕裂行为、getServerSnapshot 语义均出自此页）
- React · 你可能不需要 Redux / 状态管理：<https://react.dev/learn/scaling-up-with-reducer-and-context>
- React 19.3 发布公告（2026-09-09）：<https://react.dev/blog/2026/09/09/react-19-3>（Server Components 直接渲染 Context 出处）
- Redux 官方文档：<https://redux.js.org/introduction/why-rtk-is-redux-today>、迁移指南 <https://redux.js.org/usage/migrations/migrating-rtk-2>（v8/v9 的 useSyncExternalStore 迁移原文）
- React-Redux hooks API：<https://redux.js.org/react-redux/api/hooks>（useSelector 引用比较、独立订阅、dev 检查原文）
- Redux Toolkit：<https://redux-toolkit.js.org/>（createSlice / createAsyncThunk / RTK Query）
- Zustand：<https://zustand.docs.pmnd.rs/>（npm 实测 latest 5.1.0）
- Jotai：<https://jotai.org/>（npm 实测 latest 3.0.2，3.x ESM-only；2.20.3 为 2.x 末版）
- TanStack Query v5：<https://tanstack.com/query/latest>（npm 实测 latest 5.108.x）
- MobX：<https://mobx.js.org/>（7.x 主线，npm latest 7.1.8；6.x 为存量文档语义）
- Recoil 归档佐证：GitHub 仓库 facebookexperimental/Recoil（2025-01-01 起 read-only）；社区分叉 <https://www.npmjs.com/package/recoil-community>

**源码锚点**

- `redux/src/createStore.ts`（dispatch → reducer → notify 的最小实现）
- `redux/src/applyMiddleware.ts`（compose 包裹 dispatch 的洋葱链）
- `react-redux` v9：`useSelector` 基于 React 内置 `useSyncExternalStore`（官方迁移文档确认；v8 时代用 use-sync-external-store shim）
- `zustand/react.ts#useStore`（`useSyncExternalStore(api.subscribe, () => selector(api.getState()), () => selector(api.getInitialState()))`）
- `zustand/src/middleware.ts`（导出 redux / devtools / subscribeWithSelector / combine / persist）
- React reconciler：`packages/react-reconciler/src/ReactFiberHooks.js#mountSyncExternalStore / updateSyncExternalStore`（订阅挂载与快照一致性检查）

**兄弟专题**

- [React 常见面试题总结](summary.md) · [JSX 与虚拟 DOM](jsx-and-virtual-dom.md) · [Fiber 架构](fiber-architecture.md) · [Hooks 机制](hooks-mechanics.md) · [Effects 与生命周期](effects-and-lifecycle.md) · [性能优化](performance-optimization.md) · [事件系统与表单](event-system-and-forms.md) · [组件模式](component-patterns.md) · [React 19 与并发](react19-and-concurrency.md) · [SSR 与 Server Components](ssr-and-server-components.md)

---

## 附：一页速记

**分层与内置**
1. 状态四层：局部（useState）、URL（路由）、全局客户端（Context/Zustand/Redux/Jotai）、服务端（Query/SWR/RTK Query）；真相源决定方案。
2. 先提升/组合，再上库；「数据来自后端」一律不进 client state 库。
3. Context 是广播：value 引用一变全量消费者重渲染、无字段订阅——高频状态的错误工具；dispatch 单独 Context 是廉价优化。

**useSyncExternalStore**
4. 外部 store 官方订阅协议：`subscribe`（引用稳定）+ `getSnapshot`（未变必须同引用，否则无限循环报错）+ `getServerSnapshot`（SSR/hydration）。
5. 防撕裂：transition 提交前复查 getSnapshot，不一致则以 blocking 重渲染，保证全屏同版本。
6. Zustand/react-redux/Jotai 全建在它之上；手写最小 store = 闭包 state + Set 监听器 + selector 订阅。

**Redux**
7. 三原则：单一 store、state 只读、纯函数 reducer；createStore 核心 = dispatch 内 `currentState = reducer(currentState, action)` 后同步通知。
8. 中间件 = compose 包裹 dispatch 的洋葱链；thunk 简单直白（RTK 默认），saga 声明式可测但重，新项目少用。
9. react-redux：Context 只存 store 实例；useSelector 每次调用独立订阅、默认 `===` 引用比较；返回新对象必重渲染 → createSelector / shallowEqual。
10. RTK 2.x = createSlice（Immer 可变语法产出不可变）+ createAsyncThunk + configureStore；RTK Query 兼做 server state（tag 失效）。
11. 不可变的收益 = O(1) 变更检测 + 时间旅行；代价 = 新对象分配与深层展开，Immer 换取可读性。

**轻量派与 server state**
12. Zustand：模块级单例 hook 即 store、provider-free、selector 粒度订阅（Object.is）、新对象用 useShallow、persist/devtools 中间件、约 1KB。
13. Jotai：atom + 派生依赖图，自动最小化重渲染；**3.0 已于 2026 发布（ESM-only）**，2.x 仍是存量主流。
14. Recoil 2025-01-01 被 Meta 归档：新项目禁用，迁移 Jotai（同思想）或 Zustand。
15. MobX：可变 + 自动依赖追踪 vs Redux 不可变快照——隐式魔法换显式纪律；新项目份额萎缩。
16. Server state 五件事：过期、去重、失效、重试、竞态——是缓存语义不是状态管理；TanStack Query v5（queryKey 缓存 + 自动去重 + invalidate + 乐观更新）是默认答案。
17. React 19 `use()` + Suspense 管渲染编排不管缓存；RSC 服务端直接 await，客户端才需要 Query。

**选型一句话**
18. 2026 默认组合：TanStack Query（server）+ Zustand/Context（client）+ URL（导航筛选）；大团队强规范上 RTK；模块级 store 在 SSR 必须 per-request，否则跨请求泄漏。
19. URL 是第一等状态：会想分享或回退的界面状态进 URL，queryKey 跟着 URL 走，刷新分享语义不丢。

**一句话**
> 状态管理的选型题，本质是「真相源在哪、订阅粒度多细、缓存归谁管」三道判断题——分层答对，库只是把这三件事各自做到极致的成品。
