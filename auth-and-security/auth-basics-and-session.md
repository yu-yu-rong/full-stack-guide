# 认证、授权与会话：从概念地基到 Session 工程

> 一句话概括：HTTP 本身无状态，「登录态」是应用在它之上搭出来的一层约定——本文讲清这层约定的地基（概念区分、HTTP 原生认证）、主干（Cookie-Session 全流程与安全配置）、攻击面（固定、劫持、注销、并发、超时）与工程形态（分布式 Session、Session vs Token），以及每个环节的边界与代价。

预计阅读时间：大约 45 分钟

所属主题：[认证授权与安全常见面试题总结](summary.md)

本文以 Servlet 3.1+ / Spring Security 6.x / Tomcat 10.x 为基线，关键行为与数值已对照 OWASP Session Management Cheat Sheet、RFC 9110 / 7616 / 7617 及 Tomcat、Spring 官方文档核实。Cookie 属性语法、SameSite 默认值的浏览器现状与 401 完整流程在 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) 已有概览级覆盖，本文不复述语法细节，只讲「为什么这么配」与机制纵深。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、3、4.1、8.1 | 四层概念、401/403 怎么选、Session 全流程、Cookie 属性怎么配 |
| 中级（1~3 年） | 全部，重点 5、6、8 | 会话固定/劫持/注销/互踢的机制与实现、分布式三方案、排查顺序 |
| 高级（3 年+） | 2.2、5.1~5.5、6.2、7 | Digest 边缘化的根因、fixation 的容器级实现、超时与撤销的代价账 |
| 选型/架构 | 1.1、4.2、6、7、9 | 有状态 vs 无状态的代价、主域共享的合规边界、怎么向面试官讲 |

目录：

1. 概念地基：四层区分、认证三要素与 401/403
2. HTTP 原生认证：Basic 的边界与 Digest 的现状
3. Cookie-Session 机制全流程
4. 登录态 Cookie 的安全配置视角
5. 会话安全：固定、劫持、注销、并发与超时
6. 分布式 Session：三种方案与为什么集中式赢
7. Session vs Token：一张骨架级对比表
8. 工程实践：登录态排查清单
9. 高频追问集
10. 参考资料

---

## 1. 概念地基：四层区分、认证三要素与 401/403

### 1.1 四层区分：Identification / Authentication / Authorization / Federation

**结论**：日常说的「登录」混着四件不同的事。精确区分它们，后续所有讨论（401 还是 403、注销该销毁什么、联邦登录信任谁）才有共同语言。

| 层 | 回答的问题 | 典型载体 | 失败时的状态码语义 |
| --- | --- | --- | --- |
| Identification（身份识别） | 你**声称**是谁 | 用户名、手机号、邮箱 | —— |
| Authentication（认证） | 你**证明**自己是谁 | 密码、OTP、通行密钥 | 401 |
| Authorization（授权） | 你**被允许**做什么 | RBAC/ACL、策略引擎 | 403 |
| Account Federation（账号联邦） | 你的身份**由谁背书**、跨系统怎么映射 | OIDC / SAML / OAuth 2.0 | 见兄弟专题 |

识别在认证之前（系统得先知道「对谁的凭证做比对」），认证在授权之前（没确认身份就谈不上权限）。联邦登录回答的是第四件事：我的身份声明由外部 IdP 背书，本地系统只做映射——细节交叉 [oauth2-and-oidc.md](oauth2-and-oidc.md) 与 [sso-and-identity-federation.md](sso-and-identity-federation.md)，授权模型本身交叉 [access-control-and-rbac.md](access-control-and-rbac.md)，本文不展开。

### 1.2 认证三要素与各自的弱点

| 要素 | 例子 | 核心弱点 |
| --- | --- | --- |
| 知识（something you know） | 密码、PIN、安全问题 | 可猜、可撞库、可钓鱼，且用户跨站重用 |
| 持有（something you have） | TOTP、短信 OTP、安全密钥 | 短信可被 SIM swap / SS7 拦截；TOTP 可被实时钓鱼（AiTM 反向代理）当场转发 |
| 生物特征（something you are） | 指纹、人脸、声纹 | **不可撤销**：泄露了没法换；隐私与合规成本高；有误判率 |

两个推论值得展开成面试语言：

1. **MFA 不是随便叠两个因子**。同一要素叠加（密码 + 安全问题，都是知识）挡不住钓鱼；有效 MFA 要求跨要素组合，且要素本身的传输通道要独立。
2. **真正抗钓鱼的是「来源绑定」的持有型凭证**。WebAuthn/通行密钥把域名签名进凭证，假域名的质询签不出来——TOTP 可以被钓鱼页实时转发，通行密钥不行。口令的存储侧（慢哈希、盐）交叉 [password-and-credential-storage.md](password-and-credential-storage.md)。

### 1.3 401 vs 403：精确语义

**结论**：401 的语义是「凭证缺失或无效」，403 的语义是「重新认证也无济于事」。RFC 9110 对 401 的表述是请求 "lacks valid authentication credentials"，且响应须带 `WWW-Authenticate` 告诉客户端该补什么凭证；对 403 的表述是服务器 "understood the request but refuses to process it"，并明确 "authenticating or re-authenticating makes no difference"——原样重试只会得到同样的错误。

