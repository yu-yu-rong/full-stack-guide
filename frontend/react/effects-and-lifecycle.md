# useEffect 与副作用管理详解

> 一句话概括：渲染必须是纯函数，一切「与外部世界的接触」——订阅、定时器、日志、DOM 测量——都要收敛到 Effect；而 Effect 的全部复杂度来自三件事：**什么时候跑（调度）、依赖谁（Object.is 浅比较）、怎么退出（cleanup）**——
> 本文讲清三种 Effect 的执行时机与源码调度、依赖数组与 stale closure、cleanup 与竞态处理、死循环排查，以及官方「你可能不需要 Effect」的边界立场。

预计阅读时间：大约 55 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 **React 19.3（2026-09-09 GA，当前最新稳定版）** 为基线，源码锚点用 `文件名#函数名` 标注（对应 facebook/react 仓库 v19.3.0，`react-reconciler` 包）；版本差异单独注明：**`useEffect` 通常在 paint 后异步执行自 React 17 起即如此，React 18 的变化是为离散输入触发的更新引入同步 flush 例外**（见 3.2），**useEffectEvent 自 React 19.2（2025-10-01）起为稳定 API**。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、2.4、4.1~4.2、5.1、6.1、8 | 三种 Effect 的区别、依赖数组怎么写、cleanup 怎么清理、为什么不执行就报依赖错 |
| 中级（1~3 年） | 全部，重点 3.2~3.4、4.3~4.4、5.2~5.3、6.2~6.3、7.1 | commit 三段与 passive 调度、stale closure 三解法、竞态处理、死循环排查思路 |
| 高级（3 年+） | 3.3、4.1、5.3、6.2、7.2、8 全部 | 调度源码与 paint 交互、StrictMode 双执行意图、请求竞态工程方案、「不需要 Effect」清单 |
| 选型/架构 | 2.3、7、9 | CSS-in-JS 注入点、数据获取的框架层方案、Effect 的官方边界与团队规范 |

目录：

1. 先立框架：渲染是纯函数，Effect 是与外部系统的同步
2. 三种 Effect 全景与 class 生命周期映射
3. 执行时机与调度：mutation → layout → passive
4. 依赖数组语义：Object.is、空数组与 stale closure
5. cleanup 的正确姿势
6. 死循环与排查
7. 官方立场与边界：You Might Not Need an Effect
8. 高频追问集
9. 参考资料

---

## 1. 先立框架：渲染是纯函数，Effect 是与外部系统的同步

### 1.1 渲染纯函数约束与副作用的去处

**结论**：React 把「渲染」定义为纯计算——同样输入必须产出同样输出，且渲染过程不允许有可观察的外部行为（发请求、改 DOM、写全局变量）。这一约束是 Fiber 架构一切优化（可中断、可丢弃、可重放）的前提（机制见 [Fiber 架构](fiber-architecture.md)）；于是副作用被赶到一个专用出口：**Effect**。

| 约束 | 渲染阶段（函数体） | Effect（commit 之后） |
| --- | --- | --- |
| 允许 | 计算 JSX、读 props/state、调用其他 Hook | 接触外部系统：订阅、定时器、fetch、DOM API、日志 |
| 禁止 | setState（其他组件的）、DOM 读写、网络请求、Math.random/Date.now | ——（这就是它存在的意义） |
| 执行次数 | 并发渲染下可能被调用多次甚至丢弃重放 | 每次满足条件才执行一次，且有 cleanup 兜底 |

```jsx
function ChatRoom({ roomId }) {
  const [messages, setMessages] = useState([]);

  useEffect(() => {
    // Effect：不是「生命周期回调」，而是「让组件与聊天服务器保持同步」的过程
    const connection = createConnection(roomId);
    connection.connect();
    connection.on('message', msg => setMessages(prev => [...prev, msg]));
    return () => connection.disconnect(); // 同步的另一半：断开
  }, [roomId]); // roomId 变了 → 重新同步

  return <MessageList messages={messages} />;
}
```

**机制**：官方心智模型是「同步（synchronize）」而非「挂载后执行」——Effect 描述的是「组件状态与某个外部系统之间的同步过程」，React 负责在**恰当时机**反复执行「开始同步（setup）→ 结束同步（cleanup）」这对操作。理解了这一点，第 3 章的调度时机、第 5 章的 cleanup 语义都只是这个模型的推论。

**边界与代价**：代价是「副作用不再有确定性的单一时机」。class 组件时代 `componentDidMount` 一次就是一次；Hook 时代 effect 可能被 StrictMode 双执行、被 `<Activity>` 隐藏/恢复重放、被并发渲染中断重演——**effect 必须写成幂等、可重入的过程**，这是用声明式换取调度自由的账单。

### 1.2 Effect 与渲染的时序鸿沟

**结论**：Effect 里读到的永远是**本那次渲染 commit 后的值**（闭包捕获当次 render 的 props/state）；而事件处理器里读到的是「下一次渲染前的最新值」。两者隔着一道「渲染快照」的墙，第 4 章的 stale closure 问题全部源于此。

---

## 2. 三种 Effect 全景与 class 生命周期映射

### 2.1 三种 Effect 对比总表

**结论**：React 提供三个 Effect Hook，对应 commit 流程中的三个注入点，时机与用途完全不同——`useEffect` 是默认选择，另外两个是特定场景的「逃生舱」。

| 维度 | useEffect | useLayoutEffect | useInsertionEffect |
| --- | --- | --- | --- |
| 执行点 | commit 完成后、**浏览器 paint 后**（异步调度；离散输入触发的更新例外同步，见 3.2） | DOM 变更后、**浏览器 paint 前**（同步执行） | 挂进 DOM 时、**任何 layout effect 之前**（React 18+） |
| 是否阻塞 paint | 否 | **是**（其中触发的 setState 也阻塞） | 与 DOM 变更的先后不保证，不应依赖 |
| 官方用途 | 与外部系统同步的默认选择 | 必须在 paint 前测量/调整 DOM（防闪烁） | CSS-in-JS 库运行时注入样式 |
| 读写 ref | DOM 已就绪 | DOM 已就绪，适合测量 | **ref 尚未 attach**，不可用 |
| 能否 setState | 可以（触发新一轮渲染） | 可以（立即重渲染，阻塞 paint） | **不可以** |
| SSR | 不执行 | 不执行，开发期有警告 | 不执行 |
| 源码标记 | `HookPassive` | `HookLayout` | `HookInsertion` |

