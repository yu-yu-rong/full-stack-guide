# React 性能优化：memo、Context 与 React Compiler

> 一句话概括：React 的性能问题九成可以归到「不必要的重渲染」与「过重的提交」两类，而优化的地基只有一个——bailout（跳过渲染）的真正条件是引用与浅比较；
> 本文把 memo 三件套、Context、不可变性、长列表与 React Compiler 放在同一个 bailout 模型下讲清楚：每个手段为什么有效、什么时候失效、代价是什么。

预计阅读时间：大约 55 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 React 19.3（2026-09-09 GA，最新稳定版）为基线，React Compiler v1.0（2025-10-07 GA）单独注明归属；React 源码锚点用 `文件名#函数名` 标注（facebook/react 仓库）。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、3.1、3.3、4.1、5.1、6.3、9 | 重渲染从哪来、memo 三件套怎么写、包了 memo 为什么还卡、不可变更新的直觉 |
| 中级（1~3 年） | 全部，重点 2.2、3.2、3.4、4.2~4.3、5.2、6.1、7.1~7.3 | bailout 源码条件、useMemo/useCallback 代价账、children 组合模式、虚拟列表、编译器接入 |
| 高级（3 年+） | 2.2、4.4、5.3、7.4~7.5、8、9 | selector 粒度订阅、immer 结构共享边界、编译器限制与共存策略、排查路径与过度优化防线 |
| 选型/架构 | 1.2、7、8.3、9 | 度量工具体系、编译器团队落地方案、什么不该优化、SSR 时代重点迁移 |

目录：

1. 性能问题分类与度量
2. 重渲染模型：bailout 是一切优化的地基
3. memo 三件套：机制、代价与失效原因
4. Context 性能
5. 不可变性与引用稳定
6. 长列表与高频更新
7. React Compiler v1.0：自动 memoization
8. 边界与代价：什么不该优化
9. 高频追问集
10. 参考资料

---

## 1. 性能问题分类与度量

### 1.1 三类问题：渲染多、提交重、资源重

**结论**：「React 卡了」不是一个问题，是三类问题混在一起。先分类再动手，否则会出现「给列表包了一圈 memo 却毫无改善」的空转。

| 类别 | 典型症状 | 根因 | 对应章节 |
| --- | --- | --- | --- |
| 渲染多（不必要的 re-render） | 输入延迟、点击后明显停顿、Profiler 里大面积组件变灰/变亮 | 父渲染连带、Context 一次传播、props 引用不稳定 | 3、4、5 |
| 提交重（DOM 变更/Effect） | render 不慢但 commit 长、长任务阻塞绘制 | 一次提交改几千个 DOM 节点、Effect 里同步大计算 | 6、[Effects 与生命周期](effects-and-lifecycle.md) |
| 网络与资源 | 首屏慢、包体大、瀑布请求 | 未分包、未懒加载、串行数据获取 | 6.2、[SSR 与 Server Components](ssr-and-server-components.md) |

**边界与代价**：三类问题的工具与解法互不通用——渲染多用 Profiler 看组件级耗时，提交重看 Chrome Performance 面板的 commit 区间与长任务（长任务与渲染时机的底层机制见 [事件循环](../javascript/event-loop.md)），资源问题看 Network/打包分析。混着看只会得出「总之加 memo」的错误处方。

### 1.2 度量工具链：先测量再动手

**结论**：所有优化从测量开始。React 生态的度量工具分三层：组件级（Profiler）、框架级（Performance Tracks）、浏览器级（Performance 面板 + performance marks）。

| 工具 | 回答的问题 | 关键用法 |
| --- | --- | --- |
| React DevTools Profiler | 哪些组件重渲染了、各花多久、为什么 | 录制交互 → flame graph / ranked 视图定位热点；「Highlight updates」实时高亮重渲染组件 |
| `<Profiler>` API | 生产环境里某棵子树的渲染耗时 | 包住可疑子树，`onRender` 回调上报 |
| React 19.2 Performance Tracks | React 在不同优先级上做了什么 | Chrome DevTools Performance 面板内新增 Scheduler/Components 两条轨道 |
| `performance.mark/measure` | 业务自定义区间（首屏、一次交互全程） | 手动埋点，与 Performance 面板时间轴对齐 |

**`<Profiler>` 的两个时长字段是 memo 是否生效的直接证据**：

```jsx
<Profiler id="order-list" onRender={onRender}>
  <OrderList />
</Profiler>

function onRender(id, phase, actualDuration, baseDuration) {
  // actualDuration：本次实际渲染耗时（memo 命中则很小）
  // baseDuration：不做任何缓存时整棵子树的理论耗时
  // baseDuration 很大而 actualDuration 很小 → memo 正在生效
}
```

`phase` 为 `"mount"` / `"update"` / `"nested-update"`；该 API 在生产构建可用，适合线上采样。

**机制**：React 19.2（2025-10-01）在 Chrome DevTools 的 Performance 面板中加入了 React Performance Tracks——`Scheduler ⚛` 轨道展示 React 按优先级（如用户交互的 blocking、`startTransition` 包裹的 transition）拆分工作与完成顺序；`Components ⚛` 轨道展示组件树的渲染与 Effect 执行（含 Mount、Blocked 等标签及耗时）。它回答的是「React 什么时候、以什么优先级、渲染了谁」，与 Profiler 的组件级视角互补。基线为 React 19.2+ 与配套版本的 DevTools。

**追问：为什么「觉得慢」不能作为优化依据？** 人对卡顿的感知集中在交互响应（输入到下一帧）与滚动流畅度；Profiler 里最贵的组件未必在关键路径上。度量 → 定位关键路径热点 → 单点优化 → 复测，才构成闭环。

---

## 2. 重渲染模型：bailout 是一切优化的地基

### 2.1 四种重渲染来源与「重渲染 ≠ 动 DOM」

**结论**：组件重渲染只有四个来源——自身状态更新、父组件重渲染连带、消费的 Context 变化、`useSyncExternalStore` 订阅的外部 store 变化。其余一切表现，都是这四条的组合。

