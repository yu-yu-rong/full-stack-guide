# 现代选择器、Nesting 与 @scope

> 一句话概括：现代 CSS 选择器早已不是「一层层往下找元素」的字符串，而是一门带逻辑（`:is()`/`:where()`/`:not()`/`:has()`）、带作用域（Nesting 的 `&` 与 `@scope`）的小语言——它的能力边界由两件事共同决定：**特异性怎么算**，以及 **DOM 变化时浏览器要重算多少**；用错的代价往往不是样式不生效，而是优先级失控与整页样式重算。

预计阅读时间：大约 95 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：规范依据 **Selectors Level 4**（组合器、属性选择器、`:is()`/`:where()`/`:not()`/`:has()`、状态伪类）、**CSS Nesting Module Level 1**（`&` 与嵌套规则）、**CSS Scoping Level 1**（`@scope`，该特性的定义后来在草案间搬迁，MDN 现指向 CSS Cascading and Inheritance Level 6）、**CSS Pseudo-Elements Level 4**（`::details-content` 等）。浏览器支持按 MDN / caniuse 在 2026-11 的现状核对：`:has()` 自 **2023-12** 起 Baseline（Chrome 105 / Safari 15.4 / Firefox 121，caniuse 全球覆盖 96.09%）；CSS Nesting 自 **2023-12** 起 Baseline（Chrome 120 / Safari 17.2 / Firefox 117，全球 94.74%）；`@scope` 自 **2026-03** 起 Baseline 新可用（Chrome 118 / Safari 17.4 / Firefox 146，全球 93.23%）；`::details-content` 自 **2025-09** 起 Baseline。规范与实现存在出入之处单独标注「以 MDN 为准」。

全文按「**结论 → 机制 → 边界/代价 → 实践/追问**」四段展开：先给判断，再拆规范条款与浏览器行为，再标出失效条件与成本，最后落到可运行示例和面试追问。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1 全章、2.1~2.2、4.1~4.2、5.1、8 的 Q1/Q6 | 会用组合器与伪类；知道 `:has()` 能选「父级/前兄弟」；嵌套里交互态要写 `&:hover` |
| 中级（1~3 年） | 2、3、4.3~4.5、5.2~5.4、7.1 | `:has()` 的四条限制、`:is()`/`:where()` 的特异性替换、嵌套特异性的真实算法 |
| 高级（3 年+） | 2.4、5.4、5.6、6.2~6.3、7.2 | 失效集与样式重算、`&` 与 `:is()` 的等价性、`@scope` 的 proximity 与层叠顺序 |
| 选型/架构 | 3.3、5.5~5.6、6.4、7.3~7.4 | 该不该用嵌套代替 Sass、`@scope` vs Shadow DOM vs CSS Modules、特异性治理 |

目录：

1. 基础速查：组合器、属性选择器、结构性伪类与伪元素
2. `:has()`：关系选择器的语义、用法与四条硬限制
3. `:is()` / `:where()` / `:not()`：可原谅列表与特异性替换
4. 状态与交互伪类：从 `:focus-visible` 到 `:user-invalid`、`::details-content`
5. CSS Nesting：`&` 的语义、隐式嵌套与「不按展开计算」的特异性
6. `@scope`：作用域根、边界（donut）与邻近性
7. 工程与性能：右到左匹配、`:has()` 失效集、特异性治理、DevTools
8. 高频追问集
9. 参考资料

---

## 1. 基础速查：组合器、属性选择器、结构性伪类与伪元素

### 1.1 组合器

**结论**：组合器只表达「结构关系」，**不参与特异性计算**；特异性只看简单选择器（类型、类、ID、属性、伪类）。五个组合器里，`||` 至今没有跨浏览器实现，不能进生产。

| 组合器 | 名称 | 含义 | 示例 |
| --- | --- | --- | --- |
| 空格 | 后代 | 任意层级后代 | `.card .title` |
| `>` | 子 | 直接子元素 | `.card > .title` |
| `+` | 相邻兄弟 | 紧邻的**下一个**元素兄弟 | `h2 + p` |
| `~` | 一般兄弟 | 之后**所有**同级元素兄弟 | `h2 ~ p` |
| `\|\|` | 列 | 同一表格列内的单元格 | `col.selected \|\| td` |

**边界**：

- 兄弟组合器只认**元素兄弟**：两个元素之间夹着文本节点不影响 `+`，但夹着另一个元素就断开了。
- `+`/`~` 只能向后看，这是 CSS 没有「前兄弟组合器」的根因——想「根据后面的元素选中前面的元素」，只能靠 `:has()`（见第 2 章）。
- `||` 定义在 Selectors 4，用于表格列选择；但 MDN 的列组合器页面明确写「Currently, no browsers support this feature.」——目前没有任何浏览器实现，只能作为知识储备，不要写进项目代码。

**追问：`>` 和空格在性能上有区别吗？** 匹配算法上都可能触发祖先遍历，`>` 只是把「任意祖先」收紧成「父元素」，语义更精确、失效范围更小；但现代引擎的选择器匹配极少是瓶颈，真正的成本在样式重算范围（见 7.1）。

### 1.2 属性选择器

**结论**：属性选择器是「不用加类名就能表达状态」的工具——`[disabled]`、`[aria-current="page"]`、`[data-state="open"]` 都是零 JS 的状态钩子；六个匹配符的区别只在「怎么比字符串」。

| 写法 | 匹配规则 | 典型例子 |
| --- | --- | --- |
| `[attr]` | 只要存在该属性 | `[disabled]`、`[data-tooltip]` |
| `[attr="v"]` | 完全相等 | `[type="text"]` |
| `[attr~="v"]` | 空白分隔的词列表中包含 `v` | `[class~="btn"]`（等价 `.btn`） |
| `[attr\|="v"]` | 等于 `v`，或以 `v-` 开头 | `[lang\|="zh"]` 命中 `zh`、`zh-CN`、`zh-Hans` |
| `[attr^="v"]` | 前缀 | `a[href^="https://"]` |
| `[attr$="v"]` | 后缀 | `a[href$=".pdf"]` |
| `[attr*="v"]` | 子串 | `[title*="logo"]` |

**大小写标志**：`[attr="v" i]` 表示 ASCII 不区分大小写，`[attr="v" s]` 强制区分。默认行为取决于属性本身：HTML 里 `type`、`rel`、`dir` 这类**枚举属性**默认就按 ASCII 不区分大小写，`class`、`id`、`data-*` 默认区分。`i` 支持广泛；`s` 的支持面窄于 `i`，用前查 MDN 兼容表。

**边界与代价**：

- `[class~="btn"]` 与 `.btn` 等价但特异性相同（都是 0-1-0）——类选择器本质就是 `[class~=...]` 的语法糖。
- `[attr^="v"]` 是纯字符串前缀，不认语义：`href^="http"` 会同时命中 `http://` 与 `https://`，要写两个规则或用 `:is()` 合并（见 3.1）。
- 属性选择器适合**状态**，不适合当 BEM 的替代品：`[class*="card__title"]` 这种子串匹配既脆弱又贵。

### 1.3 结构性伪类与 An+B

**结论**：`An+B` 描述的是「位置集合」，`n` 从 0 开始取非负整数，最终位置 = `A×n + B`，**位置从 1 开始计数**，算出 ≤0 的位置直接不匹配；`:nth-child(... of S)` 则先把兄弟过滤成集合 `S`，再在这个集合里数。

| 伪类 | 语义 | 备注 |
| --- | --- | --- |
| `:first-child` / `:last-child` | 是父元素的第一个/最后一个**元素**子节点 | 等价 `:nth-child(1)` / `:nth-last-child(1)` |
| `:only-child` | 是父元素唯一的元素子节点 | 常用于「只有一张图时铺满」 |
| `:nth-child(An+B)` | 在同级**所有元素**中按位置匹配 | 计数包含不同类型元素 |
| `:nth-last-child(An+B)` | 从后往前数 | 可做「倒数第 N 个」 |
| `:first-of-type` / `:last-of-type` / `:only-of-type` | 在同类型兄弟中定位 | 按标签名分组 |
| `:nth-of-type(An+B)` | 同类型兄弟中按位置匹配 | 与 `:nth-child` 的差异只在「计数对象」 |
| `:empty` | 没有任何子节点 | 文本（含空白）算子节点；注释不算 |
| `:root` | 文档根元素（HTML 里是 `<html>`） | 特异性等同于伪类（0-1-0），常用于定义主题变量 |

**An+B 的四种常见形态**：

```css
li:nth-child(odd)   { }  /* 1,3,5… 等价 2n+1 */
li:nth-child(even)  { }  /* 2,4,6… 等价 2n */
li:nth-child(3n+4)  { }  /* 4,7,10,13… */
li:nth-child(-n+3)  { }  /* 前 3 个：n=0→3, n=1→2, n=2→1, n=3→0 不匹配 */
```

**`of S` 语法**（Selectors 4）：`:nth-child(An+B of S)` 先把满足 `S` 的兄弟筛出来，再在筛选结果里按 `An+B` 数。它是「斑马纹遇到隐藏行就错位」的标准解：

```css
/* 隐藏行不参与计数：可见行仍保持奇偶交替 */
tbody > tr:nth-child(even of :not([hidden])) { background: #f6f8fa; }

/* 与上面不同：先要求是前 3 个孩子，再要求 .noted —— 位置在过滤之前 */
tbody > tr.noted:nth-child(-n + 3) { }
```

**特异性**：`:nth-child(An+B of S)` 的权重 = 伪类本身 (0,1,0) + `S` 中最高的特异性。因此 `p:nth-child(2 of .item)` 是 (0,2,1)，比 `p:nth-child(2)`（0,1,1）多带了一个类——`of S` 不只是「换计数对象」，也会抬高优先级。

**边界**：

- `:empty` 与「视觉为空」不是一回事：`<div> </div>`（一个空格）不是 `:empty`；`<div><!-- c --></div>` 是 `:empty`；`::before` 生成的内容也不影响。需要「视觉为空」时用 `:has()` 判内容，或让模板输出不留空白。
- `:nth-child(n)` 与裸 `p` 匹配同一批元素，但特异性更高（0-1-1 vs 0-0-1）。可以用它「无意中」提升优先级，但这是反模式——治理优先级应该用 `:where()` 与 `@layer`（见 7.3）。
- `:nth-of-type` 按**标签名**分组，不按类名：`div.item:nth-of-type(2)` 数的是「第 2 个 div」，不是「第 2 个 .item」。

### 1.4 伪元素清单

