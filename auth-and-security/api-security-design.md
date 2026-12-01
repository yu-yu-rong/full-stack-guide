# API 安全与开放平台：签名、防重放与服务间认证

> 一句话概括：API 安全不是「套上 HTTPS」就完事——认证证明调用方是谁，签名证明报文没被篡改、也没被重放，鉴权决定能拿什么，风控限流兜住自动化滥用；
> 本文以开放平台签名协议为主线，讲清每个机制解决哪个威胁、边界在哪、工程上怎么落地。

预计阅读时间：大约 60 分钟

所属主题：[认证授权与安全常见面试题总结](summary.md)

本文以 2026 年工程实践为基线（JDK 17/21、Spring Boot 3.x、Redis 7.x），协议与代码均为可直接落地的最小集。密码学原语细节（HMAC/GCM 选型与陷阱）归 [密码学实践](crypto-practice-and-pitfalls.md)，限流算法细节归 [限流、熔断与降级](../distributed-systems/rate-limiting-and-circuit-breaking.md)，TLS 机制归 [HTTPS 与 TLS](../network/https-and-tls.md)，本篇只讲 API 层的组合与取舍。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、4、6.1~6.3 | API Key 为什么不是强认证、签名和 HTTPS 各防什么、Webhook 怎么验 |
| 中级（1~3 年） | 全部，重点 3、5、7 | 能独立设计签名协议、防重放实现、HMAC 与 RSA 的二选一 |
| 高级（3 年+） | 3.4~3.5、4.3、5.3、7.2、8 | nonce 存储与 fail-open 抉择、密钥轮换并行期、服务间身份、网关信任边界 |
| 选型/架构 | 2.1、4、7、8、10 | 认证方案对比、零信任路线、网关与业务侧职责切分、GraphQL 风险清单 |

目录：

1. API 安全的威胁面：认证、鉴权、风控、限流的分工
2. API 认证方案选型：五种方案与 API Key 的真实定位
3. 开放平台签名协议设计：规范化串、防重放与错误码（场景题重点）
4. 有 HTTPS 为什么还要签名（高频认知题）
5. HMAC vs RSA/ECDSA：共享密钥与非对称签名的二选一
6. Webhook 安全：签名验签、重试幂等与 IP 白名单
7. 服务间认证：从「内网即可信」到零信任
8. 网关层安全能力：鉴权卸载、限流配额与防刷组合
9. 数据出口控制：脱敏、防遍历与导出审计
10. GraphQL/BFF 特有面：内省、批量 DoS 与字段级权限
11. 高频追问集
12. 参考资料

---

## 1. API 安全的威胁面：认证、鉴权、风控、限流的分工

### 1.1 公开 API 的四种滥用

**结论**：一旦 API 可从公网访问，威胁就从「人」变成了「自动化程序」——爬虫、刷子、遍历、重放，四类滥用的防御手段完全不同，混为一谈是设计失误的第一步。

| 滥用形态 | 攻击者在做什么 | 对应防线 | 归属章节 |
| --- | --- | --- | --- |
| 爬虫/遍历 | 无认证批量抓数据、枚举 ID（`/orders/10001`、`/orders/10002`…） | 认证 + 对象级鉴权 + 出口控制 | 本文 §9；越权细节见 [访问控制与 RBAC](access-control-and-rbac.md) |
| 刷子 | 认证、限流都合规，但用脚本自动化「人该做的事」（抢券、秒杀、签到薅羊毛） | 风控（设备指纹/行为特征/验证码） | 本文 §8.3；对应 OWASP API6「Unrestricted Access to Sensitive Business Flows」 |
| 重放 | 截获一次合法请求（含完整签名头），原样重发骗过业务 | 时间戳 + nonce 防重放 | 本文 §3.3~3.5 |
| 密钥泄露 | 从客户端代码、日志、配置仓库里拿到 appSecret 后随意伪造 | 密钥管理 + 轮换 + 非对称签名 | 本文 §3.1、§5 |

