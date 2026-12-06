# CSS 高频面试题速记（80% 面试场景）

> 一句话定位：这是给前端为主的社招面试准备的 CSS 速记，只覆盖约 80% 面试场景的高频题，面试前 15 分钟速览用；完整深挖版见 [summary.md](summary.md)。

预计阅读时间：大约 15 分钟

## 高频考点速查表

| 考点 | 一句话答案（可直接背） | 常见追问方向 |
| --- | --- | --- |
| Q1 · 盒模型与 box-sizing | 四层盒由内到外；border-box 的 width 含 padding 和 border | 四层盒、百分比基准、全局迁移 |
| Q2 · margin 合并 | 只在块轴、同一 BFC 的块级盒间合并，取合并值而非相加 | 三种形态、负数规则、消除方式 |
| Q3 · BFC | 独立块级布局区域：含浮动、隔 margin、避浮动，不隔离层叠 | 触发条件、三类作用、overflow 代价 |
| Q4 · 层叠顺序与 !important | 按来源、上下文、内联、层、特异性、顺序逐级比较 | 六道闸门、!important 反转、继承 |
| Q5 · 选择器权重 | (ID, 类/属性/伪类, 类型/伪元素)，逐位比、不进位 | :is/:where、内联、不进位 |
| Q6 · 继承与关键字 | 无声明才继承；字体文本颜色常继承，盒模型属性不继承 | inherit/unset、em 复合、var 回退 |
| Q7 · position 与包含块 | 五值分脱流/参照/z-index；absolute 相对定位祖先 padding 盒 | 包含块、sticky 三前提、fixed 被困 |
| Q8 · z-index 与层叠上下文 | 只在定位元素或 flex/grid item 生效，且受祖先层叠上下文限制 | 失效两类、创建条件、top layer |
| Q9 · Flex 布局 | flex:1=1 1 0%；grow 分剩余，min-width:auto 会撑破 | 简写、grow/shrink、最小尺寸 |
| Q10 · Grid 布局 | fr 分剩余；裸 1fr 最小 auto，防溢出用 minmax(0,1fr) | 轨道最小值、auto-fit、dense |
| Q11 · 居中方案 | 通用 grid place-items:center；未知尺寸 50%+translate | 定宽脱流、内容过高、弹窗 |
| Q12 · 响应式与单位 | 按参照系选单位；断点由内容定，移动端用 clamp+自适应网格 | px/rem/vw、dvh、媒体查询 |
| Q13 · 伪类与伪元素 | 伪类选状态，伪元素造片段；::before/::after 需 content | 状态伪类、焦点环、content |
| Q14 · CSS 变量 | 运行时可继承；var() 计算值替换，未注册不能平滑动画 | 继承范围、@property、主题 |
| Q15 · 重排重绘与 transform | 几何/字体触发重排重绘；颜色重绘；transform/opacity 可只合成 | 合成层、will-change、读写分离 |
| Q16 · 三种隐藏方式 | display 不生成盒；visibility 留位不画；opacity:0 留位且可点 | 占位、命中、过渡 |

## 高频问答

### 一、盒模型与文档流（Q1~Q3）

#### Q1. 标准盒模型和 IE 盒模型有什么区别？box-sizing 该怎么选？

**一句话结论**：元素盒从内到外是 content、padding、border、margin；默认 `width` 只描述 content 盒，`border-box` 则让 `width` 包含 padding 和 border。老项目迁移时最容易踩的也是这层尺寸差。

**展开要点**：
- content-box 总宽 = width + 左右 padding + 左右 border，margin 永远不算进去。
- border-box 的内容宽 = width − padding − border，内容最小只能到 0。
- padding 与 margin 的百分比，四个方向都相对包含块宽度，不是相对高度。
- `height: 100%` 需要父级高度确定；父高为 auto 时，百分比会退成 auto。
- 全局 border-box 很常见，但老组件、表单控件和替换元素要按组件回归。

