# RTK Query 详解：数据获取、缓存失效与 server state

> 一句话概括：RTK Query 是 Redux Toolkit 内建的「请求/缓存库」——它替你接管 server state 的过期、去重、失效、重试、竞态五件事；
> 本文按「定位心智 → endpoint 与自动 hooks → 缓存生命周期 → tag 失效体系 → 乐观更新 → 请求层工程 → 与 TanStack Query 取舍」讲清每个机制的源码依据、边界与代价。

预计阅读时间：大约 65 分钟

所属主题：[Redux 常见面试题总结](summary.md)

本文以 **@reduxjs/toolkit 2.16.0**（2026-11 实测 npm latest；RTK Query 随 RTK 主包分发，hooks 走 `@reduxjs/toolkit/query/react` 入口）为基线，react-redux 9.3.1、React 19.3（React 主题统一基线）。源码锚点均对照 2.16.0 包内 sourcemap 的 `src/query/**` 实际路径核实；版本差异单独注明。官方文档域名已从 `redux-toolkit.js.org` 迁至 `redux.js.org/toolkit/`（旧域名 301 重定向），本文参考资料一律用新域名。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.2、4.2、8 | createApi 长什么样、hooks 怎么用、布尔字段什么意思、列表-详情联动 |
| 中级（1~3 年） | 全部，重点 2.3~2.4、3、4.1、4.3、6.1~6.2 | data/currentData 区别、订阅计数、keepUnusedDataFor、tag 形态、401 刷新 |
| 高级（3 年+） | 3.2~3.4、4.3~4.4、5、6.3~6.4、8 | 缓存回收时序、invalidationBehavior、undo patch 边界、streaming updates、codegen |
| 选型/架构 | 1.1、4.4、6.4、7、8 | 为什么不用 thunk 手写缓存、RTK Query vs TanStack Query 的 Redux 视角账 |

目录：

1. 定位与心智：RTK Query 是请求/缓存库，不是状态管理
2. endpoint 与自动 hooks：定义一次，拿到全套生命周期
3. 缓存生命周期：订阅计数与 keepUnusedDataFor
4. tag 失效体系：providesTags / invalidatesTags
5. 乐观更新与 mutation 生命周期
6. 请求层工程：fetchBaseQuery、401 刷新、retry 与 codegen
7. 与 TanStack Query 的取舍
8. 高频追问集
9. 参考资料

---

## 1. 定位与心智：RTK Query 是请求/缓存库，不是状态管理

### 1.1 它管的是缓存语义，reducer 管不了这些

**结论**：RTK Query 的正确心智是「跑在 Redux store 上的请求/缓存库」——它确实往 store 里塞了一个 slice（默认 `reducerPath: 'api'`），但这个 slice 存的是**带元信息的缓存条目**（时间戳、请求状态、tag 索引、订阅计数），不是你声明的业务状态。把「RTK Query = 状态管理的新写法」当成心智，会答错面试里「Redux 和 RTK Query 什么关系」的问题。

[React 状态管理专题](../react/state-management.md) 6.1 论证过一个结论，这里一句话引用：server state 是远程数据的缓存副本，天然需要**过期、去重、失效、重试、竞态**这五件事——这是缓存语义，reducer 的单向数据流一个都不提供，手写等于实现一个简陋缓存系统。RTK Query 就是把五件事做成产品的那一层：

| 手写进 slice | RTK Query 给的 |
| --- | --- |
| `loading` 布尔满天飞、每个请求写一遍 | 每个 endpoint 自动生成 hooks，自带完整状态机 |
| 两个组件同参数请求发两次 | 同 endpoint + 序列化参数共享一条缓存条目，自动去重 |
| 改完不知道该刷新哪些数据 | `providesTags`/`invalidatesTags` 声明依赖，自动重取 |
| 切标签页要不要刷新？ | `refetchOnFocus`（配合 `setupListeners`） |
| 慢请求覆盖快请求 | 内建竞态处理（后发先至，过期响应丢弃） |

**边界与代价**：RTK Query 的缓存住在 Redux store 里，所以它继承了 Redux 的纪律——**同样要求每请求 store 隔离**（SSR 下模块级 store 跨请求泄漏用户数据，与 [React 状态管理专题](../react/state-management.md) 7.2 的规则同一条）；同时它不覆盖 RSC 场景（服务端组件直接 `await` 取数，不需要任何客户端缓存库，见 7）。

### 1.2 createApi 的结构：五个关键声明

**机制**：`createApi` 一个调用生成完整的 api 对象——reducer、middleware、endpoint 定义与 hooks 全在里面，没有第二处装配点：

```tsx
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const api = createApi({
  reducerPath: 'api',                    // store 中的 slice 名，默认就是 'api'
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),  // 唯一的请求层出口（见第 6 章）
  tagTypes: ['Post', 'User'],            // 声明 tag 类型的全集，tag 必须出自这里
  extractRehydrationInfo: (action) =>    // SSR 注水：识别注水 action，还原缓存
    action.type === 'HYDRATE' ? action.payload.api : undefined,
  endpoints: (builder) => ({
    getPosts: builder.query<Post[], void>({
      query: () => 'posts',
      providesTags: ['Post'],
    }),
    addPost: builder.mutation<Post, NewPost>({
      query: (body) => ({ url: 'posts', method: 'POST', body }),
      invalidatesTags: ['Post'],
    }),
  }),
});

// 装配：configureStore 的 reducer 与 middleware 都要接
export const store = configureStore({
  reducer: { [api.reducerPath]: api.reducer },
  middleware: (getDefault) => getDefault().concat(api.middleware),
});
```

| 声明 | 作用 | 忘写的后果 |
| --- | --- | --- |
| `baseQuery` | 所有请求的统一出口（fetch 封装/自定义），第 6 章的 re-auth、retry 都在它上面包装 | 必填，缺了直接报错 |
| `tagTypes` | tag 类型全集，`providesTags`/`invalidatesTags` 只能引用这里的名字 | TS 层直接约束，写错编译报错 |
| `endpoints` | query（读）/ mutation（写）定义，hook 名由 `get` + endpoint 名首字母大写生成 | — |
| `reducerPath` | 缓存 slice 在 store 里的位置，默认 `'api'` | 多 api 实例共存时必须各自唯一 |
| `extractRehydrationInfo` | 从注水 action 还原缓存，SSR/hydration 用 | SSR 下客户端会二次请求 |

**默认值账**（实测源码 `@reduxjs/toolkit/src/query/createApi.ts#buildCreateApi`，2.16.0 的 `optionsWithDefaults`）：`reducerPath: 'api'`、`keepUnusedDataFor: 60`（秒）、`refetchOnMountOrArgChange: false`、`refetchOnFocus: false`、`refetchOnReconnect: false`、`invalidationBehavior: 'delayed'`。面试里说「缓存默认留 60 秒」「焦点刷新默认关闭」出处就在这。

