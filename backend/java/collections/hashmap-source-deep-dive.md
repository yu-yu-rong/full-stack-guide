# HashMap 源码深度：hash 扰动、put/resize 走读、树化阈值与红黑树

> 一句话概括：HashMap 的 O(1) 是「hash 扰动 + 2 的幂掩码 + 链表/红黑树兜底」三层机制叠出来的承诺——
> 本文以 JDK 21 源码逐段走读 put / resize / treeify / compute，推导每个阈值的来历，并说清这些承诺在什么输入下失效、代价由谁承担。

预计阅读时间：大约 145 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 **JDK 21（LTS）** 源码为主基线；JDK 8 是分水岭（树化、Map 默认方法、Stream），JDK 7/8 差异单独注明；JDK 9+ 特性注明引入版本；**JDK 25 为当前最新 LTS**（2025-09 发布）。本机源码：JDK 21 `/Users/rongyu/Library/Java/JavaVirtualMachines/corretto-21.0.6/Contents/Home/lib/src.zip`（内部路径 `java.base/java/util/…`）、JDK 8 `/Library/Java/JavaVirtualMachines/jdk1.8.0_202.jdk/Contents/Home/src.zip`（`java/util/…`）、JDK 11（corretto-11.0.24）与 JDK 23（openjdk-23.0.2）同目录规律；JDK 7 源码本机没有，对照 GitHub `openjdk/jdk7u`（当前 master 与 2011-04 历史提交）核实。示例均在 JDK 21（`java Demo.java` 单文件运行，反射示例加 `--add-opens java.base/java.util=ALL-UNNAMED`）与 JDK 8（`javac` + `java`）编译运行通过，运行环境随文标注。源码锚点用 `类名#方法名`。HashMap 并发不安全的时序与 ConcurrentHashMap 源码一律见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)，本篇不复述。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.4、2.1~2.3、3.1~3.2、4.1、5.2、6.1~6.2、8.1、12 | 底层结构、hash 与容量结论、put/resize 流程图、null、选型表 |
| 中级（1~3 年） | 全部，重点 2.4、3.3~3.5、4.2~4.6、5、6.3~6.6、7 | putVal/resize 逐段源码、树化全流程、compute 家族实现 |
| 高级（3 年+） | 1.2、4.3~4.5、5.4~5.5、6.4~6.7、7.4~7.6、9.2~9.3、10、11 | 版本差异、树内查找退化、modCount 检查、序列化重建、容量治理 |
| 选型/架构 | 3.5、5.5、6.7、7.6、11、12、13 | 预分配策略、树化的权衡边界、映射函数纪律、五容器选型 |

目录：

1. 结构演进：Entry[] → Node[] + 红黑树
2. hash 扰动与 2 的幂容量
3. 构造与初始容量
4. putVal 走读（JDK 21 逐段）
5. resize 走读：lo/hi 链迁移
6. 树化与退化：8 / 6 / 64 与红黑树
7. get / remove 与 compute 家族
8. null 与相等性
9. 视图与迭代
10. 序列化与克隆
11. 性能与容量工程
12. 选型：HashMap 与它的邻居们
13. 高频追问集
14. 参考资料

---

## 1. 结构演进：Entry[] → Node[] + 红黑树

### 1.1 三代结构对照

**结论**：HashMap 的底层是**桶数组 + 桶内链表**，JDK 8 起在链表过长时把桶升级为**红黑树**；JDK 7 → 8 的变化不只是「加了树」，插入方向、扩容迁移、建表时机全部重写。JDK 21 的主体结构与 JDK 8 一致，差异在方法签名与工具方法（见 4.6、3.3、10.2）。

| 维度 | JDK 7（初版） | JDK 8+（含 21） |
| --- | --- | --- |
| 桶数组 | `Entry[] table` | `Node[] table` |
| 桶内结构 | 链表 | 链表 + 红黑树（`TreeNode`） |
| 节点字段 | `Entry{key, value, next, hash}` | `Node{hash, key, value, next}` |
| 插入方向 | **头插**（`createEntry` 把新节点放桶头） | **尾插**（`putVal` 沿链表走到尾） |
| 扩容迁移 | `transfer`：重新 `indexFor` + 头插，链表反转 | `resize`：按 `e.hash & oldCap` 拆 lo/hi 链，保序 |
| 哈希扰动 | `h ^= (h>>>20)^(h>>>12)`，再 `h ^ (h>>>7)^(h>>>4)`（4 次移位） | `h ^ (h>>>16)`（1 次移位） |
| 建表时机 | 构造器里 `table = new Entry[capacity]` | 构造只算阈值，**首次 put 才 resize 建表** |
| null key | `putForNullKey` 特殊分支，固定 `table[0]` | `hash(null) = 0`，统一走 `tab[0]` |
| 树化 | 无 | 链长触发 8 / 退化 6 / 表长门槛 64（第 6 章） |
| 并发事故 | 扩容头插可能成环 → get 死循环 | 不成环，但覆盖丢数据、size 不准 |

并发事故的完整时序与最小复现见 [并发容器与阻塞队列 §1](../concurrency/concurrent-collections.md)，本篇只记结论：**尾插修复的是成环，不是线程安全**。

### 1.2 JDK 7 源码证据：头插与构造即分配

以下片段对照 GitHub `openjdk/jdk7u` 仓库 2011-04 提交（`d2b1e20`，约当 JDK 7 初版）核实：

```java
// JDK 7 HashMap#transfer（源码原文）：头插法，链表反转
void transfer(Entry[] newTable) {
    Entry[] src = table;
    int newCapacity = newTable.length;
    for (int j = 0; j < src.length; j++) {
        Entry<K,V> e = src[j];
        if (e != null) {
            src[j] = null;
            do {
                Entry<K,V> next = e.next;
                int i = indexFor(e.hash, newCapacity);
                e.next = newTable[i];   // ① 新节点指向新桶当前头
                newTable[i] = e;        // ② 自己成为新桶头
                e = next;
            } while (e != null);
        }
    }
}

// JDK 7 HashMap#addEntry（源码原文）：先头插建节点，再判断扩容
void addEntry(int hash, K key, V value, int bucketIndex) {
    Entry<K,V> e = table[bucketIndex];
    table[bucketIndex] = new Entry<>(hash, key, value, e);  // 头插
    if (size++ >= threshold)
        resize(2 * table.length);
}

// JDK 7 HashMap(int, float)（节选）：构造器里直接分配数组
int capacity = 1;
while (capacity < initialCapacity)
    capacity <<= 1;
this.loadFactor = loadFactor;
threshold = (int)(capacity * loadFactor);
table = new Entry[capacity];   // 构造即分配
```

**版本细节（容易被面试资料带偏）**：「JDK 7 构造即分配」对 **7 初版**成立；`openjdk/jdk7u` 当前 master（含 7u6 及之后更新）已改为 `EMPTY_TABLE` 占位 + 首次 put 时 `inflateTable` 建表，`addEntry` 也加了「`size >= threshold` **且桶非空**才扩容」的前置判断，`transfer` 变成 `transfer(newTable, rehash)` 两参。同一批 7u6 更新还引入了针对 String 键的 alternative hashing（默认关闭），JDK 8 将其移除改用树化——这段来龙去脉归 [哈希契约与键设计 §5.3](hash-contract-and-special-maps.md)，本篇不展开。另一个细节：7 初版 `Entry.hash` 是 `final`，jdk7u 当前源码改为非 final（`transfer` 在 rehash 时会重算 `e.hash`），JDK 8/21 的 `Node.hash` 又是 `final`。

### 1.3 节点三件套：Node / LinkedHashMap.Entry / TreeNode

**结论**：JDK 8+ 的桶里只有一种基础节点 `Node`；`TreeNode` 通过继承 `LinkedHashMap.Entry` 同时具备「链表节点 + 双向链表钩子 + 红黑树节点」三重身份，这样同一个桶可以在链表/树两种形态间转换而不丢遍历顺序。

```java
// HashMap.Node（JDK 21，源码原文）
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;
    final K key;
    V value;
    Node<K,V> next;
    // 其余 getKey/getValue/setValue/toString/hashCode/equals 均为 final 方法，与桶逻辑无关
}

// LinkedHashMap.Entry（JDK 21，源码原文）
static class Entry<K,V> extends HashMap.Node<K,V> {
    Entry<K,V> before, after;   // 贯穿全表的双向链表（插入序/访问序）
    Entry(int hash, K key, V value, Node<K,V> next) {
        super(hash, key, value, next);
    }
}

// HashMap.TreeNode（JDK 21，字段声明原文）
static final class TreeNode<K,V> extends LinkedHashMap.Entry<K,V> {
    TreeNode<K,V> parent;  // red-black tree links
    TreeNode<K,V> left;
    TreeNode<K,V> right;
    TreeNode<K,V> prev;    // needed to unlink next upon deletion
    boolean red;
}
```

```mermaid
flowchart TD
    N["HashMap.Node<br/>hash · key · value · next<br/>（实现 Map.Entry）"] --> E["LinkedHashMap.Entry<br/>+ before · after"]
    E --> T["HashMap.TreeNode<br/>+ parent · left · right · prev · red"]
    N -.->|"桶内链表用 next 串联"| B["桶 tab[i]"]
    T -.->|"树化后仍保留 next/prev 链<br/>迭代顺序不变"| B
```

**机制**：`TreeNode extends LinkedHashMap.Entry` 不是随手写的——类注释原文：*Extends LinkedHashMap.Entry (which in turn extends Node) so can be used as extension of either regular or linked node*。于是 LinkedHashMap 的桶树化后，`before/after` 双向链表照常工作；`next/prev` 链在树化、split、untreeify 时都**保持相对顺序**（implementation notes 原文：*we keep them in the same relative access/traversal order (i.e., field Node.next) to better preserve locality*）。三个钩子 `afterNodeAccess/afterNodeInsertion/afterNodeRemoval` 在 HashMap 里是空方法，调用点见 4.5，实现归 [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)。

**澄清一个高频以讹传讹**：**HashMap 没有 `TreeBin` 类**。JDK 8/21 的 `HashMap.java` 全文 grep 不到 `TreeBin`/`lockState`；树桶的桶头就是**根 TreeNode 本身**，由 `TreeNode#moveRootToFront` 保证（见 6.5）。带 `lockState` 读写锁状态的 `TreeBin`（`WRITER=1 / WAITER=2 / READER=4`，已对照 JDK 21 源码核实）是 **ConcurrentHashMap** 的内部类，它才需要「包一层根 + 锁状态」来支持并发读写，见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)。面试把 TreeBin 安到 HashMap 头上是常见错误。

### 1.4 关键字段与类 Javadoc 的承诺

| 字段（JDK 21） | 修饰 | 含义 | 备注 |
| --- | --- | --- | --- |
| `table` | `transient` | 桶数组，首次使用才初始化，长度恒为 2 的幂 | 序列化不写它（第 10 章） |
| `entrySet` | `transient` | 缓存的 entrySet 视图 | keySet/values 的缓存字段在 `AbstractMap` |
| `size` | `transient` | 键值对个数 | 普通 int，并发下丢失更新 |
| `modCount` | `transient` | 结构性修改次数 | fail-fast 与 compute 家族的检查依据 |
| `threshold` | 非 transient（`@serial`） | 下次扩容的 size 阈值 = capacity × loadFactor | **表未建时暂存初始容量**（3.1） |
| `loadFactor` | `final`（`@serial`） | 负载因子，默认 0.75f | 构造后不可变 |

类 Javadoc 的三段承诺（原文，面试可直接引用）：

> *This implementation provides constant-time performance for the basic operations (`get` and `put`), assuming the hash function disperses the elements properly among the buckets.*

> *Iteration over collection views requires time proportional to the "capacity" of the `HashMap` instance (the number of buckets) plus its size (the number of key-value mappings).*

> ***Note that this implementation is not synchronized.***

**边界/代价**：三句话各有一个前提——① O(1) 的前提是 **hash 分散均匀**，劣质 hashCode 或碰撞攻击会退化（第 6 章兜底到 O(log n)）；② 遍历成本是 **capacity + size** 而不是 size，`new HashMap<>(1<<20)` 只放 10 个元素，遍历也要扫一百万个空桶（9.2）；③ 「不是同步的」意味着并发写必须外部同步或换容器，fail-fast 只是**尽力而为的 bug 检测**（Javadoc 原文：*the fail-fast behavior of iterators should be used only to detect bugs*），不是安全保证。

**追问：为什么 size 不是 volatile？** 单线程容器不需要可见性开销；并发可见性与原子性由 ConcurrentHashMap 的 `baseCount + CounterCell` 解决（见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)）。`modCount` 同理——它连「尽力检测」都不保证跨线程可靠，详见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。

---

## 2. hash 扰动与 2 的幂容量

### 2.1 hash(key)：一次异或，高位下折

**结论**：`HashMap#hash` 把 `hashCode()` 的**高 16 位异或进低 16 位**，让高位也参与桶定位；null key 固定返回 0。JDK 8 与 21 的实现完全相同。

