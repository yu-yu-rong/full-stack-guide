# CSS 常见面试题总结

> 一句话概括：CSS 面试考的从来不是"背属性"，而是"你能不能为 **层叠 + 盒模型/格式化上下文 + 现代布局系统** 这套模型说清楚它**如何工作、在哪里失效、代价是什么**"。

预计阅读时间：大约 105 分钟

本文按面试真实提问顺序组织：基础认知 → 盒模型与文档流 → 层叠优先级 → Flex → Grid → 定位与层叠上下文 → 经典布局与居中 → 响应式与单位 → 渲染性能 → 动效 → 现代选择器与新特性 → 颜色与排版 → 工程化 → Baseline 时间线 → 快问快答。每题给出**一句话结论 + 展开要点 + 追问方向**，机制深挖交给对应专题（相对链接），方便临场组织语言。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"BFC 是什么"，答"就是清除浮动用的"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键规则或算法，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> **BFC 不是"一块特殊区域"，而是块级盒的一套独立布局规则**：CSS2.1 §9.4.1 规定它内部的块级盒垂直排列、相邻 margin 会合并、浮动被包含在内部、边框盒不与外部浮动重叠。触发条件是一张清单——`float`、`position: absolute/fixed`、`inline-block`、`table-cell/caption`、`overflow` 非 `visible`，以及后来的 `flow-root`、flex/grid item、`contain: layout|paint`、`container-type`、多列容器等。**边界要说清**：BFC 只隔离块级布局，不隔离继承、选择器与层叠，也不会把 `absolute` 后代"关"进来——把它叫"独立渲染区域"是流传最广的误称；用 `overflow: hidden` 建 BFC 的代价是裁剪、变成滚动容器、破坏 sticky。**实践**：两栏自适应我们用 `flow-root` 而不是 `overflow: hidden`，需要裁剪时用 `overflow: clip`——它不建 BFC、也不是滚动容器；这套判断帮我们修掉过"侧栏一加 overflow 就丢阴影"的线上问题。

同一套四段式也适用于"z-index 为什么失效"：① 结论——`z-index` 只在定位元素或 flex/grid item 上生效，且只在同一个层叠上下文内部比较；② 机制——祖先只要 `transform`、`opacity < 1`、`filter`、`isolation: isolate` 就会创建层叠上下文，子元素的 9999 被"关"在里面；③ 边界——`dialog.showModal()`、popover 进入的 top layer 永远压过普通层叠，`z-index` 再大也没用；④ 实践——用语义化的分层变量（0/10/100/200/300）替代随手 9999，弹层优先走 Portal 或 top layer。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | `box-sizing` 怎么设、flex 三栏怎么写、怎么居中 | 熟悉常用属性与写法，能一次写对 |
| 懂不懂原理 | BFC 为什么能包浮动、`z-index` 为什么失效、`fr` 为什么被撑破 | 能讲清格式化上下文、包含块、轨道算法 |
| 能不能扛事 | 线上滚动卡顿、弹窗被遮、移动端 100vh 溢出怎么查 | 有 DevTools 路径、排查顺序与预案 |
| 有没有判断力 | 该不该上 Tailwind / CSS-in-JS、这个毛玻璃值不值得 | 能说"不该用"的理由与代价 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.1~2.3、3.2、4.1、5.1~5.2、6.1、7.1、8.1~8.2、15 快问快答 |
| 中级（1~3 年） | 2.3~2.4、3.1~3.3、4.2~4.3、5.3、6.2~6.4、8.3~8.4、9.1~9.3、10.1~10.2、11.1~11.2、13.1~13.2 |
| 高级（3 年+） | 3.3、4.3、6.4、9.2~9.4、10.3、11.4~11.6、12 全部、13.3 |
| 选型/架构 | 1.4、5.4、7.2、10.4、11.5~11.6、12、13、14，重点看每节的"边界/代价" |

### 0.4 本主题专题目录

本主题按「一份总结 + 若干专题」组织，本文给结论与展开要点，机制深挖见下表：

| 文档 | 内容 |
| --- | --- |
| [盒模型、BFC 与文档流](box-model-bfc-and-flow.md) | 盒模型与 box-sizing、margin 合并、BFC/IFC 触发与三类作用、浮动与清除浮动、overflow 与滚动容器 |
| [定位、包含块与层叠上下文](positioning-containing-block-and-stacking.md) | position 五值、包含块全部规则、sticky 失效清单、层叠上下文创建条件与层叠顺序、top layer、锚点定位 |
| [层叠、优先级、继承与 CSS 变量](cascade-specificity-and-custom-properties.md) | 层叠全序、优先级三元组与 :is/:where 特例、@layer 与 !important 反转、继承关键字、自定义属性与 @property |
| [Flexbox 布局详解](flexbox-layout.md) | 主轴/交叉轴、grow/shrink/basis 计算例题、flex 简写、min-width:auto 撑破与排查 |
| [Grid 布局与 Subgrid](grid-layout-and-subgrid.md) | 显式隐式网格、fr 与 minmax、auto-fill/auto-fit、auto-placement 与 dense、subgrid、Grid vs Flex |
| [响应式、单位体系与移动端适配](responsive-units-and-adaptation.md) | em/rem/vw/dvh/cqw、clamp、媒体查询与容器查询、逻辑属性、1px 边框、安全区与软键盘 |
| [渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md) | 关键渲染路径、样式计算与失效集、layout thrashing、合成层与 will-change、contain/content-visibility、排查方法 |
| [过渡、动画与滚动驱动动画](transitions-animations-and-scroll.md) | transition/animation、@starting-style、缓动函数、scroll-driven animations、View Transitions |
| [现代选择器、Nesting 与 @scope](modern-selectors-and-nesting.md) | :has/:is/:where/:not、状态伪类与 :focus-visible、CSS Nesting、@scope、选择器性能与治理 |
| [经典布局与居中方案全解](classic-layouts-and-centering.md) | 居中全表、圣杯/双飞翼推演、等高列、sticky footer、文本截断、瀑布流与三角形 |
| [颜色、字体与视觉效果](colors-typography-and-visuals.md) | oklch/lab/color-mix/相对颜色、暗色模式与令牌、font-display 与可变字体、渐变/滤镜/混合模式 |
| [CSS 架构、方法论与工程化](css-architecture-and-scaling.md) | BEM/OOCSS/ITCSS/原子化、CSS Modules/CSS-in-JS/Shadow DOM 隔离、设计令牌、构建链、选型矩阵 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

### 0.5 本文目录

1. CSS 基础认知与心智模型
2. 盒模型与文档流
3. 层叠、优先级与继承
4. Flex 布局
5. Grid 布局
6. 定位与层叠上下文
7. 经典布局与居中
8. 响应式与单位
9. 渲染性能
10. 动效
11. 现代选择器与新特性
12. 颜色与排版
13. CSS 架构与工程化
14. Baseline 与特性时间线（2022~2026）
15. 快问快答 41 题
16. 面试答题模板与反问
17. 参考资料

---

## 1. CSS 基础认知与心智模型

### 1.1 CSS 是什么：三根支柱

**结论**：CSS 是描述"文档如何呈现"的声明式语言，它的行为基本由三根支柱决定：**层叠**（同一个属性有多条声明时谁赢）、**继承**（没有声明时值从哪里来）、**盒模型与格式化上下文**（盒子占多大、和谁一起排）。

| 支柱 | 回答的问题 | 典型考点 |
| --- | --- | --- |
| 层叠 | 同一元素同一属性的多条声明，谁生效 | 优先级三元组、`@layer`、`!important`、内联样式 |
| 继承 | 没写声明的属性取什么值 | 可继承属性、`inherit/initial/unset`、`em` 的复合 |
| 盒模型 / 格式化上下文 | 盒子多大、在文档流里怎么排、和谁互不影响 | `box-sizing`、margin 合并、BFC、flex/grid |

**机制**：浏览器先为每个元素收集所有匹配的声明，按层叠全序选出一个"指定值"，再依次解析成计算值、使用值，最后进入布局与绘制。三根支柱分别对应这条流水线的不同阶段。

**边界**：三根支柱解释不了"谁画在谁上面"和"画这一帧多贵"——前者要层叠上下文与 top layer，后者要渲染管线；所以完整心智模型还要加"定位/绘制"和"性能"两层。

**追问：CSS 是编程语言吗？** 不是通用编程语言，没有循环和任意计算；但选择器、层叠、自定义属性与动画组合起来足以表达复杂表现。业务状态机仍应交给 JS 或模板，CSS 只消费状态。

### 1.2 一条渲染管线看懂 CSS 的位置

**结论**：一次呈现大致是 **DOM + CSSOM → Style → Layout → Paint → Composite**；CSS 主要影响 Style、Layout、Paint 三个阶段，改什么属性决定这条流水线从哪一步重跑。

| 阶段 | 产物 | 典型触发 |
| --- | --- | --- |
| Style | 每个元素的 computed style | 选择器匹配、class 变化、自定义属性变化 |
| Layout | 几何位置与尺寸（fragment 树） | `width/height/padding/margin`、字体、DOM 增删 |
| Paint | 绘制指令（display list） | 颜色、阴影、圆角、背景 |
| Composite | 图层合成上屏 | `transform`、`opacity`、滚动 |

**机制**：主线程负责 JS、样式、布局与绘制记录；合成线程负责分层、滚动与合成动画；栅格化与上屏在 Viz/GPU 进程。把"改一个属性"翻译成"哪条线程要做多少工作"，性能优化才有落点（第 9 章）。

**边界**：这是 Chromium 口径，Gecko/WebKit 的阶段名与实现不同，但"样式 → 布局 → 绘制 → 合成"的成本模型一致；不是所有属性都走完整管线。

**追问：CSS 为什么阻塞渲染？** 外部 CSS 默认阻塞首绘与脚本执行——样式决定布局，浏览器不愿用错误样式先画一帧再重排；`@import` 还会串行化下载。

### 1.3 CSS 与 JS 的分工

**结论**：CSS 管"声明式表现"——布局、绘制、过渡与动画；JS 管"状态与业务逻辑"。两者的边界是：**这件事需不需要在运行时读值或编排**。

| 场景 | 首选 | 理由 |
| --- | --- | --- |
| 悬停、焦点、展开收起 | `:hover`/`:focus-visible`/`<details>`/`:has()` | 零 JS，可访问性由 UA 保证 |
| 视觉过渡 | `transition`/`animation` | 可跑在合成线程，不占主线程 |
| 需要读运行时的动画编排 | Web Animations API | 与 CSS 动画同一套时间线，可暂停/反转 |
| 物理、手势、逐帧计算 | `requestAnimationFrame`/Canvas | CSS 表达不了任意计算 |

**机制**：CSS 的输入是选择器匹配与计算值，输出是样式；JS 的输入是事件与状态。两者通过 class、`data-*`、CSS 变量与 WAAPI 交接。

**边界**：不要让 JS 每帧改 `top/width`（每帧 Layout）；也不要用 CSS 表达业务状态机（class 爆炸、状态不可测）。

**追问：动画到底该用 CSS 还是 JS？** 视觉过渡优先 CSS；需要运行时读值、暂停、编排用 WAAPI；物理模拟与复杂手势才手写 rAF。

### 1.4 为什么 CSS 难维护

**结论**：不是"程序员不会写"，而是五个结构性根源：**全局命名空间、层叠与特异性、没有模块系统、死代码不可判定、协作没有边界**。

| 根源 | 后果 | 缓解手段 |
| --- | --- | --- |
| 全局命名空间 | 任意两条规则可能互相命中 | BEM、CSS Modules、Shadow DOM |
| 层叠与特异性 | 谁赢取决于上下文，不取决于文件顺序 | `@layer`、`:where()`、stylelint |
| 没有模块系统 | 无法 import/export 样式依赖 | 构建期打包、CSS Modules |
| 死代码不可判定 | 类名可能由 JS 拼接，不敢删 | Coverage、safelist、约定 |
| 协作没有边界 | 多人改同一份全局样式 | 组件化、token、代码所有者 |

