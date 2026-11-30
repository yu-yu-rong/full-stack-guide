# HTML 与前端安全：转义、CSP 与 iframe 隔离

> 一句话概括：前端 XSS 防御的所有手段都在回答同一个问题——**怎么保证"数据"永远不被当成"代码"**：输出转义在上下文层面切断、CSP 在资源层面设闸、iframe sandbox 在载体层面隔离、Trusted Types 在 API 层面把字符串注入汇收口成策略检查点；本文把每一层的机制、边界与代价讲到工程可落地。

预计阅读时间：大约 80 分钟

所属主题：[HTML 常见面试题总结](summary.md)

**版本基线**：本文以 **WHATWG HTML Living Standard** 与 **CSP Level 3**（2025~2026 浏览器稳定实现）为基线，核验锚点用 WHATWG/MDN/OWASP/web.dev 页面，浏览器兼容差异单独注明。本文是**防御性安全教学内容**：所有示例均为防御代码（转义函数、CSP 配置、sanitize 流程），面向 XSS 防御、CSP 配置与前端安全工程实践，不含任何攻击工具。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.2、3.1、6.1~6.2、9 | 三类 XSS、五个危险字符、`innerHTML` vs `textContent`、`noopener` 是什么 |
| 中级（1~3 年） | 全部，重点 2.3~2.4、4.1~4.3、5.1~5.4、8 | 按上下文转义、CSP 指令与 nonce、sandbox token、富文本 sanitize 流程 |
| 高级（3 年+） | 3.2~3.3、4.3~4.5、5.2、7、8.4、9 | DOM sink 全景、`strict-dynamic`、sandbox 自毁组合、Trusted Types 落地 |
| 选型/资深 | 2.4、4.3~4.4、7.4、8、9 | 防线分层与选型、CSP 迁移路径、TT 兼容策略、安全评审清单 |

目录：

1. XSS 基础：三类注入与一条路径
2. HTML 转义：实体、五个危险字符与输出上下文
3. DOM 写入 API 的风险分级
4. CSP：声明式资源防线
5. iframe 与嵌入隔离：sandbox、postMessage 与点击劫持
6. 链接安全：`target=_blank`、`window.opener` 与 `javascript:` URL
7. Trusted Types：把 DOM 注入汇收口成策略检查点
8. 工程实践：把防线落进日常
9. 高频追问集
10. 参考资料

---

## 1. XSS 基础：三类注入与一条路径

### 1.1 三类 XSS：存储型、反射型、DOM 型

**结论**：XSS（Cross-Site Scripting）的本质是**不可信数据被浏览器当成了代码执行**。按 payload 的传输路径分三类，三类的 payload 内容几乎一样，差别只在"数据从哪来、在哪一环落进 sink"。

| 类型 | payload 位置 | 服务器是否参与 | 典型场景 | 防御侧重 |
| --- | --- | --- | --- | --- |
| 存储型（Stored） | 持久化在服务端（评论、昵称、富文本公告） | **先存后取**，每个浏览者都中 | 恶意评论里藏脚本，所有打开详情页的人执行 | 输出转义 + 存入前 sanitize + CSP |
| 反射型（Reflected） | 本次请求中（URL 参数、表单值）被服务端**原样回显** | 参与本次响应 | 搜索词回显：`?q=<payload>` → 错误页把 q 打出来 | 输出转义 + 对外链参数不回显原文 |
| DOM 型（DOM-based） | 不进响应体，停留在 `location.hash`、`location.search`、`document.referrer`、`postMessage` 等前端 source | **完全不参与**，纯前端 | 前端路由读 hash 后 `innerHTML` 渲染 | 消灭不安全 sink、Trusted Types、CSP 兜底 |

**边界与代价**：这个分类是"按路径"分的，不是按 payload 分的——同一段 `<img src=x onerror=...>` 可以是任何一类。分类的实际价值在于**修复位置不同**：存储型要查入库链路，反射型要查服务端模板，DOM 型只能在客户端代码里找。OWASP 把"只查服务端、漏掉纯前端 sink"列为 DOM XSS 治理的头号盲区。

### 1.2 payload 从注入到执行的路径

**机制**：无论哪一类，走到最后都是同一条链：**source（不可信输入）→ 传输/存储 → sink（把数据当 HTML 解析或当 JS 执行的出口）→ 执行**。防线就是在这条链的每一环设卡：

```mermaid
flowchart TD
    A["不可信数据<br/>评论 / URL 参数 / JSON 接口"] --> B{"走哪条路径?"}
    B -- "存储型" --> C["存入数据库<br/>评论、昵称、富文本"]
    C --> D["每个浏览者的响应体带出 payload"]
    B -- "反射型" --> E["payload 在本次请求里<br/>搜索词、错误回显"]
    E --> D2["本次响应体回显 payload"]
    B -- "DOM 型" --> F["payload 不进响应体<br/>留在 hash / search / referrer 等 source"]
    F --> G["前端 JS 读取 source"]
    D --> H{"payload 落进什么上下文?"}
    D2 --> H
    G --> H
    H -- "被当 HTML 解析" --> I["innerHTML / document.write<br/>等解析型 sink"]
    H -- "被当 JS 执行" --> J["eval / new Function<br/>字符串版 setTimeout"]
    I --> K["payload 成为 DOM 一部分<br/>img 的 onerror / a 的 javascript: 链接"]
    J --> L["payload 直接成为代码"]
    K --> M["脚本执行：<br/>盗凭据、伪造请求、篡改页面"]
    L --> M
```

**边界与代价**：注意两个常被误解的点——

1. **`innerHTML` 写入的 `<script>` 标签不会执行**（HTML 规范规定经 innerHTML 插入的 script 不执行），但 `<img src=x onerror=...>`、`<svg onload=...>`、`<a href="javascript:...">` 这类"内联事件 + 伪协议"不需要 script 标签也能执行——所以"过滤掉 `<script>`"从来不是防御。
2. sink 不只有 DOM 写入：`eval`、`new Function`、字符串参数的 `setTimeout`/`setInterval`、`location = 'javascript:...'` 都是执行出口。完整 sink 清单见 7.1 与 [parsing-and-script-loading.md](parsing-and-script-loading.md)（inline script 与 CSP 的交叉）。

**追问：为什么"把用户输入过滤干净再存"不能根治 XSS？** 期望答案：同一份数据会进不同输出上下文（HTML 正文/属性/URL/JS/CSS），入库时无法预知全部上下文；正确做法是**存储原文、在输出时按上下文转义**（见 2.3），入库前只做与语义相关的校验（如富文本白名单 sanitize）。

### 1.3 框架默认转义：缓解了什么、没根治什么

**结论**：React/Vue/Angular 的模板层**默认把插值当文本渲染**，相当于自动 `textContent`，这一层默认转义消解了历史上绝大多数"手拼 HTML"的 XSS；但每个框架都留了**显式豁免口**——豁免口把"这段内容是否可信"的判断权交回开发者，是残余 XSS 的主要入口。

**机制**（各框架的豁免口）：

| 框架 | 默认行为 | 豁免口（字符串直接进 DOM） |
| --- | --- | --- |
| React | JSX 插值 `{x}` 转义为文本节点；属性值也转义引号 | `dangerouslySetInnerHTML={{ __html: x }}` |
| Vue | `{{ x }}` 插值转义 | `v-html="x"` |
| Angular | 模板插值默认 sanitize | `DomSanitizer.bypassSecurityTrustHtml(x)` |

```jsx
// React：默认转义是安全默认值
function Comment({ body }) {
  return <div>{body}</div>;   // body 是纯文本节点，任何字符都不会被解析成标签
}

// 豁免口：内容被当作 HTML 解析——XSS 防线交还给开发者
function RichComment({ html }) {
  // ❌ 若 html 来自用户输入，等于手动打开注入通道
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
  // ✅ 富文本必须先经白名单 sanitize（见 8.2），并让这一调用成为全仓库唯一入口
}
```

```html
<!-- Vue：同样语义的豁免口 -->
<div>{{ userText }}</div>   <!-- 安全：文本节点 -->
<div v-html="richText"></div> <!-- 危险口：richText 被解析为 HTML，必须先 sanitize -->
```

**边界与代价**：

- 豁免口不是 bug，是功能——富文本、服务端渲染的标记片段确实需要它。问题在于**散落**：豁免口散落在几十个组件里，就等于几十条独立防线。工程上要把它收口（见 8.1）。
- **默认转义管不到的地方**：`<a href={userUrl}>`——框架不解析 HTML，但 URL 里的 `javascript:` 伪协议照样执行（见 2.4）；服务端直出的模板（老 JSP/FreeMarker 拼接）不走前端框架；Markdown/代码高亮等"字符串进 innerHTML"的第三方库自带 sink。
- React 自 16.9 起对 `javascript:` URL 的 href 渲染发出控制台警告并预告未来主版本阻断（是否已逐版本落地**未验证**）；不要依赖框架层拦截，scheme 白名单校验应自己写（见 2.4）。

