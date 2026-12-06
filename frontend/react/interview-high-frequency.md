# React 高频面试题速记（80% 面试场景）

> 一句话定位：把 React 面试里真正被反复问到的高频题压缩成能直接开口说的一段话——只覆盖约 80% 面试场景的高频题，面试前 15 分钟速览用；完整深挖版见 [summary.md](summary.md)。

预计阅读时间：大约 15 分钟

## 高频考点速查表

| 考点 | 一句话答案（可直接背） | 常见追问方向 |
| --- | --- | --- |
| Q1 · 核心心智模型 | UI 是状态的纯函数：只声明视图，更新怎么落地交给 React | 渲染纯的边界 / 改了数据不更新 |
| Q2 · JSX 与虚拟 DOM | JSX 编译成 jsx() 调用产出普通对象；虚拟 DOM 是编程模型不是性能银弹 | 虚拟 DOM 快吗 / 为什么不去掉 |
| Q3 · Fiber 与两阶段 | Fiber 把递归换成可中断的链表遍历；render 可丢、commit 不可断 | 双缓冲 / 为什么用 MessageChannel |
| Q4 · diff 算法 | 同层比较、type 判定、key 标识三条假设，把树 diff 从 O(n³) 压到 O(n) | 两轮循环 / 跨层移动的代价 |
| Q5 · key 的要求 | key 是兄弟间稳定唯一的身份标识，index 在插入删除时让状态错绑 | index 何时安全 / 强制重置技巧 |
| Q6 · Hooks 规则 | Hook 状态存链表、按调用顺序对齐槽位，条件调用会读到别人的状态 | use() 为何例外 / 自定义 Hook 共享吗 |
| Q7 · setState 调度语义 | 不是异步 API 是调度语义：同步入队、不立即渲染，18 起全场景批处理 | flushSync / 函数式更新 |
| Q8 · 闭包陷阱 | 回调捕获的是那次渲染的快照；解药是函数式更新、useRef、useEffectEvent | setInterval 计数 / Effect 读旧值 |
| Q9 · 依赖数组与 cleanup | 依赖是诚实清单、Object.is 浅比较；cleanup 在下次执行前与卸载时跑 | 对象依赖 / StrictMode 双跑 |
| Q10 · memo 三件套 | memo 跳子树、useMemo 缓存值、useCallback 缓存引用，前提是引用稳定 | 为什么加了 memo 还渲染 / Compiler |
| Q11 · Context 边界 | Context 是注入不是订阅：value 一变通知所有消费者，还能穿透 memo | 为什么不能当状态库 / 拆分方案 |
| Q12 · 合成事件 | 事件统一委托到 root 容器再合成派发；17 起从 document 改到 root | 事件优先级 / 事件池为什么移除 |
| Q13 · 受控 vs 非受控 | 受控 value+onChange 单一真相源；非受控 defaultValue+ref 零渲染 | file input / 大表单怎么做 |
| Q14 · 组件通信 | props 向下、事件向上，逃逸通道是 Context、ref、外部 store 与 URL | 五层透传 / forwardRef 还要写吗 |
| Q15 · 状态管理选型 | 先分 server state 与 client state，再按共享范围挑 Context、Zustand、RTK | 为什么不用 useEffect 订阅 / Recoil |
| Q16 · 并发特性 | 可中断、可丢弃、按优先级交错，不是多线程；transition 给紧急更新让路 | 并发会更快吗 / 两者怎么选 |
| Q17 · SSR 与水合 | 拿客户端 Fiber 认领服务端 HTML 再接事件；两端不一致就是 mismatch | 水合为什么贵 / 流式 SSR 改变了什么 |
| Q18 · RSC 心智模型 | 服务器运行、零客户端 JS、不交互的组件；use client 划边界，与 SSR 正交 | 和 SSR 的关系 / use server 属于谁 |

## 高频问答

### 第一组：模型与渲染机制

#### Q1. React 的核心心智模型是什么？这条约定又约束了什么？

