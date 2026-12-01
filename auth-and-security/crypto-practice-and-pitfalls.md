# 应用层密码学实践与误用：选型、签名与密钥管理

> 一句话概括：应用层密码学的绝大多数事故不是「算法被攻破」，而是「算法被用错」——ECB、nonce 重用、PKCS#1 v1.5、哈希当 MAC、硬编码密钥；
> 本文按「选型 → 签名 → 密钥管理」三层讲清每一类原语该用在哪、边界在哪、误用会怎样，并给出现行算法基线下的默认选择。

预计阅读时间：大约 80 分钟

所属主题：[认证授权与安全常见面试题总结](summary.md)

本文以 2026 年 11 月的算法现状为基线：NIST SP 800-38D（GCM）、SP 800-57 Part 1 Rev 5（安全强度）、SP 800-131A Rev 2（算法过渡）、RFC 5869（HKDF）、RFC 7539（ChaCha20-Poly1305）与 JDK 25 的 `javax.crypto.KDF`（JEP 510）为参照；Java 示例基于 `javax.crypto`/JCE 与 `SecureRandom`，版本差异单独标注。TLS 视角的密码学地基（握手、证书、前向安全）已在 [HTTPS 与 TLS](../network/https-and-tls.md) 第 2 节覆盖，本文不复述握手内容，只讲「应用层怎么选、怎么用」。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.2、2.5、6.1~6.2、8.1 | 原语分工、AES-GCM 怎么用、ECB 为什么绝对不行、base64 不是加密 |
| 中级（1~3 年） | 全部，重点 3、4.1~4.2、5.1~5.2、7 | 字段加密与盲索引、混合加密、签名/MAC/哈希三分、HKDF |
| 高级（3 年+） | 2.2、4.1、5.3、6.3、7.2~7.3、9 | GCM nonce 重用灾难、OAEP 参数坑、签名上下文绑定、密钥轮换双读 |
| 选型/架构 | 1.1、3.3~3.4、9、10、附：一页速记 | 原语选型总纲、信封加密与 KMS、TDE 取舍、密钥治理、前端边界 |

目录：

1. 分工总纲：TLS 管传输，应用层管存储与业务验证
2. 对称加密选型：AEAD 为什么是默认
3. 字段加密与存储加密：手机号、身份证怎么落库
4. 非对称加密：RSA-OAEP 与混合加密
5. 数字签名：签名、MAC、哈希的三分与选型
6. 哈希的使用边界：哪里能用，哪里是误用
7. KDF：密码 KDF 与密钥派生 KDF 是两条线
8. 随机数：SecureRandom 的正确姿势与熵源坑
9. 密钥管理：生命周期、轮换与 KMS/Vault
10. 前端与密钥的边界
11. 高频追问集
12. 参考资料
13. 附：一页速记

---

## 1. 分工总纲：TLS 管传输，应用层管存储与业务验证

### 1.1 分工边界：先问「数据在哪个环节、被谁看到」

**结论**：传输中的机密性、完整性与身份认证是 TLS 的职责；应用层密码学负责三件 TLS 管不到的事——**数据落盘之后的机密性**（存储加密）、**业务级的完整性与来源验证**（MAC/签名）、**长期密钥的持有与治理**（密钥管理）。

判断要不要在应用层上密码学，先画数据流：

| 环节 | 谁能看到数据 | 防护手段 | 归谁管 |
| --- | --- | --- | --- |
| 客户端 → 服务端 | 网络路径上的任何节点 | TLS（必要时 mTLS） | 传输层，见 [HTTPS 与 TLS](../network/https-and-tls.md) |
| 服务端内存 | 应用进程本身、dump/调试者 | 最小化持有、尽快脱敏 | 应用设计，见 [OWASP 与服务端安全](owasp-and-server-side-security.md) |
| 数据库/对象存储 | 拖库者、DBA、备份介质 | 字段加密、信封加密、TDE | **应用层密码学（本文第 3 章）** |
| 跨服务调用 | 内网其他服务 | mTLS 或应用层签名 | 传输层或 API 签名，见 [API 安全设计](api-security-design.md) |
| 归档/导出 | 离线介质、第三方 | 信封加密 + KEK 托管 | **应用层密码学（本文 3.3）** |

TLS 的一个关键边界值得重述：**TLS 终止之后就是明文**。CDN/负载均衡解密后到数据库这段路，TLS 一个字节也没保护；「用了 HTTPS 所以数据是安全的」是对存储加密最常见的错误类推。反过来，TLS 已经把传输加密做好了，应用层就不该再重复造「自定义传输加密协议」——那是错误的分工，只会引入自研协议的漏洞。

### 1.2 五类原语速查表：每类解决一个问题

**结论**：密码学原语不是可互换的工具箱，每类原语对应一种「信任问题」。选型先回答「我要防什么」，再查表。

| 原语 | 解决什么问题 | 2026 年默认算法 | 一句话常见误用 |
| --- | --- | --- | --- |
| 对称加密 | 静态/批量数据的机密性 | AES-GCM、ChaCha20-Poly1305 | 用 ECB；nonce 重用；裸 CBC 不配 MAC |
| 非对称加密 | 把对称密钥安全地送到对方 | RSA-OAEP（2048 起步） | 用 PKCS#1 v1.5 加密；直接加密业务数据 |
| 哈希 | 完整性指纹、内容寻址 | SHA-256 / SHA-384 | MD5/SHA-1 仍在签名链路；哈希当 MAC 用；哈希存密码 |
| MAC | 共享密钥双方的完整性 + 来源 | HMAC-SHA-256 | 「哈希+拼接盐」冒充 MAC；同一条 MAC key 跨协议复用 |
| 数字签名 | 防抵赖、第三方可仲裁 | ECDSA P-256、Ed25519、RSA-PSS | 签名内容不含上下文导致跨协议重放；ECDSA 弱随机 k |
| KDF | 从秘密/密码派生多路密钥 | HKDF（密钥派生）、argon2（密码存储） | 两条线混用；哈希截断当 KDF |

### 1.3 加密 vs 编码 vs 哈希：高频入门题

**结论**：三者回答的问题完全不同——加密答「怎么藏住内容」，编码答「怎么改换表示形式」，哈希答「内容变没变」。**base64 不是加密**：它没有密钥、人人可逆，唯一作用是把任意字节序列变成可打印文本。

| 维度 | 加密 | 编码（Base64/Hex） | 哈希 |
| --- | --- | --- | --- |
| 可逆性 | 有密钥才能逆 | **无条件可逆** | 不可逆 |
| 密钥 | 必需 | 不存在 | 不存在 |
| 输出长度 | 与明文长度相关 | 约 4/3 倍膨胀（base64） | 固定（SHA-256 恒 32 字节） |
| 解决的问题 | 机密性 | 字节→文本的表示问题 | 完整性/指纹 |
| 典型形态 | `AES/GCM/NoPadding` | `Base64.getEncoder()` | `MessageDigest` |

混淆三者的事故形态：把 base64 当「加密」直接存敏感字段（等价明文存储）；把「MD5 一下」当加密（不可逆倒是真的，但任何人都能对彩虹表里的候选值重算 MD5 验证，见第 6 章）；把「编码」当「脱敏」。面试中一句「加密可逆要密钥、编码无条件可逆、哈希单向」是合格线，能接着讲「哈希防意外篡改不防恶意篡改、因为无密钥任何人可重算」才体现理解。

**追问：为什么数据库里看到一串 base64 不等于被加密了？** base64 只保证「看起来乱」，解码零成本；真正的判断依据是「密文是否能用某个密钥解出」，这也意味着**密钥管理是存储加密的核心**（第 9 章），而不是算法本身。

---

## 2. 对称加密选型：AEAD 为什么是默认

### 2.1 AEAD：一次运算同时给机密性和完整性

**结论**：应用层对称加密的默认答案是 **AEAD（Authenticated Encryption with Associated Data）**——AES-GCM 或 ChaCha20-Poly1305，而不是「AES-CBC + 自己想办法」。AEAD 在一次 API 调用里同时输出密文与认证标签（tag）：解密时 tag 不匹配直接失败，密文被改过一比特都藏不住。

**机制**：GCM = CTR 模式（加密，提供机密性）+ GHASH（伽罗瓦域多项式哈希，提供认证）。tag 覆盖**密文 + 附加认证数据（AAD）**——AAD 不加密但参与认证，典型用途是把「这条密文属于谁」绑进标签：用户 ID、字段名、记录版本。这样攻击者即使拿到另一条合法密文，也无法把它挪到别的字段/用户名下（密文挪用攻击，ciphertext swap）。

Java 侧的完整写法（存储格式 `nonce || ciphertext || tag`，tag 由 `doFinal` 追加在尾部）：

```java
import javax.crypto.Cipher;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import java.nio.charset.StandardCharsets;
import java.security.SecureRandom;
import java.util.Arrays;

public final class AesGcm {

    private static final int NONCE_LEN = 12;   // 96 bit，GCM 标准长度
    private static final int TAG_BITS = 128;   // 认证标签 16 字节
    private static final byte[] AAD = "user-secure-field/v1".getBytes(StandardCharsets.UTF_8);

    private static final SecureRandom RANDOM = new SecureRandom(); // 线程安全，应用级单例

    public static byte[] encrypt(byte[] plaintext, SecretKey key) throws Exception {
        byte[] nonce = new byte[NONCE_LEN];
        RANDOM.nextBytes(nonce);                          // 生成策略见 2.2，绝不能固定
        Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
        cipher.init(Cipher.ENCRYPT_MODE, key, new GCMParameterSpec(TAG_BITS, nonce));
        cipher.updateAAD(AAD);                            // AAD 必须在密文之前喂入
        byte[] ct = cipher.doFinal(plaintext);            // 输出 = 密文 + 16B tag
        byte[] out = new byte[NONCE_LEN + ct.length];
        System.arraycopy(nonce, 0, out, 0, NONCE_LEN);
        System.arraycopy(ct, 0, out, NONCE_LEN, ct.length);
        return out;
    }

    public static byte[] decrypt(byte[] stored, SecretKey key) throws Exception {
        byte[] nonce = Arrays.copyOfRange(stored, 0, NONCE_LEN);
        byte[] ct = Arrays.copyOfRange(stored, NONCE_LEN, stored.length);
        Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
        cipher.init(Cipher.DECRYPT_MODE, key, new GCMParameterSpec(TAG_BITS, nonce));
        cipher.updateAAD(AAD);
        return cipher.doFinal(ct);   // tag 不匹配抛 AEADBadTagException，必须当作「数据被篡改」处理
    }
}
```

