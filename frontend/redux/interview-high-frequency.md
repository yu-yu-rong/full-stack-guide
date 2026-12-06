# Redux 高频面试题速记（80% 面试场景）

> 一句话定位：Redux 面试考的不是背 API，而是能否讲清「单向数据流 + 纯函数 reducer + 不可变更新」这套模型为什么成立、在哪里失效、代价由谁承担。本文只覆盖约 80% 面试场景的高频题，面试前 15 分钟速览用；完整深挖版见 [summary.md](summary.md)。

预计阅读时间：大约 15 分钟

## 高频考点速查表

| 考点 | 一句话答案（可直接背） | 常见追问方向 |
| --- | --- | --- |
| Q1 · Redux 是什么 | 与框架无关的状态容器：单 store、只读 state、纯函数 reducer，变更可回放 | 与 React 关系 / 解决什么问题 |
| Q2 · 三大原则 | 单一数据源、state 只读、纯函数变更，分别支撑 DevTools、审计、可测试 | RTK 时代还成立吗 |
| Q3 · 单向数据流 | dispatch → reducer 算新 state → 同步通知 → 比较后重渲染 | 时序 / 为何返回 action |
| Q4 · store/action/reducer | store 存状态并通知；action 描述发生了什么；reducer 纯函数算新状态 | action 为何 plain object |
| Q5 · reducer 的红线 | 纯函数：不改入参、不发请求、不 dispatch、不依赖随机与时间 | 为什么不能 dispatch |
| Q6 · 为什么强制不可变 | 把变没变降为 O(1) 引用比较，是 selector 与 memo 的前提 | mutate 会怎样 |
| Q7 · Immer 的边界 | draft 内可变写法；不能既改又 return；仅在 produce 内有效 | autoFreeze 报错 |
| Q8 · applyMiddleware 原理 | 三层柯里化 + compose 组链，dispatch 成洋葱链，reducer 在链尾 | next 与 dispatch 区别 |
| Q9 · thunk 做了什么 | action 是函数就执行并注入 dispatch/getState，否则放行 | 第三个参数 extra |
| Q10 · thunk vs saga | thunk 就地 async；saga 声明式可测；新项目用 listener 中间件 | 2026 还选 saga 吗 |
| Q11 · createAsyncThunk | 把请求固化成 pending/fulfilled/rejected 三段 action | condition/abort 竞态 |
| Q12 · Provider 存什么 | 只存 store 实例（引用不变），数据更新走订阅不走 Context 传播 | 为何不存 state |
| Q13 · useSelector 比较 | 默认严格 `===` 比较，selector 返回新对象必重渲染 | 与 connect 差异 |
| Q14 · connect vs hooks | connect 浅比较+一次订阅+拦截父级；hooks 严格比较更灵活 | 何时还用 connect |
| Q15 · createSlice | 一处定义生成 reducer、action 与 type，draft 上可变写 | extraReducers 干什么 |
| Q16 · configureStore | 一行配好 reducer、thunk、DevTools 与三个仅 dev 的检查中间件 | 生产为何不跑检查 |
| Q17 · RTK Query | 管 server state 缓存：去重、失效、重取、竞态；tag 声明式联动刷新 | LIST tag 模式 |
| Q18 · 重渲染怎么优化 | 收窄到原始值 → shallowEqual → Reselect 记忆化，成本从低到高 | 记忆化前提 |
| Q19 · vs Context/Zustand | Context 是广播无 selector；Zustand 轻量；Redux 强在审计 | 订阅粒度 |
| Q20 · 何时不用 Redux | server state 为主、共享客户端状态少、团队小，任一条就别默认上 | 2026 默认组合 |

## 高频问答

### 一、开场：模型与原则

#### Q1. Redux 是什么？它到底解决什么问题？

**一句话结论**：Redux 是一个与框架无关的 JS 状态容器，用「单一 store + 只读 state + 纯函数 reducer」把散落各处的状态修改，收敛成可记录、可回放的事件流。

**展开要点**：

