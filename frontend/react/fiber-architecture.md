# Fiber 架构与渲染流程详解

> 一句话概括：Fiber 把 React 15「一次同步递归跑完整棵树」的 Stack Reconciler，改造成「链表化工作单元 + 可中断、可恢复、可按优先级重排的增量渲染」——并发特性（startTransition、useDeferredValue、Suspense）全部建立在这套架构上；本文讲清它的数据结构、两阶段流程、优先级模型、调度器实现，以及并发渲染改变了什么、没改变什么。

预计阅读时间：大约 90 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 **React 19.3（2026-09-09 GA，当前最新稳定版）** 为基线，源码锚点用 `文件名#函数名` 标注，以 [GitHub 仓库 packages/react-reconciler/src/](https://github.com/facebook/react/tree/v19.3.0/packages/react-reconciler/src) v19.3.0 tag 为准，版本差异单独说明。三个高频考点版本归属先行注明：**React 16（2017-09）引入 Fiber 架构**（[v16.0 发布博客](https://react.dev/blog/2017/09/26/react-v16.0)），但当时仍只能同步渲染；**React 17（2020-10）把事件委托从 document 移到 root 容器**（[v17 博客](https://react.dev/blog/2020/10/20/react-v17)）；**React 18（2022-03）`createRoot` 使并发渲染成为默认**（[升级指南](https://react.dev/blog/2022/03/08/react-18-upgrade-guide)）。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.2、3.1~3.2、3.4、6.1、9 | Fiber 是什么、双缓冲是什么、render/commit 两阶段、createRoot 与旧 API 区别 |
| 中级（1~3 年） | 全部，重点 3.3、4、5、7 | beginWork/completeWork 分工、lanes 模型、Scheduler 时间切片、effect 调度 |
| 高级（3 年+） | 2.3、3.3~3.5、4.2~4.3、5.2~5.4、6.3~6.4、8 | alternate 复用与中断恢复、抢占重放语义、bailout 边界、重放与纯函数约束 |
| 选型/架构 | 1.2~1.3、6.1~6.2、8、9 | 并发渲染的收益边界、升级决策、什么场景收益不明显 |

目录：

1. 为什么需要 Fiber：Stack Reconciler 的天花板
2. FiberNode：链表化的工作单元与双缓冲
3. 渲染两阶段：render 可中断，commit 不可中断
4. 优先级模型演进：expirationTime → lanes
5. Scheduler：时间切片与协作调度
6. 并发渲染落地：createRoot、可中断与重放、bailout
7. 提交后的 Effect 调度：layout 同步、passive 异步
8. 选型视角：并发渲染解决了什么、没解决什么
9. 高频面试追问集
10. 参考资料

---

## 1. 为什么需要 Fiber：Stack Reconciler 的天花板

### 1.1 同步递归不可中断

**结论**：React 15 的 Reconciler（俗称 Stack Reconciler）对组件树做**同步递归**——`mountComponent`/`receiveComponent` 在调用栈上层层下钻，整棵树处理完才返回主线程。渲染 10 万个节点要 200ms，主线程就被锁死 200ms，期间**输入不响应、动画掉帧、生命周期回调之间的 DOM 读取会拿到过期值**。Fiber 的全部设计，都是为了把「不可打断的一次性递归」变成「可切片、可调度、可中断恢复的增量渲染」。

先看问题本身有多真实。浏览器一帧的预算约 16.7ms（60Hz），且 **JS 主线程与渲染（样式计算/布局/绘制）互斥**（事件循环与渲染时机的机制详见 [事件循环](../javascript/event-loop.md)）。下面是一个可直接运行的卡帧观测脚本：

```js
// 长任务卡帧观测：把这段贴进任意页面的 DevTools Console
let frames = 0;
const t0 = performance.now();
(function countFrames() {
  frames++;
  if (performance.now() - t0 < 1000) requestAnimationFrame(countFrames);
})();

// 模拟一次大树的同步 reconciliation：阻塞主线程约 200ms
const start = performance.now();
while (performance.now() - start < 200) { /* 忙等 */ }

// 一秒后 frames ≈ 60；这段忙等插进去后 frames ≈ 47（200ms 里少掉约 12 帧）
console.log(`fps ≈ ${frames}`);
```

| 卡帧链路 | 具体表现 |
| --- | --- |
| 长任务占住主线程 | 渲染任务（style → layout → paint）排不进来，掉帧 |
| 输入事件排不进来 | 点击、滚动无响应，用户感知「卡死」 |
| 递归不可拆 | Stack Reconciler 的暂停点在 JS 调用栈上，栈无法暂停、无法序列化、无法改顺序 |
| 「先做完再提交」不存在 | 15.x 边遍历边写 DOM，中途状态不一致，也无法按优先级插队 |

### 1.2 Fiber 的两层含义

**结论**：面试说「Fiber 是什么」，至少要分两层答——**数据结构层**：FiberNode 是把组件树链表化的工作单元，每个组件对应一个 Fiber 节点，保存类型、props、state、副作用标记和调度信息；**架构层**：Fiber 是可中断、可恢复、可按优先级重排的增量渲染架构，工作进度不再依赖调用栈，而是记录在内存中的指针上。

| 维度 | Stack Reconciler（React 15） | Fiber Reconciler（React 16+） |
| --- | --- | --- |
| 遍历方式 | 递归，靠 JS 调用栈 | 循环，靠 `return/child/sibling` 链表指针 |
| 暂停点在哪 | 调用栈（无法暂停/恢复） | `workInProgress` 指针（内存状态，可保存） |
| 工作粒度 | 整棵树一口气 | 单个 Fiber 节点（可逐个让出） |
| 优先级 | 无 | lanes + Scheduler 时间切片（见 4、5 章） |
| DOM 写入 | 边遍历边写 | render 阶段只算不改，commit 阶段集中提交（见 3 章） |
| 中断后 | 不可能 | 同 lane 续跑 / 换 lane 重放（见 3.3、6.3） |

**边界与代价**：Fiber **没有让渲染总量变少**——同样的 diff、同样的组件调用一个不少；它优化的是**响应性**（谁先算、能不能让路），不是吞吐。这份代价账在第 8 章展开。

**追问：为什么 React 不用 Web Worker 把渲染挪出去？** 因为 render 阶段要读大量主线程状态（Context、refs、DOM 测量），且 React 定位是「UI = f(state)」的同步模型。计算真正的出路仍是 **Web Worker（真正的并行）或时间切片/组件拆分（分片让路）**；曾以实验性 Offscreen 发展的离屏能力已随 **React 19.2 以 `<Activity>` 组件稳定**（2025-10），但它的语义是把隐藏子树的更新**推迟到重新可见/空闲时再算**——只是改「什么时候算」，**并不把计算挪出主线程**。

### 1.3 版本时间线：能力是逐步落地的

| 版本 | 时间 | 与本文相关的变化 |
| --- | --- | --- |
| React 16.0 | 2017-09 | **引入 Fiber 重写 reconciler**；`createPortal`、错误边界；渲染仍默认同步（异步渲染进 experimental 渠道） |
| React 16.8 | 2019-02 | Hooks；函数组件进入正循环（Fiber 结构对 Hooks 的意义见 [Hooks 机制](hooks-mechanics.md)） |
| React 17 | 2020-10 | **事件委托从 document 移到 root 容器**（为多 root 与渐进升级铺路）；无新功能，是「垫脚石」版本 |
| React 18 | 2022-03 | **`createRoot` 默认并发渲染**：自动批处理、`startTransition`、`useDeferredValue`、Suspense 正式语义 |
| React 19 | 2024-12 | Actions、`use()`、RSC；并发表面积扩容 |
| React 19.3 | 2026-09 | `<ViewTransition>`/Fragment Refs 稳定；修复合并渲染时**不同 Transition 相互纠缠、慢 transition 拖住无关更新**的调度问题（Transition 独立渲染） |

---

## 2. FiberNode：链表化的工作单元与双缓冲

### 2.1 关键字段速查

**结论**：FiberNode 是「组件 × 状态 × 调度」三合一的运行时节点——`type`/`tag` 描述「渲染成什么」，`memoizedProps`/`memoizedState` 描述「当前算到哪」，`return/child/sibling` 描述「工作单元怎么串起来」，`lanes`/`alternate` 描述「还有多少活、在哪棵树上」。

类型定义见 [ReactInternalTypes.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactInternalTypes.js)（v19.3.0），按用途分组：

| 分组 | 字段 | 作用 |
| --- | --- | --- |
| 身份 | `tag` | 组件种类（FunctionComponent、HostComponent、HostRoot……的枚举），比 `typeof` 更细 |
| 身份 | `type` | React 元素的类型本身：函数/类、`'div'` 等字符串 |
| 身份 | `key`/`elementType` | diff 用 key；`elementType` 是解析后的组件引用（class 存构造器） |
| 状态 | `stateNode` | 指向宿主实例：DOM 节点（HostComponent）或 class 实例；HostRoot 的 `stateNode` 是 `FiberRoot` |
| 状态 | `ref` | ref 的挂载点 |
| 状态 | `pendingProps` / `memoizedProps` | 本轮待处理 props / 上轮已提交 props——两者不等说明有活要干 |
| 状态 | `memoizedState` | 上轮已提交 state：函数组件上是 **Hooks 链表头**（见 [Hooks 机制](hooks-mechanics.md)） |
| 状态 | `updateQueue`/`dependencies` | class 的更新队列 / Context 依赖记录 |
| 拓扑 | `return` / `child` / `sibling` / `index` | 父 / 第一个孩子 / 右兄弟 / 同层序号——**单向链表 + 回指父指针** |
| 调度 | `lanes` / `childLanes` | 自己身上待处理的优先级位图 / **整个子树**待处理位图的聚合（见 4.2） |
| 调度 | `alternate` | 指向另一棵树上「自己」，双缓冲的枢纽（见 2.3） |
| 副作用 | `flags` / `subtreeFlags` / `deletions` | 本节点副作用位图 / 子树副作用聚合 / 待删除节点列表 |
| 性能 | `selfBaseDuration`/`treeBaseDuration` | Profiler 统计的自耗时/子树累计耗时 |

**边界与代价**：字段里有不少「聚合」——`childLanes`、`subtreeFlags` 都是子树信息在祖先上的汇总，completeWork 阶段自下而上冒泡维护（见 3.2）。它们存在的理由是让 commit 阶段能**只下钻有副作用的分支**，而不是全树扫描。

### 2.2 三棵树与链表结构：为什么链表能中断、递归不能

**机制**：React 代码里写的是元素树（`React.createElement` 的嵌套对象），Fiber 把它转成两条平行的结构——**Fiber 树**（工作单元，可中断遍历）和 **DOM 树**（宿主实例，由 `stateNode` 关联）：

```mermaid
flowchart LR
    subgraph 元素树
      A1["<App>"] --> B1["<Sidebar>"] --> C1["<Nav>"]
      A1 --> D1["<Content>"]
    end
    subgraph "Fiber 树（current）"
      A2["AppFiber<br/>return=null<br/>child=B2"] --> B2["SidebarFiber<br/>child=C2"] --> C2["NavFiber<br/>return=B2"]
      A2 --> D2["ContentFiber<br/>return=A2"]
    end
    subgraph DOM 树
      A3["div.app"] --> B3["aside"] --> C3["nav"]
      A3 --> D3["main"]
    end
    B2 -. "stateNode" .-> B3
```

Fiber 节点间的链接关系（`child` 指第一个孩子、`sibling` 指右兄弟、`return` 回指父节点）：

```text
AppFiber
 └─ child → SidebarFiber ─ sibling → ContentFiber
              └─ child → NavFiber（NavFiber.return → SidebarFiber）
```

**为什么链表结构是「可中断」的前提**：递归遍历的暂停点天然在 JS 调用栈上——栈帧里的局部变量、返回地址都存在栈里，JS 没有暂停/恢复栈的能力（Generator 可以保存栈，但 2017 年设计 Fiber 时按帧粒度手工「栈化」更可控）。Fiber 把树拍平成链表后，**「当前遍历到哪」就是一个指针**（`workInProgress`），指向哪个节点，下一轮就从哪个节点继续；暂停 = 保存指针，恢复 = 从指针继续循环。这也是 Fiber 名字的由来：**fiber（协程）是比线程更细的执行单元，可以随时让出、由调度器决定谁继续**。

**边界与代价**：链表化带来额外内存（每个 Fiber 节点比元素对象多约十几个字段），以及维护指针与 `childLanes`/`subtreeFlags` 聚合的常数开销。单看一次小更新，Fiber 比 15.x 的递归更慢是可能的——买的是架构能力，不是单次速度。

### 2.3 双缓冲：current 树与 workInProgress 树

**结论**：任意时刻 React 同时持有最多两棵 Fiber 树——屏幕上正在显示的 **current 树**（`root.current` 指向）和正在计算的 **workInProgress 树**；两棵树的节点通过 `alternate` 字段**互指**，更新时不是每次都新建节点，而是**复用 alternate**，commit 后两棵树交换角色。

```mermaid
flowchart LR
    subgraph "commit 前"
      C1["current 树<br/>（屏幕上正显示）"] <-->|"alternate 互指"| W1["workInProgress 树<br/>（正在渲染）"]
    end
    subgraph "commit 后"
      C2["旧 workInProgress<br/>成为新 current"] <-->|"alternate 互指"| W2["旧 current<br/>降级为备用树<br/>留给下一次更新"]
    end
    C1 -- "commitRoot 切换 root.current" --> C2
```

**机制**（源码路径）：`ReactFiber.js#createWorkInProgress`（v19.3.0 行 323）是双缓冲的核心：

```js
// ReactFiber.js#createWorkInProgress（v19.3.0，节选）
export function createWorkInProgress(current: Fiber, pendingProps: any): Fiber {
  let workInProgress = current.alternate;
  if (workInProgress === null) {
    // 没有备用节点：新建一对互指的节点（惰性创建，省内存）
    workInProgress = createFiber(current.tag, pendingProps, current.key, current.mode);
    workInProgress.elementType = current.elementType;
    workInProgress.type = current.type;
    workInProgress.stateNode = current.stateNode;   // 共享同一个 DOM 实例
    workInProgress.alternate = current;
    current.alternate = workInProgress;
  } else {
    // 有备用节点：复用，只换待处理的 props，清空上一轮的副作用标记
    workInProgress.pendingProps = pendingProps;
    workInProgress.flags = NoFlags;
    workInProgress.subtreeFlags = NoFlags;
    // …
  }
  // …
}
```

三个值得咀嚼的细节：

| 细节 | 含义 |
| --- | --- |
| `stateNode` 直接拷贝 | 备用 Fiber **共享同一个 DOM 实例**——双缓冲复制的是「计划」，不是「成品」 |
| 复用时只重置 `flags`/`subtreeFlags` | 上一轮没提交的副作用标记全部作废，避免脏标记污染新渲染 |
| 注释原文 double buffering pooling | 官方注释明说这是缓冲池技术：**最多只需要两棵树**，用完的树留给下一轮 |

**mount 与 update 的 alternate 复用对照**：

| 阶段 | alternate 状态 | 行为 |
| --- | --- | --- |
| 首次 mount | 全树无 alternate | beginWork 沿途新建 Fiber 与 DOM（`createFiberFromElement`），没有 diff 对象 |
| 第 1 次 update | 每个 fiber 已有 alternate | 复用 alternate 作为 workInProgress，与其 `current` diff |
| commit 后 | 两棵树交换 current 指针 | 上次更新的 workInProgress 树变成 current，旧 current 的节点变成备用 |
| 第 N 次 update | 备用树随时可用 | 继续复用——**稳态下每节点只有固定两个 Fiber 对象轮流上岗** |

**边界与代价**：双缓冲的上限是**两棵**树。可中断渲染下，一次低优先级渲染做到一半被打断、lane 又变了（`ReactFiberWorkLoop.js#prepareFreshStack`，行 2023），workInProgress 半成品直接作废、下次从新 current 重新开算——**中断的代价不是「浪费半成品」，而是「重放整轮纯计算」**（见 6.3）。另外别混淆概念：双缓冲管的是「树的当前/备用」，`workInProgress` 单变量管的是「本轮遍历到哪个节点」，两者不是一回事。

**追问：Hooks 状态在两棵树间怎么不丢？** `memoizedState` 存在各自 Fiber 上，但 Hooks 链表在 mount 后由 `currentHook`/`workInProgressHook` 两条指针分别推进、按序对应；复用 alternate 时 state 从 current 侧继承。机制细节见 [Hooks 机制](hooks-mechanics.md)。

---

## 3. 渲染两阶段：render 可中断，commit 不可中断

### 3.1 全景流程

**结论**：一次更新 = **render 阶段**（纯计算，可中断、可重放，产出副作用清单）+ **commit 阶段**（同步执行副作用，写 DOM、跑生命周期）。这是 Fiber 架构最核心的分工——「算」和「改」分开，算的过程才有资格被调度。

```mermaid
flowchart TB
    U["setState / startTransition / 事件处理"] --> S["scheduleUpdateOnFiber<br/>（WorkLoop#scheduleUpdateOnFiber）"]
    S --> L["requestUpdateLane<br/>决定优先级（见 4.3）"]
    L -->|"SyncLane / legacy"| RS["renderRootSync<br/>workLoopSync：一口气跑完"]
    L -->|"并发 lane"| RC["renderRootConcurrent<br/>workLoopConcurrent：可让出"]
    RS --> PU
    RC --> PU
    subgraph render 阶段（可中断）
      PU["performUnitOfWork 循环<br/>beginWork 自上而下 ↓<br/>completeWork 自下而上 ↑"] -->|"完成"| EXIT["RootCompleted"]
    end
    EXIT --> CR["commitRoot（同步，不可中断）"]
    CR --> BM["beforeMutation<br/>getSnapshotBeforeUpdate"]
    BM --> MU["mutation<br/>DOM 增删改、卸载 cleanup、ref detach"]
    MU --> SW["切换 current：root.current = finishedWork"]
    SW --> LA["layout<br/>useLayoutEffect、class 生命周期、ref attach"]
    LA --> PS["passive 登记<br/>scheduleCallback(Normal) → flushPassiveEffects"]
    PS --> DONE["浏览器 paint"]
    DONE --> FE["宏任务：执行 useEffect（通常 paint 后；离散输入例外，见第 7 章）"]
```

入口链路：`scheduleUpdateOnFiber`（`ReactFiberWorkLoop.js#scheduleUpdateOnFiber`，行 957）登记 lane 并把更新冒泡到根 → 根据是否含同步 lane 走 `renderRootSync`（行 2623）或 `renderRootConcurrent`（行 2779）→ 遍历循环 → `commitRoot`（行 3725）。

### 3.2 render 阶段：beginWork 自上而下，completeWork 自下而上

**机制**：render 阶段的骨架是 `performUnitOfWork`（`ReactFiberWorkLoop.js#performUnitOfWork`，行 3081）+ `completeUnitOfWork`（行 3368）：

1. **beginWork**（`ReactFiberBeginWork.js#beginWork`，行 4226）：处理单个节点的「入口」——函数组件在此调用组件函数（`ReactFiberHooks.js#renderWithHooks`，行 505）、class 组件处理 updateQueue、Host 组件处理 children。核心产出是**子元素**：`ReactFiberBeginWork.js#reconcileChildren`（行 339）把新 children 与旧 children diff，mount 时新建 child Fiber，update 时标记增删改（diff 算法与 key 的完整规则见 [Diff 与 Keys](diff-and-keys.md)，元素到 Fiber 的映射见 [JSX 与虚拟 DOM](jsx-and-virtual-dom.md)）。然后返回 child，**自上而下**下钻。
2. **completeWork**（`ReactFiberCompleteWork.js#completeWork`，行 1082）：beginWork 返回 null（没有孩子）时进入「出口」——Host 组件在 mount 时创建 DOM 实例（`createInstance`）、update 时 diff props 并把增删改记到 `updateQueue`；同时把本节点的 `flags`/`lanes` **自下而上冒泡**进父级的 `subtreeFlags`/`childLanes`。然后转向 sibling；sibling 耗尽则回到父级继续 complete——**自下而上**回溯。
3. 整棵树 complete 完，render 阶段结束，副作用只被「标记」在 fiber 的 `flags` 上，一个 DOM 都没动。

**为什么必须两趟**：beginWork 负责算「结构」（孩子的增删改），completeWork 负责算「表现」（DOM 实例与属性）——孩子的 diff 结果会影响父级要不要重建实例，所以结构先自上而下定型、表现再自下而上收尾，两趟分工是数据依赖决定的。

**mount 与 update 在 beginWork/completeWork 的差异**：

| 维度 | mount | update |
| --- | --- | --- |
| Fiber 来源 | 无 current，沿途新建（`createFiberFromElement`） | 复用 alternate（见 2.3） |
| beginWork | 直接为元素创建 child fiber | 先看 update 是否命中本节点 lane；不命中走 bailout（见 6.4） |
| reconcileChildren | 建整棵子树 | diff 旧 child fiber 与新 children |
| completeWork | `createInstance` 新建 DOM 并 append | diff props，把变更记进宿主 updateQueue；**不立即写 DOM** |
| 副作用 | Placement | Update / Deletion / Ref 变化 |

### 3.3 可中断与恢复：workLoopSync 与 workLoopConcurrent

**结论**：中断与否不取决于「render 阶段」这个概念，而取决于**这一轮渲染用的 lane**——同步 lane 走 `workLoopSync`（不检查让出，一口气跑完），并发 lane 走 `workLoopConcurrent`（每个 fiber 单元之间检查是否让出）。让出后**同一个 lane 的渲染可以从中断点续跑；lane 变了则丢弃重放**。

两段循环的源码（v19.3.0 `ReactFiberWorkLoop.js`，逐字核对）：

```js
// ReactFiberWorkLoop.js#workLoopSync（行 2772）——同步：不检查让出
function workLoopSync() {
  while (workInProgress !== null) {
    performUnitOfWork(workInProgress);
  }
}

// ReactFiberWorkLoop.js#workLoopConcurrent（行 3056）——并发：带时间预算
function workLoopConcurrent(nonIdle: boolean) {
  // Transition/Retry 渲染每 25ms 让一次（牺牲帧率换动画共存）；Idle 每 5ms 让一次
  if (workInProgress !== null) {
    const yieldAfter = now() + (nonIdle ? 25 : 5);
    do {
      performUnitOfWork(workInProgress);
    } while (workInProgress !== null && now() < yieldAfter);
  }
}

// ReactFiberWorkLoop.js#workLoopConcurrentByScheduler（行 3073）——按 Scheduler 判定让出
function workLoopConcurrentByScheduler() {
  while (workInProgress !== null && !shouldYield()) {
    performUnitOfWork(workInProgress);
  }
}
```

三个实现细节直接回答高频追问：

| 细节 | 事实（v19.3.0 已核） |
| --- | --- |
| `shouldYield` 从哪来 | render 阶段 `import { shouldYield } from Scheduler`（即 `Scheduler.js` 导出的 `unstable_shouldYield`），让出判定归 Scheduler（见 5.3） |
| 5ms 与 25ms 是什么 | Scheduler 的时间片是 5ms（`SchedulerFeatureFlags.js` 的 `frameYieldMs = 5`）；19.3 的 `workLoopConcurrent` 对 Transition/Retry 用 25ms 预算并隔帧让出——官方注释：宁可把动画降到 30fps，也不让频繁的动画任务饿死 React 的渲染 |
| 两个并发循环为什么并存 | `workLoopConcurrent`（固定预算）与 `workLoopConcurrentByScheduler`（Scheduler 判定）由内部 flag 切换，属实现演进细节；面试答「按 5ms 量级让出」即可 |

**恢复语义**——`renderRootSync`/`renderRootConcurrent` 里同一段关键判断（v19.3.0 源码注释，逐字核对）：

```js
// If the root or lanes have changed, throw out the existing stack
// and prepare a fresh one. Otherwise we'll continue where we left off.
if (workInProgressRoot !== root || workInProgressRootRenderLanes !== lanes) {
  // …prepareFreshStack(root, lanes)：丢弃半成品，从新 current 重来
}
// 否则：workInProgress 指针还在，接着上次的中断点继续
```

| 中断原因 | 恢复方式 | 代价 |
| --- | --- | --- |
| 时间片到期（同 lane） | 保存 `workInProgress`，下次宏任务从断点续跑 | 几乎为零，无重放 |
| 更高优先级抢占（lane 变了） | `prepareFreshStack` 丢弃 workInProgress，从新 current 重放整轮 | 重放 = 纯计算成本（见 6.3） |
| lane 过期（`ReactFiberLane.js#includesExpiredLane`，行 696） | 降级为同步渲染，不再让出 | 保证不饿死 |

**边界与代价**：可中断的粒度是 **fiber 单元之间**——一个组件函数一旦开始执行就必须跑完，React 不会在组件函数中途打断你；所以单个 render 函数太重（如一次算几万行数据）仍会卡帧，切片救不了它，得靠拆分（见 [性能优化](performance-optimization.md)）。

### 3.4 commit 阶段：三个同步子阶段，为什么不可中断

**结论**：commit 阶段（`ReactFiberWorkLoop.js#commitRoot`，行 3725）分 **beforeMutation → mutation → layout** 三个同步子阶段，外加一个**异步登记**的 passive 子阶段。前三个不可中断，因为它们一旦开始就要么全部成功、要么整体不出错——这是「用户可见一致性」的下限。

| 子阶段 | 做什么 | 源码锚点（v19.3.0） | 中断性 |
| --- | --- | --- | --- |
| beforeMutation | 读：class 组件 `getSnapshotBeforeUpdate`（最后一次读旧 DOM 的机会） | `ReactFiberCommitWork.js#commitBeforeMutationEffects`（行 352；WorkLoop 行 3874 调用） | 同步 |
| mutation | 写：DOM 增删改（`ReactFiberCommitWork.js#commitMutationEffects`，行 2027；WorkLoop 行 4031 调用，配合 `#recursivelyTraverseMutationEffects` 按 `subtreeFlags` 只下钻有副作用的分支）、卸载组件的 cleanup、ref detach | 同上 | 同步 |
| 切换 current | `root.current = finishedWork`（WorkLoop 行 4051，mutation 之后、layout 之前） | — | 原子操作 |
| layout | 又读又写：`useLayoutEffect` 的 cleanup+setup、class 的 `componentDidMount/DidUpdate`、ref attach；此时 current 已是新树，读 DOM 拿到的是最终状态 | `ReactFiberCommitWork.js#commitLayoutEffects`（行 3063；WorkLoop 行 4125 调用）→ `ReactFiberCommitEffects.js#commitHookLayoutEffects`（行 97）、`#commitClassLayoutLifecycles`（行 340）、`#commitClassDidMount`（行 497） | 同步 |
| passive | `useEffect`：commitRoot 结束前用 `scheduleCallback(NormalSchedulerPriority, …)`（WorkLoop 行 3806）登记异步 flush | `ReactFiberWorkLoop.js#flushPassiveEffects`（行 4691）/`#flushPassiveEffectsImpl`（行 4728） | **异步**（见第 7 章） |

**为什么 mutation/layout 不能像 render 那样让出**——三个不可妥协点：

1. **DOM 一致性**：mutation 写到一半让出，用户可能看到「删了 A 还没插 B」的中间态；且 Fiber 的 `stateNode`、ref 都指向具体节点，半途换树会产生悬空引用。
2. **布局一致性**：layout 阶段的价值就是「paint 前同步读写 DOM」——测量（`getBoundingClientRect`）后立刻改（设置样式）不产生闪跳。若允许中断，读到的是半新半旧 DOM，measure-then-write 直接失效。
3. **成本可控**：commit 只执行「被标记的副作用」，通常远比 render 短；长的是 render，可中断的收益主要在 render。

**边界与代价**：commit 不可中断 ≠ commit 很快——同步的 `useLayoutEffect` 链太长、mutation 大量 DOM 节点，一样会把 commit 做成几毫秒甚至更久的长任务（paint 被推迟）；所以「render 可中断」**不能**推广为「React 不会因为 effect 卡帧」。另外 render 阶段抛错可以换一棵 lane 重试，commit 阶段抛错则按子阶段 try/catch 进入错误边界流程，无法「重试到一半的 DOM 操作」。

**追问：commit 阶段能被打断吗？极端情况下 React 怎么办？** 不能主动打断。React 对 commit 的保护是「更快」而非「可中断」：按 `subtreeFlags` 跳过无副作用子树（v18 起移除旧版 effectList 链表、改用 `flags + subtreeFlags` 位图自上而下扫描，依据官方博客与源码现状，未核对应 PR 编号）；真有超长 commit，优化手段在业务侧（拆 effect、减 DOM 变更量）。

### 3.5 一次更新的完整时间线（示例）

```js
// 观测 render/commit/effect 的相对时机（真实项目请用 Profiler，这里用于理解概念）
import { startTransition } from 'react';

function Profile() {
  console.log('① render：函数组件体执行（可被多次调用，见 6.3）');
  useLayoutEffect(() => {
    console.log('③ layout：commit 内同步，paint 之前');
  });
  useEffect(() => {
    console.log('⑤ passive：通常 paint 后的宏任务（Scheduler NormalPriority）');
  });
  return <div>…</div>;
}

setInterval(() => {
  startTransition(() => setState(Date.now()));
  // ② 期间 render 可能被时间片切开：①…（让出）…①…，DOM 未变
  // ④ 浏览器 paint：用户看到新界面
}, 500);
```

---

## 4. 优先级模型演进：expirationTime → lanes

### 4.1 expirationTime 为什么被换掉

**结论**：React 16/17 的优先级单位是 **expirationTime**（一个「最晚可执行时刻」的时间戳数值），它把「多急」压成一个数——不同来源的更新难以分组、超时逻辑和优先级语义搅在一起、无法表达「同一批渲染里包含多个并发来源」。React 18 的并发渲染器正式改用 **lanes（31 位比特位图）**（lanes 实现于 2020~2021 年合入仓库、随 React 18 GA 成为稳定版模型；React 16/17 使用 expirationTime 的结论依据官方博客与社区共识，旧 tag 源码清单未逐版本核验）。

| expirationTime 的问题 | lanes 的解法 |
| --- | --- |
| 单数值：越急的更新数字越小，但「急」和「重要」混为一谈 | 一个 lane 是一个**语义分组**（Sync/Transition/Idle…），不是时间 |
| 两个更新合并 = 取更早的过期时间，丢掉「它们是两件事」的信息 | 位图合并保留全部分组，可整组调度、整组作废 |
| 超时逻辑（expiration 到了必须跑）嵌入优先级本身，改动困难 | 「过期」独立成 bit（`includesExpiredLane` 判定），语义解耦 |
| 无法隔离并发组：一个 transition 的重渲染会拖住另一个 | 多个 TransitionLane 并列，各自独立渲染（19.3 还专门修了 Transition 纠缠问题） |

### 4.2 lanes：31 位比特位图

**机制**（`ReactFiberLane.js`，v19.3.0 已核）：`Lane` 是 1 bit，`Lanes` 是位图；`TotalLanes = 31`（行 41），可用位正好 31 个（JS 位运算安全上限）。主要常量：

```js
// ReactFiberLane.js（v19.3.0，节选，注释里的二进制为原始写法）
export const TotalLanes = 31;                                             // 行 41
export const SyncLane: Lane = /*    */ 0b0000000000000000000000000000010; // 行 47
export const InputContinuousLane: Lane =
                                     /*  */ 0b0000000000000000000000000001000; // 行 51
export const DefaultLane: Lane = /*  */ 0b0000000000000000000000000100000; // 行 54
export const IdleLane: Lane = /*    */ 0b0010000000000000000000000000000;  // 行 107
// 另有 TransitionLanes、RetryLanes、SuspenseLanes 各为一组并列 lane
```

| 操作 | 函数（源码锚点） | 语义 |
| --- | --- | --- |
| 合并 | `ReactFiberLane.js#mergeLanes`（行 792） | `a | b`——一次 setState 登记新 lane、冒泡到根都用它 |
| 取最高 | `#getNextLanes`（行 249） | 从 pending lanes 里选「最优先且非阻塞」的 lane 决定这轮渲染什么 |
| 判阻塞 | `#includesBlockingLane`（行 684） | 是否含同步/输入级 lane（决定能不能让出） |
| 判过期 | `#includesExpiredLane`（行 696） | 是否有 lane 超时（超时转同步，防饿死） |
| flushSync 取道 | `#getNextLanesToFlushSync`（行 363） | `flushSync` 场景下直接取同步待办 |

**为什么用位图**：合并/比较/查询都是 O(1) 位运算；31 个位置天然分层（低位优先级高）；`fiber.lanes`（自己身上的活）与 `fiber.childLanes`（子树聚合，`ReactInternalTypes.js` 行 168/169，v19.3.0 已核）配合，beginWork 能在 O(1) 内判断「这棵子树有没有本轮要处理的活」——这正是 6.4 bailout 的判定依据之一。注意字段名：**当前源码只有 `lanes` 与 `childLanes`**；部分旧文章写的 `laneSiblings`/`siblingLanes` 与 v19.3 源码不符，面试以当前源码为准。

### 4.3 事件优先级到 lane 的映射：离散 / 连续 / 默认

**结论**：React 按触发更新的**事件类型**给更新定优先级——`click`/`input`/`keydown` 等离散交互事件 → SyncLane（最高），`scroll`/`mousemove`/`pointermove` 等连续事件 → InputContinuousLane，其余 → DefaultLane。这套映射是「在输入框里打字永远比滚动跟随先渲染」的底层保证。

映射常量（`react-reconciler/src/ReactEventPriorities.js`，v19.3.0，逐字核对）：

```js
// ReactEventPriorities.js（v19.3.0）
export const DiscreteEventPriority: EventPriority = SyncLane;            // 行 25
export const ContinuousEventPriority: EventPriority = InputContinuousLane; // 行 26
export const DefaultEventPriority: EventPriority = DefaultLane;          // 行 27
```

登记路径：`ReactFiberWorkLoop.js#requestUpdateLane`（行 799）→ `resolveUpdatePriority()` 取当前事件优先级 → `eventPriorityToLane`（`ReactEventPriorities.js` 行 51）转成 lane。react-dom 的事件系统按 DOM 事件类型打上 discrete/continuous/default 标记（映射表在 react-dom-bindings 包内，本文未逐一核对文件名，机制以官方文档口径为准）。

| 更新来源 | lane | Scheduler 侧待遇（见 5.1） | 典型场景 |
| --- | --- | --- | --- |
| 离散事件（click、input、keydown…） | SyncLane | 同步，不等时间片 | 打字、按钮点击 |
| 连续事件（scroll、pointermove…） | InputContinuousLane | 高优先但可切片 | 滚动跟随、拖拽中间态 |
| 其余（定时器、网络回调…） | DefaultLane | NormalPriority，5000ms 超时 | 普通数据更新 |
| `startTransition` 包裹 | TransitionLanes（一组） | NormalPriority + 25ms 让帧策略 | 列表过滤、页面切换 |
| `useDeferredValue` 渲染 | deferred/Transition 族 lane | 低优先让路 | 搜索结果滞后渲染 |
| `flushSync` | SyncLane 强制 | 同步 flush | DOM 测量前强制提交 |

**边界与代价**：事件优先级是「默认值」不是「真相」——同一个 handler 里，`setState` 跟着事件走，但被 `startTransition` 包住的更新会被改写成 TransitionLane；`flushSync` 则强制走 SyncLane（`ReactFiberWorkLoop.js#flushSyncWork`，行 1948）。**legacy 模式没有这套模型**：`requestUpdateLane` 源码第一分支，非 ConcurrentMode 直接 `return SyncLane as Lane`——一切更新同步（v19.3.0 源码逐字核对），这也是 6.1 节 legacy 与并发根差异的源码证据。

---

## 5. Scheduler：时间切片与协作调度

### 5.1 定位与优先级表

**结论**：Scheduler（`packages/scheduler` 独立包）只回答一个问题——**「现在该不该让 reconciler 干活、干多久、先干谁」**。reconciler 管「算什么」，Scheduler 管「什么时候算」。它维护 5 级优先级和两个小顶堆队列，用宏任务把控制权还给浏览器，实现毫秒级时间切片（基准片 5ms；非 Idle 并发路径另有 25ms 预算，见 5.3）。

| PriorityLevel | 值 | 超时（v19.3.0 `SchedulerFeatureFlags.js` 已核） | 典型用途 |
| --- | --- | --- | --- |
| ImmediatePriority | 1 | `-1`（立即） | 同步 DOM 操作兜底 |
| UserBlockingPriority | 2 | `userBlockingPriorityTimeout = 250` | 交互反馈 |
| NormalPriority | 3 | `normalPriorityTimeout = 5000` | 普通渲染、**passive effects 的 flush** |
| LowPriority | 4 | `lowPriorityTimeout = 10000` | Transition 类工作 |
| IdlePriority | 5 | `maxSigned31BitInt`（近乎无限） | 空闲任务 |

优先级常量定义在 `SchedulerPriorities.js`（v19.3.0 已核：`NoPriority=0` 至 `IdlePriority=5`）；**lane 优先级与 Scheduler 优先级是两套体系**，render lane 决定「这轮更新多重要」，Scheduler priority 决定「这个任务何时/多久跑」，映射发生在 renderRoot 调度处。

### 5.2 为什么是 MessageChannel 宏任务

**结论**：Scheduler 把「每个切片」排成一个**宏任务**——DOM 环境优先用 `MessageChannel`（`port.postMessage`），Node 用 `setImmediate`，都没有才 `setTimeout`。选宏任务是为了把控制权真正交还浏览器（让渲染、输入有机会插进来）；选 `MessageChannel` 是因为它**没有 `setTimeout` 的 4ms 最小钳制**，让出成本最低。

源码（`packages/scheduler/src/forks/Scheduler.js`，v19.3.0 行 530~561，节选；分支判定顺序按源码：**先 Node/旧 IE 的 `setImmediate`，再 `MessageChannel`，最后 `setTimeout`**）：

```js
// Scheduler.js（v19.3.0 fork，行 530~561，节选）
let schedulePerformWorkUntilDeadline;
if (typeof localSetImmediate === 'function') {
  // Node.js and old IE.
  schedulePerformWorkUntilDeadline = () => {
    localSetImmediate(performWorkUntilDeadline);        // 行 544
  };
} else if (typeof MessageChannel !== 'undefined') {
  // DOM and Worker environments.
  // We prefer MessageChannel because of the 4ms setTimeout clamping.
  const channel = new MessageChannel();
  const port = channel.port2;
  channel.port1.onmessage = performWorkUntilDeadline;   // 行 551
  schedulePerformWorkUntilDeadline = () => {
    port.postMessage(null);
  };
} else {
  // We should only fallback here in non-browser environments.
  schedulePerformWorkUntilDeadline = () => {
    localSetTimeout(performWorkUntilDeadline, 0);       // 行 559
  };
}
```

三个分支的官方理由（源码注释）：`setImmediate` **不阻止 Node 进程退出、且执行更早**（Node/旧 IE 分支，注释引用 issue #20756）；`MessageChannel` **避开 `setTimeout` 的 4ms 钳制**（浏览器 DOM/Worker 环境的默认选择）；`setTimeout` 只是非浏览器环境的兜底。

| 候选 | 为什么不用 |
| --- | --- |
| `setTimeout(fn, 0)` | 有 **≥4ms 最小钳制**（HTML 标准），密集让出时每个切片白付 4ms；嵌套超过 5 层后钳制更严 |
| 微任务（`Promise.then`/`queueMicrotask`） | 微任务 checkpoint 在**当前 task 收尾时清空**，根本不给浏览器渲染/输入的机会——等于没让出（微任务饿死渲染的机制见 [事件循环 8.1](../javascript/event-loop.md)） |
| `requestAnimationFrame` | 时机绑死在「下一帧渲染前」，帧率低时调度粒度太粗，且后台不触发 |
| `MessageChannel` | postMessage 入队的 task 无钳制、后台标签页仍触发——**React 在浏览器 DOM/Worker 环境的选择**（Node 分支优先 `setImmediate`） |

**边界与代价**：宏任务排队意味着「让出后必然排在队尾」——期间别的宏任务（包括别的页面脚本、输入事件）可以插队；这正是优先级队列存在的意义（见 5.4）。后台标签页的定时器会被浏览器节流，`MessageChannel` 例外（无钳制）——所以后台的 Transition 渲染仍能推进。

### 5.3 时间切片：到期判定与让出节奏

**机制**（v19.3.0 `Scheduler.js` 节选；省略 profiling 分支与部分注释，保留 `enableAlwaysYieldScheduler` 门控与 `needsPaint` 早退分支，行号已核）：

```js
// Scheduler.js#workLoop（行 193，节选）
function workLoop(initialTime: number) {
  let currentTime = initialTime;
  advanceTimers(currentTime);
  currentTask = peek(taskQueue);
  while (currentTask !== null) {
    if (!enableAlwaysYieldScheduler) {
      if (currentTask.expirationTime > currentTime && shouldYieldToHost()) {
        // This currentTask hasn't expired, and we've reached the deadline.
        break;                                   // 任务没过期但到 deadline：跳出，续体重排
      }
    }
    // …执行 currentTask.callback（profiling 与错误处理省略）
  }
}

// Scheduler.js#shouldYieldToHost（行 459）
function shouldYieldToHost(): boolean {
  if (!enableAlwaysYieldScheduler && enableRequestPaint && needsPaint) {
    // Yield now.                                // 有待渲染帧：立即让出
    return true;
  }
  const timeElapsed = getCurrentTime() - startTime;
  if (timeElapsed < frameInterval) {
    // The main thread has only been blocked for a really short amount of time;
    // smaller than a single frame. Don't yield yet.
    return false;
  }
  // Yield now.
  return true;                                   // frameInterval = frameYieldMs = 5ms
}
```

两个让出触发点都在 **Scheduler 侧**：`shouldYieldToHost` 的 **5ms 基准片**（`frameInterval = frameYieldMs = 5`），以及 `needsPaint` 早退——有待渲染帧时立即让出（配合 `requestPaint`，受 `enableRequestPaint` flag 控制）；`enableAlwaysYieldScheduler` 是默认关闭的实验 flag。注意 reconciler 的并发循环内部还有**自己的预算**（3.3 的 25/5ms 双预算）：19.3 默认路径下，非 Idle 并发渲染实际按 25ms 让出，5ms 是 Scheduler 级基准与 Idle 路径的预算。

一次并发渲染切片的完整循环：

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant R as Reconciler
    participant B as 浏览器事件循环
    S->>B: port.postMessage（排一个宏任务）
    B->>S: 宏任务执行 performWorkUntilDeadline
    S->>R: flushWork → renderRootConcurrent（workInProgress 从断点续跑）
    R->>S: 让出：非 Idle lane 干满 ~25ms（workLoopConcurrent 预算）/ Idle 5ms，到期 return
    S->>B: 让出：渲染/输入/其他宏任务可插入
    B->>S: 继续任务（expirationTime 未到）→ 再 postMessage 排下一个宏任务
    Note over S,R: 5ms（frameYieldMs）是 Scheduler 级基准与 Idle 路径预算，非 Idle 并发按 25ms 让出（见 3.3）；若期间来了更高优先级更新：lane 变化 → prepareFreshStack，重放（见 6.3）
```

**边界与代价**：时间切片有固定税——毫秒级的让出（5ms 基准 / 非 Idle 并发 25ms）、堆操作、`getCurrentTime` 检查。**同步 lane（离散事件）不走切片**：`workLoopSync` 一口气跑完，因为用户刚点击，最慢的一步反而是再等一个宏任务。切片也不是无限细：任务本身的 callback 是一次完整的「续跑」，React 不在 fiber 更细的粒度上强制让出。

### 5.4 两个小顶堆：就绪队列与延迟队列

**机制**：Scheduler 内部是两个 MinHeap——`timerQueue`（按 `startTime` 排序的未到期任务）与 `taskQueue`（按 `expirationTime = startTime + timeout` 排序的就绪任务）；`scheduleCallback` 入队时若任务未到 `startTime` 进 timerQueue 并设 `hostTimeout` 定时搬运；到期或高优任务到达时重排队头。让出后 `performWorkUntilDeadline` **始终取 taskQueue 队头**——队头可被更高优先级任务顶替，这就是「插队」的实现。

**边界与代价**：Scheduler 是**协作式**调度——没有抢占能力，最高优先级任务也得等当前正在执行的 callback 单元结束；配合「lane 过期转同步」的兜底（`includesExpiredLane`），既保证高优尽量先走，又保证低优不饿死。

---

## 6. 并发渲染落地：createRoot、可中断与重放、bailout

### 6.1 createRoot 与 legacy ReactDOM.render：根上的差别

**结论**：**React 18 起（2022-03），`createRoot` 创建的并发根默认并发渲染**；`ReactDOM.render` 保留为 legacy 模式——所有更新走 SyncLane 同步渲染、不支持 startTransition/useDeferredValue 的并发语义。两者不是「旧 API 换新名字」，是两种调度模型。

| 维度 | `ReactDOM.render`（legacy） | `createRoot`（concurrent，React 18+ 默认） |
| --- | --- | --- |
| 更新 lane | 一律 SyncLane（`requestUpdateLane` 源码：非 ConcurrentMode 直接 return SyncLane，v19.3.0 已核） | 按事件优先级/Transition 分 lane |
| 渲染方式 | `renderRootSync`，不可中断 | `renderRootConcurrent`，可切片可抢占 |
| `startTransition`/`useDeferredValue` | 无并发语义（警告或降级） | 生效 |
| 自动批处理 | 仅 React 事件内 | 所有事件（定时器、Promise 回调内也批，React 18 归属） |
| 状态 | 官方弃用，仍可用 | 官方推荐，且新特性只在此可用 |

```js
// React 18+ 标准入口
import { createRoot } from 'react-dom/client';
const root = createRoot(document.getElementById('root'));
root.render(<App />);
```

**两个相邻但不同考点（版本归属单独注明）**：React 17 的事件委托从 `document` 改挂到 **root 容器**（官方 v17 博客），解决的是「多个 React root 共存时事件互踩」与渐进升级问题——**它不等于并发渲染**，只是为 18 铺路；React 18 的自动批处理把「事件外 setState 的多次渲染合并成一次」也归到 18 的行为变化。面试把「17 委托变化」和「18 并发默认」答混是高频扣分点。

**追问：flushSync 为什么能「逃出」并发？** 它强制同步 flush 当前所有同步级更新（`ReactFiberWorkLoop.js#flushSyncWork`，行 1948），用空间换时序：render + commit 立刻完整跑完，代价是放弃该次更新的切片与过渡。适合「必须先拿到最新 DOM 再测量」的少数场景，滥用等于手动回到同步渲染。

### 6.2 可中断与重放：组件函数可能被调用多次

**结论**：并发渲染下，**组件函数（render 阶段的纯计算）不保证「一次更新只调用一次」**——被更高优先级抢占后整轮渲染重放、被时间片切开后按断点续跑（续跑不重复调用）、StrictMode 在开发期还会刻意双调用。推论是 React 的铁律：**render 阶段必须纯——不能发请求、不能写 ref、不能订阅外部系统、不能改任何外部状态**。

```mermaid
flowchart TB
    A["低优 Transition 渲染中<br/>（算到一半）"] -->|"{高优离散事件插入<br/>lane 变化"| B["prepareFreshStack<br/>丢弃 workInProgress 半成品"]
    B --> C["高优 SyncLane 渲染<br/>一口气跑完 → commit → paint"]
    C --> D["低优 lane 重新入队<br/>从新 current 开始重放"]
    D --> E["重放完成 → commit"]
    A -.->|"若只是时间片到期（同 lane）"| F["保存 workInProgress<br/>下一宏任务断点续跑，不重放"]
```

| 机制 | 组件函数调用次数 | 本质 |
| --- | --- | --- |
| 时间片到期让出 | 不多调（断点续跑） | `workInProgress` 指针保住了进度 |
| 更高优先级抢占 | **重放整轮**（从新 current 重新 begin） | 半成品作废：pure 计算丢了就丢，代价可承受 |
| StrictMode 双调用 | 开发期固定 2 次 | **人为**的副作用侦测（成对调用 setup/cleanup、双渲染），与并发重放无关但同向 |
| render 阶段 setState | 可能再触发渲染（渲染期更新的特殊路径） | 官方不建议，属于「非官方支持」的回退行为（`requestUpdateLane` 源码注释） |

**边界与代价**：重放的真实成本 = 该子树从新 current 重算的纯计算时间（不含 DOM 写入）。绝大多数低优更新**不会**被打断——打断需要恰好在渲染期间来一个更高优先级更新；但「不会经常发生」不等于「可以写副作用」，抢占是并发模型的一等公民行为。**必须写外部交互怎么办**：放进 effect（commit 后的确定性时机，见 [Effects 与生命周期](effects-and-lifecycle.md)）或事件处理器。

**实践**：把「render 里禁止出现的三件事」（改 ref/模块变量、发请求、订阅事件）写进 code review 清单；`useState` 初始化器、`useMemo`/reducer 里同样适用——它们都在 render 阶段执行。Hooks 的执行模型见 [Hooks 机制](hooks-mechanics.md)。

### 6.3 bailout：跳过不必要的工作

**结论**：bailout（提前退出）是 Fiber 对「这棵子树没变化」的短路——beginWork 发现**本节点 lane 没有本轮要处理的优先级、且子树聚合 lane 也没有**（`childLanes` 不含），直接 `bailoutOnAlreadyFinishedWork`（`ReactFiberBeginWork.js`，行 466 等调用点，v19.3.0 已核）复用 current fiber，整棵子树不入队重算。

| bailout 成立条件 | 什么时候失效（deopt） |
| --- | --- |
| 本节点 `lanes` 与子树 `childLanes` 都不含本轮 lane | context value 变了——consumers 强制重扫，祖先也要重新下钻 |
| 组件 memo：`React.memo` 比较后 props 相同 | props 比较不等（浅比较/自定义比较函数返回 false） |
| `useMemo`/`useCallback` deps 不变 | deps 变化重算；比较本身也有成本 |
| class 组件 `shouldComponentUpdate` 返回 false | 返回 true / 继承未实现 |
| 父级已 bailout 但子树有脏 lane | `childLanes` 聚合不为空——只跳过干净分支 |

**机制细节**：context 是 bailout 的经典例外——`ReactFiberBeginWork.js` 的 bailout 路径里明确有 `hasContextChanged`（读 `current.childLanes` 与 renderLanes，行 1020，v19.3.0 已核）参与判定，provider 上游变化时下游不能短路。

**边界与代价**：bailout 不是免费的——比较 props、维护 `childLanes` 聚合、memo 的浅比较本身都是 render 成本；**对天然每次都变的组件加 memo 是负优化**。所有性能手段（memo/useMemo/useCallback/不可变数据）的统一目标就是「让 bailout 尽可能成立」，工程取舍见 [性能优化](performance-optimization.md)。

**追问：bailout 和「跳过 render 阶段」是一回事吗？** bailout 跳过的是「该 fiber 及其干净子树的 begin/complete 工作」，但这轮 render 仍会从根走下来扫到它（位图聚合让这一趟很便宜）；真正的「零成本」只有元素引用未变（`Object.is` 命中）时的快速路径。两者是不同程度的短路，不是同义词。

---

## 7. 提交后的 Effect 调度：layout 同步，passive 异步

### 7.1 layout effect：commit 内同步执行

**结论**：`useLayoutEffect`（和 class 的 `componentDidMount/DidUpdate`、ref attach）在 commit 的 **layout 子阶段同步执行**——在浏览器 paint 之前。它存在的唯一理由：**给你一个「DOM 已就位、用户还没看到」的窗口，读完立刻写，不闪**。

| 时机点 | 执行内容 | 源码锚点（v19.3.0 已核） |
| --- | --- | --- |
| mutation 子阶段 | DOM 写入完成；将要卸载的组件执行 cleanup/`componentWillUnmount` | `ReactFiberCommitWork.js#commitMutationEffects` |
| current 切换 | `root.current = finishedWork` | WorkLoop 行 4051 |
| layout 子阶段 | `useLayoutEffect` cleanup → setup；ref attach；class 生命周期 | `ReactFiberCommitEffects.js#commitHookLayoutEffects`（行 97）、`#commitClassLayoutLifecycles`（行 340） |

```js
// 经典不闪场景：测量后立刻定位（measure-then-write）
function Tooltip({ target }) {
  const ref = useRef(null);
  useLayoutEffect(() => {
    // 此时 DOM 已挂载但还没 paint：读 → 写一气呵成，用户看不到「先出现在左上角」的中间帧
    const rect = target.getBoundingClientRect();
    ref.current.style.transform = `translate(${rect.right + 8}px, ${rect.top}px)`;
  }, [target]);
  return <div ref={ref} className="tooltip">…</div>;
}
```

**边界与代价**：layout 同步段是 commit 的一部分——**它越长，paint 越晚**；绝对不要在这里做重计算或同步网络请求。

### 7.2 passive effect：NormalPriority 宏任务异步 flush

**结论**：`useEffect` 不在 commit 阶段执行——commitRoot 结束前只**登记**一次异步 flush：`scheduleCallback(NormalSchedulerPriority, …)`（`ReactFiberWorkLoop.js#commitRoot` 内，行 3806，v19.3.0 已核）。所以正确口径是「**通常** paint 之后」：React 17 起 passive effects 经 Scheduler 排期，多数情况下等浏览器 paint 完，再在**之后的宏任务**里由 Scheduler 排期执行。但 React 18 起有一个官方例外——**离散输入（discrete input：click、keydown 这类影响下一次交互的事件）触发的更新，其 effect 在 render commit 时同步 flush**，保证在下一次离散输入前生效、可能早于 paint（官方说明见 [reactwg/react-18#128](https://github.com/reactwg/react-18/discussions/128)）；非离散事件的「defer until after paint」口径不变（官方原话：in most cases…though not always, if there's remaining time in the frame）。

| 维度 | layout effect | passive effect |
| --- | --- | --- |
| 执行时机 | commit 内同步，paint 前 | Scheduler NormalPriority 宏任务，**通常** paint 后；离散输入触发的更新例外（React 18 起同步 flush，可能 paint 前） |
| 可中断性 | 不可（commit 段） | 所在宏任务内不可断，但**可被更高优先级渲染推迟** |
| 每次提交都跑吗 | 有标记才跑（`flags` 位图判定） | 有标记才跑；整批一次 flush |
| flush 内顺序 | 自上而下（按树序） | **先整树 cleanup（unmount），再整树 setup（mount）** |
| 源码锚点 | `ReactFiberCommitEffects.js#commitHookLayoutEffects` | `ReactFiberWorkLoop.js#flushPassiveEffects`（行 4691）/`#flushPassiveEffectsImpl`（行 4728）；hook 侧 `#commitHookPassiveMountEffects`/`#commitHookPassiveUnmountEffects`（`ReactFiberCommitEffects.js` 行 305/318） |

**机制**：flushPassiveEffects 先处理上一次提交遗留的 unmount 队列，再处理本次的 mount 队列；「cleanup 全部先于 setup」保证成对效应的时序确定性（StrictMode 的 mount→cleanup→mount 模拟也是基于同一顺序）。被动 effects 与 lane 也有关系：flush 会带上登记时的 lanes 记录，供卸载/挂载判断使用。

**边界与代价**：passive 异步化让「render → commit → paint」的关键路径不受 effects 拖累，但带来两个工程约束：一是 cleanup 可能在**很久之后**才执行（低优先级 + 忙碌主线程会推迟 flush），依赖「卸载立刻清理」的假设不成立；二是 effect 内 setState 会再触发一轮渲染（异步级联），链路长时会表现为「界面闪烁两次」。时机细节与常见坑的完整清单见 [Effects 与生命周期](effects-and-lifecycle.md)。

**追问：useEffect 的代码会和用户输入抢主线程吗？** 会——它通常是 NormalPriority 的宏任务（离散输入触发的更新会同步执行），不是空闲时间任务；大量重 effect 一样造成输入延迟。要「真正空闲再跑」的语义用 `requestIdleCallback`/`scheduler.postTask` 自行实现，React 不替你做。

---

## 8. 选型视角：并发渲染解决了什么、没解决什么

### 8.1 解决了什么

| 问题 | 并发渲染的答案 | 兑现机制 |
| --- | --- | --- |
| 长渲染锁死输入 | 渲染切片 + 高优插队 | 时间切片（5.3）+ 离散事件 SyncLane（4.3） |
| 「全部都要立刻算」的调度困境 | 优先级表达：急的先算、缓的让路 | lanes 模型（4.2） |
| 大列表过滤时输入卡顿 | `startTransition`：输入立刻响应，列表慢慢算 | TransitionLane + 25ms 让帧策略（3.3） |
| 中间态闪跳/瀑布 | Suspense + 过渡语义：旧 UI 保持到新内容就绪 | render 可重放 + commit 原子提交（3.4） |
| 打字丢帧 | 离散事件优先级天花板 | DiscreteEventPriority = SyncLane（4.3） |

### 8.2 没解决什么：总渲染量不变，只优化响应性

**结论**：并发渲染**不减少任何一次 diff、任何一次组件函数调用**——它把固定的工作量重新分配「什么时候算」，而不是把工作变少。CPU 总账没有变好，变好的是用户感知（先响应、先看到关键内容）。

| 收益不明显的场景 | 原因 | 应对 |
| --- | --- | --- |
| 页面本身很轻（毫秒级渲染） | 切片税 > 收益，白付调度成本 | 维持默认即可，不必上 Transition |
| 单个组件 render 极重（一次算几万行） | 切片粒度是 fiber 单元，单个函数内不可中断（3.3 边界） | 拆组件/拆计算，或虚拟化（[性能优化](performance-optimization.md)） |
| 渲染重且无法 bailout | 总量没变，只是分摊到多帧，「最终一致」反而更晚 | 减少渲染量（memo/不可变数据）才是正解 |
| 同步依赖 DOM 时序的逻辑 | flushSync/`useLayoutEffect` 走同步路径，并发帮不上 | 少用，只在必要处 |
| 想解决「数据获取慢」 | 并发渲染只调度 CPU，不调度 IO；Suspense 配合的是「展示顺序」，请求还是要后端/缓存层快 | RSC/缓存/预取（[SSR 与 Server Components](ssr-and-server-components.md)） |
| legacy 模式（`ReactDOM.render`） | 无并发调度，本文机制大半不生效 | 升级到 `createRoot` |

**选型/架构判断**：并发特性的收益 = 「渲染时长与交互频率的乘积」。交互密集 + 渲染较重（编辑器、看板、大表格过滤）收益最大；静态展示页几乎无感。React 19/19.3 的方向（ViewTransition、Transition 独立渲染）都是把「过渡体验」做细，而不是提高吞吐——评估升级收益时按这个口径想，不要期待并发让基准渲染变快。

**一句话**：并发渲染买的是「主线程永远留给最重要的那件事」；如果最重要的那件事本身就是全部工作量，那这笔预算买不来更多的算力。

---

## 9. 高频面试追问集

**Q1：Fiber 是什么？**
期望答案：分两层——数据结构：把组件树链表化的工作单元（FiberNode，`return/child/sibling` 指针 + `memoizedProps/memoizedState/lanes/alternate`）；架构：可中断、可恢复、按优先级重排的增量渲染，进度保存在指针而非调用栈上。React 16 引入（2017-09），18 起并发默认。

**Q2：为什么链表能中断、递归不能？**
期望答案：递归的暂停点在 JS 调用栈，栈不可暂停不可序列化；链表化后「遍历到哪」就是一个指针（`workInProgress`），保存指针即保存进度，恢复 = 从指针继续循环。协程语义：随时让出、由调度器决定谁继续。

**Q3：双缓冲是什么？为什么要两棵树？**
期望答案：current（屏幕正显示）与 workInProgress（正在计算）两棵树经 `alternate` 互指，`createWorkInProgress` 复用备用节点（只换 pendingProps、清 flags），`stateNode` 共享 DOM；commit 时切换 `root.current`。两棵树保证「渲染全程屏幕不空」+ 备用树零分配复用；上限两棵，被抢占的半成品直接作废重放。

**Q4：render 和 commit 怎么分工？为什么 commit 不可中断？**
期望答案：render（beginWork 自上而下 + completeWork 自下而上）是纯计算，可中断可重放；commit（beforeMutation/mutation/layout 同步 + passive 异步）集中写 DOM。mutation 写一半让出会有中间态与悬空引用；layout 的价值就是 paint 前同步读写；且 commit 只执行被标记副作用，本身通常很短。

**Q5：beginWork 和 completeWork 各干什么？为什么要两趟？**
期望答案：beginWork 算结构——调组件函数、reconcileChildren diff 出 child fiber，自上而下；completeWork 算表现——创建/diff DOM 实例与 props，冒泡 `flags/subtreeFlags/childLanes`，自下而上。孩子 diff 决定父级实例是否重建，数据依赖决定先下后上。

**Q6：lanes 相比 expirationTime 好在哪？**
期望答案：lane 是语义分组位图而非时间戳——合并保留多组信息、可隔离并发组（多个 Transition 独立渲染）、过期判定独立成 bit、O(1) 位运算配合 `childLanes` 聚合实现子树级短路。expirationTime 把「多急」压成一个数，无法表达「两件事」。

**Q7：Scheduler 为什么选 MessageChannel 而不是 setTimeout 或微任务？**
期望答案：选宏任务是为了把控制权交还浏览器让渲染/输入插队；`setTimeout` 有 4ms 钳制，密集切片成本高；微任务在当前 task 收尾清空、不让出渲染机会；`MessageChannel` postMessage 无钳制、后台可跑（源码注释明说这个理由）。

**Q8：时间片是多少？19.3 的 25ms 是什么？**
期望答案：Scheduler 基准片 5ms（`frameYieldMs = 5`，`shouldYieldToHost` 判定）；19.3 的 `workLoopConcurrent` 对 Transition/Retry 用 25ms 预算且隔帧让出——官方注释：宁可把动画降到 30fps 也不让频繁动画任务饿死 React 渲染。同步 lane 不切片，一口气跑完。

**Q9：createRoot 和 ReactDOM.render 的区别？版本归属？**
期望答案：18 起 `createRoot` 默认并发——按事件优先级分 lane、可切片可抢占、支持 startTransition；legacy `render` 所有更新 SyncLane 同步（`requestUpdateLane` 源码分支为证）。另注：17 是事件委托移到 root 容器，18 才是并发默认，别答混。

**Q10：组件函数为什么可能被调用多次？和 StrictMode 双调用什么关系？**
期望答案：并发下被更高优先级抢占 → `prepareFreshStack` 丢弃半成品、从新 current 重放；时间片让出则是断点续跑不重调。StrictMode 是开发期人为双调用侦测副作用，与并发重放机制无关但同向——都要求 render 纯。推论：render 里不能写 ref/发请求/订阅。

**Q11：bailout 什么时候成立、什么时候失效？**
期望答案：本节点 lanes 与子树 childLanes 都不含本轮 lane → `bailoutOnAlreadyFinishedWork` 复用 current；memo props 相同、deps 不变、SCU false 都是让条件成立的手段。context 变化会 deopt bailout 强制重扫；比较本身有成本，给每次都变的组件加 memo 是负优化。

**Q12：useLayoutEffect 和 useEffect 的执行时机，底层怎么实现的？**
期望答案：layout 在 commit 的 layout 子阶段同步执行（paint 前，measure-then-write 不闪）；useEffect 在 commitRoot 结束前被 `scheduleCallback(NormalSchedulerPriority, …)` 登记为异步 flush，**通常** paint 后的宏任务执行（React 17 起口径），但 React 18 起离散输入触发的更新同步 flush、可能早于 paint（reactwg/react-18#128）；一次 flush 内整树 cleanup 先于 setup。细节见 effects-and-lifecycle 专题。

**Q13：并发渲染让页面变快了吗？**
期望答案：没有——总渲染量不变，只优化响应性（谁先算、能不能让路）；重渲染无法 bailout 时「最终一致」甚至更晚。收益 = 渲染时长 × 交互频率；轻页面几乎无感。能主动说出「没解决什么」是加分项。

---

## 10. 参考资料

官方文档与博客：

- React 19.3 发布公告（2026-09-09，本文版本基线）：<https://react.dev/blog/2026/09/09/react-19-3>
- React 版本页（v19.3.0，2026-09-09）：<https://react.dev/versions>
- React v16.0（Fiber 架构首次上线，2017-09-26）：<https://react.dev/blog/2017/09/26/react-v16.0>
- React v17.0（事件委托移至 root，2020-10-20）：<https://react.dev/blog/2020/10/20/react-v17>
- React 18 升级指南（createRoot 替代 render，2022-03-08）：<https://react.dev/blog/2022/03/08/react-18-upgrade-guide>
- StrictMode（开发期双渲染/成对 effect）：<https://react.dev/reference/react/StrictMode>
- useEffect（「通常 paint 后 + 离散输入例外」官方口径）：<https://react.dev/reference/react/useEffect>；React 18 离散输入同步 flush 官方说明：<https://github.com/reactwg/react-18/discussions/128>
- startTransition：<https://react.dev/reference/react/startTransition>
- Fiber 架构社区长文（Andrew Clark，概念层经典参考）：<https://github.com/acdlite/react-fiber-architecture>

源码锚点（本文已对照 [v19.3.0 tag](https://github.com/facebook/react/tree/v19.3.0/packages/react-reconciler/src) 逐个核实的函数/行号）：

- [ReactFiberWorkLoop.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactFiberWorkLoop.js)：`#scheduleUpdateOnFiber`(957)、`#requestUpdateLane`(799)、`#performWorkOnRoot`(1137)、`#discreteUpdates`(1880)、`#flushSyncWork`(1948)、`#prepareFreshStack`(2023)、`#renderRootSync`(2623)、`#workLoopSync`(2772)、`#renderRootConcurrent`(2779)、`#workLoopConcurrent`(3056)、`#workLoopConcurrentByScheduler`(3073)、`#performUnitOfWork`(3081)、`#completeUnitOfWork`(3368)、`#commitRoot`(3725)、`#flushPassiveEffects`(4691)/`#flushPassiveEffectsImpl`(4728)
- [ReactFiberBeginWork.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactFiberBeginWork.js)：`#reconcileChildren`(339)、`#beginWork`(4226)、`bailoutOnAlreadyFinishedWork`（多个调用点）
- [ReactFiberCompleteWork.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactFiberCompleteWork.js)：`#completeWork`(1082)
- [ReactFiberCommitWork.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactFiberCommitWork.js)：`#commitBeforeMutationEffects`(352)、`#commitMutationEffects`(2027)、`#commitLayoutEffects`(3063)
- [ReactFiberCommitEffects.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactFiberCommitEffects.js)：`#commitHookLayoutEffects`(97)、`#commitHookEffectListMount`(141)、`#commitHookPassiveMountEffects`(305)、`#commitHookPassiveUnmountEffects`(318)、`#commitClassLayoutLifecycles`(340)、`#commitClassDidMount`(497)
- [ReactFiberLane.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactFiberLane.js)：`TotalLanes`(41)、`SyncLane`(47)、`#getNextLanes`(249)、`#includesBlockingLane`(684)、`#includesExpiredLane`(696)、`#mergeLanes`(792)
- [ReactFiber.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactFiber.js)：`#createWorkInProgress`(323)
- [ReactFiberHooks.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactFiberHooks.js)：`#renderWithHooks`(505)
- [ReactInternalTypes.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactInternalTypes.js)：Fiber 类型（`subtreeFlags`(165)、`lanes`(168)、`childLanes`(169)、`alternate`(174)）
- [ReactEventPriorities.js](https://github.com/facebook/react/blob/v19.3.0/packages/react-reconciler/src/ReactEventPriorities.js)：三个事件优先级常量(25~27)、`#eventPriorityToLane`(51)
- Scheduler：[SchedulerPriorities.js](https://github.com/facebook/react/blob/v19.3.0/packages/scheduler/src/SchedulerPriorities.js)、[SchedulerFeatureFlags.js](https://github.com/facebook/react/blob/v19.3.0/packages/scheduler/src/SchedulerFeatureFlags.js)（`frameYieldMs = 5` 等）、[forks/Scheduler.js](https://github.com/facebook/react/blob/v19.3.0/packages/scheduler/src/forks/Scheduler.js)（`#workLoop`(193)、`#shouldYieldToHost`(459)、`performWorkUntilDeadline`(498)、MessageChannel 选择(546~551)）

未逐项核验、按官方博客与社区共识表述的点：expirationTime→lanes 的具体合入版本（16/17 用 expirationTime 的结论）、effectList→subtreeFlags 重构的 PR 编号（React 18 归属）、react-dom-bindings 内 discrete/continuous 事件映射的具体文件名。19.3 的 `workLoopConcurrent`/`workLoopConcurrentByScheduler` 双变体由内部 flag 切换，flag 名称未核。

兄弟专题：[JSX 与虚拟 DOM](jsx-and-virtual-dom.md)（元素→Fiber 的上游）、[Diff 与 Keys](diff-and-keys.md)（reconcileChildren 的 diff 规则）、[Hooks 机制](hooks-mechanics.md)（`memoizedState` 链表与 Hooks 调度）、[Effects 与生命周期](effects-and-lifecycle.md)（第 7 章的完整展开）、[事件系统与表单](event-system-and-forms.md)（事件优先级的来源）、[性能优化](performance-optimization.md)（bailout 的工程兑现）、[React 19 与并发特性](react19-and-concurrency.md)（startTransition/use 的 API 层）、[SSR 与 Server Components](ssr-and-server-components.md)（hydration 的 Fiber 侧）、[事件循环](../javascript/event-loop.md)（MessageChannel/宏任务的宿主机制）

---

## 附：一页速记

**为什么与结构**
1. Fiber 两层含义：链表化工作单元（数据结构）+ 可中断恢复的增量渲染（架构）；16 引入、18 并发默认、17 只改了事件委托位置。
2. 可中断的前提 = 遍历进度从调用栈搬到指针：`workInProgress` 指向哪，下一轮从哪继续。
3. FiberNode 关键字段：`tag/type/stateNode`（身份与宿主实例）、`return/child/sibling`（链表）、`memoizedProps/memoizedState`（已提交状态）、`lanes/childLanes`（调度位图）、`alternate`（双缓冲）、`flags/subtreeFlags`（副作用，v18 起替代 effectList）。
4. 双缓冲：current ↔ workInProgress 经 `alternate` 互指，`createWorkInProgress` 复用备用节点、共享 DOM；commit 后交换 current；被抢占的半成品作废重放。

**两阶段与调度**
5. render（beginWork ↓ 算结构 + completeWork ↑ 算表现并冒泡 flags/lanes）可中断；commit（beforeMutation/mutation/layout 同步 + passive 异步）不可中断——DOM 一致性与布局一致性优先。
6. 恢复语义：同 lane 断点续跑；lane 变化 `prepareFreshStack` 丢弃重放；过期 lane（`includesExpiredLane`）转同步防饿死。
7. lanes：31 位位图，`mergeLanes` 合并、`getNextLanes` 取最高；离散事件=SyncLane、连续=InputContinuousLane、默认=DefaultLane（ReactEventPriorities.js）；legacy 模式一律 SyncLane。
8. Scheduler：5 级优先级 + 250/5000/10000ms 超时；宏任务用 MessageChannel（无 4ms 钳制，源码注释明说）；5ms 基准片（`shouldYieldToHost`/`frameYieldMs`）；19.3 对 Transition/Retry 用 25ms 预算隔帧让出；两个 MinHeap，让出后取队头可被插队。
9. createRoot（18+ 默认并发）vs ReactDOM.render（legacy 全 SyncLane）；flushSync 是逃回同步的逃生舱。
10. 组件函数可能被多次调用（抢占重放 + StrictMode 开发期双调用）→ render 必须纯；副作用放 effect 或事件处理器。
11. bailout：子树 lanes 干净即短路复用（`bailoutOnAlreadyFinishedWork`）；context 变化 deopt；memo/useMemo 的目标是让 bailout 成立，别给每次都变的组件加。
12. effect 调度：layout 在 commit 内同步（paint 前，measure-then-write）；useEffect 由 `scheduleCallback(NormalPriority)` 登记、**通常** paint 后宏任务 flush（例外：离散输入触发的更新 React 18 起同步 flush，可能提前到 paint 前），先整树 cleanup 后 setup。

**边界与选型**
13. 并发渲染不减工作量，只重排「什么时候算」：收益 = 渲染时长 × 交互频率；单组件 render 极重时切片无效（粒度是 fiber 单元）；IO 慢不归并发管。
14. commit 不可中断 ≠ commit 很快：layout effect 链太长照样推迟 paint。
15. 「宏任务/微任务」配合口诀：React Scheduler 用宏任务（让出渲染），Vue nextTick 用微任务（渲染前批量 flush）——目的相反，机制见事件循环专题。

**一句话**
> Fiber 的一切设计都在回答同一个问题：主线程只有一个，谁该在什么时候用它——链表化让「干到一半」可以停下来，lanes 让「谁更重要」可以算出来，Scheduler 让「停下之后怎么办」变成一个队列问题，而 commit 的不可中断保住了用户看到的每一帧都是一致的。
