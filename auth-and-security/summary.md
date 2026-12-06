# 认证授权与安全常见面试题总结

> 一句话概括：认证授权与安全面试考的不是"背 OWASP 十条"，而是"你能不能把**信任的签发、传递、存储、吊销**每一环讲清楚——凭证在哪里、谁能伪造它、怎么让它失效、代价是什么"。

预计阅读时间：大约 70 分钟

本文按面试真实提问顺序组织：认证授权地基 → 会话与 Cookie → Session vs Token 与 JWT → OAuth 2.0 / OIDC → SSO → 权限模型 → 密码与凭据 → 攻击与防御全景 → 应用层密码学 → API 安全与服务间认证 → Spring Security 落地 → 工程踩坑与场景设计 → 快问快答。每题给出**一句话结论 + 展开要点 + 追问方向**；机制细节（签名验证流程、过滤器链走读、协议报文）不在此展开，由各专题承担，但结论口径与专题一致。

全文口径基线（各章统一，面试引用时可直接说）：

- OWASP Top 10 以 **2025 版**（已正式发布，本主题唯一基线）为引用基准；相对 2021 版：供应链问题升至 A03、SSRF 并入 A01、XXE 归入 A02、新增 A10 异常处理失当，逐项对照见 [OWASP 视角的服务端应用安全](owasp-and-server-side-security.md)；
- **OAuth 2.1 截至 2026 年仍是 IETF draft**，尚未定稿为 RFC，工程上可理解为"OAuth 2.0 + 安全最佳实践"；
- **RFC 9700**（2025-01 发布）是 OAuth 安全 BCP：implicit grant 不应再用（SHOULD NOT）、password grant 禁止使用（MUST NOT）；
- **OWASP Password Storage** 当前首选 **Argon2id**；
- JWT 主动注销三解法 = **短 TTL + refresh / 黑名单 jti / 用户版本号**。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"JWT 怎么实现主动注销"，答"加个黑名单"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> JWT 是无状态签名令牌，签发后服务端不保存，所以"注销"本质上是**引入某种状态检查**来收回信任（机制）。工程上三解法：access token 用短 TTL（15 分钟级）+ refresh token 换发；注销时把 jti 写入黑名单缓存，TTL 与令牌剩余寿命对齐；或者用户维度版本号，改密码时 +1，校验时比对（方案）。三者的代价不同：黑名单把有状态检查限制在"已注销"这个小集合，正常请求仍然无状态；版本号实现最简单但粒度是用户级，一改全端生效（边界）。我们的默认是短 TTL + refresh，改密码、管理员踢人这类低频高危操作才走版本号/黑名单（实践）。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | Cookie 属性怎么配、`@PreAuthorize` 怎么标 | 知道常用配置与注解 |
| 懂不懂原理 | 授权码为什么要中间 code、JWT 验签流程 | 能讲清协议设计与信任链 |
| 能不能扛事 | 401/403 怎么排查、token 泄露怎么办、越权怎么堵 | 有排查思路与应急预案 |
| 有没有判断力 | 这个系统该用 Session 还是 JWT、要不要自研签名协议 | 能说"不该用"和代价 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2、3.1~3.3、7.1~7.3、13 快问快答 |
| 中级（1~3 年） | 3、4、6、8、12 工程踩坑 |
| 高级（3 年+） | 3.5~3.6、4.4、5.3、6.4、9、10 |
| 选型/架构 | 3.1、4.7、5.2、10.3、12.2，重点看每节"边界" |

### 0.4 本主题文档与目录

本主题按「一份总结 + 若干专题」组织，深入细节见下表（专题文档开头用一行「所属主题」链接回本文）：

| 文档 | 内容 |
| --- | --- |
| [认证、授权与会话：从概念地基到 Session 工程](auth-basics-and-session.md) | 概念四层区分、401/403、Cookie-Session 机制、会话固定与并发登录、分布式 Session 三方案 |
| [JWT 深度解析：结构、签名、吊销与工程选型](jwt-deep-dive.md) | JWS/JWE 分层、HS/RS 算法选型、alg 混淆攻击、吊销三方案、双 token rotation、存储位置攻防 |
| [OAuth 2.0 / 2.1 与 OIDC：授权协议全景](oauth2-and-oidc.md) | 授权码+PKCE 流程、四种 grant、RFC 9700 安全清单、id_token vs access_token、DPoP |
| [SSO 单点登录与身份联盟：CAS、SAML 与 OIDC 三条路线](sso-and-identity-federation.md) | 票据机制、三方协议对比、单点登出难题、企业 IdP 生态、零信任概览 |
| [权限模型与访问控制：RBAC、ABAC 与越权防御](access-control-and-rbac.md) | RBAC 0/1/2/3 与五表设计、数据权限、水平/垂直越权 IDOR、ReBAC |
| [密码存储与凭据管理：慢哈希、MFA 与无密码认证](password-and-credential-storage.md) | 盐/pepper、bcrypt/scrypt/Argon2id、TOTP、撞库防御、WebAuthn/passkey |
| [OWASP 视角的服务端应用安全：从注入到供应链](owasp-and-server-side-security.md) | Top 10 全景地图、注入家族、反序列化、文件与 XXE、供应链、威胁建模 |
| [应用层密码学实践与误用：选型、签名与密钥管理](crypto-practice-and-pitfalls.md) | 五类原语速查、AES-GCM nonce 约束、签名/MAC/哈希三分、盲索引、KMS |
| [API 安全与开放平台：签名、防重放与服务间认证](api-security-design.md) | 签名协议设计场景题、nonce 防重放、webhook 验签、服务间认证、网关安全 |
| [Spring Security 工程实践：过滤器链、认证架构与 JWT 落地](spring-security-practice.md) | 过滤器链顺序、SecurityContextHolder、方法级授权失效、前后端分离配置、JWT resource server |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

跨主题关联：Cookie 报文与浏览器行为见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)；同源策略、CORS 与 CSRF 的网络层视角见 [同源策略、CORS 与常见网络攻击](../network/cors-and-web-network-security.md)；前端转义与 CSP 见 [HTML 与前端安全](../frontend/html/html-and-security.md)；TLS 细节见 [HTTPS 与 TLS](../network/https-and-tls.md)。

本文目录：

1. 认证授权地基
2. 会话与 Cookie
3. Session vs Token 与 JWT
4. OAuth 2.0 / OIDC
5. SSO 单点登录
6. 权限模型与访问控制
7. 密码与凭据
8. 攻击与防御全景
9. 应用层密码学
10. API 安全与服务间认证
11. Spring Security 落地
12. 工程踩坑与场景设计
13. 快问快答 40 题
14. 面试答题模板与反问
15. 参考资料

---

## 1. 认证授权地基

### 1.1 Authentication vs Authorization（高频第一问）

**结论**：认证（Authentication）回答"你是谁"，授权（Authorization）回答"你能做什么"；认证是授权的前置，但**认证通过 ≠ 有权访问**。

- 认证的凭证：密码、session id、token、证书、生物特征；授权的依据：角色、权限点、属性策略、资源归属关系；
- 两者失败的处理路径不同：认证失败引导重新登录，授权失败引导申请权限——状态码也不同（见 1.3）；
- Spring Security 的对应物：`AuthenticationManager`（认证）vs `AuthorizationManager` / 方法级 `@PreAuthorize`（授权）。

**追问：登录之后权限没生效，问题出在哪？**
先分清"认证态"和"授权态"：用户已登录但看到的还是旧权限，多半是**权限缓存没失效**——authorities 打包在 session 或 JWT 里，改库不会自动刷新，JWT 尤其典型（改权限必须等 token 过期或做刷新/版本号变更）。

### 1.2 身份四层链路与"认证三要素"

**结论**：完整的身份链路是**标识 → 认证 → 授权 → 审计**，对应 AAA（Authentication / Authorization / Accounting）。

| 层 | 回答的问题 | 载体 |
| --- | --- | --- |
| Identification 标识 | 你声称是谁 | 用户名 / 手机号 / open_id |
| Authentication 认证 | 你怎么证明 | 密码 / OTP / 生物特征 |
| Authorization 授权 | 你能做什么 | 角色 / 权限点 / 策略 |
| Accounting 审计 | 你做了什么 | 日志 / 操作记录 |

"认证三要素"在两个语境下含义不同，面试先确认语境再答：

| 语境 | 三要素 |
| --- | --- |
| 认证因子（MFA） | 知识因子（密码/PIN）、持有因子（OTP/设备/U2F）、生物特征（指纹/人脸） |
| 金融实名风控 | 姓名 + 身份证号 + 手机号（四要素再加银行卡号） |

MFA = 至少组合两类**不同**因子；短信验证码属于"持有"因子但强度弱（SIM 卡劫持、钓鱼转发），FIDO2 安全密钥是当前最强的持有因子。

### 1.3 401 vs 403

