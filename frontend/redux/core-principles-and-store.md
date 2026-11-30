# Redux 核心三原则与 store 机制：createStore 源码与不可变更新

> 一句话概括：Redux 的一切行为都能从 `createStore` 的几十行源码推出来——单一数据源、state 只读、纯函数 reducer 三条原则不是教条，而是「引用比较变更检测 + action 日志回放」这套调试模型的前提；
> 本文按「三原则的动机与代价账 → createStore 源码走读 → combineReducers 分发模型 → 不可变更新与 Immer → enhancer 机制 → 时间旅行实现」讲清每个机制的结论、源码、边界与追问。

预计阅读时间：大约 75 分钟

所属主题：[Redux 常见面试题总结](summary.md)

本文以 **redux 核心包 5.0.1**（npm latest，官方定位为 legacy 包，推荐入口是 Redux Toolkit）为源码基线，源码锚点标注为 `文件#函数`。生态版本基线（2026-11 实测）：**@reduxjs/toolkit 2.16.0**（`configureStore` 内部仍直接调用 `createStore`）、react-redux 9.3.1、**Immer 11.x**（11.2.x 主线，v10.0 起移除 ES5 回退）、React 19.3。凡与旧版本（redux 4.x、Immer 9/10）行为有差异处，均单独注明「版本差异」。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.3、2.2、2.3、4.1、4.3、7 | 三原则各自换来什么、dispatch 数据流、不可变更新的意义 |
| 中级（1~3 年） | 2 全部、3 全部、4.4、5.1~5.3 | createStore 逐行走读、combineReducers 的 shape 检查、Immer 的 draft/finalize |
| 高级（3 年+） | 2.4、2.5、3.4、4.5、6 全部、7 | 监听器快照与守卫、引用比较的边界、Immer 泄漏排查、DevTools 的 lifted store |
| 选型/架构 | 1.2、2.7、4.2、5.3、6.3 | 三原则的代价账、RTK 与 legacy 的关系、不可变的收益/代价总账、什么会破坏时间旅行 |

目录：

1. 三原则的设计动机：每条原则换来什么、付出什么
2. createStore 源码走读（redux 5.0.1）
3. combineReducers：嵌套 reducer 分发模型
4. 不可变更新：从手写展开到 Immer
5. store enhancer：createStore 的第三参数
6. 时间旅行与 Redux DevTools
7. 高频追问集
8. 参考资料

---

## 1. 三原则的设计动机：每条原则换来什么、付出什么

### 1.1 三原则与代价账

**结论**：三条原则——**单一数据源、state 只读、纯函数 reducer**——是一条因果链：状态集中成一棵树，变更收敛成 action 流，变更逻辑写成纯函数，于是「整个应用的运行历史 = 一串可序列化的 action + 一个可重放的 reducer」。时间旅行、SSR 水合、撤销重做、审计，全部是这条因果链的下游产物。官方页面（现路径 `understanding/thinking-in-redux/three-principles`）的原文分别是「The global state of your application is stored in an object tree within a single store」「The only way to change the state is to emit an action」「you write pure reducers」。

| 原则 | 约束内容 | 换来什么 | 付出什么 |
| --- | --- | --- | --- |
| 单一数据源 | 全应用一棵 state 树、一个 store | 所有组件读同一份真相，调试只有一个检查点；SSR 只需序列化/水合一棵树；undo/redo 只需保存一个栈 | 中央化热点：所有订阅者共享同一条通知路径；大应用的状态划分纪律（slice 设计）成为前置成本 |
| state 只读 | 唯一变更途径是 `dispatch(action)` | 变更可枚举、可记录、可重放——DevTools、持久化、审计的地基；变更严格按序发生，无隐性竞态 | 多一层间接：改一个值也要 action + reducer 两段式（样板代码，RTK 用 `createSlice` 化解） |
| 纯函数 reducer | `(state, action) => newState`，同输入必同输出，不修改入参 | 可重放（回放必收敛到同一结果）、reducer 单测不需要 mock、可安全地被 DevTools 重复调用 | 表达力受限：不能发请求、写日志、取随机数、读 `Date.now()`——副作用必须外置 |

**机制**：三条原则里真正有源码锚点的是第一条和第三条——「单一 store」对应 `createStore` 的闭包结构（2.1），「纯 reducer」对应 `dispatch` 里 `currentState = currentReducer(currentState, action)` 这一行（2.2）。「state 只读」则没有运行时强制： Redux 核心并不阻止你 `store.getState().user.name = 'x'`，它靠的是下游生态的引用比较（`useSelector`、`React.memo`）会静默忽略未换引用的修改，以及 RTK 开发期的 immutableCheck 会报错（见 4.4 与 [RTK 深入专题](redux-toolkit-deep-dive.md)）。

**边界与代价**：三原则的代价是真实的。「所有变更走 action」意味着简单场景的代码量翻倍，这是「你可能不需要 Redux」讨论的由来；「reducer 必须纯」意味着所有 I/O 被赶到中间件，异步编排的学习成本由框架使用者承担（见 [中间件与副作用专题](middleware-and-side-effects.md)）。面试里加分答法不是背三原则，而是**能对每条说出「换来什么、付了什么」**。

### 1.2 action 为什么必须是可序列化的 plain object

**结论**：Redux 对 action 的运行时校验只有两条——必须是 plain object、`type` 必须是 string（v5 起严格）。但「可序列化」是一条超出运行时校验的**生态契约**：action 要被记录（DevTools）、存储（redux-persist）、跨端传输（SSR 水合、remote 调试），这三件事的共同前提是「`JSON.stringify(action)` 有意义」。

**机制**：三类依赖各自如何消费这个契约：

| 依赖方 | 消费方式 | 契约被破坏时的症状 |
| --- | --- | --- |
| 时间旅行（DevTools） | 把每个 action 存进 `actionsById` 字典，按序重放 reducer | 历史里出现函数/Symbol 后无法序列化传输，「导出/导入 state」损坏 |
| SSR 水合 | 服务端把最终 state（经 preloadedState）序列化后注入客户端 | state 里混着 Class 实例/Map/函数，`JSON.stringify` 后信息丢失，两端状态不一致 |
| 持久化（redux-persist） | 将 state 或 action 流写入 localStorage/AsyncStorage | 存进去的数据还原不回来，rehydrate 静默失败 |

**机制（源码级）**：`dispatch` 的前两道校验（`redux/src/createStore.ts#dispatch`）：

```ts
if (!isPlainObject(action)) {
  throw new Error(
    `Actions must be plain objects. Instead, the actual type was: '${kindOf(action)}'. ` +
      `You may need to add middleware to your store setup to handle dispatching other values...`
  )
}
if (typeof action.type === 'undefined') {
  throw new Error('Actions may not have an undefined "type" property. ...')
}
if (typeof action.type !== 'string') {
  throw new Error(
    `Action "type" property must be a string. Instead, the actual type was: '${kindOf(action.type)}'. ...`
  )
}
```

`isPlainObject` 的判定规则是「对象的原型等于它自己原型链的尽头（通常即 `Object.prototype`），或根本没有原型（`Object.create(null)` 创建）」——所以 **Class 实例即使字段长得一模一样也过不了关**。`type` 必须是 string 是 **v5 的新约束**：v4 允许 Symbol 与数字 type，v5 起直接抛错，理由与可序列化一致（Symbol 无法跨端序列化）。

**实践与追问**：开发期最常见两类触雷——`dispatch` 了函数（thunk 的形态，需要中间件才能通过，报错文案里也直接点名 redux-thunk）与 payload 里塞了非可序列化值。RTK 的 serializableCheck 中间件就是这条契约的自动化巡检：默认 `isPlain`（只放行 null/undefined/string/boolean/number/数组/普通对象）、检测 action 与 state 两条路径、超过 32ms 才提示（`warnAfter: 32`）、`ignoredActions` **默认是空数组**（连 redux-persist 的 `REGISTER`/`REHYDRATE` 都要自己配，网上流传的「默认忽略 persist action」是错的，本文已对照 RTK 2.16.0 源码核实）。需要 dispatch 函数与副作用的正确姿势见 [中间件与副作用专题](middleware-and-side-effects.md)。