### 1.3 最小闭环：从定义到组件

```tsx
function PostList() {
  // hook 自动生成：useGetPostsQuery = 'use' + 'GetPosts' + 'Query'
  const { data: posts, isLoading, isError } = api.useGetPostsQuery();
  if (isLoading) return <Spinner />;
  if (isError) return <ErrorView />;
  return <ul>{posts?.map((p) => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

**追问**：为什么说「RTK Query 不消灭 Redux，而是扩展 Redux」？它的缓存是 store 的一个 slice，action（`api/executeQuery/fulfilled` 之类）照常进 DevTools、tag 失效逻辑照常走 middleware——所以 DevTools 里能看到每一次缓存变化（对比 TanStack Query 的独立缓存见第 7 章）。它和普通 slice 是**同一棵树上的邻居**，互不排斥（Q5）。

---

## 2. endpoint 与自动 hooks：定义一次，拿到全套生命周期

### 2.1 query / mutation 的定义与 hook 生成规则

**结论**：query/mutation 定义的是「参数 → 请求描述」的纯映射，外加可选的数据整形与 tag 声明；hook 名、thunk、selector、缓存 key 全部按约定派生，没有手写胶水层。

```tsx
endpoints: (builder) => ({
  // query：读。arg 是缓存 key 的原料（序列化后决定共享哪条缓存）
  getPost: builder.query<Post, { id: string }>({
    query: ({ id }) => `posts/${id}`,
    transformResponse: (res: { data: Post }) => res.data,        // 只取业务字段
    transformErrorResponse: (res, meta) => (res as ApiError).message,
    providesTags: (_result, _error, { id }) => [{ type: 'Post', id }],
  }),
  // mutation：写。hook 返回 [trigger, result] 二元组，trigger 手动调用
  updatePost: builder.mutation<Post, Partial<Post> & { id: string }>({
    query: ({ id, ...patch }) => ({ url: `posts/${id}`, method: 'PATCH', body: patch }),
    invalidatesTags: (_r, _e, { id }) => [{ type: 'Post', id }],
  }),
});

// 组件侧
const { data: post } = api.useGetPostQuery({ id: '1' });       // 挂载即请求
const [updatePost, { isLoading: saving }] = api.useUpdatePostMutation();
updatePost({ id: '1', title: '新标题' });                       // 手动触发
```

**机制**：同一参数挂载即请求、N 个组件共享（3.1）；`skip: true` 条件请求；`useLazyGetPostQuery()` 返回 `[trigger, result, lastArg]`，由事件触发而非挂载触发；`api.prefetch('getPost', arg)` 在不渲染组件时预热缓存。

**边界与代价**：`query(arg)` 必须是纯映射——参数里藏非序列化值（函数、类实例）会让缓存 key 不稳定，表现为「永远不命中缓存」；参数变化 = 换一条缓存条目（`data` 仍尽量持有旧参数数据，见 2.2 的 `currentData`）。

### 2.2 useQuery 返回值全景：布尔字段语义表

**结论**：`useGetPostsQuery` 返回对象里的布尔字段不是可随意组合的独立开关，而是一个**五态状态机**（`uninitialized / pending / fulfilled / rejected` 加在途细分）的投影。高频考点是 `isLoading` 与 `isFetching` 的区别——**`isLoading` 只在「还没有数据」的在途阶段为 true，后台重取（有旧数据垫底）只置 `isFetching`**。

官方类型注释给出的精确语义（`@reduxjs/toolkit/dist/query/react/index.d.ts`，2.16.0）：

| 字段 | 语义 | 典型 UI |
| --- | --- | --- |
| `isUninitialized` | 查询尚未开始（如 skip 状态） | 什么都不显示 |
| `isLoading` | 在途且**还没有数据**：首次请求，或错误后无数据的重取 | 骨架屏/Spinner |
| `isFetching` | 在途，**可能有上次的数据垫底**（后台重取、轮询、失效重取） | 数据上的小角标刷新 |
| `isSuccess` / `isError` | 已有成功结果 / 处于错误态 | 正文 / 错误条 |
| `data` | 尽量持有数据——参数切换的瞬间仍保留**上一个参数**的数据 | 避免切换时闪空 |
| `currentData` | 只在「数据属于**当前参数**」时有值，否则 undefined | 需要严格区分参数时用 |
| `error` | `rejected` 态的错误对象（baseQuery 返回的 error 形态） | — |
| `refetch` | 手动重取当前缓存条目 | 「刷新」按钮 |

```tsx
// 列表筛选切换时：data 一直是「上次成功的数据」，currentData 只在参数对上时才有值
const { data, currentData, isFetching } = api.useGetPostsQuery({ page });
// page 1 → 2 瞬间：data = page1 的数据（不闪空），currentData = undefined，
// isFetching = true，isLoading = false（有旧数据，不算首载）
```

**机制**（源码级）：`isLoading` 等布尔由状态机函数派生——`@reduxjs/toolkit/src/query/core/apiState.ts#getRequestStatusFlags` 里 `isLoading: status === 'pending'`；而重取已 fulfilled 的条目时 `status` 保持 `'fulfilled'`，所以 `isLoading` 不再变 true，`isFetching` 由 hook 层另行推导（`@reduxjs/toolkit/src/query/core/buildHooks.ts`）。hook 层还有一个补丁：状态尚未落库的「刚发起」瞬间，uninitialized 条目被映射为 `isFetching: true, isLoading: data === undefined`，保证发起瞬间不会闪出「未开始」。

**边界与代价**：组件只解构了 `{ data }`，但**这些布尔全部参与订阅判断**——hook 默认订阅整个结果对象。只要布尔有变化（比如轮询每次置位 `isFetching`），组件就会重渲染。UI 不需要刷新角标时，用 `selectFromResult` 收窄订阅（详见 [性能与规范化专题](performance-and-normalization.md)）：

```tsx
const { data } = api.useGetPostsQuery({ page }, {
  selectFromResult: ({ data }) => ({ data }),   // 只订阅 data，布尔变化不再触发渲染
});
```

**追问**：`isLoading` 和 `isPending` 什么关系？hook 结果上没有 `isPending`，`pending` 是缓存条目 `status` 的枚举值之一（`QueryStatus`），`isLoading` 是它的 hook 层投影——「status 是 pending」与「isLoading 为 true」在 hook 结果上语义一致。

### 2.3 transformResponse / transformErrorResponse

