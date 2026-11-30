# 文档结构、head 与语义化：HTML 的骨架怎么搭

> 一句话概括：HTML 的"骨架"由三样东西决定——**DOCTYPE 选定渲染模式、head 里的元数据决定编码/视口/SEO/爬虫行为、语义化标签决定浏览器与辅助技术如何理解你的内容**；本文按 WHATWG Living Standard 把这三层的机制、边界与工程实践一次讲透。

预计阅读时间：大约 75 分钟

所属主题：[HTML 常见面试题总结](summary.md)

**版本基线**：本文以 **WHATWG HTML Living Standard**（2025~2026 各主流浏览器稳定实现）为基线，规范锚点用 WHATWG 规范章节标注（如 WHATWG HTML §4.2.5 指 The meta element），浏览器兼容差异单独注明；规范章节号按 2026 年 11 月快照核对，WHATWG 偶尔会拆分/重编章节（例如 §4.3 Sections 已拆为独立页面），如与最新版有出入以规范目录为准。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1~2.2、3.1~3.3、4.2~4.3、5.1、6.2、8.1 | DOCTYPE 是什么、head 该放什么、语义标签怎么选、id/class/data-* |
| 中级（1~3 年） | 全部，重点 1.2~1.3、3.4~3.8、4.4~4.6、5.2~5.4、6.3~6.5 | 三种渲染模式、viewport 字段、http-equiv 现状、大纲算法之死、替换元素、hidden/inert |
| 高级（3 年+） | 1.3、4.6、5.3~5.4、6.3、7、8 | 怪异模式差异清单、h1-h6 规范级规则、dataset 边界、SEO 结构化数据、SPA 元数据管理 |
| 选型/资深 | 3.8、4.3、7、8、9 | head 性能与预加载取舍、语义化与爬虫/AT 的成本收益、SSR 元数据方案、追问集 |

目录：

1. DOCTYPE 与渲染模式：为什么 `<!DOCTYPE html>` 就够
2. html / head / body 与 lang：骨架三件套
3. head 全家桶逐项讲
4. 语义化标签体系
5. 行内 / 块级 / 行内块：历史分类与现代视角
6. 全局属性
7. SEO 实践：让爬虫与分享卡片读懂你的结构
8. 边界与实践：语义化不是不用 div、SPA 元数据
9. 高频追问集
10. 参考资料

---

## 1. DOCTYPE 与渲染模式：为什么 `<!DOCTYPE html>` 就够

### 1.1 结论先行

**结论**：`<!DOCTYPE html>` 的唯一作用是**声明"按标准模式渲染"**，它不是任何元素，甚至不进入 DOM（解析时它只会初始化 Document 的渲染模式，不产生节点）。所以它不需要版本号、不需要 DTD——现代 HTML 是 Living Standard，根本没有"HTML 版本"可引用。

**机制**：HTML 解析器把 DOCTYPE 当作一种独立 token（WHATWG HTML §13.2 词法部分：DOCTYPE token 有 name、public identifier、system identifier 与 **force-quirks flag**）。树构建的 initial insertion mode 只关心一件事：这个 token 是否是合法前导 `<!DOCTYPE html>`——是，Document 进入 **no-quirks 模式**；缺 DOCTYPE、或写了老式带 DTD 的 DOCTYPE、或 DOCTYPE 拼写错误，按 parse error 规则处理，多数情况落到 **quirks 模式**（WHATWG HTML §13.2 解析错误表：`missing-doctype`、`obsolete-permitted-doctype-string` 等，均注明 "sets the Document to quirks mode"）。

Document 有且只有三种模式（WHATWG HTML §13.2 与 DOM 标准的 `Document` 模式值）：

| 模式 | 值 | 俗称 | 典型触发 |
| --- | --- | --- | --- |
| 无怪异模式 | `no-quirks` | 标准模式（standards mode） | `<!DOCTYPE html>`；`<!DOCTYPE html SYSTEM "about:legacy-compat">` 亦合法 |
| 有限怪异模式 | `limited-quirks` | 近标准模式（almost standards mode） | HTML 4.01 Transitional/Frameset **带** system identifier 等老式声明 |
| 怪异模式 | `quirks` | 怪异模式（quirks mode） | 没有 DOCTYPE、DOCTYPE 拼写错误、HTML 4.01 Transitional **不带** system identifier、任何其他老式/错误声明 |

**边界与代价**：`<!DOCTYPE html>` 从 IE6 起就被所有浏览器识别为标准模式声明，兼容性没有任何问题；写完整的老式 DTD（如 `<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" ...>`）在 XHTML 场景外只会带来 `limited-quirks` 或 `quirks`，没有任何收益。唯一合法的"复杂写法"是 `<!DOCTYPE html SYSTEM "about:legacy-compat">`（WHATWG HTML §13.1.1，用于 XHTML 场景声明兼容 DTD 占位），日常不需要。

**实践**：任何 HTML 文件第一行永远是 `<!DOCTYPE html>`，前面不能有空行/注释（DOCTYPE 必须是文档前导，否则也按 parse error 落怪异模式）。

### 1.2 没有写对 DOCTYPE 具体坏在哪

**结论**：坏的不是"解析"，是**渲染模式**——同一份 HTML+CSS，标准模式与怪异模式的盒模型、表格字体、边距、列表标记都会不同，且怪异模式的行为没有未来，只有历史。

**机制**（可核验的差异清单，全部来自 WHATWG HTML §15 Rendering 的 quirks 规则与 MDN《Quirks Mode and Standards Mode》）：

| 差异点 | 标准模式 | 怪异模式 | 证据 |
| --- | --- | --- | --- |
| 块级盒的 width 计算 | content-box：width 只含内容 | **IE5 式盒模型**：width 含 padding 与 border | 引擎普遍实现；MDN Quirks Mode 页（非 WHATWG 章节） |
| 表格字体继承 | table 内文字继承 body 字体 | UA 样式显式重置 `table { font-size: initial; line-height: initial; … }` | WHATWG HTML §15.3.8（quirks 规则） |
| 列表标记位置 | `list-style-position: outside` | `li { list-style-position: inside }` | WHATWG HTML §15.3.7（quirks 规则） |
| 顶部/左侧默认边距 | `h1`/`p` 等默认 margin 正常生效 | body/td/th 下无前驱内容的元素 `margin-block-start` 归零 | WHATWG HTML §15.3.9 Margin collapsing quirks |
| 表单下边距 | 无额外规则 | `form { margin-block-end: 1em }` | WHATWG HTML §15.2（quirks presentational hints） |
| id/class 大小写匹配 | 区分大小写 | 部分引擎按 ASCII 不区分大小写匹配选择器 | Selectors 规范有此记载（未核对原文，以引擎实测为准） |

```html
<!-- 可运行：盒模型差异最小示例。删掉第一行 DOCTYPE 再看效果 -->
<!DOCTYPE html>
<style>
  .box {
    width: 100px;      /* 标准模式：总宽 100+10*2+2*2 = 124px
                          怪异模式：width 已含 padding/border，总宽 100px */
    padding: 10px;
    border: 2px solid #333;
    background: #eee;
  }
</style>
<div class="box">width: 100px</div>
```

**边界与代价**：`limited-quirks`（近标准）与标准的差异只剩极少历史行为（如表格单元格中图片的行高对齐方式），现代工程里可以把 `limited-quirks` 当作 `no-quirks` 对待；但 `quirks` 模式的差异是系统性的。怪异模式没有新特性、没有 bug 修复，只是"为老页面保真"。

**追问：为什么 `<!DOCTYPE html>` 不需要版本号？** 期望答案：DOCTYPE 不引用任何 DTD，它只是渲染模式的开关；HTML 现在是 Living Standard，不存在"HTML 5.0"这样的版本锚点，老式 DTD 引用只会在 HTML 解析器里触发怪异/近标准模式。

```mermaid
flowchart TD
    A["解析器读到 DOCTYPE token"] --> B{"是不是合法的<br/>html 前导 DOCTYPE?"}
    B -- "是" --> C["no-quirks 标准模式"]
    B -- 否 --> D{"老式 HTML 4.01 Transitional<br/>带 system identifier?"}
    D -- "是" --> E["limited-quirks 近标准模式"]
    D -- "否/缺失/拼写错误" --> F["quirks 怪异模式<br/>盒模型/表格/边距全面退化"]
```

---

