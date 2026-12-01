# SSO 单点登录与身份联盟：CAS、SAML 与 OIDC 三条路线

> 一句话概括：SSO 的本质是「把认证从 N 个系统收敛到一个认证中心，再用一张凭证把『已认证』这个事实安全地传回去」——CAS 用一次性票据、SAML 用签名 XML 断言、OIDC 用授权码加 JWT ID Token，三条路线是同一个跳转流程的三种凭证编码；本文讲清这条流程、三种实现的取舍，以及 SSO 最难的部分：登出。

预计阅读时间：大约 60 分钟

所属主题：[认证授权与安全常见面试题总结](summary.md)

本文以 CAS Protocol 3.0 Specification、OASIS SAML 2.0（Technical Overview 与 Core/Bindings）、OpenID Connect Core / Front-Channel Logout / Back-Channel Logout 1.0 为基线（2026-11 对照官方文档核对），端点与参数名均按规格原文标注，未核对到官方出处的内容会明确说明。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、3.1~3.3、5.2 | SSO 解决什么问题、跳转流程、全局/局部会话、三条路线长什么样 |
| 中级（1~3 年） | 全部，重点 3.2、4.2、5.1、6.1~6.4 | 票据体系与校验接口、SAML Binding 与 RelayState、OIDC 身份层、front/back-channel 登出 |
| 高级（3 年+） | 4.3、6、7.2、8、9 | XML 签名历史漏洞、登出可靠性账、多租户 SSO、零信任架构视角、企业落地 |
| 选型/架构 | 1.4、3.4、5.2、7、9 | 三条路线对比、IdP 生态、自建 vs 托管 vs 存量维护决策 |

目录：

1. SSO 要解决什么问题：从 N 套账号说起
2. 跳转式 SSO 通用流程与两层会话
3. CAS：最朴素的工业级实现
4. SAML 2.0：企业身份联盟的事实标准
5. OIDC：互联网时代的认证层
6. 登出难题：单点登录的阿喀琉斯之踵
7. 企业 IAM 与 IdP 生态速查
8. 零信任：SSO 的下一站（架构视角）
9. 选型判断：先定认证中心，再定协议
10. 高频追问集
11. 参考资料
12. 附：一页速记

---

## 1. SSO 要解决什么问题：从 N 套账号说起

### 1.1 重复登录的真实代价

一个组织里有 OA、CRM、GitLab、报表平台、内部工具……每个系统都自己管账号，代价不止是「麻烦」：

| 维度 | 具体表现 |
| --- | --- |
| 用户体验 | N 个系统 N 套账号密码，入职第一天要先领一沓凭证；频繁使用的核心系统之外，个个都要「想起来再登」 |
| 安全 | 密码疲劳导致弱密码与跨系统复用（密码存储与策略的完整口径见 [密码与凭证存储](password-and-credential-storage.md)）；账号回收面扩大——离职要清 N 个系统，漏一个就是事故 |
| 运维 | 密码重置工单数量按系统数放大；账号开通/停用流程散落在各系统 |
| 审计 | 登录日志分散，「这个人最近在哪些系统里做了什么」这个问题没有一处能完整回答 |

**SSO（Single Sign-On，单点登录）的定义**：用户只需向一个认证中心做一次认证，即可访问相互信任的多个系统。两个关键词：**一次认证**（single sign-on），以及**跨信任域互认**（identity federation，身份联盟——不同组织/信任域之间互相承认对方的认证结果）。

### 1.2 朴素形态一：同父域共享 Cookie

**结论**：如果所有系统都部署在同一个注册域的子域下，让认证中心把会话 Cookie 种在父域，所有子域系统就天然共享登录态——这是最省事的「SSO」，但只能算半个方案，且前提极脆弱。

**机制**：认证中心 `sso.example.com` 登录成功后下发 `Set-Cookie: session=...; Domain=example.com; Secure; HttpOnly`，`a.example.com`、`b.example.com` 的后端拿同一个 Cookie 到共享会话存储（或统一网关）校验。Cookie 的域匹配、属性语义与发送规则见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)，这里只看它作为 SSO 载体的边界。

**边界与代价**：

| 边界 | 说明 |
| --- | --- |
| 跨顶级域不可能 | Cookie 的 `Domain` 只能设为当前站点自身或其父域（公共后缀列表拒绝更宽的设置），`example.com` 的 Cookie 永远发不到 `example.org`——业务一旦并购、多品牌或上 SaaS 就失效 |
| 安全边界坍缩 | 任何一个子域被 XSS 或攻陷都能读写父域 Cookie（cookie tossing），认证态的信任半径等于最弱的那个子域；`__Host-` 前缀能防这类覆盖，但它禁止 `Domain` 属性，恰恰不能用于这个方案 |
| 容量与头部膨胀 | 单条 Cookie 约 4 KB、每域条数有限（RFC 6265 下限 4096 字节/50 条），所有子域每个请求都携带 |
| 只共享了「凭证」，没共享「会话」 | 会话存哪、怎么撤销、权限怎么同步仍是独立问题——需要一个跨子域的会话存储，等于已经搭了半个认证中心 |
| 部署强约束 | 所有系统长期锁死在同一父域下，现实中很难成立 |

**追问：为什么它仍值得讲？** 它是理解 SSO 的思维台阶：它证明了「共享登录态」的诉求真实存在，也暴露了「在浏览器侧想办法」的天花板——跨域不可达、边界不可控，于是答案必然是「把认证收拢到一个独立站点，用重定向跳转」。

### 1.3 朴素形态二：共享密钥的广播式 Token

**结论**：给所有系统下发同一套签名密钥，登录成功后签发一个长期 JWT，各系统自行验签——「处处可验证」的代价是「处处难撤销、密钥面翻倍」。

**边界与代价**：

| 问题 | 说明 |
| --- | --- |
| 撤销难 | 长期 JWT 无法即时作废；上黑名单等于把无状态优势丢光，与 [JWT 深度解析](jwt-deep-dive.md) 的撤销结论一致 |
| 密钥扩散 | 签发能力下发到 N 个系统，泄露面 ×N；「谁该有签发权、谁只该有验签权」无法区分 |
| 无统一风控 | 异常登录检测、MFA、设备策略没有集中实施的支点 |
| 属性口径漂移 | 用户信息冗余在 token 里，各系统自行解析，口径容易漂移 |

**追问：JWT 还能用于 SSO 吗？** 能，但形态不同：OIDC 的 `id_token` 就是 JWT——区别在于它**短时效**、**每次经认证中心签发**、**通过授权码交换获得**，而不是「签一次发一年到处跑」。后者是反模式，前者是标准。

### 1.4 统一认证中心是唯一通用解

**结论**：跨域、跨系统、跨终端的通用 SSO 只有一种形态：一个独立的认证中心（认证服务器/IdP），业务系统在用户未登录时把浏览器**重定向**过去；认证中心完成认证后带着一张「凭证」跳回来；业务系统验证凭证后建立自己的本地会话。CAS 的 ST、SAML 的 Assertion、OIDC 的授权码 + `id_token`，都是这张凭证的不同编码。

**边界与代价**：认证中心成为可用性单点——它宕机时所有系统的「新登录」不可用（已有局部会话不受影响，见 2.3）；它也是攻击的中央金库，密码策略、MFA、风控都必须集中在这里做。集中化不是免费的，只是比 N 个系统各自为政便宜。

---

## 2. 跳转式 SSO 通用流程与两层会话

### 2.1 通用流程

