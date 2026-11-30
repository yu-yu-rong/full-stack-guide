# 可访问性与 ARIA：让所有人都能用

> 一句话概括：可访问性（a11y）不是"给残障用户的公益插件"，而是"让任何人在任何条件下都能操作你的页面"的工程质量问题——**浏览器把 DOM 翻译成可访问性树，读屏器读的是这棵树而不是像素**；语义 HTML 免费提供一切，ARIA 只负责补语义的缺口，本文把这条翻译链、经典翻车案例（`div onClick`）、ARIA 规则与工程化测试讲透。

预计阅读时间：大约 75 分钟

所属主题：[HTML 常见面试题总结](summary.md)

**版本基线**：本文以 WHATWG HTML Living Standard、**WAI-ARIA 1.2**（2023-06-06 W3C Recommendation，规范锚点用章节/属性名标注）与 **WCAG 2.2**（2023-10 W3C Recommendation，成功准则用编号标注）为基线；WAI-ARIA 1.3 仍为草案（2024-01 首个公开工作草案，新增 `suggestion`/`comment`/`mark` 等 role），涉及处单独注明。浏览器与读屏器行为以 2025~2026 稳定实现为准（Chrome/Safari/Firefox + VoiceOver/NVDA），兼容差异单独说明；核验锚点用规范章节、MDN 与 W3C WAI 官方指南。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.3、2.2~2.3、3、4.1、5.1~5.2、8.1 | 什么是 a11y、可访问对象四件套、`div` vs `button`、`alt` 决策树、`tabindex`、对比度数字 |
| 中级（1~3 年） | 2、4、5、6、7.1~7.3、9.1 | 可访问性树的形成、skip link、ARIA 三类与使用规则、`aria-live`、键盘走查清单 |
| 高级（3 年+） | 2.1、5.3~5.5、6.2~6.4、7.4~7.5、8.2~8.3、9 | 焦点管理细节、SPA 路由播报、modal 焦点循环与 `inert`、自动化工具覆盖面 |
| 选型/资深 | 1.1~1.2、6.1、6.3、7.5、9.2~9.4 | 合规语境（ADA/EAA）、第一规则与规则清单、工程化分层测试策略 |

目录：

1. a11y 的定位：为什么值得做
2. 机制基础：浏览器怎么让读屏器"读懂"页面
3. 经典案例：`div onClick` vs `button`
4. 文本替代：`alt` 的决策树
5. 键盘可达性：Tab 顺序、tabindex 与焦点管理
6. ARIA 体系：role、state、property 三类
7. 动态内容与 SPA：live region、路由切换与 modal
8. 视觉之外：对比度、颜色与动效
9. 测试与工程化：走查、自动化与 CI
10. 高频追问集
11. 参考资料

---

## 1. a11y 的定位：为什么值得做

### 1.1 商业与合规语境

**结论**：a11y 已经从"加分项"变成"准入项"——欧美主要市场的合规要求都指向 **WCAG 2.1/2.2 AA** 这一套技术标准，不做不是"不够友好"，而是可能违法。

| 法域 | 依据 | 与 Web 的关系 | 工程上的落点 |
| --- | --- | --- | --- |
| 美国 | ADA（Americans with Disabilities Act）Title III | 法条本身没写技术标准，但判例大量引用 WCAG 作为"合理便利"的衡量（Domino's 案等）；电商网站被诉是常态 | 以 WCAG 2.1/2.2 AA 自查 |
| 欧盟 | 欧洲无障碍法案 EAA（European Accessibility Act，指令 (EU) 2019/882） | **2025 年 6 月 28 日起**适用于新投放市场的产品与服务，明确覆盖电子商务网站；技术上对应 EN 301 549（引用 WCAG） | 同上，且覆盖范围比 ADA 更明确 |
| 中国 | GB/T 37668-2019《信息技术 互联网内容无障碍可访问性技术要求与测试方法》 | 国家标准，政务与公共服务场景优先落地 | 同样以 WCAG 思路组织 |

规模面的一组数据（自动扫描，注明局限）：WebAIM Million 2025 报告对全球流量前 100 万个首页做自动检测，**94.8% 存在可检测的 WCAG 失败，平均每页 51 个错误**；其中六类错误（低对比度文本、缺 `alt`、空链接、缺表单 label、空按钮、缺文档语言声明）连续多年占检出错误的约 96%（来源：WebAIM Million 2025）。换句话说：绝大多数网站连"机器都能发现"的问题都没修完。

**边界与代价**：合规是"及格线"而非目标——通过自动扫描不等于可用（见 9.2 的覆盖面数据）；反过来，把 a11y 做在架构层（语义、焦点、命名），比事后按法条打补丁便宜一个数量级。

### 1.2 POUR 原则：WCAG 的组织骨架

**结论**：WCAG 全部成功准则（SC，Success Criteria）挂在 **POUR** 四条原则下，这是面试里最快讲清"无障碍都检查什么"的框架。

| 原则 | 含义 | 典型 SC |
| --- | --- | --- |
| **P**erceivable 可感知 | 信息能被感官接收到（看不见的能听到） | 1.1 文本替代、1.4.3 对比度 |
| **O**perable 可操作 | 界面能被操作（只用键盘、无闪烁） | 2.1.1 键盘、2.1.2 无键盘陷阱、2.4.3 焦点顺序 |
| **U**nderstandable 可理解 | 内容与操作方式可理解 | 3.3.2 标签或说明、3.3.3 错误建议 |
| **R**obust 健壮 | 内容能被各种用户代理（含辅助技术）可靠解析 | 4.1.2 Name/Role/Value（ARIA 的用武之地） |

层级结构：**原则 → 指南 → 成功准则**，每个 SC 有 A/AA/AAA 三个合格等级；合规语境几乎都锚定 **AA**。

### 1.3 场景化无障碍：临时性障碍与 Situational Disability

**结论**：a11y 的收益面远大于"残障用户"——按 Microsoft Inclusive Design 的分类，障碍分**永久性**（permanent，如失明）、**临时性**（temporary，如手臂骨折、白内障术后）与**场景性**（situational，如强光下看不清屏幕、单手持机抱娃、地铁里没戴耳机）。同一项设计同时服务三类人。

| 功能 | 永久性受益者 | 场景性受益者 |
| --- | --- | --- |
| 键盘可达 | 运动障碍用户 | 触控板坏了的你、外接键盘办公的你 |
| 字幕（caption） | 听障用户 | 没耳机的地铁乘客 |
| 高对比度 | 低视力用户 | 强光下看手机的你 |
| 大触控目标 | 震颤用户 | 走路单手持机的你 |
| `prefers-reduced-motion` 响应（见 8.3） | 前庭障碍患者 | 晕车的你 |

**追问：面试里怎么一句话定位 a11y？** 期望答案：a11y 是让页面在"任何感官、任何输入设备、任何环境"下都可用的工程质量维度；POUR 四原则是检查框架，WCAG AA 是合规锚点，语义 HTML 是最低成本的最大头。

---

## 2. 机制基础：浏览器怎么让读屏器"读懂"页面

### 2.1 可访问性树（Accessibility Tree）的形成

**结论**：读屏器不读 DOM 也不读像素，它读的是浏览器从 DOM **派生**出来的**可访问性树**——每个节点是可访问对象（accessible object），携带 name/role/state/description 等信息，经平台无障碍 API 交给辅助技术。

```mermaid
flowchart LR
    DOM["DOM 树<br/>（HTML 解析结果）"] --> Compute["样式计算<br/>display:none / visibility:hidden 在此决定去留"]
    Compute --> AT["可访问性树<br/>每个节点：name / role / state / description"]
    AT --> API["平台无障碍 API<br/>UIA / IAccessible2 / macOS AXAPI / AT-SPI"]
    API --> AT2["辅助技术<br/>读屏器 / 放大镜 / 语音控制 / 切换设备"]
```

**机制**：映射规则由两份规范定义——**Core-AAM**（Core Accessibility API Mappings，定义 role/state/property 如何映射到各平台 API）与 **HTML-AAM**（HTML Accessibility API Mappings，定义 HTML 元素如何映射），可访问名的计算由 **AccName**（Accessible Name and Description Computation）规范定义（均为 WAI-ARIA 套件的一部分，见参考资料）。两个工程上重要的行为：

- **按需构建**：完整可访问性树只在辅助技术激活（或开发者工具开启）时才被浏览器完整维护——平时不建是为了省内存与计算。这也是为什么"页面平时看起来没问题"和"读屏器下没问题"是两回事。
- **可见性过滤**：`display: none` 的元素根本不进树；`visibility: hidden` 同样从树里移除且不可聚焦；`opacity: 0`、屏幕外定位、`clip` 剪裁则**仍在树里**（所以有专门的 sr-only 技巧，见 5.4）。

