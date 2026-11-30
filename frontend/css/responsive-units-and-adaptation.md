# 响应式、单位体系与移动端适配

> 一句话概括：响应式的难点从来不是"写几个 `@media`"，而是搞清每个长度单位**相对谁**计算、每个断点**由谁决定**、每个适配方案**把代价转嫁给了谁**——单位选错会在嵌套里指数放大，断点选错会把桌面端的设计硬塞进手机，方案选错则让用户的字号设置、缩放与横竖屏全部失效。

预计阅读时间：大约 120 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：规范依据 CSS Values and Units 4（长度单位、`calc()` 类型规则与 border snapping）、Media Queries 4/5（range 语法、`prefers-*`、`@custom-media`）、CSS Containment 3（容器查询与容器查询单位）、CSS Logical Properties 1。支持面按 MDN / caniuse 核实：小/大/动态视口单位自 Chrome 108、Safari 15.4、Firefox 101 起可用，MDN 归入 **Baseline 2022**；容器查询与 `cq*` 单位自 Chrome 105/106、Safari 16、Firefox 110 起可用，MDN 标注为「**2023 年 2 月起 Baseline 广泛可用**」；容器**样式查询**目前仍非 Baseline——Chrome 111+ / Safari 18+ 只支持自定义属性，Firefox 约 151 起支持（caniuse 口径，截至 2026-11）。未标注年份的支持结论一律以 MDN 兼容表为准。下文每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.5、1.8、2.1~2.3、4.1、4.4、7.1~7.2 | px/em/rem/vw 各相对谁、移动优先怎么写、1px 边框怎么办 |
| 中级（1~3 年） | 全部，重点 1.6~1.9、2.4~2.5、3.1~3.3、5.3、6 | 单位参照系表、clamp 推导、容器查询选型、逻辑属性映射 |
| 高级（3 年+） | 2.5、3.4、4.6、5.1~5.4、7 全部 | 断点不可变量化的原因、style queries 现状、软键盘与 visualViewport、方案演进史 |
| 选型/架构 | 0、2.3、3.5、4.2、5.3~5.4、7 | 断点由内容还是设备决定、rem 方案为何退潮、现代适配组合 |

目录：

1. 单位体系：从 CSS 像素到容器单位
2. 媒体查询：语法、特性与断点策略
3. 容器查询：组件级响应式
4. 响应式策略与移动端适配
5. 移动端适配方案的演进
6. 逻辑属性：书写模式无关的布局
7. 边界与排查清单
8. 高频追问集
9. 参考资料

---

## 1. 单位体系：从 CSS 像素到容器单位

### 1.1 px 的三层含义

**结论**：CSS 里的 `px` 既不是屏幕上的物理像素，也不是一个绝对长度，而是**参考像素（reference pixel）**——在 96 DPI 的虚拟显示设备上 1 个像素的视觉大小。它与真实设备像素之间隔着 **DPR（device pixel ratio，`window.devicePixelRatio`）**：`1 CSS px = DPR 个设备像素`。

**机制**：三层关系与计算示例：

| 概念 | 定义 | 例子（iPhone 12） |
| --- | --- | --- |
| 设备像素（物理像素） | 屏幕面板上的最小发光单元 | 1170 × 2532 |
| CSS 像素 | 布局与样式使用的逻辑像素，96 DPI 参考像素 | 390 × 844 |
| DPR | 设备像素 / CSS 像素，可为小数（1.25、1.5、2.75、3） | 3 |

```text
CSS 长度 16px  →  渲染时 × DPR  →  设备像素
  16px @ DPR 3  = 48 个设备像素宽
  1px  @ DPR 2  = 2 个设备像素宽（这就是"1px 边框在手机上很粗"的由来）
```

`devicePixelRatio` 不是恒定的：浏览器缩放（Ctrl/Cmd + 加号）、系统显示缩放（Windows 125%）、把窗口拖到另一块显示器都会改变它，所以**任何"按 DPR 写死"的样式都必须能容忍它变化**。

**边界/代价**：布局阶段浏览器并不以整数 CSS 像素工作（Blink 的 `LayoutUnit` 是 1/64 px），小数坐标会保留到绘制阶段；绘制时又要落到设备像素网格上，于是出现取整。最典型的是 `border-width`：CSS Values 4 明确规定 border（以及 outline）的宽度要**吸附到最近的设备像素**（border snapping），Patrick Brosset 2024 年的实测给出了直接证据——在 DPR 1.5 的屏幕上，`border: 5px` 的理论厚度是 7.5 设备像素，实际渲染为 7；同一元素的 `box-shadow: inset 0 0 0 5px` 却老老实实画出 7.5 像素（半像素以半透明方式呈现）。

**实践/追问**：所以"设计稿上的 1px"要先问是 CSS 像素还是设备像素。设计稿按 750×1334（iPhone 6 的物理像素）出图时，图上的 1px 是设备像素，CSS 里应该写 `0.5px`（DPR 2）或在代码里统一按 DPR 折算——这就是 4.4 节"1px 边框问题"的根。追问"为什么 DevTools 显示 0.5px 但屏幕上不像半个像素"：计算值是 0.5px，绘制值被吸附到了 1 个设备像素。

### 1.2 em：一个单位，两套参照

**结论**：`em` 的参照物取决于**它被用在哪个属性上**——用在 `font-size` 上时相对**父元素**的计算字号；用在其他任何属性上时相对**元素自身**的计算字号。这条差异是 em 所有"坑"的总根源，也是最经典的面试追问。

**机制**：

```css
.parent { font-size: 20px; }
.child  { font-size: 1.5em; padding: 1em; }
```

- `font-size: 1.5em` → 20 × 1.5 = **30px**（相对父级）；
- `padding: 1em` → 30 × 1 = **30px**（相对自身已算出的 30px，而不是父级的 20px）。

由此推出 em 的两个性质：

1. **font-size 用 em 会逐层复合**。嵌套列表 `ul { font-size: 1.1em }` 三层后是 `16 × 1.1³ ≈ 21.3px`，而不是 17.6px。想让"每一层都放大 10%"就必须接受复合，想"每层都固定 17.6px"就得用 rem。
2. **非 font-size 属性用 em 会跟随自身字号缩放**，这正是 em 的价值：按钮 `padding: 0.5em 1em; font-size: 1rem`，把 `font-size` 改成 `1.25rem`，内边距自动等比放大，组件内部比例不变。

**边界/代价**：em 的复合性让"跨组件统一间距"几乎不可控——父级字号一变，子元素所有 em 内边距、圆角、阴影偏移全部漂移。此外 em 在**媒体查询**里是另一套规则（相对初始字号而非父级字号，见 2.4），同一个 `em` 在不同上下文里有三种参照系，这是它最容易出错的地方。

**实践/追问**：经验划分——组件内部"跟着文字大小走"的尺寸（内边距、图标与文字间距、行内圆角）用 em；跨组件、跨页面的节奏与布局尺寸用 rem；`font-size` 本身优先 rem 或 `clamp()`，避免 em 复合。追问"`letter-spacing: 0.05em` 相对谁"：相对该元素自身字号，所以字号变大字距同步变大，通常正是想要的。

### 1.3 rem：根字号与用户设置

**结论**：`rem` 相对**根元素（`html`）的计算 font-size**，与元素自身、父级都无关，因此不会复合。它的真正价值不是"好算"，而是**尊重用户的浏览器字号设置**：用户把默认字号从 16px 调到 20px，`1rem` 就变成 20px，整站排版随之放大。

**机制**：

```css
html { font-size: 100%; }        /* = 用户设置的默认字号，通常 16px */
.title { font-size: 2rem; }      /* 用户设置 20px 时 → 40px，而不是 32px */
```

常见的「62.5% 技巧」：

```css
html { font-size: 62.5%; }       /* 16px × 62.5% = 10px，1rem = 10px，便于口算 */
body { font-size: 1.6rem; }      /* 必须补回来，否则未设字号的正文只有 10px */
```

注意 62.5% 是**百分比**，仍然跟随用户设置（用户设 20px 时 1rem = 12.5px），所以它并没有破坏可访问性；它的问题是：设计稿标注与代码要对小数点（`1.4rem`）、DevTools 里满是 10px 基数、引入的第三方组件默认按 16px 假设排版会整体偏小。

**边界/代价**：

- `rem` 只解决"不复合"，不解决"跟着视口缩放"——它在不同宽度下是常量；
- 根字号一旦被 JS 动态接管（rem + flexible 方案，见 5.1），用户设置就被覆盖，`rem` 的可访问性优势归零；
- 媒体查询里的 `rem` **不读** `html { font-size }`，而是按初始字号计算（见 2.4），所以"我把 html 设成 62.5%，`@media (min-width: 40rem)` 就是 400px"是错的。

**实践/追问**：正文、间距、布局尺寸用 rem；不要在根上写死 `font-size: 16px`——那等于把用户偏好钉死。追问"`html { font-size: 10px }` 和 `html { font-size: 62.5% }` 有区别吗"：有，前者剥夺用户的字号设置（无障碍缺陷），后者保留。

### 1.4 %：参照系取决于属性

**结论**：百分比没有统一参照物，**每个属性自己规定**相对谁；最常考的三个反直觉点——`height` 的百分比在包含块高度为 auto 时失效、`margin/padding` 的四个方向（含上下）都相对**包含块宽度**、`line-height` 的百分比相对**元素自身字号**。

**机制**：常用属性参照表：

| 属性 | 百分比相对 | 反直觉点 |
| --- | --- | --- |
| `width` / `max-width` | 包含块的**宽度**（内容盒） | 包含块宽度总是确定的（除非绝对定位且左右都为 auto） |
| `height` | 包含块的**高度** | 包含块高度为 auto 时 → 计算为 auto，即"百分比高度不生效" |
| `margin-*` / `padding-*`（含 top/bottom） | 包含块的**宽度**（inline size） | `padding-top: 10%` 在 800px 宽的容器里是 80px，与高度无关——这正是"padding 撑比例盒"技巧的由来 |
| `line-height` | 元素**自身**的 font-size | `line-height: 150%` 与 `1.5` 的差别在继承：百分比/长度继承的是**计算值**，纯数字继承的是**比例** |
| `font-size` | **父元素**的 font-size | 与 em 在 font-size 上的行为一致 |
| `text-indent` | 包含块宽度 | — |
| 绝对定位元素的 `top/bottom` | 包含块**高度** | 上下都为 0 且 `height: auto` 时可拉伸 |
| 绝对定位元素的 `left/right` | 包含块**宽度** | 同上 |
| `translate` / `transform` 的百分比 | **元素自身**的边框盒尺寸 | `translateX(-50%)` 是自身宽度的一半，不是父级的一半——居中全靠这一点 |
| `background-size` / `background-position` | 自身背景定位区 | — |
| `border-radius` | 自身边框盒对应边长 | `50%` 画椭圆而不是圆（需正方形） |
| `gap`（grid/flex） | 对应轴的可用空间 | 百分比 gap 在部分旧实现中不受支持 |
| `flex-basis` | 主轴方向容器内容盒尺寸 | 与 `width` 同时存在时 `flex-basis` 优先（除非 auto） |
| `vertical-align` | 元素 line-height | — |

`height: 100%` 失效的完整链条：

```css
html, body { height: 100%; }   /* ❌ 只写 body 不够：body 的包含块 html 高度是 auto */
body { height: 100%; }
.app  { height: 100%; }        /* 现在才成立 */
```

**边界/代价**：`height: 100%` 链条脆弱（新增一层包裹就断），而且它相对的是"包含块高度"，不是"视口高度"。现代替代是 `min-block-size: 100dvh` 或 `100svh`（见 1.5）、`flex: 1`、grid 的 `1fr`。另外百分比在 `calc()` 中要等到使用值阶段才解析，`calc(100% - 20px)` 用在 `height` 上同样受"包含块高度必须确定"的约束。

**实践/追问**：追问"为什么 `padding-top: 56.25%` 能做出 16:9 的占位盒"：百分比 padding 一律相对包含块宽度，56.25% = 9/16，高度就随宽度等比变化；现代可用 `aspect-ratio: 16 / 9` 直接表达意图，且不会撑出奇怪的外边距。

### 1.5 视口单位：vw/vh 与 svh/lvh/dvh

**结论**：`vw/vh` 是初始包含块尺寸的 1%，`vmin/vmax` 取宽高中较小/较大者；但移动端浏览器地址栏会伸缩，`vh` 的"视口高度"并不稳定——`svh`（最小）、`lvh`（最大）、`dvh`（动态）就是为这件事补的三档。按当前规范与实现，**`vh` 等价于 `lvh`**（地址栏收起时的最大高度）。

**机制**：作用范围与三档高度的关系：

```mermaid
flowchart TB
    subgraph SCREEN["同一块手机屏幕"]
        direction TB
        L["lvh：浏览器 UI 收起<br/>高度最大、稳定；vh 目前等价于它"]
        D["dvh：当前可视高度<br/>随地址栏展开/收起连续变化，不稳定"]
        S["svh：浏览器 UI 展开<br/>高度最小、稳定；内容一定不被遮挡"]
    end
    L --- D --- S
```

| 单位族 | 含义 | 稳定性 | 典型用途 |
| --- | --- | --- | --- |
| `vw` / `vh` | 初始包含块宽/高的 1%；`vh` = `lvh` | 稳定（除非窗口改变） | 桌面端全屏区、`vw` 做流体尺寸 |
| `svw/svh` 等 | **small**：浏览器 UI 完全展开时的最小视口 | 稳定 | 全屏首屏、固定底栏上方内容，保证"永远可见" |
| `lvw/lvh` 等 | **large**：浏览器 UI 完全收起时的最大视口 | 稳定 | 背景大图、装饰层（允许被遮挡） |
| `dvw/dvh` 等 | **dynamic**：当前实际可视尺寸 | **不稳定**，滚动中持续变化 | 需要精确铺满当前可视区的浮层、全屏弹层 |
| `vmin` / `vmax` | `vw` 与 `vh` 中较小/较大者 | 随定义 | 正方形元素、字体随短边缩放 |
| `vi` / `vb` | 内联轴/块轴视口尺寸的 1% | 随定义 | 书写模式无关的全屏尺寸（见第 6 章） |

**边界/代价**：

