# 层叠、优先级、继承与 CSS 变量

> 一句话概括：CSS 的「谁赢」远不是一句 `!important` 能概括的——它是一条由来源与重要性、封装上下文、内联样式、层叠层、特异性、出现顺序依次比较的**全序**；优先级只是第五道闸门，继承根本不是竞争者。理解这条全序，才能解释为什么 `@layer` 能让 `*` 打败 `#id`、为什么分层里的 `!important` 会「反杀」未分层的 `!important`，以及为什么自定义属性既能撑起主题系统，又会在动画里「跳变」。

预计阅读时间：大约 80 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：以 2026-11 为基线，规范依据 CSS Cascade 5（§6.1 全序、§6.4 层叠层、§7.3 默认值关键字）与 CSS Cascade 6（在同一全序上新增 Scope Proximity）、CSS Custom Properties 1、CSS Properties and Values API 1（`@property`）；兼容性以 MDN/caniuse 为准——`@layer` 自 2022-03 起 Chrome 99 / Firefox 97 / Safari 15.4 均已支持（MDN 标注 Baseline Widely available），`@property` 为 **Baseline 2024**（2024-07 起 newly available，Firefox 128 是最后补齐的引擎）。全文按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 2.1、3.1~3.3、5.1~5.2、8（Q1、Q2、Q6、Q9） | `(A,B,C)` 怎么数、哪些属性会继承、`var()` 与回退值 |
| 中级（1~3 年） | 1、2.2、3.4、4.1~4.3、5.3~5.5、7.3 | 层叠全序、`!important` 与层的反转、无效值、排查清单 |
| 高级（3 年+） | 1.5、2.3~2.5、4.3~4.6、5.5~5.6、6 | Shadow 上下文、Nesting 特异性、`@property` 动画、主题令牌分层 |
| 选型/架构 | 1.3、4.5~4.6、7、附 | 何时用层、为何别靠提权、`!important` 的替代方案 |

目录：

1. 层叠全序：一条六道闸门的判定流水线
2. 优先级：`(A,B,C)` 三元组与它的现代扩展
3. 继承：继承的是「计算值」，不是声明原文
4. `@layer`：用层取代「加选择器」的排序工具
5. CSS 自定义属性：变量、作用域与失效
6. `@property`：让变量有类型、有初始值、可动画
7. 工程实践：为什么「提高优先级」是坏味道
8. 高频追问集
9. 参考资料

---

## 1. 层叠全序：一条六道闸门的判定流水线

### 1.1 结论：先比「来源」，再比「写法」

**结论**：当同一个元素的同一个属性出现多条声明时，CSS 不是先看选择器谁更「具体」，而是按固定顺序逐道比较：

> The cascade sorts declarations according to the following criteria, in descending order of precedence: **Origin and Importance**, **Context**, **Element-Attached Styles**, **Layers**, **Specificity**, **Order of Appearance**.
>
> —— CSS Cascade 5 §6.1 Cascade Sorting Order

「前一道分出胜负，后面几道就不再参与」。所以「特异性高」只在**同来源、同上下文、同层**的规则之间才有意义。

来源与重要性的完整全序（规范原文，从高到低）：

| 从低到高 | 类别 | 典型来源 | 备注 |
| --- | --- | --- | --- |
| 1 | 用户代理 normal | 浏览器默认样式（`div { display: block }`） | 最弱，任何作者样式都能覆盖 |
| 2 | 用户 normal | 用户自定义样式表 | 少见，但存在（阅读模式、无障碍工具） |
| 3 | 作者 normal | 我们写的普通样式 | 日常绝大多数声明 |
| 4 | **动画声明**（animation） | `@keyframes` 运行期间产生的「虚拟规则」 | 压过所有 normal，但输给所有 `!important` |
| 5 | 作者 `!important` | 业务代码显式提权 | `!important` 让来源顺序开始反转 |
| 6 | 用户 `!important` | 用户样式表提权 | 无障碍可强制覆盖站点 |
| 7 | 用户代理 `!important` | 浏览器内置的强制样式 | 例如 `[hidden]`、强制配色模式 |
| 8 | **过渡声明**（transition） | 过渡进行中产生的「虚拟规则」 | **永远最高**，连 `!important` 也压得住 |

规范原文的顺序（降序）是：`Transition declarations` → `Important user agent` → `Important user` → `Important author` → `Animation declarations` → `Normal author` → `Normal user` → `Normal user agent`。两处最容易记错，也是面试最爱挖的：

- **transition 在最前，不在动画旁边**：过渡代表「此刻正在从 A 插值到 B」的运行时状态，若允许 `!important` 中途打断，任何过渡都会瞬间跳变。
- **动画夹在 `!important` 与 normal 之间**：动画是作者级效果，必须能覆盖普通样式；但它不是「显式声明」，所以不能覆盖 `!important`。CSS Animations 规范同时规定，keyframes 里的 `!important` 是**无效并被忽略**的（"properties qualified with `!important` are invalid and ignored"）——所以不存在「important 动画」这一档。

**为什么 `!important` 要反转来源顺序？** 规范 §6.3 的原话是 "increases its weight in the cascade and inverts the order of precedence"。正常情况作者 > 用户 > UA；一旦加 `!important`，就变成 UA > 用户 > 作者。这是一套权力平衡：站点默认能决定外观，但用户（无障碍需求）和浏览器（强制安全/可用性）保留最终否决权。

### 1.2 机制：完整判定流程

```mermaid
flowchart TD
    S["同一元素、同一属性：收集所有声明"] --> O["① 来源与重要性<br/>transition → UA!imp → user!imp → author!imp → animation → author → user → UA"]
    O -->|"最高组仍有多条"| C["② 封装上下文<br/>normal：外层上下文胜<br/>important：内层（Shadow）胜"]
    C --> E["③ 元素内联样式<br/>同重要性下，style 属性 → 样式规则"]
    E --> L["④ 层叠层<br/>normal：未分层 → 后层 → 先层<br/>important：先层 → 后层 → 未分层"]
    L --> SP["⑤ 特异性<br/>逐位比较 (A, B, C)"]
    SP --> ORD["⑥ 出现顺序<br/>文档中靠后者胜"]
    ORD --> W["胜出的声明 → 指定值（specified value）"]
```

这张图对应规范里的六个比较项（Cascade 6 在 ⑤ 和 ⑥ 之间还插了一项 Scope Proximity，见 1.5）。注意 ① 里的「动画」和「过渡」不是普通来源，而是规范定义的 **Animation Origin / Transition Origin**，它们生成的声明也参与同一条流水线。

### 1.3 同来源之内的五道闸门

跨过 ①（来源与重要性）之后，同来源内部继续比：

| 闸门 | 比较对象 | 规则 | 常见误解 |
| --- | --- | --- | --- |
| ② Context | 普通 DOM 树 vs Shadow 树 | normal：**外层**胜；important：**内层**胜 | 以为 Shadow DOM 的 `:host` 天然优先，其实普通声明会被页面样式压过 |
| ③ Element-Attached | 内联 `style=""` vs 样式规则 | 同重要性下 **内联胜**，与选择器特异性无关 | 以为 `#id` 能压过内联；不能 |
| ④ Layers | 分层规则 vs 未分层规则、层与层 | normal：后者胜、未分层最高；important：**完全反转** | 以为「后写的层永远赢」；`!important` 下先写的层赢 |
| ⑤ Specificity | 选择器 `(A,B,C)` | 高者胜 | 以为 `!important` 会加特异性；它改的是 ① |
| ⑥ Order | 文档顺序 | 后者胜 | 忽略 `@import` 会被「就地展开」参与排序 |

规范对 ③ 的原文很关键：

> Separately for normal and important declarations, declarations that are attached directly to an element (such as the contents of a `style` attribute) rather than indirectly mapped by means of a style rule selector take precedence over declarations **the same importance** that are mapped via style rule.

「separately for normal and important」意味着：普通内联压过普通规则，`!important` 内联也压过 `!important` 规则——包括分层里的 `!important`。因为 ③ 在 ④ 之前比较，层根本轮不到参与。所以内联 `!important` 是作者样式里最难覆盖的一档，只有用户/UA 的 `!important` 或正在运行的过渡能压过它。

### 1.4 「谁赢」判定表