**结论**：伪元素是「浏览器生成的、选择器里看不见的真实盒子」，除了 `::part()`/`::slotted()` 这类 Shadow DOM 桥接，绝大多数伪元素**必须是选择器的最后一个组件**，且一个选择器只能带一个（`::before` 与 `::after` 要写两条规则）。

| 伪元素 | 作用 | 关键限制 |
| --- | --- | --- |
| `::before` / `::after` | 在元素内容前后生成盒子 | 必须声明 `content`（哪怕是 `content: ""`）；**替换元素**（`img`、`input`、`br`、`video` 等）上不生成；一个选择器只能有一个 |
| `::marker` | 列表项标记、`summary` 的三角 | 只能改有限的属性：`color`、字体相关、`content`、`white-space`、动画/过渡 |
| `::selection` | 用户选中的文本 | 只能改 `color`、`background-color`、`text-decoration`、`text-shadow` 等少量属性 |
| `::placeholder` | 输入框占位文本 | 只能改文本相关属性；部分浏览器默认带 `opacity`，要显式设 1 |
| `::backdrop` | **顶层（top layer）**元素背后的遮罩 | 只对 `dialog`（`showModal()`）、`[popover]`、全屏元素生效；普通 `z-index` 元素没有 backdrop |
| `::file-selector-button` | `<input type="file">` 的按钮 | 旧 WebKit 需 `::-webkit-file-upload-button` |
| `::first-letter` | 块容器首字母 | 只对块级容器生效；可改字体、颜色、margin/padding/border、float 等有限属性 |
| `::first-line` | 块容器首行 | 同上，且首行会随宽度变化 |
| `::part()` / `::slotted()` | 穿透 Shadow DOM 边界的样式钩子 | 见 1.5 |
| `::details-content` | `<details>` 的展开内容容器 | Baseline 2025-09；见 4.3 |

**边界与代价**：

- `::before/::after` 在替换元素上无效，是「给 `<input>` 加图标不生效」的第一大原因——包一层 wrapper，或改用 `background-image`。
- 伪元素的内容**不进 DOM 树**：不可选中（除非 `user-select`）、不被读屏软件稳定朗读、不能被 JS 查询。承载语义的内容不要放伪元素；`content` 里的文本在部分浏览器里也无法被翻译。
- `content: attr(data-label)` 可以读属性，但读不到「计算后的样式」，也不能做条件逻辑。

**实践**：装饰性图形（箭头、分隔线、角标）用伪元素；状态文案用真实节点；图标按钮的可访问名称用 `aria-label` 而不是 `::before` 的 `content`。

### 1.5 `::part()` / `::slotted()` 与 Shadow DOM

**结论**：Shadow DOM 的样式边界是「外部选择器进不去、内部选择器出不来」，`::part()` 是**从外部**点名样式化 shadow 内部元素，`::slotted()` 是**从内部**样式化被分发进来的 light DOM 子节点——两者方向相反，都不是「穿透一切」的万能钥匙。

| 维度 | `::part(name)` | `::slotted(compound)` |
| --- | --- | --- |
| 写在哪 | shadow 宿主的**外部**样式表 | shadow 树的**内部**样式表 |
| 目标 | shadow 树里带 `part="name"` 的元素 | 被 `<slot>` 分发的 light DOM 子节点 |
| 选择器能力 | 可接伪类（`::part(btn):hover`），**不能**接结构性伪类（`:empty`、`:last-child`），也不能链第二个 `::part()` | 只接受**复合选择器**（不能带组合器），只作用于顶层被分发节点 |
| 多层嵌套 | 只对直接父级可见，需要 `exportparts` 逐层导出 | 只作用于直接分发给该 slot 的节点，不递归 |
| 特异性 | `::part(name)` 本身是 (0,0,1)，**part 名不计权重**；其后追加的 `:hover` 等才各计一个伪类 (0,1,0) | 伪元素级 + 参数（细节以规范为准） |
| Baseline | 2020-07 起 widely available | 与 Shadow DOM v1 同期 |

**机制**：`part="tab active"` 是一个**名字集合**，`::part(tab)` 与 `::part(active)` 都能命中同一个元素；`::part(tab active)` 要求两个名字**同时**存在（顺序无关）。`exportparts="tab: outer-tab"` 把内部名字映射给再上一层。

**边界**：`::part()` 只能改「作者显式暴露的部分」，且不能借它做结构选择（不能 `::part(x) > *`）；继承属性与 CSS 自定义属性本来就能穿过 shadow 边界，这是比 `::part()` 更常用的「主题下发」通道。

**追问：`::part()` 和 `:host` / `:host-context()` 什么关系？** `:host` 在 shadow 内部选中宿主本身，`:host(.dark)` 按宿主类名条件命中；`::part()` 则从外部反向点名内部节点。三者合起来才是完整的「组件样式 API」。

---

## 2. `:has()`：关系选择器的语义、用法与四条硬限制

### 2.1 语义：以「主体」为锚点的相对选择器

**结论**：`E:has(rs)` 的语义是「**存在**一个元素，从 `E` 出发按相对选择器 `rs` 能找到它」——被选中的始终是 `E`（主体/锚点），不是参数里的元素。所以它既能表达「父选择器」（`section:has(> .featured)`），也能表达「前兄弟」（`h2:has(+ p)`），本质是 CSS 的「前瞻断言」。

**机制**：

```css
/* 参数默认是后代轴：.card 的任意后代里有 img */
.card:has(img) { }

/* 显式子代：只有直接子元素 img 才算 */
.card:has(> img) { }

/* 相邻兄弟：选中「后面紧跟 .error 的 input」 */
input:has(+ .error) { border-color: crimson; }

/* 一般兄弟：选中「后面任意位置有 .hint 的 label」 */
label:has(~ .hint) { }
```

这和正则的 lookahead 同构：`.abc:has(+ .xyz)` ≈ `abc(?=xyz)`；否定形式就是 `:not(:has(+ .xyz))`（见 2.3）。

```mermaid
flowchart LR
    A[":has(> img) 的参数<br/>relative selector"] --> B["以主体 .card 为锚点"]
    B --> C{"从锚点沿 > 找<br/>直接子元素 img"}
    C -- 命中 --> D[".card 匹配 :has()<br/>样式作用在 .card 上"]
    C -- 未命中 --> E["该 .card 不匹配<br/>继续下一个候选"]
```

**边界**：

- 它**不能**表达「后兄弟」：`A:has(+ B)` 选中的是 `A`，不是 `B`；想选 `B` 得写 `B` 自己的条件，CSS 没有「反向兄弟组合器」。
- 参数是**相对选择器**，不是普通选择器：`> img` 合法（相对锚点的子代），`img >` 非法。
- `:has()` 只回答「有没有」，不回答「有几个」；要按数量选，用 `:has(> :nth-child(4))` 表达「至少 4 个」（见 2.2）。

### 2.2 典型用法

**结论**：`:has()` 真正改变的是「**状态在子节点、样式要落在祖先**」这类场景——表单校验、卡片布局、导航当前项、布局分支，过去都要 JS 加类名，现在一条选择器解决。

**(1) 表单校验：把错误态提到字段容器上**

```css
/* 字段容器在「用户交互过且无效」时整体标红，而不是一加载就红 */
.field:has(input:user-invalid) {
  border-color: crimson;
  background: #fff5f5;
}
.field:has(input:user-invalid) .hint::before {
  content: "✕ ";
  color: crimson;
}
/* 整个表单有无效字段时禁用提交按钮（视觉层，真正的禁用仍应由 JS 控制） */
form:has(:user-invalid) button[type="submit"] { opacity: .5; }
```

为什么用 `:user-invalid` 而不是 `:invalid`：见 4.5——`:invalid` 在页面加载时就对空的 `required` 字段生效，用户还没输入就看到一片红。

**(2) 卡片：根据内部内容切换布局 / 内部 hover 抬起整卡**

```css
/* 有图才用左图右文布局；无图自然退化为纯文本卡 */
.card:has(> img) {
  display: grid;
  grid-template-columns: 120px minmax(0, 1fr);
  gap: 16px;
}

/* 悬停卡片内部的操作区时，整张卡抬起（过去要 :hover 加在父级并由 JS 判断） */
.card:has(.card__actions:hover) {
  transform: translateY(-2px);
  box-shadow: 0 12px 32px rgb(15 23 42 / .12);
}

/* 键盘焦点进入卡内任意可聚焦元素时，给整卡一个焦点环 */
.card:has(:focus-visible) { outline: 2px solid #2563eb; outline-offset: 2px; }
```

**(3) 布局分支：有侧栏才两列**

```css
.layout:has(> aside) { grid-template-columns: minmax(0, 1fr) 280px; }
```

**(4) 导航当前项 / 数量分支**

```css
.nav:has([aria-current="page"]) { /* 调整整体状态 */ }
.list:has(> :nth-child(4)) { /* 至少 4 项时的样式 */ }
```

**边界与代价**：

- 卡片 hover 的写法依赖「hover 目标在卡片内部」；**绝对定位不会让元素离开 DOM 子树**，`:has()` 仍然看得到它。真正看不到的是被 Portal/teleport 到卡片外、不再是后代的节点——top layer 本身不改变 DOM 归属，元素留在原子树里时 `:has()` 照样命中。
- `form:has(:user-invalid)` 这类「整表单」锚点子树大，DOM 变化时重算面也大，适合一次性校验，不适合每帧变化的实时预览（见 7.2）。
- `:has()` 规则在旧浏览器里**整条丢弃**，所以布局的「基础形态」必须在不依赖 `:has()` 时也成立（见 2.5）。

**追问：`:has()` 能替代 JS 的状态类吗？** 只能替代「纯展示、可从 DOM 推导」的状态。涉及持久化、跨组件、需要读写历史的业务状态仍归 JS；`:has()` 的定位是**样式层的增强**，不是状态管理。

### 2.3 与 `:not()` / `:is()` 组合

**结论**：`:has()` 是断言，`:not()` 是取反，`:is()` 是并集——三者组合能表达「没有某结构的容器」「参数多选」这类复杂条件，但要注意 `:not(:has(...))` 的匹配范围是「除此之外的所有元素」。

```css
/* 「没有任何无效字段的表单」——注意它会命中 html/body 等一切不是该表单的元素，必须限定主体 */
form:not(:has(:user-invalid)) .submit { opacity: 1; }

/* 参数里做并集：有 img 或 video 的媒体卡 */
.media-card:has(:is(img, video)) { }

/* 主体做并集：两种卡片都要求有标题 */
:is(.card, .panel):has(> .title) { }

/* 否定 + 关系：标题后面没有副标题的 section */
section:has(> h2):not(:has(> h2 + p)) { }
```

**边界**：

