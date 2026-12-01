# 位运算与数学技巧：从 lowbit 到快速幂与随机化

> 一句话概括：位运算不是「奇技淫巧」，而是补码、掩码和二进制表示的直接推论；数学技巧也不是背公式，而是把「枚举、取模、随机、浮点」四类问题的边界提前算清楚——这篇文档把面试常考的表达式、JDK 内建实现、复杂度与翻车点串成一条线。

预计阅读时间：大约 75 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

版本基线：以 JDK 21 为基线（JDK 25 为当前最新 LTS），示例统一用 Java 21；源码锚点对照 OpenJDK 21 的 `java.base` 与 HotSpot，实测环境为 Corretto 21.0.6（macOS arm64）。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚开始刷题 | 第 1、2 章、3.1、7.2、8.1 | 会写 lowbit、判断 2 的幂、异或找唯一数、快速幂 |
| 中级 / 日常开发 | 第 2、3、6、7、9 章 | HashMap 容量、权限位、筛法、金额与浮点比较 |
| 高级 / 准备面试 | 第 4、5 章、3.2~3.4、8.3~8.5 | 子集枚举复杂度、位运算四则、intrinsic 与随机化 |
| 资深 / 做工程判断 | 5.5、6.1、8.2、9.3~9.4、第 10 章 | 什么时候不该用位技巧、溢出与安全边界 |

目录：

1. 表示基础：补码、位宽与移位
2. 常用位技巧：十二条表达式
3. 位计数与 JDK 内建
4. 子集枚举、状压 DP 与 bitboard
5. 用位运算实现加减乘除
6. 位图、权限位与状态压缩
7. 数学基础：GCD、快速幂、筛法与组合数
8. 随机化：洗牌、种子与拒绝采样
9. 浮点与精度
10. 边界与翻车清单
11. 面试口述模板
12. 高频追问集
13. 参考资料
附：一页速记

---

## 1. 表示基础：补码、位宽与移位

### 1.1 结论：先确定「几位、有没有符号、移位怎么补」

**结论**：Java 的 `int` 是 32 位补码，`long` 是 64 位补码；所有位运算都是**定长模 2^N** 的逐位运算。面试里凡是位运算题，先问三件事：取值范围、是否允许负数、是否可能溢出。这三件事决定表达式能不能直接用。

**机制**：补码把负数定义为「模 2^N 的补数」，所以 `-x == ~x + 1`，减法可以交给加法器；最高位是符号位，权重为 `-2^(N-1)`，因此 `int` 范围是 `[-2^31, 2^31-1]`，`long` 是 `[-2^63, 2^63-1]`。补码的推导与 IEEE 754 的位布局详见 [数据表示与编码](../computer-fundamentals/data-representation-and-encoding.md) 第 2、3 章。

几个必须记住的位模式：

| 值 | 32 位模式 | 说明 |
| --- | --- | --- |
| `-1` | `1111...1111`（32 个 1） | `~0 == -1`，全 1 就是 -1 |
| `0` | `0000...0000` | `x ^ x == 0` |
| `Integer.MIN_VALUE` | `1000...0000` | 只有符号位为 1，值 `-2^31` |
| `Integer.MAX_VALUE` | `0111...1111` | 31 个 1，值 `2^31-1` |

**边界**：补码范围不对称，`-Integer.MIN_VALUE` 仍然是 `Integer.MIN_VALUE`（结果溢出回绕），`Math.abs(Integer.MIN_VALUE)` 也返回负数。这不是 JDK 的 bug，而是补码没有 `+2^31` 可表示。实测：

```java
System.out.println(-Integer.MIN_VALUE);              // -2147483648
System.out.println(Math.abs(Integer.MIN_VALUE));     // -2147483648
System.out.println(Integer.MIN_VALUE / -1);          // -2147483648（JLS 15.17.2 规定溢出回绕）
```

### 1.2 机制：算术右移与逻辑右移

**结论**：`>>` 是算术右移，高位补符号位；`>>>` 是逻辑右移，高位补 0；`<<` 低位补 0。负数用 `>>` 保持符号，用 `>>>` 会变成很大的正数。

```java
int a = -8;
System.out.println(a >> 1);    // -4
System.out.println(a >>> 1);   // 2147483644
System.out.println(-1 >>> 1);  // 2147483647
```

`>>>` 常用来做无符号比较、取高位、计算 `mid = (low + high) >>> 1`；`>>` 常用来取符号（`x >> 31` 得到 0 或 -1）。

### 1.3 边界：移位量会被掩码

**结论**：Java 的移位距离只取低 5 位（`int`）或低 6 位（`long`），等价于 `distance & 0x1f` / `distance & 0x3f`（JLS 15.19）。所以 `1 << 32 == 1`、`1L << 64 == 1L`、`1 << -1 == 1 << 31 == Integer.MIN_VALUE`。

```java
System.out.println(1 << 32);                    // 1
System.out.println(1L << 64);                   // 1
System.out.println(1 << -1);                    // -2147483648
System.out.println(Integer.rotateLeft(1, 32));  // 1（旋转 32 位等于原值）
```

**代价**：这与其他语言不同。C 里移位量 ≥ 位宽是未定义行为；JavaScript 的位运算先做 `ToInt32`；Python 是任意精度、不掩码。跨语言移植时，手写循环移位 `(x << k) | (x >>> (32-k))` 容易在 C 的移位越界或误用 `>>`（符号扩展）时出错；Java 里虽然移位量被掩码，直接用 `Integer.rotateLeft/rotateRight` 仍更清晰。

**实践**：写位运算前先写下「值域」：`0 <= x < 2^31` 可以用 `int`；要表示 `2^31..2^32-1` 用 `long` 或 `Integer.divideUnsigned` 系列；涉及 `n!`、乘积、前缀和一律先想 `long`。

---

## 2. 常用位技巧：十二条表达式

### 2.1 结论：一张表覆盖 80% 的面试位运算题

| # | 表达式 | 语义 | 典型用途 | 边界 |
| --- | --- | --- | --- | --- |
| 1 | `x & -x` | 取最低位的 1（lowbit） | 树状数组跳父子、分组 | `x == 0` 得 0；`MIN` 得 `MIN` |
| 2 | `x & (x - 1)` | 清掉最低位的 1 | 数 1 的个数、判 2 的幂 | `x == 0` 得 0 |
| 3 | `x > 0 && (x & (x - 1)) == 0` | 是否 2 的幂 | 容量、掩码、哈希桶 | 必须 `x > 0`；负数不算 |
| 4 | `x ^ x == 0`，`x ^ 0 == x` | 异或自消、零元 | 找唯一数、校验和 | 只对成对出现成立 |
| 5 | `x ^= v` 全部异或 | 出现奇数次的元素 | 只出现一次的数 | 有两个唯一数时要分组 |
| 6 | `(x ^ (x >> 31)) - (x >> 31)` | 取绝对值 | 无分支 abs | `MIN` 仍是 `MIN` |
| 7 | `x >> 31` / `x >>> 31` | 符号掩码 / 符号位 | 分支消除、符号判断 | `>>` 得 0/-1，`>>>` 得 0/1 |
| 8 | `x \| (1 << k)` | 置位 | 权限、状态位 | `k` 取 0..31 |
| 9 | `x & ~(1 << k)` | 清位 | 取消权限 | `~` 不要写成 `!` |
| 10 | `x ^ (1 << k)` | 翻转位 | 开关、校验 | 同上 |
| 11 | `(x >>> k) & 1` | 取第 k 位 | 状态查询 | `x` 为负数也正确 |
| 12 | `x & ((1 << k) - 1)` | 取低 k 位（模 2^k） | 哈希、分桶 | 仅非负时等价于 `% 2^k`；`k` 取 0..31 |

**机制**：第 1、2 条都来自补码。`-x = ~x + 1`，把 `x` 的最低位的 1 保留、低位清零，正好是 `x & -x`；`x - 1` 会把最低位的 1 变成 0、低位全变 1，所以 `x & (x-1)` 恰好清掉它。第 3 条是第 2 条的特例：2 的幂只有一位 1，清掉后为 0。

**边界**：`x & -x` 在 `x = 0` 时是 0，不能拿来当「有最低位」的判据；`Integer.MIN_VALUE` 取负仍是自身，lowbit 也是自身。`x & ((1 << k) - 1)` 对负数是「取补码低 k 位」，和 `x % (1 << k)` 的符号不同：`(-1 & 3) == 3`，而 `-1 % 4 == -1`。

### 2.2 找唯一出现的数：异或的两层用法

**结论**：其他数都出现两次、只有一个数出现一次，全部异或即可，时间 `O(n)`、空间 `O(1)`；如果有**两个**数各出现一次，先异或得到 `a ^ b`，再用其中任意一个为 1 的位把数组分成两组，分别异或。