**结论**：`transformResponse` 是**缓存入库前的最后一站**——进缓存的就是它的返回值，`data` 的形态由它决定；因此它必须只做纯转换（挑字段、拍平），不做需要上下文的逻辑（依赖别条缓存的合并请放到 `selectFromResult` 或派生 selector）。

```tsx
getPost: builder.query<Post[], { page: number }>({
  query: ({ page }) => `posts?page=${page}`,
  transformResponse: (res: ApiEnvelope<Post[]>) => res.items,   // 缓存里存 Post[]
  transformErrorResponse: (res) => ({ code: res.status, msg: res.data?.message }),
}),
```

**边界与代价**：两个坑——(1) 乐观更新用 `updateQueryData` 的 updater 直接操作**入库后的形态**，transformResponse 改了结构，updater 也要跟着改；(2) `transformResponse` 抛异常不会变成网络错误，会以序列化错误进 `error`，需要 `transformErrorResponse` 时注意两者类型不同。

### 2.4 skipToken 与条件请求

```tsx
import { skipToken } from '@reduxjs/toolkit/query/react';

const { data } = api.useGetPostQuery(id ? { id } : skipToken);  // skipToken：不发请求
// 等价于旧写法 useGetPostQuery({ id }, { skip: !id })
```

**机制**：`skipToken`（`@reduxjs/toolkit/src/query/utils/skipToken.ts`）作为参数传入时 hook 不发起请求、返回 uninitialized；好处是「参数整个换成 skipToken」比「skip 布尔」更不容易写出参数与 skip 不同步的 bug（例如 skip 为 false 时参数还是旧的 undefined）。

---

## 3. 缓存生命周期：订阅计数与 keepUnusedDataFor

### 3.1 一条缓存条目的生命周期

**结论**：缓存条目按「endpoint 名 + 序列化后的参数」为 key 唯一；**第一个订阅者出现时创建、发起请求；最后一个订阅者退订后开始计时，`keepUnusedDataFor`（默认 60 秒）到期才真正移除**。期间任何新订阅者直接复用条目——这就是「多组件同参数只发一次请求」的全部机制。

**机制**：

1. **缓存 key**：`serializeQueryArgs` 默认把 endpoint 名与参数序列化成稳定字符串（对象按 key 排序拼接），所以 `{ id: '1' }` 与 `{ id: '1' }` 共享条目；可以覆盖序列化规则（如把 URL 状态排除在 key 外）。
2. **订阅计数**：hook 挂载时 dispatch `initiate`（带 `subscribe: true`），卸载时退订；middleware 的注册模块（`@reduxjs/toolkit/src/query/core/buildMiddleware/registration.ts`）按缓存 key 记录订阅者集合，计数归零触发回收计时。多个组件**不各自持 Promise，共享同一条目与同一个 in-flight 请求**——去重天然成立。
3. **移除**：`@reduxjs/toolkit/src/query/core/buildMiddleware/cacheCollection.ts` 负责到期清理：取「endpoint 级 `keepUnusedDataFor` 覆盖值 与 api 级默认值」中前者，再与保留时长取最大值，最后夹到 32 位 setTimeout 上限内（约 24.8 天，再大也被夹住）。

```mermaid
flowchart TB
    A["组件挂载 useGetPostsQuery(arg)"] --> B{该 key 的缓存条目存在？}
    B -->|"不存在"| C["创建条目，发起请求"]
    B -->|"存在"| D["订阅 +1，直接返回缓存"]
    C --> E["数据到达，status=fulfilled"]
    E --> D
    B -->|"存在但标记需重取<br/>（失效过/参数变化 refetchOnMount）"| F["先用缓存渲染<br/>同时后台重取"]
    D --> G["组件卸载，订阅 -1"]
    G --> H{订阅数归零？}
    H -->|"否"| D
    H -->|"是"| I["启动 keepUnusedDataFor 计时<br/>（默认 60s，期间新订阅可复活）"]
    I -->|"到期仍无订阅"| J["移除条目：queries 记录与<br/>provided tag 索引一并清除"]
    I -->|"计时内新订阅"| D
```

**边界与代价**：三个高频误解——(1) **invalidate 不删缓存**，只标记需要重取（见 4.3），想立刻删得 `dispatch(api.util.removeQueryData('getPost', arg))`；(2) 计时从**最后一个订阅者退订**开始，不是数据到达开始，挂载着的页面缓存永不过期；(3) `refetch` / 失效重取**不重建条目**，订阅与计时都不受影响，所以重取期间别的组件照常拿到旧数据（stale-while-revalidate 语义）。

**追问**：怎么观察订阅计数？Redux DevTools 里看 `api/subscriptions` 段的 state；`api.util.getRunningQueriesThunk()` / `getRunningMutationThunk` 可拿在途请求。

### 3.2 keepUnusedDataFor 的调参与 retainFor

```ts
createApi({
  keepUnusedDataFor: 300,                 // api 级默认 300s
  endpoints: (builder) => ({
    getHotFeed: builder.query({
      keepUnusedDataFor: 15,              // endpoint 级覆盖：高频变动的数据少留
      query: () => 'hot',
    }),
  }),
});
```

**机制**：endpoint 级优先于 api 级（cacheCollection.ts 里 `endpointDefinition?.keepUnusedDataFor ?? config.keepUnusedDataFor`）。**版本差异**：2.16 的 `initiate` 新增 `retainFor` 选项——预取场景下条目至少保留这么久（`max(keepUnusedDataFor, retainFor)`），解决「预取后组件还没挂载、条目先过期」的窗口期问题；旧版本（2.0~2.15）没有该选项，只能靠调大 `keepUnusedDataFor` 兜底。

### 3.3 refetchOnMount / refetchOnFocus / refetchOnReconnect / refetchOnMountOrArgChange

**结论**：四个选项回答同一个问题「**什么时候自动重取**」，默认全关——RTK Query 的默认哲学是「缓存留着用，除非你声明它该刷新」。

| 选项 | 触发时机 | 注意 |
| --- | --- | --- |
| `refetchOnMountOrArgChange` | 条目挂载时已过期（超过秒数）或参数变化时整体重取 | `true` = 总是重取；数字 = 秒数阈值；同时影响「参数变了是否复用旧数据」 |
| `refetchOnFocus` | 窗口重新聚焦 | **必须先调 `setupListeners(store.dispatch)`**，否则监听器根本没装 |
| `refetchOnReconnect` | 网络恢复 | 同上 |
| 数字写法（如 `refetchOnFocus: 30`） | 距上次成功超过 30s 才重取 | 避免频繁切窗口打爆后端 |

