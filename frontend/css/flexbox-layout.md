# Flexbox 布局详解：从轴到弹性尺寸计算

> 一句话概括：Flexbox 不是「居中用的 display 值」，而是一套一维、内容驱动的尺寸分配算法——`flex-basis` 定初始尺寸，剩余空间按 `flex-grow`/`flex-shrink` 加权分掉，再由 min/max 与 min-content 夹住；`flex: 1` 仍溢出、收缩比例不对、最后一行对不齐，几乎都能回溯到这条流水线的某一步。

预计阅读时间：大约 95 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：规范依据 CSS Flexible Box Layout Module Level 1（§9 Flex Layout Algorithm，弹性长度解析见 §9.7）；以 2026-11 的 Chrome/Edge、Firefox、Safari 实现为基线，`gap`、子项自动最小尺寸、`flex-basis: content` 等历史差异在对应小节注明。全文按「结论 → 机制 → 边界/代价 → 实践/追问」展开：先给能直接说出口的判断，再拆规范算法与浏览器行为，最后落到可运行代码与面试追问。

---

## 0. 阅读路线

### 0.1 谁该读哪几节

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.4、2.8、3.8、4.1~4.2、5.1~5.3 | 两根轴、常用对齐、`flex: 1` 展开、`min-width: 0` |
| 中级（1~3 年） | 全部，重点 3.2~3.8、4.3~4.5、5.5~5.6 | 尺寸计算全流程、收缩公式、溢出排查 |
| 高级（3 年+） | 3.3~3.4、3.7、4.1、5.7~5.10、6 | 冻结循环、自动最小尺寸的规范定义、浏览器边界 |
| 选型/架构 | 1.4、5.3、5.10、6 | 一维/二维取舍、flex 与 grid 的分工 |

### 0.2 属性速查

**容器属性**

| 属性 | 高频取值 | 一句话 |
| --- | --- | --- |
| `display` | `flex` / `inline-flex` | 开启 flex 格式化上下文；`inline-flex` 对外是行内级 |
| `flex-direction` | `row` / `row-reverse` / `column` / `column-reverse` | 定主轴方向（跟随书写模式） |
| `flex-wrap` | `nowrap` / `wrap` / `wrap-reverse` | 单行还是多行；reverse 反转交叉轴起点 |
| `flex-flow` | `<direction> \|\| <wrap>` | 上面两个的简写 |
| `justify-content` | `flex-start` / `flex-end` / `center` / `space-between` / `space-around` / `space-evenly` | 主轴剩余空间怎么分 |
| `align-items` | `stretch` / `flex-start` / `flex-end` / `center` / `baseline` | 单行内每个 item 在交叉轴怎么放 |
| `align-content` | `stretch` / `flex-start` / … / `space-evenly` | 多行之间在交叉轴怎么分（单行无效） |
| `gap` / `row-gap` / `column-gap` | `<length>` / `<percentage>` | item 之间的间距，不含外侧 |

**子项属性**

| 属性 | 初始值 | 一句话 |
| --- | --- | --- |
| `flex-grow` | `0` | 正剩余空间的分配比例 |
| `flex-shrink` | `1` | 负剩余空间的加权收缩权重 |
| `flex-basis` | `auto` | 主轴初始尺寸；`auto` 先取 width/height，再退回 content |
| `flex` | `0 1 auto` | 上面三个的简写（单值语义有坑） |
| `order` | `0` | 只改视觉顺序，不改 DOM/焦点顺序 |
| `align-self` | `auto` | 覆盖容器的 `align-items` |
| `min-width` / `min-height` | `auto` | 在 flex item 上是「自动最小尺寸」，不是 0 |

### 0.3 目录

1. 模型与术语：两根轴、容器与子项、单行与多行
2. 对齐：justify-content、align-items、align-content、baseline、gap、auto margin
3. 弹性尺寸算法：basis → hypothetical → grow/shrink → clamp 循环
4. 最小尺寸陷阱：automatic minimum size 与「flex: 1 仍溢出」
5. 常见布局与边界：三栏、等分、卡片、sticky footer、绝对定位
6. 选型：什么时候用 flex，什么时候换 grid
7. 高频追问集
8. 参考资料

---

## 1. 模型与术语

### 1.1 两根轴，四个边

**结论**：flex 布局的所有属性都挂在两根轴上——主轴（main axis）由 `flex-direction` 决定，交叉轴（cross axis）永远垂直于主轴。`main-start/main-end`、`cross-start/cross-end` 是轴的两端，所有 `*-start/end` 对齐值都相对它们。

**机制**：主轴方向不是「水平/垂直」这种物理概念，而是逻辑方向：

| `flex-direction` | 主轴 | main-start → main-end | 交叉轴 |
| --- | --- | --- | --- |
| `row` | 行内轴（inline axis） | 水平书写模式下从左到右；`direction: rtl` 时从右到左 | 块轴（垂直） |
| `row-reverse` | 行内轴反向 | 与 `row` 相反 | 同上 |
| `column` | 块轴（block axis） | 水平书写模式下从上到下 | 行内轴（水平） |
| `column-reverse` | 块轴反向 | 与 `column` 相反 | 同上 |

因此 `writing-mode: vertical-rl` 时，`flex-direction: row` 的主轴是**竖直向下**的（行内轴），`column` 的主轴才是水平从右到左。这是「row/column 是逻辑名、不是物理名」的直接证据。

**边界与代价**：`row-reverse` 只反转**排列方向**，不反转文字方向，也不改变 DOM 顺序与 Tab 顺序；`direction: rtl` 会让 `row` 的 main-start 落在右边。写「左/右固定」的三栏时，用 `row` + 逻辑属性（`margin-inline-start`）比用 `row-reverse` 更稳。

**实践/追问**：面试问「`flex-direction: row` 一定是横向吗」，正确答案是「不一定，`row` 跟的是书写模式的行内轴」。这也是为什么 flexbox 的对齐属性用 start/end 而不是 left/right。

### 1.2 容器、子项与匿名子项

**结论**：`display: flex` 的元素是 flex container；它在**流内**的直接子元素是 flex item。文本节点会被包成**匿名 flex item**，`::before/::after` 只要有 `content` 也会成为 item；`position: absolute/fixed` 的子元素**不是** flex item。

**机制**：
- 只有直接子元素参与 flex 布局，孙元素不受影响；
- 一段连续文本（含其中的行内元素）会被包成一个匿名 flex item；纯空白文本节点不生成 item；
- 匿名 item 无法被选择器命中，只能继承父级样式；
- 绝对定位子项脱离 flex 流，但它的**静态位置**仍按 flex 对齐计算（见 5.7）。

**边界与代价**：在 flex 容器里直接写文字（例如 `<div class="row">共 3 条<span>…</span></div>`），文字会变成匿名 item 参与分配，常表现为「莫名多出一段间距」；`::after { content: "" }` 这种清浮动写法在 flex 里也会凭空多一个 item。匿名 item 无法单独设 `order`、`align-self`、`flex`。

**实践/追问**：看到「flex 容器里多一个看不见的盒子」，先查裸文本与伪元素；修复方式是给文本包 `<span>`，或删掉无用的伪元素。

### 1.3 flex-wrap 与 flex-flow

**结论**：`nowrap` 是默认值——所有子项挤在一行；`wrap` 允许换行；`wrap-reverse` 换行且反转交叉轴起点。`flex-flow` 是 `flex-direction` 与 `flex-wrap` 的简写，顺序任意。

| 值 | 行为 | 常见误用 |
| --- | --- | --- |
| `nowrap` | 单行，空间不足只收缩或溢出 | 以为「放不下会自动换行」 |
| `wrap` | 按 hypothetical main size 分行，从 cross-start 向 cross-end 堆叠 | 忘了每行独立分配，最后一行被拉宽 |
| `wrap-reverse` | 分行但交叉轴起点反转（第一行在视觉底部） | `align-items: flex-start` 跑到下方，误以为对齐失效 |

**边界与代价**：`flex-flow: column wrap` 要求容器有**确定的高度**才会换列，否则容器高度随内容增长，永远只有一列；这是「纵向 flex + wrap 不生效」的根本原因。

**实践/追问**：`flex-flow: row wrap` 是最常用的组合；简写里方向与换行顺序可以互换，`wrap row` 也合法。

### 1.4 单行与多行的本质区别

**结论**：`nowrap` 下所有 item 挤在一行，空间不够只会**收缩**（或溢出）；`wrap` 下先按 hypothetical main size 分行，再**每行独立**做一遍 grow/shrink，`align-content` 只在这时才有意义。

**机制**：分行发生在弹性分配**之前**，依据是每个 item 的 outer hypothetical main size（3.3）之和（含 gap）是否超过行内容盒尺寸。换行后每一行是一条独立的 flex line：grow 不会把空间分给别的行，shrink 也不会跨行借空间。

**边界与代价**：`flex: 1 1 33.33%` × 3 + `gap: 10px` 会换行——百分比按容器宽度算，没有减去 gap；分行阶段又不会先收缩。同理，`wrap` 下最后一行往往凑不满，`flex-grow` 会把剩余项拉宽，看起来「最后一行卡片特别大」。

**实践/追问**：要「固定每行 n 个」，用 `flex: 0 0 calc((100% - (n-1) * gap) / n)`，或直接换 grid（第 6 章）。这两个方案的区别是：前者列宽随容器流变但需要断点维护，后者由轨道系统接管。

### 1.5 容器对子项做了什么：六条「没收」

**结论**：一旦成为 flex item，子元素原先的 `float/clear`、`vertical-align`、margin 合并、行内/块级身份都会失效——它不再是普通流盒子，而是 flex-level box。

| 原有行为 | 在 flex item 上 | 说明 |
| --- | --- | --- |
| `display: inline` / `inline-block` | 被 blockify 成 `block` / `flex` 等块级形式 | flex item 是块级化的 |
| `float: left/right` | 无效，不会浮动，也不会脱离流 | 规范 §4：float/clear 对 flex item 不产生浮动与清除 |
| `clear` | 无效 | 同上 |
| `vertical-align` | 无效 | 不是 inline-level，行内对齐无意义 |
| 相邻 margin 合并 | 不发生（item 之间、item 与容器之间都不合并） | 容器建立独立格式化上下文 |
| 子项内部 float 溢出到外部 | 不会：item 为自己的内容建立独立格式化上下文 | 类似 BFC 的隔离效果 |

