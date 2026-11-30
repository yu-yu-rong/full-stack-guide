# react-redux 绑定层详解：Provider、useSelector 与订阅机制

> 一句话概括：react-redux 把「React 渲染模型」接到「Redux 同步通知模型」上的全部机制，可以还原成一条管线——**Context 只递 store 实例、Provider 订阅 store 并转发通知、每个 useSelector 挂嵌套订阅并做引用比较**；
> 本文按「设计总纲 → Provider 走读 → 订阅管线 → useSelector 深拆 → connect 对比 → typed hooks 与动态注入 → 事故排查」走读 v9.3.1 源码，回答「谁在什么时候订阅、比较、渲染」。

预计阅读时间：大约 70 分钟

所属主题：[Redux 常见面试题总结](summary.md)

本文以 **react-redux 9.3.1**（2026-11 npm latest，peer 依赖 `react: ^18.0 || ^19`、`redux: ^5.0.0`，运行时依赖 `use-sync-external-store: ^1.4.0`）为基线，源码锚点以 GitHub `reduxjs/react-redux` tag `v9.3.1` 为准逐一核对；配套基线为 Redux Toolkit 2.16.0、React 19.3。React 通用机制（Hook 链表、批处理、useSyncExternalStore 契约）不在本文重复展开，需要时链接 [Hooks 原理](../react/hooks-mechanics.md) 与 [React 状态管理与选型](../react/state-management.md)。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」组织。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1~2.2、4.1、4.3、6.2、7.1 | Provider 怎么接 store、useSelector 怎么用、为什么返回新对象会重渲染、typed hooks 怎么写 |
| 中级（1~3 年） | 全部，重点 2.2、3.2~3.3、4.2、5.1~5.2、7.2~7.3 | Provider 订阅时序、isEqual 规范化原理、devModeChecks、connect 与 hooks 的比较语义差异、dispatch 后读 state 的时机 |
| 高级（3 年+） | 3.1、3.4、4.4、5.1、6.3、7.3 | Subscription 引用计数与父链、store 替换与动态注入的坑、「dispatch 了但 UI 没变」全量排查 |
| 资深/架构 | 1.2、2.3~2.4、5.3、6.2~6.3 | 嵌套 Provider 场景、v7→v8→v9 演进、connect 的剩余价值、SSR per-request store 与类型边界 |

目录：

1. 绑定层设计总纲：Context 只存 store 实例，数据走订阅
2. Provider 源码走读：订阅、store 替换与嵌套 Provider
3. 订阅的底层管线：Subscription 与 useSyncExternalStoreWithSelector
4. useSelector 深拆：独立订阅、=== 严格比较与 devModeChecks
5. connect 与 hooks 全维度对比
6. useDispatch / useStore / pre-typed hooks 与动态注入
7. 常见事故排查：「dispatch 了但 UI 没变」
8. 高频追问集
9. 参考资料

---

## 1. 绑定层设计总纲：Context 只存 store 实例，数据走订阅

### 1.1 三层管线

**结论**：react-redux 的关键设计是「**Context 只存 store 实例与订阅工具，不存 state**」。contextValue 的内容（v9.3.1 源码）是 `{ store, subscription, getServerState }` 三件套，开发模式另附 `stabilityCheck` / `identityFunctionCheck` 两个检查配置——没有任何一个字段会随数据变化。store 实例在应用生命周期内引用不变，所以 Context 的 value 永远稳定，Provider 这一层**不因数据变化产生任何 Context 传播**；数据更新走第二条独立通道：store 订阅。

```mermaid
flowchart TB
    subgraph CTX["通道一：Context（静态，生命周期内 value 不变）"]
        CV["contextValue = { store, subscription, getServerState }"]
    end
    subgraph SUB["通道二：订阅（动态，数据更新走这里）"]
        ST["Redux store"] -->|"store.subscribe"| PS["Provider 级 Subscription<br/>每个 Provider 在 store 上只挂一个真实监听器"]
        PS -->|"addNestedSub"| U["每个 useSelector / connect<br/>各自的嵌套订阅"]
        U -->|"快照比较"| R["React<br/>只有 selector 结果变化的组件重渲染"]
    end
    CV -->|"启动时递给树"| U
```

**机制**：两层通道各司其职——

| 通道 | 载荷 | 变化频率 | 传播方式 |
| --- | --- | --- | --- |
| Context | store 实例、subscription、getServerState、dev 检查配置 | 生命周期内不变（除非换 store 实例） | React Context：value 引用变 → 所有消费者重渲染 |
| 订阅 | state 的快照与派生结果 | 每次 dispatch 都可能变 | store → Provider 级订阅 → 各 hook 嵌套订阅 → `useSyncExternalStore` 快照比较 → 只重渲染结果变化的组件 |

### 1.2 它怎么绕开 Context 的性能账

[React 状态管理与选型](../react/state-management.md) 2.2 已论证 Context 作状态容器的局限：value 引用一变，**所有**消费者全量重渲染，且没有 selector 可以只订阅一部分。react-redux 的绕开方式不是修补 Context，而是**把「会变的东西」留在 Context 之外**：

1. **不变的进 Context**：store 实例本身就是个引用稳定的服务对象（`getState`/`dispatch`/`subscribe` 三个方法，内部 state 指针在换），放进 Context 不会有任何传播代价；subscription 是订阅枢纽，同样稳定。
2. **会变的走订阅**：state 变化沿 `store.subscribe` 的回调链传播，每个 `useSelector` 挂自己的嵌套订阅，由 [useSyncExternalStore](../react/state-management.md) 的快照契约决定谁重渲染——订阅粒度从「整个 value」缩到「单个 selector 的结果」。
3. **唯一的例外**：`props.store` 被替换（换 store 实例）时 contextValue 引用变化，这一次走 Context 全量传播——见 2.2，这是刻意设计而非意外。

**边界与代价**：这套设计把「订阅管理」从 React 树里挪到了 Context 之外的 subscription 对象上，代价是 react-redux 必须自己维护一套订阅生命周期（挂载、引用计数、父链、清理），第 3 章的 Subscription 就是这笔复杂度的账单。对面试的表达：**「Context 只递地址，不递数据；数据走订阅，渲染走 useSyncExternalStore」**。

---

## 2. Provider 源码走读：订阅、store 替换与嵌套 Provider

### 2.1 contextValue：useMemo 与引用稳定

**结论**：Provider 不只是「把 store 放进 Context」——它自己也订阅 store，并把 store 的同步通知转发给树里的所有订阅者；而 store **state** 变化时，Provider 自身**不重渲染**。

**机制**（`react-redux/src/components/Provider.tsx#Provider`，v9.3.1 已核实，简化保留关键行）：

