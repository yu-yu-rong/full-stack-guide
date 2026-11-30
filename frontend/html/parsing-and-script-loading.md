# 解析、脚本加载与渲染阻塞：从字节流到可交互 DOM

> 一句话概括：浏览器把网络上的字节流变成可交互页面，走的是一条「编码探测 → 分词 → 树构建 → 脚本调度 → 渲染」的确定性流水线；**解析可以被同步脚本暂停、渲染会被未就绪的 CSS 卡住、defer/async/module 则改写脚本的调度位置**——本文把每个环节的机制、规范依据、边界与排查手段一次讲清。

预计阅读时间：大约 70 分钟

所属主题：[HTML 常见面试题总结](summary.md)

**版本基线**：本文以 **WHATWG HTML Living Standard**（2025~2026 各浏览器稳定实现）为基线，规范锚点用 WHATWG 章节号（如 WHATWG HTML §4.12.1 The script element）或 MDN 页面标注；Speculation Rules API、`blocking="render"` 等新特性的浏览器兼容差异单独注明，无法逐版本核验的细节标注「未验证」。可运行示例均为完整 HTML/JS 片段，可直接在浏览器中验证。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.4、3.1、4.1~4.2、9 | 字节流怎么变 DOM、sync/defer/async 三种加载、CSS 阻塞什么、DCL 与 load 区别 |
| 中级（1~3 年） | 全部，重点 1.4~1.6、2.5~2.8、3.2~3.4、4.3、5、6.1 | 解析容错算法、规范里四类脚本去处、动态插入默认 async、preload scanner、资源提示词选型 |
| 高级（3 年+） | 1.5~1.6、2.6~2.8、3.2、5.2~5.3、8 全部 | 容错边界与排查、CSSOM 对脚本执行的连锁阻塞、盲区清单、Navigation Timing 定位 |
| 选型/资深 | 2.8、6、7、8.4、9 | 资源提示词与 Speculation Rules 的组合策略、渲染阻塞可控性、度量口径 |

目录：

1. 从字节流到 DOM：解析全链路
2. 脚本的三种加载模型：sync / defer / async / module
3. CSS 与渲染阻塞：为什么 CSS 不挡解析却挡渲染
4. 关键时序：readyState、DOMContentLoaded 与 load
5. 预加载扫描器（preload scanner）
6. 资源提示词与优先级
7. 现代优化：Speculation Rules 与渲染阻塞可控性
8. 边界与排查：defer 的例外、CSP 与性能定位
9. 高频追问集
10. 参考资料

---

## 1. 从字节流到 DOM：解析全链路

### 1.1 全链路总览

**结论**：HTML 解析是一条纯主线程的确定性流水线——网络字节流进来后，先定编码，再分词（tokenization），分出的 token 逐个喂给树构建（tree construction），产出 DOM。规范把这套算法（包括容错行为）定义得足够细，**同一份"坏"标记在不同浏览器里得到的 DOM 是一致的**——这是 HTML 解析与"随便猜猜的容错"的本质区别。

```mermaid
flowchart TD
    A["网络字节流<br/>（HTTP 响应 body）"] --> B["编码探测<br/>BOM → HTTP header → meta charset 预扫描"]
    B --> C["字节 → 字符流<br/>（13.2.3.5 预处理）"]
    C --> D["分词 tokenizer<br/>产出 token 流"]
    D --> E["树构建 tree construction<br/>insertion mode + 开放元素栈"]
    E -->|"遇到同步脚本"| F["暂停解析<br/>下载并执行脚本"]
    F -->|"脚本可能 document.write"| C
    E --> G["DOM 构建完成<br/>readyState = interactive"]
    G --> H["执行 defer 列表（含全部 module）"]
    H --> I["DOMContentLoaded"]
    I --> J["图片等子资源就绪<br/>readyState = complete → load"]
```

规范章节对应关系：编码在 §13.2.3 The input byte stream（含 §13.2.3.2 Determining the character encoding），分词在 §13.2.5 Tokenization，树构建在 §13.2.6 Tree construction，收尾事件在 §13.2.7 The end。中间任何一步的行为都被写成了**算法**，而不是"建议"。

### 1.2 编码探测：先解决"这些字节是什么字"

**结论**：解析器的第一件事不是找 `<html>`，而是确定字符编码。判定优先级从高到低：**BOM → HTTP `Content-Type` 头 → `meta charset` 预扫描（前 1024 字节）→ 去兜底的编码嗅探/默认值**。编码一旦在解析中途被改判，规范允许浏览器**重走解析**（WHATWG HTML §13.2.3.4 Changing the encoding while parsing）。

机制与边界：

- `meta charset` 只能出现在 `head` 内前 1024 字节中（semantics.html `#charset1024`），所以**编码声明必须尽可能靠前**；规范建议 UA 只预扫描前 1024 字节（§13.2.3.2）。
- HTTP 头永远优先于 `meta`——这就是"服务器配了 charset，页面里写不写都行"的原因；反过来，只有 `meta` 时一个错误的 HTTP 头会覆盖你写对的值。
- 找不到声明时走浏览器嗅探（如 Latin1/本地化默认），中文页面在"忘了声明编码"时看到乱码，就是嗅探结果与真实编码不一致。
- 实践：**让 `meta charset` 是 `head` 里第一个标签**，同时服务器正确返回 `Content-Type: text/html; charset=utf-8`；两处一致，别互相打架。

### 1.3 分词：一台带容错的状态机

**结论**：分词器（tokenizer）把字符流切成 **6 种 token**：DOCTYPE、start tag、end tag、comment、character、end-of-file（WHATWG HTML §13.2.5 开头明确定义）。它是一个状态机，且状态本身带容错——`<` 不跟字母不是报错甩锅，而是被解释成文本。

| 状态（§13.2.5.x） | 进入方式 | 里面的字符如何处理 |
| --- | --- | --- |
| Data state（13.2.5.1） | 默认 | 普通 HTML 文本；`<` 进入标签解析 |
| RCDATA（13.2.5.2） | `<title>`、`<textarea>` | 只认字符与 `</title>`/`</textarea>`，其余按文本 |
| RAWTEXT（13.2.5.3） | `<style>`、`<xmp>` 等 | 纯文本，直到对应结束标签 |
| Script data（13.2.5.4） | `<script>` | 纯文本，直到 `</script>` |
| PLAINTEXT（13.2.5.5） | 废弃元素 `<plaintext>` start tag（`<xmp>` 等走的是 RAWTEXT） | 之后一切全是文本，**没有回头路** |

两个高频细节：

- **Script data state 是 XSS 转义之所以必要的原因**：`<script>` 里不能出现字面量 `</script>`——哪怕它出现在 JS 字符串里，分词器也会把它当成脚本结束标签。要在 JS 里写这个串，必须拆开：`'</scr' + 'ipt>'` 或转义为 `<\/script>`。
- **自闭合斜杠在 HTML 里基本是摆设**：start tag token 带自闭合 flag 时，如果不是 void 元素（`<br>`、`<img>` 等）或 foreign content（SVG/MathML），flag 不被承认即构成 parse error，`/` 被忽略（§13.2.5）。`<div/>` 在 HTML 文档里等价于 `<div>`——这就是"HTML 里 XML 自闭合不生效"的规范依据。

### 1.4 树构建：insertion mode、开放元素栈与隐式节点

