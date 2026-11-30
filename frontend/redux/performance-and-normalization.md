# Redux 性能优化与状态规范化：Reselect、entity adapter 与重渲染治理

> 一句话概括：Redux 的重渲染面等于「selector 结果变化的组件」，全部优化只有两个方向——**选得准**（Reselect 记忆化与订阅粒度）与**变得少**（规范化 state shape 让引用变化局部化）；
> 本文按「渲染模型 → Reselect 5.x 两级记忆化 → useSelector 优化清单 → createEntityAdapter 规范化 → 排查方法论 → 工程组织」拆开讲每个手段的机制、边界与代价。

预计阅读时间：大约 65 分钟

所属主题：[Redux 常见面试题总结](summary.md)

本文以 **Reselect 5.3.0**、**Redux Toolkit 2.16.0**、**react-redux 9.3.1**（均为 2026-11 实测 npm latest）与 **React 19.3**（React 主题统一基线）为准；源码锚点以对应仓库 tag（reselect `v5.3.0`、redux-toolkit `v2.16.0`、react-redux `v9.3.1`）的实际文件为准，与常见旧资料不一致处单独注明版本差异。React 侧的 `React.memo`/Profiler 机制在 [性能优化专题](../react/performance-optimization.md) 已展开，本文只讲 Redux 侧。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1~2.2、3.1~3.2、4.1~4.2、5.3、8 | selector 为什么重渲染、三种正解怎么选、规范化长什么样 |
| 中级（1~3 年） | 全部，重点 2.3~2.5、3.3、4.3~4.5、6.1~6.3 | 两级记忆化源码机制、记忆化失效场景、entity adapter 引用语义、selector 分层 |
| 高级（3 年+） | 2.4~2.5、3.4、4.5~4.6、5.1~5.2、6.4、7 | 5.x 记忆器选型与 SSR 缓存、高频 action 隔离、排查流程、combineSlices 懒加载 |
| 选型/架构 | 2.2、4.6、6 全部、7 | 记忆化策略取舍、要不要规范化、slice 划分与代码分割的团队规范 |

目录：

1. 渲染模型定调：重渲染面 = selector 结果变化的组件
2. Reselect 5.x 深拆：两级记忆化与缓存策略
3. useSelector 优化清单：返回对象的三种正解与订阅策略
4. 状态规范化：createEntityAdapter 与引用稳定性
5. 重渲染排查方法论与常见事故清单
6. 工程组织：slice 划分、selector 分层与代码分割
7. 高频追问集
8. 参考资料

---

## 1. 渲染模型定调：重渲染面 = selector 结果变化的组件

### 1.1 一句话模型与两个优化方向

**结论**：store 每次 dispatch 会同步通知**所有**订阅者，但「收到通知」不等于「重渲染」——react-redux 为每次 `useSelector` 调用建立独立订阅，通知后重跑 selector 并做引用比较，**只有 selector 结果与上次不同（默认 `===`）的组件才会重渲染**。所以 Redux 的重渲染面可以写成一句话：

> 重渲染面 = 组件数 × selector 结果变化率。

由此推出只有两个优化方向：**选得准**——让 selector 的结果尽量小、尽量引用稳定（第 2、3 章）；**变得少**——让一次业务变更在 state 树上只产生尽量小范围的新引用（第 4 章）。两者缺一不可：selector 写得再精，state shape 抖动也会让输入引用反复失效；state 规范化得再好，selector 返回新对象照样每次重渲染。

**机制**（源码级，`react-redux/src/hooks/useSelector.ts#useSelector`，v9.3.1）：`useSelector` 内部调用 `useSyncExternalStoreWithSelector`（来自 `use-sync-external-store/with-selector.js`，即 [状态管理专题](../react/state-management.md) 第 3 章 `useSyncExternalStore` 的 selector-aware 变体），订阅经 Provider 的 `subscription.addNestedSub` 注册，默认比较函数是 `refEquality = (a, b) => a === b`：

```ts
// react-redux/src/hooks/useSelector.ts（v9.3.1，简化）
const selectedState = useSyncExternalStoreWithSelector(
  subscription.addNestedSub,        // 订阅：每次 useSelector 调用独立注册
  store.getState,                   // getSnapshot
  getServerState || store.getState, // getServerSnapshot
  wrappedSelector,
  equalityFn,                       // 默认 refEquality：a === b
);
```

`with-selector` 变体在「store 快照」与「selector 结果」之间多缓存一层：store 引用没变时直接复用上次选中结果，因此 selector 返回新对象不会引发「getSnapshot 缓存失效」的无限循环——但**引用比较本身仍在**：结果引用不同就重渲染。这就是全部优化手段的作用点。

**边界与代价**：`useSelector` 只拦截「store 变化」这一条重渲染来源；父组件重渲染的连带、自身 state 更新，它一概不管（`React.memo` 的事，见 [性能优化专题](../react/performance-optimization.md) 第 2~3 章）。排查时先分清重渲染来源，再回到本文的手段表。

### 1.2 重渲染面公式的三个变量

| 变量 | 含义 | 失控症状 | 对应手段 |
| --- | --- | --- | --- |
| selector 粒度 | 选中切片的大小 | `state => state` 整树订阅，任何 dispatch 都重渲染 | 拆细 selector（3.1） |
| selector 引用稳定性 | 结果是否为既有引用/记忆化结果 | 返回新对象/新数组，恒重渲染 | createSelector / shallowEqual（3.2） |
| state 引用局部性 | 一次变更产生新引用的范围 | 嵌套结构改一条叶子，整棵祖先链换引用，上游 selector 集体失效 | 规范化（第 4 章） |

**追问：dispatch 之后没变化的组件为什么也要跑一次 selector？** 因为 store 的通知是「广播」，react-redux 无法预先知道哪个订阅者受影响，只能让每个订阅者重跑 selector 再比较——这是「引用比较」模型的固有成本，也是 reselect 记忆化存在的意义：让重跑变成一次缓存命中（第 2 章），而不是重算。

---

## 2. Reselect 5.x 深拆：两级记忆化与缓存策略

### 2.1 两级记忆化：argsMemoize 与 memoize

**结论**：`createSelector` 做的是**两级**记忆化——外层 `argsMemoize` 按「传入 selector 的全部参数（如 `(state, id)`）」缓存整个 selector 的结果，命中时连输入 selector 都不执行；内层 `memoize` 按「各输入 selector 的返回值」缓存输出函数的结果。两级各用一个记忆器函数实现，5.0 起默认都是 `weakMapMemoize`。

```mermaid
flowchart TD
    A["selector(state, id) 被调用"] --> B{"argsMemoize 层命中？<br/>按参数引用 (state, id) 建缓存节点"}
    B -- "命中" --> H["直接返回上次结果<br/>（输入 selector 不执行）"]
    B -- "未命中" --> C["依次执行输入 selector"]
    C --> D{"memoize 层命中？<br/>按输入结果逐项比较"}
    D -- "命中" --> E["返回缓存结果，不执行输出函数"]
    D -- "未命中" --> F["执行输出函数 resultFunc"]
    F --> G["结果写入两级缓存，返回"]
```

