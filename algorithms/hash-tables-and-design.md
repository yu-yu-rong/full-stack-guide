# 哈希表原理与工程实现：冲突、扩容与哈希攻击

> 一句话概括：哈希表用「哈希函数把键映射到桶 + 冲突解决 + 扩容」把查找压到期望 `O(1)`，但这份承诺依赖**均匀哈希、有界负载因子、哈希计算 O(1)** 三个前提；一旦前提被打破（碰撞攻击、糟糕的 `hashCode`、可变 key），它就会退化成 `O(n)`——工程实现的质量，恰恰体现在它如何优雅地退化。

预计阅读时间：大约 100 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

版本基线：JDK 21 基线（JDK 25 为当前最新 LTS），示例代码使用 Java 21；Redis 对照 7.2 的 `dict.c`，Go 对照 1.23 的经典实现与 1.24 的 Swiss Table 迁移。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触哈希表 | 1、2.1~2.3、3.1、5.1、8.1 | 数组 + 哈希 + 冲突解决是什么，`put/get` 为什么快 |
| 中级 / 日常开发 | 2、3、4.1~4.3、5、8、9.3 | `HashMap` 的阈值、扩容、初始容量与使用边界 |
| 高级 / 准备面试 | 1.2、2.2、3.2~3.4、4.2~4.4、6、9.1 | 期望复杂度的前提、树化细节、哈希攻击与防御 |
| 资深 / 做选型 | 4.4、5、6、7.3~7.4、9 | Redis/Python/Go 的实现取舍、分片与一致性哈希 |

目录：

1. 模型与前提：`O(1)` 是怎么来的
2. 哈希函数：从整数映射到分布质量
3. 冲突解决：链表、探测与更聪明的方案
4. 扩容：0.75、摊还与渐进式 rehash
5. 多实现对比：Java、Redis、Python、Go
6. 哈希攻击：把 `O(1)` 打成 `O(n)`
7. 设计题：手写哈希表、LRU、一致性哈希与分片
8. 使用边界：可变 key、契约与并发
9. 复杂度陷阱与内存账本
10. 高频追问集
11. 参考资料

---

## 1. 模型与前提：`O(1)` 是怎么来的

### 1.1 三件套：数组、哈希函数、冲突解决

**结论**：哈希表 = **桶数组** + **把键映射成下标的哈希函数** + **冲突解决策略**。数组提供 `O(1)` 的随机访问，哈希函数把任意键压成数组下标，冲突解决负责处理「两个键落到同一个桶」。

```mermaid
flowchart LR
    K["key"] --> H["hash(key)"]
    H --> I["index = h & (n-1)"]
    I --> B["bucket[i]"]
    B --> C{"桶内查找：<br/>hash 相等且 equals 相等？"}
    C -->|命中| V["value"]
    C -->|未命中且桶非空| P["链表 / 探测下一个槽"]
    P --> C
    C -->|遇到空槽| N["不存在"]
```

**机制**：一次 `get` 的路径可以拆成四步：

1. 计算 `hash(key)`；
2. 用掩码或取模把 hash 映射到 `[0, n)`；
3. 定位桶，比较桶内元素的 hash 与 `equals`；
4. 命中则返回，否则按冲突策略继续找，直到命中或确认不存在。

**边界与代价**：这套模型默认「桶数组可以随机访问」「hash 计算便宜」「桶内元素很少」。三者任一不成立，`O(1)` 就会打折：桶数组太大浪费内存，hash 太贵（比如对超长字符串逐字符计算且不缓存）会把常数抬高，桶内元素太多则退化成线性扫描。

**实践与追问**：面试里不要只说「哈希表就是数组 + 链表」。要能画出上面的路径，并指出**真正决定性能的是「桶内平均元素个数」**，也就是负载因子 `α = n / m`（n 个元素、m 个桶）。这是后续所有阈值和扩容策略的出发点。

### 1.2 期望 `O(1)` 的三个前提

**结论**：哈希表的 `O(1)` 是**期望**复杂度，不是最坏复杂度。它成立需要三个前提同时满足。

| 前提 | 准确含义 | 被打破时 |
| --- | --- | --- |
| 均匀哈希 | 每个键等概率落到任意桶，且键之间独立（简单均匀哈希假设） | 大量键挤进同一个桶，退化为链表 `O(n)` |
| 负载因子有界 | `α = n/m` 被扩容策略控制在常数以内（如 0.75） | 桶内平均长度随 n 线性增长，查找 `O(n)` |
| 哈希计算 `O(1)` | `hashCode()` 的代价与元素个数无关；对字符串是 `O(键长)`，键长视为常数 | 每次比较都重算昂贵 hash，常数大到不可接受 |

在链地址法下，一次**不成功查找**的期望比较次数约为 `1 + α`，**成功查找**约为 `1 + α/2`；开放寻址在 `α` 接近 1 时急剧恶化（见 3.2）。所以「平均 O(1)」的完整表述是：**在均匀哈希与有界负载因子下，期望 O(1)**。

**机制**：为什么期望是常数？设桶数 `m`、元素数 `n`、`α = n/m`。均匀哈希下每个桶的元素个数服从二项分布，期望 `α`；查找时先定位桶（`O(1)`），再在桶内线性比较，期望比较次数 `O(1 + α)`。只要扩容把 `α` 钳在常数上，整体就是 `O(1)`。

**边界与代价**：这里的「期望」是对**哈希函数的随机性**取的，不是对输入取的。Java 的 `HashMap` 使用固定的 `String#hashCode`，攻击者可以构造出让所有键同桶的输入，此时期望假设不成立，实际就是 `O(n)`（JDK 8+ 树化后是 `O(log n)`）。随机化哈希（universal hashing）才能把期望建立在「攻击者不知道种子」上，这也是 Python、Go、Redis 的选择。

**实践与追问**：追问「平均 O(1) 能不能承诺」时，标准答法是三层：**期望 O(1)（均匀哈希假设下）→ 摊还 O(1)（扩容）→ 最坏 O(n)（所有键同桶）**。能把「期望」和「摊还」分开讲，已经超过大多数候选人。

### 1.3 最坏 `O(n)`：不是理论洁癖

**结论**：所有键都落到同一个桶时，链地址法退化成一条链表，`get/put/remove` 都是 `O(n)`；开放寻址在表满时同样退化。这不是「理论上的坏情况」，2011 年的 hash flooding 攻击就是靠它打瘫了多个 Web 框架。

**机制**：设 n 个键同桶。第 i 次插入要遍历已有 `i-1` 个节点，总代价 `1 + 2 + … + (n-1) = n(n-1)/2 = O(n²)`；单次查找 `O(n)`。对 HTTP 参数、JSON 字段这类外部可控的字符串键，攻击者可以离线算出大量同 hash 的键，再一次性发给服务端。

**边界与代价**：JDK 8 引入红黑树后，单桶最坏从 `O(n)` 降到 `O(log n)`（键可比较时用 `compareTo`，否则用 `identityHashCode` 兜底），但树节点内存约为普通节点两倍，树化本身也有成本；它**缓解**了攻击，没有让攻击失效。

**实践与追问**：面试官常问「HashMap 最坏复杂度」。答 `O(n)` 是及格；补一句「JDK 8+ 在桶内节点数 ≥8 且表长 ≥64 时树化，最坏降到 `O(log n)`，但前提是键可比较或 hash 不同」才是满分。再补「攻击者仍能让所有键同桶，只是每次操作从线性变成对数」。

### 1.4 复杂度速查

链地址法：查找/插入/删除平均 `O(1 + α)`、最坏 `O(n)`，每元素一个节点；开放寻址：平均 `O(1/(1-α))`、最坏 `O(n)`，额外空间是空槽 + 墓碑；两者扩容都是摊还 `O(1)`、单次 `O(n)`。这里 `α` 是负载因子，链地址法的「平均」隐含链表长度分布均匀；开放寻址的公式来自 Knuth 对均匀探测的分析，线性探测的实际方差更大（见 3.2）。

---

## 2. 哈希函数：从整数映射到分布质量

### 2.1 三种经典构造：除留余数、乘法、通用哈希

**结论**：哈希函数的目标不是「算出一个随机数」，而是**把键空间均匀、稳定、廉价地压到 `[0, m)`**。工程上最常见的是除留余数法；理论保证最好的是通用哈希（universal hashing）。

| 方法 | 公式 | 优点 | 缺点 / 适用边界 |
| --- | --- | --- | --- |
| 除留余数 | `h(k) = k mod m` | 极快，一次取模 | `m` 要选质数，且要避开键的低位规律；`m` 为 2 的幂时只用到低位 |
| 乘法 | `h(k) = floor(m * frac(k * A))`，`A ≈ 0.6180339887` | 对 `m` 不敏感，低位规律影响小 | 多一次浮点/定点乘法；分布依赖 `A` 的无理性 |
| 通用哈希 | `h_{a,b}(k) = ((a*k + b) mod p) mod m`，`p` 为大于键空间的质数 | 对**任意**输入都有 `Pr[h(x)=h(y)] ≤ 1/m`，可证明期望 | 每次要随机选 `a,b`，且 hash 要稳定（同一张表生命周期内不能变） |

**机制**：「通用哈希」是哈希攻击的正面解法：只要 `a,b` 对攻击者保密，攻击者就无法预先构造同桶键。代价是**同一张表内必须固定种子**，否则同一个键两次查找会落到不同桶。

**边界与代价**：Java 的 `HashMap` 用的是「`hashCode()` + 扰动 + 2 的幂掩码」，既不是质数取模，也不是通用哈希。它依赖 `hashCode()` 本身分布良好，并用扰动把高位折到低位；这在小表、普通业务键上足够，但面对对抗性输入没有可证明的保证。

**实践与追问**：被问「为什么 JDK 的容量是 2 的幂」时，答「为了用 `(n-1) & hash` 代替 `% n`，位运算比取模快；代价是只用到 hash 的低位，所以需要扰动函数把高位异或下来」。再补「2 的幂还让扩容时的 lo/hi 拆分成为可能」（见 4.3），这是比「位运算快」更完整的答案。

### 2.2 Java `HashMap#hash`：高 16 位异或低 16 位

**结论**：`HashMap` 的扰动函数只有一行：`(h = key.hashCode()) ^ (h >>> 16)`。它把 32 位 hash 的高 16 位「折」进低 16 位，让高位也参与桶定位；`null` 键固定返回 0，落在 `table[0]`。

```java
// HashMap#hash（JDK 21，源码原文）
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

**机制**：桶下标是 `(n - 1) & hash`。当 `n = 16` 时掩码是 `0b1111`，只有低 4 位参与运算；如果一组键的 `hashCode()` 的低位相同、差异都在高位，直接取掩码会全部撞车。异或右移 16 位后，高 16 位的信息被混进低 16 位，掩码取到的低位就不再只依赖原始低位。源码注释举的例子是「小表中连续的 `Float` 键」——它们的 `hashCode()` 低位大量为 0（低位相同）、高位变化，正好是掩码的盲区。

```java
// 可运行：观察 String 的 hash、扰动结果与桶下标（Java 21）
public class HashSpread {
    static int spread(Object key) {
        int h;
        return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
    }
    public static void main(String[] args) {
        System.out.println("Aa=" + "Aa".hashCode() + ", BB=" + "BB".hashCode());
        for (String s : new String[]{"Aa", "BB"}) {
            int h = spread(s);
            System.out.printf("%s hash=%d spread=%d idx16=%d idx32=%d%n",
                    s, s.hashCode(), h, h & 15, h & 31);
        }
    }
}
// 输出：Aa=2112, BB=2112；两行的 spread 均为 2112，idx16=0、idx32=0
```

**边界与代价**：这个扰动**不是雪崩函数**（avalanche）。它只保证「高位影响低位」，不保证翻转一位会让输出一半位翻转。对 `HashMap` 够用，是因为桶数不大、还有链表/树兜底；但如果拿它去做 Bloom filter、一致性哈希或需要均匀分布的采样，质量不够，应该用 Murmur3、xxHash、SipHash 这类混合更充分的函数。

**实践与追问**：追问「为什么 JDK 7 的扰动更复杂，JDK 8 只留一次」：JDK 7 用 `>>>20 / >>>12 / >>>7 / >>>4` 多次混合，JDK 8 因为有了红黑树兜底，选了「最便宜的一次异或」来减少系统性损失。源码注释原话是 *we just XOR some shifted bits in the cheapest possible way*。

### 2.3 `String#hashCode`：31 乘子与缓存