**机制**：这五个问题都源于 CSS 的设计目标——容错、向后兼容、全局生效。任何工具都只能"加边界"，不能取消全局层叠。

**边界**：换 Sass/Less 只解决书写效率，不解决作用域；换 CSS-in-JS 把边界交给 JS，但引入运行时与 SSR 成本（第 13 章）。

**追问：为什么 Tailwind 会流行？** 它取消了"命名"这个最难的协作问题，产物只包含用到的类；代价是模板可读性、arbitrary 值泛滥与 token 纪律。

> 源码级与规范级细节见 [CSS 架构、方法论与工程化](css-architecture-and-scaling.md)；渲染阶段的展开见 [渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)。

---

## 2. 盒模型与文档流

### 2.1 四层盒与 box-sizing

**结论**：元素盒子由内到外是 **content → padding → border → margin**；`width/height` 默认描述 content 盒。`box-sizing: border-box` 让 `width` 包含 padding 与 border，内容宽度 floor 到 0。

| 声明 | content-box 总宽 | border-box 总宽 |
| --- | --- | --- |
| `width: 200px; padding: 20px; border: 1px` | 242px（内容 200） | 200px（内容 158） |

**机制**：`margin` 永远不算进 `width`，且可为负；`padding` 不可为负。`padding`/`margin` 的百分比四个方向都相对**包含块宽度**，`height` 百分比相对包含块高度，父高 `auto` 时计算为 `auto`（这是 `height: 100%` 常失效的原因）。

**边界**：全局 `*, *::before, *::after { box-sizing: border-box }` 很常见，但老组件若按 content-box 设计会"缩水"，替换元素、表单控件与表格的默认行为也有差异，迁移要按组件回归。

**追问：`width: 100%` 加 padding 为什么溢出？** content-box 下 100% 只作用内容盒，padding/border 另加；改 border-box、用 `calc(100% - 2*padding)`，或把 padding 放到父级。

### 2.2 margin 合并

**结论**：margin 合并只发生在**块轴、同一 BFC、in-flow 块级盒**之间；三种形态：相邻兄弟、父子、空元素自合并。

| 类型 | 条件 | 表现 |
| --- | --- | --- |
| 相邻兄弟 | 上一个有 bottom margin、下一个有 top margin | 取合并值，不是相加 |
| 父子 | 父无 border-top/padding-top/行内内容，子元素 top margin 与父合并 | 子 margin"跑到"父外面 |
| 空元素自合并 | 无 border/padding/height/内容 | top 与 bottom 自合并 |

合并结果：**全正取最大；有正有负取"最大正 + 最负负"；全负取最负**。不合并的清单：float、absolute/fixed、inline-block、flex/grid item、BFC 根、根元素、有 clearance、table-cell、块轴之外。

**机制**：合并的是相邻的 margin box 边界（adjoining margins），发生在布局阶段；父子的 bottom 合并还要求父 `height: auto` 且无 border-bottom/padding-bottom。

**边界**：消除父子合并首选 `display: flow-root`（建 BFC 但不裁剪）；`overflow: hidden` 有裁剪与滚动容器代价；加 padding/border 会改尺寸。

**追问：为什么 flex 子项的 margin 不合并？** flex item 建立独立格式化上下文，且不是常规流里的块级盒，adjoining 条件不成立。

### 2.3 BFC：定义、触发与三类作用

**结论**：BFC（块级格式化上下文）是 CSS2.1 §9.4.1 定义的**独立块级布局区域**：内部块级盒垂直排列、内部 margin 合并、浮动被包含、边框盒不与外部浮动重叠。

| 作用 | 机制 | 现代替代 |
| --- | --- | --- |
| 包含浮动，父高不塌 | 浮动参与 BFC 的高度计算 | `flow-root` 最轻 |
| 阻止跨边界 margin 合并 | 父子不再 adjoining | `flow-root`、padding/border |
| 不被浮动覆盖（两栏） | 边框盒避开浮动 | flex/grid 直接做两栏 |

触发条件：`float` 非 none、`position: absolute/fixed`、`inline-block`、`table-cell/caption`、`overflow` 非 `visible`（`clip` 除外）、`flow-root`、flex/grid item、`contain: layout|paint`、`container-type`、多列容器、`column-span: all`。

**边界**：`overflow: hidden` 建 BFC，但同时裁剪、成为滚动容器、可能破坏 sticky；`overflow: clip` 只裁剪、不是滚动容器、**不建 BFC**。现代两栏、等高优先 flex/grid，BFC 主要留给块布局包含浮动与遗留代码。

**追问：`body { overflow: hidden }` 为什么没建出想要的 BFC？** 根元素的 overflow 会传播到视口，实际效果与直觉不同；需要时给具体容器加 `flow-root`。

### 2.4 "独立渲染区域"辨析

**结论**：BFC 是**布局隔离**，不是**渲染隔离**——它不隔离继承、选择器、CSS 变量与层叠，也不会把 `absolute`/`fixed` 后代关进来。

**机制**：BFC 只规定块级盒如何排列与互相避让；`absolute` 后代的包含块看最近的定位祖先，`fixed` 看视口（或特定祖先），与 BFC 无关。层叠上下文由 `position + z-index`、`transform`、`opacity`、`contain: paint`、`isolation` 等创建。

**边界**：把 BFC 当"样式沙箱"会写出无效方案；真正的隔离要用 Shadow DOM、CSS Modules 或 `@scope`（第 13 章）。

**追问：BFC 能创建层叠上下文吗？** 不能，除非元素同时满足其他创建条件（如 `position: fixed` 或 `contain: paint`）。

### 2.5 inline 盒模型与 img 底部空隙

**结论**：非替换 inline 元素**设宽高无效、垂直 margin 无效、垂直 padding 只画不撑行盒**；`inline-block` 是"行内级 + 块容器 + BFC"，可以设宽高。

**机制**：行盒高度由 `line-height`、替换元素/inline-block 的 margin box 与 strut 决定。`img` 是 inline 替换元素，基线取 bottom margin edge，行盒还要为字体 descender 留空间，于是底部出现缝隙。

**边界**：`vertical-align: middle` 只是把缝隙分摊到上下，不消除；`font-size: 0` 要去掉父级 strut，子元素需复位字号。

**追问：img 底部空隙的三种修法怎么选？** 独立图片用 `display: block` 最干净；与文字同行用 `vertical-align: top/bottom`；父级 `font-size: 0` 适合图标排排站。flex/grid 容器会自动 blockify，缝隙自然消失。

> 规范条款与行盒计算见 [盒模型、BFC 与文档流](box-model-bfc-and-flow.md)。

---

## 3. 层叠、优先级与继承

### 3.1 层叠全序：六道闸门

**结论**：CSS 不是先比"选择器谁更具体"，而是按固定顺序逐道比较：**来源与重要性 → 封装上下文 → 内联样式 → 层叠层 → 特异性 → 出现顺序**；前一道分出胜负，后面就不再参与。

```mermaid
flowchart TD
    A["同一元素、同一属性的多条声明"] --> B{"① 来源与重要性<br/>transition → UA!important → user!important → author!important → animation → author → user → UA"}
    B --> C{"② 上下文<br/>normal 外层胜 / important 内层胜"}
    C --> D{"③ 元素内联 style"}
    D --> E{"④ 层 @layer<br/>normal：未分层 → 后层 → 先层<br/>important：反转"}
    E --> F{"⑤ 特异性 (A,B,C)"}
    F --> G{"⑥ 出现顺序"}
    G --> H["指定值 → 计算值"]
```

来源与重要性的完整顺序（低到高）：UA normal < user normal < author normal < **animation** < author `!important` < user `!important` < UA `!important` < **transition**。

**机制**：动画声明是"作者级效果"，压过所有 normal 但输给所有 `!important`；正在运行的 transition 永远最高，连 `!important` 也压得住（仅运行期间）。keyframes 里的 `!important` 无效。

**边界**：继承不参与层叠——它只在"没有任何声明"时兜底，不是一条 0 特异性的声明；HTML 呈现属性（`<img width>`）是独立来源。

**追问：`!important` 为什么反转来源顺序？** 这是一套权力平衡：站点默认决定外观，但用户（无障碍）与浏览器（强制可用性）保留最终否决权。

### 3.2 优先级：(A,B,C) 三元组

**结论**：优先级是 `(ID 数, 类/属性/伪类数, 类型/伪元素数)`，**逐位比较、不进位**；通配符、组合符、继承不参与。

| 选择器 | (A,B,C) |
| --- | --- |
| `#nav .item a:hover` | (1,2,1) |
| `:where(#nav) .item` | (0,1,0) |
| `:is(#nav, .item) a` | (1,0,1) |
| `div::before` | (0,0,2) |
| `*` | (0,0,0) |

**机制**：`:is()`/`:not()`/`:has()` 取参数中的**最高**特异性（替换，不是相加）；`:where()` 恒为 0；`:nth-child(An+B of S)` = 伪类 + `S` 的最高值。

**边界**：内联样式不在三元组里，它在第 ③ 道闸门就赢了，与选择器特异性无关；11 个类不会"进位"成 1 个 ID。

**追问：`:not(:is(.a, #b))` 的权重是多少？** `:not()` 取参数最高，参数 `:is(.a, #b)` 也是最高，所以是 (1,0,0)。

### 3.3 @layer 与 !important

**结论**：`@layer` 不改变特异性，只改变"层"这道闸门的比较顺序：**normal 时未分层最高，后声明的层高于先声明的层；`!important` 时完全反转**。

| 对比 | 胜者 | 原因 |
| --- | --- | --- |
| 未分层 normal vs 层内 normal | 未分层 | 未分层是"隐式最后一层" |
| 后声明层 vs 先声明层（normal） | 后声明层 | 层序由首次声明决定 |
| 层内 `!important` vs 未分层 `!important` | 层内 | important 反转层序 |
| 内联 `!important` vs 层内 `!important` | 内联 | 内联在第 ③ 道闸门，早于层 |

**用法**：先声明顺序 `@layer reset, base, layout, components, utilities;`，再用 `@import url(vendor.css) layer(vendor);` 把第三方整包降级；`!important` 守卫要放在**最早**的层里，反转后才最强。

**边界**：层名是全局的；`@layer` 不能替代选择器作用域；`@layer` 内的规则仍然按特异性比较。`!important` 的合理场景很窄：覆盖改不动的第三方、工具类的强制守卫、打印/强制配色等少数兜底，且必须写清撤销条件。

**追问：Tailwind v4 的层结构？** `theme / base / components / utilities` 四层；你写的未分层 CSS 会压过 utilities，这就是"为什么我的样式覆盖不了 Tailwind"的常见原因。

### 3.4 继承与自定义属性

**结论**：继承发生在 **computed value** 阶段；典型可继承属性是字体、文本、颜色、`visibility`、`cursor`，盒模型属性不继承。自定义属性也是"可继承的属性"，作用域就是 DOM 子树。

| 关键字 | 含义 |
| --- | --- |
| `inherit` | 取父元素的计算值 |
| `initial` | 取属性初始值（不是 UA 默认样式） |
| `unset` | 可继承属性按 `inherit`，否则按 `initial` |
| `revert` | 回退到上一来源（如 UA 样式） |
| `revert-layer` | 回退到上一层 |

**机制**：`em` 在 `font-size` 上相对父级计算值，在其他属性上相对自身字号，所以 `font-size: 1.2em` 会逐层复合；`var()` 在计算值阶段替换，回退值只兜"变量缺失"，不兜"替换后对目标属性无效"。

**边界**：未注册的自定义属性在动画里只能 50% 跳变；无效值（IACVT）未注册时按 `unset`，注册后违反语法的值回落到 `initial-value`。`var()` 不能用于选择器、属性名、媒体查询。

**追问：为什么改 `:root` 上的变量会让很多元素重算样式？** 自定义属性默认可继承，所有使用者都依赖它；`@property` 可以声明 `inherits: false` 收窄影响面。

> 判定表与 `@property` 细节见 [层叠、优先级、继承与 CSS 变量](cascade-specificity-and-custom-properties.md)。

---

## 4. Flex 布局

### 4.1 flex:1 到底等于什么

