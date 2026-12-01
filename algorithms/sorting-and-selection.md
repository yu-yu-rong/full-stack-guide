# 排序算法与工程选型：从快排分区到 TimSort 与快速选择

> 一句话概括：排序面试真正考的不是默写十种算法，而是能否说清「每种算法的代价从哪来、JDK 为什么基本类型用双轴快排而对象用 TimSort、以及什么时候该换非比较排序或只做快速选择」；分区边界、稳定性契约与最坏情况，才是区分背题和懂工程的分水岭。

预计阅读时间：大约 85 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

版本基线：源码与示例以 JDK 21（LTS）为基线；JDK 25 是当前最新 LTS，本文示例统一用 Java 21。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚学排序 | 第 1 章、2.1、3.1、文末速记 | 每种排序一句话思想、复杂度表怎么读、稳定是什么意思 |
| 中级 / 日常开发 | 1~4 章、5.6、6.1、9.1~9.4 | 快排分区怎么写对、`Arrays.sort` 到底调了什么、比较器怎么写不翻车 |
| 高级 / 准备面试 | 3.2~3.4、5.2~5.5、第 6 章、第 8 章 | 最坏 O(n²) 的触发与防御、TimSort 的 run/归并策略、快速选择的期望分析 |
| 资深 / 做技术选型 | 7.4、第 9 章、第 10 章 | 非比较排序的前提、数据库外部排序、对象排序的内存账本 |

目录：

1. 一张总览表：十种排序的坐标
2. 基础排序：为什么「笨」算法仍是工程基石
3. 快速排序：分区就是全部
4. 归并排序：稳定与外部排序的地基
5. TimSort：为真实数据设计的归并
6. JDK 源码走读：`Arrays#sort` 的四条分派路径
7. 非比较排序：O(n) 的前提与失效场景
8. 快速选择：只要第 k 个
9. 工程选型：从库函数到数据库
10. 边界与翻车清单
11. 高频追问集
12. 参考资料

---

## 1. 一张总览表：十种排序的坐标

### 1.1 全览表

**结论**：先记住「时间三态 + 空间 + 稳定 + 原地 + 一句话思想」，再记实现细节；面试里 80% 的排序问题都能被这张表拆解。

**机制**：

| 算法 | 最好 | 平均 | 最坏 | 额外空间 | 稳定 | 原地 | 一句话核心思想 | 典型适用 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 冒泡 | `Ω(n)`（带 flag） | `Θ(n²)` | `O(n²)` | `O(1)` | 是 | 是 | 相邻逆序就交换，每轮把最大值「冒」到末尾 | 教学、极小数组 |
| 选择 | `Θ(n²)` | `Θ(n²)` | `O(n²)` | `O(1)` | 否 | 是 | 每轮线性找最小，放到已排区末尾 | 写次数敏感（交换 ≤ n-1） |
| 插入 | `Ω(n)` | `Θ(n²)` | `O(n²)` | `O(1)` | 是 | 是 | 把当前元素插入前面有序区 | 小数组、近乎有序 |
| 希尔 | `Ω(n log n)` | 取决于增量 | 取决于增量 | `O(1)` | 否 | 是 | 按 gap 分组做插入排序，逐步缩小 gap | 嵌入式、禁止递归/分配 |
| 归并 | `Θ(n log n)` | `Θ(n log n)` | `O(n log n)` | `O(n)` | 是 | 否 | 分治后合并两个有序段 | 稳定排序、链表、外部排序 |
| 快排 | `Ω(n log n)` | `Θ(n log n)` | `O(n²)` | `O(log n)` 栈 | 否 | 是 | 选 pivot 分区，再递归两侧 | 内存排序、原地、常数小 |
| 堆排 | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(1)` | 否 | 是 | 建堆后反复把堆顶换到末尾 | 最坏保证 + 空间极紧 |
| 计数 | `O(n+k)` | `O(n+k)` | `O(n+k)` | `O(n+k)` | 是 | 否 | 值域计数 + 前缀和定位 | 小整数键、年龄/分数 |
| 桶 | `O(n+k)` | `O(n+k)`（均匀） | `O(n²)`（全挤一桶） | `O(n+k)` | 是（桶内稳定） | 否 | 按值域分桶，桶内再排 | 均匀分布浮点、样本分桶 |
| 基数 | `O(d(n+b))` | `O(d(n+b))` | `O(d(n+b))` | `O(n+b)` | 是 | 否 | 从低位到高位，每位稳定排序 | 定长整数、字符串 |

**边界与代价**：希尔的界强依赖增量序列——原始 `n/2` 最坏 `O(n²)`，Knuth `3h+1` 约 `O(n^1.5)`，Sedgewick 约 `O(n^{4/3})`；只说「希尔 O(n^1.3)」而不说序列，是不严谨的。

**实践与追问**：这张表是「坐标」不是「结论」，真实选型还要看数据分布、稳定性、内存与语言实现；下一章从最容易被低估的插入排序开始拆。

### 1.2 三个维度与比较排序的下界

**结论**：比较模型、稳定性、原地性互相独立：「比较排序」决定下界，「稳定」决定多键排序能否偷懒，「原地」决定内存账本；任何只靠两两比较的排序，最坏都需要 `Ω(n log n)`。

**机制**：

| 维度 | 含义 | 影响 |
| --- | --- | --- |
| 是否基于比较 | 只通过 `compare` 获取顺序信息 | 比较排序有 `Ω(n log n)` 下界；非比较排序利用键的结构绕过它 |
| 是否稳定 | 相等元素的相对次序不变 | 多键排序、增量更新、UI「同分保持原顺序」 |
| 是否原地 | 额外空间 `O(1)` 或 `O(log n)` | 大数据/嵌入式/避免 GC 压力 |

下界来自决策树：`n` 个元素有 `n!` 种排列，二叉树至少要有 `n!` 个叶子，高度 `≥ log2(n!) = Θ(n log n)`。`log2(n!) = n log2 n - 1.44n + O(log n)`；`n = 100 万` 时下界约 `2000 万` 次比较，快排平均 `1.39 n log2 n` 已经贴着下界。

**边界与代价**：非比较排序不是「更快的比较排序」，而是换了前提——键必须能映射到可索引的整数空间；一旦键是任意对象或值域巨大，就退回比较模型。稳定也不是「更好」：稳定归并要 `O(n)` 辅助空间，不稳定快排原地且更快。

**实践与追问**：被问「快排和归并怎么选」，先反问约束——要不要稳定？能否接受 `O(n)` 额外内存？数据在内存还是磁盘？说「基数排序 O(n) 更快」必须补前提：定长键、值域可控、需要 `O(n+b)` 空间。

### 1.3 稳定性值多少钱

**结论**：稳定性只在「相等键可区分」时有意义；基本类型相等就完全一样，稳定性不可观测；对象相等键可能携带不同 payload，稳定性决定结果是否可预期。

**机制**：稳定排序保证：若 `a` 在 `b` 前且 `compare(a,b) == 0`，排序后 `a` 仍在 `b` 前。归并/TimSort 靠「合并时相等取左段」，插入排序靠「严格大于才后移」，快排/堆排的远距离交换会破坏它。

**边界与代价**：稳定的代价通常是额外空间（归并 `O(n)`）或常数（TimSort 的 run 管理与 galloping）；键本身全序且无重复时，稳定性没有收益。

**实践与追问**：多键排序两条路——① 稳定排序，从**次要键到主要键**依次排；② 比较器链（`thenComparing`）一次排完。后者只需一次 `O(n log n)`，通常更划算（9.2）。

---

## 2. 基础排序：为什么「笨」算法仍是工程基石

### 2.1 插入排序：逆序对决定了它的全部代价

**结论**：插入排序是 `Θ(n + inv)`，`inv` 为逆序对数；因此它在**小数组**和**近乎有序**数据上最快，在逆序数组上退化为 `Θ(n²)`。

**机制**：维护前缀有序，把 `a[i]` 插入正确位置；元素跨过的距离恰好是「它前面比它大的元素个数」，即它贡献的逆序对，所有移动次数之和就是整个数组的逆序对数。

```java
/** 插入排序：Θ(n + inv)，最坏 Θ(n²)；空间 O(1)；稳定。 */
static void insertionSort(int[] a) {
    for (int i = 1; i < a.length; i++) {
        int x = a[i], j = i - 1;
        while (j >= 0 && a[j] > x) { a[j + 1] = a[j]; j--; }  // 严格大于 → 稳定
        a[j + 1] = x;
    }
}