- **`100vw` 会溢出**。浏览器计算 `vw` 时把经典滚动条占用的宽度也算进"视口宽度"，而布局可用宽度不含滚动条：1280px 窗口 + 15px 滚动条时，`100vw = 1280px` 而内容区只有 1265px，于是出现横向滚动条。这不是 bug，是"视口单位的宽度口径"与"布局容器的可用宽度"不一致。
- **`dvh` 不稳定**。MDN 明确提示：动态视口单位在视口本身不变时也会变，滚动时内容会跟着重排，可能造成抖动与性能损耗；它适合"必须精确贴合当前可视区"的场景，不适合作为全站高度基准。
- **`vw` 做字号会无视用户字号设置**。`font-size: 2vw` 在用户把默认字号调到 24px 时毫无变化，属于 WCAG 1.4.4（文本可放大至 200%）的高危写法。

**实践/追问**：

```css
/* 全屏首屏：内容必须完整可见 → 用 svh 兜底，dvh 增强 */
.hero {
  min-block-size: 100svh;
  min-block-size: 100dvh;   /* 支持 dvh 的浏览器覆盖为动态高度 */
}

/* 全宽区块：不要用 100vw */
.section { inline-size: 100%; }          /* 首选，也是唯一不引入滚动条误差的写法 */
```

确需贴住视口边缘（通栏轮播、出血背景）时，`calc(100vw - var(--scrollbar))` 看起来能修，但 `--scrollbar` 不是一个现成变量：它只能由 JS 量 `window.innerWidth - document.documentElement.clientWidth` 后写入，且只在桌面**经典滚动条**下有意义——移动端与 overlay 滚动条下该差值为 0，"修复"等于没发生。所以不要把这条式子当作通用方案，宁可接受 `100vw` 的误差（见 7.1），或用 `100%` + 负 margin 实现出血。

追问"`100dvh` 和 `100%` 谁更适合全屏布局"：`dvh` 表达"视口高度"的意图且不依赖祖先高度链，但会随地址栏变化；`100%` 依赖 `html/body` 高度链且等于**布局视口**，在地址栏展开时会被遮挡。工程折中是 `min-block-size: 100svh` + 内部 `flex` 布局。

### 1.6 字体相对单位：ch/ex/cap/ic/lh/rlh

**结论**：这一族单位把长度绑定到"字体的某个度量"，用于**让布局与文字本身对齐**：`ch` 是数字 0 的 advance width，`ex` 是 x-height，`cap` 是大写字高，`ic` 是 CJK 水字（U+6C34）的 advance，`lh/rlh` 是当前/根元素的行高。

**机制与适用**：

| 单位 | 参照 | 典型用途 | 陷阱 |
| --- | --- | --- | --- |
| `ch` | `0` 字形的 advance（无法测量时按 0.5em 估算） | 正文行长：`max-inline-size: 65ch`；等宽场景的列宽 | 比例字体里 `ch` 只是"0 的宽度"，不代表所有字符；中文正文用 `ch` 会偏窄 |
| `ex` | x-height（多数字体 ≈ 0.5em） | 上标/下标微调、与 x 高对齐 | 字体间差异大，不能当固定比例 |
| `cap` | 大写字母名义高度 | 图标与全大写标签的视觉对齐 | 中文/无大写字母语言无意义 |
| `ic` | `水` 字的 advance | **CJK 排版**的首选单位：`max-inline-size: 40ic` ≈ 40 个汉字宽 | 需要字体提供该字形度量 |
| `lh` | 当前元素计算后的 `line-height`（绝对长度） | 把行高当作垂直节奏单位：`margin-block: 1lh`、`line-height: 1.6; padding-block: 0.5lh` | `line-height: normal` 时的绝对值由字体决定，跨浏览器可能不同；应显式设置行高后再用 |
| `rlh` | 根元素上的 `lh` | 全局垂直节奏 | 同上 |

**边界/代价**：这些单位全部依赖**字体度量**，因此"换个字体，布局就变"。设计系统里如果允许用户换字体或做字体回退（`font-family: Inter, system-ui, sans-serif`），`ch`/`ic` 的实际像素值会在回退时跳变。`lh` 在 `line-height: normal` 下没有稳定绝对值，MDN 也提醒"实际行盒尺寸可能与理想空行不同"。

**实践/追问**：`max-inline-size: 65ch` 是"可读行长"的标准写法（约 45~75 字符）；中文正文更常用 `max-inline-size: 40em`（≈ 40 字）或 `36ic`。追问"`1lh` 能用来做垂直居中吗"：可以，`padding-block: calc((1lh - 1em) / 2)` 之类的写法能让图标盒与文本行盒对齐，但前提是 `line-height` 已显式声明。

### 1.7 容器查询单位：cqw/cqh/cqi/cqb/cqmin/cqmax

**结论**：`cq*` 系列的参照物是**最近的查询容器**（`container-type` 为 `size` 或 `inline-size` 的祖先），而不是视口：`cqw/cqi` 是容器宽度/内联尺寸的 1%，`cqh/cqb` 是高度/块尺寸的 1%，`cqmin/cqmax` 取两者较小/较大者。它让组件内部的字号、留白可以**随组件拿到的空间**缩放，而不是随屏幕缩放。

**机制与作用范围**：

```mermaid
flowchart TD
    VP["视口 viewport"] --> SHELL["main.page-shell<br/>container-type: inline-size<br/>container-name: page"]
    SHELL --> CARD["article.card<br/>container-type: inline-size<br/>container-name: card"]
    SHELL --> SIDE["aside.sidebar<br/>未声明 container-type"]
    CARD --> TXT["h2 / p<br/>@container card (min-width: 30rem) 命中 card<br/>1cqi = card 内容盒内联尺寸的 1%"]
    SIDE --> TXT2["p<br/>@container card (...) 不命中<br/>按名字匹配，不会退回 page"]
```

**边界/代价**：

- **没有合格容器时回退到小视口单位**。MDN 明确规定：如果找不到可用的查询容器，`cq*` 按该轴的 `sv*` 计算。由此产生一个高频坑：只声明了 `container-type: inline-size` 的容器，`cqh/cqb` 找不到"尺寸容器"，会静默按 `svh` 计算——看起来"没生效"，实际是回退。
- **`cq` 只对容器的后代生效**，容器自身不能用自己作为参照（也不能用 `@container` 选中自己），需要给容器加一层包裹。
- **容器必须有确定的尺寸来源**：`inline-size` 容器在块轴上仍由内容撑开；`size` 容器要求块轴尺寸确定，否则会塌陷（见 3.1）。

**实践/追问**：

```css
.card { container-type: inline-size; container-name: card; }
.card h2 { font-size: clamp(1.125rem, 1rem + 2cqi, 1.75rem); }
.card .thumb { inline-size: 40cqi; aspect-ratio: 16 / 9; }
```

追问"`2cqi` 和 `2vw` 在侧栏里有什么区别"：侧栏宽 280px 时 `2cqi = 5.6px`，而 1440px 屏幕下 `2vw = 28.8px`——后者会让侧栏标题大得离谱。这正是容器查询单位存在的理由。

### 1.8 calc()/min()/max()/clamp() 的运算规则

**结论**：`calc()` 做四则运算，`min()/max()/clamp()` 做取值约束，四者可以互相嵌套。三条硬规则：**`+` `-` 两侧必须有空白**、**乘法两侧不能都是带单位值、除法右侧必须是数字**、**类型在解析期检查，非法整条声明被丢弃**。

**机制**：

| 规则 | 合法 | 非法 | 原因 |
| --- | --- | --- | --- |
| `+` / `-` 需要空格 | `calc(100% - 20px)` | `calc(100%-20px)` | 词法上 `-20px` 是一个带符号维度，缺少运算符 |
| `*` 一侧必须是数字 | `calc(10px * 2)`、`calc(2 * 1rem)` | `calc(10px * 2px)` | 长度 × 长度没有对应类型 |
| `/` 右侧必须是数字 | `calc(10px / 2)` | `calc(10px / 2px)`、`calc(1px / 0)` | 单位/单位不产生长度；除零非法 |
| 可嵌套 | `calc(1rem + min(2vw, 20px))`、`clamp(1rem, calc(0.5rem + 2vw), 2rem)` | — | 内部函数等价于自带括号 |
| 类型检查 | `calc(1px + 2)` | `calc(1px + 2)` | 长度与数字不能相加，声明被丢弃 |
| `clamp` 语义 | `clamp(MIN, VAL, MAX)` = `max(MIN, min(VAL, MAX))` | — | `MIN > MAX` 时返回 `MIN`（最小值优先） |

```css
.sidebar {
  inline-size: clamp(16rem, 25vw, 22rem);          /* 16rem ~ 22rem，随视口在中间插值 */
  padding-inline: max(1rem, env(safe-area-inset-left));  /* 安全区与最小留白取大 */
  margin-inline-start: calc(100% - min(100%, 60rem));    /* 结果一定是非负的剩余空间 */
}
```

**边界/代价**：

- **百分比在 `calc()` 里延迟到使用值阶段解析**，所以 `calc(100% - 20px)` 用在 `height` 上仍然受"包含块高度确定"的约束；用在 `width` 上则总是可用。
- **旧浏览器遇到不认识的函数会丢弃整条声明**，所以要么提供前置回退声明（`width: 90%; width: clamp(...)`），要么用 `@supports` 包裹。
- `min()/max()` 不能替代媒体查询做**结构性变化**（换布局、换 DOM 顺序），它们只改变数值。
- 运算精度有限（布局单位 1/64px），连续嵌套多层 `calc` 可能出现 0.01px 级别的误差，做 1px 级对齐时要留意。

**实践/追问**：追问"`clamp(1rem, 2.5vw, 2rem)` 在 320px 屏幕上算多少"：`2.5vw = 8px`，小于 1rem=16px，所以取 16px；在 1440px 屏幕上 `2.5vw = 36px`，超过 2rem=32px，取 32px；中间的插值区间是 640px~1280px。这条式子说明 `clamp` 的三个参数分别是"下限、随视口变化的中间值、上限"，而不是"最小值、首选值、最大值"的随意排列。

### 1.9 流体排版：clamp 的斜率推导

**结论**：`clamp(min, preferred, max)` 的中间项写成 `A rem + B vw` 时，`B` 决定"每宽 1px 字号涨多少"，`A` 决定截距。要精确命中"320px 时 16px、1280px 时 20px"，可以按线性插值直接算出来，而不是试参数。

**机制**：

```text
目标：宽度 320px → 16px；宽度 1280px → 20px
斜率（px / px）= (20 - 16) / (1280 - 320) = 4 / 960 = 0.0041667
换成 vw：0.0041667 × 100 = 0.41667vw
截距 = 16 - 0.0041667 × 320 = 14.667px = 0.9167rem
```

```css
body {
  font-size: clamp(1rem, 0.9167rem + 0.4167vw, 1.25rem);
}
```

验证：1280px 时 `14.667 + 0.41667 × 12.8 = 20px`；1440px 时公式给 20.83px，被上限 1.25rem=20px 截住。

**边界/代价**：

- 纯 `vw` 字号不随用户字号设置变化（无障碍问题），所以 `clamp` 的上下限**必须用 rem**，让用户偏好始终有影响；
- `clamp` 只做连续插值，不做"断点式跳变"；排版系统若需要在小屏突然换字号，仍要媒体查询或容器查询；
- 用 `cqi` 替代 `vw` 可以把同一段流体排版放进组件，但组件在极窄容器里会顶到下限，需检查下限是否仍可读。

**实践/追问**：追问"`font-size: clamp(1rem, 2.5vw, 2rem)` 有什么风险"：中间段完全由视口宽度驱动，用户放大字号时只有下限 1rem 生效，实际正文可能仍停在 16px，无法达到 WCAG 200% 缩放要求；正确写法是 `clamp(1rem, 0.9rem + 0.5vw, 1.25rem)` 这样把 rem 放进中间项。

### 1.10 单位对照总表

| 单位 | 参照 | 会复合吗 | 典型用途 | 主要陷阱 |
| --- | --- | --- | --- | --- |
| `px` | CSS 参考像素（× DPR 落到设备像素） | 否 | 边框、阴影、需要像素级固定的细节 | 绘制期按设备像素取整；设计稿 1px 可能指设备像素 |
| `em` | 属性为 font-size 时 → 父级字号；其他 → 自身字号 | **是**（font-size 场景） | 组件内部随文字缩放的间距 | 嵌套复合、媒体查询里参照系又不同 |
| `rem` | 根元素字号 | 否 | 正文、间距、布局尺寸 | 根字号被 JS 接管后失去可访问性 |
| `%` | 按属性各自规定（宽/高/包含块宽度/自身字号…） | 视属性 | 自适应宽度、比例盒、居中 | `height` 依赖包含块高度；padding 上下也按宽度 |
| `vw/vh` | 初始包含块 1%（`vh`=`lvh`） | 否 | 全屏、流体尺寸 | `100vw` 含滚动条 → 横向溢出；字号无视用户设置 |
| `svh/lvh/dvh` | 小/大/动态视口 | 否 | 移动端全屏布局 | `dvh` 滚动中变化 → 抖动 |
| `vmin/vmax` | 宽高中较小/较大者 | 否 | 正方形、随短边缩放 | 横竖屏切换时参照翻转 |
| `ch` | `0` 的 advance | 否 | 行长控制 | 比例字体下不等于字符平均宽度；中文偏窄 |
| `ic` | `水` 的 advance | 否 | CJK 行长 | 依赖字体提供度量 |
| `lh/rlh` | 当前/根元素行高 | 否 | 垂直节奏 | `line-height: normal` 时不稳定 |
| `cqw/cqi` | 查询容器宽/内联尺寸 1% | 否 | 组件内随容器缩放 | 无合格容器时回退 `sv*` |
| `cqh/cqb` | 查询容器高/块尺寸 1% | 否 | 容器高度相关的排版 | 只声明 `inline-size` 的容器上会回退 |
| `cqmin/cqmax` | 容器两轴较小/较大者 | 否 | 等比缩放的安全值 | 同 `cqh` |
| `fr` | grid 轨道剩余空间份额 | — | 网格分栏 | 不是长度单位，不能出现在 `calc()` 里 |

---

## 2. 媒体查询：语法、特性与断点策略

### 2.1 语法与逻辑组合

