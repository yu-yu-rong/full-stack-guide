# 定位、包含块与层叠上下文

> 一句话概括：定位回答"元素相对谁偏移"，包含块回答"偏移和百分比以谁为坐标系"，层叠上下文回答"谁画在谁上面"——这是三套彼此独立的规则，却被同一批属性（`position`、`transform`、`opacity`、`contain`）交叉影响；面试里"fixed 不相对视口""z-index: 9999 还被遮挡""sticky 不生效"这三大高频事故，根因都是把其中两套规则混成了一套。

预计阅读时间：大约 85 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：本文以 2026-11 的 CSS 现状为基线，规范依据 CSS Position 3/4、CSS2.1 §9.3 / §9.9 / 附录 E、CSS Contain 2、CSS Anchor Positioning Level 1；兼容性以 MDN 与 caniuse 为准，凡"某浏览器支持到什么程度"的结论都注明出处，查不到的一律写"以 MDN 为准"。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开：先给一句能直接用的话，再拆规范里的判定链，再指出它在什么条件下不成立，最后落到排查步骤与面试表达。

CSS 的定位体系有一个容易忽略的结构：**浏览器在布局阶段用的是"包含块"，在绘制阶段用的是"层叠上下文"，两套父子关系可以指向不同的祖先**。`position: relative; z-index: auto` 的元素既是 absolute 子元素的包含块，又不创建层叠上下文——同一个元素在两套体系里的角色完全不同。把这条记住，本文后面大半的"反直觉"都能自己推出来。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1、4.3、7（Q1~Q4） | 五个 position 值各相对谁、relative 为什么"占位"、层叠七步顺序 |
| 中级（1~3 年） | 1.3~1.5、2.2~2.5、3.1~3.2、4.1~4.4 | 包含块六条规则、sticky 失效清单、层叠上下文的创建条件与局部 z-index |
| 高级（3 年+） | 2.4~2.6、3.3~3.4、4.4~4.5、5、6.2~6.3 | fixed 被 transform 困住的完整链路、top layer 语义、多层弹窗排查流程 |
| 选型/架构 | 1.1、4.5、6.1、6.4~6.5 | z-index 分层规范、dialog/popover 与 Portal 的取舍、Anchor Positioning 的 Baseline 现状 |

目录：

1. position 五值：参照系、文档流与 z-index 门槛
2. 包含块：所有定位的坐标系
3. sticky：两段式语义与失效排查
4. 层叠上下文与层叠顺序
5. Top layer：凌驾于层叠顺序之上
6. 工程实践：z-index 治理、遮挡排查与 Anchor Positioning
7. 高频追问集
8. 参考资料

（文末另附「一页速记」，不占章节编号，方便考前最后五分钟过一遍。）

---

## 1. position 五值：参照系、文档流与 z-index 门槛

### 1.1 一张总表

**结论**：`position` 只做三件事——决定元素**是否脱离文档流**、决定它的**包含块是谁**、决定它**是否进入"定位元素"这个 z-index 生效集合**。五个值的差异全部可以归到这三列。

| 值 | 是否脱离文档流 | 包含块（偏移参照） | 层叠上下文 | 典型用途 | 对兄弟/父级的影响 |
| --- | --- | --- | --- | --- | --- |
| `static` | 否 | 无偏移参照（百分比仍相对最近块容器内容盒） | 否 | 默认值 | 普通 static 盒的 `top/right/bottom/left/z-index` 全部无效（"have no effect"）；**例外**：static 的 flex/grid item 上 `z-index` 生效（见 1.5） |
| `relative` | **否**，原位置继续占位 | 自身在普通流中的位置（"offset relative to itself"） | `z-index` 非 `auto` 时 | 微调、z-index 锚点、absolute 的包含块 | 布局不变，视觉偏移；会覆盖相邻内容 |
| `absolute` | **是**，父级不再为它留空间 | 最近的非 static 祖先的 **padding 盒**；没有则初始包含块 | `z-index` 非 `auto` 时 | 浮层、角标、下拉、tooltip | 父级可能高度塌陷，后续兄弟上移 |
| `fixed` | **是** | 视口（初始包含块），除非祖先建立包含块 | **总是** | 全局导航、悬浮按钮、全屏遮罩 | 同上；且滚动时不动 |
| `sticky` | **否**，原位置占位 | 包含块是最近的块容器祖先，**偏移参照最近的滚动容器** | **总是** | 吸顶表头、目录、分组标题 | 占位不变，越界后视觉覆盖 |

MDN 对 `static` 的原话是 "The `top`, `right`, `bottom`, `left`, and `z-index` properties have *no effect*"；对 `relative` 是 "The offset does not affect the position of any other elements; thus, the space given for the element in the page layout is the same as if position were `static`"。这两句就是"relative 占位 + 偏移不改变布局"的规范依据。

**边界**：表格里"是否创建层叠上下文"一列只影响**绘制**，不影响布局。一个 `position: fixed` 的元素即使 `z-index: auto` 也已经创建了层叠上下文，这意味着它的子元素 `z-index: 9999` 只能在这个 fixed 元素内部比较——这是"弹窗里的层级怎么调都出不去"的第一种成因（详见 4.4）。

**追问：为什么 sticky 明明不脱流，却"总是"创建层叠上下文？** 因为它在粘住状态下要以"类似 fixed"的方式覆盖滚动内容，规范需要一个稳定的绘制单元来保证它不会和自己的兄弟轮流闪烁；`fixed` 同理。这条"总是"是很多人误判 z-index 的起点。

### 1.2 relative：占位与偏移的分离

**结论**：`relative` 的偏移是**纯视觉平移**：元素仍按 static 参与布局、原空间保留，只是绘制位置挪了；因此它既能当 absolute 的包含块，又能以最小代价成为 z-index 的"锚点"。

最小可运行示例（复制成 `.html` 直接打开）：

```html
<style>
  body { margin: 0; font: 14px/1.6 sans-serif; }
  .box { width: 220px; height: 70px; background: #cfe3ff; }
  .box + .box { background: #ffd6e0; }
  .moved { position: relative; top: 20px; left: 30px; }
</style>
<div class="box moved">我偏移了 20px / 30px</div>
<div class="box">我仍在 y=70 处，没有被推走</div>
```

第二个盒子没有下移——布局阶段 `moved` 仍占原来 70px 高的位置；但绘制阶段它整体右下平移，并且**盖住了**第二个盒子的左上角。这里藏着两个高频结论：

1. **偏移不改变布局，只改变绘制位置**，所以 relative 元素溢出时不会撑开父级，也不会挤走兄弟；
2. **即使 `z-index: auto`，relative 元素也画在普通流内容之上**——按 CSS2.1 附录 E.2 的 **10 细步编号**，第 8 步专门绘制"z-index 为 auto 或 0 的定位后代"，而普通块级盒在第 4 步、行内内容在第 7 步（七层模型与细步的对照见 4.3）。所以"我只加了 `position: relative` 没加 z-index，怎么就盖住后面的东西了"不是 bug，是规范行为。

**机制补充（过约束）**：同一轴上两个 inset 都非 `auto` 时，规范规定只认一个——`top` 与 `bottom` 同时设置时忽略 `bottom`；`left` 与 `right` 同时设置时，`ltr` 下忽略 `right`（`rtl` 下反之）。所以 `top: 20px; bottom: 20px` 对 relative 不会"拉伸"，只会按 `top` 偏移。

**边界与代价**：

- relative 的百分比 inset 相对**包含块的高度/宽度**解析（`top` 相对高度），而包含块高度往往由内容决定，容易出现"百分比写了没反应"；
- 大量用 relative 做微调会让文档流与视觉位置脱节，后续维护者按 DOM 顺序读布局会读错——微调优先用 `margin`/`translate`（`translate` 不改变包含块语义但会创建层叠上下文，见 4.2）；
- relative 元素如果没设 `z-index`，它盖住谁取决于绘制顺序（树序），在多层嵌套下不可控，需要显式层级时按第 6 章的分层规范来。

**追问：relative 不脱离文档流，为什么能当 z-index 的锚点？** 因为 z-index 的生效条件是"定位元素"（positioned element），而 relative 是最便宜的定位方式：它不脱流、不影响别人、还能顺带成为 absolute 子元素的包含块。一句话——**它买到的是"进入定位元素集合"的资格，代价只是自己可能覆盖别人**。

### 1.3 absolute：脱流、收缩包裹与自动宽高

**结论**：absolute 元素脱离文档流，宽度在 `left/right/width` 三值组合下走"解方程"逻辑；当三者都是 `auto` 时，宽度取**收缩包裹（shrink-to-fit）**，位置取"静态位置"（它本来该在的地方）。

**机制一：脱流的三条后果**。父级不再为它预留高度（父级只有它一个子元素时高度塌陷为 0）；后续兄弟上移填补；自身不再受父级内容宽度约束，改为相对包含块定位。

**机制二：shrink-to-fit**。CSS2.1 §10.3.7 给出的公式是：

```text
shrink-to-fit 宽度 = min( max(首选最小宽度, 可用宽度), 首选宽度 )
```

用日常语言说：先试"一行排开"（max-content），排不下就折行，但最窄不超过最长单词/不可断内容（min-content），最终夹在可用宽度里。这解释了为什么一个绝对定位的下拉菜单会"内容短就窄、内容长就换行、但不会超过包含块"。

