# 图片、媒体与嵌入内容：img 响应式与 iframe 代价

> 一句话概括：图片是页面字节数的大头，也是 LCP 与 CLS 两大指标的第一嫌疑人；iframe 则是「用一整套独立文档环境换一块嵌入内容」的重量级操作。本文把 img 的响应式选图算法、懒加载调度、自动播放策略与 iframe 的通信/代价讲到机制层，并给出工程上的选型与排查方法。

预计阅读时间：大约 70 分钟

所属主题：[HTML 常见面试题总结](summary.md)

**版本基线**：本文以 **WHATWG HTML Living Standard（2025~2026 各浏览器稳定实现）** 为基线，规范锚点用 WHATWG 规范章节（如 WHATWG HTML §4.8.3 The img element）或 MDN 页面标注，浏览器兼容差异单独注明；自动播放策略引用 Chrome/WebKit 官方文档并注明出处。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.2、4.1、5.1、7.1 | img 属性全景、alt 三种写法、width/height 防 CLS、lazy 怎么用、video 常用属性、iframe 为什么慢 |
| 中级（1~3 年） | 2、3、4.2、5、7 | lazy 的边界与失效排查、srcset 两套描述符、picture 两个用途、自动播放策略差异、iframe 通信 |
| 高级（3 年+） | 1.3、2.3~2.4、3.2、3.4、5.3、7 | 选图算法细节、IntersectionObserver 实现要点、postMessage 与 origin 校验、LCP 工程化 |
| 选型/资深 | 3.1、3.3、4.4、6、7.2~7.3 | 响应式方案选型、流媒体技术栈语境、嵌入方式对比、格式与 CDN 选型、排障工具链 |

目录：

1. img 基础：src、alt 与布局稳定
2. 懒加载：loading="lazy"
3. 响应式图片：srcset、sizes 与 picture
4. 视频与音频
5. iframe：用途与代价
6. 其他嵌入：object/embed、SVG、canvas
7. 性能与排查
8. 高频追问集
9. 参考资料

---

## 1. img 基础：src、alt 与布局稳定

### 1.1 属性全景

**结论**：img 的核心问题只有三个——**地址**（`src`/`srcset`/`sizes`）、**替换文本**（`alt`）、**占位**（`width`/`height`）。其余属性各管一件事：`loading` 管何时请求、`fetchpriority` 管什么优先级、`decoding` 管何时解码、`crossorigin`/`referrerpolicy` 管请求的安全侧选项。

| 属性 | 作用（WHATWG HTML §4.8.3 属性表已核对） | 备注 |
| --- | --- | --- |
| `src` | 资源地址 | 与 `srcset` 至少要有其一（规范原文：At least one of the `src` and `srcset` attributes must be present） |
| `srcset` | 多候选图片（配合 `sizes`） | 详见第 3 章 |
| `sizes` | 各布局下图片槽位的 CSS 宽度 | 仅对 `w` 描述符生效 |
| `alt` | 图片不可用时的替换文本 | 见 1.2 |
| `width` / `height` | 固有尺寸声明，用于推导比例 | 见 1.3 |
| `loading` | `eager`（默认）/ `lazy` | 见第 2 章 |
| `fetchpriority` | `high` / `low` / `auto`（默认） | 见 7.1 |
| `decoding` | `sync` / `async` / `auto`（默认） | 解码时机提示：大图解码可能卡主线程，`async` 提示异步解码 |
| `crossorigin` | `anonymous` / `use-credentials` | 跨域图片若要被 canvas 读回像素必须配 CORS，否则画布被污染 |
| `referrerpolicy` | 控制 `Referer` 请求头 | 默认 `strict-origin-when-cross-origin`（各元素一致，见 5.4） |
| `usemap` / `ismap` | 图像映射（客户端/服务端热点区域） | 现代开发已少见 |
| `controls` | 交互式图片控制（规范同列于 img 属性） | 极少用；规范要求带 `controls` 的 img 必须有非空 `alt` |

img 是 **replaced element（替换元素）**：内容来自外部资源，不在 HTML 内；未加载时的默认对象尺寸是 **300×150**（CSS Images 定义的 replaced element 默认尺寸）——这个数字在懒加载占位与 `sizes=auto` 的兜底（规范明确 `sizes="auto"` 隐含 `contain-intrinsic-size: 300px 150px`）里都会再次出现。

**追问：img 上至少要有什么属性？** 期望答案：`src` 或 `srcset` 二者必有其一；`alt` 虽然只有装饰性图才可留空，但规范与可访问性都要求显式声明（见 1.2）。

### 1.2 alt 的三种写法

**结论**：`alt` 的写法由「图片承担什么角色」决定，只有三种正解——**功能性图描述功能、装饰性图显式置空、复杂图短 alt + 长描述**。「不写 alt」和「`alt=""`」是两回事。

| 场景 | 写法 | 理由 |
| --- | --- | --- |
| 功能性图（按钮里的放大镜图标、logo 链接） | `alt="搜索"` / `alt="返回首页"` | 描述**动作去向**而非外观；读屏用户需要知道点它会做什么 |
| 装饰性图（配图、分割线、背景花边） | `alt=""`（显式空） | 明确告诉读屏「跳过我」；这是唯一合法的空值场景 |
| 复杂图（图表、流程图、截图） | 短 `alt` 概述 + 附近正文/`aria-describedby`/详情链接给完整描述 | alt 里塞几百字不可维护；「概述 + 链接」分离短读与深读 |

**机制与边界**：

- `alt` 缺失（不写属性）≠ `alt=""`：缺失时读屏可能朗读文件名或整图标记为「无描述」，是内容缺口；`alt=""` 是主动声明「这是装饰」。
- **`longdesc` 已废弃**：它曾是「给复杂图一个长描述 URL」的方案，现已被移入 WHATWG 规范的 obsolete 一节，MDN 标注弃用；替代方案是 `aria-describedby`、`aria-details` 或把图包进 `<a>` 链到完整描述页（MDN HTMLImageElement/longDesc 已核对）。
- 语义层（figure/figcaption、图片在文档结构中的角色）展开见 [文档结构与语义](document-structure-and-semantics.md)，本文只覆盖图片视角。

```html
<!-- 功能性图：描述行为 -->
<button><img src="search.svg" alt="搜索"></button>

<!-- 装饰性图：显式空 -->
<img src="divider.svg" alt="">

<!-- 复杂图：短 alt + aria-details 指向长描述 -->
<img src="q3-revenue.png" alt="第三季度营收柱状图，整体环比增长 12%"
     aria-details="q3-revenue-notes">
```

**追问：装饰性图片的 alt 应该写什么？** 期望答案：显式写 `alt=""`；不写属性是描述缺失而非装饰声明，读屏行为不可控。

### 1.3 width/height 为什么能防布局抖动（CLS）

**结论**：`width`/`height` 属性在图片加载完成**之前**就给了浏览器图片的宽高比，浏览器据此预先撑出占位高度——图片到达时布局不再跳动。CLS（Cumulative Layout Shift，累积布局偏移）统计的正是这种「已渲染内容被挤走」的位移，无尺寸图片是它最常见来源。

**机制**：

1. 不写属性时，img 在加载前按 CSS 决定占位：常见写法 `img { width: 100% }` 没有高度信息 → 占位高度塌缩 → 图片到达瞬间把下方内容整体推下 → 一次 layout shift。
2. 写了 `width="800" height="600"` 后，HTML 渲染节把属性映射为 `aspect-ratio: 800 / 600`（UA 样式层），配合 CSS `width: 100%; height: auto`，浏览器在**请求发出、布局已知**的那一刻就能算出占位高度。规范原文明确鼓励这一组合（§4.8.3 已核对）：*"Developers are encouraged to specify a preferred aspect ratio via width and height attributes … to prevent the page layout from shifting around after the image loads"*。
3. 浏览器兼容：从 Chrome/Edge 79、Firefox 71 起属性比例即可用于布局预留，Safari 已跟进（具体版本未逐一核验，以 MDN 兼容表为准）。
4. 现代 CSS 的 `aspect-ratio` 属性可以显式声明或覆盖这套比例，两者配合：「属性声明真实比例，CSS 控制布局尺寸」。

