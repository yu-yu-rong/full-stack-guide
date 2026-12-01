# 密码存储与凭据管理：慢哈希、MFA 与无密码认证

> 一句话概括：密码存储的目标不是「藏住哈希值」——拖库后哈希必然落到攻击者手里——而是让「从哈希恢复明文」贵到不可行：盐杀死彩虹表，慢哈希抬高每一次猜测的成本，pepper 补上库内防御的最后一层；再往外，MFA 兜住「密码泄露不等于账号失守」，passkey 干脆取消共享秘密。本文按「结论 → 机制 → 边界/代价 → 实践/追问」拆解这四道防线。

预计阅读时间：大约 70 分钟

所属主题：[认证授权与安全常见面试题总结](summary.md)

本文基线：OWASP Password Storage Cheat Sheet（2026 年 11 月查阅）、Argon2 以 RFC 9106（2021）为准、HOTP 以 RFC 4226（2005）为准、TOTP 以 RFC 6238（2011）为准、WebAuthn 以 Level 3（2026-08-25 发布为 W3C Recommendation）为准、口令策略参考 NIST SP 800-63B-4（2025-08 发布）。代码示例以 Java / Spring Security 6.x（crypto 部分兼容 5.8+）为基线。哈希、MAC、KDF 等密码学原语本身的细节归 [crypto-practice-and-pitfalls.md](crypto-practice-and-pitfalls.md)，本文只讲「密码场景怎么用」。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、3.1、3.4、5.1~5.2、8.1~8.2 | 为什么不能明文/MD5，盐是什么，BCrypt 怎么用 |
| 中级（1~3 年） | 全部，重点 3.3、3.5、5、6、7、8.3~8.5 | Argon2 参数、老库透明升级、防枚举、重置流程、TOTP 细节 |
| 高级（3 年+） | 1.3、3.2~3.3、4、9 全部、10 | GPU 速率账、pepper 取舍、passkey 架构与抗钓鱼边界 |
| 选型/架构 | 3.4~3.5、7.3、8.4、9.3~9.4、10、速记 | 算法选型与迁移、撞库拦截、MFA 定位、凭据治理 |

目录：

1. 威胁模型先行：拖库之后发生什么
2. 盐：防彩虹表的机制与常见误解
3. 慢哈希三杰：bcrypt、scrypt 与 Argon2
4. pepper：第二道防线与它的争议
5. 登录流程工程细节：恒定时间、防枚举与限速
6. 密码重置流程安全
7. 凭证填充防御与 breached password 拦截
8. MFA：三要素、TOTP 原理与短信的定位
9. 无密码认证：WebAuthn、passkey 与 FIDO2
10. 凭据管理：API secret、签名密钥与前端边界
11. 高频追问集
12. 参考资料
附：一页速记

---

## 1. 威胁模型先行：拖库之后发生什么

### 1.1 攻击者拿到什么、要破解什么

讨论「密码该怎么存」之前，先把攻击场景摆清楚——不约束威胁模型的方案讨论都是空谈。

**拖库（database dump）之后，攻击者拿到的是**：用户表全量行——用户名/邮箱、密码哈希、盐、注册时间等元数据；可能还有 session 表、旧密码历史、安全问题的答案（如果你们还在存这个）。拿不到的是：只放在 KMS/环境变量里的 pepper（见第 4 章）、应用内存、日志之外的秘密。

**攻击者接下来要做的不是「解密」，而是「猜测验证」**：密码哈希不可逆，攻击者从不需要还原哈希函数本身，只需要逐个提交候选明文、跑一遍哈希、与库里的值比对。候选从哪来？泄露的密码字典（rockyou 一类）、常见模式（`password123`、`Qwer@1234`）、以及从别的站点拖来的明文。**密码不是随机大数**——它的熵来自人类的选择习惯，这是整个密码存储设计的出发点。

由此推出存储设计的全部目标：

| 目标 | 手段 | 对应章节 |
| --- | --- | --- |
| 让猜测无法跨用户摊销 | 每用户独立随机盐 | 第 2 章 |
| 让单次验证足够贵 | 慢哈希（bcrypt/scrypt/Argon2） | 第 3 章 |
| 让「库里全丢」仍有一层防御 | pepper（库外秘密） | 第 4 章 |
| 让「试密码」这件事变得昂贵且可观测 | 限速、锁定、防枚举 | 第 5 章 |
| 让「密码泄露」不等于「账号失守」 | MFA / 无密码认证 | 第 8、9 章 |

一句话：**密码存储是「提高攻击者成本」的工程，不是「隐藏数据」的工程。**

### 1.2 为什么明文、可逆加密、快速哈希都不行

| 方案 | 拖库后攻击者 | 为什么不行 |
| --- | --- | --- |
| 明文 / Base64 / 简单异或 | 直接得到全部明文 | Base64 是编码不是加密；任何「看起来变样了」的方案只防君子 |
| 可逆加密（AES 等） | 尝试找密钥；找齐即全军覆没 | 密钥必须放在应用可访问的位置（配置/KMS），拖库常伴随配置泄露或内存抓取；验证时还要解密，多一个单点、少一分收益 |
| 快速哈希 + 盐（如 `SHA-256(salt+pw)`） | 对每个用户全速跑字典 | 盐只消灭了「预计算摊销」，没降低单次验证速度；攻击者对每个用户单独跑字典即可（见 1.3 速率账） |
| 慢哈希 + 每用户盐（正确方案） | 每个候选都要付出秒级代价 | 这是唯一让「离线破解」在经济上不划算的形态 |

**关于可逆加密多说一句**：有人主张「加密比哈希好，因为管理员能帮用户找回密码」。这恰恰是反模式——系统能恢复明文，就意味着攻击者在同样的位置也能恢复明文；而「找回密码」这件事本来就应该走第 6 章的重置流程。AES 用来加密的细节（密钥分层、信封加密）见 [crypto-practice-and-pitfalls.md](crypto-practice-and-pitfalls.md)，它属于「数据加密」场景，不属于「密码验证」场景。

### 1.3 GPU 速率账：数量级差距就是方案差距

快速哈希与慢哈希的差距，不是「百分之多少」，而是**九个数量级**。下表是单张消费级旗舰卡（RTX 4090）跑 hashcat v6.2.6（`--optimized-kernel-enable`）的公开基准（hashcat 官方论坛 2023 年帖子与社区维护的 gist，2026 年仍被广泛引用）：

| 算法与配置 | 每秒可试次数（单卡 RTX 4090） | 数据来源 |
| --- | --- | --- |
| MD5 | 约 164 GH/s（1.6×10¹¹） | hashcat 论坛公开基准，实测 |
| SHA-256 | 约 21 GH/s（2.1×10¹⁰） | 同上，实测 |
| bcrypt cost 12 | 约 1.4 kH/s（1.4×10³） | **换算值**：基准实测 cost 5 为 184 kH/s，cost 每加 1 时间翻倍，12−5=7 → ÷2⁷≈128 |
| scrypt N=2¹⁷, r=8, p=1（OWASP 最小配置） | 约 890 H/s | **换算值**：基准实测 N=2¹⁴ 为 7.1 kH/s，内存×8 → ÷8 |
| Argon2id 19 MiB, t=2, p=1（OWASP 最小配置） | 约 10²~10³ H/s | **估算值**：hashcat 对该精确配置无公开基准行，按同等内存硬度的 scrypt 外推 |

换算与估算的具体依据：bcrypt 的 cost 因子是指数（2^cost 次 ExpandKey），速率按 2 的幂精确缩放；scrypt 的瓶颈在内存容量，速率近似与 N 成反比；Argon2id 与 scrypt 同为内存硬算法，外推量级可信，但精确数字请用目标硬件自测。

把数量级翻译成时间：暴力遍历 8 位纯小写字母（26⁸ ≈ 2.1×10¹¹ 个候选，这已经是很强的密码下界）：

| 配置 | 单卡遍历耗时 |
| --- | --- |
| MD5 | 约 1.3 秒 |
| SHA-256 | 约 10 秒 |
| bcrypt cost 12 | 约 4.6 年 |
| scrypt（OWASP 最小配置） | 约 7.4 年 |
| Argon2id（OWASP 最小配置，估算） | 十年量级 |

三个推论值得记住：

1. **MD5 与 SHA-256 的差距毫无意义**——从 1.3 秒到 10 秒，攻击者不在乎。算法选择要跳的是「快速哈希 → 内存硬慢哈希」这一级，不是在快速哈希里挑更慢的。
2. **多卡扩展性不同**：MD5/SHA 类算力线性堆卡；bcrypt/scrypt/Argon2 受内存容量与带宽限制，集群扩展效率差得多——这正是「内存硬度」的设计目的。
3. **速率账永远要按「目标年份的硬件」算**：今天安全的 cost 因子，五年后不够。慢哈希的参数必须可升级（见 3.1 与 3.5）。

**边界与代价**：慢哈希是双刃剑——攻击者的每次猜测变贵了，你的每次登录验证也变贵了。登录 QPS 高的服务要为「每秒几百次 Argon2 验证 × 几十 MiB 内存」预留资源，这正是第 5 章限速既是安全措施、也是自我保护的原因（把慢哈希当 DoS 放大器打你是真实攻击面）。

