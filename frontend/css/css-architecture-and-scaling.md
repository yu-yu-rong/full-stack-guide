# CSS 架构、方法论与工程化

> 一句话概括：CSS 没有模块系统，浏览器只认「全局作用域 + 层叠 + 优先级」这一套规则；所谓 CSS 架构，就是在不改变这套规则的前提下，用命名约定、构建期改写、作用域边界与设计令牌，把「样式必然互相污染」的默认结局，改造成「隔离、复用、可预测、可删除」——方法论是约定，工具是强制，token 是跨端唯一的真相源。

预计阅读时间：大约 95 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：以 2026-11 生态为基线（Tailwind v4、CSS Modules、Lightning CSS、CSS Nesting/@layer 原生可用）；工具版本与特性用官方文档核实后写，不确认的标注"以官方文档为准"。

本文按「结论 → 机制 → 边界/代价 → 实践/追问」展开。核实过的版本快照（2026-11 查询 npm registry，以当日 npm latest 为准）：`tailwindcss@4.3.5`、`lightningcss@1.33.0`、`@vanilla-extract/css@1.21.3`、`stylelint@18.1.0`；Tailwind v4.0 发布于 2025-01-22，v4.1 发布于 2025-04-03（官方博客）。规范类结论以 MDN 与 CSS WG 草案为准，浏览器支持按 MDN 的 Baseline 标注；具体小版本行为以官方文档为准。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.2~2.4、3.1~3.3、7 | CSS 为什么会互相污染、BEM 怎么命名、CSS Modules 怎么用、常见反模式 |
| 中级（1~3 年） | 全部，重点 2.5~2.6、3.3~3.5、4、5.3~5.6 | ITCSS 分层、CSS Modules 的边界、token 三层、构建管线与 tree-shaking |
| 高级（3 年+） | 3.4~3.8、4.3~4.5、5.5~5.7、6 | CSS-in-JS 的 SSR 成本、Shadow DOM 与 @scope 的能力边界、微前端隔离、体积预算 |
| 选型/架构 | 1.2、3.1、6 全部、7 | 四个规模化目标、八种隔离方案对照、五维选型、"什么时候不该用" |

目录：

1. 问题域：CSS 为什么会「烂」
2. 方法论演进：OOCSS → SMACSS → BEM → ITCSS → Utility-first
3. 隔离与作用域：八种方案的能力边界
4. 设计令牌与主题架构
5. 工程化链路：预处理器、PostCSS、Lightning CSS 与产物
6. 选型矩阵与团队落地
7. 边界与反模式
8. 高频追问集
9. 参考资料

---

## 1. 问题域：CSS 为什么会「烂」

### 1.1 五个结构性根源

**结论**：CSS 的「烂」不是开发者不努力，而是语言设计留下的五个结构性缺口：全局命名空间、层叠与优先级、没有模块系统、死代码不可判定、协作没有所有权边界。任何一个方案，本质上都在补其中一个或几个缺口。

| # | 根源 | 机制 | 典型症状 |
| --- | --- | --- | --- |
| 1 | 全局命名空间 | 任何选择器默认匹配整个文档；`.title` 在两个组件里必然互相命中 | 改 A 页面，B 页面错位；「谁用了这个类」无人知道 |
| 2 | 层叠与优先级 | 来源与重要性 → 层（@layer）→ 特异性 → 源码顺序，继承/初始值兜底 | 「样式不生效」多数是特异性或顺序问题；靠加选择器/`!important` 硬压 |
| 3 | 没有模块系统 | `@import` 是文本拼接；打包器把 CSS 合并成一张大表，导入即全局生效 | 删掉组件代码，样式还在；同一个 UI 库被引入两次，版本打架 |
| 4 | 死代码不可判定 | 选择器是否被使用要看运行时的 DOM 与 JS 字符串，静态分析只能猜 | CSS 只增不减；「删了怕坏，留着又大」 |
| 5 | 协作无边界 | 没有文件级作用域与所有权；reset、工具类、主题变量人人可改 | 全局 reset 一改全站崩；工具类命名各写各的 |

一个容易忽略的细节：CSS 的「全局」不只是选择器全局，**自定义属性、`@keyframes` 名、`@font-face` 名、`@layer` 名也都是全局的**。CSS Modules 会把 class、id、动画名一起本地化，但 `@font-face` 与 `@property` 仍然全局——这是后面讨论隔离方案时必须算进去的账。

### 1.2 规模化的四个目标

**结论**：评价任何 CSS 方案，不看它「先不先进」，只看它在四个目标上的得分：**隔离（Isolation）、复用（Reuse）、可预测（Predictability）、可删除（Deletability）**。四者不可能同时满分，架构设计就是明确「这项取舍为谁服务」。

| 目标 | 含义 | 可度量信号 | 主要手段 |
| --- | --- | --- | --- |
| 隔离 | 一处样式不为另一处买单 | 跨页面回归的样式缺陷数；选择器命中范围 | BEM 命名、CSS Modules 哈希、Shadow DOM、@scope |
| 复用 | 同一视觉决策只写一次 | 重复声明数；token 覆盖率；组件复用率 | OOCSS 对象、utility、组件库、token |
| 可预测 | 看到类名/代码能推断最终效果 | 「样式不生效」工单数；平均特异性 | ITCSS + @layer、单层选择器、lint 限制特异性 |
| 可删除 | 删代码能安全带走样式 | 未使用 CSS 字节数；删除后回归成本 | 组件同目录样式、构建期依赖图、Coverage + 视觉回归 |

**边界与代价**：四个目标互相拉扯，典型的三组交换——

- **Tailwind**：用「utility 组合」把复用做到极致，隔离靠「不再起类名」绕开命名冲突；代价是 HTML 可读性、类名长度与「设计决策散落在 JSX」。
- **CSS Modules**：用构建期哈希买到强隔离，代价是动态类名拼接、跨包消费与调试可读性。
- **Shadow DOM**：用浏览器边界买到最强隔离，代价是主题、字体、弹层、表单关联都要重新设计。

**实践**：先把目标写成团队可检查的约束（例如「新增选择器特异性 ≤ 0,2,0」「组件样式必须与组件同目录」「主题色只能来自 semantic token」），再选工具。反过来「先选工具、再补规范」的项目，最后都会变成工具 + 例外 + 例外。

### 1.3 一张「烂 CSS」体检表

| 症状 | 根因 | 对照章节 |
| --- | --- | --- |
| 改一个按钮，三个页面变样 | 全局类名/元素选择器命中过宽 | 2.4、3.2、3.3 |
| 样式不生效，只能加 `!important` | 特异性失控、源码顺序不可控 | 2.5、3.7、7 |
| CSS 文件越删越大 | 无使用关系图、动态类名无法分析 | 5.6、7 |
| 换主题要重新构建 | 颜色写死在 Sass 变量/组件里 | 4.2、4.3 |
| 微前端上线后基座样式被冲掉 | 全局 reset、z-index、UI 库版本冲突 | 3.8 |
| 首屏样式闪烁（FOUC） | CSS 未抽取/未内联、CSS-in-JS 运行时注入 | 3.4、5.5、5.7 |

---

## 2. 方法论演进：从 OOCSS 到 Utility-first

### 2.1 一张时间线看清「各自补哪个洞」

**结论**：方法论不是互相替代的「朝代更替」，而是针对不同缺口的补丁：OOCSS 补复用、SMACSS 补组织、BEM 补命名与可预测、ITCSS 补层叠顺序、Utility-first 补产物体积与「不再命名」。今天的主流做法是**组合**，不是选一个教派。

| 方法论 | 约年份 | 核心主张 | 主要补的缺口 | 不解决 |
| --- | --- | --- | --- | --- |
| OOCSS | 2009 | 结构与皮肤分离、容器与内容分离 | 复用 | 命名冲突、层叠顺序 |
| SMACSS | 2011 | Base/Layout/Module/State/Theme 五类 + 前缀 | 组织与可预测 | 隔离（仍是全局） |
| BEM | 2010（Yandex） | `Block__Element--Modifier` 命名约定 | 命名空间、可预测 | 强制力（全靠自觉） |
| ITCSS | 2014 | 七层倒三角，按特异性从宽到窄组织 | 层叠顺序、特异性治理 | 组件内部隔离 |
| Utility-first | 2014 起，Tailwind 2019 起流行 | 用原子类组合表达样式，构建期按需生成 | 复用、产物体积、命名负担 | 复杂组件的可读性、动态主题表达 |
| CSS Modules | 2015 起 | 构建期把本地类名改写为唯一名 | 隔离 | 动态类名、跨包样式消费 |
| CSS-in-JS | 2016 起 | 样式写在组件里，运行时/编译期生成 | 组件级作用域、动态样式 | 运行时成本、SSR 复杂度 |
| Shadow DOM | 规范 2011 起，2018 后普及 | 浏览器级样式边界 | 最强隔离 | 主题、弹层、表单、a11y |
| @layer / @scope | @layer 2022 普及；@scope 2026-03 起 Baseline 新可用 | 原生层叠优先级与子树作用域 | 顺序治理、无构建期隔离 | 继承穿透、旧浏览器 |

> 年份为方法论首次公开的大致时间，不作为精确史料引用；@scope 的 Baseline 状态来自 MDN（2026-03 起「新可用」）。

### 2.2 OOCSS：把「结构」与「皮肤」拆开

**结论**：OOCSS（Object Oriented CSS，Nicole Sullivan）只有两条原则——**结构与皮肤分离**（布局尺寸 vs 颜色阴影）、**容器与内容分离**（样式不依赖「放在哪个容器里」）。它第一次把「可复用对象」的思想引入 CSS。

```css
/* 结构对象：只负责布局与尺寸，可套在任何内容上 */
.o-media { display: flex; align-items: flex-start; gap: 12px; }
.o-media__body { flex: 1 1 auto; min-width: 0; }

/* 皮肤：只负责视觉，可叠加到任意对象 */
.skin-card { background: #fff; border-radius: 12px; box-shadow: 0 1px 2px rgb(0 0 0 / 8%); }
```

**机制**：把「一个组件的所有样式」拆成可组合的小类，HTML 上叠加多个类完成最终外观。复用来自「对象」而不是「复制代码」。

**边界与代价**：类名数量膨胀；「结构类 + 皮肤类 + 状态类」的组合关系没有强制约束，团队容易组合出未定义的外观；语义弱，读 HTML 很难知道这是什么业务组件。**什么时候不该用**：组件数量少、或已经有成熟组件库/设计系统时，OOCSS 的抽象层是多余中间层。

### 2.3 SMACSS：先分类，再命名