另外两条常被忽略：
- flex item 可以**不设 `position`** 直接用 `z-index`，非 auto 时创建层叠上下文（5.8）；
- item 自身不是 BFC 根——它参与父容器的 flex 格式化上下文，只是内部为内容建立独立上下文。

**边界与代价**：这些属性不是被删除，而是不再影响 flex 布局；子项内部的 `float`、`vertical-align` 照常工作。把一段老的 float 布局直接改成 flex，原 `clearfix` 与 `vertical-align: middle` 会静默失效，表现为「垂直没对齐」「高度塌陷消失但换成了别的问题」。

**实践/追问**：「flex item 上 float 有用吗」「margin 会合并吗」的标准答案分别是「无效」「不会」。这两条是「flex 不是 block 布局」的第一层证据。

### 1.6 order：只改视觉顺序

**结论**：`order` 改变 item 的布局与绘制顺序，默认 0，可为负；但它**不改变 DOM 顺序、Tab 顺序与读屏顺序**。

**机制**：同一 `order` 值按文档顺序排列；绘制顺序按 order-modified document order，因此 `order` 也会影响重叠时的上下层。

**边界与代价**：用 `order` 做「移动端把侧栏排到主内容后面」会造成键盘焦点与视觉顺序不一致，是明确的无障碍缺陷。需要视觉重排时，优先改 DOM 或用 grid 的显式定位。

**实践/追问**：`order: -1` 把某个 item 提到最前是常见用法，但要确认它不承载关键交互；如果只是「视觉上先出现」，考虑用 grid 的 `grid-area` 显式摆放，语义更清楚。

---

## 2. 对齐

### 2.1 四组属性各管哪一维

**结论**：`justify-content` 管主轴上一行内**所有 item 作为整体**的分布；`align-items` 管每个 item 在交叉轴上的位置；`align-self` 覆盖单个 item 的 `align-items`；`align-content` 管**多行之间**在交叉轴上的分布。四个属性加 `gap` 构成 flex 对齐的全部。

| 属性 | 作用轴 | 作用对象 | 生效条件 |
| --- | --- | --- | --- |
| `justify-content` | 主轴 | 一行内的 item 集合 | 有剩余空间或负空间时可见 |
| `align-items` | 交叉轴 | 行内每个 item | 单行、多行都生效 |
| `align-self` | 交叉轴 | 单个 item | 覆盖父级 `align-items`；`auto` 表示继承 |
| `align-content` | 交叉轴 | 多条 flex line | **必须多行**（`wrap` 且 ≥2 行） |
| `gap` | 两轴 | item 之间 | 总是生效 |

一个记忆法：**主轴分空间用 justify，交叉轴名单行内用 items，交叉轴管多行之间用 content**。

### 2.2 justify-content 全表

**结论**：`justify-content` 只在主轴上工作，分配的是**剩余空间**（不是 item 尺寸）；`space-*` 系列改变的是间隙，item 自身大小不变。

| 值 | 有正剩余空间 | 无/负剩余空间 | 单个 item |
| --- | --- | --- | --- |
| `normal` / `flex-start` / `start` | 全部靠 main-start，剩余堆在 main-end | 从 main-start 向 main-end 溢出（起始边安全） | 靠 start |
| `flex-end` / `end` | 全部靠 main-end，剩余堆在 main-start | 向 main-start 溢出，起始边可能被裁 | 靠 end |
| `center` | 居中，两侧剩余相等 | 两侧同时溢出，两端都可能被裁 | 居中 |
| `space-between` | 首项贴 start、末项贴 end，间隙相等 | 退化为 `flex-start` | 靠 start |
| `space-around` | 每项两侧间隙相等，容器边缘是半份 | 退化为 `center` | 居中 |
| `space-evenly` | 所有间隙（含边缘）完全相等 | 退化为 `center` | 居中 |
| `stretch` | 表现为 `flex-start`（flex 容器不拉伸 item） | 同左 | 同左 |
| `left` / `right` | 物理左/右；主轴为垂直时表现为 start/end | 同左 | 同左 |

**机制**：先扣除 gap 与 margin，剩余空间按值分配；`space-between` 的间隙数 = item 数 − 1，`space-evenly` 的间隙数 = item 数 + 1。

**边界与代价**：`center` 在溢出时两边都溢出，移动端窄屏上可能把第一个字裁掉——这是「用 center 做长内容居中」的经典事故；`safe center` 可以退回 start，但支持度参差，更稳的是容器 `overflow: auto`。

**实践/追问**：工具栏用 `space-between`；一组按钮之间用 `gap`；单个按钮推到右侧用 `margin-left: auto`（2.8），三者解决的是不同问题。

### 2.3 align-items / align-self 全表

**结论**：`align-items` 决定每个 item 在**所在行**的交叉轴上怎么放；`align-self: auto` 继承父级，其他值单独覆盖自己。

| 值 | 行为 | 备注 |
| --- | --- | --- |
| `normal` | 在 flex item 上等同 `stretch` | 这是初始值，所以默认等高 |
| `stretch` | 交叉轴尺寸为 `auto` 且无 auto margin → 撑满行 | 有确定高度或 auto margin 时退化为 `flex-start` |
| `flex-start` / `start` / `self-start` | 靠 cross-start | `self-*` 相对 item 自身的书写模式 |
| `flex-end` / `end` / `self-end` | 靠 cross-end | 同上 |
| `center` | 在行内居中 | 溢出时两侧溢出 |
| `baseline` / `first baseline` | 第一基线对齐 | 无文字时使用合成基线 |
| `last baseline` | 最后基线对齐 | 多行文本底部对齐、价格与单位 |

**机制**：`stretch` 拉伸的是 item 的 **margin box**——行高先扣掉 item 的 margin，剩余部分成为 item 的交叉轴尺寸。`baseline` 则是「先算基线位置，再反推盒子上边缘」，两者不是同一套计算。

**边界与代价**：`height: 100px`、`align-self: flex-start`、交叉轴 `margin: auto` 任意一个都会让 stretch 失效；图片被 stretch 时可能变形（除非 `object-fit`）。`align-items: baseline` 混排不同字号会把行高撑高，视觉上「整行变松」。

**实践/追问**：等高列默认就靠 stretch，不用写 `height: 100%`；图标与文字对齐用 `center` 更常见，表单标签与输入框用 `baseline` 更「像排版」。

### 2.4 align-content 全表

**结论**：`align-content` 只在**多行**容器里生效，管的是「行与行之间」在交叉轴上的分布；单行 flex 容器上完全无效。

| 值 | 多行、有剩余交叉空间 | 说明 |
| --- | --- | --- |
| `normal` / `stretch` | 各行等高拉伸，填满容器交叉轴 | 只有交叉轴尺寸为 `auto` 的行会被拉伸 |
| `flex-start` / `start` | 所有行靠 cross-start，剩余堆在 cross-end | |
| `flex-end` / `end` | 所有行靠 cross-end | |
| `center` | 行组整体居中 | |
| `space-between` | 首行贴 start、末行贴 end，行间隙相等 | 单行无效 |
| `space-around` | 每行两侧等距，边缘半份 | 单行无效 |
| `space-evenly` | 所有间隙（含边缘）完全相等 | 单行无效 |

**机制**：容器交叉轴尺寸确定时才有「剩余交叉空间」；若容器高度是 `auto`，高度由行高之和决定，`space-*` 看不出任何效果。

**边界与代价**：`align-content` 在 Box Alignment 3 的属性语法里包含 `<baseline-position>`，所以 `baseline` 语法上合法，但多行 flex 中的实际效果与浏览器支持都有限，Flexbox 1 的属性定义也未列 `baseline`。想要「多行文本各自基线对齐」，仍应用 `align-items: baseline` 逐行生效。`wrap` 但只有一行时，`align-content` 依然无效——判断依据是「行数」，不是「是否设置了 wrap」。

**实践/追问**：垂直居中单行内容用 `align-items: center`，不要用 `align-content`；这是面试里最高频的对齐混淆点之一。

### 2.5 baseline 对齐

**结论**：baseline 让不同字号、不同组件的**第一行文字基线**对齐，而不是盒子上边缘对齐。

**机制**：每个 item 提供自己的基线——行内内容取第一条基线；没有文字时使用合成基线（通常是 border box 的底边）。行内「基线以上部分」最高的 item 决定整行的基线位置，其余 item 向下对齐。

**边界与代价**：带图片、空 `div` 的 item 基线是底边，混排会把文字顶得很高；`align-items: baseline` 在多行容器里是**逐行**生效，不是跨行对齐；`last baseline` 用于底部对齐，但要所有 item 都有最后基线才有意义。

**实践/追问**：表单标签与输入框、图标与文字、价格与单位，都是 baseline 的典型场景；图标场景常改用 `center`，因为图标没有文字基线，合成基线会让它对不齐。

### 2.6 stretch 与 auto height：等高列的来源

**结论**：`align-items: stretch` 是初始行为（`normal` 在 flex 中表现为 stretch），它让交叉轴尺寸为 `auto` 的 item 自动填满行高——这就是「flex 天然等高」的原因。

**机制**：行高由该行最高的 item 决定；其余 `auto` 高度的 item 被拉伸到行高。行高本身又由内容与 min/max 决定，所以「内容最高的卡片」决定整行高度。

**边界与代价**：卡片内部若想「footer 贴底」，需要卡片自身 `display: flex; flex-direction: column`，并给中部 `flex: 1`；外层 stretch 只能让卡片等高，不能让内部元素贴底（5.6）。

**实践/追问**：为什么 `height: 100%` 在 flex 子项里经常失效？因为父级高度可能不确定；stretch 不依赖百分比高度，所以是等高布局的首选。

### 2.7 gap：从 margin hack 到原生间隙

**结论**：`gap` 在 item **之间**加间距，不加在首尾外侧；它不参与 margin 合并，也不会在换行时给行尾留下多余间距。

**机制**：`gap: <row-gap> <column-gap>`，单值时两者相同。两个值按**物理行列轴**解析：`row-gap` 管块轴方向（水平书写模式下即上下），`column-gap` 管行内轴方向（左右）。对应到 flex：`row` 方向里 `row-gap` 分隔相邻 flex line、`column-gap` 分隔同一行的 item；`column` 方向里 `row-gap` 分隔相邻 item、`column-gap` 分隔相邻 flex line（MDN 的 `gap` 条目对此有明确说明，与 `gap` 两值的书写顺序对应）。