**结论**：`flex: 1` 展开为 **`1 1 0%`**——可长、可缩、初始主轴尺寸为 0；所以它"等分"的是**剩余空间**，不是"把总宽平均分"。

| 声明 | 展开 | 语义 |
| --- | --- | --- |
| `flex: initial` | `0 1 auto` | 默认：可缩不长 |
| `flex: auto` | `1 1 auto` | 内容优先，富余再长 |
| `flex: none` | `0 0 auto` | 固定尺寸，不参与弹性 |
| `flex: 1` | `1 1 0%` | 等分神器 |
| `flex: 2` | `2 1 0%` | 按 2:1 分剩余 |

**机制**：`flex-basis` 定初始尺寸（`auto` 先取 `width/height`，再退回 content）；单值数字只设 grow 并把 basis 置 0%，单值长度只设 basis 并把 grow 置 1；简写会重置未写的分量。

**边界**：纵向 `height: auto` 的 flex 容器里，百分比 basis 可能退回 content，导致"等分高度失效"，要硬等分写 `flex: 1 1 0`；`flex: 0` 是 `0 1 0%`，不是 `none`。

**追问：`flex: 1` 和 `flex: 1 1 auto` 什么时候看起来一样？** 内容等宽时；内容不等宽且容器有富余时差异最明显——差在 basis 是 0 还是 auto。

### 4.2 grow 与 shrink 的分配

**结论**：`flex-grow` 分的是**剩余空间**：`最终 = base + 剩余 × grow / Σgrow`；`flex-shrink` 的权重是 **`shrink × inner base`**，按加权比例收缩，触底后冻结并把溢出转嫁给其他项。

**机制**（例题）：容器 600px，两个 item basis 都是 100px，grow 为 1 和 2 → 剩余 400px，最终 233.3px 与 366.7px。容器 300px、两个 item basis 200px、shrink 都是 1 → 负剩余 −100px，按 200:200 分摊，各缩 50px，最终 150px。

**边界**：`Σgrow < 1` 时只分走相应比例，剩下交给 `justify-content`；`min-width: auto` 会让收缩提前触底；百分比 basis 与 `gap` 会在分行阶段"打架"。

**追问：为什么 shrink 要乘 basis？** 让大盒子按尺寸比例多缩，保持各项收缩幅度与原始尺寸成比例；否则小盒子会被"缩没"。

### 4.3 min-width:auto 陷阱

**结论**：flex item 的 `min-width/min-height: auto` 是 **content-based minimum size**（常见即 `min-content`），只在主轴 `overflow: visible` 时生效——这就是"`flex: 1` 还是溢出"的第一大根因。

**机制**：长单词、`white-space: nowrap`、表格、输入框、`<pre>` 的 min-content 都可能很大；item 不能被压到比它更小，于是撑破容器。

**边界**：`min-width: 0` 只解除约束、不裁剪；`overflow: hidden` 还裁剪并成为滚动容器；省略号要 `min-width: 0 + overflow: hidden + text-overflow: ellipsis + white-space: nowrap` 四件套。

**追问：grid 有同样的问题吗？** 有，grid item 的 `min-width: auto` 同理；轨道侧用 `minmax(0, 1fr)`，项目侧用 `min-width: 0`。

### 4.4 常见布局与 flex vs grid

**结论**：一维、内容驱动用 flex；二维、布局驱动用 grid。组件内部多用 flex，页面骨架多用 grid。

| 场景 | 写法 |
| --- | --- |
| 左右固定、中间自适应 | 侧栏 `flex: 0 0 200px`，中间 `flex: 1 1 0; min-width: 0` |
| 等分 | 每项 `flex: 1`（注意内容最小尺寸） |
| 卡片等高 | 外层 `stretch`（默认）+ 卡片内 `flex-direction: column` + 中部 `flex: 1` |
| 最后一行左对齐 | flex 做不到，用固定 basis、占位元素或 grid |

**机制**：flex 容器默认 `align-items: stretch`，所以同一行 item 天然等高；`margin: auto` 会先吃掉正剩余空间，之后 `justify-content` 失效。

**边界**：`order` 只改视觉顺序，Tab 与读屏仍按 DOM；单行 flex 没有万能 `place-*`（`place-items` 管交叉轴、`place-content` 管主轴）。

**追问：为什么最后一行左对齐 flex 做不到？** grow 会把剩余空间分给最后一行的项目，除非让它们不 grow（固定 basis）或用 grid 的列轨道。

> 弹性尺寸算法全流程见 [Flexbox 布局详解](flexbox-layout.md)。

---

## 5. Grid 布局

### 5.1 fr 的本质

**结论**：`fr` 分的是**剩余空间**，不是"平均分"；裸 `1fr` 等价于 `minmax(auto, 1fr)`，而 `auto` 的最小值通常是 `min-content`——所以内容一大，轨道就被撑破。

| 写法 | 行为 |
| --- | --- |
| `1fr 1fr` | 每个轨道最小是内容最小尺寸，可能溢出 |
| `minmax(0, 1fr) minmax(0, 1fr)` | 最小 0，真正等分，防溢出 |
| `200px minmax(0, 1fr) 150px` | 两栏固定、中间自适应 |

**机制**：Track Sizing 分五阶段——初始化、解析固有尺寸、最大化、展开 `fr`、拉伸 `auto`；`fr` 在"剩余空间"阶段参与，之前已经被内容最小尺寸约束过。

**边界**：防溢出要两层——轨道 `minmax(0, 1fr)` + 项目 `min-width: 0`；只改轨道，项目仍可能用 min-content 撑开。

**追问：`repeat(3, 1fr)` 为什么会被一个长单词撑破？** 轨道最小值是 `auto` → `min-content`，长单词的 min-content 就是整词宽度。

### 5.2 auto-fill 与 auto-fit

**结论**：`auto-fill` 保留空轨道，`auto-fit` 折叠空轨道并把空间分给现有项目；卡片墙的默认写法是 `repeat(auto-fill, minmax(min(100%, 18rem), 1fr))`。

| 场景 | 选择 |
| --- | --- |
| 项目少时希望卡片撑满 | `auto-fit` |
| 希望保持列宽、右侧留空 | `auto-fill` |
| 窄容器防溢出 | `minmax(min(100%, 18rem), 1fr)` |

**机制**：`auto-repeat` 先按容器宽度算出能放几列；`auto-fit` 把空轨道合并为 0，`1fr` 再把剩余空间分给非空轨道。

**边界**：`auto-repeat` 不能与 `subgrid` 或部分固有尺寸函数混用；列数变化会引起布局跳动，卡片内容要能自适应。

**追问：为什么用 `min(100%, 18rem)` 而不是直接 `18rem`？** 容器比 18rem 还窄时，轨道最小值不能超过容器，否则横向溢出。

### 5.3 Subgrid

**结论**：Subgrid 让子网格**共享父级轨道**：子项跨够父轨道后写 `grid-template-rows: subgrid`，就能实现跨卡片、跨区块的行对齐。

**机制**：子网格的线号从 1 重新编号，命名线与 `gap` 从父级继承；继承轴上没有隐式轨道，多出的项目挤进最后一条。

**边界**：`subgrid` 不能写进 `grid-template` 简写；不能跨出父网格；Baseline 2023-09（Chrome/Edge 117、Safari 16.0、Firefox 71），旧内核用 `@supports` 降级。

**追问：subgrid 与 `display: contents` 有什么区别？** 后者丢弃盒子（背景、边框、padding 都没了），前者保留盒子并共享轨道。

### 5.4 dense 的代价与选型

**结论**：`grid-auto-flow: dense` 会"回头填洞"，提高空间利用率，但**视觉顺序会偏离 DOM**，影响 Tab 与读屏顺序。

| 需求 | 方案 |
| --- | --- |
| 响应式卡片墙 | `auto-fit/auto-fill + minmax` |
| 整页骨架 | `grid-template-areas` |
| 仪表盘 | 12 列或 4 列显式网格 |
| 瀑布流 | `columns` 降级；`display: grid-lanes` 仍是实验特性 |

**机制**：auto-placement 四步——确定项、行确定项、定隐式列数、游标扫剩余；`sparse` 不回头，`dense` 回头。

**边界**：上千条轨道会推高布局成本；隐式网格会随项目无限扩张，长列表要虚拟化；`dense` 只适合无阅读顺序的图库。

**追问：Masonry 现在能用吗？** CSS 瀑布流的标准化形态是 CSS Grid Level 3 的 `display: grid-lanes`（配套 `flow-tolerance`）：Safari 26.4 起支持最终语法；Chrome/Edge 140 起 flag 后提供的是替代提案，最终语法仍在实现中；Firefox 仅 Nightly 提供旧语法 `grid-template-*: masonry`；MDN 标 Experimental / Limited availability，未进 Baseline，检测用 `@supports (display: grid-lanes)`。

> 轨道算法与放置规则见 [Grid 布局与 Subgrid](grid-layout-and-subgrid.md)。

---

## 6. 定位与层叠上下文

### 6.1 position 五值对比

**结论**：五个值回答三个问题——**是否脱流、相对谁偏移、能不能用 `z-index`**。

| 值 | 文档流 | 偏移参照 | z-index | 典型用途 |
| --- | --- | --- | --- | --- |
| `static` | 占位 | 无 | 忽略 | 默认 |
| `relative` | 占位 | 自身原位置 | 定位后可用 | 微调、做 absolute 的锚点 |
| `absolute` | 脱流 | 包含块 | 可用 | 浮层、角标 |
| `fixed` | 脱流 | 视口（有例外） | 可用 | 固定导航、遮罩 |
| `sticky` | 不脱流 | 滚动容器 + 阈值 | **总是**创建层叠上下文 | 吸顶标题 |

**机制**：`relative` 的偏移不影响其他元素占位，是"最便宜的 z-index 锚点"；`absolute` 的 `width: auto` 走 shrink-to-fit；`fixed` 与 `sticky` 无条件创建层叠上下文。

**边界**：`sticky` 不脱流，所以父级必须有"可滑动空间"；`relative` 上移可能盖住别人，是层叠问题不是布局问题。

**追问：`relative` 和 `absolute` 都能做锚点，选哪个？** 需要子元素相对自己定位就用 `relative`（不脱流、无副作用）；只需要视觉偏移、不承载子元素时，优先 `translate`。

### 6.2 包含块：所有定位的坐标系

**结论**：包含块决定"偏移和百分比以谁为尺子"，规则按定位方式分：

| 元素 | 包含块 |
| --- | --- |
| 根元素 | 初始包含块（视口矩形） |
| `static/relative/sticky` | 最近块容器的**内容盒** |
| `absolute` | 最近**定位祖先**的 **padding 盒** |
| `fixed` | 视口（除非祖先有 transform 等） |

**机制**：`absolute` 的百分比相对 padding 盒——父级 `width: 400px; padding: 20px`，子级 `width: 100%` 是 **440px**；没有定位祖先时相对初始包含块，不是 `body`（body 的 8px margin 是错觉）。

**边界**：行内祖先做包含块时取首末行内盒的并集，跨行时行为未定义，不要拿跨行 `<a>` 当锚点。

**追问：`transform` 为什么会影响 absolute 的百分比？** 它让祖先成为 fixed 的包含块，也会改变某些定位行为；包含块与层叠上下文是两套父子关系，同一个元素可能只扮演其中一个角色。

### 6.3 fixed 被困与 sticky 失效

**结论**：`fixed` 不相对视口，通常不是"浏览器 bug"，而是祖先创建了新的包含块；`sticky` 不生效，几乎都是"三前提"缺一。

**fixed 被困的祖先属性清单**：`transform`、`filter`、`perspective`、`backdrop-filter`、对应的 `will-change`、`contain: paint|layout`、`container-type`、`content-visibility: auto`。注意 `opacity`、`overflow` **不会**。

| 症状 | 根因 | 修法 |
| --- | --- | --- |
| 弹窗只覆盖卡片 | 祖先有 transform | Portal 到 body、移除属性、`dialog/popover` 进 top layer |
| 固定导航随页面滚走 | 祖先 filter/contain | 同上，按组件边界选最轻的 |

