# 复杂度分析与摊还分析：把「多快、多费内存」说清楚

> 一句话概括：复杂度不是背一张 `O(n log n)` 的表，而是用「规模 n、增长阶、常数与内存访问」三件事，预测程序在数据变大时会不会崩、该选哪个结构、线上热点在哪；摊还分析则回答「偶发的一次很慢，长期看是否可接受」。

预计阅读时间：大约 65 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

版本基线：以 JDK 21 为基线（JDK 25 为当前最新 LTS），示例统一用 Java 21；源码锚点对照 OpenJDK 21 的 `java.base` 模块。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚开始刷题 | 第 1 章、2.1~2.3、3.1~3.2、第 9 章 | 会写复杂度、能说清 O/Θ 的区别、面试口述不露怯 |
| 中级 / 日常开发 | 第 2、3、4 章，5.1~5.5、第 8 章 | 递推式怎么列、空间怎么算、ArrayList/HashMap 扩容为什么摊还 O(1) |
| 高级 / 准备面试 | 3.3~3.6、4.3、5.3~5.7、第 6 章 | 主定理三种情况、势能法、下界证明、并查集 α(n) |
| 资深 / 做架构选型 | 第 7 章、5.8、8、9.4 | 常数与缓存、n 的规模分级、摊还换不来低延迟时怎么办 |

目录：

1. 为什么复杂度是第一道门
2. 渐进记号：O/Ω/Θ/o 的严格定义与误用
3. 分析方法：从循环到递推
4. 空间复杂度：不只是「用了几个数组」
5. 摊还分析三法
6. 下界与不可能性
7. 工程视角：常数、缓存与 n 的规模
8. 复杂度陷阱清单
9. 复杂度口述与追问

---

## 1. 为什么复杂度是第一道门

### 1.1 结论：面试官首先想确认「你会不会估算」

复杂度让你在**没运行代码之前**判断：数据量放大 10 倍，程序会慢多少、内存会不会爆、有没有更好的结构。面试口述按三步走：

| 步骤 | 说什么 | 例子 |
| --- | --- | --- |
| ① 规模 | 先声明 n 是什么、量级多大、数据形态（有序？重复？在内存？） | 「n 是数组长度，最大 10^5，元素可重复」 |
| ② 时间/空间 | 给复杂度和口径：平均、最坏还是摊还；空间是否含递归栈 | 「时间平均 O(n)，最坏 O(n²)；额外空间 O(1)」 |
| ③ 常数与工程影响 | 点出常数、缓存局部性、分配次数，以及为什么可接受 | 「比排序少一次 O(n log n)，代价是多 O(n) 内存」 |

30 秒示范（两数之和）：

> 数组长度 n 最多 10^5，要求返回一组下标。暴力双重循环是 O(n²)，10^10 次比较在 1 秒限额下不可行；用哈希表把「找 target − x」变成 O(1) 平均查找，时间 O(n)、额外空间 O(n)。哈希最坏是 O(n)，但这里 key 是整数且分布均匀，实际不会退化；如果内存紧张、数组已排序，可以改用双指针把空间降到 O(1)。

这段话包含规模、复杂度、口径、边界和替代方案，比只报一个「O(n)」高一个层次。

### 1.2 复杂度能回答的三个问题

| 问题 | 复杂度给出的答案 | 工程含义 |
| --- | --- | --- |
| 数据翻倍会怎样 | O(n) 翻倍、O(n log n) 约 2.2 倍、O(n²) 四倍 | 决定容量规划与限流阈值 |
| 两个方案选哪个 | 比较增长阶，再看常数与内存 | 选型的第一道筛子，不是唯一标准 |
| 线上为什么慢 | 定位是算法级退化还是常数级问题 | 区分「复杂度选错」与「实现写错」 |

**边界**：复杂度只描述增长趋势，不描述绝对时间。O(n) 的算法如果每次迭代都随机访存，可能比 O(n log n) 的顺序访问还慢；O(n²) 在 n=100 时可能比 O(n log n) 快。所以复杂度是必要条件，不是充分条件。

### 1.3 小 n 时 O(n²) 反超 O(n)

渐进记号只在 n 足够大时成立。设算法 A 每次操作成本 100（总代价 `100n`），算法 B 每次成本 1（总代价 `n²/2`）：

| n | A：100n | B：n²/2 | 谁快 |
| --- | --- | --- | --- |
| 10 | 1,000 | 50 | B |
| 100 | 10,000 | 5,000 | B |
| 200 | 20,000 | 20,000 | 持平（交叉点） |
| 1,000 | 100,000 | 500,000 | A |
| 10,000 | 1,000,000 | 50,000,000 | A |

真实系统里因此有混合策略：TimSort 对不足 minRun 的 run 用插入排序（Java 的 minRun 为 16~32，Python 为 32~64；`java.util.TimSort` 的 `MIN_MERGE = 32`）；小 Map 用线性扫描可能比 TreeMap 的旋转更快。面试被问「为什么不用渐进更优的算法」时，先承认交叉点，再给常数与内存的解释，这比硬背复杂度更加分。

---

## 2. 渐进记号：O/Ω/Θ/o 的严格定义与误用

### 2.1 五个记号的定义

设 f(n)、g(n) 是正整数上的非负函数（CLRS 第 3 版第 3 章）：

| 记号 | 含义 | 形式化定义 | 直觉 |
| --- | --- | --- | --- |
| O(g) | 渐进上界 | ∃ c>0, n₀，∀ n≥n₀：0 ≤ f(n) ≤ c·g(n) | f 增长不快于 g |
| Ω(g) | 渐进下界 | ∃ c>0, n₀，∀ n≥n₀：0 ≤ c·g(n) ≤ f(n) | f 增长不慢于 g |
| Θ(g) | 紧确界 | 同时是 O(g) 和 Ω(g) | f 与 g 同阶 |
| o(g) | 严格上界 | ∀ c>0，∃ n₀，∀ n≥n₀：0 ≤ f(n) < c·g(n) | f 比 g 低一阶 |
| ω(g) | 严格下界 | ∀ c>0，∃ n₀，∀ n≥n₀：0 ≤ c·g(n) < f(n) | f 比 g 高一阶 |

立刻能用的推论：`2n+100 = Θ(n)`；`n = O(n²)` 但 `n² ≠ O(n)`；`n = o(n²)` 但 `n ≠ o(n)`；`n log n = ω(n)`。Θ 是等价类，`3n²+5n+7 = Θ(n²)`。

### 2.2 五个高频误用

| 误用 | 为什么错 | 正确说法 |
| --- | --- | --- |
| 「O 就是最坏」 | O 是增长上界，最坏是输入口径，两者正交 | 「最坏 O(n²)，平均 Θ(n²)，最好 Θ(n)」 |
| 「快排是 O(n log n)」 | 漏了最坏 Θ(n²) | 「平均 O(n log n)，最坏 O(n²)」 |
| 忽略常数与 n₀ | `1000n` 和 `n` 都是 O(n)，n=10 时差 1000 倍 | 工程上补一句常数来自哪里 |
| 纠结对数底 | `log₂n` 与 `ln n` 只差常数因子 | O(log n) 不区分底，但 `log²n` 不能混 |
| 把上界当紧界 | `n = O(n²)` 也对，但不是紧的 | 想表达「就是这么快」用 Θ |

面试里主动补口径——「平均 O(n log n)，最坏 O(n²)」——这一句就能区分背题和理解。

### 2.3 最好 / 平均 / 最坏 / 摊还

| 口径 | 定义 | 典型例子 | 需要概率假设 |
| --- | --- | --- | --- |
| 最好 | 规模 n 的输入中代价最小者 | 插入排序对已排序数组 Θ(n) | 否 |
| 最坏 | 规模 n 的输入中代价最大者 | 快排对有序数组 + 首元素 pivot Θ(n²) | 否 |
| 平均 | 按输入分布取期望 | 快排对随机排列 Θ(n log n) | 是（输入分布） |
| 摊还 | 一串操作的总代价除以操作数的最坏界 | ArrayList 连续 add 摊还 Θ(1) | 否（对序列取最坏） |