**结论**：Java 的字符串哈希是固定的 31 进制多项式：`h = 31*h + c`，等价于 `s[0]*31^(n-1) + … + s[n-1]`。`String` 不可变，所以第一次计算后把结果缓存在 `private int hash` 字段；`hashIsZero` 并非 JDK 21 新增（JDK 13 的 `String` 源码已有），JDK 21 的实际变化是 `StringLatin1#hashCode` 走 `ArraysSupport#vectorizedHashCode`，把 31 多项式循环向量化。

```java
// String#hashCode（JDK 21，节选）
public int hashCode() {
    int h = hash;
    if (h == 0 && !hashIsZero) {
        h = isLatin1() ? StringLatin1.hashCode(value)
                       : StringUTF16.hashCode(value);
        if (h == 0) hashIsZero = true;
        else hash = h;
    }
    return h;
}
```

Latin1 字符串最终走 `StringLatin1#hashCode` → `ArraysSupport#vectorizedHashCode`，循环体仍是 `result = 31 * result + (a[i] & 0xff)`（`ArraysSupport#signedHashCode`）；JDK 21 只是把循环向量化了，**结果与 JDK 8 完全一致**。

**为什么是 31**：

- 31 是奇质数，乘 31 不会像乘偶数那样丢失低位信息；
- `31 * h == (h << 5) - h`，JIT 可以用移位和减法代替乘法；
- 31 不大，短字符串的 hash 不容易溢出到「高位全丢」，同时又能把字符位置区分开。

**边界与代价**：31 多项式**不是抗碰撞的**。最著名的短碰撞对是 `"Aa"` 与 `"BB"`：`65*31 + 97 = 66*31 + 66 = 2112`。更一般地，若两个字符满足 `c1*31 + d1 = c2*31 + d2`，把它们放在相同后缀前就得到同 hash 的字符串；`"Aa".repeat(k)` 与 `"BB".repeat(k)` 对任意 k 都同 hash。这为 6.2 的 hash flooding 提供了构造素材。

**实践与追问**：追问「String 的 hash 为什么要缓存」：字符串常作为 `HashMap` 的 key，`get` 可能被调用几百万次；不缓存就要每次 `O(L)` 重算。缓存的安全前提是 `String` 不可变——如果 key 是可变对象，缓存 hash 反而会制造「幽灵条目」（见 8.1）。追问「为什么不用更安全的 hash」：`String#hashCode` 的公式写在 Javadoc 里，是**规范的一部分**，改了会破坏依赖它的持久化数据、跨进程协议和测试，JDK 不能单方面换。

### 2.4 `Objects#hash` 与 `Arrays#hashCode`

**结论**：手写 `hashCode` 时，`Objects.hash(a, b, c)` 是最省事的工具，但它内部是**可变参数 + 自动装箱 + 数组分配**，热路径上不如手写；数组内容的哈希要用 `Arrays.hashCode`，直接用 `array.hashCode()` 拿到的是 identity hash。

`Objects#hash` 的实现就是 `return Arrays.hashCode(values)`；`Arrays#hashCode(Object[])` 对每个元素做 `31 * result + (e == null ? 0 : e.hashCode())`。坑在于：`Objects.hash` 是可变参数，每次调用都会装箱并分配 `Object[]`，热路径应手写 `31 * result + ...`；单字段用 `Objects.hashCode(o)`（空安全）；数组 key 必须用 `Arrays.hashCode`，直接用 `array.hashCode()` 是 identity hash，内容相同也会被当成不同 key；多维数组要用 `Arrays.deepHashCode`。

**实践与追问**：追问「`Objects.hash` 有什么坑」：一是可变参数每次调用都建数组，频繁调用的 `hashCode` 里应手写；二是它把 `null` 当 0，和「字段全为 0」的对象可能同 hash，但这只是碰撞、不违反契约；三是 `float/double` 要用 `Float.hashCode`/`Double.hashCode`（内部用 `floatToIntBits`），不能直接强转。

### 2.5 分布质量与雪崩

**结论**：哈希函数的质量看三点：**确定性**（同键同 hash）、**均匀性**（桶内元素数接近平均）、**雪崩性**（输入变一位，输出约一半位变化）。`HashMap#hash` 只做了最低限度的「高位下折」，不追求雪崩；对普通业务键足够，对抗性输入不够。

**机制**：桶下标只取 hash 的低 `log2(n)` 位。如果键的 hash 在低位有周期性（比如都是 16 的倍数），小表里就会全部落到 0 号桶：`cap=16` 时 1000 个 `i*16` 的键全在 bucket 0；`cap=32` 时只在 0/16 两个桶；`cap=64` 时只在 0/16/32/48 四个桶。扰动函数救不了「低位本身有规律」——它只把高位折下来，不负责打散低位。

**边界与代价**：这不是 `HashMap` 的 bug，而是「掩码只取低位」的固有代价。`HashMap` 的假设是「用户 `hashCode()` 已经分布得不错」，它只负责把高位折下来，不负责把有规律的输入打散。真正需要抗对抗分布的场景，要么用随机化哈希（SipHash/通用哈希），要么用混合更充分的函数（Murmur3）。

**实践与追问**：追问「为什么 `HashMap` 不直接把 hash 再做一次 Murmur3」：一次 Murmur3 的成本远高于一次异或移位，而大多数键的 `hashCode()` 已经够好；JDK 选择「便宜扰动 + 树兜底」，把最坏情况控制在可接受范围。这是典型的工程取舍：**不为罕见的最坏情况支付所有人的常数成本**。

---

## 3. 冲突解决：链表、探测与更聪明的方案

### 3.1 链地址法：最简单、最常用的兜底

**结论**：链地址法让每个桶挂一条链表，冲突元素直接追加。它的删除简单（摘链即可）、负载因子可以大于 1、实现直观；代价是每个元素一个独立节点、指针跳转导致缓存不友好。Java `HashMap`、Redis `dict` 都采用这一族。

**机制**：`put` 定位桶后遍历链表，找到 `hash` 相等且 `equals` 相等的节点就覆盖，否则头插/尾插新节点；`get` 同理。JDK 8 的 `HashMap#putVal` 在链表长度达到阈值时调用 `treeifyBin`，把链表转成红黑树。

**JDK 8+ 的树化规则（对照 OpenJDK 21 源码）**：

| 常量 / 条件 | 值 | 源码位置 | 含义 |
| --- | --- | --- | --- |
| `TREEIFY_THRESHOLD` | 8 | `HashMap` 字段 260 行 | 阈值常量；达到 8 后，下一次插入新节点时尝试树化（`put` 路径为第 9 个） |
| `UNTREEIFY_THRESHOLD` | 6 | `HashMap` 字段 267 行 | 扩容拆分时，拆分后节点数 ≤6 的桶退回链表 |
| `MIN_TREEIFY_CAPACITY` | 64 | `HashMap` 字段 275 行 | 表长不足 64 时优先扩容，而不是树化 |
| 树化触发点（`put` 路径） | 第 9 个节点（8 是阈值常量，不是触发序号） | `HashMap#putVal` 649 行 | `binCount` 从 0 起、不含桶头，判断 `binCount >= TREEIFY_THRESHOLD - 1` |
| 树化触发点（`computeIfAbsent` 路径） | 插入第 8 个时 | `HashMap#computeIfAbsent` 1241 行 | `binCount` 把桶头也计入，口径不同 |

```java
// HashMap#putVal（JDK 21，节选）：链表尾部追加，达到阈值尝试树化
for (int binCount = 0; ; ++binCount) {
    if ((e = p.next) == null) {
        p.next = newNode(hash, key, value, null);
        if (binCount >= TREEIFY_THRESHOLD - 1) // -1 for 1st
            treeifyBin(tab, hash);
        break;
    }
    if (e.hash == hash &&
        ((k = e.key) == key || (key != null && key.equals(k))))
        break;
    p = e;
}
```

**为什么是 8 / 6 / 64**：

- 8 来自泊松分布：默认负载因子 0.75 下，桶内节点数近似 `λ = 0.5` 的泊松分布，长度达到 8 的概率约 `0.00000006`（源码注释第 199 行）。8 是**阈值常量，不是 `put` 路径的触发序号**：`put` 路径在已有 8 个节点、插入第 9 个时触发，`computeIfAbsent` 因 `binCount` 把桶头计入，在插入第 8 个时触发。正常哈希下几乎不会树化；一旦树化，基本说明哈希分布出了问题。
- 6 是「 hysteresis（滞回）」：如果树化阈值和退化阈值都是 8，桶在 7/8 之间反复插入删除就会反复树化/退化，成本抖动。6 留出缓冲。
- 64 是「小表先扩容」：表长很小时，扩容比树化更划算——扩容能把冲突元素分散到更多桶，而树化只是把一条长链换成更重的树。`treeifyBin` 在 `n < MIN_TREEIFY_CAPACITY` 时直接 `resize()`。

**退化规则要分清两条路径**：

1. **扩容拆分**：`HashMap.TreeNode#split` 按 `hash & oldCap` 把树拆成 lo/hi 两棵；任一侧节点数 `<= UNTREEIFY_THRESHOLD`（6）就 `untreeify` 回链表（源码 2325、2334 行）。
2. **删除节点**：`TreeNode#removeTreeNode` 不看 6，而是看树的**结构**——`root == null || (movable && (root.right == null || (rl = root.left) == null || rl.left == null))` 时退化（源码 2207~2212 行，`movable=false` 时只保留 `root == null` 分支）。源码注释明说这个条件「somewhere between 2 and 6 nodes, depending on tree structure」。所以「删除到 6 就退化」是近似说法。

**边界与代价**：树节点 `TreeNode` 继承 `LinkedHashMap.Entry`（已比普通 `Node` 多 `before/after`），再增加 `parent/left/right/prev/red` 五个字段，源码注释说约为普通节点的两倍大小。树化只在「桶很长」时发生，正常业务几乎不会触发；如果线上真的频繁树化，应该先检查 key 的 `hashCode()` 是否退化，而不是调阈值。

**实践与追问**：追问「为什么链表转红黑树而不是 AVL 树」：红黑树插入/删除的旋转次数更少、维持平衡的成本更低，适合「读多写少、偶尔写」的桶；AVL 更严格平衡，查找略快但维护成本高。追问「为什么阈值是 8 不是 7」：8 是泊松分布给出的「正常情况几乎不可能达到」的分位点，配合 6 的滞回，兼顾了「不轻易树化」和「不反复抖动」。

### 3.2 开放寻址：把探测序列写进数组

**结论**：开放寻址不建链表，所有元素都放在桶数组里；冲突时按一个**探测序列**找下一个空槽。它的缓存局部性远好于链地址法，但负载因子必须严格小于 1，删除需要墓碑（tombstone），实现细节更多。

**三种探测方式**：

| 方式 | 探测序列 | 特点 | 主要问题 |
| --- | --- | --- | --- |
| 线性探测 | `i_j = (h(k) + j) mod m` | 连续访问，缓存最友好 | **一次聚集**：连续占用的段越滚越长，插入/查找都变慢 |
| 二次探测 | `i_j = (h(k) + c1*j + c2*j²) mod m` | 跳跃探测，缓解一次聚集 | **二次聚集**：同一起点的键走同一序列；`m` 与系数要选好才能覆盖全表 |
| 双重哈希 | `i_j = (h1(k) + j*h2(k)) mod m` | 每个键有自己的步长，分布最均匀 | `h2(k)` 必须与 `m` 互质，否则可能永远探测不到空槽 |

线性探测的期望探测次数（Knuth，均匀哈希假设）：

| 负载因子 α | 成功查找（约） | 不成功查找（约） |
| --- | --- | --- |
| 0.25 | 1.17 | 1.39 |
| 0.50 | 1.50 | 2.50 |
| 0.75 | 2.50 | 8.50 |
| 0.90 | 5.50 | 50.50 |