| 状态码 | 含义 | 语义细节 |
| --- | --- | --- |
| 401 Unauthorized | **未认证**或凭证失效 | 名字是历史遗留误称，本质是 Unauthenticated；响应应带 `WWW-Authenticate` 头提示如何认证 |
| 403 Forbidden | 已认证但**拒绝访问** | 再怎么重新登录也不会变；对资源枚举敏感的系统常用 404 替代 403 掩盖资源存在性 |

**追问：为什么前端收到 401 不一定直接跳登录页？**
要看凭证体系：session 过期跳登录合理；JWT 过期应该先尝试 refresh 换新 token，refresh 也失效才跳登录——直接跳登录会把"token 过期"误处理成"重新输密码"，体验和安全设计都不对。

---

## 2. 会话与 Cookie

### 2.1 Cookie-Session 机制一句话

**结论**：浏览器把 **session id** 存在 Cookie 里，服务端把完整会话状态存在自己这里，请求凭 id 换状态——"票在用户手里，账本在服务端"。

- 流程：登录校验 → 服务端创建 session → `Set-Cookie` 下发 id → 后续请求浏览器自动附带 → 服务端查 session 恢复登录态；
- 优点：服务端全权控制（踢下线、改权限即时生效）、浏览器自动管理、凭证极小；
- 缺点：分布式要共享存储、移动端/跨域不友好、cookie 自动附带带来 CSRF 风险。

session id 的硬要求：**CSPRNG 生成、足够熵（OWASP 下限：框架生成 ≥64 bit；工程基线 128 bit）、不可预测、全程 HTTPS 传输**——session id 一旦可预测，等于登录态可以伪造。

### 2.2 会话固定与并发登录

**会话固定（Session Fixation）**：

**结论**：攻击者先拿到（或诱导设置）一个 session id，让受害者用这个 id 完成登录，登录后服务端把身份绑到这个 id 上，攻击者拿同一 id 直接获得身份。

防御只有一条核心：**登录成功后重新生成 session id**（Servlet 3.1 的 `changeSessionId()`；Spring Security 的会话固定防护默认开启，默认策略即 changeSessionId/migrateSession）。

**并发登录控制**：

**结论**：默认语义是多端并存互不影响；要控制就必须在服务端维护"**用户 → 会话列表**"的映射，这天然是有状态能力。

| 策略 | 行为 | 代价 |
| --- | --- | --- |
| 允许并存 | 不做限制 | 无法感知多端风险 |
| 踢掉旧会话 | 新登录挤掉旧登录 | 单端产品常见 |
| 拒绝新登录 | 已在线则不允许 | 影响体验 |
| 按设备管理 | 用户可见设备列表、可单独下线 | 实现最重，体验最好 |

Spring Security 用 `maximumSessions` + `SessionRegistry` 实现；JWT 体系里对应"设备表 + 版本号"方案（见 3.3）。

### 2.3 分布式 Session 三方案

| 方案 | 做法 | 代价与边界 |
| --- | --- | --- |
| Session 复制 | 容器间互相同步会话（Tomcat cluster） | 广播开销、内存冗余，规模一大不可维护 |
| 粘性会话（Sticky） | 负载均衡按 cookie/IP 把同一用户固定到同一节点 | 节点挂掉会话丢失、负载不均、弹性扩缩容困难 |
| **集中存储** | session 存 Redis 等中间件，所有节点共享（Spring Session Redis） | 每请求多一次网络 IO；**主流方案** |

**追问：集中存储之后 session 该放什么？**
顺手瘦身：session 里只放用户 id 和少量上下文，权限数据用缓存而不是全塞 session——大 session 是 Redis 方案最常见的性能坑。

### 2.4 Cookie 安全属性

| 属性 | 防什么 | 要点 |
| --- | --- | --- |
| HttpOnly | XSS 用 JS 偷 cookie | JS 读不到；不防 XSS 本身，也不防 CSRF |
| Secure | 明文链路泄露 | 仅 HTTPS 请求携带 |
| SameSite | CSRF 主通道：跨站请求自动带 cookie | Lax（现代默认）：跨站顶层 GET 导航才带；Strict：跨站一律不带；None：显式放开，**必须配 Secure** |
| Domain / Path | 作用域 | Domain 能不设就不设，设了子域全共享 |
| `__Host-` 前缀 | 强制 Secure + 不能设 Domain + Path=/ | 防子域写 cookie 的加固手段 |

Cookie 报文与浏览器行为的细节见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)。

**追问：SameSite=Lax 之后还需要 CSRF token 吗？**
建议保留（纵深防御）：Lax 仍允许跨站顶层 GET 导航带 cookie，GET 型 CSRF 仍在；老浏览器不识别 SameSite；CSRF token 是应用层最后防线且成本很低。

---

## 3. Session vs Token 与 JWT

### 3.1 对比与选型表

| 维度 | Session（Cookie-Session） | JWT（Bearer Token） |
| --- | --- | --- |
| 状态 | 服务端有状态 | 令牌自包含，服务端无状态 |
| 注销/改权限 | 删/改 session 即时生效 | 困难，需黑名单/短 TTL/版本号 |
| 存储位置 | Cookie（浏览器自动管理） | localStorage / cookie / 内存 |
| 跨域与多端 | 依赖 cookie 域，App 不友好 | Header 携带，天然适合 API 与移动端 |
| 每请求成本 | 一次存储查询（IO） | 一次验签（CPU） |
| 凭证大小 | 十几字节的 id | 数百字节到 KB |
| CSRF | 天然暴露（cookie 自动带） | 不自动附带，基本免疫 CSRF |
| 典型场景 | 内部 Web 系统、传统多页应用 | 开放 API、微服务间、多端 App、跨组织 |

**结论**：内部 Web 系统 Session 完全够用且更可控；开放 API / 多端 / 需要跨服务传递身份时选 JWT；大型系统常见混合形态——**面向用户的短 TTL JWT + refresh，服务间调用独立凭证**。把"JWT 比 Session 高级"当默认结论是面试大坑：JWT 用"难吊销"换"无状态"，这笔交易不一定划算。

### 3.2 JWT 结构与验证流程

**结论**：JWT 是 `Header.Payload.Signature` 三段 Base64URL 字符串；签名保证的是**完整性与不可伪造**，不是机密性——JWS 形态下 payload 任何人可解码阅读。

- Header：`alg`（签名算法）与 `typ`；Payload：注册声明（`iss` 签发者、`sub` 主体、`aud` 受众、`exp` 过期、`iat` 签发）+ 自定义声明；Signature：对前两段的签名；
- JWS（签名）与 JWE（加密）是两层不同标准，日常说的 JWT 默认指 JWS；要保密 payload 用 JWE，或者干脆别放敏感信息；
- 服务端验证流程：拆段解码 → **用固定白名单算法验签（绝不读 header 的 alg 来选算法）** → 校验 `exp`/`nbf`/`iat`、`iss`/`aud` → 再看业务声明。

**追问：payload 是 Base64，"加密一下"不就行了？**
Base64URL 是编码不是加密，无密钥可逆。想藏内容要么 JWE，要么把 payload 压成不透明引用（服务端查库/缓存）——后者其实就回到了 session 思路。

### 3.3 为什么无法主动注销与三解法

**结论**：JWT 签发后服务端不保存，像"盖了章的通行证"——没有账本就挂不了失；主动注销必须**引入状态检查**，三个方案对应三种折中：

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| 短 TTL + refresh token | access token 15 分钟级，泄露窗口小，注销等它自然过期 | 高频换发；refresh 体系本身要设计 |
| 黑名单 jti | 注销/踢人时把 jti 写入缓存，TTL 与令牌剩余寿命对齐 | 每次注销写一次；校验端查一次缓存（只查"已注销"小集合） |
| 用户版本号 | payload 带 `ver`，用户表存当前版本，改密码/踢全员时 +1 | 粒度是用户级，一次全端生效；校验要查库或强一致缓存 |

**追问：黑名单方案和 session 的区别是什么？**
黑名单只记录**异常事件**（已注销的），正常请求完全不碰存储，保持无状态主路径；session 是每个请求都要查。这就是"默认无状态、异常时有状态"的折中——JWT 工程落地的标准姿势。

### 3.4 双 token 与 rotation

**结论**：access token 短命（15 分钟级）负责打 API，控制泄露窗口；refresh token 长命（7~30 天）只用于换新 access，存储更严格、服务端可吊销。

- refresh token 在服务端存哈希、可随时吊销——**吊销能力放在 refresh 层，无状态压力放在 access 层**；
- **rotation**：每次用 refresh 换发时作废旧 refresh、发新 refresh；
- **重用检测**：旧 refresh 再次出现 = 判定泄露，吊销该用户整条 token 链（OAuth 规范推荐的保护手段）。

**追问：access token 泄露了怎么办？**
等它过期（≤15 分钟）——这就是短 TTL 的意义，同时靠 IP/UA 异常检测兜底。把 access TTL 拉长到 7 天再把 refresh 当摆设，是常见反模式。

### 3.5 存储位置攻防：localStorage vs HttpOnly Cookie

