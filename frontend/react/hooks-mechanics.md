# Hooks 原理：链表、闭包与状态更新

> 一句话概括：Hooks 不是魔法，而是「fiber 上的单向链表 + 调用时解析的 Dispatcher + 环形更新队列 + 微任务调度」这四件套——
> 看懂这套机制，「为什么 Hooks 不能写进条件语句」「setState 为什么不是异步」「旧闭包里的 state 从哪来」就有了同一个答案。

预计阅读时间：大约 55 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 React 19.3（2026-09-09 GA，最新稳定版）为基线，源码锚点用 `文件名#函数名` 标注，以 GitHub `facebook/react` 仓库 `packages/react-reconciler/src/` 与 `packages/react/src/` 为准。Hooks 由 React 16.8（2019-02）引入；React 18 的 automatic batching（createRoot 下生效）、React 19 的 `use()` 可条件调用等版本差异单独注明归属。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、3.1、3.4、4.1~4.2 | Hook 是什么、为什么不能写进 if、setState 之后的值、函数式更新 |
| 中级（1~3 年） | 全部，重点 1.2、2.2、3.2~3.3、5.1~5.3 | mount/update 双路径、环形队列、dispatch 闭包、各 Hook 的存储布局 |
| 高级（3 年+） | 2.3、3.5、4.3、7 全部 | 错序报错机制、eagerState 边界、快照语义、生产排查 |
| 资深/架构 | 5.4~5.6、6、8 | Compiler 对规则的依赖、useId/useEffectEvent、Hooks vs class 权衡 |

目录：

1. Hooks 的全景：无实例的函数组件如何拥有状态
2. 存储结构：fiber.memoizedState 上的 Hook 链表
3. useState / useReducer：queue、dispatch 与状态更新
4. setState 的「异步性」真相：调度、批处理与快照
5. 其他核心 Hooks 机制速览
6. Rules of Hooks 与工程保障
7. 高频追问集
8. 参考资料

---

## 1. Hooks 的全景：无实例的函数组件如何拥有状态

### 1.1 函数组件的困境与 Hooks 的答案

**结论**：函数组件没有实例，每次 render 都是从头到尾重新执行一遍函数体——它既没有地方放「上一次的状态」，也没法在两次执行之间记住任何东西。Hooks 的答案是把组件的全部记忆**挂在 fiber 节点上**（React 为每个组件维护的持久内部对象），再通过一组**按调用顺序**排列的函数调用，把这份记忆按位置「借」给函数体。

| 维度 | class 组件 | 函数组件 + Hooks |
| --- | --- | --- |
| 状态载体 | 实例字段 `this.state`（对象随实例长存） | `fiber.memoizedState` 上的 Hook 链表（第 2 章） |
| 执行模型 | 方法按事件触发，调用之间共享 `this` | 函数体每次 render 全量重新执行 |
| 「记住」的方式 | `this` 引用 + 字段 | 闭包（词法环境）+ fiber 上的链表 |
| 逻辑组织 | 生命周期方法里按「时机」切片 | 自定义 Hook 按「功能」切分（5.6） |

**追问：fiber 是什么？** 每个组件对应的内部工作节点。React 18/19 下每个 fiber 在内存中有两份——current 与 workInProgress（双缓冲），Hooks 状态就存在每份 fiber 的 `memoizedState` 字段上。fiber 架构全貌见 [Fiber 架构](fiber-architecture.md)。

### 1.2 Dispatcher：Hooks 是「调用时解析」的

**结论**：`import { useState } from 'react'` 拿到的函数只是壳——它调用 `resolveDispatcher()` 从共享内部对象 `ReactSharedInternals.H` 上取出**当前的 Dispatcher**（一张动态函数表），再转发到具体实现（`packages/react/src/ReactHooks.js#resolveDispatcher`）。同一个 `useState` 标识符，在组件的一生中会解析到不同的实现。

| Dispatcher | 何时生效 | 行为 |
| --- | --- | --- |
| `HooksDispatcherOnMount` | 首次挂载 | 每个 Hook 新建节点，尾插链表 |
| `HooksDispatcherOnUpdate` | 更新渲染 | 沿 current 链表逐位读取 |
| `HooksDispatcherOnRerender` | 同一轮 render 重入（中断恢复后的重渲染） | 处理「渲染还没提交就再次执行」的路径 |
| `ContextOnlyDispatcher` | render 之外 | 除 `readContext` 外全部抛错（"Invalid hook call"） |

**机制**：`renderWithHooks` 在调用组件函数**之前**设置 `ReactSharedInternals.H`，判定依据是 `current === null || current.memoizedState === null`（mount）否则 update（v19.3 源码已核实）；渲染收尾由 `finishRenderingHooks` 清理。**在 render 之外调用 Hook 时，H 上是 ContextOnlyDispatcher，直接抛错**——「只能在组件顶层调用 Hook」在运行时的形状不是语法限制，而是分发表被换掉了。

**边界与代价**：Dispatcher 是模块级共享对象，所以「 Invalid hook call」最经典的触发场景是**两份 React 拷贝**：组件文件 import 的 react 与打包进产物的 reconciler 不是同一份实例，取到的 H 上没有准备好的 Dispatcher。npm 依赖分叉、monorepo 多版本 react 是高频根因。

---

## 2. 存储结构：fiber.memoizedState 上的 Hook 链表

### 2.1 Hook 对象与单向链表

**结论**：函数组件用到的所有 Hook，按调用顺序存成一条**单向链表**，链表头放在 `fiber.memoizedState` 上。每个节点的字段（v19.3 ReactFiberHooks.js 的 Hook 类型，已核实）：

```js
type Hook = {
  memoizedState: any,       // 本 Hook 的「状态」，存什么因 Hook 而异（见下表）
  baseState: any,           // 本轮渲染处理 update 的基线值
  baseQueue: Update | null, // 被跳过、等待后续渲染的 update 队列
  queue: any,               // useState/useReducer 的更新队列（3.1）
  next: Hook | null,        // 下一个 Hook
};
```