- 第一个痛点：状态被谁改了说不清——变更唯一入口是 dispatch 一个 action。
- 第二个痛点：多组件共享靠 props 层层透传——改成一棵状态树按需订阅。
- 第三个痛点：异步请求与 UI 更新混在一起——副作用收进中间件层。
- 代价是样板代码、心智约束、规模错配，分别由 RTK、Immer、选型判断回应。
- redux 核心包零 React 依赖，react-redux 才是它的官方绑定层。

**常见追问**：

- 追问：Redux 和 React 是什么关系？→ 应对：核心包是纯 JS 库，react-redux 只负责把 store 订阅接到 React 上。
- 追问：小项目能不能不用？→ 应对：能，共享客户端状态少时 Context 或 Zustand 更划算。

#### Q2. 三大原则是什么？RTK 时代还成立吗？

**一句话结论**：单一数据源、state 只读、纯函数变更——三条都不是哲学口号，而是被下游机制依赖的工程约定，RTK 时代一条没改。

**展开要点**：

- 单一 store 支撑 DevTools 全局视图、时间旅行与跨模块共享。
- state 只读（只能 dispatch action）让变更可审计、可序列化、可回放。
- 纯函数 reducer 让状态可单测、可重放，时间旅行不出错。
- 官方明确"RTK 仍然是 Redux"：还是一个 store、还是 dispatch action。
- 变的只是写法，样板被压缩，机制与边界一条没变。

**常见追问**：

- 追问：为什么不允许直接给 state 赋值？→ 应对：绕过 action 记录，审计与时间旅行同时失效。
- 追问：三原则里哪条最容易被违反？→ 应对：不可变——直接 mutate 引用没变，是最常见的"改了不更新"。

#### Q3. 单向数据流的完整链路是怎样的？

**一句话结论**：UI 触发 dispatch → reducer 同步算出新 state → store 同步通知订阅者 → selector 比较后决定是否重渲染，数据始终朝一个方向流动。

**展开要点**：

- dispatch 内部三步全同步：校验 plain object → 跑 reducer → 通知监听器。
- dispatch 返回 action 本身——这也是 thunk 写法能成立的原因。
- reducer 在 dispatch 内同步执行，dispatch 后立刻 getState 能拿到新值。
- 通知遍历监听器快照，通知期间新增或退订不影响本轮。
- reducer 里再 dispatch 会直接抛错，是纯函数约束的运行时兜底。

**常见追问**：

- 追问：dispatch 之后组件会立刻重渲染吗？→ 应对：不会，通知与渲染是两段，React 批处理会合并成一次。
- 追问：action 为什么必须是 plain object？→ 应对：要能进 DevTools、能持久化、能跨端回放；thunk 在进 store 前就拦截了函数。
- 追问：订阅通知为什么不携带 action？→ 应对：listener 拿不到"刚才发生了什么"，react-redux 自己包一层订阅去跑 selector。

### 二、store 与 reducer

#### Q4. store、action、reducer 各自负责什么？

**一句话结论**：store 是容器（存 state、跑 reducer、通知订阅者），action 是"发生了什么"的描述，reducer 是"据此算出新 state"的纯函数。

**展开要点**：

- store 的常用能力：getState、dispatch、subscribe、replaceReducer。
- action 只放"发生了什么"的最小数据（id、参数、payload），不放指令与回调。
- reducer 拿到 (state, action) 返回新 state，不认识的 action 返回原引用。
- combineReducers 按 key 把状态树分片，每个 slice 只管自己那片。
- 分片保留原引用，是"无关 action 不触发该切片订阅者"的底层保障。

**常见追问**：

- 追问：多个 store 行不行？→ 应对：技术上可以，工程上不推荐，DevTools 会断裂、跨模块要手工桥接。
- 追问：slice 返回 undefined 会怎样？→ 应对：combineReducers 直接报错，防止 reducer 写错清空状态。

#### Q5. reducer 为什么必须是纯函数？红线有哪些？

**一句话结论**：reducer 要能被重放、被时间旅行、被单测，就必须同输入同输出；任何副作用都会让"回放"和"调试"失真。

**展开要点**：