```tsx
function Provider(providerProps) {
  const { children, context, serverState, store } = providerProps;

  // ① 订阅对象与 contextValue 只在 store 实例（或 serverState）变化时重建
  const contextValue = React.useMemo(() => {
    const subscription = createSubscription(store);
    const baseContextValue = { store, subscription, getServerState: ... };
    // dev 模式再挂上 stabilityCheck / identityFunctionCheck（默认均为 'once'）
    return baseContextValue;
  }, [store, serverState]);

  // ② 渲染期间的 state 快照基线，只在换 store 时重算
  const previousState = React.useMemo(() => store.getState(), [store]);

  // ③ layout effect 里订阅：commit 阶段、paint 之前
  useIsomorphicLayoutEffect(() => {
    const { subscription } = contextValue;
    subscription.onStateChange = subscription.notifyNestedSubs;
    subscription.trySubscribe();

    // 兜底：渲染到订阅之间 store 已经变过 → 立刻通知订阅者对齐
    if (previousState !== store.getState()) {
      subscription.notifyNestedSubs();
    }
    return () => {
      subscription.tryUnsubscribe();
      subscription.onStateChange = undefined;
    };
  }, [contextValue, previousState]);

  return <Context.Provider value={contextValue}>{children}</Context.Provider>;
}
```

四个要点：

1. **Provider 的 render 不读 state**：函数体里没有任何对 `store.getState()` 结果的渲染依赖，`contextValue` 又被 `useMemo([store, serverState])` 锁死——dispatch 引起的 state 变化只会触发订阅链，不会让 Provider 自己重渲染（对比 [状态管理专题](../react/state-management.md) 2.2 的 Context 反例）。
2. **`onStateChange = notifyNestedSubs`**：Provider 自己的监听器被 store 通知时，它不做任何计算，只把通知转发给嵌套订阅者（每个 `useSelector`）——Provider 是纯转发节点。
3. **layout effect 订阅**：订阅发生在 commit 阶段、浏览器绘制之前。如果放在 useEffect（passive）里，「首帧渲染读旧 state → paint → effect 订阅」之间存在丢通知窗口；layout effect 把窗口压到最小。剩余窗口由 `previousState !== store.getState()` 兜底关闭——渲染期间 store 若已被 dispatch 过，订阅建立的瞬间就立即 notify 一次。
4. **RSC 防御**：dev 模式下若 `useIsomorphicLayoutEffect` 不可用（Provider 被渲染进了 Server Component），直接抛错并提示给文件加 `"use client"`——Provider 依赖 effect hooks，天然是客户端组件。

### 2.2 store 替换（props.store 变化）

**结论**：换 store 实例是**唯一走 Context 全量传播的时刻**——旧订阅被清理、新订阅重建、所有消费者重渲染一次。

**机制**：把上面三段代码的依赖链串起来，`<Provider store={storeB}>` 替换 `storeA` 时依次发生：

```mermaid
sequenceDiagram
    participant P as Provider
    participant C as Context
    participant S as Subscription
    P->>P: contextValue 的 useMemo 依赖 [store] 失效
    P->>C: value 换成新引用 → 所有消费者重渲染（Context 传播）
    P->>S: 旧 layout effect cleanup：tryUnsubscribe（退订 storeA）
    P->>S: 新 layout effect：createSubscription(storeB) 已建，trySubscribe
    P->>P: previousState（storeB.getState）检查
    alt 渲染期间 storeB 已被 dispatch
        P->>S: 立即 notifyNestedSubs 对齐
    end
```

细节与坑：

- **清理与新订阅严格成对**：effect 的 cleanup 捕获的是**旧** contextValue 的 subscription（effect deps `[contextValue, previousState]`），新旧两套订阅不会交叉。
- **替代成本高于重建成本**：换 store 的传播面是「所有消费者」，比任何一次 dispatch 都重——SSR per-request、测试隔离这类场景应该在**树根部**决策好 store，而不是运行期频繁换实例。
- **reducer 替换 ≠ store 替换**：`store.replaceReducer()` 不换实例、不走 Context 传播，只走订阅通知（6.3）。两者成本差一个数量级，别混用。

**实践/追问**：SSR 下「每请求一个 store」的正确姿势是在服务器入口 per-request 创建 store、客户端用 `serverState` prop（对应 contextValue 里的 `getServerState`）承接水合快照，而不是把单例 store 换来换去；水合语义见 [SSR 与 Server Components](../react/ssr-and-server-components.md)。

### 2.3 嵌套 Provider：局部覆盖 store

**结论**：React Context 就近覆盖的语义让 `<Provider store={storeB}>` 可以嵌在内层子树里，子树内的 `useSelector` 自动改读内层 store。

**机制**：内层 Provider 走的代码路径与顶层完全一致——`createSubscription(storeB)` **不传 parentSub**，直接 `storeB.subscribe(...)`。也就是说：**内层 Provider 不挂在父 Provider 的订阅链之下，而是对 storeB 建立一条全新的独立订阅**；两个 store、两条订阅链互不感知，子树内的组件拿到的 reduxContext 是内层的（Context 就近原则）。

典型场景：

| 场景 | 用法 |
| --- | --- |
| 测试隔离 | 每个测试用例建独立 store 包住被测子树，互不污染 |
| 微前端 / 页面局部 widget | 子树自带一个小 store，与主应用 store 并存 |
| 渐进迁移 | 旧代码块用旧 store，新代码块用 RTK store，过渡期并存 |
| 自定义 context | `createSelectorHook(context)` / `createDispatchHook(context)` 配套多套绑定，彻底隔离 |

**边界与代价**：嵌套 Provider 下，`useDispatch` 拿到的是**内层** store 的 dispatch——子树里的代码以为自己在操作「全局」store，实际操作的是局部 store，这类 bug 的表现是「dispatch 了但外层 UI 没变」（7.3 排查项之一）。

---

## 3. 订阅的底层管线：Subscription 与 useSyncExternalStoreWithSelector

### 3.1 Subscription：双向链表 + 引用计数 + 父链

**结论**：v9 的 `Subscription`（`react-redux/src/utils/Subscription.ts#createSubscription`，已核实；v8 及之前为 class 实现，官方 hooks 文档对 connect 内部的「custom `Subscription` class」有明确记载）是一个**引用计数的订阅枢纽**：一个 Provider 无论树里挂了多少 `useSelector`，在 store 上只占用**一个**真实监听器。

**机制**（v9.3.1 源码，保留主干）：

```ts
export function createSubscription(store: any, parentSub?: Subscription) {
  let unsubscribe: VoidFunc | undefined
  let listeners: ListenerCollection = nullListeners   // 未激活时的空哨兵
  let subscriptionsAmount = 0                        // 引用计数：自订阅 + 全部嵌套订阅
  let selfSubscribed = false

  function addNestedSub(listener: () => void) {
    trySubscribe()                        // 计数 0→1 时才真正向 store/父订阅注册
    const cleanupListener = listeners.subscribe(listener)
    return () => { cleanupListener(); tryUnsubscribe() }  // 计数 1→0 时才退订
  }

  function trySubscribe() {
    subscriptionsAmount++
    if (!unsubscribe) {
      unsubscribe = parentSub
        ? parentSub.addNestedSub(handleChangeWrapper)   // 挂到父订阅（connect 用）
        : store.subscribe(handleChangeWrapper)          // 直连 store（Provider 用）
      listeners = createListenerCollection()
    }
  }

  function notifyNestedSubs() {
    listeners.notify()                  // batch 包裹下沿双向链表逐个回调
  }
  // ...
}
```