**一句话结论**：UI 是状态的纯函数——同样的 props/state 必须渲染出同样的输出；开发者只声明"状态对应什么视图"，"怎么变过去"由 React 计算。这条约定直接推出渲染必须纯、状态不可变、数据单向流动三条硬规则。

**展开要点**：

- 声明式：描述"给定状态下长什么样"，不写"从上一个状态怎么改过去"
- 组件化：UI 由组件树构成，数据沿树向下流动，props 是唯一入口
- 渲染必须是纯函数：不改外部变量、不碰 DOM、不发请求
- 状态不可变更新：返回新引用，React 用 Object.is 比较，引用没变就跳过
- 副作用全部收敛到 Effect，事件沿回调向上冒泡回父级

**常见追问**：

- 追问：渲染期间能发请求吗？→ 应对：不能。render 要可重入、可中断、可丢弃，并发下可能跑多次，有副作用的代码会被重复执行
- 追问：我改了数据为什么界面不更新？→ 应对：原地 mutate 后引用没变，被 Object.is 判定为无变化静默跳过，这是第一大根因

#### Q2. JSX 是语法糖，那虚拟 DOM 是什么？它真的更快吗？

**一句话结论**：JSX 被 Babel/SWC 编译成对 jsx-runtime 的 `jsx()` 调用，运行时只有描述 UI 的普通对象（ReactElement），不存在"JSX"这个东西；虚拟 DOM 在 React 里就是 Fiber 树，它解决的是编程模型问题，不是性能银弹。

**展开要点**：

- React 17（2020-10）引入自动 JSX transform，不必再手写 import React
- ReactElement 只有 type/props/key/ref 四个字段，不含任何 DOM 引用
- key 写在 `jsx()` 第三个参数上，`props.key` 拿不到，`element.key` 才有
- 它是一条链路：状态 → 描述 → 与上次描述 diff → 最小化 DOM 操作
- 跨平台抽象：同一份组件可渲染到 DOM、Native、SSR 字符串

**常见追问**：

- 追问：虚拟 DOM 比直接操作 DOM 快吗？→ 应对：不快。diff 加全量比较的开销通常大于精细的手写 DOM 操作，所以它从来不是性能方案
- 追问：那为什么不去掉虚拟 DOM？→ 应对：去掉等于放弃"运行时按优先级调度、可中断"的能力，并发渲染就没了地基

#### Q3. Fiber 要解决什么问题？render 和 commit 为什么一个能中断、一个不能？

**一句话结论**：Fiber（React 16，2017-09）把旧架构不可中断的递归栈，换成带 child/sibling/return 指针的链表，让渲染变成可暂停、可丢弃重来的工作单元。render 阶段只是"算出一棵新树"，所以能中断；commit 阶段 DOM 已经改了一半，中断就是半截 UI，所以必须同步。

**展开要点**：

- 可中断的本质是"递归改链表遍历"，随时能停下并记住位置
- 双缓冲：内存里同时有 current 与 workInProgress 两棵树，commit 后切 root 指针
- commit 三段：mutation 改 DOM → layout 跑 useLayoutEffect → passive 异步跑 useEffect
- subtreeFlags 位图自下而上聚合，commit 只下钻有副作用的分支，不重扫全树
- 时间切片靠 scheduler 包，用 MessageChannel 宏任务模拟，每片约 5ms 检查是否让路

**常见追问**：

- 追问：为什么不用 requestIdleCallback？→ 应对：Safari 长期不支持、低频设备回调太稀疏、无法保证优先级顺序
- 追问：Fiber 和虚拟 DOM 是一回事吗？→ 应对：Fiber 是 React 16 后虚拟 DOM 的具体形态，额外带了调度信息与副作用标记

### 第二组：diff 与 key

#### Q4. React 的 diff 是怎么把 O(n³) 降到 O(n) 的？