**结论**：几乎所有 Web SSO 协议都是同一条流程的变体：未登录 → 302 到认证中心 → 认证建全局会话 → 带一次性凭证 302 回业务系统 → 业务系统**服务端直连**校验凭证 → 建立局部会话。CAS 3.0、SAML 2.0 Web Browser SSO、OIDC 授权码流程都能逐帧对上这张图。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant A as 业务系统 A
    participant C as 认证中心
    participant X as 业务系统 B

    rect rgb(235, 245, 255)
    Note over B,C: 第一次登录：建立全局会话 + 系统 A 局部会话
    B->>A: GET /orders
    A-->>B: 未登录，302 → https://sso.example.com/login?service=https://a.example.com/cb
    B->>C: GET /login?service=...
    C-->>B: 无全局会话 → 登录页
    B->>C: 提交用户名/密码（+MFA）
    Note over C: 认证成功：创建全局会话<br/>Set-Cookie（会话 Cookie 种在认证中心域）
    C-->>B: 302 → service 地址?ticket=一次性凭证
    B->>A: GET /cb?ticket=...
    A->>C: 服务端直连校验 service + ticket
    C-->>A: 校验成功：返回用户身份与属性
    Note over A: 建立系统 A 局部会话
    A-->>B: Set-Cookie: A_SESSION + 页面
    end

    rect rgb(235, 255, 235)
    Note over B,X: 免登录直达系统 B：全局会话复用
    B->>X: GET /reports
    X-->>B: 未登录，302 → /login?service=https://b.example.com/cb
    B->>C: GET /login?service=...
    Note over C: 全局会话 Cookie 有效：不再要求密码<br/>直接签发新的一次性凭证
    C-->>B: 302 → service 地址?ticket=新凭证
    B->>X: GET /cb?ticket=...
    X->>C: 服务端直连校验
    C-->>X: 校验成功
    X-->>B: Set-Cookie: B_SESSION
    end
```

**机制**：三个关键设计决定了这套流程的安全性：

1. **凭证经浏览器带回（front-channel），校验必须服务端直连（back-channel）**——凭证出现在 URL 里（会进浏览器历史、访问日志、`Referer`），所以它不该被前端解释，只该被业务后端拿去换真实身份；
2. **凭证一次性 + 短时效**——把「URL 泄漏」的窗口压到最小；重放防护的一般口径见 [API 安全设计](api-security-design.md)；
3. **业务系统永远不接触主凭证**——密码与 MFA 只发生在认证中心，各系统接入 SSO 后连「验证密码」的职责都上交了。

### 2.2 全局会话 vs 局部会话

**结论**：一次 SSO 登录 = 1 个全局会话 + N 个局部会话。全局会话的唯一作用是：让下一次跳转不必再输密码。

| 会话 | 建立即 | 存在 | 谁消费 | 生命周期 |
| --- | --- | --- | --- | --- |
| 全局会话（SSO 会话） | 认证中心认证成功 | 认证中心（如 CAS 的 TGT/TGC、OIDC 的 OP 会话） | 认证中心自己：判断「要不要再要一次密码」 | 用户在认证中心的在线期：登出、超时或管理员踢出 |
| 局部会话（业务会话） | 业务系统校验凭证成功 | 各业务系统自己（Session 或 JWT） | 各业务系统：判断「这个请求是谁」 | 各系统自己的策略，与全局会话解耦 |

**边界与代价**：两层会话之间**没有从属同步**——全局会话过期或被踢，各局部会话仍独立存活；反过来局部会话过期，跳认证中心时因全局会话在场而免密重登。会话机制本身的取舍（Cookie/Session/JWT）见 [认证基础与会话管理](auth-basics-and-session.md)，这个解耦正是第 6 章登出难题的根源。

### 2.3 边界与代价

| 问题 | 表现 | 缓解 |
| --- | --- | --- |
| 认证中心可用性 | 宕机 → 所有系统「新登录」不可用，已有局部会话不受影响 | 多活部署 + 会话存储高可用；局部会话 TTL 拉长降低对认证中心的实时依赖；运维豁免通道 |
| 跳转链条变长 | 每个新系统第一次访问多两次 302 + 一次服务端校验 | 无全局会话时才走全流程；凭证校验接口做性能预算 |
| 凭证在 URL 暴露 | ticket/code 进历史、日志、`Referer` | 一次性 + 短时效 + 全链路 HTTPS；`Referer-Policy` 收敛泄漏 |
| 重定向目标被滥用 | 认证中心按 `service`/`redirect_uri` 回跳，校验不严就是开放重定向，凭证被带到攻击者域 | 精确匹配已注册地址，白名单口径见 [同源策略、CORS 与常见网络攻击](../network/cors-and-web-network-security.md) 5.3 |

**追问：为什么凭证校验放在服务端而不是前端拿凭证直接用？** 前端拿到的凭证若能直接当身份用（如隐式流程的 `id_token`），泄漏面从「服务端日志」扩大到「浏览器任何 JS」；授权码 + 服务端交换把凭证的消费收敛在服务端与认证中心之间，这是 OAuth 2.0 安全模型演进的核心结论，详见 [OAuth2 与 OIDC](oauth2-and-oidc.md)。

---

## 3. CAS：最朴素的工业级实现

### 3.1 票据体系：TGT / TGC / ST / PGT

**结论**：CAS 的会话模型就是 2.2 的两层会话——TGT/TGC 是全局会话的两半（服务端一半、浏览器一半），ST 是全局会话派生的一次性「门票」。

| 票据 | 全称 | 谁持有 | 生命周期 | 作用 |
| --- | --- | --- | --- | --- |
| TGT | Ticket-Granting Ticket | CAS 服务端 | 与全局会话等价，登出即失效 | 「签发 ST 的凭证」，全局会话的服务端化身 |
| TGC | Ticket-Granting Cookie | 浏览器（CAS 域的 HttpOnly Cookie） | 默认浏览器会话期 | 指向 TGT 的会话钥匙，浏览器凭它免密重入 |
| ST | Service Ticket | 浏览器一次性携带（URL 参数 `ticket`） | **一次性**；建议签发后 5 分钟内未校验即作废 | 给指定业务系统换取身份 |
| PGT / PT | Proxy-Granting Ticket / Proxy Ticket | 服务端 | 非一次性 | 服务端代理用户访问后端服务（门户代表用户调下游 API） |

CAS Protocol 3.0 规格的原文口径（2026-11 核对）：

- ST **一次性**："Service tickets MUST only be valid for one ticket validation attempt. Whether or not validation was successful, CAS MUST then invalidate the ticket"；
- ST **短时效**：建议未校验的 ST 生命周期不超过 5 分钟；过期校验必须返回失败；
- 票据字符集只能是 `A-Z a-z 0-9 -`，前缀常见 `ST-`/`TGT-`/`PGT-`（proxy 场景另有 `PT-`、`PGTIOU-`；规格仅 `ST-` 前缀为 MUST，其余为 SHOULD）；
- TGC 的 path 必须尽量收敛（如 CAS 部署在 `/cas` 则 path 为 `/cas`）；
- TGT 非一次性（可派发多个 ST），但「客户登出时必须失效」。

### 3.2 协议流程与校验接口

流程与 2.1 的通用图一致，CAS 的具体端点与参数如下（均为 CAS Protocol 3.0 定义的精确名称）：

| 端点 | 协议版本 | 作用 | 关键参数 |
| --- | --- | --- | --- |
| `/login` | 全版本 | 凭证请求与受理 | `service`、`renew`（强制重新认证）、`gateway`（允许匿名则直接回） |
| `/serviceValidate` | CAS 2.0 | 校验 ST，返回 XML | `service`、`ticket`（均 REQUIRED）、`pgtUrl`、`format=XML\|JSON` |
| `/p3/serviceValidate` | CAS 3.0 | 同上，并回传用户属性 `<cas:attributes>` | 同上 |
| `/validate` | CAS 1.0 | 纯文本 `yes`/`no` 校验 | `service`、`ticket` |
| `/proxyValidate`、`/p3/proxyValidate` | 2.0 / 3.0 | 额外接受代理票据 PT | 同上 |
| `/logout` | 全版本 | 销毁全局会话（TGC + TGT） | `service`（CAS 3.0 起；2.0 的 `url` 参数已废弃，服务端必须忽略） |
| `/samlValidate` | — | 接受 SAML 1.1 请求，兼容旧生态 | `TARGET` |

一次 3.0 校验的请求与响应形态：

```text
GET /p3/serviceValidate?service=https%3A%2F%2Fapp.example.com%2Fcb&ticket=ST-1856339-aA5Y2r0mFx5YgFqqKy6w-cas01.example.org HTTP/1.1
Host: cas.example.com