**机制三：inset 组合的解方程**。下表以水平轴为例（垂直轴完全对称）：

| `left` | `width` | `right` | 结果 |
| --- | --- | --- | --- |
| `auto` | `auto` | `auto` | 静态位置 + shrink-to-fit |
| `auto` | `auto` | `0` | 贴右，shrink-to-fit |
| `0` | `auto` | `0` | **拉伸**到包含块宽度（左右都钉住） |
| `0` | `200px` | `auto` | 贴左，宽 200 |
| `auto` | `200px` | `0` | 贴右，宽 200 |
| `0` | `200px` | `0` | 过约束：忽略 `right`（`ltr`） |

`height` 的规则同理：`top: 0; bottom: 0; height: auto` 会让元素纵向拉伸。由此得到绝对定位居中的经典写法（其他居中方案见 [经典布局与居中方案全解](classic-layouts-and-centering.md)）：

```css
.center {
  position: absolute;
  inset: 0;              /* top/right/bottom/left 全 0 */
  margin: auto;          /* 四个方向自动外边距均分剩余空间 */
  width: 320px;
  height: 200px;
}
```

**`inset` 简写**：`inset` 是 `top/right/bottom/left` 的简写，遵循与 `margin` 相同的 1~4 值展开规则；逻辑方向版本是 `inset-block`（上下）与 `inset-inline`（左右）。它已进入 Baseline 广泛可用区间，现代项目可以直接用 `inset: 0` 代替四行声明。

**边界与代价**：

- absolute 元素的百分比宽高相对**包含块的 padding 盒**解析（见 2.4），父级 padding 一大，"100% 宽"就会超出预期；
- 脱流意味着父级失去高度信息来源，"绝对定位的弹层把父级高度压塌"通常要用 `min-height` 或额外的占位元素兜底；
- absolute 建立新的块级格式化上下文（BFC），内部 margin 不与外部折叠——这一点和 [盒模型、BFC 与文档流](box-model-bfc-and-flow.md) 里的 BFC 清单是同一套规则。

**追问：`position: absolute` 为什么能"收缩包裹"，而普通块级元素默认撑满？** 因为普通块级盒的 `width: auto` 在 CSS2.1 里被定义为"填满包含块"（`margin/border/padding/width` 的等式解出 width），而绝对定位盒的 `width: auto` 走的是 §10.3.7 的另一套方程，优先 shrink-to-fit。两条 `auto` 语义不同，是"块级"与"绝对定位"在布局算法上的分叉点。

### 1.4 fixed 与 sticky：先记住四条差异

fixed 与 sticky 的完整机制分别在第 2.5 节和第 3 章，这里先给一张能在面试里直接说的对照：

| 维度 | `fixed` | `sticky` |
| --- | --- | --- |
| 是否脱流 | 是 | 否（占位保留） |
| 偏移参照 | 视口（初始包含块），除非祖先建立包含块 | 最近的滚动容器（scrollport） |
| 何时开始偏移 | 永远偏移 | 越过阈值后才偏移（未越过时等同 relative） |
| 可移动范围 | 无限制 | 被包含块（父级）限制，只能在父级范围内滑动 |
| 层叠上下文 | 总是创建 | 总是创建 |
| 典型故障 | 祖先 `transform` 让它"不相对视口" | 没设阈值、祖先 `overflow`、父级高度不够 |

### 1.5 z-index 的生效门槛：定位元素与 flex/grid item

**结论**：`z-index` 不是"任何元素都能用的层级"，它只对三类盒子生效：**定位元素**（relative/absolute/fixed/sticky）、**flex item**、**grid item**。对 `static` 的普通块、对浮动元素，`z-index` 会被忽略。

| 盒子类型 | `z-index` 是否生效 | 是否创建层叠上下文 |
| --- | --- | --- |
| `static` 普通块级 / 行内 | 否 | 否 |
| 浮动元素 | 否 | 否 |
| `relative` / `absolute` | 是 | 仅当 `z-index` 非 `auto` |
| `fixed` / `sticky` | 是 | **总是** |
| flex item（`position: static`） | **是** | `z-index` 非 `auto` 时 |
| grid item（`position: static`） | **是** | `z-index` 非 `auto` 时 |

Flexbox 规范对此有专门说明：flex item 即使 `position: static`，`z-index` 非 `auto` 也会创建层叠上下文，且 flex item 的绘制顺序按 `order` 修改后的文档序，而不是原始文档序。Grid 同理。这是 CSS2.1 之后"z-index 必须配 position"这条老经验的少数例外（flex/grid item 属于同一类），也是很多"我没写 position 怎么 z-index 生效了"的来源。

**边界**：`z-index` 生效 ≠ 能越过祖先。它只在**最近的层叠上下文**内部排序，这一点是 4.4 的主题。

**追问：浮动元素为什么不能 z-index？** 因为按 CSS2.1 附录 E.2 的 **10 细步编号**，浮动固定在第 5 步——排在普通块级盒（第 4 步）之后、行内内容（第 7 步）与定位元素（第 8 步）之前；规范没有给它留 z-index 的入口。要让浮动参与层级，得先把它变成定位元素或 flex/grid item。

---

## 2. 包含块：所有定位的坐标系

### 2.1 六条规则总表

**结论**：包含块不是"父元素"，而是按元素自身 `position` 查表得到的那个矩形；百分比宽高、百分比 inset、以及 absolute/fixed 的偏移原点全部相对它解析。

| # | 元素自身 | 包含块 | 规范/文档依据 |
| --- | --- | --- | --- |
| 1 | 根元素 `html` | **初始包含块（ICB）**：连续媒体下等于视口大小的矩形，锚定在画布原点 | CSS2.1 §10.1 |
| 2 | `static` / `relative` / `sticky` | 最近的**块容器**祖先（block container）或**建立格式化上下文**的祖先（table/flex/grid container 等）的**内容盒** | CSS2.1 §10.1；MDN Containing block |
| 3 | `absolute` | 最近的 `position != static` 祖先的 **padding 盒**；没有这样的祖先则用 ICB | CSS2.1 §10.1 |
| 4 | `absolute`（祖先为行内元素） | 该行内元素**第一个与最后一个行内盒的 padding 盒的并集**；若跨行拆分，CSS2.1 明确"未定义" | CSS2.1 §10.1 |
| 5 | `fixed` | 视口（连续媒体）/ 页面区（分页媒体） | CSS2.1 §10.1 |
| 6 | `absolute` / `fixed`，且祖先带"包含块属性" | 该祖先的 **padding 盒**（即使它 `position: static`） | MDN Containing block；CSS Transform / Contain |

第 6 条里的"包含块属性"是 fixed 事故的总开关，完整清单在 2.5。

**边界**：这张表只覆盖"谁提供坐标系"，不覆盖**裁剪**。包含块决定偏移原点，`overflow`/`contain: paint` 决定子元素能不能画到外面——两者常常被混为一谈（例如 `contain: paint` 同时做这两件事，这是它特别容易制造"莫名其妙被裁"的原因）。

### 2.2 初始包含块与根元素

**结论**：ICB 是"视口大小、锚定在画布原点"的矩形，它不属于任何元素；`html` 的百分比宽高相对 ICB 解析。

```css
html { height: 100%; }   /* 相对 ICB（视口高度） */
body { height: 100%; }   /* 相对 html 的内容盒 */
```

两个常见误区：

- **ICB 不等于 `body` 的盒子**。`body` 默认有 `margin: 8px`，一个"没有定位祖先"的 absolute 元素以 ICB 为包含块，`top: 0; left: 0` 贴的是视口左上角，不是 body 的 8px 内边距内——这是"absolute 到底相对谁"的第一个面试陷阱。
- **`100vw` 与 ICB 宽度不完全等价**：`vw` 包含竖直滚动条占用的宽度，`100vw` 在出现滚动条时会导致横向滚动；用 `width: 100%`（相对包含块）或 `overflow-x: clip` 兜底更稳。

### 2.3 static / relative / sticky：最近的块容器

**结论**：非定位元素的包含块是"最近的块容器祖先的内容盒"。**块容器**指只包含块级盒（BFC）或只包含行内盒（IFC）的盒子，例如 `block`、`inline-block`、`list-item`；`table`/`flex`/`grid` 容器因为"建立格式化上下文"也算。

**关键判定**：`display: inline` 的元素**不是块容器**，所以会被跳过。MDN 的例子很典型：

```html
<section style="display: inline">
  <p style="width: 50%">百分比宽度相对谁？</p>
</section>
```

`<p>` 的包含块不是 `section`（inline 不是块容器），而是更外层的 `body`——所以 `width: 50%` 相对 body 计算。同理，`display: contents` 的元素不生成盒子，也会被跳过，包含块直接上移一层。

**表格单元格**：`table-cell` 建立块级格式化上下文，因此**可以作为 static/relative 子元素的包含块**；单元格的**内容盒**就是这些子元素的包含块（padding 内沿）。这也是表格里写 `width: 100%` 常常"按列宽而不是按页面宽"计算的原因。

### 2.4 absolute：padding 盒，以及那个 440px 的陷阱

**结论**：absolute 的包含块是最近定位祖先的 **padding 盒**，不是内容盒——所以父级 padding 会被算进"100% 宽"里。