三种 Effect 共用同一套 Hook 骨架：`ReactFiberHooks.js#mountEffectImpl` / `#updateEffectImpl` 按 `hookFlags` 与 `fiberFlags` 打标——`mountEffect` 用 `HookPassive`，`updateEffect` 调 `updateEffectImpl(PassiveEffect, HookPassive, create, deps)`；`mountLayoutEffect` 用 `HookLayout`；`mountInsertionEffect` 用 `HookInsertion`。差别只在 commit 时由哪段代码按哪种标记消费（见 3.3）。

### 2.2 useLayoutEffect：测量布局与防闪烁

**结论**：当「先按错误状态显示一帧再修正」会被人眼看见（布局跳动、闪烁）时，才需要 `useLayoutEffect`——它在 DOM 更新后、paint 前同步执行，让你有机会测量并改写 DOM，用户只见最终结果。

```jsx
function Tooltip({ targetRect }) {
  const ref = useRef(null);
  const [tooltipHeight, setTooltipHeight] = useState(0); // 首次渲染时还不知道真实高度

  useLayoutEffect(() => {
    const { height } = ref.current.getBoundingClientRect();
    setTooltipHeight(height); // 触发同步重渲染，paint 前完成
  }, []);

  const tooltipY = targetRect.top - tooltipHeight - 8;
  const positionStyle = tooltipY >= 0
    ? { top: tooltipY }                          // 上方放得下：放上方
    : { top: targetRect.bottom + 8 };            // 放不下：放下方

  return createPortal(
    <div ref={ref} style={positionStyle}>…</div>,
    document.body,
  );
}
```

**机制**：执行序列是「render（tooltipHeight=0，位置可能错）→ commit DOM → useLayoutEffect 测量并 setState → **立即**重渲染并重新 commit → paint」。官方文档明确保证：`useLayoutEffect` 内的代码与其触发的 state 更新全部在 paint 前处理完毕。若换成 `useEffect`，测量发生在 paint 后，用户会先看到错位的一帧——这就是「闪烁」。

**边界与代价**：官方第一句话就是「`useLayoutEffect` can hurt performance. Prefer `useEffect` when possible.」——它阻塞绘制，「测量→重渲染→再 commit」让一次交互实际渲染两遍。规则：**只有读到布局信息（getBoundingClientRect、offsetHeight 等）或必须在 paint 前改 DOM 时才用**；绝大多数「DOM 就绪后做事」的场景用 `useEffect` 即可，晚一帧并不影响正确性。

### 2.3 useInsertionEffect：CSS-in-JS 的注入点

**结论**：`useInsertionEffect` 是为 CSS-in-JS 库作者设计的 Hook——它保证在任何 layout effect 读取布局之前，动态生成的 `<style>` 标签已经插进 DOM，否则 layout 计算会基于过时样式出错。

```jsx
// CSS-in-JS 库内部（伪代码），业务代码不该这样写
function useCSS(rule) {
  useInsertionEffect(() => {
    if (!injectedRules.has(rule)) {
      injectedRules.add(rule);
      const tag = document.createElement('style');
      tag.textContent = `.css-${hash} { ${rule} }`;
      document.head.appendChild(tag);
    }
  }, [rule]);
}
```

**机制**：注入点晚于渲染、早于 layout effect——如果放在渲染期注入，非阻塞更新的每一帧都会触发浏览器样式重算，极慢；如果放在 `useLayoutEffect`，那么「更早的 layout effect」就已经拿着旧样式做了错误测量。官方文档同时给出两条与普通 Effect 不同的行为：cleanup/setup **按组件交错执行**（普通 Effect 是「全部 cleanup 再全部 setup」），以及**不能在其中 setState、运行时 ref 尚未 attach**。

**边界与代价**：官方立场明确——**不推荐运行时 `<style>` 注入**，推荐「静态样式编译提取成 CSS 文件 + 动态样式用内联 style」的组合；运行时注入只是存量库（styled-components、emotion 等）的兼容路径。业务代码几乎永远不该直接写它。这个场景选型的完整讨论见 [组件模式](component-patterns.md)。

### 2.4 与 class 生命周期映射

**结论**：函数组件没有生命周期，Effect 把 class 时代「挂载/更新/卸载」三件套**合并成一个可反复执行的同步过程**。映射关系是「合并语义」而非「一一对应」：

| class 写法 | Effect 等价物 | 差异 |
| --- | --- | --- |
| `componentDidMount` | `useEffect(fn, [])` 的 setup | effect 的「仅此一次」只在**纯客户端 + 无 StrictMode/并发重放**的意义上成立（见 4.2） |
| `componentDidUpdate` + 手写 prevProps 比较 | `useEffect(fn, [deps])` | class 的 didUpdate **不含首次**；effect 首次也执行，要排除首次得自己记 ref |
| `componentWillUnmount` | cleanup 函数 | 不只在卸载跑，**每次 deps 变化重新 setup 前也跑**（见 5.3）——这是最容易想当然的一点 |
| `getSnapshotBeforeUpdate` | `useLayoutEffect`（读 DOM 后调整） | 语义接近但非完全等价，class 版在 DOM 变更前读快照 |