/** 区间版：对 a[lo, hi) 排序，供快排 cutoff 调用；O(k²)，k = hi - lo。 */
static void insertionSort(int[] a, int lo, int hi) {
    for (int i = lo + 1; i < hi; i++) {
        int x = a[i], j = i - 1;
        while (j >= lo && a[j] > x) { a[j + 1] = a[j]; j--; }
        a[j + 1] = x;
    }
}
```

用 `n = 1000` 的严格逆序数组实测（JDK 21）：比较 `499500` 次、移动 `499500` 次，正好 `n(n-1)/2`；完全有序时只比较 `n-1` 次、移动 0 次。

**边界与代价**：逆序对是 `O(n²)` 时它就是 `O(n²)`；二分插入能把**比较**降到 `O(n log n)`，但**移动**仍是 `O(n²)`，对数组没有实质帮助（除非比较极贵）。内层用严格大于才稳定。

**实践与追问**：JDK 在小数组上仍用它：`DualPivotQuicksort` 在 `size < 44` 时直接插入排序（`MAX_INSERTION_SORT_SIZE`），`TimSort` 用 `binarySort` 把短 run 补到 `minRun`——常数比任何分治都小，且无递归、无分配。逆序对为 `k` 时是 `O(n + k)`，时间戳日志、增量追加列表就属于这类。

### 2.2 冒泡与选择：一个赢在自适应，一个赢在写次数

**结论**：冒泡的交换次数等于逆序对数，带 `swapped` 标志时最好 `Ω(n)`；选择的比较次数恒为 `n(n-1)/2`，交换不超过 `n-1`，且不稳定。

**机制**：

冒泡每轮比较相邻元素、逆序就交换，因此每次交换恰好消除一个相邻逆序对；某轮没有交换即可提前退出。选择每轮线性找最小值，与 `a[i]` 交换一次，所以交换次数不超过 `n-1`，但比较次数恒为 `n(n-1)/2`。

| 维度 | 冒泡 | 选择 | 插入 |
| --- | --- | --- | --- |
| 比较次数 | 最坏 `n(n-1)/2`，最好 `n-1` | 恒 `n(n-1)/2` | `inv + O(n)` |
| 交换/移动次数 | `= inv` | `≤ n-1` | `= inv` |
| 自适应 | 有（flag） | 无 | 有 |
| 稳定 | 是（严格大于才换） | 否 | 是 |

**边界与代价**：冒泡的「提前退出」只在**完全有序**时有意义，只要还有少量逆序对，仍要走满 `O(n²)`；选择排序自适应为零，哪怕已有序也要扫 `n(n-1)/2` 次。它唯一的优势是**写次数少**，适合 Flash/EEPROM 这类写放大昂贵的介质。

**实践与追问**：同阶下插入更快——移动是连续内存搬移、缓存友好，逆序对少时自适应更细。选择排序不稳定的例子：`[2a, 2b, 1]` 第一轮把 `1` 与 `2a` 交换，得到 `[1, 2b, 2a]`，远距离交换打乱了相等元素次序。

### 2.3 希尔排序：插入排序的「预搬移」

**结论**：希尔按递减的 gap 做分组插入排序，让元素先大步长跳到大致位置；最后 `gap = 1` 时逆序对已经很少，实际接近 `O(n log n)`。

**机制**：对每个 gap，把下标模 gap 同余的元素看作子数组各自插入排序；gap 从大到小，最终必须为 1。

```java
/** 希尔排序（Knuth 3h+1）：最坏约 O(n^1.5)；空间 O(1)；不稳定。 */
static void shellSort(int[] a) {
    int n = a.length, h = 1;
    while (h < n / 3) h = 3 * h + 1;                  // 1, 4, 13, 40, ...
    for (; h >= 1; h /= 3)
        for (int i = h; i < n; i++) {
            int x = a[i], j = i;
            while (j >= h && a[j - h] > x) { a[j] = a[j - h]; j -= h; }
            a[j] = x;
        }
}
```

**边界与代价**：不稳定——跨 gap 的交换会越过相等元素；复杂度完全由增量序列决定（`n/2` 最坏 `O(n²)`，`3h+1` 约 `O(n^1.5)`，Sedgewick 约 `O(n^{4/3})`）；序列不以 1 结尾则排序不正确，有公因子时某些位置永远不会被比较到。

**实践与追问**：它的价值是「原地、无递归、无额外分配、十几行」，在栈极小或禁止动态分配的嵌入式环境仍有一席之地；业务代码直接 `Arrays.sort`。

---

## 3. 快速排序：分区就是全部

### 3.1 Lomuto 与 Hoare：边界语义完全不同

**结论**：Lomuto 简单、pivot 最终落在 `p`，但交换多、全相等时退化；Hoare 交换少、天然把等于 pivot 的元素分到两侧，但返回值**不是 pivot 下标**，用错会死循环或漏排。

**机制**：Lomuto 用 `i` 标记 `< pivot` 区的右边界，扫描 `j`，每个 `<= pivot` 就与 `a[i]` 交换，最后把 pivot 换到 `i`。Hoare 用两个指针相向扫描、交换逆序对：

```java
/** Hoare：返回 j，保证 [lo,j] <= pv、[j+1,hi] >= pv；pivot 不一定就位。 */
static int hoare(int[] a, int lo, int hi) {
    int pv = a[lo], i = lo - 1, j = hi + 1;
    while (true) {
        do { i++; } while (a[i] < pv);        // pv 在数组内，天然挡住越界
        do { j--; } while (a[j] > pv);
        if (i >= j) return j;
        int t = a[i]; a[i] = a[j]; a[j] = t;
    }
}
```

| 维度 | Lomuto | Hoare |
| --- | --- | --- |
| pivot 位置 | 分区后就在 `p` | 不保证，只保证两侧划分 |
| 交换次数 | 每个 `<= pv` 都可能交换，偏多 | 只交换逆序对，期望约为 Lomuto 的 1/3 |
| 全相等数组 | 每次只缩小 1 个元素 → `O(n²)` | 从两端向中间夹，均分 → `O(n log n)` |
| 边界难度 | 低 | 高：必须 `i >= j` 才停，递归用 `[lo,j]`、`[j+1,hi]` |
| 典型用途 | 教学、快速选择 | 工业快排、`sort` 库 |

**边界与代价**：Hoare 的经典死循环是 `while (a[i] < pv) i++;` 不加 `i <= hi`——pivot 是最大值时 `i` 越界；用 `do-while` + pivot 哨兵可省边界检查，但要求 pivot 确实在数组内。另一个高频错误是把 Hoare 的返回值当 Lomuto 的 `p`，递归成 `[lo,p-1]`/`[p+1,hi]`，结果漏元素或死循环。

**实践与追问**：手写快排建议先写 Lomuto 保证正确，再说明工业实现用 Hoare/双轴是为了减少交换与缓存未命中：它只交换真正逆序的元素，两个指针顺序扫描，分支可预测。

### 3.2 pivot 选择：固定端点为什么必然出事

**结论**：固定取首/尾做 pivot，遇到**已排序**或**逆序**输入时每次分区都是 `1 : n-1`，退化为 `O(n²)`；随机化把最坏变成概率事件，三数/五数取中让常见有序输入也能取到近似中位数。

**机制**：

| 策略 | 有序输入 | 逆序输入 | 对抗性输入 | 代价 |
| --- | --- | --- | --- | --- |
| 固定首/尾 | `O(n²)` | `O(n²)` | 可构造 | 无 |
| 随机 | 期望 `O(n log n)` | 期望 `O(n log n)` | 期望 `O(n log n)` | 一次随机数 |
| 三数取中 | `O(n log n)` | `O(n log n)` | 仍可构造（antiqsort） | 3 次比较 |
| 五取样（JDK） | 好 | 好 | 配合深度兜底 | 少量比较 |

随机化的关键不是「更快」，而是**消除输入与 pivot 的相关性**：对任意固定输入，期望是 `O(n log n)`，最坏 `O(n²)` 的概率随 `n` 指数下降。三数取中解决「有序数组」这一最常见退化，但它仍是确定性的，能被专门构造的序列打败（McIlroy 的 killer adversary）。

**边界与代价**：随机数有几纳秒成本，极小数组上不划算；JDK 用「五取样 + 小区间插入 + 深度超限切堆排」，把随机性换成确定性兜底。

**实践与追问**：问「最坏 `O(n²)` 怎么防」，答三层：① 随机化/三数取中降低触发概率；② 三路分区处理重复；③ 内省在递归过深时切堆排。JDK 21 的深度上限是 `MAX_RECURSION_DEPTH = 64 * 6 = 384`（每层累加 `DELTA = 6`），超过就 `heapSort`。

### 3.3 二路、三路与 Dutch Flag

**结论**：二路把数组分成 `< pivot` 与 `>= pivot`，全相等时一侧为空、递归深度 `n`；三路一次把 `<`、`==`、`>` 分好，等于区不再参与递归，全相等数组降到 `O(n)`。

**机制**：

```text
二路：[ < pivot | >= pivot ]      每次只固定一个位置，重复多 → 等于区被反复切分
三路：[ < pivot | == pivot | > pivot ]
  a[i] <  p → swap(a[lt++], a[i++])
  a[i] >  p → swap(a[i], a[gt--])   // i 不前进，换来的元素还没看
  a[i] == p → i++
```

```mermaid
flowchart LR
    A["lo"] --> B["&lt; pivot<br/>[lo, lt)"]
    B --> C["== pivot<br/>[lt, gt]"]
    C --> D["&gt; pivot<br/>(gt, hi]"]
```

```java
/** 三路快排：期望 O(n log n)，全相等 O(n)；原地；不稳定。 */
static void quick3(int[] a, int lo, int hi) {
    while (lo < hi) {
        int r = lo + ThreadLocalRandom.current().nextInt(hi - lo + 1);
        int t = a[r]; a[r] = a[hi]; a[hi] = t;              // 随机 pivot 换到末尾
        int pv = a[hi], lt = lo, i = lo, gt = hi;
        while (i <= gt) {
            if (a[i] < pv)      { t = a[lt]; a[lt++] = a[i]; a[i++] = t; }
            else if (a[i] > pv) { t = a[i]; a[i] = a[gt]; a[gt--] = t; }
            else i++;
        }
        if (lt - lo < hi - gt) { quick3(a, lo, lt - 1); lo = gt + 1; }  // 先递归短侧
        else                   { quick3(a, gt + 1, hi); hi = lt - 1; }
    }
}
```

实测：20 万个只取 `{0,1,2}` 的随机数组，三路快排毫秒级完成且有序；换成二路分区，同样数据会退化成接近 `O(n²)`。

**边界与代价**：三个指针更新顺序极易写错——`a[i] > pv` 时**不能** `i++`（从 `gt` 换来的元素还没检查）；`gt` 初值必须是 `hi`（pivot 已换到 `hi`），循环条件必须是 `i <= gt`。写错的表现通常是死循环或越界，而不是「结果稍微不对」。

**实践与追问**：JDK 双轴本质也是三段：`< p1`、`[p1,p2]`、`> p2`；五个取样点不严格递增（重复多）时退化为单轴三路（`DualPivotQuicksort#sort` 的 `else` 分支）。三路不稳定，因为 `lt/gt` 的交换仍是远距离交换。

### 3.4 最坏 O(n²)、递归深度与工程防御

**结论**：每次分区只排除一个元素时，`T(n) = T(n-1) + Θ(n) = Θ(n²)`，递归深度 `n`；这是「固定 pivot + 有序输入」和「二路分区 + 全相等」的共同结局。

**机制**：分区代价 `Θ(n)`，pivot 每次都是极值时子问题只减 1：`T(n) = n + (n-1) + ... + 1 = n(n+1)/2`，深度 `n`。`n = 100 万` 时深度 100 万的递归栈必然 `StackOverflowError`（线程栈常见 512KB~2MB；本机 Corretto 21 aarch64 实测 `ThreadStackSize=2048`，即 2MB，`-Xss` 可调）；即使不溢出，`O(n²)` 比较也足以让请求超时。

防御三件套：

```java
static void quick(int[] a, int lo, int hi) {
    while (lo < hi) {
        if (hi - lo < 44) { insertionSort(a, lo, hi); return; }   // ① 小区间 cutoff
        int p = partition(a, lo, hi);
        if (p - lo < hi - p) { quick(a, lo, p - 1); lo = p + 1; } // ② 短侧递归、长侧循环
        else                 { quick(a, p + 1, hi); hi = p - 1; }
    }
}
// ③ 深度超限切堆排；JDK 用 bits 累计深度，> 384 时 heapSort
```