这就是开放寻址通常把负载因子压在 0.5~0.7 的原因：α 超过 0.75 后，不成功查找的探测次数迅速失控。

**删除为什么需要墓碑**：开放寻址的查找靠「遇到空槽就停」。如果删除时直接把槽置空，会截断后面元素的探测链——一个本来因为冲突被放到后面的键，会因为前面的空槽而「找不到」。墓碑是一个特殊标记，表示「这里曾经有元素，查找要继续」，插入时可以复用，但查找不能停。

```java
// 线性探测 + 墓碑的关键逻辑（平均 O(1/(1-α))、最坏 O(n)；这里假设容量是 2 的幂，用 &(n-1) 取模，否则应改用 Math.floorMod(h, n)。完整实现还需补数组、put、resize）
private static final Object TOMB = new Object();   // 墓碑：删除时写入，不能置 null

private int idx(Object k) {
    int h = k.hashCode();
    return (h ^ (h >>> 16)) & (keys.length - 1);
}

public V get(Object key) {
    int mask = keys.length - 1, i = idx(key);
    for (int s = 0; s <= mask; s++, i = (i + 1) & mask) {
        Object k = keys[i];
        if (k == null) return null;                // 真空槽：探测链结束
        if (k != TOMB && k.equals(key)) return (V) vals[i];
    }
    return null;
}

public V remove(Object key) {
    // 找到后写入 TOMB（而不是 null），否则会截断后续元素的探测链；
    // 插入时记录第一个 TOMB 并优先复用，used 同时统计有效元素和墓碑。
}
```

按完整实现运行：放入 100 个键、删除所有偶数键、再放回 `k42`，`size=51`、`k42=4200`、`k43=43`、`k41=41`——墓碑被复用，后续键仍可查到。

**边界与代价**：开放寻址的删除成本高（墓碑累积会让表「看起来满」），需要定期 rehash 清理；负载因子必须留余量；对哈希质量更敏感（一次聚集会放大坏 hash 的影响）。但它的**缓存局部性**是链地址法比不了的：探测在连续数组上进行，一次 cache line 能带进多个槽；链地址法每跳一个节点都可能是一次 cache miss。

**实践与追问**：追问「为什么 Java 不用开放寻址」：`java.util` 的通用 Map 要支持任意对象 key、允许负载因子 >1、删除简单，还要兼顾迭代器与序列化；开放寻址需要空槽/墓碑哨兵，删除和扩容逻辑更复杂。链地址法的节点是稳定对象，摘链即可删除，JDK 8 还有红黑树兜底。反过来，C++ 的 `absl::flat_hash_map`、Rust 的 `hashbrown`、Go 1.24 的 Swiss Table 都选开放寻址，因为它们的运行时不搬对象、更看重缓存。

### 3.3 Robin Hood 与 Cuckoo：把「公平」和「最坏」做到极致

**结论**：Robin Hood 哈希在线性探测上做「劫富济贫」，让各键的探测距离尽量相等，降低长尾；Cuckoo 哈希给每个键两个候选桶，查找**最坏 O(1)**（两次探测），代价是插入可能踢来踢去、需要 rehash。

**Robin Hood**：

- 记录每个元素的**探测距离**（当前位置 - 理想位置）。
- 插入时，如果当前元素的探测距离大于槽内元素的探测距离，就「抢」这个槽，把原住户继续往后挪。
- 查找时，如果当前槽的探测距离小于「我要找的元素的探测距离」，说明目标不可能在更后面，可以提前停止。
- 效果：探测距离的方差变小，最坏查找变短；代价是插入可能引发连锁搬移，删除仍需墓碑。

**Cuckoo hashing**：

- 两个（或更多）哈希函数 `h1, h2`，每个键只能放在 `T[h1(k)]` 或 `T[h2(k)]`。
- 查找：只看两个位置，**最坏 O(1)**。
- 插入：若两个位置都满，随机踢走一个，把被踢的键放到它的另一个候选位置，继续踢；形成环就 rehash（换哈希函数）。
- 负载因子：两个桶时理论阈值约 0.5；三个桶可到约 0.91；四个桶更高。工程上常用「两个桶 +  stash（少量溢出槽）」或「bucketized cuckoo」（每个桶多个槽）来提高负载因子。

**边界与代价**：Robin Hood 的查找提前停止依赖「探测距离单调」的性质，删除墓碑会破坏它，需要额外处理；Cuckoo 的插入最坏可能触发多次搬移甚至 rehash，**查找最坏 O(1) 但插入不是**。两者都更适合「读远多于写、对尾延迟敏感」的场景，比如网络设备里的流表、内存数据库的索引。

**实践与追问**：追问「Cuckoo 查找为什么最坏 O(1)」：因为键只可能在两个候选桶里，检查两次即可；这比链地址法的「最坏 O(n)」强，但代价是插入复杂、负载因子上限低。追问「Robin Hood 和线性探测的区别」：线性探测按「先来后到」占槽，Robin Hood 按「谁更远谁优先」，本质是用插入时的一次搬移换查找时的更短探测。

### 3.4 冲突解决对比

| 方案 | 缓存局部性 | 负载因子上限 | 删除 | 查找最坏 | 实现复杂度 | 典型使用者 |
| --- | --- | --- | --- | --- | --- | --- |
| 链地址法 + 链表 | 差（指针跳转） | 可 >1 | 简单 | `O(n)` | 低 | Java `HashMap`、Redis `dict` |
| 链地址法 + 红黑树 | 差 | 可 >1 | 较复杂 | `O(log n)`（树化后） | 中高 | Java `HashMap`（桶长 ≥8） |
| 线性探测 | 很好 | <1（建议 ≤0.7） | 墓碑 | `O(n)` | 低 | 早期 `ThreadLocalMap`、部分嵌入式表 |
| 二次探测 | 好 | <1 | 墓碑 | `O(n)` | 中 | 教学/特定场景 |
| 双重哈希 | 好 | <1 | 墓碑 | `O(n)` | 中 | 需要均匀分布的场景 |
| Robin Hood | 很好 | <1 | 墓碑 + 距离维护 | `O(n)` | 中高 | 高性能 hash map |
| Cuckoo | 好 | ~0.5（2 桶） | 简单 | **`O(1)`** | 高 | 流表、硬件/内存索引 |

**实践与追问**：选型时不要只看渐进复杂度。链地址法在「元素大、删除多、负载因子高」时更稳；开放寻址在「元素小、读多、缓存敏感」时更快。Java 的 `HashMap` 选链地址法，是因为它要支持任意对象 key、允许负载因子超过 1、删除简单，并且有红黑树兜底——这是一套**面向通用性的工程妥协**，不是「理论上最优」。

---

## 4. 扩容：0.75、摊还与渐进式 rehash

### 4.1 负载因子 0.75 的账

**结论**：0.75 是「时间 vs 空间」的经验折中。负载因子越高，桶越满、冲突越多、查找越慢；越低，桶越空、内存越浪费。JDK 的 Javadoc 原话是：*the default load factor (.75) offers a good tradeoff between time and space costs*。

**机制**：`HashMap` 的阈值 `threshold = capacity * loadFactor`。默认容量 16、负载因子 0.75，阈值是 12；放入第 13 个元素时触发扩容到 32，阈值变成 24。注意：**阈值是「元素数超过它才扩容」**，所以容量 16 的桶最多装 12 个元素就开始下一次扩容。

| 负载因子 | 空间开销 | 冲突概率 | 查找常数 | 适用 |
| --- | --- | --- | --- | --- |
| 0.5 | 高（桶一半空） | 低 | 小 | 读极多、内存不敏感 |
| 0.75（默认） | 中 | 中 | 中 | 通用 |
| 1.0 | 低 | 高 | 大 | 内存紧张、可接受冲突 |
| >1（仅链地址法） | 很低 | 很高 | 很大 | 极端省内存，通常不建议 |

**边界与代价**：0.75 不是数学最优解，它和「容量必须是 2 的幂」绑定：容量按 2 倍增长，负载因子只能在一个个离散点上取值。自定义 `loadFactor` 会破坏源码里泊松分布的前提（树化阈值 8 的概率推导基于 0.75），一般没有理由改。另一个常被忽略的代价是**遍历成本**：`HashMap` 的迭代是 `capacity + size`，容量过大时，即使元素很少，遍历也会变慢。

**实践与追问**：追问「0.75 怎么来的」：源码注释给出泊松分布的计算——在 0.75 的扩容阈值下，桶内节点数近似 `λ=0.5` 的泊松分布，长度 8 的概率是 `0.00000006`；0.75 让「正常情况几乎不树化」和「空间不太浪费」同时成立。追问「能不能改成 1.0」：可以，但冲突会明显增加，且树化概率上升；除非明确内存瓶颈，否则不建议。

### 4.2 摊还分析：为什么扩容是 `O(1)` 均摊

**结论**：单次扩容要搬 `n` 个元素，是 `O(n)`；但从空表连续插入 `n` 个元素，总搬迁量并不止 `2n`。按 0.75 负载因子、搬运旧表槽位计，第 13/25/49 个 `put` 分别触发复制 16/32/64 个槽位，累计 112 已超过 49 的两倍；整体约为 `(8/3)n`（保守写 ≤`3n`），均摊到每次插入仍是 `O(1)`。`<2n` 只适用于「满表才翻倍」的数组栈（如 2 倍扩容的 `ArrayList`）。

**边界与代价**：摊还分析**不承诺单次延迟**。第 n 次插入可能正好触发一次 `O(n)` 的扩容，造成毛刺；对实时性敏感的系统（交易撮合、音视频）这不可接受，需要**渐进式 rehash**（4.4）或预分配（8.3）。另外，摊还的前提是「扩容按几何级数增长」；如果每次只加固定容量，总搬迁量会退化成 `O(n²)`。

**实践与追问**：追问「为什么扩容是 2 倍不是 1.5 倍」：2 倍让容量始终是 2 的幂，掩码 `(n-1)&hash` 才成立；1.5 倍会破坏这个性质，除非改成取模。2 倍的代价是「可能浪费近一半空间」，1.5 倍更省内存但实现复杂，Java 选了简单和速度。

### 4.3 JDK 8+ resize：lo/hi 拆分，为什么不用重新计算 hash

**结论**：扩容到 2 倍后，旧桶 `j` 中的元素只会去两个新桶：`j` 或 `j + oldCap`。判断依据是 `hash & oldCap` 这一位：为 0 留在低位链（lo），为 1 去高位链（hi）。因为 `Node` 里已经存了 `hash`，**不需要重新调用 `hashCode()`**，也不需要重新做扰动。

**推导**：旧容量 `n` 是 2 的幂，新容量 `2n`。旧下标 `j = hash & (n-1)`，新下标 `j' = hash & (2n-1)`。`2n-1` 比 `n-1` 多了一个最高位（第 `log2(n)` 位）；如果 hash 的这一位是 0，`j' = j`；如果是 1，`j' = j + n`。这一位恰好就是 `hash & n`（`n` 是 `oldCap`）。

```java
// HashMap#resize（JDK 21，节选）：按 e.hash & oldCap 拆 lo/hi，保序
Node<K,V> loHead = null, loTail = null;
Node<K,V> hiHead = null, hiTail = null;
Node<K,V> next;
do {
    next = e.next;
    if ((e.hash & oldCap) == 0) {          // 最高位为 0：留在原下标
        if (loTail == null) loHead = e;
        else loTail.next = e;
        loTail = e;
    } else {                                // 最高位为 1：去 j + oldCap
        if (hiTail == null) hiHead = e;
        else hiTail.next = e;
        hiTail = e;
    }
} while ((e = next) != null);
if (loTail != null) {
    loTail.next = null;
    newTab[j] = loHead;
}
if (hiTail != null) {
    hiTail.next = null;
    newTab[j + oldCap] = hiHead;
}
```

**为什么不重新计算 hash**：

