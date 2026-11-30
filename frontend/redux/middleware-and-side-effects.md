# Redux 中间件与副作用管理：applyMiddleware、thunk、saga 与 listenerMiddleware

> 一句话概括：Redux 的 reducer 被设计成纯函数，副作用（异步请求、日志、跳转、轮询）就必须有个「家」——这个家就是中间件；
> 本文从 `applyMiddleware` 的洋葱包装链讲起，源码级拆解 thunk、saga、listenerMiddleware 三代副作用方案，并用竞态治理把四者的取舍串成一张决策表。

预计阅读时间：大约 70 分钟

所属主题：[Redux 常见面试题总结](summary.md)

本文以 **legacy redux 5.0.1**（applyMiddleware/compose 源码锚点，2026-11 实测 npm latest）、**redux-thunk 3.1.0**（peerDependencies 要求 redux ^5.0.0）、**redux-saga 1.6.0**、**@reduxjs/toolkit 2.16.0**（listenerMiddleware 源码以 v2.16.0 tag 为准）为基线，全部版本号经 npm registry 实测核实。版本差异单独注明：redux 5.0 起核心包重写为 TypeScript（本文引用的 `.ts` 源文件即由此而来，4.x 为同逻辑 JS 实现）；redux-thunk 2.x 兼容 redux 4，3.x 要求 redux 5。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.4、3.1~3.3、7 | 副作用住哪、洋葱模型长什么样、thunk 怎么写怎么用 |
| 中级（1~3 年） | 全部，重点 2.1~2.4、3.1~3.5、4.1~4.2、5.1~5.2、6.1~6.2 | applyMiddleware 源码、thunk 注入参数、effect 声明式测试、listenerMiddleware 机制 |
| 高级（3 年+） | 2.5、4.3~4.5、5.3~5.5、6.2~6.4 | enhancer 组合顺序、task 树取消、取消语义细节、竞态四种解法的成本账 |
| 选型/架构 | 1.3、5.6、6.3、7 | thunk/saga/listenerMiddleware 全维度对比、竞态解法决策、生态收敛方向 |

目录：

1. 副作用的定位：reducer 必须纯，副作用必须有个家
2. applyMiddleware 源码走读：dispatch 的洋葱包装链
3. redux-thunk 源码级拆解：十几行买来的异步能力
4. redux-saga：声明式 effect、任务树与可测试性
5. RTK createListenerMiddleware：官方推荐的 saga 替代
6. 竞态治理专题：慢响应覆盖新响应怎么破
7. 高频追问集
8. 参考资料

---

## 1. 副作用的定位：reducer 必须纯，副作用必须有个家

### 1.1 约束从哪来：reducer 纯函数是整个体系的锚

**结论**：Redux 三原则中「变更由纯函数 reducer 完成」不是风格偏好，而是整条数据流能工作的**前提**——引用比较、时间旅行、可重放调试全部建立在 `(state, action) => newState` 同输入必同输出之上。reducer 里一旦出现请求、随机数、写 localStorage 这类副作用，这套保证全部失效。reducer 与 store 闭环的源码走读见 [核心原理与 Store 专题](core-principles-and-store.md)，这里只锚定结论。

于是问题变成：副作用总要发生，放哪？三个候选位置的排除过程就是中间件存在的理由：

| 候选位置 | 为什么不行 |
| --- | --- |
| reducer 里 | 直接违反纯函数约束：reducer 会被多次调用（DevTools 回放、RTK 的不可变检查），副作用跟着重复执行 |
| 组件里 `await` 完再 dispatch | 能工作，但业务流被打散到组件层：无法在 DevTools 里追溯「这次变更由什么触发」，跨组件复用困难 |
| **dispatch 到 store 的路径上（中间件）** | action 先经过一层可编程的拦截器，副作用在到达 reducer **之前**被执行，dispatch 后再派发结果——变更流完整可追溯 |

### 1.2 中间件的本质：对 dispatch 的包装链

**结论**：中间件不是「插件」也不是「钩子」，它是对 `store.dispatch` 的**多层函数包装**：每个中间件拿到上一个（内层的）dispatch 包装成 `next`，返回一个新 dispatch。`applyMiddleware` 把这条链包好之后替换掉向外暴露的 dispatch——应用代码调用的 `store.dispatch` 已经是包装后的版本。

理解「包装」而非「回调」这一点，一切中间件行为都可以推出来：

```js
// 一个中间件的三层柯里化，逐层注入：
const logger = ({ getState, dispatch }) =>   // ① middlewareAPI：注入 getState 与增强后的 dispatch
  next =>                                    // ② next：链上下一层的 dispatch（最内层是真实 store.dispatch）
  action => {                                // ③ 处理 action，决定放行、改造还是消化
    console.log('before', action);
    const result = next(action);             // 放行：交给内层
    console.log('after', getState());
    return result;                           // 把内层返回值回传给外层
  };
```

`applyMiddleware` 侧的对应实现（详细走读见第 2 章）只做三件事：给每个中间件注入 `middlewareAPI`、用 `compose` 把 `next` 链串起来、把最终产物赋给暴露的 dispatch。

### 1.3 action 的两种去向：继续 next，还是被「消化掉」

**结论**：action 进入中间件后只有两种命运——**调用 `next(action)` 继续向内传递**（最终到达 reducer），或者**不调 next 直接消化**（action 根本不会到 reducer，state 不变）。这不是分支语法，而是 Redux 中间件模型的核心表达力：`next` 调与不调，就是「放行」与「拦截」的分界线。

| 中间件 | 对 action 的处理 | 典型 action |
| --- | --- | --- |
| thunk | **函数 → 消化**（执行函数体，不调 next）；**普通对象 → 放行** | 函数（异步 thunk） |
| logger | 放行 + 旁路观察（next 前后打日志），不改不拦 | 任意 |
| 自定义校验中间件 | **不合法 → 消化**（甚至抛错）；合法 → 放行或**改写后放行** `next(newAction)` | 任意 |
| RTK 不可变/序列化检查 | 放行 + 旁路检测，违规时 console.error | 任意 |
| listenerMiddleware | 放行（reducer 先跑），随后**旁路触发**已注册的 effect 回调 | 任意 |

```mermaid
flowchart LR
    A["dispatch(action)"] --> T{"action 是函数？"}
    T -->|"是"| C["thunk 消化：执行函数体<br/>函数内再 dispatch 普通对象"]
    T -->|"否"| N["next(action) 一路向内"]
    N --> R["store.dispatch 原始实现<br/>reducer 执行 → 通知订阅者"]
    C -->|"函数内 dispatch 普通对象"| N
    N -->|"放行前可改写"| X["next(transformedAction)<br/>内层与 reducer 收到的是改写后的"]
```

