# Web Components 与现代 HTML：从三件套到 popover

> 一句话概括：Web Components 把「组件化」从框架的运行时抽象下沉为平台能力——custom elements 管定义与生命周期、shadow DOM 管样式与 DOM 封装、template/slot 管模板复用；配套的现代交互原语（dialog、popover、details、inert、contenteditable）则把过去要靠 JS 库堆出来的浮层、手风琴、富文本地基还给了 HTML——本文讲清每个机制的边界、代价，以及「什么时候用平台、什么时候用框架」的选型判断。

预计阅读时间：大约 65 分钟

所属主题：[HTML 常见面试题总结](summary.md)

**版本基线**：本文以 **WHATWG HTML Living Standard** 与 **2025~2026 四大浏览器稳定实现（Chrome/Edge/Firefox/Safari）** 为基线，核验锚点用 WHATWG 规范章节、MDN 或 web.dev 标注，兼容差异（尤其 Baseline 状态）单独注明；未逐项核验的细节在文中标注「未核验」。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1~2.3、3.1~3.2、4.1~4.2、6.1~6.3、8 | 三件套是什么、define 与生命周期怎么写、dialog/popover 怎么用、localStorage 与 cookie 区别 |
| 中级（1~3 年） | 2、3、4、6、7、8 | 升级时序、observedAttributes 设计、事件重定向、slotchange、::part 出口、dialog vs popover 选型 |
| 高级（3 年+） | 2.4~2.5、3.3~3.5、4.3、5.3~5.4、6.2、9 | 属性/特性映射惯例、closed 边界、与 React children 的概念差异、React 19 适配规则、坑清单 |
| 选型/资深 | 1.1、5、6.3、9、10 | 跨框架设计系统的收益账、SSR/Declarative Shadow DOM 代价、Web Components 会否取代框架 |

目录：

1. Web Components 三件套：平台内组件化的动机与分工
2. Custom Elements：定义、升级与生命周期
3. Shadow DOM：隔离、出口与事件
4. template 与 slot：惰性模板与内容分发
5. 与框架组件的选型对比（含 React 19 的支持演进）
6. 现代 HTML 交互元素：dialog / popover / details / inert
7. contenteditable 与富文本
8. HTML5 时代 API 家底速览
9. 高频追问集
10. 参考资料

---

## 1. Web Components 三件套：平台内组件化的动机与分工

### 1.1 设计动机：把封装做进浏览器，而不是做进框架

**结论**：Web Components 解决的问题是——**「自定义一个可复用的 UI 单元」这件事，以前必须依赖某个框架的运行时才能成立**。React/Vue 的组件树是运行时抽象，产物才是 DOM；Web Components 则让浏览器原生支持「自定义标签 + 样式封装 + 模板复用」，产物本身就是平台标准元素：不带框架运行时也能跑，任何框架（或不带框架）都能直接消费。

| 参与者 | 各自动机 |
| --- | --- |
| 组件作者 | 一次封装，React/Vue/Angular/无框架页面都能用；API 稳定（HTML/CSS 标准不随框架版本换代） |
| 业务方 | 引入第三方 widget（图表、客服按钮、支付控件）不污染宿主页面的样式与脚本 |
| 平台 | 把 iframe 式的「重隔离」和裸 DOM 的「零隔离」之间补上中档选项 |

### 1.2 三件套分工与版本基线

三件套各自独立成立，组合使用才构成完整组件：

| 件 | 解决什么 | 核心 API | Baseline 状态（已核验，MDN/web.dev） |
| --- | --- | --- | --- |
| Custom Elements | 元素定义、升级、生命周期 | `customElements.define()` | Widely available，跨浏览器可用自 2020-01（Chrome 54、Edge 79、Firefox 63、Safari 10.1） |
| Shadow DOM | 样式与 DOM 封装 | `attachShadow()`、`<slot>` | Widely available（Chrome 53、Firefox 63、Safari 10 一代） |
| template / slot | 惰性模板与内容分发 | `<template>`、`<slot>` | Widely available（老特性） |
| （加分项）Declarative Shadow DOM | 让 shadow DOM 能出现在**服务端渲染的 HTML 里** | `<template shadowrootmode>` | **Baseline Newly available，2024-08-05 起**（标准版 `shadowrootmode`：Chrome/Edge 111、Firefox 123、Safari 16.4；Chrome 90 曾用非标准 `shadowroot`） |

**一个最小可运行组件**（保存为 .html 直接打开）：

```html
<my-counter start="3"></my-counter>
<script>
  class MyCounter extends HTMLElement {
    static observedAttributes = ['start'];   // 声明要观察的 attribute 清单（见 2.4）

    #count = 0;                              // 私有字段：真正的内部状态，不进 attribute
    #btn = null;

    constructor() {
      super();                               // 必须最先调用
      const root = this.attachShadow({ mode: 'open' });   // Shadow DOM：样式封装
      root.innerHTML = `
        <style>button { color: rebeccapurple; }</style>
        <button>0</button>`;
      this.#btn = root.querySelector('button');
      this.#btn.addEventListener('click', () => {
        this.#count++;
        this.#btn.textContent = String(this.#count);
        this.dispatchEvent(new CustomEvent('count-change', { bubbles: true, composed: true }));
      });
    }
    connectedCallback()    { /* 解析器建出的元素升级时已补发过 attributeChangedCallback，这里做剩余 DOM 初始化 */ }
    attributeChangedCallback(name, _old, val) {
      if (name === 'start' && val !== null) { this.#count = Number(val); this.#btn.textContent = val; }
    }
  }
  customElements.define('my-counter', MyCounter);   // Custom Elements：注册与升级
</script>
```

**边界与代价**：三件套只提供「封装」原语，不提供数据绑定、状态管理、SSR 方案——这些是第 5 章选型对比的核心账。初始 `start="3"` 能被读到，靠的是升级时对已有 observed attribute 的补发机制（见 2.2 时序）；注意 `attributeChangedCallback` 只对 `observedAttributes` 里声明的属性派发。

**追问：Web Components 是「框架的替代品」吗？** 不是层级对等的东西：框架管「应用状态 → 视图」的同步，Web Components 管「一个元素的自包含封装」。详见第 5 章。

---

## 2. Custom Elements：定义、升级与生命周期

### 2.1 autonomous 与 customized 两类

**结论**：`customElements.define()` 定义两类元素——**autonomous**（自创标签，继承 `HTMLElement`）与 **customized built-in**（扩展内置元素，`<p is="my-p">`）。名字**必须包含连字符**，避免与现在或将来的内置元素撞名。