1. `Node` 已经缓存了 `int hash`，重算要再调一次 `hashCode()`；如果 key 的 `hashCode()` 很贵（长字符串、复杂对象），扩容会变成性能灾难。
2. key 可能是可变对象；扩容时重新调 `hashCode()` 可能得到不同的值，导致元素「凭空消失」或重复。
3. `hashCode()` 可能有副作用或抛异常，扩容路径不应该依赖它。
4. lo/hi 拆分保持链表相对顺序（JDK 7 的头插会反转链表），在并发误用时不会形成环（虽然仍然不保证线程安全，见 8.6）。

**树桶的拆分**：`HashMap.TreeNode#split` 同样按 `hash & bit` 拆成两棵；拆分后某侧节点数 `<= 6` 就把该侧退回链表，否则重新树化（源码 2325、2334 行）。

**边界与代价**：lo/hi 拆分依赖「容量是 2 的幂」；如果容量不是 2 的幂，就只能重新取模。它也让扩容的**顺序**变得可预测：同一桶内的元素在扩容后仍保持相对顺序，但整体迭代顺序仍不稳定（8.4）。

**实践与追问**：追问「扩容时 hash 会变吗」：不会，`hash` 存在节点里；变的只是「用多少位来取下标」。追问「为什么 JDK 7 会形成环」：JDK 7 的 `transfer` 用头插，扩容后链表反转；并发扩容时两个线程交错，可能让两个节点互相指向，形成环，后续 `get` 死循环。JDK 8 改成尾插 + lo/hi 拆分，环没有了，但并发写仍会丢数据。

### 4.4 Redis dict 的渐进式 rehash

**结论**：Redis 是单线程处理命令的，如果像 Java 那样一次性搬完整个字典，一个百万键的 `rehash` 会阻塞事件循环几百毫秒甚至更久。Redis 的解法是**双表 + 渐进式 rehash**：保留旧表 `ht[0]` 和新表 `ht[1]`，用 `rehashidx` 记录进度，每次操作顺带搬一个桶，后台 cron 再补一点，直到旧表清空。

```mermaid
stateDiagram-v2
    [*] --> Normal: 未 rehash，ht[1] 为空
    Normal --> Rehashing: 负载因子 ≥1，dictExpand 分配 ht[1]
    Rehashing --> Rehashing: 每次 get/put/delete 搬 1 个桶；cron 每次最多 1ms
    Rehashing --> Normal: ht[0].used == 0，释放 ht[0]，rehashidx = -1
```

**机制（对照 Redis 7.2 `dict.c`）**：

- **双表**：`dict` 持有 `ht_table[2]`、`ht_used[2]`、`ht_size_exp[2]`；rehash 时两张表同时存在。
- **进度**：`rehashidx` 指向 `ht[0]` 中下一个待搬的桶，`-1` 表示不在 rehash；搬完一个桶就 `rehashidx++`。
- **触发**：`_dictExpandIfNeeded` 在 `used >= size`（负载因子 1.0）时 `dictExpand(used+1)`；强制阈值 `dict_force_resize_ratio = 5`。
- **单步**：`dictRehash(d, n)` 搬 n 个桶，最多访问 `n*10` 个空桶，避免空表扫描阻塞；`_dictRehashStep` 在每次读写时调用 `dictRehash(d, 1)`。
- **后台**：`databasesCron` 在 `activerehashing yes` 时调用 `incrementallyRehash`，每次最多 1ms。
- **期间语义**：查找先 `ht[0]` 再 `ht[1]`；新增只写 `ht[1]`；删除/更新两张表都要查；`dictScan` 用反转二进制游标，扩容/缩容期间保证不遗漏（可能重复）。
- **收缩**：`htNeedsResize` 在 `used*100/size < 10`（`HASHTABLE_MIN_FILL=10`）且 `size > 4` 时缩容。

**边界与代价**：

- rehash 期间内存占用接近 2 倍（两张表同时存在），这是「不阻塞」的代价。
- 单次操作多了一次「查两张表」的开销；`rehashidx` 的推进让每次请求多一点点工作，但避免了长暂停。
- 迭代器/`SCAN` 期间要暂停 rehash（`pauserehash`），否则可能重复或遗漏；`dictScan` 的反转二进制算法专门解决「表大小变化时游标失效」。
- Redis 的负载因子是 **1.0**，比 Java 的 0.75 高：它更看重内存，且链地址法允许负载因子 >1；代价是平均链长更长，但 Redis 的键通常较小、访问模式可控。

**对比 Java**：

| 维度 | Java HashMap | Redis dict |
| --- | --- | --- |
| 扩容方式 | 一次性 `resize`，搬完才返回 | 渐进式，双表并存 |
| 单次最坏延迟 | `O(n)` | 一个桶 `O(1)` + 少量空桶扫描 |
| 内存峰值 | 旧表 + 新表短暂并存 | 旧表 + 新表长期并存直到搬完 |
| 负载因子 | 0.75 | 1.0（强制 5 倍才必须扩） |
| 触发者 | 插入线程 | 每次读写 + 后台 cron |
| 迭代 | fail-fast，扩容后顺序可能变 | `dictScan` 保证不丢（可能重复） |

**实践与追问**：追问「Redis 为什么不用一次性 rehash」：单线程事件循环不能被长任务阻塞；渐进式把 `O(n)` 拆成很多个 `O(1)`，代价是双表内存和实现复杂度。追问「rehash 期间 `get` 怎么查」：先查旧表，未命中再查新表；新增只写新表，避免旧表继续增长。追问「为什么 `dictScan` 用反转二进制」：普通游标在表扩容后，低位相同的桶会被重复访问；反转二进制让高位先变，扩容时旧游标仍然有效。

---

## 5. 多实现对比：Java、Redis、Python、Go

### 5.1 总表

| 实现 | 底层结构 | 冲突解决 | 扩容 | 并发 | 顺序 | null |
| --- | --- | --- | --- | --- | --- | --- |
| `HashMap`（JDK 8+） | 数组 + 链表 + 红黑树 | 链地址，桶长 ≥8 且表长 ≥64 树化 | 2 倍，一次性 | 不安全 | 不保证 | 允许 1 个 null key、null value |
| `ConcurrentHashMap`（JDK 8+） | 数组 + 链表 + 红黑树 | 链地址 + `TreeBin` | 2 倍，多线程协助 `transfer` | CAS + `synchronized` 桶头 | 不保证 | 不允许 null |
| `LinkedHashMap` | `HashMap` + 双向链表 | 同 `HashMap` | 同 `HashMap` | 不安全 | 插入序或访问序 | 同 `HashMap` |
| Redis `dict` | 双表 + 链地址 | 链地址 | 渐进式，负载因子 1.0 | 单线程（6.0 IO 多线程不碰 dict） | 不保证 | key/value 为 SDS/对象 |
| Python `dict` | 索引数组 + 紧凑条目数组 | 开放寻址（探测） | 2/3 满触发，按档增长 | 非线程安全（GIL 仅保证单操作原子） | 3.7+ 保证插入序 | 允许 |
| Go `map`（≤1.23） | 桶数组，每桶 8 槽 + 溢出桶 | 桶内线性 + 溢出链 | 负载因子 6.5/8，渐进式 evacuate | 不安全 | 不保证 | 允许 |
| Go `map`（1.24+） | Swiss Table | 分组探测 | 渐进式 | 不安全 | 不保证 | 允许 |

### 5.2 `HashMap`：通用性的基准

**结论**：JDK 8+ 的 `HashMap` 是「数组 + 链表 + 红黑树」；它不保证顺序、不允许并发写、允许一个 null key。它的设计目标是**通用**：任意对象 key、可调负载因子、可序列化、迭代器 fail-fast。

**机制（关键实现）**：

- 懒初始化：构造器只记 `loadFactor` 和 `threshold`，首次 `put` 才 `resize()` 建表（`HashMap#putVal` 634 行）。
- 容量永远是 2 的幂：`tableSizeFor` 用「减一、填一、加一」把任意容量向上取整到 2 的幂（`HashMap#tableSizeFor` 377 行）。
- 下标：`(n - 1) & hash`；扰动：`h ^ (h >>> 16)`。
- 扩容：2 倍，lo/hi 拆分；树桶走 `TreeNode#split`。
- 迭代：先遍历桶数组，再遍历桶内链表/树；`modCount` 做 fail-fast。

**边界与代价**：`HashMap` 的 `get/put` 不是线程安全的；并发写可能导致数据丢失、`size` 不准，JDK 7 甚至可能成环。它的迭代顺序在扩容后会变，不能依赖。它的 `containsValue` 是 `O(n)`，不是 `O(1)`。

**实践与追问**：追问「HashMap 为什么允许 null key」：`hash(null) = 0`，统一走 `table[0]`，实现上只是多一个分支；`Hashtable` 不允许 null，`ConcurrentHashMap` 也不允许（避免 `get` 返回 null 的歧义：是「没有」还是「值就是 null」）。追问「HashMap 的 size 为什么不是 volatile」：单线程容器不需要可见性开销；并发场景应该用 `ConcurrentHashMap`。

### 5.3 `ConcurrentHashMap`：CAS + 桶头锁 + 扩容协助

**结论**：JDK 8+ 的 `ConcurrentHashMap` 把锁粒度降到**单个桶**：空桶用 CAS 直接放入，非空桶用 `synchronized` 锁住桶头，扩容时多线程可以协助搬迁。`get` 基本无锁（`volatile` 读 + `tabAt`），所以读多写少时吞吐很高。

**机制（对照 OpenJDK 21 `ConcurrentHashMap#putVal`）**：

- 空桶：`casTabAt` 无锁 CAS 放入，失败重试；`sizeCtl` 控制初始化（-1）、扩容（负 stamp）和阈值（正数）。
- 非空桶：`synchronized (f)` 只锁桶头，不同桶互不阻塞；桶内链表尾插或 `TreeBin` 插入。
- 扩容：遇到 `ForwardingNode`（`MOVED = -1`）时 `helpTransfer` 协助搬迁；`transfer` 按桶拆分，读线程经转发节点访问新表。
- 计数：`baseCount + CounterCell[]`，类似 `LongAdder`，减少 CAS 热点。
- `TreeBin`：桶内红黑树 + 读写锁状态，支持并发读。

**边界与代价**：

- `get` 无锁，但**弱一致**：迭代器不抛 `ConcurrentModificationException`，也不保证看到最新写入；`size()`/`mappingCount()` 在并发更新下是近似值。
- 不允许 null key/value：`putVal` 第一行就抛 `NullPointerException`（源码 1011 行）；这避免了 `get` 返回 null 的歧义。
- 扩容仍然是 `O(n)` 的搬迁，只是多个线程分摊；单线程写仍然可能遇到较长的 `transfer`。
- 锁的是桶头节点，桶内链表很长时，锁竞争和遍历成本都会上升；树化同样能兜底。

**实践与追问**：追问「CHM 为什么在 JDK 8 放弃分段锁」：分段锁（JDK 7 的 `Segment[16]`）并发度固定为段数，且每段本质是一个小 HashMap；JDK 8 改成「桶级锁 + CAS」，并发度随桶数增长，内存更省，扩容也能协助。追问「CHM 的 get 要不要加锁」：不需要，`Node.val` 和 `next` 是 `volatile`（或通过 `Unsafe` 语义保证），读线程能看到已发布的节点；但弱一致意味着它可能看不到正在进行的写。

### 5.4 `LinkedHashMap`：哈希 + 双向链表

**结论**：`LinkedHashMap` 继承 `HashMap`，在每个节点上加了 `before/after` 两个指针，把所有节点串成一条双向链表。`accessOrder=false` 时按**插入顺序**，`true` 时按**访问顺序**（每次 `get/put` 把节点移到队尾），这就是 LRU 的基础。

**机制**：

- `LinkedHashMap.Entry` 继承 `HashMap.Node`，多 `before/after`。
- `afterNodeAccess(e)`：`accessOrder=true` 时把 `e` 移到链表尾部。
- `afterNodeInsertion(evict)`：调用 `removeEldestEntry(first)`，返回 true 就删掉队头（最旧）节点。
- JDK 21 起 `LinkedHashMap` 实现 `SequencedMap`，新增 `putFirst/putLast`、`firstEntry/lastEntry`、`reversed()`；源码里用 `putMode`（`PUT_NORM/PUT_FIRST/PUT_LAST`）控制插入位置。