**边界与代价**：最坏不只是理论——用户上传已排序 CSV、数据库按主键有序返回、攻击者构造 antiqsort 序列，都能稳定触发。仅「随机化」不给确定性保证；要确定性最坏 `O(n log n)`，必须内省切堆排或 median-of-medians（后者常数太大，只用于选择）。

**实践与追问**：cutoff 之后直接 `return`（别忘），否则会对已排好的小区间继续分区；「先递归短侧」保证栈深 `O(log n)`，这也是「快排空间 `O(log n)`」成立的原因。JDK 的 cutoff 是 44；非最左段（`bits & 1`）且 `size < 65 + bits` 时还有 `MAX_MIXED_INSERTION_SORT_SIZE = 65` 的混合插入（简单插入 + pin 插入 + 成对插入），利用左段 pivot 作哨兵省掉边界检查。

### 3.5 为什么快排实际最快

**结论**：同为 `O(n log n)`，快排的顺序扫描、一次比较决定一个元素、原地无额外分配，使它在大数组上通常快过归并和堆排；前提是「内存中、随机数据、不要求稳定」。

**机制**：快排的分区是顺序扫描，预取友好，一次比较就能决定一个元素往哪边，且原地无额外分配；归并要写辅助数组（对象数组还触发写屏障），堆排的 `siftDown` 每层跳跃、比较次数约两倍——三者同为 `O(n log n)`，快排的常数与缓存局部性最好。双轴快排比较约 `1.9 n ln n`（经典单轴约 `2 n ln n`），交换更多，但两个 pivot 一次分三段，递归层数更少、缓存局部性更好（Yaroslavskiy 2009）；与归并/堆排的逐项对比见 [堆与 Top K](heap-and-top-k.md) 3.4。

**边界与代价**：快排对**链表**不友好（无法随机访问）；对**几乎有序**数据没有 TimSort 的自适应优势；对**大量重复**必须三路，否则退化。

**实践与追问**：C++ `std::sort` 是 introsort（快排 + 堆排兜底），Java 的 `DualPivotQuicksort` 也内置 `heapSort` 兜底，差异在分区策略与调优；对象排序则因稳定性要求走 TimSort。

---

## 4. 归并排序：稳定与外部排序的地基

### 4.1 自顶向下与自底向上

**结论**：自顶向下是「递归分半再合并」，自底向上是「先两两合并、再四四合并」，都是 `O(n log n)`、稳定；自底向上无递归栈，天然适合链表和流式处理。

**机制**：

```text
自顶向下：sort(lo,hi): mid=(lo+hi)/2; sort(lo,mid); sort(mid+1,hi); merge(lo,mid,hi)
自底向上：for width in 1,2,4,...: for lo in 0,2w,4w,...: merge(lo, lo+w-1, min(lo+2w-1,n-1))
```

**边界与代价**：自顶向下递归深度 `O(log n)`；朴素实现每层 `new` 辅助数组会带来大量分配，工程实现通常一次性分配并复用。自底向上对链表尤其友好：不需要找中点，按步长切段合并，可做到 `O(1)` 额外空间（只改指针）。

**实践与追问**：问「归并能否原地」——有原地归并（旋转归并 `O(n log² n)`、更复杂的 `O(n log n)`），但常数大、实现难，工程上几乎不用；标准库宁愿付出 `O(n)` 空间换稳定与简单。

### 4.2 稳定性从哪来

**结论**：归并的稳定性只取决于合并时「相等取左段」这一个判断：`if (a[i] <= a[j]) takeLeft`；把 `<=` 写成 `<`，稳定性立刻消失。

**机制**：左右两段各自有序，且左段元素本来就在右段之前；合并时遇到相等取左段，就能保持「原始靠前的仍在前面」。

```java
/** 合并 [lo,mid] 与 [mid+1,hi]：稳定，O(n)，辅助数组 O(n)。 */
static void merge(int[] a, int[] tmp, int lo, int mid, int hi) {
    System.arraycopy(a, lo, tmp, lo, hi - lo + 1);
    int i = lo, j = mid + 1;
    for (int k = lo; k <= hi; k++) {
        if (i > mid)                a[k] = tmp[j++];
        else if (j > hi)            a[k] = tmp[i++];
        else if (tmp[i] <= tmp[j])  a[k] = tmp[i++];   // 相等取左 → 稳定
        else                        a[k] = tmp[j++];
    }
}
```

**边界与代价**：`<=` 是稳定性的唯一开关；想「不稳定」省一次比较可以改 `<`，但没必要。先 `arraycopy` 整段再原地写回，比逐个读临时变量少一半边界判断。

**实践与追问**：JDK 对象排序不用纯归并而用 TimSort——TimSort 是归并增强版：利用已有 run，最好 `O(n)`，随机数据与归并相当，还保留稳定性。

### 4.3 空间：数组 O(n)，链表 O(log n)

**结论**：数组归并需要 `O(n)` 辅助数组（可复用但不能省）；链表归并只需递归栈 `O(log n)`（自顶向下）或 `O(1)`（自底向上），因为合并只改指针。

**机制**：

| 形态 | 额外空间 | 原因 |
| --- | --- | --- |
| 数组 + 辅助数组 | `O(n)` | 合并时不能覆盖未读元素 |
| 数组 + 原地旋转归并 | `O(log n)` 栈 | 时间退化到 `O(n log² n)` 或更复杂 |
| 链表 + 自顶向下 | `O(log n)` 栈 | 递归深度，合并只改 `next` |
| 链表 + 自底向上 | `O(1)` | 迭代切段，无递归无辅助数组 |

链表归并的写法与数组合并同构：快慢指针找中点断开，递归排两段，再用哑结点（dummy）串接，比较时 `l.val <= r.val` 取左段保持稳定；区别只是「移动」变成改 `next` 指针，不搬运元素。

**边界与代价**：链表的「`O(log n)` 空间」是递归栈，不是辅助数组；链表极长且栈受限时用自底向上。数组的 `O(n)` 辅助空间在「内存只剩一半」时是硬伤，这时要么用快排，要么分块 + 外部归并。

**实践与追问**：链表归并比数组省空间，是因为数组合并要把元素搬到辅助数组再写回，链表只改 `next`，元素本身不动——这也是「链表适合归并、数组适合快排」的根源。

### 4.4 外部排序：归并的真正主场

**结论**：数据放不进内存时，排序分两阶段——内存排序生成有序归并段（run），再多路归并输出；归并是唯一「只顺序读写、不需要随机访问整个数据集」的 `O(n log n)` 排序。

**机制**：

```text
阶段 1：读入一块能放进内存的数据 → 内存排序（快排/堆排）→ 写回磁盘 → m 个有序 run
阶段 2：大小为 k 的堆（或败者树）保存 k 路当前最小元素
        弹出全局最小写输出，再从同一路补一个 → O(N log k)，I/O 趟数 = ceil(log_k m)
```

**边界与代价**：k 越大归并趟数越少（I/O 少），但每路都要读缓冲，内存是硬约束；k 路堆每次 `poll + offer` 是 `2 log k` 次比较，k 很大时用败者树把比较减半。`ORDER BY` 无索引、大表 `GROUP BY`、深分页都可能触发外部排序，细节见 [堆与 Top K](heap-and-top-k.md) 7.1。

**实践与追问**：外部排序不用快排，是因为快排需要随机访问整个数组，磁盘只能顺序读写；归并的合并阶段是纯顺序扫描。数据库 `filesort` 本质就是「内存排序 + 多路归并」，排序缓冲区大小决定一次能生成多长的 run。

---

## 5. TimSort：为真实数据设计的归并

### 5.1 三个观察，决定 TimSort 的形状

**结论**：TimSort 建立在三个观察上——① 真实数据普遍存在天然有序段（run）；② 有序段可能是降序；③ 归并次数越少、越平衡，代价越低。它把归并改造成「找 run → 补长 → 按策略归并」。

**机制**：

对应设计是：`countRunAndMakeAscending` 识别 run，已有序段零成本保留；严格降序段原地反转成升序；短 run 用二分插入补到 `minRun`；栈不变式保证合并的两个 run 规模相当；两段长度悬殊时用 galloping（指数搜索 + 二分）整段跳过。

**边界与代价**：这些优化都建立在「数据有结构」上；完全随机数据 run 很短，TimSort 退化为普通归并，常数还略高（多了 run 管理和栈操作）。它仍保证 `O(n log n)` 最坏，不会比归并更差。

**实践与追问**：TimSort 稳定，来自两处：run 识别时相等算升序（`>=` 而非 `>`），合并时相等取左段；任意一处写反，稳定性就没了。

### 5.2 run 识别与二分插入扩展

**结论**：`countRunAndMakeAscending` 从当前位置找最长升序或严格降序段，降序段原地反转；若 run 短于 `minRun`，用 `binarySort` 把后续元素二分插入，补到 `minRun`。

**机制**（`TimSort#countRunAndMakeAscending`）：

```java
if (c.compare(a[runHi++], a[lo]) < 0) {      // 降序
    while (runHi < hi && c.compare(a[runHi], a[runHi - 1]) < 0) runHi++;
    reverseRange(a, lo, runHi);              // 原地反转成升序
} else {                                     // 升序（相等也算升序）
    while (runHi < hi && c.compare(a[runHi], a[runHi - 1]) >= 0) runHi++;
}
return runHi - lo;
```

`binarySort` 的注释写得很直白：`O(n log n)` 次比较，`O(n²)` 次数据移动（最坏）；但 `minRun ≤ 32`，移动量被常数封顶。实现是「二分找插入点 + 整体后移」，比逐个交换快得多。

**边界与代价**：降序判定用严格 `<`，所以「相等」会截断降序段——这是为了稳定性：相等元素不能被反转；升序用 `>=`，相等元素自然留在原序。反转是 `O(run)`，但只发生一次，摊还到整个 run 仍是线性。

**实践与追问**：完全逆序的数组是一个严格降序 run，识别后一次反转，`O(n)`——快排对逆序最危险，TimSort 却当它是最好情况之一，这就是自适应。

### 5.3 minRunLength：MIN_MERGE = 32 与高位取整

**结论**：OpenJDK 里叫 `MIN_MERGE = 32`（其他实现常写作 `MIN_RUN`）；`minRunLength(n)` 把 `n` 不断右移直到 `< 32`（相当于只保留高位），右移中丢掉任何 1 就加 1，结果落在 `[16, 32]`。这让 run 数量接近 2 的幂，归并树更平衡。

**机制**（`TimSort#minRunLength`）：

```java
private static int minRunLength(int n) {
    int r = 0;                 // 是否丢掉过 1
    while (n >= MIN_MERGE) { r |= (n & 1); n >>= 1; }
    return n + r;
}
```