**结论**：SMACSS（Jonathan Snook）把样式分成五类——**Base、Layout、Module、State、Theme**，并给后三类约定前缀（`l-`、`is-`/`has-`、`theme-`），核心贡献是「按职责组织文件与命名」，让大型样式表有目录结构可循。

| 类别 | 职责 | 示例 | 选择器深度 |
| --- | --- | --- | --- |
| Base | 裸元素默认样式、reset | `body`、`a`、`h1` | 单元素 |
| Layout | 页面级骨架，与内容无关 | `.l-header`、`.l-grid` | 一层，通常带 `l-` |
| Module | 可复用 UI 模块 | `.card`、`.modal` | 单类，避免元素选择器 |
| State | 模块的临时状态 | `.is-active`、`.has-error` | 与模块类同用 |
| Theme | 换肤/多品牌 | `.theme-dark` | 覆盖变量或模块 |

**边界与代价**：分类本身要靠人判断（一个「带布局的卡片」算 Layout 还是 Module？）；前缀只提供可读性，不提供隔离；State 类（`is-`）容易与业务状态耦合。**什么时候不该用**：组件化框架（React/Vue）里，Layout/Module 的边界已经由组件树表达，SMACSS 的分类会与组件目录重复。

### 2.4 BEM：最流行、也最容易被用错的命名约定

**结论**：BEM 用三段式命名把「组件、组件内的元素、组件的变体」编码进类名：`block__element--modifier`。它解决的是**可预测性**——看到类名就知道归属与层级；但它**不提供任何隔离**，仍然是全局 CSS。

```html
<form class="search-form search-form--compact">
  <label class="search-form__label" for="q">关键词</label>
  <input class="search-form__input" id="q" />
  <button class="search-form__button search-form__button--primary">搜索</button>
</form>
```

```css
.search-form { display: flex; gap: 8px; }
.search-form--compact { gap: 4px; }          /* 变体只覆盖差异，必须与 .search-form 同用 */
.search-form__input { flex: 1 1 auto; min-width: 0; }
.search-form__button--primary { background: var(--color-brand); color: #fff; }
```

三条语义规则：

1. **Block 独立**：可以单独搬到任何页面使用，不依赖外部容器。
2. **Element 从属**：`search-form__input` 只在 `search-form` 内有意义；元素选择器一律单类，不写 `.search-form .search-form__input`。
3. **Modifier 是变体**：`search-form--compact` 描述同一 block 的另一种形态，**必须与基础类同时出现**，不能单用。

常见误用与修法：

| 误用 | 为什么错 | 正确做法 |
| --- | --- | --- |
| `card__header__title` 三级下划线 | BEM 只有一级 element；再深就是新 block | 拆成 `card__title`，或把 header 抽成独立 block `card-header` |
| 只写 `.button--primary`，HTML 上没有 `.button` | 变体只覆盖差异，基础样式全部丢失；复用断裂 | 始终 `class="button button--primary"` |
| `.card h3 { ... }` 混用后代选择器 | 与 DOM 结构耦合，换标签就失效；特异性上升 | 给标题加 `card__title` |
| `home-page-card` 把页面上下文写进 block | 不可复用，页面改名即废弃 | 上下文由容器/组合表达；block 名只描述「是什么」 |
| `js-submit` 与样式类混用 | 改样式误伤行为，改行为误伤样式 | JS 钩子统一 `js-` 前缀，样式类不承担行为语义 |
| 名字长到 `user-profile-settings-form__field-wrapper__label` | 说明这个「block」承担了太多职责 | 拆组件、拆 block，而不是继续加下划线 |

**边界与代价**：BEM 的强制力为零——没有 lint 与评审，三个月后一定出现例外；类名冗长，HTML 噪音大；无法表达「跨组件的组合样式」（例如「在侧栏里的按钮」），需要额外约定（上下文类、`@scope` 或 CSS Modules 组合）。**什么时候不该用**：已经使用 CSS Modules/Shadow DOM 的组件内部，再叠一层 BEM 是双重命名负担；此时 BEM 只保留在「全局布局/遗留样式」层。

**实践**：BEM 要用就用 lint 锁住。下面这份 stylelint 配置同时约束命名与特异性（规则名与 `stylelint-config-standard` 收录情况已按 stylelint 官方规则页核对）：

```json
{
  "rules": {
    "selector-class-pattern": [
      "^[a-z][a-z0-9]*(-[a-z0-9]+)*(__[a-z0-9]+(-[a-z0-9]+)*)?(--[a-z0-9]+(-[a-z0-9]+)*)?$",
      { "message": "类名需符合 BEM：block__element--modifier" }
    ],
    "selector-max-specificity": "0,3,0",
    "selector-max-compound-selectors": 3,
    "selector-max-id": 0,
    "selector-no-qualifying-type": true,
    "declaration-no-important": true
  }
}
```

注意两个细节：`selector-class-pattern` 与 `no-descending-specificity` 被 `stylelint-config-standard` 收录，而 `selector-max-specificity`、`selector-max-compound-selectors` 等需要自己开；这些规则大多**不可自动修复**，要配合 `stylelint --fix` 之外的评审流程。

### 2.5 ITCSS：用「层」治理层叠

**结论**：ITCSS（Harry Roberts）把样式按「影响范围从宽到窄、特异性从低到高」排成七层，形成倒三角：Settings → Tools → Generic → Elements → Objects → Components → Utilities。它的价值不在命名，而在**给全局 CSS 一个确定的加载顺序**，让「谁覆盖谁」从偶然变成设计。

```mermaid
flowchart TB
    S["Settings<br/>设计令牌 / 变量（构建期，不产出 CSS）"]
    T["Tools<br/>mixin / function（构建期，不产出 CSS）"]
    G["Generic<br/>reset / normalize / box-sizing"]
    E["Elements<br/>裸标签默认样式 h1 / a / table"]
    O["Objects<br/>无修饰布局对象 .o-media / .o-grid"]
    C["Components<br/>.c-button / .c-card（BEM 或 CSS Modules）"]
    U["Utilities<br/>.u-hidden / .u-mt-4（唯一允许 !important 的层）"]
    S --> T --> G --> E --> O --> C --> U
```

| ITCSS 层 | 放什么 | 现代映射（@layer） |
| --- | --- | --- |
| Settings | 颜色、字号、间距、断点 | `:root` 自定义属性 / token 文件 |
| Tools | mixin、函数 | Sass `@use` / 构建期脚本（不产出 CSS） |
| Generic | reset、box-sizing、字体基线 | `@layer reset` |
| Elements | 无类名元素默认样式 | `@layer base` |
| Objects | 布局原语，不含皮肤 | `@layer layout` 或 `objects` |
| Components | 业务组件外观 | `@layer components` |
| Utilities | 单一声明、可覆盖一切 | `@layer utilities`，且最后加载 |

**机制**：倒三角的本质是「越靠下，选择器越具体、影响越局部、加载越晚」。它不是靠约定「不要写高特异性」，而是靠**顺序**让低层永远压不过高层——直到 Utilities 层用单类 + `!important` 收口。

**边界与代价**：七层对小型项目过重；Settings/Tools 在纯 CSS 方案里没有对应物（要用 Sass 或构建脚本）；Components 层仍然共享全局命名空间，ITCSS 不解决组件间隔离。**什么时候不该用**：组件数 < 20、或已经全面 CSS Modules/Tailwind 的项目，只需保留 reset/base/utilities 三层即可。

**实践**：ITCSS 的现代落地就是 `@layer` 声明顺序，一行锁死：

```css
@layer reset, base, layout, components, utilities;
```

### 2.6 Utility-first：把「命名」这件事取消掉

**结论**：Utility-first（代表 Tailwind）不再为每个组件起语义类名，而是用一组单一声明的原子类在 HTML/JSX 里组合；构建器扫描源码，只生成实际用到的类。它把「复用」从「复用类」变成「复用工具与 token」，把「隔离」从「命名空间」变成「根本不需要命名」。

```html
<button class="inline-flex items-center gap-2 rounded-md bg-brand px-4 py-2
               text-sm font-medium text-white hover:bg-brand-strong
               focus-visible:outline-2 focus-visible:outline-offset-2">
  保存
</button>
```

**机制**（Tailwind v4）：入口只需 `@import "tailwindcss";`，配置从 JS 迁到 CSS 的 `@theme`；v4 自动检测内容源，只有被扫描到的类才进入产物；构建使用 Lightning CSS 做前缀与语法降级。Tailwind v4.0 发布于 2025-01-22，官方原文是「the shift from configuring your project in JavaScript to configuring it in CSS」，并说明「use Lightning CSS under the hood for vendor prefixing and modern syntax transforms」。

**边界与代价**：

| 代价 | 说明 | 缓解 |
| --- | --- | --- |
| HTML/JSX 噪音 | 一个按钮十几个类，review diff 难读 | 封装组件（Button/Card），业务层不直接堆类 |
| 设计决策分散 | 颜色/间距散落在模板里，难统一改 | 只允许 token 化工具类；禁 arbitrary value 泛滥 |
| 动态类名失效 | `bg-${color}-500` 扫不到，产物里没有 | 完整类名映射表 / `@source inline()` safelist |
| 复杂视觉组件表达差 | 伪元素、复杂动画、精细排版 | 该写 CSS 就写 CSS，用 `@layer components` 承载 |
| 学习曲线 | 团队要同时懂 CSS 与工具类语义 | lint（类名排序）+ 组件库沉淀 |

**什么时候不该用**：邮件模板（CSS 支持残缺）、需要给第三方嵌入的 widget（样式要自包含且可预测）、高度定制的品牌官网（每页视觉都独一无二，工具类反而绕）、以及没有组件封装文化的团队（会退化成「一屏 200 个类」）。

### 2.7 组合的现实做法

**结论**：生产项目几乎从不「纯血」使用一种方法论，而是**分层组合**：ITCSS/@layer 管全局顺序，BEM 或 CSS Modules 管组件命名与隔离，utility 管布局与一次性微调，token 管视觉决策。

```mermaid
flowchart LR
    A["@layer reset/base<br/>全局基线"] --> B["@layer layout<br/>页面骨架（l- 前缀）"]
    B --> C["@layer components<br/>组件（CSS Modules / BEM）"]
    C --> D["@layer utilities<br/>间距 / 显隐 / 少量 !important"]
    E["Design Tokens<br/>CSS 变量"] -.-> A
    E -.-> B
    E -.-> C
    E -.-> D
```

判断「某段样式该放哪」的三个问题：

1. **它属于某个组件吗？** 是 → 与组件同目录（CSS Modules/`*.css.ts`），不进全局。
2. **它是跨组件的布局/基线吗？** 是 → reset/layout 层，用前缀或 `@layer` 限定。
3. **它只影响一次外观、且不需要被覆盖吗？** 是 → utility；否则回到组件层。

