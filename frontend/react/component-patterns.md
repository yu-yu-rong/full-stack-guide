# 组件设计与通信模式详解

> 一句话概括：React 组件的全部交互，本质是「数据往下流（props/Context）、事件往上走（回调）、命令式逃生舱（ref）、异常与加载各有边界（ErrorBoundary/Suspense）、DOM 位置与组件树解耦（Portal）」——
> 本文讲清这五条通道各自的机制、演进史、边界与代价，以及 React 19 在 ref 转发上完成的代际更换。

预计阅读时间：大约 70 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 **React 19.3（2026-09-09 GA，当前最新稳定版）** 为基线；React 19 引入的变更（ref as prop、ref cleanup 函数、`<Context>` 直接作 provider、文档级 metadata 等）单独注明归属，React 18 及更早的行为在对比时标注版本。源码锚点用官方 API 名称（如 `forwardRef#render`、`useImperativeHandle`），涉及内部实现时标注源文件并注明「以仓库为准」。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.2、3.4、5.2、6.1~6.2、7.1~7.2、9 | 组合与插槽、父子通信、自定义 Hook 怎么写、React 19 的 ref、错误边界怎么用 |
| 中级（1~3 年） | 全部，重点 3.1~3.3、4.1~4.2、5.3、7.3 | HOC/render props 的代价、Context 的坑、useImperativeHandle、边界粒度 |
| 高级（3 年+） | 4.1 机制、4.3~4.4、5.4、6.3~6.4、8 | Context 传播实现、为什么 memo 拦不住、根级错误回调、迁移与排查 |
| 选型/架构 | 2.1、3.5、4.3、6.4、8 | 通道选型决策树、什么时候仍要 HOC、状态分片、错误上报体系 |

目录：

1. 组件设计原则：组合优于继承
2. 通信方式全表：六条通道与各自边界
3. 复用模式演进：mixin → HOC → render props → Hook
4. Context 深入：机制、坑与状态分片
5. ref 转发演进：forwardRef → ref as prop
6. 错误边界 ErrorBoundary：class 组件的最后一块官方拼图
7. Portal 与 lazy/Suspense：DOM 逃逸与加载边界
8. 高频追问集
9. 参考资料

---

## 1. 组件设计原则：组合优于继承

### 1.1 React 的官方立场：不用继承复用组件

**结论**：React 官方明确推荐**用组合（composition）而非继承（inheritance）**在组件之间复用代码。旧文档的原话立场是：在 Facebook 成千上万个组件的实践中，没有找到值得推荐「组件继承层级」的场景。这不是风格偏好，而是由组件的形态决定的——见下面的推演。

**机制：为什么继承在 React 里失灵**。组件要复用的东西分三类，继承只能覆盖其中一类：

| 要复用的东西 | 继承能复用吗 | 组合怎么表达 |
| --- | --- | --- |
| 渲染结构（JSX） | 勉强能，但要靠 `super.render()` 魔改、插槽约定等内部耦合 | children / JSX 作为值传入 |
| 状态与副作用逻辑 | 能（protected 字段/方法），但子类与父类状态耦合 | 自定义 Hook |
| 行为与交互（谁渲染什么） | 很难：渲染决定权在父类手里 | props 回调 / render props / children |

```jsx
// ❌ 继承：想给弹窗加「确认」行为，只能知道父类内部约定
class ConfirmDialog extends Dialog {
  onOk() {
    super.onOk();                          // 依赖 Dialog.render 里的私有调用点
    this.props.onConfirm();
  }
}

// ✅ 组合：Dialog 对「确认」一无所知，footer 是插槽
function ConfirmDialog(props) {
  return (
    <Dialog {...props} footer={
      <ConfirmButtons onOk={props.onConfirm} onCancel={props.onCancel} />
    } />
  );
}
```

继承的失败模式很典型：子类必须知道父类 `render` 的内部实现细节（哪里会调 `onOk`），父类一重构子类就崩——**继承穿透了封装**。组合把「复用什么」显式写进 props，双方只见契约不见实现。

**边界与代价**：组合也有自己的代价——插槽多了 props 列表变长、嵌套深了 JSX 可读性下降。但这两个问题都有成熟解法（children 打平、extract 子组件），而继承的问题（封装被穿透）没有解法。唯一的例外场景：包装**类组件**并复用其受保护逻辑时，继承偶尔是实用工具——这在现代 React（函数组件为主）中已极少出现。

**追问：函数组件谈什么继承？** 函数组件连「类」都没有，天然没有继承的落点。官方立场在函数组件时代进一步被强化：React 19 甚至移除了「模块模式工厂组件」（返回对象 `{ render() {...} }` 的函数），把「组件必须是函数（或类）」钉死——见 1.4。

### 1.2 props 是组件的契约

**结论**：props 是组件对外的完整契约——**只读、单向、声明式**。父组件通过 props 声明「这个组件在这个位置应该是什么样」，组件通过 props 接收全部输入；一个组件可复用性上限，几乎由它的 props 契约设计决定。

props 契约设计的四条实践准则：

| 准则 | 反例 | 正例 |
| --- | --- | --- |
| 显式而非大对象 | `<User data={user} />`（不知道用了哪些字段） | `<User name={user.name} avatar={user.avatar} />` |
| 布尔陷阱用枚举/组合替代 | `<Modal show={true} mode="full" headerless={false} .../>` 六个布尔组合爆炸 | `<Modal variant="modal" \| "sheet">` 或拆成两个组件 |
| 需要透传时留扩展点 | 每加一个 DOM 属性就改一次组件 | `function Input({ label, ...rest })` + `<input {...rest} />` |
| 默认值用 ES6 默认参数 | （React 19 已移除函数组件 `defaultProps`） | `function Button({ size = 'md' }) {...}` |

**机制**：props 在渲染期必须被视为只读——React 的「纯函数组件」约定是：同样 props 输出同样 JSX，渲染期不做副作用。这不是道德要求而是并发安全的底线：React 18+ 可能在并发渲染中丢弃或重放一次渲染，副作用放渲染期会导致双写（副作用该放 Effect，见 [Effects 与生命周期](effects-and-lifecycle.md)）。

**React 19 归属**：React 19 移除了函数组件的 `defaultProps` 与整个 `propTypes` 校验（类组件保留 `defaultProps`，因为没有 ES6 等价物），官方替代是 **ES6 默认参数 + TypeScript**。存量代码迁移用 `npx codemod@latest react/prop-types-typescript`。

**追问：`{...rest}` 透传会不会把 React 保留字也传下去？** 会。`className`、`style` 等都安全，但若父级传了 `ref`（React 19 起 ref 是普通 prop，会进入 props），透传会让 ref 落到你没预期的节点上——透传组件要么显式处理 ref，要么在文档里写明透传语义。

### 1.3 状态归属：谁拥有状态

**结论**：状态放哪，先回答一个问题——**哪些组件需要它**？原则：状态应放在「所有需要该状态组件的最小公共父组件」上，向下用 props 分发，向上用回调更新。这就是状态提升（lifting state up）。

三分法判定：

| 状态特征 | 归属 | 例 |
| --- | --- | --- |
| 渲染时要用（内容会变） | `useState`，放在最小公共父级 | 输入框草稿、选中项、开关 |
| 渲染不用，只是跨渲染期记号 | `useRef`，放在使用它的组件里 | 定时器 id、上一次值、DOM 节点 |
| 跨组件树/跨页面共享 | 提升到更高层、Context 或状态库 | 登录态、主题（见 2、4） |

