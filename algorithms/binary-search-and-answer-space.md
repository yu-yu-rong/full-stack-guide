# 二分查找与二分答案：边界模板与可判定性

> 一句话概括：二分查找不是「有序数组里找数」的技巧，而是「在单调谓词上找第一个为真的位置」；
> 把这句话想清楚，闭区间/左闭右开、lower_bound/upper_bound、旋转数组、二分答案就都是同一个模板的不同填法。

预计阅读时间：大约 80 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

版本基线：以 JDK 21 为基线（JDK 25 为当前最新 LTS），示例统一用 Java 21 编译运行，源码锚点对照 OpenJDK 21（Corretto 21.0.6）的 `src.zip`；文中所有算法断言都在本机 JDK 21 上与暴力解做过随机对照，源码行号以该版本为准。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚开始刷题 | 1.1、2.1~2.4、4.1~4.4、第 8 章 | 能默写两套模板、六组边界自检不翻车 |
| 中级 / 日常开发 | 第 2、3 章，4 全部，5.1~5.4 | 循环不变式、标准库返回值约定、二分答案三条件 |
| 高级 / 准备面试 | 1.2~1.4、2.5~2.6、3.1~3.5、5.5、第 6 章 | 谓词统一视角、溢出与浮点边界、三分法失效条件 |
| 资深 / 做工程判断 | 1.4、3.6、第 7 章、第 9 章 | 缓存与分支预测代价、阈值标定、如何向面试官讲不变式 |

目录：

1. 本质：排除一半，以及「第一个为真的位置」
2. 两套模板与循环不变式
3. Java 标准库里的二分
4. 经典变体：七道题的解构
5. 二分答案：把最优化转成判定
6. 三分法与单峰
7. 工程中的二分
8. 边界与翻车清单
9. 面试口述
- 高频追问集
- 参考资料
- 附：一页速记

---

## 1. 本质：排除一半，以及「第一个为真的位置」

### 1.1 从猜数字开始：每一步都要「排除一半」

**结论**：二分查找的全部威力来自一句话——**每次比较之后，候选集合必须缩小到原来的一半（或更少）**。做到这一点，n 个候选最多比较 `⌈log₂(n+1)⌉` 次；做不到，就只是「看起来像二分」。

**机制**：猜 1~100 的数字，每次猜中点，最坏 7 次。因为 6 次最多区分 `2⁶ = 64` 种结果，不够覆盖 100 个候选；7 次能覆盖 128 种，够了。这不是巧合，而是信息论下界：每次比较只有「小于/等于/大于」三种结果，但二分的比较被设计成只有两种走向（往左或往右），所以第 k 次比较后最多剩 `n / 2ᵏ` 个候选。

10 个候选 4 次、1000 个 10 次、100 万个 20 次、10 亿个 30 次——这就是 `⌈log₂(n+1)⌉` 的直观含义。

**边界与代价**：「每次排除一半」要求**能随机访问中点**。链表没有下标，取中点要走 n/2 步，二分立刻退化成 O(n)（见 3.4）。同样，二分要求数据**已经有序**；维护有序的插入成本是 O(n)，所以「先排序再反复二分」只在查询次数足够多时才划算。

**实践与追问**：为什么哈希表 O(1) 查找没有取代二分？因为哈希只能回答「等值存在吗」，回答不了「第一个 ≥ x 的是谁」「区间内有多少个」这类**顺序问题**。数据库索引、日志按时间定位、限流阈值搜索，问的都是后者。

### 1.2 统一视角：单调谓词上的第一个 true

**结论**：所有二分变体都可以写成同一个问题——给定下标域 `[0, n]` 和一个谓词 `P(i)`，若 `P` 单调（一旦为真就一直为真），求**最小的使 `P(i)` 为真的 i**。

**机制**：以数组 `[1, 3, 3, 5, 7, 9, 11]` 为例，两种最常见的谓词剖面如下：

```text
索引 i   :   0    1    2    3    4    5    6
a[i]     :   1    3    3    5    7    9   11
──────────────────────────────────────────────
P(i)=a[i]>=5 :  F    F    F    T    T    T    T
                            ▲
                    第一个 true → lower_bound(5) = 3

Q(i)=a[i]> 5 :  F    F    F    F    T    T    T
                                 ▲
                        第一个 true → upper_bound(5) = 4
```

一旦把问题写成「第一个 true」，模板就固定了：**保持 `P` 在左端点外为假、在右端点处为真，每次看中点，真就收缩右界、假就收缩左界，最后左右相遇处就是答案。** 具体到不同题目，只需要换谓词：

| 问题 | 谓词 `P(i)` | 答案 |
| --- | --- | --- |
| 查找 target 是否存在 | `a[i] >= target` | 第一个 ≥ 的位置，再校验 `a[ans] == target` |
| 第一个等于 target | `a[i] >= target` | 同上（校验通过即是） |
| 最后一个等于 target | `a[i] > target` | 第一个 > 的位置减 1 |
| 插入位置 | `a[i] >= target` | 第一个 ≥ 的位置（可能等于 n） |
| 旋转数组找最小值（无重复） | `a[i] <= a[n-1]` | 第一个「回到未旋转段」的元素 |
| 山脉数组找峰值（相邻互异） | `a[i] > a[i+1]`（`a[n] = -∞`） | 第一个下降的位置 |
| 二分答案（最小化） | `feasible(x)` | 第一个可行的 x |
| 二分答案（最大化） | `!feasible(x)` | 最后一个可行 = 第一个不可行减 1 |

这张表是本文的骨架。第 4、5 章的所有题，都只是在填「谓词」这一列。

### 1.3 二分的三个前提

| 前提 | 含义 | 违反后的表现 |
| --- | --- | --- |
| 单调性 / 有序性 | 存在一个方向，使得谓词一旦为真就不再变假 | 结果时对时错，取决于数据分布（最常见根因） |
| 随机访问 | 能以 O(1) 取到任意中点 | 链表上退化为 O(n)，不如直接线性扫 |
| 可判定 | `P(mid)` 能在可接受代价内算出来 | 判定本身 O(n)，总复杂度变成 O(n log W) |

**边界与代价**：三个前提里，**单调性最容易被悄悄破坏**。排序后忘了去重不影响单调，但「按某个业务字段排序、却按另一个字段二分」、浮点误差导致 `P` 在边界抖动、判定函数写得不是真正单调（例如贪心 check 写错），都会让二分返回一个「看起来合理」的错答案——它不会崩，只会错，这是二分最难排查的地方。

### 1.4 复杂度、下界与真实机器的代价

**结论**：比较次数 `⌈log₂(n+1)⌉`，时间 O(log n)，空间 O(1)；在比较模型下这是**最优**的。但真实机器上二分的每一次探测几乎都是一次缓存缺失，n 很大时它的常数并不小。

**机制**：

- **下界**：任何基于比较的查找，其判定树有 n+1 个叶子（n 个命中 + 1 个未命中），二叉树高度至少 `⌈log₂(n+1)⌉`，所以 Ω(log n) 无法突破（与[复杂度与摊还分析](complexity-and-amortized-analysis.md)第 6 章的下界论证同源）。
- **缓存**：第一次访问 `a[n/2]` 冷缺失，之后每次探测落在完全不同的位置，预取器帮不上忙。n = 10⁹ 时约 30 次探测 ≈ 30 次 DRAM 访问，按 100 ns 计约 3 µs；而顺序扫 10⁹ 个 int 约 0.3~1 s，二分仍然快三个数量级以上——但对 n = 100 这种规模，线性扫往往更快。
- **分支预测**：`if (a[mid] < target)` 的结果在数据随机时接近 50/50，分支预测器基本失效，每次误预测约 15~20 个周期。这就是「小数组上线性查找反超二分」的硬件原因。

**边界与代价**：想同时要「有序」和「缓存友好」，工业界的做法是**提高扇出**——B+ 树一个节点装几百个 key，把 log₂ 次随机访问压成 log₃₂₀ 次；或者把数组按 Eytzinger 布局重排，让前几层探测落在同一批缓存行里。前者是数据库索引的选择，后者是竞赛/高性能检索里的技巧。

**实践与追问**：面试被问「二分 O(log n) 已经很快了，还有什么可优化」，答「渐进复杂度不能动，但可以把 30 次 cache miss 变成 3 次」——这句能直接连到 B+ 树和跳表的设计动机。

---

## 2. 两套模板与循环不变式

### 2.1 模板一：闭区间 `[lo, hi]`，找到即返回

**结论**：最贴近直觉的写法，区间两端都可能是答案，循环条件是 `lo <= hi`，收缩时 `mid` 必须被排除（`mid ± 1`）。它天然带「未找到时返回插入位置」的能力。

```java
// 闭区间 [lo, hi]：命中即返回；未命中返回 -(插入位置) - 1
// 时间 O(log n)，空间 O(1)；与 Arrays#binarySearch 的契约一致（重复元素返回任意一个）
static int binarySearch(int[] a, int target) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;      // 防溢出写法
        if (a[mid] == target) return mid;
        if (a[mid] < target) lo = mid + 1; // mid 已排除
        else hi = mid - 1;                 // mid 已排除
    }
    return -(lo + 1);                      // lo 此时是插入位置
}
```

**机制**：循环不变式是「如果 target 存在，它的某个下标必在 `[lo, hi]` 内」。`a[mid] < target` 时，由有序性，`[lo, mid]` 全部小于 target，整体排除；`a[mid] > target` 时 `[mid, hi]` 整体排除。未命中退出时 `lo = hi + 1`，且 `a[lo]`（若存在）是第一个大于 target 的元素——这正是插入位置。

