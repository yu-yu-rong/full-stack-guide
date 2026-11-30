# Redux Toolkit 2.x 工程化详解：createSlice、createAsyncThunk 与 configureStore

> 一句话概括：RTK 2.x 把「写 Redux」从手写样板变成了工程化拼装——本文深拆 createSlice 的 action 自动生成与懒注入、createAsyncThunk 的三段式状态机与取消语义、configureStore 的默认中间件与标准 store 组织，并给出 TypeScript 集成与 1.x→2.x 升级的完整账本。

预计阅读时间：大约 90 分钟

所属主题：[Redux 常见面试题总结](summary.md)

本文以 **@reduxjs/toolkit 2.16.0**（2026-11 npm latest 实测）为基线：内部捆绑 redux core **5.0.1**、Immer **11.2.14**（`immer` 11.x 主线），绑定层 react-redux **9.3.1**，React 按 React 主题统一基线 **19.3**。RTK 1.x → 2.x 的破坏性变更在 1.4 节单独成表；行为随版本变化处均就地注明。[React 状态管理专题](../react/state-management.md)的 4.4 已对 RTK 2.x 与 RTK Query 做过一节简介，本文不重复结论，只在交叉处链接。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.2、4.1~4.2、5.2、7 | 四件套分工、createSlice 基本用法、thunk 三段式、store 模板 |
| 中级（1~3 年） | 全部，重点 2.3~2.5、3.1~3.3、4.3~4.5、6 | prepare 回调、creator 回调语法、condition 防重复、取消语义、类型推导 |
| 高级（3 年+） | 1.4、2.6、3.4、4.4~4.5、5.1、7 | 懒注入、1.x→2.x 升级账本、dev 检查中间件、rejected 判别、默认中间件定制 |
| 选型/架构 | 1.1~1.4、5、6、8 | 官方立场、升级成本评估、thunk vs RTK Query 边界、store 组织规范 |

目录：

1. 为什么「今天写 Redux 就是写 RTK」
2. createSlice 深拆：从样板消除到懒注入
3. RTK 与 Immer 的集成边界
4. createAsyncThunk 深拆：三段式状态机与取消语义
5. configureStore：默认中间件与标准 store 组织
6. TypeScript 集成
7. 高频追问集
8. 参考资料
9. 附：一页速记

---

## 1. 为什么「今天写 Redux 就是写 RTK」

### 1.1 官方立场：RTK 是官方推荐写法，legacy 核心包被视为过时

**结论**：官方文档 redux.js.org「Why Redux Toolkit is How To Use Redux Today」的原话是——*「Redux Toolkit is our official recommended approach for writing Redux logic」*、*「If you are writing any Redux logic today, you should be using Redux Toolkit to write that code!」*，并对 legacy 包给出明确处置：*「The `redux` core package still works, but today we consider it to be obsolete. All of its APIs are also re-exported from `@reduxjs/toolkit`」*。

**机制**：这意味着面试与工程实践的两个口径要换过来：

- 「写 Redux」= 写 `@reduxjs/toolkit`，不再手写 `ACTION_TYPES` 常量、不再直接 `createStore`；需要 `dispatch`/`combineReducers` 等底层 API 时从 RTK 的 re-export 拿（`import { combineReducers, bindActionCreators } from '@reduxjs/toolkit'`），不单独安装 `redux`。
- redux core 5.0（2023-12-04 与 RTK 2.0 同日发布）并不是「死了」：它转为 TypeScript 重写、`dispatch` 强制 `action.type` 必须是字符串、`UnknownAction` 取代 `AnyAction` 成为默认 action 类型——但这些属于「基础设施升级」，业务代码的入口已经整体上移到 RTK。

**边界与代价**：官方立场不等于「RTK 是每个新项目的默认选型」——状态管理选型分层（URL / 局部 / 全局 client / server state）见 [React 状态管理专题](../react/state-management.md)第 7 章；本篇回答的是「已经决定用 Redux 之后，该怎么把它写对」。Redux 生态与历史包袱的完整演进脉络见 [生态演进与选型专题](ecosystem-evolution-and-selection.md)。

### 1.2 样板治理的四个工具与分工

**结论**：RTK 的样板治理不是一把锤子，而是四个各管一段的工具——store 组装、同步变更、异步流程、服务端缓存。面试答「RTK 都解决了什么」时按这四段回答即可：

| 工具 | 治理的样板 | 替代了什么 | 深入章节 |
| --- | --- | --- | --- |
| `configureStore` | combineReducers 组装、devtools 挂载、中间件顺序、dev 检查 | 手写 `createStore` + `applyMiddleware` + `compose` 三行咒语 | 第 5 章 |
| `createSlice` | action type 常量、action creator、switch/case reducer、TS 类型 | 手写 constants + createAction + reducer 三件套 | 第 2 章 |
| `createAsyncThunk` | 「请求前 dispatch pending、成功 fulfilled、失败 rejected」的手写模式 | 手写三段式 thunk（闭包管 loading/requestId 极易出错） | 第 4 章 |
| RTK Query（`@reduxjs/toolkit/query` 入口） | server state 的缓存、去重、失效、轮询 | 手写「把接口数据塞 store + 自己管缓存」的整套轮子 | [RTK Query 与 server state 专题](rtk-query-and-server-state.md) |

另有 `createListenerMiddleware`（响应式副作用，替代 saga/observable 的主流场景，机制见 [中间件与副作用专题](middleware-and-side-effects.md)）与 `createEntityAdapter`（normalized state 的 CRUD reducer/selectors 预制件，见 [性能与规范化专题](performance-and-normalization.md)）。官方文档的措辞是这些 API「completely optional」、可按需取用，但「highly recommended」。

### 1.3 legacy 手写 Redux vs RTK：同功能代码对比

**结论**：同一个「todo 增加 + 异步拉取」功能，legacy 与 RTK 的差距不在风格，而在**必须手写的错误防线数量**——action type 拼写、不可变更新、序列化约束、devtools 接线，RTK 全部内建。

```ts
// ❌ legacy：手写 redux（@reduxjs/toolkit 之前的标准姿势）
import { createStore, applyMiddleware, compose } from 'redux';
import thunk from 'redux-thunk';

// 1) action type 常量：全靠字符串拼写一致
const ADD_TODO = 'todos/addTodo';
const FETCH_TODOS_PENDING = 'todos/fetchTodos/pending';
const FETCH_TODOS_FULFILLED = 'todos/fetchTodos/fulfilled';
const FETCH_TODOS_REJECTED = 'todos/fetchTodos/rejected';

// 2) action creator：每个 type 配一个函数
const addTodo = (text) => ({ type: ADD_TODO, payload: text });
const fetchTodosPending = () => ({ type: FETCH_TODOS_PENDING });

// 3) reducer：switch/case + 手写不可变更新
function todosReducer(state = { items: [], loading: false }, action) {
  switch (action.type) {
    case ADD_TODO:
      return { ...state, items: [...state.items, action.payload] }; // 深一层就得 ...state.a.b
    case FETCH_TODOS_PENDING:
      return { ...state, loading: true };
    case 'todos/fetchTodos/fulfilled': // 拼错 type：静默失效，无任何提示
      return { ...state, loading: false, items: action.payload };
    default:
      return state;
  }
}

// 4) 异步 thunk：三段式 dispatch 手写，requestId/竞态/取消全靠自觉
function fetchTodos() {
  return (dispatch, getState) => {
    dispatch(fetchTodosPending());
    return api.getTodos().then(
      (data) => dispatch({ type: FETCH_TODOS_FULFILLED, payload: data }),
      (err) => dispatch({ type: FETCH_TODOS_REJECTED, error: err.message }),
    );
  };
}

// 5) store 组装：devtools 接线 + 中间件顺序，每项目复制一遍
const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;
export const store = createStore(todosReducer, composeEnhancers(applyMiddleware(thunk)));
```

