# HTML 高频面试题速记（80% 面试场景）

> 一句话定位：HTML 面试真正反复问的是语义、加载时序、表单存储与安全这条主线，本文只覆盖约 80% 面试场景的高频题，面试前 15 分钟速览用；完整深挖版见 [summary.md](summary.md)。

预计阅读时间：大约 15 分钟

## 高频考点速查表

| 考点 | 一句话答案（可直接背） | 常见追问方向 |
| --- | --- | --- |
| Q1 · DOCTYPE 与怪异模式 | 唯一作用是切标准模式；不写会进怪异模式，布局按旧规则回退 | compatMode / XHTML DTD / 三种模式 |
| Q2 · 语义化的价值 | 用含义匹配的元素，让 SEO、辅助技术、浏览器不读样式脚本就懂结构 | article 与 section / 隐式 ARIA |
| Q3 · 块级、行内与行内块 | 默认 display 而已；行内宽高无效，img 能设宽高因是替换元素 | span 设高 / 替换元素 / flex 块化 |
| Q4 · HTML5 新特性 | 语义标签、表单增强、媒体绘图、存储、通信与并发 API 五组 | appcache / HTML6 / PWA 归属 |
| Q5 · HTML 怎么变成 DOM | 字节到字符到 token 再到 DOM 树，边解析边渲染，错误按规范恢复 | XML 区别 / 容错代价 / 增量渲染 |
| Q6 · defer、async 与 module | defer 解析后保序、DCL 前；async 下载完即执行不保序；module 默认 defer | 动态 script / CORS / DCL 时序 |
| Q7 · DCL 与 load | DCL 等 DOM 和 defer/module；load 等图片、iframe 等全部资源 | 图片阻塞谁 / lazy 与 load / SSR |
| Q8 · CSS 与 JS 放哪 | CSS 阻渲染不阻解析；同步 JS 下载执行都阻解析，放末尾或 defer | FOUC / CSS 无 defer / 关键 CSS |
| Q9 · alt 怎么写 | 装饰写空 alt，信息写描述，功能写动作；不写会被读文件名 | 空 alt 与缺失 / CLS / SEO |
| Q10 · srcset、sizes 与 picture | srcset 加 sizes 选分辨率，picture 做艺术指导与格式降级，img 兜底 | x 与 w / sizes 写错 / AVIF |
| Q11 · iframe 与 sandbox | 独立文档拖慢 load；sandbox 无值全禁，按 token 逐条放行 | 跨源通信 / 懒加载 / 危险组合 |
| Q12 · 表单校验 | 原生约束挡提交，JS 接管提示，服务端必须再校验 | novalidate / reportValidity / 气泡定制 |
| Q13 · GET 与 POST | GET 拼 URL 可收藏有实现长度限制；POST 放请求体，文件用 multipart | button type / preventDefault / 长度上限 |
| Q14 · 三种客户端存储 | cookie 每请求自动带约 4KB；localStorage 持久；sessionStorage 标签级 | HttpOnly / storage 事件 / token 放哪 |
| Q15 · ARIA 与可访问性 | 原生优先，ARIA 不添加行为；div 按钮缺焦点、键盘、role、状态 | tabindex / label / 焦点返回 |
| Q16 · XSS 与 HTML 转义 | 不可信数据按上下文转义；innerHTML 的 script 不执行但事件属性会 | 五字符 / onerror / sanitize |

## 高频问答

### 一、文档结构与语义

#### Q1. DOCTYPE 是干什么的？不写会发生什么？

**一句话结论**：DOCTYPE 的唯一作用是让浏览器进入标准渲染模式（no-quirks）；不写或写错会掉进怪异模式，布局行为按旧引擎规则回退。