**边界与代价**：空数组时 `hi = -1`，循环不进，返回 `-(0+1) = -1`，恰好表示「插到 0 号位」。这是 `-1` 这个魔数的来源，不是随手定的。重复元素时它返回**任意一个**命中位置，因为一旦相等就 `return`，而先命中哪一个取决于探测顺序。

### 2.2 模板二：左闭右开 `[lo, hi)`，收敛到第一个 true

**结论**：答案域是 `[0, n]`（注意右端可以取到 n），循环条件 `lo < hi`，收缩时 `hi = mid`（保留 mid）或 `lo = mid + 1`（排除 mid），退出时 `lo == hi` 就是答案。

```java
// 左闭右开 [lo, hi)：返回第一个 a[i] >= target 的下标，可能等于 a.length
// 时间 O(log n)，空间 O(1)
static int lowerBound(int[] a, int target) {
    int lo = 0, hi = a.length;              // 答案域 [0, n]，不是 [0, n-1]
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < target) lo = mid + 1;  // mid 及其左侧都不满足
        else hi = mid;                       // mid 满足，但左边可能还有更早的
    }
    return lo;                               // 第一个 >= target 的位置
}
```

```java
// 把 < 换成 <=，就是 upperBound：第一个 > target 的下标
static int upperBound(int[] a, int target) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] <= target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```

**机制**：不变式是「`lo` 左侧全部 `< target`，`hi` 及其右侧全部 `>= target`」。`mid` 满足时它**可能是答案**，所以只能把 `hi` 收到 `mid`，不能 `mid - 1`；`mid` 不满足时它**一定不是答案**，可以 `mid + 1`。循环退出时 `lo == hi`，这个位置左边全假、右边全真，只能是第一个真。

**边界与代价**：`hi = a.length` 时 `mid` 最大是 `n-1`，不会越界，因为 `mid = lo + (hi-lo)/2 < hi`。返回值可能等于 `n`（target 比所有元素都大），调用方必须允许这个「虚拟下标」，否则就退化成模板一。

**实践与追问**：有了下界和上界，重复区间的信息全在手里：`first = lowerBound(t)`、`last = upperBound(t) - 1`、`count = upperBound(t) - lowerBound(t)`、`exists = lowerBound(t) < n && a[lowerBound(t)] == t`。面试时先说这四个派生量，比背四种变体稳。

### 2.3 mid 怎么算：溢出、取整方向与死循环

**结论**：优先写 `lo + (hi - lo) / 2`；JDK 用 `(lo + hi) >>> 1`，两者都安全，但后者要求 `lo、hi` 非负。真正决定死不死循环的不是 mid 的写法，而是**mid 的取整方向是否与 `lo = mid` 分支匹配**。

| 写法 | `lo = MAX-1, hi = MAX` 的结果 | 安全性 |
| --- | --- | --- |
| `(lo + hi) / 2` | **-1**（溢出为负） | 危险，会 `a[-1]` 越界 |
| `(lo + hi) >>> 1` | 2147483646 | 非负下标下正确 |
| `lo + (hi - lo) / 2` | 2147483646 | 正确，且对负下标也成立 |

实测（JDK 21，本机）：

```text
(lo+hi)/2 溢出 = -1 ; (lo+hi)>>>1 = 2147483646 ; lo+(hi-lo)/2 = 2147483646
```

**机制**：`>>>` 是无符号右移，`lo + hi` 溢出后虽然变成负数，但它的**位模式**仍是正确的 32 位和，右移一位恰好等于 `⌊(lo+hi)/2⌋`。这个技巧来自 Joshua Bloch 2006 年那篇《Nearly All Binary Searches and Mergesorts are Broken》——他查出 JDK 的 `Arrays.binarySearch` 和归并排序都用了 `(low + high) / 2`，在超大数组上会溢出；JDK 随后改成了 `>>> 1`。今天 OpenJDK 21 里仍是这个写法。

**边界与代价**：`>>> 1` 只对**非负**的 `lo、hi` 成立，负下标必须用 `lo + (hi - lo) / 2`；当模板写成 `lo = mid`（保留左半）时，mid 必须**向上取整**为 `lo + (hi - lo + 1) / 2`，否则 `hi = lo+1` 时原地踏步、永不退出——这是「二分答案最大化」最常见的死循环；当模板写成 `hi = mid` 时向下取整即可，因为 `mid < hi` 恒成立。

### 2.4 返回值的三种口径

同一份逻辑，最后一行不同，语义就不同。先想清楚要哪一种，再写代码：

| 口径 | 返回值 | 典型实现 | 空数组 / 越界时的表现 |
| --- | --- | --- | --- |
| 找到下标 | 命中返回下标，否则 -1 | 模板一，`return -1` | 返回 -1 |
| 插入位置 | 第一个 `>= target` 的下标，范围 `[0, n]` | 模板二 | 空数组返回 0 |
| 标准库编码 | 命中返回下标，否则 `-(插入位置) - 1` | `Arrays#binarySearch` | 空数组返回 -1 |
| 布尔存在 | `lowerBound < n && a[lowerBound] == t` | 模板二 + 校验 | 空数组返回 false |
| 前驱/后继 | 第一个 `> t` 的下标（减去 1 得前驱） | `upperBound` | 可能为 0 或 n |

**边界与代价**：把「插入位置」和「-1」混用，是线上事故的常见来源：调用方写 `if (idx >= 0)`，但实现返回的是插入位置，于是「没找到」被当成「找到了 0 号位」。约定必须写进方法注释，并且用四组数据自测（空、单元素、小于最小、大于最大）。

### 2.5 lower_bound / upper_bound 的统一写法

**结论**：下界与上界的差别只有**一个比较符**；「严格 / 非严格」也只是把 `<` 换成 `<=`。把这一点抽象出来，就不需要记两套代码。

```java
// strict=false：第一个 a[i] >= target（lower_bound）
// strict=true ：第一个 a[i] >  target（upper_bound）
// 时间 O(log n)，空间 O(1)
static int bound(int[] a, int target, boolean strict) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        boolean goRight = strict ? a[mid] <= target : a[mid] < target;
        if (goRight) lo = mid + 1;   // mid 不可能是答案
        else hi = mid;                // mid 可能是答案
    }
    return lo;
}
```

| 需求 | 调用 | 备注 |
| --- | --- | --- |
| 第一个 `>= t` | `bound(a, t, false)` | 等价 C++ `std::lower_bound` |
| 第一个 `> t` | `bound(a, t, true)` | 等价 C++ `std::upper_bound` |
| 最后一个 `<= t` | `bound(a, t, true) - 1` | 需再判 `>= 0` |
| 最后一个 `< t` | `bound(a, t, false) - 1` | 需再判 `>= 0` |
| `t` 出现次数 | `bound(a,t,true) - bound(a,t,false)` | 两个 O(log n) |
| 插入位置（保持有序） | `bound(a, t, false)` | 插在等值元素之前 |

**机制**：「严格」与「非严格」在谓词上的区别是：`a[i] >= t` 与 `a[i] > t`。前者在等值处就为真，后者要越过所有等值元素才为真。二者都单调，所以都能二分；差一个比较符，差的就是「等值区间」的归属。

**边界与代价**：Java 没有现成的 `lower_bound`，只有 `Arrays#binarySearch`（见第 3 章），它的「插入位置」是 **upper_bound 语义**（第一个大于 key 的位置）。需要 lower_bound 时必须自己写，或者用 `Arrays.binarySearch` 的结果再往前线性回溯——后者在「全数组都是重复值」时退化为 O(n)，不要用在热路径。

### 2.6 为什么不会死循环、不会漏元素

**结论**：两个性质各有一条证明。**不漏**靠「被排除的一半确实不含答案」（单调性）；**不死**靠「每次迭代区间严格变小」（`mid` 的取整方向）。

| 模板 | 不变式 | 排除依据 | 收缩量 |
| --- | --- | --- | --- |
| 闭区间 `[lo,hi]` | 若存在答案，必在 `[lo,hi]` | `a[mid]<t` → 左半含 mid 全小；`a[mid]>t` → 右半含 mid 全大 | `hi-lo` 至少减 1 |
| 左闭右开 `[lo,hi)` | `lo` 左全假，`hi` 右全真 | `P(mid)=false` → mid 及左侧全假；`true` → mid 及右侧全真 | `hi-lo` 至少减 1 |
| 最大化 `lo=mid` | 可行域是前缀 `[0, ans]` | `P(mid)=true` → mid 左侧全真；`false` → mid 右侧全假 | 需 mid 上取整 |

**机制（终止性）**：在 `[lo, hi)` 中，`mid = lo + (hi-lo)/2` 满足 `lo ≤ mid < hi`。分支 `lo = mid+1` 使 `lo` 严格增大；分支 `hi = mid` 使 `hi` 严格减小（因为 `mid < hi`）。两者都让 `hi - lo` 至少减 1，而它是非负整数，所以最多 `n` 次迭代必然终止——实际上是指数收缩，`⌈log₂(n+1)⌉` 次。闭区间同理：`mid ∈ [lo,hi]`，`lo=mid+1` 或 `hi=mid-1` 都严格缩小。

反过来，`lo = mid` 配向下取整就破坏了这条：当 `hi = lo+1` 时 `mid = lo`，`lo = mid` 原地踏步，`hi-lo` 不变，死循环。所以「保留左半」必须配**上取整**。