### 1.3 副作用为什么不能进 reducer

**结论**：reducer 里不能有副作用，根因是**回放的一致性**：时间旅行和调试器会不止一次地调用 reducer，副作用一旦进了 reducer，回放就不再收敛——网络请求会重发、日志会重复、`Date.now()` 会让两次回放得到不同的 state。

**机制**：三条具体的失效路径：

1. **回放发散**：`nextState = reducer(state, action)` 的确定性被破坏后，`computedStates` 里缓存的每一步快照与重放结果可能不同，DevTools 的历史变成谎言；
2. **时序断裂**：dispatch 是同步函数（2.3），reducer 里的异步操作发起后无人等待——调用方拿到的 state 根本不含异步结果，且无法追踪；
3. **异常安全被连带破坏**：`dispatch` 用 try/finally 保证 reducer 抛错时 `isDispatching` 复位、`currentState` 不被赋值（赋值语句没执行到，state 保持旧值）。这个「失败即回滚」的安全性**建立在纯函数前提上**：reducer 一旦就地 mutate 入参再抛错，旧对象已被改脏，而引用还没换——订阅者以为没变化（引用相等），实际数据已经损坏。

```js
// ❌ reducer 里的三类典型副作用
function badReducer(state, action) {
  switch (action.type) {
    case 'save':
      api.save(state.form);                      // 网络请求：回放时重发
      return state;
    case 'tick':
      return { ...state, at: Date.now() };       // 非确定性：两次回放结果不同
    case 'log':
      console.log(action);                       // 重复输出：DevTools 回放一遍
      return state;
  }
}
```

**实践与追问**：副作用的正统归宿是中间件（thunk/saga/listener），RTK 时代则是 `createAsyncThunk` 与 `createListenerMiddleware`，机制对比与选型见 [中间件与副作用专题](middleware-and-side-effects.md)。追问「reducer 必须纯是靠什么保证的」——答案分两层：法律层是约定与 Code Review，技术层是 RTK 开发期两个中间件（immutableCheck 查就地修改、serializableCheck 查不可序列化值）把违规变成显式报错。

---

## 2. createStore 源码走读（redux 5.0.1）

### 2.1 一个 store = 几个闭包变量

**结论**：`createStore` 没有类、没有事件循环、没有队列——store 的全部状态就是闭包里的几个变量。「Store 是什么」的最短答案：**一个持有 `currentState` 和监听器集合的闭包，外加五个操作这两个变量的方法**。

```ts
// redux/src/createStore.ts#createStore（v5.0.1，节选）
let currentReducer = reducer          // 当前根 reducer（replaceReducer 可换）
let currentState = preloadedState     // 当前 state 树
let currentListeners: Map<number, ListenerCallback> | null = new Map()  // 生效中的监听器
let nextListeners = currentListeners  // dispatch 期间使用的快照
let listenerIdCounter = 0             // 监听器自增 id
let isDispatching = false             // reducer 执行中的互斥标记
```

**机制**：`isDispatching` 是全文件的核心不变量——`getState`、`subscribe`、`unsubscribe`、`dispatch` 四个方法都用它做守卫，保证 reducer 执行期间 store 处于「不可观察、不可修改订阅关系」的状态。`currentListeners` 与 `nextListeners` 的双份设计是为了让「dispatch 中途增删订阅者」不污染本轮遍历，机制见 2.4。

**边界与代价**：这套设计的隐含前提是**单线程同步执行**——JS 的事件循环保证 `isDispatching` 期间不会有别的任务插进来，所以一个布尔标记就够了互斥。这也是为什么 Redux 模型里「并发」只能靠外部序列化（把竞态变成两个有先后序的 action），而不像响应式库那样内部调度。

### 2.2 dispatch：四道校验 + 同步执行 + 同步通知

**结论**：`dispatch` 做的事按顺序是：校验 action 形状 → 检查重入 → **同步**执行 reducer 得到新 state → **同步**遍历所有监听器 → 返回原 action。没有任何异步、没有批处理、没有队列。

```ts
// redux/src/createStore.ts#dispatch（v5.0.1，节选）
function dispatch(action: A): A {
  if (!isPlainObject(action)) { throw new Error('Actions must be plain objects. ...') }
  if (typeof action.type === 'undefined') { throw new Error('Actions may not have an undefined "type" property. ...') }
  if (typeof action.type !== 'string') { throw new Error('Action "type" property must be a string. ...') }  // v5 新增
  if (isDispatching) {
    throw new Error('Reducers may not dispatch actions.')
  }
  try {
    isDispatching = true
    currentState = currentReducer(currentState, action)
  } finally {
    isDispatching = false
  }
  const listeners = (currentListeners = nextListeners)
  listeners.forEach((listener) => listener())
  return action
}
```

**机制**，四个值得指出的细节：

1. **reducer 的返回值不做校验**：`createStore` 本身不检查 reducer 是否返回了 `undefined`——那类 shape 检查在 `combineReducers` 里（3.3）。裸用自定义根 reducer 时，返回 `undefined` 不会立刻报错，要到下一次 `getState().xxx` 读出 undefined 才暴露；
2. **try/finally 只保护 `isDispatching` 复位**：reducer 抛错时，`currentState = ...` 赋值未执行，state 保持旧引用、监听器不被通知——调用方拿到异常，store 处于「这次 dispatch 从未发生」的一致状态（前提是 reducer 没有就地 mutate，见 1.3 的反例）；
3. **通知是同步 `forEach`**：监听器一个接一个同步执行，前面的监听器里再 dispatch 会立即递归进入新一轮「执行 reducer → 通知」，且 reducer 内部再 dispatch 会被 `isDispatching` 拦下（'Reducers may not dispatch actions.'）；
4. **返回原 action**：`return action` 让 dispatch 可以在表达式里串联，也方便中间件原样透传。

```mermaid
flowchart TB
    A["UI 事件 / 异步回调"] -->|"dispatch(action)"| M["enhancer 层<br/>applyMiddleware 中间件链"]
    M -->|"next(action) 逐层内传"| D["原始 store.dispatch"]
    D --> V{"四道校验<br/>plain object / type 存在 / type 是 string / 非重入"}
    V -->|"不通过"| X["throw Error"]
    V -->|"通过"| R["isDispatching = true<br/>currentState = currentReducer(currentState, action)"]
    R --> C["根 reducer 内部<br/>combineReducers 把同一 action 广播给每个 slice"]
    C --> N["isDispatching = false<br/>同步遍历 listeners"]
    N --> S["订阅者执行<br/>react-redux：重算 selector + 引用比较 → 决定重渲染"]
    S -.->|"getState() 此时已是新值"| N
```

**边界与代价**：校验只在 dispatch 入口做，`Object.assign` 直接改 state、绕过 dispatch 的任何路径都不设防——「state 只读」在运行时是君子协定加下游生态的引用比较兜底。另外，同步通知意味着**一个监听器抛错会中断后面所有监听器**（`forEach` 无捕获），react-redux 的订阅回调 stability 就是靠库内部自行 try/catch 与防撕裂机制消化（见 [react-redux 绑定专题](react-redux-binding.md)）。

### 2.3 dispatch 与通知的时序：reducer 跑完才通知

**结论**：通知严格发生在 reducer 执行完毕之后，且 `getState` 在 reducer 执行期间被禁止调用。因此**订阅回调里 `getState()` 拿到的一定是新值**——这是整个「变更后视图更新」链条上最常被追问的时序保证。

**机制**（依据 2.2 的源码顺序）：