**边界与代价**：
- 百分比 gap 按容器内容盒的对应尺寸解析；
- gap 与 margin 叠加，不互相替代；
- gap 不支持负值；
- `space-between` 与 gap 同时存在时，gap 是最小间距，剩余空间再按 `space-between` 分。

**历史**：Flexbox 的 gap 支持较晚——Firefox 63（2018-10）、Chrome 84（2020-07）、Safari 14.1（2021-04），之前只能用「容器负 margin + item 正 margin」或 `:not(:last-child)`。后者的根本缺陷是：**它把「间距」表达成 item 的属性，从而无法知道谁是行尾**——换行后最后一列会多出一份 margin，容器右边被顶出去。gap 由容器统一管理，天然知道行边界，这就是它迅速取代 hack 的原因。

**实践/追问**：老代码里的 `margin-right: 16px` + 容器 `margin-right: -16px` 可以整体替换成 `gap: 16px`，但要检查 item 自身是否还有业务 margin，二者会叠加。

### 2.8 margin: auto：最早被消耗的剩余空间

**结论**：在 flex 中，**正的剩余空间会先分给 auto margin，再谈 `justify-content`/`align-self`**；因此 `margin-left: auto` 能把一个 item 推到最右，`margin: auto` 能在两个方向同时居中。

**机制**：主轴上的 auto margin 吸收该行剩余空间；多个 item 都有 auto margin 时平分。交叉轴上同理，且此时 `align-self` 不再生效（空间已被 margin 吃掉）。负剩余空间时 auto margin 按 0 处理，不会「反向推开」。

**边界与代价**：只要主轴存在 auto margin，`justify-content` 对该行就不起作用——两者同时写时以 auto margin 为准，这是「写了 space-between 不生效」的常见原因。

**实践**：导航右侧按钮 `margin-left: auto`；弹窗内容 `margin: auto` + 固定尺寸；卡片内的「更多」链接推到右下角。

推右的三种写法对比：

| 写法 | 代码 | 适用 | 代价 |
| --- | --- | --- | --- |
| 单边 auto margin | `.cta { margin-left: auto }` | 一个元素推到一端 | 多个元素都要推时重复写 |
| `space-between` | `justify-content: space-between` | 两组元素分列两端 | 中间多出元素会变成三等分 |
| spacer 元素 | `<span style="flex:1"></span>` | 复杂分组 | 多一个无语义节点，读屏噪音 |

### 2.9 place-* 简写

| 简写 | 展开 | 在单行 flex 里的实际效果 |
| --- | --- | --- |
| `place-content: center` | `align-content: center` + `justify-content: center` | 单行时 `align-content` 被忽略 → **只水平居中** |
| `place-items: center` | `align-items: center` + `justify-items: center` | `justify-items` 对 flex item 无效 → **只垂直居中** |
| `place-self: center` | `align-self: center` + `justify-self: center` | 只交叉轴生效（绝对定位子项除外） |

**结论**：单行 flex 想「水平 + 垂直都居中」，不能靠任何一个 place-* 简写，必须写 `justify-content: center; align-items: center`，或给子项 `margin: auto`。这是高频陷阱：`place-items: center` 在 grid 里是万能居中，在 flex 里只解决一半。

**边界**：`place-content` 的第二个值在 flex 中有效（`justify-content`），第一个值在单行时无效；`place-items` 恰好相反。所以两个简写都「看起来该行、实际只行一半」。

### 2.10 safe / unsafe

**结论**：`safe` 让对齐在溢出时退回 start，避免内容被裁掉；默认是 `unsafe`（宁可溢出也要居中）。

**边界与代价**：`safe`/`unsafe` 关键字的支持度与具体属性有关，生产使用前查 caniuse 或实测；溢出场景更稳的做法是容器 `overflow: auto` + 内容可滚动，而不是依赖 `safe center`。

### 2.11 实践：一个导航栏的三种对齐需求

```html
<nav class="nav">
  <a class="brand" href="/">Acme</a>
  <ul class="links">
    <li><a href="/docs">文档</a></li>
    <li><a href="/pricing">定价</a></li>
  </ul>
  <button class="cta">登录</button>
</nav>
```

```css
.nav { display: flex; align-items: center; gap: 24px; }
.links { display: flex; gap: 16px; margin: 0; padding: 0; list-style: none; }
.cta { margin-left: auto; }   /* 唯一需要“推右”的元素 */
```

三个决策点：整体垂直对齐用 `align-items: center`；链接之间用 `gap`，不要用 `li + li { margin-left }`；按钮推右用 `margin-left: auto`，比 `justify-content: space-between` 更抗「中间再加一个元素」。

---

## 3. 弹性尺寸算法

### 3.1 全流程

**结论**：一段话版——`flex-basis` 给出初始主轴尺寸 → 夹到 min/max 得到 hypothetical size → 按 hypothetical 分行 → 每行算剩余空间 → 正用 grow、负用 shrink 加权分配 → 夹 min/max 并冻结违规项，循环到分完 → 得到 used main size → 交叉轴 stretch/对齐 → 布局完成。

```mermaid
flowchart TD
    A["1. 确定主轴与容器内容盒主轴尺寸"] --> B["2. 求 flex base size<br/>flex-basis: auto → width/height → content"]
    B --> C["3. hypothetical main size<br/>clamp(base, min, max)"]
    C --> D["4. 分行<br/>Σ outer hypothetical + gap > 行宽 → 换行"]
    D --> E["5. 每行独立：算剩余空间<br/>容器内主轴尺寸 − Σ outer base"]
    E --> F{"剩余空间符号"}
    F -- "正" --> G["用 flex-grow 按比例分配"]
    F -- "负" --> H["用 flex-shrink × base 加权收缩"]
    F -- "零" --> I["不分配，直接对齐"]
    G --> J["6. clamp 到 min/max<br/>冻结被夹住的项"]
    H --> J
    J --> K{"还有未冻结项<br/>且仍有空间可分配？"}
    K -- "是" --> E
    K -- "否" --> L["7. 得到 used main size"]
    L --> M["8. 交叉轴：align-self / align-items<br/>stretch 且 cross size auto → 填满行"]
    M --> N["9. 主轴 justify-content<br/>多行 align-content / gap"]
```

**边界**：这套算法只在**主轴**上跑；交叉轴没有「弹性分配」，只有 stretch 和对齐（除非 item 自身又是一个 flex 容器）。另外，剩余空间按 **outer** 尺寸（含 margin）算，而收缩权重按 **inner**（content-box）base 算——这个内外差异在第 3.7 节会体现。

### 3.2 第一步：flex base size

**结论**：`flex-basis` 是主轴初始尺寸，优先级高于 `width/height`；`auto` 才回退到主轴尺寸属性，再回退到 content。

| `flex-basis` | flex base size | 说明 |
| --- | --- | --- |
| `auto` + `width: 300px` | 300px | 取主轴尺寸属性 |
| `auto` + `width: auto` | content（约 max-content） | 对段落就是「整段不换行」的宽度 |
| `content` | content（约 max-content） | 忽略 `width`，`aspect-ratio` 参与计算 |
| `200px` / `30%` | 该长度/百分比 | 百分比按容器内容盒主轴尺寸解析 |
| `0` | 0 | 等分基准 |
| `max-content` / `min-content` / `fit-content` | 对应内在尺寸 | 用得少，但语义明确 |

**机制**：
- `auto` 的解析顺序是「主轴尺寸属性 → content」，规范原文（§7.2.3）：*"the `auto` keyword retrieves the value of the main size property as the used `flex-basis`. If that value is itself `auto`, then the used value is `content`."*
- `content` 的定义是「基于内容的自动尺寸，**通常等价于 max-content**，但要处理 aspect-ratio、内在尺寸约束与正交流」。
- 百分比 basis 在包含块主轴尺寸不确定时退回 content——规范原文："if that containing block's size is indefinite, the used value for `flex-basis` is `content`"（§7.2.3）。

**边界与代价**：
- `flex-basis` 默认作用于 **content box**（受 `box-sizing` 影响）：`flex: 0 0 200px` + `padding: 20px` 在 `content-box` 下实际占 240px；
- `flex-basis: auto` 依赖内容的内在尺寸（max-content），比 `flex: 1` 的零基准更容易触发布局测量；
- `width` 虽不决定 flex 分配，但仍会作为 specified size suggestion 给自动最小尺寸封顶（4.1）——`width: 300px; flex: 1` 可能「缩到 300 就停」，原因在这里。

**实践/追问**：`flex-basis: 0` 和 `width: 0` 都不解除 `min-width: auto`；要真正允许缩到 0，必须写 `min-width: 0`（第 4 章）。

### 3.3 第二步：hypothetical main size

**结论**：`hypothetical main size = clamp(flex base size, min main size, max main size)`，其中 min 包含自动最小尺寸。它只用于**分行**与**判断冻结**，不是最终尺寸。

**机制**：例如 `flex: 1` 的 base 是 0，但内容 min-content 是 300px，自动最小尺寸会把 hypothetical 抬到 300px；于是「按 0 基准等分」的假设在分行阶段就被打破。规范在 §9.7 第 2 步用它判断哪些 item 已经「顶到 min/max」而应提前冻结：grow 场景下 base 大于 hypothetical（被 max 夹住）、shrink 场景下 base 小于 hypothetical（被 min 夹住），都不再参与分配。

**边界与代价**：`hypothetical` 不是「最终会得到的尺寸」——它只是分配前的钳制值。把两者混为一谈，就会得出「`min-width: 0` 没用，因为 hypothetical 已经是 300」的错误结论。

**实践/追问**：调试 flex 尺寸时，浏览器 DevTools 的 Flexbox 覆盖层只显示最终尺寸；要理解中间值，得按 3.2 → 3.3 → 3.7 手工算一遍。

### 3.4 第三步：分行

**结论**：`nowrap` 只有一行；`wrap` 时按 outer hypothetical main size 依次装行，装不下就换行；单个 item 比整行还宽时独占一行并溢出。

**机制**：每行的可用宽度是容器内容盒宽度（行内方向），gap 也计入；分行规则在 §9.3「Main Size Determination」的第一步「Collect flex items into flex lines」，每行独立做 3.6/3.7。单个 item 的 outer hypothetical 超过行宽时，规范的处理是「它独占一行，并允许溢出」，而不是继续压缩它。

**边界与代价**：分行看的是 hypothetical 而不是 base——内容 min-content 大的 item 更容易被挤到下一行；`flex-shrink` 在分行阶段**不生效**，所以「三列 33.33% + gap」不会先缩再排，而是直接换行。