**机制**（源码锚点：`reselect/src/createSelectorCreator.ts` 负责组装两级结构；`reselect/src/weakMapMemoize.ts#weakMapMemoize` 与 `reselect/src/lruMemoize.ts` 是两个内建记忆器，以 v5.3.0 tag 为准）：

```ts
// 典型用法：输入 selector + 输出函数
import { createSelector } from 'reselect';

const selectVisibleTodos = createSelector(
  [(state) => state.todos.items,   // 输入 selector ①
   (state) => state.filters],      // 输入 selector ②
  (items, filters) => items.filter((t) => filters.status === 'all' || t.done === filters.status),
);

// store 未变时重复调用：argsMemoize 层命中，输入 selector 不重跑
// dispatch 后 state 引用变化：argsMemoize 层未命中 → 重跑输入 selector
//   → items、filters 引用都没变 → memoize 层命中 → filter 不重算
//   → 任一输入引用变了 → 才真正重算
```

记忆化成立的前提链条是：**store 不可变更新 → 输入 selector 返回的引用可比较 → 引用没变就复用输出**。任何一环被打破（直接 mutate、输入返回新对象），缓存就失效——2.5 的失效场景全部由此推导。

### 2.2 两个内建记忆器：lruMemoize 与 weakMapMemoize

**结论**：Reselect 5.x 只内建两个记忆器，选型差异是「缓存几份、按什么键缓存」——这是面试里最容易答错的版本口径题：**4.x 的 `defaultMemoize` 默认缓存 1 份；5.0 起默认记忆器已换成 `weakMapMemoize`（有效无限缓存）**，`lruMemoize` 是它改名后的 opt-in 选项。

| 维度 | `lruMemoize`（4.x 名为 `defaultMemoize`） | `weakMapMemoize`（5.0 起默认） |
| --- | --- | --- |
| 缓存键 | 输入/参数的**位置顺序** + 逐项 `===` | 参数的**引用链**（WeakMap 节点树 + 原始值 Map） |
| 默认容量 | **1 份**（`maxSize` 可调，LRU 淘汰） | 有效无限；对象参数经 WeakMap 节点持有，GC 自动回收 |
| 多组参数并存 | 不行（默认），换一组参数就覆盖 | 天然支持：每个 `(state, id)` 组合各占一个缓存节点 |
| 原始值参数的结果 | 随 LRU 淘汰 | **常驻缓存直到 clearCache**（对象参数除外） |
| 选项 | `equalityCheck` / `maxSize` / `resultEqualityCheck` | `resultEqualityCheck` / `maxSize`（**5.3.0 新增**，代际交换而非 LRU） |
| 适用 | 参数组合固定、想显式限内存 | 参数多变（列表页按 id 取数）、SSR 场景 |

**机制**：`weakMapMemoize`（`reselect/src/weakMapMemoize.ts#weakMapMemoize`）把每次调用的参数串成一条缓存节点链——对象/函数参数存进节点的 WeakMap，原始值参数存进 Map，末节点存结果；参数对象被 GC 后对应子树自然可回收。`maxSize`（`@since 5.3.0`）只限制「原始值参数产生的结果」的保留数量，用约 `2 * maxSize` 的代际交换实现，**不是 LRU**；且对 `createSelector` 要同时传进 `memoizeOptions` 与 `argsMemoizeOptions` 才能真正封顶（否则只封了一层）。

**边界与代价**：`weakMapMemoize` 两个容易忽视的代价——(1) 原始值参数的结果**永不过期**：`selectById(state, id)` 若 id 是无限增长的字符串，缓存会一直累积，5.3.0 专门加了 `cacheSizeCheck` 开发期检查（同一参数累积 1000+ 条结果时警告，经 `setGlobalDevModeChecks` 配置）；(2) 节点链遍历比一次数组比较贵，参数极其固定、追求极致时 `lruMemoize` 反而更快。

```ts
// 组合示例：显式选择记忆器并配置
import { createSelector, lruMemoize, weakMapMemoize } from 'reselect';

const selectExpensive = createSelector(
  [(state) => state.bigList],
  (list) => heavyCompute(list),
  {
    memoize: lruMemoize,                        // 输出层换 LRU
    memoizeOptions: { maxSize: 10, resultEqualityCheck: shallowEqual },
  },
);
```

### 2.3 组合 selector 与输出 selector 字段

**结论**：selector 的输出可以直接作为另一个 selector 的输入，派生链在缓存层自动逐级命中；输出 selector 自带一组自省字段与缓存管理方法，是排查与测试的抓手。

```ts
// 组合：selector 作另一个 selector 的输入
const selectDoneTodos = createSelector([selectAllTodos], (todos) => todos.filter((t) => t.done));
const selectDoneCount = createSelector([selectDoneTodos], (todos) => todos.length);
// dispatch 只改了一条未完成 todo：selectAllTodos 缓存命中 → 下游两层全部命中
```

| 输出 selector 字段/方法 | 用途 |
| --- | --- |
| `lastResult` | 上一次输出结果引用（判断「到底变没变」） |
| `recomputations` / `resetRecomputations` | 输出函数实际重算次数——记忆化是否生效的直接证据 |
| `dependencyRecomputations` / `resetDependencyRecomputations` | 输入 selector 的重算次数（区分「输入层 miss」与「输出层重算」） |
| `memoizedResultFunc` / `dependencies` / `resultFunc` | 内层缓存函数与依赖清单（测试单测常用） |
| `memoize` / `argsMemoize` | 本实例实际使用的记忆器 |
| `clearCache()` | 清缓存；**两级各一份，完整清理要同时调 `selector.clearCache()` 与 `selector.memoizedResultFunc.clearCache()`**（5.3.0 官方文档明确） |

**边界与代价**：派生链的每一级都是独立的缓存点，链越长「上游引用抖动」被隔离得越好（上层重算不会自动让下游失效——下游看的是引用）；但链上任何一级的输入选择器写了「每次返回新对象」的逻辑，它自己就是失效源头，且失效会沿依赖传播。组合层级建议控制在能一眼看清依赖的深度。

### 2.4 5.x 新能力与版本差异（必考口径）

**结论**：Reselect 5.x 相对 4.x 是一次大改版（与 RTK 2.0 / react-redux 9.0 同一批发布），面试口径必须按 5.x 讲——几个流传最广的旧说法需要修正。