```jsx
// class 三件套……
componentDidMount()    { this.subscribe(this.props.roomId); }
componentDidUpdate(p)  { if (p.roomId !== this.props.roomId) { this.unsubscribe(); this.subscribe(this.props.roomId); } }
componentWillUnmount() { this.unsubscribe(); }

// ……在 Effect 里是一段声明
useEffect(() => {
  const conn = subscribe(roomId);
  return () => conn.close();
}, [roomId]);
```

**边界与代价**：合并的代价是「失去生命周期的区分能力」——你不再知道这次执行是首次挂载还是依赖变更，React 官方有意如此：**effect 应写成不关心第几次执行的过程**。如果逻辑真的关心「第一次」（如一次性打点），要么接受 StrictMode 下 dev 会双跑，要么说明这个逻辑其实是事件（放事件处理器或 useEffectEvent），而不是依赖生命周期时机。

---

## 3. 执行时机与调度：mutation → layout → passive

### 3.1 commit 三段与 Effect 执行点

**结论**：一次 commit 分三个阶段——mutation（DOM 变更）→ layout（同步执行 layout effect）→ paint → passive（异步执行 passive effect）。三种 Effect 恰好分布在三个注入点上。

```mermaid
sequenceDiagram
    participant R as render 阶段（可中断）
    participant C as commit·mutation
    participant L as commit·layout
    participant B as 浏览器
    participant P as passive flush（Scheduler 任务）

    R->>R: 执行组件函数（纯计算，可丢弃重放）
    R->>C: 渲染完成，同步提交（不可中断）
    C->>C: DOM 变更；依赖变化/卸载时：<br/>insertion destroy→create 交错执行、layout destroy
    C->>L: mutation 完成
    L->>L: 同步执行 useLayoutEffect setup<br/>（DOM 已就绪、paint 前；含其触发的同步重渲染）
    L->>B: 交还主线程
    B->>B: 样式/布局/paint（用户看到画面）
    B->>P: Scheduler 按 NormalPriority 调度
    P->>P: flushPassiveEffects：<br/>先全部 cleanup，再全部 setup（useEffect）
```

**机制**：`useLayoutEffect` 的 destroy 在 mutation 段先行、setup 在 layout 段同步执行（`ReactFiberCommitWork.js#commitLayoutEffectOnFiber` 调 `ReactFiberCommitEffects.js#commitHookLayoutEffects` 消费 `HookLayout` 标记），都在 paint 前；insertion effect 的 destroy→create 由 `ReactFiberCommitWork.js#commitMutationEffectsOnFiber` 在 mutation 段随 DOM 变更交错执行——官方文档对它的保证是「组件挂进 DOM 时、任何 layout effect 之前」，且「相对 DOM 更新的先后不保证」。`useEffect` 不在 commit 里跑，commit 只负责登记——若子树有 passive 标记，`ReactFiberWorkLoop.js` 中以 `scheduleCallback(NormalSchedulerPriority, () => { … flushPassiveEffects(); })`（`ReactFiberWorkLoop.js#flushPassiveEffects`）把整个 flush 交给 Scheduler 排成一个普通优先级的宏任务。**「insertion/layout 同步、passive 异步」就是同一个 `updateEffectImpl` 打了不同标记后的几条消费路径**。

### 3.2 为什么「先渲染后副作用」

**结论**：`useEffect`（passive effect）通常在浏览器 paint 之后异步执行——这不是 React 18 的新行为，**React 17 起即如此**；**React 18 的变化是为「离散输入」（点击、按键等）触发的更新引入同步 flush 例外**。把 effect 推到 paint 后是性能决策：effect 里常跑网络请求、埋点、复杂同步逻辑，若在 commit 内同步执行，一次 setState 到「用户看见画面」之间会多串几十毫秒的无关工作，长任务直接卡交互。

**机制与版本归属**：React 18 工作组的官方说明（reactwg/react-18#128）——React 17 及以前 `useEffect`「typically fires asynchronously after the browser has painted」，「把尽可能多的工作推迟到 paint 之后」正是这个设计的目的；但 passive effect 虽不阻塞绘制，却**必须在下一次离散输入事件之前触发**，否则结果无法被事件系统观察到——于是 **React 18 为离散输入引入同步 flush 例外**：「In React 18, useEffect fires synchronously when it's the result of a discrete input」，保证例如「effect 挂的事件监听器在下一次输入处理前一定已就位」。官方 useEffect 参考页的口径是「React will generally let the browser paint the updated screen first before running your Effect」——注意 **generally**：由离散输入引起的更新就是那个例外。另一个关键边界：这个例外**只影响 effect 回调本身的执行时机，不影响 effect 内部 setState 的优先级**——更新仍是默认优先级，React 仍可能先重绘屏幕再处理它（与 useLayoutEffect 对比：后者不仅同步执行回调，还给它触发的更新同步优先级）。想要「严格等 paint 后再跑」（如弹 alert 观察画面），官方给的方案是 effect 里再包一层 `setTimeout`。

**边界与代价**：异步化的代价是「effect 与 paint 之间有时间缝」——依赖 effect 做视觉修正的代码会闪（回到 2.2 的 useLayoutEffect）；测试里 `render()` 完立刻断言 effect 副作用可能还没跑（React Testing Library 用 act 包裹解决）；SSR 下 effect 根本不执行（首次闪现的数据缺口要在 hydration 后才能补）。

### 3.3 组件内多个 Effect 的执行顺序

**结论**：同一个组件里多个 effect 按**声明顺序**执行。树级顺序上分两条路径：**被卸载的子树按父 → 子清理**（源码注释直言 `Deletion effects fire in parent -> child order`），而组件未被删除、仅依赖变化的更新轮里 cleanup 自底向上（先子后父）。