```java
// 一个唯一数
static int singleNumber(int[] a) {
    int x = 0;
    for (int v : a) x ^= v;
    return x;
}

// 两个唯一数：xor = a ^ b != 0
static int[] twoSingles(int[] a) {
    int xor = 0;
    for (int v : a) xor ^= v;
    int low = xor & -xor;          // a、b 在这一位上不同
    int x = 0, y = 0;
    for (int v : a) {
        if ((v & low) == 0) x ^= v;
        else y ^= v;
    }
    return new int[]{x, y};
}
```

**机制**：异或满足交换律、结合律，`x ^ x = 0`、`x ^ 0 = x`，所以成对的数全部抵消，剩下的就是唯一数。两个唯一数时，`xor` 中为 1 的位说明 `a`、`b` 在该位不同；按该位分组后，每组各含一个唯一数，组内其他数仍成对。

**边界**：这个方法要求「其他数出现偶数次」；如果其他数出现三次，需要按位统计模 3（`int[32]` 计数），或使用更复杂的自动机。面试追问「如果数组里有两个唯一数，但要求不能改变数组」——上面的写法只读，满足。

### 2.3 交换、绝对值与符号

**结论**：不借助临时变量交换有三种写法，但生产代码应优先用临时变量；XOR 交换在「同一个位置」时会把自己清零，这是最容易被追问的坑。

```java
// 错误示范：i == j 时三步都作用在同一个元素上，结果变 0
static void swapWrong(int[] a, int i, int j) {
    a[i] ^= a[j];
    a[j] ^= a[i];
    a[i] ^= a[j];
}

// 正确写法：先判同一下标
static void swap(int[] a, int i, int j) {
    if (i == j) return;
    a[i] ^= a[j];
    a[j] ^= a[i];
    a[i] ^= a[j];
}
```

| 写法 | 优点 | 坑 |
| --- | --- | --- |
| 临时变量 | 最清晰，JIT 常优化掉 | 无 |
| 加减交换 `a=a+b; b=a-b; a=a-b` | 不需要位运算 | C 中有符号溢出是 UB；同一变量归零；Java 因补码回绕可工作但不应依赖 |
| XOR 交换 | 无溢出、无临时变量 | 同一位置归零；可读性差；对浮点不适用 |

绝对值与符号：

```java
static int abs(int x) {
    int mask = x >> 31;          // 非负 0，负数 -1
    return (x ^ mask) - mask;    // 负数取反加一
}

static int sign(int x) {
    return (x >> 31) | (-x >>> 31); // 负 -1、零 0、正 1
}
```

`x >> 31` 对非负得 0、对负得 -1；`(x ^ -1) - (-1) = ~x + 1 = -x`。`Integer.MIN_VALUE` 取负仍溢出为自身，所以 `abs(MIN)` 仍是 `MIN`；工程上要么用 `long`，要么显式拒绝 `MIN`。

### 2.4 位掩码与权限位

**结论**：一组布尔状态用「一位一个标志」表示，读写都是 `O(1)`，比 `boolean[]` 省内存；但可读性、类型安全和持久化兼容性要用约定补回来。Unix 文件权限是最经典的例子：`r=4`、`w=2`、`x=1`，三组共 9 位，`0755` 表示 `rwxr-xr-x`。

```java
static final int READ  = 1 << 0;
static final int WRITE = 1 << 1;
static final int EXEC  = 1 << 2;

static boolean has(int flags, int bit) { return (flags & bit) != 0; }
static int grant(int flags, int bit)   { return flags | bit; }
static int revoke(int flags, int bit)  { return flags & ~bit; }
static int toggle(int flags, int bit)  { return flags ^ bit; }
```

**边界**：

- `int` 只有 32 位，`long` 64 位；持久化时别把第 31 位当普通位（JSON/数据库可能显示为负数），需要更多位用 `long` 或拆列；位含义一旦写进数据库就不能重排或复用，新增位只能追加。
- Java 里更类型安全的替代是 `EnumSet<Permission>`；POSIX 权限还有 setuid（`04000`）、setgid（`02000`）、sticky（`01000`），Windows ACL 不是这套模型，`PosixFilePermissions` 在 Windows 上会抛 `UnsupportedOperationException`。

**实践**：`Files.getPosixFilePermissions(path)` / `PosixFilePermissions.fromString("rw-r--r--")` 可以直接在 Java 里读写 Unix 权限；`umask` 决定新建文件的默认权限，`chmod 644` 是「文件」的常见值，`755` 是「目录/可执行文件」的常见值。

---

## 3. 位计数与 JDK 内建

### 3.1 结论：`Integer.bitCount` 是 O(1)，不是 O(32) 的循环

**结论**：`Integer.bitCount(int)` 统计 32 位里 1 的个数，返回 `0..32`；`Long.bitCount(long)` 返回 `0..64`（返回值仍是 `int`）。JDK 21 的实现是 5 组掩码加移位，固定 5 步；HotSpot 在支持 POPCNT 的 x86 上会把它内联成一条 `popcnt`。

**机制**：JDK 21 `Integer.java:1696-1704` 的软件实现：

```java
@IntrinsicCandidate
public static int bitCount(int i) {
    // HD, Figure 5-2
    i = i - ((i >>> 1) & 0x55555555);
    i = (i & 0x33333333) + ((i >>> 2) & 0x33333333);
    i = (i + (i >>> 4)) & 0x0f0f0f0f;
    i = i + (i >>> 8);
    i = i + (i >>> 16);
    return i & 0x3f;
}
```

它先把每 2 位看成一组、用 `i - ((i >>> 1) & 0x55...)` 得到 2 位内的计数，再用 `0x33...` 合并 4 位、`0x0f...` 合并 8 位，最后两次移位把高半部分加到低半部分并掩到 6 位。整个过程无分支、无循环。

**Intrinsic 证据**：`bitCount` 标注了 `@IntrinsicCandidate`；HotSpot 的 `vmIntrinsics.hpp` 注册了 `_bitCount_i` / `_bitCount_l`；x86_64 后端在 `x86_64.ad:6791-6801` 有 `instruct popCountI`，`predicate(UsePopCountInstruction)`，`format %{ "popcnt  $dst, $src" %}`；AArch64 后端在 `aarch64.ad:8136-8155` 用 `movw + mov + cnt + addv + mov` 的向量序列，注释里 `ins_cost(INSN_COST * 13)`。也就是说：**x86 上是一条 POPCNT，ARM 上是一小段 NEON 指令；没有硬件支持时退回上面的软件算法**。

**边界**：

- `bitCount` 统计的是补码的全部 32/64 位，负数会把符号位算进去：`Integer.bitCount(-1) == 32`，`Long.bitCount(-1L) == 64`。
- 如果只需要「1 的个数是否奇数」，`Integer.bitCount(x) & 1` 可以，但更省的是折叠异或：`x ^= x >>> 16; x ^= x >>> 8; ...; x & 1`。
- 手写 Brian Kernighan 循环 `while (x != 0) { x &= x - 1; c++; }` 的复杂度是 `O(popcount)`，稀疏时很快、稠密时不如 `bitCount`；负数的 `x &= x - 1` 也会逐次清零直至 0，不会死循环。

### 3.2 `numberOfTrailingZeros` / `numberOfLeadingZeros` / `highestOneBit`

**结论**：`numberOfTrailingZeros(x)` 返回最低位 1 后面的 0 的个数，等价于 `log2(x & -x)`；`numberOfLeadingZeros(x)` 返回最高位 1 前面的 0 的个数；两者对 `0` 都返回 32（`long` 为 64）。`highestOneBit(x)` 把 x 向下取整到 2 的幂，`lowestOneBit(x)` 就是 `x & -x`。

| 方法 | `0` | `1` | `8` | `100` | `-1` |
| --- | --- | --- | --- | --- | --- |
| `Integer.numberOfTrailingZeros` | 32 | 0 | 3 | 2 | 0 |
| `Integer.numberOfLeadingZeros` | 32 | 31 | 28 | 25 | 0 |
| `Integer.highestOneBit` | 0 | 1 | 8 | 64 | `MIN_VALUE` |
| `Integer.lowestOneBit` | 0 | 1 | 8 | 4 | 1 |

**机制**：`highestOneBit` 在 JDK 21 的实现是 `i & (MIN_VALUE >>> numberOfLeadingZeros(i))`（`Integer.java:1602-1604`）。`MIN_VALUE` 只有符号位为 1，无符号右移 `nlz` 位后正好落在最高位 1 的位置，再与 `i` 相与；`i == 0` 时 `nlz == 32`，移位量被掩码成 0，`0 & MIN_VALUE == 0`，所以不需要特判。`numberOfTrailingZeros` 的源码先用 `i = ~i & (i - 1)` 把最低位 1 变成唯一标记（0 时得到 -1），再按 16/8/4/2 分段统计；`0` 走 `i <= 0` 分支返回 32（`Integer.java:1673-1683`）。