**边界与代价**：正因为「不调 next 就吞掉」是合法行为，中间件链才有了「action 到底该长什么样」的历史混乱——函数也是合法的 dispatch 参数（thunk 依赖这一点），DevTools 里看不到被消化前的函数 action，排查问题时要知道先查哪一层。追问「thunk 为什么不调 next」见第 7 章 Q5。

---

## 2. applyMiddleware 源码走读：dispatch 的洋葱包装链

> 简化版走读见 [React 状态管理专题 4.2](../react/state-management.md)；本节基于 redux v5.0.1 原始源码完整展开，源码经仓库 tag `v5.0.1` 核实。

### 2.1 源码全景与五个关键点

```ts
// redux/src/applyMiddleware.ts#applyMiddleware（v5.0.1，省略 TS 重载签名）
export default function applyMiddleware(
  ...middlewares: Middleware[]
): StoreEnhancer<any> {
  return createStore => (reducer, preloadedState) => {
    const store = createStore(reducer, preloadedState)
    let dispatch: Dispatch = () => {
      throw new Error(
        'Dispatching while constructing your middleware is not allowed. ' +
          'Other middleware would not be applied to this dispatch.'
      )
    }

    const middlewareAPI: MiddlewareAPI = {
      getState: store.getState,
      dispatch: (action, ...args) => dispatch(action, ...args)
    }
    const chain = middlewares.map(middleware => middleware(middlewareAPI))
    dispatch = compose<typeof dispatch>(...chain)(store.dispatch)

    return {
      ...store,
      dispatch
    }
  }
}
```

五个关键点，每一个都是一道面试题：

1. **它返回的是 store enhancer**——`createStore => (reducer, preloadedState) => {...}`，先创建基础 store，再包一层。中间件只是 enhancer 机制的一种封装（官方原话：「Middleware is less powerful than a store enhancer, but it is easier to write」）。
2. **占位 dispatch 在组装完成前抛错**——`Dispatching while constructing your middleware is not allowed`。若某个中间件在 `mw(middlewareAPI)` 阶段就 dispatch，会命中这个占位实现并收到明确报错：此时其他中间件还没包上去，dispatch 不完整。
3. **middlewareAPI 的 dispatch 用闭包箭头函数转发**（2.2 详解）。
4. **chain 的组装**：`middlewares.map(mw => mw(middlewareAPI))`——每个中间件被同一个 API 柯里化第一层，得到 `next => action => ...`。
5. **compose 串联后整体替换 dispatch**，返回 `{ ...store, dispatch }`——原 store 的其余能力（getState/subscribe）原样保留。

### 2.2 middlewareAPI 为什么用闭包箭头函数包装 dispatch

**结论**：这是 applyMiddleware 源码里最精妙的一处，也是「thunk 里为什么能 dispatch 另一个 thunk」的答案所在——`middlewareAPI.dispatch` 必须指向**组装完成后的最终 dispatch**，而不是原始的 `store.dispatch`。

```js
// ❌ 假如直接写 dispatch: store.dispatch
const middlewareAPI = { getState: store.getState, dispatch: store.dispatch };
// 每个中间件注入的 dispatch 都是「裸」的原始实现
// → thunk 函数体里 dispatch(fetchOther()) 会把【函数】直接交给原始 dispatch
// → 原始 dispatch 只认 plain object，函数 thunk 无法再 dispatch 函数

// ✅ 实际实现：箭头函数闭包转发
const middlewareAPI = {
  getState: store.getState,
  dispatch: (action, ...args) => dispatch(action, ...args)  // 转发到 let dispatch
};
// chain 组装完后执行 dispatch = compose(...chain)(store.dispatch)
// → 闭包里的 dispatch 变量此时指向【完整的洋葱链】
```

**机制**：JS 的闭包捕获的是变量绑定而非值——箭头函数体里的 `dispatch` 引用的是外层 `let dispatch` 这个变量槽。`map` 执行时该槽还是抛错占位；`compose` 赋值完成后，所有中间件手里那份 `middlewareAPI.dispatch` 再被调用时，都会走进**最终组装好的洋葱链**。所以 thunk 函数体里拿到的 `dispatch` 是链首 dispatch：再 dispatch 一个函数（另一个 thunk）会再次经过完整链（包括 thunk 自己），一切自然成立。

对照：`getState: store.getState` 为什么**不**需要包装？因为 `getState` 不存在「组装后增强」的问题——它永远读当前 state，直接引用即可（且是绑定好的方法引用）。

### 2.3 chain 组装与 compose：compose(f, g)(x) = f(g(x))

```ts
// redux/src/compose.ts#compose（v5.0.1，省略重载）
export default function compose(...funcs: Function[]) {
  if (funcs.length === 0) {
    return <T>(arg: T) => arg          // 空链返回恒等函数
  }
  if (funcs.length === 1) {
    return funcs[0]                    // 单个直接返回
  }
  return funcs.reduce(
    (a, b) =>
      (...args: any) =>
        a(b(...args))                  // 每一步：外层包住内层
  )
}
```

JSDoc 原文：`compose(f, g, h)` is identical to doing `(...args) => f(g(h(...args)))`——**从右向左组合，最右层是最内层**。代入中间件链：

```
chain = [m1, m2, m3]
dispatch = compose(m1, m2, m3)(store.dispatch)
         = m1(m2(m3(store.dispatch)))
```

调用 `dispatch(action)` 时：**m1 最先执行**（最外层），m3 最后执行、它的 `next` 就是真实的 `store.dispatch`。官方文档的对应表述：「The last middleware in the chain will receive the real store's `dispatch` method as the `next` parameter, thus ending the chain」。所以记住一句话：**数组顺序 = 洋葱从外到内的顺序，第一个中间件最外层、最先看到 action**。

### 2.4 洋葱模型：请求向内、返回值向外回传

```mermaid
flowchart LR
    A["应用代码调用<br/>store.dispatch(action)"] --> T["① thunk 层（最外）<br/>函数 action → 执行并返回<br/>普通对象 → next(action)"]
    T -->|"next(action)"| L["② logger 层<br/>next 前打日志"]
    L -->|"next(action)"| D["③ 原始 store.dispatch（最内）<br/>reducer 执行 → 通知订阅者"]
    D -.->|"返回值沿链回传"| L
    L -.->|"返回值沿链回传"| T
```

**next 的返回值语义**：`next(action)` 的返回值就是**内层整条链执行后的返回值**。基础 `store.dispatch` 的实现返回 action 本身，于是：

| 外层 dispatch 的 action | 返回值 | 实际用途 |
| --- | --- | --- |
| 普通对象 | 该 action 对象 | 基本没用的默认行为 |
| thunk 函数 | **thunk 函数体的返回值** | thunk 里 `return fetch(...)` → `await store.dispatch(fetchUser())` 拿到 Promise |
| `createAsyncThunk` 生成的 thunk | Promise（resolve 为 fulfilled payload） | 组件里 `const res = await dispatch(fetchTodo(id))`；配合 `unwrap()` 取 payload 或抛错 |