- 不能改入参：mutate 后引用没变，下游所有引用比较全部失效。
- 不能发请求、写日志、读本地存储——副作用进 thunk 或 listener。
- 不能 dispatch：dispatch 期间嵌套 dispatch 会直接抛错。
- 不能依赖 Date.now、Math.random 或全局可变变量。
- 开发期有不可变检查中间件兜底，但那是防线，不是许可证。

**常见追问**：

- 追问：那请求结果怎么进 store？→ 应对：副作用层拿到结果后 dispatch 普通 action，reducer 只负责合并。
- 追问：随机数、时间戳放哪？→ 应对：在 action creator 或 prepare 里生成，作为 payload 传进来。
- 追问：开发期怎么发现 reducer 里 mutate 了？→ 应对：RTK 的不可变检查中间件追踪引用，报错并给出被改的 key path。

### 三、不可变更新

#### Q6. 为什么 Redux 强制不可变更新？

**一句话结论**：不可变不是函数式洁癖，而是把"变没变"的判断降到 O(1) 引用比较——这是 useSelector、React.memo、Reselect 能工作的共同前提。

**展开要点**：

- 引用比较是整条链路的变更检测方式，比较代价几乎为零。
- 每个快照不可变，才能被保留、回放、时间旅行。
- 每次变更 = 一个 action + 一棵新树，历史天然可审计。
- 结构共享让未变化的子树复用引用，不必整棵深拷贝。
- 反面：直接 mutate 引用没变，是"改了 state 界面不更新"的第一大根因。

**常见追问**：

- 追问：结构共享到底省了什么？→ 应对：未变化的子树直接复用原引用，不必深拷贝，省内存也省比对。
- 追问：不可变的代价是什么？→ 应对：每次分配新对象，代价随状态树大小、变更频率、嵌套深度上涨。
- 追问：拖拽轨迹这类高频数据怎么办？→ 应对：不进 store，用 ref、事件回调或订阅回调处理，别走渲染路径。

#### Q7. Immer 的"可变语法"边界在哪？

**一句话结论**：Immer 用 Proxy 让你在 draft 上像改普通对象一样写，produce 结束时按修改路径生成结构共享的新快照；但"可变"只在函数体内合法。

**展开要点**：

- 只在 produce 或 createSlice 的 reducer 函数体内合法，函数外对象照旧不可变。
- 不能既改 draft 又 return 新对象，混用会抛错，这是最经典的报错。
- 不要把 draft 存进闭包跨异步使用，produce 结束后 draft 会被 revoke。
- 开发期 autoFreeze 冻结快照，后续写入直接抛错，是防错设计不是 bug。
- RTK 打包自己的 Immer 版本，用户不需要单独安装或升级。

**常见追问**：

- 追问：createSlice 里能直接 push 吗？→ 应对：能，操作的是 draft 代理，产出仍是结构共享的新树。
- 追问：老项目为什么到处是展开运算符？→ 应对：legacy redux 没有 Immer，深嵌套只能一层层展开。

### 四、中间件与异步

#### Q8. applyMiddleware 的原理是什么？

**一句话结论**：中间件是对 dispatch 的函数式包装链，每个形如 `({getState, dispatch}) => next => action => ...`，compose 把它们组合成一条洋葱链，reducer 永远在链尾。

**展开要点**：

- 三层柯里化：注入环境 → 注入 next → 处理 action，彼此独立可组合。
- compose 把 [a, b, c] 组合成 a(b(c(store.dispatch)))，请求从外层进。
- middlewareAPI 里的 dispatch 是闭包转发，指向组装后的最终 dispatch。
- next 只走下一层，dispatch 会从链首重放全链，这是源码题的胜负手。
- applyMiddleware 返回 store enhancer，与 DevTools 再用 compose 组合一层。

**常见追问**：

- 追问：中间件顺序有讲究吗？→ 应对：有，埋点/重放放链首，logger、thunk 这类最终放行放链尾。
- 追问：中间件里的 getState 从哪来？→ 应对：applyMiddleware 在组装时注入 middlewareAPI，第一段拿到环境。
- 追问：中间件和 enhancer 什么区别？→ 应对：middleware 管 action 流，enhancer 管 store 的创建。