**展开要点**：
- 三种模式：quirks、limited-quirks（原 almost standards）、no-quirks。
- 检查方式：document.compatMode 为 BackCompat 即怪异，CSS1Compat 为标准。
- 必须位于文档最前面，现代只有 `<!doctype html>` 一种写法。
- 怪异模式差异：IE5 风格盒模型、表格字号不继承、行内垂直对齐等，逐条以规范为准。
- 以 application/xhtml+xml 送达的文档永远标准模式，不需要 DOCTYPE。

**常见追问**：
- 追问：为什么老页面写 XHTML DTD 反而可能进 limited-quirks？→ 应对：部分带 URL 的过渡型 DTD 会触发，现代答案就是永远短 DOCTYPE。
- 追问：怪异模式下最该担心什么？→ 应对：盒模型和继承规则变了，老页面靠它渲染，新页面一旦掉进去就是玄学布局。
- 追问：为什么 HTML5 的 DOCTYPE 这么短？→ 应对：它只需要触发标准模式，不需要引用 DTD，这也是 HTML5 简化的原因。

#### Q2. 语义化有什么用？main、article、section 怎么选？

**一句话结论**：语义化是用含义匹配内容的元素，让浏览器、搜索引擎、辅助技术不读你的 CSS/JS 就能理解结构；article 可独立成篇，section 按主题分块，div 只做样式分组。

**展开要点**：
- 四个受益方：SEO、屏幕阅读器的隐式 landmark 与 role、浏览器默认行为、可维护性。
- 判断标准是"脱离页面后还有没有独立意义"，有就是 article。
- 语义标签自带隐式 ARIA 和键盘行为，div 按钮要全部手写。
- CSR 首屏语义密度低，SSR/SSG 把语义还给爬虫，直接变成 SEO 收益。
- 底线三件套：heading 层级、landmark、按钮与链接语义。

**常见追问**：
- 追问：那全用 div 再补 ARIA 行不行？→ 应对：ARIA 只翻译语义，补不回默认键盘行为，成本和出错率都更高。
- 追问：section 一定要有 heading 吗？→ 应对：通常要有，无标题会损失语义；为凑语义硬换 section 只会稀释大纲。
- 追问：语义化会不会拖慢业务开发？→ 应对：前期选标签多花几分钟，后期少写补丁；把语义固化进组件 API 最省心。

#### Q3. 块级、行内、行内块有什么区别？为什么 img 能设宽高？

**一句话结论**："行内/块级"只是默认 display，最终显示由 CSS 决定；img 能设宽高是因为它是替换元素，有固有尺寸参与布局。

**展开要点**：
- 块级独占一行、可设宽高；行内不换行，width 和 height 无效。
- 行内块兼得"不换行 + 可设宽高"，现代多由显式 CSS 产生。
- 替换元素：img、video、iframe、input、canvas，内容被外部资源或固有尺寸替代。
- flex/grid 子项会被块化，行内与块级之分在布局容器中进一步弱化。
- 给 span 设 height 没反应，是非替换行内元素的确定性行为。

**常见追问**：
- 追问：img 到底是行内还是块级？→ 应对：默认 display 是 inline，但作为替换元素可设宽高，两件事不矛盾。
- 追问：想让行内元素可设宽高怎么办？→ 应对：改 inline-block 或交给 flex，别硬给非替换行内元素设高。
- 追问：flex 子项还会是行内元素吗？→ 应对：不会，flex 与 grid 的子项会被块化，display 的计算值随之改变。

#### Q4. HTML5 带来了哪些新特性？

**一句话结论**：HTML5 的主线是语义标签、媒体与绘图、表单增强、客户端存储、通信与并发 API；按组报菜名，别背散装清单。

**展开要点**：
- 结构语义：header、nav、main、article、section、aside、footer、figure、details、time。
- 表单：新 input 类型、datalist、output、required/pattern、autofocus。
- 媒体与图形：audio、video、canvas、内联 SVG；存储：Web Storage、IndexedDB。
- 通信与并发：postMessage、WebSocket、SSE、Web Worker、History API。
- 归属边界：fetch、Service Worker、PWA 是 HTML5 之后的平台能力，别硬塞进来。