**实践**：评审清单里固定一条——搜索 `dangerouslySetInnerHTML`、`v-html`、`innerHTML`、`outerHTML`、`insertAdjacentHTML`、`document.write` 六个关键词，每个命中点都要能回答"数据从哪来、经过什么消毒"。

---

## 2. HTML 转义：实体、五个危险字符与输出上下文

### 2.1 HTML 实体：三种写法

**结论**：HTML 实体（character reference）是"用安全序列表示危险字符"的编码机制，有**命名、十进制、十六进制**三种写法，解析结果完全相同；转义就是"把数据里的危险字符替换成实体"。

```html
<!-- 三种写法渲染结果都是 <div> 这五个字符（不会真的创建 div 元素） -->
&lt;div&gt;   <!-- 命名实体：WHATWG 规范的 named character references 表 -->
&#60;div&#62; <!-- 十进制：字符的 Unicode 码点 -->
&#x3c;div&#x3E; <!-- 十六进制：0x3C = 60 -->
```

**机制**：HTML 解析器在**词法阶段**就把实体解码成对应字符——这解释了两个高频坑：

1. 实体解码发生在"HTML 解析"里，所以**在属性值里写 `&lt;img src=x onerror=...&gt;` 不会执行**（解码后是文本），但**在 URL 参数里被二次解码的 payload 会**——检查 scheme/参数前要先把解码做完（见 2.4）。
2. 命名实体不加分号的 legacy 形式（`&amp` 后跟非字母）历史上可解析，**永远写分号**，不依赖 legacy 行为。

**边界与代价**：实体是"HTML 上下文专用"的编码，对 JS 字符串、CSS、URL 无效——这是 2.3 的核心。全量命名实体表见 WHATWG HTML 规范 named character references 一节（2500+ 个，`&copy;`、`&nbsp;` 等都在其中）。

### 2.2 五个危险字符

**结论**：HTML 上下文里真正必须转义的就 5 个字符，各司其职：

| 字符 | 危险原因 | 转义形式 |
| --- | --- | --- |
| `&` | 实体起始符：可伪造转义序列、闭合真实实体 | `&amp;` |
| `<` | 开始一个标签：一切标签注入的起点 | `&lt;` |
| `>` | 结束标签（部分解析器场景单独不致命，但成对转义） | `&gt;` |
| `"` | 双引号属性值的定界符：逃出属性 | `&quot;` |
| `'` | 单引号属性值的定界符：逃出属性 | `&#x27;` |

**机制**：转义顺序必须是**先 `&`，再其余四个**。反过来做会把已转义的 `&lt;` 里的 `&` 再转成 `&amp;lt;`，输出双重编码的乱码。

```js
// 可运行的防御示例：最小 HTML 转义（正文与引号属性两用）
function escapeHtml(str) {
  return String(str)
    .replaceAll('&', '&amp;')   // 必须第一个
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;')
    .replaceAll("'", '&#x27;');
}
escapeHtml(`<img src=x onerror="alert(1)">`);
// '&lt;img src=x onerror=&quot;alert(1)&quot;&gt;'
// → 浏览器把它渲染为纯文本，事件处理器永远不会成为 DOM 属性
```

**边界与代价**：这五个字符覆盖**HTML 正文与引号属性**两个上下文。属性值永远加引号（OWASP 反复强调）——不加引号的属性里空格等字符会让转义失效。但**同一份数据进别的上下文，这五个字符就不够了**，见 2.3。

### 2.3 按输出上下文的转义规则：同一份数据要不同的转义

**结论**：转义不是一种操作，是**每种输出上下文一套操作**。数据从产生到消亡可能流经多个上下文，每一跳都要按"下一个上下文"的规则重新编码；只做一次"通用转义"然后到处用，必然在某个上下文漏掉。

**机制**（对应 OWASP XSS Prevention Cheat Sheet 的 Output Encoding Rules Summary，五种编码类型）：

| 输出上下文 | 危险点 | 正确做法 | 示例（防御） |
| --- | --- | --- | --- |
| HTML 正文 | 标签注入 | HTML 实体编码（2.2 五字符） | `<div>${escapeHtml(x)}</div>` |
| HTML 属性值 | 引号逃逸、事件属性 | 实体编码 + **属性值必须加引号** + 事件属性里绝不放变量 | `<td title="${escapeHtml(x)}">` |
| URL 参数 | `&`、`=`、空格、`#` 破坏结构 | `encodeURIComponent`（只编码**参数值**，不编整个 URL） | `'?q=' + encodeURIComponent(x)` |
| 进 `href`/`src` 的 URL | 同时是"属性上下文"和"URL 上下文" | **先 URL 编码，再 HTML 属性编码**（OWASP 原则） | 见 2.4 的 `safeUrl` |
| JS 字符串（服务端拼进 `<script>`） | 引号闭合 + `</script>` 截断 | `JSON.stringify` 生成合法 JS 字面量，再把 `<` 替换为 JS unicode 转义 `\u003C`（**不做** HTML 实体转义，见下方说明） | `const data = ${jsonForInlineScript(obj)};` |
| CSS 值 | `\` 转义与 expression 类向量 | 不拼 CSS 字符串，用 `element.style.setProperty(prop, value)`（属性名固定、值受约束） | 见下 |

```js
// 可运行的防御示例：同一份数据的三种去向
const userInput = `</script><img src=x onerror="alert(1)">`;

// 去向 1：HTML 正文 → HTML 实体
element.textContent = userInput;              // 最优：根本不解析
element.innerHTML = escapeHtml(userInput);    // 兜底：解析前已无害化

// 去向 2：URL 参数 → encodeURIComponent
const url = '/search?q=' + encodeURIComponent(userInput);

// 去向 3：服务端内联进 <script> 的 JSON → JSON.stringify + JS unicode 转义（不是 HTML 实体！）
function jsonForInlineScript(obj) {
  return JSON.stringify(obj)
    .replace(/</g, '\\u003C')    // 关键一步：拆掉 </script> 的提前闭合；\u003C 解回 '<'，数据无损
    .replace(/&/g, '\\u0026');   // 双保险：防下游 HTML 层把 & 当实体起点（script data 本身不解码实体）
  // 可选：老引擎的 JS 字面量不接受 U+2028/2029 行分隔符，按需追加 .replace(/\u2028/g, '\\u2028') 等
}
const inline = `<script>var DATA = ${jsonForInlineScript({ q: userInput })}<\/script>`;
// 机制：<script> 内部是 script data，HTML 解析器在这里不做实体解码——所以 HTML 实体转义
// （&lt;/&quot;）在这层是错的：序列会以字面量进入 JS 字符串，客户端消费前必须反转义。
// script data 里唯一能提前终止脚本块的就是字面量 </script>（JSON.stringify 不转义 / 与 <），
// JS 层把 < 转成 \u003C 后它永远拼不出来，且字面量还原后与原数据逐字符一致（OWASP JS 编码规则同口径）。
```

```js
// CSS：不拼字符串，走受约束的 API
el.style.setProperty('width', userWidth);   // 属性名固定；值若非法浏览器自动拒绝
// ❌ el.style.cssText = `width: ${userWidth}` —— cssText 是解析型入口，等同 sink
```

**边界与代价**：

- **双重编码**是最常见的实现错误：先 escapeHtml 再 encodeURIComponent（或反之各做一次却重复应用）会让输出出现 `%26lt%3B` 这类乱码。原则：**每一跳只按当前跳的出口上下文编码一次**。
- OWASP 列出的**编码救不了的上下文**：`<script>` 块内部、HTML 注释、`<style>` 内部、动态标签名/属性名、事件回调、`eval`/`setTimeout` 字符串——这些位置的正确防御是**别把变量放进去**（结构性禁止），而不是"编码一下"。

**追问：为什么服务端"输入时统一转义"是反模式？** 期望答案：输出上下文在输出时才确定，同一数据会进正文/属性/URL/JS 多个上下文，入库时转义注定对某几个上下文是错的或不够的；且数据库里存的是被污染的"半成品"，与富文本等需要原文的场景冲突。正确姿势是存储原文、输出时按上下文编码。

### 2.4 `javascript:` 与 `data:` URL：转义管不到的第三层

**结论**：`href`/`src` 的**scheme（协议）本身就是一个执行上下文**——`javascript:` 后面的内容会被当 JS 执行，`data:text/html` 会渲染成可执行文档。这一层**实体转义完全无效**（URL 解析在 HTML 转义之后），唯一有效的防御是**scheme 白名单**。

**机制**：浏览器处理 `href` 的顺序是"先按 HTML 解码属性值 → 按 URL 解析取出 scheme → scheme 决定后续处理"。于是攻击者可用实体/URL 编码嵌套绕过朴素的字符串匹配：`javascript&colon;alert(1)`、`java\tscript:alert(1)` 等——**所以校验必须在"解码之后、按解析结果"做，而不是对原始字符串 indexOf('javascript')**。

```js
// 可运行的防御示例：scheme 白名单（先解码、再判断）
const SAFE_SCHEMES = new Set(['http:', 'https:', 'mailto:', 'tel:']);

