# 渲染管线、重排重绘与 CSS 性能

> 一句话概括：CSS 性能的本质不是「少写几层选择器」，而是每一帧里**有多少元素被迫重算样式、重新布局、重新绘制、重新上传纹理**——把「改一个属性」翻译成「哪条线程要做多少工作」，优化才有落点。

预计阅读时间：大约 95 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：本文以 2026-11 的 Chromium/Blink 渲染管线为事实基线——LayoutNG 已覆盖全部布局算法、合成线程承担分层与滚动/合成动画、`content-visibility` 已进入 Baseline；Gecko/WebKit 的差异在相应小节注明。规范依据为 CSS Containment（Level 2/3）、CSS Will Change、CSSOM View 与 HTML Standard 的 render-blocking 机制。全文按「结论 → 机制 → 边界/代价 → 实践/追问」展开：先给判断，再拆实现，再划失效边界，最后落到可测量的做法与面试追问。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、3.1、4.1、6.1 | 六个阶段分别做什么、哪些属性会重排、为什么 transform 动画更流畅 |
| 中级（1~3 年） | 2、3.2~3.3、4.3~4.5、5.1~5.3、6.2~6.4 | 失效范围、强制同步布局、图层与 will-change、contain 的语义 |
| 高级（3 年+） | 2.3~2.4、3.4、4.4~4.6、5.4~5.6、7 | LayoutNG 片段树、层爆炸治理、content-visibility 的边界、排查方法论 |
| 选型/架构 | 1.3、4.4、5.6、6.6~6.7、7.4 | 关键路径预算、组件库的 CSS 成本、大列表与滤镜的工程取舍、事故复盘 |

目录：

1. 关键渲染路径：从字节到像素
2. 样式计算：从右往左与失效范围
3. Layout：重排、强制同步与 LayoutNG
4. Paint 与 Composite：重绘、图层与合成
5. contain 与 content-visibility：跳过渲染的边界
6. 动画性能：把每帧成本压到合成线程
7. 排查方法论与线上事故
8. 高频追问集
9. 参考资料
附：一页速记

开始之前先建立三张地图。它们会在后文反复被引用，第 4、5、6 章再展开细节。

**地图一：属性 → 管线阶段（速查版，详见 4.1）**

| 改动 | Style | Layout | Paint | Composite | 典型例子 |
| --- | --- | --- | --- | --- | --- |
| 颜色类 | — | — | ✓ | — | `color`、`background-color`、`border-color` |
| 装饰类 | — | — | ✓ | — | `box-shadow`、`text-shadow`、`border-radius` |
| 几何类 | ✓ | ✓ | ✓ | — | `width`、`height`、`padding`、`margin`、`top` |
| 字体类 | ✓ | ✓ | ✓ | — | `font-size`、`line-height`、`letter-spacing` |
| 位移/透明度 | — | — | — | ✓ | `transform`、`opacity`（已独立成层时） |
| 滤镜 | — | — | 重新栅格化 | ✓／△ | `filter`、`backdrop-filter` |

表中「✓」表示该阶段必然重跑，「—」表示通常不触发，「△」表示取决于实现与上下文。**没有一张表能对所有浏览器、所有元素状态都成立**，后文的展开就是为了补上这些前提。

**地图二：合成层创建条件（速查版，详见 4.3）**

| 条件 | Chromium 中的典型结果 | 主要代价 |
| --- | --- | --- |
| 3D transform（`translateZ(0)`、`rotate3d`、`perspective`） | 提升为独立层 | 常驻显存 |
| `will-change: transform／opacity／filter` | 提前提升 | 提前占显存，且长期不撤 |
| 正在进行的 transform／opacity 动画 | 动画期间提升 | 动画结束可能撤销 |
| `<video>`、`<canvas>`、`<iframe>` | 提升 | 媒体内容本身的内存 |
| `filter`、`backdrop-filter` | 通常提升 | 重新栅格化、读取背景 |
| `position: fixed` | 视场景而定 | 历史原因常被提升，现按需 |
| `isolation: isolate` | 否（只建层叠上下文） | 不直接建层，用于隔离混合 |
| `contain: paint`、`content-visibility` | 视场景而定 | 裁切与隔离带来的副作用 |

**地图三：优化手段 → 作用阶段（速查版，详见第 6、7 章）**

| 手段 | 主要作用阶段 | 代价与边界 |
| --- | --- | --- |
| 只动 `transform`／`opacity` | 跳过 Layout 与 Paint | 需要独立层；非合成属性无解 |
| 批量读、批量写 | 消除强制同步布局 | 需要重构代码结构 |
| `contain: layout／paint` | 缩小失效范围 | 裁切、包含块、层叠上下文副作用 |
| `content-visibility: auto` | 跳过离屏子树 | 占位尺寸、查找与测量 API 的张力 |
| `will-change` | 提前建层 | 内存换流畅，滥用适得其反 |
| 减少层数 | 降低合成开销 | 与「动画要独立层」相互冲突，需权衡 |
| 降低绘制复杂度 | 减少栅格化成本 | 阴影、模糊、圆角本身有设计价值 |

---

## 1. 关键渲染路径：从字节到像素

### 1.1 六个阶段与它们产出的「中间物」

**结论**：浏览器把 HTML 与 CSS 变成屏幕像素，要经过「DOM → CSSOM → 样式计算 → 布局 → 绘制 → 合成」这条关键渲染路径（critical rendering path）。每个阶段都消费上一阶段的产物、产出下一阶段的输入；**优化就是让尽可能少、尽可能小的输入发生变化，从而让尽可能靠后的阶段重跑**。

**机制**：经典六阶段与 Chromium RenderingNG 的十二阶段对照如下（Chromium 的划分更细，多出的阶段是为了让缓存与失效更精确）：

| 经典表述 | Chromium RenderingNG 阶段 | 运行位置 | 产物 |
| --- | --- | --- | --- |
| HTML → DOM | 解析（不属于渲染管线） | 主线程 | DOM 树 |
| CSS → CSSOM | Style 的输入 | 主线程 | CSSOM |
| Render Tree／样式计算 | Style | 主线程 | 每个元素的 computed style、布局树 |
| Layout | Layout | 主线程 | 不可变的 fragment tree（几何信息） |
| — | Pre-paint | 主线程 | paint property trees、失效判定 |
| Paint | Paint | 主线程 | display list（绘制指令） |
| — | Commit | 主线程 → 合成线程 | 属性树与 display list 的副本 |
| Composite | Layerize／Activate | 合成线程 | 分层后的合成帧 |
| — | Raster | Viz／GPU 进程 | GPU 纹理瓦片 |
| — | Aggregate／Draw | Viz／GPU 进程 | 上屏像素 |

```mermaid
flowchart TD
    subgraph MAIN["主线程（Renderer main thread）"]
        H["HTML 解析"] --> DOM["DOM 树"]
        CSS["样式表"] --> CSSOM["CSSOM"]
        DOM --> ST["Style 样式计算"]
        CSSOM --> ST
        JS["JavaScript／输入事件"] --> ST
        ST --> LY["Layout 布局<br/>LayoutNG fragment tree"]
        LY --> PP["Pre-paint<br/>属性树与失效判定"]
        PP --> PT["Paint<br/>display list"]
        PT --> CM["Commit 提交"]
        JS -. 读取 offsetWidth 强制同步布局 .-> LY
    end
    subgraph COMP["合成线程（Compositor thread）"]
        CM --> LZ["Layerize 分层"]
        LZ --> AC["Activate 生成合成帧"]
        SC["滚动／合成动画<br/>只改属性树"] --> AC
    end
    subgraph VIZ["Viz／GPU 进程"]
        AC --> RS["Raster 栅格化瓦片"]
        RS --> AG["Aggregate 聚合"]
        AG --> DR["Draw 上屏"]
    end
```

几个名字需要校准，面试时说错会露怯：

- **「渲染树」在现代 Blink 里已不是一个精确对象**。DOM 加样式后得到的是布局树（`LayoutObject` 树），只包含参与布局的节点：`display: none` 不在其中，`visibility: hidden` 在其中。布局的产物是 LayoutNG 的**不可变 fragment 树**（1.1 的表格里写作 fragment tree）。
- **「绘制树」被 display list 取代**。Paint 阶段不再维护一棵可变的绘制树，而是把绘制指令记录成 display list（`PaintArtifact`／`DisplayItemList`），供栅格化与缓存使用。
- **Pre-paint 是 Chromium 特有的阶段**：在 Paint 之前计算 paint property trees，并判断哪些 display list 与 GPU 瓦片失效。CompositeAfterPaint（据 Chromium RenderingNG 文档，2021 完成）把合成从「样式/布局/绘制之后顺手做」解耦成独立阶段，这正是属性树能独立驱动滚动与合成动画的前提。

**边界与代价**：这条路径是「首屏」与「每帧更新」共用的。首屏时它被网络与解析主导，交互时它被失效范围主导。把两者混为一谈，就会出现「首屏优化做了很多，交互还是卡」的错位。另外，十二阶段的名字与线程归属是 Chromium 的实现口径；Gecko 与 WebKit 的划分等价但命名不同（例如 WebKit 的 `RenderTree`／`RenderLayer` 体系），跨引擎讨论时用「样式/布局/绘制/合成」这四个通用阶段更稳妥。

**实践/追问**：被问「从输入 URL 到页面显示发生了什么」时，CSS 的位置至少要讲清三件事——CSSOM 与 DOM 都就绪才可能首次绘制；样式表会阻塞脚本；布局与绘制在主线程，合成可以在合成线程。能把这三句落在具体阶段上，就已经超过大多数背流程图的答案。

### 1.2 主线程与合成线程：谁在什么时候工作

**结论**：主线程负责「算」——JS、样式、布局、记录绘制指令；合成线程负责「摆」——把已经栅格化好的图层按属性树滚动、缩放、播放合成动画；真正的栅格化与上屏在 Viz／GPU 进程。**滚动之所以能脱离主线程，是因为滚动只改属性树里的偏移，不需要重新布局。**

**机制**：Chromium 用四棵属性树描述「怎么变换、怎么裁切、怎么混合、怎么滚动」——transform tree、clip tree、effect tree、scroll tree。合成线程拿到这四棵树与每层的瓦片后，每帧只需更新变换矩阵并重新合成，不必回到主线程。滚动一个 composited scroller 时，主线程甚至可以完全不知道。

**边界与代价**：

- 合成线程能「摆」的前提是内容已经栅格化。快速滚动到未栅格化的区域会出现白块（checkerboarding），本质是栅格化跟不上，而不是合成线程卡了。
- 主线程被长任务占住时，滚动**看起来**仍然顺滑，但任何需要新内容的操作（懒加载、`IntersectionObserver` 回调、动态高度）都要等主线程，表现为「滚动到某处突然卡一下」。
- 非 composited 的滚动容器（例如某些带 `overflow: auto` 且内容需要主线程处理的场景）仍会回主线程处理滚动，成本高一个量级。

**实践/追问**：面试里区分「合成线程掉帧」与「主线程掉帧」很加分：前者看 Frames／Compositor 轨道的长帧与 Raster 是否滞后，后者看 Main 轨道上的长任务与 Layout／Paint 事件。两者的处方完全不同——前者要减少层与栅格化成本，后者要减少 JS 与样式/布局工作。

### 1.3 CSS 为什么阻塞渲染：三类阻塞与一条瀑布

**结论**：外部样式表默认是**渲染阻塞**资源：CSSOM 没建好，浏览器不敢画——否则会出现无样式内容闪烁（FOUC）。它同时还是**脚本阻塞**资源：排在样式表之后的脚本要等样式表加载完才能执行，因为脚本可能读取计算样式。`@import` 把这两类阻塞串成瀑布，是首屏最常见的隐形税。