| 能力/口径 | 事实（已对照 release notes 与 v5.3.0 源码核实） |
| --- | --- |
| 默认缓存策略 | 4.x：`defaultMemoize`，**缓存 1 份**；**5.0 起：`weakMapMemoize` 同时作为 `memoize` 与 `argsMemoize` 的默认**，「只缓存一份」从此是 opt-in（`lruMemoize`）而非默认 |
| `defaultMemoize` 更名 | 5.0 起更名为 **`lruMemoize`**（`defaultMemoize` 不再导出） |
| 参数化 selector（re-reselect 的领地） | 社区早期靠 re-reselect 给 `createSelector` 补「多参数各自缓存」；**5.x 不需要它**：`weakMapMemoize` 按全部参数（含 `state`、`ownProps` 的 id）建缓存节点，每组参数独立缓存。注意：**截至 5.3.0，Reselect 没有 `createSelectorWithArgs` 这个导出**（v5.3.0 源码目录无对应文件）——见到该名字的资料请先核对版本 |
| `createSelector.withTypes<RootState>()` | **5.1.0 新增**，预类型化 selector；输入 selector 需以**单数组**传入才能正确推断 |
| `weakMapMemoize.maxSize` | **5.3.0 新增**（代际交换，非 LRU；需同时传 `memoizeOptions` 与 `argsMemoizeOptions`） |
| `autotrackMemoize` | 5.0 alpha 引入的 Proxy 依赖追踪实验品（后改名 `unstable_autotrackMemoize`），**5.3.0 已移除**——旧资料提到它的一律过时 |
| 开发期检查 | `devModeChecks`：`inputStabilityCheck`（同一输入跑两遍输入 selector，结果不同则警告）、`identityFunctionCheck`（输出函数是 `x => x` 时警告，5.1.0 起仅单参时触发）、`cacheSizeCheck`（**5.3.0**）；频率 `'never' \| 'once' \| 'always'`，默认 `'once'` |
| 打包 | 5.0 起 ESM-first（tsup 产物），TS 要求 4.7+ |

**边界与代价**：`weakMapMemoize` 化解了 4.x 时代最大的痛点（列表页每个 id 只有一份缓存的第二个把前一个挤掉），但「无限缓存 + 原始值常驻」把内存责任交给了调用方——长生命周期页面里 id 空间大的 selector，要么配 `maxSize`（5.3.0+），要么在路由切换时 `clearCache()`。

### 2.5 记忆化失效的四大场景

**结论**：记忆化失效几乎都能归到四类，排查顺序固定：先看 selector 实例是不是稳定，再看输入引用是不是抖动。

| 场景 | 机制 | 典型代码 | 修法 |
| --- | --- | --- | --- |
| ① selector 定义在组件体内 | 每次渲染 `createSelector(...)` 都新建实例，缓存恒冷 | `function Comp() { const sel = createSelector([...], ...); const v = useSelector(sel); }` | 提到模块级；确需闭包时 `useMemo(() => createSelector(...), [])`（注意依赖不能含每次变化的值） |
| ② 跨组件未共享同一实例 | N 个组件各自 `createSelector` 同一份逻辑 → N 份缓存、N 次重算，命中率归零 | 每个组件文件里复制粘贴同一份 selector 定义 | **模块级定义一次，多处 import 同一实例**——共享实例是命中率的全部来源 |
| ③ 输入引用抖动 | 输入 selector 每次返回新数组/对象（`Object.values`、`.filter`、`.map` 内联在输入层），下游 memoize 层恒 miss | `createSelector([(s) => Object.values(s.entities)], ...)` | 派生收进输出函数或上游 createSelector；从源头规范化 state 让引用稳定（第 4 章）；或 `resultEqualityCheck: shallowEqual` 兜住输出 |
| ④ 组件卸载重挂导致缓存丢失 | 场景①的变体：实例随组件卸载被 GC，重挂后缓存从零开始 | 路由切换后列表页首帧明显卡顿 | selector 模块级实例化，缓存跨挂载存活；SSR 场景配合 weakMapMemoize（以 state 为键、GC 自动回收，避免 lruMemoize 持旧 state 强引用） |

**边界与代价**：④ 有个反直觉的边界——模块级 selector 的缓存**本来就该**在 store 状态变化后失效，卸载重挂的损失只体现在「相同输入反复出现」的场景（回退导航、tab 往返）。另外 `useMemo` 包 `createSelector` 是权衡而非免费：依赖数组写错同样产生 stale closure（与 [性能优化专题](../react/performance-optimization.md) 3.2 的 useMemo 边界同源），所以默认答案永远是模块级。

**追问：怎么用数据证明记忆化生效了？** 读 `selector.recomputations()`：在 store 不变时连续调用两次，第二次重算数不变 = 命中；dispatch 后重算数 +1 = 输入引用变了。`reselect/src/devModeChecks/` 的 `inputStabilityCheck` 则会在开发期直接警告「同一输入跑出不同引用」的输入 selector——写 selector 时开着它比事后排查便宜得多。

---

## 3. useSelector 优化清单：返回对象的三种正解与订阅策略

### 3.1 默认引用比较与「返回新对象」的坑

**结论**：`useSelector` 默认 `===` 比较 selector 结果，所以「返回字面量对象/数组」的 selector **每次 store 通知都重渲染**——哪怕对象里的每个字段都没变。这是 Redux 重渲染事故的第一名，react-redux 的 `stabilityCheck`（v8.1.0，同输入不同引用）与 `identityFunctionCheck`（v9.0.0，v9 前名 `noopCheck`，整树订阅）两个开发期警告就是冲着它来的（两者默认 `'once'`，可在 `useSelector` 第二参的 `devModeChecks` 里按调用覆盖）。

```tsx
// ❌ 每次返回新对象：store 任何变化都触发本组件重渲染
const { count, text } = useSelector((state: RootState) => ({ count: state.counter.count, text: state.input.text }));

// ❌ 变体：内联 filter/map 每次返回新数组
const doneIds = useSelector((state: RootState) => state.todos.items.filter((t) => t.done).map((t) => t.id));
```

**机制**：这不是 react-redux 的 bug 而是契约——`useSyncExternalStoreWithSelector` 用 `equalityFn`（默认 `refEquality`）判断「要不要重渲染」，新对象引用必不相等。三种正解的本质都是**把比较粒度从「新造的容器」挪回「容器里的值」**。

### 3.2 三种正解的对比与代码

| 方案 | 做法 | 适用 | 成本 |
| --- | --- | --- | --- |
| ① 拆多个 `useSelector` | 各取一个原始值/既有引用 | 字段数量少且来自不同 slice | 零运行时成本，粒度最小（首选） |
| ② `createSelector`（模块级） | 派生计算放进记忆化 selector，输出引用稳定 | 需要派生（filter/map/聚合） | 缓存比较成本；写错输入层会失效（2.5） |
| ③ `useSelector(sel, shallowEqual)` | 第二参传 react-redux 内建 `shallowEqual` | 纯组合无计算、或浅比较语义就够 | 每次通知一次 O(字段数) 浅比较 |