**结论**：媒体查询由「媒体类型 + 若干特性条件」组成，用 `and` 连接、逗号表示"或"、`not` 取反；Media Queries 4 引入的 **range 语法**（`width <= 768px`）比 `min-width/max-width` 更贴近"区间"的语义，且能一次表达闭区间。

**机制**：

```css
/* 传统写法：区间要写两条，且边界容易重叠或漏掉 */
@media (min-width: 48em) and (max-width: 63.99em) { /* 平板 */ }

/* range 语法：闭区间、开区间、混合都可以 */
@media (48em <= width < 64em) { /* 平板 */ }
@media (width < 48em) { /* 手机 */ }
@media (width >= 64em) and (orientation: landscape) { /* 桌面横屏 */ }

/* 逗号 = or；not 作用于整个查询（必须写在最前） */
@media (hover: none), (pointer: coarse) { /* 触屏或无悬停 */ }
@media not all and (monochrome) { /* 非单色设备 */ }
```

| 语法元素 | 含义 | 注意 |
| --- | --- | --- |
| `and` | 逻辑与 | 特性条件之间必须写，不能像 `or` 那样省略 |
| `,` | 逻辑或（任一查询成立即应用） | 逗号分隔的是**整条查询**，不是条件 |
| `or` | 逻辑或（Media Queries 4） | 可与 `and` 混用，但建议加括号分组 |
| `not` | 对整个查询取反 | 只能出现在查询开头；`not (color)` 与 `not all and (color)` 等价 |
| `only` | 历史遗留，阻止旧浏览器误解析 | 现代浏览器可省略 |
| range 语法 | `<=` `<` `>=` `>`，可双向 `A <= width <= B` | Chrome 104 / Safari 16.4 / Firefox 63 起支持（Firefox 版本 caniuse 记 63、社区常引 102，以 MDN 兼容表为准），caniuse 覆盖率约 96% |

**边界/代价**：`min-width` 与 range 语法**语义完全一致**（`min-width: 48em` ≡ `width >= 48em`），差异只在可读性与"闭区间表达"。混用两种风格会让代码库出现"48em 到底含不含"的歧义——`min-width` 含、`max-width` 含，两条相接的查询在 48em 处会同时命中，于是习惯写 `47.99em` 这种小数。range 语法用 `<` 直接消除歧义，是更值得推广的写法。

**实践/追问**：追问"`@media (min-width: 48em) and (max-width: 63.99em)` 为什么不用 64em"：因为 `max-width: 64em` 与 `min-width: 64em` 在恰好 64em 时**都成立**，规则双命中、后写的赢；`47.99em` 是用小数模拟开区间。range 语法 `48em <= width < 64em` 一行解决。

### 2.2 能力与偏好特性

**结论**：媒体查询有两类用途——**适配视口**（width/height/orientation/resolution/aspect-ratio）和**适应用户与环境**（prefers-color-scheme / prefers-reduced-motion / prefers-contrast / hover / pointer / color-gamut）。后者是"响应式"里最容易被忽略、但在面试与无障碍审查中最容易被追问的部分。

**机制**：高频特性一览：

| 特性 | 取值 | 用途 | 注意 |
| --- | --- | --- | --- |
| `prefers-color-scheme` | `light` / `dark` / `no-preference` | 深色模式（配合 `color-scheme` 属性） | 自 Chrome 76 / Firefox 67 / Safari 12.1 起支持；`no-preference` 已基本不再出现 |
| `prefers-reduced-motion` | `reduce` / `no-preference` | 关闭或减弱动画（前庭功能敏感用户） | 不要一刀切 `animation: none`，改为缩短时长/去位移 |
| `prefers-contrast` | `more` / `less` / `custom` / `no-preference` | 高对比模式 | 支持面比 color-scheme 窄，且各平台触发方式不同；`forced-colors` 是另一套（Windows 高对比） |
| `hover` / `any-hover` | `hover` / `none` | 是否存在可悬停的主输入设备 | 触屏笔记本 `any-hover: hover` 但 `hover: none`；悬停样式要用 `@media (hover: hover)` 保护，避免触屏"粘住" |
| `pointer` / `any-pointer` | `fine` / `coarse` / `none` | 主指针精度 | 触屏用 `coarse`，可据此放大点击目标（≥ 44×44 CSS px） |
| `orientation` | `portrait` / `landscape` | 横竖屏 | 软键盘弹出也会改变可用高度，别把 orientation 当"设备姿态" |
| `resolution` | `dppx` / `dpi` / `dpcm` | 高清屏资源、细线 | `min-resolution: 2dppx` 等价于旧写法 `-webkit-min-device-pixel-ratio: 2` |
| `color-gamut` | `srgb` / `p3` / `rec2020` | 广色域颜色 | 需配合 `@supports (color: color(display-p3 1 0 0))` 做双层回退 |
| `display-mode` | `browser` / `standalone` / `fullscreen` | PWA 独立窗口样式 | 与 `navigator.standalone` 配合判断 |
| `scripting` | `none` / `initial-only` / `enabled` | JS 不可用时降级 | 渐进增强的 CSS 侧表达 |

```css
@media (prefers-color-scheme: dark) {
  :root { color-scheme: dark; --surface: #14161a; --text: #e8eaed; }
}

@media (prefers-reduced-motion: reduce) {
  .card { transition-duration: 0.01ms; }
  .hero-parallax { transform: none; }   /* 去掉位移而不是去掉全部动效 */
}

@media (hover: hover) and (pointer: fine) {
  .btn:hover { background: var(--btn-hover); }
}
```

**边界/代价**：偏好特性是**用户意图**而不是设备能力，浏览器/系统不保证如实上报：某些 Android 浏览器在省电模式下会谎报 `prefers-reduced-motion: reduce`，部分桌面环境不暴露 `prefers-contrast`。因此它们适合做"增强/降级"，不适合做唯一的功能开关。

**实践/追问**：追问"为什么 `:hover` 样式要包在 `@media (hover: hover)` 里"：触屏设备点击后 `:hover` 会保持到下一次点击（sticky hover），导致"点过的按钮一直高亮"；用媒体查询把悬停样式限定在真有悬停能力的设备上，是纯 CSS 的解法。

### 2.3 断点策略：移动优先还是桌面优先

**结论**：断点应该由**内容在什么宽度下开始变难看**决定，而不是由设备型号决定；实现上用**移动优先（`min-width` 递进）**作为默认，因为它更符合"基础样式最简、增强逐层叠加"的级联模型，也能避免桌面样式泄漏到手机。

**机制**：两种写法的结构与代价：

| 策略 | 写法 | 优点 | 代价 |
| --- | --- | --- | --- |
| 移动优先 | 基础样式写手机，`@media (min-width: 48em)` 起逐级增强 | 移动端 CSS 最少、加载最快；新增断点只追加；符合渐进增强 | 桌面端要读一长串 `min-width` 才能拼出最终样式 |
| 桌面优先 | 基础样式写桌面，`@media (max-width: 63.99em)` 逐级降级 | 桌面为主的产品改版直观 | 手机端要先下载完整桌面样式再覆盖；断点用 `max-width` 时边界易重叠 |
| 容器优先 | 组件内用 `@container`，页面级只留少量 `@media` | 组件在侧栏/主区/弹窗中都能自适应 | 需要规划容器层级；容器查询不能选中容器自身 |

典型的内容驱动断点（以 16px 根字号换算）：

| 断点 | 触发原因（内容信号） | 常见变化 |
| --- | --- | --- |
| `30em`（480px） | 两栏卡片挤到文字只剩 6~8 字/行 | 卡片改单列 |
| `48em`（768px） | 侧栏 + 主内容并排后主内容 < 45 字符行长 | 侧栏折叠为抽屉/顶部导航 |
| `64em`（1024px） | 三栏布局每栏 < 18rem，图片开始被裁 | 三栏改两栏 |
| `80em`（1280px） | 容器达到设计最大宽度，留白过多 | 增加外层留白、内容不再拉宽 |

**边界/代价**：`640/768/1024/1280` 这些数字来自设备史（Tailwind 的默认断点、Bootstrap 体系的常见档位），**不是物理规律**；照抄会导致"在 800px 的平板上刚好卡在最难受的区间"。设备断点（按 iPhone/iPad 型号）在折叠屏、分屏、桌面窗口自由缩放的环境下已完全失效——同一个 1024px 可能是平板竖屏，也可能是桌面窗口的一半。另一个常见错误是**同一文件混用 `min-width` 与 `max-width`**，一旦断点顺序调整，覆盖关系就会反转。

**实践/追问**：追问"断点该由内容还是设备决定"：由内容决定——把浏览器拉宽，直到布局"看起来要坏"的那一刻记下宽度，就是断点；设备只提供测试样本。这也是为什么设计系统里断点变量应命名为 `bp-sm/md/lg`（语义），而不是 `bp-iphone`。

### 2.4 媒体查询里的 em 与用户字号缩放

**结论**：媒体查询中的 `em`（和 `rem`）**相对初始字号**（浏览器默认字号，通常 16px），既不是父级字号，也不是 `html { font-size }` 设定的值。因此 `@media (min-width: 48em)` 在默认设置下等于 768px；用户把默认字号调到 20px 后，它变成 960px——**字号偏好越大，越早切到"宽屏"布局**。

**机制**：规范规定媒体查询中的相对单位按"初始值"计算，因为媒体查询在文档树之外求值，没有元素上下文可参考。这条规则带来两个推论：

1. `html { font-size: 62.5% }` 不会把 `40rem` 的断点变成 400px，它仍是 640px；
2. 用 em 写断点，等于把"用户对文字大小的偏好"接入了布局决策——这是可访问性上的加分项（WCAG 1.4.4 要求文本可放大 200% 而不丢内容），也是很多设计系统坚持 em 断点的原因。

```css
/* 默认 16px 时 = 768px；用户默认 20px 时 = 960px */
@media (min-width: 48em) { .layout { grid-template-columns: 16rem 1fr; } }
```

**边界/代价**：em 断点会让"设计稿验收"变得不直观（QA 在默认字号下量到 768px，开发写的是 48em）；如果产品强依赖像素级一致的切换点，px 断点更可控，但牺牲了字号偏好适配。浏览器**缩放**（Ctrl/Cmd +）与**字号设置**是两件事：缩小时 CSS 视口变窄，px 与 em 断点都会触发；字号设置只影响 em/rem 断点。排查"用户说布局错乱"时要先分清是哪种。

**实践/追问**：追问"`@media (max-width: 40em)` 在用户放大字号后会发生什么"：40em 变成 800px，原本只在窄屏生效的样式会在更宽的窗口上生效——布局会"提前"进入移动形态，这通常是期望行为（字大了，空间就不够了）。这也是"不要用 px 写断点"的核心理由。

### 2.5 断点为什么不能写成 CSS 变量

**结论**：`@media (min-width: var(--bp-md))` **不合法**。CSS 自定义属性是"逐元素、在计算值阶段解析"的，而媒体查询在**选择元素之前**就要完成求值，两者所处的阶段与作用域根本不重叠。规范给出的原生答案是 `@custom-media`，但它至今没有进入 Baseline，生产上要靠 Sass 变量或 PostCSS 在构建期展开。

**机制**：

```css
/* ❌ 无效：媒体查询条件里不允许 var() */
:root { --bp-md: 48em; }
@media (min-width: var(--bp-md)) { /* 整条查询无效，规则被忽略 */ }

/* ✅ 规范方案：Media Queries 5 的 @custom-media */
@custom-media --md (min-width: 48em);
@media (--md) { /* ... */ }

/* ✅ 工程方案：Sass 变量（编译期替换） */
$bp-md: 48em;
@media (min-width: $bp-md) { /* ... */ }
```

| 方案 | 生效阶段 | 现状（截至 2026-11） | 适用 |
| --- | --- | --- | --- |
| CSS 自定义属性 | 运行时、逐元素计算值 | **不能用于媒体查询** | 值、颜色、间距 |
| `@custom-media` | 解析期、全局作用域 | MDN 标注"Limited availability / 实验性"：Chrome 无支持、Safari 无支持、Firefox 仅实验性启用 | 未来原生方案，现在需回退 |
| Sass/Less 变量 | 构建期文本替换 | 全支持 | 现有主流做法 |
| PostCSS `postcss-custom-media` | 构建期展开为字面量 | 全支持（`postcss-preset-env` 内置） | 想写标准语法的工程 |

**边界/代价**：`@custom-media` 还有一个语义细节——它是**全局**的、按"声明处"求值，同名重复定义不会回溯已解析的引用；`matchMedia('(--md)')` 也读不到它。所以即使将来支持，它也不是"媒体查询版 CSS 变量"，不能在组件内局部覆盖。

**实践/追问**：追问"为什么媒体查询不能用 var()"：媒体查询决定"哪些规则参与级联"，而 `var()` 的替换发生在"元素已经匹配、进入计算值阶段"之后——如果媒体查询要依赖元素上的变量，就出现了"要先匹配才能知道能不能匹配"的循环。规范选择在解析期就把条件固定下来，因此只能接受字面量或构建期展开。

---

## 3. 容器查询：组件级响应式

### 3.1 container-type：inline-size 与 size

**结论**：`container-type` 把元素声明为查询容器：`inline-size` 只在内联轴建立尺寸查询（块轴仍由内容撑开，是绝对主力）；`size` 在两个轴都建立，但**要求块轴尺寸已经确定**，否则元素高度塌陷为 0。

**机制**：

| 取值 | 建立的包含 | 可查询 | 适用 | 代价 |
| --- | --- | --- | --- | --- |
| `normal`（默认） | 无尺寸包含 | 仅"按名字"的查询与样式查询 | 普通元素 | 不能做尺寸查询 |
| `inline-size` | layout + style + inline-size containment | `width`/`inline-size` 及其 `min-/max-` | 卡片、侧栏、列表项等"宽度由外部决定、高度由内容决定"的组件 | 块轴尺寸仍依赖内容，`cqh/cqb` 无合格容器（回退 `sv*`） |
| `size` | layout + style + **size** containment | 两个轴 | 图表、地图、固定高度面板等"两轴都确定"的容器 | 高度必须由外部给定；否则塌陷为 0 |

`size` 塌陷的最小复现：

```css
/* ❌ 高度本应由内容决定，但 size containment 让元素不再参考内容 */
.hero { container-type: size; }        /* 计算高度 = 0，内容看不见 */

/* ✅ 方案一：明确高度 */
.hero { container-type: size; block-size: 100svh; }

/* ✅ 方案二（更常用）：只查内联轴 */
.hero { container-type: inline-size; }
```