```html
<!doctype html>
<meta charset="utf-8">
<!-- 刷新两次对比：第一张有属性占位稳定；第二张加载完才撑开，下方内容跳动 -->
<style>
  .card img { width: 100%; height: auto; }   /* height:auto 是关键：让属性比例接管高度 */
</style>
<div class="card"><img src="a.jpg" width="800" height="600" alt="示例 A"></div>
<div class="card"><img src="b.jpg" alt="示例 B"></div>
```

**边界与代价**：

- 属性比例只在「CSS 未显式同时锁定宽高」时参与布局；CSS 明确写了 `width` + `height` 两值时以 CSS 为准，属性只作为比例参考与 `alt` 语义补充。
- **比例必须与图片真实比例一致**：写了错误的 `width`/`height`，加载后会先按错误比例占位、再按真实比例修正（又是一次 shift），或配合 `object-fit` 被裁剪/拉伸。
- web.dev（Browser-level image lazy loading，已核对）特别指出：懒加载图片若没有任何尺寸信息，占位是 **0×0**，浏览器会误判「所有图片都在视口内」而**全部立即加载**——懒加载反而失效，还叠加 CLS。

**追问：CSS 已写 `width:100%; height:auto`，HTML 属性还有用吗？** 期望答案：有用且正是推荐组合——属性提供比例，`height:auto` 让高度按比例在加载前预留；删掉属性就回到「加载后才知道高度」的抖动模式。

---

## 2. 懒加载：loading="lazy"

### 2.1 机制：浏览器基于视口距离的调度

**结论**：`loading="lazy"` 把「加载窗口」从「解析到标签」推迟到「元素接近视口」，且**不阻塞 `window` 的 load 事件**。何时开始加载由浏览器内置的距离阈值决定，页面无法配置。

**机制**（规范行为 + Chrome 实现已核对）：

- 规范（§4.8.3 示例，已核对）定义的行为粒度：视口内的 lazy 图「在布局已知时加载，但不推迟 window 的 load 事件」；视口外的 lazy 图「滚动接近视口时才加载」；把 `loading` 从 `lazy` 改回 `eager` 会触发「lazy load resumption steps」立即恢复加载。
- Chrome 的实现是**视口距离阈值**：2020 年 7 月起，快速连接（4G）阈值 1250px（此前 3000px），慢速网络 2500px（此前 4000px）（web.dev 已核对）。阈值硬编码、不可通过 API 调整。图与 iframe 各有一套距离参数。
- 浏览器兼容（web.dev 兼容表已核对）：img 懒加载 Chrome 77 / Edge 79 / Firefox 75 / Safari 15.4；iframe 懒加载 Chrome 77 / Edge 79 / Firefox 121 / Safari 16.4。不支持的浏览器忽略属性、行为退化为 eager，无副作用。
- 生效前提：懒加载是"延后"而非"跳过"，且**仅在 JavaScript 启用时生效**（web.dev 原话 "Loading is only deferred when JavaScript is enabled"）——禁用 JS 的环境里 img 与 iframe 都直接按 eager 加载，这是反追踪设计的一部分。
- 规范新增的 `sizes="auto"` 只允许与 `loading="lazy"` 组合：懒加载图在布局前不知道自身宽度，`auto` 让浏览器**先布局、再用实际槽位宽度**参与选图（详见 3.4）。

```mermaid
flowchart TD
    A["解析到 img（loading=lazy）"] --> B{"布局已完成、<br/>元素位置已知?"}
    B -- "否" --> C["暂不请求<br/>（不阻塞 window load）"]
    B -- "是" --> D{"与视口距离 ≤ 浏览器阈值?<br/>（Chrome 4G: 1250px / 慢速网络: 2500px）"}
    D -- "否" --> E["继续等待滚动/布局变化"]
    D -- "是" --> F["进入正常请求队列，按优先级加载"]
    E --> D
```

```html
<!-- 标准写法：lazy 必须配尺寸，否则占位 0×0，懒加载与 CLS 双输 -->
<img src="photo-800.avif" width="800" height="600"
     loading="lazy" decoding="async" alt="列表配图">
```

**追问：`loading="eager"` 是不是比默认更快？** 期望答案：不是——`eager` 就是默认行为（不写属性同效）；想让某张图**更早/更高优先级**加载应该用 `fetchpriority="high"`（见 7.1），web.dev 指出该组合没有必要（lazy 图要等接近视口才发出请求，高优先级兑现不了）。

### 2.2 边界与代价：首屏图、CLS 与 Lighthouse 提示

**结论**：懒加载只该用在「首屏之外」的图。给首屏/关键图加 `loading="lazy"` 是最常见也是代价最高的误用。

| 误用 | 后果 | 依据 |
| --- | --- | --- |
| 首屏大图加 `lazy` | LCP 元素延后加载，LCP 指标直接恶化；浏览器要先完成布局才能判定「它在视口内」，反而多一道等待 | web.dev 最佳实践（已核对）：首屏图保持默认 eager |
| 懒加载图无 width/height | 占位 0×0 → 全部被判定为视口内而立即加载；或加载后撑开布局 → CLS | 同上；与 1.3 互为表里 |
| `display:none`（自身或祖先） | Chrome/Safari/Firefox 中图片**不会加载**（懒加载语义：不可见即不加载）；`opacity: 0` 则**会**加载 | web.dev FAQ（已核对），Tab 切换类交互要留意 |
| 轮播/横向滚动区 | Chrome 121 起横向滚动的图与纵向使用同一阈值（此前几乎不触发） | web.dev 更新说明（已核对） |
| 视口内图也写 lazy | Lighthouse 会报「Largest Contentful Paint image was lazily loaded」审计项 | Lighthouse 审计（lcp-lazy-loaded） |

**实践**：图片列表页统一用「首屏内 eager + 尺寸属性，首屏外 `loading=lazy` + 尺寸属性」；「首屏」以 CSS 布局为准而非像素猜测，拿不准时宁可不懒加载——多加载两张图的成本远低于 LCP 恶化。

### 2.3 自己实现：IntersectionObserver 的要点

**结论**：浏览器原生 lazy 已覆盖大多数场景；需要**自定义触发时机**（提前量控制、进入动画、探测 AVIF 后再赋 src、埋点）时才自己用 IntersectionObserver 实现。实现只有四个要点，每一处都对应一类线上事故。

```html
<!-- 占位结构：先给尺寸属性，data-* 里藏真实地址 -->
<img class="io-lazy" data-src="photo-800.avif"
     data-srcset="photo-400.avif 400w, photo-800.avif 800w"
     data-sizes="(max-width: 600px) 100vw, 50vw"
     width="800" height="600" alt="列表配图">
```

```js
const io = new IntersectionObserver((entries, observer) => {
  for (const entry of entries) {
    if (!entry.isIntersecting) continue;
    const img = entry.target;
    img.srcset = img.dataset.srcset || '';
    img.sizes  = img.dataset.sizes  || '';
    img.src    = img.dataset.src;      // src 最后赋值，保证 srcset/sizes 已就位
    observer.unobserve(img);           // 要点④：加载一次就停，避免重复触发
  }
}, {
  rootMargin: '300px 0px',             // 要点①：提前量，让图在进入视口前就开始请求
  threshold: 0,                        // 要点②：碰到边缘即触发；设 1.0 会等到完全可见
});

document.querySelectorAll('img.io-lazy').forEach(img => io.observe(img));
```

**要点**：① `rootMargin` 给提前量（原生 lazy 的 1250px 思路的自控版）；② `threshold` 不要设 1；③ **赋值顺序**先 `srcset`/`sizes` 后 `src`，否则浏览器会先用 `src` 发一次错误尺寸的请求；④ 触发后 `unobserve`。