**边界与代价**：证明只保证「不死、不漏」，不保证「返回值符合你的业务语义」。例如 `P` 不是单调的，二分照样会终止，只是答案没有意义。这是第 8 章要专门处理的问题。

**实践与追问**：面试官问「你怎么保证写对」，标准答法是先声明不变式，再逐分支验证「排除的部分确实不可能含答案」，最后检查「区间严格缩小」。这三句话比「我刷过很多题」有说服力得多。

### 2.7 模板选择决策表

判断顺序是：先看答案在下标域还是值域；下标域再分「任意一个」与「第一个/最后一个」；值域再看可行域是前缀还是后缀。

| 场景 | 模板 | 关键动作 |
| --- | --- | --- |
| 判断存在、返回任意下标 | 一 | `return mid`；未找到 `-1` 或 `-(lo+1)` |
| 第一个 / 最后一个等于 target | 二 | 转成 lower/upper bound |
| 插入位置 | 二 | lower bound |
| 旋转数组、峰值、矩阵 | 二 | 自己构造单调谓词 |
| 二分答案（最小化最大） | 最小化 | `hi = mid`，mid 下取整 |
| 二分答案（最大化最小） | 最大化 | `lo = mid`，mid 上取整 |

---

## 3. Java 标准库里的二分

### 3.1 `Arrays#binarySearch` 的返回值约定

**结论**：命中返回下标；未命中返回 `-(插入位置) - 1`。插入位置定义为「第一个**大于** key 的元素下标」，若全部小于 key 则为 `a.length`。重复元素时**返回哪一个不做保证**。

源码注释（`Arrays.java:1650-1657`）明确写了插入位置的定义，并强调「返回值 ≥ 0 当且仅当 key 命中」——这就是调用方可以只判 `ret >= 0` 的依据。

| 数组 | 查找 | 返回 | 解读 |
| --- | --- | --- | --- |
| `[]` | 1 | -1 | 插到 0 号位：`-0-1` |
| `[1,5]` | 0 | -1 | 插到 0 号位 |
| `[1,5]` | 3 | -2 | 插到 1 号位：`-1-1` |
| `[1,5]` | 9 | -3 | 插到 2 号位（= length） |
| `[1,3,5,7,9]` | 3 | 1 | 命中 |
| `[1,2,3,3,3,3,4]` | 3 | 3 | 命中，但不是第一个 3 |

**为什么是 `-(插入位置)-1` 而不是 `-插入位置`**：插入位置 0 的负数还是 0，会和「命中下标 0」撞车。减 1 把整个未命中空间映射到 `[-1, -n-1]`，用 `ret >= 0` 就能无歧义地区分。还原插入位置用 `-(ret + 1)` 或按位取反 `~ret`。

### 3.2 `binarySearch0` 源码走读

`Arrays#binarySearch(int[], int)` 只是转调，真正的循环在 `binarySearch0`（`Arrays.java:1702-1719`）：

```java
// OpenJDK 21: java.util.Arrays#binarySearch0(int[], int, int, int)，已核对 src.zip
private static int binarySearch0(int[] a, int fromIndex, int toIndex,
                                 int key) {
    int low = fromIndex;
    int high = toIndex - 1;

    while (low <= high) {
        int mid = (low + high) >>> 1;
        int midVal = a[mid];

        if (midVal < key)
            low = mid + 1;
        else if (midVal > key)
            high = mid - 1;
        else
            return mid; // key found
    }
    return -(low + 1);  // key not found.
}
```

四个可以直接背下来的细节：

1. **闭区间**：`high = toIndex - 1`，循环 `low <= high`；未命中退出时 `low` 就是插入位置。
2. **`>>> 1`**：防溢出，见 2.3。
3. **相等即返回**：所以重复元素返回「任意一个」，且具体是哪一个取决于数组长度和探测路径。
4. **`-(low + 1)`**：未找到时 `low` 落在第一个大于 key 的位置上，正好是插入位置。

**边界与代价**：`fromIndex/toIndex` 版本（`Arrays.java:1695`）先做 `rangeCheck`，再调用同一个 `binarySearch0`；区域必须**独立有序**，否则结果未定义。`Object[]` 版本（`Arrays.java:2174`、`2225`）把**元素**强转成 `Comparable` 后调 `midVal.compareTo(key)`，所以元素必须实现 `Comparable`，且 key 必须与元素类型可比较，否则抛 `ClassCastException`（Javadoc 明确列出这条）。

### 3.3 重复元素为什么「不保证第一个」

**结论**：因为实现是「命中即返回」，不是「命中后继续向左找」。这不是缺陷，而是契约：方法只承诺「找到某一个」，不承诺位置。

**机制**：实测 `Arrays.binarySearch(new int[]{1,2,3,3,3,3,4}, 3)` 在本机 JDK 21 上返回 `3`，而第一个 3 在下标 2。换一个长度或数据分布，返回值可能不同，甚至同版本不同实现也可能变。**依赖这个下标写业务逻辑，就是在依赖实现细节。**

**边界与代价**：如果业务要「第一个匹配的记录」，必须自己写 lower_bound，或者用标准库拿到任意下标后向两侧扩展——但扩展在「全相同元素」时是 O(n)。数据量大且重复多时，只有自己写 lower_bound 才是 O(log n)。

**实践与追问**：为什么 JDK 不做 lower_bound？因为「任意一个」已经满足它的用途（`contains`、查表），而保留首次命中可以在平均情况下少几次比较；库的契约取的是通用性和性能的下限，不是业务语义的完整性。

### 3.4 `Collections#binarySearch`：RandomAccess 与 5000 阈值

**结论**：`Collections#binarySearch(List, key)` 的返回值约定与 `Arrays` 完全一致，但它对链表有个兜底：非 `RandomAccess` 且长度 ≥ 5000 时，改用迭代器逐段移动来找中点——**总代价仍是 O(n)**，只是避免了每次 `get(mid)` 都从头走。

它的分发逻辑（`Collections.java:213-219`）是：`list instanceof RandomAccess || list.size() < BINARYSEARCH_THRESHOLD` 时走 `indexedBinarySearch`，否则走 `iteratorBinarySearch`。

`BINARYSEARCH_THRESHOLD = 5000`（`Collections.java:106`）。两条分支的循环体一模一样，都是闭区间 + `(low+high)>>>1` + `-(low+1)`；区别只在取中点：`indexedBinarySearch` 用 `list.get(mid)`，`iteratorBinarySearch` 用私有 `get(ListIterator, index)` 从迭代器当前位置走到目标下标。

| List 实现 | 走哪条分支 | 每次取中点 | 总复杂度 |
| --- | --- | --- | --- |
| `ArrayList` / `Vector` | indexed | O(1) | O(log n) |
| `LinkedList`，size < 5000 | indexed | O(n) | O(n log n)（常数小，实际接近线性） |
| `LinkedList`，size ≥ 5000 | iterator | O(距离) | O(n)，迭代器总移动量有界 |

**边界与代价**：`iteratorBinarySearch` 的「总移动量 O(n)」来自一个性质：每次 `get` 从当前位置走到目标，走的距离之和不超过约 2n。所以它不退化到 O(n log n)，但也绝不可能到 O(log n)。结论：**链表不要二分**，有序链表上的查找要么线性扫，要么换跳表（见[跳表与 Redis 有序集合](../redis/skiplist-and-sorted-set.md)）。

### 3.5 浮点数组的特殊处理：NaN 与 -0.0

**结论**：`Arrays#binarySearch(double[], double)` 不能直接用 `<`/`>` 三分支，因为 NaN 与任何数比较都为 false，会落进「相等」分支。JDK 的处理是：用 `Double.doubleToLongBits` 比较位模式，把 NaN 当作「比所有数都大」，并区分 `-0.0` 与 `0.0`。

它的做法是：`midVal < key` / `>` 两分支照旧，落入「相等」分支后改用 `Double.doubleToLongBits` 比较位模式——`-0.0` 的位模式是 `0x8000…`（该方法只规范化 NaN，不改 `-0.0`）、NaN 会被规范成 `0x7ff8…`，于是位模式全序与 `Arrays.sort(double[])` 一致（NaN 排最后，`-0.0` 在 `0.0` 前），保证「排序用什么序，二分就用什么序」。

**边界与代价**：业务代码不要照抄位比较，浮点通常用 `Math.abs(a-b) < eps`；这套写法只是为了让二分与排序契约严格对齐。Javadoc 明确说「所有 NaN 视为等价且相等」，所以重复 NaN 同样只返回其中一个。

### 3.6 `TreeMap` / `TreeSet`：内置的前驱后继二分

**结论**：`NavigableMap` 的 `floorKey / ceilingKey / lowerKey / higherKey` 就是「在有序键空间上二分」的现成接口，复杂度 O(log n)，返回 `null` 表示不存在。它和数组二分的区别是：底层是红黑树，支持 O(log n) 插入删除，代价是常数更大、缓存更差。

| 方法 | 语义 | 等价数组操作 | 不存在时 |
| --- | --- | --- | --- |
| `floorKey(k)` | 最大的 `≤ k` 的键 | `upperBound(k) - 1` | `null` |
| `ceilingKey(k)` | 最小的 `≥ k` 的键 | `lowerBound(k)` | `null` |
| `lowerKey(k)` | 最大的 `< k` 的键 | `lowerBound(k) - 1` | `null` |
| `higherKey(k)` | 最小的 `> k` 的键 | `upperBound(k)` | `null` |
| `floorEntry/ceilingEntry` | 同上，返回值对 | — | `null` |