**机制**：

1. **渲染阻塞**：解析器遇到 `<link rel="stylesheet">` 就开始下载，但在样式表下载并解析完成前，首次绘制被挂起。HTML 与 CSS 都被视为 render-blocking，浏览器要同时拿到 DOM 与 CSSOM 才构建渲染所需的树。
2. **脚本阻塞**：一个非 `async`／`defer` 的脚本在执行前，要等待所有「blocking scripts」的样式表就绪——因为脚本可能调用 `getComputedStyle`、读取布局，浏览器不能在样式未知时执行它。于是「CSS 慢」会顺带把「JS 执行」拖慢，这是很多人忽略的连锁反应。
3. **`@import` 串行**：`@import` 写在样式表内部，只有宿主样式表下载并解析后才会被发现，于是每层 `@import` 增加一个网络往返（RTT）。三个嵌套 `@import` 就是三段串行等待，且每一层都是渲染阻塞的。
4. **媒体查询只改变「是否阻塞」，不改变「是否下载」**：`media` 不匹配的样式表不阻塞首绘，但浏览器仍会下载它，只是优先级更低。`media="print"` 的样式表在屏幕加载时不是渲染阻塞的——这就是经典的「异步 CSS」技巧的基础。

| 资源形态 | 阻塞首绘 | 阻塞脚本 | 备注 |
| --- | --- | --- | --- |
| `<link rel="stylesheet">`（media 匹配） | 是 | 是 | 首屏最常见的阻塞源 |
| `<link rel="stylesheet" media="print">` | 否 | 通常否 | 仍下载，低优先级 |
| `<link rel="stylesheet" media="(min-width: 900px)">` 不匹配 | 否 | 通常否 | 加载时求值，匹配则阻塞 |
| `<style>` 内联 | 解析到即生效 | 否（随 HTML 解析就绪） | 无额外 RTT，但要计入 HTML 体积 |
| `@import` | 是 | 是 | 串行瀑布，尽量避免 |
| `<link rel="preload" as="style">` | 否 | 否 | 提前下载，`onload` 再切 `rel="stylesheet"` |
| `<link rel="prefetch">` | 否 | 否 | 面向下一次导航，空闲时下载 |
| Web 字体（`@font-face`） | 不阻塞 CSSOM | 否 | 阻塞文字绘制，`swap` 时触发布局 |

**FOUC 与 critical CSS**：FOUC（Flash of Unstyled Content）是「先画出无样式内容、样式到达后再重绘」。它恰恰发生在样式表**没有**阻塞首绘的时候——异步注入、`media` 切换、加载失败或超时。所以「CSS 阻塞渲染」不是缺陷，而是用白屏换「不闪烁」的取舍。工程上的折中是**关键 CSS 内联**：把首屏可见部分所需样式内联进 `<head>`，其余样式异步加载。经验值：常见说法是「首个往返窗口约 14KB」，它源自 TCP 慢启动约 10 个报文的量级估算，并非规范；实际要按 HTML 压缩率与网络条件测，不要当硬指标。

```html
<!-- 关键 CSS 内联；其余样式异步加载（注意 noscript 兜底） -->
<style>/* above-the-fold critical css */</style>
<link rel="preload" href="/app.css" as="style" onload="this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="/app.css"></noscript>
```

**边界与代价**：

- 内联过多关键 CSS 会增大 HTML、推迟解析，且与组件样式重复，维护成本高；工具抽取的关键 CSS 对动态类名容易漏。
- `preload` 用错会变成「下载了但没人用」的警告，且它只是提前下载，不改变「样式表本身仍然阻塞」的事实。
- HTTP/2 多路复用降低了请求开销，但**没有取消渲染阻塞语义**；把 CSS 拆成二十个小文件仍然要等全部到齐。
- `media` 异步技巧在慢网下会先闪一下无样式内容，需要配合关键 CSS 使用。

**实践/追问**：排查首屏白屏时，先看 Performance 面板的 Main 轨道上「首次 Layout／Paint 之前主线程在等什么」，再看 Network 的瀑布：CSS 是否串行、是否有 `@import`、字体是否在关键路径上。追问「CSS 阻塞 JS 吗」时，答「会，样式表是 script-blocking 的，脚本执行前要等它」比只答「阻塞渲染」更完整。

### 1.4 字体：只提「阻塞」，不展开排版

字体不阻塞 CSSOM，但会阻塞**文字绘制**：`font-display: block` 让文字最长约 3 秒不可见（FOIT），`swap` 先用回退字体绘制、字体到达后替换（FOUT）。`swap` 的代价是替换瞬间可能触发**整段文字重新布局**，这是 CLS 的经典来源之一（见 7.4 事故三）。两个常用缓解手段：用 `<link rel="preload" as="font" type="font/woff2" crossorigin>` 提前拉取关键字体（字体请求按 CORS 模式发起，缺少 `crossorigin` 会导致重复下载）；用 `@font-face` 的 `size-adjust`（配合 `ascent-override`／`descent-override`）校准回退字体的度量，缩小替换前后的行高与换行差异。字体度量、字重与排版细节见[颜色、字体与视觉效果](colors-typography-and-visuals.md)，这里只记住一句：**字体会把「绘制阻塞」和「布局失效」两件事同时带进关键路径**。

### 1.5 首屏关键路径的检查清单

| 检查项 | 期望 | 常见问题 |
| --- | --- | --- |
| CSS 请求数 | 1~2 个关键文件 | 组件库按组件拆成几十个 `<link>` |
| `@import` | 0 个 | UI 框架内部层层 `@import` |
| 非关键 CSS | 异步或延迟 | 全量 CSS 阻塞首绘 |
| 首屏字体 | `preload` + `swap`／`optional` | 字体在 CSS 深处才被发现 |
| 内联关键 CSS | 只含首屏 | 把整站样式内联进 HTML |
| 阻塞脚本 | 无或 `defer` | 同步脚本排在样式表后，双重等待 |

---

## 2. 样式计算：从右往左与失效范围

### 2.1 选择器匹配方向：从最右复合选择器开始

**结论**：浏览器匹配选择器是**从右往左**的：先找最右侧的复合选择器（subject），再沿祖先链向左验证。原因是「一个元素只有一个祖先链，但可能有无数后代」——从右往左能把候选元素收敛到最少。

**机制**：以 `.card .title span` 为例，匹配一个 `<span>` 时：

1. 先判断这个 `span` 是否满足最右的 `span`（标签桶直接命中或快速排除）；
2. 再向上找是否有 `.title` 祖先；
3. 再向上找是否有 `.card` 祖先。

如果从左往右，就要先找所有 `.card`，再遍历它们的全部后代——对每个元素都这样做，成本不可控。Blink 在此之上还有两层加速：

- **规则索引**：`RuleSet` 按 id、class、tag、属性、通配符分桶，匹配时只取「可能命中」的规则，而不是遍历整张样式表。
- **Bloom filter 快筛**：`SelectorFilter` 把祖先链上的 id／class／tag 哈希进一个位图，匹配祖先部分前先查位图；查不到就直接判不匹配，避免沿祖先链逐级走。源码锚点 `third_party/blink/renderer/core/css/selector_filter.h`。

**边界与代价**：从右往左不改变「最坏情况」的量级。真正决定成本的是**候选规则数 × 需要重算的元素数**，以及祖先链的深度。一个 `body div div div div span` 这种深层后代选择器会让「向左验证」变长，但 bloom filter 通常能快速拒绝；反过来，一条 `* { ... }` 会让候选集变大，成本更实在。

**实践/追问**：面试常问「CSS 选择器是从左往右还是从右往左匹配，为什么」。标准答案是「从右往左，因为这样能先缩小候选元素集合」；加分项是补一句「现代引擎还有规则索引与 bloom filter，单纯的选择器嵌套深度很少成为瓶颈」。

### 2.2 失效范围：invalidation set 决定「谁要重算」

**结论**：改一个类名，浏览器不会重算全文档，而是通过**失效集合**（invalidation set）精确标脏「可能受影响的元素」，其余元素复用上一帧的计算样式。**样式性能的大头不是「匹配得多快」，而是「被标脏的元素有多少」。**

**机制**：

1. 解析样式表时，Blink 为每条规则预计算「哪些变化可能让它命中」的失效集合（`core/css/invalidation/`）。
2. 运行时发生变更（改 class、改属性、插删节点），`StyleEngine` 把变更投进失效集合，得到一批需要标脏的元素；被标脏的元素打上 `NeedsStyleRecalc`，其祖先打上 `ChildNeedsStyleRecalc`。
3. `Document::UpdateStyleAndLayoutTree` 只沿这些标记下钻，对脏元素重新做选择器匹配与层叠，产出新的 computed style；没被标脏的子树整棵跳过。

一个具体例子：`.list .item.active { color: red }`。给某个 `.item` 加 `active` 类时，失效集合只需标脏「带 `active` 的元素」以及「其祖先中可能匹配 `.list` 的节点」，而不是整个列表。但如果规则写成 `.list :is(.item, .row) *`，失效集合会大得多——这就是「写得宽」比「写得深」更贵的现代解释。

**边界与代价**：

- 继承属性（`color`、`font-size`、`visibility`）变化会沿子树向下传播样式重算，但不一定触发布局；未继承属性只影响自身。
- CSS 自定义属性默认继承：在根节点改一个被大量组件使用的变量，会让所有使用它的后代重算样式。用 `@property` 注册并设 `inherits: false` 可以把影响限制在声明它的元素上。
- `:has()` 的失效更复杂：子节点的变化可能让祖先的 `:has()` 由真变假，需要额外的失效与缓存机制；在大 DOM 上滥用 `:has()` 是真实的性能风险，而不是都市传说。
- Shadow DOM 的样式作用域天然隔离失效范围，但跨边界的继承属性仍会穿透。

**实践/追问**：优化样式重算的第一动作不是「简化选择器」，而是「缩小变更的影响面」：把主题变量挂在局部容器而不是 `:root`；避免用 `*` 写全局重置后又在高频交互里改它；给独立组件加 `contain: style`（需要时）或 `contain: layout` 切断传播。

### 2.3 「选择器性能是伪问题」的真相

**结论**：这句话对了一半。**微优化选择器写法**（比如把 `.a .b` 改成 `.b`）在绝大多数页面上的收益可以忽略；但**选择器的总量与失效范围**是真实成本，尤其在大 DOM、高频交互、复杂伪类场景下。「伪问题」指的是前者，不是后者。

**机制**：web.dev 给出的最坏情况公式是：

> "the worst case cost of calculating the computed elements style is the number of elements multiplied by the selector count"

注意这是**最坏情况**。现代浏览器用规则索引与失效集合，实际成本更接近「被标脏的元素数 × 候选规则数」。web.dev 引述 Blink 工程师 Rune Lillesveen 的量级观察：样式重算中大约一半时间花在选择器匹配，另一半花在根据匹配结果构造 computed style——这是量级估计而非普适比例。即使选择器匹配为零成本，样式重算也只能快一倍左右，这从侧面说明「选择器写法」不是主要矛盾。

真正有意义的四个杠杆：

| 杠杆 | 说明 | 收益 |
| --- | --- | --- |
| 减少未使用 CSS | 规则少了，候选集与解析成本都降 | 中高，尤其组件库 |
| 缩小失效范围 | 少标脏元素 | 高，高频交互场景 |
| 避免结构性伪类滥用 | `:nth-last-child` 需要兄弟信息，`*` 扩大候选集 | 中 |
| 慎用 `:has()` | 失效与匹配都更复杂 | 视使用密度 |