三个关键区别：

- **平均 vs 期望**：平均需要假设输入分布；期望通常指算法内部随机（如随机 pivot）。口语常混用，面试点一句「这里假设输入随机/哈希均匀」即可。
- **摊还 vs 平均**：摊还**不需要概率**。无论输入怎样，n 次操作的总代价不超过某个界，均摊到每次就是这个界。单次仍可能很慢。
- **最坏 vs 摊还**：最坏是单次上界，摊还是序列上界。ArrayList 单次 add 最坏 Θ(n)，摊还 Θ(1)。

同一结构不同操作可以并存：

| 操作 | 最好 | 平均/期望 | 最坏 | 摊还 |
| --- | --- | --- | --- | --- |
| 插入排序 | Θ(n) | Θ(n²) | Θ(n²) | — |
| 快排 | Θ(n log n) | Θ(n log n) | Θ(n²) | — |
| ArrayList#add | Θ(1) | Θ(1) | Θ(n)（扩容） | Θ(1) |
| HashMap#get | Θ(1) | Θ(1) | O(n)（全碰撞） | — |
| 并查集 find+union | — | — | — | O(α(n)) |

### 2.4 工程语境下的「说人话」

说「O(1)」通常指期望/摊还常数时间；说「O(n log n)」通常指平均或最坏同阶；说「空间 O(1)」通常指不计输入输出、额外空间常数，递归栈是否计入要单独说明。回答前补一句「我按平均情况说」或「最坏情况是」，后面所有结论都站得住。

---

## 3. 分析方法：从循环到递推

拿到一段代码，先按下面的路线选工具：

```mermaid
flowchart TD
    A[拿到代码/算法] --> B{有循环?}
    B -- 是 --> C["循环计数: 迭代次数 × 单次代价"]
    B -- 否 --> D{有递归?}
    D -- 是 --> E["写递推式 T(n)=aT(n/b)+f(n)"]
    E --> F{符合主定理?}
    F -- 是 --> G[套三种情况]
    F -- 否 --> H["递归树 / 代入法 / 特征方程"]
    D -- 否 --> I["O(1)"]
    C --> J["顺序相加 / 嵌套相乘"]
    G --> K[得到 Θ 界]
    H --> K
    J --> K
    K --> L["补空间: 递归栈 + 辅助结构"]
```

### 3.1 循环计数：数清楚迭代次数

| 写法 | 迭代次数 | 复杂度 |
| --- | --- | --- |
| `for (int i = 0; i < n; i++)` | n | Θ(n) |
| `for (int i = 0; i < n; i += 3)` | ⌈n/3⌉ | Θ(n) |
| `for (int i = 1; i < n; i *= 2)` | ⌊log₂n⌋+1 | Θ(log n) |
| `while (n > 0) n /= 2;` | ⌊log₂n⌋+1 | Θ(log n) |
| 内层从 i 开始 | n(n+1)/2 | Θ(n²) |

```java
// 统计 arr[i] + arr[j] == target 的下标对数（i < j），时间 Θ(n²)，空间 Θ(1)
static int countPairs(int[] arr, int target) {
    int count = 0;
    for (int i = 0; i < arr.length; i++)
        for (int j = i + 1; j < arr.length; j++)
            if (arr[i] + arr[j] == target) count++;
    return count;
}
```

内层从 `i+1` 开始，总比较次数 `n(n−1)/2`，仍是 Θ(n²)——复杂度看数量级，不看精确次数。

**边界**：循环体有 `break` 时看最坏能走多远。在无序数组里找第一个满足条件的元素，最好 O(1)、最坏 O(n)，不能因为「写了两层循环」就说 O(n²)。

### 3.2 嵌套循环：相乘还是相加

嵌套循环的总代价是各层迭代次数的乘积；内层次数依赖外层时要求和：

| 形态 | 总次数 | 复杂度 | 说明 |
| --- | --- | --- | --- |
| 两层都跑满 n | n² | Θ(n²) | 独立嵌套 |
| 内层从 i 开始 | n(n+1)/2 | Θ(n²) | 三角形状 |
| 内层枚举 i 的倍数 | ∑ n/i = n·Hₙ | Θ(n log n) | 调和级数，如埃氏筛 |
| 双指针左右收缩 | 左右指针各走 n 步 | Θ(n) | 内层 while 的总移动量有界 |

```java
// 有序数组两数之和：时间 Θ(n)，空间 Θ(1)
static int[] twoSumSorted(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l < r) {
        int sum = a[l] + a[r];
        if (sum == target) return new int[]{l, r};
        if (sum < target) l++; else r--;
    }
    return new int[]{-1, -1};
}
```

每个指针总共只移动 n 次，合计 Θ(n)。**分析嵌套时先问「每个元素/指针被访问了几次」，比数循环层数可靠。** 调和级数 `∑ n/i ≈ n ln n` 是「枚举倍数」为 O(n log n) 的原因。

### 3.3 递归树与主定理

分治算法先写递推式 `T(n) = aT(n/b) + f(n)`，再和 `n^{log_b a}` 比较（CLRS 第 4 章，a≥1、b>1）：

| 情况 | 条件 | 结果 | 直觉 |
| --- | --- | --- | --- |
| 1 | `f(n) = O(n^{log_b a − ε})`，某 ε>0 | `Θ(n^{log_b a})` | 叶子代价主导 |
| 2 | `f(n) = Θ(n^{log_b a})` | `Θ(n^{log_b a} log n)` | 每层代价相同，共 log n 层 |
| 3 | `f(n) = Ω(n^{log_b a + ε})` 且正则条件 `a·f(n/b) ≤ c·f(n)`（c<1） | `Θ(f(n))` | 根节点代价主导 |

| 递推式 | a, b, f(n) | 情况 | 结果 |
| --- | --- | --- | --- |
| 归并排序 `2T(n/2)+Θ(n)` | 2, 2, n | 2（n^{log₂2}=n） | Θ(n log n) |
| 二分查找 `T(n/2)+Θ(1)` | 1, 2, 1 | 2（n⁰=1） | Θ(log n) |
| Strassen `7T(n/2)+Θ(n²)` | 7, 2, n² | 1（n^{2.807}） | Θ(n^{2.807}) |
| 朴素分块矩阵乘 `8T(n/2)+Θ(n²)` | 8, 2, n² | 1（n³） | Θ(n³) |
| `2T(n/2)+Θ(n²)` | 2, 2, n² | 3（n² 主导） | Θ(n²) |
| `2T(n/2)+Θ(n log n)` | 2, 2, n log n | 标准三情况不覆盖 | 扩展形式得 Θ(n log² n) |

递归树（归并排序）：

```text
            n                 代价 n
         /     \
       n/2     n/2           代价 n
      /  \     /  \
    n/4  n/4 n/4  n/4        代价 n
     ...                       ...
   1 1 1 ... 1 1 1           共 n 个叶子，代价 n
```

每层总代价都是 n，共 log₂n + 1 层，所以 Θ(n log n)。递归树让你看到「代价集中在哪一层」，这正是主定理三种情况的分界。

**边界**：

- 主定理要求子问题规模完全相同（n/b）。`T(n)=T(n/3)+T(2n/3)+n` 这类不均匀划分不能用，要用递归树（该例为 Θ(n log n)）。
- 情况 3 的正则条件不能省，否则结论可能不成立。
- `f(n)` 落在情况 2、3 之间的缝隙（如 `n log n` 对 `n`）时，标准三情况不给答案，需要扩展形式或递归树。

### 3.4 代入法：先猜后证

代入法用来**证明**猜测的界。以 `T(n)=2T(n/2)+n` 猜 `O(n log n)`：