把常见组合列成表，面试时可以直接背结论、现场推过程：

| # | 声明 A | 声明 B | 胜者 | 由哪道闸门决定 |
| --- | --- | --- | --- | --- |
| 1 | `.btn { color: red !important }` | `#submit { color: blue }` | A | ① 重要性先于特异性 |
| 2 | `@layer base { #nav a { color: blue !important } }` | `a { color: red !important }`（未分层） | A | ④ important 时「分层 > 未分层」 |
| 3 | `@layer base { #nav a { color: blue } }` | `a { color: red }`（未分层） | B | ④ normal 时「未分层 > 分层」 |
| 4 | `@layer a, b;` 中 `a` 层的 `#x` | `b` 层的 `.y` | B | ④ normal 后声明的层胜，**不再比特异性** |
| 5 | `<p style="color:red">` | `#id p { color: blue }` | 内联 | ③ 元素内联样式 |
| 6 | `<p style="color:red !important">` | `@layer x { #id p { color: blue !important } }` | 内联 | ③ 对 important 单独比较，先于 ④ |
| 7 | `@keyframes` 中 `color: red` | `p { color: blue !important }` | B | ① important author > animation |
| 8 | 正在运行的 `transition` | `* { color: red !important }` | transition | ① transition 永远最高 |
| 9 | `.a { color: red }` | 父元素继承下来的 `color: blue` | `.a` | 继承不参与层叠：没有声明时才兜底 |
| 10 | `:where(#x) { color: red }` | `p { color: blue }` | `p` | ⑤ `:where()` 特异性为 0 |

第 2、3 行是 `@layer` 最反直觉的地方，第 4 章展开；第 6 行说明「内联 `!important` 无敌手」；第 9 行是「继承不是一条 0 特异性的声明」——这点在第 3 章还会强调。

### 1.5 边界与代价

- **HTML 呈现属性按 author origin 处理**：`<img width="100">`、`<table bgcolor>` 这类呈现属性会被翻译成 **author origin** 的规则，**特异性为 0，并排在作者样式表最前**（CSS Cascade 5 §6.5 允许宿主语言选择映射方式，HTML 采用这一种）。因此任何普通作者规则都能覆盖它；用户 normal 样式反而压不过它（作者 normal > 用户 normal），只有用户 `!important` 才能覆盖。
- **`@scope` 的邻近性排在特异性之后**：CSS Cascade 6 在 ⑤ 特异性之后、⑥ 顺序之前加入 **Scope Proximity**（作用域根到匹配元素的距离，跳数少者胜）；没有 scope 的规则视为无限远。所以它只压得过**源码顺序**：特异性相同时，离作用域根更近的规则胜；它压不过更高的特异性、`@layer` 与 `!important`。不能靠 `@scope` 稳定压过高权重规则——提权仍要靠 `:where()` 降外部权重或调整层序（详见 [现代选择器、Nesting 与 @scope](modern-selectors-and-nesting.md)）。
- **动画不逐条声明层叠**：同名 `@keyframes` 是整组取用，后定义者覆盖先定义者；单个 keyframe 里的属性不各自参与层叠。
- **过渡只在运行期间称王**：过渡结束后虚拟声明消失，`!important` 的值重新生效。所以「transition 压过 `!important`」是**瞬时**事实，不是永久覆盖。
- **内联样式在「出现顺序」里也被放在最后**：规范规定 style 属性里的声明「all placed after any style sheets」。不过它通常早在 ③ 就赢了，轮不到 ⑥。

**实践/追问**：面试被问「`!important` 和 ID 谁优先级高」，正确答法是「这是两个维度：`!important` 改的是来源与重要性，在 ① 就被比较；特异性是 ⑤。所以 `!important` 的类选择器能压过普通 ID 选择器，不是因为它更『具体』，而是因为它根本没走到比特异性那一步。」

---

## 2. 优先级：`(A,B,C)` 三元组与它的现代扩展

### 2.1 结论：三段计数，逐位比较，不进位

**结论**：特异性（specificity）是一个三元组 `(A, B, C)`：

| 段 | 计入什么 | 例子 |
| --- | --- | --- |
| A | ID 选择器 | `#nav` → (1,0,0) |
| B | 类、属性选择器、伪类 | `.item`、`[type="text"]`、`:hover` → (0,1,0) |
| C | 类型选择器、伪元素 | `div`、`::before` → (0,0,1) |

比较时**从 A 到 C 逐位比，大者胜，同位相等才看下一位**；不是十进制，也不进位——`(0,1,0)` 永远大于 `(0,0,11)`，一个类比任意多个类型选择器都强。

```css
/* (0,0,1) */
p { color: gray; }

/* (0,1,0)：胜出，与源码顺序无关 */
.note { color: blue; }

/* (1,0,0)：再胜出 */
#main p { color: red; }
```

四条高频修正：

1. **通配符与组合符不计分**：`*`、`>`、`+`、`~`、后代空格都是 (0,0,0)。`* > *` 仍是 0。
2. **继承不参与**：继承值不是「特异性为 0 的声明」，而是「没有任何声明胜出时的兜底」。所以 `* { color: red }`（0,0,0）也能覆盖从父级继承来的 `color`——因为对子元素而言，继承值压根没进入层叠比较。
3. **内联 `style` 不在这三元组里**：它是 1.3 的「元素内联样式」一档，独立于特异性。把它写成 `(1,0,0,0)` 只是方便记忆的民间说法，规范并不这样定义。
4. **`!important` 不改变特异性**：`.a { color: red !important }` 的特异性仍是 (0,1,0)，它赢 `#id { color: blue }` 靠的是 ① 的重要性，不是 ⑤。

### 2.2 机制：函数式伪类的「代入」规则

Selectors 4 §17 对几个「求值上下文」伪类做了特殊规定：

> The specificity of an `:is()`, `:not()`, or `:has()` pseudo-class is replaced by the specificity of **the most specific complex selector in its selector list argument**. ... The specificity of an `:nth-child()` or `:nth-last-child()` selector is the specificity of the pseudo-class itself (counting as one pseudo-class selector) plus the specificity of the most specific complex selector in its selector list argument (if any). The specificity of a `:where()` pseudo-class is replaced by zero.

| 写法 | 特异性 | 说明 |
| --- | --- | --- |
| `:is(em, #foo)` | (1,0,0) | 取参数中最高的 `#foo`，与当前匹配到哪个无关 |
| `:not(em, strong#foo)` | (1,0,1) | 参数最高是 `strong#foo`；`:not()` 本身不额外计分 |
| `.qux:where(em, #foo#bar#baz)` | (0,1,0) | `:where()` 内部全部清零，只剩 `.qux` |
| `:nth-child(even of li, .item)` | (0,2,0) | 伪类自身 (0,1,0) + 参数最高 `.item` (0,1,0) |
| `:nth-child(2n)` | (0,1,0) | 没有 `of S` 时只算一个伪类 |

规范给的例子很值得记：`:nth-child(even of li, .item)` 在 `<li>`、`<ul class="item">`、`<li class="item" id="foo">` 上都是 (0,2,0)——**取列表最大值，而不是「当前匹配到的那个」**。`id="foo"` 不参与，因为 `S` 里没有 `#foo`。

`of S` 是 `:nth-child` 从「按位置数」升级为「按过滤后的位置数」的关键：`li:nth-child(2 of .featured)` 表示「在所有 `.featured` 的 `li` 里数第 2 个」，而 `S` 同时把特异性抬到了 `.item` 这一档。

**实践**：`:where()` 是唯一能「写选择器但不增加权重」的工具，适合 reset 和「默认可被覆盖」的组件样式：

```css
/* 权重 0：任何作者规则都能覆盖它 */
:where(ul, ol) {
  margin: 0;
  padding: 0;
  list-style: none;
}
```

`:is()` 则相反，适合「我想用简短写法但保留原本该有的权重」：

```css
/* 权重取 :is() 参数最高者，而不是被压缩成一个类 */
:is(.card, .panel) > :is(h2, h3) { margin-block-start: 0; }
```

### 2.3 Shadow DOM：`:host` 系列与上下文反转

`:host` 相关选择器只在 Shadow 树内部有意义：