```jsx
// 兄弟组件共享 query：搜索单向输入、列表只读消费——最小公共父级持有
function FilterableList({ items }) {
  const [query, setQuery] = useState('');
  return (
    <>
      <SearchBox value={query} onChange={setQuery} />   {/* 受控：状态不在自己手里 */}
      <ItemList items={items.filter(i => i.name.includes(query))} />
    </>
  );
}
```

**边界与代价**：提升的代价是中间层被迫「知情」——状态提升过高时，中间组件全变成透传管道（这正是 props 钻井的来源，见 2.2）；提升不足时，状态冗余会出现两份真相导致 UI 不一致。判定口诀：**两个组件都要读写的状态，绝不允许存两份**；派生数据（如过滤结果）不存 state，渲染时现算。

### 1.4 children 与插槽：「组件即函数」的心智

**结论**：children 只是名为 `children` 的普通 prop，值可以是 JSX、字符串、数组，也可以是函数（见 3.3）。理解了「JSX 是值、组件是函数」，插槽设计就是函数传参设计。

```jsx
function Card({ title, footer, children }) {
  return (
    <section className="card">
      <header>{title}</header>
      <div className="card-body">{children}</div>
      {footer && <footer>{footer}</footer>}
    </section>
  );
}

// JSX 作为值传递：Card 拿到的是「待渲染的描述」，不是实例
<Card title="订单详情" footer={<PayButton orderId="42" />}>
  <OrderLines ids={[1, 2, 3]} />
</Card>
```

**机制**：`<Card title="x">…</Card>` 的编译结果是 `jsx(Card, { title: 'x', children: … })`——children 就是 props 的一个字段。这也解释了 JSX 与组件树的关系：JSX 描述「这个位置渲染什么」，渲染时机、挂载位置都由 React 决定（JSX → 元素 → fiber 的完整链路见 [JSX 与虚拟 DOM](jsx-and-virtual-dom.md)）。

**边界与代价**：JSX 作为 props 传入时，**传入方每次渲染都会重建这份 JSX**。若消费方把 children 包在 `memo` 里期待跳过渲染，注意 children 引用每次都变——要么由消费方用 `useMemo` 缓存 children，要么接受 children 随父渲染（详见 [性能优化](performance-optimization.md)）。

---

## 2. 通信方式全表：六条通道与各自边界

### 2.1 全表速查

**结论**：React 只有单向数据流这一条主干，其余「通信方式」都是在主干上针对不同拓扑的变体。六条通道的适用边界：

| 通道 | 拓扑 | 机制 | 适用场景 | 反模式 |
| --- | --- | --- | --- | --- |
| props / 回调 | 父⇄子（直接相邻） | 父传 props，子调回调 | 组件接口的默认形态；数据流向清晰可追踪 | 层数深了还硬传（钻井） |
| 状态提升 | 兄弟 / 堂兄弟 | 公共父级持有 state + 分发 | 少数兄弟组件共享一份可变状态 | 提到离使用点过远的顶层 |
| Context | 任意跨层（向下广播） | provider + useContext | 主题、语言、登录态、当前路由等**低频环境数据** | 高频变化的数据流（见 4.3） |
| ref / useImperativeHandle | 子→父（命令式） | 父持 ref，调子的暴露方法 | focus、scroll、播放/暂停、动画触发 | 用 ref 当数据总线读子组件状态 |
| 全局状态库 | 任意（订阅制） | 外部 store + selector 订阅 | 跨路由、跨模块的业务状态 | 把表单草稿、临时 UI 状态也放全局 |
| URL / 路由参数 | 页面级 | 路由解析 location | 筛选、分页、tab——可分享、可刷新、可回退 | 可分享的状态只存在内存里 |

```mermaid
flowchart TD
    A["两个组件要共享状态"] --> B{"层级多深？"}
    B -->|"直接父子"| C["props + 回调"]
    B -->|"兄弟/堂兄弟"| D["状态提升到最小公共父级"]
    B -->|"跨很多层"| E{"是低频环境数据吗？"}
    E -->|"是（主题/语言/登录态）"| F["Context"]
    E -->|"否（业务数据流）"| G{"需要跨路由共享吗？"}
    G -->|"是"| H["全局状态库"]
    G -->|"否"| I["回退：状态提升，中间层收敛成专用组件"]
    A --> J{"是命令式操作吗？<br/>focus / scroll / 播放"}
    J -->|"是"| K["ref + useImperativeHandle"]
    A --> L{"用户需要分享/回退吗？"}
    L -->|"是"| M["URL / 路由参数"]
```

### 2.2 两个对称的反模式：props 钻井 vs 滥用 Context

**props 钻井**：状态在顶层，消费在五层之下，中间三层全是 `<MidLayer data={data}>` 透传。代价：中间组件被迫知道自己用不到的数据（签名污染），改一处契约牵动一串文件；且中间层根本无法 tree-shake 掉这份耦合。

**滥用 Context**：把一切塞进 Context 之后，数据流向不可见了——读一个组件的数据，要在组件树里向上找 provider，而不是看函数签名。更隐蔽的代价在性能：Context 变化会唤醒**所有**消费组件（4.2 讲机制），高频数据流放进 Context 等于全树重渲染。

**权衡判据**：

| 判据 | 倾向 props 传递 | 倾向 Context |
| --- | --- | --- |
| 数据性质 | 业务数据（订单、列表） | 环境数据（主题、locale、当前用户） |
| 变化频率 | 任意 | 低频（登录、切主题） |
| 中间层语义 | 中间层本就该知道（表单区块） | 中间层不该知道（整页外壳） |

工程实践：**业务数据显式传（或进状态库），环境数据走 Context**。中间层透传组件如果只是管道，要么提升它成为真正有语义的组件，要么用组合直接把分支喂进它（`<Section footer={<PayActions/>}>`），不要为传 props 而传 props。跨页面业务状态选型（Redux/Zustand/Context 的三角权衡）见 [状态管理](state-management.md)。

---

## 3. 复用模式演进：mixin → HOC → render props → Hook

### 3.1 mixin：隐式耦合的第一课

**结论**：mixin（`React.createClass` 时代的 `mixins: [...]`）是 React 复用模式的起点，也是官方最早亲手淘汰的模式——React 15.5（2017-04）弃用 `createClass`，React 16 起移除（迁往独立的 `create-react-class` 包）。

**机制：mixin 为什么必然失败**。mixin 把一堆方法和生命周期钩子「合并」进同一个组件实例：

| 问题 | 具体表现 |
| --- | --- |
| 隐式依赖 | mixin A 调用 mixin B 定义的方法，删掉 B，A 静默坏掉；组件依赖了哪些 mixin、mixin 依赖了谁，无处声明 |
| 命名冲突 | 两个 mixin 都定义 `onChange`，后注册者覆盖前者，不报错 |
| 状态来源不明 | `this.state` 里某个字段是谁初始化的？`this.setState` 被谁调？排查只能全文搜索 |
| 链式恶化 | 因为冲突，后续 mixin 开始加前缀（`_hoverMixin_update`），耦合反而更深 |

Dan Abramov 的《Mixins Considered Harmful》（2016）给出了官方结论：问题不在实现而在模型——**mixin 引入的是隐式耦合，而组件复用需要显式依赖**。此后每一代新模式都在回答同一个问题：怎么让「复用逻辑」显式化。ES6 class（React 0.13，2015-03 引入 class 组件支持）顺势终结了 mixin。