**实践/追问**：「为什么我的三列变成两列了」——先算 `3 × basis + 2 × gap` 是否大于容器宽；这是百分比 + gap 的经典算术错误，不是 flex bug。

### 3.5 第四步：这一行用 grow 还是 shrink

**结论**：把一行内所有 item 的 **outer hypothetical main size** 相加，与容器内容盒主轴尺寸比较：小于 → 用 `flex-grow`；大于 → 用 `flex-shrink`；相等 → 都不做。

**机制**：这正是 §9.7 第 1 步「Determine the used flex factor」。判据是 hypothetical 的和，不是 base 的和；`flex-grow: 0` 或 `flex-shrink: 0` 的 item 直接冻结，不参与该轮的分配。

**边界与代价**：一行里可能同时存在「该长」和「该缩」的直觉，但算法只会选一种因子统一处理；min/max 造成的个别冻结由第 6 步的循环兜底。若某行的 item **全部** `flex-grow: 0` 而仍有正剩余空间，空间不会分给任何人，最终交给 `justify-content`。

**实践/追问**：`flex: 0 1 auto`（`initial`）的 item 在有剩余空间时完全不长，这就是「侧栏写 `width: 200px` 没被拉宽」的原因；要固定宽度不缩，得写 `flex: 0 0 200px`。

### 3.6 flex-grow：按比例分「剩余」，不是分「总宽」

**结论**：`target_i = base_i + 剩余空间 × grow_i / Σgrow`。grow 只决定**增量**的比例，不改变 base 的差异。

**机制**：剩余空间 = 容器内容盒主轴尺寸 − Σ outer base（冻结项用 target）。分配后每个 item 的增量与 grow 成正比；grow 是比例，不是像素。下面三道例题都假设无 padding/border、min-content 不构成约束。

**例 1：basis 相同，grow 不同。** 容器 900px，三个 item 的 basis 都是 100px，grow 分别为 1/2/3：

| item | base | grow | 分得增量 | 最终宽度 |
| --- | --- | --- | --- | --- |
| A | 100 | 1 | 600 × 1/6 = 100 | 200 |
| B | 100 | 2 | 600 × 2/6 = 200 | 300 |
| C | 100 | 3 | 600 × 3/6 = 300 | 400 |

**例 2：basis 不同，grow 相同。** 容器 900px，basis 100/200/300，grow 都是 1：

| item | base | grow | 分得增量 | 最终宽度 |
| --- | --- | --- | --- | --- |
| A | 100 | 1 | 300 × 1/3 = 100 | 200 |
| B | 200 | 1 | 100 | 300 |
| C | 300 | 1 | 100 | 400 |

结果与例 1 相同，但原因完全不同：例 1 是「增量按 1:2:3」，例 2 是「增量相等，base 差异被保留」。这直接回答了「grow 是分总宽还是分剩余」——分剩余。

**例 3：`flex: 1` 与 `flex: 1 1 auto` 的视觉差异。** 同一容器 900px，三个 item 的内容宽度为 100/200/300：

| 声明 | base | 剩余空间 | 分配 | 结果 |
| --- | --- | --- | --- | --- |
| `flex: 1` | 0 / 0 / 0 | 900 | 各 +300 | 300 / 300 / 300 |
| `flex: 1 1 auto` | 100 / 200 / 300 | 300 | 各 +100 | 200 / 300 / 400 |
| `flex: auto` | 同上 | 同上 | 同上 | 同上 |

`flex: 1` 是「从零开始等分」，所以内容多少不影响结果（只要不触发 min-content）；`flex: 1 1 auto` 是「保留内容宽度，再把富余均分」，所以内容多的仍然更宽。这是二者最本质的差异。

**边界与代价**：
- 若 **Σgrow < 1**，只分配 `初始剩余空间 × Σgrow`，剩下的交给 `justify-content`（§9.7 第 4b 步）。例：容器 400px，单个 item `flex-grow: 0.25; flex-basis: 100px`，剩余 300px，只分 75px，最终 175px，余下 225px 由对齐属性处理。
- grow 为 0 的 item 完全不参与；clamp 之后的违规会触发冻结循环（3.7 例 7 同理），所以「按公式算出来的值」不一定落地。
- 亚像素：三等分可能出现 0.33px 误差；需要像素级对齐时用 grid 或 `calc()`，不要指望 flex 的浮点结果永远整齐。

**实践/追问**：「三个 `flex: 1` 为什么不是各占容器 1/3？」——因为各占的是**剩余空间的 1/3**，再加上各自 base；要严格等分必须 `flex-basis: 0`（`flex: 1` 就是）。这是 flex 面试的第一道分水岭。

### 3.7 flex-shrink：加权收缩与冻结循环

**结论**：负剩余空间按 `scaled shrink factor = flex-shrink × inner flex base size` 的比例分摊——**shrink 是权重，base 是权重系数**，所以「宽的不一定缩得多」。

**机制（§9.7 第 4c 步）**：对每个未冻结 item，`scaled_i = shrink_i × inner base_i`；`target_i = base_i − |负剩余| × scaled_i / Σscaled`。规范原文的关键句是「multiply its flex shrink factor by its **inner** flex base size, and note this as its scaled flex shrink factor」。收缩结果会被 min/max 夹住；被夹住的 item 冻结，剩余空间在下一轮重新分给未冻结项，直到没有可分的空间或全部冻结。以下例题先假设 min-content 不构成约束，例 7 专门演示触底后的冻结。

**例 4：shrink 相同，收缩量与 base 成正比。** 容器 500px，basis 400/200，shrink 都是 1：

| item | base | scaled = 1 × base | 分摊比例 | 收缩量 | 结果 |
| --- | --- | --- | --- | --- | --- |
| A | 400 | 400 | 400/600 | 100 × 2/3 ≈ 66.67 | 333.33 |
| B | 200 | 200 | 200/600 | 100 × 1/3 ≈ 33.33 | 166.67 |

宽的本就占更多权重，所以缩得更多——这是「按比例」的正常表现。

**例 5：base 相同，shrink 不同。** 容器 400px，basis 300/300，shrink 1/2：

| item | base | scaled | 比例 | 收缩量 | 结果 |
| --- | --- | --- | --- | --- | --- |
| A | 300 | 300 | 1/3 | 200 × 1/3 ≈ 66.67 | 233.33 |
| B | 300 | 600 | 2/3 | 200 × 2/3 ≈ 133.33 | 166.67 |

同样的初始宽度，shrink 2 的 B 缩得是 A 的两倍。**shrink 不是「最终比例」，是「让步权重」。**

**例 6：窄的反而缩得多。** 容器 200px，basis 200/100，shrink 1/4：

| item | base | scaled | 比例 | 收缩量 | 结果 |
| --- | --- | --- | --- | --- | --- |
| A | 200 | 200 | 1/3 | 100 × 1/3 ≈ 33.33 | 166.67 |
| B | 100 | 400 | 2/3 | 100 × 2/3 ≈ 66.67 | 33.33 |

B 只有 A 一半宽，却承担了 2/3 的收缩量——因为 `4 × 100 > 1 × 200`。这就是「宽的不一定缩得多」的完整答案：**比较的是 `shrink × base`，不是 base 本身**。

**例 7：min 地板与冻结循环。** 容器 500px，A base 400 / shrink 1 / `min-width: 350px`，B base 200 / shrink 1 / `min-width: 100px`。负剩余 100px：

| 轮次 | 未冻结项 | 剩余空间 | 计算 | clamp 结果 | 违规 | 冻结 |
| --- | --- | --- | --- | --- | --- | --- |
| 第 1 轮 | A、B | −100 | A −66.67 → 333.33；B −33.33 → 166.67 | A 350；B 166.67 | A 触发 min（+16.67） | A |
| 第 2 轮 | B | 500 − (350 + 200) = −50 | B −50 → 150 | 150 | 无 | B |

最终 A = 350、B = 150，总和正好 500。A 触底后不再让步，原本由 A 承担的 16.67px 转嫁给 B——这是「冻结循环」的意义：**min-content 不是让整体停下来，而是把溢出转嫁给还能缩的人，直到所有人都到地板，最后整体溢出。**

**边界与代价**：
- 收缩不会低于 min（自动最小尺寸/min-content 或显式 `min-width`）；
- padding/border 不参与收缩，content box 可以压到 0，但外框不会小于 padding + border；
- `flex-shrink: 0` 的 item 完全不让步，溢出全部由别人承担；别人也到地板时整体溢出；
- `flex-shrink` 的默认值是 1——很多人以为默认「不缩」，于是奇怪「我只写了 width，侧栏怎么被压扁了」。

**实践/追问**：「左边 200px 的侧栏被压扁」的标准修法是 `flex: 0 0 200px`（grow 0、shrink 0、basis 200px）；只写 `width: 200px` 时 shrink 默认为 1，照样会被压缩。

### 3.8 flex 简写：必须背下来的展开

**结论**：`flex` 的单值语义分流——数字 → grow（basis 变 0%）；长度/百分比 → basis（grow 变 1）；关键字 `none/auto/initial` 各有固定展开。

| 声明 | 等价于 | grow | shrink | basis | 记忆 |
| --- | --- | --- | --- | --- | --- |
| `flex: initial` | `0 1 auto` | 0 | 1 | auto | 默认值：可缩不长 |
| `flex: auto` | `1 1 auto` | 1 | 1 | auto | 内容优先，富余再长 |
| `flex: none` | `0 0 auto` | 0 | 0 | auto | 固定尺寸，不参与弹性 |
| `flex: 1` | `1 1 0%` | 1 | 1 | 0% | 等分神器 |
| `flex: 2` | `2 1 0%` | 2 | 1 | 0% | 按 2:1 分剩余 |
| `flex: 1 1 auto` | `1 1 auto` | 1 | 1 | auto | 与 `flex: auto` 相同 |
| `flex: 1 0 200px` | `1 0 200px` | 1 | 0 | 200px | 可长不可缩 |
| `flex: 1 30px` | `1 1 30px` | 1 | 1 | 30px | 两值：grow + basis |
| `flex: 2 2` | `2 2 0%` | 2 | 2 | 0% | 两值：grow + shrink |

