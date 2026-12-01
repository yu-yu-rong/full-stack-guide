# OAuth 2.0 / 2.1 与 OIDC：授权协议全景

> 一句话概括：OAuth 回答的问题是「我能不能代表用户去访问他的资源」而不是「这个用户是谁」——
> 授权码中转、PKCE、refresh token rotation、id_token，全部是在回答这句话在不同客户端形态下的安全问题；本文把协议全景、规范锚点与攻击面讲到能直接落地。

预计阅读时间：大约 65 分钟

所属主题：[认证授权与安全常见面试题总结](summary.md)

本文以 RFC 6749/6750（2012-10）、PKCE（RFC 7636，2015-09）、RFC 9700《Best Current Practice for OAuth 2.0 Security》（BCP 240，2025-01）、OIDC Core 1.0（errata set 2，2023-12）、DPoP（RFC 9449，2023-09）为基线。**OAuth 2.1 截至 2026 年 11 月仍是 Internet-Draft**（draft-ietf-oauth-v2-1-17，2026-10-31，尚未成为 RFC；OAuth WG 里程碑显示 2026-12 提交 IESG），引用其条款时以草案章节编号为准。规范锚点统一用「RFC 编号 + 章节」标注；协议流程与登录态的底层 HTTP 语义（Cookie/Bearer/401）见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)，CSRF 与开放重定向的通用原理见 [同源策略、CORS 与常见网络攻击](../network/cors-and-web-network-security.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、4.1、6.1、6.3、10 | 四个角色、授权码两跳、grant 怎么选、id_token 与 access_token 的区别 |
| 中级（1~3 年） | 全部，重点 3、5、6.2~6.4、7 | PKCE 机制、refresh token rotation、id_token 校验清单、安全错误清单 |
| 高级（3 年+） | 3.3、4.2、7、8、10 | 攻击面（授权码注入/mix-up）、废弃条款出处、DPoP/PAR、OAuth 2.1 合并逻辑 |
| 选型/架构 | 2.3、6.1、9、附 | client secret 的存放边界、要不要上 OIDC、自建 IdP vs 托管 vs 开放平台 |

目录：

1. OAuth 解决什么问题：委托授权，不是认证
2. 授权码模式：两跳流程与 code 中转的理由
3. PKCE：给授权码上一把单次锁
4. 四种主流 grant 对比与两种废弃
5. Refresh token：rotation 与 reuse detection
6. OIDC：在 OAuth 之上补认证层
7. 安全错误清单：协议审计的正确姿势
8. 前沿与演进：DPoP、PAR 与 OAuth 2.1
9. 选型：自建 IdP、托管 IdP 与开放平台对接
10. 高频追问集
11. 参考资料

---

## 1. OAuth 解决什么问题：委托授权，不是认证

### 1.1 从「交出密码」到「委托授权」

设想一个典型场景：一个照片打印服务要读取你存在云相册里的照片。没有 OAuth 的年代，做法是「把相册账号密码交给打印服务，由它替你登录」。这条路有四个绕不过去的坑：

| 问题 | 具体表现 |
| --- | --- |
| 凭证泄露面 | 第三方拿到了你的原始密码，密码一旦泄露无法区分「用户本人」还是「打印服务」 |
| 无法限定范围 | 拿到密码等于拿到全部权限：改密码、删相册、看账单，全都可以 |
| 无法单独撤销 | 想收回授权只能改密码，改密码导致所有第三方全部失效 |
| 兜底信任 | 服务方以你的身份行事，审计日志里全是「你本人」，无法追责 |

**结论**：OAuth 2.0（RFC 6749，2012）解决的是**委托授权（delegated authorization）**——资源所有者在不交出凭证的前提下，允许客户端在**限定范围（scope）、限定时效**内访问受保护资源。授权可以按 scope 收窄、按 token 过期收窄、按客户端单独撤销，四个坑全部有解。

### 1.2 四个角色速查

RFC 6749 §1.1 定义的四个角色，所有流程图都围绕它们展开：

| 角色 | 是谁 | 类比 |
| --- | --- | --- |
| Resource Owner（资源所有者） | 最终用户（或系统），能授权访问受保护资源 | 你本人 |
| Client（客户端） | 请求访问资源的第三方应用 | 照片打印服务 |
| Authorization Server（AS，授权服务器） | 认证资源所有者、签发 token | 云相册的授权中心 |
| Resource Server（RS，资源服务器） | 持有受保护资源、校验 access token | 云相册的 API 服务 |

Client 依能否保密凭证分为两类，后面所有安全要求的分叉都源于这条线：

| 客户端类型 | 判定 | 例子 |
| --- | --- | --- |
| 机密客户端（confidential） | 能安全保管 client secret 或私钥（后端服务） | 服务端 Web 应用 |
| 公共客户端（public） | 无法保密凭证——代码与资产全在用户手里 | SPA、原生 App、CLI |

**边界与代价**：「机密」是能力判定不是身份判定。托管 IdP（Auth0 等）在客户端注册时让你声明类型；声明成 public 却把 secret 打进前端包，等于自欺欺人——**前端没有秘密**（见 2.3）。

### 1.3 「授权」≠「认证」：OAuth 2.0 本身不是认证协议（高频认知题）

**结论**：OAuth 2.0 只回答「这个客户端被允许做什么」，不回答「这个用户是谁」。把 access token 当登录态（认证）用，是 OAuth 生态里最普遍的误用，也是 OIDC 诞生的直接原因。

**机制**——为什么 access token 不能当认证用：

1. **没有受众绑定到客户端**：access token 的受众是资源服务器，不是客户端。客户端拿到 token 后，「我是谁」这个断言根本不在 token 里（opaque token 完全没有；JWT 也只是 scope 和 sub 的组合，且 `aud` 校验语义错位）。
2. **RS 独享校验路径**：只有资源服务器知道怎么校验 token（introspection 或共享密钥）。客户端若想用它当认证，等于要 RS 的校验能力，绕开了 AS。
3. **每次授权结果可能不同**：同一用户两次授权可能拿到不同的 sub（某些 AS 按客户端生成 pairwise sub），客户端无法据此建立稳定的账户关联。
4. **历史上还有安全漏洞**：直接把「授权成功」当「登录成功」曾催生代填攻击（attacker 用自己的授权码/凭证登录受害者会话）——OIDC 用 `nonce` 明确修复这一点（见 6.2）。

**边界与代价**：OAuth 2.0 的确定义了「隐式地宣称了一个用户存在」（授权需要用户在场），但「存在」不等于「身份被验证并可断言」。RFC 6749 明确说认证不在其范围内；认证问题的标准答案是 OIDC（见第 6 章）——它给 OAuth 加了一层签名的、受众正确的、防重放的**身份断言（id_token）**。会话管理与认证的基础概念见 [认证基础与会话](auth-basics-and-session.md)。

**追问：access token 和「登录」是什么关系？** 期望答案：授权成功往往伴随认证发生（AS 先认证了用户），但「伴随发生」不是「协议保证」。客户端自己的登录态应该由客户端会话（Cookie/session）或 OIDC id_token 建立，access token 只用于调 API。

---

## 2. 授权码模式：两跳流程与 code 中转的理由

### 2.1 完整时序：两跳分离

授权码模式（RFC 6749 §4.1）是唯一被现代 OAuth（2.1 + RFC 9700）推荐给「用户在场」场景的模式。它的核心设计是把整个流程拆成**两跳**：第一跳（front-channel，浏览器重定向）只传一次性授权码，第二跳（back-channel，服务端直连）才传凭证与换回 token。

```mermaid
sequenceDiagram
    participant U as 资源所有者（用户 + 浏览器）
    participant C as 客户端（client.example.com）
    participant AS as 授权服务器（auth.example.com）
    participant RS as 资源服务器（api.example.com）

    U->>C: 访问「用 XX 登录」
    Note over C: 生成 state（CSRF 防护）、code_challenge（PKCE，见第 3 章）
    C->>U: 302 → AS 的 /authorize<br/>client_id、redirect_uri、scope、state、code_challenge
    U->>AS: GET /authorize（登录 + 同意授权）
    Note over U,AS: 【第一跳：front-channel，浏览器可见】
    AS->>U: 302 回 redirect_uri?code=xyz&state=原样回传
    C->>C: 校验 state 与发起时保存的值一致
    C->>AS: POST /token：code + client_secret + redirect_uri + code_verifier
    Note over C,AS: 【第二跳：back-channel，服务端直连，浏览器不可见】
    AS-->>C: access_token（+ refresh_token；OIDC 场景还有 id_token）
    C->>RS: GET /api + Authorization: Bearer（401 流程见 HTTP 语义专题）
    RS-->>C: 受保护资源
```

规范细节：`code` 必须一次性使用、短时效（RFC 6749 §4.1.2：MUST 一次性；10 分钟以内为 RECOMMENDED）；token 请求中的 `redirect_uri` 必须与授权请求的值一致（RFC 6749 §4.1.3：授权请求带了就 REQUIRED；OAuth 2.1 草案 §10.2 进一步收紧该要求）；机密客户端在 token 端点用 `client_secret_basic`/`client_secret_post`/`private_key_jwt`/mTLS（RFC 8705）之一完成客户端认证。

### 2.2 为什么要 code 中转：front-channel 是不可信通道

**结论**：授权码的唯一使命，是让 access token 的传输从「浏览器可见的 front-channel」挪到「服务端直连的 back-channel」。删掉这一步（implicit 模式），token 就暴露在地址栏、历史记录与日志里。

**机制**——front-channel 上任何值都会经历的暴露面：

| 暴露面 | 说明 |
| --- | --- |
| 浏览器地址栏 | 重定向 URL 直接可见、可被用户复制分享 |
| 浏览器历史记录 | `?code=xyz` 这类 query 参数整条入库（RFC 9700 §4.3.1 列为泄露向量） |
| HTTP Referrer | 页面上的外链会把带 query 的 URL 带走 |
| 中间日志 | 代理、网关、APM、CDN 普遍记录完整 URL |

所以规范要求 **access token 绝不进 URL**：RFC 9700 §4.3.2「Clients MUST NOT pass access tokens in a URI query parameter」（连 RFC 6750 §2.3 里「可以把 token 放 query」的旧选项也一并禁止）。授权码本身也会经过 front-channel，但它是**一次性的、短时效的、且（在 PKCE 下）与客户端持有的 verifier 绑定**——即使泄露，单凭 code 换不出 token（见第 3 章）。

**追问：code 中转不是多了一次跳转吗，为什么不直接在授权响应里给 token？** 期望答案：直接给 token（implicit）意味着长期凭证走最不可信的通道；中转一次的成本极低，收益是「泄露物从长效 token 变成一个几分钟、一次性的、还锁了 PKCE 的码」。RFC 9700 §2.1.2 因此把 implicit 列为 SHOULD NOT（见 4.2）。

### 2.3 client secret 的存放边界：前端没有秘密

**结论**：任何出现在浏览器/移动端资产里的东西都不能算秘密。client secret 的存放边界就是「服务端」，越界的使用方式不是「加强」而是「作废」。

| 客户端形态 | secret 怎么放 | 正确姿势 |
| --- | --- | --- |
| 服务端 Web 应用 | 服务端配置/密钥管理，绝不发给前端 | 授权码模式 + secret + PKCE（2.1 推荐） |
| SPA | **无 secret**，按 public client 处理 | 授权码 + PKCE +（按 RFC 10017 的 BFF 建议优先考虑后端持有 token） |
| 原生 App | **无 secret**，按 public client 处理 | 授权码 + PKCE + RFC 8252 的 loopback/自定义 scheme 回调 |
| 服务间调用 | secret 或私钥，双向 TLS 更佳 | client_credentials（见 4.1） |

**边界与代价**：「secret 前端打包」的流行做法（某些老 SDK 示例）破坏的是**客户端认证**这一层：任何拿到包的人都能以该客户端名义调 token 端点。OAuth 2.1 的回应不是「给前端发个更安全的 secret」，而是**要求所有客户端用 PKCE，并让 secret 的价值对 public client 归零**——这比「藏好 secret」的思路更诚实（见 3.3）。SPA 与原生 App 里 token 本身怎么存，见 [JWT 深度解析](jwt-deep-dive.md) 与 [API 安全设计](api-security-design.md)。

**追问：为什么说「前端没有秘密」是判断客户端类型的第一原则？** 期望答案：机密/公共的判定标准是「能否安全保管凭证」。Web 资产（JS 包）和 App 资产（反编译可得）都在用户手里，天然不满足；只有服务端环境满足。把 public client 伪装成 confidential client 不会更安全，只会让 secret 形同虚设。

---

## 3. PKCE：给授权码上一把单次锁

### 3.1 机制：code_verifier 与 code_challenge 的绑定校验

PKCE（Proof Key for Code Exchange，RFC 7636，2015-09）为每次授权请求生成一个一次性密钥对，把「换 token 的资格」绑定到发起授权的那份客户端代码上：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant B as 用户浏览器
    participant AS as 授权服务器

    Note over C: 生成 code_verifier<br/>（43~128 位随机串，RFC 7636 §4.1）<br/>code_challenge = BASE64URL(SHA256(verifier))
    C->>B: /authorize?code_challenge=xxx&code_challenge_method=S256
    B->>AS: 授权请求（用户登录并同意）
    AS->>AS: 把 code 与收到的 code_challenge 绑定存档
    AS-->>B: 302 回调 ?code=xyz（可能被恶意 App 抢先注册 scheme 截获）
    C->>AS: POST /token：code + code_verifier（原始串）
    AS->>AS: 校验 BASE64URL(SHA256(code_verifier)) == 存档的 code_challenge
    AS-->>C: access_token
    Note over AS: 攻击者手里只有 code，没有 verifier，换不出 token
```

要点：`S256` 表示 `code_challenge = BASE64URL-ENCODE(SHA256(ASCII(code_verifier)))`（RFC 7636 §4.2）；客户端**能支持 S256 就必须用 S256**（S256 是服务器端 MTI 算法），`plain` 只为兼容保留且不应使用——否则 verifier 直接出现在授权请求里，等于没锁。RFC 9700 §2.1.1 的口径：「clients SHOULD use PKCE code challenge methods that do not expose the PKCE verifier in the authorization request. Currently, S256 is the only such method.」

### 3.2 解决什么：授权码拦截

PKCE 最初的威胁模型（RFC 7636 副标题就是 "by OAuth Public Clients"）是**授权码拦截**：原生 App 用自定义 scheme（`myapp://callback`）或 loopback 端口接收授权响应，恶意 App 可以抢先注册同一个 scheme、监听同一个端口，把合法 App 的 `code` 截走——没有 PKCE 时，截走 code 就能换 token。loopback 重定向本身允许任意端口（RFC 8252 §7.3），这是为了适配临时端口，也放大了抢接面。S256 哈希让「授权请求可见 challenge」不泄露 verifier：verifier 从未离开发起方。

**边界与代价**：PKCE 防的是「只有 code」的攻击者；若攻击者能**篡改授权请求中的 `code_challenge`**（把自己的 challenge 塞进去），防御可被绕过（RFC 9700 §4.5.4 明确列出该限制）。另外 PKCE 不能防「整个回调 URL 连 code 带 state 一起被劫持后的会话注入」——那需要一次性 code + 校验（见 7.3）。

### 3.3 版本归属：RFC 9700 的 MUST 与 OAuth 2.1 的全员必选

PKCE 的强制性在两个文件里的口径不同，面试常在这里挖坑：

| 文件 | 对公共客户端 | 对机密客户端 |
| --- | --- | --- |
| RFC 9700（BCP，2025-01） | **MUST use PKCE**（§2.1.1） | use PKCE **RECOMMENDED**；OIDC 机密客户端可用 `nonce` 替代（需附加防护，§4.5.3.2） |
| OAuth 2.1 草案（-17，仍是 draft） | **必须** | **必须**（§1.8：PKCE 这类「2.0 核心之外的能力」在 2.1 中为必选） |

配套的服务端义务（RFC 9700 §2.1.1 / §4.8.2）：AS **MUST 支持 PKCE**；授权请求带了合法 `code_challenge` 就**必须**在 token 端点强制校验 `code_verifier`；授权请求没带 challenge 而 token 请求带 verifier 的**必须拒绝**（防降级）；AS 必须提供 PKCE 支持的探测方式（推荐在 RFC 8414 元数据里发布 `code_challenge_methods_supported`）。

**实践**：无论规范强弱，工程上「全客户端无脑 PKCE」是零成本高收益的选择——机密客户端加 PKCE 还白得一层 CSRF 防护（RFC 9700 §4.7.1：确认 AS 支持 PKCE 后，可依赖 PKCE 提供的 CSRF 保护，否则必须用 `state`）。降级到 `plain`、challenge 用固定值都是审计红牌（§2.1.1：challenge/nonce MUST 是事务级且安全绑定到发起会话）。

**追问：机密客户端有 client secret 了，为什么 OAuth 2.1 还要求 PKCE？** 期望答案：secret 保护的是「客户端身份」，PKCE 保护的是「这次授权交换」——授权码在浏览器里传播，secret 只在服务端；secret 挡不住授权码拦截/注入，PKCE 挡得住。两者正交，叠加才完整。

---

## 4. 四种主流 grant 对比与两种废弃

### 4.1 对比表

RFC 6749 原生定义了四种 grant（authorization_code §4.1、implicit §4.2、password §4.3、client_credentials §4.4），外加 refresh_token（§6）；device_code 由 RFC 8628（2019-08）补充。按「现代可用」口径整理：

| Grant | 前置条件 | 产物 | 典型场景 | 规范锚点 |
| --- | --- | --- | --- | --- |
| authorization_code（+PKCE） | 用户在场；机密客户端另有 client secret/私钥 | access_token + refresh_token（OIDC 下还有 id_token） | Web 登录、App 登录、第三方授权——用户在场的默认答案 | RFC 6749 §4.1 + RFC 7636 |
| client_credentials | 仅客户端自身身份，**无用户参与** | access_token（**不含 refresh_token**，RFC 6749 §4.4.3：SHOULD NOT include） | 服务间调用、定时任务、K8s 中间件——M2M 默认答案 | RFC 6749 §4.4 |
| refresh_token | 客户端此前获得过授权 | 新 access_token（常伴随 rotation，见第 5 章） | 长会话续期、离线访问（offline_access） | RFC 6749 §6 |
| device_code | 输入受限设备 + 用户在**另一台设备**上完成登录 | access_token（+ refresh_token） | 智能电视、打印机、IoT、CLI（`gh auth login` 即此模式） | RFC 8628（grant type：`urn:ietf:params:oauth:grant-type:device_code`） |

device_code 流程要点（RFC 8628 §3.1–3.5）：客户端调 **device authorization endpoint** 拿 `device_code`、`user_code`、`verification_uri`（与 `verification_uri_complete`）、`expires_in`、`interval`；提示用户在手机/电脑上打开链接输入 `user_code`；客户端按 `interval` 轮询 token 端点，未批准时收到 `authorization_pending`，过快时收到 `slow_down`（轮询间隔要按其指示加大），其余错误码 `access_denied`、`expired_token`。

```mermaid
sequenceDiagram
    participant D as 设备（电视/CLI）
    participant AS as 授权服务器
    participant U as 用户 + 第二设备（手机）

    D->>AS: POST /device_authorization（client_id + scope）
    AS-->>D: device_code、user_code、verification_uri、interval
    D->>U: 屏幕显示「去 tv.example.com/code 输入 ABCD-1234」
    U->>AS: 在手机上登录并输入 user_code、同意
    loop 按 interval 轮询（收到 slow_down 则加大间隔）
        D->>AS: POST /token（grant_type=device_code + device_code）
        AS-->>D: authorization_pending → … → access_token + refresh_token
    end
```

### 4.2 implicit 与 password grant 的废弃历程

**结论**：两种 grant 已在 RFC 9700（BCP 240，2025-01）里被明确叫停，并在 OAuth 2.1 草案中直接不再定义（§1.8、§10.1）。两者的共同病灶是**把凭证放进用户可见的 front-channel**。

| Grant | 现行规范口径 | 出处 | 为什么死 |
| --- | --- | --- | --- |
| implicit（`response_type=token`） | **SHOULD NOT** 使用，除非授权响应中的 token 注入与泄露向量均已缓解；应改用 `code` 或 `code id_token` | RFC 9700 §2.1.2（细节 §4.1.3、§4.6） | access token 经 URL fragment 回传：进浏览器历史、Referrer、日志；token 注入无法检测（无 at_hash 绑定）；无法发 refresh token |
| password（ROPC） | **MUST NOT** 使用 | RFC 9700 §2.4 | 客户端直接摸到用户密码——回到了 OAuth 要消灭的「交出密码」模式；不支持 2FA/MFA 与多步认证 |

**机制**：implicit 的设计初衷是「SPA 没有 back-channel，只能 front-channel 拿 token」。这个前提已被 PKCE + 授权码模式瓦解——SPA 完全可以走授权码 + PKCE（没有 secret 也行，见 2.3）。ROPC 的「内部系统图省事」需求则由 client_credentials（服务间）与 OIDC 的资源所有者密码流替代方案（自家 IdP + 标准登录页）覆盖。

**边界与代价**：注意条款强度的差异——implicit 是 SHOULD NOT（2025 年的 BCP 措辞，因为存在极少数缓解到位的场景），password 是 MUST NOT；但 OAuth 2.1 对两者一刀切「不再定义」。存量系统里还在用这两种 grant 的对接并不少见（一些老框架/老 SDK 默认走 implicit 风格、大量遗留系统用 password grant 做「快速登录」），迁移的第一步都是改成授权码 + PKCE。2026-08 发布的 RFC 10017《OAuth 2.0 for Browser-Based Applications》进一步给浏览器内应用收敛了 token 存放与流向的推荐（BFF 优先）。

**追问：RFC 9700 说 implicit 是 SHOULD NOT，那到底还能不能用？** 期望答案：条款原文是「除非授权响应中的 token 注入被防止且泄露向量被缓解」；实践中「缓解到位」几乎无法举证（历史记录/Referrer/日志都不可控），所以工程答案就是不用。答出「SHOULD NOT 与 MUST NOT 的强度差异 + OAuth 2.1 已删除」是加分项。

### 4.3 client_credentials 的三个注意点

1. **没有用户上下文**：token 权限来自客户端注册时授予的范围，不能冒充用户；需要「代表用户」的服务间调用要研究 token exchange（RFC 8693）或委托机制，而不是硬塞用户凭证。
2. **没有 refresh token**（RFC 6749 §4.4.3）：token 到期重新拿即可，反正不需要用户在场。
3. **scope 要收紧**：用 RFC 8707 的 `resource` 参数声明目标资源，避免「一把万能 token 打所有下游」。

---

## 5. Refresh token：rotation 与 reuse detection

### 5.1 机制

**结论**：refresh token 是长效凭证，等于「可换 token 的钥匙」，其保护级别必须高于 access token。RFC 9700 的方案是二选一：**sender-constrained（绑定持有者）或 rotation（一次一换）**，公共客户端是 MUST 级。

规范原文要点（RFC 9700 §2.2.2 + §4.14.2）：

> 「Refresh tokens for public clients MUST be sender-constrained or use refresh token rotation as described in Section 4.14.」
>
> rotation：AS 每次刷新响应都签发**新的 refresh token**，旧的作废，但保留新旧 token 的关联关系。若泄露的 token 被攻击者与合法客户端先后使用，必有一方提交了已作废的旧 token，AS 即可知晓泄露发生，并**吊销当前活跃的 refresh token**——攻击被阻断，代价是合法客户端重新走一遍授权。

sender-constrained 的实现即 mTLS（RFC 8705）或 DPoP（RFC 9449，见 8.1）——把 token 绑定到客户端持有的密钥，捡到 token 也没法用。

### 5.2 公共 vs 机密客户端差异

| 维度 | 公共客户端（SPA/App） | 机密客户端（服务端） |
| --- | --- | --- |
| 规范要求 | sender-constrained 或 rotation，**MUST**（RFC 9700 §2.2.2） | refresh token 只能被签发对象使用（RFC 6749 已有此要求）；rotation 同样是推荐实践 |
| 泄露假设 | token 存在本地存储，泄露概率高（XSS、设备失陷） | 存在服务端，泄露概率低但影响面大 |
| rotation 代价 | 一次刷新没送达就丢会话，需要处理并发刷新竞态 | 服务端可控，代价低 |
| 风险评估发 token（RFC 9700 §4.14.2：AS MUST 按风险评估决定是否发 refresh token） | 可以只发短时效 access token，到期重新授权 | 常规发放 |

**实践**：客户端实现 rotation 有一个经典竞态——并发的多个请求同时拿旧 refresh token 刷新，后到的请求触发「复用告警」被误杀。正确姿势是客户端串行化刷新（单飞/互斥锁），AS 侧允许旧 token 在极短的宽限窗口内复用（以容忍网络重试），这是各家 IdP 的通行实现，但宽限窗口要极短，否则 detection 失效。

### 5.3 泄露止损

泄露后的止损链条：**检测 → 吊销 → 重新授权**。

1. **检测**：rotation 下旧 token 复用即泄露信号（§4.14.2 原文：AS 无法判断提交方是谁，吊销活跃 token 即可止损）。
2. **吊销**：主动撤销走 token revocation 端点（RFC 7009，2013）：`POST /revoke`，撤销 refresh token 时 AS 应连带吊销其关联的 access token。rotation 的关联关系（token family/grant）让「吊销一个 = 吊销一族」成为可能——不少 IdP 的实践是检测到复用直接吊销整个 grant，比 RFC 原文的「吊销活跃 token」更狠，用户重新登录一次，攻击者全部失效。
3. **重新授权**：合法客户端拿不到刷新结果就走重新授权流程，这就是 §4.14.2 说的「stops the attack at the cost of forcing the legitimate client to obtain a fresh authorization grant」。

**边界与代价**：rotation 不是银弹——它防「token 被偷后长期潜伏」，不防「token 被偷后立刻与合法客户端交替使用前的窗口」；也不能防「客户端设备本身失陷」（攻击者可以直接拿新 token）。token 生命周期的管理（何时该吊销、何时该过期）是 [API 安全设计](api-security-design.md) 的核心议题之一。

**追问：为什么公共客户端 MUST rotation，机密客户端不是？** 期望答案：公共客户端的存储环境不可信，泄露是常态假设，rotation 让每次泄露的窗口缩到「一次刷新」；机密客户端在受控服务端，凭证泄露更多靠网络层防护与审计兜底，RFC 6749 只要求「仅签发对象可用」。rotation 对机密客户端依然是最佳实践，只是非强制。

---

## 6. OIDC：在 OAuth 之上补认证层

### 6.1 OAuth 缺什么，OIDC 加了什么

**结论**：OpenID Connect 1.0（OIDC Core，2014 定稿，现行 errata set 2，2023-12）在 OAuth 2.0 之上加了一层**标准化认证**：一个签名的身份断言（id_token）、一个取用户信息的端点（userinfo）、一套元数据发现机制（discovery），外加固定的一组 scope 约定。三者各补一个 OAuth 的洞：

| OIDC 组件 | 补 OAuth 的哪个洞 | 形态 |
| --- | --- | --- |
| id_token | 「用户是谁」没有可验证的断言（1.3 的四个问题） | 签名 JWT，受众是**客户端** |
| userinfo endpoint | 用户资料没有标准取法（各家私有接口） | OAuth 保护的标准 API，scope 决定字段 |
| discovery | 没有标准的服务发现（端点、支持算法、PKCE 支持全靠文档） | `/.well-known/openid-configuration` 元数据 |

要接入 OIDC，授权请求加 `scope=openid`（可叠加 `profile`、`email`），这就是「认证模式开关」；没有 `openid` scope 的请求就是纯 OAuth 2.0，不返回 id_token。

### 6.2 id_token：结构与校验清单

id_token 是 OIDC Core §2 定义的 JWT，claims 与校验要点：

| Claim | 含义 | 校验要点 |
| --- | --- | --- |
| `iss` | 签发者标识（https URL） | 与 discovery 元数据里的 issuer **精确匹配** |
| `sub` | 用户在该 issuer 下的唯一 ID | 客户端建立本地账户关联的主键 |
| `aud` | 目标受众（client_id 或列表） | **必须包含本客户端**；是列表时还须校验 `azp` |
| `azp` | authorized party（被授权方） | 多受众场景下确认「为谁签发」 |
| `exp` / `iat` | 过期 / 签发时间 | 允许少量时钟偏移；过期即拒 |
| `nonce` | 授权请求传入的一次性值 | **与发起请求时保存的原值比对**——这是防 ID token 重放/混用的核心（OIDC Core §3.1.3.7 校验，`nonce` 参数在 §3.1.2.1） |
| `at_hash` | access token 的哈希 | 绑定 id_token 与同次发的 access token，检测 token 替换（RFC 9700 §4.6.1 也依赖它防 token 注入） |
| `auth_time` / `acr` / `amr` | 认证发生时间 / 认证强度 / 认证方式 | 要求 step-up（如支付前重新认证）时校验 |

**nonce 的机制**：客户端在发起授权请求时生成随机值并**存进自己的会话**，授权请求带上 `nonce=xxx`；AS 把它原样写进 id_token；回调后客户端比对「id_token 里的 nonce」与「会话里存的 nonce」。攻击者就算截获了别人的 id_token（或把别的流里的 id_token 混进本次响应），nonce 对不上即被拒绝。这也正是 RFC 9700 §2.1.1 允许 OIDC 机密客户端用 nonce 替代 PKCE 防授权码注入的前提——但注意 §4.5.3.2 的附加要求：在 nonce 校验通过前，同响应里的**所有 token 都不得使用**；且 nonce 防不了公共客户端的授权码注入（公共客户端被注入 code 无需绕 nonce，PKCE 才是正解）。

签名校验（JWT 深入机制见 [JWT 深度解析](jwt-deep-dive.md)）：用 discovery 暴露的 JWKS 公钥验签（支持密钥轮换，按 `kid` 选钥）；算法白名单校验，拒绝 `alg=none` 与降级攻击；`iss`/`aud`/`exp`/`nonce` 全部通过才可采信断言。

### 6.3 id_token vs access_token 对比表

| 维度 | id_token | access_token |
| --- | --- | --- |
| 本质 | **认证断言**：「这个人刚完成认证，身份是 sub」 | **授权凭证**：「持有者可以访问 aud 指向的资源」 |
| 消费者 | **客户端自己**（发起登录的一方） | **资源服务器** |
| 受众（aud） | 该客户端 | 该资源服务器 |
| 格式 | 规范强制为签名 JWT | JWT 或 opaque 均可（opaque 靠 RFC 7662 introspection 校验） |
| 校验方与方式 | 客户端本地验签 + iss/aud/azp/exp/nonce 清单 | RS 端 introspection 或本地验签，与客户端无关 |
| 生命周期 | 分钟级，用完即弃（单次登录） | 通常更长，配 refresh_token 续期 |
| 典型误用 | 被 RS 当 API 凭证收——RS 无从校验「受众是客户端」的 token | 被客户端当身份用——1.3 列的四个问题全踩 |

**结论**：两者格式可以长得一模一样（都是 JWT），区别全在语义与受众上。「长得像所以混用」正是 token 混淆攻击的土壤，见 7.4。

### 6.4 scope 与 claims 映射

OIDC 用 scope 声明「要哪些身份资料」，规范把 scope 映射到固定 claims（OIDC Core §5.1 标准claims、§5.4 Requesting Claims using Scope Values）：

| scope | 释放的 claims |
| --- | --- |
| `openid` | 开启 OIDC，返回 id_token（含 `sub`） |
| `profile` | name、family_name、picture、locale、zoneinfo 等资料类 claims |
| `email` | email、email_verified |
| `address`、`phone` | address；phone_number、phone_number_verified |

精细控制用两条补充机制：`claims` 请求参数（§5.5）直接点名要哪个 claim、要求哪种校验状态；`userinfo` 端点按 scope 返回上述 claims。**边界**：scope 表达的是「用户同意了什么」，不是「系统权限」——`profile` 同意的是「可以读资料」，不等于业务里的角色/权限。把 OIDC claims 当权限模型用是常见反模式，权限体系的设计见 [访问控制与 RBAC](access-control-and-rbac.md)；「身份联邦/多 IdP 互信」的场景展开见 [SSO 与身份联邦](sso-and-identity-federation.md)。

**追问：id_token 校验里最容易漏掉哪一项？** 期望答案：`nonce`（很多 SDK 默认不校验或只打印不比对）与 `aud`/`azp`（多受众配置下漏 `azp` 校验）。`iss` 精确匹配也常被实现成「域名包含」——与 redirect_uri 的精确匹配（7.1）同理，模糊匹配都是漏洞。

---

## 7. 安全错误清单：协议审计的正确姿势

这一章按 RFC 9700 的攻击分类整理高频错误。每条给出「错误 → 后果 → 规范锚点 → 正确做法」。

### 7.1 错误总表

| # | 错误 | 后果 | 规范锚点 | 正确做法 |
| --- | --- | --- | --- | --- |
| 1 | redirect_uri 用前缀/正则/通配匹配 | 授权码劫持：攻击者的回调路径「前缀匹配」即可收到 code | RFC 9700 §2.1、§4.1.3 | **精确字符串匹配**（RFC 3986 §6.2.1 简单比较）；唯一例外是 native app loopback 允许可变端口（RFC 8252 §7.3） |
| 2 | 不发不校验 state（且 AS 不支持 PKCE） | 回调 CSRF：把别人的授权响应注入你的会话（登录 CSRF） | RFC 9700 §2.1、§4.7.1 | 事务级随机 state，用完即作废（§4.2.4：state SHOULD 在回调后一次使用即失效）；AS 支持 PKCE 时可依赖 PKCE |
| 3 | 授权码多次使用 / 长时效 | 截获的 code 可反复换 token | RFC 6749 §4.1.2、RFC 9700 §4.2.4 | code 一次性（MUST，重复使用时吊销基于它发的所有 token）、10 分钟内过期（RECOMMENDED） |
| 4 | access token 进 URL query | token 泄露进历史/Referrer/日志 | RFC 9700 §4.3.2（MUST NOT） | 授权码模式；token 只走 back-channel 与 Authorization 头 |
| 5 | 托管开放重定向的页面做回调域 | code/state 被转到攻击者站点 | RFC 9700 §2.1（MUST NOT expose open redirectors）、§4.11 | 回调域自持、无跳转参数拼接；通用原理见 [同源策略、CORS 与常见网络攻击](../network/cors-and-web-network-security.md) |
| 6 | 多 AS 场景不区分 issuer | mix-up 攻击（见 7.3） | RFC 9700 §2.1、§4.4（防御 REQUIRED） | 响应带 `iss` 参数并比对（RFC 9207），或每个 issuer 独立 redirect_uri |
| 7 | 拿 id_token 调 API / 拿 access_token 当身份 | 受众错位，校验体系整体失效 | RFC 9700 §4.6（token 注入检测）、OIDC Core §2 | 6.3 的分工：id_token 客户端消费、access_token RS 消费；OIDC 用 `at_hash` 绑定同响应 token |
| 8 | 公共客户端不发 PKCE / AS 不强制校验 | 授权码拦截与注入（见 3.2） | RFC 9700 §2.1.1、§4.5、§4.8.2 | 全客户端 PKCE + S256；AS 带 challenge 才收 verifier（防降级） |

### 7.2 redirect_uri 为什么不能前缀/通配匹配

**机制**：redirect_uri 是授权码的**投递地址**——AS 只把 code 发给「注册过的地址」。一旦匹配放宽，攻击者只要控制一个「能被宽松匹配命中」的 URL，就能收到本应发往合法回调的 code。常见放宽姿势与各自的破绽：

- **前缀匹配**：注册 `https://app.example.com/auth/callback`，攻击者注册/构造 `https://app.example.com/auth/callback/../../evil`（或利用路径参数、分号、`@` 等 URL 解析歧义），前缀成立、落点在自己手里；
- **通配子域**：注册 `*.example.com/callback`，任何子域失陷（营销 H5、测试环境）都变成 code 出口；
- **允许任意 query 追加**：回调把 query 透传给开放重定向器（`next=` 参数）时，code 随页面一起被转走。

这就是 RFC 9700 §2.1 的硬性要求：**「authorization servers MUST utilize exact string matching except for port numbers in localhost redirection URIs of native apps」**。URL 解析歧义本身的坑（大小写、默认端口、路径规范化）见 RFC 3986 §6.2.1 的「Simple String Comparison」——正因为解析层到处是歧义，规范才要求比较层完全放弃「聪明」。

**实践**：AS 配置回调列表时逐条录入完整 URL；评审时把「redirect_uri 拼接用户输入」「回调带开放重定向参数」列为红牌项。

### 7.3 授权码注入与 mix-up：一对兄弟攻击

**授权码注入（authorization code injection，RFC 9700 §4.5）**：攻击者把**替受害者截获的 code**（比如从 Referrer、日志里拿到）注入到**攻击者自己发起的会话**的回调里。没有绑定时，客户端拿这个 code 换出 token 并建立会话——注意 token 是受害者的，但会话落在攻击者的浏览器里，形成**会话固定/代登录**。防御即 PKCE：换 token 需要 verifier，攻击者手里只有 code。OIDC 机密客户端也可用 nonce（§4.5.3.2 的附加防护），公共客户端必须 PKCE（nonce 挡不住这个场景）。

**mix-up 攻击（RFC 9700 §4.4）**：客户端对接多个 AS（或一个 AS 有多个端点变体）时，攻击者把回调引到「AS-B 的回调地址 + AS-A 发的 code」，客户端误把 AS-B 的 token 端点当成 AS-A 的去换，于是 **client secret 与 code 被发到了攻击者控制的端点**。防御：RFC 9700 §2.1 要求多 AS 场景必须部署 mix-up 防御（REQUIRED），首选 RFC 9207（2022-03）——AS 在授权响应里加 `iss` 参数，客户端比对响应里的 issuer 与**发起请求时记录**的 issuer，不一致立即中止（§4.4.2.1：MUST compare、MUST abort）。

**边界与代价**：两个攻击都依赖「响应与请求没有绑定」这个 OAuth 2.0 的原始缺陷；防御的共同思路都是**给每次授权事务一个可校验的绑定物**——PKCE 绑定客户端、nonce 绑定会话、state 绑定 UA、iss 绑定 AS。审计时四个绑定缺一就是高危项。服务端侧（回调处理、会话绑定、open redirect）的其他攻击面见 [OWASP 与服务端安全](owasp-and-server-side-security.md)。

**追问：state、nonce、PKCE 的 challenge 三者都在防什么？为什么一个都不能少？** 期望答案：state 防回调 CSRF（绑定发起方 UA）、nonce 防 ID token 重放/混用（绑定本次认证事务）、PKCE challenge 防授权码拦截/注入（绑定客户端持有的秘密）。三者分别卡住「回调被伪造」「断言被复用」「code 被盗用」三条攻击路径，且互相不能替代——state 是纯客户端机制挡不住 token 层的复用，nonce 挡不住无 id_token 的纯 OAuth 流。

---

## 8. 前沿与演进：DPoP、PAR 与 OAuth 2.1

### 8.1 DPoP：让 token 「绑定持有者」的应用层方案

**结论**：Bearer token（RFC 6750）的本性是「拿着即持有」——token 泄露即冒用，RS 无从区分「真客户端」与「捡到 token 的人」。DPoP（Demonstrating Proof of Possession，RFC 9449，2023-09）用**每次请求签一个 proof**把 token 绑定到客户端的公钥上，是 RFC 9700 §2.2.1 点名的 sender-constraining 机制之一（另一个是 mTLS，RFC 8705）。

**机制**（proof 即一个签名 JWT）：

1. 客户端为每次请求生成临时密钥对，构造 DPoP proof JWT：头部带 `jwk`（公钥），body 带方法与目标 `htm`（如 `POST`）、`htu`（目标 URI，不含 query/fragment）、`iat`（时间戳）、`jti`（随机值防重放）；请求资源时额外带 `ath`（access token 的哈希）。AS/RS 可下发 `DPoP-Nonce`，此后 proof 必须回带该 `nonce` claim（防 proof 跨资源服务器重放）。
2. AS 签发 token 时校验 proof，把 token 与该公钥的**指纹绑定**（`jkt` = JWK 的 SHA-256 thumbprint；JWT 形态的 access token 写进 `cnf.jkt` claim），token 响应带 `token_type: DPoP`。
3. RS 收到请求时校验：proof 签名（用 proof 里自带的 jwk）、`htm`/`htu` 与本请求一致、`iat` 在容许窗口、`jti` 未重复、token 的 `cnf.jkt` 与 proof 公钥指纹一致、`ath` 与本 token 一致。

对比 mTLS（RFC 8705）：mTLS 在 **TLS 层**绑定（证书即身份），安全性更高但要求证书管理与中间设备配合；DPoP 在**应用层**绑定，纯 HTTP 就能落地，适合浏览器外的大多数客户端——代价是每次请求一次签名计算，且 RS 要维护 `jti` 去重存储。

**边界与代价**：DPoP 防「token 被盗后异地重放」，不防「客户端进程本身被攻陷」（攻击者可以用真私钥签 proof）；`jti` 去重需要存储与清理策略；`htu` 的规范化比较是实现易错点。这套「密钥持有者才能用」的思路与 API 防重放的整体设计一脉相承，见 [API 安全设计](api-security-design.md) 与 [密码学实践与陷阱](crypto-practice-and-pitfalls.md)。

### 8.2 PAR 一句话

PAR（Pushed Authorization Requests，RFC 9126，2021-09，后被 RFC 10070 更新）：客户端先把完整授权请求参数 **POST 到 AS 的 pushed authorization request 端点**，换回一个一次性 `request_uri`，浏览器只带这个短 URI 去走 `/authorize`。收益：授权参数不再暴露在浏览器 URL（顺序、内容均不可见），也无法被中途篡改——等于把授权请求也搬进了 back-channel，是 RFC 9700 §4.1.3 认可的「请求完整性可验证」手段之一。

### 8.3 OAuth 2.1 相对 2.0 的变化清单

OAuth 2.1（draft-ietf-oauth-v2-1-17，截至 2026-11 仍是 draft）不是新协议，而是「2.0 + 已成共识的 BCP 的合并整理版」：其摘要与 §1.8 声明将 obsolete RFC 6749 与 RFC 6750，并合并 RFC 8252（Native Apps）、RFC 9700（Security BCP）、RFC 10017（Browser-Based Apps）。

| 变化 | 内容 | 出处 |
| --- | --- | --- |
| PKCE 全员必选 | 所有客户端（含机密客户端）的授权码模式必须带 PKCE | 草案 §1.8 |
| 删除 implicit grant | 不再定义（§10.1） | 草案 §10.1 |
| 删除 password grant | ROPC 不再定义 | 草案 §1.8 |
| redirect_uri 严格化 | 精确字符串匹配（loopback 端口例外） | 草案 §1.8（限制 2.0 允许的行为） |
| token 端点 redirect_uri 规则收紧 | token 请求中 redirect_uri 参数的要求调整 | 草案 §10.2 |
| 合并安全 BCP | RFC 9700 的 MUST/SHOULD 条款（一次性 code、state、rotation、token 不进 query 等）并入正文 | 草案摘要 |
| 明确无版本协商机制 | AS 可同时服务 2.0/2.1 客户端，按注册逐客户端适用规则；**没有版本信号字段**——客户端无法声明「我是 2.1」 | 草案 §1.8 |

**边界与代价**：正因为它是「合并整理」，存量系统升级到 2.1 的实际工作量 = 落实 RFC 9700 的全部 MUST（多数团队早已在做），而不是重写对接。**截至 2026 年 11 月它仍是 Internet-Draft**，工程决策按 RFC 9700 + RFC 8252/RFC 10017 执行即可，这些已全部是正式 RFC/BCP。

---

## 9. 选型：自建 IdP、托管 IdP 与开放平台对接

**结论**：先分清两类问题——「用户用微信/Google 登录」（开放平台对接，解决**入口**）与「我自己的系统怎么发 token」（IdP 选型，解决**自有身份体系**）。两者常常同时存在但不可互相替代。

| 方案 | 代表 | 优势 | 代价/风险 | 适用判断 |
| --- | --- | --- | --- | --- |
| 自建 IdP | Keycloak、Spring Authorization Server（配合 [Spring Security 实战](spring-security-practice.md)） | 数据不出域、协议行为完全可控、无 MAU 计费、可与内部权限体系深度耦合 | 安全运营自己扛：CVE 响应、密钥轮换、审计合规、高可用、升级回归；协议细节实现错一处就是 7 章的某条漏洞 | 有安全团队、强数据主权/等保要求、协议定制深（如对接内部风控） |
| 托管 IdP | Auth0、Okta、Azure AD/Entra、Cognito | 安全运营外包、新特性（PAR/DPoP/2.1 口径）自动跟进、MFA/风控/SCIM 开箱、多租户与 B2B SSO 成熟 | 费用随 MAU 增长、供应商锁定（claims/流程定制受限）、出口合规需评估 | 中小团队快速上线、SaaS 多租户、不想养安全团队 |
| 开放平台对接 | 微信、支付宝、Google、GitHub | 海量用户入口、授权流程用户熟悉 | 只是「登录 + 基础资料」：scope 私有扩展、无法承载自家权限模型、政策变更不可控（如接口收紧） | 增长入口；自有体系仍需自建或托管 IdP 兜底 |

判断依据按权重排：

1. **团队安全能力**：能否持续跟进 OAuth/OIDC 的 CVE 与新 RFC（9700、10017 这类 BCP 的落实节奏）？不能 → 托管。
2. **合规与数据主权**：身份库能否出境、审计留痕要求？强要求 → 自建或境内托管。
3. **多租户形态**：B2B SaaS 要客户自带 IdP（BYO-IdP）、SCIM 同步、组织树 → 托管平台成熟度通常更高。
4. **成本结构**：MAU 计费 vs 自建的人力 + 基础设施成本，量级拐点通常在用户规模与合规复杂度交叉处。

**边界与代价**：自建最常见的失败模式不是「搭不起来」，而是**低估长期运营**——Keycloak 装起来一天，把 7 章的错误清单全部避开需要持续的评审纪律。托管的锁定风险主要在 claims 映射、登录流程定制与数据导出路径，选型时先验证「能不能随时搬走」。

---

## 10. 高频追问集

**Q1：OAuth 2.0 是认证协议吗？为什么需要 OIDC？**
期望答案：不是。OAuth 只回答「客户端被授权做什么」，access token 的受众是资源服务器、没有稳定的用户身份断言、校验路径在 RS 手里，把它当登录态有 1.3 列的四个问题。OIDC 在 OAuth 之上加了 id_token（签名身份断言、受众是客户端、nonce 防重放）、userinfo 与 discovery。「OAuth 授权 ≠ 认证」是本主题的第一认知题。

**Q2：为什么授权码要中转，不直接在授权响应里回 token？**
期望答案：front-channel（浏览器重定向）上的值会进地址栏、历史记录、Referrer 与中间日志；授权码把 access token 的传输挪到 back-channel（服务端直连 token 端点）。code 本身一次性、短时效、（PKCE 下）与 verifier 绑定，即使泄露也换不出 token。RFC 9700 §4.3.2 明令 access token 不进 URL query。

**Q3：PKCE 解决什么问题？机密客户端为什么也建议用？**
期望答案：授权码拦截/注入——code 在浏览器里传播，恶意 App 可抢接回调。verifier 不离开发起方、challenge 是其哈希，只有发起方能换 token。RFC 9700 §2.1.1：公共客户端 MUST、机密客户端 RECOMMENDED（还白得 CSRF 防护）；OAuth 2.1 草案对全体客户端必选。注意必须 S256，`plain` 等于裸奔。

**Q4：state 和 nonce 有什么区别？**
期望答案：state 是客户端生成的一次性 CSRF 令牌，绑定「发起授权的那次浏览器会话」，回调时比对、用完作废（RFC 9700 §2.1）；nonce 随授权请求发给 AS 并写进 id_token，绑定「本次认证事务」，防 ID token 重放/混用（OIDC Core §3.1.3.7）。state 防回调伪造，nonce 防断言复用；纯 OAuth 没有 nonce，OIDC 混合响应里两者并存。

**Q5：id_token 能当 API 凭证用吗？access_token 能当身份用吗？**
期望答案：都不能。id_token 的受众是客户端、RS 无法校验其受众语义；access_token 没有「用户是谁」的可靠断言且受众是 RS。正确分工见 6.3：id_token 客户端消费（建会话），access_token RS 消费（鉴权）。OIDC 用 `at_hash` 把同响应的两个 token 绑定以防替换。

**Q6：refresh token 为什么要求 rotation + 复用检测？**
期望答案：refresh token 是长效钥匙，公共客户端存储环境不可信，泄露是常态假设。rotation 把泄露窗口缩到一次刷新；旧 token 复用即泄露信号（RFC 9700 §4.14.2：AS 吊销活跃 refresh token，令双方重新授权）。sender-constrained（mTLS/DPoP）是与 rotation 二选一的另一条路（§2.2.2，公共客户端 MUST 二选一）。

**Q7：implicit 和 password grant 为什么被废弃？出处是哪？**
期望答案：RFC 9700（BCP 240，2025-01）§2.1.2：implicit SHOULD NOT（token 走 front-channel、注入不可检测）；§2.4：password MUST NOT（客户端摸到原始密码、不支持 MFA）。OAuth 2.1 草案（§10.1/§1.8）直接不再定义两者。SPA 的替代是授权码 + PKCE，服务间是 client_credentials。

**Q8：DPoP 解决什么问题？和 JWT 签名是一回事吗？**
期望答案：Bearer token 「拿着即持有」，泄露即冒用；DPoP（RFC 9449）把 token 绑定到客户端公钥（proof JWT 带 jwk + htm/htu/iat/jti/ath，token 绑 jkt 指纹），RS 校验 proof 与绑定关系。它不是「给 token 签名」（那是 token 完整性），而是「证明使用者的确持有签发时绑定的那把钥匙」（sender-constrained）。mTLS 是 TLS 层的同类方案。

**Q9：redirect_uri 为什么必须精确匹配？**
期望答案：redirect_uri 是授权码的投递地址，前缀/通配/正则匹配都会让攻击者构造出「匹配命中但落点在自己手里」的 URL（路径歧义、子域失陷、透传给开放重定向器），造成授权码劫持。RFC 9700 §2.1/§4.1.3：MUST 精确字符串比较（RFC 3986 §6.2.1），唯一例外是 native app loopback 的可变端口（RFC 8252 §7.3）。

**Q10：自建 IdP 还是托管？**
期望答案：按四个依据排序——团队安全能力（跟不上 CVE/BCP 就托管）、合规数据主权（强要求自建或境内托管）、多租户形态（B2B SSO/SCIM 托管更成熟）、成本结构（MAU 计费 vs 自建运营人力）。开放平台（微信/Google）只是登录入口，替代不了自有身份体系。自建的最大风险是低估长期安全运营（Keycloak 上线一天，避开 7 章错误清单是永远的事）。

---

## 11. 参考资料

规范原文：

- RFC 6749: The OAuth 2.0 Authorization Framework — <https://www.rfc-editor.org/rfc/rfc6749>（2012-10）
- RFC 6750: Bearer Token Usage — <https://www.rfc-editor.org/rfc/rfc6750>（2012-10）
- RFC 7636: Proof Key for Code Exchange (PKCE) — <https://www.rfc-editor.org/rfc/rfc7636>（2015-09）
- RFC 8252: OAuth 2.0 for Native Apps — <https://www.rfc-editor.org/rfc/rfc8252>（2017-10，loopback 重定向见 §7.3）
- RFC 8628: OAuth 2.0 Device Authorization Grant — <https://www.rfc-editor.org/rfc/rfc8628>（2019-08）
- RFC 9126: Pushed Authorization Requests (PAR) — <https://www.rfc-editor.org/rfc/rfc9126>（2021-09）
- RFC 9207: OAuth 2.0 Authorization Server Issuer Identification — <https://www.rfc-editor.org/rfc/rfc9207>（2022-03）
- RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP) — <https://www.rfc-editor.org/rfc/rfc9449>（2023-09）
- RFC 9700: Best Current Practice for OAuth 2.0 Security（BCP 240）— <https://www.rfc-editor.org/rfc/rfc9700>（2025-01）
- RFC 10017: OAuth 2.0 for Browser-Based Applications — <https://www.rfc-editor.org/rfc/rfc10017>（2026-08）
- OAuth 2.1 草案 draft-ietf-oauth-v2-1（截至 2026-11 仍为 Internet-Draft，最新版 -17）— <https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/>
- OpenID Connect Core 1.0 incorporating errata set 2 — <https://openid.net/specs/openid-connect-core-1_0.html>（2023-12；ID Token 见 §2，nonce 校验见 §3.1.3.7，scope/claims 映射见 §5.4）
- 配套检索：RFC 7009（token revocation，2013）、RFC 7662（introspection，2015）、RFC 8414（AS metadata，2018）、RFC 8705（mTLS sender-constrained tokens）、RFC 8707（resource indicators）