**常见追问**：
- 追问：HTML5 里有什么已经被淘汰？→ 应对：appcache，声明式缓存不可控，已被 Service Worker 取代。
- 追问：现在还有 HTML6 吗？→ 应对：没有，标准是 WHATWG Living Standard 滚动更新，W3C HTML 5.2（2017）是最后一版。
- 追问：为什么说 fetch 不算 HTML5 新特性？→ 应对：它是 HTML5 之后进入平台的独立标准，硬算进去说明知识边界不清。

### 二、解析与加载时序

#### Q5. 浏览器怎么把 HTML 变成 DOM？

**一句话结论**：解析是规范写死的状态机：字节流解码成字符，分词器切 token，树构建生成 DOM；边解析边渲染，错误按规则确定性恢复。

**展开要点**：
- 分词处理标签与属性，树构建处理嵌套、隐式闭合与结构纠正。
- 容错是标准行为，同一段错误标记在各家浏览器得到一致结果。
- 解析到一半 DOM 已可用，首屏可以渐进渲染，不必等整篇文档。
- 容错不等于免疫：结构可能已偏离预期，选择器与查询随之失效。
- 因此校验器仍有价值，错误靠工具和评审发现，而不是解析器报错。

**常见追问**：
- 追问：HTML 和 XML 解析的最大区别？→ 应对：XML 遇错即停，HTML 按规范恢复，这也是 XHTML 没流行起来的工程原因。
- 追问：容错会不会掩盖 bug？→ 应对：会，嵌套错位和属性丢失被静默消化，DOM 结构和你想的不一样。
- 追问：为什么各浏览器对错误 HTML 的结果一致？→ 应对：恢复规则写进了规范，树构建是确定性算法，不是各家自由发挥。

#### Q6. defer、async、module 有什么区别？

**一句话结论**：classic 脚本默认下载和执行都阻塞解析；defer 解析完保序执行、在 DCL 前；async 下载完立即执行、不保序；module 默认 defer 语义且可再叠 async。

**展开要点**：
- defer 并行下载、按文档顺序执行，执行完才触发 DOMContentLoaded。
- async 并行下载、不保序、不阻塞 DCL，适合统计广告等独立脚本。
- module 额外带强制 CORS、严格模式、顶层 this 为 undefined、import/export。
- 动态插入的 script 默认 async，要保序需显式设置 script.async = false。
- module 加 async 就变成"下载完即执行"，放弃默认的 defer 保序语义。

**常见追问**：
- 追问：defer 脚本一定在 DCL 前跑完吗？→ 应对：规范如此，DCL 等 defer/module 执行完；但脚本里再插的 async 脚本不会等。
- 追问：依赖 DOM 的脚本怎么放？→ 应对：一律 defer 或 module，首屏用不到的库再动态 import()。
- 追问：module 为什么强制 CORS？→ 应对：ESM 按跨源模块规则抓取，跨域必须带 CORS 响应头，否则直接加载失败。

#### Q7. DOMContentLoaded 和 load 有什么区别？

**一句话结论**：DCL 是 DOM 解析完成且 defer/module 脚本执行完毕；load 是图片、iframe 等全部资源就绪。图片阻塞 load，不阻塞 DCL。

**展开要点**：
- async 脚本不阻塞 DCL，DCL 之后动态插入的脚本照常执行。
- "DOM 好了就跑"的逻辑挂 DCL，"连图带全部资源"的统计分享挂 load。
- load 容易被慢图拖死，非首屏图 lazy 化能显著提前 load。
- 规范明确懒加载资源不延迟 load 事件，lazy 不会把 load 越拖越晚。
- 性能视角：DCL 反映主文档加关键 JS 的时间，load 反映全部资源。