**追问：自己实现和原生 lazy 怎么选？** 期望答案：默认原生（零 JS、浏览器阈值已按网络自适应、浏览器可做加载优先级全局调度）；只有需要自定义行为（动画、探测、精细阈值）才上 IntersectionObserver，并按上面四点防事故。

### 2.4 懒加载失效排查清单

| 现象 | 常见根因 |
| --- | --- |
| 图片永远不加载 | 图片或祖先 `display:none`（IO 与原生 lazy 都不触发）；IO 的 `root` 指定了**并非实际滚动祖先**的容器——观察的是与 root 的相交，root 选错则永远不相交；图在 iframe 里而观察者在外层文档，跨文档无法观察 |
| 图片全部立即加载（懒加载失效） | 占位无尺寸（0×0 全在视口内，见 1.3）；脚本在布局完成前初始化；把整页包在一个不断变化的容器里导致相交状态反复重算 |
| 图片出现时才请求、白屏明显 | 没给 `rootMargin` 提前量；`threshold` 设成接近 1 |
| 同一图请求两次 | 没有 `unobserve`；或先赋 `src` 后改 `srcset`/`sizes` 触发二次选择 |
| 原生 lazy 表现诡异 | 检查是否处于 `display:none` 容器、是否懒加载了首屏图（LCP 恶化）、iframe 懒加载是否在禁 JS 环境（见 5.2：禁 JS 时 iframe 懒加载不生效，反追踪设计） |

---

## 3. 响应式图片：srcset、sizes 与 picture

### 3.1 两套方案：x 描述符与 w 描述符 + sizes

**结论**：`srcset` 有两套互斥的描述符——**`x`（像素密度倍率）**解决「同一布局尺寸、不同 DPR 屏幕」，**`w`（固有宽度）+ `sizes`（槽位宽度）**解决「布局尺寸随视口变化」。视口自适应场景必须用 `w`+`sizes`，这是规范明确的态度：*"The `x` descriptor is not appropriate when the rendered size of the image depends on the viewport width"*（dev 版规范原文，已核对）。

| 维度 | `x` 描述符 | `w` 描述符 + `sizes` |
| --- | --- | --- |
| 写法 | `srcset="a.jpg 1x, a@2x.jpg 2x"` | `srcset="a-400.jpg 400w, a-800.jpg 800w" sizes="(max-width:600px) 100vw, 50vw"` |
| 解决的问题 | 固定布局尺寸 + 高分屏 | 响应式布局（图片宽度随视口变） |
| 浏览器依据 | DPR 与缩放 | 槽位宽度 × DPR + 网络/内存约束 |
| 约束 | 缺省描述符等价 `1x`；不得与其他候选密度重复 | 全部候选必须都用 `w`；用 `w` 时 `sizes` 必须存在（规范 must）；`w` 值须与图片固有宽度一致；同一候选集内 `w` 值不得重复 |
| `src` 的角色 | **不参与选图**（仅不支持 srcset 的旧浏览器回退） | **不参与选图**（有 srcset/picture 时只作旧浏览器回退与全不命中的兜底） |
| 典型场景 | 头像、图标、固定宽度卡片图 | 商品列表、文章配图、全宽 hero |

**机制**（dev 版规范 §4.8.4 Images，已核对）：`w` 与 `x` 本质是同一坐标系——浏览器「**用 `w` 值和 `sizes` 声明的渲染尺寸计算每张图的有效像素密度**（effective pixel density），再结合用户屏幕像素密度、缩放级别（以及是否已有更高密度图可用）选择资源」。规范给的换算示例：`sizes="100vw"`、候选 `400w/800w/1600w`，在 320 CSS px 宽的屏幕上等价于 `1.25x / 2.5x / 5x`；在 1200 CSS px 宽的屏幕上等价于 `0.33x / 0.67x / 1.33x`——同一个 `srcset`，不同视口下「密度表」完全不同，这就是 `w` 方案能自适应的数学原理。

```html
<!-- 方案一：固定尺寸 + 倍率屏 -->
<img srcset="avatar.jpg 1x, avatar@2x.jpg 2x, avatar@3x.jpg 3x"
     width="64" height="64" alt="用户头像">

<!-- 方案二：响应式布局 -->
<img src="photo-800.avif"
     srcset="photo-400.avif 400w, photo-800.avif 800w, photo-1600.avif 1600w"
     sizes="(max-width: 600px) 100vw, 50vw"
     width="800" height="600" alt="文章配图">
```

### 3.2 浏览器如何选图

**结论**：选图发生在**请求发出前**，输入是候选集、`sizes` 解析出的槽位宽度、DPR 与缩放，输出是「与所需有效密度最接近」的一个 URL（写入 `img.currentSrc`）。网络质量与内存约束是实现层的附加因素，规范不强制。

```mermaid
flowchart TD
    A["解析 srcset → 候选列表<br/>（无描述符 ≡ 1x；src 不参与选图）"] --> B{"候选用哪套描述符?"}
    B -- "x（或无描述符）" --> C["有效像素密度 = x 值"]
    B -- "w" --> D["解析 sizes：<br/>取第一个为真的 media-condition 对应宽度，<br/>全不匹配用最后一项（如 calc(33vw - 100px)），<br/>缺省按 100vw"]
    D --> E["有效像素密度 = w 值 / 槽位宽度"]
    C --> F["与所需密度（DPR × 页面缩放）比较，<br/>取最接近的候选"]
    E --> F
    F --> G["实现层可再受网络类型/省流量模式/内存影响<br/>（Chrome 行为，规范不强制）"]
    G --> H["确定 URL → img.currentSrc 可读出结果"]
```

**机制要点**（已按规范核对）：

1. **`sizes` 解析**：`(media-condition) 长度` 成对出现，取**第一个为真**的项；全为假时用**最后一项**（因此最后一项通常写成不带条件的兜底长度）。规范同时声明这些长度「不必与 CSS 实际渲染宽度完全一致」——它是给选图器的估计值。
2. **密度比较**：`w` 候选换算成密度后与 `x` 候选走同一比较逻辑，选「最接近所需」者；实现层面 Chrome 还会参考网络类型（慢速网络偏小图）、省流量模式与设备内存，规范原文只承诺「结合屏幕像素密度、缩放级别，以及是否已有更高密度图可用」。
3. **验证手段**：`img.currentSrc` 在选图后记录实际命中的 URL，是调试 srcset 的第一工具；DevTools Network 面板按设备模拟改 DPR 可复现不同选择。
4. **响应式重选**：视口/缩放/方向变化会触发 `sizes` 重解析与重选（react to environment changes），跨过更大候选阈值时会拉新图——所以 `sizes` 别写「略大于实际」的值，会造成无谓的二次下载。

**追问：为什么固定尺寸的图也推荐写 `srcset` 的 `x` 方案？** 期望答案：同一张 64px 头像在 DPR=3 的手机上需要 192 物理像素，只有 `x` 方案能让高分屏拿到 3 倍图、普通屏不浪费带宽；固定尺寸意味着不需要 `sizes`，`x` 更简单也更准。

### 3.3 picture + source 的两个用途：格式回退与艺术指导

**结论**：`<picture>` 不是「更大的 img」，它解决 img 单独解决不了的两件事——**格式回退**（`type`，按 MIME 支持度选候选）与**艺术指导**（`media`，按布局条件换不同的构图/裁切）。规则：浏览器对每个 `<source>` 依次评估，`media` 条件为假跳过、`type` 不支持跳过，命中第一个可用的 `source`；全不命中（或浏览器不支持 picture）用 `<img>` 的 `src`（MDN picture 页与 dev 版规范已核对）。