**边界与代价**：`Selector Stats`（Chromium 116+ 的 Performance 面板功能）能给出每条选择器的匹配尝试次数与耗时，但它只在录制期间采样，热路径外的规则会被低估。不要把它当成「选择器排行榜」去机械优化——先看 Layout／Recalculate Style 的总时长，再决定是否值得动。

**实践/追问**：被问「CSS 选择器性能重要吗」，好的答法是分层：**写法层面不重要**（引擎已优化），**数量与失效范围层面重要**（这是工程问题），**特定选择器（`:has`、结构性伪类、通配符）在特定规模下重要**（这是测量问题）。三句话把「伪问题」与「真问题」分开。

### 2.4 样式重算不等于布局

**结论**：样式重算（Recalculate Style）只更新 computed style；布局（Layout）才计算几何。改颜色只走「样式 + 绘制」，改字号走「样式 + 布局 + 绘制」。把两者混为一谈，就会误以为「所有 CSS 改动都很贵」。

| 改动 | 样式重算 | 布局 | 绘制 | 说明 |
| --- | --- | --- | --- | --- |
| `color`、`background-color` | ✓ | — | ✓ | 只影响像素 |
| `border-radius` | ✓ | — | ✓ | 只影响绘制与裁切，不改变盒子几何 |
| `box-shadow` | ✓ | — | ✓ | 绘制成本随模糊半径与面积增长 |
| `font-size` | ✓ | ✓ | ✓ | 行高与换行都可能变 |
| `width`、`padding`、`margin` | ✓ | ✓ | ✓ | 几何变化，可能连锁影响祖先与兄弟 |
| `display: none → block` | ✓ | ✓ | ✓ | 布局树结构变化 |
| `transform: translateX()` | — | — | — | 已独立成层时只改属性树 |
| `opacity`（已独立成层） | — | — | — | 只改 effect tree |

**边界与代价**：`visibility: hidden` 不触发布局但触发绘制；`display: none` 两者都触发，还会让元素从布局树消失，导致后续兄弟重排。`transform` 看似「只合成」，但它会改变元素的包含块（对 `fixed` 后代）、影响可滚动溢出区域，某些情况下仍会引发滚动条与布局变化——**「transform 永不布局」是过度简化**。

**实践/追问**：调试时先看 Performance 里有没有 `Layout` 事件：只有 `Recalculate Style` 说明改动是「样式级」的；两者都有才是「几何级」的。这决定了你该优化选择器还是优化盒模型。

### 2.5 样式层的现代变量：容器查询与自定义属性

容器查询（`@container`）让样式依赖「容器尺寸」，这带来一类新的失效链：容器尺寸变化 → 查询条件重新求值 → 命中的规则变化 → 子树样式重算。它比媒体查询更局部（只在容器子树内），但**容器本身需要 `container-type` 带来的 containment**，而尺寸变化又可能来自布局——所以「容器查询 + 内容驱动的尺寸」是布局风暴的高发组合（7.4 有案例）。

实践上：

- 用 `container-type: inline-size` 而不是 `size`，避免块轴尺寸被 containment 影响；
- 容器查询尽量作用在「尺寸稳定」的容器上（固定列宽、固定卡片宽度），不要让它依赖内容自适应高度；
- 大量重复组件（列表项、表格单元格）上挂容器查询前，先测一遍滚动与筛选时的 Layout 时长。

---

## 3. Layout：重排、强制同步与 LayoutNG

### 3.1 什么会触发布局

**结论**：任何改变「盒子几何」或「文档流」的改动都会触发布局：宽高、内外边距、边框宽度、定位偏移、字体度量、内容增删、显示类型变化。布局是渲染管线里最贵的主线程阶段之一，因为它的成本通常按**整个文档的布局对象数量**计，而不是只按变化的元素计。

**机制**：布局的输入是「布局树 + 每个节点的 computed style + 包含块约束」，输出是每个盒子的位置与尺寸。触发源可以归成五类：

| 类别 | 例子 | 备注 |
| --- | --- | --- |
| 几何属性 | `width`、`height`、`padding`、`margin`、`border-width`、`top/left` | 最直接 |
| 字体与文本 | `font-size`、`font-family`、`line-height`、`letter-spacing`、`white-space` | 换行与行高变化会连锁 |
| 内容变化 | 文本改动、图片加载、`innerHTML` | 图片未设尺寸时影响最大 |
| DOM 结构 | 插入、删除、移动节点 | 布局树结构变化 |
| 显示类型 | `display`、`position`、`float`、`flex`、`grid-template-*` | 可能改变整棵子树的布局算法 |

**边界与代价**：不是所有几何改动都会「全文档重排」。现代 Blink 会尽量把布局限制在脏子树内（LayoutNG 的约束空间缓存），但祖先尺寸变化、包含块变化、滚动条出现/消失都可能把范围扩大。**「局部布局」是优化目标，不是默认保证。**

**实践/追问**：判断一次改动贵不贵，看它是否改变了「祖先的尺寸约束」。给一个绝对定位、固定尺寸的元素改 `transform` 很便宜；给一个在正常流里的 `div` 改 `width`，可能让它所在的行、容器甚至文档高度都变。

### 3.2 强制同步布局：layout thrashing 的成因与修复

**结论**：在同一帧里「先写样式、再读布局属性」，会迫使浏览器立刻把刚才的写操作落到布局上，才能回答读请求——这叫**强制同步布局**（forced synchronous layout，俗称 forced reflow）。在循环里读写交错，就会把一次布局放大成 N 次布局，即 **layout thrashing**。

**机制**：正常情况下，一帧的顺序是「JS → 样式 → 布局 → 绘制」。JS 执行时读到的是上一帧的布局结果，读操作很便宜。但一旦你在本帧写过样式，浏览器就知道「旧的布局值已经失效」，此时读 `offsetWidth`、`getBoundingClientRect()` 等，只能同步跑一次样式重算与布局，才能返回正确值。

```js
// ❌ 读写交错：每次迭代都强制一次布局
function resizeAll(paragraphs, box) {
  for (const p of paragraphs) {
    p.style.width = box.offsetWidth + 'px'; // 读 → 强制布局；写 → 再次失效
  }
}
```

```js
// ✅ 先批量读，再批量写
function resizeAll(paragraphs, box) {
  const width = box.offsetWidth;           // 只读一次，用上一帧的布局
  for (const p of paragraphs) {
    p.style.width = width + 'px';          // 之后全是写
  }
}
```

**会强制布局的常见 API**（CSSOM View 与相关接口）：

| 类别 | 典型 API |
| --- | --- |
| 元素几何 | `offsetTop/Left/Width/Height`、`clientWidth/Height`、`scrollWidth/Height` |
| 滚动位置 | `scrollTop`、`scrollLeft`（读） |
| 矩形 | `getBoundingClientRect()`、`getClientRects()` |
| 计算样式 | `getComputedStyle()` 读取依赖布局的属性（如 `width`） |
| 其他 | `offsetParent`、`elementFromPoint()`、`scrollIntoView()`、`focus()` |

注意两个细节：**在没写过样式的帧里读这些属性是便宜的**（直接用缓存的布局）；`getComputedStyle().color` 只强制样式重算，`getComputedStyle().width` 才强制布局——因为 `width` 要解析成使用值。

**边界与代价**：

- 单次强制布局不致命，致命的是「每帧多次」。一个 1000 行的循环里交错读写，就是 1000 次布局。
- `ResizeObserver` 回调发生在布局之后、绘制之前；在回调里再写尺寸会触发「ResizeObserver loop」错误，正确做法是 `requestAnimationFrame` 里再写。
- 用 `requestAnimationFrame` 把读写分到不同回调并**不自动解决问题**——如果读回调在写回调之后，仍然会强制布局。正确顺序是「同一帧内先读后写」。

**实践/追问**：可以写一个最小的批处理调度器：

```js
const reads = [];
const writes = [];
let scheduled = false;

export function measure(fn) { reads.push(fn); schedule(); }
export function mutate(fn) { writes.push(fn); schedule(); }

function schedule() {
  if (scheduled) return;
  scheduled = true;
  requestAnimationFrame(() => {
    scheduled = false;
    const r = reads.splice(0);
    const w = writes.splice(0);
    r.forEach(fn => fn());   // 先读
    w.forEach(fn => fn());   // 后写
  });
}
```

FastDOM 这类库做的就是同一件事。框架层面，React 的提交阶段也会批量写 DOM，但业务代码在 `useLayoutEffect` 里「写一半读一半」仍会造成同样的问题。

### 3.3 布局范围：包含块与「局部布局」

**结论**：布局的传播方向是「子变可能影响父」：子元素尺寸变化会向上冒泡，因为父元素要重新计算自己的尺寸与兄弟位置。**包含块**（containing block）决定绝对/固定定位元素的参照系，也决定布局约束从哪来；`contain: layout` 与 `content-visibility` 则显式切断这种传播。

**机制**：

- 正常流里，块级父元素的高度由子元素决定（除非显式设高），所以子变父必变；
- 绝对定位元素的包含块是最近的「定位祖先」，固定定位的包含块通常是视口（除非祖先有 `transform`、`filter`、`will-change: transform` 等）；
- 浮动、`inline-block`、flex/grid 项目都有各自的尺寸协商过程，一次布局可能包含多轮「固有尺寸（intrinsic size）→ 分配 → 再测量」。

因此「局部布局」需要两个条件：**子树的外部约束不变**（包含块尺寸、可用空间不变），且**子树的变化不外溢**（不影响父尺寸、不影响兄弟）。`contain: layout` 通过「让内部布局与外部隔离」来满足后者；`content-visibility: auto` 在离屏时进一步跳过前者。

**边界与代价**：`contain: layout` 会让元素成为新的包含块、层叠上下文与独立格式化上下文（BFC）——这会影响 `position: fixed` 后代的定位参照，也会改变外边距折叠行为。它不是「免费的加速开关」，而是「用布局语义换性能」。

**实践/追问**：给长列表的每一项加 `contain: layout paint` 是常见优化，但要确认项内没有需要溢出到项外的元素（下拉菜单、tooltip、阴影），否则会被裁切或定位错乱。

### 3.4 LayoutNG：不可变片段树与约束空间缓存

**结论**：LayoutNG 是 Blink 布局引擎的重写（按 Chromium RenderingNG 文档的时间线：2019 年块级流、2020 年 flex 与编辑、2021 年覆盖其余算法），核心变化是**布局结果不可变**：每次布局产出 fragment 树，节点是 `NGLayoutResult`／`NGPhysicalBoxFragment`，用「约束空间」（`NGConstraintSpace`）作为缓存键。不可变带来可缓存、可复用，也让碎片化（分栏、分页、溢出）第一次有了统一模型。

**机制**：

- 旧布局引擎的布局对象是可变的，布局过程中不断改自身状态，导致「重入」和「缓存」都很难做对；
- LayoutNG 把布局函数写成「输入约束空间 + 节点 → 输出 fragment」的纯函数式过程，结果可以被缓存与复用；
- 当子树的约束空间未变、输入未变时，可以直接复用上次的 `NGLayoutResult`，这是「局部布局」的实现基础；
- 碎片化（fragmentation）是一等公民：一个盒子可以跨列、跨页被切成多个 fragment，分栏与打印布局不再靠特判。

源码锚点（以 2026-11 的 Chromium main 为参考，路径可能随重构调整）：