**机制**：每个 effect 在渲染期被 `ReactFiberHooks.js#pushSimpleEffect` 挂进组件 update queue 的**循环单链表**（`lastEffect` 指向尾，`lastEffect.next` 即头）；执行时 `ReactFiberCommitEffects.js#commitHookEffectListMount` / `#commitHookEffectListUnmount` 从 `lastEffect.next` 起 `do…while` 遍历到头，链表顺序即声明顺序。mount 时 `destroy = create(); inst.destroy = destroy`；unmount 时**先把 `inst.destroy` 置 undefined 再调用**（`safelyCallDestroy`），防止 cleanup 内的重入二次触发。DEV 下 effect 返回了非函数（典型是 `async () => {}` 返回 Promise）会直接报错「must not return anything besides a function」——这段警告就写在 `commitHookEffectListMount` 里。

**边界**：passive flush 的整体节奏是「**先所有 fiber 的 cleanup，再所有 fiber 的 setup**」——不是「组件 A 的 cleanup→setup，然后组件 B 的」。这意味着新一轮 effect 执行时，**全树的旧 effect 都已清理完毕**，跨组件的「旧 effect 还在写状态」类竞态天然被规避（useInsertionEffect 是唯一交错的例外，见 2.3）。

### 3.4 StrictMode 下的 dev 双执行

**结论**：React 18 起（Strict Effects），开发模式下 StrictMode 会在首次真实的 setup 之前**额外执行一轮 setup → cleanup**：即 mount 时 effect 实际跑「setup → cleanup → setup」三步。生产环境不会双执行。

**机制与设计意图**：这不是 bug，而是一次**压力测试**——官方的判断标准是「用户应无法区分『setup 一次』与『setup→cleanup→setup』」。如果双执行暴露了可见问题（通知弹两次、请求发两次、监听器翻倍），说明 cleanup 没有完整对消 setup，这个问题在生产环境迟早以另一种形式（路由切换、组件显隐）复发。React 19.2 的 `<Activity>` 把这套协议推广到运行时：隐藏子树跑 cleanup、恢复时重新 setup——「effect 可被任意次地停掉再重启」从 dev 测试约束变成了真实运行时行为（详见 [React 19 与并发特性](react19-and-concurrency.md)）。

**边界与代价**：空数组 `[]` 也照样双执行（依赖数组只决定「响应谁」，不提供「只跑一次」保证，见 4.2）；一次性打点、一次性弹窗这类「天然只该发生一次」的逻辑放 effect 里会双跑——它们本质是**事件**，应放事件处理器或 useEffectEvent。

---

## 4. 依赖数组语义：Object.is、空数组与 stale closure

### 4.1 Object.is 浅比较

**结论**：依赖比较是**对数组逐项做 `Object.is` 的浅比较**——不是深比较，也不比较「内容相等」，只比较「同一性」。这是绝大多数 effect 异常（少跑、死循环）的总根源。

**机制**：`ReactFiberHooks.js#areHookInputsEqual` 对 `nextDeps`/`prevDeps` 逐项调 `is(nextDeps[i], prevDeps[i])`，任一项不同即判「依赖变化」；DEV 下还会检查两次渲染间依赖数组长度是否一致（「changed size between renders」告警）。`Object.is` 与 `===` 的差别仅在 `NaN`、`+0/-0` 两处，对对象而言就是**引用相等**。

| 写进 deps 的值 | 两次渲染间 | 结果 |
| --- | --- | --- |
| 原始值（数字、字符串） | 值相同 | 不触发重跑 |
| 同一引用（props 传来的稳定对象） | 引用相同 | 不触发重跑 |
| 渲染期新建的对象/数组/函数字面量 | **每次都是新引用** | **每次渲染后必重跑**（死循环高发区，见 6.1） |
| 内容相同但引用不同的两个对象 | 引用不同 | 触发重跑（想按内容比较得自己做：序列化、比较字段或用 useMemo） |

### 4.2 三种形态：无数组、空数组、有数组

| 形态 | 官方语义 | 实际保证 |
| --- | --- | --- |
| `useEffect(fn)` 省略数组 | **每次 commit 后都执行** | 与「响应谁」无关，通常不是你想要的；官方直接标 🚩 |
| `useEffect(fn, [])` | 只在初始 commit 后执行 | **≠「只执行一次」**：StrictMode dev 下双执行；并发渲染下组件可能被卸载重挂、`<Activity>` 隐藏/恢复也会重放；它真正承诺的是「effect 不使用任何响应式值」 |
| `useEffect(fn, [a, b])` | 初始后 + 任一依赖变化后 | 唯一可靠的声明方式；deps 必须内联书写、长度恒定 |

**结论**：「`[]` 等于只执行一次」是 class 时代迁移过来的错误直觉。并发渲染下渲染结果可以被丢弃重放，`<Activity>`/StrictMode 都会重放 effect——**「一次」从来不是 Effect 协议提供的保证**，幂等 + 正确 cleanup 才是。要的一次性动作（打点、登录跳转）请挪出 effect（见 7.1）。

### 4.3 stale closure 陷阱

**结论**：effect 只在依赖变化时重新执行，**两次执行之间闭包里捕获的都是当次渲染的旧值**——定时器、事件监听、长连接回调里读 state/props，读到的永远是 effect 创建那一刻的快照。这就是 stale closure（过期闭包），根因与机制见 [作用域、闭包与执行上下文](../javascript/scope-closures-and-execution-context.md)。

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      console.log(count);   // ❌ 永远是 effect 创建那一刻的 count（0）
      setCount(count + 1);  // ❌ 每次都写 0 + 1，计数器永远停在 1
    }, 1000);
    return () => clearInterval(id);
  }, []); // 缺 count，linter 报警；补上 count 则每秒拆装一个定时器

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

三种解法，各有边界：