三处 API 层面的硬约束，全部来自 JDK `Cipher` 官方文档：

- **GCM 的 IV 必须唯一**：文档原文「GCM mode has a uniqueness requirement on IVs used in encryption with a given key」，并明确要求每次加密后用新 IV 重新 init；
- **AAD 必须在密文之前喂入**（`updateAAD` 先于 `update`/`doFinal`），GCM 实现需要先算完 AAD 才能开始密文认证；
- **不要复用同一个 `Cipher` 对象跨多次加密**：每次都重新 `init`，并发场景下共享实例会产生竞态（竞态的后果恰恰是 nonce/状态错乱）。

**边界与代价**：AEAD 多算一个 tag（GCM 在 AES-NI 下吞吐 GB/s 级，代价可忽略）；AAD 参与认证但不加密，所以**AAD 的内容是公开信息**，不要把机密放 AAD 里。

### 2.2 nonce/IV 唯一性：GCM 最致命的误用

**结论**：同一把密钥下 nonce 重用一次，GCM 的机密性与完整性**同时崩塌**——这不是「安全强度下降」，是直接可解密、可伪造。NIST SP 800-38D 第 8 节的原话是：「if even one IV is ever repeated, then the implementation may be vulnerable to forgery attacks」，并强调这条要求「几乎与密钥保密同等重要」。

**机制**：nonce 重用造成两条独立的破坏：

1. **机密性崩塌（CTR 层）**：GCM 的密文 = 明文 XOR keystream(nonce)。nonce 相同则 keystream 相同，两段密文异或后 keystream 相消，得到 `P1 XOR P2`——流量分析、已知部分明文即可还原另一段。这就是经典的「two-time pad」。
2. **完整性崩塌（GHASH 层）**：认证子密钥 H 是 `AES(K, 0)`，与 nonce 无关但认证公式依赖 nonce。同一 nonce 下取到两组（密文, tag），即可解出 GHASH 的认证密钥，之后**可以针对任意内容伪造合法 tag**（Joux 2006 论文《Authentication weaknesses in GCM》给出的攻击）。

后果严重度取决于威胁模型：存储场景下重用意味着拖库者可解密+伪造；但很多事故连攻击者都不需要——两条数据用了同一个 nonce，解密数据时 tag 校验就会开始随机失败，系统先被自己打死。

**nonce 生成策略**：SP 800-38D 第 8 节给出两条合法路径——确定性构造（8.2.1）与 RBG 随机构造（8.2.2，随机字段 ≥96 bit）。工程上有四种常用做法，约束各不相同：

| 策略 | 做法 | 约束与上限 | 适用 |
| --- | --- | --- | --- |
| 随机 96-bit | 每条密文用 `SecureRandom` 生成 12 字节 | SP 800-38D §8.3：**单 key 总加密次数 ≤ 2^32**；n 条消息碰撞概率约 `n²/2^97`（2^32 次时约 2^-33，视为可忽略） | 无状态的通用默认（2.1 代码即此方案） |
| 确定性计数器 | 96-bit 全计数器（或固定前缀 + 计数器），key 生命周期内单调递增 | 96-bit 确定性 IV 不受 2^32 次限制；但计数器**永不复位**——重启丢状态等于重用 | 单进程有可靠状态存储；TLS 记录层就是序列号方案 |
| 随机前缀 + 计数器 | 4 字节随机前缀 + 8 字节计数器，前缀在 key 轮换时重抽 | 8 字节计数器 2^64 次才需轮 key；前缀碰撞只发生在不同 key 之间，无害 | 多副本、频繁重启的服务（SP 800-38D §8.2.1 确定性构造同思路） |
| 长 nonce + 每消息派生密钥 | 24 字节随机 nonce，先 KDF 派生一次性 key 再走 GCM | 多一层 KDF 开销；换来 2^64 级消息量（DNDK-GCM 类设计） | 云规模、不想频繁轮 key 的存储服务 |

随机方案的边界要说透：**96-bit 随机 nonce 的安全上限不是「碰撞不可能」，而是「碰撞概率压到 2^-32 以下」**。按 `n²/2^97` 估算，一个 key 加密 2^32 条消息后必须轮换；每秒 1000 条的服务，这个额度约 49 天——所以「随机 nonce」和「密钥轮换」是一对绑定决策（轮换机制见 9.2）。

**边界与代价**：计数器方案换来了更大的额度，代价是状态管理——分布式多副本共享同一 key 时，各副本的计数器必须不重叠（按副本分片区间），这是很多「看起来用了计数器」的系统真正的翻车点。Java 还有一个实现级陷阱：`Cipher` 实例复用时，`doFinal` 不会自动更换 nonce，必须显式重新 `init`。

**追问：AES-CBC 的 IV 有同样的唯一性要求吗？** 要求不同：CBC 的 IV 要求**不可预测**（随机即可，不必全局唯一），因为 IV 参与第一个块的掩码运算，可预测 IV 会给选择明文攻击留口子（TLS 1.0 的 BEAST 漏洞根源）。GCM/CTR 是「唯一性」要求，CBC 是「不可预测性」要求——两类要求混着理解是常见的口误。

### 2.3 ChaCha20-Poly1305：没有 AES 硬件加速时的默认

**结论**：CPU 没有 AES-NI/ARM crypto 扩展时（低端移动设备、部分 ARM 服务器、嵌入式），**ChaCha20-Poly1305 比 AES-GCM 更快且更抗时序攻击**；有硬件加速时 AES-GCM 通常更快。它不是「更安全的备胎」，是同级别的 AEAD，选型看运行环境而非安全等级。

| 维度 | AES-GCM | ChaCha20-Poly1305 |
| --- | --- | --- |
| 硬件依赖 | AES-NI 下极快；纯软件实现慢且易被时序攻击打穿 | 软件实现即可接近硬件速度，天然恒定时间友好 |
| nonce | 12 字节（96 bit），唯一性要求相同 | 12 字节（96 bit），唯一性要求相同（RFC 7539） |
| 标准 | NIST SP 800-38D | RFC 7539；TLS 1.2/1.3、JDK 标准算法 |
| JDK 支持 | 全版本 | **JDK 11 起**（JEP 329，SunJCE） |

Java 用法几乎与 GCM 相同：

```java
Cipher cipher = Cipher.getInstance("ChaCha20-Poly1305");   // JDK 11+
cipher.init(Cipher.ENCRYPT_MODE, key, new IvParameterSpec(nonce)); // nonce 同样 12 字节
```

JDK 文档对 ChaCha20 系列有与 GCM 一致的唯一性约束声明：每次加解密操作后必须用**不同 nonce** 重新 `init`——key 与 nonce 的组合重复使用即违反安全约束，属实现错误。移动端 App 的 BFF、IoT 网关等无 AES 硬件环境，以及需要跨平台纯软件实现一致性能的场景，选 ChaCha20-Poly1305；服务端通用场景 AES-GCM 仍是默认。

### 2.4 CBC 的正确用法：必须配 MAC，且组合方式只有一种推荐

**结论**：AES-CBC 只提供机密性，**裸 CBC 用于任何需要完整性的场景都是错的**。要保完整性就必须外加 MAC，而「怎么组合加密与 MAC」有一个被反复验证过的答案：**Encrypt-then-MAC（EtM）**——先加密，再对 `IV || 密文` 计算 MAC，验证 MAC 通过后才解密。

| 组合 | 顺序 | 评价 |
| --- | --- | --- |
| **Encrypt-then-MAC** | C = Enc(P)，tag = MAC(C) | **推荐**。MAC 先行，解密前即可判完整性，padding oracle 无从下手；IETF 在各类协议中确认的安全性 |
| MAC-then-Encrypt | tag = MAC(P)，C = Enc(P \|\| tag) | SSL/TLS 1.2 及以前的做法；解密侧必须先解密再验证，时序与错误差异泄露明文信息（Lucky13），历史包袱重 |
| Encrypt-and-MAC | C = Enc(P)，tag = MAC(P) | SSH 采用；MAC 与密文独立，攻击者可让两条通道的密文/标签错位，分析困难，不建议新设计使用 |

**padding oracle 一句话**：CBC 解密端如果对「padding 不合法」与「MAC/校验失败」给出可区分的响应（报错不同、耗时不同），攻击者就能逐字节猜出任意密文的明文（Vaudenay 2002；TLS 上的 POODLE/BEAST/Lucky13 同族）——这是 MtE 顺序被淘汰的直接原因，也是「解密失败的报错要统一」这条工程铁律的出处。2026 年的新设计里，CBC 场景只剩兼容老系统一条理由；自己写新代码，AEAD 就够。

**边界与代价**：EtM 需要**两把独立密钥**（加密 key 与 MAC key 必须不同，否则安全性分析全部失效），正确做法是从主密钥用 HKDF 派生出两把（见 7.2）。这一点恰恰说明：懂得 AEAD 之后，手动组合 CBC+HMAC 的收益只剩兼容性，风险却多了密钥分离、错误码统一、时序恒定三个坑。

### 2.5 ECB：为什么绝不用于真实数据

**结论**：ECB 把明文按块独立加密，**相同明文块 → 相同密文块**，密文完整保留了明文的结构特征。对任何有重复模式的真实数据（文本、图像、结构化记录），这等价于把「内容的形状」直接泄露出去。NIST 自己的过渡文档（SP 800-131A Rev 3 草案）已提议把 ECB 从「机密性模式」中正式退休——它唯一合法的用途是加密单个随机块（如密钥封装内部的原始块运算）。

