# 过渡、动画与滚动驱动动画

> 一句话概括：CSS 动画的复杂度不在「写出一个动的效果」，而在搞清楚**谁在驱动时间**——`transition` 由「两个样式状态之间的差异」驱动，`@keyframes` 由文档时间线驱动，滚动驱动动画把时间线换成「滚动/可见进度」，View Transitions 则把「旧快照 → 新快照」做成一次系统级的交叉淡入；四者的触发条件、可动画属性边界与性能代价各不相同，混用时的优先级也有明确的规范答案。

预计阅读时间：大约 120 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：规范依据 **CSS Transitions Level 1/2**、**CSS Animations Level 1/2**、**CSS Scroll-driven Animations Level 1**、**CSS View Transitions Level 1/2** 与 **CSS Easing Functions Level 2**。浏览器支持按 MDN browser-compat-data 与 MDN Baseline 徽标核实（截至 **2026-11**，具体版本见下表）；Baseline 年份会随实现推进变化，拿不准时「以 MDN 为准」。本文每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开；入场动画、滚动进度条、列表过渡三个示例附完整 HTML，可直接另存运行，其余为可粘入任意页面的 CSS/JS 片段。

| 能力 | Chrome | Firefox | Safari | Baseline（2026-11 核实） |
| --- | --- | --- | --- | --- |
| `transition-behavior: allow-discrete` | 117 | 129（**部分**：`display` 仍不可过渡） | 17.4 | **非 Baseline**（MDN 标 Limited availability） |
| `display` 作为可过渡属性 | 117 | ✗（尚未完整支持） | 18 | 非 Baseline |
| `@starting-style` | 117 | 129 | 17.5 | **2024**（2024-08 起 Newly available） |
| `linear()` 缓动 | 113 | 112 | 17.2 | **Widely available**（2023-12 起） |
| `animation-timeline` / `scroll()` / `view()` / `animation-range` | 115 | 以 MDN BCD 为准 | 26 | **2026**（2026-10 起 Newly available） |
| `ViewTransition`（同文档）/ `view-transition-name` | 111 | 144 | 18 | **2025**（2025-10 起 Newly available） |
| `@view-transition`（跨文档） | 126 | 162（截至 2026-11 未进稳定版） | 18.2 | 非 Baseline |
| `animation-composition` | 112 | 115 | 16 | 可用（未单独核 Baseline） |

> 上表有两个容易被说错的地方：**`@starting-style` 已经是 Baseline 2024，但「`display` 可过渡」不是**——Firefox 支持了 `allow-discrete` 语法却没有实现 `display` 的离散插值，所以整条「`display: none` 进出场」链路至今不是 Baseline。写兼容代码时要把这两件事分开判断。

---

## 0. 阅读路线

### 0.1 按角色选读

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1~2.2、3.1~3.3、4.1、7.1 | 四个 transition 子属性、八个 animation 子属性、`fill-mode` 为什么会让元素「跳回」、怎么尊重 `prefers-reduced-motion` |
| 中级（1~3 年） | 全部，重点 2.3~2.5、3.4~3.6、5.1~5.4 | 离散属性插值、`@starting-style` 与 `allow-discrete` 的分工、动画事件与 WAAPI 协作、`scroll()`/`view()` 与 `animation-range` |
| 高级（3 年+） | 2.6~2.7、3.5、3.7、5.6~5.7、6.1~6.4、6.7 | 反转过渡的时长折减、transition 与 animation 的层叠优先级、滚动时间线的合成器执行条件、View Transition 的快照与可交互窗口 |
| 选型/架构 | 1.3、5.7、6.6~6.8、7.5~7.7 | 四种驱动方式的取舍、滚动驱动的降级策略、VT 与 SPA 路由的集成成本、JS 驱动 vs CSS 驱动 |

### 0.2 四个考察层次

| 层次 | 典型问法 | 本文落点 |
| --- | --- | --- |
| 会不会用 | `transition` 简写四个值什么顺序、`animation-fill-mode` 有哪几个值 | 2.1、3.2~3.3 |
| 懂不懂原理 | 为什么 `display: none` 的元素加 transition 不动、滚动的进度怎么映射到关键帧 | 2.3~2.4、5.1~5.4 |
| 能不能扛事 | 动画掉帧怎么查、入场动画在低端机上卡、滚动动画在旧浏览器白屏 | 5.6~5.7、7.3~7.5 |
| 有没有判断力 | 这个效果该用 CSS 还是 JS、该不该上 View Transitions、`prefers-reduced-motion` 该禁到什么程度 | 1.3、6.7、7.1、7.7 |

### 0.3 目录

1. 心智模型：动画到底在驱动什么
2. transition：两个状态之间的插值
3. animation：关键帧与时间线控制
4. 缓动与时间函数
5. 滚动驱动动画
6. View Transitions
7. 可访问性与性能
8. 高频追问集
9. 参考资料
附：一页速记

---

## 1. 心智模型：动画到底在驱动什么

### 1.1 结论：所有 CSS 动画都是「时间线 × 关键帧 × 插值」

**结论**：浏览器动画系统的输入只有三样——**一条时间线**（提供 0~1 的进度）、**一组关键帧**（在进度上定义属性值）、**一个插值函数**（把进度映射成缓动后的进度）。`transition` 是「自动生成两个关键帧（旧值、新值）的隐式动画」；`@keyframes` 是「显式写关键帧 + 文档时间线」；滚动驱动动画是「显式关键帧 + 滚动进度时间线」；View Transitions 则是「浏览器替你生成快照关键帧」。

```mermaid
flowchart LR
    subgraph T["时间驱动（time-based）"]
        A["document.timeline<br/>页面加载后的毫秒数"] --> B["transition<br/>旧值→新值 两个隐式关键帧"]
        A --> C["@keyframes animation<br/>显式关键帧 + 迭代/方向"]
    end
    subgraph P["进度驱动（progress-based）"]
        D["scroll()<br/>滚动容器偏移 0%~100%"] --> E["scroll progress timeline"]
        F["view()<br/>元素在滚动视口内的可见进度"] --> G["view progress timeline"]
    end
    B --> H["插值 + 缓动<br/>得到每一帧的计算值"]
    C --> H
    E --> H
    G --> H
    H --> I["样式计算 → 布局/绘制/合成"]
```

这个模型能直接回答几类问题：为什么 `transition` 不能循环（它没有时间线，只有一次状态变化）；为什么滚动动画「几乎不占主线程」（进度来自浏览器已知的滚动偏移，不需要 JS 每帧读 `scrollTop`）；为什么 View Transition 的自定义动画写在 `::view-transition-old/new` 上（它们就是被自动生成的关键帧图像）。

**边界**：CSS 动画只驱动**可动画属性**的计算值，不能执行任意逻辑——不能在某个进度点加类名、发请求、改 DOM 结构（第 5.7 节）。需要「到点做别的事」时，仍然要 JS。

### 1.2 动画时间线的三个阶段

**结论**：一条动画（animation）在时间轴上分三段——**delay（延迟）→ active（活动）→ after（结束后）**；`animation-fill-mode` 决定延迟期和结束后的样式，`animation-direction` 决定活动段内关键帧的播放方向。`transition` 没有 delay 之外的阶段概念，也没有循环。

```mermaid
flowchart LR
    A["delay 阶段<br/>（默认保持基础样式）"] -->|animation-delay| B["active 阶段<br/>按 iteration-count / direction 播放关键帧"]
    B -->|最后一轮结束| C["after 阶段<br/>（默认回到基础样式）"]
    A -. "backwards / both：应用 0% 关键帧" .-> A2["延迟期样式"]
    C -. "forwards / both：保留 100% 关键帧" .-> C2["结束后样式"]
```

**实践**：看到「动画播完闪一下回到原位」，先查 `animation-fill-mode`（3.3）；看到「延迟期间元素先出现在终点位置」，也是 `fill-mode` 的问题（`backwards` 没设）。这两类 bug 占了动画相关提问的一半。

### 1.3 四种驱动方式对比

| 维度 | `transition` | `@keyframes` animation | 滚动驱动动画 | Web Animations API |
| --- | --- | --- | --- | --- |
| 触发源 | 两个样式状态之间的计算值差异 | 元素挂载 / 类名变化 / 时间线开始 | 滚动偏移或元素可见进度 | JS 显式调用 `el.animate()` |
| 时间来源 | 隐式（变化发生的那一刻） | `document.timeline` | `scroll()` / `view()` 进度时间线 | 文档时间线或自定义时间线 |
| 关键帧 | 自动生成「旧值 → 新值」 | 显式 `@keyframes`，可多段 | 显式 `@keyframes`，进度映射到 `animation-range` | 显式 keyframes 数组/对象 |
| 循环 | ✗ | ✓ `iteration-count: infinite` | 随滚动往复（进度可逆） | ✓ `iterations: Infinity` |
| 中途改目标 | 会取消并按「反转」重算（2.7） | 改 `animation-name` 才重来 | 滚动位置即进度，天然可逆 | `currentTime` / `playbackRate` 任意控制 |
| JS 参与度 | 只改样式即可 | 事件可监听（3.6） | 零 JS（核心卖点） | 完全命令式 |
| 典型场景 | hover、展开/收起、主题切换 | 入场、loading、注意力提示 | 阅读进度条、滚动渐显、视差 | 手势跟随、可中断/可编排的复杂动画 |

**选型一句话**：能用「状态差异」表达就用 `transition`；需要多段/循环/延迟编排用 `@keyframes`；与滚动位置绑定的装饰性效果优先滚动驱动；需要运行时读值、编排、取消、与手势/物理结合时才上 WAAPI。

### 1.4 可动画属性：一张表决定「能不能动」

**结论**：属性能否过渡/动画，取决于它的**值类型是否可插值**。数值、长度、百分比、颜色、`transform` 列表可连续插值；`display`、`content-visibility` 这类关键字属性是**离散（discrete）**的，默认在 50% 处跳变（`display`、`content-visibility: hidden` 另有「进出场保持可见」的特例）；`visibility` 也有规范特例。

| 属性（示例） | 可动画 | 插值方式 | 每帧代价 |
| --- | --- | --- | --- |
| `transform`、`translate`/`rotate`/`scale`、`opacity` | ✓ | 连续（矩阵/数值分解插值） | **合成**，通常不触发布局与绘制 |
| `color`、`background-color`、`border-color` | ✓ | 连续（颜色空间插值） | 绘制 |
| `width`/`height`、`margin`、`padding`、`top`/`left`、`font-size` | ✓（`auto` 除外） | 连续（长度/百分比） | **布局**，每帧 reflow，最贵 |
| `border-radius`、`box-shadow`、`clip-path`、`filter` | ✓ | 连续（形状/列表插值） | 绘制（`filter` 可能上合成器但昂贵） |
| `background-position`、`background-size` | ✓ | 连续 | 绘制 |
| `grid-template-columns`/`rows` | ✓ | 连续（轨道列表可插值） | 布局 |
| `height: auto` | ✗（默认） | — | 需 `interpolate-size: allow-keywords` 或 `calc-size()`；支持面窄，跨浏览器建议 `grid-template-rows: 0fr → 1fr` 或 `max-height` 技巧（以 MDN 为准） |
| `z-index` | ✓ | 整数步进（离散但按整数插值） | 合成 |
| `visibility` | ✓ | **特殊离散**：一端为 `visible` 时，中间进度保持 `visible`（见 2.3） | 绘制 |
| `display` | ✗（默认）；`allow-discrete` + `transition-behavior` 下可 | 离散，但 `none` 有特殊的翻转时点 | 布局 |
| `content-visibility` | 需 `allow-discrete` | 离散（`hidden` 有进出场特例） | 布局/渲染 |
| 自定义属性（未注册） | ✗ | — | 用 `@property` 声明 `syntax`/`initial-value` 后才可插值 |

**边界与代价**：`transition-property: all` 会把「你没想动但恰好变了」的属性也带上——比如内容变化导致 `width` 变化，于是每帧 reflow；再比如 `display` 被列进 `all` 后在某些浏览器产生意外行为。生产代码建议显式列属性（2.8）。

**追问：为什么 `transform` 比 `top/left` 快？** `top/left` 改变几何位置 → 布局 → 绘制 → 合成；`transform` 在合成阶段改的是图层变换矩阵，布局与绘制都可复用（详见 [渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)）。

---

## 2. transition：两个状态之间的插值

### 2.1 语法与子属性

**结论**：`transition` 是五个长属性的简写——`transition-property`、`transition-duration`、`transition-timing-function`、`transition-delay`、`transition-behavior`（Transitions Level 2 新增）。