**常见追问**：
- 追问：`width: 100%` 再加 padding 为什么溢出？→ 应对：content-box 下 100% 只算内容盒，改 border-box 或用 calc 扣减。
- 追问：margin 的百分比相对谁？→ 应对：相对包含块宽度，上下 margin 也一样。

#### Q2. margin 合并（margin 塌陷）是什么？怎么消除？

**一句话结论**：margin 合并是相邻 margin 边界合成一个值，只发生在同一 BFC、块轴、in-flow 块级盒之间，结果是合并值而不是相加。排查时先确认双方是否在同一 BFC，别急着加 padding。

**展开要点**：
- 三种形态：相邻兄弟、父子、空元素自合并。
- 全正取最大；有正有负取最大正加最负负；全负取最负。
- 父子合并要求父级没有上边框、上内边距和行内内容，子级上 margin 会跑到父级外。
- float、absolute/fixed、inline-block、flex/grid item、BFC 根都不参与合并。
- 消除父子合并首选 `display: flow-root`，不要为了省事用 overflow:hidden。

**常见追问**：
- 追问：为什么 flex 子项的 margin 不合并？→ 应对：flex item 建独立格式化上下文，不是常规流块级盒。
- 追问：父元素为什么被子元素的 margin 顶开？→ 应对：这是父子合并，给父级加 padding/border 或 flow-root。
- 追问：负 margin 怎么算？→ 应对：最大正数加最负负数；全负时取绝对值最大的那个。

#### Q3. 什么是 BFC？它解决了什么问题？

**一句话结论**：BFC 是独立的块级布局区域：内部块级盒垂直排列、margin 合并、浮动被包含，边框盒不与外部浮动重叠；它只隔离布局，不隔离层叠。把它当样式沙箱，是比不会触发更常见的误区。

**展开要点**：
- 三类作用：包含浮动让父高不塌、阻止父子 margin 合并、两栏时不被浮动覆盖。
- 触发条件：float 非 none、absolute/fixed、inline-block、overflow 非 visible（clip 除外）、flow-root、flex/grid item、contain。
- 现代两栏与等高优先 flex/grid，BFC 主要留给块布局、包含浮动和遗留代码。
- `overflow: hidden` 虽然能建 BFC，但会裁剪内容、变成滚动容器，还可能破坏 sticky。
- BFC 不隔离继承、选择器、CSS 变量与层叠，也不会把 absolute 后代关进来。

**常见追问**：
- 追问：flow-root 和 overflow:hidden 怎么选？→ 应对：只想包含浮动用 flow-root；明确需要裁剪才用 overflow。
- 追问：BFC 能创建层叠上下文吗？→ 应对：不能，除非元素同时满足 position、contain 等其他条件。
- 追问：`overflow: clip` 建 BFC 吗？→ 应对：不建；它只裁剪，也不是滚动容器。

### 二、层叠、选择器与继承（Q4~Q6）

#### Q4. CSS 的层叠顺序怎么排？!important 为什么能压过 ID？

**一句话结论**：CSS 按来源与重要性、封装上下文、内联样式、层、特异性、出现顺序逐级比较；前一道分出胜负，后面就不再参与。

**展开要点**：
- 从低到高：UA normal、user normal、author normal、animation、author !important、user !important、UA !important、transition。
- `!important` 改变的是来源排序，和 ID 不在同一维度；作者级 !important 能压过普通 ID。
- 继承不参与层叠，它只在没有任何声明时兜底；HTML 的 width 等呈现属性是独立来源。
- `@layer` 只改层的顺序：normal 时未分层最高、后声明的层高于先声明的层，important 时反转。
- 动画声明压过普通作者样式但输给 !important；正在运行的 transition 最高，keyframes 里的 !important 无效。

**常见追问**：
- 追问：!important 和 ID 谁大？→ 应对：不能直接比，前者改来源，后者是特异性。
- 追问：`@layer` 会提高权重吗？→ 应对：不会，它只改层顺序，层内仍然比特异性。
- 追问：继承算不算一条 0 特异性声明？→ 应对：不算，没有声明时才会继承。