### 3.2 HOC：显式了，但付了四种代价

**结论**：高阶组件（HOC）是「接收组件、返回新组件」的函数——`const Enhanced = withX(Base)`，本质是 React 语义下的装饰器，`react-redux` 的 `connect`、`react-router` 旧版 `withRouter` 都是这个形态。它把 mixin 的隐式合并改成了显式包装，但引入了四种新代价。

```jsx
function withLogging(Base) {
  function WithLogging(props) {
    useEffect(() => { log('mount', props.id); }, [props.id]);
    return <Base {...props} />;
  }
  WithLogging.displayName = `withLogging(${Base.displayName || Base.name || 'Component'})`;
  return WithLogging;
}
const Enh = withLogging(OrderList);   // DevTools 里显示的是 WithLogging
```

**四种代价**（面试高频，逐条对应一个经典库的补丁）：

| 代价 | 表现 | 历史补丁 |
| --- | --- | --- |
| 嵌套地狱 | `withTheme(withAuth(withRouter(Base)))`，DevTools 里全是包装壳，真实组件藏在三层之下 | 无解，只能靠 Hook 根治 |
| 静态方法丢失 | 返回的新组件不带 `Base.staticFn` | `hoist-non-react-statics` 逐个拷贝 |
| ref 不透传 | `ref` 落在包装组件上而不是 `Base`（React 18 及以前 ref 不是 prop） | React 16.3 的 `forwardRef`（见第 5 章） |
| props 名冲突 | 两个 HOC 都注入 `data`，后者静默覆盖前者 | 约定前缀、文档声明——都靠自觉 |

**边界与代价**：HOC 的根因是「包装产生新组件实例」——所有问题（嵌套、ref、静态、props）都源于多出来的这一层壳。

### 3.3 render props：把渲染权交出去

**结论**：render props 是「组件把状态通过函数参数交给调用方渲染」的模式——`<Mouse render={pos => <Cat pos={pos} />} />`，`children` 作为函数是同一件事的语法变体（`<Mouse>{pos => ...}</Mouse>`）。它解决了 HOC 的壳问题：没有包装组件、没有 props 冲突、依赖全部显式在函数签名里。

```jsx
function Mouse({ render }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const onMove = e => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', onMove);
    return () => window.removeEventListener('mousemove', onMove);
  }, []);
  return render(pos);
}

<Mouse render={({ x, y }) => <h1>当前坐标 {x},{y}</h1>} />
```

**边界与代价**：两个。

1. **每次 render 都是一个新函数**。`render={...}` 的箭头函数在父组件每次渲染时重新创建，导致：若消费方对渲染结果做了 `memo`，引用不等、memo 失效；想稳定就得 `useMemo` 把函数缓存起来——模式自己给自己引入了记忆化负担。
2. **嵌套金字塔**。多个 render props 组合时缩进爆炸，可读性随组合数下降。

### 3.4 自定义 Hook：为什么最后赢的是它

**结论**：React 16.8（2019-02）引入 Hooks 后，自定义 Hook 成为复用状态逻辑的主流答案。它赢在改变了复用的单位：**HOC/render props 复用的是「组件实例」（共享同一份状态），Hook 复用的是「逻辑代码」（每个调用点一份独立状态）**。

```jsx
function useMouse() {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const onMove = e => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', onMove);
    return () => window.removeEventListener('mousemove', onMove);
  }, []);
  return pos;
}

// 调用即内联：没有壳、没有命名冲突、签名任意
const pos = useMouse();
```

| 维度 | HOC | render props | 自定义 Hook |
| --- | --- | --- | --- |
| 产出物 | 新组件（壳） | 仍需组件包裹 | 无壳，逻辑内联进组件 |
| 状态归属 | 包装组件（共享） | 源组件（共享） | **调用方组件（独立）** |
| 命名冲突 | props 撞名需约定 | 函数参数天然隔离 | 局部变量天然隔离 |
| DevTools 表现 | 层层包装壳 | 嵌套深 | 组件树干净 |
| 组合方式 | 嵌套函数调用 | JSX 嵌套 | 普通函数调用 |
| 主要代价 | 壳的四宗罪（3.2） | 新函数 + 金字塔 | 依赖数组手工维护；同一组件内调用顺序固定 |

**机制**：Hook 能做到「无壳复用」的前提是 React 把「组件状态」从实例字段改成了「按调用顺序寄存到 fiber 上」的槽位——自定义 Hook 只是把这些槽位的读写逻辑封装成普通函数（寄存机制的完整细节见 [Hooks 机制](hooks-mechanics.md)）。这也是 Hook 的硬边界：只能在组件/Hook 顶层调用，不能放进条件分支——顺序寄存不允许乱序。

**实践**：日常复用（数据获取封装、防抖节流、本地存储同步）一律自定义 Hook；`react-error-boundary`、表单库、路由库的 Hook 化 API 就是这个趋势的体现。

### 3.5 什么时候仍需要 HOC / render props

**结论**：Hook 取代的是「复用**状态逻辑**」，但两种老模式各留了一块 Hook 覆盖不了的地盘。

| 场景 | 为什么 Hook 不行 | 用什么 |
| --- | --- | --- |
| 包装渲染输出本身：错误边界、Suspense、延迟挂载 | Hook 改不了「渲染什么」，只能在组件内部加逻辑 | **HOC**：`withErrorBoundary(Base)` 返回包着边界的组件 |
| 拦截/增强子树渲染：路由守卫、Provider 注入 | 需要控制「渲染结构」而非逻辑 | **HOC** |
| 一个实例的状态服务多个不同形态的消费者 | Hook 每个调用点一份独立状态，反而做不了共享 | **render props**：一个 `<Mouse>` 实例同时喂给多个消费者 |
| 把渲染决定权交给调用方：虚拟列表 `itemRenderer`、表格列渲染 | 数据行形态由使用方定义 | **render props / children 函数** |
| 兼容存量库 API：`connect`、旧版 `withRouter` | 历史 API 仍在服役 | 维持 HOC，新代码不再新写 |

一句话记忆：**Hook 复用逻辑，HOC 复用「组件的包装」，render props 复用「状态实例」**。

---

## 4. Context 深入：机制、坑与状态分片

### 4.1 createContext / useContext 的机制

**结论**：Context 是 React 内置的「向下广播」通道：Provider 在组件树上方声明值，任意深度的 consumer 读取**最近一层** provider 的值。`createContext` 返回的对象本身**不存储业务数据**（官方原文：The context object itself does not hold any information）——它只是一个「标识 + 读写协议」。

**机制**（源码层面，实现细节以 react 仓库为准，react.dev 不承诺内部行为）：

1. `createContext(defaultValue)` 返回一个 context 对象，携带**双值槽** `_currentValue` / `_currentValue2`（`packages/react/src/ReactContext.js`）。双槽是为了支持同一进程里两个渲染器并发工作（primary 如 react-dom、secondary 如 react-art）：两个渲染器各自维护自己的「当前值」，互不串写；`readContext` 按渲染器身份（`isPrimaryRenderer`）取对应槽位（`packages/react-reconciler/src/ReactFiberNewContext.js`）。
2. Provider 渲染时把 `value` 写入对应槽位；consumer 调 `useContext` 时，React 做两件事：返回当前槽位的值、把「这个 fiber 依赖了这个 context」记录到该 fiber 的 `dependencies` 上。
3. **传播**：Provider 的 value 变化时（新旧值用 `Object.is` 比较），React 从 provider 向下遍历子树，找到所有依赖该 context 的 fiber 并强制标记重渲染。

