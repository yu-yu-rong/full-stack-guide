# JWT 深度解析：结构、签名、吊销与工程选型

> 一句话概括：JWT 用「签名」把会话状态从服务端搬进客户端的一个字符串里，换来水平扩展与跨系统信任，付出的是「无法即时撤销」与「payload 人人可读」——本文讲清它的结构、签名、攻击面、吊销方案与工程选型。

预计阅读时间：大约 60 分钟

所属主题：[认证授权与安全常见面试题总结](summary.md)

本文以 RFC 7515（JWS）、7516（JWE）、7517（JWK）、7518（JWA）、7519（JWT）与 RFC 8725（JWT Best Current Practices）为规范基线；Java 示例以 jjwt 0.12+（官方 README 当前示例版本 0.13.0，CHANGELOG 顶端已至 0.14.0）与 nimbus-jose-jwt 9.x（官方 access token 校验示例要求 9.28+，当前主线已到 10.10）为例，版本差异单独注明。规范锚点用「RFC 编号 + 章节名」，代码锚点用「库名 + 类名#方法名」。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.3、3.1、5、7.1 | JWT 是什么不是什么、claims 语义、验证流程、为什么注销难 |
| 中级（1~3 年） | 全部，重点 2.4、3.2~3.4、4、8、9 | 算法选型、经典攻击、刷新令牌、存储位置 |
| 高级（3 年+） | 4.2~4.4、5.2、6、7.2~7.3、10、11 | 算法混淆、嵌套 JWT、吊销一致性窗口、「状态化」辨析 |
| 选型/架构 | 1.2、3.1、7、9、10、11 | 概念分层、算法选型结论、吊销方案、Session vs JWT 决策树 |

目录：

1. JWT 是什么、不是什么
2. 结构与 claims
3. 签名算法：HS256、RS256/ES256 与 EdDSA
4. 经典攻击与防御
5. 验证流程：从三段字符串到一次授权
6. JWE 与嵌套 JWT：什么时候签名之外还要加密
7. 注销与吊销难题
8. 刷新令牌工程
9. 存储位置攻防
10. Session vs JWT 选型
11. 边界与生态
12. 高频面试追问集
13. 参考资料

---

## 1. JWT 是什么、不是什么

### 1.1 从三段字符串开始

RFC 7519（§1 Introduction）对 JWT 的定义是「一种紧凑、URL 安全的、在两方之间传递声明的手段（compact, URL-safe means of representing claims to be transferred between two parties）」。紧凑形态就是三段 base64url 字符串，用两个点号连接：

```text
header.payload.signature
```

下面的脚本用 openssl 从零造出一个 HS256 签名的 JWT（实测于 2026-11-30，macOS 自带 openssl；密钥 43 字节，满足 RFC 7518 §3.2 对 HMAC 密钥 ≥ 哈希输出长度的要求，见 3.2）：

```console
$ HEADER='{"alg":"HS256","typ":"JWT"}'
$ SECRET='CHANGE-me-32-bytes-minimum-0123456789abcdef'
$ IAT=$(date -u +%s); EXP=$((IAT + 3600))
$ PAYLOAD="{\"sub\":\"user-1001\",\"iss\":\"https://auth.example.com\",\"aud\":\"api://orders\",\"exp\":${EXP},\"iat\":${IAT},\"jti\":\"8f14e45f-ea1f\"}"
$ b64url() { openssl base64 -e -A | tr '+/' '-_' | tr -d '='; }
$ H=$(printf '%s' "$HEADER" | b64url)
$ P=$(printf '%s' "$PAYLOAD" | b64url)
$ S=$(printf '%s.%s' "$H" "$P" | openssl dgst -sha256 -hmac "$SECRET" -binary | b64url)
$ echo "$H.$P.$S"
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyLTEwMDEiLCJpc3MiOiJodHRwczovL2F1dGguZXhhbXBsZS5jb20iLCJhdWQiOiJhcGk6Ly9vcmRlcnMiLCJleHAiOjE3OTYwNDE4OTYsImlhdCI6MTc5NjAzODI5NiwianRpIjoiOGYxNGU0NWYtZWExZiJ9.GhocjQX20bEWewXEEp2v1LsL3END0It6X2cCnJBMWqM
```

三个观察：

1. **base64url 不是加密，只是编码**：把第二段直接解码（不需要密钥）就能读出全部 claims：

   ```console
   $ printf '%s' "$P" | base64 --decode
   {"sub":"user-1001","iss":"https://auth.example.com","aud":"api://orders","exp":1796041896,"iat":1796038296,"jti":"8f14e45f-ea1f"}
   ```

   `iat`/`exp` 是 NumericDate（RFC 7519 §2 Terminology）：自 1970-01-01T00:00:00Z 起的秒数、忽略闰秒、允许非整数——对应 2026-11-30T11:31:36Z 到 12:31:36Z。

2. **攻击者同样能组装新 payload**——比如换成 `{"sub":"admin","role":"superuser"}`，编码后是 `eyJzdWIiOiJhZG1pbiIsInJvbGUiOiJzdXBlcnVzZXIifQ`，这不需要任何密钥。所以「防篡改」完全不依赖编码，只依赖第三段：没有密钥，算不出与新 payload 匹配的第三段。

3. **base64url 与标准 base64 的差别**是 `+→-`、`/→_` 并去掉 `=` 填充——URL 安全且不产生转义问题；解析 JWT 时要兼容「无填充」这一点。

**结论**：JWT = 「JSON claims 的 base64url 编码」+「用密钥算出的签名」。签名解决完整性与来源认证，不提供机密性。

### 1.2 JOSE 家族分层：JWT 不是一座孤岛

JWT 是 JOSE（JSON Object Signing and Encryption）标准族的一员，五个 RFC 各管一层：

| RFC | 名称 | 职责 | 关键内容 |
| --- | --- | --- | --- |
| RFC 7515 | JWS（JSON Web Signature） | 签名与完整性 | 三段紧凑结构；header 参数 alg/kid/typ 等 |
| RFC 7516 | JWE（JSON Web Encryption） | 机密性 | 五段紧凑结构；两层算法：密钥管理 `alg` + 内容加密 `enc` |
| RFC 7517 | JWK（JSON Web Key） | 密钥表示与分发 | kty/kid/n/e/x/y/crv/use 的 JSON 密钥格式；JWK Set |
| RFC 7518 | JWA（JSON Web Algorithms） | 算法登记 | HS*/RS*/ES*/PS*/none 与 JWE 的 RSA1_5/A128KW/A256GCM 等 |
| RFC 7519 | JWT | claims 载荷语义 | registered claims、stringOrURI、NumericDate 比较规则 |

关系一句话：**JWT 是「claims 集合作为 payload」的 JWS 或 JWE**。日常语境说的「JWT」几乎总是指 JWS 形态（签名），JWE 形态（加密）见第 6 章。

**追问：JWS 还有 JSON 序列化形态，为什么没人用？** JWS 支持支持多方签名的 JSON 序列化（RFC 7515 §7.2），但 JWT 生态的事实标准是紧凑形态——体积小、好放 HTTP 头。面试知道「还有另一种形态」即可。

### 1.3 三个高频误解