**sticky 三前提**：该轴有非 `auto` 的 `inset`、有滚动容器、父级有滑动空间。失效顺序：阈值 → 祖先 `overflow` → 父级高度 → flex/grid `stretch` → 表格/`display: contents` → 被盖住。

**边界**：`overflow-x: hidden` 会把 `overflow-y` 算成 `auto`，凭空制造滚动容器，是 sticky 失效的头号原因；要裁剪用 `clip`。

**追问：sticky 被盖住算定位问题还是层叠问题？** 层叠。sticky 总是创建层叠上下文，检查祖先的 `z-index` 与兄弟的层叠顺序，而不是改 `top`。

### 6.4 z-index 失效与 top layer

**结论**：`z-index` 失效只有两类——**没生效**（元素不是定位元素，也不是 flex/grid item）和**被关住**（祖先创建了层叠上下文，内部 z-index 只在内部比较）。

**机制**：层叠上下文是绘制原子单元，父级是"主版本号"、自己是"次版本号"；七步顺序：背景边框 → 负 z-index → 块级盒 → 浮动 → 行内 → auto/0 定位 → 正 z-index。

**边界**：`z-index: -1` 在父级创建上下文时位于父背景之上、内容之下；父级没创建时可能"消失"到页面背景后面。`dialog.showModal()`、popover、全屏、可定制 select 进入的 **top layer** 永远压过普通层叠，`::backdrop` 画在元素下方。

**追问：`z-index: 9999` 还被遮挡怎么办？** 沿 DOM 往上找第一个创建层叠上下文的祖先（`transform`、`opacity < 1`、`filter`、`isolation`、`contain`），把弹层 Portal 出去或提升那个祖先的层级；能上 top layer 就不写 9999。

### 6.5 Anchor Positioning

**结论**：`anchor-name` 在锚点元素上声明名字，`position-anchor` 指定锚点，`position-area` 选贴边区域，`anchor()` 在 inset 中引用锚点的边；浮层仍是 `position: absolute`，受包含块规则约束（祖先有 `transform` 仍会被困）。

**边界**：支持面窄——MDN 标 Baseline 2026 但 Firefox 仍为部分实现；生产用 `@supports (anchor-name: --a)` 检测，复杂碰撞与多浮层协同继续用 Floating UI 兜底。

**追问：它和 popover 怎么配合？** popover 负责进 top layer 与轻关闭，anchor positioning 负责贴到触发元素；两者组合能替代大部分 JS 定位代码。

> 创建条件完整清单与 top layer 语义见 [定位、包含块与层叠上下文](positioning-containing-block-and-stacking.md)。

---

## 7. 经典布局与居中

### 7.1 居中方法全表

**结论**：先问三个问题——**谁被居中、尺寸是否已知、是否允许脱流**；答案决定用哪一行。

| 场景 | 方法 | 前提 / 代价 |
| --- | --- | --- |
| 行内内容水平 | 父级 `text-align: center` | 只对行内级内容 |
| 定宽块水平 | `margin-inline: auto` | 必须有确定宽度 |
| 未知宽流内水平 | flex `justify-content: center` 或 grid `justify-items: center` | 最通用 |
| 脱流定宽水平 | `left: 0; right: 0; margin-inline: auto` | 宽高必须确定 |
| 脱流未知宽水平 | `left: 50%; transform: translateX(-50%)` | 不要求宽度，但会建合成层 |
| 单行文本垂直 | `line-height` = 容器高 | 只适合单行 |
| 任意内容垂直 | flex `align-items: center` / grid `align-items: center` | 最通用 |
| 定高脱流垂直 | `top: 0; bottom: 0; margin-block: auto` | 高度必须确定 |
| 未知高脱流垂直 | `top: 50%; transform: translateY(-50%)` | 同水平 |
| 完全居中 | grid `place-items: center` | 最稳；`place-content` 只对 auto 轨道有效 |

**机制**：`inset: 0 + margin: auto` 能居中，是因为 CSS2.1 的绝对定位方程在四个 inset 都确定时，把剩余空间平分给两个 margin；负 margin 居中同样要求已知尺寸。

**边界**：`place-items: center` 在内容比容器高时会裁顶（居中的经典陷阱），弹窗应优先 `<dialog>` + top layer 或允许滚动；`vertical-align: middle` 只是近似。

**追问：为什么 `transform: translate(-50%, -50%)` 不要求宽高？** 百分比相对元素自身尺寸，运行时才知道，所以不需要预先声明。

### 7.2 圣杯与双飞翼

**结论**：两者都是"主内容在 DOM 最前、两侧固定、中间自适应"的 float 时代解法；差别只在**如何给两侧让位**。

| 维度 | 圣杯 | 双飞翼 |
| --- | --- | --- |
| 让位方式 | 容器 `padding` 占位 + 左栏 `relative` 偏移 + 右栏负 margin | 主栏内层 `margin` 占位 |
| 关键值 | 左栏 `margin-left: -100%` + `relative` 偏移，右栏负 `margin-right` | 右栏负 margin 绝对值 ≥ 栏宽 |
| 现代替代 | flex `0 0 200px` + `1 1 0`，或 grid 三列 | 同左 |

**机制**：三栏难点在"主内容先出现在 DOM，但视觉上排第二"；float + 负 margin 把两侧"拉"上来，再用 padding/margin 把主栏内容挤回中间。

**边界**：负 margin 的绝对值必须 ≥ 栏宽，否则重叠；`order`/`grid-area` 只改视觉，Tab 顺序仍按 DOM，可访问性要单独验证。

**追问：为什么当年要求"主内容 DOM 第一"？** SEO 与内容优先渲染；现在用 grid 的区域模板可以直接按视觉排，同时保持 DOM 语义。

### 7.3 页面骨架与 UI 细节

**结论**：现代页面骨架几乎都能用 flex/grid 一行解决；剩下的细节题考的是"边界条件"。

| 需求 | 写法 | 边界 |
| --- | --- | --- |
| sticky footer | body flex column + `main { flex: 1 }`；或 grid `auto 1fr auto` | 移动端别用 `100vh`，用 `dvh` |
| 侧栏独立滚动 | 确定高度 + `overflow: auto` + `min-height: 0` | flex 子项默认 `min-height: auto` 会阻止收缩 |
| 吸顶导航 + 锚点 | `position: sticky` + `scroll-margin-top`/`scroll-padding-top` | 祖先 overflow 是头号失效原因 |
| 单行截断 | `overflow: hidden + text-overflow: ellipsis + white-space: nowrap` | flex/grid 子项要加 `min-width: 0` |
| 多行截断 | `-webkit-line-clamp` + `display: -webkit-box` | 标准 `line-clamp` 仍非广泛可用 |
| 瀑布流 | `columns` 竖排、`display: grid-lanes` 实验、JS 布局 | `columns` 的顺序是竖向的 |

**机制**：sticky footer 的本质是"让 main 吃掉剩余高度"；截断的本质是"让盒子能小于内容的 min-content"（`min-width: 0`）。

**边界**：`100vh` 在移动端等于 `lvh`（大视口），地址栏出现时会溢出；多行截断在 Safari 之外的行为要测。

**追问：`line-clamp` 为什么必须加 `-webkit-`？** 标准属性仍在推进，当前跨浏览器可用的是 `-webkit-line-clamp` 兼容写法。

> 圣杯/双飞翼逐步推演见 [经典布局与居中方案全解](classic-layouts-and-centering.md)。

---

## 8. 响应式与单位

### 8.1 px/em/rem/vw 怎么选

**结论**：单位不是"习惯问题"，而是"参照系问题"——每个单位相对谁，决定了它在嵌套与缩放下的行为。

| 单位 | 相对谁 | 适用 | 坑 |
| --- | --- | --- | --- |
| `px` | 96 DPI 参考像素 | 边框、发丝线、固定尺寸 | 不随用户字号缩放 |
| `em` | `font-size` 上相对父级，其他属性相对自身 | 组件内相对间距、图标 | 嵌套会复合 |
| `rem` | 根字号 | 字号、间距、断点 | 根字号被改会整体缩放 |
| `%` | 按属性（宽度/包含块、行高/字号等） | 流式布局 | 没有统一参照 |
| `vw/vh` | 视口 | 全屏、流式字号 | `vw` 含滚动条，`vh = lvh` |
| `dvh/svh/lvh` | 动态/小/大视口 | 移动端全屏 | `dvh` 变化会触发重排 |
| `cqw/cqi` | 最近查询容器 | 组件内响应式 | 无容器时回退 `sv*` |

**机制**：字号与间距用 `rem` 尊重用户设置；组件内部用 `em` 保持相对比例；布局用 `%`/`fr`；容器内用 `cq*`。

**边界**：`em` 在多层嵌套里指数放大；`rem` 方案（html 字号 + JS 缩放）会劫持用户字号、引发 FOUC，现代不推荐整体缩放。

**追问：移动端还要用 rem 适配吗？** 不再作为主方案。用内容驱动 + `clamp()` 流式字号 + `auto-fit/minmax` 网格 + 少量结构断点，字号上下限用 `rem`。

### 8.2 dvh 解决什么

**结论**：`svh` 是最小且稳定的视口高（内容必可见）、`lvh` 是最大且稳定的（可被地址栏遮挡）、`dvh` 随地址栏动态变化；`dvh` 解决"移动端 `100vh` 溢出"。

**机制**：`vh` 目前等于 `lvh`；地址栏收起时可视高度变大，`100vh` 的元素就超出屏幕。软键盘只缩 **visual viewport**，`dvh` 不包含键盘高度。

**边界**：`dvh` 变化会触发重排，别拿它做动画；首屏内容用 `svh`（保证可见），全屏遮罩用 `dvh`，稳定背景用 `lvh`。

**追问：为什么 iOS 上 `100vh` 会溢出？** `vh` 取的是大视口高度，地址栏显示时实际可视高度更小；`100dvh` 跟随当前可视高度。

### 8.3 媒体查询 vs 容器查询

**结论**：媒体查询看**视口**，适合页面骨架；容器查询看**容器尺寸**，适合组件内部——同一个卡片放进侧栏和主区，应该由容器决定布局。

| 维度 | 媒体查询 | 容器查询 |
| --- | --- | --- |
| 依据 | 视口/设备特性 | 最近查询容器的尺寸 |
| 适用 | 页面级断点、打印、偏好 | 组件级响应式 |
| 单位 | `em`（按初始字号） | `cqw/cqi` |
| 支持 | 广泛 | Baseline 2023（Chrome 105、Safari 16、Firefox 110） |

**机制**：`container-type: inline-size` 是主力；`size` 要求高度确定，否则塌成 0；`@container` 只作用于后代，不能选中容器自身。

**边界**：`container-type` 附带布局包含，会影响 fixed 后代与层叠；样式查询只支持自定义属性且非 Baseline；断点不能写成 `var()`（媒体查询在选择元素前求值）。

**追问：断点该由设备还是内容决定？** 由内容决定——把布局挤坏的那个宽度就是断点；设备型号只是参考，不是依据。

### 8.4 1px、100vw 与逻辑属性

**结论**：移动端三个高频坑各有固定解法：**1px 边框**用 `0.5px` + `@media (min-resolution: 2dppx)` 或伪元素 `scaleY(0.5)`；**100vw 溢出**改用 `100%`；**RTL/竖排**用逻辑属性。

**机制**：`border-width` 按设备像素吸附（border snapping），DPR 2 上 0.5px 等于 1 物理像素；`100vw` 包含滚动条宽度；逻辑属性把 `width/height` 映射为 `inline-size/block-size`。

**边界**：DPR 1 上 0.5px 会吸附成 1px 或消失；逻辑属性与物理属性共享同一槽位，混用按声明顺序与特异性决胜；图片、阴影等物理效果仍需单独镜像。

**追问：`100vw` 为什么在有滚动条的桌面也溢出？** `vw` 按视口宽度算，不含滚动条占位，内容宽度却是扣除滚动条后的可用宽度；用 `100%` 或 `scrollbar-gutter: stable`。

> 单位对照与适配方案演进见 [响应式、单位体系与移动端适配](responsive-units-and-adaptation.md)。