| 选择器 | 特异性 | 语义 |
| --- | --- | --- |
| `:host` | (0,1,0) | 匹配当前 Shadow 树的宿主元素 |
| `:host(.compact)` | 伪类 + 参数 = (0,2,0) | 宿主同时匹配 `.compact` 才生效 |
| `:host-context(h1)` | 伪类 + 参数 = (0,1,1) | 宿主的某个祖先匹配 `h1` 时生效 |
| `::slotted(span)` | 伪元素 + 参数 | 选中被 slot 进来的元素 |

MDN 对 `:host()` 的说明：`:host()` 只接受**单个复合选择器**，且「the specificity of `:host()` is both the specificity of the pseudo-class **and** the specificity of its argument」——这与 `:is()` 只取参数不同，是它容易算错的原因。

更重要的是 1.3 的 ②：**上下文先于内联和层比较**。所以页面样式和组件内部 `:host` 的对抗结果是固定的：

```css
/* 页面（外层上下文） */
my-card { color: red; }

/* 组件 Shadow 内（内层上下文） */
:host { color: blue; }
```

普通声明下，`my-card` 的红色胜出——**哪怕 `:host` 特异性更高、写在更后面**，因为「外层上下文胜」在 ② 就定了。若组件要强制自己说了算，只能把 `:host` 声明加上 `!important`（important 时内层胜），或者让页面用 CSS 变量作为主题 API 而不是直接改 `color`。这是 Web Components 样式隔离「默认松、强制紧」的设计：普通样式容易让页面定制，`!important` 则把控制权交给组件。

### 2.4 Nesting：`&` 等于 `:is(父选择器列表)`

这是近两年最容易答错的一题。常见说法是「嵌套规则不会自动加父级特异性」——**这个说法不符合现行规范**。CSS Nesting 1 原文：

> The specificity of the nesting selector is equal to the **largest specificity among the complex selectors in the parent style rule's selector list** (identical to the behavior of `:is()`), or zero if no such selector list exists.

也就是说 `&` 不是「免费的占位符」，它的权重等于父规则选择器列表里最高的那个，效果等价于 `:is(父选择器列表)`。相对选择器（省略 `&` 的隐式嵌套）同样计入：

> Nested rules with relative selectors include the specificity of their implied nesting selector. For example, `.foo { > .bar {...} }` and `.foo { & > .bar {...} }` have the same specificity for their inner rule.

| 写法 | 等价于 | 特异性 |
| --- | --- | --- |
| `.card { & .title { } }` | `.card .title` | (0,2,0) |
| `.card { .title { } }` | `.card .title`（隐式 `& `） | (0,2,0) |
| `.card { :where(&) .title { } }` | `:where(.card) .title` | (0,1,0) |
| `#a, b { & c { } }` | `:is(#a, b) c` | (1,0,1) |

规范给的反直觉例子值得完整抄一遍：

```css
#a, b {
  & c { color: blue; }
}
.foo c { color: red; }
```

```html
<b class="foo"><c>这段文字是蓝色</c></b>
```

`&` 取 `#a` 与 `b` 中更高的 (1,0,0)，整个 `& c` 是 (1,0,1)，大于 `.foo c` 的 (0,1,1)，所以是蓝色。**如果按「手工展开成 `b c`」去算，会得到 (0,0,2)，结论就反了**——这正是规范特意指出的差异：嵌套不是字符串拼接，而是 `:is()` 语义。

还有两个配套规则：

- **嵌套规则在「出现顺序」上排在父规则之后**：`article { color: blue; & { color: red } }` 两条声明特异性同为 (0,0,1)，嵌套规则后出现，红色胜。
- **`:where(&)` 可以把父级权重清零**，这是嵌套场景里最实用的「降权开关」，用来写「组件默认样式」而不污染特异性。

**边界**：`&Bar` 在 CSS 里非法（`Bar` 是类型选择器，必须写在复合选择器最前，如 `Bar&`）；这也是 CSS Nesting 与 Sass 字符串拼接语义的分水岭。Sass 里 `&Bar` 能拼成 `.fooBar`，CSS 里不行。

### 2.5 边界与调试

- **特异性没有「进位」也没有「256 上限」**：规范只提醒实现可能对 A/B/C 的存储大小有限制（"implementations may have limitations on the size of A, B, or C"），但语义上不存在 base-10 或 base-256 的进位。`(0,0,300)` 仍小于 `(0,1,0)`。
- **整条规则共享一个特异性**：`p, #id { color: red }` 里两条分支各自按自己的选择器算，但同一条分支内的所有声明共享该特异性；不能给某一条声明单独「加权」。
- **调试方法**：DevTools 的 Styles 面板把输掉的声明划掉，并标注它被哪条规则/哪一层覆盖；Computed 面板给出最终值与胜出来源。排查顺序就按 1.2 的六道闸门走：先看是否 `!important`/来源，再看是否内联，再看 `@layer`，最后才算特异性。
- **别用「加 ID」解决覆盖问题**：它会让后续覆盖必须加更多 ID 或 `!important`，形成军备竞赛（第 7 章展开）。

**追问**：`:is()` 的参数里如果包含一个当前不匹配的高特异性选择器，会怎样？——特异性仍取列表最大值，与匹配结果无关（规范例子 `:is(em, #foo)` 在纯 `<em>` 上也是 (1,0,0)）。这正是 `:is()` 与「按实际匹配算」的直觉不同的地方。

---

## 3. 继承：继承的是「计算值」，不是声明原文

### 3.1 结论：哪些属性会继承

**结论**：继承是「没有声明胜出时」的兜底机制：可继承属性取父元素的**计算值**，不可继承属性取自己的初始值。它不参与层叠比较，也不会因为「父级选择器更强」而获胜。

| 类别 | 可继承（典型） | 不可继承（典型） |
| --- | --- | --- |
| 字体/文本 | `color`、`font-*`、`line-height`、`letter-spacing`、`word-spacing`、`text-align`、`text-indent`、`text-transform`、`white-space`、`hyphens`、`tab-size` | `text-decoration`（不继承，但装饰会向下传播绘制）、`vertical-align`、`text-overflow` |
| 列表 | `list-style-type`、`list-style-position`、`list-style-image` | — |
| 可见性/交互 | `visibility`、`cursor`、`pointer-events` | `display`、`position`、`z-index`、`opacity` |
| 表格 | `border-collapse`、`border-spacing`、`caption-side`、`empty-cells` | `border`、`padding`、`background` |
| 书写方向 | `direction`、`writing-mode` | `width`、`height`、`margin`、`overflow` |
| 布局/效果 | — | `flex-*`、`grid-*`、`gap`、`transform`、`box-shadow` |

两个常被忽略的细节：

- **`visibility: hidden` 会被继承，但子元素可以 `visibility: visible` 重新显示**——这是「隐藏但仍占位、且可局部恢复」的实现基础；`display: none` 则整棵子树不生成盒子，子元素无法自救。
- **`text-decoration` 不继承，但装饰线会传播**：父元素的下划线会画到后代文本上，看起来像继承，实际是「decorating box」的绘制传播。所以给子元素 `text-decoration: none` 并不能去掉父级下划线（除非父级不是装饰源或改用其他结构）。

### 3.2 机制：在 computed value 阶段解析

**结论**：继承发生在**计算值（computed value）**阶段，子元素拿到的是父元素已经解析过的值，而不是父元素的声明文本。这直接决定了 `em` 的行为。

规范 §7.2 的表述是：继承把属性值从父元素传播到子元素，"The inherited value of a property on an element is the computed value of the property on its parent element."

```css
.parent { font-size: 20px; }
.child  { font-size: 1.5em; }   /* 1.5 × 20px = 30px，计算后成为子元素的 computed value */
.grand  { font-size: 1.5em; }   /* 1.5 × 30px = 45px：font-size 的 em 相对父级的计算值 */
```

三条推论：

1. **`font-size` 的 `em` 相对父元素**：因为 `font-size` 自身还没有新值，`em` 只能取父元素的 computed `font-size`。嵌套列表每层 `1.2em` 会指数级放大，这是「深层列表字越来越小/越大」的根因；改用 `rem` 可解。
2. **其他属性的 `em` 相对自身 `font-size`**：`padding: 1em` 用的是当前元素（已计算好的）`font-size`。所以「先算 `font-size`，再用它算别的」是 CSS 值处理的实际顺序。
3. **`line-height` 的无单位数与长度值行为不同**：`line-height: 1.5` 继承的是**系数**，每个后代用自己的 `font-size` 重新计算；`line-height: 1.5em` 在父级就算成一个固定长度（如 30px），后代继承的是这个长度，不再随字号变化。这是排版事故的高频来源。