## 2. html / head / body 与 lang：骨架三件套

### 2.1 三件套与解析器容错

**结论**：`html`/`head`/`body` 三个标签在 HTML 语法里**都可以省略**——解析器会自动补齐——但省略不等于不需要：省略 `html` 会让 `lang` 属性无处安放，省略 `head` 会把本应进 head 的元数据节点在解析时"挤"进 body，省略 `body` 则丢失事件代理的宿主。三者是逻辑骨架，不是可选装饰。

**机制**：WHATWG HTML §13.2 树构建对 `head`/`body` 有专门的插入规则：遇到元数据类 token 时若尚无 head，先创建 head 再插入；`<html>` 与 `<body>` 的 start/end 标签均可省略，解析器按"隐式标签"规则补建节点。这正是"页面不写这三个标签也能渲染"的原因——**是解析器容错，不是这些元素可无**。

**边界与代价**：`head` 的内容模型（WHATWG HTML §4.2.1）明确要求："一个或多个 metadata content 元素，其中**恰好一个 `title`**、至多一个 `base`"（iframe srcdoc 文档或有更高层协议提供标题时可例外）。也就是说 title 在规范层面是必需的——浏览器对缺 title 不报错（用文件路径兜底显示），但校验器与 SEO 工具会指出。

```html
<!-- 可运行：把这段保存为 .html 打开，DevTools 里能看到完整的
     <html><head><title>…</title></head><body>… 骨架（自动补齐） -->
<title>自动补齐演示</title>
<p>我没有写 html/head/body，但 DOM 里有它们。</p>
```

### 2.2 lang：读屏、字体、CSS、翻译的总开关

**结论**：`<html lang="zh-CN">` 不只是"标注语言"——它是**读屏发音、字体选择、连字与拼写检查、CSS `:lang()` 匹配、翻译引擎判断**的共同输入。写错或漏写，影响的是真实用户的听说读写。

**机制**（WHATWG HTML §3.2.6.2 The lang and xml:lang attributes）：

- `lang` 的值"必须是合法的 **BCP 47** 语言标签，或空串"；不写时**继承父元素**的语言，所以根元素 `html` 的 lang 就是全页默认值。
- 它影响：屏幕阅读器选用对应语言的语音引擎与读音规则（WCAG 3.1.1 Language of Page 为 Level A 成功标准）；`hyphens: auto` 断词规则与拼写检查按 lang 取词典；CSS `:lang()` 伪类按继承链匹配；浏览器翻译功能按文档语言判断目标。

**边界与代价（前端特有的坑）**：

- **字体渲染**：同为汉字的 Unicode 码点，不同语言区域选择不同字体形态（Han unification 一字多形）。`lang="zh-CN"`/`zh-TW`/`ja` 决定同一字符用大陆、港台或日文字形渲染——漏写 lang 时浏览器只能按系统猜测，混排页面会出现"同一句话字形风格不一致"。
- **混排内容**：正文是中文、某段引文是英文时，规范建议在引文元素上局部覆盖 `lang`（继承链被覆盖），让读屏用英语语音读英文。过度细分没有收益，主语言必须写。
- `dir`（`ltr`/`rtl`/`auto`）与 lang 配合决定文本书写方向，`auto` 按第一个强方向性字符自动判断，适合用户生成内容。

```html
<!-- 可运行：对比两种写法在 VoiceOver/NVDA 下的发音（英文片段用中文语音读会像乱码） -->
<html lang="zh-CN">
  <body>
    <p>本条款依据 <span lang="en">Acceptable Use Policy</span> 执行。</p>
  </body>
</html>
```

**追问：lang 写 `zh` 行不行？** 期望答案：合法（BCP 47 允许只有主子标签），但区域子标签 zh-CN/zh-TW 会进一步影响字体形态选择与断词；全页统一一种中文时写主子标签即可，需要区分简繁/地区时补全。

---

## 3. head 全家桶逐项讲

### 3.1 title：head 里唯一强制要求的元素

**结论**：`title` 是 head 内容模型里**恰好一个**的强制元素（WHATWG HTML §4.2.1），它代表"文档的标题或名称"，同时是浏览器标签页文字、收藏夹默认名、搜索结果标题、读屏进入页面时报告的页面名（无 landmark 时）。

**机制**：规范原文要求"一个文档中不得有超过一个 title 元素"（WHATWG HTML §4.2.2），并建议标题"脱离上下文仍能识别文档"——比如放进书签列表或搜索结果里仍可读，所以规范特别提示：**文档 title 通常不同于第一个 h1**（h1 不必脱离上下文可读）。

**边界与代价**：title 会被 CSS `display` 影响 DOM 但不影响浏览器 UI 的取值来源（浏览器读的是 `document.title`，即 head 中 title 的文本内容）；SPA 里 title 由路由切换后用 JS 更新（见 8.3）。

### 3.2 meta charset：1024 字节规则

**结论**：`<meta charset="utf-8">` 必须放在 head 的**前 1024 字节以内**，且全文只能有一份 meta 声明编码。UTF-8 是唯一推荐值。

**机制**（WHATWG HTML §4.2.5.4）：

- 原文："包含字符编码声明的元素必须完全序列化在文档的**前 1024 字节**之内。"原因是浏览器在解析完整 DOM 前要先确定编码（encoding sniffing 算法只向前看有限字节），超过窗口则回退到猜测与默认编码。
- "一个文档只能有一个 meta 形式的编码声明"；`<meta charset>` 与老写法 `<meta http-equiv="Content-Type" content="text/html; charset=utf-8">` 语义等价，后者仅为兼容保留。
- 首选 BOM > 声明 > 猜测的优先级链——写了声明但内容不是 UTF-8 编码的实际字节，照样乱码。

**边界与代价**：把 charset 写在 head 末尾、或前面塞了大量空白/注释，都可能导致超窗（1024 字节是序列化字节数，含注释与空格）；编码声明与实际编码不一致时，中文页面典型表现为首屏乱码且不可逆（一旦按错编码解码重建 DOM，数据已损坏）。

### 3.3 meta viewport：移动端不写的后果

**结论**：不写 viewport，移动浏览器会把页面按**约 980px 宽的虚拟视口**渲染再整体缩小到屏幕宽度——文字变小、媒体查询失效（按 980px 匹配桌面断点）、点击目标过小。`width=device-width` 是现代移动页面的第一行防御。

**机制**：meta viewport 不是 WHATWG 自创的元素行为——它的处理模型现在标准化在 **CSS Viewport Module Level 1** 的 `#viewport-meta`（前身是废弃的 css-device-adapt）；WHATWG HTML §4.2.5.2（Other metadata names）将 `viewport` 登记为约定俗成的元数据名。字段全部定义（MDN Viewport 页）：

| 字段 | 取值 | 含义 |
| --- | --- | --- |
| `width` | 正整数或 `device-width` | 布局视口宽度，决定 `vw` 单位的基准；引擎通常截断在 10000 以内（实现行为，规范未定上限） |
| `height` | 正整数或 `device-height` | 布局视口高度（极少用）；同上 |
| `initial-scale` | 0~10（引擎截断） | 初始缩放比例；与 device-width 的乘积决定初始布局宽度 |
| `minimum-scale` / `maximum-scale` | 0~10（引擎截断） | 允许的缩放上下限 |
| `user-scalable` | `yes`（默认）/`no` | 是否允许用户缩放 |
| `viewport-fit` | `auto`/`contain`/`cover` | 刘海屏适配；`cover` 时配合 `env(safe-area-inset-*)` |
| `interactive-widget` | `resizes-visual`（默认）/`resizes-content`/`overlays-content` | 软键盘弹出时缩放哪个视口（Chrome 108 起支持，其他浏览器见 MDN 兼容表） |

```html
<!-- 标准写法 -->
<meta name="viewport" content="width=device-width, initial-scale=1">
```

**边界与代价**：

- **iOS 10 起 Safari 无视 `user-scalable=no` 与 min/max-scale**（MDN 明确记载），这是可访问性优先的产品决策——想靠禁缩放实现"设计还原"在 iOS 上做不到，也不该做（WCAG 1.4.4 要求 200% 缩放可用）。
- `width=device-width` 不写时，`vw`/媒体查询都基于 980px 虚拟视口计算——"手机上明明很窄却命中了桌面断点"是这行缺失的典型症状。
- viewport 只在移动端生效，桌面浏览器忽略它；`initial-scale=1` 在部分老安卓上与 `device-width` 的组合曾引发横竖屏切换计算错误，现代引擎已修复，不再需要为它加 hack。