#### Q9. redux-thunk 到底做了什么？

**一句话结论**：一句话说完——action 是函数就执行它并注入 dispatch 与 getState，否则放行给下一层；它把异步逻辑表达成一个返回函数的 action creator。

**展开要点**：

- 零概念负担，就地 async/await，RTK 默认就内置它。
- configureStore 可以注入 extra（API 客户端等），让 thunk 不直接 import 单例。
- 边界：取消、竞态、编排全靠手写，逻辑分散在各个 thunk 里。
- 适合大多数请求类副作用，编排复杂度上来再考虑 saga 或 listener。
- 函数在进 store 之前就被拦截，落到 store 的永远是 plain object。

**常见追问**：

- 追问：thunk 的第三个参数是什么？→ 应对：configureStore 传入的注入项，便于替换实现、便于测试。
- 追问：为什么不能直接 dispatch 函数？→ 应对：store.dispatch 只收 plain object，函数得先被中间件接走。

#### Q10. thunk、saga、listenerMiddleware 怎么选？

**一句话结论**：thunk 是默认答案；需要声明式编排、可逐值测试的 effect 流才上 saga；RTK 项目优先用内置的 listenerMiddleware 替代 saga 的大部分场景。

**展开要点**：

- saga 用 Generator + 声明式 effects，副作用是"数据"，可逐个断言测试。
- saga 内建 takeLatest、race、task，取消与竞态是它的强项。
- listenerMiddleware 监听 action 或 state 变化后跑 effect，带 take/condition/fork。
- listener 的 effect 在 root reducer 处理完、state 更新之后执行。
- saga 1.6.0 多年无新版，2026 的定位是遗留系统维护。

**常见追问**：

- 追问：saga 的可测试性好在哪？→ 应对：yield 出来的是描述而非执行，断言 value 即可，不用 mock 网络。
- 追问：listener 的四种触发方式？→ 应对：type、actionCreator、matcher、predicate，四选一。

#### Q11. createAsyncThunk 做了什么？竞态怎么治？

**一句话结论**：它把"请求前/中/后"固化成 pending、fulfilled、rejected 三个自动生成的 action，切片用 extraReducers 消费；竞态靠一个 condition 守卫加 abort 就能治。

**展开要点**：

- 三段式 action 配 isPending、isFulfilled、isRejected 等 matcher 直接用。
- condition 在发起前判断，返回 false 则请求根本不发，可做去重与背压。
- thunkAPI.abort() 或组件侧 .abort() 触发 rejected，signal 接 AbortController。
- rejectWithValue 把业务错误放进 payload，和网络错误区分开。
- 通用原则：能交给 RTK Query 的竞态，不要自己手写。

**常见追问**：

- 追问：手写 thunk 怎么防竞态？→ 应对：模块级 latest 标记丢弃过期结果，配 AbortController 取消旧请求。
- 追问：取消和丢弃哪个是最终防线？→ 应对：丢弃，取消不一定能阻止服务端已经处理。

### 五、react-redux 绑定

#### Q12. Provider 往 Context 里放的是什么？

**一句话结论**：放的是 store 实例本身，不是 state——实例在应用生命周期内引用不变，所以 Provider 这层永远不引发重渲染。

**展开要点**：

- 数据更新不走 Context 传播，走 store 订阅，这是理解 react-redux 的钥匙。
- 如果 Context 放 state，就退回"Context 广播"的性能模型。
- useDispatch、useStore 只是把实例从 Context 取出来的便捷 hooks。
- Provider 支持自定义 context，微前端隔离可以一个应用一套 store。
- react-redux 9 要求 React 18+，订阅基于 useSyncExternalStore。

**常见追问**：

- 追问：Context 放 state 为什么会全量重渲染？→ 应对：value 引用一变所有消费者重渲染，没有 selector 粒度。
- 追问：多个 Provider 嵌套会怎样？→ 应对：各自隔离，微前端与测试场景常用。