```java
// HashMap#hash（JDK 21，源码原文；JDK 8 逐字相同）
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

**机制**：桶定位是 `(n - 1) & hash`，表长 n ≤ 65536 时掩码只覆盖低 16 位，**高 16 位完全被丢弃**。若一批 key 的 hashCode 只在高位有差异，不扰动就会全部落进同一个桶。方法 Javadoc 原文：

> *Because the table uses power-of-two masking, sets of hashes that vary only in bits above the current mask will always collide. (Among known examples are sets of Float keys holding consecutive whole numbers in small tables.) So we apply a transform that spreads the impact of higher bits downward.*

为什么选「一次移位 + 一次异或」而不是更复杂的混合？Javadoc 接着解释：常见 hash 已经分布得不错，且大碰撞集有树兜底，所以用**最便宜**的方式减少系统性损失（*we just XOR some shifted bits in the cheapest possible way to reduce systematic lossage*）。对比 JDK 7 的 4 次移位（`>>>20 / >>>12 / >>>7 / >>>4`），JDK 8 的简化是「树化兜底」换来的底气。

### 2.2 可运行示例：高位差异键的桶分布

构造一组 `hashCode = id << 16`（低 16 位全 0）的 key，观察扰动前后在容量 16 的表里的桶号（JDK 21.0.6 运行通过）：

```java
// HashSpreadDemo.java（节选）：完整文件见 /tmp/cxb-collections/hashmap/
static final class HiBitKey {
    final int id;
    HiBitKey(int id) { this.id = id; }
    @Override public int hashCode() { return id << 16; }
    @Override public boolean equals(Object o) { return o instanceof HiBitKey k && k.id == id; }
}
static int spread(int h) { return h ^ (h >>> 16); }   // 复刻 HashMap#hash
// main：对 id = 0..7 打印 h、h&15、spread(h)、spread(h)&15
```

```text
table.length = 16，掩码 n-1 = 15
key   hashCode     hashCode&15  spread         spread&15
k0    0            0            0              0
k1    65536        0            65537          1
k2    131072       0            131074         2
k3    196608       0            196611         3
k4    262144       0            262148         4
k5    327680       0            327685         5
k6    393216       0            393222         6
k7    458752       0            458759         7
```

不扰动：8 个 key 全落 0 号桶；扰动后：均匀分散到 0~7 号桶。

**边界（Javadoc 点名的 Float 例子，实测）**：扰动只把高 16 位折进低 16 位，**差异在 16 + log₂n 位之上的仍然救不回来**。连续整数的 Float key（`Float.hashCode` 就是 IEEE 754 位模式）差异在指数位（bit 23 以上），容量 16 只看低 4 位——扰动后依旧全碰撞；容量 65536 看低 16 位才分散（临时对照示例 FloatMaskDemo，JDK 21 运行通过）：

```text
key    hashCode     raw&15     spread&15    spread&65535
1.0f   1065353216   0          0            16256
2.0f   1073741824   0          0            16384
3.0f   1077936128   0          0            16448
4.0f   1082130432   0          0            16512
5.0f   1084227584   0          0            16544
6.0f   1086324736   0          0            16576
7.0f   1088421888   0          0            16608
8.0f   1090519040   0          0            16640
```

**实践/追问**：扰动是「缓解劣质 hash」的廉价手段，**不是安全机制**——hashCode 完全相同的键（碰撞攻击）扰动后依然相同，兜底靠树化（6.7，[哈希契约与键设计 §5](hash-contract-and-special-maps.md)）。追问「为什么右移 16 位而不是 8 位/20 位」：16 正好是 int 的一半，一次异或让高低两半都参与低位运算，是覆盖率与成本的最简平衡；JDK 7 的多次移位在没有树兜底的时代追求更充分的混合，JDK 8 有了树就退回到最便宜的一次。

### 2.3 (n-1)&hash 为什么等价取模

**结论**：容量 n 是 2 的幂时，`hash % n == (n - 1) & hash`（对负数 hash 也成立），位运算比取模指令便宜得多；这是「容量必须 2 的幂」的第一动机。

**机制**：n = 2ᵏ 时 `n - 1` 的二进制是低 k 位全 1（如 16-1 = `0b1111`），按位与恰好保留 hash 的低 k 位——这正是模 2ᵏ 的余数。负数也不例外：补码表示下 `-1 & 15 == 15`，而 `-1 % 16 == -1`（Java 取模符号跟随被除数），**掩码版天然落在 [0, n-1]**，连取绝对值都省了。JDK 7 的 `indexFor(h, length)` 就是 `h & (length-1)`，同款。

| hash（十进制） | hash 二进制（低 8 位） | & 15 | % 16 |
| --- | --- | --- | --- |
| 17 | `00010001` | 1 | 1 |
| 33 | `00100001` | 1 | 1 |
| -1 | `11111111` | 15 | -1（掩码版更合理） |

**边界/代价**：等价的前提是 **n 为 2 的幂**——这也是 `tableSizeFor` 存在的理由（2.4）。代价是桶号只由低位决定，对「低位规律性强」的 hash（等差数列、位模式）不友好，需要扰动 + 好 hashCode 配合；2.2 的 Float 例子就是低位救不回来的情形。

### 2.4 tableSizeFor：位运算推导

**结论**：`tableSizeFor(cap)` 把任意初始容量向上取整到 2 的幂（已是 2 的幂则原样返回），上限 `MAXIMUM_CAPACITY = 1 << 30`。JDK 8 用 5 次「无符号右移 + 或」，JDK 21 改用 `Integer.numberOfLeadingZeros`，结果完全一致。

```java
// HashMap#tableSizeFor（JDK 8，源码原文）
static final int tableSizeFor(int cap) {
    int n = cap - 1;
    n |= n >>> 1;
    n |= n >>> 2;
    n |= n >>> 4;
    n |= n >>> 8;
    n |= n >>> 16;
    return (n < 0) ? 1 : (n >= MAXIMUM_CAPACITY) ? MAXIMUM_CAPACITY : n + 1;
}

// HashMap#tableSizeFor（JDK 21，源码原文）
static final int tableSizeFor(int cap) {
    int n = -1 >>> Integer.numberOfLeadingZeros(cap - 1);
    return (n < 0) ? 1 : (n >= MAXIMUM_CAPACITY) ? MAXIMUM_CAPACITY : n + 1;
}
```

**机制（JDK 8 写法的推导）**：目标是把「最高位 1 以下全部填 1」再 +1。以 cap = 100 为例，`n = 99 = 0b1100011`：

| 步骤 | 运算 | 结果（二进制） | 效果 |
| --- | --- | --- | --- |
| 初始 | `n = cap - 1` | `0000…01100011` | 最高位 1 在 bit6 |
| 1 | `n \|= n >>> 1` | `0000…01110011` | 最高位向右「感染」1 位 |
| 2 | `n \|= n >>> 2` | `0000…01111111` | 再感染 2 位，bit6~bit0 已全 1 |
| 3 | `n \|= n >>> 4` | 不变 | 覆盖 8 位窗口 |
| 4 | `n \|= n >>> 8` | 不变 | 覆盖 16 位窗口 |
| 5 | `n \|= n >>> 16` | 不变 | 覆盖 32 位窗口 |
| 返回 | `n + 1` | `0000…10000000` = 128 | 2 的幂 |

1+2+4+8+16 = 31，五次移位后任意 32 位 int 的最高位 1 以下必然全 1。**先减 1** 是为了让「恰好 2 的幂」的输入不翻倍：cap = 16 时 n = 15，填 1 后 +1 仍是 16。`n < 0` 分支处理 cap ≤ 0（cap = 0 时 n = -1，返回 1）。JDK 21 写法等价：`numberOfLeadingZeros(cap-1)` 数出前导零个数，`-1 >>> 前导零数` 直接得到「低位全 1」掩码。

**可运行对拍**（TableSizeForDemo.java，JDK 21 运行通过；两种写法逐值对比）：

```text
cap          jdk8-style     jdk21-style
0            1              1
1            1              1
3            4              4
5            8              8
15           16             16
16           16             16
17           32             32
100          128            128
1000         1024           1024
1073741823   1073741824     1073741824
1073741825   1073741824     1073741824
2147483647   1073741824     1073741824
两种写法抽样对拍不一致次数 = 0
```

**边界/代价**：超过 `1 << 30` 一律钳到 `1 << 30`（数组长度极限与 `Integer.MAX_VALUE` 之间的安全边界）；容量翻倍到 `1 << 30` 后 `threshold = Integer.MAX_VALUE`，**不再扩容**（5.1）。追问「为什么不用 `Integer.highestOneBit(cap) << 1`」：那会把恰好 2 的幂的输入翻倍，且 cap = 0/负数要另处理；减 1 填 1 加 1 的写法一个表达式覆盖所有边界。

---

## 3. 构造与初始容量

### 3.1 构造器不建表：threshold 的双重身份

**结论**：JDK 8+ 的 `HashMap(int, float)` **不分配数组**，只把 `tableSizeFor(initialCapacity)` 的结果暂存在 `threshold` 字段里；首次 `put` 触发 `resize()` 才真正建表。`threshold` 因此有双重身份：建表前 = 初始容量，建表后 = 扩容阈值。

```java
// HashMap(int, float)（JDK 21，源码原文；JDK 8 相同）
public HashMap(int initialCapacity, float loadFactor) {
    if (initialCapacity < 0)
        throw new IllegalArgumentException("Illegal initial capacity: " + initialCapacity);
    if (initialCapacity > MAXIMUM_CAPACITY)
        initialCapacity = MAXIMUM_CAPACITY;
    if (loadFactor <= 0 || Float.isNaN(loadFactor))
        throw new IllegalArgumentException("Illegal load factor: " + loadFactor);
    this.loadFactor = loadFactor;
    this.threshold = tableSizeFor(initialCapacity);   // 容量暂存在 threshold
}

// HashMap()（JDK 21，源码原文）：只设 loadFactor，其余字段默认
public HashMap() {
    this.loadFactor = DEFAULT_LOAD_FACTOR; // all other fields defaulted
}
```

`threshold` 字段的注释把双重身份写明了（原文）：*Additionally, if the table array has not been allocated, this field holds the initial array capacity, or zero signifying DEFAULT_INITIAL_CAPACITY.*

**可运行验证**（TableSizeForDemo.java，反射读 `table` 字段，JDK 21 + `--add-opens` 运行通过）：

```text
new HashMap<>(64) 构造后 table.length = 0     ← table 还是 null
put 一次后 table.length = 64
默认 map 放 12 个后 table.length = 16          ← 阈值 12，++size > threshold 不成立
再放第 13 个后 table.length = 32               ← 13 > 12，扩容
```

**机制**：首次 put 走 `resize()` 的「oldCap == 0 && oldThr > 0」分支：`newCap = oldThr`（暂存的容量），再算 `newThr = newCap × loadFactor`（5.1）。无参构造则走默认分支 16/12。

**边界/代价**：懒加载让「构造了但没用」的 map 零数组开销；代价是 `threshold` 语义随生命周期变化，读源码时容易误判。`loadFactor` 是 `final`，构造后不可改；非法值（≤0 或 NaN）在构造期就抛 `IllegalArgumentException`，**负容量也抛**（不是钳到 0）。

### 3.2 loadFactor 0.75：Javadoc 原文

**结论**：0.75 是空间与时间的经验折中，类 Javadoc 原文：

> *As a general rule, the default load factor (.75) offers a good tradeoff between time and space costs. Higher values decrease the space overhead but increase the lookup cost (reflected in most of the operations of the `HashMap` class, including `get` and `put`).*

**机制**：负载因子决定「装到多满才扩容」。调高（如 1.0）省空间但桶内节点更多、查找更慢、树化概率上升；调低（如 0.5）查找快但浪费一半空间、扩容更频繁。0.75 下桶内节点数近似服从 λ≈0.5 的泊松分布——这是树化阈值 8 的推导前提（6.2）。Javadoc 还给出免扩容的充分条件（原文）：*If the initial capacity is greater than the maximum number of entries divided by the load factor, no rehash operations will ever occur.*

**边界/代价**：0.75 不是数学最优解，是「桶数组按 2 的幂增长」约束下的工程选择；自定义 loadFactor 会破坏泊松假设（阈值 8 的概率推导不再成立），一般没有理由改它。

### 3.3 HashMap(Map) 与 putAll：预扩公式的版本差异

**结论**：`HashMap(Map)` 构造与 `putAll` 都走 `putMapEntries`，按源 map 的 size 预扩；**JDK 8 与 21 的预扩公式不同**，边界输入下建出的表长不一样。

```java
// HashMap#putMapEntries（JDK 8，节选）
if (table == null) { // pre-size
    float ft = ((float)s / loadFactor) + 1.0F;
    int t = ((ft < (float)MAXIMUM_CAPACITY) ? (int)ft : MAXIMUM_CAPACITY);
    if (t > threshold)
        threshold = tableSizeFor(t);
}
else if (s > threshold)
    resize();                          // 已建表：只扩一次

// HashMap#putMapEntries（JDK 21，节选）
if (table == null) { // pre-size
    double dt = Math.ceil(s / (double)loadFactor);
    int t = ((dt < (double)MAXIMUM_CAPACITY) ? (int)dt : MAXIMUM_CAPACITY);
    if (t > threshold)
        threshold = tableSizeFor(t);
} else {
    // Because of linked-list bucket constraints, we cannot
    // expand all at once, but can reduce total resize
    // effort by repeated doubling now vs later
    while (s > threshold && table.length < MAXIMUM_CAPACITY)
        resize();                      // 已建表：循环翻倍
}
```

**可运行对照**（临时对照示例 PreSizeDemo，同一份代码分别跑 JDK 21 与 JDK 8u202）：

```text
                          JDK 21    JDK 8
new HashMap<>(12 项 map)    16        32     ← 12/0.75=16：21 取 ceil=16；8 加 1.0F=17 → 32
new HashMap<>(100 项 map)   256       256
16 表 putAll(100 项)        256       256
```

**边界/代价**：JDK 8 的 `+1.0F` 在 `s/loadFactor` 恰好是 2 的幂时多翻一倍（12 项 → 32 而不是 16）；JDK 21 改 `Math.ceil` 后更精确。已建表时 JDK 8 只 resize 一次、JDK 21 循环翻倍——后者把「多次小扩容」合并成「现在多扩几次」，总搬迁量更小（注释原文解释了动机）。追问「`new HashMap<>(otherMap)` 的容量怎么定」：按 `ceil(other.size()/0.75)` 向上取 2 的幂（JDK 21），不是 other 的表长。

### 3.4 newHashMap（JDK 19）：按元素数预分配

**结论**：JDK 19 新增 `HashMap.newHashMap(int numMappings)`（`@since 19`，已对照 JDK 21 源码核实），按**预期元素数**而不是容量预分配，内部 `calculateHashMapCapacity = ceil(numMappings / 0.75)` 再走构造器的 `tableSizeFor`。同批还有 `LinkedHashMap.newLinkedHashMap`、`HashSet.newHashSet`、`WeakHashMap.newWeakHashMap` 等。

```java
// HashMap#calculateHashMapCapacity / #newHashMap（JDK 21，源码原文）
/** @since 19 */
static int calculateHashMapCapacity(int numMappings) {
    return (int) Math.ceil(numMappings / (double) DEFAULT_LOAD_FACTOR);
}

