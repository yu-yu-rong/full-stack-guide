# 表单与用户输入：原生控件与约束校验

> 一句话概括：HTML 表单是「不写一行 JS 也能收数据」的完整协议——**action/method/enctype 定运输、约束校验定关卡、entry list 定清单、autocomplete 定填表体验**；本文把「点击提交按钮到请求发出」的每一步讲到规范算法级，并给出工程上「原生做多少、JS 接管多少」的判断。

预计阅读时间：大约 85 分钟

所属主题：[HTML 常见面试题总结](summary.md)

**版本基线**：本文以 **WHATWG HTML Living Standard（2025~2026 浏览器稳定实现）** 为基线，规范锚点用 WHATWG HTML §4.10 Forms（子节号按 2026-11 快照，如 §4.10.21 Constraints、§4.10.22 Form submission）或 MDN 页面标注；§4.10.21/§4.10.22 的提交与校验算法已对照规范原文逐条核对，`:user-invalid`、`pattern` 的 v flag、`requestSubmit` 等较新特性的浏览器兼容用 MDN/caniuse 单独注明。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1、3.1、4.1、5.1~5.2、6.2、8.2 | form 三件套、常用 input 类型、label 关联、required/maxlength、常用 autocomplete、disabled vs readonly |
| 中级（1~3 年） | 全部，重点 1.2~1.5、2.2~2.5、4.3、5.3~5.5、7 | 提交全流程、GET 编码限制、form=id、Constraint Validation API、:user-invalid |
| 高级（3 年+） | 1.2~1.4、2.2~2.4、3.3、5.4~5.6、8.3~8.4 | 校验/事件顺序、preventDefault 边界、number 坑、自定义错误 UI 标准姿势、无 JS 可用性 |
| 选型/资深 | 2.5、5.6、6、8.3 | 校验分层策略、autofill 体验设计、受控组件与原生提交的关系、渐进增强 |

目录：

1. form 元素与提交流程
2. 编码类型：三种 enctype 与 GET 的特殊限制
3. input 类型全家
4. 结构与关联：label、fieldset、form=id
5. 原生约束校验
6. 自动填充：autocomplete
7. 其他控件：select、textarea、datalist、output、progress、meter
8. 边界与实践：提交清单规则、无 JS 可用性、渐进增强
9. 高频追问集
10. 参考资料

---

## 1. form 元素与提交流程

### 1.1 action/method/enctype 三件套与按钮级覆盖

**结论**：`<form>` 用五个属性决定「往哪发、怎么发、编码是什么」：`action`（提交目标 URL）、`method`（GET/POST/dialog）、`enctype`（POST 请求体编码）、`target`（结果展示位置）、`novalidate`（跳过校验）。这五个属性每一个都有**按钮级覆盖版本**（`formaction`/`formmethod`/`formenctype`/`formtarget`/`formnovalidate`），写在 submit 按钮上优先于表单默认值（WHATWG HTML §4.10.19.6 Form submission attributes）。

| form 元素属性 | 按钮级覆盖属性 | 缺省值 | 说明 |
| --- | --- | --- | --- |
| `action` | `formaction` | 当前页 URL（空串时按规范回退到文档 URL） | 提交目标；只支持 GET/POST 等可导航 scheme |
| `method` | `formmethod` | `GET` | 可选 `GET` / `POST` / `dialog` |
| `enctype` | `formenctype` | `application/x-www-form-urlencoded` | 仅对 POST 实体有意义，见第 2 章 |
| `target` | `formtarget` | `_self` | `_blank`/`_parent`/`_top` 或 iframe name |
| `novalidate` | `formnovalidate` | 不跳过 | 任一为真即跳过本次提交的校验 |

**机制**：规范把「no-validate 状态」定义为——按钮上有 `formnovalidate` **或**其所属表单有 `novalidate` 即为真。官方给的场景就是「草稿保存」按钮：表单带校验约束，但「保存草稿」希望放行未填完的数据（§4.10.19.6 原文示例）。

```html
<form action="/order" method="post">
  <input name="title" required>
  <button formaction="/order" formmethod="post">正式提交（走校验）</button>
  <button formaction="/draft" formmethod="post" formnovalidate>存草稿（跳过校验）</button>
</form>
```

**method=dialog**：method 还有第三个值 `dialog`——提交时**不导航**，而是关闭最近祖先 `<dialog>`，并把 returnValue 设为提交按钮的 value（image 按钮则是 `x,y` 坐标）；找不到祖先 dialog 则什么都不做（§4.10.22.3）。`<dialog>` 的默认关闭按钮（`method="dialog"`）依赖它。

**边界与代价**：按钮级覆盖只对**触发提交的那个按钮**（submitter）生效；`formmethod="get"` 之外的 method 值不合法；`formaction` 与 `action` 一样要受 scheme 分发表约束（见 2.5）。混用多个覆盖属性时按 submitter 逐项取值，阅读代码时要意识到「一个表单可以有 N 种提交行为」。

### 1.2 从点击 submit 到请求发出：完整流程

**结论**：一次提交按固定顺序经历 **防重入守卫 → 标记 user validity → 约束校验（可被 novalidate 跳过）→ fire `submit` 事件（可 preventDefault）→ 构造 entry list（触发 `formdata` 事件）→ 选编码 → 解析 action/编码/目标 → 排队导航**。两个高频误区在这里纠正：**约束校验发生在 `submit` 事件之前**（校验不过根本没有 submit 事件）；`preventDefault()` 阻止的是事件之后的一切（编码与导航），而校验已经发生完了（WHATWG HTML §4.10.22.3 Form submission algorithm，2026-11 快照已核对）。

```mermaid
flowchart TD
    A["用户点击 submit 按钮<br/>或 Enter 隐式提交 / requestSubmit()"] --> B{"防重入守卫<br/>constructing entry list / firing submission events?"}
    B -- 是 --> X0["直接 return"]
    B -- 否 --> C["把表单内全部 submittable 字段的<br/>user validity 置 true（供 :user-invalid 匹配）"]
    C --> D{"no-validate 状态为真?<br/>form[novalidate] 或 submitter[formnovalidate]"}
    D -- "否（要校验）" --> E["交互式校验约束<br/>每个无效控件触发 cancelable 的 invalid 事件<br/>并报告第一个错误（气泡 + 聚焦）"]
    E --> F{"仍有未被打点处理的无效控件?"}
    F -- 是 --> X1["不发 submit 事件，流程终止"]
    F -- 否 --> G["fire submit 事件<br/>SubmitEvent: bubbles + cancelable + submitter"]
    D -- "是（跳过校验）" --> G
    G --> H{"submit 事件被 preventDefault()?"}
    H -- 是 --> X2["流程终止：不构造 entry list、不编码、不导航"]
    H -- 否 --> I["构造 entry list（跳过 disabled / 无 name / 未选中项…）<br/>结束时 fire formdata 事件"]
    I --> J{"method=dialog?"}
    J -- 是 --> K["关闭最近祖先 dialog<br/>returnValue = 按钮值或 x,y 坐标"]
    J -- 否 --> L["解析 action → 按 scheme/method 分发<br/>GET: Mutate action URL（永远 urlencoded）<br/>POST: Submit as entity body"]
    L --> M["排队导航任务（异步）→ 请求发出"]
```

**机制**（对照 §4.10.22.3 的步骤，关键点逐条）：

1. **防重入**：表单有 `constructing entry list` / `firing submission events` 两个布尔，处理中再触发提交直接 return——这挡住了「事件处理器里又调 submit」造成的递归提交。
2. **先标 user validity**：只要用户发起提交尝试，规范就把该表单**全部** submittable 字段的 `user validity` 置 true——这就是 `:user-invalid`（见 5.5）在「尝试提交后所有空 required 字段一起变红」的规范根源，而不是 JS 框架自己做的。
3. **校验先于事件**：no-validate 状态为假时「交互式校验约束」（interactively validate the constraints）：对每个无效控件逐个触发 cancelable 的 `invalid` 事件，然后浏览器向用户报告至少一个错误（可能聚焦、可能滚动）。只要有无效控件，流程在此终止——**`submit` 事件不会发出**。JS 拦下（preventDefault）全部 `invalid` 事件的控件不进「未处理清单」，浏览器就不再弹原生错误（这是规范留的自定义错误 UI 钩子，见 5.4）。
4. **submit 事件**：校验通过才 fire `submit`（`SubmitEvent`，bubbles + cancelable，`event.submitter` 指向触发的按钮）。在这里 `preventDefault()` 后流程立即结束：**entry list 不构造（`formdata` 不触发）、不编码、不导航**。
5. **构造 entry list**：树序遍历所有 submittable 元素，按 8.2 的清单规则生成 `name=value` 条目，结束时在 form 上触发 `formdata` 事件（可以在这里改写 `event.formData`）。
6. **编码与发送**：method 为 `dialog` 走关弹窗分支；否则解析 action、确定 enctype/target，按 scheme × method 分发表走 `Mutate action URL`（GET）或 `Submit as entity body`（POST）。导航是一个**排队到任务队列的异步任务**——这就是为什么 submit 事件处理器同步执行完之前浏览器不会真正离开页面。