这就是「洋葱」的另一面：请求阶段沿链向内（`next` 方向），返回值阶段沿链向外回传，任何一层都可以截留或加工返回值（logger 在外层同时拿到 `next` 前的入参与返回值，天然完成双向打印）。

### 2.5 applyMiddleware 在 enhancer 链中的位置

**结论**：官方两处一致要求 `applyMiddleware` 必须放在 enhancer 组合链的**第一个**。源码 JSDoc：「Because middleware is potentially asynchronous, this should be the first store enhancer in the composition chain」；API 文档 Tips 进一步解释：「it should go before redux-devtools because otherwise the DevTools won't see the raw actions emitted by the Promise middleware and such」。

机制推导（用 2.3 的 compose 语义）：

```js
// createStore(reducer, preloadedState, compose(applyMiddleware(...mws), devToolsEnhancer))
// compose(f, g)(x) = f(g(x))，代入 enhancer(createStore)：
// applyMiddleware(...mws)(devToolsEnhancer(createStore))
// → 先创建 devTools 增强的 store，再把中间件链包在最外层

dispatch(action) → 中间件链 → devTools 包装的 dispatch → 基础 store.dispatch
```

中间件链在最外层意味着：**一切被 dispatch 的东西都先经过中间件**。若顺序反过来，devTools 的包装会跑到中间件外层，函数 action 会被 devTools 层先「看到」而中间件链反而拿不到完整调用——这正是 DevTools 排查时「为什么我 dispatch 的 thunk 没出现在时间线里」的根因。RTK 的 `configureStore` 已经帮你按正确顺序组合，手写 enhancer 场景才需要关心。

### 2.6 动手验证：一个 10 行的 logger

把 2.1~2.4 的全部结论压缩进一个可运行的最小示例：

```js
// 写中间件：三层柯里化一个都不能少
const logger = ({ getState }) => next => action => {
  console.log('dispatching', action);                 // 请求阶段：最先看到（最外层）
  const result = next(action);                        // 放行，返回值是内层链的返回值
  console.log('next state', getState());              // next 后 state 已更新（reducer 同步执行）
  return result;
};

const store = createStore(reducer, applyMiddleware(logger));
// 源码层面等价于：dispatch = logger(middlewareAPI)(store.dispatch)（单中间件时 compose 直通）

store.dispatch({ type: 'counter/incremented' });
// 输出 dispatching → reducer 同步执行 → 输出 next state（值已变）
```

**边界**：logger 必须 `return next(action)` 的结果，否则外层（如果还有）拿到的返回值是 `undefined`；把 logger 放在 thunk **外**层会打印出函数 action，放在**内**层则只看得到真正的对象 action——顺序对行为的影响见 Q1。

---

## 3. redux-thunk 源码级拆解：十几行买来的异步能力

### 3.1 源码：核心判断只有一行

```ts
// redux-thunk/src/index.ts#createThunkMiddleware（3.1.0，完整源码，仅省略泛型与 JSDoc）
function createThunkMiddleware(extraArgument?: ExtraThunkArg) {
  const middleware =
    ({ dispatch, getState }) =>
    next =>
    action => {
      // 如果 dispatch 进来的是函数，调用它并返回其结果
      if (typeof action === 'function') {
        return action(dispatch, getState, extraArgument)
      }
      // 否则按常规交给下一层
      return next(action)
    }
  return middleware
}

export const thunk = createThunkMiddleware()
// 工厂函数导出，供用户创建注入自定义 extra arg 的版本
export const withExtraArgument = createThunkMiddleware
```

**结论**：thunk 的全部逻辑就是一个 `typeof` 判断——函数 action 被「消化」（调用并返回结果，不调 next），其余放行。整个文件（含类型与 JSDoc）约 40 行，核心逻辑不到 10 行。这份源码经 redux-thunk 仓库 master 分支核实。

### 3.2 机制：action creator 返回函数 + 注入三参数

「thunk」的词源是把「参数与求时机分离」——普通 action creator 立即返回对象，thunk action creator 返回一个**函数**，把「该做什么」延迟到中间件执行时：

```js
// 同步派发普通对象：走到 reducer
store.dispatch({ type: 'todos/todoAdded', payload: text });

// 异步逻辑：dispatch 的是函数 → thunk 中间件消化并执行
const fetchUser = id => async (dispatch, getState, extra) => {
  dispatch({ type: 'user/fetchStarted', payload: id });       // ① 先派发同步标记
  try {
    const res = await api.fetchUser(id);                       // ② 执行副作用
    if (getState().user.currentId === id) {                    // ③ 能读最新 state：竞态守卫
      dispatch({ type: 'user/fetchSucceeded', payload: res });
    }
  } catch (e) {
    dispatch({ type: 'user/fetchFailed', payload: String(e) });
  }
  return res;                                                  // ④ 返回值回传给 dispatch 的调用方
};

const result = store.dispatch(fetchUser(42));   // result 是 ④ 的返回值（Promise）
```

注入的三个参数各司其职：

| 参数 | 来源（2.2/2.3 的机制） | 用途 |
| --- | --- | --- |
| `dispatch` | `middlewareAPI.dispatch`，闭包转发到**最终洋葱链** | 函数体内再 dispatch（包括另一个 thunk）都走完整链 |
| `getState` | `store.getState` 直接引用 | 读最新 state，做条件守卫、决策分支 |
| `extraArgument` | `withExtraArgument(api)` 创建时闭包捕获 | 依赖注入：把 api 客户端、router 等注入，便于测试替换 |

### 3.3 异步取数时序

```mermaid
sequenceDiagram
    participant C as 组件
    participant D as store.dispatch（链首）
    participant T as thunk 中间件
    participant F as thunk 函数体
    participant R as reducer

    C->>D: dispatch(fetchUser(42))
    D->>T: action 是函数？
    Note over T: 是 → 不调 next（action 被消化）
    T->>F: action(dispatch, getState, extraArg)
    F->>D: dispatch({type:'fetchStarted'})
    D->>R: 普通对象 → reducer 执行
    F->>F: await api.fetchUser(42)
    F->>D: dispatch({type:'fetchSucceeded', payload})
    D->>R: reducer 执行
    F-->>C: Promise resolve → dispatch 的返回值
```

### 3.4 适用与不适用：三个短板

**结论**：thunk 是「异步逻辑的默认起点」，但它的短板集中在三件事上，面试与选型都围绕它们展开。