**边界/代价**：`container-type` 不只是"打个标记"，它附带**布局包含**：该元素会成为后代绝对定位/固定定位元素的包含块，并建立独立的格式化上下文与层叠上下文。这条副作用经常被忽略——

```css
.card { container-type: inline-size; }
.card .tooltip { position: fixed; inset-block-start: 0; }  /* 现在相对 .card 定位，不再相对视口 */
```

**实践/追问**：追问"为什么 MDN 的示例几乎都用 `inline-size`"：绝大多数组件只需要"我有多宽"这一个信息，`inline-size` 不引入块轴包含、不会塌陷，代价最小。只有"容器高度也是外部决定的"（如仪表盘格子）才需要 `size`。

### 3.2 container-name 与匹配规则

**结论**：`container-name` 给容器命名，让 `@container name (条件)` 精确命中指定容器，而不是"最近的容器"；`container` 简写是 `name / type`。匹配规则有三条：按名字找**最近的同名祖先**、无名查询找**最近的有相应 type 的祖先**、`@container` 只能作用于**容器的后代**。

**机制**：

```css
.layout { container: page / inline-size; }      /* name / type */
.card   { container: card / inline-size; }

@container card (min-width: 30rem) {
  .card__body { display: grid; grid-template-columns: 12rem 1fr; gap: 1rem; }
}

/* 只写名字、不写条件：命中所有 class 同名的容器后代（"按名字的查询"） */
@container card {
  .card__title { font-weight: 600; }
}
```

> 支持提示：name-only 查询（`@container card { … }`，不带条件）是较新的子特性，旧浏览器（如 Safari 26.4 之前的版本）会把整条规则直接忽略。因此它的默认样式必须能独立成立，需要兼容旧内核时改写为带条件的等价形式 `@container card (min-width: 0px)`；具体支持面以 MDN 兼容表为准。

| 写法 | 匹配对象 | 找不到时 |
| --- | --- | --- |
| `@container (min-width: 30rem)` | 最近的有尺寸查询能力的祖先 | 规则不生效 |
| `@container card (min-width: 30rem)` | 最近的 `container-name: card` 的祖先 | 规则不生效（**不会**退回无名查询） |
| `@container card` | 任意 `container-name: card` 的祖先 | 规则不生效 |
| 在容器自身的规则里写 `@container` | 只影响后代 | 容器自身永远不会被自己的查询选中 |

**边界/代价**：命名冲突是最常见的"查了没反应"——页面上多个组件都叫 `card`，内层组件里的查询会命中**内层**的 `card`（最近的同名祖先），外层样式不再生效；反过来，如果只想让查询命中某个特定层级，就必须保证中间没有同名容器。另一个细节：MDN 指出尺寸查询**一律测量内容盒（content box）**，所以容器的 `padding` 不计入 `min-width` 判定，跨组件复用时要按内容盒规划阈值。

**实践/追问**：追问"容器查询能选中容器自己吗"：不能。`@container` 的规则只作用于容器后代，容器自身的样式无法依据自己的尺寸变化。需要"容器自身随空间变"时，给它外面再包一层容器（外层查询、内层被选中），或者用 `:has()` 从子元素状态反推——后者是另一条路，不在本文范围。

### 3.3 容器查询单位

**结论**：`cqw/cqi`、`cqh/cqb`、`cqmin/cqmax` 让"容器内的一切"按容器尺寸等比缩放，是容器查询从"开关"升级为"连续响应"的关键。使用前必须确认容器类型与轴匹配，否则会静默回退到小视口单位。

**机制**：

```css
.card { container-type: inline-size; container-name: card; }

.card__title {
  font-size: clamp(1.125rem, 1rem + 2cqi, 1.75rem);   /* 文字随卡片宽度温和放大 */
}
.card__media {
  inline-size: 100%;
  block-size: 56cqi;          /* 16:9 左右的容器内比例 */
  object-fit: cover;
}

/* 两轴都能查的容器（size）才可以放心用 cqh */
.chart { container-type: size; block-size: 20rem; }
.chart__label { font-size: max(0.75rem, 3cqh); }
```

| 单位 | 参照 | 无合格容器时 |
| --- | --- | --- |
| `cqw` | 容器宽度 1% | 回退 `svw` |
| `cqi` | 容器内联尺寸 1% | 回退 `svi` |
| `cqh` | 容器高度 1% | 回退 `svh` |
| `cqb` | 容器块尺寸 1% | 回退 `svb` |
| `cqmin` | 两轴较小者 1% | 回退对应轴的小视口单位 |
| `cqmax` | 两轴较大者 1% | 同上 |

**边界/代价**：`cqi` 在 `container-type: inline-size` 下总能解析；`cqh/cqb` 只有 `size` 容器才保证可用。**容器尺寸变化会触发后代重排**，在容器宽度频繁变化（拖拽分栏、动画展开）时，用 `cqi` 驱动的字号会产生连续重排；此时用 `clamp` 限制范围、或只在断点式 `@container` 里改变尺寸，比连续插值更省。

**实践/追问**：追问"`cqw` 和 `vw` 在同一个组件里混用会怎样"：组件被放进窄侧栏时，`vw` 仍然按整屏计算，字号/间距会明显偏大，组件看起来"不跟上下文走"；容器查询单位的意义就是把组件的比例基准从"屏幕"换成"我被放进的空间"。

### 3.4 样式查询：现状与边界

**结论**：样式查询 `@container style(--variant: compact)` 让后代根据容器的**自定义属性值**改变样式，不需要容器有尺寸包含；但它**目前只支持自定义属性**（不支持任意属性/声明），且尚未进入 Baseline——Chrome 111+、Safari 18+ 为"仅自定义属性"的部分支持，Firefox 约 151 起支持（caniuse 口径，截至 2026-11）。

**机制**：

```css
.toolbar { --density: compact; }        /* 普通元素即可，无需 container-type */

@container style(--density: compact) {
  .toolbar__item { padding-block: 0.25rem; }
}
@container style(--density: comfortable) {
  .toolbar__item { padding-block: 0.75rem; }
}
```

要点：

- 任何非空元素都能成为样式查询容器（`container-type: normal` 即可），不引入尺寸包含，因此没有 3.1 的塌陷问题；
- 判定依据是自定义属性的**计算值**；通用口径是「声明过即 true、未声明即 false」，与 `@property` 的 `initial-value` 比较的布尔细节以规范和实测为准（未注册属性在不同实现上的处理并不完全一致）；
- 支持范围仍是"自定义属性"这一子集，规范设想的"查询任意属性/声明"尚未实现；
- Safari 18 曾有一个限制：根元素不能作为容器（caniuse 备注）。

**边界/代价**：把组件变体系统建立在样式查询上，意味着**降级时变体样式整体失效**（不是"稍微难看"，而是"回到默认密度"），所以必须保证无样式查询时的默认值就是可用状态。另一条路是把变体编码成类名（`.toolbar--compact`），兼容性最好但需要 JS/模板配合切换类名；样式查询的价值在于"父级只设一个变量，所有后代自动响应"。

**实践/追问**：追问"样式查询能替代主题的 class 切换吗"：可以作为增强——主题色用自定义属性已经能穿透（`var()` 天然继承），样式查询解决的是"根据变量值改变**其他属性**（间距、布局、显隐）"。在 2026 年用它要配 `@supports` 或保证默认态可用。

### 3.5 选型：容器查询还是媒体查询

**结论**：**页面骨架用媒体查询，组件内部用容器查询**。判断标准是"这个变化应该由视口决定还是由我被放进的空间决定"：导航折叠、页面分栏属于前者；卡片横排/竖排、按钮显隐图标属于后者。

**机制**：对照表：

| 维度 | 媒体查询 | 容器查询 |
| --- | --- | --- |
| 参照 | 视口（含地址栏、缩放） | 最近的查询容器尺寸/样式 |
| 复用性 | 组件换个位置就失效（侧栏里的卡片仍按全屏断点） | 组件在任何容器里自适应 |
| 能否查询自身 | 不适用 | 不能，只影响后代 |
| 前置成本 | 零 | 要在祖先声明 `container-type`，并承担布局包含副作用 |
| 降级 | 全支持 | 需 `@supports (container-type: inline-size)` 兜底或保证默认布局可用 |
| 适用层级 | 页面级布局、导航、打印、偏好 | 设计系统组件、可复用卡片、仪表盘面板 |

```css
/* 页面骨架：媒体查询 */
@media (min-width: 64em) {
  .page { grid-template-columns: 16rem minmax(0, 1fr); }
}

/* 组件：容器查询，同一份组件放进主区/侧栏/弹窗都成立 */
.card-wrap { container-type: inline-size; }
@container (min-width: 28rem) {
  .card { display: grid; grid-template-columns: 10rem 1fr; }
}
```

**边界/代价**：容器查询不是"更高级的媒体查询"，它解决的是**组件可移植性**；页面级布局仍然需要媒体查询，因为页面容器的宽度本来就等于视口。全面容器化的代价是每个组件都要包一层容器元素，DOM 变深、布局包含增多，且调试时"为什么这个查询没命中"要多看一层祖先链。

**实践/追问**：追问"设计系统组件该不该只写容器查询"：该以容器查询为主，但保留 `@supports` 降级——不支持容器查询的旧 WebView（App 内嵌、老 Android）会把组件渲染成"默认单列"，只要默认样式可用就不算事故；反过来，只用媒体查询的组件在侧栏里必然错。

---

## 4. 响应式策略与移动端适配

### 4.1 viewport meta 与缩放

**结论**：移动端浏览器默认使用约 980px 的"布局视口"把桌面页面整体缩小显示；`<meta name="viewport" content="width=device-width, initial-scale=1">` 让布局视口等于设备宽度、初始缩放为 1，这是所有移动端适配的前提。**禁用缩放（`user-scalable=no` / `maximum-scale=1`）是错误做法**：它损害低视力用户，且在 iOS 10 之后 Safari 直接忽略（根本达不到目的）。

**机制**：

```html
<!-- 标准写法 -->
<meta name="viewport" content="width=device-width, initial-scale=1">

<!-- 刘海屏/全面屏：让页面延伸进安全区，再用 env() 留白（见 4.5） -->
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

| 属性 | 作用 | 建议 |
| --- | --- | --- |
| `width=device-width` | 布局视口 = 设备宽度（CSS px） | 必写 |
| `initial-scale=1` | 初始缩放 1:1 | 必写（部分浏览器缺省值不是 1） |
| `viewport-fit=cover` | 页面铺满刘海/圆角区域 | 全屏设计时写，配 `env(safe-area-inset-*)` |
| `maximum-scale` / `user-scalable=no` | 禁止用户缩放 | **不要用**：WCAG 1.4.4 违规，iOS 10+ 忽略，Android 部分场景仍生效造成体验分裂 |
| `interactive-widget` | 软键盘弹出时如何影响视口 | Chromium 系可用，见 4.6 |

**边界/代价**：`width=device-width` 的"设备宽度"是 CSS 像素宽度（iPhone 12 是 390px），不是物理分辨率；横屏时它会变（844px），所以任何"按 375 设计、只适配竖屏"的假设都会在横屏破功。另外，桌面浏览器对 viewport meta 基本无视，把它当"移动端专属开关"更准确。

**实践/追问**：追问"为什么 iOS 10 之后不再支持 `user-scalable=no`"：出于无障碍考虑（允许缩放是 WCAG 要求），Safari 忽略该指令，用户仍可双指缩放。因此正确做法不是禁缩放，而是**让布局在放大后仍然可用**（不用固定宽度、不用 `position: fixed` 铺满的绝对布局）。

### 4.2 一套代码还是两套

**结论**：现代默认是**一套响应式代码**；"PC 站 + M 站两套"只在极端场景（历史包袱、移动端交互模型完全不同、性能预算极紧）才成立，代价是双份维护、双份 SEO 与跳转体验。

**机制**：取舍表：

| 方案 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| 响应式一套 | 同一 URL、同一 DOM，CSS/容器查询适配 | SEO 集中、分享链接一致、维护一份 | 移动端会下载部分用不到的样式/组件；复杂交互要抽象 |
| 两套（m./pc.） | 服务端 UA 判断跳转或独立域名 | 各自极致优化、交互模型自由 | 双份开发与回归；UA 判断不可靠（平板/折叠屏）；跳转破坏分享与深链；SEO 需 canonical 处理 |
| 一套 + 按需加载 | 响应式布局 + 动态 import 重组件 | 兼顾 | 需要构建与运行时判断，首屏可能闪 |

**边界/代价**：UA 判断在 iPad（桌面 UA）、折叠屏、微信内置浏览器上几乎不可靠；两套站点还会带来"用户在手机打开桌面链接 → 被跳转 → 丢失原始路径"的经典问题。除非产品明确要求（例如移动端是完全不同的业务），否则两套是负资产。

**实践/追问**：追问"移动端要不要单独做一套组件库"：不建议。容器查询让同一组件在窄容器里自动变成移动形态，比"两套组件 + 运行时切换"更省；真要按设备裁剪 JS，用动态 `import()` + `matchMedia` 而不是 UA 字符串。

### 4.3 响应式图片（简述）

**结论**：`srcset` + `sizes` 让浏览器按"布局宽度 × DPR"挑选合适尺寸的图；`<picture>` + `<source media>` 用于**艺术指导**（不同断点裁不同构图）或格式降级（AVIF/WebP/JPEG）。它与 CSS 的关系是：**CSS 决定图片的布局宽度，`sizes` 负责把这个宽度提前告诉浏览器**——否则预加载扫描器只能按 100vw 猜，白下载大图。

**机制**：

```html
<img
  src="hero-800.jpg"
  srcset="hero-400.jpg 400w, hero-800.jpg 800w, hero-1600.jpg 1600w"
  sizes="(min-width: 64em) 50vw, 100vw"
  width="1600" height="900" alt="…">

<picture>
  <source media="(min-width: 64em)" srcset="hero-wide.avif" type="image/avif">
  <source srcset="hero-square.avif" type="image/avif">
  <img src="hero-square.jpg" alt="…">