---

## 9. 渲染性能

### 9.1 重排与重绘

**结论**：**Layout（重排）** 重新计算几何，**Paint（重绘）** 重新生成绘制指令；几何/字体变化触发两者，颜色/阴影/圆角只触发重绘，`transform/opacity` 在独立层上可只走合成。

| 改动 | Style | Layout | Paint | Composite |
| --- | --- | --- | --- | --- |
| `color`、`background-color`、`border-color` | — | — | ✓ | — |
| `box-shadow`、`border-radius` | — | — | ✓ | — |
| `width/height/padding/margin/top` | ✓ | ✓ | ✓ | — |
| `font-size/line-height` | ✓ | ✓ | ✓ | — |
| `transform/opacity`（已成层） | — | — | — | ✓ |

**机制**：布局成本通常按文档里的布局对象数计；绘制成本 ≈ 面积 × 复杂度 × 失效范围；合成成本与层数、层面积、显存带宽有关。

**边界**："只重绘"也可能很贵（大面积模糊、阴影）；`display: none` 不生成盒子、触发布局，`visibility: hidden` 保留布局只不绘制。

**追问：为什么表格和长文本布局贵？** 表格的列宽依赖内容，可能多轮测量；长文本涉及断行与字体度量，布局对象多。

### 9.2 只合成属性与 will-change

**结论**：`transform` 与 `opacity` 在独立层上可以只走合成线程；`will-change` 是"提前告知"，正确用法是**即将变化时加、结束撤销**，不是全站常驻。

**机制**：独立层让动画不回主线程，但代价是显存：`宽 × 高 × DPR² × 4 字节`；375×812 的整屏层在 DPR 3 下约 11MB。

**边界**：`will-change` 会提前创建层叠上下文与包含块，长期占用显存；规范只是"提示"，引擎可以忽略；层爆炸比不优化更糟。

**追问：`translateZ(0)` 还能当建层 hack 吗？** 能用但不推荐——它等价于强制建层，内存代价不受控，且会改变层叠与包含块语义。

### 9.3 layout thrashing

**结论**：**写后读**（或读写交错）会强制浏览器立即布局，循环里就变成 layout thrashing；修法是**先批量读、再批量写**。

```js
// 反例：每次写样式后立刻读几何，强制同步布局
for (const el of items) {
  el.style.width = el.offsetWidth + 10 + 'px';
}

// 正例：先读齐，再统一写
const widths = items.map((el) => el.offsetWidth);
items.forEach((el, i) => { el.style.width = widths[i] + 10 + 'px'; });
```

**机制**：`offsetWidth`、`getBoundingClientRect()`、`scrollTop` 等读取会 flush 待处理的样式与布局；在 rAF 里也要遵守同样的批量原则。

**边界**：Web Components/框架的测量逻辑也会触发；用 `ResizeObserver` 替代轮询测量，减少主动读取。

**追问：怎么在 Performance 面板确认？** 看主线程轨道里紧挨着 Style/ Layout 的紫色块，以及 "Forced reflow" 警告；长任务里反复出现就是它。

### 9.4 contain 与 content-visibility

**结论**：`contain` 缩小失效范围（布局/绘制/尺寸/样式的包含），`content-visibility: auto` 让离屏子树**跳过样式、布局与绘制**，但内容仍在 DOM 与无障碍树里。

| 值 | 语义 | 副作用 |
| --- | --- | --- |
| `contain: layout` | 内部布局不影响外部，建立独立格式化上下文 | 成为包含块与层叠上下文 |
| `contain: paint` | 裁剪到边框盒 | 成为包含块与层叠上下文，fixed 后代被困 |
| `contain: size` | 尺寸不受内容影响 | **未给尺寸会塌成 0** |
| `contain: style` | 计数器/引号作用域 | 影响有限 |
| `content-visibility: auto` | 离屏跳过渲染 | 需要 `contain-intrinsic-size` 占位 |

**机制**：`content-visibility: auto` 隐含 `contain: layout paint style`，滚动到附近才渲染；占位尺寸用 `contain-intrinsic-size: auto 500px`。

**边界**：浏览器查找（Ctrl+F）或测量 API 会强制渲染命中区块；`content-visibility: hidden` 的内容不可查找、不可聚焦；它不能替代虚拟列表（DOM 仍然存在）。

**追问：`content-visibility` 和虚拟列表怎么选？** 长列表优先虚拟化（减少 DOM）；"很长但结构固定、需要保留 DOM/查找"的页面区块用 `content-visibility`。

### 9.5 display / visibility / opacity 三态隐藏

**结论**：三者不是"都能隐藏"的同义词：`display: none` 不生成盒子，`visibility: hidden` 保留布局但不绘制，`opacity: 0` 保留布局与命中、只把像素画成透明。

| 方案 | 布局 | 绘制 | 命中测试 | 焦点/无障碍树 | 层叠上下文 |
| --- | --- | --- | --- | --- | --- |
| `display: none` | 不生成盒子，触发布局 | 不绘制 | 不命中 | 不可聚焦、不在无障碍树 | 不创建 |
| `visibility: hidden` | 保留占位 | 不绘制 | 不命中 | 不可聚焦、通常不在无障碍树 | 不创建 |
| `opacity: 0` | 保留占位 | 绘制但透明 | **仍命中** | 可聚焦、仍在无障碍树 | 创建 |

**追问：做"淡出后隐藏"用哪个？** `opacity` 可过渡，但要配合 `pointer-events: none` 防止透明层拦截点击；彻底移除用 `display: none`，过渡需 `allow-discrete` + `@starting-style`。

> 管线细节与线上事故复盘见 [渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)。

---

## 10. 动效

### 10.1 transition 与 animation

**结论**：`transition` 是**两个样式状态之间的插值**，必须有"旧值"才能触发；`animation` 是**显式关键帧 + 文档时间线**，可以自动播放、循环、多段。

| 维度 | transition | animation |
| --- | --- | --- |
| 驱动 | 属性计算值变化 | 时间线 + `@keyframes` |
| 循环 | 不支持 | `animation-iteration-count` |
| 触发 | 状态变化（hover/class） | 元素出现即播放 |
| 中断 | 反向过渡、缩短因子 | 可暂停/取消/反向 |
| 适用 | 交互反馈、进出场 | 加载、循环、复杂序列 |

**机制**：`transition` 要写在**基础规则**上，进出两个方向才都有动画；写在 `:hover` 里只有进入有动画。`animation-fill-mode` 决定结束后是否保留终态（`none` 会"跳回"）。

**边界**：`transition` 在层叠顺序上高于 `animation`（运行期间）；多个动画争同一属性时列表靠后者胜；`transitionend` 可能因取消不触发，关键逻辑别只靠它。

**追问：为什么 hover 离开时没有过渡？** 离开后的状态没有 `transition` 声明；把声明放回基础选择器即可。

### 10.2 display 过渡

**结论**：`display` 是离散属性，默认在 50% 处跳变；现代做法是 `transition-behavior: allow-discrete` + `@starting-style`，让 `display: none` 的进出场也能过渡。

| 能力 | 状态（2026-11） |
| --- | --- |
| `@starting-style` | Baseline 2024（2024-08 起新可用） |
| `transition-behavior: allow-discrete` | Chrome 117 / Safari 17.4；Firefox 129 部分 |
| `display` 作为可过渡属性 | Chrome 117 / Safari 18；Firefox 仍缺 |

**机制**：`none → 非 none` 的 `display` 在 0% 翻转，反向在 100% 翻转；`@starting-style` 给"首次渲染/从 none 出现"的元素一个变化前起点。

**边界**：Firefox 支持了 `allow-discrete` 语法却没有实现 `display` 的离散插值，所以整条链路至今**不是 Baseline**；降级用 JS 加类、`animation` 或保留 DOM 到动画结束。

**追问：`@starting-style` 和 `allow-discrete` 分工是什么？** 前者补"起点值"，后者允许离散属性参与过渡；两者常一起用，但要分别判断兼容性。

### 10.3 滚动驱动与 View Transitions

**结论**：滚动驱动动画把"时间线"换成"滚动/可见进度"——`scroll()` 绑滚动容器，`view()` 绑元素可见进度，`animation-range` 截取生效区间；View Transitions 把"旧快照 → 新快照"做成系统级交叉动画。

| 能力 | Baseline（2026-11 核实） |
| --- | --- |
| `animation-timeline` / `scroll()` / `view()` | 2026（2026-10 起新可用） |
| 同文档 View Transitions | 2025（2025-10 起新可用） |
| 跨文档 `@view-transition` | 非 Baseline |

**机制**：滚动驱动不占主线程、不需要节流，合成友好属性可在合成器完成；VT 生命周期是"拍旧快照 → 回调改 DOM → 拍新快照 → 伪元素树交叉/形变"，`view-transition-name` 必须新旧同名才配对。

**边界**：滚动驱动不能读写 DOM，只能驱动可动画属性，时间类属性无效；VT 的 old/new 是图像，主要是 `transform/opacity`，另支持 `object-fit`、`mix-blend-mode` 等图像属性；跨文档 VT 仍未进 Baseline。

**追问：滚动动画比 JS 监听好在哪里？** 不占主线程、没有节流抖动、与滚动同步；代价是表达能力有限，复杂编排仍要 JS。

### 10.4 prefers-reduced-motion

**结论**：减少动效是**降级**不是全禁——保留必要的状态反馈，去掉大幅位移、视差与循环动画。

**机制**：`@media (prefers-reduced-motion: reduce)` 里把动画时长降到 `0.01ms` 比 `animation: none` 更安全，因为后者会吞掉 `animationend`，依赖事件结束的逻辑会挂起。

**边界**：闪烁合规看 WCAG 2.3.1（≤3 次/秒）；`transform` 动画不产生 CLS，`height/top` 展开会产生。

**追问：动画导致 CLS 吗？** 只动 `transform/opacity` 不会；改 `height`、`top`、插入 DOM 会。用 `aspect-ratio`/固定尺寸预留空间。

> 动画时间线与 VT 伪元素树见 [过渡、动画与滚动驱动动画](transitions-animations-and-scroll.md)。

---

## 11. 现代选择器与新特性

### 11.1 :has()

**结论**：`E:has(rs)` 选中的是 **E**，参数是相对选择器；它能表达"父级/前兄弟"关系，不能表达"后兄弟"。

**机制**：`:has()` 的参数以 E 为锚点做相对匹配，例如 `.card:has(> img)` 选"含直接图片的卡片"，`h2:has(+ p)` 选"后面紧跟段落的标题"。

**边界**：四条硬限制——不能嵌套 `:has()`、伪元素不能做参数或锚点、特异性取参数最高、DOM 变化时失效范围可能很大（整页重算风险）。降级用 `@supports selector(:has(*))`，基础样式不能依赖它。

**追问：`:has()` 能替代 JS 吗？** 静态的父子/兄弟关系可以；涉及异步状态、复杂条件仍要 JS，且要评估失效集性能。

### 11.2 :is() 与 :where()

**结论**：两者都是**可原谅选择器列表**（参数里有一个非法选择器，整条仍有效）；`:is()` 取参数最高特异性，`:where()` 恒为 0。

| 选择器 | 特异性 | 用途 |
| --- | --- | --- |
| `:is(h1, h2, .title)` | 取 `.title` → (0,1,0) | 合并重复规则 |
| `:where(h1, h2, .title)` | (0,0,0) | 可被任意规则覆盖的默认值 |
| `:not(.a, .b)` | 取最高 → (0,1,0) | 排除多个条件 |

**机制**：`:not()` 与 `:has()` **不是**可原谅列表，参数非法则整条失效；要宽容就写 `:not(:is(...))`。

**边界**：`:where()` 不是"更低优先级"，而是"零特异性"；它仍然参与层叠的来源与层比较。

**追问：组件库为什么爱用 `:where()`？** 默认样式零特异性，使用方用任意选择器都能覆盖，不用 `!important`。

### 11.3 焦点与 :focus-visible

**结论**：`:focus-visible` 是 UA 启发式——键盘 Tab 聚焦通常匹配，鼠标点击通常不匹配，脚本 `focus()` 视元素与浏览器而定；它让键盘用户看得到焦点环，鼠标用户不被 outline 打扰。