function safeUrl(input) {
  let s = String(input).trim();
  // 1) 控制字符/空白可拆分 scheme（java\tscript），先剥掉
  s = s.replace(/[\u0000-\u0020]+/g, '');
  // 2) 实体解码交给 HTML 层；这里按"解码后的最终串"解析 scheme
  try {
    const u = new URL(s, location.href);   // 相对路径以当前页为 base 解析
    return SAFE_SCHEMES.has(u.protocol) ? u.href : '#';
  } catch {
    return '#';   // 解析失败一律拒绝
  }
}
safeUrl('javascript:alert(1)');   // '#'
safeUrl('JaVaScRiPt:alert(1)');   // '#'（URL 规范化后 protocol 小写）
safeUrl('/user/1');               // 当前源下的绝对地址
safeUrl('https://example.com');   // 原样通过
```

```html
<!-- data: URL 的边界：顶层导航到 data:text/html 已被各引擎陆续默认拦截（Chrome 60（2017-07）起、Firefox 59（2018-03）跟进），
     但 iframe src / window.open 等场景仍可能可用——防御不依赖这条缓解，直接进白名单拒绝 -->
<a href="data:text/html,<script>alert(1)</script>">❌ 永远不要让用户数据直通 href</a>
```

**实践**：

- 白名单只放 `http`/`https`（外加业务确需的 `mailto`/`tel`），**相对路径单独放行**（经 `new URL(s, base)` 归一后天然落进 http/https）。
- 框架层面：React 对 `javascript:` URL 已有警告机制（1.3），Vue/Angular 不替你校验 scheme——校验函数放 `safeUrl` 一处，所有动态 href 过它。
- 链接加固（rel 层面）见第 6 章，两层是互补关系。

---

## 3. DOM 写入 API 的风险分级

### 3.1 innerHTML 家族对比：谁解析、谁不解析

**结论**：DOM 写入 API 按"**是否把字符串解析为 HTML**"分成两个世界——解析型全是注入 sink，非解析型天然安全；风险分级表是前端安全评审的基础对照物。

| API | 是否解析 HTML | 风险级别 | 机制 | 使用建议 |
| --- | --- | --- | --- | --- |
| `textContent` | **否**（纯文本节点） | 安全 | 赋值整体成为文本 | **默认首选**，含用户数据的文本一律用它 |
| `innerHTML` | 是 | **注入 sink** | 字符串进 HTML 解析器，结果替换子节点 | 仅接受"已消毒/代码内静态"内容；用户数据进前必 sanitize |
| `outerHTML` | 是 | **注入 sink** | 同上，且替换**元素自身** | 更危险：可能连带替换掉宿主结构，少用 |
| `insertAdjacentHTML` | 是 | **注入 sink** | 解析后插入四个位置（beforebegin/afterbegin/beforeend/afterend） | 与 innerHTML 同规则；优势是保留原有节点、不重建子树 |
| `document.write` | 是 | **注入 sink + 流破坏** | 向文档流写入并解析；页面加载完成后调用会**清空整个文档** | 遗留代码迁移目标；Chrome 对同步加载中的 write 已有干预 |
| `Range.createContextualFragment` | 是 | **注入 sink**（易漏） | 在 Range 上下文里解析片段并返回 DocumentFragment | 常出现在"高级"插入代码里，评审清单要包含它 |

```js
// 可运行的防御示例：同一数据走两个世界
const input = '<b>hi</b><img src=x onerror="alert(1)">';

el.textContent = input;
// → 页面原样显示 '<b>hi</b><img src=x onerror="alert(1)">'，零风险

el.innerHTML = input;
// → <b> 生效、img 生效且 onerror 触发；<script> 反而不执行（规范规定 innerHTML 插入的 script 不执行）
// → 这就是"innerHTML 危险"的精确含义：不是所有标签都执行，而是事件属性/伪协议等向量大量存在
```

**边界与代价**：

- 解析型 API 的另一重代价是**性能**：innerHTML 全量重解析、重建子树，textContent/insertAdjacentHTML 局部更新更便宜——安全默认值同时也是性能默认值。
- `document.write` 有独立的坑：被 `async` script 在加载完成后调用会清空文档；同步阻塞解析器拖慢首屏。新代码禁用，遗留代码迁移到显式 DOM API。

### 3.2 容易漏掉的口：createContextualFragment 与属性入口

**结论**：除了显式 HTML 写入，还有两类"绕口"会绕过评审：`Range.createContextualFragment`（解析 HTML）与**属性入口**（`setAttribute('href', x)`、`setAttribute('onerror', x)`、`el.src = x`、`formAction` 等——它们不解析 HTML，但把数据送进"属性执行上下文"）。

**机制**：属性入口的危险性与 2.4 同源——scheme 白名单管 `href`/`src`；事件属性（`on*`）一旦来自数据就是代码；`formAction` 可劫持表单提交目标。Trusted Types 规范把主要 HTML/Script/ScriptURL 三类 sink 一并列管（清单见 7.1），这正是"靠人记清单不可靠、要靠类型系统"的动机。

```js
// 防御示例：属性写入的安全姿势
el.setAttribute('title', userInput);          // 安全：普通属性 + 引号由 API 保证
el.setAttribute('href', safeUrl(userInput));  // href 必须过 scheme 白名单
el.setAttribute('onclick', userInput);        // ❌ 永远禁止：事件属性 = 直接执行
el.addEventListener('click', handler);        // ✅ 事件用 addEventListener，handler 是代码不是数据
```

### 3.3 安全解析与消毒：DOMParser 与 DOMPurify 白名单思路

**结论**：需要"允许部分 HTML"（富文本）时，正确流程是**解析成结构化 DOM → 白名单过滤 → 再序列化/插入**；`DOMParser` 提供了"只解析不执行"的安全解析器，DOMPurify 是白名单消毒的工业标准实现。

**机制**：

- `DOMParser.parseFromString(html, 'text/html')` 产生一个**无浏览上下文的 detached document**：其中 `<script>` 不会执行、自动加载类资源不会发起请求——它是"安全地把字符串变成 DOM"的标准入口。
- DOMPurify 的思路是**白名单**：默认只保留已知安全的标签/属性，剥掉所有事件属性、`javascript:` URI、未知标签；再配合 hook 允许业务定制。黑名单思路（"删掉 script、onerror…"）必然漏（HTML 向量几千个，见 1.2 追问），这是 whitelist 优于 blacklist 的根本原因。

```js
// 可运行的防御示例：富文本安全通道
const parser = new DOMParser();
const doc = parser.parseFromString(userHtml, 'text/html');
// doc 里的脚本不会执行；但此时只是"解析安全"
// ❌ el.innerHTML = doc.body.innerHTML; —— 原样回填等于没防，必须先消毒

// 生产实现直接用 DOMPurify（浏览器/JS-DOM 通用）：
const clean = DOMPurify.sanitize(userHtml, {
  ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'ul', 'li', 'br'],
  ALLOWED_ATTR: ['href', 'title'],
  ALLOWED_URI_REGEXP: /^(?:https?:|mailto:)/i,   // scheme 白名单与 2.4 同一原则
});
el.innerHTML = clean;   // clean 只含白名单内的结构