**一句话结论**：它不做通用树 diff，而是靠两条官方假设（社区常展开为三条策略）砍掉大量无用比较——只比同层、type 不同就整棵重建、同层同 type 的元素靠 key 匹配身份，于是复杂度降到 O(n)。

**展开要点**：

- 同层比较：不跨层移动，跨层就当旧子树销毁、新子树重建
- type 判定：标签或组件变了直接重建，不再深入比较内部
- 单节点只比 type 和 key，两个都相同就复用
- 多节点走两轮：第一轮从左到右同序复用，遇 key 或 type 不同就停
- 第二轮把剩余旧节点按 key 建 Map，逐个查表复用，没被复用的标删除

**常见追问**：

- 追问：既然要建 Map，为什么还留第一轮？→ 应对：顺序稳定时第一轮就全部复用，省掉建表开销，而这正是最常见的情况
- 追问：key 稳定但顺序全乱会怎样？→ 应对：第一轮立刻 break，全部走第二轮 Map，仍能复用但移动标记变多

#### Q5. key 为什么不能用 index？什么情况下可以用？

**一句话结论**：key 的唯一职责是让 React 在两次渲染间认出"这是同一个东西"，要求是兄弟之间稳定且唯一，不需要全局唯一。用 index 在插入、删除、排序时会让身份错位：React 把"原来第 3 项"当成"现在第 3 项"。

**展开要点**：

- index 加插入删除：后面的元素全部错位复用，输入框内容与滚动位置错绑
- `Math.random()` 作 key：每次渲染全变，元素全卸载重建，性能崩且状态全丢
- key 变化等于显式声明"身份变了"，可用于强制重置，但要接受整棵子树重建的代价
- 本质判断：不是 index 坏，而是任何"跨渲染会变"的 key 都坏

**常见追问**：

- 追问：index 到底什么时候安全？→ 应对：列表纯静态、不重排、元素无内部状态时与稳定 id 等价，但这依赖"未来不变"的假设
- 追问：那为什么团队规范统一禁止？→ 应对：规范买的是"不会因为某天加了删除按钮而崩"，单点判断省下的成本不值这个风险

### 第三组：Hooks 与状态

#### Q6. 为什么 Hooks 不能写在条件语句或循环里？

**一句话结论**：函数组件的 Hook 状态存在 fiber.memoizedState 指向的单向链表上，React 不靠名字、只靠调用顺序对齐槽位；条件或循环调用会让指针错位，A 的 Hook 读到 B 的状态。

**展开要点**：

- renderWithHooks 把 workInProgressHook 指向链表头，每调一个 Hook 沿链表前移一步
- 两次渲染顺序不同 → 槽位错位 → 状态错乱，React 开发期抛错兜底
- 规则落成两句话：只在顶层调用、只在组件或自定义 Hook 内调用
- eslint-plugin-react-hooks 把这条规则做成硬约束，评审不该靠人肉
- 唯一的例外是 `use()`：它读 context 或外部 promise，不维护自己的状态槽位

**常见追问**：

- 追问：if 条件永远不变，是不是就可以包？→ 应对：不行。条件本身可能变，且规则一旦开口子就无法静态检查
- 追问：两个自定义 Hook 之间共享状态吗？→ 应对：不共享，每次调用产生独立状态；要共享就提升到共同父级或上外部 store

#### Q7. setState 是异步的吗？为什么连着写三次只渲染一次？

**一句话结论**：它不是异步 API，而是调度语义——调用时同步完成"把 update 挂进该 Hook 的更新队列 + 发起调度"两件事，只是不立即渲染；同一批次内的多次调用会被合并成一次渲染。React 18 起所有更新来源都自动批处理。

**展开要点**：

- "看起来异步"是因为渲染被排到当前任务结束后的调度批次执行
- 要拿上一个状态就用函数式更新 `setCount(c => c + 1)`，函数按序重放队列
- `flushSync(fn)` 能强制同步 flush，但会打断批处理，慎用
- useState 是整对象替换不合并，class 的 this.setState 才是浅合并
- 17 及以前只有事件处理器内批处理，18 起 promise、setTimeout、原生事件也合并