**结论**：树构建器（tree builder）逐个消费 token，按当前 **insertion mode**（插入模式）决定动作，维护三件核心状态：**开放元素栈**（stack of open elements，§13.2.4.2）、**活动格式化元素列表**（list of active formatting elements，§13.2.4.3）和**元素指针**（form element pointer 等，§13.2.4.4）。你从未写过 `<html>`、`<head>`、`<tbody>`，DOM 里却总是有——它们是树构建器**隐式创建**的。

机制要点：

- insertion mode 是一棵大状态机：initial → before html → before head → in head → after head → in body → in table → in cell → in select → after body……（§13.2.4.1）。每个 mode 定义了"这个 token 在这里出现该怎么处理"。
- **generate implied end tags**（§13.2.6，锚点 `#generate-implied-end-tags`）：在特定 token 到来时，自动补上 `p`、`li`、`td` 等元素的结束标签——"隐式结束标签"是容错算法的正式组成部分，不是浏览器的临场发挥。
- 活动格式化元素列表服务于格式化元素（`b`/`i` 等）的"重开"逻辑：`<b>1<p>2</b>3</p>` 这种错位嵌套交给 **adoption agency algorithm**（§13.2.6，锚点 `#adoption-agency-algorithm`）整理。
- `document.write` 之所以能"插入任意文本"，就是因为它把字符直接塞回**输入流**，重新从分词器走一遍（见 1.6）。

### 1.5 HTML 容错：解析器怎么收拾"坏"标记

**结论**：HTML 解析器从不"报错退出"。所有不规范输入都走 §13.2.2 Parse errors 登记的**确定性恢复算法**——错误照记（DevTools 可见），但 DOM 结果唯一。面试里最有价值的是能说出"浏览器不是猜的，是按算法修的"。

常见坏输入与恢复结果（全部有规范依据）：

| 输入 | 解析器行为 | 依据 |
| --- | --- | --- |
| `<p>one<p>two` | 第二个 `<p>` 到来时，若开放元素栈里在 button scope 内有 `p`，先补 `</p>` 再开新段（段不嵌套） | §13.2.6 in body 规则 |
| `<ul><li>a<li>b</ul>` | 同理，`li`/`dd`/`dt` 在同层新项出现时自动闭合上一项 | §13.2.6 in body 规则 |
| `<b>1<p>2</b>3</p>` | adoption agency algorithm 整理为 `<b>1</b><p><b>2</b>3</p>`——结束标签"穿越"了 `p`，格式化元素在 `p` 内被重新打开 | §13.2.6 `#adoption-agency-algorithm` |
| `<table>ABCD<tr>…</table>` | 裸文本对表格 mode 是非法 token，触发 **foster parenting**（收养/寄养）：文本节点被插到 `table` **前面**，DOM 里 `table` 的前一个兄弟是 `"ABCD"` | §13.2.6 `#foster-parent`；§13.2.10 给出了该示例 |
| `<table><b>x</b></table>` | 同上，`b` 与文本被寄养到表格外 | 同上 |
| 文档到 EOF 仍有未闭合标签 | 逐层 pop 开放元素栈，能补的补上（如 `</body>` 前的 `<div><span>`） | §13.2.7 The end |
| `<form><div><form>` | 第二个 form start token 被直接忽略（form pointer 已占用） | §13.2.6 in body 规则 |
| `<image src=…>` | 按处理 `<img>` 处理——这是规范写死的兼容行为 | §13.2.6（"An `image` start tag token is handled by the tree builder"） |
| `</br>` | 按 `<br>` start token 处理（parse error 照记） | §13.2.6 in body 规则 |
| 标签内多余的 `/`（如 `<div/>`） | 自闭合 flag 不被承认 → 忽略 `/`，元素照常打开 | §13.2.5 |
| `<td>` 出现在表外 | 被 in body mode 丢弃/降级处理，不会撑破 DOM 结构 | §13.2.6 in body 规则 |

可运行的验证示例——把下面的存成 HTML 打开，在控制台执行 `document.body.firstChild.textContent` 会得到 `"ABCD"`：

```html
<table>ABCD<tr><td>cell</td></tr></table>
<script>
  // foster parenting：裸文本没进表格，而是成了 table 的前一个兄弟节点
  console.log(document.body.firstChild.textContent); // "ABCD"
  console.log(document.body.firstChild.nodeName);    // "#text"
</script>
```

**边界与代价**：容错是双刃剑。它保证旧页面永远能显示，但也意味着**模板拼接错误的 HTML 不会在"解析期"失败**——错位只会在 DOM 树里以奇怪形状体现（例如表格行整个消失、内容跑到表格外）。SSR 输出与富文本渲染要靠工具（如 HTML validator、测试快照）兜底，别指望解析器替你发现业务性错误。

### 1.6 document.write：为什么"解析中途写文档"是毒药

**结论**：`document.write()` 的语义是把字符串**追加进解析器当前正在消费的输入流**（WHATWG HTML §8.4.3：*"In general, adds the given string(s) to the Document's input stream"*），因此它能在解析中途同步注入任意标记——这也正是它危险的全部来源。

危险点逐条拆：

- **它把脚本执行和解析重新耦合**。`document.write('<script src="x.js"></script>')` 会把一个**同步脚本**塞进流里，解析器再次暂停等它下载执行，形成"脚本等脚本"的串行链——这是它对性能最典型的伤害。
- **在 deferred/async 脚本或解析完成后调用，会隐式清空整个文档**。规范原文：*"the call can clear the current page first, as if `document.open()` had been called"*——defer 脚本执行时解析器已关，插入点不存在，于是按"打开新文档"处理，页面瞬间变白。规范的 **ignore-destructive-writes counter** 会阻止外部脚本通过这种隐式 `document.open()`"吹掉"整个文档（§8.4.3），但拦不住你自己的第一手调用。
- **被现代浏览器限制**：XML 文档上抛 `InvalidStateError`；自定义元素构造器执行期间调用同样抛 `InvalidStateError`（§8.4.3）。Chrome 还对"经由缓存生成的页面加载"禁用了 parser-inserted 的 `document.write`（Chrome 干预措施，2016 年起，具体拦截范围随版本变化，未逐版核验）。
- **它让解析与网络无法并行优化**：写入的标记对 preload scanner（第 5 章）不可见，写入脚本的下载时机不可预测。

**实践/追问**：唯一还算正当的用途是"旧广告/统计脚本仍要求同步 write"的兼容垫片（自己拼 iframe 或用 `postMessage` 模拟流式写入）。新代码一律禁用——ESLint 的 `no-restricted-syntax` 或 `no-eval` 类规则里应明确禁掉它。追问"defer 脚本里 document.write 会怎样"，答：隐式 `document.open()` 清空文档，这正是它被规范与引擎双重劝退的原因。

---

## 2. 脚本的三种加载模型：sync / defer / async / module

### 2.1 默认（同步）脚本：pending parsing-blocking script

**结论**：`<script src="a.js"></script>`（无 `defer`/`async`、非 module）是唯一"**既阻塞解析又阻塞渲染**"的加载方式：解析器停在那里，等脚本下载完、执行完，才继续吃后续字节。