```ts
// ✅ RTK 2.x：同一功能
import { configureStore, createSlice, createAsyncThunk } from '@reduxjs/toolkit';

const todosSlice = createSlice({
  name: 'todos',
  initialState: { items: [], loading: false },
  reducers: {
    addTodo: (state, action) => { state.items.push(action.payload); }, // Immer：可写可变语法
  },
  // 三段式 action 自动生成，只需声明响应逻辑
  extraReducers: (builder) => {
    builder
      .addCase(fetchTodos.pending, (state) => { state.loading = true; })
      .addCase(fetchTodos.fulfilled, (state, action) => { state.loading = false; state.items = action.payload; })
      .addCase(fetchTodos.rejected, (state) => { state.loading = false; });
  },
});

const fetchTodos = createAsyncThunk('todos/fetchTodos', async () => (await api.getTodos()).data);

export const store = configureStore({ reducer: { todos: todosSlice.reducer } }); // thunk/devtools/dev 检查全内建
export const { addTodo } = todosSlice.actions;
```

样板差距之外，RTK 还补上了 legacy 写法里「出事才想起」的防线（详见 3.4 与 5.1）：dispatch 忘调用 creator 的告警、reducer 意外 mutation 的报错、不可序列化值的告警、以及 `action.type` 拼错时 `builder.addCase(fetchTodos.fulfilled, ...)` 直接传 action creator 引用而不存在拼字符串的可能。

| 维度 | legacy 手写 | RTK 2.x |
| --- | --- | --- |
| action type 管理 | 手写常量，拼错静默失效 | `${name}/${reducerName}` 自动生成，addCase 传 creator 引用 |
| 不可变更新 | 手写展开，深层嵌套可读性崩坏 | Immer 可变语法产出不可变快照 |
| 异步流程 | 手写三段式 dispatch，竞态/取消自负责 | createAsyncThunk 状态机内建（4.4） |
| devtools | 每项目手写 compose 接线 | `configureStore` 默认开启 |
| 运行时防线 | 无 | dev 检查三件套（3.4） |
| TS 类型 | 全手写泛型 | 从 initialState/reducers 自动推断（第 6 章） |

### 1.4 RTK 1.x → 2.x 差异总表

**结论**：2.0 的破坏性变更绝大多数是「打包形态与类型系统」层面，官方原话是「most of the 'breaking' changes should not have an actual effect on end users」；真正需要改业务代码的集中在三处：`extraReducers` 对象语法移除、`middleware`/`enhancers` 必须回调、`Middleware` 类型收紧。来源：redux.js.org 迁移指南《Migrating to RTK 2.0》。

| 领域 | RTK 1.x | RTK 2.x（2023-12-04 发布） | 影响 |
| --- | --- | --- | --- |
| `extraReducers` / `createReducer` | 对象语法可用（1.9 已弃用） | **对象语法移除**，仅 builder 回调 | 需迁移；官方提供 codemod：`npx @reduxjs/rtk-codemods createSliceBuilder ./src` |
| `configureStore.middleware` | 可传数组 | **必须回调** `(getDefaultMiddleware) => ...`（传数组会绕过默认中间件） | 直接传数组的写法要改；TS 下自定义数组必须用 `Tuple` |
| `configureStore.enhancers` | 可传数组 | 必须回调，经 `getDefaultEnhancers` 定制 | 同上 |
| 独立 `getDefaultMiddleware` 导出 | 存在（1.6.1 起弃用） | **移除** | 改用 `middleware` 回调 |
| `getType` 导出 | 存在 | **移除**，改用 `actionCreator.type` | 极少受影响 |
| dev 默认中间件 | immutableCheck + serializableCheck | 新增 `actionCreatorCheck`（dispatch 了未调用的 action creator 时告警；对照 1.9.5 源码无此项） | 纯增量，0 迁移成本 |
| store enhancer | 无 | `autoBatchEnhancer` 默认加入（1.9 引入该 enhancer，2.0 起默认挂载） | 低优先级 action 批量通知，性能为正收益 |
| action creator 的 `toString()` | 返回 action type，模板字符串 `` `${action}` `` 可用 | **兼容保留**（官方建议改用静态属性 `.type` / `.match`） | 不是 breaking change，是「建议升级」 |
| 打包形态 | CJS 为主 | `exports` 字段 + ESM-first、产物不再转译（ES2020）、UMD 移除 | 新打包器受益；极老环境需留意 |
| TypeScript 下限 | — | 发布时 TS 4.7；现行文档口径 RTK 2.x → **TS 5.4+** | 升级 TS |
| 捆绑的 redux | 4.x | **5.0**：`dispatch` 强制 `action.type` 为字符串；`UnknownAction` 取代 `AnyAction`；`Middleware` 类型的 `action`/`next` 收紧为 `unknown` | 自定义中间件类型不兼容时，先查它读的是哪个 redux 版本的类型 |
| Reselect（re-export） | 4.x | **5.0**：`createSelector` 默认记忆器改为 `weakMapMemoize`，`defaultMemoize` 更名 `lruMemoize`，新增 dev 检查 | selector 语义不变，缓存行为更宽容 |
| react-redux（配套） | 8.x | **9.0**：要求 React 18+ | 与 React 19.3 基线兼容 |
| redux-thunk（捆绑） | 2.x | **3.0**：仅命名导出（RTK 用户无感） | 仅裸用 redux-thunk 的项目受影响 |
| RTK Query | 失效即时生效 | `invalidationBehavior` 默认 `'delayed'`（合并短窗内的多次失效） | 行为差异，可用 `'immediately'` 还原 |

**版本差异注**：本节口径对应 RTK 2.0.0 发布说明与迁移指南；2.x 后续 minor（当前 2.16.0）未再引入同类破坏性变更，细节增量以 [RTK Query 专题](rtk-query-and-server-state.md)与官方 changelog 为准。

---

## 2. createSlice 深拆：从样板消除到懒注入

### 2.1 自动生成：`${name}/${reducerName}` 与返回值全家桶

**结论**：`createSlice` 一次调用产出「slice 对象」——`reducer` + `actions` + `caseReducers` + `name` + `getInitialState` + `selectors` 等，每个 reducer key 自动生成 type 为 **`${name}/${reducerName}`** 的 action type 与配套 action creator。

**机制**（源码锚点 `@reduxjs/toolkit/src/createSlice.ts#createSlice`）：内部把每个 reducer 包成 `createAction`（「mini createAction」）再用 `createReducer`（builder + Immer）组装成 case reducer 表。两个值得记住的行为：

- **action creator 带 `toString()` 重写**（返回 action type），这是 1.x 时代「对象式 extraReducers 直接以 creator 做 key」的基础；2.x 中该兼容行为保留，但官方建议用静态属性 `.type`（取 type 字符串）与 `.match(action)`（类型守卫）替代模板字符串用法。
- **`reducers` 与 `extraReducers` 生成相同 type 时，`reducers` 的函数获胜**（官方文档明确），排障时按此优先级找 handler。

```ts
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0, lastAction: '' },
  reducers: {
    // type: 'counter/incremented'，creator: counterSlice.actions.incremented
    incremented: (state) => { state.value += 1; },
    setValue: (state, action) => { state.value = action.payload; }, // payload 类型自动推断
  },
});

counterSlice.actions.incremented.type;   // 'counter/incremented'
counterSlice.actions.incremented({});    // { type: 'counter/incremented', payload: undefined }
counterSlice.actions.setValue(3);        // { type: 'counter/setValue', payload: 3 }
counterSlice.caseReducers.setValue({ value: 0, lastAction: '' }, counterSlice.actions.setValue(3));
// caseReducers 可直接调用：单测里不经过 dispatch/store 验证 reducer 逻辑
```

**实践/追问**：`actions` 里的 creator 就是普通函数，可 `export const { incremented } = counterSlice.actions` 按需拆出；`caseReducers` 与 `getInitialState()` 让「reducer 纯函数单测」无需 mock store。

### 2.2 extraReducers：对象语法的死亡与 builder 三件套

**结论**：`extraReducers` 用于「响应本 slice 之外定义的 action」（典型：别的 slice 的 action、createAsyncThunk 的三段式）。1.x 的对象语法 `[fetchTodos.fulfilled]: (state, action) => {}` 在 **1.9 弃用、2.0 移除**，只剩 builder 回调：`addCase`（精确 type）→ `addMatcher`（模式匹配）→ `addDefaultCase`（兜底），**调用顺序必须是 addCase 在前**——builder 按声明顺序匹配，先命中先用。