- `:not(:has(...))` 里的 `:has()` 是合法的（`:not()` 的参数允许复杂选择器），但 `:has(:not(...))` 与 `:not(:has(...))` 语义不同：前者是「有一个不满足 X 的后代」，后者是「没有任何满足 X 的后代」。经典陷阱：`.card:has(:not(.loaded))` 在卡片同时含 `.loaded` 与 `.skeleton` 时仍然命中。
- `:is()` 是宽容列表，`:has()` 是严格列表：`:has(:is(.a, :bogus))` 里无效项被丢弃，`:has(.a, :bogus)` 整条失效（见 3.1）。

### 2.4 四条硬限制

**结论**：`:has()` 的限制不是浏览器偷懒，而是规范为了「选择器可判定、可增量失效」刻意设的边界：**不能嵌套、不能碰伪元素、特异性取参数最高、DOM 变化时要重算**。

**(1) 不能嵌套 `:has()`**

选择器规范与 MDN 的表述一致：

> "The `:has()` pseudo-class cannot be nested; `:has()` is not valid within `:has()`."

```css
/* ❌ 整条规则无效 */
.card:has(.body:has(> img)) { }

/* ✅ 把关系写进同一条相对选择器，语义严格等价（任意深度的 .body，其直接子元素是 img） */
.card:has(.body > img) { }

/* ✅ 串联两个 :has()：表达「两个条件分别成立」 */
.card:has(.body):has(img) { }
```

原因：嵌套会让「相对选择器」的锚点语义变成树上的递归搜索，匹配复杂度与失效传播都不可控。串联写法能表达「两个条件分别成立」，但**不等价于**「同一个后代同时满足两者」——需要严格等价时，把关系合并进同一条相对选择器。

**(2) 伪元素既不能做参数，也不能做锚点**

MDN 的表述是「pseudo-elements are not valid selectors inside `:has()` and pseudo-elements are not valid anchors for `:has()`」，并给出原因：很多伪元素是**条件存在**的（祖先样式变了它才出现），允许查询会引入**循环查询**（cyclic querying）。

注：MDN 中文版此段尚未同步，语义以英文版语法 `:has(<relative-selector-list>)` 与现行 Selectors 4 为准。

```css
/* ❌ 都无效 */
.card:has(::before) { }
.card::before:has(+ p) { }
```

**(3) 特异性取参数中最高的那个**

`:has()` 的特异性被「替换」为参数里最具体的复杂选择器（与 `:is()` 同规则），于是：

```css
.card:has(#promo) { }        /* 特异性 (1,1,0) —— 带上了 ID 权重 */
.card.is-featured { }        /* (0,2,0) —— 输给上面 */
```

这不是 bug，是「选择器不该因为实际匹配到哪一支而改变特异性」的性能取舍。要压掉就用 `:where()` 包参数：

```css
.card:has(:where(#promo)) { }   /* 只剩 .card 的 (0,1,0) */
```

**(4) 失效（invalidation）成本**

引擎必须在 DOM 变化时重新判断「哪些 `:has()` 锚点可能受影响」。锚点子树越大、参数越宽，需要重算的集合越大。MDN 给的三条实践建议：

| 建议 | 反例 | 正例 |
| --- | --- | --- |
| 锚点不要是 `body`、`:root`、`*` | `body:has(.modal)` | `.app-shell:has(.modal)` |
| 参数用 `>`、`+` 收紧范围 | `.list:has(.item)` | `.list:has(> .item)` |
| 避免「先找后代再回溯祖先」的形态 | `.a:has(.foo > *)` | `.a:has(.foo > .bar)` |

```css
/* 常见但危险：任何 DOM 变化都可能让整页重算 */
:root:has(dialog[open]) { overflow: hidden; }
/* 更稳：把锚点限定在真正会变的容器上，锁滚动交给 JS 或 body 上的显式类 */
```

**边界**：这些是**性能模型**而非规范保证，具体数字随引擎版本变化；「失效集」（invalidation set）是 Blink 等引擎的实现概念（见 7.2），不是 CSS 规范术语。

### 2.5 支持现状与降级

**结论**：`:has()` 已是 Baseline（2023-12），Chrome 105 / Safari 15.4 / Firefox 121 起可用，caniuse 2026-10 全球覆盖 96.09%；剩余风险主要在企业内网旧浏览器与部分国产内核，降级策略应当是「基础样式不依赖它 + 特性检测增强」。

```css
/* 1. 基础：无 :has() 也成立 */
.card { display: block; }
.card__media { margin-bottom: 12px; }

/* 2. 增强：支持才叠加 */
@supports selector(:has(*)) {
  .card:has(> img) {
    display: grid;
    grid-template-columns: 120px minmax(0, 1fr);
  }
  .card__media { margin-bottom: 0; }
}
```

**边界**：

- 没有 `:has()` 时**不能**用「另一条选择器」表达同样的父级条件——这是 CSS 表达力的硬缺口，只能靠服务端/JS 输出类名。
- 把 `:has()` 放进 `:is()`/`:where()` 的宽容列表，只能避免「整条列表失效」，不能让不支持 `:has()` 的浏览器理解它；真正的兜底仍是 `@supports` + 基础规则。
- `@supports selector(:has(*))` 本身的兼容性远早于 `:has()`（以 MDN 为准），可以放心用作渐进增强的开关。

**追问：为什么 Safari 反而最先支持？** Safari 15.4（2022-03）先于 Chrome 105 与 Firefox 121 落地，这与 WebKit 在 `:has()` 上的实现投入有关；面试里能说出「Safari 是第一个」比背版本号更有信息量。

---

## 3. `:is()` / `:where()` / `:not()`：可原谅列表与特异性替换

### 3.1 可原谅选择器列表：谁宽容、谁严格

**结论**：`:is()` 与 `:where()` 接受 `<forgiving-selector-list>`——列表里某一项解析失败，只丢弃该项，其余照常生效；`:not()` 与 `:has()` 接受的是**非宽容**列表，任何一项无效都会让整条规则失效。

```css
/* 支持的浏览器里等价于 :valid；不支持的浏览器里整条规则仍在（只是少了 :unsupported 分支） */
:is(:valid, :unsupported) { }

/* 只要有一个浏览器不认识 :unsupported，整条规则被丢弃，连 :valid 也没了 */
:valid, :unsupported { }
```

MDN 的原话是「if one fails to parse, the incorrect or unsupported selector will be ignored and the others used」，并明确 `:not()` 相反：

> "If any selector passed to the `:not()` pseudo-class is invalid or not supported by the browser, the whole rule will be invalidated."

**边界**：

- 宽容只解决**解析失败**，不解决**语义不对**：`:is(.a, #b)` 在参数合法时，特异性仍取最高的 `#b`。
- `:is()`/`:where()` 的参数里不能放伪元素（`::before` 会被丢弃或使参数无效），伪元素要写在列表外面。
- 若老浏览器连 `:is()` 都不支持，整条规则仍然失效——宽容列表保护的是「`:is()` 内部」，不是「`:is()` 本身」。这也是 `:not(:is(.foo, :bogus))` 这种写法的价值：把宽容包在严格外面。

### 3.2 特异性规则：替换，而不是相加

**结论**：`:is()`、`:where()`、`:not()`、`:has()` 都是**函数式伪类**，它们的特异性不是「伪类本身 + 参数」，而是**被参数替换**：前三个中 `:is()`/`:not()`/`:has()` 取参数里最具体的一个，`:where()` 恒为 0。

| 写法 | 特异性 | 说明 |
| --- | --- | --- |
| `.a :is(.b, #c)` | (1,1,0) | 取 `#c` 的 ID 权重，即使实际匹配的是 `.b` |
| `.a :where(.b, #c)` | (0,1,0) | `:where()` 归零，只剩 `.a` |
| `div:not(.a)` | (0,1,1) | `:not()` 不额外加成，只带入 `.a` |
| `:not(#x)` | (1,0,0) | 参数是 ID |
| `.card:has(> #x)` | (1,1,0) | 参数是 ID |
| `:where(ul, ol)` | (0,0,0) | 完全归零 |

**机制**：这条规则和 `:is()` 的「选择器列表取最高」是同一个抽象——一个选择器不能因为「这次实际匹配到了哪一支」而拥有不同特异性，否则匹配算法要为每个元素维护多套权重。规范对嵌套的 `&` 也复用了同一套逻辑（见 5.4），这不是巧合。

**边界与代价**：

- 「压缩选择器」有隐性成本：`:is(h1, h2, #title)` 会把 ID 权重带给所有分支。合并长列表前先确认参数里没有高权重选择器。
- `:where()` 归零后，覆盖它只需要一个普通类，但也意味着**任何**后出现的同权重规则都能覆盖它——必须靠源码顺序或 `@layer` 兜底。
- `:not()` 的特异性「只取参数」意味着 `:not(.a)` 与 `.a` 权重相同；给否定条件加类名不会「更弱」，反而可能更强。

### 3.3 `:where()` 恒 0 的三个正当用途

**结论**：`:where()` 的唯一价值是「参与匹配但不参与优先级竞争」，它应该出现在**你不希望赢**的地方：重置样式、组件默认值、第三方样式覆盖。

```css
/* 1. 重置：任何业务样式都能一行覆盖 */
:where(ul, ol) { margin: 0; padding-inline-start: 1.25em; }
:where(h1, h2, h3, h4) { margin-block: 0; }

/* 2. 组件默认值：组件库给出「最弱」的基线 */
:where(.btn) {
  padding: .5em 1em;
  border-radius: 6px;
  border: 1px solid transparent;
}

/* 3. 第三方/富文本：把作用域压到 0，外部主题无需 !important */
:where(.prose) :where(h2) { margin-top: 2em; }
.prose h2 { margin-top: 1.5em; }   /* 业务侧一个普通选择器即可覆盖 */
```

**边界**：

- 归零不是「无样式」：`:where()` 规则仍然参与层叠，只是权重为 0；同一层里后出现的 0 权重规则会覆盖先出现的。
- 与 `@layer` 叠加时要理清顺序：**未分层的样式优先于所有分层样式**（unlayered wins），`:where()` 归零不能逆转层顺序。
- 不要用 `:where()` 包住「必须赢」的规则——那就等于把优先级交给运气。

### 3.4 `:not()`：多参数、严格列表与常见陷阱

**结论**：`:not()` 现在接受**选择器列表**（Selectors 4），`:not(.a, .b)` 等价 `:not(.a):not(.b)`；参数不能含伪元素，且不是宽容列表。

```css
/* 多参数：既不是 .a 也不是 .b */
.item:not(.a, .b) { }

/* 等价写法 */
.item:not(.a):not(.b) { }

/* 复杂选择器参数：排除「表格里的链接」 */
body a:not(table a) { }
```