```html
<!-- 用途一：格式回退——新一代格式在前，JPEG 兜底 -->
<picture>
  <source srcset="photo.avif" type="image/avif">
  <source srcset="photo.webp" type="image/webp">
  <img src="photo.jpg" width="800" height="600" alt="照片">
</picture>

<!-- 用途二：艺术指导——窄屏用竖构图，宽屏用横构图 -->
<picture>
  <source srcset="hero-wide.avif" media="(min-width: 900px)" type="image/avif">
  <source srcset="hero-wide.jpg"  media="(min-width: 900px)">
  <img src="hero-tall.jpg" width="600" height="800" alt="活动主视觉">
</picture>
```

**机制与边界**（MDN 已核对的坑位）：

- **高分屏变体不要用 picture**：MDN 明确建议「高密度版本用 img 上的 `srcset`」——`picture`/`media` 写法会强迫所有浏览器走同一选择，而 `srcset` 允许浏览器在省流量模式下自降倍率。
- **`sizes` 只对 `w` 描述符生效**，`source` 上同样如此；`source` 缺 `sizes` 时会沿用其**后继 img** 的 `sizes`（规范已核对）。
- **CSS 表现类属性写在子 img 上**，不是 `picture` 上（`object-fit`/`object-position` 等作用于实际渲染的 img）。
- **懒加载加在 img 上**，`source` 不接受 `loading`；`loading=lazy` 的 img 配 `sizes="auto"` 时，前面的 `source` 甚至可以省略 `sizes`（见 3.4）。
- 内容模型严格：`source` 若干 + 恰好一个 `img`，`img` 必须在最后；`img` 的 `alt` 是唯一读屏入口（picture 本身无 ARIA 角色）。

**追问：picture 和 srcset 该用哪个？** 期望答案：问自己「要换的是**同一张图的文件格式/尺寸**还是**不同构图的图**」——格式与密度交给 img 的 `srcset`（浏览器自主权最大），只有构图要随视口变（艺术指导）或格式探测需要 `type` 时才上 `picture`；`picture` 里同样可以写 `srcset`+`sizes`，两套机制可叠加。

### 3.4 现代完整写法与 sizes 写错的后果

**结论**：生产级 img 的完整形态是「`picture`（可选）+ `srcset`/`sizes` + `width`/`height` + `loading`/`fetchpriority`」的组合，各属性分工不重叠；`sizes` 写错**不会报错**，但会静默地浪费带宽或牺牲清晰度。

```html
<!-- 现代完整写法（文章详情页配图） -->
<picture>
  <source type="image/avif"
          srcset="p-400.avif 400w, p-800.avif 800w, p-1600.avif 1600w"
          sizes="(max-width: 600px) 100vw, 640px">
  <img src="p-800.jpg"
       srcset="p-400.jpg 400w, p-800.jpg 800w, p-1600.jpg 1600w"
       sizes="(max-width: 600px) 100vw, 640px"
       width="800" height="600"
       loading="lazy" decoding="async" fetchpriority="low"
       alt="……">
</picture>
```

**`sizes` 写错的后果分档**：

| 写错方式 | 后果 | 根因 |
| --- | --- | --- |
| 值偏大（槽位实际 300px 写了 100vw） | 每屏都选到过大的图，流量浪费，LCP 反而可能更慢 | 密度 = w/槽位，槽位虚高 → 有效密度被低估 → 选更大的 w 候选 |
| 值偏小 | 高分屏图发虚（选到物理像素不足的候选） | 同理反向 |
| 语法不合法 | 浏览器按解析结果兜底（缺省按 100vw 估算，MDN），行为静默 | sizes 解析失败不报错 |
| 用 `w` 描述符却不写 `sizes` | 不合规（规范 must）；浏览器按 100vw 兜底选图，宽屏下必然过大 | 规范明确 w 必须搭配 sizes |

**前沿：`sizes="auto"`**（规范已核对）：只允许与 `loading="lazy"` 组合（值必须恰为 `auto` 或 `auto,` 开头）。动机是懒加载图在布局前不知道自己槽位多宽——`auto` 让浏览器**延迟到布局后**用实际宽度参与选图，无可参考时回退 `100vw`，且隐含 `contain-intrinsic-size: 300px 150px` 占位（规范原文提醒：仍必须写 `width`/`height`，否则可能按 300×150 渲染）。这是浏览器实现中的较新特性，兼容范围以 MDN 兼容表为准（本文不写具体版本，未逐一核验）。

**追问：`sizes` 写错会怎样？** 期望答案：不报错、静默选偏——偏大浪费带宽、偏小高分屏发虚；`media-condition` 全不匹配时用最后一项兜底；用 `w` 描述符却缺 `sizes` 违反规范 must、浏览器按 100vw 估算。排查靠 `img.currentSrc` 对照预期。

---

## 4. 视频与音频

### 4.1 video/audio 属性速查

**结论**：video/audio 的属性分成三组——**播放控制**（controls/autoplay/muted/loop）、**加载策略**（preload/poster）、**移动端体验**（playsinline）。`autoplay` 能不能奏效不由属性决定，由浏览器策略决定（见 4.2）。

| 属性 | 作用（MDN video 页已核对） | 备注 |
| --- | --- | --- |
| `controls` | 显示浏览器原生控件 | 不加则只能靠 JS 自绘 UI |
| `autoplay` | 可播即自动播 | **布尔属性：`autoplay="false"` 不等于关闭**，只要属性存在就生效，要删就整个删掉 |
| `muted` | 初始静音 | 同为布尔属性，`muted="false"` 不解除静音；JS 里 `video.muted = false` 才是运行时开关 |
| `preload` | `none` / `metadata` / `auto` | **仅是提示**，规范不强制；默认值各浏览器不同，规范建议 `metadata`；设了 `autoplay` 时 `preload` 被覆盖 |
| `poster` | 加载中/未起播时显示的海报图 | 不写则首帧可用前一片空白，首帧本身就成了「加载海报」 |
| `loop` | 播完回到起点循环 | 短循环动效常用，且比 GIF 省电省流量（Apple/WebKit 官方文档：GIF 的带宽开销可达现代视频编码的 12 倍、能耗约 2 倍） |
| `playsinline` | 在元素区域内核播，不自动进全屏 | iPhone 上没有它会强制全屏播放（WebKit 已核对）；HTML 规范已收编该属性（原为 `webkit-playsinline`） |
| `crossorigin` | `anonymous` / `use-credentials` | 视频要被 canvas 读帧（如绘制封面）必须 CORS，否则画布污染 |
| `disablepictureinpicture` | 禁用画中画入口 | 同族还有 `controlslist`（`nodownload` 等） |

`<audio>` 是去掉了视觉面的 video：没有 `poster`/`width`/`height`/`playsinline`，播放策略一致。

```html
<!-- 教科书写法：静音自动播 + 内联 + 循环 + 控件交给用户解除静音 -->
<video id="hero" muted playsinline autoplay loop
       poster="hero-poster.jpg" width="1280" height="720" preload="metadata">
  <source src="hero.webm" type="video/webm">
  <source src="hero.mp4"  type="video/mp4">
  <track kind="captions" src="hero-en.vtt" srclang="en" label="English" default>
  你的浏览器不支持 video。
</video>
```

多 `<source>` 的匹配规则（MDN 已核对）：按顺序逐个尝试，**浏览器用第一个认识的**；全部失败才在 `<video>` 上触发一次 `error`（单个 `source` 失败不触发）。

### 4.2 自动播放策略：Chrome 的 MEI 与 Safari 的差异

**结论**：现代浏览器一律拦截「带声自动播」，但判定条件各家不同。共同结论是：**`muted`（或无音轨）+ `playsinline` 的自动播全平台可用**，这是行业默认方案（YouTube/Instagram 模式，Chrome 官方博客推荐）。

**Chrome**（Autoplay policy in Chrome，官方博客已核对）：