**常见追问**：
- 追问：框架应用里讨论的还是 DCL 吗？→ 应对：SSR 场景 DCL 后即可水合；CSR 场景重点变成入口脚本何时能跑。
- 追问：图片真的不阻塞 DCL 吗？→ 应对：真的不阻塞，它只拖 load；但同步脚本会挡住解析，从而间接推迟 DCL。
- 追问：为什么统计脚本常挂 load？→ 应对：它要等图片等资源就绪才统计完整曝光，代价是慢图会拖晚上报时间。

#### Q8. 为什么 CSS 放 head、JS 常放 body 末尾？

**一句话结论**：CSS 不阻塞解析但阻塞渲染，要尽早拿到 CSSOM 避免无样式闪烁；同步 JS 下载和执行都阻塞解析，放末尾或加 defer 才不挡 DOM 构建。

**展开要点**：
- 样式表阻塞渲染是为了避免 FOUC；media 不匹配的样式表不阻塞渲染。
- CSS 没有 defer 属性，替代思路是 media 拆分、关键 CSS 内联、非关键异步。
- 同步脚本会中断解析，等它下载并执行完，解析器才继续往下走。
- 工程默认姿势：关键 CSS 内联，业务脚本 defer/module，第三方统计 async。
- 顺序感：先修阻塞，再修布局偏移，最后管 load 的拖尾资源。

**常见追问**：
- 追问：CSS 为什么不能像 JS 一样 defer？→ 应对：规范没这个属性，只能靠 media、内联关键样式和异步加载非关键样式替代。
- 追问：脚本放 body 末尾和加 defer 等价吗？→ 应对：执行时机接近，但 defer 能并行下载更早开始，末尾脚本要等解析到才发起。
- 追问：首屏关键 CSS 怎么界定？→ 应对：按首屏实际用到的样式抽出来内联，其余异步；内联过多会挤占首包，要权衡。

### 三、图片、嵌入与媒体

#### Q9. alt 该怎么写？alt="" 和不写有什么区别？

**一句话结论**：alt 是图片的文本替身：装饰图写 `alt=""`，信息图写等价描述，功能图标写动作；省略 alt 会让屏幕阅读器回退读文件名。

**展开要点**：
- alt="" 表示"已知装饰、请跳过"；没有 alt 表示信息缺失，语义完全不同。
- alt 同时服务 SEO 与图片搜索，是成本最低的可访问性修复。
- 功能图（链接或按钮里的图标）描述点击后的动作，而不是画面内容。
- 复杂图表给简短 alt，再配附近文字或表格说明数据。
- 省略 alt 是最常见的可访问性 bug，图片搜索也拿不到有效文本。

**常见追问**：
- 追问：图片为什么要写 width/height？→ 应对：加载前预留宽高比防 CLS，CSS 仍可覆盖显示尺寸，属性只提供比例信息。
- 追问：图片加载失败怎么办？→ 应对：alt 就是兜底文案，写得好失败时用户仍知道这里是什么。
- 追问：logo 的 alt 写什么？→ 应对：写品牌名；链接里的 logo 写"回到首页"这类动作，别只写"图片"。

#### Q10. srcset、sizes、picture 怎么选？

**一句话结论**：srcset 加 sizes 解决"同一张图选不同分辨率"，picture 解决"按条件换裁剪、格式或内容"的艺术指导；img 永远是最后兜底。

**展开要点**：
- x 描述符按屏幕密度选，如 1x/2x，适合固定布局。
- w 描述符配 sizes，sizes 声明的是图片最终渲染多宽，不是原图宽度。
- picture 用 source 的 media/type 条件匹配，全部不中回落到 img 的 src。
- alt 始终写在 img 上；AVIF/WebP 用 type 切换，Safari 起步较晚，落地查 caniuse。
- 先上 srcset 解决清晰度，确有艺术指导或多格式需求再上 picture。