```mermaid
flowchart LR
    subgraph CUR["current fiber（已提交的那份）"]
        C1["Hook #1<br/>useState"] --> C2["Hook #2<br/>useRef"] --> C3["Hook #3<br/>useEffect"]
    end
    subgraph WIP["workInProgress fiber（正在渲染）"]
        W1["Hook #1"] --> W2["Hook #2"] --> W3["Hook #3"]
    end
    C1 -.->|"updateWorkInProgressHook<br/>按位置逐一对齐"| W1
    C2 -.-> W2
    C3 -.-> W3
```

| Hook | `hook.memoizedState` 存的是什么 |
| --- | --- |
| useState / useReducer | 当前 state 值 |
| useRef | `{ current }` ref 对象（mount 创建一次，之后永远同一个） |
| useMemo | `[计算结果, deps]` 元组 |
| useCallback | `[回调, deps]` 元组 |
| useEffect / useLayoutEffect | effect 对象（create/destroy/deps），effect 之间再串成 `fiber.updateQueue.lastEffect` 环形链表（详见 [Effects 与生命周期](effects-and-lifecycle.md)） |
| useId | 生成的 id 字符串 |
| useContext | **不占节点**：直接 `readContext` 登记依赖（5.1） |

**机制**：mount 时 `mountWorkInProgressHook` 新建节点尾插；update 时 `updateWorkInProgressHook` 沿链表「走一步」。组件里第 1 个调用的 useState 就是第 1 个节点，第 2 个是第 2 个……**顺序即索引**——链表没有 key，没有名字，只有位置。

### 2.2 mount 与 update 两条路径

**结论**：同一个 `useState` 调用，mount 与 update 走的是两张不同的函数表（1.2）、两条完全不同的数据路径：

| 维度 | mount 路径 | update 路径 |
| --- | --- | --- |
| 判定条件 | `current === null \|\| current.memoizedState === null` | 否则 |
| 建/取节点 | `mountWorkInProgressHook` 新建尾插 | `updateWorkInProgressHook` 沿 current 链表前进 |
| useState 内部 | `mountState` → `mountStateImpl`：建 queue、绑 dispatch | `updateState` → `updateReducer(basicStateReducer)`：处理队列算新值 |
| 状态来源 | 初始值（可惰性初始化，3.4） | queue 中累积的 update 依次应用 |

**机制**：`renderWithHooks` 每轮渲染开始会**无条件重置** `workInProgress.memoizedState = null`（连同 `updateQueue`、`lanes`，v19.3 源码已核实），然后进入组件函数——update 渲染的链表是**重建**的：`updateWorkInProgressHook` 每步取 `currentHook`（current 链表当前位）的五个字段克隆进新节点（v19.3 源码已核实）。关键在克隆方式：

```js
const newHook = {
  memoizedState: currentHook.memoizedState, // 原样复制！
  baseState: currentHook.baseState,
  baseQueue: currentHook.baseQueue,
  queue: currentHook.queue,                 // queue 是同一个对象的引用！
  next: null,
};
```

新 fiber 拿到的不是状态的拷贝，而是**旧状态与旧更新队列的完整引用**。这是后面所有机制的根：dispatch 写进 queue 的更新，两份 fiber 都看得见（3.3）；ref 对象跨渲染保持同一引用（5.2）。

**边界与代价**：update 路径要求本次调用的 Hook 数量、顺序与上次**完全一致**，否则取错节点——2.3 的崩溃就来自这里。渲染中途抛错由 `resetHooksAfterThrow` / `resetHooksOnUnwind` 清理现场（ReactFiberHooks.js 导出、ReactFiberWorkLoop.js 引用，已核实）。

### 2.3 为什么不能写在条件/循环里：顺序索引依赖与报错表现

**结论**：Hook 链表按**位置**对齐。条件/循环改变调用次数或顺序，两次渲染的链表就对不上号——轻则状态错乱，重则直接崩溃。这是链表模型唯一的使用约束，不是可以「优化」掉的实现细节。

```js
// ❌ 反例：isLogin 为 true/false 时，Hook 的数量与位置都不同
function Profile({ isLogin }) {
  if (isLogin) {
    const [user, setUser] = useState(null); // 有时是第 1 个 Hook，有时不存在
  }
  useEffect(() => { /* ... */ });           // 有时是第 1 个，有时是第 2 个
}
```

**机制**（三条报错路径，文案均取自 v19.3 源码，已核实）：

| 违规场景 | 检测点 | 报错表现 |
| --- | --- | --- |
| 这次比上次调了**更多** Hook | `updateWorkInProgressHook` 走到链表尾仍要取下一个 | `Rendered more hooks than during the previous render.` |
| 这次比上次调了**更少** Hook（典型：early return） | `finishRenderingHooks` 检查 `currentHook.next !== null` | `Rendered fewer hooks than expected. This may be caused by an accidental early return statement.` |
| 次数相同但**顺序/类型**变了 | 仅开发环境 `warnOnHookMismatchInDev` | `React has detected a change in the order of Hooks called by %s...` |

第三行最危险：**生产环境不报错、只错乱**——「少一个 Hook」在生产构建里连上面两条断言都可能绕过（数量恰好一致时），静态检查是唯一前置防线（第 6 章）。

**实践/追问**：所有 Hook 放组件顶部无条件调用；early return 必须放在全部 Hook 调用之后；把条件逻辑放进 Hook 的**参数**而不是调用本身（`useEffect(() => {...}, [isLogin])`、`useUserData(enabled)`）。面试答「为什么不能写进 if」时，能说到「链表按位对齐、无 key」并给出两条报错文案，就是机制级答案。

---

## 3. useState / useReducer：queue、dispatch 与状态更新

### 3.1 queue：环形链表与 pending 队列