HTTP/1.1 200 OK

<cas:serviceResponse xmlns:cas="http://www.yale.edu/tp/cas">
  <cas:authenticationSuccess>
    <cas:user>rongyu</cas:user>
    <cas:attributes>
      <cas:email>rongyu@example.com</cas:email>
      <cas:authenticationDate>2026-11-30T10:12:33Z</cas:authenticationDate>
    </cas:attributes>
  </cas:authenticationSuccess>
</cas:serviceResponse>
```

失败时返回 `<cas:authenticationFailure code="...">`，两个高频错误码：`INVALID_TICKET`（票据无效或已被用过——一次性失效的体现）、`INVALID_SERVICE`（票据与 service 不匹配）。

**机制**：业务系统必须把 `service` 参数**原样**传给校验接口——CAS 比对「签发 ST 时的 service」与「校验时的 service」，不一致即拒绝。这是防「票据转手」的关键：一张为系统 A 签发的 ST，拿到系统 B 或篡改过的回调地址上校验必然失败。

**边界与代价**：属性模型弱（3.0 才有 attributes，复杂属性扩展靠自定义）；每次登录都有一次认证中心回调（在线校验），认证中心故障会阻断新登录；PT 代理链能力强（服务端代表用户调下游）但概念负担重，多数团队用不到。

**追问：ST 为什么要一次性且短时效？** ST 经浏览器 URL 携带，属于「可能泄漏的凭证」：历史记录、访问日志、`Referer` 都是泄漏渠道。一次性把「重放已用票据」堵死，5 分钟把「捡到未用票据」的窗口压窄；两者叠加后，泄漏的 ST 几乎不再具有攻击价值。

### 3.3 为什么高校和企业内网还在用

**结论**：CAS 赢在「简单 + 开箱即用 + 纯 Web 假设」——重定向加一次校验，没有 XML 签名、没有 JWT 依赖、没有证书交换，一台 Apereo CAS 服务器加几个客户端库就能跑起来。

| 因素 | 说明 |
| --- | --- |
| 历史与生态 | 2001 年诞生于耶鲁大学，后归 Jasig/Apereo 基金会维护；国内高校统一身份认证大量沿用 CAS，企业内网跟随这一惯性 |
| 接入成本低 | 服务端独立部署；客户端库覆盖 Java/PHP/.NET/Python 等，接入一个老系统是「加个过滤器」量级的改造 |
| 纯内网假设成立 | 高校/企业内网用户都在浏览器里，不需要原生 App 的深度集成 |
| 信任模型简单 | 单组织内部信任，不需要跨组织的证书与元数据交换（那是 SAML 的主场） |

**边界与代价**：原生 App、小程序、开放生态场景吃力（协议围绕浏览器重定向设计）；跨组织联盟（校际互认、企业间）不是 CAS 的主场（教育界跨校联邦用 Shibboleth/SAML）；生态重心在向 OIDC 迁移——Apereo CAS 服务端自身也实现了 SAML2 IdP 与 OIDC OP 能力，新建认证中心时直接评估第 5 章路线更划算。

### 3.4 运维视角的边界

- **可用性单点**：认证中心宕机阻断一切新登录——高可用与会话存储（Redis 等）是部署必修课；
- **在线校验的延迟**：每次新登录多一次业务后端 → 认证中心的同步调用，凭证校验接口要按核心链路的延迟预算对待；
- **登出同样受限**：`/logout` 销毁全局会话后，CAS 对各业务的单点登出通知是规格定义的 "fire and forget"——错误直接忽略、不做重试保证（见 6.1）；
- **客户端接入**：Spring 生态接 CAS（spring-security-cas）、OIDC（oauth2-client）、SAML（saml2 service provider）的工程细节见 [Spring Security 实战](spring-security-practice.md)。

---

## 4. SAML 2.0：企业身份联盟的事实标准

### 4.1 角色与 Assertion

**结论**：SAML 2.0 是为**跨信任域**设计的联盟协议：IdP（Identity Provider，断言方）向 SP（Service Provider，依赖方）出具一份**签名的 XML Assertion**；信任不靠共享密钥，靠双方预先交换的元数据（entityID + 证书 + 端点）。

Assertion 的组成与 SP 侧校验点：

| 组成 | 内容 | SP 校验什么 |
| --- | --- | --- |
| Issuer | IdP 的 entityID | 是否是已登记的 IdP |
| Signature | `<ds:Signature>`（XML Signature） | 用 IdP 证书验签，并确认签名覆盖的正是被采信的断言（见 4.3 的教训） |
| Subject / NameID | 用户标识（email、persistent、transient 等格式） | 标识格式与账号匹配；persistent 是每 SP 稳定的假名，transient 一次性 |
| Conditions | `NotBefore` / `NotOnOrAfter` / `AudienceRestriction` | 时间窗内有效；Audience 必须包含自己的 entityID |
| AuthnStatement | `AuthnInstant`、`SessionIndex`、认证方式 | 认证强度是否达标（如是否 MFA） |
| AttributeStatement | 属性（部门、角色、邮箱） | 属性映射为本地账号/权限 |

### 4.2 Redirect-POST Binding 流程与 RelayState

**结论**：最常见的组合是「请求走 HTTP Redirect Binding、响应走 HTTP POST Binding」：AuthnRequest 小、可以塞进 URL（DEFLATE + base64）；断言大且必须签名，走浏览器自动提交的表单 POST。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant SP as SP（SaaS）
    participant IdP as IdP（企业）

    B->>SP: GET /dashboard
    Note over SP: 未登录：保存原始请求目标
    SP-->>B: 302 → IdP SSO URL?SAMLRequest=<DEFLATE+base64>&RelayState=...
    Note over SP,B: HTTP Redirect Binding：AuthnRequest 编码进 query
    B->>IdP: GET SSO URL（SAMLRequest + RelayState）
    Note over IdP: 无 IdP 会话 → 认证（密码/MFA）
    IdP-->>B: 200 HTML 自动提交表单<br/>隐藏域 SAMLResponse=<base64(签名 Response)>&RelayState=...
    Note over IdP,B: HTTP POST Binding：浏览器 POST 回 SP 的 ACS
    B->>SP: POST /acs（SAMLResponse + RelayState）
    Note over SP: 验证 XML 签名；校验 NotBefore/NotOnOrAfter、<br/>Audience、InResponseTo；属性映射
    SP-->>B: 302 → 原始 URL（依据 RelayState）+ SP 局部会话
```

**机制**（OASIS SAML 2.0 技术概览口径，绑定名为规格精确名称）：