// 与 Trusted Types 组合（见第 7 章）：消毒函数注册为策略，innerHTML 只接受策略产物
```

**边界与代价**：

- **mXSS**（mutation XSS）：消毒后的 HTML 再次被浏览器解析时，因嵌套/命名空间规则发生"变异"重新产生危险结构（如内容出现在某些元素内部被重新解释）。防线是跟随 DOMPurify 更新（这类绕过由上游快速修复），并配合 Trusted Types/CSP 兜底。
- 白名单要**按业务最小化**：允许 `a` 就必须同时约束它的 `href` scheme（DOMPurify 默认已做，自定义 REGEXP 再收紧）；允许 `img` 就要想清楚外链图片的隐私/SSRF 面。
- 服务端 sanitize（如 jsdom 环境跑 DOMPurify）与客户端 sanitize 选举其一做**权威层**，另一层只作冗余——两层配置漂移比单层更难审。

---

## 4. CSP：声明式资源防线

### 4.1 两种下发方式：HTTP header vs meta

**结论**：CSP 可以通过 `Content-Security-Policy` 响应头或 `<meta http-equiv="Content-Security-Policy">` 下发，**header 是完整形态，meta 是受限形态**：meta 下发不了 Report-Only 策略，也不支持 `report-uri`/`frame-ancestors`/`sandbox`（以及 `report-to`）等指令，且**策略只对 meta 元素之后的内容生效**。

**机制**（CSP Level 3 规范 §3.3 The `<meta>` element 的 Note，已核验原文语义）：*"The `Content-Security-Policy-Report-Only` header is not supported inside a `meta` element. Neither are the `report-uri`, `frame-ancestors`, and `sandbox` directives. …policies in `meta` elements are not applied to content which precedes them."* 浏览器实现与此一致（违反时控制台明确提示"该指令经 meta 下发被忽略"）；`report-to` 同样不可经 meta 使用（MDN/浏览器文档口径）。

| 维度 | HTTP 响应头 | `<meta http-equiv>` |
| --- | --- | --- |
| 指令完整度 | 全部指令 | **不含** Report-Only 策略、`report-uri`/`report-to`、`frame-ancestors`、`sandbox` |
| 生效范围 | 响应体全部 | **仅 meta 之后**的内容（头部前置 `Link: <…>; rel=preload` 等资源不受管） |
| 能否按路径/页面差异化 | 能（服务端逐响应定制） | 不能（写死在 HTML 里） |
| 上报违规 | `report-uri`/`report-to` 可用 | 不可用 |
| 防点击劫持（frame-ancestors） | 可用 | **不可用** |
| 适用场景 | 生产首选：反向代理/网关/服务端框架统一注入 | 静态托管（GitHub Pages、OSS 直发 HTML）改不了响应头时的兜底 |

```http
# 生产推荐形态：header 下发（示例：Nginx / Express 中间件同理）
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-{RANDOM}'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'
```

```html
<!-- 静态托管兜底：meta 下发（注意：放 head 最前，且只能管它后面的内容） -->
<meta http-equiv="Content-Security-Policy"
      content="default-src 'self'; object-src 'none'; base-uri 'none'">
```

**边界与代价**：meta 下发的 CSP 给人"我配过了"的安全感，但对 `frame-ancestors` 的缺失意味着**防点击劫持能力为零**（5.4），且 preload/预连接类资源在 meta 之前已被放行。任何有能力改响应头的部署（哪怕只是 CDN 边缘规则）都应优先 header。

### 4.2 常用指令速查

**结论**：CSP 用"指令 + 源列表"声明"什么允许、什么默认拒绝"，未声明的资源类型按 `default-src` 回退——但有固定例外不回退。

| 指令 | 管什么 | 不设时的回退 |
| --- | --- | --- |
| `default-src` | 多数 fetch 类指令的兜底 | —（它自己是基线） |
| `script-src` | 脚本来源：外链 URL、内联、nonce/hash、eval | 回退 default-src |
| `style-src` | 样式表来源（内联 style 与 `<style>` 同管） | 回退 default-src |
| `img-src` | 图片与图标来源 | 回退 default-src |
| `connect-src` | XHR/fetch/WebSocket/EventSource | 回退 default-src |
| `font-src` / `media-src` | 字体 / 音视频 | 回退 default-src |
| `object-src` | `<object>`/`<embed>`（老插件向量） | 回退 default-src；**现代策略一律 `'none'`** |
| `frame-src` | iframe 内容来源 | 回退 default-src（无 child-src 时） |
| `frame-ancestors` | **谁能嵌入我**（防点击劫持） | **不回退 default-src**，默认允许任何嵌入 → 必须显式设 |
| `base-uri` | `<base href>` 可指向哪（防基址劫持改写所有相对 URL） | **不回退 default-src** → 显式设 `'self'` 或 `'none'` |
| `form-action` | 表单可提交到哪 | **不回退 default-src** → 显式设 |
| `upgrade-insecure-requests` | http 子资源自动升级 https | 无回退问题 |

**机制**：`base-uri`/`form-action`/`frame-ancestors`/`sandbox` 等导航与文档级指令**不回退到 `default-src`**（web.dev 与 CSP 规范口径一致）——这是"我配了 default-src 'self' 怎么还被嵌"的高频根因。

**边界与代价**：源表达式 `'self'` 指**协议+host+端口**全同的源；省略 scheme 的 host-source（如 `example.com`）按 CSP3 匹配规则对应 http/https（页面本身为 https 时仅匹配 https），不含 ws；也不含子域，子域需显式 `*.example.com`；宽松的通配与 `*` 基本等于没配。CSP 逐页面生效，可按路由细化（管理后台与前台不同策略），这是 header 形态独有的灵活度。

### 4.3 unsafe-inline / unsafe-eval 的代价与 nonce/hash 迁移

**结论**：`'unsafe-inline'` 允许内联 script/事件处理器/`<style>`，`'unsafe-eval'` 允许 `eval`/`new Function`——两者都在"把 XSS 防线开洞"，尤其 unsafe-inline 直接废掉 script-src 对注入型 payload 的拦截。现代路径是 **nonce（每次响应随机）或 hash（内容固定）** 精确放行。

**机制**：

- **nonce 模式**：服务端每个响应生成随机 nonce（≥128 bit 熵），同时放进响应头与 `<script nonce>`；浏览器只执行 nonce 匹配的内联脚本。注入的脚本**没有 nonce**，即使注入成功也不执行。
- **hash 模式**：对内容固定的内联脚本，预先计算 `'sha256-<base64>'` 写进策略；内容一变 hash 失配即拒绝。适合构建期可枚举的内联块。
- **重要联动**：`script-src` 里出现 nonce 或 hash 后，支持 CSP2/CSP3 的浏览器会**忽略 `'unsafe-inline'`**（规范的向后兼容设计）——所以迁移时"nonce + 忘删 unsafe-inline"在新浏览器上其实已经收紧，但旧引擎仍宽松，别依赖这个联动，删干净。

```js
// Express 示例：每响应生成 nonce 并下发（防御配置，可直接落地）
import crypto from 'node:crypto';

app.use((req, res, next) => {
  const nonce = crypto.randomBytes(16).toString('base64');   // 128 bit
  res.locals.nonce = nonce;
  res.setHeader('Content-Security-Policy',
    `default-src 'self'; script-src 'self' 'nonce-${nonce}'; style-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'`);
  next();
});
```

```html
<!-- 模板里：只有带正确 nonce 的内联脚本执行；注入脚本无 nonce → 被 CSP 拦截 -->
<script nonce="{{ nonce }}">
  // jsonForInlineScript 过滤器与 2.3 同一口径：JSON.stringify + '<'→'\u003C'，
  // 不做 HTML 实体转义（script data 不解码实体，&lt; 会以字面量进入 JS 字符串）
  window.__BOOT__ = {{ bootData | jsonForInlineScript }};