#### Q5. CSS 选择器权重怎么算？:is、:where、:not 有什么特殊？

**一句话结论**：优先级是 `(ID 数, 类/属性/伪类数, 类型/伪元素数)`，逐位比较、不进位；通配符、组合符和继承都不参与。权重算错时，先看 `:is` 与 `:where` 有没有改写结果。

**展开要点**：
- `#nav .item a:hover` 是 (1,2,1)；`div::before` 是 (0,0,2)；`*` 是 (0,0,0)。
- `:is()`、`:not()`、`:has()` 取参数中的最高特异性，是替换而不是相加。
- `:where()` 恒为 0；`:nth-child(An+B of S)` 等于伪类加 S 的最高值。
- 内联样式不在三元组里，它在更前面的闸门就赢了，和选择器权重无关。
- 11 个类不会进位成 1 个 ID；工程上可用 `:where()` 给默认样式零特异性，方便使用方覆盖。

**常见追问**：
- 追问：`:not(:is(.a, #b))` 权重多少？→ 应对：`:not()` 取参数最高，参数里最高是 ID，所以是 (1,0,0)。
- 追问：伪类和伪元素都算同一类吗？→ 应对：不算，伪类算 B，伪元素算 C。
- 追问：`!important` 比 ID 选择器高吗？→ 应对：它先改来源层，普通作者 !important 可压普通 ID。

#### Q6. CSS 继承是什么？inherit、initial、unset 怎么选？

**一句话结论**：继承发生在计算值阶段：没有声明时取父元素计算值；字体、文本、颜色、visibility、cursor 常继承，盒模型属性不继承。

**展开要点**：
- `inherit` 取父元素计算值；`initial` 取属性初始值，不是浏览器默认样式。
- `unset` 对可继承属性按 inherit，否则按 initial；`revert` 回上一来源，`revert-layer` 回上一层。
- `em` 在 font-size 上相对父级计算值，在其他属性上相对自身字号，所以嵌套会复合。
- 自定义属性默认可继承，作用域就是整棵 DOM 子树。
- `var()` 在计算值阶段替换；回退值只兜变量缺失，不兜替换后对目标属性无效。

**常见追问**：
- 追问：`font-size: 1.2em` 为什么会逐层放大？→ 应对：每一层 em 都相对父级计算后的字号。
- 追问：initial 和浏览器默认值有什么区别？→ 应对：initial 是属性初始值，UA 默认样式是另一来源。
- 追问：为什么改 :root 变量会让很多元素重算样式？→ 应对：变量默认可继承，所有使用者都依赖它。

### 三、定位与层叠上下文（Q7~Q8）

#### Q7. position 有哪几个值？absolute 的包含块是谁？

**一句话结论**：position 五值回答三件事：是否脱流、相对谁偏移、能不能用 z-index；absolute 的包含块是最近定位祖先的 padding 盒。

**展开要点**：
- static 默认；relative 保留占位、相对自身偏移；absolute 脱流；fixed 脱流。
- sticky 不脱流，生效要三前提：该轴有非 auto 的 inset、有滚动容器、父级有滑动空间。
- static/relative/sticky 的包含块是最近块容器的内容盒；absolute 是定位祖先 padding 盒；fixed 是视口。
- absolute 没有定位祖先时相对初始包含块，不是 body；百分比也按 padding 盒计算。
- fixed 遇到 transform、filter、perspective、contain 等祖先会被困住，不再是相对视口。

**常见追问**：
- 追问：父级 400px 加左右 20px padding，absolute 的 100% 是多少？→ 应对：440px，包含块是 padding 盒。
- 追问：sticky 为什么不动？→ 应对：先查 inset 阈值，再查祖先 overflow 和父级高度。
- 追问：relative 和 translate 怎么选？→ 应对：需要当定位锚点用 relative，只做视觉偏移用 translate。