举例：`n=100` → `100→50→25`，`r=0`，返回 `25`；`n=65` → `65→32`（`r=1`）→`16`（`r=1`），返回 `17`；`n=1000` → 右移 5 次得 `31`，其中 `125 & 1 = 1`（`r=1`），返回 `32`。

**边界与代价**：`MIN_MERGE` 必须是 2 的幂，否则 `minRunLength` 的位运算假设不成立（源码注释明确说明）。Tim Peters 的 C 版用 64，Java 实测 32 更好；调小会增加 run 数量与归并次数，调大会让短 run 的插入排序变慢。修改它还须同步修改构造器的 `stackLen` 计算（`len<120?5 : len<1542?10 : len<119151?24 : 49`），否则可能越界。

**实践与追问**：minRun 在 16~32 是「插入排序仍便宜」与「run 数量足够少」的平衡点；`n < 32` 时直接走 mini-TimSort：一次 run 识别 + `binarySort`，不做归并。

### 5.4 归并策略与栈不变式

**结论**：TimSort 用栈保存待归并 run，维护不变式 `runLen[i] > runLen[i+1] + runLen[i+2]`；一旦违反就合并，保证栈深 `O(log n)`，且每次合并的两个 run 规模相当。

**机制**（`TimSort#mergeCollapse`）：

```java
while (stackSize > 1) {
    int n = stackSize - 2;
    if (n > 0 && runLen[n-1] <= runLen[n] + runLen[n+1] ||
        n > 1 && runLen[n-2] <= runLen[n] + runLen[n-1]) {
        if (runLen[n - 1] < runLen[n + 1]) n--;
    } else if (n < 0 || runLen[n] > runLen[n + 1]) {
        break;                     // 不变式已满足
    }
    mergeAt(n);
}
```

直觉：如果上面的 run 比下面两个加起来还短，就先合并下面两个，避免「小 run 和大 run 合并」造成不平衡。归并树因此接近哈夫曼树，总代价 `O(n log n)`；栈深上界由 `stackLen` 表保证（`n < 120` 只需 5）。

**边界与代价**：`mergeCollapse` 只检查栈顶附近的三四个 run，不是全局校验；不变式被破坏时会在下次 push 后继续修复。手写 TimSort 最易错的是 `mergeAt` 的 `i == stackSize - 3` 分支——合并倒数第二、第三时要把最后一个 run 前移一格，否则栈里留下空洞。

**实践与追问**：不用递归归并，是因为递归的合并顺序由递归树固定，无法按数据里 run 的长度动态调整；栈式归并可以「看菜下饭」，让短 run 先合并，这也是它更适应真实数据的原因。

### 5.5 galloping：两段长度悬殊时的加速

**结论**：两段长度悬殊时逐个比较很浪费；TimSort 在某一方连续赢 `MIN_GALLOP = 7` 次后进入 galloping，用指数搜索（1,3,7,15,...）加二分，一次性定位整段可整体拷贝的元素。

**机制**：

普通归并每次比较只推进一个元素（`O(len1 + len2)`）；galloping 在连续赢 7 次后，用 `ofs = ofs*2+1` 的指数搜索加二分定位边界，再整段 `arraycopy`。`gallopLeft` 找「第一个 >= key」的位置，`gallopRight` 找「最后一个 <= key」；两者都用 `ofs = (ofs << 1) + 1` 指数增长，并处理 `int` 溢出（`if (ofs <= 0) ofs = maxOfs`）。

**边界与代价**：galloping 对「两块数据交错」的随机输入没有收益，反而增加常数；TimSort 用 `minGallop` 动态调整阈值——随机数据调高（少进 galloping），结构化数据调低（多进）。`MIN_GALLOP = 7` 是初始值，不是固定阈值。

**实践与追问**：单次 galloping 是 `O(log k)` 找边界，加 `O(k)` 整段拷贝，整体仍 `O(n log n)`，但常数显著下降。它是自适应的第二层：run 识别利用宏观有序，galloping 利用微观块状有序。

### 5.6 为什么适合真实数据，Java 为什么这样选

**结论**：TimSort 在部分有序数据上最好 `O(n)`、随机数据与归并相当、最坏 `O(n log n)` 且稳定；Java 用它排对象、用双轴快排排基本类型，是因为「稳定性只对对象可观测，基本类型不值得为此付出归并的空间与常数」。

**机制**：

| 输入形态 | TimSort | 双轴快排 |
| --- | --- | --- |
| 完全有序 | `O(n)`（一个 run） | 取决于 pivot，随机化后期望 `O(n log n)` |
| 完全逆序 | `O(n)`（降序 run 反转） | 固定 pivot 时 `O(n²)` |
| 大量重复 | `O(n log n)`，合并仍需比较 | 三路分区可到 `O(n)` |
| 随机 | `O(n log n)`，常数略高 | `O(n log n)`，常数更低 |
| 稳定性 | 稳定 | 不稳定 |
| 额外空间 | `O(n/2)` 引用 + `O(log n)` 栈 | `O(log n)` 栈 |

基本类型（`int[]`、`long[]`）没有对象身份，两个相等的 `int` 完全不可区分，稳定性没有可观测意义；对象数组里「相等」的对象可能携带不同字段，稳定性直接决定业务结果（按年龄排序后，同年龄的人是否保持录入顺序）。

**边界与代价**：TimSort 最坏空间是 `n/2` 个**对象引用**（`ensureCapacity` 最多分配 `n/2`），不是 `n` 个对象；但引用拷贝仍会触发写屏障，GC 压力大于基本类型。`n < 32` 时退化为一次 run 识别 + 二分插入，开销很小。

**实践与追问**：Python 的 `list.sort` 也是 TimSort——对象列表同样需要稳定排序，且真实数据部分有序；TimSort 由 Tim Peters 为 Python 设计，Java 7 起移植（`ComparableTimSort` 用于自然序、`TimSort` 用于比较器）。

---

## 6. JDK 源码走读：`Arrays#sort` 的四条分派路径

### 6.1 十八个重载，四条路径

**结论**：`Arrays` 一共有 18 个 `sort` 重载——7 种基本类型 ×（全数组、区间）+ 4 个引用类型入口；真正分派只有四条路径：基本类型走 `DualPivotQuicksort`，引用类型自然序走 `ComparableTimSort`，引用类型带比较器走 `TimSort`，并行版本走 ForkJoin 分治。

**机制**（OpenJDK 21，`java.util.Arrays`）：

| 入参 | 实现 | 源码锚点 |
| --- | --- | --- |
| `int[]`、`long[]`、`float[]`、`double[]` 全数组 | `DualPivotQuicksort.sort(a, 0, 0, a.length)` | `Arrays#sort(int[])` |
| `short[]`、`char[]`、`byte[]` 全数组 | `DualPivotQuicksort.sort(a, 0, a.length)`（大数组转计数排序） | `Arrays#sort(short[])` |
| 任意基本类型 + 区间 | `rangeCheck` + `DualPivotQuicksort.sort` | `Arrays#sort(int[], int, int)` |
| `Object[]` 自然序 | `ComparableTimSort.sort(a, 0, a.length, null, 0, 0)` | `Arrays#sort(Object[])` |
| `Object[]` 自然序 + 区间 | `rangeCheck` + `ComparableTimSort.sort` | `Arrays#sort(Object[], int, int)` |
| `T[]` + `Comparator` | `c == null ? sort(a) : TimSort.sort(a, 0, a.length, c, null, 0, 0)` | `Arrays#sort(T[], Comparator)` |
| `T[]` + 区间 + `Comparator` | `rangeCheck` + `TimSort.sort` | `Arrays#sort(T[], int, int, Comparator)` |

历史包袱：`Arrays#sort(Object[])` 里还留着 `if (LegacyMergeSort.userRequested) legacyMergeSort(a);`，由系统属性 `java.util.Arrays.useLegacyMergeSort` 控制，用于兼容「比较器本身有 bug」的旧代码；默认走 TimSort，`legacyMergeSort` 标注「To be removed in a future release」。

**边界与代价**：`int/long/float/double` 的调用是 `sort(a, 0, 0, a.length)`（第二个 0 是并行度），而 `short/char/byte` 是 `sort(a, 0, a.length)`（无并行参数）——不是笔误，而是不同实现的历史差异，读源码别把参数顺序记混。

**实践与追问**：`Arrays.sort` 会改输入，全部原地排序（对象数组只改引用位置，不改对象本身）；基本类型「稳定」无意义，对象数组稳定（TimSort/ComparableTimSort），Javadoc 明确保证。

### 6.2 DualPivotQuicksort：五取样、双轴分区与阈值

**结论**：JDK 21 的 `DualPivotQuicksort` 不是纯快排，而是「五取样选 pivot + 双轴三段分区 + 小区间插入 + 近似有序走归并 + 递归过深切堆排」的混合体。

**机制**（`DualPivotQuicksort#sort(Sorter, int[], int, int, int)`）：**先**判 `size < MAX_MIXED_INSERTION_SORT_SIZE + bits`（65 + bits）且 `(bits & 1) > 0` 走 `mixedInsertionSort`（pin/pair 插入，非最左段）；**再**判 `size < 44` 走 `insertionSort`；随后整段或大非最左段近似有序走 `tryMergeRuns`；递归深度超过 `64 * 6 = 384` 走 `heapSort`；否则五取样选 pivot——五个元素严格递增用双轴，否则单轴三路。

取样位置由 `step = (size >> 3) * 3 + 3` 决定，五个点大致落在 `3/8`、`1/2`、`5/8` 处；先用 4 元素排序网络 + 插入排序排好，再判断是否严格递增。

```mermaid
flowchart TD
    A["sort(a, low, high)"] --> B{"bits 为奇数 且 size &lt; 65+bits ?"}
    B -- 是 --> C2["混合插入排序"]
    B -- 否 --> B2{"size &lt; 44 ?"}
    B2 -- 是 --> C["插入排序"]
    B2 -- 否 --> D{"近似有序 ?"}
    D -- 是 --> E["tryMergeRuns 归并"]
    D -- 否 --> F{"深度 &gt; 384 ?"}
    F -- 是 --> G["堆排序兜底"]
    F -- 否 --> H{"五取样严格递增 ?"}
    H -- 是 --> I["双轴三段分区"]
    H -- 否 --> J["单轴三路分区"]
    I --> A
    J --> A
```