---

## 2. 盐：防彩虹表的机制与常见误解

### 2.1 结论：盐消灭的是「摊销」，不是「速度」

**结论**：盐（salt）是一段混入哈希输入的随机数据，作用是让同一个密码在不同用户身上映射到不同哈希，从而杀死彩虹表这类预计算攻击。它不降低哈希速度——降低速度是第 3 章慢哈希的事。

**机制**：彩虹表是「时间-空间换算」的产物：预计算海量「明文 → 哈希」链，攻击时查表。它成立的前提是**哈希函数固定**——`MD5("123456")` 全宇宙只有一个值，一张 200 GB 的表可以打天下。加盐后哈希函数随盐变化：`MD5(salt + "123456")` 随 salt 有无穷多个值，预计算一张通用表的存储成本爆炸，攻击者被迫退回「针对每个用户现算」。

注意这里的推论：**加盐后的 MD5 依然很快**。盐只是让攻击者无法把一次预计算的成本摊到一亿个用户头上——每个用户仍然要全速跑字典。所以「我们加了盐，所以用 MD5 也还行」是错误结论；盐与慢哈希是互补的两层，不是替代关系。

### 2.2 盐的三个性质与一个经典误解

| 性质 | 要求 | 违反后果 |
| --- | --- | --- |
| **独立** | 每用户独立生成，绝不复用 | 全库共用一个盐 = 全局盐：攻击者针对这一个盐预计算一张表，打穿全部用户——等效于没加 |
| **随机** | CSPRNG 生成，长度 ≥ 128 bit（16 字节，RFC 9106 对 Argon2 盐的规格） | 可预测盐（用户名、自增 ID、时间戳）可被针对性预计算 |
| **不保密** | 明文存进哈希串/库中即可 | 保密不是盐的义务——它防的是预计算，不是拖库本身 |

**「把盐单独存一张表里」是流传最广的误解**。它的错误前提是「盐需要保密所以分开存」。实际上：

- 盐不需要保密——攻击者拖库后本来就能拿到盐，设计从来不指望藏住它；
- 分开存不增加任何安全性，只增加一致性风险（盐和哈希对不上号，用户永久无法登录）；
- 现代慢哈希根本不需要你管盐：bcrypt、Argon2、PBKDF2 的实现自动生成盐并**编进输出串**里，验证时从中解析。你手头压根不存在一个独立的「盐字段」。

用用户名/邮箱当盐为什么也不行：可预测（针对性预计算）、会变更（改名后哈希失效）、跨站点同构（同一邮箱在别处可复用预计算结果）。正确做法只有一种：让算法/库生成随机盐，其余交出去。

**追问：既然盐在库里面，拖库全泄露，加盐还有什么用？** 它防的是「预计算摊销」，让攻击者的成本从「一张表打一亿人」变成「一个人一份现算」。成本摊不下来，慢哈希的单次高成本才有意义——两层是乘法关系。

---

## 3. 慢哈希三杰：bcrypt、scrypt 与 Argon2

### 3.1 bcrypt：格式逐段解析与 72 字节边界

**结论**：bcrypt（1999，Provos & Mazières，基于 Blowfish 改造的 EksBlowfish）是服役最久的慢哈希，工程成熟度最高；它的 cost 因子自适应、格式自带盐与参数，但有两个必须知道的边界——72 字节输入截断，以及「官方定位已降为遗留方案」（OWASP 2026 口径：仅在 Argon2 与 scrypt 不可用时用于密码存储）。

**机制**：bcrypt 把 Blowfish 的密钥扩展改造成 EksBlowfishSetup——初始状态取 π 的十六进制位，先用「密码+盐」扩展子键，再循环 2^cost 次 `ExpandKey`。循环次数由 cost 因子控制，**每 +1 翻倍**，这就是「自适应」的机制基础：硬件变快了，把 cost 从 12 调到 13 即可，老哈希的 cost 存在串里，登录时识别并升级（见 3.5）。

输出串逐段解析（官方格式 `$2b$[cost]$[22 字符盐][31 字符哈希]`）：

```text
$2b$12$R9h/cIPz0gi.URNNX3kh2OPST9/PgBkqquzi.Ss7KIUgO2t0jWMUW
 │  │  │                     │
 │  │  │                     └─ 31 字符：24 字节输出的前 23 字节（184 bit），自定义 Base64
 │  │  └─ 22 字符：128 bit 随机盐的自定义 Base64（盐就在串里，无需单独字段）
 │  └─ cost=12：2^12 = 4096 轮 ExpandKey
 └─ 版本前缀：$2a$（修订版）/ $2b$（当前主流）/ $2y$（PHP crypt_blowfish 修复标记）
```

三个版本前缀的来历，面试常考：

| 前缀 | 时间 | 事件 |
| --- | --- | --- |
| `$2$` | 1999 | 原始规范（OpenBSD modular crypt format） |
| `$2a$` | 后续修订 | 规范补充了 UTF-8 编码与空终止符的处理约定 |
| `$2x$`/`$2y$` | 2011 | PHP 的 crypt_blowfish 对「第 8 位为 1 的字符」处理有 bug，用 `$2x$` 标记坏哈希、`$2y$` 标记修复后输出；只有该实现采用 |
| `$2b$` | 2014 | OpenBSD 修复长度计数 bug：用无符号 8 位存密码长度，超过 255 字节的密码会按「长度 mod 256」截断（260 字节被截成 4 字节）；修复后输出标记为 `$2b$` |

自定义 Base64 字母表是 `./A-Za-z0-9`（crypt 传统顺序），**与 RFC 4648 Base64 不兼容**——跨系统搬哈希时别用标准库解。

**边界与代价：72 字节截断**。EksBlowfish 的 ExpandKey 第一步是把密码字节循环异或进 18 个 4 字节子键（共 72 字节）——**超过 72 字节的输入完全不参与计算**，多数实现静默截断。这带来两类真实事故：

- 长密码的「虚假强度」：100 字节密码的后 28 字节形同虚设。工程上应按 OWASP 建议，bcrypt 场景限制密码最长 72 字节（比这更短的按实现限制），并在业务层显式处理，而不是依赖实现的截断行为差异。
- **2024 年 Okta 事故**：某个 SSO 流程把「用户名+密码」拼接后一起过 bcrypt，超出 72 字节的部分被截断——用户名足够长时，密码尾部被切掉，等于密码正确性被架空。教训：**任何与密码拼接参与 bcrypt 计算的字段都会挤占这 72 字节**，拼接结构是隐形漏洞。

**实践**（Spring Security）：

```java
// 默认 strength=10（2^10 轮）、输出 $2a$ 前缀；构造器可指定 strength(4~31) 与版本 2a/2b/2y
PasswordEncoder bcrypt = new BCryptPasswordEncoder();
String encoded = bcrypt.encode(rawPassword);   // 形如 $2a$12$R9h/...
boolean ok = bcrypt.matches(rawPassword, encoded);
```

**追问：能不能先 SHA-256 再 bcrypt 来「突破 72 字节」？** 直接 `bcrypt(H(pw))` 被 OWASP 标注为危险做法：哈希输出可能含 null 字节（bcrypt 把输入当 C 字符串，遇到 null 等效截断），且「预哈希后的值」本身可能先被拖库二次利用（password shucking）。OWASP 给出的安全形态是 `bcrypt(base64(hmac-sha384(password, pepper)))`——用 HMAC 而非裸哈希、用可打印编码、pepper 存库外。没有 pepper 需求就别做预哈希，老老实实限长。

### 3.2 scrypt：用内存硬度和 GPU 对抗

**结论**：scrypt（RFC 7914）把瓶颈从「CPU 时间」换成「内存+带宽」，是第一个实用的内存硬慢哈希；今天的位置是「Argon2 不可用时的首选替代」（OWASP 2026 口径）。

**机制**：参数 (N, r, p)——N 是内存成本（2^N 相关），r 是块大小，p 是并行度。算法要先填充一块大内存（N×r×128 字节量级）再反复读写它。GPU/ASIC 的算力再强，也要受内存容量与带宽约束：并行跑一万个小线程对 MD5 有效，对「每人独占 128 MiB 内存」的 scrypt 无效——4 GB 显存的卡同时只能跑 32 个实例。

**OWASP 最小配置**（2026 年 11 月查阅）：N=2¹⁷（128 MiB）、r=8、p=1 是基准档；内存紧张可按「N 减半、p 加倍」互换（2¹⁶/8/2、2¹⁵/8/3 等，OWASP 给出五档等效组合）。

**边界与代价**：内存硬度在服务端同样生效——每次登录验证占用 128 MiB 内存 × 并发登录数。登录高峰 1000 QPS 意味着瞬时 128 GB 内存需求，**内存型 DoS 面**比 bcrypt 大得多。这也是它让位给 Argon2 的原因之一：Argon2 在同等防御下内存参数更可控（可低到几十 MiB）。

### 3.3 Argon2id：三参数与当前推荐配置