**常见追问**：

- 追问：setState 之后能立刻读到新值吗？→ 应对：不能，读到的是本轮闭包快照；要基于新值做后续动作就放进 Effect 或函数式更新
- 追问：连续三次 setCount(count + 1) 为什么只加一？→ 应对：三次都读到同一快照，改成函数式更新才会累加三次

#### Q8. 什么是闭包陷阱（stale closure）？怎么解决？

**一句话结论**：函数组件每次渲染就是一次函数执行，事件回调捕获的是那一次渲染的 props/state 快照；把回调塞进 setTimeout、事件监听器或依赖数组不全的 Effect 后，执行时读到的仍是旧值。

**展开要点**：

- 三种解法按推荐排序：函数式更新 → useRef → useEffectEvent
- useRef 是跨渲染的可变盒子，current 始终最新，改它不触发渲染
- useEffectEvent（React 19.2 稳定）内总能读到最新值，且不进依赖数组
- 经典题：setInterval 里 `setCount(count + 1)` 永远只加 1，因为 count 被空依赖闭包锁成 0
- 根因是闭包加批处理两个考点叠加，不是 React 的 bug

**常见追问**：

- 追问：useEffectEvent 能随便用吗？→ 应对：只能声明在与它配套的 Effect 同组件或同自定义 Hook 内，它是语义工具不是绕过 lint 的后门
- 追问：只在事件处理器里用会踩闭包吗？→ 应对：不会，那个回调本来就是本次渲染创建的最新闭包

#### Q9. useEffect 的依赖数组和 cleanup 到底怎么理解？

**一句话结论**：依赖数组是"这个 Effect 依赖了哪些响应式值"的诚实清单，React 用 Object.is 逐项浅比较决定是否重跑；cleanup 在"下一次 Effect 执行前 + 组件卸载时"运行，负责把上一轮建立的外部连接拆掉。

**展开要点**：

- 省略数组：每次渲染后都跑；空数组：只在挂载后跑一次，闭包是首帧快照
- 对象、数组、函数作依赖每次渲染都是新引用，所以每次都会重跑
- 解法：依赖收敛成原始值（如 obj.id）、useMemo 稳定引用、useEffectEvent 挪走只读逻辑
- cleanup 必须对称：订阅配退订、定时器配清除、请求配 abort
- useLayoutEffect 在 paint 前同步跑，适合测量 DOM 后立即调整避免闪烁

**常见追问**：

- 追问：StrictMode 为什么 Effect 跑两次？→ 应对：开发期故意 mount → unmount → remount，专门暴露清理不对称的组件，生产不双跑
- 追问：Effect 死循环怎么查？→ 应对：先看依赖里有没有每次新建的引用，再看 Effect 里有没有 setState 改到自己的依赖

### 第四组：性能优化

#### Q10. memo、useMemo、useCallback 各解决什么？为什么加了 memo 还在渲染？

**一句话结论**：`React.memo` 浅比较 props 跳过整棵子树，`useMemo` 缓存计算结果，`useCallback` 缓存函数引用，三者是组合拳——memo 生效的前提是"传进来的 props 引用稳定"，否则浅比较永远失败。

**展开要点**：

- 失效一：子组件没包 memo，父组件一渲染默认自顶向下全量渲染
- 失效二：props 传内联对象、数组或函数，每次渲染都是新引用
- 失效三：children 是 JSX 字面量，每次都是新 Element
- 失效四：Context value 变了会绕过 memo，所有消费者强制重渲染
- 不是越多越好：比较有成本、缓存占内存、依赖写错还会引入 bug

**常见追问**：

- 追问：React Compiler 来了还要手写吗？→ 应对：v1.0（2025-10）做编译期自动 memo，前提是遵守 Rules of React；存量代码与三方库仍靠手写纪律
- 追问：useMemo 能保证不重算吗？→ 应对：不能，官方只承诺它是性能优化，语义上 React 随时可以丢弃重算