```css
/* 简写：<property> <duration> <timing-function> <delay> */
.card {
  transition: opacity 200ms ease-out 0ms,
              transform 300ms cubic-bezier(0.22, 1, 0.36, 1) 40ms;
}

/* 等价的长属性写法 */
.card {
  transition-property: opacity, transform;
  transition-duration: 200ms, 300ms;
  transition-timing-function: ease-out, cubic-bezier(0.22, 1, 0.36, 1);
  transition-delay: 0ms, 40ms;
}

/* transition-behavior 也可以直接出现在简写中（Transitions Level 2） */
.popover {
  transition: opacity 200ms ease-out allow-discrete;
}
```

`allow-discrete` 是 `transition-behavior` 的值，可以直接写进简写；不认识该值的旧浏览器会把**整条** `transition` 声明判为无效，所以要用双声明做回退（2.6）。

| 子属性 | 初始值 | 说明 |
| --- | --- | --- |
| `transition-property` | `all` | 逗号分隔的属性列表；`none` 表示不监听 |
| `transition-duration` | `0s` | **duration 与 delay 都为 0（combined duration = 0）时不会产生过渡**（这是「写了 transition 却没动」的第一大原因） |
| `transition-timing-function` | `ease` | 每个属性可不同，列表按位置对应 |
| `transition-delay` | `0s` | 负值表示从过渡中途开始 |
| `transition-behavior` | `normal` | `allow-discrete` 才允许离散属性过渡（2.6） |

**简写陷阱**：简写里**第一个时间值是 duration，第二个才是 delay**。`transition: opacity 200ms 100ms` 是「200ms 时长、延迟 100ms」；只写一个时间值时另一个归零。`transition: all .3s` 里的 `all` 也是性能与意外行为的来源。

### 2.2 触发条件：值变了才触发，且「定义在哪个状态」决定方向

**结论**：过渡开始的充要条件是——**该元素已经渲染过、`transition-property` 包含该属性、本次样式更新让该属性的计算值发生了变化、且 combined duration（`transition-duration` + `transition-delay`，各自按非负计）> 0**。四个条件缺一不可。另外，过渡属性是看**变化后的样式（after-change style）**里的 `transition-*` 值，所以把 `transition` 写在 `:hover` 里，会导致「进入有动画、离开没动画」。

```css
/* ✅ 推荐：transition 写在基础规则上，进出两个方向都生效 */
.btn {
  background: #2563eb;
  transform: translateY(0);
  transition: background-color 180ms ease-out, transform 180ms ease-out;
}
.btn:hover {
  background: #1d4ed8;
  transform: translateY(-1px);
}

/* ❌ 反例：transition 只在 hover 里，鼠标离开时瞬间跳回 */
.btn-bad { background: #2563eb; }
.btn-bad:hover {
  background: #1d4ed8;
  transition: background-color 180ms;
}
```

三个高频事实：

- **JS 改内联样式同样触发**：`el.style.opacity = '0'` 只要不是元素的第一次样式计算，就会走过渡。所谓「JS 改的不触发过渡」是误传，真正不触发的是「元素首次渲染」和「同一帧内插入 + 改样式」。
- **赋同一个值不触发**：`el.style.opacity = el.style.opacity` 没有计算值变化，不会启动过渡。
- **`transition` 只负责「变化」，不负责「初始」**：页面加载时元素从「无样式」到「有样式」属于首次样式更新，规范明确不在首次样式变化上启动过渡（2.4）。

**实践**：想要「hover 进入快、离开慢」，不用两条规则也可以——在基础规则写离开时的时长，在 `:hover` 里覆写进入时的时长：

```css
.panel { transition: transform 400ms ease-out; }        /* 离开：慢 */
.panel:hover { transform: translateY(-4px); transition-duration: 150ms; } /* 进入：快 */
```

### 2.3 离散属性怎么插值：display / visibility / content-visibility

**结论**：离散属性的值不能连续计算，默认在进度 **50%** 处跳变；但 `visibility`、`display` 与 `content-visibility: hidden` 各有特例——它们都让内容在过渡期间保持可见，`display`/`content-visibility` 还需要 `transition-behavior: allow-discrete` 才会被过渡系统接管。

| 属性 | 默认是否参与过渡 | 插值规则 | 实用结论 |
| --- | --- | --- | --- |
| `visibility` | ✓（无需 `allow-discrete`） | 一端是 `visible` 时，`0 < p < 1` 期间取 `visible`：`visible → hidden` 到 100% 才隐藏；`hidden → visible` 在 0% 之后立即可见 | 配合 `opacity` 做淡出，元素在淡出期间仍可见；这是「visibility 过渡」的规范依据 |
| `display` | ✗；需 `transition-behavior: allow-discrete` | 离散；但 `none` 有特例：`none → 非 none` 在 **0%** 就切到可见，`非 none → none` 保持可见到 **100%** 才消失 | 进场要配 `@starting-style` 才有动画；退场天然可见，所以能做出场动画 |
| `content-visibility` | ✗；需 `allow-discrete` | `hidden` ↔ `visible` 是特例：整个过渡期间内容保持可见，进入（→ `visible`）在 **0%**、退出（→ `hidden`）在 **100%** 翻转；其他离散值仍 50% 跳变 | 可用于折叠内容的延迟渲染切换，支持面比 `display` 更窄 |
| `overlay`（top layer） | ✗；需 `allow-discrete` | 离散 | `<dialog>`/popover 退场时保持顶层，避免被其他元素盖住；以 MDN 为准 |

**机制**：`display` 的翻转时点是为「进出场」设计的——如果 `none → block` 在 50% 才显示，前半段动画根本看不见；如果 `block → none` 在 0% 就隐藏，退场动画也看不见。所以规范把「进入」的翻转放在 0%、「退出」的翻转放在 100%。`content-visibility: hidden` 遵循同一套「过渡期间保持可见」的特殊规则；只有未特例化的离散值才按 50% 跳变。

```css
/* 退场：元素保持 block 到动画结束，opacity 才能淡出 */
.toast {
  opacity: 1;
  transition: opacity 200ms ease-out, display 200ms allow-discrete;
}
.toast.is-leaving {
  opacity: 0;
  display: none;   /* 100% 才真正变成 none */
}
```

**边界**：`visibility` 的「保持可见」只保证**可命中/可绘制**，不保证 `opacity` 也在动——它常与 `opacity` 配合，而不是单独使用。`display`/`content-visibility` 的特例只在 `allow-discrete` 生效时成立；Firefox 至今没有实现 `display` 过渡（2.6），所以这段代码在 Firefox 里会「瞬间消失」。

### 2.4 为什么 `display: none` 和新插入的元素不触发

**结论**：过渡需要一对「变化前样式（before-change style）」与「变化后样式（after-change style）」。`display: none` 的元素不生成盒子、不参与渲染；新插入的元素则只有**第一次**样式计算，没有「旧值」。规范规定**首次样式更新不启动过渡**，这是根因，不是浏览器 bug。

拆开看三种「不动」：

| 场景 | 为什么不动 | 正确做法 |
| --- | --- | --- |
| 元素 `display: none`，改成 `display: block` 并同时改 `opacity` | `display` 本身不可动画；元素此前没有渲染态，`opacity` 的「旧值」不存在 | `@starting-style` 提供进场起点（2.5）+ `allow-discrete` 过渡 `display`（2.6） |
| 新 `appendChild` 的元素带 `.enter` 类，期望淡入 | 插入与加类在同一帧，浏览器只看到最终样式，属于首次样式更新 | 先插入并强制一次样式计算（`getComputedStyle`/双 `requestAnimationFrame`），再加类；或直接用 `@starting-style`/`animation` |
| 页面上已有的元素首次加载就带 `opacity: 0 → 1` 的 transition | 首次样式更新不启动过渡 | 用 `@keyframes` 入场动画（动画的起点由关键帧定义，不依赖旧值） |

一段常见的「强制 reflow」写法（知道即可，现代代码优先 `@starting-style`）：

```js
const el = document.createElement('div');
el.className = 'toast';
document.body.append(el);
// 读取一次布局，迫使浏览器完成首次样式计算
void el.offsetWidth;
el.classList.add('is-visible');   // 此时 opacity 变化才有「旧值」可比
```

**追问：为什么 `@keyframes` 不需要旧值？** 关键帧动画的 `from` 就是显式起点，动画系统不依赖「变化前样式」，所以新插入元素可以直接播放入场动画；代价是它不能像 transition 那样「从当前值接着动」。

### 2.5 `@starting-style`：给「没有旧值」的元素一个起点

**结论**：`@starting-style` 定义元素**首次样式更新**（或从 `display: none` 恢复显示）时要过渡的「起始值」，补上了 transition 缺失的那一半。它解决的是「起点」问题，不解决 `display` 本身的动画问题——后者要 `transition-behavior: allow-discrete`。

```css
dialog {
  opacity: 0;
  transform: translateY(12px) scale(0.98);
  transition: opacity 200ms ease-out,
              transform 200ms ease-out,
              display 200ms allow-discrete,
              overlay 200ms allow-discrete;
}

dialog[open] {
  opacity: 1;
  transform: none;
}

/* 必须写在 dialog[open] 之后：同特异性，后写者胜 */
@starting-style {
  dialog[open] {
    opacity: 0;
    transform: translateY(12px) scale(0.98);
  }
}
```

**机制**：浏览器计算 `dialog[open]` 的样式时，发现这是首次显示（此前 `display: none`），于是把 `@starting-style` 里的声明当作「变化前样式」；过渡从它走到 `dialog[open]` 的最终值。`@starting-style` 也支持嵌套写法（写在规则内部），且**只对首次渲染/从 `none` 恢复生效**，退回隐藏态时不使用它——所以进场和出场的起点可以不同。

**边界与代价**：

- 同特异性，独立 `@starting-style` 块必须放在原规则**之后**，否则被覆盖；
- 它只对 transition 有意义，对 `@keyframes` 动画无影响（动画本来就有 `from`）；
- 它不会让 `display` 变得可动画——`display: none → block` 仍需要 `allow-discrete`，两者是**搭配**关系，不是替代关系；
- 支持：Chrome 117 / Firefox 129 / Safari 17.5，**Baseline 2024**（2024-08 起 Newly available），可以放心作为渐进增强的基线。

**实践**：`@starting-style` 最适合三类元素——top layer 的 `<dialog>`/popover、从 `display: none` 切换的面板、动态插入的列表项（2.9 的列表过渡示例）。

### 2.6 `transition-behavior: allow-discrete`：`display` 过渡的现代做法

**结论**：`transition-behavior: allow-discrete` 让过渡系统接管离散属性，配合 `display` 的翻转特例，就能做出「元素真正从 `display: none` 进场/退场」的动画。写法上把 `display` 和时长放进 `transition`，并在需要退场时把目标值设为 `display: none`。

```css
.popover {
  opacity: 0;
  transform: translateY(-4px);
  /* 渐进增强：先声明不支持 allow-discrete 的版本 */
  transition: opacity 160ms ease-out, transform 160ms ease-out;
  transition: opacity 160ms ease-out, transform 160ms ease-out,
              display 160ms allow-discrete, overlay 160ms allow-discrete;
}

.popover:popover-open {
  opacity: 1;
  transform: none;
}

@starting-style {
  .popover:popover-open {
    opacity: 0;
    transform: translateY(-4px);
  }
}
```

**支持现状（必须分开说）**：

| 能力 | Chrome | Firefox | Safari | 结论 |
| --- | --- | --- | --- | --- |
| `transition-behavior: allow-discrete` 语法 | 117 | 129 | 17.4 | 三家都有，但 Firefox 是部分实现 |
| `display` 参与过渡 | 117 | **✗**（尚未完整支持） | 18 | 仍非 Baseline |
| `content-visibility` 参与过渡 | 117 | ✗ | 18 | 更窄 |

因此 MDN 对 `transition-behavior` 的 Baseline 徽标是 **Limited availability（非 Baseline）**——语法可用不等于典型用法可用。**降级策略**：

```css
/* 先声明不含 display 的版本；不支持该语法的浏览器会忽略第二条 */
.popover {
  transition: opacity 160ms ease-out, transform 160ms ease-out;
  transition: opacity 160ms ease-out, transform 160ms ease-out,
              display 160ms allow-discrete, overlay 160ms allow-discrete;
}
```