**机制**：经典演示是「ECB 企鹅」——对一张 BMP 图按 16 字节分块做 AES-ECB 加密后写回，图里企鹅的轮廓依然清晰可见，因为背景的白色块都加密成同一个密文块、黑色块同理。用文字展开这个效果：

```text
同一张图片按 16 字节分块后：

明文块序列:  B1 B1 B1 B2 B3 B3 B3 B4 ...    B1 = 白色背景块（内容完全相同）
                                           B3 = 黑色腹部块（内容完全相同）
ECB 密文:    E1 E1 E1 E2 E3 E3 E3 E4 ...    相同明文块 → 相同密文块，图像轮廓原样保留
GCM 密文:    x7 Qd 9F Zm Ta 8k P2 Wv ...    计数器逐块变化，看不出任何结构
```

可运行的验证思路（几十行 Java 就能复现这张经典图）：

```java
// 1) 找一张 24 位色深的 BMP（无损、无压缩，才能逐字节对应）；
// 2) 跳过 54 字节文件头，把像素数据按 16 字节一组：
//    ECB 组：Cipher.getInstance("AES/ECB/NoPadding") 逐块加密后写回；
//    GCM 对照组：整体一次 AES-GCM 加密再按原布局写回；
// 3) 用图片查看器打开两个输出文件：ECB 版能看到企鹅轮廓，GCM 版是均匀噪声。
```

**边界与代价**：有一个技术性例外要交代——ECB 在「明文本身就是单个 128-bit 随机块」时是安全的，AES Key Wrap（RFC 3394）等封装格式内部正是这样用块运算的。所以严格说 ECB 不是「算法有毒」，而是「对结构化数据有毒」。但这个例外对业务开发者没有实用价值：业务数据从来不是单个随机块。

还有一个 Java 特有的连带坑：`Cipher.getInstance("AES")` 这种不写全模式/填充的调用，在 SunJCE 下默认落到 **`AES/ECB/PKCS5Padding`**——JDK 标准算法文档明确警告「不指定完整 transformation 时，provider 会使用默认的 mode 与 padding，可能不满足安全要求」。静态扫描里 `getInstance("AES")`、`getInstance("DES")` 都该直接拦下。

---

## 3. 字段加密与存储加密：手机号、身份证怎么落库

### 3.1 威胁模型先定，方案后定

**结论**：存储加密方案由「要防谁」决定——防拖库（整库文件被拷走）只要密文落盘；**防 DBA/SQL 注入查询明文**就必须在应用层加密，且密钥不落数据库。最常见的合规驱动是个人信息保护：手机号、身份证号、银行卡号按最小化原则加密存储，配合脱敏展示（`138****1234`）。

一条手机号字段的完整设计要点：

- **密文格式**：`keyID || nonce(12B) || ciphertext || tag(16B)`，Base64 后落库。keyID 在头部，为 9.2 的轮换做准备；
- **每字段独立上下文**：AAD 绑定 `表名/字段名/记录主键`，防止攻击者把 A 记录的密文搬到 B 记录的解密流程里（配合 2.1 的 AAD 机制）；
- **展示脱敏与加密存储分离**：列表页只出脱敏值，明细页才解密，解密操作记审计日志；
- **长度泄漏**：加密不隐藏长度，手机号长度固定时不是问题，但「密文长度本身敏感」的字段要考虑填充。

### 3.2 确定性加密与查询的矛盾：盲索引

**结论**：加密后的密文每次都不同（这正是 GCM 的安全性所在），`WHERE phone = ?` 直接失效。要按密文字段等值查询，工程答案不是「确定性加密密文」，而是**盲索引（blind index）**：另存一列 `HMAC-SHA-256(索引key, 归一化明文)` 的截断值，查询时对查询词做同样运算后比对。

```java
public static String blindIndex(String normalized, SecretKey indexKey) throws Exception {
    Mac mac = Mac.getInstance("HmacSHA256");
    mac.init(indexKey);                                   // 索引 key 必须与加密 key 独立（HKDF 派生，见 7.2）
    byte[] digest = mac.doFinal(normalized.getBytes(StandardCharsets.UTF_8));
    return HexFormat.of().formatHex(digest, 0, 8);        // 截断 64 bit 作索引列（JDK 17+ HexFormat）
}
```

设计要点：

- **归一化先行**：`+86`、空格、连字符、大小写全部规则化后再算 HMAC，否则同一个手机号会得到不同索引；
- **为什么用 HMAC 而不是裸哈希**：裸 SHA-256(手机号) 的候选空间只有 10^11，攻击者拖库后可全量暴力重算还原；HMAC 有密钥，离线暴力不可行；
- **截断 64 bit 足够**：2.5 亿条记录下生日碰撞概率约 0.2%（n²/2^65），索引列只需 char(16)，既省空间也避免「索引列本身成为全量指纹」；
- **泄露边界要明说**：盲索引是确定性映射，它泄露**等值关系**——攻击者知道哪些记录是同一个手机号、并能通过频率统计推测（「出现 10 万次的那个索引值大概率是同一人的手机号」）。所以盲索引列应与密文列同等级别保护，不可对外暴露。

**边界与代价**：盲索引只支持**等值查询**；范围查询（身份证前六位地区统计）要另建前缀索引列，每多一个查询维度就多一个泄露面——这是「可查询性」与「机密性」的根本矛盾，没有免费解，只有按业务逐个决策。

### 3.3 信封加密：DEK/KEK 分层与 KMS

**结论**：数据量大、密钥不能都塞进应用内存时，用**信封加密（envelope encryption）**：每条/每批数据用独立的**数据加密密钥（DEK）**加密，DEK 本身再用**密钥加密密钥（KEK）**加密后与数据一起存储，KEK 永远留在 KMS 里不出门。云上 KMS（AWS KMS、阿里云 KMS）与 Vault 都内置这套模型。

```text
写入：应用 ──① GenerateDataKey──▶ KMS（持有 KEK，永不导出 KEK）
           ◀─② 明文 DEK + 密文 DEK──
      应用用明文 DEK 走 AES-GCM 加密数据
      存储：密文 DEK || nonce || ciphertext || tag

读取：应用取密文 DEK ──③ Decrypt──▶ KMS ──④ 返回明文 DEK──▶ 解密数据
      （明文 DEK 可按需缓存，KMS 调用有配额与延迟成本）
```

分层带来的三个能力：

| 能力 | 机制 |
| --- | --- |
| 逐对象粒度 | 每个对象独立 DEK：单个 DEK 泄露只影响一条/一批数据 |
| 密钥不落应用盘 | KEK 在 KMS/HSM 内，应用侧拿到的只是「能解一次」的 DEK |
| 审计与撤销 | 每次 Decrypt 走 KMS 审计日志；吊销 KEK 后全部数据立即不可解，无需重刷数据 |

**边界与代价**：KMS 调用有延迟与配额（AWS KMS 默认数千 QPS 量级），高频路径要么缓存明文 DEK（权衡内存暴露面），要么批量数据共享 DEK（权衡泄露影响面）。DEK 本身也是密钥，缓存时的生命周期管理（过期、换出）同样要按第 9 章的原则做。

### 3.4 TDE 与字段级加密的取舍

**结论**：数据库层透明加密（TDE）防「介质被整卷拷走」，字段级应用层加密防「能查库的人」。两者解决不同威胁，合规要求高时是叠加关系而不是二选一。

| 维度 | TDE（MySQL/Oracle/SQL Server 静态加密） | 应用层字段加密 |
| --- | --- | --- |
| 侵入性 | 零（对 SQL 完全透明） | 业务代码/中间层改造 |
| 防拖库（备份/磁盘被拷） | **有效**：落盘即密文 | 有效 |
| 防 DBA `SELECT *` | **无效**：数据库执行时自动解密，内存与结果集都是明文 | **有效**：DBA 只见密文 |
| 防 SQL 注入拖数据 | 无效（查询返回明文） | 有效（注入拿到密文） |
| 查询能力 | 完整保留 | 失效，需盲索引（3.2） |
| 密钥管理 | 数据库自身 master key 体系，通常对接 KMS | 应用 + KMS（信封加密） |

**边界与代价**：TDE 的密钥在数据库进程内，能连上库的人就能拿到明文——所以「等保/个保要求加密存储」时，只开 TDE 往往不满足「防止内部人员读取」这条；反过来只有字段加密、不开 TDE，备份磁带和磁盘镜像里如果存在 WAL/临时文件，仍是明文侧漏点。2026 年的常见组合是：TDE 管介质 + 字段加密管高敏感列 + 脱敏管展示。

---

## 4. 非对称加密：RSA-OAEP 与混合加密

### 4.1 RSA-OAEP vs PKCS#1 v1.5：后者的弃用是定案

**结论**：RSA 加密必须带填充，2026 年唯一的新代码选项是 **RSA-OAEP**（RFC 8017）；**RSAES-PKCS1-v1_5 加密已被 NIST 正式禁止**——SP 800-131A Rev 2 规定其自 2023 年 12 月 31 日起对联邦系统不再允许（disallowed），RFC 8017 也只把它标为「兼容旧系统保留」。签名侧的 RSASSA-PKCS1-v1_5 尚未被全面禁用（FIPS 186-5 保留用于验证既有签名），但新实现应使用 RSASSA-PSS。

**机制**：PKCS#1 v1.5 加密的填充格式存在结构性缺陷——解密端对「padding 是否合法」的反应可以被探测。Bleichenbacher 1998 年证明：把解密端当 oracle（合法/非法 padding 返回不同错误），约 2^20 次探测即可解出任意密文（对 1024 位模数，「百万消息攻击」得名于此；Bardou 等人的后续优化变体可将中位数降到数万次量级）；2017 年的 ROBOT 复测发现大量主流实现（TLS 栈、VPN、智能卡）至今仍可被同类 oracle 区分。OAEP 的填充经过可证明安全性（IND-CCA2）设计，没有这类可探测的合法/非法二元结构。