- **HTTP Redirect Binding**：把 AuthnRequest 经 DEFLATE 编码 + base64 放入 `SAMLRequest` query 参数，302 到 IdP 的 SSO URL；
- **HTTP POST Binding**：IdP 返回自动提交的 HTML 表单，隐藏域 `SAMLResponse`（base64 的已签名 Response）与 `RelayState`，浏览器 POST 回 SP 的 ACS（Assertion Consumer Service）；
- **签名的硬约束**：经浏览器投递的 Response 必须签名——规格原文要求 "the response message be digitally signed using XML Signature" 以保证消息完整性；
- **绑定的不对称性**：AuthnRequest 可用 Redirect/POST/Artifact，Response 用 POST/Artifact（技术概览口径）——「Redirect 请求 + POST 响应」因此成为事实上的默认组合；
- **RelayState**：绑定层的不透明状态引用——SP 用它记住「用户最初想去哪」，IdP 收到什么就**原样返回**什么。规格同时明确警告：RelayState 会向 IdP 泄漏用户在 SP 侧的活动，SP 实现时要保护用户隐私。

**边界与代价**：

1. RelayState **不在签名覆盖范围内**（签名在 Response XML 内部，RelayState 是独立字段），SP 绝不能把它当可信数据——登出回跳、原始 URL 恢复必须自己做白名单校验，否则就是开放重定向（口径同 2.3）；
2. 断言经浏览器 transit，靠签名与短时间窗（Conditions）保证安全，SP 侧时间同步（时钟偏移会把合法断言拒之门外）是运维高频问题；
3. 纯浏览器流程对原生 App 不友好，移动端要内嵌 WebView 兜底。

### 4.3 元数据交换与 XML 签名的历史教训

**机制**：SP 与 IdP 各自生成 SAML Metadata（XML 文档：entityID、签名证书、各绑定的端点、NameID 格式、支持属性），通过邮件/SFTP/联邦机构（eduGAIN、InCommon 等）带外交换。首次接入成本高但一次性，之后信任锚就是那本证书。

**教训（一句话级）**：2011 年 Somorovsky 等人的论文《On Breaking SAML: Please Don't Sign This Document!》实测多家主流产品存在**签名包装（signature wrapping）漏洞**——攻击者把合法签名的 Assertion 包裹进自己构造的 Response，让 SP 验签通过、却采信了未经签名的恶意 Assertion；根因是实现「找到一个有效签名就信任整份文档」，正确做法是严格校验签名引用、确认签名覆盖的正是被采信的那个 Assertion。

**边界与代价**：XML Signature 的规范化（C14N）实现复杂，历史上是漏洞重灾区；报文是 DEFLATE + base64 的不可读形态，排障依赖 SAML-tracer 这类浏览器插件；每接一方都要交换元数据，规模化靠联邦机构；签名算法与密钥管理的实践坑（`alg:none`、密钥混淆等）见 [加密实践与坑](crypto-practice-and-pitfalls.md)。

### 4.4 企业级采购现状

**结论**：SAML 2.0 至今是企业世界「SaaS 接企业 IdP」的事实标准：Salesforce、ServiceNow、Workday、AWS IAM Identity Center 等主流 SaaS 都提供 SAML SP 能力，企业侧用 Entra ID / Okta 作 IdP 统一接入。「企业采购 = 建 SAML 联盟」的模式仍会在未来很多年成立，OIDC 在增量上追赶但存量的迁移以年计。

**边界与代价**：对内自建系统而言，SAML 的复杂度常常花不出去——没有跨组织联盟需求时，OIDC 是更轻的选择；属性治理是 SAML 的强项（教育界 eduPerson 等属性体系），也是它比 OIDC「重」的原因。

---

## 5. OIDC：互联网时代的认证层

### 5.1 OIDC 在 OAuth2 上加了什么

**结论**：OIDC = OAuth 2.0 + 身份层：授权码流程原样复用，多返回一个 `id_token`（签名的 JWT，承载「这个用户是谁、何时被认证」），再补上发现、用户信息与会话/登出规范。授权语义、code 换 token 的完整流程与攻击清单见 [OAuth2 与 OIDC](oauth2-and-oidc.md)，本文不重复流程图。

| OAuth2 的缺口 | OIDC 的补充 |
| --- | --- |
| 没有定义「用户是谁」（只有授权） | `id_token`：JWT，标准 claims 包括 `iss`/`sub`/`aud`/`exp`/`iat`/`nonce` |
| scope 与 claims 口径自由 | 标准 scope：`openid`（必需）、`profile`、`email` 等 |
| 每个 OP 的端点靠人肉读文档 | Discovery：`/.well-known/openid-configuration` 自描述端点与能力 |
| 无会话与登出规范 | Session Management、RP-Initiated Logout、Front/Back-Channel Logout（见第 6 章） |

**追问：授权码流程里的 `nonce` 是干什么的？** RP 发起认证请求时生成随机 `nonce`，OP 必须把它原样放进 `id_token`——RP 校验后确认「这份 `id_token` 是为我这次请求签发的」，防止授权码或响应被重放到另一次会话里。

### 5.2 三条路线对比总表

| 维度 | CAS 3.0 | SAML 2.0 | OIDC |
| --- | --- | --- | --- |
| 凭证形态 | 一次性 ST（不透明字符串） | 签名 XML Assertion | 授权码 + 签名 JWT（`id_token`） |
| 消息编码 | query 参数 + XML 响应 | DEFLATE+base64（Redirect）/ base64 表单（POST） | JSON / JWT |
| 信任建立 | 服务端登记 service 白名单 | 元数据交换（证书 + entityID） | client 注册（client_id/secret 或 JWKS 公钥） |
| 身份校验方式 | 服务端直连校验接口（在线） | SP 本地验签（离线，不回调 IdP） | RP 本地验签（JWKS 缓存） |
| 复杂度 | 低 | 高（XML、C14N、证书） | 中（JWT 生态现成） |
| 移动端/SPA | 弱（浏览器重定向假设） | 弱（依赖表单 POST） | 好（原生 App 走系统浏览器，SPA 用 PKCE） |
| 属性回传 | 3.0 attributes，能力弱 | AttributeStatement，最强 | 标准 claims + UserInfo |
| 登出支持 | `/logout` + fire-and-forget 通知 | Single Logout Profile | RP-Initiated / Front-Channel / Back-Channel Logout |
| 生态主场 | 高校、国内企业内网 | 企业 SaaS 联盟 | 互联网、移动端、云原生 |
| 新项目默认推荐 | 仅存量维护 | 有 SaaS 联盟需求时 | ✅ 默认 |

**追问：本地验签 vs 服务端直连校验，孰优孰劣？** CAS 每次登录回调认证中心（在线校验），换来「票据作废强一致」——用户被禁用，下一张 ST 立刻发不出来；SAML/OIDC 本地验签免回调、可用性好，但吊销只能等断言/token 过期，或额外引入 introspection 退化成在线校验。这是一致性与可用性的经典取舍，选型时按「被禁用的用户能多快失去访问权」这个合规要求倒推。

### 5.3 「接微信/钉钉/企微扫码登录」的本质

**结论**：国内常说的「第三方扫码登录」本质是对接对方平台的 **OAuth2 授权码端点**（部分提供 OIDC 兼容能力）：你的系统是 client，微信/钉钉/企微是授权服务器兼 IdP，「扫码」只是用户在对方平台完成认证的交互形态。