**机制**（WHATWG HTML §4.12.1.1 Processing model，分支已逐一核对）：外部 classic 脚本准备阶段会把自己登记为 parser document 的 **pending parsing-blocking script**，并对该元素 **block rendering**（锚点 `#pending-parsing-blocking-script`、`dom.html#block-rendering`）；解析器跑到这个位置时会自旋等待，直到脚本能执行为止。inline classic 脚本同理在原位同步执行（module 见 2.5）。

```html
<!-- 最慢的写法：三段脚本串行，每段都"下载→执行→才继续解析" -->
<script src="a.js"></script>
<script src="b.js"></script>
<script src="c.js"></script>
```

### 2.2 defer：下载不停解析，执行在 DCL 前、按文档顺序

**结论**：`<script defer src="a.js"></script>` 的下载与解析并行；脚本被加入 **list of scripts that will execute when the document has finished parsing**（"文档解析完才执行的脚本列表"，§4.12.1.1）。解析完成后、`DOMContentLoaded` 触发前，按**文档出现顺序**逐个执行——顺序确定、时机确定（DCL 前）。

关键细节：

- `defer` 对 **inline 脚本无效**（没有 `src` 时该属性被忽略，MDN《script element》明确）；只对外部 classic 脚本有意义。
- 列表是**有序列表**且按登记顺序（即树序）执行，所以多个 defer 脚本天然等价于"保持顺序的无阻塞加载"。
- defer 列表 draining 完成是 `DOMContentLoaded` 的前置条件之一（§13.2.7 The end；MDN DOMContentLoaded 页原文：*"fires when the HTML document has been completely parsed, and all deferred scripts … have downloaded and executed"*）。

### 2.3 async：下载完即执行，乱序

**结论**：`<script async src="a.js"></script>` 的下载与解析并行，但**一就绪就执行**（在主线程取到执行机会时立刻跑），既不等解析完成，也不互相等——多个 async 脚本**执行顺序 = 完成顺序**，与文档顺序无关。

**机制**：async 脚本进入的是 **set of scripts that will execute as soon as possible**——注意规范用的是 **set（集合）**，不是 list：集合没有顺序语义，谁的结果先 ready 谁先执行（§4.12.1.1，锚点 `#set-of-scripts-that-will-execute-as-soon-as-possible`）。它不阻塞解析，也不阻塞 DCL，但**会推迟 `load` 事件**（delay the load event）。

### 2.4 四类加载方式总对比

| 维度 | `<script src>`（同步） | `<script defer>` | `<script async>` | `<script type="module">` |
| --- | --- | --- | --- | --- |
| 阻塞解析 | **是** | 否 | 否 | 否 |
| 执行时机 | 下载完立即（解析原地等待） | 解析完、**DCL 前** | 下载完尽快 | 默认 defer；加 `async` 属性则同 async |
| 执行顺序 | 文档序（但整条流水线串行） | **文档序保证** | 完成序（乱序） | 默认文档序；`async` 后乱序 |
| 影响 DCL | 是（它自己跑完解析才结束） | **是** | 否 | 默认**是**（= defer）；带 `async` 否 |
| 影响 load | 是 | 是 | **是** | 是 |
| inline 写法 | 立即执行 | 属性被忽略 | 属性被忽略 | **也 defer**（见 2.5） |
| 典型用途 | 顺序强依赖的遗留脚本 | 统计/主应用入口 | 无依赖的独立脚本（埋点、地图 SDK） | 现代应用入口 |

规范原文（§4.12.1.1 四个分支，已核对）按优先级依次判断——**async 优先于 defer**：

1. 有 `async` 属性，或 **force async** flag 为真 → 加入 *set of scripts that will execute as soon as possible*；
2. 否则，不是 parser-inserted（动态插入）→ 加入 *list of scripts that will execute in order as soon as possible*（有序、但不保证在 DCL 前，见 2.8）；
3. 否则，有 `defer` 属性，或 type 是 `module` → 加入 *list of scripts that will execute when the document has finished parsing*；
4. 否则 → 成为 *pending parsing-blocking script*，同步阻塞。

由此直接得出高频结论：**`<script defer async src>` 同写时按 async 处理**（第 1 条分支命中）；**module 脚本默认落在 defer 列表**（第 3 条分支命中，与是否有 `defer` 属性无关）。

### 2.5 时序图：一条时间线看懂四种脚本

```mermaid
sequenceDiagram
    participant P as HTML 解析器（主线程）
    participant N as 网络
    participant E as 脚本执行
    Note over P: 解析 head：遇到 a.js（同步）
    P->>N: 请求 a.js，解析暂停
    N->>E: a.js 就绪
    E->>E: 执行 a.js（sync）
    E-->>P: 完成后才继续解析
    Note over P: 继续解析：b.js(defer) c.js(async) 图片…<br/>下载全部并行，解析不停
    P->>N: 并行请求 b.js / c.js / 图片
    Note over P: 解析到文档末尾，树构建完成<br/>readyState = interactive
    P->>E: 按 b.js(+) 等文档序执行 defer/module 列表
    E-->>P: 列表清空 → DOMContentLoaded
    Note over N: c.js(async) 某个时刻就绪
    N->>E: 执行 c.js（可能在 DCL 前，也可能在 DCL 后）
    Note over P: 图片、async 脚本等全部就绪<br/>readyState = complete → load
```

可运行的顺序验证示例（把 log 顺序写在注释里，本地打开对比）：

```html
<!DOCTYPE html>
<script src="sync.js"></script>            <!-- 1. 解析暂停，先执行 -->
<link rel="stylesheet" href="slow.css">    <!-- 慢 CSS：见第 3 章，会挡住后面的脚本执行 -->
<script defer src="defer.js"></script>     <!-- 3. 解析完、DCL 前执行 -->
<script async src="async.js"></script>     <!-- 2 或 4：完成即执行，顺序不定 -->
<script type="module">console.log('inline module'); // 3 系列：也在 defer 列表</script>
<script>
  document.addEventListener('DOMContentLoaded', () => console.log('DCL'));
  window.addEventListener('load', () => console.log('load'));
  // 稳定输出：sync → (defer 与 inline module 按文档序) → DCL → load
  // async.js 位置不定：它早到就插在 defer 之前，晚到就在 DCL 之后
</script>
```

### 2.6 type=module：默认 defer、nomodule 回退与动态 import()

**结论**：`type="module"` 的处理流程**本身就是 deferred**（WHATWG HTML §4.12.1；MDN：*"The processing of the script contents is deferred. The `charset` and `defer` attributes have no effect."*）。且与 classic 脚本不同——**inline module 也不立即执行**：规范在处理 inline module 时特意排队一个任务，注释原文 *"even if the inline module script has no dependencies or synchronously results in a parse error, we won't proceed to execute the script element synchronously"*（§4.12.1.1 note）。这是"inline classic 立即跑、inline module 等解析完"的经典差异点。

三条配套规则：

- **nomodule**：支持 module 的浏览器忽略带 `nomodule` 的脚本，用它给老浏览器喂降级代码（MDN 给出的经典双写法：`<script type="module" src="main.js"></script>` + `<script nomodule src="fallback.js"></script>`）。2026 年的浏览器矩阵下主要用于兼容极老旧 WebView，多数项目已可省略。
- **动态 `import()`**：运行时按需拉取 module 图，返回 Promise；它的下载发现只发生在执行 `import()` 那一刻，preload scanner 看不见（见 5.2）。调度细节（microtask、模块图求值顺序）见 [模块系统：CommonJS 与 ESM](../javascript/modules-commonjs-and-esm.md)，事件循环侧见 [事件循环](../javascript/event-loop.md)。
- module 默认走 CORS 模式跨域获取（classic 脚本不需要），跨域 CDN 直引 module 时服务端必须配好 CORS 头。