1. 假设所有 `m<n` 有 `T(m) ≤ c·m log m`；
2. 代入：`T(n) ≤ 2c·(n/2)log(n/2)+n = c·n log n − (c−1)n`；
3. 只要 `c ≥ 1`，就有 `T(n) ≤ c·n log n`，归纳成立；
4. 边界 `T(1)=1 ≤ c·1·log 1 = 0` 不成立——这是常见陷阱。令 `n₀=2` 只对 `n≥2` 归纳，或把边界写成 `T(1)=2`。

代入法也能证下界；猜错界时归纳会卡住，需要调整猜测（如从 `cn` 调到 `cn log n`）。

### 3.5 线性递推与特征方程

形如 `f(n)=a·f(n−1)+b·f(n−2)` 的线性齐次递推，用特征方程求闭式解，增长率由最大特征根决定。斐波那契的特征方程 `x²=x+1`，根为 `φ=(1+√5)/2≈1.618` 与 `ψ=(1−√5)/2≈−0.618`，通项 `F(n)=(φⁿ−ψⁿ)/√5`，所以 `F(n)=Θ(φⁿ)`——指数级，`F(100)≈3.5×10^20`，朴素递归算 F(100) 跑不完。

```java
public class Fib {
    static long calls;
    // 朴素递归：调用约 2F(n+1)-1 次，时间 Θ(φ^n)，栈空间 Θ(n)
    static long fib(int n) {
        calls++;
        return n < 2 ? n : fib(n - 1) + fib(n - 2);
    }
    // 记忆化：时间 Θ(n)，空间 Θ(n)
    static long fibMemo(int n, long[] memo) {
        if (n < 2) return n;
        if (memo[n] != 0) return memo[n];
        return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
    }
    public static void main(String[] args) {
        System.out.println(fib(25));                    // 75025
        System.out.println(calls);                      // 242785 = 2*F(26)-1
        System.out.println(fibMemo(90, new long[91]));  // 2880067194370816120
    }
}
```

用矩阵快速幂还能把第 n 项降到 Θ(log n)：

```text
[F(n+1) F(n)  ] = [1 1]^n
[F(n)   F(n-1)]   [1 0]
```

**边界**：`long` 在 F(93) 左右溢出（F(92)=7540113804746346429，F(93) 超出 `Long.MAX_VALUE`），工程上要 `BigInteger` 或取模——复杂度之外必须检查数值边界。

### 3.6 均摊 vs 平均 vs 概率期望

| 概念 | 假设 | 例子 | 结论 |
| --- | --- | --- | --- |
| 平均情况 | 输入服从某个分布 | 快排对随机排列 | Θ(n log n) |
| 期望 | 算法内部随机选择 | 随机 pivot 快排 | 期望 Θ(n log n)，最坏仍 Θ(n²) |
| 摊还 | 任意操作序列的最坏总代价 | ArrayList 连续 add | 摊还 Θ(1)，单次可 Θ(n) |
| 概率上界 | 随机化 + 集中不等式 | 快排超过 c·n log n 的概率 | 随 n 指数级变小 |

易混点：快排「平均 O(n log n)」在固定首元素 pivot + 有序输入时就是最坏情况；HashMap「平均 O(1)」依赖哈希均匀，攻击者可构造同哈希 key；并查集「近似 O(1)」是摊还界 `O(α(n))`，不是每次 find 都 O(1)。

---

## 4. 空间复杂度：不只是「用了几个数组」

### 4.1 递归栈深度是空间的一部分

递归算法的空间 = 辅助结构 + **递归深度 × 每帧大小**。很多人只数数组，漏掉栈。

| 算法 | 递归深度 | 额外空间 |
| --- | --- | --- |
| 朴素斐波那契 | n | Θ(n) 栈（时间却是指数） |
| 归并排序 | log n | Θ(n) 数组 + Θ(log n) 栈 |
| 快排 | 平均 log n，最坏 n | 平均 Θ(log n)，最坏 Θ(n) 栈 |
| 堆排序 | 迭代 | Θ(1) |
| DFS 遍历图 | 最坏 V | Θ(V) 栈 |

快排最坏栈深为 n 的原因：每次 pivot 把数组分成 1 和 n−1。工程上「先递归较短一侧，较长一侧循环处理」可把栈压到 O(log n)：

```java
// 时间平均 Θ(n log n)、最坏 Θ(n²)；栈深压到 O(log n)（partition 略）
static void quickSort(int[] a, int lo, int hi) {
    while (lo < hi) {
        int p = partition(a, lo, hi);
        if (p - lo < hi - p) {          // 先处理短的一侧
            quickSort(a, lo, p - 1);
            lo = p + 1;                 // 长的一侧循环，不压栈
        } else {
            quickSort(a, p + 1, hi);
            hi = p - 1;
        }
    }
}
```

**边界**：Java 默认线程栈约 512KB~1MB（`-Xss` 可调），每帧几十到几百字节，深度到 1 万~10 万就可能 `StackOverflowError`。递归深度 O(n) 且 n 可能 10^5 的写法，工程上要改迭代。

### 4.2 原地算法与辅助空间

「原地」通常指额外空间 O(1)（或 O(log n) 栈），允许修改输入；输出空间一般不计入。

| 算法 | 额外空间 | 是否原地 | 说明 |
| --- | --- | --- | --- |
| 冒泡/插入/选择排序 | O(1) | 是 | 只交换 |
| 堆排序 | O(1) | 是 | 迭代下沉 |
| 快排 | O(log n) 期望 | 近似原地 | 栈空间 |
| 归并排序 | O(n) | 否 | 合并需要缓冲 |
| 计数排序 | O(k) | 否 | k 是值域 |
| 双指针 | O(1) | 是 | 只移动下标 |

**边界**：空间口径要说明是否含输入/输出。「原地合并两个有序数组」额外 O(1)（从后往前填），「允许新建数组」则是 O(m+n)。

### 4.3 Java 对象开销：理论空间与实际内存的差距

64 位 HotSpot、开启压缩指针（堆小于约 32GB）时：

| 结构 | 近似大小 | 说明 |
| --- | --- | --- |
| 对象头 | 12 字节 | Mark Word 8 + 压缩类指针 4；按 8 字节对齐，最小对象 16 |
| 数组头 | 16 字节 | Mark 8 + 类指针 4 + 长度 4 |
| 引用 | 4 字节 | 压缩指针；未压缩时 8 |
| `int` | 4 字节 | 基本类型 |
| `Integer` | 16 字节 | 12 字节头 + 4 字节 value |
| `int[n]` | 16 + 4n（对齐到 8） | 连续存储，缓存友好 |
| `Integer[]` | 16 + 4n + 16n | 引用数组 + 每个元素独立对象 |
| `ArrayList<Integer>`（n 个） | 约 20n~24n | `Object[]` + n 个 Integer + 扩容余量 |
| `HashMap.Node` | 32 字节 | 头 12 + hash 4 + key/value/next 各 4，对齐到 32 |

```java
// 同样存 100 万个 0..999999，两种表示的内存差距约 5 倍
int[] primitive = new int[1_000_000];               // ≈ 4 MB
List<Integer> boxed = new ArrayList<>(1_000_000);
for (int i = 0; i < 1_000_000; i++) boxed.add(i);   // ≈ 20 MB+
```

**边界**：

- `Integer` 缓存只覆盖 −128~127，范围外每个值都是新对象。
- `HashMap<Integer,Integer>` 每条约 70 字节（32 字节 Node + 2×16 字节 Integer + 数组槽位）。
- 堆超过约 32GB 时压缩指针失效，引用变 8 字节、对象头变 16 字节，估算整体上调。
- JDK 9+ 字符串是紧凑字符串（Latin-1 每字符 1 字节），但每个 `String` 仍有对象头和 `byte[]`。

### 4.4 空间换时间的边界