### 3.3 五个关键字与 `all`

| 关键字 | 语义 | 可继承属性上的效果 | 不可继承属性上的效果 |
| --- | --- | --- | --- |
| `inherit` | 取父元素的**计算值** | 继承 | **强制继承**（即使本来不继承） |
| `initial` | 取属性的**初始值** | 初始值 | 初始值 |
| `unset` | 可继承则 `inherit`，否则 `initial` | 等同 `inherit` | 等同 `initial` |
| `revert` | 回滚到**上一个来源**的层叠结果 | 按上一来源重新计算 | 按上一来源重新计算 |
| `revert-layer` | 回滚到**当前来源内的上一层** | 按上一层重新计算 | 按上一层重新计算 |

四个容易踩的点：

- **`initial` 不是「浏览器默认样式」**：`display: initial` 得到的是 `inline`（`display` 的初始值），不是 `block`。想要「恢复 UA 默认」，应该用 `revert`。
- **`inherit` 对不可继承属性是合法的**：`border: inherit` 会让子元素复制父元素的边框计算值；`background: inherit` 同理。表单控件重置里的 `font: inherit; color: inherit` 就是标准手法。
- **`revert` 按来源回滚**：作者样式里的 `revert` 会回到用户/UA 的结果；UA 样式里的 `revert` 等同 `unset`。
- **`revert-layer` 按层回滚**：它把「当前层」的规则当作不存在，回到更早的层；如果同来源里没有更低优先级的声明，再回滚到上一个来源。

```css
/* 场景 A：未分层规则里的 revert-layer —— 未分层是隐式最后一层，回滚到 theme */
@layer base  { .btn { color: blue; } }
@layer theme { .btn { color: green; } }
.btn { color: revert-layer; }        /* 结果：green */
```

```css
/* 场景 B：theme 层内部的 revert-layer —— 忽略 theme 层，落到 base */
@layer base  { .btn { color: blue; } }
@layer theme {
  .btn { color: green; }
  .btn { color: revert-layer; }      /* 结果：blue */
}
```

### 3.4 `all`：一次性重置，但有三样东西动不了

`all` 是一个特殊简写，只接受 CSS-wide 关键字：

```css
.widget { all: unset; }   /* 阻断继承 + 重置所有属性 */
```

规范原文：`all` "resets all CSS properties except `direction` and `unicode-bidi`"，并且 "It does not reset custom properties"。所以：

- `all: unset` 适合做「第三方挂件隔离」：一次性清掉页面的字体、颜色、行高、边距继承；
- 但它**不会重置 `--brand` 这类自定义属性**，主题变量仍会漏进来；需要隔离变量时得显式覆盖；
- 它也会把 UA 的 `display: block` 等默认值一起冲掉（`div` 会变成 `inline`），所以通常还要补 `display: block` 等基础样式。

### 3.5 边界与代价

- **继承无法「选择性地」发生**：可继承属性会一路传到没有声明的后代；深层嵌套组件容易被外层 `color`、`font-family`、`line-height` 污染。组件库常在挂件根节点用 `all: initial`（或 `all: revert`）做隔离，再在内部重新声明所需样式。
- **继承值不能被「更低特异性」地覆盖，因为它根本不是声明**：`* { color: red }` 会赢过继承值，但 `:where(*)` 一样会赢——特异性只影响它和别的声明比，和继承无关。
- **自定义属性默认也继承**（未注册时），这既是主题系统的地基，也是「变量泄漏」的来源；`@property` 的 `inherits: false` 可以关掉（见第 6 章）。

**实践/追问**：面试问「`em` 和 `rem` 的区别」，标准答法是「`rem` 相对根元素 `font-size`，`em` 相对当前元素 `font-size`；而 `font-size` 自身的 `em` 相对父元素——因为继承在 computed value 阶段完成」。再补一句 `line-height` 无单位数的差异，基本就是满分答案。

---

## 4. `@layer`：用层取代「加选择器」的排序工具

### 4.1 结论：先声明的层优先级低

**结论**：层叠层（cascade layer）是**来源内部的一级排序维度**，位置在「元素内联样式」之后、「特异性」之前。普通声明下：

- 层的顺序由**第一次出现**决定，先声明者优先级低，后声明者高；
- **未分层的普通声明**位于一个「隐式最后一层」，高于所有分层普通声明；
- 层内再按特异性、出现顺序比较。

```css
/* 先声明顺序：reset 最低，utilities 最高（normal 时） */
@layer reset, base, components, utilities;

@layer base {
  a { color: navy; }          /* (0,0,1)，但在 base 层 */
}

@layer utilities {
  .text-red { color: red; }   /* (0,1,0)，且在更后的层 */
}
```

规范原文：

> For the purpose of this step, any declaration not assigned to an explicit layer is added to an implicit final layer. ... When comparing declarations that belong to different layers, then for normal rules the declaration whose cascade layer is latest in the layer order wins, and for important rules the declaration whose cascade layer is earliest wins.

第一句解释了「未分层最高」：未分层不是「没有层」，而是被塞进了最后一层。第二句是 `!important` 反转的全部依据。

### 4.2 机制：`!important` 让层序反转

| 比较 | normal | `!important` |
| --- | --- | --- |
| 分层 vs 未分层 | **未分层胜** | **分层胜** |
| 层与层之间 | 后声明的层胜 | **先声明的层胜** |
| 同层内部 | 特异性 → 出现顺序 | 特异性 → 出现顺序（不反转） |

规范对此有一句极重要的注：

> Note: This follows the same logic used for precedence of normal and important origins, thus the `!important` flag maintains the same "override" purpose in both settings.

翻译：`!important` 的本意是「覆盖」，所以在层里也要保持「覆盖」的方向。正常时后写的层覆盖先写的层；一旦加了 `!important`，就变成先写的层覆盖后写的层——**最弱的层反而拥有了最强的 `!important`**。

```css
@layer base, theme;

@layer base {
  #nav a { color: blue !important; }   /* 更早的层 + important */
}

/* 未分层，且选择器更“强” */
a { color: red !important; }
```

结果：**蓝色**。虽然 `a` 未分层、`#nav a` 在层里，但 important 时「分层 > 未分层」且「先层 > 后层」，蓝色在 ④ 就赢了，根本轮不到特异性。

同一组声明去掉 `!important`，结论立刻反过来：

```css
@layer base { #nav a { color: blue; } }
a { color: red; }        /* 未分层 normal 胜 → 红色 */
```

**怎么记**：把「层」想成「来源的微观版本」。正常时「越靠近作者、越晚写」越强；`!important` 是「反转开关」，把整条顺序倒过来。所以：

- 普通样式：`先层 < 后层 < 未分层`
- 重要样式：`未分层 < 后层 < 先层`

### 4.3 嵌套层、匿名层与声明方式

```css
/* 方式一：语句声明顺序（推荐，先定序再填内容） */
@layer reset, base, components, utilities;

/* 方式二：块声明，首次出现即定序 */
@layer base {
  @layer typography, forms;   /* base 的子层，顺序在 base 内部 */
  @layer typography { h1 { font-size: 2rem; } }
  p { margin-block: 1em; }    /* 直接写在 base 里 → base 的隐式子层，晚于 typography/forms */
}

/* 方式三：点号命名嵌套层 */
@layer framework.base { button { appearance: none; } }
```

规则细节：

- **子层排序在父层内部**：`base.typography` 与 `base.forms` 只在 `base` 内部比较；整个 `base` 相对 `theme` 的位置由顶层顺序决定。
- **父层里「没有进一步嵌套」的规则进入隐式子层，排在所有显式子层之后**（普通声明下更强）。规范原文："style rules without further nesting are similarly added to an implicit sub-layer after the explicitly nested layers"。
- **匿名层**：`@layer { ... }` 每次创建一个新的匿名层，按出现顺序排序，但无法被后续引用；适合「一次性隔离一段第三方样式」。
- **条件层**：`@media` 里的 `@layer` 只有在条件为真时才贡献层顺序；全局条件（`@media`、`@supports`）可以按条件决定顺序，元素相关的条件则必须预留位置。