**机制**：CSS2.1 §10.1 写的是"the containing block is formed by the padding edge of the ancestor"；§10.2 / §10.5 进一步明确：绝对定位元素的百分比宽高相对包含块的 **padding 盒** 计算（"For absolutely positioned elements whose containing block is based on a block container element, the percentage is calculated with respect to the width of the *padding box* of that element"）。

```css
.parent {
  position: relative;
  width: 400px;
  padding: 20px;      /* 左右各 20 → padding 盒宽 440 */
}
.child {
  position: absolute;
  width: 100%;        /* 实际 440px，不是 400px */
  top: 0;
  left: 0;            /* 从 padding 盒左上角起算，压住父级 padding */
}
```

这段代码就是"absolute 子元素比父级内容区宽 40px"的完整解释，也是面试里区分"背过 API"和"读过规范"的一道题。

**行内祖先的特殊规则**：如果最近的定位祖先是行内元素，包含块是"第一个和最后一个行内盒的 padding 盒的并集"；元素跨行拆分时，CSS2.1 直接写"containing block is undefined"。实践含义：**不要拿跨行的 `<a>`/`<span>` 当 absolute 的定位锚点**，行为不可预期，改成 `inline-block` 或包一层。

**没有定位祖先时**：用 ICB，而不是 `body`——见 2.2。

**边界**：现代浏览器里，除了 `position` 之外还有一批属性会让**非定位**祖先成为包含块，这对 absolute 和 fixed 一视同仁。换句话说，"我祖先没写 position，为什么 absolute 相对它定位了"的答案在 2.5 的表里。

### 2.5 fixed：视口，以及"被祖先困住"的属性清单

**结论**：fixed 的包含块默认是视口；但只要祖先带上 `transform`、`filter`、`perspective`、`backdrop-filter`、`contain: paint` 等属性之一，**该祖先就会顶替视口成为包含块**，fixed 元素随之"变成 absolute"——跟着祖先滚动、相对祖先的 padding 盒偏移，祖先若还设了 `overflow` 或 `contain: paint` 就会把它裁掉。

这条规则来自 CSS Transform / Filter Effects / Contain 三份规范的交集，MDN 在 `position: fixed` 的示例里写得很直白：视口包含块的规则"unless any ancestor has `transform`, `perspective`, or `filter` property set to something other than `none` … which then causes that ancestor to take the place of the elements containing block"。

完整清单（任一命中即生效）：

| 祖先的属性 | 值 | 后果 | 备注 |
| --- | --- | --- | --- |
| `transform` | 非 `none` | 祖先成为包含块 | 最高频；动画库、`translate(-50%,-50%)` 居中都会命中 |
| `translate` / `rotate` / `scale` | 非 `none` | 同上 | 独立变换属性与 `transform` 等价 |
| `filter` | 非 `none` | 同上 | 老版本 Safari 行为有差异 |
| `backdrop-filter` | 非 `none` | 同上 | 毛玻璃效果是重灾区 |
| `perspective` | 非 `none` | 同上 | MDN 明确提示浏览器实现存在不一致 |
| `will-change` | 含 `transform` / `filter` / `perspective` | 同上 | **即使当前没有变换**，提前声明也会命中 |
| `contain` | `layout` / `paint` / `strict` / `content` | 同上；`paint` 还会裁剪 | 组件库做性能隔离时常见 |
| `container-type` | `size` / `inline-size` | 同上（隐含 layout containment） | 用了容器查询就可能中招 |
| `content-visibility` | `auto` | 同上（隐含 layout/paint containment） | 长列表虚拟化的副作用 |
| `opacity` | 小于 1 | **不改变包含块**，只创建层叠上下文 | 高频混淆点：它困住的是 z-index，不是 fixed |
| `overflow` | `hidden`/`auto`/`scroll` | **不改变包含块**，也**不裁剪** fixed 后代 | 高频混淆点：fixed 逃出了祖先裁剪链（除 contain: paint 外）；overflow 真正影响的是 sticky 的滚动容器 |

最后两行值得单独记：**`opacity: 0.99` 不会让 fixed 错位，但会让子元素的 z-index 变成本地值；`overflow: hidden` 不会让 fixed 改坐标系，也不会把它裁掉（fixed 逃出了祖先的裁剪链），它真正影响的是 absolute 子元素的裁剪与 sticky 的滚动容器。** 三个症状（错位、裁剪、层级失效）对应三种不同机制，排查时先分清症状。

```mermaid
flowchart LR
    A["position: fixed 元素"] --> B{"祖先命中包含块属性？<br/>transform / filter / perspective /<br/>backdrop-filter / will-change / contain: paint"}
    B -- "否" --> C["包含块 = 视口<br/>滚动不动、不被祖先裁剪"]
    B -- "是" --> D["包含块 = 该祖先的 padding 盒<br/>随祖先滚动、受祖先 overflow / contain 裁剪"]
    D --> E["修法：Portal 到 body / 移除属性 /<br/>改用 dialog、popover 进 top layer"]
```

**边界**：`contain: paint` 与 `container-type` 造成的"fixed 失联"最隐蔽，因为它们常常是为了性能或容器查询**主动加上**的，加的时候没人想到会影响子孙的 fixed 定位。组件库（如某些虚拟滚动、卡片容器）里出现"全局 Toast 只显示在卡片内"，基本都能追到这一条。

**实践**：写 fixed 之前先问一句"我的祖先链上有没有动画/滤镜/容器查询"。调试时在 DevTools 里选中 fixed 元素，逐个向上看 computed 的 `transform`、`filter`、`contain`、`container-type`、`will-change`，比盲改 z-index 快得多。

### 2.6 包含块与层叠上下文：两套父子关系

**结论**：包含块决定"坐标从哪算"，层叠上下文决定"画在谁上面"。二者可以指向不同的祖先：一个 `position: relative; z-index: auto` 的祖先**提供包含块但不创建层叠上下文**，它的 absolute 子元素在布局上属于它、在绘制上却属于更上层的层叠上下文。

```mermaid
flowchart TD
    ICB["初始包含块（视口矩形）"] --> HTML["html（根元素 / 根层叠上下文）"]
    HTML --> BODY["body"]
    BODY --> CARD["div.card<br/>position: relative<br/>z-index: auto<br/>padding: 20px"]
    CARD --> BADGE["span.badge<br/>position: absolute"]
    CARD --> TEXT["p（static）"]
    NOTE1["badge 的包含块 = card 的 padding 盒"] -.-> BADGE
    NOTE2["text 的包含块 = card 的内容盒"] -.-> TEXT
    NOTE3["badge 的层叠归属 = 根层叠上下文<br/>（card 的 z-index 是 auto，不隔离）"] -.-> BADGE
```

这张图就是很多"层级玄学"的解药：**同一条祖先链，布局和绘制在 `card` 这里分叉了**。如果给 `card` 加上 `z-index: 1`，它立刻创建层叠上下文，badge 的 z-index 就被关进 card 内部——布局关系没变，绘制关系全变。

**追问：为什么"给父级加个 z-index 试试"有时能修好、有时更糟？** 因为加 z-index 同时做了两件事：让父级在兄弟间有了明确层级（可能修好），以及让父级成为层叠上下文（把子元素关进去，可能更糟）。不理解这两件事同时发生，就只能靠试。

---

## 3. sticky：两段式语义与失效排查

### 3.1 两段式语义

**结论**：sticky 是"relative 与 fixed 的分段组合"——在阈值内表现得像 relative（占位、随流滚动），越过阈值后表现得像 fixed（钉在滚动容器的边缘），但**始终被包含块限制**，滚到父级边界就跟着父级走。

MDN 的表述："It's treated as relatively positioned until its containing block crosses a specified threshold … at which point it is treated as 'stuck' until meeting the opposite edge of its containing block."

三个必备条件，缺一不可：

1. **该轴至少有一个非 `auto` 的 inset**。MDN 原话："You must specify a threshold with at least one of `top`, `right`, `bottom`, or `left` for sticky positioning to behave as expected. Otherwise, it will be indistinguishable from relative positioning." 两个 inset 都为 `auto` 时，该轴上 sticky 退化成 relative。
2. **处在一个可滚动的上下文里**。偏移相对"最近的滚动祖先"（scrollport，缺省是视口）计算；容器不滚动时它看起来就不动。
3. **父级有足够的滑动空间**。sticky 只能在包含块范围内滑动，父级和元素一样高时没有可滑的区间。

### 3.2 失效清单

**结论**：sticky "不生效"几乎总能归到下面八条之一；按"先阈值、再滚动容器、再空间、最后结构"的顺序排查，命中率最高。