**机制**：builder 的核心优势是 TS 推断——`addCase` 接收 action creator 引用，handler 的 `action` 参数类型随之精确推断；`addMatcher` 接收类型守卫（如 `isRejected` / `isRejectedWithValue` / `isAnyOf(...)`），matcher 函数本身充当类型收窄器。官方文档的原话：builder 形式「conceptually similar to a switch statement, but with better TS support as it can infer the action type from the provided action creator」。

```ts
import { isAnyOf } from '@reduxjs/toolkit';

extraReducers: (builder) => {
  builder
    .addCase(fetchTodos.fulfilled, (state, action) => { state.items = action.payload; }) // action: PayloadAction<Todo[]>
    .addMatcher(
      isAnyOf(fetchTodos.pending, fetchTodos.rejected),
      (state) => { state.loading = false; }, // action 类型由 matcher 守卫收窄
    )
    .addDefaultCase((state, action) => { state.lastAction = action.type; });
},
```

**边界/代价**：对象语法被移除的理由不只是 TS——对象 key 依赖 `toString()` 隐式转换，且无法表达 matcher 与 default case。存量项目升级用 codemod 一键转换（1.4 表），不要手改。

### 2.3 prepare 回调：自定义 payload / meta / error

**结论**：当「dispatch 前需要对入参加工」（生成 id、时间戳、参数归一化、附加审计信息）时，把 reducer 定义成 `{ reducer, prepare }`——prepare 在 **action 创建时**（dispatch 之前）执行，返回 `{ payload }` 或 `{ payload, meta, error }`；case reducer 的 `action` 类型（payload 与 meta）由 prepare 的返回值自动推断。

```ts
const todosSlice = createSlice({
  name: 'todos',
  initialState: [] as Todo[],
  reducers: {
    addTodo: {
      reducer: (state, action: PayloadAction<Todo, string, { createdAt: number }>) => {
        state.push(action.payload); // action.meta.createdAt 可用
      },
      prepare: (text: string) => ({
        payload: { id: nanoid(), text, done: false } as Todo,
        meta: { createdAt: Date.now() },
      }),
    },
  },
});

// dispatch(addTodo('写周报')) →
// { type: 'todos/addTodo', payload: { id, text, done }, meta: { createdAt } }
```

**机制与边界**：

- `prepare` **不是** reducer 的一部分——它运行在「action 创建时」，可含副作用级逻辑（取时间、生成随机 id），reducer 仍必须保持纯函数。
- `meta` 是「业务附加信息」的正道；`error` 字段语义上是「action 本身在创建/处理环节出错」（惯例上带 `error` 的 action 不应再正常变更业务 state），不要拿它传业务数据。
- reducer 签名随之从 `(state)` 变为 `(state, action)`，payload 类型来自 prepare 返回——这就是「reducer 签名随之变化」的类型含义。

**实践/追问**：不需要加工 payload 时不要写 prepare——它是多一层抽象；最常见的合理场景正是「id/时间戳在 dispatch 时生成，而不是在组件里生成后再传进来」。RTK 2.0 的 creator 回调语法提供了类型更简的等价形式 `create.preparedReducer(prepare, reducer)`（2.4），action 类型同样从 prepare 返回推断。

### 2.4 reducers creator 回调与 slice 内建 thunk（2.0 新增，可选语法）

**结论**：RTK 2.0 给 `createSlice.reducers` 增加了可选的「creator 回调」语法——`reducers: (create) => ({ ... })`，提供 `create.reducer`、`create.preparedReducer`、`create.asyncThunk` 三个构造器；其中 `create.asyncThunk` 可以把异步 thunk 定义进 slice，但**必须先用 `buildCreateSlice` 自制一个支持异步的 createSlice**，否则运行时直接抛错。

```ts
import { buildCreateSlice, asyncThunkCreator } from '@reduxjs/toolkit';

export const createAppSlice = buildCreateSlice({
  creators: { asyncThunk: asyncThunkCreator }, // 官方文档：为避免 createSlice 默认拉入 createAsyncThunk 的体积，需显式装配
});

const todoSlice = createAppSlice({
  name: 'todo',
  initialState: { todo: null as Todo | null, loading: false },
  reducers: (create) => ({
    addTodo: create.reducer<Todo>((state, action) => { /* ... */ }),
    clear: create.reducer(() => ({ todo: null, loading: false })),
    fetchTodo: create.asyncThunk<Todo, string>(
      async (id, thunkApi) => (await api.getTodo(id)).data,
      {
        pending: (state) => { state.loading = true; },
        fulfilled: (state, action) => { state.todo = action.payload; state.loading = false; },
        rejected: (state) => { state.loading = false; },
        settled: (state) => { /* 相当于 finally */ },
        options: { /* 同 createAsyncThunk 第三参，如 condition */ },
      },
    ),
  }),
});
// slice.caseReducers.fetchTodo.fulfilled 可直接访问三段式 case reducer
```

**机制与边界**：

- `create.asyncThunk.withTypes<{ rejectValue: ... }>()` 可预置 thunkAPI 类型；但官方明确 **`state`/`dispatch` 不能放进这里的 ThunkApiConfig**（与 store 类型互相引用会造成循环类型），需在函数体内 `thunkApi.getState() as RootState` 手工断言。
- 定位：这是「slice 即一切」流派的官方支持（thunk 与其 reducer 邻居同文件），**主流推荐写法仍是顶层 `createAsyncThunk` + `extraReducers`**——官方文档称回调语法「entirely optional (the object syntax is still standard)」。

### 2.5 slice.selectors：选择器与 slice 同居（2.0）

**结论**：2.0 起 `createSlice` 接受 `selectors` 选项，产出 `slice.selectors`（假设 slice 挂在 `rootState[slice.reducerPath]` 下的全局选择器）、`slice.getSelectors(selectState?)`（从任意根状态取切片）与 `slice.selectSlice`；每个包装后选择器保留 `.unwrapped` 原始引用（可访问 Reselect 的 `recomputations` 等调试信息）。

```ts
const todosSlice = createSlice({
  name: 'todos',
  initialState,
  reducers: { /* ... */ },
  selectors: {
    selectOpenCount: createSelector(
      (sliceState: TodosState) => sliceState.items,
      (items) => items.filter((t) => !t.done).length, // slice.selectors.selectOpenCount(rootState)
    ),
  },
});
```

**边界**：`selectors` 默认按 `reducerPath` 在根状态取值，slice 被组合进更深层级时用 `getSelectors((root) => root.a.b.todos)` 显式指定路径；选择器的记忆化与重渲染治理见 [性能与规范化专题](performance-and-normalization.md)。

### 2.6 combineSlices 与懒注入：代码分割的官方解法（2.0）

**结论**：RTK 2.0 的 `combineSlices` 取代了社区多年手写的 reducer injection 模式：它把若干 slice 组合成一棵「可注入 reducer」，暴露 **`.inject(slice, config?)`** 在运行时把后加载的 slice 挂进 reducer map，配合 `import()` 代码分割实现「用到哪块功能，哪块的 reducer 才进 store」。

```ts
// slices/index.ts —— 静态部分 + 类型声明
import { combineSlices, createSlice, type WithSlice } from '@reduxjs/toolkit';
import { staticSlice } from './static';

export interface LazyLoadedSlices {}
export const rootReducer = combineSlices(staticSlice).withLazyLoadedSlices<LazyLoadedSlices>();
// RootState 从 rootReducer 推导，LazyLoadedSlices 的键全部可选（未注入时 state 中不存在）

// slices/admin.ts —— 懒加载模块
const adminSlice = createSlice({ name: 'admin', initialState: { users: [] }, reducers: { /* ... */ } });
declare module './index' {
  export interface LazyLoadedSlices extends WithSlice<typeof adminSlice> {}
}
rootReducer.inject(adminSlice);                 // 挂入 reducer map
// 或反向写法（与 inject 等价，可顺带改挂载路径）：
// const adminInjected = adminSlice.injectInto(rootReducer, { reducerPath: 'admin' });
```

```ts
// 按路由代码分割：进入 admin 路由时
const AdminPage = lazy(() =>
  import('./features/admin').then((m) => { m.injectAdmin(); return m; }),
);
```