```tsx
import { shallowEqual } from 'react-redux';       // react-redux/src/exports.ts 导出，v9.3.1 确认
import { createSelector } from 'reselect';

// ✅ 方案①：拆细，各自独立比较（字段来自不同 slice、更新频率不同时的最优解）
const count = useSelector((s: RootState) => s.counter.count);
const text = useSelector((s: RootState) => s.input.text);

// ✅ 方案②：派生 + 记忆化（模块级定义！）
const selectDoneItems = createSelector([(s: RootState) => s.todos.items], (items) =>
  items.filter((t) => t.done),
);
const doneItems = useSelector(selectDoneItems);

// ✅ 方案③：就地组合 + 浅比较（无派生计算时的最短路径）
const { count: c, text: t } = useSelector(
  (s: RootState) => ({ count: s.counter.count, text: s.input.text }),
  shallowEqual,
);
```

`shallowEqual` 逐键 `Object.is`，对数组同样有效（键即下标：长度相等且逐项相同即认为相等）——所以方案③也能接「selector 返回数组」的形态。与 Zustand 的 `useShallow`（见 [状态管理专题](../react/state-management.md) 5.1）是同一个思想在两个库里的落地。

### 3.3 什么时候拆 selector 优于浅比较

**结论**：判断顺序是「先看值的来源，再看更新频率的耦合」——浅比较是兜底不是默认，能用①②就不要③。

| 情形 | 推荐 | 理由 |
| --- | --- | --- |
| 各字段来自不同 slice / 更新频率不同 | **拆多个 useSelector** | 浅比较把多个字段捆成一次判断：任一字段变 → 整个组件重渲染；拆开后只有用到变化字段的组件渲染 |
| 需要派生计算（filter/map/sum） | **createSelector** | shallowEqual 只省「比较」，省不了「重算」；记忆化连重算一起省 |
| 字段总是同进同退（同一个 reducer 一起写） | shallowEqual 或单字段皆可 | 捆绑判断与拆分判断等价，选可读性 |
| 返回既有引用（`state.xxx.entities[id]`） | 直接返回，什么都不用加 | 引用稳定免费获得（规范化的红利，见 4.4） |

**边界与代价**：拆 selector 的代价是「一个组件里 N 个订阅点」——每个都是独立订阅、独立比较，N 过大时通知阶段的总开销上升；但这个开销是 O(N) 的纯比较，远小于一次重渲染。真正的反模式是反向的：为了少写几行代码用一个「大对象 selector + shallowEqual」盖住本应拆开的订阅。

### 3.4 高频 action 的订阅策略

**结论**：鼠标移动、拖拽位置这类每帧更新的状态，**第一选择是不进 Redux store**（组件局部 state、ref、或独立轻量 store）；必须进 store 时，用「隔离订阅」把它的影响面压到最小。

| 策略 | 做法 | 适用 |
| --- | --- | --- |
| 不进 store | 指针/动画值放组件 state 或 ref，store 只存低频的「提交结果」 | 绝大多数拖拽、画笔轨迹 |
| 独立 reducerPath | 高频状态单独 slice，全应用只有极少数组件订阅它 | 协同光标、实时位置 |
| dispatch 节流 | `requestAnimationFrame` 合并高频 dispatch | 不得已要进 store 时 |
| 绕过渲染订阅 | `store.subscribe` + selector 手动比对，命中才 setState（本质是手写 `subscribeWithSelector`） | canvas 绘制等不需要 React 渲染的消费方 |

```mermaid
flowchart LR
    E["高频事件（pointermove）"] --> D{"必须让 React 看到？"}
    D -- "否" --> R["ref / canvas 直接消费<br/>（零渲染）"]
    D -- "是，局部" --> L["组件局部 state<br/>（重渲染面 = 该组件）"]
    D -- "是，跨组件" --> S["独立高频 slice + 节流 dispatch<br/>（重渲染面 = 极少数订阅者）"]
    S -.->|"对比"| B["塞进业务主 slice：<br/>每次 move 全部订阅者陪跑（反模式）"]
```

**边界与代价**：`startTransition` 包 dispatch 可以把由此触发的订阅更新降级到低优先级（并发特性，见 [React 19 与并发专题](../react/react19-and-concurrency.md)），但外部 store 更新在提交前会走一致性复查，且降级意味着 UI 短暂显示旧值——只对「允许延迟一帧」的派生展示有用，不能替代隔离。React Compiler 对这类问题无能为力：它自动化的是组件内的值缓存，**store 订阅比较发生在 React 之外**（见 Q4）。

---

## 4. 状态规范化：createEntityAdapter 与引用稳定性

### 4.1 嵌套数据的更新代价：引用树抖动

**结论**：嵌套非规范化结构里更新一条叶子，不可变更新必须沿祖先链逐层新建——整条引用树抖动，所有依赖祖先引用的 selector 与 memo 全部失效。这是「变得少」方向要解决的核心问题。

```ts
// 嵌套结构：更新 todos[2].done
state.items.find((t) => t.id === id);                 // O(n) 定位
{ ...state, items: state.items.map((t) => (t.id === id ? { ...t, done: true } : t)) };
// items 是新数组 → 订阅 items 的所有 selector/组件全部重算/重渲染（哪怕多数条目没变）
```

| 维度 | 嵌套结构 | 规范化结构 |
| --- | --- | --- |
| 定位一条数据 | O(n) find | O(1) `entities[id]` |
| 更新一条的引用代价 | 祖先链全部新引用 | 仅 `entities` 字典 + 该条 entity 新引用 |
| 派生列表的重算范围 | 整个数组重 filter/map | ids 不变时只需重新 map（且行级引用稳定让 memo 兜底） |
| 按 id 订阅 | 无法稳定实现 | `selectById` 天然支持 |

### 4.2 规范化 shape 与结构性收益

**结论**：规范化就是把数据库的主键表搬进前端——每个实体类型一套 `{ ids: EntityId[], entities: Record<EntityId, T> }`，关联字段存 id 而不是内嵌对象。收益是结构性的：更新局部化（引用变化只发生在被改的条目与它的字典）、定位 O(1)、按 id 细粒度订阅成为可能。

```ts
// 规范化 shape（createEntityAdapter 生成的初始状态就是这个形状）
{
  ids: ['t1', 't2', 't3'],                    // 顺序数组（sortComparer 存在时保持有序）
  entities: {                                  // id → 实体对象的字典
    t1: { id: 't1', title: '写周报', done: false },
    t2: { id: 't2', title: '过评审', done: true },
  },
}
```

**机制**：规范化把「数据」与「顺序」拆成两个字段——`entities` 负责存取与引用稳定性，`ids` 负责顺序（渲染列表时 `ids.map(id => entities[id])`）。这条拆分正是 4.4 引用分析的前提：字典和数组的变化节奏不同，分开存才能让「只改一条」时 `ids` 引用不动。

### 4.3 createEntityAdapter 深拆：API 速查与语义

**结论**：`createEntityAdapter` 为一个实体类型生成一整套 CRUD reducer 与记忆化 selector，省掉手写规范化样板。它是「函数工厂」不是「类实例」：传入 `selectId`/`sortComparer` 配置，返回的 adapter 对象上挂着初始状态工厂、CRUD 方法与 selector 工厂。