| | localStorage | HttpOnly Cookie |
| --- | --- | --- |
| XSS 偷取 | JS 可读，偷走后可在任意环境重放 | JS 读不到，偷不走 |
| CSRF | 不自动附带，基本免疫 | 自动附带，需要 SameSite / CSRF token |
| 携带方式 | 手动放 Authorization 头，跨域 API 友好 | 同站自动；跨域要配 CORS credentials |
| 失效控制 | 前端可清除 | 服务端可控性更强 |

**结论**：服务端可控优先 HttpOnly + Secure + SameSite cookie；用 localStorage 必须以严格 CSP 与 XSS 防御补位。浏览器端最稳妥的组合是 **access token 放内存 + refresh token 放 HttpOnly cookie**（机制见专题）。要点是承认边界：**一旦有 XSS，前端存储没有绝对安全**——XSS 拿不到 token 也能在用户会话内直接发请求，所以"防 XSS 是根，存哪里只是纵深"。细节见 [JWT 深度解析](jwt-deep-dive.md)。

### 3.6 alg 混淆攻击

**结论**：header 里的 `alg` 是**攻击者可控的输入**；验证端如果"按 header 声明的算法选验证逻辑"，就能被诱导用错误的算法/密钥组合通过验证。

两个经典变体：

- **alg=none**：声称无签名，老版本库曾默认接受，可直接伪造任意 payload；
- **HS/RS 混淆**：服务端只发 RSA 公钥，攻击者把公钥当 HMAC 密钥用 HS256 签 token——如果服务端信 header 的 alg 去做 HMAC 验证，用同一把公钥就能验证通过。

防御一句话：**算法白名单写死在配置里（如只允许 RS256），密钥与算法绑定**，这正是 RFC 8725（JOSE/JWT 算法使用最佳实践）的核心要求。

---

## 4. OAuth 2.0 / OIDC

### 4.1 OAuth 解决什么

**结论**：OAuth 是**委托授权框架**——让用户在不交出密码的前提下，授权第三方应用访问自己存在别处的资源；它是授权协议，**不是认证协议**（认证能力由 OIDC 在其上补齐）。

- 四个角色：资源所有者（用户）、客户端（第三方应用）、授权服务器（发 token）、资源服务器（管数据）；经典场景"用 GitHub 登录并允许读仓库"，第三方全程拿不到 GitHub 密码。

**追问：为什么"拿 access token 顺便当登录用"是误用？**
OAuth 的 access token 设计给资源服务器用，对客户端是不透明的，没有统一的身份字段、audience 也不指向客户端——直接当登录凭证会造成身份混淆与 token 替换攻击，这正是 OIDC id_token 存在的原因。

### 4.2 授权码流程要点

```mermaid
sequenceDiagram
    participant U as 用户（资源所有者）
    participant C as 第三方客户端
    participant AS as 授权服务器
    participant RS as 资源服务器
    C->>U: 302 到授权页（client_id、redirect_uri、scope、state）
    U->>AS: 登录并点"同意授权"
    AS-->>C: 重定向回 redirect_uri，带一次性 code
    C->>C: 校验 state 与发出时一致
    C->>AS: 后端用 code + client_secret 换 token
    AS-->>C: access_token（+ refresh_token / id_token）
    C->>RS: 带 access_token 调 API
    RS-->>C: 资源数据
```

必考点：

- `state`：客户端生成的随机串，回跳时比对，防**授权 CSRF**（把别人的授权绑到自己账号）；
- `redirect_uri`：**精确匹配**校验——开放重定向或宽松匹配会把 code 泄给攻击者；
- code 是一次性、短时效（分钟级）的中间凭据。

### 4.3 为什么授权码最安全

**结论**：code 把"用户同意"与"凭证发放"拆成两步，**前端只接触 code，真正的 token 交换发生在客户端后端**（带 client_secret）——token 从头到尾不经过浏览器地址栏与前端 JS。

- code 即使被截获（日志、Referer、重定向链），没有 client_secret（或 PKCE 的 verifier）也换不到 token；
- 一次性 + 短时效进一步压缩攻击窗口；
- 对比 implicit：token 直接经前端 hash fragment 发放，泄露面大，已被 RFC 9700 废弃。

### 4.4 PKCE（RFC 7636）

**结论**：PKCE 给授权码加了一层"申请者绑定"——客户端先生成随机 `code_verifier`，把 `code_challenge = S256(verifier)` 随授权请求发出，换 token 时提交 verifier，服务端校验哈希一致才发 token。

- 防的攻击：授权码截获（自定义 URL Scheme 劫持、日志泄露、恶意 App 抢注册 redirect）；攻击者拿到 code 没有 verifier，换不了 token；
- 原本为无 client_secret 的公共客户端（SPA、移动 App）设计；**RFC 9700：公共客户端 MUST 用 PKCE、机密客户端 RECOMMENDED（可用 nonce 替代）；OAuth 2.1 草案才要求所有客户端必选**。

### 4.5 四种 grant 与现状

| grant | 场景 | 现状 |
| --- | --- | --- |
| authorization_code | Web / 移动的标准授权 | **推荐，一律加 PKCE** |
| client_credentials | 服务间（机器对机器）调用 | 保留，无用户参与 |
| refresh_token | 换新 access token | 保留 |
| implicit | 纯前端直接拿 token | **RFC 9700 废弃（SHOULD NOT）** |
| password（ROPC） | 用户把密码交给客户端 | **RFC 9700 禁止（MUST NOT）**，迁移到授权码 |
| device_code（RFC 8628） | 智能电视等无输入设备 | 常用扩展 |

口径提醒：**OAuth 2.1 截至 2026 仍是 draft**；说"OAuth 2.1 已经发布"是错的，正确说法是"2.1 草案把 PKCE 变成必配、移除 implicit 与 password grant"。

### 4.6 id_token vs access_token（OIDC）

**结论**：OIDC = OAuth 2.0 + 认证层；id_token 是**认证**产物（一个 JWT，含 `iss`/`sub`/`aud`/`exp`），证明"用户是谁"；access_token 是**授权**产物，证明"能访问什么"，对客户端应当作不透明串。

| | id_token | access_token |
| --- | --- | --- |
| 回答 | 用户是谁（认证） | 能访问什么（授权） |
| `aud` | 客户端自己 | 资源服务器 |
| 消费方 | 客户端本地校验 | 资源服务器校验 |
| 生命周期 | 一次登录、分钟级 | API 访问期、可带 refresh |

**追问：为什么 id_token 不能当 access_token 用？**
受众错位——id_token 的 audience 是客户端，资源服务器会拒绝；反过来拿 access_token 解析出 `sub` 当用户身份，也是 aud 混淆的经典漏洞（OIDC 核心规范明确禁止用 access token 做认证）。

### 4.7 OAuth 与 JWT 的关系

**结论**：不是二选一——OAuth 管"**怎么发凭证**"（授权框架），JWT 管"**凭证长什么样**"（令牌格式），两者是正交的组合关系。

| 组合 | 形态 |
| --- | --- |
| 授权码 + 不透明 token + 内省（introspection） | 每请求查授权服务器，可实时吊销 |
| 授权码 + JWT access token | 资源服务器本地验签，无状态高性能 |
| client_credentials + JWT | 服务间调用的常见形态 |

资源服务器侧选型：要实时吊销选不透明 token + introspection；要性能与离线验证选 JWT——代价就是 3.3 的吊销难题。DPoP（RFC 9449）给 token 加"持有者绑定"（提交证明持有私钥的 proof），缓解 token 被盗用，细节见 [OAuth 2.0 / 2.1 与 OIDC](oauth2-and-oidc.md)。

---

## 5. SSO 单点登录

### 5.1 一句话原理与通用流程

**结论**：SSO 把认证集中到一个身份提供方（IdP），各业务系统不存密码，只凭**票据/断言**换取本地会话；全局会话管"是否已登录"，本地会话管"本系统是否登录"。

```mermaid
flowchart TD
    A["访问业务系统 A<br/>无本地会话"] --> B["302 跳到 SSO（IdP）"]
    B --> C{"IdP 有全局会话？"}
    C -- 无 --> D["统一登录页认证<br/>建立全局会话"]
    C -- 有 --> E["直接签发票据"]
    D --> E
    E --> F["重定向回业务系统，带票据<br/>ST / SAML 断言 / code + id_token"]
    F --> G["业务系统后端校验票据<br/>建立本地会话"]
    H["再访问业务系统 B"] --> B
```

关键点：**票据只验证一次，本地会话独立存活**——业务系统后续请求不再经过 IdP，所以"SSO 挂了、已登录系统还能用"是正常设计；本地会话 TTL 决定了 SSO 故障的影响半径。

### 5.2 CAS / SAML / OIDC 三条路线

| 维度 | CAS | SAML 2.0 | OIDC |
| --- | --- | --- | --- |
| 凭证 | Service Ticket，业务后端回验 | XML 签名断言 | code → id_token（JWT） |
| 格式与风格 | 自定义简单协议 | XML / 重定向 POST，企业级规范 | JSON / REST，现代风格 |
| 强项 | 简单，内部系统生态成熟 | 成熟的企业联邦标准（ToB、政企） | 移动端/SPA 友好，与 OAuth 生态打通 |
| 弱项 | 移动端支持弱 | 重、调试难、XML 攻击面 | 需要理解 JWT 的安全边界 |
| 典型选择 | 企业内部一堆老系统 | 与外部企业 IdP 对接（ADFS、Ping、Okta 联邦） | 新建系统、互联网身份联盟 |