本库相关专题：

- 兄弟专题：[认证基础与会话](auth-basics-and-session.md)、[JWT 深度解析](jwt-deep-dive.md)、[SSO 与身份联邦](sso-and-identity-federation.md)、[访问控制与 RBAC](access-control-and-rbac.md)、[密码与凭证存储](password-and-credential-storage.md)、[OWASP 与服务端安全](owasp-and-server-side-security.md)、[密码学实践与陷阱](crypto-practice-and-pitfalls.md)、[API 安全设计](api-security-design.md)、[Spring Security 实战](spring-security-practice.md)
- 跨主题：[HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)（Bearer 头与 401 挑战流程）、[同源策略、CORS 与常见网络攻击](../network/cors-and-web-network-security.md)（CSRF 三条件、开放重定向）

---

## 附：一页速记

**协议骨架**
1. OAuth = 委托授权，不是认证；四角色 resource owner / client / AS / RS；client 分机密/公共，判定标准是「能否保密凭证」。
2. 授权码两跳：/authorize（front-channel 只传一次性 code）→ /token（back-channel 换 token）；RFC 9700 §4.3.2 禁止 token 进 URL query。
3. 前端没有秘密：SPA/原生 App 一律按 public client 处理，secret 只存在于服务端。

**PKCE 与 grant**
4. PKCE = code_verifier（随机串）+ code_challenge = BASE64URL(SHA256(verifier))；必须 S256，`plain` 不应使用。
5. PKCE 版本归属：RFC 9700 §2.1.1 公共客户端 MUST、机密客户端 RECOMMENDED；OAuth 2.1 草案全体客户端必选；AS 必须 enforce + 防降级。
6. grant 速查：用户在场→authorization_code+PKCE；服务间→client_credentials（无 refresh token）；续期→refresh_token；电视/CLI→device_code（RFC 8628）。
7. implicit（RFC 9700 §2.1.2，SHOULD NOT）与 password（§2.4，MUST NOT）已废弃；OAuth 2.1 草案不再定义。