**边界**：不要裸写 `outline: none`；要自定义就换成 `:focus-visible { outline: 2px solid …; outline-offset: 2px }` 并保证对比度。WCAG 2.4.7 要求键盘焦点可见，`outline: none` 又不给替代会被判失败。

**追问：`:focus` 和 `:focus-visible` 怎么选？** 需要"任何聚焦都反馈"用 `:focus`；只想给键盘用户加环用 `:focus-visible`，两者可以叠加。

### 11.4 Nesting 与 @scope

**结论**：CSS Nesting 的 `&` 等价于 `:is(父选择器列表)`，**特异性取父列表最高值，不是展开后的选择器**；`@scope` 提供"作用域根 + 边界 + 邻近性"的作者级作用域。

| 维度 | CSS Nesting | Sass/Less |
| --- | --- | --- |
| 变量 | 自定义属性（运行时） | 编译期变量 |
| 混入/函数 | 无原生等价 | mixin/function |
| 特异性 | `&` 按 `:is()` 规则 | 按展开文本计算 |
| at-rule 嵌套 | 原生支持 | 支持 |

**机制**：`@scope (.card) to (.content) { ... }` 把规则限制在根与边界之间（donut）；同一元素被多个 scope 命中时，**邻近性**（跳数少者）胜，这是 Cascade 6 新增的一道闸门。

**边界**：Nesting Baseline 2023-12；`@scope` Baseline 2026-03；`@scope` 不是隔离——继承、CSS 变量、`!important` 仍会穿透。

**追问：`@scope` 与 Shadow DOM 的区别？** 前者是作者级作用域与排序规则，样式仍可被外部影响；后者是浏览器硬边界，选择器与继承都被截断（继承属性与变量除外）。

### 11.5 新特性一览与 Baseline

**结论**：现代 CSS 的能力扩张集中在"作用域/层叠治理、组件级响应式、颜色与动画"三块；用之前先查 Baseline，别拿实验特性上生产。

| 特性 | 解决什么 | Baseline（专题核实口径） |
| --- | --- | --- |
| `@layer` | 用层管理顺序，替代加选择器 | 2022-03（Chrome 99 / Firefox 97 / Safari 15.4） |
| 容器查询 | 组件按容器宽度响应 | 2023-02（Chrome 105 / Safari 16 / Firefox 110） |
| `:has()` | 父级/前兄弟选择 | 2023-12（Chrome 105 / Safari 15.4 / Firefox 121） |
| CSS Nesting | 原生嵌套 | 2023-12（Chrome 120 / Safari 17.2 / Firefox 117） |
| Subgrid | 共享父级轨道 | 2023-09（Chrome 117 / Safari 16.0 / Firefox 71） |
| `oklch()` / `color-mix()` | 感知均匀调色、混色 | 2023-05（三引擎可用） |
| `@property` | 变量有类型、可动画 | 2024-07（Baseline 2024） |
| `dvh/svh/lvh` | 移动端动态视口 | 2022（Chrome 108 / Safari 15.4 / Firefox 101） |
| `linear()` | 多段折线缓动 | 2023-12（三引擎可用） |
| `@starting-style` | 首次渲染/display 切换的起点 | 2024-08（Baseline 2024） |
| 滚动驱动动画 | 滚动进度驱动关键帧 | 2026-10（Baseline 2026） |
| 同文档 View Transitions | 快照交叉动画 | 2025-10（Baseline 2025） |
| `@scope` | 作者级作用域 + 邻近性 | 2026-03（Baseline 2026） |
| Anchor Positioning | CSS 原生浮层定位 | 2026-01（MDN 标 Baseline 2026，部分实现需兜底） |
| grid lanes（原 Masonry） | 瀑布流布局 | 未进 Baseline：Safari 26.4 支持最终语法，Chrome/Edge 140 flag 为替代提案，Firefox 仅 Nightly 旧语法 |

**机制**：这些特性大多不改变层叠与盒模型的基本规则，而是在其上增加"排序维度"（层、邻近性）或"查询维度"（容器、滚动进度）。

**边界**：Baseline 只说明"主流引擎可用"，不代表你的用户群都升级了；关键布局要有 `@supports` 降级，实验特性（`display: grid-lanes`、跨文档 VT、样式查询）不要作为唯一方案。

**追问：怎么快速判断一个 CSS 特性能不能用？** 查 MDN 的 Baseline 徽标与 caniuse 覆盖率，再看项目浏览器基线；不确定就写"以 MDN Baseline 为准"。

### 11.6 选择器性能与治理

**结论**：样式匹配从右往左，以最右的 class/ID 为锚点；现代引擎有规则索引与 bloom filter，选择器写法通常不是瓶颈，**失效元素数 × 候选规则数**才是。

**边界**：`:has()` 的失效集可能很大，DOM 变化会触发整页重算风险；缩小失效范围（`contain`、`content-visibility`）比微调选择器更有效。

**追问：`.a .b .c` 比 `.c` 慢吗？** 单次匹配略慢，但真正的成本是失效范围；`.c` 若命中很多元素反而更贵。

> 失效集、`:has()` 重算风险与 DevTools 匹配查看见 [现代选择器、Nesting 与 @scope](modern-selectors-and-nesting.md)；定位类新特性见 [定位、包含块与层叠上下文](positioning-containing-block-and-stacking.md)。

---

## 12. 颜色与排版

### 12.1 颜色空间怎么选

**结论**：`rgb/hsl` 兼容最好但感知不均匀；`oklch` 感知均匀、适合生成色阶；`color-mix()` 默认在 `oklab` 里混；相对颜色语法可以从一个令牌派生另一个。

| 空间 | 特点 | 典型用途 |
| --- | --- | --- |
| `rgb` / `hsl` | sRGB，兼容最好；HSL 的 L 不是亮度 | 兜底、简单色值 |
| `lab` / `lch` | CIELAB，感知较均匀 | 高质量配色 |
| `oklab` / `oklch` | 感知更均匀，L/C/H 直观 | 设计令牌、色阶、暗色模式 |
| `color-mix()` | 指定空间混色，默认 oklab | 派生 hover/disabled 色 |

**机制**：`oklch(0.7 0.15 40)` 的 L 是 0~1、C 上限随 L/H 变、H 是角度；`color-mix(in oklab, var(--brand) 20%, white)` 做浅色；相对颜色 `oklch(from var(--brand) calc(l + 0.06) c h)` 做 hover。

**边界**：HSL 同 L 的黄和蓝明暗差巨大，不能直接当"亮度"；半透明颜色的对比度要按最终合成色算；超色域会被映射。

**追问：暗色模式能直接 `filter: invert()` 吗？** 不能——品牌色、图片、阴影都会失真；用令牌重映射（第 13 章）。

### 12.2 字体加载与 font-display

**结论**：`font-display` 决定"字体没到时文字怎么显示"，五个值本质是 block 期与 swap 期的取舍。

| 值 | block 期 | swap 期 | 结果 |
| --- | --- | --- | --- |
| `auto` | 浏览器默认（通常类似 block） | — | 不确定 |
| `block` | 长（约 3s） | 无限 | FOIT，文字可能长时间不可见 |
| `swap` | 极短 | 无限 | FOUT，先回退后换 |
| `fallback` | 极短 | 短（约 3s） | 折中 |
| `optional` | 极短 | 无 | 零 CLS，可能看不到品牌字体 |

**机制**：字体不阻塞 CSSOM，但阻塞文字绘制；字体度量变化会触发布局，回退字体与品牌字体差异越大，CLS 越明显。

**边界**：`preload as="font"` 必须带 `crossorigin`，否则双下载；中文字体大，必须子集化 + `unicode-range`；`swap` 带来的重排要用 `size-adjust`/`font-size-adjust` 对齐。

**追问：中文站点为什么常用 `swap` 或 `optional`？** 字体文件大、下载慢，长时间 FOIT 不可接受；`optional` 进一步保证零 CLS，代价是弱网下可能一直用回退字体。

### 12.3 可变字体与中文字体

**结论**：可变字体一个文件覆盖多字重/多轴，`font-weight: 100 900` 声明范围，`font-weight: 450` 使用中间值；中文字体优先系统字体栈 + 子集化。

**机制**：`font-variation-settings` 是低层接口，会覆盖 `font-weight` 等高层属性；自定义轴用大写四字符标签。中文栈按平台排：`PingFang SC`（macOS/iOS）、`Microsoft YaHei`（Windows）、`Noto Sans SC`（Android/Linux），通用族收尾。

**边界**：可变字体解析有成本，旧浏览器回退到静态字重；`unicode-range` 分片能按字符下载，但分片过多会增加请求。

**追问：中文字体怎么减体积？** 子集化（按用到的字符集或动态子集）+ WOFF2 + `unicode-range`；能接受视觉差异时直接用系统字体栈。

### 12.4 text-wrap 与滤镜成本

**结论**：`text-wrap: balance` 让短标题的行长更均衡，`pretty` 避免孤字但支持窄且慢；`filter`/`backdrop-filter` 的成本是"面积 × 每像素运算量 × 每帧是否重算"。

**机制**：`balance` 只适合行数有限的标题（浏览器有行数上限）；`filter` 会创建层叠上下文与 fixed 包含块；`backdrop-filter` 需要透明背景，滚动时每帧重采样。

**边界**：动画里别动 `filter`、`box-shadow`、`backdrop-filter`；`drop-shadow` 跟随 alpha，`box-shadow` 跟随盒子；毛玻璃在低端机上是"滚动掉帧"的常见来源。

**追问：毛玻璃为什么卡？** 每帧都要读取背景、模糊、再合成，成本与面积成正比；滚动时背景不断变化，无法缓存。

> 颜色函数、字体描述符与滤镜成本模型见 [颜色、字体与视觉效果](colors-typography-and-visuals.md)。

---

## 13. CSS 架构与工程化

### 13.1 方法论：各自补哪个洞

**结论**：OOCSS 补复用、SMACSS 补组织、BEM 补命名、ITCSS 补顺序、Utility-first 取消命名；它们都是**约定**，不是隔离机制。

| 方法论 | 解决 | 代价 |
| --- | --- | --- |
| OOCSS | 结构与皮肤分离，提高复用 | 抽象成本，类名增多 |
| SMACSS | 按 base/layout/module/state/theme 分类 | 需要团队纪律 |
| BEM | `block__element--modifier` 命名可预测 | 类名长；不提供作用域 |
| ITCSS | 七层倒三角，治理层叠顺序 | 需要构建与约定 |
| Utility-first | 不再命名，产物只含有用类 | 模板可读性、arbitrary 泛滥 |

**机制**：BEM 的 element 只有一级，modifier 必须与基础类同用；没有 lint 的 BEM 只是"看起来有规范"。

**边界**：方法论解决不了全局污染，只能降低概率；真正的边界要靠 CSS Modules、Shadow DOM 或 `@scope`。

**追问：Tailwind 算方法论还是工具？** 两者都是——它把"原子化"方法论做成了工具链，收益来自"取消命名 + 按需产物"，不是类名本身。

### 13.2 隔离与作用域：八种方案

**结论**：隔离强度与成本正相关：命名约定 < 构建期哈希 < 运行时 CSS-in-JS < Shadow DOM；选型是"为你的场景挑一个付得起的边界"。

| 方案 | 隔离什么 | 成本 | 适用 |
| --- | --- | --- | --- |
| 全局 + BEM | 只靠命名，不隔离 | 最低，依赖纪律 | 小团队、老项目 |
| CSS Modules | 构建期哈希 class/动画名 | 低，需构建 | 组件库、React/Vue |
| 运行时 CSS-in-JS | 组件级作用域 + 动态样式 | 包体、序列化、SSR 抽取 | 动态主题多、团队熟悉 JS |
| 零运行时 CSS-in-JS | 构建期编译，运行时 0 | 构建插件耦合 | 组件库、设计系统 |
| Shadow DOM | 浏览器硬边界 | 弹层/表单/a11y 成本 | Web Components、微前端 |
| `@scope` + `@layer` | 作者级作用域 + 顺序 | 新特性，需降级 | 渐进增强 |
| iframe | 完全隔离 | 通信、性能、体验 | 第三方嵌入、极端隔离 |
| 微前端前缀 | 选择器前缀 | 需构建与约定 | qiankun 等 |