**边界与代价**：`LinkedHashMap` 的 `get` 会修改链表（把节点移到尾部），所以**读操作不是只读的**；多线程并发读也会破坏链表，必须外部同步。它的内存比 `HashMap` 多两个引用/节点。`removeEldestEntry` 默认返回 false，必须重写才能做 LRU；最简写法是 `new LinkedHashMap<>(16, 0.75f, true)` 后重写 `removeEldestEntry`，让 `size() > max` 时淘汰队头。

**实践与追问**：LRU 的完整实现（双向链表 + 哈希 + 并发版）见本主题第 13 篇设计题专题；这里只强调**哈希的角色是「O(1) 定位节点」，链表角色是「O(1) 调整顺序/淘汰」**，两者缺一不可（7.2 展开）。

### 5.5 Redis `dict`：为单线程服务的哈希表

**结论**：Redis 的 `dict` 是链地址法 + 双表渐进式 rehash，哈希函数是带随机种子的 **SipHash 1-2**（4.0 起），负载因子 1.0，迭代用反转二进制 `dictScan`。它的一切设计都围绕「单线程、低延迟、内存敏感」。

**机制**：

- `dictEntry` 有 `next` 指针，桶内链表；`dictType` 提供 hash/keyCompare/keyDestructor 等函数指针。
- 哈希函数：`dictSdsHash` 调 `siphash(key, len, dict_hash_function_seed)`；种子随机，攻击者无法预测（6.3）。
- 扩容：`used >= size` 时 `dictExpand(used+1)`，新表大小是「大于等于 used+1 的最小 2 的幂」。
- rehash：双表 + `rehashidx`，每次操作搬一个桶，cron 补 1ms（4.4）。
- 迭代：`dictScan` 反转二进制游标，保证 rehash 期间不丢键（可能重复）。

**边界与代价**：单线程意味着 rehash 不能阻塞；双表意味着内存峰值接近 2 倍；负载因子 1.0 意味着平均链长比 Java 长，但 Redis 的键通常短、操作快，且没有 JVM 对象头开销。Redis 6.0 的 IO 多线程只处理网络读写，命令执行仍然是单线程，`dict` 不需要锁。

**实践与追问**：追问「Redis 的 hash 为什么用 SipHash 而不是 MurmurHash」：SipHash 是**带密钥的伪随机函数**，能抵抗 hash flooding；MurmurHash 无密钥，攻击者可预测。Redis 只需要 1-2 轮 SipHash（性能足够），不需要密码学强度。

### 5.6 Python `dict`：紧凑布局与插入序

**结论**：CPython 3.6+ 的 `dict` 用「**索引数组 + 紧凑条目数组**」：索引数组只存条目数组的下标（1/2/4/8 字节），条目数组按插入顺序存 `(hash, key, value)`。这样既省内存（比旧实现少 20%~25%），又天然保留了插入顺序；3.7 起插入顺序成为语言保证。

**机制**：

- 查找：先对 key 求 hash，用 hash 的低位在索引数组里探测，拿到条目下标，再比较条目里的 hash/key。
- 删除：条目数组里留一个 dummy（类似墓碑），索引数组指向它；扩容/压缩时清理。
- 扩容：填充率达到 2/3 时触发；增长倍率按表大小分档（小表约 4 倍、大表约 2 倍，具体随 CPython 版本可能调整）。
- 顺序：条目数组是 append-only 的密集数组，遍历它自然就是插入顺序；删除不会移动其他条目（只留 dummy），所以顺序稳定。

**边界与代价**：紧凑布局的代价是「索引数组 + 条目数组」两层间接，查找多一次内存访问；但条目数组连续存放，遍历和缓存局部性更好。dummy 条目会占用空间，需要定期 resize 清理。Python 的 `dict` 不是线程安全的，但 GIL 让单个操作原子（复合操作仍需锁）。

**实践与追问**：追问「Python dict 为什么能保证插入顺序」：不是因为用了链表，而是因为条目数组按插入顺序密集排列；删除只把条目标记为 dummy，不搬动其他条目，所以顺序不变。追问「3.6 和 3.7 的区别」：3.6 是 CPython 实现细节（文档不保证），3.7 写进语言规范（所有实现都要保证）。

### 5.7 Go `map`：8 槽桶与 Swiss Table

**结论**：Go ≤1.23 的 `map` 是「桶数组 + 每桶 8 个槽 + 溢出桶」：每个桶存 8 个 `tophash`（hash 高 8 位）和 8 组 key/value，冲突超过 8 个就挂溢出桶。负载因子约 6.5/8 = 0.8125，扩容是渐进式 evacuate。Go 1.24 起换成 Swiss Table（分组探测 + 元数据字节），但对外语义不变。

**机制（Go 1.23 `runtime/map.go`）**：

- `hmap` 有 `B`（桶数 `2^B`）、`hash0`（每张 map 随机种子）、`count`、`buckets`、`oldbuckets`。
- 每个 `bmap` 有 `tophash [8]uint8`，后接 8 个 key、8 个 value、一个溢出指针。
- 查找：用 `hash0` 混入 key，取高 8 位做 `tophash` 快速筛选，再比较完整 hash 和 key。
- 扩容：`count > 6.5 * 2^B` 或溢出桶过多时触发；新表 2 倍（或同大小重排以清理溢出桶），通过 `evacuate` 渐进搬迁。
- 种子：`h.hash0 = uint32(rand())`，每张 map 不同，攻击者无法离线构造碰撞。

**边界与代价**：每桶 8 槽让「桶内比较」可以顺序扫描，缓存友好；溢出桶在极端冲突时形成链，最坏仍是 `O(n)`。渐进式 evacuate 让扩容不阻塞，但 `oldbuckets` 会短期存在，内存翻倍。Go 1.24 的 Swiss Table 进一步优化了探测和内存，但**不保证迭代顺序**、不支持并发写。

**实践与追问**：追问「Go map 为什么每桶 8 个」：8 是「一个 cache line 能放下 tophash + 若干 key/value」和「溢出概率」的折中；太大浪费桶内扫描，太小溢出桶太多。追问「Go map 扩容为什么渐进」：避免一次搬迁造成 STW 式长暂停；`evacuate` 在每次写/读时搬一点。

选型上，单线程通用场景用 `HashMap`，高并发用 `ConcurrentHashMap`，需要顺序/LRU 用 `LinkedHashMap`，需要排序/范围查询用 `TreeMap` 或跳表——哈希不保序，范围查询会退化成 `O(n)`。

---

## 6. 哈希攻击：把 `O(1)` 打成 `O(n)`

### 6.1 攻击模型：hash flooding

**结论**：hash flooding 是「算法复杂度攻击」的一种：攻击者构造大量**同 hash** 的键，让哈希表把它们放进同一个桶；每次插入/查找退化成链表遍历，n 个键的总代价 `O(n²)`，CPU 被打满，正常请求被拖垮。

**机制**：

1. 攻击者知道目标语言的哈希函数（Java 的 `String#hashCode` 是公开公式）。
2. 离线构造几万个同 hash 的字符串（不需要破解，只需利用线性结构，见 6.2）。
3. 把这些字符串作为 HTTP 参数名、JSON 字段名、表单字段名发给服务端。
4. 服务端把它们放进 `HashMap`/`dict`，所有键落进同一个桶；每次 `put` 遍历越来越长的链，`n` 个键的插入成本 `n(n-1)/2`。
5. 同时，正常请求的 `get` 也被拖慢，形成拒绝服务。

**边界与代价**：攻击不破坏数据、不执行代码，只是消耗 CPU，因此很难用传统 WAF 签名拦截；它的成本极低（几 MB 请求），放大比却很高。JDK 8+ 的树化把单桶操作降到 `O(log n)`，但攻击者仍能让树化发生，且树节点内存翻倍，攻击从「CPU 打满」变成「CPU + 内存一起消耗」。

**实践与追问**：追问「为什么叫 flooding」：大量碰撞键像洪水一样涌进同一个桶，把桶「灌满」。追问「和 DDoS 的区别」：DDoS 靠流量/连接数，hash flooding 靠**算法退化**，请求量可能不大，但每个请求都让服务端做平方级工作。

### 6.2 为什么 Java 的 String 哈希可预测

**结论**：`String#hashCode` 是规范固定的 31 多项式，攻击者可以在本地算出任意字符串的 hash，也能批量构造同 hash 的字符串。`"Aa"` 与 `"BB"` 是最小碰撞对；把 `"Aa"`/`"BB"` 重复拼接，可以得到 `2^k` 个长度为 `2k`、hash 完全相同的字符串。

**构造原理**：两个字符的 hash 是 `31*c1 + c2`。若 `31*c1 + c2 = 31*d1 + d2`，则这两个二元组在任意相同后缀前的 hash 都相同。`"Aa"`（65, 97）和 `"BB"`（66, 66）满足 `65*31+97 = 66*31+66 = 2112`。把 k 个这样的块拼起来，每个块贡献 `2112 * 31^(2j)`，与块的选择无关，所以 `2^k` 种组合全部同 hash。

```java
// 可运行：构造 2^16 个同 hash 字符串，全部塞进一个 HashMap
import java.util.*;

public class FloodDemo {
    public static void main(String[] args) {
        List<String> keys = new ArrayList<>();
        for (int i = 0; i < (1 << 16); i++) {
            StringBuilder sb = new StringBuilder(32);
            for (int b = 0; b < 16; b++)
                sb.append(((i >>> b) & 1) == 0 ? "Aa" : "BB");
            keys.add(sb.toString());
        }
        System.out.println("hash=" + keys.get(0).hashCode() + ", allSameHash="
                + keys.stream().allMatch(k -> k.hashCode() == keys.get(0).hashCode()));
        Map<String, Integer> map = new HashMap<>(1 << 17);
        long t0 = System.nanoTime();
        for (int i = 0; i < keys.size(); i++) map.put(keys.get(i), i);
        long t1 = System.nanoTime();
        int sum = 0;
        for (String k : keys) sum += map.get(k);
        long t2 = System.nanoTime();
        System.out.printf("put=%dms, getAll=%dms, checksum=%d, size=%d%n",
                (t1 - t0) / 1_000_000, (t2 - t1) / 1_000_000, sum, map.size());
    }
}
// 示例按 Java 21 语法编写；JDK 21.0.6 参数与源码核对，运行验证在 JDK 23（未使用 21 之后的语法）：hash=2067858432, allSameHash=true；
// put≈48ms，getAll≈24ms，checksum=2147450880，size=65536。
// 65536 个键全在同一个桶，JDK 8+ 会树化，所以没有退化成 O(n²)。
```

**边界与代价**：Java 8 之前，这个例子会让 `put` 变成 `O(n²)`，65536 个键可能需要几十秒；Java 8+ 树化后是 `O(n log n)`，但仍有明显的常数成本（树节点、比较、`compareTo`）。如果键不是 `Comparable`，树化用 `identityHashCode` 兜底，攻击者无法预测但 JDK 仍要建树。

**实践与追问**：追问「为什么不用随机化解决」：`String#hashCode` 是 Java 规范的一部分（Javadoc 给了公式），改了会破坏依赖它的数据；JDK 选择「树化兜底」而不是「换哈希」。追问「Java 有没有随机化哈希的开关」：JDK 21 的 `HashMap` 源码里没有随机种子/替代哈希的逻辑（搜索 `alternat|random|seed` 只剩注释），所以答案是「没有」。

### 6.3 语言与运行时的防御时间线

- **2003**：Crosby & Wallach 首次系统提出「算法退化即攻击面」；**2011**：CERT VU#903934、ASP.NET MS11-100（限制表单字段数）、PHP 5.3.9 `max_input_vars`。
- **2014**：Java 8 `HashMap` 树化，单桶最坏从 `O(n)` 降到 `O(log n)`，但无随机化；Python 3.4 PEP 456 默认启用 SipHash + 进程随机种子（`PYTHONHASHSEED` 可控）。
- **更早/一直**：Ruby 1.9 字符串哈希随机化；Go `map` 每张表 `hash0` 随机种子；Redis 4.0+ `dict` 用 SipHash 1-2 + 随机种子。

