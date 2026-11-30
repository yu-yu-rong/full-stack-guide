# Diff 策略与 Key：列表更新为什么需要 Key

> 一句话概括：React 把「两棵树如何以最小代价互变」这个理论上的 O(n³) 难题，压缩成三条 O(n) 的启发式假设——类型不同就重建、类型相同就复用、同级靠 key 认人；key 因此不是性能装饰，而是 reconcile 的「身份证」——key 用错（index、随机值）不是慢一点的问题，而是组件状态整体错位的数据事故。

预计阅读时间：大约 55 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 React 19.3 为基线：diff 启发式与 reconcile 语义在 React 16~19 之间保持稳定（React 16 的 Fiber 重写更换的是调度架构，不是 diff 规则），涉及版本差异单独注明。源码锚点用 `文件名#函数名`，对应 GitHub 仓库 `packages/react-reconciler/src/`；一个容易踩的阅读细节：`ReactChildFiber.js` 里的 reconcile 函数**全部是 `createChildReconciler` 闭包内的嵌套函数**，不是顶层导出。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.2、2.1~2.2、4.1~4.3、7（Q1~Q5） | 三条假设是什么、key 怎么给、index/随机 key 两个反例 |
| 中级（1~3 年） | 全部，重点 2.3、3、5.1 | 单/多节点 reconcile 源码、两轮循环、lastPlacedIndex 判定 |
| 高级（3 年+） | 2.5、3.4~3.5、5、6 | 移动判定的不对称与最坏情形、bailout 链、状态保住的三种方案 |
| 选型/架构 | 1.1、5.3、6、8 | 复杂度取舍、React 与 Vue diff 的工程差异、大列表结论 |

目录：

1. 三条启发式假设：O(n³) 怎么降成 O(n)
2. 单节点 reconcile：同 type 复用、异 type 重建
3. 多节点 reconcile：两轮循环与 lastPlacedIndex
4. key 的作用与三个反例
5. diff 与性能：bailout、引用稳定与 key 重置状态
6. React diff vs Vue 双端 diff
7. 高频追问集
8. 参考资料

---

## 1. 三条启发式假设：O(n³) 怎么降成 O(n)

### 1.1 理论代价：完美 diff 是树编辑距离问题

**结论**：把「旧树 → 新树」的最小操作序列精确求出来，是经典的树编辑距离（tree edit distance）问题，React 官方给出的量级是 **O(n³)**：1000 个元素约十亿次比较，完全不可接受。所以 React 放弃「最优解」，改用基于假设的启发式 O(n) 算法。由此推出本文最重要的一个推论：**React 的 diff 只保证正确，不保证最小**——它给出的操作集可能比理论最优多（第 3.4 节有一个需要 2 次移动、最优只要 1 次的具体例子）。

