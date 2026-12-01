# 字符串算法：KMP、Trie、AC 自动机与 Manacher

> 一句话概括：字符串算法的共同主题是**复用已经比较过的信息**——KMP 复用模式串的 border，Z 算法复用最右匹配盒，Trie 复用公共前缀，AC 自动机复用后缀链，Manacher 复用回文的对称性；把这五种「复用」讲清楚，比背五个模板更有价值。

预计阅读时间：大约 80 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

版本基线：JDK 21 基线（JDK 25 为当前最新 LTS），示例代码使用 Java 21；JDK 源码锚点取自 OpenJDK 21.0.6 的 `java.base`（Amazon Corretto 构建），算法代码均在本机 JDK 21.0.6 上编译运行验证。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触字符串 | 1.1、1.4、2.1~2.3、5.1、7.1 | `String` 怎么存、KMP 在干什么、Trie 长什么样 |
| 中级 / 日常开发 | 2、3.1~3.2、4、5.2~5.3、6.2~6.4、9.2 | KMP 的 π 与失配表、`indexOf` 的真实实现、敏感词与补全 |
| 高级 / 准备面试 | 2.2、2.4、2.6、3.3、4、6.1~6.4、7.2~7.4、8 | 复杂度证明、两种 next 定义的对应、Manacher 线性性 |
| 资深 / 做选型 | 3.5、5.2~5.3、6.4、9、10 | 匹配算法对比、Trie 空间账本、AC 与 DFA 的取舍、ReDoS 防御 |

目录：

1. 字符串基础：三层「长度」与 Java 的内存表示
2. 暴力匹配与 KMP
3. 其他单模式匹配：Z、Rabin-Karp、BM 与 Sunday
4. Java 源码：`String#indexOf` 为什么不用 KMP
5. Trie：前缀树的结构、空间与变体
6. AC 自动机：多模式匹配与敏感词过滤
7. 回文：从中心扩展到 Manacher
8. 字符串哈希与进阶结构
9. 工程视角：正则、解析与 Unicode
10. 边界与翻车清单
11. 高频追问集
12. 参考资料

---

## 1. 字符串基础：三层「长度」与 Java 的内存表示

### 1.1 `String` 不可变与两套内部表示

**结论**：Java 的 `String` 是 `final` 类，内部是 `private final byte[] value` 加一个 `private final byte coder`。`coder == LATIN1(0)` 时每个字符占 1 字节，`coder == UTF16(1)` 时每个字符占 2 字节——这就是 JDK 9 引入的「紧凑字符串」（Compact Strings）。

```java
// java.lang.String（JDK 21，字段声明）
public final class String implements java.io.Serializable, Comparable<String>, CharSequence {
    private final byte[] value;
    private final byte coder;      // LATIN1 = 0, UTF16 = 1
    private int hash;              // 懒计算的哈希缓存
    private boolean hashIsZero;    // 哈希恰好为 0 时，避免每次重算
    static final boolean COMPACT_STRINGS;   // 默认 true，可由 -XX:-CompactStrings 关闭
}
```

源码锚点：`String#value`、`String#coder`、`String#COMPACT_STRINGS`（JDK 21 中 `COMPACT_STRINGS` 在静态初始化块里被置为 `true`）。

不可变带来四个直接好处：hash 可以缓存、天然线程安全、可以安全地作为 `HashMap` 的 key、字符串字面量可以共享。代价是任何「修改」都要产生新对象，循环里用 `+` 拼接会退化成 `O(n²)`。

「紧凑」只对 Latin-1 范围（`U+0000`~`U+00FF`）生效。一个中文字符、一个 emoji 都会让整个字符串升级为 UTF-16 存储。注意 `String(char[])`、`substring` 等构造路径在 JDK 21 中会尽量压缩回 LATIN1，因此**内容相同的两个 `String` 一定有相同的 coder**——`String#equals` 才可以放心地用 coder 做短路。

**边界与代价**：`String.length()` 返回的是 UTF-16 **code unit（char）** 的个数，不是字符数、更不是字节数。三套长度必须分清：

| 字符串 | `length()`（char） | `codePointCount` | UTF-8 字节 | 内部 coder |
| --- | --- | --- | --- | --- |
| `"abc"` | 3 | 3 | 3 | LATIN1（3 字节） |
| `"中文"` | 2 | 2 | 6 | UTF16（4 字节） |
| `"😀"`（U+1F600） | 2 | 1 | 4 | UTF16（4 字节，代理对） |
| `"é"`（NFC，U+00E9） | 1 | 1 | 2 | LATIN1（1 字节） |
| `"é"`（NFD，`e` + U+0301） | 2 | 2 | 3 | UTF16（4 字节） |

上表最后两行是同一个「人眼看到的字符」，但长度、字节数、`equals` 结果全都不同。编码层的完整推导（UTF-8 变长规则、UTF-16 代理对、GBK 与 BOM）见 [数据表示与编码](../computer-fundamentals/data-representation-and-encoding.md)。

**实践与追问**：面试常问「`"😀".length()` 是多少」——答案是 2。再追问「怎么正确截断」：按 code point 截断要用 `offsetByCodePoints` / `codePoints()`，按显示宽度截断还要考虑东亚宽字符与组合字符，工程上通常交给 ICU4J 的 `BreakIterator`。用 `substring(0, 1)` 截 emoji 会得到半个代理对，JSON 序列化、数据库写入、日志打印都可能变成 `?` 或乱码。

### 1.2 `StringBuilder` 的扩容账本

**结论**：`StringBuilder` 默认容量 16 个 char，扩容策略是「旧容量 × 2 + 2」，并做溢出保护；已知结果大小时应预先 `new StringBuilder(capacity)`，省掉多次数组复制。

```java
// java.lang.AbstractStringBuilder（JDK 21）
private void ensureCapacityInternal(int minimumCapacity) {
    int oldCapacity = value.length >> coder;          // 按 char 计
    if (minimumCapacity - oldCapacity > 0) {
        value = Arrays.copyOf(value, newCapacity(minimumCapacity) << coder);
    }
}

private int newCapacity(int minCapacity) {
    int oldLength = value.length;
    int newLength = minCapacity << coder;
    int growth = newLength - oldLength;
    int length = ArraysSupport.newLength(oldLength, growth, oldLength + (2 << coder));
    if (length == Integer.MAX_VALUE) {
        throw new OutOfMemoryError("Required length exceeds implementation limit");
    }
    return length >> coder;
}
```

`ArraysSupport#newLength(old, minGrowth, prefGrowth)` 返回 `old + max(minGrowth, prefGrowth)`。LATIN1 下 `prefGrowth = oldBytes + 2`，新容量是 `2n + 2` 个 char；UTF16 下 `prefGrowth = oldBytes + 4` 字节，换算成 char 同样是 `2n + 2`。这与老版本 `(oldCapacity << 1) + 2` 的观感一致。

**边界与代价**：扩容是摊还 `O(1)`，但单次是 `O(n)` 复制；`+` 拼接在循环里每次都会新建 `String` 和底层数组，即使 javac 自 JDK 9 起把 `+` 编译成 `invokedynamic` 的 `StringConcatFactory`，也改变不了「每轮都复制」的事实。`StringBuilder` 非线程安全，共享场景用 `StringBuffer`（方法级 `synchronized`）或每线程各自持有。

### 1.3 字符串常量池与 `intern` 一句话

字面量 `"abc"` 在类加载时进入字符串常量池（HotSpot 中自 JDK 7 起位于堆内，不再是永久代），`intern()` 返回池中的规范实例。它适合「少量、固定、反复出现」的字符串去重；**不要拿它当无界缓存**——池本身要维护哈希表，大量动态字符串 `intern` 会让字符串表膨胀且难以回收。

### 1.4 编码层面的「长度」陷阱

**结论**：字符串算法里所有下标默认都是 **char 下标**。只要输入可能含 emoji、组合字符或非 BMP 字符，就必须先明确「你要按 char、按 code point 还是按字形簇（grapheme cluster）处理」。三个典型翻车：

1. **截断**：按 `length()/2` 截半，可能把代理对劈开，得到非法 UTF-16；再 `getBytes(UTF_8)` 会把孤立代理替换成 `?`（0x3F）。
2. **反转**：`new StringBuilder(s).reverse()` 会把代理对和组合字符的顺序一起反转，`"👨👩👧"` 这类 ZWJ 序列直接散架。
3. **比较**：`String#compareTo` 按 char 的码元值比较，是 UTF-16 码元序（BMP 内与码点序一致，跨代理对时不一致），不是用户排序；中文按拼音、德文按字典序要交给 `Collator`。

**实践与追问**：面试官问「Java 的 char 和码点什么关系」，标准答法是：`char` 是 16 位无符号整数，能表示 BMP（U+0000~U+FFFF）；BMP 之外的字符用一对代理（high surrogate `0xD800~0xDBFF` + low surrogate `0xDC00~0xDFFF`）表示，所以 `char` 数 ≥ 码点数。再往下就是 UTF-8 的 1~4 字节变长编码，三者不是一回事。