| 短板 | 具体表现 | 补救手段 |
| --- | --- | --- |
| 竞态 | 函数体裸奔，没有内建的「取消上一个」；两个请求先后返回时慢者覆盖快者 | 手写 requestId 守卫 / AbortController（见第 6 章） |
| 取消 | 取消逻辑要与 fetch 库的 signal、组件卸载、路由跳转逐处手写缝合 | 同上；或换用有任务模型的方案 |
| 可测试性 | 副作用写在函数体内，单测要么 mock `dispatch/getState`，要么引入 redux-mock-store，断言的是「派发了什么」而非「逻辑分支对不对」 | 把业务逻辑抽成纯函数、thunk 只做编排；或换声明式方案 |

**适用边界**：编排简单（一两个请求 + 几个 dispatch）、团队熟悉 async/await 时，thunk 的直白就是最优解。RTK 官方风格指南对复杂场景的态度是「更重的编排需求才考虑 saga/observables」，并在文档中承认 thunk 与 listenerMiddleware 一样「you can do anything, with no guard rails」（第 5 章引用原文）。

### 3.5 redux-thunk 3.x、withExtraArgument 与 RTK 内建

- **版本**：3.1.0 为当前 npm latest（实测），peerDependencies `redux: ^5.0.0`；2.x 兼容 redux 4。3.x 无运行时依赖，仍是零成本引入。
- **withExtraArgument**：即工厂函数本身，注入后在每个 thunk 的第三个参数可取：

```js
import { withExtraArgument } from 'redux-thunk';
const api = createApiClient();
const store = createStore(reducer, applyMiddleware(withExtraArgument(api)));
// thunk 里：const fetchUser = () => async (dispatch, getState, api) => api.get('/user')
```

- **RTK 内建**：`configureStore` 默认中间件已包含 thunk，**不需要也不能**再手动 `applyMiddleware(thunk)`；`createAsyncThunk` 是 thunk 模式的标准化封装（自动生成 pending/fulfilled/rejected 三段 action、注入 `thunkAPI.signal` 支持取消），完整拆解见 [RTK 深度专题](redux-toolkit-deep-dive.md)。写裸 thunk 的理由只剩两个：维护 legacy redux 项目，或需要完全自由的编排。

---

## 4. redux-saga：声明式 effect、任务树与可测试性

### 4.1 effect 的指令语义：描述与执行分离

**结论**：saga 的所有 API（`take/fork/call/put/select/...`）都**不执行任何操作**，只返回一个普通 JS 对象（effect 描述）；真正的执行者是 saga middleware，它在 Generator 迭代过程中解释这些描述。官方 API 文档原文：「Each function below returns a plain JavaScript object and does not perform any execution... The middleware examines each Effect description and performs the appropriate action」。

为什么这样设计？因为 generator 函数可以在 `yield` 处暂停，middleware 拿到的不是「结果」而是「指令」——**指令可以直接被断言**（4.2），这是 saga 可测试性的全部来源。

| effect | 语义 | 阻塞性 |
| --- | --- | --- |
| `take(pattern)` | 等待下一个匹配的 action（一次性） | 阻塞 |
| `call(fn, ...args)` | 调用函数（异步），resolve 后继续 | 阻塞 |
| `fork(fn, ...args)` | 启动子任务，立即返回 Task 对象 | 非阻塞（attached，见 4.3） |
| `spawn(fn, ...args)` | 同 fork 但任务分离（detached），错误/取消互不影响 | 非阻塞 |
| `put(action)` | 向 store 派发 action（走完整中间件链） | 非阻塞（`put.resolve` 提供阻塞变体） |
| `select(selector)` | 读当前 state 的切片 | 非阻塞 |

一个最小的「监听 → 取数 → 写回」watcher：

```js
function* fetchUserSaga(action) {
  const user = yield call(api.fetchUser, action.payload);  // 描述「调用」，不执行
  yield put({ type: 'user/fetched', payload: user });      // 描述「派发」，不执行
}

function* userWatcher() {
  yield takeLatest('user/fetchRequested', fetchUserSaga);  // 声明监听规则
}
```

### 4.2 声明式可测试性：yield 出来的指令可以直接断言

**结论**：测试 saga 不需要 mock store、不需要跑 middleware，甚至不需要 await——迭代 generator、对每个 `yield` 出的 effect 对象做**同步断言**即可。

```js
// 生产代码（4.1 的 fetchUserSaga）
// 测试代码：纯同步、纯断言
const iter = fetchUserSaga({ payload: 42 });

let effect = iter.next().value;
expect(effect).toEqual(call(api.fetchUser, 42));   // ① 断言「发起了什么调用」

effect = iter.next(mockUser).value;                // ② 用 mock 结果恢复迭代
expect(effect).toEqual(put({ type: 'user/fetched', payload: mockUser }));
```

对比 3.4 的 thunk 测试短板：thunk 断言的是「dispatch 收到了什么」（需要替身），saga 断言的是「generator 产出了什么指令」（需要什么都不要）。代价也在这：effect 是**声明**，generator 迭代测试无法验证 middleware 解释执行的正确性（那是库的责任），且业务复杂后 effect 对象断言会很啰嗦——社区常用 redux-saga-test-plan 之类的辅助库把它压回去。

### 4.3 task 树与取消：fork 附着、cancel 触发 return、finally 收尾

**结论**：`fork` 出的任务**附着（attached）在父任务上**——父等子结束、错误与取消沿树向下传播；`spawn` 出的任务是 detached 的，与父完全独立。取消的机制是：`cancel(task)` 让 middleware 对底层 Generator 调用 `return()`——取消当前阻塞中的 effect 并跳入 `finally` 块（官方文档原文：「the middleware will invoke `return` on the underlying Generator object... Cancellation propagates downward to child sagas」）。

```js
function* uploadFlow(action) {
  try {
    const res = yield call(upload, action.payload);
    yield put(uploadSucceeded(res));
  } catch (e) {
    yield put(uploadFailed(String(e)));
  } finally {
    // 取消（cancel）或正常结束都会进入 finally；cancelled() 区分两者
    if (yield cancelled()) {
      yield call(abortUpload);        // 清理：中断上传请求、释放资源
    }
  }
}

// 取消的方式：fork 时持有 Task 句柄
const task = yield fork(uploadFlow, action);
yield cancel(task);                   // 返回值沿树取消 uploadFlow 及其全部子任务
```

这个「任务树 + 向下传播 + finally 收尾」的模型，是 saga 对比 thunk 最实质的增量：取消不再是手写 signal 缝合，而是运行时一等能力（代价是接受一整套 DSL，见 4.6）。

### 4.4 takeEvery / takeLatest / takeLeading：差异与低层实现

**结论**：三个高层 helper 都是「`take` + 组合原语」的语法糖，差异全在「新 action 到来时，上一个任务怎么办」。以下低层实现为官方 API 文档 Notes 原文：