**preventDefault 阻止的到底是什么**：一句话——**阻止「事件之后」的全部默认行为**。它不能（也没有必要）阻止已经发生的校验与 invalid 汇报；它阻止的是构造 entry list、编码与导航。反过来，想让 JS「全权接管校验与提交」，标准姿势不是在 submit 里 preventDefault 了事，而是加 `novalidate` 让校验这一步根本不发生（见 5.4）。

**边界与代价**：`submit` 事件只发给 form 元素本身（事件目标不是按钮），想知道哪个按钮触发要看 `event.submitter`；`form.submit()` 不发 submit 事件（见 1.3）；校验失败的提交通常**连 submit 都不触发**，想在「用户点了提交但表单无效」时统一埋点，监听的是各控件的 `invalid` 事件（捕获方式绑定到 form 上）而不是 submit。

### 1.3 form.submit() vs form.requestSubmit()

**结论**：`submit()` 是「裸提交」——**跳过约束校验、不发 submit 事件**；`requestSubmit()` 等价于「用户点了某个提交按钮」——**先校验、再发 submit 事件、按钮级覆盖与按钮自身数据都生效**。要模拟真人提交永远用 `requestSubmit()`（WHATWG HTML §4.10.22；MDN HTMLFormElement/requestSubmit）。

| 维度 | `form.submit()` | `form.requestSubmit(submitter?)` |
| --- | --- | --- |
| 约束校验 | **跳过**（无效表单也会发出） | **执行**，失败则终止 |
| submit 事件 | **不触发**（onsubmit 不执行） | **触发**（可 preventDefault） |
| submitter | 无（按钮数据不进 entry list） | 可传 submit 按钮；缺省视作 form 自身 |
| form* 按钮覆盖 | 不生效 | 生效 |
| 参数校验 | 无 | submitter 非提交按钮抛 `TypeError`；不属于该表单抛 `NotFoundError` |
| 兼容 | 全部 | Baseline「Widely available」（2022-09 起全绿） |

```js
// 校验不通过时 requestSubmit 直接终止（无导航、无 submit 事件）
const f = document.querySelector('form');
f.reportValidity();      // 先把错误 UI 汇报出来，返回 boolean
f.requestSubmit();       // 仍无效则什么都不发生
```

**边界与代价**：MDN 记录了一个经典坑——表单里若有 `name="submit"` 的控件，会掩蔽 `form.submit` 方法，`form.submit()` 变成「submit is not a function」；`name` 起名避开 `submit`/`action`/`method` 等 HTMLFormElement 的方法名。`requestSubmit()` 无参调用时 submitter 视作 form 本身，此时**任何按钮都不会**进 entry list（按钮数据只有作为 submitter 时才提交，见 8.2）。

### 1.4 隐式提交：按 Enter 会发生什么

**结论**：文本框里按 Enter 的「隐式提交」优先触发**默认按钮**（default button，树序第一个属于该表单的 submit 按钮）的 click——注意是真实 click 流程，所以按钮上的 click 处理器、form* 覆盖都会生效；**表单没有提交按钮时，只有当「阻断隐式提交的字段」不超过 1 个才会直接提交**，否则按 Enter 无效果（WHATWG HTML §4.10.22.2 Implicit submission）。

「阻断隐式提交的字段」指 input 的这些类型：text、search、tel、url、email、password、date、month、week、time、datetime-local、number。

```html
<!-- ① 单字段：没有提交按钮也能按 Enter 提交 -->
<form action="/search" method="get"><input name="q" type="search"></form>

<!-- ② 多字段且没有提交按钮：Enter 无效果，必须补真按钮或 JS -->
<form action="/search" method="get">
  <input name="q" type="search"><input name="cat" type="search">
</form>
```

**实践**：多字段表单务必放一个真 submit 按钮（哪怕视觉上只是图标）；一是 Enter 可用，二是无 JS 时的兜底提交点，三是读屏用户能感知「这个表单怎么提交」。禁用的默认按钮会让隐式提交失效（禁用元素没有激活行为）。

### 1.5 button 的 type 默认值陷阱

**结论**：`<button>` 不写 `type` 时处于规范定义的 **Auto 状态**——在没有 `command`/`commandfor`（Invoker Buttons，较新特性）、父节点不是 `select` 的情况下**按 Submit Button 对待**。所以表单里的裸 `<button>点我</button>` 就是提交按钮，点击即触发整条提交流程；想放普通按钮必须显式写 `type="button"`（WHATWG HTML §4.10.6 The button element，2026-11 快照已核对）。

```html
<form action="/x" method="post">
  <input name="a" value="1">
  <button>提交</button>                <!-- 等价 type=submit：点击就提交！ -->
  <button type="reset">清空</button>   <!-- 重置 -->
  <button type="button">只是个按钮</button> <!-- 无默认行为，JS 用 -->
</form>
```

**机制**：规范的判定规则——按钮是 submit button，当且仅当：type 处于 Auto 状态且没有 `command`/`commandfor` 且父节点不是 `select` 元素，或 type 显式为 Submit Button 状态。非提交按钮（reset/button）**被排除在约束校验之外**（barred from constraint validation）。Auto 状态是近年规范引入的表述（配合 `command`/`commandfor` 与可定制 select）；旧资料写的「missing value default 是 submit」在行为层面结论一致。

**追问：为什么表单里的第三个 `<button>` 莫名提交了？** 期望答案：button 默认 type 行为是 submit（Auto 状态），写在 form 里点击就触发提交；只想绑 JS 就写 `type="button"`，或者把按钮挪出表单并用 `form=id` 关联。

---

## 2. 编码类型：三种 enctype 与 GET 的特殊限制

### 2.1 三种 enctype 对比

**结论**：`enctype` 只有三个合法值：`application/x-www-form-urlencoded`（缺省）、`multipart/form-data`、`text/plain`。**带文件上传必须用 multipart**——这不是习惯，是规范决定的：urlencoded 序列化时文件条目只剩文件名（WHATWG HTML §4.10.22.6；text/plain 的编码算法见 §4.10.22.9）。

| 维度 | application/x-www-form-urlencoded | multipart/form-data | text/plain |
| --- | --- | --- | --- |
| 缺省 | ✅（missing/invalid value default） | — | — |
| 请求体 | `k=v&k2=v2`，键值百分号编码 | 多 part 边界块（RFC 7578） | `k=v` 每对一行 CRLF |
| 文件内容 | **不传**（只传文件名字符串） | ✅ 完整传（含 Content-Type/filename） | 不传（只剩文件名） |
| 二进制/长文本 | 全部转义膨胀 | 原样传输 | 无转义 |
| 服务端解析成本 | 最低 | 中（解析 boundary） | 最低但不可靠 |
| 规范定位 | 常规表单 | 文件上传、大数据 | 调试用 |

**机制**：§4.10.22.6「Converting an entry list to a list of name-value pairs」明确规定：urlencoded 与 text/plain 拿到的 name-value 对里，**文件条目的 value 替换成 `entry.value.name`（文件名字符串）**——文件内容从编码层就被丢掉了。multipart 才把每个 entry 变成一个 part（字段顺序保持 entry list 顺序；**非文件字段不得带 Content-Type 头**；boundary 由浏览器生成）。text/plain 的规范说明直接把它定位成调试用途，字段之间没有任何转义，实际项目不可用。

### 2.2 GET 提交：编码被强制改写

**结论**：method=GET 时 enctype **被无视**——无论写成什么，规范都走 `Mutate action URL`：把 entry list 转成 name-value 对、用 application/x-www-form-urlencoded 序列化、写进 action URL 的 query 组件再导航（§4.10.22.3 分发表）。推论三条：**GET 提交没有请求体、传不了文件、URL 长度就是数据上限**。

**边界与代价**：