| 场景 | 正确响应 | 原因 |
| --- | --- | --- |
| 未登录访问受保护接口 | 401 + `WWW-Authenticate` | 缺凭证，客户端该去登录 |
| token 过期 / 签名无效 | 401 + `WWW-Authenticate: Bearer error="invalid_token"` | 凭证失效，该刷新或重登 |
| 已登录但不是管理员 | 403 | 换身份才有用，重试无意义 |
| 凭证有效但账号被停用 | 401 或 403（团队统一） | 「这个身份不再被接受」与「身份有效但被拒绝」都说得通，关键是全站口径一致 |

**边界与代价**：

- 403 并不承诺「已认证」——协议允许对匿名请求也回 403（如 IP 封禁）。所以「403 = 已认证但无权」是 API 设计约定，不是协议保证；把它写进接口文档比写进脑子里可靠。
- 不想向无权限者确认资源存在时，可用 404 替代 403（MDN 明确这一做法）——用户枚举类接口尤其要注意。
- 「token 过期回 403」是最常见错误：前端无法区分「该刷新」和「该提示无权限」，监控也会把鉴权失败误判为权限问题。

**追问：401 叫 Unauthorized，为什么管的是认证？** 历史命名错误，协议演进中名字被冻结了；它的语义始终在认证层面，真正的「未授权」语义在 403。能指出这一点本身就是加分项。401 的挑战-响应流程与 Bearer error 语义交叉 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) 7.1~7.2；API 侧的成套错误码设计交叉 [api-security-design.md](api-security-design.md)。

---

## 2. HTTP 原生认证：Basic 的边界与 Digest 的现状

### 2.1 Basic：最简单，也最没退路

**结论**：Basic（RFC 7617）= `base64(username:password)` 塞进 `Authorization` 头，由浏览器 UA 层记住凭证、每个请求自动重发。它编码但**不加密**，MDN 的原话是 "completely insecure unless the exchange was over a secure connection (HTTPS/TLS)"——所以「Basic 只能配 TLS 谈论」不是建议，是前提。

```http
GET /admin/metrics HTTP/1.1
Authorization: Basic YWRtaW46czNjcjV0

HTTP/2 401
WWW-Authenticate: Basic realm="admin", charset="UTF-8"
```

（httpbin 的 401 实测报文已在 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) 7.1 给出，此处不重复。）

**机制**：标准质询-响应。服务端 401 + `WWW-Authenticate: Basic realm=...` → 浏览器弹原生对话框 → 之后每个请求 UA 自动携带同一凭证，直到浏览器进程关闭。

**Basic 的三条结构性代价**：

| 代价 | 具体表现 |
| --- | --- |
| **注销难题** | HTTP 没有定义「撤销 Basic 凭证」的机制。UA 会一直重发凭证直到浏览器关闭；服务端能做的只有改密码、换 realm 名或反复 401 挑战（多数浏览器不会重新弹窗）。「Basic 无法 logout」是协议层事实，不是实现 bug |
| 每请求重发完整密码 | 凭证出现在每个请求头里：访问日志、APM、代理链路都在反复记录完整口令；一处泄露即密码本身泄露 |
| 零流程控制权 | 原生弹窗无法定制样式，无法接入验证码、MFA、风控与防爆破策略，失败体验极差 |

**边界与实践**：适合内部工具、监控端点、反向代理层的临时门槛（配 TLS + IP 白名单）；面向用户的产品一律用表单登录 + 会话/token，把认证流程的控制权拿回应用层。Bearer 只规范「token 如何携带与 401 如何说明原因」（RFC 6750），令牌的签发与刷新属于 OAuth 2.0 / JWT——交叉 [oauth2-and-oidc.md](oauth2-and-oidc.md)、[jwt-deep-dive.md](jwt-deep-dive.md)，本文不展开。

### 2.2 Digest：没死，但已经没有未来

**结论**：先修正一个流行说法——Digest 方案**没有被浏览器正式弃用**（MDN 未标记 deprecated；Chromium 至今支持 Basic/Digest/NTLM/Negotiate，Firefox 93+ 支持 SHA-256 变体），但它已被事实边缘化：RFC 7616（2015）废除 RFC 2617 时把 MD5 降级为「仅向后兼容、NOT RECOMMENDED」，SHA-256 成为必选算法，而规范自己承认 "By modern cryptographic standards, Digest Authentication is weak"。

**为什么没流行**——三条根因都写在其设计里：

| 根因 | 机制 |
| --- | --- |
| **凭证等价物落库** | 服务端必须存 `HA1 = H(username:realm:password)`，而这个值本身就能直接应答认证。RFC 7616 §5.2 原文："the password file must be protected as if it contained unencrypted passwords"。它逼你放弃 bcrypt/Argon2 慢哈希（HA1 必须是服务端可直接计算摘要的形态），与现代密码存储实践正面冲突（交叉 [password-and-credential-storage.md](password-and-credential-storage.md)） |
| 防护范围太窄 | 规范自述只保护用户名和密码本身，"offers no confidentiality protection beyond protecting the actual username and password"，机密性与完整性仍要 TLS；既然必须上 TLS，Digest 相对 Basic 多出来的那点价值就所剩无几 |
| 降级与重放 | §5.8：中间人可把质询降级为 Basic；POST/PUT 需专门防重放。复杂度换来的安全性仍不完整 |

**实践/追问**：新系统不选 Digest——机器对机器直接 TLS + Basic（或 mTLS、请求签名），用户场景用表单 + 会话。**追问：Digest 既然防明文，为什么还不如 Basic + TLS？** 因为 Basic + TLS 下密码只在受保护通道走一次、服务端可用慢哈希存储；Digest 下 HA1 永远以「可直接认证」的形态躺在服务端，TLS 救不了拖库。

---

## 3. Cookie-Session 机制全流程