/** @since 19 */
public static <K, V> HashMap<K, V> newHashMap(int numMappings) {
    if (numMappings < 0) {
        throw new IllegalArgumentException("Negative number of mappings: " + numMappings);
    }
    return new HashMap<>(calculateHashMapCapacity(numMappings));
}
```

**可运行对照**（TableSizeForDemo.java，JDK 21 运行通过）：

```text
new HashMap<>(100) 首次 put 后 table.length = 128
new HashMap<>(100) 放 100 个后 table.length = 256（第 97 个 put 时从 128 扩容）
HashMap.newHashMap(100) 首次 put 后 table.length = 256
HashMap.newHashMap(100) 放 100 个后 table.length = 256（从未扩容）
```

`new HashMap<>(100)`：100 被当**容量** → `tableSizeFor(100)=128`，阈值 96，放第 97 个就扩容；`newHashMap(100)`：100 被当**元素数** → `ceil(100/0.75)=134` → 容量 256，阈值 192，放 100 个不扩容。

**边界/代价**：`newHashMap` 只保证「一般够大」（Javadoc：*generally large enough*），因为 hash 分布不均时实际装填可能偏离期望；负数抛 IAE。它固定用 0.75，自定义 loadFactor 的场景仍要手算。`HashSet(Collection)` 的预分配公式另有版本差异（JDK 8/11 与 21 不同），归 [Set 家族与去重](set-family-and-dedup.md)。

### 3.5 实践：初始容量怎么设

| 写法 | 语义 | 放 n 个元素会扩容吗 |
| --- | --- | --- |
| `new HashMap<>()` | 容量 16，阈值 12 | n > 12 就扩 |
| `new HashMap<>(n)` | n 当容量，`tableSizeFor(n)` | 阈值 = 容量×0.75，n 超过阈值就扩 |
| `new HashMap<>((int)(n / 0.75f) + 1)` | 手算「免扩容容量」 | 不扩（向上取 2 的幂后阈值 ≥ n） |
| `HashMap.newHashMap(n)`（JDK 19+） | n 当元素数，`ceil(n/0.75)` | 不扩 |

例：存 1000 条。手算 `1000/0.75+1 = 1334` → 容量 2048；`newHashMap(1000)` → `ceil(1333.33)=1334` → 2048，两者一致；而 `new HashMap<>(1000)` → 1024、阈值 768，放到第 769 条扩容一次到 2048。**口径与 [总结 §3.11](summary.md) 一致**。

**追问：预分配是不是越大越好？** 不是。容量过大浪费内存，且遍历成本是 capacity + size（1.4），大表小 map 遍历反而慢；按「预期元素数 / 0.75」精确预分配才是正解。

---

## 4. putVal 走读（JDK 21 逐段）

### 4.1 全景流程

**结论**：`put(k, v)` 就一行——`putVal(hash(k), k, v, false, true)`；全部逻辑在 `putVal` 里，五个参数中 `onlyIfAbsent` 区分 put/putIfAbsent，`evict` 区分「正常插入」与「建表模式」（clone/反序列化/构造器复制传 false，供 LinkedHashMap 决定是否触发淘汰）。

```mermaid
flowchart TD
    A["put(k,v) → putVal(hash(k), k, v, false, true)"] --> B{"table 为空？"}
    B -- 是 --> R["resize() 首次建表"]
    B -- 否 --> C["i = (n-1) & hash"]
    R --> C
    C --> D{"tab[i] 为空？"}
    D -- 是 --> N["newNode 直接放桶头"]
    D -- 否 --> E{"桶头 p 命中？<br/>p.hash==hash 且 (p.key==key 或 equals)"}
    E -- 是 --> H["e = p"]
    E -- 否 --> F{"p 是 TreeNode？"}
    F -- 是 --> T["putTreeVal 树内查找/插入"]
    F -- 否 --> L["沿链表尾插<br/>binCount >= 7 → treeifyBin"]
    T --> H2{"找到已有 key？"}
    L --> H2
    H --> U["覆盖：!onlyIfAbsent 或旧值为 null 才写<br/>afterNodeAccess(e)，返回旧值"]
    H2 -- 是 --> U
    H2 -- 否 --> M["++modCount；++size > threshold → resize()<br/>afterNodeInsertion(evict)，返回 null"]
    N --> M
```

### 4.2 逐段源码

`putVal` 的签名与主体 **JDK 8 与 21 逐字相同**（已对照本机两版源码），下面按段注释（源码原文，注释为本文所加）：

```java
// HashMap#putVal（JDK 21，源码原文）
final V putVal(int hash, K key, V value, boolean onlyIfAbsent, boolean evict) {
    Node<K,V>[] tab; Node<K,V> p; int n, i;
    // ① 懒加载：表为空（null 或长度 0）先 resize 建表
    if ((tab = table) == null || (n = tab.length) == 0)
        n = (tab = resize()).length;
    // ② 掩码定位；桶空直接放新节点（newNode 是钩子，LinkedHashMap 重写它建 Entry）
    if ((p = tab[i = (n - 1) & hash]) == null)
        tab[i] = newNode(hash, key, value, null);
    else {
        Node<K,V> e; K k;
        // ③ 桶头先查：hash 相等 且（== 快路径 或 equals）→ 命中
        if (p.hash == hash &&
            ((k = p.key) == key || (key != null && key.equals(k))))
            e = p;
        // ④ 桶头是树节点 → 走红黑树插入/查找
        else if (p instanceof TreeNode)
            e = ((TreeNode<K,V>)p).putTreeVal(this, tab, hash, key, value);
        else {
            // ⑤ 链表：尾插。binCount 记录遍历过的已有节点数
            for (int binCount = 0; ; ++binCount) {
                if ((e = p.next) == null) {
                    p.next = newNode(hash, key, value, null);   // 尾插
                    if (binCount >= TREEIFY_THRESHOLD - 1) // -1 for 1st
                        treeifyBin(tab, hash);                  // 可能树化（6.3）
                    break;
                }
                if (e.hash == hash &&
                    ((k = e.key) == key || (key != null && key.equals(k))))
                    break;                                      // 链上命中
                p = e;
            }
        }
        // ⑥ 命中已有 key：onlyIfAbsent=false（put）或旧值为 null 才覆盖
        if (e != null) { // existing mapping for key
            V oldValue = e.value;
            if (!onlyIfAbsent || oldValue == null)
                e.value = value;
            afterNodeAccess(e);          // LinkedHashMap 钩子（accessOrder 移动节点）
            return oldValue;             // 覆盖路径：不改 size/modCount，直接返回
        }
    }
    // ⑦ 新增路径：结构修改计数 + 超阈值扩容 + 插入钩子
    ++modCount;
    if (++size > threshold)
        resize();
    afterNodeInsertion(evict);           // LinkedHashMap 用它触发 removeEldestEntry
    return null;
}
```

### 4.3 细节一：树化触发的准确节点数

**结论**：`binCount >= TREEIFY_THRESHOLD - 1`（即 ≥7）的准确语义是——**put 路径向已有 8 个节点的桶插入第 9 个节点时**触发 `treeifyBin`；而 `computeIfAbsent/compute/merge` 路径的 `binCount` 统计口径不同（把桶头也计入），**插入第 8 个节点时**就触发。常量 Javadoc 原文：*Bins are converted to trees when adding an element to a bin with at least this many nodes.*

**机制**：putVal 的 `binCount` 从 0 起、每轮 `++binCount` 发生在「检查下一个节点」之前：插入第 9 个节点时恰好遍历完前 8 个，binCount = 7。computeIfAbsent 的 do-while 对每个检查过的节点（含桶头）`++binCount`：桶里 7 个节点全不匹配时 binCount = 7，插入第 8 个即触发。

**可运行验证**（TreeifyDemo.java，同 hashCode 的 BadKey，JDK 21 + `--add-opens` 运行通过）：

```text
[容量64] put 第 8 个后: table.length=64, 桶头类型=Node, 链长=8
[容量64] put 第 9 个后: table.length=64, 桶头类型=TreeNode, 链长=9
[容量64] computeIfAbsent 第 7 个后: table.length=64, 桶头类型=Node, 链长=7
[容量64] computeIfAbsent 第 8 个后: table.length=64, 桶头类型=TreeNode, 链长=8
```

**边界/代价**：口头说「链长到 8 树化」是近似说法（[总结 §3.6](summary.md) 的口径），精确答案要能区分两条路径；树化还有表长 ≥64 的前置条件，小表先扩容（6.3）。另外注意 `treeifyBin` 只是**尝试**：容量不足时它转去 resize，桶可能仍是链表。

### 4.4 细节二：onlyIfAbsent 与 null 旧值

**结论**：`putIfAbsent(k, v)` = `putVal(hash, k, v, true, true)`；覆盖条件是 `!onlyIfAbsent || oldValue == null`——**key 已存在但值为 null 时，putIfAbsent 也会写入新值**。「absent」在 HashMap 里指「没有映射**或映射到 null**」。

```java
// HashMap#putIfAbsent（JDK 21，源码原文）
public V putIfAbsent(K key, V value) {
    return putVal(hash(key), key, value, true, true);
}
```

**可运行验证**（NullSemanticsDemo.java，JDK 21 与 JDK 8u202 输出一致）：

```text
1) put("k", null) 后 containsKey = true，get = null
2) putIfAbsent 返回旧值 = null，现在 get = v1  ← null 被覆盖
```

**边界/代价**：返回 null 有二义性——「原来没这个 key」或「原来映射到 null」，Javadoc 明说 *A null return can also indicate that the map previously associated null with key*；要区分就再 `containsKey`。这组 null 语义与 `getOrDefault`/`computeIfAbsent` 的对照见 7.3/7.4，API 层面的场景选择归 [Map 家族与导航](map-family-and-navigation.md)。

### 4.5 细节三：modCount、size 与两个钩子

**结论**：**覆盖路径不递增 modCount/size**（不是结构性修改），但会调 `afterNodeAccess`；**新增路径** `++modCount`、`++size > threshold` 才 resize、最后 `afterNodeInsertion(evict)`。扩容判断是「先加后比」：第 13 个元素放进阈值 12 的表时，**先插入再扩容**（3.1 实测）。

**机制**：三个钩子在 HashMap 里是空实现（源码原文 `void afterNodeAccess(Node<K,V> p) { }` 等），专为 LinkedHashMap 预留：`afterNodeAccess` 在 accessOrder 模式把节点移到链表尾并 `++modCount`（所以 LinkedHashMap 的 get 也算结构修改）；`afterNodeInsertion` 回调 `removeEldestEntry` 实现 LRU 淘汰；`afterNodeRemoval` 在 removeNode 里调用（7.2）。`evict=false` 的「建表模式」（构造器复制/clone/反序列化）让 LinkedHashMap 跳过淘汰。实现细节全部归 [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)，本篇只标调用点：**putVal 覆盖路径调 `afterNodeAccess`、新增路径调 `afterNodeInsertion`，removeNode 调 `afterNodeRemoval`**。

**边界/代价**：`++size > threshold` 意味着**阈值个元素可以安稳存放，第 threshold+1 个触发扩容**；扩容发生在插入之后，新节点已经挂进旧表再整体迁移。遍历中 put 新 key 会改 modCount → fail-fast（9.3）。

### 4.6 JDK 8 vs 21 的签名差异

| 方法 | JDK 8 / 11 | JDK 21 / 23 | 说明 |
| --- | --- | --- | --- |
| `putVal` | `putVal(int hash, K key, V value, boolean onlyIfAbsent, boolean evict)` | 相同 | 主体逐字一致 |
| `getNode` | `getNode(int hash, Object key)` | `getNode(Object key)` | 21 把 hash 计算收进方法内部（`hash = hash(key)`），调用方少传一个参数 |
| `HashIterator#remove` | JDK 8：`removeNode(hash(key), key, null, false, false)`（JDK 11 已改） | `removeNode(p.hash, p.key, null, false, false)` | 11 起直接用节点缓存的 hash，不再重算 |

（getNode 两版签名已分别对照本机 JDK 8/11 与 JDK 21/23 源码核实，变化发生在 11 与 21 之间、精确引入版本未在本机核验；HashIterator#remove 改用 `p.hash` 发生在 8 与 11 之间，本机 JDK 11 已是新版。）

**追问：为什么 getNode 要收编 hash 计算？** 减少调用方重复传参的出错面；`get/containsKey/getOrDefault` 等都不再各自 `hash(key)`。对「可变 key」场景没有语义影响——hash 都是**调用当下**算的，节点里存的旧 hash 不变（[哈希契约与键设计 §4.2](hash-contract-and-special-maps.md)）。

---

## 5. resize 走读：lo/hi 链迁移

### 5.1 容量与阈值：三条分支

**结论**：扩容 = 容量翻倍 + 阈值翻倍；首次建表则从 `threshold` 暂存的初始容量（或默认 16）起步。到达 `MAXIMUM_CAPACITY = 1<<30` 后阈值设为 `Integer.MAX_VALUE`，**永不扩容**。