**边界**：负数调用 `highestOneBit` 会返回 `MIN_VALUE`（最高位是符号位），这通常不是业务想要的「2 的幂」；判断 2 的幂要先 `x > 0`。`numberOfTrailingZeros(0)` 返回 32 而不是 -1，写「最低位 1 的下标」时要特判 0。

**实践**：`Integer.highestOneBit(n)` / `Long.highestOneBit(n)` 可用于「不超过 n 的最大 2 的幂」；`Integer.lowestOneBit(n)` 可读性比 `n & -n` 好，但很多面试官更想看你写出后者。

### 3.3 HashMap 的 `tableSizeFor`：不是 `highestOneBit`，是「向上取整」

**结论**：`HashMap` 的容量必须是 2 的幂，构造时用 `tableSizeFor(cap)` 把任意初始容量向上取整到 2 的幂。JDK 21 的实现用 `numberOfLeadingZeros`，不是直接调 `highestOneBit`；两者语义相关但方向相反：`highestOneBit` 向下取整，`tableSizeFor` 向上取整。

**源码锚点**（JDK 21 `HashMap.java:377-380`）：

```java
static final int tableSizeFor(int cap) {
    int n = -1 >>> Integer.numberOfLeadingZeros(cap - 1);
    return (n < 0) ? 1 : (n >= MAXIMUM_CAPACITY) ? MAXIMUM_CAPACITY : n + 1;
}
```

`MAXIMUM_CAPACITY = 1 << 30`（`HashMap.java:245`）。`cap - 1` 是为了让「cap 本身已经是 2 的幂」时不再翻倍：`cap = 16`，`cap - 1 = 15`，`-1 >>> 28 = 15`，`+1 = 16`；`cap = 17`，`-1 >>> 27 = 31`，`+1 = 32`。`cap <= 1` 时 `n < 0`，返回 1。

**边界**：很多旧资料里写的是 `n |= n >>> 1; n |= n >>> 2; ...` 的五次移位版本（JDK 8 时代的实现），语义等价，但不要把它当成 JDK 21 的源码来引用；JDK 21 已经改成上面这一行。旧版本具体从哪个 JDK 开始改，本文未逐版本核对，标「待核实」。

**实践**：这个函数解释了 HashMap 的两个设计：① 用 `(n - 1) & hash` 代替 `% n`，因为 `n` 是 2 的幂时两者等价且更快；② 用 `hash ^ (hash >>> 16)` 把高位混到低位（`HashMap.java:336-339`），否则高位不同的 key 会挤在同一个桶。`(n - 1) & hash` 只在 `n` 是 2 的幂时成立，这是「容量必须 2 的幂」的根本原因。

### 3.4 其他内建：reverse、rotate、无符号运算

**结论**：`Integer.reverse` / `reverseBytes` 反转位序 / 字节序；`rotateLeft` / `rotateRight` 做循环移位（`k` 按 32 取模，`k=32` 是恒等）；无符号场景用 `compareUnsigned`、`divideUnsigned`、`remainderUnsigned`、`toUnsignedString`，`Long` 有对应版本。

**边界**：`divideUnsigned` / `remainderUnsigned` 的结果仍是 `int` 位模式，只是按无符号解释；`Integer.toUnsignedLong(x)` 可以安全转 `long`；不要用 `Math.abs` 处理可能为 `MIN` 的无符号值。

---

## 4. 子集枚举、状压 DP 与 bitboard

### 4.1 结论：`s = (s - 1) & mask` 枚举所有子集

**结论**：要枚举 `mask` 的所有子集（包括空集和 `mask` 自身），标准写法是：

```java
for (int s = mask; ; s = (s - 1) & mask) {
    // 处理子集 s
    if (s == 0) break;
}
```

一共 `2^popcount(mask)` 次；如果对所有 `mask` 都枚举其子集，总次数是 `3^n`。

**机制**：`s - 1` 把 `s` 最低位的 1 变成 0、低位全变 1；再与 `mask` 相与，就把「不在 mask 里的位」清掉，得到按数值递减的下一个子集。例如 `mask = 1011` 的枚举顺序是 `1011, 1010, 1001, 1000, 0011, 0010, 0001, 0000`。

**边界**：

- 如果写成 `for (int s = mask; s > 0; s = (s - 1) & mask)`，会漏掉空集；需要空集时要么单独处理，要么用上面的 `for (;;)`。
- `mask` 是 `int` 时最多 31 个有效位（第 31 位是符号位，`1 << 31` 为负），实际能跑的 n 远小于 31；`long` 可以到 62 位，但 `2^62` 不可能枚举。
- 枚举顺序是**数值递减**，不是字典序；需要升序时可以先收集再反转，或改用递归。

### 4.2 为什么总和是 3^n

**结论**：对每个元素，在「枚举某个 mask 的子集」这件事里有三种状态：不在 mask 里、在 mask 里但不在子集里、在子集里。n 个元素独立选择，所以总组合数是 `3^n`。

```java
long total = 0;
for (int mask = 0; mask < (1 << n); mask++) {
    for (int s = mask; ; s = (s - 1) & mask) {
        total++;
        if (s == 0) break;
    }
}
// total == 3^n
```

| n | `2^n` | `3^n` | 能跑吗 |
| --- | --- | --- | --- |
| 15 | 32,768 | 14,348,907 | 可以 |
| 18 | 262,144 | 387,420,489 | 勉强，常数要小 |
| 20 | 1,048,576 | 3,486,784,401 | 通常超时 |

**实践**：状压 DP 里常见两种枚举：① 只枚举 `2^n` 个状态，每个状态做 `O(n)` 转移 → `O(n2^n)`；② 枚举子集做划分 → `O(3^n)`。前者 n 可到 20，后者一般 n ≤ 15。子集和 DP（SOS DP）还有第三种 `O(n2^n)`：`for each bit: for each mask: if (mask & bit) dp[mask] += dp[mask ^ bit]`，用来求「所有子集的和」。这些 DP 的建模方法见 [动态规划专题](dynamic-programming.md)。

### 4.3 bitboard：N 皇后用三个掩码代替数组

**结论**：N 皇后可以用三个整数表示「已占的列、主对角线、副对角线」，每层用 `avail = all & ~(cols | d1 | d2)` 取出可放位置，`bit = avail & -avail` 逐个尝试；比 `boolean[]` 回溯少大量循环和边界判断。

```java
static int totalNQueens(int n) {
    return dfs(0, 0, 0, (1 << n) - 1);
}

private static int dfs(int cols, int d1, int d2, int all) {
    if (cols == all) return 1;                 // 每列都放了皇后
    int avail = all & ~(cols | d1 | d2);
    int count = 0;
    while (avail != 0) {
        int bit = avail & -avail;              // 取一个可放位置
        avail ^= bit;                          // 去掉它
        count += dfs(cols | bit,
                     (d1 | bit) << 1,          // 主对角线下一行左移
                     (d2 | bit) >>> 1,         // 副对角线下一行右移
                     all);
    }
    return count;
}
```

`totalNQueens(8)` 返回 92；`n = 1..10` 的解数分别是 1、0、0、2、10、4、40、92、352、724。复杂度最坏仍是 `O(n!)`，但位运算把「检查冲突」从 `O(n)` 降到常数，实际常数明显更小。

**边界**：`d1 << 1` / `d2 >>> 1` 可能把位挤出 `all` 之外，但下一步 `all & ~(...)` 会把它们裁掉，所以不需要额外掩码；`n = 32` 时 `1 << n` 溢出，`int` 版本最多 31 皇后（实际也跑不动），更大要用 `long` 或数组。

---

## 5. 用位运算实现加减乘除

### 5.1 结论：面试考的是进位模型，不是让你替换 `+ - * /`

**结论**：加法的核心是「无进位和 = `a ^ b`，进位 = `(a & b) << 1`」；减法转成补码加法；乘法是移位相加；除法是移位相减。四者都能用 `O(32)` 次位运算实现，但生产代码不应这样写——CPU 有单条指令，JIT 也会把 `a * b` 内联成 `imul`。

| 运算 | 核心表达式 | 复杂度 | 工程替代 |
| --- | --- | --- | --- |
| 加法 | `a ^ b` 与 `(a & b) << 1` 循环 | `O(32)` | `+`、`Math.addExact` |
| 减法 | `add(a, add(~b, 1))` | `O(32)` | `-` |
| 乘法 | 移位相加 | `O(32)` | `*`、`Math.multiplyExact`、`Math.multiplyFull` |
| 除法 | 移位相减 | `O(32)` | `/`、`Math.floorDiv` |

### 5.2 加法：进位会向左传播