#### Q13. useSelector 默认怎么比较？为什么会"总是重渲染"？

**一句话结论**：它默认做严格 `===` 引用比较，且每次调用建立独立订阅；selector 每次返回新对象或新数组，引用必然不等，于是每次 store 变化都重渲染。

**展开要点**：

- 时序：dispatch → reducer → 通知 → 重跑 selector → 比较 → 变了才渲染。
- 典型事故：`state => ({a, b})`、`state => state.list.filter(...)`。
- 同一组件多次调用 useSelector 是多次订阅，靠 React 批处理合并渲染。
- 订阅粒度由 selector 决定，这是 Redux 重渲染治理的全部原理。
- 开发期 stabilityCheck 抓不稳定 selector，identityFunctionCheck 抓整树订阅。

**常见追问**：

- 追问：怎么修？→ 应对：收窄到原始值、传 shallowEqual、或用 createSelector 记忆化。
- 追问：和 useSyncExternalStore 什么关系？→ 应对：v8 起内部订阅迁到它，防撕裂由 React 保证。
- 追问：父组件重渲染会带着它一起渲染吗？→ 应对：会，订阅不阻止父级渲染传递，子组件要自己包 React.memo。

#### Q14. connect 和 hooks 现在还怎么选？

**一句话结论**：新代码一律 hooks；高频重渲染的大组件、class 迁移的存量树、需要合并比较多字段的场景，connect 的浅比较模型反而更省事。

**展开要点**：

- 比较算法：connect 的 mapState 结果默认浅比较，useSelector 默认严格 `===`。
- 订阅次数：connect 每组件一次订阅、一次算完；hooks 每次调用独立订阅。
- 父组件渲染：connect 内部 SCU 能拦截；hooks 不拦截，要自己包 React.memo。
- 形态：HOC 注入 props，Hook 在函数内自行取值。
- 官方现代默认是 hooks，connect 主要承担存量兼容。

**常见追问**：

- 追问：两个默认值为什么不一样？→ 应对：connect 时代 mapState 常返回合并对象；hooks 选了更严格、更可预测的默认。
- 追问：hooks 组件为什么会被父级渲染波及？→ 应对：订阅只保证 store 变化时精准触发，不阻止父级渲染传递。

### 六、RTK 工程化

#### Q15. createSlice 生成了什么？reducers 和 extraReducers 差别？

**一句话结论**：createSlice 用一处定义同时生成 reducer、action creators 与 action types，函数名就是 type（`counter/incremented`）；reducers 管自己的动作，extraReducers 只响应外部动作。

**展开要点**：

- reducers 里每个函数自动生成同名 action creator 与带前缀的 type。
- extraReducers 不生成 action，纯响应，如 createAsyncThunk 的三段式。
- 用 builder 回调写法，RTK 2.0 起对象语法已移除。
- prepare 回调把调用参数加工成 payload，是收敛格式化逻辑的正规位置。
- slice 还支持 selectors 字段集中定义切片选择器，内部用 Reselect。

**常见追问**：

- 追问：name 字段干什么用？→ 应对：生成 type 前缀，DevTools 按前缀分组，避免多切片撞名。
- 追问：为什么新代码必须用 RTK？→ 应对：官方明确，新的 Redux 代码不应再直接用 legacy 核心包。

#### Q16. configureStore 默认做了什么？

**一句话结论**：一行完成合并 reducer、接 thunk、连 DevTools、装开发期检查；生产环境只有 thunk，开发环境额外插入三个检查中间件。

**展开要点**：

- 三个 dev 检查：action creator 误用、state 不可变、非序列化值。
- 还默认启用 autoBatchEnhancer，合并低优先级 action 的订阅通知。
- DevTools 默认连上，trace: true 能在面板里看到 dispatch 调用栈。
- 自定义中间件必须用回调形式，2.0 起强制，防止覆盖默认检查。
- 检查只在 dev 跑，因为深比较与非序列化检查有运行时开销。

**常见追问**：

- 追问：自定义中间件怎么写？→ 应对：`(getDefault) => getDefault().concat(myMw)` 或 `.prepend(...)`。
- 追问：RTK 会让生产变慢吗？→ 应对：不会，重检查都在 dev，生产只剩 thunk。