**常见追问**：
- 追问：sizes 写错会怎样？→ 应对：浏览器按错误宽度选文件，白耗流量或图发糊，它声明的是你的布局宽度。
- 追问：picture 里的 source 能写 alt 吗？→ 应对：不能，alt 只写在 img 上，img 是兜底也是无障碍信息的载体。
- 追问：为什么 img 的 src 还要保留？→ 应对：picture 的 source 全不匹配时靠它回落，老浏览器和脚本失败时也靠它兜底。

#### Q11. iframe 有什么代价？sandbox 怎么配？

**一句话结论**：iframe 是嵌套浏览上下文，等于一份独立文档：独立加载与解析开销、拖慢 load、默认能力几乎不受限；sandbox 用来把能力白名单化。

**展开要点**：
- 用途：第三方支付、地图、视频、广告，以及不可信内容的强隔离。
- 无值 sandbox 等于全限制，按 token 放行 allow-scripts、allow-forms、allow-popups 等。
- allow-scripts 与 allow-same-origin 同时给等于没沙箱，嵌入方自己就能移除限制。
- 配 loading="lazy"、referrerpolicy、allow 权限策略；iframe 加载计入 window load。
- 跨源通信只用 postMessage，并且必须校验 origin，不校验是经典事故。

**常见追问**：
- 追问：iframe 和父页面怎么通信？→ 应对：同源可直访 contentDocument，跨源只能 postMessage，且两边都要验 origin。
- 追问：iframe 影响 SEO 吗？→ 应对：内容基本不传递给父页面，重要内容别只放在 iframe 里。
- 追问：sandbox 对同源 iframe 也生效吗？→ 应对：生效，沙箱限制与同源无关；既要脚本又要同源时，先评估 allow-same-origin 的风险。

### 四、表单与客户端存储

#### Q12. 表单校验怎么做？

**一句话结论**：先用原生约束校验（required、pattern、min/max、type）挡在提交前，再用 JS 接管提示，服务端必须再校验一遍。

**展开要点**：
- 提交时浏览器跑约束校验，失败则拦截提交并弹出提示。
- checkValidity() 静默返回布尔值，reportValidity() 带 UI，invalid 事件可介入。
- novalidate 关闭提交校验，但约束与 :invalid 样式仍然生效。
- 原生气泡难以完全定制，常见做法是 novalidate 加自绘错误提示。
- 边界：绕过 UI 直接发请求毫无难度，服务端校验是最后底线。

**常见追问**：
- 追问：原生校验能替代服务端吗？→ 应对：不能，它只是第一道防线，接口必须独立校验，前端校验只负责体验。
- 追问：为什么校验气泡样式改不动？→ 应对：UI 不可完全样式化，工程上用 novalidate 自绘，约束保留做逻辑判断。
- 追问：自定义错误提示怎么做？→ 应对：监听 invalid 事件接管提示，把约束保留做逻辑，再用自绘容器展示文案。

#### Q13. GET 和 POST 有什么区别？表单提交要注意什么？

**一句话结论**：GET 把数据拼进 URL，可收藏、受实现长度限制、会进历史与日志；POST 放请求体，适合敏感与大数据，文件上传必须 multipart。

**展开要点**：
- GET 语义安全可重复，POST 不幂等；登录、下单、上传都用 POST。
- 规范不设 GET 长度上限，实际受浏览器和服务器实现的 URL 长度限制。
- button 默认 type="submit"，表单里忘写 type="button" 会一点就提交。
- SPA 接管提交：onsubmit 里 preventDefault()，再自行发请求。
- formaction 与 formmethod 可在按钮级覆盖表单级设置，适合一个表单多个动作。

**常见追问**：
- 追问：GET 有长度上限吗？→ 应对：规范不设限，实际受浏览器和服务器 URL 长度限制，常说的 2k~8k 没有统一标准。
- 追问：文件上传为什么必须 multipart？→ 应对：urlencoded 只能编码文本，multipart 才能把文件按段放进请求体。
- 追问：GET 和 POST 的本质区别是语义还是传输？→ 应对：本质是语义，GET 安全可重复、POST 不幂等，传输差异只是结果；按语义选方法。