Java 侧两个高频坑：

```java
// ❌ 坑一：不写 padding，SunJCE 默认落到 RSA/ECB/PKCS1Padding（v1.5！）
Cipher c = Cipher.getInstance("RSA");

// ❌ 坑二：写了这个名字，SunJCE 只把"标签摘要"设为 SHA-256，MGF1 仍是 SHA-1，
//    与 OpenSSL/WebCrypto/.NET 的 OaepSHA256（两者都是 SHA-256）不互通，
//    解密侧报 BadPaddingException，排查极其隐蔽
Cipher c = Cipher.getInstance("RSA/ECB/OAEPWithSHA-256AndMGF1Padding");

// ✅ 正确：显式参数，加密/解密两侧传同一个 spec
OAEPParameterSpec spec = new OAEPParameterSpec(
        "SHA-256", "MGF1", MGF1ParameterSpec.SHA256, PSource.PSpecified.DEFAULT);
Cipher c = Cipher.getInstance("RSA/ECB/OAEPPadding");
c.init(Cipher.ENCRYPT_MODE, publicKey, spec);
```

坑二的根源是 OAEP 有两个摘要参数（标签摘要 + MGF1 摘要），transformation 字符串只能表达一个，另一个被 provider 填了默认 SHA-1。**必须显式传 `OAEPParameterSpec`**，两侧一致，才能与 JVM 外的实现互通。

### 4.2 混合加密：非对称只传密钥，数据走对称

**结论**：非对称加密**从不直接加密业务数据**，只加密「一把随机会话密钥」——这是混合加密（hybrid encryption）的固定套路，TLS、PGP、JWE、信封加密全是这个结构。原因有二：性能差四到五个数量级（见 [HTTPS 与 TLS](../network/https-and-tls.md) 2.4 的数量级账），以及**单块容量硬限制**——RSA 密文上限是模数长度，OAEP-SHA256 下 2048 位模数只能装 190 字节明文（256 - 2×32 - 2）。

```java
// 混合加密骨架：数据走 AES-256-GCM，密钥走 RSA-OAEP
KeyGenerator kg = KeyGenerator.getInstance("AES");
kg.init(256);
SecretKey dek = kg.generateKey();                       // 每条消息一把随机 DEK

byte[] iv = new byte[12];
SecureRandom.getInstanceStrong().nextBytes(iv);         // 或应用级 SecureRandom 单例，见第 8 章
Cipher aes = Cipher.getInstance("AES/GCM/NoPadding");
aes.init(Cipher.ENCRYPT_MODE, dek, new GCMParameterSpec(128, iv));
byte[] body = aes.doFinal(plaintext);

Cipher rsa = Cipher.getInstance("RSA/ECB/OAEPPadding");
rsa.init(Cipher.ENCRYPT_MODE, publicKey, OAEP_SHA256_SPEC);   // 4.1 的显式 spec
byte[] wrappedKey = rsa.doFinal(dek.getEncoded());

// 存储/传输：wrappedKey || iv || body；解密侧先 RSA 解出 DEK，再走 GCM
```

**边界与代价**：这个结构本质上是「一对象一 DEK 的信封加密」，只是 KEK 换成了对方的 RSA 公钥。它防被动窃听；要防「公钥被调包」，还需对公钥本身做认证（证书/预共享指纹），那又是 PKI 的职责（TLS 的证书链体系，见 [HTTPS 与 TLS](../network/https-and-tls.md) 第 3 章）。

### 4.3 RSA/ECC 密钥长度的 2026 口径

**结论**：按 NIST SP 800-57 Part 1 Rev 5 的安全强度对照表，**RSA-2048 是下限（112 位强度，可用至 2030 年），RSA-3072 是 128 位强度的推荐值；ECC 同等强度只需 RSA 密钥长度的约 1/12**。

| 安全强度 | 对称密钥 | RSA 模数 | ECC 曲线 | 哈希（抗碰撞） |
| --- | --- | --- | --- | --- |
| 112 位 | 3TDEA（历史） | 2048 | P-224 | SHA-224 |
| **128 位** | AES-128 | **3072** | **P-256** | SHA-256 |
| 192 位 | AES-192 | 7680 | P-384 | SHA-384 |
| 256 位 | AES-256 | 15360 | P-521 | SHA-512 |

时间线口径：NIST 政策是 2030 年前最低 112 位强度、2031 年起提高到 128 位（SP 800-131A Rev 3 草案延续该计划）。因此 RSA-2048 合法但进入「迁移窗口」，新签发的长期密钥（证书、代码签名根）直接用 RSA-3072 或 P-256/Ed25519 更稳妥；已有的 2048 位密钥不必恐慌轮换，但新系统不要新开 2048。

### 4.4 后量子迁移：一句话定位

**结论**：RSA 与 ECC（包括 P-256、Ed25519）都会被大规模量子计算机上的 Shor 算法多项式时间攻破；NIST IR 8547（草案）给出了时间表——**2030 年后 112 位强度的经典算法弃用、2035 年后全面禁止**。「先收集、后解密」（harvest now, decrypt later）使**长生命周期机密现在就要考虑迁移**。传输侧已先行：TLS 的 X25519MLKEM768 混合密钥交换 2026 年已是浏览器默认（详见 [HTTPS 与 TLS](../network/https-and-tls.md) 2.6）；应用层对应的攻击面是「RSA-OAEP 包着的 DEK」——用 ML-KEM 封装密钥的方案（FIPS 203）与混合方案正在进入各语言生态（JDK 24 已内置 ML-KEM 实现，JEP 496）。当前阶段的合理动作：做算法资产盘点（哪些地方用了 RSA/ECC、数据生命周期多长），而不是仓促全量替换。

---

## 5. 数字签名：签名、MAC、哈希的三分与选型

### 5.1 三分表：密钥类型决定能力边界

**结论**：哈希、MAC、签名经常被混为一谈，区分的锚点是**密钥类型**：无密钥 → 只能防意外篡改；对称密钥 → 防第三方篡改但双方都能伪造；非对称密钥 → 才有防抵赖。

| 维度 | 哈希 | MAC（HMAC-SHA-256） | 数字签名 |
| --- | --- | --- | --- |
| 密钥 | 无 | 对称密钥，收发双方共享 | 非对称：私钥签名、公钥验证 |
| 谁能验证 | 任何人 | 持有同一密钥的人 | 任何人（公钥可公开分发） |
| 防第三方篡改 | 否（篡改者可重算哈希） | 是 | 是 |
| 防抵赖 | 否 | 否（接收方也能生成同样的 MAC） | **是**（第三方可凭公钥仲裁） |
| 典型场景 | 下载校验、内容寻址 | TLS 记录、JWT HS256、接口防篡改 | 证书、JWS RS256/ES256、合同签署 |

推论值得记住：**「用 MAC 实现的防篡改，一旦能拿到 MAC key 的人成为嫌疑人，MAC 就失去仲裁能力」**——平台自己既能生成用户数据的 MAC，就永远无法向第三方证明「这条数据是用户签的」。需要不可抵赖的场景（电子合同、支付指令）必须用非对称签名。

### 5.2 ECDSA P-256 vs Ed25519 vs RSA-PSS

**结论**：新系统优先 **Ed25519**（实现简单、恒定时间友好、签名 64 字节固定）；需要与公共 PKI/老生态兼容用 **ECDSA P-256**；需要最大化兼容老客户端或合规指定时用 **RSA-PSS**（TLS 1.3 的 RSA 握手签名强制 PSS）。

| 维度 | ECDSA P-256 | Ed25519（RFC 8032） | RSA-PSS（RFC 8017） |
| --- | --- | --- | --- |
| 公钥/签名大小 | 64B / 64~72B（DER） | 32B / 64B | 模数长（256B/2048） / 256B |
| 安全强度 | 128 位 | ~128 位 | 112 位（2048）/ 128 位（3072） |
| 签名速度 | 快 | **极快** | 慢 |
| 验证速度 | 中 | 中 | **极快**（小公钥指数） |
| 实现风险 | **随机 k 致命**（见下） | 确定性构造，无 k 问题 | 填充参数错配（同 4.1 类坑） |
| JDK 支持 | 长期支持（SunEC） | **JDK 15 起**（EdDSA/Ed25519/Ed448） | **JDK 11 起**（SunRsaSign `RSASSA-PSS`） |
| 生态位 | 公共 CA 证书、HSM 广泛支持 | SSH、内部系统、新协议 | TLS 1.3 RSA 路径、老硬件兼容 |

ECDSA 的随机数陷阱值得单独讲：每次 ECDSA 签名使用的一次性随机数 k 若重复或可预测，**私钥可直接从两条签名算出**（不依赖高级数学）。真实事故包括 2013 年 Android Bitcoin 钱包的 SecureRandom 缺陷导致私钥批量失窃。防御是使用 RFC 6979 确定性 k（由私钥与消息派生，消除随机数依赖）——Ed25519 内置了同思路的确定性构造，这也是它「实现风险低」的实质。

```java
// 三种签名在 JCA 下的写法对比
Signature es = Signature.getInstance("SHA256withECDSA");   // ECDSA P-256
Signature ed = Signature.getInstance("Ed25519");           // JDK 15+，无需指定哈希
Signature ps = Signature.getInstance("RSASSA-PSS");        // JDK 11+，必须显式参数
ps.setParameter(new PSSParameterSpec("SHA-256", "MGF1",
        MGF1ParameterSpec.SHA256, 32, PSSParameterSpec.TRAILER_FIELD_BC));
```

### 5.3 签名内容必须绑定上下文：防跨协议重放

**结论**：**只签「裸消息」是错的**。签名必须覆盖结构化上下文——算法标识、用途域、密钥 ID、时间戳、受众——否则同一私钥在协议 A 下对某内容签的名，可以被搬到协议 B 下当有效签名使用。