---

## 2. 暴力匹配与 KMP

### 2.1 暴力匹配：为什么会退化成 `O(nm)`

**结论**：暴力匹配在每个对齐位置逐字符比较，一旦失配就把文本指针回退到 `i+1`、模式指针归零，丢掉了「这一段已经匹配过」的全部信息。

```java
static int bruteForce(String t, String p) {
    int n = t.length(), m = p.length();
    for (int i = 0; i + m <= n; i++) {
        int j = 0;
        while (j < m && t.charAt(i + j) == p.charAt(j)) j++;
        if (j == m) return i;
    }
    return -1;
}
```

最坏例子：`t = "aaaa...ab"`、`p = "aaab"`。每个对齐位置都要比较 `m` 次才在最后一个字符失配，总比较次数 `(n-m+1)·m = O(nm)`。典型文本上它往往很快（首字符就大量过滤），但对手构造的输入、或长重复串（DNA、日志模板）会让它变成平方级。

**实践与追问**：`indexOf` 在 JDK 里就是这种「首字符扫描 + 局部比较」的朴素实现（见第 4 节）。所以「JDK 都用暴力，为什么面试还考 KMP」的答案是：API 的典型 pattern 很短、没有预处理预算；而 KMP 解决的是**最坏情况保证**，两者目标不同。

### 2.2 前缀函数 π：定义与递推

**结论**：`π[i]` 是 `p[0..i]` 的**最长真 border 长度**——border 指「既是真前缀又是真后缀」的非空串。`π[0] = 0`，因为单字符没有非空真 border。

形式化定义：`π[i] = max { k | 0 <= k <= i, p[0..k-1] == p[i-k+1..i] }`。

以 `p = "ababaca"` 为例：

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 字符 | a | b | a | b | a | c | a |
| π[i] | 0 | 0 | 1 | 2 | 3 | 0 | 1 |
| 最长 border | 空 | 空 | `a` | `ab` | `aba` | 空 | `a` |

计算递推（`k` 表示「上一个位置的最长 border 长度」）：

```java
static int[] prefixFunction(String p) {
    int m = p.length();
    int[] pi = new int[m];
    for (int i = 1, k = 0; i < m; i++) {
        while (k > 0 && p.charAt(i) != p.charAt(k)) k = pi[k - 1];  // 沿 border 链回退
        if (p.charAt(i) == p.charAt(k)) k++;                        // 成功延长一位
        pi[i] = k;
    }
    return pi;
}
```

**回退为什么是对的**：`p[0..i-1]` 的最长 border 长为 `k`；若 `p[i] != p[k]`，长度 `k+1` 的 border 不存在，更短的候选 `L` 必须同时是 `p[0..k-1]` 的后缀（因为 `p[0..k-1]` 本身是 `p[0..i-1]` 的后缀），也就是「长度为 k 的 border」的 border。所有 border 按长度成链：`k → π[k-1] → π[π[k-1]-1] → … → 0`，所以 `k = π[k-1]` 就是在按长度递减枚举候选，不漏解。

**复杂度**：`k` 每轮最多加 1，而每次 `while` 至少让 `k` 减 1；`k` 从 0 出发、上界 `m`，所以整个循环的 `while` 总次数不超过 `m`。预处理 `O(m)`。

**边界与代价**：`π[i]` 是「长度」不是「下标」，这是后面所有 off-by-one 的根源；`π[0]` 必须为 0；空串直接返回空数组。

### 2.3 匹配阶段：文本指针永不回退

**结论**：把「已匹配长度」记为 `k`。文本指针 `i` 只前进；失配时 `k = π[k-1]`，用已经匹配的后缀继续尝试，而不是回到 `i-k+1` 重比。

```java
static List<Integer> kmpSearch(String t, String p) {
    List<Integer> hits = new ArrayList<>();
    int m = p.length();
    if (m == 0) { hits.add(0); return hits; }
    int[] pi = prefixFunction(p);
    for (int i = 0, k = 0; i < t.length(); i++) {
        while (k > 0 && t.charAt(i) != p.charAt(k)) k = pi[k - 1];
        if (t.charAt(i) == p.charAt(k)) k++;
        if (k == m) {
            hits.add(i - m + 1);    // 0-based 起点
            k = pi[k - 1];          // 允许重叠匹配，继续找
        }
    }
    return hits;
}
```

**为什么文本不用回退**：`k` 的定义是「`t` 以 `i-1` 结尾的后缀中，与 `p` 前缀匹配的最长长度」。失配后把 `k` 缩到 `π[k-1]`，等价于把模式串右移 `k - π[k-1]` 位，而这个位移量恰好保证了新的 `k` 位仍然匹配——这正是 border 的定义。文本 `t[i]` 还没被消费，继续用它和 `p[k]` 比较即可。

**匹配成功后为什么回退到 `π[m-1]`**：要找重叠出现。`p` 的最长 border 是 `π[m-1]`，它同时是 `p` 的后缀和前缀，所以下一次可能的匹配可以从这个 border 接上。`"aaaa"` 在 `"aaaaa"` 中要在 0 和 1 都命中，靠的就是这一步；忘记回退只会得到 0。

**复杂度**：预处理 `O(m)`，匹配 `O(n)`（同样的势能论证：`k` 每字符最多加 1，回退总次数不超过 `n`），总额 `O(n+m)`，额外空间 `O(m)`。

### 2.4 `next` 数组的两种定义与对应关系

这是 KMP 面试最容易翻车的地方。市面上的「next 数组」至少有三套写法，它们**不是三个算法**，只是同一张 border 表的不同索引约定。

| 写法 | 定义 | 失配动作（`j` 为已匹配长度 / 失配位置） | 匹配成功 |
| --- | --- | --- | --- |
| 前缀函数 `π`（长度 `m`） | `π[i]` = `p[0..i]` 的最长真 border | `j = π[j-1]` | `j = π[m-1]` |
| 右移失配表 `fail`（长度 `m+1`） | `fail[0] = 0`，`fail[j] = π[j-1]`（`j ≥ 1`） | `j = fail[j]` | `j = fail[m]` |
| `-1` 哨兵版（长度 `m+1`） | `fail'[0] = -1`，`fail'[j] = π[j-1]` | `while (j != -1 && ...) j = fail'[j]; 然后 j++` | `j = fail'[m]` |

对应关系只有一条：**右移版是把 π 整体右移一格、在头部补 0（或 -1）**，即 `fail[j] = π[j-1]`，反过来 `π[i] = fail[i+1]`。右移版多出来的那一格 `fail[m]` 专供「匹配成功后回退」，值等于 `π[m-1]`。

转换代码只有一行核心：`for (int j = 1; j <= m; j++) fail[j] = pi[j - 1];`，`fail[0]` 保持 0（或 -1）。

以 `"ababaca"` 为例：`π = [0,0,1,2,3,0,1]`，`fail = [0,0,0,1,2,3,0,1]`。注意 `fail[7] = π[6] = 1`，这正是匹配成功后要跳到的位置。

**常见错误版本**（每一条都能在面试代码里见到）：

1. **用 `π[j]` 而不是 `π[j-1]` 回退**。`"aaaa"` 在 `j=3` 失配时 `π[3]=3`，`j` 停在 3 不动，死循环；正确值是 `π[2]=2`。
2. **把 π 定义成「包含自身」的 border**。`"aaaa"` 会得到 `π[3]=4`，`j = π[j]` 直接越界。
3. **`fail` 表只开 `m` 个格子却读 `fail[m]`**。匹配成功后数组越界；要么开 `m+1`，要么显式写 `j = pi[m-1]`。
4. **匹配成功后不回退**，漏掉所有重叠出现。
5. **失配时让文本指针回退**（`i -= k-1`），逻辑没错但退化回暴力，白写 KMP。
6. **`while` 条件写成 `k >= 0` 却访问 `p.charAt(k)`**，`k` 为 0 时 `π[-1]` 越界。

**`nextval` 优化**：如果回退后要比较的字符和刚失配的字符相同，那必然再次失配，可以继续跳。

```java
// 在 fail 表上做一次「路径压缩」，不改变渐进复杂度
for (int j = 1; j < m; j++) {
    if (p.charAt(j) == p.charAt(fail[j])) {
        fail[j] = fail[fail[j]];
    }
}
```

它减少的是**常数**（重复字符多的模式串收益明显，如 `"aaaaab"`），不是数量级。

### 2.5 可运行实现与单元测试式示例

把 2.2、2.3 的两段代码放进同一个类，跑下面这组用例（已在本机 JDK 21.0.6 验证）：

