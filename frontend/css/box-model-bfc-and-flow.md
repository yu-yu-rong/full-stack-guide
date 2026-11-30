# 盒模型、BFC 与文档流

> 一句话概括：盒模型决定「一个盒子占多大」，文档流决定「盒子排在哪」，BFC 决定「哪些盒子在布局上互相看不见」——三者合起来，能解释 CSS 里最高频的三类事故：宽高算不对、间距莫名变大、父元素高度为 0。

预计阅读时间：大约 60 分钟

所属主题：[CSS 常见面试题总结](summary.md)

本文以 2026-11 的 CSS 现状为基线，规范依据 CSS2.1（§8 盒模型、§9 视觉格式化模型）与 CSS Box 3、CSS Display 3；`overflow: clip`、`contain` 等较新特性以 CSS Overflow 3 / CSS Containment 为准，兼容性以 MDN 与 caniuse 为准，版本差异单独注明。全文按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1、3、4.1、5.1~5.2、Q1~Q4 | 四层盒子、border-box、隐藏三态、margin 合并、BFC 触发条件 |
| 中级（1~3 年） | 全部，重点 1.3~1.4、2.2~2.4、4.3~4.4、5.3 | 百分比基准、min/max 顺序、IFC 与行盒、合并例外清单 |
| 高级（3 年+） | 2.3、4.4、5.4、6.2~6.4、7.2~7.4 | 行盒计算、clearance、BFC 失效边界、overflow 与包含块 |
| 选型/架构 | 1.2、3、5.4、7.2、8.1、8.4 | 全局 border-box 的代价、隐藏方案选型、BFC 的去留 |

目录：

1. 盒模型：四层结构与两种算法
2. 三种 display 类型与盒模型差异
3. 盒子的三种隐藏：display:none / visibility:hidden / opacity:0
4. margin 合并：规则、例外与修法
5. BFC：定义、触发条件与三类作用
6. 浮动与清除浮动
7. 文档流与溢出
8. 工程实践
9. 高频追问集
10. 参考资料

---

## 1. 盒模型：四层结构与两种算法

### 1.1 四层盒子

**结论**：元素盒子由内到外是 content、padding、border、margin。`width`/`height` 默认描述 **content 盒**；padding 和 border 撑大盒子；margin 只在外部占位、永远透明。

| 层 | 影响布局尺寸 | 背景绘制 | 能否为负 |
| --- | --- | --- | --- |
| content | 是（基准） | 是 | 宽高不能为负 |
| padding | 是（撑大盒子） | 是（默认画到边框盒） | 否（CSS2.1 §8.4） |
| border | 是 | 是（边框自身） | 宽度不能为负 |
| margin | 占外部空间，不属绘制区域 | 否，永远透明 | 是（CSS2.1 §8.3） |

**边界**：margin 参与排版计算，但不是可绘制部分——父元素有背景、子元素 margin 那块仍透明。`outline` 不属于盒模型也不占布局（1.5）。

### 1.2 content-box 与 border-box

**结论**：`content-box`（初始值）下 `width` 只算内容；`border-box` 下 `width` 算到边框盒（content + padding + border），margin 永不算。同一条 `width: 200px; padding: 20px; border: 5px`，前者占 250px，后者占 200px、内容只剩 150px。

```html
<div style="width:200px; padding:20px; border:5px solid #1e3a8a; box-sizing:content-box">250px</div>
<div style="width:200px; padding:20px; border:5px solid #1e3a8a; box-sizing:border-box">200px</div>
```

DevTools 量出的边框盒宽度分别是 250 / 200。

| 算法 | `width` 含义 | 边框盒 | 公式 |
| --- | --- | --- | --- |
| content-box | 内容盒 | 200 + 40 + 10 = **250** | 总宽 = width + padding×2 + border×2 |
| border-box | 边框盒 | **200** | 内容宽 = width − padding×2 − border×2 |

**边界与代价**：

- border-box 下内容盒会被**压到 0 为止**（MDN：「content box can't be negative and is floored to 0」）。`width: 10px; padding: 20px; border: 5px` 时内容为 0，边框盒仍有 50px——border-box 也不能保证「指定多宽就多宽」。
- `box-sizing` 不影响 margin，也不改变百分比基准；border-box 下 `min-width`/`max-width` 约束的也是边框盒（CSS Sizing 3，以 MDN 与实测为准）。

**实践**：全局 border-box 让 width 等于「眼睛看到的宽度」；IE quirks 的旧行为只是历史注脚。

### 1.3 百分比相对谁

**结论**：`padding-*` 和 `margin-*` 的百分比，**四个方向都相对包含块宽度**，包括 top/bottom。`height` 百分比相对包含块高度，但只有高度确定时才生效，否则计算为 `auto`。

| 属性 | 百分比基准 | 规范 |
| --- | --- | --- |
| `width` | 包含块宽度 | CSS2.1 §10.2 |
| `height` | 包含块高度（不确定则 auto） | CSS2.1 §10.5 |
| `padding-*` | 包含块**宽度** | CSS2.1 §8.4 |
| `margin-*` | 包含块**宽度** | CSS2.1 §8.3 |
| `line-height` 百分比 | 自身 `font-size` | CSS2.1 §10.8 |

**机制**：CSS2.1 §8.4 原文「... with respect to the width of the generated box's containing block, **even for 'padding-top' and 'padding-bottom'**」——垂直百分比若依赖高度会循环依赖，规范统一用宽度。

**边界与代价**：所以才有 `padding-top: 56.25%` 撑 16:9 的写法（320px 宽 → 180px 高）；代价是高度被 padding 撑出来，绝对定位的百分比基准、背景裁剪都要多想一层，现代优先 `aspect-ratio`。`height: 100%` 不生效几乎总是父级高度为 `auto`（§10.5），解法是给祖先链确定高度、用 `100dvh`，或 flex/grid 拉伸。

### 1.4 宽度计算与 min/max 介入顺序

**结论**：先算「试探宽度」，再用 `max-width` 封顶，最后用 `min-width` 托底。**min 优先于 max**：两者冲突时 min 赢。

CSS2.1 §10.4 的三步：算 tentative used width；大于 `max-width` 则用 `max-width` 重算；结果小于 `min-width` 则用 `min-width` 重算。所以 `min-width: 800px; max-width: 600px` 最终是 800px；容器 1600、max 1200、min 320 → 1200，容器 200 → 320（溢出）。