| 解法 | 写法 | 原理 | 适用与代价 |
| --- | --- | --- | --- |
| ① 函数式更新 | `setCount(c => c + 1)` | 新 state 只由旧 state 推导，不读闭包里的旧值 | 「依赖旧 state 计算新 state」场景的最优解；只解决 setState 读旧值，**不解决读其他外部值** |
| ② ref 镜像 | `const countRef = useRef(count); useEffect(() => { countRef.current = count; })` 后在回调里读 `countRef.current` | effect 每次把最新值写进可变容器，闭包读容器而不是捕获值 | 通用但要手动维护镜像，多一个易忘同步的环节；19.2 之前是处理回调读最新值的主要手段 |
| ③ useEffectEvent（**React 19.2 起稳定**） | `const onTick = useEffectEvent(() => setCount(count + 1))`，effect 内调 `onTick()` | 官方封装的「Effect 事件」：调用时**总是读到最新 commit 的 props/state**，且刻意不进入依赖数组 | 读最新值又不触发 effect 重跑的官方答案；需升级 eslint-plugin-react-hooks@latest；只能从所属 Effect 内部调用、不能传给其他组件（见下） |

useEffectEvent 的官方约束：Effect Events 不是响应式值，**不写进依赖数组**；只能在声明它的同一组件/自定义 Hook 内使用；只能在 Effect（或由 Effect 产出的回调链）中调用。它把「effect 依赖某个值」与「effect 的回调想顺便读某个值」两件事拆开——前者决定重跑，后者不该决定重跑。

```jsx
function ChatRoom({ roomId, theme }) {
  const onConnected = useEffectEvent(() => {
    showNotification('Connected!', theme); // 永远读最新 theme
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on('connected', onConnected);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // ✅ theme 是「顺便读的」，不是「触发重连的」，不进依赖
}
```

### 4.4 选型决策

- 新 state 由旧 state 推导 → **函数式更新**（零成本，首选）；
- 回调要读与「同步目标」无关的值（主题、埋点上下文、当前 URL）→ **useEffectEvent**（React 19.2+）；
- 项目还在 19.2 之前，或要把稳定函数交给会缓存它的第三方库 → **ref 镜像**（第三方持有引用的场景 useEffectEvent 反而不适用——它每次渲染都是新函数引用）；
- 永远不要：删依赖 + 关 linter。`eslint-disable-next-line react-hooks/exhaustive-deps` 是在「对 React 说谎」，真实项目里每一条都值得用上述三解法之一替换掉。

---

## 5. cleanup 的正确姿势

### 5.1 哪些东西必须清理

**结论**：cleanup 的职责只有一条——**完整对消 setup**：setup 开了什么，cleanup 关什么。官方甚至把「没有对应 setup 的 cleanup」定义为 code smell，反过来「没有 cleanup 的 setup」则是泄漏源。

| setup 做了什么 | cleanup 必须做什么 | 漏掉的后果 |
| --- | --- | --- |
| `setInterval` / `setTimeout` | `clearInterval` / `clearTimeout` | 卸载后回调继续跑，若回调 setState 则报内存泄漏警告 |
| `addEventListener` | `removeEventListener`（**同一函数引用**） | 监听器堆积，多次触发 |
| `connection.connect()` / 订阅 | `disconnect()` / `unsubscribe` | 长连接泄漏，重复收消息 |
| `fetch` / AbortController | `controller.abort()` | 竞态写脏 state（见 5.2）+ 无谓网络占用 |
| 第三方实例（图表、编辑器） | `instance.destroy()` | DOM 与实例脱钩，内存泄漏（排查思路见 [内存管理与 GC](../javascript/memory-management-and-gc.md)） |
| 锁定 body 滚动、修改标题 | 恢复原值 | 全局状态被组件残留污染 |

### 5.2 竞态处理：Ignore flag 与 abort

**结论**：effect 里的异步请求必然存在竞态——`roomId` 从 A 切到 B，A 的响应可能比 B 晚到，把「旧房间的数据」写进「新房间的界面」。两种标准处理：**ignore flag**（本 effect 已过时就丢弃结果）与 **AbortController**（从传输层掐掉过时请求）。

```jsx
useEffect(() => {
  let ignore = false;                       // 本轮 effect 的「过期标记」
  const controller = new AbortController();

  fetch(`/api/rooms/${roomId}`, { signal: controller.signal })
    .then(res => res.json())
    .then(data => { if (!ignore) setRoom(data); })   // 过期就不写 state
    .catch(e => { if (e.name !== 'AbortError') throw e; });

  return () => {
    ignore = true;                          // cleanup 先于下一轮 setup：标记本轮过期
    controller.abort();                     // 顺手从传输层取消，省流量
  };
}, [roomId]);
```

**机制**：这个写法能成立，靠的是第 5.3 节的顺序保证——cleanup（置 ignore、abort）**必然先于**下一轮 setup 执行，所以「B 的 setup 一定发生在 A 的 ignore 置位之后」，A 的响应到达时 ignore 已为 true。ignore flag 是兜底正确性的；abort 是性能优化（省下无谓请求），两者职责不同，建议都写。

**边界与代价**：abort 依赖 API 支持（fetch 支持、某些 SDK 不支持），不能只靠 abort 保正确；ignore flag 是纯客户端逻辑，任何请求方案都可用。注意 ignore flag 对「发一次不重复」的 mutation 类请求同样适用（表单提交防旧响应覆盖）。

### 5.3 为什么 cleanup 先于下一次 effect

**结论**：React 保证「上一轮 cleanup（用旧 props/state）→ 下一轮 setup（用新 props/state）」严格成对、先后执行，卸载时最后再跑一次 cleanup。这个顺序是「同步过程」语义的核心：**外部系统在任一时刻最多被一个版本的 effect 占用**。

**机制**：依赖变化的更新走 `ReactFiberHooks.js#updateEffectImpl`，依赖未变则跳过（effect 链表里只标记需要重跑的 fiber）；执行端 `ReactFiberCommitEffects.js#commitHookEffectListUnmount` 先对所有命中 fiber 跑 destroy，再由 `#commitHookEffectListMount` 跑 create。官方文档将其表述为：每次依赖变化后「React 先用旧值运行 cleanup，再用新值运行 setup」。

**边界与代价**：两个高频误用。