---

## 3. 隔离与作用域：八种方案的能力边界

### 3.1 总对照矩阵

**结论**：隔离强度从弱到强大致是「全局 + BEM < 原生 @layer/@scope < CSS Modules < 零运行时 CSS-in-JS ≈ 运行时 CSS-in-JS < Shadow DOM < iframe」；但强度越高的方案，主题、弹层、调试、跨包分发的成本也越高。**没有普适最优，只有与场景匹配**。

| 方案 | 隔离机制 | 生效时机 | 运行时成本 | SSR/流式 | 动态样式 | 可删除性 | 典型适用 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 全局 + BEM | 命名约定 | 人工 | 0 | 天然 | 靠类名切换 | 差（需人肉确认） | 遗留项目、静态页 |
| 原生 @layer/@scope | 层叠顺序 + 子树作用域 | 浏览器 | 0 | 天然 | 靠类名/属性 | 中 | 渐进增强、少工具路线 |
| CSS Modules | 构建期类名哈希 | 构建 | 0 | 构建期产出 CSS | 静态映射 | 好（随组件） | 组件库、业务组件 |
| 零运行时 CSS-in-JS | 构建期编译 + 哈希 | 构建 | 0（运行时） | 构建期产出 CSS | 构建期枚举 | 好 | 设计系统、TS 重度项目 |
| 运行时 CSS-in-JS | JS 序列化 + 注入 `<style>` | 运行时 | 中~高 | 需抽取/流式协调 | 任意 props | 中（依赖组件卸载） | 高度动态主题、组件库原型 |
| Shadow DOM | 浏览器样式边界 | 浏览器 | 低~中 | 需声明式 shadow DOM/框架支持 | 靠 custom properties | 好 | Web Components、微前端 |
| iframe | 文档级隔离 | 浏览器 | 高 | 复杂 | 完全独立 | 好 | 完全异构、安全隔离 |
| 微前端前缀改写 | 选择器加前缀 | 运行时/构建时 | 低 | 取决于实现 | 有限 | 中 | qiankun 等微前端 |

### 3.2 全局 + BEM：最低成本，也最依赖纪律

**结论**：BEM 只解决「知道这段样式属于谁」，不解决「它会不会命中别人」。它的隔离强度等于团队的命名纪律，适合作为**兜底约定**，不适合作为唯一方案。

**机制**：单类选择器 + 命名空间前缀，让冲突概率下降；配合 `@layer` 把 reset/base 压到最低优先级，减少「被全局样式误伤」。

**边界与代价**：第三方库、动态拼接类名、CMS 富文本都会绕过约定；重构时无法静态判断类名是否还在用；团队一换人，命名风格就漂移。**什么时候不该用**：新项目、多人协作、组件库——至少加 CSS Modules 或 lint。

**实践**：把 BEM 与 `@layer` 组合，能给全局样式一个可控的「天花板」：

```css
@layer reset, base, components, utilities;

@layer base {
  h1, h2, h3 { text-wrap: balance; }
}
@layer components {
  .c-card { background: var(--color-surface); border-radius: var(--radius-card); }
}
```

### 3.3 CSS Modules：构建期哈希，组件级隔离的性价比之选

**结论**：CSS Modules 在构建期把**本地类名、id、动画名**改写成唯一名，并把「原名 → 生成名」的映射导出给 JS。它不引入运行时、不改变 CSS 语义，是组件库与业务组件最稳的默认解。

**机制**：

- 只有 `*.module.css`（Vite）或 `modules: true`（webpack css-loader）的文件进入模块模式；默认**所有类名本地化**。
- 产物是 ICSS（Interoperable CSS）——一种「带映射的低层交换格式」，再由打包器还原为普通 CSS + JS 对象。官方定义原文：「A CSS Module is a CSS file where all class names and animation names are scoped locally by default.」
- `composes` 不是复制声明，而是让元素**同时拿到多个类名**；可以组合本文件或其他文件的类。
- `:global(...)` 显式逃逸；`:local(...)` 在 global 模式下反向进入本地作用域。

```css
/* Button.module.css */
.base {
  display: inline-flex;
  align-items: center;
  border-radius: 6px;
}
.primary {
  composes: base;
  background: var(--button-bg);
  color: var(--button-fg);
}
/* 覆盖第三方：只作用于本组件内部 */
.root :global(.ant-btn) { border-radius: 6px; }
```

```tsx
import styles from './Button.module.css';

export function Button({ variant = 'primary', children }: ButtonProps) {
  // composes 已把 base 并入 primary 的类名映射，无需再拼 styles.base
  return <button className={styles[variant]}>{children}</button>;
}
```

```ts
// vite.config.ts —— Vite 的 CSS Modules 配置
import { defineConfig } from 'vite';

export default defineConfig({
  css: {
    modules: {
      generateScopedName: '[name]__[local]__[hash:base64:5]',
      localsConvention: 'camelCaseOnly', // .primary-button → styles.primaryButton
    },
  },
});
```

webpack 侧对应 `css-loader` 的 `modules` 选项（`localIdentName`、`exportLocalsConvention`、`mode: 'pure'` 等）；不同大版本的选项名有变化，**具体以 css-loader 官方文档为准**。`pure` 模式要求每个选择器至少包含一个本地类/id，能挡住「不小心写了全局选择器」。

**边界与代价**：

| 边界 | 表现 | 处理 |
| --- | --- | --- |
| 动态拼接 | ``styles[`btn-${size}`]`` 在类不存在时得到 `undefined`，且打包器无法校验 | 用显式映射 `{ sm: styles.sm, md: styles.md }`，或零运行时方案的 `styleVariants` |
| 跨包消费 | 组件库产出的哈希类名对使用方不可预测，使用方难以覆盖内部样式 | 暴露 `className`/CSS 变量作为定制 API；不要把内部类名当公共契约 |
| 类型 | TS 默认不认识 `*.module.css` | 类型声明用 `typed-css-modules`、`typescript-plugin-css-modules`（编辑器补全）；库模式注入 CSS 才用 `vite-plugin-lib-inject-css` |
| 全局副作用 | `:global` 用多了等于回到全局 | 只在覆盖第三方时使用，并限定在组件根类下 |
| 调试 | DevTools 里是哈希名 | 开发环境用可读的 `generateScopedName`，生产再压缩 |

**什么时候不该用**：需要运行时根据任意 props 生成样式（颜色计算、复杂变体矩阵）时，Modules 只能枚举；此时用 CSS 变量 + 少量动态 style，或零运行时方案的 variants。另一个反例是「只有 3 个页面的静态站」——引入构建配置的收益低于成本。

### 3.4 运行时 CSS-in-JS：能力最强，运行时账最重

**结论**：styled-components / Emotion 把样式写成 JS，在渲染时序列化、计算哈希、注入 `<style>`。它提供最自然的「组件 + 动态 props」体验，但代价是运行时开销、SSR 抽取、流式协调与包体积——**在 SSR/RSC/流式渲染场景，这笔账必须提前算**。

```tsx
import styled from 'styled-components';

const Button = styled.button<{ $primary?: boolean }>`
  display: inline-flex;
  border-radius: 6px;
  background: ${(p) => (p.$primary ? 'var(--color-brand)' : 'transparent')};
  color: ${(p) => (p.$primary ? '#fff' : 'var(--color-brand)')};
`;

// Emotion 等价写法
// const Button = styled('button')(({ primary }) => ({ ... }));
```

**机制**：

- 渲染时把模板/对象序列化成 CSS 文本，按内容哈希生成类名，插入一张全局样式表（styled-components v6 起要求 React 18+，并借助 `useInsertionEffect` 在 layout 前完成注入，避免与 React 的样式读取时机冲突；以官方文档为准）。
- SSR 时需要「收集—去重—插入 head」：styled-components 用 `ServerStyleSheet` + `getStyleTags()`，Emotion 用 `extractCritical`/`CacheProvider`；否则首屏 HTML 没有样式，水合后才补上，表现为 FOUC/闪烁。
- 流式 SSR 更麻烦：每个 Suspense 边界可能在 HTML 已经流出后才渲染，样式必须**随 chunk 一起插入**，需要框架级钩子（例如 Next.js App Router 的 `useServerInsertedHTML` + 客户端 registry）来保证「样式先于内容到达」。
- RSC 下只能在客户端组件使用，样式运行时与组件代码一起进入 client bundle。

**边界与代价**：

| 代价 | 具体表现 | 量级/说明 |
| --- | --- | --- |
| 包体积 | 序列化、哈希、样式表管理代码 | styled-components/Emotion 约 10–15KB gzip（随版本变化，以包体积分析为准） |
| 渲染开销 | 每次渲染序列化样式对象、比较、生成类名 | 高频动画/大列表场景明显 |
| SSR 复杂度 | 抽取、去重、插入顺序、流式对齐 | 配置错误直接 FOUC |
| hydration | 服务端与客户端哈希必须一致 | 版本/配置不一致会重复注入 |
| CSP | 运行时注入 `<style>` 需要 nonce | 严格 CSP 下配置成本高 |
| 组件库分发 | 使用方被迫携带运行时；样式难以静态提取 | 对外组件库通常不选运行时方案 |

**什么时候不该用**：SSR/流式/RSC 为主的应用、对首屏 CSS 有严格预算的 C 端页面、要对外分发的组件库、严格 CSP 环境。**什么时候仍值得**：重交互的后台应用、主题/变体高度动态、团队已深度使用且能接受运行时成本。

**实践**：如果已经在用，至少做三件事——SSR 抽取链路有集成测试（断言首屏 HTML 含关键样式）、样式表按路由拆分、把「静态不变的部分」迁到 CSS Modules/零运行时，运行时只保留真正动态的少数组件。

### 3.5 零运行时 CSS-in-JS：把成本前移到构建期

**结论**：vanilla-extract、Linaria、StyleX 这一派的共同点是「写起来像 CSS-in-JS，产物是静态 CSS，运行时为零」。它们用构建插件在编译期求值/提取，把类型安全与作用域留在开发体验里，把运行时成本降到 0。

**vanilla-extract**（`@vanilla-extract/css@1.21.3`，npm 描述原文「Zero-runtime Stylesheets-in-TypeScript」）：

```ts
// theme.css.ts —— 用 contract 定义主题变量，构建期生成 CSS 变量
import { createTheme, createThemeContract } from '@vanilla-extract/css';

export const vars = createThemeContract({
  color: { brand: null, bg: null, fg: null },
  radius: { card: null },
});

export const light = createTheme(vars, {
  color: { brand: '#2563eb', bg: '#ffffff', fg: '#0f172a' },
  radius: { card: '12px' },
});

export const dark = createTheme(vars, {
  color: { brand: '#60a5fa', bg: '#0b0b0b', fg: '#e5e7eb' },
  radius: { card: '12px' },
});
```

