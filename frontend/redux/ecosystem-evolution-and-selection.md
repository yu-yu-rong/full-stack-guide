# Redux 生态演进与选型：从 Flux 到 RTK，2026 年还该选 Redux 吗

> 一句话概括：Redux 的十五年是一部「一个设计约束成为行业共识 → 约束的代价催生质疑 → 官方用工具链偿还约束成本 → RSC 时代领地主动收窄」的演进史；
> 本文按「演进史 → 现状数据 → 边界重划 → 选型决策 → SSR/RSC 工程账 → 迁移共存 → 未来判断」讲清 2026 年 Redux 的真实位置：它不再默认，但远没有退场。

预计阅读时间：大约 45 分钟

所属主题：[Redux 常见面试题总结](summary.md)

本文以 **@reduxjs/toolkit 2.16.0**（npm latest，2026-11-29 发布，2026-11-30 实测核实）、**legacy redux 5.0.1**、**react-redux 9.3.1**（要求 React 18+）、**React 19.3**（2026-09-09 GA）为基线，Next.js 场景按 **Next 16 / App Router** 时代描述。文中全部生态数据（npm 下载量、State of React / State of JS 调查结论、维护者与版本节奏）均于 **2026-11-30 现场核实**并逐处标注来源；无法提取到精确数字的项在正文明确说明。本文是「为什么走到今天、明天还选不选」的纵向视角；机制层（createStore/中间件/订阅）见 [核心原理与 Store](core-principles-and-store.md) 与 [中间件与副作用](middleware-and-side-effects.md)，RTK API 深度见 [Redux Toolkit 深度解析](redux-toolkit-deep-dive.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.3、2、3.1、4.1、8 | 演进故事线、三原则从哪来、npm 数据怎么读、什么场景用 RTK |
| 中级（1~3 年） | 全部，重点 1.2、3.2、4.2、5、6.1 | 里程碑背后的动因、Context/React 19 边界、per-request store 模式、legacy → RTK 路径 |
| 高级（3 年+） | 2.2、5.2、6.2、7 全部 | 剪刀差归因、跨请求泄漏排查、混用期真相源纪律、React Compiler 与 selector 的正交性 |
| 选型/架构 | 2、3、4、5.1、6、7、8 | 2026 默认组合对照、什么时候不该用 Redux、迁移成本账、RTK 3.0 与 RSC 趋势下的定位 |

目录：

1. 演进史：从 Flux 到 RTK 的十五年
2. 现状数据：装机量与新项目份额的剪刀差
3. 边界重划：Context、React 19 与 RSC 挤出效应
4. 选型决策：什么场景仍该选 Redux Toolkit
5. SSR/RSC 工程账：Next.js App Router 下的 Redux
6. 迁移与共存：legacy → RTK、Redux → Zustand 的真实成本
7. 未来判断：维护活跃度、React Compiler 与 RSC 全栈化
8. 高频追问集
9. 参考资料

---

## 1. 演进史：从 Flux 到 RTK 的十五年

### 1.1 起点：Flux 要解决的是「可变的混乱」

**结论**：Flux（Facebook，2014 年公开）不是性能方案也不是状态库，它的靶子只有一个——MVC 双向绑定下「数据改动来源不可追溯」导致的不可预测性。单向流动「Action → Dispatcher → Store → View」把「谁改了数据」这个问题变成「只有一条路能改」。

这个出发点决定了整个家族的基因：**可预测性优先于书写便利**。理解了这一点，后面所有争议（样板代码、不可变、强制 dispatch）都能还原成同一道取舍题的两端。

### 1.2 Redux 诞生与三原则共识（2015-2017）

**结论**：Redux（2015 年，Dan Abramov 与 Andrew Clark 发布）把 Flux 的 Dispatcher 简化掉、吸收 Elm 架构的「纯函数 reducer（update）」与 ClojureScript/Om 社区的不可变数据思想，收敛成三条原则：**单一 store、state 只读（唯一变更方式是 dispatch action）、reducer 是纯函数**（ Redux 官方文档对其灵感来源的表述见 redux.js.org FAQ）。三原则在 2015-2017 年成为前端行业的公共资产——即使不用 Redux 的团队，也在用「单向数据流 + 不可变更新」的心智。

**机制**：Redux 之所以能横扫行业，不是因为功能，而是因为**核心小到可以背下来**——Dan 在 Egghead 课程与文档中反复演示 Redux 内核可以被白板级实现，社区流传的「七行 createStore」即指此事。去掉开发期校验与 DevTools 增强，redux 核心 `createStore` 的本质是：

```js
// Redux 内核的等价骨架（对照 redux/src/createStore.ts，真实实现另有
// 开发期 plain-object 校验、reducer 契约探测与 DevTools enhancer 注入）
function createStore(reducer) {
  let state = reducer(undefined, { type: '@@redux/INIT' }); // 一个变量存状态
  let listeners = [];
  return {
    getState: () => state,                     // 读：返回当前引用
    dispatch: (action) => {                    // 写：纯函数算新状态 → 同步通知
      state = reducer(state, action);
      listeners.forEach((l) => l());
      return action;
    },
    subscribe: (l) => {                        // 订阅：返回退订函数
      listeners.push(l);
      return () => { listeners = listeners.filter((x) => x !== l); };
    },
  };
}
```

十行讲完 Redux 的一切行为：reducer 在 dispatch 内同步执行、getState 返回引用、通知同步遍历。官方口径下 Redux 本体「tiny (2kB, including dependencies)」（redux.js.org Getting Started，2026-09 更新版）——**它赢在模式的普适，不在功能的丰富**。机制逐行拆解见 [核心原理与 Store](core-principles-and-store.md)。

**边界与代价**：模式普适的另一面是**样板税按人头收**。真实业务里一个变更要写 action type 常量、action creator、reducer case、（异步时）请求状态四件套，散落在 3~4 个文件——这是 2016 年起「样板代码」成为 Redux 头号骂名的结构原因。

### 1.3 转折点：作者本人转向与 RTK 收敛（2016-2023）

**结论**：Redux 生态最重要的两个转折都发生在「官方自己动手」上——先是作者本人公开给热度降温，再是维护者用工具链把约束成本还回去。

**事件一：「You Might Not Need Redux」（Dan Abramov，2016-09-19，Medium）**。原文不否认 Redux 的价值，而是给采用设置了门槛：这些约束不是构建应用的必需品，上之前要三思；同时列出 Redux 真正擅长的场景清单（状态持久化恢复、服务端预填、把 action 日志附进 bug 报告可回放复现、撤销重做/乐观变更、协作环境、开发期时间旅行）——这份清单到 2026 年仍然是「什么时候该用 Redux」的最佳答案，本文 4.1 的选型判断基本是它的现代化展开。注意时间口径：此文发表于 **2016 年 9 月**，常被误记为 2017 年。

**事件二：Redux Toolkit 上线并成为官方推荐**。RTK 1.0 于 **2019 年 11 月**发布（npm registry 实测 1.0.x 发布于 2019-11-13；Mark Erikson 的 RTK 2.0 发布演讲将其标注为 "Oct 2019"，属口径偏差——比「2021 年才出 1.0」的常见说法早了一年多）。RTK 的靶子是 npm README 里写明的三大抱怨：「配置 store 太复杂、做任何事都要装一堆包、样板代码太多」。到 2023-12-04，RTK 2.0 与 Redux core 5.0、React-Redux 9.0、Reselect 5.0、Redux Thunk 3.0 五包同时发大版本（Mark Erikson："I hit the button on that the morning of December 4th"）；官方迁移页的定位原文是："Redux Toolkit has been available since 2019, and today it's the standard way to write Redux apps"。

```mermaid
flowchart LR
    A["2014<br/>Flux 公开<br/>Facebook"] --> B["2015<br/>Redux 发布<br/>Elm/Om 思想"]
    B --> C["2016<br/>三原则成行业共识<br/>You Might Not Need Redux"]
    C --> D["2017-2018<br/>样板争议高峰<br/>Not Dead Yet 反驳"]
    D --> E["2019-11<br/>RTK 1.0<br/>官方工具链收敛"]
    E --> F["2021<br/>RTK 1.6<br/>RTK Query 正式"]
    F --> G["2023-12<br/>RTK 2.0 全家桶<br/>5 包同步大版本"]
    G --> H["2024-2026<br/>RSC 时代领地收窄<br/>RTK 2.x 活跃维护"]
```

演进里程碑速查：

| 时间 | 事件 | 对今天的意义 |
| --- | --- | --- |
| 2014 | Facebook 公开 Flux | 「可预测性优先」的问题定义 |
| 2015 | Redux 发布（Dan Abramov & Andrew Clark） | 三原则 + 可背下来的内核 |
| 2016-09 | You Might Not Need Redux（Dan 本人） | 「不默认上 Redux」的立场源头 |
| 2018-03 | 维护者 Mark Erikson《Redux - Not Dead Yet!》 | 回应「Redux 已死」，估存量渗透 50-60% |
| 2019-11 | RTK 1.0 | 官方推荐路径从手写切换到工具链 |
| 2021 | RTK 1.6：RTK Query 正式发布 | server state 进 Redux 生态的正解 |
| 2023-12-04 | RTK 2.0 + Redux 5 + React-Redux 9 + Reselect 5 + Thunk 3 | 4+ 年无破坏性变更后的现代化；react-redux 9 要求 React 18+ |
| 2026 | RTK 2.16.0 活跃发版；维护者公开关注 React Compiler | 「不默认」但「稳定存量 + 活跃维护」（见第 7 章） |

**实践/追问**：面试被问「Redux 的演进史」，最有信息量的答法不是背年份，而是指出**作者立场的三次转变**——2015 年推广模式、2016 年主动降温、2019 年起用 RTK 承认「问题不在模式在工具链」。这三步对应的正是本文第 4 章的选型结论。

---

## 2. 现状数据：装机量与新项目份额的剪刀差

### 2.1 npm 周下载量：2026-11 实测

**结论**：Redux 家族的绝对装机量仍是状态管理赛道最大的一档，但新项目默认已翻转——Zustand 与 TanStack Query 的周下载量双双超过 Redux 全家。以下数据全部来自 **npm registry 官方 API**（api.npmjs.org，统计窗口 **2026-11-23 → 2026-11-29**，2026-11-30 查询）：

| 包 | 周下载量 | 备注 |
| --- | --- | --- |
| zustand | 88,350,372 | 新项目客户端状态默认的第一名 |
| @tanstack/react-query | 83,652,736 | server state 事实标准 |
| **redux**（legacy 核心） | **63,264,768** | 高于 RTK（原因见 2.2） |
| react-redux | 58,645,132 | 绑定层，依赖 redux 存量应用 |
| @reduxjs/toolkit | 47,593,648 | 官方推荐写法的当前下载量 |
| jotai | 9,915,523 | 细粒度联动场景 |
| mobx | 4,366,625 | 存量 OOP 项目为主 |

### 2.2 剪刀差的三个归因

**结论**：「装机量巨大」与「新项目不再默认」同时为真，两者不矛盾。归因有四层：

1. **`redux` 包下载量（63M）高于 RTK（47M）**，主要来自**传递依赖**而非新项目直接采用——大量第三方工具库、devtools 集成与历史依赖树内部引用 `redux`，npm 下载量统计不区分直接与间接安装。所以**不能拿 `redux` 下载量论证「新项目在用 legacy Redux」**。
2. **react-redux（58M）与 RTK（47M）的差值**（约 1,100 万/周）对应着「直接用 redux + react-redux 而不装 RTK」的存量工程——这正是第 6 章 legacy → RTK 迁移路径的目标人群。
3. **State of React 2025 官方结论**（2025.stateofreact.com，State Management 章节）：原文意译——原话为 "…have long been the most widespread state management solutions, but Zustand is gaining ground fast. And since it's also the most popular in terms of user satisfaction…"（Redux 及其后继 RTK 长期最普及，Zustand 快速追赶且满意度最高）。该页追踪 Redux、Redux Toolkit、Zustand、Jotai、MobX、Recoil、XState、Effector 八库的 2023-2025 使用率曲线。**注意口径边界**：该页各库逐年百分比由客户端图表渲染，静态抓取无法提取精确数值，本文只引用其官方定性结论，不虚构百分比。
4. **State of JS 2025**（2025.stateofjs.com，Usage 章节）把「State Management」列为 JavaScript 第二大痛点（3,461 票，仅次于 Code Architecture 的 3,777）——**痛点榜的存在本身说明问题没被任何库终结**，只是痛点的形态从「样板太多」换成了「选型与同步复杂」（State of React 2025 痛点自由作答中 Excessive complexity 39 票居首、Excessive boilerplate 30 票第二）。

**边界与代价**：npm 下载量的已知偏差——CI/CD 重复安装、镜像同步、传递依赖都会推高数字；调查数据则有受访者偏差（英语社区、自选样本）。**两套数据交叉验证的结论才可靠**：下载量证明存量与活跃度，调查证明趋势与口碑，二者合起来才支撑「剪刀差」这个判断。任何单一数字（比如只引 RTK 下载量）都会得出相反结论。

**实践/追问**：排查「为什么线上还有那么多 `redux` 下载」这类问题，用 `npm view redux dependents` 或 npm 页面 Dependents 标签（RTK 页显示 5,130 dependents，2026-11-30 实测）看引用方构成，区分「传递依赖」与「直接使用」。

---

## 3. 边界重划：Context、React 19 与 RSC 挤出效应

### 3.1 与 React 内置方案的分工

**结论**：Context 从来不是 Redux 的替代品，是「低频全局值的传值通道」。React 状态管理专题的结论（见 [状态管理与选型](../react/state-management.md) 2.2）一句话：**Context 是「传值」机制不是「订阅」机制——value 引用一变，所有消费者全量重渲染，没有字段级 selector**。所以 2026 年的分工是：主题/locale/当前用户这类低频值归 Context，高频变更与需要 DevTools 审计的状态才轮到外部 store（Redux 或 Zustand）。

### 3.2 React 19 use()/Suspense 与 RSC 的挤出效应

**结论**：React 19 与 App Router 时代真正改变 Redux 地位的，不是新竞品，而是 **server state 的领地被整块划走了**——RSC 服务端直接取数、`use(promise)` + Suspense 管渲染编排、缓存语义归 TanStack Query/RTK Query。Redux 曾经「默认什么都往里放」的用法被三面挤出：

| 曾经塞进 Redux 的东西 | 2026 年的归属 | 挤出动力 |
| --- | --- | --- |
| 接口数据与 loading/error | RSC 直接 await / TanStack Query / RTK Query | 缓存语义（过期/去重/失效/重试）不是单向流擅长的，见 3.3 |
| 路由参数、筛选、分页 | URL（`searchParams` 等） | 可分享可回退，真相源唯一 |
| 低频全局值（主题、用户快照） | Context（React 19.3 起 server 组件可直接渲染来自 'use client' 模块的 Context） | 无需库即可跨层传值 |
| 表单草稿、弹窗开关 | 组件局部 `useState`/`useReducer` | 本就不该全局 |

**机制**：挤出后的 Redux 领地收窄为「**复杂客户端变更流**」——多实体联动的业务变更（一次操作要跨多个领域修改）、需要乐观更新与对账编排的交互流、需要 action 级审计与回放的流程。这个收窄是健康的：2016 年 Dan 列的「Redux 擅长清单」里，除了 server 预填被 RSC 接管，其余（持久化恢复、bug 报告回放、撤销重做、协作、时间旅行）全部落在客户端变更流内。

**边界与代价**：收窄意味着「为了统一而统一」的旧论据失效——「全项目一个 store 好管理」在 server state 划走后，管理对象只剩下一小块，为它付出全家桶成本不再自动划算。判断是否还值得，看第 4 章的清单而不是惯性。

**实践/追问**：被问「React 19 会不会取代 Redux」时，先拆「取代的是什么」：`use()`/Suspense 取代的是「数据到达前的渲染编排」这一小块；RSC 取代的是「server state 存进客户端 store」的必要性；两者都碰不到「客户端变更流的组织方式」这个 Redux 的核心命题。

---

## 4. 选型决策：什么场景仍该选 Redux Toolkit

### 4.1 什么团队/场景仍该选 RTK

**结论**：2026 年选 RTK 的理由从「行业默认」变成了**五个具体收益**，每个都对应可观测的成本节省：

| 场景/团队特征 | 为什么是 RTK | 收益锚点 |
| --- | --- | --- |
| 大团队强规范：多人协作、新人流动快 | 单向流 + slice 目录约定 + 强制 dispatch 通道，代码评审有统一抓手 | 变更全部过 action 通道，PR 里看得见 |
| 复杂客户端变更流：一次操作跨多实体 | action 驱动的 reducer 编排，比散落的 `set` 调用可测 | reducer 是纯函数，单测即业务逻辑测试 |
| 需要时间旅行与审计：bug 定位、操作回放 | 每次变更是「action + 新树」两条记录，DevTools 全量留存 | 把 action 日志附进 bug 报告（2016 清单原条目） |
| 已有 Redux 投资：存量 slice/reducer/团队心智 | RTK 的 `configureStore` 兼容既有 reducer，渐进改造零重写（见 6.1） | Shopify Retail POS 的 vanilla → RTK 迁移即此路线（经学术综述转引，IJRPR 2025-11） |
| 多端共享逻辑：React Native / 非 React 客户端 | store 本体与 React 无关，vanilla `getState/dispatch/subscribe` 通用 | react-redux 只是可选绑定层 |

**示例**（复杂变更流的 RTK 写法，为什么「多实体联动」在这里最顺手）：

```ts
// 一次「下单取消」要联动改三个领域：订单状态、库存回补、优惠券回收
// action 驱动：一个 dispatch 触发一条可审计的变更记录，三个 slice 各自响应
import { createSlice, configureStore } from '@reduxjs/toolkit';

const cancelOrder = (orderId: string) => ({ type: 'order/cancelled', payload: { orderId } });

const orderSlice = createSlice({
  name: 'order',
  initialState: { status: 'paid' },
  reducers: {},
  extraReducers: (b) => {
    b.addCase('order/cancelled', (s, a) => { s.status = 'cancelled'; });
  },
});
const stockSlice = createSlice({
  name: 'stock',
  initialState: { locked: 1 },
  reducers: {},
  extraReducers: (b) => {
    b.addCase('order/cancelled', (s) => { s.locked -= 1; });   // 回补库存
  },
});
const couponSlice = createSlice({
  name: 'coupon',
  initialState: { used: true },
  reducers: {},
  extraReducers: (b) => {
    b.addCase('order/cancelled', (s) => { s.used = false; });  // 释放优惠券
  },
});

export const store = configureStore({
  reducer: { order: orderSlice.reducer, stock: stockSlice.reducer, coupon: couponSlice.reducer },
});
```

在 DevTools 里，这次变更是**一条** `order/cancelled` 记录带动三个切片更新——审计、回放、单测都围绕它展开。同样的需求用「到处调 set」的模型写，变更轨迹就散在三个调用点里了。

### 4.2 什么场景不该选，以及「不该用 Redux」判断清单

**结论**：2026 年的默认组合是 **TanStack Query（server state）+ Zustand 或 Context（client state）+ URL（导航筛选）**（React 专题 7.1 决策表口径）。倒过来，出现以下任何一条，就不该默认上 Redux：

「什么时候不该用 Redux」判断清单：

1. **新项目、小团队、状态以 UI 状态为主** → Zustand（provider-free、约 1KB、selector 订阅，心智成本最低）。
2. **状态天然呈细粒度依赖图**（复杂表单联动、编辑器）→ Jotai（atom 派生自动最小化重渲染）。
3. **主要痛点是取数缓存**（过期/去重/失效/重试）→ TanStack Query 或 RTK Query，**而不是把接口数据塞进任何客户端 store**。
4. **团队有 OOP 遗留心智或需要属性级响应式** → MobX 存量维护尚可，新项目不再新增。
5. **需求只是跨层传值且变更低频** → Context，零依赖。
6. **没有 DevTools 审计、时间旅行、撤销重做、复杂联动中的任何一项** → 一个「本地 useState + 提升」解决的项目，上 Redux 是纯负债。

清单的逆否命题同样成立：如果 4.1 表里的场景命中两条以上，Redux Toolkit 依然是**经过十五年验证的成熟答案**，选它不需要道歉。

**边界与代价**：选型表是按「当前团队与项目」决策的，不是按「简历价值」决策的——为练手或团队学习引入 Redux，代价由之后每一个迭代支付。对比各方案机制与心智差异的总表见 React 专题 [状态管理与选型](../react/state-management.md) 5.5，此处不重复。

---

## 5. SSR/RSC 工程账：Next.js App Router 下的 Redux

### 5.1 per-request store：makeStore 工厂 + Provider 壳 + 水合

**结论**：App Router 下 Redux 的正确形态是「**每请求一个 store**」：服务端为每个请求新建 store、渲染完即弃；客户端复用同一个工厂在 hydration 时新建实例并把服务端快照注入。**模块级单例在服务端是跨请求数据泄漏**——用户 A 的 token 会出现在用户 B 的 HTML 里，这与后端「单例 Service 不得持有请求状态」是同一条纪律（React 专题 [状态管理与选型](../react/state-management.md) 7.2 的 RTK 行结论一致）。

```ts
// store.ts —— 工厂，不是单例
import { configureStore } from '@reduxjs/toolkit';
import { counterSlice } from './counterSlice';

export const makeStore = () =>
  configureStore({
    reducer: { counter: counterSlice.reducer },
  });

export type AppStore = ReturnType<typeof makeStore>;
export type RootState = ReturnType<AppStore['getState']>;
```

```tsx
// StoreProvider.tsx —— 'use client' 壳：客户端 hydration 时才真正建 store
'use client';
import { useRef } from 'react';
import { Provider } from 'react-redux';
import { makeStore, AppStore } from './store';

export default function StoreProvider({ children }: { children: React.ReactNode }) {
  const storeRef = useRef<AppStore>(null);
  if (!storeRef.current) {
    storeRef.current = makeStore();   // 每个客户端会话建一次；服务端每次渲染另建
  }
  return <Provider store={storeRef.current}>{children}</Provider>;
}
```

```tsx
// app/layout.tsx —— server 根：壳只包 children（薄壳 + children 模式）
import StoreProvider from './StoreProvider';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="zh-CN">
      <body>
        <StoreProvider>{children}</StoreProvider>
      </body>
    </html>
  );
}
```

**机制**：服务端渲染一次 client 组件子树时，`useRef` 初始化在每个请求独立的渲染闭包里执行 → 天然 per-request；客户端 hydration 时再由 `StoreProvider` 建出会话级实例。服务端快照通过两种途径进客户端：React 传 props 序列化，或 RTK Query 的 SSR 水合工具把服务端缓存搬进客户端 store。两个工程细节：(1) react-redux 9 对 RSC 场景做了兼容提示（v9.0.0 release note 原文："Adds a new React Server Components artifact that throws on use, to better indicate compat issues"），误在 server 组件里调用 hooks 会得到明确报错而非诡异行为；(2) 薄壳只包 `children` 不包 `<html>`，让静态子树不被 client 壳的更新波及——模式出处与展开见 Next.js 专题 [Server/Client 边界工程实践](../nextjs/server-client-boundary.md) 5.1。

### 5.2 RSC 时代 server state 不进 store 的纪律

**结论**：App Router 下「先在 Server Component 取数 → 通过 props 注入 client 子树 → 客户端库接管交互态」是官方推荐衔接模式（同见 [Server/Client 边界工程实践](../nextjs/server-client-boundary.md) 5.1 末尾对客户端状态库位置的表述）。落到 Redux：**服务端取的数据不写进 store 的初始 state**——它们要么是注入的 props（只读展示），要么交给 RTK Query 的缓存（需要失效/重取语义时，见 [RTK Query 与 server state](rtk-query-and-server-state.md)）。把服务端快照灌进 reducer 初始值的旧 SSR 模式，在 RSC 时代等于把缓存副本伪装成真相源，失效逻辑会全部失守。

**边界与代价**：per-request 模式的成本是「每请求多一次 store 构建 + reducer 初始化」，对大多数应用可忽略；真正要盯的是**水合不一致**——服务端在 store 里预置了请求相关状态（如时间戳、随机 ID）而客户端重建时值不同，hydration 报 mismatch。纪律是：store 初始 state 必须确定性，请求相关数据走 props 或 RTK Query 水合，不进 reducer 初始值。

---

## 6. 迁移与共存：legacy → RTK、Redux → Zustand 的真实成本

### 6.1 legacy 手写 Redux → RTK：渐进、可停、低风险

**结论**：这是三条迁移路线里唯一「低风险可渐进」的——因为 RTK 与 legacy Redux 是**同一运行时**（RTK 复用并重导出 redux 核心），`configureStore` 接受任意普通 reducer，改造粒度可以细到单个 slice。

| 步骤 | 动作 | 兼容性要点 |
| --- | --- | --- |
| ① 包 store | 换 `createStore(...)` 为 `configureStore({ reducer })`，reducer 原样传入 | `configureStore` 内部包装 createStore：自动合并 middleware（含 thunk）、接 DevTools、加开发期可变性/序列化检查；旧 reducer 无需任何改动 |
| ② 逐 slice 改造 | 新需求一律 `createSlice`；旧模块按迭代节奏顺手改 | `createSlice` 自动生成 action type（`slice/name`）与 creator；Immer 让深层更新从三层展开变一行赋值 |
| ③ action type 兼容 | 旧代码 `dispatch({ type: 'ADD_TODO' })` 继续有效 | 旧 reducer 还在就处理旧 type；新 slice 需要响应旧事件时在 `extraReducers` 里 `addCase('ADD_TODO', ...)` 字符串兼容 |
| ④ 清尾 | 移除手写 action type 常量文件、`redux-thunk` 单独依赖 | RTK 内置 thunk 并重导出全部核心 API，`redux` 包可从直接依赖里去掉 |

Shopify 工程团队的 Retail POS 案例验证了这条路线的可行性：vanilla reducers 与 RTK slices 在过渡期共存于同一 store，按模块逐步切换（该案例经 2025-11 学术综述 IJRPR 转引，原始出处为 Shopify 工程博客）。

**边界与代价**：两条真实代价——(1) `extraReducers` 的对象写法在 RTK 2.0 已移除，老代码升级时统一改 builder 回调写法（官方迁移页列明的破坏性变更之一）；(2) 开发期「可变性检查」中间件会让「在 reducer 里直接改 state」的存量隐患立刻爆炸成报错——这是特性不是 bug，但要预留修 bug 的时间。

### 6.2 Redux → Zustand：不是改写 API，是重写心智

**结论**：离开 Redux 的成本远高于进入 RTK 的成本，因为丢掉的不只是 API，是**整套约束的载体**。

| 维度 | 迁移要付出的真实成本 |
| --- | --- |
| 心智模型 | action/reducer 单向流 → `set/get` 就地改：变更从「事件」退化为「赋值」，代码更短但轨迹更散 |
| DevTools | `devtools` 中间件可接入 Redux DevTools，但记录的是离散 `set` 调用而非语义化 action，时间旅行与「按 action 回放」的质量明显下降 |
| 中间件生态 | thunk 被就地 async 取代（多数够用）；saga 在 Zustand 无对应物，复杂编排需换 `subscribe` 手写或另引库 |
| 测试 | 「纯函数 reducer 单测」这套资产作废，改为对 store 行为的集成测试 |
| 两套 store 共存期 | 真相源分裂：同一块状态在 Redux 与 Zustand 各有一份，互相同步的胶水代码是事故温床 |

**混用期纪律**（必须落成书面约定）：(1) 每块状态指定唯一真相源，画进架构图；(2) 允许「从 Redux 读、往 Zustand 写」或反向的**单向订阅镜像**，禁止两边互写；(3) 共存期设截止时间——长期两套 store 的团队，状态问题的排查成本是双倍的。

**实践/追问**：迁移决策的正确顺序是先回答「为什么要走」：如果答案是「样板太多」，先做 6.1 的 legacy → RTK——大概率问题在 legacy 写法而非 Redux 本身；如果答案是「DevTools/审计/复杂联动这些约束我们用不上」，才走 6.2。跳过这步的迁移，通常会在半年内以另一种形式把约束重建回来。

---

## 7. 未来判断：维护活跃度、React Compiler 与 RSC 全栈化

### 7.1 维护活跃度：稳定且可预期的「成年期开源」

**结论**：RTK 不是被遗忘的项目，但已进入「维护型活跃」——版本节奏稳定、维护者明确、路线图清晰，不再有大革命。

核实要点（2026-11-30）：

- **版本节奏**：npm latest 为 2.16.0（2026-11-29 发布，registry 实测；2.15.0 为 2026-11-18——npm 网页有 CDN 缓存，以 registry `/latest` 为准）；npm 上累计 119 个版本（npm versions 计数，含预发布；releasealert.dev 按 release 计为 116，口径不同），第三方追踪服务统计其历史发布间隔约 2-3 周/版（releasealert.dev，2026-05 快照）。
- **维护者**：Mark Erikson（acemarke，RTK 创建者，2016 年中起参与 Redux）与 Lenz Weber-Tronic（phryneas）是当前主力；2026 年 Mark 仍在维护发布（npm profile 可见其名下 redux 全家族包），并在 Devoxx UK 2026 做了「A Guide to React Compiler Rendering」演讲——维护者的关注点与 React 官方新方向保持同步。
- **路线图**：官方迁移页明示下一步重心是 RTK Query——"we would like to shift our focus to RTK Query... some of which may require breaking changes, necessitating a 3.0 release"（redux.js.org migrating-rtk-2，2026-09-23 版）。即 **RTK 3.0 已在规划中，主打 RTK Query 打磨**，核心 API 大概率稳定。
- **TS 政策**：RTK 遵循 DefinitelyTyped「支持最近两年发布的 TS 版本」政策，RTK 2.11 起要求 TS 5.4+（redux-toolkit.js.org，2026-09-19 更新）——版本底线随生态滚动，不存在被冻结的迹象。

### 7.2 React Compiler 对 memo/selector 优化的影响

**结论**：React Compiler（v1.0 于 2025-10-07 GA，本仓库口径见 [React 性能优化](../react/performance-optimization.md) 第 7 章）与 Redux 的 selector 订阅是**正交关系，互相不能替代**。

**机制**：Compiler 做的是构建期自动 memoization——把组件渲染函数内的值与 JSX 缓存起来，等价于自动插入 `useMemo`/`useCallback`/组件级 memo。而 `useSelector` 的重渲染规避来自另一条链路：外部 store 变化根本不进入 React 的渲染触发链，组件靠 `useSyncExternalStore` 订阅 + selector 结果引用比较决定是否重渲染（机制见 [react-redux 绑定](react-redux-binding.md)）。两者一个优化「渲染后的开销」，一个控制「要不要渲染」，叠加生效。

**边界与代价**：Compiler 修不了 Redux 的经典性能坑——selector 每次返回新对象（`s => ({ a: s.a, b: s.b })`）导致的重渲染，问题出在外部 store 的读取层，不在组件内计算，Compiler 的数据流分析够不到；解法仍是 `createSelector` 记忆化或拆分 selector。反方向，Compiler 的红利是真实的：Redux 应用里大量为「props 稳定」而包的 `React.memo`/`useCallback` 可以删掉，回归官方「先靠编译器，热点再手动」的 2026 姿势。维护者本人在 2026 年公开讲 Compiler 渲染模型，可以预期 react-redux 后续版本会继续贴合编译器假设。

### 7.3 RSC 全栈化趋势下的定位

**结论**：RSC 把「取数」整体上移到服务端后，客户端 store 的管理对象变少但**变更密度不变**——交互密集型产品（编辑器、交易台、协同白板、复杂后台）的客户端变更流复杂度并没有被 RSC 消灭。Redux 的定位随之明确：**不是新项目的默认起点，而是「复杂客户端变更流 + 强审计需求」细分领域的在位者**，与 Zustand（轻量默认）、Jotai（细粒度）按场景分治。判断依据回到第 4 章的两张表，而不是社区热度。

---

## 8. 高频追问集

**Q1：2026 年新项目还推荐 Redux 吗？**
期望答案：分层回答。默认组合是 TanStack Query + Zustand/Context + URL，新项目不默认上 Redux。翻转为 RTK 的条件（命中两条以上）：大团队强规范需求；复杂客户端变更流（多实体联动、乐观更新编排）；需要时间旅行/action 审计/bug 报告回放；已有 Redux 投资；React Native 或非 React 端要共享逻辑。只命中「量大」不算理由——量大且变更散才需要单向流约束。

**Q2：Redux 会死吗？**
期望答案：区分「不默认」与「死亡」。现状数据（2026-11-30 核实）：RTK 周下载 4,700 万级、react-redux 5,800 万级，npm 上 5,130 个包依赖 RTK；维护活跃（2.15.0 于 2026-11 发布，维护者明确，RTK 3.0 已规划）；State of React 2025 官方结论仍称 Redux 家族「最普及」。死亡的反面证据齐备；真正的变化是它从「默认答案」退到「特定场景答案」。存量工程的维护需求加上活跃维护，至少在可见周期内不存在死亡风险；正确表述是「不再适合作为每个新项目的起点」。

**Q3：面试被问「你们为什么用 Redux」怎么答？**
期望答案：讲约束与历史，不讲信仰。结构：先讲进入时的约束条件（团队规模/遗留投资/审计需求命中 4.1 清单哪几条），再讲它带来的可观测收益（action 审计让某次线上问题定位从 X 小时降到 Y 分钟、reducer 纯函数单测覆盖了核心变更逻辑），最后主动讲边界（哪些状态我们明确不放进 store、为什么——接口数据走 Query/RTK Query、URL 状态走路由）。倒扣分答法：「因为行业都在用」「为了统一管理」「面试要求」。被追问「为什么不用 Zustand」时，答案要落在约束上（DevTools 审计、多端共享、复杂变更编排），不能落在「Zustand 不正规」上。

**Q4：能不能只讲 legacy Redux 不讲 RTK？**
期望答案：不能。官方文档的定位原文是「今天写任何 Redux 逻辑都应该用 Redux Toolkit」——RTK is Redux today（redux.js.org 专文）。手写 action type + switch reducer 在面试里属于「了解内核」而非「会用」：正确姿势是先讲 RTK 的 createSlice/configureStore 作为日常写法，把 legacy 三件套作为理解机制的教学材料展开。只有一类例外：维护 2019 年前的存量代码时，legacy 写法是必考的阅读能力。

**Q5：npm 下载量能直接说明 Redux 衰落吗？**
期望答案：不能直接读。`redux` 包（6,300 万/周）高于 `@reduxjs/toolkit`（4,700 万/周）的主因是传递依赖与镜像安装，不区分直接/间接使用的下载量数据不能单独作为采用度证据；要用「npm 直接依赖数（dependents）+ State of React 调查趋势 + 新项目脚手架默认」三线交叉。下载量的正确用法是看**相对趋势与量级差**（Zustand/TanStack Query 反超 Redux 全家这个事实），而不是绝对值。

---

## 9. 参考资料

**官方文档与一手来源**

- Redux · Why Redux Toolkit is how to use Redux today：<https://redux.js.org/introduction/why-rtk-is-redux-today>
- Redux · Migrating to RTK 2.0 and Redux 5.0（含 "standard way to write Redux apps" 原文与 RTK 3.0 计划）：<https://redux.js.org/usage/migrations/migrating-rtk-2>（2026-09-23 版）
- Redux Toolkit · Getting Started（2kB 体量、TS 支持政策 RTK 2.11 → TS 5.4+）：<https://redux-toolkit.js.org/introduction/getting-started>（2026-09-19 更新）
- Redux Toolkit npm 页（latest 2.16.0、5,130 dependents，2026-11-30 实测）：<https://www.npmjs.com/package/@reduxjs/toolkit>
- RTK Query 与 Next.js 集成指引：<https://redux-toolkit.js.org/rtk-query/usage/next-js>
- Dan Abramov · You Might Not Need Redux（2016-09-19）：<https://medium.com/@dan_abramov/you-might-not-need-redux-be46360cf367>
- Mark Erikson · Redux - Not Dead Yet!（2018-03-29，存量渗透 50-60% 估算与维护者沿革）：<https://blog.isquaredsoftware.com/2018/03/blogged-answers-redux---not-dead-yet/>
- Mark Erikson · What's New in Redux Toolkit 2.0（其幻灯片将 RTK 1.0 标为 Oct 2019；npm registry 实测 1.0.x 发布于 2019-11-13，本文取 2019-11）：<https://blog.isquaredsoftware.com/presentations/2023-11-rtk-2.0-new/>
- React-Redux v9.0.0 release note（要求 React 18+；新增 react-server 入口、在 RSC 环境调用即抛错以提示兼容性问题）：<https://github.com/reduxjs/react-redux/releases/tag/v9.0.0>

**数据来源（均为 2026-11-30 核实）**

- npm 下载量：npm registry API `api.npmjs.org/downloads/point/last-week/<pkg>`，统计窗口 2026-11-23 → 2026-11-29（zustand 88,350,372；@tanstack/react-query 83,652,736；redux 63,264,768；react-redux 58,645,132；@reduxjs/toolkit 47,593,648；jotai 9,915,523；mobx 4,366,625）
- State of React 2025 · State Management（定性结论与痛点分布）：<https://2025.stateofreact.com/en-US/libraries/state-management/>（逐年百分比由客户端图表渲染，未提取到精确数值，正文已注明）
- State of JS 2025 · Usage（State Management 为第二大痛点，3,461 票）：<https://2025.stateofjs.com/en-US/usage/>
- RTK 发布节奏：releasealert.dev/npmjs/@reduxjs/toolkit（116 releases，历史间隔约 2-3 周；2026-05 快照）
- Shopify Retail POS vanilla → RTK 迁移案例：经 IJRPR《State Management in React.js》综述转引（2025-11 刊），原始出处为 Shopify 工程博客，正文已注明转引口径

**兄弟专题**

- [Redux 常见面试题总结](summary.md) · [核心原理与 Store](core-principles-and-store.md) · [中间件与副作用](middleware-and-side-effects.md) · [react-redux 绑定机制](react-redux-binding.md) · [Redux Toolkit 深度解析](redux-toolkit-deep-dive.md) · [RTK Query 与 server state](rtk-query-and-server-state.md) · [性能与状态范式化](performance-and-normalization.md)
- 跨主题：[React 状态管理与选型](../react/state-management.md)（分层心智模型与轻量派对比）· [React 性能优化](../react/performance-optimization.md)（React Compiler 机制）· [Server/Client 边界工程实践](../nextjs/server-client-boundary.md)（薄壳 + children 与 RSC 衔接）

---

## 附：一页速记

**演进史**
1. Flux（2014）提出问题「数据改动来源不可追溯」，单向流动是答案；Redux（2015，Dan Abramov & Andrew Clark，Elm/Om 思想）收敛为三原则：单一 store、state 只读、纯函数 reducer。
2. Redux 内核小到可背：`state = reducer(state, action)` + 同步通知 listeners；2kB、与 React 无关。
3. 2016-09 作者本人发文 You Might Not Need Redux 给热度降温；文中「Redux 擅长清单」（持久化恢复、bug 报告回放、撤销重做、协作、时间旅行）至今是选型答案的底稿。
4. RTK 1.0 = 2019-11（npm registry 实测 1.0.x 发布于 2019-11-13，不是 2021）；RTK Query 正式版随 RTK 1.6（2021）；RTK 2.0 全家桶（含 Redux 5、React-Redux 9、Reselect 5、Thunk 3）= 2023-12-04。

**现状与边界**
5. npm 周下载（2026-11-23~29 核实）：zustand 88M > TanStack Query 84M > redux 63M > react-redux 59M > RTK 48M；`redux` 高于 RTK 的部分主要是传递依赖，不能单独作采用度证据。
6. 剪刀差：装机量最大 vs 新项目不再默认；State of React 2025 官方口径「Redux 最普及，Zustand 快速追赶且满意度最高」。
7. 领地收窄：server state 归 RSC/TanStack Query/RTK Query，URL 状态归路由，低频值归 Context；Redux 退守「复杂客户端变更流 + 审计」。
8. React Compiler 与 selector 订阅正交：编译器管渲染内缓存，selector 管要不要渲染；selector 返回新对象的坑编译器修不了。

**选型与迁移**
9. 仍选 RTK 的五收益：大团队强规范、复杂变更流、时间旅行审计、已有投资、多端共享；不选清单：新小项目→Zustand、细粒度联动→Jotai、取数缓存→Query 系、OOP 遗留→MobX。
10. App Router 铁律：store 不能模块级单例（跨请求泄漏），用 makeStore 工厂 + 'use client' Provider 壳 + 确定性初始 state；服务端取数不进 reducer 初始值。
11. legacy → RTK：configureStore 原样接旧 reducer，逐 slice 改造，旧 action type 用 extraReducers 字符串兼容；样板税问题先试 RTK 再考虑出走。
12. Redux → Zustand：丢的是约束载体（语义化 action、时间旅行质量、reducer 单测资产）；混用期必须单真相源 + 单向镜像 + 截止时间。

**未来一句话**
13. RTK 是「维护型活跃」：2.16.0（2026-11）、维护者明确、RTK 3.0 规划中主打 RTK Query；定位是「不默认、但在位」。

**一句话**
> Redux 十五年的答案不是「要不要 Redux」，而是「你的变更流复杂到需要一条可审计的单向通道吗」——需要，RTK 仍是成熟答案；不需要，2026 年有更轻的默认组合。