### 5.3 单点登出为什么难

**结论**：登录是"一个 IdP 签发、N 个系统消费"，登出要求反向"广播失效"，而**通知不可靠、本地 cookie 清不掉**——这是分布式失效一致性问题。

- IdP 销毁全局会话 ≠ 各系统本地会话失效；SAML SLO、CAS 单点登出、OIDC front/back-channel logout 都在解决"通知"这一半；
- 清不掉的那一半：各业务域的本地 cookie 属于不同站点，IdP 无法直接清除（第三方 cookie 限制越来越紧）；
- 工程兜底：**本地会话 TTL 压短 + 关键操作前回查 IdP 会话状态**，接受"登出存在延迟窗口"的现实。

### 5.4 扫码登录的本质

**结论**：扫码登录是 OAuth 授权码流程的**跨设备变体**——手机 App 是"已认证的一端"，扫码确认相当于在授权页点了"同意授权"。

- PC 网页展示二维码（内含一次性 ticket），轮询/长连接等待结果；
- 手机扫码 → 已登录的 App 知道"这是我的账号" → 用户确认 → 服务端把 ticket 与用户绑定，给 PC 侧下发 code/凭证建会话；
- 本质变化：授权动作的"用户代理"从浏览器会话换成另一台设备上已认证的 App，认证信任来自 App 的登录态。细节见 [SSO 单点登录与身份联盟](sso-and-identity-federation.md)。

---

## 6. 权限模型与访问控制

### 6.1 ACL / RBAC / ABAC 对比

| 模型 | 核心结构 | 优点 | 边界 |
| --- | --- | --- | --- |
| ACL | 资源 → 主体列表（谁能动这条数据） | 粒度最细 | 主体一多表爆炸；适合资源少、主体固定的场景（文档分享） |
| RBAC | 用户 → 角色 → 权限 | 简单直观、可按组织管理、易审计 | 角色爆炸（按人拼角色）、难表达条件（"只能看本部门"） |
| ABAC | 主体/资源/环境**属性 + 策略**动态判定 | 灵活、上下文感知（时间、IP、部门） | 策略难写难审计、排错难、性能要设计 |

补充：ReBAC（关系型授权，Google Zanzibar 一脉）把"权限 = 关系图"建模，适合网盘/协作文档这类"分享链"复杂的场景；国内中后台主流是 **RBAC 打底 + 数据权限规则化**，复杂条件再借 ABAC 思想。

### 6.2 RBAC 五表与 0/1/2/3

五张表：`user`、`role`、`permission`、`user_role`、`role_permission`——用户与角色多对多、角色与权限多对多。

| 级别 | 增加的能力 |
| --- | --- |
| RBAC0 | 核心模型（上面五表） |
| RBAC1 | 角色继承（角色树，高级角色继承低级权限） |
| RBAC2 | 角色约束（互斥、基数限制，如"审批人与申请人不能同角色"） |
| RBAC3 | 1 + 2 同时具备 |

**追问：为什么不直接"用户 → 权限"两表搞定？**
规模稍大授权就失控：一个人几十条权限点、批量调整靠人肉。角色的价值是**授权的中间聚合层**——权限改一次、批量人随角色走、审计有对象。

### 6.3 菜单 / 功能 / 数据权限

| 层 | 管什么 | 实现位置 |
| --- | --- | --- |
| 菜单权限 | 前端路由/菜单可见性 | 前端按权限渲染（**只是 UX**） |
| 功能权限 | 按钮、API 级操作权 | 服务端注解/拦截器统一校验 |
| 数据权限 | 行级（本人/本部门/全部）、列级（脱敏字段） | SQL 条件注入 / 数据权限框架 |

**结论**：真正的校验必须落在服务端 API 与数据查询；前端隐藏菜单只是体验优化，接口裸奔等于没防。

### 6.4 水平/垂直越权与 IDOR

**结论**：垂直越权是"低权限角色用上了高权限功能"，水平越权是"同级用户访问了他人资源"（IDOR，OWASP API Top 10 的第一名 BOLA）。

- 垂直越权防御：**统一鉴权层**（网关路由级 + 方法级注解），不依赖前端隐藏入口；新增接口默认拒绝、显式放行；
- 水平越权防御：**资源归属校验**——查/改任何对象时带上 owner 条件（`where user_id = 当前用户`）或走数据权限框架；不要相信前端传来的 id 本身；
- 辅助手段：不可预测的对象 ID（UUID）能提高枚举成本，但**不是**访问控制，只是缓解。

**追问：越权漏洞为什么反复出现？**
它不是某个组件的 bug，而是"每个接口都要写一遍归属校验"的横向工程问题——漏一处就是一个洞。根治靠纵深：统一数据权限层 + 代码评审检查项 + 自动化越权测试（用 A 的 token 打 B 的资源）。

### 6.5 权限校验放哪几层

| 层 | 管什么 | 手段 |
| --- | --- | --- |
| 网关 | 登录态、路由级粗权限 | 统一鉴权过滤器 |
| 应用服务 | 功能权限 | 注解（`@PreAuthorize`）/ AOP |
| 数据访问 | 数据权限（行/列级） | SQL 条件注入、ORM 拦截器；DB 层还有 RLS 兜底 |
| 前端 | 展示体验 | 菜单/按钮渲染 |

**结论**：纵深防御，各层管一段；"只做一层"的方案撑不住需求演化——尤其数据权限，最终必须落到 SQL 条件，否则接口一多必漏。细节见 [权限模型与访问控制](access-control-and-rbac.md)。

---

## 7. 密码与凭据

### 7.1 为什么不能 MD5（加盐也不行）

**结论**：MD5/SHA-256 这类**快哈希**的设计目标是"算得快"，而密码存储恰恰需要"算得慢"——攻击者拿泄露的库用 GPU 每秒试数十亿次，快哈希等于把撞库成本降到忽略不计。

- 无盐时还有彩虹表：预计算明文→哈希映射，撞库变成查表；
- MD5 有结构性碰撞，但密码场景的主敌是**速度**，不是碰撞；
- "MD5 + 盐"解决了彩虹表，**没解决速度**——单用户爆破依然太快，所以仍不合格。

### 7.2 盐与 pepper

| | 盐（salt） | pepper |
| --- | --- | --- |
| 作用范围 | 每用户一个随机值 | 全库共用一个秘密 |
| 存哪 | 和哈希一起存 DB（明文没关系） | 不进 DB：KMS/HSM、环境变量 |
| 防什么 | 预计算表、跨用户批量撞库 | **DB 整库泄露后的离线爆破** |
| 边界 | 不是秘密 | 轮换麻烦，需要版本化 |

盐的生成也必须 CSPRNG、长度 ≥128 bit（如 16 字节）；pepper 让"只偷到 DB"的攻击者无法离线爆破（还需要代码/配置里的秘密），所以值得单独管理。

### 7.3 bcrypt / scrypt / Argon2id

| 算法 | 抗 GPU 思路 | 主要参数 | 现状 |
| --- | --- | --- | --- |
| bcrypt | 可调 cost 的慢轮询（EksBlowfish） | cost（指数，每 +1 翻倍） | 成熟可用；注意 **72 字节截断** |
| scrypt | 内存困难 | N / r / p | 可用，被 Argon2 取代中 |
| Argon2id | 内存 + 时间双困难，GPU/ASIC 都吃亏 | m（内存）/ t（迭代）/ p（并行） | **OWASP Password Storage 当前首选**（最低配置约 19 MiB 内存、t=2、p=1） |

口径：新系统选 Argon2id（RFC 9106）；存量 bcrypt 不必迁移，保证 cost 因子随硬件调整即可；**任何时候不要"自研"——MD5/SHA 家族 + 自己拼盐都不合格**。

### 7.4 恒定时间比较

**结论**：普通的 `==`/`equals` 在第一个不匹配字节就返回，耗时泄露了"匹配了多少"，攻击者可用时间侧信道逐字节猜出 MAC 或 token；比较凭据（签名、MAC、重置 token、哈希）必须用常量时间函数。

- Java：`MessageDigest.isEqual`（现代 JDK 为常量时间实现）；Python：`hmac.compare_digest`；Node：`crypto.timingSafeEqual`；
- 高危点：webhook 验签、API 签名校验、密码重置 token 校验——这些位置的字符串比较最容易随手写成 `equals`。

### 7.5 密码重置的要求

**结论**：重置链接本质是"绕过旧密码的一次性高权限凭证"，必须按高价值 token 管理。

- CSPRNG 生成、**只存哈希**、单次有效、短时效（一般 ≤1 小时）；
- 重置成功后**失效所有既有会话**（攻击者可能已持会话）；
- 响应不区分"邮箱存在与否"，防账号枚举；
- 发送频率限制 + 二次校验，防邮件轰炸。