**结论**：Argon2 是 2015 年密码哈希竞赛（PHC）冠军，RFC 9106（2021）标准化；三个变体中 **Argon2id 是 MUST 实现、首选变体**。它同时具备内存硬度与可调的并行度，参数表达力最强，是当前新系统的默认选择。

**机制**：三个成本参数：

| 参数 | 含义 | 调大效果 |
| --- | --- | --- |
| m（memory） | 内存占用，KiB 计 | 每个实例吃内存，GPU 并行受限（内存硬度的来源） |
| t（time/iterations） | 遍历内存的趟数 | CPU 时间翻倍；t 与 m 可互换以适配机器 |
| p（parallelism） | 并行 lane 数 | 利用多核；注意「增大 p 并不保证让破解变慢」（OWASP 原话），它主要影响服务端吞吐 |

**变体选择**：Argon2d 数据依赖访存（抗 GPU 最好但有侧信道面，适合无侧信道威胁的场景如挖矿）；Argon2i 数据无关访存（抗侧信道但需要更多趟数换抗折衷攻击）；**Argon2id 是混合体**——第一趟的前半段按 Argon2i 行事，其余按 Argon2d，RFC 9106 明确「实现 MUST 支持 Argon2id」，并说明它兼顾侧信道防护与抗时间-内存折衷。不知道选什么就选 Argon2id。

**推荐参数**（两处权威口径，注意它们的适用差异）：

| 来源 | 配置 | 适用 |
| --- | --- | --- |
| RFC 9106 第一推荐 | m=2 GiB，t=1，p=4 | 理论默认档；2 GiB/次的验证成本对多数在线服务不现实 |
| RFC 9106 第二推荐（内存受限环境） | m=64 MiB，t=3，p=4 | 服务端现实档 |
| **OWASP 最小配置**（2026-11 查阅） | **m=19 MiB（19456 KiB），t=2，p=1** | OWASP 给出的「等防御最低档」摘要值；另有 46 MiB/t=1、12 MiB/t=3、9 MiB/t=4、7 MiB/t=5 四档等效组合 |
| Spring Security 5.8+ 默认 | m=16 MiB（1<<14），t=2，p=1，盐 16 B，输出 32 B | 与 OWASP 最小档同量级；5.2 旧默认（4 MiB/t=3）已标记废弃 |

两套口径并不矛盾：RFC 9106 的 2 GiB 是「最大化攻击者成本」的理论推荐，OWASP 的是「在线服务落地可接受的最小值」。工程落地从 OWASP 档起步，按目标硬件压测后上调；密码学规范还规定盐 128 bit、输出（tag）256 bit。

**边界与代价**：Spring Security 的 `Argon2PasswordEncoder` 基于 Bouncy Castle 实现，javadoc 自己注明它**没有利用并行度优化**——攻击者的实现（hashcat 等）会吃满硬件，你的不会，攻防之间存在不必要的性能不对称。对延迟敏感的大流量登录，要么调低 t 换吞吐，要么用原生绑定的实现。

**追问：三个参数先调哪个？** 经验顺序：先把 m 顶到服务端可承受的内存上限（内存硬度是对抗 GPU 的主力），再用 t 把单次验证调到 100 ms~1 s 区间（OWASP 的通用指导是「算一次哈希应少于一秒」），p 保持 1~4 即可。调完在目标机器压测，而不是抄别人的参数表。

### 3.4 三杰对比与选型结论

| 维度 | bcrypt | scrypt | Argon2id |
| --- | --- | --- | --- |
| 出生 | 1999 | 2009（RFC 7914） | 2015 PHC 冠军（RFC 9106，2021） |
| 硬度来源 | CPU 时间（2^cost 轮） | 内存 + 带宽 | 内存 + 时间 + 并行，三参数 |
| 内存占用 | 极小（约 4 KiB 状态） | 8~128 MiB/次 | 1 MiB ~ 2 GiB，最可控 |
| 参数 | cost（4~31） | N, r, p | m, t, p + 变体 |
| 输出格式 | `$2b$` 自带盐与 cost | 需自行封装参数 | PHC 串格式（`$argon2id$v=19$m=...`）自带参数 |
| 输入边界 | **72 字节截断** | 无特殊截断 | 无特殊截断 |
| OWASP 定位（2026） | 遗留系统专用，cost ≥ 10 | Argon2 不可用时首选 | **当前首选** |
| FIPS 合规场景 | ✗ | ✗ | ✗（只能 PBKDF2，HMAC-SHA-256 ≥ 60 万次迭代） |
| Java 生态 | jBCrypt / Spring Security 内建 | 较少直接使用 | Bouncy Castle / Spring Security 内建 |

**选型结论**：

1. **新系统：Argon2id**，从 OWASP 最小档（19 MiB/t=2/p=1）起步，压测上调；
2. **环境不支持 Argon2：scrypt**（N=2¹⁷ 起步）；
3. **已有 bcrypt 库：不必为了换而换**——抬 cost 比换算法更便宜，bcrypt cost 12+ 的防御仍然扎实；换 Argon2 的理由主要是内存硬度与参数演进空间；
4. **FIPS/NIST 合规环境：PBKDF2-HMAC-SHA-256**（≥ 600,000 次迭代，OWASP 2026 数字），别无选择时迭代次数要顶满；
5. 任何情况下不要自创组合（`SHA-256(salt+pw)`、`md5(md5(x))`、「加密后哈希」）——组合不减慢攻击者，只增加你出错的面积。

```java
// Spring Security：三个 encoder 的落地形态
PasswordEncoder bcrypt = new BCryptPasswordEncoder(12);                    // 老库继续用，cost 顶到 12+
PasswordEncoder argon2 = Argon2PasswordEncoder
        .defaultsForSpringSecurity_v5_8();   // 16 MiB / t=2 / p=1，盐 16B，输出 32B
// 生产推荐：DelegatingPasswordEncoder——输出带 {id} 前缀，编码/验证/升级全部按 id 分发
PasswordEncoder delegating = PasswordEncoderFactories.createDelegatingPasswordEncoder();
// 产出形如 {bcrypt}$2a$12$... 或 {argon2}$argon2id$v=19$m=16384,t=2,p=1$...
```

`DelegatingPasswordEncoder` 是迁移的机制基础，见下一节。

### 3.5 迁移策略：登录时透明升级

**结论**：换算法/抬参数不需要「全量重置密码」——标准做法是**下次成功登录时用明文重哈希**（OWASP 称之为最常见升级路径）。代价是：不登录的老用户永远停在旧哈希上，需要一个兜底策略。

```mermaid
flowchart TD
    A["用户提交密码"] --> B{"解析存量哈希串的算法 id"}
    B -->|"id 是目标算法且参数达标<br/>（如 argon2id + 19 MiB）"| C["常规验证"]
    B -->|"id 是旧算法/低参数<br/>（如 bcrypt cost 10）"| D["用旧算法验证"]
    D -->|"验证通过"| E["用新算法重新哈希明文<br/>更新库中哈希串"]
    E --> F["本次登录放行，用户无感知"]
    D -->|"验证失败"| G["拒绝，哈希保持不动"]
    C --> H["放行"]
```

Spring Security 已把这套机制做成 API：`PasswordEncoder#upgradeEncoding(encoded)` 判断「是否需要升级」，`DelegatingPasswordEncoder` 按 `{id}` 前缀自动分发到对应 encoder：

```java
// DaoAuthenticationProvider 内建行为：验证成功后若 upgradeEncoding 为 true，自动重哈希回写
if (passwordEncoder.upgradeEncoding(encodedPassword)) {
    String newPassword = passwordEncoder.encode(presentedPassword);
    userDetailsManager.updatePassword(userDetails, newPassword);
}
```

**边界与代价**，三条：

1. **老用户长年不登录就永远不升级**。OWASP 的两个兜底：按策略到期删除旧哈希、迫使重置（邮件验证身份后重设）。注意与「不强制周期性改密」的现代口径（NIST SP 800-63B-4 已明确不要求例行改密）平衡——把「旧哈希淘汰」做成**按风险事件触发**（拖库通报、算法降级通告）而非日历周期。
2. **升级动作只在拿到明文的瞬间合法**——验证成功之前不可能重哈希。因此「登录即升级」天然依赖登录成功率，对僵尸账号无效。
3. **哈希串必须自带算法标识**（bcrypt 前缀、PHC 串格式、`{id}` 前缀），否则升级无从判断。新库一律用 `DelegatingPasswordEncoder` 存带前缀的串，把「算法是什么」变成数据而不是代码假设。

---

## 4. pepper：第二道防线与它的争议

### 4.1 结论：pepper 是「库外秘密」，防的是「库单独失守」

**结论**：盐防「预计算摊销」，pepper 防的是另一种事——**数据库泄露但密钥管理体系未失守时**，让离线破解根本无法开始。它与盐互补，不互相替代。

| 维度 | 盐（salt） | pepper |
| --- | --- | --- |
| 作用范围 | **每用户独立** | **全库共享**一个 |
| 存放位置 | 哈希串里，随库存 | **绝不入库**——KMS/Vault/环境变量（细节见 [crypto-practice-and-pitfalls.md](crypto-practice-and-pitfalls.md) 密钥管理节） |
| 是否保密 | 不需要 | 必须（泄漏即失效） |
| 防什么 | 彩虹表/预计算摊销 | 「拖库即开破」：没有 pepper，库里哈希无法进入验证流程 |
| 失效方式 | 无需轮换 | 泄漏才失效；**主动轮换极难**（见 4.2） |