- **长度**：现代浏览器能发出相当长的 URL，但服务端与中间层普遍在 8KB 量级截断请求行（如 Nginx 默认请求行上限 8KB；老 IE 有 2083 字符的硬限制）——多选、长文本走 GET 是事故来源（经验值，未逐项核验各产品默认值）。
- **语义**：HTTP 语义里 GET 是安全且幂等的方法，表单用 GET 就是在声明「这次提交没有副作用」——搜索、过滤、跳转适合 GET（URL 可收藏、可分享、可被预取）；登录、下单、删除必须 POST。把写操作挂在 GET 上还会撞上预取/爬虫误触发。
- **缓存与隐私**：GET 数据全在 URL 里，会进浏览器历史、服务器访问日志、Referer 头——密码、token 千万别用 GET 传（安全展开见 [HTML 与安全](html-and-security.md)）。

### 2.3 hidden input 在提交里的角色

**结论**：`type=hidden` 是「不渲染但照常提交」的透明通道：必须带非空 `name` 才会进 entry list；**不参与约束校验**（规范明确 hidden 状态 barred）；没有键盘、没有 UI，值只能由页面写死或 JS 设置。

两个规范特例都和 hidden 有关：

```html
<form action="/x" method="post" accept-charset="utf-8">
  <!-- 特例一：_charset_ 提交时被替换为本次提交实际使用的编码名（§4.10.22.4） -->
  <input type="hidden" name="_charset_">
  <!-- 特例二：dirname 追加一条文本方向的条目，用于 RTL 内容保存 -->
  <textarea name="comment" dirname="comment.dir"></textarea>
  <input type="hidden" name="csrf" value="..."><!-- 常规用法：回传服务端下发的状态 -->
  <button>发</button>
</form>
```

**边界与代价**：hidden 只是「不可见」不是「不可见即安全」——查看源代码/DevTools 一切可见、可改，服务端必须重新鉴权每个 hidden 字段的合法性（与 CSRF/token 的话题交叉，见 [HTML 与安全](html-and-security.md)）。编码由 `accept-charset` 或文档编码决定，现代实现基本都落到 UTF-8（§4.10.22.5：取 accept-charset 第一个可用编码，未写则用文档编码，最终经「输出编码」规则归一）。

---

## 3. input 类型全家

### 3.1 类型总表

**结论**：input 有 22 个 type 状态（WHATWG HTML §4.10.5.1；Text 与 Search 共居 §4.10.5.1.2 一节）。type 同时决定三件事：**数据形态与校验规则、控件外观、移动端虚拟键盘**——「选对 type」是用原生能力换 JS 的第一步。

| type | 数据形态 | 内建校验 | 移动端键盘 | 备注 |
| --- | --- | --- | --- | --- |
| `text` | 单行文本 | maxlength/minlength/pattern | 普通文本 | 缺省 type |
| `search` | 单行文本 | 同 text | 文本 + 搜索键 | 可配 datalist |
| `tel` | 电话字符串 | **无格式校验**（全球格式太杂，只有 pattern 能管） | 拨号数字盘 | |
| `url` | 绝对 URL | typeMismatch | URL 键盘 | 必须带 scheme |
| `email` | 邮箱 | typeMismatch；`multiple` 时逗号分隔列表逐个校验 | email 键盘 | |
| `password` | 掩码文本 | 同 text | 掩码 | 配 autocomplete（6 章） |
| `number` | 浮点数 | badInput/rangeUnderflow/rangeOverflow/stepMismatch | 数字盘 | 著名坑见 3.3 |
| `range` | 数值滑块 | min/max/step | 滑块 | 常配 output 显示值 |
| `color` | `#rrggbb` 小写十六进制 | 格式固定 | 取色器 | |
| `date` / `time` / `month` / `week` / `datetime-local` | 日期时间 | min/max/step（步进单位各不同） | 平台日期选择器 | `datetime` 已废弃移除 |
| `file` | 文件列表 | required 可判「未选文件」 | 文件选择器 | accept/multiple/capture |
| `checkbox` | 有 value 的布尔 | required → 必须勾选 | 开关 | **未勾选不提交** |
| `radio` | 组内单选 | 组级 required（同组至少一个选中） | 选择 | 同名分组见 3.4 |
| `hidden` | 字符串 | barred（不校验） | 无 | 照常提交（2.3） |
| `submit` / `image` / `reset` / `button` | 按钮型状态 | 无数据、不参与校验 | — | 提交行为见 1.5、8.2 |

### 3.2 文本类：text/password/search/tel/url/email

**结论**：maxlength/minlength/pattern 只对 text/search/url/tel/email/password 这六个「文本输入」状态生效（number/date 系/file 都不吃 maxlength）；tel 与 email/url 的差别是 **tel 故意没有格式校验**——电话格式全球不统一，规范只留给 pattern（MDN Input pattern）。

```html
<!-- email：typeMismatch 校验 + multiple 逗号列表 -->
<input type="email" name="to" multiple placeholder="a@b.com, c@d.com">
<!-- url：必须是绝对 URL，缺 scheme 就 typeMismatch -->
<input type="url" name="home">
<!-- pattern：整串匹配（隐含 ^(?:pattern)$），v flag 语义（见 5.2） -->
<input type="tel" name="phone" pattern="[0-9]{11}" title="11 位手机号">
```

**边界与代价**：email/url 的语法校验是内建的，pattern 只能「加严」不能「放宽」；`multiple` 的 email 校验按逗号拆分逐个判。`maxlength` 是**软限制**——浏览器通常拦住打字超限，但脚本赋值、粘贴补齐等路径仍可能超限，校验层面 tooLong 只对「用户编辑后」的值判定（见 5.2）。

### 3.3 number 的著名问题与替代方案

**结论**：`type=number` 只适合「真正的数值」（价格、数量、评分），不适合「数字串」（手机号、身份证、订单号、卡号）。它有四个结构性问题，每个都源于规范或实现设计，不是 bug。

| 问题 | 机制 | 后果 |
| --- | --- | --- |
| 滚轮误改 | Chromium/Gecko 实现中，滚轮掠过聚焦的 number 输入框会直接步进值（浏览器行为，未逐版本核验当前状态） | 用户只想滚动页面却改了数据 |
| 精度与长度 | 值按 IEEE 754 双精度浮点校验与取值（`valueAsNumber`）；maxlength 不适用 | 超 2^53−1 的长数字（订单号）丢精度；长度无法直接限制 |
| 本地化 | 规范把 number 的显示与输入格式交给 UA 本地化（§4.10.5.2 Implementation notes regarding localization of form controls） | 小数点/千分位/负号跨平台表现不一，自动化测试难写 |
| step 缺省为 1 | `step` 缺省 1，小数输入触发 stepMismatch | 忘写 `step="0.01"` 的小数金额直接判无效 |

**替代方案**（数字串场景）：

```html
<!-- 手机号/验证码/订单号：text + inputmode + pattern，语义仍是字符串 -->
<input type="text" name="phone" inputmode="numeric" pattern="[0-9]{11}" maxlength="11">
<!-- 金额：text + inputmode="decimal"，小数逻辑交给校验/服务端 -->
<input type="text" name="amount" inputmode="decimal" pattern="\d+(\.\d{1,2})?">
```

**实践/追问**：什么时候仍用 number？需要 min/max/step 语义、需要 `valueAsNumber`、或控件本身就该是数值（年龄、数量）时。**追问：为什么大整数 ID 用 number 会丢精度？** 期望答案：number 的值域是二进制双精度浮点，整数精确范围只到 2^53−1，长 ID 会被舍入；应按字符串传输与校验（与 JS Number 精度问题同源）。

### 3.4 checkbox 与 radio：value 与分组的提交规则

**结论**：checkbox/radio 是「有 value 的开关」——勾选/选中时提交 `name=value`，**未勾选/未选中时一个字节都不提交**（没有 name=off 这种事）；value 不写缺省为字符串 `"on"`（WHATWG HTML §4.10.22.4 Constructing the entry list）。radio 的分组规则：**同一棵树里、form owner 相同、name 非空且相等、都是 Radio 状态**的一组 input；组内 checkedness 决定谁被提交（§4.10.5.1.16 Radio Button state）。

```html
<label><input type="checkbox" name="notify" value="email"> 邮件通知</label>
<!-- 勾选 → notify=email；不勾选 → 请求里根本没有 notify 这个键 -->

<fieldset>
  <legend>配送方式</legend>
  <label><input type="radio" name="ship" value="fast" checked> 快</label>
  <label><input type="radio" name="ship" value="slow"> 慢</label>
</fieldset>
<!-- 只会提交 ship=fast；两组 radio 若 name 相同会互相抢组！ -->
```

**实践**：服务端要把「键缺失」语义化为「未勾选」（这是 checkbox 的设计本意，不是坑）；要提交「关闭」状态就补一个 hidden 或用 `value` 显式声明。checkbox 的 required 表示「必须勾选」（如同意条款），radio 的 required 表示「组内至少选一个」。同一页多组 radio 靠 name 分组——复制粘贴时 name 相同会让两组变成一组，只能单选。