### 7.6 TOTP 与 passkey

- **TOTP（RFC 6238）**：服务端与认证器共享密钥，按时间窗（通常 30 秒）生成 6 位码；共享秘密仍在，防钓鱼能力有限（实时钓鱼站可中继转发），需配合"码单次有效"与频率限制；
- **WebAuthn/passkey**：公钥体系挑战-签名认证——私钥不出安全硬件（TEE/安全芯片），签名绑定 origin（钓鱼域签不出来），无共享秘密可泄露；是公认的抗钓鱼无密码方向，细节见 [密码存储与凭据管理](password-and-credential-storage.md)。

---

## 8. 攻击与防御全景

### 8.1 XSS vs CSRF：区别与防御分工

| | XSS | CSRF |
| --- | --- | --- |
| 本质 | 恶意脚本被注入，在受害站点上下文执行 | 攻击者伪造请求，**借用**用户浏览器自动附带的身份 |
| 攻击者拿到什么 | 站内执行能力（读 DOM/存储/发任意请求） | 单次伪造的请求（同源策略限制下看不到响应、读不到 cookie） |
| 信任被谁滥用 | 信任了不该信任的**输入**（被当代码执行） | 信任了不该信任的**请求来源**（浏览器自动带凭证） |
| 防御 | 输出转义、CSP、HttpOnly、输入校验、框架默认转义 | SameSite、CSRF token、校验 Origin/Referer、关键操作二次确认 |

**结论**：XSS 防"站点内的恶意代码"，CSRF 防"站外的伪造请求"，分工不同不能互相替代——HttpOnly 让 XSS 偷不到 cookie 但不挡 CSRF，SameSite 挡住跨站请求但挡不住已注入的脚本。且 **XSS 得手后 CSRF 防御也可被绕过**（脚本能读页面里的 CSRF token）——所以防 XSS 永远是更根本的那件事。网络层视角见 [同源策略、CORS 与常见网络攻击](../network/cors-and-web-network-security.md)，前端细节见 [HTML 与前端安全](../frontend/html/html-and-security.md)。

### 8.2 OWASP Top 10 地图

口径：**2025 版**（已正式发布）为本主题基线；逐项数据与 2021 对照详见 [OWASP 视角的服务端应用安全](owasp-and-server-side-security.md)。

| # | 类别（2025） | 一句话 |
| --- | --- | --- |
| A01 | Broken Access Control | 越权：水平/垂直、强制浏览（对应第 6 章）；**SSRF 已并入此项**（见 8.4） |
| A02 | Security Misconfiguration | 默认口令、调试接口裸奔、多余功能；**XXE 归入此项** |
| A03 | Software Supply Chain Failures | 依赖与构建链被投毒（对应 8.5，2021 版列 A06，大幅上升） |
| A04 | Cryptographic Failures | 该加密没加密、用错算法、密钥管理差（对应第 9 章） |
| A05 | Injection | SQL/命令/模板/XSS 注入家族（对应 8.3） |
| A06 | Insecure Design | 设计层面缺威胁建模，代码再干净也救不回来 |
| A07 | Authentication Failures | 弱密码、会话管理缺陷、撞库无防护（对应第 1/2/7 章） |
| A08 | Software or Data Integrity Failures | 反序列化、CI/CD 与依赖完整性 |
| A09 | Security Logging and Alerting Failures | 出了事没人知道、有日志没人看 |
| A10 | Mishandling of Exceptional Conditions | 出错时 fail-open：异常路径放行而不是拒绝 |

**追问：为什么 A01 连年第一？**
因为访问控制是"每个接口都要写对"的横向工程问题，没有一次性修复——2021 版与 2025 版均列首位，与 6.4 的结论一致。

### 8.3 注入家族：一句话各自防御

共同根因：**数据被当成代码执行**；共同防御哲学：用结构化 API（参数化、绑定变量）替代字符串拼接。

| 注入 | 一句话防御 |
| --- | --- |
| SQL 注入 | 预编译/参数化查询；ORM 也要警惕拼接（动态排序字段、`${}`） |
| 命令注入 | 不拼 shell；必须执行时用参数数组形式 + 白名单校验 |
| XSS | 输出按上下文编码（HTML/属性/JS/URL）；富文本白名单消毒 |
| 模板注入（SSTI） | 模板内容不来自用户输入；沙箱引擎 |
| XXE | XML 解析器禁用外部实体与 DTD |
| 反序列化 | 不反序列化不可信数据；白名单类型过滤；升级修复已知 gadget |
| 日志注入 | 用户输入进日志前转义 CRLF，防伪造日志行 |

### 8.4 SSRF

**结论**：服务端"替攻击者发请求"——用户提交 URL，服务端去请求，攻击者借服务器的网络位置打内网。

- 高价值目标：云元数据端点（`169.254.169.254`，可拿临时凭证）、内网管理接口、无鉴权的内网服务；
- 防御：URL/协议白名单、解析后校验目标 IP 不在内网段（**先解析再请求**，防 DNS 重绑定）、禁跟随重定向、出网走独立代理、云上启用元数据服务加固（IMDSv2 要求先取 token）。

### 8.5 供应链

**结论**：攻击面从"你的代码"转移到"你信任的依赖与构建链"。

- 典型形态：npm/pip 恶意包投毒、typosquatting（名字仿冒）、流行包维护权被接管、构建工具链被植入（XZ Utils 后门事件）；
- 防御组合：lockfile 锁定 + 私有镜像源 + 依赖审计（`npm audit`/OSV 扫描）+ SBOM 清单 + 关键依赖最小化 + CI 构建环境加固。细节见 [OWASP 视角的服务端应用安全](owasp-and-server-side-security.md)。

---

## 9. 应用层密码学

### 9.1 五类原语选型表

| 原语 | 解决什么 | 推荐实现 | 别用 / 注意 |
| --- | --- | --- | --- |
| 对称加密 | 机密性 | AES-GCM、ChaCha20-Poly1305 | **禁 ECB**；CBC 必须配 MAC 否则可被篡改 |
| 非对称加密 | 密钥交换 / 小数据加密 | RSA-OAEP、ECDH | 不拿 RSA 裸加密业务数据 |
| 哈希 | 完整性、指纹、去重 | SHA-256 / SHA-3 | MD5、SHA-1 已破；不能直接存密码（见 7.1） |
| MAC | 完整性 + 来源（共享密钥） | HMAC-SHA256 | 不要自造"哈希拼密钥" |
| 数字签名 | 完整性 + 来源 + 不可否认 | ECDSA（P-256）、Ed25519、RSA-PSS | 签名内容要含上下文（防跨协议重用） |

### 9.2 签名 / MAC / 哈希三分（高频辨析）

**结论**：三者都"算摘要"，差别在密钥与信任模型：

| | 哈希 | HMAC | 数字签名 |
| --- | --- | --- | --- |
| 密钥 | 无 | 共享密钥 | 私钥签 / 公钥验 |
| 能验证的人 | 任何人 | 持有密钥的双方 | 持公钥的任何人 |
| 能否证明"是谁发的" | 否 | 只能证明"持有密钥的人之一"，无法向第三方区分 | **可以**，且可不可否认 |
| 典型场景 | 下载校验、缓存键 | 内部服务间完整性 | 开放平台签名、JWT、证书 |

**追问：双方都知道 HMAC 密钥，为什么不能用于"防抵赖"场景？**
验证方自己也能生成同样的 MAC——无法向第三方证明消息出自对方；需要"只有他能签、人人可验"就必须用非对称签名。

### 9.3 ECB 与 AES-GCM nonce 误用

- **ECB**：相同明文块 → 相同密文块，图案泄露（经典企鹅图）；任何新代码都不该出现 ECB；
- **AES-GCM**：认证加密（机密性 + 完整性），但有一条铁律——**同一密钥下 nonce 绝对不能重用**：重用会泄露内部认证状态，攻击者可伪造密文甚至恢复明文；
- 工程要求：nonce 96 bit、计数器式生成（纯随机 96 bit 在海量请求下有碰撞风险）；密钥定期轮换；tag 校验失败必须整体失败。

### 9.4 「有 HTTPS 为什么还要签名」

**结论**：HTTPS 保护的是**传输通道**，签名保护的是**业务报文本身**——通道终结之后的世界 HTTPS 管不着。

- 反代/网关终结 TLS 后内部链路是明文；报文被日志记录、被网关改写都无法察觉；
- HTTPS 不防重放：同一条合法请求录下来重发，TLS 层照样放行；
- 开放平台场景：服务端无法控制调用方的 TLS 部署，签名 + 时间戳 + nonce 才是双方可验证的契约；
- 口径：签名**不替代** HTTPS（握手材料明文传输就全完了），两者是"通道安全 + 报文安全"两层，缺一不可。

### 9.5 手机号加密怎么查（盲索引）

**结论**：随机加密（每次密文不同）安全但无法等值查询；确定性加密可查但泄露频率信息。工程折中：**密文列 + 盲索引列**。