**结论**：`useState` 就是「reducer 固定为 basicStateReducer 的 useReducer」。每个状态 Hook 挂一个 queue，每次更新是一个 Update 节点，串成**单向环形链表**，`queue.pending` 永远指向**最后一个**节点。

mount 时创建的 queue（v19.3 `mountStateImpl`，源码已核实）：

```js
const queue = {
  pending: null,                          // 环形 update 链表的尾节点
  lanes: NoLanes,                         // 队列中尚未渲染的优先级集合
  dispatch: null,                         // 稍后绑定的 dispatchSetState（3.2）
  lastRenderedReducer: basicStateReducer, // 上次渲染使用的 reducer（useState 恒为 basicStateReducer）
  lastRenderedState: initialState,        // 上次渲染出的值（eagerState 的比较基准，3.5）
};
```

**机制**：环形结构是「O(1) 取头 + O(1) 插尾」的组合：

```js
// 更新入队（v19 语义，简化自 ReactFiberConcurrentUpdates）
const pending = queue.pending;
if (pending === null) {
  update.next = update;       // 第一个：自环成环
} else {
  update.next = pending.next; // 新节点插到头节点之后
  pending.next = update;      // 原尾节点改指新节点
}
queue.pending = update;       // 尾指针前移
```

`pending` 是尾、`pending.next` 是头：渲染时从头绕环一圈、按调用顺序应用，处理完置回 `null`。**边界**：被当前渲染「跳过」的 update（优先级不匹配，3.3）不进这条 pending 链，而是留在 `baseQueue` 里等下一次匹配的渲染补算——这保证低优先级更新不丢，只是迟到。

### 3.2 dispatch 的创建与闭包绑定

**结论**：`setCount` 是 `dispatchSetState` 通过 `Function.prototype.bind` **预先绑死了 fiber 与 queue** 的闭包。mount 时创建一次，之后每次渲染原样返回同一个函数（v19.3 `mountState`，源码已核实）：

```js
function mountState(initialState) {
  const hook = mountStateImpl(initialState);   // 处理惰性初始化（3.4）
  const queue = hook.queue;
  const dispatch = dispatchSetState.bind(null, currentlyRenderingFiber, queue);
  queue.dispatch = dispatch;
  return [hook.memoizedState, dispatch];
}
```

**机制**：闭包捕获 `currentlyRenderingFiber`（fiber 引用）与 `queue`（队列引用），dispatch 被调用时**不需要再找 Hook**——它天然知道往哪个 fiber 的哪个队列塞 update。useReducer 同理：`dispatchReducerAction.bind(null, currentlyRenderingFiber, queue)`。

**边界与代价**：dispatch 闭包只锁 fiber 和 queue，**不锁 state 值**——「旧闭包拿到旧 state」的问题不在 dispatch 身上，而在组件函数体自己的闭包里（4.3、7.2）。dispatch 身份跨渲染稳定，可以作为 useEffect 依赖放心使用。

### 3.3 一次 setCount 的完整旅程

dispatch 做四件事：定优先级 → 造 update → 入队 → 触发调度。渲染发生在之后的**微任务**里（v19.3 主链路，函数名逐一核实）：

```mermaid
sequenceDiagram
    participant U as 事件回调
    participant D as dispatchSetState
    participant CU as ReactFiberConcurrentUpdates
    participant RS as ReactFiberRootScheduler
    participant C as 组件函数
    U->>D: setCount(1)
    D->>D: requestUpdateLane(fiber) 定优先级
    D->>D: eager 试算（3.5，同值则到此为止）
    D->>CU: enqueueConcurrentHookUpdate(fiber, queue, update, lane)
    D->>RS: scheduleUpdateOnFiber → ensureRootIsScheduled
    Note over RS: scheduleMicrotask 排一个微任务<br/>processRootScheduleInMicrotask 统一处理各 root
    RS->>CU: finishQueueingConcurrentUpdates<br/>暂存队列落到各 queue.pending
    RS->>C: 新一轮 renderWithHooks
    C->>C: updateReducerImpl 从头绕环依次应用
```

机制分三段：

1. **入队与渲染分离**。dispatch 只把 update 放进模块级「并发暂存队列」（ReactFiberConcurrentUpdates.js 的 `enqueueConcurrentHookUpdate`），渲染开始前由 `finishQueueingConcurrentUpdates` 一次性落到各 `queue.pending`。dispatch 本身**永远同步、O(1)、不渲染**。
2. **调度在微任务**。`ensureRootIsScheduled` 经 `scheduleMicrotask`（由宿主配置注入）排微任务；`processRootScheduleInMicrotask` 的源码注释直言 *"This function is always called inside a microtask. It should never be called synchronously."*（已核实）——这就是「同步代码跑完之后、绘制之前」的批处理窗口。事件循环背景见 [事件循环](../javascript/event-loop.md)。
3. **渲染时按序应用**。`updateReducerImpl` 把 baseQueue 与 pending 合并后绕环遍历：lane 匹配当前渲染优先级的 update 被应用（`hasEagerState` 为 true 直接复用 `eagerState`，不再跑 reducer），不匹配的克隆后留在新 baseQueue；全部提交过的 update 以 `NoLane` 克隆固化（不会再被跳过）。transition 更新另有 `entangleTransitionUpdate` 处理优先级纠缠，深挖见 [React 19 与并发](react19-and-concurrency.md)。

**追问：为什么 workInProgress fiber 也能看到刚才的更新？** queue 是新旧两份 fiber 的 Hook **共享的同一对象**（2.2 的克隆设计），dispatch 又绑死了 queue——写在 queue 里的更新对双方可见，且 dispatch 不依赖「当前正在渲染谁」。

### 3.4 函数式更新与惰性初始化

**结论**：`useState` 的「reducer」就是一行 `basicStateReducer`，两条官方语义都由它和 `mountStateImpl` 直接保证：

```js
// ReactFiberHooks.js#basicStateReducer
function basicStateReducer(state, action) {
  return typeof action === 'function' ? action(state) : action;
}
```