### 4.4 与 `@import` 配合：把第三方整包降级

`@import` 支持 `layer()`，把整张外部样式表塞进指定层：

```css
@layer vendor, app;

@import url("bootstrap.css") layer(vendor);
@import url("datepicker.css") layer(vendor.datepicker);

@layer app {
  .btn { background: #2563eb; }
}
```

几个顺序约束：

- `@import` 必须出现在所有规则之前（`@charset` 与 `@layer` 语句除外）；`@import` 与 `@namespace` 之间不能插入其他规则。
- `@import url(...) layer;`（不带名字）会创建匿名层。
- 一旦第三方样式进了 `vendor` 层，你的 `app` 层普通声明就能稳定压过它，**不需要提高特异性、也不需要 `!important`**——这是层最大的工程价值。
- 反例：先 `@import "vendor.css"`（未分层），再想用层压它——不可能，因为未分层的普通样式高于所有层。必须在 import 时就指定层。

### 4.5 工程实践：五层结构与 `!important` 守卫

一套可直接落地的最小分层：

```css
/* 顺序即优先级（normal）：reset < tokens < base < components < utilities */
@layer reset, tokens, base, components, utilities;

@layer reset {
  *, *::before, *::after { box-sizing: border-box; }
}

@layer tokens {
  :root { --brand: #2563eb; --space-2: 8px; }
}

@layer base {
  body { margin: 0; font-family: system-ui, sans-serif; color: #111; }
  a { color: var(--brand); }
}

@layer components {
  .btn { padding: var(--space-2) 16px; border-radius: 8px; }
}

@layer utilities {
  .hidden { display: none; }
}
```

为什么这样排：

- **reset 最先**：任何组件/base 都能覆盖它；
- **tokens 只放变量**：变量本身也走层叠，但它的作用是提供值，不参与别的属性的胜负判断；放在前面便于理解；
- **base 放元素默认样式**：让组件类轻松覆盖；
- **components 放组件类**：组件之间靠「同层 + 特异性」竞争；
- **utilities 最后**：工具类要能压过组件普通声明，靠层序即可，不必 `!important`。

**`!important` 守卫要放「第一层」**。因为 important 反转，最早声明的层拥有最高的 important 优先级。所以「必须赢的 important」应该放进一个专门的、声明在最前面的层：

```css
@layer guards, reset, base, components, utilities;

@layer guards {
  [hidden] { display: none !important; }   /* 最早层 + important = 最高（作者级） */
}
```

这也是 Tailwind v4 preflight 的做法：`[hidden]:where(:not([hidden="until-found"])) { display: none !important; }` 放在 `@layer base`，而 `base` 是它四个层里靠前的一个；`!important` 保证它压过 utilities 里的 `display` 工具类。

### 4.6 边界与代价

- **层顺序是全局的、不可撤销的**：第一次声明后，后面再写 `@layer reset { }` 只是往里追加规则，不会把 `reset` 挪到后面。改顺序只能改「第一次声明」的位置。
- **层不解决「来源」问题**：UA `!important`、用户 `!important` 仍在作者所有层之上。
- **层会隐藏「谁写的」**：第三方库、组件库、业务代码混在一张表里时，DevTools 的层标签比源码顺序更重要；团队需要约定层名，否则会出现「大家都往 utilities 塞」的新混乱。
- **`revert-layer` 依赖层结构**：层改名或调整顺序会改变 `revert-layer` 的结果。
- **与 Tailwind v4 的关系**：Tailwind v4 的 `index.css` 开头就是 `@layer theme, base, components, utilities;`，`@theme` 变量放在 `theme` 层，preflight 在 `base` 层，生成的工具类在 `utilities` 层（`@layer utilities { @tailwind utilities; }`）。这带来两个直接后果：① 你写的**未分层** CSS 在普通声明下会压过 Tailwind 工具类；② 想让自己的组件样式被工具类覆盖，就把组件样式放进 `@layer components`。这与 v3 的「工具类靠源码顺序」不同，是 v4 迁移时最容易踩的坑之一。

**追问：`@layer` 能不能替代 `!important`？** 大部分「覆盖第三方/组件默认样式」的场景可以，而且更干净；但**不能**替代「对抗用户/UA 的 important」或「组件内部强制锁定样式」——那仍然需要 `!important`（并且要理解它在层里的反转）。

---

## 5. CSS 自定义属性：变量、作用域与失效

### 5.1 结论：变量是「可继承的属性」，不是全局常量

**结论**：自定义属性（`--foo`）是普通 CSS 属性的一种，遵循层叠与继承：声明在哪个元素上，就作用于该元素并**默认继承**给后代；`:root` 只是「声明在根元素上」的惯用法，不是语法要求。`var()` 在**计算值阶段**做文本替换，然后目标属性才按自己的语法解析。

```css
:root {
  --brand: #2563eb;
  --space: 8px;
}

.card {
  color: var(--brand);
  padding: var(--space);
}
```

四个语法要点：

- 名字以 `--` 开头、**区分大小写**（`--Brand` 与 `--brand` 是两个变量）；
- 值几乎是任意 token 序列，甚至可以是空值（`--x: ;` 是合法的「空值」，不是「未定义」）；
- 自定义属性默认继承（未注册时）；
- `var()` 可以出现在任何**属性值**里，但规范明确："The `var()` function can not be used as property names, selectors, or anything else besides property values."

### 5.2 机制：`var()` 与回退值

```css
.alert {
  /* 回退值是第一个逗号之后的全部内容，可以包含逗号 */
  font-family: var(--font-ui, "Helvetica Neue", Arial, sans-serif);
  border: 1px solid var(--border, rgb(0 0 0 / 15%));
}
```

回退值只在变量「无效或缺失」时启用。这里的「无效」指**计算值阶段变量本身是 guaranteed-invalid**（未声明、声明为 `initial`、或处于循环依赖），而不是「替换后目标属性不合法」。这个区别是下一节的核心。

变量还能嵌套与组合：

```css
:root {
  --gap: 8px;
  --gutter: calc(var(--gap) * 2);
}

.grid {
  gap: var(--gap);
  padding-inline: var(--gutter);
  grid-template-columns: repeat(var(--cols, 3), minmax(0, 1fr));
}
```

注意 `calc()` 里 `-` 两侧必须有空格（`calc(100% - var(--gap))`），否则会被解析成负数或标识符的一部分。

### 5.3 边界：invalid at computed-value time

**结论**：变量替换是「先替换、后解析」。如果替换后的值对目标属性不合法，这条声明会变成 **invalid at computed-value time（IACVT）**，按 `unset` 处理：可继承属性取继承值，不可继承属性取初始值。**回退值不会救它**，因为回退值只在「变量本身无效」时生效，而这里是「变量有效、替换结果对目标属性无效」。

```css
:root { --brand: 42; }          /* 42 是合法的自定义属性值 */

.cta {
  color: var(--brand, red);      /* ❌ 不是 red：替换成 42，color 无效 → 继承父级 color */
  background: var(--brand, red); /* ❌ 同样无效 → background 初始值 transparent */
}
```

为什么 `red` 没生效？因为 `--brand` 存在且值为 `42`，`var(--brand, red)` 直接替换成 `42`，回退分支根本不执行；随后 `color: 42` 在计算值阶段被判定无效，整条声明按 `unset` 丢弃。

更隐蔽的一种：**上一条合法声明也不会被回退到**。层叠已经选中了「最后一条声明」，它无效就按 unset 处理，不会回头找前一条：

```css
.btn { color: green; color: var(--brand); }  /* --brand 无效时不是 green，而是继承值 */
```

解决办法：

| 场景 | 方案 |
| --- | --- |
| 想让变量有类型约束 | 用 `@property` 注册（第 6 章），无效值会回落到注册的初始值 |
| 想在「值不合法」时兜底 | 用 `@supports` 检测、或在 JS 侧保证写入合法值；`var()` 的 fallback 只能兜「变量缺失」 |
| 想调试 | DevTools 的 Computed 面板会显示「invalid at computed-value time」类提示；逐层检查变量来源 |

### 5.4 变量能放哪、不能放哪