注意：**`@supports (transition-behavior: allow-discrete)` 识别不了 Firefox 的「部分支持」**——Firefox 129 会通过该查询，但 `display` 仍然瞬间切换。所以不要指望特性查询能区分「语法支持」与「`display` 可过渡」；双声明是最稳的写法，Firefox 下退化为「瞬间显示 + opacity/transform 过渡」（进场仍能看到淡入，退场看不到淡出）。要三家行为完全一致，只能回到 `@keyframes` + JS 延迟移除 DOM（`forwards` + `animationend`），兼容性最好，代价是退出逻辑要写 JS。

**追问：`display` 过渡和 `@starting-style` 必须一起用吗？** 进场时几乎必须：`display` 的 0% 翻转只保证「可见」，要让元素从透明/位移状态淡入，还需要 `@starting-style` 提供起点。退场时 `@starting-style` 不参与，只靠 `display` 的 100% 翻转保证动画期间元素不被移除。

### 2.7 反转与中断：过渡被打断时会发生什么

**结论**：过渡进行到一半时，如果目标值又变了，旧过渡被取消，新过渡从**当前计算值**出发；规范还会按「反转缩短因子（reversing shortening factor）」**缩短新过渡的时长**，让来回切换看起来不拖沓。

**机制**（CSS Transitions Level 1 §「Starting transitions」的反转规则）：若新目标恰好是旧过渡的起点方向（即「掉头」），规范用「反转缩短因子」按**值空间已走过的比例**计算新时长——线性缓动下在 80% 处掉头，回程距离约为全程的 80%，新时长约为原时长的 **80%**；`ease` 等曲线则按 timing function 的**输出进度**（而非时间进度）计算该比例。这样回程速度与去程一致，快速 hover 进出不会出现「回来比去时慢一倍」的粘滞感。

**边界**：这条规则只对「同一属性、反向变化」生效；如果中间值被别的规则（如 animation、`!important`）改写，反转判定会失效。另一个高频现象是**过渡被 `display: none` 打断**：元素一旦不渲染，运行中的过渡直接取消，不会触发 `transitionend`；依赖 `transitionend` 做后续逻辑的代码必须有超时兜底。

**实践**：不要在 `transitionend` 里做关键业务（它可能因为取消、属性名不匹配、多个属性各触发一次而漏/重）。要「动画结束后移除 DOM」，优先 `animationend` + `animation-fill-mode: forwards`，并监听 `animationcancel`。

### 2.8 多属性分别配置与常见坑

```css
/* 每个属性独立的时长/延迟/曲线：按列表位置一一对应 */
.menu {
  opacity: 0;
  transform: translateY(-8px);
  visibility: hidden;
  transition-property: opacity, transform, visibility;
  transition-duration: 150ms, 250ms, 0s;
  transition-timing-function: ease-out, cubic-bezier(0.22, 1, 0.36, 1), linear;
  transition-delay: 0s, 0s, 250ms;    /* 关闭：visibility 等淡出结束再变，退场才看得见 */
}
.menu.is-open {
  opacity: 1;
  transform: none;
  visibility: visible;
  transition-delay: 0s, 0s, 0s;       /* 打开：visibility 必须立即变，否则淡入期间仍不可见 */
}
```

`visibility` 的延迟必须**分方向**写：打开时立即可见、关闭时延迟到淡出结束。只写一条 `transition-delay` 会让其中一个方向失效——这也是「为什么我的淡入看不到」的常见原因。

| 坑 | 现象 | 修法 |
| --- | --- | --- |
| `transition: all` | 布局属性被顺带过渡，滚动/输入时掉帧 | 显式列属性 |
| duration 与 delay 都为 0 | 完全没动画 | 检查简写里时间值的位置 |
| 过渡写在 `:hover` 里 | 离开瞬间跳回 | 移到基础规则（2.2） |
| 过渡 `height: auto` | 不生效 | 用 `grid-template-rows: 0fr → 1fr`、`max-height`，或 `interpolate-size`（支持窄） |
| 过渡自定义属性 | 不生效 | `@property --x { syntax: "<length>"; inherits: false; initial-value: 0px; }` 注册后才可插值 |
| 同时改 `display` 和 `opacity` | Firefox 里瞬间消失 | 双声明 / `@keyframes` 降级（2.6） |

**追问：`transition` 能循环吗？** 不能。它没有 iteration 概念，一次状态变化只产生一次过渡；需要循环用 `@keyframes` + `animation-iteration-count: infinite`，或 WAAPI 的 `iterations: Infinity`。

### 2.9 实践：可运行的列表过渡（插入 + 删除）

**结论**：列表增删的过渡由两半组成——**插入**靠 `@starting-style`（新元素本来没有旧值，正好由它补起点）；**删除**靠 `allow-discrete` 让元素保留到淡出结束，再由 JS 移除 DOM。重排不在 transition 的能力范围内，交给 View Transitions（6.3/6.6）。

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<style>
  body { font: 16px/1.5 system-ui; padding: 32px; }
  ul { list-style: none; padding: 0; display: grid; gap: 10px; max-width: 420px; }
  li {
    padding: 12px 16px; border-radius: 12px; background: #f1f5f9;
    cursor: pointer;
    opacity: 1; transform: none;
    transition: opacity 240ms ease-out, transform 240ms ease-out;
  }
  /* 只有带 .item--enter 的新项播放：首屏静态项不受影响 */
  @starting-style {
    li.item--enter { opacity: 0; transform: translateY(-8px) scale(0.98); }
  }
  li.is-removing { opacity: 0; transform: scale(0.96); display: none; }
  @supports (transition-behavior: allow-discrete) {
    li {
      transition: opacity 240ms ease-out, transform 240ms ease-out,
                  display 240ms allow-discrete;
    }
  }
  button { font: inherit; padding: 8px 14px; margin-bottom: 16px; }
</style>
</head>
<body>
  <button id="add">添加一项</button>
  <ul id="list"><li>点击列表项可删除</li></ul>
  <script>
    const list = document.querySelector('#list');
    let n = 0;

    document.querySelector('#add').addEventListener('click', () => {
      const li = document.createElement('li');
      li.className = 'item--enter';
      li.textContent = `列表项 ${++n}`;
      list.prepend(li);          // 插入即触发 @starting-style 过渡（首屏静态项不受影响）
    });

    list.addEventListener('click', (e) => {
      const li = e.target.closest('li');
      if (!li) return;
      li.classList.add('is-removing');
      const done = () => li.remove();
      li.addEventListener('transitionend', done, { once: true });
      setTimeout(done, 300);     // display 过渡不支持时 transitionend 不触发，定时器兜底
    });
  </script>
</body>
</html>
```

**边界**：`@starting-style` 只管「进入」，删除仍需 `display` 过渡或 JS 延迟卸载；在 Firefox 里 `display: none` 立即生效，`opacity` 过渡被取消，列表项会瞬间消失（定时器保证 DOM 仍被移除）。要做「重排时平滑换位」，给每项设唯一 `view-transition-name`，把重排操作包进 `startViewTransition`。

---

## 3. animation：关键帧与时间线控制

### 3.1 `@keyframes`：关键帧的写法与规则

**结论**：`@keyframes` 用 `from`/`to`（等价 `0%`/`100%`）或百分比定义关键帧，浏览器在相邻关键帧之间插值；未写 `0%`/`100%` 时使用元素的基础样式作为隐式端点。

```css
@keyframes slide-in {
  from { opacity: 0; transform: translateY(16px); }
  60%  { opacity: 1; transform: translateY(-2px); }   /* 轻微过冲 */
  to   { opacity: 1; transform: translateY(0); }
}
```

| 规则 | 说明 |
| --- | --- |
| `from` / `to` | 等价 `0%` / `100%` |
| 百分比 | 相对**一次迭代**的进度；可写多个关键帧 |
| 同一百分比重复 | 后出现的声明覆盖前面的（同一属性） |
| 缺省端点 | 没写 `0%`/`100%` 时，用元素自身计算值补足（相当于隐式关键帧） |
| `!important` | **在关键帧内被忽略**（规范明确：keyframe 内的 `!important` 声明无效） |
| 只写部分属性 | 未出现在关键帧里的属性不受动画影响 |
| 命名 | 区分大小写；`animation-name` 找不到时动画不运行，且不报错 |

**边界**：关键帧里的属性同样必须是可动画属性；`display` 放进关键帧只会在 50% 跳变（且多数场景没有意义）。多个 `@keyframes` 同名时，后定义的整组覆盖前一组（不是合并）。

### 3.2 八个 `animation-*` 子属性（以及新增的三个）

**结论**：传统「八件套」是 `name`、`duration`、`timing-function`、`delay`、`iteration-count`、`direction`、`fill-mode`、`play-state`；Scroll-driven Animations 又加了 `animation-timeline` 与 `animation-range`，Animations Level 2 加了 `animation-composition`。

| 子属性 | 初始值 | 取值与语义 |
| --- | --- | --- |
| `animation-name` | `none` | `@keyframes` 名；逗号分隔表示多个动画 |
| `animation-duration` | `auto` | 初始值为 `auto`：时间线下解析为 `0s`；进度时间线由时间线决定进度（5.4） |
| `animation-timing-function` | `ease` | 每条关键帧区间都可单独指定（写在关键帧内） |
| `animation-delay` | `0s` | 负值 = 从动画中途开始 |
| `animation-iteration-count` | `1` | 数字或 `infinite`；小数表示播到部分进度 |
| `animation-direction` | `normal` | `normal` / `reverse` / `alternate` / `alternate-reverse` |
| `animation-fill-mode` | `none` | `none` / `forwards` / `backwards` / `both`（3.3） |
| `animation-play-state` | `running` | `paused` 可做「悬停暂停」 |
| `animation-composition` | `replace` | `replace` / `add` / `accumulate`（3.4） |
| `animation-timeline` | `auto` | `auto` / `none` / `scroll()` / `view()` / 具名时间线（第 5 章） |
| `animation-range` | `normal` | 滚动驱动动画的生效区间（5.4） |

**简写顺序**：`animation: <duration> <timing-function> <delay> <iteration-count> <direction> <fill-mode> <play-state> <name>`。两个时间值里第一个是 duration，第二个是 delay——和 transition 一样，`animation: 1s 2s slide` 是「1 秒时长、延迟 2 秒」。名字放最后可以避免与关键字冲突。

### 3.3 `fill-mode` 四值：为什么动画结束会「跳回」

**结论**：`animation-fill-mode` 决定动画在**延迟期**和**结束后**是否继续应用关键帧的值。默认 `none`：结束后动画不再影响样式，元素回到基础规则的样式——如果基础样式与最后一帧不同，就看到「跳回」。

| 值 | 延迟期（before） | 结束后（after） | 典型用途 |
| --- | --- | --- | --- |
| `none`（默认） | 不应用关键帧 | 不应用关键帧 | 一次性提示，结束后回到常态 |
| `forwards` | 不应用 | **保留 100% 关键帧** | 入场后停在终点（配合 `animationend` 清理） |
| `backwards` | **应用 0% 关键帧** | 不应用 | 有延迟时避免「先闪出终点态」 |
| `both` | 应用 0% | 保留 100% | 延迟入场 + 停留终点，最常用 |

**注**：表中「保留 100% / 应用 0%」以 `animation-direction: normal` 为前提；`reverse` 下活动段的结束方向是 0%、开始方向是 100%，`alternate*` 则取决于最后一轮的方向。`forwards`/`backwards` 保留的是**活动段结束/开始方向**对应的关键帧，不永远是字面上的 100%/0%。

```css
/* 反例：动画结束立刻跳回 opacity: 0 */
.fade-in { opacity: 0; animation: fade 300ms ease-out; }
@keyframes fade { to { opacity: 1; } }

/* ✅ 方案一：forwards/both 保留终点 */
.fade-in { opacity: 0; animation: fade 300ms ease-out both; }

/* ✅ 方案二（更稳）：把终点写进基础规则，动画只负责过程 */
.fade-in { opacity: 1; animation: fade 300ms ease-out; }
@keyframes fade { from { opacity: 0; } }
```

**边界**：`forwards` 保留的是**动画产出的计算值**，不是「把值写进样式」——它优先级高于普通声明，但会被 `!important`、transition（3.5）与更高层叠来源覆盖；元素被移除/`display: none` 后动画取消，保留值也消失。要在 JS 里拿动画对象用 `el.getAnimations()`；`getComputedStyle` 读到的是**当前**动画/过渡的计算值（会随动画变化），要「定格」到样式里用 `commitStyles()`。

**追问：`infinite` 的动画需要 `fill-mode` 吗？** 不需要——它永远处于活动段，没有「结束后」。但 `backwards` 对 `delay` 仍有意义。

### 3.4 `animation-composition`：叠加而不是覆盖

**结论**：当动画与**底层值**（基础样式、其他动画、transition）作用于同一属性时，`animation-composition` 决定合成方式：`replace`（默认，直接覆盖）、`add`（把动画值加到下层值上）、`accumulate`（按属性类型累加）。

```css
@keyframes drift { to { transform: translateX(20px); } }