| # | 症状 | 根因 | 如何验证 | 修法 |
| --- | --- | --- | --- | --- |
| 1 | 完全没反应，等同普通元素 | 没写 inset，或写成了 `top: auto` | DevTools 看 computed `top` | 补 `top: 0`（吸顶）或 `bottom: 0`（吸底） |
| 2 | 只在某个盒子内部吸住，滚出该盒子就消失 | 祖先 `overflow` 为 `hidden`/`auto`/`scroll`/`overlay`，成了滚动容器 | 逐级看 `overflow` computed 值 | 把 `overflow` 改成 `clip`（不创建滚动容器），或把 sticky 移到该滚动容器内合适层级 |
| 3 | 加 `overflow-x: hidden` 后突然失效 | 一个轴 `visible` 一个轴非 `visible` 时，`visible` 会计算成 `auto`，于是**纵向也变成了滚动容器** | 看 `overflow-y` 的 computed 值是不是变成了 `auto` | 用 `overflow-x: clip` 或 `overflow: clip` 代替 |
| 4 | 内容少时正常，内容一多就不吸 | 父级高度等于 sticky 元素高度，没有滑动区间 | 量父级与元素高度 | 给父级足够高度，或把 sticky 挂到真正长的列表容器上 |
| 5 | flex 布局里不吸 | 默认 `align-items: stretch` 把子项拉到与容器同高，子项自己撑满就没得滑 | 看子项高度是否等于容器高度 | `align-self: flex-start`（或容器 `align-items: flex-start`） |
| 6 | grid 布局里不吸 | 同上，grid item 被行高拉伸 | 看 item 高度 | `align-self: start` |
| 7 | 表格里吸不住或错位 | `thead`/`tr` 上的 sticky 浏览器实现不一致；`border-collapse: collapse` 时边框画在表格上，不随单元格钉住 | 换浏览器对比；看 border 模型 | 用 `th`/`td` 级 sticky（兼容更好），改 `border-collapse: separate`，或外层包 div 自己实现 |
| 8 | 吸住了但被后面的内容盖住 | sticky 祖先创建了层叠上下文，z-index 变成本地值；或同级元素 z-index 更高 | 看祖先是否命中 4.2 的创建清单 | 给 sticky 设 z-index，并检查"最近的层叠上下文祖先"是谁 |

还有两个容易被忽略的结构性原因：

- **`display: contents` 的父级**不生成盒子，sticky 的包含块直接上移一层，滑动范围突变，表现为"吸到一半跳走"；
- **`transform` 祖先**本身**不会**让 sticky 失效（这一点和 fixed 不同），但它会创建层叠上下文，让 sticky 的 z-index 局部化——所以"sticky 头被正文盖住"往往是 transform 祖先的锅，而不是 sticky 不工作。把这两件事分开，是这道题从"背清单"到"懂机制"的分水岭。

### 3.3 排查决策表

```mermaid
flowchart TD
    S["sticky 没生效"] --> A{"该轴有非 auto 的 inset？"}
    A -- "否" --> A1["补 top / bottom"]
    A -- "是" --> B{"祖先有 overflow: hidden / auto / scroll / overlay？"}
    B -- "有" --> B1["它成了滚动容器<br/>改 overflow: clip 或调整挂载层级"]
    B -- "无" --> C{"父级高度大于元素高度？"}
    C -- "否" --> C1["没有滑动空间<br/>加高父级或换挂载点"]
    C -- "是" --> D{"flex / grid 子项被 stretch？"}
    D -- "是" --> D1["align-self: flex-start / start"]
    D -- "否" --> E{"吸住后被其他内容盖住？"}
    E -- "是" --> E1["查祖先层叠上下文，补 z-index"]
    E -- "否" --> F["表格 / display: contents 等结构问题<br/>逐项实测"]
```

配套的最小可运行示例（第 5 条的复现）：

```html
<style>
  .wrap {
    display: flex;          /* 默认 align-items: stretch */
    height: 200vh;          /* 给 sticky 足够的滑动区间 */
    gap: 12px;
  }
  .side {
    position: sticky;
    top: 0;
    align-self: flex-start; /* 删掉这行 → 被 stretch 拉满 200vh，sticky 失效 */
    width: 160px;
    height: 60px;
    background: #ffe08a;
  }
  .main { flex: 1; }
</style>
<div class="wrap">
  <aside class="side">我吸顶</aside>
  <main class="main"><p>正文……</p></main>
</div>
```

### 3.4 边界：性能、无障碍与选型

**性能**：MDN 提示"Scrolling elements containing `fixed` or `sticky` content can cause performance and accessibility issues"，并建议对 sticky 内容加 `will-change: transform` 让浏览器提前准备合成层。代价是常驻内存——内容稳定后应移除，而不是一直挂着（详见 [渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)）。

**无障碍**：sticky 表头会盖住锚点跳转的目标元素。给可跳转目标加 `scroll-margin-top: 表头高度`，比用 JS 修正 `scrollIntoView` 便宜得多。

**sticky vs fixed 选型**：

| 需求 | 选 sticky | 选 fixed |
| --- | --- | --- |
| 表头在表格内吸顶 | ✅ 自动受限于表格范围 | ❌ 会脱离表格乱飘 |
| 分组标题在分组内吸顶 | ✅ 天然"推到下一个分组才换" | ❌ 需 JS 计算 |
| 全局导航栏常驻 | ⚠️ 可以但语义绕 | ✅ 直觉且无父级高度依赖 |
| 需要被父级裁剪/限制范围 | ✅ | ❌ 除非祖先建立包含块 |
| 移动端软键盘 / 地址栏收缩 | ⚠️ 需实测 | ⚠️ 同样需实测（`100vh` 会跳） |

**追问：sticky 和 fixed 的本质区别是什么？** fixed 是"永远脱离文档流、永远相对视口"；sticky 是"留在文档流里、只在父级给的滑动区间内做视觉偏移"。前者是绝对定位的一种，后者是相对定位的分段增强——把 sticky 当 fixed 用（想让它全屏常驻），一定会被父级高度或 `overflow` 打回来。

---

## 4. 层叠上下文与层叠顺序

### 4.1 什么是层叠上下文

**结论**：层叠上下文是一棵"绘制原子单元"：上下文内部的元素按 z-index 排序，整个上下文对父级表现为**一个不可分割的单元**；内部子元素的 z-index 只在内部有意义。

MDN 的几句定义可以浓缩成三条：

- 层叠上下文可以嵌套，形成"层叠上下文的层级树"；
- "Each stacking context is completely independent of its siblings: only descendant elements are considered when stacking is processed."——兄弟之间只比上下文本身，不比内部元素；
- "Stacking contexts are treated atomically as a single unit in the parent stacking context."——整个上下文在父级里只占一个"位置"。

MDN 给了一个非常好用的"版本号"类比：把父级的 z-index 当主版本号，子级的当次版本号，`4-6` 永远小于 `5-0`。所以 `z-index: 9999` 的子元素被困在 `z-index: 1` 的父级里时，实际比较的是 `1-9999` 对 `2-0`——输。

**边界**：层叠上下文不是 BFC。BFC 管的是"内部浮动如何参与高度计算、margin 是否折叠"，层叠上下文管的是"绘制顺序"；`overflow: hidden` 创建 BFC 但不创建层叠上下文，`opacity: 0.9` 创建层叠上下文但不创建 BFC。把两者混为一谈，会在"为什么 overflow 没解决层级问题"上绕很久。

### 4.2 创建条件：完整清单

**结论**：创建层叠上下文的方式远不止"定位 + z-index"。按 MDN 的清单，可以分成六组——**根、定位、布局项、视觉效果、隔离/包含、动画与顶层**。

| 组 | 条件 | 备注 |
| --- | --- | --- |
| 根 | 文档根元素 `html` | 根层叠上下文，一切绘制的起点 |
| 定位 | `position: absolute` 或 `relative` 且 `z-index` 非 `auto` | 最常见的显式创建方式 |
| 定位 | `position: fixed` 或 `sticky` | **无条件创建**，与 z-index 无关 |
| 布局项 | flex item 且 `z-index` 非 `auto` | 不需要 position |
| 布局项 | grid item 且 `z-index` 非 `auto` | 同上 |
| 视觉 | `opacity` 小于 1 | 高频"隐形"创建者 |
| 视觉 | `mix-blend-mode` 非 `normal` | 混合模式需要独立合成 |
| 视觉 | `transform` / `scale` / `rotate` / `translate` 非 `none` | |
| 视觉 | `filter` / `backdrop-filter` / `perspective` 非 `none` | |
| 视觉 | `clip-path` / `mask` / `mask-image` / `mask-border` 非 `none` | |
| 隔离 | `isolation: isolate` | **最干净的创建方式**，没有视觉副作用 |
| 包含 | `contain: layout` / `paint` / `strict` / `content` | `paint` 同时裁剪 |
| 包含 | `container-type: size` / `inline-size` | 容器查询的副作用 |
| 包含 | `content-visibility: auto` | 隐含 layout/paint containment（由 contain 推导） |
| 预告 | `will-change` 指定了"非初始值会创建层叠上下文"的属性 | 例如 `will-change: transform`，**即使当前没有 transform** |
| 动画 | 用 `@keyframes` 动画上述属性且 `animation-fill-mode: forwards` | 动画结束后保持创建 |
| 顶层 | 进入 top layer 的元素及其 `::backdrop` | `dialog.showModal()`、popover、全屏；见第 5 章 |

**不创建**的常见误解：

- `position: relative` / `absolute` + `z-index: auto`——只定位，不隔离；
- `@container` 规则本身——创建上下文的是 `container-type`，不是查询规则；
- `float`、`overflow`、`display: flex` / `grid`（容器本身）——都不创建；
- `z-index` 写在非定位、非 flex/grid item 上——直接被忽略，谈不上创建。

**边界与代价**：这些属性里，`transform`、`filter`、`opacity`、`will-change` 除了创建层叠上下文，还**往往被提升为合成层**（compositing layer，是否提升由浏览器决定），带来 GPU 纹理内存与合成开销。`will-change: transform` 常驻不撤，是移动端内存涨的常见原因；`contain: paint` 顺手把溢出裁掉，可能裁掉 tooltip 与下拉菜单。真正只需要"隔离子层级"时，`isolation: isolate` 是唯一没有布局/绘制副作用的选择。