**边界与代价**：

- `min-width` 会让元素**溢出包含块**，这是小屏横向滚动的常见根因。
- flex/grid item 的 `min-width` 初始值是 `auto`（内容最小值而非 0），长单词、`nowrap`、宽表格会让 `flex: 1` 不收缩；显式 `min-width: 0` 可解，详见 [Flexbox 布局详解](flexbox-layout.md)。
- CSS2.1 明确说 min/max 对 table、table-cell 等效果「undefined」；表格宽度优先用 `table-layout: fixed` 控制。

### 1.5 负 margin 与 outline

**结论**：margin 可负，padding 不可；`outline` 不占布局、不参与盒模型，画在边框外侧，适合焦点环和调试。

负 margin 会把元素或后续内容「拉过去」：left 负值左移并增宽、top 负值上移、bottom 负值让后续上移；非替换 inline 的垂直 margin 完全不生效（§8.3）。它会造成重叠，且 §9.5.1 明确「负垂直 margin + float」的浮动位置 undefined，不要依赖精确结果。

| 维度 | border | outline |
| --- | --- | --- |
| 占布局/影响尺寸 | 是，盒模型一层 | **否** |
| 四边独立 | 能 | 不能，统一一圈 |
| 偏移 | 无 | `outline-offset`，可负 |
| 典型用途 | 视觉边框、分隔 | 焦点环、调试轮廓 |

**边界**：outline 会被祖先 `overflow` 裁剪，也不占空间——做「选中态」不会重排，做「边框」时相邻元素不让位。`outline: none` 去掉焦点环是无障碍事故，正确做法是 `:focus-visible` + 自定义 outline。

---

## 2. 三种 display 类型与盒模型差异

### 2.1 三种 display 的盒模型差异

**结论**：`block` 独占一行，宽高与四向 margin 都生效；`inline` 不吃 width/height、垂直 margin 不生效，垂直 padding/border 会画出来但不撑行盒；`inline-block` 外层行内级、内层块容器，宽高与 margin 都生效。

| 维度 | `block` | `inline` | `inline-block` |
| --- | --- | --- | --- |
| 外层角色 | 块级 | 行内级 | 行内级 |
| `width`/`height` | 生效（auto 撑满） | **不生效**（非替换） | 生效 |
| 垂直 `margin` | 生效，可合并 | **不生效** | 生效，不合并 |
| 垂直 `padding`/`border` | 撑大盒子 | 绘制但不参与行盒高度 | 撑大盒子 |
| 换行 | 独占一行 | 可跨行拆分 | 整体不拆，放不下换行 |
| 基线 | 无 | 文本基线 | 最后一个行盒基线或 bottom margin edge |
| 建立 BFC | 否（除非另有条件） | 否 | **是** |

**机制**：CSS Display 3 把 display 拆成 outer（block/inline）与 inner（flow/flow-root/table/flex/grid）：`block` = `block flow`，`inline` = `inline flow`，`inline-block` = `inline flow-root`。

**边界与代价**：inline-block 的元素间会有**空白间隙**（源码换行被渲染成一个空格），修法是父级 `font-size: 0` 再复位子元素，或改用 flex；空内容的 inline-block 基线是 bottom margin edge，与旁边文字对不齐（2.4）。给 inline 硬写 width 没反应不是 bug，是 §10.3.1「The 'width' property does not apply」。

### 2.2 inline 的宽高与 padding

**机制**：给 `span` 写 `width: 200px; height: 80px; margin: 40px 0; padding: 20px`：宽高被忽略、垂直 margin 无效，但上下 padding/边框会画出来**压到相邻行**，行距不变。非替换 inline 的宽度由文本决定（§10.3.1），高度由字体决定（§10.6.1）；§10.6.1 明确「vertical padding, border and margin ... has nothing to do with the 'line-height'. But only the 'line-height' is used when calculating the height of the line box.」跨行拆分时，拆分处的 padding/border/margin 不绘制（§9.4.2），要加垂直空间应使用 `line-height` 或改 inline-block/block + padding。

**IFC（行内格式化上下文）**：块容器只包含行内级内容时建立 IFC，行盒、strut、基线对齐、`vertical-align` 都是 IFC 的规则；块容器同时含块级与行内级内容时，行内内容先被包进匿名块盒，再在匿名块盒里建立 IFC。float、inline-block、绝对定位元素内部各自建立独立的格式化上下文（float/absolute 为 BFC，inline-block 为 BFC 根），所以它们内部的浮动与行盒不会影响外部。

### 2.3 line-height 与行盒

**结论**：行盒高度由所有 inline 盒的 `line-height`、替换元素/inline-block 的 margin box 高度、块容器的 strut 共同决定，取最大值；inline 盒内容区高度由字体决定，`line-height` 与内容区之差是 leading，平均分到上下叫 half-leading。

**机制**：CSS2.1 §10.8 规定每个行盒以一个「零宽虚构 inline 盒」开始，继承块容器的字体和 `line-height`，称为 **strut**。所以一行里只有一张图片时，块容器的 `line-height` 也参与行盒高度——这是 img 底部空隙的来源之一。

| 写法 | 计算值 | 继承给子元素 | 子元素 12px 时行高 |
| --- | --- | --- | --- |
| `line-height: 1.5` | 倍数 | 数字 1.5 | 18px（按自身字号重算） |
| `line-height: 150%` | 父 20px × 150% = 30px | 长度 30px | 30px（不随字号变） |

**无单位数字按每个元素自己的 font-size 重算；百分比和长度在父元素上就算死、直接继承**。所以给 `body` 设 `line-height: 1.5` 安全，设 `150%` 会让子元素继承固定像素。替换元素和 inline-block 不按 `line-height` 算高度，按自己的 margin box 参与；`line-height` 小于 `font-size` 时字形溢出 content area，视觉上「切字」。

### 2.4 替换元素、基线对齐与 img 底部空隙

**结论**：`img` 是 inline 替换元素，基线是 **bottom margin edge**；行盒按字体在基线下方预留 descender，于是图片底部出现几像素空隙。三种修法：`display: block`、`vertical-align: top/bottom`、父级 `font-size: 0`/`line-height: 0`。

**现象**：给一张图片外包一层带背景的 `div`（`font: 16px/1.5 system-ui`），图片下方会露出几像素背景色；缝隙高度随 `font-size`、`line-height` 变化。