#### Q11. Context 的性能边界在哪？它能当状态管理用吗？

**一句话结论**：Context 是"注入"机制不是"订阅"机制——value 一变会通知所有消费者，而且能穿透 memo；所以它适合主题、locale、当前用户这类低频全局值，不适合高频更新的业务状态。

**展开要点**：

- 优化三招：拆分 Context（高频低频分开）、useMemo 包 value、派生值下放消费端
- 没有 selector 粒度，做不到"只让用到这个字段的组件更新"
- 不是状态管理工具：没有中间件、没有 DevTools、没有时间旅行
- 高频更新用外部 store（Zustand 或 Redux）配合 selector
- React 19 起可以直接用 `<Context value>` 当 Provider，不必写 .Provider

**常见追问**：

- 追问：为什么"用 Context 做全局状态管理"是减分项？→ 应对：高频更新会让所有消费者跟着渲染，且缺选择器、中间件与调试生态
- 追问：Context 变化为什么绕过 memo？→ 应对：订阅关系挂在 fiber 上，value 变了直接标脏，与 props 比较无关

### 第五组：事件与表单

#### Q12. 合成事件是什么？React 17 为什么把事件委托改到 root？

**一句话结论**：React 不把事件直接绑在元素上，而是统一委托到根容器，再沿 Fiber 树以"模拟捕获/冒泡"的方式派发 SyntheticEvent，用来抹平浏览器差异并统一收口调度与优先级。17 从 document 改到 root，是为了多版本共存与渐进升级。

**展开要点**：

- 17 之前委托在 document，多个 React 版本共存时事件互相干扰
- 17 起委托在 createRoot 的挂载点，stopPropagation 语义更符合直觉
- `e.nativeEvent` 拿原生事件；`e.stopPropagation()` 是合成层面的
- onTouchStart、onWheel 默认挂 passive 监听，里面不能 preventDefault
- 事件池在 17 被移除，事件对象可异步使用，`e.persist()` 一并删除

**常见追问**：

- 追问：事件类型会影响更新优先级吗？→ 应对：会。click、keydown 走同步 lane，mousemove、scroll 走更低 lane，startTransition 再降一级
- 追问：合成事件能拦住 document 上的原生监听吗？→ 应对：17 前委托就在 document，合成层管不住那一级；17 起委托降到 root 才对齐直觉

#### Q13. 受控组件和非受控组件怎么选？

**一句话结论**：受控 = value 由 state 驱动 + onChange 回写，真相源在 React；非受控 = DOM 自己持有值，React 只在需要时用 defaultValue + ref 读。选型看你要不要即时掌控每一次输入。

**展开要点**：

- 受控天然支持即时校验、联动、格式化，代价是每次输入一次 render
- 非受控零 render、代码少，适合一次性提交的简单表单
- file input 只能非受控，浏览器安全限制下 value 是只读的
- 受控传了 value 却没传 onChange：输入被冻结，React 还会告警
- 大表单用非受控加 react-hook-form，内部靠订阅做字段级隔离渲染

**常见追问**：

- 追问：受控一定性能差吗？→ 应对：不一定。把 state 放在最小范围，或换成非受控加订阅，就能避免整页跟着重渲染
- 追问：非受控怎么取值？→ 应对：提交时读 ref.current.value，或者直接表单的 FormData

### 第六组：通信与状态管理

#### Q14. 组件之间怎么通信？五层透传怎么办？

**一句话结论**：React 是单向数据流，所有通信最终都归到两条通道——数据从上往下（props/children）、事件从下往上（回调）；再加三条逃逸通道：Context、ref、外部 store。

**展开要点**：

- 状态提升：兄弟共享状态提到最近公共父级，但会让整棵大子树跟着渲染
- Context 适合跨层低频值，高频值上外部 store
- ref 与 useImperativeHandle 做命令式调用；19 起 ref 只是普通 prop
- Portal 只改 DOM 挂载位置，React 树关系不变，事件仍按 React 树冒泡
- URL 是被低估的状态层：可分享、可回退、SEO 友好