- 静音自动播**总是允许**（Chrome 66 起对 audio/video 生效，71 起覆盖 Web Audio）。
- 带声自动播允许的条件：用户与该域名有过交互；或**桌面端**用户 MEI（Media Engagement Index）过阈值——MEI 是「每 origin 的有效媒体播放事件 / 访问次数」比值，计分要求：播放 > 7 秒、**有音轨且未静音**、标签页前台、视频尺寸 > 200×140；个人分数可在 `chrome://media-engagement` 查看，**MEI 自动播仅限桌面端**。
- 移动端补充：用户将站点添加到主屏（或桌面安装 PWA）后放开带声自动播。
- iframe 委托：顶层页面可通过 `allow="autoplay"` 权限策略把自动播授权给跨域 iframe；**同源 iframe 默认允许**。策略被拒时 `play()` 的 Promise 以 `NotAllowedError` 拒绝，`autoplay` 属性同时被忽略。
- 官方给出的工程建议：永远检查 `play()` 返回的 Promise 并处理拒绝（展示播放按钮兜底）；用户激活事件各浏览器不统一，交互监听统一用 `click`（规范侧讨论 whatwg/html#3849）。

**Safari/WebKit**（New Video Policies for iOS 10，官方博客已核对；现行版本沿用该策略框架）：

- **无音轨或 `muted` 的视频**：`autoplay` 与 `play()` 均免手势；中途获得音轨/解除静音则**自动暂停**。
- **可见性规则**：自动播视频**滚入视口才开始播，滚出视口自动暂停**——`play()` 则不受可见性限制。
- 手势定义严格：只有 `touchend`/`click`/`doubleclick`/`keydown` 处理器**直接**发起的 `play()` 算手势；在 `canplaythrough` 事件里调 `play()` 不算。
- iPhone 上没有 `playsinline` 的视频播放强制进全屏。

| 维度 | Chrome | Safari（iOS 框架） |
| --- | --- | --- |
| muted 自动播 | 总是允许 | 允许（中途开声会暂停） |
| 可见性 | 不要求（策略层面） | 自动播要求可见，滚出即暂停 |
| 带声自动播 | 域交互 / MEI 过阈值（仅桌面）/ 添加主屏 | 需要真实手势 |
| iframe | `allow="autoplay"` 可委托；同源默认允许 | 随框架策略 |
| 兜底信号 | `play()` Promise reject（NotAllowedError） | 同左 |

**实践**：统一写法 `muted playsinline autoplay` + 显式「取消静音」按钮；`play()` 失败时展示控件而不是假装在播（Chrome 博客原话：不要在没播的时候显示暂停按钮）。桌面 Safari 的具体策略细节以 Apple/WebKit 官方文档为准（本文仅核对了 iOS 框架的官方博客，未验证桌面版差异）。

**追问：为什么 muted 自动播总能过，还能被用户容忍？** 期望答案：策略目标是「不打扰」而非「禁止预播」——静音视频没有声音劫持问题，各浏览器一致放行；行业方案是静音起播 + 用户手势解锁声音，同时用 `play()` 的 Promise reject 做降级。

### 4.3 track 字幕与可访问性

**结论**：`<track>` 给 media 元素挂**WebVTT 格式**的文本轨，`kind` 分五类，其中 `subtitles`/`captions` 是可访问性的硬要求——读屏之外，听障用户与静音环境（自动播场景几乎必然静音）都依赖字幕。

| `kind` | 用途 | 备注 |
| --- | --- | --- |
| `subtitles` | 字幕（翻译/补充对白） | 需配 `srclang` |
| `captions` | 含音效/说话人信息的闭路字幕 | 无声环境下也用 |
| `descriptions` | 画面内容的语音描述 | 服务视障用户 |
| `chapters` | 章节导航 | — |
| `metadata` | 供脚本使用的元数据轨 | 默认不展示 |

多个 `track` 可并用，`default` 标出默认启用的一条；浏览器提供开关 UI，JS 可通过 `textTracks` API 编程控制。可访问性视角（字幕、音频描述与 WCAG 要求的交叉）见 [文档结构与语义](document-structure-and-semantics.md)。

### 4.4 流媒体语境：为什么原生 video 不够

**结论**：原生 `video.src` 只会「渐进式下载一个完整文件」——起播要等足够前缀、拖动受下载进度限制、**无法自适应码率**。直播/长视频/多码率场景需要 HLS 或 DASH 这类自适应流媒体协议，原生 video 不直接提供。

**机制（点到为止）**：HLS（m3u8 播放列表 + 切片）由 Apple 提出，**Safari 原生支持**（`video.src` 直接给 m3u8）；Chromium 系**原生不支持**，主流方案是 MSE（Media Source Extensions）——把 `video.src` 指向 `URL.createObjectURL(mediaSource)`，由 JS 库（hls.js/dash.js/Shaka Player）负责拉清单、下载分片、喂给解码器，并按带宽切换码率（ABR）。DASH 同理（MPD 清单，全靠 MSE）。DRM 走 EME，超低延迟场景则绕开 HTTP 流改用 WebRTC。这条线的意义在于：**面试答「video 标签为什么不够」时，落点是「自适应码率与分片控制需要清单协议 + MSE，`src` 属性只认完整文件」**；工程选型对比超出本文范围。

---

## 5. iframe：用途与代价

### 5.1 iframe 为什么「重」：成本账

**结论**：iframe 把一整个**文档环境**（独立 Window、Document、渲染树、事件循环视角下的完整页面）嵌进当前页。它是最贵的嵌入元素：内存近似翻倍、网络请求成串、拖慢 load 事件，且同源时与主页面争抢同一个主线程。

| 代价 | 机制 | 依据/边界 |
| --- | --- | --- |
| 内存与计算资源 | 每个浏览上下文是完整文档环境，含独立 DOM/样式/渲染 | MDN iframe 页明确警告（已核对） |
| 独立进程（跨域） | Site Isolation 下跨域 iframe 独立渲染进程：隔离性↑，但进程创建、内存与 IPC 都有成本 | Chromium 架构行为 |
| 主线程争抢（同源） | 同源 iframe 与父页面同渲染进程、同主线程，其 JS 直接挤占父页面交互帧预算 | 同源才共享；跨域被 Site Isolation 隔开 |
| 额外请求 | 子文档自身的 HTML + 其全部子资源再发一轮 | 与父页面共享连接池，高峰互相排队 |
| 拖慢 `load` | `window` 的 load 事件等待**所有** iframe 子文档加载完 | 规范行为；这也是 lazy iframe 的收益来源 |
| 事件不可探测 | iframe 上 `error` 事件永不触发、`load` 即使内容加载失败也触发 | MDN 已核对（防内网探测的安全设计） |

**边界**：iframe 本身**不阻塞**父文档 HTML 解析（解析与子文档加载并行），「慢」体现在资源竞争、load 延迟与内存上——面试时别说成「iframe 阻塞主文档解析」。

**追问：iframe 为什么慢？** 期望答案：三层账——资源层（完整文档环境 + 独立请求串 + 跨域时独立进程）；调度层（load 事件等待全部子文档，同源还共享主线程）；通信层（与父页面的每次交互都要跨浏览上下文边界）。所以第三方嵌入（客服、地图、播放器）的标准做法是 lazy + 按需挂载。

### 5.2 loading="lazy"、srcdoc 与 name：三种轻量用法

**结论**：iframe 有三个低成本杠杆——`loading="lazy"` 把子文档推迟到接近视口；`srcdoc` 用内联 HTML 免掉一次网络请求；`name` 让 iframe 成为链接/表单/`window.open` 的命名目标。

```html
<!-- lazy：第三方嵌入的默认姿势 -->
<iframe src="https://maps.example.com/embed" title="门店位置图"
        width="600" height="400" loading="lazy"
        referrerpolicy="strict-origin-when-cross-origin"
        sandbox="allow-scripts allow-same-origin allow-popups"></iframe>

<!-- srcdoc：内联文档，地址为 about:srcdoc，相对 URL 以父文档为基 -->
<iframe srcdoc="<p>Hello from srcdoc</p>" title="示例框架" sandbox></iframe>
```

**机制与边界**（MDN 已核对）：