```java
// HashMap#resize（JDK 21，容量计算段，源码原文；JDK 8 相同）
final Node<K,V>[] resize() {
    Node<K,V>[] oldTab = table;
    int oldCap = (oldTab == null) ? 0 : oldTab.length;
    int oldThr = threshold;
    int newCap, newThr = 0;
    if (oldCap > 0) {
        if (oldCap >= MAXIMUM_CAPACITY) {
            threshold = Integer.MAX_VALUE;      // 到顶：不再扩容
            return oldTab;
        }
        else if ((newCap = oldCap << 1) < MAXIMUM_CAPACITY &&
                 oldCap >= DEFAULT_INITIAL_CAPACITY)
            newThr = oldThr << 1; // double threshold
    }
    else if (oldThr > 0) // initial capacity was placed in threshold
        newCap = oldThr;                        // 首次建表：用暂存的初始容量
    else {               // zero initial threshold signifies using defaults
        newCap = DEFAULT_INITIAL_CAPACITY;      // 无参构造：16
        newThr = (int)(DEFAULT_LOAD_FACTOR * DEFAULT_INITIAL_CAPACITY);  // 12
    }
    if (newThr == 0) {
        float ft = (float)newCap * loadFactor;
        newThr = (newCap < MAXIMUM_CAPACITY && ft < (float)MAXIMUM_CAPACITY ?
                  (int)ft : Integer.MAX_VALUE);
    }
    threshold = newThr;
    // ……建 newTab、迁移（5.2）
}
```

| 场景 | oldCap | oldThr | newCap | newThr |
| --- | --- | --- | --- | --- |
| 无参构造首次 put | 0 | 0 | 16 | 12 |
| `new HashMap<>(64)` 首次 put | 0 | 64 | 64 | 48（走 `newThr==0` 重算） |
| 正常扩容（16→32） | 16 | 12 | 32 | 24（`oldThr<<1`） |
| 初始容量 1 的表扩容 | 1 | 0 | 2 | 重算（`oldCap < 16` 不走翻倍分支） |
| 到达 1<<30 | 1<<30 | … | 不变 | Integer.MAX_VALUE |

**机制**：`oldCap >= DEFAULT_INITIAL_CAPACITY` 才走 `newThr = oldThr << 1`，是因为小表（初始容量 1/2/4/8）的阈值可能为 0（如容量 1 × 0.75 = 0），翻倍无意义，统一走 `newThr == 0` 的重算分支。**边界**：`newCap = oldCap << 1` 在 oldCap = 1<<30 时溢出为负——但前面的 `oldCap >= MAXIMUM_CAPACITY` 分支已经 return，不会走到；`newThr` 的钳制条件同时防 float 精度与 int 溢出。

### 5.2 lo/hi 链迁移：e.hash & oldCap

**结论**：容量翻倍后，每个节点的新下标**只取决于 `e.hash & oldCap` 是否为 0**：为 0 留在原下标 j（lo 链），非 0 移到 `j + oldCap`（hi 链）；两条链各自保持原相对顺序，**不重新计算 hash、不重新取模**。

```java
// HashMap#resize（JDK 21，迁移段，源码原文；JDK 8 相同）
Node<K,V>[] newTab = (Node<K,V>[])new Node[newCap];
table = newTab;
if (oldTab != null) {
    for (int j = 0; j < oldCap; ++j) {
        Node<K,V> e;
        if ((e = oldTab[j]) != null) {
            oldTab[j] = null;                       //  help GC
            if (e.next == null)
                newTab[e.hash & (newCap - 1)] = e;  // 单节点：直接掩码定位
            else if (e instanceof TreeNode)
                ((TreeNode<K,V>)e).split(this, newTab, j, oldCap);  // 树桶（5.4）
            else { // preserve order
                Node<K,V> loHead = null, loTail = null;
                Node<K,V> hiHead = null, hiTail = null;
                Node<K,V> next;
                do {
                    next = e.next;
                    if ((e.hash & oldCap) == 0) {   // 新增位为 0 → lo 链
                        if (loTail == null) loHead = e;
                        else loTail.next = e;
                        loTail = e;
                    } else {                        // 新增位为 1 → hi 链
                        if (hiTail == null) hiHead = e;
                        else hiTail.next = e;
                        hiTail = e;
                    }
                } while ((e = next) != null);
                if (loTail != null) {
                    loTail.next = null;             // 断尾，防旧链残留
                    newTab[j] = loHead;
                }
                if (hiTail != null) {
                    hiTail.next = null;
                    newTab[j + oldCap] = hiHead;
                }
            }
        }
    }
}
```

**机制（数学推导）**：n = 2ᵏ 时掩码是低 k 位；扩容到 2ᵏ⁺¹ 后掩码多覆盖一位——**恰好是 oldCap = 2ᵏ 那一位**。节点 hash 的其余低位不变，所以新下标 = 旧下标 j（该位为 0）或 j + oldCap（该位为 1）。一次按位与就完成了「重新定位」，无需 `% newCap`。

```mermaid
flowchart LR
    subgraph OLD["旧表 cap=16（掩码 0b01111）"]
        B1["桶 1：1 → 17 → 33<br/>（hash 低 4 位都是 0001）"]
    end
    subgraph NEW["新表 cap=32（掩码 0b11111）"]
        L["桶 1（lo）：1 → 33<br/>hash & 16 == 0"]
        H["桶 17（hi）：17<br/>hash & 16 == 16"]
    end
    B1 -->|"e.hash & oldCap == 0"| L
    B1 -->|"e.hash & oldCap != 0"| H
```

**可运行验证**（ResizeSplitDemo.java，Integer key 的 hash 就是值，JDK 21 + `--add-opens` 运行通过）：

```text
扩容前：table.length=16  非空桶: [1:1→17→33] [2:2] [3:3]
  hash & oldCap(16): 1→0  17→16  33→0
size=12（= 阈值 12，不扩容）
size=13（13 > 12，扩容为 32）：
table.length=32  非空桶: [1:1→33] [2:2] … [11:11] [17:17]
  1 → 索引 1，33 → 索引 1（bit4=0 留原桶），17 → 索引 17 = 1 + 16
```

### 5.3 为什么不用重新计算 hash

**结论**：`Node.hash` 是 **final 字段**，插入时就把扰动后的 hash 存进节点；扩容只做 `e.hash & oldCap` 的位测试，**既不重算 `key.hashCode()`，也不重做扰动**。

**机制**：类 implementation notes 原文：*All applicable internal methods accept a hash code as an argument … allowing them to call each other without recomputing user hashCodes.* 收益有三：① 扩容 O(n) 里每个节点只有常数次位运算；② hashCode 昂贵的 key（长字符串、复杂对象）只算一次；③ **可变 key 的 hash 被冻结在插入时刻**——这既是性能保证，也是「幽灵条目」的根源：key 变了之后 get 用新 hash 定位到别的桶，旧条目查不到也删不掉（完整推导读 [哈希契约与键设计 §4.2](hash-contract-and-special-maps.md)）。

**边界/代价**：存 hash 的代价是每个节点多一个 int（4 字节）；对比 JDK 7u6 为 alternative hashing 把 `Entry.hash` 改成非 final、transfer 时重算，JDK 8 的 final 缓存是「移除随机哈希、改用树化」后的简化。

### 5.4 TreeNode.split 与退化

**结论**：树桶扩容走 `TreeNode#split`：按同一位测试拆成 lo/hi 两条链并计数，**任一侧节点数 ≤ UNTREEIFY_THRESHOLD(6) 就退化回链表**，否则保留树形态（必要时重新 treeify）。

```java
// HashMap.TreeNode#split（JDK 21，节选，源码原文）
final void split(HashMap<K,V> map, Node<K,V>[] tab, int index, int bit) {
    TreeNode<K,V> b = this;
    TreeNode<K,V> loHead = null, loTail = null;
    TreeNode<K,V> hiHead = null, hiTail = null;
    int lc = 0, hc = 0;
    for (TreeNode<K,V> e = b, next; e != null; e = next) {
        next = (TreeNode<K,V>)e.next;
        e.next = null;
        if ((e.hash & bit) == 0) { /* 挂 lo 链，++lc */ }
        else                     { /* 挂 hi 链，++hc */ }
    }
    if (loHead != null) {
        if (lc <= UNTREEIFY_THRESHOLD)
            tab[index] = loHead.untreeify(map);      // 退化：TreeNode → Node
        else {
            tab[index] = loHead;
            if (hiHead != null) // (else is already treeified)
                loHead.treeify(tab);                 // 两侧都有节点才需要重建树
        }
    }
    if (hiHead != null) { /* 对称处理 hi 侧，落 tab[index + bit] */ }
}
```

**机制**：split 沿 `next` 链遍历（树化不破坏 next 顺序，1.3），所以拆分天然保序；`untreeify` 用 `replacementNode` 钩子把每个 TreeNode 换回普通 Node（LinkedHashMap 重写为 Entry）。只有一侧有节点时树形态已经合法（注释 *else is already treeified*），省一次重建。

**边界/代价**：退化阈值 6 与树化阈值 8 之间留了 7 这个缓冲带，防止在阈值附近反复增删导致「树化↔退化」抖动（6.2）。注意 **split 的退化只看节点数**，与 removeTreeNode 的「树形态太小」判定（6.6）是两条独立路径。

### 5.5 边界：代价与并发

**结论**：单次 resize 是 **O(n)** 全量搬迁（每个节点恰好处理一次），从 16 扩到容纳 n 个元素的总搬迁量 ≈ n + n/2 + n/4 + … < 2n，**均摊到每次 put 仍是 O(1)**；但单次大表扩容是毫秒级甚至更长的停顿，且新旧两张表瞬时共存、内存翻倍。

**实践**：已知规模就预分配（3.5），把扩容次数压到 0；对延迟敏感的服务，避免在请求路径上触发大表扩容（启动期预热）。

**并发一句话**：JDK 7 头插迁移在并发下可能成环（get 死循环），JDK 8 尾插保序修复了成环，但两线程同时 resize/put 仍会覆盖丢数据、size 丢失更新——**HashMap 任何版本都不是线程安全的**，时序图与最小复现见 [并发容器与阻塞队列 §1](../concurrency/concurrent-collections.md)，选型见 [集合的线程安全选型](thread-safe-collections-selection.md)。

---

## 6. 树化与退化：8 / 6 / 64 与红黑树

### 6.1 三个常量与 Javadoc

| 常量（JDK 21） | 值 | Javadoc 要点（原文摘译） |
| --- | --- | --- |
| `TREEIFY_THRESHOLD` | 8 | 向已有至少 8 个节点的桶添加元素时转树；*must be greater than 2 and should be at least 8 to mesh with assumptions in tree removal* |
| `UNTREEIFY_THRESHOLD` | 6 | resize 拆分时桶节点数 ≤6 退化；*should be less than TREEIFY_THRESHOLD, and at most 6 to mesh with shrinkage detection under removal* |
| `MIN_TREEIFY_CAPACITY` | 64 | 允许树化的最小表长；*should be at least 4 × TREEIFY_THRESHOLD to avoid conflicts between resizing and treeification thresholds* |

**结论**：树化是**小概率事件的兜底**而非常态路径——正常 hash 分布下桶长几乎到不了 8（6.2）；表太小时碰撞多是因为桶少，**扩容比树化更对症**，所以 64 是树化的前置门槛。

### 6.2 泊松分布：8 的由来

类 implementation notes 原文（JDK 21，JDK 8 相同）：

> *Because TreeNodes are about twice the size of regular nodes, we use them only when bins contain enough nodes to warrant use (see TREEIFY_THRESHOLD). … Ideally, under random hashCodes, the frequency of nodes in bins follows a Poisson distribution … with a parameter of about 0.5 on average for the default resizing threshold of 0.75, although with a large variance because of resizing granularity. Ignoring variance, the expected occurrences of list size k are (exp(-0.5) * pow(0.5, k) / factorial(k)). The first values are:*

| 桶内节点数 k | 概率 |
| --- | --- |
| 0 | 0.60653066 |
| 1 | 0.30326533 |
| 2 | 0.07581633 |
| 3 | 0.01263606 |
| 4 | 0.00157952 |
| 5 | 0.00015795 |
| 6 | 0.00001316 |
| 7 | 0.00000094 |
| 8 | 0.00000006 |
| more | less than 1 in ten million |

**机制**：负载因子 0.75、表按 2 的幂扩容，桶的平均装填在 0.375~0.75 之间波动，注释取 λ≈0.5 近似。代入泊松公式 P(k) = e^(-0.5)·0.5ᵏ/k!，P(8) ≈ 6×10⁻⁸——**亿分之六**。所以：① 阈值 8 意味着「正常业务几乎永远不会树化」，树化只为劣质 hash 与碰撞攻击兜底；② TreeNode 约为普通节点**两倍大小**（原文），阈值太小会让正常场景白付内存与维护成本；③ 8 与 6 之间的空隙（7）是滞后带：树化后要删到 ≤6 才退化，避免在 8 附近反复增删时频繁转换形态。

**追问：为什么不把阈值定成 4？** 正常分布下 P(4)≈0.0016，千分之二的桶会树化，两倍节点内存白白付出；而 8 的千万分之一概率说明「到 8 才树化」几乎不影响正常性能，只在异常时出手。**追问：64 为什么是 4×8？** 注释明说是为了避免扩容阈值与树化阈值互相打架——表长不足 64 时，一个 8 节点长链更可能是「桶太少」而非「hash 太坏」，先扩容分散。

### 6.3 treeifyBin：小表先扩容

```java
// HashMap#treeifyBin（JDK 21，源码原文；JDK 8 相同）
final void treeifyBin(Node<K,V>[] tab, int hash) {
    int n, index; Node<K,V> e;
    if (tab == null || (n = tab.length) < MIN_TREEIFY_CAPACITY)
        resize();                              // 表长 < 64：优先扩容，不树化
    else if ((e = tab[index = (n - 1) & hash]) != null) {
        TreeNode<K,V> hd = null, tl = null;
        do {
            TreeNode<K,V> p = replacementTreeNode(e, null);  // 钩子：Node → TreeNode
            if (tl == null) hd = p;
            else { p.prev = tl; tl.next = p; }
            tl = p;
        } while ((e = e.next) != null);
        if ((tab[index] = hd) != null)
            hd.treeify(tab);                   // 逐个插入建红黑树（6.4）
    }
}
```

**可运行验证**（TreeifyDemo.java，同 hashCode 的 BadKey，JDK 21 运行通过）：

