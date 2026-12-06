# HTML 常见面试题总结

> 一句话概括：HTML 面试考的从来不是"背标签"，而是**语义化、解析与加载时序、媒体与表单、可访问性与安全**这套"文档即界面"的机制——你能不能讲清它**如何工作、在哪里出坑、工程上怎么取舍**。

预计阅读时间：大约 60 分钟

**版本基线**：以 WHATWG HTML Living Standard（2025~2026 浏览器稳定实现）为基线，规范锚点引用 WHATWG 章节名（个别核验过的章节号注明）与 MDN，兼容性行为单独注明浏览器与版本，未核对的写「未验证」。

本文按面试真实提问顺序组织：语义化与文档结构 → 解析与脚本加载 → 图片与嵌入 → 表单 → 存储与可访问性 → Web Components 与交互新元素 → 安全 → 工程踩坑 → 快问快答。每题给出**一句话结论 + 展开要点 + 追问方向**，机制与兼容性细节交给对应专题（相对链接），方便临场组织语言。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"`defer` 和 `async` 有什么区别"，答"defer 等解析完，async 下载完就跑"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> `<script>` 默认**下载和执行都阻塞 HTML 解析**——解析器遇到它必须停下来。`defer` 把执行推迟到解析完成后、DOMContentLoaded 之前，且保序；`async` 下载完立即执行，不保序。**`type="module"` 默认就是 defer 语义，还可以再叠加 async 改成"下载完即执行"**。工程里依赖 DOM 的脚本一律 defer 或 module，第三方统计用 async，首屏用不到的库动态 `import()`——这套组合是我们首屏 DCL 提前的主要来源。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | 行内块区别、input 类型、label 怎么关联 | 熟悉日常标签与属性 |
| 懂不懂机制 | defer/async 时序、DOM 怎么构建、DCL 何时触发 | 能讲清解析模型 |
| 能不能扛事 | CLS 怎么修、富文本 XSS 怎么防、iframe 卡顿怎么治理 | 有排查思路与工程预案 |
| 有没有判断力 | 该不该用 Web Components、dialog 还是 popover、cookie 还是 localStorage | 能说"选什么、为什么、代价是什么" |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.1~2.3、3.2~3.3、4.1、5.1~5.2、7、12 快问快答 |
| 中级（1~3 年） | 2.4、3.1/3.4、4.2~4.5、5.3~5.5、8、9.3、10.1~10.2 |
| 高级（3 年+） | 6、9.1~9.2、10.3~10.4、11 全部 |
| 选型/架构 | 11.1~11.4，重点看每节的"边界"段落 |

### 0.4 本主题专题目录

本主题按「一份总结 + 若干专题」组织，本文给结论与展开要点，机制深挖见下表：

| 专题 | 文件 | 一句话内容 |
| --- | --- | --- |
| [文档结构、head 与语义化](document-structure-and-semantics.md) | document-structure-and-semantics.md | DOCTYPE、渲染模式、head 全家桶、语义化标签与 SEO、行内/块级与替换元素、全局属性 |
| [解析、脚本加载与渲染阻塞](parsing-and-script-loading.md) | parsing-and-script-loading.md | HTML 解析与 DOM 构建、defer/async/module、预加载扫描器、DOMContentLoaded 时序 |
| [图片、媒体与嵌入内容](media-and-embeds.md) | media-and-embeds.md | alt、srcset/sizes/picture、video/audio 与自动播放策略、iframe 代价与懒加载 |
| [表单与用户输入](forms-and-validation.md) | forms-and-validation.md | form 提交流程、input 类型、Constraint Validation、autocomplete、GET/POST 提交 |
| [可访问性与 ARIA](accessibility-and-aria.md) | accessibility-and-aria.md | 语义化与 a11y、alt 决策树、ARIA 第一规则、tabindex、焦点管理、live region |
| [Web Components 与现代 HTML](web-components-and-modern-html.md) | web-components-and-modern-html.md | 三件套、dialog/popover/inert、Web Storage/History 等 HTML5 API 家底 |
| [HTML 与前端安全](html-and-security.md) | html-and-security.md | HTML 转义与 XSS、CSP、iframe sandbox、rel=noopener、Trusted Types |
| 高频面试题速记（80% 场景版） | [interview-high-frequency.md](interview-high-frequency.md) | 只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

### 0.5 本文目录

1. 基础认知
2. 语义化与文档结构
3. 解析与脚本加载
4. 图片、媒体与嵌入
5. 表单与用户输入
6. HTML5 新特性盘点
7. 客户端存储：cookie vs Web Storage
8. 可访问性与 ARIA
9. Web Components 与交互新元素
10. HTML 与前端安全
11. 工程踩坑与选型
12. 快问快答 40 题
13. 答题模板与反问
14. 参考资料

---

## 1. 基础认知

### 1.1 HTML 是什么

**结论**：HTML 是**声明式、带容错语义的结构标记语言**——它描述"文档里有什么"（结构 + 语义 + 嵌入资源的加载声明），把样式与行为交给 CSS/JS；浏览器对它的解析是**增量且容错**的。

- 经典分工是"HTML 结构、CSS 表现、JS 行为"，但 HTML 早已不只有骨架：`alt`、`loading`、`rel`、`inert`、`popover` 这些属性本身就是**行为与策略约定**——HTML 在变厚，很多"以前靠 JS"的事正在被一行属性收编。
- HTML 两大特性常被当考点：**容错**（标签写错不白屏，解析器有确定性恢复规则）与**声明式**（`loading="lazy"`、`popover` 一行属性顶一段 JS）。

**追问：为什么 HTML 不像 XML 那样严格报错？**
历史兼容（90 年代的标签汤必须能渲染）+ 网页健壮性优先。代价是大量错误被静默消化，错误发现只能靠校验器和评审，而不是解析器报错。

### 1.2 标准与版本：Living Standard

**结论**：现在唯一的 HTML 标准是 **WHATWG HTML Living Standard**；W3C 的 HTML5（2014 Recommendation）/5.1/5.2（2017-12，W3C 最后一版 HTML）已成历史，2019 年 W3C 与 WHATWG 签署备忘录后，HTML 标准全面移交 WHATWG，不再有版本号。

- "HTML5 是 2014 年的标准"对，"现在是 HTML5.3 / HTML6"错——Living Standard 持续滚动更新，新能力以浏览器实现为准（dialog、popover 都是"HTML5 之后"进入平台的）。
- 面试口径：标准由 WHATWG 维护；说"HTML5"指的应是 2014 前后进入平台的那批能力，而不是当前标准名。

**追问：ECMAScript 也是滚动更新吗？**
不是，ECMA-262 每年出快照版本（ES2025…）；HTML 是真正持续滚动的 Living Standard。两套节奏的差异本身就是"你跟没跟过标准"的考点。

### 1.3 本文版本基线

- 以 **WHATWG HTML Living Standard（2025~2026 浏览器稳定实现）** 为基线；规范锚点引用 WHATWG multipage 章节名，个别本次核验过的章节号会注明。
- 兼容性行为注明浏览器与版本（Chrome / Firefox / Safari），数据以 MDN / caniuse 为准；记不清或未逐一核对的条目明确写"未验证"，不编造规范章节号与 API。