**边界与代价**：双轴分区只在五个取样点**严格递增**时启用；重复多时取样点容易相等，此时退化为单轴三路——这不是缺陷，而是有意为之：重复多时双轴的「中间段」会退化，三路更稳。`MAX_RECURSION_DEPTH` 按 `bits += 6` 累计，实际是 64 层预算，超过后堆排保证 `O(n log n)`。

**实践与追问**：双轴比单轴快，是因为两个 pivot 把数组分成三段，递归树分支因子从 2 变 3，层数从 `log2 n` 降到 `log3 n`；虽然每次比较更多，但缓存局部性和指令级并行更好。Yaroslavskiy 论文给出的期望比较次数约 `1.9 n ln n`，经典单轴约 `2 n ln n`。

### 6.3 浮点与字节：`-0.0`、`NaN` 与计数排序

**结论**：`Arrays.sort(float[])`/`sort(double[])` 使用 `Float.compareTo`/`Double.compareTo` 的**全序**：`-0.0 < 0.0`，`NaN` 大于一切且所有 `NaN` 相等；实现上先把 `-0.0` 规范成 `0.0`、把 `NaN` 移到末尾，排完再恢复。`byte[]`/`short[]`/`char[]` 在大数组上直接计数排序。

**机制**（`DualPivotQuicksort#sort(float[], int, int, int)`）：

```java
// Phase 1：统计 -0.0 转成 +0.0；NaN 换到末尾
if (ak == 0.0f && Float.floatToRawIntBits(ak) < 0) { numNegativeZero++; a[k] = 0.0f; }
else if (ak != ak) { a[k] = a[--high]; a[high] = ak; }   // NaN != NaN
// Phase 2：对非 NaN 部分做双轴快排；Phase 3：把 +0.0 按原数量还原成 -0.0
```

`byte` 超过 64 个元素、`short/char` 超过 1750 个元素时，`DualPivotQuicksort#countingSort` 直接按值域计数（`NUM_BYTE_VALUES = 256`、`NUM_CHAR_VALUES = 65536`），因为值域固定且很小。

**边界与代价**：`-0.0 == 0.0` 在 Java 里是 `true`，但 `Float.compare(-0.0f, 0.0f) < 0`；自己用 `<` 比较浮点会认为它们相等，结果与 `Arrays.sort` 不一致。`NaN` 更麻烦：`<`、`>`、`==` 全为 `false`，手写比较器几乎必然违反全序。

**实践与追问**：`Arrays.sort(double[])` 把 NaN 放最后，是因为 `Double.compare` 把 NaN 定义为最大；不先移走，双轴分区的比较会因 NaN 的「全 false」而错乱。这也是「浮点排序不要手写比较器」的最好理由。

### 6.4 `TimSort#sort` 主循环

**结论**：TimSort 主循环只有五步——算 `minRun`、找 run、补长、入栈并 `mergeCollapse`、推进；结束后 `mergeForceCollapse` 把剩余 run 合并成一个。`n < 2` 直接返回，`n < 32` 走 mini-TimSort（一次 run 识别 + `binarySort`，不归并）。

**机制**（OpenJDK 21，`TimSort#sort`，省略注释）：

```java
int minRun = minRunLength(nRemaining);
do {
    int runLen = countRunAndMakeAscending(a, lo, hi, c);
    if (runLen < minRun) {
        int force = nRemaining <= minRun ? nRemaining : minRun;
        binarySort(a, lo, lo + force, lo + runLen, c);
        runLen = force;
    }
    ts.pushRun(lo, runLen); ts.mergeCollapse();
    lo += runLen; nRemaining -= runLen;
} while (nRemaining != 0);
ts.mergeForceCollapse();
```

临时数组不是「第一次合并才分配」：构造器 `TimSort#TimSort` 就确定 `tlen = min(n/2, INITIAL_TMP_STORAGE_LENGTH=256)`，没有可用 `work` 时立即分配（`n < 512` 时 tlen 为 `n/2`）；`ensureCapacity` 只在需要更大空间时扩容到「大于 minCapacity 的最小 2 的幂」，并封顶 `a.length >>> 1`（合并只拷贝较短的一段）。

**边界与代价**：`binarySort` 的 `start` 是「已知有序的右边界」，它假定 `[lo, start)` 已有序；传错会把有序区当无序区重插——结果仍正确但变慢。`mergeForceCollapse` 最后强制合并所有 run，不再检查不变式，按「短的两两合并」收尾。

**实践与追问**：临时数组在构造时就确定 `min(n/2, 256)` 的容量（无可用 `work` 时分配），不是等到第一次合并；它还优先复用调用方传入的 `work` 数组（`Arrays.sort` 传 `null`，内部自己分配）。这也是 `Arrays.sort(Object[])` 常见内存峰值为 `O(n/2)` 引用的原因。

### 6.5 `Collections#sort` → `List#sort` → `Arrays#sort`

**结论**：JDK 8 起 `Collections.sort(list)` 只是 `list.sort(null)` 的转发；`List#sort` 默认实现是「拷贝成 `Object[]` → `Arrays.sort` → `ListIterator.set` 写回」；`ArrayList` 重写了 `sort`，直接排底层 `elementData`，省掉一次拷贝。

**机制**：

```java
// Collections#sort(List<T>)：直接转调 list.sort(null)

// List#sort（默认方法）：toArray → Arrays.sort → ListIterator.set 回写
default void sort(Comparator<? super E> c) {
    Object[] a = this.toArray();
    Arrays.sort(a, (Comparator) c);
    ListIterator<E> i = this.listIterator();
    for (Object e : a) { i.next(); i.set((E) e); }
}

// ArrayList#sort（重写）：直接 Arrays.sort((E[]) elementData, 0, size, c)，
// 用 modCount 检查并发修改，省掉 toArray 拷贝
```

**边界与代价**：`LinkedList` 没重写 `sort`，走默认实现——先复制成 `Object[]`（`O(n)` 引用数组），排完再逐个 `set` 回链表（`O(n)` 指针改接）；总空间多一份 `O(n)` 引用。`List.of(...)` 不可变，`sort` 直接抛 `UnsupportedOperationException`（实测）；`Arrays.asList(...)` 固定大小但可 `set`，所以能排序（实测 `[3,1,2]` → `[1,2,3]`）。

**实践与追问**：`Collections.sort` 和 `list.sort` 没有区别，前者是后者的转发；JDK 8 之前 `Collections.sort` 会先 `toArray`、排完回写，之后默认实现下沉到 `List#sort`，`ArrayList` 再优化掉拷贝。对 `subList` 排序会写回原列表对应区间，因为 `subList` 是视图。

### 6.6 `parallelSort`：ForkJoin 分治

**结论**：`Arrays.parallelSort` 在数组足够大时用 ForkJoin 切块、并行排序再归并；基本类型阈值 4096，对象数组阈值 8192，且对象数组在并行度不足时退回 TimSort。

**机制**：基本类型调用 `DualPivotQuicksort.sort(a, ForkJoinPool.getCommonPoolParallelism(), 0, a.length)`，`MIN_PARALLEL_SORT_SIZE = 4 << 10`；对象数组在 `n <= MIN_ARRAY_SORT_GRAN`（`1 << 13`，8192）或并行度为 1 时直接 `TimSort.sort`，否则用 `ArraysParallelSortHelpers.FJObject.Sorter` 递归切分到粒度 `g`、各自 TimSort、再并行归并，临时数组 `O(n)`。

**边界与代价**：并行排序用公共 `ForkJoinPool`，公共池被占满时并行度下降；在 `ForkJoinPool` 任务内部嵌套调用可能争用。小数组（<4096/8192）并行反而更慢，源码直接串行。对象并行排序仍稳定（归并），但需要 `O(n)` 额外空间。

**实践与追问**：值得用的场景是数组几十万以上、比较器不太便宜、机器多核且公共池空闲；否则 `sort` 更快。不要为了「看起来并行」在小数组上用。

---

## 7. 非比较排序：O(n) 的前提与失效场景

### 7.1 计数排序：值域是硬约束

**结论**：计数排序统计每个值出现次数，再用前缀和算出最终位置；时间 `O(n+k)`、空间 `O(n+k)`，`k` 是值域大小。它稳定——前提是**从右往左**回填。

**机制**：

```java
/** 计数排序（稳定）：值域 k = max-min+1；O(n+k)。 */
static int[] countingSort(int[] a) {
    int min = Integer.MAX_VALUE, max = Integer.MIN_VALUE;
    for (int x : a) { min = Math.min(min, x); max = Math.max(max, x); }
    long range = (long) max - min + 1;                    // long 防溢出
    if (range > 10_000_000L) throw new IllegalArgumentException("值域过大");
    int[] cnt = new int[(int) range];
    for (int x : a) cnt[x - min]++;                       // 负值偏移
    for (int i = 1; i < cnt.length; i++) cnt[i] += cnt[i - 1];
    int[] out = new int[a.length];
    for (int i = a.length - 1; i >= 0; i--) out[--cnt[a[i] - min]] = a[i];  // 逆序 → 稳定
    return out;
}
```

实测：`[5, -3, 0, -3, 7, 2, 0]` → `[-3, -3, 0, 0, 2, 5, 7]`。

**边界与代价**：`k` 远大于 `n` 时时间与内存都被值域拖死——实测（去掉上限保护）把 `Integer.MIN_VALUE/2` 混进数组，`max-min+1` 约 10.7 亿，`new int[1073741832]` 直接 `OutOfMemoryError`，所以代码里先拒绝超大值域。负数必须偏移；`max-min` 可能溢出 `int`，要用 `long`；浮点需要量化且会丢精度；它不是原地排序。

**实践与追问**：逆序回填能稳定，是因为前缀和给出每个值区间的**末尾**位置，从右往左处理后出现的相等元素先放到更靠后位置，先出现的自然在前；正序回填会反转相等元素次序。JDK 的 `byte/short/char` 计数排序不需要稳定（基本类型无身份），实现更直接。

### 7.2 桶排序：均匀假设

**结论**：桶排序把值域划成 `m` 个桶，元素按值落桶，桶内再排序，最后按桶序拼接；数据均匀且 `m ≈ n` 时平均 `O(n)`。

**机制**：

先把值域 `[min,max]` 划成 `m` 个等宽桶，元素按 `(x-min)*m/(max-min+1)` 落桶，桶内用插入排序（桶小）或快排，最后按桶序拼接。平均代价 `O(n + m + Σ n_i²)`；均匀时 `n_i ≈ n/m`，取 `m ≈ n` 得 `O(n)`。

**边界与代价**：数据倾斜时所有元素挤进一个桶，退化为桶内排序的 `O(n²)`；桶数量需要预知值域，流式数据不好处理；桶本身是对象/链表，内存开销大于计数排序。它适合「浮点、均匀分布、值域已知」，比如按分数段、按时间窗口分桶。