**边界与代价**：可访问性树是**派生物**——DOM 语义坏了，树就跟着坏，ARIA 只能在树上"贴标签"补救（这是第 6 章第一规则的机制根源）；浏览器实现差异真实存在（同一标记在不同浏览器/读屏器组合下播报措辞不同），所以最终验收要真机测（见 9.3）。

### 2.2 可访问对象四件套：name / role / state / value

**结论**：可访问性树上的每个交互元素，读屏器播报的就是这四样（外加可选的 description）：**"叫什么（name）、是什么（role）、当前怎样（state）、值是多少（value）"**。WCAG 4.1.2（Name, Role, Value）要求这些信息**程序化可确定**——这是动态组件最容易翻车的 SC。

| 构件 | 回答的问题 | 来源举例 | 播报效果 |
| --- | --- | --- | --- |
| name 可访问名 | 这是"什么按钮" | 内容文本、`alt`、`<label>`、`aria-label`/`aria-labelledby` | 「搜索，按钮」 |
| role 角色 | 这是"什么东西" | 原生元素隐式 role（见 2.3）或 `role` 属性 | 「按钮」「复选框」 |
| state 状态 | 现在是什么状态 | `checked`/`disabled`/`expanded`、`aria-expanded` 等 | 「展开，已按下」 |
| value 值 | 值是多少 | 输入框内容、`aria-valuenow`（slider 等） | 「50，滑块」 |

**机制**：name 的计算有明确的优先级链（AccName 规范）：`aria-labelledby` > `aria-label` > 内容文本 > `alt`/`title` 等兜底——**可见文本方案（label/内容）优先于 aria-label**，这解释了 6.5 和高频追问 Q3 的全部结论。

### 2.3 语义元素自带隐式 role

**结论**：语义 HTML 元素**免费自带** role/state/name——`<button>` 不写任何 ARIA，读屏器照样播报"按钮"；语义化标签是 a11y 的地基，ARIA 是给缺口打补丁的（地基部分详见 [文档结构与语义化](document-structure-and-semantics.md)）。

| 元素 | 隐式 role（HTML-AAM） | 附带能力 |
| --- | --- | --- |
| `<button>` | `button` | 可聚焦、Enter/Space 激活、`disabled` |
| `<a href="…">` | `link` | 可聚焦、Enter 激活；**无 `href` 的 `<a>` 是 generic，不可聚焦** |
| `<h1>`~`<h6>` | `heading`（含 level） | 读屏器按标题快速导航（快捷键跳标题） |
| `<ul>` / `<ol>` → `<li>` | `list` → `listitem` | 读屏器播报"列表，N 项" |
| `<nav>` / `<main>` / `<aside>` | `navigation` / `main` / `complementary` | landmark 快速跳转 |
| `<header>` / `<footer>`（文档级） | `banner` / `contentinfo` | **仅在最外层**；嵌套在 `<section>` 等内部时退化为 generic |
| `<section>` / `<form>` | `region` / `form` | **有可访问名时才成立**；无名时是 generic——给它们加 `aria-labelledby`/`aria-label` 是少数"给容器命名"的正确场景 |
| `<input type="checkbox">` / `type="radio"` | `checkbox` / `radio` | Space 切换、`checked` 状态、label 关联 |
| `<input type="text">`、`<textarea>` | `textbox` | 可聚焦、内容即 value |
| `<select>` | `combobox`（多选为 `listbox`） | 方向键导航、展开收起 |
| `<img alt="…">` / `<img alt="">` | `img` / `presentation` | `alt=""` 明确表示装饰图，直接跳过（见 4.1） |
| `<dialog>` | `dialog` | 焦点管理、Esc 语义（配合 `inert`，见 7.5） |
| `<output>` | `status`（隐式 live region） | 内容变化会被礼貌播报（见 7.2） |
| `<progress>` / `<meter>` | `progressbar` / `meter` | 自带 value |
| `<table>` / `<th>` / `<td>` | `table` / `columnheader`（或 `rowheader`）/ `cell` | 读屏器播报表头与行列关系 |

**边界与代价**：隐式映射在浏览器/读屏器组合间偶有措辞差异，但上表是 HTML-AAM 的规范映射，各端稳定支持；真正的坑在于**覆盖隐式语义**——`role="presentation"` 会抹掉元素自带的全部语义（连 `role=button` 都能抹掉），这是第四条 ARIA 规则（6.3）针对的对象。

**追问：为什么说"语义化 HTML 是最大的无障碍投资"？** 期望答案：语义元素一次性免费拿到 role+键盘行为+可访问名，覆盖 POUR 大部分检查点；`div` 方案每一项都要手工补，且容易漏——第一规则（6.2）正是这条的规范表述。

---

## 3. 经典案例：`div onClick` vs `button`

### 3.1 三重缺失

**结论**：`<div onclick="…">删除</div>` 相对一个原生 `<button>`，缺三样东西——**键盘激活（Enter/Space）、焦点可达（进不了 Tab 链）、role 语义（读屏器不知道这是按钮）**。鼠标用户看不出来，键盘与读屏器用户面对的是一个"听得到文字、无法操作"的死控件。

```html
<!-- ❌ 反例：三重缺失 -->
<div class="btn" onclick="removeItem()">删除</div>
<!-- 1. 键盘：div 不响应 Enter/Space；2. 焦点：不在 Tab 链上，Tab 直接跳过；
     3. 语义：隐式 role 是 generic，读屏器只念出「删除」两个字，不知道是控件 -->
```

| 缺失 | 具体表现 | 对应 WCAG SC |
| --- | --- | --- |
| 键盘激活 | Enter/Space 无效；读屏器的"激活当前元素"手势也失效 | 2.1.1 Keyboard |
| 焦点可达 | Tab 跳过它；`document.activeElement` 永远不是它 | 2.4.3 Focus Order |
| role 语义 | 播报为普通文本，无"按钮"提示、无 `disabled`/`pressed` 状态位 | 4.1.2 Name, Role, Value |

```html
<!-- ✅ 修复方案 A（唯一正解）：原生元素 -->
<button type="button" onclick="removeItem()">删除</button>
<!-- Enter/Space 激活、Tab 可达、role=button、disabled 支持、可访问名自动取自文本，全免费 -->
```

```html
<!-- ⚠️ 修复方案 B：div 保留时的完整手工补丁（面试要能写全） -->
<div class="btn" role="button" tabindex="0"
     onclick="removeItem()"
     onkeydown="if (event.key === 'Enter' || event.key === ' ') { event.preventDefault(); removeItem(); }">
  删除
</div>
```

**机制**：方案 B 三行补丁分别对应三重缺失——`role="button"` 补语义、`tabindex="0"` 补焦点、`onkeydown` 补键盘。第三条 ARIA 规则（Using ARIA 注记原文）明确要求：`role=button` 的元素**必须同时能用 Enter（Windows）/Return（macOS）和 Space 激活**，两者缺一不可。

**边界与代价**（为什么方案 B 仍不如 A）：

- `<button>` 的 `disabled` 属性禁用后**自动移出 Tab 链并屏蔽事件**；`div role=button` 要手工实现全部禁用逻辑，还容易做出"焦点还在但点了没反应"的半残状态。
- `<button>` 在表单里默认 `type="submit"`；div 方案没有这层表单集成。
- 读屏器在触屏上的激活手势对原生控件支持最好；`role=button` 的 div 在部分浏览器/读屏器组合下需要额外处理。
- Space 键默认会滚动页面，`event.preventDefault()` 忘了写就是新 bug。

**实践**：code review 见到 `div role="button" tabindex="0"` 就问一句"为什么不用 `<button>`"——Using ARIA 注记的原话是"It is **much better** and easier to Just use a (native HTML) button"。

### 3.2 什么时候确实要用 role

**结论**：role 不是给你"把 div 变按钮"用的，是给 **HTML 没有的控件**用的——自绘的 tab、tree、slider、combobox、menubar 等。这时 ARIA 是唯一手段，代价是键盘行为与状态管理全部自理。

```html
<!-- 自绘 Tabs：role 是必需的（HTML 没有 tabs 控件），键盘交互按 APG Tabs 模式实现 -->
<div role="tablist" aria-label="订单详情">
  <button role="tab" aria-selected="true" aria-controls="panel-summary" id="tab-summary">概要</button>
  <button role="tab" aria-selected="false" aria-controls="panel-log" id="tab-log" tabindex="-1">日志</button>
</div>
<div role="tabpanel" id="panel-summary" aria-labelledby="tab-summary">…</div>
```

两个规范细节：

- **容器语义与内容语义分层**（Using ARIA 第二规则的原例）：标题要当 tab 用，不要写 `<h2 role="tab">`（改变了标题的语义，读屏器标题导航里丢失这项），而应写 `<div role="tab"><h2>标题文本</h2></div>`。
- 复合控件（tablist/tree/listbox）内部用 **roving tabindex** 管理 Tab 与方向键的两层导航：Tab 到当前选中项，方向键在项间移动，`tabindex="0"` 只给当前项、其余 `tabindex="-1"`（APG Patterns 的标准做法）。