```text
dispatch(action)
  ├─ 校验通过，isDispatching = true
  ├─ currentState = currentReducer(currentState, action)   ← state 已替换为新引用
  ├─ isDispatching = false
  ├─ currentListeners = nextListeners（快照转正）
  └─ listeners.forEach(l => l())                           ← 通知开始，此时 getState() === 新 state
```

`getState` 在 reducer 执行期间直接抛错，报错原文是：'You may not call store.getState() while the reducer is executing. The reducer has already received the state as an argument. Pass it down from the top reducer instead of reading it from the store.'——设计意图写在文案里：reducer 想要全树状态，应该由根 reducer 作参数传下去，而不是中途回读 store。

**实践与追问**：react-redux 的 `useSelector` 订阅回调正是在这个时机重算 selector 并做引用比较——「reducer 跑完 → state 换新引用 → 通知 → selector 重算 → 决定重渲染」是一条完全同步的链。追问「为什么不在 reducer 执行完每个 slice 时就通知」——因为通知一次的成本（触发所有订阅者重算 selector）远高于遍历成本，通知粒度是「一次 dispatch 一次」，细粒度交给订阅端的 selector 比较。

### 2.4 subscribe 与监听器快照：dispatch 期间禁止增删订阅者

**结论**：监听器集合用「双份 + 快照转正」管理：订阅/退订操作写在 `nextListeners` 上（必要时先浅拷贝），dispatch 通知时把 `nextListeners` 转正为 `currentListeners` 再遍历。**reducer 执行期间调用 subscribe/unsubscribe 会直接抛错**，这是显式守卫；而「通知过程中」的增删则靠快照机制保证不影响本轮遍历。

```ts
// redux/src/createStore.ts#ensureCanMutateNextListeners（v5.0.1，原文）
function ensureCanMutateNextListeners() {
  if (nextListeners === currentListeners) {
    nextListeners = new Map()
    currentListeners.forEach((listener, key) => {
      nextListeners.set(key, listener)
    })
  }
}
```

```ts
// redux/src/createStore.ts#subscribe（v5.0.1，节选）
function subscribe(listener: ListenerCallback) {
  if (typeof listener !== 'function') { throw new Error(`Expected the listener to be a function. ...`) }
  if (isDispatching) {
    throw new Error(
      'You may not call store.subscribe() while the reducer is executing. ...'
    )
  }
  let isSubscribed = true
  ensureCanMutateNextListeners()
  const listenerId = listenerIdCounter++
  nextListeners.set(listenerId, listener)

  return function unsubscribe() {
    if (!isSubscribed) return
    if (isDispatching) {
      throw new Error('You may not unsubscribe from a store listener while the reducer is executing. ...')
    }
    isSubscribed = false
    ensureCanMutateNextListeners()
    nextListeners.delete(listenerId)
    currentListeners = null           // 刻意置空：让 dispatch 里的快照转正语句重新赋值
  }
}
```

**机制**：两层防线各管一段——

| 时机 | 防线 | 行为 |
| --- | --- | --- |
| reducer 执行中（`isDispatching === true`） | 显式守卫 | subscribe/unsubscribe/getState/dispatch 全部抛错 |
| 通知过程中（监听器回调里增删订阅） | 快照机制 | `ensureCanMutateNextListeners` 已在遍历前把集合复制过一轮，本轮 `forEach` 走的是转正后的 `currentListeners`，新订阅进 `nextListeners`，**本轮不生效、下轮生效** |

`unsubscribe` 里 `currentListeners = null` 是个精妙的闭环：置空后下次 dispatch 的 `const listeners = (currentListeners = nextListeners)` 会把引用重新对齐，同时避免「已退订的监听器仍挂在 currentListeners 上」的悬挂。

**版本差异**：v4 时代监听器是数组（`nextListeners = currentListeners.slice()` 做快照，退订用 `indexOf` + `splice`，删除 O(n)）；**v5.0 起改为 `Map<number, listener>` + 自增 id**，退订 O(1)。快照语义不变。

**实践与追问**：这个设计的直接应用是 react-redux——组件挂载/卸载即订阅/退订，React 渲染又常由 dispatch 通知触发，两者天然交错，快照机制保证交错时不错乱。追问「监听器回调里 dispatch 会不会死循环」——会，只要 reducer 又换了引用就会递归通知下去；这是「监听器里派生状态」反模式的运行时形态，正确解法是派生逻辑放进 selector（见 [性能与规范化专题](performance-and-normalization.md)）。

### 2.5 getState / replaceReducer / $$observable

**结论**：store 对象上共五个成员：`dispatch`、`subscribe`、`getState`、`replaceReducer`、`[$$observable]`。`getState` 返回当前引用（非拷贝）；`replaceReducer` 换 reducer 后**分发 `ActionTypes.REPLACE`**（不是 INIT）让新 reducer 接住旧 state；`$$observable` 是 TC39 Observable 提案的互操作协议。

**getState**（源码要点已在 2.3 给出）：除了 `isDispatching` 守卫外无任何逻辑，`return currentState as S`——**返回的是当前引用**。这是 §7 追问六的答案锚点。

**replaceReducer**：

```ts
// redux/src/createStore.ts#replaceReducer（v5.0.1，节选）
function replaceReducer(nextReducer: Reducer<S, A>): void {
  if (typeof nextReducer !== 'function') { throw new Error(`Expected the nextReducer to be a function. ...`) }
  currentReducer = nextReducer
  // Any reducers that existed in both the new and old rootReducer
  // will receive the previous state. This effectively populates
  // the new state tree with any relevant data from the old one.
  dispatch({ type: ActionTypes.REPLACE } as A)
}
```

`ActionTypes` 的三个成员都带随机后缀（形如 `@@redux/INIT<random>`），目的有二：防止用户 action 与内部 action 撞 type；配合 `combineReducers` 的 `PROBE_UNKNOWN_ACTION()` 探测，防止 reducer 对 `redux/*` 命名空间做特殊处理（探测时如果 reducer 对随机 type 返回 undefined 会抛错，文案明确写了 'Don't try to handle INIT or other actions in "redux/*" namespace'）。

**$$observable**：`store[$$observable]()` 返回一个最小 Observable——`subscribe(observer)` 要求 observer 是非 null 对象，**订阅时立即同步推一次当前 state**（`observer.next(getState())`），之后每次 dispatch 推新值；只使用 `next`，不使用 `error/complete`。这个协议的存在让 Redux store 能无缝接入 RxJS 生态（`from(store)`），也是 redux-observable 中间件的接入点。

**replaceReducer 的现实用途**：代码分割时异步加载 slice 后替换根 reducer（RTK 的 `combineSlices().inject()` 类方案底层就是它）、热更新（HMR 时换 reducer 保留 state）。日常业务代码几乎不碰它，但面试里「 Redux 如何做代码分割级别的状态注入」的标准答案就是 replaceReducer + REPLACE action。

### 2.6 createStore 内部 API 契约表

| API | 输入契约 | 行为 | `isDispatching` 期间的守卫 | 返回 |
| --- | --- | --- | --- | --- |
| `dispatch(action)` | plain object + string type；重入禁止 | 同步执行 reducer → 同步遍历监听器 | 'Reducers may not dispatch actions.' | 原 action |
| `subscribe(listener)` | 函数 | 写入 `nextListeners`（先快照），返回退订函数 | subscribe 与 unsubscribe 各自抛错 | `unsubscribe` |
| `getState()` | 无 | `isDispatching` 时抛错，否则返回当前引用 | 抛错（文案见 2.3） | `currentState` 引用 |
| `replaceReducer(nextReducer)` | 函数 | 换 reducer 并分发 `REPLACE` | —（内部经 dispatch，间接受守卫） | void |
| `[$$observable]()` | observer 对象 | 订阅即推当前值，之后每次 dispatch 推新值 | —（经 subscribe，间接受守卫） | 最小 Observable |