```ts
// Button.css.ts
import { style, styleVariants } from '@vanilla-extract/css';
import { vars } from './theme.css';

export const base = style({
  display: 'inline-flex',
  borderRadius: vars.radius.card,
});

export const variant = styleVariants({
  primary: { background: vars.color.brand, color: '#fff' },
  ghost: { background: 'transparent', color: vars.color.brand },
});
```

机制：`.css.ts` 由 Vite/esbuild/webpack/Next/Parcel/Rollup 插件在构建期执行，`style()` 返回「本地作用域类名」并导出映射；主题 contract 生成 CSS 变量，切换时只换根节点上的主题类或属性，不重跑 JS。官方 Getting Started 明确要求「set up a bundler and configured it to handle CSS」，并说明 `style()` 的两个保证：创建本地作用域类、导出生成类名。

**Linaria** 走 Babel 插件路线，把 `` css`...` `` 模板提取成 `.css` 文件；**StyleX**（Meta）走编译期原子类路线，`stylex.create` 在构建时展开成原子类。三者共同的边界：

| 边界 | 说明 |
| --- | --- |
| 构建插件耦合 | 必须接入对应打包器；迁移成本高于纯 CSS Modules |
| 动态值 | 编译期求值，运行时任意值只能落到 CSS 变量/内联 style |
| 调试 | DevTools 看到的是编译产物/原子类，需要 source map 辅助 |
| 生态 | 团队要接受新 DSL 与工具链版本节奏 |

**什么时候不该用**：构建链已经稳定且团队不想再加插件；或样式动态性极高（任意颜色/尺寸计算）——此时 CSS 变量 + 少量内联更简单。

### 3.6 Shadow DOM：浏览器给的硬边界

**结论**：Shadow DOM 是浏览器提供的组件级硬边界：外部样式选择器无法命中 shadow 内部（继承属性与 CSS 自定义变量除外），内部样式也不会泄漏到文档。代价是主题、弹层、表单、事件、可访问性都要重新设计。

```html
<user-card>
  <!-- shadow root (open) -->
  <style>
    :host { display: block; }
    .name { font-weight: 600; }
    ::slotted(span) { color: var(--card-muted, #64748b); } /* 只能选顶层 slotted 节点 */
  </style>
  <div class="name" part="name"><slot name="name"></slot></div>
</user-card>
```

```css
/* 文档侧：通过 part 开放样式入口 */
user-card::part(name) { color: rebeccapurple; }
```

**机制**：

- 样式边界：外部选择器不能穿过 shadow root；内部选择器也不能选外部。**但继承属性**（`color`、`font-family`、`line-height` 等）与 **CSS 自定义属性**会穿透边界——这正是「Shadow DOM 组件仍能被 token 主题化」的原理。
- 样式钩子：`:host` 定制宿主；`::slotted()` 只能选**顶层**被 slot 的节点，不能选其后代；`::part()` 需要内部元素显式声明 `part="..."`，是「白名单式」开放；嵌套 shadow 树需要用 `exportparts` 转发，否则祖先只能看到直接子级的 part。
- 共享样式表：`adoptedStyleSheets` + 构造式 `CSSStyleSheet` 可让多个 shadow root 复用同一张表，避免每个实例重复解析。
- 与 React：React 19 起对自定义元素的支持完善（props 映射到 property、SSR 输出），但「在组件内挂 shadow root」仍需 `attachShadow` + portal/ref 手写；封装成 Web Component 时建议用 Lit 一类库。

**边界与代价**：

| 边界 | 表现 | 处理 |
| --- | --- | --- |
| 全局主题 | 外部 CSS 进不去，设计系统 token 必须走自定义属性 | 在 `:root` 定义 token，组件内 `var(--...)` |
| 弹层 | `position: fixed` 的 modal 仍在 shadow 内，z-index 与父级层叠上下文交互复杂 | 弹层挂到 document.body 的 portal，或设计「shadow 内浮层」方案 |
| 表单 | shadow 内表单控件不参与外层 `<form>` 的自动关联（除非 form-associated custom elements） | 用 ElementInternals/form-associated 自定义元素，或事件桥接 |
| 事件 | 事件穿过边界时 `event.target` 被重定向（retargeting） | 在宿主上监听，读 `composedPath()` |
| 可访问性 | 跨边界 labelling/aria 关系需要显式处理 | `ElementInternals`、`aria-labelledby` 显式引用 |
| 调试/测试 | DevTools 需展开 shadow root；选择器要 `>>>`/`shadowRoot` 穿透 | 测试用组件 API，不直接选内部节点 |

**什么时候不该用**：需要被全局主题/排版深度控制的普通业务组件；需要频繁与外部 DOM 做布局联动的组件；以及团队没有 Web Components 工程经验时——收益不足以抵消调试成本。

### 3.7 原生 @scope / :where / @layer：少工具的路线

**结论**：现代 CSS 已经原生提供了三件过去要靠工具/约定才能做到的事：`@layer` 管**层叠顺序**、`:where()` 把特异性清零、`@scope` 管**子树作用域与就近优先**。三者组合，可以在不引入 CSS Modules/Shadow DOM 的前提下，把全局 CSS 管到「可预测」的程度——但**不是隔离**。

```css
@layer reset, vendor, base, components, utilities;

@import url('third-party-ui.css') layer(vendor);

@layer components {
  /* 只在 .article 子树内生效，且不进入 figure */
  @scope (.article) to (figure) {
    img { border-radius: 8px; }
    :scope { container-type: inline-size; }
  }

  /* 零特异性：任何单类都能覆盖它 */
  :where(.stack) > * + * { margin-block-start: var(--space-3); }
}
```

**机制**：

- `@layer` 声明顺序后，**后声明的层覆盖先声明的层**（normal 声明）；**未分层的样式优先于所有分层样式**——这是最容易踩的坑。`!important` 会反转顺序：分层中的 important 优先于未分层，且越早的层越优先。
- `:where()` 特异性恒为 0，适合写「可被业务覆盖」的基线/布局规则；`:is()` 取参数中最高特异性，语义不同。
- `@scope` 的 root 是上界（含），limit 是下界（不含），可做「甜甜圈作用域」；裸选择器等价于前置 `:where(:scope)`，因此**不增加特异性**；冲突时「离 scope root 更近」的规则胜出（scoping proximity），proximity 覆盖源码顺序，但低于 `!important`、`@layer` 与特异性。
- MDN 将 `@scope` 标为 **Baseline 2026 新可用（2026-03 起）**；旧浏览器需要降级方案（构建期前缀或接受无作用域）。

**边界与代价**：

| 边界 | 说明 |
| --- | --- |
| 作用域 ≠ 隔离 | 继承属性仍会穿透 scope limit；外部选择器仍可能命中内部元素（只是优先级关系变了） |
| 不能选外部 | `@scope` 内不能写 `:scope + p` 之类逃出子树的规则 |
| 未分层优先 | 第三方库若未分层，会压过你所有 `@layer` 样式；必须用 `@import ... layer()` 或构建期包裹 |
| 兼容性 | `@scope` 2026-03 才 Baseline；`@layer`/`:where` 已广泛可用，但企业内旧浏览器仍需评估 |
| `&` 特异性差异 | `@scope` 内 `&` 的特异性在不同引擎/版本有差异，MDN 明确提示查兼容表 |

**什么时候不该用**：需要严格隔离（第三方嵌入、微前端）时，`@scope` 不能替代 Shadow DOM；需要支持旧 Safari/企业浏览器时，`@layer` 的降级要提前验证。

**实践**：把 `@layer` 当作「全局 CSS 的交通规则」，把 `@scope` 当作「富文本/文章正文」的局部作用域工具——这两个场景收益最大，且不需要改构建链。

### 3.8 微前端：样式冲突的四种来源与五种解法

**结论**：微前端的样式问题不是「类名撞了」这么简单，而是四类冲突叠加：全局 reset、全局变量/字体、z-index/层叠上下文、UI 库多版本。解法按隔离强度与成本排序：**前缀约定与依赖收敛 < 运行时选择器改写 < Shadow DOM < iframe**。

| 冲突来源 | 典型表现 | 优先解法 |
| --- | --- | --- |
| 全局 reset | 基座 `* { box-sizing }` 改了子应用布局；子应用 reset 冲掉基座 | reset 放 `@layer reset` 最低优先级；或子应用不写全局 reset |
| 全局变量/字体 | `:root` 变量同名互相覆盖；`@font-face` 重名 | 变量加应用前缀（`--appA-color-brand`）；字体名带命名空间 |
| z-index/层叠上下文 | 子应用弹层被基座遮挡，或盖住基座导航 | 约定 z-index 区间；弹层挂 body；避免在容器上创建意外层叠上下文 |
| UI 库版本 | antd v4 与 v5 的 `.ant-btn` 同时存在 | 单版本共享依赖（externals/module federation）；或 `prefixCls` 改前缀 |

五种解法（成本从低到高）：

1. **命名空间前缀 + CSS Modules**：约定即隔离，成本最低。
2. **依赖收敛**：单版本共享依赖（externals / Module Federation）+ UI 库 `prefixCls`，从根上消除多版本类名冲突。
3. **运行时选择器改写**：qiankun `experimentalStyleIsolation`。
4. **Shadow DOM**：qiankun `strictStyleIsolation` 或自建。
5. **iframe**：文档级隔离，成本最高。

qiankun（2.x 为 npm latest，3.0 仍在 RC，以官方文档为准）提供两种样式隔离：

| 配置 | 机制 | 能力 | 限制 |
| --- | --- | --- | --- |
| `sandbox: { strictStyleIsolation: true }` | 把子应用容器转为 Shadow DOM | 父子、子子之间样式不泄漏 | 全局弹层/字体/主题需额外处理；事件与表单边界成本 |
| `sandbox: { experimentalStyleIsolation: true }` | 给选择器加 `div[data-qiankun-<name>]` 前缀（运行时改写 style 标签） | 冲突不严重时快速接入 | `@keyframes`、`@font-face`、`@import`、`@page` **不会被改写**；仍是实验特性 |

iframe 的隔离最彻底，但通信、路由同步、弹层、性能、SEO 成本最高，通常只用于「完全异构/安全边界」场景。**明确立场**：微前端默认用「命名空间前缀 + CSS Modules + reset 分层」；只有冲突已经影响交付时才上 Shadow DOM；不要把 qiankun 的实验性 scoped 当作唯一隔离手段。另外，`@scope` 不能替代微前端隔离——外部更高特异性或 `!important` 仍可命中。