---

## 2. 语义化与文档结构

### 2.1 语义化是什么、有什么用

**结论**：语义化 = **用含义匹配内容的元素**（`nav`/`main`/`article`/`time`/`button`），而不是"什么都用 div/span"；它让浏览器、搜索引擎、辅助技术**不读你的 CSS/JS 就能理解结构**。

四个受益方：

| 受益方 | 拿到什么 |
| --- | --- |
| 搜索引擎 | 结构信号、富摘要、图片搜索（alt） |
| 屏幕阅读器 | 隐式 landmark 与 role（`<nav>` 自带 navigation） |
| 浏览器 | 默认样式、键盘行为、表单校验 |
| 开发者 | 可读、可维护、评审有话可说 |

- 语义化的隐式语义即 ARIA：`<button>` 自动 role="button" 且带键盘行为——**这些是免费的，div 全要手写**（8.1、8.2 的机制面）。
- 价值边界：CSR 应用初始 HTML 语义密度低，SSR/SSG 把语义还回来——语义化从"代码洁癖"变成 SEO 真金白银。

**追问：main、section、article 怎么选？**
article = 抽出来单独发表仍成立；section = 按主题分块（通常有自己的 heading）；div = 纯粹为样式分组。判断标准是"脱离页面后有没有独立意义"。

### 2.2 DOCTYPE 与三种渲染模式

**结论**：DOCTYPE 的唯一作用是**让浏览器进入标准渲染模式**；不写或写错会掉进怪异模式，布局行为回退到 Navigator 4 / IE5 时代。

- 三种模式：**quirks（怪异）/ limited-quirks（原 almost standards，仅少量怪异）/ no-quirks（标准）**——MDN 术语已更新，答老的"标准/准标准/怪异"也可以。
- 检查方式：`document.compatMode` —— `"BackCompat"` 是怪异模式，`"CSS1Compat"` 是非怪异。
- `<!doctype html>` 必须**位于文档最前面**；MDN 明确：它的作用只有切模式，浏览器从不为别的目的用它。
- 怪异模式的常见差异：IE5 风格盒模型计算（width 计入 padding/border）、表格单元格字号不继承 body、行内元素垂直对齐与图片底部空隙等——**逐条清单未验证**，以 WHATWG 渲染章节 Quirks 一节与 MDN 为准。
- XHTML 语境：以 `application/xhtml+xml` 送达的文档永远是标准模式、不需要 DOCTYPE；以 `text/html` 送达则必须写。

**追问：为什么老页面写一长串 XHTML DTD 反而可能进 limited-quirks？**
部分带 URL 的过渡型 DTD 触发 limited-quirks。现代答案只有一个：永远 `<!doctype html>`。模式差异与 head 全家桶详见 [文档结构、head 与语义化](document-structure-and-semantics.md)。

### 2.3 head 里应该放什么

**结论**：head 是**元数据区**——编码、视口、标题描述、样式与脚本的加载策略、图标与社交分享；它不渲染内容，却决定**编码正确性、SEO 与首屏性能**。

| 内容 | 要点 | 常见坑 |
| --- | --- | --- |
| `<meta charset="utf-8">` | 必须落在文档**前 1024 字节**内 | 放晚了编码探测失败 → 乱码 |
| viewport | `width=device-width, initial-scale=1` | Safari/iOS 引入的行业惯例；缺失时移动端按约 980px 布局再缩小 |
| title | 每页唯一，SEO 与无障碍第一信号 | 全站同名 |
| meta description | 不影响排名但影响点击率 | 抄正文不如写摘要 |
| link | stylesheet、icon、preload/preconnect/modulepreload | preload 与实际加载不匹配会告警甚至重复加载 |
| OG / Twitter meta | 分享卡片图与标题 | 缺失时社交平台抓不到图 |

- script 默认阻塞解析（第 3 章），所以 head 里放"必须早确定/早执行"的元数据与资源声明，其余脚本 defer 或放 body 末尾。

**追问：为什么 charset 必须那么靠前？**
解析器按字节流工作，编码必须在大量解码开始前确定，1024 字节是规范给的上限。head 各成员职责与取舍详见 [文档结构、head 与语义化](document-structure-and-semantics.md)。

### 2.4 行内、块级、行内块与现代视角

**结论**："行内/块级"是 HTML 教科书分类与 CSS display 的交叠：**元素显示行为最终由 CSS `display` 决定**；`<img>` 这类"行内却可设宽高"的，本质是**替换元素（replaced element）**有固有尺寸参与布局。

| 分类 | 默认 display | 特征 | 典型元素 |
| --- | --- | --- | --- |
| 块级 | block | 独占一行、可设宽高 | div/p/h1/ul/li |
| 行内 | inline | 不换行、宽高无效、水平 padding/margin 有视觉陷阱 | span/a/strong/em/code |
| 行内块 | inline-block | 不换行 + 可设宽高 | 现代代码里多由显式 CSS 产生 |
| 替换元素 | 多为 inline | 内容被外部资源/固有尺寸替换，**可设宽高** | img/video/iframe/input/canvas |

- HTML 规范按**内容模型**分类元素（flow / phrasing 等），CSS 才管 display——"img 是行内元素"与"img 能设宽高"并不矛盾。
- 现代 CSS 里 flex/grid 子项会被**块化**，行内/块级之分在布局容器中进一步弱化；真正要背的是"哪些场景 inline 的宽高会失效"。

**追问：为什么给 span 设 height 没反应？**
非替换行内元素的 width/height 不生效；想要"不换行 + 可设宽高"用 inline-block，或直接交给 flex 布局。完整辨析与替换元素清单见 [文档结构、head 与语义化](document-structure-and-semantics.md)。

---

## 3. 解析与脚本加载

### 3.1 浏览器怎么把 HTML 变成 DOM

**结论**：WHATWG 把 HTML 解析定义成**状态机算法**：字节流 → 解码为字符 → 分词器（tokenizer）切 token → 树构建（tree construction）生成 DOM；**边解析边渲染，容错规则写死在标准里**。

- 两级流水线：tokenization 处理标签/属性/文本；tree construction 把 token 变节点，并处理隐式闭合与嵌套纠正——`<p><div>` 这类错误会被算法确定性恢复，各家结果一致。
- **增量性**：解析到一半 DOM 已可用，首屏可以渐进渲染；这也是 `document.write` 能"注入当前位置"的历史根源（现代不用）。
- **容错 ≠ 免疫**：解析器恢复错误的同时，DOM 结构可能已偏离预期（嵌套错位、属性丢失），CSS 选择器与 JS 查询随之失效——校验器仍有价值。

**追问：HTML 和 XML 解析的最大区别？**
XML 遇错即停，HTML 按规范恢复。这也是当年"XHTML 严格模式"没流行起来的工程原因——健壮性输给了可用性。解析算法与容错清单见 [解析、脚本加载与渲染阻塞](parsing-and-script-loading.md)。

### 3.2 script 的 defer / async / module