| 写法 | 语义 | 适用 |
| --- | --- | --- |
| `setState(nextValue)` | 直接替换 | 新值不依赖旧值 |
| `setState(prev => next)` | action 在**应用时**以队列累积到该步的最新 state 调用 | 新值依赖旧值、一次事件多次更新 |
| `useState(() => heavyInit())` | 惰性初始化：initializer **仅 mount 执行一次** | 初始值昂贵（读 localStorage、建大结构） |

**机制**：函数式更新能拿到「最新值」，是因为 action 在 `updateReducerImpl` 的应用循环里才执行；而 `setState(obj)` 在 dispatch 那一刻就把对象**引用**固化进了 update——这是「读快照」差异的根源（4.3）。惰性初始化在 `mountStateImpl`：`typeof initialState === 'function'` 时执行一次并取返回值；update 路径的 `updateState` 根本不看初始值，initializer 引用每次 render 重建也无所谓。

**实践**：依赖旧值的更新一律函数式；昂贵初始化一定传函数——写在组件体里的条件计算每次 render 都会执行。

### 3.5 eagerState：同值跳过渲染的优化

**结论**：dispatch 时若该 fiber 当前**没有任何待处理更新**，React 会立即用 `queue.lastRenderedReducer` 试算新值，与 `lastRenderedState` 做 `Object.is` 比较——相同则**连渲染调度都不发起**。这就是 `setState(同值)` 通常不触发重渲染的原因。

```js
// ReactFiberHooks.js#dispatchSetState 主干（依据 v19.3 源码 import 块与公开源码整理）
const lane = requestUpdateLane(fiber);
const update = { lane, action, hasEagerState: false, eagerState: null, next: null };

if (isRenderPhaseUpdate(fiber)) {
  // render 期间调用：挂到 renderPhaseUpdates，本轮渲染就地处理
  enqueueRenderPhaseUpdate(queue, update);
} else {
  const alternate = fiber.alternate;
  // 前提：该 fiber（含 alternate）此刻没有其他待处理更新
  if (fiber.lanes === NoLanes && (alternate === null || alternate.lanes === NoLanes)) {
    const lastRenderedReducer = queue.lastRenderedReducer;
    if (lastRenderedReducer !== null) {
      const currentState = queue.lastRenderedState;
      const eagerState = lastRenderedReducer(currentState, action);
      update.hasEagerState = true;          // 渲染时不再重算
      update.eagerState = eagerState;
      if (is(eagerState, currentState)) {
        // Fast path：更新仍入队，但不调度渲染
        enqueueConcurrentHookUpdateAndEagerlyBailout(fiber, queue, update);
        return;
      }
    }
  }
  const root = enqueueConcurrentHookUpdate(fiber, queue, update, lane);
  if (root !== null) {
    scheduleUpdateOnFiber(root, fiber, lane);
  }
}
```

逐条要点：

- **eager 路径仅限 useState**：源码中只有 `dispatchSetState`（useState 的 dispatch）有 eager 试算与快速路径；useReducer 的 dispatch 是 `dispatchReducerAction`，**没有这个分支——每次 dispatch 都照常入队并调度**。因此「reducer 会在非渲染时机多执行一次」的纯净性要求（必须可重入，React 对执行次数不做保证）只适用于 useState 的 basicStateReducer；官方「同值跳过渲染」的保证也只写在 useState 文档里。
- **前提是「队列空闲」**：`fiber.lanes` 非空（比如父组件刚给它排了渲染）就不走 eager，update 老老实实入队。所以「同值必不渲染」**不成立**——eager bailout 是尽力而为的优化，不是承诺。
- **bailout ≠ 剪枝**：dispatch 层的 bailout 只是「不调度」。若同一轮里别的更新触发了本组件渲染，函数体照样重新执行；子树是否跳过由 render 层的 bailout 与 memo 决定（见 [性能优化](performance-optimization.md)），两层机制不要混为一谈。
- **比较语义是 Object.is**：`setCount(0)`（当前已是 0）跳过；`NaN` 与 `NaN` 视为相等；`setObj({ ...obj })` 是新引用，照样渲染。

**追问：怎么验证同值 setState 真的没渲染？** 在函数体首行 `console.log`，对同一个对象 `setObj(obj)`（同引用）不会打印；`setObj({ ...obj })` 会打印。前者 dispatch 直接 return，连微任务都不排。

---

## 4. setState 的「异步性」真相：调度、批处理与快照

### 4.1 结论先行：不是异步 API

**结论**：`setState` 从头到尾是**同步函数**——同步定 lane、同步造 update、同步入队。「异步」是两件事的组合：**渲染被推迟**（排进微任务，3.3），且**一批更新只渲染一次**（批处理）。dispatch 返回 `void`：你拿不到「更新后的值」，因为在调用那一刻它还不存在。

```js
function Counter() {
  const [count, setCount] = useState(0);
  const handleClick = () => {
    setCount(count + 1);
    console.log(count);   // 永远是 0：本次渲染的快照
    setCount(count + 1);  // 又一个「0 + 1」→ 两条 update 结果相同
    setCount(c => c + 1); // 基于队列累积值 → 2
    // 本次事件只渲染一次，count 最终为 2
  };
}
```

### 4.2 批处理演进与 flushSync 逃生门

| 版本 | 批处理范围 | 表现 |
| --- | --- | --- |
| ≤17（legacy 模式） | 仅 React 合成事件处理函数内（event batching）：靠一个标志位在事件进出时开关 | Promise/`setTimeout`/原生 `addEventListener` 里的多次 setState **逐次渲染** |
| 18+（`createRoot`，automatic batching） | **全部更新一视同仁**：合成事件、Promise.then、setTimeout、原生事件、useEffect | 同一宏任务/微任务内的多次 setState 合并为一次渲染 |
| 19.3（增量改进） | resize 事件的更新批处理推迟到下一帧（#35117） | 高频 resize 不再一帧内多次渲染 |