| 误解 | 事实 |
| --- | --- |
| 「JWT 是认证协议」 | JWT 只是令牌格式/声明容器；怎么签发（谁验密码）、怎么验证、怎么授权都在 JWT 之外——流程见 [OAuth2 与 OIDC](oauth2-and-oidc.md)，基础概念见 [认证基础与 Session](auth-basics-and-session.md) |
| 「JWT 是加密的」 | payload 仅 base64url，任何拿到令牌的人都能解码（1.1 演示）；机密性要么交给 TLS（传输层，见 [HTTPS 与 TLS](../network/https-and-tls.md)），要么用 JWE（第 6 章） |
| 「验过签名就等于完成验证」 | 签名只证明「签发方签的、没被改」；claims 是否过期、受众是否正确，都要显式校验（RFC 8725 §3.10 Do Not Trust Received Claims）——顺序见第 5 章 |

### 1.4 alg=none：什么时候「未签名」是合法的

**结论**：未签名 JWT 在协议层合法、在工程层默认禁止；「合法场景」被 RFC 8725 收窄到「已有其他端到端保护」。

**机制**：RFC 7519 §6（Unsecured JWTs）明确允许 `alg: none` 且签名为空串——场景是「JWT 内容由 JWT 之外的机制保护，比如外层结构上另有签名」。RFC 7519 §8（Implementation Requirements）甚至把 none 与 HS256 并列为「合规实现必须支持」的两个算法（RECOMMENDED 的是 RS256/ES256）。但 RFC 8725 §3.2（Use Appropriate Algorithms）补上了工程约束：

- 若 JWT 已被 TLS 等传输层端到端保护，使用 none 「可以是完全可接受的」；
- 库 **SHOULD NOT** 生成或消费 none 令牌，除非调用方显式要求。

**现实**：主流库把 none 从默认路径里摘掉了。jjwt 的解析器为它单开了显式方法——0.12.0 把 `parseClaimsJwt` 改名为 `parseUnsecuredClaims`（CHANGELOG 0.12.0 条目），签名与未签名从 API 上分流；普通的 `parseSignedClaims` 遇到 none 直接拒绝。多数语言的 JWT 库同样默认拒绝 none。

**边界与代价**：none 语义上等价于「未经保护的 JSON」，只适用于外层另有签名的场景或同一进程内的临时数据标记；浏览器场景几乎永远不该出现。

**追问：RFC 要求实现「必须支持 none」，不是自相矛盾吗？** 不矛盾——「库能处理」与「应用允许」是两层：库必须实现规范全部形态（互操作性），应用按 RFC 8725 白名单决定放开哪些。这是「规范完整性」与「安全默认值」分离的典型案例。

---

## 2. 结构与 claims

### 2.1 header：被低估的攻击面

| 字段 | 出处 | 作用 | 实践建议 |
| --- | --- | --- | --- |
| `alg` | RFC 7515 §4.1.1 | 签名算法标识 | 服务端必须白名单比对（RFC 8725 §3.1），见第 4 章 |
| `typ` | RFC 7515 §4.1.9 | 令牌类型，建议显式 `at+jwt` | RFC 8725 §3.11 推荐显式类型，防跨类型混用（cross-JWT confusion） |
| `kid` | RFC 7515 §4.1.4 | 密钥 ID，JWKS 选钥与轮换 | 只当查表键用，严禁拼接 SQL/路径（4.3） |
| `jku` / `jwk` / `x5u` | RFC 7515 §4.1.2/4.1.3/4.1.5 | 指向密钥的 URL 或内嵌公钥 | 默认忽略：信任的 JWKS 地址只能来自配置，不能来自令牌本身 |
| `cty` | RFC 7515 §4.1.10 | 内容类型，嵌套 JWT 标 `JWT` | 只在 JWE 包 JWS 时使用（第 6 章） |

### 2.2 registered claims 速查：语义与校验时机

RFC 7519 §4.1 定义了七个 registered claims，全部 OPTIONAL（§4.1 开头原文：「None of the claims defined below are intended to be mandatory to use or implement in all cases」）——**签名不会自动帮你校验它们**，验证方要逐项显式检查：

| Claim | 全名 | 语义（RFC 锚点） | 校验时机与规则 |
| --- | --- | --- | --- |
| `iss` | Issuer（§4.1.1） | 签发方标识，`stringOrURI`，大小写敏感 | 验签后比对期望值；多签发方系统用它路由信任（RFC 8725 §3.8） |
| `sub` | Subject（§4.1.2） | 主体（用户）标识 | 原文：「在签发方作用域内局部唯一，或全局唯一」；对业务它是外键，禁止直接当权限用 |
| `aud` | Audience（§4.1.3） | 接收方（资源服务器）标识，字符串或数组 | 原文：「每个预期处理方必须在 aud 中标识自己，否则 JWT MUST be rejected」——不校验 aud 是令牌跨服务重放的常见根源 |
| `exp` | Expiration Time（§4.1.4） | 过期时刻（NumericDate） | 原文：「当前时刻 MUST 在 exp 之前」；标准允许「通常不超过几分钟」的时钟偏差余量（leeway） |
| `nbf` | Not Before（§4.1.5） | 生效时刻 | 当前时刻必须 ≥ nbf；同样允许 leeway |
| `iat` | Issued At（§4.1.6） | 签发时刻 | 信息性为主；可加「不得在未来」的宽松校验 |
| `jti` | JWT ID（§4.1.7） | 令牌唯一 ID，大小写敏感 | 原文要求赋值方式保证「不同数据对象撞名的概率可忽略」；可用于防重放（配合黑名单，见 7.2） |

两个语义细节常被问倒：

- `stringOrURI`：值按字符串比较，但若长得像 URI（含 `:` 或 `/`）就按 URI 严格比较——`api://orders` 与 `api://Orders` 是不同受众（大小写敏感）。
- NumericDate 是**秒**不是毫秒。Java 侧最常见的 bug 是把 `System.currentTimeMillis()` 的 13 位毫秒直接拼进 JSON 的 `exp`（等于过期时间在公元 5 万年后，校验形同虚设）——jjwt 的 `expiration(Date)` 收毫秒并自己换算，手工拼 JSON 时必须除以 1000。

### 2.3 校验顺序与 leeway

**结论**：密码学校验先于语义校验，claims 校验必须显式逐项做；时间类校验统一配 leeway。完整流程与失败排查见第 5 章，这里先记住两条：alg 白名单在验签之前（否则等于用攻击者指定的算法先算一遍），exp/nbf 的判断要在验签通过之后（否则攻击者可以用假 claims 消耗你的 CPU）。

### 2.4 私有 claim 与命名冲突

RFC 7519 §4.2/4.3 把自定义 claim 分为两类：public claims（在 IANA 注册、或使用「冲突免疫」的名字）与 private claims（仅签发/验证双方约定）。风险与解法：

| 风险 | 表现 | 解法 |
| --- | --- | --- |
| 语义冲突 | 自己的 `role` 与某个库/中间件理解的 `role` 含义不同，链路上被误用 | 带命名空间前缀：`com.example.role`；或按 IANA 登记为 public claim |
| 覆盖 registered 语义 | 把 `sub` 塞设备 ID、把 `exp` 当「账户有效期」 | registered claim 名有固定语义，语义不同就换名字 |
| claims 当数据库用 | 塞几百个字段，令牌数 KB | 只放「标识 + 顶层授权信息」，细节回源查询（体积问题见 11.2） |

**追问：为什么不能用 `iat` 实现「签发后 5 秒内不许用」？** 那是 `nbf` 的语义——`iat` 是已发生的事实，`nbf` 才是生效门槛。用错 claim 名等于让库的默认校验逻辑失效，名字即契约。

---

## 3. 签名算法：HS256、RS256/ES256 与 EdDSA

### 3.1 对比表与选型结论