- `third_party/blink/renderer/core/layout/ng/ng_layout_result.h`
- `third_party/blink/renderer/core/layout/ng/ng_physical_box_fragment.h`
- `third_party/blink/renderer/core/layout/ng/ng_constraint_space.h`
- 布局入口：`third_party/blink/renderer/core/layout/layout_object.cc` 的 `LayoutObject::UpdateLayout`，以及 `core/dom/document.cc` 的 `Document::UpdateStyleAndLayout`

**边界与代价**：不可变意味着「每次布局新建一批对象」，内存与 GC 压力比可变树高；约束空间一旦变化（父尺寸变、可用空间变、字体变），缓存整体失效，仍会退化成大范围布局。LayoutNG 提升的是「可预测性与正确性」，不是「布局变成了 O(1)」。

**实践/追问**：面试里不必背 fragment 类的名字，但要说清三件事：布局结果不可变、约束空间是缓存键、碎片化是内建模型。这三点能自然解释「为什么 `contain: layout` 能局部化布局」「为什么分栏布局的失效范围很大」。

### 3.5 布局成本的量级：什么让布局变慢

| 因素 | 影响 | 说明 |
| --- | --- | --- |
| DOM 节点数 | 线性上升 | 布局对象越多，遍历与约束求解越久 |
| 表格 | 显著上升 | 表格需要两遍布局（先算列宽，再排内容） |
| `auto` 尺寸的 flex/grid | 上升 | 固有尺寸计算可能多轮 |
| 字体加载 | 一次性尖峰 | 字体到达后整段文本重排 |
| 深层嵌套 + 百分比尺寸 | 上升 | 约束需要逐层解析 |
| 浮动与多列 | 上升 | 需要额外的换行/分栏计算 |

**边界与代价**：这些因素不是「越少越好」的绝对值——表格的语义、flex 的灵活性都有价值。优化顺序应该是：先减少**不必要的布局次数**（3.2），再减少**布局对象的数量**（虚拟列表、`content-visibility`），最后才考虑替换布局模型。

**实践/追问**：大表格的性能问题往往不在「表格本身慢」，而在「每行都触发布局 + 每行都读写交错」。`table-layout: fixed` 能消掉第一遍列宽计算，但会牺牲内容自适应；这是一个典型的「用语义换性能」的取舍。

---

## 4. Paint 与 Composite：重绘、图层与合成

### 4.1 属性 → 阶段：完整对照与它的前提

**结论**：属性触发的阶段不是由属性名单独决定的，而是由「这个属性改变了什么」决定：改像素 → Paint；改几何 → Layout + Paint；改图层属性 → Composite。下表是常见属性的默认行为，**每一行都隐含「元素已经独立成层」或「没有独立成层」的前提**。

| 属性／操作 | Style | Layout | Paint | Composite | 前提与例外 |
| --- | --- | --- | --- | --- | --- |
| `color`、`background-color`、`border-color` | ✓ | — | ✓ | — | 纯像素变化 |
| `background-image`（尺寸不变） | ✓ | — | ✓ | — | 图片解码可能异步 |
| `border-radius` | ✓ | — | ✓ | — | 只影响绘制与裁切；若引发 `overflow` 裁切范围变化，仍是绘制层 |
| `box-shadow`、`text-shadow` | ✓ | — | ✓ | — | 模糊半径越大，栅格化越贵 |
| `outline`、`text-decoration` | ✓ | — | ✓ | — | `outline-offset` 不影响布局 |
| `visibility` | ✓ | — | ✓ | — | 仍占据布局空间 |
| `opacity`（未成层） | ✓ | — | ✓ | — | 子树先合成到离屏缓冲再混合 |
| `opacity`（已成层／动画中） | — | — | — | ✓ | 只改 effect tree |
| `transform: translate／scale／rotate` | — | — | — | ✓ | 已成层时；未成层可能触发栅格化 |
| `filter` | — | — | 重新栅格化 | ✓／△ | 模糊半径变化通常要重新栅格化该层 |
| `backdrop-filter` | — | — | 读取背景并模糊 | ✓／△ | 滚动时背景每帧变，成本高 |
| `width`、`height`、`padding`、`margin` | ✓ | ✓ | ✓ | — | 几何变化 |
| `border-width` | ✓ | ✓ | ✓ | — | 改变盒子尺寸 |
| `top／left／right／bottom`（定位元素） | ✓ | ✓ | ✓ | — | 偏移参与布局 |
| `font-size`、`font-family`、`line-height` | ✓ | ✓ | ✓ | — | 文本度量变化 |
| `letter-spacing`、`word-spacing` | ✓ | ✓ | ✓ | — | 影响换行 |
| `display`、`position`、`float` | ✓ | ✓ | ✓ | — | 布局树结构变化 |
| `flex-*`、`grid-template-*`、`gap` | ✓ | ✓ | ✓ | — | 布局算法变化 |
| 文本内容变化 | ✓ | ✓ | ✓ | — | 重新换行 |
| DOM 插入／删除 | ✓ | ✓ | ✓ | — | 布局树变化 |
| class 变化 | ✓ | 视声明 | 视声明 | 视声明 | 只有命中的声明才触发后续阶段 |
| 自定义属性变化 | ✓（继承时向下） | 视使用处 | 视使用处 | 视使用处 | 用 `@property` 限制继承 |
| 滚动（composited scroller） | — | — | — | ✓ | 只改 scroll tree |
| 滚动（非 composited） | — | △ | ✓ | — | 回主线程，成本高 |

> 读表约定：**Style 列的「—」指「没有大范围重新匹配规则」**。严格来说，任何内联样式或类名改动都会让该元素自身重算一次样式，但单个元素的一次重算是廉价的；表中关心的是「是否引发后续昂贵阶段」。

**机制**：Paint 的产物是 display list——一串「画什么、画在哪、用什么」的指令，按绘制块（paint chunk）组织。合成层（composited layer）持有自己的 display list 与瓦片。改一个「只绘制」的属性，只会让所在绘制块重新记录，并让对应瓦片失效重栅格化；改 `transform`／`opacity` 则只更新属性树，连 display list 都不重录。

**边界与代价**：

- 「只 Paint」不等于「便宜」。给 500 行的列表每行加 `box-shadow: 0 8px 24px`，滚动时每帧都要重栅格化大片阴影，成本可能超过一次布局。
- `border-radius` 本身不布局，但圆角 + `overflow: hidden` 会让子树被裁切，子树内容变化时要重新裁切与合成。
- `filter` 的「合成」是条件性的：Chromium 可以把滤镜放在 effect tree 上参与合成，但模糊半径变化通常意味着重新栅格化图层内容，不能当作免费的 transform。
- `transform` 在未成层时可能触发「重新栅格化」而不是「合成」，尤其是大面积元素；是否成层以 DevTools 的 Layers 面板为准。

**实践/追问**：回答「哪些属性只触发重绘」时，给出 `color`、`background-color`、`box-shadow`、`border-radius` 即可，但一定补一句「前提是不改变几何；而且重绘成本与绘制面积、模糊半径成正比」。

### 4.2 Paint 的成本模型：面积 × 复杂度 × 失效范围

**结论**：Paint 的成本 ≈ **失效区域面积 × 每个像素的绘制复杂度 × 需要重录的绘制块数量**。它不是「改一个属性就重画整页」，但也不是「只画那个元素」——失效会扩展到受影响的绘制块与瓦片。

**机制**：

- Chromium 会把绘制内容切成瓦片（约 256×256 的量级，随平台/实现变化），只栅格化可见与预取范围内的瓦片；
- 一个元素的绘制失效会标记其 paint chunk 失效，重录该 chunk 的 display list，并让覆盖它的瓦片重新栅格化；
- 绘制复杂度由操作类型决定：纯色填充最便宜，渐变次之，文本有字形缓存，阴影与模糊需要离屏缓冲与多次采样，`backdrop-filter` 还要读取背后的像素。

**边界与代价**：

- 大面积 `box-shadow` 的模糊是「面积 × 半径」量级的采样成本；把阴影放在滚动容器的每一项上，等于每帧都在做大面积模糊。
- `filter: blur()` 先离屏渲染再模糊，元素越大越贵；`backdrop-filter` 更贵，因为它要在每帧读取并模糊背后的内容。
- 文本绘制通常有 glyph atlas 缓存，但字体切换、字号变化会让缓存失效，出现一次性尖峰。
- 大面积半透明层叠、`mix-blend-mode`、`mask` 都会增加合成与栅格化成本。

**实践/追问**：优化绘制的顺序是「减少失效面积 → 降低单像素复杂度 → 减少重绘频率」。用 Rendering 面板的 Paint flashing 看「哪些区域在闪」，比凭感觉猜有效得多。

### 4.3 图层：创建条件、属性树与内存账

**结论**：合成层是「可以独立变换、独立栅格化、独立合成」的位图单元。创建图层的收益是「动画与滚动不必回主线程重绘」，代价是**显存与合成开销**。图层的判断标准不是「越多越好」，而是「这个元素是否真的需要独立变换」。

**机制**：Chromium 判断一个绘制层是否提升为合成层，依据一组可枚举的合成原因（compositing reasons），DevTools 的 Layers 面板会直接展示「为什么这一层被创建」。常见来源：

| 触发条件 | 结果 | 说明 |
| --- | --- | --- |
| 3D transform：`translateZ(0)`、`rotate3d()`、`perspective` | 提升 | 最老的「强制 GPU 加速」手法 |
| `will-change: transform／opacity／filter` | 提前提升 | 规范只说是「渲染提示」，具体提升由引擎决定 |
| 正在进行的 transform／opacity／filter 动画 | 动画期间提升 | 动画结束可能撤销 |
| `<video>`、`<canvas>`、`<iframe>`、`<embed>` | 提升 | 媒体内容需要独立合成 |
| `position: fixed` | 视场景而定 | 历史上常被提升，现代实现按需；以 Layers 面板为准 |
| `filter`、`backdrop-filter` | 通常提升 | 需要离屏缓冲与背景读取 |
| `opacity < 1`（静态） | 不一定 | 建立层叠上下文；是否成层取决于重叠与动画 |
| `isolation: isolate` | 否 | 只建立层叠上下文，用于隔离混合模式 |
| `contain: paint`、`content-visibility` | 视场景而定 | 建立裁切与隔离，部分场景会成层 |
| 与已合成层重叠（overlap） | 可能被 squashing 或提升 | 层爆炸的常见来源之一 |

**内存账**：一个图层的基础纹理成本约为：

```text
内存 ≈ 宽(CSS px) × 高(CSS px) × DPR² × 4 字节
```

例：375×812 的整屏图层，在 DPR = 3 的设备上：

```text
1125 × 2436 × 4 ≈ 10.96 MB
```

十个这样的图层就是 110 MB 左右。移动端 GPU 与进程内存都紧张，层爆炸的后果不是「慢一点」，而是掉帧、上下文丢失甚至崩溃。大图层不一定整层分配（栅格化按瓦片进行），但 `will-change` 常让图层长期保留，实际占用仍然可观。

**边界与代价**：

- 图层让「移动/淡入淡出」变便宜，但让「首次出现」变贵：要多一次纹理分配与上传。
- 图层会改变绘制顺序与混合语义：提升后的元素在合成阶段按层叠顺序合成，`z-index` 与 `opacity` 的交互要以层叠上下文为准。
- 重叠的合成层可能触发额外的 render surface 与离屏缓冲，层数多时合成线程每帧要遍历与合成更多层。

**实践/追问**：判断「该不该加层」用三个问题：它是否每帧都在动？它是否大到值得独立栅格化？它是否与大量内容重叠？三个都「是」才考虑；只是「想让它快一点」就加 `translateZ(0)`，通常是在给未来的自己挖内存坑。