**追问：为什么移动端不写 viewport 页面会"自动缩小"？** 期望答案：历史兼容——移动浏览器用约 980px 虚拟视口渲染旧版桌面页面再整体缩放展示；写 `width=device-width` 才把布局视口切回真实设备宽度。

### 3.4 meta description / robots / theme-color

**结论**：这三个是 `name`/`content` 结构的标准元数据名（WHATWG HTML §4.2.5.1/§4.2.5.2），作用对象分别是**搜索摘要、爬虫指令、浏览器 UI 配色**。

| 元数据名 | 作用 | 关键边界 |
| --- | --- | --- |
| `description` | 常被搜索引擎用作结果摘要（Google：不影响排名，仅影响摘要） | 与页面内容无关的 description 会被 Google 忽略改用页面文本 |
| `robots` | 页面级爬虫指令：`noindex`/`nofollow`/`noarchive`/`nosnippet`/`max-snippet:N`/`max-image-preview:*` 等 | 非 WHATWG 规范，是搜索引擎的约定（Google 文档为准）；对应 HTTP 头 `X-Robots-Tag` 可管非 HTML 资源 |
| `theme-color` | 浏览器 UI（地址栏/PWA 标题栏）配色 | WHATWG §4.2.5.1 登记；支持 `media` 属性按深浅色切换，且规范注明 media 只对 theme-color 有效 |
| `og:*` / `twitter:*` | 社交分享卡片（Open Graph / Twitter Card） | 约定俗成，不在 WHATWG 标准名清单内（见 7.2） |

```html
<meta name="description" content="面向全栈工程师的 HTML 骨架与语义化深度笔记。">
<meta name="robots" content="noindex, follow">   <!-- 不收录本页但继续爬链接 -->
<meta name="theme-color" content="#3c790a">
<meta name="theme-color" content="#000000" media="(prefers-color-scheme: dark)">
```

**边界与代价**：`robots` 是"指令"不是"请求"，但**只有被该搜索引擎尊重才生效**（抓取被 robots.txt 挡住时，meta robots 根本不会被读到——robots.txt 管"能不能来"，meta robots 管"来了怎么办"，两者不可互换）。

### 3.5 http-equiv 的现状：历史事故

**结论**：`http-equiv` 能用的指令极少且大多名不副实——WHATWG 原文直言 "pragma directives are almost entirely unrelated to HTTP headers… the name as being a historical accident"（WHATWG HTML §4.2.5.3）。现代页面只写 charset 声明、偶尔用 refresh 与 content-security-policy。

| pragma 指令 | 规范状态 | 说明 |
| --- | --- | --- |
| `content-type` | 合规 | 编码声明的老写法（与 meta charset 等价） |
| `default-style` | 合规 | 指定默认样式集，几乎无人用 |
| `refresh` | 合规但慎用 | `content="5"` 或 `"5;url=…"` 定时刷新/跳转；规范与 a11y 社区均建议改为服务端跳转（用户无法暂停定时跳转，WCAG 2.2.1 相关） |
| `x-ua-compatible` | 合规 | 唯一作用域是老 IE 的兼容模式（"encourages Internet Explorer to more closely follow the specifications"），现代浏览器忽略 |
| `content-security-policy` | 合规 | 用 meta 下发 CSP，见 [meta 与 CSP](html-and-security.md)；可用指令是 HTTP 头的子集（frame-ancestors、report-uri 不可用） |
| `content-language` | **不合规** | 规范明说改用 `lang` 属性 |
| `set-cookie` | **不合规** | 规范状态："Has no effect" |

**机制**：meta 的 pragma 处理发生在元素插入 DOM 时（每个 meta 只处理一次），且 `refresh` 的跳转依赖 document 处于完全活跃状态——后台标签页/预渲染里的定时刷新会被推迟。

**边界与代价**：`refresh` 跳转丢失 referrer、打断用户输入、无法被用户取消，且爬虫可能将其当作重定向信号；`x-ua-compatible` 对现代浏览器完全无效，写它唯一的意义是让校验器报错。绝大多数本应由"HTTP 头"做的事（缓存、编码、跳转、安全策略），在 2026 年的正确姿势都是**在服务端下发响应头**。

### 3.6 link：stylesheet / icon / canonical / preload

**结论**：`link` 是 head 里的"资源声明总线"，每种 `rel` 一条指令；本节讲结构与语义，preload 的加载细节与阻塞模型见 [解析、脚本加载与渲染阻塞](parsing-and-script-loading.md)。

| rel | 作用 | 规范锚点 |
| --- | --- | --- |
| `stylesheet` | 关联 CSS | WHATWG HTML §4.6.8.23 |
| `icon` | favicon（可带 `sizes`/`type`） | §4.6.8.9 |
| `canonical` | 声明规范化 URL | §4.6.8.4；link relation 本身定义于 RFC 6596 |
| `preload` | 提示浏览器尽早加载当前导航必需资源 | §4.6.8.20 |
| `modulepreload` | 预加载并解析 ES 模块图 | §4.6.8.12 |

```html
<link rel="stylesheet" href="/css/app.css">
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="canonical" href="https://example.com/docs/html-structure">
<link rel="preload" href="/fonts/noto.woff2" as="font" type="font/woff2" crossorigin>
```

**边界与代价**：

- `preload` 的 `as` 与 `crossorigin` 必须与最终使用方式完全一致，否则浏览器会**二次下载**（preload 一次、实际请求一次）；字体必须带 `crossorigin`，即使同源。细节与取舍见兄弟专题。
- `canonical` 解决的是"同一内容多个 URL"（带参数、分页、http/https 并存）指向权威版本的信号——它是对搜索引擎的**提示**而非强制（Google 官方口径），且各 URL 本身必须是可抓取的、非 noindex 的页面，否则 canonical 无效。

### 3.7 base：最强且最危险的一行

**结论**：`<base href="…">` 修改**全文档所有相对 URL 的解析基准**，连带改变 `#锚点` 链接的目标——规范给了它三条硬规则，违反任何一条都会造成"所有链接悄悄指错地方"。

**机制**（WHATWG HTML §4.2.3 原文要点）：

1. "一个文档不得有超过一个 base 元素"；
2. "base 必须有 href 或 target 之一"；
3. "**带 href 的 base 必须出现在树中任何以 URL 为值的属性元素之前**；多个带 href 的 base，只有第一个生效"。

**边界与代价（三个经典坑）**：

- **锚点失效**：`<a href="#top">` 属于相对 URL，解析结果是 `base的URL#top`——当 base 指向别的域名/路径时，点锚点会直接**整页跳走**而不是页内滚动。SPA 混用 `<base>` 与 hash 路由时必炸。
- **位置敏感**：base 之后才解析到它没有意义——写在任何 `<link>`/`<script src>`/`<img>` 之后等于没写（规范那句"必须出现在任何 URL 属性元素之前"是解析期要求）。
- **`target` 全局污染**：`<base target="_blank">` 会给全页所有无 target 的链接与表单设定默认浏览上下文，行为隐式且难排查。

```html
<!-- 可运行：把第二行 href 改成任意其他 URL，再点页内锚点，观察整页跳走 -->
<!DOCTYPE html>
<base href="https://example.com/docs/">
<a href="#top">页内锚点</a>
<div style="height: 200vh"></div>
<h2 id="top">TOP</h2>
```

**实践**：单页应用与文档站里，除非真的需要统一改写资源前缀（构建期注入），否则**不写 base**；必须写时，放 head 最顶（title 之前不行——title 必须存在，但 base 应紧随其后、先于其他资源）。

### 3.8 style 与 script 放 head 还是 body

**结论**：CSS 进 head、JS 默认 `defer` 也进 head——这不是风格偏好，而是渲染管线对"样式先于内容、脚本不阻塞解析"的要求。

**机制**：

- CSS 放 head 保证**首屏样式先于内容可用**（否则 body 里的样式会让首屏经历 FOUC：无样式闪烁）；`<style>` 元素本身在 WHATWG 中归为 metadata content（§4.2.6），但解析器对 body 内的 style 也按正常元素处理，各校验器对"body 内 style"的合规口径不一——关键 CSS 内联、其余外链，是工程上的稳妥解。
- 无 `defer`/`async` 的经典脚本在解析中**同步执行并阻塞后续解析**；放 head 会推迟首屏，放 body 末尾是老办法，现代正解是 head + `defer`（保持依赖顺序）或 `async`（独立脚本）。完整解析/阻塞模型、preload 扫描与 module 预加载见 [解析、脚本加载与渲染阻塞](parsing-and-script-loading.md)。