### 3.1 登录到鉴权的完整时序

**结论**：Session 方案的全部状态在服务端，浏览器只拿一个不透明的 id。「登录态」=「浏览器持 id + 服务端持会话数据」这对组合，在无状态协议之上拼出来的约定。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务端
    participant R as 会话存储（内存/Redis）
    B->>S: POST /login（username + password）
    S->>S: 校验凭证（慢哈希比对）
    S->>R: CSPRNG 生成 session id，写入会话数据（userId、签发时间…）
    S-->>B: Set-Cookie: JSESSIONID=xxx; Path=/; HttpOnly; Secure; SameSite=Lax
    Note over B: 此后每个请求自动携带 Cookie
    B->>S: GET /orders（Cookie: JSESSIONID=xxx）
    S->>R: 按 id 查会话，校验未过期
    R-->>S: 会话数据
    S-->>B: 200（用户上下文就绪）
```

关键点：**id 本身不承载任何语义**，它只是会话存储的查询键。后面所有讨论（固定、劫持、互踢、分布式）的支点都在这——谁掌握会话存储，谁就掌握注销、互踢与撤销的能力；这也解释了为什么「只清 Cookie 不销毁服务端会话」不算注销（5.3）。

### 3.2 session id 怎么生成：安全性 = 随机性

**结论**：id 的全部安全性就是它的不可预测性。必须用 CSPRNG（密码学安全伪随机数生成器）；OWASP Session Management Cheat Sheet 要求**框架生成的 session id 至少 64 bits 熵**（十六进制编码即至少 16 字符），**自建则至少 128 bits**——工程上直接沿用 128 bits 作为基线，一步到位。

机制（以 Jakarta 生态最主流的 Tomcat 为例，默认值均有官方文档出处）：

| 环节 | Tomcat 默认行为 | 出处 |
| --- | --- | --- |
| 随机源 | `java.security.SecureRandom`（默认算法 SHA1PRNG，平台默认 provider） | Manager 配置文档 |
| 长度 | 默认 16 个随机字节 → hex 编码 32 字符 = **128 bits 熵** | SessionIdGenerator 配置文档 |
| Cookie 名 | 未显式指定时默认 `JSESSIONID` | Context 配置文档 |
| HttpOnly | 默认 `true` | Context 配置文档 |

反面教材：`Math.random()`（`java.util.Random` 是 LCG，序列可预测）、时间戳拼接用户 id、递增序列——熵不足或可预测的 id 等于「枚举即登录」。OWASP 还专门提醒**熵会被稀释**：16 个 hex 字符的 id 固定一半，只剩 32 bits，远低于要求——所以自建 id 时别往里拼可预测前缀。

**边界与代价**：`UUID.randomUUID()`（Java 实现走 SecureRandom，v4 有 122 bits 随机性）本身够用，但 36 字符长格式且容易误用 v1（内含 MAC 地址）；框架生成的短 hex id 每请求都随 Cookie 头传输，更短即更省。OWASP 的建议原话是：能用框架自带的就别自造。

**追问：为什么不用 JWT 的 jti 当会话 id？** jti 只保证唯一，不保证不可预测——签名不改变可预测性。会话 id 的生成永远回到 CSPRNG + 熵这条线，密码学原语的常见误用交叉 [crypto-practice-and-pitfalls.md](crypto-practice-and-pitfalls.md)。

### 3.3 会话数据放哪：Cookie 只放 id

| 位置 | 典型形态 | 边界 |
| --- | --- | --- |
| 容器内存 | Servlet HttpSession 默认（Tomcat StandardManager，重启时可持久化恢复） | 单机；多实例互不相通（第 6 章） |
| Redis | Spring Session 替换容器的 Manager 实现 | 主流方案；Redis 可用性 = 登录态可用性 |
| 关系库 | JDBC Session | 一致性最强；QPS 高时读写放大明显 |

Cookie 里只放 id 而不是用户数据，除了体积（Cookie 每请求都带，4KB 限制与头部膨胀见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) 6.6），更根本的是**不可篡改**：id 是引用，服务端数据随时可改；把数据塞进 Cookie 就得引入签名/加密与版本化——那是 token 路线（第 7 章）要付的代价。

---

## 4. 登录态 Cookie 的安全配置视角

属性语法、SameSite 三值行为、`__Host-` 前缀规则在 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) 6.1~6.5 已给全，本节只回答「登录态 Cookie 为什么必须这么配」。

### 4.1 每个属性的「为什么」

| 属性 | 推荐配置 | 为什么 |
| --- | --- | --- |
| HttpOnly | 必开 | XSS 的第一反应是 `document.cookie` 拿 id 外传；Tomcat 默认 true，别关。注意它只防「读走」，不防「脚本以受害者身份发请求」（5.2） |
| Secure | 必开 | 中间人在传输路径上抄不到 id；也是 `SameSite=None` 的硬性前提。会话 id 是长期凭证，一次明文泄露在会话存续期内都可重放 |
| SameSite | 显式 `Lax` | CSRF 主防线之一（攻防细节交叉 [CORS 与 Web 网络安全](../network/cors-and-web-network-security.md) 4.3）；**必须显式写**——Chromium 系默认 Lax，Firefox 发行版未启用该默认、Safari 不采用，跨浏览器不能赌默认值（现状表见 network 文档 6.3） |
| Domain | **不写**（host-only） | 写了就共享给全部子域：任何子域可读可写它，被攻陷的子域可 tossing 伪造（见 4.2）。主域共享是合规决策，不是默认 |
| Path | `/` | 会话本就全站有效；Path 不是安全边界，缩小它只会制造「这里怎么没带 cookie」的排查噪音 |
| 过期 | 会话期（不设 Max-Age）或固定短时长 | 真正的失效点必须在服务端（5.5）；客户端过期只是兜底 |
| 前缀 | `__Host-session` | 浏览器层强制 Secure + Path=/ + 无 Domain，挡住子域覆盖与明文覆盖（network 文档 6.5）。代价：不能用于子域共享 |

一套可复用的写法：

```http
Set-Cookie: __Host-session=<id>; Path=/; Secure; HttpOnly; SameSite=Lax
```

### 4.2 主域 Cookie 共享会话的边界

「一次登录、多个子域」是 SSO 的原始需求，但用主域 Cookie 实现有硬边界：

- `Domain=example.com` 的会话 Cookie 对 `a.example.com`、`b.example.com`，以及**任何被攻陷的子域**一视同仁——会话固定、cookie tossing、属性覆盖都从「子域事故」升级成「主域事故」；
- 子域数量随业务只增不减（营销活动域、历史遗留域、三方托管域），Cookie 暴露面不可收敛；
- 更现代的替代：OIDC 单点登录（每个子域独立会话 + 中央认证域重定向，交叉 [sso-and-identity-federation.md](sso-and-identity-federation.md)），或 CHIPS 分区 Cookie（嵌入第三方场景，交叉 network 文档 6.4）。

**边界与代价**：主域 Cookie 是「改造最少的共享」，不是「最安全的共享」；选它就必须把子域治理（哪些域允许种 Cookie、有没有不再掌控的域）纳入威胁模型，否则等于把认证信任下放给所有子域。

---

## 5. 会话安全：固定、劫持、注销、并发与超时

### 5.1 会话固定（Session Fixation）：登录后必须换 id

**结论**：会话固定的本质是「让受害者用攻击者已知的 id 登录」；防御只有一条硬规则——**登录成功（乃至任何权限级别变化）后必须重置 session id**。OWASP 原文：权限级别变化后必须更新或重新生成 session id，最典型的场景就是认证过程本身。

攻击链：

```mermaid
sequenceDiagram
    participant A as 攻击者
    participant S as 服务端
    participant V as 受害者
    A->>S: 访问站点，取得一个 id（或构造 URL 注入）
    S-->>A: id = X
    A->>V: 诱导受害者访问带 id=X 的链接/子域 Cookie 已被种下
    V->>S: 带 id=X 登录成功
    Note over S: 凭证挂在了攻击者已知的 X 上 ← 此刻账号已失守
    A->>S: 用 id=X 直接以受害者身份访问