**结论**：默认（无属性）classic 脚本**下载与执行都阻塞解析**；`defer` 推迟执行到解析完成后（保序）；`async` 下载完立即执行（不保序）；**`type="module"` 默认 defer 语义，可再叠加 async**。

| 写法 | 下载 | 执行时机 | 执行顺序 | 是否阻塞 DCL |
| --- | --- | --- | --- | --- |
| classic 默认 | 阻塞解析 | 下载完立即 | 保序 | 是 |
| classic + defer | 并行 | 解析完成后、DCL 前 | **保序** | **是**（须先执行完） |
| classic + async | 并行 | 下载完立即 | **不保序** | 否 |
| module | 并行 | 默认 defer 语义 | 保序 | 是（async 可打破） |
| module + async | 并行 | 下载完立即 | 不保序 | 否 |

- 动态插入的脚本（`createElement('script')`）默认 **async 行为**；要保序需显式 `script.async = false`。
- module 额外带来：强制 CORS、代码体严格模式、顶层 this 为 undefined、import/export——它是浏览器 ESM 的入口（模块机制详见 [模块系统：CommonJS 与 ESM](../javascript/modules-commonjs-and-esm.md)）。

**追问：defer 的脚本一定在 DCL 前执行完吗？**
规范如此：defer/module 脚本执行完才触发 DOMContentLoaded；但 defer 脚本里又动态插入的 async 脚本，DCL 不会等它。时序推导见 [解析、脚本加载与渲染阻塞](parsing-and-script-loading.md)。

### 3.3 DOMContentLoaded 与 load

**结论**：**DOMContentLoaded = DOM 解析完成 + defer/module 脚本执行完毕**；**load = 全部资源（图片、iframe 等）就绪**。图片不阻塞 DCL，但阻塞 load。

- async 脚本不阻塞 DCL；DCL 之后动态插入的脚本照常执行。
- 需要"DOM 好了就跑"的逻辑挂 DCL；需要"连图带全部资源"的（统计、分享组件）挂 load。
- 性能视角：DCL 反映"主文档 + 关键 JS"的时间，load 会被慢图拖死——非首屏图 lazy 化能显著提前 load（4.3，规范明确懒加载图不延迟 load）。

**追问：框架应用里讨论的还是 DCL 吗？**
SSR 场景 DOM 已在 HTML 里，DCL 即可水合；CSR 场景 DOM 本身由脚本构建，讨论的重点变成"入口脚本何时能跑"（3.2）。

### 3.4 渲染阻塞与预加载扫描器

**结论**：阻塞渲染的是**同步 JS 与样式表**——CSS 不阻塞解析但阻塞渲染（等 CSSOM，避免无样式闪烁 FOUC）；浏览器用**预加载扫描器（preload scanner）**在主解析器等待时提前发现并下载后续资源——这一行为 WHATWG 已以 §13.2.8 Speculative HTML parsing 规范化（并限定只预取标记内声明的资源，运行时注入的不在其列）。

- media 不匹配的样式表不阻塞渲染；关键 CSS 内联 + 非关键样式异步是标准套路。
- 扫描器的意义：即便 script 挡住主解析器，后面的 CSS/图片已被提前下载——但**它不能替代 defer**，脚本执行仍会阻塞。

**追问：CSS 为什么没有 defer？**
CSS 没有 defer 属性；替代思路是 media 拆分、关键内联 + 异步加载非关键样式。首屏优化完整清单见 11.2 与 [解析、脚本加载与渲染阻塞](parsing-and-script-loading.md)。

---

## 4. 图片、媒体与嵌入

### 4.1 alt 与图片可访问性

**结论**：alt 是**图片的文本替身**：装饰图明确 `alt=""`，信息图写等价描述，功能图（链接内图标）描述动作——**省略 alt 属性**会让屏幕阅读器回退读文件名，是最常见的可访问性 bug。

- `alt=""`（已知装饰、请跳过）与"没有 alt"（信息缺失）语义完全不同。
- alt 同时服务 SEO 与图片搜索。

**追问：alt 的完整决策树？**
装饰/信息/功能/复杂图表各有走法，见 [可访问性与 ARIA](accessibility-and-aria.md) 与 [图片、媒体与嵌入内容](media-and-embeds.md)。

### 4.2 width/height 与 CLS

**结论**：给 img/video 写上 **width/height 属性**，浏览器在图加载前就知道宽高比、预留空间，**消除布局偏移（CLS）**——CSS 仍可覆盖显示尺寸，属性只负责提供 aspect-ratio 信息。

- WHATWG 规范明确鼓励：即使 CSS 设了宽高，也保留属性来提供宽高比。
- 这是 HTML 侧成本最低的性能优化之一，配合 `aspect-ratio` 使用。

**追问：CSS 里 `width:100%; height:auto` 还需要属性吗？**
更需要——浏览器用属性推导宽高比，auto 才能在加载前正确占位。

### 4.3 loading="lazy"

**结论**：`loading="lazy"` 让**视口外**的 img/iframe 延迟到接近可视时再加载；规范明确**懒加载资源不延迟 load 事件**。兼容：Chrome 77+ / Firefox 75+ / Safari 15.4+（2022-03 三大引擎齐备）。

- **不要懒加载首屏/LCP 图片**——会推迟最大内容绘制；首屏保持默认 eager。
- 规范实现基于 lazy load intersection observer；脚本被禁用时懒加载不生效（防追踪设计）。
- 失败模式：没预留尺寸 → 滚动时布局塌陷跳动，与 4.2 组合使用。

**追问：懒加载影响 SEO 吗？**
Google 官方确认支持 `loading="lazy"` 图片收录；风险在"滚动才插入 img 且依赖 JS"的自制方案。

### 4.4 srcset / sizes / picture

**结论**：两套响应式方案分工明确：**srcset + sizes 做"同一张图的分辨率切换"**（按视口与屏幕密度选文件）；**picture 做"艺术指导"**（按条件换不同裁剪、格式或内容）。

| 方案 | 场景 | 语法要点 |
| --- | --- | --- |
| srcset + x 描述符 | 固定布局 + 高分屏 | `srcset="a.jpg 1x, b.jpg 2x"` |
| srcset + w + sizes | 响应式宽度 | sizes 是"图会被渲染成多大"的声明 |
| picture > source | 艺术指导 / AVIF·WebP 降级 | `media`/`type` 条件匹配，img 兜底 |

- picture 的 source 全部不匹配时回落到 img 的 src——img 永远是最后防线，alt 也写在 img 上。
- AVIF/WebP 用 `type` 切换；Safari 对 AVIF 支持起步较晚（具体版本未验证，落地查 caniuse）。

**追问：sizes 写错会怎样？**
浏览器按错误的 sizes 选出过大或过小的文件，白耗流量或发糊图；它声明的是**你的 CSS 布局**，不是图片自然宽度。

### 4.5 iframe：用途、代价与 sandbox

**结论**：iframe 是**嵌套浏览上下文**——第三方嵌入（支付/地图/视频/广告）、沙箱隔离的载体；代价是**一份独立文档**：独立加载、独立解析开销、拖慢 load，默认**能力无限制**（可弹窗、可导航 top、同源时可访问父页面）。