**边界与代价**：这些契约里最脆的一环是「返回当前引用」——它把正确性责任转给了下游（下游必须把引用当快照、不得修改），换取了 O(1) 的读取与比较成本。 Redux 团队的选择是宁可转嫁纪律也不在读取路径上做防御性拷贝，这与 4.1 的不可变收益账是同一笔账。

### 2.7 RTK configureStore 与 legacy createStore 的关系

**结论**：RTK 的 `configureStore` 不是替代实现，而是 **createStore 的一层装配**——内部仍然调用 `createStore(rootReducer, preloadedState, composedEnhancer)`，只是把「归一化 reducer、默认中间件、DevTools、开发期检查」四件事自动化了。 Redux 5.x 之所以还保留 `createStore` 导出，主要是为 RTK 与存量代码服务：它的 JSDoc 带 `@deprecated` 标记（建议改用 configureStore），同时提供无弃用标记的别名 `legacy_createStore`。

**机制**（对照 RTK 2.16.0 源码 `packages/toolkit/src/configureStore.ts`）：

```text
configureStore({ reducer, middleware?, preloadedState?, enhancers?, devTools? = true })
  ├─ reducer 是函数 → 直接用；是普通对象 → combineReducers 包一层
  ├─ middleware 未传 → getDefaultMiddleware()
  │    dev 顺序：[actionCreatorInvariant, immutableStateInvariant, thunk, serializableStateInvariant]
  │    prod 顺序：[thunk]（三个检查中间件只在开发环境装配）
  ├─ enhancers 未传 → getDefaultEnhancers(middlewareEnhancer)
  ├─ composedEnhancer = finalCompose(...storeEnhancers)   ← devTools 开启时 finalCompose 是
  │                                                        composeWithDevTools({ trace: dev })，
  │                                                        即 DevTools enhancer 参与 compose
  └─ return createStore(rootReducer, preloadedState, composedEnhancer)   ← 最终仍落回 redux 核心
```

三个已核实的关键事实：RTK 2.16.0 的 `packages/toolkit/src/reduxImports.ts` **原样重导出** redux 的 `createStore`（未走 `legacy_createStore` 别名）；默认中间件里 **thunk 在生产环境同样存在**，其余三个检查仅在开发环境装配（immutableCheck 还有构建期剔除标记）；serializableCheck 的默认项见 1.2。RTK 在其上的完整封装（createSlice/immer/autoFreeze 细节）见 [RTK 深入专题](redux-toolkit-deep-dive.md)，从 redux 4 到 RTK 2 的生态演进背景见 [生态演进与选型专题](ecosystem-evolution-and-selection.md)。

**实践与追问**：面试问「configureStore 和 createStore 什么关系」，一句话答「enhancer 装配层的关系，不是平行实现」；追问「为什么 legacy createStore 被标弃用却仍在维护」——弃用的是**裸用的推荐性**（缺默认检查、样板多），不是实现本身，RTK 的每一次 dispatch 依然跑在 2.2 那段源码上。

---

## 3. combineReducers：嵌套 reducer 分发模型

### 3.1 每个 slice reducer 收到同一个 action

**结论**：`combineReducers` 生成的根 reducer 对每次 dispatch 做的事是：**遍历所有 slice，把同一个 action、各自子树的旧 state 分别传给每个 slice reducer**，再按 slice 组装新树。不存在「路由到对应 slice」——广播是模型的本意，每个 reducer 都有完整机会响应每个 action。

```ts
// redux/src/combineReducers.ts#combination（v5.0.1，节选）
let hasChanged = false
const nextState = {}
for (let i = 0; i < finalReducerKeys.length; i++) {
  const key = finalReducerKeys[i]
  const reducer = finalReducers[key]
  const previousStateForKey = state[key]
  const nextStateForKey = reducer(previousStateForKey, action)   // 同一个 action 发给每个 slice
  if (typeof nextStateForKey === 'undefined') {
    throw new Error(
      `When called with an action of type "${String(action?.type)}", ` +
        `the slice reducer for key "${key}" returned undefined. ...`
    )
  }
  nextState[key] = nextStateForKey
  hasChanged = hasChanged || nextStateForKey !== previousStateForKey
}
hasChanged = hasChanged || finalReducerKeys.length !== Object.keys(state).length
return hasChanged ? nextState : state
```

### 3.2 hasChanged：引用比较决定是否换根引用

**结论**：即使所有 slice 都原样返回旧引用（即本次 action 谁都不关心），`combination` 也已经构建了新的 `nextState` 对象——但它会**丢弃这个新对象、返回原始 `state` 引用**。这一行 `return hasChanged ? nextState : state` 是整棵树引用稳定性的总开关：树根引用不变，下游 selector 全部短路。

**机制**：`hasChanged` 的判定是「任一 slice 的引用变了 **或** 旧 state 的 key 数量与 reducer 数量不一致」。第二个条件是防御：输入 state 里混入了多余的 key（如 REPLACE/水合后残留）时，即使每个 slice 都没变也要换新树把多余 key 甩掉。

**边界与代价**：反过来，**只要有一个 slice 返回了新引用，整棵树的根就是新引用**——所有订阅其他 slice 的组件仍会被通知（react-redux 靠 selector 重算 + 引用比较把无关组件筛掉）。这就是「combineReducers 不做任何子树级优化」的含义：剪枝发生在订阅端而不是分发端。

### 3.3 dev 期 shape 检查与生产环境的差异

**结论**：`combineReducers` 的检查分两类，环境差异是高频追问点——**shape 断言（INIT 探测 + undefined 返回值抛错）在任何环境都生效；unexpected keys 警告只在开发环境存在**。

| 检查 | 函数 | 环境 | 内容 |
| --- | --- | --- | --- |
| slice 初始值必须是 defined | `assertReducerShape` | **全部环境** | 创建时用 INIT 与随机 PROBE action 各调一次 slice reducer，返回 undefined 即抛错 |
| 运行时 slice 返回 undefined | `combination` 内联检查 | **全部环境** | 'the slice reducer for key "x" returned undefined... To ignore an action, you must explicitly return the previous state.' |
| reducer 表里混入 undefined 值 | `warning` | 仅 dev | 'No reducer provided for key "x"'；非函数值在任何环境被**静默过滤** |
| state 中多余的 key | `getUnexpectedStateShapeWarningMessage` | 仅 dev | `Unexpected key "x" found in previous state received by the reducer. ... Unexpected keys will be ignored.`（警告不阻断，多余 key 被忽略） |
| state 不是纯对象 | 同上 | 仅 dev | 'The previous state received by the reducer has unexpected type of ...' |

**机制**：shape 断言的错误在创建期被捕获暂存（`shapeAssertionError`），延迟到第一次调用 `combination` 时才抛——这让 `combineReducers(...)` 的调用本身永不抛错，错误统一在 dispatch 路径上暴露。unexpected keys 检查带 `unexpectedKeyCache` 去重（每个 key 只警告一次）；对 `REPLACE` action 不警告（replaceReducer 换树时残留 key 是预期行为），但 key 已被记入缓存。

**实践与追问**：最常见的实际踩坑是「slice reducer 忘了处理未知 action 的默认分支」——开发期能被 `assertReducerShape` 逮住（INIT 就返回 undefined），但**只对 INIT 分支返回了值、对其他 action 走了隐式 undefined** 的情况要到运行期才炸，且生产环境照样炸。

### 3.4 成本账：为什么嵌套 dispatch 是 O(slice 数)

**结论**：每次 dispatch 的 reducer 执行成本是「根 reducer 每一层遍历该层全部 slice」——深度为 d、每层 n 个 slice 的树是 O(Σnᵢ) 次函数调用，扁平单层就是 O(顶层 slice 数)。**这与 action 是否相关无关**：不相关的 reducer 也被调用，靠「返回原引用」把成本收敛在函数调用层面，不产生对象分配。

**机制**：这正是 3.1 广播模型的直接推论。把它与订阅端对比，才看得清 Redux 的性能模型分工：