```java
public class KmpDemo {
    // prefixFunction、kmpSearch 见 2.2 / 2.3
    public static void main(String[] args) {
        System.out.println(Arrays.toString(prefixFunction("ababaca"))); // [0, 0, 1, 2, 3, 0, 1]
        System.out.println(Arrays.toString(prefixFunction("aaaa")));    // [0, 1, 2, 3]
        System.out.println(kmpSearch("aaabaaa", "aaa"));                // [0, 4]
        System.out.println(kmpSearch("aaaaa", "aaaa"));                 // [0, 1] 重叠
        System.out.println(kmpSearch("abababacababaca", "ababaca"));    // [2, 8]
        System.out.println(kmpSearch("abc", ""));                       // [0] 约定
        System.out.println(kmpSearch("ab", "abc"));                     // []
    }
}
```

这组用例覆盖了四个易错点：`π` 的 border 链（`ababaca`）、全重复串（`aaaa`）、重叠匹配（`aaaaa`）、以及空模式/模式比文本长的边界。

### 2.6 KMP 的边界与代价

时间 `O(n+m)`、空间 `O(m)`。适合单模式、要求最坏保证、文本只能单向读（网络流、日志流）；不适用多模式（用 AC）、模式极短且只调用一次（预处理不划算）、按 code point 匹配。隐藏成本是每次调用都要重新建表，且 `π` 的随机访存对 CPU 缓存不友好，短串上常输给朴素实现。

**实践与追问**：面试让你手写 KMP，先写 `prefixFunction` 并**用 `"ababaca"` 手工演算一遍**，再写匹配；写完主动说「匹配成功要回退到 `π[m-1]` 才能找重叠」。如果面试官只要「是否存在」，可以省掉 `hits` 列表直接返回。若输入是 `int[] codePoints`，把 `charAt` 换成数组下标即可，逻辑不变。

---

## 3. 其他单模式匹配：Z、Rabin-Karp、BM 与 Sunday

### 3.1 Z 算法：最右匹配盒

**结论**：`z[i]` 是 `s` 与后缀 `s[i..]` 的最长公共前缀（LCP）长度，`z[0] = n`。维护当前最靠右的匹配盒 `[l, r)`，盒内的 `z` 值可以用镜像 `z[i-l]` 直接复用。

```java
static int[] zFunction(String s) {
    int n = s.length();
    int[] z = new int[n];
    if (n == 0) return z;
    z[0] = n;
    for (int i = 1, l = 0, r = 0; i < n; i++) {
        if (i < r) z[i] = Math.min(r - i, z[i - l]);              // 盒内复用镜像
        while (i + z[i] < n && s.charAt(z[i]) == s.charAt(i + z[i])) z[i]++;
        if (i + z[i] > r) { l = i; r = i + z[i]; }
    }
    return z;
}
```

`z("abacaba") = [7,0,1,0,3,0,1]`，`z("aaaa") = [4,3,2,1]`（已验证）。`while` 每成功一次都会把 `r` 往右推，`r` 单调不减且上界 `n`，所以总扩展次数 `O(n)`。

**模式匹配用法**：构造 `s = p + '#' + t`（`#` 不在字母表），所有 `z[i] == m` 且 `i > m` 的位置就是匹配起点。预处理 `O(n+m)`，空间 `O(n+m)`，比 KMP 多一份拼接串，但代码更短、也常被用来求「最小循环节」：若 `n % i == 0 && z[i] == n-i`，则 `i` 是一个周期。

**边界与代价**：`z[0]` 必须单独赋值（否则会和自己无限匹配）；分隔符必须不出现在任一串中；Z 与 KMP 在单模式匹配上复杂度相同，但 Z 需要把文本复制进新串，内存翻倍。

### 3.2 Rabin-Karp：滚动哈希

**结论**：把长度为 `m` 的窗口看成一个 `BASE` 进制数，滑动时用「去掉高位、补上低位」在 `O(1)` 内更新哈希；哈希相等后再逐字符验证，避免误判。

```java
static final long MOD = 1_000_000_007;
static final long BASE = 131;

static List<Integer> rabinKarp(String t, String p) {
    List<Integer> hits = new ArrayList<>();
    int n = t.length(), m = p.length();
    if (m == 0) { hits.add(0); return hits; }
    if (m > n) return hits;
    long pow = 1;                                   // BASE^(m-1)
    for (int i = 0; i < m - 1; i++) pow = pow * BASE % MOD;
    long hp = 0, ht = 0;
    for (int i = 0; i < m; i++) {
        hp = (hp * BASE + p.charAt(i)) % MOD;
        ht = (ht * BASE + t.charAt(i)) % MOD;
    }
    for (int i = 0; ; i++) {
        if (hp == ht && t.startsWith(p, i)) hits.add(i);  // 命中后必须验真
        if (i + m >= n) break;
        ht = (ht - t.charAt(i) * pow % MOD + MOD) % MOD;  // 去掉高位
        ht = (ht * BASE + t.charAt(i + m)) % MOD;         // 补上低位
    }
    return hits;
}
```

（`h * 131` 的量级约 `1.3×10^11`，`long` 不会溢出；若担心单模数碰撞，再叠加第二个模数即可。）

滚动公式：`H(i+1) = (H(i) - t[i]·B^(m-1))·B + t[i+m] (mod M)`。

**哈希冲突**：单模数下冲突概率约 `O(nm/M)`，对手可以构造碰撞（类似于 hash flooding）。工程做法是「双哈希」（两个不同模数/基数）或「大模数 + 命中后验真」；后者是必须的，因为再大的模数也不是零碰撞。`String#hashCode` 本质也是 base 31 的多项式哈希，预计算 `31^i` 后同样能做滚动；但它只有 32 位、base 固定，抗碰撞弱，只能当「候选筛」，验真仍应逐字符比较或双哈希。

**适用场景**：多模式且长度相同（把每个模式哈希进 `HashSet`，扫描文本一次）；抄袭检测/文档相似度（对 k-gram 做指纹）；内容定义分块（rsync、去重存储中的 Rabin fingerprint）；二维子矩阵匹配。**不适用**：需要严格最坏保证的在线匹配。

### 3.3 Boyer-Moore：从右往左，跳着走

**结论**：BM 从模式串的**右端**开始比较，失配时用两条规则计算「至少可以跳过多少字符」：坏字符规则看文本中那个失配字符在模式串里最后一次出现的位置，好后缀规则看已经匹配的后缀在模式串里还有没有别的出现位置。

设失配发生在 `p[j]`（`j` 从右往左），文本字符为 `c`：

- **坏字符位移**：`shift1 = j - last[c]`，其中 `last[c]` 是 `c` 在 `p` 中最右出现的下标（不存在记为 `-1`，此时 `shift1 = j + 1`）。
- **好后缀位移**：已匹配的后缀 `p[j+1..m-1]` 在 `p` 中找次右出现；若不存在，找它的最长后缀同时是 `p` 的前缀。预处理出 `shift2[j]`。
- 实际位移取 `max(shift1, shift2)`，且至少为 1。

坏字符表就是 `last[c] = c 在 p 中最右出现的下标`（缺省 `-1`），一次 `O(m)` 扫描即可建好。

**复杂度**：预处理 `O(m + σ)`；原始 BM 最坏 `O(nm)`（坏字符规则单独使用时），加上好后缀规则后仍是 `O(nm)`，Galil 的改进可做到 `O(n)`；最好情况 `O(n/m)`——每次都能跳过一个模式长度。**它是「平均亚线性」算法**，在自然语言、长模式上通常远快于 KMP，因此成为文本编辑器、`grep` 类工具的经典选择。

**边界与代价**：好后缀的预处理是 BM 最容易写错的部分（要区分「完整后缀再次出现」和「后缀的前缀」两种情况）；字母表大时坏字符表占 `σ` 空间；对二进制数据（σ=256）仍然可用，但对短模式收益有限。

### 3.4 Sunday：看窗口后一位

**结论**：Sunday 是 BM 坏字符规则的简化版：失配后直接看**当前窗口后一位**的字符 `c = t[i+m]`，若 `c` 不在模式串中则跳过 `m+1`，否则移到 `c` 在模式串中最右出现的位置之后。

位移公式：`shift = m - last[c]`（`last[c]` 缺省为 `-1`，即 `shift = m + 1`）。实现只比暴力多一张表，常数极小，对短模式往往比 KMP 更快；最坏仍是 `O(nm)`。它适合「模式短、文本长、实现要简单」的场景，不适合需要最坏保证的协议解析。

### 3.5 复杂度与适用场景对比