</script>
```

**迁移路径**（工程顺序）：

| 阶段 | 动作 | 产物 |
| --- | --- | --- |
| 1 | 以 `Content-Security-Policy-Report-Only` 下发候选策略 + `report-to` 上报 | 违规报表：谁在被拦 |
| 2 | 按报表给合法资源补源；给内联块上 nonce/hash | 违规归零 |
| 3 | 切正式头（enforce）；保留 Report-Only 的**更严版本**并行观察 | 渐进收紧 |
| 4 | 引入 `strict-dynamic` / Trusted Types report-only（7.3） | 面向长期的最小信任面 |

**边界与代价**：nonce 模式要求**响应不被缓存**（或 nonce 进入缓存键），CDN 缓存页面要走 hash 模式或绕过缓存；nonce 泄漏（如出现在 URL/日志）等于失效。`'unsafe-eval'` 常被老模板引擎和部分调试工具倒逼——先用 Report-Only 定位调用方，而不是直接加白。

### 4.4 strict-dynamic：信任传播

**结论**：`'strict-dynamic'`（CSP3）把 nonce 变成"种子信任"——**被放行的初始脚本动态创建的脚本自动获得信任**，从而兼容按需加载（动态 import、SDK 自举），同时让策略可以写得极紧。

**机制**（依据 CSP3 规范与 web.dev CSP 指南）：

- 策略形如 `script-src 'nonce-XXX' 'strict-dynamic'`：初始脚本靠 nonce 放行；它运行期间用 `document.createElement('script')` 插入的脚本、以及它发起的动态 import，都视为"可信脚本引入"而放行。
- 存在 `'strict-dynamic'` 时，支持 CSP3 的浏览器会**忽略源列表里的 host 白名单与 `'unsafe-inline'`**（信任只走 nonce 链）；而**不支持 CSP3 的旧浏览器忽略 `'strict-dynamic'` 本身**，于是退回"host 白名单 + unsafe-inline"的旧策略——规范特意用这个不对称实现向后兼容。
- 解析器插入型注入（如 `document.write('<script src=evil>')`）**不**获得传播信任——动态创建是 API 调用、可审计，write 是解析注入、一律不放行。

**边界与代价**：host 白名单在 strict-dynamic 下失效，意味着"某个老依赖从固定 CDN 拉脚本"这类路径必须改造成 nonce 链或显式 nonce 加持；混合新旧加载方式的页面（部分模板直出、部分 SPA 动态加载）要小心 nonce 覆盖不到的分支。

### 4.5 CSP 防什么、不防什么

**结论**：CSP 是**资源加载层的声明式闸门**，不是 XSS 的完整解；它显著缩小爆炸半径，但不能替代输出转义。

| 能防 | 不能防 |
| --- | --- |
| 注入的外部脚本加载（无白名单 host 拒载） | **同源脚本被污染**：CSP 看不见内容，只看 URL |
| 内联 script / 内联事件处理器（无 nonce/unsafe-inline 时） | 白名单 host 下的 JSONP 回调执行、开放重定向 |
| `object`/`embed` 插件向量（object-src 'none'） | **DOM XSS 中不涉及资源加载的 sink**（如 `location='javascript:...'`、字符串 eval——eval 已由 unsafe-eval 管，但 DOM 改写类要 Trusted Types） |
| 混合内容（配合 upgrade-insecure-requests） | 被注入的**合法白名单域**上的新文件（这正是 SRI 的领域，见 8.3） |
| 点击劫持（frame-ancestors，**必须 header 下发**） | CSS/视觉类攻击、逻辑漏洞、越权 |

**边界与代价**：把 CSP 当"第二道防线"理解最准确——第一道是转义/sanitize（数据层），CSP 是资源层兜底，Trusted Types 是 API 层兜底（第 7 章）。三者覆盖面互补，任何一层都不能宣称"有了我就不用转义"。

---

## 5. iframe 与嵌入隔离：sandbox、postMessage 与点击劫持

> iframe 基础（属性、加载策略）与 postMessage 的常规用法见 [media-and-embeds.md](media-and-embeds.md)；本章只讲**隔离与安全**。

### 5.1 sandbox token 逐个讲

**结论**：`sandbox` 属性默认施加**全部限制**，值里的每个 token 都是"解除一项限制"——所以读 sandbox 策略要从"默认全禁"出发，逐 token 问"为什么需要放开"。

**机制**（token 全表，含义经 MDN iframe 页核验）：

| token | 解除的限制 |
| --- | --- |
| （空值） | 不解除任何限制：无脚本、无表单、唯一 origin、无弹窗……最严格 |
| `allow-scripts` | 允许执行脚本（不含弹窗） |
| `allow-same-origin` | 不强制唯一 origin：恢复与自身源一致的身份（能带 cookie、能访问存储） |
| `allow-forms` | 允许提交表单（否则表单显示正常但提交静默失败） |
| `allow-popups` | 允许 `window.open`/`target=_blank` 弹窗（否则静默失败） |
| `allow-popups-to-escape-sandbox` | 弹出的新上下文**不继承** sandbox 标记（用于广告落地页等） |
| `allow-modals` | 允许 alert/confirm/prompt/print |
| `allow-downloads` | 允许触发下载 |
| `allow-top-navigation` | 允许导航顶层页面（危险，见下） |
| `allow-top-navigation-by-user-activation` | 仅用户手势可导航顶层 |
| `allow-top-navigation-to-custom-protocols` | 允许导航到自定义协议 |
| `allow-pointer-lock` | 允许指针锁定 |
| `allow-orientation-lock` | 允许锁定屏幕方向 |
| `allow-presentation` | 允许开始 presentation 会话 |
| `allow-storage-access-by-user-activation` | 允许经 Storage Access API 请求非分区 cookie |

**边界与代价**：`allow-top-navigation` 等于把"改写宿主页面地址"交给被嵌方，嵌入不可信内容时绝不给；`allow-popups` 与 `allow-popups-to-escape-sandbox` 组合会让 sandbox 边界沿弹窗扩散，需要明确理由。

### 5.2 allow-scripts + allow-same-origin：等于没设

**结论**：对**同源** iframe，`sandbox="allow-scripts allow-same-origin"` 的组合是自毁式的——脚本加同源身份意味着它可以移除自己的 sandbox 属性，**该 sandbox 等于没设**。

**机制**（MDN iframe 页原句，已核验）：*"When the embedded document has the same origin as the embedding page, it is strongly discouraged to use both `allow-scripts` and `allow-same-origin`, as that lets the embedded document remove the `sandbox` attribute — making it no more secure than not using the `sandbox` attribute at all."* 同源 + 有脚本 = 能拿到 `parent` 的完整 DOM，找到自己的 iframe 元素删掉 `sandbox` 属性再重载，所有限制归零。

```html
<!-- ❌ 形同虚设：内容同源且能跑脚本 → 可自行移除 sandbox -->
<iframe src="/internal/editor.html" sandbox="allow-scripts allow-same-origin"></iframe>

<!-- ✅ 正确姿势：不可信内容放独立源，脚本与身份不兼得 -->
<iframe src="https://sandbox.example.com/widget" sandbox="allow-scripts"></iframe>
```

**边界与代价**：

- 防御结构性做法：**把需要隔离的内容部署到独立 origin**（独立的子域甚至独立域），让 `allow-same-origin` 永远指向"不是宿主的源"。MDN 同时提醒：若攻击者能让内容跳出 sandbox iframe 展示（比如新标签打开），sandbox 也失效——展示载体本身要收口。
- 另一个易错点（MDN 注记）：`allow-same-origin` 存在时，**同源父页面即使不给 `allow-scripts` 也照样能访问 iframe 的 DOM**——`allow-scripts` 只管 iframe 内部能不能执行脚本，不管父页面的访问权。两个方向别搞反。

**追问：为什么 sandbox 不等于安全边界？** 期望答案：同源 + allow-scripts 可自毁；内容若能被"跳出沙箱"展示也失效；sandbox 是**部署在宿主侧的意愿声明**，真正的隔离边界是源（origin）——不可信内容必须配独立源 + 最小 token 集。

### 5.3 postMessage：origin 双向校验

**结论**：跨源 iframe/弹窗通信的唯一标准通道是 `postMessage`，安全要点就两条——**发送方必须显式 `targetOrigin`（不用 `'*'`），接收方必须校验 `event.origin` 白名单**；少任何一边，消息就成了跨源数据注入口。

```js
// 发送方：目标窗口精确到源，'*' 意味着任意嵌入者都能收到
iframe.contentWindow.postMessage({ type: 'SET_THEME', payload }, 'https://widget.example.com');

// 接收方：先验 origin，再验数据形状，最后才消费
window.addEventListener('message', (event) => {
  if (event.origin !== 'https://host.example.com') return;   // ① 白名单
  if (event.source !== hostWindowRef) return;                // ② 来源窗口复核（可选加强）
  const data = parseKnownShape(event.data);                  // ③ 结构校验，防注入对象
  if (!data) return;
  handle(data);                                              // ④ 之后才使用
});
```

**边界与代价**：三个高频坑——`'*'` 发送（消息泄漏给任意嵌入页）、接收不验 origin（任意页面嵌入你的 iframe 即可喂伪造指令）、把 `event.data` 直接 `innerHTML`/`eval`（跨源消息成为 XSS source）。恶意页面还能通过 `event.source` 伪造"看起来像父窗口"的引用，所以 `event.origin` 是唯一可信锚点。双向校验的完整时序与克隆重放问题见 [media-and-embeds.md](media-and-embeds.md)。

### 5.4 clickjacking：X-Frame-Options 与 frame-ancestors

**结论**：点击劫持（clickjacking）= 攻击页用透明 iframe 叠在你的页面上，把用户的点击偷给你的页面；防御是**声明"谁能嵌入我"**：CSP `frame-ancestors`（现代标准）+ `X-Frame-Options`（旧兼容），且**都必须走响应头**（meta 不支持，见 4.1）。

**机制**：

```http
# 现代标准：CSP frame-ancestors（支持多源、可写 *）
Content-Security-Policy: frame-ancestors 'self' https://partner.example.com

# 旧兼容：X-Frame-Options 只有两个值
X-Frame-Options: DENY        # 禁止任何嵌入
X-Frame-Options: SAMEORIGIN  # 仅同源可嵌
# （ALLOW-FROM 已被现代浏览器放弃，不要使用）
```

**边界与代价**：

- `frame-ancestors` 是 CSP2 指令，表达能力更强（多源列表）；`X-Frame-Options` 作为过渡仍建议同时下发——两者都发，新浏览器按 frame-ancestors、旧浏览器按 XFO。
- 防不住的场景：攻击者不嵌入、而是诱导用户直接打开你页面的变体攻击（如截屏类社工），那是 UX 与风控层的事；OWASP Clickjacking Defense Cheat Sheet 另推荐关键操作的二次确认（confirmation UI）作为体验层补充。
- 服务端下发这些头是网关/框架层配置（如 ASP.NET Core Blazor 对 `.NET 8+` 默认注入 `frame-ancestors 'self'`——具体框架行为各自核验）。

### 5.5 referrerpolicy 与 noreferrer

**结论**：`referrerpolicy` 控制**离开本页时带多少来源信息**，既是隐私控制也是防"URL 里带敏感 token 泄漏给外站"的工程手段；`rel="noreferrer"` 等价于"不带 Referer + 按 noopener 处理"。

**机制**（常用值速查）：

| 值 | 外链请求携带的 Referer |
| --- | --- |
| `no-referrer` | 完全不带 |
| `origin` | 只带源（`https://mysite.com`） |
| `same-origin` | 同源带全、跨源不带 |
| `strict-origin` | 同源带全、跨源只带源、降级（https→http）不带 |
| `strict-origin-when-cross-origin` | 同源带全、跨源只带源、降级不带 —— **现代浏览器默认** |
| `no-referrer-when-downgrade` | 旧默认：跨源带完整 URL（过宽，别用） |
| `unsafe-url` | 永远带完整 URL（名如其行为） |