**机制**：CSS2.1 §10.8.1 规定 inline 替换元素的基线是 bottom margin edge。图片底边贴基线，基线下方还要容纳字体 descender，行盒因此留出空间；父容器 strut 也参与，所以缝隙高度随 `font-size`/`line-height` 变化。

```css
img { display: block; }                          /* A：最干净，但不能与文字并排 */
img { vertical-align: bottom; }                  /* B：与文字同行；top 也可 */
.frame { font-size: 0; line-height: 0; }         /* C：去掉 strut，子元素要复位 */
```

**边界**：`vertical-align` 只对 inline-level 和 table-cell 生效；`middle` 只是把空隙分摊，未必消除。父容器是 flex/grid 时，图片被 blockify 成 item，**空隙自动消失**。inline-block 的基线更绕：有行内内容取最后一个行盒基线，没有行内内容或 `overflow` 不是 `visible` 时取 bottom margin edge（§10.8.1）。

**实践/追问**：替换元素（`img`/`video`/`canvas`/`iframe`/`input`）有固有尺寸，inline 时宽高与垂直 margin 都生效；非替换元素（`div`/`span`）没有。图片配 `max-width: 100%; height: auto`，保留 `width`/`height` 属性或 `aspect-ratio` 防 CLS。

---

## 3. 盒子的三种隐藏：display:none / visibility:hidden / opacity:0

**结论**：三者的隐藏层级不同——`display:none` 从布局与可访问性树中移除；`visibility:hidden` 保留布局但不绘制、不可交互；`opacity:0` 只是透明，布局、命中测试、焦点、读屏都还在。

| 方案 | 占布局 | 绘制 | 可点击/命中测试 | 可聚焦 | 无障碍树 | 创建层叠上下文 |
| --- | --- | --- | --- | --- | --- | --- |
| `display: none` | 否 | 否 | 否 | 否 | 否（节点移除） | 否 |
| `visibility: hidden` | 是 | 否 | 否 | 否（通常不可聚焦） | 通常否（从可访问性树移除） | 否 |
| `opacity: 0` | 是 | 否（透明） | 是 | 是 | 是 | 是 |

**`visibility` 可继承，且子元素能恢复**：父元素 `visibility: hidden` 后，子元素可写 `visibility: visible` 重新显示；`display: none` 的子树根本不生成盒子，子元素没有任何办法「恢复」。

**`opacity: 0` 仍然活着**：它仍可点击、可聚焦、可被读屏朗读，只是看不见。要近似「隐藏」，需要 `pointer-events: none` 阻止命中、`aria-hidden="true"` 移出可访问性树、`tabindex="-1"` 阻止键盘聚焦；现代更推荐用 `inert` 一次性处理交互与可访问性。注意 `opacity` 是组透明度，子元素写 `opacity: 1` 也不能从父级的 0 里「逃出来」。

**代价**：`opacity < 1`（包括 0）会创建层叠上下文，元素通常仍参与合成与绘制；动画/滤镜场景还可能被提升为合成层，所以「透明」不等于「零成本」。

**面试怎么答**：按六维回答——占位、绘制、命中、焦点、无障碍、层叠；再补一句「display:none 是布局级移除，visibility:hidden 是绘制级隐藏，opacity:0 只是透明」。

---

## 4. margin 合并：规则、例外与修法

### 4.1 三种合并

**结论**：块轴方向相邻的 margin 合并成一个，取最大（有负值时正负相加）。三种典型：相邻兄弟的 bottom + top；父子的 top + top（或 bottom + bottom）；空元素自身 top + bottom。

**机制**：CSS2.1 §8.3.1 定义「adjoining margins」：两个 margin 属于**同一 BFC 内的 in-flow 块级盒**，之间没有行盒、clearance、padding、border 分隔，且是以下任一组合：父 top 与第一个 in-flow 子元素的 top；父 bottom 与下一个 in-flow 兄弟的 top；最后一个 in-flow 子元素的 bottom 与父的 bottom（**父 `height` 为 `auto`**）；不建立新 BFC、`min-height: 0`、`height: 0/auto`、无 in-flow 子元素的盒子的 top 与 bottom。

```html
<div class="parent"><div class="child">child</div></div>
<div class="sibling">sibling</div>
<style>
  .parent  { background: #dbeafe; }
  .child   { margin-top: 40px; height: 60px; background: #93c5fd; }
  .sibling { margin-top: 20px; height: 40px; background: #c7d2fe; }
</style>
```

`.child` 的 40px 上 margin 与父的 0 上 margin 合并，**整个 margin 跑到父元素外面**——父背景从 child 边框顶边开始，上方 40px 透明；child 的 0 下 margin 与 sibling 的 20px 合并成 20px。

| 情形 | 条件 | 表现 |
| --- | --- | --- |
| 相邻兄弟 | A bottom 与 B top 相邻，无分隔 | 间距 = max，不是相加 |
| 父子 | 上：父无 border-top/padding-top/行内内容/clearance；下：父 height auto 且无 border-bottom/padding-bottom | 子 margin 跑到父外，父背景盖不住 |
| 空元素 | 无 border/padding/height/内容，且无 in-flow 子元素 | top/bottom 自合并，高度 0，margin 仍占位 |

### 4.2 合并结果

**结论**：全正取最大；有正有负，取「最大正数 + 最负负数」；全负取最负。

CSS2.1 §8.3.1：结果为各 margin 的最大值；有负值时「the maximum of the absolute values of the negative adjoining margins is deducted from the maximum of the positive adjoining margins」。

| 参与合并 | 20、30 | 20、−30 | −20、−30 | 20、−10、−30 |
| --- | --- | --- | --- | --- |
| 结果 | 30 | −10 | −30 | −10 |

### 4.3 不发生合并的清单

| 场景 | 是否合并 | 原因 |
| --- | --- | --- |
| `float` / `absolute` / `fixed` | 否 | float 的 margin 不与任何盒子合并（§8.3.1）；绝对定位脱离文档流 |
| `inline-block` / `table-cell` | 否 | 不是 in-flow 块级盒 |
| flex/grid **item** | 否 | 父容器是 flex/grid 格式化上下文 |
| BFC 根（overflow 非 visible、flow-root、contain） | 与其子元素不合并 | 子元素在另一个 BFC |
| 根元素 `html` / 有 clearance 的元素 | 否 / 与前兄弟不合并 | root margin 不合并；clearance 阻止 adjoining |
| 水平方向 | 从不合并 | 合并只发生在块轴 |