### 4.4 层爆炸：症状、成因与治理

**结论**：层爆炸是「页面上有几百个合成层」的状态。症状是滚动与动画时的合成时间飙升、内存占用高、低端机掉帧甚至崩溃；成因几乎总是「批量给元素加 `will-change`／`translateZ(0)`」或「每个列表项都有 `filter`／`backdrop-filter`」。

**机制**：合成线程每帧要为每个可见层计算变换、裁切、混合，并合成到最终帧；层数越多，合成与绘制的固定开销越大。层还会各自持有瓦片，内存随层数线性增长。移动端的 GPU 内存是共享的，层爆炸首先表现为「滚动时白块、掉帧」，随后可能是「页面崩溃」。

**边界与代价**：不是所有「多」都是爆炸。几十个层在桌面端通常没问题；问题出在「数百个」以及「每个层都很大」。DevTools 的 Layers 面板会给出层数与内存估算，这是判断依据，不是猜。

**实践/追问**：治理顺序：删掉无意义的 `translateZ(0)` 与全站 `will-change`；把 `filter`／`backdrop-filter` 从列表项移到容器或浮层；用 `isolation: isolate` 代替不必要的成层；对确实需要动画的元素，用「动画期间加、结束移除」的 `will-change` 生命周期（4.5）。

### 4.5 will-change：正确用法与它的账单

**结论**：`will-change` 是「告诉浏览器我马上要变」的提示，不是「让元素变快」的开关。正确用法是**提前一点声明、用完就撤、只给真正会变的少数元素**；滥用会让浏览器长期保留优化资源，反而更慢。

**机制**：浏览器看到 `will-change: transform`，可能提前把元素提升为合成层、预分配纹理、准备属性树节点。这样真正开始动画时不必临时建层，避免「动画第一帧卡一下」。但优化一旦建立，就要占内存；写在样式表里意味着「永久保留」。

```js
// ✅ 交互前声明，动画结束后撤销
const el = document.querySelector('.card');

el.addEventListener('pointerenter', () => {
  el.style.willChange = 'transform';
});

el.addEventListener('transitionend', () => {
  el.style.willChange = 'auto';
});
```

**边界与代价**：

- **副作用一：提前创建层叠上下文**。MDN 明确指出，`will-change` 使用会创建层叠上下文的属性值（如 `opacity`）时，层叠上下文会**提前**创建——这可能改变 `z-index` 的表现。
- **副作用二：提前创建包含块**。CSS Will Change 规范要求：如果某个属性的非初始值会让元素成为绝对/固定定位后代的包含块，那么在 `will-change` 中声明该属性也会产生同样效果。`will-change: transform` 因此可能改变 `position: fixed` 后代的定位参照。
- **副作用三：大区域会被整体提升为大层**。`will-change` 声明在元素上，效果是把该元素（连同其合成内容）提前提升或保留为一个合成层；对 `<body>` 或大区域使用，会让整块区域进入合成层、按整块面积占用纹理内存，而不是「每个后代各自获得优化」。MDN 因此明确提醒不要给大区域（尤其 `<body>`）设非 `auto` 值，也不要用 `* { will-change: ... }` 批量声明。
- **副作用四：长期占用**。写在样式表里的 `will-change` 会让优化「一直待命」，内存长期不释放。
- **不要写在 `@keyframes` 里**：MDN 明确说动画属性本身已被当作「已声明 will-change」，写在关键帧里没有意义。

**实践/追问**：面试常问「`will-change` 有什么坑」。答出「提前建层叠上下文/包含块」「大区域会整体提升为大层」「不能滥用、要动态开关」「规范只是提示，是否成层由引擎决定」四点，比背「提升性能」有价值得多。

### 4.6 合成动画与主线程动画：同一段 CSS，两种命运

**结论**：一段 CSS 动画是否跑在合成线程，取决于三件事：**只动可合成属性、元素在独立层上、没有主线程依赖**。满足时，主线程再忙动画也能继续；不满足时，动画每帧都要回主线程算样式/布局/绘制，长任务一来就卡。

| 维度 | 合成线程动画 | 主线程动画 |
| --- | --- | --- |
| 典型属性 | `transform`、`opacity`（部分场景含 `filter`） | `width`、`height`、`top`、`box-shadow` |
| 每帧谁工作 | 合成线程插值属性树 | 主线程样式/布局/绘制 + 提交 |
| 主线程长任务影响 | 通常不受影响（只要不需新内容） | 直接掉帧 |
| 失败模式 | 栅格化跟不上 → 白块 | 长任务 → 卡顿 |
| 调试 | Compositor／Frames 轨道 | Main 轨道上的 Layout／Paint |

**机制**：合成动画的本质是「动画值只影响属性树」。滚动驱动动画（scroll-driven animations）在 Chromium 中也可以走合成路径，因为它同样只依赖滚动偏移这一属性树输入。反之，JS 每帧 `el.style.left = ...` 会让每一帧都产生样式失效与提交，动画自然退回主线程。

**边界与代价**：

- 合成动画不是「绝对不掉帧」：提交与栅格化跟不上、层被频繁重建、动画结束时需要主线程回收，都会造成卡顿。
- 百分比 `transform` 依赖元素自身尺寸；如果尺寸每帧都在变，动画就无法稳定合成。
- 动画期间如果同时改了会触发布局的属性（哪怕在另一条规则里），合成路径会被打断。

**实践/追问**：回答「为什么 transform 动画比 left 动画流畅」时，讲清「left 改布局 → 每帧 Layout + Paint + Commit；transform 只改属性树 → 合成线程插值」这条链路，再补一句「前提是元素已成层且没有主线程依赖」，就是完整答案。

---

## 5. contain 与 content-visibility：跳过渲染的边界

### 5.1 contain 的五个值：语义与副作用

**结论**：`contain` 是「告诉浏览器这个元素的内部与外部互不影响」的显式声明。它把「隔离」从浏览器的启发式优化变成开发者的契约，因此能换来更可预测的局部布局与局部绘制；代价是它会带来包含块、层叠上下文、裁切，以及 `layout` containment 带来的独立格式化上下文等真实语义变化。

| 值 | 语义 | 主要副作用 |
| --- | --- | --- |
| `size` | 尺寸计算忽略内容（双向） | 元素像空盒子一样定尺寸；不显式给尺寸会塌成 0 |
| `inline-size` | 仅行内方向忽略内容 | 常用于容器查询与横向组件 |
| `layout` | 内部布局与外部隔离 | 建立包含块（含 fixed 后代）、层叠上下文、独立格式化上下文（BFC） |
| `style` | 计数器、引号等作用域隔离 | 性能影响小，主要影响计数与引号 |
| `paint` | 后代裁切到 overflow clip edge | 溢出内容被裁切（默认裁到 padding-box）；建立包含块与层叠上下文；不建立独立格式化上下文（那是 `layout` 的职责） |
| `strict` | `size layout paint style` | 全套隔离，坑最多 |
| `content` | `layout paint style`（**不含 size**） | 名字有误导性，最常用 |

**机制**：`layout` containment 让元素内部的布局计算不依赖外部，也不把内部变化传播出去；`paint` containment 让后代的绘制被裁切在元素边界内，因此元素离屏时可以整棵跳过绘制；`size` containment 让元素尺寸与内容无关，浏览器不必为了定尺寸去布局子树——这正是 `content-visibility: auto` 能「跳过离屏内容布局」的基础。

**边界与代价**：

- `contain: paint` 会裁切**所有**溢出内容，包括阴影、下拉菜单、tooltip、粘性定位元素；给卡片加它之前要确认没有「故意溢出」的设计。
- `contain: layout` 让元素成为 `position: fixed` 后代的包含块，可能把原本相对视口定位的元素「困」在卡片里。
- `contain: style` 会让计数器在元素内重新开始，影响 `counter-reset` 的语义。
- 这些副作用不是「浏览器 bug」，而是规范定义的隔离语义；用之前要确认隔离是你想要的。

**实践/追问**：常见的安全组合是 `contain: layout paint`（隔离布局与绘制，不动尺寸），或者 `contain: content`（再加样式隔离）。`contain: strict` 只在「元素尺寸完全由外部给定」时才安全。

### 5.2 `contain: size` 的坑：塌成 0 的高度

**结论**：`contain: size` 让元素的尺寸计算「当作没有内容」，所以如果元素本身没有显式高度，它就会塌成 0——滚动条跳动、内容被压扁、布局错乱都由此而来。正确做法是配合 `contain-intrinsic-size` 给出占位尺寸。

```css
/* ❌ 高度塌成 0 */
.card { contain: size; }

/* ✅ 给出占位高度 */
.card {
  contain: size;
  contain-intrinsic-size: 300px;   /* 宽高都按 300px 估算，或用 auto 300px */
}
```

**边界与代价**：占位尺寸只是「估算」，真实内容渲染后尺寸会变；如果估算偏差大，滚动条会跳、`scroll anchoring` 会介入调整，用户看到的是「滚动位置莫名变化」。`contain-intrinsic-size: auto 300px` 的 `auto` 关键字会让浏览器记住上次渲染的真实尺寸，下次离屏时用真实值而不是 300px，能显著减少跳动——这是 `content-visibility` 场景的标准写法。

### 5.3 `content-visibility: auto`：跳过离屏子树的渲染

**结论**：`content-visibility: auto` 让「离屏且与用户无关」的子树跳过样式、布局、绘制，只保留一个占位尺寸；元素接近视口时再按需渲染。它是长页面首屏与长列表滚动最有效的 CSS 级优化之一，但它的收益与坑都来自同一个事实：**跳过的是渲染，不是文档本身**。

**机制**：

1. `auto` 总是给元素加上 `layout`、`style`、`paint` containment；
2. 当元素「与用户无关」（离屏、无焦点、无选区、不在 top layer 等）时，再额外加上 `size` containment，并跳过子树的样式、布局、绘制与命中测试；
3. 元素接近视口时，撤销 `size` containment，恢复渲染；
4. `contain-intrinsic-size` 提供占位尺寸；`auto` 关键字让浏览器记住上次的真实尺寸；
5. `contentvisibilityautostatechange` 事件在「开始/停止跳过渲染」时触发，可用于暂停 canvas 绘制等。

```css
.long-page section {
  content-visibility: auto;
  contain-intrinsic-size: auto 600px;   /* 首次按 600px 占位，之后记住真实高度 */
}
```

**边界与代价**：

- **占位尺寸不准**会导致滚动条长度跳变、滚动位置漂移；`auto` 关键字能缓解，但不能消除首次估算误差。
- **`paint` containment 会裁切溢出**：section 内如果有多列布局、负边距、绝对定位到外面的装饰，可能被裁掉。
- **测量 API 会强制渲染**：对跳过子树调用 `getBoundingClientRect()`、`offsetHeight` 等，会迫使浏览器先渲染它；在滚动回调里对整个列表做测量，会把「跳过」变成「全部渲染」。
- **查找（find-in-page）会强制布局命中的子树**：规范要求 `auto` 的内容可被查找，这意味着 Ctrl+F 命中大量离屏 section 时，浏览器要逐个渲染它们，可能出现查找卡顿。
- **滚动锚定（scroll anchoring）**：占位尺寸与真实尺寸差异大时，浏览器会调整滚动位置以保持视觉稳定，表现为「滚动位置自己跳」。必要时用 `overflow-anchor: none` 关闭，但要先确认没有更好的占位方案。

**实践/追问**：`content-visibility` 最适合「结构一致、高度可估、数量多」的长页面 section 或列表分组；不适合「首屏可见」「高度依赖内容且差异极大」「内部有大量溢出装饰」的区域。