```html
<!-- 页面级默认 + 单链接覆盖 -->
<meta name="referrer" content="strict-origin-when-cross-origin">
<a href="https://partner.example.com" referrerpolicy="origin">对外只暴露源</a>
```

**边界与代价**：URL 带访问令牌的页面（如 `?token=...`）务必收紧 referrer，否则完整 URL 会经 Referer 流向第三方；反之依赖 referrer 的统计方要确认政策变化。响应头层面的 `Referrer-Policy` 可统一下发，meta/link 级别做例外覆盖。

---

## 6. 链接安全：target=_blank、window.opener 与 javascript: URL

### 6.1 window.opener 与 reverse tabnabbing

**结论**：`target="_blank"` 打开的页面默认（旧浏览器）持有 `window.opener`——即**对打开它的页面的完整 window 引用**，恶意页面可以静默改写原标签页地址做钓鱼（reverse tabnabbing）。

**机制**：`window.opener.location = 'https://phish.example.com/login'` 在后台把原标签导向仿冒页，用户切回来看到的是"你的站点域名栏下"的假登录页（地址栏其实已换，但用户不看）。历史防御是显式 `rel="noopener"` 断开引用。

### 6.2 rel=noopener noreferrer 与现代默认

**结论**：现代浏览器已把"**`target="_blank"` 隐含 noopener**"写进规范（除非显式 `rel="opener"` 要求保留 opener），显式写 `rel="noopener noreferrer"` 降级为兼容旧引擎/WebView 的兜底与 lint 强制项。

**机制**（已核验：WHATWG HTML 规范链接处理规则 + MDN + 各引擎发布说明）：

| 引擎 | 隐含 noopener 起始版本 |
| --- | --- |
| Safari / WebKit | **Safari 12.1**（2019） |
| Firefox / Gecko | **Firefox 79**（2020-07） |
| Chrome / Edge / Chromium 系 | **Chrome/Edge 88**（2021-01） |

- MDN 对 `<a>` 的表述（已核验原文语义）：*"Setting `target="_blank"` … implicitly provides the same `rel` behavior as setting `rel="noopener"` which does not set `window.opener`."* WHATWG 规范层面：`_blank` 目标默认按 noopener 处理，`rel="opener"` 是显式恢复项。
- `noopener`：新页面拿不到 `window.opener`（为 `null`），**仍然发送 Referer**。
- `noreferrer`：**同时包含 noopener 行为**（MDN 原句：*"…and additionally to behave as if the `noopener` keyword were also specified"*）+ 不发送 Referer。

**边界与代价**（隐含默认覆盖不到的四类口子，评审必查）：

1. **`window.open()` 不享受隐含默认**——新窗口的 opener 仍在，必须在 features 里显式传：`window.open(url, '_blank', 'noopener,noreferrer')`；
2. **`<form target="_blank">`** 等非锚点入口按各引擎实现有差异，显式加 `rel`；
3. 老 WebView/内嵌壳与长期不升级的引擎是长尾存量——隐含 noopener 已覆盖绝大多数现代浏览器流量，防御不押注浏览器默认值；
4. `noreferrer` **从不隐含**——要控 Referer 就显式写。

```js
// 防御示例：统一的"安全开窗"助手，所有 window.open 走这里
function safeOpen(url) {
  // 'noopener' 放进 features：新窗口 opener 为 null；返回值可能是 null，调用方要判空
  return window.open(safeUrl(url), '_blank', 'noopener,noreferrer');
}
```

```html
<!-- 团队约定：显式写全，交给 lint（如 eslint-plugin-react 的 jsx-no-target-blank）强制 -->
<a href="https://example.com" target="_blank" rel="noopener noreferrer">外链</a>
```

**追问：noopener 和 noreferrer 的区别？** 期望答案：两者都断开 `window.opener`；noreferrer 额外不发 Referer（且按规范隐含 noopener 语义），noopener 单独使用保留 Referer。现代浏览器对 `target="_blank"` 已隐含 noopener，但 noreferrer 不隐含、window.open 不隐含，所以显式写仍是推荐姿势。

### 6.3 href 里的 javascript: URL 防御

**结论**：第 2.4 节的 scheme 白名单是链接安全的最后闸门；链接层再补两件事——**锚点行为用按钮语义表达**（别用 `<a href="javascript:void(0)">` 当按钮）与**动态 href 一律过 `safeUrl`**。

**机制**：`<a href="javascript:...">` 的流行源于"想要可点击的 div"。现代替代是 `<button type="button">`（语义、键盘可达性、无伪协议面）；SPA 框架的路由组件（`<Link to>`）内部也规避了伪协议。校验层与 2.4 共用同一个 `safeUrl`——scheme 白名单是唯一防线，框架警告（React 16.9+）只是提示不是拦截。

---

## 7. Trusted Types：把 DOM 注入汇收口成策略检查点

> shadow DOM 与 Web Components 的安全面（如自定义元素属性注入）见 [web-components-and-modern-html.md](web-components-and-modern-html.md)；本章聚焦 Trusted Types 本体。

### 7.1 动机：转义靠人，类型靠机器

**结论**：转义、CSP 都没法消灭"字符串直接进 DOM sink"这个 API 形态的问题——Trusted Types 的思路是**把 DOM XSS 注入汇（sink）从"接受字符串"改成"只接受经策略审查的类型化值"**，让"字符串→DOM"必须经过少数显式声明的检查点。

**机制**：规范把会产生 HTML/JS 执行效果的 API 列为 sink，主要三类（完整清单以 Trusted Types 规范为准）：

| 类别 | 代表 sink |
| --- | --- |
| HTML 注入 | `Element.innerHTML` / `outerHTML` / `insertAdjacentHTML`、`document.write/writeln`、`Range.createContextualFragment`、`iframe.srcdoc` |
| Script 执行 | `eval`、`new Function`、字符串参数的 `setTimeout`/`setInterval` |
| Script URL | `<script src>` 赋值、`import()` 等接受 URL 的执行入口 |

启用 enforce 后，向这些 sink 传**字符串**直接抛 `TypeError`；只有 `TrustedHTML`/`TrustedScript`/`TrustedScriptURL` 类型（由 `trustedTypes.createPolicy` 创建的策略产出）可通行。

### 7.2 API：policy 与 default policy

**机制**（MDN Trusted Types API 页示例语义，已核验）：

```js
// 防御示例：把 DOMPurify 注册为唯一策略——全站 innerHTML 只能拿到它的产物
const sanitizer = trustedTypes.createPolicy('app-sanitizer', {
  createHTML: (input) => DOMPurify.sanitize(input),
  createScriptURL: (input) => safeUrl(input),   // Script URL 走 scheme 白名单
  // createScript: 一般业务不该有——策略越少越安全
});

el.innerHTML = sanitizer.createHTML(userRichText); // ✅ 类型化值，通行
el.innerHTML = userRichText;                        // ❌ 字符串 → TypeError（enforce 模式下）
```

- **default policy**：名为 `'default'` 的策略是兜底检查点——当字符串流入 sink 且没有其他路径产出类型值时，浏览器自动调 default policy；适合接监控/上报。全页只允许一个 default policy。
- **report 模式**：先以 `Content-Security-Policy-Report-Only` 下发 TT 指令（配合 `report-to`）观察全站有哪些 sink 调用被"假想拦截"，修完再切 enforce（Chrome 官方落地指南即按此路径；Report-Only 与 TT 的组合支持情况以各浏览器实现为准，Chrome 系长期可用——未逐版本核验）。

### 7.3 与 CSP 的配合：require-trusted-types-for

**机制**（MDN 已核验）：

```http
# enforce：DOM XSS sink 拒绝字符串
Content-Security-Policy: require-trusted-types-for 'script'; trusted-types app-sanitizer

# 指令语义：
# require-trusted-types-for 'script' —— sink 只接受 Trusted Types 产物（目前唯一合法值是 'script'）
# trusted-types app-sanitizer        —— 策略名白名单：只允许创建叫这个名字的策略
# trusted-types-eval                 —— 关键字：在 TT enforce 下允许 eval（仅当 TT 受支持且启用）
```