**边界**：「水平不合并」严格说是「块轴才合并」——`writing-mode: vertical-rl` 下水平 margin 会合并。flex/grid **容器内部**不合并，但容器自身仍可能与外部兄弟合并。`body { margin: 0 }` 后顶部仍有空白，常是 `h1` 的 margin-top 与 body 合并跑到 html 外，给 body 加 `padding-top` 或 `flow-root` 可解。

### 4.4 父子合并的修法与代价

| 手法 | 原理 | 代价 |
| --- | --- | --- |
| 父 `padding-top` 或 `border-top: 1px solid transparent` | 分隔 | 父高 +1px，背景多一条 |
| 父 `overflow: hidden/auto` | BFC | 裁剪溢出/阴影；滚动容器；可能破坏 sticky |
| 父 `display: flow-root` | BFC，语义明确 | Safari 13+；无裁剪（推荐） |
| 父 `display: flex/grid` | 新格式化上下文 | 子元素 blockify，布局模型改变 |
| 父 `contain: layout` | 独立格式化上下文 | 成为 abs/fixed 包含块，尺寸计算变化 |

**边界与代价**：`flow-root` 不是「消除间距」，而是「把间距收进父内部」——视觉距离仍是 40px，父背景会覆盖原来透明那段。若设计意图是「父内部留白」，应直接用父 `padding-top`。clearfix 用 `display: table` 而非 `block`，也是因为块级伪元素的 margin 可能继续合并（6.4）。

---

## 5. BFC：定义、触发条件与三类作用

### 5.1 定义

**结论**：BFC 是一块独立的块级布局区域：内部盒子垂直排列、垂直 margin 在内部合并、左外边缘贴包含块、内部浮动被包住；同时它的边框盒不与外部浮动重叠。它不是属性，只能由特定条件创建。

CSS2.1 §9.4.1 原文：

> Floats, absolutely positioned elements, block containers (such as inline-blocks, table-cells, and table-captions) that are not block boxes, and block boxes with 'overflow' other than 'visible' (except when that value has been propagated to the viewport) establish new block formatting contexts for their contents.

**机制**：BFC 是「块级布局的作用域」：内部垂直排列、margin 合并；边界上浮动出不去、外部浮动进不来、margin 穿不过去。MDN 归纳为 contain internal floats、exclude external floats、suppress margin collapsing。它只约束布局，不约束绘制/层叠/继承/定位（5.4）。

### 5.2 触发条件完整清单

| 触发条件 | 规范出处 | 代际/备注 |
| --- | --- | --- |
| 根元素 `html` | CSS2.1 §9.4.1（隐含）+ MDN | 文档根永远是 BFC |
| `float` 非 `none` | CSS2.1 §9.4.1 | 浮动自身建 BFC |
| `position: absolute/fixed` | CSS2.1 §9.4.1 | 绝对定位元素 |
| `display: inline-block` / `table-cell` / `table-caption` | CSS2.1 §9.4.1（非块盒的块容器） | 行内级块容器、单元格/标题 |
| `overflow` 非 `visible`（未传播到视口） | CSS2.1 §9.4.1 | hidden/auto/scroll；**clip 除外**；body 的 overflow 传播到视口后 used value 为 `visible` |
| `display: flow-root` | CSS Display 3 §2.2 | Safari 13+ |
| flex item / grid item（item 自身不是 flex/grid/table 容器时） | CSS Flexbox 1 §4、CSS Grid 1 §6；MDN | 独立格式化上下文，效果等价 BFC |
| `contain: layout/paint/content` / `container-type` 非 normal | CSS Containment 1/3 | 布局/绘制包含、查询容器 |
| 多列容器 / `column-span: all` | CSS Multi-column 1；MDN | `column-count/width` 非 auto；`column-span: all` 不在多列容器内也成立 |
| **不触发**：`overflow: clip` | CSS Overflow 3 §3.1 | 原文：Unlike hidden, this value does not cause the element to establish a new formatting context |
| **不触发**：`contain: size` / `contain: style` | CSS Containment 1 | `layout`/`paint`/`content` 会建 BFC；`size`/`style` 只做尺寸/样式包含，不建（陷阱项） |

**边界与代价**：

- **`body { overflow: hidden }` 常常不建 BFC**：CSS Overflow 3 规定 body 的值被传播到视口后，「The element from which the value is propagated must then have a used overflow value of `visible`」。也就是说，body 的 **computed value 仍是 `hidden`**，但传播到视口后其 **used value** 被强制为 `visible`，因此它不建立 BFC。要稳定让 body 成 BFC，用 `display: flow-root`。
- **`overflow: hidden` 不等于不能滚动**：它是滚动容器，可被 JS 设置 `scrollTop`、可 `scrollIntoView`。`overflow: clip` 则是纯裁剪：非滚动容器、不建 BFC；需要 BFC 时用 `display: flow-root` + `overflow: clip`。

### 5.3 三类作用与两栏自适应

**结论**：三个实用作用——包住内部浮动（父高度不塌陷）、阻止跨边界 margin 合并、不被外部浮动覆盖（自适应两栏）。本质相同：BFC 根与外部浮动/margin 之间有一道布局边界。

作用一：父 `flow-root` 后 auto 高度包含浮动，不加则父高 0（6.2）。作用二：父子不同 BFC，margin 不 adjoining，父背景覆盖那段间距。

作用三：不被浮动覆盖。

```html
<div class="layout">
  <aside class="sidebar">侧栏 200px</aside>
  <main class="content">主内容自适应，文字从侧栏右侧开始排。</main>
</div>
<style>
  .sidebar { float: left; width: 200px; background: #cbd5e1; }
  .content { display: flow-root; background: #e2e8f0; }
</style>
```

**机制**：CSS2.1 §9.5：「The border box of ... an element in the normal flow that establishes a new block formatting context ... must not overlap the margin box of any floats in the same block formatting context as the element itself.」浏览器让 BFC 根的边框盒避开浮动，`width: auto` 时缩到浮动旁边，形成自适应宽度。

**边界与代价**：给 BFC 元素写死 `width: 100%` 就没有可缩余地，通常被挤到浮动下方——自适应两栏依赖 `width: auto`。BFC 只避开**同一 BFC 内**的浮动；两栏高度不等时背景不会自动拉齐。现代替代是 grid 的 `200px 1fr` 或 flex（见 [Grid 布局与 Subgrid](grid-layout-and-subgrid.md)）。