**常见追问**：

- 追问：五层传一个值到第五层，怎么选？→ 应对：先问这值属于谁——全局环境用 Context 或 store，业务流用 URL 或提升，纯粹层级问题就用 children 把层级摊平
- 追问：forwardRef 还要写吗？→ 应对：19 起 ref 是普通 prop，forwardRef 参考页已标 Deprecated 但未移除，新代码可以不写

#### Q15. 状态管理怎么选型？Redux、Zustand、Jotai、TanStack Query 怎么分工？

**一句话结论**：先分层——server state 是"缓存"，client state 才是"状态"；client state 再按共享范围分局部（useState）、跨层（Context 或提升）、全局（store）。TanStack Query 管请求缓存，不能替代状态库。

**展开要点**：

- 只有服务端数据展示：TanStack Query v5 或框架 loader，根本不需要状态库
- 少量跨层 UI 状态：useState 加组合，必要时才上 Context
- 中小型全局状态选 Zustand（外部 store + selector，最像全局 useState）
- 复杂派生链、极细粒度更新选 Jotai（原子依赖图）
- 大型团队、严格规范、重 DevTools 选 Redux Toolkit，别裸写 Redux

**常见追问**：

- 追问：为什么不用 useEffect + useState 订阅 store？→ 应对：订阅时机晚、并发下会撕裂、getSnapshot 不稳定还会死循环
- 追问：Recoil 还能选吗？→ 应对：2025-01-01 已被 Meta 归档转只读，新项目别选；它的思想由 Jotai 延续

### 第七组：并发与渲染架构

#### Q16. React 18 的并发渲染到底是什么？

**一句话结论**：它是"渲染过程可中断、可暂停、可丢弃重来，并按优先级交错处理多个更新"的能力，React 18 起默认开启；它不是多线程，JS 仍然是单线程，"并发"指的是渲染任务与交互任务的调度关系。

**展开要点**：

- 紧急更新走同步 lane，transition 更新可被高优先级打断、可丢弃重来
- useTransition 包"更新动作"，附带 isPending 驱动进度态
- useDeferredValue 包"值"，先显示旧值再在后台渲染新值
- 两者都不防抖：每次都会渲染，只是优先级低，节流还得自己加
- 撕裂是中断 render 两侧读到不一致快照，靠 lanes 加 useSyncExternalStore 解

**常见追问**：

- 追问：并发会让页面更快吗？→ 应对：不一定。它让交互更快，总渲染量反而可能更多，本质是响应性换吞吐
- 追问：useTransition 和 useDeferredValue 怎么选？→ 应对：要指定"哪次 setState 降级"用前者，只有一个值需要降级用后者

#### Q17. SSR 水合是什么？hydration mismatch 怎么排查？

**一句话结论**：水合是把事件监听与状态"接回"服务端渲染出的静态 HTML——React 不重建 DOM，而是拿客户端 render 出的 Fiber 树去认领已有节点；服务端与客户端渲染结果不一致就是 mismatch。

**展开要点**：

- 常见原因：Date.now、随机数、locale 时间格式在两端不一致
- 还有依赖 window 的分支，以及无效 HTML 嵌套（p 里放 div 会被浏览器改写）
- 手段：两端算同一个值、浏览器专属逻辑挪进 Effect
- suppressHydrationWarning 只压一层文本，别当万能药
- React 19 把水合错误日志改成单条 diff 输出，并跳过第三方脚本注入的标签

**常见追问**：

- 追问：水合为什么"贵"？→ 应对：HTML 提前到了但 JS 一点没少，仍要下载并执行整棵树，这正是 RSC 要解决的问题
- 追问：流式 SSR 改变了什么？→ 应对：HTML 按 Suspense 边界流式输出，先到的部分先水合，不用整页等最慢的那个数据