**机制**（源码锚点 `@reduxjs/toolkit/src/combineSlices.ts#combineSlices`）：

- 参数可以是 slice（按其 `reducerPath` 挂载，RTK Query 的 createApi 实例同样兼容）、也可以是 reducer map 对象（按 key 挂载）；同路径后注入者覆盖前者。
- **`inject` 不 dispatch 任何 action**——官方文档明确「the added reducer state won't appear in the store until the next action is dispatched」。刚注入、还没发生下一个 action 时，`rootState.admin` 是 `undefined`。
- dev 模式下向已占用路径注入「不同的 reducer 实例」会告警；确要替换（热更新、移除）需 `{ overrideExisting: true }`。
- 未注入期的 `undefined` 由两条路兜底：类型层用 `withLazyLoadedSlices<LazyLoadedSlices>()` + declaration merging 把键标成可选；取值层用注入后 reducer 的 **`.selector()`** 包装——它返回一个 Proxy，当 `rootState.admin` 为 `undefined` 时用「随机 action type 调一次该 reducer」取 initial state 作替代（官方提醒：别在 reducer 里对这个行为做特判），`.selector.original(state)` 用于调试时绕过 Proxy 看真实树。

```mermaid
flowchart TB
    A["路由命中 /admin"] --> B["import('./features/admin')<br/>chunk 下载"]
    B --> C["模块加载回调执行<br/>rootReducer.inject(adminSlice)"]
    C --> D{"inject 会 dispatch 吗？"}
    D -->|"否：只改 reducer map"| E["rootState.admin 仍为 undefined"]
    E --> F["下一个 action dispatch<br/>（任意 action 即可触发计算）"]
    F --> G["新 reducer 参与计算<br/>rootState.admin = initial state"]
    G --> H["slice.selectors / .selector() Proxy<br/>即使尚未初始化也返回 initial state"]
```

**边界/代价**：懒注入的正解配套是动态中间件——thunk 之外的后注册副作用用 `createDynamicMiddleware`（返回 `{ middleware, addMiddleware, withMiddleware, createDispatchWithMiddlewareHook }`，store 建立时用 `getDefaultMiddleware().prepend(dynamicMiddleware.middleware)` 挂壳，之后 `addMiddleware(...)` 运行时补充；React 侧用 `@reduxjs/toolkit/react` 入口的 `createDispatchWithMiddlewareHook` 拿到含扩展类型的 dispatch；机制细节见 [中间件与副作用专题](middleware-and-side-effects.md)）。局限：**只支持注入、不支持卸载回退快照**——「移除」的官方姿势是把该路径替换成一个 `() => null` 的空 reducer（`overrideExisting: true`），state 形状由类型层声明兜底。多数中小应用静态组合即可，懒注入的真实收益场景是「按路由分割的大型应用 + 独立部署的子模块」。

---

## 3. RTK 与 Immer 的集成边界

### 3.1 可变语法为什么合法：一层简述

**结论**：`createSlice` 的 case reducer 收到的 `state` 是 **Immer 的 Proxy draft**；reducer 返回后 RTK 调 Immer 的 `produce`（RTK 内部名 `createNextState`）落盘——记录在 draft 上的修改被转换为「最小路径上的不可变替换」，产出结构共享的新状态树。

**机制**：这一层只需记住三件事，Immer 内部（Proxy 拦截、依赖记录、结构共享）的完整展开见 [核心原理与 store 专题](core-principles-and-store.md)：

1. RTK 从 `@reduxjs/toolkit` re-export 了 Immer 的关键工具：`createNextState`（即 `produce`）、`original`（取 draft 背后的原始引用）、`current`（取当前 draft 的已定稿快照，可安全带出 reducer）、`isDraft`、`freeze`——调试 reducer 时用 `current(state)` 打日志，而不是直接打 `state`（Proxy 直接打印显示极差）。
2. 「写可变语法、产出不可变结果」的等价关系是**语义级**的：`state.value += 1` 与 `return { ...state, value: state.value + 1 }` 产出的新树在引用结构上等价，`useSelector` 等下游的 `===` 判断照常工作。
3. 不可变更新为什么是 Redux 的前提（O(1) 变更检测、时间旅行）已在 [React 状态管理专题](../react/state-management.md)4.5 展开过，此处不重复。

### 3.2 三条硬边界：mutate 与 return 的契约

**结论**：Immer 的铁律是「**要么 mutate draft，要么 return 新值，二选一**」——先 mutate 再 return 同一个 draft 会直接报错（Immer 会检测「producer 修改后又返回了它收到的同一状态」并抛出），这是 createSlice reducer 最经典的运行时错误。

| 写法 | 结果 |
| --- | --- |
| `(state) => { state.value += 1 }` | ✅ 纯 mutate，Immer 落盘新树 |
| `(state) => ({ ...state, value: state.value + 1 })` | ✅ 纯 return 新对象 |
| `(state) => { state.value += 1; return state }` | ❌ Immer 报错：修改后又返回同一 draft |
| `(state) => state` | ✅ 合法 no-op（未修改即返回，等价 default case） |
| `(state, action) => { state.items.push(action.payload); }` | ✅ 数组也是 draft，push 合法 |

**另外两条边界**：

- **draft 只覆盖 initialState 可达的部分**：reducer 里对 `action.payload` 中嵌套对象的就地修改，改的是「外部传入的原始对象」，不会进入状态树也不受保护——要改 payload 请先放进 draft（如 `state.items.push({ ...action.payload })` 后再改 draft 内的副本）。
- **返回「未变更」是合法且推荐**：无匹配变更时让 Immer 返回原引用（结构共享会让整棵树引用不变），下游 selector 与 `React.memo` 全部免费受益——这比「总是展开一层新对象」更好。

### 3.3 reset 模式与 getInitialState

**结论**：slice 状态重置的标准写法是 `builder.addCase(resetAction, () => initialState)`——返回初始值引用；需要「全新初始对象」（initialState 是惰性初始化函数、或希望每次 reset 拿到独立对象）时用 `slice.getInitialState()`，它会**重新调用**惰性初始化器并返回新值。

```ts
// 写法一：闭包引用同一初始对象——引用稳定，结构共享收敛最快（最常用）
const initialState = { items: [] as Todo[], filter: 'all' };
const todosSlice = createSlice({
  name: 'todos',
  initialState,
  reducers: {},
  extraReducers: (builder) => {
    builder.addCase(logout, () => initialState); // 整个切片回到初始引用
  },
});

// 写法二：惰性初始化 + getInitialState()——每次 reset 拿全新对象，适合含一次性副作用（读 localStorage）
const settingsSlice = createSlice({
  name: 'settings',
  initialState: () => ({ theme: localStorage.getItem('theme') ?? 'light' }),
  reducers: {},
  extraReducers: (builder) => {
    builder.addCase(logout, () => settingsSlice.getInitialState()); // 闭包在 dispatch 时才执行，引用安全
  },
});
```

**机制与边界**：`getInitialState()` 的官方定义——「provides access to the initial state value given to the slice. If a lazy state initializer was provided, it will be called and a fresh value returned」。两种写法的差别在**引用稳定性**：返回闭包里的同一 `initialState` 对象引用稳定、结构共享收敛最快；`getInitialState()` 每次新对象（惰性初始化下），适合「每次 reset 都要干净副本」的场景。它同样用于单测（不建 store 直接拿初始值）与服务端快照。

### 3.4 dev 检查中间件到底检查什么

**结论**：RTK 的运行时防线三件套都是**仅开发期默认加入**——生产环境 `getDefaultMiddleware()` 的返回值只有 `[thunk]`（源码 `@reduxjs/toolkit/src/getDefaultMiddleware.ts#getDefaultMiddleware` 中 `process.env.NODE_ENV !== 'production'` 分支控制）。它们不是运行时功能，是「开发期的类型外护栏」。