**为什么 Java 没有随机化**：`String#hashCode` 的公式是公开规范，JDK 不能改变同一个字符串的 hash（否则序列化、跨进程协议、缓存键都会受影响）。Java 的选择是「保持 hash 稳定 + 树化兜底」；这降低了攻击的破坏力，但没有消除「可预测碰撞」本身。

**边界与代价**：随机化哈希不是银弹：它让攻击者无法离线构造碰撞，但**同一进程内**的 hash 仍然固定，攻击者可以通过大量探测（如果服务端泄露 hash 或时序）来学习种子；此外，随机化会让迭代顺序在每次进程启动时变化，依赖顺序的代码会出问题（Python 的 `PYTHONHASHSEED=0` 就是为此）。

**实践与追问**：追问「Java 为什么不像 Python 那样默认随机化」：兼容性。`String#hashCode` 是 API 契约；`HashMap` 的迭代顺序本来就不保证，但 hash 值本身被广泛使用（比如自己实现的缓存、序列化格式）。JDK 只能在「不破坏兼容」的前提下做树化。

### 6.4 Java 的缓解与残留风险

**结论**：JDK 8+ 的树化把「同桶 n 个节点」的查找从 `O(n)` 降到 `O(log n)`，但**没有消除攻击**：攻击者仍能让所有键同桶，迫使 JDK 建树、维护树、做 `compareTo`/`identityHashCode` 比较；树的每个节点约为普通节点的两倍，内存和 GC 压力都会上升。

**机制**：

- 桶内节点数达到 8 且表长 ≥64 → `treeifyBin` → 红黑树。
- 树排序：先按 hash；hash 相同且键实现 `Comparable` → `compareTo`；否则 `tieBreakOrder` 用 `System.identityHashCode`（源码 2058~2066 行）。
- 查找：`TreeNode#getTreeNode` 按 hash 和比较结果走左右子树，`O(log n)`。
- 删除/扩容：树可能退化回链表（`removeTreeNode` 的结构条件、`split` 的 `<=6` 条件）。

**残留风险**：树化本身要遍历链表、建节点、着色，大量碰撞会反复触发；`TreeNode` 在 `Entry` 基础上再多 5 个字段，约为普通节点两倍内存；长字符串的 `compareTo` 是 `O(L)`，攻击者可用长公共前缀放大；非 `Comparable` 键用 `identityHashCode` 兜底，树仍然要建；`LinkedHashMap` 继承同样的桶结构，`ConcurrentHashMap` 的 `TreeBin` 也有树化成本。

**实践与追问**：追问「树化后最坏复杂度到底是多少」：键可比较且 hash 不同 → `O(log n)`；hash 全同但 `Comparable` → `O(log n)` 次 `compareTo`；hash 全同且不可比较 → 仍靠 `identityHashCode` 建平衡树，查找 `O(log n)`，但 `identityHashCode` 碰撞时退化为链表比较。源码 Javadoc 的措辞是「when keys either have distinct hashes or are orderable」，并说否则「可能浪费约两倍时间/空间」。

### 6.5 防御清单

**结论**：防 hash flooding 不能只靠「换个 Map」，要**限制输入 + 随机化/隔离 + 监控**三层一起做：

- **输入层**：限制请求体大小、参数个数、JSON 字段数；拒绝/截断超长 key 和异常重复 key。攻击需要大量键，把 n 压小，`n²` 就起不来。
- **哈希层**：用带随机种子的哈希（SipHash/通用哈希），攻击者无法离线构造碰撞；Java 内置 Map 做不到，需自定义 key 包装。`TreeMap`/跳表是 `O(log n)` 兜底，但比较器仍可能被攻击，适合小数据。
- **运行时**：升级到 JDK 8+，树化把最坏降到 `O(log n)`，但不是免疫。
- **监控/架构**：监控桶长、CPU、延迟和 GC；把不可信键放到隔离的解析层，限制资源。

**线上案例思路**：某服务接收 JSON，字段名直接作为 `HashMap` key；攻击者发送几万个精心构造的字段名，CPU 打满。排查时看线程栈，大量线程停在 `HashMap.get/put`；看 GC，`TreeNode` 增多。修复：入口限制字段数（比如 1000）、升级 JDK 8+、对不可信字段名做长度/字符集限制，必要时用自定义 key 类做加盐哈希。

**实践与追问**：追问「为什么限制字段数有效」：攻击的代价是 `n²`，n 从 10 万降到 1000，工作量降 1 万倍；配合请求体大小限制，攻击者无法发送足够多的键。追问「自定义加盐哈希怎么做」：把原始 key 包成 `Key(String raw)`，`hashCode()` 用 `HMAC(seed, raw)` 或 `SipHash(seed, raw)`，`equals` 仍比较原始字符串；seed 每进程随机，攻击者无法预测。代价是所有 key 都要包装，且 seed 不能跨进程共享（否则又变回可预测）。

---

## 7. 设计题：手写哈希表、LRU、一致性哈希与分片

### 7.1 手写哈希集合/映射

**结论**：面试手写哈希表，核心是四件事：**哈希函数 + 桶数组 + 冲突链表 + 扩容**。先把 `put/get/remove` 写对，再补负载因子、扩容、`size`，最后讨论树化/并发/迭代器。

```java
// 链地址法核心骨架（put 平均 O(1+α)、最坏 O(n)）：节点 + put；get/remove 是同样的遍历，resize 见 4.3
static final class Node<K, V> {
    final int hash; final K key; V value; Node<K, V> next;
    Node(int hash, K key, V value, Node<K, V> next) {
        this.hash = hash; this.key = key; this.value = value; this.next = next;
    }
}

public V put(K key, V value) {
    int h = key.hashCode(); h ^= h >>> 16;
    int i = h & (table.length - 1);
    for (Node<K, V> e = table[i]; e != null; e = e.next)
        if (e.hash == h && e.key.equals(key)) { V old = e.value; e.value = value; return old; }
    table[i] = new Node<>(h, key, value, table[i]);    // 头插
    if (++size > threshold) resize();                  // 2 倍扩容
    return null;
}
```

**机制与手写要点**：哈希用 `h = key.hashCode(); h ^= h >>> 16` 再 `(n-1) & h`；冲突用链表头插/尾插，删除要维护前驱；扩容 2 倍，可复用 `hash & oldCap` 拆 lo/hi；负载因子默认 0.75；null 单独处理或禁止；线程安全先问清面试官要不要（加锁/分段/CAS）。

**边界与代价**：手写版如果不做树化，最坏仍是 `O(n)`；如果不做 shrink，删除大量元素后桶数组浪费；如果不处理 `hashCode` 为负，`%` 会得到负下标（用 `&` 或 `Math.floorMod`）。面试时先写对，再主动说「生产环境我会用 `HashMap`，手写是为了展示原理」。

**实践与追问**：追问「为什么用头插」：`O(1)` 且实现简单；但并发扩容时头插会反转链表，JDK 7 的环就是这样来的。生产级实现用尾插 + lo/hi 拆分。

### 7.2 LRU 中的哈希角色

**结论**：LRU 需要两个 `O(1)`：**按 key 找节点** 和 **把节点移到最近使用/淘汰最旧**。哈希表负责前者，双向链表负责后者；只有哈希没有链表，无法知道「谁最旧」；只有链表没有哈希，查找要 `O(n)`。

**机制**：`HashMap<K, Node>` 负责「key → 节点」的 `O(1)` 定位；双向链表（head 最旧 ↔ tail 最新）负责 `O(1)` 调整顺序与淘汰。`get(k)`：哈希找到节点 → 从链表摘下 → 接到尾部；`put(k)`：存在则更新并移到尾部，不存在则新建节点接到尾部，超容量则删除头节点并同步从哈希表移除。

**边界与代价**：哈希表的 key 必须是不可变对象（8.1）；链表操作要在哈希表和链表两边保持一致（删除时两边都要删）；并发场景要加锁，或者用 `ConcurrentHashMap` + 并发链表（如 Caffeine 的 W-TinyLFU 更复杂）。完整实现见本主题第 13 篇设计题专题。

**实践与追问**：追问「为什么不用 `LinkedHashMap` 直接做」：可以，`accessOrder=true` + `removeEldestEntry` 就是标准答案；面试要求手写时，重点展示「哈希 + 双向链表」的协作，而不是背 API。

### 7.3 一致性哈希为什么不是普通哈希

**结论**：普通哈希 `h(key) % N` 在 `N` 变化时，几乎**所有 key** 的映射都会变；一致性哈希把节点和 key 映射到一个环上，增删一个节点只影响**相邻区间**的 key，迁移量约为 `K/N`。这就是「扩容时只搬少量数据」的来源。

普通哈希 `h(key) % N` 增删节点时约 `(N-1)/N` 的 key 要重映射；一致性哈希在环上顺时针找第一个节点，增加节点只迁移约 `1/(N+1)`，删除只影响该节点的区间。代价是负载均衡依赖虚拟节点（vnodes），实现要用环 + 有序结构（TreeMap/跳表）。

**机制**：把 `0~2^32-1` 想象成一个环，每个物理节点用多个虚拟节点（如 `node1#0..99`）的 hash 落在环上；key 的 hash 顺时针找到第一个虚拟节点，就归它。增加节点时，只有落在新节点区间内的 key 需要迁移。

**边界与代价**：虚拟节点越多，负载越均匀，但环上的路由表越大；一致性哈希不保证「绝对均匀」，只保证「期望均匀」；它也不解决热点 key——一个超热 key 仍然压在一个节点上，需要额外拆分。

**实践与追问**：Redis Cluster 没有用一致性哈希环，而是 **16384 个槽** + `CRC16(key) % 16384`，扩缩容时按槽迁移；这比环更好管理，但本质仍是「缩小迁移范围」。详见 [一致性哈希与数据分片](../distributed-systems/consistent-hashing-and-sharding.md)。

### 7.4 哈希在分库分表/分片中的用法

**结论**：分片的核心问题是「给定一个 key，稳定地找到它所属的库/表/节点」，哈希是最常用的映射方式；但**哈希分片会破坏范围查询**，且扩容时需要数据迁移，所以要配合「槽位」「一致性哈希」或「路由表」使用。

常见方案：取模 `hash(key) % N` 简单均匀但扩缩容几乎全量迁移；哈希槽（如 Redis Cluster 的 16384 槽）迁移以槽为单位、可控；一致性哈希增删节点迁移少但实现复杂、可能倾斜；范围分片对范围查询友好但有热点；路由表最灵活但本身要高可用。

**实践**：用户表按 `user_id` 哈希分 1024 张表，`table = user_id % 1024`；查询必须带 `user_id`，否则要扫全部分片。订单表按 `order_id` 哈希，但按 `user_id` 查询就麻烦，需要「基因法/索引表/异构索引」。Redis Cluster 的 16384 槽、Kafka 的 `murmur2(key) % partitions` 都是同一类思路：**用哈希把 key 稳定映射到有限分区**。

**边界与代价**：哈希分片对「热点 key」无解；对「跨分片事务/聚合」不友好；对「扩容」需要迁移。选分片键时优先「高基数、分布均匀、查询必带」的字段，避免用时间戳/状态这种低基数字段。

**实践与追问**：追问「为什么 Redis Cluster 用 16384 个槽而不是一致性哈希」：槽的数量固定、管理简单，迁移以槽为单位；16384 是作者根据心跳包大小和集群规模做的折中（槽位图 2KB）。追问「Kafka 为什么用 murmur2 而不是 Java hashCode」：murmur2 分布更均匀，且 Kafka 跨语言实现需要稳定；Java 的 `hashCode` 对某些 key 分布不好。

---

## 8. 使用边界：可变 key、契约与并发

### 8.1 可变对象做 key

**结论**：`HashMap` 用 `hashCode()` 决定桶、用 `equals()` 确认相等。如果 key 在放入后修改了参与 `hashCode` 的字段，它的 hash 变了，但节点还在旧桶里——`get` 会去新桶找，永远找不到，形成「幽灵条目」。