| 维度 | autonomous | customized built-in |
| --- | --- | --- |
| 定义 | `class MyBtn extends HTMLElement` + `define('my-btn', MyBtn)` | `class MyP extends HTMLParagraphElement` + `define('my-p', MyP, { extends: 'p' })` |
| 使用 | `<my-btn>` / `document.createElement('my-btn')` | `<p is="my-p">` / `createElement('p', { is: 'my-p' })` |
| 继承语义 | 全新元素，无内置行为 | 保留内置元素的行为与语义（表单、无障碍角色） |
| 兼容 | 全平台可用 | **Safari 一直未实现**（WebKit 明确反对该设计），`is=` 在 Safari 退化为普通元素；工程上按「不可用」处理 |

**机制**：`define()` 在注册表里建立「名字 → 构造器」映射；名字不合法抛 `SyntaxError`，重名或重复注册同一构造器抛 `NotSupportedError`。因为 Safari 的分歧，**实际工程里 customized built-in 几乎只出现在文档里**；需要「内置元素 + 附加行为」时，常用 autonomous 元素包裹内置元素的方案替代。

### 2.2 define 与元素升级（upgrade）时机

**结论**：自定义元素是**渐进升级**的——注册表里没有定义时，标签按「未知元素」渲染；`define()` 执行的那一刻，文档中所有匹配元素（含影子树内）被**升级（upgrade）**：原型换成注册类的 `prototype`，再按固定顺序触发回调。

```mermaid
flowchart TD
    A["HTML 解析器遇到 <my-btn>"] --> B{"注册表里有定义?"}
    B -- "无（常见：JS 还没执行）" --> C["按未知元素占位：inline 布局、属性子节点照常渲染"]
    C --> D["customElements.define('my-btn', Cls)"]
    D --> E["升级 upgrade：原型替换为 Cls.prototype"]
    B -- "有（脚本先于标记执行）" --> E
    E --> F["constructor：super()、attachShadow；不读写自身属性/子节点"]
    F --> G["attributeChangedCallback(name, null, value)<br>对每个已存在的 observed attribute 各调一次"]
    G --> H{"this.isConnected?"}
    H -- "是" --> I["connectedCallback"]
    H -- "否（如在 template 里创建）" --> J["等插入文档时触发"]
```

```js
// 升级相关的三个配套 API
customElements.whenDefined('my-btn');               // Promise，定义就绪时 resolve
customElements.upgrade(document.querySelector('my-btn')); // 手动强制升级
document.querySelector('my-btn') instanceof MyBtn;  // 升级后原型已就位，instanceof 可用
```

**边界与代价（高频）**：

- **constructor 的限制**：升级发生在元素可能有属性和子节点之后，规范要求 constructor 只做 `super()` 与自身影子根的搭建——**不得检查属性/子节点**（升级前读到的可能与最终状态不符），也不要给自身加属性/子节点；DOM 相关的初始化统一放 `connectedCallback`。
- **未定义元素的 FOUC**：未升级的自定义元素按未知元素渲染（近似 inline），**子节点可见、样式未套上**——常见对策是 `:defined` 伪类：

```css
my-chart:not(:defined) { opacity: 0; }   /* 定义就绪前先藏起来，升级后 :defined 命中恢复 */
```

- **Declarative Shadow DOM 的修正 FOUC 规则**：影子根已在服务端 HTML 里就位时（`<template shadowrootmode>`），浏览器隐藏的是**模板之后的 light DOM 子节点**而不是整个元素，避免「服务端已渲染内容闪烁」——这是 2023 年规范修订的关键变化（web.dev 已核验）。

**追问：`define()` 之前页面上已经有 `<my-btn>`，属性会丢吗？** 不会丢。升级时对每个已存在的 observed attribute 各触发一次 `attributeChangedCallback(name, null, value)`，旧值 `null`、新值是当前值——这就是 2.1 示例能把初始 `start="3"` 读到的机制。

### 2.3 四个生命周期回调

**结论**：回调都挂在**类**上（不是实例），由引擎在确定性时机调用：

| 回调 | 触发时机 | 典型用途 |
| --- | --- | --- |
| `constructor` | 升级或 `new` 时 | `super()`、`attachShadow`、绑定不依赖 DOM 状态的监听 |
| `connectedCallback` | 插入文档（含每次重新插入；`isConnected` 为 true） | 读属性、请求初始数据、挂文档级监听 |
| `disconnectedCallback` | 移出文档 | 解绑监听、清理定时器（**不保证销毁语义**：元素仍可被再次插入或手动引用） |
| `attributeChangedCallback(name, oldV, newV)` | observed attribute 变化；升级时补发 | 同步 attribute → 内部状态 |
| `adoptedCallback` | 被移入**另一个 document**（`adoptNode`，典型如 iframe 之间搬运） | 很少用；跨文档迁移时重建资源 |

```js
// connectedCallback 可能多次触发：appendChild 移动节点也会先 disconnected 再 connected
// 所以「只该做一次」的事（如发请求）要自己防重：
connectedCallback() {
  if (this.#initialized) return;
  this.#initialized = true;
  // ...一次性初始化
}
```

**边界**：除这四个外，较新的规范还补了 `connectedMoveCallback`（元素被 `moveBefore` 无状态搬运时触发；Chrome/Edge 133、Firefox 144 已支持，Safari 未支持——以 MDN 兼容表为准）。影子根还支持 `delegatesFocus` 选项，把焦点委托给内部第一个可聚焦元素，简化自定义元素的 Tab 行为。

### 2.4 observedAttributes 为什么必须是静态数组

**结论**：`static observedAttributes = ['start']` 必须是**类上的静态 getter**（返回数组），不能实例级声明——因为**观察清单属于「元素定义」而不属于「实例」**。

**机制**：

1. `define()` 的时刻，注册表要把「观察哪些 attribute」固化进**定义（definition）**——此时一个实例都还不存在，不可能去逐实例收集；
2. 升级可能一次性波及文档里成千上万个既有元素，引擎按定义的清单**批量预筛** attribute 变更，只对观察内的属性派发回调（这也解释了为什么它是性能设计）；
3. 升级时「对已存在属性补发回调」同样依赖这份预先登记的清单——引擎需要知道升级那一刻该补发哪些。

**代价**：清单是定义时就冻结的，**不能运行时动态增删**；要观察新属性只能换一个新定义（或一开始就声明全集）。`disabledFeatures` 静态属性可额外屏蔽个别继承自 HTMLElement 的默认特性（如 `autofocus`），同属「定义级配置」。

**追问：不加 observedAttributes 会怎样？** `attributeChangedCallback` 永远不会被调用（空清单）；元素的其他功能不受影响。常见踩坑是「属性变了但回调没触发」，先检查清单再查逻辑。

### 2.5 attribute 与 property 的映射惯例