### 3.5 date 系与 range/color/file

**结论**：date/time/month/week/datetime-local 五个状态把「格式合法性」完全交给控件——用户根本输不出非法字符串，校验属性只剩 min/max/step，但 **step 的单位随类型变**：date 是天（1）、time 是秒（60）、month 是月、week 是周、datetime-local 是秒。`datetime`（带时区）已废弃并从规范移除，需要时区语义用 datetime-local + 独立时区字段。

| 属性 | date | time | month | week | datetime-local | number/range |
| --- | --- | --- | --- | --- | --- | --- |
| min/max 形态 | `2026-01-01` | `09:30` | `2026-01` | `2026-W01` | `2026-01-01T09:30` | 数值 |
| step 缺省 | 1（天） | 60（秒） | 1（月） | 1（周） | 60（秒） | 1 |
| step 单位 | 天 | 秒 | 月 | 周 | 秒 | 1 |

**file**：`accept` 过滤候选（MIME 如 `image/*`、扩展名如 `.pdf`），`multiple` 多选，`capture` 提示移动端直接调相机（`user`/`environment`）。value 是假的（安全考虑只显示 `C:\fakepath\文件名`），真数据在 `element.files`（FileList）；**file 可以用 required**（未选文件报 valueMissing）。空选文件时 entry list 仍会放一个「空文件名 + application/octet-stream」的条目（§4.10.22.4），所以 POST 表单里没选文件的 file 字段也会出现一个空 part——服务端按「文件名非空」判断有没有传。

**range/color**：range 的值不回显，配合 `<output>` 展示（见 7.4）；color 的 value 固定 `#rrggbb` 小写。两者都有 `list` + datalist 的候选支持，但 UI 支持参差。

### 3.6 inputmode 与 enterkeyhint：只改键盘，不改语义

**结论**：`inputmode` 在**不改 type 语义与校验**的前提下切换虚拟键盘布局（token：none/text/tel/url/email/numeric/decimal/search）；`enterkeyhint` 定制回车键文案（token：enter/done/go/next/previous/search/send）。两者是为「type 不够用、键盘要跟上」的移动端体验补丁（WHATWG HTML §4.10.19.7 相邻章节；MDN Global attributes/inputmode）。

```html
<!-- 语义是字符串（11 位号码串），但键盘要数字盘 -->
<input type="text" name="phone" inputmode="numeric" enterkeyhint="done">
<!-- 搜索框：回车键显示「搜索」 -->
<input type="search" inputmode="search" enterkeyhint="search">
```

**边界与代价**：inputmode 与 type 语义脱钩是把双刃剑——键盘变成数字盘**不代表**用户物理键盘输不出字母，服务端校验永远要按字符串语义做（这与「校验在服务端」一节呼应）。桌面浏览器对两者的反应是「无键盘可切」，属于渐进增强属性。兼容性主流桌面与移动端已多年支持（具体版本以 caniuse 为准，未逐版本核验）。

---

## 4. 结构与关联：label、fieldset、form=id

### 4.1 label：两种关联与点击行为

**结论**：label 与控件的关联只有两种写法：**显式**（`label for` 指向控件 `id`）与**隐式**（控件作为 label 的后代）。关联后：点击 label 会触发关联控件的 click（checkbox 切换、radio 选中、文本框聚焦），读屏软件把 label 文本当控件的可访问名称播报。可被 label 关联的元素（labelable elements）是：button、input（hidden 除外）、meter、output、progress、select、textarea（WHATWG HTML §4.10.2 Categories）。

```html
<!-- 显式：结构与样式最自由，推荐 -->
<label for="email">邮箱</label><input id="email" name="email" type="email">

<!-- 隐式：少写一个 id，但嵌套结构受限 -->
<label>邮箱 <input name="email" type="email"></label>

<!-- 常见错法：label 只包了文本，没关联控件 —— 点击无效、读屏失联 -->
<label>邮箱</label><input name="email" type="email">
```

**机制**：label 的激活行为会把 click 转发给所关联控件；因此 label 里再塞链接/按钮这类交互元素是违规的（规范禁止 label 内出现「除关联控件以外的 labelable 后代与交互内容」），点击会一次触发两个行为。一个 label 只能关联一个控件；一个控件可以被多个 label 指向（罕见但合法）。读屏播报与错误提示朗读的完整规则见 [可访问性与 ARIA](accessibility-and-aria.md)。

**实践**：label 文本要放控件**前面**（尤其 checkbox/radio，间距也要留出点击热区）；用占位符（placeholder）代替 label 是可访问性反模式——输入后提示消失、对比度常不达标。

### 4.2 fieldset/legend：分组与一键禁用

**结论**：fieldset 给一组控件提供「分组 + 标题（legend）+ 整组禁用」三合一能力：**`fieldset[disabled]` 会禁用全部后代控件，唯一例外是它的第一个 legend 子元素的后代**（WHATWG HTML §4.10.19.5 Enabling and disabling form controls，规范原文定义）。

```html
<fieldset disabled>
  <legend><label><input type="checkbox" name="agree"> 解锁填写权限</label></legend>
  <!-- legend 内的控件不受 fieldset disabled 影响：经典「同意后解锁」用法 -->
  <label>姓名 <input name="name" required></label>
  <label>电话 <input name="tel" type="tel"></label>
</fieldset>
```

**机制**：「某控件是否 disabled」按规范是一条判定式——自身有 `disabled` 属性（**无论属性值是什么**，`disabled="false"` 仍然禁用），或是「处于 disabled 状态的 fieldset 的后代、且不在其第一个 legend 子元素之内」。被禁用的控件不进 entry list、不参与校验、拦截排队的 click 事件——这是比逐个 disabled 干净得多的批量开关。

**边界与代价**：fieldset 上的 disabled 级联让 CSS 无法把它与「真禁用」区分（`:disabled` 会命中整组），表单恢复逻辑要记得移除 fieldset 属性本身；legend 的分组语义只对第一个 legend 生效，后面再写 legend 只是普通块。

### 4.3 form=id：让控件脱离嵌套关联

**结论**：button、fieldset、input、object、output、select、textarea 支持 `form` 属性——写上表单的 id，控件就**逻辑上归属该表单**而不必是它的 DOM 后代（WHATWG HTML §4.10.18.3 Association of controls and forms）。提交、校验、entry list 都按逻辑归属算。

```html
<form id="order" action="/order" method="post"></form>

<!-- 工具栏上的按钮与表单隔着十几层 DOM，照样提交 -->
<input name="qty" form="order" type="number" min="1">
<button type="submit" form="order">下单</button>
```

**机制**：控件的 form owner 既可由 DOM 祖先关系解析（解析器自动关联），也可由 `form` 属性显式指定；两者冲突时 DOM 重排会重算归属。这条规则是 **form-associated custom elements**（自定义元素接入表单体系）的地基——自定义元素同样靠 form owner 参与提交与校验，并用 `ElementInternals`（接口 Chrome 77+/Firefox 93+/Safari 16.4+；其中 `setFormValue`/`setValidity` 为 Firefox 98+）上报值与校验状态，机制展开见 [Web Components 与现代 HTML](web-components-and-modern-html.md)。

**实践**：iframe 带来的跨文档控件**不能**用 form 属性跨文档关联（form 属性只在同一棵树内解析）；控件加了 `form` 指向不存在的 id 就等于没有表单归属，提交时不参与。label 的 for 关联是另一套（按 id 找控件，与表单归属无关），两者不要混淆。

---

## 5. 原生约束校验

### 5.1 触发时机与两级校验

**结论**：约束校验分两级：**静态校验**（statically validate）只算结果、逐个触发 `invalid` 事件，不动 UI；**交互式校验**（interactively validate）在其上追加「把至少一个错误报告给用户」。触发点有三个：用户点提交按钮（提交算法内，见 1.2）、`form.requestSubmit()`、以及 `form.reportValidity()`。`form.checkValidity()` 与 `element.checkValidity()` 只做静态校验，**不弹任何 UI**（WHATWG HTML §4.10.21.2/§4.10.21.3）。

| API | 级别 | 返回 | UI | invalid 事件 |
| --- | --- | --- | --- | --- |
| `element.checkValidity()` | 静态（单控件） | boolean | 无 | 元素无效时在该元素上触发 |
| `form.checkValidity()` | 静态（全表单） | boolean | 无 | 各无效控件上触发 |
| `element.reportValidity()` | 交互式（单控件） | boolean | **有**（气泡/聚焦） | 无效时触发，未被取消则报告 |
| `form.reportValidity()` | 交互式（全表单） | boolean | **有** | 同上 |
| 提交按钮点击 / requestSubmit | 交互式（提交管线内） | — | 有 | 同上 |