```js
const takeEvery = (patternOrChannel, saga, ...args) => fork(function* () {
  while (true) {
    const action = yield take(patternOrChannel)
    yield fork(saga, ...args.concat(action))           // 并发：不取消前一个
  }
})

const takeLatest = (patternOrChannel, saga, ...args) => fork(function* () {
  let lastTask
  while (true) {
    const action = yield take(patternOrChannel)
    if (lastTask) {
      yield cancel(lastTask)                            // 后到者取消前者（已结束则是 no-op）
    }
    lastTask = yield fork(saga, ...args.concat(action))
  }
})

const takeLeading = (patternOrChannel, saga, ...args) => fork(function* () {
  while (true) {
    const action = yield take(patternOrChannel)
    yield call(saga, ...args.concat(action))            // 用阻塞的 call：跑完才恢复监听
  }
})
```

| helper | 新 action 到来时 | 并发数 | 典型场景 |
| --- | --- | --- | --- |
| `takeEvery` | 再 fork 一个，旧任务继续跑 | 无上限 | 日志埋点、每个事件都要处理的场景 |
| `takeLatest` | **cancel 旧任务**再 fork 新任务 | 恒为 1 | 搜索输入、列表筛选（竞态解法之一，见 6.2） |
| `takeLeading` | 旧任务运行期间**忽略**新 action | 恒为 1（阻塞监听） | 提交表单防重复点击 |

注意文档措辞的坑：takeEvery/takeLeading 文字里用「Spawns a saga」，但实现用的是 `fork`（attached）——三个 helper 都返回 Task，watcher 自身也可被 `cancel` 整体取消；另外若向 store 派发 `END` action，所有阻塞在 take 上的 saga 会被终止。

### 4.5 channel：middleware 拿不到的事件源与缓冲

**结论**：channel 解决两类 take 解决不了的问题。其一，**事件源不在 Redux 流里**——WebSocket 消息、定时器、DOM 事件没有经过 dispatch，`take` 永远等不到；`eventChannel` 把外部事件源包装成可 `take` 的订阅接口。其二，**action 到达速度与处理速度不匹配**——`actionChannel` 把匹配的 action 先缓冲起来，处理端按自己的节奏取出（takeEvery 是立即并发，channel 才能排队/节流）。

```js
function* watchSocket() {
  const chan = yield eventChannel(emitter => {
    socket.on('message', msg => emitter(msg));    // 外部事件 → channel
    return () => socket.off('message');           // 返回取消订阅函数
  });
  while (true) {
    const msg = yield take(chan);                 // 像 take action 一样 take 事件
    yield fork(handleMessage, msg);
  }
}
```

### 4.6 定位与代价：复杂编排才有价值

**结论**：redux-saga 当前 npm latest 为 1.6.0（实测），属于遗留维护状态，新项目已很少引入。RTK 官方对 saga 的定位表述（createListenerMiddleware 文档原文）：「middleware like sagas and observables that have both a heavy runtime bundle cost and a large conceptual overhead」。

| 收益 | 代价 |
| --- | --- |
| 声明式指令天然可单测（4.2） | 一套 DSL：effect API、阻塞表、任务树、channel，团队学习成本高 |
| 任务树 + 内建取消 + takeLatest 等竞态原语（4.3/4.4） | 运行时体积与心智负担；栈深、报错信息间接，排查体验差 |
| channel 接管非 Redux 事件源（4.5） | 简单异步用它是杀鸡用牛刀：一个 fetch + 两个 dispatch 也要 generator |

**何时仍值得**：长流程编排（多步骤、并行分支、互相取消、超时重试层叠）且已身处 legacy redux 技术栈时，saga 的任务模型仍是 JS 生态里表达力最强的方案之一；除此之外的场景，第 5 章的 listenerMiddleware 与第 6 章的竞态清单已覆盖大部分需求。生态演进史见 [生态与选型专题](ecosystem-evolution-and-selection.md)。

---

## 5. RTK createListenerMiddleware：官方推荐的 saga 替代

### 5.1 API 全景与注册方式

**结论**：`createListenerMiddleware` 是 RTK 内建的「响应式副作用」中间件：注册若干条「当某类 action（或状态变化）发生时执行 effect 回调」的规则。官方定位（文档原文）：「It's intended to be a lightweight alternative to more widely used Redux async middleware like sagas and observables... Conceptually, you can think of this as being similar to React's `useEffect` hook, except that it runs logic in response to Redux store updates」。

`createListenerMiddleware()` 返回四个成员（源码：`@reduxjs/toolkit/src/listenerMiddleware/index.ts#createListenerMiddleware`）：

| 成员 | 签名 | 说明 |
| --- | --- | --- |
| `middleware` | 标准 Redux 中间件 | 加入 configureStore 的 `middleware` 选项 |
| `startListening` | `startListening({ actionCreator / type / matcher / predicate, effect })` | 注册；幂等——同 type + 同 effect 的重复注册复用同一 entry |
| `stopListening` | `stopListening({ ...同上 })` → `boolean` | 注销；可带 `cancelActive: true` 同时取消运行中实例 |
| `clearListeners` | `clearListeners()` | 清空全部注册并取消所有运行中实例（测试场景常用） |

**注册位置**：官方文档明确建议 **prepend**：「Since the listener middleware can receive "add" and "remove" actions containing functions, this should normally be added as the first middleware in the chain so that it is before the serializability check middleware」——它自己的 add/remove action 里带函数，必须先于序列化检查中间件，否则开发期会被误报。

```js
const listenerMiddleware = createListenerMiddleware();

listenerMiddleware.startListening({
  actionCreator: todoAdded,
  effect: async (action, listenerApi) => {
    listenerApi.cancelActiveListeners();            // 只保留最新实例（见 5.4）
    const { data } = await listenerApi.dispatch(fetchTodos());
    listenerApi.dispatch(saveTodos(data));
  },
});

export const store = configureStore({
  reducer,
  middleware: getDefaultMiddleware => getDefaultMiddleware().prepend(listenerMiddleware.middleware),
});
```

### 5.2 predicate 与 effect：匹配方式与执行时序

**结论**：匹配支持四种方式（源码 `getListenerEntryPropsFrom`：`type` / `actionCreator` / `matcher` / `predicate`，四选一否则抛错）；effect 回调在 **reducer 之后**被触发——middleware 先 `next(action)` 让 state 落地，再遍历命中项通知。这决定了 effect 里 `getState()` 读到的是**本次 action 之后的 state**。