**什么时候不该用**：Shadow DOM 不适合需要与外部 DOM 深度联动布局、或要被全局排版体系精细控制的子应用；iframe 不适合需要共享路由、弹层、SSO 与统一性能预算的常规业务；qiankun 的 scoped 改写不适合重度依赖 `@keyframes`/`@font-face` 的主题动画——这些场景优先前缀约定或 Shadow DOM。

---

## 4. 设计令牌与主题架构

### 4.1 三层 token：primitive → semantic → component

**结论**：token 分三层，职责严格单向：**primitive 只描述「有哪些值」，semantic 描述「用在哪」，component 描述「这个组件怎么用」**。组件只消费 semantic（必要时 component），primitive 不允许直接出现在业务样式里。

```mermaid
flowchart LR
    P["Primitive<br/>--blue-600 / --gray-900 / --space-4"] --> S["Semantic<br/>--color-brand / --color-bg / --color-text"]
    S --> C["Component<br/>--button-bg / --card-border"]
    C --> U["组件样式<br/>background: var(--button-bg)"]
    T["主题覆盖<br/>[data-theme=dark]"] -.-> S
    B["品牌覆盖<br/>[data-brand=acme]"] -.-> S
```

| 层 | 例子 | 谁可以引用 | 变更影响 |
| --- | --- | --- | --- |
| Primitive | `--blue-600`、`--gray-900`、`--space-4` | 只允许 semantic/component 引用 | 全站色板调整 |
| Semantic | `--color-brand`、`--color-bg`、`--color-text-muted` | 组件、业务样式 | 主题/品牌切换 |
| Component | `--button-bg`、`--card-radius` | 该组件内部 | 单组件外观 |

**边界与代价**：三层不是越多越好——小项目两层（primitive + semantic）足够；component token 过度拆分会造成「一个组件十个变量」的维护负担。**反模式**：业务代码直接写 `var(--blue-600)`，换主题时蓝色不变，暗色模式直接失效。

### 4.2 CSS 变量 vs Sass 变量 vs JS token

**结论**：**运行时需要变的（主题、品牌、密度）必须用 CSS 自定义属性**；Sass 变量是构建期常量，适合不随运行时变化的设计参数与计算；JS token 适合跨端（Web/Native/文档）分发与类型约束，最终仍要落到 CSS 变量或构建产物。

| 维度 | CSS 自定义属性 | Sass 变量 | JS token（TS 对象/JSON） |
| --- | --- | --- | --- |
| 求值时机 | 运行时 | 编译期 | 构建期/运行时均可 |
| 主题切换 | ✅ 改 `data-theme` 即可 | ❌ 需重新编译 | ⚠️ 需写入 CSS 变量 |
| 类型检查 | ❌（除非 `@property` 注册） | 部分 | ✅ TS 类型 |
| 参与 Sass 运算 | ❌（`calc` 除外） | ✅ | ❌ |
| 继承 | ✅（默认继承，可用 `@property` 关闭） | ❌ | ❌ |
| 跨端复用 | 仅 Web | 仅 Sass | ✅（Native/文档/设计工具） |
| 调试 | DevTools 可见、可实时改 | 编译后消失 | 取决于产物 |

**实践**：单一真相源放在 token 文件（JSON/TS 或 CSS），由构建脚本生成三份产物——CSS 变量（Web 运行时）、Sass 变量（遗留样式）、TS 常量（逻辑/图表/Native）。不要让「CSS 变量」和「Sass 变量」各维护一份色板。

### 4.3 暗色/多品牌主题：只换属性，不换组件

**结论**：主题切换的正确姿势是**在根节点切换 `data-theme`/`data-brand`，让 semantic token 重新解析**；组件样式一行不改，也不触发 React 重渲染。首屏防闪烁靠「HTML 解析前内联脚本设置属性 + `color-scheme`」。

```css
:root {
  color-scheme: light dark;

  /* primitive */
  --blue-600: #2563eb;
  --gray-900: #0f172a;
  --gray-50: #f8fafc;

  /* semantic */
  --color-bg: var(--gray-50);
  --color-surface: #ffffff;
  --color-text: var(--gray-900);
  --color-brand: var(--blue-600);

  /* component */
  --button-bg: var(--color-brand);
}

:root[data-theme='dark'] {
  color-scheme: dark;
  --color-bg: var(--gray-900);
  --color-surface: #111827;
  --color-text: #e5e7eb;
  --color-brand: #60a5fa;
}

:root[data-brand='acme'] {
  --color-brand: #7c3aed;
}
```

```html
<!-- head 中、样式表之前：避免首屏白闪 -->
<meta name="color-scheme" content="light dark" />
<script>
  const saved = localStorage.getItem('theme');
  const dark = saved ? saved === 'dark' : matchMedia('(prefers-color-scheme: dark)').matches;
  const theme = dark ? 'dark' : 'light';
  document.documentElement.dataset.theme = theme;
  document.documentElement.style.colorScheme = theme;
</script>
```

运行时切换主题时，`data-theme` 与 `style.colorScheme` 要成对更新，避免原生控件与页面主题不一致。

**机制**：CSS 变量按「使用处」解析，组件里 `background: var(--button-bg)` 在主题切换时自动取到新值；`color-scheme` 让浏览器原生控件（滚动条、表单、默认背景）跟随明暗，避免「页面黑了、输入框还是白的」。

**边界与代价**：

- 变量继承链越长，调试越难（`--button-bg → --color-brand → --blue-600` 三层跳转）；DevTools 的 computed 面板要会看。
- 过渡动画：直接给 `background-color` 加 `transition` 会在主题切换时全站渐变，可在切换瞬间临时禁用 transition（加类或 `prefers-reduced-motion`）规避；未注册的自定义属性不可插值，需要平滑过渡时用 `@property` 注册。
- `@property` 注册的变量有类型与初始值，`inherits: false` 可阻止继承；但注册是全局的，命名要加前缀。
- 多品牌不要靠覆盖组件类，否则每加一个品牌就要改一遍组件。

### 4.4 token 与 Figma 的同步

**结论**：设计侧（Figma Variables / Tokens Studio）与代码侧（CSS 变量/TS）之间要有**唯一的交换格式与生成管线**，否则「设计改了、代码没改」是必然。当前业界通用的是 DTCG（Design Tokens Community Group）JSON 格式 + Style Dictionary 一类转换器；具体格式版本与工具能力**以官方文档为准**。

| 环节 | 做法 | 注意 |
| --- | --- | --- |
| 设计定义 | Figma Variables 的 collection/mode 对应主题/品牌 | 命名与代码 semantic token 一一对应 |
| 导出 | 导出 DTCG JSON（或 Tokens Studio 格式） | 只导出 semantic/component，不导出一次性颜色 |
| 转换 | Style Dictionary/自研脚本 → CSS 变量 + TS 类型 | CI 校验「设计 token 与代码 token 的差集」 |
| 消费 | 组件只用 semantic/component token | PR 里禁止硬编码色值（stylelint `color-no-hex` 等） |
| 回归 | 视觉回归（Playwright/Chromatic）覆盖主题矩阵 | 主题 × 品牌 × 断点的组合要抽样 |

**边界**：Figma 的变量能力、导出格式与插件生态变化快，不要把手写脚本绑死在某个 UI 细节上；token 同步是「流程问题」，工具只占三成。

### 4.5 Tailwind 的 @theme 与 token 的映射

**结论**：Tailwind v4 的 `@theme` 是「CSS 里的 token 声明」：`--color-*`、`--font-*`、`--breakpoint-*` 等命名空间会自动生成对应工具类与 CSS 变量。把 semantic token 映射进 `@theme`，就能让「工具类」和「组件 CSS」共享同一套值。

```css
@import "tailwindcss";

@theme {
  --color-brand: oklch(0.62 0.19 259);
  --color-brand-strong: oklch(0.55 0.2 259);
  --color-surface: #ffffff;
  --color-on-brand: #ffffff;
  --font-sans: "Inter", system-ui, sans-serif;
  --radius-card: 12px;
  --spacing-gutter: 1.5rem;
}

/* 类名驱动的暗色主题（官方文档示例写法；默认 dark 变体跟随 prefers-color-scheme） */
@custom-variant dark (&:where([data-theme="dark"], [data-theme="dark"] *));

/* 显式补充扫描路径（v4 自动检测之外的目录） */
@source "../packages/ui/src";

/* v4.1+：safelist 动态类，等价于旧版 tailwind.config 的 safelist */
@source inline("bg-brand");
@source inline("text-on-brand");
@source inline("border-danger");
```

**机制**：`@theme` 里的变量在 `:root` 产出同名 CSS 变量，同时注册进工具类生成器——`bg-brand` 编译为 `background-color: var(--color-brand)`。因此运行时换主题仍然有效：改 `data-theme` → `--color-brand` 变 → 工具类跟着变。

**边界与代价**：

- `@theme` 的命名空间有约定（`--color-*` 才生成颜色工具类），自定义命名不会自动生成工具类；具体命名空间以 Tailwind 官方主题文档为准。
- 不要在 `@theme` 里放「只给某个组件用」的变量，那会污染全局工具类命名空间；组件 token 放普通 `:root` 或组件作用域。
- 旧项目可用 `@config "./tailwind.config.js"` 加载 JS 配置做渐进迁移，但新 token 应直接写在 CSS 里。

---

## 5. 工程化链路：预处理器、PostCSS、Lightning CSS 与产物

### 5.1 预处理器：Sass/Less 还剩什么价值

**结论**：原生 CSS 已经补齐 Nesting、自定义属性、`@layer`、`color-mix()`、容器查询等能力，Sass 的「嵌套 + 变量」两大卖点已被取代；但 Sass 仍是**构建期编程语言**——`@use` 模块、循环、函数、mixin、数学运算、生态（老组件库）仍有价值。

| 能力 | Sass | 原生 CSS | 结论 |
| --- | --- | --- | --- |
| 嵌套 | ✅ | ✅（Baseline 2023） | 原生够用 |
| 变量 | ✅ 编译期 | ✅ 运行时（自定义属性） | 主题必须用原生 |
| 模块 | `@use`/`@forward` | `@import`（仍非模块） | Sass 仍优 |
| 循环/函数 | ✅ | ❌ | 生成大量工具类时有用 |
| mixin | ✅ | ❌ | 复杂复用仍有用 |
| 数学 | ✅ | `calc()` 有限 | 复杂计算 Sass 更方便 |
| 运行时主题 | ❌ | ✅ | 原生唯一解 |