```ts
import { createEntityAdapter } from '@reduxjs/toolkit';

const booksAdapter = createEntityAdapter<Book>({
  selectId: (book) => book.bookId,                        // 默认 entity => entity.id，非 id 字段必须显式给
  sortComparer: (a, b) => a.title.localeCompare(b.title), // 提供 → ids 保持有序；不提供 → ids 无顺序保证
});

const booksSlice = createSlice({
  name: 'books',
  initialState: booksAdapter.getInitialState({ loading: 'idle' }), // 额外字段直接并入初始状态
  reducers: {
    bookAdded: booksAdapter.addOne,          // 方法可直接当 case reducer（接受值或 PayloadAction）
    bookUpdated: booksAdapter.updateOne,
  },
});
```

| API | 语义 | 对现有数据的影响 |
| --- | --- | --- |
| `addOne` / `addMany` | 新增；**id 已存在则跳过** | ids + entities 新引用；已存在条目不动 |
| `setOne` / `setMany` | 新增或**整体替换**（旧对象上不存在于新值的字段会被丢掉） | 被替换条目引用变为传入的新对象 |
| `setAll` | 用传入集合**替换全部** | ids、entities 全新 |
| `upsertOne` / `upsertMany` | 存在则**浅合并**，不存在则新增 | 被更新条目新引用（浅合并语义） |
| `updateOne` / `updateMany` | 按 `{ id, changes }` **浅更新**；同 id 多条更新后者覆盖；id 不存在静默忽略 | 仅该条新引用；嵌套字段是整体替换而非深合并 |
| `removeOne` / `removeMany` / `removeAll` | 删除（`removeMany` 也接受 `{ where }` 按字段严格相等过滤） | 字典与 ids 缩减，其余条目引用不变 |
| `getInitialState(extra?)` | 返回 `{ ids: [], entities: {} }`，可并入额外字段、可预填实体 | — |
| `getSelectors(selectState?)` | 生成 selector 系列（4.4） | — |

（完整行为以官方 API 文档为准；`selectByIds`、`removeMany({ where })` 已核实存在于 RTK v2.16.0 tag 源码，官方文档页未标引入版本——低版本 RTK 使用前请查 changelog。）

**机制**（源码锚点，`@reduxjs/toolkit/src/entities/create_adapter.ts#createEntityAdapter`，v2.16.0）：`createEntityAdapter` 按 `sortComparer` 是否提供，从 `sorted_state_adapter.ts` / `unsorted_state_adapter.ts` 组装出对应的 CRUD 实现，再合并 `entity_state.ts` 的初始状态工厂与 `state_selectors.ts` 的 selector 工厂。**注意版本差异：大量旧资料把源码锚点写成 `entities/createEntityAdapter.ts` 单文件——2.16.0 已拆分为上述多文件布局**。CRUD 方法内部检测传入 state 是否为 Immer Draft：是则保持可变写法（在 reducer 里用），否则经 Immer `createNextState` 产出不可变快照（在 reducer 外直接当更新工具用）。**排序只在 CRUD 更新时应用**，直接改 `state.ids` 不会触发重排。

**边界与代价**：三条官方明确的使用边界——只接受 plain object（不收类实例）、id 必须是 string/number、`updateOne` 是**浅**更新（`changes` 里嵌套对象会整体替换该子树），所以嵌套实体要做二级规范化。TS 下每个实体类型要单独调一次 `createEntityAdapter`（泛型推断不可复用实例）。

### 4.4 getSelectors：从适配器到 createSelector 系列

**结论**：`getSelectors()` 生成五个基础 selector + `selectByIds`（较新加入，见下方核实说明），全部基于 Reselect `createSelector`（默认 RTK 的 `createDraftSafeSelector`，可在 reducer 内安全处理 Draft）；传全局状态选择器则生成「globalized」版，不传则生成以实体状态为入参的「unglobalized」版。

| selector | 签名 | 返回 | 引用特征 |
| --- | --- | --- | --- |
| `selectIds` | `(state) => ids` | `ids` 数组 | 直接返回 `state.ids` 既有引用 |
| `selectEntities` | `(state) => entities` | 字典 | 直接返回 `state.entities` 既有引用 |
| `selectAll` | `(state) => T[]` | 按 ids 顺序的实体数组 | **每次 ids 或 entities 变化重算出新数组**（必要成本） |
| `selectTotal` | `(state) => number` | 实体数 | 原始值，天然稳定 |
| `selectById` | `(state, id) => T \| undefined` | 单条 | 返回字典里的**既有引用** |
| `selectByIds` | `(state, ids) => T[]` | 按 ids 顺序取子集 | 记忆化：ids 数组与 entities 未变则返回同一结果数组 |

```ts
// globalized：吃整棵 state（组件里最常用）
const booksSelectors = booksAdapter.getSelectors((state: RootState) => state.books);
// unglobalized：吃实体状态本身（组合进别的 createSelector 时更灵活）
const booksSelectorsLocal = booksAdapter.getSelectors();

// 换记忆器（如统一 weakMapMemoize 策略）
const createWeakMapDraftSafeSelector = createDraftSafeSelectorCreator(weakMapMemoize);
const selectors = booksAdapter.getSelectors((s: RootState) => s.books, { createSelector: createWeakMapDraftSafeSelector });
```

### 4.5 更新一条 entity 时，引用到底怎么变

**结论**：`updateOne` 的引用变化被规范化 shape 压缩到最小——「`entities` 字典新引用 + 该条 entity 新引用，其他条目与 `ids` 引用不变」（unsorted 情况；有 `sortComparer` 且顺序受影响时 `ids` 可能重排出新引用）。这条引用结构是下游全部优化能成立的地基。

```mermaid
flowchart LR
    subgraph AFTER["dispatch updateOne(state, { id: 'b', changes: { done: true } }) 之后"]
        S["state.books<br/>（新引用）"] --> I["ids: ['a','b','c']<br/>（引用不变）"]
        S --> E["entities<br/>（新引用）"]
        E --> A["a → objA₀（引用不变）"]
        E --> B["b → objB₁（新引用）"]
        E --> C["c → objC₀（引用不变）"]
    end
    I --> S1["selectIds：引用相等 → 订阅组件不渲染"]
    B --> S2["selectById('b')：结果新引用 → Row b 重渲染"]
    A --> S3["selectById('a')：重跑后结果引用不变 → Row a 不渲染"]
    C --> S4["Row c 拿 objC₀ 作 prop + memo → 不渲染"]
```

**机制**：把 4.5 图与第 2、3 章手段串起来看完整的收益链——