#### Q8. z-index 为什么会失效？层叠上下文怎么理解？

**一句话结论**：z-index 只在定位元素或 flex/grid item 上生效，而且只在同一个层叠上下文内部比较；失效无非“没生效”或“被祖先关住”。

**展开要点**：
- 层叠上下文是绘制原子单元，父级像主版本号，子元素的 z-index 只在内部排序。
- 常见创建条件：position 加 z-index、fixed/sticky、transform、opacity 小于 1、filter、isolation:isolate、contain。
- `z-index: -1` 在父级建上下文时位于父背景之上、内容之下；父级没建时可能沉到页面背景后。
- dialog.showModal()、popover 等进入的 top layer 永远压过普通层叠，z-index 再大也没用。
- 弹层优先 Portal 或 top layer；分层用 0/10/100/200/300 这类变量，不要随手写 9999。

**常见追问**：
- 追问：`z-index: 9999` 还被遮挡怎么办？→ 应对：沿 DOM 找第一个层叠上下文祖先，Portal 出去或提升祖先层级。
- 追问：sticky 算定位元素吗？→ 应对：算，而且 sticky 总是创建层叠上下文。
- 追问：opacity 0.9 会创建层叠上下文吗？→ 应对：会，小于 1 就创建。

### 四、现代布局（Q9~Q11）

#### Q9. flex: 1 到底等于什么？为什么还会溢出？

**一句话结论**：`flex: 1` 展开为 `1 1 0%`，按 grow 分配剩余空间；flex 子项还保留 `min-width: auto`，所以经常“等分却溢出”。等分布局既要有 0 的 basis，也要给内容留出收缩空间。

**展开要点**：
- 简写：initial 是 0 1 auto，auto 是 1 1 auto，none 是 0 0 auto，flex:0 是 0 1 0% 而不是 none。
- grow 分剩余：最终 = base + 剩余 × grow/Σgrow；Σgrow 小于 1 时会留白给 justify-content。
- shrink 的权重是 shrink × inner base，按加权比例收缩，触底后冻结并把溢出转嫁给其他项。
- min-width:auto 是 content-based minimum size，长单词、nowrap、表格和输入框都可能撑破。
- 修法是 `min-width: 0`；做省略号还要 overflow:hidden、text-overflow 和 white-space 三件套。

**常见追问**：
- 追问：flex:1 和 flex:1 1 auto 什么时候看起来一样？→ 应对：内容等宽时；内容不等宽且容器有富余时差别最明显。
- 追问：flex 能做最后一行左对齐吗？→ 应对：不行，grow 会分掉剩余空间；用固定 basis 或 grid。
- 追问：flex 子项为什么 margin 不合并？→ 应对：它不是常规流里的块级盒，adjoining 条件不成立。

#### Q10. Grid 的 fr 是平均分吗？auto-fit 和 auto-fill 有什么区别？

**一句话结论**：fr 分的是剩余空间，裸 1fr 等价于 `minmax(auto, 1fr)`，而 auto 的最小值通常是 min-content，所以长内容会撑破轨道。这不是浏览器算错，而是轨道最小尺寸在起作用。

**展开要点**：
- 防溢出要两层：轨道用 `minmax(0, 1fr)`，项目再加 `min-width: 0`。
- auto-fill 保留空轨道；auto-fit 折叠空轨道，把空间分给现有项目。
- 卡片墙常用 `repeat(auto-fill, minmax(min(100%, 18rem), 1fr))`。
- dense 会回头填洞，但视觉顺序偏离 DOM，会影响 Tab 与读屏顺序。
- 一维、内容驱动用 flex；二维、布局驱动用 grid；页面骨架多用 grid，组件内部多用 flex。

**常见追问**：
- 追问：`repeat(3, 1fr)` 为什么被一个长单词撑破？→ 应对：轨道最小值是 auto，落到 min-content 就是整词宽度。
- 追问：auto-fit 和 auto-fill 怎么选？→ 应对：项目少又想撑满用 auto-fit，想保持列宽留空用 auto-fill。
- 追问：grid item 也要 min-width:0 吗？→ 应对：要，只改轨道项目仍可能用最小内容尺寸撑开。