- `loading="lazy"`：推迟到「浏览器计算的距离接近可视视口」。**禁用 JS 时不生效**（按 eager 处理）——这是反追踪设计：若禁 JS 仍懒加载，站点可用「按滚动位置分发 iframe 请求」探测用户滚动深度。
- `srcdoc` 内容**覆盖 `src`**；与 `sandbox` 搭配可用于展示用户生成内容（框架内脚本被沙箱限制）。转义规则是双重转义：先做普通 HTML 转义，再把其中的 `&` 写成 `&amp;`、引号写成对应实体。
- `name`：iframe 命名后可被 `<a target>`、`<form target>`、`window.open(url, name)` 定向；同时成为 `window[name]` 的引用入口。
- `sandbox` 的令牌集合（`allow-scripts`/`allow-same-origin`/`allow-popups`/`allow-top-navigation` 等）与 **`allow-scripts + allow-same-origin` 组合同源时等于没有沙箱**（子文档可自己摘掉 sandbox 属性）——安全机制展开见 [HTML 与安全](html-and-security.md)。

### 5.3 parent 与 iframe 通信：postMessage 与 origin 校验

**结论**：跨文档（尤其跨域）通信的唯一标准通道是 `window.postMessage`，安全模型是**双向 origin 校验**：发送方指定目标 origin（不写 `*`），接收方验证 `event.origin` 后才处理数据。同源 iframe 可以直接访问 `contentWindow` 的 DOM/变量，但**跨域 iframe 的 `contentWindow` 只剩 postMessage 等少数能力**（同源策略边界）。

```mermaid
sequenceDiagram
    participant P as 父页面（parent.example）
    participant F as iframe（child.example）
    P->>F: frame.contentWindow.postMessage(msg, "https://child.example")
    F->>F: 收到 message 事件，校验 event.origin === "https://parent.example"
    F-->>P: event.source.postMessage(reply, "https://parent.example")
    P->>P: 校验 event.origin 后再处理 reply
```

```js
// 父页面发送
const frame = document.querySelector('iframe');
frame.contentWindow.postMessage({ type: 'resize', height: 320 }, 'https://child.example');

// iframe 内接收（子文档自己的脚本）
window.addEventListener('message', (event) => {
  if (event.origin !== 'https://parent.example') return;   // 第一道闸：来源校验
  if (event.source !== window.parent) return;              // 可选：确认来自预期窗口
  if (event.data?.type === 'resize') document.body.style.height = event.data.height + 'px';
});
```

**边界与代价**：

- **`event.origin` 是唯一可信字段**：`event.data` 可被任何同源内嵌页伪造，`event.source` 也可用于二次确认，但 origin 不校验等于对任意父页面开门。
- 目标 origin 写 `*` 意味着「不关心谁收到」——敏感数据绝不 `*`；接收侧同理，先校验再解析 `JSON.parse(event.data)`，防异常输入。
- iframe 的高度自适应、登录态传递等典型场景都建立在这条通道上；`postMessage` 的注入面与 `sandbox` 绕过等安全细节见 [HTML 与安全](html-and-security.md)。

**追问：postMessage 怎么安全收发？** 期望答案：发送带明确 `targetOrigin`（禁 `*` 传敏感数据）；接收校验 `event.origin` 白名单后才处理 `event.data`，并对 data 做类型/格式校验；需要时用 `event.source` 回消息而不是缓存窗口引用。

### 5.4 referrerpolicy、SEO 与无障碍

**结论**：iframe 的三个「附带成本」常被忽略——Referrer 泄漏面、SEO 归属不确定、读屏不可见（无 title 时）。

- **`referrerpolicy`**：控制加载子文档时发出的 `Referer` 头，取值与其他元素一致（`no-referrer`/`origin`/`strict-origin`/`strict-origin-when-cross-origin`（**默认**）/`unsafe-url` 等）。嵌入第三方页面时显式收紧是常态（如 `origin` 或 `no-referrer`），防 URL 路径外泄。
- **SEO**：iframe 内是**独立文档**，Google 对框架内容的抓取支持有限（其指南历史版本多次建议避免用 frames 展示内容）——iframe 内容「可能不被索引、不出现在搜索结果」，若必须用，应提供指向内容的可抓取链接。若被嵌入方想控制索引，Google 2022 年 1 月推出了 `indexifembedded` robots 指令：与 `noindex` 组合使用时，「单独不索引、被嵌入时允许索引」（Google Search Central Blog）。原则：**主内容绝不放 iframe**。
- **无障碍**：`title` 属性给 iframe 一个可访问名称，读屏用户靠它判断「这个框架是什么」，多个框架的页面尤其关键（MDN 无障碍节已核对）；不加 title，用户必须进入框架内部才能弄清内容。语义与读屏的完整展开见 [文档结构与语义](document-structure-and-semantics.md)。

```html
<iframe src="https://comments.example.com/embed"
        title="本文评论区"
        loading="lazy"
        referrerpolicy="origin"></iframe>
```

---

## 6. 其他嵌入：object/embed、SVG、canvas

### 6.1 object/embed 的过时现状

**结论**：`embed` 与 `object` 仍在规范里（WHATWG HTML §4.8.6/§4.8.7），但它们存在的理由——**浏览器插件**（NPAPI 架构、Flash，2020 年底终止支持）——已经消亡。今天它们剩下的合法用途极窄：`object` 内嵌 PDF（浏览器内置阅读器）与「资源不可用时展示回退内容」的机制，`embed` 同类。新代码几乎总应优先 iframe（嵌页面）、img/video（媒体）或专门组件。

| 元素 | 独特能力 | 现状 |
| --- | --- | --- |
| `object` | 子内容作为回退；`param` 传参；`type` 声明 MIME | 插件生态死亡后仅剩 PDF/回退场景 |
| `embed` | 无回退内容、无参数机制 | 历史包袱为主，新代码无理由选用 |

### 6.2 inline SVG 与 img 引用 SVG

**结论**：同一段 SVG，内联（写在 HTML 里）和 `<img src="x.svg">` 是**两种安全与样式边界完全不同的东西**：内联 SVG 是文档的一部分（可被页面 CSS/JS 操纵、内部脚本会执行）；作为 img 引用则是「一张图片」——内部脚本不执行、外部资源不加载、页面 CSS 进不去，换来的是独立缓存与天然的脚本隔离。

| 维度 | inline SVG | img 引用 .svg |
| --- | --- | --- |
| 页面 CSS/变量（currentcolor、主题） | 可作用 | 不可（文档边界隔离） |
| SVG 内部脚本 | **执行**（注意 XSS 面：用户可控 SVG 必须消毒） | **不执行**，外部引用也不加载 |
| 缓存与复用 | 随 HTML，无法独立缓存 | 独立文件，浏览器缓存、多页复用 |
| JS 操纵节点（动画、交互） | 可以 | 不可以 |
| 典型用途 | 图标系统（配合 `<symbol>`/`<use>` sprite）、需主题色/动效的图形 | 插画、静态示意图（安全省心） |

选型口诀：**要操纵选内联，要缓存选引用**；用户上传的 SVG 无论哪种方式都要消毒——SVG 本质是 XML，可携带脚本与外部引用。

### 6.3 canvas / video / img 一句话对比

**结论**：img 是「声明一张图」，video 是「声明一段时间轴媒体」（解码器托管、seek/播放控件现成），canvas 是「一块可编程像素画布」（无时间轴、无解码托管，每帧自己画）。三者可互转：video/canvas 均可通过 `drawImage` 进 canvas，`canvas.captureStream()` 可变成视频流。选型看「谁来负责渲染」——静态内容选 img，标准播放选 video，逐帧程序化绘制（游戏、可视化）选 canvas。

---

## 7. 性能与排查

### 7.1 LCP 主元素：fetchpriority、preload 与 lazy 的取舍

**结论**：首屏大图几乎总是 LCP 元素，优化顺序固定：**① 别加 `loading="lazy"`；② 确保它被浏览器尽早发现（HTML 直出优于 JS 注入）；③ 仍不够时 `<link rel="preload">` 提前发起 + `fetchpriority="high"` 提升优先级**。两个提示属性分工不同：preload 决定「**什么时候开始**请求」，fetchpriority 决定「**排多前**」。