1. `useSelector(booksSelectors.selectIds)`：`ids` 引用不变 → 不重渲染；
2. `useSelector((s) => booksSelectors.selectById(s, id))`：`weakMapMemoize` 按 `(state, id)` 建缓存节点，更新 `b` 后未变的 `a`、`c` 重跑输入层后返回**同一实体引用** → 输出引用相等 → 不重渲染；
3. `selectAll`：`entities` 引用变了，重算出**新数组**——这是必要重渲染（列表数据确实变了）；但列表行组件若用 `React.memo` + 整条 entity 作 prop，未变的行因实体引用不变被 bailout（[性能优化专题](../react/performance-optimization.md) 3.1）；
4. 任何 `createSelector([selectEntities], ...)` 的派生：输入引用变了会重算一次——规范化不能消灭必要的重算，它消灭的是**不必要的**重算与**过大范围**的重渲染。

**边界与代价**：结构性收益有两个前提——下游比较都建立在引用上（谁 mutate 谁破坏一切，见 [状态管理专题](../react/state-management.md) 4.5），以及派生 selector 的输入层选择的是「既有引用」而不是自己 `map/filter` 出来的临时数组（否则回到 2.5 场景③）。

### 4.6 什么时候不需要规范化

**结论**：规范化不是信仰，它有真实的心智与维护成本；小状态、无跨实体关联、无按 id 订阅需求时，普通嵌套结构 + createSelector 足够。

| 信号 | 判断 |
| --- | --- |
| 状态就是个标量/小对象（UI 偏好、开关） | 不需要，规范化是负收益 |
| 列表永远整体渲染、没有「更新一条」的高频路径 | 收益有限，可不做 |
| 存在跨实体关联（评论属于文章、文章属于用户）且按 id 更新 | **做**——这正是 RTK 官方 style guide 推荐「normalize state」的场景 |
| server state 也想规范化 | RTK Query 只按 endpoint+参数缓存、不做跨 endpoint 实体合并，实体级规范化要自己落到 slice（见 [RTK Query 专题](rtk-query-and-server-state.md)） |

**代价账**：两份结构（ids/entities）必须靠 adapter 方法同步，绕开方法直接改字典就会破坏不变量；`sortComparer` 让每次增删改多一次 O(log n) 定位 + O(n) 拼接（大列表有序插入的真实成本）；团队里每个人都要理解「为什么改状态要过 adapter」。反过来说，一旦数据有主键、有更新、有关联，这三笔成本都会被「引用稳定性 + O(1) 定位」的收益覆盖。

---

## 5. 重渲染排查方法论与常见事故清单

### 5.1 工具链分工

**结论**：Redux 侧排查是三方交叉定位：Profiler 回答「谁渲染了、为什么」，DevTools 回答「哪个 slice 的哪个字段变了」，两套 devModeChecks 回答「selector 写错了什么」。

| 工具 | 回答的问题 | 关键用法 |
| --- | --- | --- |
| React DevTools Profiler | 哪个组件因什么重渲染 | 「Why did this render?」直接给出原因（state 变化 / 父渲染 / Context / store 订阅）；机制与 `<Profiler>` API 见 [性能优化专题](../react/performance-optimization.md) 1.2 |
| Redux DevTools | dispatch 了什么、state diff 在哪 | State 视图的 diff 树逐字段标红，直接定位「哪个 slice 的哪个字段」变了——比猜快得多 |
| react-redux `devModeChecks` | selector 是不是在制造重渲染 | `stabilityCheck`（同输入不同引用）、`identityFunctionCheck`（`state => state` 整树订阅）默认 `'once'`，console.warn 即证据 |
| reselect `devModeChecks` | 输入层/缓存层的问题 | `inputStabilityCheck`（输入 selector 引用抖动）、`cacheSizeCheck`（5.3.0，同参数缓存累积 1000+） |

### 5.2 排查流程

```mermaid
flowchart TD
    A["交互卡顿 / 疑似过度重渲染"] --> B["Profiler 录制，锁定重渲染组件"]
    B --> C["该组件的 useSelector 是哪几个？各选什么？"]
    C --> D["Redux DevTools 找到对应 action 的 state diff：<br/>哪个 slice 的哪个字段变了"]
    D --> E{"selector 选的切片与 diff 字段相关吗？"}
    E -- "无关 → 粒度问题" --> F["选得准：拆细 / createSelector / shallowEqual（第 3 章）"]
    E -- "相关但范围过大" --> G["变得少：规范化 + adapter 更新（第 4 章）"]
    E -- "相关且必要" --> H["不是 bug：确认提交成本，<br/>必要时 memo 行组件 / 虚拟列表"]
    F & G --> I["复测：recomputations 不再增长、<br/>Profiler 重渲染面收缩"]
```

### 5.3 常见事故清单

| # | 事故 | 症状 | 修法（章节） |
| --- | --- | --- | --- |
| 1 | `state => state` 整树订阅 | 任何 dispatch 都重渲染该组件；`identityFunctionCheck` 警告 | 收窄 selector（3.1） |
| 2 | selector 返回新对象/新数组 | 无关 dispatch 也重渲染；`stabilityCheck` 警告 | 三种正解（3.2） |
| 3 | entity id/派生数组参与上游输入导致全列表重算 | 改一条，整列表 selector 重算 | 派生下沉、输入选既有引用（2.5③、4.4） |
| 4 | 高频 action 无隔离 | 拖拽/输入期间大面积重渲染 | 不进 store 或独立 slice + 节流（3.4） |
| 5 | 组件体内 `createSelector` / 每渲染新建 selector | 记忆化永远不命中，recomputations 飞涨 | 模块级定义（2.5①②） |
| 6 | 深嵌套结构手写展开更新 | 改一条叶子，多个无关组件跟着渲染 | 规范化（4.1~4.3） |
| 7 | 直接 mutate（绕过不可变更新） | 反向事故：该更新的不更新 | RTK + Immer 与 adapter 方法约束（4.3） |

---

## 6. 工程组织：slice 划分、selector 分层与代码分割

### 6.1 slice 按 feature 划分，不按 action type

**结论**：slice 的划分单位是业务特性（feature），不是动作种类或状态类型——`features/cart` 的 slice 拥有购物车的全部状态、action 与 selector，而不是全局一个 `entitiesSlice`、一个 `uiSlice` 各管一类 action。按 feature 划分让「一次业务变更的引用变化范围」与「代码组织边界」重合，性能优化的思考单元（哪个 slice 会抖动、谁订阅它）才落得下去。

### 6.2 目录结构与 selector 分层

**结论**：selector 独立成文件、按「实体层 → 派生层」组织；组件只 import selector，不内联写复杂逻辑。

```text
features/orders/
├── slice.ts        # createSlice + adapter 初始状态 + reducers
├── selectors.ts    # 模块级：adapter.getSelectors + 派生 createSelector
├── api.ts          # RTK Query endpoints（数据获取不进 slice，见 rtk-query-and-server-state.md）
└── components/     # 组件只 useSelector(selectors.xxx)
```