```java
static int add(int a, int b) {
    while (b != 0) {
        int carry = (a & b) << 1;  // 只在两位都为 1 时产生进位
        a ^= b;                    // 无进位和
        b = carry;                 // 进位加到下一位
    }
    return a;
}
```

```mermaid
flowchart LR
    A["a, b"] --> B{"b == 0?"}
    B -- 是 --> R["返回 a"]
    B -- 否 --> C["carry = (a & b) << 1"]
    C --> D["a = a ^ b"]
    D --> E["b = carry"]
    E --> B
```

**机制**：一位全加器的和是 `a ^ b`，进位是 `a & b`；进位要加到左边一位，所以左移。循环把「和」与「进位」不断相加，直到没有进位。补码下负数也能直接算：`-1 + 1` 的中间过程会出现全 1 和进位，最终回绕到 0。

**边界**：`carry` 左移可能溢出，但 Java 的 `int` 溢出是模 2^32 回绕，正好符合补码语义；循环最多 32 次（每次进位至少左移一位）。不要用 `while (b > 0)`，负数会直接跳过或提前终止，结果错误。

### 5.3 减法：加补码

```java
static int sub(int a, int b) {
    return add(a, add(~b, 1));  // a + (-b)
}
```

`~b + 1` 就是 `-b`；`b = MIN` 时 `-b` 仍是 `MIN`，但补码加法会给出正确结果（`a - MIN = a + MIN`，模 2^32 回绕）。

### 5.4 乘法：移位相加

```java
static long multiply(int a, int b) {
    long x = Math.abs((long) a), y = Math.abs((long) b), r = 0;
    while (y != 0) {
        if ((y & 1) == 1) r += x;
        x <<= 1;
        y >>>= 1;
    }
    return ((a ^ b) < 0) ? -r : r;
}
```

**机制**：把 `b` 的每一位拆开，`b` 的第 k 位为 1 就加 `a << k`；这就是竖式乘法。用 `long` 承接中间结果，避免 `int` 溢出；符号由 `a ^ b` 的符号位决定。

**边界**：`a = b = MIN` 时乘积是 `2^62`，`long` 能装下；如果返回 `int` 会截断。`Math.abs((long) a)` 先转 `long` 再取绝对值，避免 `abs(MIN)` 溢出。实际工程用 `Math.multiplyFull(int, int)`（JDK 9+）直接得到 `long`，或用 `Math.multiplyExact` 在溢出时抛异常。

### 5.5 除法：移位相减与溢出

```java
static int divide(int a, int b) {
    if (b == 0) throw new ArithmeticException("divide by zero");
    // LeetCode 29 的约定：溢出时返回 MAX_VALUE；Java 的 '/' 返回 MIN_VALUE
    if (a == Integer.MIN_VALUE && b == -1) return Integer.MAX_VALUE;
    long x = Math.abs((long) a), y = Math.abs((long) b);
    long q = 0;
    for (int i = 31; i >= 0; i--) {
        if ((x >> i) >= y) {
            q += 1L << i;
            x -= y << i;
        }
    }
    return (int) (((a ^ b) < 0) ? -q : q);
}
```

**机制**：从高位到低位试商：如果 `x >= y * 2^i`，商的第 i 位为 1，并从 `x` 中减去 `y << i`。用 `long` 是为了让 `y << 31` 不溢出，也让 `abs(MIN)` 有地方放。

**边界**：

- Java 的 `/` 向零截断：`-7 / 2 == -3`，不是 `-4`；要向下取整用 `Math.floorDiv(-7, 2) == -4`。
- `Integer.MIN_VALUE / -1` 在 Java 中回绕为 `MIN_VALUE`（不抛异常）；LeetCode 29 要求返回 `MAX_VALUE`，两者语义不同，面试要说明你按哪个约定。
- `Integer.MIN_VALUE % -1 == 0`；除数为 0 抛 `ArithmeticException`。
- 这个循环是 `O(32)`，但常数比硬件 `idiv` 大；`idiv` 本身也要几十个周期，所以面试代码「能跑」不等于「该上线」。

### 5.6 `Math.multiplyHigh`：128 位乘积的高 64 位

**结论**：`Math.multiplyHigh(long, long)` 返回两个 64 位整数 128 位乘积的高 64 位，JDK 9+；`Math.unsignedMultiplyHigh` 是无符号版本，JDK 18+；`Math.multiplyFull(int, int)` 返回 `int × int` 的完整 `long`。它们用来做溢出检测、长乘法、哈希混合。

**源码与硬件**：`Math.java:1399-1414` 的软件实现按 32 位拆成四块；方法标注 `@IntrinsicCandidate`，HotSpot 注册 `_multiplyHigh`；x86_64 后端 `x86_64.ad:8805-8816` 用单操作数 `imulq` 得到 `RDX:RAX` 的高半部分，AArch64 后端 `aarch64.ad:10550` 用 `smulh`。

**边界**：`multiplyHigh` 是**有符号**高半部分；判断 `a * b` 是否溢出，不能简单看高半是否为 0（负数乘积的高半是符号扩展）。工程上优先 `Math.multiplyExact`，它在溢出时抛 `ArithmeticException`，语义最清晰。

---

## 6. 位图、权限位与状态压缩

### 6.1 位图去重：1 亿个 ID 只要 12.5 MB

**结论**：如果元素范围有界且稠密（例如 `0..10^8-1` 的 ID），用位图去重比 `HashSet<Integer>` 省约两个数量级的内存：1 亿位 = 12.5 MB；`HashSet<Integer>` 每个元素约 48 B（`Integer` 16 B + `HashMap.Node` 约 32 B，桶数组另计），1 亿个约 4.8 GB（通常记为约 5 GB）。

```java
static final class Bitmap {
    private final long[] words;
    Bitmap(int n) { words = new long[(n + 63) >>> 6]; }
    void set(int x)   { words[x >>> 6] |= 1L << (x & 63); }
    boolean get(int x){ return (words[x >>> 6] & (1L << (x & 63))) != 0; }
    void clear(int x) { words[x >>> 6] &= ~(1L << (x & 63)); }
    int count() {
        int c = 0;
        for (long w : words) c += Long.bitCount(w);
        return c;
    }
}
```

**机制**：第 `x` 位对应 `words[x >>> 6]` 的第 `x & 63` 位；`x >>> 6` 是「除以 64」，`x & 63` 是「模 64」。`count()` 用 `Long.bitCount` 按字统计，比逐位检查快 64 倍。

**边界**：

- 位图要求范围有界；如果 ID 是 64 位稀疏值，直接位图会爆内存，应改用哈希表、排序去重或布隆过滤器（见 [概率型数据结构与海量数据](probabilistic-and-large-scale-data.md)）。
- 负数或大偏移要先做 `x - min` 映射，并检查越界。
- `java.util.BitSet` 是现成的动态位图（内部 `long[]`），但**不是线程安全**的；并发场景用 `AtomicLongArray` 或分片，不要直接共享 `BitSet`。
- 位图只能回答「存在/不存在」，不能存 value；需要计数时用「计数位图」或 `int[]`。位压缩（`int`/`long` 的位）适合状态少的权限位、`dp[mask]` 和 bitboard；状态需要携带额外数据（时间、来源）时不要硬压，可读性和持久化兼容性通常比省几个字节更贵。

---

## 7. 数学基础：GCD、快速幂、筛法与组合数

### 7.1 GCD / LCM 与扩展欧几里得

**结论**：欧几里得算法 `gcd(a, b) = gcd(b, a % b)`，迭代版 `O(log min(a,b))`；`lcm(a,b) = a / gcd(a,b) * b`，先除后乘避免溢出。扩展欧几里得求 `ax + by = gcd(a,b)` 的一组解，当 `gcd(a,m)=1` 时 `x` 就是 `a` 模 `m` 的逆元。

```java
static long gcd(long a, long b) {
    while (b != 0) {
        long t = a % b;
        a = b;
        b = t;
    }
    return Math.abs(a);
}

static long[] extgcd(long a, long b) {
    if (b == 0) return new long[]{a, 1, 0};
    long[] t = extgcd(b, a % b);
    return new long[]{t[0], t[2], t[1] - (a / b) * t[2]};
}

static long modInverse(long a, long m) {
    long[] r = extgcd(a, m);
    if (r[0] != 1) throw new ArithmeticException("not invertible");
    return (r[1] % m + m) % m;
}
```

**边界**：`Math.abs(Long.MIN_VALUE)` 仍是负数，所以 `gcd` 的入参如果可能是 `MIN`，要么先转 `BigInteger`，要么在调用前处理；`modInverse` 只保证 `gcd(a,m)=1` 时有解，`m` 不要求是素数；`BigInteger.modInverse` 可以直接处理大数。实践上，模素数求逆元用费马小定理更快，模非素数用扩展欧几里得或 `BigInteger`。

### 7.2 快速幂：把指数二进制拆开