### 七、数据层、性能与选型

#### Q17. RTK Query 解决什么问题？tag 失效怎么工作？

**一句话结论**：它接管 server state 的缓存语义——去重、失效、重取、竞态、回收；query 用 providesTags 贴标签，mutation 用 invalidatesTags 声明作废，完成后命中条目自动刷新。

**展开要点**：

- 缓存条目按 queryCacheKey（endpoint 加参数序列化）组织，订阅归零后回收。
- 每个查询自带 isLoading、isFetching、isError 状态机，不用手写布尔。
- 命中条目仍有活跃订阅就自动 refetch，没有订阅则直接移除。
- 列表用 LIST id 模式：增删只失效 LIST，避免"一次编辑引发一百个请求"。
- 乐观更新在 onQueryStarted 里 updateQueryData 打补丁，失败执行 undo patch。

**常见追问**：

- 追问：为什么不把请求写成 thunk 塞进 store？→ 应对：那只是存了快照，缓存语义那七件事还得自己写。
- 追问：和 TanStack Query 怎么选？→ 应对：已深度用 Redux 选 RTK Query，否则后者是生态默认。
- 追问：isLoading 和 isFetching 怎么区分？→ 应对：前者是首次无缓存，后者包含后台刷新与重取。

#### Q18. useSelector 导致的重渲染怎么优化？

**一句话结论**：三板斧按成本从低到高——收窄到原始值、传 shallowEqual 浅比较、用 Reselect 记忆化；先定位是哪个 selector 返回了新引用。

**展开要点**：

- 收窄：`useSelector(s => s.user.name)` 返回字符串，比较成本为零。
- 浅比较：需要一次取多个字段时，把 shallowEqual 作为第二个参数。
- 记忆化：派生计算用 createSelector，输入引用稳定是前提。
- 输入选择器自己返回新对象，就会每次缓存 miss、组合函数每次重跑。
- Reselect 5 默认换成 weakMapMemoize，旧的 defaultMemoize 改名 lruMemoize。

**常见追问**：

- 追问：怎么定位是哪个 selector？→ 应对：Profiler 找组件，DevTools 看 action diff，再看 selector 是否返回新引用。
- 追问：Reselect 缓存几层？→ 应对：默认单层；多组输入切换用 weakMapMemoize 或 lruMemoize(maxSize)。

#### Q19. Redux 和 Context、Zustand 怎么选？

**一句话结论**：选型第一刀是状态规模与团队规范需求，不是性能——三者的订阅模型都能做到字段级；Context 是广播，Zustand 赢在体量，Redux 赢在规范与审计。

**展开要点**：

- Context 是传值机制不是订阅机制，value 一变所有消费者全量重渲染。
- Context 适合主题、locale、当前用户这类低频全局值。
- Zustand 约 1KB，hook 即 store，但不带 action 日志与时间旅行。
- Redux 的护城河是 action 时间线、DevTools、强约定，适合多人协作。
- 凡是说"Redux 更快"或"Zustand 更快"的选型理由，都不成立。

**常见追问**：

- 追问：Redux 比 Zustand 重多少？→ 应对：全家桶 15KB 级对约 1KB，但真正差距在心智与规范成本。
- 追问：Context 加 useReducer 能替代 Redux 吗？→ 应对：能搭出"本地 Redux"，但 Context 是广播，性能模型不同且有上限。
- 追问：那为什么说性能不是选型理由？→ 应对：三者的订阅粒度都能做到字段级，差距在规范成本与审计能力。

#### Q20. 什么时候不该用 Redux？

**一句话结论**：状态大多来自服务端、跨组件共享的客户端状态少、团队小——这三条命中任何一条，Redux 都不是默认答案。

**展开要点**：

- server state 占大头时，手写 thunk 管缓存等于重造轮子。
- 全局客户端状态只有用户信息、主题这类低频值，Context 就够。
- 表单、弹窗这类局部状态被塞进 store，是把状态放错了地方。
- 团队没有维护 action/reducer 纪律的人力，规范优势兑现不了。
- 2026 默认组合：TanStack Query 管服务端，Zustand 或 Context 管客户端。