**机制**（以微信开放平台「网站应用微信登录」为例）：你的站点构造跳转到微信授权端点（参数 `appid`、`redirect_uri`、`scope=snsapi_login`、`state`），用户扫码确认后微信重定向回 `redirect_uri?code=...&state=...`，服务端用 code + 应用 secret 调微信接口换 `access_token` 与 `openid`。钉钉、企业微信同理：各自提供授权码端点与「授权码换用户信息」的接口。标准 OIDC 三件套（`id_token`、Discovery、JWKS）主要在 Keycloak、Entra ID、Okta、Auth0 这类标准 IdP 上齐备；国内社交平台的实现多为 OAuth2 变体，很多并不签发标准 `id_token`（本文按官方公开流程口径概述，未逐一核对各平台端点细节）。

**实践/追问**：

- `state` 必须随机生成并逐一校验（防 CSRF 与授权码注入），完整攻击面见 [OAuth2 与 OIDC](oauth2-and-oidc.md)；
- `openid` 是「用户在某应用下的标识」，`unionid` 才是「同一主体下多应用共享的标识」——账号合并体系要提前设计；
- 与本篇 SSO 的关系辨析：对接微信登录是「把认证**委托给外部** IdP」（身份联盟的一种），企业内部 SSO 是「把认证**收敛到内部** IdP」——机制同构，信任方向相反。

### 5.4 边界与代价

OIDC 只解决「认证委托」：授权模型与权限体系见 [访问控制与 RBAC](access-control-and-rbac.md)；企业级属性治理与账号生命周期（自动开通/停用）依赖 SCIM 等协议配合，选型时要把这块工作量算进去；对纯浏览器、无移动端诉求的内部存量场景，OIDC 的灵活性未必比 CAS 的简单性更划算。

---

## 6. 登出难题：单点登录的阿喀琉斯之踵

### 6.1 为什么单点登出天然难

**结论**：SSO 把认证收敛到一个点，登出却发散在 N 个点：认证中心只能销毁全局会话，各业务系统的局部会话（各自的 Cookie/JWT）认证中心既管不着，多数情况下甚至不知道存在——「用户在哪些系统登录过」这份清单本身就没有可靠登记。

**机制**：2.2 的两层会话模型决定了登出的三难：

1. **局部会话独立存活**：认证中心销毁全局会话后，各 RP/业务的局部会话仍在自己的有效期内；
2. **RP 清单缺失**：认证中心通常只「发过凭证」，不维护「用户当前在哪些 RP 有活会话」——OIDC 的 `sid` 只是会话标识，不是会话登记簿；
3. **通知通道不可靠**：无论借浏览器（front-channel）还是走服务端（back-channel）通知，都存在丢失可能，且协议层明确「尽力而为」。

这不是某家实现偷懒，而是协议本征：CAS 3.0 规格对单点登出的定义就是「fire and forget」——`/logout` 对各 service 的 SAML LogoutRequest 通知，**错误直接忽略、无重试保证**；SAML Single Logout Profile 同样承认浏览器登出可能被用户交互打断、结果无法保证。三条路线在登出上输给了同一个物理现实。

### 6.2 front-channel logout：借浏览器之手逐系统踢

**结论**：OP 在登出页面里为每个已登录 RP 渲染一个 `<iframe>`，逐个请求 RP 登记的 `frontchannel_logout_uri`，让每个 RP 在浏览器里清掉自己的会话。

**机制**（OpenID Connect Front-Channel Logout 1.0，2022 Final，2026-11 核对）：

| 要素 | 规格定义 |
| --- | --- |
| RP 登记 | `frontchannel_logout_uri`（可选元数据；scheme、域名、端口必须与某个已注册 redirect URI 一致） |
| 会话标识 | `frontchannel_logout_session_required=true` 时，OP 在 URI 上附加 `iss` 与 `sid` 两个 query 参数（要么都带要么都不带）；`sid` claim 随 ID Token 下发 |
| RP 行为 | 清除该会话的全部状态，规格原文是 "including any cookies and HTML5 local storage"；响应应带 `Cache-Control: no-store`；已登出则视为成功 |
| OP 行为 | 登出页面逐个渲染 iframe；RP 自身若是下游 OP，继续嵌套 iframe 向下游传播 |

**边界与代价**：三个可靠性硬伤——

1. **第三方内容封锁**：iframe 里的 RP 页面是跨站三方内容，浏览器封锁三方 Cookie/存储时（Safari ITP、Firefox TCP，现状见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) 6.4），RP 在 iframe 里根本读不到自己的登录状态，清不动会话——规格明确要求部署方做防御性代码并向用户提示登出可能未完成；
2. **用户中断**：登出页一关，未渲染完的 iframe 就没了；异步且无重试语义，失败是静默的；
3. **纯前端 RP 困难**：SPA 没有服务端会话，「清会话」只能清本地存储，效果取决于 RP 自身实现质量。

### 6.3 back-channel logout：服务端之间的 Logout Token

**结论**：OP 服务端直接向每个 RP 登记的 `backchannel_logout_uri` 发 HTTP POST，携带签名的 **Logout Token**（一种特殊 JWT），RP 验签后清除服务端会话——通知绕开浏览器，交给服务端间通信。

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant OP as OP（认证中心）
    participant RP1 as RP1 后端
    participant RP2 as RP2 后端

    B->>OP: 点击「退出登录」
    OP->>OP: 销毁 OP 全局会话与会话 Cookie
    par 尽力而为的并行通知
        OP->>RP1: POST backchannel_logout_uri<br/>logout_token=<Logout Token JWT>
        RP1->>RP1: 验签、校验 events/iss/aud/sub/sid → 清服务端会话
        RP1-->>OP: 200 OK
    and
        OP->>RP2: POST backchannel_logout_uri（Logout Token）
        RP2-->>OP: 400 Bad Request（未实现/验签失败；宕机则连接失败、无响应）
    end
    OP-->>B: 登出完成页（OP 侧已登出）
    Note over B,RP2: RP2 的浏览器 Cookie 仍在——下次访问 RP2 才发现服务端会话已失效
```

**机制**（OpenID Connect Back-Channel Logout 1.0，含 errata set 1，2026-11 核对）：

- **请求**：`POST backchannel_logout_uri`，`application/x-www-form-urlencoded` 编码，参数名 `logout_token`，值是 Logout Token JWT；
- **Logout Token 关键 claims**：

| claim | 要求 | 说明 |
| --- | --- | --- |
| `iss`/`aud`/`iat`/`exp`/`jti` | REQUIRED | 与 ID Token 同语义；`jti` 支持防重放 |
| `events` | REQUIRED | 必含成员 `http://schemas.openid.net/event/backchannel-logout` |
| `sub` / `sid` | 二者至少其一 | 无 `sid` = 登出该用户的全部会话；有 `sid` = 只登出指定会话 |
| `nonce` | **PROHIBITED** | 出现即校验失败（防止与 ID Token 混淆） |

- **RP 处理**：验签（禁止 `alg:none`）→ 校验 claims → 定位并清除会话 → **200 OK**（校验失败返回 400）；响应建议带 `Cache-Control: no-store`；规格建议 OP 把 token 有效期控制在 2 分钟内、`typ` 头用 `logout+jwt`；
- **连带动作**：RP 应撤销无 `offline_access` 的 refresh token（带 `offline_access` 的通常不撤）。

**边界与代价**：

1. **浏览器侧残留**：back-channel 清的是 RP 服务端会话，浏览器里的 RP Cookie 依然有效——用户「看起来还登录着」，直到下次请求 RP 才被服务端判定失效；对无状态 JWT 局部会话，服务端根本没有「可清之会话」，只能靠黑名单或极短有效期（撤销问题的完整口径见 [JWT 深度解析](jwt-deep-dive.md)）；
2. **可达性与生态**：每个 RP 必须有 OP 可直达的服务端端点，且要正确实现 Logout Token 校验——各 IdP/RP 生态支持参差，跨厂商组合经常退化为「只登出了认证中心」；
3. **失败仍是尽力而为**：规格明确 OP「除非怀疑可恢复错误否则不应重传」——通知丢了就是丢了，只能靠会话超时兜底。