**边界**：

- `body :not(table) a` 并**不能**排除表格里的链接：`a` 的父链上只要有任意一个非 `table` 祖先（`td`、`tr`、`tbody`）就满足 `:not(table)`。正确写法是把否定放在主体上：`a:not(table a)`。
- `:not(*)` 永远不匹配任何元素（`*` 匹配所有元素，取反为空集），写了等于删规则。
- `:not(.foo)` 会命中 `<html>`、`<body>` 等一切非 `.foo` 元素；把它当「全局兜底」时必须限定主体，否则会误伤。
- 老浏览器只支持单参数 `:not(简单选择器)`；多参数 `:not(a, b)` 与复杂选择器参数是后来才统一的（Chrome 88 / Firefox 84 量级，以 MDN 为准）。

### 3.5 兼容性小结

| 特性 | 起点（大致） | 备注 |
| --- | --- | --- |
| `:is()` / `:where()` | Chrome 88 / Safari 14 / Firefox 78（2021 前后） | 已属安全区 |
| `:not()` 多参数 | Chrome 88 / Firefox 84 / Safari 9 | Safari 支持很早，Chrome 较晚 |
| `:has()` | Chrome 105 / Safari 15.4 / Firefox 121 | Baseline 2023-12 |

**实践**：新项目可以直接用；需要兼容 2020 年前的浏览器时，把 `:is()` 展开成逗号列表、把 `:not(a, b)` 拆成链式 `:not()`，并保留 `@supports` 增强分支。构建期可用 PostCSS 的 `postcss-preset-env` 做降级，但它不会替你修特异性——特异性问题只能在写的时候避免。

---

## 4. 状态与交互伪类：从 `:focus-visible` 到 `:user-invalid`

### 4.1 交互与焦点

**结论**：`:hover` / `:active` / `:focus` 描述「输入设备当前动作」，`:focus-visible` 描述「浏览器认为该显示焦点指示」，`:focus-within` 描述「自己或后代被聚焦」——四者语义不同，混用是「鼠标点一下也出现焦点环」或「键盘用户看不到焦点」的根源。

| 伪类 | 命中条件 | 典型用途 | 坑 |
| --- | --- | --- | --- |
| `:hover` | 指针悬停在元素上 | 卡片抬起、菜单展开 | 触屏上会「粘住」，用 `@media (hover: hover)` 限定 |
| `:active` | 元素被按下（鼠标/键盘 Space/Enter） | 按钮按压态 | 拖拽经过也会触发 |
| `:focus` | 元素获得焦点（任何方式） | 兼容旧浏览器的焦点样式 | 鼠标点击也命中，直接用它画环会「点一下就亮」 |
| `:focus-visible` | 浏览器判定「焦点应可见」 | 键盘焦点环 | 判定是启发式，不是规范死规则（见 4.4） |
| `:focus-within` | 自身或任意后代获得焦点 | 表单组整体高亮、下拉容器保持展开 | 会沿祖先链一路命中，注意作用范围 |
| `:target` | URL 片段指向该元素 | Tab 面板、锚点高亮 | 需要 `id` 与 `#hash` 对应 |
| `:target-within` | 自身或后代是 target | 早期 Selectors 4 草案出现过，现已被移除 | 无浏览器支持，不要使用 |
| `:open` | `details`/`dialog`/`select` 处于展开态 | 统一展开态选择器 | 与 `[open]` 属性不完全等价（见 4.3） |

```css
/* 只在真正支持悬停的设备上做 hover 效果 */
@media (hover: hover) and (pointer: fine) {
  .card:hover { transform: translateY(-2px); }
}

/* 焦点环：键盘可见、鼠标不打扰 */
:where(a, button, input, select, textarea):focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

**边界**：`outline` 不占布局，`box-shadow` 也不占，但 `outline-offset` 为负会把环画进元素内部，遇到 `overflow: hidden` 的祖先会被裁掉；需要「环 + 圆角」时用 `outline` 而不是 `border`，避免布局跳动。

### 4.2 表单状态

**结论**：表单伪类分三组——**值状态**（`:checked`/`:indeterminate`/`:placeholder-shown`）、**约束状态**（`:required`/`:optional`/`:valid`/`:invalid`/`:in-range`/`:out-of-range`）、**可编辑状态**（`:read-only`/`:read-write`/`:disabled`/`:enabled`）；`user-*` 变体是「加入交互时机」的约束状态。

| 伪类 | 命中条件 | 备注 |
| --- | --- | --- |
| `:checked` | 单选/复选被选中，或 `option` 被选中 | 不含 `indeterminate` |
| `:indeterminate` | 复选框 `indeterminate = true`，或单选组一个都没选 | 只能用 JS 设 `indeterminate` |
| `:disabled` / `:enabled` | 表单控件禁用/可用 | 继承 `fieldset[disabled]` |
| `:required` / `:optional` | 有/无 `required` | |
| `:valid` / `:invalid` | 通过/未通过约束校验 | **加载即判定**，空 `required` 一开始就是 `:invalid` |
| `:user-valid` / `:user-invalid` | 用户交互后才判定的 valid/invalid | 见 4.5 |
| `:in-range` / `:out-of-range` | 数值在/不在 `min`~`max` 内 | 只对有范围语义的控件生效 |
| `:read-only` / `:read-write` | 不可/可编辑 | `contenteditable` 也算 `:read-write` |
| `:placeholder-shown` | 正在显示 placeholder | 值非空即不命中；可做浮动标签 |
| `:autofill` | 被浏览器自动填充 | 非 Baseline，见 4.6 |
| `:default` | 默认选项（`checked`/`selected` 的初始项） | 与「当前选中」不同 |

```css
/* 浮动标签：placeholder 显示时标签在框内，隐藏时上浮 */
.field { position: relative; }
.field label {
  position: absolute; inset-inline-start: 12px; top: 50%;
  translate: 0 -50%; transition: .15s ease;
  pointer-events: none;
}
.field input:not(:placeholder-shown) + label,
.field input:focus + label {
  top: 0; translate: 0 -50%; font-size: 12px;
  background: #fff; padding-inline: 4px;
}
```

**边界**：`:valid`/`:invalid` 对所有带约束的控件生效，`<form novalidate>` 不会改变它们——`novalidate` 只关掉提交时的原生校验 UI，不关 CSS 状态。想要「提交后才红」，用 `:user-invalid` 或在 `<form>` 上加 `data-submitted` 再配合 `:has()`。

### 4.3 顶层元素、Popover 与 `<details>`

**结论**：`:modal`、`:popover-open`、`::backdrop` 都属于「顶层（top layer）」体系：用 `showModal()` 打开的 `dialog` 进顶层并带遮罩，popover 打开时进顶层，全屏元素也在顶层；`<details>` 则是另一套「展开态」语义，`::details-content` 让它的内容第一次可以被样式化。

| 选择器 | 命中 | 配套 |
| --- | --- | --- |
| `:modal` | `dialog.showModal()` 打开的对话框、全屏元素 | `::backdrop` 画遮罩 |
| `:popover-open` | 处于 showing 状态的 `[popover]` | `::backdrop`（popover 也支持） |
| `:open` | `details[open]`、`dialog[open]`、可自定义 `select` 的展开态 | 比 `[open]` 更语义化 |
| `::backdrop` | 顶层元素背后的遮罩层 | 不能被普通元素命中 |
| `::details-content` | `<details>` 中除 `<summary>` 外的内容容器 | Baseline 2025-09 |

```css
dialog::backdrop { background: rgb(15 23 42 / .45); backdrop-filter: blur(2px); }
dialog:modal { border: 0; border-radius: 12px; }

/* details 展开动画：content-visibility 是离散属性，需要 allow-discrete；
   高度用 grid 行 0fr → 1fr 过渡（auto 不可插值，block-size: auto 不会有动画）。
   minmax(0, …) 把最小行高钉成 0，否则 auto 最小尺寸会让 0fr 收不回去 */
details::details-content {
  display: grid;
  grid-template-rows: minmax(0, 0fr);
  overflow: clip;
  opacity: 0;
  transition: grid-template-rows .25s, opacity .25s, content-visibility .25s allow-discrete;
}
details[open]::details-content { grid-template-rows: minmax(0, 1fr); opacity: 1; }
```

**边界**：

- `dialog[open]` 包含「用 `show()` 打开的非模态对话框」，`:modal` 只匹配 `showModal()`；两者不要混用。
- `::backdrop` 的样式作用域与继承规则在浏览器间有过变化（早期不继承宿主，后来允许继承），做主题时以 MDN 当前口径为准。
- `::details-content` 的 `content-visibility` 会在展开/收起时在 `hidden`/`visible` 之间切换，所以「高度过渡」要同时过渡 `content-visibility` 并加 `allow-discrete`，否则收起瞬间内容直接消失。另外 `auto` 默认不可插值，`block-size: auto` 不会产生动画：要么用上面的 `0fr → 1fr`，要么在 Chrome 129+ 声明 `interpolate-size: allow-keywords` 让 `auto` 参与过渡（其他引擎以 MDN 为准）。

### 4.4 `:focus-visible` 的判定启发式

**结论**：`:focus-visible` 不是一个「键盘/鼠标」的硬开关，而是规范留给 UA 的**启发式**：元素获得焦点时，由浏览器判断「此刻显示焦点指示是否对用户有帮助」。文本输入类控件几乎总是命中（用户需要知道光标在哪），按钮类控件则取决于**最近一次交互方式**。

**机制**（Selectors 4 的意图，实现细节因引擎而异）：

| 场景 | 典型结果 |
| --- | --- |
| Tab 键移动到按钮 | 命中（键盘模态） |
| 鼠标点击按钮 | 不命中（指针模态） |
| 鼠标点击后按 Tab | 命中（模态切回键盘） |
| 点击文本输入框 | 命中（输入类控件始终需要指示） |
| 脚本 `el.focus()` | 取决于上一次输入模态；可用 `el.focus({ focusVisible: true })` 显式要求（支持情况以 MDN 为准） |
| 在可聚焦容器内点击子元素 | 容器 `:focus-within` 命中，`:focus-visible` 不一定 |

**边界与代价**：

- 各引擎的启发式并不完全一致，跨浏览器像素级一致不可能；把它当「增强」而不是「业务逻辑」。
- 自定义组件要可聚焦才有 `:focus-visible`：`tabindex="0"` + 键盘事件，或直接用原生控件。
- **不要**为了「好看」写 `outline: none` 而不给替代：这会让键盘用户完全失去位置感知，违反 WCAG 2.4.7（Focus Visible）。正确做法是换成更醒目的 `outline`/`box-shadow` 环，并保证对比度。

```css
/* 反模式 */
button:focus { outline: none; }