| 维度 | HS256（HMAC-SHA256） | RS256（RSA-PKCS1v1.5+SHA-256） | PS256（RSA-PSS） | ES256（ECDSA P-256） | EdDSA（Ed25519，RFC 8032；JWA 由 RFC 8037 登记） |
| --- | --- | --- | --- | --- | --- |
| 密钥类型 | 对称：签发方=验证方 | 非对称：私钥签、公钥验 | 同 RS256 | 同左 | 同左 |
| 验证方能否伪造令牌 | **能**（持密钥即持签名权） | 不能 | 不能 | 不能 | 不能 |
| 密钥分发 | 每个验证方都要拿到并保护签名密钥 | 公钥可公开（JWKS） | 同 RS256 | 同左 | 同左 |
| 签名长度 | 32 字节 | 256 字节（2048 位 RSA） | 同 RS256 | 64 字节（R‖S） | 64 字节 |
| 性能 | 最快（纯哈希） | 签名慢、验证快（公钥指数小） | 略慢于 RS256 | 签名快、验证中等 | 两端都快 |
| 密钥强度下限 | ≥ 256 位（RFC 7518 §3.2 MUST） | ≥ 2048 位（RFC 7518 §3.3 MUST） | 同左 | P-256 曲线 | Ed25519 |
| 典型场景 | 单体、签发与验证同信任域 | 多验证方/跨系统/对外 API | RSA 族新系统 | 移动端/IoT 关注体积 | 新系统且库支持齐备 |

**选型结论**：

1. **验证方数量 > 1，或任何一个验证方不可信（不该持签发权）：必须非对称。** HS256 在微服务里每复制一个验证方就多一份「可伪造全量令牌」的密钥副本，轮换还变成全集群联动。
2. **单体应用或签发方=唯一验证方：HS256 完全合理且最快**，别为了「看起来现代」引入非对称密钥管理。
3. RSA 族新系统可优先 **PS256**：PSS 对填充实现缺陷的容忍度更好，密钥分发与 RS256 相同；ECDSA 按 RFC 8725 §3.2 建议使用 RFC 6979 的确定性 k，规避 nonce 复用侧信道。
4. **无论选哪个都配算法白名单**（第 4 章）——算法对比解决「选哪个」，白名单解决「只允许选的那个」。

### 3.2 HS256 的两个硬性要求

RFC 7518 §3.2 对 HMAC 有两条 MUST：

1. **密钥长度 ≥ 哈希输出长度**（HS256 即 ≥ 32 字节）：原文「A key of the same size as the hash output (for instance, 256 bits for 'HS256') or larger MUST be used」。RFC 8725 §3.5 进一步禁止把人类可记忆的密码直接当 HMAC 密钥。
2. **比较必须常数时间**：验证时对计算结果与收到签名的比对「MUST be done in a constant-time manner to thwart timing attacks」。手写 `==`/逐字节短路比较是隐性时序侧信道，应交给库，或用 `MessageDigest.isEqual`（该实现为常数时间比较）。

jjwt 生成合规密钥的正确姿势（0.12+，`Jwts.SIG` 为算法注册表）：

```java
SecretKey key = Jwts.SIG.HS256.key().build();           // 256-bit 随机密钥
SecretKey key2 = Keys.hmacShaKeyFor(Decoders.BASE64.decode(secretString)); // 从既有材料恢复
```

### 3.3 kid 与 JWKS：非对称密钥的分发与轮换

非对称方案的关键工程问题不是算法，是**验证方怎么拿到可信的公钥**。标准答案是 JWK Set（RFC 7517）：签发方在固定 URL（约定俗成 `/.well-known/jwks.json`）发布公钥集合，每个 JWK 带 `kid`，令牌 header 也带 `kid`，验证方按 `kid` 查表：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant AS as 授权服务（签发方）
    participant RS as 资源服务（验证方）
    C->>AS: 登录，拿 access token（header 带 kid=2026-11）
    C->>RS: 携令牌调用受保护接口
    RS->>RS: 本地 JWKS 缓存查 kid
    RS->>AS: 未命中 → GET /.well-known/jwks.json 拉取并缓存
    AS-->>RS: JWK Set（含新公钥）
    RS->>RS: 按 kid 取公钥验签
```

工程要点：

- **轮换顺序**：先把新公钥放进 JWKS，再开始用新私钥签发（新旧 overlap 一个旧 TTL），最后摘旧公钥——顺序错了会出现「验证方拉不到新 kid 的公钥」或「旧令牌验不过」。
- **缓存与失效**：验证方不能每请求拉 JWKS，「kid 未命中再刷新」是标准做法。nimbus 的 `RemoteJWKSet` 自 v9.16 起提供连接/读取超时的系统属性（connect2id 官方文档），新版推荐 `JWKSourceBuilder` 配置缓存与重试。
- **kid 必须只当查表键**：严禁把 kid 拼进 SQL/文件路径/命令（4.3）。

### 3.4 纠正「哈希再哈希」类误用

一个流传很广的错误设计：签发方发「`token = base64url(claims) + "." + SHA256(claims)`」，以为哈希能防伪造。

**错在安全模型**：SHA-256 是无密钥运算，攻击者改完 claims 后可以自己重算一个新哈希，两段仍然「自洽」。防伪造的前提是「运算里有一份只有签发方持有的秘密」：

| 运算 | 谁能算 | 防伪造？ |
| --- | --- | --- |
| SHA-256(claims) | 任何人 | ❌ 只能防「意外损坏」，防不了「故意伪造」 |
| HMAC-SHA256(claims, secret) | 只有持密钥方 | ✅ 但对称：验证方也能签，要求所有验证方可信 |
| RSA/EC/EdDSA 签名(claims) | 只有持私钥方 | ✅ 非对称：验证方拿公钥只能验、不能签 |

**结论**：JWT 的防篡改来自「签名运算的密钥保密」，与 base64 编码、哈希单向性都无关——这也是为什么第 4 章的攻击全部围绕「让验证方用错误的方式应用密钥」展开。哈希、HMAC、数字签名的完整对比见兄弟专题 [密码学实践与坑](crypto-practice-and-pitfalls.md)。

---

## 4. 经典攻击与防御

### 4.1 alg=none 攻击：让库「验证」一个没有签名的令牌

**成因**：早期库把 header 里的 `alg` 当成指令——「header 说没签名，那就不验了」。攻击者把令牌改成 `header{alg:none}.payload.`（第三段为空），库直接返回 claims 通过验证。

2015 年 Tim McLean 的披露《Critical vulnerabilities in JSON Web Token libraries》一次性点名了多个库（node-jsonwebtoken、pyjwt、namshi/jose、php-jwt、jsjwt），none 攻击从此成为 JWT 安全的必修案例；同类算法混淆问题在后续披露中持续出现（如 PyJWT CVE-2017-11424）。

**防御**（RFC 8725 §3.1 Perform Algorithm Verification 的核心句）：

> 库必须允许调用方指定受支持的算法集合，且不得在密码学运算中使用集合之外的算法；库必须确保 header 中的 alg/enc 与实际执行的运算一致。

工程落地就是**白名单**：验证方写死「我只接受 RS256」，header 出现其他任何值直接拒绝——`alg` 不是「告诉服务端怎么验」的指令，而是「必须与期望一致」的断言。

### 4.2 HS/RS 算法混淆攻击：拿公钥当 HMAC 密钥

**机制**：服务端公钥本来就是公开的（设计如此）。攻击者下载 RS256 公钥，**把它当 HMAC 的 secret** 签一个 `alg: HS256` 的伪造令牌。存在混淆漏洞的验证方按 header 的 alg 选择 HMAC 校验，而它手里唯一的密钥恰好是那把公钥——验签通过：

```mermaid
flowchart LR
    A["攻击者<br/>下载公开的 RSA 公钥 K_pub"] --> B["用 K_pub 当 HMAC secret<br/>签 alg=HS256 的伪造令牌"]
    B --> C["验证方读 header alg=HS256<br/>用手里的密钥（恰好是 K_pub）算 HMAC"]
    C --> D{"签名匹配？<br/>匹配 → 伪造令牌通过"}