#### Q14. cookie、localStorage、sessionStorage 怎么选？

**一句话结论**：按"给谁看、活多久、多大"分工：cookie 随每次同源请求自动携带、约 4KB/条；localStorage 同源持久；sessionStorage 标签页级会话。

**展开要点**：
- cookie 服务端可写，安全四件套：HttpOnly、Secure、SameSite、Domain/Path。
- localStorage 与 sessionStorage 每源各 5MiB，单源合计 10MiB，超限抛 QuotaExceededError。
- sessionStorage 刷新与恢复仍在，关标签即清，不同标签互不共享。
- localStorage 只存字符串，对象要 JSON 序列化；变化会触发其他标签的 storage 事件。
- 选型：会话凭证放 HttpOnly cookie，纯前端状态放 storage，跨标签通信用 storage 事件或 BroadcastChannel。

**常见追问**：
- 追问：token 放 localStorage 还是 cookie？→ 应对：没有免费午餐，localStorage 有 XSS 可读面，cookie 要防 CSRF，按威胁模型选。
- 追问：localStorage 能存对象吗？→ 应对：只能存字符串，JSON 序列化是惯例，有类型丢失和循环引用坑。
- 追问：为什么关了浏览器 localStorage 还在？→ 应对：它是持久存储，只有用户或代码清除才消失，会话级需求要用 sessionStorage。

### 五、可访问性与前端安全

#### Q15. 为什么不要用 div 当按钮？ARIA 怎么用？

**一句话结论**：div 没有按钮的任何免费行为：不进 Tab 序、不响应 Enter/Space、无 role 无状态；ARIA 第一规则是能用原生就不用 ARIA，且 ARIA 不添加行为。

**展开要点**：
- 补齐 div 按钮要 role、tabindex、键盘事件、状态暴露、focus 样式，等于重造 button。
- tabindex：0 进自然 Tab 序，-1 仅可编程聚焦，正值是打乱顺序的反模式。
- aria-hidden 包住仍可聚焦的元素会造成焦点逃逸，是最常见的 ARIA 错误。
- 输入框必须有 label（for+id 或包裹式），点击聚焦控件、屏幕阅读器读名称。
- 兜底：axe/lint 进 CI，评审检查 heading 层级、landmark 与按钮语义。

**常见追问**：
- 追问：什么时候确实该用 div？→ 应对：纯视觉装饰（配 aria-hidden）或布局容器；交互元素本身永远语义优先。
- 追问：modal 关闭后焦点去哪？→ 应对：回到触发元素；用原生 dialog 时大部分焦点管理免费。
- 追问：加了 role="button" 就够了吗？→ 应对：不够，role 只改无障碍树暴露，键盘、状态、焦点样式仍要自己实现。

#### Q16. XSS 和 HTML 转义是什么关系？innerHTML 为什么危险？

**一句话结论**：XSS 的根因是把不可信数据当 HTML/JS 语法解析；转义让数据永远以文本身份出现，而且必须按输出上下文做。

**展开要点**：
- HTML 正文转义五字符：& < > " '，对应 &amp; &lt; &gt; &quot; &#39;。
- 属性值处理引号边界，JS 字面量用 JSON 序列化，URL 用 encodeURIComponent。
- 框架默认转义，dangerouslySetInnerHTML、v-html 是显式绕过点，安全审计从这里开始。
- innerHTML 插入的 script 不执行，但 img onerror、svg onload 等事件属性照样触发。
- 真要渲染 HTML：先 DOMPurify 白名单 sanitize，再叠加 CSP 等纵深防御。