### 6.4 front-channel vs back-channel 对比

| 维度 | front-channel | back-channel |
| --- | --- | --- |
| 通道 | 浏览器（OP 页面 iframe） | 服务端直连 POST |
| 前提 | RP 登录状态可被 iframe 内页面访问（三方存储可用） | RP 有可达的服务端端点并实现 Logout Token 校验 |
| SPA 友好度 | 清 localStorage 有机会生效 | 无服务端端点则天然不适用 |
| 失败模式 | iframe 被封/用户关页 → 静默漏踢 | 网络失败/RP 未实现 → 静默漏踢 |
| 浏览器残留 | 无（各 RP 页面自己清） | 有（RP Cookie 仍在，延迟暴露） |
| 规格要点 | `iss`+`sid` 参数、`no-store`、防御性代码 | `logout_token`、`events`、200/400 语义、`jti` 防重放 |

**结论**：两者都不是「可靠的」单点登出，只是两种不同的尽力而为。

### 6.5 实践：尽力而为 + 兜底

1. **全局登出走协议**：OP 侧 `end_session_endpoint`（RP-Initiated Logout），携带 `id_token_hint` 与 `post_logout_redirect_uri`——后者必须在 RP 注册表里，防开放重定向；
2. **局部会话强制短时效**：idle timeout + 绝对过期，把「漏踢」的最大暴露窗口压到会话寿命以内；
3. **高危操作重新认证**：支付、改密、授权变更前强制 reauthn，不依赖「登出一定生效」；
4. **审计口径**：向合规/安全团队表述为「全局会话已销毁 + 局部会话按超时收敛」，不承诺「单点登出即时生效」；
5. **可选强化**：认证中心维护「已发凭证的 RP 清单」用于登出通知——这正是各登出规范的思路，但要接受清单本身可能不完整。

**追问：为什么没有协议能做出「可靠的」单点登出？** 登出通知要么过浏览器（可能被关闭、被拦截），要么过网络（可能丢失、RP 可能宕机），而「通知必达」需要双向确认加重试，成本与复杂度会转嫁给每一个 RP——生态选择了「尽力而为 + 各自兜底」，这是分布式系统的成本权衡，不是实现缺陷。

---

## 7. 企业 IAM 与 IdP 生态速查

### 7.1 常见 IdP 一览

| 产品 | 形态 | 协议 | 主场 |
| --- | --- | --- | --- |
| Apereo CAS Server | 开源自建 | CAS 3.0（自身也实现 SAML2 IdP / OIDC OP 能力） | 高校、企业内网存量 |
| Keycloak | 开源自建（Red Hat 主导） | OIDC / SAML 2.0 | 自建统一认证首选，云原生/K8s 生态亲和 |
| Microsoft Entra ID | 托管（2023 年由 Azure AD 更名） | OIDC / SAML 2.0 | Microsoft 365 生态的企业默认 |
| Okta / Auth0 | 托管（Auth0 于 2021 年并入 Okta） | OIDC / SAML 2.0 | 国际 SaaS 联盟，开发者体验好 |
| 钉钉 / 企业微信 | 托管（国内组织平台） | OAuth2 授权码（扫码登录）为主 | 国内组织身份 + 扫码，自带组织架构权威源 |
| Shibboleth IdP | 开源 | SAML 2.0 | 国际高校联邦（eduGAIN/InCommon） |

组织身份的另一种来源维度：钉钉/企业微信同时是「组织架构的权威源」——通讯录同步 + 扫码登录，让它们在国内事实上扮演组织 IdP；Keycloak/Entra 则靠对接 AD/LDAP/SCIM 获得同样的组织信息。

### 7.2 多租户 SaaS 的 SSO

**结论**：SaaS 的多租户 SSO = 「每个租户可绑定自己的 IdP，登录时按身份路由到正确的 IdP」——SaaS 平台从一个 IdP 变成了 **IdP 的路由器**。

**机制**（典型实现的四个环节）：

1. **绑定**：租户管理员在 SaaS 后台录入自家 IdP 的 SAML 元数据或 OIDC client 配置；
2. **路由**：登录入口按**邮箱域**（`@corp.com` → 租户 A 的 IdP）或**租户子域**（`corp.saas.com`）选择 IdP——邮箱域路由有歧义（同一邮箱可能存在于多个租户），成熟产品采用「用户先输邮箱 → 发现（discovery）其 IdP → 再跳转」的两段式；
3. **登录**：跳对应 IdP → SAML/OIDC 流程回到 SaaS → 属性映射为平台用户 → JIT provisioning（首次登录自动建号）；
4. **账号体系**：平台用户表与 IdP 身份标识（`sub`/NameID）解耦绑定，支持一个平台账号绑定多个 IdP 身份。

**边界与代价**：租户中途换 IdP、轮换证书要平滑迁移；IdP 侧禁用用户后 SaaS 感知滞后（同 5.2 的验签取舍）；SCIM 自动 provisioning（开通/停用/调组）把「认证联盟」延伸到「账号生命周期」，是企业客户的常见采购硬指标，工作量别漏算。

**追问：为什么邮箱域路由不总是可靠？** 同名邮箱跨租户、个人邮箱冒充企业域、一个租户配多个 IdP 都会造成歧义——生产实现一般以「显式租户标识（子域/租户 ID）优先、邮箱域做默认猜测」。

---

## 8. 零信任：SSO 的下一站（架构视角）

### 8.1 从边界模型到零信任

**结论**：传统边界模型（城堡 + 护城河）把「内网」当信任基础——进了内网就默认可信；零信任把这条假设反过来：**任何访问都必须显式认证与授权，无论来自哪个网络**。NIST SP 800-207 的核心原则：所有通信按资源保护（与网络位置无关）、按会话授权、动态策略（身份 + 设备 + 行为）、持续监测、假设已被入侵。

| 维度 | 边界模型 | 零信任 |
| --- | --- | --- |
| 信任单位 | 网络位置（进内网/VPN 即宽信任） | 每次访问（per-session、per-resource） |
| 隐含假设 | 边界内没有攻击者 | 攻击者已在内网 |
| 策略输入 | 主要是网络层（IP、端口） | 身份 + 设备 + 上下文的动态策略 |
| 典型形态 | VPN、内网 ACL | 访问代理（IAP）、mTLS 服务网格、持续评估 |

### 8.2 BeyondCorp 思想与持续评估

**结论**：BeyondCorp 是 Google 自 2014 年起公开的零信任企业落地形态：把访问控制从网络边界挪到**每个请求**上，VPN 从架构中消失，由集中式访问代理对「用户身份 + 设备状态 + 请求上下文」做逐请求评估。

**机制**（架构视角，持续评估的三个输入）：

| 输入 | 内容 | 数据来源 |
| --- | --- | --- |
| 身份 | 用户是谁、认证强度（MFA）、会话状态 | IdP/SSO（本文第 2~6 章的基础设施） |
| 设备 | 设备清单、合规状态（补丁/加密）、管理权（MDM） | 设备清单库 + 端点检测 |
| 上下文 | 位置、时间、行为基线、风险评分 | 访问日志 + 风控引擎 |

策略引擎按信任等级（trust tier）动态决定「能访问哪个应用、能看到什么数据」——授权从「登录了就能进」变成「本次请求配不配进」。