**边界与代价**：Sass 的 `@import` 已被官方弃用、推荐 `@use`（以 Sass 官方文档为准）；Sass 变量在编译后消失，**不能用于运行时换肤**；原生 Nesting 与 Sass 的嵌套语义有细微差异（`&` 解析、声明与嵌套规则的顺序），混用时容易产生「看起来一样、编译结果不同」。Less 的现状更边缘：生态萎缩、新项目基本不再选，存量项目可保留但主题同样要迁到 CSS 变量。**什么时候不该用**：新项目、主题驱动、只用 Nesting/变量的场景——直接写原生 CSS + Lightning CSS/PostCSS 更少一层。

### 5.2 PostCSS：插件化的兼容层

**结论**：PostCSS 是「CSS AST + 插件」的转换框架，本身不做任何事；工程里最常见的三件事是**加前缀（autoprefixer）**、**用未来语法（postcss-preset-env）**、**移动端适配（px-to-viewport）**。

```js
// postcss.config.cjs
module.exports = {
  plugins: {
    'postcss-preset-env': {
      stage: 2,
      features: { 'nesting-rules': true },
    },
    autoprefixer: {}, // 读取 browserslist
    'postcss-px-to-viewport': { viewportWidth: 375 }, // 社区插件，维护状态以 npm 为准
  },
};
```

| 插件 | 作用 | 注意 |
| --- | --- | --- |
| autoprefixer | 按 browserslist 加 `-webkit-` 等前缀 | 前缀需求已大幅减少，但旧 Safari 仍需 |
| postcss-preset-env | 把 stage 特性降级为兼容语法 | 与原生 Nesting 同时开启时注意重复处理 |
| px-to-viewport | px → vw，移动端等比适配 | 与 `rem` 方案二选一；1px 边框需排除 |
| cssnano | 压缩/合并 | 与 Lightning CSS minify 二选一 |

**边界与代价**：PostCSS 插件是 JS 实现，大项目构建明显慢于 Rust 方案；插件顺序敏感（先 preset-env 再 autoprefixer，反之可能漏前缀）；`postcss-preset-env` 的 polyfill 会增加产物体积。**什么时候不该用**：已经用 Lightning CSS 做转换 + 压缩时，只保留 autoprefixer 或干脆全交给 Lightning CSS。

### 5.3 Lightning CSS：Rust 写的解析/转换/压缩一体机

**结论**：Lightning CSS 是 Rust 实现的 CSS parser/transformer/bundler/minifier，按浏览器 targets 做语法降级、前缀、压缩，并支持 CSS Modules（含未使用类 tree-shaking）。Tailwind v4 已用它做前缀与语法转换；较新版本的 Vite 也提供 `css.transformer: 'lightningcss'` 作为 PostCSS 的替代（版本要求以 Vite 文档为准）。

官方页面给出的能力与数据（厂商自述，引用时注明）：

- 「An extremely fast CSS parser, transformer, bundler, and minifier.」
- 「over 100x faster than comparable JavaScript-based tools」「minify over 2.7 million lines of code per second on a single thread」。
- 按 targets 自动降级 nesting、custom media、广色域颜色、逻辑属性、新选择器；自动加前缀。
- CSS Modules：本地化 class/id/`@keyframes`/变量，生成映射供 JS 使用，并「enables unused classes and variables to be tree-shaken」。
- Bootstrap 4 压缩基准：cssnano 155.89KB、esbuild 156.57KB、Lightning CSS 139.74KB。

```bash
npx lightningcss --bundle --minify \
  --targets ">= 0.5%, last 2 versions" \
  src/index.css -o dist/index.css
```

```ts
// Vite：用 Lightning CSS 替代 PostCSS（二者择一）
import { defineConfig } from 'vite';
import { browserslistToTargets } from 'lightningcss';
import browserslist from 'browserslist';

export default defineConfig({
  css: {
    transformer: 'lightningcss',
    lightningcss: {
      targets: browserslistToTargets(browserslist('>= 0.5%, last 2 versions')),
    },
  },
  build: { cssMinify: 'lightningcss' },
});
```

**边界与代价**：需要原生二进制（多平台安装包）；PostCSS 生态里的冷门插件没有等价物；降级结果依赖 targets 配置，配错会出现「本地正常、旧浏览器崩」；CSS Modules 的命名/导出约定与 css-loader 不完全一致，迁移要验证。**什么时候不该用**：依赖大量 PostCSS 专属插件（如自定义函数、设计稿转换）且没有替代时。

### 5.4 构建管线总览

```mermaid
flowchart LR
    A["源码<br/>*.scss / *.module.css / *.css.ts"] --> B["预处理器<br/>Sass / Less（可选）"]
    B --> C["转换层<br/>PostCSS 插件 或 Lightning CSS"]
    C --> D["模块化<br/>CSS Modules 哈希 / vanilla-extract 编译"]
    D --> E["抽取与分包<br/>MiniCssExtract / Vite cssCodeSplit"]
    E --> F["压缩<br/>cssnano / Lightning CSS minify"]
    F --> G["产物<br/>*.css + source map"]
    G --> H["关键 CSS 内联<br/>critters / beasties 类工具"]
    G --> I["分发<br/>preload / CDN / 长缓存"]
```

三个容易配错的点：

1. **顺序**：预处理器 → PostCSS/Lightning（降级/前缀）→ 压缩。先压缩再降级会破坏 source map 与语法结构。
2. **CSS Modules 与预处理器**：`*.module.scss` 需要「先 Sass 编译，再走 modules 处理」，loader 顺序写反会得到未哈希的类名。
3. **source map 链**：Sass、PostCSS、压缩每一级都要开 source map，缺一级就只能定位到中间产物。

### 5.5 CSS 抽取、code splitting 与加载顺序

**结论**：生产环境必须把 CSS 从 JS 中抽取成独立文件（webpack 的 `mini-css-extract-plugin`、Vite 的默认行为），否则样式随 JS 执行才注入，首屏白屏/FOUC；按路由/异步 chunk 分包能降低首屏 CSS，但会引入「异步 chunk 的 CSS 加载顺序」问题。

| 场景 | 行为 | 风险 | 处理 |
| --- | --- | --- | --- |
| 入口 CSS | 抽取为 `index.[hash].css`，`<link>` 引入 | 文件过大阻塞渲染 | 关键 CSS 内联 + 其余 `preload` |
| 路由级分包 | 每个异步 chunk 产出独立 CSS，进入 chunk 时加载 | 切换路由时短暂无样式 | 预取（prefetch）/骨架屏 |
| 组件库 CSS | 全量引入或按需引入 | 全量体积大；按需可能漏样式 | 按需 + 显式依赖声明 |
| 动态 import 的 CSS | 与 JS chunk 并行加载 | 顺序错乱导致覆盖关系变化 | 固定 `@layer` 顺序，不依赖加载顺序 |
| SSR | 服务端收集本次渲染用到的 CSS | 样式与 HTML 不同步 → FOUC | 框架的 CSS 收集/注入机制 |

**实践**：把「覆盖关系」建立在 `@layer` 上而不是「谁后加载」上——这是 code splitting 时代最重要的稳定性来源。异步 chunk 的加载顺序不可控，但层顺序是源码里写死的。

### 5.6 Tree-shaking、PurgeCSS 与 Tailwind 的扫描

**结论**：CSS 的 tree-shaking 比 JS 难得多：选择器是否被使用取决于运行时 DOM 与 JS 字符串。工程上的做法是**保守的静态扫描 + 显式 safelist**，而不是追求「百分百自动删除」。

| 方案 | 原理 | 能删什么 | 误删风险 |
| --- | --- | --- | --- |
| PurgeCSS | 用选择器名去源码文本里匹配 | 未被任何源文件提到的类/id/标签 | 动态拼接类名、CMS 内容、第三方注入 |
| Tailwind v4 扫描 | 自动检测源文件，只生成出现的工具类 | 未出现的工具类 | 动态类名；用 `@source` 补路径 |
| CSS Modules（Lightning CSS） | 构建期知道导出的类名 | 模块内未导出的类/变量 | 通过 `:global` 或字符串引用的类 |
| Coverage 面板 | 运行时统计规则使用率 | 只给线索，不自动删 | 未覆盖到的交互态会被误判 |

PurgeCSS 的 safelist 写法（官方 API）：

```js
new PurgeCSSPlugin({
  paths: glob.sync('src/**/*.{ts,tsx,html}'),
  safelist: {
    standard: [/^col-/, /^bg-/],   // 保留匹配的完整选择器
    deep: [/dark$/],               // 保留匹配选择器及其子选择器
  },
});
```

Tailwind v4.1 起用 `@source inline(...)` 替代旧的 `safelist` 配置，支持 brace expansion：

```css
@import "tailwindcss";
@source inline("underline");
@source inline("{hover:,}bg-red-{50,{100..900..100},950}");
@source not inline("container");
```

**边界与代价**：PurgeCSS 的正则匹配会把「注释里出现的类名」当成使用；把「拼接出来的类名」当成不存在。Tailwind 的自动检测对 monorepo、模板字符串、后端渲染的 HTML 都可能漏扫，必须显式 `@source`。**实践**：删除前跑视觉回归（主题 × 断点抽样）+ 灰度；把 safelist 当成「技术债清单」，每季度清一次。

### 5.7 关键 CSS、体积预算与 Source Map

**结论**：首屏性能的三件套是**关键 CSS 内联、非关键 CSS 延迟加载、体积预算**；Source Map 是排障基础设施，不是可选装饰。

| 手段 | 做法 | 代价 |
| --- | --- | --- |
| 关键 CSS 内联 | 提取首屏选择器，内联到 `<style>`，其余 `preload`/异步加载 | HTML 变大、缓存粒度变差、提取不准会 FOUC |
| 体积预算 | `size-limit`/bundlesize/Lighthouse CI 设阈值，超限失败 | 需要维护基线，重构时频繁调整 |
| 代码分割 | 路由级/组件级拆分 CSS | 请求数增加、加载顺序复杂 |
| Source Map | 构建产出 `.css.map`，错误监控上传 | 产物体积与构建时间增加；不要公开暴露源码 |
| 未使用 CSS 监控 | Lighthouse「Reduce unused CSS」/Coverage | 只是线索，不能直接删 |

size-limit 示例：CSS 预算。

```json
[
  { "name": "css", "path": "dist/assets/*.css", "limit": "60 kB" }
]
```

**实践**：预算按「首屏 CSS（gzip）」与「单路由增量 CSS」两个指标设，不要只卡总量；每次引入 UI 库/图标库/主题包都跑一次预算，把「体积回归」当 CI 失败处理。