**token 生命周期**
8. 授权码：一次性（MUST）+ 10 分钟内过期（RECOMMENDED，RFC 6749 §4.1.2）；重复使用应吊销其签发的全部 token。
9. refresh token：公共客户端 MUST「sender-constrained 或 rotation」（RFC 9700 §2.2.2）；rotation 后旧 token 复用即泄露信号，吊销活跃 token、客户端重新授权。
10. 吊销走 RFC 7009 revoke 端点；撤销 refresh token 应连带吊销关联 access token。

**OIDC**
11. OIDC = OAuth + 认证层：id_token（签名身份断言）+ userinfo（标准资料端点）+ discovery（`/.well-known/openid-configuration`）。
12. id_token 校验清单：iss 精确匹配、aud 含本客户端（多值查 azp）、exp/iat、**nonce 与会话中保存值比对**（防重放/混用）、at_hash 防 token 替换。
13. id_token 给客户端建会话，access_token 给 RS 鉴权；受众不同，不可混用。

**攻击面**
14. redirect_uri 精确字符串匹配（RFC 9700 §2.1），唯一例外 loopback 可变端口；前缀/通配 = 授权码劫持。
15. 四个绑定缺一即高危：state 绑回调（CSRF）、PKCE 绑 code（拦截/注入）、nonce 绑认证事务（重放）、iss 绑 AS（mix-up，RFC 9207）。

**演进与选型**
16. DPoP（RFC 9449）：proof JWT（jwk + htm/htu/iat/jti/ath）+ jkt 绑定，token 从「拿着即持有」变「钥匙持有者才能用」；mTLS（RFC 8705）是 TLS 层同类方案。
17. PAR（RFC 9126）：授权参数先 POST 换 request_uri，浏览器只见短 URI——防篡改防泄露。
18. OAuth 2.1 = 2.0 + BCP 合并（PKCE 必选、删 implicit/password、redirect_uri 严格化、合并 RFC 8252/9700/10017），**截至 2026-11 仍是 draft**（-17），落地按 RFC 9700 执行。
19. IdP 选型四依据：团队安全能力 → 合规数据主权 → 多租户形态 → 成本结构；开放平台只是登录入口，不是自有身份体系。

**一句话**
> OAuth 的全部安全设计都在对抗同一个事实：浏览器是不可信通道——code 中转让 token 避开它，PKCE 让泄露的 code 失效，rotation 让泄露的钥匙自毁，而 OIDC 在这个只谈授权的协议上，补上了「你是谁」那块拼图。