| 算法 | 预处理 | 匹配最坏 | 额外空间 | 典型优势场景 |
| --- | --- | --- | --- | --- |
| 暴力 | 无 | `O(nm)` | `O(1)` | 短模式、一次性调用、实现最简单 |
| KMP | `O(m)` | `O(n+m)` | `O(m)` | 最坏保证、流式文本、教学/面试 |
| Z | `O(n+m)` | `O(n+m)` | `O(n+m)` | 代码短、求周期/LCP、批量后缀比较 |
| Rabin-Karp | `O(m)` | 期望 `O(n+m)`，最坏 `O(nm)` | `O(1)` | 多模式同长、指纹/去重、二维匹配 |
| BM | `O(m+σ)` | `O(nm)`（Galil 改进 `O(n)`） | `O(m+σ)`（只实现坏字符规则时 `O(σ)`） | 长文本、自然语言、编辑器/grep |
| Sunday | `O(m+σ)` | `O(nm)` | `O(σ)` | 短模式、追求实用速度 |
| AC 自动机 | `O(总长×σ)` | `O(n+z)` | `O(总长×σ)` | 多模式同时匹配 |

（`n` 为文本长度，`m` 为模式长度，`z` 为命中次数，`σ` 为字母表大小。）**实践与追问**：面试常问「KMP 和 BM 怎么选」。答：要最坏线性、文本只能单向读 → KMP；模式较长、文本可随机访问、追求平均速度 → BM/Sunday；多模式 → AC；需要哈希指纹 → Rabin-Karp。再追问「为什么实际工程里 `indexOf` 常常比 KMP 快」——短模式、缓存局部性、无预处理分配，下一节用 JDK 源码回答。

---

## 4. Java 源码：`String#indexOf` 为什么不用 KMP

### 4.1 `String#indexOf(String)` 的 coder 分派

**结论**：JDK 21 的 `String#indexOf(String)` 先比较两个串的 coder，再分派到 `StringLatin1` 或 `StringUTF16` 的字节级实现；它**没有** KMP、BM 或任何预处理。

```java
// java.lang.String#indexOf(String)（JDK 21）
public int indexOf(String str) {
    byte coder = coder();
    if (coder == str.coder()) {
        return isLatin1() ? StringLatin1.indexOf(value, str.value)
                          : StringUTF16.indexOf(value, str.value);
    }
    if (coder == LATIN1) {          // str is UTF16
        return -1;
    }
    return StringUTF16.indexOfLatin1(value, str.value);
}
```

分支只有四种：同 coder 时 LATIN1/LATIN1 走 `StringLatin1#indexOf`（按 byte 比），UTF16/UTF16 走 `StringUTF16#indexOf`（按 char 比）；本串 LATIN1 而模式 UTF16 直接返回 `-1`（Latin1 只含 U+0000~U+00FF，不可能包含宽字符）；本串 UTF16 而模式 LATIN1 走 `StringUTF16#indexOfLatin1`（宽串找窄串，逐 char 展开）。

### 4.2 `StringLatin1#indexOf`：两段式朴素扫描

```java
// java.lang.StringLatin1#indexOf(byte[], int, byte[], int, int)（JDK 21，节选）
byte first = str[0];
int max = (valueCount - strCount);
for (int i = fromIndex; i <= max; i++) {
    if (value[i] != first) {
        while (++i <= max && value[i] != first);   // 先扫首字符
    }
    if (i <= max) {
        int j = i + 1;
        int end = j + strCount - 1;
        for (int k = 1; j < end && value[j] == str[k]; j++, k++);
        if (j == end) return i;                    // 整段比完
    }
}
return -1;
```

上层 `indexOf(byte[], byte[])` 只负责两个早返回：空模式返回 0、空文本返回 -1。

`StringUTF16#indexOfUnsafe` 是同一套逻辑的 16 位版本（用 `getChar` 取字符），它的公开入口 `StringUTF16#indexOf` 与 `StringLatin1#indexOf` 一样标了 `@IntrinsicCandidate`：HotSpot 可以在编译期把它们替换成内建实现（是否生效取决于平台、编译级别与 JVM 实现），但**算法结构仍是朴素扫描**。

**复杂度**：最坏 `O(nm)`（如 `"aaaa...ab"` 找 `"aaab"`），典型接近 `O(n)`（首字符过滤掉绝大多数对齐位置）。两个早返回（空模式返回 0、文本短于模式返回 -1）由包装层完成；`max = valueCount - strCount` 只负责让扫描循环不越界，不要把它当成早返回的来源。

### 4.3 `String#equals` 的短路与 `String#hashCode` 的缓存

```java
// java.lang.String#equals（JDK 21）
public boolean equals(Object anObject) {
    if (this == anObject) {
        return true;                         // ① 同一引用
    }
    return (anObject instanceof String aString)
            && (!COMPACT_STRINGS || this.coder == aString.coder)  // ② coder 不同必不等
            && StringLatin1.equals(value, aString.value);         // ③ 逐字节比
}
```

三个短路点各有依据：① 引用相同直接真；② 内容相同的 `String` 必然有相同 coder（构造与 `substring` 都会尽量压缩），coder 不同就不可能相等；③ 字节数组长度不同直接假，长度相同才逐字节比（`StringLatin1#equals`）。这让常见的「同一个 key 多次 `equals`」几乎零成本。

```java
// java.lang.String#hashCode（JDK 21）
public int hashCode() {
    int h = hash;
    if (h == 0 && !hashIsZero) {
        h = isLatin1() ? StringLatin1.hashCode(value)
                       : StringUTF16.hashCode(value);
        if (h == 0) hashIsZero = true;   // 空串/哈希恰为 0，避免反复计算
        else hash = h;
    }
    return h;
}
```

公式是 `s[0]*31^(n-1) + … + s[n-1]`，第一次计算后缓存在 `hash`；`hashIsZero` 解决「哈希值本来就是 0」时无法用 0 表示「已计算」的问题。源码注释明确说明这两个字段存在**良性数据竞争**（benign data race）：只写其中一个、计算幂等且源于不可变状态，所以不需要内存屏障。`StringLatin1#hashCode` 在 JDK 21 走 `ArraysSupport#vectorizedHashCode`，结果与老版本一致。

更完整的哈希契约、31 的选择与碰撞攻击见 [哈希表原理与工程实现](hash-tables-and-design.md) 的 2.3、6.2 节。

### 4.4 为什么 JDK 不用 KMP

**结论**：不是 KMP 不好，而是 `String#indexOf` 的调用形态与 KMP 的收益模型不匹配。

1. **没有预处理复用**：`indexOf` 每次调用都要重新建表；典型 pattern 只有几个字符，`O(m)` 建表和一次 `int[]` 分配反而比直接比较贵。
2. **短模式的常数决定胜负**：朴素实现的首字符扫描对 CPU 缓存和向量化友好；KMP 的 `π` 查表是随机访存，短串上常数更大。
3. **典型输入不是最坏输入，API 也没有缓存模式的地方**：JDK 不为「对手构造的 `O(nm)` 输入」做承诺，`indexOf` 又是无状态方法，无法像 `Pattern` 那样缓存编译结果；需要抗 DoS 应在业务层限长或换专用库。
4. **最坏情况有兜底**：`@IntrinsicCandidate` 的内建实现可以在硬件层面加速，且 JDK 可以选择在特定平台做向量化；引入 KMP 会放弃这些优化路径。

**实践与追问**：如果业务确实需要「同一敏感模式匹配海量文本」，正确做法不是每次 `String#indexOf`，而是 `Pattern.compile` 一次（或 AC 自动机）复用；如果文本和模式都由用户控制且长度可达 MB，先做长度上限，再考虑 KMP/RE2 这类有最坏保证的实现。

---

## 5. Trie：前缀树的结构、空间与变体

### 5.1 结构与基本操作

**结论**：Trie（前缀树）把字符串的公共前缀合并成一条路径，根到节点的路径拼起来就是该节点代表的前缀；插入、查询、前缀判断都是 `O(L)`，`L` 为串长，与集合大小无关。

```text
root
 ├─ a ─ p ─ p*              ("app")
 │        ├─ l ─ e*         ("apple")
 │        └─ y ─ ...        ("apply")
 └─ b ─ a ─ n ─ a ─ n ─ a*  ("banana")
```

```java
static final class Trie {
    private static final class Node {
        Node[] next = new Node[26];   // 只支持 a-z
        int count;                    // 子树中的单词数，供第 k 小使用
        boolean end;                  // 是否有单词在此结束
    }
    private final Node root = new Node();

    void insert(String w) {
        Node cur = root;
        cur.count++;
        for (int i = 0; i < w.length(); i++) {
            int c = w.charAt(i) - 'a';
            if (cur.next[c] == null) cur.next[c] = new Node();
            cur = cur.next[c];
            cur.count++;
        }
        cur.end = true;
    }

    boolean search(String w) {
        Node cur = walk(w);
        return cur != null && cur.end;    // 必须是单词结尾，不能只是前缀
    }

    boolean startsWith(String prefix) { return walk(prefix) != null; }

    private Node walk(String w) {
        Node cur = root;
        for (int i = 0; i < w.length(); i++) {
            int c = w.charAt(i) - 'a';
            if (cur.next[c] == null) return null;
            cur = cur.next[c];
        }
        return cur;
    }
}
```