**结论**：`a^e mod m` 用二进制快速幂，时间 `O(log e)`，空间 `O(1)`；核心是「底数平方、指数右移、遇到 1 就乘」。

```java
static long pow(long a, long e, long mod) {
    long r = 1 % mod;       // mod == 1 时结果为 0
    a %= mod;
    while (e > 0) {
        if ((e & 1) == 1) r = r * a % mod;
        a = a * a % mod;
        e >>>= 1;
    }
    return r;
}
```

**机制**：`e` 的二进制第 k 位为 1，就把 `a^(2^k)` 乘进结果；`a` 每轮平方，正好得到 `a^(2^k)`。迭代版没有递归栈，`e` 是 `long` 也不会溢出。

**边界**：

- `mod == 1` 时 `1 % mod == 0`，直接返回 0；`mod <= 0` 未定义，调用方保证正数。
- `a * a` 在 `mod` 接近 `10^18` 时会超过 `long`；`10^9+7`、`998244353` 这类模数下 `(mod-1)^2 < 9.22e18`，安全。更大的模数用 `Math.multiplyHigh` 做 128 位取模，或 `BigInteger`。
- 负指数不支持；需要 `a^{-e}` 时先求逆元，写成 `pow(modInverse(a, m), e, m)`。

### 7.3 矩阵快速幂与斐波那契

**结论**：斐波那契满足 `[F(n+1), F(n)]^T = [[1,1],[1,0]]^n [F(1), F(0)]^T`，用 2×2 矩阵快速幂可在 `O(log n)` 时间求 `F(n)`；`n` 很大时对模数取模。

```java
static long[][] mul(long[][] A, long[][] B, long mod) {
    long[][] C = new long[2][2];
    for (int i = 0; i < 2; i++)
        for (int k = 0; k < 2; k++)
            for (int j = 0; j < 2; j++)
                C[i][j] = (C[i][j] + A[i][k] * B[k][j]) % mod;
    return C;
}

static long fib(long n, long mod) {
    long[][] r = {{1, 0}, {0, 1}};
    long[][] base = {{1, 1}, {1, 0}};
    while (n > 0) {
        if ((n & 1) == 1) r = mul(r, base, mod);
        base = mul(base, base, mod);
        n >>>= 1;
    }
    return r[0][1];
}
```

**边界**：`fib(92)` 约 `7.54e18`，还在 `long` 内；`fib(93)` 约 `1.22e19` 超过 `Long.MAX_VALUE`，必须取模或用 `BigInteger`。矩阵乘法的 8 次乘法在 `mod` 接近 `10^18` 时也可能溢出，规则同快速幂。

### 7.4 模运算规则与负数取模

**结论**：加减乘都可以先取模再运算；除法**不能**直接取模，必须乘逆元。Java 的 `%` 结果符号跟**被除数**走，`Math.floorMod` 才是「结果非负」的版本。

| 运算 | 安全写法（`m > 0`） |
| --- | --- |
| 加法 | `(Math.floorMod(a, m) + Math.floorMod(b, m)) % m` |
| 减法 | `(Math.floorMod(a, m) - Math.floorMod(b, m) + m) % m` |
| 乘法 | `Math.floorMod(a, m) * Math.floorMod(b, m) % m`（注意 `long` 溢出） |
| 除法 | `Math.floorMod(a, m) * modInverse(Math.floorMod(b, m), m) % m`，要求 `gcd(b,m)=1` |
| 负数取模 | `Math.floorMod(a, m)`，结果在 `[0, m)` |

实测：`-7 % 3 == -1`，`7 % -3 == 1`，`Math.floorMod(-7, 3) == 2`，`Math.floorDiv(-7, 2) == -4`。写「环形数组下标」时用 `Math.floorMod(i, n)`，不要用 `i % n`，否则 `i = -1` 会得到 `-1` 而不是 `n-1`。

### 7.5 素数筛：埃氏与线性筛

**结论**：埃拉托斯特尼筛 `O(n log log n)`，实现简单；线性筛每个合数只被它的最小质因子筛一次，`O(n)`，但常数和内存更大。n 在 `10^7` 以内两者都够用，`10^8` 以上要考虑分段筛和位图。

```java
static boolean[] sieve(int n) {
    boolean[] isPrime = new boolean[n + 1];
    if (n < 2) return isPrime;
    Arrays.fill(isPrime, 2, n + 1, true);
    for (int i = 2; (long) i * i <= n; i++)
        if (isPrime[i])
            for (int j = i * i; j <= n; j += i)
                isPrime[j] = false;
    return isPrime;
}

static int[] linearSieve(int n) {
    int[] primes = new int[n + 1];
    boolean[] comp = new boolean[n + 1];
    int cnt = 0;
    for (int i = 2; i <= n; i++) {
        if (!comp[i]) primes[cnt++] = i;
        for (int j = 0; j < cnt && (long) i * primes[j] <= n; j++) {
            comp[i * primes[j]] = true;
            if (i % primes[j] == 0) break;   // 保证只被最小质因子筛一次
        }
    }
    return Arrays.copyOf(primes, cnt);
}
```

| 筛法 | 时间 | 空间 | 适用 |
| --- | --- | --- | --- |
| 埃氏 | `O(n log log n)` | `boolean[n+1]`（Java 每元素 1 字节） | 一般题、代码短 |
| 线性筛 | `O(n)` | `boolean[n+1] + int[]` | 需要最小质因子/质数表 |
| 分段筛 | `O((R-L+1) log log R + sqrt(R))` | 段长 | `n` 很大、区间查询 |

**边界**：`i * i` 用 `long` 比较，避免 `i` 接近 `46341` 时 `int` 溢出；`Arrays.fill(isPrime, 2, n+1, true)` 在 `n < 1` 时会因为 `from > to` 抛异常，所以先处理 `n < 2`。Java 的 `boolean[]` 不是位数组，`10^9` 个布尔要 1 GB，这时用 `BitSet`。

### 7.6 质因数分解

**结论**：试除法从 2 到 `sqrt(n)`，先把 2 除尽，再逐个试（偶数因子此时已不可能命中），复杂度 `O(sqrt n)`；`n` 在 `10^12` 以内（`sqrt = 10^6`）足够，`10^18` 级别需要 Pollard Rho。

```java
static Map<Integer, Integer> factor(int n) {
    Map<Integer, Integer> f = new TreeMap<>();
    for (int p = 2; (long) p * p <= n; p++) {
        while (n % p == 0) {
            f.merge(p, 1, Integer::sum);
            n /= p;
        }
    }
    if (n > 1) f.merge(n, 1, Integer::sum);  // 剩下的唯一大质因子
    return f;
}
```

**边界**：循环条件用 `(long) p * p <= n`，且 `n` 在循环里会变小，所以实际比 `sqrt(原 n)` 更快；最后 `n > 1` 别漏，否则会丢掉最大的质因子。

### 7.7 组合数：杨辉三角、阶乘逆元与 Lucas

**结论**：小范围（n ≤ 1000）用杨辉三角 `O(n^2)` 预处理；大范围（n ≤ 10^6）且模数为素数、`n < p` 时，用「阶乘 + 阶乘逆元」`O(n)` 预处理、`O(1)` 查询；`n ≥ p` 时用 Lucas 定理拆成 p 进制。

```java
static long[] fact, invFact;

static void initComb(int n, long mod) {
    fact = new long[n + 1];
    invFact = new long[n + 1];
    fact[0] = 1;
    for (int i = 1; i <= n; i++) fact[i] = fact[i - 1] * i % mod;
    invFact[n] = pow(fact[n], mod - 2, mod);       // 费马小定理，要求 mod 为素数
    for (int i = n; i > 0; i--) invFact[i - 1] = invFact[i] * i % mod;
}

static long C(int n, int k, long mod) {
    if (k < 0 || k > n) return 0;
    return fact[n] * invFact[k] % mod * invFact[n - k] % mod;
}
```

**边界**：

- 费马小定理要求 `mod` 是素数且 `fact[n]` 不被 `mod` 整除；`n >= mod` 时 `fact[n] == 0`，逆元不存在，必须用 Lucas。
- 杨辉三角递推 `C(n,k) = C(n-1,k-1) + C(n-1,k)` 不要求模数是素数，适合小 n 或任意模数。
- `C(n,k)` 本身增长很快，`C(60,30)` 已经超过 `int`，计算时先想清楚是「精确值」还是「模值」。

### 7.8 Catalan 数：三个经典场景

**结论**：`C_n = binom(2n,n)/(n+1) = binom(2n,n) - binom(2n,n+1)`，前几项是 `1, 1, 2, 5, 14, 42, 132, 429, 1430, 4862`。它同时是「合法括号序列数」「n 个节点的二叉树形态数」「n 个元素的出栈序列数」，也是「凸多边形三角剖分数」。