---

## 6. 选型矩阵与团队落地

### 6.1 五维对照

**结论**：CSS 方案的选择由五个维度共同决定，任何单维度推荐都可能误导。先回答这五个问题，再落到 6.2 的场景表。

| 维度 | 关键问题 | 倾向方案 | 红旗信号 |
| --- | --- | --- | --- |
| 团队规模 | 是否有专职基建/设计系统？能否维护 lint 与构建链？ | <5 人：约定 + Tailwind/原生即可；5–50 人：Modules + lint + token；>50 人：分层 + ownership + 视觉回归 | 无 lint、无评审、样式文件无 owner |
| 组件库 | 是否对外分发？使用方能否覆盖样式？ | 对外：零运行时（Modules/vanilla-extract）+ CSS 变量定制；内部：Modules/Tailwind | 组件库底层用运行时 CSS-in-JS |
| 设计系统 | token 是否有三层？是否与 Figma 同步？ | token 三层 + `@theme`/CSS 变量 + 文档站 | 色值硬编码、组件各自维护色板 |
| SSR/RSC | 是否流式渲染？是否有首屏 CSS 预算？ | 构建期产出 CSS（Modules/Tailwind/zero-runtime）；避免运行时注入 | 首屏 FOUC、样式在 hydration 后才出现 |
| 微前端 | 是否有多个技术栈/团队共存？隔离要求多强？ | 前缀 + Modules；强隔离用 Shadow DOM；最后 iframe | 全局 reset、UI 库多版本、z-index 战争 |

### 6.2 场景推荐与明确立场

| 场景 | 推荐 | 理由 | 不该做什么 |
| --- | --- | --- | --- |
| 对外组件库/设计系统 | **token + CSS Modules 或 vanilla-extract** | 零运行时、类型安全、使用方可用 CSS 变量覆盖 | 不要把运行时 CSS-in-JS 作为底层 |
| 中后台业务（React + SSR） | **CSS Modules + token + Tailwind 工具类** | 隔离稳、SSR 简单、工具类管布局 | 不要全局 BEM 裸奔、不要运行时 CSS-in-JS |
| C 端营销/内容页 | **Tailwind + 少量组件 CSS** | 产出小、迭代快、设计一致 | 不要为每个 section 起语义类名 |
| 高度动态主题/白标 | **CSS 变量 + 编译期方案** | 运行时只换属性，不重跑 JS | 不要把主题值写进 Sass 变量 |
| 微前端 | **命名空间 + Modules；必要时 Shadow DOM** | 成本可控、渐进增强 | 不要依赖 qiankun 实验性 scoped 作为唯一方案 |
| 小团队 MVP | **原生 CSS + @layer + 少量 utility** | 零构建负担 | 不要为了「架构」上全套工具链 |
| 存量 BEM 大项目 | **先加 lint + @layer，再逐步 Modules 化** | 渐进迁移、风险可控 | 不要一次性重写 |

三条明确立场：

1. **组件库/设计系统优先 token + CSS Modules 或 vanilla-extract**：分发物零运行时、样式可静态提取、使用方通过 CSS 变量/`className` 定制；运行时 CSS-in-JS 会把成本和限制转嫁给所有使用方。
2. **业务页可以用 Tailwind，但必须「组件封装 + token 化 + 禁 arbitrary 泛滥」**：Tailwind 的收益来自「不再命名」和「产物只含有用类」，没有封装与 token 就会变成「一屏 200 个类 + 硬编码色值」。
3. **不建议新项目裸用全局 BEM 且无 lint**：BEM 只是命名约定，没有强制力；至少配 stylelint（命名 + 特异性）、`@layer` 顺序、视觉回归。CSS-in-JS 运行时方案在 SSR/流式场景的成本（抽取、注入、hydration、包体积）必须在选型时明说。

### 6.3 「你们项目怎么管 CSS」的四段式答法

面试问「你们项目 CSS 怎么组织」，用「背景 → 方案 → 权衡 → 结果」四段，每段给一个可验证的细节：

> **背景**：中后台 3 条产品线、约 20 名前端，共用一套组件库；之前是全局 BEM + Sass，换主题要重新构建，样式冲突工单每月十几张。
> **方案**：① 分层——`@layer reset/base/layout/components/utilities` 固定顺序；② token——primitive/semantic/component 三层，主题只换 `data-theme`；③ 组件——CSS Modules，组件样式与组件同目录；④ 工具类——Tailwind 只用于布局与间距，颜色/圆角必须走 token。
> **权衡**：没有上运行时 CSS-in-JS——SSR 流式下样式抽取与 hydration 成本高，且组件库要对外分发；Tailwind 没有全量铺开——复杂视觉组件仍写 CSS Modules，避免类名爆炸。
> **结果**：主题切换从「重新构建」变成「切属性即时生效」；样式冲突工单下降；首屏 CSS 从 180KB 降到 90KB（示例数字，按项目替换）；CI 加了 stylelint 与 CSS 体积预算，回归由视觉测试兜底。

### 6.4 存量项目迁移路线

| 阶段 | 动作 | 验收信号 |
| --- | --- | --- |
| 0 体检 | Coverage/Lighthouse 统计未使用 CSS；统计特异性分布；列出全局 reset/变量 | 有一张「样式债务地图」 |
| 1 上护栏 | stylelint（命名/特异性/`!important`）；`@layer` 包住 reset/base | 新代码不再增加债务 |
| 2 抽 token | 把硬编码色值/间距收敛到 semantic token；主题改 `data-theme` | 换主题不再改组件 |
| 3 新代码 | 新组件用 CSS Modules/vanilla-extract；工具类只做布局 | 新组件无全局类名 |
| 4 存量迁移 | 按页面/组件迁移，先包 `@layer components` 隔离 | 每次迁移有视觉回归 |
| 5 删除 | 用 Coverage + 依赖图删死代码；清 safelist | CSS 体积持续下降 |

---

## 7. 边界与反模式

**结论**：下面八种反模式覆盖了真实项目里大多数 CSS 事故。共同点是「用局部手段解决结构问题」——加 `!important`、加选择器、加类名，而不是改分层/隔离/令牌。

| # | 反模式 | 症状 | 根因 | 替代 |
| --- | --- | --- | --- | --- |
| 1 | `!important` 泛滥 | 越写越多，最后互相压制 | 特异性失控、第三方覆盖无策略 | `@layer` 定顺序；组件根类限定；只在 utilities 层允许 |
| 2 | 深层选择器 | `.page .content .list .item span` | 与 DOM 耦合、想「精准命中」 | 组件根类 + 单层 BEM/Modules；`@scope` 限定子树 |
| 3 | 全局 reset 副作用 | 引入后按钮/表单/标题全变 | reset 未分层、范围过大 | `@layer reset` + 现代 reset；业务基线放 base 层 |
| 4 | Tailwind 类名爆炸 | 一屏几十个类，review 不可读 | 没有组件封装、arbitrary value 滥用 | 封装 Button/Card；token 化；复杂样式回 CSS |
| 5 | Modules 动态拼接 | ``styles[`btn-${size}`]`` 得到 undefined | 构建期无法枚举、类名不存在 | 显式映射表 / `styleVariants` / CSS 变量 |
| 6 | CSS-in-JS 体积/闪烁 | 首屏无样式、hydration 后跳变 | 未做 SSR 抽取/流式注入 | 抽取 + 框架钩子；静态部分迁编译期方案 |
| 7 | `@layer` 与第三方耦合 | 升级 UI 库后覆盖失效 | 第三方未分层，压过所有分层样式 | `@import ... layer(vendor)`；锁版本 + 视觉回归 |
| 8 | PurgeCSS 误删动态类 | 线上某些状态样式消失 | 静态扫描看不到拼接类名 | safelist / `@source inline()` / 完整类名映射 |

逐条补三个最容易被追问的边界：

- **`!important` 不是绝对禁止**：Utilities 层的 `!important` 是设计的一部分（保证「工具类永远能覆盖」）；真正的问题是「组件层用 `!important` 互相打架」。判断标准：`!important` 是否集中在可枚举的 utilities 层。
- **`@layer` 不是银弹**：它只治理「层内/层间」的顺序，不治理「层内选择器特异性」；且**未分层样式优先**这条规则会让「第三方库没分层」成为最大变量。引入第三方 CSS 时先问：它是否支持 `layer()` 导入？
- **CSS Modules 不是「自动隔离一切」**：`@font-face`、`@property`、`:root` 变量与 `@layer` 名仍全局；`@keyframes` 默认随模块本地化，只有写进 `:global` 或工具配置关闭时才全局。隔离的边界要在团队规范里写清楚。

---

## 8. 高频追问集

**Q1：BEM 的 Block/Element/Modifier 怎么划分？Element 能不能嵌套？**
期望答案：Block 是独立可复用的组件（能单独放到任何页面）；Element 是 Block 的组成部分，只在 Block 内有意义；Modifier 是同一 Block/Element 的变体，必须与基础类同用、只覆盖差异。Element **只有一级**：`card__header__title` 是误用，应拆成 `card__title` 或把 header 抽成独立 Block。常见误用还有：Modifier 单用、用后代选择器 `.card h3`、把页面上下文写进 Block 名、`js-` 钩子与样式类混用。

**Q2：CSS Modules 的 `composes` 和 Sass 的 `@extend` 有什么区别？**
期望答案：`composes` 让元素**同时拿到多个类名**（HTML 上是 `class="base primary"`），不复制声明、不合并选择器，可以跨文件组合，语义是「组合」；`@extend` 在编译期把选择器**合并进同一条规则**，会改变选择器列表、容易产生意外的全局组合，且跨 media/跨文件有限制。`composes` 只能组合类（不能组合 id/标签），且必须写在本地类规则里；`@extend` 作用于选择器。两者都不产生运行时成本，但 `composes` 的可预测性更好。

**Q3：为什么说 CSS-in-JS 在 SSR/流式渲染下「贵」？**
期望答案：样式在运行时生成，SSR 必须「收集—去重—插入 head」；流式渲染下每个 Suspense 边界可能在 HTML 已流出后才渲染，样式要随 chunk 插入（需要框架钩子，如 `useServerInsertedHTML`），否则 FOUC；hydration 时服务端/客户端哈希必须一致，否则重复注入或闪烁；RSC 下只能在客户端组件使用，运行时进 client bundle；再加包体积（约 10–15KB gzip）与序列化开销。静态/低频样式应迁到 CSS Modules 或零运行时方案。