**复杂度**：插入/查询/前缀 `O(L)`；空间 `O(总字符数 × σ)` 的最坏情况（每个节点都开满 `σ` 个槽），实际由公共前缀决定节点数。

**边界与代价**：`search` 与 `startsWith` 的区别就是「是否要求 `end`」；空串要单独约定；字符集超出 a-z 时数组下标越界，需要 `HashMap<Character, Node>` 或压缩映射；删除单词要清理 `end` 并自底向上回收无子节点的节点（否则内存只增不减）。

### 5.2 空间账本：每个节点到底多贵

**结论**：Trie 的时间优势是用**指针和空槽**换来的；26 叉数组在稀疏节点上浪费严重，是「Trie 内存爆炸」的根源。

以 64 位 HotSpot、压缩指针开启为例：`Node` 对象约 24 B（头 12 + `Node[]` 引用 4 + `count` 4 + `end` 1，对齐），`Node[26]` 数组约 120 B（头 16 + 26×4），合计**约 144 B/节点**。100 万节点约 144 MB；10 万英文词、平均 9 字符，即使公共前缀把节点压到 30 万，也要 40 MB 量级。同样 10 万词存 `HashSet<String>` 约 10~20 MB——**Trie 不是省内存的结构**，它买的是前缀查询和确定性 `O(L)`。

降低空间的四条路线：

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| 稀疏子节点 | `HashMap<Character, Node>` 或按字符排序的数组 + 二分 | 每节点省空槽，但查子节点 `O(log σ)` 或哈希开销 |
| 压缩 Trie / Radix Tree | 把只有一个子节点的链压成一条边，边上存子串 | 查询要比较边标签，实现复杂 |
| 双数组 Trie（Double-Array） | 两个 `int[] base/check` 编码转移，`O(1)` 定位 | 构建需要调整 base，删除/动态更新麻烦 |
| 有限状态转换器（FST/DAWG） | 合并相同后缀，最小化状态 | 构建复杂，通常只读 |

双数组 Trie 在分词词典（如 MeCab 的词典）、IP 路由表里很常见；Lucene 用的是 FST（把词项映射到倒排链，进一步合并后缀）。这些结构的共同点是**用构建期复杂度换查询期空间和速度**。

### 5.3 应用：从自动补全到 IP 路由

| 场景 | 用法 | 关键点 |
| --- | --- | --- |
| 搜索自动补全 | 走到前缀节点，DFS 收集子树单词；节点缓存 top-k | 按热度排序要在节点存堆或有序列表，否则每次 DFS 太慢 |
| 拼写检查 | Trie + 编辑距离 DP（遍历 Trie 同时算 DP 行） | 比「枚举词典算编辑距离」快一个量级；BK-tree 适合任意距离查询 |
| 敏感词过滤 | 单词量少时 Trie 逐起点匹配；多了上 AC | 见第 6 节；注意变体、分隔符、全角 |
| IP 路由最长前缀 | 把 32 位地址按 bit 建二叉 Trie，记录路径上的最后一个有效前缀 | 路由表更新频繁时用 Patricia/压缩 Trie；硬件用 TCAM |
| 字典序第 k 小 | 节点存子树单词数 `count`，按字符顺序跳过整棵子树 | `count` 必须在插入时维护 |
| 词频统计/去重 | 叶节点存计数 | 与哈希表相比，Trie 天然支持前缀聚合 |

字典序第 k 小的做法：在节点处先看「当前节点是否是一个单词」（是则 `k--`，`k == 1` 时返回当前路径），再按 a→z 遍历子节点，用子树的 `count` 判断第 k 个落在哪棵子树；`k > count` 就整棵跳过并减去 `count`，否则顺着该字符下降。对 `{"apple","app","apply","banana"}`，第 1~4 小分别是 `app`、`apple`、`apply`、`banana`（已验证）。

**边界与代价**：`count` 在删除时不维护就会错；大小写/Unicode 归一化要在插入前做；自动补全的 top-k 缓存要随插入更新，否则热度排序失效。

---

## 6. AC 自动机：多模式匹配与敏感词过滤

### 6.1 动机：多模式匹配不能靠循环 `indexOf`

**结论**：AC 自动机（Aho-Corasick）是「Trie + fail 指针」：把所有模式建成 Trie，再用 BFS 给每个节点算一个 fail 指针，指向「它的最长真后缀所对应的 Trie 节点」。匹配时文本只扫一遍，沿 fail 链输出所有命中。

如果有 `k` 个模式、文本长 `n`，循环 `indexOf` 最坏是 `O(n·Σm_i)`（每个 `indexOf` 单独看最坏 `O(n·m_i)`），短模式时可近似记为 `O(kn)`；AC 是 `O(n + z)`（`z` 为命中次数），构建 `O(总模式长度 × σ)`。敏感词、IDS 特征串、病毒签名、日志多关键字告警都是它的典型场景。

### 6.2 fail 指针：最长真后缀

**结论**：对节点 `u`（代表字符串 `s`），`fail[u]` 是 Trie 中满足「是 `s` 的真后缀」且「长度最长」的节点。根节点的 fail 指向自己（或视为空）。

以模式 `{"he","she","his","hers"}` 为例：

```mermaid
flowchart TB
    R((root)) --> S((s))
    R --> H((h))
    S --> SH((sh))
    SH --> SHE((she ✓))
    H --> HE((he ✓))
    HE --> HER((her))
    HER --> HERS((hers ✓))
    SHE -. fail .-> HE
    SH -. fail .-> H
    HE -. fail .-> R
    HERS -. fail .-> S
```

- `she` 的最长真后缀是 `he`，`he` 在 Trie 中 → `fail[she] = he`；
- `he` 的真后缀 `e` 不在 Trie 中 → `fail[he] = root`；
- `hers` 的真后缀 `s` 是 `she` 的前缀 → `fail[hers] = s`。

**BFS 构建**：按层处理，保证算 `fail[u]` 时 `fail[parent]` 已经算好。对 `u` 的每个真实子节点 `v`（字符 `c`），`fail[v] = fail[u].next[c]`；如果 `fail[u]` 没有 `c` 边，就继续沿 fail 链找，直到根。为了让匹配每字符只走一步，可以把「缺失的边」直接补成 `fail` 的对应转移，得到**完整的 goto 函数**。

### 6.3 输出链：别在 fail 链上白走

**结论**：一个节点可能既是模式结尾，其 fail 链上也挂着别的模式结尾。匹配时如果每次都沿 fail 一路走到根，最坏会退化；用 `out` 指针（dictionary suffix link）直接跳到「fail 链上下一个模式结尾节点」。

```java
static final class AhoCorasick {
    private static final class Node {
        Node[] next = new Node[26];
        Node fail;
        Node out;            // fail 链上下一个「单词结尾」节点
        boolean end;
        String word;
    }
    private final Node root = new Node();

    void add(String w) {
        Node cur = root;
        for (int i = 0; i < w.length(); i++) {
            int c = w.charAt(i) - 'a';
            if (cur.next[c] == null) cur.next[c] = new Node();
            cur = cur.next[c];
        }
        cur.end = true;
        cur.word = w;
    }

    void build() {
        Queue<Node> q = new ArrayDeque<>();
        root.fail = root;
        for (int c = 0; c < 26; c++) {
            Node v = root.next[c];
            if (v != null) {
                v.fail = root;
                q.add(v);
            } else {
                root.next[c] = root;      // 根的缺失边自环，goto 函数完整
            }
        }
        while (!q.isEmpty()) {
            Node u = q.poll();
            u.out = u.fail.end ? u.fail : u.fail.out;
            for (int c = 0; c < 26; c++) {
                Node v = u.next[c];
                if (v != null) {
                    v.fail = u.fail.next[c];
                    q.add(v);
                } else {
                    u.next[c] = u.fail.next[c];   // 补全转移，匹配时不用回退
                }
            }
        }
    }

    List<String> match(String text) {
        List<String> hits = new ArrayList<>();
        Node cur = root;
        for (int i = 0; i < text.length(); i++) {
            cur = cur.next[text.charAt(i) - 'a'];   // goto 已完整，不会 null
            for (Node t = cur; t != null; t = t.out) {
                if (t.end) {
                    hits.add(t.word + "@" + (i - t.word.length() + 1));
                }
            }
        }
        return hits;
    }
}
```

对 `text = "ushers"`，输出 `she@1, he@2, hers@2`；对 `"hishers"` 输出 `his@0, she@2, he@3, hers@3`（均已在本机验证）。注意 `out` 链从 `cur` 自身开始：`she` 结束时先输出 `she`，再沿 `out` 到 `he`。

**复杂度**：构建 `O(总模式长度 × σ)`（数组转移）；匹配 `O(n + z)`，因为每个文本字符只做一次数组跳转，`out` 链每跳一次对应一个命中。空间 `O(总长度 × σ)`，这是 AC 最贵的部分。