官方 legacy 文档的原文（[Reconciliation](https://legacy.reactjs.org/docs/reconciliation.html)）：

> "the state of the art algorithms have a complexity in the order of O(n3) where n is the number of elements in the tree"
>
> "Instead, React implements a heuristic O(n) algorithm based on two assumptions"

**边界**：reconcile 算法官方明确说是「实现细节」——"the reconciliation algorithm is an implementation detail"。面试里引用复杂度结论时补上这句，能体现「知道这是工程取舍而非数学保证」。

### 1.2 三条假设

官方文档写的是**两条假设**；中文面试圈常总结为「三大策略」，其中第三条（同级列表）是第二条的展开。对照如下：

| # | 假设/策略 | 官方表述（摘译） | 本文落点 |
| --- | --- | --- | --- |
| 1 | 类型不同 → 卸载旧树、重建新树 | "Two elements of different types will produce different trees."；"React will tear down the old tree and build the new tree from scratch." | 第 2 章 |
| 2 | 类型相同 → 复用实例与 DOM，只更新变化部分 | DOM 元素："keeps the same underlying DOM node, and only updates the changed attributes"；组件元素："the instance stays the same, so that state is maintained across renders" | 第 2 章 |
| 3 | 同级 children 按位置顺序比较，key 提供跨渲染身份 | "When children have keys, React uses the key to match children in the original tree with children in the subsequent tree." | 第 3、4 章 |

**边界与代价**：每条假设都有被无意击穿的方式——

| 假设 | 隐含前提 | 被击穿的典型场景 | 后果 |
| --- | --- | --- | --- |
| 1 | 「type 不同 = 业务上就是不同东西」 | 组件定义在 render 函数内部，每次都是新的函数引用 | 看起来没变的组件每帧重建，state 全丢（见 2.5） |
| 2 | 「type 相同 = 可以复用」 | type 相同但 key 不同（列表里换行） | 仍然重建：key 先于 type 判定（见 2.2） |
| 3 | 「开发者会给会移动的子项稳定 key」 | 不给 key，或给 index/随机值 | 退化成 index 比较，状态错位或整树重建（见 4.2、4.3） |

**追问：为什么 type 不同就要整个重建，而不是逐属性修补？** 这是假设 1 的代价换收益：如果允许跨类型修补，diff 就要比较「不同形状的树」，复杂度回到接近一般树匹配；而「同 type 才可比」让每一层的比较都限制在同构子树之间，整棵树的 diff 才是 O(n)。应用层的对应纪律是：不要让一个组件的 type 意外变化（见 2.5）。

### 1.3 推论：子树不跨层移动

**结论**：diff 只发生在**同层**之间。一个子树想从 A 层挪到 B 层，React 不会「移动」它，而是 A 层卸载、B 层新建——组件实例、hook 状态、DOM 节点全部重来。

官方原话：

> "In the current implementation, you can express the fact that a subtree has been moved amongst its siblings, but you cannot tell that it has moved somewhere else. The algorithm will rerender that full subtree."

```jsx
// 旧结构：<div><section><Counter /></section></div>
// 新结构：<div><Counter /></div>
// Counter 的父节点从 section 变成 div → 整个 Counter 卸载重建，输入、滚动、草稿全丢
```

**实践**：「重构时多包了一层 div」是线上「输入框莫名失焦、子组件 state 丢失」的高频根因。排查方向：层壳保持稳定；确实要挪层级又想保状态时，靠重构结构而不是靠 key——key 只在兄弟间比较，救不了跨层移动（见 4.1）。

---

## 2. 单节点 reconcile：同 type 复用、异 type 重建

### 2.1 判定路径总览

**结论**：单节点（子位置上只有一个 element，如 `<div><Card /></div>`）的 reconcile 是「key 先行、type 收口」：key 不等就在旧链表里继续找；key 相等但 type 不等，删掉剩余旧链再新建；两者都相等才复用。

入口在 beginWork 阶段：`reconcileChildren` 分两个出口（锚点 `ReactChildFiber.js#reconcileChildFibers`）：

```js
// ReactChildFiber.js（导出，简化）
export const reconcileChildFibers: ChildReconciler = createChildReconciler(true);  // 更新：记录增删改 flags
export const mountChildFibers: ChildReconciler    = createChildReconciler(false);  // 首挂：不记录（整棵树都是新的）
```

`shouldTrackSideEffects` 这个布尔决定了「复用/新建」要不要产生副作用标记——首挂时整棵树都是新的，不需要 Placement/删除标记，这是源码层的第一条快路径。

```mermaid
flowchart TD
    A["reconcileSingleElement<br/>新 element + 旧 children 链表"] --> B{"child.key === key ?"}
    B -- "不等" --> C["deleteChild(child)<br/>删当前这个，继续看下一个兄弟"] --> B
    B -- "相等" --> D{"type 匹配？"}
    D -- "匹配" --> E["useFiber(child, element.props)<br/>复用旧 fiber（双缓冲克隆）"]
    D -- "不匹配" --> F["deleteRemainingChildren(child)<br/>删掉该节点起的整条旧链，break"]
    E --> G["新 fiber 进入 beginWork"]
    F --> H["createFiberFromElement<br/>新建 fiber"]
```

### 2.2 源码：key 先行、type 收口

`ReactChildFiber.js#reconcileSingleElement` 的判定骨架（保留真实条件，省略 DEV 提示与 `_debugOwner` 等调试字段）：

```js
// ReactChildFiber.js#reconcileSingleElement（简化）
while (child !== null) {
  if (child.key === key) {
    if (elementType === REACT_FRAGMENT_TYPE) {
      if (child.tag === Fragment) {
        // fragment 对 fragment：复用
      }
      // ...不匹配则走下面的 deleteRemainingChildren + break
    } else if (
      child.elementType === elementType ||
      (__DEV__ ? isCompatibleFamilyForHotReloading(child, element) : false) ||
      (typeof elementType === 'object' && elementType.$$typeof === REACT_LAZY_TYPE
        && resolveLazy(elementType) === child.type)
    ) {
      // key 与 type 都匹配：复用旧 fiber
      const existing = useFiber(child, element.props);
      existing.return = returnFiber;
      return existing;
    }
    // Didn't match.
    deleteRemainingChildren(returnFiber, child);
    break;
  } else {
    deleteChild(returnFiber, child);
  }
  child = child.sibling;
}
// 循环结束仍无匹配：
const created = createFiberFromElement(element, returnFiber.mode, lanes);
return placeSingleChild(created);
```

三个行为逐一对应面试话术：

| 场景 | 源码行为 | 对应语义 |
| --- | --- | --- |
| key 不同 | `deleteChild(当前)`，继续扫下一个兄弟 | key 是「找匹配」的索引：不等就跳过，**不会**因此重建别人 |
| key 相同、type 不同 | `deleteRemainingChildren(该节点起整条链)` + 新建 | key 一样但 type 变了 → 判定为「换东西了」，整个位置重挂载 |
| key、type 都相同 | `useFiber(child, element.props)` | 复用 fiber：实例与状态延续，只有 props 更新 |

> 源码中还有实验性分支：`enableOptimisticKey` 编译期 flag 控制的 optimistic key 逻辑（key 缓存未命中时的兜底复用），截至 React 19.3 未默认启用，本文不展开。

**复用之后做什么**：复用 ≠ 一劳永逸。新 props 存进 fiber 的 `pendingProps`，由后续 beginWork 决定是「重新 render」还是「bailout 跳过」（见 5.1）；DOM 层面则由 completeWork 比较 props 生成最小 mutation（同 type 的 `<div>` 从 `class="a"` 变 `class="b"`，只产生一条 `className` 的改动——官方例子）。

### 2.3 「复用」到底复用了什么

**结论**：fiber 复用是三个层次的总闸门——**fiber 复用 ⇒ 组件实例（hook 状态）保留 ⇒ DOM 节点保留**；fiber 不复用，三者一起消失。

**机制**：`ReactChildFiber.js#useFiber` 只有一行核心：

```js
function useFiber(fiber, pendingProps) {
  const clone = createWorkInProgress(fiber, pendingProps);  // 双缓冲：克隆一份 workInProgress
  clone.index = 0;
  clone.sibling = null;
  return clone;
}
```

`createWorkInProgress`（`ReactFiber.js`）从旧 fiber 拷贝字段生成 workInProgress 副本，props 换成新值——这就是 Fiber 架构的「双缓冲」：每对 current / workInProgress fiber 轮流扮演「上一帧」和「正在算的下一帧」。函数组件的 hook 状态挂在自己 fiber 的 `memoizedState` 链表上（详见 [Hooks 机制](hooks-mechanics.md)）：fiber 被删，状态随之销毁；fiber 被 clone 复用，状态自然延续。

**边界与代价**：「同 type」的判定对象是 **type 引用本身**——宿主标签是字符串（`div`/`span`），组件是函数引用。于是有一条隐蔽的纪律：`<a>` → `<img>`、`<Article>` → `<Comment>`、`<Button>` → `<div>`（官方例子），任何一种都会整树重建。组件列表里的 `key` 相同但组件换了（`<Row/>` 换成 `<Card key={同一id}/>`），同样走 deleteRemainingChildren + 新建。

### 2.4 text 与 fragment 的特殊路径

| 节点 | 复用判定 | 锚点 |
| --- | --- | --- |
| 文本（字符串/数字） | `reconcileSingleTextNode`：**只比文本内容**（`old.text === newText`）就复用 HostText fiber，否则删旧建新；文本节点没有 key/type 概念 | `ReactChildFiber.js#reconcileSingleTextNode` |
| Fragment | `elementType === REACT_FRAGMENT_TYPE` 时要求旧 fiber 的 tag 也是 `Fragment` 才复用；`<></>` 短语法不能传 key，列表项要分组时得用显式 `<Fragment key={...}>`（官方渲染列表文档明确提示） | `ReactChildFiber.js#reconcileSingleElement` 的 Fragment 分支、`#updateElement` |
| Portal | `reconcileSinglePortal`，判定方式与 element 相同（key + 类型） | `ReactChildFiber.js#reconcileSinglePortal` |

**边界**：`updateSlot` 对「keyed 槽位被 text/array 占用」直接返回 null 切慢路径（见 3.2）——文本节点是「隐式无 key」的，一个带 key 的槽位永远不可能被文本子节点满足。这是源码里少有的「类型系统式」约束，能答出来属于加分项。

### 2.5 边界：elementType 引用不稳定是隐形的重建机器

**结论**：只要「每次 render 产生新的组件引用」，同 type 复用就永远不可能发生——和 key 无关，和 memo 无关。

```jsx
// ❌ 反例：Tab 每次渲染 App 时都是新函数
function App({ tab }) {
  const Tab = () => <div>{tab === 'a' ? '面板 A' : '面板 B'}</div>;
  return <Tab />;   // type 每次都是新引用 → 每次都是卸载重建
}

// ✅ 修正：稳定的顶层定义，用 props 控制
function Tab({ tab }) {
  return <div>{tab === 'a' ? '面板 A' : '面板 B'}</div>;
}
function App({ tab }) {
  return <Tab tab={tab} />;
}
```

**排查与追问**：症状是「输入打一个字就失焦」「列表项动画反复重放」「effect 疯狂重跑」，先查三件事：组件是否定义在 render/hook 里；三元切换的两个分支是不是不同组件（`cond ? <A/> : <B/>` 必然重建，同 type 不同 key 才是显式重置手法，见 5.2）；热更新后的行为异常（DEV 下 `isCompatibleFamilyForHotReloading` 就是为此兜底的，生产环境没有这条兼容）。

---

## 3. 多节点 reconcile：两轮循环与 lastPlacedIndex

### 3.1 总览：两轮循环的分工

**结论**：列表（数组/迭代器）走 `ReactChildFiber.js#reconcileChildrenArray`（迭代器走 `reconcileChildrenIterator`，算法一致）：**第一轮按位置同步快速匹配，遇到第一个不可复用的槽位立即放弃整轮；第二轮用 Map 按 key 认领剩余节点**。这样绝大多数「尾部追加」的真实场景在第一轮就结束，代价接近 O(n)。

```mermaid
flowchart TD
    A["reconcileChildrenArray"] --> B["第一轮：位置对齐同步<br/>updateSlot：key 对 key、无 key 对位置"]
    B --> C{"新列表处理完？"}
    C -- "是" --> D["deleteRemainingChildren<br/>删掉剩余旧节点，结束"]
    C -- "否" --> E{"旧列表也用完了？"}
    E -- "是" --> F["createChild 快速创建<br/>剩余新节点（纯追加），结束"]
    E -- "否：中途 key 不匹配 break" --> G["第二轮：mapRemainingChildren<br/>剩余旧节点进 Map（key→fiber，无 key 用 index）"]
    G --> H["updateFromMap 逐个认领剩余新节点<br/>命中 → 复用并 placeChild；未命中 → 新建"]
    H --> I["Map 中未被认领的旧节点 → deleteChild 全部删除"]
```

### 3.2 第一轮：updateSlot 的按位匹配

**机制**：`updateSlot` 拿「同一位置」的旧 fiber 和新 child 比对，关键一行是取**旧 fiber** 的 key：

```js
// ReactChildFiber.js#updateSlot（简化）
const key = oldFiber !== null ? oldFiber.key : null;
// element：newChild.key === key 才走 updateElement（复用或新建），否则返回 null
// 文本：key !== null 直接返回 null（带 key 的槽位不能被文本填充）
// 数组/迭代器：key !== null 直接返回 null
```

匹配规则可以归纳成一张表：

| 旧 fiber | 新 child | 结果 |
| --- | --- | --- |
| 无 key | 无 key（或文本） | 匹配 → 按 type 决定复用或新建（**这就是「不写 key = 按 index 比较」的源码落点**） |
| 有 key | 同 key element | 匹配 → `updateElement` |
| 有 key | 不同 key / 无 key | miss → 返回 null → 第一轮 break |
| 无 key | 有 key element | miss → break（新加 key 视为换内容） |

第一轮还有两个细节值得在面试里说：

- **任何一次 miss 都整轮放弃**，不是跳过继续找——`if (newFiber === null) { ... break; }`。头部插入一个新元素就会让第一轮在 index 0 处 break，全部剩余节点进第二轮。设计取舍：第一轮定位是「无脑同位快扫」，不值得内嵌查找。
- **index 漂移防护**：`if (oldFiber.index > newIdx) { nextOldFiber = oldFiber; oldFiber = null; }`——旧链表因先前删除出现「洞」时，用 null 槽位去配，null 只能配无 key 新节点，于是表现为插入而不是复用错位。

### 3.3 第二轮：mapRemainingChildren + updateFromMap

**机制**：剩余旧 children 全部放进一个 `Map`，key 非空用 key，为空用 index：

```js
// ReactChildFiber.js#mapRemainingChildren（简化）
const existingChildren = new Map();
let existingChild = currentFirstChild;
while (existingChild !== null) {
  if (existingChild.key === null) {
    existingChildren.set(existingChild.index, existingChild);   // 无 key：按 index 认领
  } else {
    existingChildren.set(existingChild.key, existingChild);     // 有 key：按 key 认领
  }
  existingChild = existingChild.sibling;
}
```

然后对每个剩余新 child 调 `updateFromMap`：`existingChildren.get(newChild.key === null ? newIdx : newChild.key)` 命中且 type 匹配 → `useFiber` 复用并从 Map 删除该 entry；未命中 → 新建。循环结束后：

```js
// ReactChildFiber.js#reconcileChildrenArray 第二轮收尾
if (shouldTrackSideEffects) {
  existingChildren.forEach(child => deleteChild(returnFiber, child));  // 没被认领的旧节点 = 被删除
}
```

**边界**：复杂度是双线性——建 Map O(剩余旧节点)，认领 O(剩余新节点)，Map 查找 O(1)，整体仍是 O(n)。「key 让 diff 从 O(n) 降下来」的说法不严谨：没有 key 时 diff 依然是 O(n)（按 index 逐位比），key 改变的是**比较的质量**——正确识别移动、避免无谓重建，而不是数量级（见 7.3）。

### 3.4 placeChild 的移动判定：lastPlacedIndex 语义

**结论**：「移动」由 `ReactChildFiber.js#placeChild` 里的 `lastPlacedIndex` 水位线判定。**网传的 `moveChild` 函数不存在**——移动语义全部内联在 placeChild 中；两轮循环也都是**单向从左到右**遍历，React 没有「从后往前」的 diff 步骤（那是 Vue 双端 diff 的动作之一，见第 6 章）。

```js
// ReactChildFiber.js#placeChild（完整逻辑，注释直译）
function placeChild(newFiber, lastPlacedIndex, newIndex) {
  newFiber.index = newIndex;
  if (!shouldTrackSideEffects) {
    // During hydration, the useId algorithm needs to know which fibers are
    // part of a list of children (arrays, iterators).（水合期：useId 需要知道哪些 fiber 属于列表）
    newFiber.flags |= Forked;
    return lastPlacedIndex;
  }
  const current = newFiber.alternate;
  if (current !== null) {
    const oldIndex = current.index;
    if (oldIndex < lastPlacedIndex) {
      // This is a move.（旧位置落在「已确认不动」的水位之前 → 标记移动）
      newFiber.flags |= Placement;
      return lastPlacedIndex;
    } else {
      // This item can stay in place.（可以留在原地，抬高水位）
      return oldIndex;
    }
  } else {
    // This is an insertion.（旧树里没有 → 新插入；新挂同时标 PlacementDEV，StrictMode 会按重挂载重跑 effects）
    newFiber.flags |= Placement | PlacementDEV;
    return lastPlacedIndex;
  }
}
```

`lastPlacedIndex` 的语义：**到目前为止「确认不用动」的节点中最大的旧 index**。从左到右扫新列表，凡是旧 index 小于这个水位的节点都被判为「向左移动」，打上 Placement flag。等价说法：React 贪心地保住新列表里「旧 index 递增」的节点，其余都标记移动。

用旧 `[a, b, c]` → 新 `[c, a, b]` 走一遍（第一轮在 index 0 处 key 不匹配 break，全部进第二轮）：

| 步骤 | 认领节点 | 旧 index | 比较 | 判定 | lastPlacedIndex |
| --- | --- | --- | --- | --- | --- |
| 1 | c | 2 | 2 ≥ 0 | 留在原地 | 2 |
| 2 | a | 0 | 0 < 2 | **移动** | 2 |
| 3 | b | 1 | 1 < 2 | **移动** | 2 |

结果：2 次 DOM 移动。而最优解是把 c 挪到最前，只要 1 次。这就是 1.1 说的「只保证正确，不保证最小」。

再走两个常见场景感受判定方向：

| 场景 | 旧 → 新 | 第一轮 | 第二轮结果 |
| --- | --- | --- | --- |
| 头部插入 | `[a,b]` → `[x,a,b]` | index 0 即 break | x 新插入；a、b 均「留」（旧 index 0/1 不小于水位 0）——**key 正确时头插零移动** |
| 删中间 | `[a,b,c]` → `[a,c]` | a 命中，b↔c key 不匹配 break | c 命中且留在原地；Map 剩 b → 删除 |
| 整体反转 | `[a,b,c]` → `[c,b,a]` | index 0 即 break | c 留（水位 2），b、a 均判移动——反转是贪心的最坏情形，n−1 次移动 |

**边界与代价**：

- 判定是**贪心且方向不对称**的：新列表 `旧index 序列为 [2,0,1]` 时，贪心保住 2，移动 0 和 1（2 次）；而 LIS 最优解保住 `[0,1]` 只移 2（1 次）。Vue 3 用最长递增子序列消掉这个差距（见第 6 章）。
- 反转/乱序的「n−1 次移动」在 DOM 层仍是 O(n) 次 insertBefore，不是性能灾难，但每次移动都是真实 DOM 操作；大数据量 + 频繁排序的表格，排序策略要在数据层做（服务端排序、虚拟列表），而不是指望 diff 便宜。
- 一个新近的细节（源码注释原文）：移动产生的 Placement **不会**附加 `PlacementDEV` 标记——"don't set PlacementDEV, which would cause StrictMode to re-run the effects in its subtree as if it had remounted"。即 StrictMode 下被移动的节点不会被当作重挂载而重跑 effects；这是 19.x 里区分「移动」与「新挂」的显式语义。
- Placement flag 的实际 DOM 插入（insertBefore/appendChild 与锚点计算）发生在 commit 阶段，流程见 [Fiber 架构](fiber-architecture.md)，本文不展开。

**追问：为什么 React 不求最小移动？** 工程取舍：单向单遍 + 水位线能保证 O(n) 完成、实现简单、便于 Fiber 并发架构下的中断恢复；而双端指针 + LIS 需要更多临时结构与回溯。绝大多数真实更新是尾部追加与少量移动，贪心已够；需要「移动最少」时，React 的答案是「用正确的 key 让大部分节点留在原地」。

### 3.5 实践：从 diff 视角读「列表性能」

把第 2、3 章拼起来，一次列表更新的成本公式大致是：

```text
成本 ≈ 不匹配的节点数（重建） + 被判移动的节点数（DOM 搬移） + 全量 re-render 中未被 bailout 的部分
```

对应三条工程纪律：key 稳定且语义化（消灭第一项的意外重建）；避免整列表 key 变化（消灭整树重建）；列表项组件 memo + 稳定 props 引用（压缩第三项，见 [性能优化](performance-optimization.md)）。第 4 章逐个展开反例。

---

## 4. key 的作用与三个反例

### 4.1 key 标识什么：同级兄弟内的身份

**结论**：key 是「同一父节点下、跨渲染的身份证」。它参与的是 fiber 复用判定（第 2、3 章），既不传给组件，也不要求全局唯一。

官方的四条表述（react.dev，逐句核验过）：

| 规则 | 原文 |
| --- | --- |
| 兄弟内唯一即可 | "Keys must be unique among siblings. However, it's okay to use the same keys for JSX nodes in *different* arrays." |
| 不要求全局唯一 | "Remember that keys are not globally unique. They only specify the position *within the parent*." |
| 组件拿不到 key | "Note that your components won't receive `key` as a prop. It's only used as a hint by React itself. If your component needs an ID, you have to pass it as a separate prop." |
| 不写 key 时 React 用 index | "You might be tempted to use an item's index in the array as its key. In fact, that's what React will use if you don't specify a `key` at all." |

**机制**：`updateSlot`/`updateFromMap`/`mapRemainingChildren` 的比较全部以「同一 returnFiber 的 children」为作用域（3.2、3.3），不同父节点下的同 key 列表互不干扰——这就是「不必全局唯一」的源码依据。DEV 下数组子项缺 key 会有 `Warning: Each child in a list should have a unique "key" prop.` 控制台告警（`warnForMissingKey`）。

**边界**：key 的类型是 string/number；不要用对象当 key——第二轮 Map 按**引用**相等比对（见 3.3），对象每次 render 重建就等价于随机 key（见 4.3）。key 相同的两个兄弟（比如都用 `item.name`，而 name 撞了）在 DEV 下告警重复，匹配行为不可预期——「兄弟内唯一」是硬约束。

### 4.2 反例一：index 做 key 的状态错位

**结论**：index 做 key 时，「位置即身份」。列表头部插入、删中间、排序三种操作都会让 React 把「旧位置的组件实例」复用给「新位置的另一条数据」——组件内部状态跟着位置走，而不是跟着数据走。

可运行的最小实例（状态存在子组件内部的受控输入）：

```jsx
import { useState } from 'react';

function Row({ label }) {
  // 「草稿」存在子组件 state 里，React 无法从 props 推导它
  const [draft, setDraft] = useState(label);
  return (
    <li>
      <input value={draft} onChange={e => setDraft(e.target.value)} />
      <span>{label}</span>
    </li>
  );
}

export default function List() {
  const [items, setItems] = useState(['a', 'b', 'c']);
  return (
    <>
      <button onClick={() => setItems(['new', ...items])}>在头部插入</button>
      <ul>
        {items.map((item, i) => (
          <Row key={i} label={item} />   {/* ❌ index 当 key */}
        ))}
      </ul>
    </>
  );
}
```

操作序列：在第一行（label `a`）输入 `X`（Row(key=0) 的 draft 变成 `aX`）→ 点「在头部插入」，items 变成 `['new', 'a', 'b', 'c']`。diff 过程：key 0↔0、1↔1、2↔2 全部命中复用，key 3 新建——DOM 一个没动，但每行拿到的 label 全变了：

| 行 | key | label（新数据） | draft（实际残留） | 期望 |
| --- | --- | --- | --- | --- |
| 1 | 0 | new | **aX** | new |
| 2 | 1 | a | **b** | a |
| 3 | 2 | b | **c** | b |
| 4 | 3（新建） | c | c | c |

用户的 `X` 留在了 label 为 `new` 的行上。删中间项、排序同理——每行的内部状态都「错位一行」。legacy 文档对这类问题的定性原文："Component instances are updated and reused based on their key. If the key is an index, moving an item changes it. As a result, component state for things like uncontrolled inputs can get mixed up and updated in unexpected ways."

**边界**：如果列表项是「完全受控」的（显示值全部来自父级 props，子组件没有任何内部状态），index key 的错位不会暴露成数据 bug——因为状态本来就在父级数据里。此时剩下的代价是性能：无 key/索引 key 下头部插入，第一轮按位匹配会「就地更新」每一行，React 无法识别移动（官方 Duke/Villanova 例子："React will mutate every child instead of realizing it can keep the `<li>Duke</li>` and `<li>Villanova</li>` subtrees intact"）。**状态错位是正确性问题，DOM 放大是性能问题，index key 两个都可能踩。**

### 4.3 反例二：随机 key 导致整树重建

**结论**：`key={Math.random()}` 让每次 render 的 key 全部变化 → 第一轮全 miss、第二轮 Map 全 miss → 每个旧节点 `deleteChild`、每个新节点重新 `createFiberFromElement`——**整个列表每次渲染都卸载重建**。

官方原话（react.dev Pitfall 原框）：

> "do not generate keys on the fly, e.g. with `key={Math.random()}`. This will cause keys to never match up between renders, leading to all your components and DOM being recreated every time. Not only is this slow, but it will also lose any user input inside the list items."

重建的完整代价清单：

| 代价 | 具体表现 |
| --- | --- |
| DOM 全量重建 | 所有节点销毁再创建，大列表一帧内完成，掉帧 |
| 组件状态丢失 | 输入草稿、展开态、滚动位置全部归零 |
| Effects 全部重跑 | cleanup + setup 再来一遍——**有数据请求的 effect 会重发网络请求** |
| 输入焦点丢失 | 焦点在重建中消失，连续输入被打断 |
| 动画重放 | enter 过渡每帧触发 |

**变体**（同一事故的不同马甲）：`key={Date.now()}`；在 `map` 里 `key={crypto.randomUUID()}`；`key={item.id + '-' + filter}` 把过滤条件拼进 key——切换筛选时全列表重建。最后这种「半稳定 key」有时是**故意的**重置手段（见 5.2），但要明知故用：刻意重置选 `key={filter}` 挂在列表容器上，语义清晰且只重建一次，而不是每帧重建。

### 4.4 反例三：重复与撞车

**结论**：key 的两个硬约束——兄弟内唯一、跨渲染稳定——分别对应两类事故。内容拼接型 key（`item.name + item.type`）在数据重复时撞车；用「渲染时才确定的值」做 key 则违反稳定性。

| 约束 | 违反后果 | 官方依据 |
| --- | --- | --- |
| 兄弟内唯一 | DEV 告警 duplicate key；Map 认领顺序不可预期，行内容可能互换 | "Keys must be unique among siblings" |
| 跨渲染稳定（别在 render 里生成） | 每次渲染全列表重建（同 4.3） | "Keys must not change or that defeats their purpose! Don't generate them while rendering." |
| 语义化、来自数据本身 | 反例：`key={index}` 的所有问题 | "Rather than generating keys on the fly, you should include them in your data" |

**实践**：key 的优先级——数据库主键/业务 ID > 本地生成时入库时分配的 `crypto.randomUUID()`/递增计数器 > 内容哈希（注意碰撞） > index（仅限下述安全场景）。

### 4.5 什么时候 index 做 key 是安全的

**结论**：官方口径是「最后手段 + 永不重排」：

> "As a last resort, you can pass an item's index in the array as a key. This can work well if the items are never reordered, but reorders will be slow."

react.dev 甚至在练习答案里给了罕见例外："This is a rare case where index as key is acceptable because a poem's lines will never reorder."（诗行列表）。

| 场景 | index 是否安全 | 依据 |
| --- | --- | --- |
| 静态列表、只在尾部追加、永不删除/插入中间/排序 | ✅ 正确性安全 | 位置与数据一一对应，key 不变即数据不变 |
| 只读纯展示列表（无内部状态、无输入焦点） | ⚠️ 正确性安全，性能打折 | 重排时全量就地更新（DOM 放大），但不产生状态错位 |
| 可重排/可删插/含内部状态的列表 | ❌ 不安全 | 4.2 的状态错位 |
| 分页列表（翻页换数据） | ⚠️ 视语义 | 每页都是新数据时 index key 不会「错位」，但等价于整列表换内容；需要保留滚动等状态时要另想办法 |

---

## 5. diff 与性能：bailout、引用稳定与 key 重置状态

### 5.1 fiber 复用是 bailout 的前提

**结论**：「同位置、同 type、同 key → 复用 fiber」是整条性能链的第一环；key/type 一变，后面的优化（props 比较、memo、bailout）全部没有机会介入。

**机制**（简化表述）：更新时 beginWork 对复用下来的 fiber 做三步检查——props 是否变化（`oldProps !== newProps`）、是否有待处理的更新 lane 或 context 变化、（memo 组件）浅比较是否通过。全部「没变」时走 `ReactFiberBeginWork.js#bailoutOnAlreadyFinishedWork`：**跳过该子树的重新 render，直接复用已完成的工作**。其中第一条天然依赖元素引用稳定——引用相等意味着 `pendingProps` 是同一个对象，比较瞬间通过。这条链的完整展开（含 context、lanes、React Compiler 的自动 memo）见 [性能优化](performance-optimization.md) 与 [Hooks 机制](hooks-mechanics.md)。

**边界与代价**：

- key 变化 = 强制重挂载：新 fiber 的 hook 链表从零开始（状态挂在 `fiber.memoizedState` 上），`<Row key={newId}/>` 即使 props 全等、即使包了 `memo`，也是全新实例——**key 变化是唯一能无视 memo 的「重置开关」**。
- 反过来，「想重置」时 key 也是标准工具——这是同一枚硬币的两面。

### 5.2 key 变化 = 强制重挂载：官方的重置手法

**结论**：给组件传不同的 key，是 React 官方推荐的「重置组件内部状态」手段，原理就是 diff 语义本身：key 是位置的一部分，key 变了就是「另一个组件」。

官方示例（react.dev《Preserving and Resetting State》）：

```jsx
<Chat key={to.id} contact={to} />
// "This ensures that when you select a different recipient, the Chat component
//  will be recreated from scratch, including any state in the tree below it.
//  React will also re-create the DOM elements instead of reusing them."
```

同样的手法用在列表上，一行解决「换数据源后所有子项状态残留」：

```jsx
<UserList key={query} users={results} />   // 搜索词变了 → 整个列表从零开始
```

**边界与代价**：key 重置是「整个子树 unmount + mount」——effects 清理重跑、DOM 重建、动画重放。适用判断：

| 信号 | 该用 key 重置吗 |
| --- | --- |
| 换数据源，旧状态无意义（换收件人、换查询词） | ✅ 比「手动重置 N 个 useState」「暴露 imperative reset API」干净得多 |
| 高频触发（每个按键、每次滚动） | ❌ 改用受控组件，把状态提升到父级 |
| 只是暂时离开、还会回来 | ❌ 用保活方案（下表） |

### 5.3 三种「保住/丢掉状态」的方案对比

| 方案 | 状态 | DOM | Effects | 适用 | 代价 |
| --- | --- | --- | --- | --- | --- |
| 卸载（条件渲染 / key 变化） | 销毁 | 销毁重建 | cleanup + 重新 setup | 真正「换内容」 | 重挂载成本、输入/焦点/动画重来 |
| `<Activity mode="hidden">`（React 19.2 新增） | **保留** | **保留**（`display: none`） | **卸载**（cleanup），恢复时重建 | Tab 切换、预渲染、返回导航保状态 | 隐藏内容仍占内存并以低优先级继续更新 |
| 手动 `display: none` | 保留 | 保留 | **照常运行** | 几乎不推荐 | 订阅/定时器在后台活着，副作用泄漏温床 |
| 受控提升（状态放父级） | 随父级数据 | 不动 | 不重跑 | 需要跨组件共享/持久化 | 样板代码多，子组件退化为纯展示 |

`<Activity>` 的官方语义（19.2 发布公告）："hidden: hides the children, unmounts effects, and defers all updates until React has nothing left to work on. visible: shows the children, mounts effects, and allows updates to be processed normally."——注意它与 key 重置的本质区别：**Activity 隐藏时不销毁 fiber，diff 与状态原封不动**；key 重置走的是本文第 2 章的 deleteChild + createFiberFromElement 全流程。并发背景下的定位见 [React 19 与并发](react19-and-concurrency.md)。

---

## 6. React diff vs Vue 双端 diff

**结论**：两者都是 O(n) 的启发式 diff，差异集中在「遍历方向」与「移动判定」：React 单向两轮循环 + lastPlacedIndex 贪心，正确但移动次数不保证最少；Vue 3 双端同步 + 最长递增子序列（LIS），移动次数更少，实现更复杂。

| 维度 | React（`ReactChildFiber.js`） | Vue 3（`runtime-core/src/renderer.ts`） |
| --- | --- | --- |
| 遍历方向 | 单向 L→R：第一轮按位对齐，break 后第二轮 Map 认领 | 双端：`patchKeyedChildren` 先 sync from start、再 sync from end、最后处理中间 unknown sequence（源码注释明确分五步） |
| 移动判定 | `placeChild` 的 lastPlacedIndex 贪心：保住「旧 index 递增」的节点，正确但可能多移 | `getSequence` 求最长递增子序列，最大化「不动」节点数，移动次数最少化 |
| key 缺失 | 按位置（index）匹配 | 走单独的无 key patch 路径，同样按位复用 |
| DOM 插入 | Placement flag 在 commit 阶段统一落成 DOM 操作 | `hostInsert(el, container, anchor)` 锚点插入，移步时逐个 insertBefore |
| 实现取向 | 简单、单遍、可中断（Fiber 并发友好） | 指针更多、有序列计算，但换最小移动 |

源码依据：Vue 3 `renderer.ts#patchKeyedChildren` 开头即 `let e1 = c1.length - 1; let e2 = l2 - 1` 的双端指针，尾部同步、头部同步、unknown sequence 三段式；`#getSequence` 注释直接指向 Wikipedia 的 Longest increasing subsequence。React 侧在 3.4 已展开：贪心水位线在「旧 index 序列为 [2,0,1]」这类场景会移动 2 次，LIS 只要 1 次。

**选型视角**：这个差异很少成为框架选型的决定因素——它影响的是「重排大列表时的 DOM 移动次数」，而重排性能的更大变量是虚拟列表、排序位置（服务端 vs 前端）与节点复杂度。面试里答到「React 正确但不最小、Vue 3 用 LIS 最小化移动、两者复杂度同为 O(n)」即是完整答案。

---

## 7. 高频追问集

**Q1：为什么 `map()` 里必须给 key？不给会怎样？**
期望答案：key 是 reconcile 认人的依据，数组子项是「同一父节点下动态数量」的节点，只能靠 key 或位置匹配。不给 key 时 React 默认用 index（DEV 另有 unique key 告警），头部插入会把每一行就地更新——官方 Duke/Villanova 例子——有内部状态时直接错位。key 让 React 把「移动、插入、删除」识别出来，而不是把变化摊给所有行。

**Q2：key 用 index 什么时候安全？**
期望答案：官方口径「最后手段 + 永不重排」：静态列表、只在尾部追加、永不删除中间项/排序（react.dev 的诗行例子）。另外列表项完全受控（无内部状态）时不会产生正确性问题，只剩 DOM 放大的性能代价。可重排或含状态的列表，index key 是状态事故。

**Q3：key 和 diff 的复杂度是什么关系？没有 key diff 是多少？**
期望答案：没有 key 时 diff 依然是 O(n)——按位置逐位比较，量级不升级；key 改变的是**比较的质量**：位置对齐失败后能用 Map O(1) 认领剩余节点，正确识别移动与删除，避免整列表就地更新与状态错位。「key 让 diff 从 O(n³) 降到 O(n)」是常见口误：O(n³)→O(n) 靠的是三条启发式假设整体，key 只是其中一条。

**Q4：React diff 和 Vue 的双端 diff 差在哪？**
期望答案：React 单向两轮（按位对齐 + Map 认领），移动判定是 lastPlacedIndex 贪心，正确但移动数可能不是最少；Vue 3 `patchKeyedChildren` 先从头部同步、再从尾部同步、中间 unknown sequence 用 LIS（`getSequence`）最大化不动节点。两者都是 O(n)。React 不做双端是并发架构下的实现简单性取舍，见第 6 章。

**Q5：key 为什么不能用 `Math.random()`？每次渲染到底发生什么？**
期望答案：key 必须跨渲染稳定；随机 key 让第一轮与第二轮全部 miss，每个旧 fiber `deleteChild`、每个新节点 `createFiberFromElement`，整列表每帧卸载重建——官方原话 "all your components and DOM being recreated every time"。代价：state 丢失、effects 重跑（网络重发）、焦点丢失、动画重放。`Date.now()`、render 里 `randomUUID()` 同罪。

**Q6：换 key 一定丢状态吗？同 type 不同 key 呢？**
期望答案：是。key 是位置的一部分，key 变了 React 视为「另一个组件」：删旧 fiber（hook 状态在 fiber.memoizedState 上，随之销毁）、建新 fiber，与 type 是否相同无关——type 只决定「匹配上之后」能不能复用。反过来这也是特性：key 是官方推荐的重置状态手法（5.2），且是唯一无视 memo 的重置开关。

**Q7：组件定义在 render 函数里，为什么输入会丢？**
期望答案：type 是组件函数的**引用**，render 内定义的组件每次都是新引用，`child.elementType === elementType` 永远不成立 → 走 deleteRemainingChildren + createFiberFromElement，每帧重挂载。修复：组件提到模块顶层、用 props 传参。这与 key 无关——是假设 1 被无意触发。

**Q8：`cond ? <A/> : <B/>` 保留状态吗？想要「切换即重置」怎么做？**
期望答案：A、B 是不同 type → 必然卸载重建（假设 1）。若两个分支恰好是**同 type 组件**却想重置，用显式 key：`<Counter key="taylor"/>` vs `<Counter key="sarah"/>`——官方原话 "Specifying a key tells React to use the key itself as part of the position"。同一位置想**保留**状态则什么都不用做：同组件同位置 props 变化不影响状态。

---

## 8. 参考资料

官方文档（均已按原文核验）：

- react.dev · Rendering Lists（key 规则、index/随机 key Pitfall）：<https://react.dev/learn/rendering-lists>
- react.dev · Preserving and Resetting State（位置决定状态、key 重置）：<https://react.dev/learn/preserving-and-resetting-state>
- Legacy Docs · Reconciliation（O(n³) 表述、两条假设、同/异类型行为）：<https://legacy.reactjs.org/docs/reconciliation.html>
- react.dev · `<Activity>`：<https://react.dev/reference/react/Activity>（React 19.2 发布公告：<https://react.dev/blog/2025/10/01/react-19-2>）

本文源码锚点（React 19.x，`packages/react-reconciler/src/`；嵌套函数位于 `createChildReconciler` 闭包内）：

- `ReactChildFiber.js#createChildReconciler` / `#reconcileChildFibers` / `#reconcileSingleElement` / `#reconcileSingleTextNode` / `#reconcileSinglePortal` / `#reconcileChildrenArray` / `#updateSlot` / `#updateElement` / `#updateFromMap` / `#mapRemainingChildren` / `#placeChild` / `#placeSingleChild` / `#useFiber` / `#deleteChild` / `#deleteRemainingChildren`
- `ReactFiberBeginWork.js#bailoutOnAlreadyFinishedWork`（bailout 入口）；`ReactFiber.js#createWorkInProgress`（双缓冲克隆）
- Vue 3 对照：`vuejs/core` 仓库 `packages/runtime-core/src/renderer.ts#patchKeyedChildren` / `#getSequence`

兄弟专题：[JSX 与虚拟 DOM](jsx-and-virtual-dom.md)、[Fiber 架构](fiber-architecture.md)、[Hooks 机制](hooks-mechanics.md)、[副作用与生命周期](effects-and-lifecycle.md)、[性能优化](performance-optimization.md)、[事件系统与表单](event-system-and-forms.md)、[React 19 与并发](react19-and-concurrency.md)

---

## 附：一页速记

**假设与复杂度**
1. 完美 diff 是 O(n³)（树编辑距离）；React 用三条启发式假设换 O(n)——只保证正确，不保证最小。
2. 三条假设：type 不同重建、type 相同复用、同级靠 key 认人；「子树不跨层移动」是推论——跨层 = 卸载重建。

**单节点**
3. 判定顺序「key 先行、type 收口」：key 不同 → 跳过继续找；key 同 type 不同 → deleteRemainingChildren 整链重建；都相同 → useFiber 复用。
4. useFiber = createWorkInProgress 双缓冲克隆：fiber 复用 ⇒ hook 状态保留 ⇒ DOM 保留。
5. 文本节点只比内容无 key；Fragment 要求旧 fiber 也是 Fragment；`<></>` 不能传 key。

**多节点**
6. 第一轮 updateSlot 按位匹配（key↔key、无 key↔位置），一次 miss 整轮 break；第二轮 mapRemainingChildren 的 Map（key→fiber，无 key 用 index）+ updateFromMap 认领，没认领的删。
7. 移动判定在 placeChild：lastPlacedIndex = 已确认不动的最大旧 index，旧 index 落在水位前就标 Placement；**不存在 moveChild 函数**；两轮都是单向 L→R，「从后往前」是 Vue 双端 diff 的动作。
8. 头插 `[a,b]→[x,a,b]` 零移动；反转是最坏情形（n−1 次移动）；React 贪心 vs Vue 3 LIS：`[2,0,1]` 场景 2 次 vs 1 次。

**key**
9. key = 同级兄弟内的跨渲染身份证：兄弟内唯一、不必全局唯一、不传给组件、不写就用 index。
10. index 做 key：头部插入/删中间/排序 → 状态错位（受控输入草稿、焦点、展开态）；纯展示列表只剩 DOM 放大。
11. 随机 key = 每帧整树重建：state 丢、effects 重跑（网络重发）、焦点丢、动画重放；`Date.now()`、render 里 randomUUID 同罪。
12. index 安全场景：静态尾追加、永不重排（官方「诗行」例外）；纯展示 + 无状态也算正确性安全。
13. key 优先级：数据库 ID > 入库时生成的 UUID/计数器 > 内容哈希（防碰撞） > index。

**性能与保活**
14. 复用 fiber 是 bailout 的前提：key/type 变了，props 比较、memo、bailout 全没机会；key 变化是唯一无视 memo 的重置开关。
15. key 重置状态是官方手法（`<Chat key={to.id}/>`、`<UserList key={query}/>`），代价是整子树重挂载；暂时离开用 `<Activity mode="hidden">`（19.2+，状态与 DOM 保留、effects 卸载）。

**一句话**
> key 不是给组件看的标签，而是给 reconcile 的身份证——同层同 key 同 type 才是「同一个人」；身份证发错了（index、随机值），React 就会把 A 的记忆还给 B。