| 手段 | 换来的时间 | 付出的空间 | 什么时候不该用 |
| --- | --- | --- | --- |
| 哈希表去重 | O(n²) → O(n) | O(n) | 内存受限、可外部排序 |
| 前缀和 | 区间求和 O(n) → O(1) | O(n) | 数据频繁修改（改用树状数组/线段树） |
| 记忆化 | 指数 → 多项式 | 状态数 × 每状态大小 | 状态空间爆炸 |

先估算 `n × 每元素字节数` 是否超过堆的 50%；超过就分块、外部排序或流式处理，而不是硬加缓存。

---

## 5. 摊还分析三法

### 5.1 聚合分析：先算总账，再除以操作数

聚合分析直接对 n 次操作的总代价求上界，再均摊到每次。经典例子是 k 位二进制计数器：每次 `increment` 从最低位翻转，遇到 0 变 1 就停。

| 位 | 每次 increment 翻转次数 | n 次总计 |
| --- | --- | --- |
| 第 0 位 | 每次都翻 | n |
| 第 1 位 | 每 2 次翻一次 | n/2 |
| 第 k 位 | 每 2^k 次翻一次 | n/2^k |
| 总计 | — | n + n/2 + … < 2n |

```java
public class BinaryCounter {
    private final int[] bits;    // bits[0] 最高位，bits[k-1] 最低位
    private long flips;
    BinaryCounter(int k) { bits = new int[k]; }
    void increment() {
        int i = bits.length - 1;
        while (i >= 0 && bits[i] == 1) { bits[i] = 0; flips++; i--; }
        if (i >= 0) { bits[i] = 1; flips++; }
    }
    public static void main(String[] args) {
        BinaryCounter c = new BinaryCounter(64);
        for (int i = 0; i < 1_000_000; i++) c.increment();
        System.out.println(c.flips);   // 1,999,993 < 2n，摊还 O(1)
    }
}
```

**边界**：聚合分析要求总代价好算。哈希扩容、并查集路径压缩这类「代价依赖历史状态」的场景，推导更繁琐，记账法/势能法更合适。

### 5.2 记账法：每次操作预存「信用」

给每种操作定一个摊还代价，多收的部分存成信用，支付未来昂贵操作的实际代价；只要信用始终非负，摊还界成立。以 2 倍扩容的动态数组为例：

| 操作 | 实际代价 | 收取的摊还代价 | 信用变化 |
| --- | --- | --- | --- |
| 普通插入（不扩容） | 1 | 3 | +2 |
| 扩容时插入（复制 m 个，容量 m→2m） | m + 1 | 3 | 用掉自上次扩容以来攒的 m 点支付复制，余额非负 |

从容量 m 扩到 2m 时要复制 m 个元素；自上一次扩容（m/2→m）以来插入了 m/2 次，每次攒 2 点，共 m 点，正好支付这次复制。所以 2 倍扩容下 n 次插入总代价 ≤ 3n，摊还 O(1)；1.5 倍扩容的复制更多（上界约 3n），记账额度要调高或改用聚合分析，但总量仍是 O(n)。

```java
import java.util.Arrays;
public class DynamicArray {
    private int[] data = new int[1];
    private int size;
    private long copied;                     // 累计复制元素数
    void add(int v) {
        if (size == data.length) {
            int old = data.length;
            int newCap = Math.max(old + (old >> 1), old + 1); // 1.5 倍，至少 +1
            data = Arrays.copyOf(data, newCap);
            copied += old;
        }
        data[size++] = v;
    }
    public static void main(String[] args) {
        DynamicArray a = new DynamicArray();
        for (int i = 0; i < 1_000_000; i++) a.add(i);
        System.out.println(a.copied);        // 约 2.1n~2.4n，和 O(n) 同阶
    }
}
```

注意 `old + (old >> 1)` 在 `old=1` 时等于 1，数组不会增长——这是整数截断的真实边界，所以必须 `Math.max(..., old + 1)`；JDK 的 `ArrayList#grow` 用 `ArraysSupport.newLength` 处理了同样的问题（见 5.4）。

### 5.3 势能法：把「历史积累」写成一个函数

定义势能函数 Φ(状态) ≥ 0，第 i 次操作的摊还代价 `ĉᵢ = cᵢ + Φ(Dᵢ) − Φ(Dᵢ₋₁)`。求和后中间项抵消：

```text
∑ ĉᵢ = ∑ cᵢ + Φ(Dₙ) − Φ(D₀) ≥ ∑ cᵢ    （Φ(Dₙ) ≥ 0, Φ(D₀)=0）
```

**栈**：push/pop 实际代价都是 1，取 Φ = 栈内元素个数。push 时 ΔΦ=+1，摊还 2；pop 时 ΔΦ=−1，摊还 0。

**2 倍扩容动态数组**：取 `Φ = 2·size − capacity`（空表令 Φ=0；此后容量最多半空，Φ 非负）。

| 场景 | 实际代价 | ΔΦ | 摊还代价 |
| --- | --- | --- | --- |
| 不扩容插入 | 1 | +2 | 3 |
| 扩容插入（size=capacity） | capacity + 1 | 2 − capacity | 3 |

扩容那次：扩容前 Φ=cap，扩容后 size=cap+1、capacity=2cap，Φ'=2(cap+1)−2cap=2，ΔΦ=2−cap，摊还 `(cap+1)+(2−cap)=3`。

**边界**：势能函数不唯一。1.5 倍扩容用同一个 `Φ=2·size−capacity` 就不成立——扩容那次的摊还是 `0.5·capacity+3`，不是常数，因为增长因子不是 2。这时改用聚合分析或记账法更直接：工具要匹配场景。

### 5.4 案例一：ArrayList#grow 为什么是摊还 O(1)

`ArrayList` 按 1.5 倍扩容，单次 add 最坏 O(n)，但 n 次 add 的总复制量是 O(n)，摊还 O(1)。源码锚点（OpenJDK 21，`java.util.ArrayList#grow`）：

```java
private Object[] grow(int minCapacity) {
    int oldCapacity = elementData.length;
    if (oldCapacity > 0 || elementData != DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
        int newCapacity = ArraysSupport.newLength(oldCapacity,
                minCapacity - oldCapacity, /* minimum growth */
                oldCapacity >> 1           /* preferred growth */);
        return elementData = Arrays.copyOf(elementData, newCapacity);
    } else {
        return elementData = new Object[Math.max(DEFAULT_CAPACITY, minCapacity)];
    }
}
```

三个关键点：

1. **增长因子是 1.5**：`oldCapacity >> 1` 是旧容量的一半，`ArraysSupport#newLength` 取 `old + max(minGrowth, prefGrowth)`；`ensureCapacity` 要求更多时按 `minGrowth` 走。
2. **首次 add 容量分两种**：无参 `new ArrayList<>()` 第一次 add 走 else 分支得到 10（`DEFAULT_CAPACITY`）；显式 `new ArrayList<>(0)` 的 `elementData` 是 `EMPTY_ELEMENTDATA`，第一次只扩到 1，之后按 1.5 倍增长。
3. **溢出保护**：`newLength` 发现 `prefLength` 溢出或超过 `SOFT_MAX_ARRAY_LENGTH`（`Integer.MAX_VALUE - 8`）时转 `hugeLength`；后者只在 `oldLength + minGrowth` 溢出为负数时抛 `OutOfMemoryError`，否则返回 `SOFT_MAX_ARRAY_LENGTH` 或实际需要的 `minLength`。真正因堆不足导致的 OOM 发生在随后的数组分配，而不是长度计算本身。

无参构造实测容量序列（反射读 `elementData.length`）：`10 → 15 → 22 → 33 → 49 → 73 → 109`，每步 `floor(1.5 × old)`，和源码一致。

```mermaid
sequenceDiagram
    participant U as add 调用
    participant A as ArrayList
    Note over A: capacity=4, size=4
    U->>A: add(x) 触发扩容
    A->>A: copy 4 个元素 → capacity=6
    Note over A: 本次 O(n)，之后 add 恢复 O(1)
    U->>A: 连续 add
    Note over A: 总复制 O(n)，摊还 O(1)
```