**机制**：静态校验按树序收集无效控件，对每个触发 cancelable 的 `invalid` 事件；被 JS 取消（preventDefault）的控件从「未处理清单」剔除。交互式校验把未处理清单里**至少一个**错误报告出来（可能聚焦、可能滚动、可能合并同组 radio 的报错）。两个推论：**invalid 事件可被 JS 全部拦截从而压掉原生错误 UI**（规范留的自定义钩子）；`invalid` 是逐控件触发、`submit` 是表单级触发，且顺序固定为「校验（invalid）→ submit」（1.2）。

### 5.2 校验属性全表

**结论**：校验属性共七类 + type 内建规则。两个易错点先说：**minlength 不蕴含 required**（空值永远不算 tooShort，非空才比长度）；**maxlength 是软限制**——只对「用户编辑过」（dirty value flag）的值判 tooLong，脚本赋值可以超限（WHATWG HTML §4.10.19.3/§4.10.19.4）。

| 属性 | 适用状态 | 触发的 validity 标志 | 说明 |
| --- | --- | --- | --- |
| `required` | 文本类/checkbox/radio 组/select/file | valueMissing | radio 按组判定；select 见 7.1 占位规则 |
| `pattern` | text/search/url/tel/email/password | patternMismatch | **整串匹配**（隐含 `^(?:pattern)$`）；自 2023 年中起按 JS 正则 **v flag** 编译，字符类里 `]`、`\` 以及 `( ) [ { } / - |` 需转义（MDN Input pattern） |
| `min` / `max` | number/range/date 系 | rangeUnderflow / rangeOverflow | 空值不算越界；形态随类型（日期串或数值） |
| `step` | number/range/date 系 | stepMismatch | 缺省 1（单位见 3.5 表）；从 min 基准算步进 |
| `maxlength` | 文本类（+textarea） | tooLong | 软限制；textarea 换行归一为 1 个字符计长 |
| `minlength` | 文本类（+textarea） | tooShort | **不蕴含 required**；空值永不触发 |
| type 内建 | email/url 等 | typeMismatch | number 系另有 badInput（输入不完整无法转值） |

```html
<input type="password" name="pwd" required minlength="8"
       pattern="(?=.*[A-Za-z])(?=.*\d).{8,}" title="至少 8 位，含字母和数字">
```

**边界与代价**：pattern 用 v flag 后，以前合法的模式（含未转义的 `( ) [ ]` 等）在部分新引擎下会直接判为「无效 pattern」而**静默不生效**；v flag 的引入（2023 年中起，MDN 明确记载）是 pattern 类坑的高发区，升级旧表单时优先回归测试。pattern 失败时浏览器**可能**把 `title` 内容放进错误气泡提示（规范措辞是 may，各浏览器行为不一），所以 title 要写成「描述规则」而不是「描述错误」——不能依赖它做唯一的错误提示（可访问性影响见 [可访问性与 ARIA](accessibility-and-aria.md)）。

### 5.3 validity 状态对象与 willValidate

**结论**：`element.validity` 是一个只读的 `ValidityState`，10 个失败标志 + 1 个 `valid` 汇总（共 11 个属性）；`validationMessage` 给出「将要展示给用户的那条本地化错误文案」；`willValidate` 表示该控件是否还会被提交校验（被排除在外的返回 false）。三者都是 Constraint Validation API 的只读面（WHATWG HTML §4.10.21.3）。

| 字段 | 对应问题 | 典型来源 |
| --- | --- | --- |
| `valueMissing` | required 未填 | 空文本 / 未勾选 / 未选文件 |
| `typeMismatch` | 语法不对 | email/url 格式错 |
| `patternMismatch` | 不满足 pattern | 正则不匹配 |
| `tooLong` / `tooShort` | 超出/低于长度 | maxlength/minlength（用户编辑后） |
| `rangeUnderflow` / `rangeOverflow` | 低于 min / 超过 max | min/max |
| `stepMismatch` | 不合 step | 步进不对齐 |
| `badInput` | 输入不完整无法转值 | number 输入到一半 |
| `customError` | 有自定义错误 | `setCustomValidity(非空串)` |
| `valid` | 无任何问题 | 汇总 |

**willValidate 为 false 的情形**（「barred from constraint validation」清单，散布在 §4.10.5/§4.10.6/§4.10.19.5 等节）：控件 disabled；input/textarea 带 `readonly`；type 为 hidden、reset、button（非提交按钮）；有 datalist 祖先；非提交按钮的 button。注意「disabled 的元素也可能处于某种无效状态」——规范明确 validity 状态照常反映在 DOM 里，只是提交时不会拿它拦人。

### 5.4 Constraint Validation API 与自定义错误 UI 的标准姿势

**结论**：写自定义错误 UI 的标准姿势是 **`novalidate` + submit 处理器内逐控件校验**（或拦截 `invalid` 事件），错误文案用 `setCustomValidity()` 写进控件本身，展示用 `reportValidity()` 或自绘提示——而不是「不加 novalidate、指望拦 submit 事件」。

```html
<form id="signup" action="/signup" method="post" novalidate>
  <label for="email">邮箱</label>
  <input id="email" name="email" type="email" required>
  <p class="error" hidden></p>
  <button>注册</button>
</form>
<script>
  const form = document.getElementById('signup');
  const input = form.email;
  const tip = form.querySelector('.error');

  input.addEventListener('input', () => {
    // 异步口径检查：格式对了但账号已存在时，把自定义错误挂回控件
    if (input.validity.typeMismatch) {
      input.setCustomValidity('邮箱格式不正确');
    } else if (taken.has(input.value)) {          // taken: 服务端返回的已注册集合
      input.setCustomValidity('该邮箱已被注册');  // customError 标志置位
    } else {
      input.setCustomValidity('');                // 空串 = 清除自定义错误
    }
  });

  form.addEventListener('submit', e => {
    e.preventDefault();
    if (!input.reportValidity()) return;          // 弹原生气泡/聚焦，返回 false
    // 全部通过：自绘提示或 fetch 提交
  });
</script>
```

**机制**：`setCustomValidity(msg)` 把「custom validity error message」写进控件：非空串即 `validity.customError = true`、控件整体 invalid；空串清除。`reportValidity()` 内部走交互式校验——先触发 `invalid` 事件（未被取消才弹原生 UI）。为什么推荐 novalidate 而不是拦 submit：拦截路径下校验仍先发生，原生气泡可能与自绘 UI 同时出现；novalidate 让「报告」这一步完全归你，而 `validity`/`validationMessage`/`reportValidity` 这些原生能力照常可用。

**边界与代价**：`setCustomValidity` 是**每个控件一条消息**的全量状态（不是增量错误列表），忘了在 input 事件里清除会让控件永远 invalid、表单再也提交不了；`validationMessage` 是本地化文案，直接展示没问题，但样式不可控——要统一视觉就自绘 + `aria-describedby` 关联（读屏播报细节见 [可访问性与 ARIA](accessibility-and-aria.md)）。

### 5.5 :invalid 与 :user-invalid

**结论**：`:invalid` **即时**匹配所有当前无效的控件（包括用户还没碰过的）；`:user-invalid` 只在「用户已与控件交互过、或已尝试提交过表单」之后才匹配——它是为解决「页面一加载就满屏红」而生的选择器（WHATWG HTML #selector-user-invalid；MDN :user-invalid）。

**机制**：每个 input/textarea/select 内部有一个 `user validity` 布尔（初始 false）。用户「编辑过控件」或「对表单发起过提交尝试」时置 true（1.2 里提交算法第 2 步会把**全表单字段**一起置 true），`:user-invalid` 在「user validity 为 true 且控件无效」期间匹配，直到用户再次交互。`:user-valid` 同理。

**兼容**：`:user-invalid`/`:user-valid` 已是 Baseline「Widely available」（2023 年 11 月起）：Chrome/Edge 119+、Firefox 88+、Safari 16.5+（caniuse，2026-11 查询）。旧引擎忽略该选择器，需要双写 `:invalid` 做兜底时要接受「旧浏览器即时变红」的回退行为。

```css
/* 推荐分层：未交互不动，交互/尝试提交后才亮红 */
input:user-invalid { border-color: #c00; }
/* 兜底写法（旧引擎即时匹配，慎用于大表单）： */
/* input:invalid { border-color: #c00; } */
```

**实践/追问**：为什么别用 `form:invalid button[type=submit] { pointer-events: none }` 禁提交按钮？web.dev 明确列为反模式——很多用户靠「点了提交才看到哪里错」来理解表单，禁掉按钮等于把校验入口也关了。**追问：`:invalid` 和 `:user-invalid` 的区别？** 期望答案：匹配门槛——前者只看当前有效性，后者还要「用户交互过/尝试提交过」；实现机制是控件的 user validity 标志。

### 5.6 服务端校验为什么永远不能省

**结论**：原生校验的每一个环节都可以被绕过——用 curl/脚本直接 POST、改 DOM 删掉 required、在 DevTools 里改 value、或者压根不经过浏览器。规范自己都设了 §4.10.21.4 Security 一节强调这一点：**客户端校验是 UX，服务端校验才是安全边界**。

| 层 | 挡什么 | 挡不住什么 |
| --- | --- | --- |
| 原生约束校验 | 正常用户的低级失误（漏填、格式错） | 任何主动绕过 |
| JS 校验/框架 | 同上 + 复杂业务规则的前置反馈 | 同上 |
| **服务端校验** | 全部（重新验证类型、长度、范围、权限、业务一致性） | — |
| 数据库约束 | 绕过应用层的脏数据（唯一键、非空、外键） | 业务语义错误 |

**实践**：服务端校验失败时返回**结构化**错误（字段 → 原因），前端把它喂回 `setCustomValidity` 或错误区，让「服务端错误」与「客户端错误」有同样的展示路径；校验顺序上服务端永远不信任客户端已校验过的任何字段。提交目标本身的安全语境（CSRF、token、SameSite）见 [HTML 与安全](html-and-security.md) 的一句话定位，这里不展开。

---

## 6. 自动填充：autocomplete

### 6.1 机制：token 体系与 name 的关系

**结论**：autofill 的**规范机制**是 `autocomplete` 的「字段名 token」——浏览器按 token 识别字段用途，跨站点记住并回填用户数据；token 可加前缀：`section-xxx`（分组）、`shipping`/`billing`（地址用途）、`webauthn`（通行密钥）（WHATWG HTML §4.10.19.7 Autofill）。**name 属性影响 autofill 的部分是浏览器启发式**：token 缺失时，引擎会看 name/id/label/placeholder 文本猜用途——这就是「name 起得好不用 autocomplete 也能填」的原因，也是「name 是随机哈希就永远填不上」的原因。

```html
<!-- 规范姿势：token 精确声明 -->
<input name="email" type="email" autocomplete="email">
<!-- 分组：两个收货地址 -->
<input name="addr1" autocomplete="section-blue shipping street-address">
<input name="addr2" autocomplete="section-red shipping street-address">
```

**实践**：autofill 要工作的前提还有「name 稳定」——每次渲染随机改名（防爬虫的常见自残行为）会同时废掉 token 与启发式两条路。

### 6.2 常用 token 清单

**结论**：token 按语义分组（规范 §4.10.19.7 定义了完整清单，MDN autocomplete 页有对照表），常用如下：

| token | 用途 | token | 用途 |
| --- | --- | --- | --- |
| `name` / `given-name` / `family-name` | 姓名 | `one-time-code` | 短信/邮件验证码（iOS/Android 可从系统短信回填） |
| `username` | 用户名 | `new-password` | 注册/改密：密码管理器**生成新密码** |
| `email` | 邮箱 | `current-password` | 登录：填已存密码 |
| `tel` / `tel-national` | 电话 | `webauthn` | 通行密钥（passkey）条件式 UI |
| `street-address` / `address-line1~3` | 地址 | `postal-code` | 邮编 |
| `country` / `country-name` | 国家代码/名称 | `cc-name` / `cc-number` / `cc-exp` / `cc-csc` | 支付卡 |
| `organization` / `organization-title` | 公司/职务 | `sex` / `language` / `url` / `photo` | 其他资料 |
| `birthday` / `birthday-day/month/year` | 生日 | `on` / `off` | 泛化开关 |

**机制**：`new-password` 与 `current-password` 是密码管理器协作的关键——登录表单写 `current-password`，注册/改密表单写 `new-password`，管理器才会区分「回填旧密码」与「提议生成新密码」。`one-time-code` 让移动端把收到的验证码直接提示到键盘区。`webauthn` 配合条件式 mediation 弹出通行密钥选择。

**边界与代价**：`autocomplete="off"` **不是硬开关**——主流浏览器对密码字段和地址/支付字段的自动填充会无视 off（密码管理器认为 off 伤害用户利益，MDN 明确记载该行为），想让浏览器「别填」只有把字段改成非标准形态（反而伤 autofill 与校验）；正确的思路是「该填的字段用精确 token 鼓励填，不该自动填的字段用 token 语义声明而不是靠 off」。

---

## 7. 其他控件：select、textarea、datalist、output、progress、meter

### 7.1 select / option / optgroup

**结论**：select 的提交值来自**被选中的、未禁用的 option 的 value**（option 不写 value 时取其文本）；多选 select 选中几项就生成几个同名条目（§4.10.22.4）。`required` 校验有一个关键细节：单选、display size 为 1 时，**第一个 value 为空串的 option 是「占位 option」——占位被选中时才判 valueMissing**；没有占位 option 时默认选中第一项，required 永远通过。

```html
<select name="city" required>
  <option value="" disabled selected>请选择城市</option>  <!-- 占位 option -->
  <option value="sh">上海</option>
  <option value="bj">北京</option>
</select>
<!-- 忘写占位 option 的后果：required 恒通过，用户直接提交默认第一项 -->
```

**机制**：optgroup 纯分组（label 属性渲染标题，disabled 级联到内部 option）；option 的 `disabled` 让它不可选也不进 entry list。较新的「可定制 select」（`selectedcontent` 元素、button 作为 select 第一个子元素等）已进入规范（§4.10.17），属于 2025~2026 前沿特性，兼容性以 caniuse 为准（本文未深核）。

### 7.2 textarea

**结论**：textarea 的 value 就是其文本内容（`rows`/`cols` 控制初始尺寸，`wrap="soft|hard"` 控制提交是否插入换行，hard 需要 cols）；maxlength/minlength 语义与 input 一致，且规范明确**换行归一**：计长时每个换行算 1 个字符（§4.10.19.3）。

**边界与代价**：textarea 不接受 `value` 属性（初始值写在元素内容里，`defaultValue` 反映它）；maxlength 同样是软限制——用户粘贴一大段后浏览器通常会截断，但脚本赋值可超限，校验层只对用户编辑后的值判 tooLong。

### 7.3 datalist：输入建议

**结论**：`<datalist id=x>` 提供一组建议项，控件用 `list=x` 关联后，浏览器在文本输入时展示候选；**提交值永远是控件的实际 value**（用户可以自由输入不在候选里的值——datalist 是建议不是枚举）。规范允许 list 关联 text/search/url/tel/email 等状态，number/date/color/range 上部分浏览器有实验性 UI（兼容差异大，以 MDN/caniuse 为准）。

```html
<input name="browser" list="browsers">
<datalist id="browsers">
  <option value="Chrome"></option>
  <option value="Firefox"></option>
</datalist>
```

**边界与代价**：需要「只能从枚举里选」时用 select 而不是 datalist（前者约束选择，后者只是联想）；datalist 的 UI 在不同浏览器差异明显（下拉样式、匹配规则、是否显示非匹配项），不适合承载强交互语义。

### 7.4 output / progress / meter

**结论**：三者都是「只读展示」控件。`output` 展示计算结果（`for` 属性声明参与了计算的控件 id 列表；它是 labelable 元素）；`progress` 展示任务进度（写 `value` 为确定性进度，不写 value 为不确定态/indeterminate）；`meter` 展示标量测量值在已知范围内的位置（`min/max/low/high/optimum` 共同决定浏览器用什么色带渲染）。

```html
<label><input type="range" name="p" id="p" min="0" max="100" value="30">
  <output for="p" id="pOut">30</output>%</label>
<script>
  document.getElementById('p').addEventListener('input', e => {
    document.getElementById('pOut').value = e.target.value;
  });
</script>

<progress value="70" max="100">70%</progress>   <!-- 不写 value 则为 indeterminate -->
<meter value="0.6" low="0.3" high="0.8" optimum="1">60%</meter>
```

**边界与代价**：output/progress/meter 都不可编辑、不进 entry list（不是 submittable 元素）；output 的语义价值在于它表达「这个值是算出来的」，读屏与样式上比裸 span 更有语义（`aria-live` 行为需按需补充，见 [可访问性与 ARIA](accessibility-and-aria.md)）。

---

## 8. 边界与实践

### 8.1 disabled vs readonly 对比表

**结论**：disabled 是「这个控件从表单里消失了」，readonly 是「值可见、提交、但不可编辑」。最常考的差异是**提交行为**：disabled 的控件不进 entry list，readonly 照常提交（WHATWG HTML §4.10.19.5；readonly 的排除规则在 §4.10.5 各状态定义中）。

| 维度 | disabled | readonly |
| --- | --- | --- |
| **是否提交** | **不提交**（entry list 跳过） | **提交** |
| 是否参与校验 | 不参与（barred） | 不参与（barred）——required 的 readonly 字段不会拦提交 |
| 可聚焦/键盘 | 否（tab 跳过） | 是（可聚焦、可选中复制） |
| click/input 事件 | 拦截（排队的 click 不派发） | 正常 |
| 适用元素 | 全部表单控件 + fieldset 级联 | 仅 input 文本类与 textarea |
| 视觉 | 置灰 + `:disabled` | 正常样式 + `:read-only` |
| 典型场景 | 条件未满足的分支控件 | 系统生成的单号、回显字段 |

**实践**：需要在提交里保留「不可编辑」的值（订单号、锁定字段）用 readonly 或 hidden——disabled 会把数据静默丢掉，这是「为什么我提交的字段后端收不到」的高频答案；fieldset[disabled] 是批量分支的开关（4.2）。

### 8.2 什么控件会进 entry list：完整清单

**结论**：entry list 按**树序**遍历 submittable 元素（button/input/select/textarea/form-associated custom element）构造，以下情形**跳过**（WHATWG HTML §4.10.22.4，已逐条核对）：

| 跳过条件 | 说明 |
| --- | --- |
| 有 datalist 祖先 | 选项容器本身不提交 |
| disabled | 含 fieldset[disabled] 级联（legend 例外见 4.2） |
| button 且不是 submitter | 其他按钮（含 reset、type=button）一律不提交；submitter 自己的 name=value 会提交 |
| checkbox 未勾选 | 什么都不提交 |
| radio 未选中 | 什么都不提交 |
| 没有 name 或 name 为空串 | 任何控件，无名即无条目 |
| image 按钮不是 submitter | 提交时才产出 `name.x`/`name.y` 坐标条目 |

**非跳过但易误解的**：

- select：每个选中的未禁用 option 一条（多选多条）；
- checkbox/radio：选中即提交 `name=value`，value 缺省 `"on"`；
- file：未选文件也会有一条「空文件名」条目；
- hidden `_charset_` 被替换为实际编码名；`dirname` 追加方向条目；
- formdata 事件在清单构造完时触发，`event.formData` 可增删改条目（一次机会）。

**追问：为什么后端收不到某个字段？** 排查顺序：没 name → disabled（自身或祖先 fieldset）→ checkbox/radio 未选中 → 不是本次 submitter 的按钮 → form 属性指向错误（不在该表单）→ GET 表单超长被中间层截断。

### 8.3 受控组件时代还需要原生提交吗

**结论**：需要。即使表单交互完全被 React/Vue 接管，**原生语义仍然值得保留**：无 JS 可用性是底线，而「form + name + type + autocomplete」这套免费能力（校验、键盘、autofill、密码管理器、可访问性）在受控组件里全部要 JS 重造一遍且更容易造错。

**无 JS 可用性对照**：

| 形态 | 无 JS 时 | 有 JS 时 |
| --- | --- | --- |
| 原生 form（GET 搜索） | ✅ 完整可用 | 可渐进接管 |
| 原生 form（POST + 服务端渲染错误页） | ✅ 完整可用 | `novalidate` + fetch 接管错误 UI |
| 受控组件 + `e.preventDefault()` + fetch | ❌ 白屏/死按钮 | 正常 |
| div + click 伪造表单 | ❌ 且语义/可访问性全失 | 正常但成本最高 |

**渐进增强的标准姿势**（无 JS 可用、有 JS 更好）：

```html
<!-- 1. 真语义：form/method/action/name/type/autocomplete/label 一样不缺 -->
<form id="review" action="/review" method="post" novalidate>
  <label for="score">评分</label>
  <input id="score" name="score" type="number" min="1" max="5" required>
  <button>提交</button>
</form>
<script>
  // 2. JS 只做增强：接管 submit（不是按钮 click），失败时防止离开页面
  document.getElementById('review').addEventListener('submit', async e => {
    e.preventDefault();                       // 无 JS 时这行根本不存在，原生提交兜底
    const f = e.target;
    if (!f.reportValidity()) return;          // 有 JS 时复用原生校验 UI
    const res = await fetch(f.action, { method: 'post', body: new FormData(f) });
    // 3. 错误回填：服务端校验结果喂回 setCustomValidity，路径与原生一致
    const { field, message } = await res.json();
    f.elements[field].setCustomValidity(message);
    f.elements[field].reportValidity();
  });
</script>
```

**机制**：挂 `submit` 而不是按钮 `click` 才能同时覆盖「点击按钮」「Enter 隐式提交」「`requestSubmit()`」三条入口；`new FormData(form)` 直接复用 entry list 规则（8.2），不用手写序列化。反过来，SPA 里 `onClick={handle}` + 受控 input 的写法，等于把「Enter 提交、autofill、密码管理器、读屏表单语义」全部拱手让出。

**边界与代价**：渐进增强不是免费的——服务端要能处理「无 JS 的整页提交」与「有 JS 的 fetch 提交」两条路径（或统一走 POST + 前端拦截）；纯后台系统、明确 JS 依赖的产品可以放弃无 JS 兜底，但语义标签（form/label/autocomplete）无论如何都该保留。

### 8.4 提交目标与安全的一句话

**结论**：`action` 是「用户数据去哪」，也是攻击面所在：提交到第三方域意味着数据出域；跨站表单 POST 是 CSRF 的标准载体，服务端需要 CSRF token / SameSite Cookie 防护；`target=_blank` 提交产生的新页面可通过 `window.opener` 反向操作原页（现代浏览器默认隐式 `noopener`，但显式声明更稳）。这四句话的机制与防护展开见 [HTML 与安全](html-and-security.md)，本篇只定位问题：**表单的默认信任模型是「用户主动 + 页面可信」，校验与提交目标都要在服务端再验一遍**。

---

## 9. 高频追问集

**Q1：disabled 和 readonly 在提交时的区别？**
期望答案：disabled 控件**不进 entry list**（后端收不到），readonly **照常提交**；两者都被排除在约束校验外（barred），所以 readonly 的 required 字段不会拦提交。disabled 还拦截 click、不可聚焦、可由 fieldset[disabled] 级联；readonly 仅限文本类 input 与 textarea。要提交不可编辑值用 readonly 或 hidden，用 disabled 会丢数据。

**Q2：pattern 不通过时的报错能自定义吗？**
期望答案：原生气泡文案只能「间接影响」——`title` 可能被浏览器放进气泡（规范措辞 may），不能依赖。真正的自定义是两步：`novalidate`（或拦 `invalid` 事件）压掉原生 UI，然后 `setCustomValidity` 写文案 + `reportValidity()`/自绘展示；服务端错误同样走 `setCustomValidity` 回填。注意 pattern 自 2023 年中起按 v flag 编译，旧正则可能静默失效。

**Q3：checkbox 不勾选会提交什么？**
期望答案：**什么都不提交**——entry list 直接跳过未勾选的 checkbox（radio 同理），不存在 `name=off` 或 `name=`。服务端「键缺失」即「未勾选」；需要显式的关闭状态就补 hidden 字段。勾选时提交 `name=value`，value 缺省是字符串 `"on"`。

**Q4：怎么让表单无 JS 时也能用、有 JS 时更好？**
期望答案：真 `<form>` + method/action + 控件 name/type/autocomplete + 真 submit 按钮，保证无 JS 可整页提交；JS 挂 `submit` 事件（覆盖按钮点击/Enter/requestSubmit 三条入口）而非按钮 click，`preventDefault` 后 fetch 提交；校验用 `novalidate` + `reportValidity`/`setCustomValidity` 复用原生 UI；`new FormData(form)` 复用 entry list 规则。受控组件里也应保留这些语义。

**Q5：submit 事件和约束校验谁先？校验不过会触发 submit 吗？**
期望答案：**校验先**。提交算法先交互式校验，有无效控件就逐个触发 `invalid` 并报告错误、流程终止——submit 事件根本不触发；通过后才 fire cancelable 的 `submit`，preventDefault 阻止的是其后的构造 entry list/编码/导航。`form.submit()` 则两者都跳过（不校验、不发 submit）。

**Q6：type=number 有哪些坑？**
期望答案：滚轮掠过聚焦输入框会改值（浏览器行为）；值域是二进制双精度，超 2^53−1 的数字串丢精度且 maxlength 不适用；显示/输入格式本地化因平台而异；step 缺省 1，小数忘写 `step="0.01"` 直接 stepMismatch。手机号/订单号等数字串用 `type=text` + `inputmode="numeric"` + `pattern`。

**Q7：autocomplete="off" 为什么经常不生效？**
期望答案：主流浏览器对密码、地址、支付字段的 autofill 会无视 off（密码管理器以用户利益优先，MDN 记载该行为）；正确做法是给字段写精确 token（`new-password`/`one-time-code`/`email`…），用语义引导而不是用 off 硬拦。autofill 还依赖 name 稳定——随机化 name 会同时废掉 token 与启发式匹配。

**Q8：form.submit() 和 form.requestSubmit() 的区别？**
期望答案：submit() 是裸提交——跳过约束校验、不发 submit 事件、按钮级覆盖与按钮数据不生效；requestSubmit() 等价于点击提交按钮——先校验、再发可取消的 submit 事件、可传 submitter（其 form* 覆盖与 name=value 生效）。模拟用户提交用 requestSubmit()。坑：控件 name 叫 `submit` 会掩蔽 `form.submit`。

**Q9：按 Enter 什么时候不提交表单？**
期望答案：默认按钮（树序第一个 submit 按钮）存在时，Enter 触发它的 click，正常提交；**没有提交按钮**时，只有当「阻断隐式提交的字段」≤1（text/search/tel/url/email/password/date 系/number 各算一个）才直接提交，多字段无按钮的表单按 Enter 无效果——所以多字段表单必须放真按钮。

**Q10：GET 表单能传文件吗？enctype 写 multipart 有用吗？**
期望答案：不能。GET 提交走 Mutate action URL，**永远**用 application/x-www-form-urlencoded 序列化进 query，enctype 被无视；urlencoded 编码下文件条目只剩文件名字符串。文件上传必须 POST + multipart/form-data（RFC 7578），此时非文件字段不带 Content-Type 头。GET 还受 URL 长度限制且数据进历史/日志，长数据与敏感数据走 POST。

---

## 10. 参考资料

**规范（WHATWG HTML Living Standard，2026-11 快照核对）**：<https://html.spec.whatwg.org/multipage/>

- 总览与元素：§4.10.1 Introduction、§4.10.2 Categories（labelable/submittable 清单）、§4.10.3 The form element、§4.10.4 The label element、§4.10.5 The input element（含 §4.10.5.1 各 type 状态、§4.10.5.2 本地化说明）
- 控件元素：§4.10.6 button（Auto 状态）、§4.10.7 select、§4.10.8 datalist、§4.10.9 optgroup、§4.10.10 option、§4.10.11 textarea、§4.10.12 output、§4.10.13 progress、§4.10.14 meter、§4.10.15 fieldset、§4.10.16 legend、§4.10.17 selectedcontent（可定制 select）
- 公共属性：§4.10.18 Form control infrastructure（§4.10.18.3 Association of controls and forms，form 属性）、§4.10.19 Attributes common to form controls（§4.10.19.1 name、§4.10.19.3 maxlength、§4.10.19.4 minlength、§4.10.19.5 disabled、§4.10.19.6 Form submission attributes、§4.10.19.7 Autofill）
- 校验：§4.10.21 Constraints（§4.10.21.1 Definitions、§4.10.21.2 Constraint validation、§4.10.21.3 The constraint validation API、§4.10.21.4 Security）
- 提交：§4.10.22 Form submission（§4.10.22.2 Implicit submission、§4.10.22.3 Form submission algorithm、§4.10.22.4 Constructing the entry list、§4.10.22.5~9 三种编码、§4.10.22.10 SubmitEvent、§4.10.22.11 FormDataEvent）、§4.10.23 Resetting a form
- 选择器：HTML 标准中的 `:user-invalid`/`:user-valid` 定义（`#selector-user-invalid`）

**MDN（行为与兼容佐证）**：

- 提交：<https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/submit_event>（校验先于 submit 事件、submitter）、<https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/submit>、<https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/requestSubmit>（Baseline 2022-09）
- 校验：<https://developer.mozilla.org/en-US/docs/Web/API/ValidityState>、<https://developer.mozilla.org/en-US/docs/Web/CSS/:user-invalid>（Baseline 2023-11）
- 属性：<https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input>、<https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/pattern>（v flag 与转义）、<https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/inputmode>、<https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete>（token 清单与 off 被无视的行为）

**其他**：

- RFC 7578 *Returning Values from Forms: multipart/form-data*：<https://datatracker.ietf.org/doc/html/rfc7578>
- caniuse（`:user-invalid`、`inputmode`、`enterkeyhint` 兼容查询）：<https://caniuse.com/>
- 兄弟专题：[总结](summary.md)、[可访问性与 ARIA](accessibility-and-aria.md)（label 与错误提示的读屏播报）、[Web Components 与现代 HTML](web-components-and-modern-html.md)（form-associated custom elements）、[HTML 与安全](html-and-security.md)（提交目标与 CSRF）

---

## 附：一页速记

**提交管线**
1. 三件套 action/method/enctype + 按钮级覆盖 formaction/formmethod/formenctype/formtarget/formnovalidate；no-validate = 表单 novalidate 或 submitter formnovalidate。
2. 顺序固定：防重入 → 全表单 user validity 置 true → 校验（novalidate 可跳）→ submit 事件（preventDefault 终止其后一切）→ entry list（formdata 事件）→ 编码 → 异步导航。
3. **校验先于 submit 事件**：无效时只有 invalid 事件，没有 submit；`form.submit()` 不校验不发事件，`requestSubmit()` 才是「模拟点击」。
4. button 默认 Auto = 提交按钮；`type="button"` 必须显式写。method=dialog 关闭最近祖先 dialog 并带上按钮值。
5. 隐式提交：Enter 触发默认按钮 click；无按钮时仅 ≤1 个「阻断字段」才直接提交。

**编码**
6. urlencoded（缺省）/ multipart（上传必需，RFC 7578）/ text/plain（调试）。urlencoded 下文件条目只剩文件名——这是必须 multipart 的规范根源。
7. GET 永远 urlencoded 进 query：无请求体、无文件、受 URL 长度限制、进历史/日志；GET 表单只用于无副作用的查询。
8. entry list 跳过：disabled（含 fieldset 级联）、无名（name 空串）、非 submitter 按钮、未勾选 checkbox/radio、datalist 后代；file 空选也有一条空文件名条目；`_charset_`/dirname 是两个特例。

**控件与关联**
9. label 两种关联（for/id 与嵌套）；点击 label = 触发控件 click；hidden 不可 label。fieldset[disabled] 禁用全部后代，仅第一个 legend 内例外。
10. form=id 让控件逻辑归属表单（button/fieldset/input/object/output/select/textarea），是 form-associated custom elements 的地基（ElementInternals：setFormValue/setValidity）。
11. type 决定校验+键盘+控件：tel 不校验格式；email/url 有 typeMismatch；number 四坑（滚轮/精度/本地化/step）——数字串用 text + inputmode + pattern；inputmode/enterkeyhint 只改键盘不改语义。

**校验**
12. 两级校验：checkValidity 静态（不出 UI）、reportValidity 交互式（出 UI）；invalid 事件逐控件、可取消（取消=压掉原生报错）。
13. minlength 不蕴含 required（空值不触发）；maxlength 是软限制（只判用户编辑后的值，textarea 换行算 1 字符）；pattern 整串匹配、v flag、title 只 may 提示。
14. validity 10 个失败标志 + valid 汇总（共 11 个属性）+ validationMessage + willValidate（disabled/readonly/hidden/reset/button/datalist 后代 barred）。
15. 自定义错误 UI 标准姿势：novalidate + submit 处理器 + setCustomValidity/reportValidity；`:user-invalid` 在交互/尝试提交后才匹配（Chrome 119+/FF 88+/Safari 16.5+）；别用 `:invalid` 禁提交按钮。
16. 服务端校验永远不能省（规范 §4.10.21.4 Security 自带声明）；客户端校验只是 UX。

**autofill**
17. autocomplete token 是规范机制，name/label 启发式是兜底；`new-password` 让密码管理器生成、`current-password` 回填、`one-time-code` 短信码、`section-/shipping/billing` 分组；autocomplete=off 对密码/地址字段常被无视。

**一句话**
> 表单是一个「无 JS 完整可用」的提交协议：**校验发生在 submit 事件之前，entry list 决定后端收到什么，enctype/GET 决定数据怎么编码**——把这三层的规范行为讲清楚，再谈「JS 接管多少」才有资格。