/* 正模式：区分鼠标与键盘，且始终保留可见指示 */
button:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

### 4.5 `:user-invalid` 与 `:invalid` 的时机差异

**结论**：`:invalid` 是**状态**——只要值不满足约束就为真，页面一加载、空 `required` 字段就是 `:invalid`；`:user-invalid` 是**状态 + 交互时机**——用户交互过（输入、失焦、尝试提交）之后才为真。所以「一进页面满屏红」用 `:invalid`，「用户填错了才提示」用 `:user-invalid`。

| 时刻 | 空 `required` 输入框 | 用户输入非法值后失焦 | 提交后 | 改回合法值 |
| --- | --- | --- | --- | --- |
| `:invalid` | ✅ 命中 | ✅ | ✅ | ❌ 不再命中 |
| `:user-invalid` | ❌ 不命中 | ✅（多数引擎在失焦/输入后） | ✅ | ❌ |
| `:user-valid` | ❌ | ❌（值非法） | ❌ | ✅（交互后合法） |

MDN 对 `:user-invalid` 的定义是「在用户尝试提交表单之后、且用户再次与该控件交互之前」匹配，且它要求元素本身满足 `:invalid`、`:out-of-range` 或「空白但 `:required`」之一。

**实践**：

```css
/* 推荐：只在用户交互后提示错误 */
input:user-invalid { border-color: crimson; }

/* 需要「提交后才整体标红」时，用表单级状态 + :has() */
form[data-submitted]:has(input:invalid) .form-error { display: block; }
```

**边界**：`:user-invalid` 的「交互」判定由 UA 定义，不同浏览器对「输入中」与「失焦」的时机略有差异；对 `type="email"` 这类「输入到一半必然非法」的控件，它仍可能在输入过程中闪红，需要配合防抖或只在 `blur` 后加类。

### 4.6 `:autofill` 与 `-webkit-autofill` 的坑

**结论**：标准 `:autofill` **不是 Baseline**（MDN 2026-11 标为 Limited availability），WebKit 长期只认 `:-webkit-autofill`；更麻烦的是浏览器用**UA 样式表的 `!important`** 给自动填充控件上色，普通声明覆盖不掉。

MDN 记录的 Chrome 内部规则（节选）：

```css
input:-internal-autofill-selected {
  appearance: menulist-button;
  background-image: none !important;
  background-color: light-dark(rgb(232 240 254), rgb(70 90 126 / 0.4)) !important;
  color: fieldtext !important;
}
```

因此 `background-color`、`background-image`、`color` 在「已选中且聚焦」的自动填充控件上**改不动**，能改的是 `appearance`，以及未聚焦状态下的这些属性。

**实践**（常见 workaround，不保证长期有效）：

```css
input:-webkit-autofill,
input:-webkit-autofill:hover,
input:-webkit-autofill:focus {
  /* 用 inset box-shadow 画一层盖住 UA 背景 */
  box-shadow: inset 0 0 0 1000px var(--field-bg, #fff);
  -webkit-text-fill-color: var(--field-fg, #0f172a);
  caret-color: var(--field-fg, #0f172a);
  transition: background-color 9999s ease-out; /* 部分版本需要这一行拖延重绘 */
}
```

**边界**：这是与 UA 样式博弈的 hack，浏览器更新随时可能失效；更稳的做法是让设计接受「自动填充有底色」，或用 `:autofill` + `@supports` 做渐进增强，并接受 WebKit 下退回 `:-webkit-autofill`。

---

## 5. CSS Nesting：`&` 的语义、隐式嵌套与「不按展开计算」的特异性

### 5.1 `&` 的语义与隐式嵌套

**结论**：`&` 是「父规则选择器列表的占位符」，规范把它**脱糖为 `:is(父列表)`**；嵌套规则默认用**后代组合器**连接父级，以组合器开头则改成对应的关系（`>`/`+`/`~`）。现代语法允许几乎任何选择器直接嵌套，但**交互态必须写 `&`**，否则语义会从「自己」变成「后代」。

```css
.card {
  --pad: 1rem;
  padding: var(--pad);

  &:hover { box-shadow: 0 8px 24px rgb(15 23 42 / .12); }   /* .card:hover */
  & > .card__title { margin: 0; }                            /* .card > .card__title */
  .card__body { color: #334155; }                            /* .card .card__body（后代） */
  > .card__footer { border-top: 1px solid #e2e8f0; }         /* .card > .card__footer */
  &.is-active { border-color: #2563eb; }                     /* .card.is-active */
  .dark & { background: #0f172a; color: #e2e8f0; }           /* .dark .card */

  @media (width >= 48rem) {
    padding: calc(var(--pad) * 2);                           /* 嵌套 at-rule */
  }
}
```

**四个高频语义点**：

| 写法 | 实际含义 | 说明 |
| --- | --- | --- |
| `.card { :hover { } }` | `.card :hover` | ❌ 经典错误：没写 `&`，变成「后代里被 hover 的元素」 |
| `.card { &:hover { } }` | `.card:hover` | ✅ |
| `.card { div { } }` | `.card div` | ✅ 类型选择器可直接嵌套（relaxed nesting） |
| `.card { &__title { } }` | 无效 | ❌ `&` 后不能直接拼接标识符；用扁平类 `.card__title` |

**边界**：

- `&` 不能代表伪元素（与 `:is()` 一致）：`&` 只代表父规则匹配的**元素**；`&::before` 是合法的「元素 + 伪元素」，但 `&` 本身不会变成 `::before`。
- 选择器里的类型选择器必须位于复合选择器首位：`&div` 非法，要写 `div&`。
- 「只有类型选择器可以省略 `&`」是 Chrome 120 之前的旧语法（早期 relaxed nesting 只放开类型选择器）；现在 `.bar`、`#id`、`[attr]`、`:has()` 都可直接嵌套，但省略 `&` 一律按后代/相对关系解释。
- 声明可以写在嵌套规则之后（nested declarations rule，Chrome 120 起完整支持），但混排会降低可读性，团队规范建议「声明在前、规则在后」。

### 5.2 展开模型：概念上等价，特异性上不等价

**结论**：理解嵌套最有效的心智模型是「**先展开成一条选择器**」，但必须记住：这个模型只对**单选择器父规则**成立；父规则有多条选择器时，`&` 会取最高特异性，展开模型会算错（见 5.4）。

```css
/* 写法 A */
.card, .panel {
  & .title { color: #0f172a; }
}

/* 概念展开：& 换成 :is(.card, .panel) */
:is(.card, .panel) .title { color: #0f172a; }

/* 文本展开（仅用于理解结构，不用于算特异性） */
.card .title,
.panel .title { color: #0f172a; }
```

```mermaid
flowchart TD
    A["解析父规则<br/>.card, .panel"] --> B["解析子规则<br/>& .title"]
    B --> C["& 替换为 :is(.card, .panel)"]
    C --> D["匹配语义：:is(.card, .panel) .title"]
    D --> E["特异性：:is() 取最高分支<br/>+ .title"]
    E --> F["注意：不等于文本展开后<br/>逐条计算的结果"]
```

**边界**：devtools 里看到的「展开后选择器」是**匹配结果**的展示，不是特异性的计算依据；Chrome 的 Styles 面板会直接给出类似于 `(0,2,0)` 的权重，那个才是层叠实际使用的值（见 7.5）。

### 5.3 嵌套 at-rule

**结论**：`@media`、`@supports`、`@layer`、`@container`、`@starting-style` 都可以写在样式规则内部，条件与父级是**逻辑与**关系；at-rule 本身不改变选择器特异性，只改变生效条件或层顺序。

```css
.card {
  @media (width >= 48rem) { padding: 2rem; }        /* 仅在宽屏且 .card 内生效 */
  @supports (display: grid) { display: grid; }
  @container card (width > 320px) { grid-template-columns: 1fr 1fr; }
  @layer components { .card__title { font-weight: 600; } }
}
```

**边界**：

- 嵌套的 `@layer` 会把内部规则放进该层，层顺序仍由最外层声明决定；不要指望「嵌套」自动提升优先级。
- `@media` 嵌套不会合并成一条媒体查询字符串，但语义上等价于「父规则 + 媒体条件」同时满足。
- 过度嵌套 at-rule 会让「这条样式在什么条件下生效」难以追踪，超过两层建议拆平。

### 5.4 特异性：`&` 取父列表最高值，**不是**展开后的选择器

**结论**（本文最需要记住的一条）：嵌套规则的特异性**不是**把父选择器文本代入后逐条计算的结果。规范规定 `&` 的特异性等于**父规则选择器列表中最高的那个**（与 `:is()` 完全一致），没有父列表时为 0。因此「嵌套 = 展开」只在父规则只有一条选择器时成立。

规范原文（CSS Nesting 1 §4）：

> "The specificity of the nesting selector is equal to the largest specificity among the complex selectors in the parent style rule's selector list (identical to the behavior of `:is()`), or zero if no such selector list exists."

规范给出的反直觉例子：

```css
#a, b {
  & i { color: blue; }
}

.foo i { color: red; }
```

HTML：

```html
<b class="foo"><i>这段文字是蓝色，不是红色</i></b>
```

计算过程：

| 选择器 | 特异性 | 说明 |
| --- | --- | --- |
| `& i` | (1,0,1) | `&` 取 `#a` 的 (1,0,0)，即使实际匹配的是 `b` |
| `.foo i` | (0,1,1) | 类 + 类型 |

所以 `color: blue` 胜出。而如果**手动展开**成 `#a i, b i`，命中的会是 `b i`（0,0,2），反而输给 `.foo i`（0,1,1）——规范专门加了一句说明这个差异：

> "Notably, this is *different* than the result you'd get if the nesting were manually expanded out into non-nested rules..."

规范还解释了为什么这样设计：

> "This is required for performance reasons; if a selector has multiple possible specificities, depending on how precisely it was matched, it makes selector matching much more complicated and slower."

**推论与边界**：

- 父规则是单选择器（`.card { & i }`）时，`&` 的特异性就是 `.card` 的，展开模型成立，日常 90% 的场景感觉不到差异。
- 父规则是选择器列表且其中一条权重很高（`#app, .app`）时，**所有**嵌套分支都被抬到 ID 权重。这是「组件根节点用 ID + 列表」的隐蔽代价。
- `&` 本身**不额外增加**一个类/伪类的权重——它不是一个「新组件」，只是把父列表的最高权重搬进来；顶层 `&`（没有父规则）为 0，在 `@scope` 里则等同 `:where(:scope)`（见 6.2，MDN 提醒跨引擎有差异）。
- 顺序：同特异性时，嵌套规则被视为在父规则**之后**出现（规范 §3.4 的 Order Of Appearance 规则），所以嵌套块里的声明会覆盖父规则里的同权重声明。