**复制总量**：增长因子为 r 时，总复制量上界约 `n·r/(r−1)`：r=2 → 2n，r=1.5 → 3n；1.5 倍实测约 2.4n（随最后一次扩容落点波动）。所以 1.5 倍的总复制更多，但内存浪费更少：

| 增长因子 | 总复制量（量级） | 峰值浪费 | 适用 |
| --- | --- | --- | --- |
| 1.5 | ≤ 3n（上界；实测约 2.4n） | ≤ 50% | Java ArrayList，内存敏感 |
| 2 | ≤ 2n（上界） | ≤ 100% | 复制成本敏感、内存充足 |

**边界**：

- 摊还 O(1) 不代表每次 add 都快。触发扩容的 add 要复制整个数组，n=1e7 时可能停顿几十毫秒；延迟敏感场景用 `new ArrayList<>(expectedSize)` 或 `ensureCapacity`。
- `ArrayList#add(index, e)` 的移动是 O(n)，且不摊还——每次插入都可能移动一半元素；只有尾部 add 享受扩容摊还。
- `Arrays.copyOf` 走 `System.arraycopy`，连续内存拷贝很快，但仍是 O(n) 的实际工作。

### 5.5 案例二：HashMap#resize 的摊还 O(1)

`HashMap` 容量按 2 倍扩容，每次 resize 搬迁 n 个元素（O(n)），但 n 次 put 的总搬迁量 O(n)，摊还 O(1)。源码锚点（`java.util.HashMap`）：

- `putVal`：插入后 `if (++size > threshold) resize();`
- `resize`：`newCap = oldCap << 1`、`newThr = oldThr << 1`。
- 搬迁利用「容量是 2 的幂」：元素要么留在原下标 `j`，要么移到 `j + oldCap`，只看 `(e.hash & oldCap)` 这一位，不重算 hash。
- `treeifyBin`：桶内链表过长时，若容量 `< MIN_TREEIFY_CAPACITY(64)` 先 `resize()`，否则转红黑树。

```java
// resize 的高低位拆分（省略树化分支）
if ((e.hash & oldCap) == 0) {   // 低位为 0：留在 j
    loTail.next = e;
} else {                         // 低位为 1：移到 j + oldCap
    hiTail.next = e;
}
```

容量与阈值（负载因子 0.75）：

| 容量 | 阈值 | 下次扩容时机 |
| --- | --- | --- |
| 16 | 12 | 第 13 个元素插入时 |
| 32 | 24 | 第 25 个 |
| 64 / 128 | 48 / 96 | 第 49 / 97 个 |

**为什么摊还 O(1)**：从 16 扩到 2^k，总搬迁量 `16+32+…+2^{k-1} < 2^k`；而触发到这一容量至少经过上一次阈值 `0.75·2^{k-1}` 次 put，所以 n 次 put 的总搬迁上界约 `(8/3)n`，摊还到每次是常数。

**边界**：

- 单次 put 仍可能 O(n)：触发 resize 的那次要搬所有元素。初始化给足容量（`new HashMap<>(expectedSize * 4 / 3 + 1)`）可避免运行期扩容。
- 扩容不是原地：要分配新数组、搬迁、旧数组等 GC，峰值内存约为稳态的 1.5 倍。
- 负载因子 0.75 是时间/空间折中。源码注释按泊松分布（λ≈0.5）估算，桶内 8 个节点的概率约 6×10⁻⁸，这是树化阈值取 8 的依据之一。
- 树化后单桶查询 O(log n)，但**整体最坏**仍按 O(n) 说：树化只在容量 ≥64 且桶长度足够时生效。

### 5.6 案例三：并查集，路径压缩 + 按秩合并 = O(α(n))

单独用路径压缩或按秩合并都只能到 O(log n) 级；两者合用，m 次操作的摊还代价是 O(m·α(n))，α 是反阿克曼函数，实际不超过 4。

```java
// find/union 摊还 O(α(n))，空间 O(n)
public final class UnionFind {
    private final int[] parent, rank;
    private int count;
    public UnionFind(int n) {
        parent = new int[n]; rank = new int[n]; count = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    // 路径减半（path halving），迭代写法避免深链爆栈
    public int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
    public boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (rank[ra] < rank[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;                 // 矮树挂到高树下
        if (rank[ra] == rank[rb]) rank[ra]++;
        count--;
        return true;
    }
    public boolean connected(int a, int b) { return find(a) == find(b); }
    public static void main(String[] args) {
        UnionFind uf = new UnionFind(10);
        uf.union(0, 1); uf.union(2, 3); uf.union(0, 2);
        System.out.println(uf.connected(1, 3)); // true
        System.out.println(uf.count);           // 7
    }
}
```

**为什么是 α(n)**：

| 优化组合 | 摊还复杂度 | 说明 |
| --- | --- | --- |
| 都不做 | O(n) 单次 | 可能退化成链 |
| 只按秩/按大小合并 | O(log n) | 树高有界 |
| 只路径压缩 | O(log n) 摊还 | 长期摊还，单次可能长 |
| 两者都用 | O(α(n)) | Tarjan 1975 给出上界；紧性由后续工作（如 Tarjan 1979）证明 |

α(n) 增长极慢，`α(n) ≤ 4` 对实际能遇到的 n 都成立（工程口语常说 4~5，量级一致）。工程上说「近似 O(1)」没问题，但面试要补「严格说是摊还 O(α(n))，不是最坏 O(1)」。

**边界**：递归版 find 在深链上可能栈溢出，用迭代；并查集只支持合并和连通性查询，不支持删除/分裂；rank 是合并启发式的上界，路径压缩后不更新也不影响正确性。

### 5.7 单调队列与双端队列的摊还

单调队列里每个下标最多入队一次、出队一次，整个滑动窗口过程 O(n)：

```java
static int[] maxSlidingWindow(int[] nums, int k) {
    int n = nums.length, idx = 0;
    int[] ans = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();    // 存下标，值单调递减
    for (int i = 0; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();      // 过期
        while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) dq.pollLast();// 维护单调
        dq.offerLast(i);
        if (i >= k - 1) ans[idx++] = nums[dq.peekFirst()];
    }
    return ans;
}
```

两个 while 看似可能走很多步，但每个下标最多入队/出队各一次，总执行次数 ≤ 2n，合计 O(n)、额外空间 O(k)。`ArrayDeque` 本身是循环数组，扩容也是摊还 O(1)；注意它不允许 `null`。

### 5.8 摊还的失效场景

摊还 O(1) 是长期平均，不是每次都快。以下场景必须看单次最坏：

| 场景 | 为什么摊还不够 | 对策 |
| --- | --- | --- |
| 实时系统/低延迟 SLA | 一次 resize 可能停顿几十毫秒 | 预分配、分代扩容、增量搬迁 |
| 持久化/可回滚结构 | 摊还假设状态只前进，回滚破坏信用 | worst-case 结构或持久化版本 |
| 并发容器 | 扩容需协助搬迁，单线程可能被拖住 | `ConcurrentHashMap#helpTransfer` 把停顿摊到多线程 |
| 交互式 UI | 一次卡顿用户可感知 | 分帧处理，避免主线程大扩容 |

---

## 6. 下界与不可能性

### 6.1 比较排序的下界：Ω(n log n)

任何**基于比较**的排序，最坏至少 Ω(n log n) 次比较。决策树证明：

1. n 个互异元素有 n! 种排列，算法必须能区分每一种，决策树至少有 n! 个叶子。
2. 每次比较只有两个结果，深度 h 的二叉树最多 2^h 个叶子。
3. 所以 `2^h ≥ n!`，`h ≥ log₂(n!)`。
4. 由 Stirling 公式 `log₂(n!) = n log₂n − n log₂e + O(log n) = Ω(n log n)`。

归并/堆排序的 O(n log n) 已渐进最优；快排平均最优，最坏退化。