```text
[默认16] put 第 8 个后: table.length=16, 桶头类型=Node, 链长=8
[默认16] put 第 9 个后: table.length=32, 桶头类型=Node, 链长=9   ← 触发的是 resize 不是树化
[容量64] put 第 9 个后: table.length=64, 桶头类型=TreeNode, 链长=9
```

**机制**：`replacementTreeNode` 与 `newNode/replacementNode/newTreeNode` 一样是包私有钩子，LinkedHashMap 重写它们以保证树化后仍是自己的 Entry 子类（1.3）。树化先把整条链换成 TreeNode 并维护 next/prev，再 `treeify` 建红黑树——**next 链全程保留**，迭代器照常按链遍历。

**边界**：默认容量 16 的表放同 hash key，第 9 个触发 `treeifyBin`→`resize` 到 32 即止（实测 6.3），第 10 个触发 32→64，第 11 个才真正树化；表长 ≥64 后才建树。攻击者用小表制造长链的损害有限（元素少），见 [哈希契约与键设计 §5.4](hash-contract-and-special-maps.md)。

### 6.4 树的查找与插入：find / putTreeVal / tieBreakOrder

**结论**：树桶的排序**主键是 hash**；hash 相同时，若 key 是「`class C implements Comparable<C>`」则用 `compareTo` 导航，否则用 `tieBreakOrder`（类名 → identityHashCode）决定插入方向。**查找永远先比 hash、再 ==/equals**，compareTo 只用来选路。

```java
// HashMap.TreeNode#find（JDK 21，节选，源码原文）
final TreeNode<K,V> find(int h, Object k, Class<?> kc) {
    TreeNode<K,V> p = this;
    do {
        int ph, dir; K pk;
        TreeNode<K,V> pl = p.left, pr = p.right, q;
        if ((ph = p.hash) > h)      p = pl;          // hash 小 → 左
        else if (ph < h)            p = pr;          // hash 大 → 右
        else if ((pk = p.key) == k || (k != null && k.equals(pk)))
            return p;                                // 命中：== 快路径 + equals
        else if (pl == null)        p = pr;          // 单侧子树：直接走
        else if (pr == null)        p = pl;
        else if ((kc != null || (kc = comparableClassFor(k)) != null) &&
                 (dir = compareComparables(kc, k, pk)) != 0)
            p = (dir < 0) ? pl : pr;                 // Comparable：compareTo 选路
        else if ((q = pr.find(h, k, kc)) != null)
            return q;                                // 不可比较：先递归搜右子树
        else
            p = pl;                                  // 再搜左子树
    } while (p != null);
    return null;
}

// HashMap.TreeNode#tieBreakOrder（JDK 21，源码原文）
static int tieBreakOrder(Object a, Object b) {
    int d;
    if (a == null || b == null ||
        (d = a.getClass().getName().compareTo(b.getClass().getName())) == 0)
        d = (System.identityHashCode(a) <= System.identityHashCode(b) ? -1 : 1);
    return d;
}
```

**机制**：`comparableClassFor` 用反射校验泛型接口确实是 `Comparable<自身>`（String 直接放行，注释 *bypass checks*），防止「实现了 Comparable 但比较的是别的类型」的键被误用。`putTreeVal` 插入时若 hash 相同且不可比较，会先做一次**全树搜索**（`searched` 标志保证只做一次）确认 key 不存在，再用 tieBreakOrder 选方向挂新节点；新节点同时挂进 next/prev 链，最后 `moveRootToFront(balanceInsertion(root, x))`。红黑树的旋转/变色（`rotateLeft/rotateRight/balanceInsertion/balanceDeletion`）注释标明 *all adapted from CLR*（《算法导论》），性质与 TreeMap 同款，展开见 [TreeMap 与排序体系](treemap-and-comparison.md)。

**可运行验证**（TreeifyDemo.java，BadKey 不实现 Comparable、hashCode 恒 42，JDK 21 运行通过）：

```text
树化后 get(new BadKey(7)) = 7，get(new BadKey(21)) = null
20 个同 hash key: table.length=64, 桶头类型=TreeNode, 链长=20
```

**边界/代价**：同 hash 且不可比较的键，find 退化为**遍历整棵树**（左右子树递归），最坏 O(n)——implementation notes 原文承认：*If neither of these apply, we may waste about a factor of two in time and space compared to taking no precautions.* 所以「树化 = 最坏 O(log n)」的完整前提是 **hash 互异或 key 可比较**；String 键（Comparable）满足前提，自定义不可比较键 + 恶意同 hash 不满足。tieBreakOrder 用 identityHashCode 只是为了「插入规则一致」，不保证全序（注释：*We don't require a total order*）。

### 6.5 moveRootToFront：HashMap 没有 TreeBin

**结论**：红黑树旋转可能换根，而桶数组 `tab[i]` 必须指向一个确定的桶头——`moveRootToFront` 把**根节点调整到 next 链的第一个位置**并写回 `tab[index]`，于是「桶头 = 根」恒成立（Iterator.remove 的 movable=false 路径除外，此时用 `root()` 沿 parent 找回根）。

```java
// HashMap.TreeNode#moveRootToFront（JDK 21，节选，源码原文）
static <K,V> void moveRootToFront(Node<K,V>[] tab, TreeNode<K,V> root) {
    int n;
    if (root != null && tab != null && (n = tab.length) > 0) {
        int index = (n - 1) & root.hash;
        TreeNode<K,V> first = (TreeNode<K,V>)tab[index];
        if (root != first) {
            Node<K,V> rn;
            tab[index] = root;
            TreeNode<K,V> rp = root.prev;
            if ((rn = root.next) != null) ((TreeNode<K,V>)rn).prev = rp;
            if (rp != null) rp.next = rn;
            if (first != null) first.prev = root;
            root.next = first;
            root.prev = null;
        }
        assert checkInvariants(root);
    }
}
```

**机制**：它只改 next/prev 链的链接关系，**不改红黑树的 parent/left/right**——树形态与链形态是同一批节点上的两套独立指针。implementation notes 原文：*The root of a tree bin is normally its first node. However, sometimes (currently only upon Iterator.remove), the root might be elsewhere, but can be recovered following parent links (method TreeNode.root()).*

**边界/澄清**：再次强调（1.3）——HashMap 的树桶**没有 TreeBin 包装层**，`tab[i]` 直接是根 TreeNode；ConcurrentHashMap 才用 `TreeBin extends Node`（持 `root`、`volatile first`、`volatile lockState`，WRITER=1/WAITER=2/READER=4 的简易读写锁）包住树根以支持并发读与写锁互斥，源码见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)。追问「树化后迭代顺序变吗」：不变——迭代走 next 链，树化/split/untreeify 都保序（1.3）；变的只是查找路径。

### 6.6 removeTreeNode 与退化时机

**结论**：删除树节点有两条退化路径——① resize 拆分后节点数 ≤6（5.4）；② `removeTreeNode` 发现**树形态太小**（根缺右子树、或缺左子树、或左子树缺左孩子）就整桶 untreeify。Javadoc 原文：*The test triggers somewhere between 2 and 6 nodes, depending on tree structure.*

```java
// HashMap.TreeNode#removeTreeNode（JDK 21，节选，源码原文）
if (root == null
    || (movable
        && (root.right == null
            || (rl = root.left) == null
            || rl.left == null))) {
    tab[index] = first.untreeify(map);  // too small
    return;
}
```

**可运行验证**（TreeifyDemo.java，容量 64 树化 9 个节点后逐个 remove，JDK 21 运行通过）：

```text
remove 第 3 个后剩 6 个: 桶头类型=TreeNode
remove 第 4 个后剩 5 个: 桶头类型=TreeNode
remove 第 5 个后剩 4 个: 桶头类型=TreeNode
remove 第 6 个后剩 3 个: 桶头类型=Node   ← 树形态太小，退化
```

**机制**：删除不是教科书式的「内容交换」——注释解释：*we cannot swap the contents of an interior node with a leaf successor that is pinned by "next" pointers … So instead we swap the tree linkages.* 因为 next/prev 链被迭代器独立持有，交换节点内容会让迭代器看到的 Entry 身份错乱，所以交换的是**树链接**（颜色、parent/left/right），节点对象本身不动。`movable=false`（Iterator.remove 传入）时跳过 too-small 判定与 moveRootToFront，避免删除过程中移动桶头影响正在进行的遍历。

**边界**：退化判定看的是**树形态**不是节点数，所以剩 4 个仍可能是树、剩 3 个才退化（实测）；「删到 6 个一定退化」是错误说法——6 只是 split 路径的阈值。

### 6.7 边界：树化不是安全参数

**结论**：树化把「hash 互异或可比较」的碰撞集最坏复杂度从 O(n) 压到 O(log n)，是对 HashDoS 的**缓解**而非根治；阈值 8 来自泊松分布（正常分布设计），不是安全参数。

| 边界 | 说明 |
| --- | --- |
| 仍是退化 | O(1) → O(log n)，攻击者从「一个请求打满 CPU」变成「需要更多请求」 |
| 前提条件 | 同 hash 且不可比较的键，find 仍可能全树搜索（6.4） |
| 小表不树化 | 表长 <64 先扩容（6.3） |
| 内存代价 | TreeNode ≈ 2× Node（Javadoc 原文），且 parent/left/right/prev/red 五个额外字段 |
| 覆盖面 | Hashtable 到 JDK 21 仍是纯链表；ConcurrentHashMap 自 JDK 8 同样树化 |

碰撞攻击的构造方式（String 31 多项式的等价子串）、JDK 7u6 alternative hashing 的兴废与工程防御清单，全部见 [哈希契约与键设计 §5](hash-contract-and-special-maps.md)。**实践**：别指望容器扛住恶意输入——对用户可控 key 限长限数；可枚举键用 EnumMap；key 设计遵守契约（同专题 §2~4）。

---

## 7. get / remove 与 compute 家族

### 7.1 getNode：== 快路径 + equals

```java
// HashMap#getNode（JDK 21，源码原文）
final Node<K,V> getNode(Object key) {
    Node<K,V>[] tab; Node<K,V> first, e; int n, hash; K k;
    if ((tab = table) != null && (n = tab.length) > 0 &&
        (first = tab[(n - 1) & (hash = hash(key))]) != null) {
        if (first.hash == hash && // always check first node
            ((k = first.key) == key || (key != null && key.equals(k))))
            return first;
        if ((e = first.next) != null) {
            if (first instanceof TreeNode)
                return ((TreeNode<K,V>)first).getTreeNode(hash, key);
            do {
                if (e.hash == hash &&
                    ((k = e.key) == key || (key != null && key.equals(k))))
                    return e;
            } while ((e = e.next) != null);
        }
    }
    return null;
}
```

**结论**：`get/containsKey/getOrDefault` 共用 getNode；判定条件与 putVal 完全一致——**hash 相等是先决条件，然后 == 快路径，最后 equals**。桶头单独先查（注释 *always check first node*），因为多数桶只有一个节点，这是最热路径的短路优化。JDK 8/11 的签名是 `getNode(int hash, Object key)`，21/23 收编为 `getNode(Object key)`（4.6）。

**边界**：hash 不同直接跳过 equals——只重写 equals 不重写 hashCode 的 key 永远查不到（契约视角的完整推导见 [哈希契约与键设计 §4.1](hash-contract-and-special-maps.md)）；树桶走 `getTreeNode → root().find`（6.4）。`get` 返回 null 的二义性见 8.1。

### 7.2 removeNode：matchValue 与 movable

**结论**：`remove(key)` = `removeNode(hash(key), key, null, false, true)`——**不匹配 value、允许移动其他节点**。五个参数里 `matchValue` 与 `movable` 决定了四个调用方的行为差异：

| 调用方 | matchValue | movable | 语义 |
| --- | --- | --- | --- |
| `remove(key)` / `KeySet.remove` | false | true | 按 key 删 |
| `remove(key, value)`（JDK 8 默认方法覆写） | true | true | key 与 value 都匹配才删 |
| `EntrySet.remove(entry)` | true | true | 同上（entry 的 key+value） |
| `HashIterator.remove` | false | **false** | 删上次 next 的节点，不移动桶头/其他节点 |

```java
// HashMap#removeNode（JDK 21，命中后的删除段，源码原文）
if (node != null && (!matchValue || (v = node.value) == value ||
                     (value != null && value.equals(v)))) {
    if (node instanceof TreeNode)
        ((TreeNode<K,V>)node).removeTreeNode(this, tab, movable);
    else if (node == p)
        tab[index] = node.next;      // 删桶头
    else
        p.next = node.next;          // 删中间/尾部：前驱绕过
    ++modCount;
    --size;
    afterNodeRemoval(node);          // LinkedHashMap 钩子：摘出 before/after 链
    return node;
}
```

**机制**：定位段与 getNode 同构（桶头先查 → 树/链）；`matchValue` 的比较也是 == 快路径 + equals。树节点删除走 removeTreeNode（6.6），`movable=false` 时不做 too-small 退化与 moveRootToFront——保护正在进行的迭代。`Iterator.remove` 删完还会 `expectedModCount = modCount` 同步计数，所以迭代器自身删除不触发 fail-fast（[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)）。

**边界/追问**：`remove(key, value)` 的 value 比较用 `equals`，value 为 null 时只有节点值也是 null 才匹配；`--size` 与 `++modCount` 都是普通自增，并发下不准（链接同 5.5）。删除不缩容——表长只增不减，删光元素后大表仍在（内存视角见 11.3）。

### 7.3 getOrDefault / putIfAbsent 的 null 语义

**结论**：`getOrDefault` 只在「**节点不存在**」时给默认值；key 存在但值为 null 时**返回 null 而不是默认值**——它覆写自 Map 默认方法，实现就是 getNode 加一个三目：

```java
// HashMap#getOrDefault（JDK 21，源码原文）
public V getOrDefault(Object key, V defaultValue) {
    Node<K,V> e;
    return (e = getNode(key)) == null ? defaultValue : e.value;
}
```

**可运行验证**（NullSemanticsDemo.java，JDK 21 与 JDK 8u202 输出一致）：