**追问：`role="button"` 加上 `tabindex="0"` 是不是就等价于 `<button>` 了？** 期望答案：不是。键盘激活要自己写且必须 Enter+Space 都支持；`disabled`、表单提交、读屏器手势兼容都要自理——这正是第一规则"能用原生就用原生"的原因。

---

## 4. 文本替代：`alt` 的决策树

### 4.1 `alt` 决策树

**结论**：`alt` 不是"描述图片"，而是**给看不见图的人一个等价替代**——判断标准是"这张图承载什么"，而不是"图上画了什么"。四条分支：

```mermaid
flowchart TD
    A{"这张 img 承载什么?"} -->|"可点击，有行为"| F["功能性图：alt 写『去向/行为』<br/>alt='搜索' 而不是 alt='放大镜图标'"]
    A -->|"纯装饰"| D["alt=''（空字符串，明确声明装饰）<br/>读屏器整张跳过；别省略 alt 属性本身"]
    A -->|"承载信息"| I["alt 简明描述信息本身<br/>不写『图片』『image of』『照片显示』"]
    A -->|"信息复杂（图表/流程/数据）"| C["alt 一句话概述 + 周边正文给完整等价<br/>或 figure/figcaption（见 4.2）"]
    A -->|"图内文字就是信息"| T["alt 包含图内文字<br/>但更优解：让文字真实存在，别截图"]
```

| 分支 | 正确写法 | 常见错误 |
| --- | --- | --- |
| 功能性图（图标按钮/图链） | `alt="关闭"` / `alt="前往首页"` | `alt="放大镜"` / `alt="logo.png"`——描述了像素而不是行为 |
| 装饰性图 | `alt=""`（**必须显式写**） | ① 不写 `alt` 属性（读屏器会念文件名，等于噪音）；② `alt="一张装饰图片"`（把噪音念给用户） |
| 信息图 | `alt="2025 年各季度营收柱状图：Q1 120 万，逐季上升至 Q4 210 万"` | `alt="chart"`、文件名兜底 |
| 复杂图 | `alt="近三年用户增长曲线，持续上升，2025 年达峰 800 万"` + 正文表格给完整数据 | 把整段数据塞进 `alt`（太长没人听） |
| 含文字图 | `alt="横幅：全场五折，限今日"` | 让关键信息只存在于位图里（无法缩放、无法翻译、低对比度还过不了 8.1） |

**机制**：`alt=""` 与"不写 alt"语义完全不同——`alt=""` 是作者声明"这张图可跳过"，读屏器与自动工具都按装饰图处理；缺 `alt` 属性则触发"文件名兜底"（念 `banner.png`），这是 WebAIM Million 年年霸榜的六类错误之一。

### 4.2 figure/figcaption 的配合

```html
<figure>
  <img src="latency-2025.png"
       alt="2025 年接口 P99 延迟曲线：3 月峰值 480ms，6 月优化后稳定在 120ms 以下">
  <figcaption>图 2：2025 年 P99 延迟趋势，6 月缓存改造为分水岭</figcaption>
</figure>
```

**结论**：`<figure>` + `<figcaption>` 解决的是"`alt` 放不下完整说明"的扩展问题——`alt` 给一句话等价，`figcaption` 给人读的说明（`figcaption` **不会**自动成为 `alt`，读屏器会作为相邻内容朗读，两者都要写好且不重复）。它同时是语义文档（块引用+图注的关系），与 2.3 的语义地基一脉相承。

**边界**：figure 不是"给图片包一层"的默认容器——只有"图与图注作为一个整体单元被引用"时才用；装饰图包 figure 反而制造噪音。

**追问：`alt=""` 和不写 `alt` 有什么区别？** 期望答案：`alt=""` 明确声明装饰图、整张跳过；不写 `alt` 属性时读屏器兜底念文件名，是最常见的失败模式之一。

---

## 5. 键盘可达性：Tab 顺序、tabindex 与焦点管理

### 5.1 Tab 顺序 = DOM 顺序

**结论**：默认焦点顺序**只由 DOM 顺序决定**，与视觉位置无关。CSS 能改变视觉布局（flex `order`、grid 区域、`position: absolute`、`float`），但**不能改变 Tab 顺序**——视觉顺序与 DOM 顺序一旦分叉，键盘用户就在屏幕上"瞬移"，读屏器的朗读顺序（同样跟随 DOM）也会混乱。

**机制与边界**：

- WCAG 2.4.3（Focus Order）要求焦点顺序"保持含义且可操作"——正解是**把 DOM 写成逻辑顺序**，让视觉布局去适配 DOM，而不是反过来。
- 实际翻车点：flex/grid 用 `order` 把按钮视觉上排前面，DOM 里却在最后 → Tab 一进去焦点跑到屏幕左下角；`position: absolute` 把"提交"按钮浮到右上角，DOM 里却在页尾 → 键盘用户填完表单 Tab 半屏才找到提交。
- 例外：只有当"视觉顺序与逻辑顺序确实不同且都有道理"时，用 `tabindex="0"` 精确重排才是可辩护的选择（极少数场景）。

### 5.2 tabindex 的完整语义

**结论**：`tabindex` 只有三种正确用法——**不写**（原生可聚焦元素）、**`0`**（把不可聚焦元素接入自然 Tab 链）、**`-1`**（仅可编程聚焦，不进 Tab 链）。**正数永远不要用**。

| 值 | 可聚焦 | 可 Tab 到 | 顺序规则 | 典型用途 |
| --- | --- | --- | --- | --- |
| 不写 | 原生元素：是；div/span：否 | 原生元素：是 | DOM 顺序 | 默认，什么都不用做 |
| `tabindex="0"` | 是 | 是 | 排在**所有正数之后**，按 DOM 顺序 | 让自定义组件进自然 Tab 链（配合 role 与键盘处理） |
| `tabindex="-1"` | 是 | 否 | 只能 `focus()` 编程到达 | ① 焦点管理：把焦点移到非交互元素（如新视图的 `h1`）；② modal 关闭后焦点还原；③ roving tabindex 的非当前项 |
| 正整数 | 是 | 是 | **按数值排序，且全部排在 `tabindex="0"` 之前**（最大 32767） | **不要用**（见下） |

**为什么正数不能用**（MDN 原话："You are recommended to only use `0` and `-1` as tabindex values"）：

- 正数元素**插队**到所有自然顺序元素之前——`tabindex="1"` 的搜索框会抢在页头导航之前获得焦点，Tab 从它开始、按数值爬完再掉回 DOM 顺序，形成"先跳跃后回归"的两段式顺序；
- 值散落在几百个组件里，**全局序号维护是灾难**：插一个新控件要重排整个页面的编号，漏改一个就是键盘顺序 bug；
- 它掩盖的是"DOM 顺序不对"这个真正的问题——正确解法是调整 DOM（见 5.1）。

**`tabindex="-1"` 的三个正当用途**（都是"焦点管理"而非"进 Tab 链"）：

```html
<!-- ① SPA 路由切换后把焦点移到新视图标题（见 7.4） -->
<h1 tabindex="-1">订单列表</h1>

<!-- ② modal 关闭后把焦点还原到触发元素（见 7.5） -->

<!-- ③ 复合控件的 roving tabindex：方向键移动时 JS 改写当前项为 0、其余为 -1 -->
```

**边界**：MDN 明确 **`tabindex` 不能用在 `<dialog>` 元素上**（dialog 的焦点行为由 `showModal()` 内建）；给原生可聚焦元素（`<a href>`、`<button>`）加 `tabindex="0"` 是冗余（它们已隐式拥有），加正数则是事故。

### 5.3 focus 与 focus-visible

**结论**：`:focus` 对**一切**聚焦方式生效（键盘、鼠标点击、编程 `focus()`）；`:focus-visible` 只在"用户大概率依赖可见焦点"的场景生效（主要是键盘导航，由浏览器启发式判定）。**焦点指示器必须保留**（WCAG 2.4.7 Focus Visible），`outline: none` 裸删是最常见的 a11y 回归。

```css
/* ❌ 最常见的 a11y 回归：焦点不可见 */
button:focus { outline: none; }

/* ✅ 鼠标用户不要指示器、键盘用户必须有 */
button:focus { outline: none; }
button:focus-visible { outline: 2px solid #005fcc; outline-offset: 2px; }
```

**机制**：浏览器对 `:focus-visible` 的启发式大致是——键盘 Tab/方向键导航触发聚焦 → 匹配；鼠标点击文本输入框 → 匹配（输入场景本来就需要光标）；鼠标点击按钮 → 通常不匹配。**边界**：启发式是 CSS Selectors Level 4 定义的行为方向、各浏览器实现细节有差异；不要用它"反向"去删键盘焦点，只用它做"区分来源"的样式。若要自定义指示器，对比度同时受 WCAG 1.4.11 Non-text Contrast 的 3:1 约束（见 8.1）。