**边界**：下界假设元素互异。有大量重复时不同排列数变少，下界随之降低（全部相等时比较排序可 O(n) 完成）；此时应按「不同排列数」重算。计数/基数/桶排序利用值域或位结构，绕开比较模型，不算违反下界。

### 6.2 基于比较的查找下界：Ω(log n)

n 个有序元素做比较查找，决策树有 n+1 种结果（命中 n 个位置之一，或不存在），深度 h 满足 `2^h ≥ n+1`，所以 `h ≥ ⌈log₂(n+1)⌉ = Ω(log n)`。二分查找达到这个界。哈希表用「计算下标」代替比较，绕开比较模型，所以平均 O(1)，但失去顺序，范围查询仍要 O(n) 或依赖树/跳表。

### 6.3 3SUM 猜想：一句话版本

3SUM（n 个数中找三数之和为 0）目前最好的算法接近 O(n²)，**猜想**不存在 O(n^{2−ε}) 的算法（任意 ε>0）。这是「细粒度复杂度」的核心猜想，源于 Gajentaan 与 Overmars 1995 年的工作，**不是已证明的定理**；很多几何/图论问题可归约到 3SUM，因此它成立会推出一批二次下界。面试里说「三数之和通常只能 O(n²) 或略优」即可。

### 6.4 下界的工程意义

| 下界 | 适用范围 | 工程启示 |
| --- | --- | --- |
| 排序 Ω(n log n) | 比较模型 | 要更快用非比较排序，或避免全排序（Top-K 用堆） |
| 查找 Ω(log n) | 比较模型 | 哈希平均 O(1)，但失去顺序 |
| 3SUM 猜想 Ω(n²) | 3SUM 及归约问题 | 不要期待「巧妙 O(n log n)」的三数之和 |

下界帮你判断优化方向是否根本不可能。面试官要求「比较排序做到 O(n)」时，正确回答是「比较模型下不可能，除非利用值域或额外假设」。

---

## 7. 工程视角：常数、缓存与 n 的规模

### 7.1 常数因子与缓存局部性

同样是 O(n)，顺序访问数组和指针追逐链表的实际耗时可能差几倍到十几倍，因为 CPU 缓存和预取器偏爱连续内存。

| 存储层次 | 典型延迟（数量级） | 说明 |
| --- | --- | --- |
| L1 cache | ~1 ns（约 4 周期） | 命中率最高 |
| L2 cache | ~4 ns | 每核私有 |
| L3 cache | ~15~20 ns | 多核共享 |
| 主存 DRAM | ~80~120 ns | 一次 cache line 64 字节 |

数组遍历一次 cache line 装入 16 个 int，后续 15 次几乎免费；链表每个节点一次随机访问，无法预取。所以 n 大时「O(n) 的 LinkedList 遍历」常常输给「O(n) 的 ArrayList 遍历」数倍。更多细节见 [存储层次与 CPU 缓存](../computer-fundamentals/storage-hierarchy-and-cache.md)。

**边界**：小 n 能全部放进 L1/L2 时差距不明显；`Integer[]` 比 `int[]` 多一层间接，装箱的成本首先是缓存成本；多线程下的伪共享属于缓存层面的常数问题。

### 7.2 n 的规模分级：1e6 / 1e7 / 1e8 的秒级经验

经验值：Java 每秒约 10^8~10^9 次简单操作，再结合内存带宽和常数打折。

| n | O(n) | O(n log n) | O(n²) | 说明 |
| --- | --- | --- | --- | --- |
| 10^4 | 微秒级 | 微秒级 | 10^8，约 0.1~1 秒 | 暴力可接受 |
| 10^5 | 毫秒级 | 毫秒级 | 10^10，10 秒以上 | 需要 O(n log n) |
| 10^6 | ~1~10 ms | ~20~100 ms | 10^12，不可行 | 常见上限 |
| 10^7 | ~10~100 ms | ~0.3~1 s | 不可行 | O(n log n) 边缘 |
| 10^8 | ~0.3~1 s | 3~10 s | 不可行 | 只能 O(n)，注意内存 |

「1 秒限额」反推：n ≤ 10^8 只允许 O(n) 或常数极小的 O(n log n)；n ≤ 10^6 时 O(n log n) 安全；n ≤ 10^4 时 O(n²) 可能过；n ≤ 500 时 O(n³) 勉强。数字依赖 JVM、CPU、内存带宽和常数，实测优先于估算。

### 7.3 O(n log n) 比 O(n) 慢的真实案例

回顾 1.3 的 `100n` vs `n²/2`，交叉点在 n=200。真实系统里的例子：

| 场景 | 高阶算法 | 低阶算法 | 策略 |
| --- | --- | --- | --- |
| 小数组排序 | 归并/快排 | 插入排序 | TimSort 对不足 minRun（Java 16~32）的 run 用插入排序 |
| 小 Map | TreeMap O(log n) | 数组/链表线性扫描 | 元素少时线性扫描常数更小 |
| Top-K | 全排序 O(n log n) | 堆 O(n) 建堆 + k log n | k 很小时堆明显更优 |
| 字符串查找 | KMP O(n+m) | 朴素 O(nm) | 短串、随机文本时朴素常数更小 |

不要因为渐进更优就无脑上复杂结构：先看 n 的典型值和常数，再为极端情况兜底（introsort 小段切插入排序、递归过深切堆排）。

### 7.4 JIT 与 GC 对实测的影响

Java 微基准极易被 JIT、解释执行、GC 和死代码消除误导；测趋势可以，测纳秒级差异必须用 JMH。

- **分层编译**：解释器 → C1 → C2，方法跑够次数才优化；预热前测的是解释器性能。
- **逃逸分析/标量替换**：对象没逃逸时可能被拆成字段甚至消除，`new` 不等于分配。
- **死代码消除**：结果没人用，整个循环可能被删掉，测得「太快」。
- **常量折叠/循环展开**：常数输入下编译器可能提前算出结果。
- **GC**：分配速率高时停顿污染尾延迟；吞吐和 P99 是两件事。