#### Q18. RSC 的心智模型是什么？它和 SSR 是什么关系？

**一句话结论**：RSC 是在服务器上运行、输出序列化 UI 描述（RSC payload）、完全不进客户端 bundle 的组件；`"use client"` 划出客户端边界，两侧靠可序列化的 props 通信。SSR 与 RSC 是正交的两件事。

**展开要点**：

- 不能用 useState、useEffect 和浏览器 API，但组件本身可以是 async
- 零客户端 JS：重量级依赖留在服务端，这是它相对 SSR 的增量
- `"use server"` 不是 RSC 的标记，它属于 Server Actions，是最高频混淆点
- SSR 解决"首屏 HTML 从哪来"，RSC 解决"客户端 JS 传多少"
- 用 RSC 就该用框架（Next.js App Router），自研 bundler 集成是高危动作

**常见追问**：

- 追问：RSC 能替代 SSR 吗？→ 应对：不能。两者解决不同问题，App Router 是 RSC 加流式 SSR 同时启用
- 追问：Server Component 里能写交互吗？→ 应对：不能，交互要下沉到标了 "use client" 的 Client Component

## 经典对比与选型

**受控 vs 非受控**

| 维度 | 受控组件 | 非受控组件 | 怎么选 |
| --- | --- | --- | --- |
| 真相源 | React state | DOM 自身 | 要单一真相源选受控 |
| 即时校验联动 | 天然支持 | 要监听后再读 DOM | 有联动、格式化选受控 |
| 渲染成本 | 每次输入一次 render | 零 render | 几十字段的大表单选非受控 |
| file input | 不支持，value 只读 | 唯一可行 | 文件上传只能非受控 |
| 代码量 | 每字段都要 state 加 onChange | defaultValue 加 ref | 一次性提交的简单表单选非受控 |

选型结论：**要"每个字符都可控"用受控，要"少渲染少样板"用非受控**；大表单的工程答案是"非受控内核 + 订阅式表单库"，别把几十个输入都做成受控全局 state。

**useMemo vs useCallback**

| 维度 | useMemo | useCallback | 怎么选 |
| --- | --- | --- | --- |
| 缓存什么 | 计算结果的值 | 函数引用 | 缓存值用 useMemo |
| 典型场景 | 昂贵计算、稳定对象或数组依赖 | 传给 memo 子组件的回调 | 缓存函数用 useCallback |
| 等价关系 | 二者可互转 | useCallback(fn, deps) 约等于 useMemo(() => fn, deps) | 按语义选更可读的那个 |
| 何时不该用 | 计算很便宜、下游没人做引用比较 | 下游没有 memo 也没有依赖比较 | 都没有就直接删掉 |

选型结论：**先确认下游有人做引用比较，再决定加不加**；只有"计算确实昂贵"或"依赖必须稳定"两个理由成立时才写，其余交给 React Compiler。

**CSR vs SSR**

| 维度 | CSR | SSR | 怎么选 |
| --- | --- | --- | --- |
| 首屏 | 等 JS 下载执行完 | 服务端直接返回 HTML | 首屏与 SEO 敏感选 SSR |
| 服务器成本 | 几乎为零，静态资源走 CDN | 每次请求都要渲染 | 内容可静态化就选 SSG 或 ISR |
| SEO | 弱 | 好 | 营销页、内容页选 SSR 或 SSG |
| 交互之后 | 无服务器依赖 | 仍要水合才有交互 | 后台系统选 CSR 更省事 |
| 复杂度 | 最低 | 水合、缓存、部署全都变复杂 | 团队没有 SSR 运维能力别硬上 |

选型结论：**面向公网的营销与内容页选 SSR/SSG，登录后的后台系统老老实实 CSR**；需要兼顾时用 Next.js 做页面级混用，而不是全站一刀切。

## 场景题速答

### 场景一：列表页输入卡顿，怎么定位和优化？