```ts
// selectors.ts 的分层写法
const ordersSelectors = ordersAdapter.getSelectors((s: RootState) => s.orders);

// 实体层：直接复用 adapter 产物
export const selectAllOrders = ordersSelectors.selectAll;
export const selectOrderById = ordersSelectors.selectById;

// 派生层：组合实体层 selector，模块级、可测试
export const selectPendingOrdersTotal = createSelector(
  [selectAllOrders],
  (orders) => orders.filter((o) => o.status === 'pending').reduce((sum, o) => sum + o.amount, 0),
);
```

### 6.3 跨 slice 数据组合只在 selector 层做

**结论**：两个 slice 的数据要一起展示（购物车 × 商品目录、订单 × 用户信息），组合逻辑放在 selector 层——输入 selector 分别读两个 slice，输出函数合并；**reducer 层不做数据复制**（把 A slice 的数据冗余写进 B）。

```ts
export const selectCartWithProducts = createSelector(
  [(s: RootState) => s.cart.items,           // slice A
   (s: RootState) => s.catalog.entities],    // slice B
  (items, catalogEntities) =>
    items.map((item) => ({ ...item, product: catalogEntities[item.productId] })),
);
```

**机制与边界**：reducer 层监听其他 slice 的 action（`extraReducers`）是合法的弱耦合——「响应事件」与「组合数据」是两件事，前者归 reducer、后者归 selector。冗余写入 reducer 的代价是双写一致性（漏一处就脏数据）与引用抖动放大（源数据更新必须同步改副本）；selector 层组合的代价是每次输出函数重算时合并一次（有记忆化兜底，只在任一输入变化时发生）。两条路都通时默认 selector 层。

### 6.4 代码分割与动态注入：combineSlices + inject

**结论**：RTK 2.0 起 `combineSlices` 支持运行时注入 reducer——静态 slice 先合并，重组件路由懒加载时再 `.inject()` 对应 slice，让状态树的代码也跟着路由分包。这是「slice 按 feature 划分」在构建产物维度的直接兑现。

```ts
// slices/index.ts：静态部分 + 预留懒加载类型
export const rootReducer = combineSlices(counterSlice, catalogApi)
  .withLazyLoadedSlices<LazyLoadedSlices>();   // 懒加载 slice 的类型声明合并处

export type RootState = ReturnType<typeof rootReducer>;

// store.ts
export const store = configureStore({ reducer: rootReducer });

// 路由级懒加载
import('features/reports/slice').then(({ reportsSlice }) => {
  rootReducer.inject(reportsSlice);   // 注入；下一次 dispatch 后 state 才出现该字段
});
```

**机制与边界**（官方 API 文档已核实；`combineSlices`/`.inject()`/`withLazyLoadedSlices` 为 RTK 2.0.0 引入，slice 侧的 `.injectInto` 与 slice 自带 `selectors` 为后续版本加入、确切版本号未核实）：`inject` 只把 reducer 加入合并表并返回更新后的 reducer，**不 dispatch action**，注入 slice 的 state 要到下一次 dispatch 才在 store 里出现——期间 selector 读到 `undefined`。配套两个工具：`rootReducer.selector(fn)` 用 Proxy 包一层，让未注入 slice 的读取回退到其初始状态；injected slice 的 `slice.selectors` 同样会以初始状态兜底。默认不允许覆盖已注入的 `reducerPath`（热更新场景传 `overrideExisting: true`）。selector 侧配合：懒加载 slice 的派生 selector 要容忍 `state.reports` 为 undefined 的窗口期。

---

## 7. 高频追问集

**Q1：createSelector 为什么默认只缓存一份输入？**
期望答案：先修版本口径——这只对 4.x 成立（`defaultMemoize`/今 `lruMemoize` 默认 `maxSize: 1`，多组参数互相覆盖，列表页按 id 取数时命中率崩塌，社区为此发明了 re-reselect）；**5.0 起默认记忆器是 `weakMapMemoize`**，按全部参数的引用链建缓存树，有效无限缓存、每组 `(state, id)` 独立命中，对象参数随 GC 回收。5.x 里「只缓存一份」反而是 opt-in：`lruMemoize` + `maxSize`，适合参数组合固定、想显式控制内存的场景；`weakMapMemoize` 的 `maxSize`（5.3.0+）用于封顶原始值参数的常驻结果。

**Q2：规范化后组件怎么只订阅单条 entity？selectById 与 ownProps 有什么坑？**
期望答案：`adapter.getSelectors()` 的 `selectById` 签名是 `(state, id) => T`，组件里 `useSelector((state) => booksSelectors.selectById(state, id))`，id 来自组件 props。坑在「重新创建 selector 的闭包」：如果为了绑定 id 在组件体内 `createSelector([(s) => s.books.entities], (e) => e[id])`，每次渲染新建实例、缓存恒冷——正确做法是**直接用模块级 adapter selector**（`weakMapMemoize` 按 `(state, id)` 各建缓存节点，天然支持多 id 并存，闭包里只包一层薄转发不影响缓存）；确需工厂时 `useMemo(() => makeSelectById(id), [id])` 让实例随 id 变化才重建。另外更新其他 entity 时本条返回同一引用、组件不渲染，这正是规范化的结构性收益（4.5）。

**Q3：shallowEqual 和 createSelector，先想哪个？**
期望答案：先问「selector 返回的是不是 store 里的既有引用」——是就直接返回，零成本（规范化让 `entities[id]` 这类路径天然满足）；需要派生计算选 `createSelector`（它同时解决「重算」与「新引用」）；纯组合、无计算、字段总是同进同退，才用 `shallowEqual` 兜底。浅比较不解决重算、记忆化不解决「字段来自不同更新源」的捆绑判断——三者的适用域不重叠，按这个顺序排除比背口诀可靠。

**Q4：React Compiler 时代，这些优化还剩多少必要？**
期望答案：Compiler 自动化的是「组件内值与 props 的缓存」（等价自动 memo/useMemo，见 [性能优化专题](../react/performance-optimization.md) 第 7 章），它**不改变 store 订阅模型**：`useSelector` 的比较发生在 React 之外的订阅回调与 `useSyncExternalStoreWithSelector` 内部，selector 返回新对象时 Compiler 的缓存槽救不了——比较的对象每次都是新造的，`equalityFn` 照样判不等。所以仍然必要的是：selector 粒度与引用稳定性（第 2、3 章）、state shape 规范化（第 4 章）、高频 action 隔离（3.4）；被 Compiler 大幅吸收的只是「子组件 memo 包裹、props 引用稳定化」这层手活。结论与 React 侧一致：Compiler 代替「写缓存」，不代替「设计数据流」。

**Q5：RTK Query 的缓存要参与规范化吗？**
期望答案：RTK Query 按 endpoint + 参数缓存响应，不做跨 endpoint 的实体级合并与去重；两个 endpoint 各自持有同一实体的副本是常态。需要实体级一致性的数据把「真相」落在自己的规范化 slice（adapter）里，RTK Query 只管拉取与失效（`invalidatesTags`），或经 `onCacheEntryAdded`/`transformResponse` 把结果写入 adapter——两个世界的桥接见 [RTK Query 专题](rtk-query-and-server-state.md)。