#### Q11. 水平垂直居中怎么做？哪种最稳？

**一句话结论**：居中先判断被居中者是否脱流、尺寸是否已知；最稳的通用解是 grid 加 `place-items: center`。先判断脱流与尺寸，比背十种写法更有用。

**展开要点**：
- 行内内容水平居中用 text-align:center；定宽块水平用 margin-inline:auto。
- 单行文本垂直用 line-height 等于容器高；任意内容垂直用 flex/grid 的 align-items:center。
- 脱流且定宽高：inset:0 加 margin:auto；未知尺寸：left/top 50% 加 translate。
- translate 的百分比相对元素自身尺寸，运行时才知道，所以不要求预先声明宽高。
- place-items:center 在内容高于容器时会裁顶，弹窗应允许滚动或优先用 dialog。

**常见追问**：
- 追问：为什么 `translate(-50%, -50%)` 不要求宽高？→ 应对：百分比按自身尺寸算，布局时才能确定。
- 追问：定宽脱流怎么居中？→ 应对：四个 inset 都为 0，再用 margin:auto 平分剩余空间，宽高必须确定。
- 追问：垂直居中用 vertical-align:middle 行不行？→ 应对：只适用于行内上下文，而且只是近似。

### 五、响应式与常用特性（Q12~Q14）

#### Q12. 响应式怎么选单位？移动端还要用 rem 整体缩放吗？

**一句话结论**：响应式不是一套 rem 包打天下，而是内容驱动：结构断点、流式字号、自适应网格；单位按参照系来选。一套断点走天下，通常只是把问题推迟到某个屏幕宽度。

**展开要点**：
- px 适合边框和固定尺寸；em 相对字号；rem 相对根字号；vw/vh 相对视口。
- vw 包含滚动条宽度，100vw 容易横向溢出；vh 在移动端等于 lvh，地址栏出现时会溢出。
- svh 是最小且稳定的视口高，lvh 是最大且稳定的，dvh 随地址栏动态变化；dvh 变化会重排，别拿来做动画。
- 媒体查询看视口，适合页面骨架；断点应由内容被挤坏的那个宽度决定，不是按设备型号。
- 现代移动端：字号用 clamp 限上下限，卡片墙用 auto-fit/minmax，配少量结构断点；不要把 JS 缩放 rem 当主方案。

**常见追问**：
- 追问：移动端还需要 rem 适配吗？→ 应对：不再作为主方案，改用 clamp、自适应网格和少量断点，字号上下限用 rem。
- 追问：iOS 上 100vh 为什么溢出？→ 应对：vh 取的是大视口高度，地址栏显示时实际可视高度更小。
- 追问：断点该按设备还是内容定？→ 应对：按内容定，布局开始挤坏的那个宽度就是断点。

#### Q13. 伪类和伪元素有什么区别？focus-visible 用来做什么？

**一句话结论**：伪类选择处于某种状态或位置的元素，伪元素生成 DOM 之外的片段；::before/::after 必须配 content 才会出现。

**展开要点**：
- 常见伪类：:hover、:focus-visible、:nth-child、:not、:is、:has。
- 常见伪元素：::before、::after 用来做装饰或清除浮动，::backdrop 画 top layer 的背景。
- ::before/::after 适合做图标、分隔线和视觉装饰，但关键内容不要只放在这里。
- :focus-visible 是 UA 启发式：键盘 Tab 聚焦通常匹配，鼠标点击通常不匹配。
- 不要裸写 outline:none；自定义焦点环要保证可见性、对比度和 outline-offset。

**常见追问**：
- 追问：:focus 和 :focus-visible 怎么选？→ 应对：任何聚焦都要反馈用 :focus，只想给键盘用户加环用后者。
- 追问：伪元素能作为 :has 的参数吗？→ 应对：不能，伪元素既不能做参数，也不能当锚点。
- 追问：::before 不写 content 会显示吗？→ 应对：不会，content 是它生成的必要前提。