| 中间件（选项名） | 检查内容 | 默认参数（v2.16 源码） | 典型告警与对策 |
| --- | --- | --- | --- |
| `immutableCheck`（immutableStateInvariantMiddleware） | reducer 是否就地修改了旧状态树：dispatch 进入时对上一个 state 做引用追踪（`trackProperties`），reducer 执行后用 `detectMutations` 检查原引用是否被改动，命中即报错并给出路径 | `warnAfter: 32`ms、`ignoredPaths: []` | 「A state mutation was detected inside a dispatch...」→ 通常是「拿 `getState()` 的引用直接改」或 immer 边界外 mutate；治本，不要只加 ignoredPaths |
| `serializableCheck`（serializableStateInvariantMiddleware） | action 与 state 是否可序列化：默认判定函数 `isPlain` 只放行 `null/undefined`、string、boolean、number、Array、plain object——**Date、Map、Set、class 实例默认不通过** | `isSerializable: isPlain`、`ignoredActions: []`、`ignoredActionPaths: ['meta.arg', 'meta.baseQueryMeta', 'payload.options.pollingInterval']`、`warnAfter: 32`ms | 「A non-serializable value was detected in the state...」→ 传 Date/类实例是最高频来源；建议入 store 前转 plain，确需豁免用 `ignoredActionPaths`/`ignoredPaths` 精确豁免 |
| `actionCreatorCheck`（actionCreatorInvariantMiddleware，**2.0 起默认**，1.9.5 源码无此项） | 是否把 action creator 函数本身 dispatch 进了 store（忘写调用括号），直接告警并报出 type | — | 「Invariant: an action creator was dispatched without being called」→ 补括号 |

**边界/代价**：两个检查都是对 state 树的深度遍历，大状态 + 高频 dispatch 的开发会话会明显变慢（官方设 `warnAfter` 就是为了暴露「检查本身耗时过长」）；应对顺序应该是「精确豁免（ignoredActionPaths / ignoredPaths）→ 调高 warnAfter → 关闭单项（传 `false`）」，而不是一刀切全关——它们拦截的 mutation 类 bug 在生产环境修复成本高得多。注意一个 2.16 口径：默认 `ignoredActionPaths` 里**不含 `payload`**（含 `meta.arg`、`meta.baseQueryMeta`、`payload.options.pollingInterval`），所以把函数塞进 payload 会被告警，这与部分旧资料写的默认值不同。

---

## 4. createAsyncThunk 深拆：三段式状态机与取消语义

### 4.1 三段式 action 与生命周期

**结论**：`createAsyncThunk(typePrefix, payloadCreator, options?)` 把「请求前 dispatch pending、成功 fulfilled、失败 rejected」固化成状态机：type 由 **`${typePrefix}/pending|fulfilled|rejected`** 生成，三个 action creator 挂在返回的 thunk 上（`fetchUserById.pending` 等），另附 `settled` matcher（匹配 fulfilled 与 rejected，语义同 `finally`，只能配 `builder.addMatcher`）。

```mermaid
flowchart TB
    A["dispatch(fetchUserById(1))"] --> B{"options.condition(arg, api)"}
    B -->|"返回 false"| C["跳过：不 dispatch 任何 action<br/>（dispatchConditionRejection: true 时才发 rejected）<br/>meta.condition = true"]
    B -->|"true / 未配置"| D["dispatch pending<br/>type: prefix/pending, meta: {requestId, arg}"]
    D --> E["执行 payloadCreator(arg, thunkAPI)"]
    E -->|"resolve"| F["dispatch fulfilled<br/>payload = 返回值"]
    E -->|"return rejectWithValue(v)"| G["dispatch rejected<br/>payload = v, error = {message: 'Rejected'}"]
    E -->|"throw / promise reject"| H["dispatch rejected<br/>payload = undefined, error = miniSerializeError(err)"]
    D -.->|"promise.abort() / 外部 signal abort"| I["dispatch rejected<br/>error.name = 'AbortError', meta.aborted = true<br/>此后不再 dispatch"]
    F --> J["返回 AsyncThunkPromise<br/>（unwrap / abort / requestId / arg）"]
    G --> J
    H --> J
    I --> J
```

**机制**：dispatch 返回的不是普通 Promise 而是 **AsyncThunkPromise**——带 `.unwrap()`（失败时真正抛错）、`.abort(reason?)`、`.requestId`、`.arg`。官方文档反复强调的一个反直觉点：**「a failed request or error in a thunk will never return a rejected promise」**——thunk 永不 reject，错误信息全部进入 rejected action；组件里 `await dispatch(fetchUser(1))` 拿到的永远是 action 对象，想抛异常用 `.unwrap()`。

**meta 结构**：pending/fulfilled 为 `{ requestId, arg }`（可经 `options.getPendingMeta` 扩展）；rejected 额外带 `aborted` 与 `condition` 两个布尔标记（源码取值：`aborted: error?.name === 'AbortError'`、`condition: error?.name === 'ConditionError'`），二者均 `undefined` 才表示「真实失败」。

### 4.2 thunkAPI 全家桶速查表

**结论**：`payloadCreator` 第二参 `thunkAPI` 把 thunk 函数惯用的 `(dispatch, getState)` 扩展成完整上下文。速查表（字段名对照 v2.16 源码 `GetThunkAPI` 类型）：

| 字段 | 类型/签名 | 用途 | 注意点 |
| --- | --- | --- | --- |
| `dispatch` | store 的 dispatch | 响应式派发其他 action / 嵌套 thunk | 类型默认收窄，经 `createAsyncThunk.withTypes` 补全 |
| `getState` | `() => RootState` | 读取当前状态 | 注意与 dispatch 竞态：await 之后 state 可能已变，别缓存旧值跨 await 使用 |
| `extra` | 配置的额外参数 | 注入 API 客户端等依赖 | 由 `configureStore` 的 `middleware: (gdm) => gdm({ thunk: { extraArgument: api } })` 配置 |
| `requestId` | string | 本次请求唯一 id | 默认 nanoid 生成，`options.idGenerator` 可替换；竞态治理的锚点（4.4） |
| `signal` | `AbortSignal` | 取消信号 | 直接传给 `fetch(url, { signal })` / axios 取消；也可轮询 `signal.aborted` |
| `abort` | `(reason?: string) => void` | thunk 内部主动触发取消 | 官方文档正文未列此字段，但 TS 类型（源码 `GetThunkAPI`）中存在，类型层可用 |
| `rejectWithValue(value, meta?)` | 返回值会被识别 | 把「预期中的业务失败」变成 rejected action 的 payload | rejected action：`payload = value`、`error = { message: 'Rejected' }`，meta 合并进 `meta` |
| `fulfillWithValue(value, meta?)` | 返回值会被识别 | fulfilled 时附加 meta | 不需要附加 meta 时直接 return 即可 |

**边界/代价**：`arg` 只有一个——多参数打包成对象（`fetchTodos({ page, filter })`），这是 `memoize`/缓存/比较语义能成立的前提。`thunkAPI` 里**没有** `getCurrentRequest` 之类的「当前请求查询」API——请求上下文就是 `requestId` + `signal`，这是常见误解点（本次核对官方文档与源码均无此 API）。

### 4.3 condition：条件 thunk（防重复发起与去重）

**结论**：`options.condition(arg, { getState, extra })` 在 **pending 之前**执行，返回字面量 `false`（或 resolve 为 `false` 的 Promise）则**完全跳过**——payloadCreator 不执行、任何 action 都不 dispatch（除非 `dispatchConditionRejection: true`）。这是「防重复点击」「同参数去重」的官方内建机制。

```ts
const fetchUser = createAsyncThunk(
  'users/fetch',
  async (userId: string, { signal }) => (await api.getUser(userId, { signal })).data,
  {
    condition: (userId, { getState }) => {
      const { status, currentUserId } = (getState() as RootState).users;
      // 已在加载同一用户 / 已有同参数在途请求 → 拦截
      if (status === 'loading' && currentUserId === userId) return false;
      // 已有数据且未过期也可拦截（自行维护 updatedAt）
      return true;
    },
    dispatchConditionRejection: false, // 默认：拦截时静默；true 时发一个 meta.condition = true 的 rejected
  },
);
```

**机制与边界**：condition 默认同步执行；返回 Promise 时 thunk 会先 await 它再决定是否 dispatch pending（此窗口内若信号已 abort，直接走 abort 分支）。被拦截产生的 rejected action（仅当 `dispatchConditionRejection: true`）带 `ConditionError`（message 为「Aborted due to condition callback returning false.」）与 `meta.condition = true`——UI 层必须把它与真实失败区分开（判别见 4.5）。**代价**：condition 是「请求粒度」的去重，同一 thunk 多实例共享去重、跨组件同 key 共享 in-flight Promise 这类「缓存级」需求仍要 RTK Query（见 4.6 与 [RTK Query 专题](rtk-query-and-server-state.md)）。