### 5.4 skip link：给键盘用户一条快车道

**结论**：页头几十个导航链接对每个页面都要 Tab 一遍——skip link 让键盘/读屏器用户**第一 Tab 就能跳过重复导航直达主内容**。它是少数"视觉上隐藏、但聚焦时显示"的元素。

```html
<a class="skip-link" href="#main-content">跳到主内容</a>
<nav>…几十个链接…</nav>
<main id="main-content" tabindex="-1">
  <h1>订单列表</h1>
</main>

<style>
.skip-link {
  position: absolute;
  transform: translateY(-200%);   /* 屏幕外，但在可访问性树里（见 2.1 的可见性过滤） */
}
.skip-link:focus {
  transform: translateY(0);       /* 聚焦时滑入视野 */
}
</style>
```

**机制**：隐藏用 `transform`/`clip-path` 而不是 `display: none`（后者会把它从可访问性树和 Tab 链里一起删掉）；目标元素加 `tabindex="-1"` 保证各浏览器都能把**焦点**（而不只是滚动位置）移过去。**实践**：skip link 放 DOM 第一个元素、样式上"首 Tab 出现"，这是 React/Vue 组件库里 Layout 组件的标准位。

### 5.5 键盘陷阱（keyboard trap）的成因

**结论**：键盘陷阱 = **焦点进得来、出不去**（WCAG 2.1.2 No Keyboard Trap）。成因几乎都是"焦点可达性"与"语义可见性"被分开处理——元素还能聚焦，但语义上已被隐藏或被遮挡。

| 成因 | 机制 | 解法 |
| --- | --- | --- |
| 对可聚焦元素加 `aria-hidden="true"` 或 `role="presentation"` | 读屏器"看不见"，焦点链却还在 → 用户聚焦在"虚无"上；这正是 ARIA 第四规则（6.3） | 隐藏内容时先移除焦点或去掉 `tabindex` |
| modal 只盖了视觉没盖焦点 | 背景内容仍可 Tab，焦点"穿墙"到遮罩后面（见 7.5） | 焦点陷阱 + 背景 `inert` |
| 关闭后焦点不还原 | 用户"掉"回页首，上下文丢失 | 记录触发元素，关闭时 `focus()` 还原 |
| 三方脚本反复抢焦点 | 轮询 `focus()` 抢占，用户无法离开 | 排查第三方组件的 autofocus 逻辑 |

**追问：`aria-hidden` 的父元素里有可聚焦按钮会怎样？** 期望答案：读屏器按 aria-hidden 隐藏整个子树，但按钮仍可聚焦——用户 Tab 到一个"被宣布为空"的元素，体验上是聚焦在虚无里。Using ARIA 注记将"focusable 元素上禁用 aria-hidden/presentation"列为第四规则。

---

## 6. ARIA 体系：role、state、property 三类

### 6.1 三类语义与记忆法

**结论**：ARIA 的全部属性分三类——**role 是身份，state 是会变的当前状态，property 是相对稳定的结构描述**。浏览器并不区分对待它们（都进可访问性树），分类是给作者的**书写心智模型**。

| 类别 | 回答的问题 | 成员举例 | 变化频率 |
| --- | --- | --- | --- |
| role | "你是什么" | `button`、`dialog`、`tablist`、`navigation`、`alert` | 结构级，几乎不变 |
| state | "你现在怎样" | `aria-expanded`、`aria-pressed`、`aria-checked`、`aria-selected`、`aria-disabled`、`aria-hidden`、`aria-busy`、`aria-current`、`aria-invalid` | 随交互**频繁翻转** |
| property | "你和什么有关/叫什么" | `aria-label`/`labelledby`/`describedby`、`aria-controls`、`aria-owns`、`aria-haspopup`、`aria-live`、`aria-atomic`、`aria-valuemin/max/now` | 相对稳定 |

**记忆法**：state 是"开关位"（展开/收起、按下/抬起），property 是"接线"（指向别的元素、给出名字）。**高级辨析**：规范分类确有反直觉处——`aria-hidden` 归为 state（很少变）、`aria-live` 归为 property（语义却是"动态播报"）；所以别把分类当硬约束，把"state 变化必须可被辅助技术感知"（`aria-expanded` 翻转 → 读屏器播报）当作硬约束。

### 6.2 ARIA 第一规则：能用原生就不用 ARIA

W3C「Using ARIA」注记的原文（逐字）：

> **First Rule of ARIA Use**: If you *can* use a native HTML element or attribute with the semantics and behavior you require **already built in**, instead of re-purposing an element and adding an ARIA role, state or property to make it accessible, **then do so**.

**机制**：第一规则不是风格偏好，而是 2.1 的机制推论——原生元素**一次性**给齐 role+键盘+状态管理，ARIA 补丁方案每一项都要手工维护且必然漏项（3.1 的方案 B 就是证据）。注记同时列出**三个允许不用原生的场景**：

1. HTML 有该特性但实现/无障碍支持缺失（历史上某些新元素）；
2. **视觉设计约束**——原生元素样式无法满足设计要求（这也是 design system 里自绘组件存在的原因）；
3. HTML 目前没有对应特性（tabs、tree、slider 等）。

**边界与代价**："视觉约束"是最常被滥用的借口——`<button>` 的默认样式一个 CSS reset 就能换掉，真正样式定制不了的控件近年已大幅减少（`<select>` 的完全定制直到近年才可行）；以"设计限制"绕开原生元素前，先确认真的绕不开。

**追问：为什么说"ARIA 修复不了坏语义"？** 期望答案：可访问性树是从 DOM 派生的，语义元素的键盘行为、状态管理、可访问名是一套内建联动；ARIA 只能往树上"贴标签"，行为与状态仍要脚本自理（div role=button 的三重补丁）。所以第一规则的方向永远是"先换语义，再谈 ARIA"，而不是"div + 一堆 aria 修到能播报"。

### 6.3 ARIA 使用规则：四条原文 + 社区常说的第五条

「Using ARIA」注记（W3C，2026-02 状态为 Discontinued Draft，规则保留供参考、后续指引指向 APG）列出的**四条规则**，标题逐字如下：

| # | 规则（逐字标题） | 一句话解释 |
| --- | --- | --- |
| 1 | If you *can* use a native HTML element … then do so | 能用原生就用原生（见 6.2） |
| 2 | Do not change native semantics, unless you really have to | 别覆盖原生语义：`<h2 role="tab">` 应改为 `<div role="tab"><h2>…</h2></div>` |
| 3 | All interactive ARIA controls must be usable with the keyboard | 所有 ARIA 交互控件必须键盘可用：`role=button` 必须同时支持 Enter（Win）/Return（macOS）与 Space |
| 4 | Do not use `role="presentation"` or `aria-hidden="true"` on a **focusable** element | 可聚焦元素上禁止"语义隐藏"——否则用户聚焦在虚无上（见 5.5） |

**第五条（社区"五规则"的常见补项）**：**所有交互元素必须有可访问名**——空按钮、空链接是 WebAIM Million 的常年前二错误；它对应 WCAG 4.1.2 与 2.4.4（Link Purpose），APG 模式里也以"Name"作为每个 pattern 的必备部分。注记本身未列此条，引用时注明出处层级。

**机制**：四条规则分别堵四个方向——该用原生不用（1）、乱改语义（2）、有语义没行为（3）、有行为没语义（4）；第五条补上"没名字"。任何 a11y bug 都能映射到这五条之一，这是它们能当 checklist 的原因。

### 6.4 ARIA in HTML：哪些元素允许哪些 ARIA

**结论**：**ARIA in HTML** 规范（W3C Recommendation）逐元素规定了允许的 `role` 与 `aria-*` 属性——它是校验工具（HTML validator、axe 的规则）的直接依据。三个有代表性的约束：

- `<body>` 不允许 `aria-hidden="true"`；
- `generic` 角色（无语义的 `div`/`span`）**不允许命名**——对它们写 `aria-label`/`aria-labelledby` 无效（见 6.5 与 Q3）；
- 覆盖隐式 role 有边界：可以在 `<button>` 上放 `role="tab"`（button 的行为适配 tab 模式），但不是所有元素都能随便换 role。

**实践**：不确定"这个元素能不能加这个 aria"时，查 ARIA in HTML 的元素表，或直接跑一遍 axe——它的 `aria-allowed-role`/`aria-allowed-attr` 规则就来自这份规范。

### 6.5 常用 aria-* 速查