#### Q14. CSS 变量有什么用？为什么自定义属性动画会跳变？

**一句话结论**：自定义属性是运行时可继承的属性，作用域是 DOM 子树；主题切换靠改变量，不靠改一堆选择器。

**展开要点**：
- `var()` 在计算值阶段替换；回退值只处理变量缺失，不处理替换后对目标属性无效的情况。
- 未注册的自定义属性在动画里只能 50% 跳变；用 @property 注册类型后才可以插值。
- 改 :root 上的变量会让所有使用者重算样式；@property 声明 inherits:false 可收窄影响面。
- 设计令牌分 primitive、semantic、component 三层，组件只消费 semantic，主题只重映射 semantic。
- 运行时主题必须用 CSS 变量；Sass/Less 的变量是编译期常量，不能直接拿来做运行时换肤。

**常见追问**：
- 追问：为什么变量动画会跳？→ 应对：未注册时按字符串处理，无法连续插值。
- 追问：var() 能用在媒体查询里吗？→ 应对：不能，变量不能用于选择器、属性名和媒体查询。
- 追问：暗色模式能直接 filter:invert 吗？→ 应对：不能，品牌色、图片、阴影都会失真，要做令牌重映射。

### 六、渲染性能与隐藏（Q15~Q16）

#### Q15. 重排和重绘有什么区别？transform 为什么更流畅？

**一句话结论**：几何或字体变化触发布局加绘制，颜色、阴影、圆角只触发绘制，transform/opacity 在独立层上可以只走合成。

**展开要点**：
- 布局成本随文档里的布局对象数增长；绘制成本约等于面积 × 复杂度 × 失效范围。
- “只重绘”也可能很贵，大面积模糊、阴影、圆角都是常见成本。
- transform 与 opacity 动画尽量跑在合成线程；will-change 在即将变化时加、结束后撤销。
- 常驻 will-change 会提前创建层叠上下文和包含块，还会长期占用显存。
- 写后读会强制同步布局；循环里先批量读、再批量写，避免 layout thrashing。

**常见追问**：
- 追问：为什么 transform 动画更流畅？→ 应对：成层后只走合成，不回主线程重排重绘。
- 追问：will-change 能全站常驻吗？→ 应对：不能，显存和层叠语义代价大，动画结束要撤销。
- 追问：layout thrashing 怎么在 Performance 面板确认？→ 应对：看紧挨 Style/Layout 的块和 Forced reflow 警告。

#### Q16. display:none、visibility:hidden、opacity:0 有什么区别？

**一句话结论**：三者不是同义词：display:none 不生成盒子，visibility:hidden 保留布局但不绘制，opacity:0 保留布局与命中测试。

**展开要点**：
- display:none 不占位、不绘制、不可聚焦、不在无障碍树，也不创建层叠上下文。
- visibility:hidden 保留占位、不可命中、不可聚焦，通常也不在无障碍树。
- opacity:0 仍占位、仍参与命中测试、可聚焦、仍在无障碍树，并且会创建层叠上下文。
- 做淡出后隐藏用 opacity 过渡，同时加 pointer-events:none，防止透明层拦截点击。
- 彻底移除用 display:none；display 过渡要 allow-discrete 加 @starting-style，兼容仍不齐。

**常见追问**：
- 追问：透明按钮还能点击吗？→ 应对：能，opacity:0 仍参与命中；不需要交互就加 pointer-events:none。
- 追问：display 能直接 transition 吗？→ 应对：离散属性默认在 50% 跳变，需要 allow-discrete 和 @starting-style。
- 追问：做无障碍隐藏用哪个？→ 应对：不能只靠 opacity 或 visibility，要同时处理焦点与无障碍树。

## 经典对比与选型

选型题先给判断再补理由；下面三张表覆盖布局、单位和定位，最后一列可以直接背结论。

