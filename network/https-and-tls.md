# HTTPS 与 TLS：握手、证书链与前向安全

> 一句话概括：HTTPS 不是「给 HTTP 加个 S」，而是用 TLS 在不可信网络上临时协商出一把只有两端知道的对称密钥，再用一张能一路追到信任锚的证书证明「对面是谁」；握手协议、证书链、前向安全与吊销机制共同决定了这套信任在什么条件下成立、在什么条件下会悄悄失效。

预计阅读时间：大约 75 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

本文以 TLS 1.2（RFC 5246）、TLS 1.3（RFC 8446）、X.509 证书（RFC 5280）与 CA/Browser Forum Baseline Requirements 为基线，密钥交换以 X25519/ECDHE 及 X25519MLKEM768 混合组为参照。命令输出取自 2026 年 11 月 30 日、macOS 26.3 + OpenSSL 3.6.2 对 `www.cloudflare.com` 的真实连接；证书有效期、吊销与浏览器行为以 2026 年 11 月的公开规则为准。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 HTTPS | 第 1 章、第 3.1~3.6 节、第 9 章前 4 问 | 说清 HTTPS 解决了什么、证书里有什么、浏览器为什么会提示「不安全」 |
| 中级 / 日常开发与运维 | 第 2 章、第 4~5 章、第 6.1~6.4 节 | 能完整复述 TLS 1.2/1.3 握手、密钥派生、证书链验证与部署要点 |
| 高级 / 面试与故障排查 | 第 3.3、3.9 节、第 5.3~5.5 节、第 7 章 | 0-RTT 重放、HRR、吊销空窗、链不全、SNI 泄漏、降级攻击的因果链 |
| 资深 / 选型与架构 | 第 6.5~6.6 节、第 8 章、附：一页速记 | TLS 终止位置、mTLS、QUIC、后量子迁移与「什么时候不该上」的判断 |

目录：

1. HTTP 为什么不安全，HTTPS 到底加了什么
2. 密码学地基：只讲 TLS 用到的
3. 证书与 PKI
4. TLS 1.2 握手
5. TLS 1.3 握手
6. 部署与运维
7. 攻击与故障
8. 选型与追问
9. 高频追问集
10. 参考资料
11. 附：一页速记

---

## 1. HTTP 为什么不安全，HTTPS 到底加了什么

### 1.1 明文协议的三个缺失

**结论**：HTTP 本身没有任何传输层安全能力，它假设「网络是可信的」，而互联网恰恰不是。

| 缺失 | 具体表现 | 攻击后果 |
| --- | --- | --- |
| 机密性 | 请求行、头、Cookie、Body 全部明文 | 同一 Wi-Fi、运营商、代理都能看到密码与会话 Cookie |
| 完整性 | 没有 MAC 或签名，中间人可改任意字节 | 注入脚本、篡改下载内容、把转账账号替换掉 |
| 身份认证 | 客户端只连 IP:port，不验证「对面是谁」 | DNS 污染、ARP 欺骗、伪造热点都能冒充站点 |

一个常见误解是「HTTP 没有加密，所以只影响登录页」。实际上任何带 Cookie 的请求都等价于凭据：攻击者拿到会话 Cookie 就能直接重放，不需要知道密码。这也是 Session Hijacking 至今仍是最经典的 Web 攻击之一。

### 1.2 HTTPS 的定义

**结论**：HTTPS = HTTP + TLS。TLS 在 TCP 之上提供三件事：机密性（AEAD 加密）、完整性（AEAD 认证标签）、身份认证（X.509 证书链）。HTTP 的语义、方法、状态码、缓存规则完全不变。

```
应用层   HTTP/1.1、HTTP/2           HTTP/3
              │                       │
安全层     TLS 1.2 / TLS 1.3      QUIC + TLS 1.3
              │                       │
传输层       TCP                     UDP
              │                       │
网络层       IP                      IP
```

注意两点：

- **TLS 不是「加密 HTTP」那么简单**。它先完成握手（协商算法、交换密钥、验证证书），再进入记录层（record layer）加密应用数据；HTTP 只是跑在记录层之上的第一个用户。
- **HTTP/3 没有独立的 TLS 记录层**。QUIC 在 RFC 9001 中把 TLS 1.3 握手装进 QUIC 的 CRYPTO 帧，用 TLS 导出密钥，再由 QUIC 自己的包保护机制加密数据。所以「HTTP/3 内置 TLS 1.3」成立，但「HTTP/3 跑在 TLS 记录层上」不成立。

| 维度 | HTTPS over TCP | HTTPS over QUIC（HTTP/3） |
| --- | --- | --- |
| 传输 | TCP | UDP |
| TLS 版本 | 1.2 或 1.3 | 只能 1.3 |
| 握手 RTT | TCP 1 RTT + TLS 1~2 RTT | QUIC 1 RTT（含 TLS），恢复可 0-RTT |
| 队头阻塞 | TCP 层存在 | 流级隔离，无跨流队头阻塞 |
| 中间盒兼容 | 成熟 | UDP 可能被阻，需回退 |

### 1.3 TLS 依赖 TCP 带来的代价

TLS 1.2/1.3 over TCP 的握手延迟可以精确算出来：

- 新建连接：TCP 三次握手 1 RTT，TLS 1.2 完整握手 2 RTT，TLS 1.3 完整握手 1 RTT。首字节前分别要 3 RTT 与 2 RTT。
- 会话恢复：TLS 1.2 缩略握手 1 RTT；TLS 1.3 PSK 恢复 1 RTT，0-RTT 可在 TCP 建立后立刻带数据。

跨洲 RTT 150 ms 时，TLS 1.2 新建连接光握手就 450 ms，TLS 1.3 降到 300 ms。这也是 HTTP/3 把传输与安全握手合并的直接动机；TCP 握手与状态机的细节见 [TCP 三次握手与状态机](tcp-handshake-and-state-machine.md)。

### 1.4 边界：HTTPS 不保护什么

HTTPS 不防应用层漏洞（XSS、SQL 注入、越权、SSRF 与 TLS 无关）；不防服务器被攻陷，攻击者拿到明文与私钥后 TLS 只是被动记录；不隐藏「你访问了谁」，SNI、DNS 查询、目标 IP、流量大小与时间仍然可见，ECH 只能部分缓解；不保证内容可信，钓鱼站也能申请 DV 证书，锁图标只证明「域名与证书匹配」；终止点之后是明文，CDN/LB 解密后到源站若不再加密，内网嗅探依然能拿到数据。

---

## 2. 密码学地基：只讲 TLS 用到的

### 2.1 对称加密：数据面唯一现实的选择

**结论**：TLS 记录层只用 AEAD（带关联数据的认证加密），因为它一次运算同时给出机密性与完整性，避免了「先 MAC 再加密」的组合陷阱。

| 算法 | 密钥/Nonce | 特点 | TLS 中的位置 |
| --- | --- | --- | --- |
| AES-128-GCM | 16 B / 12 B | 有 AES-NI 时极快，硬件普及 | TLS 1.2/1.3 主力 |
| AES-256-GCM | 32 B / 12 B | 更强密钥，性能略低 | 高安全场景、TLS 1.3 |
| ChaCha20-Poly1305 | 32 B / 12 B | 无 AES 硬件时快，抗时序攻击 | 移动端、TLS 1.2/1.3 |
| AES-128-CCM | 16 B / 12 B | 轻量，IoT | TLS 1.3 可选 |

GCM 的 nonce 绝不能重复：同一密钥下 nonce 复用会直接泄漏认证密钥，进而可伪造任意密文。TLS 用 64 位序列号构造 nonce（TLS 1.2 显式 8 字节 + 4 字节盐；TLS 1.3 由 IV 与序列号异或），并在密钥用量接近上限时触发 KeyUpdate。

### 2.2 非对称：只用来解决「密钥分发」和「身份」

**结论**：非对称运算比对称慢几个数量级，TLS 只用它做两件事——握手时协商出对称密钥（密钥交换），以及用证书私钥证明身份（数字签名）。真正传数据时一律回到对称加密。

| 用途 | 算法 | TLS 1.2 | TLS 1.3 | 说明 |
| --- | --- | --- | --- | --- |
| 密钥交换 | ECDHE（X25519、P-256） | 支持 | 唯一允许的 (EC)DHE | 临时密钥，提供前向安全 |
| 密钥交换 | FFDHE（2048/3072/4096） | 支持 | 支持 | 兼容老客户端，性能差 |
| 密钥交换 | RSA（PKCS#1 v1.5） | 支持 | 已删除 | 无前向安全，已被淘汰 |
| 身份签名 | RSA-PSS / RSA PKCS#1 v1.5 | 支持 | PSS（CertificateVerify） | 证书链仍可用 PKCS#1 v1.5 |
| 身份签名 | ECDSA P-256/P-384 | 支持 | 支持 | 证书更小、握手更快 |
| 身份签名 | Ed25519 | 视实现 | 支持 | 内部 PKI 常见，公共 Web PKI 仍以 RSA/ECDSA 为主 |

### 2.3 哈希、HMAC 与 KDF