| 层 | 成本 | 优化责任 |
| --- | --- | --- |
| 分发端（reducer 遍历） | O(slice 数)，纯函数调用，无分配 | combineReducers 不做子树路由；slice 划分是人工的剪枝 |
| 通知端（listeners） | O(订阅者数) 的同步回调 | react-redux 每个 useSelector 独立订阅 |
| 重渲染端（selector 比较） | O(订阅组件数) 的引用比较 | selector 粒度 + Reselect 记忆化（见 [性能与规范化专题](performance-and-normalization.md)） |

**实践与追问**：因此「性能不好是不是 combineReducers 该背」通常是答错了对象——分发端的遍历成本在正常规模的 slice 数下可忽略，真正的瓶颈几乎总在重渲染端。追问「为什么不做按 action type 的路由索引」——会破坏「任何 reducer 有权响应任何 action」的开放语义（比如 DevTools 的 REPLACE/INIT、权限类全局 action 天然是跨 slice 的）， Redux 把这个自由留给了 reducer 作者，代价是广播成本。

---

## 4. 不可变更新：从手写展开到 Immer

### 4.1 为什么必须不可变：O(1) 比较、结构共享、时间旅行

**结论**：Redux 强制不可变更新的全部理由可以压成一句：**让「变没变」的判断退化为一次 `===`**。这个 O(1) 判断是下游一切机制的燃料——`useSelector` 的引用比较、`React.memo`、Reselect 的记忆化、combineReducers 的 `hasChanged`、DevTools 的快照缓存，全部建立在「state 未变则引用不变」这条契约上（React 侧的订阅模型见 [React 状态管理专题](../react/state-management.md) 第 3 章）。

**机制**：不可变 + 结构共享（structural sharing）的组合，让「深层更新」的成本模型变得可控：更新路径上的节点被浅拷贝（每层 O(1)），路径之外的子树**保持原引用原内存**——一次 O(路径长度) 的操作产出一棵与旧树共享绝大部分节点的新树，旧树同时完整保留。

| 收益 | 依赖它的机制 | 说明 |
| --- | --- | --- |
| 变更检测 O(1) | `useSelector` / `React.memo` / Reselect / `hasChanged` | 引用相等即可跳过，无须深比较 |
| 时间旅行 | DevTools `computedStates` 快照缓存 | 每步 state 是不可变值，可无限期缓存与重放（第 6 章） |
| 历史可保留 | undo/redo、崩溃回放、审计 | 旧树永不被改，任何历史时刻的快照都完好 |
| 并发安全 | 订阅回调读到的旧引用不被后续 dispatch 污染 | 快照语义成立的前提 |

### 4.2 收益/代价账

| 收益（谁在消费） | 代价 | 现代化解法 |
| --- | --- | --- |
| O(1) 变更检测（selector/memo/记忆化） | 每次更新分配新对象，高频大树的 GC 压力真实存在 | 结构共享把分配压缩到更新路径；高频场景（鼠标轨迹/动画值）绕过 store |
| 时间旅行（DevTools/审计） | 历史存储的内存开销 | `maxAge` 限制历史长度，DevTools 的 auto-commit（6.2） |
| 深层更新的成本可控（结构共享） | 手写展开在深层嵌套下可读性崩坏（4.3） | Immer 的 Proxy draft（4.4） |
| 变更可追溯（action 日志） | action + reducer 两段式样板 | RTK `createSlice` 自动生成 |

**边界**：不可变更新不承诺「更快」，它承诺的是**「变没变」可判断**。纯读场景（state 长期不变）不可变没有成本也没有收益；高频写场景的代价要靠结构共享对冲——这就是为什么 MobX 的可变对象路线在特定场景依然成立，两派的完整对比见 [React 状态管理专题](../react/state-management.md) 5.4 节。

### 4.3 手写展开在深层嵌套下的崩坏

**结论**：不可变更新的方法论本身不难（「改哪个对象，就浅拷贝它的整条祖先链」），难的是深层嵌套下手写展开的正确性与可读性——这是 reducer bug 的第一高产地带。

```js
// 需求：把 state.a.b.items[2].done 置为 true
// ❌ 手写展开：四层祖先链，每层都要写对
function toggleItem(state, action) {
  const items = state.a.b.items.map((item, i) =>
    i === action.index ? { ...item, done: true } : item
  );
  return {
    ...state,
    a: {
      ...state.a,
      b: {
        ...state.a.b,
        items,
      },
    },
  };
}

// ✅ Immer：只写「变化的意图」
import { produce } from 'immer';
const toggleItem = produce((draft, action) => {
  draft.a.b.items[action.index].done = true;
});
```

**边界与代价**：手写展开的崩坏有三种形态——写漏一层（改了副本忘了挂回父级，静默不生效）、误改原对象（某层忘了展开，直接 mutate 了旧树，引用比较失效）、可读性崩塌（业务意图淹没在展开语法里）。三种形态的公共解都是规范化状态形状：**把嵌套压平成 normalized 结构**（id 索引 + 实体表），更新路径从 O(深度) 变成 O(1)，完整方案见 [性能与规范化专题](performance-and-normalization.md)。

### 4.4 Immer 原理：Proxy draft 按需代理，finalize 产出新树

**结论**：Immer 的全部魔法是两个词：**draft（草稿）** 与 **finalize（定稿）**。`produce(baseState, recipe)` 把 baseState 包成 Proxy 交给 recipe「随便改」，recipe 返回后 Immer 只对**真正被写过的节点**自下而上做浅拷贝，拼出一棵新树返回——未改动的子树保持原引用（结构共享），整棵树依然是不可变的。

```mermaid
flowchart TB
    A["produce(baseState, recipe)"] --> B["把 baseState 包成 Proxy draft<br/>按需代理：读到哪里才代理到哪里"]
    B --> C["执行 recipe(draft)<br/>写法可变：draft.a.b.c = 1"]
    C --> D{recipe 是否有写操作？}
    D -->|"零写操作"| E["直接返回原 baseState<br/>引用不变 → 下游比较全部短路"]
    D -->|"有写操作"| F["finalize：沿被写的节点自下而上浅拷贝<br/>父节点换新引用，子树按需重建"]
    F --> G["未被写到的子树保持原引用<br/>= structural sharing"]
    F --> H["autoFreeze（默认开启）冻结新树<br/>dev 模式检测 draft 泄漏"]
    G --> I["返回不可变的新树"]
    H --> I
    E --> I
```

**机制**，四个要点：

1. **按需代理**：Proxy 的 get 陷阱在属性被读取时才为子对象创建 draft——reducer 只碰 `draft.a.b` 时，`state.x.y.z` 这棵子树连 Proxy 都不会生成。这让「大树上小改动」的运行时成本正比于触碰面而非树大小；
2. **零修改快速路径**：recipe 什么都没写时，produce 返回**原 baseState**——引用完全不变。这保证了「不关心该 action 的 reducer 原样返回 state」在 RTK 下天然零成本（对应 3.2 的 `hasChanged` 短路）；
3. **finalize 只重建被污染的路径**：写操作被记录后，Immer 从最深的被改节点起逐层浅拷贝并回挂父节点，未污染子树直接复用旧引用——这就是结构共享的来源；
4. **autoFreeze**：产出后默认冻结新树（开发期让「顺手 mutate」在严格模式下立刻抛错，而不是静默不生效）。Immer 11.2.14（2026-11-29）进一步优化了冻结实现——冻结改为在 finalize 时对每个被改节点的副本进行、只遍历真正新增的值，官方给出的量级是「在已冻结的 1 万元素数组上切换单项，从约 1ms 降到 11µs」。