- 存储：手机号 AES-GCM 加密存 `phone_cipher`；另算 `HMAC(phone, index_key)` 存 `phone_index`；
- 查询：把查询手机号同样 HMAC 后查 `phone_index`，命中再解密；
- 要点：**盲索引密钥与加密密钥分开管理**（泄露影响面不同）；盲索引会泄露频率信息，属于接受的权衡；
- 范围/模糊查询是盲索引的盲区：前缀拆分列或密态检索都有额外泄露，做之前先想清楚值不值得。细节见 [应用层密码学实践与误用](crypto-practice-and-pitfalls.md)。

---

## 10. API 安全与服务间认证

### 10.1 签名协议设计（场景题骨架）

**结论**：自研签名协议的五要素——**身份标识 + 规范化拼串 + 签名算法 + 时间戳 + nonce**，缺一个就有一个对应的攻击面。

| 要素 | 防什么 | 缺失的后果 |
| --- | --- | --- |
| appid / 密钥（或密钥对） | 识别调用方 | 无法定位与吊销 |
| 规范化拼串（参数排序、编码规则） | 保证双方算的是同一个串 | 签名对不上或被绕过 |
| HMAC/RSA 签名覆盖 method/path/参数/关键头 | 报文被篡改 | 中间人改参数 |
| 时间戳（容忍窗口 ±5 分钟） | 长期重放 | 抓一条签名永久可用 |
| nonce（窗口内去重） | 窗口内重放 | 同一请求刷多次 |

**追问：为什么签名要覆盖 URL 和关键 header，不只是 body？**
只签 body 的话，攻击者改 path/query（换接口、改分页）或改头部不破坏签名；原则是"**参与语义判断的字段都进签名**"。

### 10.2 防重放

**结论**：时间戳与 nonce 单独用都有洞，**组合使用**才是完整方案：

- 只 timestamp：攻击者在 ±5 分钟窗口内重放依然有效；
- 只 nonce：存储无界，等于 DoS 自己；
- 组合：时间戳限制窗口（如 ±5 分钟）→ nonce 只需在 2×窗口 TTL 内去重（Redis `SETNX`，TTL 到期自动清）→ 存储有界且窗口内不可重放；
- 注意集群时钟同步（NTP），窗口别卡太紧。

### 10.3 API Key vs OAuth 2.0 vs mTLS

| 方案 | 凭证形态 | 强度 | 适用 |
| --- | --- | --- | --- |
| API Key | 静态字符串 | 弱~中：泄露即失控、无吊销粒度 | 低风险识别、计费统计 |
| OAuth 2.0（client_credentials） | 短效 token，可吊销可轮换 | 中~高 | 开放平台、服务间调用主流 |
| mTLS | 双向证书 | 高：通道级双向认证 | 金融、零信任内网、高价值 B2B |

补充：内部微服务常用短效 JWT（SPIFFE 一类工作负载身份）+ 服务网格自动 mTLS；**API Key 只该当"标识"，别当"认证"用**。

### 10.4 webhook 验签

**结论**：webhook 是"对方主动打你"，必须假设请求不一定是对方发的——验签 + 防重放 + 幂等三件套。

- 服务商在控制台发放密钥，请求头带签名与时间戳（如 GitHub 的 `X-Hub-Signature-256`、Stripe 的 `Stripe-Signature`）；
- 用 **raw body**（原始字节）验签——框架解析再序列化的字符串可能差一个转义就全错；
- HMAC 比较（见 7.4 恒定时间）+ 时间戳校验挡重放；
- 接收侧按事件 ID 幂等去重，因为重试机制必然造成重复投递。

### 10.5 限流与防刷的定位

**结论**：限流保护**可用性**，不是认证，更不是风控——它回答"请求太多怎么办"，回答不了"请求是不是人发的"。

- 防刷 = 认证强度（验证码、二次校验）+ 行为/设备风控（指纹、频次模型）+ 限流兜底；
- 限流防不住分布式慢速刷、防不住伪造设备，别把限流阈值调好就当安全做完了。细节见 [API 安全与开放平台](api-security-design.md)。

---

## 11. Spring Security 落地

### 11.1 过滤器链一句话

**结论**：Spring Security 是一条由 `FilterChainProxy` 调度的过滤器链（经 `DelegatingFilterProxy` 接入 Servlet 容器），**认证过滤器在前、授权过滤器在最后**——前面任何一环认证成功写入上下文，最后的 `AuthorizationFilter` 做访问决策。

- 顺序记忆骨架：上下文管理（`SecurityContextHolderFilter`）→ CSRF → Logout → 各认证方式（表单/OAuth2/JWT Bearer）→ 异常翻译（`ExceptionTranslationFilter`）→ 授权（`AuthorizationFilter`）；
- 多条链按 RequestMatcher 匹配，不同路径可以有完全不同的安全策略——这也是"路径匹配写错导致鉴权绕过"的常见来源；
- 机制走读见 [Spring Security 工程实践](spring-security-practice.md)。

### 11.2 SecurityContextHolder 原理

**结论**：当前用户的认证信息存在 **ThreadLocal**（`SecurityContextHolder` 的策略模式可换存储方式），请求结束清理；Web 场景由过滤器负责读写上下文（Security 6.x 默认 `DelegatingSecurityContextRepository`：RequestAttribute 优先、HttpSession 兜底）。

- 名字叫 Context，核心是 ThreadLocal——**跨线程就丢**：`@Async` 要配 `DelegatingSecurityContextAsyncTaskExecutor` 或 TaskDecorator 传递；
- 新版（5.7+/6.x）把"读仓储"拆成 `SecurityContextHolderFilter` + `SecurityContextRepository`，不再默认每请求写 session；
- WebFlux 没有 ThreadLocal，用 Reactor Context 传递。

### 11.3 @PreAuthorize 为什么会失效

**结论**：`@PreAuthorize` 是 AOP 代理实现的方法级授权，**所有 AOP 失效场景在安全上更致命**——因为失效的表现是"静默放行"而不是报错。

| 场景 | 原因 |
| --- | --- |
| 类内自调用 | `this` 绕过代理 |
| 方法非 public | 默认不拦截 |
| 类不是 Spring Bean | 没被代理 |
| 没开 `@EnableMethodSecurity` | 注解根本没被解析（Boot 3 写法；旧版为 `@EnableGlobalMethodSecurity`） |
| SpEL 写错（权限名拼错） | 判定不符合预期，需测试覆盖 |

代码评审应把"方法级授权注解 + 自调用"列为高危检查项，与 `@Transactional` 失效同源同治。

### 11.4 前后端分离的 CSRF 与 CORS

**结论**：前后端分离改变的是部署形态，不改变威胁模型——**只要还用 cookie 认证，CSRF 就还在**；`csrf().disable()` 只有在"完全不用 cookie 携带凭证"（纯 Authorization 头 Bearer）时才是安全的。

- 用 cookie（哪怕给 SPA 配的）→ 保留 CSRF 防护（如 `CookieCsrfTokenRepository` + 前端回传头），或至少 SameSite=Lax/Strict；
- CORS 是**浏览器遵守、服务器声明**的放松机制：非浏览器客户端（curl、服务端）根本不看 CORS——拿 CORS 当服务端防火墙是误解；
- 带 credentials 的跨域：`Access-Control-Allow-Origin` 不能是 `*`，必须显式列出源。

### 11.5 JWT 集成（resource server）

**结论**：标准姿势是 `spring-boot-starter-oauth2-resource-server`：`JwtDecoder` 校验签名与声明，`BearerTokenAuthenticationFilter` 从 Authorization 头取 token，认证结果进 `SecurityContextHolder`。

- 配置 `issuer-uri`（自动拉 JWKS）或显式 `jwk-set-uri`；公钥来自授权服务器，本服务只验签不发 token；
- 权限映射用 `JwtAuthenticationConverter`（claim → authorities）；
- 和 session 的取舍回到 3.1：无状态换来的吊销难题（黑名单/短 TTL）在这里同样要回答。

---

## 12. 工程踩坑与场景设计

### 12.1 登录态排查清单

| 现象 | 高频原因 |
| --- | --- |
| 反复要求登录 | cookie 没写上（Secure 却走了 HTTP、SameSite 挡了跨站回调、Domain 作用域错）；多节点 session 不共享；无粘性又无集中存储 |
| 一直 401 | 前端没带 Authorization 头；网关/代理吞了自定义头；JWT 过期或时钟偏差（clock skew）；验签密钥不一致 |
| 一直 403 | 路径匹配规则没覆盖（`/api/**` 漏了新前缀）；权限数据没刷新（缓存/session 里还是旧 authorities）；方法级注解 SpEL 错 |
| 登录后权限没变 | 权限打包进了 JWT/session 缓存，改库不刷新；前端菜单缓存 |
| 只有一端掉登录 | 并发登录策略生效（被踢）；用户版本号 +1 |
| 微服务间 401 | 内部 token 没透传；服务间时钟不同步导致 exp 校验失败 |