**机制**：focus/reconnect 的原始监听装在 `setupListeners`（`@reduxjs/toolkit/src/query/core/setupListeners.ts`）与 `buildMiddleware/windowEventHandling.ts`——这是「选项开了却没生效」排查的第一站。**追问**：和 TanStack Query 的 `staleTime` 什么关系？`refetchOnMountOrArgChange` 的数字语义与 `staleTime` 接近（多久内视为新鲜），但 RTK Query 没有「stale 但先用」的独立概念名，过期与否直接决定挂载时是否重取。

### 3.4 pollingInterval：声明式轮询

```tsx
const { data } = api.useGetOrdersQuery(orderId, {
  pollingInterval: 10_000,                    // 每 10s 轮询
  skipPollingIfUnfocused: true,               // 窗口不在前台就暂停（节流用）
});
```

**机制**：轮询由 middleware 的 `buildMiddleware/polling.ts` 统一管理，不依赖组件的 `setInterval`——订阅存在才轮询、退订自动停，多个订阅者同条目只跑一份计时。**边界**：轮询走的是正常请求通道，每次都会触发重渲染（配合 `selectFromResult` 只订阅 data 可削减）；`skipPollingIfUnfocused` 需要页面可见性 API，SSR 下无效。

---

## 4. tag 失效体系：providesTags / invalidatesTags

### 4.1 tag 形态与声明规则

**结论**：tag 是查询与变更之间的**依赖声明**——查询声明「我提供哪些 tag」，变更声明「我作废哪些 tag」，作废发生时相关查询自动重取。这不是手动 `refetch()` 的语法糖，而是把「改了什么 → 谁该刷新」的映射写进定义层，新增消费者零胶水。

tag 有三种形态（`tagTypes` 声明过的类型才能用）：

| 形态 | 示例 | 失效范围 |
| --- | --- | --- |
| 字符串（type 级） | `'Post'` 或 `{ type: 'Post' }` | **该类型全部条目**，无论 id |
| type + id | `{ type: 'Post', id: 1 }` | 仅该 id 的条目 |
| 动态函数 | `(result, error, arg) => Tag[]` | 按返回值决定，错误时可返回空数组避免误伤 |

```tsx
getPosts: builder.query<Post[], void>({
  query: () => 'posts',
  providesTags: (result) =>
    result
      ? [...result.map(({ id }) => ({ type: 'Post' as const, id })), { type: 'Post', id: 'LIST' }]
      : [{ type: 'Post', id: 'LIST' }],
}),
addPost: builder.mutation<Post, NewPost>({
  query: (body) => ({ url: 'posts', method: 'POST', body }),
  invalidatesTags: [{ type: 'Post', id: 'LIST' }],      // 只作废列表，不动详情
}),
deletePost: builder.mutation<void, string>({
  query: (id) => ({ url: `posts/${id}`, method: 'DELETE' }),
  invalidatesTags: (_r, _e, id) => [{ type: 'Post', id }],  // 只作废该详情
}),
```

**机制**：`providesTags` 的计算在 `@reduxjs/toolkit/src/query/endpointDefinitions.ts#calculateProvidedByThunk`（thunk 成功/失败后按 result/error/arg 算出 tag 列表），存进 reducer 的 `provided` 索引；失效时 middleware 的 `@reduxjs/toolkit/src/query/core/buildMiddleware/invalidationByTags.ts` 按索引反查「哪些缓存条目提供了被作废的 tag」。**这个反向索引正是 RTK Query 选择「失效靠 tag、不靠手动刷新」的底气**：查询不知道变更的存在，变更不知道查询的存在，双方只共享 tag 命名。

### 4.2 列表-详情联动的标准模式

**结论**：标准 CRUD 模式是「列表条目级 tag + 列表级 `'LIST'` 伪 id」——新增/编辑作废 LIST，删除作废具体 id；这样列表-详情、列表-列表的联动全部自动成立。

```mermaid
flowchart LR
    M1["addPost<br/>invalidatesTags: LIST"] --> V["invalidationByTags<br/>按 provided 索引反查"]
    M2["deletePost(id=7)<br/>invalidatesTags: Post#7"] --> V
    V --> Q1["getPosts（提供 LIST）<br/>→ 标记失效"]
    V --> Q2["getPost(id=7)（提供 Post#7）<br/>→ 标记失效"]
    V --> Q3["getPost(id=3)（提供 Post#3）<br/>→ 不受影响"]
    Q1 --> R1["已订阅？→ 自动重取<br/>未订阅？→ 下次挂载重取"]
    Q2 --> R1
```

**边界与代价**：tag 粒度是**失效范围与声明成本之间的天平**——type 级最省声明（一行），但一条变更作废全类型（列表+所有详情全部重取，接口压力线性放大）；id 级精确，但列表查询要为每条 result 生成 tag（tag 数量 = 列表长度），超长列表下 `provided` 索引本身变重。常见折中：热点详情用 id 级、低频列表用 type 级（Q2 展开对比）。

### 4.3 invalidate 之后到底发生什么：重取语义与 invalidationBehavior

**结论**：作废动作**不删除缓存、不置空数据**——已订阅的查询按配置自动重取（重取期间继续返回旧数据），未订阅的查询只在「下次挂载」时重新请求。数据永远不闪空，代价是界面会短暂展示「已失效但还没刷回来」的旧值。

**机制**（`invalidationBehavior`，默认 `'delayed'`，官方类型注释原文语义）：

| 行为 | 语义 | 适用 |
| --- | --- | --- |
| `'delayed'`（默认） | **等所有在途 query/mutation 都 settle 后**才执行失效重取；并发的多个 mutation 各自的作废合并成一次重取 | 绝大多数场景：连发多个写操作只触发一轮重取 |
| `'immediately'` | mutation 一结束立刻失效重取；重取进行中又收到作废会再排一轮 | 需要写后立即可见、且能接受更多请求的场景 |

**边界与代价**：`delayed` 的默认语义有一个隐蔽边界——**如果应用里永远有 in-flight 请求**（比如开着 `pollingInterval` 的长轮询），失效会被一直推迟，表现为「改了数据列表一直不刷新」。这是默认值换批处理能力的代价，官方注释明确点了这一点；遇到时排查方向就是「谁在常驻请求」。想要手动对齐失效，`api.util.selectInvalidatedBy(getState(), tags)` 能直接查出「这次作废会命中哪些缓存条目」，排查联动失灵时用它定位。

**追问**：失效和 `refetchOnMountOrArgChange` 同时存在听谁的？两者独立——挂载时「失效标记」与「过期判断」任一命中都会重取，只发一次。

---

## 5. 乐观更新与 mutation 生命周期

### 5.1 onQueryStarted + updateQueryData：先改缓存，失败回滚