**边界与代价**：TT 不消毒任何东西——**策略函数里写什么它就是什么**（`createHTML: s => s` 是合法但毫无意义的策略）；它的价值在于**收口与可审计**：全站 DOM 写入收敛到几个命名的策略函数，代码评审与运行时监控都有了单点。第三方脚本若直接操作 innerHTML，在 enforce 下会抛错——这是最大的落地摩擦，需要报告模式下逐个排查或给第三方包壳。

### 7.4 兼容性现状与迁移

**结论**（浏览器版本经 MDN BCD 与厂商发布说明核验，2026-11 口径）：

| 引擎 | Trusted Types 支持 |
| --- | --- |
| Chrome / Edge / Opera | Chrome 83 / Edge 83 / Opera 69（2020 起，含 enforce 与 report-only） |
| Safari | **Safari 26**（2025-09-15 发布说明："Added support for Trusted Types"） |
| Firefox | **Firefox 148**（MDN BCD 口径） |
| Baseline | **Baseline 2026 · Newly available**（MDN：自 2026-02 起跨最新设备与浏览器可用） |

**实践**：

- 跨引擎刚齐，**生产策略按"特性检测 + report-only 起步"走**：`typeof trustedTypes !== 'undefined'` 分支内创建策略，老浏览器自然跳过；
- MDN 给出的 **tinyfill**（一行兜底：`if (typeof trustedTypes === "undefined") trustedTypes = { createPolicy: (n, rules) => rules; }`）让代码路径在无 TT 浏览器里同样强制经过策略函数——enforce 按钮只开在支持的浏览器上，代码路径却是统一的；
- 与 CSP 的分工：script-src 管"**哪些 URL 的脚本能加载**"，require-trusted-types-for 管"**什么值能进 DOM sink**"——前者防远程注入，后者防本地注入汇，组合才是完整兜底。

---

## 8. 工程实践：把防线落进日常

### 8.1 转义在框架里的位置：模板层默认 + 豁免口收口

**结论**：分层防御的落点是——**模板层默认转义（框架白送）→ 富文本白名单 sanitize（显式唯一通道）→ CSP/TT 兜底（运行时强制）**；工程重点是让"豁免口"数量收敛到个位数。

```mermaid
flowchart LR
    A["用户富文本"] --> B["统一入口<br/>（业务组件/工具函数）"]
    B --> C["DOMPurify 白名单消毒<br/>标签/属性/scheme 三重白名单"]
    C --> D{"Trusted Types 启用?"}
    D -- "是" --> E["default/sanitizer policy<br/>产出 TrustedHTML"]
    D -- "否（旧引擎）" --> F["innerHTML 直写<br/>（内容已经消毒）"]
    E --> F
    F --> G["渲染"]
    B -. "未消毒字符串直进 innerHTML<br/>= 违规路径，评审/TT 拦截" .-> F
```

**实践**（豁免口收口三步）：

1. **盘点**：全局搜索 `dangerouslySetInnerHTML`/`v-html`/`innerHTML`/`outerHTML`/`insertAdjacentHTML`/`document.write`/`createContextualFragment` 七个关键词，登记每个命中点；
2. **收口**：豁免调用合并到一个 `RichText` 组件/工具函数（内部固定走 sanitize + policy），其余点位改 textContent 或组件化；
3. **固化**：ESLint 自定义规则或 CI 关键词扫描禁止新增裸调用；Trusted Types report-only 做运行时兜底发现。

### 8.2 富文本白名单 sanitize 流程

**结论**：见 3.3 的机制，工程上补齐三件事——**配置进版本管理**（ALLOWED_TAGS/ATTR 与业务评审同步演进）、**scheme 白名单与 2.4 的 safeUrl 共用**、**mXSS 靠跟随 DOMPurify 升级**而非自研补丁。

| 决策点 | 建议 | 代价 |
| --- | --- | --- |
| 服务端 vs 客户端 sanitize | 定一个**权威层**（通常服务端入库前），另一层冗余 | 双层配置漂移风险 |
| 白名单粒度 | 从最小集开始，按需求逐个加并评审 | 过紧挨骂、过松挨打 |
| `a`/`img` 等带 URI 的标签 | 必须同时配 URI scheme 白名单 | 忘配 = 白名单形同虚设 |
| 第三方编辑器（TinyMCE/Quill） | 输出仍过 DOMPurify；编辑器自身的"净化"不作为信任依据 | 两层配置要人肉对齐 |

### 8.3 依赖安全：第三方 script 的 SRI

**结论**：SRI（Subresource Integrity）用 **`integrity` 哈希锁文件内容**——CDN 或任何中间人篡改了文件字节，浏览器校验失败直接拒载；它与 CSP 互补（CSP 锁"哪个域名"，SRI 锁"哪个文件"）。

```html
<!-- 跨域脚本：integrity + crossorigin（CORS 模式）成对出现 -->
<script src="https://cdn.example.com/lib/vue.global.prod.js"
        integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/uxy9rx7HNQlGYl1kPzQho1wx4JwY8wC"
        crossorigin="anonymous"></script>
```

**机制**：浏览器下载完成后按声明的哈希算法（`sha384` 等）重算文件摘要，与 `integrity` 不符即**拒绝执行**并报错。对跨域资源，请求必须以 CORS 模式进行（`crossorigin="anonymous"`），且 CDN 需回 `Access-Control-Allow-Origin`——否则 integrity 不生效。适用于 `<script>` 与 `<link rel="stylesheet">`。

**边界与代价**：

- **何时用**：第三方 CDN 的固定版本库文件（无法自托管的场合）。自托管文件天然同源、被攻破即全线失守，SRI 意义有限（同源文件哈希也在构建时可知，可加但收益小）；
- **运维摩擦**：文件任何一次变更都要同步更新哈希——所以 SRI 只适合"钉死版本"的静态资源，不适合自动跟随的 `latest`（本来也不该用 latest）；
- **防不了**：白名单域名上新出现的合法文件、`nonce` 模式下的初始脚本（那种场景 CSP nonce 已覆盖）、运行时动态拼 URL 的脚本加载——动态加载要配 `strict-dynamic` 的信任链（4.4）。

### 8.4 安全审查清单

**结论**：把前文机制压成一张可执行的评审清单（每项都能落到具体文件/配置）：

| # | 检查项 | 对应章节 |
| --- | --- | --- |
| 1 | 含用户数据的文本渲染走 textContent/模板插值，无裸 innerHTML | 3.1 |
| 2 | 豁免口（v-html/dangerouslySetInnerHTML 等）已收口到唯一组件且过 sanitize | 8.1 |
| 3 | 动态 href/src 过 scheme 白名单 safeUrl | 2.4 |
| 4 | 服务端内联 JSON 用 JSON.stringify + HTML 转义双层 | 2.3 |
| 5 | CSP 以 header 下发：default-src 'self'、object-src 'none'、base-uri 'none'、frame-ancestors 'none' | 4.1~4.2 |
| 6 | script-src 无 unsafe-inline/unsafe-eval，内联块走 nonce/hash | 4.3 |
| 7 | Report-Only 版本并行运行且违规报表有人看 | 4.3 |
| 8 | 嵌入不可信内容：独立源 + 最小 sandbox token，禁 allow-scripts+allow-same-origin 同源组合 | 5.1~5.2 |
| 9 | postMessage 双向校验（targetOrigin 非 '*'、event.origin 白名单） | 5.3 |
| 10 | 外链 target=_blank 显式 rel="noopener noreferrer"；window.open 带 noopener features | 6.2 |
| 11 | 页面 referrer policy 已声明（默认 strict-origin-when-cross-origin，敏感页更紧） | 5.5 |
| 12 | 第三方 CDN 脚本带 integrity + crossorigin | 8.3 |
| 13 | Trusted Types report-only 已开（或列入季度计划） | 7.4 |

---

## 9. 高频追问集

**Q1：为什么 `innerHTML` 危险、`textContent` 安全？**
期望答案：`innerHTML` 把字符串交给 HTML 解析器，数据被当标记解析，事件属性（img onerror、svg onload）、`javascript:` 链接等向量随之成为可执行 DOM（`<script>` 本身不执行，但向量远不止 script 标签）；`textContent` 创建纯文本节点，整个字符串按字面渲染，不存在解析环节。记忆口径：**解析与否是分界线**。

**Q2：CSP 能完全防 XSS 吗？**
期望答案：不能。CSP 是资源加载层闸门：拦得住"外部脚本加载"与"无 nonce 的内联脚本"，拦不住同源脚本被污染、白名单域上的新文件、不涉及资源加载的 DOM 改写类 sink（`location='javascript:...'` 等）。它不替代输出转义，是转义失效后的第二道防线；DOM sink 层面的补足靠 Trusted Types（第 7 章）。