### 4.4 取消语义：signal、abort 与竞态治理

**结论**：取消有三条入口，最终都收敛为同一个 rejected action：`error.name === 'AbortError'`、`meta.aborted === true`，且**之后不再 dispatch 任何 action**。判别「用户离开导致的取消」与「真实失败」靠 `meta.aborted`。

**机制**（源码 `@reduxjs/toolkit/src/createAsyncThunk.ts#createAsyncThunk`）：内部持一个 `AbortController`；thunk action creator 接受第二参 `{ signal }` 外部信号（`dispatch(fetchUser(1, { signal: controller.signal }))`），外部 signal 触发 abort 时以 `'External signal was aborted'` 为原因收敛；promise 上的 `.abort(reason?)` 与 `thunkAPI.abort` 是同一状态机的入口。payloadCreator 内的标准姿势是把 `thunkAPI.signal` 直通给网络层：

```ts
const fetchTodos = createAsyncThunk('todos/fetch', async (filter: string, { signal }) => {
  const res = await fetch(`/api/todos?filter=${filter}`, { signal }); // 取消直达网络层
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
});

function TodoList() {
  const dispatch = useAppDispatch();
  useEffect(() => {
    const controller = new AbortController();
    dispatch(fetchTodos('open', { signal: controller.signal })); // 外部信号注入
    return () => controller.abort(); // 组件卸载 → thunk 取消 → reducer 忽略该 rejected
  }, [dispatch]);
}
```

**竞态治理的完整链路**：请求 A、B 并发（A 慢 B 快）时，B 先 fulfilled——若不做处理 A 的迟到响应会覆盖 B。标准做法是在 store 里记录最新 `requestId`，fulfilled 时比对 `action.meta.requestId !== latestId` 则丢弃；配合卸载时 abort。**边界与代价**：这套 requestId/abort/竞态逻辑每类请求都要搭一遍——这正是 RTK Query 把它内建的论据；手写 thunk 的合理边界是「交互型单发变更」（提交表单、点赞），而非「查询缓存」（[RTK Query 专题](rtk-query-and-server-state.md)）。

### 4.5 错误处理：payload / error 判别表与 unwrap

**结论**：rejected action 的形态由失败原因决定，判别钥匙是 **`payload` 有无 + `meta.aborted` / `meta.condition`** 三层标记；错误对象的默认序列化是 `miniSerializeError`——只保留 `SerializedError` 四字段（`name`、`message`、`stack`、`code`），其余（axios error 的 config 等）全部剥离。

| 失败原因 | `action.payload` | `action.error` | `meta` 标记 |
| --- | --- | --- | --- |
| `return rejectWithValue(v)` | `v`（业务错误结构） | `{ message: 'Rejected' }` | 均为 undefined |
| `throw` / promise reject | `undefined` | `miniSerializeError(err)`（四字段白名单） | 均为 undefined |
| 运行中被取消 | `undefined` | `{ name: 'AbortError', ... }` | `aborted: true` |
| condition 拦截（dispatchConditionRejection: true） | `undefined` | `{ name: 'ConditionError', ... }` | `condition: true` |

```ts
extraReducers: (builder) => {
  builder.addCase(updateUser.rejected, (state, action) => {
    if (action.meta.condition || action.meta.aborted) return;            // 拦截/取消：不算错误
    if (action.payload) { state.error = action.payload.message; return; } // rejectWithValue 的业务错误
    state.error = action.error.message ?? '未知错误';                      // 真异常（网络/程序错误）
  });
};

// 组件侧：要真正的 try/catch 语义时用 unwrap
try {
  await dispatch(updateUser(data)).unwrap(); // 失败时抛出（rejectWithValue 的值 / 序列化错误）
} catch (e) { /* ... */ }
```

**机制与边界**：`miniSerializeError`（源码 `@reduxjs/toolkit/src/createAsyncThunk.ts#miniSerializeError`）的设计意图是保证 error 可进 devtools/可跨序列化边界，代价是「富错误对象」被剥离——需要保留完整错误结构时：预期内错误走 `rejectWithValue(自定义结构)`，或用 `options.serializeError` 替换序列化函数。**实践分层**：表单校验失败、4xx 业务码等「预期内失败」用 rejectWithValue 带结构化 payload；网络断连、未捕获异常走 throw；reducer 与 UI 统一按上表判别，团队内形成惯例后，`if (action.payload)` 就是「业务错误」的约定俗成。

---

## 5. configureStore：默认中间件与标准 store 组织

### 5.1 默认中间件清单与 getDefaultMiddleware 定制

**结论**：`configureStore` 默认给出「生产最小、开发加护栏」的中间件清单——生产 `[thunk]`；开发 `[actionCreatorInvariant, immutableStateInvariant, thunk, serializableStateInvariant]`（顺序即源码 unshift/push 结果）。2.0 起 `middleware` 与 `enhancers` **只接受回调**，定制一律走 `getDefaultMiddleware().concat(...)` / `.prepend(...)`。

```ts
import { configureStore, Tuple } from '@reduxjs/toolkit';

export const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      thunk: { extraArgument: api },          // 或 thunk: false 再自己 concat
      serializableCheck: {
        ignoredActionPaths: ['payload.someDate', 'meta.arg.file'], // 精确豁免，别一刀切 false
      },
    })
      .prepend(routerMiddleware)               // prepend：希望它在默认链之前
      .concat(logger),                         // concat：追加在后
  devTools: process.env.NODE_ENV !== 'production', // 也可传对象做 actionsDenylist 等细配置
  enhancers: (getDefaultEnhancers) =>
    getDefaultEnhancers({ autoBatch: { type: 'tick' } }).concat(myEnhancer), // autoBatchEnhancer 默认内含
});
```

**机制与边界**：

- **为什么必须回调**：直接传数组会让 `configureStore` 跳过 `getDefaultMiddleware()`——thunk 与 dev 检查全部消失（官方迁移指南专门点名这种事故），回调形态从 API 层面杜绝「整链替换」。
- **`Tuple`**：TS 下自定义中间件数组必须用 RTK 的 `Tuple`（普通数组会丢失类型信息），纯 JS 项目传普通数组不受限。
- **concat vs prepend**：默认链之后用 `concat`，需要「先于默认链看到 action」用 `prepend`；官方一致建议不要替换默认链。
- **`enhancers` 回调**：`getDefaultEnhancers` 返回 devtools enhancer + autoBatchEnhancer 的组合（autoBatch 2.0 起默认，批量通知低优先级 action 的重渲染）；注意同时传 `middleware` 与 `enhancers` 时 **`middleware` 字段必须在前**（TS 推导依赖字段顺序，官方文档注明）。

### 5.2 标准 store 组织模板（app/store.ts）

**结论**：官方 TypeScript 章节的标准组织是「一个 store 文件导出 store + 两个类型 + 一对预类型 hooks」，全链路类型从 store 实例推导，不手写 state 接口。