**边界与代价**：Proxy 层不是免费的——每次更新多一层代理与记录开销，写法与结果的「心智换算」（写的是可变，拿到的是不可变）是团队必须建立的一致认知；对超高频更新（每帧多次），Immer 的开销可测量，官方数据是关闭 autoFreeze 后多数场景再快 1.1~1.5x。裸用 Immer 需要启用 Map/Set 插件，RTK 已在内部处理好插件启用与冻结细节，无需手动配置。

### 4.5 「看似可变实则不可变」的边界

**结论**：Immer 的便利性有三条硬边界，全部源于「draft 是一个有时效的代理」——**违反任何一条，轻则静默不生效，重则抛错**。

| 边界 | 反例 | 后果与机制 |
| --- | --- | --- |
| 在 draft 外持有引用 | 把 draft 的子对象存进模块变量/另一个 store，produce 结束后再用 | draft 在 finalize 后被撤销（revoke），后续访问抛 `Cannot perform 'get' on a proxy that has been revoked`；即使不抛，读到的也是草稿中间态 |
| 异步回调里继续改 draft | recipe 是 async 函数，`await` 之后写 draft | recipe 契约是同步执行（Immer 文档签名即 `(draft) => void`）；跨 await 持有 draft 时定稿早已发生，写入失效。Immer v10 起明确移除了 Promise 形式的 reducer 支持（理由原文：'Conceptually it is an anti pattern to hold on to drafts over time'），需要长生命周期草稿用 `createDraft`/`finishDraft` 显式管理 |
| mutate 与 return 混用 | `draft.userCount += 1; return { users: [...] }` | 官方规则（Immer return 页原文）：'It is also allowed to return arbitrarily other data from the producer function. **But only if you didn't modify the draft.**' 混用被明确标记为 NOT OK——返回值生效、就地修改被丢弃，结果与写代码的直觉相反，属不可依赖行为 |
| 对 draft 参数整体重新赋值 | `draft = { users: [...] }` | 只是对函数参数重新绑定，原 draft 与结果都毫无变化——官方同样标注 NOT OK |

**实践与追问**：RTK 语境下这三条边界对应三句团队规范：reducer 里不要把 state 片段存到组件外；reducer 保持同步、异步编排交给 thunk/listener middleware；一个 reducer 要么全程 mutate 要么 return 新值。追问「为什么 Immer 能检测到泄漏」——Proxy 的写陷阱记录了「哪些值被取出过」，finalize 阶段发现未定稿的 draft 流出即报错；RTK 开发期的 immutableStateInvariantMiddleware 则从另一端兜底：对每次 dispatch 前后的 state 做「不可变性断言」，直接在 reducer 外部捕获 mutate 违规。

**版本差异**（对照 Immer 官方 release notes）：**v10.0**（2023-04）移除 ES5 回退（`enableES5` 删除，仅支持带 Proxy 的现代浏览器）、`enableAllPlugins` 拆分为 `enableMapSet()`/`enablePatches()`、取消默认导出（`import { produce }`）、getter/setter 默认不代理（需要时 `useStrictShallowCopy(true)`），整体性能提升约 33%、包体 16→11.5KB（未 gzip）；**v11.x**（当前 11.2.x 主线）重写了 finalize 遍历，冻结优化自 **11.2.14** 起（见 4.4 数据），11.0 起迭代默认改为 loose 模式——若把 draft 挂在 symbol 或不可枚举 key 下，需显式 `setUseStrictIteration(true)` 才会被 finalize。

---

## 5. store enhancer：createStore 的第三参数

### 5.1 enhancer 签名与递归包装

**结论**：`createStore(reducer, preloadedState?, enhancer?)` 的第三参数是一个**函数式包装器**，签名为 `createStore => createStore`——它拿到原始的 createStore，返回一个（可能被完全改写行为的）新 createStore。enhancer 是 Redux 唯一的官方扩展点，中间件、DevTools、时间旅行全部经由它接入。

```ts
// redux/src/createStore.ts#createStore（v5.0.1，节选）
if (typeof preloadedState === 'function' && typeof enhancer === 'undefined') {
  enhancer = preloadedState        // 重载：createStore(reducer, enhancer) 二参形式
  preloadedState = undefined
}
if (typeof enhancer !== 'undefined') {
  if (typeof enhancer !== 'function') { throw new Error(`Expected the enhancer to be a function. ...`) }
  return enhancer(createStore)(reducer, preloadedState)   // 递归：把 createStore 交给 enhancer
}
```

**机制**：两个设计细节。其一，`enhancer(createStore)` 之后**递归传入原参数**——enhancer 内部通常先调 `createStore(reducer, preloadedState)` 造出「裸 store」，再在其上改写某几个方法（见 5.2）；理论上 enhancer 也可以完全不调原始 createStore、从零实现一个 store（DevTools 的 lifted store 正是这么干的，6.2）。其二，**第三参数只收一个 enhancer**：传两个会触发源码里的显式报错（'It looks like you are passing several store enhancers to createStore()...'），多个 enhancer 必须先 `compose(e1, e2)` 合成一个——这是刻意逼你显式声明合成顺序。

### 5.2 applyMiddleware：最常用的 enhancer

**结论**：`applyMiddleware` 是官方提供的 enhancer 实现，做的事精确而克制：先建裸 store，再用 `compose` 把中间件链包在 `dispatch` 上，最后返回「除 dispatch 外全部原样、仅 dispatch 被替换」的新 store。

```ts
// redux/src/applyMiddleware.ts（v5.0.1，节选，保留原文结构）
return (createStore) => (reducer, preloadedState) => {
  const store = createStore(reducer, preloadedState)

  let dispatch: Dispatch = () => {
    throw new Error(
      'Dispatching while constructing your middleware is not allowed. ' +
        'Other middleware would not be applied to this dispatch.'
    )
  }

  const middlewareAPI: MiddlewareAPI = {
    getState: store.getState,
    dispatch: (action, ...args) => dispatch(action, ...args),
  }
  const chain = middlewares.map((middleware) => middleware(middlewareAPI))
  dispatch = compose(...chain)(store.dispatch)

  return {
    ...store,
    dispatch,
  }
}
```

**机制**，三个关键点：

1. **middlewareAPI 的 dispatch 是惰性引用**：箭头函数 `(action, ...args) => dispatch(action, ...args)` 词法引用外层 `let dispatch` 而非快照——`compose(...chain)(store.dispatch)` 重新赋值之后，中间件在任何时刻调用 `api.dispatch` 都会命中**整条链的入口**（而不是原始 dispatch，也不是构造期的抛错占位）。这是「thunk 里再 dispatch 会再次经过完整中间件链」的机制保证；
2. **构造期 dispatch 是抛错占位**：中间件工厂函数（`middleware(middlewareAPI)` 执行阶段）里就调 dispatch 会命中占位——此时链还没组装完，其他中间件不可能被应用到这个 dispatch；
3. **compose 从右向左**：`applyMiddleware(a, b, c)` 的执行顺序是 `a → b → c → 原始 dispatch`，`a` 最先看到 action。洋葱结构：`a` 在 `next(action)` 之前与之后各有一次介入机会（logger 的前/后日志就是这么来的），完整洋葱链剖析见 [中间件与副作用专题](middleware-and-side-effects.md)。

### 5.3 enhancer 与 middleware 的两层关系

**结论**：两层扩展点的分工是「enhancer 改 store，middleware 改 dispatch」。middleware 恰好是「只增强 dispatch」这个最高频需求的特化封装，所以 applyMiddleware 成了最常用的 enhancer；但 enhancer 的能力上限是整个 store——DevTools 换掉 getState（6.2）、replaceReducer 类方案换 reducer，都只能靠 enhancer 实现。