三个细节：
- **单值 `0`**：`flex: 0` 是 `0 1 0%`（可缩不可长），不是 `flex: none`；
- **简写会重置未写分量**：`flex: 1` 会把 basis 设为 0%，覆盖之前单独写的 `flex-basis`；
- **`0%` 与 `0`**：规范与 MDN 都把 `flex: <number>` 展开为 `<number> 1 0%`（`flex: 1` 即 `1 1 0%`）；`flex: 1 1 0`（无单位零）是作者显式写长度 0 的变体，用于主轴尺寸不确定时避免百分比 basis 退回 content，两者计算值通常相同，以实测为准。

**边界与代价**：`flex: 1` 的 basis 是百分比，在 `height: auto` 的纵向 flex 里可能退回 content，导致「等分高度失效」；`flex: 1 1 0` 更「硬」。反过来，`flex: 1 1 auto` 在内容很长时 base 可能是 max-content（整段不换行的宽度），比想象中大得多。

**实践/追问**：「`flex: 1` 和 `flex: 1 1 auto` 什么时候看起来一样？」——内容等宽时；若内容不可压缩、min-content 恰好等于内容宽，也可能看起来一样。内容不等宽且容器有富余时差异最明显（例 3）。面试里能说出「差在 basis 是 0 还是 auto」就够，能补一句「auto 会退回 max-content」是加分项。

### 3.9 边界：算法的五个反直觉点

1. **先 clamp 再分配**：hypothetical 已经含 min/max，分配结果还会再 clamp 一次，并冻结违规项循环。
2. **grow 分的是剩余空间**：不是总宽，basis 的差异会被保留。
3. **Σgrow < 1 会留白**：只分走相应比例，剩下交给 `justify-content`。
4. **百分比 basis 与 gap 会在分行阶段打架**：分行不收缩，先换行再说。
5. **浮点与亚像素**：三等分、百分比拼接常出现 0.5px 级误差，像素级设计要用 grid 或显式 `calc`。

---

## 4. 最小尺寸陷阱

### 4.1 automatic minimum size 的规范定义

**结论**：flex item 的 `min-width/min-height` 初始值是 `auto`，它在 flex 布局里解析为**自动最小尺寸**；主轴 `overflow` 不是滚动容器（`visible`/`clip`）时等于 content-based minimum size，**常见情况下就是 min-content**；主轴是滚动容器（`auto`/`scroll`/`hidden`）时为 0。

**机制（§4.5）**：
- 规范的口径：`auto` 在主轴 overflow 不建立滚动容器的 flex item 上指定自动最小尺寸（Level 1 早期措辞是「overflow 为 visible」，最新 ED 改为「non-scrollable」）；该尺寸取 content-based minimum size。
- content-based minimum size 由三个「建议值」合成：
  - **content size suggestion**：主轴 min-content 尺寸（有 `aspect-ratio` 时按确定的交叉轴 min/max 尺寸换算并夹住）；
  - **specified size suggestion**：主轴 preferred size（`width`/`height`）确定时取它；
  - **transferred size suggestion**：有 `aspect-ratio` 且交叉轴尺寸确定时，按比例换算出的主轴尺寸；
  - 组合规则是三分支（§4.5，定义已移交 CSS Sizing 3）：
    1. 有 specified size suggestion → `min(specified, content)`；
    2. 没有 specified、且**仅替换元素**有 transferred size suggestion → `min(transferred, content)`；
    3. 其余情况 → `content`；
    最后再被确定的 max 主轴尺寸夹住。注意：非替换元素根本不使用 transferred；替换元素只要有 specified 也走第 1 支。所以无 specified 时取 content，有 specified 时取 `min(content, specified)`——「未设 width 时等于 min-content」即由此而来。
- 因此「`min-width: auto` = min-content」是**常见场景的简化**：未设 width 时成立；设了 `width: 300px` 时，自动最小尺寸最多 300px。

**边界与代价**：这条规则是为「防止内容被压没」设计的，代价是**长内容永远撑破容器**；它只作用于主轴，且只在主轴 overflow 不建立滚动容器时生效。MDN 对 `min-width: auto` 的表述也是「flex/grid item 取指定的建议尺寸、转移尺寸，否则用 min-content；滚动容器则为 0」。规范最新 ED 把该定义移交给 CSS Sizing 3，并用「non-scrollable」描述生效条件：`hidden`/`auto`/`scroll` 属于滚动容器，自动最小尺寸为 0；`clip` 不是滚动容器，按现行规范自动最小尺寸仍是 content-based、不归零。旧实现可能按「非 visible 即 0」处理，细节以规范与 MDN 为准，必要时用目标浏览器实测。

**实践/追问**：面试标准答法：`min-width: auto` 在 flex item 上不是 0，而是 min-content（更准确：content-based minimum size），所以 `flex: 1` 不能把长单词压下去；要么 `min-width: 0`，要么让主轴 overflow 成为滚动容器（如 `overflow: hidden`）。

### 4.2 几个典型「撑破」现场

| 元素 | min-content 是什么 | 现象 | 修复 |
| --- | --- | --- | --- |
| 长英文单词 / URL | 最长不可断词 | 卡片被撑宽、省略号不出现 | `min-width: 0` + `overflow-wrap: anywhere` |
| `input` / `textarea` | 默认 `size` 对应的固有宽度 | 搜索框把工具栏顶出去 | `min-width: 0; width: 100%` |
| `table` | 各列最小宽度之和 | 三栏中间列被表格撑破 | 包裹层 `min-width: 0` + `overflow: auto` |
| `pre` / `code` | 最长行 | 代码块横向溢出 | `overflow: auto` |
| `img` | 固有宽度 / 比例 | 图片不缩、撑破卡片 | `min-width: 0; max-width: 100%; height: auto` |

**机制**：这些元素的 min-content 进入 hypothetical size，grow/shrink 算出的 target 被 min 夹住——**分配算出来更小，实际却停在 min-content**。所以「公式没错，结果不对」不是浏览器 bug，而是第 3 步的 clamp 在起作用。

**边界与代价**：`min-width: 0` 只是解除约束，不会让内容变得可换行；长单词仍然需要 `overflow-wrap: anywhere` / `word-break: break-word` 才能视觉上折行，否则只是溢出（被裁剪或重叠）。

### 4.3 min-width: 0 vs overflow: hidden vs overflow: clip

**结论**：`min-width: 0` 与 `overflow: hidden` 都能解除「自动最小尺寸」的约束，区别在**是否裁剪、是否成为滚动容器**；`overflow: clip` 只能裁剪，**不会**解除自动最小尺寸——按现行规范它仍取 content-based minimum size，必须再写 `min-width: 0` 才能让 item 缩下去。

| 手段 | 解除自动最小尺寸 | 裁剪内容 | 滚动容器 | 副作用 | 适用 |
| --- | --- | --- | --- | --- | --- |
| `min-width: 0` | 是（显式 0） | 否 | 否 | 内容可能视觉溢出/重叠 | 内容自己能处理溢出（内部有 ellipsis、图片限宽） |
| `overflow: hidden` | 是（滚动容器，自动最小尺寸为 0） | 是 | 是（可编程滚动） | 裁掉阴影、焦点环、下拉菜单；影响 `sticky` 的滚动祖先 | 省略号、纯裁切 |
| `overflow: clip` | **否**（非滚动容器，仍取 content-based） | 是 | 否 | 无滚动条、无 `scrollTop`；兼容性较新；不能单独解决收缩 | 纯裁切；裁切 + 另写 `min-width: 0` |
| `min-width: 0` + `overflow: hidden` | 是 | 是 | 是 | 同上，但约束来源明确 | 推荐组合 |

**机制**：Level 1 早期文本的措辞是「主轴 overflow 为 visible 时取 content-based minimum size，否则为 0」；最新 ED 改用 CSS Sizing 3 的「non-scrollable」条件——`visible` 与 `clip` 都不是滚动容器，仍取 content-based；`hidden`/`auto`/`scroll` 建立滚动容器，自动最小尺寸为 0。因此 `overflow: hidden` 能替代 `min-width: 0`，`overflow: clip` 不能。旧实现可能按「非 visible 即 0」处理 clip，新旧口径不一致时以目标浏览器实测为准。

**省略号的最小完整写法**：

```css
.row { display: flex; align-items: center; gap: 8px; }
.row .title {
  flex: 0 1 auto;     /* 允许收缩 */
  min-width: 0;        /* 解除 min-content 下限 */
  overflow: hidden;    /* 裁剪 + 让 text-overflow 生效 */
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

**边界与代价**：如果 flex item 本身就有 `overflow: hidden`，单层场景下不加 `min-width: 0` 也能出省略号；但多一层 wrapper 时，`min-width` 必须加在**真正参与 flex 收缩的那一层**——加在内层 `span` 上无效，因为外层 item 仍被 min-content 顶住。

**实践/追问**：「省略号必须 `min-width: 0` 吗？」准确答案是：**需要某个机制把自动最小尺寸归零**，`min-width: 0` 或 `overflow: hidden` 都行；但工程上推荐 `min-width: 0` 显式表达意图，`overflow: hidden` 负责裁剪，各司其职。

### 4.4 min-height: auto：纵向 flex 的对应问题

**结论**：`flex-direction: column` 时，子项的自动最小尺寸作用于**高度**；内容多高，item 就至少多高，于是 `flex: 1` 的滚动区不会滚动，而是把整页撑高。

**机制**：与 4.1 同构，只是轴换了；`overflow: auto` 的滚动容器自动最小尺寸为 0，所以给滚动区自己加 `overflow: auto` 也能修，但显式 `min-height: 0` 语义更清楚。

```css
.shell { display: flex; flex-direction: column; height: 100dvh; }
.shell > header,
.shell > footer { flex: none; }
.shell > .body {
  flex: 1;
  min-height: 0;      /* 关键：允许被压缩到内容高度以下 */
  overflow: auto;
}
```

**边界与代价**：外部容器高度必须确定（`height: 100vh/100dvh` 或父级有确定高度），否则 `flex: 1` 没有可分配空间；`min-height: 0` 只加在需要收缩的滚动区 `.body` 上，而不是外层 `.shell` 上。

**实践/追问**：「column flex 里 `overflow: auto` 不滚动」的根因就是 `min-height: auto`；这是移动端整页滚动、后台管理布局的最高频 bug。

### 4.5 「flex: 1 还是溢出」完整排查

按「约束从哪来」排序，先查最小尺寸，再查盒模型，最后查祖先：

| # | 排查点 | 症状 | 修复 |
| --- | --- | --- | --- |
| 1 | 文本/长单词 | 卡片被撑宽、省略号不出现 | `min-width: 0` + `overflow-wrap: anywhere` |
| 2 | `input` | 输入框宽度不吃 `flex: 1` | `min-width: 0; width: 100%` |
| 3 | `table` / `pre` | 中间列被内容撑破 | 包裹层 `min-width: 0; overflow: auto` |
| 4 | 图片 | 图片保持固有宽度 | `min-width: 0; max-width: 100%; height: auto` |
| 5 | 纵向滚动区 | 整页被撑高、内部不滚 | `min-height: 0` |
| 6 | padding/border + `content-box` | `flex: 1` 三项总宽超出 | `box-sizing: border-box` |
| 7 | 百分比 basis + gap | 期望三列却换行 | `flex-basis: 0` 或 `calc((100% - gaps) / n)` |
| 8 | `flex: none` / `shrink: 0` | 子项完全不缩 | 改成 `flex: 0 1 auto` |
| 9 | 多层嵌套 flex | 内层解除了、外层仍溢出 | 每一层参与收缩的 item 都要 `min-width: 0` |

**机制**：前 5 条是「min 约束」，第 6 条是「盒模型」，第 7 条是「分行阶段的算术」，后 2 条是「显式禁止收缩」与「嵌套传播」。按这个顺序查，基本不会漏。

**边界与代价**：`min-width: 0` 是「允许溢出」，不是「保证不溢出」；如果内容本身不可断行又没有滚动容器，最终仍会视觉溢出。工程上要同时决定「裁掉」还是「滚动」。

### 4.6 实践：搜索框与三栏中间列

```css
.search { display: flex; gap: 8px; }
.search input { flex: 1; min-width: 0; }   /* 不写 min-width: 0，input 的固有宽度会顶住 */