**Q3：`sandbox="allow-scripts allow-same-origin"` 为什么等于没设？**
期望答案：同源 iframe 里的脚本拥有宿主同源身份，可以访问父页面 DOM、定位到自己这个 iframe 元素并移除 `sandbox` 属性后重载——所有限制归零（MDN 明确警示该组合）。正确姿势：不可信内容放独立源，脚本与同源身份不兼得；sandbox 声明放在宿主侧，真正的边界是源。

**Q4：noopener 和 noreferrer 区别？**
期望答案：都断开 `window.opener`（防 reverse tabnabbing）；`noreferrer` 按 MDN 规范语义"额外表现为同时指定了 noopener"，并且不发 Referer，`noopener` 单独使用仍发 Referer。现代浏览器 `target="_blank"` 已隐含 noopener（Safari 12.1 / Firefox 79 / Chrome 88 起），但 `window.open()` 与 noreferrer 都不隐含——显式写仍是推荐姿势。

**Q5：SRI 是防什么的，什么时候用？**
期望答案：防"第三方 CDN 或链路上的文件被篡改仍被执行"——integrity 哈希不匹配浏览器直接拒载。用于钉死版本的第三方 CDN 脚本/样式（配合 crossorigin="anonymous" 与 CDN 的 CORS 响应头）；不防同源文件失陷、不防白名单域名上的新增合法文件（那是 CSP 域与流程治理的事）；文件每次变更需同步更新哈希，所以不适合动态资源。

**Q6：同一份数据为什么要"多次、不同"转义？**
期望答案：数据每流经一个输出上下文（HTML 正文→属性→URL→JS→CSS），就按该上下文的规则编码一次；编码发生在输出跳变处而非入库处。漏跳 = 某个上下文可注入；重复跳 = 双重编码乱码。OWASP 口径：进 href 这类"属性 + URL"复合上下文，先 URL 编码再属性编码。

**Q7：富文本为什么必须白名单而不是黑名单？**
期望答案：HTML 向量空间太大（事件属性数百个、伪协议、编码嵌套、mXSS），黑名单永远落后；白名单"默认拒绝、显式放行"把问题从"枚举所有恶意"变成"枚举业务所需"。实现直接用 DOMPurify 并把配置纳入评审；配合 Trusted Types 让"未消毒字符串"在运行时无法进入 sink。

---

## 10. 参考资料

**规范（WHATWG / W3C）**：

- HTML Living Standard：<https://html.spec.whatwg.org/multipage/>
  - iframe `sandbox` 属性与 sandboxing 标记：`#attr-iframe-sandbox`
  - 链接类型 `noopener`/`noreferrer`/`opener`：`#link-type-noopener`、`#link-type-noreferrer`
  - `meta http-equiv` 的 Content-Security-Policy state：`#meta-http-equiv-content-security-policy`
- CSP Level 3：<https://www.w3.org/TR/CSP3/>
  - meta 下发限制（Report-Only 头、`report-uri`/`frame-ancestors`/`sandbox` 不支持）与"meta 策略不作用于其之前的内容"：§3.3 The `<meta>` element（Note）
  - `strict-dynamic` 语义与向后兼容回退：script-src 指令一节
- Trusted Types 规范：<https://w3c.github.io/webappsec-trusted-types/dist/spec/>（sink 清单、policy 语义）

**MDN（行为与兼容性佐证，本文核验所用）**：

- iframe sandbox（token 全表、allow-scripts+allow-same-origin 警示）：<https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe>
- `rel="noopener"`（target=_blank 隐含行为）：<https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel/noopener>
- `rel="noreferrer"`（隐含 noopener 原句）：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/noreferrer>
- Trusted Types API（Baseline 2026 状态、tinyfill、指令清单）：<https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API>
- `require-trusted-types-for`（'script' 值、DOMPurify policy 示例）：<https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for>
- CSP 头与下发方式：<https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy>
- Subresource Integrity：<https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity>

**OWASP Cheat Sheet 系列**：

- XSS Prevention（Output Encoding Rules Summary、五类编码、危险上下文清单）：<https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html>
- DOM based XSS Prevention：<https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html>
- Clickjacking Defense：<https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html>

**web.dev / 厂商文档**：

- web.dev CSP 指南（default-src 不回退清单、nonce/hash 实践）：<https://web.dev/articles/csp>
- Chrome for Developers · CSP：<https://developer.chrome.com/docs/privacy-security/csp>
- web.dev Trusted Types：<https://web.dev/articles/trusted-types>
- Safari 26.0 Release Notes（Trusted Types 支持落地）：<https://developer.apple.com/documentation/safari-release-notes/safari-26-release-notes/>
- Firefox 79 release notes（隐含 noopener）：<https://hacks.mozilla.org/2020/07/firefox-79/>

**工具与库**：

- DOMPurify（白名单 sanitize）：<https://github.com/cure53/DOMPurify>
- CSP Evaluator（策略体检）：<https://csp-evaluator.withgoogle.com/>

**兄弟专题（真正相关处）**：[总结](summary.md)、[media-and-embeds](media-and-embeds.md)（iframe 基础与 postMessage 时序）、[parsing-and-script-loading](parsing-and-script-loading.md)（inline script 与 CSP 交叉）、[web-components-and-modern-html](web-components-and-modern-html.md)（shadow DOM 与 Trusted Types）。

---

## 附：一页速记

**XSS 与转义**
1. XSS 三类（存储/反射/DOM）只是路径不同，终点都是"source → sink → 执行"；修复位置按路径找。
2. 五个危险字符 `& < > " '`，先转 `&`；实体三写法（命名/十进制/十六进制）等价。
3. 转义按**输出上下文**选：正文=实体、属性=实体+加引号、URL 参数=encodeURIComponent、JS=JSON.stringify+HTML 转义、CSS=setProperty；进 href 先 URL 编码再属性编码。
4. `javascript:`/`data:` URL 是 scheme 层问题，转义无效，唯一防线是解码后的 scheme 白名单（safeUrl）。

**DOM API 与 sanitize**
5. textContent 不解析=安全默认；innerHTML/outerHTML/insertAdjacentHTML/document.write/createContextualFragment 都是解析型 sink；innerHTML 里的 `<script>` 不执行但事件属性/伪协议会。
6. 属性入口也是口：setAttribute 的 href/src 过白名单、on* 一律 addEventListener。
7. 富文本：DOMParser 安全解析（脚本不执行）+ DOMPurify 白名单消毒；白名单优于黑名单，mXSS 靠跟随上游修复。

**CSP**
8. header 完整、meta 受限：meta 不支持 Report-Only、report-uri/report-to、frame-ancestors、sandbox，且只管 meta 之后的内容。
9. default-src 不回退到 base-uri/form-action/frame-ancestors/sandbox——必须显式设。
10. nonce（每响应随机）或 hash（内容固定）替代 unsafe-inline；有 nonce/hash 时新浏览器忽略 unsafe-inline。
11. strict-dynamic：nonce 信任沿"可信脚本动态创建"传播，host 白名单与 unsafe-inline 被忽略；旧浏览器忽略 strict-dynamic 退回白名单——规范内置向后兼容。
12. CSP 防资源加载、不防同源污染与无加载类 DOM sink；它是第二道防线，不替代转义。

**iframe 与链接**
13. sandbox 空=全禁，token 逐项解除；同源 + allow-scripts + allow-same-origin = 可自移除 sandbox，等于没设；不可信内容必须独立源。
14. postMessage 双向校验：发送指定 targetOrigin（非 '*'），接收验 event.origin 白名单。
15. 防点击劫持：frame-ancestors（必须 header）+ X-Frame-Options 兼容双发。
16. target=_blank 现代浏览器隐含 noopener（Safari 12.1/Firefox 79/Chrome 88）；window.open 不隐含——features 里带 noopener；noreferrer 隐含 noopener 且不发 Referer。

**Trusted Types 与工程**
17. TT 把字符串→DOM sink 改成"类型化值经策略检查点"：require-trusted-types-for 'script' + trusted-types 名单；先 report-only 后 enforce。
18. 兼容性（2026-11）：Chrome/Edge 83、Safari 26、Firefox 148，Baseline 2026 Newly available；tinyfill 统一代码路径。
19. SRI（integrity+crossorigin）锁"文件内容"，CSP 锁"域名"，互补；只适合钉版本的第三方静态资源。
20. 豁免口收口：七个关键词全局搜索→合并到唯一组件→lint/CI 固化→TT report-only 运行时兜底。

**一句话**
> 前端安全的四层防线回答同一个问题的四个侧面——转义保证**数据以数据的方式输出**，CSP 保证**代码只从可信地址加载**，sandbox 保证**不可信内容跑在不可越界的载体里**，Trusted Types 保证**字符串永远无法直接流进执行汇**；面试时把"数据与代码的边界"画在这四层上，比背任何单点配置都更能体现体系感。