**机制**：签名验证的本质是「对这串字节验签」，签名本身不携带「我为什么签」的信息。若两个协议用同一把私钥、且签名内容恰好相同（甚至只是哈希相同），签名就可以跨协议搬移——受害者场景包括：支付确认签名被搬到提现接口、协议升级后旧签名对新协议仍然合法。正确的签名输入是**带域分隔的结构化串**：

```java
// 把上下文编码进签名内容：域 || 算法 || 密钥ID || 时间戳 || 受众 || 动作 || payload哈希
String context = String.join("\u0000",
        "pay-gateway/v2",                        // 协议/用途域：签名只在它声明的域内有效
        "Ed25519",                               // 算法标识：防降级/换算法重放
        keyId,                                   // 密钥版本：配合轮换
        String.valueOf(System.currentTimeMillis()),
        audience,                                // 受众：签给谁
        action,                                  // 具体动作
        hexSha256(payload));
```

三个补充口径：

- **算法混淆攻击**：验证端信任签名者自报的 `alg` 字段是历史反复踩坑的位置（JWT `alg: none` 与 RS256/HS256 混淆是最著名案例，细节归 [JWT 深度解析](jwt-deep-dive.md)）。应用侧的正确姿势是**验证端硬编码允许的算法白名单**，不信头部；协议标准化层面也在跟进——RFC 9864（2025）为 JOSE/COSE 引入「完全指定算法」标识（如 `Ed25519`、`ESP256`）取代多态算法名，动机正是消除这种歧义；
- **Ed25519 的 context 机制**：RFC 8032 原生支持 `Ed25519ctx/Ed25519ph` 模式，JDK 里通过 `EdDSAParameterSpec(true, context)` 使用，这是把上下文绑定下沉到算法层的正例；
- **时间戳与受众**解决的是「签名重放窗口」：签名合法但过期/签错对象，由验证端强制校验。

**边界与代价**：上下文绑定让签名内容变长、签名前后需要规范化编码（JSON 序列化差异是重放误判的常见来源），协议设计要固定序列化规则。JWS/JWT 的签名实践（header/claims 如何承载这些字段）完整展开在 [JWT 深度解析](jwt-deep-dive.md)；API 网关级的签名协议设计（哪些 header 参与签名、时间窗与 nonce 防重放）归 [API 安全设计](api-security-design.md)，本文只立「签名内容必须含上下文」这条原则。

### 5.4 与会话/授权体系的关系定位

签名与 MAC 是会话与授权协议的底层构件：会话 Cookie 的完整性靠 MAC 或服务端签名（见 [认证基础与 Session](auth-basics-and-session.md)），令牌的签名验证是 JWT 核心议题（[JWT 深度解析](jwt-deep-dive.md)），OAuth2/OIDC 的 client secret、ID Token 验签（[OAuth2 与 OIDC](oauth2-and-oidc.md)）、SAML 断言签名（[SSO 与身份联邦](sso-and-identity-federation.md)）都是本章原则的具体化。本文不重复协议层内容。

---

## 6. 哈希的使用边界：哪里能用，哪里是误用

### 6.1 哈希的合法用途清单

**结论**：无密钥哈希（SHA-256 等）的价值在「指纹」，不在「保护」。它的每个用途都对应一种明确的攻击假设。

| 用途 | 安全依赖 | 适用算法 | 备注 |
| --- | --- | --- | --- |
| 文件完整性校验 | 抗碰撞 | SHA-256 | 配合签名使用才防恶意篡改 |
| 内容寻址/去重（Git、CAS） | 抗碰撞 | SHA-256 | 拖库者可构造碰撞攻击去重缓存，Git 已提供 SHA-256 仓库格式 |
| 缓存 key、数据指纹 | 无需密码学强度 | 任意 | 非安全场景 |
| MAC/KDF 的内部构件 | PRF 假设 | SHA-256 | 经 HMAC/HKDF 包装后使用 |
| 密码存储 | 慢 + 盐 | argon2/bcrypt | **归 [密码与凭据存储](password-and-credential-storage.md)，本文只划边界：普通哈希（哪怕加盐）存密码是错的，暴力枚举成本太低** |

### 6.2 MD5/SHA-1 碰撞现状：从理论到武器化

**结论**：MD5 与 SHA-1 的**碰撞攻击已经是现实攻击**，两者都不能再用于任何「对手可以影响输入」的场景——签名、证书、校验码、内容寻址全部在内。

| 事件 | 时间 | 事实 |
| --- | --- | --- |
| MD5 理论碰撞 | 2004 | 王小云团队公布 MD5 碰撞构造 |
| MD5 chosen-prefix 实用化 | 2009 | 成本降到可接受，可伪造证书 |
| **Flame 蠕虫** | 2012 | 真实武器化：利用 MD5 chosen-prefix 碰撞伪造微软代码签名证书 |
| **SHAttered** | 2017-02-23 | CWI + Google 公布 SHA-1 首个实用碰撞：约 2^63.1 次压缩（6500 CPU 年 + 110 GPU 年），两份**内容不同的 PDF 哈希完全相同**，签名可互换 |
| SHA-1 is a Shambles | 2020 | chosen-prefix 碰撞成本降到约 4.5 万美元，实现 PGP 身份伪造（GnuPG CVE-2019-14855） |

SHAttered 的威胁模型值得说清：碰撞攻击要求攻击者**同时控制两份文档**——先让受害方对无害文档签名（哈希与恶意文档相同），再用恶意文档替换。电子合同、审批流恰好就是这个模型。时间线口径：NIST 2011 年弃用 SHA-1 签名、2014 年起禁止其用于签名生成，并已宣布 2030 年底起全面退役（FIPS 180-5 移除）；公网证书生态 2017 年后已全面拒绝 SHA-1。今天仍散落的 SHA-1 使用（老 Git 仓库、HSM 固件、旧协议协商）属于存量迁移议题，**任何新代码不允许出现 MD5 与 SHA-1**。

**边界与代价**：区分两个概念——碰撞（找到任意两串同哈希）已被攻破；第二原像（给定文档找另一份同哈希）对 SHA-1 仍未被实用攻破。所以「用 SHA-1 校验我自己生成的固定文件」在纯第二原像意义下仍勉强成立，但这个「勉强」依赖使用方式永远不滑向碰撞模型，工程上直接按「不可用」处理更便宜。

### 6.3 为什么「哈希+拼接盐」当 MAC 用是错的

**结论**：`SHA-256(key || message)` 不是 MAC。Merkle–Damgård 结构（MD5/SHA-1/SHA-256 共用）存在**长度扩展攻击**：已知 `H(key || m)` 与 key 的长度，无需知道 key，就能构造出 `H(key || m || 追加内容)` 的合法哈希——攻击者可以给已签名的请求追加参数，验证端照单全收。

**机制**：Merkle–Damgård 哈希的内部状态即输出：算完 `key||m` 后的链状态就是哈希值本身，把它当初始状态继续吃 `||padding||追加数据`，就得到合法的「带 key 追加内容」的哈希。后缀拼接（`SHA-256(m || key)`）躲开长度扩展，但引入另一类重组攻击，同样不达标。

**正确答案只有一个：HMAC**（RFC 2104）：

```text
HMAC(K, m) = H((K ⊕ opad) || H((K ⊕ ipad) || m))
```

双层结构使内部状态永远不对外暴露，长度扩展无从下手；RFC 2104 证明了它在 PRF 假设下的安全性。工程口径：**任何「带密钥的哈希」需求，一律 `Mac.getInstance("HmacSHA256")`**，不要手写前缀/后缀拼接——TLS 的 Finished、HKDF、JWT HS256 全部构建在 HMAC 上，这也是它「经过全世界验证」的含义。SHA-3（Keccak，海绵结构）本身不存在长度扩展问题，但那不是用拼接的理由，HMAC 的接口与生态统一性仍是默认。

---

## 7. KDF：密码 KDF 与密钥派生 KDF 是两条线

### 7.1 「KDF」一词的两义：先分线再谈选型

**结论**：面试与设计评审中最常见的混淆是把两类 KDF 当一类。「KDF」有两个几乎相反的设计目标：

| 维度 | 密码 KDF（口令 → 密钥） | 密钥派生 KDF（秘密 → 多路密钥） |
| --- | --- | --- |
| 输入 | 低熵的人类密码 | 高熵的共享秘密/主密钥 |
| 设计目标 | **慢**：拖慢离线暴力枚举 | **快**：纳秒/微秒级，不拖累性能 |
| 典型算法 | argon2id、bcrypt、scrypt、PBKDF2 | HKDF（RFC 5869）、TLS 1.3 key schedule |
| 标准依据 | RFC 9106 等 | RFC 5869 |
| 本文归属 | **归 [密码与凭据存储](password-and-credential-storage.md)** | 本章 7.2~7.3 |

判断口径一句话：**输入是人设的密码 → 慢 KDF；输入是密钥材料（ECDH 结果、KMS 发的 DEK、主密钥）→ HKDF**。用 HKDF 处理密码等于没有慢哈希保护；用 argon2 派生运行时密钥等于把性能拖垮且没有必要。

### 7.2 HKDF：什么时候需要、参数怎么给

**结论**：需要 HKDF 的信号是——**你手上有一份高熵秘密，却要用它做不止一件事**：既当 AES key 又当 MAC key、还要派生盲索引 key、还要按版本轮换。直接把同一串字节当多把 key 用，跨用途关联会成为攻击面（TLS 1.3 用 HKDF 生成一整条 key schedule 正是这个原因）；HKDF 从一份秘密确定性派生出彼此独立的密钥组。

**机制**（RFC 5869，extract-then-expand 两段式）：

```text
① HKDF-Extract(salt, IKM) → PRK
   PRK = HMAC-Hash(salt, IKM)
   作用：把「可能分散/非均匀」的熵集中成一段固定长度的强伪随机密钥

② HKDF-Expand(PRK, info, L) → OKM
   T(1) = HMAC(PRK, info || 0x01)
   T(i) = HMAC(PRK, T(i-1) || info || 0x0i)     输出取前 L 字节
   作用：从 PRK 确定性扩展出任意长度的输出，info 绑定用途上下文
```