- 先用 React DevTools Profiler 录一次 commit，看清"谁在渲染、为什么渲染"
- 大概率是输入框 state 与列表 state 挂在同一个父级，每次按键整表重渲染
- 拆开：输入框保持紧急更新，列表的 setState 包进 startTransition
- 行组件 memo + 稳定业务 id 作 key，单元格数据交给 TanStack Query 缓存
- 真到万行量级再上虚拟列表，行高测量与无障碍成本要算进收益

### 场景二：定时器或事件监听里读到的 state 永远是旧值

- 现象：setInterval 里写 `setCount(count + 1)`，永远只加一
- 根因：Effect 空依赖的闭包把 count 永久锁在首帧快照
- 解法一：函数式更新 `setCount(c => c + 1)`，一行解决
- 解法二：要读最新值又不想触发渲染，用 ref 存
- 解法三：Effect 里的"事件逻辑"用 useEffectEvent（19.2 起）

### 场景三：列表插入或删除后输入框内容串行

- 现象：删掉中间一项，后面几行的输入内容整体上移
- 根因：key 用了 index，React 按位置复用 fiber，身份对不上
- 修复：换成稳定业务 id 作 key，受控与非受控组件一起解决
- 顺带排查：`Math.random()` 作 key 会导致全量卸载重建，性能与状态双崩
- 例外：纯静态列表用 index 安全，但别把它写成团队规范

### 场景四：SSR 页面控制台报 hydration mismatch

- 先看 React 19 的单条 diff 日志，定位是哪段文本或属性不一致
- 高频原因：时间格式、随机数、locale、依赖 window 的分支
- 修复：两端算同一个值，或把浏览器专属逻辑挪进 useEffect
- 第三方脚本注入的节点：19 起会跳过，旧版本用 suppressHydrationWarning 兜
- 别拿 suppress 掩盖真问题，它只压一层，压不住结构差异

## 易错点

- **"虚拟 DOM 比直接操作 DOM 快"** → 正确口径：diff 加比较的开销通常更大；虚拟 DOM 的价值是声明式编程模型与跨平台，真快靠 bailout、编译优化与优先级调度。
- **"setState 是异步 API"** → 正确口径：它同步入队并同步发起调度，只是不立即渲染；"异步"是调度语义，不是 API 语义。
- **"key 必须全局唯一"** → 正确口径：只要在兄弟之间稳定唯一即可，不同层级出现相同 key 不影响正确性。
- **"`"use server"` 是 RSC 的标记"** → 正确口径：RSC 靠 `"use client"` 划边界，`"use server"` 属于 Server Actions，这是最高频的混淆点。
- **"StrictMode 双执行是 bug 或性能问题"** → 正确口径：仅开发期故意 double invoke，用来暴露副作用不纯与清理不对称，生产环境不执行。

## 文末速记

1. UI 是状态的纯函数：渲染必须纯、状态不可变更新、副作用收敛到 Effect。
2. JSX 编译成 jsx() 调用产出 ReactElement；虚拟 DOM 是编程模型，不是性能银弹。
3. Fiber 等于可中断渲染：链表工作单元加双缓冲，render 可丢弃、commit 不可断。
4. diff 三条假设：同层比较、type 不同重建、key 定身份；多节点走两轮循环。
5. key 要兄弟间稳定唯一；index 在插入删除时会让状态错绑。
6. Hook 状态存链表按调用顺序对齐，所以不能条件调用，`use()` 是唯一例外。
7. setState 是调度语义，18 起全场景批处理；闭包三解是函数式更新、ref、useEffectEvent。
8. memo 三件套是组合拳，引用不稳定全白搭，Context 变化还能穿透 memo。
9. 受控等于 state 驱动，非受控等于 defaultValue 加 ref，file input 只能非受控。
10. 并发是可中断加优先级不是多线程；SSR 管首屏 HTML，RSC 省客户端 JS，两者正交。

> 本文是 80% 场景速记版，完整深挖版见 [React 常见面试题总结](summary.md)。