| 属性 | 类别 | 语义 | 典型场景 | 注意 |
| --- | --- | --- | --- | --- |
| `aria-label` | property | 直接给可访问名 | 无可见文本的图标按钮：`aria-label="关闭"` | **有可见文本时优先 `aria-labelledby`**；两个都写时 labelledby 胜出；generic/装饰角色禁止命名 |
| `aria-labelledby` | property | 指向可见文本元素取名 | 表单控件引用 `<label>`；modal 引用标题 | 优先级最高的命名方式；支持多 id 串联 |
| `aria-describedby` | property | 补充描述（不是名字） | 输入框提示、错误说明 | 读屏器在名字**之后**播报；错误提示联动见 [表单与校验](forms-and-validation.md) |
| `aria-expanded` | state | 折叠面板/下拉是否展开 | 手风琴、菜单按钮 | 配合 `aria-controls` 指向被控区域 |
| `aria-pressed` | state | 切换按钮（toggle） | 加粗按钮、收藏按钮 | `true`/`false`/`mixed`；与 `aria-checked` 场景不同 |
| `aria-checked` | state | 选中态 | 自绘 checkbox/radio/switch | `mixed` 仅用于混合多选 |
| `aria-current` | state | "当前项" | 分页当前页、导航当前路由 | 值：`page`/`step`/`location`/`date`/`time`/`true` |
| `aria-controls` | property | 指向被控区域 id | 展开/收起、tab→tabpanel | 播报层支持有限，主要给读屏器的导航命令用 |
| `aria-live` / `aria-atomic` | property | 动态播报区域（见 7.1） | toast、状态栏 | 先建区域再更新；`role="log"`/`"status"`/`"alert"` 自带隐式 live |
| `aria-hidden` | state | 从可访问性树隐藏（**不影响焦点**） | 装饰性 SVG：`aria-hidden="true" focusable="false"` | 可聚焦元素禁用；与 `display:none` 的差异见 Q2 |
| `aria-disabled` | state | "看起来禁用但仍在 Tab 链" | 需要播报"为什么禁用"的场景 | 与原生 `disabled`（移出 Tab 链）语义不同，二选一 |
| `aria-invalid` | state | 校验失败 | 表单错误联动 | 配 `aria-describedby` 指向错误文案 |
| `aria-busy` | state | 区域正在更新中 | 列表加载期间抑制逐条播报 | 完成后置 `false`（见 7.2） |
| `aria-haspopup` | property | 触发的是什么弹层 | 菜单按钮 | 值：`menu`/`listbox`/`dialog` 等；有了它读屏器调整播报预期 |

**边界与代价**：以上是高频子集，不是全表；每个属性都有"允许挂载的元素"约束（6.4），**用错元素的 aria 等于没写**。label 关联与错误播报的表单场景展开见 [表单与校验](forms-and-validation.md)。

---

## 7. 动态内容与 SPA：live region、路由切换与 modal

### 7.1 aria-live：让"没发生焦点移动"的变化可感知

**结论**：焦点没动、页面却变了（列表刷新、toast 弹出、表单报错）——读屏器用户对这种变化**天然全盲**。`aria-live` 把一块区域声明为"这里的内容会变，变了请播报"。

| 值 | 语义（MDN/规范口径） | 适用 | 代价 |
| --- | --- | --- | --- |
| `polite` | 等用户空闲再播报，不打断 | 状态更新、搜索结果数、loading 完成 | 有延迟；快速连续更新会积压 |
| `assertive` | **打断**当前播报立即插入 | 仅限紧急/时效性信息 | 极具侵入性，滥用等于"抢麦克风"；MDN 明确"should only be used sparingly" |
| `off` | 反直觉：不是"不播报"，而是**仅当焦点在该区域内**才播报 | 基本不用 | 误以为能"关掉播报"是常见误解 |

**机制与三条铁律**：

1. **先建区域，后更新内容**：辅助技术一般只播报"动态发生的变化"——区域必须先存在于初始 DOM（或提前若干事件循环创建），往新建区域里直接塞内容大概率不播报。这是 live region 最经典的翻车点。
2. **整块播报用 `aria-atomic="true"`**：默认只播报变化的文本节点（时钟例子里 `17:34` 只会播报出变化的 `34`）；atomic 让整个区域每次整体播报。
3. **live region 按纯文本播报**：区域内的链接/按钮语义在播报里可能丢失——它适合"告知"，不适合承载交互。

**滥用代价**：处处 polite → 状态噪音淹没有效信息；动辄 assertive → 打断用户当前任务流。经验法则：一屏一两个 live 区域，polite 为默认，assertive 留给"必须立刻知道"的事。

```html
<!-- 状态区：初始就在 DOM 里，polite 播报 -->
<div role="status" aria-live="polite" id="save-status"></div>
<script>
  // 异步保存完成后：读屏器用户听到「已保存」，视觉用户看到同样文案
  document.getElementById('save-status').textContent = '已保存';
</script>
```

**追问：`role="alert"` 和 `aria-live="assertive"` 什么关系？** 期望答案：`alert` 是**自带隐式 `aria-live="assertive"` + `aria-atomic="true"`** 的 role（HTML-AAM/Core-AAM 口径），语义等于"打断式播报一条"；实践中不要 `role="alert"` 再叠加 `aria-live="assertive"`——部分浏览器/读屏器组合（iOS VoiceOver）会**双重播报**。且 `alert` 有特殊行为：初始标记里的内容在部分组合下也会被播报，并可能加"警报"前缀。

### 7.2 loading 状态播报

**结论**：加载中的三种用户可见状态（开始加载、加载中骨架、加载完成）都要有**程序化对等物**，否则读屏器用户面对的是"点了一下，什么都没发生"。

```html
<!-- 方案：区域级 aria-busy + 完成时 status 播报 -->
<section aria-busy="true" aria-labelledby="list-title">
  <h2 id="list-title">订单列表</h2>
  <div class="skeleton" aria-hidden="true">…骨架屏（纯装饰，对读屏隐藏）…</div>
</section>
<div role="status" id="load-status"></div>

<script>
  await loadOrders();
  section.setAttribute('aria-busy', 'false');  // 解除抑制
  document.getElementById('load-status').textContent = '订单列表已加载，共 24 条';
</script>
```

**机制**：`aria-busy="true"` 告诉辅助技术"这块区域正在批量更新，暂时别逐条播报"，完成后置 `false` 放行；骨架屏本身是视觉装饰，加 `aria-hidden` 防止"图像 图像 图像"式噪音；完成文案走 7.1 的 status 区域播报条数。**边界**：`<output>` 元素隐式 role 就是 `status`（2.3），适合做这类轻量播报容器；长时间任务用 `role="progressbar"` + `aria-valuenow` 给进度。

### 7.3 toast 与 dialog 的播报差异

**结论**：toast 是"不需要回应的旁白"，dialog 是"需要回应的房间"——两者对读屏器是完全不同的协议，混用是高频 bug 源。

| 维度 | toast（非阻塞通知） | dialog（模态对话框） |
| --- | --- | --- |
| 语义 | `role="status"`（polite）/ `role="alert"`（错误，打断式） | `role="dialog"` + `aria-modal="true"` + `aria-labelledby` 指向标题 |
| 焦点 | **不动**——用户在原上下文里听到消息 | **必须移入** dialog，Tab 在内部循环（见 7.5） |
| 播报方式 | live region 机制，纯文本 | 焦点进入即播报 role+name；按钮逐个可达 |
| 关闭 | 自动消失，无需交互 | Esc/关闭按钮，焦点还原到触发元素 |
| 典型错误 | 把 toast 做成 dialog（劫持焦点） | 把确认框做成 toast（用户永远"没看见"它） |

```html
<!-- 错误 toast：alert 的打断式播报正合适；容器预置在 DOM -->
<div role="alert" id="toast"></div>
<script>
  toast.textContent = '保存失败：网络超时';   // 动态写入触发播报
</script>
```

### 7.4 SPA 路由切换：焦点与标题管理

**结论**：SPA 换页**没有页面加载事件**——读屏器用户停留在上一个视图的焦点位置，屏幕内容却全换了，等于"房间被换掉而人没动"。路由切换必须做三件事：**更新 `document.title`、移动焦点到新视图标题、（可选）live region 播报路由名**。

```mermaid
sequenceDiagram
    participant U as 用户（激活路由链接）
    participant App as SPA 路由/框架
    participant SR as 读屏器
    U->>App: 导航到 /orders
    App->>App: 渲染新视图；document.title = '订单 - 控制台'
    App->>App: 新视图 h1 带 tabindex="-1"，调用 focus()
    App->>SR: 焦点到达 h1 → 播报「订单，标题，级别 1」
    Note over SR: 备选：焦点留在原处，用 aria-live 区域播报「已进入订单页」<br/>（适合列表内翻页等上下文应保留的场景）
```