| 维度 | enhancer | middleware |
| --- | --- | --- |
| 作用对象 | 整个 createStore（可改写/替换任意 store 成员） | 仅 dispatch |
| 签名 | `(createStore) => (reducer, preloadedState) => store` | `({ getState, dispatch }) => (next) => (action) => ...` |
| 数量限制 | createStore 第三参数只收一个，多个须 compose 合并（源码显式抛错） | applyMiddleware 可变参数，顺序即洋葱层次 |
| 典型实例 | applyMiddleware、Redux DevTools enhancer、composeWithDevTools | thunk、logger、saga、RTK 的三个开发期检查中间件 |
| 能力上限 | 替换 dispatch、subscribe、getState、replaceReducer 任意成员 | 决定 action 是否/何时/以何形态流向 next；异步后可再 dispatch 新 action |
| 失败模式 | enhancer 忘记调用原始 createStore → store 不完整 | middleware 忘调 `next(action)` → action 被吞，reducer 不执行 |

**机制**：RTK 的 `configureStore` 把两层关系拼成一条流水线（2.7 的装配图）：middleware 先经 `applyMiddleware` 变成 middlewareEnhancer，与 DevTools enhancer 一起被 `composeWithDevTools` 合成单个 `composedEnhancer`，最后作为第三参数传给 createStore。开发期还带两道防御：重复引用同一个中间件直接抛错；用户传了自定义 middleware 却没把 middlewareEnhancer 纳入最终 enhancers 列表时 `console.error` 提示。

**实践与追问**：追问「为什么 enhance 的是 createStore 而不是 store 实例」——包装 createStore 才能让「改造」发生在 store 创建之前， enhancer 返回的对象从出生起就是增强版，不存在「先创建再替换导致的订阅窗口」；这也让多个 enhancer 的 compose 天然成立（每个都收一个 createStore、还一个 createStore）。

---

## 6. 时间旅行与 Redux DevTools

### 6.1 实现基础：action 日志 + 不可变快照 + 纯 reducer 可回放

**结论**：时间旅行不是 DevTools 单独的发明，它是三原则的下游必然——**action 可序列化（1.2）→ 历史可存储；state 不可变（4.1）→ 快照可缓存；reducer 纯（1.3）→ 重放必收敛**。三个前提缺一，跳转就变成不可靠的猜测。

| 地基 | 来自哪条原则 | 在 DevTools 里的形态 |
| --- | --- | --- |
| action 日志 | state 只读、action 可序列化 | `actionsById` 字典 + `stagedActionIds` 有序列表 |
| 状态快照 | 不可变更新 | `computedStates` 数组，每步 state 可长期持有 |
| 重放确定性 | 纯 reducer | 任意子序列重放结果与历史一致 |

### 6.2 lifted store 机制与跳转

**结论**：DevTools 的 enhancer（redux-devtools-instrument 包的 `instrument`）把应用的 store **提升（lift）**为一个「以历史记录为 state」的 store——真实 store 里存的不再是业务 state，而是 `LiftedState`；应用侧的 `getState()` 只是按游标从历史里取出一个快照。

**机制**（源码锚点 `redux-devtools-instrument/src/instrument.ts`）：

```ts
// 提升后的 store：liftReducer 把每个 action（含监控指令）折叠进 LiftedState
const liftedStore = createStore(liftReducer(reducer))

// 应用看到的 getState：按游标取快照（unliftState）
function unliftState() {
  const { computedStates, currentStateIndex } = liftedStore.getState()
  return computedStates[currentStateIndex].state
}
```

`LiftedState` 的核心字段与跳转指令的处理（均为源码原文语义）：

| 字段/指令 | 含义 |
| --- | --- |
| `actionsById` | action id → 被记录的 action（含时间戳与可选调用栈）；id 0 固定为 `@@INIT` |
| `stagedActionIds` | 未提交历史的有序 id 列表，决定重放顺序 |
| `computedStates` | 与 stagedActionIds 一一对应的 state 快照缓存 |
| `currentStateIndex` | 游标；应用看到的 state 就是 `computedStates[currentStateIndex].state` |
| `committedState` | 基线：重放的起点（最近一次 COMMIT 固化的状态） |
| `JUMP_TO_STATE` / `JUMP_TO_ACTION` | **只移动游标**，`minInvalidatedStateIndex = Infinity` 表示零重算——跳转是 O(1) 指针移动，因为每一步快照早已缓存 |
| `COMMIT` | 把游标处状态固化为新基线，之前的历史压扁丢弃 |
| `ROLLBACK` | 丢弃暂存历史、游标归零，回到上一个提交点（不动 `committedState`） |
| `RESET` | 回到 store 创建时的初始状态 |
| `SWEEP` | 把被 skip 的 action 从历史中永久删除 |
| TOGGLE_ACTION / REORDER_ACTION | skip 或重排某个 action，从受影响下标起重放（`computedStates` 是派生缓存而非 append） |

**机制（增量重放）**：每次业务 dispatch 被包成 `PERFORM_ACTION` 记录，但**不立即计算**——只把 `minInvalidatedStateIndex` 标记到最新一步，`recomputeStates` 随后从失效点起重放、以 `committedState` 为基线补齐快照。常见路径（追加 action）退化为「只算最后一个」，skip/reorder 才触发中途重放；历史超长时按 `maxAge` 自动 COMMIT 压缩。

**实践与追问**：所以「跳转到历史 state」的完整答案是：**不是把 state 回滚，而是移动读取指针**——store 从未「变回」过去，只是 `getState()` 改读了历史里更早的快照。追问「为什么跳转不需要重新计算」——`computedStates` 把每步结果缓存成了不可变值，这正是 4.1 不可变收益表的直接兑现。

### 6.3 边界：什么会破坏时间旅行

**结论**：时间旅行的可靠性与三原则的遵守程度严格同构——reducer 不纯、action/state 不可序列化，都会让历史失真或损坏。

| 破坏源 | 症状 | 防线 |
| --- | --- | --- |
| reducer 含随机数/时间/外部变量 | 回放结果与缓存快照不一致，跳转「跳了个寂寞」 | Code Review + 单测；RTK 开发期 sanity check（`shouldHotReload`/sanity 检查同源） |
| action 塞函数/Symbol/Class 实例 | 历史「导出/导入」损坏（序列化失败） | serializableCheck 开发期报错（1.2） |
| state 混入 Map/Set/循环引用 | 持久化与远程调试（remote redux-devtools）失败 | 状态规范化（[性能与规范化专题](performance-and-normalization.md)） |
| 在监听器里 dispatch（监听器驱动新 action） | 历史以级联方式增长，跳转后视觉状态与预期错位 | 派生逻辑进 selector；跨 slice 编排进 listener middleware |

**边界与代价**：DevTools 历史本身有内存成本，`maxAge` 与 COMMIT 是官方给出的控制手段；生产构建中这套 enhancer 通过 `composeWithDevTools` 按环境接入（RTK 的 `devTools` 选项默认 true，开发环境默认开启 `trace` 捕获 action 调用栈）。与生态演进的关系（Redux DevTools 协议被 Zustand 等库复用）见 [生态演进与选型专题](ecosystem-evolution-and-selection.md)。

---

## 7. 高频追问集

**Q1：为什么 action 必须是 plain object？**
期望答案：plain object 且字段可序列化是时间旅行、SSR 水合、持久化三件事的共同前提——action 要被记录、存储、跨端传输。运行时校验（`isPlainObject` + string type）拦下 Class 实例与函数；dispatch 函数是 thunk 的形态，由中间件在 dispatch 之前消费掉，不会进入 reducer。v5 起连 Symbol type 都不再允许。

**Q2：dispatch 是同步还是异步？**
期望答案：dispatch 本身严格同步——校验、执行 reducer、遍历监听器在一个调用栈内完成，返回原 action。「Redux 的异步」指的是**异步流程里择机调用 dispatch**（thunk 里 await 后再 dispatch），每次 dispatch 调用本身没有批处理、没有队列。这与 React setState 的调度语义（入队 + 批处理）是两套模型，不要混答。