| 场景 | n=0 | n=1 | n=2 | n=3 | n=4 |
| --- | --- | --- | --- | --- | --- |
| 合法括号（n 对） | 1 | 1 | 2 | 5 | 14 |
| 二叉树形态（n 个节点） | 1 | 1 | 2 | 5 | 14 |
| 出栈序列（n 个元素） | 1 | 1 | 2 | 5 | 14 |

```java
static long catalan(int n, long mod) {
    return C(2 * n, n, mod) * pow(n + 1, mod - 2, mod) % mod;
}
```

**边界**：`mod` 必须是素数，且 `n + 1 < mod`、`2n < mod`；否则 `fact[2n]` 或分母为 0 mod p，按上式算出的逆元不存在，应改用 Lucas 或杨辉三角递推。`C_n` 的增长约为 `4^n / (n^(3/2) * sqrt(pi))`，n≥36 时超过 `long`，大 n 必须取模。递推式 `C_0 = 1`、`C_{n+1} = sum(C_i * C_{n-i})` 是 `O(n^2)`，适合讲解但不适合大 n。

---

## 8. 随机化：洗牌、种子与拒绝采样

### 8.1 Fisher-Yates：为什么必须「从后往前、范围递减」

**结论**：正确的 Fisher-Yates 是 `for (i = n-1; i > 0; i--) swap(a[i], a[random(0..i)])`；每一步在「0..i」中等概率选一个，前 i+1 个元素的排列等概率，最终 n! 种排列等概率。常见错误是每一步都 `random(0..n-1)`，看似随机，实际有偏。

```java
static void shuffle(int[] a, Random rnd) {
    for (int i = a.length - 1; i > 0; i--) {
        int j = rnd.nextInt(i + 1);   // 0..i，包含 i
        int t = a[i]; a[i] = a[j]; a[j] = t;
    }
}
```

**错误写法与偏差**（n=3）：

```java
for (int i = 0; i < a.length; i++) {
    int j = rnd.nextInt(a.length);    // 错：每一步都在全体里选
    int t = a[i]; a[i] = a[j]; a[j] = t;
}
```

| 每个排列出现次数 | 排列 |
| --- | --- |
| 5 次（5/27） | `[0,2,1]`、`[1,0,2]`、`[1,2,0]` |
| 4 次（4/27） | `[0,1,2]`、`[2,0,1]`、`[2,1,0]` |

27 种等可能的选择只产生 6 种排列：3 种各出现 5 次（5/27），3 种各出现 4 次（4/27），不是均匀的 1/6。n=2 时这个错误写法恰好均匀（4 种选择→2 种排列各 2 次），所以必须用 n≥3 才能暴露偏差；根因是 `n^n` 个等概率原像无法均分给 `n!` 个排列。

**JDK 的写法**：`Collections.shuffle(list, rnd)` 在 `Collections.java:482-486` 是 `for (int i = size; i > 1; i--) swap(list, i-1, rnd.nextInt(i));`，和上面的「从后往前」完全一致；`RandomAccess` 列表直接交换，链表先转数组再洗。

**边界**：`rnd.nextInt(i + 1)` 的边界是 `i+1`（不含），所以取到 `0..i`；写成 `nextInt(i)` 会漏掉 `i`，最后一个元素永远不动。`i = 0` 时不需要交换；`a.length <= 1` 时循环不执行。需要可复现的测试时传入固定种子的 `Random`，生产环境不要给洗牌固定种子。

### 8.2 `Random`：48 位线性同余与可预测性

**结论**：`java.util.Random` 是 48 位线性同余发生器（LCG）：`seed = (seed * 0x5DEECE66D + 0xB) & ((1L << 48) - 1)`，`next(bits)` 返回 `seed >>> (48 - bits)`；相同的种子在任意 JVM 上产生相同序列，规范为了保证可移植性**要求**实现这套算法。可预测意味着它不能用于安全令牌。

**源码锚点**：`Random.java:305-307` 定义 `multiplier = 0x5DEECE66DL`、`addend = 0xBL`、`mask = (1L << 48) - 1`；`next(int bits)` 在 `Random.java:438-446` 用 `AtomicLong` 的 CAS 更新种子。Javadoc 明确写了「Java implementations must use all the algorithms shown here ... for the sake of absolute portability」。

```java
Random r1 = new Random(42);
Random r2 = new Random(42);
System.out.println(r1.nextInt(100) == r2.nextInt(100)); // true
```

**边界**：

- 种子空间只有 48 位，攻击者拿到少量输出就可能反推种子；`Random` 不是密码学安全的，令牌、验证码、会话 ID 用 `SecureRandom`。
- `Random` 线程安全，但每次 `next` 都要 CAS 同一个 `AtomicLong`，多线程下会争用；`Math.random()` 内部也是共享一个 `Random`，高并发时同样有争用。
- `nextInt(bound)` 不是简单取模：`Random.java:555-568` 的实际实现（Javadoc 伪代码在 510-527）对 2 的幂走快速路径，否则用拒绝采样避免偏差（见 8.4）。

### 8.3 `ThreadLocalRandom`：为什么多线程更快

**结论**：`ThreadLocalRandom` 把种子放在每个 `Thread` 对象里（`Thread.java:2949-2956` 的 `threadLocalRandomSeed` / `threadLocalRandomProbe`），`nextSeed()` 直接读写当前线程的字段，没有共享 `AtomicLong`、没有 CAS、没有锁；所以高并发下比共享 `Random` 快得多。

**JDK 21 的实现细节**：

- `current()` 检查当前线程的 `probe`，为 0 时调用 `localInit()` 初始化（`ThreadLocalRandom.java:187-191`）。
- `nextSeed()` 把种子加上 `GOLDEN_GAMMA + (threadId << 1)`（`ThreadLocalRandom.java:220-225`），`GOLDEN_GAMMA = 0x9e3779b97f4a7c15L`（第 359 行）；加法递推类似 SplitMix，保证最大周期且不同线程序列不同。
- `mix32()` 用 MurmurHash3 的 finalizer 常量 `0xff51afd7ed558ccdL` 和 `0xc4ceb9fe1a85ec53L` 做雪崩（`ThreadLocalRandom.java:148-151`）。
- `setSeed()` 直接抛 `UnsupportedOperationException`（`ThreadLocalRandom.java:199-202`），因为它没有「全局种子」的概念。

```java
int j = ThreadLocalRandom.current().nextInt(i + 1);  // 洗牌里替代共享 Random
```

**边界**：

- 每个线程的序列独立，**不可复现**；单元测试要固定输出时用 `new Random(seed)` 或 `SplittableRandom(seed)`。
- 不是密码学安全；安全场景用 `SecureRandom`。`ThreadLocalRandom` 是单例、无构造，不要传给别的线程，「current」只对当前线程有意义。
- JDK 17+ 的 `RandomGenerator` 接口和 `RandomGeneratorFactory` 可以按名字选算法（`L32X64MixRandom`、`Xoshiro256PlusPlus` 等），新代码可以面向接口编程；`SplittableRandom` 适合 fork/join 的子任务分流。

### 8.4 拒绝采样：`rand7()` 生成 `rand10()`

**结论**：`(rand7() - 1) * 7 + rand7()` 均匀产生 `1..49`；只要 `1..40`，拒绝 `41..49`，再 `(v - 1) % 10 + 1` 映射到 `1..10`。每次尝试成功概率 `40/49`，期望尝试 `49/40 = 1.225` 次，期望调用 `2.45` 次 `rand7()`。

```java
static int rand10() {
    while (true) {
        int v = (rand7() - 1) * 7 + rand7();  // 1..49，等概率
        if (v <= 40) return (v - 1) % 10 + 1;
    }
}
```

```mermaid
flowchart TD
    A["调用 rand7()"] --> B["v = (rand7()-1)*7 + rand7()"]
    B --> C{"v <= 40?"}
    C -- 是 --> D["返回 (v-1)%10 + 1"]
    C -- 否 --> A
```

**机制**：两个独立的 `1..7` 均匀随机数拼成 49 个等概率结果；49 不是 10 的倍数，直接用 `v % 10` 会让 `1..9` 多出现一次（49 = 4×10 + 9），所以拒绝掉 9 个值，剩下 40 个正好 4 组 10。

**边界**：

- 拒绝采样必须保证「拒绝后重新采样」，不能把拒绝值映射到某个结果，否则有偏。
- 期望调用次数是 `2 × 49/40 = 2.45`，最坏情况理论上无限，但概率指数下降；面试可以补一句「拒绝的值直接丢弃，不要复用」。`Random.nextInt(bound)` 内部也是拒绝采样：`bits = next(31); val = bits % bound;` 若 `bits - val + (bound-1) < 0` 就重来（`Random.java:555-568`；Javadoc 伪代码在 510-527），原因同样是 `2^31` 不一定被 `bound` 整除。

### 8.5 随机化快排、跳表与哈希种子