**追问：`opacity: 0.99` 和 `opacity: 1` 差在哪？** 差一个层叠上下文。`0.99` 会创建上下文并把子元素 z-index 关进去，`1` 不会。这也是"某个开关一加，弹窗层级就乱了"的典型来源——排查时不要只盯 z-index。

### 4.3 层叠顺序：CSS2.1 附录 E 的七步

**结论**：在一个层叠上下文内部，绘制顺序是固定的七步，从远到近依次是：**自身背景边框 → 负 z-index 子上下文 → 块级盒 → 浮动 → 行内内容 → z-index: auto/0 的定位元素 → 正 z-index 子上下文**。

CSS2.1 附录 E §E.2 的绘制顺序（引号内为规范原文，其余是按原文归纳的摘要；规范把上面的七层拆成了 10 个细步，清单/表格背景与 outline 单独成步）：

1. 根元素时，先画背景色、背景图（覆盖整个画布）；
2. 元素是块级/列表项时，画**背景色、背景图、边框**；
3. "Stacking contexts formed by positioned descendants with negative z-indices (excluding 0) in z-index order (most negative first) then tree order."——负 z-index 子上下文；
4. 所有**普通流、非定位的块级后代**，按树序画背景/边框；
5. "All non-positioned floating descendants, in tree order."——非定位浮动；
6. （行内元素自身作为上下文时的分支）；
7. 普通流的**行内级内容**（文本、inline、inline-block、inline-table）；
8. "All positioned descendants with 'z-index: auto' or 'z-index: 0', in tree order."——z-index 为 auto 或 0 的定位后代；
9. "Stacking contexts formed by positioned descendants with z-indices greater than or equal to 1 in z-index order (smallest first) then tree order."——正 z-index 子上下文；
10. 轮廓（outline）。

```mermaid
flowchart BT
    S1["① 上下文自身的背景与边框"] --> S2["② 负 z-index 子层叠上下文"]
    S2 --> S3["③ 普通流块级盒（背景/边框）"]
    S3 --> S4["④ 非定位浮动"]
    S4 --> S5["⑤ 行内级内容（文本 / inline-block）"]
    S5 --> S6["⑥ z-index: auto 或 0 的定位元素"]
    S6 --> S7["⑦ 正 z-index 子层叠上下文"]
```

**七层模型与附录 E.2 十细步的对照**（后文引用步号时，除特别说明外一律指 E.2 的细步编号）：

| 七层模型（自底向上） | 附录 E.2 细步 | 备注 |
| --- | --- | --- |
| ① 上下文自身的背景与边框 | 第 1~2 步 | 第 1 步是根元素背景（铺满画布）；第 2 步是上下文元素自身的背景/边框（含表格的分层背景） |
| ② 负 z-index 子层叠上下文 | 第 3 步 | 按 z-index 从负到正，再按树序 |
| ③ 普通流块级盒 | 第 4 步 | 只画背景与边框，不画其内容 |
| ④ 非定位浮动 | 第 5 步 | 每个浮动"视为新上下文"，但其定位后代仍归父级上下文 |
| ⑤ 行内级内容 | 第 7 步 | 第 6 步是"行内元素自身作为上下文"的分支，不占独立层 |
| ⑥ `z-index: auto/0` 的定位元素 | 第 8 步 | `auto` 不是原子上下文，`0` 是 |
| ⑦ 正 z-index 子层叠上下文 | 第 9 步 | 按 z-index 从小到大，再按树序 |
| （轮廓） | 第 10 步 | outline 单独绘制，不属于七层 |

三个必须讲清楚的细节：

- **`z-index: auto` 与 `0` 不同**：`z-index: 0` 创建原子上下文，`auto` 不创建——`auto` 元素的定位后代仍参与父级上下文排序（规范原文：对 `auto` "treat the element as if it created a new stacking context, but any positioned descendants … should be considered part of the parent stacking context, not this new one"）。
- **负 z-index 不会跑到父级背景下面**：父级的背景先于任何子元素画完，负 z-index 子元素排在"背景之后、普通内容之前"，所以在父级背景**之上**、父级内容**之下**。这就是"给子元素 `z-index: -1` 做背景装饰"能成立的原因——前提是父级创建了层叠上下文；父级没创建时，负 z-index 可能跑到更外层祖先的背景后面去。
- **浮动在行内内容之前**（七步模型的第 4、5 步）：所以文字会绕着浮动排（浮动不遮文字），但块级盒的背景会被浮动盖住——这就是"浮动元素压住父级边框/背景"的绘制学解释。

**边界**：附录 E 是 CSS2.1 的绘制模型，现代规范（CSS Position 4、CSS Display 3）在此之上补充了 top layer（第 5 章）与合成层，但**普通内容的七步顺序没有变**，仍然是面试与调试的共同语言。

### 4.4 为什么 z-index 会"失效"

**结论**：`z-index` **本身**失效只有两大类原因——**它根本没生效**（元素不在生效集合里），或**它生效了但被祖先的层叠上下文关住了**（局部 z-index）。此外还有一类常被误称为"z-index 失效"的情况：**z-index 没有失效，只是对手根本不在同一套规则里**——被 top layer、原生控件、3D 深度排序这类更高层的机制覆盖了。前者是"属性用错"，中间是"层级设计错"，后者是"换赛道了"。

**表一：z-index 本身失效（两类）**

| 类别 | 具体原因 | 表现 | 验证方式 |
| --- | --- | --- | --- |
| 未生效 | 元素是 `static` 且不是 flex/grid item | 改 z-index 毫无反应 | 看 computed `position`，并确认它是不是 flex/grid item |
| 未生效 | z-index 写在伪元素上，但伪元素是 static | `::before` 不参与层级 | 给伪元素加 `position: relative` |
| 被关住（局部化） | 祖先命中 4.2 的任一创建条件 | 9999 也出不去 | 逐级向上找第一个层叠上下文 |
| 被关住（局部化） | 兄弟所在分支的父级 z-index 更低 | 整枝被压住 | 比较两个分支在共同祖先下的 z-index |

**表二：不是 z-index 失效，而是被更高层机制覆盖**

| 机制 | 具体原因 | 表现 | 验证/修法 |
| --- | --- | --- | --- |
| top layer | 对方是 `dialog.showModal()`、popover、全屏元素 | 怎么调都压不过 | 看元素是否 `:modal` / `:popover-open`（选择器细节见 [现代选择器、Nesting 与 @scope](modern-selectors-and-nesting.md)）；修法是把自己也放进 top layer |
| 原生控件 | 对方是 `<select>` 下拉、系统级菜单等 | 由浏览器/系统层绘制 | 换自定义组件 |
| 3D 深度排序 | 父级开启 `transform-style: preserve-3d`，元素分属不同 3D 平面 | 按 3D 深度排序，z-index 不再是唯一决定因素 | 检查 `transform-style`，必要时把平面拍平 |

**排查流程（五步）**：

1. 确认目标元素的 `position` 不是 `static`，或它是 flex/grid item；
2. 从目标元素向上，找**第一个**创建层叠上下文的祖先：在 Elements 面板逐级看 computed 的 `opacity`、`transform`、`filter`、`contain`、`position`、`z-index`，或按 4.2 清单核对；Firefox 的 3D View 能直观看到层叠结构。注意 **Layers 面板看的是合成层与合成原因（为什么被提升为独立图层），不是层叠上下文**，别拿它做这一步；
3. 找到两个"打架"元素**最近的共同层叠上下文祖先**；
4. 在这个共同祖先内部，比较两个分支根节点的 z-index——这才是真正在比较的数字；
5. 修法三选一：提升共同祖先的 z-index（改变整枝的位置）、把浮层移出该祖先（Portal/Teleport）、或改用 top layer（dialog/popover，彻底不参与这套比较）。若在前两步就发现双方不在同一套规则里（表二），直接跳到对应修法。

用 MDN 的"版本号"例子走一遍：`ARTICLE #3` 的 z-index 是 4，内部 `SECTION #6` 的 z-index 是 6；`ARTICLE #1` 的 z-index 是 5。`SECTION #6` 实际是 `4-6`，小于 `5-0`，所以它被 `ARTICLE #1` 盖住——尽管 6 > 5。**这就是"局部 z-index"最标准的演示**。

**追问：`z-index: 9999` 还被遮挡，怎么用一句话解释？** "z-index 只在最近的层叠上下文里排序，你比的是 `父级-你` 这个复合版本号；对方的父级版本号比你高，你的 9999 只是次版本号。"

### 4.5 边界：层叠上下文的隐形成本

- **合成层开销**：`transform`/`opacity`/`will-change` 触发的层叠上下文往往伴随合成层，每层都有纹理内存；动画结束应移除 `will-change`，或把动画限制在小元素上（见 [渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)）。
- **裁剪副作用**：`contain: paint`、`content-visibility: auto` 会裁剪溢出内容，浮层、阴影、下拉都可能被切掉。
- **定位副作用**：`transform` 等属性改变 fixed 的包含块（2.5），这是"层叠上下文属性"与"包含块属性"重叠带来的连带伤害。
- **调试成本**：层叠上下文一旦形成，团队里每个人都要在脑子里维护一棵"层级树"；工程上用第 6 章的分层变量把它显式化，比事后排查便宜。