---

## 8. 参考资料

**官方文档**

- Reselect API（现并入 Redux 文档站，reselect.js.org 301 重定向至此）：<https://redux.js.org/reselect/api/createSelector>、[weakMapMemoize](https://redux.js.org/reselect/api/weakMapMemoize)、[lruMemoize](https://redux.js.org/reselect/api/lruMemoize)、[createStructuredSelector](https://redux.js.org/reselect/api/createStructuredSelector)
- Reselect 使用指南（记忆化失效与参数化 selector 模式）：<https://redux.js.org/reselect/usage/usage-guide>
- Redux Toolkit · createEntityAdapter：<https://redux.js.org/toolkit/api/createEntityAdapter>（原 redux-toolkit.js.org 301 重定向至此）
- Redux Toolkit · combineSlices 与懒加载：<https://redux.js.org/toolkit/api/combineSlices>
- Redux style guide · 派生数据与规范化：<https://redux.js.org/style-guide/>
- React-Redux hooks API：<https://react-redux.js.org/api/hooks>（useSelector 引用比较与 equalityFn 口径）
- React DevTools Profiler 与「Why did this render?」：<https://react.dev/reference/react/profiler>、<https://react.dev/learn/debugging-react-state>

**源码锚点**（以对应 tag 为准）

- reselect `v5.3.0`：
  - `reselect/src/createSelectorCreator.ts`（createSelector 两级记忆化的组装与 options 处理）
  - `reselect/src/weakMapMemoize.ts#weakMapMemoize`（WeakMap 节点树 + 原始值 Map + WeakRef/StrongRef 回退；`maxSize` 标注 `@since 5.3.0`）
  - `reselect/src/lruMemoize.ts`（LRU 记忆器，4.x `defaultMemoize` 的更名后继）
  - `reselect/src/createStructuredSelector.ts`、`reselect/src/devModeChecks/`（inputStabilityCheck / identityFunctionCheck / cacheSizeCheck）
  - 注意：5.x 无 `createSelectorWithArgs`、`autotrackMemoize`（后者 5.3.0 已移除）
- redux-toolkit `v2.16.0`：
  - `@reduxjs/toolkit/src/entities/create_adapter.ts#createEntityAdapter`（旧版单文件 `createEntityAdapter.ts` 已拆分）
  - `@reduxjs/toolkit/src/entities/unsorted_state_adapter.ts` / `sorted_state_adapter.ts`（两套 CRUD 实现，按 `sortComparer` 选择）
  - `@reduxjs/toolkit/src/entities/state_selectors.ts`（getSelectors 生成的 selector 系列）、`entity_state.ts`（getInitialState 工厂）
- react-redux `v9.3.1`：
  - `react-redux/src/hooks/useSelector.ts#useSelector`（`useSyncExternalStoreWithSelector`、默认 `refEquality`、第二参函数或 `{ equalityFn, devModeChecks }`、`stabilityCheck`/`identityFunctionCheck` 默认 `'once'`）
  - `react-redux/src/exports.ts`（`shallowEqual` 与 hooks 的公开导出面）

**兄弟专题**

- [Redux 常见面试题总结](summary.md) · [核心原理与 Store](core-principles-and-store.md) · [React-Redux 绑定机制](react-redux-binding.md) · [Redux Toolkit 深入](redux-toolkit-deep-dive.md) · [RTK Query 与服务端状态](rtk-query-and-server-state.md)
- [React 状态管理与选型](../react/state-management.md)（4.3 useSelector 重渲染基础表）· [React 性能优化](../react/performance-optimization.md)（memo/Profiler 机制）

---

## 附：一页速记

**渲染模型**
1. 重渲染面 = 组件数 × selector 结果变化率；store 通知是广播，`useSelector` 结果引用没变就不渲染（默认 `===`）。
2. 两个优化方向：选得准（selector 粒度与记忆化）、变得少（state shape 规范化）。
3. `useSelector` 不管父渲染连带与自身 state——那是 `React.memo` 的领地。

**Reselect 5.x**
4. 两级记忆化：`argsMemoize`（按参数）+ `memoize`（按输入结果）；5.0 起默认都是 `weakMapMemoize`。
5. 版本口径：4.x 默认缓存 1 份（`defaultMemoize`）；5.0 更名 `lruMemoize` 且默认换 `weakMapMemoize`（无限缓存、GC 回收）；`withTypes` 5.1.0；`weakMapMemoize.maxSize` 与 `cacheSizeCheck` 5.3.0；`autotrackMemoize` 已移除；**没有 `createSelectorWithArgs`**。
6. 记忆化失效四场景：组件体内新建实例、跨组件不共享实例、输入引用抖动、卸载重挂缓存丢失——修法都是「模块级定义 + 输入选既有引用」。
7. 排证工具：`recomputations()` 计数、`inputStabilityCheck`、`clearCache()` 要清两层。

**useSelector 清单**
8. 返回新对象必重渲染；三种正解：拆多个 useSelector（首选）→ createSelector（有派生）→ shallowEqual（纯组合）。
9. 拆优于浅比较的场景：字段来自不同 slice/更新频率不同；浅比较不省重算。
10. 高频 action：不进 store > 独立 slice + 节流 > 绕过渲染订阅；React Compiler 帮不上 store 订阅比较。

**规范化**
11. 嵌套更新抖动整条祖先链引用；规范化 shape `{ ids, entities }` 把更新压缩到「字典 + 该条」。
12. adapter CRUD 口径：add 跳过已存在、set 整体替换、upsert 浅合并、update 浅更新（嵌套字段整体替换）、排序只在 CRUD 时应用。
13. `updateOne` 后：entities 字典与该条是新引用，其他条目与 ids 引用不变——selectById 订阅单条、行级 memo 兜底由此成立。
14. `getSelectors` 全部基于 createSelector；`selectById(state, id)` 直接用 adapter 产物，别在组件体内再包 createSelector。
15. 不需要规范化的信号：小状态、无跨实体关联、无按 id 更新路径——心智成本也是成本。

**排查与工程**
16. 三方交叉：Profiler「谁渲染为什么」+ DevTools state diff「哪个字段变了」+ devModeChecks「selector 哪里写错」。
17. slice 按 feature 划分；selector 独立分层（实体层/派生层）；跨 slice 组合只在 selector 层，不冗余进 reducer。
18. `combineSlices` + `inject`（RTK 2.0）做路由级懒加载：注入后下次 dispatch 才挂载 state，selector 要容忍 undefined 窗口。

**一句话**
> Redux 的性能题只有两问：selector 会不会在新引用上失守（Reselect 三正解），state 会不会把一次变更放大成一次全树抖动（规范化）——前者靠记忆化的纪律，后者靠数据建模的眼光。