.layout { display: flex; gap: 16px; }
.layout .main { flex: 1 1 0; min-width: 0; }  /* 中间列允许被压缩 */
```

**追问**：为什么 `width: 0` 不解决问题？因为 `min-width: auto` 的优先级在计算上「压过」width 的结果——used size 会被 min 抬回去。只有 `min-width` 本身（或让主轴 overflow 成为滚动容器，如 `overflow: hidden`）能改变这个下限。

---

## 5. 常见布局与边界

### 5.1 左右固定、中间自适应（三栏）

```html
<div class="layout">
  <aside class="side">左栏 200px</aside>
  <main class="main">中间自适应</main>
  <aside class="side right">右栏 240px</aside>
</div>
```

```css
.layout { display: flex; gap: 16px; }
.side { flex: 0 0 200px; }        /* 不长大、不缩小、基准 200px */
.side.right { flex-basis: 240px; } /* 只改基准，grow/shrink 继承 */
.main { flex: 1 1 0; min-width: 0; } /* 从 0 开始吃掉全部剩余空间 */
```

**结论**：左右用 `flex: 0 0 <width>` 锁死，中间用 `flex: 1 1 0` + `min-width: 0`。

**机制**：`flex: 0 0 200px` 同时关闭 grow 与 shrink，侧栏既不会被拉宽也不会被压扁；中间列 basis 为 0，所有剩余空间都归它，`min-width: 0` 防止内容把列顶宽。

**边界与代价**：只写 `width: 200px` 的侧栏会被压缩（shrink 默认 1）；`flex: 1` 的中间列遇到长表格/长单词仍会溢出（第 4 章）；`gap` 会计入总宽，三栏加两个 gap 要留够空间。窄屏时用媒体查询把 `flex-direction` 改成 `column`，并把侧栏 `flex-basis: auto`。

**实践/追问**：这是「圣杯布局」的 flex 版；与 grid 版相比，flex 版更简单，但中间列不能自动与页头页脚对齐列宽（需要 grid/subgrid，见 [Grid 布局与 Subgrid](grid-layout-and-subgrid.md)）。

### 5.2 等分

| 写法 | 结果 | 适用 |
| --- | --- | --- |
| `flex: 1` | 严格等分（basis 0，忽略内容宽度） | 等宽按钮、等分栏 |
| `flex: 1 1 0` | 同上，语义更「硬」 | 主轴尺寸不确定的容器 |
| `flex: 1 1 auto` | 内容多的更宽 | 内容驱动、希望保留自然宽度 |
| `width: calc(100% / 3)` | 等分但不受 flex 分配保护 | 需要精确百分比时 |
| `flex: 1` + `gap: 16px` | 每份 = (容器 − gap 总和) / n | 现代写法，推荐 |

**边界**：`flex: 1` 等分的前提是每项 min-content 不超过分到的宽度；否则会被 min 地板顶破，表现为「有的宽有的窄」。等分按钮里放长文案时，配合 `min-width: 0` 与省略号。

### 5.3 最后一行左对齐

**结论**：flex 没有「列」的概念，每一行独立分配，所以最后一行要么被 grow 拉宽，要么被 `space-between` 拉开——**它无法自动与上面的列对齐**。

三种方案：

| 方案 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| 固定 basis + `wrap` | `flex: 0 0 calc((100% - (n-1)*gap)/n)` | 纯 flex，最后一行自然左对齐 | 需要按断点改 n；除不尽有亚像素 |
| 占位元素 | 伪元素或 JS 补空 item，凑满 n 个 | 不改业务 DOM（伪元素） | 一个伪元素只能补一个空位；缺两个要补两个 |
| grid | `grid-template-columns: repeat(3, 1fr)` | 天生按列对齐，最后一行自然左对齐且不拉伸 | 需要二维思维，列数变化要改模板 |

**机制**：方案一让 item 不 grow，剩余空间留在行尾，`justify-content: flex-start` 保证靠左；方案二用固定宽度的空 item 占住缺失的列；方案三由轨道系统保证「列」的存在，item 不会被拉出列宽。

**边界与代价**：`flex: 1` + `wrap` 的卡片墙，最后一行不满时一定会被拉宽——这不是 bug，是「每行独立分配」的必然结果。要「最后一行左对齐」的卡片墙，grid 是正解（第 6 章）。

### 5.4 垂直居中与等高列

```css
/* 单行内容双向居中 */
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 240px;
}