</picture>
```

**边界/代价**：`sizes` 写错（例如 CSS 里是 `max-inline-size: 40rem` 而 `sizes` 写 `100vw`）会导致下载过大图片；CSS 通过 `image-set()` 选择背景图，但 `sizes` 对它无效。`<picture>` 的 `media` 是**视口**条件，不能感知容器宽度——容器查询目前无法参与图片选择，这是"组件级响应式"的一个现实缺口。

**实践/追问**：追问"`srcset` 的 `w` 描述符和 `x` 描述符区别"：`w` 配合 `sizes` 按"布局宽度 × DPR"选图（推荐），`x` 直接按 DPR 选（如 `2x`），后者在响应式布局里容易选错。一句话：图片自适应交给浏览器，但要把布局宽度如实告诉它。

### 4.4 1px 边框：从 DPR 到 border snapping

**结论**：移动端"1px 边框太粗"的本质是**设计稿的 1 物理像素**被写成了 1 CSS 像素，在 DPR 2/3 上变成 2~3 个物理像素。现代最省事的写法就是 `border: 0.5px`——CSS Values 4 已把 border 宽度按设备像素吸附（border snapping）标准化，DPR 2 时 0.5px 正好落在 1 个设备像素上；但它**不保证在所有 DPR 下都更细**，需要按场景选方案。

**机制**：各方案对照：

| 方案 | 原理 | 效果 | 代价/限制 |
| --- | --- | --- | --- |
| `border: 0.5px` | 计算值 0.5px，绘制时吸附到最近设备像素 | DPR 2 → 1 设备像素（清晰细线）；DPR 3 → 1.5 吸附为 1 或 2；DPR 1 → 吸附为 1px（等于没细）或消失 | 结果依赖 DPR 与缩放；`1.5` 这类小数 DPR 下不稳定 |
| 伪元素 + `transform: scaleY(0.5)` | 画 1px 线再压扁一半 | 任意 DPR 都能得到视觉细线 | 线必须在整数设备像素上，否则发虚；要 `pointer-events: none`、处理 `transform-origin`；圆角处对不齐 |
| `background: linear-gradient` | 一半透明、一半颜色模拟半像素 | 不依赖 DPR | 与背景色混合，圆角/图片背景上难处理 |
| `box-shadow: 0 0 0 0.5px` | 阴影不做 border snapping，半像素以半透明呈现 | 看起来细，但**更淡更虚** | 无法得到实心 1 设备像素；受背景影响 |
| `border-image` + 渐变 | 用图片切片控制线宽 | 可做到物理 1 像素 | 与 `border-radius` 冲突；维护成本高 |
| SVG 描边 | `stroke-width` 支持小数并随 DPR 缩放 | 精确 | 需要额外资源/内联 SVG |

**边界/代价**：`0.5px` 的关键不是"浏览器支不支持这个值"，而是"**绘制阶段怎么吸附**"。Patrick Brosset 的实测（DPR 1.5、`border: 5px`）显示理论 7.5 设备像素被吸附成 7；同一元素的 inset `box-shadow` 则保留 7.5（半像素以半透明绘制）。这说明：border 会被取整、shadow/gradient 不会——所以"用 box-shadow 做细线"得到的是"更淡的线"，不是"更细的实线"。DevTools 里 Computed 面板显示 `0.5px` 只代表计算值，屏幕上看到的是吸附后的结果。

**实践/追问**：推荐的渐进增强写法：

```css
.hairline { border-block-end: 1px solid var(--line); }

@media (min-resolution: 2dppx) {
  .hairline { border-block-end-width: 0.5px; }   /* 高清屏上得到 1 设备像素 */
}

/* 必须在 DPR 1 也"看起来细"的场景才用缩放方案 */
.hairline--force::after {
  content: "";
  position: absolute;
  inset-inline: 0;
  inset-block-end: 0;
  block-size: 1px;
  background: var(--line);
  transform: scaleY(0.5);
  transform-origin: bottom;
  pointer-events: none;
}
```

追问"0.5px 在 Android Chrome 上有效吗"：能解析、能参与布局，但最终是否呈现为 1 个物理像素取决于 DPR 与合成器；DPR 2.75 的机器上 0.5px = 1.375 设备像素，吸附后可能仍是 1 或 2，视觉效果不如 DPR 2 稳定。需要绝对可控时用缩放方案，并在真机矩阵上验收。

### 4.5 安全区：env(safe-area-inset-*) 与 viewport-fit=cover

**结论**：全面屏/刘海屏的圆角与 Home 指示条会遮挡贴边内容。用 `viewport-fit=cover` 让页面铺满整屏，再用 `env(safe-area-inset-top/right/bottom/left)` 把关键内容推回安全区；`env()` 支持第二个参数作为回退值。

**机制**：

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

```css
.app {
  padding-block-start: env(safe-area-inset-top, 0px);
  padding-inline: max(1rem, env(safe-area-inset-left)) max(1rem, env(safe-area-inset-right));
}

.bottom-bar {
  position: fixed;
  inset-inline: 0;
  inset-block-end: 0;
  padding-block-end: max(0.5rem, env(safe-area-inset-bottom));
  /* 横屏时左右也可能有安全区（刘海在侧边） */
  padding-inline: env(safe-area-inset-left) env(safe-area-inset-right);
}
```

| 变量 | 典型来源 | 常见用途 |
| --- | --- | --- |
| `safe-area-inset-top` | 刘海/状态栏、iPad 状态栏 | 顶部导航内边距 |
| `safe-area-inset-bottom` | Home 指示条、手势条 | 底部 TabBar、悬浮按钮 |
| `safe-area-inset-left/right` | 横屏时的刘海/圆角 | 横屏全屏内容、侧边抽屉 |

**边界/代价**：不加 `viewport-fit=cover` 时 `env()` 全部为 0（浏览器已把页面限制在安全区内）；加了 cover 却忘了 `env()`，内容就会被刘海/指示条压住——两者必须成对出现。`env()` 不能在 `@media` 条件里使用，只能在声明值里；也不要用固定的 `padding-bottom: 34px` 硬编码，机型差异极大。

**实践/追问**：追问"为什么底部栏要用 `max(0.5rem, env(...))`"：安全区为 0 的设备上仍需最小留白，安全区大于留白时以安全区为准——`max()` 一行表达"两者取大"，比媒体查询判断机型可靠。

### 4.6 横竖屏、软键盘与 100vh

**结论**：移动端"全屏"有三个不同的高度概念——**布局视口**（`100%`/`vh` 的口径）、**可视视口**（`visualViewport.height`，软键盘弹出时会缩小）、**动态视口**（`dvh`，地址栏伸缩时变化）。软键盘只缩**可视视口**，不改变布局视口，所以 `100vh` 的容器不会跟着键盘收缩，`position: fixed` 的底部按钮会被键盘盖住。

**机制**：

```mermaid
flowchart LR
    A["布局视口 layout viewport<br/>100% / vh / lvh 的基准<br/>软键盘弹出时不变"] --> B["可视视口 visual viewport<br/>用户真正看到的区域<br/>软键盘弹出时变矮"]
    B --> C["动态视口 dvh<br/>随地址栏伸缩变化<br/>不含软键盘"]
```

| 问题 | 现象 | 处置 |
| --- | --- | --- |
| 地址栏伸缩 | `100vh` 内容被地址栏遮挡或出现多余滚动 | `min-block-size: 100svh`，需要贴合时用 `100dvh` |
| 软键盘弹出 | 底部固定按钮被遮、输入框被挡 | 用 `visualViewport` 计算可用高度；避免 `position: fixed` 的底栏承载输入 |
| 横屏 | 高度骤减，`100vh` 布局溢出 | 用 `min-block-size` 而非固定 `height`；横屏内容区允许滚动 |
| iOS 聚焦 | 键盘弹出时页面被"顶起"后不回落 | 监听 `visualViewport.resize`，必要时 `scrollIntoView` |

```js
// 用可视视口高度驱动全屏弹层（软键盘弹出时自动收缩）
const vv = window.visualViewport;
const sync = () => {
  if (!vv) return;                    // 旧 WebView 无 visualViewport，直接跳过
  document.documentElement.style.setProperty('--vvh', `${vv.height}px`);
};
vv?.addEventListener('resize', sync);
vv?.addEventListener('scroll', sync);
sync();
```

```css
.sheet {
  block-size: min(80svh, var(--vvh, 80svh));
  overflow: auto;
}
```

**边界/代价**：`dvh` 不含软键盘（它只跟踪浏览器 UI），所以"用 dvh 解决键盘遮挡"是错的；`interactive-widget=resizes-content` 能让 Chromium 系把键盘计入视口尺寸，但 WebKit 对该键支持不一致，iOS 上仍要 `visualViewport`（截至 2026-11 以 MDN 为准）。`visualViewport` 的 `resize` 在键盘动画期间会高频触发，回调里只做 `style.setProperty` 这类轻量操作，不要触发布局读取循环。

**实践/追问**：追问"`position: fixed` 底部按钮 + 输入框为什么会失效"：fixed 相对**布局视口**定位，键盘只缩可视视口，所以按钮仍贴在布局视口底部（被键盘覆盖）；同时 iOS 在键盘弹出时可能滚动页面，fixed 元素出现"漂移"。解法是把底栏放进 `dvh`/`visualViewport` 驱动的 flex 布局里，而不是 fixed 贴底。

### 4.7 300ms 点击延迟与 touch-action

**结论**：早期移动浏览器为判断"双击缩放"会在 `click` 前等约 300ms；设置 `width=device-width` 的 viewport 后（Chrome 32+ 起）该延迟基本消失，现代浏览器不再普遍存在。若仍遇到"点击迟钝"，优先检查是否缺少 viewport meta、是否有 `touchstart` 里调用了 `preventDefault` 阻塞，而不是引入 fastclick 这类历史库。

**机制**：

| 手段 | 作用 | 代价 |
| --- | --- | --- |
| `width=device-width` | 告诉浏览器页面已适配，无需双击缩放判定 | 无（本来就该写） |
| `touch-action: manipulation` | 允许平移与双指缩放，**禁用双击缩放**，从而去掉延迟 | 该元素上双击放大失效（可接受） |
| `touch-action: none` | 禁用所有手势（含滚动） | 会锁死滚动，只能用于画布/拖拽控件 |
| `touch-action: pan-y` | 只允许纵向滚动 | 横向滑动交给 JS（轮播、抽屉） |
| `preventDefault()` on `touchstart` | 阻止后续合成事件 | 可能连滚动、点击一起杀掉；监听器需 `{ passive: false }` |

```css
.btn, .list-item { touch-action: manipulation; }
.carousel { touch-action: pan-y; }   /* 横向手势自己处理，纵向仍可滚页 */
```

**边界/代价**：`touch-action` 只影响**指针手势**，不影响键盘与辅助技术；它也不能解决"点击后样式延迟反馈"——后者要靠 `:active` 即时反馈（或 `@media (hover: none)` 下的按下态）。另外，`touch-action: none` 常被误用于"防止页面滚动"，结果连输入框滚动都失效。

**实践/追问**：追问"fastclick 还需要吗"：不需要。它在 `width=device-width` 的现代浏览器上是负优化（额外的事件拦截与兼容分支），还会与 `touch-action`、被动监听器冲突。面试里答"300ms 源于双击缩放判定，viewport meta 与现代浏览器已基本消除，必要时用 `touch-action: manipulation`"即可。

---

## 5. 移动端适配方案的演进

### 5.1 rem + flexible：为什么流行，又为什么退潮

**结论**：rem + flexible 的核心是**用 JS 把根字号设成 `clientWidth / 10`**，让 `1rem` 等于设计稿宽度的 1/10，于是"设计稿 px ÷ 75（或 100）= rem"。它在 2015~2019 年流行，是因为当时 `vw` 兼容性差、`calc/clamp` 不可用、设计稿是 750px 定宽；它退潮，是因为**用 JS 覆盖根字号**这件事同时破坏了可访问性、首屏稳定性与组件可移植性。

**机制**：

```js
// lib-flexible 的核心（简化）
function refreshRem() {
  const width = document.documentElement.clientWidth;
  document.documentElement.style.fontSize = width / 10 + 'px';   // 375px → 37.5px
}
window.addEventListener('resize', refreshRem);
refreshRem();
```

配套 `postcss-px2rem`（`remUnit: 75`）把设计稿 px 转成 rem：设计稿 750 宽、`1rem = 75px`，一个 150px 的按钮写成 `2rem`，在 375px 屏上渲染为 75px。

| 优点 | 代价 |
| --- | --- |
| 设计与代码 1:1 心算，等比缩放"看起来"完美 | 根字号被 JS 接管 → 用户字号设置失效（无障碍） |
| 纯 CSS 之外只需一段 JS，落地简单 | JS 执行前根字号是默认值 → 首屏字号错误、布局跳动（FOUC/CLS） |
| 老浏览器（不支持 vw 的）也能等比缩放 | 平板/桌面被线性放大，字号巨大，需要额外 `max-width` 截断 |
| 一套设计稿适配所有宽度 | SSR/预渲染拿不到宽度，服务端无法生成正确字号 |
| — | 与第三方组件/组件库的 rem 假设冲突；iframe/WebView 里宽度不同会错乱 |

**边界/代价**：最致命的是**它把"响应式"简化成了"等比缩放"**——375px 的布局按比例放大到 768px，只是"更大的手机界面"，并没有利用平板的空间（该两栏还是单栏）。而且 `font-size` 被 JS 写死为 `width/10` 后，用户在系统里调大字号完全无效。

**实践/追问**：追问"为什么现在不推荐 flexible"：① 它劫持根字号，牺牲可访问性；② 依赖 JS，首屏抖动；③ 等比缩放不是响应式；④ `vw` + `clamp` + 容器查询已能纯 CSS 做到同样甚至更好的效果。只有在维护老项目、且设计稿严格 750 定宽时才保留。

### 5.2 vw 方案：postcss-px-to-viewport

**结论**：vw 方案在构建期把 `px` 按设计稿宽度换算成 `vw`（750 设计稿：`1px = 100/750 vw ≈ 0.1333vw`），纯 CSS 实现等比缩放，没有 JS、没有 FOUC。它比 rem+flexible 干净，但**仍然继承了"等比缩放"的原罪**：字号不随用户设置、桌面端需要截断、1px 会变成小数 vw 而出现缝隙。

**机制**：

```js
// postcss.config.js
module.exports = {
  plugins: {
    'postcss-px-to-viewport': {
      viewportWidth: 750,        // 设计稿宽度
      unitPrecision: 5,
      viewportUnit: 'vw',
      selectorBlackList: ['.ignore-'],
      minPixelValue: 1,
      mediaQuery: false,          // 媒体查询里的 px 是否也转换（通常 false）
    },
  },
};
```

```css
/* 源码 */ .btn { width: 150px; height: 44px; font-size: 28px; }
/* 产物 */ .btn { width: 20vw; height: 5.86667vw; font-size: 3.73333vw; }
```

| 优点 | 代价 |
| --- | --- |
| 纯 CSS，无 JS 依赖、无首屏抖动 | 字号完全由视口宽度决定，用户字号设置无效（WCAG 风险） |
| 等比缩放的数学关系直观 | 桌面端被无限放大，必须额外 `@media` 截断或 `max-width` |
| 构建期完成，运行时零成本 | `1px` 变成 `0.1333vw`，在部分 DPR 下小于 1 设备像素 → 边框消失或发虚 |
| 与设计稿一一对应 | 第三方组件、内联样式、`style` 属性不经过 PostCSS，混排会比例不一 |
| — | `vw` 含滚动条宽度（桌面）→ 可能横向溢出；横屏/分屏时比例失真 |

**边界/代价**：`mediaQuery: false` 是常见配置——媒体查询里的断点仍用 px/em，避免"断点也随设计稿缩放"；但这也意味着布局在断点处是"跳变"、断点之间是"等比"，两种缩放逻辑混用，容易出现"断点前一刻字号巨大、断点后突然变小"。另外 `minPixelValue: 1` 会让 1px 边框不转换，恰好绕开一部分细线问题，但 2px 以上仍会转成小数 vw。

**实践/追问**：追问"vw 方案和 rem 方案哪个好"：都不该作为 2020 年后的默认方案。它们是"定宽设计稿时代的等比缩放工具"，适用于营销页、H5 活动页这类"就是一张图"的场景；产品级应用应使用 5.3 的内容驱动方案。若必须二选一，vw 优于 rem+flexible（无 JS、无 FOUC），但都要补 `max-width` 与字号可放大的兜底。

### 5.3 现代推荐：内容驱动 + 少量断点

**结论**：当前（2026）的默认组合是：**流式布局打底（`clamp`/`min`/`max` + 百分比/grid 自适应）→ 组件用容器查询 → 页面骨架用少量媒体查询 → 全部用逻辑属性 → 字号上下限用 rem 保留用户偏好**。"移动端适配"不再是单独一套技术，而是同一套响应式系统在窄屏下的自然结果。

**机制**：

```css
:root {
  --gutter: clamp(1rem, 4vw, 2.5rem);
  --measure: 68ch;
  --step-1: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
  --step-2: clamp(1.25rem, 1.1rem + 0.75vw, 1.75rem);
}