**实践与追问**：桶排序和计数排序的区别——计数排序的「桶」是每个**值**一个计数，桶排序的「桶」是一段**值域**；计数要求整数且值域小，桶只要求能把值映射到桶号。桶排序的稳定性取决于桶内排序是否稳定。

### 7.3 基数排序：按位稳定排序

**结论**：LSD 基数排序从最低位到最高位，对每一位做一次稳定计数排序；`d` 位、基数 `b` 时总代价 `O(d(n+b))`。正确性完全依赖「每一位的排序稳定」——否则前一轮的相对次序会被破坏。

**机制**：对每个十进制位（个位、十位、百位...）用计数排序按该位数字分桶（`b = 10`），稳定回填，保持上一轮相对次序。从低位开始，是因为高位排序是「最终决定」，低位结果必须能被高位**稳定地保留**；从高位开始，低位排序会打乱高位已排好的顺序（MSD 需要递归分桶，另当别论）。

**边界与代价**：只适合定长键；整数负数要特殊处理（按符号位分段，或先转偏移量）；浮点要按 IEEE 754 位模式变换（负数取反、正数翻符号位）；字符串用 MSD 更自然。`d` 很大（如 64 位整数按 1 位基数）时退化为 `O(64n)`，未必比 `O(n log n)` 快。

**实践与追问**：基数排序的 `O(n)` 来自「不比较，把每一位当桶下标直接定位」，代价是 `d` 轮扫描和 `b` 个桶的空间。工程里常用「基数 + 计数」混合：先按低位分桶，再在桶内插入排序。

### 7.4 为什么都是 O(n)，却有前提

**结论**：非比较排序的 `O(n)` 不是「打败了比较排序下界」，而是「换了一个问题」——它们假设键可以映射到有限、可索引的整数空间，排序过程不获取比较信息，而是直接计算地址。

**机制**：

| 算法 | 前提 | 失效场景 |
| --- | --- | --- |
| 计数 | 整数，值域 `k` 可控 | `k >> n`、浮点、任意对象 |
| 桶 | 值可映射到桶，分布均匀 | 数据倾斜、值域未知 |
| 基数 | 定长键，可按位分解 | 变长键、负数/浮点未处理 |

**边界与代价**：一旦键是任意对象、值域是 `2^64`、或分布严重倾斜，`O(n)` 的常数与空间就会反噬；这时比较排序的 `O(n log n)` 反而更稳。面试里说「基数排序 O(n) 比快排快」而不提前提，是典型减分项。

**实践与追问**：真正会用基数排序的场景——数据库对定长整数/日期键的排序、GPU/专用硬件上的并行排序、字符串后缀数组构造（MSD 变体）；业务代码更常见的是计数排序的简化版：年龄、分数、状态码。

---

## 8. 快速选择：只要第 k 个

### 8.1 期望 O(n)：为什么不是简单的 n + n/2 + …

**结论**：快速选择只递归包含目标下标的一侧，期望 `O(n)`；常见的「`n + n/2 + n/4 + … = 2n`」直觉是**低估**的——随机 pivot 下保留子问题的期望规模约 `3n/4`，精确分析找中位数约 `3.4n` 次比较，仍是线性。

**机制**：每轮分区扫描 `n` 个元素，然后均匀随机保留大小为 `max(i-1, n-i)` 的一侧。对中位数，保留侧期望规模约 `3n/4`：`T(n) ≈ n + T(3n/4) = n + 3n/4 + (3/4)²n + ... = 4n`。更精确的经典分析给出找中位数约 `2n + 2n ln 2 ≈ 3.39n`。我用 Hoare 分区实测（`n = 100000`，20 次随机数组取中位数）：平均 `3.43n` 次比较，与理论吻合。

```java
/** 快速选择（Hoare 分区）：期望 O(n)，最坏 O(n²)；原地；会修改入参。 */
static int quickselect(int[] a, int k) {          // 升序第 k 小，0-based
    int lo = 0, hi = a.length - 1;
    while (true) {
        if (lo == hi) return a[lo];
        int pv = a[lo + ThreadLocalRandom.current().nextInt(hi - lo + 1)];
        int i = lo, j = hi;
        while (i <= j) {
            while (a[i] < pv) i++;
            while (a[j] > pv) j--;
            if (i <= j) { int t = a[i]; a[i] = a[j]; a[j] = t; i++; j--; }
        }
        if (k <= j) hi = j;                        // 目标在左段
        else if (k >= i) lo = i;                   // 目标在右段
        else return a[k];                          // 落在等于区
    }
}
```

**边界与代价**：最坏 `O(n²)`——每次 pivot 都是极值时只排除一个元素，有序数组 + 固定首元素就会触发。重复多时 Hoare 通常仍接近均分，但最坏仍可能退化；三路分区（3.3）可一次跳过等于区，更稳。它会修改入参、不稳定、需要随机访问，不能用于链表或流。

**实践与追问**：快排是 `2n ln n`、快速选择只有 `3.4n`，因为快排递归**两侧**，每层总工作量 `n`、共 `log n` 层；快速选择只走**一侧**，总工作量是几何级数，收敛到常数倍 `n`。`k=0` 或 `k=n-1` 时保留侧期望规模接近 `n`，常数略高，但仍 `O(n)`。

### 8.2 最坏 O(n²) 与 median-of-medians

**结论**：随机化只能让最坏「概率极小」，不能消除；median-of-medians（BFPRT）通过「五元组取中位数的中位数」保证 pivot 至少排除 30% 元素，从而**确定性** `O(n)`，但常数约 10~20 倍，工程上几乎不用。

**机制**：

```text
1. 每 5 个元素一组，组内排序，取每组中位数        O(n)
2. 递归求这些中位数的中位数 x                     T(n/5)
3. 以 x 为 pivot 分区：至少 3n/10 个 <= x、3n/10 个 >= x
4. 递归进入包含目标的一侧，规模 <= 7n/10           T(7n/10)
T(n) <= T(n/5) + T(7n/10) + O(n) = O(n)          // 1/5 + 7/10 = 9/10 < 1
```

**边界与代价**：递推收敛保证 `O(n)`，但每轮要排序 `n/5` 个五元组、递归求中位数，常数很大。工程上更常用「随机化 + 三路 + 内省」：随机 pivot 让最坏概率指数小，三路处理重复，深度超限切堆选择（或干脆用堆求 Top K）。

**实践与追问**：BFPRT 的 `O(n)` 常数太大，实际跑不过随机化快选；只有必须确定性最坏 `O(n)` 的实时系统或对抗性输入才值得。折中是「三数取中 + 随机化」，兼顾常见与对抗输入。

### 8.3 与堆选 Top K 的对比

**结论**：`k` 远小于 `n`、流式、不能修改输入 → 小顶堆 `O(n log k)`；`k` 接近 `n/2`、数据在内存、可修改 → 快速选择期望 `O(n)`；`k = n` → 直接排序。

**机制**：快速选择改输入、原地、期望 `O(n)`（最坏 `O(n²)`），适合 `k` 接近 `n/2` 且数据在内存；小顶堆不改输入、`O(k)` 空间、`O(n log k)`，适合 `k` 远小于 `n` 或流式；两者输出的都是无序候选，要有序还需 `O(k log k)`。

**边界与代价**：快速选择的 `O(n)` 是期望，对抗输入会退化；堆有确定性上界，但 `k` 接近 `n` 时退化为 `O(n log n)`。完整对比（含 `k=n`、值域有限、海量分片）见 [堆与 Top K](heap-and-top-k.md) 5.4。

**实践与追问**：面试先确认「第 k 个」还是「前 k 个」、是否允许重复、是否要求有序，口径不同解法不同；流式或不能改输入时优先堆。

---

## 9. 工程选型：从库函数到数据库

### 9.1 默认用库，不要手写

**结论**：业务代码里 99% 的排序应该用 `Arrays.sort` / `list.sort` / 数据库 `ORDER BY`；手写快排只在面试、教学、特殊内存约束、需要定制分区时有意义。

**机制**：

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 基本类型数组 | `Arrays.sort(int[])` | 双轴快排 + 插入 + 堆排兜底，常数最小 |
| 对象数组/列表，需要稳定 | `Arrays.sort(T[])` / `list.sort(c)` | TimSort，稳定、自适应 |
| 对象数组，不需要稳定 | 仍用 `Arrays.sort` | TimSort 随机数据性能与归并相当，没必要冒险 |
| 超大数组、多核 | `Arrays.parallelSort` | ForkJoin 分治，阈值 4096/8192 |
| 只需要第 k 个 | 快速选择 / 堆 | 避免 `O(n log n)` 全排 |
| 值域小的整数 | 计数排序 | `O(n+k)`，但值域必须可控 |
| 数据在磁盘 | 外部归并 | 只能顺序读写 |

**边界与代价**：库排序不保证「比较器有 bug 时还能正确」，也不保证「原地」对对象数组成立（TimSort 需要 `O(n/2)` 引用）；`Arrays.sort` 对基本类型不稳定，业务依赖稳定性时必须用对象数组 + 比较器。

**实践与追问**：不自己写快排，是因为 JDK 实现包含五取样、双轴、三路、插入 cutoff、归并 run、堆排兜底、并行版本，手写很难兼顾正确性与常数，而且库实现经过大量真实数据调优。

### 9.2 稳定性与多键排序

**结论**：多键排序要么「用稳定排序，从次要键到主要键依次排」，要么「用比较器链一次排完」；后者通常更划算，因为只排一次。

**机制**：

```java
// 方式 1：稳定排序 + 从次要键到主要键（依赖稳定性）
list.sort(Comparator.comparing(Order::getCreatedAt));   // 次要键
list.sort(Comparator.comparing(Order::getStatus));      // 主要键

// 方式 2：比较器链（一次排序，不依赖稳定性）
list.sort(Comparator.comparing(Order::getStatus)
                    .thenComparing(Order::getCreatedAt)
                    .thenComparing(Order::getId));
```

**边界与代价**：方式 1 只在排序稳定时成立；中间用了不稳定排序（比如自己写的快排），次要键顺序会被打乱。方式 2 的 `thenComparing` 链天然满足全序（只要每个键的比较器满足），但每次比较要依次比较多个键，常数略高。多键排序还要注意方向：`thenComparing(Comparator.reverseOrder())` 只反转该键，不要整条链反转。

**实践与追问**：数据库 `ORDER BY a, b` 本身就是字典序，不依赖稳定性；但分两次查询再合并（比如分页）时，需要稳定排序保证同 `a` 的行次序一致。