### 5.4 无障碍与查找：规范怎么说，实现怎么做

**结论**：按规范与 MDN 的表述，`content-visibility: auto` 跳过的内容**仍然保留在 DOM 与无障碍树中**，仍然可以被 find-in-page 找到、被 Tab 聚焦、被选中；`content-visibility: hidden` 则相反——跳过的内容「不可被查找、不可聚焦、不可选中」，效果接近 `display: none`，但保留渲染状态。这是 `auto` 与 `hidden` 最关键的语义差异。

| 行为 | `visible` | `auto`（离屏时） | `hidden` |
| --- | --- | --- | --- |
| 布局/绘制 | 正常 | 跳过 | 跳过 |
| DOM 中存在 | 是 | 是 | 是 |
| 无障碍树 | 在 | 在（规范要求） | 不在（类似 `display:none`） |
| find-in-page | 可查 | 可查（可能需要强制渲染） | 不可查 |
| Tab 聚焦 | 可 | 可 | 不可 |
| 选区 | 可 | 可 | 不可 |

**一个容易被忽略的坑**：MDN 指出，由于离屏内容的样式没有被渲染，**在跳过子树里用 `display: none` 或 `visibility: hidden` 隐藏的元素，仍可能出现在无障碍树里**——浏览器没有计算样式，就不知道它被隐藏了。如果这些元素不该被读屏器读到，需要额外加 `aria-hidden="true"`。

**边界与代价**：规范要求与实现细节可能随版本变化；「可查找」是有代价的（强制渲染），所以「无障碍友好」不等于「零成本」。做无障碍验收时，用 DevTools 的 Accessibility 面板核对目标版本的实际行为，而不是只看规范文字。

**实践/追问**：面试问「content-visibility 会不会影响 SEO/无障碍」，标准答法是：`auto` 的内容在 DOM 与无障碍树中，规范要求可查找可聚焦，因此对 SEO 与读屏器基本友好；`hidden` 才是「逻辑上移除」，不可查找不可聚焦。再补一句「离屏 `display:none` 仍可能出现在无障碍树」的细节，能体现真的读过规范。

### 5.5 什么时候不该用 contain／content-visibility

| 场景 | 不建议 | 原因 |
| --- | --- | --- |
| 首屏可见区域 | `content-visibility: auto` | 省不了工作，反而多一层 containment |
| 高度变化极大的内容 | 固定 `contain-intrinsic-size` | 占位误差导致滚动跳动 |
| 需要溢出到父级的元素 | `contain: paint` | 会被裁切 |
| 依赖视口定位的 `fixed` 后代 | `contain: layout` | 包含块改变，定位错乱 |
| 高频测量 | `content-visibility: auto` | 测量强制渲染，收益归零 |
| 需要精确 find-in-page 体验 | 大量 `auto` 区块 | 查找时批量强制渲染可能卡顿 |

---

## 6. 动画性能：把每帧成本压到合成线程

### 6.1 只动 transform／opacity：不是教条，是成本模型

**结论**：`transform` 与 `opacity` 是仅有的两个「可以只由合成线程处理」的属性（web.dev 的原话是 "Today there are only two properties for which that is true - transforms and opacity"）。动它们不触发布局与绘制，只改属性树；动 `top/left/width/height` 则每帧都要布局与绘制。

**机制**：`transform` 改变元素的变换矩阵，`opacity` 改变 effect tree 上的透明度；两者都不改变盒子几何与绘制内容。合成线程拿到新的属性树后，直接用已有的瓦片重新合成，不需要主线程参与。

**边界与代价**：

- 前提是元素在独立层上；没有层时，浏览器可能在动画开始时临时提升，也可能走主线程路径。
- `transform` 会创建包含块、影响可滚动溢出区域；在 `position: fixed` 的祖先上动 transform，会改变后代的定位参照。
- `opacity` 小于 1 会建立层叠上下文；对大面积元素做透明度动画，合成成本与面积成正比。
- 「只动 transform」不代表「一定流畅」：如果同时有 JS 每帧改样式、有大量层、栅格化跟不上，仍会掉帧。

**实践/追问**：把「动画属性选择」讲成成本模型而不是口诀：布局属性每帧触发 Layout + Paint + Commit；transform/opacity 只触发 Composite；`filter` 介于两者之间（可能重新栅格化）。这样遇到「必须动 width」的场景，你会自然想到 FLIP 而不是硬扛。

### 6.2 一个可测量的最小对比：`left` vs `transform`

下面这段代码把同一个运动拆成两条轨道，用 Chrome DevTools 的 Performance 面板录 5 秒即可看到差异。

```html
<style>
  .track { position: relative; width: 600px; height: 40px; margin: 24px 0; background: #f1f5f9; }
  .ball { position: absolute; top: 0; width: 40px; height: 40px; border-radius: 50%; background: #3b82f6; }

  /* A：动 left —— 每帧布局 + 绘制 */
  .a .ball { animation: move-left 2s linear infinite alternate; }
  @keyframes move-left {
    from { left: 0; }
    to   { left: 560px; }
  }

  /* B：动 transform —— 每帧只合成 */
  .b .ball { animation: move-transform 2s linear infinite alternate; }
  @keyframes move-transform {
    from { transform: translateX(0); }
    to   { transform: translateX(560px); }
  }
</style>

<div class="track a"><div class="ball"></div></div>
<div class="track b"><div class="ball"></div></div>
```

录制后的预期观察：

| 观察点 | A（`left`） | B（`transform`） |
| --- | --- | --- |
| Main 轨道 | 每帧都有 `Layout`、`Paint`、`Commit` | 只在开始/结束时偶发 |
| Compositor／Frames | 合成帧稳定，但受主线程提交牵制 | 动画期间持续稳定 |
| 长任务干扰 | 主线程一忙就掉帧 | 主线程忙也继续动 |
| Rendering → Paint flashing | 球所在区域持续闪烁 | 基本不闪 |

**边界**：如果 B 的元素没有成层（例如被 `overflow: hidden` 的复杂祖先裁切、或被大量内容覆盖），浏览器可能仍走主线程路径；用 Rendering 面板的 Layer borders 与 Layers 面板确认「它到底有没有独立层」，再下结论。

**实践/追问**：这个对比也是面试的「可复现证据」。能说出「我怎么用 Performance 面板证明」比背「transform 更流畅」更有说服力。

### 6.3 FLIP：必须动布局时，把成本压成一次

**结论**：当动画的终点必须通过布局变化实现（列表重排、卡片展开、位置互换），用 FLIP（First-Last-Invert-Play）把「布局变化」转成「一次布局 + 一次 transform 动画」。代价是**一次同步布局**，收益是**后续每帧只合成**。

**机制**：

1. **First**：动画前读一次 `getBoundingClientRect()`；
2. **Last**：执行会改变布局的操作（改 class、换位置、改尺寸），再读一次；
3. **Invert**：用 `transform: translate(...) scale(...)` 把元素「瞬移」回旧位置；
4. **Play**：对 transform 做动画，从「反向变换」过渡到 `none`。

```js
function flip(el, mutate) {
  const first = el.getBoundingClientRect();   // First
  mutate();                                   // 改布局（只此一次）
  const last = el.getBoundingClientRect();    // Last

  const dx = first.left - last.left;
  const dy = first.top - last.top;
  const sx = first.width / last.width;
  const sy = first.height / last.height;

  el.animate(
    [
      { transformOrigin: 'top left', transform: `translate(${dx}px, ${dy}px) scale(${sx}, ${sy})` },
      { transformOrigin: 'top left', transform: 'none' },
    ],
    { duration: 250, easing: 'cubic-bezier(.2, .8, .2, 1)' }
  );
}
```

**边界与代价**：

- `mutate()` 后立即读 `last` 会强制一次布局——这是 FLIP 的固有成本，但只发生一次，不是每帧。
- 如果 `mutate()` 改变了祖先尺寸，这次布局可能很大；FLIP 不消除布局，只消除「每帧布局」。
- `scale` 会让内容变形（文字被拉伸），需要额外的反向缩放或改用 `translate + width/height` 的混合方案。
- 动画期间元素的布局位置已经是终点，命中测试与滚动位置以终点为准，可能出现「看起来在动、点击已到终点」的错位。

**实践/追问**：FLIP 是「用一次布局换 N 帧合成」的经典交易。面试里能说清「哪一次布局不可避免、为什么后续帧变便宜」，比背缩写有意义。

### 6.4 rAF、长任务与批处理

**结论**：动画卡顿的主因往往不是 CSS，而是主线程被长任务占住。`requestAnimationFrame` 把「读—写」集中在帧开始；把长任务拆小、主动让出主线程，才能让合成动画与输入响应都有机会执行。

**机制**：

- `requestAnimationFrame` 回调在「样式/布局之前」执行，适合集中做 DOM 写入；
- 一次任务超过 50ms 即「长任务」，会推迟输入处理与渲染，直接影响 INP；
- `scheduler.yield()`（Chromium 129+）可以主动让出主线程，让输入与渲染先跑，再以较高优先级继续剩余工作；不支持时用 `setTimeout(0)` 或 `MessageChannel` 兜底。

```js
async function processInChunks(items, work) {
  for (let i = 0; i < items.length; i += 50) {
    const slice = items.slice(i, i + 50);
    slice.forEach(work);
    if (i + 50 < items.length) {
      if (globalThis.scheduler?.yield) {
        await scheduler.yield();      // 让输入/渲染先跑
      } else {
        await new Promise(r => setTimeout(r, 0));
      }
    }
  }
}
```

**边界与代价**：拆分任务会增加总耗时与调度开销；`scheduler.yield()` 不是所有浏览器都支持；过度拆分会让「一帧内完成」的工作变成多帧，可能造成视觉上的分步渲染。

**实践/追问**：回答「怎么优化动画掉帧」时，先分清「合成线程掉帧」与「主线程长任务」：前者看层与栅格化，后者看 JS 与样式/布局。两者的药方不同，混着开药只会空转。

### 6.5 合成动画成立的条件（再强调一次）

| 条件 | 不满足时会发生什么 |
| --- | --- |
| 只涉及可合成属性 | 动画每帧回主线程做样式/布局/绘制 |
| 元素在独立合成层上 | 浏览器可能临时提升，也可能走主线程 |
| 动画值不依赖会变的布局结果 | 例如百分比 transform 依赖每帧变化的尺寸 |
| 没有每帧 JS 改样式 | 每次 `style` 写入都产生提交，合成被牵制 |
| 提交与栅格化跟得上 | 合成线程仍在跑，但画面出现白块/掉帧 |

**边界与代价**：滚动驱动动画（`animation-timeline: scroll()`）在 Chromium 中可以走合成路径，因为它只依赖滚动偏移；但它对「滚动容器是否 composited」有要求，且不同引擎支持程度不同。用之前要测目标浏览器。

**实践/追问**：面试里说「CSS 动画默认跑在合成线程」是错的。正确说法是「满足条件时跑在合成线程」，并给出条件清单——这句话能区分「看过文章」和「真的调过」。

### 6.6 prefers-reduced-motion：性能与可访问性的交集

**结论**：`prefers-reduced-motion` 是用户对「减少动态效果」的系统级偏好，既服务于前庭功能敏感人群，也顺带减少了动画开销。正确做法是**减少或替换**动画，而不是简单粗暴地全部关掉。

```css
@media (prefers-reduced-motion: reduce) {
  .card { transition: none; }
  .carousel { scroll-behavior: auto; }
  /* 保留必要的状态反馈，例如颜色变化 */
}
```