.page {
  max-inline-size: 80rem;
  margin-inline: auto;
  padding-inline: var(--gutter);
}

/* 自适应网格：列宽不够就自动换行，不需要断点 */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(18rem, 100%), 1fr));
  gap: clamp(1rem, 2vw, 2rem);
}

/* 组件：容器查询 */
.card-wrap { container-type: inline-size; }
@container (min-width: 30rem) {
  .card { display: grid; grid-template-columns: 10rem 1fr; gap: 1rem; }
}

/* 页面骨架：只在"结构性变化"处用媒体查询 */
@media (min-width: 64em) {
  .page { display: grid; grid-template-columns: 16rem minmax(0, 1fr); }
}
```

| 需求 | 推荐手段 | 不推荐 |
| --- | --- | --- |
| 页面留白随屏宽变化 | `clamp()` + `--gutter` | 多个断点手写 padding |
| 卡片网格列数 | `repeat(auto-fit, minmax(min(18rem,100%), 1fr))` | 为每个列数写断点 |
| 组件横竖排切换 | `@container` | `@media`（组件换位置就错） |
| 导航折叠 | `@media` | 容器查询（导航宽度由页面决定） |
| 字号缩放 | `clamp(rem, rem+vw, rem)` | 纯 `vw`、纯 `px` |
| 全屏高度 | `svh` + `dvh` 增强 | `100vh`、JS 设高度 |
| 细线 | `0.5px` + `min-resolution` | 全局 `scale` 或 1px 假装 |

**边界/代价**：流式布局的"连续插值"会让设计师难以给出"某个宽度下的精确稿"；`auto-fit + minmax` 在容器极窄时可能只剩一列（需要 `min(18rem, 100%)` 防止溢出）；`clamp` 参数写错会出现"字号在小屏比大屏还大"的倒挂（下限 > 上限时 `clamp` 返回下限，需自查）。此外，流式字号必须保证在 200% 缩放下仍可读（WCAG 1.4.4）。

**实践/追问**：追问"这套方案还需要媒体查询吗"：需要，但只用于**结构变化**（侧栏从无到有、导航从抽屉到横排、打印样式）和**偏好适配**（深色、减少动效）；数值型的变化尽量交给 `clamp`/`min`/`max` 与容器查询，减少"断点爆炸"。

### 5.4 大屏、折叠屏与桌面的统一策略

**结论**：统一策略是"**内容最大宽度 + 流式留白 + 容器查询分栏 + 少量大屏断点**"：桌面不拉伸正文行长，而是增加外层留白或增加信息密度（多栏、侧栏）；折叠屏/分屏按"当前窗口宽度"处理，不按设备型号。

**机制**：

| 场景 | 策略 | 关键 CSS |
| --- | --- | --- |
| 超宽桌面（≥ 1600px） | 限制内容宽度，留白吸收多余空间 | `max-inline-size: 80rem; margin-inline: auto` |
| 大屏多栏 | 内容区用 grid 增加列，而不是放大字号 | `grid-template-columns: repeat(auto-fit, minmax(20rem, 1fr))` |
| 折叠屏展开 | 视为"窗口变宽"，用容器查询重排 | `@container (min-width: 40rem)` |
| 折叠屏姿态/分段 | 设备姿态、视口分段属于实验/渐进特性 | `@media (horizontal-viewport-segments: 2)` 等仅作增强，需回退 |
| 桌面窗口自由缩放 | 断点按容器/内容，不按"设备" | 页面容器 `container-type: inline-size` |
| 打印 | 单独 `@media print`，去掉交互元素与背景 | `@media print { .nav, .fab { display: none } }` |

**边界/代价**：折叠屏的 `device-posture`、`horizontal-viewport-segments` 等特性在 2026 年仍主要是 Chromium 侧的实现（部分需实验开关），不能作为唯一布局依据；`env(viewport-segment-*)` 同理。正确做法是"宽度驱动为主、姿态特性为增强"，并在不支持时回退到普通响应式布局。

**实践/追问**：追问"折叠屏需要单独适配吗"：多数情况不需要——展开后就是"更宽的窗口"，容器查询与流式布局自然生效；只有在"铰链正好落在内容中间、需要避开"时才用视口分段特性，且必须提供无该特性时的可用布局。

### 5.5 响应式图片与按需加载（一句话）

**结论**：图片用 `srcset`/`sizes`/`<picture>` 交给浏览器按布局宽度与 DPR 选源，`loading="lazy"` + `decoding="async"` 控制加载时机，`fetchpriority="high"` 留给首屏 LCP 图；CSS 只负责布局尺寸，`sizes` 必须与 CSS 实际宽度一致，否则白下载。

**边界/代价**：`loading="lazy"` 用在首屏大图上会推迟 LCP；`<picture>` 的 `media` 只看视口，容器查询无法参与选图；`content-visibility: auto` 能跳过屏外渲染，但要给 `contain-intrinsic-size` 占位以免滚动条跳动。

---

## 6. 逻辑属性：书写模式无关的布局

### 6.1 映射：从物理方向到 inline/block

**结论**：逻辑属性用"**内联轴/块轴 + 起止**"代替"上下左右"：`inline` 是文字书写方向（横排时水平、竖排时垂直），`block` 是行堆叠方向。`margin-inline-start` 在 LTR 横排里等于 `margin-left`，在 RTL 里等于 `margin-right`，在 `writing-mode: vertical-rl` 里等于 `margin-top`。

**机制**：常用映射表：

| 物理属性 | 逻辑属性 | 说明 |
| --- | --- | --- |
| `width` / `height` | `inline-size` / `block-size` | 竖排时 `inline-size` 是高度 |
| `min-width` / `max-height` | `min-inline-size` / `max-block-size` | 同上 |
| `margin-left/right` | `margin-inline-start/end` | 简写 `margin-inline: start end` |
| `margin-top/bottom` | `margin-block-start/end` | 简写 `margin-block` |
| `padding-*` | `padding-inline-*` / `padding-block-*` | 简写同理 |
| `top/right/bottom/left` | `inset-block-start` / `inset-inline-end` / … | 简写 `inset-inline`、`inset-block`、`inset` |
| `border-left` | `border-inline-start` | 可带宽度/样式/颜色 |
| `border-top-left-radius` | `border-start-start-radius` | 两个"start"分别是块轴/内联轴起点 |
| `text-align: left/right` | `text-align: start/end` | RTL 下自动镜像 |
| `float: left` | `float: inline-start` | — |
| `overflow-x` | `overflow-inline` | — |
| `resize: horizontal` | `resize: inline` | — |

```css
.card {
  padding-inline: 1rem;
  padding-block: 0.75rem;
  border-inline-start: 3px solid var(--accent);
  margin-inline-start: auto;          /* 在 LTR 里是右推，RTL 里是左推 */
  text-align: start;
}
```

**边界/代价**：逻辑属性不是"新属性"，而是**映射到同一批物理长属性**的语法糖——`margin-inline-start` 最终仍然落到 `margin-left` 或 `margin-right` 上（取决于书写模式）。这意味着它与物理属性**共享同一个属性槽位**，混用时谁生效取决于声明顺序与特异性，而不是"逻辑优先"。

**实践/追问**：追问"`margin-inline: auto` 为什么能水平居中"：它等价于左右 `margin: auto`（LTR 下），块级元素在有确定宽度时自动分配剩余空间；在 RTL 里仍然是左右 auto，所以行为不变——这正是逻辑属性的价值：意图（内联轴两端）不随方向改变。

### 6.2 dir 与书写模式

**结论**：`dir="rtl"` 翻转**内联轴方向**（文字从右往左、`start` 在右），不改变块轴；`writing-mode: vertical-rl` 则把**整根轴旋转**——内联轴变成垂直（从上到下），块轴变成水平（从右到左），于是 `inline-size` 对应高度、`block-size` 对应宽度。

**机制**：

```html
<html lang="ar" dir="rtl">
  <body>
    <p>مرحبا</p>
  </body>
</html>
```

```css
/* 竖排中文/日文 */
.vertical { writing-mode: vertical-rl; }
.vertical .title {
  inline-size: 6rem;      /* 这里其实是"视觉高度" */
  block-size: 20rem;      /* 这里其实是"视觉宽度" */
  margin-block-start: 1rem;  /* 视觉上是从右往左的间距 */
}
```

| 书写模式 | 内联轴 | 块轴 | `inline-size` 对应 |
| --- | --- | --- | --- |
| `horizontal-tb` + LTR | 左 → 右 | 上 → 下 | 宽度 |
| `horizontal-tb` + RTL | 右 → 左 | 上 → 下 | 宽度 |
| `vertical-rl` | 上 → 下 | 右 → 左 | **高度** |
| `vertical-lr` | 上 → 下 | 左 → 右 | **高度** |

**边界/代价**：`dir` 有继承与 `dir="auto"`（按首强字符判断）两种用法，混用会导致局部文本方向与布局方向不一致；`writing-mode` 下不少属性语义翻转（`width` 与 `height` 互换、`margin-top` 变成"行间"间距），团队若只用物理属性，竖排/多语言版本几乎必然重写样式。浏览器兼容方面，逻辑属性在 2021 年前后进入全绿，但个别简写（如 `border-start-start-radius`、`background-position` 的逻辑关键字）在旧版 Safari 上有差异，需查 MDN 兼容表。

**实践/追问**：追问"`text-align: start` 和 `text-align: left` 在 RTL 下区别"：`start` 跟随书写方向（RTL 下靠右），`left` 永远是左——组件库用 `start/end` 才能一份代码支持阿拉伯语/希伯来语。

### 6.3 组件库为什么该用逻辑属性，混用有什么风险

**结论**：组件库用逻辑属性的三个理由：**一份样式支持 LTR/RTL**（不用维护 `[dir=rtl]` 覆盖表）、**天然支持竖排**（排版类组件）、**语义更准确**（"起始边"而不是"左边"）。风险则集中在"逻辑与物理混写"：两者落到同一物理属性，级联顺序决定胜负，且简写会一次性覆盖多个方向。

**机制**：

```css
/* ❌ 混用：margin 简写已经写了 margin-left，后面的逻辑属性与之竞争 */
.item {
  margin: 0 0 0 8px;             /* 展开为 margin-left: 8px */
  margin-inline-start: 12px;     /* LTR 下也是 margin-left → 后者胜（同为一条规则，按顺序） */
}