| 策略 | 做法 | 适用 | 代价 |
| --- | --- | --- | --- |
| 焦点到新视图 `h1` | `h1` 加 `tabindex="-1"`，路由完成后 `focus()` | 页面级导航（最常用） | 焦点跳到页首，用户重新向下走 |
| live region 播报 | 固定 polite 区域播报路由名 | 翻页、tab 切换等"上下文应保留"的导航 | 播报不承载交互，用户仍需自行移动焦点 |
| 两者组合 | 页面级导航用焦点方案 + 播报兜底 | 大多数 SPA | 实现稍多，体验最稳 |

**机制**：`document.title` 是读屏器"当前在哪"的锚点（窗口标题/rotor 都读它），SPA 不更新 title 等于换页不挂牌；`focus()` 到 `-1` 元素读屏器会播报该元素及其上下文——这是"程序化移动焦点 = 程序化播报"的核心手法。React Router 等框架可封装成 `<TitleAndFocus>` 组件在路由切换副作用里统一执行；错误边界、404 视图同样要走这套流程。

**追问：SPA 切页后读屏器用户怎么知道页面变了？** 期望答案：三件套——更新 `document.title`；把焦点移到新视图主标题（`tabindex="-1"` + `focus()`，读屏器随焦点播报）；必要时 live region 播报路由名。什么都不做 = 内容全换而用户毫无感知，是 SPA 最严重的 a11y 缺陷之一。

### 7.5 modal 的焦点陷阱：循环、Esc 与背景 inert

**结论**：modal 的三件事——**焦点移入、Tab 循环（focus trap）、关闭后还原**；现代解法是 `<dialog>` + `showModal()` + 背景 `inert`（机制展开见 [Web Components 与现代 HTML](web-components-and-modern-html.md) 的 dialog 章节），手写时每一步都是必答题。

```mermaid
flowchart LR
    A["打开 dialog"] --> B["记录触发元素"]
    B --> C["焦点移入 dialog<br/>（第一个可交互元素）"]
    C --> D["Tab/Shift+Tab 在 dialog 内首尾循环"]
    D --> E{"Esc / 关闭按钮?"}
    E -- 否 --> D
    E -- 是 --> F["关闭 dialog，背景 inert 解除"]
    F --> G["焦点还原到触发元素"]
```

```html
<dialog id="confirm-dlg" aria-labelledby="dlg-title">
  <h2 id="dlg-title">确认删除订单？</h2>
  <button type="button" id="dlg-cancel">取消</button>
  <button type="button" id="dlg-ok">删除</button>
</dialog>

<script>
  const dlg = document.getElementById('confirm-dlg');
  let trigger = null;                          // ② 记录触发元素
  document.getElementById('open').addEventListener('click', (e) => {
    trigger = e.currentTarget;
    dlg.showModal();                           // ① 焦点自动移入 + 背景对辅助技术不可达（inert 语义）
  });
  dlg.addEventListener('cancel', () => {});    // ③ Esc：dialog 内建 cancel 事件，关闭后焦点自动还原
  document.getElementById('dlg-ok').addEventListener('click', () => dlg.close());
</script>
```

**机制**（手写方案的自查清单，每个 API 按要点核对）：

- **语义**：容器 `role="dialog"` + `aria-modal="true"` + `aria-labelledby` 指向标题——`aria-modal="true"` 声明"背景对辅助技术不可达"，部分读屏器因此不再朗读背景。
- **焦点循环**：`keydown` 拦 Tab，焦点在首尾元素间回绕；只拦 Tab 不拦 Shift+Tab、只算"可见且可聚焦"的元素（`display:none` 的关闭按钮不算）。
- **Esc 关闭**：自绘层要自己监听；`<dialog>` 的 `showModal()` 内建 Esc→`cancel` 事件→关闭→焦点还原的完整链。
- **背景 inert**：`inert` 属性让子树**不可聚焦、不进可访问性树、鼠标事件失效**——一次性消灭"Tab 穿墙"和"读屏器读到背景"两个问题；不支持 `inert` 的旧环境退化为手工 focus trap。
- **焦点还原**：关闭后 `focus()` 回触发元素；跳过这步用户"掉"回页首。

**边界与代价**：手写 focus trap 的隐藏坑很多（iframe、嵌套 modal、动态增删按钮）；能内建的尽量内建——`<dialog>`/`inert` 组合已在现代浏览器稳定支持，见 [Web Components 与现代 HTML](web-components-and-modern-html.md)。另注意 MDN 明确 **`tabindex` 不能用在 `<dialog>` 上**——它的焦点行为是内建的，别用 5.2 的手段去改它。

---

## 8. 视觉之外：对比度、颜色与动效

### 8.1 对比度：4.5:1 与 3:1

**结论**：WCAG AA 的对比度硬指标两条——**正文 4.5:1**（SC 1.4.3 Contrast (Minimum)），**大号文本与 UI 组件/图形 3:1**（大号文本在 1.4.3 内，组件在 SC 1.4.11 Non-text Contrast）。

| 对象 | 要求 | 出处 | 说明 |
| --- | --- | --- | --- |
| 普通文本 | ≥ 4.5:1 | 1.4.3（AA） | 正文、表单值、占位符 |
| 大号文本 | ≥ 3:1 | 1.4.3（AA） | ≥18pt（≈24px），或 ≥14pt bold（≈18.5px bold） |
| UI 组件与图形（边框、焦点环、图表、图标） | ≥ 3:1 | 1.4.11（AA） | 空输入框的边框、checkbox 的框、焦点指示器 |
| 文本 AAA | ≥ 7:1（普通）/ 4.5:1（大号） | 1.4.6 | 合规语境一般不要求 |

**机制与边界**：

- 比值由**相对亮度**公式计算（sRGB 线性化后加权），不是 RGB 差值；工具（DevTools 取色器、axe）会直接给结果。
- **阈值不四舍五入**：官方 Understanding 文档明确 "4.499:1 would not meet the 4.5:1 threshold"——擦边设计请留余量。
- 例外：纯装饰、logo、禁用态控件不做要求；但**占位符（placeholder）属于普通文本**，浅灰 placeholder 是高频失败点。
- 大号文本换算的 px 口径按"交付字号"算，`1pt ≈ 1.333px`。

### 8.2 颜色不是唯一信息载体

**结论**：SC 1.4.1（Use of Color）要求**颜色不能是传达信息的唯一手段**——色觉障碍用户（男性约 8% 红绿色觉异常）对"红色=错误"的判断可能完全失效。

```html
<!-- ❌ 错误只标红：色觉障碍用户看不出哪个字段错了 -->
<input style="border-color: red" name="email">

<!-- ✅ 红色 + 图标 + 文本 + 程序化关联，四重编码 -->
<label for="email">邮箱</label>
<input id="email" name="email" aria-invalid="true" aria-describedby="email-error">
<span id="email-error">
  <svg aria-hidden="true" focusable="false"><!-- ⚠️ 图标 --></svg>
  请输入有效的邮箱地址
</span>
```

**机制**：文本说明覆盖"看不见颜色"的用户；图标覆盖"低对比度"场景；`aria-invalid` + `aria-describedby` 把错误**程序化**关联到控件，读屏器聚焦时播报"无效，请输入有效的邮箱地址"。表单错误播报的完整流程（提交后焦点去哪、错误汇总怎么播）见 [表单与校验](forms-and-validation.md)。

**实践**：同理可迁移——图表折线不能只靠颜色区分（叠加虚线/形状/直接标注）、必填项不能只用红色星号（加"必填"文字，或干脆用 `required` 属性让读屏器播报）。

### 8.3 动效与 prefers-reduced-motion

**结论**：前庭障碍（vestibular disorder）用户对大幅位移动画（视差滚动、轮播自动播放、大规模飞入）会产生眩晕恶心——WCAG 2.3.3（AAA）与设计层面共同指向同一解法：**尊重 `prefers-reduced-motion`**。

```css
/* 默认动效 */
.hero { transition: transform 0.6s ease; }
@media (prefers-reduced-motion: reduce) {
  .hero { transition: none; }
  .carousel { animation: none; }   /* 自动轮播静止 */
  * { scroll-behavior: auto; }     /* 平滑滚动降级为瞬跳 */
}
```

**机制**：`prefers-reduced-motion` 是 CSS 媒体查询，值为 `no-preference`（默认）与 `reduce`（用户在系统设置里开了"减弱动态效果"，iOS/macOS 的"减弱动态效果"、Windows 的"显示动画"开关都会映射）。**边界**：reduce 不等于"零动画"——透明度渐变这类不涉及位移/缩放的过渡通常可保留；关键是去掉**大幅位移与自动播放**。JS 侧可用 `matchMedia('(prefers-reduced-motion: reduce)')` 分支处理（如关闭粒子背景）。

---

## 9. 测试与工程化：走查、自动化与 CI

### 9.1 手动键盘走查清单

**结论**：不插鼠标、只用键盘走一遍核心流程，是性价比最高的人工测试——下表每行对应一个 WCAG SC，走查时按序执行。