实测 `keys = [10,20,30,40]` 时：`floorKey(25)=20`、`ceilingKey(25)=30`、`higherKey(20)=30`、`lowerKey(20)=10`；越界查询 `floorKey(5)`、`ceilingKey(45)` 均返回 `null`。

**机制**：`TreeMap#getFloorEntry`（`TreeMap.java:460`）从根开始比较：`key > p.key` 就往右，走不动时返回当前节点；`key < p.key` 往左，走不动时沿父指针向上找到「第一个从右子树下来的祖先」。`getCeilingEntry`（`TreeMap.java:427`）对称。它不是数组意义上的「取中点」，而是利用 BST 的序关系做同样的排除，因此语义完全对应 lower/upper bound。

**边界与代价**：`TreeSet` 的 `floor/ceiling/higher/lower` 返回元素本身而非键；`subMap/headMap/tailMap` 是「范围视图」，底层是同一棵树，修改会互相可见。若数据是静态的、只查不改，排序数组 + 手写 lower_bound 通常比 `TreeMap` 快数倍（缓存友好、无指针追逐）。

### 3.7 什么时候不要用标准库

**结论**：标准库只覆盖「任意一个命中 + upper_bound 插入位置」；要第一个/最后一个、要 lower_bound 语义、要自定义谓词，都必须自己写。

**实践与追问**：常见错误是「用 `Arrays.binarySearch` 拿到下标，再 `while (idx > 0 && a[idx-1] == t) idx--` 找第一个」——重复元素多时这一步是 O(n)，把 O(log n) 查询打回线性。正确做法是一开始就用 `lowerBound`。

---

## 4. 经典变体：七道题的解构

### 4.1 第一个 / 最后一个等于 target

**结论**：用 `lowerBound` 和 `upperBound` 派生，两个 O(log n)，不要写两套循环。

写法：`first = lowerBound(a, t)`，若 `first == n || a[first] != t` 返回 `[-1, -1]`，否则 `last = upperBound(a, t) - 1`。

**易错点**：`lowerBound` 返回 `n` 时要先判越界再取 `a[first]`；`upperBound` 可能返回 0，直接减 1 得到 -1，要结合 first 的判断一起看。

### 4.2 插入位置

**结论**：就是 `lowerBound`，时间 O(log n)、空间 O(1)，返回值范围 `[0, n]`，一行代码 `return lowerBound(a, t);` 即可。

**易错点**：不要返回 `lowerBound - 1`，也不要在「相等」时返回「前一个位置」；`[1,3,5], t=3` 的答案是 1（插在已有的 3 之前），不是 2。

### 4.3 旋转数组：谓词是「哪一半有序」

**结论**：旋转后的有序数组没有全局有序，但**至少一半是有序的**。用 `a[lo] <= a[mid]` 判断左半是否有序，再判断 target 是否落在有序的那一半里，决定舍弃哪边。无重复时 O(log n)；有重复时，当 `a[lo] == a[mid] == a[hi]` 无法判断，只能两端各缩一步，最坏 O(n)。

```java
// 旋转有序数组（允许重复）查找 target
// 平均 O(log n)，最坏 O(n)（大量重复时），空间 O(1)
static boolean searchRotated(int[] a, int t) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = (lo + hi) >>> 1;
        if (a[mid] == t) return true;
        if (a[lo] == a[mid] && a[mid] == a[hi]) {   // 无法判断哪边有序
            lo++; hi--;                              // 只能线性缩小
        } else if (a[lo] <= a[mid]) {                // 左半 [lo, mid] 有序
            if (a[lo] <= t && t < a[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {                                     // 右半 [mid, hi] 有序
            if (a[mid] < t && t <= a[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return false;
}
```

**为什么有重复就 O(n)**：构造 `n = 10⁶` 的数组，只有一个 0、其余全是 1，旋转后让 0 落在中间。每次 `a[lo] == a[mid] == a[hi]` 都成立，只能 `lo++/hi--`，迭代次数实测 **500001**；同样规模的严格递增旋转数组只需 **19** 次。这不是实现不好，而是信息不足：当三个端点相等时，「左边有序」和「右边有序」都能自洽，任何算法都无法从这一次比较中获得 log 级信息。

**找最小值的版本**（有重复）：`a[mid] > a[hi]` 说明最小值在右半 `lo = mid+1`；`a[mid] < a[hi]` 说明在左半 `hi = mid`；相等时只能 `hi--` 排除一个元素，最坏 O(n)。

**易错点**：用 `if (a[lo] <= a[mid])` 而不是 `<`，否则 `lo == mid`（区间只剩两个元素）时判断会错；`t` 落在有序半边的判断要用闭区间，边界取等号的方向要与「哪一半含 mid」一致。

### 4.4 山脉数组找峰值

**结论**：不需要看全局，只比较 `a[mid]` 与 `a[mid+1]`：上升就往右，下降就往左；在相邻元素互不相等的数组上，最后一定停在某个峰值。O(log n)。

```java
// 返回峰值下标；仅当相邻元素互不相等时保证正确（LeetCode 162 的前提）
// 时间 O(log n)，空间 O(1)
static int findPeak(int[] a) {
    int lo = 0, hi = a.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < a[mid + 1]) lo = mid + 1;  // 上坡，峰在右边
        else hi = mid;                           // 下坡，峰不在 mid 右侧
    }
    return lo;
}
```

**机制**：谓词是「`a[i] > a[i+1]`」（第一个下降点）。在 `[lo, hi-1]` 上它单调吗？如果在 `i` 处下降，`i+1` 处可能又上升（例如 `[1,3,2,4]`），所以**严格来说不单调**——但在「相邻元素互不相等」的前提下，它保证「`[lo, hi]` 内必有一个峰」：如果 `a[mid] < a[mid+1]`，则 `[mid+1, hi]` 内必有峰（沿上坡走到底）；否则 `a[mid] > a[mid+1]`，`[lo, mid]` 内必有峰。这是「存在性不变式」而非「单调谓词」，是二分的一个变体。

**易错点**：`while (lo < hi)` 不是 `<=`，否则 `mid+1` 越界；`hi = mid` 不是 `mid - 1`，因为 `mid` 本身可能是峰；数组长度为 1 时直接返回 0。**有相邻相等时这套写法会返回非峰**：`[1,2,2,3]` 返回下标 1（值 2），而 `2 > a[2] = 2` 不成立——平台破坏了「必有峰」的归纳，必须补平台处理（相等时向两侧找严格峰，或先压缩平台），不能只改注释。

### 4.5 二维矩阵的两种写法

先分清前提，两种矩阵长得像，解法完全不同：

| 前提 | 例子 | 方法 | 复杂度 |
| --- | --- | --- | --- |
| 每行升序，每列升序，但行之间无全局关系 | `[[1,4,7],[2,5,8],[3,6,9]]` | 从右上角走「阶梯」 | O(m + n) |
| 每行升序，且下一行首元素 > 上一行尾元素（整体展平有序） | `[[1,3,5],[7,9,11]]` | 展平后二分 | O(log(mn)) |

```java
// 前提：每行升序、每列升序。从右上角出发，大于目标左移，小于目标下移
// 时间 O(m + n)，空间 O(1)
static boolean searchMatrixStaircase(int[][] m, int t) {
    int i = 0, j = m[0].length - 1;
    while (i < m.length && j >= 0) {
        if (m[i][j] == t) return true;
        if (m[i][j] > t) j--; else i++;
    }
    return false;
}
```

```java
// 前提：整体展平后严格升序。把一维下标 i 映射成 (i / cols, i % cols)
// 时间 O(log(mn))，空间 O(1)
static boolean searchMatrixFlat(int[][] m, int t) {
    int cols = m[0].length, lo = 0, hi = m.length * cols - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2, v = m[mid / cols][mid % cols];
        if (v == t) return true;
        if (v < t) lo = mid + 1; else hi = mid - 1;
    }
    return false;
}
```

**易错点**：`rows * cols` 可能溢出 int（虽然实际矩阵到不了这个量级，但用 `long` 或先判空更稳）；阶梯法只能用于「行列均有序」，不能用于「整体无序但每行有序」；矩阵为空或第一行为空要先返回 false。

### 4.6 缺失数字（有序版）

**结论**：若 `nums` 是 `0..n` 中缺一个数的**升序**数组，则「`nums[i] == i`」这个谓词单调：缺失位置之前全为真，之后全为假。二分找第一个 `nums[i] != i`，答案就是它的下标。O(log n)。

循环体只有两句：`nums[mid] == mid` 时 `lo = mid + 1`（缺失在右边），否则 `hi = mid - 1`（缺失在 mid 或左边），退出时 `lo` 即第一个错位下标。

**易错点**：缺的是 `n` 时所有 `nums[i] == i`，循环退出 `lo = n`，正好返回 n；输入无序时这个二分不成立，要用求和或异或（O(n)）。

### 4.7 x 的平方根：整数与实数

**结论**：整数版对 `[0, x]` 二分，谓词是 `mid * mid <= x`，返回下界；实数版对 `[0, max(1,x)]` 二分，用固定迭代次数而不是 `eps` 控制终止。