/* ❌ 跨规则混用：特异性更高的物理属性会压过逻辑属性 */
.panel .item { margin-left: 20px; }
.item { margin-inline-start: 12px; }   /* 被上一条压过 */
```

| 风险 | 表现 | 规避 |
| --- | --- | --- |
| 简写覆盖 | `margin: 0 0 0 8px` 与 `margin-inline-start` 互相覆盖 | 统一用逻辑简写 `margin-inline`/`margin-block`，别混 |
| 逻辑与物理竞争 | `left: 0` 与 `inset-inline-start: 10px` 在 LTR 下都映射 `left`，后者未必赢 | 绝对定位统一用 `inset-*` 系列 |
| RTL 下方向错 | 图标/箭头用 `margin-left`，RTL 时不镜像 | 用 `margin-inline-start`，图标本身用 `transform: scaleX(-1)` 或镜像资源 |
| 竖排错乱 | `width/height` 在 `vertical-rl` 下语义不变，布局错位 | 布局尺寸统一 `inline-size/block-size` |
| 第三方库冲突 | 组件库用逻辑属性、业务用物理属性覆盖 | 覆盖时也用逻辑属性，或在容器上统一 `direction` |

**边界/代价**：逻辑属性不是银弹——`transform: translateX()`、`box-shadow` 偏移、`background-position` 的部分关键字仍是物理方向；渐变角度、阴影方向在 RTL 下不会自动镜像，需要显式处理。另外"全量逻辑化"会让只熟悉 `margin-left` 的同事阅读成本上升，团队需要约定（例如"布局与间距用逻辑属性，装饰性位移允许物理属性"）。

**实践/追问**：追问"组件库支持 RTL 最少要改哪里"：间距（`margin/padding`）、边框（`border-inline-start`）、定位（`inset-inline-*`）、文本对齐（`start/end`）、图标方向五类；`direction: rtl` 由外层容器设置，组件内部不写死 `left/right` 即可。浮层定位（tooltip/popover）需要 JS 侧根据 `getComputedStyle(el).direction` 计算，这是逻辑属性覆盖不到的部分。

---

## 7. 边界与排查清单

### 7.0 症状速查

| 症状 | 根因 | 处置 |
| --- | --- | --- |
| 页面莫名横向滚动 | `100vw` 含滚动条宽度；或子元素 `width: 100%` + padding 溢出 | 改 `inline-size: 100%`；`box-sizing: border-box`；`overflow-x: clip` 仅作兜底 |
| iOS 点输入框页面放大 | 表单控件 `font-size < 16px` | 控件字号 ≥ 16px（见 7.2） |
| 底部按钮被键盘遮住 | `position: fixed` 相对布局视口 | 用 `dvh`/`visualViewport` 驱动的 flex 布局 |
| 1px 线发虚/粗细不一 | 亚像素位置、DPR 小数、`scale` 后非整数 | 见 4.4，优先 `0.5px` + 设备像素对齐 |
| 首屏布局闪一下再变 | JS 读 `innerWidth`/`matchMedia` 后切换 | 布局差异交给 CSS；JS 只做增强 |
| 容器查询不生效 | 祖先没 `container-type`；容器是 `size` 且高度为 0；查询的是容器自身 | 查祖先链、改 `inline-size`、给容器外包一层 |
| 200% 缩放后内容被裁 | 固定宽度/绝对定位布局 | 流式宽度、`min()` 兜底、避免 `overflow: hidden` 裁内容 |
| 深色模式部分区域不变 | 颜色写死在组件里 | 用自定义属性 + `prefers-color-scheme` 覆盖变量 |

### 7.1 移动端 100vw 横向滚动

**结论**：`width: 100vw` 在桌面端比可用宽度多出滚动条的宽度，是最常见的横向滚动来源；移动端则常因"`width: 100%` + `padding` + `content-box`"溢出。

**机制**：桌面窗口 1280px、经典滚动条 15px 时：初始包含块宽 1280px，内容区 1265px，`100vw = 1280px` → 溢出 15px。移动端：`width: 100%` 的块在 `content-box` 下再加 `padding: 0 16px`，实际占 100% + 32px。

**边界/代价**：`overflow-x: hidden` 只是把溢出藏起来，滚动位置、`position: sticky`、焦点滚动仍可能异常；`scrollbar-gutter: stable` 能让滚动条始终占位、避免"有没有滚动条"导致的布局跳动，但它不改变 `100vw` 的口径——根治办法仍然是不用 `100vw` 做全宽。

**实践/追问**：

```css
*, *::before, *::after { box-sizing: border-box; }
html { scrollbar-gutter: stable; }      /* 避免有无滚动条时布局跳动 */
.full { inline-size: 100%; }            /* 首选：不要用 100vw */
.bleed { inline-size: 100vw; margin-inline: calc(50% - 50vw); }  /* 出血布局要接受 15px 溢出风险 */
```

追问"为什么 `calc(50% - 50vw)` 能做通栏出血"：`50%` 相对父容器、`50vw` 相对视口，差值正好把元素推到视口边缘；但它同样受滚动条影响，桌面上会多出 7.5px 左右。

### 7.2 iOS 输入框聚焦缩放

**结论**：iOS Safari 在输入框获得焦点时，如果该控件的 `font-size` 小于 16px，会自动放大整个页面且**不会自动缩回**；这是"点一下输入框页面就变大、还要手动捏回来"的根因。禁用缩放不是解法（iOS 10+ 忽略 `user-scalable=no`）。

**机制**：触发条件是**表单控件的计算字号**（`input/select/textarea`），不是父级字号，也不是视觉大小——用 `transform: scale()` 把 16px 的控件缩到视觉 14px 不会触发，反过来把 14px 放大到视觉 18px 仍然会触发。

**边界/代价**：把字号提到 16px 会改变设计节奏；用 `maximum-scale=1` 在老 Android 上能"解决"但违反无障碍；`transform: scale(0.875)` 缩小视觉尺寸会让点击热区与字体渲染都变差。

**实践/追问**：

```css
input, select, textarea, button {
  font-size: max(16px, 1rem);   /* 保证聚焦不放大，同时尊重用户放大 */
}
```

追问"为什么是 16px"：WebKit 的启发式阈值，低于它认为"文字太小、需要放大以便输入"；这是实现细节而非规范，但所有 iOS 版本一致，工程上当作硬约束。

### 7.3 position: fixed 与软键盘

**结论**：`fixed` 相对**布局视口**定位，软键盘只缩小**可视视口**，因此底部固定元素会被键盘覆盖；iOS 在键盘弹出时还可能滚动布局视口，导致 fixed 元素"漂移"。正确做法是让"贴底区域"参与正常布局（flex + `dvh`/`visualViewport`），而不是 fixed 贴底。

**机制**：

```css
/* ❌ 键盘弹出后被遮住 */
.composer { position: fixed; inset-block-end: 0; }

/* ✅ 贴底输入区放在 flex 列布局末端，高度由可视视口驱动 */
.app {
  display: flex;
  flex-direction: column;
  block-size: 100dvh;          /* 或 min(100dvh, var(--vvh)) */
}
.messages { flex: 1; overflow: auto; }
.composer { flex: none; }
```

**边界/代价**：`100dvh` 不含键盘高度，所以聊天/表单页仍要结合 `visualViewport.height`（4.6 的 `--vvh`）；`position: sticky` 在键盘弹出时行为也不一致，不要指望它"自动躲键盘"。

**实践/追问**：追问"Android 和 iOS 的键盘行为一样吗"：不一样——Chromium 默认 `resizes-visual`（只缩可视视口），可用 `interactive-widget=resizes-content` 让布局视口也缩；iOS 只缩可视视口。所以跨端方案必须以 `visualViewport` 为准，不能依赖单一 meta 键。

### 7.4 1px 在缩放下的模糊

**结论**：细线模糊有两个独立来源——**亚像素位置**（元素边界落在设备像素中间，线被分摊到两个像素上、看起来更淡更粗）与**缩放后的非整数设备像素**（`transform: scaleY(0.5)` 在 DPR 1.5/2.75 上产生的线宽不是整数设备像素）。前者靠对齐设备像素解决，后者靠"直接写 `0.5px` 让浏览器吸附"或按 DPR 计算缩放比例解决。

**机制**：`scaleY(0.5)` 的 1px 线在 DPR 2 上占 1 设备像素（清晰）；在 DPR 3 上是 1.5 设备像素（吸附/抗锯齿，偏淡）；在 DPR 1 上是 0.5 设备像素（几乎不可见）。而 `border: 0.5px` 由浏览器按 border snapping 取整，DPR 2 上稳定为 1 设备像素。

**边界/代价**：`will-change: transform`、`translateZ(0)` 只改变合成层，**不解决**像素对齐；`image-rendering: pixelated` 会让文字变丑，不能用于细线。

**实践/追问**：排查顺序——① 用 DevTools 看元素边界是否为整数 CSS 像素、DPR 是多少；② 若是 `scale` 方案，改回 `0.5px` 或按 DPR 动态算缩放；③ 若是 1px 实线发虚，检查是否父级有 `transform`/`opacity` 造成的新合成层与半像素偏移。追问"为什么 1px 线在两个元素拼接处会变粗"：两条相邻边框各占 1px，视觉上 2px；用 `border-block-start` 单边 + 负 margin 或 `outline` 才能得到 1px 分隔线。

### 7.5 媒体查询断点在 SSR/水合中的闪烁

**结论**：服务端不知道视口宽度，任何"在 render 里读 `window.innerWidth`/`matchMedia` 决定输出结构"的代码都会造成**水合不一致**或**首屏闪变**（先渲染桌面结构，水合后切成移动结构）。正确做法：布局差异用 CSS（媒体/容器查询）表达；确需 JS 时用 `useSyncExternalStore` 并给出稳定的服务端快照。

**机制**：

```jsx
// ❌ SSR 下服务端无 window，客户端首帧与 HTML 不一致 → 闪烁或 hydration 警告
const isMobile = window.innerWidth < 768;