```

**机制——Servlet 层怎么实现**：Servlet 3.1 起容器内建改 id 原语 `HttpServletRequest#changeSessionId()`。javadoc 的表述有两点关键：它**不创建新 session 对象，只改变当前 session 的 ID**，并返回新分配的 id；改完后由容器把新 id 写回 Set-Cookie，注册的 `HttpSessionIdListener` 会收到通知。相比「新建 session + 拷贝属性」，容器级改 id 不迁移数据、不打断引用，是更干净的实现。

Spring Security 在登录流程中自动做这件事，且版本归属清晰（官方文档口径）：

| Servlet 版本 | 默认策略 | 行为 |
| --- | --- | --- |
| 3.1+ | `changeSessionId` | 调容器原语改 id（文档原文：default in Servlet 3.1 and newer containers） |
| 3.0 及更早 | `migrateSession` | 新建 session 并拷贝全部属性 |
| 可选 | `newSession` | 全新空会话，不拷贝既有数据 |
| 可选 | `none` | 关闭防护——文档明确不推荐 |

防护触发时发布 `SessionFixationProtectionEvent`（用 `changeSessionId` 时 `HttpSessionIdListener` 也会收到通知，两处监听要避免重复处理）。OWASP 还要求两条配套纪律：

1. **只接受 Cookie 作为会话交换机制**——URL 参数里的 id 正是攻击链第一步的入口。Spring Boot 可用 `server.servlet.session.tracking-modes=cookie` 收敛，避免浏览器禁用 Cookie 时 `encodeURL` 退回 `;jsessionid=` 重写兜底（Tomcat 默认 Cookie 优先，URL 重写是应用层的退路）。
2. **只接受服务端自己生成过的 id**（严格模式）——收到从未签发过的 id 应当拒绝并告警，而不是顺手接纳。

**追问：匿名期就发 id 有没有问题？** 常见实现「匿名即发 id、登录后改 id」的好处是购物车等匿名状态平滑迁移；只要登录后必换 id，匿名期发 id 不构成固定漏洞，「登录时才创建会话」的简化同样成立。风险永远只在「凭证挂到旧 id 上」的那一步。

### 5.2 会话劫持的三条路径

| 路径 | 原理 | 防御 | 防御的局限 |
| --- | --- | --- | --- |
| XSS | 脚本读 `document.cookie` 外传，或直接在受害者浏览器里发请求 | HttpOnly + CSP + 输出转义（细节交叉 [HTML 与前端安全](../frontend/html/html-and-security.md)） | HttpOnly 只防「读走 id」；脚本仍可用受害者浏览器直接调接口，此时 id 根本不出域 |
| 网络截获 | 明文 HTTP、恶意 Wi-Fi、中间代理抄 Cookie | Secure + HSTS（TLS 细节交叉 [HTTPS 与 TLS](../network/https-and-tls.md)） | 只保护传输路径；端侧与日志泄露管不到 |
| 预测/枚举 | id 熵不足或可预测 | CSPRNG + ≥128 bits（3.2） | 一次生成逻辑事故即全站沦陷，上线前审计 |