**边界与代价**：`<script type="module">` 天生 defer，放哪里都不阻塞解析；`<link rel="stylesheet">` 在部分浏览器中会阻塞其**后续**兄弟节点的渲染而非解析——这也是"关键 CSS 内联 + 非关键 CSS 异步加载"方案的依据（细节归兄弟专题）。

**追问：head 里放脚本一定坏吗？** 期望答案：不带 defer/async 的同步脚本坏在阻塞解析；module 与 defer 脚本放 head 反而是最佳实践——争议只在"同步脚本"上。

---

## 4. 语义化标签体系

### 4.1 先分清两套"分类"

**结论**：语义化的依据是规范给每个元素的三样东西——**内容分类**（决定它能放哪）、**默认 ARIA 语义**（决定它对辅助技术是什么）、**内容模型**（决定它能装什么）。讨论"该用哪个标签"时，看的不是外观（CSS 随便改），而是这三样。

**机制**（WHATWG HTML §3.2.5.2 Kinds of content 摘要）：

| 分类 | 含义 | 典型成员 |
| --- | --- | --- |
| Metadata content | 只进 head 的元数据 | title、meta、link、style、base |
| Flow content | 文档流里合法的大类 | 几乎所有 body 可见元素 |
| Sectioning content | 定义"分区"的容器 | article、section、nav、aside |
| Heading content | 分区标题 | h1~h6、hgroup |
| Phrasing content | 段落内联文本 | span、a、em、strong、time、mark |
| Embedded content | 引入外部资源 | img、video、iframe、canvas |
| Interactive content | 用户可交互 | a（有 href）、button、input、select、textarea、details、embed、iframe、img（有 usemap）、audio/video（有 controls）；dialog 不在此分类（天然可交互） |
| Palpable content | "可感知"内容：有文本/媒体/控件 | 大多数 flow 元素（含 div、iframe、img）；元素为空是 general rule 的例外（如待脚本填充的占位） |

**边界与代价**：这套分类是 **HTML 层的合法性约束**（"这个元素能不能放在那里"），与 CSS 的 display 分类（块级/行内）完全是两个维度（见第 5 章）——面试里把两者混为一谈是常见扣分点。

### 4.2 分区元素：语义与典型误用速查

**结论**：header/nav/main/aside/footer/address 各有明确语义边界，误用大多是"按外观选标签"造成的。

| 元素 | 规范语义（WHATWG 锚点） | 典型误用 |
| --- | --- | --- |
| `header` | 一组导言性/导航性内容，通常含标题，但不要求（§4.3.8） | 当"页面顶栏"专用容器——它也可以是 article 的导语 |
| `nav` | 导航链接的分区：站点导航、目录、分页 | 侧栏里每一条链接列表都包 nav；页脚的少量法律链接一般不需要 nav |
| `aside` | 与主内容**可分离但间接相关**的内容：侧栏、广告、引注 | 把"主内容里顺带的补充"当 aside（它应"可被拿掉而不损伤主内容"） |
| `footer` | 最近的分区祖先或 body 的页脚：作者、版权、相关链接 | 全站页脚必须包 footer 没错，但 footer 里嵌套 footer/address 有约束 |
| `address` | **联系信息**：其最近的 article 或 body 祖先的联系信息（§4.3.10） | 规范明文禁止表示任意地址（如快递地址）——那是 `p` |
| `main` | 文档的**主导内容**（dominant contents）（§4.4.14） | 页面里出现多个可见 main；main 嵌套在不合法的祖先里 |

三条硬性约束（均出自规范原文）：

1. **main 唯一**："A document must not have more than one main element that does not have the hidden attribute specified"——同一文档最多一个**可见** main（隐藏的可以用于模板场景）。
2. **main 的祖先受限**："A hierarchically correct main element is one whose ancestor elements are limited to html, body, div, form without an accessible name, and autonomous custom elements"——main 不能被 article/section/aside 等包住。
3. **address 不得表示任意地址**：它只承载"最近 article/body 的联系方式"。

```html
<!-- 可运行：典型页面骨架 -->
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>HTML 骨架与语义化</title>
</head>
<body>
  <header>
    <nav aria-label="主导航"><!-- aria-label 区分多个 nav --></nav>
  </header>
  <main>
    <article>
      <h1>文章标题</h1>
      <section>
        <h2>第一节</h2>
        <aside>与本节相关的补充说明</aside>
      </section>
    </article>
  </main>
  <footer>
    <address>联系：<a href="mailto:me@example.com">me@example.com</a></address>
  </footer>
</body>
</html>
```

### 4.3 section vs article vs div：怎么选

**结论**：三者的判据一句话——**article 问"能不能独立分发"，section 问"会不会出现在大纲里"，都不满足就 div**。

**机制**（规范原文为判据）：

- article（§4.3.2）："represents a complete, or self-contained, composition… **independently distributable or reusable, e.g. in syndication**"——论坛帖、博客文、评论、商品卡；嵌套 article 表示"内层与外层内容相关"（评论之于博文）。
- section（§4.3.3）："represents a generic section… a **thematic grouping of content, typically with a heading**"，且规范给出可执行判据："The section element is not a generic container element… **A general rule is that the section element is appropriate only if the element's contents would be listed explicitly in the document's outline**"——"这段内容会不会被明确列进大纲/目录"。
- div（§4.4.16）：没有任何语义的通用容器，规范鼓励"仅为样式或脚本便利时使用 div"。

```mermaid
flowchart TD
    A["一个内容容器"] --> B{"内容能独立成篇分发<br/>（RSS 项/评论/卡片）?"}
    B -- 是 --> C["article"]
    B -- 否 --> D{"它在大纲/目录里<br/>应该作为一节出现<br/>且通常有标题?"}
    D -- 是 --> E["section（通常配 h2~h4）"]
    D -- 否 --> F["div（纯样式/脚本容器）"]
    C --> G{"里面还有子话题<br/>要进大纲?"}
    G -- 是 --> E
```

规范还在 §4.3.12.1（Article or section?）给出对照示例：有标题、可独立分发 → article；只在大纲里占一节 → section。**边界与代价**：section 无标题也算合法，但"a thematic grouping… typically with a heading"意味着无标题 section 会损失语义；为凑语义把每个 div 换成 section，只会稀释大纲（见 8.2）。

### 4.4 h1-h6 与"大纲算法之死"

**结论**：HTML5 时代的"文档大纲算法"（让每个 section 里的 h1 自动降级）**从未被任何浏览器或读屏实现**，WHATWG 已于 **2022 年 7 月 1 日**从规范中正式移除（PR #7829）；现行规则回到朴素形态：**按 h1→h6 的数字表达层级，不得跳级下降，页面至少应有一个 1 级标题**。

**机制（时间线，全部可核验）**：