// ✅ 订阅式：服务端快照固定，水合后再校正
const query = '(max-width: 767px)';
const subscribe = (cb) => {
  const mql = window.matchMedia(query);
  mql.addEventListener('change', cb);
  return () => mql.removeEventListener('change', cb);
};
const useIsMobile = () => useSyncExternalStore(
  subscribe,
  () => window.matchMedia(query).matches,
  () => false,          // 服务端快照：与 SSR 输出一致
);
```

| 做法 | 结果 |
| --- | --- |
| CSS 媒体查询控制显隐/布局 | 服务端输出一份 DOM，CSS 接管，无 mismatch |
| 两套 DOM + JS 选择 | 首屏闪变、水合警告、SEO 内容可能缺失 |
| `matchMedia` + `useSyncExternalStore` + 服务端快照 | 可接受的一次性校正（首帧按服务端快照） |
| `window.innerWidth` 直接读 | 必然 mismatch（服务端报错或客户端首帧不同） |

**边界/代价**：`useSyncExternalStore` 的服务端快照必须与 SSR 渲染分支一致，否则仍会 mismatch；`useEffect` 里设置状态会导致"先渲染错的结构再切换"，在慢设备上肉眼可见。SSR 场景更稳的是"CSS 负责布局、JS 只负责行为"。

**实践/追问**：追问"为什么媒体查询不会导致水合问题"：媒体查询完全在 CSS 层求值，DOM 结构在服务端与客户端一致，只是样式不同——水合比较的是 DOM 与 props，不是最终像素。这也是"能用 CSS 就别用 JS 判断断点"的根本原因。

### 7.6 容器查询不生效

**结论**：容器查询"没反应"的四个高频原因：祖先没有 `container-type`；用了 `size` 但容器高度塌陷为 0；查询写在容器自身而非后代；命名容器被更近的同名容器遮蔽。

**机制与排查**：按顺序检查——

1. **祖先链**：DevTools 选中目标元素，向上找最近的有 `container-type` 的祖先；没有就加，或用 `container: name / inline-size`。
2. **类型匹配**：查 `width` 用 `inline-size` 即可；查 `height` 必须有 `size` 容器且高度确定。
3. **查询对象**：`@container` 只作用于容器后代，不能写"容器自己的样式根据自己宽度变"。
4. **名字遮蔽**：内层同名的 `container-name` 会截获查询；改成唯一名字或调整层级。
5. **单位回退**：`cqh` 在 `inline-size` 容器上按 `svh` 计算，看起来"比例不对"。

```css
/* 调试用：临时给容器描边，确认查询落点 */
.card-wrap { container-type: inline-size; outline: 1px dashed hotpink; }
```

**边界/代价**：`container-type` 引入布局包含（3.1），加上去之后 `position: fixed` 的后代、`z-index` 层级、`overflow` 行为都可能变化——"加了容器查询，弹层位置错了"往往就是这个副作用。

**实践/追问**：追问"容器查询能用在 `@media` 里面吗"：可以嵌套（`@media` 内写 `@container`，反之亦然），但两者求值顺序上 `@media` 先筛掉整块，`@container` 再按容器求值；不要把容器查询写成 `@media` 的替代，它们参照物不同。

### 7.7 缩放 200%/400% 与重排

**结论**：WCAG 1.4.4 要求文本可放大到 200% 不丢内容，1.4.10（Reflow）要求 320 CSS px 宽度下不出现横向滚动（等价于 1280px 视口放大 400%）。这两条是响应式设计的"验收底线"，也是最容易被固定宽度、绝对定位、`overflow: hidden` 击穿的地方。

**机制**：缩放 400% 时 CSS 视口宽度变成 320px，任何 `min-width: 360px`、`width: 375px`、两栏固定布局都会溢出；`font-size` 用 px 固定时，用户字号设置无效，只能靠浏览器缩放，而缩放又可能触发上述溢出。

**边界/代价**：`text-size-adjust`、`-webkit-text-size-adjust: 100%` 会阻止移动端"横屏自动放大文字"，但对用户手动缩放无影响；不要用 `maximum-scale` 绕过验收。

**实践/追问**：自测清单——① 浏览器缩放到 200%，检查文字是否被裁、按钮是否可点；② 视口设为 320px，检查是否横向滚动；③ 系统字号调到最大，检查 rem 布局是否仍合理；④ 打开减少动效、深色模式，检查对应分支。追问"为什么 320px 是标准"：1280px 视口放大 400% 后正好 320px，这是 WCAG 1.4.10 的推导来源。

---

## 8. 高频追问集

**Q1：`em` 和 `rem` 的区别？`em` 什么时候相对父级？**
期望答案：`rem` 永远相对根元素字号，不复合；`em` 的参照取决于属性——用在 `font-size` 上相对父元素计算字号（因此嵌套会复合，1.1em 三层 ≈ 1.331 倍），用在其他属性（padding、margin、border-radius、letter-spacing）上相对元素自身计算字号。所以 `padding: 1em` 配 `font-size: 1.5em` 时，padding 跟随放大后的字号。工程口径：组件内部随文字缩放的尺寸用 em，跨组件节奏用 rem，font-size 优先 rem/clamp。

**Q2：`100vh` 在移动端有什么问题？dvh/svh/lvh 怎么选？**
期望答案：`vh` 等价于 `lvh`（地址栏收起时的最大高度），地址栏展开时底部内容被遮挡或出现多余滚动；软键盘弹出时 `vh` 完全不变（键盘只缩可视视口）。`svh` 是最小可视高度，保证内容永不被遮挡，适合全屏首屏；`lvh` 适合背景/装饰；`dvh` 跟随地址栏实时变化，适合必须精确贴合当前可视区的浮层，但滚动中会重排、可能抖动。实践：`min-block-size: 100svh` 打底，需要时用 `100dvh` 覆盖，软键盘场景用 `visualViewport`。

**Q3：媒体查询断点为什么建议用 em 而不是 px？**
期望答案：媒体查询里的 em 相对**初始字号**（浏览器默认字号），不受 `html { font-size }` 影响。用 em 写断点，用户把默认字号调大时断点按比例前移，布局更早进入"宽松/单列"形态，符合"字大了空间就不够"的直觉，也满足 WCAG 文本放大要求；px 断点对字号偏好无感。代价是验收时像素值不直观（48em 在默认设置下才是 768px）。注意浏览器缩放与字号设置是两件事：缩放会改 CSS 视口宽度，px 断点也会触发。

**Q4：容器查询和媒体查询怎么选？`container-type: size` 有什么坑？**
期望答案：页面骨架（导航、分栏、打印）用媒体查询；可复用组件（卡片、面板、列表项）用容器查询——因为组件换个容器宽度就变，媒体查询按视口判断必然错。`size` 的坑：它在两个轴建立尺寸包含，块轴尺寸不再由内容决定，`height: auto` 会塌陷为 0，必须由外部给定高度（`block-size: 100svh`、grid 固定轨道）；且容器查询只作用于后代，不能选中容器自身。绝大多数场景用 `inline-size` 即可。

**Q5：移动端 1px 边框有哪几种实现？`0.5px` 为什么有时不生效？**
期望答案：① 直接 `border: 0.5px`——CSS Values 4 规定 border 宽度按设备像素吸附，DPR 2 时 0.5px 正好 1 设备像素，DPR 1 时吸附为 1px（或消失），DPR 1.5/2.75 等小数 DPR 下不稳定；② 伪元素 1px + `scaleY(0.5)`——任意 DPR 可得视觉细线，但要求像素对齐，否则发虚；③ `linear-gradient` 半透明模拟；④ `box-shadow: 0 0 0 0.5px`——阴影不做吸附，半像素以半透明呈现，看起来更淡；⑤ `border-image`/SVG。所谓"不生效"多半是 DPR 为 1 或缩放导致吸附，而不是浏览器不支持该值。

**Q6：rem + flexible 为什么退潮？vw 方案有什么代价？**
期望答案：flexible 用 JS 把根字号设为 `clientWidth/10`，本质是"定宽设计稿等比缩放"：它劫持根字号导致用户字号设置失效、JS 执行前首屏字号错误（FOUC/CLS）、平板/桌面被线性放大、SSR 拿不到宽度。vw 方案（postcss-px-to-viewport）没有 JS 依赖和 FOUC，但同样让字号完全由视口决定（无障碍风险）、桌面端需截断、1px 转成小数 vw 会发虚、第三方样式不参与转换。两者都只适合"一张图"式 H5/营销页，产品应用应用 clamp + 容器查询 + 少量断点。

**Q7：断点能不能写成 CSS 变量？`@custom-media` 现在能用吗？**
期望答案：不能。`@media (min-width: var(--bp))` 非法——自定义属性逐元素、在计算值阶段解析，而媒体查询在选择元素之前就要确定，两者阶段与作用域不重叠，否则会形成"要先匹配才能知道能否匹配"的循环。规范答案是 `@custom-media`，但截至 2026-11 仍非 Baseline（Chrome/Safari 无支持，Firefox 仅实验性启用），生产上用 Sass 变量或 PostCSS `postcss-custom-media` 在构建期展开。注意 `@custom-media` 是全局、按声明处求值的，不是"媒体查询版 CSS 变量"。

**Q8：逻辑属性和物理属性混用会发生什么？竖排下 `inline-size` 是什么？**
期望答案：逻辑属性映射到同一批物理长属性（`margin-inline-start` 最终落到 `margin-left` 或 `margin-right`），混用时谁生效由声明顺序与特异性决定，而不是"逻辑优先"；`margin: 0 0 0 8px` 这类简写会一次性写入物理方向，与逻辑属性互相覆盖。`writing-mode: vertical-rl` 下内联轴是垂直方向，`inline-size` 对应**高度**，`block-size` 对应宽度，`margin-block-start` 是视觉上的横向间距。组件库应统一用逻辑属性以支持 RTL 与竖排，装饰性位移（阴影、渐变角度）仍需单独处理。

**Q9：iOS 输入框聚焦页面放大怎么解决？为什么不能加 `user-scalable=no`？**
期望答案：WebKit 在表单控件计算字号 < 16px 时聚焦会自动放大页面且不缩回；解法是把 `input/select/textarea/button` 的 `font-size` 提到 ≥ 16px（用 `max(16px, 1rem)` 同时保留用户放大能力）。`user-scalable=no` / `maximum-scale=1` 违反 WCAG 1.4.4，且 iOS 10 起 Safari 直接忽略该指令，根本达不到目的；`transform: scale()` 只改视觉尺寸，计算字号仍 < 16px 时照样触发（反过来可以让 16px 控件"看起来更小"，但点击热区与字体渲染会退化）。

**Q10：`clamp()` 流体排版怎么写？为什么不要用纯 `vw` 字号？**
期望答案：`font-size: clamp(1rem, 0.9167rem + 0.4167vw, 1.25rem)` 精确对应"320px→16px、1280px→20px"：斜率 = 目标差值/宽度差 = 4/960，换成 vw 是 0.4167vw，截距 = 16 − 0.0041667×320 ≈ 14.667px = 0.9167rem。上下限必须用 rem，否则用户字号设置无效；纯 `vw` 字号在用户放大字号时完全不变，无法达到 200% 缩放要求。组件内可用 `cqi` 替代 `vw`，让排版跟随容器而非屏幕。

---

## 9. 参考资料

规范条款：

- CSS Values and Units Module Level 4：<https://drafts.csswg.org/css-values-4/> — §5.1.1 字体相对长度（em/ex/ch/cap/ic/lh/rlh）、§5.1.2 视口百分比长度（vw/vh/vmin/vmax 与 sv/lv/dv 变体）、§5.2 数学函数（`calc()` 的类型与空格规则）、border-width 的设备像素吸附（border snapping）
- Media Queries Level 4：<https://drafts.csswg.org/mediaqueries-4/> — range 语法（`width <= 768px`）、`hover`/`pointer`/`resolution` 等特性、媒体查询中相对单位的初始值基准
- Media Queries Level 5：<https://drafts.csswg.org/mediaqueries-5/> — `prefers-color-scheme`、`prefers-reduced-motion`、`prefers-contrast`、`@custom-media`
- CSS Containment Module Level 3：<https://drafts.csswg.org/css-contain-3/> — `container-type`/`container-name`/`@container`、容器查询单位、无合格容器时回退小视口单位
- CSS Logical Properties and Values Level 1：<https://drafts.csswg.org/css-logical-1/> — inline/block 轴映射、`inset-*`、`border-*-start`、`text-align: start/end`

MDN（兼容性与语义均以此为准）：

- `<length>`（全部单位定义与回退）：<https://developer.mozilla.org/en-US/docs/Web/CSS/length>
- CSS 容器查询（`container-type`、`container-name`、`@container`、cq 单位）：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries>
- `@container` 参考页（Baseline 2023 徽标、"2023 年 2 月起广泛可用"）：<https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@container>
- 使用容器尺寸与样式查询（样式查询仅支持自定义属性）：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_size_and_style_queries>
- `@custom-media`（Limited availability / 实验性，Chrome、Safari 无支持）：<https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@custom-media>
- `<meta name="viewport">`：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport>
- `env()`（安全区变量）：<https://developer.mozilla.org/en-US/docs/Web/CSS/env>
- 逻辑属性与值：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values>
- 使用媒体查询：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries>

caniuse（支持版本与覆盖率）：

- Small, Large, and Dynamic viewport units（Chrome 108 / Safari 15.4 / Firefox 101）：<https://caniuse.com/viewport-unit-variants>
- CSS Container Queries (Size)（Chrome 106 / Safari 16 / Firefox 110，覆盖率约 96%）：<https://caniuse.com/css-container-queries>
- CSS Container Query Units（Chrome 105 / Safari 16 / Firefox 110）：<https://caniuse.com/css-container-query-units>
- CSS Container Style Queries（Chrome 111 部分 / Safari 18 部分 / Firefox 151 完整）：<https://caniuse.com/css-container-queries-style>
- Media Queries: Range Syntax（Chrome 104 / Safari 16.4 / Firefox 63）：<https://caniuse.com/css-media-range-syntax>

实践与实测：

- Patrick Brosset，*Invasion of the border snappers*（2024-06-21，border 宽度按设备像素吸附的实测与规范讨论）：<https://patrickbrosset.com/articles/2024-06-21-invasion-of-the-border-snappers/>
- web.dev，*devicePixelContentBox*（DPR、设备像素对齐与 ResizeObserver）：<https://web.dev/articles/device-pixel-content-box>
- web.dev，*Responsive web design basics*（viewport meta、断点与移动优先）：<https://web.dev/articles/responsive-web-design-basics>

兄弟专题：[Flexbox 布局详解](flexbox-layout.md)、[Grid 布局与 Subgrid](grid-layout-and-subgrid.md)、[颜色、字体与视觉效果](colors-typography-and-visuals.md)、[渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)、[经典布局与居中方案全解](classic-layouts-and-centering.md)

---

## 附：一页速记

**像素与设备**

1. `px` 是 96 DPI 参考像素，`1 CSS px = DPR 个设备像素`；布局用 1/64 px 精度，绘制按设备像素取整。
2. `border-width` 按设备像素吸附（border snapping，CSS Values 4）；`box-shadow` 不吸附，半像素以半透明呈现。

**单位**

3. `em` 用在 font-size 上相对父级字号（会复合），用在其他属性上相对自身字号；`rem` 永远相对根字号，跟随用户字号设置。
4. `%` 无统一参照：width 相对包含块宽，height 相对包含块高（auto 时失效），margin/padding 四向都相对包含块宽，line-height 相对自身字号，translate 相对自身尺寸。
5. `100vw` 含滚动条宽度 → 横向溢出；全宽用 `100%`。`calc(100vw - var(--scrollbar))` 里的 `--scrollbar` 必须由 JS 注入，且只在桌面经典滚动条下有意义，别当成通用修复。`vh` 目前等于 `lvh`。
6. `svh` 最小且稳定（内容必可见）、`lvh` 最大且稳定（可被遮挡）、`dvh` 动态但不稳定（滚动抖动）；软键盘只缩可视视口，`dvh` 不含键盘。
7. `ch`=`0` 的宽度、`ic`=`水` 的宽度（CJK 行长首选）、`lh`=当前行高；`cq*` 参考最近查询容器，无合格容器回退 `sv*`。
8. `calc()`：`+ -` 两侧要空格，乘除一侧必须是数字；`clamp(MIN,VAL,MAX)=max(MIN,min(VAL,MAX))`，MIN>MAX 时返回 MIN。

**媒体查询**

9. `and` 连接、逗号=或、`not` 置顶；range 语法 `48em <= width < 64em` 避免边界双命中（Chrome 104/Safari 16.4/Firefox 63，Firefox 版本以 MDN 兼容表为准）。
10. 断点由内容决定而非设备；移动优先用 `min-width` 递进；`prefers-*` 与 `hover/pointer` 做增强而非唯一开关。
11. 媒体查询里的 em/rem 按初始字号计算，不受 `html { font-size }` 影响；em 断点让字号偏好影响布局。
12. 断点不能写成 `var()`（媒体查询在选择元素前求值）；`@custom-media` 仍非 Baseline，生产靠 Sass/PostCSS 展开。

**容器查询**

13. `inline-size` 是主力（块轴由内容撑开）；`size` 要求高度确定，否则塌陷为 0；`container-type` 附带布局包含（影响 fixed 后代与层叠）。
14. `container-name` 支持精确命中；无名查询找最近同类容器；`@container` 只作用于后代，不能选中容器自身；尺寸查询测内容盒。name-only 查询（`@container card`，无 condition）较新，旧浏览器整条忽略，必须保证默认样式可用，或改写成 `@container card (min-width: 0px)`。
15. 样式查询 `@container style(--x: y)` 仅支持自定义属性，Chrome 111+/Safari 18+ 部分支持，非 Baseline。
16. 选型：页面骨架用媒体查询，组件内部用容器查询；不支持时默认布局必须可用。

**适配**

17. viewport meta 必写 `width=device-width, initial-scale=1`；禁缩放违规且 iOS 10+ 忽略；`viewport-fit=cover` 配 `env(safe-area-inset-*)`（用 `max()` 保底）。
18. 1px：优先 `0.5px` + `@media (min-resolution: 2dppx)`；需绝对可控用伪元素 `scaleY(0.5)`；DPR 1 上 0.5px 吸附为 1px 或消失。
19. 软键盘：`fixed` 相对布局视口会被遮挡，用 `dvh` + `visualViewport` 的 flex 布局；`interactive-widget` 各端不一致。
20. 300ms 延迟源于双击缩放判定，`width=device-width` 后基本消失，必要时 `touch-action: manipulation`；fastclick 已是负优化。
21. rem+flexible 退潮：劫持根字号、FOUC、等比缩放不是响应式；vw 方案无 JS 但字号无视用户设置、桌面需截断。
22. 现代组合：`clamp` 流式留白 + `auto-fit/minmax` 网格 + 容器查询 + 少量结构断点 + 逻辑属性，字号上下限用 rem。

**逻辑属性**

23. `inline-size/block-size` 替代 width/height；`margin-inline-*`/`inset-block-*`/`border-inline-start`/`text-align: start`；竖排下 inline 轴是垂直方向，`inline-size` = 高度。
24. 逻辑与物理属性共享同一物理槽位，混用按声明顺序与特异性决胜；简写会覆盖多方向，组件库应统一用一种。

**验收**

25. 200% 文本缩放不丢内容、320 CSS px 无横向滚动（≈1280px 放大 400%）、深色/减少动效/高对比分支可用、iOS 输入框字号 ≥16px。

**一句话**

> 响应式的本质不是"让页面适配某个屏幕"，而是"让每个长度说清楚它相对谁、每个断点说清楚由什么触发、每个方案说清楚代价落在用户还是开发者身上"——单位是坐标系，断点是决策点，适配方案是取舍。