```

**根因**：验证方「有什么密钥就用什么算法」，违反 RFC 8725 §3.1 的后半句——「each key MUST be used with exactly one algorithm（每把密钥只能与唯一算法绑定）」。

**库的正确姿势**：

- **jjwt（0.12+）**：`verifyWith(key)` 按密钥类型绑定——传 `SecretKey` 只接受 HMAC 族、传 `PublicKey` 只接受对应签名族，key/alg 不匹配直接抛异常（README 还明确 `WeakKeyException` 会拦截不足 2048 位的 RSA 密钥）。
- **nimbus-jose-jwt（9.x+）**：`JWSVerificationKeySelector(expectedJWSAlg, keySource)` 把「期望算法」写进选钥器，算法不符的令牌在选钥阶段就被拒绝（connect2id 官方示例把这一步描述为防降级攻击的标准动作）。
- **Spring Security**：`NimbusJwtDecoder.withPublicKey(...)` / `withJwkSetUri(...)` 默认把允许算法固定为 RS256，需要时用 `.jwsAlgorithm(...)` 显式放宽——集成细节见兄弟专题 [Spring Security 实践](spring-security-practice.md)。

### 4.3 header 注入族：kid 与 jku

| 向量 | 机制 | 防御 |
| --- | --- | --- |
| kid 注入 | kid 被验证方拼进 SQL（`' OR '1'='1` 可匹配任意密钥）、文件路径或 shell 命令 | kid 只做精确查表键；RFC 8725 §2.9 把「服务器间接攻击」单列为威胁 |
| jku/jwk/x5u | 令牌自带「公钥下载地址」指向攻击者的 JWKS，验证方照单全收 | 忽略 header 内地址；JWKS URL 只从配置读 |
| 自定义 header 盲信 | `roles: admin` 之类自定义 header 被当权限用 | header 里的一切以验签通过为前提，验签前不解析、不信任 |

### 4.4 重放与跨类型混用

- **jti 重放**：签名与时效都合法的令牌被窃取后原样重发——JWT 本身拦不住（签名验得过去）。解法在服务端：`jti` 进黑名单/去重存储（7.2），或令牌绑客户端实例（sender-constrained：DPoP/mTLS，RFC 9700 §2.2.1）。
- **跨类型混用（cross-JWT confusion）**：RFC 8725 §2.8 把它定义为「替换攻击（§2.7）的特例」——比如把同一签发方的 ID Token 当 access token 送给某个 API，或把 A 系统的令牌投给 B 系统。四层防御分别对应 §3.8（校验 iss）、§3.9（校验 aud）、§3.11（显式 typ，access token 用 `at+jwt`——该形态出自 RFC 9068 的 OAuth 2.0 Profile for JWT Access Tokens）、§3.12（不同类型 JWT 用互斥的验证规则集）。只验签名不校验 iss/aud/typ 的服务端，对自家签发的所有令牌「一视同仁」——混淆攻击的全部前提就是这份一视同仁。

### 4.5 验证端最小代码：白名单怎么写

jjwt（0.12+；`parseSignedClaims` 取代旧 `parseClaimsJws`，CHANGELOG 0.12.0；README 当前示例版本 0.13.0，0.12.0 起最低要求 Java 8，0.14.0 起不向后兼容）：

```java
Jws<Claims> jws = Jwts.parser()
    .verifyWith(secretKey)                       // SecretKey → 只接受 HMAC 族（防 4.2 混淆）
    .clockSkewSeconds(60)                        // exp/nbf 的 leeway（见 5.2）
    .requireIssuer("https://auth.example.com")   // iss 白名单
    .requireAudience("api://orders")             // aud 白名单（require* 家族，见 JwtParserBuilder javadoc）
    .require("token_use", "access")              // 任意 claim 断言
    .build()
    .parseSignedClaims(token);                   // 签名/时间/断言任一失败即抛 JwtException
```

nimbus-jose-jwt（9.x+，官方 access token 校验示例要求 9.28+）：

```java
JWSAlgorithm expectedAlg = JWSAlgorithm.RS256;   // 白名单：唯一允许的算法
JWKSource<SecurityContext> keySource = JWKSourceBuilder
    .create(new URL("https://auth.example.com/jwks.json"))
    .retrying(true).build();

DefaultJWTProcessor<SecurityContext> processor = new DefaultJWTProcessor<>();
processor.setJWSKeySelector(new JWSVerificationKeySelector<>(expectedAlg, keySource));
processor.setJWSTypeVerifier(new DefaultJOSEObjectTypeVerifier<>(new JOSEObjectType("at+jwt")));
processor.setJWTClaimsSetVerifier(new DefaultJWTClaimsVerifier<>(
    "api://orders",                                                        // 期望 aud
    new JWTClaimsSet.Builder().issuer("https://auth.example.com").build(), // 精确匹配 claims
    new HashSet<>(List.of("exp", "sub")),                                  // 必须存在的 claims
    Collections.singleton("nonce")));                                      // 禁止出现的 claim（防类型混用）

JWTClaimsSet claims = processor.process(token, null);   // 失败抛 ParseException / BadJOSEException
```

两套 API 都把「期望算法、期望签发方、期望受众、期望类型」写成显式配置——这正是 RFC 8725 §3.1/3.8/3.9/3.11 的库侧化身。

---

## 5. 验证流程：从三段字符串到一次授权

### 5.1 全流程与每一步的失败原因

```mermaid
flowchart TD
    A["① 结构解析：三段 base64url"] --> B["② 算法白名单：alg ∈ 期望集合？"]
    B --> C["③ 验签：按白名单算法 + 绑定密钥"]
    C --> D["④ 时间类 claims：exp / nbf（±leeway）"]
    D --> E["⑤ 身份匹配：iss / sub / aud / typ"]
    E --> F["⑥ 业务校验：账户状态、scope、jti 黑名单"]
    F --> G["通过，放行请求"]
    B -. "不在白名单 → 直接拒绝，不验签、不解析 claims" .-> G