| 步骤 | 检查点 | 对应 SC |
| --- | --- | --- |
| 1. 只用 Tab 从页首走到页尾 | 焦点顺序符合逻辑、每一步都**看得见**焦点 | 2.4.3 / 2.4.7 |
| 2. 中途 Shift+Tab 退回 | 逆序也能走、无死点 | 2.1.1 |
| 3. 在每个交互元素上 Enter/Space | 都能激活；按钮两种键都响应 | 2.1.1 |
| 4. 打开 modal/下拉 | 焦点进入内部并循环，背景 Tab 不"穿墙" | 2.1.2 / 4.1.2 |
| 5. Esc 关闭 modal | 能关、焦点还原到触发元素 | 2.1.2 |
| 6. 表单提交出错 | 错误可感知（不只标红）、焦点/播报到位 | 1.4.1 / 3.3.1 |
| 7. 触发一次异步更新 | 变化有播报（live region）或不依赖播报（焦点移动） | 4.1.3（Status Messages，AA） |
| 8. 200% 缩放 + 移动宽度 | 无内容丢失/遮挡 | 1.4.4 / 1.4.10 |
| 9. 开读屏器听一遍核心流 | 播报的 name/role/state 与视觉一致 | 4.1.2 |

### 9.2 自动化工具：能查什么、不能查什么

**结论**：axe、Lighthouse、WAVE 这类工具能把"结构可判定"的失败挡在门内，但**只能覆盖真实问题的三成上下**——"扫描器全绿"远不等于"无障碍合格"。

**数字与来源**（口径不同，结论一致）：

- 英国政府数字服务（GDS）2018 年实验：在单个页面上**植入 142 个已知问题**，跑 13 款自动工具——最好的抓到约 **40%**，WAVE 约 30%，axe 约 29%；且**所有工具**都漏掉了阅读顺序、焦点指示器缺失、颜色语境误用三类问题（原始 GDS 页面 URL 未核验；转引自 Accessibility.Works 的整理，见参考资料）。
- Deque《Automated Accessibility Coverage Report》（2021）：基于 13,000+ 页面/状态、近 30 万条审计问题的真实数据，axe-core 自动检测能覆盖**57.38% 的问题**——但按"WCAG 成功准则覆盖条目"口径则只有 16/50（WCAG 2.1 AA），支持业内"20~30% 覆盖"的常见说法（原报告细分数字未独立核验）。差异来自分母口径（按问题数量 vs 按准则条目）。

**工具各自能稳定抓住的**：缺 `alt`、空链接/空按钮、无 label 的输入框、低对比度、重复 id、非法 ARIA（对照 ARIA in HTML）、缺文档语言。**结构上抓不住的**：`alt` 写得好不好、焦点顺序是否合逻辑、键盘陷阱、自绘控件键盘行为、live region 是否真的播报、错误提示是否有用——这些都需要 9.1 的人工走查与真实 AT 测试。

### 9.3 读屏器常识（一句话版）

| 读屏器 | 平台 | 一句话操作常识 |
| --- | --- | --- |
| VoiceOver | macOS/iOS（内置） | `Cmd+F5` 开关；`Ctrl+Option`（VO 键）+ 方向键逐元素走；`VO+U` 开 rotor 按标题/链接/landmark 跳转 |
| NVDA | Windows（免费开源） | `Ctrl+Alt+N` 启动；Insert 为 NVDA 键；浏览模式下单键导航——`H` 跳标题、`B` 跳按钮、`Tab` 走焦点 |
| JAWS | Windows（商业，老牌） | 与 NVDA 键位高度同源；企业存量用户多 |
| TalkBack | Android（内置） | 手势滑动逐元素；与 VoiceOver 同属移动端必测 |

**边界**：读屏器行为是"浏览器 × 读屏器 × 平台 API"三元组合的产物，同一标记播报措辞可能不同；web 开发者测试最低配置 = **真实 NVDA（Windows）+ 真实 VoiceOver（macOS）各走一遍核心流**，模拟器与"用 Tab 键想象读屏器"都替代不了。

### 9.4 CI 中 a11y lint 的定位与分层

**结论**：a11y 工程化 = **分层拦截**——每层只承诺它能承诺的事，上层自动、下层人工，自动层的目标是"防回归"而不是"保合格"。

| 层 | 工具 | 拦什么 | 局限 |
| --- | --- | --- | --- |
| 编辑器/CI lint | `eslint-plugin-jsx-a11y`（React/Vue 模板） | 静态可判：`<img>` 缺 alt、`onclick` 无键盘对、非法 aria 组合 | 只看代码形态，不知运行时 |
| 单测/组件测试 | `jest-axe` / `vitest-axe`（axe-core 内核） | 组件级结构失败 | axe 能查的它才能查（见 9.2） |
| E2E / CI 全页 | `@axe-core/playwright`、Lighthouse a11y 项、Pa11y | 路由级扫描、防回归基线 | 动态交互态覆盖不到；对 SPA 要驱动到各视图再扫 |
| 人工走查 | 9.1 清单 + 真实读屏器 | 顺序、陷阱、播报、可用性 | 无法自动化、需训练 |
| 用户验证 | 真实残障用户测试 | 端到端可用性 | 成本高，核心流程做 |

**实践**：axe-core 的"零误报"设计哲学（报出来的都是真失败）让它适合进 CI 门禁；给 Lighthouse 的 a11y 分数设基线（如 ≥95 且不许新失败）比追 100 分务实——满分只能证明"自动层无失败"。检查结果里的 "incomplete/needs review" 项恰恰是"机器不确定、需要人看"的部分，不要忽略。

---

## 10. 高频追问集

**Q1：`tabindex="1"` 为什么不要用？**
期望答案：正数把元素**插队**到所有自然顺序元素之前（按数值排序，`0` 排最后），形成"先跳跃后回归"的两段式 Tab 顺序；序号散落全局，插一个控件要重排全部编号；它掩盖的真正问题是 DOM 顺序不对。MDN 明确建议只用 `0` 和 `-1`。`-1` 的正当用途是焦点管理：程序化聚焦（SPA 标题、modal 焦点还原、roving tabindex），不进 Tab 链。

**Q2：`aria-hidden="true"`、`display:none`、`visibility:hidden` 对读屏器的差异？**
期望答案：`display:none`/`visibility:hidden`（含祖先）——从可访问性树**移除且不可聚焦**，无需再加 `aria-hidden`；`aria-hidden="true"`——只从可访问性树移除，**焦点链还在**，用在可聚焦元素上会造成"聚焦在虚无"，因此 ARIA 第四规则禁止对 focusable 元素使用（祖先带 aria-hidden 同样殃及子孙）；屏幕外定位/`opacity:0`/`clip` 剪裁——树里仍在、仍可聚焦（这是 sr-only 与 skip link 能工作的原因）。

**Q3：`aria-label` 什么时候该用、什么时候不该用？**
期望答案：该用——元素无可访问名且**没有可见文本可指**（图标按钮 `aria-label="关闭"`、装饰 SVG 所在的控件）；不该用——①有可见标签时改用 `aria-labelledby`（引用可见文本，兼顾 WCAG 2.5.3 Label in Name），两者同写时 labelledby 胜出；②给 generic 元素（无语义 div/span）加（该角色禁止命名，多数读屏器不播报）；③用它塞操作说明（应走可见文本 + `aria-describedby`）；④有原生命名手段（`<label>`、`alt`、`title`）时重复叠加。实践支持面：交互元素、landmark、图片、iframe。

**Q4：为什么说 ARIA 修复不了坏语义（第一规则）？**
期望答案：可访问性树是从 DOM 派生的，语义元素自带 role+键盘行为+状态管理+可访问名的**内建联动**；ARIA 只能给树贴标签，行为和状态要脚本自理且必然漏项（`div role=button tabindex=0` 还差 Enter/Space 双键激活、disabled、表单集成）。第一规则的机制根源就是 2.1 的派生关系：坏语义产出的树，ARIA 最多让它"播报像样"，做不到"行为像样"。

**Q5：SPA 切页后读屏器用户怎么知道页面变了？**
期望答案：路由切换三件套——更新 `document.title`（"在哪"的锚点）；焦点移到新视图主标题（`tabindex="-1"` + `focus()`，焦点即播报）；固定 polite live region 播报路由名兜底（适合上下文应保留的翻页）。什么都不做 = 内容全换、用户停在旧位置毫无感知，是 SPA 最严重的 a11y 缺陷。

**Q6：`role="alert"` 和 `aria-live="assertive"` 有什么区别？该用哪个？**
期望答案：`alert` 是自带隐式 `aria-live="assertive"` + `aria-atomic="true"` 的 role，语义等价"打断式整块播报"；不要两者叠加（iOS VoiceOver 双重播报）；错误 toast 用 `role="alert"`，一般状态用 `role="status"`（隐式 polite），assertive 滥用会打断用户任务流。