### 9.3 比较器必须满足全序

**结论**：`Comparator` 必须满足自反、反对称、传递，且「`compare == 0` 的等价类」要与后续比较一致；TimSort 在合并时能检测到部分违约并抛 `IllegalArgumentException: Comparison method violates its general contract!`，但不是所有违约都能检测到。

**机制**：

| 契约 | 含义 | 违反示例 |
| --- | --- | --- |
| 自反 | `sgn(compare(x,x)) == 0` | `(a,b) -> a < b ? 1 : -1`（自己比自己返回 -1） |
| 反对称 | `sgn(compare(x,y)) == -sgn(compare(y,x))` | 减法溢出 |
| 传递 | `x<y && y<z ⇒ x<z` | 石头剪刀布式循环比较 |
| 一致性 | `compare(x,y)==0 ⇒ sgn(compare(x,z))==sgn(compare(y,z))` | 比较依赖外部可变状态 |

实测：用「石头剪刀布」比较器（`(x-y) % 3 == 1` 判赢）排序 100 个 `{0,1,2}` 的随机数组，200 个随机种子中 147 个抛出 `Comparison method violates its general contract!`，其余静默产出错误顺序——**检测是概率性的，不是保证**。

**边界与代价**：`PriorityQueue` 完全不检测违约，会静默损坏堆（见 [堆与 Top K](heap-and-top-k.md) 9.2）；`TreeMap` 同样不检测，可能让 `get` 找不到存在的键。TimSort 的检测只在 `mergeLo`/`mergeHi` 发现「一段已耗尽但另一段还有更小元素」时触发，所以小数组（`< 32`，只做二分插入）根本不会检测。

**实践与追问**：写比较器的安全姿势——① 用 `Comparator.comparingInt`/`comparingLong`/`comparingDouble`，避免手写减法；② 多字段用 `thenComparing`；③ 可能为 `null` 用 `nullsFirst`/`nullsLast`；④ 浮点用 `Double.compare`，不要强转 `int`；⑤ 比较键不可变。

### 9.4 对象排序的内存与装箱

**结论**：对象数组排序排的是**引用**，不是对象本身；`Integer[]` 比 `int[]` 多出对象头、引用数组和缓存不友好，规模大时差距可达数倍。能用基本类型数组就别用包装类型。

**机制**：`int[]` 每元素 4 B，连续且预取友好。`Integer[]` 按**默认开启**的压缩指针（本机 `UseCompressedOops=true`）算：对象头 12 B + int 4 B = 16 B 对象，加 4 B 引用，约 **20 B/元素**，1000 万个约 200 MB；若关闭压缩指针（`-XX:-UseCompressedOops`，堆 > 32 GB 时也会关闭），对象对齐后 24 B + 8 B 引用 = 32 B/元素，约 320 MB。`record Point(int x, int y)` 数组类似，比较还要走方法调用。`Arrays.sort(Integer[])` 还要走 `Comparator`/`Comparable` 的虚调用，JIT 可能内联，但不如 `int[]` 的直接比较；`int[]` 1000 万个只有约 40 MB，GC 压力也完全不同。

**边界与代价**：`List<Integer>` 无法直接转 `int[]` 排序再转回（要拆装箱）；`Stream.mapToInt` 可以，但多一次遍历。排序键计算昂贵时（正则解析、字段反序列化），可以预计算 key（Schwartzian transform），避免每次比较都重算。

**实践与追问**：`Arrays.sort(int[])` 通常比 `Integer[]` 快 2~5 倍，主要差在装箱对象的间接访问与比较调用；`Comparator.comparingInt` 不会装箱，它用 `ToIntFunction` 返回 `int`，比较时直接 `Integer.compare`。

### 9.5 数据库 `ORDER BY` 与外部排序

**结论**：数据库排序优先走索引（索引本身有序），走不了索引才在内存排序，内存不够再落盘做多路归并（`filesort`）；能否用索引取决于索引列顺序、排序方向、以及是否有范围条件打断。

**机制**：

| 路径 | 触发条件 | 代价 |
| --- | --- | --- |
| 索引顺序扫描 | 排序列是索引最左前缀，方向一致 | 无额外排序，`O(rows)` |
| 内存排序 | 数据量小于排序缓冲区 | `O(n log n)`，CPU |
| 外部归并排序 | 超过排序缓冲区 | 生成 run + 多路归并，磁盘 I/O |

MySQL 8.0 起支持**降序索引**，`ORDER BY a ASC, b DESC` 也能走索引；此前混合方向通常只能 filesort。`LIMIT` 深分页（`OFFSET` 很大）即使走索引也要扫描并丢弃前面的行，常用「延迟关联」或「游标（keyset pagination）」优化。

**边界与代价**：排序列上有范围条件（`WHERE a > ? ORDER BY b`）时，`a` 之后的索引列无法用于排序；`SELECT *` 可能让覆盖索引失效，增加回表。排序缓冲区不是越大越好——每个连接一份，设置过大会挤占内存。

**实践与追问**：`ORDER BY RAND()` 慢，是因为每行生成随机数并全量排序，无法走索引，`O(n log n)` 且用临时表；大表应改用「随机主键 + 范围查询」或预生成随机列。`GROUP BY` 在旧版本可能隐式排序，8.0 后可用索引或 `ORDER BY NULL` 避免。

### 9.6 日志与指标场景

**结论**：日志/指标场景的排序通常不是「全量排序」，而是「近似有序数据的归并」「Top N 的堆」「百分位的快速选择/近似 sketch」；先确认输出到底需要什么，再选结构。

**机制**：多文件日志按时间合并，用 k 路归并（小顶堆/败者树）——每个文件内部近似有序，归并 `O(N log k)`；单文件先查是否已有序，否则外部归并，避免全量读入内存；Top N 慢请求用大小 N 的小顶堆，`O(n log N)` 且流式；P99 延迟离线排序取下标或快速选择，流式用 t-digest/HDR；去重 + 排序先排序后去重（相邻比较），比 `HashSet` 省内存但 `O(n log n)`；分页合并多路结果用多路归并，保持全局有序。

**边界与代价**：日志时间戳常是字符串，字典序对 ISO 8601 成立，但解析成 `long` 再比较更快、更不易错；跨时区要统一到 UTC。指标聚合的「排序」往往可以用计数/桶代替（按状态码、按小时分桶），不必真排。

**实践与追问**：100 GB 日志按时间排序、内存 8 GB——外部排序：分块读入、内存排序、写临时 run、多路归并；如果日志本身按时间近似有序（多进程追加），可以直接多路归并，几乎不需要排序。Top N 慢请求则流式扫日志，维护大小 N 的小顶堆，`O(n log N)`，内存 `O(N)`。

---

## 10. 边界与翻车清单

### 10.1 比较器返回差值溢出

**结论**：`(a, b) -> a - b` 在 `int` 上会溢出，导致比较结果符号错误；`Integer.MIN_VALUE` 与 `Integer.MAX_VALUE` 比较时最明显。

**机制**：`MAX_VALUE - MIN_VALUE` 在 `int` 下等于 `-1`（溢出），所以比较器认为 `MAX < MIN`。实测：

```java
Integer[] a = {Integer.MIN_VALUE, Integer.MAX_VALUE};
Arrays.sort(a, (x, y) -> x - y);
System.out.println(Arrays.toString(a));   // [2147483647, -2147483648]  ← 反了
```

两个元素就足以暴露，而且**不会抛异常**——TimSort 只做了一次插入，检测不到违约。换成 `Integer::compare` 就正确：`[-2147483648, 2147483647]`。

**边界与代价**：`long` 相减溢出更隐蔽（`Long.MIN_VALUE`/`MAX_VALUE`），`double` 相减可能丢精度；字符串用 `compareTo`，不要用 `-`。溢出后的结果「看起来像排序了」，但局部顺序错误，极难排查。

**实践与追问**：统一用 `Integer.compare(a, b)` / `Long.compare` / `Double.compare`，或 `Comparator.comparingInt`；面试写 `(a,b) -> b - a` 实现降序，是高频扣分点。

### 10.2 `null`、`NaN` 与 `-0.0`

**结论**：`Comparator` 对 `null` 默认抛 `NullPointerException`；`NaN` 与任何值（包括自己）用 `<`/`>`/`==` 比较都为 `false`，手写比较必然违反全序；`-0.0 == 0.0` 但 `Double.compare(-0.0, 0.0) < 0`。

**机制**：`NaN == NaN`、`NaN < 1.0`、`NaN > 1.0` 全是 `false`，但 `Double.compare(NaN, NaN) == 0`、`Double.compare(NaN, 1.0) > 0`；`-0.0 == 0.0` 是 `true`，但 `Double.compare(-0.0, 0.0) < 0`。`Arrays.sort(double[])` 的 Javadoc 明确说它使用 `Double.compareTo` 的全序；源码里先把 `-0.0` 转成 `0.0`、`NaN` 移到末尾，排完再还原（6.3）。`List.sort` 遇到 `null` 且比较器不支持 `null` 时抛 NPE。

**边界与代价**：`Comparator.nullsFirst`/`nullsLast` 只处理 `null`，不处理 `NaN`；`Double.compare` 把 `NaN` 当最大，业务上可能希望「NaN 当缺失值排最后」——那需要显式判断 `Double.isNaN`。`-0.0` 的排序位置在金融/科学计算里可能有意义，不要随手 `+0.0` 归一化。

**实践与追问**：`Arrays.sort(double[])` 和 `sort(Double[])` 对 `NaN`/`-0.0` 的次序一致（都按全序），但 `Double[]` 走 TimSort、`double[]` 走双轴快排，性能不同；`Double[]` 含 `null` 会 NPE。

### 10.3 快排栈溢出与三路分区写错

**结论**：朴素快排在有序输入上递归深度 `O(n)`，大数组会 `StackOverflowError`；三路分区的 `i`/`lt`/`gt` 更新顺序写错会死循环或越界。

**机制**：常见错误与修法——递归长侧导致栈深 `O(n)`，改成先递归短侧；三路 `a[i] > pv` 时 `i++` 会漏检从 `gt` 换来的元素，`i` 不能前进；`gt` 初值写成 `hi-1` 会漏掉最后一个元素，必须 `gt = hi`；循环条件用 `i < gt` 会漏掉 `i == gt`，必须 `i <= gt`；Hoare 的 `while (a[i] < p) i++` 不加边界会越界，改用 `do-while` + pivot 哨兵。

