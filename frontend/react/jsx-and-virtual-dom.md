# JSX 与虚拟 DOM：从语法糖到渲染输入

> 一句话概括：JSX 是一段编译期语法糖，编译产物是对 `jsx()`/`createElement()` 的普通函数调用，执行结果是一棵普通对象树（ReactElement）——这棵树就是渲染的输入；
> 理解「JSX → 编译 → element 树 → diff → 提交」这条链路，就能回答「虚拟 DOM 是什么、不是什么、什么时候它不是最优解」这三个面试必考题。

预计阅读时间：大约 50 分钟

所属主题：[React 常见面试题总结](summary.md)

本文以 React 19.3（2026-09-09 GA，最新稳定版）为基线。React 17 的 New JSX Transform、React 18/19 各 minor 的特性归属单独注明；源码锚点用 `文件名#函数名` 标注，以 [facebook/react](https://github.com/facebook/react) 仓库为准，未核实处用官方文档表述代替。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.4、2.1、3.1、4.1~4.3、5.1 | JSX 编译成什么、element 有哪些字段、虚拟 DOM 是什么、JSX 和 HTML 差在哪 |
| 中级（1~3 年） | 1.2~1.3、2.2~2.3、3.2~3.3、4.4、5、7 | 两套 runtime 产物对比、`$$typeof` 设计、渲染管线与成本账、XSS 边界、覆盖顺序 |
| 高级（3 年+） | 2.2~2.3、3.3、5.3、6.1~6.2、7 | 源码锚点与 dev/prod 差异、快照模型、key 与 spread 优先级、模板编译优化的对标 |
| 选型/架构 | 3.1、3.3、6、8 | 什么时候 JSX 不是最优、React Compiler 补了什么、渲染输入模型的跨平台价值 |

目录：

1. JSX 本质：编译期语法糖，不是运行时模板
2. ReactElement：虚拟节点的真实结构
3. 虚拟 DOM：是什么、不是什么、为什么需要
4. JSX 与 HTML 的差异边界
5. props 展开的陷阱：覆盖顺序
6. 选型视角：什么时候 JSX 不是最优
7. 高频追问集
8. 参考资料

---

## 1. JSX 本质：编译期语法糖，不是运行时模板

### 1.1 从两份编译产物看起

**结论**：JSX 不是字符串模板，也不在浏览器里被「解析」。它在**编译期**被 Babel/SWC 等工具改写成普通 JS 函数调用，运行时执行这些调用得到对象树。所以 JSX 的全部能力与全部限制，都来自「它能改写成什么样的函数调用」——条件渲染、列表渲染没有专门语法，因为它们本来就只是表达式。

同一段源码：

```jsx
// Nav.jsx
function Nav({ items, activeId }) {
  return (
    <nav className="nav">
      <Logo active={activeId === 0} />
      {items.map((item) => (
        <a key={item.id} href={item.href}>{item.label}</a>
      ))}
    </nav>
  );
}
```

**classic runtime 产物**（编译目标 `runtime: "classic"`，React 17 之前的唯一形态）：

```js
import React from "react";

function Nav({ items, activeId }) {
  return React.createElement(
    "nav",
    { className: "nav" },
    React.createElement(Logo, { active: activeId === 0 }),
    items.map((item) =>
      React.createElement("a", { key: item.id, href: item.href }, item.label)
    )
  );
}
```

**automatic runtime 产物**（React 17 引入的 New JSX Transform，现代脚手架默认）：

```js
import { jsx as _jsx, jsxs as _jsxs } from "react/jsx-runtime";

function Nav({ items, activeId }) {
  return _jsxs("nav", {
    className: "nav",
    children: [
      _jsx(Logo, { active: activeId === 0 }),
      items.map((item) =>
        _jsx("a", { href: item.href, children: item.label }, item.id)
      ),
    ],
  });
}
```

三处立即可见的差异：

| 差异点 | classic | automatic |
| --- | --- | --- |
| 是否需要 `import React` | **必须**（`createElement`/`React.Fragment` 标识符要在作用域内） | 不需要，只按需引入 runtime 函数 |
| children 传递方式 | 位置参数，逐个传入 | 写进 `props.children` |
| key 的位置 | 留在 config 里（`{ key: item.id }`） | 第三个参数 `maybeKey` |
| 多子元素 | 一律 `createElement` | 字面量写出的静态多子节点用 `jsxs`（children 是静态数组），单个/动态子节点用 `jsx` |

`jsxs` 与 `jsx` 的拆分只服务于**开发态告警**：静态 children 数组的元素个数在源码里就确定了，开发态可以对每个孩子做 key 校验并冻结数组；生产构建中两者都落到同一个 `jsxProd` 实现（`ReactJSXElement.js` 中只导出 `jsxProd`，见 1.3），语义完全一致。

### 1.2 classic runtime：React.createElement

**结论**：`createElement(type, config, ...children)` 是「把 JSX 翻译成对象」的原始实现，行为上有四条固定规则，每一条都能在源码里指认。

机制（源码锚点：React 19.3 起位于 `packages/react/src/jsx/ReactJSXElement.js#createElement`；React 18.x 及更早版本位于 `packages/react/src/ReactElement.js`——阅读旧版源码注意路径迁移）：

1. **key 被提取**：`config.key` 有效时执行 `key = '' + config.key`，key 从此不在 props 里（也解释了为什么数字 key 与字符串 key 等价——统一转字符串）；
2. **保留字段被过滤**：`key`、`__self`、`__source` 不会进入 props。源码注释明确「运行时已不再使用 `__self`/`__source`」——React 16~18 的开发态会往编译产物里注入这两个源码位置字段，**React 19 起运行时不再接收**；
3. **children 是位置参数**：第三参往后的实参收集成数组覆盖 `config.children`——所以 JSX 里显式写的 children 永远赢过 spread 带进来的 `props.children`（见 5.2）；
4. **defaultProps 兜底**：config 里缺的属性从 `type.defaultProps` 补齐。注意版本归属：**React 19 起函数组件的 `defaultProps` 已移除（被静默忽略）**，官方建议改用 ES6 参数默认值，类组件仍支持。

**边界与代价**：classic 产物要求 `React` 必须在作用域内，哪怕源码一行都没直接用 React——大量「只为编译产物存在的 import」进入打包体积；children 逐个传参也意味着每次调用都要走一遍 rest 参数收集。这是 React 17 换掉它的动机。

### 1.3 automatic runtime：jsx()/jsxs()

**结论**：React 17（2020-10）随 New JSX Transform 引入 `jsx`/`jsxs`（开发态另有 `jsxDEV`），JSX 不再要求 `import React`，编译产物直接调用 runtime 函数。

机制（源码锚点：实现位于 `packages/react/src/jsx/ReactJSXElement.js#jsxProd` / `#jsxDEV`，入口映射在 `packages/react/src/jsx/ReactJSX.js`，npm 入口为 `packages/react/jsx-runtime.js`）：

- 签名 `jsx(type, config, maybeKey)`：`maybeKey` 先取值，若 `config.key` 存在则**覆盖**它——这个设计专门用于保持 key 与 spread 的优先级语义（见 5.3）；
- `config` 中没有 `key` 时，props 直接复用传入的 config 对象（不拷贝）；有 key 时才拷贝并剔除 key。所以 JSX 元素的 props 引用敏感：**调用后不要再改这个对象**；
- `jsx` 系列完全不碰 `ref`——React 19 起 ref 就是普通 prop（见 2.3）；
- 开发态统一走 `jsxDEV(type, config, maybeKey, isStaticChildren)`：`isStaticChildren` 决定 key 校验方式，静态 children 数组会被 `Object.freeze`（仅 dev）。

**版本归属**（高频考点，答错扣分）：

| 事件 | 版本 |
| --- | --- |
| `createElement` 与 classic transform | React 0.x 以来一直如此，至今保留（类组件、手写 element 场景仍在用） |
| New JSX Transform（`jsx`/`jsxs`、免 import React） | **React 17.0（2020-10）**，官方博客 2020-09-22 预告 |
| `__source`/`__self` 开发态注入不再被运行时读取 | React 19 |
| ref 作为普通 prop 传递（无需 `forwardRef` 包装） | React 19 |

**实践**：工具链侧由 Babel（`@babel/plugin-transform-react-jsx`，`runtime: "classic" | "automatic"`）或 SWC 完成；Vite 走 `@vitejs/plugin-react`（Babel）或 `@vitejs/plugin-react-swc`（SWC），Next.js 用 SWC（Turbopack 同源），现代脚手架默认 automatic。排查「忘写 import React」类问题时先确认 runtime 配置——automatic 项目里这个报错通常另有原因。

---

## 2. ReactElement：虚拟节点的真实结构

### 2.1 元素字段速查

**结论**：一个 ReactElement 就是一个普通 JS 对象，五个字段描述「渲染成什么、带什么数据」。它既不是 DOM 节点，也不是组件实例——组件实例在渲染阶段才存在。

生产构建中元素的字面量（`ReactJSXElement.js#ReactElement`，verbatim）：

```js
element = {
  // This tag allows us to uniquely identify this as a React Element
  $$typeof: REACT_ELEMENT_TYPE,

  // Built-in properties that belong on the element
  type,
  key,
  ref,

  props,
};
```

| 字段 | 取值 | 说明 |
| --- | --- | --- |
| `$$typeof` | `Symbol.for('react.transitional.element')`（React 19+；16~18 为 `Symbol.for('react.element')`） | 身份标记，见 2.2 |
| `type` | 字符串（宿主标签 `'div'`）/ 函数（函数组件）/ class / Fragment、lazy、memo、forwardRef 等包装对象 | 「渲染成什么」 |
| `props` | 对象 | children 只是 `props.children`，没有任何特殊性 |
| `key` | 字符串或 `null` | 从 JSX 中提取（`'' + key`），**永远不在 props 里**；同层级兄弟比较用，详见 [diff 与 key](diff-and-keys.md) |
| `ref` | React 19：普通 prop（`props.ref`），`element.ref` 为兼容保留；16~18：独立字段 | React 19 开发态直接读 `element.ref` 会得到弃用警告，应读 `props.ref` |
| `_owner` | 仅开发构建存在 | 记录创建该元素的组件，用于开发态告警定位 |

**边界与代价**：元素是不可变的**快照**——每次渲染执行组件函数都会为整棵子树创建新对象。`createElement`/`jsx` 不会替你复用任何东西，「每次渲染重建整棵树」是默认行为，也是 React Compiler 要消除的代价（见 6.2）。

**追问：元素和 Fiber 节点是什么关系？** 元素是「输入」（声明了要什么），Fiber 节点是「工作单元」（React 内部为它建的持久化调度/副作用载体）。每次渲染输入可以全新，Fiber 树跨渲染复用。机制详见 [Fiber 架构](fiber-architecture.md)。

### 2.2 $$typeof 与 Symbol.for：防伪造设计

**结论**：`$$typeof` 用 `Symbol.for()` 而不是字符串常量，这套「身份标记防注入」设计自 React 0.14 引入（React 16 延续）：**JSON 伪造不了 element，跨 iframe 判断不失效**。

机制：

- `Symbol.for(key)` 读写**全局符号注册表**：相同字符串在同一 JS 引擎的所有 realm（iframe、`vm` 沙箱）之间返回同一个 Symbol——React 元素跨 iframe 传递时，`isValidElement` 的判断依然成立（`ReactJSXElement.js#isValidElement` 做 `$$typeof` 全等比较）；`Symbol('react.element')` 做不到跨 realm 一致，`'react.element'` 字符串做得到但（见下一条）不安全；
- `JSON.parse` 产生不了 Symbol：JSON 只能携带字符串、数字等原始值。如果 `$$typeof` 是普通字符串，一段被注入的 JSON（例如服务端把用户可控内容序列化后下发）就可能被误认成合法 element，让伪造的 `type`/`props` 进入渲染流程；换成 Symbol 后这条伪造通道被堵死；
- 版本注记：`$$typeof` 标记自 React 0.14 引入，修复 0.13 时代元素可被 JSON 伪造的注入洞，彼时无 Symbol、退化为魔数 `0xeac7`；React 16 起取值 `Symbol.for('react.element')`；**React 19 起产物切换为 `Symbol.for('react.transitional.element')`**（本文对 react@19.0.0 与 react@19.3.0 的 npm 产物均核验过），旧字符串在源码中以 `REACT_LEGACY_ELEMENT_TYPE` 保留兼容口径。业务代码不该硬编码这个字符串，统一走 `isValidElement`。

**边界与代价**：`$$typeof` 是「降低注入面」的设计，**不是安全边界**。真正的注入风险——HTML 注入、`javascript:` URL、表达式注入——不因为 Symbol 存在而消失，防线在转义、消毒与 CSP（见 4.4）。另外 RSC 场景下元素要跨网络序列化，走的是专用 Flight 协议而不是 JSON 直接塞 `$$typeof`，机制见 [SSR 与 Server Components](ssr-and-server-components.md)。

### 2.3 props 只读与不可变约定

**结论**：props 在约定上不可变，React 只在**开发构建**做弱强制（浅冻结）；生产构建完全不冻结，靠组件自律。组件必须把 props 当快照用——要「修改」，渲染新的。

机制（源码核验）：

```js
// ReactJSXElement.js#ReactElement —— 开发构建分支
if (Object.freeze) {
  Object.freeze(element.props);
  Object.freeze(element);
}
```

| 场景 | 行为 |
| --- | --- |
| 开发构建 | `Object.freeze(element.props)` + `Object.freeze(element)`，**浅冻结**：改顶层属性抛错（严格模式），嵌套对象不受保护 |
| 生产构建 | 不冻结，改动静默生效——但下一次渲染的快照不会包含你的改动，等于制造「幽灵状态」 |
| 父组件的 props 对象 | 元素 props 与你在 JSX 里传的对象可能是**同一个引用**（1.3：无 key 时不拷贝），改它等于改父组件的数据 |

**实践与追问**：

- 「为什么不全量深冻结？」深冻结每个对象成本高（遍历 + `Object.freeze` 本身开销），React 选择约定 + 开发态浅冻结的折中；
- children 同理：开发构建对静态 children 数组、`createElement` 的多 children 数组做 `Object.freeze`，生产不冻；
- props 只读的完整纪律（不可变更新、为什么不能 `props.items.push(...)`）见 [state-management.md](state-management.md)；它与「每次渲染是快照」互为因果，也是 React Compiler 能做静态分析的前提（见 6.2）。

---

## 3. 虚拟 DOM：是什么、不是什么、为什么需要

### 3.1 先划清是什么与不是什么

**结论**：虚拟 DOM 是「用内存中的普通对象描述 UI」的数据结构——在 React 里就是 ReactElement 树（协调阶段内部表示是 Fiber 树）。它是一个**名词**：描述层；diff、批量更新、可中断渲染都是消费这个描述层的**动词**，别把它们混为一谈。

| 常见误解 | 事实 |
| --- | --- |
| 「虚拟 DOM 就是 diff 算法」 | diff（协调/Reconciliation）是**比较两棵树的过程**，虚拟 DOM 是被比较的**输入**；算法细节见 [diff 与 key](diff-and-keys.md) |
| 「虚拟 DOM 比直接操作 DOM 快」 | 反例遍地：精心手写的 DOM 操作天然更快。虚拟 DOM 买到的是声明式心智与正确性，性能上做的是「**够用**」（见 3.3 成本账） |
| 「有虚拟 DOM 就不用做性能优化」 | 默认行为是每次渲染重建整棵树并全量走一遍协调——`memo`/`useMemo`/React Compiler 的存在就是反证，见 [性能优化](performance-optimization.md) |
| 「虚拟 DOM 是 React 专有概念」 | 「UI 的内存描述层」是通用思想（Flutter 的 Widget 树、SwiftUI 的视图描述都类似）；React 的特色是把它和组件函数「UI = f(state)」绑定 |
| 「React 官方文档管它叫 Virtual DOM」 | 现代 react.dev 文档几乎不再使用这个词，官方口径是「React elements / 对象树」；术语本身来自社区长期习惯 |

### 3.2 为什么需要：三个理由

**结论**：虚拟 DOM 的价值不在「快」，在于它把三件难事变成了一件简单事。

1. **声明式心智**：组件每次渲染输出全新描述，React 负责「怎么从旧变新」。业务代码只声明「UI 长什么样」，不用维护「从什么状态变成什么状态」的命令式补丁序列——手写 DOM 更新的正确性成本（漏更新、顺序错、状态残留）被整体拿走。
2. **宿主抽象/跨平台**：`element.type` 与「怎么渲染」解耦——`react-dom` 渲染成 DOM，React Native 渲染成原生控件，react-three-fiber 渲染成 WebGL 场景，都可以消费同一棵元素树。没有这层描述，「Learn Once, Write Anywhere」无从谈起。
3. **批量与可中断渲染的基础**：树是纯数据快照，可以缓存、比较、丢弃、重算。React 18 的并发渲染（可中断、可丢弃、按优先级调度）建立在这个模型上——如果渲染直接操作 DOM，中断一个改了一半的 DOM 状态是不可想象的。机制详见 [Fiber 架构](fiber-architecture.md) 与 [React 19 与并发特性](react19-and-concurrency.md)。

### 3.3 渲染管线与成本账

```mermaid
flowchart LR
    A["JSX 源码"] -->|"编译期<br/>Babel / SWC"| B["jsx() / createElement 调用"]
    B -->|"渲染时执行组件函数"| C["ReactElement 树<br/>（渲染输入）"]
    C -->|"协调阶段<br/>与上次快照比对"| D["差异"]
    D -->|"提交阶段"| E["宿主更新<br/>（渲染输出）"]
    E -.->|"下一次 setState"| C
```

**结论**：这条管线每个环节都有真实成本，「虚拟 DOM 免费」是最常见的误解。

| 环节 | 成本 | 现有缓解手段 |
| --- | --- | --- |
| 构建输入 | 每次渲染重建整棵元素树：对象分配 + GC 压力，深层组件树放大 | React Compiler 自动复用元素（见 6.2）；组件拆分缩小重建范围 |
| 协调（diff） | 全树遍历 + 逐节点比较 | 启发式：同 `type` 假设结构稳定直接复用、`key` 定位同级移动（[diff 与 key](diff-and-keys.md)）；`memo`/`useMemo` 跳过子树 |
| 提交 | DOM 读写（布局抖动风险） | React 统一批处理（React 18 起覆盖异步上下文），提交阶段集中写 |

**边界与代价**：虚拟 DOM 的性能叙事要两面说——它**消灭的是「手写更新经常出错」的隐性成本**，代价是把优化责任转移成「控制快照重建范围」。当组件树很大、更新频繁时，构建输入本身就会成为瓶颈；这正是 React Compiler 被提上日程的原因（6.2）。

**追问：React 为什么不直接在编译期把 diff 做完（像编译型框架那样）？** 因为 React 的运行时模型承诺「props/state 随时可能变」，编译期信息不足，只能运行时启发式 + 手动提示（memo）+ 编译器辅助（Compiler）三步走。这条路线之争见第 6 章。

---

## 4. JSX 与 HTML 的差异边界

### 4.1 属性与标签差异总表

**结论**：JSX 不是 HTML，是「对齐 DOM property 命名」的 XML 化表达式语法。差异集中在一处规则：**对齐 DOM API，而不是对齐 HTML 书写习惯**。

| HTML 写法 | JSX 写法 | 原因 |
| --- | --- | --- |
| `class="btn"` | `className="btn"` | 对齐 DOM 属性名（`HTMLElement.className`）；`class` 在早期 JSX 实现里与保留字冲突的历史 |
| `<label for="id">` | `htmlFor="id"` | 对齐 `label.htmlFor` |
| `style="color: red"` | `style={{ color: "red" }}` | style 是对象而非字符串；属性名 camelCase（`fontSize`）；CSS 自定义属性可用字符串键 `style={{ "--x": 1 }}` |
| `onclick="..."` | `onClick={handleClick}` | camelCase 对齐 `addEventListener` 语义，事件系统机制见 [事件系统与表单](event-system-and-forms.md) |
| `tabindex`、`maxlength` | `tabIndex`、`maxLength` | 属性统一驼峰化 |
| `aria-label`、`data-id` | **保持原样** | 例外规则：`aria-*` 与 `data-*` 不驼峰 |
| `<br>`、`<img src="...">` | 必须自闭合 `<br />` | XML 化语法，编译器强制 |
| `<!-- 注释 -->` | `{/* 注释 */}` | JSX 内部是表达式位置，注释要走花括号 |
| 多个并列根节点 | 用 Fragment（见 4.2） | 组件返回单一根 |

**边界**：这条规则有真实代价——从 HTML 迁移（复制粘贴模板）时几乎每一行都要改；反过来说，正因为它对齐 DOM property，你在 JS 里怎么读写 DOM，在 JSX 里就怎么写，无需记两套命名。

### 4.2 fragments 与 key

**结论**：Fragment 是「不产生宿主节点的占位 type」，本质还是普通元素（`type === Symbol.for('react.fragment')` 对应的组件）。短语法 `<>...</>` 只能少打字，不能带任何属性。

```jsx
import { Fragment } from "react";

// 需要带 key 的场景（map 内），必须用显式 Fragment：
<dl>
  {rows.map((row) => (
    <Fragment key={row.id}>
      <dt>{row.term}</dt>
      <dd>{row.desc}</dd>
    </Fragment>
  ))}
</dl>

// <>...</> 不接受任何属性：key 不行，ref 也不行
```

| 写法 | 能否带 `key` | 能否带 `ref` | 说明 |
| --- | --- | --- | --- |
| `<></>` | ✘ | ✘ | 编译为 `jsx(Fragment, {...})`，无法传属性 |
| `<Fragment key={x}>` | ✔ | React 19.3 起 ✔ | 列表场景的标准写法 |

**版本注记**：React 19.3（2026-09-09）将实验性的 **Fragment Refs** 转正——`<Fragment>` 可接收 ref，拿到 `FragmentInstance`，对一组兄弟节点做事件监听与焦点管理，不用再包一层真实 DOM。这与 2.3 的口径一致：ref 在 React 19 已经是普通 prop，能落到任何 type 上。

### 4.3 条件渲染与列表渲染：只是表达式

**结论**：JSX 没有 `v-if`/`v-for`。花括号里就是 JS 表达式——条件渲染是短路求值与三元，列表渲染是 `map` 返回数组塞进 `props.children`。理解这一点，所有「JSX 条件语法」问题都还原为普通 JS 问题。

```jsx
// ① 短路陷阱：count === 0 时渲染出文本 "0"
{count && <Badge count={count} />}        // ❌ 0 是假值，但会被当作 children 渲染

// 修正：条件必须是布尔
{count > 0 && <Badge count={count} />}    // ✔
{count ? <Badge count={count} /> : null}  // ✔ 有 else 分支时用三元

// ② 列表渲染：map 返回元素数组，就是 children
<ul>
  {items.map((item) => (
    <li key={item.id}>{item.label}</li>
  ))}
</ul>
```

机制与边界：

- `false`、`null`、`undefined` 是合法 children，渲染为空；`0`、`NaN` 会画出 `'0'`/`'NaN'` 可见文本；`''` 合法但只产生空文本节点，视觉为空——短路求值遵循 ToBoolean 之外的取值语义，与 [类型转换](../javascript/types-and-coercion.md) 的规则同源；
- children 是数组时，每个数组元素（元素或原始值）都会被渲染，数组不需要 `key`，**数组里的元素**需要；
- children 放了不可渲染的类型会运行时报错：`Objects are not valid as a React child`——最常见于把对象直接当文本渲染、或忘了 `map`；
- children 也可以是函数（render props），配合组件抽象的完整用法见 [组件模式](component-patterns.md)。

### 4.4 children 转义与 dangerouslySetInnerHTML 的 XSS 边界

**结论**：React 对字符串 children 与文本插值**默认转义**（底层走 `textContent`），`{userInput}` 天然安全；`dangerouslySetInnerHTML` 是唯一的「直通 HTML」通道，名字里带 dangerously 就是提醒——未经消毒的用户内容进去就是存储型 XSS。

| 通道 | 行为 | 风险 |
| --- | --- | --- |
| 文本 children `{text}` | 按 `textContent` 写入，`<script>` 变成纯文本 | 安全 |
| 属性赋值 `{value}` | 按 DOM property 赋值，不是字符串拼接 HTML | 属性注入基本不可行 |
| `href`/`src` 传 `javascript:` URL | React 不拦，**开发态告警**（React 16.9 起），生产照常渲染 | 需自己做协议白名单 |
| `dangerouslySetInnerHTML={{ __html: html }}` | 等价 `innerHTML`，完全绕过转义 | **必须消毒**（DOMPurify 等）或只用于可信模板 |

```jsx
// 错误示例：用户内容未消毒直通 innerHTML —— 存储型 XSS
function Comment({ html }) {
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}

// 正确姿势：富文本在入口处消毒，组件只收「已消毒」的约定
import DOMPurify from "dompurify";
function SafeComment({ html }) {
  return <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />;
}
```

**版本注记**：React 19.3 引入 **Trusted Types** 支持——当站点用 CSP 强制 `require-trusted-types-for 'script'` 时，`innerHTML` 类注入点只接受经过策略创建的 `TrustedHTML` 对象；此前 React 总是把值 `'' + value` 强转字符串导致策略失效，**19.3 起不再强转、原样透传**给浏览器校验（官方博客口径）。这补上了「React 应用开不了 Trusted Types」的最后一块短板，也再次说明：React 的默认转义防的是「顺手写错」，企业级 XSS 防线要转义 + 消毒 + CSP 三层叠。

---

## 5. props 展开的陷阱：覆盖顺序

### 5.1 spread 与显式 props：后写优先

**结论**：JSX 的 `{...props}` 与对象字面量展开完全同构（见 [ES6+ 展开语法](../javascript/es6-plus-and-modern-js.md)），覆盖规则只有一条：**源码顺序，后写覆盖先写**。没有「显式 props 优先」的隐式保护。

```jsx
// 反例：调用方传的 className 把设计样式覆盖掉
function Card(props) {
  return <div className="card" {...props} />;   // props.className 赢，"card" 被覆盖
}

// 修正：spread 在前，显式 props 在后 + 显式合并语义
function Card({ className, ...rest }) {
  return <div {...rest} className={className ? `card ${className}` : "card"} />;
}
```

**边界**：利用覆盖顺序做「默认值可被调用方覆盖」是正当用法——但必须靠**位置**表达意图，代码评审时 `className` 这类样式属性与 spread 的相对位置要当检查项看。

### 5.2 children 与 spread 的优先级

**结论**：JSX 里显式写的 children **总是覆盖** spread 带进来的 `props.children`，与 spread 写在前后无关——因为编译产物中 children 位置固定在 props 对象的 children 字段上（automatic）或位置参数上（classic），物理上就排在展开之后。

```jsx
// 反例：调用方传的 children 被「默认标题」吞掉
function Panel(props) {
  return <section {...props}>默认标题</section>;
  // 编译为 jsx("section", { ...props, children: "默认标题" }) → 永远渲染"默认标题"
}
<Panel>调用方的内容</Panel>   // 渲染「默认标题」，调用方内容丢失

// 正确姿势：children 用参数默认值表达，不要写在 JSX 里
function Panel({ children = "默认标题", ...rest }) {
  return <section {...rest}>{children}</section>;
}
```

反过来，「不写 children 的 `<Comp {...props} />` 会透传 `props.children`」是包装组件转发内容的标准惯用法——同一个覆盖规则的两个方向。

### 5.3 key 与 spread 的优先级

**结论**：key 与 spread 同样遵循「后写优先」，而且为了保住这个语义，编译器会**不惜回退到 `createElement`**——这是源码注释明说的行为，也是「key 到底是谁的」这类诡异 bug 的根源。

```jsx
<div key={id} {...rest} />   // rest 里带 key 时：rest.key 赢（spread 在后）→ jsx() 即可：config.key 覆盖 maybeKey
<div {...rest} key={id} />   // key={id} 赢（key 在后）→ 回退 createElement(type, { ...rest, key })
```

机制（源码锚点：`ReactJSXElement.js#createElement` 开发态注释）：「the modern JSX transform sometimes outputs createElement to preserve precedence between a static key and a spread key」——`jsx()` 的第三参 `maybeKey` 会被 `config.key` 覆盖（1.3），这恰好复刻「key 写在 spread **之前**」的源码顺序语义（rest.key 应该赢），无需回退；而「key 写在 spread **之后**」要求后写的 key 赢，transform 只能回退为 `createElement(type, { ...rest, key })`——key 合并进对象末位，由 `createElement` 提取 config.key（Babel 侧由 `shouldUseCreateElement` 判定）。此外 `jsxProd` 里「config 无 key 时 props 直接复用 config 对象」意味着：**不要在渲染过程中改传给 JSX 的对象**，改的可能是 React 正在使用的 props 本体。

**实践**：列表渲染中「key 放在展开前还是后」不是风格问题，是行为差异。规则统一成一条：**需要稳定的 key 就显式写在最后**，并禁止向列表数据里塞 `key` 字段（见 [diff 与 key](diff-and-keys.md)）。

---

## 6. 选型视角：什么时候 JSX 不是最优

### 6.1 Vue SFC 模板编译的静态分析

**结论**：JSX 的编译契约只是「等价改写」，不含优化承诺。模板编译器（Vue SFC）因为模板本身约束多、信息足，能在编译期做 JSX 做不到的静态分析——这是「模板 vs JSX」路线之争的技术内核，不是审美问题。

Vue 3 模板编译器的典型优化（口径来自 vuejs.org 官方文档 Rendering Mechanism / Render Functions 页）：

| 优化 | Vue 2 | Vue 3 | 作用 |
| --- | --- | --- | --- |
| 静态提升（hoistStatic） | ✔ | ✔ | 静态子树的 vnode 提到渲染函数外，只创建一次，更新阶段直接跳过 |
| Patch Flags + Block Tree | ✘ | ✔ | 动态节点打上 flag（文本/类名/props…），diff 只看被标记的动态节点，复杂度与「动态节点数」而非「节点总数」相关 |
| cacheHandlers | ✘ | ✔ | 内联事件处理器缓存，避免每次渲染新函数导致子组件无谓更新 |

Vue 官方文档的结论很直白：模板会被编译器静态分析并预优化，而 JSX/手写 `h()` 因编译时信息不足拿不到这些优化——所以在 Vue 里模板是「性能默认好」的路径，JSX 是「灵活换性能」的路径。

### 6.2 React 的回应：React Compiler 自动 memo

**结论**：React 没有走模板路线，而是把「编译期优化」做成独立增量——React Compiler（v1.0 于 2025-10-07 GA）：编译期静态分析组件与 hook 的数据流和可变性，自动插入细粒度 memoization，把 3.3 里「每次渲染重建整棵元素树」的默认代价自动消除。

| 维度 | 说明 |
| --- | --- |
| 形态 | Babel 插件（另支持 SWC 集成），构建期转换，不引入新的运行时心智 |
| 机制 | 逐组件分析值与依赖的可变性，自动插入缓存（内部经 `useMemoCache` 缓存槽）；元素在输入不变时直接复用上一次的 ReactElement |
| 覆盖范围 | 能优化条件 early return 之后的代码——`useMemo` 钩子受 Hooks 规则限制做不到（见 [hooks 机制](hooks-mechanics.md)） |
| 边界 | 以「遵守 React 规则」为前提：可变别名、渲染期副作用会让优化失效或产出错误缓存；组件被判定不可靠时会整体跳过（静默 bailout），要用 DevTools 徽标核查 |
| 版本注记 | React 19 配套主打；官方建议先上配套 ESLint 规则（`eslint-plugin-react-hooks`）再开编译，渐进启用 |

**边界与代价**：Compiler 不改变「虚拟 DOM + diff」的运行时模型，只改变输入构建的成本；手写 `memo`/`useMemo` 与 Compiler 的取舍、bailout 排查流程见 [性能优化](performance-optimization.md)。

### 6.3 决策表

| 场景 | 更优选择 | 理由 |
| --- | --- | --- |
| 内容大量静态、列表密集的中后台页面 | Vue SFC 模板；React 项目开 React Compiler | 模板静态分析收益最大；Compiler 让 React 补齐同类收益 |
| 逻辑密集、结构高度动态、抽象层多 | JSX | 一切皆表达式，条件/组合逻辑天然可组合，TS 类型推断友好 |
| 需要同一套组件模型跨宿主渲染 | React element 模型 | `type` 与宿主解耦，自定义 renderer（RN 等）直接消费元素树 |
| 追求「编译期就消掉运行时开销」的极致 | 模板编译框架（或 Solid 类细粒度方案） | JSX 只承诺等价改写；React Compiler 是运行时模型内的折中 |
| 团队 React 旧代码大量手写 memo | 评估 Compiler 渐进启用 | 收益是删掉手写 memo 的维护成本，代价是要求代码符合 React 规则 |

**追问：既然模板能编译优化，React 为什么不加模板？** 生态与心智的路径依赖之外，核心是 React 把「表达式即逻辑」当作核心价值——JSX 与 JS/TS 无缝共享作用域、类型与工具链；Compiler 的出现说明 React 的答案是「保留 JSX，把优化挪进编译器」，而不是换语法。

---

## 7. 高频追问集

**Q1：JSX 是字符串模板吗？在哪个阶段被处理？**
期望答案：不是。编译期语法糖，Babel/SWC 改写为 `jsx()`/`createElement()` 调用，运行时执行得到对象树。所有 JSX 能力都来自「能改写成什么函数调用」，所以没有 `v-if` 这类专用语法。

**Q2：不写 `import React` 会报错吗？从哪个版本开始不需要？**
期望答案：取决于 runtime 配置。React 17（2020-10）引入 New JSX Transform（automatic runtime）后不需要；classic runtime（`createElement`）仍要求 React 在作用域内。现代脚手架默认 automatic。

**Q3：jsx 和 jsxs 有什么区别？生产环境呢？**
期望答案：只是开发态约定——`jsxs` 用于字面量写出的静态多子节点，让开发态能做 key 校验并冻结 children 数组；生产构建两者都落到同一个 `jsxProd` 实现，语义无差别。开发态统一走 `jsxDEV(type, config, maybeKey, isStaticChildren)`。

**Q4：ReactElement 有哪些字段？key 和 ref 在 props 里吗？**
期望答案：`$$typeof`、`type`、`key`、`ref`、`props`（生产构建；开发构建多一个 `_owner`）。key 被提取并 `'' + key` 转字符串，永远不在 props；React 19 起 ref 是普通 prop（`props.ref`），`element.ref` 为兼容保留且开发态访问有弃用警告。React 19 还不再读取 `__source`/`__self`。

**Q5：`$$typeof` 为什么用 `Symbol.for()` 而不是字符串？又为什么是 `for` 而不是 `Symbol()`？**
期望答案：字符串能被 JSON 伪造（一段注入的 JSON 可能把假 element 送进渲染），Symbol 不能过 JSON；`Symbol.for` 走全局注册表，跨 iframe/realm 得到同一个 Symbol，`isValidElement` 判断跨环境不失效。注意它是降低注入面的设计而非安全边界。React 19 起值为 `react.transitional.element`（16~18 为 `react.element`）。

**Q6：props 为什么不能改？运行时真的保护了吗？**
期望答案：props 是本次渲染的快照，改动不会反映到任何后续渲染，等于制造幽灵状态。保护是弱的：仅开发构建对 `element.props` 浅冻结（`Object.freeze`），生产不冻结；且 `jsx()` 无 key 时 props 就是传入对象本身，改它影响更广。

**Q7：虚拟 DOM 和 diff、Fiber 什么关系？**
期望答案：虚拟 DOM（元素树）是渲染输入，diff/协调是比较新旧输入得出差异的过程，Fiber 是 React 内部承载这项工作的持久化节点与调度架构。三者是「输入 → 过程 → 载体」，不是同一个东西的三个名字。

**Q8：虚拟 DOM 一定比直接操作 DOM 快吗？**
期望答案：不一定，手写优化可以更快；虚拟 DOM 买到的是声明式正确性与跨平台，性能上承诺「够用」。代价是每次渲染重建元素树 + 全量协调，大而频的更新要靠组件拆分、memo 与 React Compiler 控制输入重建范围。

**Q9：`{count && <Badge />}` 会出什么问题？**
期望答案：`count` 为 0 时渲染出文本 "0"（NaN 同理），因为短路求值返回的是假值本身而非布尔。修正为 `count > 0 &&` 或三元；`false/null/undefined` 渲染为空，`0/NaN` 会被画出来，`''` 只产生空文本节点。

**Q10：`dangerouslySetInnerHTML` 什么时候能用？React 19.3 改了什么？**
期望答案：只用于可信或已消毒（如 DOMPurify）的 HTML，它是唯一绕过默认转义的通道。React 19.3 支持 Trusted Types：CSP 强制 `require-trusted-types-for 'script'` 时不再把值强转字符串，`TrustedHTML` 原样透传给浏览器校验，让 React 应用能开启该策略。另外 React 不拦 `javascript:` URL，协议白名单自己做。

**Q11：Vue 模板编译优化在哪，React 怎么补？**
期望答案：Vue SFC 模板可静态分析：静态提升、Patch Flags + Block Tree（diff 只看动态节点）、cacheHandlers；JSX 信息不足拿不到。React 的答案是 React Compiler（v1.0，2025-10）：编译期分析数据流自动插入 memoization，复用元素树，覆盖 `useMemo` 做不到的 early return 之后区域。

**Q12：`<div key={id} {...rest} />` 和 `<div {...rest} key={id} />` 有区别吗？**
期望答案：有，后写优先。前者 rest 里的 key 会覆盖 `key={id}`，后者相反。源码层面 transform 为保住这个优先级甚至会回退输出 `createElement`（ReactJSXElement.js 的 createElement dev 注释）；惯例是稳定 key 显式写在最后。

---

## 8. 参考资料

**官方文档**

- React · Writing Markup with JSX：<https://react.dev/learn/writing-markup-with-jsx>
- React · createElement（API 参考）：<https://react.dev/reference/react/createElement>
- React · Fragment：<https://react.dev/reference/react/Fragment>
- React · 渲染列表：<https://react.dev/learn/rendering-lists>
- React DOM 通用组件（`dangerouslySetInnerHTML`）：<https://react.dev/reference/react-dom/components/common>
- React · New JSX Transform 公告（2020-09-22）：<https://react.dev/blog/2020/09/22/introducing-the-new-jsx-transform>
- React · React Compiler 指南：<https://react.dev/learn/react-compiler>
- React · React Compiler v1.0（2025-10-07 GA）：<https://react.dev/blog/2025/10/07/react-compiler-1>
- React · React 19.3 发布公告（2026-09-09，Trusted Types / Fragment Refs）：<https://react.dev/blog/2026/09/09/react-19-3>
- 旧版文档 · JSX In Depth：<https://legacy.reactjs.org/docs/jsx-in-depth.html>
- Vue · Rendering Mechanism：<https://vuejs.org/guide/extras/rendering-mechanism.html>
- Vue · Render Functions & JSX：<https://vuejs.org/guide/extras/render-function.html>
- MDN · Symbol.for：<https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Symbol/for>

**源码锚点**（facebook/react 仓库，v19.3.0）

- `packages/react/src/jsx/ReactJSXElement.js#createElement`（classic 实现；React 18.x 及更早位于 `packages/react/src/ReactElement.js`）
- `packages/react/src/jsx/ReactJSXElement.js#jsxProd` / `#jsxDEV`（automatic 运行时实现）
- `packages/react/src/jsx/ReactJSXElement.js#ReactElement`（元素工厂与 dev/prod 分支、`Object.freeze`）
- `packages/react/src/jsx/ReactJSXElement.js#isValidElement`（`$$typeof` 校验）
- `packages/shared/ReactSymbols.js`（`REACT_ELEMENT_TYPE = Symbol.for('react.transitional.element')`、`REACT_LEGACY_ELEMENT_TYPE`）
- `packages/react/src/jsx/ReactJSX.js`（jsx/jsxs 按 dev/prod 的入口映射）；npm 入口 `packages/react/jsx-runtime.js`
- 已核验的产物事实：react@19.0.0 与 react@19.3.0 的 `cjs/react.production.min.js` 中 `REACT_ELEMENT_TYPE = Symbol.for("react.transitional.element")`

**兄弟专题**：[React 常见面试题总结](summary.md)、[Fiber 架构](fiber-architecture.md)、[diff 与 key](diff-and-keys.md)、[hooks 机制](hooks-mechanics.md)、[性能优化](performance-optimization.md)、[事件系统与表单](event-system-and-forms.md)、[组件模式](component-patterns.md)、[React 19 与并发特性](react19-and-concurrency.md)、[SSR 与 Server Components](ssr-and-server-components.md)

---

## 附：一页速记

**JSX 与编译**
1. JSX 是编译期语法糖：Babel/SWC → `jsx()`/`createElement()` 调用 → 普通对象树；条件/列表渲染只是表达式，无专用语法。
2. classic（`createElement`，children 走位置参数、要求 import React）vs automatic（`jsx`/`jsxs`，children 进 props、免 import React）——automatic 是 **React 17** 引入。
3. `jsxs` 仅服务开发态：静态多子节点数组做 key 校验 + 冻结；生产环境两者同为一个 `jsxProd`。
4. React 19 变化：不再读取 `__source`/`__self`；ref 是普通 prop；函数组件 `defaultProps` 已移除（被静默忽略）。

**ReactElement**
5. 五字段：`$$typeof` / `type` / `key` / `ref` / `props`（dev 多 `_owner`）；children 只是 `props.children`。
6. key 被提取、`'' + key` 转字符串，永远不在 props 里；`jsx()` 第三参 maybeKey 会被 `config.key` 覆盖。
7. `$$typeof = Symbol.for('react.transitional.element')`（React 19+；16~18 为 `'react.element'`）：JSON 伪造不了 Symbol，`Symbol.for` 跨 realm 一致——防注入 + 跨 iframe 双设计；是降低注入面，不是安全边界。
8. props 不可变是约定：仅开发构建浅冻结（`Object.freeze(element.props)`），生产不冻；`jsx()` 无 key 时 props 就是传入对象，别改它。

**虚拟 DOM**
9. 虚拟 DOM = UI 的内存描述层（输入）；diff = 比较过程；Fiber = 内部载体。三者不是一回事。
10. 它买的不是速度，是声明式心智 + 宿主抽象 + 批量/可中断渲染的基础；代价是每渲染重建整棵树 + 全量协调。
11. 控制输入重建：组件拆分 → memo/useMemo（手动）→ React Compiler（自动，v1.0 2025-10，覆盖 early return 之后的区域）。

**JSX ≠ HTML**
12. className/htmlFor、style 是对象、属性驼峰（aria-*/data-* 例外）、必须自闭合、注释 `{/* */}`；`<></>` 不带属性，带 key/ref 用 `<Fragment>`（19.3 起 Fragment 可带 ref）。
13. `{count && <Badge/>}` 在 count=0 时画出 "0"；`false/null/undefined` 渲染为空，`0/NaN` 画出可见文本，`''` 只是空文本节点。
14. 文本默认转义安全；`dangerouslySetInnerHTML` 必须消毒；React 不拦 `javascript:` URL；React 19.3 支持 Trusted Types（不再强转字符串）。

**覆盖顺序（一条规则 + 两个特例）**
15. spread 与显式 props：源码顺序后写优先；显式写在 spread 前会被覆盖。
16. 显式 children 总是覆盖 spread 进来的 `props.children`（想透传就别写 children）；key 与 spread 也按源码顺序，transform 会回退 `createElement` 保语义。

**一句话**
> JSX 负责把「UI 长什么样」编译成对象树，React 负责把对象树变成宿主更新——知道前者是编译产物、后者是快照比对，就分清了语法糖、渲染输入与渲染过程这三件最容易被混为一谈的事。