| 来源 | 触发方式 | 能否被 memo 阻断 |
| --- | --- | --- |
| 自身 state/reducer 更新 | `setState` / `dispatch` | 否（自己更新自己，memo 无关） |
| 父渲染连带 | 父组件 render 重新执行，子元素重新求值 | 能（props 引用相等或浅等时） |
| Context 变化 | Provider 的 value 引用变化 | 否（memo 只比较 props，官方文档明确） |
| 外部 store 订阅 | `useSyncExternalStore` 快照变化 | 否（与 props 无关的独立更新源） |

**机制**：重渲染分两段——render 阶段重建元素树并 diff（[Fiber 架构](fiber-architecture.md)、[Diff 与 Keys](diff-and-keys.md)），commit 阶段才把差异落到 DOM。render 阶段重建元素对象本身并不贵，贵的是「整棵树一路 diff 到底」与「大量 DOM 变更」。所以优化目标不是「消灭 re-render」，而是：**让没变化的部分在 render 阶段被 bailout，让变化的部分尽量少改 DOM**。React 官方文档的立场同样是：重渲染通常开销可接受，先用测量确认热点再动手（见 1.2）。

### 2.2 bailout 的真正条件（源码级）

**结论**：一个 fiber 被跳过渲染（bailout）的条件可以概括为三句话：**自己没有调度更新；props 引用相等或浅等；ref 没变**。子树是否有工作由 `childLanes` 决定——这就是「memo 不等于子树静止」的根源。

**机制**（源码路径 `packages/react-reconciler/src/ReactFiberBeginWork.js`）：

1. **元素引用相同路径**：父组件重渲染时，如果传下来的子元素是同一个 element 引用（比如稳定的 `children`），React 发现 `oldProps === pendingProps`（同一引用）且没有收到更新标记，就把 `didReceiveUpdate` 置为 false，走 `ReactFiberBeginWork.js#attemptEarlyBailoutIfNoScheduledUpdate`——在进入 begin phase 之前直接跳过，只做必要的 context/栈维护。
2. **memo 路径**：`ReactFiberBeginWork.js#updateSimpleMemoComponent` 对 memo 组件做三连判断，全部通过才 bailout：

```js
// ReactFiberBeginWork.js#updateSimpleMemoComponent（简化）
if (
  shallowEqual(prevProps, nextProps) &&      // props 浅比较（shared/shallowEqual）
  current.ref === workInProgress.ref &&      // ref 也参与比较
  (__DEV__ ? workInProgress.type === current.type : true) // DEV 下排除热更新
) {
  didReceiveUpdate = false;
  if (!checkScheduledUpdateOrContext(current, renderLanes)) {
    return bailoutOnAlreadyFinishedWork(current, workInProgress, renderLanes);
  }
}
```

   默认比较函数就是 `shared/shallowEqual`：逐键 `Object.is`。`ReactFiberBeginWork.js#updateMemoComponent` 中若传了自定义 compare 则用它替代（`compare = compare !== null ? compare : shallowEqual`）。
3. **逐层、按需的跳过**：`ReactFiberBeginWork.js#bailoutOnAlreadyFinishedWork` 的关键分支是 `includesSomeLane(renderLanes, workInProgress.childLanes)`——子树没有任何待处理工作时直接 `return null`（连 diff 都省了）；子树有工作时仍然深入，只跳过当前节点。函数内还会先调 `lazilyPropagateParentContextChanges` 确认子树没有潜在的 context 变更，才敢跳。

```mermaid
flowchart TD
    A["父组件重渲染"] --> B{"子元素引用相同？<br/>或 memo 且 props 浅等？"}
    B -- "否" --> C["正常重渲染该组件"]
    B -- "是" --> D{"自己有调度更新<br/>或 context 变更 lane？"}
    D -- "有" --> C
    D -- "无" --> E{"子树 childLanes<br/>有 pending work？"}
    E -- "无" --> F["bailout：整棵子树跳过"]
    E -- "有" --> G["跳过自己，继续深入子树"]
```

**边界与代价**：这套条件解释了后面所有章节的现象——props 引用不稳定（第 3 章）、Context 传播（第 4 章）、直接 mutate 状态（第 5 章）分别击穿条件中的三块。Fiber 与 lane 的整体模型见 [Fiber 架构](fiber-architecture.md)。

**追问：为什么 memo 组件连 ref 变化都要重新渲染？** ref 指向的 DOM/实例可能随挂载结果变化，跳过渲染会让 ref 挂到旧节点上——源码里 `current.ref === workInProgress.ref` 是显式条件，属于「跳过渲染的安全前提」的一部分。

---

## 3. memo 三件套：机制、代价与失效原因

### 3.1 React.memo：浅比较的语义与边界

**结论**：`memo(Component)` 返回一个按 props 浅比较跳过重渲染的包装组件。官方文档对它的定位必须原样记住：**memoization 是性能优化，不是语义保证**（"memoization is a performance optimization, not a guarantee"）。

**机制**：`packages/react/src/ReactMemo.js#memo` 只做一件事——返回 `{$$typeof: REACT_MEMO_TYPE, type, compare: compare === undefined ? null : compare}` 的元素描述；比较发生在协调阶段（2.2 的 `updateMemoComponent` / `updateSimpleMemoComponent`），默认逐 prop `Object.is`：

```jsx
const Row = memo(function Row({ item, onSelect }) {
  return <li onClick={() => onSelect(item.id)}>{item.name}</li>;
});

// 自定义比较：返回 true 表示「props 等价，跳过渲染」
const Row2 = memo(function Row2({ item }) {
  return <li>{item.name}</li>;
}, (prev, next) =>
  prev.item.id === next.item.id   // 只比较业务身份，忽略其他字段
);
```