### 2.7 边界：脚本执行还要"等 CSS"（第 3 章的伏笔）

**结论**：无论 sync/defer/async/module，**classic 脚本执行前若文档存在"blocking scripts 的样式表"，浏览器会先自旋等样式表就绪**（§4.12.1.1 执行步骤引用 semantics.html `#has-a-style-sheet-that-is-blocking-scripts`）。所以"defer 不阻塞解析"不等于"defer 不受 CSS 影响"——head 里慢 CSS 之后的 defer 脚本，执行时机被 CSS 拖延，进而连带拖慢 DCL（机制展开见 3.2）。

### 2.8 动态插入 script：默认 async，`script.async=false` 换"有序"

**结论**：`document.createElement('script')` 插入 DOM 后，默认**等同 async**：规范给每个 script 元素一个 **force async** flag（锚点 `#script-force-async`），动态创建时为 true，于是 §4.12.1.1 第 1 分支命中——进入"尽快执行"集合，乱序。这是"埋点脚本动态插入后顺序失控"的规范根源。

在插入 DOM **之前**设置 `script.async = false`，force async 被清掉，脚本改走第 2 分支：加入 **list of scripts that will execute in order as soon as possible**——保序，但**不保证在 DCL 前**（它不在 defer 列表里）。插入之后再设 `async=false` 无效。

```html
<script>
  // 有序动态加载：必须先设 async=false，再 appendChild
  const urls = ['a.js', 'b.js', 'c.js'];
  for (const url of urls) {
    const s = document.createElement('script');
    s.src = url;
    s.async = false;          // 关键：插入前设置才生效
    document.head.appendChild(s);
  }
  // a/b/c 仍按序执行；但都在"尽快执行"队列，可能晚于 DCL
</script>
```

| 写法 | 阻塞解析 | 顺序 | 与 DCL 的关系 |
| --- | --- | --- | --- |
| 动态插入，不设 async | 否 | 乱序（完成序） | 不等它 |
| 动态插入 + 插入前 `async=false` | 否 | **插入序（FIFO）** | 不等它 |
| `<script defer>`（parser-inserted） | 否 | 文档序 | **执行完才 DCL** |

---

## 3. CSS 与渲染阻塞：为什么 CSS 不挡解析却挡渲染

### 3.1 结论先行

**结论**：浏览器**不会**因为 CSS 未就绪而暂停 HTML 解析（解析照常产出 DOM），但会**暂停渲染**（不绘制、不布局）——因为带样式的首次绘制需要完整 CSSOM；同时会**暂停"文档后面的脚本执行"**——因为脚本可能读样式。一句话：CSS 阻塞渲染，且通过阻塞脚本间接阻塞 DCL，但从不阻塞解析与下载。

MDN《How browsers work》的表述可直接引用：*"Waiting to obtain CSS doesn't block HTML parsing or downloading, but it does block JavaScript because scripts are often used to query CSS properties' impact on elements."*

### 3.2 机制：脚本执行前的 CSSOM 等待，是一条连锁链

**机制**：规范把"样式表未就绪"定义为 *style sheet that is blocking scripts*（semantics.html，dfn `#has-a-style-sheet-that-is-blocking-scripts`）：脚本要执行，必须先等到文档 *has no style sheet that is blocking scripts*。浏览器必须保证 `getComputedStyle()` 拿到的是最终样式，而样式的最终值依赖全部样式表——于是执行任何可能读样式的脚本前，先等 CSSOM 完整。

连锁反应要连起来讲（面试加分点）：

```mermaid
flowchart LR
    A["head 里慢 CSS"] --> B["阻塞其后脚本的执行"]
    B --> C["defer/module 脚本被拖住"]
    C --> D["defer 列表迟迟不清空"]
    D --> E["DOMContentLoaded 被连带推迟"]
    A --> F["render-blocking：首帧被推迟"]
```

两个常被追问的推论：

- **async 脚本也躲不开**：async 只解决"下载不阻塞解析"，执行仍排在 CSSOM 之后（3.2 开头的规范规则对它同样适用）。
- **DCL 并不"直接"等 CSS**（MDN DOMContentLoaded 页原文：*"DOMContentLoaded does not wait for stylesheets to load"*），但如果 CSS 拖住了 defer 脚本，DCL 会被**间接**拖住。这两句话同时成立，面试容易考。

### 3.3 FOUC：无样式内容闪现什么时候发生

**结论**：FOUC（Flash of Unstyled Content）是"内容先于样式可见"的现象。在"CSS 正常放 head"的页面上它几乎不会发生（render-blocking 的 CSS 先于首帧就绪）；它主要出现在以下工程错误里：

| 场景 | 原因 | 对策 |
| --- | --- | --- |
| 用 JS 动态注入 `<link>`/`<style>` | 样式晚于内容到达，首帧已用无样式 DOM 绘出 | 关键 CSS 静态写在 head；动态样式用 CSSOM 已就绪后再切换 |
| `@import` 链式加载 | 第二层 CSS 要等第一层下载解析后才发现，窗口期内容裸奔 | 打包合并/内联关键 CSS，避免 import 链 |
| 关键 CSS 被主动异步化（loadCSS 类方案） | 渲染阻塞被解除，首帧按无样式 DOM 绘出 | 只对非关键 CSS 异步；首屏关键 CSS 仍内联/前置 |
| 字体闪现 FOUT（广义 FOUC 的字体版） | 字体在 CSSOM 之后才被发现（见 5.2），先按回退字体渲染 | `<link rel="preload">` 字体（带正确 `crossorigin`）+ `font-display` |

**边界**：render-blocking 阻住的是"首帧"，页面不是纯白就是无样式二选一——把所有 CSS 都阻塞化（巨型未拆分 CSS）换成的是"白屏变长"，把 CSS 全部异步化换的是"FOUC"。正确的折中是：首屏关键 CSS 内联/前置，其余 CSS 异步或低优先级。

### 3.4 link 放 body 的行为与代价

**结论**：规范上样式表是否 render-blocking 与元素位置无关（`link`/`style` 默认 *potentially render-blocking*，semantics.html；阻塞的是 `dom.html#block-rendering` 定义的"渲染"），body 中段的 `<link rel="stylesheet">` 在现代浏览器里同样会卡住渲染。差别在工程侧：

- **发现时间不同**：head 里的 CSS 由 preload scanner 尽早发现；body 中段的 CSS 要等解析推进到那里（或扫描器扫到）才开始下载，等于把阻塞窗口后移。
- **阻塞范围不同**：中途插入的 render-blocking CSS 卡住的是"它之后内容的可交互与绘制节奏"，让"已解析但未绘制"的内容堆积。
- **实践**：CSS 一律进 head；确需按路由拆分时，用 SSR 输出路由级 CSS 到 head，而不是在组件树里散落 `<link>`。head 里的 `link`/`meta` 语义细节见 [文档结构、head 与语义化](document-structure-and-semantics.md)。

---

## 4. 关键时序：readyState、DOMContentLoaded 与 load

### 4.1 readyState 三态迁移