**边界中的边界**：`isolation: isolate` 只创建层叠上下文，不改变包含块、不裁剪、没有视觉副作用（是否单独合成由浏览器决定），是"我只想隔离子元素混合模式/z-index"时的首选。这条在面试里说出来，通常能立刻区分"查过 MDN 清单"和"真用过"。

---

## 5. Top layer：凌驾于层叠顺序之上

### 5.1 谁能进 top layer

**结论**：top layer 是浏览器内部维护的一个"置顶列表"，进入其中的元素**脱离普通层叠顺序**，绘制在所有普通内容之上，且不受祖先的 `overflow`、`opacity`、`mask` 影响。

MDN 的 Glossary 定义："The **top layer** is a specific layer that spans the entire width and height of the viewport and sits on top of all other layers displayed in a web document." 并强调它是"an internal browser concept and cannot be directly manipulated from code"。

进入方式只有四种（且都要求调用**成功**）：

| 入口 | API / 标记 | 说明 |
| --- | --- | --- |
| 模态对话框 | `dialog.showModal()` | 注意 `show()` 和 `<dialog open>` **不进** top layer |
| Popover | `popover` 属性 + `showPopover()` / `popovertarget` | 非模态，但同样进 top layer |
| 全屏 | `element.requestFullscreen()` | |
| 可定制 `<select>` 的下拉选择器 | 打开时由浏览器放入 | 浏览器内部行为，作者不可直接控制 |

**边界**：进 top layer ≠ 一定可见。若元素或其祖先 `display: none`，它在列表中但不会被渲染；关闭动画期间元素可能仍留在列表里（`overlay` 属性控制"是否渲染在 top layer"），这也是 `dialog`/`popover` 退场动画需要 `transition-behavior: allow-discrete` 配合的原因。

### 5.2 顺序、::backdrop 与 z-index 的关系

**结论**：top layer 内部按**入层顺序**绘制，后加入的在上；`z-index` 不参与 top layer 之间的排序，也无法把普通内容抬到 top layer 之上。每个 top layer 元素都有一个 `::backdrop`，绘制在它**正下方**。

CSS Position 4 §3 的原文："Elements in the top layer do not lay out normally based on their position in the document; instead they generate boxes as if they were siblings of the root element. Top layer elements are rendered in the order they appear in the top layer; the last element in the top layer is rendered on top of everything else."

以及关键的隔离性："It generates a new stacking context. Its parent stacking context is the root stacking context. It is rendered as an atomic unit as if it were a sibling of the document's root." 配套的注记是："Ancestor elements with `overflow`, `opacity`, `mask`, etc. cannot affect it."

`::backdrop` 的规范行为："They're automatically rendered as a separate item in the top layer, **below their originating element**." 它的 UA 默认样式就是 `position: fixed; inset: 0;`——所以"给 `::backdrop` 设背景色就能做遮罩"是规范保证的，不是黑魔法。

```css
dialog::backdrop {
  background: rgb(0 0 0 / 0.45);
  backdrop-filter: blur(2px);   /* 可选：毛玻璃 */
}
```

**与 z-index 的关系，一句话总结**：

- top layer 与普通内容之间：**不是 z-index 比较，是"层"的包含关系**，普通内容永远在下；
- top layer 元素之间：按入层顺序，**z-index 无效**；
- top layer 元素内部：z-index 仍按常规在它自己的层叠上下文里生效。

**追问：那多层弹窗怎么办？** 后 `showModal()` 的 dialog 后入层，自然在上；如果需要"弹窗里的下拉再弹一层"，把下拉也做成 popover 或 dialog 即可，顺序由入层顺序保证，不需要维护 9999 的层级表。这也是第 6 章推荐 dialog/popover 替代"手写 div 弹窗"的核心理由。

### 5.3 最小示例：dialog 与 popover

```html
<dialog id="confirm">
  <form method="dialog">
    <p>确定删除？</p>
    <button value="cancel">取消</button>
    <button value="ok">确定</button>
  </form>
</dialog>
<button id="open">打开</button>
<script>
  const dlg = document.getElementById('confirm');
  document.getElementById('open').onclick = () => dlg.showModal(); // 进 top layer
  dlg.addEventListener('close', () => console.log(dlg.returnValue));
</script>
```

```html
<button popovertarget="menu">菜单</button>
<div id="menu" popover>我也是一个 top layer 元素，不占用文档流</div>
```

**边界**：`dialog` 自带"焦点陷阱 + Esc 关闭 + 惰性化背景"三件套，但**不带滚动锁定**（背景仍可滚动），需要自己加 `body { overflow: hidden }`；`popover` 默认支持 light-dismiss（点外部/Esc 关闭），但不锁定焦点、也不做背景惰性化。选型上：需要"必须处理才能继续"用 `dialog`，需要"轻量浮层"用 `popover`。

---

## 6. 工程实践：z-index 治理、遮挡排查与 Anchor Positioning

### 6.1 z-index 分层：把隐式层级变成显式契约

**结论**：不要在各个组件里随手写 9999，而是用一组**全局分层变量**定义"层"的语义，组件只引用语义变量，不关心具体数字。

```css
:root {
  --z-base: 0;
  --z-raised: 10;      /* 卡片悬浮、局部抬升 */
  --z-sticky: 100;     /* sticky 表头、吸顶栏 */
  --z-dropdown: 200;   /* 下拉、select、tooltip */
  --z-overlay: 300;    /* 抽屉遮罩、loading 遮罩 */
  --z-modal: 400;      /* 模态框 */
  --z-toast: 500;      /* 全局提示，最高 */
}
```

| 层 | 变量 | 典型成员 | 纪律 |
| --- | --- | --- | --- |
| 0~10 | `--z-base` / `--z-raised` | 普通内容、卡片 hover | 尽量不用 z-index，用文档序解决 |
| 100 | `--z-sticky` | sticky 表头、吸顶导航 | 只在自己的滚动容器内比较 |
| 200 | `--z-dropdown` | 下拉、tooltip、日期选择器 | 常被祖先困住，优先挂到 body |
| 300 | `--z-overlay` | 遮罩、抽屉 | 与 modal 成对出现 |
| 400 | `--z-modal` | 模态框 | 新项目优先用 `dialog` |
| 500 | `--z-toast` | 全局 Toast | 跨页面常驻，建议 Portal |

三条配套纪律：

1. **只在组件根节点设 z-index**，内部子元素不再攀比——否则层叠上下文一创建，内部数字就失效；
2. **同层留 10 的间隔**给局部微调，跨层至少留 100，避免"加一个组件就要全局改数字"；
3. **能用 top layer 就不用 z-index**：`dialog`/`popover` 天然在所有层之上，且不受祖先裁剪，是"层级治理"的终点方案。

关于变量与自定义属性的机制（继承、`@property` 注册、回退），见 [层叠、优先级、继承与 CSS 变量](cascade-specificity-and-custom-properties.md)；注意 `@layer` 只调整**声明优先级**，不改变**绘制顺序**，两者不能互相替代。

### 6.2 多层弹窗被遮挡：排查流程

**结论**：弹窗遮挡的排查顺序应该是"先分层、再定位、再上下文、最后数值"——因为 90% 的问题不在数字上。

```mermaid
flowchart TD
    A["弹窗 A 被弹窗 B 遮挡"] --> B{"两者都在 top layer？"}
    B -- "是" --> B1["按入层顺序比较<br/>后 showModal 的在上；需要更上就再开一层"]
    B -- "否" --> C{"目标元素 z-index 是否生效？"}
    C -- "否" --> C1["补 position: relative<br/>或确认它是 flex/grid item"]
    C -- "是" --> D["向上找各自最近的层叠上下文祖先"]
    D --> E["在共同祖先内比较两个分支的 z-index"]
    E --> F{"分支 z-index 已无法再调？"}
    F -- "否" --> F1["调整分支 z-index / 提升共同祖先"]
    F -- "是" --> F2["移出祖先（Portal）或改 dialog / popover"]
```

| 症状 | 最可能的原因 | 快速验证 |
| --- | --- | --- |
| 弹窗被页面内容盖住 | 弹窗 z-index 未生效（static） | computed `position` |
| 弹窗只在某个卡片内显示 | 卡片有 `transform`/`contain: paint`（fixed 被困） | 查祖先 2.5 清单 |
| 弹窗在 A 页面正常、B 页面异常 | B 页面祖先链上多了层叠上下文 | 对比两页祖先 computed |
| 第二个弹窗在第一个下面 | 手写 div 弹窗，z-index 相同靠文档序 | 看两者 z-index 与 DOM 顺序 |
| 下拉被弹窗裁掉 | 弹窗 `overflow: hidden` | 看 overflow，或把下拉挂 body |
| 移动端 Safari 层级错乱 | 合成层/3D 变换的深度排序 | 去掉 `transform-style: preserve-3d` 试 |

### 6.3 "fixed 被 transform 祖先困住"的三种修法

**结论**：这是 2.5 的工程化收尾。三种修法各有取舍：Portal 改动小、兼容最好；移除属性最省事但可能丢动画；top layer 语义最正确，但要处理兼容与焦点。