**常见追问**：
- 追问：只过滤 script 标签行不行？→ 应对：不行，事件属性、svg/mathml、javascript: 协议、多层编码都能绕过，白名单才是正解。
- 追问：为什么 & 也要转义？→ 应对：它是实体语法起点，不转义可能把后续文本拼成实体，五字符清单来自 OWASP。
- 追问：CSP 能替代转义吗？→ 应对：不能，CSP 是纵深防御，转义与 sanitize 仍是地基，不能拿它当唯一防线。

## 经典对比与选型

**表一：defer 与 async 怎么选**

| 维度 | defer | async | 怎么选 |
| --- | --- | --- | --- |
| 下载 | 与解析并行 | 与解析并行 | 两者都优于默认 script |
| 执行时机 | 解析完成后、DCL 前 | 下载完立即执行 | 依赖 DOM 用 defer |
| 执行顺序 | 按文档顺序保序 | 不保序 | 脚本间有依赖只能 defer |
| 对 DCL | 阻塞，DCL 等它跑完 | 不阻塞 | 统计、广告用 async |
| 典型场景 | 业务入口、要 DOM 的库 | 独立第三方脚本 | module 默认 defer，可再叠 async |
| 结论 | 依赖 DOM 与保序需求选它 | 独立无依赖的脚本选它 | 业务入口 defer/module，统计广告 async |

**表二：cookie 与 localStorage 怎么选**

| 维度 | cookie | localStorage | 怎么选 |
| --- | --- | --- | --- |
| 随请求发送 | 每次同源请求自动携带 | 不发送 | 服务端要读的放 cookie |
| 容量 | 约 4KB/条 | 每源 5MiB | 大块前端状态放 storage |
| 生命周期 | Expires/Max-Age 或会话级 | 持久直到手动清除 | 会话凭证用 HttpOnly cookie |
| 作用域 | Domain 加 Path | 同源所有标签共享 | 跨标签共享状态用 storage |
| API 形态 | document.cookie 字符串拼接 | 同步 key/value 方法 | 前端状态读写用 storage 更顺手 |
| 安全 | HttpOnly、Secure、SameSite | JS 可读，XSS 可窃取 | 敏感凭证优先 HttpOnly |
| 结论 | 服务端要读、体积小、要防护 | 前端状态、体积大、不随请求走 | 凭证放 cookie，其余放 storage |

**表三：srcset 与 picture 怎么选**

| 维度 | srcset（加 sizes） | picture | 怎么选 |
| --- | --- | --- | --- |
| 解决的问题 | 同一张图的分辨率切换 | 艺术指导、格式或内容切换 | 只是清晰度差异用 srcset |
| 选择依据 | 视口宽度与屏幕密度 | media/type 条件 | 要换裁剪或多格式用 picture |
| 兜底 | img 的 src | img 永远兜底 | alt 始终写在 img 上 |
| 维护成本 | 多备几份尺寸图 | 多套 source，更重 | 先上 srcset，确有需要再 picture |
| 带宽策略 | 按视口与密度挑一份 | 只给支持的格式发新图 | 两者都为了少发无用字节 |
| 结论 | 解决清晰度与带宽 | 解决内容与格式切换 | 默认 srcset，确有艺术指导再 picture |

## 场景题速答

### 首屏加载慢，HTML 侧怎么优化

- 顺序：先修阻塞（JS 与关键 CSS），再修偏移（CLS），最后管 load 拖尾。
- charset 靠前，关键 CSS 内联，非关键样式 media 拆分异步，JS 用 defer/module。
- 首屏图 eager 并写 width/height，below-fold 图才加 loading="lazy"。
- 第三方脚本 async 延后；字体 preconnect 加 font-display。
- 定位：DCL 慢查主文档 JS，LCP 慢查首屏图，CLS 高查尺寸占位。

### 表单提交与校验怎么落地