```ts
// app/store.ts
import { configureStore } from '@reduxjs/toolkit';
import { todosReducer } from '../features/todos/todosSlice';

export const store = configureStore({ reducer: { todos: todosReducer } });

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

```ts
// app/hooks.ts —— 预类型 hooks（见第 6 章）
import { useDispatch, useSelector } from 'react-redux';
import type { RootState, AppDispatch } from './store';

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();   // react-redux 9.1+
export const useAppSelector = useSelector.withTypes<RootState>();
// 大多数项目只需以上两个；需要同步读 store 时再补 useStore.withTypes<AppStore>()（AppStore = typeof store）
```

**实践**：`RootState` 从 store 推导，遇到「类型文件不能反向 import store（循环依赖）」的场景，改从 `rootReducer` 推导（`ReturnType<typeof rootReducer>`）——官方文档明确给出这条出路；这也是 2.6 的 `combineSlices` 组织方式顺手的另一个原因（reducer 文件独立于 store 文件）。

---

## 6. TypeScript 集成

### 6.1 从 configureStore 推导 RootState / AppDispatch

**结论**：类型体系的地基只有两行——`RootState = ReturnType<typeof store.getState>` 与 `AppDispatch = typeof store.dispatch`；由此派生的预类型 hooks 让业务代码不再手写任何 store 类型。

**演进对比**（enum/常量时代的痛点如何被消解）：

| 环节 | legacy 写法 | RTK 写法 | 自动化来源 |
| --- | --- | --- | --- |
| state 形状 | 手写 `interface TodosState` + 手动同步 | 从 `initialState` 推断（`satisfies TodosState as TodosState` 可显式校验） | `createSlice` 泛型推断 |
| action type | 手写常量/enum，dispatch 侧与 reducer 侧各对一遍 | `${name}/${key}` 自动生成，两边共享同一 creator | mini createAction |
| action payload | reducer 里手写 `action: PayloadAction<T>` | `reducers` 的参数从函数签名推断；prepare 回调决定 payload/meta 类型 | 类型级推断 |
| thunk 三段式 | 手写 `{ type: 'x/pending' }` 联合类型 | `fetchTodo.fulfilled.match(action)` 类型守卫；`rejectValue` 进联合类型 | `createAsyncThunk` 泛型 |
| dispatch 类型 | `ThunkAction` 泛型层层手写 | `useDispatch.withTypes<AppDispatch>()` 一次到位 | react-redux 9.1 |

### 6.2 预类型 hooks：TypedUseSelectorHook → withTypes

**结论**：react-redux 9.1.0（2024-03 发布说明原文：「adds a new `.withTypes` method to each of these hooks, analogous to the `.withTypes` method found on Redux Toolkit's `createAsyncThunk`」）为 `useSelector`、`useDispatch`、`useStore` 三个 hook 统一加上 `.withTypes<T>()`，成为预类型 hooks 的现行标准；此前的 `TypedUseSelectorHook<RootState>` 类型标注模式（`export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector`）仍可用，属旧写法。

```ts
// 旧：TypedUseSelectorHook 模式（仍合法）
import { useSelector, TypedUseSelectorHook } from 'react-redux';
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;

// 新（9.1+ 推荐）：
export const useAppSelector = useSelector.withTypes<RootState>();
export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
```

**机制与边界**：`withTypes` 的意义不只是少写泛型——它把「类型从哪来」钉死在 store 推导链上，避免手写 `RootState` 泛型漂移；selector 的引用比较语义（默认 `===`、返回新对象必重渲染）不受预类型影响，治理细节见 [react-redux 绑定专题](react-redux-binding.md)。

### 6.3 createAsyncThunk 的类型面：withTypes 与 rejectValue 联合

**结论**：`createAsyncThunk.withTypes<AsyncThunkConfig>()`（**RTK 1.9 引入**，官方文档口径「As of RTK 1.9」）是预类型 thunk 的入口；`rejectValue` 字段让 rejected action 的 payload 获得精确类型，三段式 action 自动构成可判别的联合。

```ts
export const createAppAsyncThunk = createAsyncThunk.withTypes<{
  state: RootState;
  dispatch: AppDispatch;
  rejectValue: { message: string; code: number }; // 业务错误的形状
  extra: { api: ApiClient };
}>();

const updateUser = createAppAsyncThunk('user/update', async (data, { rejectWithValue, extra }) => {
  try {
    return (await extra.api.updateUser(data)).data;
  } catch (e: any) {
    return rejectWithValue({ message: e.message, code: e.response?.status ?? 0 });
  }
});

// rejected handler：action.payload 的类型 = rejectValue | undefined 的联合
builder.addCase(updateUser.rejected, (state, action) => {
  if (action.payload) { state.error = action.payload.message; } // 已收窄为 { message, code }
});
// 组件侧类型守卫：updateUser.fulfilled.match(action)
```

**边界**：thunkAPI 里的 `getState`/`dispatch` 类型同样经 `withTypes` 补全，不再需要手写 `ThunkAction<State, ..., Dispatch>` 七参泛型——这是 enum 时代最劝退的一层样板，如今整段消失。

### 6.4 createSlice 的推断纪律

**结论**：slice 侧的类型推断只有一条纪律——**不要把 `SliceState` 作为泛型传给 `createSlice`**（官方文档明确「it is not a good idea」），让 `initialState` 反向决定 State 类型；初始值需要收窄断言时用 `satisfies`：

```ts
const initialState = { items: [] as Todo[], filter: 'all' } satisfies TodosState as TodosState;
const todosSlice = createSlice({ name: 'todos', initialState, reducers: { /* ... */ } });
// TodosState 上的字段必须与 initialState 形状一致，否则 satisfies 处报错——类型错误前置到初始化
```

**版本注**：TypeScript 下限随 RTK 2.0 发布为 4.7；现行官方文档（RTK 2.11 起口径）将 2.x 的最低支持标注为 **TS 5.4+**（遵循 DefinitelyTyped 两年窗口政策）。

---

## 7. 高频追问集

**Q1：reducers 里 mutate 为什么合法？**
期望答案：case reducer 收到的 `state` 是 Immer 的 Proxy draft，reducer 返回后 RTK 以 `produce`（`createNextState`）把 draft 上的修改落成结构共享的不可变新树——写法可变，产出不可变（3.1）。边界：mutate 与 return 二选一，先 mutate 再 return 同一 draft 会抛错；`getState()` 拿到的真实树仍是冻结/只读语义，直接改它会触发 immutableCheck 告警。

**Q2：prepare 回调什么时候用？**
期望答案：需要在「action 创建时」加工入参——生成 id/时间戳、参数归一化、附加 meta（审计信息）；定义成 `{ reducer, prepare }`，reducer 的 action 类型由 prepare 返回推断（2.3）。不需要加工时不要写 prepare；`error` 字段留给「action 创建环节本身出错」，业务附加信息走 `meta`。

**Q3：thunk 的 rejected 里怎么区分「rejectWithValue 的业务错误」与「网络异常」？**
期望答案：看 `payload` 与 `error`——`rejectWithValue(v)` 产生 `payload = v`、`error = { message: 'Rejected' }`；throw 产生 `payload = undefined`、`error = miniSerializeError(err)`；再叠加 `meta.aborted`（取消）与 `meta.condition`（条件拦截）两个标记做四态判别（4.5 表）。组件侧要 try/catch 语义用 `.unwrap()`。

**Q4：为什么 RTK 2.x 移除对象式 extraReducers？**
期望答案：对象语法依赖 action creator 的 `toString()` 隐式转换做 key，无法表达 matcher 与 default case，且 TS 推断差；builder 回调行数相当、addCase 直接传 creator 引用（不存在拼错 type）、addMatcher 接类型守卫。1.9 弃用、2.0 移除，官方提供 codemod（`@reduxjs/rtk-codemods`）；`toString()` 兼容本身仍保留，官方只是建议改用 `.type`/`.match`（1.4）。

**Q5：RTK 还需要 Reselect 吗？**
期望答案：需要，且已经内建——RTK re-export `createSelector`（2.x 内为 Reselect 5.0，默认记忆器 `weakMapMemoize`）；`slice.selectors` 选项中推荐直接用 `createSelector` 组合（2.5）。需要新写的只是 selector 定义本身；「返回新对象导致重渲染」的治理（shallowEqual / createSelector）见 [性能与规范化专题](performance-and-normalization.md)。

**Q6：combineSlices.inject 之后 store 里为什么没有新 slice 的 state？**
期望答案：`inject` 只把 reducer 挂进 reducer map，**不 dispatch action**——新 slice 的 state 要等下一个 action 才出现；期间取值用注入 reducer 的 `.selector()` Proxy 包装（undefined 时回退 initial state）或 `?.` 防御（2.6）。

**Q7：thunk 失败为什么不抛异常？**
期望答案：`createAsyncThunk` 的契约是「永不返回 rejected promise」——失败信息全部进 rejected action，`await dispatch(thunk())` 拿到的是 action；组件要异常语义用 `.unwrap()`（4.1）。这让「dispatch 后统一处理 action」与「async/await 异常处理」两种风格互不干扰。

**Q8：什么时候不该用 createAsyncThunk，而该用 RTK Query？**
期望答案：看 server state 五件事——过期、去重、失效、重试、竞态。交互型单发变更（提交、点赞）thunk 足够；「查询 + 缓存 + 多组件共享」用手写 thunk 等于重造简陋版缓存层，交给 RTK Query 的 endpoint/tag 机制（与 TanStack Query 的取舍见 [React 状态管理专题](../react/state-management.md) Q7 与 [RTK Query 专题](rtk-query-and-server-state.md)）。

---

## 8. 参考资料

**官方文档**

- Why Redux Toolkit is How To Use Redux Today：<https://redux.js.org/introduction/why-rtk-is-redux-today>（官方立场与 configureStore 自动化清单原文出处）
- Migrating to RTK 2.0 / Redux 5.0：<https://redux.js.org/usage/migrations/migrating-rtk-2>（1.4 差异总表全部口径来源，含 codemod 命令）
- Redux Toolkit · createSlice：<https://redux.js.org/toolkit/api/createSlice>（`${name}/${key}`、prepare、reducers creator 回调、getInitialState、selectors）
- Redux Toolkit · createAsyncThunk：<https://redux.js.org/toolkit/api/createAsyncThunk>（三段式、thunkAPI、condition、取消与判别表）
- Redux Toolkit · combineSlices：<https://redux.js.org/toolkit/api/combineSlices>（inject / withLazyLoadedSlices / selector Proxy / injectInto / overrideExisting）
- Redux Toolkit · createDynamicMiddleware：<https://redux.js.org/toolkit/api/createDynamicMiddleware>
- Redux Toolkit · getDefaultMiddleware / configureStore：<https://redux.js.org/toolkit/api/getDefaultMiddleware>（dev/prod 默认清单原文）
- Redux Toolkit · Usage with TypeScript：<https://redux.js.org/toolkit/usage/usage-with-typescript>（withTypes 各形态、RootState 推导、TS 下限表）
- React-Redux v9.1.0 Release Notes：<https://github.com/reduxjs/react-redux/releases/tag/v9.1.0>（hooks `.withTypes` 版本归属）
- Redux Toolkit v2.0.0 Release Notes：<https://github.com/reduxjs/redux-toolkit/releases/tag/v2.0.0>（combineSlices、creator 回调、autoBatchEnhancer 默认化原文）
- RTK Query：<https://redux.js.org/toolkit/rtk-query/overview>

**源码锚点**（v2.16.0）

- `@reduxjs/toolkit/src/createSlice.ts#createSlice`（slice 组装、getInitialState、injectInto）
- `@reduxjs/toolkit/src/createSlice.ts#ReducerCreators`（`create.reducer` / `create.preparedReducer` / `create.asyncThunk.withTypes`）
- `@reduxjs/toolkit/src/createAsyncThunk.ts#createAsyncThunk`（三段式状态机、condition/abort 分支、rejected meta 标记）
- `@reduxjs/toolkit/src/createAsyncThunk.ts#miniSerializeError`（SerializedError 白名单序列化）
- `@reduxjs/toolkit/src/combineSlices.ts#combineSlices`（inject / withLazyLoadedSlices / overrideExisting 告警）
- `@reduxjs/toolkit/src/getDefaultMiddleware.ts#getDefaultMiddleware`（NODE_ENV 分支与中间件顺序）
- `@reduxjs/toolkit/src/serializableStateInvariantMiddleware.ts#isPlain`（可序列化判定与默认 ignoredActionPaths）
- `@reduxjs/toolkit/src/immutableStateInvariantMiddleware.ts#detectMutations`（mutation 检测实现）
- `react-redux` 9.x：`useSelector.withTypes` / `useDispatch.withTypes` / `useStore.withTypes`（v9.1.0 起导出）