```java
// 整数平方根：返回 floor(sqrt(x))
// 时间 O(log x)，空间 O(1)
static int mySqrt(int x) {
    int lo = 0, hi = x, ans = 0;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if ((long) mid * mid <= x) {   // 用 long 防 mid*mid 溢出
            ans = mid; lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }
    return ans;
}

// 实数平方根：固定 100 次迭代，区间缩到 2^-100，远小于 double 的 ulp
// 时间 O(100)，空间 O(1)
static double sqrtFixed(double x) {
    double lo = 0, hi = Math.max(1.0, x);
    for (int i = 0; i < 100; i++) {
        double mid = (lo + hi) / 2;
        if (mid * mid < x) lo = mid; else hi = mid;
    }
    return lo;
}
```

**易错点**：整数版 `mid * mid` 在 `x` 接近 `Integer.MAX_VALUE` 时溢出，必须转 `long` 或写 `mid <= x / mid`（后者在 `mid = 0` 时要单独处理）；实数版不要写 `while (lo < hi)`，double 的 `mid` 可能等于端点导致死循环（见 5.5）。

---

## 5. 二分答案：把最优化转成判定

### 5.1 三个条件

**结论**：只有当问题满足**单调性、可判定、范围有界**三条时，才能把「求最优值」改写成「二分判定」。

| 条件 | 含义 | 不满足时的症状 |
| --- | --- | --- |
| 单调性 | `feasible(x)` 为真后，更大的 x 都为真（或反过来） | 二分收敛到一个「局部」边界，答案偏大或偏小 |
| 可判定 | 给定 x，能在 O(n) 或 O(n log n) 内判断是否可行 | 判定本身太贵，总复杂度反而不如 DP/贪心 |
| 范围有界 | 能给出 `lo`（必可行）与 `hi`（必不可行），或反过来 | 边界取错，答案落在搜索域外 |

```mermaid
flowchart LR
    A["不可行<br/>x < ans"] -->|"边界 ans（第一个可行）"| B["可行<br/>x ≥ ans"]
```

**机制**：二分答案把「最优值」换成「可行性边界」。以「分割数组的最大值最小」为例，原问题是 `min over 切法 of max(段和)`；改写成「给定上限 X，能否用 ≤ k 段装下？」——`X` 越大越容易，可行性关于 `X` 单调，于是答案就是**第一个可行的 X**。

**边界与代价**：单调性必须**证明**，不能假设。常见错误是「check 函数用贪心，但贪心不是最优判定」——例如「最大化最小值」里用「能放就放」的贪心，必须证明它给出的计数是最大可放置数；否则 `feasible(x)` 会低估可行性，二分边界整体偏移。

### 5.2 两个模板

**结论**：最小化问题用「第一个可行」，`hi = mid`；最大化问题用「最后一个可行」，`lo = mid` 且 mid 上取整。两者只差取整方向和一个 `±1`。

```java
// 最小化：求最小的 x，使 feasible(x) 为真；要求 feasible(hi) 为真
// 时间 O(log(hi-lo) * check)，空间 O(1)
static int minFeasible(int lo, int hi) {
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;      // 下取整，配 hi = mid
        if (feasible(mid)) hi = mid;        // mid 可行，答案 ≤ mid
        else lo = mid + 1;                  // mid 不可行，答案 > mid
    }
    return lo;
}
```

```java
// 最大化：求最大的 x，使 feasible(x) 为真；要求 feasible(lo) 为真
// 时间 O(log(hi-lo) * check)，空间 O(1)
static int maxFeasible(int lo, int hi) {
    while (lo < hi) {
        int mid = lo + (hi - lo + 1) / 2;  // 上取整，配 lo = mid
        if (feasible(mid)) lo = mid;        // mid 可行，答案 ≥ mid
        else hi = mid - 1;                  // mid 不可行，答案 < mid
    }
    return lo;
}
```

**机制**：最小化模板的不变式是「答案 ∈ `[lo, hi]`，且 `hi` 始终可行」；最大化模板的不变式是「`lo` 始终可行」。退出时 `lo == hi`，就是边界值。上取整的原因见 2.3：`lo = mid` 时若 mid 向下取整，`hi = lo+1` 会原地踏步。

**边界与代价**：`hi` 必须真的可行（最小化）或 `lo` 必须真的可行（最大化），否则返回值是「搜索域端点」而不是答案。写完后用「答案的相邻值」自测：`feasible(ans)` 为真、`feasible(ans-1)` 为假（最小化）。

### 5.3 判定函数与单调性证明

**结论**：判定函数通常是**一次贪心扫描**，O(n)；单调性用「扩大上限只会让约束更松」这类一句话论证即可，但必须能说出「松在哪」。

**机制**：以「运货问题」为例：船容量为 `cap` 时，最少需要 `ceil(总重 / cap)` 到 `n` 趟之间；贪心「能装就装，装不下就开新船」给出的趟数就是**最少趟数**（因为任何方案在每一段都不可能装更多）。`cap` 增大 → 每趟装得更多 → 趟数不增，所以 `feasible` 单调。

**边界与代价**：如果判定里用了排序或堆，check 变成 O(n log n)，总复杂度乘以 log W；如果数据有负数，很多「能装就装」的贪心会失效，二分答案也就不成立。

### 5.4 五道经典题

**（1）分割数组的最大值 / 运货问题**：同一个问题的两种外衣。

```java
// 把 nums 分成 k 段连续子数组，使「段和的最大值」最小；返回 long 以容纳超 int 的总和
// 时间 O(n log(sum))，空间 O(1)
static long splitArray(int[] nums, int k) {
    long lo = 0, hi = 0;
    for (int v : nums) { lo = Math.max(lo, v); hi += v; }
    while (lo < hi) {
        long mid = lo + (hi - lo) / 2;
        if (feasibleSplit(nums, k, mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

// 判定：用不超过 k 段装下，每段和 ≤ maxSum；sum 用 long 避免累加溢出
static boolean feasibleSplit(int[] nums, int k, long maxSum) {
    int cnt = 1; long sum = 0;
    for (int v : nums) {
        if (sum + v > maxSum) { cnt++; sum = v; }  // 开新段
        else sum += v;
    }
    return cnt <= k;
}
```

下界取 `max(nums)`（单元素必须装得下），上界取总和（一段装完）。`lo` 也是 `long`，且累加、`mid`、返回值全部为 `long`：`n` 个 10⁹ 级元素的总和会超 int（如 2×10⁵ 个元素可达 2×10¹⁴）；若题目保证总和 ≤ `Integer.MAX_VALUE`，可把这一组类型整体收回 int。运货问题（shipWithinDays）把「段数 ≤ k」换成「天数 ≤ days」，判定完全一样。

**（2）爱吃香蕉的珂珂**：`lo = 1`（速度为 0 永远吃不完），`hi = max(piles)`，判定是 `Σ ceil(p / speed) ≤ h`，`hours` 用 `long` 防累加溢出；其余结构与（1）完全一致，总复杂度 O(n log maxPile)。

**（3）最大化最小值（磁力球 / 放花）**：排序后二分「最小间距 d」，判定用贪心「能放就放」，统计最多能放几个。

```java
// 在 position 中选 m 个位置，使任意两个的最小距离最大
// 时间 O(n log n + n log(range))，空间 O(1)
static int maxMinDist(int[] position, int m) {
    if (position.length < 2 || m < 2) return 0;   // 不足两个点/一个球，最小间距无意义
    Arrays.sort(position);
    int lo = 0, hi = position[position.length - 1] - position[0];
    while (lo < hi) {
        int mid = lo + (hi - lo + 1) / 2;   // 上取整，配 lo = mid
        if (feasiblePlace(position, m, mid)) lo = mid;
        else hi = mid - 1;
    }
    return lo;
}

// 判定：间隔 ≥ d 时最多能放几个，是否 ≥ m
static boolean feasiblePlace(int[] pos, int m, int d) {
    int cnt = 1, last = pos[0];
    for (int i = 1; i < pos.length; i++) {
        if (pos[i] - last >= d) {
            cnt++;
            last = pos[i];
            if (cnt >= m) return true;
        }
    }
    return cnt >= m;
}
```

**（4）第 K 小的距离对**：排序后二分「距离 d」，判定「距离 ≤ d 的数对个数 ≥ k」，用双指针 O(n) 计数。

```java
// 时间 O(n log n + n log W)，空间 O(1)，W = max - min
static int smallestDistancePair(int[] nums, int k) {
    Arrays.sort(nums);
    int lo = 0, hi = nums[nums.length - 1] - nums[0];
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (countPairsLE(nums, mid) >= k) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

static int countPairsLE(int[] a, int d) {
    int cnt = 0, j = 0;
    for (int i = 0; i < a.length; i++) {
        while (a[i] - a[j] > d) j++;    // 窗口 [j, i] 内差值都 ≤ d
        cnt += i - j;
    }
    return cnt;
}
```

**（5）最小化最大配对差**：排序后二分「最大差 x」，判定用贪心相邻配对：从左到右，若 `nums[i] - nums[i-1] <= x` 就配成一对并跳过 `i+1`，统计对数是否 ≥ p（p = 0 直接返回 0）。复杂度 O(n log n + n log W)。

贪心正确性的关键：排序后若存在一个合法配对方案，把每对「向相邻靠拢」不会让最大差变大，所以只考虑相邻配对即可。

**判定与边界对照**：六种问法的判定分别是「段数 ≤ k」「天数 ≤ D」「总时 ≤ h」「可放 ≥ m 个」「对数 ≥ k」「可配 ≥ p 对」；`lo/hi` 初值依次是 `max/sum`、`max/sum`、`1/max`、`0/max-min`、`0/max-min`、`0/max-min`；只有「磁力球」是最大化模板（上取整），其余都是最小化（下取整）。