- 结构：label 关联、正确 type、checkbox 与 radio 用 fieldset 加 legend 分组。
- 校验：required、pattern、min/max 打底，novalidate 加自绘错误接管提示。
- 提交：原生 form 走 GET/POST，SPA 在 onsubmit 里 preventDefault 接管。
- 防线：前端校验只做体验，绕过 UI 仍可直发请求，服务端必须独立再校验。
- 防重复：提交瞬间 disable 按钮会让它的 name/value 丢失，配服务端幂等更稳。

### 图片适配怎么做

- 固定布局用 srcset 的 x 描述符，响应式宽度用 w 描述符加 sizes。
- 需要换裁剪或格式降级用 picture，source 全不匹配时回落到 img 的 src。
- img 写 width/height 预留宽高比防 CLS，CSS 只负责显示尺寸。
- 首屏图保持 eager，below-fold 再加 loading="lazy"。
- 兼容记口径：Chrome 77 / Firefox 75 / Safari 15.4，LCP 图不要 lazy。

### 可访问性从哪改起

- 先保底：heading 层级、landmark、按钮与链接语义三件套。
- 图片 alt 按装饰、信息、功能三类写；表单控件必须有 label。
- 自定义控件补 role、键盘、状态，ARIA 不添加行为，能换原生就先换。
- 焦点：modal 关闭回触发元素，别用正值 tabindex 打乱顺序。
- 工具：axe/lint 进 CI 先扫，再用键盘完整走查一遍。

### 第三方 iframe 与富文本怎么隔离

- 不可信内容优先放 sandbox iframe，别同时给 allow-scripts 和 allow-same-origin。
- 必须渲染 HTML 时走白名单 sanitize，事件属性与 javascript: 协议一律剥离。
- 注入点再叠 CSP 做纵深，别把转义当成唯一防线。
- 跨源通信用 postMessage，父页与子页都校验 origin。
- 预览与正式渲染共用同一套 sanitize 规则，避免两套逻辑漂移出漏洞。

## 易错点

- **错误说法**：defer 脚本在 DOMContentLoaded 之后执行 → 正确口径：defer 在解析完成后、DCL 之前执行，DCL 会等它跑完，顺序记反是高频扣分点。
- **错误说法**：async 完全不阻塞页面 → 正确口径：下载不阻塞解析，但执行那一刻仍会中断解析，只是不排队、不等 DCL。
- **错误说法**：过滤掉 script 标签就防住 XSS 了 → 正确口径：img onerror、svg onload、javascript: 协议都能绕过，白名单只允许已知安全的内容。
- **错误说法**：disabled 的输入框只是变灰，值照样提交 → 正确口径：disabled 不随表单提交也不可聚焦，readonly 才照常提交。
- **错误说法**：首屏图也加 loading="lazy" 更省流量 → 正确口径：lazy 会推迟 LCP，首屏图保持 eager 并写宽高，只给 below-fold 加 lazy。

## 文末速记

1. DOCTYPE 只切模式，永远短写法；compatMode 返回 BackCompat 就是怪异模式。
2. 语义化买的是 SEO、隐式 ARIA、默认行为三份保险，article/section/div 按能否独立成篇分。
3. 行内块级由 display 决定；img 能设宽高因为它是替换元素。
4. classic script 默认下载执行都阻塞；defer 保序在 DCL 前，async 不保序，module 默认 defer。
5. DCL 等 DOM 与 defer/module，load 等全部资源；图片只拖 load。
6. CSS 阻渲染不阻解析；关键 CSS 内联，JS 用 defer 或 module。
7. 图片三件套：alt 写对、width/height 防 CLS、below-fold 才 lazy。
8. srcset 管分辨率，picture 管艺术指导；iframe 是独立文档，sandbox 全禁再按 token 放行。
9. cookie 自动携带约 4KB，localStorage 同源 5MiB，sessionStorage 标签级；凭证优先 HttpOnly。
10. 原生优先于 ARIA；XSS 按上下文转义五字符，innerHTML 的 script 不执行但事件属性会。

> 本文是 80% 场景速记版，完整深挖版见 [HTML 常见面试题总结](summary.md)。