/* 等高列：默认 stretch，无需 height: 100% */
.columns { display: flex; gap: 16px; }
.columns > * { flex: 1; }
```

**结论**：双向居中必须同时写 `justify-content` 与 `align-items`（`place-*` 在 flex 里只解决一半，见 2.9）；等高列靠默认的 `align-items: stretch`。

**边界**：`center` 在内容溢出时会两端裁切；等高列只保证「外框等高」，内部内容不会自动均分，需要子项自己用纵向 flex。

**实践/追问**：垂直居中的其他方案（`margin: auto`、grid 的 `place-items: center`、绝对定位 + transform）对比见 [经典布局与居中方案全解](classic-layouts-and-centering.md)。

### 5.5 sticky footer

| 方案 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| 页面列 flex | `.page { min-height: 100vh; display: flex; flex-direction: column }`，内容 `flex: 1` | 语义清晰、无固定高度依赖 | 需要包一层页面容器 |
| footer `margin-top: auto` | 页脚在列 flex 里加 `margin-top: auto` | 少一个 `flex: 1` | 中间内容区不参与「撑满」，调试时不易看出 |
| 绝对定位 / fixed | `position: fixed; bottom: 0` | 始终可见 | 遮挡内容，不是「粘底」而是「悬浮」 |

**结论**：首选「页面列 flex + 内容 `flex: 1`」，它把「剩余空间给主内容」表达得最直接。

```css
.page { min-height: 100dvh; display: flex; flex-direction: column; }
.page > main { flex: 1; }          /* 撑满剩余高度，把 footer 推到底 */
.page > footer { flex: none; }
```

**边界**：`min-height` 而不是 `height`，否则内容超出时页面不能滚动；`100dvh` 处理移动端地址栏，老浏览器回退 `100vh`。

### 5.6 卡片等高 + footer 贴底

```css
.cards { display: flex; flex-wrap: wrap; gap: 16px; align-items: stretch; }
.card {
  flex: 0 0 calc((100% - 32px) / 3);  /* 三列，gap 16 × 2 */
  display: flex;                       /* 卡片自身也是 flex 容器 */
  flex-direction: column;
}
.card .body { flex: 1; }               /* 撑开中部 */
.card .foot { margin-top: 12px; }
```

**结论**：外层 stretch 负责「卡片等高」，卡片内部纵向 flex + 中部 `flex: 1` 负责「footer 贴底」，两层各管一件事。

**边界**：卡片内 `flex: 1` 的中部如果内容过长，仍会被 min-height:auto 顶高；需要内部滚动时加 `min-height: 0; overflow: auto`。三列宽度用 `calc` 时，`gap` 必须算进去，否则最后一行会换行（3.4）。

### 5.7 绝对定位子项

**结论**：`position: absolute` 的子项不是 flex item，不占位、不参与 gap；它的静态位置按「假设它是唯一的 flex item」计算——所以容器的 `justify-content`/`align-items` 会影响未设 inset 的绝对定位子项。

**机制**：绝对定位子项的包含块是最近的定位祖先；flex 容器默认不是包含块，要加 `position: relative`。一旦设了 `inset: 0`，静态位置不再起作用，改由偏移量定位。

```css
.card { position: relative; display: flex; }
.badge { position: absolute; top: 8px; right: 8px; }   /* 不占 flex 位 */
```

**边界与代价**：`inset: 0` + `margin: auto` 可在容器内双向居中（不依赖 flex 对齐）；绝对定位子项不参与 `order`、`gap` 与剩余空间分配，也不会被 stretch。

**实践/追问**：角标、关闭按钮、装饰性 overlay 用绝对定位；不要为了一个角标给容器加多余 item，破坏 flex 分配。

### 5.8 z-index 与绘制顺序

**结论**：flex item 无需 `position` 即可使用 `z-index`；非 auto 的 `z-index` 创建层叠上下文。绘制顺序默认按 order-modified document order。

**机制**：这是 flex/grid item 与普通流盒子的又一处差异——普通 `div` 的 `z-index` 需要定位才生效，flex item 不需要。

**边界与代价**：负 margin 重叠的卡片、绝对定位 overlay 的层级要显式管理；`z-index` 只在同一层叠上下文内比较，父级创建了新上下文时，子级的 `9999` 也跳不出去。

### 5.9 表格、图片与 aspect-ratio

| 场景 | 问题 | 修复 |
| --- | --- | --- |
| 表格 | 表格 min-content 很大，撑破 flex 列 | 包裹层 `min-width: 0; overflow: auto`；必要时 `table-layout: fixed` |
| 图片 | 默认被 stretch 拉伸变形 / 不缩 | `align-items: center` 或 `align-self: start`；`max-width: 100%; height: auto`；`object-fit: cover` |
| 比例盒子 | 默认 stretch 让 `aspect-ratio` 失效 | `align-self: flex-start`，或给交叉轴显式尺寸 |
| 替换元素 | 自动最小尺寸取固有尺寸 | `min-width: 0` 才允许缩小 |

**机制**：`aspect-ratio` 只在「一个轴确定、另一个轴 auto」时推另一个轴；flex 的 stretch 会把交叉轴直接定成行高，比例就没有发挥空间。行方向 `flex: 1` + `aspect-ratio: 1` 理论上得到正方形，但前提是交叉轴不被 stretch（实测为准）。

**实践/追问**：图片在 flex 行里「不缩」是 4.2 的替换元素版本：min-content = 固有宽度；`min-width: 0` 是通用解。

### 5.10 性能与浏览器差异

- **布局成本**：flex 本身很轻，但 `flex-basis: auto` / min-content 需要读取内容的内在尺寸，深层嵌套 + 百分比尺寸更容易触发额外的布局测量；长列表可配合 `contain: content`、`content-visibility: auto`。
- **动画**：动画 `flex-grow`、`flex-basis`、`width` 每帧都会触发布局；位移与透明度用 `transform`/`opacity`。
- **gap 历史**：Firefox 63 / Chrome 84 / Safari 14.1 才支持 flex gap；更老的环境仍需 margin hack。
- **旧 Safari**：早期版本对 `flex-basis` 的百分比与列方向支持不完整，需要 `-webkit-` 前缀；现代版本已修复，遇到古董环境以 caniuse 为准。
- **IE11**：需要 `-ms-` 前缀，且 `flex` 简写有已知缺陷；不在 2026 基线内，维护老项目时单独验证。

### 5.11 可直接运行示例

把下面内容保存为 `flex-demo.html` 直接打开，包含导航、三栏、卡片墙与 sticky footer：

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Flexbox 三栏 + 导航 + 卡片</title>
<style>
  * { box-sizing: border-box; }
  body { margin: 0; font: 15px/1.6 system-ui, -apple-system, "PingFang SC", sans-serif;
         color: #1f2937; background: #f6f7f9; }

  /* 1) 页面骨架：纵向 flex + sticky footer */
  .page { min-height: 100vh; min-height: 100dvh; display: flex; flex-direction: column; }

  /* 2) 导航：品牌、链接、右侧按钮 */
  .nav { display: flex; align-items: center; gap: 24px; padding: 12px 20px;
         background: #fff; border-bottom: 1px solid #e5e7eb; }
  .nav .brand { font-weight: 700; text-decoration: none; color: inherit; }
  .nav .links { display: flex; gap: 16px; margin: 0; padding: 0; list-style: none; }
  .nav .links a { color: #4b5563; text-decoration: none; }
  .nav .cta { margin-left: auto; }          /* 吸收剩余空间，把按钮推到最右 */

  /* 3) 三栏：左右固定、中间自适应 */
  .layout { flex: 1; display: flex; gap: 16px; padding: 16px; min-height: 0; }
  .side { flex: 0 0 200px; background: #fff; border-radius: 8px; padding: 12px; }
  .side.right { flex-basis: 240px; }
  .main { flex: 1 1 0; min-width: 0; background: #fff; border-radius: 8px; padding: 16px; }

  /* 4) 卡片：等高、footer 贴底、换行后仍左对齐 */
  .cards { display: flex; flex-wrap: wrap; gap: 12px; }
  .card { flex: 0 0 calc((100% - 24px) / 3); display: flex; flex-direction: column;
          background: #f9fafb; border: 1px solid #e5e7eb; border-radius: 8px; padding: 12px; }
  .card .body { flex: 1; }
  .card .foot { margin-top: 12px; color: #6b7280; font-size: 13px; }

  /* 5) 省略号：min-width: 0 必须加在参与收缩的 flex item 上 */
  .main .row { display: flex; align-items: center; gap: 8px; }
  .main .row .tag { flex: none; font-size: 12px; color: #6b7280; }
  .ellipsis { flex: 1 1 auto; min-width: 0; overflow: hidden;
              white-space: nowrap; text-overflow: ellipsis; }

  @media (max-width: 720px) {
    .layout { flex-direction: column; }
    .side, .side.right { flex-basis: auto; }
    .card { flex-basis: calc((100% - 12px) / 2); }
  }
</style>
</head>
<body>
<div class="page">
  <nav class="nav">
    <a class="brand" href="#">Acme</a>
    <ul class="links">
      <li><a href="#">产品</a></li>
      <li><a href="#">文档</a></li>
      <li><a href="#">定价</a></li>
    </ul>
    <button class="cta">登录</button>
  </nav>

  <div class="layout">
    <aside class="side">左栏 200px</aside>
    <main class="main">
      <h2>中间自适应</h2>
      <div class="row">
        <span class="tag">README</span>
        <p class="ellipsis">这是一段很长的文本，用来验证省略号：Flexbox 的自动最小尺寸是 min-content，不写 min-width: 0 就不会出现省略号。</p>
      </div>
      <div class="cards">
        <article class="card"><h3>卡片 A</h3><div class="body">内容高度不同</div><div class="foot">等高由 stretch 保证</div></article>
        <article class="card"><h3>卡片 B</h3><div class="body">内容<br>更多<br>行</div><div class="foot">footer 贴底</div></article>
        <article class="card"><h3>卡片 C</h3><div class="body">短</div><div class="foot">最后一行仍左对齐</div></article>
        <article class="card"><h3>卡片 D</h3><div class="body">第二行</div><div class="foot">flex 换行</div></article>
      </div>
    </main>
    <aside class="side right">右栏 240px</aside>
  </div>

  <footer style="padding: 12px 20px; color: #6b7280;">
    sticky footer：.layout 的 flex: 1 把 footer 压到底部
  </footer>
</div>
</body>
</html>
```

下面这个「拉伸容器」小实验可以直接观察 grow/shrink：拖动右下角改变宽度，三个 item 的分配会实时变化。

```html
<!doctype html>
<html lang="zh-CN">
<head><meta charset="utf-8">
<style>
  .stage { display: flex; gap: 8px; width: 640px; min-width: 240px; resize: horizontal;
           overflow: auto; border: 2px dashed #9ca3af; padding: 8px; }
  .stage > div { padding: 12px; border-radius: 6px; color: #fff; }
  .a { flex: 1; background: #2563eb; }
  .b { flex: 1 1 auto; background: #059669; }
  .c { flex: 2 1 0; background: #d97706; }
</style></head>
<body>
  <div class="stage">
    <div class="a">flex: 1</div>
    <div class="b">flex: 1 1 auto，内容比较长一些</div>
    <div class="c">flex: 2 1 0</div>
  </div>
</body>
</html>
```

---

## 6. 选型：什么时候用 flex，什么时候换 grid

### 6.1 一维 vs 二维

**结论**：flex 是**一维**分配器（一行或一列），grid 是**二维**定位器（行与列同时定义）。需要「行列同时对齐」时，flex 要么靠嵌套、要么靠 `calc` 硬算，最终都会碰到「最后一行/最后一列」的问题。

| 维度 | Flexbox | Grid |
| --- | --- | --- |
| 维度 | 一维（主轴 + 交叉轴） | 二维（行轨道 + 列轨道） |
| 尺寸来源 | 内容驱动（basis auto） | 布局驱动（track 定义） |
| 剩余空间 | grow/shrink 分给 item | 轨道 `fr` 分配 |
| 换行 | 每行独立，最后一行难对齐 | 天然网格，最后一行按列对齐 |
| 对齐能力 | 单轴强、跨行弱 | 行列同时、支持 `subgrid` 继承 |
| 典型场景 | 导航、工具栏、表单行、卡片内部、居中 | 页面骨架、卡片墙、仪表盘、圣杯布局 |

### 6.2 内容驱动 vs 布局驱动

**结论**：flex 适合「不知道有几个、内容多宽就多宽」的场景；grid 适合「先定义好格子，再往里放」的场景。

- 内容驱动：按钮组、标签、面包屑、消息气泡、工具栏——数量与宽度都由内容决定，flex 的 `auto` basis 正合适。
- 布局驱动：后台的侧栏 + 主区、商品卡片墙、报表九宫格——列宽与列数由设计决定，grid 的 `repeat()`/`minmax()` 更直接。

### 6.3 组件级与页面级的分工

| 层级 | 推荐 | 理由 |
| --- | --- | --- |
| 页面骨架（header/sidebar/main/footer） | grid 或「列 flex + 内容 flex」 | 需要行列关系；sticky footer 用列 flex 足够 |
| 卡片墙 / 图库 | grid（`repeat(auto-fill, minmax(240px, 1fr))`） | 列数与最后一行对齐都由轨道保证 |
| 导航 / 工具栏 / 按钮组 | flex | 一维、内容驱动、数量不定 |
| 表单行（label + input + 按钮） | flex | 单行对齐 + `min-width: 0` |
| 卡片内部（头/身/脚） | 纵向 flex | 一段内容撑开、footer 贴底 |
| 需要跨卡片对齐列宽 | grid + subgrid | 详见 [Grid 布局与 Subgrid](grid-layout-and-subgrid.md) |

### 6.4 混合用法

最常见也最稳的结构是「**grid 管页面，flex 管组件**」：

```css
.page { display: grid; grid-template-columns: 240px 1fr; grid-template-rows: auto 1fr auto; }
.page > .toolbar { display: flex; align-items: center; gap: 12px; }
.page > .cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 16px; }
```

**边界**：不要为了「统一技术栈」把二维布局硬塞进 flex 嵌套——三层 flex 嵌套换来的「伪网格」在换行、对齐、可维护性上都会输给一层 grid。

### 6.5 决策表

| 需求 | 推荐 | 备注 |
| --- | --- | --- |
| 一行内若干元素分配宽度 | flex | `flex: 1` / `flex: 0 0 auto` |
| 元素换行且最后一行要左对齐 | grid | flex 最后一行不满时会被拉宽或拉开 |
| 未知数量的标签流式排列 | flex + wrap | 标签宽度内容驱动 |
| 固定列数的卡片墙 | grid | `repeat(3, 1fr)` 或 `auto-fill + minmax` |
| 单轴居中 | flex | `justify-content/align-items` |
| 二维居中 + 覆盖层 | grid | `place-items: center` 一次搞定 |
| 表格化数据对齐 | grid 或 table | flex 不适合列对齐 |
| 组件内部头/身/脚 | 纵向 flex | `flex: 1` 撑中部 |