**结论**：`document.readyState` 有三个值，迁移点与两个事件严格对齐（spec 锚点 `dom.html#current-document-readiness`；MDN Document.readyState）：

```mermaid
flowchart LR
    A["loading<br/>解析进行中"] -->|"解析完成、树构建结束"| B["interactive<br/>defer/module 还没跑完"]
    B -->|"defer 列表执行完"| C["DOMContentLoaded"]
    C -->|"全部 delaying 资源就绪"| D["complete<br/>load 即将触发"]
    D --> E["window load"]
    B -. readystatechange .- A
    C -. readystatechange .- B
    E -. readystatechange .- D
```

MDN 对两处关键的措辞（已核对原文）：`interactive` 是 *"the document has been parsed but sub-resources such as deferred and module scripts, images, stylesheets, and frames are still loading"*；且 *"Once in this state, and the deferred and module scripts have executed, the `DOMContentLoaded` event fires"*。即：**interactive 先于 defer 执行、DCL 又先于 complete/load**。每次迁移都触发 `readystatechange` 事件，因此它是 DCL/load 的"等价监听入口"。

### 4.2 DCL 与 load 各等什么

**结论**：`DOMContentLoaded` 等"解析 + defer 列表（含全部 module）"；`load` 等"所有 delay the load event 的资源"。谁影响谁，一张表说清：

| 资源/脚本 | 阻塞解析 | 影响 DOMContentLoaded | 影响 load |
| --- | --- | --- | --- |
| 同步 `<script src>`（classic） | 是 | 是（它执行完解析才结束） | 是 |
| inline classic `<script>` | 是（原地执行） | 是 | 是 |
| `<script defer src>` | 否 | **是** | 是 |
| `<script type="module">`（含 inline，默认） | 否 | **是** | 是 |
| `<script type="module" async>` | 否 | 否 | 是 |
| `<script async src>`（classic） | 否 | 否 | **是** |
| `<img>` / iframe / 慢 CSS | CSS：否 | 间接（拖 defer 脚本时）；图片/iframe：否 | **是** |

MDN DOMContentLoaded 页的原文可直接背：*"The `DOMContentLoaded` event fires when the HTML document has been completely parsed, and all deferred scripts (`<script defer src="…">` and `<script type="module">`) have downloaded and executed."*，且明确 *"does not wait for other things like images, subframes, and async scripts"*。

### 4.3 实践：监听时机的兜底写法

**结论**：DCL 只触发一次，而 async 脚本、动态注入脚本、`await` 之后恢复的代码都可能**错过**它——可靠做法是按 `readyState` 分支兜底（MDN 给出的官方模式）：

```js
function init() { /* 应用入口 */ }

if (document.readyState === 'loading') {
  document.addEventListener('DOMContentLoaded', init);
} else {
  init(); // interactive/complete：DCL 已过，直接跑
}
```

**追问**：为什么不存在 `onDOMContentLoaded` 属性？它是普通事件（不可取消、无 handler 属性），只能 `addEventListener`；而 `window.onload` 这类 handler 属性只属于有 handler 的标准事件。微任务/任务在这个时间线上的穿插规则（例如 defer 脚本之间是否插入微任务清空）见 [事件循环](../javascript/event-loop.md)，本文不展开。

---

## 5. 预加载扫描器（preload scanner）

### 5.1 机制：解析主线程被卡住时，谁来继续"看"下游

**结论**：主解析器被 `pending parsing-blocking script` 卡住时，浏览器会启动一个**独立的轻量扫描器**继续向下游扫标记，提前发起下载，让"等脚本"的时间不被浪费。WHATWG HTML §13.2.8 Speculative HTML parsing 把它写成了规范章节（命名 *speculative HTML parser*），原文要点（已核对）：

- 目标时机：*"speculatively fetch resources that are declared in the HTML markup while the HTML parser is waiting for a pending parsing-blocking script to be fetched and executed, or during normal parsing, at the time an element is created for a token"*；
- 约束：*"must not speculatively fetch resources that would not be fetched with the normal HTML parser, under the assumption that the script that is blocking the HTML parser does nothing"*——即扫描器**只扫"标记里写死的资源"**，不预测脚本行为。

MDN《How browsers work》给的行为描述：*"The preload scanner parses the available content and requests high-priority resources like CSS, JavaScript, and web fonts."* 它扫描到 `script src`（无论 sync/defer/async）、`link rel=stylesheet`、`img` 等就发起请求——**这就是 defer/async 脚本"下载提前"的来源：不是 defer/async 让下载变早，而是扫描器让下载不等解析**。同步脚本的下载同样被提前（Chrome 会标注 speculative），但它的执行与解析暂停救不了。

### 5.2 它能救什么、救不了什么

| 资源类型 | 扫描器能否提前发现 | 原因 |
| --- | --- | --- |
| head/body 里静态 `<script src>`（sync/defer/async） | ✅ | 直接写在标记里 |
| `<link rel=stylesheet>`、`<img src>`、`<link rel=preload>` | ✅ | 标记声明式资源 |
| `srcset`/`sizes` 图片 | ✅（现代实现支持） | 标记属性可静态解析 |
| CSS 里的 `@font-face` 字体、背景图 | ❌ | 扫描器不解析 CSS；字体要等 CSSOM + 布局阶段才知道字符集需要 |
| `@import` 引入的 CSS | ❌（且串行） | 要等外层 CSS 下载解析后才发现 |
| JS 动态注入的资源、`import()`、`fetch()` 的数据 | ❌ | 规范明说：假定"阻塞脚本什么也不做"也不该被预取的资源，一律不扫 |
| HTML 注释、模板字符串里的标记 | ❌ | token 流层面不是资源 |
| `<template>` 内的内容 | ❌（多数实现） | 不进入活动树构建路径 |

**盲区的通用对策**：把"JS 才会知道的资源"提前声明到标记里——字体用 `<link rel=preload as=font crossorigin>`；动态 import 的路由 chunk 用 `modulepreload`；数据请求提前用 preload/预连接（见第 6 章）。图片与 `fetchpriority` 的细节见 [媒体与嵌入](media-and-embeds.md)。

### 5.3 实践清单

- head 里保持**声明式**关键资源，不要把关键脚本/样式藏在 JS 字符串或 `document.write` 里。
- 首屏字体：`preload` + `font-display`，绕开"CSSOM 之后才发现字体"的盲区。
- 大量动态 import 的 SPA：构建期用 `modulepreload`（或打包器注入）把主图依赖提前。
- 用 DevTools Network 面板的 priority 列验证：扫描器提前发起的请求会与"解析位置"明显错开。

---

## 6. 资源提示词与优先级

### 6.1 五个资源提示词对比

**结论**：提示词家族分两组——**服务当前导航**（preload/modulepreload/preconnect/dns-prefetch）与**服务下一次导航**（prefetch/Speculation Rules）。误用的代价不是"无效"，而是双倍下载、带宽争抢或控制台告警。