**结论**：RTK Query 的乐观更新标准模式是三步——`onQueryStarted` 里 `dispatch(api.util.updateQueryData(...))` 直接修改缓存条目、`queryFulfilled` 成功时（可选）对账、`.catch(({ undo }) => undo())` 失败时回滚。与 TanStack Query 的 `onMutate/onError/onSettled` 分散式回调不同，RTK Query 把整条链收进一个函数（React 状态管理专题 6.2 的 TanStack 版本不在此复述，两者对照着看更清楚）。

**机制**：`updateQueryData` 是**同步 thunk**——dispatch 即刻把 Immer 计算出的 patch 应用到缓存；返回值是 `{ patches, inversePatches, undo }`（源码锚点 `@reduxjs/toolkit/src/query/core/buildThunks.ts#updateQueryData`，实测确认），`undo` 内部就是 dispatch `patchQueryData` 应用 `inversePatches`，还支持 `undo({ ifUnchanged: true })`——期间缓存数据被别人改过就跳过回滚，避免把新数据覆盖回旧值。

```tsx
addPost: builder.mutation<Post, NewPost>({
  query: (body) => ({ url: 'posts', method: 'POST', body }),
  async onQueryStarted(body, { dispatch, queryFulfilled }) {
    // ① 乐观写入：同步生效，列表立刻多一条
    const patchResult = dispatch(
      api.util.updateQueryData('getPosts', undefined, (draft) => {
        draft.push({ id: 'temp-' + Date.now(), ...body });
      }),
    );
    try {
      await queryFulfilled;                          // ② 等真实响应
      // 可选：用响应数据对账（服务器生成的 id 等）
      // dispatch(api.util.upsertQueryData('getPost', { id: real.id }, real));
    } catch {
      patchResult.undo();                            // ③ 失败回滚
    }
  },
  // 注意：乐观更新场景不要再写 invalidatesTags——两者会叠加，
  // 失效重取会覆盖乐观值，回滚后又被重取盖掉，时序变得难推理
}),
```

**边界与代价**：

1. updater 操作的是**入库后的数据形态**（transformResponse 之后的），跨 endpoint 乐观更新要按目标 endpoint 的缓存形态写。
2. `updateQueryData` 对 `uninitialized` 条目（该缓存还没拉过）是**空操作**——没有东西可 patch，乐观更新对「还没打开过的页面」天然不生效，别指望它替代失效。
3. 回滚是 patch 级撤销，不是快照还原：乐观写入后又发生了别的合法更新（如轮询回写），`undo` 会精确撤掉自己那几个 patch；只有 `ifUnchanged` 检测到数据被整体替换时才会放弃。这正是官方文档在重叠更新场景提醒「skipped undo 可能把失败变更留在缓存里，失败时应配合失效对账」的原因。
4. 第 4 个参数 `updateProvided`（默认 `true`）决定乐观修改是否同步更新 provided tag 索引——改了带 id 的条目时保持默认即可，别乱关。

**追问**：`updateQueryData` 和 `upsertQueryData` 什么区别？前者是 **patch 语义**（基于现有条目的 Immer 更新，条目不存在则无效），后者是**整条替换语义**（数据来自可信源如服务器响应，会创建/更新条目并触发正常的状态流转）。

### 5.2 onCacheEntryAdded：streaming updates 与长连接

**结论**：`onCacheEntryAdded` 是 mutation/query 的第二条生命周期线——**条目进入缓存时开始、条目被移除时结束**，专门服务「订阅期间持续收数据」的场景（WebSocket、SSE、分片长响应），这是 RTK Query 区别于多数 server state 库的独家能力。

```tsx
getChatMessages: builder.query<Message[], string>({
  query: (channelId) => `messages/${channelId}`,
  async onCacheEntryAdded(
    channelId,
    { updateCachedData, cacheDataLoaded, cacheEntryRemoved },
  ) {
    // 等首条数据真正入库（首请求 settle），再开长连接——避免连接早于缓存存在
    await cacheDataLoaded;
    const ws = new WebSocket(`wss://chat/ws?channel=${channelId}`);
    ws.onmessage = (ev) => {
      updateCachedData((draft) => { draft.push(JSON.parse(ev.data)); });  // 持续追加进缓存
    };
    // 条目被移除（退订 + keepUnusedDataFor 到期）时清理连接
    await cacheEntryRemoved;
    ws.close();
  },
}),
```

**机制**：`cacheDataLoaded`（首条数据入库的 Promise）与 `cacheEntryRemoved`（条目移除的 Promise）由 `@reduxjs/toolkit/src/query/core/buildMiddleware/cacheLifecycle.ts` 提供，`updateCachedData` 是 `updateQueryData` 的条目内便利版。**边界与代价**：回调挂在**缓存条目**而非组件上——最后一个组件退订、条目到期移除，连接才关；页面常驻订阅意味着连接常驻，要么接受，要么缩短 `keepUnusedDataFor` 让条目尽快回收。**追问**：为什么 `await cacheDataLoaded` 要放在最前？不等的后果是 WebSocket 消息先于缓存条目到达，`updateCachedData` 找不到条目，空操作丢消息。

---

## 6. 请求层工程：fetchBaseQuery、401 刷新、retry 与 codegen

### 6.1 fetchBaseQuery：baseUrl 与 prepareHeaders 走 token

**结论**：`fetchBaseQuery` 是原生 `fetch` 的薄封装，所有横切配置（baseUrl、token 注入、credentials）集中在一处；它返回的 `error` 是 `{ status, data }` 形态，`status` 直接是 HTTP 状态码——业务层判断 `error.status === 401` 就是靠这个约定。

```tsx
const baseQuery = fetchBaseQuery({
  baseUrl: '/api',
  credentials: 'include',
  prepareHeaders: (headers, { getState }) => {
    const token = (getState() as RootState).auth.token;   // 从 auth slice 读 token
    if (token) headers.set('authorization', `Bearer ${token}`);
    return headers;                                       // 必须返回 headers
  },
});
```

**边界与代价**：`fetchBaseQuery` 不支持 axios 的拦截器/上传进度等高级特性——需要时换自定义 baseQuery（6.3），而不是在里面魔改。`prepareHeaders` 的签名要求同步返回 `Headers`（实测 `@reduxjs/toolkit/src/query/fetchBaseQuery.ts` 类型），别在里面做异步等待；异步刷新 token 的场景交给 6.2 的 re-auth 包装层，而不是塞进 prepareHeaders。

### 6.2 401 刷新重试：baseQueryWithReauth 标准模式

**结论**：token 过期刷新的标准模式是**包装 baseQuery**——外层函数签名与 `BaseQueryFn` 一致，401 时先调 refresh 端点换新 token，再用原 baseQuery 重发原请求。它不是 middleware、不是 createAsyncThunk 的 catch，就住在请求层，所有 endpoint 自动受益。

官方文档（redux.js.org/toolkit/rtk-query/usage/customizing-queries）的完整模式，关键在用 `async-mutex` 防并发重复刷新：

```tsx
import { fetchBaseQuery } from '@reduxjs/toolkit/query/react';
import { Mutex } from 'async-mutex';