**边界与代价**：根的自环是「goto 完整」的关键，漏掉它匹配会 `NullPointerException`；`out` 必须在 BFS 中、子节点入队前算好；空模式串要拒绝；字符集超过 26 时把数组换成 `HashMap`，匹配最坏会多一个 `log σ`，但构建更省内存。

### 6.4 敏感词过滤的工程实现

**结论**：AC 只解决「字符串匹配」，线上敏感词系统真正的复杂度在**归一化、变体、策略与性能预算**。

一条可落地的流水线：

1. **归一化**：NFKC 折叠全角/半角、`toLowerCase(Locale.ROOT)`、去掉零宽字符（U+200B/U+FEFF）与常见分隔符（`*`、`.`、空格）；记录「归一化后下标 → 原文下标」的映射，替换时才能保留原文长度。
2. **变体展开**：拼音、繁体、火星文、leetspeak（`a`→`@`/`4`）通常在建库时展开成多个模式，或匹配前做字符映射；不要试图用一条正则覆盖所有变体。
3. **匹配策略**：全部命中 vs 最长命中 vs 首次命中；重叠命中（`she`/`he`）按业务决定是否都替换；替换时保持长度（用 `*` 等长填充）避免破坏排版。
4. **构建更新与性能**：词典变更时整棵 AC 重建（秒级）、双缓冲切换，不要在原树上并发修改；匹配是 `O(n+z)`（`z` 为命中次数；替换场景常在首次命中提前终止），真正的瓶颈常在归一化（多次 `replace`、正则）和结果处理，把归一化也做成单遍扫描。

**AC vs 完全 DFA（物化转移表）**：

| 维度 | AC（fail 指针 + 稀疏边） | 完全 DFA（状态 × 字符转移表） |
| --- | --- | --- |
| 构建 | `O(总长度 × σ)`，可增量 | 子集构造，状态可能指数膨胀 |
| 匹配 | 每字符一次 goto，`O(n+z)` | 每字符一次查表，`O(n+z)` |
| 内存 | 稀疏边 + fail/out 指针 | `状态数 × σ`，大词典容易爆 |
| 适用 | 模式多、内存敏感、需要动态加词 | 模式固定、追求极限吞吐、状态可接受 |

严格说，AC 在补全 goto 之后**本身就是 DFA**；工程语境里的「DFA 方案」通常指把转移表完全物化、不再保留 fail 链。两者没有算法优劣，只有「构建时间/内存」与「匹配常数」的取舍。

**与正则对比**：`Pattern.compile("he|she|his|hers")` 在 Java 里是回溯引擎，模式一多、文本一长就会退化；上千个敏感词用正则 alternation 是典型的性能事故。AC 的构建成本一次性，匹配稳定线性，是更合适的默认选择。

---

## 7. 回文：从中心扩展到 Manacher

### 7.1 中心扩展：`O(n²)` 但常常够用

**结论**：回文有 `2n-1` 个中心（`n` 个字符中心 + `n-1` 个间隙中心）。枚举这些中心，奇数中心从 `(c, c)` 出发、偶数中心从 `(c, c+1)` 出发，向两边扩展到失配，记录最长区间即可。最坏 `O(n²)`，但代码十行、常数小；`n ≤ 5000` 时完全可接受（约 2500 万次比较），面试里先写它、再被追问「能不能线性」时上 Manacher，是稳妥策略。空串要单独返回 `""`，否则中心数为 `-1`、`substring` 越界。

### 7.2 Manacher：把偶回文变成奇回文

**结论**：在字符间插入分隔符（如 `#`），并在首尾加不同哨兵（`^`、`$`），所有回文都变成**奇数长度**；此时每个中心只有一个半径 `p[i]`，且 `p[i]` 恰好等于原串中该中心对应回文的长度。

```text
s = "abacaba"
t = "^#a#b#a#c#a#b#a#$"    // 原串每个字符两侧各有一个 #
```

以 `t[8] = 'c'` 为中心，半径 `p[8] = 7`，对应原串 `abacaba` 长度 7；以 `t[2] = 'a'` 为中心，`p[2] = 1`，对应原串的 `a`。

**维护最右盒**：记录当前回文覆盖最右的中心 `c` 和右边界 `r = c + p[c]`。对每个 `i`：

- 若 `i < r`，令镜像 `j = 2c - i`，先取 `p[i] = min(r - i, p[j])`；
- 然后从 `p[i]` 继续向两边扩展；
- 若 `i + p[i] > r`，更新 `c = i, r = i + p[i]`。

**为什么是 `min(r-i, p[j])`**：盒内 `[c-p[c], c+p[c]]` 关于 `c` 对称，`i` 与 `j` 的回文在盒内完全一致；但 `j` 的回文可能超出盒的左边界，超出部分在 `i` 处没有对称保证，所以最多只能信到 `r-i`。

**为什么线性**：`r` 单调不减、上界为变换后串长 `2n+3`，每次成功的 `while` 扩展都会让 `r` 至少加 1；每个 `i` 失败一次就停。总扩展次数 `O(n)`，总比较次数 `O(n)`。

### 7.3 可运行实现

```java
static int[] radii(String s) {
    StringBuilder sb = new StringBuilder(2 * s.length() + 3);
    sb.append('^');
    for (int i = 0; i < s.length(); i++) {
        sb.append('#').append(s.charAt(i));
    }
    sb.append("#$");
    String t = sb.toString();

    int n = t.length();
    int[] p = new int[n];
    int c = 0, r = 0;
    for (int i = 1; i < n - 1; i++) {
        if (i < r) {
            p[i] = Math.min(r - i, p[2 * c - i]);   // 镜像复用
        }
        while (t.charAt(i + 1 + p[i]) == t.charAt(i - 1 - p[i])) {
            p[i]++;                                  // 盒外扩展
        }
        if (i + p[i] > r) {
            c = i;
            r = i + p[i];
        }
    }
    return p;
}
```

哨兵 `^`、`$` 保证扩展时不会越界：`t[0]` 与任何字符都不同，`t[n-1]` 同理。

**三个高频变体**（公式都已验证）：

| 问题 | 公式 | 说明 |
| --- | --- | --- |
| 最长回文子串 | `max p[i]`，起点 `(i - p[i]) / 2` | 半径就是原串回文长度 |
| 回文子串个数 | `Σ (p[i] + 1) / 2`（`1 ≤ i ≤ n-2`） | 每个中心贡献 `(p+1)/2` 个回文 |
| 最长回文前缀 | 找 `i - p[i] == 1` 的最大 `p[i]` | 左端正好落在原串开头 |
| 最长回文后缀 | 找 `i + p[i] == t.length()-2` 的最大 `p[i]` | 右端正好落在原串末尾 |

```java
static String longestPalindrome(String s) {
    int[] p = radii(s);
    int best = 0, center = 0;
    for (int i = 1; i < p.length - 1; i++) {
        if (p[i] > best) { best = p[i]; center = i; }
    }
    int start = (center - best) / 2;
    return s.substring(start, start + best);
}
```

回文子串计数就是 `Σ(p[i]+1)/2`；最长回文前缀就是找第一个满足 `i - p[i] == 1` 的中心并取 `s.substring(0, p[i])`。用例（已验证）：`longestPalindrome("forgeeksskeegfor") = "geeksskeeg"`；`countPalindromic("aaa") = 6`（`a`×3 + `aa`×2 + `aaa`×1）；`longestPalindromePrefix("aacecaaa") = "aacecaa"`。

**边界与代价**：空串返回空；单字符返回自身；`radii` 的 `t` 长度是 `2n+3`，`p` 数组同步；按 `char` 处理，emoji 的代理对会被拆成两个「字符」，回文判断结果可能不符合直觉——要按码点处理就先转 `int[]` 再改编排。

### 7.4 回文相关问题的选型

最长回文子串/计数/最长回文前缀都用 Manacher（`O(n)`）；回文分割最少段数是 DP + Manacher 预处理（`O(n²)`）；最长回文**子序列**是区间 DP（`O(n²)`），和子串只差两个字但解法完全不同；判断单串是否回文用双指针即可。DP 套路见 [动态规划](dynamic-programming.md)。

---

## 8. 字符串哈希与进阶结构

### 8.1 多项式哈希 + 二分求 LCP

**结论**：预处理前缀哈希后，任意子串哈希 `O(1)` 取得；比较两个后缀的 LCP 时，二分长度 + 哈希判断，单次 `O(log n)`。这是「用概率换时间」的典型手段。

预处理 `h[i] = h[i-1]·B + s[i-1]`、`pow[i] = B^i`，子串 `s[l..r)` 的哈希就是 `h[r] - h[l]·pow[r-l]`（对模数取正）。求两个后缀的 LCP 时二分长度：

```java
static int lcp(long[] h, long[] pow, long mod, int i, int j, int n) {
    int lo = 0, hi = Math.min(n - i, n - j);
    while (lo < hi) {
        int mid = (lo + hi + 1) >>> 1;
        long a = (h[i + mid] - h[i] * pow[mid] % mod + mod) % mod;
        long b = (h[j + mid] - h[j] * pow[mid] % mod + mod) % mod;
        if (a == b) lo = mid;
        else hi = mid - 1;
    }
    return lo;
}
```