| 提示词 | 目标 | 浏览器行为 | 缓存位置 | 相对优先级 | 误用代价 |
| --- | --- | --- | --- | --- | --- |
| `<link rel=preload as=…>` | **当前页**即将用的关键资源 | 提前下载，不执行不解析 | 每文档内存缓存（MDN：per-document in-memory cache） | 高 | 当前页没用到 → 浪费带宽并触发告警；`as`/`crossorigin` 不匹配 → **双下载** |
| `<link rel=modulepreload>` | 当前页的 **module 及其依赖图** | 下载 + 解析 + 编译，入 module map | module map（内存） | 高 | 同 preload；依赖需逐一声明（自动拉依赖是实现自由项，MDN 明示） |
| `<link rel=prefetch>` | **下一次导航**的文档/子资源 | 空闲时低优先级下载 | **HTTP 磁盘缓存**（受 Cache-Control 影响；分区缓存跨站无效） | 低（MDN：低于低优先级 fetch()） | 用于当前导航资源=时机不对；跨站因缓存分区基本无效 |
| `<link rel=preconnect>` | 关键跨源**连接**（DNS+TCP+TLS） | 提前完成握手 | 连接池 | — | 泛滥使用适得其反（MDN 明确：留给最关键的少数域，其余用 dns-prefetch） |
| `<link rel=dns-prefetch>` | 只做 **DNS** | 解析域名 | DNS 缓存 | — | 几乎无害，但收益也小 |

记忆锚点：**preload 进内存缓存、prefetch 进磁盘缓存；preload 救首帧、prefetch 救下一页；fonts 必须带 `crossorigin`（即使同源）**——字体请求是匿名 CORS 模式，preload 不带 `crossorigin` 时请求凭据模式对不上，浏览器会发起第二次下载（MDN preload 页明确要求，即使资源同源）。

### 6.2 fetchpriority：优先级提示（Priority Hints）

**结论**：`fetchpriority` 是 HTML 属性（`high` / `low` / `auto`，缺省 `auto`），可作用于 `img`、`link`、`script`（及 SVG 对应元素；`iframe` 不支持——MDN fetchpriority 页，Baseline 2024 newly available，2024 年 10 月起跨浏览器可用）。它不是"开关"，而是**对浏览器默认优先级的加/减权建议**，效果因浏览器实现而异。

典型组合：LCP 主图 = `rel=preload` + `fetchpriority="high"`；首屏外图片/非关键脚本 = `fetchpriority="low"`。图片侧的完整实践（含与 loading=lazy 的配合）见 [媒体与嵌入](media-and-embeds.md)。注意：**过量使用会互相挤兑**，MDN 原文建议 *"Use sparingly"*。

### 6.3 import maps：让裸说明符跑在浏览器里

**结论**：`<script type="importmap">` 用 JSON 声明 module 说明符（bare specifier、路径前缀、`scopes`、`integrity`）到 URL 的映射（WHATWG HTML，锚点 `webappapis.html#import-map`）。规则与限制（MDN importmap 页，已核对）：

- 必须在**任何用到这些说明符的 module 加载之前**被处理；不支持时需 polyfill（es-module-shims）或构建期改写。
- 无 `src`——只能内联 JSON；不允许携带 `async`/`defer`/`crossorigin` 等属性。
- 现代浏览器允许多个 import map 并合并；旧版本只允许一个且必须在首个 module 前（MDN 兼容性注记）。Baseline 2023 起跨浏览器可用。
- 只影响 module 说明符解析，**不影响** `<script src>`、worker、worklet。

### 6.4 误用清单

| 误用 | 后果 |
| --- | --- |
| preload 字体不带 `crossorigin` | 凭据模式不匹配 → 字体被下载两次 |
| preload 当前页根本没用的资源 | 浪费带宽 + 控制台 "was preloaded but not used" 告警 |
| prefetch 首屏资源 | 低优先级反而把关键资源挤后 |
| preconnect 十几个第三方域 | 连接建立后不用即失效，TLS 握手风暴 |
| `as` 类型写错 | 请求头（Accept）与真实请求不一致 → 缓存复用失败/双下载 |
| 同一资源 preload+prefetch 双写 | 语义冲突，难排查（两种缓存各存一份） |

---

## 7. 现代优化：Speculation Rules 与渲染阻塞可控性

### 7.1 Speculation Rules API：把"下一页"也预执行

**结论**：Speculation Rules 用 JSON（`<script type="speculationrules">` 内联或 `Speculation-Rules` HTTP 头外链，MIME `application/speculationrules+json`）声明对**未来导航文档**的两种投机：**prefetch**（预取响应体，不含子资源）与 **prerender**（隐藏标签页里完整渲染，含子资源与 JS 执行，激活时近乎瞬时切换；规范锚点 `speculative-loading.html`，WHATWG HTML speculative loading）。

关键规则（MDN Speculation Rules API 页 + 2026 年资料，已核对）：

- **来源**：`source: "list"`（手写 URL 列表）与 `source: "document"`（用 `where` + `href_matches`/`selector_matches` 匹配页面链接；Chrome 121+ 支持，`Speculation-Rules` 头同版本）。
- **eagerness** 四档：`immediate` / `eager` / `moderate`（hover 200ms 或 pointerdown）/ `conservative`（pointerdown 即触发）；list 规则默认 `immediate`，document 规则默认 `conservative`。
- **范围限制**：prerender 默认仅同源（跨同站需目标以 `Supports-Loading-Mode` 头授权，跨站暂不支持）；跨站 prefetch 仅在用户对目标站无 cookie 时进行。投机请求带 `Sec-Purpose: prefetch`（或 `prefetch;prerender`）头，服务端应跳过副作用。
- **Chrome 额度**：immediate 最多 50 prefetch + 10 prerender；eager 与 moderate 桌面各 2 prefetch + 2 prerender（移动端 prefetch 6 / prerender 2，prefetch 6 自 Chrome 150 起）；conservative 各 2；各档均 FIFO 淘汰；省流/低电/用户关闭"预加载"时整体禁用。
- **兼容性（重点）**：**Chromium 系默认支持（Chrome/Edge 109 起，document 规则与 HTTP 头 121 起）**；Firefox 与 Safari 截至 2026-11 仍为预览实现/未默认启用（MDN 兼容表标注 preview；Firefox 对 prefetch 部分为正面标准立场）。因此必须特性检测降级：

```html
<script type="speculationrules">
  { "prefetch": [{ "source": "document",
      "where": { "href_matches": "/docs/*" },
      "eagerness": "moderate" }] }
</script>
<script>
  if (HTMLScriptElement.supports?.('speculationrules')) {
    // Chromium 系：走 speculation rules
  } else {
    // 降级：注入 <link rel="prefetch">
  }
</script>
```

- **CSP**：内联 speculation rules 需要 `script-src` 允许 `'inline-speculation-rules'`（或 nonce/hash）。
- **与 `link rel=prefetch` 的分工**：SR 不做子资源 prefetch（子资源仍用 link hint）；页面级 prefetch/prerender 优先 SR。老 `<link rel=prerender>` 已废弃（Chrome-only 且实际不再真渲染，MDN 明确建议弃用）。

### 7.2 blocking="render"：把渲染阻塞变成可控开关

**结论**：`blocking="render"`（WHATWG HTML 的 blocking 内容属性，阻塞对象锚点 `dom.html#block-rendering`）让元素显式参与渲染阻塞。它最有价值的用法是**给 async 脚本"补渲染确定性"**：`<script async blocking="render" src>` 下载不阻塞解析，但保证首帧渲染前执行完——兼得并行下载与"渲染前初始化"语义。

MDN《script element》页的三条边界（已核对）：