**常见追问**：

- 追问：什么信号出现时该上 Redux？→ 应对：大量跨模块复杂状态、变更要审计、多人协作要强约定、已有投资。
- 追问：存量项目要重写吗？→ 应对：不要，渐进迁移——先把 createStore 换成 configureStore。

## 经典对比与选型

### Redux Toolkit vs Context（+useReducer）

| 维度 | Redux Toolkit | Context + useReducer | 怎么选 |
| --- | --- | --- | --- |
| 体量 | 约 15KB 级全家桶 | 内置，零依赖 | 包体敏感选右，否则看其他维度 |
| 心智 | action → reducer + 中间件 | 广播传值，概念最少 | 团队要强约定选左 |
| 更新粒度 | selector + Reselect 字段级 | 整个 value 全量重渲染 | 高频共享状态一定选左 |
| 审计能力 | action 日志、时间旅行、DevTools | 无 | 需要复现线上 bug 选左 |
| 适用 | 大团队复杂变更流 | 主题、locale、当前用户 | 低频少量全局值选右 |

**结论**：能用 Context 说清的场景不要上 Redux；一旦需要"谁改的、什么时候改的、能不能回放"，Context 就直接出局。

### Redux Toolkit vs Zustand

| 维度 | Redux Toolkit | Zustand | 怎么选 |
| --- | --- | --- | --- |
| 体量 | 约 15KB 级 | 约 1KB | 中小项目选右 |
| 形态 | store + action + reducer | hook 即 store | 快速迭代选右 |
| 规范与审计 | 最强，约定密集 | 弱，容易写散 | 多人协作、要审计选左 |
| 副作用 | 中间件链、thunk/listener | 少量中间件 | 复杂异步编排选左 |
| 迁移成本 | 存量生态厚 | 增量引入几乎零成本 | 已有 Redux 投资留左 |

**结论**：新项目默认 Zustand 更划算；出现"大团队、强规范、重审计、已有 Redux 投资"四个信号中的两个以上，才上 RTK。

### redux-thunk vs redux-saga

| 维度 | redux-thunk | redux-saga | 怎么选 |
| --- | --- | --- | --- |
| 形态 | 返回函数的 action creator | Generator + 声明式 effects | 简单请求选左 |
| 可测试性 | 要 mock dispatch 与网络 | yield 出描述，逐值断言 | 复杂编排选右 |
| 竞态与取消 | 手写守卫与 AbortController | 内建 takeLatest、race | 竞态密集选右 |
| 触发方式 | 被 dispatch 时直接执行 | takeEvery/takeLatest/debounce | 事件流建模选右 |
| 2026 定位 | RTK 默认内置 | 1.6.0 后遗留维护 | 新项目几乎都选左 |

**结论**：thunk 覆盖 80% 的请求场景；真要上 saga，先确认团队愿意维护那套 DSL，否则用 listenerMiddleware 更划算。

## 场景题速答

场景题的标准答法是先分层——server state、全局客户端状态、局部状态——再为每层选工具，而不是一上来就说"放 Redux"。

### 场景 1：列表页有筛选、分页、排序，状态怎么设计？

- 筛选、分页、排序放 URL，不放 store——刷新与分享语义天然成立。
- 列表数据用 RTK Query，endpoint 加参数做缓存 key，参数变 key 就变。
- 实体用 createEntityAdapter 规范化为 `{ ids, entities }`，按 id 定点更新。
- 已选行、统计这类派生值放模块级 createSelector，输入收窄到最小切片。
- 提交动作走 mutation，成功后失效 LIST tag，让列表自动重取。

### 场景 2：任意 action 都让某个组件重渲染，怎么排查？

- 先用 Profiler 锁定"谁在渲染"，确认是订阅触发还是父级渲染波及。
- 用 DevTools 的 action diff 确认相关数据到底变没变。
- 看该组件订阅的 selector 是否返回新对象、新数组或新函数。
- 是就三选一：收窄到原始值、传 shallowEqual、包 createSelector。
- 还渲染就查父组件是否没包 React.memo，与订阅无关。