**边界与代价**：栈溢出不是「数据量大才发生」——线程栈常见 512KB~2MB（本机 Corretto 21 实测 2MB，`-Xss` 可调），递归 10 万层就足够溢出；`StackOverflowError` 是 `Error`，`catch (Exception)` 抓不到。三路分区的 bug 往往在「全相等」或「已有序」用例上才暴露，随机数据反而能过。

**实践与追问**：写完快排至少测四组：空数组、单元素、全相等、已有序；再测「大量重复」和「逆序」。JDK 的做法是「小区间插入 + 尾递归消除 + 深度上限堆排」，三重保险。

### 10.4 计数排序的负值与值域

**结论**：计数排序必须处理负值（偏移 `min`）、值域溢出（`max-min+1` 用 `long`）、值域过大（直接拒绝或换算法）；稳定写法必须逆序回填。

**机制**：写法上三件事缺一不可：`long range = (long) max - min + 1` 防 `int` 溢出，`if (range > LIMIT) throw ...` 拒绝超大值域，`cnt[x - min]++` 用 `min` 做负值偏移；回填必须 `for (i = n-1; i >= 0; i--) out[--cnt[a[i]-min]] = a[i]`，逆序才稳定。

**边界与代价**：`Integer.MIN_VALUE` 到 `MAX_VALUE` 的值域是 `2^32`，`int` 装不下，数组也必然 OOM；值域 10 亿时 `int[10亿]` 就是 4 GB。浮点不能直接计数，必须先量化，量化会丢精度。

**实践与追问**：计数排序能稳定，但只在「逆序回填 + 前缀和」写法下；很多教科书的正序回填版本是不稳定的。值域大但重复多时，用哈希计数 + 排序键，或桶排序，别硬开计数数组。

---

## 11. 高频追问集

**Q1：为什么 Java 基本类型用快排、对象用 TimSort？**
基本类型的相等不可观测，稳定性没有意义，双轴快排原地、常数小、缓存友好；对象的相等可能携带不同 payload，稳定性影响业务结果，TimSort 稳定且对部分有序数据自适应。源码上 `Arrays#sort(int[])` 走 `DualPivotQuicksort`，`Arrays#sort(Object[])` 走 `ComparableTimSort`，带比较器走 `TimSort`。

**Q2：快排最坏 O(n²) 怎么触发？工程上怎么防？**
固定 pivot + 有序/逆序输入，或二路分区 + 全相等，每次只排除一个元素，递推 `T(n)=T(n-1)+Θ(n)`。防御：随机化/三数取中、三路分区、小区间插入、尾递归消除（先递归短侧）、深度超限切堆排；JDK 的深度预算是 384。

**Q3：TimSort 的 MIN_MERGE 为什么是 32？minRun 怎么算？**
32 是经验值（Tim Peters 的 C 版用 64，Java 实测 32 更好），必须是 2 的幂。`minRunLength(n)` 把 `n` 不断右移直到 `<32`，过程中丢掉任何 1 就加 1，结果落在 `[16,32]`；目的是让 run 数量接近 2 的幂，归并树平衡。

**Q4：稳定性有什么用？举个多键排序的例子。**
先按创建时间排（次要键），再按状态排（主要键），稳定排序能保留同状态内的创建时间顺序；不稳定排序会打乱它。或者 UI 列表「同分保持原顺序」。

**Q5：计数排序为什么逆序回填才稳定？**
前缀和给出每个值区间的末尾位置；从右往左处理时，后出现的相等元素先放到更靠后的位置，先出现的自然在前。正序回填会把相等元素的次序反转。

**Q6：快速选择期望 O(n) 怎么推？为什么不是 2n？**
每轮扫描 `n` 后只保留一侧；随机 pivot 下保留侧期望规模约 `3n/4`，几何级数收敛到 `4n`；精确分析找中位数约 `3.39n` 次比较（实测 3.43n）。「`n + n/2 + … = 2n`」错在假设每次恰好减半，实际期望是 `3n/4`。

**Q7：median-of-medians 保证 O(n)，为什么工程不用？**
每轮五元组排序 + 递归求中位数，常数约 10~20 倍，实际跑不过随机化快选；只有必须确定性最坏 `O(n)` 的场景才值得。工程常用「随机化 + 三路 + 内省」。

**Q8：比较器违反契约会怎样？**
TimSort 在合并时可能抛 `IllegalArgumentException: Comparison method violates its general contract!`，但不是所有违约都能检测到（小数组、某些模式会静默错排）；`PriorityQueue`/`TreeMap` 完全不检测，会静默损坏结构。常见原因：减法溢出、`NaN`、比较依赖可变状态、缺少 tie-break。

**Q9：10 亿条日志按时间排序，内存 8 GB，怎么做？**
外部排序：分块读入 → 内存排序生成 run → 多路归并（堆/败者树）。如果日志本身近似有序（多进程追加），直接多路归并即可，几乎不用排序。单机顺序扫 + 大小 k 的堆只适用于 Top K，不适用于全量排序。

---

## 12. 参考资料

- OpenJDK 21 源码 `java.base/java/util/Arrays.java`：`sort(int[])`、`sort(long[])`、`sort(short[])`、`sort(char[])`、`sort(byte[])`、`sort(float[])`、`sort(double[])`、`sort(Object[])`、`sort(T[], Comparator)`、`parallelSort`、`MIN_ARRAY_SORT_GRAN`、`LegacyMergeSort`。
- OpenJDK 21 源码 `java.base/java/util/DualPivotQuicksort.java`：`sort(int[], int, int, int)`、`MAX_INSERTION_SORT_SIZE`、`MAX_MIXED_INSERTION_SORT_SIZE`、`MIN_PARALLEL_SORT_SIZE`、`MIN_TRY_MERGE_SIZE`、`MAX_RECURSION_DEPTH`、`countingSort`、浮点 `-0.0`/`NaN` 处理。
- OpenJDK 21 源码 `java.base/java/util/TimSort.java`：`MIN_MERGE`、`MIN_GALLOP`、`INITIAL_TMP_STORAGE_LENGTH`、`sort`、`countRunAndMakeAscending`、`binarySort`、`minRunLength`、`mergeCollapse`、`mergeAt`、`gallopLeft`、`gallopRight`、`mergeLo`、`mergeHi`、`ensureCapacity`。
- OpenJDK 21 源码 `java.base/java/util/ComparableTimSort.java`：自然序版本，`MIN_MERGE = 32`。
- OpenJDK 21 源码 `java.base/java/util/Collections.java#sort(List)`、`java.base/java/util/List.java#sort`、`java.base/java/util/ArrayList.java#sort`。
- Thomas H. Cormen 等，《算法导论》（第 3 版）：第 2 章插入排序、第 7 章快速排序、第 8 章线性时间排序、第 9 章中位数与顺序统计量。
- R. Sedgewick, K. Wayne，《算法（第 4 版）》：第 2 章排序、第 5 章查找。
- Tim Peters, *listsort.txt*（Python TimSort 设计文档）；McIlroy, *Optimistic Sorting and Information Theoretic Complexity*, SODA 1993。
- V. Yaroslavskiy, J. Bentley, J. Bloch, *Dual-Pivot Quicksort*（2009）：JDK 7 起的双轴快排；M. D. McIlroy, *A Killer Adversary for Quicksort*, 1999。
- D. E. Knuth, *The Art of Computer Programming, Vol. 3*：排序与外部排序。
- R. W. Floyd, R. L. Rivest, *Expected Time Bounds for Selection*, CACM, 1975；M. Blum 等, *Time Bounds for Selection*, JCSS, 1973；D. R. Musser, *Introspective Sorting and Selection Algorithms*, 1997。

---

## 附：一页速记

| 结论 | 要点 |
| --- | --- |
| 插入排序 | `Θ(n + inv)`，小数组/近乎有序最快；稳定；JDK cutoff 44 |
| 冒泡/选择 | 冒泡交换 = 逆序对；选择比较恒 `n(n-1)/2`、交换 ≤ `n-1`、不稳定 |
| 希尔 | 按 gap 分组插入；不稳定；复杂度取决于增量序列 |
| 快排 | 平均 `1.39 n log2 n`，最坏 `O(n²)`，原地 `O(log n)` 栈，不稳定 |
| 快排防御 | 随机/三数取中 + 三路 + 插入 cutoff + 尾递归 + 深度超限切堆排 |
| 归并 | 稳定，`O(n)` 辅助空间，链表 `O(log n)`/`O(1)`，外部排序地基 |
| TimSort | `MIN_MERGE=32`、`MIN_GALLOP=7`、run + 二分插入 + 栈不变式 + galloping |
| JDK 分派 | 基本类型 `DualPivotQuicksort`；对象自然序 `ComparableTimSort`；对象+比较器 `TimSort` |
| 双轴阈值 | 非最左且 `bits&1` 且 `size<65+bits` 混合插入；`size<44` 插入；`>4096` 试归并；深度 `>384` 堆排 |
| 计数/桶/基数 | `O(n+k)`/`O(n+k)`/`O(d(n+b))`，前提是值域可控、可映射、可按位分解 |
| 快速选择 | 期望 `O(n)`（约 `3.4n` 比较），最坏 `O(n²)`；BFPRT 保证 `O(n)` 但常数大 |
| 比较器 | 必须全序；减法溢出、`NaN`、`null` 是三大坑；TimSort 检测是概率性的 |
| 稳定性 | 多键排序「从次要键到主要键」依赖稳定；比较器链一次排完更划算 |
| 对象排序 | 排引用，`Integer[]` 比 `int[]` 贵数倍；能用基本类型就用 |

五句话记住这篇：

1. **比较排序的下界是 `Ω(n log n)`**，快排平均贴着下界，归并/TimSort 同阶，堆排常数更大；非比较排序靠「键可索引」绕过下界，代价是前提极强。
2. **快排的一切都在分区**：Lomuto 简单但交换多，Hoare 快但返回值不是 pivot 下标；重复多必须三路，有序输入固定 pivot 必退化。
3. **TimSort = 归并 + run 识别 + 二分插入 + 栈不变式 + galloping**，最好 `O(n)`、最坏 `O(n log n)`、稳定；Java 用它排对象，是因为稳定性只对对象可观测。
4. **`Arrays#sort` 只有四条路径**：基本类型双轴快排、对象自然序 `ComparableTimSort`、对象比较器 `TimSort`、并行 ForkJoin；`Collections.sort` 只是 `list.sort` 的转发。
5. **只要第 k 个就用快速选择**（期望 `O(n)`、会改输入），流式或 `k` 很小用堆（`O(n log k)`）；写比较器永远用 `Integer.compare`/`comparingInt`，别写减法。