第 3 步是理解 Context 性能模型的关键，官方对外的原文是：

> React automatically re-renders all the children that use a particular context starting from the provider that receives a different `value`. The previous and the next values are compared with the `Object.is` comparison. **Skipping re-renders with `memo` does not prevent the children receiving fresh context values.**

——**`memo`/`useMemo` 的 bailout 拦不住 context 传播**：传播走的是「依赖标记」通道，不是普通的父子重渲染通道。

**defaultValue 的规则**（三个坑全在边界上）：

| 规则 | 官方原文依据 | 工程含义 |
| --- | --- | --- |
| 只在「上方完全找不到匹配 provider」时兜底 | "React only uses this value as a fallback if it can't find a matching provider above" | defaultValue 是「组件在无 provider 环境下（如单测）不崩」的保险，不是初始值 |
| **静态、永不更新** | "The default value never changes" | 想要可变的默认值，必须在 provider 里用 state 实现 |
| `value={undefined}` **不回退** defaultValue | "If there is a `<SomeContext value={undefined}>` component somewhere in the parent tree, the component calling `useContext` *will* receive `undefined`" | provider 存在但值是 undefined，consumer 读到 undefined——「provider 包了但忘了传值」是静默 bug 的高发区 |

**追问：为什么 Context 不是依赖注入（DI）？** DI 容器解决的是「服务解析」：延迟实例化、生命周期作用域、多实例注册。Context 只有「值广播」：没有解析过程（读到的就是 provider 上次渲染写入的值）、没有生命周期、没有多实例作用域。把 Context 当 DI 容器用（塞一堆 service 对象、跨层传回调），会同时失去 DI 的能力和 props 的可追踪性——它就是个广播通道，仅此而已。

### 4.2 三个高频坑

**坑一：inline 对象 value → 全量重渲染。**

```jsx
// ❌ AuthProvider 每次渲染都创建新对象 → Object.is 永不相等 → 所有 consumer 每次都重渲染
<AuthContext value={{ user, setUser }}>{children}</AuthContext>

// ✅ 用 useMemo 稳定引用（官方 Optimizing re-renders 一节的推荐写法）
function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const value = useMemo(() => ({ user, setUser }), [user]);
  return <AuthContext value={value}>{children}</AuthContext>;
}
```

同理，传函数要用 `useCallback`。这是「Context 慢」的头号来源，多数情况下修掉这一条就够了。

> 性能视角与拆分/children 组合手法见 [React 性能优化](performance-optimization.md) §4。

**坑二：模块重复实例。** Provider 与 consumer 必须读到**同一个** context 对象（官方原文要求 `===` 相同）。打包器把某个模块重复打包两份（CJS/ESM 双格式、动态导入拆包）时，会出现「两个 context 对象」——provider 广播到 A，consumer 在听 B，永远收不到。排查手段：在 provider 和 consumer 处打印 context 对象引用是否一致。

**坑三：provider 与 useContext 的作用域。** `useContext` 读的是**组件树上方**的 provider——同一个组件渲染返回的 provider 对自己的 `useContext` 不可见（官方原文：providers returned from the *same* component 不影响自己的读取）。所以「Provider 组件 + 同文件里的消费组件」是合法的，但「组件既是 provider 又读自己」拿不到。

**React 19 归属**：React 19 起可以直接渲染 `<SomeContext value={x}>` 作 provider，`<SomeContext.Provider>` 降级为「React 19 之前的旧写法」（官方尚未标注弃用，但引导新代码用 `<Context>`）。React 19.3 进一步允许 **Server Components** 直接渲染从 `'use client'` 模块导入的 `<Context>`，不再需要包一层 Provider 组件。

### 4.3 为什么 Context 适合「低频全局状态」而非高频数据流

**结论**：Context 的传播粒度是「整个 context」——任何一个消费组件想拿到新值，React 必须标记**所有**消费组件重渲染，且中间的 `memo` 拦不住。因此：变化频率越高、消费组件越多，代价越线性放大。

**机制**：对比两条通道的差异——

| 维度 | Context（广播） | 外部 store + `useSyncExternalStore`（订阅） |
| --- | --- | --- |
| 变化传播 | 唤醒该 context 的**全部** consumer | 只唤醒 selector 结果变化的订阅者 |
| 粒度 | 以 context 为单位 | 以字段/选择函数为单位 |
| memo 拦截 | 拦不住 | 拦得住（订阅在组件级，selector 不变就不渲染） |
| 适合 | 主题、locale、登录态等低频环境数据 | 列表、表单、光标位置等高频业务流 |

鼠标位置、输入框草稿、滚动偏移这类高频状态放进 Context，等于给全树消费组件接了一根「每次移动都响」的广播线；同样的状态放 Zustand 这类 store（底层就是 `useSyncExternalStore` + selector），只有真正消费该字段的组件更新。选型细节见 [状态管理](state-management.md)。

### 4.4 Provider 嵌套与状态分片

**结论**：consumer 读**最近一层** provider 的值（官方原文：innermost corresponding provider）——这既是「局部覆盖」的合法性来源，也要求按「变化频率 + 领域」拆分 context。

```jsx
// React 19 语法：<Context> 直接作 provider；按更新频率分片
const TodosContext = createContext(null);          // 高频：列表数据
const TodosDispatchContext = createContext(null);  // 低频：dispatch 函数引用永远稳定

function TodosProvider({ children }) {
  const [todos, dispatch] = useReducer(todosReducer, []);
  return (
    <TodosDispatchContext value={dispatch}>
      <TodosContext value={todos}>{children}</TodosContext>
    </TodosDispatchContext>
  );
}
// dispatch 单独一个 context：action 派发组件只订阅它，不随列表数据重渲染
```

分片三原则：

| 原则 | 做法 |
| --- | --- |
| 按变化频率分 | 数据与 dispatch 分开； rarely 变的配置单独一个 context |
| 按领域分 | 主题、用户、国际化各自独立 context，不造一个 GodContext |
| 按读取位置分 | 只有一小块子树用的状态，provider 放那块子树头上，别都挂 App 根 |

**边界与代价**：拆太多也有代价——Provider 嵌套层数爆炸（可用组合函数或数组 reduce 收敛样板），且跨 context 的联动要自己编排。分片的收益来自「不同 context 变化频率不同」，如果所有字段总是同时变，拆了白拆。

---

## 5. ref 转发演进：forwardRef → ref as prop

### 5.1 React 18 及以前：ref 是保留属性，必须 forwardRef

**结论**：React 18 及以前，`ref` 不是普通 prop——它被 JSX 处理器单独截获：类组件的 ref 指向实例，DOM 元素的 ref 指向节点，而**函数组件默认拒绝 ref**（拿到的是无意义的值）。要让函数组件把 ref 透传给内部 DOM，必须用 React 16.3（2018-03）引入的 `forwardRef`。

```jsx
// React 18 及以前的唯一写法
const MyInput = forwardRef(function MyInput(props, ref) {
  return <input {...props} ref={ref} />;
});
// forwardRef#render：React 用 (props, ref) 两个参数调用 render 函数
```

四层包装套四层 forwardRef 的嵌套地狱（3.2 的代价之一）就是从这里来的。