**版本归属**：automatic batching 是 React 18 引入、且**在 `createRoot` 开启的 concurrent 模型下生效**；仍用 legacy `ReactDOM.render` 的应用保持 17 语义。React 19.3 起 transitions 还能独立渲染（一个慢 transition 不阻塞其他 transition），并发模型下的批处理粒度进一步细化。

**机制**：18 之前批处理挂在**事件系统**上（进事件设标志、出事件冲刷），天然管不到事件之外的异步回调；18 之后批处理下沉为**调度器行为**——dispatch 一律只入队 + 排微任务，`processRootScheduleInMicrotask` 在微任务里一次性处理所有 root。批处理对任何异步上下文自动成立，不需要事件包装。

**flushSync 逃生门**：需要在同一事件里「改完立刻量 DOM」（动画起点、第三方组件集成）时，`flushSync(() => setX(next))` 跳过批处理，同步完成渲染与 commit（链路：react-dom 的 `flushSync` → `ReactFiberWorkLoop.js#flushSyncWork` → `ReactFiberRootScheduler.js#flushSyncWorkOnAllRoots`，后两个函数已核实）。**代价**：强制同步渲染 + 在 flushSync 内读取 state 的一致性都受损，官方建议默认不用。

**追问：React 17 里 setTimeout 中 setState 为什么不批？** 17 的批处理标志只在 React 事件包装器的进出时切换，setTimeout 回调不在包装内。这是「批处理挂在事件系统上」的结构性局限，18 挂到调度器上才根治。

### 4.3 concurrent 下的快照语义：多次 setState 读到的值

**结论**：**每次 render 是一份不可变快照**：函数体闭包捕获的 props/state 是「这一轮渲染开始时」的值，渲染期间恒定；变化只会来自下一轮 `renderWithHooks`。并发渲染（transitions 等）下 React 可能开始渲染又丢弃重来，同一份输入可能执行多次——**「读到的值是快照」是语义保证，「恰好渲染一次」不是**。

三个高频现象与正解：

| 现象 | 根源 | 正确写法 |
| --- | --- | --- |
| 同一事件里两次 `setCount(count + 1)` 只加 1 | 两次 action 都固化了快照值 `count + 1` | 函数式 `setCount(c => c + 1)`（3.4） |
| setTimeout 回调里 setState 用的是旧 state | 回调闭包捕获旧 render 的快照 | 函数式更新；或把最新值放 ref（5.2） |
| effect 里读到的 state「落后」 | effect 闭包属于创建它的那轮 render | deps 数组声明依赖，见 [Effects 与生命周期](effects-and-lifecycle.md) |

**机制**：快照在源码里没有开关，它就是 `renderWithHooks` 的字面行为——组件函数执行期间，React 不修改 `hook.memoizedState`（render 期间调用 dispatch 只挂 `renderPhaseUpdates`，本轮不生效），函数体读到的 state 整轮恒定。

**边界与代价**：19.3 的独立 transitions 让「同一时刻多个并发渲染在飞」更容易出现；任何在 render 中写外部可变变量（module 级变量、别的组件的 ref）的写法都会放大撕裂风险。需要「跨渲染的最新值」时走受控出口：ref（5.2）或 useEffectEvent（5.5）。

---

## 5. 其他核心 Hooks 机制速览

### 5.1 useContext：不占链表位的依赖登记

**结论**：useContext 与其他 Hook 结构性不同——**它不创建 Hook 节点**，而是当场读取 context，并把自己登记到 fiber 的 `dependencies` 依赖链表上，等 Provider 变化时被「点名」重渲染。

**机制**（ReactFiberNewContext.js，v19.3 已核实）：`readContext` 委托 `readContextForConsumer(currentlyRenderingFiber, context)`，做三件事：

1. **选值**：`isPrimaryRenderer ? context._currentValue : context._currentValue2`——context 对象上维护两份「当前值」，主 renderer（react-dom）写 `_currentValue`，次 renderer（如 react-art）写 `_currentValue2`，两套渲染树互不串味；
2. **登记**：把 `{ context, memoizedValue }` 挂进 `fiber.dependencies` 的单向链表（模块级 `lastContextDependency` 串接），记录本次读到的值；
3. **等变化**：Provider 更新时沿父链用 `checkIfContextChanged` 比较（`is(newValue, oldValue)`），命中的消费者由 `propagateContextChanges` 打上 lane，强制重渲染。

**边界与代价**：比较是 `Object.is`——`<Ctx.Provider value={{ user }}>` 每轮渲染都是新引用，**所有消费者全部重渲染**；value 记忆化是 useContext 性能问题的第一修复手段。context 在 render 中读取，天然享受快照语义。数据该不该上 context 的取舍见 [状态管理](state-management.md)。

### 5.2 useRef：跨渲染、跨 fiber 的同一个对象

**结论**：ref 对象在 mount 时创建一次，之后每次渲染返回的都是**同一个引用**——包括 current / workInProgress 两份 fiber 上的 Hook 返回的也是同一个对象。它是函数组件里唯一的「可变长存盒子」。

```js
// ReactFiberHooks.js（v19.3，已核实）
function mountRef(initialValue) {
  const hook = mountWorkInProgressHook();
  const ref = { current: initialValue };
  hook.memoizedState = ref;
  return ref;
}
function updateRef(initialValue) {
  const hook = updateWorkInProgressHook();
  return hook.memoizedState; // 直接返回；initialValue 参数被忽略
}
```

**机制**：update 时新 Hook 节点从 currentHook 克隆而来，`memoizedState` 字段原样复制（2.2）——两份 fiber 的 Hook 指向**同一个 ref 对象**。于是「上一轮 render 写 ref、这一轮读 ref」「事件回调里随时读写 ref」都成立：闭包捕获的 ref 引用永远有效，与快照无关。

**边界与代价**：**写 `ref.current` 不触发渲染**——React 感知不到盒子内容变化；在 render 期间读写 `ref.current` 违反纯函数约定（并发渲染下可能读到中间态），官方规则是 ref 的读写放在 effect 与事件回调里，驱动 UI 的值请走 state。