.box {
  transform: translateX(100px);
  animation: drift 2s ease-in-out infinite alternate;
  animation-composition: add;
  /* 结果：在 100px 基础上再叠加 0→20px，而不是把 100px 覆盖掉 */
}
```

| 值 | 语义 | 适用 |
| --- | --- | --- |
| `replace` | 动画值替换下层值 | 默认，绝大多数场景 |
| `add` | 动画值与下层值做「加法」合成（transform 列表拼接、数值相加） | 多个动画/基础位移叠加 |
| `accumulate` | 按属性类型的累加规则合成（比 `add` 更「语义化」） | 同类效果叠加 |

**边界**：支持 Chrome 112 / Firefox 115 / Safari 16，现代浏览器可用；但对不可合成属性（如 `display`）没有意义，且 `add` 对 `transform` 是「列表拼接」，顺序会影响结果。多数项目用不到，面试答出「默认 replace、add 可叠加基础位移」即可。

### 3.5 多个动画叠加与 animation / transition 的优先级

**结论**：同一个元素可以挂多个动画（逗号分隔），**同一属性冲突时，`animation-name` 列表里靠后的动画胜出**；而 `transition` 在层叠顺序中**高于** CSS 动画——过渡进行中，同一属性上过渡值覆盖动画值。

```css
.card {
  animation: fade 300ms ease-out both,
             lift 500ms cubic-bezier(0.22, 1, 0.36, 1) both;
             /* 两个动画都改 transform 时，lift 胜出 */
}
```

层叠顺序（CSS Cascading，从高到低，节选）：

| 优先级 | 来源 |
| --- | --- |
| 1（最高） | **Transition 声明** |
| 2 | `!important` 用户代理 |
| 3 | `!important` 用户 |
| 4 | `!important` 作者 |
| 5 | **Animation 声明** |
| 6 | 普通作者声明 |
| 7 | 普通用户声明 |
| 8 | 普通用户代理声明 |

这解释了两个现象：① 元素同时有 `transition` 和 `animation` 改 `opacity` 时，改样式触发的过渡会「压住」动画；② `animation` 能覆盖普通作者样式（包括 `:hover` 的普通声明），这也是「hover 改不动的属性被动画锁住」的原因。

**实践**：不要让 transition 和 animation 驱动同一属性。常见事故是「入场动画用 `transform`，同时 `:hover` 又给 `transform` 加 transition」——hover 时过渡与动画抢值，表现为抖动或 hover 失效。拆成不同属性（动画用 `translate`，hover 用 `scale`）或用 `animation-composition: add`。

### 3.6 动画事件

**结论**：CSS 动画派发四个事件——`animationstart`、`animationiteration`、`animationend`、`animationcancel`。它们**冒泡**，事件对象带 `animationName`、`elapsedTime`（秒）、`pseudoElement`（伪元素场景）。

| 事件 | 触发时机 | 常用用途 |
| --- | --- | --- |
| `animationstart` | 延迟结束、活动段开始时 | 埋点、开始后禁按钮 |
| `animationiteration` | 每次迭代结束（最后一轮不触发） | 轮播计数、节奏控制 |
| `animationend` | 最后一轮结束 | 清理 DOM、切状态 |
| `animationcancel` | 动画被取消（`display: none`、移除 `animation-name`、元素删除） | 兜底清理；**`animationend` 不会触发** |

```js
el.addEventListener('animationend', (e) => {
  if (e.animationName !== 'slide-in') return;   // 多动画时必须过滤
  el.remove();
});
el.addEventListener('animationcancel', cleanup);
```

**边界**：`elapsedTime` 是动画已运行时间（秒，不含暂停）：`animationstart` 通常为 0（负 `animation-delay` 时为其绝对值），`animationiteration`/`animationend` 是累计时间而非单轮时间；伪元素的 `event.target` 是宿主元素，靠 `e.pseudoElement` 区分。事件只在动画**真正运行**时派发——`animation-duration: 0s` 时动画瞬间结束、事件时机不可靠（不要依赖），被 `prefers-reduced-motion` 改成 `0.01ms` 则会正常派发（这也是「降级不要直接 `animation: none`」的原因，7.1）。

### 3.7 Web Animations API：与 CSS 动画协作

**结论**：WAAPI 把 CSS 动画暴露成可编程的 `Animation` 对象——`el.animate()` 创建、`getAnimations()` 枚举（**包括 CSS 声明的动画与过渡**）、`pause/cancel/finish/reverse` 控制、`currentTime/playbackRate` 任意定位。CSS 负责声明，WAAPI 负责运行时控制。

```js
// 创建：返回值是 Animation，可 await finished
const anim = el.animate(
  [
    { opacity: 0, transform: 'translateY(8px)' },
    { opacity: 1, transform: 'translateY(0)' },
  ],
  { duration: 240, easing: 'cubic-bezier(0.22, 1, 0.36, 1)', fill: 'both' }
);

await anim.finished;       // cancel() 时以 AbortError reject，要 catch
anim.commitStyles();       // 把当前值写进内联样式
anim.cancel();             // 取消动画但不回滚已提交的样式
```

| 需求 | 写法 |
| --- | --- |
| 枚举元素上所有动画（含 CSS） | `el.getAnimations()`；`document.getAnimations()` 拿全页 |
| 区分来源 | CSS 动画是 `CSSAnimation`（有 `animationName`），过渡是 `CSSTransition`（有 `transitionProperty`） |
| 取消 CSS 动画 | `el.getAnimations().forEach(a => a.cancel())`；要重新播放需切 `animation-name`/类名 |
| 暂停 hover 动画 | `el.getAnimations().forEach(a => a.pause())`（或用 `animation-play-state`） |
| 让 WAAPI 结果持久化 | `commitStyles()` 后 `cancel()`；只设 `fill: 'forwards'` 不写入样式，元素被移除/重排后失效 |
| 与 CSS 动画叠加 | WAAPI 动画同样参与 `animation-composition`；同属性冲突时按创建顺序/合成方式决定 |

**边界与代价**：

- `getAnimations()` 返回的是**正在运行或已填充**的动画；`fill: none` 且已结束的动画不在列表里；
- `commitStyles()` 写入内联样式，会与后续 CSS 规则竞争（内联优先级高），长期运行要清理；
- `finished` 在 `cancel()` 时 reject `AbortError`，不 catch 会产生未处理拒绝；
- WAAPI 在**主线程**创建/控制，但 `transform`/`opacity` 动画仍可上合成器；频繁在 `scroll` 事件里 `el.animate()` 会适得其反（第 5 章）。
- 与 React 等框架协作时，在 effect 里创建动画、在 cleanup 里 `cancel()`，避免重渲染残留动画对象。

**追问：CSS 动画和 WAAPI 谁优先？** 都是「animation 层叠来源」，同一属性冲突时由动画列表顺序与 `animation-composition` 决定；但 transition 仍高于两者（3.5）。实际项目里不要靠优先级「打架」，用一个驱动源。

### 3.8 实践：可运行的入场动画

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<style>
  body { font: 16px/1.6 system-ui; padding: 48px; }
  .card {
    max-width: 360px;
    padding: 24px;
    border-radius: 16px;
    background: #fff;
    box-shadow: 0 10px 30px rgb(15 23 42 / 0.12);
    /* 终点写进基础规则，动画只负责过程：无 JS/无动画也可见 */
    opacity: 1;
    transform: translateY(0);
    animation: card-in 420ms cubic-bezier(0.22, 1, 0.36, 1) both;
  }
  @keyframes card-in {
    from { opacity: 0; transform: translateY(24px) scale(0.98); }
    70%  { opacity: 1; transform: translateY(-3px) scale(1.002); }
    to   { opacity: 1; transform: translateY(0) scale(1); }
  }
  @media (prefers-reduced-motion: reduce) {
    .card { animation-duration: 1ms; }   /* 保留事件与终态，只去掉位移感知 */
  }
</style>
</head>
<body>
  <article class="card">
    <h2>入场动画</h2>
    <p>关键帧负责过程，基础样式负责终态。</p>
  </article>
</body>
</html>
```

要点：**终态写在基础规则**，这样即使动画被禁用、被打断、浏览器不支持，元素也停在正确位置；`both` 让延迟期也应用 `from`，避免首帧闪一下。

---

## 4. 缓动与时间函数

### 4.1 结论：缓动是「进度 → 进度」的映射

**结论**：时间函数接收线性进度 `t ∈ [0,1]`，输出缓动后的进度 `p`，再用于属性插值。它不改变时长，只改变「快慢分布」。CSS 提供四类：关键字（`linear`/`ease` 系列）、`cubic-bezier()`、`steps()`、`linear()`。

| 函数 | 等价/控制点 | 形状 | 典型用途 |
| --- | --- | --- | --- |
| `linear` | `cubic-bezier(0, 0, 1, 1)` | 匀速 | 进度条、循环旋转（避免节奏突变） |
| `ease` | `cubic-bezier(0.25, 0.1, 0.25, 1)` | 慢起、快中、慢收 | 默认值，通用 |
| `ease-in` | `cubic-bezier(0.42, 0, 1, 1)` | 慢起、加速到终点 | **离开**、消失 |
| `ease-out` | `cubic-bezier(0, 0, 0.58, 1)` | 快起、减速收尾 | **进入**、出现 |
| `ease-in-out` | `cubic-bezier(0.42, 0, 0.58, 1)` | 两头慢、中间快 | 屏幕内两个状态之间移动 |
| 回弹（back-out） | `cubic-bezier(0.34, 1.56, 0.64, 1)` | 冲过终点再回弹 | 强调、活泼的 UI |
| 强减速（expo-out 近似） | `cubic-bezier(0.16, 1, 0.3, 1)` | 极快起、长尾减速 | 大面板/抽屉入场 |
| `steps(n, jump-*)` | 见 4.3 | 阶梯 | 帧动画、打字机、倒计时 |
| `linear(...)` | 见 4.4 | 任意折线 | 弹簧/多段自定义曲线 |

### 4.2 `cubic-bezier`：四个控制点与「能过冲」的边界

**结论**：`cubic-bezier(x1, y1, x2, y2)` 定义一条从 `(0,0)` 到 `(1,1)` 的三次贝塞尔曲线，`P1=(x1,y1)`、`P2=(x2,y2)` 是控制点。**x 必须在 `[0,1]` 内**（保证时间单调），**y 可以超出 `[0,1]`**——这就是回弹/过冲曲线的来源。

**机制**：给定时间 `t`，先解 `x(s) = t` 得到参数 `s`，再算 `y(s)` 作为输出进度。因为 x 单调，解唯一；浏览器通常用牛顿迭代/二分求 `s`。`y > 1` 表示中途「超过终点再回来」，`y < 0` 表示「先反向再出发」。

```css
/* 轻微回弹：终点前冲过头约 5% */
.badge { animation: pop 320ms cubic-bezier(0.34, 1.56, 0.64, 1); }
@keyframes pop { from { transform: scale(0.8); } to { transform: scale(1); } }
```

**边界**：`cubic-bezier` 只有两个控制点，**表达不了真正的弹簧**（弹簧是阻尼振荡，可能多次过冲）；要多次回弹得用 `linear()`（4.4）或 WAAPI 的 keyframes 手工打点。另一个坑是 `x1/x2` 越界会被判为无效值，整条 `transition`/`animation` 声明失效（不是回退到 `ease`）。

### 4.3 `steps()`：帧动画与「打字机」

**结论**：`steps(n, <step-position>)` 把区间切成 `n` 段，每段输出恒定值，适合逐帧动画、精灵图、打字机、数字跳动。`step-position` 决定「跳变发生在段的哪一端」。

| 写法 | 语义 |
| --- | --- |
| `steps(4, jump-end)`（默认，等同 `steps(4)`） | 每段末尾跳变；`t=1` 时才到终值 |
| `steps(4, jump-start)` | 每段开头跳变；`t=0` 就离开起点 |
| `step-start` | `steps(1, jump-start)` 的简写 |
| `step-end` | `steps(1, jump-end)` 的简写 |
| `steps(n, jump-none)` | 两端都不跳，只有 `n−1` 个内部跳变；输出 `n` 个等距值（步长 `1/(n−1)`），`n` 必须 ≥ 2 |