用 [JMH](https://openjdk.org/projects/code-tools/jmh/) 写基准，设置 `@Warmup`、`@Fork`、`@BenchmarkMode`，用 `Blackhole` 消费结果；不要用 `System.currentTimeMillis()` 包一段代码就下结论。

### 7.5 实测复杂度：倍增法

不确定是 O(n) 还是 O(n log n) 时，测 n 和 2n 的耗时比：O(1) 约 1、O(log n) 略大于 1、O(n) 约 2、O(n log n) 约 2.1~2.3、O(n²) 约 4、O(n³) 约 8。取 n=10^4、2×10^4、4×10^4……，预热后多次取中位数，计算 `log(T(2n)/T(n))/log 2`，斜率接近几就是几阶。n 太小时常数和缓存主导，太大时 GC 和带宽主导，取中间线性段拟合。

---

## 8. 复杂度陷阱清单

### 8.1 字符串拼接：循环里 `+=` 是 O(n²)

`s += x` 每次都创建新字符串并复制已有内容，n 次拼接的总复制量 O(n²)；`StringBuilder` 是 O(n)。字节码证据（`javap -c`）：

```text
26: invokedynamic #9, 0  // InvokeDynamic #0:makeConcatWithConstants:(String,String)String
31: astore_1
```

JDK 9+ 用 `StringConcatFactory` 的 `invokedynamic` 实现拼接，但**每次循环仍生成新 String**，把已累积的字符串和新片段复制一遍；第 i 次复制 i 个字符，总计 O(n²)。

```java
// 反例：O(n²)
static String bad(String[] parts) {
    String s = "";
    for (String p : parts) s += p;
    return s;
}
// 正例：O(n)（均摊），预设容量避免扩容
static String good(String[] parts) {
    int total = 0;
    for (String p : parts) total += p.length();
    StringBuilder sb = new StringBuilder(total);
    for (String p : parts) sb.append(p);
    return sb.toString();
}
```

`StringBuilder` 的扩容也是摊还 O(1)：`AbstractStringBuilder#newCapacity` 走 `ArraysSupport.newLength(oldLength, growth, oldLength + (2 << coder))`，大致 2 倍增长。

**边界**：固定数量的拼接（`a + b + c`）会合并成一次 `makeConcatWithConstants`，O(总长度)；只有循环/动态次数才退化成 O(n²)。`String.join`、`StringJoiner` 内部用 StringBuilder，是 O(n)。

### 8.2 HashMap 最坏 O(n)：碰撞、树化与哈希攻击

HashMap 的 O(1) 是平均/期望；哈希退化时最坏 O(n)，树化后单桶 O(log n)，整体仍按最坏 O(n) 表述。

- 下标 `(n−1) & hash`，容量是 2 的幂；哈希扰动 `h ^ (h >>> 16)` 让高位参与。
- 桶内先链表，长度超过阈值（源码 `binCount >= TREEIFY_THRESHOLD - 1`，即第 9 个节点插入时）尝试树化。
- 树化前检查容量：`table.length < 64` 时先 `resize()`，不树化（`treeifyBin`）。
- 树化后查询 O(log n)，删除/扩容后桶太小会退化为链表（`UNTREEIFY_THRESHOLD = 6`）。

```java
public class HashCollision {
    public static void main(String[] args) {
        // String 的 hashCode 只由字符决定："Aa" 与 "BB" 同哈希
        System.out.println("Aa".hashCode());   // 2112
        System.out.println("BB".hashCode());   // 2112
    }
}
```

**边界与安全**：

- 哈希攻击（hash flooding）：Web 参数、JSON key 由外部控制时，攻击者可构造大量同哈希字符串，把 O(1) 打成 O(n)，造成 CPU DoS。防御：限制单请求参数数量/长度、避免把不可信输入直接作为 HashMap key、必要时用带随机种子的自定义哈希。
- 树化不是万能：`hashCode` 相同且 key 不实现 `Comparable` 时，树内用 `tieBreakOrder` 排序，仍能 O(log n) 查找，但插入/删除比较成本更高。
- 可变对象做 key：插入后修改参与 `hashCode` 的字段会「找不到」自己——这是正确性问题，常与哈希退化一起被问。

### 8.3 循环里的线性操作

把 O(n) 操作放进 O(n) 循环，整体就是 O(n²)，这类代码在 CR 里最常见：

| 反例 | 每次代价 | 总代价 | 修复 |
| --- | --- | --- | --- |
| `for (x : list) if (set.contains(x))` 且 set 是 List | O(n) | O(n²) | 改用 HashSet |
| `for (i...) list.remove(0)` | O(n) 搬移 | O(n²) | ArrayDeque / 倒序删 / Iterator |
| `for (i...) linkedList.get(i)` | O(n) 遍历 | O(n²) | Iterator / for-each |
| 循环里每次 `sb.toString()` | O(n) 复制 | O(n²) | 循环外只 toString 一次 |
| 循环里 `str.split(regex)` | 每次编译 Pattern | O(n·m) | 预编译 Pattern |
| 双层循环里 `list.contains` | O(n) | O(n³) | 建索引/哈希 |

```java
// 反例：ArrayList#remove(int) 每次搬移，整体 O(n²)
while (!list.isEmpty()) list.remove(0);
// 正例：双端队列头删 O(1)（摊还）
Deque<Integer> dq = new ArrayDeque<>(list);
while (!dq.isEmpty()) dq.pollFirst();
```

**边界**：`LinkedList#removeFirst` 是 O(1)，但 `LinkedList#get(i)` 是 O(n)；不要因为「链表插入删除 O(1)」就以为所有操作都 O(1)。`ArrayList#removeIf` 一次 O(n) 完成，比循环里逐个 remove 好。

### 8.4 Stream 的装箱与惰性求值

`Stream<Integer>` 的每个元素都可能装箱；大数据量求和/过滤用 `IntStream`/`LongStream` 避免中间结果装箱和 GC 压力。

```java
// 从 List<Integer> 出发：数据源本身已装箱，中间结果仍可避免再装箱
long sum = list.stream().mapToInt(Integer::intValue).filter(x -> x % 2 == 0).sum();
// 从 int[] 出发：全程无装箱
int[] arr = {1, 2, 3, 4};
int sum2 = Arrays.stream(arr).filter(x -> x % 2 == 0).sum();
```

**边界**：`parallelStream()` 不是免费的，n 小或操作极轻时可能更慢，默认 ForkJoinPool 公共池还可能和其他任务互相影响；Stream 是惰性的，没有终止操作不会执行；`Stream.toList()`（JDK 16+）返回不可变列表，和 `Collectors.toList()` 的可变性不同。

### 8.5 其他常见坑

| 坑 | 复杂度/后果 | 说明与修复 |
| --- | --- | --- |
| `String.substring`（JDK 7u6+） | O(n) 复制 | 大字符串截小段要注意内存 |
| 正则灾难性回溯 | 指数级 | `(a+)+$` 对长串可能爆炸；限制输入、用 possessive/原子组 |
| `Arrays.asList` / `List.of` | 固定大小 / 不可变 | 修改抛异常；`List.of` 不能存 null |
| 递归求斐波那契 | O(φⁿ) | 记忆化/迭代 |
| 双重循环里的 `Math.pow` | 常数大 | 预计算/递推 |

---

## 9. 复杂度口述与追问

### 9.1 为什么 HashMap 是 O(1)

> 平均/期望 O(1)，最坏 O(n)。HashMap 用扰动后的哈希值和 `(n−1) & hash` 定位桶，容量是 2 的幂，定位常数时间；默认负载因子 0.75 让每个桶平均元素数小于 1；扩容 2 倍增长，n 次 put 的总搬迁 O(n)，摊还 O(1)。边界是哈希退化：大量 key 落同一桶会退化成链表 O(n)，JDK 8 起在容量 ≥64 且桶长度超过 8 时树化，单桶降到 O(log n)，但整体最坏仍按 O(n) 说；外部可控 key 还要防哈希攻击。

追问点：为什么容量是 2 的幂（`(n−1)&hash` 快、扩容只看一位）；负载因子 0.75（空间/碰撞折中）；树化阈值 8、退化 6（留缓冲，避免反复转换）；树化前检查 64（小表扩容更划算）。

### 9.2 为什么并查集近似 O(1)

> 严格说是摊还 O(α(n))，α 是反阿克曼函数，实际不超过 4。路径压缩让查过的节点直接挂到根附近，按秩合并保证树高不失控；Tarjan 1975 给出两者合用的 m 次操作总代价 O(m·α(n)) 的上界，紧性由后续工作（如 Tarjan 1979）证明。单次 find 仍可能沿长链走，所以不是最坏 O(1)；只做一种优化只能到 O(log n) 级。

追问：路径压缩会不会破坏 rank（不会，rank 只是合并启发式上界）；为什么不用递归（深链爆栈）；并查集能删除吗（不能，只支持合并）。

### 9.3 为什么快排最坏 O(n²) 还在用

> 平均/期望 O(n log n)，常数小、原地、缓存友好。最坏 O(n²) 出现在每次划分极不均衡（已排序 + 固定首元素 pivot），工程上用随机 pivot、三数取中、三路划分（大量重复）缓解；C++ 的 introsort 在递归过深时切堆排序兜底。Java 对基本类型用 dual-pivot quicksort（快、不稳定），对对象用 TimSort（稳定、最坏 O(n log n)），按场景分工。业务对最坏延迟敏感或要求稳定时，应选归并/堆排序。

追问：快排为什么缓存友好（顺序扫描、原地交换）；三路划分解决什么（大量重复元素退化）；快排稳定吗（不稳定）。

### 9.4 什么时候不该用

| 选择 | 不该用的场景 | 更好的选择 |
| --- | --- | --- |
| 哈希表 | 需要范围查询、有序遍历、内存紧张 | TreeMap / 跳表 / 排序数组 |
| 全排序 | 只要 Top-K | 堆 O(n log k) / 快速选择平均 O(n) |
| 递归 | 深度可能 O(n)、栈受限 | 迭代 + 显式栈 |
| 摊还结构 | 硬实时、单次延迟有上限 | 预分配 / 增量式结构 |
| 并行流 | n 小、任务轻、共享 ForkJoinPool | 串行循环 / 专用线程池 |
| 记忆化 | 状态空间爆炸、命中率低 | 自底向上 DP / 剪枝 |

---

## 高频追问集

**Q1：O 和 Θ 的区别？**
O 是渐进上界（可松），Θ 是紧确界（上下界同阶）。口语常把 O 当 Θ 用；严格场景（证明、论文）要区分。`2n+1` 是 O(n²) 也是 Θ(n)，但说「Θ(n²)」就错了。

**Q2：「快排是 O(n log n)」对吗？**
不严谨。平均/期望 Θ(n log n)，最坏 Θ(n²)。随机化只降低最坏发生的概率，不改变最坏界。

**Q3：最好、最坏、平均、摊还的区别？**
前三个是对输入/分布取的口径，摊还是对操作序列总代价取最坏再均摊；摊还不需概率假设。ArrayList add 单次最坏 O(n)、摊还 O(1)。

**Q4：为什么动态数组扩容是 O(1) 摊还？**
按 2 倍（或 1.5 倍）增长，n 次插入总复制量 O(n)（2 倍上界约 2n，1.5 倍上界约 3n、实测约 2.4n），均摊到每次是常数；单次触发扩容仍 O(n)。

**Q5：HashMap 扩容后元素位置为什么要么不变，要么加 oldCap？**
容量是 2 的幂，下标 `(2n−1)&hash` 比 `(n−1)&hash` 多考虑一位；该位为 0 留在 j，为 1 移到 j+oldCap。不需要重算 hash，也避免了 JDK 7 头插的并发死链问题（JDK 8 改尾插 + 高低位拆分）。

**Q6：为什么负载因子 0.75、树化阈值 8？**
0.75 是空间/碰撞折中；源码注释按泊松分布（λ≈0.5）估算，桶内 8 个节点的概率约 6×10⁻⁸，足够罕见；退化阈值 6 留缓冲，避免频繁转换。

**Q7：为什么并查集近似 O(1)？**
路径压缩 + 按秩合并，m 次操作 O(m·α(n))，α 反阿克曼，实际 ≤4；是摊还界，单次可能长；只做一种优化是 O(log n) 级。

**Q8：比较排序为什么突破不了 Ω(n log n)？**
决策树至少 n! 个叶子，二叉树叶子上限 2^h，h ≥ log₂(n!) = Ω(n log n)。只对比较模型成立；计数/基数排序利用值域绕开。

**Q9：为什么循环里 `s += x` 慢？**
每次生成新 String 并复制已累积内容，总复制 O(n²)；StringBuilder 追加摊还 O(1)，最后 toString 一次 O(n)。JDK 9+ 虽用 invokedynamic，循环语义不变。

**Q10：递归的空间复杂度怎么算？**
辅助结构 + 递归深度 × 帧大小。快排平均 O(log n)、最坏 O(n)；归并 O(n) 数组 + O(log n) 栈；先短后长可把快排栈压到 O(log n)。

**Q11：摊还 O(1) 能保证低延迟吗？**
不能。摊还是长期平均，单次可能 O(n)（扩容搬迁）。硬实时/低延迟要预分配、增量搬迁或换 worst-case 结构；ConcurrentHashMap 的协助扩容是把停顿摊到多线程的例子。

---

## 参考资料

- Thomas H. Cormen 等，《算法导论》第 3 版：第 3 章「函数的增长」、第 4 章「分治策略」（主定理、代入法）、第 17 章「摊还分析」（聚合/记账/势能）。
- Robert E. Tarjan, *Efficiency of a Good But Not Linear Set Union Algorithm*, JACM, 1975 —— 并查集 O(m·α(n)) 上界的出处；紧性下界见 Tarjan, *A Class of Algorithms Which Require Nonlinear Time to Maintain Disjoint Sets*, JCSS, 1979。
- Daniel D. Sleator, Robert E. Tarjan, *Amortized Efficiency of List Update and Paging Rules*, CACM, 1985 —— 摊还分析的系统化表述。
- Anka Gajentaan, Mark H. Overmars, *On a Class of O(n²) Problems in Computational Geometry*, Computational Geometry, 1995 —— 3SUM 及其归约的早期来源。
- OpenJDK 21 源码（`java.base`）：
  - `java.util.ArrayList#grow`、`#ensureCapacity`
  - `jdk.internal.util.ArraysSupport#newLength`、`#hugeLength`
  - `java.util.HashMap#putVal`、`#resize`、`#treeifyBin`
  - `java.lang.AbstractStringBuilder#newCapacity`
  - `java.util.TimSort`（`MIN_MERGE = 32`）
- Java SE 21 API 文档：[`ArrayList`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html)、[`HashMap`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html)、[`StringBuilder`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html)。
- [OpenJDK JMH](https://openjdk.org/projects/code-tools/jmh/) —— Java 微基准测试工具。
- 本库关联文档：[存储层次与 CPU 缓存](../computer-fundamentals/storage-hierarchy-and-cache.md)、[Java 集合常见面试题总结](../backend/java/collections/summary.md)、[数组、链表与双指针](arrays-linked-lists-and-two-pointers.md)、[排序与选择](sorting-and-selection.md)、[哈希表与设计](hash-tables-and-design.md)、[高级数据结构](advanced-data-structures.md)。

---

## 附：一页速记

**三个公式**

```text
主定理：T(n)=aT(n/b)+f(n)，对比 n^(log_b a)
  小于 → Θ(n^(log_b a))；等于 → Θ(n^(log_b a) log n)；大于（且正则）→ Θ(f(n))
扩容总代价（增长因子 r）：上界 ≈ n·r/(r−1)
  r=2 → 2n；r=1.5 → 3n（实测约 2.4n）；都摊还 O(1)
并查集：路径压缩 + 按秩合并 → m 次操作 O(m·α(n))，α(n) ≤ 4（口语 4~5）
```

**三张表**

| 口径 | 回答的问题 | 例子 |
| --- | --- | --- |
| 最坏 | 单次最差多少 | 快排 O(n²) |
| 平均/期望 | 典型输入/随机化下多少 | 快排 O(n log n) |
| 摊还 | 一串操作均摊多少 | ArrayList add O(1) |

| 结构/操作 | 平均 | 最坏 | 空间 |
| --- | --- | --- | --- |
| ArrayList#add | O(1) | O(n) | O(n) |
| ArrayList#add(i) | O(n) | O(n) | O(n) |
| HashMap#get/put | O(1) | O(n) | O(n) |
| 并查集 find/union | O(α(n)) 摊还 | O(n) | O(n) |
| 单调队列 | O(1) 摊还 | O(n) | O(k) |

| n 规模 | 可行复杂度（1 秒级） |
| --- | --- |
| 10^4 | O(n²) 勉强 |
| 10^5 | O(n log n) |
| 10^6 | O(n log n) 安全 |
| 10^7 | O(n log n) 边缘 |
| 10^8 | O(n) 且注意内存 |

**五句话**

1. 复杂度先问「n 是什么、多大、什么分布」，再报「时间/空间 + 口径」。
2. O 是上界、Θ 是紧界；口语用 O，面试补一句「平均还是最坏」。
3. 摊还 O(1) 不是每次 O(1)：扩容那一次仍是 O(n)，低延迟场景要预分配。
4. 常数、缓存、装箱、GC 能把同阶算法的实际差距拉到数倍，实测用 JMH。
5. 下界只约束模型：比较排序绕不开 Ω(n log n)，但计数/基数/哈希可以绕开比较。