### 5.3 useMemo / useCallback：`[value, deps]` 元组缓存

**结论**：两者是同一种机制——按 deps 数组**逐位 `Object.is`** 比较的缓存：命中返回旧值，未命中重算并覆盖。存储上是同一个模式：`hook.memoizedState = [value, deps]`（v19.3 源码已核实），依赖比较走 `areHookInputsEqual`。

```js
// ReactFiberHooks.js#updateCallback（v19.3，已核实）
function updateCallback(callback, deps) {
  const hook = updateWorkInProgressHook();
  const nextDeps = deps !== undefined ? deps : null;
  const prevState = hook.memoizedState;          // [旧回调, 旧 deps]
  if (nextDeps !== null && areHookInputsEqual(nextDeps, prevState[1])) {
    return prevState[0];                         // deps 全等：返回缓存
  }
  hook.memoizedState = [callback, nextDeps];
  return callback;                               // 未命中：返回新回调并覆盖缓存
}
```

**机制与边界**：`useCallback(fn, deps)` 与 `useMemo(() => fn, deps)` 在存储与比较上完全同构，区别只是缓存的是函数还是计算结果。**缓存不保证保留**：官方明确 useMemo 是性能优化而非语义保证（React 可能丢弃缓存重算），所以「去掉所有 useMemo 组件也必须正确」是纯度底线。deps 逐位 `Object.is` 意味着传对象/数组字面量必不命中。何时该 memo 的完整策略见 [性能优化](performance-optimization.md)。

### 5.4 useId：树位置决定的稳定编号

**结论**：useId 的 id 由**组件在树中的位置**决定，不靠全局计数器——同一种树形结构下服务端与客户端算出同一个 id，专为 SSR 配对与无障碍属性（`htmlFor`/`aria-*`）设计。React 18 引入。

| 版本 | 默认前缀 | 归属与原因 |
| --- | --- | --- |
| 18 / 19.0 | `:r:` | `:` 不能用于 CSS 选择器，防与用户 id 冲突 |
| 19.1 | `«r»` | 改用合法 CSS 选择器字符 |
| 19.2+ | `_r_` | 支持 view-transition-name 与 XML 1.0 名称合法性（官方 19.2 发布注记） |

**机制**：id 编码 fiber 树路径（挂载位），流式 SSR 与客户端 hydration 按相同树形各自求值得到相同结果；多根应用用 `createRoot`/`hydrateRoot` 的 `identifierPrefix` 隔离命名空间。**边界**：不能当列表 key（key 必须来自数据）；祖先结构变化会改变 id——这正是它「随树而变」的本性。SSR 配对细节见 [SSR 与 Server Components](ssr-and-server-components.md)。

### 5.5 useEffectEvent：19.2 转正的「稳定身份 + 读最新值」

**结论**：React 19.2（2025-10）将 useEffectEvent 转正：从 effect 中提取「事件逻辑」，函数身份恒定（不必进 deps），调用时总能读到**最新**的 props/state。机制上是「身份稳定的闭包 + 经 ref 对齐最新值」，专治「effect 依赖想加不敢加、不加又读过期值」。

**边界**：只能在 effect 内调用（官方约束）；它是读最新值的受控出口，不是绕过快照语义的后门——在 render 中调用仍违规。与 effect 时序的配合见 [Effects 与生命周期](effects-and-lifecycle.md)。

### 5.6 自定义 Hook：没有实例的逻辑复用

**结论**：自定义 Hook 就是一个**以 use 开头、内部调用其他 Hook 的普通函数**。它没有实例、没有独立状态容器——它调用的 useState 全部登记在**调用者组件**的 Hook 链表上。复用的是「调用序列 + 闭包逻辑」，不是数据。

```js
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth); // 记在调用者的链表上
  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', onResize);
    return () => window.removeEventListener('resize', onResize);
  }, []);
  return width;
}

// 组件 A 与组件 B 各自调用 → 各自链表上的独立节点、互不影响的 width
```

**机制**：调用自定义 Hook 与把它的 Hook 逐条复制进组件**完全等价**——Dispatcher 根本不知道「自定义 Hook」的存在，运行时只有「第 N 次调用」；跨函数边界的检查由 eslint 的规则完成（6.1）。**推论**：两个组件各自 useState 互不影响（7.1）；同一组件里两处调用同一自定义 Hook，也是两个独立状态。

**边界与代价**：每次 render 自定义 Hook 都完整重新执行（返回值、deps 数组都是新建的），需要稳定引用时配合 useCallback；「自定义 Hook 共享状态」是高频误区——共享请上移状态或用 context/store（见 [状态管理](state-management.md)、[组件模式](component-patterns.md)）。

---

## 6. Rules of Hooks 与工程保障

### 6.1 规则为什么必须存在，谁在保障

**结论**：Rules of Hooks（只在顶层调用、只在 React 函数中调用）是「链表按位对齐」模型对使用者的唯一约束。运行时只在数量对不上时报错（2.3）；条件调用、循环调用、顺序互换等更隐蔽的违规，靠**静态检查**在编辑器拦截、靠 **React Compiler** 在编译期假设。

| 保障层 | 工具 | 作用 |
| --- | --- | --- |
| 运行时断言 | `renderWithHooks` / `finishRenderingHooks` | 数量不一致直接 throw（生产构建同样生效） |
| 开发期告警 | DEV `warnOnHookMismatchInDev` | 顺序/类型变化告警（React DevTools 之外的控制台） |
| 静态检查 | eslint-plugin-react-hooks（`rules-of-hooks`、`exhaustive-deps`） | 条件/循环/嵌套调用直接标红；v6（2025-10）默认 flat config，可选开启 Compiler 驱动的新规则 |
| 编译期 | React Compiler（v1.0，2025-10 发布） | 自动记忆化 + 静态校验；对违规组件跳过优化 |