补充一条常被忽略的泄露渠道：**URL 重写**——id 出现在 URL 就会进 Referer 头、浏览器历史、访问日志与分享链接。OWASP 对日志的建议是记录 id 的加盐哈希而非原文，既可关联排障又不暴露凭证。纵深组合由此清晰：Secure 堵传输、HttpOnly 堵读取、强随机堵预测、cookie-only 堵 URL。服务端侧的攻击面全景（注入、SSRF、文件上传等）交叉 [owasp-and-server-side-security.md](owasp-and-server-side-security.md)。

### 5.3 注销：必须「服务端销毁 + Cookie 双清」

**结论**：注销的语义是**服务端销毁会话**，清 Cookie 只是告诉浏览器「别再带了」。OWASP 原文一针见血：deleting a cookie alone does not invalidate a stolen copy of the session ID——被劫持的 id 副本不会因为你删了浏览器里的原件而失效。OWASP 同时要求：同一逻辑会话的所有 id（含轮换中签发与宽限期内的旧 id）必须一并撤销。

正确顺序：

```java
// 服务端：立刻销毁会话
session.invalidate();   // 后续同 id 请求视为无会话
```

```http
# 响应头：按「同名 + 同 Domain + 同 Path」双清
Set-Cookie: __Host-session=; Max-Age=0; Path=/; Secure; HttpOnly; SameSite=Lax
# 可选：让浏览器把站点相关的缓存与存储一起清
Clear-Site-Data: "cache", "cookies", "storage"
```

四个坑：

1. **双清不匹配清不掉**：浏览器按 (name, Domain, Path) 区分 Cookie，清除时的属性必须与种下时完全一致；用 `__Host-` 前缀种的，清除也得用 `__Host-` 名。
2. **invalidate 后的同 id 请求会「复活」匿名会话**：服务端视为不存在；若代码随后调用 `getSession(true)`，会静默生成新的匿名会话并再种一个 Cookie——排查「注销后怎么又冒出个 Cookie」先看这里。
3. **「关浏览器即注销」不可靠**：OWASP 明确浏览器关闭事件无法保证触发（移动端从任务管理器杀进程根本不走 unload），会话期 Cookie 还可能被「恢复会话」功能带回。服务端超时（5.5）才是失效的真正保证，登出入口必须显式可见。
4. **BFCache 恢复旧页面**：注销后的后退键可能展示缓存页，前端在 `pageshow` 时校验登录态——见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) 7.4。

集中式会话（Redis）下注销即时全端生效——这是 Session 相对自包含 token 最大的能力差（第 7 章）。

### 5.4 并发登录控制：互踢 vs 多端

**结论**：允不允许并发登录是产品决策（OWASP 原文即如此定性），工程上的差别只在「旧会话怎么死」：

| 策略 | 行为 | 实现要点 |
| --- | --- | --- |
| 互踢（单端） | 新登录使旧会话失效 | 维护反向索引 `userId → sessionId`（Redis hash/set）；新登录时按索引 invalidate 旧会话；被踢端下个请求 401/跳登录 |
| 拒绝新登录 | 会话数达上限时不放行 | 登录前查索引，满额则报错（Spring Security 的 `maxSessionsPreventsLogin` 即「互踢 vs 拒绝」两档） |
| 多端并存 | 不控制，或限上限 | 至少提供「活跃设备列表 + 远程下线」（OWASP 建议），否则凭证泄露无人知晓 |

两条硬要求：互踢必须**真销毁旧会话**（invalidate，不是覆盖某个用户字段）；反向索引要与会话同生命周期（会话销毁时清索引，否则索引膨胀且指向幽灵会话）。内存会话时代做互踢需要 SessionRegistry（Spring Security 会话管理细节交叉 [spring-security-practice.md](spring-security-practice.md)）；集中式存储让这件事变成一次 Redis 操作——这也是分布式登录态几乎都上 Redis 的一个副产品理由。

### 5.5 空闲超时 vs 绝对超时

| 维度 | 空闲超时（idle） | 绝对超时（absolute） |
| --- | --- | --- |
| 定义 | 无活动 N 分钟后失效 | 从创建起最长寿命，与活跃度无关 |
| 防什么 | 共享电脑、离开座位、被遗忘的活跃浏览器 | 「一直活跃」的会话无限期存在；长会话的潜伏攻击窗口 |
| OWASP 数值 | 高价值应用 2~5 分钟，低风险 15~30 分钟 | 全天办公场景约 4~8 小时 |
| 实现 | Redis TTL 每次访问刷新；Servlet `setMaxInactiveInterval`（Tomcat 默认 30 分钟，来自 conf/web.xml 的 session-timeout） | 创建时记 issuedAt，校验超限则强制重认证 |

**结论**：两个都要有，且**必须服务端强制**——OWASP 原文 Session timeout management and expiration must be enforced server-side，客户端时钟可被修改，前端倒计时只是 UX。工程常见折中是 B 端后台 30 分钟 idle + 12 小时 absolute，高价值场景（支付、管理后台）收紧到 OWASP 区间。OWASP 还提到可选的 renewal timeout：会话中途轮换 id（机制与登录时重置相同），把「长会话 + 旧 id」的暴露窗口切碎。

---

## 6. 分布式 Session：三种方案与为什么集中式赢

### 6.1 三方案对比