**一句话**：**flex 是「把一行/一列分好」，grid 是「把一张网画好」**；页面骨架与卡片墙优先 grid，组件内部与单轴对齐优先 flex。

---

## 7. 高频追问集

**Q1：`flex: 1` 展开成什么？和 `flex: auto` 的区别？**
期望答案：`flex: 1` = `1 1 0%`（grow 1、shrink 1、basis 0%），从零基准等分剩余空间；`flex: auto` = `1 1 auto`，basis 取内容（约 max-content），保留内容宽度后再均分富余。内容不等宽时，前者等宽、后者「内容多的更宽」。注意 `flex: 1` 的 basis 是百分比，在主轴尺寸不确定的容器里可能退回 content。

**Q2：flex-grow 是按容器总宽的比例分，还是按剩余空间分？**
期望答案：按**剩余空间**分。`target = base + 剩余 × grow / Σgrow`。容器 900、basis 100/200/300、grow 都是 1 时，各加 100，结果 200/300/400；如果按总宽比例分，结果会完全不同。grow 只决定增量比例，不抹平 base 差异。

**Q3：flex-shrink 的公式是什么？为什么宽的不一定缩得多？**
期望答案：`scaled shrink factor = flex-shrink × inner flex base size`，按这个权重分摊负剩余空间：`target = base − |负剩余| × scaled / Σscaled`。比较的是 `shrink × base`，不是 base 本身；窄元素若 shrink 很大（如 4 × 100 > 1 × 200），会承担更多收缩。收缩到 min-content 后冻结，剩余溢出转嫁给别人（3.7 例 7）。

**Q4：`min-width: auto` 在 flex item 上是什么？为什么 `flex: 1` 还会溢出？**
期望答案：flex item 的 `min-width` 初始值是 `auto`，主轴 overflow 不建立滚动容器时解析为 content-based minimum size，常见情况就是 min-content（有确定 width 时被它封顶；仅替换元素且交叉轴确定时，aspect-ratio 才参与换算）。`flex: 1` 只把 basis 设为 0，不改变 min；长单词/输入框/表格的 min-content 把 used size 顶住，所以仍然溢出。解法是 `min-width: 0`（或让主轴 overflow 成为滚动容器，如 `overflow: hidden`）。

**Q5：`min-width: 0` 和 `overflow: hidden` 有什么区别？省略号用哪个？**
期望答案：两者都能把自动最小尺寸归零；`min-width: 0` 只解除约束、不裁剪，`overflow: hidden` 还裁剪并成为滚动容器。省略号需要「自动最小尺寸归零 + 裁剪 + nowrap + `text-overflow: ellipsis`」，推荐在 flex item 上写 `min-width: 0`，在文本元素上写 `overflow: hidden`；单层时 `overflow: hidden` 可以替代 `min-width: 0`，多层 wrapper 时 `min-width: 0` 必须加在真正收缩的那一层。

**Q6：`align-items` 和 `align-content` 的区别？为什么单行 `align-content` 无效？**
期望答案：`align-items` 管每个 item 在所在行交叉轴上的位置，单行多行都生效；`align-content` 管多条 flex line 之间在交叉轴上的分布，只在多行（wrap 且 ≥2 行）时生效。单行容器只有一条 line，没有「行间」可分配，所以无效——垂直居中单行内容要用 `align-items`。

**Q7：`margin: auto` 为什么能居中？和 `justify-content` 同时写会怎样？**
期望答案：flex 会先把正的剩余空间分给 auto margin；四边 auto 就两个方向都居中，单边 auto 就把 item 推到另一端。存在 auto margin 时，该方向的 `justify-content`/`align-self` 不再生效（空间已被 margin 吃掉）；负剩余空间时 auto margin 按 0 处理。

**Q8：三栏布局怎么写？中间列为什么容易溢出？**
期望答案：`.layout { display:flex }`，侧栏 `flex: 0 0 200px`，中间 `flex: 1 1 0; min-width: 0`。中间列溢出的根因是 flex item 的 `min-width: auto` = min-content：长单词、表格、输入框会把列顶宽；`flex: 1` 只改 basis 不改 min，所以必须补 `min-width: 0`，必要时给内容加 `overflow: auto`。

**Q9：flex 和 grid 怎么选？**
期望答案：一维、内容驱动、组件内部、单轴对齐用 flex；二维、布局驱动、页面骨架、卡片墙、需要最后一行按列对齐用 grid。常用组合是「grid 管页面，flex 管组件」；`grid` 的 `repeat(auto-fill, minmax(...))` 可以完全替代 flex wrap 卡片墙。

**Q10：`gap` 之前怎么做？为什么 margin hack 被淘汰？**
期望答案：旧写法是容器负 margin + item 正 margin，或 `:not(:last-child) { margin-right }`。它把间距表达成 item 的属性，无法感知行尾，换行后最后一列多出一份 margin，把容器顶出去；`gap` 由容器统一管理，只在 item 之间加间距，换行自动正确。flex gap 的支持从 Firefox 63 / Chrome 84 / Safari 14.1 开始。

---

## 8. 参考资料

官方文档与规范（关键条款均已按原文核对，个别细节以规范最新 ED 为准）：

- MDN · Basic concepts of flexbox：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox>
- MDN · Controlling ratios of flex items（grow/shrink/basis 的分配讲解）：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Controlling_ratios_of_flex_items_along_the_main_axis>
- MDN · `flex`（简写展开表）：<https://developer.mozilla.org/en-US/docs/Web/CSS/flex>
- MDN · `flex-basis`：<https://developer.mozilla.org/en-US/docs/Web/CSS/flex-basis>
- MDN · `min-width`（flex/grid item 的 auto 解析）：<https://developer.mozilla.org/en-US/docs/Web/CSS/min-width>
- CSS Flexible Box Layout Module Level 1：
  - §4.5 Automatic Minimum Size of Flex Items：<https://www.w3.org/TR/css-flexbox-1/#min-size-auto>
  - §7.1.1 Basic Values of `flex`：<https://www.w3.org/TR/css-flexbox-1/#flex-common>（部分资料按旧编号引作 §7.4.1；当前 CR 与 TR 均为 §7.1.1）
  - §7.2.3 `flex-basis` 的 `auto`/`content` 与不确定尺寸回退：<https://www.w3.org/TR/css-flexbox-1/#flex-basis-property>
  - §8.1 Auto Margins：<https://www.w3.org/TR/css-flexbox-1/#auto-margins>
  - §9.3 Main Size Determination（第一步 Collect flex items into flex lines）：<https://www.w3.org/TR/css-flexbox-1/#main-sizing>
  - §9.7 Resolving Flexible Lengths：<https://www.w3.org/TR/css-flexbox-1/#resolve-flexible-lengths>
- CSS Box Alignment Level 3（`justify-content`/`align-*`/`gap`/`safe` 的定义）：<https://www.w3.org/TR/css-align-3/>
- caniuse · flexbox：<https://caniuse.com/flexbox>；caniuse · flexbox gap：<https://caniuse.com/flexbox-gap>

兄弟专题：[Grid 布局与 Subgrid](grid-layout-and-subgrid.md)、[经典布局与居中方案全解](classic-layouts-and-centering.md)、[盒模型、BFC 与文档流](box-model-bfc-and-flow.md)、[响应式、单位体系与移动端适配](responsive-units-and-adaptation.md)

---

## 附：一页速记

**模型**
1. 主轴由 `flex-direction` 定，交叉轴垂直；`row/column` 跟书写模式，不是物理方向。
2. flex item 被 blockify：float/clear、vertical-align 失效，margin 不合并，内部建立独立格式化上下文。
3. 裸文本 → 匿名 flex item；abs-pos 子项不是 flex item；`order` 只改视觉顺序。

**对齐**
4. `justify-content` 主轴、`align-items` 单行交叉轴、`align-content` 多行之间、`align-self` 单个覆盖。
5. `stretch` 是默认（`normal` 的表现），等高列免费；有确定高度/auto margin 时失效。
6. `margin: auto` 先吃正剩余空间，之后 `justify-content` 失效；`margin-left: auto` 推右。
7. 单行 flex 没有万能 `place-*`：`place-items` 只垂直、`place-content` 只水平。

**算法**
8. 流程：basis → hypothetical（clamp）→ 分行 → 每行算剩余 → grow/shrink 加权 → clamp/冻结循环 → used size。
9. `flex-grow` 分**剩余空间**：`base + 剩余 × grow/Σgrow`；Σgrow < 1 会留白给 `justify-content`。
10. `flex-shrink` 权重是 `shrink × inner base`：`target = base − |负剩余| × scaled/Σscaled`；min 触底后冻结，溢出转嫁。
11. 展开：`1` → `1 1 0%`；`auto` → `1 1 auto`；`initial` → `0 1 auto`；`none` → `0 0 auto`。
12. `flex: 1` 等分、`flex: 1 1 auto` 保留内容宽度；`flex: 0` 是 `0 1 0%`，不是 `none`。

**最小尺寸**
13. flex item 的 `min-width/min-height: auto` = content-based minimum size，常见即 min-content，只在主轴 overflow 不建立滚动容器（`visible`/`clip`）时生效；`hidden` 等滚动容器为 0。
14. `flex: 1` 仍溢出 → `min-width: 0`（纵向是 `min-height: 0`）；长单词还要 `overflow-wrap`，表格/输入框同理。
15. `min-width: 0` 只解除约束不裁剪；`overflow: hidden` 还裁剪并成为滚动容器；省略号要两者配合。

**布局与选型**
16. 三栏：侧栏 `flex: 0 0 200px`，中间 `flex: 1 1 0; min-width: 0`。
17. 卡片等高 = 外层 stretch + 卡片内纵向 flex + 中部 `flex: 1` 贴底。
18. 最后一行左对齐 flex 做不到，用固定 basis、占位元素或 grid；卡片墙优先 grid。
19. 一维/内容驱动用 flex，二维/布局驱动用 grid；页面 grid、组件 flex。

**一句话**
> Flexbox 的答案永远在「base 是多少、剩余空间是正还是负、谁被 min/max 夹住了」这三个问题里——把这三步算清楚，`flex: 1` 的玄学就消失了。