两个参数的语义直接决定安全性：

- **salt**：非机密、可重用，但应**独立于 IKM**（最好随机）。RFC 原话：「salt 的使用显著增强 HKDF 强度，保证哈希函数在不同用途间的独立性」；拿不到 salt 时退化为 HashLen 个零字节——能工作但丧失「源独立提取」，应尽量提供；
- **info**：把派生出的密钥**绑定到用途与上下文**——`"app/order-field-encrypt/v1"`、`"mac-key"`、`"blind-index/v2"`。它是防「同一份秘密派生的两把 key 被互换使用」的唯一手段。RFC 还明确要求 **info 应（should）独立于 IKM**，且「把 info 加进 Extract 阶段」是不被建议的做法。

**什么时候不需要**：RFC 5869 自己写了边界——如果 IKM 已经是「密码学意义上足够强的密钥」（例如 KMS 生成的 32 字节随机 DEK）且**只用于单一用途**，可以跳过 Extract 直接用；强行套 HKDF 不增加安全性，只增加复杂度。需要 Expand 的情形（一变多、绑上下文）才是 HKDF 的主场。

### 7.3 Java 实践：JDK 25 标准 API 与旧版本手写

JDK 24 以 JEP 478 预览、**JDK 25 由 JEP 510 转正**了标准 KDF API，内置 HKDF-SHA256/SHA384/SHA512（SunJCE）：

```java
// JDK 25+（javax.crypto.KDF，JEP 510）
KDF hkdf = KDF.getInstance("HKDF-SHA256");
SecretKey encKey = hkdf.deriveKey("AES",
        HKDFParameterSpec.ofExtract()
                .addIKM(rootSecret)                       // 主密钥/共享秘密
                .addSalt(salt)                            // 非机密随机盐
                .thenExpand("app/order-field/v1".getBytes(StandardCharsets.UTF_8), 32));
```

JDK 25 之前需要用 `Mac` 手工实现 Extract/Expand（Bouncy Castle 也提供 HKDFBytesGenerator）。手写版的骨架正好用来理解协议本身：

```java
// 手写 HKDF（JDK < 25）：Extract 与 Expand 各两行，但参数语义不能错
Mac mac = Mac.getInstance("HmacSHA256");

mac.init(new SecretKeySpec(salt, "HmacSHA256"));          // Extract：salt 当 HMAC key
byte[] prk = mac.doFinal(ikm);                            //   IKM 当 HMAC 输入（RFC 特别注明）

mac.init(new SecretKeySpec(prk, "HmacSHA256"));           // Expand：PRK 当 key
byte[] okm = mac.doFinal(join(info, (byte) 0x01));        //   info || 计数器当输入
```

**边界与代价**：HKDF 的安全上限受限于 IKM 的熵——RFC 原话「Extract 能集中已有熵，不能放大熵」。输入是 ECDH 共享秘密这类非均匀材料时，Extract 步骤**不可跳过**（直接拿 g^xy 当 AES key 是协议设计错误）；输入是低熵密码时，HKDF 无论如何都救不了，回到慢 KDF。

**实践模板**：生产代码里「主密钥 → 按用途派生」的固定套路是 `HKDF(root, salt, info="用途/字段/版本")`，每个用途一条派生路径：加密 key、MAC key、盲索引 key 各自独立，轮换时把版本写进 info（`.../v2`），旧版本密钥自然保留（配合 9.2 的 keyID 双读）。

---

## 8. 随机数：SecureRandom 的正确姿势与熵源坑

### 8.1 随机数质量是密码学安全的隐形地基

**结论**：密码学场景的所有随机来源必须是 **CSPRNG**（密码学安全伪随机数生成器），Java 里就是 `java.security.SecureRandom`。`Math.random()`（底层是 `java.util.Random`，48-bit 种子的线性同余）与「时间戳」产出的序列**完全可预测**——观察到少量输出即可推算后续全部输出。

随机数质量事故的三种典型形态，后果各不相同：

| 场景 | 可预测的量 | 后果 |
| --- | --- | --- |
| GCM nonce 用时间戳/计数可预测 | 可预测 → 可诱导/等待重用 | 2.2 的 nonce 重用灾难 |
| ECDSA 签名 k 可预测/重复 | 私钥直接恢复（5.2） | Bitcoin 钱包 2013 年真实失窃事件 |
| 会话 token/重置链接可预测 | 冒充任意用户 | 「忘记密码」链接可猜 → 账户接管 |

```java
// ❌ 全部不合格
int nonce = (int) (System.currentTimeMillis() % 1_000_000); // 时间戳可预测
new Random(seed).nextBytes(buf);                            // Random 非 CSPRNG
Math.random();                                              // 委托给 java.util.Random

// ✅ 合格
byte[] buf = new byte[32];
SECURE_RANDOM.nextBytes(buf);   // SecureRandom 单例复用（线程安全），不要每次 new
```

补充两个 API 口径：`UUID.randomUUID()` 底层就是 SecureRandom，可作为 token 来源之一；**基于时间戳的 UUID v1 不能用于安全 token**。token 的长度口径：会话标识、API key 至少 128 bit 熵（OWASP 会话管理基线）。

### 8.2 各类「随机参数」的要求速查

**结论**：nonce、IV、salt、ECDSA k 对随机性的要求**各不相同**，混为一谈是常见错误。

| 参数 | 要求 | 长度口径 | 备注 |
| --- | --- | --- | --- |
| GCM nonce | **唯一**（同一 key 下绝不重复） | 96 bit | 可随机（≤2^32 次/key）或计数器（2.2） |
| CBC IV | **不可预测** | 16 字节 | 随机即可，不必全局唯一 |
| salt（哈希/HKDF） | **唯一**即可，无需保密 | ≥128 bit | 非机密，可与密文一起存储 |
| ECDSA k | 唯一 + 保密 + 不可预测 | 曲线长度 | 用 RFC 6979 确定性派生最稳 |
| 会话 token | 不可预测 | ≥128 bit 熵 | CSPRNG 生成 |

「唯一但可预测」与「不可预测」的差异是这里的精髓：GCM 的随机 nonce 只要撞不上就行（可预测但恰好不重复也能活）；CBC 的 IV 必须猜不到（攻击者可以**预测下一条 IV 后选择明文**做攻击）。

### 8.3 种子与熵源：低熵环境的坑

**结论**：CSPRNG 的安全性最终压在**种子熵**上。自设种子、虚拟机快照回滚、嵌入式低熵启动，都会让「算法正确」的随机数整体可预测。

三类真实坑：

- **自己 setSeed 降级**：给 SecureRandom 喂一个时间戳/固定串种子，等于把 CSPRNG 的熵顶死在种子的熵上。应用代码永远不要调用 `setSeed`；
- **虚拟机快照恢复**：实例从镜像/快照恢复后，若随机状态原样还原，两个「不同」实例产出相同随机序列（云厂商历史上发生过系统性事故）。云环境应依赖宿主机注入的熵与 DRBG 状态持久化；
- **低熵设备**：嵌入式/容器启动早期 `/dev/random` 未积累足够熵，读种子阻塞或产出弱种子。JDK 9 起提供的 **DRBG 实现**（NIST SP 800-90A，JEP 273）不依赖 OS 熵源细节、可配置强度与 reseeding，是这类环境的推荐默认；Linux 上默认的 NativePRNG 从 `/dev/urandom` 取熵，而 `SecureRandom.getInstanceStrong()` 在 Linux 上会绑到阻塞的 `/dev/random`（`NativePRNGBlocking`），服务端高并发下会成性能事故——常规服务直接用默认实例或显式 DRBG 即可。

**边界与代价**：SecureRandom 的实例创建与首次调用有初始化成本，应用级单例复用既省成本又保证状态连续；但多进程（如 fork 后的 worker）各自持有同一状态时要注意 fork 语义——某些实现 fork 后子进程状态与父进程相同，需要显式 reseed。

---

## 9. 密钥管理：生命周期、轮换与 KMS/Vault

### 9.1 生命周期五阶段：事故高发点在「分发」与「轮换」

**结论**：算法选型只决定「单次运算的安全性」，密钥管理决定「系统整体的安全性」。一个被硬编码在 Git 历史里的 AES-256 密钥，配合再正确的 GCM 也是零。NIST SP 800-57 把密钥生命周期切成五段，每段都有对应的高发失误：

| 阶段 | 关键动作 | 高发失误 |
| --- | --- | --- |
| 生成 | CSPRNG 生成、满足 SP 800-57 强度（128 位起步）、**一钥一用** | 同一把 key 又加密又签名又当 MAC key；RSA-1024 存量 |
| 分发 | 经 KMS/Vault/密钥注入进内存，**不进代码、镜像、配置中心明文** | 硬编码（见 9.4）；配置文件明文 + 备份系统同步外泄 |
| 使用 | 驻留内存最小化、可托管则托管 | 密钥打进日志/APM trace；byte[] 用后不清理 |
| 轮换 | 版本化 + 双读（9.2） | 密文不带 keyID，轮换即全量解不开 |
| 销毁 | KMS 侧禁用/删除、备份与灾备同步销毁 | 只删主库不删备份；「删了提交」但 Git 历史还在 |

### 9.2 版本化密钥与轮换双读：不停服轮换的标准姿势

**结论**：轮换的前提是**密文自带密钥版本（keyID）**。没有 keyID 的加密方案在第一次轮换时就会变成「全量数据不可解」，这是存储加密设计里最先要定下来的字段。

```text
密文格式：[keyID=v2][nonce||ciphertext||tag]

轮换流程（不停服）：
① v2 密钥上线 → ② 所有新写入用 v2（读旧数据仍按 keyID 选 v1 解）
                → ③ 后台任务重加密：v1 密文解密 → 用 v2 重加密（限速、幂等）
                → ④ v1 转「仅解密」状态，观察无 v1 读取
                → ⑤ v1 在 KMS 中禁用 → ⑥ 到期删除
```

三个工程细节决定轮换成败：