| 修法 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| ① Portal 到 body | React `createPortal` / Vue `<Teleport to="body">` | 结构上彻底脱离祖先；兼容性最好 | 事件与 React 树仍按原树冒泡（这点反而是优点）；样式作用域/SSR 水合要额外处理 |
| ② 移除包含块属性 | 去掉祖先的 `transform`/`filter`/`will-change`/`contain: paint` | 改动最小 | 失去该祖先的动画/性能优化；可把动画下移到内层元素，让"不含 fixed 子树"的层承担 transform |
| ③ 改用 dialog / popover | 用 `showModal()` 或 `popover` 进 top layer | 语义化、不受祖先裁剪与包含块影响、免 z-index 治理 | 需要处理焦点管理、滚动锁定、旧浏览器兼容（可 polyfill） |

一个常见的折中：**动画层与浮层分离**。把 `transform` 动画放在卡片内层（`card__inner`），浮层挂在 `card` 外层或直接 Portal——这样既保留动画，又不让动画祖先成为浮层的包含块。

```html
<!-- 反例：浮层被动画祖先困住 -->
<div class="card" style="transform: translateY(-4px)">
  <div class="tooltip" style="position: fixed; top: 0">我被困在卡片里</div>
</div>

<!-- 正例：动画下移，浮层挂 body -->
<div class="card">
  <div class="card__inner" style="transform: translateY(-4px)">卡片内容</div>
</div>
<div class="tooltip" style="position: fixed; top: 0">我相对视口</div>
```

### 6.4 CSS Anchor Positioning：用 CSS 做"贴边浮层"

**结论**：Anchor Positioning 让浮层直接声明"我锚定到谁、贴在它的哪一侧"，把 tooltip/下拉/popover 的定位从 JS 计算搬回 CSS，并且天然支持"空间不够时翻转"。

核心 API 四个：

| API | 作用 | 示例 |
| --- | --- | --- |
| `anchor-name` | 在锚点元素上声明名字 | `.trigger { anchor-name: --menu; }` |
| `position-anchor` | 在浮层上指定锚点 | `.menu { position-anchor: --menu; }` |
| `position-area` | 一次性声明"贴在锚点的哪个区域" | `position-area: bottom span-right;` |
| `anchor()` | 在 inset 里引用锚点的某条边 | `top: anchor(--menu bottom);` |

核心四 API 之外还有一组**延伸能力**，支持面比核心四 API 更窄：

| 延伸能力 | 作用 | 示例 | 支持面 |
| --- | --- | --- | --- |
| `anchor-scope` | 限定 `anchor-name` 的可见作用域，避免列表项/组件内重复锚点名互相串扰 | `.list { anchor-scope: --item; }` | 窄于核心 API |
| `anchor-size()` | 让浮层尺寸跟随锚点尺寸 | `width: anchor-size(--menu width);` | 窄，部分引擎缺失 |
| `position-visibility` | 锚点被裁剪或滚出视口时自动隐藏浮层 | `position-visibility: anchors-visible;` | 窄 |
| `@position-try` + `position-try` | 具名 fallback 规则集，一次声明多套"备用位置 + 样式" | `@position-try --below { top: anchor(--menu bottom); }`，再 `position-try: --below;` | 窄，部分引擎缺失 |

结论：**核心语法可用 ≠ 整块特性可用**。落地前对每个子特性单独做 `CSS.supports()` 检测（例如 `CSS.supports('position-try-fallbacks: flip-block')`、`CSS.supports('width: anchor-size(--a width)')`），别因为基础定位生效就假设 fallback 一定在。

```css
.trigger {
  anchor-name: --menu;
}
.menu {
  position: absolute;              /* 仍是绝对定位，包含块规则不变 */
  position-anchor: --menu;
  position-area: bottom span-right;
  position-try-fallbacks: flip-block;   /* 下方放不下就翻到上方 */
  margin-block-start: 6px;
}
```

**能力边界**：

- 它解决的是"相对某个锚点定位"，不是"相对视口"——所以它**仍然受 2.5 的包含块规则约束**：祖先有 `transform` 时，浮层照样被困；
- `position-try-fallbacks` 能处理溢出翻转，但复杂的碰撞检测（多浮层互相避让、跟随滚动重新计算）仍不如 Floating UI 这类 JS 库成熟；
- 与 `popover` 是天作之合：popover 负责"进 top layer + 轻关闭"，anchor positioning 负责"贴到触发按钮旁边"。

**Baseline 与覆盖率（2026-11 快照，会随版本变化）**：MDN 的 `anchor-name` 参考页标注 **Baseline 2026 · Newly available**，原文是 "Since January 2026, this feature works across the latest devices and browser versions. This feature might not work in older devices or browsers."，并带一个星号说明 "Some parts of this feature may have varying levels of support"。caniuse 的 **2026-11 快照**给出：Safari 27+ 完整支持；Chrome/Edge 125+、Firefox 147+ 标注"部分支持"；全球约 85.2% 用户处于"部分支持"区间、约 2.75% 为完整支持。这里的"部分支持"不是"核心语法全都可用"的同义词——按 caniuse 的备注与实现进度，**fallback 系列（`position-try-fallbacks`、`@position-try`）与尺寸锚定（`anchor-size()`）等子特性可能缺失**，`anchor-scope`、`position-visibility` 的支持面更窄。引用这些数字时请注明是快照，并落到具体子特性上，不要当作永久结论。

**实践建议**：把 anchor positioning 当**渐进增强**——用 `@supports (anchor-name: --a)` 检测，支持的浏览器享受纯 CSS 定位，不支持的走 JS 库或固定方向兜底。不要在 2026 年就假设它可以无条件替代 Floating UI。

### 6.5 选型表：浮层定位方案怎么选

| 场景 | 首选 | 关键点 |
| --- | --- | --- |
| 卡片角标、图片上的标签 | `position: absolute` + 父级 `relative` | 父级必须有定位；注意 padding 盒陷阱 |
| 全局悬浮按钮、常驻导航 | `position: fixed` + Portal | 检查祖先 2.5 清单 |
| 模态确认框、需要焦点陷阱 | `<dialog>` + `showModal()` | top layer，免 z-index；自己加滚动锁定 |
| 轻量菜单、tooltip | `popover` + anchor positioning | Baseline 2026 但部分支持，需按子特性 `@supports` 兜底 |
| 复杂碰撞/多浮层协同 | Floating UI / Popper | JS 计算，兼容性最稳 |
| 表格吸顶表头 | `position: sticky` + `top: 0` | 注意 overflow 与 stretch（第 3 章） |
| 全屏预览 | `requestFullscreen()` | top layer，Esc 退出 |

---

## 7. 高频追问集

**Q1：`absolute` 和 `fixed` 的包含块有什么本质差异？**
期望答案：absolute 找**最近的非 static 祖先**的 padding 盒，没有就用初始包含块；fixed 默认用**视口**。但两者共享同一条"包含块属性"规则：只要祖先有 `transform`/`filter`/`perspective`/`backdrop-filter`/`will-change`（相关属性）/`contain: paint|layout`/`container-type`/`content-visibility: auto`，该祖先就会顶替默认包含块。所以差异只在"默认值"，不在"受不受祖先影响"。

**Q2：relative 不脱离文档流，为什么能当 z-index 的锚点？**
期望答案：z-index 的生效条件是"定位元素"，relative 是最便宜的定位方式——不脱流、不影响兄弟布局、还顺带成为 absolute 子元素的包含块。它买到的是"进入定位元素集合"的资格，代价是自己的绘制会上移（附录 E.2 的第 8 步），可能覆盖相邻内容。

**Q3：sticky 和 fixed 的区别？**
期望答案：fixed 永远脱流、永远相对视口；sticky 留在文档流里，阈值内等同 relative，越过阈值后在**最近的滚动容器**边缘"钉住"，且只能在**包含块（父级）范围内**滑动。两者都总是创建层叠上下文。sticky 的三个前提：该轴有非 auto 的 inset、有滚动容器、父级有滑动空间。

**Q4：sticky 不生效，你怎么排查？**
期望答案：按四层顺序——① 有没有 `top`/`bottom`；② 祖先有没有 `overflow: hidden/auto/scroll/overlay`（特别注意 `overflow-x: hidden` 会把 `overflow-y` 算成 `auto`）；③ 父级高度是否大于元素高度；④ flex/grid 子项是否被 `stretch` 拉满。再往下是表格结构、`display: contents`、层叠被盖住。给一张决策表比背结论更有说服力。

**Q5：创建层叠上下文的方式有哪些？**
期望答案：根元素；`absolute`/`relative` + `z-index` 非 auto；`fixed`/`sticky`（无条件）；flex/grid item + `z-index` 非 auto；`opacity < 1`；`transform`/`scale`/`rotate`/`translate`/`filter`/`backdrop-filter`/`perspective`/`clip-path`/`mask` 非 none；`mix-blend-mode` 非 normal；`isolation: isolate`；`contain: layout|paint|strict|content`；`container-type: size|inline-size`；`will-change` 指定上述属性；动画 + `animation-fill-mode: forwards`；top layer 元素及其 `::backdrop`。加分点：`@container` 规则本身不创建，`overflow` 不创建。

**Q6：`z-index: 9999` 还是被遮挡，为什么？**
期望答案：z-index 只在最近的层叠上下文内部排序，子元素比的是"父级主版本号 + 自己次版本号"的复合值。祖先一旦创建层叠上下文（哪怕是 `opacity: 0.99` 或 `transform`），9999 就被关在里面。修法：找共同层叠上下文祖先、提升整枝、Portal 出去，或用 top layer。补充：对方若在 top layer，z-index 再大也没用。