### 5.5 实数二分：eps 与固定迭代

**结论**：实数二分不要用 `while (lo < hi)`，也不建议用绝对 `eps` 单条件；**固定迭代 100 次**最稳，因为 double 只有 53 位尾数，约 52~60 次后区间就缩到机器精度，继续迭代没有意义但也不会出错。

| 终止方式 | 写法 | 风险 |
| --- | --- | --- |
| 固定次数 | `for (int i = 0; i < 100; i++)` | 无；次数略多，代价可忽略 |
| 绝对 eps | `while (hi - lo > 1e-9)` | 值域很大时 eps 可能低于 ulp，循环停滞 |
| 相对 eps | `while (hi - lo > 1e-9 * Math.max(1, hi))` | 较稳，但要处理 0 附近 |
| `while (lo < hi)` | 不写 | **可能死循环**：mid 等于端点后区间不再缩小 |

**机制**：每轮区间长度减半，100 轮后缩小 `2⁻¹⁰⁰ ≈ 7.9×10⁻³¹`；而 double 在 1 附近的 ulp 约 `2.2×10⁻¹⁶`，所以约 55 轮后 `mid` 就会等于 `lo` 或 `hi`，区间不再变化。固定次数循环保证终止，精度已达到 double 的极限。用 `eps` 时，`eps` 必须**大于该量级的 ulp**，否则区间会停滞在 ~ulp、`while (hi-lo > eps)` 可能永不退出。

**边界与代价**：判定式写成 `mid * mid < x` 在 `x` 极大时会溢出为 `Infinity`，此时恒为 false，二分会收敛到上界；需要 `x` 的量级在 `1e154` 以内，或改用 `mid < x / mid`。另外实数二分的答案通常要输出 `lo` 还是 `hi`，取决于判定用的是 `<` 还是 `<=`，差一个 ulp 的精度问题在 `printf("%.6f")` 层面通常看不出来，但边界测试会暴露。

### 5.6 二分答案的复杂度账本

**结论**：总复杂度 = `check` 的代价 × `log₂(搜索域宽度)`；搜索域是「值域」而不是「元素个数」，所以值域大（如 10⁹）时 log 也只有 30。

| 题 | check | 搜索域 | 总复杂度 | n=10⁵ 时的量级 |
| --- | --- | --- | --- | --- |
| 分割数组 | O(n) | `sum ≤ 10¹⁴` | O(n log sum) | 约 47n |
| 吃香蕉 | O(n) | `max ≤ 10⁹` | O(n log max) | 约 30n |
| 磁力球 | O(n)（排序后） | `range ≤ 10⁹` | O(n log n + n log range) | 约 30n + 排序 |
| K 小距离对 | O(n) | `range ≤ 10⁹` | O(n log n + n log range) | 约 30n + 排序 |
| 实数 sqrt | O(1) | 固定 100 次 | O(100) | 常数 |

**边界与代价**：如果 `check` 是 O(n log n)（例如每次重新排序），总复杂度变成 O(n log n log W)，n = 10⁵ 时约 30 × 1.7×10⁶ ≈ 5×10⁷，仍在可接受范围；但如果 `check` 是 O(n²)，二分答案就不划算了，应该回到 DP 或贪心。

---

## 6. 三分法与单峰

### 6.1 凸函数 / 单峰函数的极值

**结论**：若 `f` 在 `[lo, hi]` 上先减后增（单峰/凸），取两个三等分点 `m1 < m2`，比较 `f(m1)` 与 `f(m2)`：`f(m1) < f(m2)` 说明极小值不在 `m2` 右侧，`hi = m2`；否则 `lo = m1`。每轮排除 1/3。

```java
// 单峰（先减后增）函数求极小值点；固定 200 次，每次区间缩为 2/3
// 时间 O(迭代次数 × f 的代价)，空间 O(1)
static double ternaryMin(DoubleUnaryOperator f, double lo, double hi) {
    for (int i = 0; i < 200; i++) {
        double m1 = lo + (hi - lo) / 3;
        double m2 = hi - (hi - lo) / 3;
        if (f.applyAsDouble(m1) < f.applyAsDouble(m2)) hi = m2;
        else lo = m1;
    }
    return (lo + hi) / 2;
}
```

**机制**：若 `f(m1) < f(m2)`，则极小值不可能在 `(m2, hi]`：要么极小值在 `m1` 左侧，要么在 `[m1, m2]` 内，两种情况都被 `[lo, m2]` 覆盖。每轮丢掉 1/3，200 轮后区间缩为 `(2/3)²⁰⁰ ≈ 10⁻³⁵`，远超 double 精度。

**边界与代价**：三分法每次迭代要算 **2 次** `f`，二分只要 1 次；同样是 O(log) 轮，常数更差。对离散凸函数，更省的做法是二分「差分符号」：`f(mid+1) - f(mid) >= 0` 是一个单调谓词，一次比较就能砍一半。

### 6.2 离散版与整数实现

**结论**：整数域上不要写 `while (lo < hi)` 的三分——三等分点取整后可能让区间不缩小。做法是 `while (hi - lo > 3)` 时三分，最后在剩余 3~4 个点里暴力扫。

整数写法：`while (hi - lo > 3)` 时按 `m1 = lo + (hi-lo)/3`、`m2 = hi - (hi-lo)/3` 三分，收缩用 `hi = m2 - 1` / `lo = m1 + 1`（`m2`、`m1` 已被比较过，可安全排除），最后在剩余 ≤4 个点里线性扫。

**易错点**：整数域上若保留 `hi = m2`，`hi - lo` 很小时可能不缩小，导致死循环；这也是为什么整数三分要留一个「小范围暴力扫」的尾巴。

### 6.3 什么时候失效

| 失效场景 | 反例 | 原因 |
| --- | --- | --- |
| 非严格单峰（有平台） | `f = [3,1,1,1,2]` | 平台破坏极值点的唯一性/最左性；只求最小值仍可用，但要额外规则定位（如相等时同时缩两端） |
| 多峰（非凸） | `[0,10,1,2,3]` | 全局极小在 0 号位，三分可能把它排除 |
| 离散非凸 | `[5,4,3,2,1,4,2,3]` | 只保证局部下降，不保证全局 |
| 噪声函数 | 压测指标随参数波动 | `f(m1)` 与 `f(m2)` 的差被噪声淹没，收敛到随机点 |

**边界与代价**：`f(m1) == f(m2)` 的处理没有通用答案：可以两侧同时收缩（`lo = m1; hi = m2`），但这会破坏「每轮缩 1/3」的复杂度，最坏退化为 O(n)。若函数有平台，先确认「平台上的任意一点是否都可接受」；只求最小值时三分仍可用，但要补定位规则才能拿到最左/最右极值点。

### 6.4 与二分的关系

**结论**：三分法是「在导数符号上二分」的近似——凸函数的导数 `f'(x)` 单调，找 `f'(x) = 0` 是二分；三分法不显式求导，只用函数值比较来模拟导数符号，代价是每次两次求值。

| 方法 | 每轮求值 | 收敛因子 | 适用 |
| --- | --- | --- | --- |
| 二分导数 | 1 次 `f'` | 1/2 | 可解析求导、导数单调 |
| 三分 | 2 次 `f` | 2/3 | 只能求值、严格单峰 |
| 黄金分割 | 1 次 `f`（复用一点） | 0.618 | 只能求值、想省调用 |
| 整数差分二分 | 1 次 `f(mid), f(mid+1)` | 1/2 | 离散凸、可接受两次调用 |

**实践与追问**：面试里如果题目是「找峰值」「找最小值」，先问「是否严格单峰」；如果数据有平台，说明平台会破坏极值点的唯一性、需要额外定位规则，严格单峰时才直接套三分模板，这比硬写更加分。

---

## 7. 工程中的二分

### 7.1 `git bisect`：在版本历史上二分

**结论**：`git bisect` 就是「在提交序列上二分找第一个坏提交」。每次标记 good/bad，git 自动 checkout 中点提交，步数约 `log₂(N)`；1000 个提交约 10 步，100 万约 20 步。

```bash
git bisect start
git bisect bad                 # 当前版本有问题
git bisect good v1.2.0         # 这个版本正常；git 自动切到中间提交
git bisect good                # 测试后标记，或 git bisect bad，重复直到定位
git bisect reset
```

**机制**：git 在 `good..bad` 的提交集合上做二分，选择「能把候选集对半切」的提交（考虑分支合并时是 DAG 上的近似对半）。`git bisect run ./test.sh` 可自动化，脚本退出码约定：0 表示 good，1~127（除 125）表示 bad，**125 表示无法测试、跳过该提交**（`git-bisect(1)` 明确说明）。

**边界与代价**：二分的前提是「问题在 good 与 bad 之间单调存在」。如果中途某个提交修复了 bug、之后又回归，bisect 会指向错误的提交；如果测试本身不稳定（flaky），也会得到随机答案。工程上要求：测试可重复、构建可复现、依赖版本锁定。

### 7.2 配置阈值自动标定

**结论**：批量大小、超时时间、缓存容量这类参数，常写成「满足 SLO 的最大/最小值」；只要指标关于参数单调，就能用二分在少量实验内找到边界。

**机制**：先测 `batch = 1`（必满足）与 `batch = 10000`（必不满足）确定搜索域，再二分 `batch`，每次跑固定时长压测、取稳定段 p99，收敛到「满足 SLO 的最大 batch」。