```mermaid
flowchart TB
    A["任意 dispatch(action)"] --> B["listenerMiddleware（链首）"]
    B --> C["next(action)：reducer 先执行<br/>state 先落地"]
    C --> D{"快照预过滤：<br/>types 命中 or anyType？"}
    D -->|"否"| E["直接返回"]
    D -->|"是"| F["遍历命中 entry：<br/>predicate(action, currentState, originalState)"]
    F -->|"true"| G["notifyListener：async effect 启动<br/>（同步启动到首个 await，不 await）"]
    F -->|"false"| E
```

源码细节（v2.16.0 实读）：

- **predicate 三参数**：`predicate(action, currentState, originalState)`——`originalState` 是 `next(action)` **之前**的快照，因此可以写「值从 X 变成 Y 才触发」的响应式规则。
- **getOriginalState 有同步限制**：仅在 dispatch 调用同步阶段可用，异步取用会抛 `getOriginalState can only be called synchronously`（内部在 `finally` 中置哨兵值使异步调用失效）。
- **性能预过滤**：注册快照把纯字符串 `type` 的 entry 收进 Set 按 `action.type` O(1) 预筛，`matcher`/`predicate` 型 entry 则置 `anyType = true` 强制全量遍历——高频 action 场景优先用 `actionCreator`/`type` 注册。
- **错误处理**：effect 或 predicate 抛错交由 `onError` 处理（`errorInfo.raisedBy` 为 `'effect' | 'predicate' | 'fork'`），**取消类错误（`TaskAbortError`）被静默吞掉**；默认 handler 是 `console.error`。

### 5.3 effect 回调拿到的 listenerApi

| 成员 | 说明 |
| --- | --- |
| `dispatch` / `getState` | 标准 API；dispatch 走完整中间件链 |
| `getOriginalState` | 本次 action 之前的 state 快照；**只能同步调用**（5.2） |
| `take(predicate, { timeout, checkCurrent? })` | 等待下一个匹配 action；支持超时与「先比对当前 state」 |
| `condition(predicate, timeoutOrOptions?)` | take 的布尔版：resolve true/false |
| `delay(ms)` / `pause(signalPromise)` | 取消感知的延时与挂起 |
| `fork({ fn, args, autoJoin })` | 启动子任务，子 AbortController 随父 signal 联动中断 |
| `cancelActiveListeners()` / `cancel()` / `throwIfCancelled()` | 取消语义，见 5.4 |
| `unsubscribe()` / `subscribe()` | effect 内动态注销/重新挂回自身 |
| `signal` | 本次 effect 实例的 AbortSignal |
| `extra` | createListenerMiddleware({ extra }) 注入的依赖 |

### 5.4 取消 active listener：语义与「取消感知」边界

**结论**：`cancelActiveListeners()` 取消的是**同一条 listener 的其他运行中实例**、保留当前实例（源码：遍历 `entry.pending` 中除自身外的 AbortController，逐一 `abort(listenerCancelled)`）。官方文档原文：「cancels all other running instances of this same listener *except* for the one that made this call」。两个关键边界：

1. **取消只对「取消感知」的挂起点生效**——官方原文明确：cancellation will only have a meaningful effect if the other instances are paused using one of the cancellation-aware APIs like `take/pause/delay`。effect 若在裸跑 `await fetch()`（未接 `signal`），abort 之后函数体照旧执行完，只是下一次挂起点会抛 `TaskAbortError`。
2. **取消不算错误**——`TaskAbortError` 不进 `onError`，被 middleware 静默吞掉；effect 内可用 `throwIfCancelled()` 主动把 abort 转成异常提前退出。

拿它实现 takeLatest/防抖是官方示例的原样复刻（文档注释：「This is also basically identical to `takeLatest`」）：

```js
listenerMiddleware.startListening({
  actionCreator: searchQueryChanged,
  effect: async (action, listenerApi) => {
    listenerApi.cancelActiveListeners();   // 新输入 → 取消上一个实例
    await listenerApi.delay(400);          // 取消感知的防抖：被打断则抛 TaskAbortError
    await listenerApi.dispatch(fetchResults(action.payload));
  },
});
```

### 5.5 与 thunk 的分工：「触发后续动作」vs「异步取数」

**结论**：listenerMiddleware 与 thunk 心智复杂度相当（官方原文：「Like thunks, it provides you with a basic set of primitives... and gives you freedom to write any sync or async logic you want. This is both a strength (you can do anything!) and a weakness (you can do anything, with no guard rails!)」），分工按「副作用由谁触发」划分：

| | thunk | listenerMiddleware |
| --- | --- | --- |
| 触发方式 | **显式**：代码里手动 `dispatch(thunk)` | **响应式**：action/state 变化自动触发 |
| 典型场景 | 按钮点击 → 请求 → 写回（异步取数） | 登录成功 → 刷新购物车；某字段变化 → 联动校验；localStorage 同步（触发后续动作） |
| 竞态/取消 | 手写（第 6 章） | cancelActiveListeners + 取消感知 API 内建 |
| 官方建议 | 交互发起的取数；更推荐 `createAsyncThunk` 或直接 RTK Query | 文档对数据获取的表述是软性建议：「we would recommend use of RTK Query for any meaningful data fetching behavior」 |

### 5.6 三大方案全维度对比

| 维度 | redux-thunk（3.1.0） | redux-saga（1.6.0） | createListenerMiddleware（RTK 2.16.0） |
| --- | --- | --- | --- |
| 形态 | action creator 返回函数 | Generator + effect DSL | action/state 监听 + async effect 回调 |
| 触发模型 | 显式调用（命令式） | 声明监听规则（响应式） | 声明监听规则（响应式） |
| 取消/竞态 | 全手写 | 任务树内建，原语最全 | cancelActiveListeners + signal，够日常 |
| 可测试性 | 弱（mock dispatch/getState） | 强（指令对象断言） | 中（官方提供中间件实例 + mock store 测试模式） |
| 学习成本 | 最低（就是 async/await） | 最高（DSL + 阻塞表 + 任务树） | 低（useEffect 类比） |
| 运行时开销 | 约 0（一个 typeof 判断） | 重（Generator 运行时） | 轻（一个 Map + async 回调） |
| RTK 集成 | 默认内建 | 不涉及，独立包 | 内建，官方 saga 替代 |
| 适用 | 简单编排、交互发起的取数 | legacy 复杂长流程编排 | 响应式联动、防抖防重、跨模块联动 |
| 2026 新项目定位 | 默认起点 | 遗留维护，新项目少上 | 响应式副作用的官方推荐 |

**选型一句话**：交互发起的取数交给 thunk/createAsyncThunk/RTK Query；「A 发生所以要 B」的联动交给 listenerMiddleware；只有 legacy 复杂编排才考虑 saga。三条线都不该做的事（把 server state 当 client state 管）见 [RTK Query 与服务端状态专题](rtk-query-and-server-state.md)。

---

## 6. 竞态治理专题：慢响应覆盖新响应怎么破

### 6.1 问题定义