### 5.4 「独立渲染区域」辨析

**结论**：BFC 隔离的是**块级布局**（浮动、margin、宽度避让），不是渲染、层叠、继承或定位。

| 常见说法 | 是否成立 | 准确解释 |
| --- | --- | --- |
| 包浮动 / 断跨边界 margin / 不被浮动覆盖 | ✅ | 三作用都成立 |
| 隔离样式/继承 | ❌ | color、font、自定义属性照常继承，选择器照常命中 |
| 创建层叠上下文 | ❌ | BFC 本身不创建；float/absolute、`contain: paint` 的层叠是另外规则 |
| 包含 absolute/fixed、阻止 fixed 逃逸 | ❌ | 包含块是最近定位祖先；fixed 需要 transform/filter/contain: paint 才能关住 |
| 裁剪溢出 | ⚠️ 看触发方式 | `overflow: hidden` 裁剪；`flow-root` 不裁剪 |

**机制**：BFC 是视觉格式化模型的概念；层叠上下文属于 position/z-index；包含块属于定位布局；绘制隔离属于 `contain: paint`/`isolation`。`overflow: hidden` 看似「什么都能关住」，是因为它同时做了三件事：建 BFC、裁剪、成为滚动容器；换成 `flow-root` 后 absolute 子元素仍会跑出去、阴影仍会被裁，不是「flow-root 不是 BFC」，而是它没有裁剪能力。

---

## 6. 浮动与清除浮动

### 6.1 float 的机制

**结论**：float 按 CSS2.1 §9.3 属于 out-of-flow，块级盒子排布时当它不存在，父元素 auto 高度也不算它；但**行盒会为它缩短**，文字因此绕排。

CSS2.1 §9.3：「An element is called out of flow if it is floated, absolutely positioned, or is the root element.」

CSS2.1 §9.5：「Since a float is not in the flow, non-positioned block boxes created before and after the float box flow vertically as if the float did not exist. However, the current and subsequent line boxes created next to the float are shortened as necessary to make room for the margin box of the float.」

**边界与代价**：

- **float 在 flex/grid 容器里失效**：item 会被 blockify，`float`/`clear` 对 item 没有效果（Flexbox 规范）。老代码的 float 塞进 flex 容器会「突然不浮了」。
- 负 margin + float 的位置在 CSS2.1 中是 undefined（§9.5.1）；float 不参与父元素 auto 高度，是高度塌陷的根源。
- 原始用途是图文绕排，今天仍成立（`shape-outside` 还能做非矩形绕排）；但整页栅格已被 flex/grid 取代。

**实践/追问**：回答「float 算不算脱离文档流」要分两层：规范上算，行为上仍影响行盒，不能像 absolute 一样完全无视。

### 6.2 浮动导致的父元素高度塌陷

**结论**：父 `height: auto` 时，计算高度只看 in-flow 内容，浮动不参与，所以「只有浮动子元素」的父元素高度为 0；背景、边框、后续内容都错位。

| 修法 | 原理 | 代价 |
| --- | --- | --- |
| 父 `display: flow-root` | BFC，auto 高度含浮动 | Safari 13+；无裁剪（首选） |
| 父 `overflow: hidden/auto` | BFC | 裁剪/滚动容器/破坏 sticky |
| clearfix 伪元素 | 末尾生成清除浮动的块 | 额外伪元素 |
| 父 flex/grid | 子成 item，浮动失效，父高度包含 | 布局模型改变，float 语义丢失 |
| 父固定 height | 手动指定 | 内容变化就错位 |

**边界**：`flow-root` 只解决「父包住浮动」，不解决「两栏等高」；`overflow: hidden` 还会裁掉阴影、下拉菜单、transform 溢出部分。

### 6.3 clear 与 clearance

**结论**：`clear: left/right/both` 让块级元素的上边框边落到指定方向所有先前浮动的下外边缘之下；浏览器为此引入 clearance，clearance 阻止 margin 合并，且可为负。

- `clear` 在 CSS2.1 中**只适用于块级元素**；给 inline 写 clear 不应期待效果。
- 先假设 `clear: none` 算出「假想上边框位置」，没越过相关浮动就引入 clearance；「Clearance inhibits margin collapsing and acts as spacing above the margin-top of an element」，可为零或负。
- clear 只对**同一 BFC 内、源顺序在前**的浮动生效（§9.5.2：「does not consider floats inside the element itself or in other block formatting contexts」）。

### 6.4 clearfix 的三代演进

| 代 | 写法 | 原理 | 代价 |
| --- | --- | --- | --- |
| 1 | `overflow: hidden` | 父成 BFC，高度含浮动 | 裁剪/滚动容器/破坏 sticky/打印丢内容 |
| 2 | `::after { content:""; display:table; clear:both }` | 末尾生成清除浮动的表格盒 | 额外伪元素；IE6/7 还需 `zoom: 1`（历史） |
| 3 | `display: flow-root` | 显式 BFC | Safari 13+；无裁剪/滚动副作用 |

**机制**：第二代用 `display: table` 而非 `block`，是因为块级伪元素的 margin 可能继续与父/前兄弟合并，表格盒不参与块级 margin 合并，能稳定作「最后一道墙」。

**边界**：clearfix 只解决「父包含浮动」，不解决「两栏等高」——短列背景不会自动拉齐。现代应优先 flex/grid；「清除浮动几种方式」按 BFC、clear 伪元素、父级定高、flex/grid 四类答，再补代价，比背「四种方法」更有区分度。

---

## 7. 文档流与溢出

### 7.1 正常流、浮动与定位

**结论**：`static`/`relative` 在正常流里占位；`sticky` 也占位，只相对滚动容器偏移；`absolute`/`fixed` 完全脱离，不占位、不影响兄弟和行盒；`float` 脱离正常流，不影响块级排布，但影响行盒。

```mermaid
flowchart TD
    A["元素"] --> P{"position ?"}
    P -- "absolute / fixed" --> G["完全脱离：不占位<br/>不影响兄弟与行盒<br/>float 计算为 none"]
    P -- sticky --> F["正常流 + 相对滚动容器偏移"]
    P -- "static / relative" --> B{"float 非 none ?"}
    B -- 是 --> C["浮动：脱离正常流<br/>块级排布当它不存在<br/>行盒为它让位"]
    B -- 否 --> E["正常流"]
```