**边界与代价**：真实指标**不严格单调**：GC 周期、连接池预热、机器噪声都会让 p99 抖动。典型剖面可能是 `[8ms, 12ms, 11ms, 18ms, 17ms, 45ms, 60ms]`——在 18ms 与 17ms 之间就有一次「反向」。此时纯二分可能停在噪声造成的假边界上。工程做法是：每个点重复测量取分位数、在候选边界附近做**线性扫描确认**、加滞回（hysteresis）避免参数来回跳。

### 7.3 限流参数搜索

**结论**：求「系统能承受的最大 QPS」本质是二分：`feasible(qps) = 错误率 < 1% 且 p99 < SLO`。搜索域取历史峰值的 0.5~4 倍，`check` 是固定时长的压测。

**机制**：与 7.2 相同，但更危险：系统有**状态残留**（连接、缓存、队列积压），上一次高压测试会污染下一次。做法是每档之间留冷却时间、从低到高逐档加（或每档重建实例），并把「最大 QPS」定义为「连续 N 分钟满足 SLO」而非「瞬时通过」。

**边界与代价**：限流阈值不是常数——它随流量特征（读写比、payload 大小）变化。二分出来的值应作为**初始值**，线上再用自适应限流（如基于 Little's Law 的并发度控制）动态调整。

### 7.4 日志时间定位

**结论**：日志按时间递增，找「第一条时间 ≥ T 的日志」就是 lower_bound；文件内直接二分偏移，多文件先按首尾时间戳二分定位文件。

**机制**：单文件可按行偏移二分（需要预建行索引或定长记录）；更常见的是**稀疏索引**：每 N 条记录存一个 `(timestamp, offset)`，先二分索引，再在块内顺序扫。这正是 Kafka 时间索引和 SSTable 的做法（见 7.5）。

**边界与代价**：日志时间可能**不严格递增**（多线程写入、时钟回拨、时区混用），此时二分只保证「近似定位」，需要在命中点前后再扫一段确认。跨时区日志必须先统一到 UTC 再二分。

### 7.5 存储与数据库里的二分

| 系统 | 二分对象 | 说明 |
| --- | --- | --- |
| InnoDB B+ 树 | 页内 Page Directory 槽 + 树内节点 | 槽上二分后组内链表走 ≤8 步，再逐层下降 |
| Kafka | 稀疏 offset/time 索引 | `AbstractIndex#largestLowerBoundSlotFor` 二分索引项，再顺序扫 ≤4KB |
| Lucene | term block（.tim） | 块内二分 + 前缀共享 |
| Redis zset | 跳表 | 每层「能右则右」，等价于多级二分 |
| `TreeMap` | 红黑树 | `floor/ceiling` 即前驱后继二分 |

**机制（InnoDB）**：B+ 树的每个页尾有 Page Directory，每槽管辖 4~8 条记录；页内查找先对槽二分（`page0cur.cc#page_cur_search_with_match`），再在槽内链表走几步。树高通常 3~4 层，所以一次等值查询约 3~4 次页访问 + 每页 7~8 次槽二分与 ≤8 步组内查找，把「磁盘 I/O 次数」压到对数级——这是「二分思想 + 高扇出」的典型工程化（细节见 [MySQL 索引原理：B+ 树、聚簇索引与索引设计](../mysql/index-and-bplus-tree.md) 与[树、遍历与平衡树](trees-traversal-and-balanced-trees.md)）。

**边界与代价**：存储上的二分优化的是 **I/O 次数**，不是比较次数；页内比较再快也要先把页读进内存。所以「把节点做大、把树做矮」比「减少比较」更重要，这与内存二分的优化方向正好相反。

---

## 8. 边界与翻车清单

### 8.1 十二个必测边界

| 场景 | 症状 | 修法 |
| --- | --- | --- |
| 空数组 | `hi = -1`，模板二返回 0 | 明确返回 0 或 -1 的语义 |
| 单元素 | `lo == hi`，循环不进 | 单独确认返回值 |
| target 小于最小值 | 返回 0（插入位置）或 -1 | 调用方判 `idx < n` |
| target 大于最大值 | 返回 n（插入位置） | 调用方判 `idx < n` 再取值 |
| 全相同元素 | 标准库返回任意一个；lower_bound 返回 0 | 要 first/last 必须自己写 |
| 重复元素 | `Arrays.binarySearch` 位置不定 | 用 lower/upper bound |
| `lo + hi` 溢出 | 负下标，`ArrayIndexOutOfBoundsException` | `lo + (hi-lo)/2` 或 `>>> 1` |
| `lo = mid` 配下取整 | 死循环 | mid 上取整 |
| 负下标的 `>>> 1` | 巨大正数 | 改用 `lo + (hi-lo)/2` |
| 浮点 `while (lo < hi)` | 死循环 | 固定迭代次数 |
| 谓词不单调 | 结果时对时错 | 第 8.3 节 |
| 二维矩阵空行 | `m[0]` 越界 | 先判 `m == null || m.length == 0` |

### 8.2 四组自检 + 两个附加

写完二分，至少跑六组：空数组 `[]`；单元素 `[5]`（查 5、4、6）；全满足（答案应为 0）；全不满足（答案应为 n）；全相同 `[7,7,7,7]`（first/last 应为 0/3）；边界值 `Integer.MIN_VALUE` / `MAX_VALUE`。这六组能覆盖 90% 的 off-by-one。

### 8.3 谓词不单调：最常见的根因

**结论**：二分返回错误答案时，先别怀疑边界，先验证「谓词是否真的单调」。用一个 O(n) 的暴力解在小数据上对拍，是定位这类问题最快的方法。

| 根因 | 例子 | 验证方法 |
| --- | --- | --- |
| 数据没排序 / 排错序 | 按 `id` 排却按 `time` 二分 | 打印相邻元素，检查比较符 |
| 比较符与排序方向不一致 | 降序数组用升序模板 | 统一比较方向 |
| 浮点误差导致边界抖动 | `mid * mid` 与 `x` 在边界反复 | 用整数/定点，或加 eps |
| check 函数不是最优判定 | 贪心写错，低估可行性 | 小数据暴力对拍 |
| 业务指标有噪声 | 压测 p99 非单调 | 重复测量、邻域扫描确认 |
| 多字段排序的「相等」不传递 | `Comparator` 违反传递性 | 检查比较器契约 |

**机制**：二分只做一件事——「根据 `P(mid)` 的真假丢掉一半」。它不验证 `P` 的形状；`P` 不单调时它仍会收敛，只是收敛到**任意**边界。这就是为什么二分的 bug 往往表现为「有时候对、有时候错」，而不是必现崩溃。

---

## 9. 面试口述

### 9.1 先写模板，再套题

**结论**：面试时不要一上来就针对题目写循环，先声明「我用左闭右开的 lower_bound 模板」，再写谓词。模板是骨架，谓词是填空，这样面试官能跟着你的不变式走。

**机制**：顺序是「澄清（有序？重复？返回什么？）→ 定谓词（第一个满足 P 的位置）→ 定边界（答案域 `[0, n]` 还是 `[0, n-1]`）→ 写模板 → 验边界（空、单元素、全真、全假）→ 说复杂度（含二分答案的 check 代价与搜索域）」。

### 9.2 怎么向面试官解释不变式

**结论**：一句话说清「区间里始终包含答案」，再补一句「每次迭代区间严格缩小」，最后用一个分支举例说明「被丢掉的一半为什么不可能含答案」。

**口述示范**：

> 我维护的是左闭右开区间 `[lo, hi)`，不变式是「`lo` 左边全部小于 target，`hi` 右边全部大于等于 target」，所以第一个大于等于 target 的位置一定在 `[lo, hi]` 里。看中点：如果 `a[mid] < target`，那么 `mid` 和它左边都不可能，`lo = mid + 1`；否则 `mid` 可能是答案，只能 `hi = mid`。因为 `mid < hi` 恒成立，每次 `hi - lo` 至少减一，所以不会死循环；退出时 `lo == hi`，就是答案——这一段覆盖了不变式、排除依据、终止性与返回值。

### 9.3 为什么「二分很简单，但 90% 的人写错」

**结论**：因为二分有**四个互相耦合的决定**——区间开闭、循环条件、mid 归属、返回值语义——任意两个不一致就会 off-by-one；而它的错误又常常只在特定输入上出现，测试不容易覆盖。

**机制**：区间开闭决定 `hi` 初值；循环条件必须与开闭匹配；`mid` 归属（`hi = mid` 还是 `mid-1`）决定会不会漏元素；返回值语义决定调用方怎么写。四个决定任意两个不一致就 off-by-one。

历史上这不是夸张：据 Bentley《Programming Pearls》记载，二分查找 1946 年就公开发表，但第一个「对所有 n 都正确」的实现到 1962 年才出现；他在贝尔实验室的课上让职业程序员写二分，绝大多数人第一版都有 bug（常被转述为「90%」）。2006 年 Joshua Bloch 又发现 JDK 的二分和归并排序存在 `(low+high)/2` 溢出，说明连标准库也会栽在细节上。

**边界与代价**：所以工程上更可靠的做法是**只维护一套模板**（本文推荐左闭右开的 lower_bound），所有变体都从它派生；而不是每道题重新发明一遍循环。

### 9.4 30 秒答题示范

**问**：手写一个二分查找，并说明如果有重复元素怎么办。