```text
4) getOrDefault("k", "def") = null  ← key 存在值为 null，不给默认值
   getOrDefault("nope", "def") = def
2) putIfAbsent 返回旧值 = null，现在 get = v1  ← null 被覆盖（4.4）
```

| 方法 | key 不存在 | key 存在、值 null | key 存在、值非 null |
| --- | --- | --- | --- |
| `get(k)` | null | null | 值 |
| `getOrDefault(k, d)` | d | **null** | 值 |
| `putIfAbsent(k, v)` | 写入 v，返回 null | **写入 v**，返回 null | 不写，返回旧值 |
| `computeIfAbsent(k, fn)` | 调 fn，非 null 才写 | **调 fn**，非 null 才写 | 不调 fn，返回旧值 |
| `computeIfPresent(k, fn)` | 不调 fn，返回 null | **不调 fn**，返回 null | 调 fn |
| `merge(k, v, fn)` | 写入 v | **直接写 v，不调 fn** | 调 fn(旧值, v) |

这张表是 HashMap 实现的**实测行为**（NullSemanticsDemo 在 JDK 8/21 双版本运行一致）；API 语义与场景选择归 [Map 家族与导航](map-family-and-navigation.md)。**追问：为什么 getOrDefault 对 null 值不给默认值？** 它的契约是「无映射才默认」，null 值是**有映射**；想要「null 也当缺失」用 `Optional.ofNullable(map.get(k)).orElse(d)` 或 computeIfAbsent。

### 7.4 computeIfAbsent 走读与 modCount 检查

**结论**：HashMap 的 `computeIfAbsent` 是「定位 → 命中非 null 直接返回 → 调映射函数 → **检查 modCount** → 写入」的一次性操作；**JDK 8 没有 modCount 检查，映射函数里改 map 会静默损坏数据；JDK 9 起加了尽力检测，抛 ConcurrentModificationException**（已对照本机 JDK 8 无此检查、JDK 11/21 有此检查核实）。

```java
// HashMap#computeIfAbsent（JDK 21，关键段，源码原文）
int mc = modCount;
V v = mappingFunction.apply(key);
if (mc != modCount) { throw new ConcurrentModificationException(); }  // JDK 8 没有这两行
if (v == null) {
    return null;                          // 返回 null：不建映射
} else if (old != null) {
    old.value = v;                        // key 存在但值为 null：覆盖
    afterNodeAccess(old);
    return v;
}
else if (t != null)
    t.putTreeVal(this, tab, hash, key, v);
else {
    tab[i] = newNode(hash, key, v, first);   // 注意：头插（next 指向原桶头 first）
    if (binCount >= TREEIFY_THRESHOLD - 1)
        treeifyBin(tab, hash);
}
modCount = mc + 1;
++size;
afterNodeInsertion(true);
return v;
```

**机制要点**：① 方法开头 `size > threshold || table 空` 会**先 resize** 再定位；② 命中判定是 `old != null && (oldValue = old.value) != null`——**值为 null 视为 absent**，照样调映射函数；③ 映射函数返回 null → 不建映射、返回 null；④ 新建节点用**头插**（`newNode(hash, key, v, first)`），与 putVal 的尾插不同——同桶内迭代顺序可能因此不同；⑤ 写入后 `modCount = mc + 1` 而不是 `++modCount`，把映射函数期间的（非法）修改一并覆盖掉。

**可运行对照**（ComputeIfAbsentCmeDemo.java，映射函数内向同一个 map put 64 个键触发扩容；同一份代码分别跑 JDK 8u202 与 JDK 21）：

```text
JDK 8：                              JDK 21：
未抛异常；size = 65                   抛出: java.util.ConcurrentModificationException
map.containsKey(KEY) = false          size = 64
map.get(KEY) = null
```

JDK 8 的结局是**数据损坏**：映射函数里的 resize 换了 table，computeIfAbsent 仍把新节点写进**旧表**的桶里，新表上 `containsKey(KEY) = false`——条目丢了，不报任何错。轻微修改（不触发扩容、只 put 别的桶）JDK 8 也不报错，JDK 21 同样抛 CME；映射函数内对同一 key 递归 computeIfAbsent，JDK 8 返回 2（静默），JDK 21 抛 CME。

**版本与 Javadoc 口径**：null 语义的 Javadoc（*If the specified key is not already associated with a value (or is mapped to null), attempts to compute its value … unless null*、*If the mapping function returns null, no mapping is recorded*）JDK 8 与 21 措辞一致；但 *The mapping function should not modify this map during computation* 这句、以及「非并发实现应尽力抛 CME、并发实现应尽力抛 IllegalStateException」的实现要求段，是 **JDK 9+/21 新增**（JDK 8 的 `Map.java` 全文无 *should not modify*，已 grep 核实）。**「computeIfAbsent 的 null 语义在 JDK 9+ 有变更」的说法不成立**——null 相关行为 JDK 8 与 21 源码一致、双版本实测一致；真正变化的是 modCount 检查。ConcurrentHashMap 的对应行为是 `IllegalStateException: Recursive update` 且映射函数期间持桶锁，见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)。

**边界/实践**：映射函数里**不要改这个 map**（包括间接调用会改它的代码）；不要放长耗时 IO——HashMap 虽无锁，但函数执行期间 map 处于「定位已完成、写入未发生」的中间状态，任何结构修改都会让写入落到错误位置（JDK 8）或抛 CME（JDK 9+）。多值 Map 标准写法 `map.computeIfAbsent(k, x -> new ArrayList<>()).add(v)` 的 API 场景见 [Map 家族与导航](map-family-and-navigation.md)。

### 7.5 computeIfPresent / compute / merge 的实现要点

| 方法 | 定位方式 | 映射函数调用条件 | 返回 null 的效果 | modCount 检查 |
| --- | --- | --- | --- | --- |
| `computeIfPresent` | 复用 `getNode` | 节点存在**且值非 null** | 删除该映射（removeNode） | 有（JDK 9+） |
| `compute` | 自带桶定位（同 cia） | **总是调用**，旧值可为 null | 有旧节点则删；无则不建 | 有 |
| `merge` | 自带桶定位 | 旧值非 null 才调 `fn(old, value)`；旧值 null 直接用 value | 删除该映射 | 有（仅调 fn 时） |

**机制**：三者与 computeIfAbsent 共享同一套「定位 + binCount + 树/链写入」骨架（源码高度重复，这是 HashMap 不用 putVal 复用而选择复制的原因——每个方法对 old/新值/null 的处理分支不同，且都要在函数调用前后夹 modCount 检查）。`merge` 额外要求 `value != null && remappingFunction != null`，否则 **NPE**——这就是 `Collectors.toMap` 遇 null value 抛 NPE 的底层原因（[不可变集合与工具类坑](immutable-collections-and-pitfalls.md)）。`computeIfPresent` 对「key 存在但值 null」不调函数、返回 null（7.3 表）。

**可运行验证**（NullSemanticsDemo.java，JDK 8/21 一致）：

```text
5) computeIfPresent 对 null 值返回 = null（未调用重映射函数）
6) merge 对 null 值返回 = v4（直接用新值，不调用重映射函数）
```

**实践**：词频统计 `map.merge(word, 1, Integer::sum)` 一次定位完成「无则置 1、有则累加」；需要「旧值参与计算且可能删条目」用 compute/computeIfPresent。**追问：为什么这些方法不复用 putVal？** putVal 的覆盖/新增分支与 modCount 时机不匹配「函数调用夹在中间」的结构，强行复用反而要在 putVal 里塞回调，JDK 选择了平铺直叙的重复。

### 7.6 边界与实践

- **映射函数纪律**：不改 map、短小、幂等（fail-fast 是尽力检测，漏检时 JDK 8 的损坏模式提醒我们后果不是异常而是脏数据）。
- **null 语义**：返回 null 不建映射；「值为 null」在 cia/merge 里当 absent、在 computeIfPresent/getOrDefault 里当 present——四套口径别混（7.3 表）。
- **并发场景**：HashMap 的这些方法**不是原子的**，多线程共享 map 时换 ConcurrentHashMap 的原子复合方法（桶锁内执行），见 [集合的线程安全选型](thread-safe-collections-selection.md)。
- **排查**：线上偶现 CME 且栈在 `HashMap.computeIfAbsent` → 查映射函数（含 lambda 捕获的服务调用）是否间接改了同一个 map；JDK 8 上同类问题可能表现为「缓存条目神秘丢失」而非异常。

---

## 8. null 与相等性

### 8.1 一个 null key、多个 null value

**结论**：HashMap 允许**一个** null key（`hash(null) = 0`，固定落 `tab[0]`，见 2.1 的 hash 源码）与任意多个 null value；JDK 7 用 `putForNullKey/getForNullKey` 特殊分支，JDK 8+ 统一进 hash 公式，null 不再特殊。

**可运行验证**（NullSemanticsDemo.java，JDK 8/21 一致）：

```text
7) null key：get(null) = 3，size = 2，containsKey(null) = true
```

**机制**：null key 的 hash 恒 0 → 桶 0；重复 put(null, …) 走覆盖路径，所以最多一个。桶 0 里可以同时有 null key 和其他 hash 恰为 0 的 key（如 `Integer(0)`、`""` 的 hash 也是 0），靠 ==/equals 区分。**边界**：`get` 返回 null 无法区分「无映射」与「映射到 null」，用 `containsKey` 消歧（Javadoc 原文指明）；这正是 ConcurrentHashMap **禁 null** 的理由——并发下 get 与 containsKey 之间可能被修改，无法原子消歧（Doug Lea 的设计决策，见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)）。Hashtable/TreeMap（自然排序）也不允许 null key。

### 8.2 == 快路径与契约消费

**结论**：putVal/getNode/removeNode/find/putTreeVal 的命中判定全部是 `hash 相等 && (== || equals)`——**== 是快路径**（同一引用直接命中，省掉 equals 调用），equals 是最终裁决；HashMap 从不要求 key 实现 Comparable（树化导航才用到，6.4）。

**机制与边界**：这是 HashMap 对 equals/hashCode 契约的全部消费方式——契约被违反时（只重写 equals、可变 key、hashCode 不稳定）故障模式与修复见 [哈希契约与键设计 §2~4](hash-contract-and-special-maps.md)，本篇不重复。一个源码细节：判定里 `key != null && key.equals(k)` 的 null 守卫是因为 **key 可能是 null 而节点 key 非 null**（hash 都为 0 时同桶），反过来节点 key 为 null 时 `== key` 已命中。

**实践**：key 用不可变类型（String/Integer/record）；`Integer` 的 hashCode 就是值（`Integer#hashCode(int)` 源码 `return value;`，JDK 21 核实），`String` 把 hash 缓存在 `hash` 字段（JDK 21 另有 `hashIsZero` 标志），两者都是天然好 key——完整论证见 [哈希契约与键设计 §3](hash-contract-and-special-maps.md)。

---

## 9. 视图与迭代

### 9.1 三个延迟创建的视图

**结论**：`keySet()/values()/entrySet()` 返回**缓存的视图对象**（首次调用才创建），视图与 map 互为镜像：改视图即改 map，改 map 视图跟着变；视图不支持 add（keySet/entrySet），remove/clear 写穿。

```java
// HashMap#keySet / #entrySet（JDK 21，源码原文）
public Set<K> keySet() {
    Set<K> ks = keySet;
    if (ks == null) { ks = new KeySet(); keySet = ks; }
    return ks;
}
public Set<Map.Entry<K,V>> entrySet() {
    Set<Map.Entry<K,V>> es;
    return (es = entrySet) == null ? (entrySet = new EntrySet()) : es;
}
```

**机制**：`keySet/values` 的缓存字段声明在 `AbstractMap`（transient），`entrySet` 是 HashMap 自己的字段（transient）——SerializationDemo 反射核实：

```text
AbstractMap 字段 keySet     transient=true
AbstractMap 字段 values     transient=true
HashMap 字段 entrySet       transient=true
```

视图的 `remove` 直接调 `removeNode`（KeySet.remove 按 key；EntrySet.remove 按 key+value，matchValue=true，7.2）；`EntryIterator.next()` 返回的 **Node 本身就是 Map.Entry**（Node implements Map.Entry），`entry.setValue()` 直接写节点值。**边界**：视图不是快照，持有视图期间 map 被改，视图内容随之变化；序列化不写视图（10.3）。

### 9.2 HashIterator：按桶下标遍历

**结论**：迭代顺序 = **table 下标升序 + 桶内 next 链顺序**，与插入顺序无关；**扩容会改变迭代顺序**（节点换了桶）。遍历成本 O(capacity + size)——空桶也要逐个扫过。

```java
// HashMap.HashIterator（JDK 21，构造与 nextNode，源码原文）
HashIterator() {
    expectedModCount = modCount;
    Node<K,V>[] t = table;
    current = next = null;
    index = 0;
    if (t != null && size > 0) { // advance to first entry
        do {} while (index < t.length && (next = t[index++]) == null);
    }
}
final Node<K,V> nextNode() {
    Node<K,V>[] t;
    Node<K,V> e = next;
    if (modCount != expectedModCount)
        throw new ConcurrentModificationException();
    if (e == null)
        throw new NoSuchElementException();
    if ((next = (current = e).next) == null && (t = table) != null) {
        do {} while (index < t.length && (next = t[index++]) == null);
    }
    return e;
}
```

**可运行验证**（ResizeSplitDemo.java，JDK 21 运行通过）：

```text
插入序 17,1 → keySet 迭代序: [17, 1]（同桶，链表先后）
插入到 13 个、扩容后 keySet 迭代序: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 17]
（Integer 的 hash 就是值；扩容后 17 落到索引 17，排到 12 后面）
```

**机制**：构造时快照 `expectedModCount`，`nextNode` 每步检查；`hasNext` 只看 `next != null` **不检查 modCount**——所以「删倒数第二个元素后循环静默结束」的坑在 Map 视图上同样存在（完整结局表见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)）。`index` 扫的是**当前 table**，扩容后 table 引用变了，迭代器拿着旧 expectedModCount 会在下一步抛 CME（resize 也 ++modCount）。