| 方案 | 在正常流 | 占位 | 影响兄弟 | 影响行盒 | 包含块 |
| --- | --- | --- | --- | --- | --- |
| `static` / `relative` | 是 | 是（relative 原位置保留） | relative 只做视觉偏移 | 是 | 最近块容器 / 自身原位置 |
| `absolute` | 否 | 否 | 否 | 否 | 最近定位祖先 |
| `fixed` | 否 | 否 | 否 | 否 | 视口（或 transform/filter/contain 祖先） |
| `sticky` | 是 | 是 | 是 | 是 | 最近滚动容器 + 包含块 |
| `float` | 否（out-of-flow） | 不占块级高度 | 块级兄弟当它不存在 | **是，行盒缩短** | 最近块容器 |

**边界与代价**：`relative` 偏移不改变占位，会留下「原位空洞」；`absolute` 的包含块是最近的非 static 祖先，**不是最近的 BFC**（5.4）；`fixed` 遇到祖先有 `transform`、`filter`、`perspective`、`contain: paint` 时包含块变成该祖先，不再贴视口；`sticky` 需要阈值和滚动容器，祖先有 `overflow: hidden/auto/scroll` 时相对该祖先滚动，常表现为「完全不粘」。

### 7.2 overflow 的五个值

**结论**：`visible` 不裁剪；`hidden` 裁剪且是滚动容器（可 JS 滚动）、建 BFC；`clip` 裁剪但不是滚动容器、不可滚动、**不建 BFC**；`auto` 按需滚动；`scroll` 始终显示滚动条。

| 值 | 裁剪 | 滚动容器 | 可编程滚动 | 建 BFC | 典型用途 |
| --- | --- | --- | --- | --- | --- |
| `visible` | 否 | 否 | 否 | 否 | 默认 |
| `hidden` | 是 | **是** | 是 | **是** | 裁剪 + BFC；`text-overflow` |
| `clip` | 是 | **否** | 否 | **否** | 纯视觉裁剪，配 `flow-root` |
| `auto` | 按需 | 是 | 是 | 是 | 滚动区域 |
| `scroll` | 是 | 是 | 是 | 是 | 始终显示滚动条 |

**机制**：CSS Overflow 3 §3.1 对 `clip` 的定义：「Like `hidden`, but the box is not a scroll container ... Unlike `hidden`, this value does not cause the element to establish a new formatting context」。`hidden` 虽不显示滚动条，但仍是滚动容器，`scrollTop = 100` 会生效。

**边界与代价**：

- **轴耦合**：一轴 `visible`、另一轴 `scroll/auto` 时 `visible` 计算成 `auto`；`clip` 与 `scroll/auto` 组合时 `clip` 变 `hidden`。所以单独写 `overflow-x: hidden` 往往让 y 也变成 `auto`。
- `overflow` 只裁剪「包含块在该元素内部」的后代；绝对定位子元素的包含块若是外部定位祖先，不会被裁。

### 7.3 滚动容器、scrollbar-gutter 与滚动锚定

**结论**：`overflow: auto/scroll/hidden` 创建滚动容器（`hidden` 也是，只是不显示滚动条；`clip` 不是）；经典滚动条占布局空间，`scrollbar-gutter: stable` 预留空间避免抖动；浏览器默认开启滚动锚定，内容在上方变化时自动调整 `scrollTop`，可用 `overflow-anchor: none` 关闭。

- **scrollbar-gutter**：`stable` 始终预留滚动条宽度，`stable both-edges` 两侧都留；CSS Overflow 3 §5.2 规定设在根元素时应用到视口，且**不从 body 传播**。
- **滚动锚定**：`overflow-anchor: none` 可关闭；Chromium/Firefox 支持，Safari 以 caniuse 为准。`stable` 会在没有滚动条时也留空白；模态框锁滚动时 `overflow: hidden` 会让页面因滚动条消失而抖动，配 `scrollbar-gutter: stable` 缓解。

### 7.4 溢出与包含块

**结论**：`overflow` 只裁剪包含块在裁剪元素内部的后代，不改变包含块；`transform`/`filter`/`contain: paint` 会创建包含块并裁剪；fixed 后代只有遇到这些祖先才会被「关住」。

| 属性/值 | abs 包含块 | fixed 包含块 | 裁剪后代 | 层叠上下文 |
| --- | --- | --- | --- | --- |
| `transform` 非 none | 是 | **是** | 否 | 是 |
| `filter` 非 none | 是 | **是** | 视 filter region | 是 |
| `contain: paint` | 是 | **是** | 是（padding 边） | 是 |
| `overflow: hidden` | 否 | 否 | 仅包含块在其内的后代 | 否 |

**机制**：包含块是定位概念（absolute → 最近非 static 祖先的 padding box；fixed → 视口或 transform 等祖先）；裁剪是绘制概念。两者不是一回事，所以「BFC 包不住 absolute 子元素」是正常现象。`transform` 创建包含块会让 fixed 后代「变成 absolute」，是移动端弹窗/全屏遮罩失效的高频原因；`contain: paint` 裁剪到 padding 边，阴影和 focus ring 可能被切。排查「fixed 不贴视口」沿祖先链找 transform/filter/`will-change: transform`/`contain: paint`，完整规则见 [定位、包含块与层叠上下文](positioning-containing-block-and-stacking.md)。

---

## 8. 工程实践

### 8.1 全局 border-box 的收益与代价

```css
*,
*::before,
*::after { box-sizing: border-box; }
```

| 收益 | 代价/边界 |
| --- | --- |
| `width: 100px` 就是占 100px，符合设计稿 | 按 content-box 写死的第三方组件宽度会变窄 |
| 百分比列 + padding 不溢出 | 内容盒可能被压到 0 |
| 表单（多数 UA 默认 border-box）与普通元素统一 | margin 仍不计入，百分比仍按包含块 |
| 少写 `calc(100% - 40px)` | 绝对定位 offset 仍相对 padding box |

**机制**：`box-sizing` **不继承**，所以伪元素必须显式列出，否则 `::before`/`::after` 仍是 content-box。`inherit` 变体把选择权下放，第三方组件可自己写 `content-box` 并让子树继承。border-box 不是无条件正确：需要 `width` 直接表达纯内容宽度、或让文本容器按 `ch` 单位对齐时，content-box 的语义更直观；但在以布局为目的的代码里，border-box 仍是默认选择。

### 8.2 表单、替换元素与表格的特殊性