```java
// 可运行：修改 key 的字段后，map.get 返回 null
import java.util.*;

public class MutableKey {
    static final class Point {
        int x, y;
        Point(int x, int y) { this.x = x; this.y = y; }
        public boolean equals(Object o) { return o instanceof Point p && p.x == x && p.y == y; }
        public int hashCode() { return Objects.hash(x, y); }
        public String toString() { return "(" + x + "," + y + ")"; }
    }
    public static void main(String[] args) {
        Map<Point, String> map = new HashMap<>();
        Point p = new Point(1, 2);
        map.put(p, "value");
        p.x = 9;                                    // 修改参与 hashCode 的字段
        System.out.println(map.get(p));              // null
        System.out.println(map.containsKey(new Point(9, 2))); // false
        for (Point k : map.keySet())                 // 遍历仍能看到旧引用
            System.out.println(k + " -> " + map.get(k));      // (9,2) -> null
    }
}
// 输出：null / false / (9,2) -> null
```

**边界与代价**：不是所有字段都不能变——只有**参与 `equals/hashCode` 的字段**不能变。`String`、`Integer`、`enum`、组件本身不可变的 `record` 天然安全；`ArrayList`、`StringBuilder`、数组作为 key 时，内容可变，极易踩坑。即使 key 不可变，如果 `equals/hashCode` 只基于 identity（`Object` 默认），内容相同的两个对象也不会相等。

**实践与追问**：追问「为什么遍历还能看到它」：节点还在桶里，`keySet()` 遍历的是节点本身，不重新计算 hash；但 `map.get(k)` 会重新计算 hash，所以找不到。追问「怎么修」：用不可变对象做 key；必须用可变对象时，放入后不要再改参与 hash 的字段，或者改完后先 `remove` 再 `put`。

### 8.2 `equals`/`hashCode` 契约破坏

**结论**：`HashMap` 的正确性依赖两条契约：**`equals` 相等 → `hashCode` 必须相等**；**`hashCode` 相等不要求 `equals` 相等**。只重写一个、字段不一致、继承破坏对称性，都会让 map「看起来有，却取不到」。

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| `get` 返回 null，但遍历能看到 | 只重写 `equals`，没重写 `hashCode` → 两个相等对象 hash 不同，落在不同桶 | 同时重写，字段一致 |
| `containsKey` 为 true，`get` 为 null | value 本身是 null，或 key 的 hash 在插入后变了 | 用 `containsKey` 区分；key 不可变 |
| 两个「相等」对象都放进去 | `equals` 返回 false（字段不一致/类型不匹配） | 统一字段，检查 `instanceof` |
| 继承后对称性破坏 | 父类 `equals` 接受子类，子类 `equals` 不接受父类 | 用组合代替继承，或 `getClass()` 严格比较 |
| 数组 key 不相等 | 数组用 identity `equals/hashCode` | 用 `List` 包装或 `Arrays.equals/hashCode` |
| `double` 的 `-0.0`/`NaN` | `==` 与 `Double.compare` 语义不同 | 用 `Double.compare`/`Double.hashCode` |

**机制**：`HashMap#getNode` 先比 `hash`，再比 `==`，最后 `equals`。如果 `equals` 相等但 `hash` 不同，第一步就失败；如果 `hash` 相同但 `equals` 不一致，会当成不同 key，同一个桶里放两份。

**边界与代价**：`record` 自动生成正确的 `equals/hashCode`（JDK 16+），但组件本身可变时仍然不安全；Lombok/IDE 生成的代码要检查字段列表和 `getClass` 策略。`TreeMap` 不看 `hashCode`，看 `compareTo`，所以「`compareTo` 返回 0 但 `equals` 为 false」会让 `TreeMap` 丢元素（与 `HashMap` 的契约不同）。

**实践与追问**：追问「为什么 `equals` 相等必须 `hashCode` 相等」：哈希表先用 hash 定位桶，如果相等对象落在不同桶，就永远比不到 `equals`。追问「`hashCode` 相等但 `equals` 不等会怎样」：合法，只是碰撞，放在同一个桶里由 `equals` 区分；性能会下降，但正确性不受影响。

### 8.3 初始容量估算

**结论**：如果已知要放 `n` 个元素，初始容量应满足 `capacity * 0.75 >= n`，即 `capacity >= n / 0.75`；但 `HashMap` 会把容量向上取整到 2 的幂，所以实际容量往往比 `n/0.75` 更大。JDK 19+ 直接用 `HashMap.newHashMap(n)`，按「元素数」而不是「容量」计算。

| 写法 | 含义 | 放 100 个元素的结果 |
| --- | --- | --- |
| `new HashMap<>()` | 默认容量 16 | 扩容多次，最终 256 |
| `new HashMap<>(100)` | 100 当**容量** → `tableSizeFor(100)=128`，阈值 96 | 第 97 个触发扩容到 256 |
| `new HashMap<>((int) (100 / 0.75f) + 1)` | 134 当容量 → `tableSizeFor(134)=256`，阈值 192 | 不扩容 |
| `HashMap.newHashMap(100)`（JDK 19+） | 100 当**元素数** → `ceil(100/0.75)=134` → 256 | 不扩容 |

**机制**：`HashMap#calculateHashMapCapacity` 是 `ceil(numMappings / 0.75)`（源码 2563~2565 行），再走构造器的 `tableSizeFor`。`tableSizeFor` 把容量向上取整到 2 的幂，所以 134 → 256，实际容量是元素数的 2.56 倍。

**边界与代价**：容量不是越大越好。`HashMap` 的迭代成本是 `capacity + size`，容量过大时遍历变慢；内存也浪费。经验公式是「预期元素数 / 0.75 + 1」，但要注意 2 的幂取整的放大效应；如果元素数很小（比如 10 个），直接用默认容量反而更省。

**实践与追问**：追问「`new HashMap<>(100)` 和 `newHashMap(100)` 有什么区别」：前者把 100 当容量，表长 128，阈值 96，放 100 个会扩容一次；后者把 100 当元素数，算出 134，表长 256，阈值 192，放 100 个不扩容。追问「为什么 `new HashMap<>(100)` 不直接分配 100 个桶」：容量必须是 2 的幂，才能用掩码；100 会被向上取整到 128。

### 8.4 迭代顺序不稳定

**结论**：`HashMap` 不保证迭代顺序，而且顺序可能在扩容、树化、删除后变化；不同 JDK 版本、不同 hash 种子（其他语言）也可能不同。依赖顺序的代码是定时炸弹。

**机制**：迭代顺序 = 桶数组下标顺序 + 桶内链表顺序。扩容时元素被拆到 `j` 和 `j+oldCap`，整体顺序变化（JDK 8 桶内相对顺序保留）；树化不会改变桶内 `next` 链的遍历顺序（`TreeNode` 仍保留 `next/prev`），但删除/拆分可能改变链表结构；JDK 7 的头插还会反转链表。`LinkedHashMap` 用双向链表单独维护顺序，`TreeMap` 用排序保证顺序。

**边界与代价**：`HashMap` 的 `keySet()`/`entrySet()` 顺序在**同一次运行、不修改**时是稳定的；但跨进程、跨版本、扩容后都不保证。`String` 的 hash 是固定的，所以同一组 key 在不同 JVM 上的桶分布可能相同，但这不是契约。

**实践与追问**：追问「为什么 JDK 8 的 HashMap 遍历顺序和 JDK 7 不同」：JDK 7 头插 + 不同扰动，JDK 8 尾插 + lo/hi 拆分，桶内顺序变了。追问「怎么保证顺序」：用 `LinkedHashMap`（插入/访问序）或 `TreeMap`（排序），不要依赖 `HashMap`。

### 8.5 并发修改与 CME

**结论**：`HashMap` 的迭代器是 **fail-fast** 的：迭代过程中如果 map 被结构修改（put/remove），`modCount` 变化，迭代器在下一次 `next()` 时抛 `ConcurrentModificationException`。但这是「尽力检测」，不是并发安全保证。

```java
// 单线程也会 CME：迭代中直接 remove
Map<String, Integer> map = new HashMap<>(Map.of("a", 1, "b", 2));
for (String k : map.keySet()) {
    if (k.equals("a")) map.remove(k);   // 抛 ConcurrentModificationException
}
// 正确：用 Iterator.remove()，或 removeIf
map.keySet().removeIf("a"::equals);
```

**机制**：`HashMap` 的 `modCount` 在结构性修改时自增；`HashIterator#nextNode` 检查 `modCount != expectedModCount` 就抛 CME。`Iterator#remove` 会同步更新 `expectedModCount`，所以合法。

**边界与代价**：fail-fast 不是线程安全的替代品：多线程并发修改时，可能抛 CME，也可能**不抛**（检测不到），甚至丢数据。需要并发时用 `ConcurrentHashMap`，它的迭代器弱一致、不抛 CME。

**实践与追问**：追问「CME 能不能保证一定抛出」：不能，Javadoc 明说 fail-fast 是 best-effort；不能依赖它做正确性判断。追问「为什么 `modCount` 不是 volatile」：单线程容器不需要；跨线程可见性不在契约内。

### 8.6 JDK 7 头插环 vs JDK 8 尾插丢数据

**结论**：JDK 7 的 `HashMap` 在并发扩容时可能形成**环形链表**，导致 `get` 死循环、CPU 100%；JDK 8 改成尾插 + lo/hi 拆分，环没有了，但并发写仍然会**丢数据、size 不准、覆盖更新**。两者都不是线程安全的。

| 维度 | JDK 7 | JDK 8+ |
| --- | --- | --- |
| 插入方式 | 头插 | 尾插 |
| 扩容迁移 | `transfer` 逐个头插，链表反转 | lo/hi 拆分，保持相对顺序 |
| 并发扩容后果 | 可能成环 → `get` 死循环 | 不成环，但可能丢节点/覆盖 |
| 并发 put 后果 | 丢更新、size 错 | 丢更新、size 错 |
| 是否线程安全 | 否 | 否 |

**JDK 7 成环的机制**：线程 A、B 同时扩容。A 处理到节点 e，记下 `next = e.next` 后被挂起；B 完成扩容，链表被头插反转；A 恢复后按旧的 `next` 继续，把已经反转的节点再次头插，最终两个节点互相指向，形成环。之后任何 `get` 落到这个桶都会无限循环。

**JDK 8 丢数据的机制**：两个线程同时往同一个空桶 `put`，都读到 `null`，各自创建节点并写回，后写的覆盖先写的；或者一个线程扩容时复制了旧表，另一个线程的新插入不在复制范围内，扩容后丢失。JDK 8 没有环，但「不丢数据」仍然不成立。

**实践与追问**：追问「JDK 8 的 HashMap 并发安全吗」：不安全；`put` 的 `++size`、`modCount` 都不是原子操作，扩容也没有锁。追问「怎么修」：用 `ConcurrentHashMap`；或者外部加锁；不要试图用 `Collections.synchronizedMap` 包一层就以为高性能（它锁整个 map）。

**其他边界**：`HashMap` 允许 1 个 null key（`hash(null)=0` → `table[0]`）和 null value，但 `get` 返回 null 时分不清「没有」还是「值是 null」，要用 `containsKey`；`ConcurrentHashMap`/`Hashtable`/`Map.of` 不允许 null。序列化只保证键值对，不保证顺序；`computeIfAbsent` 的映射函数返回 null 时不插入，且不要在映射函数里修改同一个 map。

---

## 9. 复杂度陷阱与内存账本

### 9.1 为什么「平均 O(1)」不能承诺

**结论**：`O(1)` 有三种完全不同的口径：**期望 O(1)**（对随机哈希）、**摊还 O(1)**（对扩容）、**最坏 O(1)**（通用动态哈希表通常没有保证，静态完美哈希、Cuckoo 是例外）。通用链地址/开放寻址最坏是 `O(n)`，期望在均匀哈希下是 `O(1+α)`，摊还对扩容成立但单次仍可能 `O(n)`；面试里说「哈希表是 O(1)」而不加限定，是不严谨的。

**机制**：Java 的 `HashMap` 没有随机化，`String#hashCode` 固定，所以「期望」只对「非对抗性输入」成立；攻击者可以打破它。Redis/Python/Go 用随机种子，把期望建立在「攻击者不知道种子」上，但同一进程内种子固定，长期运行的对抗仍可能被探测。