```

顺序原则：**密码学校验（②③）先于语义校验（④⑤⑥）**——RFC 8725 §3.10（Do Not Trust Received Claims）的实践版是「验签通过前，claims 只是一堆不受信的字节」。白名单（②）又必须先于验签（③）。

每一步的常见失败：

| 步骤 | 典型报错（jjwt / nimbus） | 常见根因 |
| --- | --- | --- |
| ① 解析 | `MalformedJwtException` / `ParseException` | 段数不对、含非法 base64url 字符、header 非法 JSON |
| ② 白名单 | 自定义拒绝 / `BadJOSEException` | 库升级引入新算法、迁移期新旧算法不一致 |
| ③ 验签 | `SignatureException` / `BadJOSEException` | 密钥不对、kid 未命中且 JWKS 未刷新、混淆漏洞被利用 |
| ④ 时间 | `ExpiredJwtException`、`PrematureJwtException`（jjwt）/ `BadJWTException`（nimbus） | 服务器时钟漂移、忘配 leeway、exp 单位写成毫秒 |
| ⑤ 匹配 | `IncorrectClaimException` / `MissingClaimException`（jjwt）/ `BadJWTException`（nimbus） | 未配期望 iss/aud；多环境共用一套校验配置 |
| ⑥ 业务 | 业务异常 | 黑名单存储不可达、账户已禁用但令牌未过期 |

注：nimbus 侧 claims 校验器同样支持时钟偏差配置（`DefaultJWTClaimsVerifier` 的 `DEFAULT_MAX_CLOCK_SKEW_SECONDS` 默认 60 秒，见 nimbus javadoc；升级版本时以所用版本文档为准）。

### 5.2 时钟偏差（leeway）：为什么必须有、设多少

分布式系统的时钟不可能完全同步，`exp` 卡在秒级边界时会出现「签发方认为没过期、验证方认为过期了」。RFC 7519 §4.1.4/§4.1.5 明确授权实现提供 leeway（原文「usually no more than a few minutes」）：

- **太小**（0~秒级）：集群偶发 401，难复现；
- **太大**（> 10 分钟）：过期令牌多活几分钟，撤销延迟同步放大；
- **常规取值**：30~120 秒，与 NTP 同步质量挂钩。

jjwt 的 `clockSkewSeconds(60)` 同时作用于 exp 与 nbf 的判断（README 示例即 3 分钟取值）。另一个工程要点：**leeway 是双向的**——它既容忍「刚过 exp 一会儿」，也意味着令牌要提前相应时间失效；吊销方案的一致性窗口要把这几十秒算进去（7.2）。

---

## 6. JWE 与嵌套 JWT：什么时候签名之外还要加密

**结论**：大多数场景只需要签名；需要 JWE 的是「令牌经过不可信中介、或必须离线携带敏感 claims」的少数场景。

**机制**：JWE（RFC 7516）把三段结构变成五段：`protected_header.encrypted_key.iv.ciphertext.tag`，算法分两层——`alg` 管密钥封装（RSA-OAEP、A128KW、ECDH-ES 等），`enc` 管内容加密（A128GCM、A256CBC-HS512 等）。RFC 7519 §8 规定：**加密支持是 OPTIONAL**——实现若提供，必须支持 RSA1_5（2048 位）、A128KW、A256KW、A128CBC-HS256、A256CBC-HS512，推荐 ECDH-ES+KW 与 A128GCM/A256GCM。嵌套 JWT（Nested JWT）= 先 JWS 签名、再把整个 JWS 作为 payload 做 JWE 加密，外层 header 标 `cty: JWT`。RFC 8725 §2.3 把「加密与签名的错误组合」单列为威胁：要么嵌套（JWS-in-JWE），要么明确只签名——「只加密不签名」会失去来源可验证性。

**什么时候真的需要 JWE**：

| 场景 | 为什么签名不够 |
| --- | --- |
| claims 含敏感 PII/医疗/财务信息，且令牌经浏览器等不可信中介转发 | TLS 只保护传输中的连接；中介（代理、前端 JS、日志）能看到明文 payload |
| 令牌要落盘（离线授权、设备间传递） | 签名不提供机密性，落盘即明文存储 |
| 多方场景中某接收方不应读到完整 claims | JWE 可按预期接收方分别加密 |

**为什么大多数 Web 场景不需要**：

1. 传输安全由 TLS 覆盖（分工见 [HTTPS 与 TLS](../network/https-and-tls.md)）——攻击者能看到 payload 的前提是攻破 TLS 或已持有令牌，后者意味着权限已经泄露，加密 claims 只是把问题挪走；
2. 服务间点对点传递时，两端本来就能读；
3. 真有「中介不可读」的需求，更常见的解法是 **reference token**（opaque token + 服务端 introspection，RFC 7662 模式）——把状态收回服务端，顺带解决吊销问题（第 7 章）。

**边界与代价**：JWE 增加密钥管理（封装密钥与内容密钥两层）、令牌体积与调试成本（日志里全是密文）；嵌套 JWT 的实现顺序（先签后加）在部分库中是易错点。

---

## 7. 注销与吊销难题

### 7.1 为什么无状态令牌天然无法撤回

**结论**：JWT 的验证是自包含的——验证方只需要令牌本身和（公）钥，不需要查任何服务端状态；因此「撤回」在验证路径上没有任何执行点。

Session 模式下「登出」是删除服务端的一条记录，下一个请求查无此记录，天然即时失效。JWT 模式下服务端没有这条记录：`exp` 是**签发时刻写死的承诺**，不是实时开关；签名验的是「没被改」，不是「还有效」。于是：

- 用户改密码，旧令牌照常可用到 exp；
- 管理员「踢下线」，踢不掉已经在客户端手里的令牌；
- 令牌泄露，撤销窗口 = 剩余 TTL。

这就是「无状态换扩展性」的价格标签。撤销延迟不是 bug 而是模型本身——能选择的只是把它压缩到多短（7.2）。

### 7.2 三种解法对比

| 方案 | 机制 | 一致性窗口 | 存储/查询代价 | 粒度 |
| --- | --- | --- | --- | --- |
| 短 TTL + 刷新令牌 | access 5~15 分钟；真撤销靠 refresh 端点拒绝 | ≤ access TTL | 无额外查询（refresh 时才查 AS） | 全网（改密后旧 access 自然到期） |
| jti 黑名单 | 登出/吊销时把 jti 写入带 TTL 的集合（Redis SET，TTL=令牌剩余寿命） | 写入完成即生效（毫秒级） | 每请求一次 Redis 查询；存储量=被吊销且未过期的令牌数 | 单个令牌 |
| 用户版本号（token version） | claims 带 `ver`；改密/全局登出时用户版本 +1 | 版本写入后即生效 | 每请求查一次版本（可短缓存；或网关集中查） | 某用户全部令牌 |
| 会话白名单 | 签发时登记会话，验证方（或网关）查「会话仍在册」 | 即时 | 每请求一次查询；存储=活跃会话 | 会话/设备级 |

工程上最常见的组合是「短 TTL + 黑名单」：平时零状态验证，登出/封禁这类低频事件才写黑名单；「改密码全下线」用版本号。jti 黑名单的 TTL 一定要设成令牌剩余寿命——活得比令牌久是纯浪费，活得短则出吊销缺口。

```java
// 版本号方案的最小骨架（伪代码）
// 签发：claims.put("ver", userRepo.tokenVersion(userId));
// 验证（验签与时间校验之后）：
long current = userTokenCache.tokenVersion(claims.getSubject());
if (current != claims.get("ver", Long.class)) {
    throw new TokenRevokedException("token version mismatch");
}
```

### 7.3 「JWT 状态化了还叫无状态吗」

**结论**：无状态不是布尔值，而是「哪条路径无状态」。准确的表述是：**JWT 把验证主路径做成无状态（验签不需要网络），但吊销控制路径依然是有状态的**（黑名单、版本号都是服务端状态）。

三个层次的辨析：

1. 纯无状态 JWT（零黑名单零版本号）在生产几乎不存在——审计与安全底线（改密全下线、封禁）通常不允许；
2. 加了黑名单后，验证路径多了一次 Redis 查询，「每请求都查」的方案在性能上已接近 Session 模式的「每请求查会话」——此时与 Session 的真实差异只剩**查什么**：会话表是全量活跃会话（必须强一致，丢了就掉登录），黑名单是异常令牌集合（缺失=放行，可容忍秒级延迟），弱一致的读路径才能放心加缓存、跨机房复制；
3. 所以「JWT 无状态」的真实收益边界是：**扩容不需要会话亲和，正常请求路径不需要强一致的分布式读，验证方与签发方零耦合**——而不是「服务端零状态、零存储」。

**追问：既然都要查 Redis，为什么不直接用 Session？** 见第 2 点：查询语义不同。黑名单查询通常命中率为 0 且否定结果可本地缓存；会话查询每次都必须命中且强一致。这是两种模型运维语义的本质区别，也是「JWT 状态化后仍然有意义」的论据。

---

## 8. 刷新令牌工程

### 8.1 为什么要 access/refresh 分离

**结论**：access 与 refresh 属于两种信任域——access 被大量资源服务频繁验证（泄露面大、必须短命），refresh 只回授权服务器验证（每次使用都是一个服务端校验点，可长命、可撤销）。

分离前的问题：一个长命 JWT 让「泄露概率 × 有效期」的乘积过大；一个短命 JWT 让用户频繁重新登录。分离后：

- **access**：短 TTL（分钟级）、无状态验证、泄露窗口小；
- **refresh**：长 TTL（天/周级）、**只在授权服务器校验**——AS 端每次都能做撤销检查、异常检测、重签发，这就是撤销锚点。

第 7 章的「撤销延迟」由此被压到 access TTL 以内；代价是 refresh 通道本身成为高价值目标——它的保护就是下一节。

### 8.2 rotation 与 reuse detection（RFC 9700）

RFC 9700（OAuth 2.0 Security Best Current Practice，2025 年 1 月发布）§2.2.2 对公共客户端给出二选一的 MUST（细则见 §4.14.2）：refresh token 必须 sender-constrained（mTLS [RFC 8705] 或 DPoP [RFC 9449] 绑定客户端实例），或采用 **refresh token rotation**——每次签发新 access token 都换发新 refresh token、作废旧 refresh token，并保留新旧关系；一旦攻击者与合法用户先后使用了同一个已轮换的令牌，必有一方提交的是作废令牌，AS 据此判定泄露并吊销当前活跃的 refresh token（攻击停止的代价是迫使合法用户重新走一遍授权）。

配套语义（同节）：

- **reuse detection**：同一 refresh token 第二次被使用 = 泄露信号 → 吊销该授权的全部活跃令牌（实现注：可将授权 ID 编码进 token，但必须保证其完整性，如签名）；
- 改密码、AS 端登出等安全事件：**MAY** 自动吊销 refresh token；
- 客户端长期不活跃：refresh token **SHOULD** 过期。

```mermaid
sequenceDiagram
    participant C as 合法客户端
    participant A as 攻击者
    participant AS as 授权服务器
    C->>AS: refresh(RT1)
    AS-->>C: access_token + RT2（RT1 作废）
    A->>AS: 重用被窃的 RT1（触发 reuse detection）
    AS-->>A: 拒绝：RT1 已作废
    AS->>AS: 判定泄露 → 吊销整条链的活跃令牌（RT2）
    C->>AS: refresh(RT2)
    AS-->>C: 拒绝：链已吊销，需重新授权