- `loading="lazy"` 对 iframe 同样有效（视频嵌入标配）；iframe 的加载计入 window load。
- `sandbox` 属性：**无值 = 全限制**，按 token 逐条放行（allow-scripts / allow-same-origin / allow-forms / allow-popups / allow-modals 等）；**allow-scripts + allow-same-origin 同时给等于没沙箱**——嵌入方自己就能移除限制。
- 配套：`referrerpolicy`、`allow`（权限策略）、跨源通信用 postMessage 并校验 origin。

**追问：iframe 与父页面怎么通信？**
同源可直访 contentDocument；跨源只能 postMessage，且不校验 origin 是经典事故。沙箱与安全细节见 [HTML 与前端安全](html-and-security.md)、媒体嵌入全景见 [图片、媒体与嵌入内容](media-and-embeds.md)。

---

## 5. 表单与用户输入

### 5.1 form 提交流程与 GET/POST

**结论**：submit 按钮触发**表单提交算法**：约束校验（5.3）→ 构造 entry list → 按 method 与 enctype 编码 → 导航或发送。**GET 把数据拼进 URL（可收藏、受长度限制、会进历史与日志），POST 放进请求体（适合敏感与大数据）**。

| 维度 | GET | POST |
| --- | --- | --- |
| 数据位置 | URL query | 请求体 |
| 编码 | urlencoded | urlencoded / **multipart**（文件）/ text/plain |
| 语义 | 安全、可重复 | 不幂等 |
| 文件上传 | ✗ | ✓（multipart/form-data） |
| 典型用途 | 搜索、筛选 | 登录、下单、上传 |

- SPA 接管提交的标准姿势：onsubmit 里 `preventDefault()`；`formaction`/`formmethod` 可在按钮级覆盖表单级设置。
- `<button>` 默认 `type="submit"`——表单里忘写 `type="button"` 是"一点就提交"的经典坑。

**追问：GET 有长度上限吗？**
规范不设限，实际受浏览器/服务器实现的 URL 长度限制（常见说法 2k~8k，未验证统一数值）；敏感信息放 GET 还会留在历史与服务端日志里。

### 5.2 input 类型与 label 关联

**结论**：`type` 决定**键盘、校验与控件形态**（email/tel/url/number/date/range/color/search…）；label 必须显式关联（`for`+`id` 或包裹式），**点击 label 聚焦控件、屏幕阅读器读出名称**——没有 label 的输入框是可访问性硬伤。

- 类型红利：`type=email` 移动端弹邮箱键盘、自带格式校验；number 配 min/max/step。
- 分组命名：checkbox/radio 用 fieldset + legend。
- `inputmode` 只改虚拟键盘不改校验，与 type 是两回事。

**追问：label 上的 click 会双触发吗？**
点击 label 会模拟控件的 click——label 里再绑 click 要注意重复触发。表单控件全景见 [表单与用户输入](forms-and-validation.md)。

### 5.3 原生校验：Constraint Validation

**结论**：约束校验让浏览器在**提交前**按 required/pattern/min/max/type 等约束自动校验，失败则**拦截提交并提示**；JS 通过 `checkValidity()`（静默）、`reportValidity()`（带 UI）、invalid 事件介入。

- 开关：form 加 `novalidate` 关闭提交校验，自行接管 UI——约束与 CSS `:invalid` 仍然生效。
- 配套：maxlength/minlength、pattern 正则；`:valid/:invalid/:required` 伪类做样式。
- 边界：原生校验只是**第一道防线**，绕过 UI 直接发请求毫无难度，服务端必须再校验。

**追问：原生校验气泡为什么难定制？**
UI 不可完全样式化，工程上常用 novalidate + 自绘错误、约束保留做逻辑。校验全流程与 autocomplete 详见 [表单与用户输入](forms-and-validation.md)。

### 5.4 autocomplete 与输入辅助

**结论**：autocomplete 是**标准化的填写意图词汇表**（name/email/tel/cc-number/one-time-code…），浏览器据此自动填充，对登录、支付、验证码体验提升巨大。

- form 与 input 层级都可设置；`autocomplete=off` 对密码管理器**经常被无视**——浏览器以用户利益优先，这是 UX 博弈而非纯技术开关。
- 好搭档：`inputmode`（虚拟键盘）、`enterkeyhint`、`autofocus`。

**追问：为什么关不掉自动填充？**
规范给的是 hint 语义，实现有自由裁量；想稳定控制就给正确的 autocomplete token 让浏览器填对，而不是对抗它。

### 5.5 disabled 与 readonly

**结论**：**disabled = 控件不可用**：不可聚焦、不可修改、**不随表单提交**；**readonly = 只读但有效**：可聚焦、可复制、**照常提交**。

| 维度 | disabled | readonly |
| --- | --- | --- |
| 可聚焦 | ✗（Tab 跳过） | ✓ |
| 随表单提交 | **✗** | ✓ |
| 适用控件 | 几乎所有表单控件 | 仅文本类 input/textarea |
| 语义 | "该项不可操作" | "该值有效但不可改" |

- 经典坑：提交瞬间 disable 提交按钮防双击，但该按钮 name/value 会**丢失**；更稳的是 disable + 服务端幂等。
- 展示型数据（订单号）用 readonly；"未开通的功能"用 disabled——语义不同，屏幕阅读器处理也不同。

**追问：disabled 控件还触发事件吗？**
键盘焦点直接跳过是确定行为；鼠标事件大多被抑制，各引擎细节存在差异（未逐一验证）。

---

## 6. HTML5 新特性盘点

**结论**：HTML5（W3C 2014 REC，如今并入 Living Standard）的主线是**语义标签、媒体与绘图、表单增强、客户端存储、通信与并发 API**；面试要能"分组报菜名 + 每组一句用途"，别当散装清单背。

| 分组 | 代表 | 详见 |
| --- | --- | --- |
| 结构语义 | header/nav/main/article/section/aside/footer/figure/details/summary/time | 2.1 |
| 表单 | 新 input 类型、datalist、output、required/pattern、autofocus | 第 5 章 |
| 媒体与图形 | audio/video、canvas、内联 SVG | 第 4 章 |
| 存储 | Web Storage、IndexedDB | 第 7 章 |
| 通信 | postMessage、WebSocket、SSE | — |
| 并发与导航 | Web Worker、requestAnimationFrame、History API | — |
| 其他 | drag & drop、geolocation、contenteditable | — |

- 归属提示：fetch、Service Worker、PWA 是"HTML5 时代之后"的平台标准，把它们算进"HTML5 新特性"反而不专业；appcache 已废弃（被 Service Worker 取代）。

**追问：HTML5 里现在已经被淘汰的有什么？**
appcache 是标准答案——能答出"废弃原因（声明式缓存不可控）+ 替代方案（Service Worker）"就是加分项。HTML5 API 家底盘点见 [Web Components 与现代 HTML](web-components-and-modern-html.md)。

---

## 7. 客户端存储：cookie vs Web Storage