**结论**：随机化的价值不是「让结果随机」，而是「让最坏情况不以固定输入出现」。随机选 pivot 让快排的期望复杂度为 `O(n log n)`，避免「已排序数组 + 固定取首元素」退化成 `O(n^2)`；跳表用随机层高把平衡树的旋转换成概率；哈希表用随机种子对抗碰撞攻击。

**机制**：随机 pivot 只改「选哪个元素当分界」，分区和递归仍是普通快排：

```java
int p = ThreadLocalRandom.current().nextInt(l, r + 1); // 随机 pivot 下标
swap(a, p, r);                                        // 换到末尾，按 a[r] 分区
```

**边界**：

- 固定种子便于复现 bug，但生产环境不要用固定种子；测试里可以注入 `Random`。随机化只保证期望，不保证最坏，对抗性输入 + 可预测随机源仍可能退化，工程上常配合「三数取中」或 `introsort`。
- 跳表的层高通常按 `p = 1/4` 随机，期望层数 `O(log n)`，最坏仍是 `O(n)`；Redis 的 `zset` 用跳表 + 哈希，细节见 Redis 主题。
- Java 的 `String.hashCode` 是确定性的（`s[0]*31^(n-1) + ...`），攻击者可构造大量同哈希字符串造成哈希碰撞；JDK 8 的 `HashMap` 用树化把桶内退化从 `O(n)` 降到 `O(log n)`，但不消除攻击成本。对不可信输入，应使用带随机种子的键控哈希（如 SipHash）或限制单桶长度/请求大小。

---

## 9. 浮点与精度

### 9.1 结论：`0.1 + 0.2 != 0.3` 是表示问题，不是运算 bug

**结论**：IEEE 754 的 `double` 是「1 位符号 + 11 位阶码 + 52 位尾数（含隐含 1 共 53 位有效位）」，`float` 是「1 + 8 + 23（24 位有效位）」。十进制 `0.1`、`0.2` 在二进制下是无限循环小数，只能近似存储，所以 `0.1 + 0.2` 得到 `0.30000000000000004`，`== 0.3` 为 `false`。

| 类型 | 总位数 | 有效位 | 可精确表示整数到 | 典型误差 |
| --- | --- | --- | --- | --- |
| `float` | 32 | 24 | `2^24 = 16,777,216` | 约 `1e-7` 相对 |
| `double` | 64 | 53 | `2^53 = 9,007,199,254,740,992` | 约 `1e-16` 相对 |

**机制**：`0.1` 的 double 位模式是 `0x3FB999999999999A`，实际值是 `0.1000000000000000055511151231257827...`；`0.1 + 0.2` 的舍入结果比 `0.3` 的最近可表示值大一个 ulp。IEEE 754 的舍入、次正规数、NaN 与 `-0.0` 的细节见 [数据表示与编码](../computer-fundamentals/data-representation-and-encoding.md) 第 3 章。

### 9.2 比较：绝对误差、相对误差与 `Double.compare`

**结论**：浮点数不要用 `==`（除非你明确要比较位模式）；一般用「绝对误差 + 相对误差」的组合，金额用 `BigDecimal` 或整数分。

```java
static boolean nearlyEqual(double a, double b) {
    double diff = Math.abs(a - b);
    double scale = Math.max(1.0, Math.max(Math.abs(a), Math.abs(b)));
    return diff <= 1e-9 * scale;
}
```

**边界**：

- 绝对误差 `1e-9` 对 `1e-9` 量级的数太松、对 `1e9` 量级的数太紧；所以用 `scale` 做相对误差，`max(1.0, ...)` 让接近 0 时退回绝对误差。这个函数只用于有限数，Infinity/NaN 要单独判断。
- `NaN != NaN` 永远为 `true`（`==` 返回 false）；`Double.compare(NaN, NaN) == 0`。`-0.0 == 0.0` 为 `true`，但 `Double.compare(-0.0, 0.0) < 0`；`Double.equals` 区分 `-0.0` 与 `0.0`，并把所有 NaN 视为相等。
- 需要全序（排序、`TreeMap` key）用 `Double.compare`；需要数值近似用 epsilon；需要精确十进制用 `BigDecimal`。

### 9.3 Kahan 求和：把误差补偿回来

**结论**：朴素求和 `sum += x` 每一步都舍入，误差随 n 线性累积；Kahan 补偿求和用 `c` 记录「被舍入掉的部分」，把误差从 `O(nε)` 降到 `O(ε)`（与 n 无关，常数因子约 2），但不能消除病态问题的误差。

```java
static double kahanSum(double[] a) {
    double sum = 0.0, c = 0.0;
    for (double x : a) {
        double y = x - c;
        double t = sum + y;
        c = (t - sum) - y;   // 本轮丢掉的低位
        sum = t;
    }
    return sum;
}
```

**机制**：`t - sum` 在浮点下不一定等于 `y`，差值就是舍入误差；把它存进 `c`，下一轮从 `x` 里减掉。Neumaier 变体还处理「sum 的绝对值小于 x」的情况，误差更稳。

**边界**：Kahan 假设 `sum` 的量级不会剧烈变化；如果正负相消严重（条件数很大），任何浮点求和都不可靠，应改用 `BigDecimal` 或先排序/分组。`DoubleStream.sum()` 不保证补偿求和，也不保证顺序（并行时更不确定）；对精度敏感的场景自己写 Kahan 或用 `BigDecimal`。

### 9.4 金额：整数分或 `BigDecimal`，不要 `double`

**结论**：金额用 `long` 存「分」是最稳的（精确、快、无舍入），需要小数计算/多币种/汇率时用 `BigDecimal`；构造 `BigDecimal` 必须用字符串或 `BigDecimal.valueOf`，不要用 `new BigDecimal(0.1)`（后者会把 `0.10000000000000000555...` 带进来）。

**边界**：

- `BigDecimal.equals` 比较「值 + scale」，`0.10` 和 `0.1` 不相等；比较数值用 `compareTo`。
- 除法必须给 `scale` 和 `RoundingMode`，否则除不尽会抛 `ArithmeticException`；金额常用 `HALF_UP`，但财务规则要按业务确认（银行家舍入是 `HALF_EVEN`）。
- `double` 可精确表示 `2^53` 以内的整数；超过后 `long` 转 `double` 会丢精度，ID 用 `long`/字符串，不要用 `double`。

---

## 10. 边界与翻车清单

| # | 翻车写法 | 问题 | 正确做法 |
| --- | --- | --- | --- |
| 1 | `a * b / c` | `a*b` 先溢出，再除也救不回 | `(long) a * b / c`，或 `Math.multiplyExact` |
| 2 | `if (x & 1 == 1)` | `==` 优先级高于 `&`，且 `int & boolean` 编译失败 | `if ((x & 1) == 1)` |
| 3 | `1 << 32` | 移位量按 32 取模，结果是 1 | 用 `1L << 32`，或检查移位量 |
| 4 | `long x = 1 << 31` | 先按 `int` 算得 `MIN`，再拓宽 | `1L << 31` |
| 5 | `-1 % 2` 当环下标 | Java 结果为 -1，不是 1 | `Math.floorMod(-1, 2)` |
| 6 | `Math.abs(x)` 处理 `MIN` | 返回负数 | 先转 `long`，或特判 `MIN` |
| 7 | `x ^= y; y ^= x; x ^= y` 同一下标 | 自己异或自己变 0 | 先判断 `i != j`，或用临时变量 |
| 8 | `x & -x` 当「有最低位」 | `x=0` 时结果为 0 | 先判 `x != 0` |
| 9 | `(n - 1) & hash` 但 n 不是 2 的幂 | 桶分布错误 | 容量向上取整到 2 的幂 |
| 10 | `new Random()` 每个请求一个 | 种子来自时间，可能重复；性能差 | 线程级 `ThreadLocalRandom`，安全场景 `SecureRandom` |
| 11 | `0.1 + 0.2 == 0.3` | 浮点表示误差 | epsilon 比较或 `BigDecimal` |
| 12 | `new BigDecimal(0.1)` | 把二进制误差带进小数 | `new BigDecimal("0.1")` |

---

## 11. 面试口述模板

### 11.1 四步答题

| 步骤 | 说什么 | 例子（只出现一次的数） |
| --- | --- | --- |
| ① 澄清 | 取值范围、是否有负数、是否有溢出、是否允许改数组 | 「数组长度 1..10^5，元素是 int，其他数出现两次，要求 O(1) 空间」 |
| ② 表达式 | 给出核心位运算/公式，并解释为什么成立 | 「全部异或，`x ^ x = 0`、`x ^ 0 = x`，成对抵消」 |
| ③ 验证边界 | 用 0、1、`MIN`、`MAX`、负数、空数组验证 | 「空数组返回 0；只有一个元素返回它本身；`MIN` 也能正确异或」 |
| ④ 复杂度与替代 | 时间/空间、能否并行、是否有更可读的写法 | 「O(n)、O(1)；如果其他数出现三次，要改成按位模 3」 |