**边界与代价**：即使平均 `O(1)`，常数也可能很大：哈希计算、缓存 miss、指针跳转、GC 都会影响实际性能。对 100 万个元素，`O(1)` 的链地址法可能比 `O(log n)` 的跳表慢，因为链表的 cache miss 更贵。

**实践与追问**：追问「那哈希表还能说 O(1) 吗」：可以说「期望 O(1)，最坏 O(n)；JDK 8+ 桶内树化后最坏 O(log n)」。把限定条件说清楚，比背结论更重要。

### 9.2 极端数据退化

常见退化场景：所有 key 同 hash / `hashCode()` 返回常量 → 单桶长链；key 都是 16 的倍数 → 小表全落 0 号桶；超长 String key → `hashCode`/`compareTo` 的 `O(L)` 成本；可变 key → `get` 找不到；负载因子过高或频繁扩容 → 冲突/毛刺。对策分别是：改 hash/加盐/限制输入、修复 `hashCode`、换混合更强的 hash、限制 key 长度、用不可变 key、预分配或渐进式 rehash。

### 9.3 内存开销：Node 32 字节 vs 开放寻址数组

**结论**：链地址法的每个节点是独立对象，JVM 对象头 + 字段对齐后，一个 `HashMap.Node` 在压缩指针下约 **32 字节**（64 位无压缩约 48 字节）；开放寻址只存「键引用 + 值引用」的连续数组，每槽 8 字节（压缩指针），在 0.5 负载因子下平均每元素约 16 字节。链地址法用「指针 + 对象头」换删除简单和负载因子可 >1。

**机制**：Node 的内存布局（64 位 HotSpot，压缩指针开启）：对象头 12 字节 + `int hash` 4 + `K key`/`V value`/`Node next` 三个引用 12 + 对齐填充 4 = **32 字节**。不开压缩指针时，引用 8 字节、对象头 16 字节，合计约 48 字节；`TreeNode` 还要加 `parent/left/right/prev/boolean red`，压缩指针下约 **64 字节**，源码注释说约为普通节点的两倍。

**100 万个元素的内存账（压缩指针，粗略）**：

| 结构 | 组成 | 估算 |
| --- | --- | --- |
| `HashMap` | 100 万 Node × 32B + 桶数组（容量约 2^21，每槽 4B） | 32MB + 8MB ≈ 40MB |
| 开放寻址（α=0.5） | 200 万槽 × (4B key + 4B value) | 16MB |
| 开放寻址（α=0.75） | 133 万槽 × 8B | 10.6MB |
| `TreeMap` | 100 万 Entry（key/value/left/right/parent/color） | 约 40~48MB |

**边界与代价**：以上只是「对象本身」，不含 key/value 对象、GC 头和碎片；实际堆占用通常更高。开放寻址省内存，但需要墓碑、负载因子低、删除成本高；链地址法多耗内存，但删除简单、负载因子可 >1、适合通用场景。性能也不只看渐进：缓存局部性（开放寻址通常更快）、哈希计算成本、扩容暂停、GC 压力和迭代成本（`capacity + size`）都会改变实际表现。

---

## 10. 高频追问集

**Q1：哈希表为什么能做到 O(1)？** A：数组随机访问 + 哈希映射到桶 + 冲突解决；均匀哈希、负载因子有界、hash 计算 O(1) 时是期望 O(1)，最坏 O(n)。

**Q2：HashMap 的容量为什么是 2 的幂？** A：用 `(n-1) & hash` 代替 `% n`，并让扩容的 lo/hi 拆分成立；代价是只取低位，所以需要 `h ^ (h >>> 16)` 扰动。

**Q3：为什么负载因子是 0.75？** A：时间与空间的折中；源码用泊松分布算过，0.75 下桶内节点数近似 λ=0.5，长度 8 的概率约 0.00000006。

**Q4：为什么树化阈值是 8，退化是 6，还要 64？** A：8 是正常哈希几乎达不到的泊松分位点；6 是滞回，避免 7/8 反复树化/退化；64 是小表先扩容，扩容比树化划算。

**Q5：链表转红黑树的条件是什么？** A：桶内节点数达到 8（`put` 路径是插入第 9 个时）且表长 ≥64，否则 `treeifyBin` 先扩容；扩容拆分时某侧 ≤6 退回链表。

**Q6：HashMap 的 hash 扰动为什么只异或一次？** A：JDK 7 用 `>>>20/>>>12/>>>7/>>>4` 多次移位混合，JDK 8 有红黑树兜底，选最便宜的一次异或把高位折到低位。

**Q7：String 的 hashCode 为什么用 31？** A：31 是奇质数，`31*h = (h<<5)-h` 可用移位实现，且短字符串不易溢出；它不是抗碰撞的，`"Aa"` 与 `"BB"` 同 hash（2112）。

**Q8：HashMap 扩容时需要重新计算 hash 吗？** A：不需要；`Node` 存了 hash，扩容只用 `hash & oldCap` 判断去 `j` 还是 `j+oldCap`，重算可能很贵且 key 可能已变。

**Q9：JDK 7 和 JDK 8 的 HashMap 有什么区别？** A：JDK 7 数组 + 链表、头插、扩容反转；JDK 8 加红黑树、尾插、lo/hi 拆分、懒初始化；JDK 7 并发扩容可能成环，JDK 8 不成环但会丢数据。

**Q10：HashMap 线程安全吗？** A：不安全；并发 `put` 会丢更新、size 不准，JDK 7 还可能成环死循环；用 `ConcurrentHashMap` 或外部同步。

**Q11：ConcurrentHashMap 怎么做到高并发？** A：JDK 8+ 空桶 CAS、非空桶 `synchronized` 锁桶头、扩容时多线程 `helpTransfer`；`get` 基本无锁，计数用 `baseCount + CounterCell`。

**Q12：开放寻址删除为什么要墓碑？** A：查找遇到空槽就停，直接置空会截断探测链；墓碑表示「继续探测」，插入可复用，定期 rehash 清理。

**Q13：哈希攻击是什么？怎么防？** A：构造大量同 hash 的键让哈希表退化成 O(n)，n 个键 O(n²)；防御靠限制输入规模、随机化哈希（SipHash/加盐）、升级 JDK 8+、监控。

**Q14：Java 为什么不做哈希随机化？** A：`String#hashCode` 是规范固定的公式，改了破坏兼容；JDK 选择树化兜底，JDK 21 的 `HashMap` 源码没有随机种子逻辑。

**Q15：一致性哈希和普通哈希的区别？** A：普通 `h(key)%N` 在 N 变化时几乎全量重映射；一致性哈希环 + 虚拟节点只迁移相邻区间，约 K/N。

**Q16：Redis 的 rehash 为什么是渐进式的？** A：单线程不能阻塞；双表 + `rehashidx`，每次操作搬一个桶，cron 补 1ms；代价是内存翻倍、实现复杂。

**Q17：Python dict 为什么能保证插入顺序？** A：紧凑布局：条目数组按插入顺序密集存放，索引数组只存下标；删除留 dummy，不移动其他条目，3.7 起成为语言保证。

**Q18：可变对象能做 HashMap 的 key 吗？** A：能放进去，但修改参与 `hashCode` 的字段后 `get` 找不到；用不可变对象（String/record/final 字段）做 key。

**Q19：初始容量怎么估？** A：`capacity >= n/0.75`，再向上取 2 的幂；JDK 19+ 用 `HashMap.newHashMap(n)`，注意 2 的幂取整会放大容量（100 → 256）。

---

## 11. 参考资料

**源码（本机 Corretto 21.0.6 `lib/src.zip` 解压核对）**：

- `HashMap.java`：`hash`（336）、`tableSizeFor`（377）、`putVal`（631）、`resize`（683）、`treeifyBin`（761）、`TreeNode#split`（2297）、`TreeNode#removeTreeNode`（2189）、`tieBreakOrder`（2058）、`newHashMap`（2580，return 于 2584）、`calculateHashMapCapacity`（2563）。
- `ConcurrentHashMap.java`：`spread`（696）、`putVal`（1010）、`initTable`（2291）、`helpTransfer`、`transfer`、`addCount`。
- `LinkedHashMap.java`：`afterNodeAccess`（336）、`afterNodeInsertion`（322）、`removeEldestEntry`（604）、`putMode`（330~333）。
- `String.java`：`hashCode`（2358）、`hash`/`hashIsZero`（174~180）；`StringLatin1.java#hashCode`（187）；`ArraysSupport.java#signedHashCode`（214）。
- `Objects.java#hash`（132）；`Arrays.java#hashCode(Object[])`。

**Redis 7.2**：`dict.c` 的 `dictRehash`（295）、`_dictRehashStep`（414）、`_dictExpandIfNeeded`（1405）、`dictScanDefrag`（1300）；`server.c` 的 `htNeedsResize`（593）、`databasesCron`（1049）；`server.h` 的 `HASHTABLE_MIN_FILL`（201）；`siphash.c`（SipHash 1-2）。

**Go 1.23 / 1.24**：`runtime/map.go` 的 `hmap`（109）、`bmap`（143）、`hash0`（116）、`overLoadFactor`（1183）；`internal/abi/map.go` 的 `MapBucketCount = 1 << 3`；Go 1.24 Release Notes（Swiss Tables）。

**论文 / 标准 / 文章**：

- Crosby & Wallach, *Denial of Service via Algorithmic Complexity Attacks*, USENIX Security 2003；CERT VU#903934（2011）；Microsoft MS11-100（2011）。
- PEP 456, *Secure and interchangeable hash algorithm*, Python 3.4；Python 3.6 What's New 的 *New dict implementation*。
- Knuth, *TAOCP Vol. 3*（线性探测/双重哈希分析）；CLRS, *Introduction to Algorithms*（哈希表、通用哈希）。
- Redis 官方文档：`SCAN`；Go 1.24 Release Notes：*a new builtin map implementation based on Swiss Tables*。

**库内延伸阅读**：

- [数组、链表与双指针](arrays-linked-lists-and-two-pointers.md)、[字符串算法](string-algorithms.md)、[进阶数据结构](advanced-data-structures.md)、[概率数据结构与大规模数据](probabilistic-and-large-scale-data.md)。
- [HashMap 源码深度](../backend/java/collections/hashmap-source-deep-dive.md)、[哈希契约与键设计](../backend/java/collections/hash-contract-and-special-maps.md)。
- [Redis 数据结构与编码](../redis/data-structures-and-encodings.md)、[一致性哈希与数据分片](../distributed-systems/consistent-hashing-and-sharding.md)。

---

## 附：一页速记

| 主题 | 一句话 |
| --- | --- |
| 模型 | 数组 + 哈希函数 + 冲突解决；`O(1)` 是期望，不是最坏 |
| 三个前提 | 均匀哈希、负载因子有界、hash 计算 `O(1)`；打破任一就退化 |
| Java hash | `h ^ (h >>> 16)`；容量 2 的幂；`(n-1) & h` |
| String hash | `31*h + c`；`"Aa"`=`"BB"`=2112；缓存 `hash` + `hashIsZero` |
| 冲突 | 链表（简单、删除易）vs 开放寻址（缓存好、需墓碑） |
| 树化 | 8 / 6 / 64；`put` 第 9 个触发；删除按树结构退化 |
| 扩容 | 0.75；2 倍；lo/hi 按 `hash & oldCap` 拆；摊还 `O(1)` |
| Redis | 双表 + `rehashidx` 渐进式；负载因子 1.0；SipHash |
| CHM | CAS 空桶 + `synchronized` 桶头 + `helpTransfer` |
| 哈希攻击 | 同 hash 键 → `O(n²)`；树化缓解；随机化/限流防御 |
| LRU | 哈希定位 + 双向链表调序；`LinkedHashMap(accessOrder=true)` |
| 一致性哈希 | 环 + 虚拟节点；增删只迁移 `K/N` |
| 边界 | 不可变 key、`equals/hashCode` 同时重写、初始容量、顺序不稳定、非线程安全 |
| 内存 | `Node` 约 32B（压缩指针）；开放寻址每槽 8B；树节点约 2 倍 |