排查心法：先抓**报文**（浏览器 Network 面板看 Set-Cookie/Authorization 是否符合预期），再分层定位（浏览器 → 网关 → 应用 → 存储），最后才怀疑框架。

### 12.2 权限系统设计题答题骨架

问"设计一个权限系统"按六步走：

1. **需求澄清**：只有功能权限还是要数据权限？多租户吗？量级（角色数、用户数）？
2. **模型选择**：RBAC 五表打底；数据权限用规则表（本人/本部门/全部 + 自定义规则）；动态条件再引 ABAC 思想；
3. **校验分层**：网关粗校验 → 服务注解 → SQL 数据条件（见 6.5）；
4. **缓存与失效**：权限缓存 + 变更时精准失效（用户级/角色级），避免每请求查五表；
5. **管理面**：授权变更留痕（谁在什么时候把什么权限给了谁）、最小权限默认值、审批流；
6. **兜底**：默认拒绝、定期权限复核（回收僵尸权限）、越权自动化测试。

### 12.3 安全清单（代码评审 / 上线检查）

**代码评审检查项**：

- SQL 一律参数化；动态拼接处（排序字段、in 列表）单独标注；
- 用户输入进 HTML/日志/命令/模板的位置逐一确认编码策略；
- 接口有鉴权（网关规则或注解），对象级资源有归属校验；
- 密钥/凭证不进代码与日志；比较 MAC/token 用常量时间函数；
- 依赖版本无高危 CVE，新增依赖确认来源。

**上线前检查项**：

- 全站 HTTPS + HSTS；安全响应头（CSP、X-Content-Type-Options、X-Frame-Options 等）；
- 默认口令、调试端点、Swagger 裸奔、Actuator 暴露面全部收敛；
- 密钥来自 KMS/配置中心而非代码；日志不含密码/token/身份证全量；
- 会话与 token 的 TTL、并发登录策略、登出行为符合设计；
- 安全日志（登录失败、权限变更）有采集与告警。

---

## 13. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | Authentication vs Authorization | 认证答"你是谁"，授权答"你能做什么"；认证是授权的前置，认证通过≠有权访问 |
| 2 | 401 vs 403 | 401 未认证/凭证失效（响应带 WWW-Authenticate），403 已认证但拒绝 |
| 3 | Cookie-Session 一句话 | 浏览器 Cookie 存 session id、服务端存状态；id 要 CSPRNG 生成、足够熵（OWASP 下限 64 bit、工程基线 128 bit） |
| 4 | 会话固定怎么防 | 攻击者诱导受害者用已知 id 登录；登录成功后必须重新生成 session id |
| 5 | 分布式 Session 三方案 | 容器复制、粘性路由、集中存储（Redis，Spring Session，主流） |
| 6 | HttpOnly 与 SameSite 分工 | HttpOnly 防 XSS 读 cookie；SameSite 防 CSRF 跨站自动带 cookie，None 必须 Secure |
| 7 | Session vs JWT 核心差异 | 有状态可吊销、每请求查存储 vs 无状态难吊销、每请求验签 |
| 8 | JWT 三段结构 | Header.Payload.Signature（Base64URL）；签名≠加密，JWS 下 payload 人人可读 |
| 9 | JWT 为什么注销难 | 签发后服务端不保存收不回；三解法：短 TTL+refresh / 黑名单 jti / 用户版本号 |
| 10 | 双 token 怎么分工 | access 短命降泄露窗口；refresh 长命换发，rotation 下旧 refresh 重用即吊销整链 |
| 11 | token 存哪 | HttpOnly+Secure+SameSite cookie 优先；用 localStorage 必须以 CSP 严格补位 |
| 12 | alg 混淆怎么防 | header 的 alg 是攻击者可控输入；验证端白名单固定算法（RFC 8725） |
| 13 | OAuth 解决什么 | 不交密码的委托授权；是授权框架不是认证协议 |
| 14 | 授权码流程要点 | authorize 端拿 code（带 state 防 CSRF）→ 后端 code+client_secret 换 token |
| 15 | 授权码为什么最安全 | token 只在后端交换，code 一次性短时效，前端不碰 token |
| 16 | PKCE 是什么 | code_verifier/challenge 绑定"申请授权"与"兑换 token"，防授权码截获；现推荐所有客户端 |
| 17 | 四种 grant 现状 | 授权码（+PKCE）与 client_credentials 保留；implicit 不应再用、password 被 RFC 9700（2025-01）禁止 |
| 18 | id_token vs access_token | id_token 证"用户是谁"（aud=client）；access_token 证"能访问什么"（aud=资源服务器） |
| 19 | OAuth 与 JWT 的关系 | 不是二选一：OAuth 管"怎么发凭证"，JWT 是凭证的一种格式 |
| 20 | SSO 一句话原理 | 认证集中到 IdP，子系统凭票据/断言换本地会话；全局会话管总登录态 |
| 21 | CAS/SAML/OIDC 怎么选 | 内部系统 CAS；企业联邦/传统 ToB SAML；现代 Web/移动 OIDC |
| 22 | 单点登出为什么难 | 各域本地会话清不干净、登出通知不可靠；工程上靠短 TTL 本地会话兜底 |
| 23 | ACL/RBAC/ABAC 一句话 | 资源挂主体列表 / 用户-角色-权限静态映射 / 属性+策略动态判定 |
| 24 | RBAC 五表 | user、role、permission、user_role、role_permission |
| 25 | 水平 vs 垂直越权 | 同级看他人数据（IDOR）vs 低权用高权功能；防：归属校验+统一鉴权层 |
| 26 | 权限校验放哪几层 | 网关粗粒度 + 服务注解细粒度 + SQL 数据条件；前端隐藏只是 UX |
| 27 | 为什么不能 MD5 存密码 | 快哈希可被 GPU 高速撞库；密码要用 Argon2id 这类慢哈希，加盐也不改速度 |
| 28 | 密码存储首选 | OWASP 当前首选 Argon2id（RFC 9106）；bcrypt 仍可用；禁 MD5/SHA+盐 |
| 29 | 盐 vs pepper | 盐每用户随机随库存（防预计算）；pepper 全局秘密放 KMS（防 DB 泄露后爆破） |
| 30 | XSS vs CSRF 分工 | XSS 防站内恶意代码（转义/CSP）；CSRF 防站外伪造请求（SameSite/token/Origin） |
| 31 | SSRF 是什么怎么防 | 服务端被诱导请求内网（元数据 169.254.169.254）；白名单、禁内网段、禁重定向、IMDSv2 |
| 32 | 签名/MAC/哈希 三分 | 哈希无密钥；MAC 共享密钥不能向第三方证明来源；签名公私钥可验证、可不可否认 |
| 33 | ECB 与 GCM nonce | ECB 相同明文块出相同密文块（禁用）；GCM 同 key 下 nonce 重用可被伪造（绝不允许） |
| 34 | 有 HTTPS 为什么还要签名 | HTTPS 管传输通道；签名管报文——通道终结后、内网链路、重放都不在 HTTPS 管辖内 |
| 35 | 手机号加密怎么查 | 随机加密无法等值查询；加一列盲索引（HMAC(phone, key)）专查等值，索引密钥与加密密钥分开 |
| 36 | 签名协议五要素 | 身份标识 + 规范化拼串 + HMAC/RSA 签名 + 时间戳窗口 + nonce 去重 |
| 37 | 防重放怎么做 | 时间戳窗口（如 ±5min）+ nonce 在窗口内去重（Redis SETNX，TTL ≥ 2×窗口） |
| 38 | API Key / OAuth2 / mTLS | 低风险识别用 API Key；开放平台用 OAuth2 client_credentials；强互信/金融用 mTLS |
| 39 | Spring Security 一句话 | 一条 FilterChainProxy 过滤器链：认证在前，AuthorizationFilter 在最后做决策 |
| 40 | @PreAuthorize 为什么失效 | 它是 AOP：自调用、非 public、非 Bean、没开 @EnableMethodSecurity 都会静默放行 |

---

## 14. 面试答题模板与反问

### 14.1 万能结构：背景 → 方案 → 权衡 → 结果

问"你做过哪些安全相关的工作"：

> **背景**：安全测评发现我们开放 API 存在重放风险，同一签名请求可以反复提交。
> **排查**：原协议只有 HMAC 签名，没有时间戳和 nonce；且签名只覆盖 body，改 URL 参数不破坏签名。
> **方案**：签名覆盖 method/path/query/关键头/body 摘要；加时间戳 ±5 分钟窗口与 nonce 去重（Redis SETNX，TTL 10 分钟）；密钥迁入 KMS 并按 appid 隔离。
> **权衡**：没有上 mTLS——开放平台对接方水平参差，签名方案对客户端要求最低；窗口放宽到运维时钟同步能力之内。
> **结果**：重放类告警归零；沉淀了《开放平台接入规范》，新接入方评审直接对照五要素清单。

### 14.2 场景设计题模板

设计题（签名协议、权限系统、登录体系）先回答三个问题再展开：