**边界与代价**：全局 `* { animation: none !important }` 会连带杀掉 loading 指示、焦点反馈等必要动效；更糟的是让「动画结束」依赖的 JS 逻辑永远不触发。应按组件逐个处理。

**实践/追问**：这题常作为「你有没有工程素养」的加分项：能说出「减动画不是删动画」「要保留状态反馈」「要检查动画结束事件」的人，通常真的做过无障碍适配。

### 6.7 图片、阴影、滤镜与大列表：CSS 的「重资产」

| 资产 | 成本 | 优化 |
| --- | --- | --- |
| 大图缩放 | 解码与纹理内存按原始尺寸计 | 按显示尺寸出图，`srcset` + `sizes` |
| `box-shadow` | 模糊半径 × 面积，离屏缓冲 | 减小半径/扩散，静态阴影用伪元素预渲染 |
| `filter: blur()` | 离屏渲染 + 多次采样 | 避免大面积实时模糊，缓存静态结果 |
| `backdrop-filter` | 每帧读取并模糊背后内容 | 只在小面积浮层用，滚动内容上禁用 |
| 大列表逐项阴影/圆角 | 每帧重栅格化多块 | 合并背景、减少层、虚拟列表 |
| 大面积半透明叠加 | 混合成本 | 用不透明背景替代 |

**大列表的 CSS 成本**常被低估：1000 行、每行一个 `box-shadow` 与 `border-radius`，滚动时每帧要重新栅格化可见的十几行阴影；如果每行还有 `transform` 动画或 `filter`，层数与栅格化成本会同时上升。优化顺序是：先做虚拟列表（减少 DOM 与布局对象），再降绘制复杂度（阴影、圆角、渐变），最后才考虑层与 `will-change`。

---

## 7. 排查方法论与线上事故

### 7.1 Chrome DevTools Performance 面板：按轨道读

**结论**：Performance 面板的价值在于「把一帧拆成阶段」，而不是看总分。定位 CSS 性能问题的顺序是：先看 Frames 找长帧，再看 Main 找样式/布局/绘制，再看 Compositor/Raster 找合成与栅格化。

| 轨道／事件（名称随版本略有差异） | 含义 | 出现它说明什么 |
| --- | --- | --- |
| Main · Recalculate Style | 样式重算 | 失效范围大、规则多、选择器复杂 |
| Main · Layout | 布局 | 几何/字体/DOM 变化，或强制同步布局 |
| Main · Pre-paint | 属性树与失效判定 | 大范围失效、层变化 |
| Main · Paint | 记录 display list | 绘制区域大、重绘频繁 |
| Main · Commit | 提交给合成器 | 每帧都有是正常的，过大要关注 |
| Compositor · Layerize／Composite Layers | 分层与合成 | 层过多、层过大 |
| Raster · 栅格化任务 | 瓦片栅格化 | 阴影、滤镜、大图、高 DPR |
| GPU | 纹理上传与绘制 | 纹理带宽、层内存 |
| Frames | 帧率与掉帧 | 定位具体卡顿帧 |
| Interactions | INP 分解 | 输入延迟、事件处理长 |
| Layout Shifts | CLS 来源 | 字体、图片、动态插入 |

**读法**：

1. 录制 5~10 秒真实交互（滚动、展开、筛选），不要只录空闲；
2. 在 Frames 里找超过 16.7ms（60Hz）或 8.3ms（120Hz）的帧；
3. 点开长帧，看 Main 上最宽的色块是 `Layout`、`Paint` 还是 JS；
4. 如果 Main 很空但画面卡，转看 Compositor／Raster／GPU；
5. 用 Bottom-Up／Call Tree 找到具体函数与元素（`Layout` 事件会带节点信息）；
6. 在 Insights 里看 `Forced reflow`、`Layout shift culprits` 等自动诊断，但**以轨道证据为准**，不要盲信提示。

**边界**：Performance 面板是采样与插桩的混合，短小的强制布局可能被合并；录制本身有开销，低端机上的绝对数值不可直接外推。

### 7.2 Rendering 面板：把不可见的工作可视化

| 开关 | 作用 | 适用 |
| --- | --- | --- |
| Paint flashing | 重绘区域闪绿 | 找「为什么整页在闪」 |
| Layout Shift Regions | CLS 区域闪蓝 | 定位字体/图片/插入导致的偏移 |
| Layer borders | 合成层边框（橙色）与瓦片（橄榄色） | 看层数与瓦片划分 |
| Frame rendering stats | 实时帧率/掉帧统计 | 快速判断是否掉帧 |
| Scrolling performance issues | 标记拖慢滚动的监听器/元素 | 滚动卡顿初筛 |
| Core Web Vitals | LCP/INP/CLS 实时叠加 | 现场体验与指标对照 |

**边界**：这些开关本身会增加渲染开销，长时间开着测出的帧率偏低；它们用于「定位」而不是「benchmark」。

**实践/追问**：最有效的组合是「Paint flashing 找重绘区域 + Layer borders 找层 + Frame rendering stats 确认掉帧」，三者交叉验证后再去 Performance 里看具体事件。单独看任何一个都容易误判。

### 7.3 指标：LCP、INP、CLS 与 CSS 的关系

| 指标 | 含义 | CSS 相关因素 | 观察方式 |
| --- | --- | --- | --- |
| LCP | 最大内容绘制 | 阻塞 CSS、字体、首屏图片尺寸 | Performance、Lighthouse、CrUX |
| INP | 交互到下一次绘制 | 输入处理里的样式/布局、长任务、强制同步布局 | Performance 的 Interactions、CrUX |
| CLS | 累积布局偏移 | 字体 swap、图片无尺寸、动态插入、content-visibility 占位 | Layout Shifts 轨道、Lighthouse |

阈值（Core Web Vitals 口径）：LCP 良好 ≤ 2.5s、需改进 ≤ 4s；INP 良好 ≤ 200ms、需改进 ≤ 500ms；CLS 良好 ≤ 0.1、需改进 ≤ 0.25。阈值会随官方口径调整，引用时说明时间点。

**Lighthouse 的相关审计**：`Avoid non-composited animations`、`Avoid large layout shifts`、`Reduce unused CSS`、`Minify CSS`、`Ensure text remains visible during webfont load`、`Image elements have explicit width and height`。实验室指标（TBT）只能作为 INP 的代理，不能替代真实用户数据。

**实践/追问**：面试里区分「实验室指标」与「真实用户指标」是加分项：Lighthouse 的 TBT 是单次加载的实验室值，INP 需要真实交互样本（CrUX／RUM）。CSS 优化要用实验室定位、用真实数据验收，否则容易优化了「测试环境的首屏」而没改善用户体感。

### 7.4 线上事故：症状、根因、修复

**事故一：列表阴影 + 毛玻璃导致滚动掉帧**

- 症状：中端安卓滚动列表只有 30fps，桌面正常；Performance 里 Raster 轨道每帧都有大片栅格化任务。
- 根因：每行 `box-shadow` 模糊半径大，且吸顶栏用了 `backdrop-filter: blur(20px)`；滚动时背后内容变化，吸顶栏每帧重新读取并模糊背景。
- 修复：阴影改为静态伪元素或减小半径；`backdrop-filter` 改为不透明/半透明纯色，或只在菜单展开时启用；列表项去掉不必要的 `filter`。
- 验证：Raster 任务时长下降、Frames 稳定在 60fps；Layers 面板层数减少。

**事故二：`background-attachment: fixed` 背景导致整页重绘**

- 症状：滚动时整页 Paint flashing 闪烁，帧率腰斩；Main 轨道每帧都有 Paint。
- 根因：固定背景无法随合成线程滚动，滚动每帧都要重绘视口大小的背景；若背景还有渐变/大图，成本更高。
- 修复：把背景拆成独立的 `position: fixed` 图层（必要时加 `will-change: transform`），或改用随内容滚动的背景；避免在大面积元素上用 `background-attachment: fixed`。
- 验证：Paint flashing 不再整屏闪烁；Main 轨道滚动期间基本空闲。

**事故三：Web 字体 swap 导致 CLS**

- 症状：首屏文字先以回退字体显示，字体到达后整段下移，CLS 超标；Layout Shifts 轨道标出大块文本区域。
- 根因：`font-display: swap` + 回退字体与新字体度量差异大；没有预加载字体，字体在 CSS 深处才被发现。
- 修复：`preload` 关键字体；用 `size-adjust`、`ascent-override`、`descent-override` 校准回退字体；或改用 `font-display: optional`（首访可能不用自定义字体，但不产生偏移）。
- 验证：CLS 降到 0.1 以下；Layout Shifts 轨道不再标记文本块。

**事故四：大表格 + 容器查询 + 逐行测量导致布局风暴**

- 症状：筛选或调整窗口时页面卡死数百毫秒；Performance 里连续几十个 `Layout`，伴随 `Forced reflow` 提示。
- 根因：表格用 `table-layout: auto`，每行有 `@container` 查询；JS 在循环里逐行读 `offsetWidth` 再写样式，读写交错；容器查询又让列宽变化触发全表重算。
- 修复：`table-layout: fixed` 固定列宽；把测量提到循环外批量读；容器查询改用固定列宽容器或移除；必要时虚拟化行。
- 验证：一次交互只剩 1~2 次 Layout；INP 回到 200ms 内。

**事故五（简短）：`content-visibility` 占位不准导致滚动跳动**

- 症状：滚动长页面时滚动条长度突变、位置漂移。
- 根因：`contain-intrinsic-size` 估得太小，section 渲染后高度暴涨，滚动锚定介入调整。
- 修复：用 `contain-intrinsic-size: auto 600px` 记住真实高度；按内容类型给更准的初始估值；必要时对容器禁用 `overflow-anchor` 并验证体验。

### 7.5 排查决策树

```mermaid
flowchart TD
    A["用户反馈卡顿/掉帧"] --> B["录 Performance 5~10s 真实交互"]
    B --> C{"长帧主要在哪个轨道？"}
    C -- "Main：JS 长任务" --> D["拆任务、scheduler.yield、减少同步计算"]
    C -- "Main：Recalculate Style" --> E["缩小失效范围、减少规则/未用 CSS、慎用 :has"]
    C -- "Main：Layout" --> F["查强制同步布局、几何动画、DOM 规模、表格"]
    C -- "Main：Paint" --> G["查阴影/滤镜/大面积重绘、fixed 背景"]
    C -- "Compositor/Raster/GPU" --> H["查层数、层大小、backdrop-filter、高 DPR 纹理"]
    C -- "Frames 空但交互慢" --> I["查输入处理、INP 分解、事件监听"]
    D --> J["复测：帧率、INP、CLS"]
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
```

---

## 8. 高频追问集

**Q1：为什么 CSS 会阻塞渲染？媒体查询不匹配的样式表还会下载吗？**

期望答案：CSSOM 未就绪就无法构建渲染所需的树，浏览器宁可白屏也不愿先画无样式内容（FOUC），所以外部样式表默认 render-blocking；它还是 script-blocking 的，排在后面的脚本要等它加载完才能执行。`media` 不匹配的样式表**不阻塞首绘，但仍会下载**，只是优先级更低；`media="print"` 是典型例子。`@import` 则是串行瀑布，每层增加一个 RTT。

**Q2：重排、重绘、合成的区别？哪些属性只触发重绘？**

期望答案：布局算几何，绘制算像素，合成只改图层属性（变换、透明度）。`color`、`background-color`、`box-shadow`、`border-radius` 通常只触发重绘；`width`、`font-size`、`display` 触发重排 + 重绘；`transform`、`opacity` 在已成层时只触发合成。注意「只重绘」不等于便宜——阴影与模糊的成本随面积和半径增长。