| 维度 | 粘性会话（Sticky） | 会话复制（Replication） | 集中式存储（Redis 等） |
| --- | --- | --- | --- |
| 机制 | LB 按 IP/Cookie 哈希固定路由到同一实例；Tomcat 给 id 附加 `jvmRoute` 标记辅助路由 | 容器间同步会话（Tomcat DeltaManager 全量广播 / BackupManager 主备一份） | id→数据放共享存储；Spring Session 替换容器的 Manager 实现 |
| 改造成本 | 几乎为零 | 容器集群配置 + 属性必须 Serializable | 引入依赖与配置 |
| 水平扩展 | 扩缩容/重启即丢全部会话 | 实例越多广播越贵（网络开销 n² 放大） | 理论无上限，实例完全无状态 |
| 单实例故障 | 该实例上的登录态全部消失 | 会话仍在其他实例上 | 不受影响 |
| 会话体积 | 不受限 | 复制开销随体积线性上涨 | 序列化 + 网络往返（µs~ms 级） |
| 典型坑 | 负载不均；灰度新旧实例不共享；LB 层耦合 | 大对象、非 Serializable 字段、写放大 | Redis 可用性 = 登录态可用性；序列化类版本变更 |
| 适合 | 单实例或极少变更的小系统 | 小集群、会话小且生命周期短 | 绝大多数生产系统 |

### 6.2 为什么主流是集中式

**结论**：不是另外两个不能用，而是云原生把「实例随时可死」变成了常态——K8s 滚动发布、HPA 扩缩容、Spot 实例回收都意味着**实例生命周期短于会话生命周期**。粘性与复制都在为「实例长命」这个不成立的假设打补丁；集中式把状态从实例里剥出来，实例退化为纯计算节点。

三个次级理由：互踢、在线设备列表、审计这类「跨会话查询」在共享存储里是一次操作；超时策略统一由存储 TTL 承载（幂等且免时钟漂移）；发布期间登录态不受实例更替影响。

**代价与追问**：**追问：Redis 挂了怎么办？** 登录态不可用等于全站请求变 401——集中式是把单点风险**显式化**而非消除：Redis 要主从 + 哨兵/Cluster，接受「数据丢失则重新登录」，不接受「服务不可用」；登录校验必须打真存储，只读字段才可本地缓存兜底。Spring Session 的过期依赖 Redis keyspace notification（其文档注明 `@EnableRedisHttpSession` 要求 Redis 2.8+ 正是为支持 Session Expiration），自建方案要评估通知丢失时的残留会话。

**面试怎么答**：先一句话定性（目标是实例无状态化）→ 三方案各一行机制与死穴 → 落到实现层（Spring Session 只换 Manager、Cookie 与容器语义不变、存储可替换）→ 收在代价（Redis 高可用 + 序列化纪律）。讲清「另外两个为什么输」，比背配置更能体现判断。

---

## 7. Session vs Token：一张骨架级对比表

JWT 的结构、签名算法与撤销细节交叉 [jwt-deep-dive.md](jwt-deep-dive.md)，这里只给选型骨架：

| 维度 | Cookie-Session | 自包含 Token（JWT） |
| --- | --- | --- |
| 状态位置 | 服务端（存储） | 客户端（token 内嵌 claims） |
| 撤销 | 删存储即失效，**即时、全端** | 难：短 TTL + 黑名单/刷新令牌，存在撤销延迟窗口 |
| 横向扩展 | 依赖共享存储 | 无共享存储即可扩展 |
| 移动端/API | Cookie 是浏览器语义；App 用 header 携带 id 同样可行 | 天然 header 携带，无 Cookie 依赖 |
| 每请求体积 | id 几十字节 | 数百字节起步，每请求重复传输 |
| CSRF 面 | 自动携带，必须 SameSite/CSRF token 防护 | 放 header 不自动携带，免 CSRF；防线转移到 XSS 与本地存储 |
| 防泄露侧重 | Cookie 属性 + 传输路径 | 密钥管理、算法选择、存储位置（localStorage 可被 XSS 读） |
| 数据语义 | 引用式，服务端随时改 | 自包含快照，权限变更要等过期或轮换 |

**结论**：真正的决策点只有一个——**能不能接受撤销延迟**。要即时踢人、权限秒级生效（后台管理、支付），用 Session；要跨域、多端、服务间无状态（微服务互调），用短期 token + 刷新令牌；两者混合（浏览器用 Session Cookie、服务间用短期 JWT）在生产同样常见。把「JWT 更现代所以选 JWT」当结论是这类面试最大的失分点。

---

## 8. 工程实践：登录态排查清单

### 8.1 「Cookie 没种上 / 没带上」的排查顺序

按信息流从后端往前查，每步一个动作：

| 步 | 现象 | 查什么 | 工具动作 |
| --- | --- | --- | --- |
| 1 | 响应里没有 Set-Cookie | 登录接口是否真的创建了会话；响应是否被代理/CDN 剥离 | `curl -s -D -` 看响应头 |
| 2 | Set-Cookie 在、浏览器没存 | 属性被拒：`SameSite=None` 缺 `Secure`；`__Host-` 前缀不合规；Domain 与站点不匹配；单条超 4KB | DevTools → Network → 响应的 Cookie 面板（Chrome 会给具体拒绝原因） |
| 3 | 存了但请求没带 | SameSite 跨站限制；Path 不匹配；已过期；host-only 与 Domain 错配（子域请求不带） | DevTools → Application → Cookies；Network → 请求的 Cookie 头 |
| 4 | 带了但 401 | 服务端不认：id 在存储里没了（Redis 重启/超时/被互踢）；多实例存储不通；序列化类版本变更导致反序列化失败 | 服务端日志；按 id 查存储 `EXISTS` |
| 5 | 时好时坏 | LB 把请求分到不同实例（各自内存会话）；时钟不同步导致过期误判 | 连续请求看是否落同一实例；比对各实例配置 |