### 场景 3：搜索框连续输入，请求乱序返回怎么办？

- 首选 RTK Query：同 endpoint 加参数由库管理缓存与取消，不用手写。
- 手写 thunk 就在发起前用 condition 判断，返回 false 就不发请求。
- 请求带 AbortController，新请求发起时取消旧的，signal 传给 fetch。
- 再用模块级 latest 标记丢弃过期结果——丢弃才是最终防线。
- 别只靠防抖：防抖减少请求数，不解决乱序返回。

### 场景 4：存量 legacy 项目怎么迁到 RTK？

- 第一步把 createStore 换成 configureStore，reducer 原样传入，立刻有 dev 检查。
- 用 legacy_createStore 别名先消弃用告警，再逐个文件替换。
- thunk 不用动，RTK 默认内置；middleware 配置改成回调形式。
- 逐个 reducer 迁 createSlice，删掉 action type 常量与 creator，extraReducers 统一 builder。
- 收尾删掉 redux 核心包的直接依赖，收敛 RootState 与类型化 hooks。

### 场景 5：服务端渲染时 store 怎么建？

- store 不能是模块级单例，否则 A 用户的登录态会跨请求泄漏给 B 用户。
- 用 makeStore 工厂，每个请求创建一个全新实例，服务端 dispatch 完再交给客户端。
- 把 state 快照随 HTML 传给客户端，客户端用同一快照重建，避免二次请求。
- 客户端边界内再包 Provider；RSC 文件里调用 react-redux API 会直接 throw。

### 场景 6：拖拽、行情这类高频数据要不要进 store？

- 不要，每帧一次 dispatch 加全局通知，会把整棵订阅树拖垮。
- 中间值用 ref 存，事件回调里直接改，完全不进渲染路径。
- 确实要上屏就用局部 state 或直接写 DOM，让数据路径与渲染路径分离。
- 只有"需要审计的最终结果"——比如拖拽结束后的顺序——才 dispatch 进 store。

## 易错点

- **"Redux 是 React 的官方状态库"** → 正确口径：redux 核心包零 React 依赖，react-redux 才是绑定层，三原则也不依赖 React。
- **"useSelector 默认浅比较"** → 正确口径：默认严格 `===`，浅比较要显式传 shallowEqual；默认浅比较的是 connect 的 mapState。
- **"dispatch 之后组件会立刻重渲染"** → 正确口径：通知同步执行，渲染是另一段，React 批处理会把多次通知合并成一次渲染。
- **"在 reducer 里发请求更内聚"** → 正确口径：破坏纯函数，重放与时间旅行全出错，副作用要进 thunk、listener 或 RTK Query。
- **"Immer 让 reducer 可以随便 mutate"** → 正确口径：只在 produce 或 createSlice 的函数体内合法，不能既改 draft 又 return，autoFreeze 是防错设计。

## 文末速记

1. 三原则 = 单一 store + state 只读 + 纯函数 reducer，RTK 时代一条没改。
2. dispatch 三步全同步：校验 → reducer → 通知 → 返回 action。
3. 不可变 = O(1) 引用比较，是 useSelector、memo、Reselect 的共同地基。
4. Immer 只在 draft 内可变，不能既改又 return，autoFreeze 是防错不是 bug。
5. applyMiddleware = 三层柯里化 + compose，next 走下一层、dispatch 重放全链。
6. thunk 是默认，saga 是遗留，listenerMiddleware 是官方轻量替代。
7. Provider 只存 store 实例，数据更新走订阅不走 Context 广播。
8. useSelector 默认严格 `===`，新对象必重渲染，三招：收窄、浅比较、Reselect。
9. configureStore 生产只有 thunk，dev 多三个检查，自定义中间件必须回调。
10. 选型看规模与规范：要审计才上 RTK，server state 交给 RTK Query。

> 本文是 80% 场景速记版，完整深挖版见 [Redux 常见面试题总结](summary.md)。