**Q3：reducer 里为什么不能有副作用？**
期望答案：根因是回放确定性——DevTools 会重复调用 reducer，副作用让回放发散（请求重发、日志重复、时间戳漂移）。连带的工程代价：dispatch 的「异常即回滚」安全性建立在纯函数前提上，mutate 入参的 reducer 抛错时引用未换、数据已脏；副作用无法被等待，调用方永远拿到不含异步结果的 state。副作用进中间件。

**Q4：subscribe 回调里 getState 拿到什么？**
期望答案：一定是新 state——`dispatch` 的源码顺序是先 `currentState = currentReducer(...)` 替换引用、再遍历 listeners，回调执行时替换已完成。同时 `getState` 在 reducer 执行期间被 `isDispatching` 守卫直接禁止（'You may not call store.getState() while the reducer is executing'），不存在「读到半新半旧」的窗口。

**Q5：能不能有多个 store？**
期望答案：技术上没有任何阻止——`createStore` 随便建几个都行。工程上不应该：单一数据源原则被打破后，跨 store 的变更协调要手写、DevTools/持久化/react-redux 的 Provider 体系默认单 store、两棵树无法保证一致的历史。合理的例外是物理隔离场景（微前端子应用、iframe、独立测试）；常规的「模块化状态拆分」需求由 combineReducers 的 slice 划分满足。

**Q6：为什么 getState 返回的是当前引用而非拷贝？**
期望答案：三个理由——拷贝是 O(n) 且每次读都分配，不可接受；下游全部机制（selector 比较、memo、记忆化）依赖「未变则同引用」，拷贝直接摧毁契约；时间旅行的快照缓存也要求「历史 state 是稳定值」。代价是把「不得修改返回值」的纪律转给使用者，RTK 用 autoFreeze + immutableCheck 把这条纪律变成开发期报错。

---

## 8. 参考资料

**官方文档**

- Redux · Three Principles（现路径 understanding/thinking-in-redux）：<https://redux.js.org/understanding/thinking-in-redux/three-principles>（三原则原文表述出处）
- Redux · Store API：<https://redux.js.org/api/store>（subscribe/getState 契约与报错文案出处）
- Redux · Why RTK is Redux Today：<https://redux.js.org/introduction/why-rtk-is-redux-today>（legacy createStore 定位）
- Redux Toolkit · configureStore：<https://redux-toolkit.js.org/api/configureStore>（默认 middleware/enhancers/devTools 行为）
- Immer · produce：<https://immerjs.github.io/immer/produce> 与 Returning new data：<https://immerjs.github.io/immer/return>（draft 契约与「only if you didn't modify the draft」原文）
- Immer Releases（v10.0.0 / v11.x）：<https://github.com/immerjs/immer/releases>（ES5 移除、冻结优化数据出处）
- Redux DevTools（instrument）：<https://github.com/reduxjs/redux-devtools>（lifted store 与跳转指令实现）

**源码锚点**（本文引用均对照以下 tag 实测）

- `redux/src/createStore.ts`（v5.0.1）#dispatch / #subscribe / #ensureCanMutateNextListeners / #getState / #replaceReducer / #observable：校验文案、isDispatching 守卫、监听器 Map 快照、REPLACE 分发、$$observable 协议
- `redux/src/combineReducers.ts`（v5.0.1）#combination / #assertReducerShape / #getUnexpectedStateShapeWarningMessage：广播模型、hasChanged、dev/prod 检查差异
- `redux/src/applyMiddleware.ts`（v5.0.1）：enhancer 双层柯里化、middlewareAPI 惰性 dispatch、compose 链
- `@reduxjs/toolkit`（v2.16.0）`packages/toolkit/src/configureStore.ts` / `getDefaultMiddleware.ts` / `serializableStateInvariantMiddleware.ts` / `reduxImports.ts`：createStore 调用、默认中间件顺序、isPlain 默认与 ignoredActions 默认空
- `immer`（v10.0.0 release / v11.2.x release）：ES5 移除、finalize/冻结优化
- `redux-devtools-instrument/src/instrument.ts`（main）：LiftedState 结构、JUMP_TO_STATE 游标移动、COMMIT/ROLLBACK/RESET/SWEEP 语义

**兄弟专题**

- [Redux 常见面试题总结](summary.md) · [中间件与副作用](middleware-and-side-effects.md) · [react-redux 绑定](react-redux-binding.md) · [Redux Toolkit 深入](redux-toolkit-deep-dive.md) · [性能与规范化](performance-and-normalization.md) · [生态演进与选型](ecosystem-evolution-and-selection.md)
- 相关联的 React 侧文档：[React 状态管理与选型](../react/state-management.md)（useSelector 引用比较与外部 store 订阅协议）· [React 常见面试题总结](../react/summary.md)

---

## 附：一页速记

**三原则层**
1. 单一数据源、state 只读、纯函数 reducer 是一条因果链：action 可序列化 → 历史可存储；state 不可变 → 快照可缓存；reducer 纯 → 重放必收敛。
2. 每条原则都有代价账：中央化热点、action 样板、副作用外置——面试要能说出「换来什么、付出什么」。
3. 「state 只读」运行时不设防，靠下游引用比较与 RTK 开发期检查兜底。

**createStore 层**
4. store = 闭包变量 + 五个方法；`isDispatching` 是核心不变量，getState/subscribe/unsubscribe/dispatch 四处守卫。
5. dispatch：plain object + string type（v5 新增）+ 禁重入 → 同步执行 reducer → 同步遍历监听器 → 返回原 action。
6. 时序保证：reducer 跑完才通知，回调里 getState 必是新值；reducer 抛错则本次 dispatch「从未发生」。
7. 监听器双份管理：写 nextListeners、通知时快照转正；v5 起用 Map + 自增 id（退订 O(1)）。
8. replaceReducer 分发 `@@redux/REPLACE`（带随机后缀）；$$observable 是 TC39 Observable 互操作，订阅即推当前值。
9. RTK configureStore = createStore 的装配层：仍调 createStore(rootReducer, preloadedState, composedEnhancer)；dev 默认中间件 [actionCreator 检查, immutable 检查, thunk, serializable 检查]，prod 仅 [thunk]。

**combineReducers 层**
10. 每个 slice reducer 都收到同一个 action（广播，非路由）；hasChanged 引用比较决定是否换根引用，全部未变则返回原 state。
11. shape 断言与 undefined 返回值抛错全环境生效；unexpected keys 警告仅 dev；分发成本 O(slice 数)，剪枝责任在订阅端 selector。

**不可变与 Immer 层**
12. 不可变的本质收益：「变没变」判断 O(1)，结构共享让深层更新 O(路径长度)，历史快照可缓存。
13. Immer：Proxy draft 按需代理 → recipe 随便写 → finalize 只拷贝被污染路径 → 未动子树共享引用；零写操作直接返回原引用。
14. 三条硬边界：draft 不外泄、不同步契约不许破坏（async 改 draft 无效）、mutate 与 return 不混用（官方 NOT OK）。
15. 版本线：Immer 10（2023-04）移除 ES5 与默认导出；11.2.14 起优化冻结（1ms→11µs 量级）。

**enhancer 与 DevTools 层**
16. enhancer 签名 `(createStore) => createStore`，第三参数只收一个（多个须 compose）；applyMiddleware 是「只改 dispatch」的特化 enhancer，middlewareAPI.dispatch 是惰性引用。
17. middleware 改 dispatch，enhancer 改整个 store——DevTools 换 getState 只能靠 enhancer。
18. 时间旅行 = 移动读取指针：lifted store 存历史，getState 取 `computedStates[currentStateIndex]`，JUMP 是 O(1) 游标移动；地基是 action 日志 + 不可变快照 + 纯 reducer。

**一句话**
> Redux 的每个「为什么」都能走回同一段源码：`currentState = currentReducer(currentState, action)` 之后才通知——纯函数保证这行可重放，不可变保证这行的结果可比较，可序列化保证这行的输入可存储；三者共同撑起了「整个应用的历史 = 一串 action」的调试模型，而代价是样板、纪律与 GC。