| 规则 | 内容 | 出处 |
| --- | --- | --- |
| 默认比较 | 逐 prop `Object.is`（浅比较） | `updateSimpleMemoComponent` + `shared/shallowEqual` |
| 自定义比较 | `arePropsEqual(prev, next)` 返回 true 则跳过渲染；**必须比较所有 props，包括函数** | [memo 官方文档](https://react.dev/reference/react/memo) |
| 硬性例外 | 自身 state 更新、消费的 Context 变化时照常重渲染 | 官方文档明说 |
| 风险提示 | 深比较在 props 深度不可控时会「慢得离谱」，禁止在不可控数据上做深比较 | 官方文档明说 |

**边界与代价**：memo 有三笔隐性成本——每个 memo 组件多一层包装与比较；比较本身是 O(props 数)；错误的自定义比较会直接制造「界面不更新」的 bug（把 `arePropsEqual` 当正确性工具用，等于用性能开关接管了渲染语义）。**正确姿势是：memo 只能用于「props 相同则输出与行为完全一致」的组件**，官方文档同样要求自定义比较函数返回 true 的前提是「新旧 props 下渲染结果与行为一致」。

### 3.2 useMemo / useCallback：缓存语义与代价

**结论**：`useMemo(fn, deps)` 缓存「值」，`useCallback(fn, deps)` 等价于 `useMemo(() => fn, deps)` 缓存「函数引用」。语义都是「依赖（`Object.is` 逐个比较）不变则复用上次结果」；**它保证的是引用稳定，不是「计算只执行一次」**——官方文档明确 React 可能丢弃缓存，因此不能把 useMemo 用作语义保证（如「必须只跑一次的副作用」）。

| 维度 | 代价 | 说明 |
| --- | --- | --- |
| 首渲染 | 必然执行 | 缓存从第一次渲染才开始生效 |
| 每次渲染 | 依赖数组逐项 `Object.is` 比较 | 依赖多、比较对象大时本身有成本 |
| 内存 | 缓存槽常驻 | 缓存大对象 = 用内存换 CPU |
| 正确性 | 依赖写错 → stale closure | 闭包捕获旧值，产出错误结果；交给 `eslint-plugin-react-hooks` 的 exhaustive-deps 把关 |

**滥用反模式清单**：

| 反模式 | 为什么错 | 更好的做法 |
| --- | --- | --- |
| 给所有函数包 `useCallback`、所有计算包 `useMemo` | 比较成本 + 代码噪音 + 依赖遗漏风险大于收益 | 只对「传给 memo 子组件 / 作 Effect 依赖 / 作自定义 Hook 依赖」的值做缓存 |
| 依赖数组里放每次都新建的对象 | 缓存永远 miss，白付比较成本 | 依赖收敛为原始值（`item.id` 而非 `item`） |
| 在 `useMemo` 里 `setState` / 发请求 | render 阶段副作用违反 Rules of React | 副作用进 Effect 或事件处理 |
| 用空依赖 `useCallback` 实现「只执行一次」 | 缓存可能被丢弃，语义不可靠 | `useEffect(() => {...}, [])` 或模块级变量 |

**边界与代价**：`useMemo` 缓存的收益公式是「重算成本 × 命中次数 − 比较与内存成本」。对廉价计算（拼字符串、算一个长度）永远是负收益。官方文档的建议是：如果计算很便宜，直接算；如果计算昂贵，先确认它在热路径上。

### 3.3 memo 包了「还是重渲染」的三种典型原因

**结论**：排查顺序固定：先看 props 里有没有不稳定引用，再看 Context，最后确认 memo 边界是不是包错了地方。

**原因一：props 里有每次渲染新建的引用。** 字面量对象、数组、内联箭头函数、以及最常见的 `children`（JSX 子元素每次都是新 element 引用）都会让 `Object.is` 返回 false：

```jsx
// ❌ 三处不稳定：onClick 每次新建、style 每次新建、children 每次新建
function Parent() {
  return (
    <Item onClick={() => save()} style={{ color: 'red' }}>
      <strong>{name}</strong>
    </Item>
  );
}

// ✅ 稳定化：函数上收 + 原始值依赖
const handleSave = useCallback(() => save(id), [id]);
const style = useMemo(() => ({ color: 'red' }), []);
const title = useMemo(() => <strong>{name}</strong>, [name]);
```

**原因二：该组件消费了变化的 Context。** memo 只比较 props；Context 的更新传播绕过 props 直达所有消费者（见 4.1）。官方文档给的标准解法是把「读 Context」和「渲染重内容」拆成两层：外层小组件读 Context，把需要的值作为 prop 传给内层 memo 组件。

**原因三：memo 边界放错了位置（含自身更新源）。** 三种子情况：包住的组件不是热点（热点在别处）；热点组件自身有 state 或 store 订阅（memo 管不了自己）；memo 切断的层级之上，每层中间组件本来就会渲染（memo 只切断自己这一层，不会阻止上层渲染）。判断方法是回到 2.2 的条件表——四个条件逐一核对，缺一个就会重渲染。

**追问：memo 组件自身 `setState` 会跳过吗？** 不会。memo 缓存只关于「父传进来的 props」；自身状态更新走独立路径。这正是「memo 不是『从此不渲染』而是『props 不变时不渲染』」的含义。

### 3.4 实践：memo 该放哪里

**结论**：memo 是「热点打击」工具，不是「习惯性装饰」。流程固定：Profiler 找到重渲染热点 → 确认其 props 可以被稳定化 → memo 该组件 → 稳定化上游的 props 源头（useMemo/useCallback/组合模式）→ 复测确认 actualDuration 下降。

| 场景 | 建议 |
| --- | --- |
| 大列表行组件、重型图表/编辑器子树 | 值得 memo，且上游 props 源头一并稳定 |
| 中间转发 props 的组件 | 优先把 memo 放在叶子热点，而不是每层都包 |
| props 无法稳定（数据每次都是新的） | memo 无效，先修数据流或改用 4.4 的 selector 订阅 |
| 编译器已启用 | 手动 memo 大幅减少，见 7.5 |

---

## 4. Context 性能

### 4.1 value 引用不稳定：一次父渲染拖垮全部消费者

**结论**：Provider 所在组件每次重渲染，只要 `value` 是新建的引用（字面量对象最典型），所有消费该 Context 的组件都会重渲染——不管它们实际用到 value 里的哪个字段，也不管它们是不是 memo。

**机制**：Context 变更作为 lane 沿树向下传播（2.2 中 `checkScheduledUpdateOrContext` 的 context 部分），消费组件因此获得更新标记。memo 在这里失效是官方文档明确的行为：memo 比较的是 props，Context 变化不经过 props。

```jsx
// ❌ Provider 每次渲染 value 都是新对象 → 全部消费者陪跑
function App() {
  const [user, setUser] = useState(null);
  return (
    <UserContext.Provider value={{ user, setUser }}>
      <HeavyTree />   {/* 即便 HeavyTree 里的组件 memo 了，消费 context 的照渲染 */}
    </UserContext.Provider>
  );
}
```

### 4.2 拆分 Context：状态下放与变更源隔离

**结论**：Context 的性能问题几乎都能用「拆」解决：按变更频率拆、按读写角色拆、按消费子树拆。

| 手段 | 做法 | 效果 |
| --- | --- | --- |
| 读写分离 | 数据放一个 Context，`dispatch`/setter 放另一个（setter 引用天然稳定） | 数据变化不再把「只改数据不读数据」的组件拖下水 |
| 按频率拆 | 高频值（实时光标、滚动进度）单独一个 Context，低频值（主题、当前用户）独立 | 高频更新只影响高频消费者 |
| 状态下放 | 把状态移到真正需要它的最小组件，避免用 Context 做「 props 的替代品」 | 消费子树变小 |
| value 稳定化 | `value={useMemo(() => ({ user, setUser }), [user])}` | Provider 无关重渲染不再触发传播 |

```jsx
// ✅ 读写分离：dispatch 引用稳定，只写不读的组件永远不重渲染
const UserStateContext = createContext(null);
const UserDispatchContext = createContext(null);

function UserProvider({ children }) {
  const [state, dispatch] = useReducer(userReducer, null);
  return (
    <UserDispatchContext.Provider value={dispatch}>
      <UserStateContext.Provider value={state}>
        {children}
      </UserStateContext.Provider>
    </UserDispatchContext.Provider>
  );
}
```

**边界与代价**：拆得越细，Provider 层级越多、心智负担越大。拆分之前先用 Profiler 确认「某个 Context 的变更确实造成了可感知的卡顿」，不要为将来可能的高频更新预先拆五层。

Context 的 `defaultValue`/undefined 坑与 API 语义见 [组件设计与通信模式](component-patterns.md) §4。

### 4.3 children 组合模式（stable element）

**结论**：Provider 的 `children` 来自上层 JSX，是稳定的元素引用——Provider 自己因内部状态重渲染时，children 子树被 bailout。这是 React 性能文档里性价比最高的一招，因为它**不需要任何 useMemo**。

**机制**：正是 2.2 的「元素引用相同路径」——同一 element 引用 + 无调度更新 → `attemptEarlyBailoutIfNoScheduledUpdate` 跳过整棵子树。

```jsx
// ❌ children 在 Provider 内部创建：Provider 重渲染 → 整棵子树重新求值
function Layout() {
  const [theme, setTheme] = useState('dark');
  return (
    <ThemeContext.Provider value={theme}>
      <HeavySidebar />   {/* 在 Provider 内部创建，theme 每次变都陪跑 */}
    </ThemeContext.Provider>
  );
}

// ✅ children 组合：children 引用稳定，Provider 重渲染只影响消费者
function ThemeProvider({ children }) {   // children 由外部传入，引用不变
  const [theme, setTheme] = useState('dark');
  return (
    <ThemeContext.Provider value={theme}>
      {children}
    </ThemeContext.Provider>
  );
}

function App() {
  return (
    <ThemeProvider>
      <HeavySidebar />  {/* theme 变化时被 bailout（只要它不消费 theme） */}
    </ThemeProvider>
  );
}
```

**边界与代价**：children 组合挡住的是「Provider 自身状态变化引发的连带重渲染」；子树里真正消费该 Context 的组件仍会更新——这是必要的正确行为。它挡不住「children 子树里消费了高频 Context」的问题，那种情况回到 4.2 拆分或 4.4 selector。

### 4.4 状态库的 selector 粒度订阅

**结论**：当「多个组件订阅同一份大状态、各自只关心一个切片」时，Context 的对象粒度订阅不够用，需要 selector 级订阅：组件订阅「自己选出来的切片」，切片引用不变就不重渲染。

| 维度 | Context | 状态库（zustand/Redux 等.selector） |
| --- | --- | --- |
| 订阅粒度 | 整个 value 引用 | selector 选出的切片 |
| 切片未变 | 仍会重渲染（value 引用变即通知） | 引用相等即跳过 |
| 派生数据 | 需要手动 useMemo | selector 内完成，天然细粒度 |
| 适用规模 | 低频、小范围（主题/用户/配置） | 高频、大范围、多消费者 |

**机制**：selector 订阅的底层是 `useSyncExternalStore`——store 变化时用 selector 取快照，与上次快照做引用（或自定义相等函数）比较，不等才触发重渲染。这就是「粒度」的来源：比较发生在「切片」而不是「整个 store 对象」上。Context 也可以手动实现类似效果（拆 N 个 Context），但每个切片一个 Context 的维护成本很快超过换状态库的成本。机制细节与选型对比见 [状态管理](state-management.md)。

---

## 5. 不可变性与引用稳定

### 5.1 为什么不可变更新是 bailout 的前提

**结论**：React 用引用比较（`Object.is`）判断「变没变」。原地修改（mutation）让新旧值是同一个引用——React 认为「没变化」，于是该更新的不更新（正确性 bug），同时 bailout 体系也建立在这个前提上：**引用稳定 = 没变化，引用变化 = 有变化**，两者不可混用。

```jsx
// ❌ 原地修改：引用没变，React 可能完全跳过更新
function Todos() {
  const [todos, setTodos] = useState([]);
  const add = () => {
    todos.push({ id: Date.now() }); // 改的是原数组
    setTodos(todos);                // 同一个引用 → 浅比较认为没变
  };
  return <ul>{todos.map(t => <li key={t.id}>{t.title}</li>)}</ul>;
}

// ✅ 不可变更新：新数组、新元素，引用变化驱动更新
const add = () => {
  setTodos(prev => [...prev, { id: Date.now(), title: 'new' }]);
};
```

**边界与代价**：mutation 与「引用稳定优化」是两个方向的需求——mutation 追求「少建对象」，而 bailout 需要「变了才有新引用」。React 的模型选择了后者。这不是风格偏好，而是 2.2 全部比较逻辑（`shallowEqual`、`Object.is`、依赖数组比较）共同依赖的地基。

### 5.2 嵌套状态的展开更新写法

**结论**：不可变更新在深嵌套下会展开成逐层新建，容易写错；控制复杂度的手段是「状态扁平化 + reducer 集中更新」，而不是到处写五层展开。

```jsx
// 更新 state.data.users[id].profile.name：每层都要新建
setState(prev => ({
  ...prev,
  data: {
    ...prev.data,
    users: {
      ...prev.data.users,
      [id]: {
        ...prev.data.users[id],
        profile: {
          ...prev.data.users[id].profile,
          name: nextName,
        },
      },
    },
  },
}));
```

| 手段 | 说明 | 代价 |
| --- | --- | --- |
| 状态扁平化 | 归一化成 `{ byId, ids }` 结构，单条更新只展开一层 | 需要建模，收益最大 |
| reducer 集中 | 更新逻辑收口到一处，展开写法只出现一次，便于测试 | 多一层 action 语义 |
| immer（见 5.3） | 写 mutation，产出不可变快照 | Proxy 运行时成本 |

### 5.3 immer 的结构共享

**结论**：immer 的价值不是「少写展开」，而是**结构共享**——修改路径上的节点新建，未修改的子树**复用原引用**。对 React 的引用比较体系来说，结构共享同时满足两个诉求：变更路径引用变化（驱动更新），未变更路径引用不变（memo/依赖比较可命中）。

```js
import { produce } from 'immer';

setState(produce(draft => {
  draft.data.users[id].profile.name = nextName; // 写起来像 mutation
}));
// 结果：users[id] 与其祖先链是新的；其余 user 对象引用与原来相同
```

**边界与代价**：immer 每次更新要建 Proxy 树并冻结（默认 `autoFreeze`），小状态、超高频更新（每帧一次的动画数据）不值得；Proxy 也会让「谁改了数据」更难追踪。虚拟列表滚动这类每帧更新的场景，直接展开一个扁平对象更便宜。它解决的是「复杂树形状态的更新可维护性」，不是「渲染性能」本身。

---

## 6. 长列表与高频更新

### 6.1 虚拟列表：可视区裁剪

**结论**：千行以上列表的根本解法不是 memo，而是**只渲染可视区附近的行**——DOM 数量从 N 降到常量级，render 与 commit 一起变小。

**机制**：三件事组成一个虚拟列表——外层容器定高并监听滚动；内层用总高度（或等价占位）撑起真实滚动条；可视区窗口随 `scrollTop` 平移，只把 `startIndex ~ endIndex + overscan` 的行真正渲染。动态行高需要先渲染再测量（或预估修正），这是各库实现差异最大的地方。

```mermaid
flowchart LR
    S["scrollTop 变化"] --> C["计算可视区间<br/>start / end + overscan"]
    C --> P["上层占位：总高度容器<br/>（撑出真实滚动条）"]
    C --> R["只渲染可视区行<br/>绝对定位 / transform 平移"]
    P --> D["DOM 行数 ≈ 常量<br/>与数据总量无关"]
    R --> D
```

| 方案 | 特点 | 适用 |
| --- | --- | --- |
| react-window | 定高核心简单高效，体积小 | 长定高列表、表格 |
| react-virtuoso | 动态行高、反向列表、分组等开箱即用 | 聊天流、信息流等变高场景 |
| 手写 | 几十行可覆盖纯定高场景 | 只有一种简单列表时 |

**边界与代价**：虚拟列表的代价是「列表项状态由渲染范围决定」——滚动会让行卸载重挂，行内组件的内部 state 会丢；需要保持状态时要么提升状态，要么用 key + 状态外置。另外可访问性（屏幕阅读器拿不到屏外内容）是天然短板，需要按库文档补齐。state 丢失与 key 重挂载的关系见 [Diff 与 Keys](diff-and-keys.md)。

### 6.2 分页、懒加载与占位

**结论**：虚拟列表解决「一次渲染太多」，分页/懒加载解决「一次传输太多」。两者常组合：首屏一页 + 触底加载 + 虚拟化容器。

- **触底懒加载**：IntersectionObserver 触发下一页请求，占位骨架保持布局稳定，避免加载后跳动；
- **组件级懒加载**：`React.lazy` + `Suspense` 把重组件（图表、富文本）切出首屏包（与 SSR 的配合见 [SSR 与 Server Components](ssr-and-server-components.md)）；
- **数据层懒加载**：配合路由级数据预取，避免「滚到了才开始请求」的瀑布（网络瀑布的端到端处理见 [SSR 与 Server Components](ssr-and-server-components.md)）。

### 6.3 防抖节流 vs useDeferredValue

**结论**：三者都在「高频事件」下工作，但分工完全不同：防抖/节流**降低事件触发频率**，`useDeferredValue` **保持事件即时响应、把昂贵渲染降级到低优先级**。

| 手段 | 机制 | 适用 | 不适用 |
| --- | --- | --- | --- |
| 防抖 | 停止触发 N ms 后执行一次 | 搜索请求、resize 后的重算 | 输入框回显（会显得迟钝） |
| 节流 | 固定频率执行 | 滚动位置上报、拖拽 | 需要最后一次状态必达的场景 |
| `useDeferredValue` | urgent 值立即渲染，deferred 值用低优先级重渲染（并发特性） | 输入驱动的重过滤/重排序大列表 | 非 React 渲染的工作（请求去抖仍用防抖） |

```jsx
// 输入立即回显（urgent），过滤结果后台重算（deferred）
function SearchList({ query }) {
  const deferredQuery = useDeferredValue(query);
  const list = useMemo(
    () => filterHugeList(deferredQuery),
    [deferredQuery]
  );
  const isStale = query !== deferredQuery; // 可用于显示“更新中”状态
  return <List query={deferredQuery} items={list} stale={isStale} />;
}
```

**边界与代价**：`useDeferredValue` 依赖并发渲染（[React 19 与并发特性](react19-and-concurrency.md)），代价是内容有一帧的「旧值窗口」，需要容忍短暂过期显示；频繁更新的列表还要避免「deferred 更新还没完成又被新值打断」的空转。防抖/节流是通用 JS 技术，与渲染优先级无关；主线程长任务对输入延迟的影响见 [事件循环](../javascript/event-loop.md)。19.3 修复了 `useDeferredValue` 可能停留在旧值的问题（见 19.3 发布说明）。

---

## 7. React Compiler v1.0：自动 memoization

### 7.1 定位与前提

**结论**：React Compiler 是一个**构建期工具**，通过自动 memoization 优化组件与 Hooks，不需要改写代码；官方在 v1.0 发布时的定位是「已在 Meta 主要应用上经受实战检验、完全可用于生产」。它单独属于 React Compiler v1.0（2025-10-07 GA），与 React 19.3 基线分开记。

**机制**：编译器基于对 Rules of React 的理解做数据流分析（架构演进自 2017 年 Prepack 的探索，v1 之前重写为基于控制流图 CFG 的 HIR 中间表示），在构建期改写组件函数，自动插入等价于 `useMemo`/`useCallback`/组件级 memo 的缓存逻辑。前提有三条：

1. **遵循 Rules of React / Rules of Hooks**——这是分析正确性的根基；
2. **语义不变**：编译器只加缓存，不改变组件行为；缓存是性能优化而非语义保证，与手动 memo 同一立场；
3. **跳过是安全的**：ESLint 规则报错的组件，编译器跳过优化该组件、继续优化其余代码——不会让代码出错，只是不加速。

版本兼容：官方定位「以 React 19 为最佳目标，同时支持 React 17/18」（旧版本经 runtime 适配包提供缓存运行时）。

### 7.2 编译产物长什么样

**结论**：产物形态是「函数体改写 + 缓存槽数组」。编译后的组件从 `react/compiler-runtime` 引入 `_c`（即 `useMemoCache`，`packages/react/src/ReactCompilerRuntime.js` 导出 `export {useMemoCache as c}`），先申请一个固定长度的缓存槽数组，之后每个该缓存的值各占一个槽位：赋值时与槽内旧值比较，相等就复用旧值，不等则写入新槽。

```js
// 示意（简化）：源代码
function Filtered({ query, items }) {
  const filtered = items.filter(it => it.name.includes(query));
  return <List items={filtered} />;
}

// 示意（简化）：编译后大致形态（以编译器实际输出为准）
import { c as _c } from 'react/compiler-runtime';
function Filtered({ query, items }) {
  const $ = _c(2);                        // 申请 2 个缓存槽
  let t0;
  if ($[0] !== items || $[1] !== query) { // 逐槽比较依赖
    t0 = items.filter(it => it.name.includes(query));
    $[0] = items; $[1] = query;
  }
  return <List items={t0} />;
}
```

缓存槽数组本身由 React 的 `useMemoCache` 实现在跨渲染之间保留。验证手段：React DevTools 中被编译的组件会显示 **Memo ✨** 徽标；官方还提供 `npx react-compiler-healthcheck` 统计「多少组件可被成功优化」。

### 7.3 接入方式与工具链

| 工具 | 接入方式 | 备注 |
| --- | --- | --- |
| Babel | `babel-plugin-react-compiler@latest` 加入 plugins，**必须最先执行**（需要原始源码信息做分析） | 官方基准接入方式 |
| Vite | `@vitejs/plugin-react` 的 `babel.plugins`，或 `vite-plugin-babel` | 官方文档给出两种写法 |
| Next.js | `reactCompiler: true`（Next 16 起顶层稳定键；Next 15 为 `experimental.reactCompiler`） | 经 SWC 定向编译，非默认开启 |
| Expo | 新应用默认带 compiler | 官方与 Expo/Vite/Next.js 合作让新应用开箱启用 |

**Lint 集成**：compiler 驱动的规则已并入 `eslint-plugin-react-hooks` 的 `recommended` / `recommended-latest` 预设（React Compiler v1.0 起），独立的 `eslint-plugin-react-compiler` 包已被替代、可以移除。典型规则如 `set-state-in-render`（render 里 setState 导致的渲染循环）、`set-state-in-effect`（Effect 内昂贵工作）、`refs`（渲染期不安全读 ref）。lint 报错的组件会被编译器跳过——这是渐进迁移的安全网。

### 7.4 收益与限制

**结论**：收益主要落在「重渲染热点」上；边界是它**不改变语义，也就不解决语义性开销**——该提交多少 DOM 还是多少，该发多少请求还是多少。

| 维度 | 内容 |
| --- | --- |
| 收益来源 | 组件级 props 缓存（等价自动 memo）+ 值级缓存（等价自动 useMemo/useCallback），免手写、免维护依赖数组 |
| 官方证据 | v1.0 发布提供 Sanity Studio、Wakelet 案例；v1.0 起 compiler 还支持可选链与数组索引作为依赖，减少无效缓存 |
| 限制一 | 不遵循 Rules of React 的代码被跳过（lint 会指出）；外部可变数据的读写模式依然要靠人工处理 |
| 限制二 | 语义不变意味着「提交重」「网络瀑布」类问题（1.1 的另两类）不在射程内 |
| 限制三 | 编译与运行时缓存有构建体积与内存成本；极端热点仍需 Profiler 定位后人工优化 |

**实践**：接入后**回到 1.2 的度量闭环**——录制同一交互，对比 Profiler 里热点组件的 actualDuration 与重渲染范围变化；compiler 不是「开了就不用测」。

### 7.5 与手动 memo/useMemo 的共存策略

**结论**：共存是官方支持的常态：手动 `useMemo`/`useCallback`/`memo` 的语义编译器可以识别并保留；迁移期的现实策略是「lint 先行、热点复核、逐步清理」。

1. **先上 lint**：`eslint-plugin-react-hooks@latest` 的 recommended 预设不需要装 compiler，直接暴露 Rules of React 违例——它同时是 compiler 的准入体检；
2. **目录级渐进启用**：按官方 incremental adoption guide 分目录/分支开启，healthcheck 量化覆盖率；
3. **存量代码**：写错的依赖数组在编译后语义不变但缓存可能失效，lint 会逐步暴露；已确认为热点的组件，compiler 生效后可以移除手动 memo（用 Profiler 复测确认）；
4. **新代码**：默认不写手动 memo，只有 Profiler 证明 compiler 没覆盖到的热点才人工介入。

**追问：有了 Compiler，还需要懂本文第 2~6 章吗？** 需要。Compiler 自动化的是「引用稳定与浅比较」这一层；Context 拆分、children 组合、虚拟列表、deferred value、不可变数据流仍然要人设计——它们决定「更新的传播范围」，而不是「值有没有缓存」。

---

## 8. 边界与代价：什么不该优化

### 8.1 过度优化清单

| 不该做的事 | 为什么 | 判断标准 |
| --- | --- | --- |
| 给所有组件包 memo、所有函数包 useCallback | 比较成本、内存成本、依赖遗漏 bug 三重付费 | Profiler 里不重渲染的组件不需要 memo |
| 自定义深比较 | 数据深度不可控时慢得离谱（官方文档明确警告） | 仅限深度已知且有限的数据 |
| 把 memo/缓存当正确性工具（「不重渲染就不会错」） | memoization 可被 React 丢弃，语义保证必须来自数据流设计 | 正确性靠 state 归属与依赖设计 |
| 预防性优化（「以后可能会卡」） | 复杂度先付，收益不确定 | 有测量数据再动手 |
| 对低频管理页做虚拟列表/拆分 Context | 维护成本超过收益 | 用户可感知的卡顿才值得结构性改造 |

### 8.2 排查路径

```mermaid
flowchart TD
    A["用户可感知卡顿"] --> B["Performance 面板定位卡顿区间<br/>（含 19.2 React Performance Tracks）"]
    B --> C{"render 多还是 commit 重？"}
    C -- "render 多" --> D["Profiler 找热点组件"]
    D --> E["逐条核对 2.2 条件：<br/>props 引用？Context？自身更新源？"]
    E --> F["对应 3/4/5 章手段修复"]
    C -- "commit 重" --> G["减少 DOM 变更量：<br/>虚拟列表 / 拆分提交 / Effect 瘦身"]
    C -- "都不是（网络/加载）" --> H["分包、懒加载、预取：见 SSR 专题"]
```

### 8.3 SSR 时代重点的变化

**结论**：Server Components 与流式 SSR 把优化的重心从「交互期少渲染」扩展到「首屏流水线」——客户端 JS 体积、流式返回顺序、水合成本成为一等公民，而交互期的 bailout 模型（第 2~5 章）不变。

| 时代 | 主要矛盾 | 代表手段 |
| --- | --- | --- |
| 纯 CSR | 首屏慢、包体大 | 分包、懒加载 |
| 流式 SSR | 水合阻塞、内容逐块显示 | 选择性水合、Suspense 分块 |
| RSC 时代（19.x） | 水合成本 + 交互期渲染并存 | Server Components 减少客户端 JS、`<Activity>` 预渲染隐藏内容、Partial Pre-rendering |

React 19.2 的几个变化都指向首屏流水线：SSR 的 Suspense 边界 reveal 批量化（总加载时长接近 2.5s LCP 阈值时立即放开）、Partial Pre-rendering（静态部分预渲染、动态部分恢复）、`<Activity mode="hidden">` 预渲染离屏内容且不影响可见部分的性能。这些机制的展开见 [React 19 与并发特性](react19-and-concurrency.md) 与 [SSR 与 Server Components](ssr-and-server-components.md)。**不变的是**：水合完成后，交互期的重渲染模型与本文第 2 章完全一致。

---

## 9. 高频追问集

**Q1：useMemo 什么时候不该用？**
期望答案：计算很便宜时（比较成本 > 重算成本）；依赖里放每次都新建的对象导致永远 miss 时；需要「只执行一次」语义时（缓存可被 React 丢弃，语义保证应用 Effect 或模块级变量）；render 阶段副作用绝不放 useMemo。判断公式：重算成本 × 预期命中次数 −（比较 + 内存成本）> 0 才值得。

**Q2：useCallback 每次都新建函数吗？**
期望答案：不缓存时内联箭头函数每次渲染都会新建函数对象；useCallback 的作用是「依赖不变时复用上一次的函数对象」。依赖每次都变（比如依赖了每次新建的对象）时，缓存等价失效、效果等同每次新建——所以 useCallback 的前提是依赖本身可稳定。另外首渲染必然新建一次。

**Q3：key 强制重挂载怎么用？**
期望答案：给组件（或子树）传 `key={someValue}`，值变化时 React 卸载旧组件、重新挂载新组件，内部 state 全部重置——这是「重置表单/重置分页状态」的标准手法，比手动清理 state 可靠。代价是销毁重建（组件树大时有成本）；反向的坑是 key 用错位置导致意外丢状态（详见 [Diff 与 Keys](diff-and-keys.md)）。

**Q4：大计算放哪里？**
期望答案：三个选项按序考虑——(1) 移出渲染路径：用 `useMemo` 避免重复算 + `useDeferredValue`/transition 降优先级；(2) 时间分片：手动 `requestIdleCallback`/`setTimeout` 切块让出主线程，避免长任务阻塞渲染（机制见 [事件循环](../javascript/event-loop.md)）；(3) Web Worker：真正并行，但与主线程通信有结构化克隆成本、不能碰 DOM。数据量极大且结果可缓存时，Worker + 缓存收益最高。

**Q5：SSR 时代性能优化重点有什么变化？**
期望答案：交互期模型不变（仍是 bailout + 提交成本），新增了首屏流水线维度：Server Components 减少客户端 JS 与水合成本；流式 SSR 下关注内容返回顺序与 Suspense 分块；19.2 的 reveal 批量化、Partial Pre-rendering、`<Activity>` 都在压缩「水合到可交互」的时间。优化清单从「组件级 memo」扩展为「包体、流式、水合、交互」四段。

**Q6：memo 组件消费 Context 为什么照常重渲染？怎么救？**
期望答案：memo 只比较 props，Context 传播不经过 props（官方文档明确行为）。救法：拆组件——外层小函数组件读 Context、把值作为 prop 传给内层 memo 组件；或从根上拆 Context/换 selector 订阅（4.2、4.4）。

**Q7：children 传进去的 JSX 每次「都新建」，为什么组合模式还有效？**
期望答案：组合模式的稳定不来自「children 内容不变」，而来自「children 元素在 Provider 外部创建，Provider 内部重渲染时收到的还是同一个元素引用」——命中 2.2 的元素引用相同路径，整棵 children 子树被 bailout。这是引用比较体系里「免费」的一档，连 useMemo 都不需要。

**Q8：React Compiler 会让手动优化技能作废吗？**
期望答案：不会。它自动化的只是「值级与组件级缓存」；Context 拆分、children 组合、虚拟列表、数据流设计、Effect 瘦身仍需人工；不遵循 Rules of React 的代码编译器会跳过；度量（Profiler/Performance Tracks）仍是前提。技能结构的变化是「手写缓存量下降，设计与度量能力权重上升」。

---

## 10. 参考资料

- 官方文档：[memo](https://react.dev/reference/react/memo)、[useMemo](https://react.dev/reference/react/useMemo)、[useCallback](https://react.dev/reference/react/useCallback)、[useContext](https://react.dev/reference/react/useContext)、[useDeferredValue](https://react.dev/reference/react/useDeferredValue)、[Profiler](https://react.dev/reference/react/profiler)、[useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)
- 官方博客：[React 19.2](https://react.dev/blog/2025/10/01/react-19-2)（Performance Tracks）、[React Performance Tracks](https://react.dev/reference/dev-tools/react-performance-tracks)、[React Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1)、[React 19.3](https://react.dev/blog/2026/09/09/react-19-3)
- React Compiler 文档：[Learn React Compiler](https://react.dev/learn/react-compiler)、[Installation](https://react.dev/learn/react-compiler/installation)（babel-plugin-react-compiler、eslint-plugin-react-hooks 预设、healthcheck、Memo ✨ 验证）
- React 源码锚点（facebook/react 仓库）：
  - `packages/react-reconciler/src/ReactFiberBeginWork.js#updateSimpleMemoComponent` / `#updateMemoComponent`（浅比较 + ref 比较 + 默认 compare 回退 shallowEqual）
  - `packages/react-reconciler/src/ReactFiberBeginWork.js#bailoutOnAlreadyFinishedWork`（childLanes 检查、lazilyPropagateParentContextChanges、return null）
  - `packages/react-reconciler/src/ReactFiberBeginWork.js#attemptEarlyBailoutIfNoScheduledUpdate` / `#checkScheduledUpdateOrContext`
  - `packages/react/src/ReactMemo.js#memo`（REACT_MEMO_TYPE 元素与 compare 字段）
  - `packages/shared/shallowEqual.js`（逐键 Object.is）
  - `packages/react/src/ReactCompilerRuntime.js`（`export {useMemoCache as c}`，即 `react/compiler-runtime`）
- 生态：[immer](https://immerjs.github.io/immer/)（结构共享）、[react-window](https://github.com/bvaughn/react-window)、[react-virtuoso](https://virtuoso.dev/)（虚拟列表）
- 兄弟专题：[summary](summary.md)、[JSX 与虚拟 DOM](jsx-and-virtual-dom.md)、[Fiber 架构](fiber-architecture.md)、[Diff 与 Keys](diff-and-keys.md)、[Hooks 机制](hooks-mechanics.md)、[Effects 与生命周期](effects-and-lifecycle.md)、[组件模式](component-patterns.md)、[状态管理](state-management.md)、[React 19 与并发特性](react19-and-concurrency.md)、[SSR 与 Server Components](ssr-and-server-components.md)、[事件循环](../javascript/event-loop.md)

---

## 附：一页速记

**模型与度量**
1. 性能问题三类：渲染多（re-render）、提交重（DOM/Effect）、资源重（网络/包体）；先分类再动手。
2. 度量闭环：DevTools Profiler（组件级）→ 19.2 Performance Tracks（优先级/组件轨道）→ `<Profiler>` API（线上采样，baseDuration vs actualDuration 判断 memo 是否生效）。
3. 重渲染四来源：自身 state、父渲染连带、Context 变化、外部 store 订阅；重渲染 ≠ 动 DOM。

**bailout 与 memo**
4. bailout 真正条件：无调度更新 + props 引用相等/浅等 + ref 不变；子树有无工作看 childLanes（`ReactFiberBeginWork.js#bailoutOnAlreadyFinishedWork`）。
5. memo 默认逐 prop `Object.is`（`shared/shallowEqual`）；「性能优化，不是保证」——官方原话。
6. memo 失效三原因：props 不稳定引用（children 最常见）、Context 变化、边界放错/自身更新源。
7. useMemo/useCallback 代价：首渲染必执行、逐依赖比较、内存占用；语义不可靠（缓存可被丢弃），只做性能。

**Context 与数据**
8. Provider value 每次新建对象 = 全部消费者陪跑；拆读写/按频率拆/状态下放；children 组合模式免费稳定（引用相同路径）。
9. 多组件细粒度订阅用 selector（useSyncExternalStore + 引用比较），粒度在切片不在整个对象。
10. 不可变更新是 bailout 的前提：mutation 让引用不变 → 该更新不更新；immer 结构共享两头兼顾（变更路径新引用、其余旧引用）。

**列表、高频与编译器**
11. 千行列表用虚拟化（可视区裁剪，DOM ≈ 常量）；行内状态会随滚动丢失，状态要外置。
12. 防抖/节流管「事件频率」，useDeferredValue 管「渲染优先级」（并发特性）。
13. React Compiler v1.0（2025-10 GA）：构建期自动 memoization，产物为 `_c`/`useMemoCache` 缓存槽；遵循 Rules of React 是前提，lint 报错 = 该组件被跳过；语义不变，所以提交重/网络问题不归它管。
14. 共存策略：lint 先行 → 目录级渐进 → 热点用 Profiler 复核 → 新代码默认不手写 memo。

**一句话**
> React 性能优化的全部心法，是让「没变的东西」在引用比较下被识别出来——稳定引用、缩小订阅粒度、找准 memo 边界；Compiler 只是把「写缓存」这一步自动化了，识别「什么该被缓存」的能力仍然是工程师的。