**机制**：CSS Modules 的 `composes` 输出多个类名而不是复制声明；Shadow DOM 的继承属性与 CSS 变量可穿透，`::part` 是白名单，`::slotted` 只选顶层。

**边界**：CSS Modules 不隔离元素选择器与全局样式；运行时 CSS-in-JS 在流式 SSR 下要处理抽取、注入与 hydration 一致；Shadow DOM 里弹层、表单关联与焦点管理都要额外处理。

**追问：微前端样式冲突怎么解？** 优先前缀 + CSS Modules；qiankun 的 strict 模式用 Shadow DOM，experimental 模式做选择器前缀（但 `@keyframes`/`@font-face`/`@import` 不改写）；iframe 是最后手段。

### 13.3 设计令牌与构建链

**结论**：令牌分三层——**primitive → semantic → component**，组件只消费 semantic，主题只重映射 semantic；运行时主题必须用 CSS 变量。

| 层 | 例子 | 谁消费 |
| --- | --- | --- |
| primitive | `--blue-500: oklch(...)` | 只被 semantic 引用 |
| semantic | `--color-primary: var(--blue-500)` | 组件、工具类 |
| component | `--button-bg: var(--color-primary)` | 单个组件 |

**机制**：构建链通常是"预处理 → PostCSS 转换 → CSS Modules → 抽取/分包 → 压缩 → 关键 CSS 内联"；Lightning CSS 把解析、降级、压缩做成一体，Tailwind v4 用它做前缀与转换。

**预处理器边界（必考）**：Sass/Less 的变量是编译期常量，不能运行时换主题；它们提供模块、mixin 与循环，但**不解决作用域与优先级**。原生 Nesting、`@layer`、`@property` 已覆盖大半场景，预处理器现在主要剩下 mixin/函数与旧构建链兼容。

**边界**：PurgeCSS 会误删 JS 拼接的类名，要用 safelist 或 Tailwind 的 `@source inline()`；CSS 体积预算按"首屏 gzip + 单路由增量"两个指标卡 CI。

**追问：为什么 token 要分三层？** 组件只认语义层，换品牌/暗色只改语义映射，不用动组件；primitive 保证色阶一致，component 层处理局部例外。

### 13.4 选型矩阵与"你们项目怎么管 CSS"

**结论**：组件库/设计系统优先 **token + CSS Modules 或零运行时 CSS-in-JS**；业务页可以用 Tailwind，但必须组件封装 + token 化 + 禁 arbitrary 泛滥；不建议新项目裸用全局 BEM 且无 lint。

**机制**：选型看五个维度——隔离强度、运行时成本、SSR 兼容、动态主题能力、团队熟悉度；没有一项全赢。

**边界**：运行时 CSS-in-JS 在 SSR/流式场景的成本（抽取、注入、hydration、包体）必须在选型时明说；Tailwind 全量铺开会让复杂视觉组件类名爆炸。

**追问：面试问"你们项目怎么管 CSS"怎么答？** 用四段式：**背景**（几条产品线、多少人、共用组件库、之前的冲突工单）→ **方案**（`@layer` 分层、token 三层、CSS Modules、Tailwind 只做布局）→ **权衡**（没上运行时 CSS-in-JS 的 SSR 成本、Tailwind 不全量铺开的原因）→ **结果**（主题切换即时生效、冲突工单下降、首屏 CSS 体积下降、CI 加 stylelint 与体积预算）。

> 八种隔离方案对照与迁移路线见 [CSS 架构、方法论与工程化](css-architecture-and-scaling.md)。

---

## 14. Baseline 与特性时间线（2022~2026）

**结论**：把新特性按年份排开，能看出三条主线——**治理**（`@layer`、`@scope`、Nesting）、**响应式**（容器查询、`dvh`、subgrid）、**表现力**（`oklch`、滚动驱动、View Transitions、anchor positioning）。

| 年份 | 特性 | 状态 / 版本口径 |
| --- | --- | --- |
| 2022 | `@layer` | 2022-03 起可用（Chrome 99 / Firefox 97 / Safari 15.4） |
| 2022 | `dvh/svh/lvh` | Baseline 2022（Chrome 108 / Safari 15.4 / Firefox 101） |
| 2023 | 容器查询 + `cq*` 单位 | 2023-02 起三引擎可用（Chrome 105 / Safari 16 / Firefox 110） |
| 2023 | Subgrid | 2023-09 起三引擎可用（Chrome 117 / Safari 16.0 / Firefox 71） |
| 2023 | `oklch()` / `color-mix()` | 2023-05 起三引擎可用 |
| 2023 | `:has()` | 2023-12（Chrome 105 / Safari 15.4 / Firefox 121） |
| 2023 | CSS Nesting | 2023-12（Chrome 120 / Safari 17.2 / Firefox 117） |
| 2023 | `linear()` 缓动 | 2023-12 起三引擎可用 |
| 2024 | `@property` | 2024-07 起新可用（Baseline 2024） |
| 2024 | `light-dark()` | 2024-05 起三引擎可用 |
| 2024 | `text-wrap: balance` | Baseline 2024（Chrome 130 完整 / Safari 17.5 / Firefox 121） |
| 2024 | `@starting-style` | 2024-08 起新可用（Baseline 2024） |
| 2025 | 同文档 View Transitions | 2025-10 起新可用（Chrome 111 / Safari 18 / Firefox 144） |
| 2025 | 标准滚动条属性 | 2025-12 起 Baseline（Safari 26.2 补齐） |
| 2026 | `@scope` | 2026-03 起新可用（Chrome 118 / Safari 17.4 / Firefox 146） |
| 2026 | 滚动驱动动画 | 2026-10 起新可用（Chrome 115 / Safari 26 / Firefox 159） |
| 2026 | Anchor Positioning | 2026-01 起 MDN 标 Baseline 2026；Firefox 仍部分支持，需兜底 |
| 2026 | grid lanes（原 Masonry） | 未进 Baseline；Safari 26.4 支持最终语法，Chrome/Edge 140 flag 为替代提案，Firefox 仅 Nightly 旧语法 |

**机制**：MDN 徽标分 Newly/Widely available；徽标旁 "available across browsers since X" 的 X 是首次三引擎可用的日期，与徽标等级是两个维度（Widely 需再等约 30 个月）。本文表格统一用"三引擎可用年月"，专题开篇引用 MDN 徽标原文，两者不矛盾。

**边界**：时间线只说明"平台能力"，不说明"你的用户能用"；企业内网、旧版 Safari、国产浏览器的内核版本都要单独确认。

**追问：2026 年最值得关注的三个特性？** `@scope`（作者级作用域）、滚动驱动动画（无 JS 的滚动叙事）、anchor positioning（浮层定位终于进 CSS）；三者都还处在"能用但要兜底"的阶段。

> 各特性的限制与降级写法见 [过渡、动画与滚动驱动动画](transitions-animations-and-scroll.md)、[现代选择器、Nesting 与 @scope](modern-selectors-and-nesting.md)、[Grid 布局与 Subgrid](grid-layout-and-subgrid.md)；定位类特性的兼容性见 [定位、包含块与层叠上下文](positioning-containing-block-and-stacking.md)。

---

## 15. 快问快答 41 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | CSS 的三根支柱 | 层叠、继承、盒模型与格式化上下文 |
| 2 | CSS 为什么难维护 | 全局命名空间 + 层叠特异性 + 无模块系统 + 死代码不可判定 + 协作无边界 |
| 3 | 标准盒模型与 IE 盒模型 | content-box 的 width 只算内容；border-box 的 width 含 padding+border |
| 4 | margin 合并有哪几种 | 相邻兄弟、父子、空元素自合并；只在块轴、同一 BFC、in-flow 块级盒 |
| 5 | 父元素高度为什么是 0 | 浮动脱流、不计入父 auto 高度；用 `flow-root`/BFC 包含 |
| 6 | BFC 是什么、怎么触发 | 独立块级布局区域；float、absolute/fixed、inline-block、overflow 非 visible（clip 除外）、flow-root、flex/grid item、contain 等 |
| 7 | BFC 的三个作用 | 包含浮动、阻止跨边界 margin 合并、不被浮动覆盖 |
| 8 | BFC 是"独立渲染区域"吗 | 不是；只隔离布局，不隔离继承/层叠，不包 absolute/fixed |
| 9 | inline 元素能设宽高吗 | 非替换 inline 不能；垂直 margin 无效，垂直 padding 只画不撑行盒 |
| 10 | img 底部空隙怎么来的 | 基线是 bottom margin edge，行盒留 descender；`display: block` 最干净 |
| 11 | 层叠全序 | 来源与重要性 → 上下文 → 内联 → 层 → 特异性 → 顺序 |
| 12 | 优先级怎么算 | `(A,B,C)` 逐位比较不进位；通配、组合符、继承不参与 |
| 13 | !important 和 ID 谁高 | 两个维度：!important 改来源，ID 是特异性；!important 类能压普通 ID |
| 14 | :is 和 :where 的权重 | `:is()` 取参数最高，`:where()` 恒 0；两者都是可原谅列表 |
| 15 | @layer 怎么排序 | 首次声明定序；normal 未分层 > 后层 > 先层，important 反转 |
| 16 | 自定义属性动画为什么跳变 | 未注册时是字符串，只能 50% 离散跳变；`@property` 注册后可插值 |
| 17 | flex:1 等于什么 | `1 1 0%`；basis 0，剩余空间按 grow 分 |
| 18 | flex-grow 分的是什么 | 剩余空间：base + 剩余 × grow/Σgrow；Σgrow < 1 会留白 |
| 19 | flex-shrink 的权重 | `shrink × inner base`，按加权比例收缩，min 触底后冻结 |
| 20 | flex:1 为什么还溢出 | `min-width: auto` 的 content-based 最小尺寸；改 `min-width: 0` |
| 21 | flex 和 grid 怎么选 | 一维/内容驱动 flex；二维/布局驱动 grid；组件 flex、页面 grid |
| 22 | fr 的本质 | 分剩余空间；裸 `1fr = minmax(auto,1fr)`，最小值通常是 min-content |
| 23 | auto-fill 和 auto-fit | auto-fill 留空轨道；auto-fit 折叠空轨道并分给现有项 |
| 24 | subgrid 解决什么 | 子网格共享父级轨道，实现跨卡片/跨区块对齐 |
| 25 | position 五值 | static/relative/absolute/fixed/sticky，占位、参照、z-index 各不相同 |
| 26 | absolute 的包含块 | 最近定位祖先的 padding 盒；没有则初始包含块 |
| 27 | fixed 被谁困住 | 祖先的 transform/filter/perspective/contain/container-type 等 |
| 28 | sticky 失效的原因 | 无阈值、祖先 overflow、父级无滑动空间、flex/grid stretch、被盖住 |
| 29 | z-index 为什么失效 | 没生效（非定位/非 flex/grid item）或被祖先层叠上下文关住 |
| 30 | 水平垂直居中 | grid `place-items: center` 最稳；定宽脱流 `inset: 0 + margin: auto` |
| 31 | 圣杯和双飞翼的区别 | 圣杯用容器 padding + relative 偏移；双飞翼用主栏内层 margin 占位 |
| 32 | dvh 解决什么 | 移动端地址栏导致 `100vh` 溢出；dvh 跟随动态视口 |
| 33 | 移动端 1px 怎么做 | `0.5px` + `min-resolution: 2dppx`；或伪元素 `scaleY(0.5)` |
| 34 | 容器查询和媒体查询 | 前者看容器、适合组件；后者看视口、适合页面骨架 |
| 35 | 重排和重绘的区别 | 几何/字体触发 Layout+Paint；颜色/阴影只 Paint；transform/opacity 可只合成 |
| 36 | will-change 怎么用 | 即将变化时加、结束撤销；常驻会占显存并建层叠上下文 |
| 37 | layout thrashing 怎么修 | 先批量读、再批量写，避免写后读强制同步布局 |
| 38 | content-visibility 是什么 | 跳过离屏子树的样式/布局/绘制；需 `contain-intrinsic-size` 占位 |
| 39 | display/visibility/opacity 隐藏的区别 | display 不生成盒子；visibility 保留布局不绘制、不可聚焦；opacity:0 仍占位、仍命中、可聚焦，并创建层叠上下文 |
| 40 | transition 和 animation 的区别 | transition 两状态插值需旧值；animation 显式关键帧、可循环 |
| 41 | display 过渡为什么不动 | display 是离散属性；需 `allow-discrete` + `@starting-style`，且整条链路非 Baseline |