```html
<head>
  <!-- LCP 图在首屏 HTML 里时，通常不需要 preload；适用于：CSS 背景图、
       JS 晚发现的图、跨轮播组件等「发现太晚」的场景 -->
  <link rel="preload" as="image" href="hero-1600.avif"
        imagesrcset="hero-800.avif 800w, hero-1600.avif 1600w"
        imagesizes="100vw" fetchpriority="high">
</head>
<img src="hero-1600.avif" fetchpriority="high"
     width="1600" height="900" alt="首屏主视觉">
```

**机制与边界**（MDN fetchpriority 页已核对）：

- `fetchpriority` 取值 `high`/`low`/`auto`（默认），属于「提示」：**优先级本身与提升幅度都是浏览器相关行为**，规范不保证效果；MDN 定位为 Baseline 2024 Newly available（2024 年 10 月起跨浏览器可用）。
- preload 支持 `imagesrcset`/`imagesizes`（与 img 同语法），保证预加载的候选与 img 最终选中的一致——不一致会造成**重复下载**。
- 懒加载图不阻塞 `window` load 且调度靠后，天然与 LCP 冲突（见 2.2）；反之 `fetchpriority="low"` 可以压低轮播第二屏、预加载列表等次要图的优先级。
- 资源提示词（preload/preconnect/优先级调度全景）的机制展开见 [HTML 解析与脚本加载](parsing-and-script-loading.md)。

**追问：preload 和 fetchpriority 是替代关系吗？** 期望答案：不是。preload 把请求起点提前（对「浏览器自己发现不了」的资源有效）；fetchpriority 只调整已发起请求的相对优先级（对「默认优先级判断失误」的资源有效）；LCP 图的完整方案是「不 lazy + 尽早发现 + 必要时两者叠加」。

### 7.2 图片体积选型：格式、尺寸与 CDN

**结论**：图片通常占页面传输量的一半以上，格式选型是收益最大的单项优化；现代默认答案是 **AVIF/WebP 优先（经 picture 格式回退）+ 按槽位裁剪的尺寸 + CDN 转码**。

| 格式 | 有损/无损 | 透明 | 动图 | 定位 |
| --- | --- | --- | --- | --- |
| JPEG | 有损 | ✗ | ✗ | 照片兜底格式，兼容性满分 |
| PNG | 无损 | ✓ | ✗ | 截图、图标、需要无损/透明的场景 |
| WebP | 有损+无损 | ✓ | ✓ | 当前默认：比 JPEG 约省 25~34%（Google 数据），兼容性已普及 |
| AVIF | 有损+无损 | ✓ | ✓ | 压缩率优于 WebP，编码慢；经 picture `type` 回退启用 |
| GIF | 无损 | 1bit | ✓ | 仅作兼容兜底；动图应改用 video（更小更省电） |
| SVG | 矢量 | ✓ | CSS/SMIL | 图标、logo、可缩放图形 |

**尺寸与 CDN**：让图片物理尺寸贴合槽位（srcset 已把这件事交给浏览器）；生产环境由图片 CDN 按 URL 参数或请求特征（`Accept` 头协商格式、Client Hints 上报 DPR/视口宽）动态裁剪转码，`srcset` 的 `w` 描述符与「查询参数裁剪」天然配合——这正是 `w` 方案成为主流的工程原因之一。审计信号：Lighthouse「Properly size images」告警即「下载尺寸 > 渲染尺寸」。

### 7.3 布局抖动与请求排障

**结论**：图片类问题在 DevTools 里都有直接观测点，排查闭环是「指标定位 → 请求验证 → 布局高亮」。

| 工具/入口 | 能看什么 |
| --- | --- |
| DevTools Network 面板 Priority 列 | `fetchpriority` 是否生效、图片实际优先级排队 |
| DevTools Rendering 面板「Layout Shift Regions」 | 实时高亮发生位移的区块（Performance 录制中同样以蓝色区域/Experience 区的 Layout Shift 事件呈现，附单次得分） |
| Performance 面板 | 定位 shift 时刻的布局变更来源（哪张图加载后撑开布局） |
| Lighthouse | 「Defer offscreen images」「Properly size images」「Largest Contentful Paint image was lazily loaded」等图片专项审计 |
| `img.currentSrc` + 设备模拟 | 验证 srcset 在不同 DPR/视口下的选图结果（配合 3.2） |

**实践**：图片优化的度量锚点是 CLS 与 LCP 而非「图片数量」——布局稳定靠 width/height 属性成为肌肉记忆，加载节奏靠 lazy/fetchpriority 分层，二者都不需要引入任何库。

---

## 8. 高频追问集

**Q1：`srcset` 里 `sizes` 写错会怎样？**
期望答案：不报错、静默选偏。浏览器用「w 值 ÷ 槽位宽度」算有效密度：值偏大 → 每屏都拉过大的图浪费带宽；值偏小 → 高分屏发虚；`media-condition` 全不匹配时用最后一项兜底；用 `w` 描述符却缺 `sizes` 违反规范 must，浏览器按 100vw 估算。验证用 `img.currentSrc` 对照预期。

**Q2：为什么首屏大图不要 `loading="lazy"`？**
期望答案：LCP 元素必须尽早请求；lazy 图要等布局完成、由视口距离阈值调度，且不占用请求队列的高优先级——首屏图加 lazy 直接恶化 LCP。Lighthouse 对此有专项审计（LCP image was lazily loaded）。lazy 只属于首屏之外的图，且必须配 width/height。

**Q3：iframe 为什么慢？**
期望答案：它是完整的文档环境——内存与计算资源近似翻倍（MDN 明确警告）；子文档与全部子资源再发一轮请求；`window` 的 load 等待所有 iframe；同源时共享主线程挤占父页面帧预算，跨域时 Site Isolation 独立进程又带来进程与 IPC 成本。缓解：lazy、按需挂载、收窄 sandbox。

**Q4：picture 和 srcset 该用哪个？**
期望答案：默认 img + srcset/sizes（格式回退用 picture 的 `type`，艺术指导用 `media`，两者也可叠加）；高分屏变体明确不要用 picture（MDN），要给浏览器留省流量降级的空间。判断标准：换的是「同一张图的文件/尺寸」还是「不同构图的图」。

**Q5：`width`/`height` 属性和 CSS 尺寸冲突吗？**
期望答案：不冲突、是配合关系——属性声明真实比例（UA 层映射为 aspect-ratio），CSS 控制布局尺寸（`width:100%; height:auto` 是标准组合）；加载前浏览器按比例预留高度，防 CLS。属性比例与图片真实比例不一致才是错的。

**Q6：muted 自动播为什么全平台可用？怎么写才稳？**
期望答案：各浏览器策略都针对「带声打扰」，静音（或无音轨）不在打击面。稳定写法 `muted playsinline autoplay` + 显式解除静音按钮，且必须处理 `play()` Promise 的 reject（NotAllowedError）做降级；注意 Chrome MEI 只在桌面生效、Safari 要求自动播视频可见（滚出即暂停）。

**Q7：postMessage 收发要注意什么？**
期望答案：发送指定精确 `targetOrigin`（敏感数据禁 `*`）；接收先校验 `event.origin` 白名单再解析 `event.data` 并做格式校验；回信用 `event.source`。跨域 iframe 的 `contentWindow` 仅剩 postMessage 等少数入口，这是同源策略的边界而非缺陷。

**Q8：`autoplay="false"` 为什么关不掉自动播放？**
期望答案：autoplay 是布尔属性，语义是「存在即生效」，HTML 布尔属性没有 `="false"` 关闭语法；要关闭必须移除属性。`muted` 同理（`muted="false"` 不解除静音）——这是高频笔误点。

