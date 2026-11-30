# 经典布局与居中方案全解

> 一句话概括：CSS 布局面试题表面在问"代码怎么写"，实际在问"这个盒子处在哪个格式化上下文、浏览器用哪条方程解出它的位置"——居中是"剩余空间归谁"，两栏/三栏是"固定与自适应如何分配"，圣杯与双飞翼则是"DOM 顺序、视觉顺序、占位"三者冲突时的历史解法；把这三层讲清，绝大多数布局题都能现场推导。

预计阅读时间：大约 65 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：以 2026-11 的现代 CSS 为基线（flex / grid / aspect-ratio / clamp 已广泛可用）；历史方案（float、table-cell、绝对定位 + 负 margin）保留用于面试对照，并注明现代替代与代价。文中示例不引入框架；除特别说明外按默认 `content-box` 计算。

本文按「结论 → 机制 → 边界/代价 → 实践/追问」展开：每节先给可背的结论，再拆浏览器如何算出位置，再指出什么时候不成立，最后落到可运行代码与面试表达。单个模型的 API 细节见 [Flexbox 布局详解](flexbox-layout.md)、[Grid 布局与 Subgrid](grid-layout-and-subgrid.md)、[盒模型、BFC 与文档流](box-model-bfc-and-flow.md)、[定位、包含块与层叠上下文](positioning-containing-block-and-stacking.md)、[响应式、单位体系与移动端适配](responsive-units-and-adaptation.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.2、2.7、4.1~4.2、7（Q1~Q4） | 每种居中适合什么元素、flex/grid 三栏、sticky footer、移动端 100vh |
| 中级（1~3 年） | 全部，重点 1.4、2.5~2.8、3、4.3~4.6 | `inset:0 + margin:auto` 方程、圣杯/双飞翼推演、`min-height:0`、sticky 失效 |
| 高级（3 年+） | 1.4、2.8、5.4、6 | 规范条款、可访问性顺序、瀑布流现状、hack 的长期代价 |
| 选型/架构 | 2.1、3.1、6.1~6.2 | 什么场景必须 flex/grid、兼容性底线、何时允许保留老方案 |

目录：

1. 居中全表：先问"谁被居中"
2. 两栏/三栏：固定 + 自适应，以及圣杯、双飞翼
3. 等高列与对齐
4. 页面骨架：sticky footer、dvh、独立滚动、sticky header、弹窗与抽屉
5. 常见 UI 细节
6. 选型、可访问性与边界
7. 高频追问集
8. 参考资料

---

## 1. 居中全表：先问"谁被居中"

**结论**：居中不是一个属性，而是「对齐容器 + 对齐方式 + 尺寸约束」的组合。拿到题先回答三件事：

1. **被居中对象**：块级盒、行内内容（文字/图标）、替换元素（img/video/iframe），还是整块多行文本？
2. **尺寸是否已知**：定宽定高、内容决定，还是完全未知？
3. **是否允许脱离文档流**：flex/grid 子项仍在流内；absolute/fixed 脱流并失去占位。

最常见的失分不是"不知道属性"，而是把 `margin:0 auto` 套在 `width:auto` 的块上，或用 `line-height` 居中多行文字——两者都是"方程无解"，不是"属性没记熟"。

### 1.1 水平居中

| 方案 | 核心代码 | 适用对象 | 尺寸前提 | 脱流 | 代价/边界 |
| --- | --- | --- | --- | --- | --- |
| `text-align` | 父级 `text-align:center` | 行内内容、inline-block | 无 | 否 | 只居中行内内容，不居中块盒；会继承 |
| `margin: 0 auto` | `width:320px;margin-inline:auto` | 定宽块 | `width ≠ auto` | 否 | `width:auto` 时填满，auto 边距为 0；float/absolute 无效 |
| flex | `display:flex;justify-content:center` | flex 子项 | 容器有宽度 | 否 | 主轴方向；多子项作为一组居中 |
| grid | `display:grid;justify-items:center` | grid 子项 | 容器有宽度 | 否 | item 在网格区域内水平居中；`place-items` 会同时管垂直 |
| absolute + 左右 0 + margin auto | `left:0;right:0;margin-inline:auto;width:320px` | 脱流定宽块 | `width` 确定 | 是 | 需要定位祖先；宽度未知会解成"填满"（1.4） |
| absolute + 50% + translateX | `left:50%;transform:translateX(-50%)` | 脱流、宽度未知 | 无 | 是 | transform 创建层叠上下文/包含块；可能半像素发虚 |
| table-cell | 父级 `display:table-cell` + 子项 inline-block | 老代码 | 无 | 否 | 匿名表格盒；子项 margin 失效 |

- **`margin:auto` 的本质是解方程**：包含块宽度减去左右 margin、border、padding、width，剩余空间在左右 auto margin 间平分（CSS 2.1 §10.3.3）。`width:auto` 时方程先解 width，盒子填满，没有剩余空间。
- **`text-align` 作用于行内格式化上下文**：`inline-block` 是行内级盒，会被父级居中；块级盒的 margin box 完全不受影响。flex 单个子项的 `margin-inline:auto` 会吸走主轴剩余空间，且优先于 `justify-content`。

```mermaid
flowchart TD
    A["要水平居中的是谁？"] --> B{"行内内容 / inline-block？"}
    B -- 是 --> C["父级 text-align: center"]
    B -- 否 --> D{"块级盒且宽度确定？"}
    D -- 是 --> E{"仍在文档流内？"}
    E -- 是 --> F["margin-inline: auto"]
    E -- 否 --> G["absolute + left/right: 0<br/>+ margin-inline: auto"]
    D -- 否 --> H{"允许脱流？"}
    H -- 否 --> I["flex / grid<br/>justify-content / place-items"]
    H -- 是 --> J["left: 50% + translateX(-50%)"]
```

### 1.2 垂直居中

| 方案 | 核心代码 | 适用对象 | 尺寸前提 | 脱流 | 代价/边界 |
| --- | --- | --- | --- | --- | --- |
| `line-height` | `height:48px;line-height:48px` | 单行文字 | 单行不换行 | 否 | 多行总高超出；字体度量导致视觉不完美 |
| table-cell + `vertical-align` | 父级 `display:table-cell;vertical-align:middle` | 任意内容 | 父级有高度 | 否 | margin 失效；匿名表格；现代用 flex/grid |
| flex | `display:flex;align-items:center` | flex 子项 | 容器有高度 | 否 | 多行要配 `align-content`；超高时两端被裁 |
| grid | `display:grid;align-items:center` | grid 子项 | 容器有高度 | 否 | 子项在网格区域内居中 |
| absolute + 上下 0 + margin auto | `top:0;bottom:0;margin-block:auto;height:60px` | 脱流定高 | `height` 确定 | 是 | 高度 auto 会解成填满 |
| absolute + 50% + translateY | `top:50%;transform:translateY(-50%)` | 脱流、高度未知 | 无 | 是 | transform 副作用 |
| inline `vertical-align` | `display:inline-block;vertical-align:middle` | 行内级盒 | 无 | 否 | 对齐"基线 + 半个 x-height"，不是行盒中心 |

**为什么垂直比水平难**：正常流块级盒的高度由内容决定，父级没有"剩余高度"；普通流内块设上下 auto margin，CSS 2.1 §10.6.3 规定计算为 0。只有绝对定位（方程含 top/bottom）或 flex/grid（对齐属性分配剩余空间）才存在"剩余高度"。

两个高频边界：

- **`line-height` 只对单行成立**：容器 48px、`line-height:48px` 时单行行盒正好填满；换行成两行总高 96px，溢出。`line-height` 小于字形高度还会上下溢出。
- **`vertical-align:middle` 不是"居中"**：它把行内盒中点对齐到"父级基线 + 半个 x-height"；图片基线是下外边距边缘，下方会留降部空隙。图标文字精确对齐用 flex。table-cell 的 `vertical-align` 只对单元格生效，`height` 是最小高度，margin 不适用。

### 1.3 完全居中

| 方案 | 核心代码 | 尺寸前提 | 脱流 | 适用/代价 |
| --- | --- | --- | --- | --- |
| flex | `display:flex;align-items:center;justify-content:center` | 容器有宽高 | 否 | 最通用；超高时两端被裁 |
| grid `place-items` | `display:grid;place-items:center` | 容器有宽高 | 否 | 单子项最简；轨道 1fr 也能居中 |
| grid `place-content` | `display:grid;place-content:center` | 轨道必须 auto | 否 | 居中"轨道组"；写 1fr 就失效 |
| absolute + inset 0 + margin auto | `position:absolute;inset:0;margin:auto;width:...;height:...` | 宽高确定 | 是 | 不依赖 transform；尺寸未知不成立 |
| absolute + 50% + translate | `left:50%;top:50%;transform:translate(-50%,-50%)` | 无 | 是 | 未知尺寸浮层通用；transform 副作用 |
| table-cell + line-height | 父级 `table-cell;vertical-align:middle` + 子项 `line-height` | 单行 | 否 | 仅老代码/邮件 |

```css
.center-flex   { display: flex; align-items: center; justify-content: center; min-height: 100dvh; }
.center-grid   { display: grid; place-items: center; min-height: 100dvh; }
.center-tracks { display: grid; place-content: center; min-height: 100dvh; }
.center-abs    { position: relative; height: 100dvh; }
.center-abs > .a { position: absolute; inset: 0; margin: auto; width: 320px; height: 180px; }
.center-abs > .b { position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); }
```

`place-content` 对齐"轨道组"，`place-items` 对齐"item 在轨道内"。Chromium 实测（400×200 容器、100×60 子项）：

| 容器配置 | 子项位置 | 原因 |
| --- | --- | --- |
| `place-content:center`（auto 轨道） | x=150,y=70 | 轨道按内容大小，剩余空间分给轨道组 |
| `place-items:center` | x=150,y=70 | 子项在撑满容器的区域内居中 |
| `place-content:center;grid-template-columns:1fr` | x=0，垂直居中 | 1fr 吃掉全部剩余宽度 |

选型一句话：**未知尺寸、流内 → flex/grid `place-items`；脱流且宽高确定 → `inset:0 + margin:auto`；未知尺寸浮层 → `50% + translate`；多轨道整体居中 → `place-content`，但别写 1fr。**

### 1.4 为什么 `inset:0 + margin:auto` 能居中

**结论**：绝对定位盒的位置由约束方程决定；`left/right/width` 都非 auto 时，左右 margin 都是 auto 就"取相等值"，剩余空间被平分；垂直同理。四个 inset 为 0 等于要求 margin box 填满包含块，宽高固定后只剩 margin 能吸收剩余量。

CSS 2.1 §10.3.7 规定：`left/width/right` 都非 auto、且左右 margin 都是 auto 时，两个 margin 取相等值；§10.6.4 的垂直版本措辞相同。代入 1000×600 包含块、300×200 盒子：

```text
水平：0 + ml + 300 + mr + 0 = 1000 → ml = mr = 350
垂直：0 + mt + 200 + mb + 0 = 600 → mt = mb = 200
盒子左上角 (350,200)，中心 (500,300)，正好是包含块中心。
```

| 条件 | 结果 |
| --- | --- |
| 宽高确定 | 两个方向各自平分剩余空间 |
| 非替换元素 `width:auto` | 方程改解 width，盒子填满（实测 400×200 容器里的 div 变成 400×200） |
| 替换元素宽高 auto | 用固有尺寸，auto margin 吸收剩余，仍居中 |
| 盒子比包含块大 / 祖先有 transform | 水平按 direction 一侧归零、垂直忽略 bottom；包含块可能变成祖先，基准改变 |

**为什么负 margin 版本要求尺寸已知**：

```css
.old-center {
  position: absolute; left: 50%; top: 50%;
  width: 300px; height: 200px;
  margin-left: -150px; margin-top: -100px;
}
```

`left:50%` 相对包含块；`margin-left:-150px` 是固定像素，宽度一改就要改。更隐蔽的是 `margin-left:-50%`——**百分比 margin 解析的是包含块宽度，不是自身宽度**，只有自身宽恰好是包含块一半时才碰巧成立。`translate` 的百分比才相对自身 border box，所以未知尺寸可用；`inset:0 + margin:auto` 则要求宽高确定。

---

## 2. 两栏/三栏：固定 + 自适应，以及圣杯、双飞翼

### 2.1 三栏到底难在哪

**结论**：三栏 = 两个定宽 + 一个自适应。难点是同时满足四个约束：**主内容 DOM 靠前**（解析/SEO/读屏）、**视觉上左右夹住主栏**、**三栏等高**、**窄屏不崩**。

```mermaid
flowchart LR
    subgraph DOM["DOM 顺序（解析 / Tab / 读屏）"]
      M1["main"] --> L1["left"] --> R1["right"]
    end
    subgraph VIS["视觉顺序"]
      L2["left"] --- M2["main"] --- R2["right"]
    end
    DOM -. "CSS 重排：order / grid-area / 负 margin" .-> VIS
```

总纲：**CSS 只能改"画在哪"，不能改 DOM 顺序**；Tab 与读屏都跟 DOM 走。圣杯/双飞翼的价值就是"主内容 DOM 在前，视觉上左右栏在两侧"。

| 方案 | DOM 主栏优先 | 默认等高 | 自适应 | 现代定位 |
| --- | --- | --- | --- | --- |
| flex | 需 `order` | 是 | `flex:1` | 推荐 |
| grid | 天然（`grid-area`） | 是 | `minmax(0,1fr)` | 推荐 |
| float + margin | 否 | 否 | margin 抵消 | 只读老代码 |
| absolute + left/right | 可以 | 否（侧栏不撑高） | 是 | 特定场景 |
| 圣杯/双飞翼 | 是 | 需额外处理 | 是 | 面试/历史 |

### 2.2 flex 版三栏

HTML 顺序是 `main → left → right`：

```css
.layout { display: flex; min-height: 100dvh; }
.main   { flex: 1 1 0; min-width: 0; padding: 24px; }
.left   { flex: 0 0 200px; order: -1; background: #f1f5f9; }
.right  { flex: 0 0 150px; background: #f1f5f9; }
```

- `flex:1 1 0` 吃剩余空间，`flex:0 0 200px` 不伸不缩；`order:-1` 把左栏视觉提前，三栏默认等高。
- **`min-width:0` 不能省**：子项默认 `min-width:auto`，长 URL/代码块会把主栏撑破。
- **`order` 只改视觉**：Tab 仍是 main → left → right（2.8）；窄屏要显式改纵向并重置 `order`。

两栏同理：`.sidebar{flex:0 0 240px}` + `.main{flex:1;min-width:0}`；左栏在前时 DOM 与视觉一致，可访问性最好。

### 2.3 grid 版三栏

```css
.layout {
  display: grid;
  grid-template-columns: 200px minmax(0, 1fr) 150px;
  grid-template-areas: "left main right";
  min-height: 100dvh;
}
.main  { grid-area: main; min-width: 0; padding: 24px; }
.left  { grid-area: left; background: #f1f5f9; }
.right { grid-area: right; background: #f1f5f9; }
```

- DOM 可以 main 第一，areas 把它放进第二列；`minmax(0,1fr)` 防止 1fr 轨道被长内容撑破。
- 单行轨道在 `min-height:100dvh` 下拉伸 → 三栏等高；窄屏改单列 areas。
- 区域必须矩形、每行列数一致；`grid-auto-flow:dense` 会回填空洞，交互内容不要用。

### 2.4 float + margin

```css
/* 两栏 */
.layout { display: flow-root; }          /* BFC 包住浮动 */
.sidebar { float: left; width: 240px; }
.main { margin-left: 240px; }            /* 数值必须等于侧栏宽 */

/* 三栏 */
.left  { float: left;  width: 200px; }
.right { float: right; width: 150px; }
.main  { margin: 0 150px 0 200px; }      /* 左值 ≥ 左栏宽、右值 ≥ 右栏宽 */

/* absolute：侧栏不撑高，父级给最小高度 */
.layout { position: relative; min-height: 100dvh; padding: 0 150px 0 200px; }
.left   { position: absolute; inset: 0 auto 0 0; width: 200px; }
.right  { position: absolute; inset: 0 0 0 auto; width: 150px; }
```

- 浮动不撑开父级，父级要 BFC，否则 footer 上移；三栏不自动等高，margin 与栏宽强耦合，主栏通常只能放最后。
- absolute 版侧栏不参与父级高度，父级要靠主栏或 `min-height` 撑开；`float:right` 的视觉位置可能与 DOM 相反，Tab 仍按 DOM。现代 float 只剩文字环绕和读老代码。

### 2.5 圣杯布局：逐步推演

**结论**：圣杯 = 容器左右 padding 占位 + 三栏 float + 左栏 `margin-left:-100%` 上提 + 左栏 `relative` 偏移 + 右栏负 `margin-right` 上提。核心是"主栏 DOM 第一，左右栏用负 margin 叠到主栏两侧，再用 padding 把主栏内容让出来"。

```html
<div class="container">
  <main class="center">主内容</main>
  <aside class="left">左栏</aside>
  <aside class="right">右栏</aside>
</div>
```

```css
body { min-width: 550px; }                 /* padding 350 + 主栏最小 200 */
.container {
  padding-left: 200px;
  padding-right: 150px;
  overflow: hidden;                        /* BFC；也可 display:flow-root */
  background: #eef2f7;
}
.container > .center,
.container > .left,
.container > .right { float: left; min-height: 200px; }
.center { width: 100%; background: #fff; }
.left   { width: 200px; margin-left: -100%; position: relative; right: 200px; background: #dbeafe; }
.right  { width: 150px; margin-right: -150px; background: #dbeafe; }
```

视口 1200、内容区 850 的推演：

| 步骤 | 操作 | 几何结果 | 为什么 |
| --- | --- | --- | --- |
| 0 | 三栏按 main、left、right 全部 float:left；未加负 margin | main 占满 850，left/right 掉到下一行 | 同一行没有剩余空间 |
| 1 | 容器 padding 200/150 | 内容区 x=200~1050 | 给左右栏预留"外部位" |
| 2 | left `margin-left:-100%`（-850） | left 的 margin box 外宽 = 200−850 = −650（负值），因此不必掉行；margin box 落在 center 之后的内容右缘 x=1050，border box 被拉回 x=200~400 | 浮动放置使用 margin box 外宽，负宽让它与 center 同处一行 |
| 3 | left `relative; right:200px` | 视觉移到 x=0~200 | 相对定位只改绘制，不改浮动布局，正好落进左 padding |
| 4 | right `margin-right:-150px` | margin box 外宽 = 150−150 = 0，border box 伸进右 padding x=1050~1200 | 负 margin-right 压掉自身宽度，浮动贴到内容右缘 |
| 5 | 容器 `overflow:hidden` | 包住三栏 | BFC 阻止高度塌陷 |

Chromium headless 实测：container 0~1200、center 200~1050（宽 850）、left 0~200、right 1050~1200（宽 150）。

三个必须讲清的机制：

- **`-100%` 相对谁、为什么能上提**：相对包含块的**内容宽度**（850px），不是主栏自身；`margin-left:-100%` 让 `.left` 的 margin box 外宽变成 200−850=−650（负值），浮动放置时不再另起一行，margin box 落在 center 之后的内容右缘（page 1050）；同一负 margin 把 border box 拉回 page 200~400。主栏不是 `width:100%` 时，`-100%` 不再等于主栏宽，左栏就不会贴到主栏左缘。
- **右栏为什么负 `margin-right`**：`margin-right:-150px` 把 margin box 外宽压成 0，border box 伸进容器右 padding（page 1050~1200）。负值不足栏宽时，右栏的实际落点依赖浮动放置规则，会压在主栏右缘附近而不是贴容器右缘，不要依赖这种写法。
- **左栏为什么 `relative`**：`-100%` 只把它提到内容区左缘（x=200），再进 padding 必须靠相对偏移；相对定位不影响其他浮动，所以右栏不需要。

**边界与代价**：

- 容器 padding、栏宽、负 margin、`right` 偏移四处强耦合；主栏加 padding/border 会破坏 `width:100%` 等式，`content-box` 下直接溢出。
- 主栏背景只覆盖 x=200~1050，padding 区域是容器背景；float 不自动等高。
- `overflow:hidden` 会裁阴影/下拉/吸顶元素，可用 `display:flow-root` 替代；`min-width:550px` 在更窄视口出现横向滚动，响应式应改单列。
- 主栏 DOM 第一利于读屏，但左导航在 Tab 顺序中排在主内容之后。

### 2.6 双飞翼布局：逐步推演

**结论**：双飞翼与圣杯前两步相同，区别在"占位"放进主栏内部：主栏内套一层 inner，用 inner 的左右 margin 让出侧栏宽；侧栏不再定位，右栏用负 `margin-left` 上提。主栏背景仍可全宽。

```html
<div class="container">
  <main class="main"><div class="main-inner">主内容</div></main>
  <aside class="left">左栏</aside>
  <aside class="right">右栏</aside>
</div>
```

```css
.container { display: flow-root; background: #eef2f7; }
.main       { float: left; width: 100%; background: #fff; }
.main-inner { margin: 0 200px; min-height: 200px; }
.left  { float: left; width: 200px; margin-left: -100%; background: #dbeafe; }
.right { float: left; width: 200px; margin-left: -200px; background: #dbeafe; }
```

| 步骤 | 操作 | 几何结果 | 为什么 |
| --- | --- | --- | --- |
| 0 | 三栏 float:left | main 独占 0~1200，left/right 掉下一行 | `width:100%` |
| 1 | left `margin-left:-100%` | left 提到 0~200 | 负 margin 上提一行 |
| 2 | right `margin-left:-200px` | right 提到 1000~1200 | margin box 归零，浮动贴右端 |
| 3 | inner `margin:0 200px` | 内容 200~1000，main 背景仍全宽 | 占位在主栏内部，不依赖容器 padding |
| 4 | 容器 `flow-root` | 包住三栏 | BFC |

实测：main 0~1200、inner 200~1000、left 0~200、right 1000~1200。

| 维度 | 圣杯 | 双飞翼 |
| --- | --- | --- |
| 占位位置 | 容器左右 padding（外部） | 主栏 inner margin（内部） |
| 侧栏定位 | 左栏 `relative`；右栏负 `margin-right` | 纯 float + 负 margin，无定位 |
| DOM/背景 | 3 层；主栏背景只覆盖内容区 | 4 层；主栏背景可全宽 |
| 可维护性 | 数值四处耦合，相对偏移难调试 | 纯 margin 直观，但多一层 DOM |

**"为什么要占位三列"**：主栏 `width:100%`，左右栏靠负 margin 叠在主栏上；不预留空间，文字就会被侧栏盖住。圣杯把预留放在容器 padding，双飞翼放在主栏 inner margin（主栏盒子仍占满整行）。两种都必须让左右栏有确定宽度，因为负 margin 的数值取自栏宽——"三列占位"本质是"三列宽度必须彼此知晓"。

### 2.7 grid 版圣杯与 flex 版三栏

2.3 的 `grid-template-areas:"left main right"` 就是现代圣杯：主栏 DOM 第一、视觉第二列，响应式把 areas 改成 `"main" "left" "right"`。flex 版等价写法是 `main{flex:1 1 0;min-width:0}` + 左栏 `order:-1` + 右栏 `flex:0 0 150px`。需要二维区域/列轨道/subgrid → grid；只需一维、窄屏易切纵向 → flex。两者都默认等高，都比圣杯少一个数量级的魔法数字。

### 2.8 HTML 顺序、SEO 与可访问性

**结论**：DOM 顺序影响解析、SEO 与读屏；Tab/读屏严格跟 DOM。`order`、`grid-area`、float、`absolute`、`row-reverse` 都只改视觉，唯一同时改变两者的是调整 DOM 本身。

WCAG 1.3.2（有意义顺序）与 2.4.3（焦点顺序）直接相关。实践：左栏是导航时，DOM 写 left → main → right 更符合键盘预期，可用"跳到主内容"链接补偿；主内容必须第一时，接受 Tab 先穿过主内容，不要用正 `tabindex` 修补。`grid-auto-flow:dense` 只用于非交互画廊。

---

## 3. 等高列与对齐

### 3.1 谁在默认等高

| 方案 | 机制 | 条件 | 代价 |
| --- | --- | --- | --- |
| flex | `align-items:stretch`（默认） | 子项交叉轴尺寸 auto、未设 `align-self` | 拉伸的是盒子；内容不会自动分布 |
| grid | `align-items:normal` → stretch | 子项高度 auto | 同行同高，不同行独立 |
| table | 同一行 cell 等高 | `display:table-cell` | margin 失效、匿名表格、语义差 |
| float | 不等高 | — | 需要 padding 大法或背景层 |
| absolute | 不等高 | — | 侧栏不撑高，父高由主栏决定 |

### 3.2 卡片等高 + 底部按钮

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 16px;
}
.card { display: flex; flex-direction: column; border: 1px solid #e2e8f0; border-radius: 8px; overflow: hidden; }
.card-cover { width: 100%; aspect-ratio: 16 / 9; object-fit: cover; }
.card-body { flex: 1; padding: 12px; min-width: 0; }
.card-footer { margin-top: auto; padding: 12px; border-top: 1px solid #e2e8f0; }
```

grid 行高由最高卡片决定，卡片默认 stretch；卡片内部 flex column，`.card-body{flex:1}` 或 footer `margin-top:auto` 吸收剩余高度。封面不用 `aspect-ratio` 时高度不一，看起来"没对齐"；长文本要 `min-width:0`；内容溢出要 `min-height:0 + overflow:auto`。

### 3.3 底部对齐与分布

| 目标 | flex | grid |
| --- | --- | --- |
| 一行内全部底部对齐 | `align-items:flex-end` | `align-items:end` |
| 单项底部 | `align-self:flex-end` | `align-self:end` |
| 卡片按钮贴底 | 卡片 flex column + `margin-top:auto` | `grid-template-rows:auto 1fr auto` |
| 两端分布 | `justify-content:space-between` | 同 |
| 垂直均分 | 子项 `flex:1` | `grid-auto-rows:1fr` |

### 3.4 `padding-bottom` 大法（伪等高）

```css
.equal-row { overflow: hidden; }
.equal-col {
  float: left; width: 33.3333%;
  padding-bottom: 9999px;   /* 背景向下延伸 */
  margin-bottom: -9999px;   /* 把后续内容拉回 */
  background: #eef2f7;
}
```

每列背景向下延伸 9999px，负 margin 把下一个元素的起点拉回，父级 `overflow:hidden` 裁掉多余部分，视觉上三列齐平。代价：布局/绘制区域多出 9999px；`overflow:hidden` 裁阴影/下拉/sticky；只是背景"看起来等高"，内容并未等高；数值是魔法数。现代直接用 flex/grid stretch。

### 3.5 内容多少不一的策略

等高卡片用 stretch + 卡片 flex column；超高用 `min-height:0 + overflow:auto`；允许不等高走瀑布流（5.4）；侧栏与主栏等高用 stretch。

---

## 4. 页面骨架

### 4.1 sticky footer

**结论**：三种现代写法，本质都是"主区域吃掉剩余高度，footer 自然落底"。

```css
/* A. flex column + main flex:1 */
body { margin: 0; min-height: 100dvh; display: flex; flex-direction: column; }
main { flex: 1; }

/* B. flex column + footer margin-top:auto */
body { min-height: 100dvh; display: flex; flex-direction: column; }
footer { margin-top: auto; }

/* C. grid: auto 1fr auto */
body { margin: 0; min-height: 100dvh; display: grid; grid-template-rows: auto 1fr auto; }
```

A 适合 header/main/footer 三段式；B 适合结构不固定、footer 可能在别处；C 适合行结构清晰。经典负 margin 仅老代码：`height:100%` 链 + footer 高度魔法数，内容溢出易重叠。边界：用 `min-height` 而非 `height`；`body` 默认 8px margin 要清零；内容超出视口时页面应继续长高并滚动；`100dvh` 随地址栏变化（4.2）。

### 4.2 `100vh`、`dvh`、`svh`、`lvh`

**结论**：`vh` 等价于 `lvh`（大视口，地址栏收起时的高度）。地址栏出现时可视区变小，`100vh` 元素底部被遮；`dvh` 跟随动态视口，`svh` 取最小视口（栏可见），`lvh` 取最大视口。首屏必须完整用 `svh`，全屏层跟随用 `dvh`，稳定背景用 `lvh`/`vh`。

MDN：

> `vh` is equivalent to `lvh`, representing the viewport-percentage length unit based on the large viewport size.

MDN 同时指出，`dvh` 的尺寸不稳定，即使视口本身没有变化。

| 单位 | 参照 | 稳定性 | 适用 |
| --- | --- | --- | --- |
| `vh` | 大视口（= `lvh`） | 固定 | 桌面；移动端慎用 |
| `svh` | 小视口（地址栏可见） | 固定 | 首屏必须完整显示 |
| `lvh` | 大视口（地址栏隐藏） | 固定 | 全屏背景，允许被遮挡 |
| `dvh` | 当前动态视口 | 随地址栏变化 | 全屏弹层/抽屉；避免动画 |

支持（caniuse 2026-10）：`dvh` 全球约 **96.16%**；Chrome 108 / Firefox 101 / Safari 15.4 起。回退：

```css
.hero { min-height: 100vh; min-height: 100svh; }
```

边界：`dvh` 滚动时会变化，可能触发重排，别拿它做持续动画；`100%` 需要父级高度确定；`svh` 在地址栏收起后留白，`lvh` 可能被地址栏遮底；iOS 行为随版本变化，真机验证。

### 4.3 侧边栏独立滚动

**结论**：必须给侧栏"确定高度 + `overflow:auto`"，并解除 flex/grid 子项的自动最小尺寸。

```css
/* flex */
.app { display: flex; height: 100dvh; overflow: hidden; }
.sidebar { flex: 0 0 240px; overflow-y: auto; min-height: 0; }
.content { flex: 1; min-width: 0; overflow-y: auto; }

/* grid */
.app { display: grid; grid-template-columns: 240px minmax(0, 1fr); height: 100dvh; }
.sidebar, .content { overflow: auto; min-height: 0; }
```

`min-height:0` 要分 flex 与 grid 说：flex 子项 `min-height` 初始值是 `auto`，自动最小尺寸等于内容尺寸；内容再高子项也不肯缩，`overflow:auto` 不触发，整页滚而不是侧栏滚，所以 flex 子项必须 `min-height:0`（横向对应 `min-width:0`）。grid item 在 `overflow:auto` 时 automatic minimum size 已经是 0，`min-height:0` 只是显式保险；横向 grid 轨道用 `minmax(0,1fr)`。

| 症状 | 根因 | 修复 |
| --- | --- | --- |
| 侧栏不滚，整页滚 | flex 子项 `min-height:auto`（grid 通常已是 0） | flex 子项 `min-height:0` |
| 内容把侧栏撑宽 | `min-width:auto` | `min-width:0` |
| `height:100%` 无效 | 父高不确定 | 父级 `height:100dvh` / grid 行 |
| 双滚动条/滚动链/跳动 | 内外都滚、滚动传播、槽位变化 | 外层 hidden、`overscroll-behavior:contain`、`scrollbar-gutter:stable` |

### 4.4 sticky header + 锚点偏移

**结论**：sticky 在滚动容器内"粘住"，但锚点会把目标顶到容器顶部、被 header 盖住；用 `scroll-margin-top`（目标）或 `scroll-padding-top`（滚动容器）留偏移。

```css
.site-header { position: sticky; top: 0; z-index: 100; height: 64px; background: #fff; }
html { scroll-padding-top: 64px; }          /* 方案 A */
section[id] { scroll-margin-top: 64px; }    /* 方案 B（与 A 二选一） */
```

- 必须设 `top`，否则不粘；sticky 仍在流内，占原空间。
- 最近滚动祖先：祖先 `overflow:hidden/auto/scroll` 时 sticky 相对该祖先，`overflow:clip` 不创建滚动容器；父高 = sticky 高或父 `display:contents` 也会破坏。
- `scroll-margin-top` 加在目标上，`scroll-padding-top` 加在滚动容器上；同时设置会叠加，通常只设一个。
- 祖先 `overflow:hidden` 是 sticky 失效头号原因；平滑滚动用 `scroll-behavior:smooth`，并在 `prefers-reduced-motion` 下关掉。

### 4.5 全屏遮罩与居中弹窗

**结论**：遮罩 `position:fixed;inset:0`；居中优先 grid + 子项 `margin:auto`，不用 `place-items:center`——超高时后者会裁掉顶部。

```css
.overlay {
  position: fixed; inset: 0; z-index: 1000;
  display: grid; padding: 16px; overflow: auto;
  background: rgb(15 23 42 / 0.5); overscroll-behavior: contain;
}
.dialog {
  margin: auto; width: min(480px, 100%);
  max-height: calc(100dvh - 32px); overflow: auto;
  padding: 20px; background: #fff; border-radius: 12px;
}
```

`place-items:center` 把超高内容两端都推出去，顶部滚不到；`margin:auto` 在负剩余空间下归零，dialog 从顶部开始，overlay 可滚动。

**fixed 包含块陷阱**：祖先有 `transform/filter/perspective/contain:paint/will-change` 时，fixed 相对祖先定位，弹窗错位；用 Portal 或 `<dialog>`。

**`<dialog>`**：`showModal()` 进入 **top layer**，脱离祖先 overflow/transform；`::backdrop` 画遮罩；Esc 关闭；焦点限制在 dialog 内。默认样式已含四边定位与 `margin:auto`，不要无故覆盖。可访问性：`aria-labelledby`；打开焦点移入、关闭还给触发按钮、背景 `inert`。

### 4.6 抽屉

```css
.drawer {
  position: fixed; inset-block: 0; left: 0; width: min(320px, 85vw);
  background: #fff; z-index: 1001;
  transform: translateX(-100%); visibility: hidden;
  transition: transform 0.28s ease, visibility 0s 0.28s;
}
.drawer[data-open="true"] { transform: translateX(0); visibility: visible; transition: transform 0.28s ease; }
@media (prefers-reduced-motion: reduce) { .drawer { transition: none; } }
```

动画 `transform` 只触发合成，动画 `left` 每帧布局/绘制；`transform` 为 fixed 后代创建包含块与层叠上下文。只移出屏幕时元素仍可 Tab，`visibility:hidden`（配合延迟）或 `inert` 才能移出。打开时锁背景滚动、焦点移入、Esc 关闭、关闭还焦点。

---

## 5. 常见 UI 细节

### 5.1 单行/多行文本截断

**结论**：单行 = 不换行 + 溢出隐藏 + 省略号；多行 = `-webkit-line-clamp`（事实标准）+ 标准 `line-clamp`（渐进增强）。两者都要求确定的宽度约束。

```css
.ellipsis {
  min-width: 0;              /* flex/grid 子项必需 */
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.clamp-3 {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  line-clamp: 3;
  overflow: hidden;
}
```

- `text-overflow` 需要块容器、`overflow` 非 visible、单行；加在 flex 容器上无效。
- `-webkit-line-clamp` 依赖 `-webkit-box` + `-webkit-box-orient:vertical` + `overflow:hidden`，是事实标准；MDN 称其共依赖是"完全指定的行为，将继续支持"。
- 标准 `line-clamp` 在 CSS Overflow 4，MDN 标 **Limited availability**、非 Baseline，部分最新版本默认关闭；caniuse 97% 含前缀实现。
- flex/grid 子项默认 `min-width:auto`，内容顶住导致截断失效，给承载文本的子项加 `min-width:0`；表格单元格要 `table-layout:fixed`；被裁文本仍在 DOM，读屏可读，视觉用户需要 `title`/展开入口。

### 5.2 图片等比、固定宽高比与响应式 iframe

```css
.thumb { width: 100%; aspect-ratio: 16 / 9; object-fit: cover; object-position: center; border-radius: 8px; }
```

`object-fit`：`fill` 拉伸（默认，可能变形）、`contain` 完整留白、`cover` 填满裁切、`none` 原始尺寸裁切、`scale-down` 取 contain/none 更小者。

- `width:100%; height:auto` + `aspect-ratio` → 高度按比例算；同时设 `height` 时比例只是首选值，会被覆盖。
- `<img width height>` 提供固有比例，加载前预留空间防 CLS；CSS `height:auto` 保持比例。
- `object-fit` 只对替换元素生效；背景图用 `background-size:cover`。

**`padding-top` hack**（老方案）：

```css
.ratio-16x9 { position: relative; padding-top: 56.25%; overflow: hidden; }
.ratio-16x9 > img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
```

`padding-top` 百分比按**包含块宽度**解析，9/16 = 56.25%；容器高度由 padding 撑出，子元素要绝对定位。淘汰原因：额外定位、可读性差、无法表达 min/max；邮件和老浏览器仍见。

**固定比例容器**：`.box{aspect-ratio:4/3;overflow:auto;min-height:0}`；内容超高时 `min-height:auto` 可能顶破比例。

**响应式 iframe/video**：

```css
.video { aspect-ratio: 16 / 9; width: 100%; }
.video iframe { display: block; width: 100%; height: 100%; border: 0; }
```

也可直接给 iframe 写 `aspect-ratio:16/9;width:100%;height:auto`。边界：`aspect-ratio` 对 `display:inline` 的非替换元素不适用；flex/grid stretch 可能覆盖 auto 高度；`min/max-height` 优先于比例。

### 5.3 九宫格

```css
.grid9 {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 1fr;
  gap: 8px;
  width: min(100%, 360px);
  aspect-ratio: 1;
}
.grid9 > * { display: grid; place-items: center; min-width: 0; border: 1px solid #e2e8f0; background: #fff; }
```

容器 `aspect-ratio:1` 保证正方形；三列/三行 `1fr` 减 gap 后每格等宽等高；`min-width:0` 防长文本撑破。内容超高会溢出；不等大用 `grid-template-areas` 或 `span`；功能入口用 `<button>/<a>`，Tab 顺序按 DOM。

### 5.4 瀑布流

**结论**：纯 CSS 两条路：多列布局（视觉可用、顺序错）和 grid-lanes（原生正确、支持面窄）；生产多数仍是 JS 测量或 `column-count` + 接受顺序。

```css
.masonry { columns: 3 240px; column-gap: 16px; }
.masonry > * { break-inside: avoid; margin: 0 0 16px; }
```

`columns:3 240px` = 最多 3 列、每列最小 240px；流序先填满第一列再第二列，DOM 1、2、3 竖排而非横向，"最新优先从左到右"会错位；列高不能精确控制，Tab 按 DOM 竖着走。

**grid-lanes**：

```css
.masonry { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 16px; }
@supports (display: grid-lanes) { .masonry { display: grid-lanes; } }
```

CSS 瀑布流的标准化形态是 CSS Grid Level 3 的 `display: grid-lanes`（配套 `flow-tolerance`）：Safari 26.4 起支持最终语法；Chrome/Edge 140 起 flag 后提供的是替代提案，最终语法仍在实现中；Firefox 仅 Nightly 提供旧语法 `grid-template-*: masonry`；MDN 标 Experimental / Limited availability，未进 Baseline，检测用 `@supports (display: grid-lanes)`，覆盖率以 caniuse 当日为准。

**JS 方案**：绝对定位计算列高，`ResizeObserver` + 图片/字体加载后重算；成本是布局抖动与 SSR 闪烁。顺序敏感、无限滚动用 JS；纯视觉用 `column-count`；新项目可 grid-lanes + fallback。

### 5.5 CSS 三角形/箭头

```css
.triangle-down {
  width: 0; height: 0;
  border-left: 6px solid transparent;
  border-right: 6px solid transparent;
  border-top: 8px solid #334155;
}
```

content 为 0，相邻 border 沿角平分线斜接；左右透明，只留上 border 的三角形。宽 = 左右 border 之和（12px），高 = 上 border（8px）；调整左右不等宽可得斜角。不能直接加 border/box-shadow，颜色只能靠 border 色。

现代替代：`.triangle{width:12px;height:8px;background:#334155;clip-path:polygon(0 0,100% 0,50% 100%)}`，支持任意多边形、百分比、背景/渐变，缩放更平滑；不能直接加边框，需 `filter:drop-shadow()` 或嵌套一层。Tooltip 箭头可用旋转正方形：`::after{width:10px;height:10px;transform:translateX(-50%) rotate(45deg)}`，注意父级 `overflow:visible` 与层叠上下文。

### 5.6 圆形头像与文字环绕

```css
.avatar {
  float: left;
  width: 120px; aspect-ratio: 1;
  border-radius: 50%; object-fit: cover;
  shape-outside: circle(50%);
  shape-margin: 12px;
}
```

`border-radius:50%` 只改绘制，盒子仍是矩形，文字默认按矩形环绕；`shape-outside` 改浮动区域，只对 float 生效，`shape-margin` 外扩。圆形外观靠 border-radius/clip-path，shape-outside 不裁剪；非正方形会变椭圆，`aspect-ratio:1 + object-fit:cover` 保证正圆。无 shape-outside 时退化为矩形，安全；`shape-outside:url()` 跨域需 CORS，父级需 BFC 包住 float。

### 5.7 隐藏滚动条但可滚动

```css
.hide-scrollbar {
  overflow: auto;
  scrollbar-width: none;          /* Firefox / 新 Chrome */
  -ms-overflow-style: none;       /* 旧 Edge/IE */
}
.hide-scrollbar::-webkit-scrollbar { display: none; }
```

`overflow:auto` 保留滚动能力，只隐藏滚动条。`scrollbar-width:none` 是现代标准（Firefox 64+、Chrome 121+），`::-webkit-scrollbar` 覆盖旧 WebKit/Blink。代价：滚动条是"还有内容"的提示，隐藏后鼠标用户可能不知道能滚；确保键盘可聚焦（`tabindex="0"` + `role="region"` + `aria-label`）。不要用 `overflow:hidden` 代替；相反需求用 `scrollbar-gutter:stable` 预留槽位。

---

## 6. 选型、可访问性与边界

### 6.1 什么时候必须 flex/grid，而不是 hack

| 需求 | 推荐 | 原因 |
| --- | --- | --- |
| 未知尺寸元素居中 | flex/grid | `margin:auto`/`line-height` 需已知尺寸或单行 |
| 等高列 / 剩余空间分配 | flex/grid | float 不自动等高，手算百分比窗口一变就崩 |
| 二维对齐 / 区域命名 | grid | flex 一维 |
| 视觉顺序与 DOM 不同 | flex `order` / grid `area` | 必须接受 Tab 顺序不变 |
| 长文章 / 文字环绕 / 邮件 | 正常流 / float + `shape-outside` / table | 各取所长，不要用 flex/grid 硬做 |

float 在现代项目里只读不写：看老代码先查父级 BFC/clearfix、宽度是否写死、DOM 与视觉是否相反。新代码用 flex/grid；table-cell 只留邮件/极老系统。

### 6.2 兼容性与特性检测

| 特性 | 基线/支持 | 备注 |
| --- | --- | --- |
| flex | 广泛 | IE11 部分 bug；flex `gap` 在 Safari 14.1+ |
| grid | 广泛 | IE11 是旧 `-ms-grid`；subgrid Firefox 71+/Safari 16+/Chrome 117+ |
| `aspect-ratio` | Baseline 2021-09；caniuse 97.23% | 现代可用 |
| `dvh` | Chrome 108 / Firefox 101 / Safari 15.4；96.16% | 老设备回退 `vh` |
| 标准 `line-clamp` | MDN Limited availability | 前缀事实标准 97%+ |
| `grid-lanes` | CSS 瀑布流的标准化形态是 CSS Grid Level 3 的 `display: grid-lanes`（配套 `flow-tolerance`）：Safari 26.4 起支持最终语法；Chrome/Edge 140 起 flag 后提供的是替代提案，最终语法仍在实现中；Firefox 仅 Nightly 提供旧语法 `grid-template-*: masonry`；MDN 标 Experimental / Limited availability，未进 Baseline，检测用 `@supports (display: grid-lanes)`，覆盖率以 caniuse 当日为准。 | 渐进增强 |
| `shape-outside` | 广泛 | 旧浏览器忽略，退化为矩形 |
| `scrollbar-width` | Firefox 64+ / Chrome 121+ | WebKit 用伪元素 |
| `position:sticky` | 广泛 | 老 Safari 需 `-webkit-sticky` |
| `<dialog>` | Chrome 37+ / Firefox 98+ / Safari 15.4+ | `showModal` 可用 |

```css
@supports (display: grid) { .layout { display: grid; } }
@supports (aspect-ratio: 1) { .thumb { aspect-ratio: 16 / 9; } }
@supports (display: grid-lanes) { .masonry { display: grid-lanes; } }
```

用特性检测而不是 UA 判断；现代 flex/grid 基本不需要 Autoprefixer，老 Safari 前缀按 browserslist 决定。IE11 已于 2022-06 退役，企业内网若必须支持，grid 要么 `-ms-grid`，要么退回 float/flex。

### 6.3 可访问性：视觉顺序 ≠ 阅读顺序

- Tab 顺序按 DOM；读屏按 DOM + ARIA；`order`、`grid-area`、float、absolute、`row-reverse` 都可能造成差异。
- WCAG 1.3.2（有意义顺序）、2.4.3（焦点顺序）直接相关；不要用正 `tabindex` 修补布局。
- 导航/按钮不要放在视觉与 DOM 冲突的位置；必须冲突时提供"跳到主内容/跳到导航"。
- `grid-auto-flow:dense` 只用于非交互画廊。
- 弹窗/抽屉：焦点陷阱、Esc、返回焦点、`inert` 背景；隐藏滚动条保证键盘可达，截断保留完整文本与展开入口。

---

## 7. 高频追问集

**Q1：垂直居中为什么比水平难？`line-height` 为什么只能单行？**
期望答案：正常流块高由内容决定，父级无剩余高度；上下 auto margin 计算为 0。`line-height` 只让单行行盒等于容器高，多行总高 = 行数 × line-height，溢出容器。

**Q2：`absolute + inset:0 + margin:auto` 的原理？宽高未知行不行？**
期望答案：四边 0 时 `left + margin-left + width + margin-right + right = 包含块宽`；宽高确定后两个 auto margin 平分剩余（CSS 2.1 §10.3.7/§10.6.4）。非替换元素 `width:auto` 会填满、不居中；替换元素用固有尺寸可居中；未知尺寸用 translate/flex/grid。

**Q3：绝对定位 + 负 margin 为什么要求尺寸已知？`margin-left:-50%` 不行吗？**
期望答案：负 margin 是固定像素或包含块百分比；`margin-left:-50%` 的 50% 是包含块宽，不是自身宽，只有自身宽恰好一半才成立。`translate` 百分比才相对自身；`inset+margin:auto` 也要求宽高确定。

**Q4：圣杯和双飞翼的区别？为什么主内容要放 DOM 前面？**
期望答案：相同：float 三栏、主栏 100%、左栏 `-100%`、右栏负 margin。不同：圣杯容器 padding 占位 + 左栏 relative；双飞翼主栏 inner margin 占位、无定位、多一层 DOM。主内容前置利于解析/SEO/读屏，但 Tab 仍按 DOM。

**Q5：圣杯里 `margin-left:-100%` 相对谁？右栏为什么负 `margin-right`？**
期望答案：相对包含块内容宽，不是主栏自身；`margin-left:-100%` 让左栏 margin box 外宽变成负值，因此不必掉行，border box 被拉回主栏左缘。右栏 `margin-right:-150px` 把 margin box 压成 0，border box 伸进 padding；负值不足栏宽时实际落点依赖浮动放置规则，会压在主栏右缘附近而不是贴容器右缘，不要依赖这种写法。

**Q6：flex 等高怎么实现？为什么 `height:100%` 有时不生效？**
期望答案：flex 默认 `align-items:stretch`，行高 = 最高 item，auto 子项被拉伸；设了 `height`/`align-self` 就失效。`height:100%` 要父高确定；卡片内部用 flex column + footer `margin-top:auto` 贴底。

**Q7：侧边栏 `overflow:auto` 不滚，为什么加 `min-height:0` 就好？**
期望答案：flex 子项 `min-height:auto` 的自动最小尺寸 = 内容尺寸，内容撑住子项，overflow 不触发，必须 `min-height:0` 才能缩；grid item 在 `overflow:auto` 时 automatic minimum size 已为 0，`min-height:0` 只是显式保险。横向 flex 用 `min-width:0`，grid 用 `minmax(0,1fr)`。

**Q8：移动端 `100vh` 为什么会被地址栏坑？`dvh/svh/lvh` 怎么选？**
期望答案：`vh` = `lvh`，地址栏出现时 `100vh` 底部被遮；`dvh` 跟随、`svh` 最小、`lvh` 最大。首屏 `svh`、全屏层 `dvh`、稳定背景 `lvh`。

**Q9：多行截断为什么用 `-webkit-box`？标准 `line-clamp` 能用吗？**
期望答案：`-webkit-line-clamp` 要 `-webkit-box` + `-webkit-box-orient:vertical` + `overflow:hidden`，MDN 称其共依赖会继续支持。标准 `line-clamp` 在 Overflow 4，MDN 标 Limited availability、非 Baseline；生产同时写并实测。

**Q10：sticky header 遮挡锚点怎么办？sticky 为什么会失效？**
期望答案：目标 `scroll-margin-top` 或容器 `scroll-padding-top`，同时设置会叠加。失效常见：没设 `top`、祖先 overflow 成滚动容器、父高不够、`display:contents`、表格 `border-collapse`。sticky 仍在流内。

---

## 8. 参考资料

MDN：[Centering in CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/How_to/Layout_cookbook/Center_an_element)、[aspect-ratio](https://developer.mozilla.org/en-US/docs/Web/CSS/aspect-ratio)、[line-clamp](https://developer.mozilla.org/en-US/docs/Web/CSS/line-clamp)、[视口单位](https://developer.mozilla.org/en-US/docs/Web/CSS/length)。

规范：[CSS 2.1 §10.3.7/§10.6.4](https://www.w3.org/TR/CSS22/visudet.html)、[Box Sizing 4](https://drafts.csswg.org/css-sizing-4/#aspect-ratio)、[Overflow 4](https://drafts.csswg.org/css-overflow-4/#propdef-line-clamp)、[Grid 3](https://drafts.csswg.org/css-grid-3/)、[Flexbox 1 §4.5](https://drafts.csswg.org/css-flexbox-1/#min-size-auto)、[WCAG 2.2](https://www.w3.org/TR/WCAG22/)。

兼容性（caniuse 2026-10）：[dvh 96.16%](https://caniuse.com/mdn-css_types_length_viewport_percentage_units_dynamic)；`aspect-ratio` 97.23%、`line-clamp` 97.39%（含前缀）见 6.2；`grid-lanes` 支持以 caniuse 当日为准（见 5.4）。

历史/工程：[Holy Grail](https://alistapart.com/article/holygrail/)、[CSS Grid Lanes](https://webkit.org/blog/17660/introducing-css-grid-lanes/)。

---

## 附：一页速记

**居中**
1. 三问：谁被居中、尺寸是否已知、是否允许脱流。
2. 水平：行内 `text-align`；定宽块 `margin-inline:auto`；未知宽流内 flex/grid；脱流定宽 `inset:0+margin:auto`；脱流未知宽 `50%+translateX(-50%)`。
3. 垂直：单行 `line-height`；任意内容 flex/grid；定高脱流 top/bottom+margin auto；未知高 `50%+translateY(-50%)`；`vertical-align:middle` 只是近似。
4. 完全居中：`grid+place-items:center` 最稳；`place-content:center` 只对 auto 轨道有效。`inset:0+margin:auto` 靠 CSS 2.1 方程平分剩余，宽高必须确定；负 margin 居中同样要求已知尺寸，`margin-left:-50%` 的 50% 是包含块宽度。

**三栏与等高**
5. flex：`main{flex:1 1 0;min-width:0}` + 侧栏 `flex:0 0 200px`；grid：`200px minmax(0,1fr) 150px` + `grid-template-areas`；两者默认等高。
6. 圣杯：容器 padding 占位 + 左栏 `-100%` + `relative right:200px` + 右栏 `margin-right:-150px`；右栏负值绝对值必须 ≥ 栏宽。双飞翼：主栏 100% + inner `margin:0 200px` + 左栏 `-100%` + 右栏 `-200px`。
7. 两者都是"主内容 DOM 第一"的历史解法；`order`/`grid-area` 只改视觉，Tab 仍按 DOM。
8. flex/grid 默认 stretch 免费等高；float 要 `padding-bottom:9999px;margin-bottom:-9999px`；卡片用 grid 行 stretch + 内部 flex column + footer `margin-top:auto`。

**页面骨架**
9. sticky footer：body flex column + `main{flex:1}`，或 grid `auto 1fr auto`，或 footer `margin-top:auto`。
10. `vh=lvh`；首屏 `svh`、全屏层 `dvh`、稳定背景 `lvh`；`dvh` 别做动画。
11. 侧栏独立滚动：确定高度 + `overflow:auto` + `min-height:0`；grid 用 `minmax(0,1fr)`。
12. sticky header：`scroll-margin-top` 或 `scroll-padding-top`；祖先 `overflow:hidden` 是头号失效原因。弹窗：fixed 遮罩 + grid + 子项 `margin:auto`，超高时 `place-items:center` 会裁顶；优先 `<dialog>` top layer。

**UI 细节**
13. 单行截断要 `overflow:hidden+text-overflow:ellipsis+white-space:nowrap`，flex/grid 子项加 `min-width:0`；多行用 `-webkit-line-clamp`，标准 `line-clamp` 仍是 Limited availability。
14. 等比用 `aspect-ratio+object-fit`（`padding-top:56.25%` 是老 hack）；九宫格 3×3 `1fr` + 容器 `aspect-ratio:1`；瀑布流 `column-count` 顺序竖排。CSS 瀑布流的标准化形态是 CSS Grid Level 3 的 `display: grid-lanes`（配套 `flow-tolerance`）：Safari 26.4 起支持最终语法；Chrome/Edge 140 起 flag 后提供的是替代提案，最终语法仍在实现中；Firefox 仅 Nightly 提供旧语法 `grid-template-*: masonry`；MDN 标 Experimental / Limited availability，未进 Baseline，检测用 `@supports (display: grid-lanes)`，覆盖率以 caniuse 当日为准。圆形头像 + `shape-outside` 环绕；隐藏滚动条别牺牲键盘可达。

**一句话**
> 布局题的高分答案不是"我会几种写法"，而是"我知道盒子在哪个格式化上下文、尺寸由谁决定、剩余空间归谁，以及为了这个效果牺牲了 DOM 顺序、可访问性还是维护性"。