**Q3：为什么 transform/opacity 动画更流畅？所有动画都能上合成线程吗？**

期望答案：它们不改变几何与绘制内容，只改属性树，合成线程可以直接用已有瓦片逐帧插值，不必回主线程布局/绘制。但不是所有动画都行：必须只涉及可合成属性、元素在独立层上、动画值不依赖会变的布局结果、没有每帧 JS 改样式。`width`、`height`、`box-shadow` 动画一定回主线程；`filter` 可能重新栅格化，介于两者之间。

**Q4：will-change 怎么用？滥用有什么后果？**

期望答案：交互前设置、结束/`transitionend` 后改回 `auto`；只给真正会变的少数元素，优先 `transform`／`opacity`；不要写在 `@keyframes` 里，不要给 `body` 或 `*`。滥用会提前建层占显存、提前创建层叠上下文与包含块（影响 `fixed` 后代定位），并让优化长期驻留；MDN 把它定位为「最后手段」，不是预防性优化。

**Q5：什么是强制同步布局？怎么发现和修复？**

期望答案：本帧写过样式后再读 `offsetWidth`、`getBoundingClientRect()` 等布局属性，浏览器必须立刻同步跑样式与布局才能回答，称为 forced synchronous layout；循环里读写交错就是 layout thrashing。发现：Performance 里连续的 `Layout` 与 `Forced reflow` 提示。修复：先批量读、再批量写；把测量提到循环外；用 rAF 或 FastDOM 组织读写；避免在 `ResizeObserver` 回调里写布局。

**Q6：contain 各值的语义？`contain: size` 有什么坑？**

期望答案：`layout` 隔离内外布局并建包含块/层叠上下文/独立格式化上下文（BFC）；`paint` 裁切后代溢出并建立包含块与层叠上下文，但不建独立格式化上下文；`style` 隔离计数器与引号；`size` 让尺寸计算忽略内容；`strict` 是四者合集，`content` 是除 `size` 外的三者。`size` 的坑是元素未显式给尺寸会塌成 0，需要 `contain-intrinsic-size` 占位；`paint` 的坑是会把阴影、下拉菜单等故意溢出的内容裁掉。

**Q7：`content-visibility: auto` 跳过了什么？对查找和无障碍有影响吗？**

期望答案：离屏且与用户无关时，跳过子树的样式、布局、绘制与命中测试，并加 size containment；接近视口时恢复。按规范与 MDN，跳过的内容仍在 DOM 与无障碍树中，find-in-page 可查、可聚焦、可选中；`hidden` 则不可查、不可聚焦。坑：占位尺寸不准导致滚动跳动；测量 API 会强制渲染；`paint` containment 会裁切溢出；跳过子树里 `display:none` 的元素仍可能出现在无障碍树。

**Q8：选择器是从右往左匹配的吗？「选择器性能是伪问题」怎么理解？**

期望答案：是从右往左，从最右复合选择器开始，再沿祖先链验证，配合规则索引与 bloom filter 快筛。web.dev 给的最坏情况是「元素数 × 规则数」，但现代失效集合让实际只算脏元素；真正成本在规则总量与失效元素数，而不是选择器嵌套深度。所以「微优化选择器写法」收益很小（伪问题），「减少未用 CSS、缩小失效范围、慎用 `:has`／结构性伪类」才是真问题。

**Q9：线上页面滚动掉帧，你怎么定位？**

期望答案：录 Performance 真实滚动，先看 Frames 找长帧；长帧在 Main 就看 `Layout`／`Paint`／`Recalculate Style`，在 Compositor/Raster/GPU 就看层数、层大小、阴影/滤镜/纹理；用 Rendering 面板的 Paint flashing 与 Layer borders 交叉验证；再看 Layers 面板的层数与合成原因。定位后按「减少失效范围 → 降低绘制复杂度 → 控制层数」处理，最后用 INP/CLS/帧率复测。

**Q10：CLS 和 CSS 有什么关系？**

期望答案：字体 `swap` 导致文本重排、图片无尺寸、动态插入内容、`content-visibility` 占位不准、用布局属性做动画，都会贡献 CLS。修复：给媒体预留尺寸（`width/height`、`aspect-ratio`）、用 `size-adjust` 校准回退字体、插入内容不要放在视口上方、动画用 `transform`、`content-visibility` 配合 `contain-intrinsic-size: auto`。

---

## 9. 参考资料

规范：

- CSS Containment Module Level 2：<https://drafts.csswg.org/css-contain-2/>（`contain`、`content-visibility` 的语义）
- CSS Containment Module Level 3：<https://drafts.csswg.org/css-contain-3/>（容器查询与样式 containment）
- CSS Will Change Module Level 1：<https://drafts.csswg.org/css-will-change/>（层叠上下文与包含块的提前创建）
- CSSOM View Module：<https://drafts.csswg.org/cssom-view/>（`getBoundingClientRect`、滚动与布局读取接口）
- HTML Standard：<https://html.spec.whatwg.org/multipage/>（render-blocking 机制、script-blocking style sheet）

web.dev（本文多处论断的出处）：

- Critical rendering path：<https://web.dev/articles/critical-rendering-path>
- Render-blocking CSS：<https://web.dev/articles/critical-rendering-path/render-blocking-css>
- Reduce the scope and complexity of style calculations：<https://web.dev/articles/reduce-the-scope-and-complexity-of-style-calculations>
- Avoid large, complex layouts and layout thrashing：<https://web.dev/articles/avoid-large-complex-layouts-and-layout-thrashing>
- Stick to compositor-only properties and manage layer count：<https://web.dev/articles/stick-to-compositor-only-properties-and-manage-layer-count>
- content-visibility：<https://web.dev/articles/content-visibility>
- Animations guide：<https://web.dev/articles/animations-guide>
- Optimize CLS：<https://web.dev/articles/optimize-cls>
- Optimize INP：<https://web.dev/articles/inp>

MDN：

- `contain`：<https://developer.mozilla.org/en-US/docs/Web/CSS/contain>
- `contain-intrinsic-size`：<https://developer.mozilla.org/en-US/docs/Web/CSS/contain-intrinsic-size>
- `content-visibility`：<https://developer.mozilla.org/en-US/docs/Web/CSS/content-visibility>
- `will-change`：<https://developer.mozilla.org/en-US/docs/Web/CSS/will-change>
- `prefers-reduced-motion`：<https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion>
- `font-display`：<https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display>
- `contentvisibilityautostatechange`：<https://developer.mozilla.org/en-US/docs/Web/API/Element/contentvisibilityautostatechange_event>

Chromium 设计文档与源码路径（以 2026-11 的 main 分支为参考，路径可能随重构调整）：

- RenderingNG 总览：<https://developer.chrome.com/docs/chromium/renderingng>
- RenderingNG 架构（十二阶段与线程归属）：<https://developer.chrome.com/docs/chromium/renderingng-architecture>
- 布局：`third_party/blink/renderer/core/layout/ng/`（`ng_layout_result.h`、`ng_physical_box_fragment.h`、`ng_constraint_space.h`）；入口 `core/layout/layout_object.cc#LayoutObject::UpdateLayout`、`core/dom/document.cc#Document::UpdateStyleAndLayout`
- 样式：`core/css/style_engine.cc`、`core/css/resolver/style_resolver.cc`、`core/css/invalidation/`、`core/css/selector_filter.h`、`core/css/rule_set.h`
- 绘制：`core/paint/`（`paint_invalidator.cc`、box/text painter 系列）
- 合成：`core/layout/compositing/`（合成原因与层映射）、`platform/graphics/compositing/paint_artifact_compositor.cc`、`cc/trees/property_tree.cc`、`cc/trees/layer_tree_host_impl.cc`
- 动画：`core/animation/animation.cc`（`IsComposited` 与合成条件）

兄弟专题：[过渡、动画与滚动驱动动画](transitions-animations-and-scroll.md)、[定位、包含块与层叠上下文](positioning-containing-block-and-stacking.md)、[响应式、单位体系与移动端适配](responsive-units-and-adaptation.md)、[CSS 架构、方法论与工程化](css-architecture-and-scaling.md)

---

## 附：一页速记

**管线**
1. 六阶段：DOM/CSSOM → Style → Layout → Paint → Composite；Chromium 细化为 Style → Layout → Pre-paint → Paint → Commit → Layerize → Raster → Activate → Aggregate → Draw。
2. 主线程「算」：JS、样式、布局、绘制记录；合成线程「摆」：分层、滚动、合成动画；栅格化与上屏在 Viz/GPU 进程。
3. 「渲染树」在现代 Blink 指布局树；「绘制树」被 display list 取代；布局产物是不可变 fragment 树。

**阻塞**
4. 外部 CSS 默认阻塞首绘与脚本执行；`@import` 串行；media 不匹配不阻塞但仍下载（低优先级）。
5. 关键 CSS 内联 + 其余异步；字体不阻塞 CSSOM，但阻塞文字绘制，`swap` 会带来重排。

**样式**
6. 选择器从右往左匹配，配合规则索引与 bloom filter；微优化写法收益小。
7. 真成本 = 失效元素数 × 候选规则数 + 规则总量；缩小失效范围比简化选择器有效。
8. 自定义属性默认继承，改根变量会让所有使用者重算；`@property` 可限制。

**布局**
9. 几何、字体、内容、DOM、显示类型变化触发 Layout；成本通常按文档布局对象数计。
10. 写后读触发强制同步布局；循环读写交错 = layout thrashing；先批量读再批量写。
11. LayoutNG：不可变 fragment 树 + 约束空间缓存 + 内建碎片化；局部布局有条件，不是默认。

**绘制与合成**
12. 颜色、阴影、圆角、边框色只 Paint；几何与字体 Layout + Paint；transform/opacity 成层后只 Composite。
13. 图层收益是「动画/滚动不回主线程」，代价是显存：宽 × 高 × DPR² × 4 字节；375×812 的整屏层在 DPR3 下约 11MB。
14. 层爆炸来自批量 `translateZ(0)`、全站 `will-change`、逐项 `filter/backdrop-filter`；以 Layers 面板为准。
15. `will-change` 提前声明、用完撤销；会提前建层叠上下文/包含块；规范只是提示，引擎决定是否成层。

**contain 与 content-visibility**
16. `contain: layout/paint/style/size` 各有语义副作用：`layout` 建立独立格式化上下文，`paint` 只裁切并建包含块/层叠上下文、不建独立格式化上下文；`content` 不含 `size` 是命名陷阱；`size` 未给尺寸会塌 0。
17. `content-visibility: auto` 跳过离屏子树的样式/布局/绘制；内容仍在 DOM 与无障碍树、可查找；`hidden` 不可查找不可聚焦。
18. 占位尺寸用 `contain-intrinsic-size: auto`；测量 API 会强制渲染，查找会强制布局命中区块。

**动画与排查**
19. 只动 transform/opacity；必须动布局时用 FLIP（一次布局换 N 帧合成）；长任务用 `scheduler.yield()` 拆分。
20. 合成动画三条件：可合成属性 + 独立层 + 无主线程依赖；满足也不保证不掉帧（栅格化可能滞后）。
21. 排查顺序：Frames 找长帧 → Main 看 Style/Layout/Paint → Compositor/Raster/GPU 看层与纹理 → Rendering 面板交叉验证。

**一句话**
> 重排重绘不是「CSS 写得好不好」的道德问题，而是「这一帧谁被迫工作」的账本问题——能让合成线程解决的，就不要交给主线程；能让浏览器跳过的，就不要逼它渲染。