**结论**：竞态的经典形态是「用户快速操作两次，慢的旧响应后到，覆盖了新的响应」——state 最终与最新输入不一致，且毫无报错。它是任何「异步结果写回 store」方案（thunk、saga、listener）都必须回答的问题，与框架无关。

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as 组件（dispatch fetchList）
    participant S as store（list 切片）
    participant API as 服务端

    U->>C: 输入 "a" → 请求 A（耗时 2s）
    C->>S: dispatch(fetchList("a")) → list = loading
    U->>C: 改成 "ab" → 请求 B（耗时 0.5s）
    C->>S: dispatch(fetchList("ab"))
    S->>API: B 先返回
    API-->>S: list = "ab 的结果" ✅
    API-->>S: A 后返回 → list = "a 的结果" ❌ 覆盖新数据
```

### 6.2 四种解法

**① requestId 守卫（纯逻辑层，任何方案通用）**：每次发起记一个自增/闭包 id，写回前比对「自己是不是最新一次」：

```js
let latestId = 0;
const fetchList = q => async dispatch => {
  const id = ++latestId;                      // 发起时领取序号
  const res = await api.fetchList(q);
  if (id === latestId) {                      // 写回时验证自己仍是最新
    dispatch(listLoaded(res));
  }
};
```

**② AbortController / signal（传输层真取消）**：从物理上终止在途请求，还省流量与连接；thunk 场景下 `createAsyncThunk` 已把 signal 塞进 `thunkAPI`，配 `condition` 可顺带防重：

```js
const fetchList = createAsyncThunk('list/fetch', async (q, { signal }) => {
  return api.fetchList(q, { signal });        // signal 传给 fetch/axios，abort 时请求真断
});
// 组件里：dispatch(fetchList(q)) 返回 Promise，可 .abort('原因')；
// 被 abort 的实例会派发 rejected，meta.condition / error.name 可识别。
```

**③ saga takeLatest（任务层取消）**：4.4 的低层实现就是答案——`cancel(lastTask)` 沿任务树向下传播，generator 跳入 finally 清理（需要 saga 运行时）。

**④ listenerMiddleware cancelActiveListeners（实例层取消）**：5.4 的官方模式——新实例启动时取消同 listener 的旧实例；配合 `delay` 即防抖 + takeLatest 二合一（需要 RTK）。

### 6.3 对比表：取消力度、依赖与成本

| 方案 | 取消层次 | 慢响应是否真的不再写回 | 额外依赖 | 成本与注意点 |
| --- | --- | --- | --- | --- |
| requestId 守卫 | 逻辑层（仅忽略结果） | 不取消，只是**丢弃**写回 | 无 | 零依赖最通用；请求资源照常消耗；守卫变量要放对作用域（模块级/实例级） |
| AbortController/signal | 传输层（真终止） | 是，且请求中断 | fetch 原生/axios 适配 | 取消后要处理 `AbortError` 分支；createAsyncThunk 的 rejected 语义要分辨 |
| saga takeLatest | 任务层（generator 中断） | 是（finally 可清理） | saga 运行时 | 需要 saga 心智；清理逻辑写在 finally + cancelled() |
| listener cancelActiveListeners | 实例层（abort signal） | 是（前提：挂起点取消感知 + signal 接入请求） | RTK | 裸 `await fetch()` 不接 signal 时取消不生效（5.4 边界 1） |
| RTK Query / TanStack Query | 缓存条目层（框架保证） | 是（同 key 请求由库治理） | 对应库 | 主动放弃手写这一层——server state 竞态是缓存语义的一部分 |

**选型顺序建议**：能上 RTK Query/TanStack Query 的场景优先上库（见 [RTK Query 与服务端状态专题](rtk-query-and-server-state.md)）；手写场景默认「requestId 守卫（必做兜底）+ signal（可真取消时加）」；saga/listener 的取消原语只有当你已身处对应运行时时才作为首选。

---

## 7. 高频追问集

**Q1：中间件顺序对行为有什么影响？logger 放外层还是内层？thunk 必须放最外吗？**
期望答案：`applyMiddleware(a, b, c)` 组装成 `a(b(c(store.dispatch)))`——**数组第一个在最外层、最先看到 action**，最后一个的 next 是真实 dispatch。顺序只影响「各层能看到/改到什么」：logger 放 thunk 外层会打印函数 action（日志噪音），放内层只见对象 action（日志干净）；thunk 不强制最外层也能工作——它注入的 dispatch 是 `middlewareAPI.dispatch`，闭包转发到**最终合成 dispatch**（2.2），与其自身位置无关。但惯例 thunk 放最外：尽早分流函数 action、让后续观察类中间件只处理真实对象。真正的约束在 enhancer 层：applyMiddleware 必须是第一个 enhancer（2.5）。

**Q2：thunk 里能 dispatch 另一个 thunk 吗？**
期望答案：能。thunk 函数体拿到的 dispatch 不是原始 `store.dispatch`，而是闭包转发到洋葱链首的 `middlewareAPI.dispatch`（2.2）——再 dispatch 任何东西（包括函数）都会重新走完整链，thunk 中间件自然能接住嵌套的函数。同理 thunk 里 dispatch 的普通对象也会经过链上所有观察类中间件（logger 能看到）。

**Q3：saga 为什么可测试？**
期望答案：执行与描述分离——`call/put` 等 effect 工厂只返回普通 JS 对象，真正执行的是 middleware。测试时手动迭代 generator，对 `yield` 出的指令对象做同步断言、用 mock 值 `next(result)` 恢复迭代，全程无需 mock store、无需真实运行副作用（4.2）。这是用「声明式 DSL」换来的结构性收益，也是 saga 相对 thunk 最站得住脚的优势。

**Q4：中间件能改 action 吗？**
期望答案：能——`next(newAction)` 传改写后的对象，内层与 reducer 收到的就是改写后的版本（1.3）；常见如打时间戳、规范化 payload。边界：改写只对**下游**可见，外层看到的仍是原始入参；返回值要照常 `return next(...)` 回传；链上若有序列化检查中间件（RTK 默认），改出非可序列化字段会被开发期警告。

**Q5：`next(action)` 忘了调用会怎样？**
期望答案：action 在该层被「消化」——链上所有内层收不到，reducer 不执行、state 不更新、DevTools 不记录，且 `next` 的返回值 undefined 会沿链回传（外层 `dispatch` 拿到 undefined）。这是双刃剑：thunk 对函数 action 不调 next 正是合法设计（3.1）；观察类中间件忘了调 next 则是事故，logger 模板里必须 `return next(action)`。

**Q6：thunk 和 listenerMiddleware 都能写副作用，怎么分工？**
期望答案：按触发方式分——thunk 是**命令式**（代码显式 dispatch 发起，典型是「点击按钮取数」），listener 是**响应式**（监听 action/state 变化自动执行，典型是「登录成功后刷新购物车」这类 A 发生就要 B 的联动）。数据获取官方更推荐 createAsyncThunk/RTK Query；listenerMiddleware 的取消原语适合防抖防重场景（5.5）。

**Q7：applyMiddleware 里的 dispatch 为什么要用箭头函数包装？写成 `dispatch: store.dispatch` 会怎样？**
期望答案：闭包捕获的是变量而非值——箭头函数转发到 `let dispatch` 这个变量槽，组装完成后所有中间件注入的 dispatch 都指向最终洋葱链；若直接引用 `store.dispatch`，thunk 函数体里 dispatch 函数会被原始实现吞掉（原始 dispatch 只认 plain object），嵌套 thunk 失效（2.2）。这是「先 map 再 compose 赋值」两段式设计成立的前提。

**Q8：`dispatch(thunk)` 的返回值是什么？为什么 `await dispatch(fetchUser())` 能拿到数据？**
期望答案：thunk 中间件对函数 action `return action(dispatch, getState, extra)`——thunk 函数体的返回值经 `next` 链原样回传，成为 dispatch 的返回值（2.4）。thunk 里返回 Promise 即可 `await`；`createAsyncThunk` 返回 resolve 为 payload 的 Promise，配 `.unwrap()` 在失败时抛出原始错误。

---

## 8. 参考资料

**官方文档**

- Redux · applyMiddleware API（顺序与 enhancer 位置表述出处）：<https://redux.js.org/api/applymiddleware>
- Redux · Middleware 历史与设计深度文：<https://redux.js.org/understanding/history-and-design/middleware>
- Redux · compose API：<https://redux.js.org/api/compose>
- Redux · Writing Custom Middleware（签名与惯用法）：<https://redux.js.org/tutorials/fundamentals/part-4-store>
- redux-thunk 仓库与 withExtraArgument：<https://github.com/reduxjs/redux-thunk>
- redux-saga 官方文档（effect 语义、三个 take helper 低层实现、取消机制引文出处）：<https://redux-saga.js.org/docs/api/>
- Redux Toolkit · createListenerMiddleware（定位表述、prepend 建议、cancelActiveListeners 与防抖示例出处）：<https://redux.js.org/toolkit/api/createListenerMiddleware>
- Redux Toolkit · createAsyncThunk（signal/abort 语义）：<https://redux.js.org/toolkit/api/createAsyncThunk>

**源码锚点**（均经仓库 tag/分支实读核实）

- `redux/src/applyMiddleware.ts#applyMiddleware`（v5.0.1：middlewareAPI 闭包转发、chain 组装、占位 dispatch 报错）
- `redux/src/compose.ts#compose`（v5.0.1：`reduce((a, b) => (...args) => a(b(...args)))`，右向左组合）
- `redux-thunk/src/index.ts#createThunkMiddleware`（3.1.0：typeof 分流 + 三参数注入；`withExtraArgument` 即工厂本体）
- `@reduxjs/toolkit/src/listenerMiddleware/index.ts#createListenerMiddleware`（v2.16.0：四成员返回、`getListenerEntryPropsFrom` 四种匹配、`next(action)` 先行、`predicate(action, currentState, originalState)`、`TaskAbortError` 静默、abort reason 常量 `listenerCancelled/listenerCompleted/taskCancelled/taskCompleted`）
- `@reduxjs/toolkit/src/createAsyncThunk.ts`（thunkAPI.signal 与 abort；标准文档行为，源码未逐行实读）
- `redux-saga` 低层实现取自官方 API 文档 Notes（`takeEvery/takeLatest/takeLeading` 的 `take + fork/call` 组合）