### 5.2 React 19：ref 成为普通 prop + cleanup 函数（版本归属：React 19）

**结论**：React 19 完成了 ref 转发的代际更换——**ref 直接作为 prop 传入函数组件**，`forwardRef` 不再必要；同时 ref 回调获得**清理函数**语义。官方博客原文："Starting in React 19, you can now access `ref` as a prop for function components"，并明确 "In future versions we will deprecate and remove `forwardRef`"——官方参考页已加 Deprecated 徽标，但按官方原话是「将在未来版本弃用并移除」，**React 19.0 仍未移除**，存量 forwardRef 代码照常运行。

```jsx
// React 19：ref 就是一个 prop，解构即可
function MyInput({ placeholder, ref }) {
  return <input placeholder={placeholder} ref={ref} />;
}
// 父组件照常使用
<MyInput ref={inputRef} placeholder="邮箱" />
```

**机制要点**：

| 变更 | 内容 | 官方依据 |
| --- | --- | --- |
| ref as prop | 函数组件把 ref 当普通 prop 接收、转发 | React 19 博客 "ref as a prop" 一节 |
| 类组件不变 | "refs passed to classes are not passed as props since they reference the component instance"——类组件 ref 仍指实例，不进 props | React 19 博客 Note |
| `element.ref` 弃用 | 访问 `element.ref` 改用 `element.props.ref` | React 19 升级指南 |
| **ref cleanup 函数** | ref 回调可以返回清理函数；卸载时 React 调清理函数，**不再调 `ref(null)`** | React 19 博客 "ref cleanup functions" |
| cleanup 的适用范围 | "This works for DOM refs, refs to class components, and `useImperativeHandle`" | React 19 博客 |
| 未来计划 | "In future versions, we will deprecate calling refs with `null` when unmounting components" | React 19 博客 Note |

ref cleanup 解决的实际问题是资源释放的对称性——React 18 及以前卸载时以 `null` 回调 ref，清理逻辑只能写在 Effect 里或判断 null：

```jsx
// React 18：挂载/卸载共用一个回调，null 判断承担「卸载」语义
<input ref={node => {
  if (node) node.addEventListener('input', onChange);
  // 卸载时 React 调 ref(null)，这里拿不到节点，监听器清理只能挪去 Effect
}} />

// React 19：返回清理函数，挂载/清理一一对应
<input ref={node => {
  node.addEventListener('input', onChange);
  return () => node.removeEventListener('input', onChange); // 卸载时执行
}} />
```

**边界与代价**：ref 回调从「无返回值」变成「返回清理函数」后，**隐式返回值成了陷阱**——箭头函数单表达式的返回值会被当成清理函数。React 19 的 TypeScript 类型同步收紧：返回任何非清理函数都会被类型拒绝，官方给的迁移是把单表达式改成块体：

```diff
- <div ref={current => (instance = current)} />
+ <div ref={current => { instance = current; }} />
```

配套 codemod：`no-implicit-ref-callback-return`。另一个迁移注意点：开发模式 StrictMode 会在初次挂载时**双调用** ref 回调（模拟 Suspense fallback 替换挂载/卸载一轮），带 cleanup 的回调必须保证清理与挂载严格对称，否则双调用会放大不对称的副作用。

### 5.3 useImperativeHandle：定制暴露面

**结论**：`useImperativeHandle(ref, createHandle, dependencies?)` 让组件决定「父组件通过 ref 拿到什么」——不是 DOM 节点本体，而是 `createHandle` 返回的白名单对象。这是把命令式 API 从「实现细节」收窄为「契约」的官方手段。

```jsx
// React 19 写法：ref 作为 prop + useImperativeHandle
function VideoPlayer({ src, ref }) {
  const videoRef = useRef(null);
  useImperativeHandle(ref, () => ({
    play:  () => videoRef.current.play(),
    pause: () => videoRef.current.pause(),
  }), []);                       // 依赖数组省略时每次渲染重建 handle；用 Object.is 比较
  return <video src={src} ref={videoRef} />;
}
// 父组件：playerRef.current.play() —— 拿不到 video 节点，改 src、调音量等内部细节全部不可达
```

**机制**：React 在 commit 阶段执行 `createHandle` 并把返回值赋给 ref；依赖数组语义与 `useEffect` 相同（数量恒定、内联书写、`Object.is` 比较），依赖变化时重新执行 `createHandle` 换新 handle。

**边界与代价**：官方 pitfall 原话——"Do not overuse refs... If you can express something as a prop, you should not use a ref."。反例是官方给的：Modal 组件暴露 `{ open, close }` 方法，不如接收 `<Modal isOpen={isOpen} />` prop。ref 适合的命令式行为是 props 表达不了的：focus、scrollIntoView、触发动画、选中文本、play/pause。暴露面越窄越好——handle 里的每个方法都是你承诺长期维护的 API。

### 5.4 React 19 起，forwardRef 什么时候才还需要

**结论**：官方参考页没有列出 React 19 中「仍必须用 forwardRef」的场景——**新写的函数组件一律用 ref as prop**。仍会见到 forwardRef 的只剩两类（工程判断，非官方清单）：

| 场景 | 说明 |
| --- | --- |
| 同一份代码要同时兼容 React 18 / 19 的库 | ref-as-prop 在 18 下不生效，库为兼容两个大版本保留 forwardRef 包装 |
| 未迁移的存量代码 | 旧组件仍以 `forwardRef` 定义且功能正常，官方目前只是「不再必要」，尚未移除，可渐进迁移 |

**实践**：团队迁移策略——新代码禁用 forwardRef；官方升级指南未提供 forwardRef codemod，运行时迁移需手工改写（类型层可先用 `npx types-react-codemod@latest preset-19` 处理 ref 相关类型）；`memo(forwardRef(...))` 组合在 19 下可以简化为 `memo`（组件直接接收 ref prop）。手工改写时记得检查 `forwardRef` 的第二个渲染参数被解构到哪了——这是迁移最容易漏的点。

---

## 6. 错误边界 ErrorBoundary：class 组件的最后一块官方拼图

### 6.1 机制：两个生命周期方法

**结论**：ErrorBoundary 是一个定义了 `static getDerivedStateFromError` 或 `componentDidCatch` 的**class 组件**。它的工作方式是「捕获子树的渲染期错误，降级渲染 fallback UI」。

```jsx
class ErrorBoundary extends React.Component {
  state = { error: null };

  static getDerivedStateFromError(error) {  // 渲染阶段：返回要合并进 state 的对象
    return { error };
  }

  componentDidCatch(error, info) {          // commit 阶段：副作用（上报）在这里
    report(error, info.componentStack);     // componentStack：出错组件 + 全部父级的组件栈
  }

  render() {
    if (this.state.error) return this.props.fallback ?? <p>出错了，请重试</p>;
    return this.props.children;
  }
}

<ErrorBoundary fallback={<ChartFallback />}>
  <ExpensiveChart data={data} />
</ErrorBoundary>
```

| 方法 | 阶段 | 职责 | 约束 |
| --- | --- | --- | --- |
| `static getDerivedStateFromError(error)` | 子树渲染抛错时 | 返回 state → 下一轮渲染 fallback | **必须纯函数**；副作用（上报）不允许放这里 |
| `componentDidCatch(error, info)` | 同一错误、commit 阶段 | 上报、日志；`info.componentStack` 可配合 sourcemap 解码 | 不返回值；在其中 `setState` 的旧写法已被弃用，改用上面的静态方法 |