- *"Scripts are not render-blocking by default"*——普通同步脚本是 **parsing-blocking**，不是 render-blocking；
- *"Only `script` elements in the document's `head` can possibly block rendering"*——body 里的脚本即便写该属性也不阻塞首帧；
- 动态插入的脚本要阻塞渲染必须显式设置 `blocking = "render"`。

**兼容性**：Chrome/Edge 已稳定支持（Chrome 105 起）；**Safari 18.2（2024-12）起支持**（script/style）；Firefox 尚未支持（口径见 Safari 18.2 Release Notes 与 WebKit 博客，具体以 caniuse/MDN BCD 为准）。用它之前先自问：这个"渲染前必须完成"的逻辑是否真有必要——多数场景 `defer` + 空态骨架已足够。

---

## 8. 边界与排查：defer 的例外、CSP 与性能定位

### 8.1 defer 顺序的边界清单

| 场景 | 行为 |
| --- | --- |
| 多个 `<script defer>` | 严格按**文档顺序**执行，与完成时间无关 |
| defer 与 module 混排 | 同属一个"解析完才执行"列表，**按文档出现顺序**统一执行（§4.12.1.1 第 3 分支对 classic defer 与 module 同收） |
| 某 defer 脚本 404/解析失败 | 失败按"就绪但不可执行"处理，列表继续向后走，不卡死 DCL |
| defer 脚本执行前 | 仍要等 CSSOM（3.2）；慢 CSS 会整体推迟 defer 执行与 DCL |
| 动态 `async=false` 的脚本 | 有序但**不在** defer 列表——不保证 DCL 前完成（2.8） |
| `document.write` 塞进来的脚本 | 写入时同步打断解析再走一遍调度（1.6），defer 属性仍有效但已无意义 |

### 8.2 inline classic vs inline module（高频差异）

| 维度 | inline classic `<script>` | inline `<script type="module">` |
| --- | --- | --- |
| 执行时机 | 解析到即执行（同步） | **不立即执行**，进 defer 列表（§4.12.1.1 note 原文见 2.6） |
| defer/async 属性 | 无效果 | defer 属性无效、async 属性有效（使其乱序） |
| 作用域 | 全局 | 模块作用域 + `import` 能力 |
| strict mode | 需显式声明 | 强制 |

### 8.3 CSP 对 inline script 的影响

**结论**：默认 CSP（`script-src` 未开 `'unsafe-inline'`）会**拦掉所有 inline classic 脚本与内联事件处理器**（`onclick=…`），合法途径是 **nonce** 或 **hash**；inline module 同样受约束。与本文相关的两个交叉点：`document.write` 注入的 inline 脚本会被 CSP 直接拦截（等于给毒药上了双保险）；内联 speculation rules 需要 `'inline-speculation-rules'`（7.1）。CSP 的完整策略与安全设计超出本文范围，参见 MDN《CSP script-src》；本库后续安全专题会单独展开（待补充）。

### 8.4 怎么定位解析阻塞与脚本时序

**DevTools 侧（Chrome Performance 面板）**：

- 时间线上的 **DCL / L** 两条竖线即 DOMContentLoaded 与 load；解析被脚本暂停表现为 Main 里长任务 + HTML 解析节点断续。
- Network 面板按 priority 排序，检查"扫描器是否提前发起了 defer/async/图片"（请求开始时间远早于解析到达位置）与 CSS 的阻塞窗口。
- Bottom-Up 里看 `Evaluate Script`、`Recalculate Style`、`Parse HTML` 的占比；Coverage 面板量化"加载了但没执行"的脚本。

**度量口径（PerformanceNavigationTiming）**：

| 字段 | 含义 |
| --- | --- |
| `domInteractive` | readyState 变 interactive 的时刻（解析完成） |
| `domContentLoadedEventStart/End` | DCL 前后（defer 列表清空即 start） |
| `domComplete` / `loadEventStart/End` | 全资源就绪与 load |
| `responseStart` 等 | 区分"网络慢"还是"脚本阻塞" |

**排查清单**：DCL 晚 → 先查 head 慢 CSS（3.2 连锁）→ 再查 defer 列表里的大脚本 → 最后查同步脚本；load 晚 → 查大图/iframe/async 脚本；首帧晚 → render-blocking CSS/`blocking=render` 脚本。prerender 类导航要改看 `activationStart` 与 `prerenderingchange` 事件（7.1），普通 Timing 字段口径会失真。

---

## 9. 高频追问集

**Q1：defer 一定在 DOMContentLoaded 前执行完吗？**
期望答案：是。DCL 的触发条件就是"解析完成 + defer 列表（含全部 module）执行完"（§13.2.7 The end；MDN 原文同）。注意副作用：defer 执行前要等 CSSOM，慢 CSS 会把 defer 与 DCL 一起拖晚——顺序不变，时机可变。带 `async` 属性的 module 不在 defer 列表，是例外。

**Q2：async 脚本会影响 DCL 吗？**
期望答案：不直接影响（DCL 不等 async）。间接影响存在：async 执行前的 CSSOM 等待共享同一机制，且若 async 脚本早于解析结束就绪，它可能在 DCL 前执行（只是不阻塞 DCL 的触发）。async 一定推迟 `load`。

**Q3：为什么推荐 CSS 放 head、JS 放 body 尾？有了 defer 还需要放尾部吗？**
期望答案：CSS 放 head 是为了尽早开始下载并阻塞首帧防 FOUC（扫描器也先看到它）；JS 放 body 尾是前 defer 时代的经典手段——让解析先把内容走完。有了 `defer`/`module`，**不再需要把 JS 挪到 body 尾**：放 head 也能提前下载、解析完再执行，且对 preload scanner 更友好。同步脚本放尾部仍是降级手段，但正确答案是改 defer。

**Q4：module script 和 defer script 谁先执行？**
期望答案：没有"谁先"——两者同属 *list of scripts that will execute when the document has finished parsing*，按**文档出现顺序**执行（§4.12.1.1）。先写先跑。真正乱序的是带 `async` 属性的 module 与动态插入未设 `async=false` 的脚本。

**Q5：document.write 什么时候会清空页面？**
期望答案：插入点不存在时——defer/async 脚本中、解析完成后、事件回调里调用，都按规范隐式执行 `document.open()` 重建文档（*"clear the current page first, as if document.open() had been called"*）。解析进行中的同步脚本里则只是往流里插内容（阻塞解析）。XML 文档与自定义元素构造器中直接抛 `InvalidStateError`。

**Q6：preload 和 prefetch 的本质区别？**
期望答案：preload 服务**当前导航**——高优先级、进 per-document 内存缓存、当前页不用就告警；prefetch 服务**下一次导航**——空闲时低优先级、进 HTTP 磁盘缓存、受 Cache-Control 与缓存分区制约。`modulepreload` 是 preload 的 module 特化：多一步解析+编译入 module map。

**Q7：为什么动态插入的 script 默认 async？怎么改成有序？**
期望答案：script 元素创建时 force async flag 为 true，动态插入（非 parser-inserted）时它命中"尽快执行"集合。改有序要在**插入 DOM 前**设 `script.async=false`，清掉 force async 后进入"按序尽快执行"列表——有序但不在 defer 列表，不保证 DCL 前完成。

**Q8：inline module 和 inline classic 的执行差异？**
期望答案：inline classic 解析到即同步执行；inline module 即使零依赖也不立即执行（规范明确排队），进 defer 列表，DCL 前按文档序执行。另：module 有独立作用域、强制 strict mode、走 CORS 获取。