**结论**：**attribute（HTML 属性）是字符串、面向标记与 SSR；property（JS 属性）是任意值、面向编程接口**。惯例是：简单原始状态用 attribute 并「反射（reflect）」保持两侧同步，对象/函数/大结构只用 property。

```js
// attribute 永远是字符串；property 与 element 对象上的普通 JS 属性无本质区别
const el = document.querySelector('my-counter');
el.setAttribute('start', '5');   // 触发 attributeChangedCallback（若已观察）
el.getAttribute('start');        // '5'
el.start = 5;                    // 若类里没定义 start 访问器，这只是挂了个普通 JS 属性，
                                 // 规范不感知、attribute 不变、其他语言（SSR 序列化）看不到
```

| 维度 | attribute | property |
| --- | --- | --- |
| 类型 | 只能字符串 | 任意 |
| 声明方式 | 标记里写、`setAttribute` | 类里定义访问器（Lit 的 `@property({ attribute: false })` 等） |
| SSR 可见 | 是（HTML 序列化） | 否 |
| 变更通知 | `attributeChangedCallback` | 自己写 setter（或用框架/库的响应式系统） |
| 典型用途 | 初始配置、样式钩子、无障碍标注 | 复杂状态、回调、元素间传对象 |

**边界与代价**：这套「双轨」是 Web Components 与框架组件最大的数据流差异——**框架只认 property/props，HTML 只认 attribute**，桥接层（property 反射、类型转换）要组件作者自己写；这也是第 5.4 节 React 适配问题的根源。表单类自定义元素的值/校验如何接入表单体系（`ElementInternals`/`attachInternals`），见 [表单与校验](forms-and-validation.md)。

---

## 3. Shadow DOM：隔离、出口与事件

### 3.1 attachShadow：open 与 closed

**结论**：`attachShadow({ mode: 'open' | 'closed' })` 给元素挂一棵影子树。**open 模式**下 `el.shadowRoot` 可访问；**closed 模式**下 `el.shadowRoot` 返回 `null`——外部代码没有常规入口。

```js
const root = el.attachShadow({
  mode: 'closed',        // el.shadowRoot === null
  delegatesFocus: true,  // 焦点委托给内部第一个可聚焦元素
  // slotAssignment: 'manual',         // 手动分配插槽（进阶）
  // registry: new CustomElementRegistry(), // 作用域注册表：影子树内用独立命名空间，
                                         // 避免跨组件同名冲突（各引擎落地版本未逐项核验）
});
```

**边界与代价（closed 不是安全边界）**：

- closed 防的是**误用**（外部脚本顺手改你的内部结构），不是**恶意访问**——元素内部代码持有 root 引用即可自由操作；把它当「权限系统」是误读，安全视角的展开见 [HTML 与安全](html-and-security.md)。
- `document.querySelector` **永远选不到影子树内部**（不管 open/closed）；要进入内部必须先拿到元素再取 `shadowRoot`（open）或在内部代码里操作。
- open 模式下外部代码用 `el.shadowRoot` 改内部 DOM，会绕过组件的任何内部状态管理——这是「封装不等于不可变」的代价。

### 3.2 样式隔离：两条边界与两个例外

**结论**：影子树提供**双向样式隔离**——内部 `<style>` 不影响外部，外部样式表（除可继承属性外）也匹配不到内部节点。

| 方向 | 规则 | 例外 |
| --- | --- | --- |
| 外 → 内 | 文档样式选择器**不匹配**影子树内部 | ① 可继承属性（`color`、`font` 等）按 DOM 继承**穿透**进来；② CSS 自定义属性沿继承链穿透（见 3.3） |
| 内 → 外 | 影子树内的选择器不影响文档 | `:host` 系列可以从内部选宿主：`:host`、`:host(.dark)`（按宿主类匹配） |
| 宿主 → 内部被分发内容 | — | `::slotted(selector)` 从内部样式选「被插槽分发的顶层 light DOM 子元素」，选不到其内部后代 |