**边界与代价**：零信任是架构目标而非可采购的产品；老系统没有身份概念时，通常用身份感知代理（IAP）/认证代理过渡，先把「内网裸奔」变成「代理后带认证」；mTLS 是服务间（东西向）身份的主要手段，但证书轮换与信任根管理是长期运维成本，且它不替代面向用户的认证——完整口径见 [同源策略、CORS 与常见网络攻击](../network/cors-and-web-network-security.md) 8.6，本文只给架构视角。

### 8.3 与 SSO/IdP 的关系及边界

**结论**：SSO/IdP 是零信任的**身份地基**——没有统一身份与强认证，零信任无从评估；但「做了 SSO ≠ 零信任」：SSO 只回答「你是谁」，零信任还要回答「这台设备可不可信、这次请求正不正常」。

| 能力 | SSO/IdP 提供了吗 | 还需要什么 |
| --- | --- | --- |
| 用户认证（含 MFA） | ✅ 本篇主线 | — |
| 每会话动态授权 | ❌（多数 IdP 只有粗粒度应用授权） | 策略引擎（PDP/PEP），权限模型见 [访问控制与 RBAC](access-control-and-rbac.md) |
| 设备可信 | ❌ | MDM / 设备证书 |
| 服务间身份 | ❌（OIDC client credentials 只覆盖部分场景） | mTLS / SPIFFE |
| 持续监测 | ❌ | 访问日志 + 行为分析（UEBA） |

**实践**：演进路径通常是「统一认证中心（本篇）→ 应用级授权收敛（RBAC/PDP）→ 设备与网络层改造（IAP/mTLS）」；身份地基不牢就直上零信任产品的团队，多半会退回「在零信任产品里再配一套账号密码」。

---

## 9. 选型判断：先定认证中心，再定协议

**结论**：协议（CAS/SAML/OIDC）只是凭证编码，认证中心的形态（存量维护/开源自建/托管）才是架构决策。一张决策表：

| 场景 | 推荐 | 理由与代价 |
| --- | --- | --- |
| 高校/企业内网已有 CAS 存量 | 维持 CAS，新系统接入优先复用 | 存量稳定优先；Apereo CAS 自身可扩展 OIDC 能力，渐进演进 |
| 内部多系统、纯内网、无移动端诉求 | 开源 OIDC（Keycloak）自建，而非自研 CAS | 自研 SSO = 重踩一遍票据一次性、service 校验、登出的坑；Keycloak 开箱支持 OIDC/SAML |
| 内部系统 + 未来移动端/SPA/开放集成 | OIDC（Keycloak 自建或托管 IdP） | OIDC 对非浏览器端最友好，Discovery/生态降低接入成本 |
| 已有企业 IdP（Entra/Okta）+ 大量 SaaS | 托管 IdP + SAML/OIDC 联盟 | 企业采购现实：SaaS 接 IdP 是标准动作，别自己再当一个 IdP |
| 国内组织协作平台 | 钉钉/企微作组织 IdP + 自有账号体系 | 组织架构现成、扫码体验好；注意 openid/unionid 口径与账号绑定 |
| 面向公网 C 端 | 自有账号体系为主 + 第三方登录（OAuth2/OIDC）为辅 | 第三方登录是加速器不是身份地基，手机号/邮箱仍是主键 |
| 多租户 SaaS | 平台支持租户绑定 IdP（SAML/OIDC）+ SCIM | 「支持企业 SSO」常是企业客户的采购硬指标 |

自建与托管的维度补充：

| 维度 | 开源自建（Keycloak/CAS） | 托管（Okta/Auth0/Entra/钉钉/企微） |
| --- | --- | --- |
| 成本结构 | 人力运维（升级、安全补丁、高可用） | 按用户订阅费 |
| 数据与合规 | 数据完全自持 | 数据出境/驻留需评估（国内合规场景谨慎） |
| 定制深度 | 深（认证流程、风控可改） | 浅（受产品能力边界约束） |
| 上手速度 | 慢 | 快 |

**追问：为什么不推荐自研认证中心？** 登出、票据一次性、redirect 校验、会话固定、CSRF、密码找回——每一项都是要踩一遍的安全坑（服务端安全清单见 [OWASP 与服务端安全](owasp-and-server-side-security.md)，密码存储见 [密码与凭证存储](password-and-credential-storage.md)）；协议本身开源实现齐全，自研的收益几乎只剩「可控」，成本面却全是自己的。

---

## 10. 高频追问集

**Q1：SSO 和 OAuth2 有什么区别？**
期望答案：OAuth2 是授权委托框架（「允许第三方代表我调 API」），不定义用户身份；SSO 是认证收敛（「向一个中心认证一次」）。OIDC 在 OAuth2 上补了身份层（`id_token`）才成为 SSO 协议。用 OAuth2 裸做登录（拿 access_token 当身份）是高频安全错误。

**Q2：CAS 的 ST 为什么必须一次性且短时效？**
期望答案：ST 经浏览器 URL 携带，历史记录/日志/Referer 都是泄漏渠道；规格要求一次校验后立即失效、建议 5 分钟内未校验即作废，叠加「service 原样比对」把票据转手与重放都堵死。

**Q3：全局会话和局部会话是什么关系？认证中心挂了影响什么？**
期望答案：一次 SSO 登录 = 1 个全局会话 + N 个局部会话，两层没有从属同步；认证中心宕机只阻断「新登录/免密重登」，已有局部会话照常工作——这是认证中心高可用设计的基本盘。

**Q4：SAML 和 OIDC 怎么选？**
期望答案：企业 SaaS 联盟（客户是公司、要接他们的 Entra/Okta）SAML 仍是事实标准；互联网/移动端/SPA 生态默认 OIDC；内部新系统无联盟诉求选 OIDC 更轻。CAS 适合高校/内网存量。核心差异：消息形态（XML vs JWT）、信任建立（元数据证书 vs client 注册）、客户端生态。

**Q5：「接微信扫码登录」是 OIDC 吗？**
期望答案：本质是对接微信的 OAuth2 授权码端点（code + secret 换 access_token/openid），多数国内社交平台不签发标准 `id_token`，不是完整 OIDC；机制同构（认证委托给外部 IdP），但 `state` 校验、openid/unionid 账号绑定要自己补。

**Q6：单点登出为什么难？front-channel 和 back-channel 的区别？**
期望答案：局部会话各自为政且认证中心没有可靠的 RP 会话清单，通知只能尽力而为。front-channel 靠 OP 页面 iframe 逐个请求 RP 的 `frontchannel_logout_uri`（可带 `iss`/`sid`），受三方内容封锁与用户中断影响；back-channel 靠 OP 服务端向 RP 的 `backchannel_logout_uri` POST `logout_token`（Logout Token JWT），清服务端会话但浏览器 Cookie 残留、且要求 RP 实现回调。两者都不可靠，靠短会话 + reauthn 兜底。

**Q7：SAML 的 XML 签名有什么历史教训？**
期望答案：2011 年 Somorovsky 等人的 signature wrapping 攻击——利用实现「找到一个有效签名就信任整份文档」的缺陷，把恶意未签名 Assertion 包进合法签名文档；防御是严格校验签名引用与覆盖范围、确认采信的正是被签名的 Assertion。教训通用化：签名校验必须绑定「签的是什么」，不能只问「有没有签」。

**Q8：「同父域共享 Cookie」能不能当正式的 SSO 方案？**
期望答案：只能算半个：跨顶级域不可达（Cookie Domain 限制）、子域攻陷即可读写父域 Cookie（信任半径=最弱子域）、容量与头部膨胀、且只共享了凭证没共享会话治理。它是理解 SSO 的台阶，不是可以长期依赖的架构。