**Q9：preload scanner 为什么能提前下载 defer 脚本？盲区在哪？**
期望答案：下载提前靠的是独立的投机解析器（§13.2.8）：主解析器等待同步脚本时它继续扫描标记、提前 fetch；defer/async 只是让"执行"不阻塞解析。盲区：CSS 内资源（@font-face、背景图）、@import 链、JS 动态注入/import()——规范限定只扫"标记里声明的资源"。对策是 preload/modulepreload 显式声明。

**Q10：Speculation Rules 和 `link rel=prefetch` 有什么区别？prerender 有什么风险？**
期望答案：SR 是结构化规则（list/document 两类来源、eagerness 四档、HTTP 头分发），目标是完整导航文档；prefetch 只落磁盘缓存且常被 Cache-Control/缓存分区拦住，SR prefetch 有独立缓存与 `Sec-Purpose` 语义。prerender 会执行目标页 JS——副作用（打点、请求、状态变更）必须可重入或按 `document.prerendering` 延迟；跨站不支持、同源外需 `Supports-Loading-Mode` 授权。兼容性：Chromium 默认支持，Firefox/Safari 仍为预览（截至 2026-11）。

---

## 10. 参考资料

**规范（WHATWG HTML Living Standard，章节号已逐一核对）**：<https://html.spec.whatwg.org/multipage/>

- 解析：§13.2 Parsing HTML documents——§13.2.2 Parse errors、§13.2.3 The input byte stream（§13.2.3.2 Determining the character encoding、§13.2.3.5 Preprocessing the input stream）、§13.2.4 Parse state（insertion mode / stack of open elements / list of active formatting elements / element pointers）、§13.2.5 Tokenization（token 类型与 Data/RCDATA/RAWTEXT/Script data/PLAINTEXT 状态）、§13.2.6 Tree construction（`#foster-parent`、`#generate-implied-end-tags`、`#adoption-agency-algorithm`）、§13.2.7 The end、§13.2.8 Speculative HTML parsing、§13.2.10 An introduction to error handling and strange cases in the parser
- 脚本：§4.12.1 The script element、§4.12.1.1 Processing model（`#pending-parsing-blocking-script`、`#set-of-scripts-that-will-execute-as-soon-as-possible`、`#list-of-scripts-that-will-execute-in-order-as-soon-as-possible`、`#list-of-scripts-that-will-execute-when-the-document-has-finished-parsing`、`#script-force-async`、inline module note）
- 样式与文档：semantics.html `#has-a-style-sheet-that-is-blocking-scripts`、`potentially render-blocking` 与 `dom.html#block-rendering`、`dom.html#current-document-readiness`
- 动态标记注入：§8.4.3 `document.write()`（dynamic-markup-insertion.html，含 ignore-destructive-writes counter）
- import map：webappapis.html `#import-map`；Speculation Rules：speculative-loading.html `#speculative-loading`

**MDN（行为与兼容佐证）**：

- `<script>`（defer/async/module/nomodule/blocking=render 语义）：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script>
- DOMContentLoaded（触发条件、样式表间接阻塞）：<https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event>
- Document.readyState（三态与 readystatechange）：<https://developer.mozilla.org/en-US/docs/Web/API/Document/readyState>
- Preload scanner 与渲染/脚本阻塞：<https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work>
- 资源提示词：<https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Speculative_loading>、rel/preload、rel/modulepreload（Baseline 2023-09）
- importmap：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap>
- fetchpriority（Baseline 2024-10）：<https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/fetchpriority>
- Speculation Rules API（兼容性：Chromium 稳定、Firefox/Safari 预览）：<https://developer.mozilla.org/en-US/docs/Web/API/Speculation_Rules_API>
- document.write：<https://developer.mozilla.org/en-US/docs/Web/API/Document/write>

**兄弟专题**：[HTML 常见面试题总结](summary.md)、[文档结构、head 与语义化](document-structure-and-semantics.md)（head 里的 link/meta）、[媒体与嵌入](media-and-embeds.md)（fetchpriority 与图片加载）、[事件循环](../javascript/event-loop.md)（任务与微任务调度）、[模块系统：CommonJS 与 ESM](../javascript/modules-commonjs-and-esm.md)（module 图与动态 import）。

---

## 附：一页速记

**解析流水线**
1. 字节流 → 编码探测（BOM → HTTP 头 → meta charset 前 1024 字节 → 嗅探）→ 分词 → 树构建 → DOM；全部是确定性算法，坏输入的恢复结果跨浏览器一致。
2. token 六种：DOCTYPE / start tag / end tag / comment / character / EOF；script data state 里 `</script>` 一律终结脚本——JS 字符串要写 `<\/script>`。
3. 容错三板斧：generate implied end tags（补 `p`/`li` 等闭合）、foster parenting（表格里的裸文本寄养到表前）、adoption agency（`<b>1<p>2</b>3</p>` → `<b>1</b><p><b>2</b>3</p>`）。
4. document.write：解析中=往输入流插内容（阻塞解析、连环阻塞）；插入点不存在=隐式 document.open 清空页面。

**脚本调度**
5. 四去处（§4.12.1.1）：async/force-async → 尽快集合（乱序）；动态插入未设 async=false → 有序尽快列表；defer 或 module（parser-inserted）→ 解析完执行列表（DCL 前，文档序）；其余 → pending parsing-blocking script（阻塞解析+渲染）。
6. `defer async` 同写 → 按 async；module 默认 defer，inline module 也不立即执行；`nomodule` 喂降级；动态插入默认 async，插入前 `async=false` 换有序（但仍不在 DCL 前）。
7. 所有 classic 脚本执行前要等"blocking scripts 样式表"清零——慢 CSS 拖 defer、拖 DCL。

**阻塞与时序**
8. CSS：不阻解析、阻渲染（render-blocking）、阻其后脚本执行；DCL 不直接等 CSS，但被 defer 连带拖慢；FOUC 来自 JS 注入样式/@import 链/字体后知。
9. readyState：loading → interactive（解析完）→ defer/module 执行完 → DCL → complete → load；每步触发 readystatechange。
10. DCL 等 defer 列表；load 等一切 delaying 资源（async 脚本、图片、iframe）。

**优化**
11. preload scanner（§13.2.8）：主解析器被同步脚本卡住时扫描下游标记提前 fetch；盲区=CSS 内资源、@import、JS 注入/import()。
12. 提示词：preload 当前页/内存缓存/高优；prefetch 下一页/磁盘缓存/低优；preconnect 连接、dns-prefetch 只 DNS；modulepreload=下载+编译入 module map；字体 preload 必带 crossorigin。
13. fetchpriority（img/link/script，Baseline 2024）微调优先级；import maps 必须先于首个 module；Speculation Rules=下一页 prefetch/prerender（Chromium 默认支持，Firefox/Safari 预览），prerender 要管副作用。
14. `async blocking=render` = 下载不阻解析 + 首帧前执行完；只有 head 里的 script 可能 render-blocking。

**一句话**
> 解析器是确定性的、可暂停的、可被扫描器"抄近道"的状态机——把"什么会暂停解析、什么会推迟渲染、什么会推迟 DCL/load"三张清单背熟，脚本加载的所有选择题都是它们的组合。