```html
<style> p { color: red; } </style>            <!-- 匹配不到影子树内的 p -->
<my-card></my-card>
<script>
  class MyCard extends HTMLElement {
    connectedCallback() {
      if (this.shadowRoot) return;
      const root = this.attachShadow({ mode: 'open' });
      root.innerHTML = `
        <style>
          :host { display: block; border: 1px solid #ccc; }  /* 控制宿主自身 */
          p { color: blue; }                                  /* 只作用内部 */
          ::slotted(a) { color: green; }                      /* 分发进来的 light DOM */
        </style>
        <p><slot></slot></p>`;
    }
  }
  customElements.define('my-card', MyCard);
</script>
<my-card><a href="#">分发进来的链接</a></my-card>
```

**边界与代价**：隔离换来的是**主题定制必须走「官方出口」**——要么 `:host` 接受外部类/属性，要么 CSS 变量继承，要么 `::part()`（见 3.3）。`:host-context()`（按宿主祖先匹配）支持面有限（历史上是 Chromium 侧支持，其余引擎未核验），跨浏览器主题慎用。

### 3.3 样式出口：::part() 与 CSS 自定义属性

**结论**：组件向外部开两个标准「样式出口」——**`::part()`**（按部件名精确命中内部元素）与 **CSS 自定义属性**（沿继承自然穿透）。

```html
<my-card></my-card>
<style>
  my-card::part(title) { font-weight: 700; }   /* 内部元素声明 part="title" 即可被命中 */
  my-card { --accent: #0075ff; }               /* 变量沿继承穿透影子树，内部 color: var(--accent) */
</style>
```

```js
root.innerHTML = `
  <style>p { color: var(--accent, #333); }</style>
  <p part="title">标题</p>`;
```

**机制与边界**：

- `::part()` 是**显式契约**：内部不写 `part` 属性外部就选不到，重命名内部类名不破坏外部样式；嵌套影子树可用 `exportparts` 转发内部部件名（进阶）。
- `::part()` 的选择器能力刻意受限（可以接伪类如 `::part(title):hover`，但不能配子代选择器钻到底），维持封装。
- CSS 变量出口是**弱契约**：变量名是全局命名空间，靠命名约定（`--my-card-accent`）防撞；优点是天然支持级联主题。

### 3.4 事件重定向（retargeting）与 composed

**结论**：影子树里派发的事件冒泡到外部时，**外部监听器看到的 `e.target` 是影子宿主（host），不是内部真实元素**——这就是事件重定向，平台用它保住 shadow DOM 的封装。

```mermaid
flowchart TD
    A["用户点击影子树内的 button.shadow-btn"] --> B["事件沿传播路径冒泡"]
    B --> C{"event.composed?"}
    C -- "true（UA 派发的 UI 事件默认如此）" --> D["穿过 shadow 边界继续冒泡"]
    C -- "false（多数脚本派发事件默认如此）" --> E["到 ShadowRoot 为止，不出影子树"]
    D --> F["外部监听器：e.target = <my-btn>（宿主，已重定向）"]
    D --> G["e.composedPath()：[内部真实路径…, my-btn, body, html, document]"]
    F --> H{"shadowRoot.mode"}
    H -- "open" --> I["composedPath() 完整返回内部路径"]
    H -- "closed" --> J["外部监听器拿到的 path 剔除 closed 树内部节点"]
```

**机制（MDN 口径，已核验）**：**UA 派发的 UI 事件（click/touch/mouseover/copy/paste 等）都是 composed**；**大多数其他类型的事件不是**——包括脚本派发且未显式设置 `composed: true` 的 CustomEvent。`composed` 管「能否穿过影子边界」，`bubbles` 管「是否冒泡」，两者独立：`composed: true` 而 `bubbles: false` 的事件同样不会冒到宿主之外。

```html
<retarget-demo></retarget-demo>
<script>
  class RetargetDemo extends HTMLElement {
    constructor() {
      super();
      const root = this.attachShadow({ mode: 'open' });
      root.innerHTML = '<button>点我</button>';
      root.querySelector('button').addEventListener('click', e => {
        console.log('inside :', e.target.textContent);          // '点我'（内部视角是真目标）
        console.log('path   :', e.composedPath()[0].tagName);   // 'BUTTON'
      });
    }
  }
  customElements.define('retarget-demo', RetargetDemo);

  document.addEventListener('click', e => {
    if (e.target.localName !== 'retarget-demo') return;
    console.log('outside :', e.target.tagName);   // 'RETARGET-DEMO' ← 已重定向到宿主
    console.log('composed :', e.composed);        // true
    console.log('real path :', e.composedPath()[0].tagName); // 'BUTTON'（open 模式可见）
  });
</script>
```

**边界与代价**：

- 组件想对外通知，惯例是**在宿主元素上重新派发语义事件**（`this.dispatchEvent(new CustomEvent('count-change', { bubbles: true, composed: true }))`），把 retargeting 从「外部要去猜」变成「组件主动声明」。
- `composedPath()` 对**外部监听器**会隐藏 closed 影子树内部节点；对影子树内部注册的监听器则返回完整路径——这是隐私设计，不是 bug。
- 在外部用事件委托时，`e.target` 恒为宿主意味着**无法按内部结构委托**，需要组件自己暴露语义事件或 part。

### 3.5 querySelector 的边界与排查

**结论**：三个排查 Web Components 时最常撞到的查询边界：

| 尝试 | 结果 | 出路 |
| --- | --- | --- |
| `document.querySelector('my-card .title')` | 选不到（选择器不进影子树） | 拿宿主再 `el.shadowRoot.querySelector('.title')` |
| closed 模式 `el.shadowRoot` | `null` | 无常规出路；组件应提供公开 API/事件 |
| `document.elementFromPoint(x, y)` | 返回值经过重定向语义，深层内部节点不直接暴露 | 调试期改用 open 模式或 DevTools |

**实践**：调试统一走 DevTools 的 Shadow DOM 面板；自动化测试用 `composedPath()` 或组件暴露的查询 API，不要写依赖内部结构的 CSS/JS 选择器。

---

## 4. template 与 slot：惰性模板与内容分发

### 4.1 template：惰性文档片段

**结论**：`<template>` 的内容**会被解析但保持惰性**——不渲染、不加载图片、脚本不执行；内容挂在 `template.content`（一个独立 DocumentFragment）里，克隆后插入文档才激活。

```html
<template id="row-tpl">
  <style>li { font-family: monospace; }</style>
  <li><span class="name"></span></li>
</template>
<script>
  const tpl = document.getElementById('row-tpl');
  const frag = tpl.content.cloneNode(true);        // 每次实例化都克隆新副本
  frag.querySelector('.name').textContent = 'item-1';
  document.querySelector('ul').appendChild(frag);  // 此刻脚本执行、样式生效
</script>
```

**机制**：解析器把 template 内容放进一个**独立的惰性文档**（`content` fragment），资源不请求、不参与布局；`innerHTML` 方式则相反（内容立即可见）。「模板」思想与 React/Vue 的模板/JSX 同源，但 template 是**平台原语、无编译步骤**。

### 4.2 slot：具名插槽、默认插槽与 slotchange

**结论**：`<slot>` 是影子树内的**分发点**——light DOM 子元素按 `slot="名字"` 被分配到同名插槽，没指定名字的进默认插槽（无 name 属性的 slot）；插槽内容变化触发 **slotchange** 事件。

```html
<my-modal>
  <h2 slot="title">标题</h2>          <!-- → 具名插槽 -->
  <p>正文走默认插槽</p>
</my-modal>
<script>
  class MyModal extends HTMLElement {
    constructor() {
      super();
      const root = this.attachShadow({ mode: 'open' });
      root.innerHTML = `
        <header><slot name="title">默认标题</slot></header>
        <div class="body"><slot>暂无内容</slot></div>`;   // 带内容的 slot = fallback
      root.querySelector('slot[name=title]').addEventListener('slotchange', e => {
        console.log('title 插槽分配变化：', e.target.assignedNodes());  // [h2]
      });
    }
  }
  customElements.define('my-modal', MyModal);
</script>
```

**机制**：slot 是**引用不是移动**——light DOM 节点仍留在宿主的子节点里（可被外部 `querySelector` 找到），只是「渲染被分发」进影子树；`slot.assignedNodes()`（配 `{ flatten: true }` 连 fallback 一起返回）与节点的 `assignedSlot` 互查。`slotchange` 只在**分配关系变化**（增删/换 slot）时触发，子元素内部变化不触发。

### 4.3 与 React children 的概念对比

| 维度 | React children | Web Components slot |
| --- | --- | --- |
| 本质 | **值**：render 函数的入参，虚拟层抽象 | **真实 DOM 的分发**：节点仍在 light DOM，平台负责投影 |
| 更新方式 | 父组件重渲染 → reconciliation → DOM 更新 | 直接增删 light DOM 子节点 → 自动重新分配 + slotchange |
| 作用域 | 闭包：子元素捕获父组件的 props/state | 无闭包：light DOM 生活在文档作用域，样式走 `::slotted()` |
| 逻辑传递 | 传函数即可（render props、组合组件） | 不能传函数——只能传 DOM，逻辑要走自定义事件 |

```js
// 两者协作的真实边界：给自定义元素传函数 props 是框架侧桥接问题（见 5.4），
// 组件内部拿到的「children」永远是节点不是值：
el.appendChild(document.createTextNode('hi'));   // 触发 slotchange、参与分发
```

展开的组件组合模式（插槽思想在 React 里如何落地）见 [React 组件设计与通信模式](../react/component-patterns.md)。

---

## 5. 与框架组件的选型对比（含 React 19 的支持演进）

### 5.1 选型对比表

| 维度 | Web Components | React/Vue 组件 |
| --- | --- | --- |
| 消费方 | 任何框架/无框架/SSR 模板直接可用 | 绑定框架运行时 |
| 封装层 | 平台级（样式/DOM 隔离内建） | 约定级（CSS Modules、scoped style 补） |
| 数据流 | attribute（字符串）+ property（需作者桥接） | 响应式 props/state，类型与工具链完善 |
| 状态管理 | 无内建，自建或用 Lit 等 | 框架内建 + 生态（见 [React 状态管理与选型](../react/state-management.md)） |
| SSR | 需要 Declarative Shadow DOM（Baseline 2024-08） | 框架成熟方案（RSC/流式渲染） |
| 类型/调试 | 较弱（自定义事件无类型检查、封装增加调试层数） | 强（TS/DevTools 生态成熟） |
| 运行时成本 | 每组件几 KB 且共享平台能力；无虚拟 DOM 层 | 框架运行时整体成本，换生态换成本 |

### 5.2 什么时候选 Web Components

**结论**：四类场景收益明确，其余场景默认用框架组件：

1. **跨框架设计系统**：公司内 React/Vue/Angular 并存，设计系统交付成自定义元素，各技术栈零适配消费（Lit 是当前主流封装层）；
2. **微前端/跨团队边界**：以「元素」为集成契约，边界即封装（隔离样式、约定事件），比共享框架实例脆弱耦合更稳；
3. **可移植 widget**：嵌入第三方页面的图表、客服、支付控件——不能假定宿主用什么框架；
4. **长期资产**：预期存活远超框架版本周期的低频交互组件（表单控件、埋点按钮）。

### 5.3 代价清单

| 代价 | 说明 | 缓解 |
| --- | --- | --- |
| SSR 需要 Declarative Shadow DOM | 传统 SSR 输出不含影子树，首屏无样式；DSD 已 Baseline（2024-08）但框架侧支持参差 | Lit 的 `@lit-labs/ssr`、Astro 等支持；自研 SSR 需手工输出 `<template shadowrootmode>` |
| 无内建状态管理 | 框架没有 provide/inject、store、响应式 | 小组件用私有字段 + 事件；复杂组件上 Lit 生态或自定义订阅 |
| 数据流只有 attribute/property | 字符串序列化、函数/对象传不进 HTML、双向同步要自己写 | property 访问器 + 反射惯例（2.5）；消费侧包一层框架适配器 |
| 类型与调试偏弱 | 自定义事件无类型检查；影子树增加调试层数 | d.ts 声明元素与事件；约定 `data-*`/语义事件便于测试 |
| 升级时序心智负担 | define 时机、FOUC、constructor 限制都是暗坑 | 统一入口模块先注册全部元素（side-effect import），再渲染 |

### 5.4 React 对 Web Components 的支持演进

**结论**：React ≤18 把「不认识的 props」一律当 attribute 写（字符串化），函数/对象 props 传不进去，事件绑定也要绕行——React 19（2024-12-05 GA）重写了这条路径，**官方宣布完整支持自定义元素并通过 Custom Elements Everywhere 全部测试**（React 官方博客，已核验）。

**React 19 的两条规则（官方博客原文口径）**：

- **SSR**：primitive 值（string、number、`true`）渲染为 attribute；object/symbol/function/`false` 被忽略；
- **客户端**：props 若匹配自定义元素实例上**已存在的 property** → 按 property 赋值；否则按 attribute 赋值。

```jsx
// React 19 消费自定义元素
import './my-counter';                    // 先注册再渲染：晚 define 会静默丢失非原始 props
function App() {
  return <my-counter start={3} onCountChange={handle} />;
  // start：实例上有 start 访问器 → property；没有 → attribute 'start="3"'
  // on* prop：不匹配 property → 原生 addEventListener，事件名去掉 on 后大小写原样保留
  // （onCountChange → countChange，onsay-hi → say-hi；与合成事件同名的 prop 仍走合成事件系统）
}
```

**边界与代价（实务暗坑，已核验机制）**：

- **property 路径只在「实例上真的有这个 property」时打开**——依赖元素已升级且声明过访问器（如 Lit 的 `@property`）。元素未注册或没声明时，对象 props 会静默变成 `"[object Object]"` 字符串 attribute，无报错；
- 所以惯例是：**入口模块先 side-effect import 注册全部自定义元素，再渲染应用**；组件作者给每个对外 property 声明访问器；
- 非原始 props 在 SSR 阶段到达不了元素，**注水（hydration）后才可用**。

---

## 6. 现代 HTML 交互元素：dialog / popover / details / inert

### 6.1 dialog：平台级模态框

**结论**：`<dialog>` 是内建的对话框元素，Baseline 2022（跨浏览器可用自 2022-03，已核验 MDN）。`showModal()` 开**模态**对话框（进 top layer、页面其余部分 inert、隐含 `aria-modal`、Esc 可关、配 `::backdrop`）；`show()` 开**非模态**（留在普通层，其余页面照常可交互）。

| 能力 | `showModal()`（模态） | `show()`（非模态） |
| --- | --- | --- |
| 层级 | **top layer**（浮于一切 z-index 之上，不用管层叠上下文） | 普通文档流/CSS 定位 |
| 其余页面 | 变 inert、不可交互 | 照常交互 |
| Esc 关闭 | 默认支持（先 `cancel` 后 `close` 事件，`cancel` 可 `preventDefault`） | 默认不支持 |
| 背景 | `::backdrop` 可样式化 | 无 |
| 状态伪类 | `:modal` | — |

```html
<dialog id="fav">
  <form method="dialog">   <!-- method=dialog：提交即关窗、不发网络请求 -->
    <select name="fruit"><option>苹果</option><option>香蕉</option></select>
    <button value="ok">确定</button>
    <button value="cancel">取消</button>
  </form>
</dialog>
<button id="open-fav">打开</button>
<script>
  const dlg = document.getElementById('fav');
  document.getElementById('open-fav').addEventListener('click', () => dlg.showModal());
  dlg.addEventListener('close', () => console.log('returnValue:', dlg.returnValue)); // 'ok'/'cancel'
  dlg.addEventListener('cancel', e => { /* Esc 触发；可 preventDefault 拦截 */ });
</script>
```

**机制与边界**：

- **返回值**：`dialog.returnValue` 默认空串；`close(value)` 的实参、或 `<form method="dialog">` 内提交按钮的 `value` 会写入它——「关窗即拿到结果」不用自管状态；表单控件状态会被保存但不提交。
- **焦点**：`showModal()` 自动聚焦首个可聚焦元素（或 `autofocus` 元素），焦点圈定在对话框内由平台处理，不需要手写 focus trap；可访问性细节见 [可访问性与 ARIA](accessibility-and-aria.md)。
- 直接写 `open` 属性渲染的是非模态对话框（兼容遗留写法），**不建议**作为常规用法；较新的补充 `requestClose()`（先走 `cancel`）与 `closedby` 属性（控制关闭方式：light dismiss/closerequest/none）各引擎落地时间未逐项核验，使用前查 MDN。

### 6.2 popover：声明式浮层

**结论**：`popover` 是全局属性，把任意元素变成**浏览器托管的浮层**：默认 `display: none`，打开时提升到 top layer。`popover="auto"`（空值等价 auto）支持**light dismiss**（点外部/Esc 关闭）且打开时会关闭其他 auto 浮层；`popover="manual"` 不 light dismiss、可多个并存。打开方式零 JS：`<button popovertarget="id">`（配 `popovertargetaction="show|hide|toggle"`，默认 toggle）。

```html
<button popovertarget="tip" popovertargetaction="toggle">帮助</button>
<div id="tip" popover>auto popover：点外部或 Esc 自动关闭，无需一行 JS</div>
<script>
  const tip = document.getElementById('tip');
  tip.addEventListener('toggle', e => console.log(e.oldState, '→', e.newState)); // closed → open
  tip.showPopover();   // JS API：showPopover / hidePopover / togglePopover
</script>
```

**Baseline 状态（重点核验，有反转）**：核心能力（popover auto/manual、popovertarget）由 **Chrome/Edge 114、Firefox 125、Safari 17** 支撑。web.dev 曾于 2024-04 宣布 Baseline，随后发现 **iOS/iPadOS Safari 存在 light dismiss 失效 bug（Safari 18.3 才修复）**，于 2025-02 发布更正：popover 自 **2025-01-27 起正式成为 Baseline**；MDN 现行标注 Baseline 2025（自 2025-01），并保留「部分子特性支持有差异」的注记。**`popover="hint"` 很新（Chrome 151、Firefox 153，Safari 尚在预览版），未进入 Baseline**，生产环境慎用。

**机制与边界**：

- popover 与 `showModal()` 的 dialog 共用 top layer，但 popover **非模态**：打开时页面其余部分仍可交互；
- 配套 CSS：`:popover-open`（打开态）、`::backdrop`；定位默认居中，配合 CSS Anchor Positioning 可锚定触发元素（其本身尚未进入 Baseline）；
- 与 dialog 一样有 `beforetoggle`/`toggle` 事件（携带 `oldState/newState`），动画要处理「离开 top layer 即隐藏」的时序（常用 `overlay` 过渡，进阶）；
- `popovertarget` 只能写在 `<button>` 或 `<input type="button">` 上（规范约束）。

### 6.3 dialog 还是 popover？选型表

| 维度 | `<dialog>` + showModal | `popover` |
| --- | --- | --- |
| 模态性 | 模态：阻断页面其余交互 | 非模态：页面照常可交互 |
| Light dismiss | 默认无（Esc 除外，`closedby` 可扩展，较新） | auto 默认有 |
| 焦点管理 | 平台托管（聚焦 + 焦点圈定 + aria-modal） | 托管 tab 顺序但无模态圈定 |
| 典型场景 | 确认框、表单弹窗、需要「必须处理完才能继续」的流程 | tooltip、菜单、toast、通知卡片、选择器 |
| 组合 | 两者可叠加：`<dialog popover>` 得到「有 dialog 语义 + popover 行为」的非模态对话框 | — |

**实践**：判断口径一句话——**要不要「阻断并聚焦」？要 → dialog；只是「浮在上面、随时可走」→ popover**。

### 6.4 details/summary：零 JS 的披露与手风琴

**结论**：`<details>/<summary>` 是原生披露组件（Baseline 2020）；**`name` 属性把多个 details 编成互斥组——同组同时只能展开一个，纯 HTML 实现手风琴**。

```html
<details name="faq" open><summary>第一问</summary><p>答：……</p></details>
<details name="faq"><summary>第二问</summary><p>答：……</p></details>
<details name="faq"><summary>第三问</summary><p>答：……</p></details>
```

**边界与代价**：`name` 互斥组为 **Baseline 2024**（Chrome 120、Safari 17.2、Firefox 130，已核验 MDN）；规范明确提示 details 是「披露组件」，**不要拿它模拟 tab 或 menu**（语义错位）；`open` 属性增删触发 `toggle` 事件可监听状态；开合动画无内建方案（新提案未核验，谨慎依赖）。

### 6.5 inert：子树级「不可交互」

**结论**：`inert` 全局布尔属性把**整个子树**变成不可交互：不可聚焦、点击无效、不可选中/编辑、从 Tab 序与无障碍树中移除（近似 `aria-hidden`）。Baseline 于 2023-04 达成（Chrome/Edge 102、Firefox 112、Safari 15.5，已核验 MDN）。

```js
sidebar.inert = true;    // 等价 sidebar.toggleAttribute('inert', true)
// 典型用法：自定义抽屉/向导里，把非当前页 step 全部 inert，焦点自然圈定在活动区
```

**机制与边界**：

- `showModal()` 的模态对话框**自动**让其余内容 inert 且自身豁免祖先的 inert——多数场景不需要手动管理；
- inert 元素**没有默认视觉提示**，可访问性要求作者补视觉状态（降透明度等）；单个控件置灰用 `disabled` 而不是 inert；
- 「查找页面内容」（find-in-page）对 inert 子树的排除存在引擎差异（Chrome 124/Firefox 120 起，Safari 未支持，已核验 MDN 兼容表）；CSS 侧的 `interactivity: inert` 属性目前仅 Chromium 支持，未进入 Baseline，不建议作为跨浏览器方案。

---

## 7. contenteditable 与富文本

**结论**：`contenteditable` 让任意元素可编辑，是所有 Web 富文本的地基；但**建立在 `document.execCommand` 上的「免费富文本」路线已死**——MDN 已将 execCommand 标注为 Deprecated，现代编辑器一律自研编辑模型，只在 `contenteditable` 容器里做渲染。

```html
<div contenteditable="true">这里可以编辑</div>
```

**机制与边界**：

- `execCommand('bold')` 这类命令式 API 跨浏览器行为不一致、不再演进（历史草案 HTML Editing APIs 已废弃），**新代码不要用**；标准化方向是 `beforeinput` 事件（Input Events Level 2）+ Clipboard Events，覆盖「用户想改什么」的意图流，但只提供事件不提供模型；
- 为什么必须自研模型：`contenteditable` 的真实 DOM 就是数据——选区跨节点、嵌套列表、协作合并都无处安放。Lexical/Slate/ProseMirror 的共同架构是「**自研文档模型 + contenteditable 只作渲染层**」，差异在模型设计（这里点到为止）；
- `contenteditable="plaintext-only"`（只允许纯文本）各引擎支持情况未核验，跨浏览器使用前确认；编辑区内粘贴外部内容是注入高发面，脱敏逻辑见 [HTML 与安全](html-and-security.md)。

**追问：为什么不用 `execCommand` 快速做个编辑器？** 面试期望答案：API 已废弃、行为不一致、无文档模型（撤销/协作/序列化都做不了）；生产方案是模型驱动的编辑器框架。

---

## 8. HTML5 时代 API 家底速览

**结论**：这批 API 面试考「区别与边界」，考不到机制深度——一张表收口。

| API | 一句话 | 高频考点 |
| --- | --- | --- |
| Web Storage | `localStorage`/`sessionStorage`：键值对持久/会话存储，只存字符串，同源共享，跨标签页写通知靠 `storage` 事件 | 与 cookie 对比（下表） |
| History API | `pushState/replaceState` 改 URL 不刷新页面，`popstate` 监听前进后退——SPA 路由的根基 | hash 路由 vs history 路由：后者需服务端 fallback 到 index.html |
| Geolocation | `getCurrentPosition/watchPosition`，要求安全上下文（HTTPS）与用户授权 | 授权失败/超时的降级 |
| Drag and Drop | `draggable` + `dragstart/dragover/drop` + `DataTransfer` | 移动端支持差，复杂拖拽常改指针事件实现 |
| Notification / Vibration | 桌面通知（要授权）与设备振动（`navigator.vibrate`），各一句话即可 | 移动端/引擎支持差异大 |
| WebSocket / EventSource | 全双工长连接 vs 基于 HTTP 的服务器推送（自动重连），详细属网络主题 | EventSource 只收不发、断线自动重连 |

**Web Storage vs Cookie（必考对比）**：

| 维度 | cookie | localStorage | sessionStorage |
| --- | --- | --- | --- |
| 容量 | 约 4KB | 约 5MiB/源 | 约 5MiB/源（两库单源合计约 10MiB 上限，实现有差异） |
| 随请求发送 | 每次匹配 domain/path 的 HTTP 请求自动携带 | 不发送 | 不发送 |
| 过期 | `Expires`/`Max-Age`，或会话结束 | 永久（手动清除） | 标签页关闭 |
| 作用域 | domain + path | 同源所有标签页共享 | 单个标签页（`window.open` 打开的辅助上下文创建时复制父标签内容，非实时共享） |
| API | 手动拼字符串，配合 `HttpOnly`/`Secure`/`SameSite` | `getItem/setItem`（值会被字符串化） | 同左 |

**边界**：Storage 都只存字符串（对象要 JSON 序列化，异常静默）；`localStorage` 在隐私模式/多标签页竞争下有配额与一致性细节（属浏览器实现层，未逐项核验）；cookie 的安全属性（`HttpOnly`、`SameSite`）展开见 [HTML 与安全](html-and-security.md)。

---

## 9. 高频追问集

**Q1：shadow DOM 里的事件冒泡到外部时，target 是什么？**
期望答案：被**重定向**为影子宿主（host）——外部监听器看不到内部真实目标。`event.composed` 决定事件能否穿越影子边界（UA 派发的 UI 事件如 click 都是 composed；脚本派发的事件默认不是），`event.composedPath()` 可还原完整路径（closed 影子树对外部监听器会隐藏内部节点）。

**Q2：custom element 未定义时页面会怎样（FOUC 与 :defined）？**
期望答案：按未知元素渲染（近似 inline），属性与子节点照常存在但组件逻辑/影子样式缺失，产生 FOUC。对策：`my-el:not(:defined) { opacity: 0 }` 先隐藏，升级后 `:defined` 生效；或脚本先于标记注册元素；SSR 场景用 Declarative Shadow DOM（其修订 FOUC 规则改为隐藏模板后的 light DOM 子节点）。

**Q3：popover 和 dialog 该用哪个？**
期望答案：按模态性分——需要阻断页面其余交互、托管焦点与返回值（确认框、表单弹窗）用 `<dialog>.showModal()`；只需要浮在 top layer、随时可走（tooltip、菜单、通知）用 `popover`（auto 自带 light dismiss）。两者可叠加：`<dialog popover>` = dialog 语义 + popover 行为的非模态对话框。

**Q4：Web Components 会取代 React 吗？**
期望答案：不会，层级不同。WC 解决「元素级跨框架封装」（设计系统、微前端、第三方 widget），框架解决「应用状态与视图的高效同步」。代价上 WC 无内建状态管理、数据流要过 attribute/property 桥、SSR 依赖 Declarative Shadow DOM；React 19 已大幅改善消费体验，但「框架组件为主 + WC 做跨栈公共层」是当前务实格局。

**Q5：closed shadow DOM 真的安全吗？**
期望答案：不是安全边界，只是封装便利。closed 只让 `el.shadowRoot` 返回 `null`、`composedPath()` 对外部隐藏内部节点——组件内部代码仍持有 root 引用，DevTools 可见；它防「外部误改内部」不防「恶意访问」。真正的注入/脚本隔离话题（CSP、 Trusted Types、iframe 沙箱）见 [HTML 与安全](html-and-security.md)。

**Q6：observedAttributes 为什么必须是静态数组？不声明会怎样？**
期望答案：观察清单属于元素**定义**，`define()` 时固化——实例尚未存在、升级要批量波及既有元素，引擎按定义预筛 attribute 变更并补发回调。不声明则 `attributeChangedCallback` 永不触发；清单也不能运行时增删。

**Q7：React 19 之前后，给自定义元素传 props 有什么区别？**
期望答案：React ≤18 把不认识的 props 一律字符串化为 attribute，函数/对象传不进；React 19（2024-12 GA）客户端按「实例上存在同名 property → 赋 property，否则 attribute」处理，SSR 只把 primitive/`true` 渲染为 attribute、其余忽略。暗坑：元素未注册或未声明访问器时对象 props 会静默变 `"[object Object]"`，必须先注册再渲染。

**Q8：attribute 和 property 怎么选？**
期望答案：原始简单状态、需要 SSR/标记表达/无障碍标注 → attribute（字符串、可反射）；对象、函数、高频内部状态 → property。惯例是 attribute 变更同步进 property、property setter 反射回 attribute，保持两侧一致。

---

## 10. 参考资料

**规范（WHATWG HTML Living Standard，章节按 multipage 分页标注）**：

- Custom Elements：<https://html.spec.whatwg.org/multipage/custom-elements.html>（定义、升级、生命周期回调、constructor 约束）
- Shadow trees / slot：<https://html.spec.whatwg.org/multipage/dom.html#shadow-trees>、template 与 slot：<https://html.spec.whatwg.org/multipage/scripting.html>
- popover（§ 6.12 The popover attribute、§ 6.12.1 The popover target attributes）：<https://html.spec.whatwg.org/multipage/popover.html>
- dialog / details / summary（Interactive elements）：<https://html.spec.whatwg.org/multipage/interactive-elements.html>
- contenteditable：<https://html.spec.whatwg.org/multipage/interaction.html>

**MDN（行为与兼容佐证）**：

- Web Components 总览：<https://developer.mozilla.org/en-US/docs/Web/API/Web_components>
- `customElements` / `define()`（Baseline 自 2020-01）：<https://developer.mozilla.org/en-US/docs/Web/API/Window/customElements>、<https://developer.mozilla.org/en-US/docs/Web/API/CustomElementRegistry/define>
- 事件与重定向：`Event.composed` / `composedPath()`：<https://developer.mozilla.org/en-US/docs/Web/API/Event/composed>
- `<dialog>`（Baseline 2022-03）：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog>
- `popover` 全局属性：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/popover>
- `inert`（Chrome/Edge 102、Firefox 112、Safari 15.5）：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inert>
- `<details>` 与互斥手风琴（Baseline 2024）：<https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details>、<https://developer.mozilla.org/en-US/blog/html-details-exclusive-accordions/>
- `Document.execCommand`（Deprecated）：<https://developer.mozilla.org/en-US/docs/Web/API/Document/execCommand>

**web.dev / React 官方（Baseline 判定与框架支持）**：

- Declarative Shadow DOM（Baseline Newly available 自 2024-08-05；`shadowrootmode` 支持矩阵与 FOUC 修订规则）：<https://web.dev/articles/declarative-shadow-dom>
- popover 的 Baseline 更正（2024-04 宣布 → iOS light dismiss bug → 2025-01-27 正式）：<https://web.dev/blog/popover-baseline>
- popover 与 dialog 对比学习页：<https://web.dev/learn/css/popover-and-dialog>
- React 19 博客（Support for Custom Elements 一节，SSR/客户端规则）：<https://react.dev/blog/2024/12/05/react-19>
- Custom Elements Everywhere（框架兼容测试）：<https://custom-elements-everywhere.com/>

**兄弟专题（真正相关处）**：[总结](summary.md)、[表单与校验](forms-and-validation.md)（表单关联自定义元素与 `ElementInternals`）、[可访问性与 ARIA](accessibility-and-aria.md)（dialog 焦点管理与焦点陷阱）、[HTML 与安全](html-and-security.md)（shadow DOM 与注入面、cookie 安全属性）、[解析与脚本加载](parsing-and-script-loading.md)（模块加载与注册时序）、[React 组件设计与通信模式](../react/component-patterns.md)（children/组合模式）、[React 状态管理与选型](../react/state-management.md)（状态方案对比）。

---

## 附：一页速记

**三件套**
1. Custom Elements：`define()` 注册（名字必含连字符）；autonomous 全平台可用，customized built-in（`is=`）Safari 不支持。
2. 升级时序：define → 原型替换 → constructor（不读写自身属性/子节点）→ 已有 observed attribute 补发 `attributeChangedCallback(name, null, value)` → `connectedCallback`。
3. 生命周期四回调：connected（可多次）/disconnected/attributeChanged（只认 observedAttributes）/adopted（换 document）。
4. observedAttributes 是类静态数组：清单属于定义而非实例，define 时冻结、引擎按它预筛与补发。
5. attribute=字符串/SSR 可见，property=任意值/编程接口；惯例：原始状态用 attribute + 反射，复杂状态用 property。

**Shadow DOM**
6. open 可 `el.shadowRoot`；closed 返回 null——不是安全边界，防误用不防恶意；querySelector 永远进不了影子树。
7. 样式双向隔离；可继承属性与 CSS 自定义属性穿透；出口是 `:host`、`::part()`（显式契约）、CSS 变量（弱契约）。
8. 事件重定向：外部看到的 target 是宿主；UI 事件默认 composed 能出边界，脚本事件默认不能；`composedPath()` 还原真实路径（closed 对外隐藏）。

**template/slot**
9. template 惰性文档片段：不渲染不加载，克隆 `content` 才激活。
10. slot 是分发点不是移动：节点留在 light DOM；具名/默认插槽 + fallback；slotchange 只在分配关系变化时触发。

**选型**
11. 选 WC：跨框架设计系统、微前端、第三方 widget、长期资产；代价：SSR 要 DSD（Baseline 2024-08）、无状态管理、attribute/property 桥、类型调试弱。
12. React 19：客户端「实例有同名 property → property，否则 attribute」，SSR 只出 primitive attribute；先注册元素再渲染，否则对象 props 静默字符串化。

**现代交互元素**
13. dialog：showModal=模态（top layer + 其余 inert + ::backdrop + Esc cancel/close + returnValue）；show=非模态；form method=dialog 关窗带回值。
14. popover：全局属性；auto=light dismiss + 互斥，manual=常驻多开；popovertarget 零 JS 开关；Baseline 2025-01-27（2024-04 曾误宣布，Safari 18.3 修复 iOS light dismiss 后更正）；hint 未进 Baseline。
15. details name=互斥手风琴（Baseline 2024）；规范禁止拿 details 模拟 tab/menu。
16. inert：子树不可聚焦/点击/选中、移出 AT 与 Tab 序；showModal 自动 inert 其余内容；无视觉提示要作者补。

**富文本与家底**
17. contenteditable 是地基，execCommand 已 Deprecated；现代编辑器 = 自研文档模型 + contenteditable 渲染层（Lexical/Slate/ProseMirror）。
18. localStorage≈5MiB 永久同源共享不随请求发；sessionStorage 单标签页；cookie≈4KB 随请求发送、Expires/Max-Age 控制、配 HttpOnly/SameSite。
19. pushState/popstate 是 SPA 路由根基（history 路由要服务端 fallback）；Geolocation/DnD/Notification/Vibration/WebSocket/EventSource 考区别与边界即可。

**一句话**
> Web Components 的本质是「把封装下沉为平台能力」——元素定义、样式隔离、模板复用各有一层标准边界；真正决定选型的是数据流与 SSR 的代价账，而 dialog/popover/inert 这批新原语，正在把「框架组件库的浮层们」一步步还给 HTML。