```

**代价与边界**：rotation 的误伤面是「网络重试」——客户端在响应丢失后重试旧 refresh token 会触发 reuse detection，把自己踢下线。缓解：客户端只在确认签发成功后才替换本地存储；AS 侧可对同一令牌的并发重复请求给一个短宽限期（部分实现提供）。另外 rotation 对**机密客户端**不是 MUST——RFC 9700 §2.2.2 只约束公共客户端，机密客户端靠 client_id/client_secret 与令牌绑定（RFC 6749）兜底，但 rotation 同样适用且多数实现默认开启。

### 8.3 公共 vs 机密客户端

| 维度 | 公共客户端（SPA、移动 App、CLI） | 机密客户端（服务端 Web 应用、BFF） |
| --- | --- | --- |
| 能否保密凭证 | 不能（代码可反编译、前端可见） | 能 |
| RFC 9700 §2.2.2 要求 | refresh token 必须 sender-constrained 或 rotation | 绑定客户端（RFC 6749），rotation 推荐适用 |
| refresh token 存储 | 尽量不进前端存储：放内存 + HttpOnly cookie，或走 BFF | 服务端 / HttpOnly cookie |
| 主流授权形态 | Authorization Code + PKCE（§2.1.1：公共客户端 MUST） | Authorization Code（PKCE RECOMMENDED） |

两个已死方案的里程碑：密码模式（ROPC）「MUST NOT be used」（§2.4）；隐式模式「SHOULD NOT」（§2.1.2）。SPA 的 token 管理与 BFF 模式展开见兄弟专题 [OAuth2 与 OIDC](oauth2-and-oidc.md)、[认证基础与 Session](auth-basics-and-session.md)。

---

## 9. 存储位置攻防

**结论**：没有一种浏览器存储能同时免疫 XSS 与 CSRF；选型等于选择「配哪套防御」，而不是找到「免费午餐」。

| 存储 | XSS 能偷走吗 | CSRF 面 | 跨域/多端便利 | 必配的防御 |
| --- | --- | --- | --- | --- |
| localStorage | **能**（同源 JS 可读，被偷走可长期滥用） | 不自动携带 → 天然免 CSRF | 最好（任意 header 携带） | CSP、输出转义、依赖审计；令牌最短化 |
| 非 HttpOnly cookie | 能（同上，且还会被自动带往第三方） | 自动携带 → **高** | 受 SameSite 限制 | XSS + CSRF 双套都要 |
| HttpOnly cookie | JS 读不到令牌本身（但 XSS 仍能在页面内当场冒用请求） | 自动携带 → **高** | 受 SameSite 限制 | CSRF token / SameSite / Origin 校验 + CSP |
| 内存变量 | 能读（运行中的恶意 JS 同样拿得到），但不落盘、刷新即失 | 不自动携带 | 需自建刷新逻辑 | 配合 HttpOnly 的 refresh cookie |

两层容易被忽略的深度：

1. **HttpOnly 不是 XSS 免死金牌**。它防的是「把令牌偷走带走」（持久化滥用），防不了「XSS 在受害者页面里当场以受害者身份发请求」——后者根本不需要令牌离开页面。所以 HttpOnly cookie 方案的 XSS 防御（CSP/转义）一样不能省。
2. **localStorage 方案「免 CSRF」是真的，但只是把攻击面从 CSRF 换成了 XSS**。CSRF 防御（SameSite、CSRF token、Origin/Referer 校验——攻防细节见 [同源策略、CORS 与常见网络攻击](../network/cors-and-web-network-security.md)）是成体系的、可加白名单的；XSS 防御是对抗性的、永远有残余风险。这种防御成熟度的不对称，是「BFF + HttpOnly」成为浏览器端主流建议的原因之一。

Cookie 属性（Secure/Path/Domain/SameSite/Partitioned）与第三方 Cookie 现状不在本文展开，见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)；登出时配合 `Clear-Site-Data` 清理浏览器侧数据同见其 7.4 节。

---

## 10. Session vs JWT 选型

### 10.1 决策树

```mermaid
flowchart TD
    S["新系统要做认证态"] --> A{"需要即时撤销/集中踢人？"}
    A -->|是| S1["服务端 Session，或 opaque token + introspection<br/>（JWT 不是这里的答案）"]
    A -->|否| B{"验证方 > 1 或跨系统/跨域/多端？"}
    B -->|否| S2["单体短会话：Session 足矣<br/>为「现代」引入 JWT 是负资产"]
    B -->|是| C{"接受撤销延迟 = access TTL？"}
    C -->|否| S3["JWT + 版本号/黑名单（承认状态化）<br/>或进一步缩短 access TTL"]
    C -->|是| D{"claims 敏感且经不可信中介？"}
    D -->|是| S4["JWE 嵌套，或改用 reference token"]
    D -->|否| S5["短 access JWT + rotation refresh<br/>+ 显式算法白名单 —— 标准形态"]