1. **cleanup 里读到的 props/state 是上一轮渲染的快照**（「cleanup 用旧值跑」）——想在 cleanup 里用「最新值」做判断，本质又是 stale closure，解法同 4.3。
2. **「cleanup 只在卸载跑」是错误直觉**——它每次 deps 变化都跑。反过来说，这正是它强大的地方：你不需要手写「roomId 变了先断旧连接」，cleanup/setup 的自动配对替你做了 class 时代 `componentDidUpdate` 里那坨 prevProps 比较。

**实践**：写 effect 时先写 cleanup 再写 setup（反着列清单），用「对消表」自查；评审时把「effect 里的每个副作用都有对应 cleanup」当作与「每个 await 都有错误处理」同级的多发缺陷检查项。

---

## 6. 死循环与排查

### 6.1 两类典型死循环

**结论**：effect 死循环只有两类成因：**依赖不稳定**（每次渲染依赖项都是新引用 → 每次渲染后都重跑）与 **effect 自触**（effect 里 setState 又改了依赖 → 无限 render）。表现都是 infinite re-render 报错（Maximum update depth exceeded）或页面卡死。

```jsx
// 循环一：依赖不稳定——渲染期新建的对象，引用每次都变
function Profile({ userId }) {
  const [data, setData] = useState(null);
  const options = { userId, detail: true };        // ❌ 每次渲染都是新对象
  useEffect(() => {
    fetch('/api', JSON.stringify(options)).then(r => r.json()).then(setData);
  }, [options]);                                    // options 引用永变 → 无限请求
}

// 循环二：effect 自触——setState 改回了依赖本身
function Timer() {
  const [now, setNow] = useState(0);
  useEffect(() => {
    setNow(Date.now());      // ❌ setState 修改了组件，重渲染
  }, [now]);                 // now 变了 → effect 重跑 → 又 setState → ……
}
```

### 6.2 排查思路

按「先定性、再定位、后根治」三步：

1. **定性**：Console 出现 `Maximum update depth exceeded` 多为 effect 自触；没有报错但网络面板请求风暴多为依赖不稳定。
2. **定位**：把依赖数组逐项展开断点比对——官方调试技巧是在两次渲染间把 deps 存进变量，Console 里手动跑 `Object.is(temp1[0], temp2[0])` 找出「哪一项在变」；React DevTools Profiler 看 commit 链路能直接看出「哪个 effect 的 setState 触发了下一轮 render」。
3. **根治**：按成因选药——不稳定引用见 6.3；effect 自触检查「setState 写的值是否是依赖本身」，是计时应改用 interval + 函数式更新，是「渲染后调整」应回到渲染期计算（见 7.1）。

**追问：`[]` 加了还循环吗？** 不会因依赖循环，但「effect 里 setState 且 setState 不会改变任何依赖」不会死循环——只多一轮渲染（effect 触发的更新 paint 前后处理，见 3.2）。死循环的本质永远是「循环变量在环上」：依赖变了→effect 跑→改了依赖，环上任何一环不闭合就停。

### 6.3 引用稳定化

**结论**：依赖项不稳定有两种根治法：**把创建动作挪进 effect 内部**（首选，依赖自然消失）与 **useMemo/useCallback 稳定引用**（值/函数必须跨渲染存在时用）。

```jsx
// 首选：能进 effect 的对象就在 effect 里造，依赖只剩真正的输入
useEffect(() => {
  const options = { userId, detail: true };
  fetch('/api', JSON.stringify(options)).then(r => r.json()).then(setData);
}, [userId]);                       // ✅ 只有原始值

// 必须跨渲染共享时：useMemo/useCallback 稳定引用
const options = useMemo(() => ({ userId, detail: true }), [userId]);
const onSubmit = useCallback(() => save(userId), [userId]);
```

**边界与代价**：useMemo/useCallback 本身有缓存开销与依赖维护成本，是「治依赖不稳定」的药而不是预防针——每个 memo 都是新的依赖声明，滥用会让依赖图更难读。React Compiler 时代（React 19 系已 GA）自动 memoization 能省掉大部分手写 memo，但**它不会替你消灭「渲染期创建对象写进依赖」这类语义错误**，依赖数组仍要自己看住。memo 化的完整收益与滥用代价见 [性能优化](performance-optimization.md)。

---

## 7. 官方立场与边界：You Might Not Need an Effect

### 7.1 不该用 Effect 的场景

**结论**：Effect 只该用于「与 React 外部系统同步」。官方 learn 文档《You Might Not Need an Effect》列出的高频误用场景，几乎都能在**渲染期或事件处理器**里解决——每一次不必要的 effect 都意味着一次多余的渲染轮次和一段更难追踪的数据流。

| 场景 | 反模式 | 正解 |
| --- | --- | --- |
| 派生状态 | effect 里 `setFullName(first + last)`，多一轮渲染 + 闪旧值 | **渲染期直接计算**；计算贵就 useMemo |
| 用户事件后的响应 | 按钮点击后 effect 监听「submitted 变 true」再发请求 | **逻辑放事件处理器**：handler 里直接 fetch |
| 根据父 props 调整子 state | effect 里 `setState(prop)` | 模式一：渲染期直接「以 prop 为初值」或全用 prop；模式二：状态上提到父组件；重置用 `key` |
| 全局 store 订阅 | effect 手动 subscribe/unsubscribe | `useSyncExternalStore`（SSR 安全、无竞态） |
| 一次性初始化/打点 | effect + `[]`（StrictMode 下双跑） | 模块级初始化、懒初始化 ref；打点放事件处理器或 useEffectEvent |
| 通知父组件「state 变了」 | effect 里调 `onChange(state)` | 直接把 state 上提，父组件自己就能观察到变化 |

判断口诀：**这个逻辑是「渲染的后续」还是「用户的动作」？** 渲染的后续（展示由什么推出什么）归渲染期；用户的动作（点了什么、提交了什么）归事件处理器；只有「让 React 树与外部系统保持一致」才归 Effect。