### 8.2 三个高频具体场景

- **SameSite 跨站回跳失效**：OAuth 回调、支付回跳若是跨站 POST，`Lax` 不带 Cookie；iframe 嵌入必须 `None; Secure`（且受三方 Cookie 限制影响）。修复顺序（顶层 GET 重定向 → `None + Secure` → 服务端一次性 code 换票）与原理见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) 8.5，本文不复述。
- **负载均衡会话丢失**：登录落在实例 A、下一跳打到实例 B 直接 401——即 6.1 粘性会话的死穴；先确认会话存储是否共享，再谈粘性策略。
- **注销后 Cookie 复活**：`invalidate()` 之后代码又 `getSession(true)` 生成了新匿名会话（5.3 坑 2），或清除时的属性与种下时不匹配（5.3 坑 1）。

---

## 9. 高频追问集

**Q1：认证和授权的区别？401/403 怎么选？**
期望答案：认证证明「你是谁」，授权决定「你能做什么」。凭证缺失/无效/过期一律 401 且带 `WWW-Authenticate`；已认证但无权才 403，且原样重试必然复现。注意协议不强制「403 前提是已认证」，要靠团队约定固定口径；隐藏资源存在性可用 404 替代。

**Q2：session id 应该怎么生成？多长才安全？**
期望答案：CSPRNG 生成，框架默认优先。OWASP 要求框架 id ≥64 bits 熵（hex 16 字符）、自建 ≥128 bits；Tomcat 默认 16 随机字节 → 32 hex 字符即 128 bits。`Math.random`/时间戳/递增序列都不可接受；自建时注意可预测前缀会稀释熵。

**Q3：登录成功后为什么要换 session id？Servlet 层怎么实现？**
期望答案：防会话固定——攻击者诱导受害者用已知 id 登录。Servlet 3.1 起 `changeSessionId()` 由容器只改当前 session 的 ID、不新建对象；Spring Security 默认在 3.1+ 用它（更早容器退化为 migrateSession），并发布 SessionFixationProtectionEvent。配套：只接受 Cookie 载体、只接受服务端生成过的 id。

**Q4：注销只删 Cookie 行不行？**
期望答案：不行。OWASP：删除 Cookie 不会使被窃取的副本失效。必须服务端 invalidate（集中式存储里删键），再按同名同 Domain/Path 双清 Cookie，可选 Clear-Site-Data；不能依赖关浏览器注销（移动端杀进程不走 unload），也不能让 invalidate 后的同 id 请求静默重建匿名会话。

**Q5：互踢功能怎么实现？分布式下要注意什么？**
期望答案：维护 userId→sessionId 反向索引，新登录时按索引 invalidate 旧会话，被踢端下个请求 401。分布式前提是会话集中存储（内存会话需要 SessionRegistry）；索引要与会话同生命周期清理；「拒绝新登录」是另一档产品策略（Spring Security maxSessionsPreventsLogin）。

**Q6：为什么空闲超时之外还要绝对超时？**
期望答案：idle 防共享电脑/遗忘的活跃浏览器，absolute 防「一直活跃」的会话无限期存在与长会话潜伏窗口。两者都必须服务端强制（OWASP 原文）；数值参考：idle 高价值 2~5 分钟、低风险 15~30 分钟，absolute 约 4~8 小时；可加 renewal timeout 在会话中期轮换 id。

**Q7：分布式 Session 三种方案怎么选？**
期望答案：粘性（LB 固定路由，实例死会话丢）、复制（容器同步，n² 广播与序列化成本）、集中式（Redis，实例无状态）。主流选集中式，因为云原生下实例生命周期短于会话生命周期；代价是把 Redis 变成登录态可用性的一部分，需要高可用。Spring Session 的实现路径是替换容器 Manager，Cookie 语义不变。

**Q8：登录态 Cookie 为什么推荐 host-only + `__Host-` 前缀？**
期望答案：host-only 不共享给子域，`__Host-` 在浏览器层强制 Secure + Path=/ + 无 Domain，挡住子域被攻陷后的 tossing/覆盖；多子域共享登录态是合规决策，更好的路是 OIDC SSO 而不是主域 Cookie。

**Q9：Session 和 JWT 怎么选？**
期望答案：核心决策点是能否接受撤销延迟。要即时踢人/权限秒级生效用 Session；要跨域/多端/服务间无状态用短期 token + 刷新；混合方案（浏览器 Session、服务间短期 JWT）常见。「JWT 更新所以选 JWT」是错误结论，JWT 的撤销与体积代价见 jwt-deep-dive.md。

**Q10：Basic 为什么没法注销？Digest 为什么没流行？**
期望答案：Basic 的凭证由 UA 层记忆、每请求自动重发，HTTP 未定义撤销机制，只有改密码/换 realm 可解——协议层缺陷。Digest 没被浏览器弃用但被边缘化：服务端必须存可直接认证的 HA1（等价明文，堵死慢哈希）、只保护凭证不保护内容仍需 TLS、可被降级到 Basic——复杂度换来的安全增量不值得。RFC 7616 已把 MD5 降级为仅兼容，SHA-256 必选。

---

## 10. 参考资料