```

### 10.2 对比表

| 维度 | 服务端 Session | JWT（标准形态：短 access + refresh） |
| --- | --- | --- |
| 撤销 | 删除即失效 | 延迟 = TTL，或加状态（黑名单/版本号） |
| 每请求成本 | 一次会话查询（Redis RTT） | 一次验签（CPU，本地密钥/缓存公钥）+ 可选黑名单查询 |
| 水平扩展 | 需共享存储或粘性会话 | 验证路径天然无状态；吊销路径有状态 |
| 跨系统信任 | 各系统共享会话存储（耦合） | 非对称签名 + JWKS，验证方零耦合 |
| 多端/原生 App | Cookie 模型不适用 | `Authorization: Bearer` 直通（RFC 6750；报文细节见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) 7.1） |
| 体积 | Cookie 只放 ID，几个字节 | 数百字节~数 KB，进每个请求的 header（见 11.2） |
| 网关/服务间透传 | 需要透传会话引用或反查 | claims 自带身份，网关可本地解析（注意：解析≠校验，透传前仍需完整验证） |
| 审计/在线列表 | 服务端有全部活跃会话 | 没有天然清单，需白名单方案补充 |

### 10.3 什么时候不该用 JWT

1. **需要即时撤销**：封禁、风控、支付类系统——撤销延迟是不可接受的产品语义；
2. **服务端要集中控制会话**：在线设备管理、单点登出、会话审计报表；
3. **单体 + 短会话**：引入 JWT 得到的只有复杂度（签发、轮换、吊销三套机制），换不来任何扩展性收益；
4. **令牌想携带大量业务数据**：签名后不可变，任何变更都要重签发——那是在用令牌模拟一个分布不出去的数据库。

「无状态」的真实收益边界（呼应 7.3）：免会话亲和、正常路径弱一致读、验证方零耦合。超出这三条的期望，都会在吊销那一节变成账单。

---

## 11. 边界与生态

### 11.1 PASETO：一句话

PASETO 主张用「版本化协议」取代算法协商（v1/v2/v4 各绑定一组固定算法，local/public 语义分离），从机制上消灭 alg 混淆类错误；社区争议点在于：JWT 的多数事故源于**库的默认行为与集成错误**，而非「标准允许选算法」本身——知道它存在、理解它的批评点即可。

### 11.2 体积与 header 膨胀

JWT 的体积下限由签名与 claims 决定：RS256 签名段约 342 字符，ES256/EdDSA 约 86 字符；claims 塞入用户资料后轻松过 KB。两条工程红线：

- **Cookie 路径**：浏览器单 Cookie 约 4 KB 上限，JWT 放 Cookie 极易触顶；历史 Cookie 叠加后请求头超限直接 431/400——排查与治理见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) 8.4；
- **每请求的头部成本**：大令牌进每个请求的 header，即使 HPACK 压缩，也在压缩表命中率与网关内存上放大。

实践规则：claims 只放标识与顶层授权信息（`sub`、`scope`、`ver`、`exp`…），用户资料回源查询；确实需要粗粒度权限透传（网关免查库）时，权衡「令牌变大」与「每请求一次查询」——这本质上是把 7.2 的存储代价换成了体积代价。

### 11.3 版本基线小结（核验于 2026-11-30）

| 依赖 | 本文示例基线 | 当前状态 |
| --- | --- | --- |
| jjwt | 0.12+（`parseSignedClaims` / `Jwts.SIG` / `verifyWith` API 面） | README 示例 0.13.0；CHANGELOG 顶端 0.14.0（0.12.0 起最低 Java 8，0.14.0 起不向后兼容） |
| nimbus-jose-jwt | 9.x（官方 access token 校验示例要求 9.28+） | 主线已到 10.10（javadoc.io 当前版本） |

---

## 12. 高频面试追问集

**Q1：JWT 为什么无法即时撤销？怎么补救？**
期望答案：验证自包含（令牌+密钥即完成验证），撤销在验证路径上没有执行点；exp 是签发时刻的承诺不是实时开关。补救三件套：短 TTL + refresh（延迟=TTL）、jti 黑名单（即时、单令牌粒度、每请求一次查询）、用户版本号（即时、全下线粒度）。生产通常是短 TTL + 黑名单/版本号的组合——并承认这已经是「状态化」。

**Q2：JWT 是加密的吗？谁能看到 payload？**
期望答案：不是。payload 只是 base64url 编码，任何持有令牌者（及一切中介）都可解码。机密性要么靠 TLS（传输中），要么靠 JWE/嵌套 JWT（端到端）。claims 里永远不要放敏感明文。

**Q3：HS256 和 RS256 怎么选？微服务之间互调怎么办？**
期望答案：看验证方数量与信任模型——每个 HS256 验证方都持签名权，验证方多或不可信就必须非对称（RS256/PS256/ES256）+ JWKS 分发；单体或同信任域 HS256 更快更简单。微服务常用形态：签发方独立（认证服务），资源服务只持公钥，经网关统一验证或各服务本地验。

**Q4：alg=none 攻击和算法混淆攻击的根因是什么？库层怎么防？**
期望答案：根因都是「信任了攻击者可控的 header alg」——none 是库按 header 放弃验证；混淆是库按 header 选算法，把公钥当 HMAC 密钥。防御 = RFC 8725 §3.1 白名单：调用方显式指定期望算法、库校验 alg 一致性、每把密钥只绑一种算法（jjwt 的 verifyWith 按密钥类型绑定、nimbus 的 JWSVerificationKeySelector 写死期望算法）。

**Q5：access/refresh 为什么要分离？rotation 是什么、检测到重用怎么办？**
期望答案：分离把「高泄露面」与「长有效期」拆到两个信任域——access 短命且无状态验证，refresh 只回 AS 校验（每次使用都有撤销点）。RFC 9700 §2.2.2（细则 §4.14.2）：公共客户端 refresh 必须 sender-constrained 或 rotation；rotation 每次刷新换新 token，旧 token 被重用即判定泄露、吊销整条链。注意网络重试的误伤（确认签发后再替换本地存储 / AS 侧宽限期）。

**Q6：token 放 localStorage 还是 HttpOnly cookie？**
期望答案：没有免费午餐——localStorage 免 CSRF 但 XSS 全暴露；HttpOnly cookie 防「偷走令牌」但 CSRF 面回来（必须配 SameSite/CSRF token），且 XSS 仍能在页面内冒用。主流建议：access 放内存、refresh 放 HttpOnly+Secure+SameSite 的独立路径 cookie，配合 CSP 与 CSRF 防御；纯 API + localStorage 场景必须把 XSS 防御当一级工程。

**Q7：JWT 加了黑名单还叫无状态吗？**
期望答案：无状态是路径属性不是布尔值——验证主路径（验签）无状态，吊销控制路径有状态。与 Session 的真实差异在「查什么」：会话表强一致、黑名单弱一致且否定结果可缓存。真实收益边界：免会话亲和、正常路径弱一致读、验证方零耦合；不是零存储。

**Q8：claims 校验顺序？时钟偏差怎么办？**
期望答案：结构解析 → 算法白名单 → 验签 → exp/nbf（±leeway）→ iss/aud/typ → 业务校验——密码学先于语义，白名单先于验签。时钟偏差用 leeway（RFC 7519 允许「几分钟内」），jjwt 配 clockSkewSeconds（exp/nbf 共用）；太小偶发 401、太大放大撤销延迟，常规 30~120 秒。注意 NumericDate 是秒不是毫秒。

**Q9：只验签名不校验 iss/aud/typ 行不行？**
期望答案：不行，这是 cross-JWT confusion（RFC 8725 §2.8）的全部前提——同一签发方的 ID Token、access token、其他系统的令牌可能签名全部合法。四层校验：iss（§3.8）、aud（§3.9，不在 aud 里必须拒绝）、显式 typ 如 at+jwt（§3.11）、不同类型 JWT 用互斥验证规则（§3.12）。

**Q10：什么时候不该用 JWT？**
期望答案：需要即时撤销/踢人、服务端集中会话控制与审计、单体短会话、令牌需要携带频繁变更的业务数据。这些场景 Session 或 opaque token + introspection 更合适——能主动说出「不该用」的理由，比背十个特性更能体现判断力。

---

## 13. 参考资料

规范：

- RFC 7519 · JSON Web Token（JWT）：<https://www.rfc-editor.org/rfc/rfc7519.html>（§4.1 registered claims、§6 Unsecured JWTs、§8 Implementation Requirements）
- RFC 7515 · JSON Web Signature（JWS）：<https://www.rfc-editor.org/rfc/rfc7515.html>（§4.1 header 参数、§7.2 JSON 序列化）
- RFC 7516 · JSON Web Encryption（JWE）：<https://www.rfc-editor.org/rfc/rfc7516.html>
- RFC 7517 · JSON Web Key（JWK）：<https://www.rfc-editor.org/rfc/rfc7517.html>
- RFC 7518 · JSON Web Algorithms（JWA）：<https://www.rfc-editor.org/rfc/rfc7518.html>（§3.2 HMAC 密钥长度与常数时间比较、§3.3 RSA ≥ 2048）
- RFC 8725 · Best Current Practices for JWT：<https://www.rfc-editor.org/rfc/rfc8725.html>（§3.1 算法验证、§2.7/2.8 替换与跨类型混淆、§3.11 显式类型）
- RFC 9700 · Best Current Practice for OAuth 2.0 Security：<https://www.rfc-editor.org/rfc/rfc9700.html>（§2.2.2/§4.14 refresh token 保护与 rotation、§2.1.2 implicit 弃用、§2.4 ROPC 禁用）
- RFC 8032（Ed25519）/ RFC 8037（OKP 密钥类型与 EdDSA 在 JOSE 中的登记）

库与示例（本文 API 均对照下列官方文档核验，2026-11-30）：

- jjwt GitHub（README 构建与解析示例、CHANGELOG 0.12.0 API 改名、0.14.0 版本说明）：<https://github.com/jwtk/jjwt>
- nimbus-jose-jwt · JWT with RSA signature 示例（SignedJWT.parse / RSASSAVerifier）：<https://connect2id.com/products/nimbus-jose-jwt/examples/jwt-with-rsa-signature>
- nimbus-jose-jwt · Validating JWT access tokens 示例（JWSVerificationKeySelector / DefaultJWTClaimsVerifier / at+jwt）：<https://connect2id.com/products/nimbus-jose-jwt/examples/validating-jwt-access-tokens>

攻击史与生态：

- Tim McLean · Critical vulnerabilities in JSON Web Token libraries（2015，alg=none 与算法混淆的首次系统披露）：<https://auth0.com/blog/critical-vulnerabilities-in-json-web-token-libraries/>
- 本文实测：openssl HS256 造签与解码（macOS 自带 openssl，2026-11-30）

兄弟专题：

- [认证基础与 Session](auth-basics-and-session.md)（Session 模型与本文对照）
- [OAuth2 与 OIDC](oauth2-and-oidc.md)（签发流程、PKCE、BFF）
- [SSO 与身份联邦](sso-and-identity-federation.md)
- [访问控制与 RBAC](access-control-and-rbac.md)（claims 与权限模型的分工）
- [密码与凭证存储](password-and-credential-storage.md)
- [OWASP 与服务端安全](owasp-and-server-side-security.md)
- [密码学实践与坑](crypto-practice-and-pitfalls.md)（哈希/HMAC/签名基础）
- [API 安全设计](api-security-design.md)
- [Spring Security 实践](spring-security-practice.md)（NimbusJwtDecoder 集成）
- [同源策略、CORS 与常见网络攻击](../network/cors-and-web-network-security.md)（CSRF 攻防细节）
- [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)（Cookie 属性、431、Clear-Site-Data）
- [HTTPS 与 TLS](../network/https-and-tls.md)（传输层加密与本篇的分工）

---

## 附：一页速记

**结构与语义**

1. JWT 是令牌格式不是认证协议；payload 仅 base64url 可读，机密性归 TLS 或 JWE。
2. 分层：JWS 签名 / JWE 加密 / JWK 密钥 / JWA 算法 / JWT claims——日常说的 JWT ≈ JWS 形态。
3. registered claims 全部 OPTIONAL：iss/sub/aud/exp/nbf/iat/jti 都要显式校验；aud 不匹配 MUST 拒绝；NumericDate 是秒不是毫秒。
4. alg=none 协议合法（RFC 7519 §6/§8）但工程默认禁止（RFC 8725 §3.2）；jjwt 需显式 `parseUnsecuredClaims` 才接受。

**签名与攻击**

5. 算法选型看验证方数量与信任：>1 或不可信 → 非对称 + JWKS；单体 → HS256 也好。
6. HMAC 密钥 ≥ 哈希输出（HS256 ≥ 32 字节）且常数时间比较；RSA ≥ 2048 位；裸哈希无密钥、防不了伪造，签名才行。
7. 经典攻击三连：alg=none、HS/RS 混淆（公钥当 HMAC 密钥）、kid/jku 注入——根因全是「信了 header」。
8. 防御 = RFC 8725 §3.1 白名单：显式期望算法 + alg 一致性校验 + 每密钥只绑一种算法（jjwt `verifyWith` / nimbus `JWSVerificationKeySelector`）。

**验证与吊销**

9. 验证顺序：解析 → 白名单 → 验签 → exp/nbf（±leeway）→ iss/aud/typ → 业务；密码学先于语义。
10. 吊销三解法：短 TTL + refresh（延迟=TTL）/ jti 黑名单（即时、单令牌）/ 用户版本号（即时、全下线）；生产几乎都是「半状态」。
11. refresh 是撤销锚点：RFC 9700 §2.2.2 公共客户端必须 rotation 或 sender-constrained；重用检测触发整链吊销。

**存储与选型**

12. 存储没有免费午餐：localStorage 免 CSRF 但怕 XSS；HttpOnly cookie 防偷走但怕 CSRF——两套防御都不能省。
13. Session vs JWT 四问：要即时撤销？验证方唯一？单体短会话？claims 常变？——任一为是，别用 JWT。
14. 无状态的真实收益 = 免亲和 + 正常路径弱一致 + 验证方零耦合；不是零存储。

**一句话**

> JWT 把会话状态从服务端搬进一个带签名的字符串里——理解了「签名换来无状态、状态换不来撤销」，就理解了它所有优势与所有事故。