**Q7：`position: fixed` 为什么不相对视口了？**
期望答案：祖先命中了"包含块属性"——`transform`、`filter`、`perspective`、`backdrop-filter`、`will-change`（相关属性）、`contain: paint|layout`、`container-type`、`content-visibility: auto`。该祖先的 padding 盒顶替了视口，fixed 随之相对祖先偏移、跟着祖先滚动，并可能被祖先的 `overflow`/`contain: paint` 裁掉。三种修法：Portal 到 body、移除属性（或把动画下移到内层）、改用 dialog/popover 进 top layer。

**Q8：给子元素 `z-index: -1`，会被父级背景盖住吗？**
期望答案：父级创建了层叠上下文时**不会**——父级背景先画完，负 z-index 子上下文紧接着画（背景之后、普通内容之前），位于父级背景之上、父级内容之下。父级没创建层叠上下文时，负 z-index 元素可能跑到更外层祖先的背景之下，表现就"消失"了。所以"z-index: -1 做背景装饰"必须确认父级是层叠上下文。

**Q9：`dialog` 和 `z-index` 是什么关系？**
期望答案：`showModal()` 的 dialog 进入 top layer，绘制在所有普通内容之上，**不参与 z-index 比较**；top layer 内部按入层顺序排序，后开的在上。dialog 内部子元素的 z-index 仍按常规在它自己的层叠上下文里生效。这也是"新弹窗方案不再需要 9999"的原因。

**Q10：为什么"给父级加个 z-index"有时能修好层级、有时更糟？**
期望答案：加 z-index 同时做两件事——让父级在兄弟间获得明确层级（可能修好），以及让父级创建层叠上下文（把子元素关进去，可能更糟）。要判断当前问题是"父级在兄弟间没层级"还是"子元素被关住了"，前者加 z-index 有效，后者要么提升整个分支、要么把子元素移出去。

---

## 8. 参考资料

MDN（均已按原文核验）：

- MDN · `position`：<https://developer.mozilla.org/en-US/docs/Web/CSS/position>（五个值的定义、sticky 阈值要求、fixed 的包含块例外）
- MDN · Layout and the containing block：<https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Display/Containing_block>（包含块四条规则、`transform`/`contain`/`will-change`/`content-visibility` 清单、行内祖先示例）
- MDN · Stacking context：<https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Positioned_layout/Stacking_context>（创建条件完整清单、嵌套与原子性、"版本号"示例）
- MDN · Top layer（Glossary）：<https://developer.mozilla.org/en-US/docs/Glossary/Top_layer>（进入 top layer 的四种入口、与 `::backdrop` 的关系）
- MDN · `anchor-name`：<https://developer.mozilla.org/en-US/docs/Web/CSS/anchor-name>（Baseline 2026 标注：2026-01 起 newly available，部分子特性支持不一）
- MDN · CSS anchor positioning：<https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Anchor_positioning>

规范条款：

- CSS2.1 §9.3 Positioning schemes（relative/absolute/fixed 的定义与过约束规则）：<https://www.w3.org/TR/CSS21/visuren.html#positioning-scheme>
- CSS2.1 §9.9 Layered presentation（z-index 与层叠上下文）：<https://www.w3.org/TR/CSS21/visuren.html#z-index>
- CSS2.1 §10.1 Definition of "containing block"：<https://www.w3.org/TR/CSS21/visudet.html#containing-block-details>
- CSS2.1 §10.3.7 Absolutely positioned, non-replaced elements（shrink-to-fit 公式）：<https://www.w3.org/TR/CSS21/visudet.html#abs-non-replaced-width>
- CSS2.1 Appendix E Elaborated description of the layering model（绘制顺序七步）：<https://www.w3.org/TR/CSS21/zindex.html>
- CSS Position 3（sticky 定义、`inset`）：<https://drafts.csswg.org/css-position-3/>
- CSS Position 4 §3 Top Layer（入层、顺序、`::backdrop` 绘制）：<https://drafts.csswg.org/css-position-4/#top-layer>
- CSS Contain 2（`contain: paint/layout` 的包含块与层叠上下文副作用）：<https://drafts.csswg.org/css-contain-2/>
- CSS Anchor Positioning Level 1：<https://drafts.csswg.org/css-anchor-position-1/>

兼容性：

- caniuse · CSS Anchor Positioning：<https://caniuse.com/css-anchor-positioning>（2026-11 数据：Chrome/Edge 125+、Firefox 147+ 部分支持，Safari 27+ 完整支持，全球约 85% 部分支持）
- caniuse · CSS position: sticky：<https://caniuse.com/css-sticky>

兄弟专题：[盒模型、BFC 与文档流](box-model-bfc-and-flow.md)、[层叠、优先级、继承与 CSS 变量](cascade-specificity-and-custom-properties.md)、[渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)、[经典布局与居中方案全解](classic-layouts-and-centering.md)、[现代选择器、Nesting 与 @scope](modern-selectors-and-nesting.md)

---

## 附：一页速记

**定位**
1. static 忽略 inset/z-index；relative 占位 + 视觉偏移；absolute 脱流 + shrink-to-fit；fixed 脱流 + 相对视口；sticky 不脱流 + 分段偏移。
2. relative 是最便宜的"z-index 锚点"：不脱流、能当 absolute 的包含块，代价是绘制上移可能盖住别人。
3. absolute 的 `width: auto` 走 shrink-to-fit（`min(max(min-content, 可用宽度), max-content)`）；`left/right` 都钉住则拉伸；过约束时 `ltr` 忽略 `right`。
4. `inset: 0` 是 `top/right/bottom/left` 的简写，已广泛可用。

**包含块**
5. 根元素 → 初始包含块（视口矩形）；static/relative/sticky → 最近块容器的内容盒；absolute → 最近定位祖先的 padding 盒；fixed → 视口。
6. absolute 的百分比相对 padding 盒：父级 `width: 400px; padding: 20px`，子级 `width: 100%` 是 440px。
7. 行内祖先做 absolute 的包含块时取首末行内盒并集，跨行时"未定义"——不要拿跨行 `<a>` 当锚点。
8. `transform`/`filter`/`perspective`/`backdrop-filter`/`will-change`/`contain: paint|layout`/`container-type`/`content-visibility: auto` 会让祖先成为 fixed 的包含块；`opacity`、`overflow` 不会。
9. 没有定位祖先时 absolute 相对 ICB，不是 `body`（body 的 8px margin 是错觉）。

**sticky**
10. 三前提：该轴有非 auto inset、有滚动容器、父级有滑动空间。
11. 失效顺序：阈值 → 祖先 overflow → 父级高度 → flex/grid stretch → 表格/`display: contents` → 被盖住。
12. `overflow-x: hidden` 会把 `overflow-y` 算成 `auto`，凭空制造滚动容器；要裁剪用 `clip`。
13. sticky 与 fixed 都总是创建层叠上下文；sticky 被盖住是层叠问题，不是定位问题。

**层叠**
14. 层叠上下文 = 绘制原子单元，内部 z-index 只在内部比较；父级是主版本号，自己是次版本号。
15. 创建方式六组：根、定位（fixed/sticky 无条件；absolute/relative + z-index）、布局项（flex/grid item + z-index）、视觉效果（opacity/transform/filter/blend/clip-path/mask）、隔离与包含（isolation/contain/container-type/will-change）、动画与 top layer。
16. `@container` 规则不创建；`overflow` 不创建；`isolation: isolate` 是最无副作用的创建方式（不裁剪、不改包含块）。
17. 七步顺序：背景边框 → 负 z-index → 块级盒 → 浮动 → 行内 → auto/0 定位 → 正 z-index。
18. `z-index: -1` 在父级创建上下文时位于父级背景之上、内容之下；父级没创建时可能"消失"。
19. z-index **本身**失效两类：没生效（非定位、非 flex/grid item）与被关住（祖先创建上下文）；top layer、原生控件、3D 深度排序属于另一类"**被更高层机制覆盖**"，不是 z-index 失效。

**Top layer 与实践**
20. 进 top layer：`dialog.showModal()`、popover、`requestFullscreen()`、可定制 select 下拉；按入层顺序排序，`::backdrop` 画在元素下方。
21. 层级治理：语义化分层变量（0/10/100/200/300/400/500），只在组件根节点设 z-index；能上 top layer 就不写 9999。
22. fixed 被 transform 困住的三修法：Portal 到 body、移除或下移属性、dialog/popover 进 top layer（各有取舍，不是简单的优先级）。
23. Anchor Positioning：`anchor-name` + `position-anchor` + `position-area` + `anchor()`，仍是 absolute，受包含块规则约束；MDN 标 Baseline 2026（2026-01 newly available），**2026-11 caniuse 快照**显示 Chrome/Edge、Firefox 仅"部分支持"（fallback、尺寸锚定等子特性可能缺失），需逐项兜底。

**一句话**
> 定位决定"相对谁动"，包含块决定"按谁的尺子量"，层叠上下文决定"谁压在谁身上"——三者由同一批属性牵动，所以修 bug 之前先问：我看到的是错位、被裁，还是被盖住？三个症状，三套机制。