**机制**：两种用法（OWASP 分类）：

- **pre-hashing**：把 pepper 拼进密码再哈希，`argon2id(password || pepper)`。要求 pepper 是安全随机生成的随机值；
- **post-hashing（推荐形态）**：先正常慢哈希，再用 HMAC 包一层，`HMAC-SHA-256(argon2id_output, pepper)`，pepper 作为 HMAC 密钥。OWASP 给 bcrypt 的安全预哈希形态（`bcrypt(base64(hmac-sha384(pw, pepper)))`）本质也是这个思路——HMAC 把「拼接歧义」和「null 字节」两类坑一起消掉。

攻击者的视角：拿到数据库而没有 pepper，面对的不再是「逐个猜测验证」，而是「连验证函数都不完整」——除非同时攻破 KMS/配置/内存，否则只能搁置或攻击在线端点（走第 5 章的限速）。

### 4.2 争议点：轮换难与收益前提

pepper 的两个真实代价，决定它不是「无脑加」：

1. **轮换等于全员重置**。哈希里只有盐没有 pepper——换 pepper 后旧哈希全部无法验证，而你拿不到明文去重哈希。OWASP 原话级结论：改变 pepper 需要强制所有受影响用户重置密码。缓解手段：保留「旧 pepper 用于验证、新 pepper 用于编码」的双 pepper 表，登录成功时迁移到新 pepper——把轮换变成一次长尾的透明升级（与 3.5 同构）。
2. **收益有前提**：pepper 只在「数据库能单独泄露」的场景里有价值。如果你的 KMS 与数据库同机部署、环境变量和库一起被拖走，这层就是心理安慰。OWASP 的表述是：pepper 提供纵深防御，「单独使用它不提供额外的安全特性」——意思是它建立在慢哈希+盐之上，不能替代它们。

### 4.3 什么时候值得加

值得加的信号：目标是高价值账号体系；已有 KMS/Vault 基建（加 pepper 只是多一个 key）；能把「数据库凭据」与「应用凭据」的泄露域分开（比如 DBA 能拖库但拿不到应用密钥）。不值得加的信号：KMS 与库同生共死的单体小应用；团队没有密钥轮换流程（加了 pepper 等于埋一颗「下次轮换=全员重置」的雷）。结论：**pepper 是可选的第三层，顺序是「盐 → 慢哈希 → pepper」，跳层没有意义，倒着加更没有意义。**

---

## 5. 登录流程工程细节：恒定时间、防枚举与限速

### 5.1 恒定时间比较与「假哈希」

**结论**：登录路径上有两类时序侧信道——「比较结果提前返回」与「用户不存在提前返回」。两者都要消除，成本几乎为零，默认全做。

**机制**：

- **比较用恒定时间函数**。逐字节比较并提前 return 的写法，会按「第一个不匹配字节的位置」泄露信息。Java 用 `MessageDigest.isEqual(byte[], byte[])`（JDK 内建恒定时间实现），不要手写 `==` 循环。
- **用户不存在也要跑一遍假哈希**。慢哈希一次几百毫秒，而「用户不存在」分支若直接 return，攻击者用响应时间就能批量枚举注册手机号。标准做法：库内常备一个固定的 dummy 哈希（真 bcrypt/Argon2 串），用户不存在时对它跑一次 `matches()`——验证路径的耗时分布从此一致。

```java
// 统一耗时的登录验证骨架（示意）
private static final String DUMMY_HASH = "$argon2id$v=19$m=16384,t=2,p=1$..."; // 启动期生成并缓存

boolean verify(String username, String rawPassword) {
    String encoded = userRepository.findPasswordHashByUsername(username);
    boolean ok;
    if (encoded == null) {
        PasswordEncoder.matches(rawPassword, DUMMY_HASH);   // 假验证：把时间花满
        ok = false;
    } else {
        ok = passwordEncoder.matches(rawPassword, encoded);
    }
    // ConstantTimeEquals 由 MessageDigest.isEqual 承担（Spring Security 内部已如此实现）
    return ok;   // 上层只返回统一的「用户名或密码错误」
}
```

**边界与代价**：慢哈希的耗时波动（几百 ms 级）远大于字符串比较泄露的窗口（ns 级），所以「假哈希」比恒定时间比较更关键；但比较函数换对的成本是零，没理由不做。另外注意：假哈希的算法与 cost 要和真实库一致，否则时序还是能看出「大多数用户在跑 bcrypt、dummy 在跑 Argon2」这类差异。

### 5.2 错误提示不区分「用户不存在 / 密码错误」

**结论**：所有失败场景返回同一句话（「用户名或密码错误」）+ 同一状态码（401），响应耗时对齐。这条规则要贯穿**注册、登录、重置三个入口**，缺一个就全白做。

**机制与边界**：

| 入口 | 泄露点 | 正确做法 |
| --- | --- | --- |
| 登录 | 「用户不存在」vs「密码错误」两种报错 | 统一文案统一码 |
| 注册 | 「邮箱已被注册」直接暴露账号存在性 | 统一回复「验证邮件已发送（如该邮箱未注册则不发送）」类文案 |
| 密码重置 | 「该用户不存在」让撞库者白嫖名单 | 无论账号是否存在，响应一致（见第 6 章） |

代价是 UX：用户真的拼错用户名时，「用户名或密码错误」让他不知道错在哪。这是**接受的代价**——枚举防御的本质就是把「不确定性」作为防御资源花掉。真正对用户友好的补救在账号侧（注册时验证邮箱、登录页提供「忘记用户名」流程），而不是在报错文案里放行侧信道。撞库与枚举的网络面（速率、自动化识别）见 [api-security-design.md](api-security-design.md)，登录态的传输载体见 [auth-basics-and-session.md](auth-basics-and-session.md)。

### 5.3 登录限速与锁定

**结论**：慢哈希解决了「离线破解」，解决不了「在线试密码」——攻击者绕过你的哈希成本，让你的服务器替他验密码。限速与锁定是登录端点的必备层。

**机制**（细节归 [api-security-design.md](api-security-design.md)，这里只列密码场景的特异性）：

| 维度 | 做法 | 陷阱 |
| --- | --- | --- |
| 计数键 | 账号 + IP 双维度分别计数，任一超限触发 | 只按 IP：IPv6 攻击者有整个 /64；只按账号：攻击者分布式轰一个账号（锁人 DoS） |
| 响应策略 | 指数退避（第 n 次失败延迟 2^n 秒）优于硬锁定 | 永久锁定被武器化：攻击者故意锁死全网用户的账号，把客服打爆 |
| 分级 | 低速试探 → 退避；高频 → CAPTCHA；分布式高频 → 封禁 + 告警 | CAPTCHA 前必须先有慢哈希与退避，否则只是转移攻击面 |
| 观测 | 失败率、退避触发数、CAPTCHA 触发数进监控大盘 | 没有指标的限速是黑盒，调不出参数 |

**边界**：限速阈值要给慢哈希的成本留预算——「每账号每分钟 5 次 × Argon2 19 MiB」的服务端内存曲线要先压测。限速本身也可能被滥用（见上），所以锁定策略必须配「可信解锁通道」（邮箱验证解锁、已登录设备一键解锁），且**该通道自身的防枚举与限速按第 6 章重置流程的标准执行**——解锁流程是认证绕过者最爱打的面。

---

## 6. 密码重置流程安全

### 6.1 结论：重置流程是「用邮箱验证身份」的认证旁路，token 质量决定旁路强度

**结论**：重置链接本质是一次免密登录。token 必须满足四个性质，缺一个就是绕过点；流程必须做到「不暴露账号是否存在」；重置成功后必须吊销全部会话。

**token 四性质**：

| 性质 | 要求 | 违反后果 |
| --- | --- | --- |
| 不可枚举 | CSPRNG 生成，≥ 128 bit 熵；**绝不用**时间戳、自增 ID、用户名哈希、`MD5(userId+timestamp)` | 攻击者构造他人的重置链接 |
| 一次性 | 使用后立即作废；新请求作废旧 token；支持主动吊销 | token 泄露后可反复使用 |
| 短时效 | 15~60 分钟过期 | 长时效 token 成为长期后门 |
| 库内存哈希 | 存 `SHA-256(token)` 而非明文 token | 拖库者直接拿到一批可用重置链接（哈希即可，重置 token 不需要慢哈希——它本身高熵且短时效） |

### 6.2 流程与防枚举

```mermaid
sequenceDiagram
    participant U as 用户
    participant S as 服务端
    participant M as 邮件

    U->>S: POST /reset-request {email}
    S->>S: 查账号；生成 128-bit CSPRNG token
    S->>S: 存 SHA-256(token) + 过期时间（15~60 分钟）
    S->>M: 不存在该账号？→ 不发信
    S-->>U: 响应统一：「若该邮箱存在，已发送重置邮件」（文案/耗时与存在与否无关）
    M->>U: 链接 https://example.com/reset?token=...
    U->>S: GET /reset?token=...（校验哈希、时效、未使用）
    U->>S: POST /reset {token, new_password}
    S->>S: 校验通过 → 慢哈希存新密码，token 作废
    S->>S: 吊销该账号全部会话 / refresh token
    S->>M: 通知邮件：「你的密码刚刚被修改」
```