**结论**：按**"给谁看、活多久、多大"**分工：cookie 是**随每次同源 HTTP 请求自动携带、服务端可写**的小状态（约 4KB/条）；localStorage 是**同源持久**键值；sessionStorage 是**标签页级会话**键值（刷新/恢复仍在，关标签即清）。

| 维度 | cookie | localStorage | sessionStorage |
| --- | --- | --- | --- |
| 随请求发送 | **每次自动携带** | 不发送 | 不发送 |
| 容量 | 约 4KB/条（name+value） | 每源 5MiB | 每源 5MiB |
| 生命周期 | Expires/Max-Age；会话 cookie 关浏览器清 | 持久直到清除 | 页面会话（标签级） |
| API | document.cookie 字符串拼接 | 同步 key/value | 同 |
| 作用域 | Domain+Path | 同源所有标签共享 | **每个标签独立** |

- cookie 安全四件套：**HttpOnly**（JS 读不到，防 XSS 偷凭证）、**Secure**（仅 HTTPS）、**SameSite**（Lax/Strict/None，CSRF 防线；Chrome 起未指定默认 Lax，各浏览器跟进情况未逐一验证）、Domain/Path。
- Web Storage 细节（MDN 现行口径）：单源合计上限 10MiB（local + session 各 5MiB，老资料常写"5MB"），超限抛 QuotaExceededError；localStorage 变化触发**其他标签**的 storage 事件——跨标签同步的经典方案。
- 选型直觉：**要给服务器的放 cookie（会话凭证），纯前端状态放 storage，跨标签通信用 storage 事件或 BroadcastChannel**。

**追问：localStorage 能存对象吗？**
只能存字符串，JSON 序列化是惯例（有类型丢失与循环引用坑，见 JavaScript 主题的 JSON 章节）；敏感数据（token）放哪一层，是"XSS 可读面 vs 请求自动携带"的权衡题，没有免费午餐。

---

## 8. 可访问性与 ARIA

### 8.1 为什么别用 div 当按钮

**结论**：div 没有**按钮的任何免费行为**——不进 Tab 序、不响应 Enter/Space、无 role 无状态，屏幕阅读器当普通文本；`<button>` 全部内置，还带 disabled 与表单语义。**手写 div 按钮等于把可访问性整体外包给 JS**。

- 补齐 div 按钮需要一整套"重新发明 button"：role="button" + tabindex="0" + 键盘事件 + 状态暴露 + focus 样式。
- 变体坑：`a href="javascript:void(0)"` 假按钮——复制、中键新开、无 JS 时全坏（MDN 明确不推荐）。

**追问：什么时候确实要用 div？**
纯视觉装饰（配合 aria-hidden）或复合布局容器；**交互元素本身永远语义优先**。

### 8.2 ARIA 第一规则

**结论**：ARIA 第一规则 = **能用原生 HTML 就不要用 ARIA**——原生元素自带语义、键盘与状态；ARIA 只把语义"翻译"给辅助技术，**不添加任何行为**。

- 正确定位：修补自定义控件语义（role/aria-*）、声明状态（aria-checked/expanded）、关系（aria-labelledby/describedby）、实时区域（aria-live）。
- 两大常见错误：加了 role 不加键盘行为（有语义没功能）；aria-hidden 包住仍可聚焦的元素（焦点逃逸进"隐藏区"）。

**追问：ARIA 会影响 CSS 或事件吗？**
不会，aria-* 只改变无障碍树暴露——"有 ARIA ≠ 可用"，行为仍要自己实现。alt 决策树、焦点管理与 live region 见 [可访问性与 ARIA](accessibility-and-aria.md)。

### 8.3 tabindex 取值

**结论**：**0 = 加入自然 Tab 序；-1 = 仅可编程聚焦、不进 Tab 序；正值 = 显式顺序（反模式）**。

- 正值的害处：打乱 DOM 阅读顺序，维护一改全乱——MDN 与 WCAG 都不建议。
- -1 的价值：路由切换后聚焦主内容、弹窗内焦点圈管理等场景，让非交互元素可被 focus()。

**追问：modal 关闭后焦点去哪？**
应回到触发元素；用 dialog/popover 时大部分焦点管理免费（9.3）。焦点管理细节见 [可访问性与 ARIA](accessibility-and-aria.md)。

---

## 9. Web Components 与交互新元素

### 9.1 三件套

**结论**：Web Components = **Custom Elements（自定义元素）+ Shadow DOM（样式与 DOM 封装）+ template/slot（模板复用与内容投影）**；平台原生、跨框架可用。

- Custom Elements 两种：自主元素（继承 HTMLElement，`<my-tag>`）与自定义内置元素（`is=` 扩展现有元素）——后者 **Safari 明确不支持且无计划**（MDN 口径），跨浏览器项目基本排除。
- 自主元素名必须**含连字符**（避免与未来原生标签冲突）；生命周期：connectedCallback / disconnectedCallback / attributeChangedCallback 等。
- Shadow DOM：attachShadow 后内部结构与样式天然隔离，外部选择器进不来，`:part()` 与 CSS 自定义属性是正规穿透通道；slot 做内容分发。
- `<template>` 内容惰性不渲染，克隆后生效。

**追问：Shadow DOM 里的事件冒泡特殊在哪？**
事件在 shadow 边界被 retarget（外部看到的 target 是宿主元素）——"事件委托失效"类 bug 的根源。

### 9.2 适用场景与选型

**结论**：Web Components 适合**设计系统、跨框架基础组件、可嵌入第三方页面的小部件**；复杂状态管理、SSR 生态、与框架深度集成的业务组件仍是 React/Vue 的主场。

- 优势：一次编写多框架可用、样式封装、渐进增强（无 JS 也能显示 slot 内容）。
- 代价：SSR 需要 Declarative Shadow DOM（各引擎落地进度不一，未验证当前全覆盖）、无内建状态管理、a11y 全靠自己、团队心智成本。
- 常见形态：设计系统用 WC + 各框架适配层；业务应用主体用框架。

**追问：为什么不干脆全用框架组件？**
框架组件绑定框架版本与生态；WC 是平台 API，换框架不用换组件库。对比详见 [Web Components 与现代 HTML](web-components-and-modern-html.md)。

### 9.3 dialog 与 popover：原生弹层

**结论**：`<dialog>` 是**弹窗语义元素**（`showModal()` 模态：顶层显示 + 背景 inert + `::backdrop` + Esc 触发 cancel 事件；`show()` 非模态）；`popover` 属性是**轻量非模态弹层**（声明式、top layer、auto 态带 light dismiss）。**模态用 dialog，非模态用 popover**。

| 维度 | dialog | popover |
| --- | --- | --- |
| 模态 | showModal() 可模态（背景 inert） | **永远非模态** |
| 打开方式 | JS（showModal/show）、声明式（popovertarget、invoker commands） | 属性声明（popovertarget/popovertargetaction）或 JS |
| 关闭 | close()、Esc（cancel）、`form method="dialog"` | light dismiss（点外部/Esc，auto 态） |
| 兼容 | Chrome 37 / Firefox 98 / Safari 15.4（2022-03 齐备） | Chrome 114 / Firefox 125 / Safari 17（Baseline 2025） |