**边界与代价**：哈希相等只说明「大概率相等」，关键位置（如最终答案）要么双哈希、要么逐字符验真；`BASE` 要大于字符集且与模数互质；`long` 乘法在模数接近 `2^63` 时会溢出，需 `Math.multiplyHigh` 或改用 `2^61-1`；单哈希被对手构造碰撞的风险与 Rabin-Karp 相同。

**用途**：后缀数组的 doubling 构建（把「比较两个后缀」降为 `O(1)`）、最长公共前缀批量查询、判断两个子串是否相等、抄袭检测的 k-gram 指纹。

### 8.2 后缀数组与后缀自动机：一句话版

| 结构 | 一句话 | 构建 | 典型用途 |
| --- | --- | --- | --- |
| 后缀数组（SA） | 把所有后缀排序后的下标数组，配 LCP 数组 | `O(n log n)` doubling / `O(n)` SA-IS | 全文索引、最长重复子串、不同子串计数 |
| 后缀自动机（SAM） | 接受所有子串的最小 DFA，状态数 `≤ 2n-1` | `O(n)` | 子串出现次数、两串最长公共子串、不同子串数 |
| 后缀树 | 压缩后的后缀 Trie | `O(n)`，常数大 | 理论上优雅，工程少用（SA/SAM 更省内存） |

面试里很少要求手写 SA/SAM，但要知道「子串问题有线性结构」这一层：例如「求两个串的最长公共子串」，SAM 是标准答案；「求本质不同子串数」用 SAM 的 `Σ(len[v] - len[link[v]])`。真到工程里，全文检索通常直接用 Lucene/Elasticsearch，而不是自己写 SA。

### 8.3 编辑距离与 LCS

编辑距离（Levenshtein）、最长公共子序列（LCS）、正则匹配的 DP 解法都属于「二维区间 DP」，状态定义与滚动数组优化见 [动态规划](dynamic-programming.md)。这里只提醒两个边界：编辑距离的 `O(nm)` 空间可以用两行滚动到 `O(min(n,m))`；带权编辑距离（替换代价不同）不能简单套模板。

---

## 9. 工程视角：正则、解析与 Unicode

### 9.1 正则回溯灾难（ReDoS）与防御

**结论**：Java 的 `java.util.regex` 是**回溯**引擎，嵌套量词在失配时会指数级尝试；`(a+)+$` 对 `"aaaa...a!"` 就是经典的 ReDoS 触发器。

```java
// 危险：嵌套量词 + 失败尾锚点
Pattern bad = Pattern.compile("^(a+)+$");
bad.matcher("aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!").matches();  // 指数级回溯
```

防御清单：

| 手段 | 做法 | 边界 |
| --- | --- | --- |
| 改写正则 | 用占有量词 `a++`、原子组 `(?>...)`、去掉嵌套量词 | 改变匹配语义，要回归测试 |
| 限制输入 | 匹配前限制长度（如 1 KB） | 治标，但能挡住大多数攻击 |
| 换引擎 | RE2/J、Hyperscan 等线性时间引擎 | 不支持反向引用/环视等特性 |
| 隔离执行 | 独立线程 + 超时 + 可终止 | `Matcher` 不响应中断，线程可能泄漏；更稳的是独立进程 |
| 不信任模式 | 不把用户输入当正则；只允许白名单语法 | 产品形态可能不允许 |

**实践与追问**：`String#matches` / `split` / `replaceAll` 每次都会编译正则（`split` 对单字符有 fast path），热路径要先 `Pattern.compile` 缓存；`Pattern` 不可变、线程安全，`Matcher` 不是。JDK 21 的 regex 仍是回溯实现，不要假设「Java 已经修好了 ReDoS」。

### 9.2 日志解析与模板渲染

- **日志解析**：固定格式优先用 `indexOf` + `substring` 手工切，或按分隔符 `split` 一次；每行 `Pattern.compile` 是常见性能杀手；`Scanner` 的正则开销更大，不适合高吞吐。
- **模板渲染**：简单拼接用 `StringBuilder`；`String.format` 走 `Formatter`，解析格式串 + 装箱，比 `+` 慢；`MessageFormat` 适合 i18n 但同样有解析成本；JDK 21 的 String Templates 仍是 preview（JEP 430），生产慎用。
- **CSV/TSV**：不要用 `split(",")` 处理带引号、转义、换行的 CSV，用成熟库（如 Apache Commons CSV）；`split` 还会丢掉尾部空字段（`"a,b,,".split(",")` 长度为 2，`split(",", -1)` 才保留）。

### 9.3 URL 与参数解析

四个坑：查询串里 `+` 表示空格而路径里不是，查询参数用 `URLDecoder.decode(s, UTF_8)`，路径段不要整体 decode；只在一层解码，避免网关+业务双重解码（`%2520` 变空格）；`?id=1&id=2` 参数污染要明确取第一个并拒绝重复；全链路显式 UTF-8，解码后再做路径规范化与白名单校验（防 `%2e%2e%2f` 穿越）。单参 `URLDecoder.decode(String)` 用平台默认字符集，必须传 `UTF_8`。

### 9.4 大小写与 Locale

**结论**：大小写转换是** locale 相关**的；协议标识、配置 key、HTTP header 这类「机器字符串」必须用 `Locale.ROOT`，用户可见文本才用用户 locale。

| 表达式 | 结果 | 原因 |
| --- | --- | --- |
| `"I".toLowerCase()`（默认 locale 为土耳其） | `"ı"`（无点 i） | 土耳其语规则 |
| `"I".toLowerCase(Locale.ROOT)` | `"i"` | 根 locale |
| `"I".equalsIgnoreCase("i")` | `true` | 逐 char 的 Unicode 简单大小写，不依赖 locale |
| `"ß".equalsIgnoreCase("SS")` | `false` | `equalsIgnoreCase` 不做全长折叠 |
| `"ß".toUpperCase(Locale.ROOT)` | `"SS"`，长度从 1 变 2 | 大写可能改变长度 |

（以上结果均在本机 JDK 21.0.6 验证。）所以：`equalsIgnoreCase` 适合 ASCII 协议关键字，但不适合「用户输入的大小写不敏感比较」；后者要 `toLowerCase(Locale.ROOT)` 后比较，或直接用 `Collator` 做语言相关比较。数据库的 `lower()`/collation 规则又和 Java 不同，跨系统比较要在同一层归一化。

### 9.5 Unicode 规范化

**结论**：`"é"` 可能是单码点 U+00E9（NFC），也可能是 `e` + U+0301（NFD）；不归一化就 `equals` 不相等、长度不同、正则匹配不到。比较/索引前统一到 NFC（或 NFKC）。

```java
String a = "é";                 // U+00E9
String b = "e\u0301";           // e + 组合重音
System.out.println(a.equals(b));                                  // false
System.out.println(Normalizer.normalize(a, Normalizer.Form.NFC)
        .equals(Normalizer.normalize(b, Normalizer.Form.NFC)));    // true
```

| 形式 | 用途 | 注意 |
| --- | --- | --- |
| NFC | 通用文本、存储、比较 | 大多数场景的默认选择 |
| NFD | 需要拆出基字符+重音（搜索、排序） | macOS 文件名常见 NFD |
| NFKC | 兼容字符折叠（`ﬁ`→`fi`、全角→半角） | 会改变语义，不适合密码/标识符 |
| NFKD | 兼容分解 | 同上 |

**边界**：规范化会改变字符串长度，密码哈希、签名、ID 生成不要静默规范化；先明确协议要求（如 PRECIS、SASLprep）再动手。规范化后的字符串再 `intern` 或做 key，才能保证「看起来一样」的输入命中同一个条目。

---

## 10. 边界与翻车清单