- **哈希**：SHA-256/SHA-384 用于握手 transcript、证书指纹、HKDF。MD5/SHA-1 在 TLS 1.3 与公共证书中已被淘汰。
- **HMAC**：用哈希构造带密钥的 MAC，TLS 的 Finished 消息、TLS 1.2 的 PRF、TLS 1.3 的 HKDF 都建立在它之上。
- **KDF**：把「一个共享秘密」扩展成「多把用途隔离的密钥」。TLS 1.2 用 PRF（P_hash + HMAC），TLS 1.3 用 HKDF-Extract / HKDF-Expand（RFC 5869），并额外定义 `HKDF-Expand-Label`：

```text
HKDF-Expand-Label(Secret, Label, Context, Length) =
    HKDF-Expand(Secret, HkdfLabel, Length)

HkdfLabel = struct {
    uint16 length;
    opaque label<7..255> = "tls13 " + Label;
    opaque context<0..255>;
}
```

标签前缀 `tls13 ` 是协议规定，不是命名习惯。它保证同一份密钥材料在不同用途（key、iv、finished、resumption）之间不会互相推导。

### 2.4 为什么必须混合加密

**结论**：对称加密解决「快」，非对称解决「怎么在不安全信道上安全地共享一把密钥」，两者缺一不可。

一组直观数量级：AES-GCM 在带 AES-NI 的 CPU 上可达 GB/s 级；RSA-2048 私钥运算每秒只能做几千次，ECDHE 也只有数万次。若用非对称加密直接加密 1 MB 网页，CPU 成本会比对称方案高四到五个数量级。因此 TLS 的固定套路是：

1. 非对称握手：ECDHE 交换出 32 字节共享秘密；
2. KDF 扩展：派生出客户端/服务端各自的写密钥与 IV；
3. 对称记录层：后续所有应用数据走 AEAD。

### 2.5 前向安全

**结论**：前向安全（Forward Secrecy，PFS）指「长期私钥以后泄露，也不能解密过去录下的会话」。TLS 1.3 在不使用 PSK 的证书握手时强制 (EC)DHE，正是为了把这条性质变成默认值（PSK-only 恢复是例外，不具备前向安全）。

ECDHE 的密钥对是每次握手临时生成的：

```text
客户端临时私钥 a，公钥 A = aG
服务端临时私钥 b，公钥 B = bG
双方共享秘密 = aB = bA = abG
会话结束，a 与 b 被丢弃
```

攻击者即使日后拿到服务器证书私钥，也只能伪造新连接，无法从录制的流量里还原当时的 `abG`。反观 RSA 密钥交换：客户端用服务器证书公钥加密 pre-master secret，服务器用长期私钥解密；一旦私钥泄露，所有历史流量都能解。

| 维度 | RSA 密钥交换 | ECDHE 密钥交换 |
| --- | --- | --- |
| 前向安全 | 无 | 有 |
| 服务器私钥泄露后果 | 历史会话全解密 | 只能冒充新连接 |
| 握手签名 | 不需要 ServerKeyExchange 签名 | 需要签名证明临时参数归属 |
| 主要攻击面 | Bleichenbacher/ROBOT 填充预言 | 曲线实现与随机数质量 |
| TLS 1.3 | 已删除 | 唯一选择 |

边界也要说清：PFS 不保护「会话建立时已被中间人」「终端被控」「0-RTT 数据被重放」；TLS 1.2 的会话票据若票据密钥泄露，攻击者能解密票据里的 master secret，从而解密对应会话，所以票据密钥必须定期轮换。

### 2.6 2026 年的新变量：后量子混合密钥交换

**结论**：到 2026 年，主流浏览器已经默认使用 `X25519MLKEM768` 混合组；它把 X25519 与 ML-KEM-768 拼接，只要其中一个不被攻破，会话密钥就安全。这防的是「现在录流量、等量子计算机成熟再解密」（harvest now, decrypt later）。

真实握手已经能看到它：

```text
# 环境：macOS 26.3，OpenSSL 3.6.2，2026-11-30
$ openssl s_client -connect www.cloudflare.com:443 \
    -servername www.cloudflare.com -brief
Connecting to 104.16.123.96
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=www.cloudflare.com
Hash used: SHA256
Signature type: ecdsa_secp256r1_sha256
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
DONE
```