**机制**：React Compiler 的核心假设是「组件与 Hook 是可静态分析的纯函数」——Hook 调用顺序静态可知，才能自动推导 useMemo/useCallback/useEffect 的依赖并插入缓存。规则一旦违反，产物可能错误，编译器干脆拒绝优化该组件。所以「上了 Compiler 就不用管 exhaustive-deps」是误解：**Compiler 依赖规则成立，而不是替代规则**。

### 6.2 Hooks 与 class 的 this：一场绑定的胜利

**结论**：class 组件的坑大半来自 `this` 的动态绑定；Hooks 用「函数 + 闭包 + 按位链表」绕开了它——函数组件没有 `this`，闭包捕获词法环境，绑定在**写下代码那一刻**就确定（闭包机制见 [作用域、闭包与执行上下文](../javascript/scope-closures-and-execution-context.md)）。

| class 组件的陷阱 | Hooks 中的对应物 |
| --- | --- |
| 方法作为回调传递丢失 this，需 bind / 箭头函数包裹 | 组件体内定义的回调闭包捕获 state，无 this 可丢 |
| `this.state` 是可变对象，读旧读新全看时机 | state 是快照常量，语义固定（4.3） |
| 生命周期之间靠 this 共享上下文，逻辑按时机切碎 | 自定义 Hook 按功能聚合，闭包即上下文（5.6） |
| props 更新时机（构造器 vs render）不一致 | props 是每轮 render 的参数，来源唯一 |

**代价与边界**：闭包取代 this 之后，「读到旧值」从隐式坑（this 指错对象）变成显式坑（闭包捕获旧快照）——好在后者有三个受控工具：函数式更新、deps 数组、useEffectEvent。

**追问：class 会被删除吗？** 官方立场是无迁移计划：class 组件长期支持，新代码用函数组件；少数能力缺口见 7.4。

---

## 7. 高频追问集

**Q1：两个组件各自 useState，为什么互不影响？**
期望答案：Hook 状态挂在各自 fiber 的 `memoizedState` 链表上，组件 fiber 不同则链表不同；自定义 Hook 里的 useState 也登记在**调用者组件**的链表上。没有全局注册表、没有按名字寻址——一切按「哪个 fiber + 第几次调用」定位（2.1、5.6）。

**Q2：dispatch 之后，旧闭包还能拿到新 state 吗？**
期望答案：闭包变量拿不到——那是旧 render 的快照常量。两条正路：函数式更新 `setX(prev => ...)` 让逻辑在应用时执行（3.4）；或用 ref / useEffectEvent 读最新值。dispatch 闭包本身只锁 fiber 与 queue、不锁 state 值（3.2），所以「旧 dispatch 也能把更新写进最新队列」。

**Q3：为什么 Hooks 顺序一变就崩，而普通变量声明顺序随便变？**
期望答案：变量按名字寻址，Hook 按**位置**寻址——链表无 key，React 用「第 N 次调用」对齐两次渲染。多了抛 `Rendered more hooks than during the previous render.`，少了抛 `Rendered fewer hooks than expected...`（early return 典型），顺序互换在生产环境甚至静默错乱（2.3 表格）。

**Q4：Hooks 能替代所有 class 能力吗？**
期望答案：几乎能，但官方文档明示少数例外没有 Hook 等价物：`getSnapshotBeforeUpdate`（DOM 变更**前**同步取值，useLayoutEffect 的时机在其后，无法精确复刻）、错误边界的 `componentDidCatch`（仍需 class 或第三方 render-prop 方案）。`getDerivedStateFromProps` 可用「render 期间 setState」或 useMemo 模式替代，`shouldComponentUpdate` 对应 `React.memo`。版本口径：截至 React 19.3 仍如此。

**Q5：setState(同值) 为什么有时还会重渲染？**
期望答案：eager bailout 的前提是「fiber 无待处理更新且队列空闲」；父组件渲染、其他 lane 存在时 update 照常入队、渲染照常发生——bailout 是优化不是承诺（3.5）。渲染发生后本组件能否跳过由 render 层 bailout 与 memo 决定，两层机制不要混谈。

**Q6：为什么连续 `setCount(count + 1)` 两次只加一？**
期望答案：快照语义 + 值替换：两次 action 都是「本次渲染 count + 1」同一个数，队列两条相同 update，最终只 +1。累加用函数式 `setCount(c => c + 1)`（4.1、4.3）。

**Q7：React 19 的 use() 为什么可以条件调用？破坏链表模型吗？**
期望答案：不破坏。`use()` 读 context 或 promise，是官方明示的**唯一**可在条件/循环中调用的例外——它和 useContext 一样**不创建 Hook 节点**、不参与按位对齐；读 promise 时走 Suspense 中断/恢复路径而非 Hook 队列。归属：React 19（2024-12 GA）引入。

**Q8：排查时怎么「看见」Hook 链表？**
期望答案：React DevTools 组件面板展开 hooks 字段逐个查看 `memoizedState`/`queue`；生产报错 `Rendered fewer/more hooks` 直接指向条件调用或 early return；热更新后组件身份变化（文件拆分、改名）会重置链表，开发期状态意外丢失先查组件定义是否被改动；StrictMode 的双重调用只增加执行次数，不改变链表结构。

---

## 8. 参考资料

官方文档：

- Rules of Hooks：<https://react.dev/reference/rules/rules-of-hooks>
- useState（函数式更新、惰性初始化、Object.is 语义）：<https://react.dev/reference/react/useState>
- useReducer / useContext / useRef / useMemo / useCallback / useId：<https://react.dev/reference/react/useReducer> 等
- useEffectEvent（19.2 转正）：<https://react.dev/reference/react/useEffectEvent>
- use()（可条件调用的例外，React 19）：<https://react.dev/reference/react/use>
- React 18 发布注记 · Automatic Batching：<https://react.dev/blog/2022/03/29/react-v18#new-feature-automatic-batching>
- React 19.2 发布注记（useId 前缀改 `_r_`、eslint-plugin-react-hooks v6）：<https://react.dev/blog/2025/10/01/react-19-2>
- React 19.3 发布注记（resize 批处理、transitions 独立渲染）：<https://react.dev/blog/2026/09/09/react-19-3>
- React Compiler：<https://react.dev/learn/react-compiler>