| 位置 | 是否可用 | 说明 |
| --- | --- | --- |
| 属性值（含简写、`calc()`、渐变、`grid-template`） | ✅ | 最常见的用法 |
| 选择器（`var(--sel)`） | ❌ | 规范明确禁止 |
| 属性名（`var(--prop): red`） | ❌ | 同上 |
| `@media` / `@supports` / `@container` 的条件 | ❌ | 媒体查询在元素计算值之前求值，没有「当前元素」可继承 |
| `@keyframes var(--x)` 里的名字 | ❌ | at-rule 的 prelude 不是属性值；但 `animation-name: var(--x)` 是合法的，因为它在属性值里 |
| `url()` 内部（`url(var(--p))`） | ❌ | 但可以 `background: var(--img)`，其中 `--img: url(...)` |

媒体查询是最常被问的：

```css
/* ❌ 无效：@media 不求值 var() */
@media (min-width: var(--bp)) {
  .sidebar { display: none; }
}
```

原因是媒体查询在「任何元素的计算值」之前就要决定是否匹配，而自定义属性是逐元素、继承、在计算值阶段解析的——此时还没有元素上下文。可行替代：构建期变量（Sass/Lightning CSS）、`@custom-media`（Media Queries 5，编译期展开）、或容器查询 + 元素上的变量。

### 5.5 JS 读写与主题切换

```js
const el = document.querySelector('.card');

// 写：内联自定义属性
el.style.setProperty('--gap', '12px');

// 读：内联值
el.style.getPropertyValue('--gap');        // "12px"

// 读：计算值（含继承）
getComputedStyle(el).getPropertyValue('--gap').trim();  // 某些浏览器带前导空格，trim 一下

// 删除
el.style.removeProperty('--gap');
```

一个可运行的主题切换最小实现：

```html
<style>
  :root {
    color-scheme: light;
    --bg: #ffffff;
    --fg: #111827;
    --brand: #2563eb;
  }

  :root[data-theme="dark"] {
    color-scheme: dark;
    --bg: #0b1020;
    --fg: #e5e7eb;
    --brand: #60a5fa;
  }

  body {
    margin: 0;
    background: var(--bg);
    color: var(--fg);
    font-family: system-ui, sans-serif;
  }

  .btn {
    background: var(--brand);
    color: #fff;
    border: 0;
    padding: 8px 14px;
    border-radius: 8px;
  }
</style>

<button class="btn" onclick="document.documentElement.dataset.theme =
  document.documentElement.dataset.theme === 'dark' ? 'light' : 'dark'">
  切换主题
</button>
```

为什么这样设计：

- `data-theme` 放在 `<html>` 上，变量沿继承树下发；组件只消费 `var(--bg)`，不关心当前主题；
- `color-scheme` 让表单控件、滚动条、默认背景也跟随主题，比只改变量更完整；
- 系统偏好可以作为默认值：`@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) { ... } }`，但要注意与显式 `data-theme` 的层叠关系。

**设计令牌分层**（design tokens）建议三层，避免「组件直接引用色板」：

```css
:root {
  /* 1. primitive：只描述「有什么颜色」，不带语义 */
  --blue-500: #3b82f6;
  --blue-300: #93c5fd;
  --gray-900: #111827;

  /* 2. semantic：描述「用在哪」，主题只重映射这一层 */
  --color-action: var(--blue-500);
  --color-text: var(--gray-900);

  /* 3. component：单个组件的可配置入口 */
  --button-bg: var(--color-action);
}

.btn { background: var(--button-bg); }
```

规则：primitive 不被组件直接消费；主题切换只改 semantic/primitive 的映射；component 层暴露给使用方做局部定制。这样「换肤」不需要改组件，组件也不需要知道色板名字。

### 5.6 边界与代价

- **没有类型检查（未注册时）**：拼错 `var(--barnd)` 不会报错，只会得到空值/继承值，排查成本高；`@property` 可以补上这一环。
- **变量是继承的，会「漏」**：在 `:root` 改一个变量会影响所有使用它的后代；组件内部若自己声明了同名变量，外部主题就改不动它。这是特性也是陷阱，组件库应把「可主题化的变量」显式列出来。
- **根节点变量变更可能触发大面积重算**：修改变量会让依赖它的元素重新计算样式；高频动画（每帧改 `:root` 变量）很容易掉帧。高频动画优先直接动 `transform`/`opacity`（可走合成层），或把变量声明在局部元素上并用 `@property` 的 `inherits: false` 限制传播。
- **变量不能携带 `!important`**：`--x: red !important` 的 `!important` 只作用于 `--x` 这条声明本身，不会让使用它的 `color` 变成 important。重要性永远由目标属性的声明决定。
- **简写里的变量替换后仍要整体合法**：`margin: var(--m)` 若 `--m` 是 `1px 2px` 没问题；若目标简写要求特定数量而变量给了别的，整条声明在计算值阶段失效。

**追问：为什么「无效变量」不能回退到更早的合法声明？** 因为层叠先选出唯一胜出的声明，再进入值处理；IACVT 发生在「胜者已定」之后，规范只提供「`unset` 或注册初始值」这一种兜底，不会重新跑一遍层叠。想让失败的值不参与竞争，只能在声明层用 `@supports` 或构建期校验把它排除。

---

## 6. `@property`：让变量有类型、有初始值、可动画

### 6.1 结论：注册把「字符串」变成「有类型的属性」

**结论**：`@property` 把一个自定义属性注册成一个**有语法（syntax）、有继承策略（inherits）、有初始值（initial-value）** 的属性。由此获得三件事：类型校验、可靠的初始值、以及**可插值的动画/过渡**。

```css
@property --angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}

@property --progress {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}

@property --brand {
  syntax: "<color>";
  inherits: true;
  initial-value: #2563eb;
}
```

### 6.2 机制：三个描述符的硬约束

| 描述符 | 是否必需 | 规则 |
| --- | --- | --- |
| `syntax` | **必需** | 字符串形式的语法，如 `"<color>"`、`"<length>"`、`"<integer>"`、`"*"`；可带 `+`（空格分隔列表）、`#`（逗号分隔列表）、`\|`（或） |
| `inherits` | **必需** | `true` / `false`；缺失则整个 `@property` 规则无效 |
| `initial-value` | 仅 `syntax: "*"` 时可省略 | 其他语法下必须存在，且必须是**计算独立**的值：`10px`、`2in` 可以，`3em`、`50%` 不行（依赖上下文） |

类型校验的实际效果：

```css
@property --brand { syntax: "<color>"; inherits: true; initial-value: #2563eb; }

:root { --brand: 42; }        /* 解析阶段合法，计算阶段违反 <color> */
.cta  { color: var(--brand); } /* 结果不是「继承的 color」，而是注册初始值 #2563eb */
```

Properties and Values API 规范原文：

> If the specified value for a registered custom property violates the registered syntax, however, the property becomes invalid at computed-value time (and thus **resets to the registered initial value**).

这与未注册变量的 IACVT 行为不同：

| 情况 | 未注册变量 | 已注册（`syntax` 非 `*`，有初始值） |
| --- | --- | --- |
| 变量缺失 / 值为 `initial`（guaranteed-invalid） | `var()` 引用无效 → 目标属性 `unset` | 变量取注册初始值 → 目标属性正常解析 |
| 变量存在，但替换后目标属性不合法 | 目标属性 IACVT → `unset`（变量本身仍是原值） | 变量值违反注册语法时取注册初始值；变量合法但目标属性用不了时，目标属性仍 IACVT → `unset` |
| 变量值违反注册语法 | 无「注册语法」概念 | 变量计算为注册初始值 |

这就是为什么「给设计令牌加 `@property`」能显著降低线上「颜色突然变成继承色」的事故。

### 6.3 可动画：从「50% 跳变」到连续插值

未注册的自定义属性也能被 transition/animation 引用，但浏览器不知道内容含义，只能用离散插值。CSS Variables 1 原文：

> Notably, they can even be transitioned or animated, but since the UA has no way to interpret their contents, they always use the **"flips at 50%"** behavior that is used for any other pair of values that can't be intelligently interpolated.

```css
/* 未注册：0% → 100% 的过程里，--progress 在前半程保持 0%，后半程突然变 100% */
.bar { --progress: 0%; transition: --progress .3s; }
.bar:hover { --progress: 100%; }
```