| 元素 | 默认 display | 默认 box-sizing | 注意 |
| --- | --- | --- | --- |
| `div`/`p` | block | content-box | 普通块级盒 |
| `span` | inline | content-box | 宽高/垂直 margin 不生效 |
| `img` | inline | content-box | 替换元素，有固有尺寸，底部有空隙 |
| `input` | inline-block | border-box | 固有宽度来自 `size` |
| `select`/`button` | inline-block | border-box | 跨浏览器样式差异大 |
| `table` / `td` | table / table-cell | border-box（td 以实测为准） | `border-collapse` 影响边框宽度 |

**机制**：

- MDN 明确列出 `table`、`select`、`button` 以及部分 `input` 类型默认 `border-box`；文本框在主流 UA 也是，但历史差异正是全局重置的理由。`input` 的固有宽度来自 `size`，填满容器写 `width: 100%`。
- 替换元素：`img`/`video`/`canvas`/`iframe` 的宽高由固有尺寸或 HTML 属性决定；`object-fit` 控制内容如何缩放，不影响盒模型。HTML 的 `width`/`height` 还给浏览器提供 `aspect-ratio`，用于预留空间防 CLS。
- 表格：`table-layout: auto` 下单元格宽度是内容协商结果，设了 `width` 也可能被撑开；`table-layout: fixed` 才按第一行严格分配。`border-collapse: collapse` 让相邻边框合并，渲染宽度可能是设定值的一半。

**边界**：给 `input` 设 height 时 border-box 内含 padding/border，content 高度变小；`td` 的 `width: 100px` 在 auto 布局下不保证生效；`textarea` 可被用户 resize。表格不要用来做「等高布局」。

### 8.3 margin 合并排查清单

1. 橙色 margin 画在父背景内还是外？在外 → 父子合并。
2. 父有无 border/padding/行内内容/clear？有 → 不应合并。
3. 父 height 是否 auto？底部合并只在 auto 时发生。
4. 有无空元素？top/bottom 自合并可能吃掉间距。
5. 父级是否 flex/grid？是 → item 不合并，预期要改；是否同时用 gap 和 margin？两者叠加。
6. UA 默认 margin 是否重置？`p`/`h1`/`ul`/`body` 会参与。

**实践/追问**：先判断「间距属于父的 padding 还是子的 margin」，再选修法：`flow-root` 修父子合并，`padding` 表达「父内部留白」，`gap` 表达「item 间距」。

### 8.4 BFC 在现代布局中还需要吗

**结论**：flex/grid 的 item 天然是独立格式化上下文，浮动被包含、margin 不合并，两栏用 grid 一行就够；「用 `overflow: hidden` 造 BFC」多数场景已过时。但 BFC 本身没消失：`flow-root` 仍是「块布局 + 包含浮动」的正解，遗留代码、图文绕排、`text-overflow` 仍需要它。

| 场景 | 现代方案 | 还需要 BFC 吗 |
| --- | --- | --- |
| 两栏自适应 | `grid-template-columns: 200px 1fr` | 不需要 |
| 父元素包住浮动 | `display: flow-root` | **需要**（flow-root 就是 BFC） |
| 单行省略号 | overflow hidden + nowrap + text-overflow | 需要 overflow（同时是 BFC） |
| 布局/绘制隔离与性能 | `contain: layout` / `contain: paint` | 用 contain，不用 overflow |

**什么时候不该用**：不要为了「隔离样式」建 BFC——它不隔离继承、选择器、层叠；不要用 `overflow: hidden` 当万能 BFC——裁剪、滚动容器、破坏 sticky、打印丢内容；不要在 flex/grid 已解决问题的场景硬套 BFC；不要用 BFC 包 absolute 子元素——包含块规则不认 BFC。

---

## 9. 高频追问集

**Q1：标准盒模型和 IE 盒模型有什么区别？`box-sizing` 影响 `min-width` 吗？**
期望答案：content-box 的 width 只算内容，总宽 = width + padding + border；border-box 的 width 算到边框盒，内容 = width − padding − border，margin 永不算。IE quirks 行为类似 border-box，但 `box-sizing` 是标准属性（IE8+）。border-box 下 min/max-width 也约束边框盒；内容盒 floor 到 0，所以 width 小于 padding+border 时元素不会消失。

**Q2：`width: 100%` 加 padding 为什么溢出？`padding-top: 56.25%` 又为什么能撑 16:9？**
期望答案：content-box 下 100% 只作用内容盒，padding/border 另加，总宽超过包含块；解法是 border-box、`calc(100% - 2*padding - 2*border)` 或父级 padding。padding 百分比四个方向都相对**包含块宽度**（§8.4），top/bottom 也不例外，所以 56.25% 是宽度的 9/16，能撑出等比；现代优先 `aspect-ratio`。height 百分比相对包含块高度，高度不确定时计算为 auto，所以 `height: 100%` 常失效。

**Q3：父子 margin 合并怎么产生？怎么消除？代价？**
期望答案：父无 border-top/padding-top/行内内容/clearance 时，第一个 in-flow 子元素的 top margin 与父 top margin adjoining，合并后跑到父外；父 height auto 且无 border-bottom/padding-bottom 时，最后一个子元素 bottom margin 与父合并。消除：`flow-root`（推荐）、`overflow: hidden`（裁剪/滚动容器）、padding/border（改尺寸）、flex/grid（改模型）、`contain: layout`。空元素无 border/padding/height/内容时 top 与 bottom 自合并。

**Q4：BFC 是什么？触发条件？三个作用？**
期望答案：CSS2.1 §9.4.1 定义的独立块级布局区域，内部垂直排列、margin 合并、浮动被包含、边框盒避开外部浮动。触发：CSS2.1 的 float、absolute/fixed、inline-block、table-cell/caption、overflow 非 visible；后来的 flow-root、flex/grid item（自身不是 flex/grid/table 容器时）、contain（layout/paint/content；size/style 不建）、container-type、多列容器、column-span: all。作用：包含浮动、阻止跨边界 margin 合并、不被浮动覆盖（两栏）。`overflow: clip` 不建 BFC。

**Q5：BFC 能隔离样式、包住 absolute 子元素、创建层叠上下文吗？**
期望答案：都不能。BFC 只隔离块级布局；继承、选择器、CSS 变量照常穿透；层叠上下文由 position+z-index、transform、contain: paint、isolation 创建；absolute 后代的包含块是最近定位祖先；fixed 要 transform/filter/contain: paint 才能关住。准确说法是「独立格式化上下文/布局隔离」，不是「独立渲染区域」。