### 7.2 数据请求放 Effect 的争议与框架层方案

**结论**：「在 effect 里 fetch + ignore flag 防竞态」是官方文档教的**兜底写法**，不是推荐架构。它的天然缺陷：无缓存（同参数重复请求）、无去重、无重试/聚焦刷新、瀑布式串联（父渲染完才轮到子发请求）、SSR 不执行导致首屏空白。工程上应交给专门的数据层。

| 方案 | 定位 | 与 Effect 的关系 |
| --- | --- | --- |
| TanStack Query / SWR | 客户端数据缓存层：缓存、去重、后台刷新、竞态处理内置 | effect 退化为「声明这个 query 该活跃」；请求生命周期由库管理，cleanup/竞态不再是你的问题 |
| 路由 loader / RSC | 框架在渲染前把数据取好（Next.js App Router、React Server Components） | **没有客户端 effect 请求**：数据随组件在服务端到达，消除请求瀑布（详见 [SSR 与服务端组件](ssr-and-server-components.md)） |
| effect 手写 fetch | 官方兜底：原型、无框架小项目 | 必须配 ignore flag/abort（5.2）与 loading/error state；团队代码评审应把「生产代码裸 effect fetch」列为待治理项 |

**边界与代价**：引入数据层也有账单——TanStack Query 一套缓存心智、RSC 要求服务端架构配合。决策依据是数据形态：强交互、高频刷新的客户端数据（协作、聊天）适合客户端缓存层；内容型、首屏敏感的数据适合服务端取。全局数据流与缓存的选型对比见 [状态管理](state-management.md)。

---

## 8. 高频追问集

**Q1：useEffect 与 useLayoutEffect 的区别及选型？**
期望答案：时机不同——useEffect 在 commit 后经 Scheduler 异步调度、一般 paint 后执行，不阻塞绘制；useLayoutEffect 在 DOM 变更后 paint 前同步执行，其中触发的 setState 也阻塞 paint。选型规则：默认 useEffect；只有「读布局（getBoundingClientRect 等）并在 paint 前修正 DOM/状态」才用 useLayoutEffect，代价是两轮渲染 + 阻塞绘制。SSR 下 useLayoutEffect 有开发期警告。

**Q2：useEffect(fn, []) 在并发渲染下为什么不可靠？**
期望答案：`[]` 承诺的是「不使用响应式值」，不是「只执行一次」。React 18 起并发特性允许渲染被中断、丢弃、重放，StrictMode dev 下会双执行（setup→cleanup→setup），`<Activity>` 隐藏/恢复也以同一协议重放 effect。靠「只跑一次」做一次性副作用（打点、跳转）会双触发；正确姿势是幂等 effect + 完整 cleanup，真正的一次性动作放事件处理器或 useEffectEvent。

**Q3：effect 里 setState 会怎样？**
期望答案：允许，触发新一轮渲染；effect 内的 setState **不会改变更新的优先级**——即便是离散输入触发的同步 effect，其内部 setState 仍是默认优先级，React 仍可能先重绘屏幕再处理它，要阻塞重绘得用 useLayoutEffect（不仅同步执行回调，还给它触发的更新同步优先级）。常见后果：无限循环（setState 写了依赖本身，见 6.1）；或一次性额外渲染（用 effect 做派生状态），后者应改为渲染期计算。useLayoutEffect 里 setState 则在 paint 前同步完成两轮渲染——防闪烁靠它，卡顿也靠它。

**Q4：SSR 下 useLayoutEffect 的警告怎么处理？**
期望答案：SSR 不执行任何 effect，服务端也拿不到布局信息，React 会警告「useLayoutEffect does nothing on the server」。选项：改 useEffect；组件标记 browser-only（React 19.3 的 `use(browser())` 或客户端限定）；isMounted 模式延后渲染；若同步的是外部 store 用 useSyncExternalStore（服务端可用）。前提先自问：依赖布局信息的组件真的需要出现在服务端 HTML 里吗（tooltip 通常不需要）。

**Q5：为什么 cleanup 先于下一次 effect 执行？**
期望答案：Effect 语义是「同步过程」：外部系统任一时刻只能被一个版本的 effect 占用。React 保证「旧值 cleanup → 新值 setup」成对执行，卸载时补最后一轮 cleanup。这是竞态处理（ignore flag 在 cleanup 置位，先于下一轮 setup）与连接切换（旧房间断开先于新房间连接）的机制基础；源码上 unmount/create 由 commitHookEffectListUnmount → commitHookEffectListMount 先后完成。

**Q6：stale closure 三种解法怎么选？**
期望答案：新 state 由旧 state 推导 → 函数式更新（首选、零成本）；回调要读与「同步目标」无关的值 → useEffectEvent（React 19.2 稳定，总是读最新值且不进依赖数组，需升级 eslint-plugin-react-hooks@latest，只能 Effect 内调用）；要交给第三方库缓存的稳定函数或 19.2 以下项目 → ref 镜像。任何情况下不推荐删依赖 + 禁用 exhaustive-deps。

**Q7：StrictMode 双执行是 bug 吗？生产环境会有吗？**
期望答案：不是 bug，是 React 18 起 dev 环境的压力测试：mount 时 setup→cleanup→setup，暴露缺失的 cleanup。生产环境不双执行。判定标准是「用户应无法区分一次与两次」；双执行暴露的问题（重复通知、监听器堆积）说明 cleanup 没对消 setup，生产里会以组件显隐、路由切换等形式复发。

**Q8：为什么 passive effect 在 paint 后才跑？怎么保证 paint 前执行？**
期望答案：`useEffect` 自 React 17 起通常就在浏览器 paint 后异步触发（性能决策：effect 常含网络、埋点等重逻辑，commit 内同步执行会推迟首帧），以 Scheduler NormalPriority 异步 flush（flushPassiveEffects）；React 18 的例外是为离散输入（点击、按键）引入同步 flush——保证 effect 结果在下一次离散输入前可被事件系统观察。要严格 paint 前执行，用 useLayoutEffect（阻塞 paint 且给它触发的 setState 同步优先级）；要严格 paint 后执行，在 effect 里 setTimeout 做显式延迟。