| 场景 | 症状 | 根因 | 处理 |
| --- | --- | --- | --- |
| 空串 / 单字符 | `substring` 越界、`charAt(0)` 异常 | 没判 `m == 0`、`n == 0` | 每个算法入口先处理退化输入 |
| emoji / 代理对 | 截断出 `?`、反转乱码、长度对不上 | `length()` 是 char 数 | 用 `codePointCount`/`offsetByCodePoints`，或先转 `int[]` |
| KMP 下标越界 | `p.charAt(k)` 在 `k == m` 时炸 | 匹配成功后没重置 `k` | 立即 `k = π[m-1]`；失配 `while` 用 `k > 0` |
| KMP 死循环 | `"aaaa"` 上卡住 | 回退用了 `π[j]` 而非 `π[j-1]` | 记住 `j` 是长度，回退查 `j-1` |
| next 表混用 | 结果整体偏移一位 / 越界 | π、fail、-1 哨兵三套定义混写 | 只选一套，写清 `fail[j] = π[j-1]` |
| 哈希碰撞 | 匹配到不该匹配的位置 | 只比哈希不验真 | 命中后逐字符比较；关键场景双哈希 |
| Rabin-Karp 溢出/碰撞 | 哈希值错乱、误判 | 模数与乘法范围不匹配，或只比哈希不验真 | `1e9+7` 下 `long` 足够；`2^61-1` 需 `multiplyHigh`；命中后验真 |
| Trie 内存爆炸 | OOM / GC 飙升 | 26 叉数组 × 百万节点 | 稀疏 Map、压缩 Trie、双数组，或换哈希表 |
| AC 空指针 | 匹配时 NPE | 根缺失边没补自环 / `out` 没算 | 根自环 + BFS 中维护 `out` |
| 正则回溯 | CPU 100%、请求超时 | 嵌套量词 + 长输入 | 改写、限长、RE2/J、隔离 |
| Locale 大小写 | 土耳其环境登录失败 | 默认 locale 的 `I`→`ı` | `Locale.ROOT` |
| 规范化缺失 | 同名用户重复注册 | NFC/NFD 不一致 | 入库前统一 NFC，唯一索引建在规范化列 |

---

## 11. 高频追问集

**Q1：KMP 为什么能做到 `O(n+m)`？**
预处理 `O(m)`；匹配时文本指针只前进，`k` 每次最多加 1，回退总次数不超过增加次数，所以匹配 `O(n)`。关键是「失配时复用 border，而不是回退文本」。

**Q2：π 和 next 到底怎么对应？**
`π[i]` 是 `p[0..i]` 的最长真 border 长度；右移失配表 `fail[j] = π[j-1]`（`j ≥ 1`），`fail[0] = 0` 或 `-1`，`fail[m] = π[m-1]` 专供匹配成功后的回退。记不住就现场用 `"ababaca"` 推一遍。

**Q3：匹配成功后为什么回退到 `π[m-1]`？**
因为 `p` 的最长 border 同时是前缀和后缀，下一次重叠匹配可以从它接上；不回退就会漏掉 `"aaaa"` 在 `"aaaaa"` 中第 2 个起点。

**Q4：JDK 的 `String#indexOf` 用什么算法？**
`String#indexOf(String)` 按 coder 分派到 `StringLatin1#indexOf` / `StringUTF16#indexOf`（或 `indexOfLatin1`），本质是「首字符扫描 + 局部比较」的朴素算法，最坏 `O(nm)`；标了 `@IntrinsicCandidate`，HotSpot 可内建优化。没有 KMP。

**Q5：为什么 JDK 不用 KMP？**
短模式占绝对多数、每次调用没有预处理复用、`int[]` 分配与随机访存不划算、API 不承诺最坏情况；需要最坏保证的场景应由业务层选专用算法/库。

**Q6：Z 算法和 KMP 什么关系？**
都是「复用已匹配信息」：KMP 复用模式串的 border，Z 复用文本与模式拼接后最右盒的镜像。单模式匹配复杂度相同，Z 代码更短但要多一份拼接串。

**Q7：Rabin-Karp 冲突了怎么办？**
哈希相等后逐字符验真；对对抗性输入用双哈希/随机 base/大模数，仍不能保证零冲突；需要严格保证就换 KMP/BM。

**Q8：BM 的好后缀规则解决什么问题？**
坏字符规则只看一个字符，遇到「已匹配一长段但该字符在模式中靠右」时跳不动；好后缀利用「已匹配后缀在模式中还有没有别的出现」提供更大的安全位移，两者取 max。

**Q9：Trie 的内存怎么估？**
26 叉数组节点约 144 B（压缩指针、含数组），节点数 ≈ 总字符数 − 公共前缀节省量；百万节点约 150 MB。要省内存就换稀疏子节点、压缩 Trie 或双数组。

**Q10：AC 的 fail 指针是什么？为什么用 BFS？**
fail 指向「当前串的最长真后缀」对应的 Trie 节点；BFS 保证算子节点时父节点的 fail 已算好，且 fail 指向的节点深度更小、转移已补全。

**Q11：AC 和 DFA 敏感词方案怎么选？**
AC 稀疏、构建省内存、可动态加词；完全 DFA 把转移表物化，匹配常数更小但内存 `状态×σ`。模式多、内存敏感选 AC；模式固定、追求极限吞吐选物化 DFA。AC 补全 goto 后本身就是 DFA。

**Q12：Manacher 为什么线性？**
`r` 单调右移，成功扩展总次数 `O(n)`；每个中心失败一次即停，镜像复用让盒内比较为 `O(1)`。

**Q13：回文子串个数怎么算？**
Manacher 半径 `p[i]`，每个中心贡献 `(p[i]+1)/2` 个回文，求和即可；`"aaa"` 得 6。

**Q14：字符串哈希怎么求两个后缀的 LCP？**
预处理前缀哈希与幂，二分长度 `mid`，`O(1)` 比较两段子串哈希，`O(log n)` 得到 LCP；哈希冲突用双哈希或末位验真兜底。

**Q15：ReDoS 怎么防？**
不信任用户正则；改写掉嵌套量词、用占有量词/原子组；限制输入长度；换 RE2/J 等线性引擎；必要时隔离进程 + 超时。`Matcher` 不响应中断，线程方案要谨慎。

**Q16：`equalsIgnoreCase` 有什么坑？**
它按 char 做 Unicode 简单大小写，不依赖 locale，但不做全长折叠：`"ß".equalsIgnoreCase("SS")` 为 `false`，而 `toUpperCase` 后相等。协议关键字可以用，用户文本比较要 `Locale.ROOT` + 规范化或用 `Collator`。

---

## 12. 参考资料

- OpenJDK 21.0.6 源码：`java.base/java/lang/String.java`（`indexOf`、`equals`、`hashCode`、`coder`）、`StringLatin1.java`（`indexOf`、`equals`、`hashCode`）、`StringUTF16.java`（`indexOfUnsafe`、`indexOfLatin1`）、`AbstractStringBuilder.java`（`ensureCapacityInternal`、`newCapacity`）、`StringBuilder.java`（默认容量 16）、`jdk/internal/util/ArraysSupport.java`（`newLength`、`vectorizedHashCode`）。
- Knuth, Morris, Pratt, *Fast Pattern Matching in Strings*, SIAM Journal on Computing, 1977.
- Boyer, Moore, *A Fast String Searching Algorithm*, Communications of the ACM, 1977.
- Rabin, Karp, *Efficient Randomized Pattern-Matching Algorithms*, IBM Journal of Research and Development, 1987.
- Aho, Corasick, *Efficient String Matching: An Aid to Bibliographic Search*, Communications of the ACM, 1975.
- Manacher, *A New Linear-Time "On-Line" Algorithm for Finding the Smallest Initial Palindrome of a String*, Journal of the ACM, 1975.
- cp-algorithms：Prefix function / Z-function / Rabin-Karp / Aho-Corasick / Manacher 专题页。
- Java SE 21 API 文档：`java.lang.String`、`java.util.regex.Pattern`、`java.text.Normalizer`、`java.util.Locale`。
- Unicode Standard Annex #15, *Unicode Normalization Forms*；OWASP, *Regular Expression Denial of Service (ReDoS)*。

---

## 附：一页速记

- **长度三件套**：`length()` 是 UTF-16 char 数，`codePointCount` 是码点数，`getBytes(UTF_8).length` 是字节数；emoji 三者分别是 2 / 1 / 4。
- **KMP 一句话**：`π[i]` 是 `p[0..i]` 的最长真 border；失配 `j = π[j-1]`，成功 `j = π[m-1]`；时间 `O(n+m)`，空间 `O(m)`。
- **next 两写法**：`fail[j] = π[j-1]` 是右移版；`π[i] = fail[i+1]`；`fail[m]` 专供成功后回退，别漏。
- **JDK 真相**：`String#indexOf` 是 coder 分派 + 朴素首字符扫描，最坏 `O(nm)`，不是 KMP；`hashCode` 缓存在 `hash`，0 值用 `hashIsZero` 标记。
- **Trie**：`O(L)` 换空间，26 叉节点约 144 B；自动补全、前缀判断、第 k 小、IP 最长前缀。
- **AC**：Trie + fail（最长真后缀）+ out（下一个终结点）；BFS 构建，匹配 `O(n+z)`；敏感词首选。
- **Manacher**：插 `#` 化偶为奇，`p[i] = min(r-i, p[2c-i])` 后扩展；最长回文 `max p`，子串计数 `Σ(p+1)/2`，线性时间。
- **工程三条线**：正则防 ReDoS、机器字符串用 `Locale.ROOT`、比较前做 NFC 规范化。
- **选型口诀**：单模式要最坏保证选 KMP，长文本平均快选 BM/Sunday，多模式选 AC，前缀查询选 Trie，回文选 Manacher，子串相等/LCP 用哈希 + 二分。