**Q6：img 底部空隙怎么来的？三种修法适合什么场景？**
期望答案：img 是 inline 替换元素，基线是 bottom margin edge，行盒按字体留 descender，所以底部有缝。`display: block` 最干净，适合独立图片；`vertical-align: top/bottom` 适合与文字同行；父级 `font-size: 0`/`line-height: 0` 消除 strut，需复位子元素。`vertical-align: middle` 只是把空隙分摊；flex/grid 容器会自动 blockify，缝隙消失。

**Q7：`overflow: hidden` 和 `overflow: clip` 有什么区别？flex/grid 时代还需要 BFC 吗？**
期望答案：hidden 裁剪且是滚动容器（可 JS 滚动），建 BFC；clip 裁剪但不是滚动容器、不可滚动，CSS Overflow 3 §3.1 明确不建 BFC，可配 `overflow-clip-margin`；需要 BFC 时用 `flow-root + clip`。轴耦合：一轴 visible、另一轴 scroll/auto 时 visible 计算成 auto。现代 flex/grid item 已是独立格式化上下文，两栏、等高不需要 BFC；但块布局包含浮动、`text-overflow`、遗留代码、图文绕排仍需要。

---

## 10. 参考资料

MDN（属性行为以此为准）：[CSS box model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model)、[Mastering margin collapsing](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model/Mastering_margin_collapsing)、[box-sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing)、[BFC](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_display/Block_formatting_context)、[overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)、[line-height](https://developer.mozilla.org/en-US/docs/Web/CSS/line-height)；display、position、contain、outline、float、vertical-align 等以 MDN CSS 参考为准。

规范条款：CSS2.1 §8 Box model、§8.3.1 Collapsing margins、§8.4 Padding、§9.3 Positioning schemes、§9.4.1 Block formatting contexts、§9.4.2 Inline formatting contexts、§9.5 Floats、§9.5.2 clear、§10.4 min/max width、§10.6.1 inline 高度、§10.8 行高、§11.1.1 Overflow；CSS Display 3 §2.2（flow-root）；CSS Overflow 3 §3.1（hidden/clip）、§5.2（scrollbar-gutter）；CSS Containment 1/3；CSS Flexbox 1 §4、CSS Grid 1 §6；CSS Multi-column 1；CSS Color 3 · opacity（层叠上下文）。

兼容性以 caniuse 为准：[box-sizing](https://caniuse.com/css3-boxsizing)、[flow-root](https://caniuse.com/flow-root)、[overflow](https://caniuse.com/css-overflow)。

兄弟专题：[定位、包含块与层叠上下文](positioning-containing-block-and-stacking.md)、[层叠、优先级、继承与 CSS 变量](cascade-specificity-and-custom-properties.md)、[Flexbox 布局详解](flexbox-layout.md)、[Grid 布局与 Subgrid](grid-layout-and-subgrid.md)、[经典布局与居中方案全解](classic-layouts-and-centering.md)

---

## 附：一页速记

1. 四层 content→padding→border→margin；width/height 默认指 content 盒；margin 透明可负，padding 不可负。
2. content-box 总宽 = width+padding+border；border-box 的 width 含 padding/border，内容 = width−padding−border，floor 到 0。
3. padding/margin 百分比四向都相对包含块宽度；height 百分比在高度不确定时为 auto。
4. 宽度顺序 tentative→max→min，**min 赢 max**；flex/grid item 的 `min-width: auto` 常需改 0。
5. block 宽高/垂直 margin 生效；inline 宽高与垂直 margin 无效，垂直 padding 只画不撑行盒；inline-block = 行内级 + 块容器 + BFC。
6. 行盒高度由 line-height、替换元素/inline-block 的 margin box、strut 决定；inline 垂直 padding 与 line-height 无关。
7. img 基线 = bottom margin edge → 底部空隙；修法 block / vertical-align / font-size:0。
8. margin 合并三种：相邻兄弟、父子（底部要求父 height auto）、空元素自合并；只在块轴、同一 BFC、in-flow 块级盒。
9. 合并结果：全正取 max；有负取「最大正 + 最负负」；全负取最负。
10. 不合并：float、absolute/fixed、inline-block、flex/grid item、BFC 根、根元素、有 clearance、table-cell、块轴之外。
11. 修父子合并：flow-root（首选）、overflow（裁剪）、padding/border、flex/grid、contain: layout。
12. BFC §9.4.1：内部垂直排列、margin 合并、浮动被包含、边框盒避开外部浮动；MDN 三句 contain/exclude/suppress。
13. 触发：float、absolute/fixed、inline-block、table-cell/caption、overflow 非 visible；flow-root、flex/grid item（自身不是 flex/grid/table 容器时）、contain（layout/paint/content；size/style 不建）、container-type、多列、column-span: all。**`overflow: clip` 不建 BFC**。
14. 三作用：包浮动、断跨边界 margin 合并、不被浮动覆盖（两栏依赖 width:auto）。
15. BFC 是布局隔离，不是渲染隔离：不隔离继承/层叠，不包 absolute/fixed；`body{overflow:hidden}` 的 computed 仍是 hidden，但传播到视口后 used value 被强制为 visible，所以不建 BFC。
16. float 是 out-of-flow 但缩短行盒；父 auto 高度不计浮动→塌陷；clear 只对块级、同 BFC、前面的浮动生效。
17. clearfix：overflow hidden → ::after + display:table + clear:both → flow-root。
18. overflow：hidden 裁剪 + 滚动容器 + BFC；clip 裁剪 + 非滚动容器 + 不建 BFC；轴耦合让 visible 变 auto。
19. 全局 `*, *::before, *::after { box-sizing: border-box }`；现代布局优先 flex/grid，块布局包含浮动用 flow-root。
20. IFC：块容器只含行内内容时建立；行盒、strut、基线、vertical-align 都是 IFC 规则；float/inline-block/absolute 内部各自建立独立格式化上下文。
21. 隐藏三态：display:none 不占位/不绘制/不可交互/不在 a11y 树；visibility:hidden 占位不绘制、不可交互、子元素可 visible 恢复；opacity:0 布局/命中/焦点/读屏全保留，且创建层叠上下文。

> 盒模型回答「多大」，文档流回答「在哪」，BFC 回答「和谁一起排」。