OWASP 在 2023 年发布的 [API Security Top 10](https://api-security.owasp.org/editions/2023/en/0x11-t10)（截至本文写作仍是最新正式版）里，前三名（API1 BOLA、API2 Broken Authentication、API3 BOPLA）全是「授权与认证」问题——API 攻击面与 Web 应用最大的不同在于：**攻击发生在请求本身的字段上（对象 ID、token、scope），而不是渲染层**，扫描器很难自动发现，必须逐条设计防线。

### 1.2 重放攻击：攻击者需要先拿到什么

**机制**：重放不需要破解任何东西——攻击者只要「截获一份完整合法的请求」（抓包、日志、代理、TLS 1.3 的 0-RTT 数据——加密但协议层允许重放，见 [HTTPS 与 TLS · 0-RTT](../network/https-and-tls.md)），就可以在自己的连接里原样重发。服务端看到的签名、参数全部合法，唯一能区分的手段是**业务层的时效与唯一性约束**。这就是签名协议里 timestamp + nonce 存在的全部理由（§3）。

**边界与代价**：只读、幂等、无副作用的 GET 请求，重放危害有限（多查一次而已）；重放防护的真正目标是**有副作用的请求**——转账、下单、发货回调。防御范围跟着副作用走，不必给所有接口上同一强度的锁。

### 1.3 认证、鉴权、风控、限流的分工表

**结论**：这四件事回答四个不同的问题，互相不可替代；签名协议只能承担「认证 + 完整性 + 防重放」，防刷和过载保护必须另建。

| 职责 | 回答的问题 | 典型手段 | 失效时的表现 |
| --- | --- | --- | --- |
| 认证 Authentication | 你是谁 | API Key / HMAC 签名 / OAuth2 token / mTLS | 冒充、匿名滥用 |
| 鉴权 Authorization | 你能做什么 | RBAC、scope、对象级校验 | 越权（BOLA/BFLA，见 [访问控制与 RBAC](access-control-and-rbac.md)） |
| 风控 | 你是不是「正常」的调用者 | 设备指纹、行为特征、验证码 | 刷子、黄牛、撞库（认证鉴权全合法照样被薅） |
| 限流/配额 | 你调了多少 | 令牌桶、配额、计费 | 服务被拖垮、资源被刷爆（算法见 [限流专题](../distributed-systems/rate-limiting-and-circuit-breaking.md)） |

**追问：一个带合法签名的刷子请求，签名协议防得住吗？** 防不住。签名证明「请求来自真实接入方且未被篡改」，不证明「这个接入方在干人事」。刷子拿着合法密钥自动化抢券，靠的是风控与业务规则。面试里能分清「签名防机器冒充、不防合法密钥作恶」，说明威胁建模过关。

---

## 2. API 认证方案选型：五种方案与 API Key 的真实定位

### 2.1 五种方案对比

**结论**：没有「最好的认证」，只有匹配调用方类型与威胁模型的认证。选型先问三个问题：调用方是浏览器还是服务端？密钥能不能安全地存在调用方？需不需要每请求级的抵赖证据？

| 方案 | 强度 | 实现成本 | 密钥轮换难度 | 适用场景 | 不适用 |
| --- | --- | --- | --- | --- | --- |
| API Key（裸 key 传输） | 弱：key 即凭据，泄露即冒用 | 极低 | 低（重发一个） | 只读公开数据、用量统计、配额标识 | 任何有副作用或敏感数据的接口 |
| API Key + HMAC 签名 | 强：key 是标识、secret 不上线 | 中（双方实现规范化串） | 中（需双密钥并行期） | 服务端↔服务端的开放平台、内部系统间 | 浏览器端（存不了 secret，见 §3.1 边界） |
| OAuth2 client_credentials | 强：短期 token + scope 粒度 | 中（需授权服务器） | 低（token 短寿命自然轮换） | 开放平台标准协议、企业间系统集成 | 细节归 [OAuth2 专题](oauth2-and-oidc.md) |
| mTLS 双向证书 | 最强：证书即身份，TLS 层完成认证 | 高（证书签发/吊销/续期） | 中（证书生命周期管理） | 金融、强合规、服务间认证 | 大规模第三方开发者接入（证书分发成本高） |
| 服务账号 + 短期 JWT | 强：token 携带身份与 aud | 中（每服务需验签） | 低（分钟级过期） | 服务间认证、跨语言跨网络域 | 见 §7 专述 |

三条常用的组合拳：

- **API Key 定位 + OAuth2 补强**：key 做配额标识，token 做真实认证——大多数云厂商开放 API 的实际形态；
- **mTLS 做通道认证 + client_credentials 发 token**：即 RFC 8705 的证书绑定 token（§7.2）；
- **HMAC 签名覆盖「token 保护不到的」**：请求完整性与防重放，与 token 类方案正交，可叠加。

### 2.2 API Key 的真实定位：身份标识不是强认证

**结论**：API Key 本质是一把「共享的明文口令」——谁持有它，谁就能完整冒充这个接入方；它能标识「这次调用大概率来自谁」，但提供不了「这次调用确实来自谁」的证明。把它当身份标识（配额、计费、日志维度）是正确的用法；把它当强认证是事故之源。

**机制**：裸 API Key 的三个结构性缺陷：

| 缺陷 | 具体表现 |
| --- | --- |
| 无每请求证明 | key 本身就是全部凭据，抓到一次等于拿到永久权限；签名方案里抓到整个请求也无法伪造下一个请求 |
| 无时效 | 不轮换就永远有效；泄露后没有「自动过期」兜底 |
| 传播面失控 | 放在 URL query 会进访问日志、Referer、代理日志；放在移动端/前端代码里等于公开（**浏览器端永远无法安全持有 secret**） |

**边界与代价**：API Key 也不是一无是处——它零成本、零依赖，对「只读、公开、无副作用」的数据接口（天气、汇率、新闻聚合）强度足够，且天然适合做计费维度。正确的升级路径是：**key 当标识，secret + 签名当认证**（§3），或直接换 OAuth2 client_credentials。

**追问：为什么浏览器端 SPA 不能用 HMAC 签名调开放 API？** 签名需要 secret，而前端代码对用户完全可见，secret 打进包里就是公开。浏览器端应该走「用户身份」而非「应用身份」：会话 Cookie 或用户 token（见 [认证基础与会话](auth-basics-and-session.md)、[JWT 深度解析](jwt-deep-dive.md)），应用维度的防滥用交给风控与限流。HMAC 签名的适用边界就是「服务端持有 secret 的调用方」。

---

## 3. 开放平台签名协议设计：规范化串、防重放与错误码（场景题重点）

这是场景设计题的最高频出题点：「设计一个开放平台 API 签名协议」。下面给一套完整可落地的最小设计，四个组成部分：凭据分发、签名算法、防重放、错误码。

### 3.1 凭据分发：appKey/appSecret

**结论**：appKey 是公开的身份标识，appSecret 是对称密钥、只存在于双方服务端——协议安全的地基就是「secret 永不出现在网络、日志、URL 里」。

| 事项 | 规则 | 理由 |
| --- | --- | --- |
| 生成 | appKey 可读可记（`app_` 前缀）；appSecret 用 CSPRNG 生成 ≥ 256 bit（32 字节） | secret 熵直接决定暴力破解难度，见 [密码学实践](crypto-practice-and-pitfalls.md) |
| 分发 | 开发者控制台生成，**完整值只显示一次**，此后只显示尾 4 位 | 控制台数据库里也只存哈希或加密值（KMS 信封加密），库泄露不至于全量沦陷 |
| 传输位置 | appKey/timestamp/nonce/signature 全部放请求头 | query 会进各级访问日志；签名串长，不适合放 URL |
| 存储位置 | 调用方：配置中心/密管服务，不进代码仓库；提供方：加密存储，运行时解密 | secret 进 Git 历史等于公开，撤不干净 |
| 轮换 | 提供双密钥并行期（§5.3），控制台自助轮换 + 强制轮换策略 | 「泄露后秒吊销」依赖轮换机制的可用性 |

**边界与代价**：对称密钥模型的代价在提供方一侧——**数据库里必须能还原 secret（验签要用），提供方库泄露 = 所有接入方都可被伪造**。这是 HMAC 方案的天花板，也是高安全场景换非对称签名（§5）的直接理由。

### 3.2 签名算法与规范化串：经典坑清单

**结论**：`sign = HMAC-SHA256(appSecret, 规范化串)`。签名协议 90% 的接入工单来自**双方对「规范化串」的理解不一致**——规范化规则越机械、越少自由度，协议越可靠。

规范化串的推荐构造（一行式，供双方按字节复现）：

```text
canonical =
    HTTP_METHOD（大写）                          + "\n"
  + PATH（不含 host，保持原编码）                 + "\n"
  + 规范化 QUERY STRING                          + "\n"
  + hex(SHA256(raw body))（空 body 为空串哈希）   + "\n"
  + TIMESTAMP（秒级 epoch）                      + "\n"
  + NONCE
```

```mermaid
sequenceDiagram
    autonumber
    participant C as 调用方 SDK
    participant G as API 网关
    participant R as Redis
    C->>C: 构造规范化串 → HMAC-SHA256 签名
    C->>G: POST /v1/orders + appKey/timestamp/nonce/signature 头
    G->>G: ① appKey 有效？ ② |now − ts| ≤ 300s？
    G->>G: ③ 重组规范化串 → HMAC 验签（常数时间比较）
    G->>R: ④ SET nonce:{appKey}:{nonce} NX EX 660
    R-->>G: OK = 首次 / nil = 重复（重放）
    G->>G: ⑤ 验证通过才转发与解析 body
```

为什么 body 用**哈希**参与而不是直接拼接：规范化串必须单行确定性——raw body 里有换行、二进制不可打印，直接拼进串里两侧几乎必然不一致；对 body 原始字节求 SHA-256 后，无论 body 是 JSON、表单还是二进制，都收敛成一个定长十六进制行。这也是 AWS SigV4 的做法（其规范化请求由方法、路径、规范化查询串、规范化头部、签名头部列表、body 哈希按行拼接构成）。

经典坑清单，每一条都是真实工单：

| 坑 | 现象 | 协议必须写死的规则 |
| --- | --- | --- |
| 参数未排序 | 双方各自实现，同参数偶发验签失败 | 按参数名**字节序**升序；同名参数按值升序 |
| URL 编码不一致 | `+` 与 `%20`、`%2F` 与 `%2f`、双重编码混用 | 约定唯一编码函数：先统一 decode 到原始值，再按规则重新编码（空格 = `%20`、保留字符不编、十六进制统一大小写），并在文档给编码示例 |
| 空值与数组 | 空 value 参不参与？数组拼法不定？ | 空值保留 `k=` 参与排序；数组固定重复 key（`k=a&k=b`），不用 `k[]`；语义在文档给全例 |
| body 处理顺序 | 用「反序列化后再序列化」的 body 算哈希 | 永远对**原始字节**哈希；JSON 的 key 顺序与空格一变哈希就变 |
| 头部参与签名 | 经过代理/网关后 User-Agent、Content-Length 被改写，验签必挂 | 默认**不签任何传输头**；确需签只签自定义 `X-*` 头，多值头的拼接方式写进协议 |
| 时间单位与字符集 | 秒 vs 毫秒、GBK vs UTF-8 混发 | 固定秒级 epoch；规范化串与 secret 一律 UTF-8 字节 |

**边界与代价**：规则越多，接入成本越高。降低成本的实践是**官方 SDK 收口**：提供方维护各语言 SDK，规范化逻辑只在 SDK 里实现一份，文档只描述协议供自研方对照——这是 Stripe/AWS 类平台的通行做法。

**追问：参数排序为什么按字节序而不是字典序？** 字典序依赖 locale（不同运行环境对同一字符串排序可能不同），字节序跨语言跨平台确定。同理，编码要在排序**之前**完成并保持一致——「先编码后排序」与「先排序后编码」会产生不同结果，协议必须指定其一。

### 3.3 防重放（一）：timestamp 容差窗口

**结论**：timestamp 的职责只有一个——**把「必须保存 nonce 去重记录」的时间范围限制在一个小窗口**。它单独使用防不了重放，但没有它，nonce 去重的存储成本没有边界。

**机制**：服务端校验 `|now − timestamp| ≤ 300s`（±300s 双向容差，客户端时钟偏快偏慢都能容忍）。窗口取 300 秒的依据：Stripe Webhook 签名的默认容差是 5 分钟、AWS 要求「签名请求须在时间戳 5 分钟内到达」，两条独立的业界先例都收敛在同一数量级——这是工程平衡值，不是密码学常数。

| 窗口大小 | 收益 | 代价 |
| --- | --- | --- |
| 调小（如 60s） | nonce 存储更小、可重放窗口更小 | 依赖双方 NTP 严格对时，时钟漂移误杀率上升 |
| 调大（如 30min） | 对时要求宽松 | nonce 去重存储线性膨胀；重放窗口变大 |

**边界与代价**：运维上最大的坑是**调用方时钟漂移**——虚拟机暂停恢复、容器时钟不同步，会让某接入方全量请求突然变成 `SIGNATURE_EXPIRED`。因此过期错误要按 appKey 维度监控告警（§3.6），并在文档显著位置写「先对时再排查」。服务端自身时钟同样依赖 NTP，这是全协议的单点前提。

### 3.4 防重放（二）：nonce 去重，Redis SETNX + TTL

**结论**：nonce 是调用方生成的 ≥128 bit 随机数，服务端在容差窗口内对其去重；实现就是一条原子命令：`SET nonce:{appKey}:{nonce} 1 NX EX 660`，TTL 取容差窗口的 2 倍以上（示例 660s 留时钟偏差余量），窗口外自然过期。

**机制**（三步）：

```java
// 防重放第三步：nonce 去重。注意：必须在验签通过之后才执行（顺序即安全，见下）
String key = "api:nonce:" + appKey + ":" + nonce;
Boolean first = redis.opsForValue().setIfAbsent(key, "1", Duration.ofSeconds(660));
if (Boolean.FALSE.equals(first)) {
    throw new ReplayAttackException(appKey);   // 401 REPLAY_DETECTED
}
// TTL 660s ≥ 2 × 300s：窗口内（含边缘到达）的任何重放都命中已有 key；
// 窗口之外的请求已被 timestamp 检查拒绝，key 无需长期保存，TTL 到期自然清理
```

1. **为什么 TTL 要取窗口的 2 倍以上**：timestamp 落在窗口边缘（±300s）的请求在到达时仍合法，nonce 记录必须活得比「任何还可能到达的合法请求」更久；示例取 660s（约 2.2 倍）留时钟偏差余量。
2. **为什么 key 带 appKey 前缀**：去重空间按接入方隔离——否则一个接入方的 nonce 生成缺陷会消耗全局去重空间，干扰其他接入方（跨租户干扰）。
3. **为什么验签必须在写 nonce 之前（顺序即安全）**：nonce 写入消耗 Redis 存储。若先写 nonce 后验签，攻击者可以用垃圾请求灌满去重空间（每个 SETNX 都会建 key）；把 nonce 放在验签之后，**只有持有 secret 的合法请求才能触碰去重存储**，垃圾流量在验签层就被拦截。

**边界与代价**：

| 维度 | 分析 |
| --- | --- |
| 内存估算 | 1000 QPS × 660s TTL × ~100B/entry ≈ 70MB 量级，单实例可承受；QPS 更高时按 key 前缀天然分片到 Redis Cluster |
| Redis 不可用 | **fail-open 还是 fail-closed 必须显式决策**：资金类接口 fail-closed（拒绝服务 + 降级告警），只读接口可 fail-open（接受窗口内重放风险 + 告警）。默认值不存在，拍脑袋等于埋雷 |
| 原子性 | SETNX 是单 key 原子操作，无需 Lua；SET + EXPIRE 两步写法在两步之间宕机时会留下永不过期的 key——用一条 `SET ... NX EX` 而不是两步 |
| nonce 来源 | 必须 CSPRNG ≥128 bit（如 UUID v4 或 16 随机字节 hex）。用自增序列则可预测且多实例下协调成本高 |

**追问：只有 timestamp 或只有 nonce 行不行？** 都不行。只有 timestamp：窗口内（最长 10 分钟）可无限重放。只有 nonce：去重记录必须永久保存（否则过期后重放又合法），存储无界——攻击者还能通过重放逼你扩容。**timestamp 划定窗口、nonce 保证窗口内唯一**，组合起来才是「有界存储 + 无重放」的完整解。

### 3.5 校验顺序与错误码设计

**结论**：校验按「无存储 → 有 CPU → 有存储」排序：appKey 有效性 → timestamp 窗口 → 验签 → nonce 去重；错误码把「签名失败、签名过期、重放」分成三个不同 code——排查效率与安全信息泄露在这里做权衡。

| 顺序 | 检查 | 失败返回 | 排序理由 |
| --- | --- | --- | --- |
| ① | appKey 存在且未禁用 | `401 INVALID_APP_KEY` | 零成本；不存在/禁用统一返回，不给枚举信息 |
| ② | `|now − ts| ≤ 300s` | `401 SIGNATURE_EXPIRED` | 零成本零存储；把调用方最常见的问题（时钟）最先报出来 |
| ③ | 重组规范化串验签 | `401 SIGNATURE_MISMATCH` | HMAC 一次 CPU 开销，先于任何存储写入 |
| ④ | nonce 去重 | `401 REPLAY_DETECTED` | 唯一有存储写入的检查，放最后 |

错误码设计三条原则：

1. **过期与不匹配必须分开**：`SIGNATURE_EXPIRED` 直指时钟问题，`SIGNATURE_MISMATCH` 直指规范化串实现——合并成一个「签名错误」会把接入方排查时间放大十倍。这两个 code 不泄露攻击面：攻击者没有 secret，无论拿到哪个 code 都伪造不出合法请求。
2. **认证失败统一 401，鉴权失败 403**：语义分层与 HTTP 口径对齐（401/403 辨析见 [HTTP 语义专题](../network/http-semantics-caching-and-cookies.md)）。
3. **限流用 429 + Retry-After**，与认证错误区分开（§8.2）——刷子探测签名时看到 429 会误以为只是限流，降低探测价值。

**边界与代价**：明细错误码对合法接入方是排障利器，对攻击者是免费探测反馈。开放平台的标准权衡是：**明细码只对「验签已通过」或「appKey 已认证」之后的阶段提供**，①② 阶段的响应保持粗粒度，探测者得不到「哪一步差多少」的精确信息。

---

## 4. 有 HTTPS 为什么还要签名（高频认知题）

### 4.1 TLS 到底保障了什么

**结论**：TLS 保证「这段连接上的字节流不被告窃听、篡改，对端身份可信」；它保护的是**传输通道**，不是**请求本身**。通道之外的一切——TLS 终止后的内网链路、跨连接重放、业务级抵赖——都不在 TLS 的能力范围内。机制细节见 [HTTPS 与 TLS](../network/https-and-tls.md)，本节只谈 API 视角的分工。

### 4.2 签名补的三件事

**机制**：逐威胁对照，哪些是 TLS 的盲区、签名如何补位：

| 威胁 | TLS 能防吗 | 签名能防吗 | 说明 |
| --- | --- | --- | --- |
| 传输窃听/篡改 | ✅ | ✅（篡改即验签失败） | TLS 的本职；签名是第二道完整性 |
| 假冒服务端 | ✅（证书） | — | TLS 证书体系 |
| **TLS 终止后内网明文** | ❌ | ✅ | 生产网关/负载均衡普遍终止 TLS（[TLS 终止位置](../network/https-and-tls.md)），边缘之后的链路是明文或重新加密——签名作为应用层完整性随请求走到最终业务服务，实现端到端校验 |
| **跨连接重放** | ❌ | ✅（timestamp+nonce） | TLS 的防重放只在单条连接内有效（记录序号）；抓包者拿到完整请求后可以在自己的新连接里原样重发，TLS 1.3 的 0-RTT 数据更是协议层就允许重放（见 [0-RTT](../network/https-and-tls.md)）。应用层 timestamp+nonce 是唯一封住「重放窗口」的手段 |
| **业务级防抵赖/审计** | ❌（mTLS 只到证书级） | ✅ | 每个请求的签名是可落库、可回放验证的审计证据；配合非对称签名（§5）可做到「只有调用方私钥能产生」的强证据 |
| 密钥泄露后伪造 | ❌ | ❌（HMAC 模型下） | secret 泄露后攻击者可正常签名——签名防不了密钥泄露本身，靠的是轮换机制与非对称模型限制影响面（§5） |

一句话总结面试口径：**TLS 防「路上被偷看篡改」，签名防「报文被原样重放、落地后被中途改动、出了事说不清是谁发的」**。三者交集只在「完整性」上，属于纵深防御而非重复建设。

### 4.3 什么时候签名是多余的

**边界与代价**：签名不是免费品——调用方实现规范化串、提供方维护接入与轮换，都是实打实的成本。以下场景可以不上签名：

- **纯内网 API 且网络边界严格隔离**（零信任视角的例外说明见 §7）：威胁面里没有「第三方调用方」，完整性由 TLS/网络层保障；
- **已部署 mTLS 且证书与请求生命周期绑定**（RFC 8705 证书绑定 token，§7.2）：证书私钥即每请求证明；
- 只读、幂等、无敏感数据的公开接口：重放无收益，完整性由 TLS 覆盖。

必须上签名的场景：资金与订单类副作用接口、需要向第三方提供审计证据的接口、请求路径经过多个不可信跳（开放平台天然如此）、接入方密钥面广且泄露概率不可忽视。判断标准始终回到 §1.1 的威胁清单，而不是「大厂都做了我们也做」。

**追问：TLS 终止后内网重新加密，不就没这个问题了？** 重新加密保护的是内网链路，但「TLS 终止点」成了一个信任边界：终止点之后任何一层（网关日志、服务网格、内网抓包）看到的都是明文请求，都可以重放或改写。签名把完整性与新鲜度绑定在请求本身上，信任边界内的每一跳都可以独立校验——这正是「端到端 vs 逐跳加密」的经典论点在 API 层的体现。

---

## 5. HMAC vs RSA/ECDSA：共享密钥与非对称签名的二选一

### 5.1 机制对比

**结论**：HMAC 双方持同一把 secret，**验签方自己也能伪造签名**——提供方无法向第三方证明「这个请求确实来自接入方」；RSA/ECDSA 私钥只在调用方，服务端只存公钥，每请求签名都是可审计的抵赖证据。开放平台的二选一，本质上是在问：**你需要什么级别的抵赖性**。原语细节归 [密码学实践](crypto-practice-and-pitfalls.md)，本节只谈协议层的取舍。

| 维度 | HMAC-SHA256 | RSA / ECDSA（RS256 / ES256） |
| --- | --- | --- |
| 密钥形态 | 对称：双方持同一 secret | 非对称：调用方持私钥，服务端只存公钥 |
| 谁能产生合法签名 | 双方都能 | 只有私钥持有方 |
| 抵赖性 | 弱：无法向第三方证明请求来自接入方 | 强：私钥签名即审计证据 |
| 服务端库泄露后果 | **所有接入方的 secret 一起沦陷** | 公钥泄露无影响，影响面限于单个调用方私钥 |
| 性能 | 快（一次 HMAC，µs 级） | 慢一个数量级（RSA 验签尤重；ECDSA 显著优于 RSA） |
| 基础设施 | 无 | 公钥分发（JWKS/证书）+ kid 版本标识 |
| 适用 | 内部系统间、性能敏感、接入方可控 | 开放平台强安全、金融、需要审计证据 |

### 5.2 验签代码示例（Java）

```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.HexFormat;

/**
 * HMAC-SHA256 验签最小实现（JDK 17+，HexFormat 为 JDK 17 API）。
 * canonical 的构造规则见 3.2，两侧必须逐字节一致。
 */
public final class ApiSignatures {

    public static String sign(String secret, String canonical) throws Exception {
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
        return HexFormat.of().formatHex(mac.doFinal(canonical.getBytes(StandardCharsets.UTF_8)));
    }

    /** 验签：先重算再比较；比较必须常数时间。 */
    public static boolean verify(String secret, String canonical, String provided) throws Exception {
        byte[] expected = sign(secret, canonical).getBytes(StandardCharsets.UTF_8);
        byte[] actual = provided.getBytes(StandardCharsets.UTF_8);
        return MessageDigest.isEqual(expected, actual);   // 常数时间；严禁 expected.equals(actual) 或 ==
    }
}
```

非对称路径（强安全开放平台）：

```java
// 私钥在调用方，服务端只存公钥；公钥按 kid 从 JWKS/证书中选取
Signature verifier = Signature.getInstance("SHA256withRSA");   // ECDSA 用 "SHA256withECDSA"
verifier.initVerify(publicKey);
verifier.update(canonical.getBytes(StandardCharsets.UTF_8));
boolean ok = verifier.verify(Base64.getDecoder().decode(provided));
```

两段代码共同的纪律：**比较必须常数时间**（`MessageDigest.isEqual`）。逐字节短路比较会泄漏「前缀对了多少位」的时序信号，理论上可用于逐字节猜签名；`==` 与 `String.equals` 都不达标。

### 5.3 密钥轮换：双密钥并行期

**结论**：轮换的第一原则是**先重叠后吊销**——任何「先吊销旧密钥再发新密钥」的顺序都会造成接入方停摆。标准做法是 kid（key ID）标识 + 双密钥并行验签。

```mermaid
flowchart LR
    A["T0：签发新密钥 kid2<br/>kid1/kid2 并行验签"] --> B["并行期 24~72h<br/>调用方迁移至 kid2<br/>监控 kid1 用量"]
    B --> C["kid1 用量归零<br/>T1：吊销 kid1"]
    C --> D["仅 kid2 有效"]
```

**机制**：请求头带 `X-Key-Id`（或复用签名头格式携带多签名）；服务端按 kid 选钥，kid 缺失时依次尝试两把（兼容旧 SDK）。并行期长度 = 迁移通知期 + 余量，业界参照：Stripe 签名密钥轮换时新旧 secret 可并行最长 7 天，签名头同时携带多个 v1 签名、验签方逐个比对（已对照官方文档核实）。

| 方案类型 | 轮换操作 | 服务端动作 |
| --- | --- | --- |
| HMAC（appSecret） | 控制台生成新 secret，双方同步切换 | 临时持有两把 secret 并行验签；并行期结束吊销旧值 |
| 非对称（调用方私钥） | 调用方更换密钥对，发布新公钥（kid 变化） | JWKS 缓存刷新 + 旧 kid 保留到并行期结束；证书路径下随证书续期 |

**边界与代价**：并行期 = 双份验签逻辑与更长的攻击窗口（旧密钥泄露在并行期内仍然有效），因此并行期要设死线并监控旧密钥用量——**用量归零才吊销**，而不是到点就吊销。另外轮换必须演练：只在文档里写「支持轮换」而从没轮换过的密钥机制，等于没有轮换机制。

**追问：为什么开放平台高安全场景宁可贵一点也要非对称？** 两个理由：其一，提供方数据库里只有公钥，库泄露不波及任何接入方（HMAC 模型下是全量沦陷，见 3.1 边界）；其二，每请求签名是接入方私钥产生的，可作为向监管/仲裁提交的抵赖证据。HMAC 的签名双方都能算，只能证明「持有密钥的某一方发的」，举证能力弱一档。

---

## 6. Webhook 安全：签名验签、重试幂等与 IP 白名单

### 6.1 为什么 Webhook 不能用固定 API Key：URL 即凭据

**结论**：Webhook 把调用方向反了——不是你调平台，而是平台把事件推到你的回调 URL。此时「认证」的问题变成：**你怎么知道这条推送真的来自平台，而不是任何人伪造的 POST？** 回调 URL 本身不能承担认证：URL 会出现在日志、配置、监控告警里，知道 URL 就能伪造事件。

**机制**：常见的错误设计是把一个固定 token 放在回调 URL 里（`https://me.example.com/hook?token=abc123`）——token 进 URL 就进日志（接收方自己的访问日志、平台侧告警快照），轮换还要改 URL 重新配置。正确形态与开放平台签名同源：**创建 Webhook 时约定一把端点专属 secret，平台对每次投递做签名，接收方验签**。签名方案在两家主流平台已高度收敛：

| 要素 | Stripe | GitHub |
| --- | --- | --- |
| 签名头 | `Stripe-Signature` | `X-Hub-Signature-256` |
| 签名输入 | `{t}.{raw body}`（t 为签名时间戳秒值） | raw body |
| 算法 | HMAC-SHA256(secret)，头内 `t=...` + `v1=...` | HMAC-SHA256(secret)，hex，前缀 `sha256=` |
| 时间戳容差 | 默认 300s，库实现可调 | 签名不含时间戳，重放防护靠接收方按投递 ID 幂等 |
| 密钥轮换 | 多个 v1 并行，旧 secret 可保留最长 7 天 | 编辑 Webhook 更换 secret |
| 辅助信号 | 官方公布回源 IP 段，推荐接收方白名单 | 提供回调网段查询 |

（以上对照 Stripe 与 GitHub 官方文档核实，见参考资料。）

### 6.2 签名验签流程与 raw body 顺序坑

**结论**：验签必须发生在**解析之前**，且必须用**原始字节**——「先反序列化成对象、再对对象重新序列化后验签」是最常见的实现错误，key 顺序和空白字符一变签名必挂。

```java
// Webhook 接收端：验签在解析之前，且用原始字节
@PostMapping("/webhook/stripe")
public ResponseEntity<String> onStripeEvent(HttpServletRequest request) throws IOException {
    byte[] raw = request.getInputStream().readAllBytes();    // 原始 body，一个字节都不能动
    String header = request.getHeader("Stripe-Signature");   // t=...,v1=...,v1=...
    if (!webhookVerifier.verify(raw, header)) {              // HMAC("{t}.{raw}")，容差 300s，常数时间比较
        return ResponseEntity.status(401).body("invalid signature");
    }
    Event event = objectMapper.readValue(raw, Event.class);  // 验签通过后才允许解析
    eventStore.recordOnce(event.getId(), event);             // 投递 ID 幂等去重（平台会重试，见 6.3）
    return ResponseEntity.ok("ok");
}
```

Spring 里拿 raw body 的两个坑：

| 坑 | 说明 |
| --- | --- |
| `@RequestBody SomeDTO` 直接绑定 | 绑定发生在控制器方法进入前，raw body 已被消费；DTO 上验不了签 |
| `ContentCachingRequestWrapper` | 它是「边读边存」，`getContentAsByteArray()` 只有在 body 被下游读过之后才有内容——想在解析**前**验签，它帮不上忙。要么自己包装 InputStream 做全量缓存，要么像上例直接收字节流 |

另一个容易被忽略的点：**中间层不能动 body**。接收方前面的网关若做了重新压缩、格式化、表单重编码，签名就会失败——这正是 Stripe 在签名头里附带 body 摘要（`payload` 字段）用于排障的原因。

### 6.3 重试与幂等：交付 ID

**结论**：Webhook 投递语义是 at-least-once——平台按指数退避多次重试直到收到 2xx，因此**同一个事件会被投递多次**，接收端必须按投递/事件 ID 幂等去重，否则「发货回调」重放一次就是重复发货。幂等去重的完整模式（唯一约束、状态机、Redis 去重）见 [幂等与去重](../distributed-systems/idempotency-and-dedup.md)，Webhook 场景的要点只有两条：

- 去重键用**事件 ID**（业务事件，重试共享）而非投递 ID（每次重试不同），按业务语义选；Stripe 每次投递（含重试）都会重新签名、时间戳刷新，时间戳容差防不了「平台自己重试」，只能防「窗口外的第三方重放」；
- 处理成功返回 2xx；**任何非 2xx（含验签失败的 4xx 与处理失败的 5xx）都会触发平台重试**——Stripe 的重试条件就是 non-2xx，按指数退避最长重试约 3 天。区分「验签失败 4xx」与「处理失败 5xx」的意义不在阻止重试，而在告警分级与日志归因（密钥配错 vs 业务异常）；真正的防线是按事件 ID 幂等去重。

### 6.4 IP 白名单辅助

**结论**：IP 白名单是签名之外的纵深防御信号，不能替代签名。平台（如 Stripe）公布专用回源 IP 段，接收方在网络层只放行这些来源——即使签名 secret 泄露，伪造请求也进不来；反向则不成立：来源 IP 合法不代表事件合法（IP 可能被探测借用）。两者叠加的价值是「secret 泄露 + IP 伪造」需要同时突破。

**追问：Webhook 签名和开放平台签名为什么长得像？** 因为它们解决的是同一个问题：「对端怎么证明这条报文没被动过、不是重放的」。差异只在密钥分发方式（平台推事件 vs 接入方调接口）与重放防护侧重（投递幂等 vs 请求窗口）。面试时把两者抽象成「签名协议 + 传输模型」两层来答，比背两个流程更显体系化。

---

## 7. 服务间认证：从「内网即可信」到零信任

### 7.1 「内网即可信」为什么不成立

**结论**：内网的可信度被高估了——它防的是「外部随机扫描」，防不了任何一次边界击穿之后的**横向移动**。「进来了就是自己人」的假设，正是零信任（Never Trust, Always Verify）要推翻的核心假设。

内网信任失效的四个现实通道：

| 通道 | 攻击路径 |
| --- | --- |
| 边界击穿后的横向移动 | 一个边缘 Pod/办公网被攻破后，攻击者用同一网络位置自由调用所有内网服务——内网明文 + 无认证意味着「一次击穿 = 全部沦陷」 |
| SSRF 跳板 | 业务漏洞让服务器替攻击者发内网请求（如 `url=http://user-service:8080/admin`），内网接口对外部输入无防线，见 [SSRF](../network/cors-and-web-network-security.md) |
| 内网嗅探与 ARP 欺骗 | 同二层网络内的抓包与 ARP 欺骗（见 [ARP 欺骗](../network/cors-and-web-network-security.md)），明文流量直接可读 |
| 来源 IP 可伪造 | 平坦网络里改个源 IP 就能冒充别的服务，基于 IP 的信任形同虚设 |

**边界与代价**：零信任不等于「所有服务间都要 mTLS」——它是把「信任来源」从网络位置换成工作负载身份。落地强度跟着数据敏感度走，见 7.2 的分层。

### 7.2 方案对比与选型

**结论**：服务间认证的四个梯队，从「只有网络位置」到「密码学工作负载身份」，成本与强度同步上升；选型按数据敏感度与合规要求切层，而不是一刀切。

| 方案 | 身份强度 | 传输保护 | 实现成本 | 适用 |
| --- | --- | --- | --- | --- |
| 内网明文 + 网络隔离（安全组/NetworkPolicy） | 无（只有网络位置） | 无 | 最低 | 低敏感内部服务；也是所有方案的地基（先收窄可达面） |
| mTLS（自建证书或 mesh） | 强（证书 = 工作负载身份） | 加密 + 双向认证 | 高（证书签发/吊销/轮换生命周期管理） | 金融、强合规；机制细节见 [mTLS](../network/https-and-tls.md) |
| 服务账号 + 短期 JWT | 强（token 携带身份、aud、scope） | 依赖 TLS | 中（每个服务要验签） | 跨语言、跨网络域；K8s ServiceAccount 投影 token（短寿命自动轮换）、云厂商 workload identity |
| Service mesh 身份（SPIFFE/SPIRE） | 强（SVID 短寿命、证明后自动签发轮换） | mesh 默认 mTLS | 高（mesh 基建） | 大规模微服务、应用代码无感接入 |

三个关键机制点：

- **短期 JWT 服务账号**：调用方用平台下发的身份（K8s SA、云 IAM 角色）换取分钟级过期、`aud` 指向目标服务的 JWT——token 泄露的影响窗口被 TTL 封顶，无需吊销机制兜底。一个服务代表用户调下游时，用 **OAuth2 Token Exchange（RFC 8693）**把自己的身份 token 换成「on-behalf-of 用户」的下游 token，用户身份贯穿调用链——协议细节归 [OAuth2 专题](oauth2-and-oidc.md)。
- **证书绑定 token（RFC 8705）**：mTLS 与 token 的合体——token 里写入客户端证书哈希（`cnf.x5t#S256`），资源服务器校验「连上来的证书」与「token 绑定的证书」一致，token 被偷了在别的连接里也用不了；不匹配按规范返回 `401 invalid_token`。
- **SPIFFE/SPIRE 一句话**：SPIFFE 用 `spiffe://trust-domain/path` 给每个工作负载发可验证身份（X.509 或 JWT 形态的 SVID），SPIRE 通过节点/工作负载证明完成签发与自动轮换，mesh（Istio 等）把它落成透明 mTLS。

**边界与代价**：mTLS 把认证下沉到 TLS 层，换来的是证书体系的全部运维成本（签发、吊销、续期、过期的连锁故障）；短期 JWT 把成本上移到应用层（每个服务验签），换来部署灵活性。零信任的架构演进路径（身份边界、微分段）归 [SSO 与身份联邦](sso-and-identity-federation.md)，本文只定「服务间选型」这一层。

**追问：网关已经做了认证，内网服务之间还要互相认证吗？** 要。网关认证解决「外部调用方是谁」，不解决「内网某个服务有没有资格调另一个服务」。内部服务间的调用同样需要身份（哪怕只是网络隔离 + 服务账号 token），否则横向移动与 SSRF 的跳板问题原样存在（§7.1）。

---

## 8. 网关层安全能力：鉴权卸载、限流配额与防刷组合

### 8.1 鉴权卸载与身份透传的信任边界

**结论**：网关适合承担「与业务无关的认证」（token 校验、签名预验、粗粒度 scope），不适合承担对象级鉴权；透传身份的内部头**必须剥离外部同名头**，否则内网任何人伪造一个 `X-User-Id` 就旁路了全部认证。

| 能力 | 放网关还是业务服务 | 原因 |
| --- | --- | --- |
| 认证（JWT 校验 / 签名验签 / nonce 去重） | 网关 | 一次验签全后端复用，接入方只对接网关 |
| 粗粒度鉴权（scope、路径、租户归属） | 网关 | 策略集中、变更不发布服务 |
| 对象级鉴权（BOLA：这单订单是不是你的） | **业务服务** | 需要业务上下文与数据，网关没有 |
| 限流 / 配额 | 网关 | 全局视角、按 appKey 维度收口 |
| 字段级脱敏 | 业务服务 / BFF | 数据在业务手里，见 §9 |
| 防刷风控 | 网关采集信号 + 风控平台决策 | 设备/行为信号需要集中评估 |

**机制**：透传链的正确姿势——网关验签/验 token 通过后，写入内部身份头（`X-App-Id`、`X-User-Id`、`X-Scopes`），并在入口处**先剥离外部传入的同名头**再写自己的值；下游服务信任这些头的前提是「到网关的路径受控」（网络隔离或网关到服务的 mTLS）。缺任何一个环节，身份头都是伪造入口。

### 8.2 限流与配额：按 appKey 维度

**结论**：网关层的限流有两个正交目的——**配额是产品能力**（套餐、计费、SLA），**限流是过载保护**（保护自己和下游）；两者都按 appKey 维度收口，但实现与语义不同。

| 维度 | 配额 Quota | 限流 Rate Limit |
| --- | --- | --- |
| 回答的问题 | 这个月你买了多少次调用 | 这一秒我能承受多少 |
| 时间尺度 | 天/月，计数型 | 秒/分钟，整形型 |
| 超限响应 | `429` + 明确的配额码，引导升级套餐 | `429` + `Retry-After` |
| 算法 | 计数器即可 | 令牌桶/滑动窗口（算法细节见 [限流专题](../distributed-systems/rate-limiting-and-circuit-breaking.md)） |

429 的完整契约（配合 §3.5 的错误码原则）：返回 `429` + `Retry-After` 头（秒数或 HTTP 日期），body 里给机器可读的 code 与当前配额状态（`X-RateLimit-Remaining`、`X-RateLimit-Reset` 一类头），让**合规调用方**能自动退避——限流响应的设计目标是「被限的人能配合」，不是单纯惩罚。响应细节见 [限流专题 · 429](../distributed-systems/rate-limiting-and-circuit-breaking.md)。

**边界与代价**：限流维度选择是经典陷阱——按 IP 限流在 NAT/企业出口后误伤正常用户，按 appKey 限流则把压力摊给单一 key 的所有调用。开放平台两者都要：appKey 做主维度，IP 做辅助维度兜住「一个 key 被多机器滥用」。

### 8.3 防刷组合的定位

**结论**：签名、限流都拦不住「合法接入方自动化滥用」（§1.3 的刷子），防刷需要网关之外的第三层：设备指纹、验证码、行为风控。本篇只给定位，不展开算法：**风控是「判定调用者是否像人/是否异常」的概率系统**，与认证（确定身份）、限流（确定数量）三足鼎立。OWASP API4（Unrestricted Resource Consumption）与 API6（Sensitive Business Flows）分别对应限流与风控的失守形态。

---

## 9. 数据出口控制：脱敏、防遍历与导出审计

### 9.1 最小化返回与脱敏

**结论**：API 的出口控制从「少给」开始——**字段按需返回，敏感字段在离开服务前完成脱敏**；指望前端打码等于数据已经出站，只是看不见而已。

| 实践 | 做法 | 反例 |
| --- | --- | --- |
| 响应模型与领域模型分离 | 出参 DTO 白名单式挑字段，不直接序列化实体 | 把 JPA 实体直接 `toString` 进 JSON，password 字段顺手就出去了（OWASP API3 的典型形态） |
| 脱敏在服务/BFF 层完成 | 手机号 `138****8000`、身份证打码，规则集中在序列化层 | 前端拿到完整手机号再 `slice` 打码——日志、抓包、F12 里全是明文 |
| 默认最小化 | 列表接口不返回大字段/关联对象，详情接口按需展开 | 列表接口带出全量详情，一个爬虫接口顶十个 |

### 9.2 批量接口防遍历

**结论**：遍历的根因是「ID 可枚举 + 无对象级授权」，修法是把两条都断掉；ID 不可枚举只是纵深手段，**永远不能当授权的替代品**。

| 防线 | 做法 |
| --- | --- |
| 对象级授权（治本） | 每个带 ID 的请求校验「该对象属于该调用方/租户」，逐条做，列表接口用带归属条件的查询兜底（BOLA 治理细节归 [访问控制与 RBAC](access-control-and-rbac.md)） |
| 分页上限 | 默认 page size 小（如 20）、上限硬顶（如 100），超过上限拒绝而不是截断；深分页单独限流 |
| 强制过滤条件 | 列表接口要求至少一个收窄过滤（时间窗/归属方），无过滤的全量查询默认拒绝 |
| ID 不可枚举（纵深） | 外部 ID 用随机 UUID/ULID，内部自增 ID 不外露；**随机 ID 只是提高遍历成本**——一旦一个 ID 泄露，批量接口的授权校验才是最后一道闸 |
| 批量接口单列 | 按 ID 批量查询（`/orders?ids=...`）单独限流、单独授权校验、返回条数硬顶——它是遍历的最快通道 |

### 9.3 导出类接口审计

**结论**：导出把「分页慢慢爬」变成「一个接口全量拿」，是数据泄露的最高效通道；导出接口必须**审计 + 授权 + 限流**三件套齐备，缺一不开。

- **审计**：谁（调用方身份）、何时、什么范围（过滤条件）、多少行、走哪个接口——审计日志只追加不可改；
- **授权**：导出范围与角色/套餐绑定，大范围导出走异步任务 + 审批流，不走同步响应；
- **限流**：导出频率独立限额（远低于普通接口），文件加水印/标线（泄露溯源）。

**追问：ID 改成 UUID 是不是就不怕遍历了？** 不是。UUID 只是把遍历从「顺序枚举」变成「盲猜」，成本提升但不是密码学屏障：ID 会出现在分享链接、日志、他人转发里；一旦拿到一批样本，配合批量接口照样扫。正确表述是「不可枚举 ID 是纵深防御的一层，对象级授权才是边界」。

---

## 10. GraphQL/BFF 特有面：内省、批量 DoS 与字段级权限

**结论**：GraphQL 把「多个 REST 接口的权限面」折叠成了「一个端点 + 任意组合的查询」，三个特有风险都是这个折叠的副作用；BFF 层则引入「聚合旁路」问题。

| 风险 | 机制 | 防线 |
| --- | --- | --- |
| 内省开放 | `__schema`/`__type` 查询把整个 schema（含未公开字段）暴露给任何调用者，攻击者拿到完整「攻击面地图」 | 生产环境关闭内省（如 graphql-java 的 `introspectionEnabled(false)`、Apollo Server 的 `introspection: false`）；对合作伙伴用 persisted query / 操作白名单替代自由查询 |
| 批量查询 DoS | 深层嵌套与字段组合让一次查询的计算成本失控；JSON 批量请求（一个 HTTP 请求塞上百个操作）绕开「按请求数」的限流 | 深度限制（depth limit）+ 复杂度评分（complexity score）+ 分页上限；批量数组按「N 个操作」计费限流、设硬顶；persisted query 从根上收窄可执行查询集合 |
| 字段级权限 | REST 里「接口级鉴权」天然分层；GraphQL 的 resolver 按字段执行，漏一个 resolver 就是 OWASP API3（BOPLA）的字段级翻版 | 每个 resolver 显式鉴权（或 `@auth` 指令统一织入）；注意 resolver 级鉴权的 N+1 问题，用批量授权（dataloader 式）摊平成本 |
| BFF 聚合旁路 | BFF 聚合多个下游服务，若下游信任「来自 BFF 的内部身份头」，任何一个下游的漏洞都能被 BFF 放大成跨服务数据出口 | 下游服务独立鉴权，不无条件信任内部头（§8.1 的信任边界原则同样适用） |

**边界与代价**：关闭内省的代价是开发体验（工具链依赖内省），所以按环境区分——开发/预发开、生产关。persisted query 是更强的收口（只有注册过的查询能执行），代价是每次查询变更都要走登记流程，适合合作伙伴场景而非自由前端。

---

## 11. 高频追问集

**Q1：API Key 和签名是什么关系？为什么说 API Key 不是强认证？**
期望答案：key 是身份标识，secret + 签名才是认证。裸 API Key 是共享明文口令——泄露即冒用、无时效、无每请求证明；正确用法是 key 做配额/计费标识，secret 离线保管、每请求 HMAC 签名做认证（§2.2）。

**Q2：有 HTTPS 为什么还要签名？**
期望答案：TLS 保护传输通道——防窃听篡改、验证服务端身份；签名保护请求本身——跨连接重放（TLS 防重放只在连接内，0-RTT 协议层允许重放）、TLS 终止后内网链路的端到端完整性、每请求可审计的抵赖证据。签名防不了密钥泄露后的伪造，那靠轮换与非对称模型（§4）。

**Q3：timestamp 和 nonce 各自防什么？为什么必须组合？**
期望答案：timestamp 把「必须保存去重记录」的时间范围限定在容差窗口（如 ±300s）；nonce 保证窗口内请求唯一。只有 timestamp：窗口内可无限重放；只有 nonce：去重存储无界。组合 = 有界存储 + 无重放（§3.4）。

**Q4：nonce 去重的 Redis 实现有哪些坑？**
期望答案：用一条 `SET key 1 NX EX ttl`（原子），不要 SET + EXPIRE 两步（宕机留永生 key）；TTL ≥ 2 倍容差窗口；key 按 appKey 前缀隔离；nonce 去重放在验签之后（只有合法请求能写入去重存储，防垃圾灌库）；Redis 不可用时 fail-open 还是 fail-closed 必须显式决策（§3.4）。

**Q5：验签偶发失败怎么排查？**
期望答案：九成是规范化串不一致——按 3.2 的坑清单逐项对：参数排序字节序、URL 编码（`+` vs `%20`、十六进制大小写）、空值/数组拼法、body 是否用了原始字节哈希、是否签了会被代理改写的头、时间单位与字符集。提供方应在文档给出规范化串的完整示例与调试端点（回显期望签名），SDK 收口实现。

**Q6：HMAC 和 RSA/ECDSA 签名怎么选？**
期望答案：看抵赖性需求。HMAC 双方持同一 secret，验签方也能伪造，无法向第三方举证「请求来自接入方」；RSA/ECDSA 私钥只在调用方，服务端只存公钥（库泄露不波及接入方），每请求签名是审计证据，代价是性能与公钥分发基础设施（§5.1）。

**Q7：密钥轮换怎么做到不停服？**
期望答案：先重叠后吊销——签发新密钥（kid 标识）后新旧并行验签，给调用方迁移窗口（业界参照：Stripe 旧签名 secret 并行最长 7 天），监控旧密钥用量归零再吊销。任何「先吊销再发新」的顺序都会停摆（§5.3）。

**Q8：Webhook 验签为什么要用 raw body？怎么在 Spring 里拿到？**
期望答案：签名基于平台发送的原始字节，反序列化再重新序列化会改变 key 顺序与空白字符，签名必挂；且验签必须发生在解析之前（不许处理未认证的事件）。Spring 里 `@RequestBody` 绑定前 body 已被消费、`ContentCachingRequestWrapper` 是边读边存帮不上忙——直接在控制器读 `InputStream` 字节（§6.2）。

**Q9：服务间认证为什么用 mTLS/短期 token，而不是共享静态密钥？**
期望答案：静态共享密钥跨服务复制，泄露面 = 全部持有者，且无法区分「哪个服务在调用」；mTLS 证书/短期 JWT 把身份绑定到工作负载，token 泄露影响被 TTL 封顶，身份可审计。静态密钥只该存在于「单调用方 ↔ 单提供方」且密管到位的场景（§7.2）。

**Q10：网关做了认证，业务服务还要鉴权吗？**
期望答案：要，且分工明确——网关做认证与粗粒度鉴权（scope/路径），业务服务做对象级鉴权（这单订单是不是你的）：对象级判断需要业务上下文，网关没有；同时网关透传的内部身份头必须剥离外部同名头、下游信任要有网络前提（§8.1）。

**Q11：限流和风控的区别？签名算不算防刷？**
期望答案：限流回答「量」、风控回答「像不像正常用户」、签名回答「是谁且报文完整」。刷子拿合法密钥发合法请求，签名与限流只能减慢不能识别，识别靠设备指纹/行为特征（§8.3）。

---

## 12. 参考资料

- OWASP API Security Top 10（2023，截至本文写作仍是最新正式版）：<https://api-security.owasp.org/editions/2023/en/0x11-t10>
- Stripe Webhooks（签名格式、300s 默认容差、多 v1 并行轮换、IP 白名单）：<https://docs.stripe.com/webhooks>
- GitHub 验证 Webhook 投递（`X-Hub-Signature-256`、常数时间比较）：<https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries>
- RFC 8705 · OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens：<https://datatracker.ietf.org/doc/html/rfc8705>
- RFC 6749 · OAuth 2.0（client_credentials 见 §4.4）：<https://datatracker.ietf.org/doc/html/rfc6749>
- RFC 8693 · OAuth 2.0 Token Exchange：<https://datatracker.ietf.org/doc/html/rfc8693>
- AWS Signature Version 4（规范化请求与 5 分钟时间戳窗口）：<https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-signing.html>
- SPIFFE 官方文档（SVID、Workload API、SPIRE）：<https://spiffe.io/docs/latest/spiffe-about/overview/>
- JDK `javax.crypto.Mac` / `MessageDigest.isEqual`：<https://docs.oracle.com/en/java/javase/17/docs/api/java.base/javax/crypto/Mac.html>
- 本文已对照官方文档核实的口径：Stripe/GitHub Webhook 签名协议、RFC 8705 证书绑定机制、AWS SigV4 时间戳窗口、SPIFFE 概念、OWASP API Top 10 2023 条目清单。GitHub 回调网段查询（`GET /meta` 的 `hooks` 字段）未在本篇写作中单独核验，以官方文档为准。
- 兄弟专题：[认证基础与会话](auth-basics-and-session.md)、[JWT 深度解析](jwt-deep-dive.md)、[OAuth2 与 OIDC](oauth2-and-oidc.md)、[SSO 与身份联邦](sso-and-identity-federation.md)、[访问控制与 RBAC](access-control-and-rbac.md)、[密码与凭据存储](password-and-credential-storage.md)、[OWASP 与服务端安全](owasp-and-server-side-security.md)、[密码学实践与陷阱](crypto-practice-and-pitfalls.md)、[Spring Security 实践](spring-security-practice.md)
- 跨主题：[HTTPS 与 TLS](../network/https-and-tls.md)（mTLS 6.4、0-RTT 5.4、TLS 终止 6.5）、[同源策略与网络攻击](../network/cors-and-web-network-security.md)（SSRF 7.1、WAF 与 API 网关 8.5）、[限流、熔断与降级](../distributed-systems/rate-limiting-and-circuit-breaking.md)（限流算法 2、429 响应 9.1）、[HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)（Bearer/401 7.1、401 vs 403 3.4）、[幂等与去重](../distributed-systems/idempotency-and-dedup.md)

---

## 附：一页速记

**威胁与分工**
1. API 四类滥用：爬虫遍历（鉴权）、刷子（风控）、重放（timestamp+nonce）、密钥泄露（管理+轮换+非对称）。
2. 四件事不可互替：认证（你是谁）、鉴权（你能做什么）、风控（你像不像人）、限流（你调了多少）。

**认证选型**
3. API Key 只是身份标识不是强认证：无每请求证明、无时效、传播面失控。
4. 浏览器端存不了 secret——HMAC 签名只适用于服务端调用方；前端走用户身份。
5. 五方案：裸 Key（弱）→ Key+HMAC（强）→ client_credentials（短期 token）→ mTLS（证书即身份）→ 服务账号短期 JWT。

**签名协议**
6. sign = HMAC-SHA256(secret, 规范化串)；规范化串 = 方法/路径/排序后 query/body 哈希/timestamp/nonce 按行拼接。
7. 经典坑：参数字节序排序、URL 编码唯一化、空值数组写死规则、body 用原始字节哈希、默认不签传输头、秒级 epoch + UTF-8。
8. 防重放 = timestamp 划窗口（±300s）+ nonce 保唯一（SET NX EX，TTL = 2×窗口，appKey 前缀隔离）。
9. 校验顺序「无存储 → 有 CPU → 有存储」：appKey → timestamp → 验签 → nonce；nonce 在验签后写入（顺序即安全）。
10. 错误码三分：EXPIRED（时钟）/ MISMATCH（规范化串）/ REPLAY（重放）；认证 401、鉴权 403、限流 429+Retry-After。

**HTTPS 与签名、算法选型**
11. TLS 防通道，签名防请求：跨连接重放、终止后端到端完整性、业务级抵赖；签名防不了密钥泄露。
12. HMAC 快但验签方也能签（无抵赖）；RSA/ECDSA 私钥只在调用方（可审计、库泄露不波及），慢一个量级。
13. 轮换铁律：先重叠后吊销；kid 标识 + 双密钥并行期（Stripe 参照 ≤7 天）+ 旧钥用量归零再吊销。
14. 验签比较必须常数时间：`MessageDigest.isEqual`，禁止 `==`/`equals`。

**Webhook 与服务间**
15. Webhook：URL 不是凭据；端点 secret + 签名（Stripe `t=...v1=...` / GitHub `sha256=`）；raw body、先验签后解析（`ContentCachingRequestWrapper` 帮不上忙）；at-least-once → 按事件 ID 幂等；IP 白名单是辅助不是替代。
16. 内网不可信：横向移动、SSRF 跳板、ARP 嗅探、IP 伪造——零信任 = 信任来源从网络位置换成工作负载身份。
17. 服务间梯队：网络隔离 → mTLS → 短期 JWT（Token Exchange 传递用户身份）→ mesh（SPIFFE/SPIRE 发 SVID）。

**网关与出口**
18. 网关管认证+粗鉴权+限流配额，业务管对象级鉴权与脱敏；透传身份头先剥离外部同名头。
19. 配额（产品，天/月）与限流（保护，秒/分）都按 appKey 收口，IP 做辅助维度。
20. 出口控制：DTO 白名单、脱敏在服务层、分页硬顶、UUID 只是纵深（授权才是边界）、导出必审计。

**GraphQL/BFF**
21. 生产关内省、深度/复杂度限制、批量请求按 N 个操作计费；resolver 逐字段鉴权；BFF 下游不无条件信任内部头。

**一句话**
> 签名协议的全部意义，是把「这次调用是谁发的、报文是否被动过、是否是新的一次」从网络层不可证的假设，变成请求自带的密码学证据——机制简单，难点全在规范化的工程纪律与密钥的运维生命周期上。