注册之后，值按 `syntax` 解析成对应类型，再按该类型的规则插值：

```css
@property --progress {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}

.bar {
  --progress: 0%;
  transition: --progress .3s ease;
  background: linear-gradient(90deg, #2563eb var(--progress), #e5e7eb 0);
}
.bar:hover { --progress: 100%; }
```

一个更直观的「旋转光环」例子：

```css
@property --angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}

.ring {
  width: 160px;
  aspect-ratio: 1;
  border-radius: 50%;
  background: conic-gradient(from var(--angle), #2563eb, #a855f7, #2563eb);
  animation: spin 3s linear infinite;
}

@keyframes spin {
  to { --angle: 360deg; }
}
```

`--angle` 被注册为 `<angle>` 后，`0deg → 360deg` 会逐帧插值，`conic-gradient` 每帧重绘出连续旋转；未注册时只会在 50% 处离散地从 0deg 跳到 360deg——而这两个角度视觉上完全相同，所以整段动画看起来是静止的。

### 6.4 边界与代价

- **`syntax: "*"` 不提供类型检查，也不提供插值**：它只保证「有初始值」，动画仍是离散的。
- **注册是全局的**：`@property` 不作用于某个选择器，而是给整个文档注册一个名字；同名规则后定义者胜，`CSS.registerProperty()` 的注册又优先于 CSS 的 `@property`。
- **`initial-value` 必须计算独立**：因为它不能依赖元素上下文，`initial-value: 3em`、`initial-value: 50%` 都会让整条规则无效；用 `10px`、`2in` 这类绝对单位最稳妥。
- **动画注册变量不等于「免费性能」**：改 `--angle` 会让使用它的 `background`/`conic-gradient` 每帧重绘，走不了合成层；高频、大面积动画仍应优先 `transform`/`opacity`。注册变量适合「少量元素 + 需要在颜色/角度/长度上插值」的场景。
- **兼容性**：`@property` 是 Baseline 2024（2024-07 newly available）；更老的浏览器可以用 `CSS.registerProperty()`（Chrome 85+ 支持）或退化为离散动画。
- **不是所有语法都能插值**：`<custom-ident>`、`*` 等仍是离散；`<color>`、`<length>`、`<percentage>`、`<angle>`、`<number>`、`<transform-function>` 等才有连续插值。

### 6.5 与 Houdini Paint API 的关系（一句话）

Paint API 的 `paint(ctx, size, props)` 通过 `static inputProperties` 声明它要读取的自定义属性；**注册过的属性以类型化值传入 worklet**（如 `CSSUnitValue`），未注册的只能拿到未解析的 token 流（`CSSUnparsedValue`）。`@property` 是让「CSS 变量 → 绘制代码」这条链路有类型、可动画的前置条件。

**追问：既然 `@property` 这么好，为什么不全量注册？** 因为注册是全局命名空间、有维护成本；而且注册后无效值会被「静默修正」为初始值，调试时反而更难发现写入错误。实践是：**需要动画或强类型的设计令牌**才注册，普通局部变量保持未注册。

---

## 7. 工程实践：为什么「提高优先级」是坏味道

### 7.1 结论：特异性是全局的、单调的、不可协商的

**结论**：提高特异性（加 ID、加层级、叠类名、上 `!important`）只解决「当下这一条」，却把成本转嫁给所有后来者：后来者必须用更高的特异性才能覆盖，最终形成军备竞赛。它的本质是**用「权重」解决「排序」问题**，而权重没有上限、也不表达意图。

| 代价 | 表现 |
| --- | --- |
| 覆盖成本递增 | 组件库用 `#app .btn`，业务要覆盖就得 `#app .page .btn`，再后来只能 `!important` |
| 意图不可见 | 读代码的人不知道「为什么这里要三个类」，只看到权重堆叠 |
| 与结构耦合 | `.sidebar ul li a` 一旦改 DOM 就失效；权重还随结构变化 |

所以处理覆盖问题的优先顺序是：**先降自己的权重（`:where()`）→ 再调层序（`@layer`）→ 最后才考虑 `!important`**。

### 7.2 替代手段索引

| 问题 | 手段 | 详见 |
| --- | --- | --- |
| 默认样式要允许使用方覆盖 | `:where()` 把默认规则特异性压到 0 | §2.2 |
| 第三方/基础设施的排序 | `@import ... layer()` + `@layer` 分层 | §4.5 |
| 必须赢的守卫 | 少量 `!important` 放进最早声明的层 | §4.5 |
| 主题 / 状态覆盖 | CSS 变量 + `[data-theme]`，避免逐条覆盖 | §5.5 |
| 动态改样式 | `el.style.setProperty('--x', ...)` 而不是写内联属性 | §5.5 |

一句话：**把「排序」交给层，把「可配置」交给变量，把「覆盖」交给 `:where()` 降权后的自然顺序；`!important` 只留给语义上必须赢的守卫。**

### 7.3 代码审查检查清单

1. 新增的覆盖是不是只加了类/ID？能否改成 `:where()` 降权或调整层序？
2. 第三方样式是否用 `@import ... layer()` 引入，而不是重复写选择器硬压？
3. 未分层 CSS 是否意外压过了 Tailwind 工具类？组件样式应放进 `@layer components`。
4. `!important` 是否只出现在 `[hidden]` 这类守卫或安全样式上，且位于**最早声明**的层？
5. 覆盖失败时，是否按 §1.2 的六道闸门逐项排查（来源 → 上下文 → 内联 → 层 → 特异性 → 顺序），而不是继续提权？
6. 是否用 `getComputedStyle` 确认到底是「声明没生效」还是「被继承覆盖」？

---

## 8. 高频追问集

**Q1：请完整说出层叠的排序顺序。**
期望答案：来源与重要性从低到高是——UA normal < user normal < author normal < 动画声明 < author `!important` < user `!important` < UA `!important` < transition 声明。同来源内再按：上下文（normal 外层胜、important 内层胜）→ 元素内联样式（同重要性内联胜）→ 层叠层（normal 未分层 > 后层 > 先层；important 先层 > 后层 > 未分层）→ 特异性 `(A,B,C)` → 出现顺序。前一项分出胜负即停止。

**Q2：`!important` 会提高选择器特异性吗？**
期望答案：不会。它改变的是「来源与重要性」，在层叠的第一道闸门就被比较；特异性仍是原来的 `(A,B,C)`。`.a { color: red !important }` 赢 `#id { color: blue }`，是因为 important 先于特异性，不是因为类选择器变得比 ID 更「具体」。

**Q3：`@layer` 里的 `!important` 为什么反而更强？**
期望答案：`!important` 的语义是「反转覆盖方向」。normal 时后声明的层覆盖先声明的层、未分层覆盖分层；important 时整条顺序反转——先声明的层覆盖后声明的层，分层覆盖未分层。规范注说这是「same logic used for precedence of normal and important origins」。所以想让 `!important` 守卫赢，应把它放进**最早声明**的层，而不是最后一层。

**Q4：`:is()`、`:where()`、`:not()`、`:has()` 的特异性怎么算？**
期望答案：`:is()`/`:not()`/`:has()` 取参数中**最具体**的复杂选择器，替换掉伪类本身；`:where()` 恒为 0。`:nth-child(An+B of S)` 是「伪类自身 (0,1,0) + `S` 中最具体者」。例：`:is(em, #foo)` = (1,0,0)；`:where(#foo)` = (0,0,0)；`:nth-child(even of li, .item)` = (0,2,0)。注意取的是列表最大值，与当前匹配到哪个无关。

**Q5：CSS 嵌套规则的特异性会加父级吗？**
期望答案：**会**。`&` 的特异性等于父规则选择器列表中的最大值，等价于 `:is(父选择器列表)`；隐式嵌套（省略 `&` 的相对选择器）也计入。所以 `.card { & .title {} }` 是 (0,2,0)，`#a, b { & c {} }` 是 (1,0,1)。「嵌套不叠加父级」是早期草案/预处理直觉造成的误解。需要降权时用 `:where(&)` 把父级清零。