### 11.2 30 秒示范：判断 2 的幂

> 先确认 x 是 int、可能为负。2 的幂的补码只有一位 1，所以 `x & (x - 1)` 会把它清掉；但 `x = 0` 也会得到 0，负数里 `MIN` 也只有一位 1，所以必须加 `x > 0`。完整表达式是 `x > 0 && (x & (x - 1)) == 0`，时间 O(1)、空间 O(1)。如果 x 是 long，把类型换成 long 即可；如果要判断「是不是 4 的幂」，再加 `(x & 0x55555555) != 0`（32 位）或对应的 long 掩码。

---

## 12. 高频追问集

| 问题 | 一句话答案 |
| --- | --- |
| **Q1：`x & -x` 为什么能取最低位的 1？** | 补码下 `-x = ~x + 1`，最低位 1 保留、低位清零；`x=0` 得 0，`MIN` 得 `MIN`。 |
| **Q2：`x & (x-1)` 为什么能清最低位？** | `x-1` 把最低位 1 变 0、低位全变 1，相与后最低位 1 及其低位被清掉。 |
| **Q3：`Integer.bitCount` 是 O(1) 还是 O(32)？** | 固定 5 步，按字长是 O(1)；有 POPCNT 时一条指令。Kernighan 循环是 O(popcount)。 |
| **Q4：HashMap 容量为什么必须是 2 的幂？** | 为了用 `(n-1) & hash` 代替 `% n` 且分布均匀；否则 `n-1` 低位不全是 1，部分桶用不到。 |
| **Q5：`tableSizeFor` 为什么要 `cap - 1`？** | 让已经是 2 的幂的 cap 不翻倍；`cap <= 1` 时返回 1。 |
| **Q6：`1 << 32` 等于多少？** | 等于 1；移位量取低 5 位，`32 & 31 == 0`。`1L << 64 == 1L`。 |
| **Q7：`-1 >>> 1` 是多少？** | `2147483647`；全 1 逻辑右移，高位补 0。 |
| **Q8：`Math.abs(MIN_VALUE)` 为什么是负数？** | `-(-2^31) = 2^31` 超出 int，补码回绕；用 `long` 或 `Math.absExact`（JDK 15+）。 |
| **Q9：XOR 交换有什么坑？** | 同一位置时 `a ^= a` 先把自己变 0；只适用于整数；生产代码用临时变量。 |
| **Q10：`ThreadLocalRandom` 为什么比 `Random` 快？** | 种子在 `Thread` 对象里，无共享 `AtomicLong` CAS；代价是不可复现、不可设种子。 |
| **Q11：`Random` 能生成验证码/令牌吗？** | 不能；48 位 LCG 可预测，安全场景用 `SecureRandom`。 |
| **Q12：`rand7 → rand10` 的期望调用次数？** | 每次尝试 2 次 `rand7`，成功率 `40/49`，期望 `2.45` 次。 |
| **Q13：Fisher-Yates 为什么从后往前？** | 第 i 步在 `0..i` 中等概率选，保持「前 i+1 个等概率排列」的不变式。 |
| **Q14：`a * b / c` 为什么可能错？** | `a*b` 先按 int 溢出；先转 `long`，或用 `Math.multiplyExact`。 |
| **Q15：为什么金额不用 double？** | 0.1 不能精确表示，累加有误差；用 `long` 分或 `BigDecimal`（字符串构造）。 |
| **Q16：Catalan 数能解决哪些题？** | 合法括号、二叉树形态、出栈序列、凸多边形三角剖分；`C_n = binom(2n,n)/(n+1)`。 |
| **Q17：埃氏筛和线性筛怎么选？** | 一般用埃氏；需要最小质因子或严格 O(n) 用线性筛；n 很大用分段/位图筛。 |
| **Q18：`Math.multiplyHigh` 有什么用？** | 取 128 位乘积高 64 位，用于长乘法/溢出检测；无符号版 JDK 18+。 |

---

## 13. 参考资料

- Java Language Specification, SE 21：§15.19 移位运算符（移位距离掩码）、§15.17.2 除法（`MIN / -1` 溢出）、§15.17.3 取余（结果符号）。
- OpenJDK 21 源码（Corretto 21.0.6 `src.zip`）：`Integer.java:1602-1604/1646-1656/1673-1683/1696-1704`（`highestOneBit` / `nlz` / `ntz` / `bitCount`）；`HashMap.java:245/336-339/377-380/636`（容量、hash 扰动、`tableSizeFor`、桶下标）；`Math.java:1384-1414/1427`（`multiplyFull` / `multiplyHigh` / `unsignedMultiplyHigh`）；`Random.java:305-307/438-446/555-568`（`nextInt` 的 Javadoc 伪代码在 510-527）；`ThreadLocalRandom.java:148-151/187-191/220-225/359`；`Collections.java:482-486`；`Thread.java:2949-2956`。
- HotSpot（OpenJDK 21u）：`vmIntrinsics.hpp` 注册 `_bitCount_i/l`、`_numberOfLeadingZeros_i/l`、`_numberOfTrailingZeros_i/l`、`_multiplyHigh`；`x86_64.ad:6791-6801`（`popcnt`）、`6656-6710`（`tzcnt`/`bsf`）、`6558-6605`（`lzcnt`/`bsr`）、`8805-8816`（`imulq` 高半）；`aarch64.ad:8136-8155`（`cnt`+`addv`）、`10550`（`smulh`）。
- Henry S. Warren, Jr., *Hacker's Delight*, 2nd ed.；IEEE 754-2019（浮点格式、舍入、NaN 与 `totalOrder`）。
- 本库：[数据表示与编码](../computer-fundamentals/data-representation-and-encoding.md)、[CAS 与原子类](../backend/java/concurrency/cas-and-atomic-classes.md)、[复杂度与摊还分析](complexity-and-amortized-analysis.md)、[二分答案](binary-search-and-answer-space.md)、[动态规划](dynamic-programming.md)、[概率型数据结构与海量数据](probabilistic-and-large-scale-data.md)。

---

## 附：一页速记

| 表达式/结论 | 记住它 |
| --- | --- |
| `x & -x` | lowbit；`x=0` 得 0，`MIN` 得 `MIN` |
| `x & (x-1)` | 清最低位 1；数 1 的循环用它 |
| `x > 0 && (x & (x-1)) == 0` | 2 的幂；必须 `x > 0` |
| `a ^ b`、`(a & b) << 1` | 无进位和、进位；加法循环 |
| `~b + 1` | `-b`；减法转加法 |
| `x >> 31` / `x >>> 31` | 0/-1 符号掩码 / 0/1 符号位 |
| `x & ((1 << k) - 1)` | 低 k 位；仅非负等价于 `% 2^k` |
| `Integer.bitCount` | 固定 5 步；x86 POPCNT，ARM `cnt+addv` |
| `Integer.highestOneBit` | 向下取整 2 的幂；负数得 `MIN` |
| `tableSizeFor` | `-1 >>> nlz(cap-1)`，向上取整；HashMap 容量 2 的幂 |
| `s = (s-1) & mask` | 枚举子集；总次数 `3^n` |
| 位运算除法 | `O(32)` 移位相减；`MIN/-1` 要特判 |
| `Math.multiplyHigh` | 128 位乘积高 64 位；`imulq` / `smulh` |
| 快速幂 | `O(log e)`；`r = r*a % m; a = a*a % m` |
| 模运算 | 除法必须逆元；负数用 `floorMod` |
| 埃氏筛 | `O(n log log n)`；线性筛 `O(n)` |
| Catalan | `binom(2n,n)/(n+1)`；括号/二叉树/出栈 |
| Fisher-Yates | `i` 从 n-1 到 1，`j = nextInt(i+1)` |
| `Random` | 48 位 LCG，可预测，不可用于安全 |
| `ThreadLocalRandom` | 线程内种子、无 CAS；不可复现 |
| 拒绝采样 | `rand7→rand10` 用 1..49 拒 41..49，期望 2.45 次 |
| 浮点比较 | epsilon 或 `BigDecimal`；金额用分 |
| Kahan | 补偿求和，误差 `O(ε)`；病态问题仍要 `BigDecimal` |

三句话收尾：

1. **位运算的根是补码**：`-x = ~x + 1` 推出 lowbit、清位、取反；移位记得按 32/64 取模。
2. **内建方法优先**：`bitCount`、`highestOneBit`、`multiplyHigh`、`floorMod` 都是 intrinsic 或久经测试的实现，比手写循环更稳。
3. **边界决定正确性**：`MIN`、0、负数、溢出、浮点误差、随机种子——面试和生产代码的差距，基本都在这几个词里。