三个设计点：

1. **双向链表的监听器集合**（`createListenerCollection`）：`first`/`last` 指针 + 每个节点 `prev`/`next`，订阅 O(1) 尾插、退订 O(1) 摘链；`notify` 从 first 走到 last。相比数组，摘除不需要全量移动元素。
2. **引用计数**：`subscriptionsAmount` 统计「保持订阅的理由」（Provider 自身 + 每个 `addNestedSub`）。计数 0→1 才向 store 注册，1→0 才退订——组件频繁 mount/unmount 只动计数，不反复触碰 store。
3. **父链参数 `parentSub`**：`trySubscribe` 时若有父订阅，就把自己挂到父订阅的嵌套监听器上，而不是直连 store。这正是 connect 嵌套订阅层级的实现基础（官方 hooks 文档原文：v7 的 connect 「使用内部自定义 `Subscription` 类……形成嵌套层级」，目的是保证祖先先于后代重渲染）；v9 的 connect 仍走这条父链（5.1）。hooks 则统一挂 Provider 级订阅，不再逐级嵌套。

**版本差异**：v9 的 `notify` 用 `batch()` 包裹（`import { defaultNoopBatch as batch } from './batch'`，已核实）——**默认是空函数**：React 18 自动批处理（见 [Hooks 原理](../react/hooks-mechanics.md) 4.2）已接管「把一轮通知合并成一次渲染」的职责，这层包装退化为占位。这解释了一个面试点：**同一事件里连发 N 个 dispatch，树里的 hook 会被通知 N 次，但渲染只有一次**——批处理由 React 保证，不靠 react-redux。

### 3.2 useSyncExternalStoreWithSelector：快照短路 + isEqual 规范化

**结论**：v9 的 `useSelector` 最终调用的是 `useSyncExternalStoreWithSelector`（来自 `use-sync-external-store/with-selector.js`）——它在 React 内置 `useSyncExternalStore`（要求 React 18+）之上加了一层**selector 记忆化**：快照没变不重跑 selector，`equalityFn` 命中时**返回旧引用**。这两个细节是理解 useSelector 全部重渲染行为的核心。

**机制**（`use-sync-external-store` v1.5.0 `with-selector.development.js#useSyncExternalStoreWithSelector` 的 `memoizedSelector`，已核实，逻辑整理）：

```js
function memoizedSelector(nextSnapshot) {
  if (!hasMemo) { /* 首次：跑 selector 建立缓存（见下方边界说明） */ }
  const currentSelection = memoizedSelection;

  // ① 快照短路：state 引用没变 → selector 都不跑，直接返回缓存
  if (Object.is(memoizedSnapshot, nextSnapshot)) return currentSelection;

  // ② state 变了 → 重跑 selector
  const nextSelection = selector(nextSnapshot);

  // ③ isEqual 命中 → 推进快照基线，但返回旧引用
  if (isEqual !== undefined && isEqual(currentSelection, nextSelection)) {
    memoizedSnapshot = nextSnapshot;
    return currentSelection;
  }
  memoizedSnapshot = nextSnapshot;
  return (memoizedSelection = nextSelection);
}
```

```mermaid
sequenceDiagram
    participant ST as Redux store
    participant PS as Provider 级 Subscription
    participant MS as memoizedSelector（uSESWS）
    participant R as React（useSyncExternalStore）
    participant UI as 组件函数体

    ST->>PS: dispatch 后同步通知（唯一真实监听器）
    PS->>MS: notifyNestedSubs → 各 hook 的监听器
    MS->>MS: Object.is(store 快照, 缓存快照)？
    alt 快照引用没变
        MS-->>R: 返回缓存，本轮到此为止（不调度渲染）
    else 快照变了
        MS->>MS: 重跑 selector → equalityFn(旧结果, 新结果)？
        alt 结果引用不同（默认 === 不等）
            MS->>R: 快照与结果都变了 → React 调度该组件重渲染
        else equalityFn 命中（如 shallowEqual）
            MS-->>R: 返回旧引用 → React 判定没变，不渲染
        end
    end
    R->>UI: 重渲染的组件重跑 getSelection，提交 DOM
```

**关键洞察：equalityFn 的作用不是「决定要不要渲染」，而是「把新结果规范化回旧引用」**。React 的 `useSyncExternalStore` 只认引用比较（`Object.is`）；`shallowEqual(oldObj, newObj)` 为 true 时，uSESWS 让 `getSnapshot` 继续返回**旧对象**，React 的引用检查自然通过——浅比较是在这层生效的，不是 React 帮它比的。

**边界与代价**：

- **首轮分支**：`hasMemo` 为 false 时先跑一次 selector 建缓存，并拿 `inst.value`（上一轮已提交的值，由 `useEffect` 写回）再对齐一次——专门处理「mount 即变更」「SSR 水合快照与首帧不一致」的缝隙。
- **React 18 硬要求的来源**：`with-selector.js` 入口内部直接调用 `React.useSyncExternalStore`——这个 API React 17 没有。所以 react-redux 9 的 peer 依赖是 `^18.0 || ^19`，**仍依赖 use-sync-external-store 包，但用的已不是兼容 React 16/17 的 shim 入口**。
- **性能模型**：store 变化时，每个 `useSelector` 的监听器都会被通知并跑一次 `memoizedSelector`（很便宜：一次 `Object.is` + 可能一次 selector + 一次 equalityFn）；真正贵的「组件重渲染 + 提交」只发生在结果引用变化时。通知是 O(订阅数)，渲染是 O(结果变化数)——这就是 selector 订阅的性能账。

### 3.3 版本差异：v7 / v8 / v9

| 维度 | v7（hooks 自 v7.1.0） | v8 | v9（基线 9.3.1） |
| --- | --- | --- | --- |
| React 版本 | 16.8+ | 16.8+（运行时注入 shim） | **18+**（peer `^18.0 \|\| ^19`） |
| useSelector 底层 | 内部订阅管理（uSES 出现之前） | `useSyncExternalStoreWithSelector`，经 `initializeUseSelector` **运行时注入**（同一份构建兼容 React 16.8/17/18） | 直接 import `use-sync-external-store/with-selector.js`，**内部就是 React 18 内置 uSES** |
| Subscription | class，connect 形成嵌套层级 | class | **工厂函数** `createSubscription`（已核实），支持 parentSub |
| 批处理依托 | react-dom `unstable_batchedUpdates` 包装通知 | 同左 | 默认 **noop batch**，依赖 React 18 自动批处理 |
| devModeChecks | — | `stabilityCheck`（v8.1.0）、`noopCheck`（v8.1.0） | `stabilityCheck`（8.1.0）+ `identityFunctionCheck`（9.0.0，由 noopCheck 更名）+ per-hook `devModeChecks`（9.0.0） |
| typed hooks | `TypedUseSelectorHook` 手写 | 同左 | **`withTypes()`（9.1.0）** |