> 我先写通用模板：左闭右开 `[0, n)`，循环 `while (lo < hi)`，中点 `lo + (hi-lo)/2`；`a[mid] < target` 时 `lo = mid+1`，否则 `hi = mid`；返回 `lo`，它是第一个大于等于 target 的位置。判断存在要补一句 `lo < n && a[lo] == target`。这样重复元素天然返回第一个；要最后一个就用「第一个大于 target 的位置减一」。复杂度 O(log n)、空间 O(1)。如果面试官要闭区间写法，我也能写，但我会明确说重复时返回任意一个，和 `Arrays.binarySearch` 的契约一致。

---

## 高频追问集

**Q1：二分查找的时间复杂度是多少？下界怎么证明？**
要点：O(log n) 次比较、O(1) 空间；比较模型下判定树有 n+1 个叶子，高度至少 `⌈log₂(n+1)⌉`，所以 Ω(log n) 是最优的。真实机器上还要算 cache miss 与分支误预测的常数。

**Q2：`mid = (lo + hi) >>> 1` 为什么不会溢出？**
要点：`lo + hi` 溢出后位模式仍是正确的 32 位和，无符号右移一位等于 `⌊(lo+hi)/2⌋`；但它要求 `lo、hi` 非负，负下标要用 `lo + (hi-lo)/2`。JDK 21 的 `Arrays#binarySearch0` 用的就是 `>>> 1`。

**Q3：`Arrays.binarySearch` 未找到时为什么返回 `-(insertion point)-1`？**
要点：插入位置 0 的负数仍是 0，会和「命中 0 号位」冲突；减 1 后未命中空间是 `[-1, -n-1]`，用 `>= 0` 即可区分，`~ret` 还原插入位置。插入位置的定义是「第一个大于 key 的下标」，即 upper_bound 语义。

**Q4：重复元素时 `Arrays.binarySearch` 返回第几个？**
要点：不保证，命中即返回；实测 `[1,2,3,3,3,3,4]` 查 3 返回 3。要第一个必须自己写 lower_bound；标准库的「任意一个」是契约，不是 bug。

**Q5：lower_bound 和 upper_bound 有什么区别？**
要点：第一个 `>= t` 与第一个 `> t`，只差一个比较符；`count = upper - lower`，`last = upper - 1`。C++ 的 `std::lower_bound/upper_bound` 是同一语义；Java 没有直接对应，`Arrays.binarySearch` 的插入位置是 upper_bound 语义。

**Q6：旋转数组有重复元素时为什么最坏 O(n)？**
要点：当 `a[lo] == a[mid] == a[hi]` 时无法判断哪一半有序，只能两端各缩一步；构造「只有一个不同值、其余全相同」的数组，实测 n=10⁶ 时迭代 500001 次，而严格递增旋转只需 19 次。信息不足，不是实现问题。

**Q7：二分答案需要满足什么条件？**
要点：单调性（可行域是前缀或后缀）、可判定（check 能在 O(n) 内完成）、范围有界（lo/hi 初值必须一个可行一个不可行）；三者缺一不可，其中单调性必须证明而非假设。

**Q8：最大化最小值的模板为什么要 mid 上取整？**
要点：`lo = mid` 分支在 `hi = lo+1` 时，若 mid 向下取整则 `mid == lo`，区间不缩小，死循环；上取整保证 `mid > lo`，每轮严格收缩。最小化模板配 `hi = mid`，下取整即可，因为 `mid < hi` 恒成立。

**Q9：实数二分的 eps 怎么选？**
要点：优先固定迭代 100 次（double 约 52~60 次就到机器精度，100 次足够且必定终止）；用 eps 时要大于该量级的 ulp，值域大时改用相对 eps；不要写 `while (lo < hi)`，mid 可能等于端点导致死循环。

**Q10：三分法什么时候失效？**
要点：非严格单峰（有平台）时 `f(m1) == f(m2)` 无法判断方向；多峰、离散非凸、带噪声的函数都不能保证全局最优。另外三分每轮两次求值，常数比二分差分差；离散凸函数更适合二分 `f(mid+1)-f(mid)` 的符号。

**Q11：二分结果时对时错，怎么排查？**
要点：先验证谓词单调性（打印相邻元素、用小数据暴力对拍），再查比较符与排序方向、浮点边界、check 函数是否等价于最优判定；二分不会崩，只会返回任意边界，所以「偶发错误」几乎都是单调性被破坏。

**Q12：链表能不能二分？`Collections.binarySearch(LinkedList)` 复杂度多少？**
要点：名义上可以，实际 O(n)：`iteratorBinarySearch` 用迭代器逐段移动找中点，总移动量有界但仍线性；size < 5000 时走 `indexedBinarySearch`，每次 `get(mid)` 是 O(n)。有序链表查找应换跳表或 `TreeSet`。

---

## 参考资料

- OpenJDK 21 源码（Corretto 21.0.6 的 `src.zip`，逐行核对）：
  - `java.util.Arrays#binarySearch(int[], int)`（`Arrays.java:1659`）、`#binarySearch(int[], int, int, int)`（`1695`）
  - `java.util.Arrays#binarySearch0(int[], int, int, int)`（`1702-1719`，闭区间、`>>> 1`、`-(low+1)`）
  - `java.util.Arrays#binarySearch0(Object[], int, int, Object)`（`2225-2245`，元素强转 `Comparable`）
  - `java.util.Arrays#binarySearch0(double[], int, int, double)`（`2028-2053`，NaN 与 -0.0 的位模式比较）
  - `java.util.Collections#binarySearch(List, T)`（`Collections.java:213-219`）、`#indexedBinarySearch`（`221-239`）、`#iteratorBinarySearch`（`241-261`）、`#get(ListIterator, int)`（`267-280`）、`BINARYSEARCH_THRESHOLD = 5000`（`106`）
  - `java.util.TreeMap#getFloorEntry`（`TreeMap.java:460`）、`#getCeilingEntry`（`427`）、`#getHigherEntry`（`493`）、`#getLowerEntry`（`524`）
- Joshua Bloch, *Extra, Extra - Read All About It: Nearly All Binary Searches and Mergesorts are Broken*, Google Research Blog, 2006 —— `(low+high)/2` 溢出与 `>>> 1` 修复的出处。
- Jon Bentley, *Programming Pearls*（第 2 版）第 4 章 —— 二分查找的历史（1946 年提出、1962 年首个正确实现）与课堂实验的转述来源。
- Thomas H. Cormen 等，《算法导论》第 3 版：2.3 节练习 2.3-5（二分查找的循环不变式证明）、第 8 章（比较模型下界）。
- `git-bisect(1)` man page —— `git bisect run` 的退出码约定（0 good，1~127 bad，125 skip）。
- 库内交叉阅读：[数组、链表与双指针](arrays-linked-lists-and-two-pointers.md)（排除法证明、边界自检）、[复杂度与摊还分析](complexity-and-amortized-analysis.md)（下界与主定理）、[排序与选择](sorting-and-selection.md)（有序性从哪来、quickselect 与二分的区别）、[动态规划](dynamic-programming.md)（二分答案不成立时的退路）、[跳表与 Redis 有序集合](../redis/skiplist-and-sorted-set.md)（链表上的对数查找）、[MySQL 索引原理：B+ 树、聚簇索引与索引设计](../mysql/index-and-bplus-tree.md)（页内二分与高扇出）。

---

## 附：一页速记

| 主题 | 一句话记住 |
| --- | --- |
| 本质 | 单调谓词上找第一个 true；每次排除一半 |
| 复杂度 | `⌈log₂(n+1)⌉` 次比较；下界 Ω(log n) |
| 模板一 | 闭区间 `[lo,hi]`、`while (lo<=hi)`、`mid±1`、未找到 `-(lo+1)` |
| 模板二 | 左闭右开 `[0,n]`、`while (lo<hi)`、`hi=mid`、退出 `lo==hi` 即答案 |
| lower/upper | 只差一个比较符：`<` vs `<=`；`count = upper - lower` |
| mid | `lo+(hi-lo)/2` 通用；`>>>1` 仅非负；`lo=mid` 必须上取整 |
| 标准库 | `Arrays#binarySearch` 未命中返回 `-(插入位置)-1`（upper_bound 语义）；重复返回任意一个 |
| 链表二分 | `Collections#binarySearch` 对 LinkedList 是 O(n)；别用 |
| 内置二分 | `TreeMap#floorKey/ceilingKey/higherKey/lowerKey`，O(log n)，缺失返回 null |
| 旋转数组 | 判断哪半有序；有重复时三点相等只能缩两端，最坏 O(n) |
| 峰值 | 相邻互异时比较 `a[mid]` 与 `a[mid+1]`；`hi=mid`、`while (lo<hi)` |
| 矩阵 | 行列有序走阶梯 O(m+n)；整体展平有序才 O(log mn) |
| 平方根 | 整数用 long 防溢出；实数固定 100 次迭代 |
| 二分答案 | 单调 + 可判定 + 有界；最小化 `hi=mid`，最大化 `lo=mid` 且上取整 |
| 实数二分 | 不要 `while (lo<hi)`；固定次数或相对 eps |
| 三分法 | 每轮丢 1/3，两次求值；平台/多峰/噪声下失效 |
| 工程 | `git bisect` 版本二分；阈值标定、限流、日志时间、B+ 树页目录 |
| 翻车 | 空、单元素、全相同、溢出、浮点死循环、谓词不单调 |
| 口述 | 先说不变量，再说排除依据，最后说终止与返回值 |