1. **信任从哪来**：凭证怎么签发、怎么验证、信任根在哪；
2. **每条攻击路径谁挡**：篡改（签名）、重放（timestamp+nonce）、泄露（TTL/存储）、伪造（算法与密钥管理）；
3. **失效怎么办**：吊销路径、密钥轮换、泄露后的应急止损。

能主动说出"这条方案防不了什么"，比堆功能更加分。

### 14.3 不会答时怎么办

- 别编具体参数：不确定 Argon2 参数就说"首选 Argon2id，参数按 OWASP 当前建议和硬件水平调"；
- 拉回相邻领域："JWT 吊销和缓存失效是同一类问题——实时性与最终一致性的折中"；
- 承认边界："协议细节记得不全，但设计时我会对照 RFC 9700 的检查清单逐项过。"

面试官更怕"张口就来"，不怕"知道边界"。

### 14.4 可以反问的问题

- 你们的登录态用 session 还是 JWT？App/小程序/Web 多端怎么统一凭证？
- 权限模型是自研 RBAC 还是接 IAM？数据权限怎么落的？
- 密钥和证书怎么管理（KMS？轮换策略？），有没有泄露应急预案？
- 有没有安全评审流程和越权自动化测试？

这些问题能自然把话题引向你熟悉的工程实践，也表明你把安全当工程问题而不是合规任务。

---

## 15. 参考资料

RFC 清单（datatracker.ietf.org/doc/html/ 下按编号直达）：

- RFC 6749 —— OAuth 2.0 授权框架：<https://datatracker.ietf.org/doc/html/rfc6749>
- RFC 6750 —— Bearer Token 使用规范：<https://datatracker.ietf.org/doc/html/rfc6750>
- RFC 7519 —— JWT（JSON Web Token）：<https://datatracker.ietf.org/doc/html/rfc7519>
- RFC 7636 —— PKCE 授权码交换扩展：<https://datatracker.ietf.org/doc/html/rfc7636>
- RFC 8725 —— JOSE/JWT 算法使用最佳实践（alg 混淆防御）：<https://datatracker.ietf.org/doc/html/rfc8725>
- RFC 9106 —— Argon2 内存困难哈希：<https://datatracker.ietf.org/doc/html/rfc9106>
- RFC 9449 —— DPoP 发送者约束令牌：<https://datatracker.ietf.org/doc/html/rfc9449>
- RFC 9700 —— OAuth 2.0 安全最佳实践（2025-01，废弃 implicit/password grant）：<https://datatracker.ietf.org/doc/html/rfc9700>
- RFC 6238 —— TOTP 时间型一次性密码：<https://datatracker.ietf.org/doc/html/rfc6238>

OWASP：

- OWASP Top 10（基线 2025 版）：<https://top10.owasp.org/>
- Cheat Sheet 系列：Authentication、Password Storage、Session Management、CSRF Prevention、XSS Prevention、SQL Injection Prevention、SSRF Prevention、Secrets Management：<https://cheatsheetseries.owasp.org/>
- OWASP ASVS（应用安全验证标准）

Spring Security 官方文档：

- Spring Security Reference：<https://docs.spring.io/spring-security/reference/>
- 架构篇（过滤器链与 SecurityContextHolder）：<https://docs.spring.io/spring-security/reference/servlet/architecture.html>
- OAuth2 Resource Server：<https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html>

其他：

- 《白帽子讲 Web 安全》吴翰清 —— 攻击视角的整体地图
- PortSwigger Web Security Academy：<https://portswigger.net/web-security>（XSS/CSRF/SSRF/越权实战实验）
- OpenID Connect Core 1.0：<https://openid.net/specs/openid-connect-core-1_0.html>

---

## 附：一页速记

**地基层**
1. 标识 → 认证 → 授权 → 审计；认证答"你是谁"，授权答"你能做什么"。
2. 401 未认证（带 WWW-Authenticate），403 已认证但拒绝；防枚举可用 404 掩盖。
3. MFA 三因子：知识/持有/生物特征，两类以上才算多因子。

**会话层**
4. Cookie-Session：票在用户手里，账本在服务端；session id 必须 CSPRNG + 足够熵（OWASP 下限 64 bit、工程基线 128 bit）。
5. 会话固定防御 = 登录后重生成 id；并发登录控制 = 服务端"用户→会话"映射。
6. 分布式 Session：复制、粘性、集中存储（Redis 主流）。
7. HttpOnly 防 XSS 偷 cookie，SameSite 防 CSRF 自动带 cookie，二者分工不互替。

**JWT 层**
8. JWT = Header.Payload.Signature，签名≠加密；验证端算法白名单，绝不信 header 的 alg（RFC 8725）。
9. 注销难三解法：短 TTL + refresh / 黑名单 jti / 用户版本号；黑名单只记异常、保留无状态主路径。
10. 双 token：access 短命打 API，refresh 长命管换发与吊销；rotation + 重用检测防 refresh 泄露。
11. 存储：HttpOnly+Secure+SameSite cookie 优先；有 XSS 时前端存储没有绝对安全，防 XSS 是根。

**OAuth/OIDC 层**
12. OAuth 是授权框架不是认证协议；授权码前端只碰 code，token 在后端换——这是它最安全的根源。
13. PKCE 用 verifier/challenge 绑定授权与兑换，所有客户端都该配；RFC 9700 废弃 implicit/password。
14. id_token 证身份（aud=client），access_token 证权限（aud=资源服务器），不能混用。
15. OAuth 2.1 截至 2026 仍是 draft；OAuth 与 JWT 是组合关系不是二选一。

**SSO 层**
16. SSO = IdP 管全局会话，子系统凭票据建本地会话；票据一次，本地会话独立存活。
17. CAS 内部、SAML 联邦、OIDC 现代 Web/移动；单点登出难在通知不可靠 + cookie 清不掉，短 TTL 兜底。
18. 扫码登录 = 授权码的跨设备变体，手机 App 是已认证的授权端。

**权限层**
19. RBAC 五表（user/role/permission/两张关联表）打底，数据权限规则化，复杂条件借 ABAC。
20. 水平越权（IDOR）靠归属校验堵，垂直越权靠统一鉴权层堵；前端隐藏只是 UX。
21. 校验纵深：网关粗 → 注解细 → SQL 数据条件；OWASP API 第一名就是 BOLA。

**密码层**
22. 快哈希不能存密码；盐防预计算、pepper 防 DB 泄露；首选 Argon2id，bcrypt 可用，恒定时间比较防时序侧信道。
23. 重置链接 = 一次性高权限 token：哈希存储、短时效、重置后全端下线、响应防枚举。
24. TOTP 共享秘密防钓鱼有限；passkey 公钥挑战签名绑定 origin，是无密码的方向。

**攻击防御层**
25. XSS 防站内代码（转义/CSP），CSRF 防站外请求（SameSite/token）；XSS 得手后 CSRF 防御也会破，防 XSS 是根。
26. OWASP Top 10 引用 2025 基线（供应链升至 A03、SSRF 并入 A01、XXE 归入 A02）；A01 越权连年第一，因为"每个接口都要写对"没有一次性修复。
27. 注入家族共同根因"数据当代码执行"，共同解法"结构化 API 替代拼接"；SSRF 白名单 + 禁内网 + IMDSv2；供应链靠 lockfile + 审计 + SBOM。

**密码学层**
28. 哈希/MAC/签名按密钥与信任模型分：无密钥 / 共享密钥 / 公私钥可仲裁。
29. 禁 ECB；AES-GCM 同 key 下 nonce 绝不能重用（计数器式生成）。
30. HTTPS 管通道，签名管报文：通道终结后、内网明文、重放都不在 HTTPS 管辖；两层缺一不可。
31. 手机号加密查询 = 密文列 + HMAC 盲索引列，索引密钥与加密密钥分开；范围查询是盲区。

**API 安全层**
32. 签名协议五要素：标识 + 拼串 + 签名 + 时间戳 + nonce；防重放 = 窗口 + 窗口内去重（SETNX，TTL ≥ 2×窗口）。
33. API Key 当标识不当认证；开放平台 OAuth2 client_credentials；金融互信 mTLS；webhook 验签用 raw body + 时间戳 + 幂等。
34. 限流保可用性不保安全；防刷 = 认证强度 + 风控 + 限流兜底。

**Spring Security 层**
35. 一条过滤器链：上下文 → CSRF → 认证 → 异常翻译 → 授权（最后）；多条链按路径匹配。
36. SecurityContextHolder 是 ThreadLocal，跨线程要显式传递；@PreAuthorize 失效 = AOP 失效家族，表现是静默放行。
37. csrf().disable() 只在纯 Bearer 头认证时安全；CORS 是浏览器的机制，不是服务端防火墙。

**一句话**
> 认证授权与安全的所有面试题，最终都指向同一个判断：**你能不能讲清楚"信任从哪里签发、怎么传递、存在哪里、怎么失效"——每一环的代价是什么，攻击者的每条路径分别被什么挡住。安全不是"加了什么"，而是"清点过每一层防了什么、没防什么"。**