**Q6：`var()` 的回退值什么时候生效？为什么我写了 `var(--x, red)` 还是没变红？**
期望答案：回退值只在变量「缺失或 guaranteed-invalid」时生效。如果 `--x` 存在但值是 `42`，`var(--x, red)` 会替换成 `42`，回退分支不执行；随后 `color: 42` 在计算值阶段无效，整条声明按 `unset` 处理（可继承属性取继承值，不可继承取初始值）。这不是「回退到 red」，也不是「回退到上一条声明」。要兜住这种错误，用 `@property` 注册类型，让无效值回落到注册初始值。

**Q7：为什么 `var()` 不能用在媒体查询里？**
期望答案：媒体查询在「元素的计算值」之前求值，用于决定规则是否匹配；此时没有当前元素，也没有继承链，自定义属性无从解析。规范也明确 `var()` 只能用于属性值，不能用于选择器、属性名或「其他任何地方」。替代方案是构建期变量、`@custom-media`（编译期展开），或容器查询 + 元素级变量。

**Q8：`@property` 解决了什么问题？为什么未注册变量的动画会「跳变」？**
期望答案：`@property` 给自定义属性注册 `syntax`、`inherits`、`initial-value`，带来类型校验、可靠初始值、按类型插值。未注册变量没有类型信息，浏览器无法智能插值，只能用「flips at 50%」的离散行为——0% 到 100% 的过渡在前半程保持 0%，到 50% 突然跳变。注册为 `<angle>`/`<color>`/`<length>` 等之后才能连续插值。

**Q9：继承的是声明值还是计算值？`em` 的坑怎么解释？**
期望答案：继承的是父元素的**计算值**。所以 `font-size: 1.5em` 在子元素上按父元素的 computed `font-size` 计算；嵌套多层会逐级相乘（指数级放大）。其他属性的 `em` 相对**自身**的 `font-size`。`line-height: 1.5`（无单位）继承系数、每个后代重算；`line-height: 1.5em` 继承固定长度，后代不随字号变化。

**Q10：页面样式和 Shadow DOM 里的 `:host` 谁赢？**
期望答案：普通声明下**外层上下文（页面）胜**，即使 `:host` 特异性更高、写在更后面——「上下文」在层叠中先于内联/层/特异性比较。若组件加 `:host { ... !important }`，important 时内层胜，组件锁死。这是 Web Components「默认可定制、强制可封闭」的设计。

---

## 9. 参考资料

规范（均已按原文核对）：

- CSS Cascading and Inheritance Level 5 · §6.1 Cascade Sorting Order：<https://www.w3.org/TR/css-cascade-5/#cascade-sort>（来源与重要性全序、六项比较标准）
- CSS Cascading and Inheritance Level 5 · §6.4.3 Layer Ordering：<https://www.w3.org/TR/css-cascade-5/#layer-ordering>（层顺序、嵌套层、`!important` 反转）
- CSS Cascading and Inheritance Level 5 · §7.3 Explicit Defaulting：<https://www.w3.org/TR/css-cascade-5/#defaulting-keywords>（`initial`/`inherit`/`unset`/`revert`/`revert-layer`）
- CSS Cascading and Inheritance Level 6 · §3.1 Cascade Sorting Order：<https://drafts.csswg.org/css-cascade-6/#cascade-sort>（新增 Scope Proximity）
- Selectors Level 4 · §17 Calculating a selector's specificity：<https://www.w3.org/TR/selectors-4/#specificity-rules>（`:is()`/`:where()`/`:nth-child(of S)`）
- CSS Nesting Level 1：<https://www.w3.org/TR/css-nesting-1/>（`&` 的特异性、相对选择器、出现顺序）
- CSS Custom Properties for Cascading Variables Level 1：<https://www.w3.org/TR/css-variables-1/>（`var()`、guaranteed-invalid、IACVT、50% 跳变）
- CSS Properties and Values API Level 1：<https://www.w3.org/TR/css-properties-values-api-1/>（`@property` 描述符、无效值回落、动画插值）
- CSS Animations Level 1：<https://www.w3.org/TR/css-animations-1/>（动画声明位置、keyframes 内 `!important` 无效）

MDN / 兼容性：

- MDN · Cascade（含层、内联样式与 `!important` 的完整优先级表）：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascade/Cascade>
- MDN · `@layer`：<https://developer.mozilla.org/en-US/docs/Web/CSS/@layer>
- MDN · `@property`（Baseline 2024，2024-07 newly available）：<https://developer.mozilla.org/en-US/docs/Web/CSS/@property>
- MDN · `var()`：<https://developer.mozilla.org/en-US/docs/Web/CSS/var>
- MDN · `:host()`（特异性 = 伪类 + 参数）：<https://developer.mozilla.org/en-US/docs/Web/CSS/:host_function>
- caniuse · CSS Cascade Layers：<https://caniuse.com/css-cascade-layers>
- caniuse · CSS Variables：<https://caniuse.com/css-variables>
- Tailwind CSS v4 的 `index.css`（`@layer theme, base, components, utilities;` 的实际声明）：<https://unpkg.com/tailwindcss@4/index.css>

兄弟专题：[盒模型、BFC 与文档流](box-model-bfc-and-flow.md)、[现代选择器、Nesting 与 @scope](modern-selectors-and-nesting.md)、[CSS 架构、方法论与工程化](css-architecture-and-scaling.md)、[颜色、字体与视觉效果](colors-typography-and-visuals.md)

---

## 附：一页速记

**层叠（谁赢）**
1. 全序从低到高：UA normal < user normal < author normal < 动画 < author `!important` < user `!important` < UA `!important` < transition。
2. 六道闸门：来源与重要性 → 上下文（normal 外层胜 / important 内层胜）→ 内联样式（同重要性内联胜）→ 层（normal 未分层 > 后层 > 先层；important 反转）→ 特异性 → 出现顺序。
3. 动画压过所有 normal、输给所有 `!important`；keyframes 里的 `!important` 无效；transition 永远最高（仅运行期间）。

**特异性**
4. `(A,B,C)` = ID / 类·属性·伪类 / 类型·伪元素；逐位比较、不进位；`*`、组合符、继承不参与。
5. `:is()`/`:not()`/`:has()` 取参数最大值；`:where()` 恒 0；`:nth-child(An+B of S)` = 伪类 + `S` 最大值。
6. 嵌套的 `&` 特异性 = 父选择器列表最大值（等价 `:is()`），`#a, b { & c }` 是 (1,0,1)；要降权用 `:where(&)`。
7. `:host` = (0,1,0)；`:host(...)`/`:host-context(...)` = 伪类 + 参数。

**继承**
8. 继承发生在 computed value：`font-size` 的 `em` 相对父级，其他属性的 `em` 相对自身；`line-height` 无单位数 vs `em` 行为不同。
9. `inherit` / `initial` / `unset` / `revert` / `revert-layer` 分别对应：父计算值 / 初始值 / 按是否继承二选一 / 上一来源 / 上一层。
10. `all` 重置除 `direction`、`unicode-bidi` 外的所有属性，**不重置自定义属性**；`initial` 不等于 UA 默认样式。

**层**
11. 层顺序由首次声明决定，后声明层 normal 更强；未分层 normal 是「隐式最后一层」，最强。
12. important 时完全反转：先声明层 > 后声明层 > 未分层；所以 `!important` 守卫要放**最早**的层。
13. `@import url(...) layer(name)` 把第三方整包降级；Tailwind v4 用 `@layer theme, base, components, utilities`，你的未分层 CSS 会压过工具类。

**变量与 `@property`**
14. 自定义属性默认可继承；`var()` 在计算值阶段替换；回退值只兜「变量缺失」，不兜「替换后对目标属性无效」。
15. 无效值 = IACVT：未注册按 `unset`；注册后，违反注册语法的值回落到注册初始值（但「变量合法、目标属性用不了」仍是目标属性 IACVT）。`var()` 不能用于选择器、属性名、媒体查询。
16. `@property` 三描述符：`syntax`（必需）、`inherits`（必需）、`initial-value`（`*` 外必需且须计算独立）；注册后可连续插值，未注册只能 50% 跳变。
17. 主题 = `:root` 变量 + `[data-theme]` 重映射；令牌分 primitive / semantic / component 三层。

**一句话**
> 优先级不是「谁写得更狠」，而是六道闸门里的一道；真正决定 CSS 可维护性的，是你把「排序」交给层、把「可配置」交给变量，而不是把「覆盖」交给 `!important`。