**边界/代价**：`new HashMap<>(1<<20)` 放 10 个元素，遍历要扫 100 万个桶槽——Javadoc 的 capacity+size 承诺（1.4）在这里兑现为真实成本；需要插入序用 LinkedHashMap，需要排序用 TreeMap。**追问：为什么 HashMap 不维护插入序？** 那需要每个节点额外两个指针（LinkedHashMap 的 before/after）与每次访问的链表维护，HashMap 选择把这份开销留给需要的子类。

### 9.3 forEach / replaceAll 的 modCount 检查

**结论**：`forEach/replaceAll`（JDK 8 默认方法的 HashMap 覆写）直接双层循环扫 table，**开始时快照 mc、结束时检查一次**——与迭代器的「每步检查」不同，修改发生在遍历中途时，异常在**遍历完成后**才抛。

```java
// HashMap#forEach（JDK 21，源码原文）
public void forEach(BiConsumer<? super K, ? super V> action) {
    Node<K,V>[] tab;
    if (action == null) throw new NullPointerException();
    if (size > 0 && (tab = table) != null) {
        int mc = modCount;
        for (Node<K,V> e : tab) {
            for (; e != null; e = e.next)
                action.accept(e.key, e.value);
        }
        if (modCount != mc)
            throw new ConcurrentModificationException();
    }
}
```

**可运行验证**（SerializationDemo.java，JDK 21 运行通过）：

```text
for-each 中 remove → ConcurrentModificationException
Iterator.remove 后: {0=0, 1=1, 3=3, 4=4}
removeIf 后: {0=0, 1=1, 3=3, 4=4}
forEach 中 put → ConcurrentModificationException
```

**边界**：`replaceAll` 只改 value（`e.value = function.apply(...)`），**不递增 modCount**（不是结构修改），但函数里若改了 map 结构，末尾检查同样抛 CME。forEach 中 put 新 key 即使没触发扩容也会被检测到（mc 变了）；遍历中删除的正确姿势（iterator.remove / removeIf / 并发容器）归 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。Spliterator（KeySpliterator 等）的 characteristics 带 DISTINCT（key/entry），分割与弱一致细节同见该专题。

### 9.4 遍历方式性能：只讲原因

**结论**：遍历键值对用 `entrySet()` 或 `forEach`——**Node 本身就是 Entry**，一次遍历直接拿 key+value，零额外分配；`keySet() + get(key)` 是**两次查找**（先迭代拿 key，再 getNode 定位一遍），大 map 上差距明显；只要 value 用 `values()`。

**机制**：entrySet 迭代器的 `next()` 返回 nextNode() 的节点引用（9.1），get 路径则要走完整的 hash + 桶定位 + 链/树比较（7.1）。**边界**：小 map 上差距可忽略，JIT 内联后更近；具体基准数字与四种遍历方式的对比归 [Map 家族与导航](map-family-and-navigation.md)，本篇只给结构性原因。**实践**：代码评审把 `for (K k : map.keySet()) { V v = map.get(k); }` 列为检查项。

---

## 10. 序列化与克隆

### 10.1 writeObject：capacity + size + 逐对

**结论**：`table/size/modCount/entrySet` 都是 transient，HashMap 自定义 `writeObject`：先 `defaultWriteObject` 写非 transient 字段（threshold、loadFactor），再写 **capacity（桶数）与 size**，最后按 table 顺序逐对写 key/value。**流里不写空桶**，体积只与元素数有关。

```java
// HashMap#writeObject（JDK 21，源码原文；JDK 8 相同）
private void writeObject(java.io.ObjectOutputStream s) throws IOException {
    int buckets = capacity();
    s.defaultWriteObject();          // threshold、loadFactor（@serial 字段）
    s.writeInt(buckets);
    s.writeInt(size);
    internalWriteEntries(s);         // 双层循环：每个节点写 key、value
}
```

`@serialData` Javadoc 原文：*The capacity of the HashMap (the length of the bucket array) is emitted (int), followed by the size (an int, the number of key-value mappings), followed by the key (Object) and value (Object) for each key-value mapping. The key-value mappings are emitted in no particular order.*

**可运行验证**（SerializationDemo.java，刻意预分配 1024 的表只放 2 个元素，JDK 21 + `--add-opens` 运行通过）：

```text
原 map table.length = 1024，size = 2
序列化字节数 = 98
反序列化后 table.length = 16，size = 2，内容 = {a=1, b=2}
```

**机制/边界**：1024 个桶槽没有进流（否则要多写 4KB 级的 null）；写入的 buckets 在反序列化时**被读取但忽略**（10.2），它只是历史兼容字段。key/value 本身按各自类型的序列化规则写——HashMap 不做深拷贝。

### 10.2 readObject：按 size 重建

**结论**：反序列化按 **size 重建表**而不是恢复原表长：`cap = tableSizeFor(ceil(size / loadFactor))`（JDK 21），loadFactor 被钳制在 **[0.25, 4.0]**，然后逐对 `putVal` 重建。

```java
// HashMap#readObject（JDK 21，节选，源码原文）
ObjectInputStream.GetField fields = s.readFields();
float lf = fields.get("loadFactor", 0.75f);
if (lf <= 0 || Float.isNaN(lf))
    throw new InvalidObjectException("Illegal load factor: " + lf);
lf = Math.clamp(lf, 0.25f, 4.0f);
HashMap.UnsafeHolder.putLoadFactor(this, lf);   // loadFactor 是 final，用 Unsafe 写
reinitialize();
s.readInt();                // Read and ignore number of buckets
int mappings = s.readInt(); // Read number of mappings (size)
// … mappings > 0 时：
double dc = Math.ceil(mappings / (double)lf);
int cap = ((dc < DEFAULT_INITIAL_CAPACITY) ? DEFAULT_INITIAL_CAPACITY :
           (dc >= MAXIMUM_CAPACITY) ? MAXIMUM_CAPACITY : tableSizeFor((int)dc));
// … checkArray 校验后建表，逐对 putVal(hash(key), key, value, false, false)
```

**版本差异**（本机 JDK 8/21 源码对照）：

| 点 | JDK 8 | JDK 21 |
| --- | --- | --- |
| 读字段 | `defaultReadObject()` | `readFields()` + `UnsafeHolder.putLoadFactor`（写 final 字段） |
| lf 钳制 | `Math.min(Math.max(0.25f, loadFactor), 4.0f)` | `Math.clamp(lf, 0.25f, 4.0f)` |
| 容量公式 | `fc = mappings/lf + 1.0f` | `dc = Math.ceil(mappings/lf)` |
| 数组校验 | `SharedSecrets.getJavaOISAccess().checkArray` | `SharedSecrets.getJavaObjectInputStreamAccess().checkArray` |

**机制**：钳制 loadFactor 与 `checkArray` 都是**防恶意序列化流**——伪造超大 size/容量会在建表前被拦截（OOM 攻击面）。`putVal(..., false, false)` 的 evict=false 让 LinkedHashMap 反序列化时不触发淘汰（4.5）。**边界**：反序列化后的表长与原 map 无关（实测 1024 → 16）；迭代顺序可能与原 map 不同（表长变了，9.2）；`reinitialize` 把 table/视图/modCount/threshold/size 全部清零重来。

### 10.3 视图不序列化与 clone

**结论**：三个视图字段全 transient，**不参与序列化**；反序列化后首次调 `keySet()` 等会重新创建视图。`clone()` 是**浅拷贝**：`super.clone()` + `reinitialize()` + `putMapEntries(this, false)` 重建一张新表，key/value 对象本身不克隆。

```java
// HashMap#clone（JDK 21，源码原文）
public Object clone() {
    HashMap<K,V> result;
    try {
        result = (HashMap<K,V>)super.clone();
    } catch (CloneNotSupportedException e) {
        throw new InternalError(e);   // shouldn't happen, since we are Cloneable
    }
    result.reinitialize();
    result.putMapEntries(this, false);
    return result;
}
```

**边界/实践**：改克隆体的 value 会影响原 map 引用的同一对象（浅拷贝）；需要独立副本用 `new HashMap<>(原map)`（同样浅拷贝 key/value，但表独立）或逐值深拷贝。SerializationDemo 实测反序列化副本可正常 put 修改，与原 map 互不影响（表结构层面）。

---

## 11. 性能与容量工程

### 11.1 扩容总代价与预分配

**结论**：从 16 扩到容纳 n 个元素，历次搬迁总量 ≈ 16 + 32 + … + n < 2n，**均摊 O(1)**；但每次扩容是 O(当前size) 的同步停顿，且新旧表瞬时共存。预分配把这笔账一次性付清。

| 策略 | 写法 | 适用 |
| --- | --- | --- |
| 精确预分配 | `HashMap.newHashMap(n)`（JDK 19+）或 `(int)(n/0.75f)+1` | 已知元素数（批量加载、缓存预热） |
| 复制预分配 | `new HashMap<>(otherMap)` | 从已有 map 派生（3.3 公式） |
| 默认懒加载 | `new HashMap<>()` | 规模未知、可能很小 |
| 避免大表小 map | 不要 `new HashMap<>(1<<20)` 放几十条 | 遍历成本 capacity+size（9.2） |

### 11.2 String / Integer 作 key 的 hash 特征

**结论**：String 与 Integer 是 HashMap 最常见的 key，它们的 hash 特征决定了典型分布与典型坑：

| key 类型 | hashCode | 扰动后特征 | 典型坑 |
| --- | --- | --- | --- |
| `String` | 31 多项式，结果缓存在 `hash` 字段（JDK 21 另有 `hashIsZero`） | 分布均匀；长串只算一次 | 碰撞可离线构造（HashDoS，[哈希契约 §5](hash-contract-and-special-maps.md)） |
| `Integer` | **就是 value 本身**（`Integer#hashCode(int)`：`return value;`） | 小值扰动不变（`h>>>16 == 0`） | **步长为容量因子的等差数列全碰撞**：容量 16 时 16/32/48/64… 的 `hash & 15` 全为 0，挤进 0 号桶 |
| `Long` | `(int)(value ^ (value>>>32))` | 高 32 位折叠 | 与 Integer 类似的低位规律 |
| `record` | 编译器按组件生成 | 取决于组件 | 组件含数组/可变对象时契约失效（[哈希契约 §2.4](hash-contract-and-special-maps.md)） |

Integer 的例子可以直接心算验证：`spread(16) = 16 ^ 0 = 16`，`16 & 15 = 0`；`spread(32) = 32`，`32 & 15 = 0`——**用「16 的倍数」做 key 在容量 16 的表里全部同桶**，树化兜底前是 O(n) 链表。这类「业务 ID 恰好是 2 的幂倍数」的场景（分片号、页号 × pageSize）要警惕。

### 11.3 容量相关的内存与 GC

**结论**：HashMap 的内存 = 桶数组（capacity × 4/8 字节引用）+ 每节点一个 Node（对象头 + hash/key/value/next）+ key/value 本身；树化桶节点翻倍（6.7）。**删除不缩容**：clear/删光元素后大表仍在，直到 map 本身被回收。

**实践**：长生命周期的大 map 定期评估「capacity 是否远大于 size」；需要收缩就重建（`new HashMap<>(旧map)` 或 newHashMap(size)）；海量原始类型键值（`HashMap<Integer,Integer>` 的装箱开销）考虑原始类型集合库或数组，装箱与 GC 的完整讨论见 [总结 §13.1](summary.md) 与 [Map 家族与导航](map-family-and-navigation.md)。

---

## 12. 选型：HashMap 与它的邻居们

**结论**：单线程、无序、允许 null 的键值映射，HashMap 是默认答案；其余需求各有一个更对的容器。

| 维度 | HashMap | Hashtable | ConcurrentHashMap | LinkedHashMap | TreeMap |
| --- | --- | --- | --- | --- | --- |
| 引入 | 1.2 | 1.0 | 1.5（8 重写） | 1.4 | 1.2 |
| 底层 | Node[] + 链表 + 红黑树 | Entry[] + 链表（**无树化**） | Node[] + 链表 + 红黑树（TreeBin） | HashMap + before/after 双向链表 | 红黑树 |
| 顺序 | 无（桶序，扩容会变） | 无 | 无 | 插入序 / 访问序 | 排序序 |
| null | 1 个 null key、多 null value | 都不允许 | 都不允许 | 同 HashMap | key 不允许（自然排序），value 允许 |
| 线程安全 | 否 | 方法级 synchronized | CAS + 桶头锁 | 否 | 否 |
| get/put | 均摊 O(1)，最坏 O(log n) | O(1)~O(n) | 均摊 O(1) | 均摊 O(1) | O(log n) |
| 迭代 | fail-fast | fail-fast | 弱一致 | fail-fast（accessOrder 下 get 也改 modCount） | fail-fast |
| 典型场景 | 通用查找表 | 遗留代码 | 并发共享 | LRU / 保序 | 范围查询 / 排序 |

源码级展开各归其位：Hashtable/Properties/EnumMap 见 [Map 家族与导航](map-family-and-navigation.md)；ConcurrentHashMap 见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)；LinkedHashMap 三钩子与 LRU 见 [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)；TreeMap 红黑树与导航见 [TreeMap 与排序体系](treemap-and-comparison.md)；并发选型决策表见 [集合的线程安全选型](thread-safe-collections-selection.md)。

**边界/追问**：「Hashtable 慢所以不用」只对了一半——它的问题是**锁粒度粗 + 迭代要外部同步 + 无树化**，而不是 synchronized 本身；虚拟线程下（JDK 21）synchronized 容器还有 pinning 问题（JDK 24 JEP 491 解决），见 [总结 §11.6](summary.md)。「HashMap 最坏 O(log n)」要带前提（6.7）。「LinkedHashMap 是 HashMap 的子类所以更慢」——常态路径只多一次链表指针维护，量级不变，LRU 场景它是唯一手写基石。

---

## 13. 高频追问集