两个方法通常成对出现：前者管「UI 怎么降级」，后者管「错误怎么上报」。React 19 官方示例还演示了 `React.captureOwnerStack()`（仅开发环境可用）辅助定位。

**为什么 React 19 之前函数组件做不了 ErrorBoundary**：错误边界的两个钩子是 class 生命周期——渲染期错误发生时，抛错的组件实例已经不可用，必须有一个**位于其上方、持有 state 的实例**来承载「降级渲染」。函数组件没有实例、其状态随渲染重建，无法在「渲染失败」的中途接管渲染。官方文档明确写着（截至 React 19.3 仍如此）："There is currently no way to write an Error Boundary as a function component."——官方建议只写一个通用 ErrorBoundary 类组件复用，或直接用社区包 `react-error-boundary`（提供 `resetKeys`、`onReset` 等工程化增强）。

### 6.2 捕获范围与四个「抓不到」

**结论**：ErrorBoundary 只捕获**渲染管线内**的错误。官方列出的抓不到清单（原文归纳）：

| 抓不到的错误 | 原因 | 兜底手段 |
| --- | --- | --- |
| 事件处理器抛错 | 事件回调是普通 JS 调用，不在渲染批次里 | 回调内 try/catch；window.onerror |
| **异步代码**（`setTimeout`、`requestAnimationFrame` 回调、Promise 链） | 抛错发生在渲染提交之后的宏/微任务里，React 渲染器已退出 | 各自 catch + 上报；见 Q1 |
| 服务端渲染（SSR） | SSR 是一次性字符串生成，没有「边界降级」的时机 | 服务端 try/catch + 框架层降级（见 [SSR 与 Server Components](ssr-and-server-components.md)） |
| **ErrorBoundary 自身**抛错 | 边界管不了自己 | 向上冒泡给上一个边界——边界需要嵌套 |

官方「抓不到」四类之外**唯一官方标注的例外**是 `startTransition`：`useTransition` 返回的 `startTransition` 里抛出的错误**会**被 ErrorBoundary 捕获（官方文档明确标注）——因为 transition 的更新仍在 React 渲染管线内执行。lazy / `use` 的 Promise rejection 同样会被边界处理（见 7.2）：它们本质仍是渲染期 throw，不属于「抓不到」清单。

```mermaid
flowchart TD
    E["错误发生"] --> R{"发生在渲染管线内吗？"}
    R -->|"渲染期 / commit 期<br/>（render、生命周期、useTransition 内）"| B{"上方有 ErrorBoundary？"}
    B -->|"有"| C["getDerivedStateFromError 渲染 fallback<br/>componentDidCatch 上报"]
    C --> L["onCaughtError 根回调（React 19+）"]
    B -->|"没有"| U["onUncaughtError 根回调<br/>默认：window.reportError + console.error"]
    R -->|"渲染管线外<br/>（事件回调、setTimeout、Promise）"| W["普通 JS 异常<br/>window.onerror / unhandledrejection"]
```

**实践**：第三方库在渲染期 throw（如图表组件数据畸形）是 ErrorBoundary 的主战场；而业务代码里 90% 的错误其实在事件回调和异步任务里——完整的错误体系必须三层都有：渲染层靠边界、事件层靠 try/catch 约定、异步层靠统一的任务包装器。

### 6.3 React 19 的根级错误回调：onCaughtError / onUncaughtError / onRecoverableError

**结论**（版本归属：React 19）：React 19 起渲染错误不再「先被边界处理、再原样重抛到控制台」——升级指南原文：未被边界捕获的错误走 `window.reportError`，被边界捕获的走 `console.error`，重复噪音消失。同时 `createRoot` 新增三个根级回调承接上报需求：

| 选项 | 触发时机 | 参数 |
| --- | --- | --- |
| `onCaughtError` | React 在 ErrorBoundary 中捕获错误时 | `error` + 含 `componentStack` 的 `errorInfo` |
| `onUncaughtError` | 错误抛出且无边界捕获时 | 同上 |
| `onRecoverableError` | React 自动恢复的错误（如 hydration 不匹配后客户端重渲染） | 同上；原始原因在 `error.cause` |

```jsx
createRoot(document.getElementById('root'), {
  onCaughtError: (error, errorInfo) => reportToSentry(error, errorInfo.componentStack),
  onUncaughtError: (error, errorInfo) => reportToSentry(error, errorInfo.componentStack),
  onRecoverableError: (error) => warn('recovered', error),
}).render(<App />);
```

**边界**：这三个选项只能传给 `createRoot`/`hydrateRoot`（传给 `root.render` 会报错），且默认行为是把所有错误打 console——生产环境自定义 handler 时，开发环境应保留默认行为以便调试。

### 6.4 边界粒度与上报实践

**结论**：错误边界的粒度按「可独立降级的 UI 单元」划分，官方原文明确 "You don't need to wrap every component into a separate Error Boundary."——全包等于没包（任何一处出错整页都是 fallback，边界失去「局部降级」的意义）。

| 粒度 | 位置 | 意义 |
| --- | --- | --- |
| 页面级 | 路由出口外层 | 最后防线：整页白屏兜底 + 重试按钮 |
| 组件簇级 | 图表、评论区、推荐流等独立功能块 | 局部降级：一块坏了，其余页面可用 |

**上报实践**：`componentDidCatch` 里上报 `error + info.componentStack`（生产环境 componentStack 是压缩名，需 sourcemap 解码）；根级 `onCaughtError`/`onUncaughtError` 做统一收口，避免每个边界各写一份上报；对可恢复错误（hydration 修复）单独打点，别混进致命错误看板。fallback UI 至少提供「重试」动作（`react-error-boundary` 的 `resetKeys`/`resetErrorBoundary` 就是为此设计）。

---

## 7. Portal 与 lazy/Suspense：DOM 逃逸与加载边界

### 7.1 createPortal：只改 DOM 位置，不改 React 树语义

**结论**：`createPortal(children, domNode, key?)` 把 children 渲染进任意已存在的 DOM 节点。它只改变 DOM 的**物理位置**，React 树的一切语义——context 读取、事件冒泡、组件父子关系——全部沿**逻辑（React）树**走。

官方两段关键原文：

> "Events from portals propagate according to the React tree rather than the DOM tree."

> "A portal only changes the physical placement of the DOM node. In every other way, the JSX you render into a portal acts as a child node of the React component that renders it."

```jsx
function Modal({ children, onClose }) {
  // domNode 必须已存在：用 state 在挂载后再创建（直接 document.body.appendChild 到 render 里是 SSR 不安全且时序不稳）
  const [node] = useState(() => {
    if (typeof document === 'undefined') return null;   // SSR 侧不创建
    const el = document.createElement('div');
    return el;
  });
  useEffect(() => {
    if (!node) return;
    document.body.appendChild(node);
    return () => document.body.removeChild(node);
  }, [node]);
  if (!node) return null;
  return createPortal(
    <div className="modal-overlay" onClick={onClose}>{children}</div>,
    node
  );
}
```

| 边界 | 说明 |
| --- | --- |
| domNode 必须已存在 | 更新时换成另一个节点会导致 portal 内容**重建**（状态丢失） |
| 事件冒泡按 React 树 | portal 内的点击会触发逻辑父级的 `onClick`——需要时在 portal 内 `stopPropagation` 或把 portal 在 React 树中上移 |
| context 沿 React 树 | portal 内的组件读到的仍是**逻辑父级**的 provider，不受 DOM 位置影响 |
| 可访问性 | 模态框需管理键盘焦点，遵循 WAI-ARIA Modal 规范（官方文档明确提示） |