**兄弟专题**

- [Redux 常见面试题总结](summary.md) · [核心原理与 store](core-principles-and-store.md) · [中间件与副作用](middleware-and-side-effects.md) · [react-redux 绑定](react-redux-binding.md) · [RTK Query 与 server state](rtk-query-and-server-state.md) · [性能与规范化](performance-and-normalization.md) · [生态演进与选型](ecosystem-evolution-and-selection.md) · [React 状态管理与选型](../react/state-management.md)

---

## 9. 附：一页速记

**立场与分工**
1. 官方口径：今天写任何 Redux 逻辑都该用 RTK；legacy `redux` 核心包「仍可用但视为过时」，其 API 全部由 RTK re-export。
2. 四件套分工：configureStore 管 store 组装与防线、createSlice 管同步变更样板、createAsyncThunk 管异步三段式、RTK Query 管 server state；另配 createListenerMiddleware 与 createEntityAdapter。

**createSlice**
3. action type = `${name}/${reducerName}` 自动生成；creator 带 `toString()` 兼容，推荐用 `.type` / `.match()`。
4. extraReducers 只剩 builder：addCase（必须在前）→ addMatcher → addDefaultCase；对象语法 1.9 弃用、2.0 移除，codemod 可迁移。
5. `{ reducer, prepare }`：prepare 在 dispatch 前执行，可返回 payload/meta/error，reducer 的 action 类型随之推断；2.0 的 `create.preparedReducer` 是等价新写法。
6. reducers creator 回调（2.0 可选）：`create.reducer / preparedReducer / asyncThunk`；asyncThunk 需 `buildCreateSlice({ creators: { asyncThunk: asyncThunkCreator } })`。
7. `combineSlices(...).withLazyLoadedSlices<T>()` + `inject(slice, { overrideExisting })`：懒注入不 dispatch，state 要等下一个 action；`.selector()` Proxy 兜 undefined；`slice.injectInto()` 反向等价。

**Immer 边界**
8. 可变语法的真相：state 是 Immer draft，落盘是不可变新树；mutate 与 return 二选一，先 mutate 再 return 同 draft 必报错。
9. reset：`() => initialState` 引用稳定；`slice.getInitialState()` 重新执行惰性初始化器返回新对象。
10. dev 三检查仅开发期默认（生产只有 thunk）：immutableCheck（mutation 检测）、serializableCheck（isPlain：Date/Map/类实例默认不通过；payload 默认不豁免）、actionCreatorCheck（忘调用 creator，2.0 起默认）；都是 warnAfter 32ms，豁免用 ignoredPaths 而非全关。

**createAsyncThunk**
11. 三段式：`${typePrefix}/pending|fulfilled|rejected` + settled matcher；meta 带 requestId/arg，rejected 另带 aborted/condition；失败永不 reject promise，要异常用 `.unwrap()`。
12. thunkAPI：dispatch/getState/extra/requestId/signal/abort（类型层存在）/rejectWithValue/fulfillWithValue；arg 只有一个值。
13. condition 返回 false 即跳过（默认零 dispatch），防重复与去重的内建机制；拦截产生的 rejected 带 ConditionError。
14. 取消三入口：promise.abort()、外部 `{ signal }`、payloadCreator 内用 `thunkAPI.signal` 传 fetch；收敛为 AbortError + meta.aborted。
15. 判别钥匙：`payload` 有无 = rejectWithValue 与否；`meta.aborted` = 取消；`meta.condition` = 拦截；错误对象默认被 miniSerializeError 剥成四字段。

**configureStore 与 TS**
16. middleware/enhancers 只能回调；默认链用 `getDefaultMiddleware().concat/prepend` 扩展，别整链替换；TS 下自定义数组用 `Tuple`；autoBatchEnhancer 2.0 起默认。
17. 类型地基：`RootState = ReturnType<typeof store.getState>`、`AppDispatch = typeof store.dispatch`；hooks 预类型用 `useSelector.withTypes<RootState>()`（react-redux 9.1+），TypedUseSelectorHook 是旧写法。
18. thunk 预类型 `createAsyncThunk.withTypes`（1.9 起）配 `rejectValue` 得到精确错误联合；slice 不要传 State 泛型，让 initialState 推断 + `satisfies` 校验。

**一句话**
> RTK 的工程化本质是「把容易写错的部分收编为内建」：type 拼写、不可变更新、三段式 dispatch、取消与判别、dev 防线、类型推导——每收编一项，就少一类事故；剩下要人做的判断只有两个——这段状态该不该进 store，这个请求该不该手写 thunk。