- popover 三态：**auto**（默认，互斥 + light dismiss，嵌套 auto 例外）/ **manual**（不自动关，适合嵌套菜单）/ **hint**（hover 类提示；后加的取值，尚未进 Baseline——MDN 兼容表：Chrome/Edge 151、Firefox 153、Safari 27.3 预览版）。
- 两者都渲染在 **top layer**：不受 z-index 与父级 overflow 裁剪——"z-index 9999 失灵"的标准答案。
- `inert` 全局属性让子树不可交互且对辅助技术隐藏，自制遮罩时的现代工具（dialog 模态已内置同款效果）。

**追问：dialog 和 popover 能混用吗？**
可以，`<dialog popover>` 合法；`closedby`（控制关闭方式）是较新的 dialog 扩展，各引擎落地进度不一（未逐一验证）。两者差异与用法详见 [Web Components 与现代 HTML](web-components-and-modern-html.md)。

---

## 10. HTML 与前端安全

### 10.1 XSS 与 HTML 转义

**结论**：XSS 的根因是**把不可信数据当 HTML/JS 语法解析**；HTML 转义把五个敏感字符（& < > " '）替换成实体（&amp; &lt; &gt; &quot; &#39;），让数据**永远以文本身份出现**——转义必须在**输出上下文**正确进行。

- 按上下文选方案：HTML 正文转义五字符；属性值处理引号边界；JS 字面量用 JSON 序列化；URL 用 encodeURIComponent——"一套转义打天下"本身就是漏洞。
- 主流模板与框架默认转义；**dangerouslySetInnerHTML / v-html / 模板的 safe 标记是显式绕过点**，安全审计从这里开始。

**追问：为什么 & 也要转义？**
& 是实体语法起点，不转义可能把后续文本"拼"成实体。五字符清单来自 OWASP XSS 防护备忘录。

### 10.2 innerHTML 的风险

**结论**：innerHTML 把字符串**当 HTML 解析**；`<script>` 经 innerHTML 插入**不会执行**（规范标记为不可执行），但 **`<img onerror>`、`<svg onload>` 等事件属性照样触发**——"只过滤 script 标签"防不住 XSS。

- 替代：纯文本用 textContent；确需 HTML 的先 **sanitize**（DOMPurify 白名单），或让 sink 走 Trusted Types policy（10.4）。
- 性能面：innerHTML 全量重解析子树，频繁整段替换不如增量 DOM API。

**追问：为什么 innerHTML 的 script 不执行、事件属性却执行？**
规范把 innerHTML 插入的 script 标记为"已开始/不可执行"，收走了最直接的执行权；事件属性是元素属性，随元素创建立即生效——两个机制不同，别混为一谈。富文本场景见 11.3 与 [HTML 与前端安全](html-and-security.md)。

### 10.3 CSP：内容安全策略

**结论**：CSP 是**浏览器执行的白名单声明**（响应头 `Content-Security-Policy`）：限制脚本/样式/图片/框架来源，禁 inline 与 eval，可用 nonce/hash 精确放行——**纵深防御**：即使转义漏了，注入脚本也跑不起来。

- 常用指令：default-src / script-src / style-src / img-src / frame-src / frame-ancestors（反点击劫持）/ connect-src；Report-Only 模式先观察后拦截。
- 关键姿势：script-src 用 **nonce 或 hash** 替代 'unsafe-inline'；域名白名单越短越好。
- 边界：CSP 不替代输出转义；meta 标签可下发 CSP，但部分指令（如 frame-ancestors）不支持经 meta 下发（各浏览器差异未逐一验证）。

**追问：nonce 为什么每次响应都要换？**
固定 nonce 泄露一次即全线失效；"每次响应唯一随机值 + 严格 CSP"是当前主推形态。

### 10.4 iframe sandbox、noopener 与 Trusted Types

**结论**：三个低成本高收益配置：**iframe sandbox** 白名单化嵌入能力（4.5）；**target="_blank" 现默认隐式 noopener**（Safari 12.1 / Firefox 79 / Chrome·Edge 88 起，新开页面拿不到 `window.opener`），显式 `rel="noopener"`（或 noreferrer）作老浏览器兜底；**Trusted Types** 把 innerHTML 等危险 sink 强制为受信对象（CSP `require-trusted-types-for 'script'`）。

- Trusted Types 兼容：Chrome/Edge 83+（2020）、Safari 26、Firefox 148——**2026-02 起进入 Baseline**；不支持的引擎忽略该指令，转义与 sanitize 仍是地基。
- noreferrer 在 noopener 基础上再去掉 Referer；`rel="opener"` 是显式退回旧行为的出口。

**追问：opener 泄漏为什么是漏洞？**
新开页可改写 `window.opener.location` 到钓鱼页（reverse tabnabbing）；默认关闭后攻击面基本消失，但旧 WebView 内核仍要显式兜底。安全全景见 [HTML 与前端安全](html-and-security.md)。

---

## 11. 工程踩坑与选型

### 11.1 语义化的真实收益与权衡

**结论**：语义化的收益是**结构化的隐式能力包**（SEO/AT/键盘/默认行为），成本是团队约定与学习曲线；"div soup + 全 ARIA 补丁"比"直接语义化"更贵——但也不必教条到每个文字都找"最贴切的标签"。

- 底线三件套不能省：**heading 层级、landmark、按钮/链接语义**——这是辅助技术用户的硬需求。
- SSR/SSG 兴起把语义化从"加分项"变"基础设施"：爬虫看到的首屏 HTML 就是 SEO 本身。
- 工程兜底：axe/lint 扫描进 CI；评审清单带上"新组件用了什么语义"。

**追问：语义化对性能有帮助吗？**
间接有：语义元素自带行为，替代它们的自造 JS 轮子（弹窗/折叠/校验）都是额外代码；details、dialog、popover 就是"语义化直接换性能"的例子。

### 11.2 首屏与渲染阻塞优化清单

**结论**：HTML 侧首屏优化是**确定性清单**：charset 靠前、关键 CSS 内联 + 非关键异步、JS defer/module、首屏图 eager + 显式尺寸、below-fold lazy、字体 preconnect + font-display、第三方脚本 async 延后。

| 问题 | 信号 | 动作 |
| --- | --- | --- |
| DCL 慢 | 主文档 JS 太重 | defer/module、拆包、动态 import() |
| LCP 慢 | 首屏图 lazy 或无尺寸 | eager + width/height + 优先级提示 |
| CLS 高 | 图/iframe/字体无占位 | 尺寸属性 + aspect-ratio + font-display |
| load 慢 | 慢图拖尾 | 非首屏 lazy 化、压缩、CDN |

- 顺序感：先修**阻塞**（立竿见影），再修**偏移**（CLS），再管**拖尾**（load）。

**追问：fetchpriority 是什么？**
HTML 的资源加载优先级提示属性，适用 img/link/script（iframe 不支持）；MDN 现行口径为 Baseline 2024 newly available（2024-10 起）。完整机制见 [解析、脚本加载与渲染阻塞](parsing-and-script-loading.md)。