const baseQuery = fetchBaseQuery({ baseUrl: '/api' });
const mutex = new Mutex();

const baseQueryWithReauth: BaseQueryFn<string | FetchArgs, unknown, FetchBaseQueryError> =
  async (args, api, extraOptions) => {
    await mutex.waitForUnlock();               // 有别的请求在刷新？等它完成
    let result = await baseQuery(args, api, extraOptions);
    if (result.error && result.error.status === 401) {
      if (!mutex.isLocked()) {                 // 我来刷新
        const release = await mutex.acquire();
        try {
          const refresh = await baseQuery('/refreshToken', api, extraOptions);
          if (refresh.data) {
            api.dispatch(tokenReceived(refresh.data));   // 写回 auth slice
            result = await baseQuery(args, api, extraOptions);  // 重发原请求
          } else {
            api.dispatch(loggedOut());
          }
        } finally {
          release();
        }
      } else {
        await mutex.waitForUnlock();           // 别人刷完了，直接重发
        result = await baseQuery(args, api, extraOptions);
      }
    }
    return result;
  };

// createApi({ baseQuery: baseQueryWithReauth, ... })
```

**机制要点**：(1) 包装函数最后**必须返回 result**（成功或失败都要 return，否则 endpoint 拿到 undefined）；(2) 刷新请求直接复用同一个 `baseQuery`，所以 refresh 接口本身 401 时不会递归；(3) 刷新失败 `loggedOut()` 后**不重发**，保持 401 结果，由页面跳登录。**边界与代价**：并发 401 是这套模式的全部难点——没有 mutex，N 个并发失败请求会发 N 次 refresh，后发的把先发的 token 作废，互相踩踏；`waitForUnlock` 后「直接重发而不是再刷新」是第二个关键动作。**追问**：和 axios 拦截器方案的本质区别？一样住在请求层，但这里刷新后的重发**自动继承 RTK Query 的缓存与竞态管理**，且刷新动作进了 DevTools action 流，可审计。

### 6.3 retry 包装与自定义 baseQuery

**结论**：重试不写在 endpoint 里，用 `retry` 包装 baseQuery（或按 endpoint 的 `extraOptions` 局部控制）；换成 axios/GraphQL 时，只要返回 `{ data }` 或 `{ error }` 的 `BaseQueryFn` 约定，整层 tag/缓存机制原样可用。

```tsx
import { retry } from '@reduxjs/toolkit/query/react';

// 1) 重试：默认失败后重试 5 次，600ms 起指数退避（600/1200/2400/4800/9600ms，
//    各乘 random(0.4~1.4) 抖动）；maxRetries: 0 关闭；不计首次请求
const staggeredBaseQuery = retry(baseQueryWithReauth, { maxRetries: 5 });
// endpoint 级覆盖：extraOptions: { maxRetries: 8 }；连 401/400 这类必然复现的错误
// 应在 endpoint 里 return retry.fail(result.error) 立即放弃，别空转 5 次

// 2) 自定义 baseQuery（axios 示例）：守住「{data} 或 {error}」的返回契约即可
const axiosBaseQuery = ({ baseUrl }: { baseUrl: string } = { baseUrl: '' }): BaseQueryFn => 
  async ({ url, method, data, params }) => {
    try {
      const result = await axios({ url: baseUrl + url, method, data, params });
      return { data: result.data };
    } catch (err) {
      const e = err as AxiosError;
      return { error: { status: e.response?.status, data: e.response?.data } };
    }
  };
```

**机制**：retry 的退避与放弃逻辑在 `@reduxjs/toolkit/src/query/retry.ts`，re-auth + retry 组合的推荐顺序是 `retry(baseQueryWithReauth)`——先让 401 走刷新重试，再对网络类错误做指数退避；顺序反了会先盲目重试网络错误、把刷新拉长。GraphQL 场景官方推荐 graphql-codegen 的 `typescript-rtk-query` 插件生成 endpoint。

### 6.4 RTK Query codegen：从 OpenAPI 生成 endpoint 与 hooks

**结论**：后端有 OpenAPI/Swagger 文档时，endpoint 应该生成而不是手写——`@rtk-query/codegen-openapi` 按 operationId 生成类型完备的 query/mutation 与 hooks，注入到既有的 api 实例上。

```bash
npx @rtk-query/codegen-openapi openapi-config.ts
# 注意：配置文件是位置参数，官方文档没有 -c 选项；TS 配置需要项目里有
# tsx / ts-node / esbuild-runner 之一作加载器
```

```ts
// openapi-config.ts
import type { ConfigFile } from '@rtk-query/codegen-openapi';