**Q9：多租户 SaaS 怎么实现 SSO？**
期望答案：租户级 IdP 绑定（SAML 元数据/OIDC client 配置）+ 登录路由（显式租户标识优先、邮箱域 discovery 兜底）+ 属性映射与 JIT provisioning + 平台账号与 IdP 身份解耦绑定；配 SCIM 做账号生命周期。难点在路由歧义与 IdP 变更的平滑迁移。

**Q10：零信任和 SSO 是什么关系？**
期望答案：SSO/IdP 是零信任的身份地基（「你是谁」），但零信任还要求设备信任（MDM/设备证书）、每会话动态授权（策略引擎）、东西向身份（mTLS）与持续监测——做了 SSO 只完成了零信任的第一层，反过来零信任产品脱离统一 IdP 也落不了地。

---

## 11. 参考资料

协议规格：

- CAS Protocol 3.0 Specification — <https://apereo.github.io/cas/development/protocol/CAS-Protocol-Specification.html>
- Apereo CAS 项目文档 — <https://apereo.github.io/cas/>
- OASIS SAML V2.0 Technical Overview（Committee Draft 02）— <https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html>
- SAML 2.0 Core / Bindings / Profiles（OS）— <https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf>、<https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf>、<https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf>
- OpenID Connect Core 1.0 — <https://openid.net/specs/openid-connect-core-1_0.html>
- OpenID Connect Discovery 1.0 — <https://openid.net/specs/openid-connect-discovery-1_0.html>
- OpenID Connect RP-Initiated Logout 1.0 — <https://openid.net/specs/openid-connect-rpinitiated-1_0.html>
- OpenID Connect Front-Channel Logout 1.0 — <https://openid.net/specs/openid-connect-frontchannel-1_0.html>
- OpenID Connect Back-Channel Logout 1.0 — <https://openid.net/specs/openid-connect-backchannel-1_0.html>
- OpenID Connect Session Management 1.0 — <https://openid.net/specs/openid-connect-session-1_0.html>

论文与标准：

- J. Somorovsky, A. Mayer, J. Schwenk, M. Kampmann, M. Jensen, *On Breaking SAML: Please Don't Sign This Document!*, ACM CCS 2011
- NIST SP 800-207: Zero Trust Architecture — <https://csrc.nist.gov/publications/detail/sp/800-207/final>
- Google BeyondCorp 白皮书系列 — <https://cloud.google.com/beyondcorp>

产品与平台文档：

- Keycloak — <https://www.keycloak.org/>
- 微信开放平台「网站应用微信登录」（developers.weixin.qq.com，端点细节以官方文档为准）
- Microsoft Entra ID / Okta / Auth0 / 钉钉 / 企业微信开发者文档（多租户与扫码登录部分）

兄弟专题：

- [认证基础与会话管理](auth-basics-and-session.md)、[JWT 深度解析](jwt-deep-dive.md)、[OAuth2 与 OIDC](oauth2-and-oidc.md)、[访问控制与 RBAC](access-control-and-rbac.md)、[密码与凭证存储](password-and-credential-storage.md)、[OWASP 与服务端安全](owasp-and-server-side-security.md)、[加密实践与坑](crypto-practice-and-pitfalls.md)、[API 安全设计](api-security-design.md)、[Spring Security 实战](spring-security-practice.md)
- 交叉主题：[HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)（Cookie 属性与三方 Cookie 现状）、[同源策略、CORS 与常见网络攻击](../network/cors-and-web-network-security.md)（开放重定向、零信任与 mTLS）

---

## 12. 附：一页速记

**问题与通用流程**
1. SSO = 一次认证 + 跨信任域互认；通用解只有「独立认证中心 + 跳转式流程」这一种形态。
2. 同父域共享 Cookie 与共享密钥广播 Token 是两个「半个方案」：前者跨顶级域不可达、子域攻陷即沦陷；后者撤销难、密钥面翻倍。
3. 通用流程：未登录 → 302 认证中心 → 建全局会话 → 带一次性凭证回业务 → **服务端直连**校验 → 建局部会话。
4. 一次 SSO 登录 = 1 个全局会话 + N 个局部会话，两层无从属同步——这是登出难题的根源。

**三条路线**
5. CAS：TGT（服务端）/TGC（浏览器 Cookie）= 全局会话两半；ST 一次性、建议 5 分钟、`ST-` 前缀；校验端点 `/serviceValidate`（2.0）→ `/p3/serviceValidate`（3.0 加属性）；`service` 原样比对防票据转手。
6. CAS 在国内高校/企业内网常青的原因：协议简单、开源开箱、纯 Web 假设成立、历史惯性（2001 年耶鲁起源）。
7. SAML 2.0：IdP 出具签名 XML Assertion 给 SP；默认组合「Redirect 请求（DEFLATE+base64）+ POST 响应（表单隐藏域）」；浏览器投递的 Response 必须签名；RelayState 是不透明状态引用、不在签名覆盖内。
8. SAML 信任靠元数据交换（entityID + 证书）；企业 SaaS 联盟的事实标准；signature wrapping（2011）教训：验签必须绑定「签的是什么」。
9. OIDC = OAuth2 + 身份层：`id_token`（JWT）+ `openid` scope + Discovery + 登出规范；本地验签、移动端/SPA 友好，新项目默认。
10. 本地验签（SAML/OIDC）可用性好但吊销滞后；在线校验（CAS）强一致但认证中心必须高可用——按「被禁用用户多快失去访问权」倒推。
11. 「微信/钉钉/企微扫码登录」= 对接它们的 OAuth2 授权码端点（多数不发标准 `id_token`）；`state` 必校验，openid/unionid 口径提前设计。

**登出**
12. 单点登出天然难：局部会话各自为政 + RP 会话清单缺失 + 通知通道不可靠；CAS SLO 规格原文就是 "fire and forget"。
13. front-channel：OP 页面 iframe 逐个打 RP 的 `frontchannel_logout_uri`（`iss`+`sid` 参数、`no-store`）；败于三方内容封锁与用户中断。
14. back-channel：OP 服务端 POST `logout_token`（Logout Token JWT：`events=http://schemas.openid.net/event/backchannel-logout`、`sub`/`sid` 至少其一、`nonce` 禁止）到 RP 的 `backchannel_logout_uri`，RP 回 200/400；败于浏览器 Cookie 残留与生态参差。
15. 登出实践：全局登出走协议 + 局部会话短时效兜底 + 高危操作 reauthn + 审计不承诺「即时生效」。

**生态与选型**
16. IdP 速查：CAS（高校/内网存量）、Keycloak（开源自建首选）、Entra ID（M365 企业默认）、Okta/Auth0（国际 SaaS）、钉钉/企微（国内组织 IdP + 组织架构权威源）。
17. 多租户 SSO = IdP 路由器：租户绑定 IdP + 登录路由（显式租户标识优先、邮箱域 discovery 兜底）+ JIT provisioning + SCIM。
18. 零信任 = SSO 之上再叠设备信任、动态授权、东西向身份（mTLS）与持续评估；「做了 SSO ≠ 零信任」，但没有 SSO 零信任无从落地。
19. 选型先定认证中心（存量/自建/托管）再定协议；协议是凭证编码，认证中心形态才是架构决策；自研认证中心 = 重踩全部安全坑。

**一句话**
> SSO 的三条路线只是同一张跳转流程图的三种凭证编码——选型时先问「认证中心归谁管」，实现时把凭证当「会泄漏的一次性票据」对待，汇报时把登出说成「尽力而为 + 超时兜底」。