**实践**：

```css
/* ✅ 父规则保持单选择器，嵌套特异性可预测 */
.card { & .title { } }

/* ⚠️ 父规则多选择器且含 ID：所有嵌套分支都带上 ID 权重 */
#app, .app { & .btn { } }          /* 实际权重 (1,1,0) */

/* ✅ 用 :where() 把父列表压平 */
:where(#app, .app) { & .btn { } }  /* (0,1,0) */
```

**追问：那为什么大家都说「嵌套和 Sass 一样」？** 因为 Sass 真的按文本展开生成选择器，而原生 CSS 选择了 `:is()` 式的「取最高」以保证匹配性能。这是两者最本质、也最容易被面试官追问的差异。

### 5.5 嵌套 vs Sass / Less

**结论**：原生嵌套只解决「少写重复前缀」和「结构就近」，**不是**预处理器替代品：没有变量（用自定义属性）、没有 mixin/函数、没有 `@extend`、没有控制流、不支持 `&__elem` 拼接。

| 能力 | Sass / Less | 原生 Nesting | 说明 |
| --- | --- | --- | --- |
| 变量 | `$x` / `@x`（编译期） | `--x` 自定义属性（运行时、可继承、可 JS 读写） | 语义不同，不能一一对应 |
| mixin / 函数 | 有 | 无 | 复用靠 `@layer` + 自定义属性 + 组合类 |
| `@extend` | 有 | 无 | 原生里用「共享类」或 `:is()` 列表 |
| 控制流 | `@if` / `@each` | 无 | 生成式样式交给构建脚本 |
| `&` 拼接 | `&__title` 合法 | **非法** | BEM 要么扁平类，要么 `& .card__title` |
| 嵌套 at-rule | 支持 | 支持 | 语义基本一致 |
| 输出 | 展开为扁平选择器 | 浏览器原生解析，保留嵌套 | 调试时 DevTools 显示嵌套结构 |
| 特异性 | 同文本展开 | 多选择器父规则时取最高（5.4） | **最容易被忽略的差异** |

**边界与代价**：

- Sass 的 `@extend` 会「搬移」选择器，产出难以预测；原生没有对应物，这其实是好事——逼你用组合而不是继承。
- 用原生嵌套替掉 Sass 变量时，注意自定义属性是**运行时继承**的：它能穿透 Shadow DOM、能被 JS 改、能参与过渡，但也意味着「作用域」从编译期变成了 DOM 树。
- 迁移时最大的坑不是语法，而是「原本 Sass 展开后特异性正确，换成原生后因为父列表含 ID 而整体抬高」。

**追问：那还需要 Sass 吗？** 需要，但角色变了：Sass 现在主要提供 mixin/函数/模块系统与旧浏览器兜底，嵌套本身交给原生；新项目如果只用嵌套，完全可以用原生 + 自定义属性 + `@layer`。

### 5.6 浏览器支持与构建工具

**结论**：CSS Nesting 自 2023-12 起 Baseline；Chrome 120 / Safari 17.2 / Firefox 117 起「完整」支持（Chrome 112~119、Safari 16.5~17.1 是部分支持，主要缺 relaxed nesting 与「声明与规则混排」），caniuse 2026-10 全球覆盖 94.74%（其中 1.35% 为部分支持）。

| 浏览器 | 部分支持起点 | 完整支持起点 | 备注 |
| --- | --- | --- | --- |
| Chrome / Edge | 112 | 120 | 112~119 不支持「嵌套规则后再写声明」等 |
| Safari | 16.5 | 17.2 | 早期对 relaxed nesting 与声明/规则混排的支持不完整（以 caniuse 注记为准） |
| Firefox | — | 117 | 直接进入完整支持 |

**工程建议**：

- 目标浏览器已在 Baseline 内时，**不要**在构建期把嵌套展开——原生解析保留嵌套结构，DevTools 可读性更好，也避免转译器改变特异性。
- 需要兼容旧内核时，PostCSS 的 `postcss-nesting`、Lightning CSS 都能转译；但不同工具对「多选择器父规则 + `&`」的特异性处理可能与规范有出入，转译后要回归验证。
- `@nest` 是早期草案的写法（`@nest .foo & { }`），已被规范移除，**不要**写进新代码；看到旧文章里的 `@nest` 直接忽略。
- 嵌套深度建议不超过 **2~3 层**：超过之后，选择器实际匹配范围、特异性来源、覆盖成本都会失控（见 7.4）。

---

## 6. `@scope`：作用域根、边界（donut）与邻近性

### 6.1 作用域根与边界

**结论**：`@scope (root) to (limit) { ... }` 把一组规则限制在「以 `root` 为根、以 `limit` 为下界」的子树里：**上界（root）包含，下界（limit）排除**——这就是常说的 **donut scope**（甜甜圈作用域）。

```css
/* 文章正文里的图片加圆角，但 figure 内部的图片不管（donut 的洞） */
@scope (.article-body) to (figure) {
  img { border-radius: 8px; }
}
```

边界语义可以用子选择器翻转：

| 写法 | 上界（root） | 下界（limit） |
| --- | --- | --- |
| `@scope (root) to (limit)` | 包含 | 排除 |
| `@scope (root) to (limit > *)` | 包含 | 包含 |
| `@scope (root > *) to (limit)` | 排除 | 排除 |
| `@scope (root > *) to (limit > *)` | 排除 | 包含 |

**内联写法**：把 `@scope` 写在 `<style>` 里且不带 prelude 时，作用域根自动是 `<style>` 的父元素——这是「无构建工具也能做组件局部样式」的关键：

```html
<aside class="callout">
  <style>
    @scope {
      p { margin: 0; color: #7c2d12; }
      :scope { border-inline-start: 4px solid #f97316; padding: 12px; }
    }
  </style>
  <p>这段样式只作用于这个 aside 内部。</p>
</aside>
```

**边界**：

- 作用域规则**不能逃出子树**：`:scope + p` 这类会选到根之外的选择器是无效的。
- `@scope` 不隔离**继承**：`color`、`font-family` 会照常从作用域外继承进来，也会从根传给内部；它不是 Shadow DOM 那种封装。
- root 与 limit 都可以是选择器列表，等于定义多个作用域；写复杂了会让「这段样式到底作用在哪」难以推理。

### 6.2 `:scope` 与作用域内的特异性

**结论**：在 `@scope` 块里，`:scope` 指向作用域根，并带来一个伪类权重（0-1-0）；而**裸选择器与 `&`** 都会被视为前置了 `:where(:scope)`，不增加特异性。

| 写法 | 特异性 | 说明 |
| --- | --- | --- |
| `img` | (0,0,1) | 等价 `:where(:scope) img` |
| `& img` | (0,0,1) | `&` 在 `@scope` 里等同 `:where(:scope)` |
| `:scope img` | (0,1,1) | `:scope` 自己贡献一个伪类 |
| `.foo` | (0,1,0) | 与普通规则相同 |

**边界**：MDN 明确提醒「`&` 在 `@scope` 块内的特异性处理因浏览器引擎和版本而异」——跨浏览器要求严格一致时，避免在 `@scope` 里用 `&` 参与优先级竞争，改用显式 `.class`。

**实践**：需要「根元素自身」的样式时写 `:scope`；需要「根的后代」时直接写裸选择器，让特异性保持最低，便于外部覆盖。

### 6.3 邻近性（proximity）与层叠顺序

**结论**：`@scope` 给层叠增加了一条新准则——**邻近性**：两条冲突声明来自不同作用域时，**离元素更近（向上到作用域根的跳数更少）的那条赢**；但它的优先级**低于**重要性、层、特异性，只高于源码顺序。

MDN 的原话：

> "`@scope` adds a new criterion to the CSS cascade: scoping proximity. This states that when two scopes have conflicting styles, the style that has the smallest number of hops up the DOM tree hierarchy to the scope root is applied."

> "Scoping proximity overrules source order but is itself overridden by other, higher-priority criteria such as importance, layers, and specificity."

层叠排序（简化，CSS Cascade 5/6）：

| 顺序 | 准则 | 说明 |
| --- | --- | --- |
| 1 | Origin & Importance | 用户代理/用户/作者、`!important` |
| 2 | Context | 嵌套上下文等 |
| 3 | Element-attached styles | `style` 属性 |
| 4 | Layers | `@layer` 顺序 |
| 5 | **Specificity** | 选择器权重 |
| 6 | **Scope proximity** | 离作用域根的跳数 |
| 7 | Order of appearance | 源码顺序 |

```css
@scope (.theme-a) { p { color: navy; } }
@scope (.theme-b) { p { color: maroon; } }
```

```html
<div class="theme-a">
  <div class="theme-b">
    <p>这行是 maroon：离 .theme-b 只有 1 跳，离 .theme-a 有 2 跳</p>
  </div>
</div>
```

即使 `.theme-a` 的规则写在后面，`p` 仍然取更近的 `.theme-b`——这就是「嵌套主题」比「后代选择器覆盖」更符合直觉的地方：**近者优先，而不是后写者优先**。

**边界与代价**：

- 邻近性只比较**不同作用域**的规则；同一作用域内仍按特异性 + 源码顺序。
- 特异性更高但更远的规则仍然会赢：`.theme-a body p`（0,1,2：一个类 + 两个类型）会压过更近的 `p`（0,0,1）。邻近性不是「万能覆盖」。
- 跳数计算对「元素不在任何作用域内」的情况不适用；没有 `@scope` 的规则不参与邻近性比较。
- 多个作用域根重叠（多个 `@scope` 块命中同一元素）时，按各自最近的根算跳数，仍可能出现「看起来更外层的规则赢」的直觉落差。

### 6.4 与 Shadow DOM / CSS Modules / 嵌套的对比

**结论**：`@scope` 解决的是「**选择器匹配范围 + 优先级就近**」，不是「封装」：它不隔离 DOM、不隔离继承、不做类名哈希，胜在原生、零构建、能适应动态 DOM。

| 维度 | `@scope` | Shadow DOM | CSS Modules | 原生 Nesting |
| --- | --- | --- | --- | --- |
| 隔离级别 | 选择器匹配边界（继承不隔离） | 完整 DOM/样式封装（`::part` 开口） | 构建期类名哈希 | 无隔离，只减少重复前缀 |
| 生效时机 | 运行时、原生 | 运行时、原生 | 构建期 | 运行时、原生 |
| 动态插入的 DOM | 自动纳入作用域 | 需 `attachShadow` | 需重新构建/运行 | 自动 |
| 优先级模型 | 特异性 + proximity | 独立树，外部不可选 | 单类哈希，权重稳定 | 特异性（`&` 取父列表最高） |
| 适用 | CMS 富文本、主题嵌套、无构建环境 | 组件库、强隔离 | SPA 组件样式 | 组件内部结构、减少前缀 |