源码锚点（`facebook/react` v19.3.0，`packages/react-reconciler/src/` 为主；标注「已核实」处经仓库源码逐一确认）：

- `ReactFiberHooks.js#renderWithHooks` / `#finishRenderingHooks`：Dispatcher 切换、重置 `workInProgress.memoizedState`、Hook 数量断言与两条报错文案（已核实）
- `ReactFiberHooks.js#mountWorkInProgressHook` / `#updateWorkInProgressHook`：链表尾插与按位对齐、字段克隆（已核实）
- `ReactFiberHooks.js#mountState` / `#mountStateImpl` / `#updateState` / `#basicStateReducer` / `#updateReducerImpl` / `#mountReducer`：queue 字面量、dispatch 绑定、函数式更新、惰性初始化（已核实）
- `ReactFiberHooks.js#dispatchSetState` / `#dispatchReducerAction`：lane、update 结构、eagerState 快速路径、render 期更新分支（函数与快速路径 API 经 import 块核实；函数体逐行以公开源码整理）
- `ReactFiberHooks.js#mountRef` / `#updateRef`、`#mountMemo` / `#updateMemo`、`#mountCallback` / `#updateCallback`：各 Hook 的 memoizedState 布局（已核实）
- `ReactFiberConcurrentUpdates.js#enqueueConcurrentHookUpdate` / `#enqueueConcurrentHookUpdateAndEagerlyBailout` / `#finishQueueingConcurrentUpdates`：并发暂存队列（归属经 ReactFiberHooks.js / ReactFiberWorkLoop.js import 块核实）
- `ReactFiberRootScheduler.js#ensureRootIsScheduled` / `#processRootScheduleInMicrotask` / `#flushSyncWorkOnAllRoots`：微任务调度（已核实，含 "always called inside a microtask" 注释）
- `ReactFiberWorkLoop.js#scheduleUpdateOnFiber` / `#flushSyncWork` / `#requestUpdateLane`（已核实）
- `ReactFiberNewContext.js#readContext`（委托 `#readContextForConsumer`）/ `#checkIfContextChanged` / `#propagateContextChanges`：context 依赖登记与变化传播（已核实）
- `packages/react/src/ReactHooks.js#resolveDispatcher`：Dispatcher 解析

兄弟专题：[React 常见面试题总结](summary.md)、[Fiber 架构](fiber-architecture.md)、[Effects 与生命周期](effects-and-lifecycle.md)、[性能优化](performance-optimization.md)、[React 19 与并发](react19-and-concurrency.md)、[事件系统与表单](event-system-and-forms.md)、[组件模式](component-patterns.md)、[状态管理](state-management.md)、[SSR 与 Server Components](ssr-and-server-components.md)、[作用域、闭包与执行上下文](../javascript/scope-closures-and-execution-context.md)、[事件循环](../javascript/event-loop.md)

---

## 附：一页速记

**存储与顺序**
1. Hook 状态存在 `fiber.memoizedState` 的**单向链表**上：`{ memoizedState, baseState, baseQueue, queue, next }`；顺序即索引，无 key。
2. mount 尾插建表，update 沿 current 链表按位克隆（queue 是共享引用）；`useContext` 不占节点。
3. 错序报错：多 → `Rendered more hooks than during the previous render.`；少 → `Rendered fewer hooks than expected...`（early return）；顺序互换仅 DEV 告警，生产静默错乱。

**更新与调度**
4. `setCount` = `dispatchSetState.bind(null, fiber, queue)`：闭包锁 fiber 与 queue，不锁 state 值。
5. update 串成**环形链表**，`queue.pending` 指向尾；插入 O(1)，渲染从头绕环按序应用。
6. dispatch 永远同步：入并发暂存队列 → `ensureRootIsScheduled` → **微任务**里 `processRootScheduleInMicrotask` 统一渲染。
7. eagerState（仅限 useState 的 dispatch）：队列空闲时用 `lastRenderedReducer` 试算，`Object.is` 相同则只入队不调度——优化不是承诺，同值仍可能因别的更新而重渲染；useReducer 的 dispatch 无此分支，每次都入队。
8. 函数式更新在**应用时**执行 action（拿到累积最新值）；`useState(() => init)` 仅 mount 执行一次。

**异步性与快照**
9. setState 不是异步 API：同步入队，渲染推迟到微任务并批量合并——18 起 automatic batching 全场景生效（legacy 模式除外），`flushSync` 是逃生门。
10. 每次 render 是快照：闭包里的 state 恒定；依赖旧值必须函数式更新；「渲染恰好一次」在并发下不是保证。

**其他 Hooks**
11. useContext 读 `_currentValue`/`_currentValue2`（主/次 renderer）并登记 `fiber.dependencies`，`Object.is` 变化才传播；value 引用要稳定。
12. useRef mount 建一次对象，两份 fiber 共享同一引用；写 `current` 不触发渲染。
13. useMemo/useCallback 都是 `[value, deps]` 元组 + 逐位 `Object.is`；缓存可被丢弃，去掉它们组件也必须正确。
14. useId 前缀演进 `:r:` → `«r»` → `_r_`（19.2+）；useEffectEvent 19.2 转正；`use()`（React 19）是唯一可条件调用的例外。
15. 自定义 Hook 无实例：状态记在调用者的链表上，每次 render 全量重执行；复用逻辑不复用数据。

**一句话**
> Hooks 的全部行为都来自一个朴素设计——把状态按调用顺序排成链表挂在 fiber 上：顺序是索引所以不能写进 if，更新进队列所以 setState 不异步，闭包捕获快照所以要函数式更新；知道数据放在哪，就知道每条规则为什么长那样。