2026 年：Chrome 131+、Firefox 132+、Safari 26+ 默认启用；[IMC 2026](https://arxiv.org/html/2607.29005v1) 测量显示，2026 年 3 月约 49% 的响应域名默认协商后量子组；[Cloudflare](https://blog.cloudflare.com/post-quantum-visibility/) 称约 70% 浏览器流量已用混合 ML-KEM。它只保护密钥交换，证书签名仍是 RSA/ECDSA，后量子证书仍属实验；代价是 ClientHello 变大（ML-KEM-768 公钥约 1.2 KB），可能触发 HRR 与分片。

---

## 3. 证书与 PKI

### 3.1 X.509 证书的关键字段

**结论**：证书本质是「CA 用私钥签名的公钥与身份绑定声明」。浏览器验证的不是「证书内容对不对」，而是「这条签名链能不能走到我信任的根」。

| 字段/扩展 | 作用 | 验证时的意义 |
| --- | --- | --- |
| `subject` | 证书主体（CN、O、C） | 仅作展示，域名匹配看 SAN |
| `issuer` | 签发者 DN | 用于构建链 |
| `validity` | notBefore / notAfter | 当前时间必须落在区间内 |
| `subjectPublicKeyInfo` | 公钥与算法 | 用于验证下一级签名或握手签名 |
| `basicConstraints` | `CA:TRUE/FALSE`、`pathLenConstraint` | 决定能否作为中间 CA、还能签几层 |
| `keyUsage` | `keyCertSign`、`digitalSignature` 等 | CA 证书必须能签证书 |
| `extendedKeyUsage` | `serverAuth`、`clientAuth` | 决定证书用途 |
| `subjectAltName` | DNS/IP/URI 列表 | **域名匹配的唯一依据** |
| `authorityInfoAccess` | OCSP URL、caIssuers URL | 在线查吊销、补拉中间证书 |
| `crlDistributionPoints` | CRL URL | 下载吊销列表 |
| `certificatePolicies` | DV/OV/EV 策略 OID | CA/B 合规与审计 |
| `TLS Feature` | `status_request`（must-staple） | 要求握手必须带 OCSP 响应 |
| SCT 列表 | 证书透明度签名时间戳 | 浏览器要求公开日志可查 |

### 3.2 CA 层级与信任锚

```text
Root CA（离线，自签名，预置在系统/浏览器信任库）
   │ 签发
Intermediate CA（在线，受 nameConstraints / pathLen 约束）
   │ 签发
Leaf / Subscriber Certificate（站点证书）
```

几个容易混淆的点：根证书不在握手链里，服务器通常只发叶子 + 中间证书，根由客户端本地信任库提供；根不一定是自签名，交叉签名会让同一个根公钥拥有多个签发者，本文实测的 `GTS Root R4` 就是由 `GlobalSign Root CA` 交叉签名；信任锚是本地策略，操作系统、浏览器、JDK、容器镜像各有自己的 trust store，「在我机器上能通」不等于「在 iOS 上能通」；根项目是准入机制，Apple、Chrome、Mozilla、Microsoft 各自维护根项目，CA 违规会被降级或移除（2024 年 Entrust 被相继不信任就是案例）。

### 3.3 证书链的构建与验证顺序

**结论**：验证不是「看证书有没有过期」，而是一条固定顺序的路径校验；任何一步失败都会整体失败，但不同客户端的「失败后是否继续」策略不同，这正是「部分客户端报错」的根源。

典型顺序（前 7 步对应 RFC 5280 §6 的路径校验，CT 是浏览器附加策略）：

1. **构建路径**：从叶子开始，用 issuer DN + Authority Key Identifier 找签发者，直到本地信任锚；可能有多条路径，需要选一条合法路径。
2. **验证签名**：用上级公钥验证下级证书的签名算法与签名值，逐级到根。
3. **验证有效期**：叶子与所有中间证书的 notBefore/notAfter 都必须覆盖当前时间，允许少量时钟偏差。
4. **验证主体名称**：用 SAN 与目标主机名匹配；浏览器自 2017 年起不再回退到 CN（RFC 6125 虽允许 CN-ID，但 Web PKI 已弃用）。
5. **验证用途**：叶子必须允许 `serverAuth`；CA 必须 `CA:TRUE` 且允许 `keyCertSign`。
6. **验证路径约束**：`pathLenConstraint`、`nameConstraints`、策略约束。
7. **验证吊销**：CRL/OCSP/本地压缩列表；软失败还是硬失败由客户端决定。
8. **验证 CT**：公共信任证书需要足够数量的 SCT，且来自合规日志。

真实链的形态：

```text
# 环境同上；输出为 openssl s_client 的 Certificate chain 节选
Certificate chain
 0 s:CN=www.cloudflare.com
   i:C=US, O=Google Trust Services, CN=WE1
   a:PKEY: EC, (prime256v1); sigalg: ecdsa-with-SHA256
   v:NotBefore: Nov 16 17:06:07 2026 GMT; NotAfter: Feb 14 18:06:04 2027 GMT
 1 s:C=US, O=Google Trust Services, CN=WE1
   i:C=US, O=Google Trust Services LLC, CN=GTS Root R4
   a:PKEY: EC, (prime256v1); sigalg: ecdsa-with-SHA384
   v:NotBefore: Dec 13 09:00:00 2023 GMT; NotAfter: Feb 20 14:00:00 2029 GMT
 2 s:C=US, O=Google Trust Services LLC, CN=GTS Root R4
   i:C=BE, O=GlobalSign nv-sa, OU=Root CA, CN=GlobalSign Root CA
   a:PKEY: EC, (secp384r1); sigalg: sha256WithRSAEncryption
   v:NotBefore: Nov 15 03:43:21 2023 GMT; NotAfter: Jan 28 00:00:42 2028 GMT
```

这段输出能读出三件事：叶子是 ECDSA P-256、有效期 90 天（远低于 200 天上限）；中间 CA `WE1` 用 ECDSA 签发；第三张是 `GTS Root R4` 的交叉签名证书，签发者是 GlobalSign 的根。链在这里就结束了，真正的信任锚由客户端本地决定。

### 3.4 域名验证：SAN 取代 CN

现代浏览器只认 `subjectAltName`，只有 CN 没有 SAN 的证书会直接报 `NET::ERR_CERT_COMMON_NAME_INVALID`；通配符 `*.example.com` 只匹配一个标签，匹配 `a.example.com`，不匹配 `example.com` 与 `a.b.example.com`，也不能覆盖 `*.co.uk`、`*.com` 这类公共后缀；IP 地址必须放在 `iPAddress` 类型的 SAN 里，国际化域名要存 A-label（punycode）。

### 3.5 有效期缩短：2026 年已经进入 200 天时代

**结论**：CA/Browser Forum 的 SC-081v3 把公共 TLS 证书的最长有效期从 398 天压到 200 天（2026-03-15 起），2027 年降到 100 天，2029 年降到 47 天；配套的域名/IP 验证数据复用期同步缩短到 200/100/10 天。

| 证书签发时间 | 最长有效期 | 域名/IP 验证数据复用 | 主体信息复用 |
| --- | --- | --- | --- |
| 2026-03-15 之前 | 398 天 | 398 天 | 825 天 |
| 2026-03-15 ~ 2027-03-14 | 200 天 | 200 天 | 398 天 |
| 2027-03-15 ~ 2029-03-14 | 100 天 | 100 天 | 398 天 |
| 2029-03-15 起 | 47 天 | 10 天 | 398 天 |

几个实操含义：200 天不是必须用满，CA 可以签发更短，本文实测的 Cloudflare 叶子证书只有 90 天；短寿命证书的定义也变了，2026-03-15 之前是 ≤10 天，之后是 ≤7 天（604800 秒），这类证书可以不走 OCSP/CRL；自动化从「最佳实践」变成「生存必需」，47 天意味着大约每月续一次，手工导入文件、等审批、改负载均衡的流程必然出错；续期是新签发，旧证书的 notAfter 不会因为新规改变，「买了三年服务」也不等于一张三年证书。

### 3.6 DV、OV、EV 与通配符、多域名

| 类型 | 验证内容 | 浏览器 UI | 适用 |
| --- | --- | --- | --- |
| DV | 只验证域名控制权（DNS/HTTP/ALPN） | 普通锁 | 绝大多数网站、API、CDN |
| OV | 额外验证组织真实存在 | 普通锁（证书详情可见 O） | 企业门户、金融、合规要求 |
| EV | 更严格的扩展验证 | 现代浏览器已不再特殊展示 | 历史遗留、品牌合规 |
| 私有 CA | 企业自建信任链 | 需手动安装根 | 内网、mTLS、服务网格 |

EV 的「绿色地址栏」早在 2019 年就被 Chrome 移除，今天 EV 与 DV 在 UI 上没有区别；它的价值主要在合规审计与证书详情，而不是「更安全」。通配符适合子域多的场景，但一张证书泄露会影响整个一级子域；多域名 SAN 证书适合域名数量固定且跨域的场景，但 SAN 越多，签发时的多视角验证越慢，MPIC（多视角签发佐证）要求下尤其明显。

### 3.7 私钥保护与 ACME 自动化

**结论**：证书是公开的，私钥才是资产。私钥泄露等价于身份被完全冒充，而且 CT 日志会让「补发一张新证书悄悄替换」变得不可行。

工程底线：私钥文件权限 `0600`、属主为服务账号，绝不进 Git、镜像层、日志或工单附件；生产私钥放 HSM/KMS，高安全场景用 keyless（私钥留在密钥服务器，TLS 终止点只转发签名请求）；证书与私钥分离备份，吊销流程要能在 1 小时内执行；定期轮换，确保 CA 私钥泄露或算法迁移时「能换」。

自动化签发走 ACME（RFC 8555）：

| 挑战 | 原理 | 适用 |
| --- | --- | --- |
| `http-01` | 在 `http://domain/.well-known/acme-challenge/` 放令牌 | 80 端口可达的 Web 站点 |
| `dns-01` | 在 `_acme-challenge` 放 TXT 记录 | 泛域名、80 端口不可达 |
| `tls-alpn-01` | 在 443 上用 `acme-tls/1` ALPN 返回特殊证书 | 只能开 443 的场景 |

签发前 CA 还会查 CAA（RFC 8659）记录，确认该域名授权了哪家 CA；CA/B 还要求多视角佐证，防止 BGP 劫持导致的单点误签。Let's Encrypt 默认仍是 classic 90 天；可选 [tlsserver](https://letsencrypt.org/docs/profiles/) 45 天与 shortlived 160 小时（约 6.7 天，属 CA/B ≤7 天短寿命证书，可省去 CRL/OCSP），均面向全自动化。

### 3.8 证书透明度 CT

**结论**：CT 把「所有公开信任证书」写进只追加的 Merkle 日志，让误签、冒充和私签变得可被发现。它不阻止 CA 作恶，但让作恶留下公开证据。

证书里带 SCT（Signed Certificate Timestamp），证明该证书已提交到至少 N 个合规日志；浏览器（Chrome、Apple）对公共信任证书强制要求 CT，不满足会直接不信任，而不是警告。日志由独立运营方维护，CA 不能删改，监控方可以订阅日志，发现自己域名被陌生证书签发。RFC 6962 是 v1，RFC 9162 是 v2；新一代静态 CT API 用 tile 结构降低轮询成本，逐步替代 `get-sth` 轮询模式。

CT 的边界：它只覆盖「公开信任」证书，私有 CA 不进日志；它不保证证书「该不该签」，只保证「签过就留痕」；日志运营方本身也需要被审计。

### 3.9 吊销：CRL、OCSP、stapling 与短寿命证书

**结论**：传统吊销机制正在退场。2026 年的现实是「CRL + 浏览器本地压缩列表 + 短寿命证书」为主，OCSP 被 CA/B 改为可选，Let's Encrypt 已完全关闭 OCSP。

| 机制 | 工作方式 | 优点 | 缺点 |
| --- | --- | --- | --- |
| CRL | CA 定期发布签名列表 | 无在线依赖、可缓存 | 文件大、更新有延迟 |
| OCSP | 客户端实时问 CA | 单证书、响应小 | 额外 RTT、隐私泄露、软失败 |
| OCSP stapling | 服务器把响应放进握手 | 无额外 RTT、保护隐私 | 配置复杂、可能过期 |
| must-staple | 证书要求必须带 stapling | 可硬失败 | 部署脆弱、浏览器支持有限 |
| 短寿命证书 | 有效期 ≤7 天，过期即失效 | 不依赖吊销 | 必须全自动续期 |
| CRLite/CRLSets | 浏览器预下发压缩吊销集 | 本地判断、隐私好 | 依赖 CT 覆盖与更新 |

关键时间线：2023 年 7 月 SC-063v4 通过（OCSP 对 CA 变为可选、CRL 强制，2024-03-15 生效）；2025-05-07 Let's Encrypt 新证书移除 OCSP URL、Must-Staple 停止签发；2025-08-06 其 OCSP responder 关闭，吊销只走 CRL；2025 年 Firefox 137 对桌面用户全面启用 CRLite；2026-03-15 短寿命证书门槛从 10 天收紧到 7 天。

OCSP stapling 在 TLS 1.3 下有一个容易被忽略的隐私/正确性矛盾：TLS 1.3 把 Certificate 与 CertificateVerify 加密了，旁观者看不到证书，stapling 的「防隐私泄露」价值相对 TLS 1.2 下降，但对客户端仍有价值，因为它避免直接向 CA 暴露「我要访问谁」；更关键的是会话恢复——TLS 1.3 PSK 恢复可以完全不发 Certificate，自然也不会带 stapled OCSP，于是「must-staple + 恢复」在语义上冲突，吊销状态只能靠票据寿命兜底。这也是短寿命证书成为主线的技术原因之一。实测中并不是所有站点都 stapling：

```text
# 环境同上；OpenSSL 3.6.2 原文为复数 responses
$ openssl s_client -connect www.cloudflare.com:443 \
    -servername www.cloudflare.com -status </dev/null 2>&1 \
    | grep -A2 "OCSP response"
OCSP responses: no responses sent
```

这不是配置错误，只说明该节点本次未附加响应；客户端别假设 stapling 总存在。

### 3.10 证书体系的边界

CA 被攻陷或误签时，证书链在密码学上完全合法，浏览器只能靠 CT 监控、CA 审计、根项目移除来事后补救；企业给员工电脑装了私有根，代理就能合法 MITM 所有 HTTPS，员工看到的锁是「公司 CA 签发」；证书警告被点击「继续访问」后，TLS 的身份保证归零，HSTS 能把「继续」按钮藏起来，但首次访问仍需 preload；DV 只证明「当前能控制 DNS/HTTP」，不证明「这是你以为的公司」；证书只解决「对面是谁」，不解决「对面拿了你的数据干什么」。

---

## 4. TLS 1.2 握手

### 4.1 完整握手：2 RTT

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server
    C->>S: TCP SYN
    S->>C: SYN ACK
    C->>S: ACK
    C->>S: ClientHello random suites SNI
    S->>C: ServerHello random suite
    S->>C: Certificate
    S->>C: ServerKeyExchange ECDHE params signature
    S->>C: ServerHelloDone
    C->>S: ClientKeyExchange ECDHE public
    C->>S: ChangeCipherSpec
    C->>S: Finished encrypted
    S->>C: ChangeCipherSpec
    S->>C: Finished encrypted
    C->>S: Application Data
    S->>C: Application Data
```

TLS 1.2 的握手要 2 个 RTT，原因是客户端必须等 `ServerHello` 拿到服务器随机数与套件后，才能发 `ClientKeyExchange`；服务器必须等客户端 `Finished` 验证通过，才能发自己的 `Finished`。

### 4.2 报文逐条

| 报文 | 方向 | 关键内容 | 作用 |
| --- | --- | --- | --- |
| `ClientHello` | C→S | `client_random`、会话 ID、套件列表、SNI、ALPN、签名算法 | 发起协商 |
| `ServerHello` | S→C | `server_random`、选定套件、会话 ID | 确认参数 |
| `Certificate` | S→C | 叶子 + 中间证书链 | 证明身份 |
| `ServerKeyExchange` | S→C | ECDHE 曲线、公钥、对 `client_random+server_random+params` 的签名 | 交换临时密钥并绑定身份 |
| `CertificateRequest` | S→C | 可接受的客户端 CA 列表 | mTLS 时出现 |
| `ServerHelloDone` | S→C | 空消息 | 表示服务器第一轮结束 |
| `ClientKeyExchange` | C→S | 客户端 ECDHE 公钥，或 RSA 加密的 pre-master | 完成密钥交换 |
| `ChangeCipherSpec` | C→S | 1 字节 | 通知后续记录开始加密 |
| `Finished` | C→S | `verify_data = PRF(master_secret, "client finished", hash(handshake))` | 验证握手未被篡改 |
| `ChangeCipherSpec` | S→C | 1 字节 | 同上 |
| `Finished` | S→C | 服务端 verify_data | 完成握手 |

RSA 密钥交换时没有 `ServerKeyExchange`，`ClientKeyExchange` 里是服务器公钥加密的 48 字节 pre-master；这也是它没有前向安全的直接原因。

### 4.3 密钥计算：pre-master → master secret → key block

```text
pre_master_secret = ECDHE 共享秘密（x 坐标）
master_secret     = PRF(pre_master_secret, "master secret",
                        client_random + server_random)[0..47]
key_block         = PRF(master_secret, "key expansion",
                        server_random + client_random)
```

`key_block` 按套件需要切成：

```text
client_write_MAC_key | server_write_MAC_key |
client_write_key     | server_write_key     |
client_write_IV      | server_write_IV
```

AEAD 套件（GCM/ChaCha20-Poly1305）不再需要 MAC key，但 IV 仍然参与。AES-GCM 的 4 字节 `write_IV` 是固定盐，每条记录再拼 8 字节显式 nonce；ChaCha20-Poly1305 用 12 字节 IV 与序列号异或，不发明文 nonce。

如果协商了扩展主密钥（RFC 7627），`master_secret` 的输入改为 `session_hash`，用于防御 Triple Handshake 攻击。2026 年的主流客户端普遍启用 EMS，缺失会被视为弱配置。

### 4.4 会话恢复：Session ID 与 Session Ticket

| 维度 | Session ID | Session Ticket（RFC 5077） |
| --- | --- | --- |
| 状态存放 | 服务器内存/缓存 | 加密后交给客户端 |
| 服务器扩展性 | 需要共享会话缓存 | 无状态，适合多机 |
| 恢复握手 | ClientHello 带 session_id → ServerHello 同意 → CCS/Finished | ClientHello 带 ticket → 同上 |
| 安全边界 | 服务器缓存泄露 | 票据密钥泄露可解密所有票据 |
| 典型寿命 | 分钟到小时 | 小时到天（实测 64800 秒） |

缩略握手只有 1 RTT：客户端带 `session_id` 或 ticket，服务器确认后双方直接用旧 master secret 派生新密钥，跳过证书与密钥交换。代价是恢复会话不重新验证证书，吊销状态也不会刷新；所以票据寿命不能太长。

实测 TLS 1.2 的会话参数：

```text
# 环境同上
$ openssl s_client -connect www.cloudflare.com:443 \
    -servername www.cloudflare.com -tls1_2 </dev/null 2>&1 \
    | grep -E "Cipher is|Protocol  :|Session-ID:|ticket lifetime"
New, TLSv1.2, Cipher is ECDHE-ECDSA-CHACHA20-POLY1305
    Protocol  : TLSv1.2
    Session-ID: 7351CC73240EE0DD237360A77CC66D3451E1C27FB93D81B1E7C969B3541830B3
    TLS session ticket lifetime hint: 64800 (seconds)
```

注意套件是 `ECDHE-ECDSA-CHACHA20-POLY1305`：ECDHE 提供前向安全，ECDSA 说明证书是 EC 密钥，ChaCha20-Poly1305 说明服务器在无 AES 硬件或按客户端偏好选择了流式 AEAD。

### 4.5 RSA 密钥交换为什么被淘汰

RSA 密钥交换没有前向安全，服务器私钥一旦泄露，录下的历史流量全部可解；PKCS#1 v1.5 解密还存在 Bleichenbacher 类填充预言，ROBOT（2017）证明大量实现仍可被区分，进而伪造会话；此外 RSA 解密比 ECDHE 贵，证书链也更大。TLS 1.3 不是「默认关闭」而是协议层直接删除，TLS 1.2 保留它只为兼容极老客户端。2026 年的正确配置是只开 ECDHE（必要时加 FFDHE），并把 `TLS_RSA_*` 套件从列表中移除。

**边界**：TLS 1.2 仍有 2 RTT 的握手延迟；证书在握手早期以明文传输，旁观者能看到域名与证书主体；CBC 套件的历史包袱要求运维显式禁用；会话恢复不刷新吊销状态，长票据会放大「证书已吊销但仍可用」的窗口。

---

## 5. TLS 1.3 握手

### 5.1 1-RTT 完整握手

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server
    C->>S: TCP handshake
    C->>S: ClientHello key_share supported_versions SNI ALPN
    S->>C: ServerHello key_share
    S->>C: EncryptedExtensions
    S->>C: Certificate
    S->>C: CertificateVerify
    S->>C: Finished
    C->>S: Finished
    C->>S: Application Data
    S->>C: Application Data
```

与 TLS 1.2 的本质差别：客户端在 `ClientHello` 里就带上 ECDHE 的 `key_share`，服务器无需再等一轮就能算出共享秘密；`ServerHello` 之后的所有握手消息（`EncryptedExtensions`、`Certificate`、`CertificateVerify`、`Finished`）全部用握手密钥加密。因此 TLS 1.3 新建连接只比 TCP 多 1 RTT，且证书对旁观者不可见。

`ServerHello` 仍是明文，所以 SNI 仍然泄漏；这正是 ECH 要解决的问题（见 7.5）。

### 5.2 密钥调度

TLS 1.3 把密钥派生拆成一条清晰的链，每个阶段用不同标签隔离：

```text
PSK 或 0
   │
   ▼
early_secret = HKDF-Extract(0, PSK)
   │ Derive-Secret("derived", "")
   ▼
handshake_secret = HKDF-Extract(derived, ECDHE)
   │
   ├── Derive-Secret("c hs traffic", ClientHello...ServerHello)
   │        → client_handshake_traffic_secret
   ├── Derive-Secret("s hs traffic", ClientHello...ServerHello)
   │        → server_handshake_traffic_secret
   │
   │ Derive-Secret("derived", "")
   ▼
master_secret = HKDF-Extract(derived2, 0)
   │
   ├── "c ap traffic" → client_application_traffic_secret_0
   ├── "s ap traffic" → server_application_traffic_secret_0
   ├── "exp master"   → exporter_master_secret
   └── "res master"   → resumption_master_secret
```

每条流量密钥再派生实际写密钥：

```text
write_key = HKDF-Expand-Label(secret, "key", "", key_length)
write_iv  = HKDF-Expand-Label(secret, "iv",  "", iv_length)
finished_key = HKDF-Expand-Label(base_key, "finished", "", Hash.length)
```

| 阶段 | 密钥 | 保护什么 |
| --- | --- | --- |
| Early | `client_early_traffic_secret` | 0-RTT 应用数据 |
| Handshake | client/server handshake traffic | EncryptedExtensions 到 Finished |
| Application | client/server application traffic | 握手后的全部应用数据 |
| Resumption | `resumption_master_secret` | 派生 NewSessionTicket 的 PSK |
| Exporter | `exporter_master_secret` | 应用层导出密钥（如 EAP-TLS） |

`Finished` 的校验值是 `HMAC(finished_key, Transcript-Hash(...))`，覆盖从 ClientHello 到当前消息的完整握手 transcript（包括证书与 CertificateVerify），任何一位被改都会失败。

### 5.3 HelloRetryRequest

**结论**：如果客户端的 `key_share` 里没有服务器能接受的组，服务器会回一个「伪装成 ServerHello 的 HelloRetryRequest」，客户端补发一个带正确 `key_share` 的 ClientHello，代价是多一个 RTT。

HRR 的 `ServerHello.random` 被固定为 `SHA-256("HelloRetryRequest")` 的常量，客户端据此识别；HRR 可以带 `cookie` 扩展，要求客户端证明地址可达，缓解放大攻击；HRR 之后客户端不能再发 0-RTT 数据，early data 被拒绝。触发场景是客户端只发了 X25519 而服务器只支持 P-256，或后量子迁移期客户端发了 `X25519MLKEM768` 但服务器/中间盒不认。工程上应让服务器支持最常见的组并接受客户端的首个 `key_share`，同时监控 HRR 率，它是握手延迟的隐形来源。

### 5.4 0-RTT 与重放风险

**结论**：0-RTT 让客户端在 TCP 建立后立刻用上次会话的 PSK 派生 early key 发送应用数据，把首字节延迟压到 1 RTT；但 early data 可以被攻击者原样重放，而且不具备前向安全。

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server
    C->>S: TCP handshake
    C->>S: ClientHello pre_shared_key early_data
    C->>S: Early Application Data encrypted with early key
    S->>C: ServerHello pre_shared_key
    S->>C: EncryptedExtensions early_data accepted
    S->>C: Finished
    C->>S: Finished
```

风险拆开看：

| 风险 | 原因 | 后果 |
| --- | --- | --- |
| 重放 | 攻击者录下 0-RTT 段，换个连接再发一遍 | 同一笔下单/发帖/转账被执行两次 |
| 无前向安全 | early key 由上次会话的 PSK 派生 | PSK 泄露可解密 early data |
| 跨站重放 | 票据作用域实现错误时可能跨 SNI/ALPN 复用 | 攻击面扩大 |

防护手段：

- **只对幂等请求开 0-RTT**：GET 静态资源、幂等查询；POST、支付、状态变更一律禁用。
- **单次票据**：服务器记录已用票据，拒绝二次使用；代价是状态与分布式一致性。
- **时间窗 + 票据年龄**：`ticket_age_add` 混淆年龄，服务器只接受合理窗口内的票据。
- **应用层幂等键**：即使重放，业务侧用 nonce/Idempotency-Key 去重。
- **默认关闭**：Nginx/OpenSSL 等默认不启用 early data；CDN 通常只对静态资源开。

一个常见误区是「TLS 1.3 的 0-RTT 等于 QUIC 的 0-RTT」。两者机制相似，但 QUIC 还有地址验证与连接 ID 迁移，重放面更大；HTTP/3 的 0-RTT 同样只应对安全方法开放。

### 5.5 PSK 会话恢复

TLS 1.3 取消了 Session ID，恢复完全走 PSK：

1. 完整握手后，服务器发 `NewSessionTicket`（post-handshake），包含票据、`ticket_lifetime`、`ticket_age_add`、`ticket_nonce`、可选的 `early_data` 最大字节数。
2. 客户端下次在 `ClientHello` 带 `pre_shared_key` 与 `psk_key_exchange_modes`，并用 `binder`（基于 transcript 的 HMAC）证明自己持有 PSK。
3. 服务器选定 PSK 后，可只做 PSK（`psk_ke`，无前向安全）或 PSK + ECDHE（`psk_dhe_ke`，有前向安全）。Web 场景应只允许后者。
4. PSK 本身由 `resumption_master_secret` 加 `ticket_nonce` 派生，票据泄露不等于 master secret 泄露，但仍应短寿命、可轮换。

### 5.6 废弃的算法与中间盒兼容

TLS 1.3 删除了一整代历史包袱：

| 被删除 | 原因 |
| --- | --- |
| RSA 密钥交换 | 无前向安全，ROBOT |
| CBC 模式套件 | BEAST/Lucky13/POODLE |
| RC4、3DES | 已知偏差与 Sweet32 |
| SHA-1、MD5 | 碰撞 |
| 静态 DH/ECDH | 无前向安全 |
| 压缩 | CRIME |
| 重协商 | 三握手/重协商攻击；改用 KeyUpdate |
| 自定义 DH 参数 | Logjam/弱参数 |

为了穿过只认 TLS 1.2 记录的中间盒，TLS 1.3 定义了 middlebox compatibility mode：客户端带非空 `legacy_session_id`，在 ClientHello 后发一个 dummy ChangeCipherSpec，记录层版本写 `0x0303`。这些字节对 TLS 1.3 本身无意义，只是让老防火墙「看起来像 TLS 1.2」。代价是握手略大，且会让抓包工具误判版本。

降级保护也在这里：如果客户端支持 1.3 但服务器回 1.2，`ServerHello.random` 的最后 8 字节必须是 `44 4F 57 4E 47 52 44 01`（"DOWNGRD\x01"）；协商到 1.1 及以下则是 `...00`。客户端看到这个哨兵就知道有人试图降级，必须中止。

### 5.7 TLS 1.3 为什么更快、更安全

| 维度 | TLS 1.2 | TLS 1.3 |
| --- | --- | --- |
| 完整握手 RTT | 2 | 1 |
| 恢复 RTT | 1 | 1，可选 0-RTT |
| 密钥交换 | RSA 或 ECDHE | 仅 (EC)DHE，强制前向安全 |
| 证书 | 明文 | 加密 |
| 套件 | 算法组合多，易配错 | 5 个 AEAD 套件，密钥交换与套件解耦 |
| 握手签名 | RSA PKCS#1 v1.5 可用 | RSA 必须 PSS |
| 重协商 | 支持，历史漏洞多 | 删除，改 KeyUpdate |
| 降级保护 | FALLBACK_SCSV | 哨兵 + 版本扩展 |

「更快」不只是少一个 RTT：TLS 1.3 的套件空间小，服务器不需要为每个客户端维护巨大的兼容矩阵；证书加密后，首次握手不再暴露站点身份；KeyUpdate 让长连接可以定期换钥而不重握手。

**边界**：老防火墙、IDS、企业代理可能直接阻断 TLS 1.3 或 ECH，需要灰度与回退；0-RTT 只适合幂等流量；后量子大公钥会提高 HRR 概率，弱网下多一个 RTT 很明显；证书加密后，靠旁路抓包做资产盘点的系统会失效；TLS 1.3 也不解决证书误签、终端被控与应用漏洞。

---

## 6. 部署与运维

### 6.1 SNI、多证书与 ALPN

**结论**：一个 IP 上托管多个 HTTPS 站点靠 SNI；同一连接上选 HTTP/1.1 还是 h2 靠 ALPN。两者都在 ClientHello 里，且默认明文。

| 扩展 | 作用 | 位置 | 可见性 |
| --- | --- | --- | --- |
| SNI（RFC 6066） | 客户端声明目标主机名，服务器据此选证书 | ClientHello | 明文，ECH 可加密 |
| ALPN（RFC 7301） | 协商应用协议 `h2`、`http/1.1`、`h3` | ClientHello / EncryptedExtensions | 明文（ClientHello） |
| `supported_versions` | 协商 TLS 版本 | ClientHello / ServerHello | 明文 |

实测 ALPN 协商：

```text
# 环境同上
$ curl -sv https://www.cloudflare.com/ -o /dev/null 2>&1 \
    | grep -E "ALPN|SSL connection"
* ALPN: curl offers h2,http/1.1
* SSL connection using TLSv1.3 / AEAD-CHACHA20-POLY1305-SHA256
* ALPN: server accepted h2
```

HTTP/2 对 TLS 有硬要求：TLS 1.2 以上、必须 AEAD、必须前向安全（ECDHE）、禁用压缩与重协商。TLS 1.3 天然满足。HTTP/3 则把 ALPN 固定为 `h3`，跑在 QUIC 上。

SNI 的工程含义：

- 负载均衡按 SNI 选证书与后端，不需要为每个站点分配独立 IP。
- SNI 不匹配时，服务器可能返回默认证书，客户端报 `hostname mismatch`。
- 没有 SNI 的老客户端（部分嵌入式设备）只能拿到默认站点；需要 IP 级证书或专用入口。
- SNI 也是审查与流量分类的依据；ECH 会把真实域名藏进加密的 ClientHelloInner。

### 6.2 HSTS：三个指令与三个陷阱

**结论**：HSTS 让浏览器在 `max-age` 内强制 HTTPS，`includeSubDomains` 覆盖所有子域，`preload` 把域名写进浏览器内置列表；它能把 SSL Stripping 挡在第一次请求之前，但代价是「很难回滚」。

```http
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
```

| 指令 | 作用 | 陷阱 |
| --- | --- | --- |
| `max-age` | 强制 HTTPS 的秒数 | 设太长后想回 HTTP 要等过期；设 0 只能清动态策略 |
| `includeSubDomains` | 所有子域一并强制 | 内网子域、老设备、无证书子域会直接不可达 |
| `preload` | 申请进入浏览器内置列表 | 只是「申请」，不提交不生效；移除要 6~12 周 |

preload 规则（2026-11 核实）：

- 要求：有效 HTTPS、同主机 80 端口重定向、所有子域可 HTTPS、`max-age` 至少 31536000 秒、同时带 `includeSubDomains` 与 `preload`。
- 入口是 `hstspreload.org`；Chrome 维护主列表，Firefox/Safari/Edge 基于它生成。
- 移除：响应头去掉 `preload` 并提交 removal 表单；多数 Chrome 用户 6~12 周生效，Safari 更慢。
- **hstspreload.org 目前表示「不推荐 preload」**：Chrome、Safari 会自动把 HTTP 导航升级到 HTTPS，preload 只在主动攻击者阻断升级时才有额外价值；HSTS 仍推荐。
- 常见事故：为了「安全评分」默认打开 `preload`，结果某个内网子域没有证书，全公司浏览器都打不开。

HSTS 的边界：只对 HTTPS 响应生效，HTTP 响应里的头会被忽略；不保护 IP 直连；不防首次访问的 MITM（除非 preload）；不能替代证书有效性。

### 6.3 证书自动续期与监控

**结论**：200 天时代，证书过期仍是线上事故的头号原因之一；正确做法是「ACME 自动续期 + 多级告警 + 到期前演练」，而不是日历提醒。

续期窗口按剩余寿命的 1/3 开始尝试，200 天证书大约剩 60~70 天时首试，失败可重试多次；监控要覆盖 notAfter 剩余天数、链是否完整、SAN 是否覆盖所有域名、OCSP/CRL 是否可达、私钥与证书是否匹配；告警按 30 天 warning、14 天 critical、7 天 page 分级，同时监控「续期任务本身是否成功」；新证书上线后主动跑一次 `openssl s_client` 与多地域探针，确认边缘节点都拿到新证书；保留上一张证书与私钥用于快速回切，但要注意旧证书可能已接近过期。

### 6.4 mTLS：双向认证

**结论**：mTLS 在服务器验证之外，再要求客户端出示证书；它解决的是「服务端如何确认调用方身份」，常用于服务网格、B2B API、零信任内网。

握手差异：

- TLS 1.2：服务器发 `CertificateRequest`，客户端回 `Certificate` + `ClientKeyExchange` + `CertificateVerify`。
- TLS 1.3：`CertificateRequest` 在 `EncryptedExtensions` 之后，客户端的 `Certificate`/`CertificateVerify`/`Finished` 全部加密。

Kubernetes/Istio 场景：

- Istio 的 sidecar 通过 SDS 自动签发短寿命工作负载证书（默认约 24 小时），以 SPIFFE ID 作为身份，自动轮换。
- `PeerAuthentication` 的 `STRICT` 模式要求所有入站必须 mTLS；`PERMISSIVE` 兼容明文迁移。
- 网关到后端的 mTLS 与用户到网关的 TLS 是两条独立的链，不要混淆。
- 应用如果直接信任 `X-Forwarded-Client-Cert` 头，必须确保该头只能由可信代理写入，否则攻击者可伪造身份。

代价：客户端证书分发与轮换、CRL/OCSP 额外依赖、调试复杂；浏览器还会弹证书选择框，体验差，所以公网 Web 少用 mTLS，多用于机器间通信。

### 6.5 TLS 终止位置与端到端加密

| 终止点 | 优点 | 代价 | 适用 |
| --- | --- | --- | --- |
| CDN 边缘 | 全球就近握手、抗 DDoS、缓存 | CDN 能看到明文；源站需回源加密 | 公网 Web、静态资源 |
| 负载均衡/Ingress | 集中证书管理、卸载 CPU | 内网段明文；需网络隔离 | 大多数后端服务 |
| Sidecar/服务网格 | 工作负载级 mTLS、细粒度策略 | 运维复杂、每跳加解密 | 零信任、微服务 |
| 应用进程 | 端到端、无中间明文 | 证书分发到每个 Pod、性能开销 | 高敏感、合规 |
| TLS 直通 | 不做解密，按 SNI 转发 | 无法 L7 路由/WAF/缓存 | 非 HTTP、强合规 |

常见架构是「边缘终止 + 回源再加密」：用户到 CDN 用公网证书，CDN 到源站用另一张证书或 mTLS，既保留 L7 能力，又避免内网明文。PCI DSS 等合规会要求「持卡人数据所在网段不得明文传输」，这时回源加密不是可选项。

### 6.6 性能：握手、复用与硬件加速

| 优化 | 效果 | 边界 |
| --- | --- | --- |
| TLS 1.3 | 新建连接少 1 RTT，证书加密 | 老中间盒可能阻断 |
| 会话复用 | 跳过证书与密钥交换 | 票据密钥要轮换；恢复不刷新吊销 |
| 0-RTT | 首字节 1 RTT | 只适合幂等流量，可被重放 |
| ECDSA 证书 | 签名快、证书小 | 老客户端兼容性略差 |
| OCSP stapling | 省一次在线查询 | 配置复杂，可能过期 |
| kTLS/AES-NI | 内核态加解密、硬件指令 | 依赖内核与 CPU |
| 连接池/Keep-Alive | 摊薄握手成本 | 长连接要注意 KeyUpdate 与票据 |

后量子迁移带来新的性能变量：`X25519MLKEM768` 的 ClientHello 更大，弱网下可能超 MTU 分片；ML-KEM 的 encaps/decaps 本身很快，实测没有明显延迟回退，但握手字节数增加会放大丢包重传。工程上要监控 HRR 率、握手包大小与失败率，而不是只看 CPU。

---

## 7. 攻击与故障

### 7.1 中间人攻击

| 形态 | 怎么发生 | 用户看到什么 | 防线 |
| --- | --- | --- | --- |
| 伪造热点 + DNS 污染 | 攻击者控制网络，把域名指向自己 | 证书告警 | 证书校验、HSTS |
| 企业 TLS 代理 | 员工机器装了企业根 | 锁图标正常，证书 issuer 是公司 CA | 证书固定、CT 监控、策略 |
| 恶意 CA/误签 | CA 被攻陷或流程出错 | 完全无告警 | CT、根项目移除、监控 |
| 用户点击「继续」 | 证书错误被忽略 | 页面正常 | HSTS 隐藏继续按钮、培训 |
| Captive Portal | 机场 Wi-Fi 劫持首请求 | 重定向到登录页 | 首访 HTTPS、preload |

关键认知：TLS 的 MITM 防护建立在「客户端认真验证证书」之上。用户点一次「继续」，或设备里多一个企业根，密码学上的保证就归零。

### 7.2 降级攻击

- **SSL Stripping**：攻击者把用户的 `http://` 请求拦下，与服务器建立 HTTPS，再以 HTTP 回给用户；用户看到的是无锁页面。HSTS/preload 是主要防线。
- **协议降级**：攻击者篡改 ClientHello，让双方谈成 TLS 1.0/1.1 或弱套件。防线是 `TLS_FALLBACK_SCSV`（RFC 7507）与 TLS 1.3 的 downgrade sentinel。
- **算法降级**：强制 RSA 密钥交换、CBC、RC4、出口级密钥。防线是服务端只开现代套件，客户端设置最低安全级别。
- **POODLE 式降级**：先逼客户端降到 SSL 3.0，再利用 CBC 填充预言。SSL 3.0 已在 2014 年后被全面禁用。

实测中，本机 OpenSSL 3.6.2 配置不允许 TLS 1.0/1.1：

```text
# 环境同上；openssl 本身退出码 1
$ openssl s_client -connect www.cloudflare.com:443 \
    -servername www.cloudflare.com -tls1_1 </dev/null 2>&1 \
    | grep -m1 "no protocols available"
803049F201000000:error:0A0000BF:SSL routines:tls_setup_handshake:
no protocols available:ssl/statem/statem_lib.c:155:
```

这是本机 OpenSSL 3.6.2 的安全配置禁用 TLS 1.0/1.1 导致的客户端侧拒绝，不是服务器 alert；未握手时 `s_client` 仍可能打印默认的 `Protocol: TLSv1.3`，那只是显示值，不能当作协商结果，也不能代表 OpenSSL 上游默认或服务器一定拒绝老协议。

### 7.3 历史漏洞的教训

| 漏洞 | 年份 | 根因 | 教训 |
| --- | --- | --- | --- |
| BEAST (CVE-2011-3389) | 2011 | TLS 1.0 CBC IV 可预测 | 显式 IV、1/n-1 拆分；最终淘汰 CBC |
| CRIME (CVE-2012-4929) | 2012 | TLS 压缩泄露明文 | 禁用 TLS 压缩 |
| Lucky13 (CVE-2013-0169) | 2013 | CBC MAC 时序 | 恒定时间实现；淘汰 CBC |
| Heartbleed (CVE-2014-0160) | 2014 | heartbeat 长度未校验，越界读 | 内存安全语言、边界检查、快速打补丁 |
| POODLE (CVE-2014-3566) | 2014 | SSL 3.0 CBC 填充预言 | 禁用 SSL 3.0；降级保护 |
| FREAK (CVE-2015-0204) | 2015 | 出口级 RSA 512 位 | 移除出口套件 |
| Logjam (CVE-2015-4000) | 2015 | 出口级 DH 512 位、共享素数 | 禁用弱 DH，使用标准群 |
| ROBOT | 2017 | RSA PKCS#1 v1.5 填充预言 | 淘汰 RSA 密钥交换；TLS 1.3 删除 |
| Sweet32 (CVE-2016-2183) | 2016 | 64 位块密码生日碰撞 | 禁用 3DES/Blowfish |
| Triple Handshake | 2013 | 会话恢复与重协商交互 | 扩展主密钥 EMS |

这些漏洞的共同模式是：**协议为了兼容保留的旧特性，最终都成了攻击面**。TLS 1.3 的「减法」正是对这段历史的回应。

### 7.4 证书链不全、过期与域名不匹配

| 故障 | 典型报错关键字 | 根因 | 修复 |
| --- | --- | --- | --- |
| 链不全 | `unable to get local issuer certificate`、`unable to verify the first certificate` | 服务器只发叶子，没发中间 CA | 配置 fullchain，包含所有中间证书 |
| 过期 | `certificate has expired`、`NET::ERR_CERT_DATE_INVALID` | 未续期、时钟偏差 | 自动续期、NTP、提前告警 |
| 域名不匹配 | `hostname mismatch`、`no alternative certificate subject name matches` | SAN 缺域名、通配符层级不对 | 补 SAN、检查 `*.example.com` 只匹配一层 |
| 自签名 | `self-signed certificate`、`self-signed certificate in certificate chain` | 客户端不信任该根 | 安装私有根，或换公共证书 |
| 用途不符 | `unsupported certificate purpose` | 叶子缺 `serverAuth` | 重新签发正确 EKU |
| 链中有根 | 某些客户端报路径错误 | 服务器把根也发了，或交叉签名路径混乱 | 只发叶子 + 中间证书 |

「部分客户端失败」的经典原因就是链不全：桌面 Chrome 可能通过 AIA 自动补拉中间证书，Android/iOS 或某些 Java 客户端不会，于是同一张证书在办公室能开、在手机上打不开。**服务端必须发完整链（不含根）**，不要依赖客户端的补链能力。

### 7.5 SNI 泄漏与 ECH

**结论**：TLS 1.2/1.3 的 ClientHello 默认明文携带 SNI，旁观者即使看不到内容，也能知道你访问了哪个域名。ECH（Encrypted Client Hello）把真实 ClientHello 加密，外层只暴露一个 `public_name`。

2026 年的标准状态（已核实）：

- ECH 已于 **2026 年 3 月发布为 RFC 9849**（原 `draft-ietf-tls-esni`），不是草案。
- ECH 配置通过 DNS 的 HTTPS/SVCB 记录分发（RFC 9460），配套的引导机制是 **RFC 9848**（2026 年 3 月）。
- 加密使用 HPKE（RFC 9180）：客户端用配置里的公钥加密 `ClientHelloInner`，外层 `ClientHelloOuter` 带 `public_name` 与加密扩展。
- 服务端解密后按内层 SNI 选证书；失败时回 `retry_configs`，客户端可重试。
- 部署方：Cloudflare、Fastly 等边缘已支持，浏览器覆盖度仍在爬坡。

ECH 的边界：

- **DNS 仍会泄漏**：明文 DNS 查询照样暴露域名，需要 DoH/DoT 配合。
- **IP 与流量元数据仍在**：目标 IP、端口、包大小、时间模式足以做大量推断。
- **企业代理会失效**：依赖 SNI 分类的防火墙、家长控制、恶意流量检测会失效，这是 ECH 争议核心。
- **不是匿名**：ECH 不隐藏客户端身份，也不防服务器作恶。
- **回退可见**：回退到 `public_name` 时，观察者可见。

### 7.6 版本/套件不匹配与时钟偏差

`no protocols available` 表示客户端策略禁用了低版本，或服务端只支持被禁用的版本；`no shared cipher` 表示双方套件交集为空，常见于服务端只开 ECDHE 而客户端只支持 RSA；`sslv3 alert handshake failure` 是服务端拒绝，可能是 SNI/证书/套件/客户端证书问题；`tlsv1 alert protocol version` 是版本不匹配。时钟偏差则表现为证书 notBefore 在未来、notAfter 已过、OCSP `nextUpdate` 过期或票据年龄异常，容器里没有 NTP 是常见根因，偏差几分钟就可能触发证书校验失败。

### 7.7 排查命令与真实输出

| 目的 | 命令 |
| --- | --- |
| 看握手版本/套件/证书 | `openssl s_client -connect host:443 -servername host` |
| 看完整链 | `openssl s_client -showcerts -connect host:443` |
| 看 OCSP stapling | `openssl s_client -status -connect host:443` |
| 指定 TLS 版本/组 | `openssl s_client -tls1_3 -groups X25519 -connect host:443` |
| 校验证书链 | `openssl verify -CAfile ca.pem -untrusted chain.pem leaf.pem` |
| 看证书字段 | `openssl x509 -in cert.pem -noout -text` |
| 看 ALPN | `curl -v https://host/` 或 `openssl s_client -alpn h2 -connect host:443` |
| 枚举套件 | `nmap --script ssl-enum-ciphers -p 443 host` |
| 综合评分 | SSL Labs、testssl.sh |

---

## 8. 选型与追问

### 8.1 什么时候必须 HTTPS

不是只有登录页需要。携带 Cookie、Token、API Key 的请求都需要 HTTPS（Secure Cookie 仅 HTTPS 发送）；Chrome 对 HTTP 表单直接警告；Service Worker、Geolocation、Camera、Clipboard 等 API 只对 secure context 开放；HTTP/2、HTTP/3 都要求 TLS；防篡改下载、OTA 更新、支付回跳、OAuth 回调也离不开它。内网同样不该默认可信：横向移动、ARP 欺骗、镜像源投毒都真实存在。

### 8.2 内网是否要 TLS

| 场景 | 建议 | 理由 |
| --- | --- | --- |
| 同 Pod/同主机回环 | 可选 | 内核边界内，威胁模型不同 |
| 跨节点服务调用 | 建议 mTLS | 防横向嗅探与冒充 |
| 数据库/缓存 | 建议 TLS | 凭据与数据在网络上明文的风险 |
| 管理面（K8s API、etcd） | 必须 | 凭据价值最高 |
| 遗留设备/性能极敏感 | 评估后开 | 老设备可能只支持弱套件，需隔离网段 |

内网 TLS 的最大障碍不是性能，而是证书生命周期：没有 ACME、没有 DNS 验证、没有统一 CA，就会退化成自签 + 手工分发。服务网格/私有 CA 的价值就在这里。

### 8.3 自签证书的适用场景

自签适合本地开发、测试、CI（`mkcert` 生成本地根并装入信任库）、受控客户端的内部系统（私有 CA 签发，根经 MDM/镜像预置，配套吊销与轮换）、设备间固定配对（可配合 pinning，但要有备份与迁移）。公网站点不要自签：用户会看到不可绕过的警告，也拿不到 CT/HSTS 生态能力。代价是根分发、过期管理、吊销与跨平台信任库差异；根私钥泄露则所有信任它的客户端都受影响。

### 8.4 TLS 1.3 是否全量

公网浏览器服务应默认开 TLS 1.3，保留 TLS 1.2 作兼容下限，彻底关闭 TLS 1.0/1.1。开 1.3 因为更快、更强、证书加密，现代浏览器与 CDN 都支持；留 1.2 为了老 Android、老 Java、部分 IoT 与企业代理，但只允许 ECDHE + AEAD；1.0/1.1 已被 RFC 8996 弃用，2026 年主流工具链默认拒绝。企业要评估 TLS 检查设备对 1.3/ECH 的支持，必要时灰度，并监控 1.2/1.3 比例与握手失败率。

### 8.5 QUIC 下 TLS 的关系

QUIC 只使用 TLS 1.3，没有 TLS 1.2 的 QUIC；TLS 握手消息装在 QUIC 的 CRYPTO 帧里，不用 TLS 记录层，QUIC 用 TLS 导出的密钥做包保护。1-RTT 建连、0-RTT 恢复、连接迁移、流级多路复用都由此而来。HTTP/3 = HTTP 语义 + QUIC + TLS 1.3，ALPN 为 `h3`。部署边界是 UDP 443 可能被阻，QUIC 握手 CPU 成本高于 TCP+TLS（用户态实现），企业网络也可能主动封 QUIC，需要 TCP 回退。

### 8.6 一张选型表

| 需求 | 选择 | 备注 |
| --- | --- | --- |
| 公网 Web | TLS 1.3 + 1.2，ECDSA 证书，ACME | HSTS 开，preload 谨慎 |
| 公网 API | TLS 1.3，禁用 0-RTT 或仅幂等 | mTLS 可选 |
| 移动 App API | TLS 1.3 + 证书固定 | 固定要有备份 pin |
| 服务网格 | mTLS + SPIFFE + 短证书 | Istio/cert-manager |
| 内网数据库 | TLS + 私有 CA | 强身份验证 |
| 合规敏感 | 端到端 TLS + HSM | 终止点尽量靠后 |
| 旧设备兼容 | TLS 1.2 + ECDHE + AEAD | 隔离网段，限期迁移 |

---

## 9. 高频追问集

**Q1：完整讲一下 HTTPS 握手过程。** 期望答案：先 TCP 三次握手；TLS 1.2 是 ClientHello（random、套件、SNI）→ ServerHello → Certificate → ServerKeyExchange（ECDHE 参数 + 签名）→ ServerHelloDone → ClientKeyExchange → CCS → Finished → 服务器 CCS → Finished，2 RTT；TLS 1.3 客户端在 ClientHello 就带 key_share，服务器回 ServerHello 后即可派生握手密钥，后续 Certificate/CertificateVerify/Finished 全加密，1 RTT。握手结束后双方用 HKDF/PRF 派生对称密钥，进入 AEAD 记录层。

**Q2：为什么有了对称加密还要非对称加密。** 期望答案：对称加密快，但双方必须先共享同一把密钥，而不安全信道上无法安全地「先商量密钥」；非对称解决密钥分发与身份认证，但性能差几个数量级。所以 TLS 用非对称（ECDHE + 证书签名）建立共享秘密，再用 KDF 派生对称密钥，数据面全部走 AES-GCM/ChaCha20-Poly1305。

**Q3：证书如何防伪造。** 期望答案：证书由 CA 私钥签名，客户端用上级公钥逐级验证到本地信任锚；伪造需要伪造签名或攻陷 CA。域名必须匹配 SAN，用途必须包含 serverAuth，有效期必须覆盖当前时间，CA 还必须满足 basicConstraints/pathLen。CT 让误签留痕，根项目可以移除违规 CA。边界是：CA 被攻陷、企业私有根、用户点击继续，都会让这条链失效。

**Q4：0-RTT 有什么风险，怎么防。** 期望答案：0-RTT 用上次会话的 PSK 派生 early key，客户端在第一个 flight 就发数据；问题是 early data 可被重放、且不具备前向安全。防护：只对幂等请求开、单次票据、票据年龄窗口、应用层幂等键、默认关闭；TLS 1.3 规定服务器在 HRR 后必须拒绝 early data。

**Q5：前向安全是什么，RSA 密钥交换为什么被淘汰。** 期望答案：前向安全指长期私钥泄露不影响历史会话。ECDHE 每次握手生成临时密钥对，会话结束即丢弃；RSA 密钥交换用服务器长期公钥加密 pre-master，私钥泄露即可解密全部历史流量。RSA 还有 PKCS#1 v1.5 填充预言（ROBOT），所以 TLS 1.3 直接删除，TLS 1.2 也应只开 ECDHE。

**Q6：TLS 1.3 为什么更快。** 期望答案：客户端在 ClientHello 里就带 key_share，省掉一个 RTT；恢复可 0-RTT；套件空间小、握手消息少；证书加密但不再需要额外的 ServerKeyExchange 往返。安全上删除 RSA KX/CBC/RC4/压缩/重协商，强制 AEAD，证书握手强制前向安全，并用 transcript 哈希保护整个握手。

**Q7：证书链不全为什么部分客户端失败。** 期望答案：服务器只发叶子证书，没发中间 CA；桌面浏览器可能通过 AIA 自动补拉，移动端/Java 客户端不会，于是报 `unable to get local issuer certificate`。修复是配置 fullchain（叶子 + 所有中间证书，不含根），并用多客户端验证。

**Q8：HSTS preload 有什么坑。** 期望答案：preload 是浏览器内置列表，不是响应头；`includeSubDomains` 会把所有子域（包括没有证书的内网子域）一起强制 HTTPS，导致不可达；移除要响应头去掉 preload 并提交表单，6~12 周才覆盖大多数用户；`max-age=0` 只清动态策略，清不掉 preload。hstspreload.org 目前认为 preload 收益有限、不再推荐，因为主流浏览器会自动 HTTPS-first。

**Q9：OCSP 为什么衰落，stapling 解决什么。** 期望答案：OCSP 每次连接多一个 RTT、向 CA 暴露用户访问的站点、responder 不可达时浏览器软失败放行，实际防护有限。stapling 让服务器把响应附在握手里，省 RTT 且保护隐私；但配置复杂、可能过期，TLS 1.3 恢复握手根本不发证书，stapling 也带不上。CA/B 已把 OCSP 改为可选、CRL 强制，Let's Encrypt 2025 年关闭 OCSP；行业转向 CRL + CRLite/CRLSets + 7 天短证书。

**Q10：ECH 解决什么，局限是什么。** 期望答案：ECH 把 ClientHelloInner 用 HPKE 加密，外层只暴露 public_name，防止旁观者从 SNI 推断访问域名；配置通过 DNS HTTPS/SVCB 记录分发。2026 年 3 月已发布为 RFC 9849（配套 RFC 9848）。局限：明文 DNS 仍泄漏、IP/流量元数据仍在、企业 TLS 检查会失效、失败回退可见、不提供匿名。

**Q11：mTLS 和普通 TLS 的区别，K8s 怎么落地。** 期望答案：普通 TLS 只验证服务器；mTLS 还要求客户端出示证书，服务器用私有 CA 验证。TLS 1.3 下客户端 Certificate/CertificateVerify 也是加密的。K8s 里通常由 Istio/cert-manager 通过 SDS 自动签发短寿命证书，SPIFFE ID 作为身份，PeerAuthentication STRICT 强制 mTLS；应用不要直接信任 `X-Forwarded-Client-Cert` 头。

**Q12：HTTPS 是否等于安全。** 期望答案：不等于。HTTPS 只保证传输中的机密性、完整性与服务器身份；不防 XSS/SQLi/越权、不防服务器被控、不防钓鱼（DV 证书谁都能申请）、不隐藏 IP 与部分元数据、终止点之后可能是明文。它是必要条件，不是充分条件。

---

## 10. 参考资料

RFC 文本均可在 https://www.rfc-editor.org/rfc/ 按编号查阅：

- TLS 与传输：RFC 8446（TLS 1.3）、RFC 5246（TLS 1.2）、RFC 8996（弃用 1.0/1.1）、RFC 9325（安全使用建议）、RFC 7507（FALLBACK_SCSV）、RFC 5746（安全重协商）。
- PKI 与证书：RFC 5280（X.509/CRL）、RFC 6125（域名身份）、RFC 6960（OCSP）、RFC 6962 与 RFC 9162（CT v1/v2）、RFC 7633（must-staple）、RFC 7627（EMS）。
- 签发与部署：RFC 8555（ACME）、RFC 8737（TLS-ALPN-01）、RFC 8659（CAA）、RFC 6797（HSTS）、RFC 7301（ALPN）、RFC 6066（SNI/status_request）。
- 新协议：RFC 9849（ECH）、RFC 9848（ECH DNS 引导）、RFC 9460（SVCB/HTTPS 记录）、RFC 9180（HPKE）、RFC 9000/9001/9114（QUIC/HTTP3）、RFC 9113（HTTP/2）。
- CA/Browser Forum：[Baseline Requirements](https://cabforum.org/working-groups/server/baseline-requirements/requirements/)、[SC-081v3 有效期缩短](https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/)、[SC-063v4 OCSP 可选](https://cabforum.org/2023/07/14/ballot-sc063v4-make-ocsp-optional-require-crls-and-incentivize-automation/)。
- 工程资料：[HSTS Preload List](https://hstspreload.org/)、[MDN HSTS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security)、[MDN TLS](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security)、[OpenSSL 文档](https://docs.openssl.org/)。

---

## 11. 附：一页速记

**三句话**

1. HTTPS = HTTP + TLS；TLS 用非对称握手换出对称密钥，再用 AEAD 保护数据，用证书链证明服务器身份。
2. 前向安全靠每次握手的临时 ECDHE；TLS 1.3 在不使用 PSK 时强制 (EC)DHE，删除 RSA 密钥交换/CBC/压缩/重协商，新建连接 1 RTT，恢复可 0-RTT。
3. 证书验证是「构链 → 验签 → 有效期 → SAN → 用途 → 约束 → 吊销 → CT」的固定顺序；链不全、过期、域名不匹配是最常见的三类故障。

**关键数字**

| 项 | 值 |
| --- | --- |
| TLS 1.2 / 1.3 规范 | RFC 5246 / RFC 8446 |
| TLS 1.3 新建/恢复 RTT | 1 / 1（可 0-RTT） |
| 公共证书最长有效期 | 200 天（2026-03-15 起），2027 年 100 天，2029 年 47 天 |
| 短寿命证书门槛 | ≤7 天（2026-03-15 起） |
| HSTS preload max-age 下限 | 31536000 秒 |
| preload 移除生效 | 6~12 周覆盖多数 Chrome 用户 |
| ECH 标准 | RFC 9849（2026-03） |
| 后量子混合组 | X25519MLKEM768 |

**高频对比**

- RSA 密钥交换 vs ECDHE：前者无前向安全、可被 ROBOT；后者临时密钥、TLS 1.3 首选。
- Session ID vs Ticket：前者服务器有状态，后者无状态但票据密钥泄露影响面大。
- CRL vs OCSP：前者可缓存但大，后者实时但多 RTT、隐私差、软失败；2026 年主流是 CRL + CRLite/CRLSets + 短证书。
- HSTS vs preload：前者是响应头（首次访问仍有窗口），后者是浏览器内置列表（不可快速回滚）。
- TLS 终止 vs 直通：前者可 L7 路由/WAF/缓存但中间可见明文，后者端到端但失去 L7 能力。

**排错顺序**

`openssl s_client -servername` 看版本/套件/链 → `-showcerts` 看中间证书 → `-status` 看 stapling → `openssl verify` 看链校验 → `curl -v` 看 ALPN/证书主体 → `nmap --script ssl-enum-ciphers` 看套件 → SSL Labs 看综合配置。