**边界**：

- 需要「样式绝对不外泄、外部绝对改不动」时选 Shadow DOM；`@scope` 只是「匹配范围收窄」，外部仍可用更高特异性或 `!important` 覆盖。
- 需要「构建期确定、零运行时」时选 CSS Modules；`@scope` 是运行时解析，老浏览器不支持就是没有。
- `@scope` 与 Nesting 是互补关系：嵌套负责「结构就近」，`@scope` 负责「范围 + 就近优先级」，可以一起用。

**追问：`@scope` 能替代 BEM 吗？** 部分能——它省掉了「前缀命名」与「后代选择器污染」，但 BEM 还承担「语义命名 + 团队约定 + 构建期可检查」的职责；`@scope` 不解决命名冲突（同名类在不同作用域仍会互相影响，只是匹配范围小了）。

### 6.5 支持现状与降级

**结论**：`@scope` 自 **2026-03** 起 Baseline 新可用；Chrome 118 / Safari 17.4 / Firefox 146 起支持，caniuse 2026-10 全球覆盖 93.23%。它没有 polyfill，不支持时的降级只能是「构建期展开成后代选择器」或「不用」。

```css
/* 有 @scope 时：就近优先、donut 边界 */
@scope (.article-body) to (figure) {
  img { border-radius: 8px; }
}
```

```css
/* 降级：用后代选择器 + :not() 模拟边界（优先级模型不同，需重新核对） */
.article-body img:not(figure img) { border-radius: 8px; }
```

**边界**：

- 降级写法会丢掉 proximity，覆盖关系可能与原设计不同；不要把「关键布局」只写在 `@scope` 里。
- 可以运行时检测 `CSSScopeRule` 是否存在（`'CSSScopeRule' in window`），但检测不到「部分实现」；特性检测的粒度以 MDN 为准。
- 面向 2026 年的新项目可以放心用；面向政企/内网的项目仍需按目标浏览器矩阵评估。

---

## 7. 工程与性能：右到左匹配、`:has()` 失效集、特异性治理、DevTools

### 7.1 选择器从右往左匹配

**结论**：浏览器解析一条规则时，先拿**最右侧的复合选择器（主体）**去文档里找候选元素，再沿祖先/兄弟链**向左**逐段验证。所以右侧越具体，候选集越小；左侧是「过滤条件」，写得再长也不会让候选变少，只会让每个候选的验证变贵。

```mermaid
flowchart RL
    A["最右 compound：.title<br/>先用类名索引找候选"] --> B["向左验证 .card<br/>候选的祖先/自身是否匹配"]
    B --> C["再向左验证 .layout"]
    C --> D["全部满足 → 命中"]
```

**机制**：引擎通常按 id / class / tag 建索引，先取「最右段」里选择性最强的简单选择器做桶查找；`*`、属性子串、`:has()` 这类无法走索引的条件会退化为逐个验证。

**边界与代价**：

- 「选择器越长越慢」是过度简化：真实成本 ≈ 候选元素数 × 每候选的祖先验证步数；在几万个节点的页面上，深后代选择器 + 宽泛右端才会显现。
- 现代引擎的选择器匹配通常只占样式计算的一小部分；更大的开销是**样式重算范围**（DOM 变化后有多少元素需要重新计算）与布局/绘制。
- `:has()` 把「向右找」变成「以锚点为中心的双向搜索」，是这条规则的最大例外（见 7.2）。

**实践**：右端用类名或 `[data-*]` 收敛；避免 `.page .layout .content .card .title span` 这种五层链；能用 `>` 就不用空格，语义更准、失效面更小。

### 7.2 `:has()` 的失效集与「整页重算」风险

**结论**：`:has()` 的性能问题不主要在「匹配」，而在「**失效**」：DOM 的任何插入、删除、属性变化，都可能让一批以祖先为锚点的 `:has()` 规则需要重新求值；锚点的子树越大、参数越宽，需要重算的元素越多。

**机制**（引擎实现层面，非规范术语）：Blink 用 `InvalidationSet` 记录「某类变化需要让哪些元素或后代失效」，例如类名变化会让「依赖该类名的后代选择器」失效；`:has()` 则引入「**祖先/兄弟方向**的失效」——子节点变化要让「可能包含它的锚点」重新检查。实现上会尽量用「以参数最右段为中心的失效集」来缩小范围，但宽锚点（`body`、`:root`、`*`）会让失效集覆盖整棵树。

**边界**：

- 静态页面、低频交互几乎无感；高频 DOM 更新（虚拟列表滚动、实时表格、拖拽排序）+ 宽锚点才会掉帧。
- 「`:has()` 一定慢」是误判：约束良好的 `:has(> .item)` 成本很低；问题在「锚点子树大 + 参数不可索引」。
- 失效成本与「匹配成本」是两件事：一次 `:hover` 触发的样式重算，可能比规则本身匹配贵几个数量级。

**实践**：

| 做法 | 原因 |
| --- | --- |
| 锚点限定在小组件容器（`.card`、`.field`） | 失效集只覆盖该子树 |
| 参数用 `>`/`+` 收紧 | 减少「任意后代」的全子树遍历 |
| 避免 `body:has(...)`/`:root:has(...)`/`*:has(...)` | 任何变化都可能触发全文档检查 |
| 高频变化区域用 JS 切类名替代 | 把「隐式失效」变成「显式状态」 |
| 用 Performance 面板看 Recalculate Style | 确认瓶颈在样式而非脚本/布局 |

### 7.3 特异性管理：`:where()`、`@layer` 与命名约定

**结论**：现代 CSS 的优先级治理有三件工具——`:where()` 把权重归零、`@layer` 把「谁赢」从源码顺序里解耦、命名约定（BEM/命名空间）把权重稳定在单类；三者解决的是不同层面的问题，不能互相替代。

| 手段 | 效果 | 代价 |
| --- | --- | --- |
| `:where()` | 选择器权重归零，任何普通规则都能覆盖 | 完全依赖顺序/层，容易被后来的样式误伤 |
| `@layer` | 按层声明优先级，层内再按常规规则 | 需要提前规划层顺序；**未分层样式优先于所有分层样式** |
| BEM / 命名空间 | 权重稳定在 (0,1,0)，不随 DOM 深度增长 | 类名长、需要团队纪律 |
| 嵌套 | 不降低权重，多选择器父规则还可能抬高（5.4） | 深度失控、特异性来源难追踪 |
| `!important` | 强制获胜 | 只能被更高层/更高重要性覆盖，形成军备竞赛 |

```css
/* 层顺序：reset < base < components < utilities */
@layer reset, base, components, utilities;

@layer base {
  :where(h1, h2, h3) { margin-block: 0; }
}

@layer components {
  .card { padding: 1rem; }
  .card:has(> img) { display: grid; }
}
```

**边界**：`@layer` 的「未分层优先」是最容易踩的规则——业务里随手写的未分层规则会压过所有分层样式；迁移时先把存量样式放进 `@layer legacy`，再逐步下沉。

### 7.4 可维护性建议

**结论**：选择器的可维护性取决于三件事——**深度**、**特异性来源**、**耦合方式**；把这三件事压住，比记住更多伪类更有价值。

- **深度 ≤ 3**：`.block .element .modifier` 已是上限；再深说明组件边界没划清，应该拆组件或上 `@scope`。
- **不在选择器里写业务状态**：用 `[data-state="open"]`、`[aria-expanded="true"]` 这类稳定钩子，而不是 `.is-open-2024`。
- **BEM 与嵌套的配合**：原生不支持 `&__elem`，要么用扁平类（`.card__title`），要么写 `& .card__title`；不要为了「看起来像 BEM」而拼出非法语法。
- **`:has()` 只做增强**：核心布局与可访问性不依赖它；所有 `:has()` 规则都配 `@supports` 或基础样式。
- **JS 钩子与样式钩子分离**：`data-*` 给 JS，类名给样式；不要用 `.js-xxx` 当样式选择器，也不要用样式类名做 `querySelector` 的唯一依据。

### 7.5 DevTools 中查看选择器匹配

**结论**：Chrome/Edge 的 Styles 面板按「匹配到的规则 + 来源 + 特异性」列出所有生效声明，划掉的表示被覆盖；`:hov` 可以强制 `:hover`/`:focus`/`:active` 等状态，是调试交互伪类的最快方式。

| 工具/面板 | 用途 |
| --- | --- |
| Elements → Styles | 看匹配规则、被划掉的声明、`Inherited from`（继承来源） |
| 规则右上角的特异性提示 | Chrome 会显示类似 `(0,1,1)` 的权重，直接对比两条规则 |
| `:hov` 强制状态 | 强制 `:hover`/`:focus`/`:focus-visible`/`:active`，验证交互样式 |
| Computed | 看最终计算值与「哪条规则赢」 |
| Coverage | 找从未使用的 CSS（对选择器重构有用） |
| Performance → Recalculate Style | 定位样式重算热点，验证 `:has()` 是否拖慢 |
| Rendering → Paint flashing | 看重绘区域，辅助判断失效范围 |

**边界**：DevTools 显示的「展开后的嵌套选择器」是调试展示，不代表特异性按展开计算（5.4）；看到嵌套规则的权重时，以面板给出的数值为准，不要自己按文本展开手算。

---

## 8. 高频追问集

**Q1：`:has()` 能嵌套吗？为什么不能？**

期望答案：不能。Selectors 4 明确规定 `:has()` 不能出现在另一个 `:has()` 里，整条规则会失效。原因是嵌套会让相对选择器的锚点变成递归搜索，匹配复杂度与失效传播都不可控。替代写法是把关系合并进同一条相对选择器（`.card:has(.body > img)`）；串联多个 `:has()`（`.card:has(.body):has(img)`）只表示「两个条件分别成立」，不保证是同一个后代。

**Q2：`:has()` 的特异性怎么算？`.card:has(#promo)` 有什么坑？**

期望答案：`:has()` 的特异性被替换为参数里最具体的复杂选择器（与 `:is()` 同规则），所以 `.card:has(#promo)` 是 (1,1,0)，会意外压过 `.card.is-featured`（0,2,0）。坑在于「参数里出现 ID/高权重选择器会把整条规则抬到 ID 级」。解法是用 `:where()` 包参数：`.card:has(:where(#promo))` 回到 (0,1,0)。

**Q3：`:is()` 和 `:where()` 的区别？什么时候必须用 `:where()`？**