### Flex 与 Grid 怎么选

| 维度 | A：Flex | B：Grid | 怎么选 |
| --- | --- | --- | --- |
| 布局维度 | 一维，主轴加交叉轴 | 二维，行列同时控制 | 单行排列用 Flex，整页骨架用 Grid |
| 尺寸来源 | 内容驱动，先有项目再分剩余 | 布局驱动，先定轨道再放项目 | 内容不固定用 Flex，规则栅格用 Grid |
| 对齐能力 | 主轴 justify-content、交叉轴 align-items | 两轴都可 place-* | 简单对齐 Flex 够用，整页对位用 Grid |
| 典型场景 | 导航、工具栏、卡片内部 | 仪表盘、页面三栏、卡片墙 | 组件内部 Flex，页面级二维关系 Grid |
| 主要代价 | 最后一行左对齐不好做 | 轨道最小值要防撑破 | 约束一多，Grid 往往比硬套 Flex 更省心 |

**选型结论**：一维、内容驱动选 Flex；二维、布局驱动选 Grid。组件内部优先 Flex，页面骨架优先 Grid；能明确表达行列关系时，不要用 Flex 硬凑。

### px、rem、vw 怎么选

| 维度 | A：px | B：rem | 怎么选 |
| --- | --- | --- | --- |
| 参照系 | 96 DPI 参考像素 | 根元素字号 | 边框用 px，字号与间距用 rem |
| 用户缩放 | 不随用户字号变化 | 跟随根字号，尊重设置 | 需要无障碍缩放时优先 rem |
| 嵌套行为 | 稳定，不复合 | 只受根字号影响 | 组件内相对间距可用 em，整体尺度用 rem |
| 移动端适配 | 固定尺寸方便 | 适合字号上下限 | 布局用百分比或 fr，vw 只做流体尺度 |

**选型结论**：边框和发丝线用 px；字号、间距和断点用 rem；布局尺寸用百分比、fr 或 clamp，vw 只用于真正的视口流体场景。现代移动端不要用 JS 动态改根字号来做整体缩放。

### fixed 与 sticky 怎么选

| 维度 | A：fixed | B：sticky | 怎么选 |
| --- | --- | --- | --- |
| 文档流 | 脱流，不保留原占位 | 不脱流，保留原占位 | 需要保留位置用 sticky，常驻浮层用 fixed |
| 参照物 | 视口，祖先有 transform 等时改参照 | 滚动容器加 inset 阈值 | 全屏固定用 fixed，吸顶吸底用 sticky |
| 生效条件 | 定位后可用 z-index | 阈值、滚动容器、父级滑动空间 | 先确认 sticky 三前提，缺一就换方案 |
| 祖先限制 | 被 transform/filter/contain 困住 | 被祖先 overflow 改掉滚动容器 | 失效先查祖先，不要先怪浏览器 |
| 常见坑 | 遮住内容，需要另留占位 | 父级太矮、被 flex/grid stretch 拉高 | fixed 留占位，sticky 检查父级高度 |
| 使用建议 | 全屏遮罩、固定工具栏 | 文章目录、吸顶导航 | 需要保留文档流时 sticky 优先，全程固定才 fixed |

**选型结论**：需要保留文档流时优先 sticky，确实要始终固定在视口才用 fixed；两者都受祖先影响，排查先看包含块和 overflow。

## 场景题速答

### 场景一：两栏或三栏，中间自适应

- 两栏：侧栏 `flex: 0 0 200px`，主区 `flex: 1 1 0` 并加 `min-width: 0`。
- 三栏：左右固定，中间 `flex: 1 1 0`；或用 grid `200px minmax(0, 1fr) 150px`。
- 要求主内容 DOM 在前：用 grid 模板按视觉排，Tab 顺序仍要单独验证。
- 老代码保留圣杯或双飞翼时，先确认负 margin 与主栏占位是否仍然成立。
- 等高列让 flex 默认的 stretch 生效，不要再用 padding 假等高。