- **keyID 的形态**：`v2`、UUID 或 `key-2026-11` 皆可，关键是它必须是**密文的一部分**（不是独立配置），否则「配置与数据的版本对齐」会成为新的故障面；
- **盲索引 key 不轻易轮换**：MAC key 一换，整列索引作废、必须全量重建（3.2）。所以派生时就把「索引 key」设计成长期 key，或轮换时双列过渡（新旧索引列并存、查询双查、后台重建后切换）；
- **GCM 用量限额也是轮换触发器**：随机 96-bit nonce 方案下单 key ≤ 2^32 次加密（2.2），高频写入系统要把用量计数接进监控，先于风险触发轮换。

### 9.3 KMS/Vault 的定位：不落盘、可审计、可吊销

**结论**：KMS（云厂商托管：AWS KMS、阿里云 KMS）与 Vault（HashiCorp 等）解决的是同一个问题——**让密钥的生命周期与应用代码的生命周期解耦**。定位三句话：根密钥（KEK）永不导出；每一次加解密可审计；吊销 KEK 即等于「立即冻结全部数据」，无需重刷存储。

| 能力 | 自管密钥（应用内存持有） | KMS/Vault 托管 |
| --- | --- | --- |
| 密钥与代码解耦 | 否（发版即分发） | 是（运行时取用） |
| 审计 | 无原生能力 | 每次调用留痕（谁、何时、对哪条 key） |
| 紧急吊销 | 全量换 key + 重加密 | 禁用/删除 KEK 即刻生效 |
| 合规（FIPS、BYOK） | 自证 | 平台背书；BYOK 支持自带根密钥导入 |
| 代价 | 无外部依赖 | 每次调用有延迟/配额（3.3 的信封加密就是为摊薄它） |

选型口径：云上业务默认用云 KMS（信封加密，3.3）；多私有云/本地化部署用 Vault（其 transit 引擎提供「加密即服务」，密钥同样不出 Vault）；两者都不适用的高敏感场景才考虑 HSM。**无论哪家，「应用启动时从环境变量读一个 master key」都只是及格线**——它比硬编码好，但备份、审计、吊销全部缺失。

### 9.4 硬编码密钥的治理

**结论**：硬编码密钥（源码、配置文件、Docker 镜像层、前端 bundle）是渗透测试报告的常驻项目，治理靠「扫描拦住新增 + 轮换收拾存量」两条腿。**删除提交不能挽回泄露**——Git 历史与镜像层里它还在，唯一有效的响应是轮换。

工程清单：

- 扫描：gitleaks / trufflehog 挂 pre-commit 与 CI，规则覆盖 AWS key、JWT secret、`-----BEGIN PRIVATE KEY-----`、高熵字符串；
- 存量盘点：扫 Git 全历史（不只是 HEAD）、镜像层、制品库、工单附件与聊天记录导出；
- 防复发：密钥只经密管系统注入运行时（KMS/Vault/Secret Manager），配置文件里只留引用（ARN/keyID），代码评审把「出现 base64 高熵串」列为红旗；
- 泄露响应预案：轮换流程（9.2）平时演练，事故时才有执行力。

### 9.5 JWK：密钥的 JSON 表示与轮换分发

**结论**：跨服务分发/轮换公钥时，事实标准是 **JWK/JWKS**（RFC 7517）：用 JSON 描述密钥，`kid`（key ID）承载轮换语义。OIDC 的 JWKS 端点（`/.well-known/jwks.json`）就是这套机制的协议化——验签方按 token header 里的 `kid` 去端点取对应公钥，签名方轮换时新旧 `kid` 并存，实现零停机切换。

```json
{ "kty": "EC", "crv": "P-256", "x": "...", "y": "...",
  "use": "sig", "alg": "ES256", "kid": "2026-11" }
```

字段口径：`kty`（密钥类型 RSA/EC/oct）、`alg`（算法，配合 5.3 的白名单校验）、`use`（sig/enc，同一密钥不应混用签名与加密——对应 RFC 8017 对 RSA 密钥跨用途的风险警告）。`oct` 类型（对称密钥的 JSON 表示）意味着 JWKS 端点也可能泄密钥——对称密钥的 JWKS 只能走鉴权内网分发，公钥端点才可公开。JWT 侧的完整机制（header/claims 与 JWKS 协同）归 [JWT 深度解析](jwt-deep-dive.md)。

---

## 10. 前端与密钥的边界

**结论**：**打包进前端产物的任何密钥都不是秘密**。JS bundle、App 二进制里的密钥，对任何有耐心的人是明文（抓包、解包、CDN 缓存、devtools）；混淆只是提高阅读成本，不改变「密钥在不受信客户端上」这一事实。由此推出三条边界：

| 诉求 | 正确定位 | 常见误用 |
| --- | --- | --- |
| 防网络窃听/篡改 | TLS 的职责 | 「前端 AES 防抓包」——密钥就躺在同一个 bundle 里 |
| 防用户本人看数据 | **做不到**：数据最终要展示给用户 | 混淆/加壳当安全边界 |
| 防服务端看数据（E2EE） | 端到端协议：密钥只在端上生成与保管（Signal/MLS 一类，Web 端用 WebCrypto 非导出密钥） | 「服务端持有密钥的伪 E2EE」——服务端能解就不叫端到端 |
| 防内容复制/分发 | DRM/白盒加密（WBO）一句话定位：把密钥与解密逻辑混淆进运行时的商业方案，属于「提高破解成本」而非「消除破解」 | 认为 JS 混淆等效 DRM |

**端到端加密的代价**要一并交付，否则就是产品事故：服务端看不到明文 → **找回密码 ≠ 找回数据**（密钥丢失数据即永久丢失，除非引入密钥托管，而托管又削弱 E2EE 的意义）；内容合规扫描、搜索、反垃圾在服务端失效，需要端上执行或放弃；多端同步需要密钥分发协议（扫描二维码配对、恢复码）。Signal/WhatsApp/iMessage 是全套协议的样板；业务系统多数时候真实诉求只是「传输安全 + 存储加密」，不要为了 E2EE 的口号背上它的全部代价。

前端确有合法的密码学使用场景：WebCrypto 做本机随机生成密钥 + `IndexedDB` 存「设备绑定凭据」、passkey/WebAuthn 的公钥凭证、E2EE 的端侧密钥——共同特征是**私钥不出端**，服务端只接触公钥或密文。一旦发现「前端拿密钥、服务端也要密钥」，就回到第一条边界重新想。

---

## 11. 高频追问集

**Q1：base64 是加密吗？怎么一句话区分加密、编码、哈希？**
期望答案：不是。加密可逆但需密钥；编码无条件可逆、无密钥，只解决「字节变文本」的表示问题；哈希单向、定长、无密钥，解决完整性/指纹。base64「看起来乱」只是编码膨胀的视觉效果。补充一句「哈希无密钥，篡改者可重算，所以哈希不防恶意篡改、防恶意篡改靠 MAC/签名」是加分项。

**Q2：为什么默认选 AES-GCM 而不是 AES-CBC？**
期望答案：GCM 是 AEAD，一次调用同时给机密性与完整性，tag 验证失败即拒绝；CBC 只有机密性，配 MAC 还要选组合顺序，只有 Encrypt-then-MAC 可接受，且解密侧必须统一错误响应防 padding oracle。CBC 的新使用理由只剩兼容老系统。GCM 代价是 nonce 唯一性约束，必须设计生成策略。

**Q3：GCM nonce 重用到底会发生什么？怎么保证不重用？**
期望答案：同一 key 下重用 → CTR keystream 重复，两密文异或得明文异或（机密性崩）；GHASH 认证子密钥可被恢复，任意密文可伪造（完整性崩），Joux 2006 的结论。保证手段按场景选：随机 96-bit（单 key ≤ 2^32 次，SP 800-38D §8.3）、确定性计数器（无该限额但状态不能丢）、随机前缀+计数器（多副本友好）。Java 侧每次加密重新 `init`，不共享 Cipher 实例。

**Q4：什么时候用 HMAC，什么时候用数字签名？**
期望答案：双方共享密钥、只需要「没被第三方篡改」→ HMAC（快）；需要「第三方可仲裁、防抵赖」或验证方不持有密钥（公钥体系）→ 签名。MAC 的本质限制是收发双方都能伪造，出现纠纷无法定责。

**Q5：RSA 加密该用什么 padding？为什么 v1.5 被弃用？**
期望答案：RSA-OAEP（SHA-256 参数）。PKCS#1 v1.5 加密有 Bleichenbacher 填充 oracle（1998），ROBOT（2017）证明大量实现仍可探测；NIST SP 800-131A Rev 2 自 2023-12-31 起禁止用于联邦系统。Java 坑：`getInstance("RSA")` 默认落到 PKCS1Padding；`OAEPWithSHA-256AndMGF1Padding` 名义 SHA-256 但 MGF1 默认 SHA-1，与外部实现不互通——必须显式传 `OAEPParameterSpec`。

**Q6：RSA 怎么加密大文件？**
期望答案：不直接加密。混合加密：随机 AES-256 会话密钥走 GCM 加密数据，RSA-OAEP 只封装这把密钥。两个原因：性能差四五个数量级；RSA 单块容量受限（2048 位 + OAEP-SHA256 只装 190 字节明文）。TLS、PGP、JWE、信封加密都是这个结构。

**Q7：为什么需要 HKDF？直接把主密钥切成几段当子密钥不行吗？**
期望答案：切段的含义是「用途间共享同一段熵空间」，跨用途关联是攻击面，且总熵随段数稀释。HKDF 从同一秘密确定性派生彼此独立的密钥组，`info` 把用途绑定进派生过程（`app/order/v1`、`mac-key`），salt 提供源独立提取。RFC 5869 也写明边界：IKM 已是强密钥且单一用途时可以不用。