const config: ConfigFile = {
  schemaFile: 'https://petstore3.swagger.io/api/v3/openapi.json',
  apiFile: './src/store/emptyApi.ts',     // 预先建好的空 api，作为注入目标
  apiImport: 'emptySplitApi',
  outputFile: './src/store/petApi.ts',
  exportName: 'petApi',
  hooks: true,                            // 生成 useQuery/useMutation hooks
  tag: true,                              // 按 OpenAPI tags 生成 provides/invalidates（仅 type 级）
};
export default config;
```

```ts
// src/store/emptyApi.ts —— 注入目标：空 endpoints + 完整 baseQuery/tagTypes
export const emptySplitApi = createApi({
  baseQuery: fetchBaseQuery({ baseUrl: '/' }),
  tagTypes: [],
  endpoints: () => ({}),
});
```

**机制**：生成的文件调用 `emptySplitApi.injectEndpoints({...})`，把生成的 endpoint 注入既有实例——所以 baseQuery 封装（token、re-auth）只配一次，codegen 只管 endpoint 声明。**边界与代价**：(1) `tag: true` 只生成 type 级 tag，id 级联动仍要手改（可用 `endpointOverrides` 定向覆盖）；(2) 配置里的相对路径**相对配置文件所在目录**解析，不是相对 cwd；(3) schema 变更后要重跑命令，生成代码建议整体提交进版本库（也有团队放 prebuild 钩子，取舍是「CI 稳定性 vs 代码新鲜度」）。

---

## 7. 与 TanStack Query 的取舍

**结论**：两者解决的是同一组 server state 缓存语义，取舍口径与 [React 状态管理专题](../react/state-management.md) 6.2/7.1 一致——**已深度投资 Redux 的团队选 RTK Query（不引第二个库、缓存进 DevTools、tag 与 slice 联动），否则默认 TanStack Query**。判断的本质不是功能清单，是「缓存真相源放在哪」：RTK Query 把缓存放进 Redux store，换来的是与现有 Redux 体系的无缝；代价是绑定 Redux、失去独立性。

| 维度 | RTK Query | TanStack Query v5 |
| --- | --- | --- |
| 缓存位置 | **Redux store 的一个 slice**（`reducerPath`，默认 `api`） | 独立的 `QueryClient`，与 store 无关 |
| DevTools | **Redux DevTools 时间旅行**：每次缓存变化是一个 action，可回放可审计 | 自带 devtools 面板（查看/修改缓存），无 action 流 |
| 失效模型 | tag 声明（`providesTags`/`invalidatesTags`），写与读零耦合 | `invalidateQueries` 按 queryKey 前缀，手动触发调用 |
| 代码生成 | **官方 codegen**（OpenAPI 一等支持） | 无官方 codegen（社区方案） |
| SSR | per-request store + `extractRehydrationInfo` 注水 | `dehydrate`/`hydrate` 官方成套 API |
| RSC/Next.js App Router | 客户端库定位，RSC 部分照旧用服务端取数 | 同左；客户端桥接文档更成熟 |
| 依赖前提 | **必须已有 Redux store**（RTK 2.x） | 零依赖，可单独引入 |
| 长连接/流式 | `onCacheEntryAdded` 内建 streaming 支持 | 无对应内建生命周期，需自行桥接 |
| 轮询/焦点刷新 | `pollingInterval` / `refetchOnFocus`（默认关，需 setupListeners） | `refetchInterval` / `refetchOnWindowFocus`（默认开） |
| 学习成本 | 一套 createApi 声明式定义，写法收敛 | API 面更大（useQuery 配置项多），心智自由度高 |

**边界与代价**（各自的真实短板）：RTK Query 的 tag 体系要求**读写双方都定义在同一家 api 里**——团队里一半数据用 TanStack Query 一半用 RTK Query，失效联动就断成两截；它的「必须先有 Redux store」在 App Router 新项目里是净负担（per-request store 工厂 + Provider 边界处理，见 [React 状态管理专题](../react/state-management.md) 7.2）。TanStack Query 的短板是**失效靠手动调用**（没有声明式 tag），跨组件的「改完自动刷」要靠约定。**面试一句话版本**：「RTK Query 是给 Redux 用户的答案，TanStack Query 是给所有人的答案；错误选项从来不是『二选一选错』，而是『两个都不用、把手写请求塞进 store』。」

---

## 8. 高频追问集

**Q1：为什么不用 createAsyncThunk 手写请求缓存？**
期望答案：thunk 模式只解决了「发请求 + loading 三态」，缓存语义五件事——去重（同参数并发只发一次）、过期判断、失效联动、重试、竞态取消——全要手写：模块级 Promise 缓存、requestId 守卫、AbortController、手动失效广播……本质是在手写一个简陋缓存库。RTK Query 把这些收敛为声明式定义；thunk 的合理存量场景是「一次性命令式副作用」（如提交表单后跳转），不是共享数据的读取。

**Q2：tag 粒度怎么设计，id 级和 type 级差在哪？**
期望答案：type 级 tag（`'Post'`）失效**该类型全部缓存条目**，一条变更引发列表 + 所有详情重取，接口压力随缓存条目数放大，但声明成本一行；id 级（`{ type: 'Post', id }`）只失效精确条目，但列表查询要为每条 result 生成 tag，超长列表让 provided 索引变重。折中实践：列表条目级 tag + `'LIST'` 伪 id 标准模式（4.2），热点详情用 id 级、长尾数据用 type 级；动态 tag 函数在错误时返回空数组，避免失败变更误伤。

**Q3：RTK Query 的缓存什么时候被清？**
期望答案：三个时机——(1) 最后一个订阅者退订后 `keepUnusedDataFor`（默认 60s）到期移除（计时从退订起算，不是数据到达起算）；(2) 手动 `dispatch(api.util.removeQueryData(...))`；(3) store 重置/SSR 每请求新 store。**失效不清缓存**——invalidate 只是标记需重取，旧数据继续可用；这是最常见的口误点。另注意 timer 有 setTimeout 32 位上限（约 24.8 天），配置超长值会被夹住。

**Q4：isLoading / isFetching / isSuccess 一堆布尔怎么组织？**
期望答案：它们是同一个五态状态机的投影，不是独立开关——按「有没有数据 + 在不在途」二维理解：`isLoading` = 在途且无数据（首载）；`isFetching` = 在途（含后台重取）；`isSuccess`/`isError` = 已有结果。UI 惯例：`isLoading` 驱动骨架屏，`isFetching` 驱动角标。布尔全部参与 hook 订阅，不需要的布尔用 `selectFromResult` 收窄，否则轮询场景每次置位都触发渲染。

**Q5：RTK Query 能和普通 slice 混用吗？**
期望答案：能，而且是推荐形态——缓存住在 `reducerPath`（默认 `api`）这一个 slice 里，业务 slice 照常用 `createSlice`；两边通过 `prepareHeaders(getState)` 读 token、乐观更新里 dispatch slice 的 action、监听 middleware 响应缓存事件等方式联动。唯一纪律：多 api 实例时 `reducerPath` 必须唯一，且 `extractRehydrationInfo` 要各自处理注水。

**Q6：invalidatesTags 写了却没刷新，怎么排查？**
期望答案：四步——(1) tag 名是否在 `tagTypes` 里且拼写一致（TS 会拦大部分）；(2) `providesTags` 是否真的为该查询提供了这个 tag（`api.util.selectInvalidatedBy` 反查命中条目）；(3) 默认 `invalidationBehavior: 'delayed'` 在常驻 in-flight 请求（长轮询）下会推迟失效，确认有没有永远不 settle 的请求；(4) 组件是否用了 `skip` 或 `subscribe: false`——未订阅查询要等下次挂载才重取。

**Q7：updateQueryData 和 upsertQueryData 用哪个？**
期望答案：乐观更新用 `updateQueryData`（patch 语义，基于现有条目，返回 `{ patches, inversePatches, undo }` 支持回滚，条目不存在时空操作）；可信数据回填（如服务器响应）用 `upsertQueryData`（整条替换，会创建条目并走正常状态流转）。分不清时的判断标准：数据来源是「本地猜测」还是「服务器事实」。

---

## 9. 参考资料

**官方文档**

- RTK Query 总览：<https://redux.js.org/toolkit/rtk-query/introduction/overview>
- Usage: Queries（hooks 返回值、data/currentData 语义）：<https://redux.js.org/toolkit/rtk-query/usage/queries>
- Usage: Cache Lifecycle（订阅、keepUnusedDataFor）：<https://redux.js.org/toolkit/rtk-query/usage/cache-lifecycle>
- Usage: Invalidations（tag 形态与失效语义）：<https://redux.js.org/toolkit/rtk-query/usage/invalidations>
- Usage: Customizing Queries（fetchBaseQuery、re-auth mutex 模式、retry、自定义 baseQuery）：<https://redux.js.org/toolkit/rtk-query/usage/customizing-queries>
- Usage: Automatic Cache Subscriptions / Optimistic Updates / Streaming Updates：<https://redux.js.org/toolkit/rtk-query/usage/optimistic-updates>
- Code Generation（OpenAPI → hooks）：<https://redux.js.org/toolkit/rtk-query/usage/code-generation>
- setupListeners：<https://redux.js.org/toolkit/rtk-query/api/setupListeners>

**源码锚点**（对照 @reduxjs/toolkit 2.16.0 包内 sourcemap 的 `src/query/**` 实际路径）

- `@reduxjs/toolkit/src/query/createApi.ts#buildCreateApi`（默认值：reducerPath/keepUnusedDataFor:60/refetchOn*/invalidationBehavior）
- `@reduxjs/toolkit/src/query/core/apiState.ts#getRequestStatusFlags`（isLoading 等布尔的状态机派生）
- `@reduxjs/toolkit/src/query/core/buildHooks.ts`（hooks 装配、未落库瞬间的 isFetching 补丁）
- `@reduxjs/toolkit/src/query/core/buildThunks.ts#updateQueryData`（返回 `{ patches, inversePatches, undo }`，undo 支持 `ifUnchanged`）
- `@reduxjs/toolkit/src/query/core/buildMiddleware/registration.ts`（订阅计数）
- `@reduxjs/toolkit/src/query/core/buildMiddleware/cacheCollection.ts`（keepUnusedDataFor 到期移除、endpoint 级覆盖、32 位 timer 夹取）
- `@reduxjs/toolkit/src/query/core/buildMiddleware/cacheLifecycle.ts`（onCacheEntryAdded：cacheDataLoaded/cacheEntryRemoved）
- `@reduxjs/toolkit/src/query/core/buildMiddleware/invalidationByTags.ts`（tag 反查与失效重取）
- `@reduxjs/toolkit/src/query/core/buildMiddleware/polling.ts`（pollingInterval 轮询）
- `@reduxjs/toolkit/src/query/core/buildMiddleware/windowEventHandling.ts`（focus/reconnect 触发）
- `@reduxjs/toolkit/src/query/core/setupListeners.ts`（focus/reconnect 监听安装）
- `@reduxjs/toolkit/src/query/endpointDefinitions.ts#calculateProvidedByThunk`（providesTags 计算）
- `@reduxjs/toolkit/src/query/fetchBaseQuery.ts` / `src/query/retry.ts` / `src/query/utils/skipToken.ts`