三个最容易翻车的点：

1. **请求端响应泄露账号存在性**：文案与响应时间都要对齐（账号不存在时也别提前 return——把生成 token 与哈希的动作空跑一遍，同 5.1 的假哈希思路）。这个入口的防枚举失败会让第 7 章的撞库者拿到精确的「有效邮箱名单」。
2. **请求端要限速**：这是「邮件轰炸」的天然放大器——攻击者拿你的重置接口给任意邮箱灌垃圾邮件。按目标邮箱 + 源 IP 双维度限速。
3. **token 走 URL 的固有暴露**：URL 会进 Referer、浏览器历史、邮件服务商日志。短时效与一次性是兜底；更稳的做法是把 token 放进 POST body（链接只带一次性中间票），但多数场景短时效已足够，不要为复杂化而复杂化。

### 6.3 重置后的收尾动作

**结论**：密码重置的语义是「凭据已更换」，所有基于旧凭据建立的信任必须一并清算——否则攻击者拖到的旧 session 就是现成的后门。

- **吊销全部会话**（session 表按用户清空 / 全部 refresh token 作废）——这是最高频的遗漏；
- **发送通知邮件**（不含任何链接更好，避免钓鱼仿冒空间），让真用户发现异常；
- 高安全场景可选：吊销已签发的 OAuth 授权、要求已登录设备重新认证；
- 用户密码历史表（若保留）同步更新，防止「新密码=旧密码」的循环；注意 NIST SP 800-63B-4 的口径：**不要求例行周期性改密**，改密应由风险事件驱动（泄露通报、可疑登录），例行强制改密只会把用户推向弱密码模式。

---

## 7. 凭证填充防御与 breached password 拦截

### 7.1 结论：撞库不破解哈希，它打的是「复用密码」这个人性漏洞

**结论**：凭证填充（credential stuffing）= 拿别处泄露的「邮箱+明文密码」对，批量打你的登录端点。它完全绕过第 3 章——不碰你的哈希，只消费你在 5.3 节限速之外的全部登录流量。防御的前提是承认一个现实：**用户大量复用密码**，且历史上已泄露的明文密码体量足以支撑这种攻击。

NIST SP 800-63B-4（2025）的态度侧面印证了这个现实：它**要求**验证方允许使用密码管理器与自动填充功能——官方层面承认「人类记不住唯一强密码，那就让工具记」。防御因此分两层：让复用密码的用户进不来（breached password 拦截），让登录端点的自动化尝试变得昂贵（限速/CAPTCHA，见 5.3；网络面细节见 [api-security-design.md](api-security-design.md) 与 [cors-and-web-network-security.md](../network/cors-and-web-network-security.md)）。

### 7.2 HIBP 的 k-anonymity 查询模型

**结论**：拦截「已泄露密码」需要一个「这密码是不是在泄露库里」的判定，而把用户明文密码发给第三方显然不可行。Have I Been Pwned（HIBP）的 Pwned Passwords API 用 k-anonymity 模型解决了这个两难：**只上传哈希前缀，比对在本地完成**。

**机制**（HIBP API v3 文档，2026-11 查阅）：

1. 客户端本地算密码的 SHA-1（UTF-8），**只取前 5 个十六进制字符**发出去；
2. `GET https://api.pwnedpasswords.com/range/{前5位}`，免认证、免费；
3. 服务端返回该前缀下**所有**哈希的后缀及出现次数（通常约 800 条，形如 `00D4F6E8FA6EECAD2A3AA415EEC418D38EC:2`）；
4. 客户端在返回列表里找自己的完整 SHA-1：命中即「此密码在泄露库中出现过 N 次」。

隐私保证的来源：请求里只有 16⁵ = 1,048,576 种可能前缀之一，每个前缀对应约 800 个候选哈希——服务端（以及任何中间人）无法从请求推断用户实际查询的是哪个密码。可选的 `Add-Padding: true` 头让响应固定填充到 800~1000 条，进一步抹掉「响应大小」这个旁路信号。

两个工程细节：逐字符增量查询（每敲一个字符查一次）会大幅收窄匿名集，HIBP 文档明确警告过，正确时机是表单 `blur` 后查完整密码；SHA-1 在这里只作一致的指纹用途，其碰撞弱点不影响 k-anonymity 模型的隐私性。

```java
// 查询与本地比对（示意）
boolean isBreached(String password) throws IOException {
    String sha1 = HexFormat.of().withUpperCase()
            .formatHex(MessageDigest.getInstance("SHA-1")
                    .digest(password.getBytes(StandardCharsets.UTF_8)));
    HttpResponse<String> resp = client.send(request("range/" + sha1.substring(0, 5)));
    return resp.body().lines()
            .anyMatch(line -> line.split(":")[0].equalsIgnoreCase(sha1.substring(5)));
}
```

### 7.3 breached password 拦截的落点

| 落点 | 动作 | 理由 |
| --- | --- | --- |
| 注册 / 修改密码 | 命中泄露库 → **拒绝**并提示「该密码出现在公开泄露数据中，请更换」 | 从源头阻止弱密码入库 |
| 登录 | 命中 → 不阻断登录，但触发 MFA 挑战 / 风控标记 / 提醒改密 | 登录时阻断会与「密码本来正确」的 UX 冲突，且给攻击者一个探测接口 |
| 不想外呼第三方 | 拉取全量哈希库自建比对（HIBP 提供下载） | 内网/合规环境；代价是存储与更新流程 |

**边界**：拦截率取决于泄露库的时效性，它是概率性防线不是确定性防线——所以它与密码长度下限（NIST SP 800-63B-4：单因子场景至少 15 字符）、组合规则取消（不强制「必须含大小写数字符号」——这类规则反而催生 `Qwer@123` 式可预测密码）一起构成完整的密码策略，而不是孤立的开关。

---

## 8. MFA：三要素、TOTP 原理与短信的定位

### 8.1 结论：MFA 的安全增益来自「要素类别」，不是「因子数量」

**结论**：认证三要素是「你知道什么（knowledge）/你拥有什么（possession）/你是什么（inherence）」。MFA 要求**至少两个不同类别**的因子——密码+安全问题（同属 knowledge）不是 MFA，密码+TOTP（knowledge+possession）才是。

| 类别 | 例子 | 典型弱点 |
| --- | --- | --- |
| knowledge | 密码、安全问题、PIN | 可被钓鱼、复用、猜测；安全问题答案常可社工/公开检索 |
| possession | TOTP 生成器、硬件钥匙、手机推送、恢复码设备 | 可被盗（设备失窃）、可被实时钓鱼中继（OTP 类） |
| inherence | 指纹、人脸 | 不可更换（泄露即永久）、依赖设备本地校验（指纹解锁的是设备，不是服务） |

MFA 的价值定位：密码是「单点失效」因子——库一旦被破全部账号失守；第二因子让「密码泄露」降级为「攻击者还需要第二关」。但它不是银弹：AiTM（中间人）钓鱼可以实时中继 OTP（见 8.2 边界），恢复流程是比因子本身更常见的突破口（见 8.5）。

### 8.2 TOTP 原理：把 HOTP 的计数器换成时间

**结论**：TOTP（RFC 6238，2011）= HOTP（RFC 4226，2005）把事件计数器 C 换成时间步 T。理解 TOTP 就是理解「HMAC 输出怎么变成 6 位数字」+「双方时钟差怎么办」。

**机制**：

1. **HOTP 骨架**：对共享密钥 K 与计数器 C 计算 `HMAC-SHA-1(K, C)`，从 20 字节输出中做动态截断 DT（取最后一个字节的低 4 位作偏移，摘出 4 字节、清掉最高位得到 31-bit 无符号数），对 10^d 取模得到 d 位码（默认 6 位）。截断与十进制化是对 HMAC 输出的纯位运算，不引入新的密码学假设。
2. **TOTP 的时间步**：`T = floor((当前 Unix 时间 − T0) / X)`，默认 **X = 30 秒**、T0 = 0。这个整数 T 替代 C 进 HMAC。双方各自按时钟算 T，无需通信——这就是「离线可用」的原因。
3. **漂移窗口**：验证方不能只比对当前 T（网络延迟、用户输入耗时、手机时钟偏差都会 miss）。RFC 6238 建议**容忍最多 1 个时间步**的网络延迟（即比对当前与过去 1 步）；重同步场景可放宽——RFC 6238 §6 的示例只接受当前与过去 2 个时间步（29+60≈89 秒漂移，共 3 次验证），并注明窗口可按需双向设置。窗口越大攻击面越大——每放宽 1 步，一个被截获的码多活 30 秒。
4. **重放窗口**：RFC 明确 **MUST NOT**——同一 OTP 验证成功后不得再次接受。实现上记录「最近成功的时间步」，同 T（及窗口内）已用过的码直接拒绝。