### 11.3 富文本渲染安全

**结论**：渲染用户/第三方 HTML 的唯一安全路径是**先 sanitize 再注入，注入点受 CSP/Trusted Types 保护**；黑名单过滤（删 script 标签）已被反复证明绕得穿。

- 白名单（DOMPurify）：只保留允许的标签/属性/协议，事件属性与 `javascript:` 链接一律剥离；允许新标签前先审攻击面（允许 img 就要想外链与隐私）。
- 纵深四层：sanitize（内容层）+ CSP（执行层）+ Trusted Types（sink 层）+ HttpOnly cookie（损害控制）。
- 强隔离方案：不可信内容放 sandbox iframe（不给 allow-scripts），渲染环境彻底分家——UGC 评论、富文本预览常用。

**追问：为什么"过滤 <script>"不够？**
onerror/onload 事件属性、svg/mathml 载体、`javascript:` 协议、srcdoc、多层编码……载荷形式远多于标签名；白名单"只允许已知安全"才是正解。

### 11.4 Web Components vs 框架组件

**结论**：选型判断式：**跨框架复用/嵌入他站 → WC；业务应用主体 → 框架组件；设计系统 → WC + 框架适配层**，是当前社区主流形态。

- WC 赢在平台生命周期（不随框架版本淘汰）与样式封装；输在状态管理、细粒度更新、SSR/水合与调试体验。
- 反模式：为了"技术先进"把业务组件重写为 WC——抽象收益为零、成本翻倍。
- 框架配合度：React 19 起官方补齐自定义元素支持（属性/事件对齐，细节以官方发布说明为准）；旧版本需封装层桥接。

**追问：我们该从哪里开始引入 WC？**
从"独立、无状态、纯展示"的原子组件（图标、徽标、格式化展示）起步，验证构建链路与 SSR 方案后再扩大。对比详见 [Web Components 与现代 HTML](web-components-and-modern-html.md)。

---

## 12. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | HTML 是什么 | 声明式、容错的结构标记语言：结构 + 语义 + 资源加载声明 |
| 2 | HTML 标准现状 | WHATWG Living Standard 唯一标准；W3C 最后一版 HTML 5.2（2017），2019 起移交 |
| 3 | DOCTYPE 作用 | 切渲染模式；唯一目的就是进入 no-quirks 模式 |
| 4 | 三种渲染模式 | quirks / limited-quirks（原 almost standards）/ no-quirks |
| 5 | 怎么检查怪异模式 | document.compatMode：'BackCompat' 怪异，'CSS1Compat' 标准 |
| 6 | 怪异模式差异 | IE5 风格盒模型、表格字号不继承、行内垂直对齐等（逐条未验证） |
| 7 | meta charset 位置 | 必须在前 1024 字节内，放 head 最前 |
| 8 | viewport 谁引入 | Safari/iOS 引入的行业惯例；缺失时移动端按约 980px 布局 |
| 9 | 语义化收益 | SEO、隐式 ARIA、默认行为与键盘、可维护性 |
| 10 | main/article/section | article 可独立成篇；section 按主题分块；div 纯样式分组 |
| 11 | 行内/块/行内块 | inline 不换行宽高无效；inline-block 兼得；display 最终由 CSS 决定 |
| 12 | img 行内为何能设宽高 | 替换元素有固有尺寸参与布局 |
| 13 | script 默认行为 | 下载与执行都阻塞解析 |
| 14 | defer vs async | defer 解析后保序执行、DCL 前；async 下载完即执行不保序 |
| 15 | module 脚本 | 默认 defer 语义、可加 async；强制 CORS、严格模式、顶层 this 为 undefined |
| 16 | DCL 何时触发 | 解析完成 + defer/module 脚本执行完；图片不阻塞 |
| 17 | load 何时触发 | 全部资源（含图片/iframe）就绪 |
| 18 | 动态 script 默认 | async 行为；保序需 script.async = false |
| 19 | CSS 阻塞什么 | 不阻塞解析、阻塞渲染（防 FOUC）；media 不匹配不阻塞 |
| 20 | 预加载扫描器 | WHATWG §13.2.8 Speculative HTML parsing 已规范化：主解析等待时提前预取标记内声明的资源 |
| 21 | alt="" vs 无 alt | 空 alt = 已知装饰请跳过；无 alt = 信息缺失，AT 读文件名 |
| 22 | width/height 属性 | 提供宽高比防 CLS；CSS 可覆盖显示尺寸 |
| 23 | loading=lazy 兼容 | Chrome 77 / Firefox 75 / Safari 15.4；别懒加载 LCP 图 |
| 24 | srcset vs picture | 分辨率切换 vs 艺术指导/格式降级；img 永远兜底 |
| 25 | iframe 代价 | 独立文档：独立加载、内存、拖慢 load；SEO 基本不传递 |
| 26 | sandbox 危险组合 | allow-scripts + allow-same-origin = 嵌入方可自拆沙箱 |
| 27 | 表单 GET/POST | GET 拼 URL 可收藏有长度限制；POST 请求体；文件必须 multipart |
| 28 | button 默认 type | submit；忘写 type="button" 一点就提交 |
| 29 | label 关联 | for+id 或包裹式；点击聚焦控件、AT 读名称 |
| 30 | disabled vs readonly | disabled 不提交不可聚焦；readonly 提交可聚焦 |
| 31 | 原生校验开关 | novalidate 关提交校验；checkValidity 静默 / reportValidity 带 UI |
| 32 | autocomplete=off 可靠吗 | 经常被无视（密码/地址），浏览器 UX 博弈 |
| 33 | cookie vs storage | cookie 每请求携带约 4KB；storage 不发送、每源 5MiB；sessionStorage 标签级 |
| 34 | HttpOnly | JS 读不到 cookie，防 XSS 窃取凭证 |
| 35 | storage 事件 | 同源**其他标签**的 localStorage 变化时触发；跨标签同步 |
| 36 | div 按钮缺什么 | 焦点/键盘/role/状态全缺；button 全部内置 |
| 37 | ARIA 第一规则 | 能用原生不用 ARIA；ARIA 不添加行为 |
| 38 | tabindex | 0 自然序；-1 仅编程聚焦；正值显式顺序是反模式 |
| 39 | dialog vs popover | 模态 dialog（showModal + ::backdrop）；非模态 popover（light dismiss）；均在 top layer |
| 40 | innerHTML 的 script | 不会执行；但 img onerror 等事件属性会触发 |

---

## 13. 答题模板与反问

### 13.1 万能结构：背景 → 排查 → 方案 → 权衡 → 结果

问"你处理过什么 HTML/页面性能问题"：

> **背景**：落地页改版后 CLS 从 0.02 涨到 0.15，移动端转化波动。
> **排查**：Lighthouse 与 DevTools Performance 定位偏移源——列表图没写宽高属性、字体加载交换抖动、广告位无预留高度。
> **方案**：CMS 出图带原始 width/height；字体 preload + font-display；广告位固定占位；非首屏图 loading="lazy"。
> **权衡**：没有全站 lazy——首屏 LCP 图必须 eager，lazy 只给 below-fold；也没上复杂骨架屏，占位先解决主要矛盾。
> **结果**：CLS 回到 0.03 以内；"图片必须带尺寸属性"进了评审卡点。