**兄弟专题**

- [Redux 常见面试题总结](summary.md) · [核心原理与 store](core-principles-and-store.md) · [middleware 与副作用管理](middleware-and-side-effects.md) · [Redux Toolkit 深度解析](redux-toolkit-deep-dive.md) · [性能优化与数据规范化](performance-and-normalization.md) · [生态演进与选型](ecosystem-evolution-and-selection.md) · [React 状态管理与选型（server state 论证与 TanStack Query 对照）](../react/state-management.md)

---

## 附：一页速记

**定位与结构**
1. RTK Query = 跑在 Redux store 上的请求/缓存库；`reducerPath`（默认 `api`）下的 slice 存的是缓存条目不是业务状态。
2. server state 五件事（过期/去重/失效/重试/竞态）它全包；手写 thunk 等于实现简陋缓存。
3. `createApi` 五声明：baseQuery（请求层唯一出口）、tagTypes（tag 全集）、endpoints、reducerPath、extractRehydrationInfo（SSR 注水）。默认值：keepUnusedDataFor 60s、refetchOn* 全关、invalidationBehavior 'delayed'。

**hooks 与状态机**
4. hook 名自动派生（useGetPostsQuery）；mutation 返回 `[trigger, result]`。
5. `isLoading` = 在途且**无数据**（首载）；`isFetching` = 在途（含后台重取）；`data` 尽量持有旧参数数据，`currentData` 只在参数对上时有值。
6. 布尔全部参与订阅：UI 不需要时用 `selectFromResult` 收窄；条件请求用 `skipToken`。

**缓存生命周期**
7. 缓存 key = endpoint + 序列化参数；首订阅创建，退订归零后 keepUnusedDataFor（默认 60s）到期移除；计时内新订阅复活。
8. invalidate 不删缓存只标记重取；立刻删用 `removeQueryData`；`retainFor`（2.16+）解决预取窗口期。
9. `refetchOnFocus/Reconnect` 必须先 `setupListeners(store.dispatch)`；`pollingInterval` 声明式轮询由 middleware 统一管理。

**tag 失效**
10. tag 三形态：type 级（失效全部）、type+id 级（精确）、动态函数（按 result/error/arg）。列表用 `'LIST'` 伪 id 模式。
11. 已订阅查询自动重取、未订阅下次挂载重取；重取期间旧数据照常返回，不闪空。
12. 默认 `delayed`：等全部请求 settle 才失效、批量合并；常驻轮询会推迟失效——「改了不刷新」先查这条。

**乐观更新与请求层**
13. 乐观更新三步：`onQueryStarted` → `dispatch(updateQueryData(...))` → `queryFulfilled.catch(({ undo }) => undo())`；返回 `{ patches, inversePatches, undo }`，`undo({ ifUnchanged: true })` 防覆盖；对 uninitialized 条目空操作。
14. `onCacheEntryAdded` 管长连接：`await cacheDataLoaded` 后开连接，`await cacheEntryRemoved` 后关闭；streaming 用 `updateCachedData` 追加。
15. 401 刷新 = 包装 baseQuery（签名一致 + 必须 return result）+ async-mutex 防并发重复刷新；retry 默认 5 次指数退避，`retry.fail` 放弃必然复现的错误。
16. codegen：`npx @rtk-query/codegen-openapi openapi-config.ts`（位置参数，无 -c），注入 `emptyApi`，baseQuery 只配一次。

**选型一句话**
17. 已深度投资 Redux → RTK Query（缓存进 DevTools、tag 联动、不引第二库）；否则 TanStack Query；真正的错误是都不用、把请求塞进 store。
18. 两者取舍看「缓存真相源放哪」：RTK Query 绑定 store 换取体系无缝；TanStack Query 独立换来自由度，失效靠手动调用。

**一句话**
> RTK Query 的全部考点，是分清「缓存语义」与「状态管理」的边界——定义层声明 tag 与 endpoint，运行时它替你做去重、失效、重取与回滚；你要做的只有选对 tag 粒度和失效时机。