| 参数 | 默认/推荐值 | 出处 |
| --- | --- | --- |
| 时间步 X | 30 秒 | RFC 6238 |
| 位数 d | 6（参考实现支持至 8） | RFC 6238 |
| HMAC 变体 | SHA-1（默认），可用 SHA-256/512 | RFC 6238「MAY use」 |
| 验证窗口 | 延迟容忍 1 步（RFC 原义：单向「过去」）；工程惯例常取双向 ±1；重同步示例至多 2 步 | RFC 6238 §5.2/§6 |
| 重放 | 同一码成功验证后 MUST NOT 再接受 | RFC 6238 |

```java
// 验证端骨架：窗口 + 一次性（示意）
boolean verifyTotp(byte[] seed, String code, long lastUsedStep) {
    long now = Instant.now().getEpochSecond() / 30;          // 当前时间步
    for (int drift = 0; drift <= 1; drift++) {                // 容忍过去 1 步
        long t = now - drift;
        if (t <= lastUsedStep) continue;                      // 已用过的步：拒绝（防重放）
        if (hotp(seed, t).equals(code)) {
            markUsed(seed, t);                                // 记录成功步
            return true;
        }
    }
    return false;
}
```

### 8.3 开通流程与 seed 保管

```mermaid
sequenceDiagram
    participant U as 用户（认证器 App）
    participant S as 服务端

    U->>S: 点击「启用两步验证」
    S->>S: CSPRNG 生成 20 字节 seed（≥ HMAC-SHA-1 输出长度）
    S->>S: 加密存储 seed（信封加密，见 crypto 专题）+ 标记「待确认」
    S-->>U: otpauth://totp/Example:alice@example.com?secret=BASE32&issuer=Example（渲染成二维码）
    U->>U: 扫码导入认证器，本地生成 6 位码
    U->>S: 提交当前 6 位码
    S->>S: 按窗口验证 → 通过则激活 MFA，发恢复码
```

要点：

- **seed 就是 MFA 的全部秘密**：泄露 seed = 攻击者可以离线生成任意时刻的合法码。服务端必须加密存储（密钥走 KMS，细节见 [crypto-practice-and-pitfalls.md](crypto-practice-and-pitfalls.md)），绝不明文入库、绝不走邮件/工单传递；
- 开通页展示二维码时的边界：seed 在页面上短暂存在，页面要防缓存/防截屏审计要求视场景而定；支持「无法扫码时手动输入」的 Base32 形态；
- 首次「回读确认」不可省——用户没扫上码就直接激活，等于把人锁在门外，恢复码也不能替代确认步骤；
- 多设备/换机 = 重新开通流程，不要支持「导出 seed」类便利功能。

### 8.4 短信验证码的弱点与定位

**结论**：短信 OTP 的两个结构性弱点——SIM swap 与 SS7 信令——使它**不能作为强认证因子**；它的价值是覆盖率与便利性，正确定位是「验证身份的便利手段」，而不是「 possession 因子的最佳实现」。

| 弱点 | 机制 | 后果 |
| --- | --- | --- |
| SIM swap | 攻击者社工运营商补办受害者的 SIM 卡 | 手机号易主，短信码直接落到攻击者手里；号码回收（欠费销号后二次放号）是同构问题 |
| SS7 信令漏洞 | 电信骨干网信令协议缺认证，可请求漫游转发短信 | 无需碰 SIM 即可截获短信，攻击门槛是有信令网络访问权 |
| 设备级风险 | 恶意 App（常借「读取验证码」权限）| 与 TOTP App 同级风险，但短信码还暴露给运营商链路 |

NIST SP 800-63B-4（2025）的表述是「OTP authentication is not phishing-resistant」——对短信 OTP 与 TOTP 一视同仁：**它们都可被实时钓鱼中继**（AiTM：钓鱼站实时把受害者输入的码转发给真站）。短信相对 TOTP 还额外多了运营商链路这个失陷面。工程定位：短信码用于「向已验证手机号发送通知/确认」这类便利场景尚可；作为账号安全因子，优先级永远低于 TOTP、推送确认与 WebAuthn——能提供后者的产品，把短信做成「降级可选项」而非默认项。

### 8.5 恢复码：MFA 的最后一块拼图，也是最大的洞

**结论**：MFA 的「锁死问题」（丢手机=丢账号）必须用恢复码解决，而恢复流程本身是认证体系里被攻击最多的路径——它的强度必须按「另一条认证通道」设计，而不是当成找回密码的售后。

实践清单：

- 开通 MFA 时一次性展示 **8~10 个恢复码**，CSPRNG 生成、每个 ≥ 128 bit 熵、服务端存哈希、**单次使用后作废**；
- 恢复码强度不低于密码要求——它是「一次性密码」，不是「备用密码」，两者熵要求一个量级；
- 用完/用旧的恢复码要能重新生成（生成动作本身要求当前已完整认证）；
- 客服人工核身通道是恢复流程的真实弱点：话术培训、回访验证、延迟生效（24 小时冷却+通知）是常见缓冲设计。攻击者打不动 TOTP 时，最后一定打客服——恢复通道的威胁模型要按「攻击者已掌握用户全部公开信息」设定。

---

## 9. 无密码认证：WebAuthn、passkey 与 FIDO2

### 9.1 结论：公钥凭据替换共享秘密，钓鱼与拖库同时失效

**结论**：WebAuthn（W3C）/ FIDO2 体系把「服务器存密码哈希」换成「服务器存公钥」——私钥留在用户设备内、从不出证，认证即「对服务端挑战签名」。共享秘密不存在了，拖库拿到的是一堆公钥（无法用于登录），钓鱼站拿到的签名绑定的是真站域名（无法转用）。FIDO2 = WebAuthn（浏览器 ↔ 依赖方，RP）+ CTAP（浏览器 ↔ 认证器，硬件钥匙/手机/平台内置）。

**注册（attestation）与认证（assertion）两个仪式**：

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant A as 认证器（手机/钥匙/平台）
    participant RP as 依赖方 example.com

    Note over RP: 注册 ceremony
    RP->>B: navigator.credentials.create({challenge, rp, user, pubKeyCredParams})
    B->>A: 创建凭据请求（rpId=example.com）
    A->>A: 生成密钥对；私钥永不出证，与 rpId 绑定存储
    A->>B: 公钥 + credentialId + attestation（可选：认证器型号证据）
    B->>RP: clientData（含 challenge、origin）+ attestationObject
    RP->>RP: 校验 challenge/origin、解析公钥入库（user 表存公钥，非哈希）

    Note over RP: 认证 ceremony
    RP->>B: navigator.credentials.get({challenge, allowCredentials...})
    B->>A: 断言请求（rpId=example.com）
    A->>A: 用户验证（指纹/PIN）；对 challenge + authenticatorData 签名
    A->>B: credentialId + signature + authenticatorData（含 rpIdHash、signCount、BE/BS 标志）
    B->>RP: clientData + assertion
    RP->>RP: 用库中公钥验签；校验 origin、rpIdHash、signCount 单调递增