### 场景二：弹窗水平垂直居中

- 通用解：外层 grid 加 `place-items: center`；内容高于视口时允许滚动。
- 未知尺寸且必须脱流：`left/top: 50%` 加 `translate(-50%, -50%)`。
- 定宽定高：四个 inset 设为 0，再用 `margin: auto`。
- 生产弹窗优先 `dialog` 加 `showModal()` 进 top layer，少打 z-index 战争。
- 内容可能超出时给弹窗设 max-height 和 overflow:auto，避免居中裁顶。

### 场景三：移动端适配与 100vh 溢出

- 先查视口单位：100vh 是大视口，移动端首屏改 100svh 或 100dvh。
- 全屏遮罩用 dvh，稳定背景用 lvh；dvh 变化会重排，不要拿来做动画。
- 字号用 clamp 限制上下限，卡片墙用 auto-fit 加 minmax，断点按内容定。
- 1px 边框用 0.5px 加 2dppx，或伪元素 scaleY(0.5)；不要无条件全局写 0.5px。
- 媒体查询里的 em 按初始字号计算，断点别写死设备像素。

### 场景四：弹层被遮挡或 z-index 失效

- 先确认元素是否是定位元素或 flex/grid item，z-index 有没有真正生效。
- 再沿 DOM 向上找第一个层叠上下文祖先：transform、opacity 小于 1、filter、isolation、contain。
- 能 Portal 到 body 就 Portal；dialog/popover 优先进 top layer，不要继续加 9999。
- sticky 被盖住也按层叠排查，不要改 top；分层用固定变量而不是随机大数。
- 修完要回归弹层与吸顶两类场景，光把遮挡盖住不算解决。

## 易错点

- **“BFC 是独立渲染区域，能隔离层叠”** → 正确口径：BFC 只隔离块级布局，不隔离继承、选择器和层叠，也不关住 absolute/fixed 后代。
- **“z-index 越大越在上”** → 正确口径：z-index 只在同一层叠上下文内比较；top layer 永远压过普通层叠，祖先层叠上下文会关住子元素。
- **“flex:1 就是把容器平均分”** → 正确口径：flex:1 是 `1 1 0%`，分的是剩余空间；min-width:auto 还保留内容最小尺寸。
- **“1fr 就是平均分，不会溢出”** → 正确口径：裸 1fr 等价 `minmax(auto, 1fr)`，最小值常是 min-content，要写 minmax(0, 1fr)。
- **“visibility:hidden 和 display:none 一样不占位”** → 正确口径：visibility:hidden 保留布局占位但不绘制；display:none 不生成盒子。

## 文末速记

1. 四层盒 content→padding→border→margin；border-box 的 width 含 padding 和 border。
2. margin 合并只在块轴、同一 BFC 的 in-flow 块级盒之间；flow-root 是最轻解法。
3. BFC 管布局隔离，不管层叠与继承；overflow:hidden 会裁剪，也可能毁掉 sticky。
4. 层叠六道闸门：来源与重要性→上下文→内联→层→特异性→顺序；!important 与 ID 不在同一维度。
5. 权重是 (ID, 类/属性/伪类, 类型/伪元素)，逐位比不进位；:where 恒为 0。
6. absolute 找定位祖先的 padding 盒；fixed 会被 transform/filter/contain 等祖先困住。
7. z-index 只在定位元素或 flex/grid item 上生效；祖先层叠上下文与 top layer 决定谁在上面。
8. flex:1 等于 1 1 0%，grow 分剩余，min-width:0 解撑破；1fr 等于 minmax(auto,1fr)。
9. 居中首选 grid 加 place-items:center；移动端用 svh/dvh 替代 100vh，字号用 clamp。
10. 几何和字体触发重排重绘，颜色只重绘；transform/opacity 可只合成，will-change 用完就撤。

> 本文是 80% 场景速记版，完整深挖版见 [CSS 常见面试题总结](summary.md)。