**兄弟专题**

- [Redux 常见面试题总结](summary.md) · [核心原理与 Store](core-principles-and-store.md) · [react-redux 绑定机制](react-redux-binding.md) · [RTK 深度解析](redux-toolkit-deep-dive.md) · [RTK Query 与服务端状态](rtk-query-and-server-state.md) · [生态演进与选型](ecosystem-evolution-and-selection.md) · [React 状态管理与选型](../react/state-management.md)

---

## 附：一页速记

**中间件模型**
1. reducer 必须纯 → 副作用住中间件；中间件 = 对 dispatch 的多层包装，`applyMiddleware` 用 compose 把 `[a, b, c]` 组成 `a(b(c(store.dispatch)))`。
2. action 两种去向：`next(action)` 放行（可改写），不调 next 即消化（thunk 对函数 action 正是如此）。
3. middlewareAPI.dispatch 是闭包转发——组装后指向最终洋葱链，所以 thunk 里能再 dispatch thunk；getState 直接引用无需包装。
4. compose 右向左：数组第一个中间件最外层、最先见 action；next 的返回值沿链回传——thunk 返回 Promise，`await dispatch(thunk)` 可行。
5. applyMiddleware 必须是第一个 store enhancer（在 devtools 之前），否则 DevTools 看不到中间件产出的 action。

**三个方案**
6. thunk：一个 typeof 判断 + 注入 `(dispatch, getState, extraArg)`；直白但竞态/取消/可测试性靠手写；3.1.0 要求 redux ^5；RTK 默认内建。
7. saga：effect 是纯描述对象、middleware 解释执行 → 指令可同步断言（可测试性来源）；fork 附着任务树、cancel 调 generator 的 return 进 finally、取消向下传播；takeLatest = cancel + fork，takeLeading 用阻塞的 call；1.6.0 遗留维护。
8. listenerMiddleware（RTK 内建）：reducer 先跑再通知；predicate(action, currentState, originalState)；cancelActiveListeners 只取消同 listener 其他实例且只对取消感知挂起点生效；建议 prepend；官方 saga 轻量替代。
9. 分工：命令式取数 → thunk/createAsyncThunk/RTK Query；响应式联动 → listenerMiddleware；复杂 legacy 编排 → 才考虑 saga。

**竞态治理**
10. 慢响应覆盖新响应的四级解法：requestId 守卫（逻辑层，必做兜底）→ AbortController/signal（传输层真取消）→ saga takeLatest（任务层）→ listener cancelActiveListeners（实例层）；server state 场景直接交给 RTK Query/TanStack Query 的缓存条目治理。
11. 取消的坑：abort 只对「取消感知」挂起点（signal/delay/take/pause）生效，裸 `await fetch()` 不接 signal 时取消不生效；取消类错误（TaskAbortError）不算错误、不进 onError。

**一句话**
> 中间件的一切问题都能还原成三个字：包装链——谁在最外层看到什么、next 调没调、返回值怎么回传；副作用方案的演进（thunk → saga → listenerMiddleware）则是同一道题的三种答案：直白、表达力、轻量响应式。