```css
/* 精灵图逐帧：8 帧，每帧停留 1/8 时长，无限循环 */
.sprite {
  width: 64px; height: 64px;
  background: url(./sprite.png) 0 0 / 512px 64px no-repeat;
  animation: walk 800ms steps(8) infinite;
}
@keyframes walk {
  to { background-position: -512px 0; }
}
```

**边界**：`steps()` 在段边界是**硬跳**，没有插值；`jump-none` 不能表示 0 和 1 两个端点，所以 `n` 至少为 2。逐帧动画要注意 `background-position` 每帧触发绘制，大图会掉帧；能用 `transform` 位移精灵图时优先位移。

### 4.4 `linear()`：多段折线缓动（CSS Easing 2）

**结论**：`linear()` 用一串「输出值 + 可选输入百分比」定义折线，浏览器在点之间做线性插值——它能把任意曲线（包括弹簧、多段回弹）表达成 CSS，是「CSS 里的自定义缓动」。

```css
/* 语法：linear(输出 输入%?, 输出 输入%?, ...) */
.spring {
  animation: rise 600ms linear(
    0, 0.25 15%, 0.6 30%, 0.85 45%, 0.97 60%,
    1.02 72%, 0.995 84%, 1
  ) both;
}
@keyframes rise { from { transform: translateY(32px); } to { transform: translateY(0); } }
```

| 规则 | 说明 |
| --- | --- |
| 第一个点默认输入 `0%`，最后一个默认 `100%` | 可省略 |
| 输入必须**非递减** | 否则整条函数无效 |
| 输出可超出 `[0,1]` | 过冲/回弹的来源 |
| 点数不限 | 点越多越接近目标曲线，但解析成本略增 |
| 两点写法 | `linear(0, 1)` 即匀速；`linear(0.2, 1)` 从 0.2 起步（开场有跳变），不要与关键字 `linear` 混淆 |

**弹簧近似**：真实弹簧是 `1 - e^(-ζωt)·cos(...)`，可用采样点近似。工程上常用「先过冲 2%~5%，再小幅回摆一次」的三四点折线；要更精确就用 JS 生成 `linear()` 字符串（构建期生成，运行时零成本）。

**支持**：Chrome 113 / Firefox 112 / Safari 17.2，MDN 标 **Widely available（2023-12 起）**，可以当作基线能力使用；老浏览器会忽略整条声明，记得把「无缓动」版本写在前面做回退。

### 4.5 时长与感知速度

**结论**：时长不是「越短越流畅」，而是与**位移距离、元素大小、触发频率**匹配。经验区间：

| 场景 | 建议时长 | 理由 |
| --- | --- | --- |
| 微反馈（按钮按下、toggle） | 100~150ms | 超过 150ms 会觉得「迟钝」 |
| 短交互（hover、tooltip、菜单） | 150~250ms | 感知上「即时但有过渡」 |
| 中等面板（抽屉、弹层） | 250~350ms | 位移大，需要时间被眼睛跟上 |
| 全屏/路由切换 | 300~500ms | 再长会阻塞感明显；复杂编排可到 600ms |
| 离开/消失 | 比进入短 20%~30% | 用户已经决定离开，等待感更强 |

**边界**：高刷新率屏幕（120Hz）上同样的时长看起来更「顺」，但不会改变感知时长；低端机上长动画更容易掉帧，**时长要与性能预算一起定**。另外，`prefers-reduced-motion` 用户对时长更敏感（7.1）。

### 4.6 动效设计原则：进入 ease-out、离开 ease-in

**结论**：这不是审美偏好，而是「物理直觉」——物体进入视野时应**减速停稳**（ease-out），离开时应**加速消失**（ease-in）；两个都在屏幕内的状态之间移动用 ease-in-out；只有进度/循环用 linear。

| 方向 | 曲线 | 记忆点 |
| --- | --- | --- |
| 进入（appear / enter） | `ease-out` 或 `cubic-bezier(0.16, 1, 0.3, 1)` | 快起、慢停，像「落位」 |
| 离开（disappear / exit） | `ease-in` 或 `cubic-bezier(0.4, 0, 1, 1)` | 慢起、快走，像「被带走」 |
| 屏内移动（move） | `ease-in-out` | 两头稳、中间快 |
| 循环/进度 | `linear` | 节奏均匀，不抢注意力 |
| 强调/回弹 | `cubic-bezier(0.34, 1.56, 0.64, 1)` | 少量使用，别每个元素都弹 |

**编排**：列表入场用 20~50ms 的 stagger（`animation-delay: calc(var(--i) * 30ms)`），比「全部同时出现」更有层次；但 stagger 总时长要控制在 300ms 内，否则最后一项等太久。

**追问：为什么很多设计系统默认 `ease` 而不是 `ease-out`？** `ease` 是历史默认值，两端都有一点缓；现代设计系统（Material、Apple HIG）更倾向「进入 decelerate、离开 accelerate」的显式曲线。面试里能说出「默认值是历史原因，不是最优」是加分项。

---

## 5. 滚动驱动动画

### 5.1 结论：把「时间线」换成「滚动进度」

**结论**：Scroll-driven Animations 让 `@keyframes` 的进度不再来自 `document.timeline` 的毫秒数，而是来自**滚动容器的偏移**（`scroll()`）或**元素在滚动视口内的可见进度**（`view()`）。动画仍然由 CSS 声明，但进度由浏览器根据滚动位置直接计算——**不需要 JS 监听 `scroll`、不需要 `requestAnimationFrame`、没有脚本参与主线程**。

```mermaid
flowchart LR
    A["用户滚动"] --> B["滚动容器偏移量<br/>scrollTop / scrollLeft"]
    B --> C["归一化为进度 0~1<br/>（scroll progress timeline）"]
    D["元素与滚动视口的相对位置"] --> E["归一化为进度 0~1<br/>（view progress timeline）"]
    C --> F["animation-range 截取生效区间"]
    E --> F
    F --> G["按进度取关键帧插值<br/>合成友好属性在合成器产出"]
    G --> H["无 JS 参与，无需节流"]
```

**与传统方案的本质差异**：`scroll` 事件 + `getBoundingClientRect()` 是「主线程读布局 → 算进度 → 写样式」，每帧都可能触发强制同步布局；滚动驱动动画把「读滚动位置 → 算进度 → 插值」交给浏览器内部，浏览器知道滚动偏移，不需要脚本参与。这是它「丝滑」的根本原因，而不只是「少写了几行防抖」。

**边界**：严格说，「零主线程」只对**合成友好属性**成立——`transform`/`opacity` 可以在合成器完成；如果关键帧驱动 `width`/`height` 等布局属性，样式与布局仍在主线程逐帧计算，只是省掉了 JS 的读取/写入与强制同步布局。所以滚动动画仍应优先动 `transform`/`opacity`（7.3）。

### 5.2 `scroll()`：滚动进度时间线

**结论**：`animation-timeline: scroll(<scroller> <axis>)` 把动画绑定到某个滚动容器的滚动进度。`<scroller>` 可取 `nearest`（最近的可滚动祖先，默认）、`root`（文档视口）、`self`（元素自身）；`<axis>` 可取 `block`（默认，跟随书写模式）、`inline`、`x`、`y`。

```css
/* 阅读进度条：绑定根滚动容器的块轴 */
.progress {
  position: fixed;
  inset: 0 0 auto;
  height: 4px;
  transform-origin: 0 50%;
  background: linear-gradient(90deg, #34d399, #3b82f6);
  animation: grow linear both;
  animation-timeline: scroll(root block);
}
@keyframes grow {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}
```

具名时间线（跨元素引用）：

```css
.scroller {
  overflow-y: auto;
  scroll-timeline-name: --page;
  scroll-timeline-axis: block;
  /* 简写：scroll-timeline: --page block; */
}

.progress {
  animation: grow linear both;
  animation-timeline: --page;   /* 引用祖先的具名时间线 */
}
```

**边界**：具名时间线默认只能在**后代**中引用；要跨兄弟/祖先引用，需在共同祖先上声明 `timeline-scope: --page`（5.5）。`scroll(self)` 要求元素自身是可滚动容器（`overflow` 非 `visible` 且有溢出）。滚动方向与书写模式有关，`block` 在横排中文里是纵向，在竖排里是横向——跨语言产品要显式写 `y`/`x` 或确认 `writing-mode`。

### 5.3 `view()`：元素可见进度时间线

**结论**：`animation-timeline: view(<axis> <inset>)` 以**元素自身**在滚动视口中的可见进度为时间线：元素开始进入视口时进度 0，完全离开时进度 1。它适合「滚动到某元素时渐显/放大/视差」，不需要知道滚动容器是谁。