**Q7：`aria-hidden` 和 `inert` 有什么区别？**
期望答案：`aria-hidden` 只影响可访问性树（读屏器看不见），元素**仍可聚焦、仍可交互**；`inert` 让子树**不可聚焦、不进可访问性树、鼠标事件失效**——是"整个不可用"，适合 modal 背景（配合 `<dialog>`）。想要"看不见但可用"用 aria-hidden（记得先处理焦点），想要"彻底禁用"用 inert。

---

## 11. 参考资料

**规范（W3C / WHATWG）**：

- WAI-ARIA 1.2（W3C Recommendation, 2023-06-06）：<https://www.w3.org/TR/wai-aria-1.2/>（role/state/property 定义；1.3 草案状态与新增特性见 WAI 概述 <https://www.w3.org/WAI/standards-guidelines/aria/>）
- Using ARIA（W3C 注记；2026-02 起状态为 Discontinued Draft，四条规则保留供参考）：<https://www.w3.org/TR/using-aria/>
- ARIA Authoring Practices Guide（APG，模式与键盘交互的现行指引）：<https://www.w3.org/WAI/ARIA/apg/>
- ARIA in HTML（逐元素 ARIA 授权规则）：<https://www.w3.org/TR/html-aria/>
- WCAG 2.2（W3C Recommendation, 2023-10）：<https://www.w3.org/TR/WCAG22/>；Understanding 文档：<https://www.w3.org/WAI/WCAG22/Understanding/>（本文引用：1.4.1、1.4.3、1.4.4、1.4.10、1.4.11、2.1.1、2.1.2、2.4.3、2.4.4、2.4.7、3.3.1、3.3.2、4.1.2、4.1.3）
- Core-AAM / HTML-AAM / AccName（可访问性树映射与名字计算）：<https://www.w3.org/TR/core-aam-1.2/>、<https://www.w3.org/TR/html-aam-1.0/>、<https://www.w3.org/TR/accname-1.2/>
- HTML Living Standard（`dialog`、`inert`、`tabindex`、`output` 等）：<https://html.spec.whatwg.org/multipage/>

**MDN**：

- tabindex：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/tabindex>（三值语义、正数警告、dialog 禁用）
- ARIA Live Regions：<https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Live_Regions>（polite/assertive/off 语义、隐式 live 角色、先建后更新、VoiceOver 双播报）
- aria-label：<https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-label>（禁用命名角色清单、labelledby 优先）
- WAI-ARIA 基础教程：<https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/WAI-ARIA_basics>
- 第一规则表述（MDN Accessibility 模块）：<https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility>

**数据与报告（数字均注明出处）**：

- WebAIM Million 2025（94.8% 首页存在可检测失败、平均 51 错误/页、六类错误占约 96%）：<https://webaim.org/projects/million/>
- Deque, *Automated Accessibility Coverage Report*（2021；13,000+ 页面/近 30 万问题，axe-core 覆盖 57.38%；准则口径 16/50）：<https://accessibility.deque.com/hubfs/Accessibility-Coverage-Report.pdf>
- GDS 2018 自动工具对比实验（13 工具 × 142 植入问题；最优约 40%、WAVE 30%、axe 29%；原始页面 URL 未核验）——本文转引自：Accessibility.Works, *Why You Can't Trust Automated WCAG Testing Tools*：<https://www.accessibility.works/blog/automated-wcag-testing-tools-accessibility-compliance/>
- WAI-ARIA Overview（1.2 Recommendation / 1.3 草案状态）：<https://www.w3.org/WAI/standards-guidelines/aria/>

**延伸**：

- Microsoft Inclusive Design（永久/临时/场景性障碍框架）：<https://inclusive.microsoft.design/>
- 欧洲无障碍法案 EAA（指令 (EU) 2019/882，2025-06-28 起适用）：<https://eur-lex.europa.eu/eli/dir/2019/882/oj>

**兄弟专题（真正相关处）**：[HTML 常见面试题总结](summary.md)、[文档结构与语义化](document-structure-and-semantics.md)（语义化标签/landmark 地基）、[表单与校验](forms-and-validation.md)（label 关联、错误播报）、[Web Components 与现代 HTML](web-components-and-modern-html.md)（`dialog`/`inert` 与焦点陷阱）。

---

## 附：一页速记

**定位与机制**
1. a11y = 任何感官/设备/环境下可用；合规锚点 WCAG 2.2 AA（美国 ADA 判例、欧盟 EAA 2025-06-28 起适用都指向它）。
2. POUR：可感知/可操作/可理解/健壮；WCAG 结构 = 原则 → 指南 → SC（A/AA/AAA）。
3. 读屏器读的是 DOM 派生的**可访问性树**（name/role/state/description），经 UIA/AXAPI 等平台 API 交给辅助技术；树是派生物，DOM 语义坏了 ARIA 只能贴标签。
4. 语义元素免费自带隐式 role/键盘/命名（`button`→button、`a href`→link、`output`→status）；`section`/`form` 要有可访问名才是 region/form。

**经典案例与文本替代**
5. `div onClick` 三重缺失：键盘（Enter/Space）、焦点（不进 Tab 链）、语义（generic）；修复只有正解——用 `<button>`；div 补丁要 role+tabindex+keydown 三件全上且仍不如原生。
6. role 留给 HTML 没有的控件（tabs/tree/slider）；标题当 tab 用要 `<div role="tab"><h2>…</h2></div>` 而非 `<h2 role="tab">`。
7. `alt` 四分支：功能性写去向、装饰性 `alt=""`（必须显式）、信息图写信息本身、复杂图一句话 + 正文等价；不写 alt 属性 = 读文件名。
8. `figure`/`figcaption` 给"放不进 alt"的说明一个家；figcaption 不替代 alt。

**键盘与焦点**
9. Tab 顺序只由 DOM 决定；CSS order/absolute 改视觉不改键盘——改 DOM 别改样式。
10. tabindex 只用 0 和 -1；正数插队全局且难维护；`-1` 用于程序化焦点（SPA 标题、modal 还原、roving tabindex）；`<dialog>` 上禁用 tabindex。
11. `:focus-visible` 区分键盘来源；`outline:none` 裸删是高频回归（WCAG 2.4.7）。
12. skip link：DOM 第一个、屏外定位（树里仍在）、聚焦滑入、目标加 `tabindex="-1"`。
13. 键盘陷阱三成因：focusable 上 aria-hidden、modal 不拦焦点、关闭不还原；解法 = trap + inert + restore。

**ARIA**
14. 三类：role 身份 / state 开关位（expanded/pressed/checked）/ property 接线（labelledby/controls/live）；别把分类当硬约束。
15. 第一规则（逐字）："能用原生 HTML 就用原生"；三个例外：特性缺失、样式绕不开、HTML 没有。
16. 使用规则：不冲突改语义、全键盘可用（Enter+Space 都要）、focusable 上禁 aria-hidden/presentation、（第五条）交互元素必有可访问名——对应 WCAG 4.1.2。
17. `aria-label`：无可见文本才用；有可见文本用 `aria-labelledby`（优先级最高）；generic 禁止命名；说明走 `aria-describedby`。

**动态内容**
18. live region 三铁律：先建区域再更新、`aria-atomic` 整块播报、播报是纯文本；polite 默认，assertive 稀用，`off` ≠ 关闭。
19. `role="status"` 隐式 polite、`role="alert"` 隐式 assertive+atomic；两者别再叠 `aria-live`（VoiceOver 双播报）；toast 不动焦点，dialog 必须移焦点。
20. loading：`aria-busy` 抑制 + status 播报完成；骨架屏 `aria-hidden`。
21. SPA 路由三件套：更新 title + 焦点到新 `h1`（`tabindex="-1"`）+ live region 兜底播报。
22. modal 四步：移入 → Tab 循环 → Esc 关 → 焦点还原；`<dialog>`+`showModal()`+`inert` 是现代正解。

**视觉之外与工程化**
23. 对比度：正文 4.5:1、大字/UI 组件 3:1（1.4.3/1.4.11）；4.499:1 不合格（不许四舍五入）；placeholder 算正文。
24. 颜色不是唯一载体（1.4.1）：错误 = 红 + 图标 + 文本 + `aria-invalid`/`aria-describedby`。
25. `prefers-reduced-motion: reduce` 时去位移与自动播放；reduce ≠ 零动画。
26. 自动工具只覆盖约三成（GDS 2018 最优 40%/axe 29%；Deque 按问题量 57.38%）；CI lint 防回归，人工走查（9.1 清单）+ 真实读屏器（NVDA/VoiceOver）才是验收。

**一句话**
> 读屏器读的是 DOM 派生的可访问性树——所以**语义 HTML 免费给一切，ARIA 只补缺口且补不全**；先问"原生元素行不行"，再谈 role/state/property；自动工具管三成，键盘走查和真机读屏器管剩下七成。