1. HTML5 草案引入大纲算法：sectioning content 嵌套层级决定标题有效级别，作者理论上可以全页只用 h1。2013 年起 Adrian Roselli 等人持续指出"没有浏览器实现"；W3C 在 2014 年的 HTML5 推荐标准里就已加了警告框。
2. 2022-04-17，Steve Faulkner 提交 [whatwg/html PR #7829](https://github.com/whatwg/html/pull/7829)（"replace current outline algorithm with one based on heading levels"），**2022-07-01 由 Domenic 合并**：删除大纲算法章节、重写 hgroup 定义、清理相关示例。
3. 现行规范新增 **§4.3.11 Headings and outlines**，替代性规则（原文要点）：
   - "The outline is all headings in a document, in tree order"——大纲就是**树序中的全部标题**，不再有 section 换算；
   - "If a document has one or more headings, at least a single heading within the outline **should** have a heading level of 1"——至少一个 h1（should 级别）；
   - "**Each heading following another heading lead in the outline must have a heading level that is less than, equal to, or 1 greater than lead's heading level**"——后继标题比前驱**下降至多 1 级**，这是 **must** 级合规要求：规范自带反例 `h1 → section → h3` 是不合规的，改成 `h2` 即合规。

```html
<!-- 不合规：从 h1 直接跳到 h3（下降超过 1 级）， WHATWG HTML §4.3.11 自带反例 -->
<body>
  <h1>Apples</h1>
  <p>Apples are fruit.</p>
  <section><h3>Taste</h3></section>   <!-- ❌ -->
</body>

<!-- 合规写法 -->
<body>
  <h1>Apples</h1>
  <p>Apples are fruit.</p>
  <section><h2>Taste</h2></section>   <!-- ✅ -->
</body>
```

**边界与代价**：

- "一页可以有多个 h1 吗"的历史答案（HTML5 允许，因为每个 section 的 h1 会被算法降级）随算法一起作废；现行实践（MDN、a11y 指南一致）：**一页一个 h1 描述页面主题**，其余层级按序下降，跳级下降违反 must 规则、也破坏读屏的大纲导航。
- 规范同时给出了 `headingoffset` 属性（§4.3.11.1 Heading levels & offsets）用于给后代标题偏移层级——这是大纲算法死后重新探索的"嵌入组件标题"方案，截至本文写作处于规范早期，**浏览器兼容性未验证**，暂勿依赖。
- hgroup 的现行定义（§4.3.7）：把一个 h1~h6 与若干"副标题/替代标题/tagline"的 p 分组——它**不再影响大纲**，只是标题+副标题的语义包装。

**追问：section 里的 h2 放到别处变成 h1 有影响吗？** 期望答案：2022 年后没有——大纲只看标题数字本身；读屏与 SEO 读到的就是字面层级，所以层级必须写对，而不是指望容器换算。

### 4.5 行内语义元素：time / mark / data / details

**结论**：语义化不止分区标签，行内语义元素解决的是"机器可读"问题——把人读的内容配上机器读的值。

| 元素 | 规范语义 | 关键约束（WHATWG 锚点） |
| --- | --- | --- |
| `time`（§4.5.14） | 内容 + datetime 属性中的**机器可读**日期/时间/时长 | 无 datetime 时不得有元素后代（原文："A time element that does not have a datetime content attribute must not have any element descendants"）；不能用于模糊时间（"昨天"） |
| `mark`（§4.5.23） | 因**与当前上下文相关**而被高亮的文本 | 不是视觉强调：引文里标出当前查询命中词、搜索结果标关键词；一般强调该用 em/strong |
| `data`（§4.5.13） | 通用"内容+机器值"组合 | value 属性承载机器值 |
| `details`/`summary`（§4.11.1/4.11.2） | 原生披露控件，零 JS 手风琴 | `name` 属性分组互斥开合；同一 name 组同时 open 多个时，仅源序第一个保持 open，其余 open 被移除（UA 行为） |

```html
<!-- 可运行：零 JS 手风琴（details name 兼容：Chrome/Edge 120+、Firefox 130+、Safari 17.2+） -->
<details name="faq" open>
  <summary>什么是怪异模式？</summary>
  <p>DOCTYPE 缺失或错误时浏览器采用的兼容渲染模式。</p>
</details>
<details name="faq">
  <summary>为什么语义化影响 SEO？</summary>
  <p>见 <time datetime="2026-07">2026 年 7 月</time> 的爬虫渲染机制一节。</p>
</details>
```

**边界与代价**：`details` 的开合状态由 `open` 属性承载（JS/CSS 都按它判断），但同一 `name` 组内手动同时设置多个 `open` 只有第一个生效——用 CSS 动画手风琴时注意 `::details-content` 等新伪元素兼容性（Chrome 131+ 等，以 MDN 为准）。`figure`/`figcaption`（§4.4.12/4.4.13）用于"自包含、可从正文独立引用"的插图块：figcaption 必须是 figure 的第一个或最后一个子元素。

### 4.6 为什么 div+span 一把梭会伤害 SEO 与可访问性

**结论**：div/span 没有默认 ARIA 语义——读屏看到的是"无角色容器+文本"，爬虫看到的是"无层级结构+文本"；内容还在，**结构信息归零**。

**机制**：

- 读屏用户的两大导航手段——按标题跳转（heading navigation）、按地标跳转（landmark：main/nav/header/footer…）——都依赖默认语义；全 div 页面两者皆失，只能逐行线性听读。
- 爬虫的标题/分区权重分配、摘要生成、结构化理解都参考标签语义与层级；无层级的长文（尤其配合 4.4 的规则）等于放弃"哪句话是主题"的信号。
- 具体量化：div/span 一把梭不影响"页面能不能渲染"，影响的是**不渲染 UI 时的三个消费者**——读屏、爬虫、以及未来的任何"按结构理解 DOM"的工具（阅读模式、翻译分段、AI 摘要）。

**边界与代价**：语义化不是性能优化，不会让页面变快；它的收益在"非视觉消费"，属于**结构债**——平时无感，在 SEO 审计与无障碍验收时一次性结账。

---

## 5. 行内 / 块级 / 行内块：历史分类与现代视角

### 5.1 历史分类的由来

**结论**："块级/行内"是 **CSS2.1 时代的 display 初值分类**，不是 HTML 分类——HTML 元素没有"块级元素"这种类别，只有"该元素的 UA 默认 display 是什么"。

**机制**：CSS2.1 把格式化对象分为 block-level box 与 inline-level box（CSS2.1 §9.2），浏览器按元素类型给 UA 默认样式：div/p/h1 → block，span/em → inline，img → inline。所谓"`<div>` 是块级元素"，准确表述是"div 的 UA 样式表给了 `display: block`"——CSS 一改（`span { display: block }`）就变了，而 HTML 语义不变。

### 5.2 display 的现代双轴视角

**结论**：CSS Display Level 3 把 display 拆成**外部（outer，参与哪种格式化上下文）+ 内部（inner，子元素如何排布）两个轴**，行内块只是组合值的简称。

| 旧写法 | 双轴等价 | 外部 | 内部 |
| --- | --- | --- | --- |
| `display: block` | `block flow` | block | flow |
| `display: inline` | `inline flow` | inline | flow |
| `display: inline-block` | `inline flow-root` | inline | flow-root |
| `display: flex` | `block flex` | block | flex |

**边界与代价**：`inline-block` 的本质是"外部行内参与行内流、内部生成独立 BFC（flow-root）"——这解释了它的两个经典行为：能设宽高（因为有独立格式化上下文），但基线对齐仍按行内规则（见 5.3）。`flow-root` 单值是"生成 BFC 的块盒"的显式写法（清除浮动/防 margin 穿透的现代表达）。

### 5.3 替换元素（replaced elements）为什么特殊

**结论**：img/input/video/iframe 这类**替换元素**的内容"不在 CSS 格式化模型的作用域内"，由外部资源决定外观与**固有尺寸**（intrinsic dimensions）——这是行内替换元素能设宽高、无基线、伪元素不生效的统一根因。

**机制**（MDN《Replaced element》/CSS Images 模块口径）：

- 定义："an element whose representation is **outside the scope of CSS**"——CSS 管它的盒子位置尺寸，管不了它的"内部内容"（img 的像素、iframe 的文档）。
- 只有替换元素有**固有宽高与固有比例**；CSS 尺寸算法会按"指定尺寸 > 固有尺寸 > 300×150 默认对象尺寸"兜底（`object-fit`/`object-position` 调整内容盒适配）。
- **img 没有基线**：MDN img 页原文——行内格式化上下文中 `vertical-align: baseline` 时"图片的底边被放在文本基线上"，底边到行盒底部那段 descender 空隙就是经典的"图片下面多几像素"问题。

```html
<!-- 可运行：div 行高 0 或 img 改块级，空隙消失 -->
<!DOCTYPE html>
<style>
  .a { font-size: 16px; line-height: 1.4; background: #fee; }  /* 有空隙 */
  .b { font-size: 16px; background: #efe; }
  .b img { display: block; }                                    /* 无空隙 */
  .c img { vertical-align: middle; }                            /* 或改对齐 */
</style>
<div class="a">文本<img src="x.png" width="40" height="40" alt="x"></div>
<div class="b"><img src="x.png" width="40" height="40" alt="x"></div>
<div class="c">文本<img src="x.png" width="40" height="40" alt="x"></div>
```

**边界与代价**：替换元素是"某些场合"的宽高特例（input 按 type 不同行为各异）；canvas/object/video 同理。`::before/::after` 在替换元素上不生效（没有内容盒可插入伪元素）——给 img 加装饰应该包一层容器。

### 5.4 HTML 内容分类 vs CSS 分类：一张表说清

| 维度 | HTML 内容分类（§3.2.5.2） | CSS display 分类 |
| --- | --- | --- |
| 管什么 | 元素**能否出现在某处**（解析与校验合法性） | 盒子**如何参与布局** |
| 谁决定 | HTML 规范按元素定义，CSS 改不了 | UA 默认样式 + 作者样式 |
| 典型例子 | img 属于 flow + phrasing + embedded + palpable | img 默认 `display: inline`（替换元素） |
| 是否随 CSS 变化 | 永不 | 随时可以 |
| 面试误区 | 把"span 是行内元素"当 HTML 属性 | 准确说法：span 的 UA 默认 display 是 inline |

**追问：img 是行内元素还是块级元素？** 期望答案：都不是——它是**替换元素**，UA 默认 display 为 inline，但尺寸由固有尺寸决定（类似 inline-block 的表现）；在 HTML 内容分类里它同时属于 flow/phrasing/embedded/palpable。"行内/块级"是 CSS 视角的描述。

---

## 6. 全局属性

### 6.1 全局属性全表

**结论**：全局属性（WHATWG HTML §3.2.6 及 §6）是"可以写在任何 HTML 元素上"的属性；除了经典的 id/class/style，现代 HTML 已把它扩到交互、编辑、行为控制一层。

| 属性 | 规范锚点 | 一句话语义 | 备注 |
| --- | --- | --- | --- |
| `id` / `class` | §3.2.6（DOM 定义） | 唯一标识 / 类别组 | id 无格式限制（可为纯数字），但 CSS 选择器里要转义；文档内必须唯一 |
| `style` | §3.2.6.5 | 内联样式 | 优先级高于除 `!important` 外的规则；CSP `style-src` 可禁内联 |
| `data-*` | §3.2.6.6 | 自定义数据 | 见 6.2 |
| `hidden` | §6.1 | 内容不可见 | 见 6.3 |
| `contenteditable` | §6.8.1 | 内容可编辑 | 见 6.4 |
| `inert` | §6.3.2 | 子树"钝化" | 见 6.4 |
| `lang` / `dir` | §3.2.6.2/§3.2.6.4 | 语言 / 方向 | 见 2.2；`dir=auto` 按首个强方向字符 |
| `translate` | §3.2.6.3 | 是否应被翻译 | `no` 提示翻译引擎跳过（品牌名/代码）；各翻译实现尊重程度不一（未逐一验证） |
| `autofocus` | §6.6.7 | 页面加载/弹层展示时自动聚焦 | 已是全局属性；在 dialog/popover 内时随弹层展示聚焦 |
| `tabindex` | §6.6.3 | 焦点参与与顺序 | `-1` 可编程聚焦不入 Tab 序；正整数弃用 |
| `title` | §3.2.6.1 | 提示文本（tooltip） | 不是 a11y 替代品——多数触屏/键盘用户读不到 |
| `popover` | §6.12 | 声明式弹层 | 较新特性（Baseline 2025），见 Web Components 专题 6.2 |

### 6.2 data-* 与 dataset：命名规则的边界

**结论**：`data-*` 的属性名规则是"XML 名 + 三个禁令"，读取时经 `dataset` 做**连字符→驼峰**转换——转换算法有边界 case，不是简单 `toLowerCase`。

**机制**（WHATWG HTML §3.2.6.6）：

- 命名禁令：不得以 `xml` 开头（任何大小写）、不得含冒号、**不得含大写 ASCII 字母**——HTML 文档里属性名会自动 ASCII 小写化，所以写了 `data-Foo` 也会变成 `data-foo`。
- 读取算法：去掉 `data-` 前缀后，"对每个**后随 ASCII 小写字母的 U+002D**，删除连字符并把后继字母转 ASCII 大写"——规范原文示例 `data-foo-bar=""` → `element.dataset.fooBar`。

```js
// 浏览器控制台可运行
const el = document.createElement('div');
el.setAttribute('data-foo-bar', '1');
el.setAttribute('data--foo', '2');   // 双连字符：'-' 后是小写字母 → 仍转驼峰
el.setAttribute('data-foo-', '3');   // 尾部连字符后无字母 → 保留
el.dataset;   // DOMStringMap { fooBar: '1', Foo: '2', 'foo-': '3' }
```

**边界与代价**：`dataset` 只反映**该元素**的 data-* 属性（不含子元素）；数值 key（`data-1`）与多连字符 edge case 会让 camelCase 出现 `1`、`Foo` 这类非直觉键名——跨团队约定数据形状时，键名只用 `[a-z0-9]` 加单连字符最安全。

### 6.3 hidden：不止 display:none

**结论**：`hidden` 是**枚举属性**（§6.1），值 `hidden`（默认）与 `until-found`：前者纯隐藏，后者"隐藏但可被页内查找命中，命中时自动展开"——这是"折叠内容懒渲染"的原生方案。

**机制**：

- UA 样式给 `[hidden]` `display: none`（until-found 时 `content-visibility: hidden`）——**它是 UA 规则，会被作者样式的 display 覆盖**：`display: flex` 的类写在同一个元素上会"压过" hidden，这是最常见的 hidden 失效 bug。
- `until-found` 语义：内容不渲染但可被浏览器的 find-in-page 检索，找到时派发 `beforematch` 事件并把元素变为可发现状态——浏览器兼容：Chrome 102+ 最早支持，Firefox/Safari 补齐较晚（以 MDN 最新兼容表为准）。

```html
<!-- 可运行：hidden 与 CSS 的覆盖关系 -->
<div hidden style="display: flex">我仍然可见 —— style 覆盖了 UA 的 display:none</div>
<div hidden>我不可见</div>
```

**实践**：要么不给带 hidden 的元素设 display（用条件渲染），要么全局兜底 `[hidden] { display: none !important }`；"折叠且可搜索"的场景才用 `until-found`，纯隐藏用默认值。

### 6.4 contenteditable 与 inert

**结论**：两者都是行为开关——`contenteditable` 把子树变为编辑器，`inert` 把子树整体"钝化"（不可点、不可聚焦、对辅助技术隐藏）。

**机制**：

- `contenteditable`（§6.8.1）是枚举属性：`true`/`false`/`plaintext-only`（仅允许纯文本编辑，富文本格式被禁），缺省值 `inherit`（沿父级继承，根因是编辑性按子树传递）。`plaintext-only` 较新，各浏览器支持进度不一（以 MDN 兼容表为准）。
- `inert`（§6.3.2）让子树进入"inert subtree"：指针事件命中失效、焦点被移除且不可再聚焦、对可访问性 API 不可见。典型场景：模态弹层后面的页面主体应 inert（`showModal` 的 dialog 会自动 inert 化页面其余部分），抽屉、画布局部冻结同理。

```html
<!-- 可运行：inert 后按钮点不动、Tab 跳不过去、读屏跳过 -->
<div inert>
  <button>点不到我</button>
</div>
<button>能动</button>
```

**边界与代价**：兼容性（规范 MDN 注解实测数据）：inert **Firefox 112+、Safari 15.5+、Chrome 102+** 全线可用，可放心作为基线；inert 是"可见性"的语义版本——用 CSS `visibility` 模拟仍会被 AT 读到，inert 一次解决事件+焦点+AT 三件事。

### 6.5 autofocus / tabindex / translate：小属性的大边界

**结论**：这三个属性共同决定"焦点与翻译"两个非视觉行为，每个都有反直觉的默认值。

| 属性 | 结论 | 边界 |
| --- | --- | --- |
| `autofocus` | 全局属性；页面加载或 dialog/popover 展示时自动聚焦 | 多个 autofocus 时按文档序取第一个；对搜索框/表单首字段有用，但会打断读屏用户的上下文（慎用于非表单页） |
| `tabindex` | `0` 加入 Tab 序、`-1` 可编程聚焦不入 Tab 序、正整数不推荐 | 正值破坏自然顺序，a11y 审计必扣分；详见 [语义化与可访问性](accessibility-and-aria.md) |
| `translate` | `yes`/`no` 提示机器翻译是否处理该子树 | 品牌名、代码、未发布的字符串标 `no`；各翻译引擎对它的尊重程度不一（未逐一验证） |

---

## 7. SEO 实践：让爬虫与分享卡片读懂你的结构

### 7.1 爬虫怎么消费 HTML 结构

**结论**：现代主流爬虫会**渲染页面**（Googlebot 基于 Chromium 内核），所以它看到的是解析+执行 JS 之后的 DOM——语义化标签对 SEO 的意义不是"魔法加分"，而是**给渲染后的 DOM 提供可解释的层级与主题信号**。

**机制**：

- 标题层级（h1~h6 按 4.4 的现行规则写对）是爬虫判断"每节主题"的第一信号；landmark（main/nav/header/footer）帮助区分"主内容 vs 模板"。
- `img` 必须有 `alt`（装饰图用 `alt=""`），链接用带 href 的 `a`（`onclick` 跳转的 div 不是链接，爬虫不跟进）。
- 渲染有成本与延迟：JS 渲染的内容进入索引的速度慢于静态 HTML；社交平台的分享卡片爬虫（OG 消费方）**多数不执行 JS**——SPA 的 OG 标签必须服务端输出（见 8.3）。

### 7.2 meta description / OG / Twitter Card

**结论**：三者都是"给机器看的页面摘要"，作用面不同：description 给搜索摘要，OG 给社交卡片，Twitter Card 给 X（Twitter）卡片并回退读取 OG。

```html
<!-- 搜索摘要：Google 口径——description 不参与排名，只常被用作摘要 -->
<meta name="description" content="一句话卖点 + 核心内容概要，120~160 字符为宜。">

<!-- Open Graph（ogp.me 约定；不执行 JS 的爬虫只能读 SSR 输出的这些标签） -->
<meta property="og:title" content="文档结构、head 与语义化">
<meta property="og:description" content="DOCTYPE、head 全家桶与语义化标签的机制与边界。">
<meta property="og:image" content="https://example.com/cover.png">
<meta property="og:url" content="https://example.com/docs/html-structure">

<!-- Twitter Card：name 前缀；未提供时回退 og:* -->
<meta name="twitter:card" content="summary_large_image">
```

**边界与代价**：OG 标签是事实标准而非 WHATWG 标准名（§4.2.5.2 的"Other metadata names"机制允许扩展名注册，各平台各自注册 `og:`/`twitter:`）；`og:image` 建议给绝对 URL 与明确尺寸，很多平台不做相对路径解析。

### 7.3 JSON-LD 结构化数据

**结论**：结构化数据的标准载体是 **schema.org 词表 + JSON-LD 语法**——一个 `<script type="application/ld+json">` 块，Google 官方推荐这种单块、可程序化生成的形式。

```html
<!-- 可运行：把这段放进任意页面，用 Google Rich Results Test 校验 -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "文档结构、head 与语义化",
  "datePublished": "2026-11-30",
  "author": { "@type": "Person", "name": "rongyu" }
}
</script>
```

**边界与代价**：JSON-LD 描述的实体必须与页面可见内容一致，夸大标注（评价数、库存）违反搜索引擎的结构化数据政策会被人工处罚；JSON-LD 是"补充信号"，不能替代语义化标签。

### 7.4 canonical 与多 URL 收敛

**结论**：`<link rel="canonical">`（WHATWG §4.6.8.4，link relation 见 RFC 6596）向搜索引擎声明"这组重复 URL 的权威版本"，配合 robots meta 与 hreflang 构成收录控制三件套。

**机制**：canonical 是**强烈信号而非命令**（Google 官方口径）；它必须指向可抓取、非 noindex、协议一致的 URL；跨域 canonical 合法（ syndication 场景）。**边界**：分页列表用 `rel=next/prev` 已被 Google 弃用（2019 年宣布停止支持），分页的收录策略应靠 URL 设计与 canonical 自指向解决。

---

## 8. 边界与实践

### 8.1 语义化不是不用 div

**结论**：**无语义容器是合法且必要的**——div/span 的规范定位就是"没有合适语义元素时的通用容器"；语义化的反面是"乱用语义"，不是"用 div"。

**机制**：规范在 div（§4.4.16）与 section（§4.3.3）的描述里都明确鼓励：仅为样式/脚本便利时用 div。判断路径就是 4.3 的决策树；真正要避免的是两种极端：**全 div**（结构信息归零）与**全 section/article**（语义稀释，见 8.2）。

### 8.2 过度语义化与伪语义

**结论**：把每个 div 都换成 section，或给所有元素补 role，都是在制造噪音——语义的信号强度取决于**稀缺性**。

**机制**：

- 无标题的 section 违反"typically with a heading"的规范建议，读屏大纲里出现一堆无名分区；
- 给 div 加 `role="section"` 属于"伪语义"——多数场景应直接用原生元素，确需用 div 补 role 的时机与守则（如 list/grid/tab 等原生缺失模式）见 [语义化与可访问性](accessibility-and-aria.md)；
- `<p><div>…</div></p>` 这类结构会被解析器强制"校正"（div 闭合 p），写出合法但非预期的 DOM——校验器能提前抓出这类问题。

### 8.3 SPA 下的 title/meta 管理

**结论**：SPA 默认只有一份静态 title/OG——路由切换不更新 title 损害标签页/收藏/读屏报告，**社交卡片爬虫不执行 JS**，前端改的 OG 标签几乎全部无效。

**机制**：

- JS 更新 `document.title` 对浏览器 UI 与读屏生效（读屏把 title 变化当页面导航信号），但对爬虫与分享卡片不生效；
- 解法按部署形态排序：SSR/SSG 框架首屏输出完整 head（最优）；预渲染兜底无 SSR 的营销页；纯 CSR 项目的 OG 卡片只能接受或引入独立渲染服务；
- 服务端下发时注意：title/description/OG 按路由维护在路由配置里，避免"全站一个 title"与"OG 图丢失"两个最常见的 SEO 事故。

**追问：为什么 Googlebot 能看懂 SPA，微信/Slack 卡片却不行？** 期望答案：Googlebot 用无头 Chromium 渲染且进索引有延迟；多数社交分享爬虫只做一次静态抓取，不执行 JS——所以"谷歌能看到"不等于"分享卡片正确"。

---

## 9. 高频追问集

**Q1：article 和 section 怎么选？**
期望答案：article 问"内容是否完整、可独立分发/复用（syndication）"，section 问"是否是有标题的主题分组、应出现在大纲里"；两者都不满足用 div。规范判据原文：section 仅当"其内容会被明确列进文档大纲"时才合适（WHATWG §4.3.3）。

**Q2：main 能有几个？**
期望答案：规范原文——文档不得有多个**未带 hidden** 的 main；且 main 的祖先只允许 html/body/div/无名 form/自定义元素（hierarchically correct main），不能包在 article/section/aside 里。

**Q3：h1 一页只能有一个吗？**
期望答案：规范不强限（"至少应有一个 1 级标题"是 should），但历史答案里"多个 h1 没问题"依赖的大纲算法**从未实现且已于 2022 年 7 月从规范移除**（PR #7829）；现行最佳实践是每页一个 h1 描述页面主题，且标题跳级下降（如 h1→h3）是 **must 级不合规**（WHATWG §4.3.11）。

**Q4：不写 DOCTYPE 具体坏在哪？**
期望答案：解析器按 parse error 把文档置为 quirks 模式：IE5 式盒模型（width 含 padding/border）、表格字体重置（WHATWG §15.3.8）、li 标记位置 inside（§15.3.7）、首元素 margin 归零（§15.3.9）等系统性差异；怪异模式只保历史、无新特性。

**Q5：viewport 里不写 width=device-width 会怎样？**
期望答案：移动浏览器按约 980px 虚拟视口布局再整体缩小——文字过小、媒体查询按 980px 命中桌面断点、`vw` 单位与点击目标错位；`width=device-width, initial-scale=1` 是基准写法，另注意 iOS 10+ 无视 user-scalable=no/min/max-scale。

**Q6：head 里哪些是规范强制？**
期望答案：head 内容模型要求"恰好一个 title、至多一个 base"；charset 声明须在前 1024 字节且最多一份；base 若带 href 必须先于任何 URL 属性元素。其余皆为建议。

**Q7：http-equiv 还能用吗？**
期望答案：基本是历史遗留（规范自称 historical accident）；合规可用的只有 content-type（编码）、default-style、refresh（慎用）、x-ua-compatible（仅老 IE）、content-security-policy；content-language 与 set-cookie 已不合规。

**Q8：img 为什么默认行内却能设宽高？**
期望答案：img 是替换元素——内容在 CSS 格式化模型之外、有固有尺寸；UA 默认 display 是 inline，但尺寸走"指定尺寸>固有尺寸>300×150"的替换元素算法；它没有基线（底边贴文本基线，产生经典空隙）。

**Q9：hidden 属性为什么有时失效？**
期望答案：hidden 只是 UA 样式 `display:none`，被作者样式 display 值覆盖即失效；兜底 `[hidden]{display:none!important}` 或条件渲染。枚举值 `until-found`（Chrome 102+ 起步，其他浏览器后补）提供"隐藏但页内可搜索"语义。

**Q10：section 里为什么不用 h1？**
期望答案：不是"不能用"，而是没有意义——大纲算法已死，标题层级就是字面层级；section 里应写与全页层级衔接的 h2/h3，跳级下降违反 must 规则、读屏大纲导航也会错乱。

---

## 10. 参考资料

**规范（WHATWG HTML Living Standard，章节号按 2026-11 快照核对）**：<https://html.spec.whatwg.org/multipage/>

- 骨架与元数据：§3.2.5.2 Kinds of content、§3.2.6 Global attributes（§3.2.6.2 lang、§3.2.6.3 translate、§3.2.6.6 data-*）、§4.1.1 html、§4.2.1 head、§4.2.2 title、§4.2.3 base、§4.2.4 link、§4.2.5 meta（§4.2.5.1 Standard metadata names、§4.2.5.2 Other metadata names、§4.2.5.3 Pragma directives、§4.2.5.4 字符编码与 1024 字节规则）、§4.2.6 style
- 分区与分组：§4.3.1~§4.3.10 body/article/section/nav/aside/h1-h6/hgroup/header/footer/address、§4.3.11 Headings and outlines（含 headingoffset）、§4.3.12.1 Article or section?、§4.4.12/4.4.13 figure/figcaption、§4.4.14 main、§4.4.16 div、§4.5.13 data、§4.5.14 time、§4.5.23 mark、§4.6.8 Link types（§4.6.8.4 canonical、§4.6.8.9 icon、§4.6.8.20 preload、§4.6.8.23 stylesheet）、§4.11.1 details
- 交互与解析：§6.1 hidden、§6.3.2 inert、§6.6.3 tabindex、§6.6.7 autofocus、§6.8.1 contenteditable、§13.1.1 The DOCTYPE、§13.2 HTML parsing（quirks 模式判定与 parse error 表）
- 渲染与怪异模式：§15 Rendering（§15.2 quirks presentational hints、§15.3.7 Lists、§15.3.8 Tables、§15.3.9 Margin collapsing quirks、§15.4 Replaced elements）

**MDN（行为与兼容佐证）**：

- Quirks Mode and Standards Mode：<https://developer.mozilla.org/en-US/docs/Web/CSS/Quirks_Mode_and_Standards_Mode>
- meta viewport：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport>（字段表、iOS 10+ 缩放限制、CSS Viewport #viewport-meta 归属）
- Replaced element：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_images/Replaced_element_properties>；img 基线行为见 <https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img>
- details name 兼容：<https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details>（Chrome/Edge 120、Firefox 130、Safari 17.2）
- data-* 命名禁令：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/data-*>

**大纲算法移除（时间线证据）**：

- WHATWG PR #7829（Steve Faulkner 提交 2022-04-17，Domenic 合并 2022-07-01）：<https://github.com/whatwg/html/pull/7829>
- Adrian Roselli, *There Is No Document Outline Algorithm*：<https://adrianroselli.com/2016/08/there-is-no-document-outline-algorithm.html>
- CSS-Tricks Newsletter #297（2022-08，移除事件综述）：<https://css-tricks.com/newsletter/297-desks-dashes-document-outline-drama/>

**SEO 与协议文档**：

- Google 搜索摘要（meta description 口径）：<https://developers.google.com/search/docs/appearance/snippets>
- Google Robots Meta Tags：<https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag>
- Google 结构化数据入门：<https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data>
- Open Graph 协议：<https://ogp.me/>；RFC 6596（canonical link relation）：<https://datatracker.ietf.org/doc/html/rfc6596>
- CSS Viewport Module Level 1（#viewport-meta）：<https://drafts.csswg.org/css-viewport/#viewport-meta>

**兄弟专题（真正相关处）**：[总结](summary.md)、[解析、脚本加载与渲染阻塞](parsing-and-script-loading.md)（defer/async/preload/阻塞模型）、[语义化与可访问性](accessibility-and-aria.md)（role 时机、焦点管理）、[meta 与 CSP](html-and-security.md)（content-security-policy pragma、CSP 头）。

---

## 附：一页速记

**DOCTYPE 与渲染模式**
1. `<!DOCTYPE html>` 只是渲染模式开关（不进 DOM、不引用 DTD）；HTML 是 Living Standard，没有版本号可写。
2. 三种模式：no-quirks / limited-quirks / quirks；缺 DOCTYPE 或老式 DTD → quirks（parse error 表规定）。
3. 怪异模式差异：IE5 式盒模型、表格字体重置、li 标记 inside、首元素 margin 归零（WHATWG §15.3.7~15.3.9）。

**骨架与 lang**
4. html/head/body 可省略但解析器自动补齐；head 内容模型强制"恰好一个 title、至多一个 base"。
5. lang 按 BCP 47、沿树继承；影响读屏发音、CJK 字体形态、断词、`:lang()`、翻译——主语言必须写。

**head 全家桶**
6. charset 必须在前 1024 字节、最多一份，UTF-8。
7. viewport 管移动布局视口：不写 = 980px 虚拟视口整体缩放；iOS 10+ 无视 user-scalable=no。
8. robots meta 管单页收录（noindex/nofollow/nosnippet…），robots.txt 管"能不能来"，不可互换。
9. http-equiv 是历史事故：仅 charset/refresh/X-UA-Compatible 语境残留，content-language 与 set-cookie 不合规。
10. base 三规则：全文最多一个、必须有 href/target、带 href 必须先于一切 URL 属性元素；锚点链接按 base 解析（SPA 禁忌）。
11. link rel：stylesheet/icon/canonical/preload（§4.6.8.x）；canonical 是信号不是命令。
12. CSS 进 head 防 FOUC；JS 默认 head + defer/async（同步脚本才阻塞解析）。

**语义化**
13. article=可独立分发；section=会进大纲的主题分组（通常有标题）；都否 → div。
14. main：可见的最多一个，祖先仅限 html/body/div/无名 form/自定义元素。
15. address 只放联系信息；header/footer 不嵌套同级混乱结构；time 无 datetime 不得有元素后代；mark 是相关性高亮。
16. 大纲算法从未被实现，2022-07-01 由 PR #7829 移除；现行规则：树序标题、至少一个 1 级（should）、下降至多 1 级（must）。
17. div+span 一把梭 → 读屏失去标题/地标导航、爬虫失去层级信号；结构债在 SEO/a11y 验收时结账。

**显示与分类**
18. "块级/行内"是 CSS2.1 的 display 初值分类，不是 HTML 分类；现代 display 双轴：outer(inner)，inline-block = inline flow-root。
19. 替换元素（img/input/video/iframe）：内容在 CSS 模型之外、有固有尺寸、无基线（img 底边贴基线的空隙）、伪元素不生效。

**全局属性**
20. data-*：名禁 xml 开头/冒号/大写；dataset 按"连字符+小写字母→驼峰"，`data--foo` → `Foo`。
21. hidden 是枚举属性：默认 display:none（可被作者 display 覆盖——经典 bug）；until-found = 隐藏但页内可搜（Chrome 102+）。
22. inert 钝化子树（事件+焦点+AT 三杀），Firefox 112/Safari 15.5/Chrome 102+；dialog::showModal 自动 inert 化背后内容。
23. contenteditable 三态 true/false/plaintext-only（inherit 缺省）；autofocus 已全局化，dialog/popover 内随弹层聚焦。

**SEO**
24. Googlebot 用 Chromium 渲染，但社交卡片爬虫多数不执行 JS——OG 必须 SSR 输出。
25. description 不影响排名只影响摘要；JSON-LD（schema.org）是结构化数据推荐载体；canonical 是信号不是命令。

**一句话**
> DOCTYPE 决定"用什么规则渲染"，head 决定"机器如何消费这份文档"，语义化决定"非视觉消费者如何理解它"——三层各管一件事，缺哪层，哪类用户就替你还债。