**Q1：HashMap 底层结构，JDK 7 和 8 有什么区别？**
期望答案：7 是 Entry[] + 链表、头插、构造即分配、4 次移位扰动、扩容 transfer 重新 indexFor；8 是 Node[] + 链表 + 红黑树、尾插、懒加载、`h^(h>>>16)` 一次扰动、扩容按 `e.hash & oldCap` 拆 lo/hi 链保序。加分：7u6 后建表也改懒加载、alternative hashing 被 8 的树化取代（1.2）。

**Q2：put 一个元素的完整流程？**
期望答案：hash(k) 扰动 → 表空先 resize → `(n-1)&hash` 定位 → 桶空 newNode；桶头命中（hash 相等 + ==/equals）走覆盖；TreeNode 走 putTreeVal；否则链表尾插，binCount≥7 触发 treeifyBin（表长<64 则改为扩容）→ 覆盖路径返回旧值（onlyIfAbsent 或旧值 null 才写）；新增路径 ++modCount、++size>threshold 再 resize、afterNodeInsertion（4.2）。

**Q3：hash 为什么右移 16 位再异或？**
期望答案：定位只用低位掩码，高 16 位本来被丢弃；异或让高位参与桶定位，缓解「只有高位差异」的系统性碰撞（Float 连续整数是 Javadoc 点名的例子）。一次移位一次异或几乎免费，且有树兜底所以不需要 JDK 7 的多次混合。边界：差异在 16+log₂n 位之上仍救不回；同 hash 攻击扰动无效（2.1~2.2）。

**Q4：容量为什么必须是 2 的幂？**
期望答案：`(n-1)&hash` 等价 `hash % n` 且对负数天然落在 [0,n-1]，位运算便宜；扩容时掩码恰好多一位，`e.hash & oldCap` 一次位测试完成 lo/hi 分流。tableSizeFor 用「减 1 → 五次移位或 → 加 1」向上取整，上限 1<<30（2.3~2.4）。

**Q5：扩容怎么迁移？为什么不重新计算 hash？**
期望答案：newCap=oldCap<<1、newThr=oldThr<<1；每桶按 `e.hash & oldCap` 拆 lo（留原下标 j）/hi（j+oldCap）两条链，尾插保序；Node.hash 是 final 缓存，扩容只做位测试，不重调 hashCode、不重取模。树桶走 split，≤6 退化。单次 O(n)、均摊 O(1)；并发仍不安全（第 5 章）。

**Q6：树化条件？8、6、64 怎么来的？**
期望答案：向已有 ≥8 节点的桶插入时 treeifyBin（put 路径第 9 个节点、compute 路径第 8 个，binCount 口径不同），表长 <64 先扩容；8 来自 λ≈0.5 泊松分布 P(8)≈6×10⁻⁸（亿分之六），TreeNode 约两倍大小所以只在值得时用；6 是 split 退化阈值，8/6 之间留滞后带防抖；64≥4×8 避免扩容与树化阈值冲突。removeTreeNode 另有「树形态太小」退化（2~6 节点间触发）（第 6 章）。

**Q7：loadFactor 为什么 0.75？**
期望答案：空间与时间的折中（Javadoc 原文 good tradeoff）；高了碰撞多查找慢，低了浪费空间扩容频繁；0.75 配合 2 的幂扩容使桶平均装填 ≈0.5，泊松推导才成立。一般不改它（3.2）。

**Q8：key 可以为 null 吗？**
期望答案：可以，一个：hash(null)=0 落 tab[0]，重复 put 覆盖；value 可以多个 null。get 返回 null 有二义性用 containsKey 消歧；CHM/Hashtable 禁 null（并发下无法原子消歧），TreeMap 自然排序 null key NPE（8.1）。

**Q9：HashMap 线程安全吗？怎么解决？**
期望答案：不安全，任何版本。7 头插扩容可能成环死循环，8 尾插不成环但覆盖丢数据、size 不准、迭代 CME。解决：并发读写换 ConcurrentHashMap（CAS+桶头锁）；读多写极少且快照可接受用不可变 map 整体替换；遗留同步用 synchronizedMap（迭代仍需手动锁）。时序与源码见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)。

**Q10：computeIfAbsent 有什么坑？**
期望答案：映射函数里改 map——JDK 8 静默损坏（新节点写进旧表，条目丢失），JDK 9+ 尽力检测抛 CME（本机 8/11/21 源码核实）；返回 null 不建映射；key 存在但值 null 也调函数；新建节点头插（与 put 尾插不同）；CHM 里持桶锁要短小、递归抛 Recursive update。null 语义本身 8/21 一致，「JDK 9 改 null 语义」是误传（7.4）。

**Q11：初始容量怎么设？**
期望答案：构造参数是容量不是元素数；存 n 条免扩容要 `ceil(n/0.75)` 向上取 2 的幂，手算 `(int)(n/0.75f)+1`，JDK 19+ 直接 `HashMap.newHashMap(n)`。`new HashMap<>(1000)` 容量 1024 阈值 768 会扩一次，`newHashMap(1000)` 容量 2048 不扩。过大反而遍历慢（capacity+size）（3.4~3.5）。

**Q12：遍历哪种方式快？**
期望答案：entrySet 或 forEach——Node 本身是 Entry，一次遍历零额外分配；keySet+get 是两次查找；只要值用 values。数字基准归 Map 家族专题，结构原因见 9.4。

**Q13：为什么 String 适合当 key？**
期望答案：不可变 → hash 稳定；hashCode 缓存在 hash 字段（JDK 21 加 hashIsZero）只算一次；31 多项式分布均匀、equals 便宜。边界：hash 算法公开可离线构造碰撞（HashDoS），树化只是缓解。完整论证见 [哈希契约与键设计 §3.2/§5](hash-contract-and-special-maps.md)。

**Q14：Node 里为什么要存 hash 字段？**
期望答案：① 扩容/树化分流只做位测试，不重算 hashCode（昂贵 hash 只算一次）；② 桶内比较先比 hash 再 equals，hash 不同直接跳过；③ final 缓存把 key 的 hash 冻结在插入时刻——可变 key 因此变成查不到删不掉的幽灵条目。代价是每节点 4 字节（5.3）。

**Q15：HashMap 树化后有 TreeBin 吗？树化后迭代顺序变吗？**
期望答案：没有。TreeBin（root + lockState 读写锁）是 ConcurrentHashMap 的内部类；HashMap 树桶的桶头就是根 TreeNode，moveRootToFront 保证根在 next 链首位。迭代顺序不变——树化/split/untreeify 都保持 next 链相对顺序，变的只是查找路径（1.3、6.5）。

---

## 14. 参考资料

- Oracle Java 21 API · HashMap：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html>（类 Javadoc 的性能承诺、not synchronized、泊松注释的渲染版）
- Oracle Java 21 API · Map：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html>（computeIfAbsent 等默认方法契约）
- Oracle Java 8 API · HashMap：<https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html>
- OpenJDK 源码仓库：jdk21u <https://github.com/openjdk/jdk21u>、jdk8u <https://github.com/openjdk/jdk8u>、jdk7u <https://github.com/openjdk/jdk7u>（`src/java.base/share/classes/java/util/` 或 `jdk/src/share/classes/java/util/`）
- JDK 7u6 alternative hashing 说明：<https://docs.oracle.com/javase/8/docs/technotes/guides/collections/changes7.html>（本篇只一句带过，详见哈希契约专题）
- 本机源码：JDK 21 corretto-21.0.6 / JDK 8u202 / JDK 11 corretto-11.0.24 / JDK 23 openjdk-23.0.2 的 src.zip（路径见开篇版本基线）；可运行示例在 `/tmp/cxb-collections/hashmap/`（HashSpreadDemo、TableSizeForDemo、ResizeSplitDemo、TreeifyDemo、NullSemanticsDemo、ComputeIfAbsentCmeDemo、SerializationDemo）；Float 掩码边界与预扩公式两个临时对照示例的输出已内嵌正文（2.2、3.3）
- 本文源码锚点（JDK 21，除注明外）：`HashMap#hash / #tableSizeFor / #putVal / #resize / #treeifyBin / #getNode / #removeNode / #getOrDefault / #putIfAbsent / #computeIfAbsent / #computeIfPresent / #compute / #merge / #forEach / #replaceAll / #writeObject / #readObject / #clone / #putMapEntries / #newHashMap / #calculateHashMapCapacity`、`HashMap.Node`、`HashMap.TreeNode#find / #putTreeVal / #treeify / #split / #untreeify / #removeTreeNode / #moveRootToFront / #tieBreakOrder / #comparableClassFor / #balanceInsertion`、`HashMap.HashIterator#nextNode / #remove`、`LinkedHashMap.Entry`、`Integer#hashCode(int)`、`String#hashCode`；JDK 8 对照：`HashMap#getNode(int,Object) / #putMapEntries / #computeIfAbsent（无 modCount 检查）/ #readObject`；JDK 7 对照（openjdk/jdk7u）：`HashMap#transfer / #addEntry / #createEntry / #indexFor / #hash(int) / #putForNullKey / #inflateTable（7u 当前）`
- 兄弟专题：[Java 集合常见面试题总结](summary.md)、[集合框架全景](collection-framework-overview.md)、[哈希契约与键设计](hash-contract-and-special-maps.md)、[LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)、[TreeMap 与排序体系](treemap-and-comparison.md)、[Map 家族与导航](map-family-and-navigation.md)、[Set 家族与去重](set-family-and-dedup.md)、[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)、[不可变集合与工具类坑](immutable-collections-and-pitfalls.md)、[集合的线程安全选型](thread-safe-collections-selection.md)、[并发容器与阻塞队列](../concurrency/concurrent-collections.md)

---

## 附：一页速记

**结构**
1. JDK 7：Entry[] + 链表、头插、构造即分配（7u 后续更新改懒加载）；JDK 8+：Node[] + 链表 + 红黑树、尾插、首次 put 建表。
2. Node{final hash, final key, value, next}；TreeNode extends LinkedHashMap.Entry（before/after）→ 树化不丢遍历顺序。
3. **HashMap 没有 TreeBin**；桶头 = 根 TreeNode（moveRootToFront）。TreeBin + lockState 是 ConcurrentHashMap 的。
4. threshold 双重身份：建表前存初始容量，建表后 = capacity × loadFactor；loadFactor 是 final。

**hash 与容量**
5. `hash = h ^ (h >>> 16)`：高 16 位折进低位；null → 0。救不了「差异在 16+log₂n 位之上」与同 hash 攻击。
6. 容量 2 的幂：`(n-1)&hash ≡ %n`（负数也落 [0,n-1]）；tableSizeFor = 减 1 → 填 1 → 加 1，上限 1<<30。
7. 0.75 是时空折中（Javadoc 原文）；λ≈0.5 泊松 → P(桶长 8)≈亿分之六。
8. 预分配：`newHashMap(n)`（JDK 19，ceil(n/0.75)）或手算 n/0.75+1；构造参数是容量不是元素数。

**put / resize**
9. putVal：表空 resize → 掩码定位 → 桶空 newNode → 桶头命中 → 树 putTreeVal → 链尾插（binCount≥7 treeifyBin）→ 覆盖返回旧值 / 新增 ++modCount、++size>threshold 扩容。
10. put 路径第 9 个节点树化、compute 路径第 8 个（binCount 口径不同）；表长 <64 时 treeifyBin 改为扩容。
11. putIfAbsent 会覆盖 null 旧值；覆盖路径不改 size/modCount。
12. resize：newCap/newThr 翻倍；`e.hash & oldCap == 0` 留 j（lo），否则 j+oldCap（hi），保序、不重算 hash（Node.hash final）。
13. 到 1<<30 后 threshold=MAX_VALUE 永不扩容；单次 O(n)、均摊 O(1)；并发 7 成环 8 丢数据，都不安全。

**树化**
14. 8 树化 / 6 退化（split）/ 64 门槛；8 与 6 之间留滞后带；TreeNode ≈ 2× Node。
15. 树排序主键 hash；同 hash 用 compareTo（须 Comparable<自身>），否则 tieBreakOrder（类名 → identityHashCode）。
16. 同 hash 且不可比较 → find 可能全树搜索 O(n)；「最坏 O(log n)」前提是 hash 互异或可比较。
17. removeTreeNode 按树形态退化（2~6 节点间触发），不是数到 6；Iterator.remove 传 movable=false。

**get / remove / compute**
18. 命中判定统一：hash 相等 && (== || equals)；getNode 桶头先查。
19. remove(key) → matchValue=false, movable=true；remove(k,v)/EntrySet.remove → matchValue=true；Iterator.remove → movable=false。
20. getOrDefault：key 存在值 null → 返回 null 不给默认；computeIfAbsent/merge 把 null 值当 absent，computeIfPresent 当 present。
21. computeIfAbsent：映射函数返回 null 不建映射；函数里改 map → JDK 8 静默损坏、JDK 9+ 抛 CME；新建节点头插。
22. merge 的 value 为 null 直接 NPE（Collectors.toMap null value 炸的根源）。

**null / 迭代 / 序列化**
23. 一个 null key（tab[0]）、多个 null value；get null 二义性用 containsKey 消歧；CHM 因此禁 null。
24. 迭代 = 桶下标序 + 链序，扩容会变；成本 capacity+size；hasNext 不查 modCount。
25. forEach/replaceAll 末尾查一次 modCount；replaceAll 本身不 ++modCount。
26. 序列化写 capacity+size+逐对，不写空桶；readObject 按 size 重建（lf 钳 0.25~4.0），视图 transient；clone 浅拷贝。

**选型**
27. 单线程无序 HashMap；并发 CHM；保序/LRU LinkedHashMap；排序/范围 TreeMap；Hashtable 遗留（无树化、粗锁）。
28. Integer key 的 hash 就是值：容量 16 时 16 的倍数全落 0 号桶；String hash 有缓存但碰撞可构造。

**一句话**
> HashMap 的每个「常识」背后都有一段可验证的源码：扰动是一次异或、扩容是一次位测试、树化是千万分之一的兜底——能说出它们**何时失效**，才算真的读过。