```

服务端校验要点（Java 生态可用 Yubico 的 webauthn-server-backend 等库）：challenge 一次性且短时效（防重放）、origin 与 rpId 精确匹配（抗钓鱼核心，见 9.2）、signCount 单调递增（克隆认证器检测——注意同步凭据 BE=1 的 signCount 可能不递增甚至恒 0，单调性校验需按凭据形态区分，见 9.3）、BE/BS 标志（见 9.3）。

### 9.2 origin 绑定：为什么它能抗钓鱼而 OTP 不能

**结论**：WebAuthn 的凭据与签名**绑定在 rpId（域名）上**，这是它「phishing-resistant」的机制根源；TOTP 的码不绑定域名，谁拿到都能用。

| 攻击步骤 | TOTP | WebAuthn/passkey |
| --- | --- | --- |
| 用户被引到 `example-login.com` | 钓鱼站摆一个同款登录框 | 浏览器/认证器看到 rpId 不匹配 |
| 实时中继到真站 | 攻击者把用户名/密码/6 位码**实时转发**给真站完成登录（码在有效窗口内 universally valid） | 认证器拒绝为 `example-login.com` 使用 `example.com` 的私钥；即便伪造请求，签名里的 origin/rpIdHash 对不上真站的校验 |
| 攻击者获得可用凭据 | 用户名+密码+可转发的码 | 只拿到一段绑定错误域名的签名——无法在真站重放 |

机制上分三层：认证器侧只为匹配 rpId 的请求解锁并签名（平台强制）；浏览器侧校验请求 origin 与 rp.id 的关系；依赖方侧校验 clientData.origin 与 rpIdHash。三层任何一层正常工作，钓鱼即失败。这不是策略建议而是协议内建——OTP 体系（TOTP/SMS/推送码）都不具备这层绑定，NIST SP 800-63B-4 的「OTP 不是 phishing-resistant」说的就是这个差距。

### 9.3 passkey 形态：设备绑定 vs 云同步（2026 现状）

**结论**：passkey 是 WebAuthn 凭据的产品化形态，分两类；**同步 passkey 已成为消费互联网的主流形态**——它牺牲「私钥不出设备」换取「换机不掉钥匙」，BE/BS 标志让服务端能区分两者并差异化风控。

| 维度 | 设备绑定（device-bound） | 同步（synced） |
| --- | --- | --- |
| 私钥位置 | 单台认证器（YubiKey 类安全钥匙、企业托管凭据），不可导出 | 云端密码管理器（iCloud 钥匙串、Google 密码管理器、1Password/Bitwarden 等），跨设备同步 |
| 安全边界 | 私钥物理隔离，最高强度；钥匙丢了凭据即失（需恢复流程/备用钥匙） | 私钥安全性 = 云账号安全性（云端加密存储）；云账号被攻破则 passkey 随之失守 |
| 恢复 | 难（物理丢失） | 易（新设备登录云账号即恢复）——这也是消费场景选它的根本原因 |
| 典型场景 | 企业 workforce（配合 MDM 下发）、高保障要求 | 个人消费者（Apple/Google 生态自 2022~2024 年起全面支持） |
| 服务端识别 | BE=0 / BS=0 | BE=1、BS 反映当前同步状态（WebAuthn L3 正式化的 authenticator data 标志） |

标准侧现状（已核实）：WebAuthn Level 3 于 **2026-08-25 发布为 W3C Recommendation**（Level 1/2 分别是 2019-03、2021-04 的 Recommendation），把此前实践中的关键能力正式化——条件中介（conditional mediation）支撑 passkey 自动填充 UI 与「登录时顺带升级 passkey」的 Conditional Create；BE/BS 标志、related origins（同主体多域共享凭据）、JSON 序列化等进入规范；FIDO 侧配套 CTAP 2.2/2.3。2026 年的落地口径：面向消费者默认推同步 passkey，企业高保障场景仍用设备绑定凭据/安全钥匙。

**边界与代价**：同步 passkey 把信任根从「认证器硬件」上移到「云账号」——云账号本身必须有强认证（否则整条链的强度取短板）；跨生态同步（Apple 凭据在 Windows 用）依赖配套协议（如混合传输/hybrid），体验仍在演进；这些是 2026 年现状的定性描述，具体厂商支持矩阵以各平台当前文档为准。

### 9.4 企业落地边界

企业推 passkey 的真实阻力不是协议，是生命周期工程（企业身份体系见 [sso-and-identity-federation.md](sso-and-identity-federation.md)、权限模型见 [access-control-and-rbac.md](access-control-and-rbac.md)）：

| 环节 | 问题 | 常见解法 |
| --- | --- | --- |
| 设备矩阵 | 老浏览器/VDI/内网系统不支持 WebAuthn | 混合部署期保留安全钥匙兜底；按系统逐个切换而非一刀切 |
| 恢复流程 | 设备丢失/离职交接，恢复通道成为新攻击面 | 恢复要求高保障核身 + 管理员审批 + 冷却期；主张「恢复即重新注册」而非「找回私钥」 |
| 账号生命周期 | 入职注册、转岗凭据迁移、离职吊销 | 与 IdP 生命周期联动（provisioning/deprovisioning），凭据注册纳入入职清单 |
| 非浏览器场景 | SSH、VPN、数据库客户端走不了 WebAuthn | 生态扩展：FIDO2 认证器用于 SSH（sk 密钥）、VPN 网关逐步跟进，覆盖不到的用短期证书桥接 |
| 混合期 UX | 密码与 passkey 并存，用户困惑 | Conditional Create（登录时顺带注册 passkey）+ 自动填充 UI 引导，逐步压低密码使用率 |

一句话总结边界：**passkey 解决的是「认证因子」的问题，不解决「账号恢复」的问题**——恢复流程的强度决定整套体系下限，这与 8.5 的结论一致。

---

## 10. 凭据管理：API secret、签名密钥与前端边界

### 10.1 结论：用户密码之外的每一类凭据，都有自己的「不能进 git」红线

**结论**：密码存储讨论的是「用户凭据在服务端怎么存」；工程里还有一堆**系统凭据**——第三方 API secret、JWT 签名密钥、数据库密码、消息队列凭据。它们的存储原则完全不同：不是慢哈希，而是「密钥管理体系 + 最小暴露面」。

| 凭据类型 | 正确存放 | 高频错误 | 失守后果 |
| --- | --- | --- | --- |
| 用户密码哈希 | 数据库（哈希串自带盐/参数，见第 3 章） | 明文/MD5 | 全库可破 |
| pepper / HMAC 密钥 | KMS / Vault / 环境变量注入 | 写进配置文件并入库 | 库+配置同泄即全破 |
| JWT 签名密钥 | KMS / 密钥服务，支持轮换与 kid 标识（见 [jwt-deep-dive.md](jwt-deep-dive.md)） | 硬编码、多服务共享不轮换 | 可伪造任意用户 token |
| 数据库密码 | 密钥管理服务引用，应用启动时获取 | 明文写进 `application.yml` 并提交 | 拖库门槛降为零 |
| 第三方 API secret | KMS / 平台 secret 管理 | 写进前端代码/客户端配置 | 按量计费类接口被盗刷 |
| 重置 token / 恢复码 | 库内存哈希（见第 6、8 章） | 存明文 | 拖库即得可用凭据 |

**不进 git 的三道防线**：

1. **预提交扫描**：gitleaks、trufflehog 等工具在本地 hook 与 CI 双侧跑规则（熵值 + 已知 secret 模式），历史提交也要能扫（工具支持按 commit 范围回溯）；
2. **平台侧兜底**：GitHub secret scanning / push protection 一类机制，命中已知 secret 格式直接拒推；
3. **泄露处置 SOP**：一旦泄露，**先轮换、再清理历史**——历史擦除（filter-repo/force push）防不了已 clone 的副本，轮换才是真正的止损；「改了代码里的 secret 就安全了」是常见误解。

**前端边界一条铁律**：打进浏览器的一切都是公开的——bundle 里的 `NEXT_PUBLIC_*`、混淆过的 JS、移动端 APK 里的字符串，全部按「已泄露」对待。前端代码里**不存在**秘密，只存在「服务端下发的短期凭据」（access token、一次性授权码），其生命周期管理见 [auth-basics-and-session.md](auth-basics-and-session.md) 与 [jwt-deep-dive.md](jwt-deep-dive.md)。凡是「必须长期保密」的东西（签名密钥、第三方 secret），位置只有一个：服务端 + 密钥管理体系。

---

## 11. 高频追问集

**Q1：MD5 加盐了为什么还是不行？**
期望答案：盐消灭的是「预计算摊销」（彩虹表失效），不降低单次验证速度；攻击者对每个用户单独跑字典，GPU 上 MD5 速率是每秒千亿级（164 GH/s @ RTX 4090），十亿量级的常见密码字典秒级打穿。盐与慢哈希是乘法关系，加了一层不代表另一层可以缺。

**Q2：盐和 pepper 到底谁防什么？**
期望答案：盐每用户独立、随库存、不保密，防预计算摊销；pepper 全库共享、存库外（KMS/环境变量）、必须保密，防「数据库单独泄露后立刻开破」。pepper 轮换难（换 pepper = 无法验证旧哈希，需全员重置或双 pepper 迁移），它是建立在慢哈希之上的纵深层，不能替代慢哈希。

**Q3：bcrypt 的 72 字节截断有什么实际风险？**
期望答案：EksBlowfish 的 ExpandKey 只把密码的前 72 字节异或进子键，超出部分静默失效——长密码的尾部形同虚设；2024 年 Okta 事故是「用户名+密码」拼接后过 bcrypt，用户名够长时密码被挤出有效区。工程动作：bcrypt 场景限制密码 ≤ 72 字节（OWASP 建议）、禁止把其他字段拼进 bcrypt 输入、预哈希只能用 HMAC+可打印编码的安全形态。

**Q4：Argon2 的 m/t/p 怎么调？**
期望答案：m 先顶到服务端内存预算（内存硬度是抗 GPU 主力），t 把单次验证调进 100 ms~1 s（OWASP：一次哈希应少于一秒），p 保持 1~4（增大 p 不保证让破解变慢）。基准从 OWASP 最小档 19 MiB/t=2/p=1 起步，在目标硬件压测后上调；注意 Spring Security 的 Bouncy Castle 实现不利用并行度，吞吐按实测算。

**Q5：老库是 bcrypt cost 10，怎么迁到 Argon2id 而不全员重置？**
期望答案：DelegatingPasswordEncoder 带 `{id}` 前缀分发，登录成功后 `upgradeEncoding` 判定并重哈希（登录时透明升级）；不登录的老用户用「按风险事件到期删除旧哈希、迫重置」兜底（与 NIST「不例行强制改密」平衡：事件驱动而非日历驱动）。bcrypt cost 10→12 的原地抬参数比换算法更便宜，换不换按需求算账。

**Q6：登录接口怎么防用户枚举？**
期望答案：三件事——统一文案与状态码（401「用户名或密码错误」）、响应耗时对齐（用户不存在时对 dummy 哈希跑一遍完整验证）、比较用恒定时间函数（MessageDigest.isEqual）。范围覆盖注册与重置入口（「邮箱已注册」「该用户不存在」都是枚举旁路）；接受的代价是报错对用户不友好。

**Q7：密码重置 token 要满足哪些性质？**
期望答案：CSPRNG ≥ 128 bit 熵（绝不用时间戳/自增 ID）、一次性（用后作废、新请求作废旧 token）、短时效（15~60 分钟）、库内存 SHA-256 而非明文；请求端响应不区分账号是否存在（文案+耗时），请求端限速防邮件轰炸；重置成功后吊销全部会话并通知用户。任何一环缺失都是免密登录级漏洞。

**Q8：HIBP 查询为什么不会泄露我正在注册的密码？**
期望答案：k-anonymity 模型——本地算 SHA-1，只发前 5 个十六进制字符；返回该前缀下全部约 800 个后缀+计数，完整比对在本地完成。服务端只见 1/16⁵ 的前缀与约 800 个候选，无法推断具体密码；`Add-Padding` 抹掉响应大小旁路。注意要在表单 blur 后查完整密码，逐字符增量查询会瓦解匿名集。

**Q9：TOTP 能防钓鱼吗？为什么 passkey 能？**
期望答案：不能——TOTP 的 6 位码不绑定域名，AiTM 钓鱼站可实时中继用户名+密码+码（NIST SP 800-63B-4：OTP 不是 phishing-resistant）；passkey 的签名绑定 rpId，认证器只为匹配域名签名，钓鱼站拿到的签名在真站无效。漂移窗口（±1 步）与重放窗口（同码 MUST NOT 复用）是 TOTP 的实现红线，但它们解决的是「传输损耗」不是「钓鱼」。

**Q10：同步 passkey 依赖 iCloud/Google 账号，云账号被攻破怎么办？**
期望答案：承认它——同步 passkey 的信任根就是云账号，整链强度取短板，所以云账号自身必须强认证（而强认证的最佳形态又回到设备绑定凭据/安全钥匙）；服务端用 BE/BS 标志区分凭据形态并对同步凭据施加差异化风控。企业高保障场景仍应提供设备绑定凭据，恢复流程按「重新注册」而非「找回私钥」设计（WebAuthn L3 于 2026-08 成为 W3C Recommendation，BE/BS、conditional mediation 等已正式化）。

---

## 12. 参考资料

**规范与官方建议**

- OWASP Cheat Sheet Series · Password Storage Cheat Sheet：<https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>（本文 Argon2id/scrypt/bcrypt/PBKDF2 建议参数、pepper 与预哈希形态、升级策略均出自该页，2026 年 11 月查阅）
- RFC 9106 · Argon2 Memory-Hard Function：<https://www.rfc-editor.org/rfc/rfc9106>（两组推荐参数、Argon2id MUST 支持、盐 128 bit/输出 256 bit）
- RFC 6238 · TOTP：<https://www.rfc-editor.org/rfc/rfc6238>（X=30s、T 计算、±1 步窗口建议、重放 MUST NOT）
- RFC 4226 · HOTP：<https://www.rfc-editor.org/rfc/rfc4226>（动态截断、6 位码）
- RFC 7914 · scrypt：<https://www.rfc-editor.org/rfc/rfc7914>
- WebAuthn Level 3（W3C Recommendation，2026-08-25）：<https://www.w3.org/TR/webauthn-3/>；FIDO Alliance 公告：<https://fidoalliance.org/webauthn-level-3-is-now-a-w3c-recommendation/>
- NIST SP 800-63B-4 · Digital Identity Guidelines: Authentication and Authenticator Management（2025-08）：<https://doi.org/10.6028/NIST.SP.800-63B-4>（OTP 非 phishing-resistant、密码长度与策略口径、允许密码管理器）

**实现与工程**

- Spring Security · PasswordEncoder 家族 javadoc：<https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/crypto/password/PasswordEncoder.html>（`Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8`：16 MiB/t=2/p=1；`BCryptPasswordEncoder` 默认 strength 10）
- HIBP Pwned Passwords API（k-anonymity range search）：<https://haveibeenpwned.com/API/v3#SearchingPwnedPasswordsByRange>（前 5 位 SHA-1、约 800 后缀、Add-Padding）
- hashcat 社区基准（RTX 4090，v6.2.6）：<https://hashcat.net/forum/thread-11001.html>、<https://hashcat.net/forum/post-57763.html>（本文 GPU 速率表的实测锚点；bcrypt/scrypt/Argon2id 生产档数字为按成本因子换算的估算，见表内标注）
- bcrypt 算法与格式沿革：<https://en.wikipedia.org/wiki/Bcrypt>（`$2a$/$2b$/$2y$` 版本史、72 字节边界、EksBlowfish 流程；2024 Okta 事故亦见该页）

**兄弟专题**

- 登录态与会话载体：[auth-basics-and-session.md](auth-basics-and-session.md)；登录态 HTTP 传输细节：[../network/http-semantics-caching-and-cookies.md](../network/http-semantics-caching-and-cookies.md)
- Token 形态与签名密钥轮换：[jwt-deep-dive.md](jwt-deep-dive.md)
- 第三方登录与身份联邦：[oauth2-and-oidc.md](oauth2-and-oidc.md)、[sso-and-identity-federation.md](sso-and-identity-federation.md)
- 授权模型：[access-control-and-rbac.md](access-control-and-rbac.md)
- 密码学原语与密钥管理：[crypto-practice-and-pitfalls.md](crypto-practice-and-pitfalls.md)
- 服务端安全全景（注入/CSP/上传等）：[owasp-and-server-side-security.md](owasp-and-server-side-security.md)
- 限速与反自动化：[api-security-design.md](api-security-design.md)；撞库的网络面：[../network/cors-and-web-network-security.md](../network/cors-and-web-network-security.md)
- Spring Security 体系化落地（FilterChain、UserDetailsService、PasswordEncoder 装配）：[spring-security-practice.md](spring-security-practice.md)

---

## 附：一页速记

**存储层**

1. 密码存储 = 提高攻击者成本，不是隐藏数据；拖库假设下设计。
2. 明文/可逆加密/快速哈希（MD5、SHA-256）都不行；MD5 164 GH/s vs bcrypt cost 12 约 1.4 kH/s——九个数量级。
3. 盐：每用户独立、CSPRNG、≥128 bit、不保密；它杀彩虹表（摊销），不降速度；现代慢哈希自动生成并编进输出串，没有独立盐字段。
4. 慢哈希选型：新系统 Argon2id（OWASP 最小 19 MiB/t=2/p=1，2026-11 口径）→ scrypt（N=2¹⁷ 起步）→ bcrypt 遗留（cost ≥10，72 字节截断要管）→ FIPS 环境只能 PBKDF2（SHA-256 ≥60 万次）。
5. pepper：全库共享、存 KMS 不入库、防「库单独失守」；轮换=全员重置（双 pepper 迁移可平滑）；HMAC 包装是安全形态。
6. 升级靠登录时透明重哈希（DelegatingPasswordEncoder `{id}` + upgradeEncoding）；老用户按风险事件兜底重置，不做例行强制改密（NIST 800-63B-4）。

**流程层**

7. 登录防枚举三件套：统一文案/状态码、dummy 假哈希对齐耗时、MessageDigest.isEqual 恒定时间比较。
8. 限速按账号+IP 双维度、指数退避优于硬锁定（防锁人 DoS）；慢哈希成本要进限速预算。
9. 重置 token 四性质：CSPRNG ≥128 bit、一次性、15~60 分钟、库存哈希；重置后吊销全部会话；请求端防枚举+限速。
10. 撞库打的是密码复用：注册/改密时 HIBP 拦截（SHA-1 前 5 位、本地比对、blur 后查），登录命中只加风控不阻断。

**因子层**

11. MFA = 两个不同类别（knowledge/possession/inherence）；密码+安全问题不算。
12. TOTP = HOTP 换时间步：T=floor(Unix/30s)，验证窗口建议 ±1 步，同码 MUST NOT 复用；seed 是全部秘密，加密存、不走邮件。
13. 短信码：SIM swap + SS7 决定它不是强因子；定位是便利性验证；OTP 类都不是 phishing-resistant（AiTM 可实时中继）。
14. 恢复码：一次性、哈希存储、强度 ≥ 密码；客服核身是恢复流程的真洞，按「攻击者掌握全部公开信息」设防。

**无密码层**

15. WebAuthn/FIDO2：私钥不出证、注册存公钥、认证验签名；拖库无秘密可拿。
16. 抗钓鱼靠 origin/rpId 三层绑定（认证器+浏览器+RP 校验），OTP 没有这层。
17. passkey 两形态：设备绑定（企业/高保障）vs 同步（消费主流，2026）；L3（2026-08 Rec）正式化 BE/BS 标志与 conditional mediation；恢复流程是整套体系的下限。
18. 系统凭据（API secret/签名密钥/DB 密码）不进 git：预提交扫描 + 平台兜底 + 泄露先轮换；前端 bundle 里没有秘密。

**一句话**

> 盐让猜测无法摊销，慢哈希让每次猜测变贵，pepper 让「只拖库」无法开局，MFA 让密码失守不再致命，passkey 让秘密根本不离开设备——五层各管一段，别指望任何一层单独兜底。