**Q4：Tailwind 类名爆炸怎么维护？为什么不用 inline style？**
期望答案：用组件封装重复组合（Button/Card 内部固定类）、变体工具（cva/`styleVariants`）、token 化（颜色/间距只走 `@theme`）、限制 arbitrary value；复杂视觉组件回到 CSS Modules。inline style 不能表达伪类、媒体查询、`@layer`、复用与缓存，且优先级最高、难以覆盖；Tailwind 产物是构建期生成的静态 CSS，支持 hover/focus/响应式/暗色，且只含有用类。

**Q5：`@layer` 怎么覆盖第三方库？坑在哪？**
期望答案：用 `@import url('lib.css') layer(vendor);` 把第三方放进低优先级层，自己的层声明在后面；**未分层样式优先于所有分层样式**（normal 声明），所以第三方若未分层，会压过你的分层样式——这是最大的坑；`!important` 会反转顺序（分层 important 优先于未分层，且越早的层越优先）；库升级新增的选择器可能改变层内覆盖关系，需要视觉回归。

**Q6：微前端样式隔离怎么选？qiankun 的两种方案差别在哪？**
期望答案：先做命名空间 + CSS Modules + reset 分层；冲突严重再上 Shadow DOM。qiankun 的 `strictStyleIsolation` 把容器变成 Shadow DOM，隔离强但弹层/字体/主题/事件成本高；`experimentalStyleIsolation` 给选择器加 `div[data-qiankun-<name>]` 前缀，接入快但 `@keyframes`/`@font-face`/`@import`/`@page` 不改写，且是实验特性。iframe 隔离最彻底但通信/路由/性能成本最高，只用于完全异构场景。

**Q7：token 三层怎么落地？暗色主题怎么做到不闪？**
期望答案：primitive 只描述值（色板/间距），semantic 表达意图（`--color-bg`/`--color-text`），component 只引用 semantic；组件只消费 semantic/component，禁止直接用 primitive。主题在 `:root[data-theme]` 覆盖 semantic 变量，配合 `color-scheme` 让原生控件跟随；首屏在 `<head>` 里用内联脚本读 localStorage/`prefers-color-scheme` 并设置 `data-theme`，避免样式加载后才切换导致白闪；需要动画/类型校验的变量用 `@property` 注册。

**Q8：怎么检测和删除无用 CSS？PurgeCSS 为什么会误删？**
期望答案：先用 Coverage/Lighthouse 找线索，再结合构建依赖图与组件目录判断；PurgeCSS 基于「选择器名在源码文本中出现」匹配，动态拼接类名、CMS 富文本、第三方脚本注入的类、注释里的类名都会误判——用 safelist（PurgeCSS）、`@source inline()`（Tailwind v4.1+）或显式完整类名映射；删除前跑视觉回归 + 灰度，safelist 定期清理。

**Q9：新项目还需要 Sass 吗？**
期望答案：看需求。原生 Nesting、自定义属性、`@layer` 已覆盖「嵌套 + 变量 + 分层」；Sass 仍胜在 `@use` 模块、循环/函数/mixin、复杂数学与老组件库生态。但**主题必须用 CSS 变量**（Sass 变量编译期固定，不能运行时换肤）；如果只用 Nesting/变量，可以不上 Sass，交给 Lightning CSS/PostCSS 做降级。混用时要理解原生 Nesting 与 Sass 嵌套的语义差异。

**Q10：CSS 架构怎么在团队里真正落地？**
期望答案：四件事——① 约定可执行化（stylelint 命名/特异性/`!important`、CI 阻断）；② 分层与 token 写进脚手架/模板，新代码默认正确；③ 度量（首屏 CSS 预算、未使用 CSS、主题覆盖率、样式缺陷工单）；④ 评审与 ownership（组件样式跟组件走，全局层有 owner）。工具只占三成，剩下是流程与度量。

---

## 9. 参考资料

**规范与 MDN（机制与兼容性）**

- MDN · `@layer`（层叠层、未分层优先、`!important` 反转）：<https://developer.mozilla.org/en-US/docs/Web/CSS/@layer>
- MDN · Specificity（特异性计算与 `:where` 零特异性）：<https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity>
- MDN · `@scope`（scope root/limit、proximity、Baseline 2026-03）：<https://developer.mozilla.org/en-US/docs/Web/CSS/@scope>
- MDN · `::part()`（part/exportparts、Baseline 2020-07 广泛可用）：<https://developer.mozilla.org/en-US/docs/Web/CSS/::part>
- MDN · `::slotted()`：<https://developer.mozilla.org/en-US/docs/Web/CSS/::slotted>
- MDN · Using shadow DOM：<https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM>
- CSS Cascading and Inheritance Level 5（`@layer` 规范）：<https://drafts.csswg.org/css-cascade-5/#layering>
- CSS Cascading and Inheritance Level 6（`@scope` 规范）：<https://drafts.csswg.org/css-cascade-6/#scoped-styles>
- CSS Nesting Module Level 1：<https://drafts.csswg.org/css-nesting-1/>
- CSS Shadow Parts（`::part`/`exportparts`）：<https://drafts.csswg.org/css-shadow-parts/>

**方法论与工具官方文档**

- Tailwind CSS v4.0 发布公告（2025-01-22，CSS-first、`@theme`、Lightning CSS）：<https://tailwindcss.com/blog/tailwindcss-v4>
- Tailwind CSS v4.1 发布公告（2025-04-03，`@source inline()` safelist）：<https://tailwindcss.com/blog/tailwindcss-v4-1>
- Tailwind · Theme variables：<https://tailwindcss.com/docs/theme>
- Tailwind · Detecting classes in source files（`@source`）：<https://tailwindcss.com/docs/detecting-classes-in-source-files>
- Lightning CSS（Rust parser/transformer/minifier、targets、CSS Modules）：<https://lightningcss.dev/>
- vanilla-extract（zero-runtime、`.css.ts`、主题 contract）：<https://vanilla-extract.style/>
- CSS Modules 规范与文档：<https://github.com/css-modules/css-modules>
- CSS Modules · Composition：<https://github.com/css-modules/css-modules/blob/master/docs/composition.md>
- stylelint · Rules（`selector-class-pattern`、`selector-max-specificity` 等）：<https://stylelint.io/user-guide/rules/>
- qiankun · API（`strictStyleIsolation`/`experimentalStyleIsolation`）：<https://umijs.github.io/qiankun/api/>
- qiankun 官网（3.0 RC 与 2.x latest 说明）：<https://www.qiankunjs.com/zh-CN/>
- Sass · `@use` 与 `@import` 弃用（以官方文档为准）：<https://sass-lang.com/documentation/at-rules/use/>
- PostCSS：<https://postcss.org/>；Autoprefixer：<https://github.com/postcss/autoprefixer>
- PurgeCSS · safelist：<https://purgecss.com/configuration.html>
- Design Tokens Community Group：<https://www.designtokens.org/>
- Vite · CSS（`css.transformer`、CSS Modules）：<https://vite.dev/guide/features#css>
- webpack · css-loader modules：<https://webpack.js.org/loaders/css-loader/#modules>
- mini-css-extract-plugin：<https://webpack.js.org/plugins/mini-css-extract-plugin/>

**兄弟专题**

[层叠、优先级、继承与 CSS 变量](cascade-specificity-and-custom-properties.md)、[现代选择器、Nesting 与 @scope](modern-selectors-and-nesting.md)、[渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)、[颜色、字体与视觉效果](colors-typography-and-visuals.md)

---

## 附：一页速记

**问题域**
1. CSS 五缺口：全局命名空间、层叠/优先级、无模块系统、死代码不可判定、协作无边界；自定义属性/`@keyframes`/`@layer` 名也是全局。
2. 四目标：隔离、复用、可预测、可删除——方案是取舍，不是信仰。

**方法论**
3. OOCSS 补复用（结构/皮肤分离）；SMACSS 补组织（五类 + 前缀）；BEM 补命名（`block__element--modifier`，element 只有一级，modifier 必须与基础类同用）；ITCSS 补顺序（七层倒三角）；Utility-first 取消命名。
4. BEM 不提供隔离；必须配 stylelint（`selector-class-pattern`、`selector-max-specificity`、`declaration-no-important`）。
5. 现实做法：`@layer reset/base/layout/components/utilities` + 组件 Modules/BEM + utility 收口 + token。

**隔离**
6. CSS Modules：构建期哈希 class/id/动画名，`composes` 输出多个类名而非复制声明，`:global` 逃逸；动态拼接要用显式映射。
7. 运行时 CSS-in-JS：能力最强、账最重（包体 ~10–15KB、序列化、SSR 抽取、流式注入、hydration 一致、CSP nonce）。
8. 零运行时（vanilla-extract/Linaria/StyleX）：构建期编译，运行时为 0；代价是构建插件耦合、动态值受限。
9. Shadow DOM：浏览器级边界，继承属性与 CSS 变量可穿透；`::part` 白名单、`::slotted` 只选顶层、嵌套用 `exportparts`；弹层/表单/a11y 有成本。
10. `@layer` 管顺序（未分层优先、`!important` 反转）；`:where` 清零；`@scope` 管子树 + proximity（Baseline 2026-03），但不是隔离。
11. 微前端：前缀 + Modules 优先；qiankun strict=Shadow DOM、experimental=选择器前缀（`@keyframes`/`@font-face`/`@import` 不改写）；iframe 最后。

**Token**
12. 三层单向：primitive → semantic → component；业务禁止直接用 primitive。
13. 运行时主题必须 CSS 变量；Sass 变量编译期固定；`@theme` 把 token 映射成工具类 + CSS 变量。
14. 暗色不闪：head 内联脚本设 `data-theme` + `color-scheme`；`@property` 管类型/动画。

**工程化**
15. Sass 仍胜在模块/循环/mixin，但 Nesting/变量已有原生替代；`@import` 已弃用。
16. PostCSS 管前缀/未来语法/px 适配；Lightning CSS 一体化（Rust、targets 降级、CSS Modules tree-shaking），Tailwind v4 用它做前缀与转换。
17. 管线：预处理 → 转换 → Modules → 抽取/分包 → 压缩 → 关键 CSS 内联；覆盖关系靠 `@layer` 而非加载顺序。
18. 删 CSS 靠「静态扫描 + safelist」：PurgeCSS 会误删拼接类；Tailwind v4.1+ 用 `@source inline()`。
19. 预算按「首屏 gzip」「单路由增量」两个指标卡 CI；source map 每级都要开。

**一句话**
> CSS 架构的本质，是在「全局 + 层叠」这门语言里人为造出边界：命名是第一层边界，构建期哈希是第二层，Shadow DOM 是第三层；token 则让所有边界共享同一套视觉真相——边界越硬，主题与弹层的成本越高，选型就是为你的场景挑一个付得起的边界。