典型用途：模态框/tooltip 逃出父级的 `overflow: hidden` 与 z-index 上下文；渲染进非 React 管理的 DOM（第三方地图弹层）。

**姊妹机制（版本归属：React 19）**：文档级 metadata 同属「写在组件树里、渲染到别处」的家族——React 19 起在任意组件里渲染 `<title>`/`<meta>`/`<link>`，React 自动把它们提升（hoist）到文档 `<head>`，且兼容纯客户端、流式 SSR 与 Server Components。Portal 是「DOM 逃逸」，metadata hoist 是「head 提升」，两者都不改变组件树的逻辑结构。

### 7.2 React.lazy + Suspense：组件级代码分割

**结论**：`lazy(load)` 把组件的代码加载推迟到**首次渲染该组件时**，配合 `<Suspense>` 提供加载占位。代码分割本身由打包器完成——`lazy` 的 `load` 里是动态 `import()`，打包器据此拆 chunk。

```jsx
import { lazy, Suspense } from 'react';

// 必须在模块顶层声明；组件内部声明会导致每次渲染重建 lazy 组件、状态全丢
const Chart = lazy(() => import('./Chart'));

<Suspense fallback={<ChartSkeleton />}>
  <Chart data={data} />
</Suspense>
```

**机制要点**（react.dev/lazy 核验）：

| 要点 | 内容 |
| --- | --- |
| `load` 签名 | 无参数，返回 Promise/thenable；resolve 值必须形如 `{ default: Component }` |
| 缓存 | Promise 与 resolve 结果都会被缓存，`load` 只调用一次 |
| 挂起 | 代码未就绪时渲染该组件会 suspend，触发最近的 Suspense 边界 |
| 失败 | Promise reject 时，React 把拒绝原因 **throw 给最近的 ErrorBoundary**——chunk 加载失败要配边界 |
| 导出形态 | 被导入模块必须是 default export；named export 用 `.then(m => ({ default: m.Chart }))` 适配 |

**SSR 注意**：`lazy` + 动态 `import()` 的客户端代码分割与 SSR 的组合长期受限（旧官方文档明确写过 "React.lazy and Suspense are not yet available for server-side rendering"）；现代解法走 Server Components 流式渲染或框架层方案（见 [SSR 与 Server Components](ssr-and-server-components.md)）。

### 7.3 Suspense 边界设计

**结论**：Suspense 边界的粒度应该对齐「用户要经历的加载序列」，官方原文："Don't put a Suspense boundary around every component. Suspense boundaries should not be more granular than the loading sequence that you want the user to experience."

三个设计要点：

1. **边界决定「谁和谁一起出现」**：嵌套边界控制渐进式显示；相邻内容想同时亮相就放同一个边界里。React 会把就绪时间接近的边界合并揭示（相邻揭示间隔有 300ms 节流）。
2. **fallback 自己挂起时交给上层**：fallback 渲染中再 suspend，会激活最近的**父级**边界——顶层放一个无 spinner 的 `fallback={null}` 兜底是常见做法。
3. **边界可自由增删移动**：官方原文承诺边界增删不影响其余行为—— loading 序列重构时不用怕动边界。

挂起机制（`use` 读 Promise、流式 SSR、触发条件与恢复时机）属于并发渲染的整体设计，细节链见 [React 19 与并发特性](react19-and-concurrency.md)，本文不重复展开。

---

## 8. 高频追问集

**Q1：ErrorBoundary 为什么抓不到 useEffect 里的异步错误？**
期望答案：ErrorBoundary 捕获的是**渲染管线内**的异常——React 在渲染/commit 过程中有完整的错误传播与降级机制。而 `useEffect` 里 `setTimeout` 回调、Promise 链的异常发生在渲染提交之后的宏/微任务里，React 渲染器早已退出当次渲染，异常就是一个普通 JS 异常，走 `window.onerror` / `unhandledrejection`。例外是 `useTransition` 的 `startTransition` 内的错误会被边界捕获，因为更新仍在管线内执行。补一句工程方案：异步任务统一包装（catch 后 setState 触发受控降级，或用 react-error-boundary 的 `useErrorBoundary` 手动抛）。

**Q2：children 作为函数的组件怎么设计？**
期望答案：这就是 render props 的 children 变体。设计三步：约定函数签名（参数就是「受控数据 + 操作」）；组件内持有状态并把参数传给 `children(...)`；TypeScript 泛型标注参数类型。注意两点：调用方传入的函数每次渲染都是新引用，组件内部若想 memo 优化结果，需自行比较——这也是 render props 让位于 Hook 的原因之一；多消费者共享一个实例状态时它仍是正解（见 3.5）。

**Q3：怎么给第三方 DOM / 组件暴露 imperative API？**
期望答案：React 19 路径——`function Widget({ ref })` 接收 ref prop，内部 `useRef` 持有真实节点，`useImperativeHandle(ref, () => ({ focus, scrollIntoView, ... }), deps)` 暴露白名单方法。原则：暴露面最小化（父组件不该摸到 DOM 本体）；能用 prop 表达的（`isOpen`、`active`）不要用 ref；需要清理的监听器放在 ref cleanup 函数里（React 19）或 Effect cleanup 里。React 18 及以前用 `forwardRef` 包一层再 `useImperativeHandle`。

**Q4：lazy 组件必须放 Suspense 里吗？**
期望答案：是。官方文档要求把 lazy 组件**或它的任意父级**包进 `<Suspense>`；没有任何边界时，加载期间的挂起会直接报错（"A component suspended while rendering, but no fallback UI was specified."）。边界可以包在路由层、布局层等任意祖先上，不必紧贴 lazy 组件。另两点：加载失败（chunk 404/网络断）不会走 Suspense，而是 throw 给最近的 ErrorBoundary，所以 `Suspense` 外通常还要套错误边界；SSR 场景 `lazy` 受限，走 RSC/框架方案。

**Q5：Context 是依赖注入吗？**
期望答案：不是。DI 有服务解析（延迟实例化、生命周期、多实例作用域），Context 只有「值广播」——consumer 读到的就是 provider 上一次渲染写入的值，没有解析、没有生命周期。把 Context 当 DI 容器塞 service 对象，会同时丢掉 DI 的能力和 props 的可追踪性。它适合的是主题/locale/登录态这类低频环境数据。

**Q6：为什么 memo 拦不住 Context 引起的重渲染？**
期望答案：普通重渲染可以靠 props 相等（`Object.is`） bailout，但 Context 走的是「依赖标记」传播：provider 的 value 变化时，React 从 provider 向下把所有依赖该 context 的 fiber 强制标记重渲染，`memo` 的 bailout 不在传播路径上（官方文档原话：Skipping re-renders with memo does not prevent the children receiving fresh context values）。工程解法是拆 context（数据/dispatch 分片）或改用外部 store 的 selector 订阅。

**Q7：React 19 的 ref 变化，迁移要注意什么？**
期望答案：四点——① `forwardRef` 不再必要，新代码直接 `function C({ ref })`，官方参考页已加 Deprecated 徽标（官方原话「将在未来版本弃用并移除」，React 19.0 仍未移除）；② ref 回调可返回清理函数，卸载不再回调 `ref(null)`（这一步将来也会弃用）；③ 隐式返回值是陷阱：`ref={node => (map.set(k, node))}` 这类单表达式写法会被 TS 类型拒绝，要改成块体，codemod 是 `no-implicit-ref-callback-return`；④ 类组件行为不变（ref 仍指实例、不进 props），`element.ref` 访问改用 `element.props.ref`。