---

## 16. 面试答题模板与反问

### 16.1 万能结构：背景 → 方案 → 权衡 → 结果

问"你做过什么 CSS 性能优化"：

> **背景**：商品列表页滚动掉帧，INP 一度到 300ms；Performance 面板显示滚动时 Style/Layout 反复出现，卡片 hover 的 `box-shadow` + `filter: blur()` 让每帧绘制面积变大。
> **方案**：① 动画只动 `transform/opacity`，hover 阴影改为预置层的透明度切换；② 滚动逻辑里把"读 `offsetTop` + 写 class"拆成先读后写，rAF 批处理；③ 首屏外卡片用 `content-visibility: auto` + `contain-intrinsic-size` 占位；④ 图片固定 `aspect-ratio` 防 CLS。
> **权衡**：没有上虚拟列表——列表约 200 项、DOM 规模可控；`content-visibility` 的查找/测量代价可接受，若产品要求 Ctrl+F 命中离屏内容再评估。`will-change` 只在 hover 前短时添加，不常驻。
> **结果**：滚动回到 60fps，长任务消失；沉淀了"动画只碰 transform/opacity + 读写分离"的团队规范。

同一结构也适用于架构题：背景说清规模与痛点，方案给分层与工具，权衡说"为什么没选另一个"，结果给可验证的数字或信号。

### 16.2 不会答时怎么办

不要编。可以说：

- "这块我没有生产实践过，我的理解是……（讲机制），如果落地我会先写最小 demo 验证，再对照 Performance 面板看收益。"
- 把问题拉回相邻领域："这个和 BFC 的包含浮动同源，本质都是格式化上下文与包含块……"
- 明确区分"规范行为"与"浏览器实现"："规范上应该这样，但 Safari 的实现有差异，我会用 `@supports` 兜底。"

面试官更怕"张口就来"，不怕"知道边界"。

### 16.3 可以反问的问题

- 团队的浏览器基线是什么（Baseline 2024/2025）？还要支持 Safari 16 吗？
- CSS 方案走的是 BEM、CSS Modules、Tailwind 还是 CSS-in-JS？设计令牌谁维护？
- 有性能预算吗（LCP/INP/CLS、首屏 CSS gzip 体积）？CI 里有 stylelint 与视觉回归吗？
- 移动端是响应式还是独立 H5？容器查询、`dvh` 这些新特性在项目里用起来了吗？

这些问题能让面试官感觉你维护过真实的 CSS 工程，而不是只写过 demo。

---

## 17. 参考资料

- MDN CSS 参考：<https://developer.mozilla.org/en-US/docs/Web/CSS>（属性行为与兼容性以此为准）
- MDN Baseline：<https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility>（"新可用/广泛可用"的官方口径）
- web.dev：<https://web.dev/learn/css/>（CSS 学习路径）、<https://web.dev/articles/critical-rendering-path>（关键渲染路径）、<https://web.dev/articles/content-visibility>、<https://web.dev/articles/css-container-queries>、<https://web.dev/articles/scroll-driven-animations>
- caniuse：<https://caniuse.com/>（覆盖率数据，按项目用户群加权看）
- W3C / WHATWG 规范：
  - CSS 2.1：<https://www.w3.org/TR/CSS21/>（§8 盒模型、§9.3 定位、§9.4.1 BFC、§9.9 层叠、附录 E 绘制顺序、§10 视觉格式化）
  - CSS Cascade 5/6：<https://drafts.csswg.org/css-cascade-5/>、<https://drafts.csswg.org/css-cascade-6/>（全序、`@layer`、Scope Proximity）
  - CSS Display 3：<https://drafts.csswg.org/css-display-3/>（`flow-root`、格式化上下文）
  - CSS Position 3/4：<https://drafts.csswg.org/css-position-3/>、<https://drafts.csswg.org/css-position-4/>（sticky、top layer）
  - CSS Flexbox 1：<https://www.w3.org/TR/css-flexbox-1/>（§9 弹性长度解析）
  - CSS Grid 1/2/3：<https://www.w3.org/TR/css-grid-1/>、<https://www.w3.org/TR/css-grid-2/>、<https://drafts.csswg.org/css-grid-3/>（轨道算法、subgrid、grid lanes）
  - CSS Values and Units 4：<https://drafts.csswg.org/css-values-4/>（单位、`calc()`、border snapping）
  - Media Queries 4/5：<https://drafts.csswg.org/mediaqueries-4/>、<https://drafts.csswg.org/mediaqueries-5/>
  - CSS Containment 2/3：<https://drafts.csswg.org/css-contain-3/>（`contain`、容器查询）
  - CSS Color 4/5：<https://drafts.csswg.org/css-color-4/>、<https://drafts.csswg.org/css-color-5/>（oklch、color-mix、相对颜色）
  - CSS Fonts 4：<https://drafts.csswg.org/css-fonts-4/>（`font-display`、可变字体）
  - CSS Transitions / Animations：<https://drafts.csswg.org/css-transitions-1/>、<https://drafts.csswg.org/css-animations-1/>
  - CSS Scroll-driven Animations：<https://drafts.csswg.org/scroll-animations-1/>
  - CSS View Transitions 1/2：<https://drafts.csswg.org/css-view-transitions-1/>
  - Selectors 4：<https://drafts.csswg.org/selectors-4/>；CSS Nesting：<https://drafts.csswg.org/css-nesting-1/>；CSS Scoping：<https://drafts.csswg.org/css-scoping/>
  - CSS Anchor Positioning：<https://drafts.csswg.org/css-anchor-position-1/>
- 各专题的规范锚点汇总：

| 专题 | 主要规范 / 文档锚点 |
| --- | --- |
| [盒模型、BFC 与文档流](box-model-bfc-and-flow.md) | CSS2.1 §8/§9.4.1/§9.5；CSS Display 3；CSS Overflow 3 |
| [定位、包含块与层叠上下文](positioning-containing-block-and-stacking.md) | CSS2.1 §9.3/§9.9/附录 E；Position 3/4；Contain 2 |
| [层叠、优先级、继承与 CSS 变量](cascade-specificity-and-custom-properties.md) | Cascade 5/6；Custom Properties 1；Properties and Values API 1 |
| [Flexbox 布局详解](flexbox-layout.md) | Flexbox 1 §9（Flex Layout Algorithm） |
| [Grid 布局与 Subgrid](grid-layout-and-subgrid.md) | Grid 1 §8.5/§11；Grid 2 subgrid；Grid 3 grid lanes |
| [响应式、单位体系与移动端适配](responsive-units-and-adaptation.md) | Values 4；Media Queries 4/5；Containment 3；Logical Properties 1 |
| [渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md) | Containment 2/3；Will Change；CSSOM View；HTML render-blocking |
| [过渡、动画与滚动驱动动画](transitions-animations-and-scroll.md) | Transitions 1/2；Animations 1/2；Scroll-driven Animations 1；View Transitions 1/2 |
| [现代选择器、Nesting 与 @scope](modern-selectors-and-nesting.md) | Selectors 4；CSS Nesting 1；CSS Scoping 1 |
| [经典布局与居中方案全解](classic-layouts-and-centering.md) | CSS2.1 §10.3.7/§10.6.4；Box Sizing 4；Overflow 4 |
| [颜色、字体与视觉效果](colors-typography-and-visuals.md) | Color 4/5；Fonts 4；Text 4；Images 4；Filters 1；Masking 1 |
| [CSS 架构、方法论与工程化](css-architecture-and-scaling.md) | Cascade 5（layers）；各工具官方文档与 Baseline |

---

## 附：一页速记

**模型**
1. 三根支柱：层叠（谁赢）、继承（默认值从哪来）、盒模型/格式化上下文（多大、和谁排）。
2. 四层盒 content→padding→border→margin；`width` 默认指 content 盒；border-box 内容 = width − padding − border。
3. padding/margin 百分比四向相对包含块宽度；`height: 100%` 在父高 auto 时失效。

**布局**
4. BFC：内部垂直排列、margin 合并、浮动被包含、避开外部浮动；触发靠 float/absolute/overflow/flow-root/flex item 等。
5. margin 合并三种：兄弟、父子、空元素；全正取 max，有正有负取"最大正 + 最负负"。
6. 清除浮动：`clear` 只对同一 BFC 内、前面的浮动生效；clearfix 从 `overflow: hidden` → `::after { display: table; clear: both }` 演进到 `display: flow-root`。
7. `flex: 1` = `1 1 0%`；grow 分剩余、shrink 按 `shrink × basis` 加权；`min-width: 0` 解撑破。
8. `1fr = minmax(auto, 1fr)`，防溢出用 `minmax(0, 1fr)`；auto-fill 留空、auto-fit 折叠。
9. Grid 管二维/页面，Flex 管一维/组件；subgrid 共享父轨道，dense 会打乱阅读顺序。
10. 定位五值：static 忽略、relative 占位、absolute 脱流、fixed 相对视口、sticky 分段粘。
11. `fixed` 被 transform/filter/contain 等祖先困住；`sticky` 失效先查祖先 overflow 与父级高度。
12. `z-index` 失效两类：没生效（非定位/非 flex item）与被祖先层叠上下文关住；top layer 永远在上。
13. 居中：`grid + place-items: center` 最稳；定宽脱流用 `inset: 0 + margin: auto`；未知尺寸用 `50% + translate`。

**层叠**
14. 层叠六道闸门：来源与重要性 → 上下文 → 内联 → 层 → 特异性 → 顺序。
15. 优先级 `(A,B,C)` 逐位比较；`:is/:not/:has` 取最高，`:where` 恒 0。
16. `@layer` normal 未分层最高、后层高于先层；`!important` 完全反转。
17. 继承发生在计算值；`em` 在 font-size 上相对父级；`var()` 回退值只兜变量缺失。
18. 未注册变量动画 50% 跳变；`@property` 注册后可插值。

**性能**
19. 几何/字体 → Layout + Paint；颜色/阴影 → Paint；transform/opacity 成层后只 Composite。
20. 写后读强制同步布局；先批量读再批量写。
21. `will-change` 即将变化时加、结束撤销；`contain` 缩小失效范围，`content-visibility` 跳过离屏渲染。
22. 合成层成本 = 宽 × 高 × DPR² × 4 字节；层不是越多越好。

**现代特性**
23. `@layer` 2022-03、容器查询 2023-02、subgrid 2023-09、`:has`/Nesting 2023-12、`@property` 2024、View Transitions 2025、`@scope`/滚动驱动 2026。
24. `:has()` 不能嵌套、伪元素不能做参数；Nesting 的 `&` 按 `:is(父列表)` 算特异性。
25. `dvh` 跟随移动端可视高度，别做动画；`1px` 用 0.5px + 2dppx 或伪元素缩放。
26. `oklch` 管感知、sRGB 管兼容；`font-display` 的 swap/optional 是中文站点的常见选择。
27. 瀑布流标准化为 `display: grid-lanes`（Grid L3，配套 `flow-tolerance`）：Safari 26.4 最终语法，Chrome/Edge 140 flag 为替代提案，Firefox 仅 Nightly 旧语法，未进 Baseline，用 `@supports` 检测。

**一句话**
> CSS 的所有面试题，最终都指向同一个判断：**你知不知道自己正在用"全局层叠 + 格式化上下文 + 按需布局"这套模型换取声明式的简单，并且清楚它在命名冲突、层叠失控、布局成本与兼容性上把代价留给了谁。**
