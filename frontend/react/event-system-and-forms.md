# 合成事件系统与表单处理

> 一句话概括：你在 JSX 里写的 `onClick` 从来没有绑到那个 button 上——React 把全部事件委托到 root 容器、统一派发 `SyntheticEvent` 包装对象，并借同一套机制给每个事件标注调度优先级；
> 表单则是这套事件系统的最大客户——从受控组件的逐键 `setState`，到 React 19 用 `<form action>` 把提交整个交给 Actions。
> 本文讲清这条链路的机制、版本差异与工程坑位。

预计阅读时间：大约 75 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 React 19.3（2026-09-09 GA，最新稳定版）为基线，源码锚点用 `文件名#函数名` 标注（以 [facebook/react](https://github.com/facebook/react) GitHub 仓库为准）；React 17（事件委托迁根、移除事件池）与 React 19（ref as prop，`onX` 事件绑定不变）的差异单独注明。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、3.4、5.1~5.2 | SyntheticEvent 是什么、事件池为什么是历史、受控/非受控怎么写 |
| 中级（1~3 年） | 全部，重点 2.2~2.3、3.1~3.3、4.1~4.2、5.3~5.4 | 委托迁根的动机、注册与分发全流程、事件优先级映射、与原生事件的执行顺序 |
| 高级（3 年+） | 3.1~3.3、4.2~4.3、7、8 | passive 监听与 preventDefault 失效、优先级与并发渲染、坑位排查、追问深挖 |
| 选型/架构 | 5.4~5.5、6、8 | 表单方案选型（手写/RHF+Zod/Actions）、React 19 表单范式落地策略 |

目录：

1. 合成事件是什么
2. 委托机制与演进：从 document 到 root 容器
3. 注册与分发全流程
4. 事件优先级：discrete / continuous 与 lanes
5. 受控与非受控组件
6. React 19 表单新范式：`<form action>` 与 Actions
7. 坑位速查：迁移与混用
8. 高频追问集
9. 参考资料

---

## 1. 合成事件是什么

### 1.1 一层包装：SyntheticEvent 与原生事件的对照

**结论**：`<button onClick={handleClick}>` 中的 `handleClick` 是一份存在 fiber props 上的回调，React 从不为它单独创建原生监听；回调被触发时拿到的是 React 构造的 `SyntheticEvent`——对原生事件对象的跨浏览器归一化包装，接口对齐 W3C DOM Level 3 Events。

**机制**：`SyntheticEvent` 由工厂函数生成（`packages/react-dom-bindings/src/events/SyntheticEvent.js#createSyntheticEvent`）。每个子类（`SyntheticMouseEvent`、`SyntheticKeyboardEvent` 等）都是同一个工厂配不同 Interface 对象的产物；构造时只拷贝 Interface 里声明的字段，再叠加几个通用成员：

```js
// SyntheticEvent.js：构造器核心（简化）
this._reactName = reactName;          // 对应的 React 事件名，如 'onClick'
this.type = reactEventType;           // 原生事件类型，如 'click'
this.nativeEvent = nativeEvent;       // 原生事件对象本体，透传
this.target = nativeEventTarget;      // 真实触发元素
this.currentTarget = null;            // 派发时才赋值（见 3.3）
for (const propName in Interface) {
  // EventInterface：eventPhase / bubbles / cancelable / timeStamp /
  // defaultPrevented / isTrusted —— 从 nativeEvent 逐一拷贝
  this[propName] = normalize ? normalize(nativeEvent) : nativeEvent[propName];
}
```

| 你拿到的 | 它是什么 | 对应原生 |
| --- | --- | --- |
| `e.nativeEvent` | 原生事件对象本体 | 只读透传，缺什么属性都从这取 |
| `e.target` | 真实触发元素 | `Event.target`，始终有效 |
| `e.currentTarget` | 当前正在执行 handler 的 host DOM 节点 | `Event.currentTarget`；React 在派发时赋值、handler 返回后重置为 `null`（见 3.3 源码） |
| `e.preventDefault()` | 阻止默认行为 | 内部转调 `nativeEvent.preventDefault()`，并同步 `defaultPrevented` |
| `e.stopPropagation()` | 停止传播 | 内部转调 `nativeEvent.stopPropagation()`，同时标记 `isPropagationStopped` 让 React 自己的派发队列短路 |
| `e.type` / `e.timeStamp` / `e.isTrusted` / `e.bubbles` 等 | 接口字段 | 构造时从原生事件拷贝 |
| `e.persist()` | 兼容占位 | React 17+ 是空函数（见 1.2） |

**边界与代价**：包装是浅拷贝而非代理——只有 Interface 声明的字段会出现在合成事件上，没声明的（各类型 Interface 各不相同）一律从 `e.nativeEvent` 取。这也是排障时的第一直觉：**拿到合成事件先看 `e.nativeEvent`，再看 React 到底包装了什么**。

**实践/追问**：为什么要有这层包装？三个动机：① 跨浏览器归一化（历史主因，今天更多是统一 API 形态）；② 让 React 在唯一的派发时机做批处理、优先级标注、水合期事件重放（见 3.6、4.2）；③ handler 只是 props 数据，不占 DOM listener 配额，组件卸载零清理成本——`onX` 本质上是 props 的一部分，机制见 [JSX 与虚拟 DOM](jsx-and-virtual-dom.md)。React 19 将 `ref` 也改成了普通 prop（不再需要 `forwardRef`），但 `onX` 事件的绑定方式不变——props 化只影响 ref，不影响事件系统。

### 1.2 事件池：React ≤16 的 pooling 与 e.persist，React 17 移除

**结论**：React 16 及更早版本会**复用**合成事件对象——一次派发结束后事件对象被清空、归还对象池，异步访问属性会得到 `null`；需要异步持有必须先调 `e.persist()`。**React 17 移除了事件池**，合成事件就是普通对象，`persist()` 退化为空函数。

| 维度 | React ≤16（pooling） | React 17+（无 pooling） |
| --- | --- | --- |
| 事件对象生命周期 | 单次派发结束即回收复用 | 普通 JS 对象，交给 GC |
| 异步读取属性 | 变 `null`（被清空） | 正常 |
| `e.persist()` | 把事件标记为「不回收」 | 空操作，仅为兼容保留 |
| 定位 | 节省 GC 的微优化 | 被 GC 性能进步淘汰，语义坑太多 |

```jsx
// React 16 的经典坑：setTimeout 里读到的全是 null
function handleClick(e) {
  setTimeout(() => {
    console.log(e.type); // React ≤16: null；React 17+: 'click'
  }, 0);
}
```

**机制**：移除的直接依据在源码里留了痕迹——`SyntheticEvent.js` 中 `persist` 的实现只剩一行注释：

```js
persist: function () {
  // Modern event system doesn't use pooling.
},
isPersistent: functionThatReturnsTrue,
```

移除的原因（React 17 更新日志明确列为 *Remove event pooling*，PR #18969）：现代引擎的分代 GC 对短命小对象的回收成本极低，池化收益趋近于零；而「异步读事件属性得 null」制造了大量疑难 bug（ setState 回调、Promise、setTimeout 里读事件）。牺牲一个微优化，换回「事件对象和普通对象一样」的直觉语义，是典型的正确取舍。

**边界与代价**：有两个例外仍然要在 17+ 记住——① `e.currentTarget` 在派发结束后被 React 重置为 `null`（不是池化导致，是派发机制的固有行为，见 3.3）；② 老代码里残留的 `e.persist()` 调用无害但冗余，评审可顺手清掉。

**追问：异步读事件属性为什么曾经是 null？** 一次用户交互往往触发多个 handler（沿树收集的一批 listener），池化让这批 handler 共享同一个对象、用完即重置——省掉每次 new 的开销。代价是事件对象的生命周期被绑定到「本次同步派发」，任何逃逸到宏任务/微任务的引用都指向一个已被清空的对象。`setTimeout` 属宏任务，为什么它排在微任务之后、渲染之前，见 [事件循环](../javascript/event-loop.md)。

---

## 2. 委托机制与演进：从 document 到 root 容器

### 2.1 事件委托与 React 的实现

**结论**：事件委托（event delegation）= 不在每个节点上挂监听，而是利用冒泡，在公共祖先上挂少量监听、按 `e.target` 分发。React 从第一个版本起就这么做：**每个事件类型只在公共祖先上挂一个监听器**，数量从 O(节点数) 降到 O(事件类型数)。

| 收益 | 说明 |
| --- | --- |
| 监听器极少 | 千节点大树的监听器数量与树规模无关 |
| 动态树零成本 | 协调过程中节点增删不需要挂/卸监听，卸载的组件不会泄漏监听器 |
| 派发点唯一 | React 拿到唯一的分发时机，才能做优先级、批处理、事件重放 |
| 语义统一 | 冒泡按 React 树而非 DOM 树（portal 场景，见 3.5） |

**机制（React ≤16）**：对绝大多数事件，React 调用的是 `document.addEventListener()`——原生事件一路冒泡到 document，React 才开始模拟捕获→冒泡的两阶段派发。这意味着「原生事件的真实传播」在你任何一个 React handler 执行前就已全部完成，这是 2.2 一切变更的根源。

**追问：既然原生事件会自己冒泡，React 何必模拟两阶段？** 因为真实 DOM 冒泡的是「原生事件」，而 React 要派发的是「fiber 树上的 onX 链」——两者在 portal 场景下不是同一棵树；且 React 16 把委托点放在 document，捕获阶段的原生传播早已结束，只能模拟。

### 2.2 React 17 迁根：动机与行为变化

**结论**：React 17 把事件委托从 document 移到了 **root 容器**（`createRoot`/`render` 的挂载点）：React 16 及更早是 `document.addEventListener()`，React 17 起改为 `rootNode.addEventListener()`。这是 React 17 唯一的「大版本级」破坏性变更之一。

| 维度 | React ≤16 | React 17+ |
| --- | --- | --- |
| 委托位置 | `document`（绝大多数事件） | root 容器（每个 root 各自挂载） |
| 注册时机 | 首次渲染时注册 | root 挂载时一次性挂载全部事件（*Attach all known event listeners when the root mounts*，#19659） |
| 捕获阶段 | 派发时模拟 | `onXCapture` 直接用浏览器捕获阶段（#19221） |
| `onFocus`/`onBlur` | `focus`/`blur` + 模拟 | 改用原生 `focusin`/`focusout`（本身冒泡，#19186） |
| `onScroll` | 在 React 树内模拟冒泡 | 不再模拟冒泡（#19464） |
| 事件池 | 有 | 移除（#18969） |
| 多版本嵌套 | `stopPropagation` 跨树失效 | 双方 ≥17 即可安全嵌套 |

**机制与动机**：

1. **多版本共存（渐进升级）**：React ≤16 时代，页面上每棵 React 树都在 document 上注册监听。内层树在 handler 里调 `e.stopPropagation()` 只能拦住自己模拟的派发队列，原生事件仍然会到达 document——外层树的监听器照常触发。官方博客点名了真实案例：**Atom 编辑器**因嵌套不同版本 React 而踩坑。委托点移到 root 后，每棵树的事件边界就是自己的容器，嵌套两棵树（版本都必须 ≥17）互不干扰——这也是微前端场景把「升级到 17+」列为前置条件的原因。
2. **对齐原生语义**：root 上的监听分捕获/冒泡两套，React 的捕获阶段就是真实捕获阶段——React 捕获 handler 里调 `e.stopPropagation()` 能真正阻止后续原生传播（见 2.3、3.3）。官方称这次变更修复了 issue tracker 上多年来积累的「React 与非 React 代码集成」问题。
3. **为后续特性铺路**：委托点收敛后，同一套机制才能支撑并发特性与 SSR 选择性水合时的「事件重放」（水合未完成时先暂存事件，水合到对应区域后重放，实现在 `packages/react-dom-bindings/src/events/ReactDOMEventReplaying.js`，本文不展开，详见 [React 19 与并发特性](react19-and-concurrency.md)、[SSR 与服务端组件](ssr-and-server-components.md)）。

**边界与代价**：迁根是行为变更，不只是实现细节——2.3 的执行顺序、第 7 章的坑位都源于它。另外每个 `createRoot` 容器独立挂载自己的全套监听（由随机 `listeningMarker` 属性防重复挂载，见 3.1），几十个 root 会带来几十套监听，极端拆分时要注意。

### 2.3 对混用的影响：root 外原生监听、执行顺序

**结论**：委托点从 document 移到 root，改变的是「React handler 相对于 document 级原生监听的执行顺序」。**target 到 root 之间的原生监听先于 React 冒泡 handler；React 冒泡 handler 先于 document/window 上的原生监听（React 17+）**。

```mermaid
sequenceDiagram
    participant T as button（target）
    participant P as 中间 DOM 祖先（原生监听）
    participant R as root 容器（React 委托监听）
    participant D as document / window（原生监听）

    Note over T: ① 原生事件触发
    T->>P: ② 原生冒泡：路径上的原生监听先执行
    P->>R: ③ 到达 root：React 开始派发 onX（bubble）
    Note over R: ④ 你的 onClick 在这里执行<br/>此时调用 e.stopPropagation() → ⑤ 原生事件不再继续向上
    R->>D: ⑤'（未拦截时）事件继续冒泡到 document
```

推论表：

| 场景 | React ≤16 | React 17+ |
| --- | --- | --- |
| target→root 间 DOM 祖先上的原生冒泡监听 | 先于 React handler | **先于** React handler（未变） |
| document/window 上的原生监听 | 与 React 的 document 监听同节点竞争，按注册顺序，行为不可预期 | **晚于** React 冒泡 handler（确定性顺序） |
| React handler 里 `e.stopPropagation()` | 拦不住任何原生监听（原生传播早已结束），只能拦其他 React handler | 能阻止事件继续传到 document/window；但拦不住 ② 已执行过的原生监听 |
| React 捕获 handler（`onXCapture`） | 模拟捕获，时序不真实 | 在真实捕获阶段执行，`stopPropagation` 可阻止内部的原生捕获监听 |

**实践/追问**：最典型的混用场景是「点击外部关闭」——在 `useEffect` 里对 `document` 挂 `click` 监听、组件内 `onClick` 里 `e.stopPropagation()` 防误关。React 17+ 下这个组合是确定性的（React handler 先跑、能拦住 document 监听）；React 16 下则依赖注册顺序，时好时坏。反过来，若你想在 React handler **之前**介入（比如埋点、拖拽库），就把原生监听挂在比 root 更近的祖先上。所有原生监听务必在 cleanup 里移除，否则卸载后闭包引用造成泄漏——生命周期细节见 [Effects 与生命周期](effects-and-lifecycle.md)。

---

## 3. 注册与分发全流程

### 3.1 注册：listenToAllSupportedEvents

**结论**：root 挂载时，React 调用 `listenToAllSupportedEvents(rootContainerElement)`（React 19 位于 `packages/react-dom-bindings/src/events/DOMPluginEventSystem.js`；React 17/18 时代在 react-dom 旧包的宿主配置文件里），一次性把**所有**支持的原生事件挂到 root 上：**捕获阶段全量注册，冒泡阶段跳过非委托事件**。

```js
// DOMPluginEventSystem.js（React 19，节选）
const listeningMarker = '_reactListening' + Math.random().toString(36).slice(2);

export function listenToAllSupportedEvents(rootContainerElement) {
  if (!(rootContainerElement)[listeningMarker]) {   // 防 root 重复挂载
    (rootContainerElement)[listeningMarker] = true;
    allNativeEvents.forEach(domEventName => {
      // selectionchange 不冒泡且只对 document 有意义，单独处理
      if (domEventName !== 'selectionchange') {
        if (!nonDelegatedEvents.has(domEventName)) {
          listenToNativeEvent(domEventName, false, rootContainerElement); // bubble
        }
        listenToNativeEvent(domEventName, true, rootContainerElement);    // capture
      }
    });
    const ownerDocument = rootContainerElement.nodeType === DOCUMENT_NODE
      ? rootContainerElement : rootContainerElement.ownerDocument;
    if (ownerDocument !== null && !(ownerDocument)[listeningMarker]) {
      (ownerDocument)[listeningMarker] = true;
      listenToNativeEvent('selectionchange', false, ownerDocument);       // 挂 document
    }
  }
}
```

三个要点：

| 要点 | 内容 |
| --- | --- |
| 去重 | `_reactListening<random>` 属性挂在容器上，重复调用（重复 render/多个入口）直接短路 |
| 两套监听 | 捕获全量、冒泡按需（跳过 `nonDelegatedEvents`）——这也是 `onXCapture` 能拦截原生捕获的原因 |
| 注册即定优先级 | 每个监听器在注册期就由 `createEventListenerWrapperWithPriority` 包装成 `dispatchDiscreteEvent`/`dispatchContinuousEvent`/`dispatchEvent` 之一（见 4.2） |

**边界**：监听器挂的是 root 而非组件节点，所以在 DevTools Elements 面板里看不到任何 button 上有 listener；排查「事件没触发」时先确认事件类型是否被委托（3.2 的表）、target 是否在 React 树内。

### 3.2 非委托事件：scroll 与媒体事件直接挂元素

**结论**：少数事件不走 root 委托，React 把监听直接挂在**目标元素本身**上——源码里叫 `nonDelegatedEvents`，注释给出的理由是「这些事件在 DOM 里不总是冒泡（do not consistently bubble）」。

```js
// DOMPluginEventSystem.js（React 19）
export const nonDelegatedEvents = new Set([
  'beforetoggle', 'cancel', 'close', 'invalid',
  'load', 'scroll', 'scrollend', 'toggle',
  ...mediaEventTypes,  // abort / canplay / play / pause / volumechange / resize 等
]);
```

| 类别 | 代表事件 | 监听位置 | 原因 |
| --- | --- | --- | --- |
| 常规委托 | `click`、`keydown`、`change`、`submit`、`input`… | root，capture + bubble | 语义统一、数量摊薄 |
| 非委托 | `scroll`、媒体事件（`play`/`pause`/`ended`…）、`load`、`invalid`、`toggle`、`scrollend` | 目标元素自身（bubble） | 不一致冒泡 / 元素级语义；`listenToNonDelegatedEvent` 挂载并去重 |
| 特殊 | `selectionchange` | `ownerDocument` | 不冒泡、只在 document 上有意义 |
| passive 注册 | `touchstart` / `touchmove` / `wheel` | root，`passive: true` | 浏览器对这三类事件的 passive 干预（见 4.3） |

**边界与代价**：最实用的一条推论——**`onScroll` 不参与冒泡**。React 17 之前曾在 React 树内模拟 scroll 冒泡，17 起不再模拟（#19464）；react.dev 现行表述是：*All events propagate in React except `onScroll`, which only works on the JSX tag you attach it to*（所有事件都按 React 树传播，唯独 `onScroll` 只在被绑定的 JSX 元素上生效）。想在容器上感知内部滚动，要么给滚动元素逐个绑定，要么在滚动元素的祖先上用原生 `addEventListener('scroll', fn, true)` 捕获监听——非委托的 scroll 能否经 React 捕获链派发到祖先的 `onScrollCapture` 未在本文实证，不要依赖。

### 3.3 分发：从原生事件到你的 handler

**结论**：分发是一条「root 监听器 → 定位目标 fiber → 沿 fiber 树向上收集 onX → 按阶段顺序执行」的流水线，全程**按 fiber 树（`instance.return`）向上走，不按 DOM 树**。

```mermaid
sequenceDiagram
    participant B as 浏览器（原生事件冒泡到 root）
    participant W as root 监听器<br/>dispatchDiscreteEvent / dispatchContinuousEvent
    participant D as dispatchEvent → extractEvents
    participant A as accumulateSinglePhaseListeners
    participant H as 你的 onX handler

    B->>W: 1. 原生事件到达 root 容器
    W->>W: 2. setCurrentUpdatePriority（注册期已按事件名定好的优先级）
    W->>D: 3. dispatchEvent（DOMPluginEventSystem.js）
    D->>D: 4. 由 e.target 对应的 DOM 节点找到目标 fiber
    D->>A: 5. 沿 fiber.return 向上收集 onX / onXCapture
    A-->>D: 6. 返回 listener 列表（target→root 顺序）
    D->>H: 7. processDispatchQueue：capture 逆序执行（root→target）<br/>bubble 正序执行（target→root）
    H->>H: 8. setState → 进入 React 调度（优先级见第 4 章）
```

关键源码（`DOMPluginEventSystem.js`，React 19）：

- **收集**：`accumulateSinglePhaseListeners` 从目标 fiber 开始，`while (instance !== null)` 沿 `instance.return` 向上，凡 host 节点（`HostComponent`/`HostHoistable`/`HostSingleton`）上经 `getListener` 读到的 props 里有 `onX`（冒泡）或 `onXCapture`（捕获）就 push——数组始终是 target→root 顺序，**捕获的倒序留给执行阶段**：
- **执行**：`processDispatchQueueItemsInOrder` 捕获从数组尾往前遍历、冒泡从前往后；`stopPropagation` 的生效点是 `event.isPropagationStopped()`——注意它在**换 fiber 时**才检查，同一个 fiber 上挂的两个 onX 即使 stopPropagation 也会都执行：

```js
// processDispatchQueueItemsInOrder（节选）
if (inCapturePhase) {
  for (let i = dispatchListeners.length - 1; i >= 0; i--) {
    const {instance, currentTarget, listener} = dispatchListeners[i];
    if (instance !== previousInstance && event.isPropagationStopped()) return;
    executeDispatch(event, listener, currentTarget);
    previousInstance = instance;
  }
} else { /* 正序，同样逻辑 */ }
```

- **单次调用**：`executeDispatch` 把 `event.currentTarget` 设为当前 host 节点、执行 handler、**再重置为 null**；handler 抛错走 `reportGlobalError`（不会中断同一队列里后续 listener）：

```js
function executeDispatch(event, listener, currentTarget) {
  event.currentTarget = currentTarget;
  try {
    listener(event);
  } catch (error) {
    reportGlobalError(error);
  }
  event.currentTarget = null;   // ← 异步读 e.currentTarget 得 null 的根源
}
```

- **插件**：事件到合成事件的翻译由一组插件完成，注册顺序为 `SimpleEventPlugin`（基础，所有常规 onX）→ `EnterLeaveEventPlugin`（`onMouseEnter` 等非冒泡语义的进出事件）→ `ChangeEventPlugin`（`onChange`，文本输入底层映射到原生 `input` 事件）→ `SelectEventPlugin` → `BeforeInputEventPlugin`（`compositionstart/end`、`beforeinput`），React 19 另有 `FormActionEventPlugin`。`extractEvents` 先无条件跑 `SimpleEventPlugin`，polyfill 类插件只在模拟冒泡阶段处理。

**边界与代价**：① `e.target` 是 DOM 元素（不是 fiber、不是 React 组件）；② 同一 fiber 多个同类 handler 不会被自己的 `stopPropagation` 短路（上面源码），这既是特性也是坑；③ 派发全程同步——handler 里的 `setState` 只是入队，真正的渲染由调度器决定（第 4 章）。

**追问：onClick 到底「绑」在哪？** 注册期：root 上每种事件类型一个 wrapper；运行期：你的 onClick 只是 fiber props 里的一个函数引用，被收集和调用而已。「React 给每个节点绑事件」是流传最广的错误心智模型。

### 3.4 e.target / e.currentTarget / stopPropagation / preventDefault 与原生 API 的对应

**结论**：合成事件的 API 面向原生对齐，但生效范围由「委托在 root」决定——`preventDefault` 直接转发原生调用（语义完全一致）；`stopPropagation` 多了一层「React 自己的派发队列」要短路；`currentTarget` 是唯一在派发后失效的字段。

| API | 与原生关系 | 注意 |
| --- | --- | --- |
| `e.preventDefault()` | 转调 `nativeEvent.preventDefault()` | 与原生语义一致；但对 passive 监听的三类事件无效（4.3） |
| `e.stopPropagation()` | 转调 `nativeEvent.stopPropagation()` + 标记 React 队列短路 | 同时拦截「后续原生传播」和「其他 React handler」；拦不住 target→root 间已执行的原生监听（2.3） |
| `e.stopImmediatePropagation()` | 需经 `e.nativeEvent` 调用 | 合成事件上没有同名方法 |
| `e.target` | 原生触发元素 | 永远有效，异步读取也有效 |
| `e.currentTarget` | React 派发时逐层赋值的 host 节点 | **handler 返回后即被置 null**（3.3 源码），异步读取为 null；要持有请先存局部变量 |
| `e.nativeEvent` | 原生事件对象 | 一切合成事件上没有的字段从这里取 |

```jsx
function Row() {
  return (
    <div onClick={(e) => {
      console.log(e.target === e.currentTarget);
      // 直接点在 div 上 → true；点在内部 button 上 → false（target 是 button）
      setTimeout(() => {
        console.log(e.currentTarget); // null：派发结束被重置
        console.log(e.target);        // 正常：仍指向真实触发元素
      }, 0);
    }}>
      <button>点我</button>
    </div>
  );
}
```

### 3.5 portal：事件仍按 React 树冒泡

**结论**：portal 只改变 DOM 挂载位置，事件仍按 **React 树**冒泡——portal 里的节点点击，会触发 React 树上祖先的 `onClick`，即使那个祖先在 DOM 里毫不相干。react.dev 原文：*Events from portals propagate according to the React tree rather than the DOM tree*。

**机制**：3.3 的收集走 `fiber.return` 链——portal 的 fiber 的父链仍然通向渲染它的组件树，与 DOM 位置无关。同时 portal 容器本身也会被装载监听：`ReactFiberConfigDOM.js#preparePortalMount` 会对 portal 的容器调用 `listenToAllSupportedEvents`，保证事件能从 portal 容器一路被委托体系接住。

```jsx
function App() {
  return (
    <div onClick={() => console.log('React 树的祖先收到')}>
      {ReactDOM.createPortal(<button>弹层里的按钮</button>, document.body)}
      {/* 按钮在 DOM 里挂在 body 下，但点击仍触发上面的 onClick */}
    </div>
  );
}
```

**边界与代价**：这也是 Modal 类组件「打开就自动收到全页点击」的原因——不想要就 `e.stopPropagation()`（react.dev 给出的两个方案：在 portal 内部拦截传播，或把 portal 在 React 树上的位置上移）。唯一例外仍是 `onScroll`：它在任何树里都不传播（3.2）。Context 同理按 React 树贯穿 portal——DOM 结构与 React 结构从此是两张图。

### 3.6 同一套机制的延伸：水合期事件重放

React 18 起的 SSR 选择性水合依赖这套委托：水合未完成时，用户交互的事件被暂存（`ReactDOMEventReplaying.js`：`flushEventReplaying`/`retryIfBlockedOn`），待对应区域水合后重放——用户「先点为敬」不至于丢失。这是委托点收敛（2.2 动机 3）的直接收益，机制详见 [SSR 与服务端组件](ssr-and-server-components.md)。

---

## 4. 事件优先级：discrete / continuous 与 lanes

### 4.1 三层映射：事件名 → EventPriority → Lane

**结论**：React 在**注册期**就按事件名给每个 root 监听器定死优先级。映射链是「DOM 事件名 → EventPriority（React 事件优先级）→ Lane（并发调度车道）」：

| EventPriority | Lane | 典型事件 | 语义 |
| --- | --- | --- | --- |
| `DiscreteEventPriority` | `SyncLane` | `click`、`mousedown/up`、`keydown/up`、`input`、`change`、`submit`、`focus`/`blur`、`compositionstart/end/update`、`touchstart/touchend`、`dblclick`、`contextmenu` | 离散：一次一个、必须立刻响应 |
| `ContinuousEventPriority` | `InputContinuousLane` | `mousemove`、`pointermove`、`scroll`、`wheel`、`touchmove`、`drag*`、`resize`、`mouseenter/leave` | 连续：高频流式，允许被打断 |
| `DefaultEventPriority` | `DefaultLane` | 其余（`load`、`error` 等媒体事件等） | 默认 |
| `IdleEventPriority` | `IdleLane` | 仅 `'message'` 在 Scheduler 空闲优先级时 | 可无限推迟 |

完整清单在 `packages/react-dom-bindings/src/events/ReactDOMEventListener.js#getEventPriority` 的 switch 里（几十个 case，上表是代表性子集）；Lane 常量定义在 `packages/react-reconciler/src/ReactEventPriorities.js`：

```js
export const DiscreteEventPriority: EventPriority = SyncLane;
export const ContinuousEventPriority: EventPriority = InputContinuousLane;
export const DefaultEventPriority: EventPriority = DefaultLane;
export const IdleEventPriority: EventPriority = IdleLane;
```

注意两个容易记错的细节：`touchstart`/`touchend` 是**离散**，`touchmove` 是**连续**（单击要即时响应，滑动是流）；composition 系列是**离散**——输入法组词的每一步都被当作需要立即处理的交互。

### 4.2 派发时设置优先级：对并发渲染的意义

**结论**：root 监听器在调用 `dispatchEvent` 前，把当前更新优先级设为该事件的优先级；handler 里的 `setState` 继承这个优先级，从而决定这次渲染用哪条 Lane、能不能被更高优先级打断。

```js
// ReactDOMEventListener.js（React 19）
function dispatchDiscreteEvent(domEventName, eventSystemFlags, container, nativeEvent) {
  const prevTransition = ReactSharedInternals.T;
  ReactSharedInternals.T = null;              // 确保离散更新不被标记为 Transition
  const previousPriority = getCurrentUpdatePriority();
  try {
    setCurrentUpdatePriority(DiscreteEventPriority);
    dispatchEvent(domEventName, eventSystemFlags, container, nativeEvent);
  } finally {
    setCurrentUpdatePriority(previousPriority);
    ReactSharedInternals.T = prevTransition;
  }
}
// dispatchContinuousEvent 同构，只是换成 ContinuousEventPriority
```

对并发渲染的意义（与 [Fiber 架构](fiber-architecture.md)、[React 19 与并发特性](react19-and-concurrency.md) 的调度部分互为表里）：

- **离散事件的更新走 SyncLane**：同步渲染、高响应——点击、按键必须「点一下立刻有反馈」，且能打断正在进行的低优先级（Transition）渲染。这保证慢渲染不会饿死用户输入。
- **连续事件的更新走 InputContinuousLane**：比离散低一档、比默认高一档——`scroll`/`mousemove` 里的 `setState` 值得尽快处理，但允许被离散事件插队；也没有必要为每次 mousemove 同步整棵树。
- **注册期定死、运行期不重算**：`createEventListenerWrapperWithPriority` 在挂载监听时就选好 wrapper，热路径上没有任何查表开销。

**边界与代价**：优先级是「事件名→Lane」的静态映射，不能按 handler 内容调整——想让 `scroll` 里的更新享受 Transition 语义，得在 handler 里自己用 `startTransition` 包 `setState`（此时 `ReactSharedInternals.T` 已被离散/连续 wrapper 清空的细节互不冲突：Transition 标记发生在你显式包裹的范围内）。

### 4.3 passive 三件套：touchstart / touchmove / wheel

**结论**：当浏览器支持 passive listener 时，React 对 `touchstart`、`touchmove`、`wheel` 三类事件**以 `passive: true` 注册** root 监听——在这三类事件的 React handler 里调用 `e.preventDefault()` 无效，并触发控制台警告。

**机制**（`DOMPluginEventSystem.js#addTrappedEventListener`，React 19）：

```js
let isPassiveListener = undefined;
if (passiveBrowserEventsSupported) {
  // 浏览器曾把这三类事件在 document 上默认改为 passive；
  // React 迁根后不再绑 document，但手动在 root 上保持同样行为
  if (domEventName === 'touchstart' || domEventName === 'touchmove' || domEventName === 'wheel') {
    isPassiveListener = true;
  }
}
// 随后按 capture/bubble × passive 与否选择四个 addEventListener 封装之一
```

为什么这么做：浏览器厂商为滚动流畅性做过干预——把 document 上的 `touchstart`/`touchmove`/`wheel` 默认 passive 化（监听器承诺不调 `preventDefault`，滚动合成就不必等 JS）。React 17 迁根后不再挂在 document 上，但为保住同等滚动性能，在 root 上主动复刻了这一默认（源码注释原文提及 issue #19651 的背景）。

**边界与代价**：

| 说法 | 对错 | 说明 |
| --- | --- | --- |
| passive 监听里 `preventDefault` 无效 | ✅ | passive 的唯一定义就是放弃 `preventDefault` 资格 |
| passive 监听里 `stopPropagation` 失效 | ❌ | passive 只限制 preventDefault，**不限制 stopPropagation** |
| `scroll` 事件的 preventDefault 无效 | ✅ | 但原因是 scroll 本身 `cancelable: false`，与 passive 无关 |
| 「onScroll 不冒泡」是 passive 导致的 | ❌ | 是 DOM 语义（scroll 不冒泡）+ React 17 不再模拟（3.2），与 passive 无关 |

**实践**：确实要在 `wheel`/`touchmove` 上阻止默认行为（自定义滚轮缩放、下拉刷新拦截）时，绕开 React 事件，用原生监听：

```jsx
useEffect(() => {
  const el = ref.current;
  const handler = (e) => e.preventDefault();
  el.addEventListener('wheel', handler, { passive: false }); // 显式可阻止
  return () => el.removeEventListener('wheel', handler);
}, []);
```

---

## 5. 受控与非受控组件

### 5.1 两种模式的对比与写法

**结论**：受控 = 表单元素的当前值由 React state 驱动（`value`/`checked` + `onChange`），state 是唯一事实源；非受控 = DOM 自己持有值，React 只管初始值（`defaultValue`/`defaultChecked`），需要时用 ref 读取。react.dev 的判据：*An input can't be both controlled and uncontrolled at the same time*，且 *An input cannot switch between being controlled or uncontrolled over its lifetime*。

| 维度 | 受控 | 非受控 |
| --- | --- | --- |
| 事实源 | React state | DOM 节点自身 |
| 绑定 | `value` + `onChange` / `checked` + `onChange` | `defaultValue` / `defaultChecked`（+ ref 读值） |
| 每次击键 | `onChange` 触发 `setState` → 重渲染 | 无 React 参与 |
| 即时校验/联动/格式化 | 天然支持 | 需订阅 DOM 事件或提交时统一做 |
| 提交取值 | 直接读 state | `FormData` / `ref.current.value` |
| 典型代价 | 逐键重渲染（见下） | 即时反馈弱、值不在 React 体系内 |

```jsx
// 受控：value + onChange 成对出现
function NameField() {
  const [name, setName] = useState('');
  return (
    <label>
      名字：<input value={name} onChange={(e) => setName(e.target.value)} />
    </label>
  );
}

// 非受控：初始值 + 提交时读取
function NameForm() {
  const ref = useRef(null);
  const submit = (e) => {
    e.preventDefault();
    console.log(ref.current.value);
  };
  return (
    <form onSubmit={submit}>
      <input defaultValue="张三" ref={ref} />
      <button>提交</button>
    </form>
  );
}
```

`onChange` 的语义注意点（react.dev）：文本输入的 `onChange` **行为等同原生 `input` 事件**——每个字符都触发，而不是原生 `change` 的「失焦才触发」；React 出于历史原因让 `onChange` 承担了 `input` 的角色。

**边界与代价**：受控的最大成本是逐键 `setState` 带来的重渲染。它走的是离散优先级（`input` 事件 → `SyncLane`，4.1），普通表单无感；但「受控输入 + 大列表祖先」的组合会把每次击键放大成整页协调。工程解法是状态下放（把 name state 挪到叶子组件）、`useDeferredValue`、防抖，或干脆非受控——手段详见 [性能优化](performance-optimization.md)。另一个架构问题：表单值要不要进全局 store？多数答案是不进（表单是局部瞬态），联动与草稿场景除外——取舍见 [状态管理](state-management.md)。受控/非受控本身也是一种组件 API 设计约定（「受控组件 + onChange 回调」让父组件掌握状态，「非受控 + ref」让父组件只管进出场），模式的展开见 [组件模式](component-patterns.md)。

### 5.2 非受控的适用场景

**结论**：非受控不是「偷懒写法」，有几类场景是它的主场：

1. **文件输入**：`<input type="file">` 只能非受控——浏览器出于安全不允许 JS 设置其 value（只允许清空），React 无法用 state 驱动它；读文件列表用 `ref.current.files`（react.dev 的「用 ref 操纵 DOM」教程即以此为例）。
2. **第三方 DOM 集成**：jQuery 插件、地图、富文本编辑器自己管理 DOM 值，受控绑定会和它打架；ref + 初始化/销毁周期是最稳的接缝。
3. **一次成型的大表单**：几十个输入只在提交时有意义，逐键 `setState` 纯属浪费——用 `FormData` 一次收集（React 19 的 `<form action>` 正是把这个场景标准化，见第 6 章）。
4. **高频输入的性能敏感场景**：搜索框联想前的原始输入、画布坐标等，先非受控采集、需要时再桥接进 React。

**边界与代价**：`defaultValue` 只在**首次挂载**时生效，后续外部数据变化不会同步到 DOM（受控才能同步）；要「外部刷新初始值」得用 `key` 强制重建节点，或 React 19 的 `requestFormReset`。默认值常驻 DOM 还意味着「React 体系外有一份隐藏状态」，测试与快照要留意。

### 5.3 混用警告与常见报错

**结论**：受控/非受控的边界错误 React 都会在控制台拦截，四个高频信号：

| 信号 | 原因 | 处理 |
| --- | --- | --- |
| *You provided a `value` prop to a form field without an `onChange` handler...* | 只传 `value` 不传 `onChange`，输入框完全打不了字 | 补 `onChange`；只读展示改传 `readOnly`（官方文案同段给出的方案） |
| *A component is changing an uncontrolled input to be controlled...* | `value` 初始为 `undefined`，后来才有值 | 初始化 state 为 `''`（或 `value={v ?? ''}`），保持终身受控 |
| *A component is changing a controlled input to be uncontrolled...* | 反向：中途 `value` 变 `undefined` | 同上，绝不出现 `undefined` |
| 给 `defaultValue` 赋新值没生效 | 非受控只认首次挂载 | 用 `key` 重建，或改受控 |

**机制**：这些警告来自 react-dom 挂载/更新时对 props 的检查——React DOM 源码按 `value != null` 判定受控分支：`null` 与 `undefined` 等价，输入按**非受控**对待，之后转为有值就触发「非受控切换为受控」警告（上表 2/3 行的典型来源）。所以「受控与否」由**那一次渲染传了什么**决定，而 react.dev 要求它终身不变——事实源初始化一律用 `''`（或 `value={v ?? ''}`）。

### 5.4 表单校验与错误提示模式

**结论**：校验结果的展示应该是**state 驱动的 UI**（错误文案、`aria-invalid`），而不是直接改 DOM class；校验时机按打扰程度分三档——onChange 即时、onBlur 触碰后、submit 统一，多数表单用「blur 起步 + submit 兜底」。

```jsx
function EmailField() {
  const [email, setEmail] = useState('');
  const [touched, setTouched] = useState(false);
  const error = /^\S+@\S+\.\S+$/.test(email) ? null : '邮箱格式不正确';
  const showError = touched && error !== null;

  return (
    <>
      <input
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        onBlur={() => setTouched(true)}
        aria-invalid={showError}
        aria-describedby={showError ? 'email-error' : undefined}
      />
      {showError && <p id="email-error" role="alert">{error}</p>}
    </>
  );
}
```

要点：① `touched` 把「进场就报错」变成「碰过才报错」，这是错误提示体验的分水岭；② 无障碍三件套 `aria-invalid` / `aria-describedby` / `role="alert"` 与视觉提示同源；③ 中文输入法组词过程中不要做强校验或格式化打断组词——见第 8 章 Q4。

### 5.5 表单方案选型：手写 / React Hook Form + Zod / Actions

**结论**：表单复杂度决定方案——输入少、联动强用受控手写；字段多、校验重用 React Hook Form（RHF）+ Zod；提交链路重（服务端校验、渐进增强）且在 React 19+ 上，直接用 `<form action>` Actions（第 6 章）。

| 方案 | 模式 | 适合 | 代价 |
| --- | --- | --- | --- |
| 受控手写 + state | 受控 | 1~3 个输入、强联动（如省市级联） | 样板代码多、逐键重渲染 |
| 非受控 + ref + FormData | 非受控 | 一次性提交、大表单 | 即时校验/联动要自己搭 |
| React Hook Form | 非受控优先（`register` 用 ref 收集）+ 订阅更新 | 中大型表单、字段级校验 | 引入依赖、心智模型偏非受控 |
| RHF + Zod resolver | schema 校验 | 校验规则复杂、需要 TS 类型从 schema 推导 | Zod 的 bundle 与学习成本 |
| React 19 `<form action>` | Actions（Transition 内执行） | React 19+、配合 Server Actions/渐进增强 | 生态较新、绑定 React 19 |

RHF 与本文机制的对齐点：它默认走**非受控**（重渲染少），把校验时机收敛到 blur/submit；Zod 把校验规则收敛成单一 schema，前后端可复用。三者不是互斥关系——React 19 的 `action` 函数体内依然可以用 Zod 校验。

---

## 6. React 19 表单新范式：`<form action>` 与 Actions

### 6.1 action prop：提交交给 React

**结论**：React 19 起，`<form action={fn}>` 的 `fn` 取代了「`onSubmit` + `e.preventDefault()` + 手写 isSubmitting」的三件套：React 自动 `preventDefault`、把 fn 放进 Transition 执行、fn 收到 `FormData`、执行期间 pending 状态可经 `useFormStatus` 读取、**成功后自动重置非受控字段**。

react.dev 确认的关键行为：

| 行为 | 说明 |
| --- | --- |
| fn 在 Transition 中运行 | 提交期间 UI 保持可交互，长请求不会冻结页面 |
| fn 参数是 `FormData` | 含**每个带 `name` 属性的输入**的值；提交按钮自身的 `name`/`value` 也在其中 |
| 与 `onSubmit` 共存 | 传了 fn 时 React 在 `onSubmit` 之后执行 action，除非 `onSubmit` 里 `e.preventDefault()`；`onSubmit` 在所有版本可用，19 起官方推荐 action |

`method` 强制 POST、成功后自动重置非受控字段、`formAction` 覆盖等完整行为清单与机制细节、Actions 全景见 [React 19 与并发特性](react19-and-concurrency.md) §6。

```mermaid
flowchart TB
    S["用户提交 &lt;form action={fn}&gt;"] --> O{"onSubmit 存在?"}
    O -- "有且 preventDefault" --> X["action 不执行、表单不重置<br/>（自己 startTransition 调 fn）"]
    O -- "无 / 未拦截" --> T["React 在 Transition 中执行 fn(formData)"]
    T --> P["pending 状态经 useFormStatus 暴露给子组件"]
    T --> U["fn 内可用 useOptimistic 做乐观更新"]
    T --> R["fn 成功返回 → 自动重置非受控字段"]
```

### 6.2 三个 Hook 的分工

**结论**：React 19 围绕表单给了三个 Hook，各管一段：`useActionState` 管「action 的返回值落地为状态」（服务端校验错误回显），`useFormStatus` 管「提交中的 pending 感知」（子组件读取，不用层层传 props），`useOptimistic` 管「请求完成前的乐观 UI」。Hook 实现层面的机制见 [Hooks 机制](hooks-mechanics.md)。

| Hook | 解决什么 | 在哪调用 | 返回 |
| --- | --- | --- | --- |
| `useActionState(fn, initial)` | 把 action 的返回值（如校验错误）变成可渲染的 state；fn 签名 `(prevState, formData)` | 定义 action 的组件 | `[state, formAction, isPending]` |
| `useFormStatus()` | 读取**所在 `<form>`** 的提交状态 | 必须是 `<form>` 的**子组件**（放同一组件里读不到） | `{ pending, data, method, action }`（详见官方文档） |
| `useOptimistic(state, reducer)` | 提交期间先渲染乐观值，请求落地后回退/确认为真实值 | action 执行处 | `[optimisticState, addOptimistic]` |

```jsx
import { useActionState } from 'react';
import { useFormStatus } from 'react-dom';

function Signup() {
  const [error, formAction, isPending] = useActionState(async (prev, formData) => {
    const name = formData.get('name');
    return await signup(name);          // 返回 null 或错误信息
  }, null);
  return (
    <form action={formAction}>          {/* isPending 也可直接用 */}
      <input name="name" required />    {/* 参与 FormData 的前提：有 name */}
      <SubmitButton />
      {error && <p role="alert">{error}</p>}
    </form>
  );
}

function SubmitButton() {
  const { pending } = useFormStatus();  // 在 form 的子组件里读
  return <button disabled={pending}>{pending ? '提交中…' : '注册'}</button>;
}
```

### 6.3 迁移视角

**结论**：`onSubmit + e.preventDefault()` 在所有 React 版本都合法，19 只是「不再必需」；渐进迁移路径是「老表单保持 onSubmit → 新表单用 action → 需要 SSR 渐进增强（JS 未加载也能提交）的场景上 Server Actions」。两版并存时注意：action 的自动重置只影响非受控字段，受控表单仍要自己清 state。

---

## 7. 坑位速查：迁移与混用

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| React ≤16 里 `e.stopPropagation()` 拦不住外层 React 树 / document 监听 | 委托在 document，原生传播早已完成 | 升级 17+；或把关键监听挂内层 |
| 17+ 里「点击外部关闭」时灵时不灵（升级前） | React handler 与 document 监听的执行顺序变了 | 见 2.3 的顺序表；不要依赖注册顺序 |
| 中文输入法按 Enter（选词）直接提交了表单 | keydown 未判断组词状态 | 判 `e.nativeEvent.isComposing` 或监听 `compositionend`（见 Q4） |
| `onWheel`/`onTouchMove` 里 `preventDefault` 无效并警告 | root 上 passive 注册（4.3） | 原生 `addEventListener` 显式 `{ passive: false }` |
| 容器上的 `onScroll` 收不到内部滚动 | scroll 不冒泡、17+ 不再模拟 | 绑滚动元素自身，或祖先上原生 `addEventListener('scroll', fn, true)` |
| 异步回调里 `e.currentTarget` 为 null | 派发结束被重置（3.3 源码） | handler 同步内先解构，或用 `e.target` |
| 输入框打不了字 | `value` 无 `onChange` | 补 onChange 或传 `readOnly`（5.3） |
| 输入框中途从可输入变不可输入 | `value` 从有值变 `undefined` | state 初始为 `''`，终身受控（5.3） |
| 老代码里的 `e.persist()` | 17+ 无事件池 | 无害冗余，可清理（1.2） |

---

## 8. 高频追问集

**Q1：onClick 是怎么绑到 DOM 上的？**
期望答案：它没有被绑到 DOM 上。root 挂载时 `listenToAllSupportedEvents`（`DOMPluginEventSystem.js`）把所有支持的事件按捕获（全量）+冒泡（跳过 nonDelegatedEvents）挂在 root 容器上；每个监听器注册期就按 `getEventPriority` 包装好优先级 wrapper。运行期原生事件冒到 root，React 从 `e.target` 找到 fiber，沿 `fiber.return` 向上用 `getListener` 收集 props 里的 onX，按阶段顺序调用。你的 `onClick` 只是 props 里的一个函数。

**Q2：React 17 为什么把委托根从 document 移到 root 容器？**
期望答案：① 多版本共存——所有树都注册在 document 时，内层树 `stopPropagation` 拦不住外层树（原生事件已到 document），Atom 编辑器踩过，17+ 委托到各自 root 后嵌套安全（双方都需 ≥17）；② 对齐原生传播语义——17 起捕获阶段用真实浏览器捕获，React handler 里的 `stopPropagation` 能真正阻止后续原生传播，修掉多年集成问题；③ 为并发调度与水合期事件重放铺路。注意这是行为变更不只是实现细节（执行顺序见 Q3）。

**Q3：合成事件和原生事件的执行顺序？**
期望答案：React 17+ 冒泡方向是「target→root 之间的原生监听 → React 冒泡 handler（在 root 触发）→ document/window 上的原生监听」；捕获方向相反（root 的捕获监听最先，React 的 onXCapture 能拦截内部原生捕获）。React 16 时 React 的派发发生在 document，与用户 document 级监听按注册顺序竞速，顺序不可预期。`stopPropagation` 在 React 冒泡 handler 里能阻止向 document 的继续传播，但拦不住 target→root 间已执行的原生监听。

**Q4：onCompositionStart 与中文输入法的坑？**
期望答案：两类典型事故。① 键盘提交：中文输入法选词的 Enter 也会触发 `keydown`，直接 `if (e.key === 'Enter') submit()` 会在组词确认时误提交——用 `e.nativeEvent.isComposing`（或旧式 `keyCode === 229`）判断组词状态，或在 `compositionend` 后才允许提交。② 受控输入打断组词：在 onChange 里对 value 做强制格式化/过滤（如去空格），拼音缓冲区会被改写导致候选词异常——校验与格式化推迟到 `compositionend` 或 blur。注意 composition 系列事件在 React 里是离散优先级（4.1），每步组词都会触发同步调度。

**Q5：为什么 scroll/wheel 相关的事件处理经常「失效」？**
期望答案：这是三个独立机制被混为一谈：① `scroll` 在 DOM 里不冒泡，React 17 起也不再模拟冒泡（nonDelegatedEvents，元素级挂载）——`onScroll` 只在被绑元素生效，react.dev 明确「所有事件都传播，唯独 onScroll 例外」；② `touchstart`/`touchmove`/`wheel` 在 root 上是 passive 注册——`preventDefault` 无效并警告，需要原生 `{ passive: false }`；③ passive 只限制 preventDefault，**不影响 stopPropagation**，而 scroll 的 preventDefault 失效是因为它本身 `cancelable: false`。「passive 导致 stopPropagation 失效」是常见误传。

**Q6：合成事件对象能异步使用吗？**
期望答案：React 17+ 可以——事件池已移除（#18969），事件对象是普通对象，setTimeout/Promise 里读属性正常；React ≤16 必须先 `e.persist()`，否则属性被清空得到 null。两个恒真例外：`e.currentTarget` 在派发结束后被 React 置 null（executeDispatch 源码行为，与池化无关）；未在 Interface 里声明的字段本就不在合成事件上，走 `e.nativeEvent`。

**Q7：portal 里的事件怎么冒泡？**
期望答案：按 React 树而非 DOM 树——portal 只改变 DOM 位置，fiber 父链不变，事件收集走 `fiber.return`；portal 容器自身也会被 `preparePortalMount` 装载全套监听。副作用是 Modal 自动「收到」外层点击，需在 portal 内 `stopPropagation` 或上移 portal 位置；唯一例外是 `onScroll` 不传播。

**Q8：React 19 为什么推荐 `<form action>` 而不是 onSubmit？**
期望答案：action 函数在 Transition 中执行（提交不冻结 UI）、参数直接是 FormData（所有带 name 的输入）、pending 状态经 `useFormStatus` 对子组件可用、成功后自动重置非受控字段、配合 Server Actions 可渐进增强（JS 未加载也能提交）。`onSubmit` 仍可用且先于 action 执行（除非 preventDefault），旧版本只能用它。受控状态、复杂字段级联动仍可用 RHF，两者不冲突。

**Q9：受控输入每个键都 setState，性能怎么办？**
期望答案：先明确成本量级——`input` 是离散事件（SyncLane），同步小渲染通常无感知；真正的问题是「输入组件 + 重量级祖先」。解法按序：状态下放到叶子组件、`useDeferredValue` 让输入即时而重列表延迟、防抖、或干脆非受控 + 提交时收集。反模式是把手写优化套在每个表单上——先测量再动手（细节见 [性能优化](performance-optimization.md)）。

---

## 9. 参考资料

**官方文档**

- Responding to Events（传播、捕获、preventDefault）：https://react.dev/learn/responding-to-events
- createPortal（事件按 React 树传播）：https://react.dev/reference/react-dom/createPortal
- `<input>`（受控/非受控、onChange 语义、readOnly）：https://react.dev/reference/react-dom/components/input
- `<form>`（action、与 onSubmit 的关系、自动重置）：https://react.dev/reference/react-dom/components/form
- useActionState / useFormStatus / useOptimistic：https://react.dev/reference/react/useActionState 、https://react.dev/reference/react-dom/hooks/useFormStatus 、https://react.dev/reference/react/useOptimistic
- React v17.0 发布公告（迁根、移除事件池、capture 真阶段、focusin/focusout、onScroll 不再模拟冒泡）：https://legacy.reactjs.org/blog/2020/10/20/react-v17.html
- React 19（ref as prop、Actions）：https://react.dev/blog/2024/12/05/react-19
- MDN passive listener 与滚动性能：https://developer.mozilla.org/docs/Web/API/EventTarget/addEventListener
- MDN 组词事件与 isComposing：https://developer.mozilla.org/docs/Web/API/CompositionEvent 、https://developer.mozilla.org/docs/Web/API/KeyboardEvent/isComposing

**本文源码锚点**（React GitHub 仓库，React 19 路径）

- `packages/react-dom-bindings/src/events/DOMPluginEventSystem.js`：`listenToAllSupportedEvents`（listeningMarker、捕获全量/冒泡按需、selectionchange 挂 document）、`nonDelegatedEvents` 与 `mediaEventTypes`、`addTrappedEventListener`（touchstart/touchmove/wheel 的 passive 注册）、`listenToNonDelegatedEvent`、`extractEvents`、`accumulateSinglePhaseListeners`（沿 `instance.return` 收集）、`processDispatchQueueItemsInOrder`（捕获逆序、换 fiber 才查 isPropagationStopped）、`executeDispatch`（currentTarget 赋值/重置）
- `packages/react-dom-bindings/src/events/ReactDOMEventListener.js`：`dispatchDiscreteEvent` / `dispatchContinuousEvent`（setCurrentUpdatePriority、清空 Transition 上下文）、`createEventListenerWrapperWithPriority`、`dispatchEvent`、`getEventPriority`（离散/连续事件名全表）
- `packages/react-reconciler/src/ReactEventPriorities.js`：`DiscreteEventPriority = SyncLane`、`ContinuousEventPriority = InputContinuousLane`、`DefaultEventPriority = DefaultLane`、`IdleEventPriority = IdleLane`、`lanesToEventPriority`
- `packages/react-dom-bindings/src/events/SyntheticEvent.js`：`createSyntheticEvent`（EventInterface 字段拷贝）、`SyntheticBaseEvent#preventDefault` / `#stopPropagation`（转调原生）、`#persist`（空实现，无事件池）
- `packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js`：`preparePortalMount`（portal 容器装载监听）、`resolveEventType`
- `packages/react-dom-bindings/src/events/ReactDOMEventReplaying.js`：水合期事件重放（本文未展开）

**兄弟专题**：[JSX 与虚拟 DOM](jsx-and-virtual-dom.md)、[Fiber 架构](fiber-architecture.md)、[Hooks 机制](hooks-mechanics.md)、[Effects 与生命周期](effects-and-lifecycle.md)、[性能优化](performance-optimization.md)、[组件模式](component-patterns.md)、[状态管理](state-management.md)、[React 19 与并发特性](react19-and-concurrency.md)、[SSR 与服务端组件](ssr-and-server-components.md)、[JavaScript 事件循环](../javascript/event-loop.md)

---

## 附：一页速记

**包装与事件池**
1. `onX` 只是 props：root 委托统一派发，回调拿 `SyntheticEvent`（浅拷贝 Interface 字段 + 转发 preventDefault/stopPropagation），缺的属性走 `e.nativeEvent`。
2. 事件池 React 17 移除（#18969）：异步读属性不再需要 `e.persist()`；`currentTarget` 派发后置 null 是固有行为，与池化无关。

**委托与分发**
3. React ≤16 委托 document；17 起委托 root（多版本共存 + 原生语义对齐 + 重放铺路）。
4. 注册：捕获全量、冒泡跳过 `nonDelegatedEvents`（scroll、媒体事件、load、toggle 等元素级挂载）；`selectionchange` 单独挂 document。
5. 分发：target fiber → 沿 `fiber.return` 收集 onX → capture 逆序 / bubble 正序；`stopPropagation` 在换 fiber 时短路队列。
6. 执行顺序（17+）：target→root 原生监听 → React 冒泡 handler → document/window 原生监听；捕获相反。
7. portal 事件按 **React 树**冒泡；唯一不传播的是 `onScroll`。

**优先级与 passive**
8. 事件名 → 优先级 → Lane：离散（click/keydown/input/submit…）→ SyncLane；连续（mousemove/scroll/wheel/touchmove…）→ InputContinuousLane；注册期定死，handler 里 setState 继承。
9. `touchstart`/`touchmove`/`wheel` 在 root 上 passive：React handler 里 preventDefault 无效；passive 不影响 stopPropagation；scroll 的 preventDefault 失效是因为 `cancelable: false`。

**受控与表单**
10. 受控 = `value`/`checked` + `onChange`，事实源在 state，终身不可切非受控；非受控 = `defaultValue` + ref，主场是文件输入、第三方集成、一次性大表单。
11. `value` 无 `onChange` 打不了字（补 onChange 或 readOnly）；`undefined`/`null` 按非受控对待，中途变有值触发切换警告——初始给 `''`。
12. 文本输入的 `onChange` 等同原生 `input` 事件（逐键触发）；IME 组词期判 `isComposing`，别在组词中强校验。
13. React 19：`<form action={fn}>` 在 Transition 里跑 fn(FormData)、pending 走 `useFormStatus`、乐观 UI 走 `useOptimistic`、错误回显走 `useActionState`；成功后自动重置非受控字段；带 `name` 的输入才进 FormData。

**一句话**
> React 的事件系统把「DOM 的物理传播」翻译成「fiber 树上的语义传播」——知道翻译发生在 root、翻译时标了优先级、翻译产物不是原生事件，就知道它在哪里与你预期的原生行为分道扬镳。