---

## 9. 参考资料

- React 官方文档 · useEffect：<https://react.dev/reference/react/useEffect>（时机与 paint 关系、Object.is、StrictMode 双执行、cleanup 顺序）
- React 官方文档 · useLayoutEffect：<https://react.dev/reference/react/useLayoutEffect>（paint 前同步、SSR 警告与替代方案、tooltip 示例）
- React 官方文档 · useInsertionEffect：<https://react.dev/reference/react/useInsertionEffect>（CSS-in-JS、交错 cleanup/setup、运行时注入不推荐）
- React 官方文档 · useEffectEvent：<https://react.dev/reference/react/useEffectEvent>（React 19.2 起稳定；Effect Events 不进依赖数组）
- React 官方文档（Learn）· Synchronizing with Effects：<https://react.dev/learn/synchronizing-with-effects>
- React 官方文档（Learn）· You Might Not Need an Effect：<https://react.dev/learn/you-might-not-need-an-effect>
- React 官方文档（Learn）· Lifecycle of Reactive Effects：<https://react.dev/learn/lifecycle-of-reactive-effects>
- React 19.2 发布公告（2025-10-01，useEffectEvent 稳定）：<https://react.dev/blog/2025/10/01/react-19-2>
- React 19.3 发布公告（2026-09-09，本文版本基线）：<https://react.dev/blog/2026/09/09/react-19-3>
- React Working Group · New in 18: useEffect fires synchronously when it's the result of a discrete input（#128，React 17/18 effect 时机口径与 effect 内 setState 优先级说明）：<https://github.com/reactwg/react-18/discussions/128>；CSS-in-JS 迁移 useInsertionEffect（#110）：<https://github.com/reactwg/react-18/discussions/110>
- 本文源码锚点（facebook/react v19.3.0，packages/react-reconciler/src）：`ReactFiberHooks.js#mountEffect` / `#updateEffect` / `#mountEffectImpl` / `#updateEffectImpl` / `#mountLayoutEffect` / `#mountInsertionEffect` / `#areHookInputsEqual` / `#pushSimpleEffect`、`ReactFiberWorkLoop.js#flushPassiveEffects` / `#flushPassiveEffectsImpl`（`scheduleCallback(NormalSchedulerPriority, …)` 调度点同文件）、`ReactFiberCommitEffects.js#commitHookEffectListMount` / `#commitHookEffectListUnmount`、`ReactFiberCommitWork.js#commitPassiveUnmountOnFiber` / `#commitPassiveUnmountInsideDeletedTreeOnFiber`（删除子树 parent→child 清理）
- 兄弟专题：[Hooks 机制](hooks-mechanics.md)、[Fiber 架构](fiber-architecture.md)、[性能优化](performance-optimization.md)、[状态管理](state-management.md)、[React 19 与并发特性](react19-and-concurrency.md)、[SSR 与服务端组件](ssr-and-server-components.md)、[事件循环](../javascript/event-loop.md)

---

## 附：一页速记

**三种 Effect**
1. useEffect：paint 后异步（Scheduler NormalPriority 调度 flushPassiveEffects）；useLayoutEffect：DOM 变更后 paint 前同步、阻塞绘制；useInsertionEffect：任何 layout effect 之前、给 CSS-in-JS 用。
2. 默认 useEffect；「读布局防闪烁」才 useLayoutEffect；业务代码不写 useInsertionEffect。
3. 三者共用 mountEffectImpl/updateEffectImpl 骨架，只差 hookFlags（Passive/Layout/Insertion）与消费路径。

**时机与语义**
4. class 三件套合并为一个「同步过程」：setup + cleanup 反复配对执行；不承诺「只跑一次」。
5. cleanup 先于下一轮 setup（旧值 cleanup → 新值 setup），卸载补最后一轮；这是竞态处理与连接切换的机制基础。
6. StrictMode dev 双执行（setup→cleanup→setup）是压力测试，暴露缺 cleanup；`<Activity>` 把同一协议带进生产运行时。
7. 多个 effect 按声明顺序执行；passive flush 是「全树先 cleanup 再 setup」（insertion 例外，按组件交错）。

**依赖与闭包**
8. 依赖比较 = 逐项 Object.is 浅比较（areHookInputsEqual）；对象/函数字面量写进依赖 = 每次渲染后必重跑。
9. 省略数组 = 每次 commit 后都跑；`[]` ≠ 只执行一次（并发/StrictMode/Activity 都会重放）。
10. stale closure：effect 闭包捕获当次渲染快照；解法三选一——函数式更新（首选）/ useEffectEvent（19.2 稳定，读最新值不进依赖）/ ref 镜像（交给第三方库时）；绝不删依赖禁 linter。

**清理与竞态**
11. cleanup 只做一件事：完整对消 setup（定时器、监听、订阅、abort、还原全局状态）。
12. effect 请求必防竞态：ignore flag 保正确 + AbortController 省流量；async 函数不能直接当 effect 返回值。

**循环与边界**
13. 死循环两类成因：依赖不稳定（引用每渲染必变）与 effect 自触（setState 改回依赖）；排查先定性再逐项 Object.is 比对。
14. 稳定化首选「对象挪进 effect 内」，其次 useMemo/useCallback；派生状态放渲染期，事件逻辑放处理器。
15. Effect 只该「与外部系统同步」；数据请求生产环境交 TanStack Query/路由 loader/RSC，effect 手写 fetch 只是兜底。

**一句话**
> Effect 不是生命周期，而是一段被 React 反复执行的「与外部世界的同步过程」——把 setup 写成可重放的开头，把 cleanup 写成完整的对消，把依赖写成真实的触发原因，其余时机、循环、竞态问题都只是这三个声明的推论。