**Q9：inline SVG 和 img 引用 SVG 怎么选？**
期望答案：需要页面 CSS/主题变量、JS 交互、动画 → 内联（注意用户可控 SVG 的脚本消毒）；需要缓存复用、静态展示、脚本隔离 → img 引用（内部脚本不执行）。折中用 `<symbol>`+`<use>` 的 sprite 体系。

**Q10：`loading="lazy"` 自己再用 IntersectionObserver 实现一遍有意义吗？**
期望答案：默认无——原生 lazy 已由浏览器按网络自适应调度且零 JS。需要自定义时机（探测格式后再赋 src、进入动画、埋点、精细提前量）才有价值；实现要点是 rootMargin 提前量、threshold 不设 1、先赋 srcset/sizes 后赋 src、触发后 unobserve。

---

## 9. 参考资料

**规范（WHATWG HTML Living Standard，锚点已逐一核对）**：<https://html.spec.whatwg.org/multipage/>

- §4.8 Embedded content：[§4.8.1 The picture element](https://html.spec.whatwg.org/multipage/embedded-content.html#the-picture-element)、[§4.8.2 The source element](https://html.spec.whatwg.org/multipage/embedded-content.html#the-source-element)、[§4.8.3 The img element](https://html.spec.whatwg.org/multipage/embedded-content.html#the-img-element)（属性表、lazy 加载语义、width/height 防抖建议原文）
- srcset/sizes 机制（w→有效像素密度换算、x/w 互斥、sizes 解析、sizes=auto）：[Images 章节](https://html.spec.whatwg.org/multipage/images.html#source-set)（dev 版 <https://html.spec.whatwg.org/dev/images.html>）
- iframe/embed/object：[iframe-embed-object.html](https://html.spec.whatwg.org/multipage/iframe-embed-object.html) 内锚点 `#the-iframe-element` / `#the-embed-element` / `#the-object-element`；video/audio/track 在 [media.html](https://html.spec.whatwg.org/multipage/media.html) 的 `#the-video-element` / `#the-audio-element` / `#the-track-element`

**MDN（行为与兼容佐证）**：

- img/picture/video/iframe：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img>、[picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/picture)（两用途、坑位清单）、[video](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/video)（preload 提示语义、多 source 匹配）、[iframe](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe)（title 无障碍、lazy 反追踪、srcdoc、referrerpolicy、资源警告、load/error 事件行为）
- longdesc 废弃与替代：<https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/longDesc>
- fetchpriority（取值、Baseline 2024、与 preload 的关系）：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/fetchpriority>

**浏览器官方策略与工程文档（已核对）**：

- Chrome 自动播放策略（MEI、iframe 委托、Play() Promise）：<https://developer.chrome.com/blog/autoplay>
- WebKit iOS 视频策略（muted/无音轨自动播、可见性、playsinline）：<https://webkit.org/blog/6784/new-video-policies-for-ios10/>
- 浏览器级图片懒加载（阈值、兼容版本、最佳实践）：<https://web.dev/articles/browser-level-image-lazy-loading>

**搜索引擎官方（SEO 部分）**：

- Google 网站管理员指南对 iframe 内容的表态与「提供文本链接」建议（Search Central 文档）
- `indexifembedded` robots 指令（2022-01，Google Search Central Blog：New robots tag: indexifembedded）：<https://developers.google.com/search/blog/2022/01/new-robots-tag-indexifembedded>

**兄弟专题（真正相关处）**：[总结](summary.md)、[HTML 解析与脚本加载](parsing-and-script-loading.md)（preload/资源提示词全景）、[文档结构与语义](document-structure-and-semantics.md)（alt 与语义、媒体可访问性）、[HTML 与安全](html-and-security.md)（iframe sandbox 与 postMessage 安全细节）。

---

## 附：一页速记

**img 基础**
1. `src`/`srcset` 必有其一；alt 三写法：功能图写行为、装饰图写空串、复杂图短 alt + 长描述（longdesc 已废弃 → aria-describedby/链接）。
2. width/height 属性 → UA 层 aspect-ratio → 加载前预留高度防 CLS；标准组合 `width:100%; height:auto`；比例必须与真实图片一致。
3. `decoding=async` 提示异步解码；跨域图进 canvas 必须 `crossorigin`，否则画布污染。

**懒加载**
4. `loading=lazy`：按视口距离调度（Chrome 4G 1250px/慢网 2500px，硬编码），不阻塞 window load；Chrome 77/Edge 79/Firefox 75/Safari 15.4。
5. 首屏图绝不 lazy（LCP）；lazy 必配 width/height（否则占位 0×0：懒加载失效 + CLS 双输）；display:none 不加载、opacity:0 会加载。
6. 自实现 IO 四要点：rootMargin 提前量、threshold 不设 1、先 srcset/sizes 后 src、unobserve。

**响应式**
7. `x`（固定尺寸 + 倍率屏）与 `w`+`sizes`（视口自适应）互斥；只要写了 srcset，src 就不参与选图（仅旧浏览器回退），w 方案 sizes 必须；无描述符 ≡ 1x。
8. 选图 = sizes 解析出槽位宽 → 有效密度 = w/槽位 → 与 DPR×缩放比较取最接近；实现层再参考网络/内存；验证看 `currentSrc`。
9. picture 两用途：`type` 格式回退、`media` 艺术指导；高分屏变体用 srcset 别用 picture；sizes 只对 w 生效；sizes 写错静默选偏（偏大费流量、偏小发虚）。

**媒体**
10. 布尔属性没有 `="false"`：autoplay/muted/loop 存在即生效；preload 只是提示（建议 metadata）；多 source 取第一个认识的，全败才在 video 上 error。
11. 自动播：muted（或无音轨）+ playsinline 全平台可用；Chrome 带声靠域交互/MEI（仅桌面）/主屏安装，`allow="autoplay"` 可委托给 iframe；Safari 要求自动播可见、滚出即暂停；永远处理 `play()` 的 Promise reject。
12. 原生 video 只认完整文件；自适应码率靠 HLS/DASH（Safari 原生 HLS，Chromium 靠 MSE + hls.js/dash.js），字幕用 track 的 WebVTT。

**iframe**
13. iframe = 完整文档环境：内存近似翻倍、独立请求串、load 事件等它、同源共享主线程（跨域独立进程）；不阻塞父文档解析，但拖慢 load。
14. 三杠杆：`loading=lazy`（禁 JS 时失效——反追踪设计）、`srcdoc`（about:srcdoc，双重转义）、`name`（被 a/form/window.open 定向）。
15. 通信唯一标准通道 postMessage：发送带精确 targetOrigin，接收校验 `event.origin` 再碰 data；sandbox 的 allow-scripts+allow-same-origin 同源组合等于没沙箱。
16. referrerpolicy 默认 strict-origin-when-cross-origin；SEO：iframe 是独立文档、框架内容抓取支持有限（indexifembedded+noindex 是被嵌方开关）；无障碍必写 title。

**嵌入选型**
17. object/embed 的插件理由已死（NPAPI/Flash 终结），仅剩 PDF 与回退内容场景。
18. SVG：内联可被 CSS/JS 操纵但内部脚本会执行；img 引用脚本不执行、可缓存、CSS 进不去——要操纵选内联，要缓存选引用。
19. img=声明一张图，video=时间轴媒体，canvas=可编程像素；互转靠 drawImage/captureStream。

**性能**
20. LCP 图四连：不 lazy、HTML 尽早出现、必要时 preload（带 imagesrcset）+ fetchpriority=high；preload 管「何时开始」，fetchpriority 管「排多前」。
21. 格式默认 AVIF/WebP + picture 回退，尺寸贴合槽位 + CDN 裁剪；排查锚点：Network Priority 列、Rendering 面板 Layout Shift Regions、Lighthouse 图片专项审计。

**一句话**
> 响应式图片的全部复杂度都在「把选择权交给浏览器」（srcset/sizes/picture 只是给浏览器喂信息），iframe 的全部代价都在「嵌入了完整文档」——前者别抢浏览器的决定，后者先算资源账再决定嵌不嵌。