（v8 的注入式加载已对照 `v8.1.3` 源码核实：`src/hooks/useSelector.ts` 中 `let useSyncExternalStoreWithSelector = notInitialized` + `export const initializeUseSelector = (fn) => {...}`；「v8 switched from internal subscription management to React's new useSyncExternalStore hook」出自官方迁移文档。）

---

## 4. useSelector 深拆：独立订阅、=== 严格比较与 devModeChecks

### 4.1 独立订阅与 === 严格比较

**结论**：三条官方口径（`redux.js.org/react-redux/api/hooks`，已核对原文）——

1. **每次调用都是独立订阅**：「Each call to `useSelector()` creates an individual subscription to the Redux store.」一个组件里调三次 `useSelector`，就是 Provider 级订阅上的三个嵌套订阅者。
2. **默认 `===` 严格引用比较**：「`useSelector()` uses strict `===` reference equality checks by default, not shallow equality.」这是与 connect 的历史差异：「`connect()` uses shallow equality checks on the results of `mapState` calls」。
3. **selector 引用稳定时复用缓存**：「The selector will be run whenever the function component renders (**unless its reference hasn't changed** since a previous render of the component so that a cached result can be returned).」——内联箭头函数每次渲染都是新引用，selector 每次渲染必重跑。

**机制**：把源码锚点串成一条链（`react-redux/src/hooks/useSelector.ts#createSelectorHook`，v9.3.1 已核实）：

```ts
const refEquality: EqualityFn<any> = (a, b) => a === b;   // 默认比较

const selectedState = useSyncExternalStoreWithSelector(
  subscription.addNestedSub,        // 订阅：挂 Provider 级订阅，不直连 store
  store.getState,                   // 快照
  getServerState || store.getState, // SSR 快照
  wrappedSelector,                  // 包了 dev 检查的 selector
  equalityFn,                       // 默认 refEquality
);
```

**边界与代价**：独立订阅意味着**订阅数量 = `useSelector` 调用次数**（再加 connect 的数量）。大组件里几十个 `useSelector` 没有问题——每次通知的成本是一次 `Object.is` 加一次 selector 求值（3.2 的性能账），真正的约束是 selector 本身的成本，而不是订阅数量。

### 4.2 wrappedSelector 与 devModeChecks

**结论**：开发模式下 `useSelector` 会把你的 selector 包一层（`wrappedSelector`），在调用中顺带跑两个检查；两者都是**开发期警告，生产构建不执行**，都由 v8.1.0（stabilityCheck）与 v9.0.0（identityFunctionCheck，更名前叫 `noopCheck`）引入——源码 JSDoc 与官方文档一致（已核实）。

| 检查 | 触发条件 | 警告含义 | 频率（默认 `'once'`） |
| --- | --- | --- | --- |
| `stabilityCheck` | 同参数再跑一次 selector，`!equalityFn(selected, selected2)` | 「Selector xxx returned a different result when called with the same parameters. This can lead to unnecessary rerenders.」 | `'never' \| 'once' \| 'always'`，`'once'` 由 `firstRun` ref 保证只查首次调用 |
| `identityFunctionCheck` | `selected === state`（selector 原样返回根 state） | 「Selector xxx returned the root state when called. This can lead to unnecessary rerenders.」 | 同上；官方说明原文：「**A `useSelector` call returning the entire root state is almost always a mistake**」 |

**机制**：两个检查都发生在 `wrappedSelector` 内部——它用 `React.useCallback(..., [selector])` 包住原 selector（还用了 `[selector.name]` 计算属性名，让调用栈里显示 selector 自己的名字），store 变化或组件渲染触发 selector 执行时顺带检查。频率可以在两处配置：

```tsx
// 全局：Provider props（v8.1.0 引入 stabilityCheck，v9.0.0 引入 identityFunctionCheck）
<Provider store={store} stabilityCheck="always" identityFunctionCheck="never">

// 局部：per-hook devModeChecks（v9.0.0 引入），覆盖全局配置
const count = useSelector(selectCount, {
  devModeChecks: { stabilityCheck: 'always' },
});
```

**实践/追问**：CI 里想揪出所有不稳定的 selector，把 `stabilityCheck="always"` 临时挂上 Provider 跑一遍主流程，比逐个 review selector 高效得多。两个检查共享「同输入应同输出」的纯函数契约——被警告的 selector 要么记忆化（`createSelector`），要么改为返回 store 里的既有引用。

### 4.3 返回新对象的三种解法

**结论**：默认 `===` 下，selector 每次返回新对象/新数组**必然重渲染**（官方原文：「returning a new object every time will *always* force a re-render by default」）。三种标准解法：

```tsx
// ❌ 每次返回新对象 → 每次 dispatch 后必重渲染
const { todos, filter } = useSelector((s: RootState) => ({
  todos: s.todos, filter: s.filter,
}));

// ✅ 解法一：拆成多个 useSelector，各取既有引用（首选，零成本）
const todos = useSelector((s: RootState) => s.todos);
const filter = useSelector((s: RootState) => s.filter);

// ✅ 解法二：createSelector 记忆化——输入引用不变时返回缓存结果
//    （Reselect，RTK re-export；详见 性能优化与范式化专题）
const selectVisibleTodos = createSelector(
  [(s: RootState) => s.todos, (s: RootState) => s.filter],
  (todos, filter) => todos.filter(/* ... */),
);
const visible = useSelector(selectVisibleTodos);

// ✅ 解法三：equalityFn 用 shallowEqual（react-redux 导出），浅比较返回旧引用
import { shallowEqual } from 'react-redux';
const { todos, filter } = useSelector(
  (s: RootState) => ({ todos: s.todos, filter: s.filter }),
  shallowEqual,   // 或 { equalityFn: shallowEqual }
);
```

| 解法 | 适用 | 代价 |
| --- | --- | --- |
| 拆多个 `useSelector` | 字段少、取的是 store 既有引用 | 无；最优默认 |
| `createSelector` | 派生计算（过滤/排序/聚合） | 多一层记忆化缓存；依赖数组引用要稳定 |
| `shallowEqual` / 自定义 `equalityFn` | 就是想要一个组合对象 | 每次比较 O(字段数)；深结构浅比较不到（嵌套对象引用仍会变） |

### 4.4 边界与代价

- **内联 selector 的真实代价**：selector 每次渲染都是新引用 → `wrappedSelector` 的 `useCallback([selector])` 失效 → uSESWS 的 `useMemo([selector, isEqual])` 重算 → 记忆化缓存（`memoizedSnapshot`/`memoizedSelection`）清空 → **每次渲染 selector 必重跑**。注意：这不会造成额外订阅（subscribe 参数 `subscription.addNestedSub` 引用稳定，React 不会反复重订阅），也不会造成无限循环——selector 重跑是浪费，不是死循环。复杂 selector 定义在组件外或用 `useMemo`。
- **selector 闭包捕获 props**：`useSelector` 的 selector 只接收 state，没有 ownProps 参数。写在组件里的内联 selector 若闭包捕获 props，读到的是**上一轮渲染的快照**（[Hooks 原理](../react/hooks-mechanics.md) 4.3 的快照语义），可能出现「props 变了 selector 还在用旧值」——需要 props 参与派生时，connect 的 `mapState(state, ownProps)` 反而是更直接的形态（5.3）。
- **通知与渲染的量级差**：store 变化通知到所有订阅（O(订阅数)），但只有结果变化的组件重渲染。有人担心「每个 hook 都被通知」是浪费——通知本身只是几次函数调用，贵的是渲染；让 selector 便宜（早返回）比减少订阅数重要。

---

## 5. connect 与 hooks 全维度对比

### 5.1 connect 的机制要点

**结论**：connect 的高阶组件语义自带两件 hooks 没有的东西——**React.memo 包装**（拦截父级渲染）与**浅比较的 mapState**（组合对象友好）；订阅上则维护真正的**嵌套层级**。

**机制**（`react-redux/src/components/connect.tsx#_connect`，v9.3.1 已核实）：

1. **默认比较参数**：`areStatesEqual = strictEqual`、`areOwnPropsEqual / areStatePropsEqual / areMergedPropsEqual = shallowEqual`。mapState 结果的浅比较发生在 selector 工厂的记忆化里：state/ownProps 引用没变直接复用，变了才重算并浅比较新旧结果——`mapStateToProps` 返回 `{ a, b }` 新对象没关系，比的是字段。
2. **嵌套订阅层级**：每个 connected 组件自建 subscription，父节点取自 context（`createSubscription(store, didStoreComeFromProps ? undefined : contextValue.subscription)`），并把自己的 subscription **覆盖写回 context 下发给后代**——形成「祖先先于后代」的通知顺序；store 由 props 传入时不挂父链。
3. **React 层订阅**：connect 用的是**内置 `useSyncExternalStore`（不带 WithSelector 扩展）**——派生在记忆化的 `actualChildPropsSelector` 里完成；订阅回调 `checkForUpdates` 里比较的是 childProps 的**引用**（`newChildProps === lastChildProps.current`），没变就只 `notifyNestedSubs` 向下级联，变了才调度渲染。
4. **包装语义**：`React.memo(ConnectFunction)` 无条件包装——v9 起已移除 `pure` 选项，connect 恒为 memo 化组件（传入 `pure` 会触发告警）。父组件渲染时，props 浅比较不变则跳过。这就是「connect 拦截父级渲染、useSelector 不拦截」的机制出处。

| 配置项 | 默认值 | 作用 |
| --- | --- | --- |
| `mapStateToProps(state, ownProps?)` | — | 选出 state 切片，结果参与浅比较 |
| `mapDispatchToProps` | 注入 `dispatch` | 对象简写自动包 `dispatch`；函数形式自行组装 |
| `mergeProps(stateProps, dispatchProps, ownProps)` | 浅合并三段 | 粒度最细的组装点 |
| `areStatesEqual` | `===` | 两个 store state 是否同一引用 |
| `pure` | —（v9 起移除） | v9 起 connect 恒为 `React.memo` 包装、不可关闭；传 `pure` 触发告警（5.2 对比的来源） |

### 5.2 全维度对比表

| 维度 | connect | useSelector / useDispatch |
| --- | --- | --- |
| 订阅结构 | 每 connected 组件一层 subscription，**嵌套层级**（祖先先渲染） | 每个 `useSelector` 一个嵌套订阅，统一挂 Provider 级（扁平） |
| 比较语义 | mapState 结果**浅比较**；`areStatesEqual` 默认 `===` | 结果默认**严格 `===`**；`equalityFn` 可换 |
| 返回组合对象 | 友好（字段级浅比较） | 必重渲染，需记忆化或 shallowEqual |
| 父组件渲染 | 拦截（`React.memo` 包装，v9 起恒开启） | **不拦截**，需手动 `React.memo`（官方原话：「`useSelector()` does not prevent the component from re-rendering due to its parent re-rendering」） |
| ownProps | `mapState(state, ownProps)` 一等参数 | selector 无 ownProps 参数，闭包捕获有旧快照风险（4.4） |
| zombie child / stale props | 嵌套订阅层级规避 | hooks 无层级，官方文档明示可能重现（v8+ 底层换 uSES 后已大幅缓解，见 [状态管理专题](../react/state-management.md) 4.3 排查表） |
| 组件结构 | 多一层 HOC（DevTools 显示 WrappedComponent、ref 需 forwardRef） | 无包装，调试直观 |
| TypeScript | 泛型繁琐、推导弱 | 官方原话「works better with TypeScript」；`withTypes` 一步到位（6.2） |
| 官方定位 | 仍支持、不废弃 | **官方推荐的默认用法**（原话：「We recommend using the React-Redux hooks API as the default approach」） |

### 5.3 hooks 时代 connect 的剩余价值

**结论**：connect 不再是新代码的默认，但四个场景它仍是更合适的工具——都源自上面机制差异，不是历史惯性：

1. **类组件**：hooks 不可用，connect 是唯一绑定方式（存量 class 组件群的维护现实）。
2. **ownProps 粒度合并**：`mapState(state, ownProps)` + `mergeProps` 让「props 参与派生」成为一等能力；hooks 下要靠闭包 + `useMemo` 变通且有旧快照风险（4.4）。典型：列表项组件按 `item.id` 选数据——`connect` 的 `ownProps.id` 直给 selector，hooks 版要么外层传参要么 reselect 的 `makeSelector` 工厂。
3. **依赖 HOC 生态的存量库**：部分老库的实现以「组件被 connect 包过」为前提（DevTools 追踪、依赖 context 注入的插件），改造前不值得动。
4. **浅比较语义的迁移缓冲**：从 connect 迁到 hooks 的团队，凡是 `mapState` 返回组合对象的地方都要补记忆化或 shallowEqual——迁移清单里这是最大的一类改动（4.3）。

**边界与代价**：反过来，hooks 的扁平订阅在「深层嵌套的 connected 组件链」上比 connect 的层级订阅少一层通知开销与 stale props 风险面；新代码默认 hooks、按上面四个场景保留 connect，是官方文档与社区的一致口径。

---

## 6. useDispatch / useStore / pre-typed hooks 与动态注入

### 6.1 useDispatch 与 useStore

**结论**：`useDispatch()` 返回 `store.dispatch`，引用稳定、可直接进依赖数组；`useStore()` 返回 store 实例本身，**不要在渲染路径里用它读 state**。

**机制**（`react-redux/src/hooks/useDispatch.ts#createDispatchHook`、`useStore.ts#createStoreHook`，v9.3.1 已核实）：

```ts
const useDispatch = () => {
  const store = useStore();
  return store.dispatch;      // 引用稳定：store 实例不变则 dispatch 不变
};
const useStore = () => {
  const { store } = useReduxContext();   // 从 contextValue 解构
  return store;
};
```

| Hook | 正确用法 | 反模式 |
| --- | --- | --- |
| `useDispatch` | 事件回调、effect 里发起变更 | 无（几乎没有坑，dispatch 引用恒定） |
| `useStore` | `store.dispatch` 之外的 imperative 场景：`replaceReducer`、节流/防抖回调、与 React 无关的订阅（`store.subscribe`） | **渲染中 `useStore().getState()` 派生 UI**——绕过订阅，值不会随 dispatch 更新，且渲染读到「游离快照」不受 React 一致性保护 |

「渲染中读 getState」为什么错：`useSelector` 的值由订阅 + 快照比较驱动，dispatch 后必然走一轮渲染校准；`useStore().getState()` 拿到的值没有任何机制保证下次 dispatch 后重渲染——UI 会停留在旧值。要一次性读取（如提交表单前校验），在**事件回调**里调 `getState()` 是安全的（那时 store 一定是最新的，7.2）。

### 6.2 pre-typed hooks：withTypes（9.1.0）

**结论**：react-redux 9.1.0 给三个 hooks 全部加了 `.withTypes()`（三个源码文件的 JSDoc 均标注 `@since 9.1.0`，已核实）——一行生成预类型 hook，替代手写 `TypedUseSelectorHook`；**运行时是 no-op**。

**机制**：`withTypes` 的实现（三个 hooks 完全一致的模式，已核实）：

```ts
Object.assign(useSelector, { withTypes: () => useSelector });
```

它返回的是**同一个函数**——整个 API 只存在于类型层：`useSelector.withTypes<RootState>()` 在编译期把泛型固定下来，运行期只是调了一次返回自身的函数。这解释了为什么它可以在 `store.ts` 里无成本地导出。

RTK 官方 store.ts 模板的两代写法（RTK 深挖见 [Redux Toolkit 专题](redux-toolkit-deep-dive.md)）：

```ts
// store.ts —— RTK 官方模板（现代写法，react-redux 9.1+）
import { configureStore } from '@reduxjs/toolkit';
import { useDispatch, useSelector, useStore } from 'react-redux';

export const store = configureStore({ reducer: { counter: counterReducer } });

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

export const useAppSelector = useSelector.withTypes<RootState>();
export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppStore  = useStore.withTypes<typeof store>();

// —— 旧写法（9.1 之前 / 存量代码，语义等价）——
// import type { TypedUseSelectorHook } from 'react-redux';
// export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
// export const useAppDispatch: () => AppDispatch = useDispatch;
```

**实践/追问**：`withTypes` 之后组件里一律 import `useAppSelector` 而不是裸 `useSelector`——这不仅省类型参数，更把「state 形状」收敛到 store.ts 一处，替换 reducer 结构时类型错误集中在模板文件报出。

### 6.3 动态 store 注入与 replaceReducer

**结论**：运行期给 store 增减 reducer 走 `store.replaceReducer(nextReducer)`（Redux core API）——它**不换 store 实例、不走 Context 传播**，内部 dispatch 一个 `REPLACE` action，所有订阅者照常被通知，各 selector 在下次快照比较时自动读到新 state。轻量，但有三个真实的坑。

**机制与坑**：

1. **时序坑——组件先挂载、reducer 后注入**：`useSelector((s) => s.dynamic.foo)` 在 slice 不存在时返回 `undefined`。注入 reducer 的 dispatch 完成后订阅通知才让它读到值——中间态必须兜底（loading 分支、可选链），否则白屏或报错。
2. **类型坑——静态类型与动态现实脱节**：`RootState` 是 `ReturnType<typeof store.getState>` 的静态推导，动态注入的 slice **不在类型里**。`withTypes<RootState>()` 预类型化后，动态 slice 的访问要么手动扩展类型，要么 `as` 断言——类型系统帮不了运行期的「没注入」。
3. **成本分层**：换 reducer（订阅通知，O(订阅数)）≪ 换 store 实例（Context 全量传播 + 重建订阅，2.2）。代码分割加载 slice 时用前者；per-request SSR、测试隔离才用后者。

**边界与代价**：动态注入的收益是首屏包体与状态隔离，代价是「store 形状随时间变化」——selector、类型、持久化（`persistState` 按路径读写）都要为「slice 可能不存在」设防。没有强代码分割需求时，静态合并全部 reducer 是更便宜的正确答案。

---

## 7. 常见事故排查：「dispatch 了但 UI 没变」

### 7.1 useSelector 重渲染事故清单

| 症状 | 根因 | 解法 |
| --- | --- | --- |
| 每次 dispatch 后组件都重渲染，哪怕数据没变 | selector 返回新对象/新数组，默认 `===` 必不相等 | 拆多个 `useSelector`（4.3）；`createSelector`；`shallowEqual` |
| 父组件一渲染，子组件跟着渲染 | `useSelector` 不拦截父级渲染（与 connect 的机制差异，5.2） | 子组件包 `React.memo`；或回调等 props 引用稳定化 |
| selector 里做过滤/排序，列表明明没变还是重算 | 内联 selector 每次渲染新引用，缓存全失效（4.4） | selector 提到组件外或 `useMemo`；派生逻辑进 `createSelector` |
| dispatch 无关 action 也重渲染 | selector 返回根 state 或过宽的切片（`identityFunctionCheck` 会警告前者） | 收窄 selector；Provider 挂 `identityFunctionCheck="always"` 排查（4.2） |
| dev 控制台刷「returned a different result when called with the same parameters」 | selector 不稳定：同输入不同引用 | 按 4.3 三解法之一处理；`stabilityCheck` 就是为此设计的 |
| 从 connect 迁到 hooks 后应用变卡 | mapState 组合对象全部失去浅比较 | 逐处补 `createSelector` / `shallowEqual`（5.3 迁移清单） |

### 7.2 dispatch 后读取 state 的时机

**结论**：dispatch 返回的瞬间 `store.getState()` 已经是新值（reducer 在 dispatch 内**同步**执行），但组件手里的值（包括 `useSelector` 的返回、组件闭包里的任何变量）要等**下一次渲染**才更新——渲染被 React 的批处理推迟到微任务里。

```mermaid
sequenceDiagram
    participant CB as 事件回调（同步代码）
    participant ST as store
    participant MS as 微任务
    participant R as React 渲染
    CB->>ST: dispatch(action)
    ST->>ST: reducer 同步执行，state 立即是新值
    ST->>ST: 同步通知订阅者（各 useSelector 触发调度）
    Note over CB: 此刻 store.getState() = 新值<br/>组件闭包里的 state = 旧快照
    CB->>MS: 同步代码结束
    MS->>R: 批处理：一轮渲染（automatic batching）
    R->>R: 各组件重跑 selector → 只提交结果变化的
    Note over R: 组件这时才「看到」新值
```

```tsx
function Cart() {
  const items = useSelector((s: RootState) => s.cart.items); // 渲染快照

  const handleCheckout = () => {
    dispatch(checkout());
    console.log(store.getState().cart.items);  // ✅ 新值：reducer 同步执行过了
    console.log(items);                        // ❌ 旧值：闭包捕获的渲染快照
    // 要「dispatch 后立刻基于新值做事」：读 getState，或放进 useEffect 响应变化
  };
}
```

**边界与代价**：这条时间线由 [React 的调度模型](../react/hooks-mechanics.md)（dispatch 入队、微任务里 `processRootScheduleInMicrotask` 统一渲染）与 [Redux 的同步 dispatch](core-principles-and-store.md) 共同决定，react-redux 不改变任何一环——它只是订阅者。据此推论：同一事件里连发 N 个 dispatch，reducer 依次同步执行、订阅者被通知 N 次、**渲染只有一轮**（3.1 的 noop batch + React 18 自动批处理）；这也是「useSelector 下一次渲染才看到新值」的完整出处。

### 7.3 「dispatch 了但 UI 没变」排查清单

按命中概率排序：

1. **reducer 没命中**：action type 拼错、case 分支漏写——Redux DevTools 看 action 是否进了 reducer、state 有没有变。state 没变 → 问题在变更链，与绑定层无关。
2. **直接改了 state**：绕过 Immer 手写 mutation（`state.list.push(...)`），引用没变，`===` 判定「没变」——订阅链完好，是快照契约被破坏（RTK 里的可变性检查中间件会在 dev 报错）。
3. **selector 读错位置**：state 变了，但 selector 读的是另一个分支（典型：两个相似字段 `items` / `visibleItems`），或派生逻辑吃掉了变化。
4. **equalityFn 用错**：给 `useSelector` 传了过宽的 `equalityFn`（如对深结构用 shallowEqual，嵌套对象引用变化被忽略）。
5. **组件被 memo 且 props 引用没变**：`React.memo` 的组件里数据变化来自 store，但**父级渲染先被 memo 拦截**，组件根本没机会重跑渲染路径——注意这只影响父级触发的渲染；store 触发的订阅渲染不受 memo 拦截。
6. **dispatch 到了另一个 store**：嵌套 Provider（2.3）或自定义 context 下，`useDispatch` 命中的是内层 store；监听 DevTools 只看主 store 时会漏掉。
7. **双 React 实例 / 双 react-redux**：monorepo 或依赖分叉导致组件读到的 Context 与 Provider 写入的不是同一个对象（[Hooks 原理](../react/hooks-mechanics.md) 1.2 的同源问题），表现是「Provider 明明在、useSelector 报 could not find react-redux context」。

---

## 8. 高频追问集

**Q1：useSelector 为什么不拦截父组件渲染？**
期望答案：拦截父级渲染靠的是 `React.memo` 对 props 的浅比较，connect 天然多一层 HOC 包装（`React.memo(ConnectFunction)`，v9 起恒 memo 化、`pure` 选项已移除）；`useSelector` 是 hook，没有包装层，父级渲染会照常执行组件函数——官方文档明示这一差异并建议需要时自己包 `React.memo`。hook 的订阅只负责「store 变化时按结果决定要不要重渲染」，与「父级渲染」是两条独立通道。

**Q2：Provider 的直接子组件会因 store 变化全量重渲染吗？**
期望答案：不会。Provider 订阅 store 但自己的 render 不读 state（contextValue 被 `useMemo([store, serverState])` 锁定），state 变化时它只做一件事：`notifyNestedSubs` 转发通知。每个 `useSelector` 各自重跑 selector、各自比较，只有结果引用变化的组件重渲染；没有 useSelector 也不被 connect 的直接子组件完全不受影响。全量重渲染只发生在换 store 实例时（Context 传播）。

**Q3：useSelector 和 connect 谁粒度细？**
期望答案：订阅粒度上 hooks 更细——每个 `useSelector` 独立订阅、只比较自己那一个结果；connect 一个组件一个订阅、比较整个 mapState 结果（浅比较到字段）。但对「返回组合对象」的场景 connect 反而宽容（浅比较字段），useSelector 默认 `===` 必重渲染。粒度细不等于默认性能好：hooks 把粒度的责任交给 selector 的写法（拆字段/记忆化），connect 把它交给浅比较。

**Q4：一次 dispatch N 个 action 会渲染几次？**
期望答案：一轮。reducer 同步执行 N 次（state 依次更新）、订阅者被通知 N 次（每次一次 `Object.is` 短路判断），但 React 18 自动批处理把渲染合并到微任务里的一轮——v9 的通知层用 noop batch，正是依赖这一保证。渲染轮里每个组件只重跑一次 selector、只提交一次。例外：`flushSync` 强制同步渲染、或 N 个 dispatch 分布在 N 个宏任务里，才会多轮。

**Q5：useSelector 能放条件分支里吗？**
期望答案：不能，它和 `useState` 一样遵守 Rules of Hooks——按调用顺序在 fiber 的 hook 链表上占位（机制见 [Hooks 原理](../react/hooks-mechanics.md) 2.3），条件调用会错位报 `Rendered fewer/more hooks`。要「条件订阅」，把条件写进 selector（`state => enabled ? state.a : state.b`）或让 selector 返回无意义值，保持调用次数恒定。例外是 React 19 的 `use()`，但那不适用于 react-redux 的 hooks。

**Q6：为什么 useSelector 默认 `===` 而 connect 用浅比较？**
期望答案：设计取向不同。connect 的 mapState 惯例就是返回 `{ a, b }` 组合对象，浅比较是配套语义；hooks 出来时官方选择了更严格也更可预测的 `===`（源码 `refEquality`），理由是「返回新对象永远重渲染」这个规则简单直白，把优化手段（拆字段/记忆化/equalityFn）显式交给开发者——官方文档明确记录了这一差异。要浅比较就显式传 `shallowEqual`，语义自 documenting。

**Q7：组件里 3 个 useSelector 是几个订阅？怎么保证只渲染一次？**
期望答案：3 个独立订阅（Provider 级 subscription 上的 3 个嵌套监听器）。一次 dispatch 后 3 个监听器都被通知，各自快照比较；某几个结果变了就各自调度该组件重渲染，React 批处理把它们合并成**一轮**渲染（v7 时代官方文档已写明该保证，React 18 后由自动批处理兜底）。订阅数多不是问题，通知成本是一次引用比较。

**Q8：shallowEqual 为什么能防重渲染？它是在哪一层生效的？**
期望答案：生效在 `useSyncExternalStoreWithSelector` 的记忆化层，不在 React 层。selector 重跑后，若 `shallowEqual(旧结果, 新结果)` 为 true，memoizedSelector **返回旧引用**（快照基线照常推进）；React 的 `useSyncExternalStore` 对新旧快照做 `Object.is`，拿到同一个引用自然不重渲染。所以浅比较的本质是「把新结果规范化回旧引用」，而不是 React 支持了自定义比较。

**Q9：每个 useSelector 为什么不直接 store.subscribe，而要挂在 Provider 的 subscription 上？**
期望答案：两个理由。(1) **层级与顺序**：Subscription 的 parentSub 机制让 connect 形成「祖先先于后代」的通知链，保证父组件先重渲染、后代拿到新 props（stale props 防御）；hooks 虽不再逐级嵌套，但共享同一套挂载/计数工具。(2) **引用计数**：Provider 级订阅持有唯一真实 store 监听器，组件 mount/unmount 只增减 `subscriptionsAmount`，不反复触碰 store；通知还能统一走 batch 包装。这也是「Provider 不在就没法用 hooks」的结构原因——订阅枢纽跟着 Provider 走。

**Q10：store 换实例（SSR per-request、测试）时订阅怎么迁移？**
期望答案：Provider 的 `useMemo([store])` 重建 subscription 与 contextValue → Context 传播让所有消费者重渲染 → layout effect 的 cleanup `tryUnsubscribe` 退订旧 store、新 effect 订阅新 store → `previousState !== store.getState()` 兜底检查捕获渲染间隙的变更并立即通知。整个过程是全量重建，所以换实例要发生在树根部、低频路径（请求边界、用例边界），而不是业务事件里；reducer 级别的变更用 `replaceReducer` 走订阅通道，便宜一个量级。

---

## 9. 参考资料

**官方文档**

- React-Redux Hooks API：<https://redux.js.org/react-redux/api/hooks>（独立订阅、`===` 默认比较与 connect 差异、stabilityCheck/identityFunctionCheck、React.memo 建议、zombie child 说明均出自此页）
- React-Redux 升级指南（v8/v9 迁移口径）：<https://redux.js.org/usage/migrations/migrating-rtk-2>
- React `useSyncExternalStore` 契约：<https://react.dev/reference/react/useSyncExternalStore>
- React 18 Automatic Batching：<https://react.dev/blog/2022/03/29/react-v18#new-feature-automatic-batching>
- Redux Toolkit（store.ts 模板与 TS 指引）：<https://redux-toolkit.js.org/tutorials/typescript>
- Redux 核心库（replaceReducer 语义）：<https://redux.js.org/api/store#replacereducer>

**源码锚点**（react-redux 以 tag `v9.3.1` 为准，标注「已核实」处经仓库源码逐一确认）

- `react-redux/src/components/Provider.tsx#Provider`：contextValue/useMemo、layout effect 订阅、store 替换与 previousState 兜底、RSC 报错（已核实）
- `react-redux/src/utils/Subscription.ts#createSubscription` / `#createListenerCollection`：双向链表、引用计数、parentSub 父链、noop batch（已核实；v8 及之前为同名 class）
- `react-redux/src/hooks/useSelector.ts#createSelectorHook`：`useSyncExternalStoreWithSelector(subscription.addNestedSub, ...)`、`refEquality`、wrappedSelector 与两个 dev 检查、`withTypes` @since 9.1.0（已核实）
- `react-redux/src/hooks/useDispatch.ts#createDispatchHook` / `useStore.ts#createStoreHook`：dispatch/store 的获取与 `withTypes` 运行时 no-op（已核实）
- `react-redux/src/components/connect.tsx#_connect`：自建 subscription（parentSub 来自 context）、覆盖 context 下发、内置 `useSyncExternalStore`、`checkForUpdates` 引用比较、shallowEqual 默认参数、`React.memo` 包装（已核实）
- `react-redux` v8.1.3 `src/hooks/useSelector.ts`：`initializeUseSelector` 运行时注入 shim（已核实）
- `use-sync-external-store` v1.5.0 `with-selector.development.js#useSyncExternalStoreWithSelector`：`React.useSyncExternalStore` 内置调用、memoizedSelector 的快照短路与 isEqual 规范化（已核实）

**兄弟专题**

- [Redux 常见面试题总结](summary.md) · [Redux 核心原理与 Store](core-principles-and-store.md) · [Redux 中间件与副作用](middleware-and-side-effects.md) · [Redux Toolkit 深度解析](redux-toolkit-deep-dive.md) · [Redux 性能优化与状态范式化](performance-and-normalization.md)
- [React 状态管理与选型](../react/state-management.md)（Context 局限、useSyncExternalStore 契约、Redux 全景）· [Hooks 原理](../react/hooks-mechanics.md)（批处理、快照语义、Rules of Hooks）

---

## 附：一页速记

**设计总纲**
1. Context 只存 `{ store, subscription, getServerState }`（dev 另附两个检查配置）——生命周期内引用稳定，数据更新走订阅不走 Context；唯一全量传播的时刻是换 store 实例。
2. 一条通知链：store → Provider 级 subscription（store 上唯一真实监听器）→ 各 `useSelector`/connect 的嵌套订阅 → useSyncExternalStore 快照比较 → 只渲染结果变化的组件。

**Provider**
3. Provider 自己也订阅 store，但只做转发（`onStateChange = notifyNestedSubs`）；state 变化 Provider 不重渲染；订阅在 layout effect 建立，`previousState !== store.getState()` 兜底渲染间隙的变更。
4. 换 `props.store`：重建 contextValue → Context 全量传播 → 退订旧 store、订阅新 store——贵，只在树根部做。
5. 嵌套 Provider 对内层 store 建独立订阅（不挂父链），子树 `useDispatch` 命中的是内层 store。

**useSelector**
6. 每次调用独立订阅；默认 `===` 严格比较（connect 是浅比较，历史差异）；selector 引用稳定时复用缓存，内联箭头函数每次渲染必重跑。
7. 底层是 `useSyncExternalStoreWithSelector`：快照 `Object.is` 短路 → selector 重跑 → `equalityFn` 命中**返回旧引用**让 React 判定没变——shallowEqual 防重渲染的原理就是「规范化回旧引用」。
8. 返回新对象必重渲染：拆多个 `useSelector` / `createSelector` / `shallowEqual` 三选一；`stabilityCheck`（v8.1.0）查不稳定 selector，`identityFunctionCheck`（v9.0.0，曾名 noopCheck）查整树订阅，均默认 `'once'`、生产不跑。
9. v9 链路最终调用 React 18 内置 `useSyncExternalStore`（React 17 无此 API）——peer 依赖 `^18.0 || ^19` 的直接原因；v8 用运行时注入的 shim 兼容 16.8+。

**connect 与 typed hooks**
10. connect 自带 `React.memo` 包装（拦截父级渲染）+ mapState 浅比较 + 嵌套订阅层级 + ownProps/mergeProps；hooks 无包装层、默认 `===`、扁平订阅——官方推荐 hooks 为默认，类组件/ownProps 合并/HOC 生态保留 connect。
11. `withTypes`（9.1.0）：`useSelector.withTypes<RootState>()` 等，三个 hooks 全有，运行时是 no-op（返回自身），纯类型层 API；RTK store.ts 模板统一导出 useAppSelector/useAppDispatch。

**时机与排查**
12. dispatch 同步改 state（`getState()` 立即是新值）；组件渲染批处理推迟到微任务——`useSelector` 的值下一次渲染才更新；同一事件 N 个 dispatch 只渲染一轮。
13. 「dispatch 了 UI 没变」七连查：reducer 没命中 → 手改引用（Immer 外 mutation）→ selector 读错分支 → equalityFn 过宽 → memo 拦截父级渲染 → dispatch 到了嵌套内层 store → 双 React/react-redux 实例。
14. `useStore` 别在渲染里读 `getState`（无订阅无校准）；它属于 imperative 场景：`replaceReducer`、节流回调、一次性读取。

**一句话**
> react-redux 的全部行为来自一个分工——Context 递通道、订阅递数据、useSyncExternalStore 递渲染：store 实例不变所以 Context 不传播，selector 各自比较所以重渲染面 O(结果变化数)，而所有「为什么没渲染」的问题，答案几乎都在「谁变了引用、谁没变」这一行比较上。