期望答案：两者都接受可原谅选择器列表（无效项被丢弃），区别只在特异性：`:is()` 取参数最高值，`:where()` 恒为 0。必须用 `:where()` 的场景是「你希望被覆盖」：CSS reset、组件默认样式、第三方/富文本作用域、主题基线。反过来，需要「紧凑地表达一组选择器且保留权重」时用 `:is()`。

**Q4：`:not()` 是可原谅列表吗？**

期望答案：不是。`:not()` 接受普通（非宽容）选择器列表，任何一项无效都会让整条规则失效；`:is()`/`:where()` 才是可原谅列表。想在 `:not()` 里获得宽容性，要写 `:not(:is(.foo, :bogus))`——外层严格、内层宽容。另外 `:not()` 的参数不能含伪元素，`:not(*)` 永远不匹配。

**Q5：嵌套规则的特异性是「展开后的选择器」吗？**

期望答案：不是，这是最常见的误解。规范规定 `&` 的特异性等于父规则选择器列表中最高的那个（等同 `:is()`），因此 `#a, b { & i }` 的 `& i` 是 (1,0,1)，而不是展开后 `b i` 的 (0,0,2)。规范明确说这与手动展开的结果不同，理由是性能：选择器不能因为实际匹配到哪一支而拥有不同权重。父规则只有单选择器时，展开模型才成立。

**Q6：`&` 是什么？为什么 `.card { :hover {} }` 不对？**

期望答案：`&` 是父规则选择器列表的占位符，规范脱糖为 `:is(父列表)`；嵌套默认用后代组合器连接。`.card { :hover {} }` 里 `:hover` 不以组合器开头、也不含 `&`，会被当成相对选择器，隐式加后代组合器，得到 `.card :hover`（后代里被悬停的元素），而不是 `.card:hover`。交互态必须写 `&:hover`。另外 `&__title` 这种拼接在原生 CSS 里非法。

**Q7：`@scope` 的 proximity 和 specificity 谁优先？**

期望答案：specificity 优先。层叠顺序是「重要性 → 层 → 特异性 → 作用域邻近性 → 源码顺序」，邻近性只压过源码顺序，不压过特异性、层和 `!important`。所以更近但权重低的规则，仍可能输给更远但权重高的规则。邻近性比较的是「元素向上到作用域根的跳数」，只在不同作用域之间比较。

**Q8：为什么 `:has()` 可能拖慢页面？怎么优化？**

期望答案：成本主要在 DOM 变化时的失效重算，而不是单次匹配。锚点子树越大、参数越宽，DOM 一变就要重新检查越多锚点；`body:has(...)`、`:root:has(...)`、`*:has(...)` 等于让任何变化都触发全文档级检查。优化：锚点限定到小组件容器；参数用 `>`/`+`；避免「先找后代再回溯祖先」的形态（`.a:has(.foo > *)`）；高频区域改用 JS 切类名；用 Performance 面板确认 Recalculate Style 的占比。

**Q9：`:focus-visible` 和 `:focus` 的区别？为什么不能直接 `outline: none`？**

期望答案：`:focus` 只要获得焦点就命中（鼠标点击也算），`:focus-visible` 由 UA 按「最近输入模态 + 控件类型」启发式判断是否该显示焦点指示：键盘 Tab 通常命中、鼠标点按钮通常不命中、文本输入框几乎总命中。直接 `outline: none` 会让键盘用户完全失去位置感知，违反 WCAG 2.4.7；正确做法是用 `:focus-visible` 给键盘用户画更醒目的环，同时保证鼠标用户不被干扰。

**Q10：`:user-invalid` 和 `:invalid` 的时机差异？**

期望答案：`:invalid` 是纯状态，页面加载时空的 `required` 字段立刻命中；`:user-invalid` 是「状态 + 交互」，用户输入/失焦/尝试提交之后才命中，且要求元素本身是 `:invalid`、`:out-of-range` 或「空白且 `:required`」。所以「一进页面满屏红」是用了 `:invalid`；想要「用户填错才提示」用 `:user-invalid`，或在表单上标记提交状态后用 `:has()` 控制整体错误提示。

---

## 9. 参考资料

MDN（结论与兼容性口径的主要来源）：

- `:has()`：<https://developer.mozilla.org/en-US/docs/Web/CSS/:has>（语义、特异性、嵌套与伪元素限制、失效性能建议、Baseline 2023-12）
- `:is()`：<https://developer.mozilla.org/en-US/docs/Web/CSS/:is>（可原谅列表、特异性取最高）
- `:where()`：<https://developer.mozilla.org/en-US/docs/Web/CSS/:where>（恒 0 特异性）
- `:not()`：<https://developer.mozilla.org/en-US/docs/Web/CSS/:not>（非宽容列表、多参数）
- `:nth-child()`：<https://developer.mozilla.org/en-US/docs/Web/CSS/:nth-child>（An+B 与 `of S`）
- `:user-invalid`：<https://developer.mozilla.org/en-US/docs/Web/CSS/:user-invalid>（交互时机）
- `:autofill`：<https://developer.mozilla.org/en-US/docs/Web/CSS/:autofill>（Limited availability、UA `!important`）
- `@scope`：<https://developer.mozilla.org/en-US/docs/Web/CSS/@scope>（根/边界、proximity、Baseline 2026-03）
- CSS Nesting 与特异性：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting/Nesting_and_specificity>（`&` 取父列表最高）
- `::part()`：<https://developer.mozilla.org/en-US/docs/Web/CSS/::part>（Shadow DOM 边界、Baseline 2020-07）
- `::details-content`：<https://developer.mozilla.org/en-US/docs/Web/CSS/::details-content>（Baseline 2025-09）

规范条款：

- Selectors Level 4：<https://drafts.csswg.org/selectors-4/>（§ Relational Selectors `:has()`、§ `:is()`/`:where()`、§ Negation `:not()`、§ Specificity）
- CSS Nesting Module Level 1：<https://drafts.csswg.org/css-nesting-1/>（§3 Nesting Style Rules、§4 Nesting Selector `&` 与特异性）
- CSS Scoping Level 1：<https://drafts.csswg.org/css-scoping-1/>（`@scope` 早期定义；现版本 MDN 指向 CSS Cascade 6）
- CSS Cascading and Inheritance Level 6：<https://drafts.csswg.org/css-cascade-6/>（层叠排序与作用域邻近性）
- CSS Pseudo-Elements Level 4：<https://drafts.csswg.org/css-pseudo-4/>（`::marker`、`::selection`、`::details-content`）

兼容性数据：

- caniuse · `:has()`：<https://caniuse.com/css-has>（2026-10 全球 96.09%）
- caniuse · CSS Nesting：<https://caniuse.com/css-nesting>（2026-10 全球 94.74%）
- caniuse · `@scope`：<https://caniuse.com/css-cascade-scope>（2026-10 全球 93.23%）

兄弟专题：[层叠、优先级、继承与 CSS 变量](cascade-specificity-and-custom-properties.md)、[CSS 架构、方法论与工程化](css-architecture-and-scaling.md)、[定位、包含块与层叠上下文](positioning-containing-block-and-stacking.md)、[颜色、字体与视觉效果](colors-typography-and-visuals.md)

---

## 附：一页速记

**基础**

1. 组合器不影响特异性；`+`/`~` 只向后看，没有「前兄弟组合器」；`||` 定义在 Selectors 4，但至今没有任何浏览器实现。
2. 属性选择器是零 JS 状态钩子：`~=` 词、`|=` 语言前缀、`^=`/`$=`/`*=` 字符串；`i`/`s` 控制大小写。
3. `An+B` 的 `n` 从 0 起、位置从 1 起；`of S` 先过滤再计数，是隐藏行斑马纹的标准解。
4. `:empty` 认空白文本、不认注释；`::before/::after` 在替换元素上不生成。

**`:has()`**

5. `E:has(rs)` 选中的是 `E`，参数是相对选择器；能表达父级与前兄弟，不能表达后兄弟。它只看 DOM 归属：绝对定位不移出子树，被 Portal/teleport 到子树外才看不到。
6. 四条硬限制：不能嵌套、伪元素不能做参数/锚点、特异性取参数最高、DOM 变化要重算。
7. 降级靠 `@supports selector(:has(*))` + 不依赖它的基础样式；旧浏览器整条丢弃。

**`:is()` / `:where()` / `:not()`**

8. `:is()`/`:where()` 是可原谅列表；`:not()`/`:has()` 不是，要宽容就写 `:not(:is(...))`。
9. 特异性是「替换」不是「相加」：`:is()`/`:not()`/`:has()` 取参数最高，`:where()` 恒 0。

**状态伪类**

10. `:focus-visible` 是 UA 启发式；不要裸写 `outline: none`，换成 `:focus-visible` 的可见环。
11. `:invalid` 加载即判定，`:user-invalid` 等用户交互；`:autofill` 非 Baseline，UA 用 `!important` 上色。
12. 顶层体系：`:modal`（`showModal()`）、`:popover-open`、`::backdrop`；`<details>` 用 `:open` + `::details-content`。`:target-within` 只在早期 Selectors 4 草案出现过、已被移除，无浏览器支持。

**Nesting**

13. `&` = 父列表占位符，脱糖为 `:is(父列表)`；交互态必须 `&:hover`，`.card { :hover }` 是后代。
14. 特异性：`&` 取父列表**最高**值，不是展开后的选择器；父规则多选择器且含 ID 时整体被抬高。
15. 原生嵌套没有变量/mixin/`@extend`/`&__elem`；深度 ≤ 2~3 层；`@nest` 已移除。

**`@scope`**

16. `@scope (root) to (limit)` 是 donut：上界含、下界除；`:scope` 加 (0,1,0)，裸选择器与 `&` 视为 `:where(:scope)`。
17. 层叠顺序：重要性 → 层 → 特异性 → **邻近性** → 源码顺序；近者优先只压过源码顺序，更远但特异性更高的规则仍会赢（`.theme-a body p` (0,1,2) 压过更近的 `p` (0,0,1)）。

**工程**

18. 匹配从右往左，右端要具体；`:has()` 的成本在失效重算，锚点越小越好。
19. 优先级治理：`:where()` 归零、`@layer` 分层（未分层优先）、BEM 稳定单类；嵌套不是降权重工具。

**一句话**

> 现代选择器的两条主线是「**特异性怎么算**」和「**失效范围多大**」：`:is()`/`&` 把多条选择器的权重折叠成「取最高」，`:where()` 把它归零，`:has()` 把匹配方向反转并放大失效面，`@scope` 用 proximity 把「就近」写进层叠——会用只是第一步，知道它们各自在哪失效，才是这道题的分水岭。