**Q8：SecureRandom 和 Random 的区别？种子可以自己设吗？**
期望答案：SecureRandom 是 CSPRNG，输出不可预测；Random 是 48-bit 种子的 LCG，观察少量输出即可推算全部后续。不要 setSeed——种子的熵封顶整体熵。熵源坑：VM 快照恢复后随机状态还原、容器早期低熵；JDK 9+ 的 DRBG 实现适合这类环境；`getInstanceStrong()` 在 Linux 绑 `/dev/random` 会阻塞，常规服务用默认实例。

**Q9：MD5/SHA-1 还能用在哪里？**
期望答案：安全场景一律不能。MD5 碰撞 2004 年实用化、2012 年 Flame 蠕虫真实武器化（伪造微软代码签名证书）；SHA-1 实用碰撞 2017 年 SHAttered（两份不同 PDF 同哈希，签名互换），2020 年 chosen-prefix 成本约 4.5 万美元；NIST 2014 年起禁其用于签名生成、2030 年底全面退役。非安全的缓存指纹场景无强制，但团队统一 SHA-256 更省心智。

**Q10：手机号加密存储后，怎么按手机号查用户？**
期望答案：盲索引。归一化（去 +86/空格）后算 `HMAC-SHA-256(索引key, 值)` 截断 64 bit 存索引列，查询时同运算比对。索引 key 与加密 key 独立（HKDF 派生）；必须用 HMAC 不能裸哈希（候选空间 10^11 可离线暴力）；泄露面是等值关系与频率统计。范围查询不支持，每加一个查询维度就多一个泄露面。

**Q11：密钥轮换怎么做到不停服？**
期望答案：密文头部带 keyID 是前提。新 key 上线后写入切新、读取按 keyID 选旧 key 解；后台限速重加密旧数据；旧 key 转「仅解密」→ 禁用 → 删除。盲索引 key 轮换 = 索引全量重建，需双列过渡。随机 nonce 方案下 2^32 次加密限额本身也是轮换触发器。

**Q12：前端加密有意义吗？**
期望答案：分诉求。防传输窃听是 TLS 的活，前端加密防不了（密钥在同个 bundle 里）；防用户本人看数据做不到；防服务端看数据要真端到端协议（密钥只在端上），代价是找回、合规扫描、多端同步全部要重新设计。打包进前端的密钥一律按公开处理。

**Q13：密钥为什么不该放配置文件？KMS 到底解决什么？**
期望答案：配置文件会随备份、镜像、制品库扩散，且无审计、无吊销。KMS 把 KEK 永久留在托管侧：应用拿的是 DEK（信封加密），每次使用留审计，禁用 KEK 即冻结全部数据。硬编码密钥泄露后唯一有效响应是轮换——删提交救不了 Git 历史与镜像层。

---

## 12. 参考资料

标准与 RFC（RFC 文本可在 https://www.rfc-editor.org/rfc/ 按编号查阅）：

- NIST SP 800-38D《Recommendation for Block Cipher Modes of Operation: GCM and GMAC》——IV 唯一性要求（§8）、2^32 调用上限（§8.3）、tag 长度口径
- NIST SP 800-57 Part 1 Rev 5《Recommendation for Key Management》——安全强度对照表（Table 2）
- NIST SP 800-131A Rev 2《Transitioning the Use of Cryptographic Algorithms and Key Lengths》——RSAES-PKCS1-v1_5 加密自 2023-12-31 起 disallowed；SHA-1 签名生成自 2014 年起 disallowed；Rev 3 草案提议 ECB 退役与 2031 年 128 位强度门槛
- NIST IR 8547（Initial Public Draft, 2024）——RSA/ECC 后量子迁移时间表（2030 弃用 / 2035 禁止）
- RFC 5116（AEAD 接口）、RFC 7539（ChaCha20-Poly1305）、RFC 8017（PKCS#1 v2.2：OAEP/PSS）、RFC 8032（EdDSA）、RFC 6979（确定性 ECDSA k）、RFC 2104（HMAC）、RFC 5869（HKDF）、RFC 7517（JWK）、RFC 3394（AES Key Wrap）、RFC 9106（Argon2）

Java 平台：

- JDK `Cipher` 官方文档：GCM IV 唯一性要求、`updateAAD` 先于密文、标准 transformation 清单（<https://docs.oracle.com/en/java/javase/25/docs/api/java.base/javax/crypto/Cipher.html>）
- JEP 329：JDK 11 加入 ChaCha20/ChaCha20-Poly1305（<https://openjdk.org/jeps/329>）
- JDK-8190219：JDK 15 加入 EdDSA（Ed25519/Ed448，标准算法名 EdDSA/Ed25519/Ed448）
- JEP 478 / JEP 510：KDF API（JDK 24 预览、25 转正，`javax.crypto.KDF`，HKDF-SHA256/384/512，<https://openjdk.org/jeps/510>）
- Java Security Standard Algorithm Names：transformation 未写全时 provider 使用默认 mode/padding 的警告

攻击与事件：

- Joux, A.（2006）《Authentication weaknesses in GCM》——nonce 重用下的认证密钥恢复
- Bleichenbacher, D.（1998）填充 oracle 攻击；ROBOT（2017）复测：<https://robotattack.org/>
- SHAttered（CWI + Google, 2017-02-23）：<https://shattered.io/>；CWI 公告：<https://www.cwi.nl/en/news/cwi-and-google-announce-first-collision-for-industry-security-standard-sha-1/>
- Leurent & Peyrin（2020）《SHA-1 is a Shambles》——chosen-prefix 碰撞约 4.5 万美元

兄弟专题：[认证授权与安全常见面试题总结](summary.md)、[认证基础与 Session](auth-basics-and-session.md)、[JWT 深度解析](jwt-deep-dive.md)、[OAuth2 与 OIDC](oauth2-and-oidc.md)、[SSO 与身份联邦](sso-and-identity-federation.md)、[访问控制与 RBAC](access-control-and-rbac.md)、[密码与凭据存储](password-and-credential-storage.md)、[OWASP 与服务端安全](owasp-and-server-side-security.md)、[API 安全设计](api-security-design.md)、[Spring Security 实践](spring-security-practice.md)、[HTTPS 与 TLS](../network/https-and-tls.md)

---

## 13. 附：一页速记

**分工与选型**
1. TLS 管传输（握手/证书/前向安全），应用层管存储机密性、业务验证、密钥治理；TLS 终止之后是明文。
2. 五类原语各管一件事：对称加密管机密、非对称管送钥、哈希管指纹、MAC 管共享方完整性、签名管抵赖；KDF 分「密码慢 KDF」与「密钥派生 HKDF」两条线。
3. base64 是编码不是加密；哈希不防恶意篡改（无密钥可重算）。
4. 对称默认 AES-GCM（AEAD 一次给机密+完整性）；无 AES 硬件选 ChaCha20-Poly1305；`Cipher.getInstance("AES")` 默认 ECB 是大坑。

**GCM 与 nonce**
5. 同一 key 下 nonce 重用 = 机密性 + 完整性同时崩（keystream 重复 + GHASH 认证密钥恢复）。
6. 随机 96-bit nonce：单 key ≤ 2^32 次加密（SP 800-38D §8.3）；计数器方案无限额但状态不能丢；随机前缀 + 计数器适合多副本。
7. AAD 绑定上下文（用户/字段），防密文挪用；AAD 先于密文喂入；解密失败必须统一响应（padding oracle 教训）。

**字段加密与查询**
8. 密文格式带 keyID：`keyID || nonce || ct || tag`；AAD 绑记录主键。
9. 密文不可查 → 盲索引：HMAC-SHA-256(索引key, 归一化值) 截 64 bit；裸哈希会被离线暴力还原；索引泄露等值关系。
10. 信封加密：DEK 加数据、KEK 加 DEK、KEK 留在 KMS；TDE 防拖库不防 DBA，字段加密反过兼，合规是叠加关系。

**非对称与签名**
11. RSA 加密只用 OAEP-SHA256（显式 OAEPParameterSpec，两侧一致）；PKCS#1 v1.5 加密 NIST 已禁（2023-12-31 起）；大数据走混合加密，RSA 只封密钥。
12. RSA-2048 下限至 2030，3072 才是 128 位；ECC 同强度只需 1/12 长度（P-256 = 128 位）；后量子时间表 2030 弃用 / 2035 禁止。
13. 签名 vs MAC vs 哈希看密钥：无钥防意外、对称防第三方、非对称防抵赖。
14. ECDSA P-256 兼容最广但怕弱 k（RFC 6979 解）；Ed25519 JDK 15+、实现风险最低；RSA-PSS 兼容最广、TLS 1.3 强制。
15. 签名内容必须含上下文（域/算法/keyID/时间戳/受众），否则跨协议重放；验证端硬编码算法白名单。

**哈希、KDF 与随机**
16. MD5/SHA-1 碰撞已武器化（Flame 2012 / SHAttered 2017），新代码零出现；「哈希+拼接盐」不是 MAC（长度扩展），一律 HMAC。
17. HKDF：Extract 集中熵（salt 非密、独立）、Expand 绑用途（info）；输入是密码走 argon2，是密钥材料走 HKDF；强密钥单一用途可不用。
18. 所有密码学随机走 SecureRandom；Math.random/时间戳可预测；不 setSeed；VM 快照与低熵设备用 DRBG；GCM nonce 要「唯一」、CBC IV 要「不可预测」。

**密钥管理**
19. 密文带 keyID 是轮换前提：新写新 key、旧 key 仅解密、后台重加密、最终禁用；盲索引 key 轮换 = 索引重建。
20. KMS/Vault 三定位：KEK 不导出、全程审计、吊销即冻结；硬编码密钥靠扫描拦新增、轮换收存量——删提交救不了泄露。
21. 前端密钥一律按公开处理；E2EE 的代价（找回/合规/多端同步）要与能力一起交付。

**一句话**
> 应用层密码学的正确姿势，九成是「不发明、不混用、管好密钥」：算法抄标准答案（GCM/HMAC/HKDF/OAEP/Ed25519），约束抄标准文档（nonce 唯一、IV 不可预测、显式参数），剩下的精力全部投给密钥的生成、轮换与托管。