### 13.2 不会答时怎么办

不要编。规范细节拿不准就明说："这个属性的具体状态值我记不全，我记得大致是 auto/manual，落地前会查 WHATWG/MDN 确认。"兼容性问题答方法论："我会看 caniuse/MDN 兼容表加上我们的用户占比，决定是否 polyfill 或降级。"再把问题拉回熟悉的相邻领域——**比张口就错强得多**。

### 13.3 可以反问的问题

- 首屏指标（LCP/CLS/INP）有没有进监控？图片尺寸属性是模板强制吗？
- 富文本/UGC 渲染走什么 sanitize 方案？CSP 是 Report-Only 还是强制模式？
- 设计系统是框架组件还是 Web Components？跨端/跨框架复用怎么做的？

---

## 14. 参考资料

- WHATWG HTML Living Standard（multipage）：<https://html.spec.whatwg.org/multipage/>（popover 属性 §6.12、dialog、custom elements、Lazy loading attributes 等章节）
- WHATWG HTML Edition for Web Developers：<https://html.spec.whatwg.org/dev/>
- MDN HTML 参考：<https://developer.mozilla.org/zh-CN/docs/Web/HTML>
- MDN Quirks Mode and Standards Mode：<https://developer.mozilla.org/en-US/docs/Web/HTML/Quirks_Mode_and_Standards_Mode>（三模式与 compatMode）
- MDN Popover API：<https://developer.mozilla.org/en-US/docs/Web/API/Popover_API>（兼容表：Chrome 114 / Firefox 125 / Safari 17）
- WebKit Blog：*Introducing the Dialog Element*：<https://webkit.org/blog/12209/introducing-the-dialog-element/>（dialog 行为与无障碍细节）
- Safari 15.4 Release Notes：<https://developer.apple.com/documentation/safari-release-notes/safari-15_4-release-notes>（Safari 侧 dialog 与 lazy loading 落地时间）
- MDN Lazy loading：<https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading>
- MDN Storage quotas and eviction criteria：<https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria>（Web Storage 10MiB 口径）
- MDN rel="noopener"：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/noopener>（target=_blank 隐式 noopener）
- MDN Trusted Types API：<https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API>（Baseline 2026 兼容数据）
- MDN Using custom elements：<https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements>（Safari 不支持 is= 的说明）
- OWASP XSS Prevention Cheat Sheet：<https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html>
- MDN Content Security Policy：<https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP>
- WAI-ARIA Authoring Practices Guide：<https://www.w3.org/WAI/ARIA/apg/>
- caniuse：<https://caniuse.com>（兼容性落地前的最后一步）

---

## 附：一页速记

**标准与语义**
1. HTML = 声明式容错的结构标记；标准是 WHATWG Living Standard，W3C HTML 5.2（2017）是最后一版，2019 起移交。
2. DOCTYPE 唯一作用是切模式：quirks / limited-quirks / no-quirks；compatMode 'BackCompat' = 怪异；永远 `<!doctype html>`。
3. charset 在前 1024 字节；viewport 是 Safari/iOS 惯例；head 决定编码、SEO 与首屏加载策略。
4. 语义化四个受益方：SEO、隐式 ARIA、浏览器默认行为、可维护性；article 可独立成篇、section 按主题分块。
5. 行内/块级最终由 CSS display 决定；img 能设宽高是因为替换元素固有尺寸。

**解析与加载**
6. 解析 = 字节 → 字符 → token → DOM 树；增量渲染、容错规则写在规范里；容错 ≠ 结构不变。
7. classic script 默认下载+执行都阻塞解析；defer 保序、解析后 DCL 前执行；async 不保序、不阻塞 DCL。
8. module 默认 defer 语义 + CORS + 严格模式；动态 script 默认 async，保序要 script.async=false。
9. DCL = 解析完 + defer/module 执行完；load = 全资源就绪；图片只阻塞 load。
10. CSS 不阻塞解析、阻塞渲染（FOUC）；预加载扫描器已规范化（WHATWG §13.2.8 Speculative HTML parsing，只预取标记内声明的资源），提前下载但不代替 defer。

**媒体与表单**
11. alt：装饰 `alt=""`、信息写描述、功能写动作；无 alt 属性会被读文件名。
12. img 带 width/height 防 CLS（CSS 仍可覆盖显示）；loading=lazy 给 below-fold（Chrome 77 / FF 75 / Safari 15.4），LCP 图不要 lazy。
13. srcset+sizes 管分辨率切换，picture 管艺术指导与格式降级，img 永远兜底。
14. iframe = 独立文档：拖慢 load、耗内存；sandbox 无值全限制，allow-scripts+allow-same-origin 等于没沙箱。
15. GET 拼 URL 可收藏、POST 进请求体；文件必须 multipart；button 默认 type=submit。
16. label 用 for+id 或包裹；novalidate 关提交校验；原生校验只是第一道防线，服务端必须再校验。
17. disabled 不可聚焦且不提交；readonly 可聚焦且提交；autocomplete=off 挡不住密码管理器。

**存储与可访问性**
18. cookie 每请求自动携带约 4KB（HttpOnly/Secure/SameSite 四件套）；localStorage 同源持久 5MiB；sessionStorage 标签级 5MiB；storage 事件跨标签同步。
19. div 当按钮缺焦点/键盘/role/状态；ARIA 第一规则：能用原生不用 ARIA，且 ARIA 不添加行为。
20. tabindex：0 自然序、-1 仅编程聚焦、正值反模式；modal 关闭焦点要回触发元素。

**组件与安全**
21. Web Components = Custom Elements + Shadow DOM + template/slot；`is=` 扩展 Safari 不支持；适合设计系统与跨框架复用。
22. dialog 模态（showModal + ::backdrop + cancel 事件，Chrome 37 / FF 98 / Safari 15.4）；popover 非模态（Chrome 114 / FF 125 / Safari 17，auto/manual/hint 三态）；都在 top layer，z-index 失灵的标准答案。
23. 转义按上下文做，五字符 &lt; &gt; &amp; &quot; &#39;；innerHTML 的 script 不执行但 onerror 会触发；sanitize 白名单 + CSP nonce + Trusted Types（Baseline 2026）三层纵深。
24. target="_blank" 现默认隐式 noopener（Safari 12.1 / FF 79 / Chrome 88），老浏览器显式 rel="noopener" 兜底。
25. 富文本安全唯一路径：sanitize → 注入 → sandbox iframe/CSP/Trusted Types 纵深；黑名单过滤必被绕过。

**一句话**
> HTML 的所有面试题，最终都指向同一个判断：**你知不知道自己写下的每一个标签和属性，都是给浏览器、搜索引擎、辅助技术与未来的同事同时下达的声明——并且清楚这份声明在性能、可访问性与安全上各自兑现了什么、漏掉了什么。**