**Q8：为什么 React 坚持「组合优于继承」？**
期望答案：组件需要复用的三样东西——渲染结构、状态逻辑、行为决定权——继承只能覆盖前两者的一部分，且以「子类知道父类实现细节」为代价（封装被穿透）；组合把这三种复用全部表达为显式契约（children/插槽、自定义 Hook、props 回调）。官方旧文档的实践结论：成千上万个组件里没有出现值得用继承的场景。React 19 甚至移除了模块模式工厂组件，进一步收敛「组件 = 函数（或类）」。

---

## 9. 参考资料

**官方文档（react.dev）**

- forwardRef（官方参考页已加 Deprecated 徽标：React 19 起不再必要，原话「将在未来版本弃用并移除」，React 19.0 仍未移除）：<https://react.dev/reference/react/forwardRef>
- useImperativeHandle：<https://react.dev/reference/react/useImperativeHandle>
- createContext：<https://react.dev/reference/react/createContext>
- useContext（defaultValue 与 undefined 行为、memo 与重渲染）：<https://react.dev/reference/react/useContext>
- createPortal：<https://react.dev/reference/react-dom/createPortal>
- Component API（getDerivedStateFromError / componentDidCatch / 错误边界）：<https://react.dev/reference/react/Component>
- lazy：<https://react.dev/reference/react/lazy>
- Suspense：<https://react.dev/reference/react/Suspense>
- createRoot（onCaughtError / onUncaughtError / onRecoverableError）：<https://react.dev/reference/react-dom/client/createRoot>
- React 19 发布博客（ref as a prop、ref cleanup、document metadata）：<https://react.dev/blog/2024/12/05/react-19>
- React 19 升级指南（legacy context / string refs / propTypes / defaultProps 移除、错误处理变更）：<https://react.dev/blog/2024/04/25/react-19-upgrade-guide>
- React 19.3 发布博客（2026-09-09；Server Components 直接渲染 `<Context>`）：<https://react.dev/blog/2026/09/09/react-19-3>
- 组合 vs 继承（legacy 文档，官方立场出处）：<https://legacy.reactjs.org/docs/composition-vs-inheritance.html>
- 深层传递数据（Context 学习篇）：<https://react.dev/learn/passing-data-deeply-with-context>
- 组件间共享状态（状态提升学习篇）：<https://react.dev/learn/sharing-state-between-components>

**社区资源**

- react-error-boundary（官方文档推荐的社区错误边界包）：<https://github.com/bvaughn/react-error-boundary>
- hoist-non-react-statics（HOC 静态方法丢失的通用补丁）：<https://github.com/mridgway/hoist-non-react-statics>
- Mixins Considered Harmful（Dan Abramov，2016）：<https://reactjs.org/blog/2016/07/13/mixins-considered-harmful.html>

**源码锚点**

- 官方 API（react.dev 参考页为准）：`forwardRef#render`、`useImperativeHandle`、`createContext`、`useContext`、`createPortal`、`lazy`、`Suspense`、`static getDerivedStateFromError`、`componentDidCatch`、`createRoot` 的 `onCaughtError` / `onUncaughtError` / `onRecoverableError`
- 内部实现（随版本演进，以仓库当前代码为准，react.dev 不承诺）：context 对象结构与双值槽 —— `packages/react/src/ReactContext.js`；`readContext` / provider 值传播 —— `packages/react-reconciler/src/ReactFiberNewContext.js`

**兄弟专题**：[JSX 与虚拟 DOM](jsx-and-virtual-dom.md)、[Hooks 机制](hooks-mechanics.md)、[Effects 与生命周期](effects-and-lifecycle.md)、[性能优化](performance-optimization.md)、[事件系统与表单](event-system-and-forms.md)、[状态管理](state-management.md)、[React 19 与并发特性](react19-and-concurrency.md)、[SSR 与 Server Components](ssr-and-server-components.md)

---

## 附：一页速记

**设计原则**
1. 组合优于继承是官方立场：复用结构用 children/插槽，复用逻辑用 Hook，复用行为用回调；继承穿透封装，无一胜场。
2. props 是契约：只读、单向、显式；React 19 移除函数组件 defaultProps 与 propTypes → ES6 默认参数 + TS。
3. 状态归属：渲染要用的进 state（最小公共父级），渲染不用的进 ref，跨树共享的提升/Context/状态库；同一状态绝不存两份。

**通信通道**
4. 六条通道：props/回调（父子）、状态提升（兄弟）、Context（跨层低频广播）、ref（命令式逃生舱）、状态库（订阅制业务流）、URL（可分享状态）。
5. props 钻井与滥用 Context 是对称反模式：业务数据显式传，环境数据走 Context。

**复用演进**
6. mixin 死于隐式耦合（15.5 弃用、16 移除）；HOC 四宗罪：嵌套地狱、静态方法丢失、ref 不透传、props 撞名。
7. render props 灵活但每次 render 新函数；Hook 赢在「复用逻辑而非实例」：无壳、无冲突、独立状态。
8. Hook 复用逻辑、HOC 复用「组件的包装」、render props 复用「状态实例」——三者各留一块地盘。

**Context**
9. context 对象不存数据；defaultValue 只在无 provider 时兜底、静态永不更新；`value={undefined}` 不回退 defaultValue。
10. provider value 用 Object.is 比较；变化时唤醒**全部** consumer，memo 拦不住 → 值用 useMemo、函数用 useCallback。
11. 高频数据流别进 Context：要么分片（数据/dispatch 分开），要么换 `useSyncExternalStore` 系 store 的 selector 订阅。
12. React 19 起 `<Context value>` 直接作 provider；19.3 起 Server Components 可直接渲染 `'use client'` 模块导出的 Context。

**ref 与错误边界**
13. React 19：ref 是普通 prop，forwardRef 不再必要（参考页已加 Deprecated 徽标，官方称未来版本弃用并移除，19.0 仍未移除）；ref 回调可返回清理函数，卸载不再调 `ref(null)`；类组件不变。
14. useImperativeHandle 暴露白名单方法；能用 prop 表达的就别用 ref。
15. ErrorBoundary 只能是 class 组件（截至 19.3）：getDerivedStateFromError 管降级、componentDidCatch 管上报；抓不到事件回调、异步回调、SSR、自身错误；`startTransition` 内的例外会被捕获。
16. React 19 根级回调 onCaughtError / onUncaughtError / onRecoverableError 承接统一上报；边界按「可独立降级的 UI 单元」划分。

**Portal 与加载**
17. createPortal 只改 DOM 物理位置：context 沿 React 树、事件沿 React 树冒泡；domNode 必须已存在，换节点即重建。
18. lazy 必须在模块顶层声明、必须落在某个 Suspense 边界内（否则报 no fallback UI 错误）；加载失败 throw 给最近的 ErrorBoundary；SSR 场景受限，走 RSC/框架方案。

**一句话**
> 组件设计的全部功夫，是决定「数据走哪条通道、错误在哪一层降级、命令式藏在哪里」——通道选对了，组件自然松耦合；通道选错了，再多抽象都是在错误的管道上打补丁。