```css
.reveal {
  animation: reveal linear both;
  animation-timeline: view();
  animation-range: entry 10% cover 35%;
}

@keyframes reveal {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

具名写法：`view-timeline-name: --card; view-timeline-axis: block; view-timeline-inset: 0 10%;`（该属性接受 1~2 个值 `[auto | <length-percentage>]{1,2}`，分别对应起/止边；用于调整「进入判定」的内缩，做「提前/延后触发」）。

**边界**：`view()` 的时间线属于元素自身，元素被 `display: none` 或移除时时间线消失；`view()` 的进度在元素**大于视口**时与 `contain` 区间的关系会变得不直观（5.4）。同一元素上 `scroll()` 与 `view()` 只能选一个作为 `animation-timeline`（后者覆盖前者）。

### 5.4 `animation-range`：在进度上截取生效区间

**结论**：`animation-range` 决定动画在时间线的哪一段生效，语法是 `<start> <end>?`，可用关键字 `normal`/`entry`/`exit`/`cover`/`contain` 搭配百分比或长度，例如 `animation-range: entry 0% entry 100%`。

| 关键字 | 0% 的位置 | 100% 的位置 | 适用 |
| --- | --- | --- | --- |
| `cover` | 元素即将进入滚动视口（起始边贴视口末端） | 元素完全离开（结束边贴视口起始端） | 全程可见性控制，最常用 |
| `contain` | 元素完全进入视口 | 元素开始离开视口 | 元素在视口内「停留」期间的动画 |
| `entry` | 元素开始进入视口 | 元素完全进入视口 | 入场渐显 |
| `exit` | 元素开始离开视口 | 元素完全离开视口 | 退场渐隐 |
| `normal` | 等价 `cover 0% cover 100%` | 同左 | 默认 |

百分比是**相对该区间**的：`entry 10% cover 35%` 表示「从 entry 区间的 10% 开始，到 cover 区间的 35% 结束」。长度值（如 `100px`）表示相对滚动视口的偏移。也可以用 `animation-range-start`/`animation-range-end` 分开写。

```css
/* 元素进入视口 20% 后开始渐显，到完全进入时完成 */
.fade-up {
  animation: fade-up linear both;
  animation-timeline: view();
  animation-range: entry 20% entry 100%;
}
@keyframes fade-up {
  from { opacity: 0; transform: translateY(40px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

**边界**：`cover` 与 `contain` 在元素**大于视口**时差异很大——大元素永远无法「完全进入」，`contain` 区间会退化，此时用 `cover` 或 `entry`/`exit`。另外，`animation-range` 主要面向进度时间线；在时间驱动的动画里其语义以规范/浏览器为准，不要依赖它做区间控制。

### 5.5 实践：三个可直接运行的效果

**① 阅读进度条**（完整可运行）：

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<style>
  body { margin: 0; font: 16px/1.8 system-ui; }
  .progress {
    position: fixed; inset: 0 0 auto; height: 4px; z-index: 10;
    transform-origin: 0 50%;
    background: linear-gradient(90deg, #34d399, #3b82f6);
    animation: grow linear both;
    animation-timeline: scroll(root block);
  }
  @keyframes grow { from { transform: scaleX(0); } to { transform: scaleX(1); } }
  main { max-width: 42rem; margin: 0 auto; padding: 48px 24px 60vh; }
  p { margin: 0 0 1.4em; }
  /* 渐进增强：不支持的浏览器直接不显示进度条，而不是显示一条静止的线 */
  @supports not (animation-timeline: scroll()) {
    .progress { display: none; }
  }
</style>
</head>
<body>
  <div class="progress" aria-hidden="true"></div>
  <main>
    <h1>滚动进度条</h1>
    <p>向下滚动，顶部进度条按文档滚动进度伸缩。</p>
    <!-- 复制若干段落制造滚动空间 -->
    <p style="height:120vh"></p>
  </main>
</body>
</html>
```

**② 渐显卡片**：见 5.3 的 `.reveal`。要点是「不支持时元素必须可见」——把终态写在基础规则，`@keyframes` 只写 `from`，或给动画包 `@supports (animation-timeline: view())`。

**③ 视差**：用 `scroll()` 驱动 `translateY`，让背景层移动慢于内容层：

```css
.hero-bg {
  animation: parallax linear both;
  animation-timeline: scroll(root block);
  animation-range: 0 100vh;
}
@keyframes parallax {
  from { transform: translateY(0); }
  to   { transform: translateY(120px); }
}
```

视差要克制：位移过大会引起眩晕，`prefers-reduced-motion` 下应关闭（7.1）。

### 5.6 与 JS 方案对比

| 维度 | `scroll` 事件 + rAF | IntersectionObserver | 滚动驱动动画 |
| --- | --- | --- | --- |
| 执行线程 | 主线程（读布局 + 写样式） | 主线程回调（低频） | **合成器/样式系统** |
| 每帧成本 | 高（易触发强制同步布局） | 低（只在阈值变化时回调） | 极低（无脚本） |
| 进度精度 | 任意（可读 `scrollTop`） | 只有「进入/离开」离散事件 | 连续进度 0~1 |
| 能否执行逻辑 | ✓（加类、发请求、改 DOM） | ✓（阈值回调） | ✗（只能驱动可动画属性） |
| 抖动/节流 | 需要手动节流/防抖 | 不需要 | 不需要 |
| 兼容性 | 全浏览器 | 全浏览器 | Chrome 115+ / Safari 26+，Firefox 版本以 MDN BCD 为准；Baseline 2026-10 起 Newly available |
| 典型用途 | 复杂滚动逻辑、懒加载判定 | 曝光埋点、懒加载、进入视口加类 | 进度条、渐显、视差、粘性效果 |

> **注**：表中「合成器/样式系统」「极低（无脚本）」「连续进度」只对 `transform`/`opacity` 等**合成友好属性**成立；若驱动 `width`/`height` 等布局属性，仍会在主线程逐帧计算样式与布局，只是省去了 JS 读写与强制同步布局。

**结论**：滚动驱动动画不是「替代所有滚动 JS」，而是把**纯视觉的进度映射**从主线程拿走；需要「到某个位置做一件事」时仍然用 IntersectionObserver/scroll 事件。

### 5.7 限制、降级与支持现状

**结论**：滚动驱动动画的限制来自「它只是一个动画」——不能读写 DOM、不能执行 JS、只能驱动可动画属性、不能改变布局结构；支持面在 2026-10 才进入 Baseline，必须按渐进增强设计。

| 限制 | 说明 | 绕过方式 |
| --- | --- | --- |
| 不能读写 DOM/JS | 进度只存在于样式系统 | 需要逻辑时用 IO/scroll 事件，动画只做视觉 |
| 只能驱动可动画属性 | 不能改 `display`、不能插入节点、不能改文本 | 结构变化交给 JS/框架 |
| 时间类属性无效 | `animation-duration`/`delay`/`iteration-count` 在进度时间线上不生效 | 用 `animation-range` 控制区间 |
| 不能与 JS 滚动逻辑共享状态 | 无法从动画读当前进度给 JS | 需要读进度时用 `ScrollTimeline`/`ViewTimeline` JS API（支持面更窄，以 MDN 为准） |
| 嵌套滚动容器 | `scroll(nearest)` 可能绑定到非预期容器 | 用具名时间线或显式 `scroll(root)` |
| 打印/无滚动场景 | 没有滚动就没有进度 | 默认态必须是最终态，不能依赖动画显示内容 |

**降级模板**：

```css
/* 1) 默认：内容可见、无动画（老浏览器安全） */
.reveal { opacity: 1; }

/* 2) 支持时才隐藏并挂动画 */
@supports (animation-timeline: view()) {
  .reveal {
    opacity: 0;
    animation: reveal linear both;
    animation-timeline: view();
    animation-range: entry 10% cover 35%;
  }
}
```

**支持现状（2026-11 核实）**：`animation-timeline` / `scroll()` / `view()` / `animation-range` 在 Chrome 115、Safari 26 支持，Firefox 版本以 MDN BCD 为准；MDN Baseline 徽标为 **2026 — Newly available（2026-10 起）**。这意味着 2026 年之前的老版本 Safari/Firefox 仍需降级；生产环境用 `@supports (animation-timeline: scroll())` 做特性检测，而不是 UA 判断。

**追问：为什么不用 `will-change` 优化滚动动画？** 滚动驱动动画的合成由浏览器管理，额外 `will-change: transform` 可能提前提升图层、增加内存，反而在长列表里得不偿失；只在确有掉帧时针对性加，并测量。

---

## 6. View Transitions

### 6.1 结论：快照 + 交叉动画的系统级过渡

**结论**：View Transitions 的思路不是「给元素加动画」，而是——**拍下旧状态快照 → 执行 DOM 更新 → 拍下新状态快照 → 浏览器用伪元素树把两张快照做交叉/形变动画**。同文档用 `document.startViewTransition(callback)`；跨文档在 CSS 里写 `@view-transition { navigation: auto }`。

```js
const transition = document.startViewTransition(() => {
  // 这里同步更新 DOM（或返回 Promise，浏览器等它 resolve 后再拍新快照）
  renderNewState();
});
```

**代价与收益**：收益是「任意 DOM 变化都能获得连贯过渡」，包括列表重排、路由切换、DOM 增删；代价是快照期间页面以图像呈现、更新回调必须短、快照占用内存、命名约束严格。

### 6.2 生命周期

```mermaid
sequenceDiagram
    participant JS as JS
    participant B as 浏览器
    participant V as 伪元素树
    JS->>B: startViewTransition(callback)
    B->>B: 捕获旧状态快照（old）
    B->>JS: 调用 callback 更新 DOM
    JS-->>B: callback 返回（或 Promise resolve）
    B->>B: 捕获新状态快照（new）
    B->>V: 构建 old/new 图像，播放默认 cross-fade
    V-->>JS: transition.ready（伪元素树已创建）
    V-->>JS: transition.finished（动画结束）
    Note over B,V: 期间页面处于「快照态」<br/>真实 DOM 已更新但被覆盖
```

| Promise/属性 | 何时 resolve | 用途 |
| --- | --- | --- |
| `transition.ready` | 伪元素树创建、动画即将开始 | 在动画开始前改 `::view-transition-*` 的动画参数 |
| `transition.updateCallbackDone` | 更新回调完成 | 知道 DOM 已更新（但动画可能还在跑） |
| `transition.finished` | 动画结束 | 清理、恢复交互 |
| `transition.skipTransition()` | 立即跳过 | 用户快速操作/降级 |
| `transition.types` | — | 标记过渡类型（配合 `:active-view-transition-type()`） |

**边界**：旧快照在调用 `startViewTransition` 时**立即**拍摄；如果回调里有 `await fetch()`，页面会停在旧快照上等网络——用户看到的是「卡住的页面」。所以回调只做同步 DOM 更新；异步数据要提前准备好。

### 6.3 `view-transition-name` 与快照配对

**结论**：`view-transition-name` 给元素起一个**在当前文档中唯一**的名字；旧状态和新状态里同名元素会被配对，做「从旧位置/尺寸到新位置/尺寸」的形变。没有名字的元素只会被包含在根快照里，随整页 cross-fade。

```css
.card { view-transition-name: card-hero; }
/* 列表项用唯一 id 命名，才能逐项形变 */
.item-1 { view-transition-name: item-1; }
.item-2 { view-transition-name: item-2; }

/* 根元素默认以 root 名字参与整页 cross-fade；显式 none 可只保留具名元素的动画 */
:root { view-transition-name: none; }
```

| 规则 | 后果 |
| --- | --- |
| 同名元素在同一时刻只能有一个 | 重复 `view-transition-name` 会导致该名称的过渡被跳过（可能整页降级） |
| 名字必须在旧/新状态都存在才能配对 | 只在一边存在的元素做「进入/退出」动画（old 或 new 缺失） |
| 名字区分大小写、不能是 `none` 以外的保留值 | `none` 表示不参与 |
| 元素在过渡期间被移除 | 旧快照仍参与动画，新状态没有对应图像 |

**实践**：列表重排时给每个 item 一个稳定、唯一的 name（与业务 id 绑定），把 `view-transition-name` 写在 item 上；不要在 `:hover` 或临时状态里改名——名字变化意味着「不配对」。

### 6.4 伪元素树与动画自定义

```mermaid
graph TD
    A["::view-transition<br/>覆盖整个视口的顶层容器"] --> B["::view-transition-group(name)<br/>负责位置/尺寸的形变"]
    B --> C["::view-transition-image-pair(name)<br/>新旧图像的容器"]
    C --> D["::view-transition-old(name)<br/>旧快照（replaced element）"]
    C --> E["::view-transition-new(name)<br/>新快照（replaced element）"]
```

| 伪元素 | 作用 | 可自定义的点 |
| --- | --- | --- |
| `::view-transition` | 顶层覆盖层，包含所有 group | 一般不改，`pointer-events` 等由 UA 管理 |
| `::view-transition-group(name)` | 动画的位置/尺寸容器 | `animation-duration`、`animation-timing-function` |
| `::view-transition-image-pair(name)` | 包裹 old/new | `isolation`、混合模式 |
| `::view-transition-old(name)` | 旧快照图像 | `animation`、`opacity`、`transform`、`object-fit` |
| `::view-transition-new(name)` | 新快照图像 | 同上 |

```css
/* 默认是 cross-fade；改成「旧图淡出 + 新图从下方滑入」 */
::view-transition-old(card-hero) {
  animation: 180ms ease-in both fade-out;
}
::view-transition-new(card-hero) {
  animation: 260ms cubic-bezier(0.16, 1, 0.3, 1) both slide-up;
}
@keyframes fade-out { to { opacity: 0; } }
@keyframes slide-up {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

**机制细节**：old/new 是 **replaced element**（内部是快照图像），不能改它们的 `width/height` 来「重新布局」——尺寸由 group 决定；要改视觉用 `opacity`/`transform`/`object-fit`/`mix-blend-mode`。默认 cross-fade 用 `mix-blend-mode: plus-lighter` 避免中间发灰；自定义交叉淡入时若发现「中间变暗」，检查混合模式。

**边界**：伪元素树只在过渡期间存在，过渡结束即销毁；`animation` 写在这些伪元素上不会影响真实 DOM。UA 默认给 `::view-transition-group(*)` 设 `animation-duration: 0.25s; animation-fill-mode: both`（负责位置/尺寸形变），而 `::view-transition-image-pair(*)`、`::view-transition-old(*)`、`::view-transition-new(*)` 用 `animation-duration: inherit; animation-fill-mode: inherit` **继承 group 的参数**。因此改 group 的 `animation-duration` **会**联动到 old/new（除非在 old/new 上单独覆写）；想让整组快照统一变速，改 group 即可。

### 6.5 跨文档 View Transitions

**结论**：跨文档（MPA/整页导航）只需在两个页面都声明 `@view-transition { navigation: auto; }`，浏览器会在同源导航时自动拍快照并配对同名元素；配合 `pageswap`/`pagereveal` 事件做精细控制。

```css
/* 两个页面都要写 */
@view-transition {
  navigation: auto;
}
```

```js
// 离开页：可读取旧状态
window.addEventListener('pageswap', (e) => { /* e.viewTransition */ });
// 到达页：可读取新状态
window.addEventListener('pagereveal', (e) => { /* e.viewTransition */ });
```

**边界**：仅同源导航；浏览器前进/后退、跨域跳转、下载等场景不一定触发；两个页面都要 opt-in，只写一边不生效。跨文档过渡的命名同样要求「旧页与新页同名元素配对」，且新页的首屏渲染必须足够快，否则用户看到旧快照停留。

**支持现状（2026-11 核实）**：`@view-transition` 在 Chrome 126、Safari 18.2 支持；Firefox 的 BCD `version_added` 为 162，截至 2026-11 尚未进入稳定版。**因此跨文档 VT 仍非 Baseline**，只能作为渐进增强（不支持时就是普通导航，无副作用）。

### 6.6 与 SPA 路由/框架集成

**结论**：SPA 里把「路由状态更新」放进 `startViewTransition` 的回调即可；关键是要保证回调里 DOM **同步**更新——React 的更新是异步调度，需要 `flushSync` 包一层，否则浏览器拍新快照时 DOM 还没变。

```js
import { flushSync } from 'react-dom';

function navigate(to) {
  if (!document.startViewTransition) {
    setRoute(to);
    return;
  }
  document.startViewTransition(() => {
    flushSync(() => setRoute(to));   // 强制同步提交，保证新快照是更新后的 DOM
  });
}
```

| 框架/方案 | 集成方式 | 注意 |
| --- | --- | --- |
| React Router | 在 `startViewTransition` 里 `flushSync(() => navigate(to))` | 数据 loader 要提前完成，别在回调里 await |
| Next.js App Router | `experimental.viewTransition` / `unstable_ViewTransition`（版本以官方文档为准） | 与 RSC 流式渲染的时序要验证 |
| React 19.x `<ViewTransition>` | **实验性 API（`unstable_ViewTransition`）**，以官方文档为准；声明式包装，配合 `startTransition`/Suspense 触发 | 仅 DOM；API 可能变化 |
| Vue Router | `router.push` 外包 `startViewTransition`，或实验性 `viewTransition` 选项 | 等 `nextTick` 后再让回调结束 |
| SvelteKit | `onNavigate` 回调里返回 `startViewTransition` 的 Promise | 文档有官方示例 |

**边界**：不要在回调里 `await` 数据请求（6.2）；同一时刻只能有一个活动过渡，快速连点会跳过前一个；框架的「双渲染/严格模式」可能让回调执行两次，要确保幂等。

### 6.7 限制与代价

| 限制 | 说明 | 应对 |
| --- | --- | --- |
| 名称唯一 | 重复 name 会让该过渡被跳过 | 用业务 id 生成唯一 name；列表虚拟化时注意复用 |
| 快照期间不可交互 | 页面以图像覆盖，真实 DOM 虽已更新但用户点不到 | 交互逻辑放 `finished` 后；快速操作时 `skipTransition()` |
| 快照内存成本 | 整页/大元素快照是位图，长列表全量命名会吃内存 | 只给需要形变的元素命名，其余走根快照 |
| 回调必须短 | 旧快照在回调前拍，长任务 = 页面冻结 | 数据预取、同步更新 |
| 动画属性受限 | old/new 是图像，不能改布局 | 用 transform/opacity/object-fit |
| 可访问性 | 快照是图像，屏幕阅读器读的是新 DOM；焦点可能丢 | 过渡后恢复焦点；尊重 reduced motion |
| 同源限制（跨文档） | 跨域导航不触发 | 跨域场景退回普通导航 |

**追问：View Transition 会阻塞交互吗？** 过渡期间覆盖层在顶层、页面呈快照态，指针事件不应依赖真实 DOM；但过渡本身是合成动画，不阻塞主线程。真正的风险是**回调里的长任务**和**快照生成成本**，不是动画本身。

### 6.8 支持现状小结

| 能力 | Chrome | Firefox | Safari | Baseline |
| --- | --- | --- | --- | --- |
| 同文档 `startViewTransition` / `view-transition-name` | 111 | 144 | 18 | **2025**（2025-10 起 Newly available） |
| 跨文档 `@view-transition` | 126 | 162（未稳定） | 18.2 | 非 Baseline |

**实践**：同文档 VT 在 2026 年已可作为渐进增强上线（`if (!document.startViewTransition) return fallback()`）；跨文档 VT 只在 Chrome/Safari 新版本生效，Firefox 用户看到普通导航，功能不受影响。

---

## 7. 可访问性与性能

### 7.1 `prefers-reduced-motion`：降级而不是全禁

**结论**：`prefers-reduced-motion: reduce` 表示用户希望**减少**运动，不是「禁止一切动画」。正确做法是：去掉位移、缩放、视差、自动播放等**前庭刺激**，保留短时的透明度/颜色变化与必要的状态反馈。

```css
/* ✅ 推荐：按效果降级，保留可用性 */
@media (prefers-reduced-motion: reduce) {
  .card { animation: none; opacity: 1; transform: none; }   /* 直接给终态 */
  .reveal { animation: none; opacity: 1; transform: none; }
  .parallax { display: none; }
  .menu { transition-duration: 1ms; }                        /* 保留状态切换，去掉过程 */
  html { scroll-behavior: auto; }
}

/* ⚠️ 通用兜底：简单但粗暴，可能破坏依赖 animationend 的逻辑 */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

**边界**：`animation: none` 会让 `animationend` 不触发，依赖它清理 DOM 的代码会泄漏——这类场景应改为「直接给终态 + 立即清理」，或保留 `0.01ms` 的动画让事件仍派发。`transition-duration: 0.01ms` 仍会触发 `transitionend`，是更安全的兜底。不要用 `prefers-reduced-motion` 去关掉 loading 指示器——那会让用户不知道系统在工作，应改为静态/低动态的指示。

**追问：`prefers-reduced-motion: no-preference` 要写吗？** 不需要作为默认；只在「默认开启动画、reduce 时关闭」时写 `reduce` 分支即可。反过来（默认关闭、偏好时开启）才需要 `no-preference`。

### 7.2 闪烁与光敏性

**结论**：WCAG 2.3.1 要求「任何一秒内不超过三次闪烁」，或闪烁低于通用/红色闪烁阈值。大面积、高对比、3~30Hz 的闪烁可能诱发光敏性癫痫；CSS 动画的 `infinite` 闪烁是最容易踩线的场景。

| 风险 | 例子 | 规避 |
| --- | --- | --- |
| 高频闪烁 | `opacity` 在 0/1 间 10Hz 循环 | 降低频率/幅度，避免大面积 |
| 红/白交替 | 警示灯效果 | 避免纯红大面积闪烁 |
| 快速缩放 | 脉冲按钮 | 减小幅度、加间隔 |
| 自动播放视频/动效 | 背景视频 | 提供暂停；`prefers-reduced-motion` 下不自动播 |

`prefers-reduced-motion` **不能替代**闪烁合规——它只覆盖「运动敏感」，不覆盖「光敏」。两者要分别检查。

### 7.3 动画阻塞交互

**结论**：主线程上的长任务会阻塞输入；CSS 动画本身不占 JS 主线程，但如果动画属性触发**布局/绘制**，每一帧仍要占用渲染流水线，低端机上会掉帧、输入延迟。判断标准是「这个属性在哪一阶段被消费」。

| 属性 | 触发的阶段 | 每帧成本 | 建议 |
| --- | --- | --- | --- |
| `transform`、`opacity` | 合成 | 低（可 GPU） | 首选 |
| `filter`、`backdrop-filter` | 绘制/合成 | 中高 | 少量、短时 |
| `box-shadow`、`border-radius` | 绘制 | 中 | 避免大区域逐帧变化 |
| `width/height/top/left/margin` | 布局 → 绘制 → 合成 | 高 | 用 `transform` 替代 |
| `font-size`、`line-height` | 布局 + 文本重排 | 很高 | 避免动画 |

**边界**：`will-change: transform` 能提前提升图层，但滥用会消耗显存、增加合成开销；只在「确实要动且测量到掉帧」时加，动画结束后移除。

### 7.4 只动 `transform` / `opacity` 的合成优势

**结论**：`transform` 与 `opacity` 可以在**合成线程**上插值，不触发布局与绘制，是动画性能的「安全区」。这不是玄学，而是渲染管线的阶段划分：布局 → 绘制 → 合成，越靠后越便宜（详见 [渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)）。

| 想做的效果 | 不要动 | 改用 |
| --- | --- | --- |
| 位移 | `top/left/margin` | `transform: translate()` |
| 缩放 | `width/height` | `transform: scale()` |
| 淡入淡出 | `visibility`/`display` 直接切 | `opacity` + `visibility` 过渡 |
| 展开/收起 | `height: auto` | `grid-template-rows: 0fr → 1fr` 或 `transform: scaleY()`（注意内容变形） |
| 旋转 | 改图片 | `transform: rotate()` |

**追问：`transform` 动画一定不重绘吗？** 不一定。`translate` 通常只移动已有纹理、复用合成层，代价最低；但 `scale`（尤其放大）、层被重建（尺寸/内容变化）、`filter`/`backdrop-filter` 参数变化等场景可能触发重新栅格化；`box-shadow`/复杂背景本身不会因为 `translate` 每帧重绘，只在层内容失效时重绘。真正保险的是「合成层稳定 + 只改变换/透明度」，并以 DevTools 的 Paint/Raster 轨道实测。

### 7.5 动画与 CLS

**结论**：CLS（累计布局偏移）只统计**布局位置变化**；`transform`/`opacity` 动画不产生 CLS，而 `width/height/top/left/margin` 动画、插入元素、字体切换会产生。入场动画若从 `translateY` 开始，不会推动其他元素；若从 `height: 0` 展开，会。

| 场景 | 是否产生 CLS | 说明 |
| --- | --- | --- |
| `transform: translateY()` 入场 | 否 | 不改变布局位置 |
| `opacity` 淡入 | 否 | 不影响布局 |
| `height: 0 → auto` 展开 | 是 | 推挤下方内容 |
| 动态插入列表项 | 是（插入瞬间） | 预留空间/占位符 |
| 字体加载后尺寸变化 | 是 | `font-display` + 尺寸匹配 |

**实践**：入场动画用 `transform`/`opacity`；需要「展开」时用 `grid-template-rows` 并给容器预留高度，或在动画期间 `position: absolute` 脱离文档流；图片/广告位预留尺寸。

### 7.6 `@media (update: slow)` 与其他媒体特性

**结论**：`update` 媒体特性描述设备刷新能力——`fast`（常规屏幕）、`slow`（低刷新/电子墨水）、`none`（打印/静态）。在 `slow`/`none` 下应减少或关闭非必要动画。

```css
@media (update: slow), (update: none) {
  .decorative { animation: none; }
  .card { transition-duration: 1ms; }
}
```

相关的还有 `(hover: none)`（触屏，无 hover 反馈）、`(prefers-reduced-data: reduce)`（省流量，别自动播大视频）、`(scripting: none)`（无 JS 时的降级）。这些媒体特性是「按设备能力降级」的正式手段，比 UA 判断可靠。

### 7.7 JS 驱动 vs CSS 驱动的选型

| 维度 | CSS（transition/animation） | WAAPI | JS rAF / 第三方库 |
| --- | --- | --- | --- |
| 声明方式 | 声明式，样式表内 | 命令式，JS 创建 | 完全命令式 |
| 运行时读值/编排 | 难（事件有限） | 易（`currentTime`、`finished`） | 最灵活 |
| 与滚动/手势绑定 | 滚动驱动可零 JS；手势需 JS | 可用 `ScrollTimeline`（支持窄） | 天然 |
| 性能 | 合成器友好 | 同 CSS（同样走渲染管线） | 易掉帧，取决于实现 |
| 可维护性 | 高（设计 token 化） | 中 | 低（逻辑分散） |
| 适用 | 状态过渡、入场、循环、滚动视觉 | 可中断/可编排/需读值的动画 | 物理模拟、Canvas/WebGL、复杂手势 |

**一句话**：能用 CSS 表达的视觉过渡优先 CSS；需要「运行时决策」才上 WAAPI；只有 Canvas/物理/复杂交互才手写 rAF。不要把「CSS 动画不能暂停/读进度」当理由上 JS——WAAPI 已经补上了这层。

---

## 8. 高频追问集

**Q1：给 `display: none` 的元素加 `transition: opacity`，为什么不动？怎么修？**
期望答案：两个原因叠加——① `display` 本身不可动画，元素从 `none` 到 `block` 是瞬间切换；② 元素此前没有渲染态，`opacity` 没有「变化前样式」，而规范规定首次样式更新不启动过渡。修法：用 `@starting-style` 提供起点，并用 `transition-behavior: allow-discrete` 让 `display` 参与过渡（`transition: opacity .2s, display .2s allow-discrete`）。注意 Firefox 仍不支持 `display` 过渡，且 `@supports` 区分不出这种「部分支持」，需用双声明或 `@keyframes` + JS 延迟移除来降级。

**Q2：`@starting-style` 和 `transition-behavior: allow-discrete` 有什么区别？能只用其一吗？**
期望答案：`@starting-style` 解决「起点缺失」——给首次渲染/从 `none` 恢复的元素一个过渡起始值；`allow-discrete` 解决「离散属性不参与过渡」——让 `display`/`content-visibility` 被过渡系统接管。进场通常两者都要：`allow-discrete` 让 `display` 在 0% 翻转，`@starting-style` 让 `opacity/transform` 有起点。退场只需要 `allow-discrete`（`display` 在 100% 翻转）。只用一个的话：只用 `@starting-style`，元素会先瞬间出现再淡入；只用 `allow-discrete`，元素会直接以终态出现（没有起点差值）。

**Q3：`transition` 和 `animation` 同时改同一个属性，谁生效？**
期望答案：按 CSS 层叠顺序，**transition 声明优先级最高**（高于 `!important` 作者声明与 animation），过渡进行中过渡值覆盖动画值；动画结束后（无 fill）回到基础样式，此时若再触发过渡，过渡接管。实践上不要让两者驱动同一属性：拆属性（`translate` vs `scale`）、用 `animation-composition: add`，或统一用一个驱动源。

**Q4：`animation-fill-mode: forwards` 之后，元素为什么还会「跳回」？**
期望答案：`forwards` 只保留动画产出的计算值，不写入样式；如果动画被取消（`display: none`、移除 `animation-name`、元素删除）、被更高优先级声明覆盖（`!important`、transition），或元素重建，保留值就消失。另一个常见原因是动画作用在伪元素/子元素上，父级状态变化导致重挂载。稳妥做法是把终态写进基础规则，动画只写 `from`。

**Q5：滚动驱动动画为什么比 `scroll` 事件流畅？有什么限制？**
期望答案：`scroll` 事件方案是「主线程读滚动位置 → 算进度 → 写样式」，每帧可能强制同步布局；滚动驱动动画把进度计算交给浏览器内部，已知滚动偏移、不需要脚本参与，所以省掉了主线程脚本开销、也无需节流（`transform`/`opacity` 这类合成友好属性完全在合成器完成）。限制：不能读写 DOM/执行 JS、只能驱动可动画属性、时间类属性（duration/delay）无效、需要 `@supports` 降级、嵌套滚动容器要显式指定。需要「到点做逻辑」时仍用 IntersectionObserver。

**Q6：`scroll()` 和 `view()` 怎么选？`entry`/`cover`/`contain` 有什么区别？**
期望答案：`scroll()` 绑定滚动容器的偏移，适合「整页进度条、随页面滚动的视差」；`view()` 绑定元素自身在视口内的可见进度，适合「元素进入视口时渐显」。`cover` 从「即将进入」到「完全离开」，`contain` 从「完全进入」到「开始离开」，`entry` 只覆盖进入段，`exit` 只覆盖离开段。元素大于视口时 `contain` 会退化，用 `cover`/`entry`。

**Q7：View Transitions 的快照机制是什么？SPA 怎么接？为什么回调里不能做异步请求？**
期望答案：调用 `startViewTransition` 时立即拍旧快照，执行回调更新 DOM，回调完成（或 Promise resolve）后拍新快照，然后用 `::view-transition-old/new` 两张图像做默认 cross-fade；同名 `view-transition-name` 元素会配对形变。SPA 里把路由更新放进回调，React 需 `flushSync` 保证同步提交。旧快照在回调前拍，回调里 `await fetch` 会让页面停在旧快照上等网络，用户看到「冻结」，所以数据要预取、回调只做同步 DOM 更新。

**Q8：`prefers-reduced-motion` 应该怎么写？直接 `animation: none` 有什么问题？**
期望答案：按效果降级——去掉位移/缩放/视差/自动播放，保留透明度/颜色等低刺激变化与状态反馈；不要一刀切禁用。直接 `animation: none` 会让 `animationend` 不触发，依赖它清理 DOM/切状态的代码会泄漏或卡住；更安全的兜底是 `animation-duration: 0.01ms; animation-iteration-count: 1`（事件仍派发）。另外 `prefers-reduced-motion` 不覆盖闪烁合规（WCAG 2.3.1 三次/秒）。

**Q9：`steps()` 怎么做逐帧动画？`jump-none` 有什么限制？**
期望答案：`steps(n)` 把区间分 n 段，每段输出恒定值，配合精灵图 `background-position` 或 `transform` 位移逐帧切换；`step-start`/`step-end` 是 `steps(1, jump-start/jump-end)` 的简写。`jump-none` 两端都不跳变，因此不能表示 0 和 1 两个端点，要求 `n ≥ 2`；它输出 `n` 个等距值（步长 `1/(n−1)`），例如 `steps(3, jump-none)` 输出 `0`、`0.5`、`1`，跳变发生在 `1/3` 与 `2/3` 处。

**Q10：`linear()` 为什么能模拟弹簧？和 `cubic-bezier` 有什么区别？**
期望答案：`linear()` 用任意多折线点定义「进度 → 输出」，输出可以超出 `[0,1]`，所以能表达「过冲 → 回摆 → 收敛」的多次振荡；`cubic-bezier` 只有两个控制点、一条三次曲线，最多表达一次过冲，无法做多次回弹。`linear()` 的点可用构建脚本按弹簧方程采样生成，运行时零 JS；支持已 Widely available（2023-12 起）。

---

## 9. 参考资料

MDN（支持数据与语义均以此为准）：

- `transition`：<https://developer.mozilla.org/en-US/docs/Web/CSS/transition>
- `transition-behavior`（Limited availability 徽标、`allow-discrete` 定义）：<https://developer.mozilla.org/en-US/docs/Web/CSS/transition-behavior>
- `@starting-style`（Baseline 2024，2024-08 起）：<https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style>
- `animation` 与 `animation-fill-mode`：<https://developer.mozilla.org/en-US/docs/Web/CSS/animation>、<https://developer.mozilla.org/en-US/docs/Web/CSS/animation-fill-mode>
- `animation-composition`：<https://developer.mozilla.org/en-US/docs/Web/CSS/animation-composition>
- `linear()` 缓动（Widely available，2023-12 起）：<https://developer.mozilla.org/en-US/docs/Web/CSS/easing-function/linear>
- `animation-timeline`（Baseline 2026，2026-10 起）：<https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timeline>
- `animation-range`：<https://developer.mozilla.org/en-US/docs/Web/CSS/animation-range>
- View Transition API 与 `view-transition-name`（Baseline 2025，2025-10 起）：<https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API>、<https://developer.mozilla.org/en-US/docs/Web/CSS/view-transition-name>
- `@view-transition`（跨文档）：<https://developer.mozilla.org/en-US/docs/Web/CSS/@view-transition>
- `prefers-reduced-motion`：<https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion>
- Baseline 判定标准：<https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility>

规范条款：

- CSS Transitions Level 1：§ Starting transitions（首次样式更新不启动、反转缩短因子）、§ Animating visibility（visibility 特例）：<https://drafts.csswg.org/css-transitions-1/>
- CSS Transitions Level 2：§ `transition-behavior`、§ `@starting-style`、§ Animating `display`（0%/100% 翻转）：<https://drafts.csswg.org/css-transitions-2/>
- CSS Animations Level 1：§ Keyframes、§ animation-fill-mode、§ Animation events：<https://drafts.csswg.org/css-animations-1/>
- CSS Animations Level 2：§ `animation-composition`、§ `animation-timeline`：<https://drafts.csswg.org/css-animations-2/>
- CSS Scroll-driven Animations Level 1：§ scroll()/view()、§ animation-range：<https://drafts.csswg.org/scroll-animations-1/>
- CSS View Transitions Level 1/2：§ 伪元素树、§ `@view-transition`：<https://drafts.csswg.org/css-view-transitions-1/>、<https://drafts.csswg.org/css-view-transitions-2/>
- CSS Easing Functions Level 2：§ cubic-bezier、§ steps、§ linear()：<https://drafts.csswg.org/css-easing-2/>
- CSS Cascading and Inheritance：§ Cascade Sorting Order（transition 高于 animation）：<https://drafts.csswg.org/css-cascade-5/#cascade-sort>
- WCAG 2.3.1 Three Flashes or Below Threshold：<https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html>

caniuse（快速查支持面）：

- CSS transition-behavior / @starting-style：<https://caniuse.com/mdn-css_properties_transition-behavior>、<https://caniuse.com/mdn-css_at-rules_starting-style>
- Scroll-driven animations：<https://caniuse.com/css-scroll-timeline>
- View Transitions：<https://caniuse.com/view-transitions>
- `linear()` easing：<https://caniuse.com/mdn-css_types_easing-function_linear-function>

兄弟专题：[渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)、[颜色、字体与视觉效果](colors-typography-and-visuals.md)、[经典布局与居中方案全解](classic-layouts-and-centering.md)

---

## 附：一页速记

**模型**
1. 动画三要素：时间线 × 关键帧 × 插值。transition = 自动生成两个关键帧；@keyframes = 显式关键帧 + 文档时间线；滚动驱动 = 关键帧 + 滚动进度；VT = 浏览器生成快照。
2. animation 三段：delay → active → after；`fill-mode` 管两端，`direction` 管活动段方向。

**transition**
3. 四（五）个子属性：property / duration / timing-function / delay / behavior；简写里第一个时间是 duration，第二个是 delay。
4. 触发条件：已渲染、属性在列表、combined duration（duration + delay）> 0、计算值真的变了；transition 写在基础规则上，进出两个方向才都有动画。
5. 离散属性默认 50% 跳变；`visibility` 特例（一端 visible 则中间保持可见）；`display` 与 `content-visibility: hidden` 需 `allow-discrete`，过渡期间内容保持可见，进入在 0%、退出在 100% 翻转。
6. 新元素/`display: none` 不动 = 没有「变化前样式」+ 首次样式更新不启动过渡；`@starting-style` 补起点；`@starting-style` 是 Baseline 2024，但「display 可过渡」不是（Firefox 仍缺）。
7. 过渡被反转时按「反转缩短因子」——值空间已走过的比例——缩短时长（线性下 80% 处掉头约为原时长 80%，曲线按 timing function 输出比例）；`transitionend` 可能因取消不触发，关键逻辑别只靠它。

**animation**
8. 八件套 + `animation-composition` + `animation-timeline` + `animation-range`；简写顺序里名字放最后。
9. `fill-mode`：none 回基础样式（这就是「跳回」）、forwards 留活动段终点、backwards 用起点、both 两者（normal 下才是 100%/0%，reverse 相反）。终态写进基础规则最稳。
10. 多动画同名属性冲突：列表靠后者胜；transition 在层叠顺序上高于 animation。
11. 事件：start / iteration / end / cancel；会冒泡，带 animationName、elapsedTime、pseudoElement；cancel 时没有 end。
12. WAAPI：`el.animate()` 创建、`getAnimations()` 连 CSS 动画/过渡一起枚举、`cancel/pause/finish` 控制、`commitStyles()` 持久化；`finished` 在 cancel 时 reject。

**缓动**
13. `cubic-bezier(x1,y1,x2,y2)`：x ∈ [0,1] 保证时间单调，y 可过冲 → 回弹；`steps()` 做帧动画；`linear()` 多段折线可近似弹簧（Widely available 2023-12）。
14. 设计原则：进入 ease-out、离开 ease-in、屏内移动 ease-in-out、循环 linear；短交互 150~250ms，离开比进入短 20%~30%。

**滚动驱动**
15. `scroll()` 绑滚动容器偏移，`view()` 绑元素可见进度；`animation-range` 用 entry/exit/cover/contain 截取区间；无脚本参与、无需节流（合成友好属性在合成器完成）。
16. 限制：不能读写 DOM、只驱动可动画属性、时间类属性无效；`@supports (animation-timeline: scroll())` 渐进增强；Baseline 2026（2026-10 起 Newly available；Firefox 版本以 MDN BCD 为准）。

**View Transitions**
17. 流程：拍旧快照 → 回调改 DOM → 拍新快照 → 伪元素树 cross-fade/形变；`view-transition-name` 唯一且新旧同名才配对。
18. 伪元素树：`::view-transition` → `group` → `image-pair` → `old`/`new`；old/new 是图像，只能动 transform/opacity。
19. 同文档 Baseline 2025（Chrome 111 / Firefox 144 / Safari 18）；跨文档 `@view-transition` 仍非 Baseline（Firefox 162 未稳定）。

**可访问性与性能**
20. `prefers-reduced-motion` 降级而非全禁；直接 `animation: none` 会吞掉 `animationend`，用 `0.01ms` 兜底更安全；闪烁合规看 WCAG 2.3.1（≤3 次/秒）。
21. 只动 `transform`/`opacity` 走合成；布局属性每帧 reflow；`transform` 动画不产生 CLS，`height` 展开会。
22. JS vs CSS：视觉过渡优先 CSS；需运行时读值/编排用 WAAPI；Canvas/物理/复杂手势才手写 rAF。

**一句话**
> 过渡是「两个状态的差」，动画是「一条时间线上的关键帧」，滚动驱动是「把时间线换成滚动进度」，View Transition 是「把状态差异交给浏览器拍成快照」——先问「谁在驱动进度」，再问「动的是不是合成友好属性」，最后问「不支持时用户看到什么」。