- OWASP Session Management Cheat Sheet：<https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html>（熵值、超时数值、注销与并发登录要求）
- RFC 9110（HTTP Semantics，认证框架与 401/403 定义）：<https://www.rfc-editor.org/rfc/rfc9110.html>
- RFC 7617（The 'Basic' HTTP Authentication Scheme）：<https://www.rfc-editor.org/rfc/rfc7617>
- RFC 7616（HTTP Digest Access Authentication，Obsoletes RFC 2617）：<https://www.rfc-editor.org/rfc/rfc7616>
- RFC 6750（Bearer Token Usage）：<https://www.rfc-editor.org/rfc/rfc6750>
- Jakarta Servlet API · `HttpServletRequest#changeSessionId`（Servlet 3.1 引入）：<https://tomcat.apache.org/tomcat-11.0-doc/servletapi/jakarta/servlet/http/HttpServletRequest.html>
- Tomcat 配置文档 · Manager（SecureRandom 参数）：<https://tomcat.apache.org/tomcat-11.0-doc/config/manager.html>；SessionIdGenerator（16 字节 → 32 hex 字符）：<https://tomcat.apache.org/tomcat-11.0-doc/config/sessionidgenerator.html>；Context（`useHttpOnly` 默认、`JSESSIONID`、URL 重写）：<https://tomcat.apache.org/tomcat-11.0-doc/config/context.html>
- Spring Security · Servlet Session Management（会话固定防护默认策略）：<https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html>
- Spring Session 参考文档：<https://docs.spring.io/spring-session/reference/>
- MDN · HTTP authentication：<https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Authentication>；401/403 状态码页（引用 RFC 9110 表述）
- Chromium 设计文档 · HTTP authentication（支持的 Basic/Digest/NTLM/Negotiate）：<https://www.chromium.org/developers/design-documents/http-authentication/>
- 本文核验锚点：OWASP 熵值与超时原文、RFC 7616 §3.7/§5.2/§5.8、Tomcat `sessionIdLength` 默认 16 字节、`changeSessionId` javadoc（Since Servlet 3.1）、Spring Security `changeSessionId`/`migrateSession` 默认归属、Tomcat conf/web.xml `session-timeout=30`
- 兄弟专题：[JWT 深度解析](jwt-deep-dive.md)、[OAuth 2.0 与 OIDC](oauth2-and-oidc.md)、[SSO 与身份联邦](sso-and-identity-federation.md)、[访问控制与 RBAC](access-control-and-rbac.md)、[口令与凭证存储](password-and-credential-storage.md)、[OWASP 与服务端安全](owasp-and-server-side-security.md)、[密码学实践与误用](crypto-practice-and-pitfalls.md)、[API 安全设计](api-security-design.md)、[Spring Security 实践](spring-security-practice.md)

---

## 附：一页速记

**概念与状态码**
1. 四层区分：识别（声称是谁）→ 认证（证明是谁，401）→ 授权（能做什么，403）→ 联邦（身份由谁背书）。
2. 401 = 缺凭证/凭证失效，必带 `WWW-Authenticate`；403 = 重认证也无济于事；「403=已认证无权」是设计约定不是协议保证。
3. MFA 要跨要素叠加；真正抗钓鱼的是来源绑定的持有型凭证（通行密钥），TOTP 挡不住实时转发。

**HTTP 原生认证**
4. Basic 只能配 TLS 谈论；UA 层记忆凭证、每请求重发 → 协议层无法 logout。
5. Digest 没被弃用但已边缘化：HA1 等价明文堵死慢哈希、只护凭证不护内容、可降级——新系统不选。

**Cookie-Session**
6. 全部状态在服务端，Cookie 只放 id（存储查询键）；谁掌握存储谁掌握注销与互踢。
7. id 生成：CSPRNG + 熵（框架 ≥64 bits、自建 ≥128 bits）；Tomcat 默认 16 字节 → 32 hex 字符 = 128 bits。
8. Cookie 配置：HttpOnly + Secure + 显式 SameSite=Lax + 不写 Domain + `__Host-` 前缀；真正失效点在服务端。
9. 主域 Cookie 共享 = 把信任下放给所有子域；多子域共享走 OIDC SSO。

**会话安全**
10. 登录后必换 id（防固定）：Servlet 3.1+ `changeSessionId`（只改 ID 不新建对象）；Spring Security 默认在 3.1+ 用它。
11. 劫持三路径：XSS（HttpOnly 防读不防代发）、网络（Secure + HSTS）、预测（强随机）；URL 重写是额外泄露面。
12. 注销 = 服务端销毁 + 同名同 Domain/Path 双清；只删 Cookie 不影响被窃副本；关浏览器不可靠。
13. 互踢 = userId→sessionId 反向索引 + invalidate 旧会话；OWASP 建议给用户活跃设备列表与远程下线。
14. idle（2~30 分钟按价值分级）与 absolute（4~8 小时）双超时，都必须服务端强制。

**分布式与选型**
15. 粘性输在实例生命周期、复制输在 n² 广播，集中式赢在「实例随时可死」的云原生常态；代价是 Redis 高可用。
16. Session vs Token 唯一决策点：能否接受撤销延迟；即时踢人选 Session，无状态扩展选短期 token + 刷新。

**一句话**
> 会话工程的全部张力在于「状态放在哪」：放在服务端，换来了即时撤销与互踢，代价是存储高可用；放在客户端，换来了无状态扩展，代价是撤销延迟与密钥纪律——知道每个属性和每条流程在替你防哪一条攻击路径，才算真的会配登录态。
