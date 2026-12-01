# 堆、优先队列与 Top K：建堆 O(n) 与海量数据取前 K

> 一句话概括：堆是一种只维护「父子偏序」的完全二叉树，数组存储让父子定位变成一次下标运算，自底向上 heapify 又把建堆从直觉上的 `O(n log n)` 压到 `O(n)`；优先队列是它的工程封装，而 Top K 是「k 远小于 n」时堆最划算的落点。

预计阅读时间：大约 80 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

版本基线：源码与示例以 JDK 21（LTS）为基线；JDK 25 是当前最新 LTS，本文示例统一用 Java 21。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触堆 | 第 1 章、2.1、5.2、文末速记 | 堆长什么样、数组下标怎么算、Top K 为什么用小顶堆 |
| 中级 / 日常开发 | 第 1~5 章，重点 4.2~4.4、5.5 | `PriorityQueue` 的语义与坑、三种 Top K 解法怎么选 |
| 高级 / 准备面试 | 2.2 推导、第 3 章、4.3 源码、5.5、第 6 章 | `O(n)` 建堆证明、堆排序为何慢、海量数据与流式中位数 |
| 资深 / 做架构选型 | 5.5、第 7~9 章 | 分片归并、调度器/定时器选型、索引堆与可并堆的取舍 |

目录：

1. 堆是什么：完全二叉树 + 堆序
2. 建堆为什么是 O(n)
3. 堆排序：原地、不稳定、为什么比快排慢
4. Java `PriorityQueue` 源码与语义
5. Top K：三种解法与海量数据
6. 中位数与流式数据
7. 堆的工程应用
8. 其他堆：d 叉堆、斐波那契堆、可并堆与索引堆
9. 边界与翻车清单
10. 高频追问集
11. 参考资料
12. 附：一页速记

---

## 1. 堆是什么：完全二叉树 + 堆序

### 1.1 两条性质，缺一不可

**结论**：堆是满足两条性质的完全二叉树——**结构上**是完全二叉树，**顺序上**每个节点都不大于（小顶堆）或不小于（大顶堆）它的孩子。它只维护「父与子」的偏序，不维护兄弟之间、左右子树之间的顺序。

**机制**：

- **完全二叉树**：除最后一层外每层填满，最后一层靠左连续。树中没有「洞」，才能直接映射到数组。
- **堆序性质**：小顶堆 `a[parent] <= a[child]`；大顶堆相反。只约束父子，不约束兄弟。
- **推论**：根一定是全局最值；第二小/第二大可能是根的任一孩子，无法 `O(1)` 得到；中序遍历也不有序。

```mermaid
graph TD
    A["a[0] = 3"] --> B["a[1] = 7"]
    A --> C["a[2] = 5"]
    B --> D["a[3] = 9"]
    B --> E["a[4] = 8"]
    C --> F["a[5] = 11"]
    C --> G["a[6] = 10"]
```

上图是小顶堆：父节点都不大于孩子，但 `7` 与 `5` 谁在前、`9/8/11/10` 之间怎么排，堆并不关心。

| 维度 | 小顶堆 / 大顶堆 | 平衡二叉搜索树 |
| --- | --- | --- |
| 维护的顺序 | 只有父子偏序 | 全局中序有序 |
| 取最值 | `O(1)` | `O(log n)` |
| 查找任意值 | `O(n)` | `O(log n)` |
| 范围查询 | 不支持 | 天然支持 |
| 实现成本 | 数组 + 两个下沉/上浮函数 | 旋转、着色、删除修复 |
| 典型用途 | 优先队列、Top K、Dijkstra、定时器 | 有序 Map/Set、范围统计 |

大顶堆与小顶堆结构相同，只是 `siftUp/siftDown` 的比较方向相反：小顶堆根最小，用于 `PriorityQueue` 默认、Dijkstra、定时器、Top K 保留最大 k 个；大顶堆根最大，用于堆排序第一阶段、双堆中位数的小半、保留最小 k 个。

**边界与代价**：堆不是排序结构，也不是查找结构；遍历得到层序，不是优先级顺序；查找任意元素只能线性扫描。把「堆顶最小」说成「整个堆有序」是典型失分点。

**实践与追问**：判断该不该用堆只问一句——**是不是只需要反复拿最值，而不需要按 key 查找或范围查询？** 是就用堆，否则用平衡树或哈希表。

### 1.2 数组存储：四个下标公式

**结论**：完全二叉树按层序放进数组后，父子关系可以用纯算术表达：0-based 下父亲 `(i-1)/2`，左孩子 `2i+1`，右孩子 `2i+2`。

**机制**：

```
下标:   0    1    2    3    4    5     6
值:     3    7    5    9    8    11    10
```

| 关系 | 0-based（Java/C/Go/Python） | 1-based（CLRS、`java.util.Timer`） |
| --- | --- | --- |
| 父亲 | `(i - 1) / 2` | `i / 2` |
| 左孩子 | `2 * i + 1` | `2 * i` |
| 右孩子 | `2 * i + 2` | `2 * i + 1` |
| 最后一个非叶子 | `n / 2 - 1` | `n / 2` |
| 叶子下标范围 | `[n/2, n-1]` | `[n/2 + 1, n]` |
| 树高 | `floor(log2 n)` | `floor(log2 n)` |

「最后一个非叶子是 `n/2 - 1`」的推导：下标 `i` 有孩子当且仅当 `2i+1 < n`，解得 `i <= n/2 - 1`（整数除法），正好是建堆循环的起点。

**边界与代价**：0-based 与 1-based 不能混用，这是手写堆最常见的 off-by-one 来源；`java.util.Timer` 的内部 `TaskQueue` 就是 1-based（根在 `queue[1]`）。数组还要区分「容量 `length`」与「元素个数 `size`」。

### 1.3 为什么用数组而不是链式

**结论**：完全二叉树没有空洞，数组下标天然编码父子关系；相比链式节点，数组省掉每节点 2~3 个指针、访问局部性好、扩容摊还 `O(1)`，所以工程实现几乎清一色用数组。

**机制**：链式每节点要存 `left/right`（有时还有 `parent`），64 位 JVM 压缩指针也要 12 字节，再加对象头；数组每个 `int` 只占 4 字节。`siftDown` 访问 `i`、`2i+1`、`2i+2`，虽跨度增大，仍落在同一片连续内存，缓存行与预取能覆盖；链式每次跳转都可能 cache miss。插入只写数组槽位，不产生垃圾对象，对 GC 友好。按几何倍数扩容，n 次插入总拷贝 `O(n)`，摊还 `O(1)`。

**边界与代价**：需要连续内存，超大堆扩容瞬间要「旧 + 新」两份内存；扩容单次 `O(n)` 有毛刺；合并两个堆是 `O(n)`；不支持 `decrease-key`，除非额外维护索引（8.4）；数组天然是二叉的，d 叉堆需改公式（8.1）。

**实践与追问**：JDK `PriorityQueue`、C++ `std::priority_queue`（`vector` + `push_heap/pop_heap`）、Python `heapq`（list）、Go `container/heap`（slice）全是数组二叉堆。这不是巧合，而是「完全二叉树 + 连续内存」在工程上太难被打败。

---

## 2. 建堆为什么是 O(n)

### 2.1 自底向上 heapify 与求和推导

**结论**：建堆从最后一个非叶子开始，依次对每个节点 `siftDown` 到根。「自底向上」保证处理某节点时左右子树已是合法堆，一次下沉就能修复整棵子树。总代价是 `O(n)`，比较次数上界约 `2n`。

**机制**：核心循环只有三行：

```java
// 对数组前 n 个元素原地建小顶堆，O(n)
for (int i = (n >>> 1) - 1; i >= 0; i--) {
    siftDown(a, i, a[i], n);
}
```

从 `n/2 - 1` 开始，因为更大的下标全是叶子，叶子天然是堆；倒序遍历，因为孩子下标一定大于父亲，孩子已被处理。`siftDown` 把 `x` 放到下标 `k`，不断与更小的孩子交换，直到满足堆序或到叶子。

推导：设树高 `H = floor(log2 n)`，按高度 `h` 分组（叶子 `h=0`）。高度 `h` 的节点最多 `ceil(n/2^(h+1))` 个，每个最多下沉 `h` 层，每层最多 2 次比较：

```
T(n) <= Σ(h=0..H) (n / 2^(h+1)) * h * 2 = 2n * Σ h/2^(h+1) < 2n * 1 = O(n)
```

其中 `Σ(h>=0) h/2^(h+1) = 1`（因为 `Σ h/2^h = 2`）。用 `n=16` 核对：高度 0 有 8 个节点、代价 0；高度 1 有 4 个、各最多 1 层；高度 2 有 2 个、各最多 2 层；高度 3 有 1 个、最多 3 层，总下沉层数最多 `0+4+4+3=11 < 16`。直觉版：一半节点是叶子，四分之一只需下沉一层，八分之一最多两层……

**边界与代价**：`heapify` 只适用于「已经拥有全部元素」的批量建堆，无法替代动态插入；流式数据仍只能逐个 `offer`（最坏 `O(n log n)`）。`siftDown` 依赖逻辑大小 `n`，数组容量可以更大，二者不能混。上界 `2n` 是保守估计，随机数据实测约 `1.8n~2n`。

### 2.2 与逐个插入建堆对比

**结论**：逐个 `offer` 建堆最坏 `O(n log n)`；对随机排列，单次插入期望上浮距离小于 2 层，总期望 `O(n)`。工程上仍优先批量 `heapify`，因为有最坏保证且常数更小。

**机制**：

| 建堆方式 | 最坏 | 期望/平均 | 额外空间 | 说明 |
| --- | --- | --- | --- | --- |
| 自底向上 `heapify` | `O(n)` | `O(n)` | `O(1)` | 从 `n/2-1` 倒序下沉，有确定性上界 |
| 逐个插入 `offer` | `O(n log n)` | `O(n)`（随机输入） | `O(1)` | 最坏情况每次都要浮到根 |
| 先排序再建堆 | `O(n log n)` | `O(n log n)` | 取决于排序 | 多此一举 |

期望分析：新元素插入堆底，上浮 `k` 层的概率约 `1/2^(k+1)`，期望上浮层数 `Σ k/2^(k+1) < 2`。但最坏情况真实存在：对小顶堆，严格递减的输入让每个新元素都成为最小值，第 i 次插入代价 `log i`，总计 `Θ(n log n)`。

**边界与代价**：「期望 O(n)」依赖输入随机；有序、逆序或攻击者构造的输入可能退化到 `O(n log n)`。逐个插入常数也更大（每次判断扩容、写 `modCount`）。

**实践与追问**：`new PriorityQueue<>(collection)` 走 `heapify`，是 `O(n)`；`new PriorityQueue<>(); addAll(collection)` 是逐个 `offer`，最坏 `O(n log n)`。批量构造用前者。

### 2.3 基本操作复杂度与「洞」技巧

**结论**：取堆顶 `O(1)`；插入与删除堆顶 `O(log n)`；查找/删除任意元素 `O(n)`；建堆 `O(n)`；堆排序 `O(n log n)`。

**机制**：

| 操作 | 做法 | 时间 | 空间 |
| --- | --- | --- | --- |
| `peek` / 取最值 | 读 `a[0]` | `O(1)` | `O(1)` |
| `offer` / 插入 | 放到末尾，`siftUp` | `O(log n)` | `O(1)` |
| `poll` / 删除堆顶 | 末尾元素移到根，`siftDown` | `O(log n)` | `O(1)` |
| `remove(Object)` | 线性找到下标，再 `siftDown`/`siftUp` | `O(n)` | `O(1)` |
| `contains` | 线性扫描 | `O(n)` | `O(1)` |
| 建堆 | 自底向上 `siftDown` | `O(n)` | `O(1)` |

`siftUp` 与 `siftDown` 都采用「洞」写法：先把待移动元素暂存，沿途把父亲（或孩子）往洞里搬，最后一次写入。每层只有一次写，而不是 `swap` 的两次写；JDK 的 `PriorityQueue#siftUpComparable` 和 `#siftDownComparable` 都是这个套路。

**边界与代价**：`O(log n)` 的前提是完全二叉树；如果实现成允许空洞的普通二叉树，树高可能退化到 `O(n)`。`remove(Object)` 的 `O(n)` 常被忽略——调度器里按任务 id 取消任务，如果只用 `PriorityQueue`，每次都要线性扫描，这就是索引堆存在的理由（8.4）。

**实践与追问**：`poll` 把末尾元素放到根，而不是把两个孩子依次上移，因为前者只需一次 `siftDown`，`O(log n)`；让孩子链式上移会破坏完全二叉树性质，数组映射就崩了。

### 2.4 可运行实验：验证 O(n) 上界

**结论**：用 100 万个随机整数实测，`heapify` 比较次数约 `1.97M`，是 `2n` 的 94%，与 `O(n)` 推导一致；逐个插入建堆最坏是 `Θ(n log n)`（见 2.2）。

**机制**：下面的类实现数组小顶堆的 `heapify` 并统计比较次数：

```java
import java.util.Arrays;
import java.util.concurrent.ThreadLocalRandom;

public class HeapLab {
    static long cmp;
    static boolean less(int x, int y) { cmp++; return x < y; }

    /** 原地建小顶堆：O(n)。 */
    static void heapify(int[] a, int n) {
        for (int i = (n >>> 1) - 1; i >= 0; i--) {
            int k = i, x = a[k], half = n >>> 1;
            while (k < half) {                     // siftDown
                int c = (k << 1) + 1;
                if (c + 1 < n && less(a[c + 1], a[c])) c++;
                if (!less(a[c], x)) break;
                a[k] = a[c];
                k = c;
            }
            a[k] = x;
        }
    }

    public static void main(String[] args) {
        int n = 1 << 20;
        int[] a = new int[n];
        for (int i = 0; i < n; i++) a[i] = ThreadLocalRandom.current().nextInt();
        heapify(a, n);
        System.out.printf("heapify: %d comparisons, 2n=%d, ratio=%.2f%n",
                cmp, 2L * n, cmp / (2.0 * n));
    }
}
```

一次实际运行（JDK 21，Apple Silicon）：

```text
heapify: 1973043 comparisons, 2n=2097152, ratio=0.94
```

**边界与代价**：比较次数依赖随机种子，每次运行有小幅波动；这里验证的是量级与上界，不是精确常数。

**实践与追问**：建堆已是 `Ω(n)`（每个元素都要看一遍），`O(n)` 最优；能优化的只有常数（减少比较、提高缓存命中）。

---

## 3. 堆排序：原地、不稳定、为什么比快排慢

### 3.1 流程：建大顶堆，反复把根换到末尾

**结论**：先用 `O(n)` 建成大顶堆，然后重复「堆顶与堆尾交换、堆大小减一、新根 `siftDown`」，n-1 轮后数组升序。总时间 `O(n log n)`，额外空间 `O(1)`，不稳定。

**机制**：

```text
阶段 1：build max-heap                  O(n)
阶段 2：for i = n-1 down to 1:
          swap(a[0], a[i])              最大值放到最终位置
          siftDown(0, i)                在 [0, i) 上恢复堆序
        each O(log i)                   总计 O(n log n)
```

```mermaid
flowchart LR
    A["无序数组"] --> B["自底向上建大顶堆 O(n)"]
    B --> C{"堆大小 > 1 ?"}
    C -- 是 --> D["堆顶与堆尾交换"]
    D --> E["堆大小减一，新根下沉 O(log n)"]
    E --> C
    C -- 否 --> F["数组升序"]
```

用大顶堆是因为最大值要放到数组末尾，正好对应升序；用小顶堆会得到降序。

**边界与代价**：`siftDown` 的边界必须用「当前堆大小 i」而不是数组长度，否则会把已经排好的尾部搅乱，这是手写堆排序最常见的 bug。

**实践与追问**：先写 `siftDown(a, k, n)`，再写 `buildHeap`，最后写主循环，三段各自可测。

### 3.2 稳定性：一个反例就够

**结论**：堆排序不稳定。堆顶与堆尾的远距离交换会打乱相等元素的相对次序。

**机制**：取 `[3a, 3b, 1]`（`a`、`b` 标记两个相等的 3 谁先出现）：

1. 建大顶堆：`[3a, 3b, 1]` 已满足堆序；
2. 交换 `a[0]` 与 `a[2]`：`[1, 3b, 3a]`，堆大小变为 2；
3. 对新根下沉：`1 < 3b`，交换 → `[3b, 1, 3a]`；
4. 交换 `a[0]` 与 `a[1]`：`[1, 3b, 3a]`。

最终 `3b` 排在 `3a` 前面，而原始顺序是 `3a` 在前，稳定性被破坏。

**边界与代价**：不稳定的根源是**远距离交换**，不是比较符；把 `<=` 改成 `<` 也救不了。归并/插入排序稳定，是因为只做相邻段合并或相邻移动。

**实践与追问**：需要稳定且 `O(n log n)` 选归并/TimSort；需要原地且不要求稳定，快排通常首选，堆排做「最坏情况兜底」。

### 3.3 为什么实际比快排慢

**结论**：堆排序比较次数更多（约 `2n log n`，快排平均约 `1.39n log n`），且 `siftDown` 下标跳跃破坏缓存局部性、分支预测差、远距离交换多；所以同为 `O(n log n)`，实际常数明显更差。

**机制**：

| 原因 | 堆排序 | 快速排序 |
| --- | --- | --- |
| 比较次数 | 约 `2n log2 n` | 平均约 `1.39n log2 n` |
| 内存访问 | `siftDown` 每层跳到 `2i+1`，跨度指数增长 | partition 顺序扫描，预取友好 |
| 分支预测 | 每层比较两个孩子，方向不稳定 | partition 分支更可预测 |
| 交换距离 | 堆顶与堆尾远距离交换 | 大多在窗口内交换 |
| 对有序输入 | 仍满额 `O(n log n)` | 好的 pivot 可接近，插入排序 cutoff 更快 |
| 最坏情况 | 稳定 `O(n log n)` | 朴素实现 `O(n²)`，需随机化/内省 |

另一个常被忽略的点：`siftDown` 每层先比较左右孩子、再比较 `x` 与较小者，**比较次数几乎是快排的两倍**；快排的 partition 一次比较就能决定一个元素的位置。

**边界与代价**：堆排并非一无是处——**确定性最坏 `O(n log n)`** 与 **`O(1)` 额外空间**在实时系统、嵌入式、内省排序兜底中仍有价值。C++ `std::sort` 就是「快排 + 堆排兜底 + 小数组插入排序」的混合。

**实践与追问**：追问「既然最坏更好，为什么 Java 不用它？」——对象排序用 TimSort（稳定、自适应），基本类型用双轴快排（常数小），堆排只作为竞赛/教学/特殊内存约束的选择。

### 3.4 与归并、快排的工程对比

**结论**：三者都是 `O(n log n)`，差异在稳定性、空间与常数：快排平均最快且原地但不稳定；归并稳定、适合链表/外部排序但需 `O(n)` 空间；堆排原地且最坏确定，但缓存局部性与常数最差。

**机制**：`Arrays.sort(int[])` 用双轴快排，`Arrays.sort(Object[])` 用 TimSort（归并 + 插入），JDK 没有公开的堆排序 API；完整的复杂度、稳定性与工程选型对比见 [排序与选择](sorting-and-selection.md)，这里只保留堆排的取舍结论。

**边界与代价**：归并的 `O(n)` 额外空间在超大数组上可能不可接受；快排 `O(n²)` 最坏在对抗性输入下真实存在；堆排的常数劣势在 n 很大时非常明显。

**实践与追问**：面试问「怎么选排序」，答「先看稳定性和内存约束，再看规模与是否部分有序；Java 基本类型直接 `Arrays.sort`，对象要稳定也用 `Arrays.sort`（TimSort），不要自己写快排」。

---

## 4. Java `PriorityQueue` 源码与语义

### 4.1 语义速查：默认小顶堆，不是线程安全

**结论**：`java.util.PriorityQueue` 是基于数组二叉堆的**无界**优先队列，默认自然序组织成**小顶堆**；不允许 `null`；非线程安全；迭代器**不保证任何顺序**；允许重复；不支持 `decrease-key`。

**机制**（对照 OpenJDK 21 源码）：

| 事实 | 说明 | 源码锚点 |
| --- | --- | --- |
| 默认容量 11 | `DEFAULT_INITIAL_CAPACITY = 11` | `PriorityQueue#DEFAULT_INITIAL_CAPACITY` |
| 默认小顶堆 | 自然序升序，`queue[0]` 最小 | 类注释、`PriorityQueue#peek` |
| 比较器可为 `null` | `null` 表示用元素的 `Comparable` 自然序 | `PriorityQueue#siftUp` |
| 不允许 `null` | `offer(null)` 抛 `NullPointerException` | `PriorityQueue#offer` |
| 非线程安全 | 并发修改需外部同步 | 类注释 |
| 迭代器无序 | `iterator()`、`spliterator()` 不保证顺序 | 类注释 |
| 允许重复 | 堆不按 `equals` 去重 | `PriorityQueue#offer` |
| 无 `decrease-key` | 改优先级只能删除再插入 | 无此 API |

类注释给出的复杂度：`offer/poll/remove()` 为 `O(log n)`；`remove(Object)/contains` 为 `O(n)`；`peek/element/size` 为 `O(1)`。

**边界与代价**：`PriorityQueue` 是无界的，容量只受内存限制；`peek()` 空队列返回 `null`，`element()` 抛 `NoSuchElementException`，`poll()` 空队列返回 `null`。

**实践与追问**：不要用 `PriorityQueue` 去重或按 key 查找；`contains/remove(Object)` 是线性扫描，而且用 `equals` 而不是比较器（9.3）。Queue 家族的完整梳理见 [Queue 与 Deque 家族](../backend/java/collections/queue-deque-and-priority-queue.md)。

### 4.2 比较器语义与 `b - a` 溢出

**结论**：`Comparator.compare(a, b)` 返回负数表示 `a` 优先级更高（排在前面）。自然序对应小顶堆；大顶堆应写 `Comparator.reverseOrder()` 或 `Integer.compare(b, a)`，**不要写 `(a, b) -> b - a`**，整数减法会溢出。

**机制**：`PriorityQueue` 的两个方向停止条件相反——`siftUp` 在 `key >= 父亲` 时停止（`key.compareTo(parent) >= 0`），`siftDown` 在 `key <= 较小孩子` 时停止（`key.compareTo(child) <= 0`），见 JDK 21 `PriorityQueue#siftUpComparable` 与 `#siftDownComparable`。溢出演示（真实运行结果）：

```java
PriorityQueue<Integer> bad = new PriorityQueue<>((x, y) -> y - x);
for (int x : new int[]{Integer.MIN_VALUE, -1, 0, 1, Integer.MAX_VALUE}) bad.offer(x);
// 依次 poll：0 2147483647 1 -1 -2147483648
```

期望的降序是 `2147483647 1 0 -1 -2147483648`，但 `Integer.MIN_VALUE` 被排到最后。原因：`0 - Integer.MIN_VALUE` 在 `int` 下溢出为 `Integer.MIN_VALUE`（负数），比较器因此认为 `0` 比 `MIN_VALUE` 更「大」；`1 - MIN_VALUE` 同理。

**边界与代价**：比较器必须满足全序（自反、反对称、传递，且与等价关系一致）。堆不校验这些性质；一旦违反，`siftUp/siftDown` 基于错误判断移动元素，堆**静默损坏**——`poll` 不再返回极值，但不抛异常。这一点和 `TimSort` 不同：`Arrays.sort(Object[])` 检测到违约时可能抛 `IllegalArgumentException: Comparison method violates its general contract!`，`PriorityQueue` 不会。

**实践与追问**：除了溢出，还要注意 `double` 的 `NaN`（用 `Double.compare`，别强转 `int`）、字符串不要用 `-`、字段可能为 `null` 时用 `Comparator.nullsFirst/nullsLast`。

### 4.3 `siftUp` / `siftDown` 源码：洞式移动

**结论**：JDK 21 的 `siftUp` 从插入位置向上，把父亲往下搬，直到 `key >= 父亲`；`siftDown` 从根向下，先选出较小的孩子，再把孩子往上搬，直到 `key <= 较小孩子`。两者都只做一次最终写入。

**机制**：以下是 OpenJDK 21 的核心代码（省略注释）：

```java
// java.util.PriorityQueue#siftUpComparable
private static <T> void siftUpComparable(int k, T x, Object[] es) {
    Comparable<? super T> key = (Comparable<? super T>) x;
    while (k > 0) {
        int parent = (k - 1) >>> 1;
        Object e = es[parent];
        if (key.compareTo((T) e) >= 0) break;
        es[k] = e;
        k = parent;
    }
    es[k] = key;
}

// java.util.PriorityQueue#siftDownComparable
private static <T> void siftDownComparable(int k, T x, Object[] es, int n) {
    Comparable<? super T> key = (Comparable<? super T>) x;
    int half = n >>> 1;           // 只循环到非叶子
    while (k < half) {
        int child = (k << 1) + 1; // 先假设左孩子更小
        Object c = es[child];
        int right = child + 1;
        if (right < n && ((Comparable<? super T>) c).compareTo((T) es[right]) > 0)
            c = es[child = right];
        if (key.compareTo((T) c) <= 0) break;
        es[k] = c;
        k = child;
    }
    es[k] = key;
}
```

几个实现细节：

- `siftUp` 用 `(k - 1) >>> 1` 而不是 `/ 2`：无符号右移对非负下标等价，通常更快；`k > 0` 保证不下溢。
- `siftDown` 用 `half = n >>> 1` 作为非叶子边界，`k < half` 时才有孩子，比每层判断 `2k+1 < n` 少一次比较。
- 先选较小孩子（`right < n` 且右孩子更小才切换），再与 `key` 比较；`key` 已不大于较小孩子就停止。
- `siftUp/siftDown` 各有 `Comparable` 与 `Comparator` 两个版本，JDK 注释说明这是为了「简化并加速强制转换与比较」，避免热路径反复做类型判断。

`poll` 也值得一读：取 `queue[0]`，把末尾元素 `x` 移到根，`es[n] = null` 断开引用（防内存泄漏），再 `siftDown`。自己手写堆如果只做 `size--` 而不清空尾部，长时间运行会「泄漏」对象。

**边界与代价**：`removeAt(i)` 比 `poll` 多一步：把末尾元素移到 `i` 后先 `siftDown`，如果元素没动，再尝试 `siftUp`——因为末尾元素可能比 `i` 的父节点更小。这是「删除任意元素」最容易写错的地方。

**实践与追问**：手写 `siftDown` 时说出「先选较小孩子、用洞减少写入、循环到 `n/2` 为止」三点，基本能拿满分。

### 4.4 `grow` 扩容：小于 64 约翻倍，否则 1.5 倍

**结论**：JDK 21 的 `PriorityQueue#grow` 委托 `ArraysSupport.newLength`：小数组（`oldCapacity < 64`）偏好增长 `oldCapacity + 2`，实际新容量 `2*oldCapacity + 2`（约翻倍）；大数组偏好增长 `oldCapacity >> 1`（1.5 倍）。最终容量不小于 `minCapacity`。

**机制**：

```java
// java.util.PriorityQueue#grow
private void grow(int minCapacity) {
    int oldCapacity = queue.length;
    int newCapacity = ArraysSupport.newLength(oldCapacity,
            minCapacity - oldCapacity,                    /* minimum growth */
            oldCapacity < 64 ? oldCapacity + 2 : oldCapacity >> 1
                                      /* preferred growth */);
    queue = Arrays.copyOf(queue, newCapacity);
}
```

`ArraysSupport.newLength(oldLength, minGrowth, prefGrowth)` 的语义是 `prefLength = oldLength + Math.max(minGrowth, prefGrowth)`，所以每次加 1 个元素时：

| 旧容量 | 偏好增长 | 新容量 |
| --- | --- | --- |
| 11 | `11 + 2 = 13` | `24` |
| 24 | `24 + 2 = 26` | `50` |
| 50 | `50 + 2 = 52` | `102` |
| 102 | `102 >> 1 = 51` | `153` |
| 153 | `153 >> 1 = 76` | `229` |

容量序列约 `11 → 24 → 50 → 102 → 153 → 229 ...`；跨过 64 后稳定 1.5 倍增长。几何增长保证 n 次插入总拷贝 `O(n)`，摊还 `O(1)`。

**边界与代价**：`grow` 在 `offer` 里发生在 `siftUp` 之前；单次 `offer` 可能因 `O(n)` 拷贝出现毛刺。`ArraysSupport.newLength` 还会处理溢出，超过 `SOFT_MAX_ARRAY_LENGTH` 时可能抛 `OutOfMemoryError`。

**实践与追问**：已知要放 n 个元素时用 `new PriorityQueue<>(n)` 预分配；构造器要求 `initialCapacity >= 1`，传 0 抛 `IllegalArgumentException`。这也是 Top K 中 `k=0` 必须先返回、不能直接 `new PriorityQueue<>(0)` 的原因。

### 4.5 批量建堆、`remove(Object)` 与迭代器

**结论**：`PriorityQueue(Collection)` 调用 `heapify()` 自底向上建堆，`O(n)`；从另一个 `PriorityQueue` 或 `SortedSet` 构造时只做数组拷贝，不再下沉。`remove(Object)` 用 `equals` 线性查找 `O(n)`；迭代器不保证顺序，且 fail-fast。

**机制**：`heapify` 的实现是 `for (int i = (n >>> 1) - 1; i >= 0; i--) siftDown(i, ...)`，与 2.1 完全一致。构造器分派：普通 `Collection` → `initFromCollection` → `heapify`（`O(n)`）；`PriorityQueue` → `toArray` 拷贝（`O(n)`）；`SortedSet` → 拷贝（`O(n)`）；指定容量 → 仅分配数组（`O(1)`）。

`indexOf` 从 `0` 到 `size-1` 用 `o.equals(es[i])`，堆的父子关系帮不上忙；`removeAt` 先 `siftDown`、必要时再 `siftUp`。迭代器按数组下标遍历，输出层序；`toArray()` 同样无序；`modCount` 在结构性修改时自增，迭代器检测到变化就抛 `ConcurrentModificationException`。

**边界与代价**：`new PriorityQueue<>(c)` 的 `O(n)` 只在「一次性拿到全部元素」时成立；先 `new PriorityQueue<>()` 再 `addAll(c)` 会逐个 `add`，最坏 `O(n log n)`。`remove(Object)` 删除「第一个 `equals` 相等」的元素，而不是「比较器认为相等」的元素；`equals` 与比较器不一致时可能删错对象。

**实践与追问**：要按优先级遍历，反复 `poll`（会破坏队列）或 `Arrays.sort(pq.toArray())`（`O(n log n)`）；不要指望 `for (E e : pq)` 按顺序输出。

### 4.6 `PriorityBlockingQueue`：一句话版本

**结论**：`PriorityBlockingQueue` 是 `PriorityQueue` 的线程安全版本，**无界**、`take()` 阻塞、`offer()` 不阻塞；内部用一把 `ReentrantLock` 加 `notEmpty` 条件，所有堆操作串行化。

**机制**：内部同样是数组二叉堆，字段包括 `ReentrantLock lock`、`Condition notEmpty`、`Object[] queue`，默认容量 11。`offer` 在锁内判断是否需要 `tryGrow`，`take` 在队空时 `notEmpty.await()`；`tryGrow` 先在 `allocationSpinLock` 下释放主锁分配新数组，再回主锁拷贝，减少扩容期间的阻塞。

**边界与代价**：无界意味着生产长期快于消费时会持续吃内存直到 OOM；单锁意味着高并发生产/消费争抢同一把锁，`take` 与 `offer` 不能真正并行。更高吞吐可用「每线程本地堆 + 定期归并」或时间轮。

**实践与追问**：追问「和 `DelayQueue` 的区别」——前者按比较器优先级出队，元素不必实现 `Delayed`；后者按到期时间出队，元素必须实现 `Delayed`，内部也基于 `PriorityQueue`。

---

## 5. Top K：三种解法与海量数据

### 5.1 先把口径说清楚

**结论**：Top K 至少有五种口径——「第 k 大（值）」「前 k 大（集合）」「前 k 大去重」「第 k 高频」「每组 Top K」；其中去重是前 k 大的子情形，所以也可以概括为四类。口径不同，解法和边界完全不同。

**机制**：

| 口径 | 输出 | 重复元素 | 典型解法 |
| --- | --- | --- | --- |
| 第 k 大 | 一个值 | 计入（`[5,5,3]` 第 2 大是 5） | 小顶堆 / 快速选择 |
| 前 k 大 | k 个值 | 计入 | 小顶堆 / 快速选择 + 排序 |
| 前 k 大（去重） | 至多 k 个不同值 | 只算一次 | `Set` 去重后再选 |
| 第 k 高频 / 前 k 高频 | key 及频次 | 按 key 聚合 | 哈希计数 + 堆/桶 |
| 每组 Top K | 每组 k 个 | 组内规则 | 分组 + 堆 |

**边界与代价**：`k=0` 返回空；`k>n` 返回全部；`k<1` 对「第 k 大」抛异常；「前 k 大」若要求有序还要额外 `O(k log k)`。这些不写清楚，代码很容易在空数组或 `k=0` 时崩。

**实践与追问**：面试先复述口径：「我理解是前 k 大、允许重复、输出不要求有序、k 可能为 0 或大于 n，对吗？」

### 5.2 小顶堆：O(n log k)，流式最优

**结论**：维护大小为 k 的**小顶堆**，堆里始终保存「目前见过的最大 k 个元素」，堆顶是这 k 个里最小的，也就是「第 k 大的候选边界」。新元素只有大于堆顶才替换。时间 `O(n log k)`，空间 `O(k)`，单遍流式。

**机制**：为什么求最大 k 个反而用小顶堆？因为要**快速淘汰当前候选里最小的那个**；小顶堆堆顶正好是最小候选，`O(1)` 判断新元素是否值得进入，`O(log k)` 完成替换。用大顶堆则堆顶是最大候选，无法 O(1) 找到该淘汰谁。

```mermaid
flowchart LR
    S["数据流 / 数组"] --> H{"堆大小 < k ?"}
    H -- 是 --> P["offer(x)"]
    H -- 否 --> C{"x > 堆顶 ?"}
    C -- 是 --> R["poll() 淘汰最小候选<br/>offer(x)"]
    C -- 否 --> D["丢弃 x"]
    P --> H
    R --> H
```

```java
import java.util.PriorityQueue;

/** 小顶堆求前 k 大：O(n log k) 时间，O(k) 空间，流式可用。 */
static int[] topK(int[] nums, int k) {
    if (k <= 0) return new int[0];                       // k=0 直接返回
    if (nums.length == 0) return new int[0];             // 空数组：避免容量 0
    int cap = Math.min(k, nums.length);                  // 容量必须 >= 1
    PriorityQueue<Integer> pq = new PriorityQueue<>(cap); // 默认小顶堆
    for (int x : nums) {
        if (pq.size() < k) pq.offer(x);
        else if (x > pq.peek()) { pq.poll(); pq.offer(x); }
    }
    int[] res = new int[pq.size()];
    for (int i = 0; i < res.length; i++) res[i] = pq.poll(); // 升序输出
    return res;
}
// [1, 3, 9, 5, 9, 7], k=3 -> [7, 9, 9]（与排序后末尾 3 个一致）
```

**边界与代价**：

- `k` 接近 `n` 时退化为 `O(n log n)` 且额外 `O(n)` 内存，不如排序或快速选择；
- 输出无序（上面 `poll` 得到升序，代价 `O(k log k)`）；
- 流式场景只能保留 k 个候选，不能回答「排名之外的细节」；
- 去重前 k 大需要额外 `Set`；
- `k=0` 必须提前返回，否则 `new PriorityQueue<>(0)` 抛 `IllegalArgumentException`。

**实践与追问**：比较模型下找前 k 大至少 `Ω(n)`；堆法达到 `O(n log k)`。k 很小（如 10）时 `log k ≈ 3.3`，几乎线性；k 很大换快速选择。

### 5.3 快速选择：期望 O(n)，最坏 O(n²)

**结论**：快速选择用快排的 partition，只进入包含目标下标的那一侧，期望 `O(n)`；随机 pivot 下保留侧期望规模约 `3n/4`，几何级数约 `4n`，找中位数的精确分析约 `3.39n` 次比较（实测约 `3.43n`）。「`n + n/2 + … = 2n`」是「每次恰好减半」的乐观估算，低估了常数；最坏（每次 pivot 都极端）`O(n²)`，三路切分避免重复元素退化。详见 [排序与选择](sorting-and-selection.md) 第 8.1 节。

**机制**：目标是升序下标 `target = n - k`；随机 pivot 做三路切分 `[lo, lt) < pivot`、`[lt, gt] == pivot`、`(gt, hi] > pivot`，只递归包含 `target` 的一侧，等于区直接命中。完整推导、Hoare/Lomuto 变体与 `3.43n` 的实测数据见 [排序与选择](sorting-and-selection.md) 第 8.1 节，这里不重复。

**边界与代价**：

- 最坏 `O(n²)`：有序数组固定取首元素做 pivot 时，每轮只缩小 1 个元素；随机 pivot 让最坏情况以指数小概率出现，但不是确定性保证。
- 重复元素：两路 partition 在全相等数组上退化 `O(n²)`；三路切分把等于区一次跳过，保持期望 `O(n)`。
- 会修改入参、不稳定、需要随机访问，不能用于链表或只能顺序读的流。
- 输出只是「前 k 个在 `target` 左侧」，**不保证有序**；要有序还需排序前 k 个，`O(k log k)`。
- 理论上可用 median-of-medians 做到最坏 `O(n)`，但常数很大；工程多用「随机化 + 内省」，分割次数过多时切换到堆。

**实践与追问**：追问「能用于流式吗」——不能，需要随机访问全部数据；流式只能用大小为 k 的堆。

### 5.4 计数 / 桶排序与解法选型

**结论**：如果元素是整数且值域 `[0, m]` 很小，直接用计数数组统计频次，再从高到低扫，时间 `O(n + m)`、空间 `O(m)`；求「前 k 高频」则先哈希计数，再按频次装桶，时间 `O(n)`。

**机制**：计数法就是「`cnt = new int[maxValue+1]`，遍历 `cnt[x]++`，再从 `maxValue` 往下取 k 个」，对 `[5,1,9,3,9,7]`、`k=3`、`maxValue=9` 得到 `[9,9,7]`。

「前 k 高频」的桶排序版本：先 `Map<Integer,Integer>` 统计频次，再建 `n+1` 个 `List<Integer>` 桶（按频次索引），把每个 key 放进 `bucket[freq]`，最后从 `n` 往下取 k 个。频次最大为 `n`，总时间 `O(n)`。

| 场景 | 推荐 | 时间 | 空间 | 备注 |
| --- | --- | --- | --- | --- |
| k = 1 | 一次扫描 | `O(n)` | `O(1)` | 不需要堆 |
| k 很小（10、100） | 小顶堆 | `O(n log k)` | `O(k)` | 流式、单遍 |
| k 接近 n/2 | 快速选择 | 期望 `O(n)` | `O(1)` | 会改数组，非流式 |
| k = n | 排序 | `O(n log n)` | 视算法 | 堆法反而更差 |
| 值域有限整数 | 计数/桶 | `O(n + m)` | `O(m)` | m 必须可控 |
| 需要有序的前 k | 堆 + 排序 | `O(n log k + k log k)` | `O(k)` | 堆输出后排序 |
| 数据流 / 无法回放 | 小顶堆 | `O(n log k)` | `O(k)` | 唯一实用选择 |
| 分布式超大规模 | 分片 + 局部堆 + 归并 | `O(n log k / p)` | `O(k * p)` | 见 5.5 |

**边界与代价**：值域大（`int` 全范围）时计数数组爆内存；负数需要偏移；浮点数需要量化（有精度损失）；桶排序需要额外 `O(n)` 桶空间。堆法在 `k = n/2` 时不如快速选择；快速选择的 `O(n)` 是期望；计数法在 `m >> n` 时比堆还慢。

**实践与追问**：看到「年龄 0~120」「分数 0~100」优先计数排序；常见折中是「先堆筛出 k 个候选，再对 k 个排序」，保持流式又能输出有序结果，代价 `O(k log k)`。

### 5.5 海量数据 Top K：分片 + 每片堆 + 归并

**结论**：单机顺序扫描一个超大文件时，其实**不需要分片**——一个大小为 k 的堆、`O(k)` 内存就能一遍扫完。分片是为了「数据已经分布在多台机器/多个文件」或「需要按 key 聚合频次」；典型流程是 hash 分片 → 每片局部 Top K → 归并 `m × k` 个候选。

**机制**：

```mermaid
flowchart TB
    D["全量数据（多机 / 多文件）"] --> P["按 hash(key) 分片到 m 个分区"]
    P --> S1["分片 1：size-k 小顶堆"]
    P --> S2["分片 2：size-k 小顶堆"]
    P --> S3["分片 m：size-k 小顶堆"]
    S1 --> M["归并 m×k 个候选<br/>再用 size-k 堆"]
    S2 --> M
    S3 --> M
    M --> O["全局 Top K"]
```

**正确性论证**（面试最容易被追问）：设全局第 k 大的元素为 `x`，落在分片 `s`。全局比 `x` 大的元素最多 `k-1` 个，所以分片 `s` 内比 `x` 大的也最多 `k-1` 个，因此 `x` 一定在分片 `s` 的局部 Top K 里。于是「所有分片局部 Top K 的并集」必然包含全局 Top K。归并阶段最多 `m × k` 个候选，再用大小 k 的堆筛一次。复杂度：扫描 `O(n log k)`，归并 `O(mk log k)`；每片可并行，空间每片 `O(k)`。

**边界与代价**：

- **「Top K 值」和「Top K 高频」不是一回事**。前者按值比较，分片后局部 Top K 再归并即可；后者必须先**按 key 聚合全局频次**（shuffle by key），否则同一个 key 分散在不同分片，频次会被低估。
- **数据倾斜**：按 key 哈希通常均匀，但热 key 仍可能让某个分片过大；可加随机前缀二次打散，聚合时再去前缀。
- **k 很大**：`m × k` 个候选可能放不下内存，需要多轮归并或外部排序。
- **精确 vs 近似**：超大规模且允许误差时，用 Space-Saving / Count-Min Sketch，空间与 `1/ε` 同阶（Count-Min 再乘 `log(1/δ)` 因子），见 [概率数据结构与海量数据处理](probabilistic-and-large-scale-data.md)。
- **单机文件**：100GB 文件 + 8GB 内存，顺序读 + 大小 k 的堆就够了；分片只在「需要并行」或「需要按 key 聚合」时有意义。这是很多八股答案的盲区。

**实践与追问**：MapReduce 形态是「Map 端局部 Top K → Reduce 端归并」；Reduce 只有 1 个且 `m × k` 太大时，用两级归并。追问「为什么不能直接 hash 后每片取 Top K 再拼起来」——对「Top K 值」可以，对「Top K 高频」不行，因为频次没有全局聚合。

---

## 6. 中位数与流式数据

### 6.1 双堆：一个小顶堆 + 一个大顶堆

**结论**：维护两个堆——大顶堆 `lo` 存较小的一半，小顶堆 `hi` 存较大的一半，保持 `lo.size() == hi.size()` 或 `lo.size() == hi.size() + 1`。中位数只取决于两个堆顶：奇数个是 `lo.peek()`，偶数个是两堆顶平均。插入 `O(log n)`，查询 `O(1)`。

**机制**：插入规则是 `lo` 为空或 `x <= lo.peek()` 就放进 `lo`，否则放进 `hi`；然后按 size 平衡，多的一端把堆顶移到另一端。为什么能保持「小半/大半」：`x <= lo.peek()` 说明 `x` 不大于小半最大值，放进 `lo` 不会破坏「`lo` 所有元素 ≤ `hi` 所有元素」；平衡只移动堆顶，仍保持该不变式。

```java
import java.util.Comparator;
import java.util.PriorityQueue;

public class MedianFinder {
    private final PriorityQueue<Integer> lo =
            new PriorityQueue<>(Comparator.reverseOrder()); // 小半，大顶
    private final PriorityQueue<Integer> hi = new PriorityQueue<>(); // 大半，小顶

    public void add(int x) {                       // O(log n)
        if (lo.isEmpty() || x <= lo.peek()) lo.offer(x);
        else hi.offer(x);
        if (lo.size() > hi.size() + 1) hi.offer(lo.poll());
        else if (hi.size() > lo.size()) lo.offer(hi.poll());
    }

    public double median() {                       // O(1)
        if (lo.isEmpty()) throw new IllegalStateException("empty");
        if (lo.size() == hi.size()) return ((long) lo.peek() + hi.peek()) / 2.0;
        return lo.peek();
    }

    public static void main(String[] args) {
        MedianFinder f = new MedianFinder();
        for (int x : new int[]{5, 15, 1, 3}) {
            f.add(x);
            System.out.print(f.median() + " ");    // 5.0 10.0 5.0 4.0
        }
    }
}
```

**边界与代价**：只支持插入和查询，**不支持删除**；偶数个取平均要用 `long`/`double` 防 `int` 溢出；空间 `O(n)`，流无限增长时内存一直涨；求第 90 百分位时把平衡条件改成「`lo` 约为 `0.9n`」即可，但删除会更复杂。

**实践与追问**：追问「数据都在 `[0,100]` 整数」——用 101 个计数桶 + 中位数指针，插入 `O(1)`、查询均摊 `O(1)`、空间 `O(1)`，比双堆更快。

### 6.2 数据流中位数的变体

**结论**：双堆框架可以推广到百分位、滑动窗口、带删除；每增加一种能力，代价是 `O(log n)` 的删除/平衡逻辑或延迟清理。

**机制**：

| 变体 | 做法 | 插入 | 查询 | 删除 |
| --- | --- | --- | --- | --- |
| 无限流中位数 | 双堆按 size 平衡 | `O(log n)` | `O(1)` | 不支持 |
| 第 p 百分位 | `lo` 目标大小为 `p*n` | `O(log n)` | `O(1)` | 不支持 |
| 值域很小的流 | 计数数组 + 中位数指针 | `O(1)` | 均摊 `O(1)` | `O(1)` |
| 滑动窗口中位数 | 双堆 + 延迟删除 / 两个 `TreeMap` | `O(log k)` | `O(log k)` | `O(log k)` |
| 带任意删除的流 | 索引堆 / 顺序统计树 | `O(log n)` | `O(log n)` | `O(log n)` |

**边界与代价**：百分位版本在数据量变化时要重新平衡，`p` 是浮点时目标大小取整容易差一；值域小的版本依赖「值域可控」，值域一大就退化。

**实践与追问**：中位数是 `k = n/2` 的特例，流式用双堆，离线可用快速选择。

### 6.3 滑动窗口中位数：两个堆不够

**结论**：普通双堆不支持删除任意元素，滑动窗口必须处理「删除离开窗口的值」。两条路：① 两个堆 + 延迟删除（哈希表记录待删值，取堆顶前清理）；② 两个 `TreeMap` 当多重集（值 → 计数），增删都是 `O(log k)`。总复杂度都是 `O(n log k)`。

**机制**：`TreeMap` 版本把「小半/大半」各用一个 `TreeMap` 维护，键是值、值是出现次数，`firstKey()` 就是堆顶。核心只有四个动作：

```text
add(x):      x <= lo.firstKey() ? (inc(lo, x), loSize++) : (inc(hi, x), hiSize++)
remove(x):   lo.containsKey(x) ? (dec(lo, x), loSize--) : (dec(hi, x), hiSize--)
rebalance(): 多的一侧把 firstKey() 搬到另一侧，直到 loSize == hiSize 或 loSize == hiSize+1
median():    loSize == hiSize ? (lo.firstKey() + hi.firstKey()) / 2.0 : lo.firstKey()
// inc/dec 用 TreeMap.merge(x, ±1, Integer::sum)，计数为 0 时删除 key
// [1,3,-1,-3,5,3,6,7], k=3 -> 1.0 -1.0 -1.0 3.0 5.0 6.0
```

**边界与代价**：`remove(x)` 假设 `x` 一定在窗口中；如果 `x` 同时出现在 `lo` 和 `hi`，优先从 `lo` 删是合法的，但两侧 size 必须仍正确。用两个堆 + 延迟删除时，`peek` 前必须清理「待删计数 > 0」的堆顶，否则拿到已离开窗口的元素；清理均摊 `O(log k)`，但更易写错。`TreeMap` 每元素一个节点，常数比数组堆大；`k` 很大时堆 + 延迟删除更省内存。JDK 没有顺序统计树，要 `O(log k)` 求第 k 小只能自己写 Fenwick/线段树/Treap。

**实践与追问**：追问「为什么不用一个 `PriorityQueue` 加 `remove`」——`remove(Object)` 是 `O(k)` 线性扫描，窗口滑动 n 次就是 `O(nk)`，退化成暴力。

### 6.4 有序容器对比

**结论**：Java 没有有序多重集；滑动窗口中位数只能在「两个 `TreeMap` 计数」「双堆 + 延迟删除」「顺序统计树」之间选，前两者是标准库可落地的方案。

**机制**：

| 方案 | 插入 | 删除 | 取中位数 | 语言支持 |
| --- | --- | --- | --- | --- |
| 排序数组 | `O(k)` | `O(k)` | `O(1)` | 通用，太慢 |
| 两个堆（无删除） | `O(log k)` | 不支持 | `O(1)` | 通用 |
| 两个堆 + 延迟删除 | `O(log k)` | 均摊 `O(log k)` | `O(1)`（清理后） | 通用，易错 |
| 两个 `TreeMap` 计数 | `O(log k)` | `O(log k)` | `O(log k)` | Java |
| 顺序统计树 / Fenwick | `O(log k)` | `O(log k)` | `O(log k)` | C++ PBDS、手写 |
| 值域计数 + 指针 | `O(1)` | `O(1)` | 均摊 `O(1)` | 值域有限 |

**边界与代价**：`TreeMap.firstKey()` 是 `O(log k)`（虽然实际很快），所以「取中位数」不是严格 `O(1)`；顺序统计树的 `select` 是 `O(log k)`，但实现复杂；值域计数只在值域可控时成立。

**实践与追问**：`k` 较小、实现优先选 `TreeMap`；`k` 很大、内存敏感选双堆 + 延迟删除；需要严格 `O(log k)` 的 `select` 再上顺序统计树。

---

## 7. 堆的工程应用

### 7.1 多路归并与外部排序

**结论**：k 路归并用大小为 k 的堆保存「每路当前最小元素」，每次弹出全局最小、再从同一路补一个，时间 `O(N log k)`；外部排序用它合并多个有序归并段，工业实现常用**败者树**进一步减少比较次数。

**机制**：普通堆每输出一个元素 `poll + offer` 各 `O(log k)`，共 N 个元素，`O(N log k)`；每次下沉约 `2 log k` 次比较。败者树的 k 个叶子保存各路当前值，内部节点保存「败者」，冠军上浮到根；每次只需沿一条路径比较 `log k` 次，比堆少一半。外部排序流程：内存排序生成归并段（run）→ 多路归并 → 输出；**置换选择**（replacement selection）能让平均归并段长度达到内存的约 2 倍，减少归并趟数。

**边界与代价**：k 越大，`log k` 越大，但 I/O 趟数越少；要平衡「内存能放多少路缓冲」与「比较开销」。每路一个读缓冲，内存是硬约束；败者树实现比堆复杂，k 需固定或可重建。

**实践与追问**：追问「为什么外部排序不用快排」——快排需要随机访问整个数据集，磁盘做不到；归并只顺序读写。k 小用堆，k 大用败者树。

### 7.2 Dijkstra / Prim：优先队列的标准舞台

**结论**：Dijkstra 用优先队列每次取「当前距离最小的未确定节点」，二叉堆 + 惰性删除是 `O((V+E) log V)`；Prim 求最小生成树同理，`O(E log V)`。理论上斐波那契堆能把 Dijkstra 降到 `O(E + V log V)`，但工程上二叉堆/四叉堆通常更快。

**机制**：`PriorityQueue` 不支持 `decrease-key`，标准写法是**惰性删除**：每次松弛成功就插入 `(newDist, v)`，堆里可能有同一节点的多个旧条目；弹出时若 `d > dist[u]` 就跳过。

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

static int[] dijkstra(List<List<int[]>> g, int s) {   // O((V+E) log V)
    int n = g.size();
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[s] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(e -> e[0]));
    pq.offer(new int[]{0, s});
    while (!pq.isEmpty()) {
        int[] e = pq.poll();
        int d = e[0], u = e[1];
        if (d > dist[u]) continue;              // 过期条目，跳过
        for (int[] edge : g.get(u)) {
            int v = edge[0], w = edge[1];
            if (d + w < dist[v]) {
                dist[v] = d + w;
                pq.offer(new int[]{dist[v], v});
            }
        }
    }
    return dist;
}
```

以边 `0-1(4), 0-2(1), 2-1(2), 1-3(1), 2-3(5), 3-4(3)` 为例，从 0 出发输出 `[0, 3, 1, 4, 7]`。

**边界与代价**：惰性删除让堆里最多 `O(E)` 个条目，空间 `O(V+E)`，稠密图比索引堆费内存；负权边不成立，要用 Bellman-Ford/SPFA；`int` 距离相加可能溢出，长距离用 `long`，`Integer.MAX_VALUE + w` 会变负数；索引堆支持真正 `decrease-key`，堆大小 `O(V)`，但 Java 标准库没有；四叉堆（d=4）在 Dijkstra 中常更快。图算法系统梳理见 [图算法](graph-algorithms.md)。

**实践与追问**：追问「为什么不用 `TreeSet`」——`TreeSet` 要求元素唯一，距离更新要先删除旧条目，虽然 `O(log V)` 但要先找到；惰性堆更简单。

### 7.3 定时器与延时任务：最小堆的经典用法

**结论**：定时器需要「按到期时间取最早任务」，最小堆 `peek` 是 `O(1)`、插入/取消 `O(log n)`，天然匹配。JDK 的 `java.util.Timer` 与 `ScheduledThreadPoolExecutor` 内部都是数组堆；更高吞吐场景用时间轮把 `O(log n)` 降到 `O(1)`。

**机制**：

| 实现 | 结构 | 插入 | 取最早 | 取消 | 备注 |
| --- | --- | --- | --- | --- | --- |
| `java.util.Timer` | `TaskQueue`，1-based 数组堆，初始 128，翻倍扩容 | `O(log n)` | `O(1)` | `O(n)` 线性查找 | 单线程，任务异常会终止整个 Timer |
| `ScheduledThreadPoolExecutor` | `DelayedWorkQueue`，0-based 数组堆 | `O(log n)` | `O(1)` | `O(log n)`（`heapIndex`） | 线程池执行，取消不用线性扫描 |
| Netty `HashedWheelTimer` | 时间轮 + 桶链表 | `O(1)` | 均摊 `O(1)` | `O(1)` | 精度取决于 tick，空推进有开销 |

JDK 21 的 `Timer$TaskQueue` 明确用 1-based 数组：`queue[1]` 是最早任务，子节点 `2i`、`2i+1`，`fixUp/fixDown` 维护堆序；`ScheduledThreadPoolExecutor$DelayedWorkQueue` 用 0-based，并在 `siftUp/siftDown` 里调用 `setIndex` 维护任务的 `heapIndex`，从而 `O(log n)` 取消。

**边界与代价**：堆定时器每次插入/取消 `O(log n)`，任务百万级时 `log n ≈ 20` 仍有开销；时间轮降到 `O(1)`，但要预分配轮子、处理同 tick 多任务链表，精度受 tick 限制。`Timer` 单线程，一个任务抛异常会杀死整个定时器；生产用 `ScheduledThreadPoolExecutor`。系统时间回拨会影响绝对时间定时器，STPE 用 `nanoTime` 相对时间缓解。大量取消（每个请求注册超时）会让堆膨胀，索引堆/时间轮更合适；限流器的令牌补充、滑动窗口清理也常需要这类定时机制，见 [限流、熔断与降级](../distributed-systems/rate-limiting-and-circuit-breaking.md)。

**实践与追问**：追问「为什么不用排序链表」——插入 `O(n)` 找位置；「为什么不用红黑树」——堆 `peek` 是 `O(1)`、实现更简单、常数更小，定时器只需要最小值，不需要有序遍历。

### 7.4 任务调度、top-N 监控与合并 K 个链表

**结论**：调度器用优先队列按「优先级/截止时间」出队，必须加「序列号」做稳定 tie-break，并考虑老化（aging）防止低优先级饿死；top-N 监控用大小为 N 的堆维护每个维度的前 N 名；合并 k 个有序链表是小顶堆最直接的练习题。

**机制**：

- 调度：比较器写成 `(priority, seq)` 字典序，`seq` 是提交顺序，保证相同优先级 FIFO；老化：等待超过阈值就提升优先级，否则低优先级可能永远排不上。取消任务时 `PriorityQueue#remove(Object)` 是 `O(n)`，调度器通常自己维护 `id → 堆下标` 的索引（8.4），或在任务对象里存 `heapIndex`。
- top-N：每个指标/维度一个大小 N 的小顶堆，滚动窗口结束时输出；维度基数很大（按 userId）时内存爆炸，改用 Space-Saving/Count-Min Sketch 近似。
- 合并链表：把 k 个头节点放进小顶堆，每次弹出最小节点接到结果尾部，再把该节点的 `next` 入堆；时间 `O(N log k)`，空间 `O(k)`。`lists` 为空或全为 `null` 返回 `null`；`k=0` 时用 `Math.max(1, lists.length)` 避免 `new PriorityQueue<>(0)` 抛异常。

**边界与代价**：优先级队列只负责「选出下一个」，不负责「抢占正在运行的任务」；top-N 的 N 越大内存越大，每个维度都要独立堆。

**实践与追问**：追问「不用堆怎么合并」——两两归并（分治）也是 `O(N log k)`，常数更小但需要 `O(log k)` 栈；堆法更适合流式/动态追加。

### 7.5 应用速查

**结论**：Top K/热搜榜（`O(n log k)`，流式）、任务调度（每次取最高优先级）、Dijkstra/Prim/A*（每次取最小距离）、定时器/延时任务（每次取最早到期）、多路归并/外部排序（每次取 k 路最小）、流式中位数（双堆）、top-N 监控（每维度保留 N 个）、事件模拟（按时间顺序处理）——共同点是「动态集合 + 反复取极值」。

**边界与追问**：表中「堆」默认数组二叉堆；涉及合并、`decrease-key`、按 id 删除时，要看第 8 章。被问「项目里哪里用了堆」，最稳的回答是「定时任务/超时控制」或「Top K 统计」，并说清为什么不用排序、不用红黑树。

---

## 8. 其他堆：d 叉堆、斐波那契堆、可并堆与索引堆

**结论**：数组二叉堆在通用工程里几乎总是赢：实现简单、内存紧凑、缓存友好、常数小。只有「合并」「按 id 改优先级」成为瓶颈时，才值得付出可并堆/索引堆的复杂度；斐波那契堆则是理论上的 Dijkstra 最优解，工程常数很差。

**机制**：

| 堆 | `merge` | `insert` | `delete-min` | `decrease-key` | 特点 |
| --- | --- | --- | --- | --- | --- |
| 二叉堆（数组） | `O(n)` | `O(log n)` | `O(log n)` | 不支持 | 最简单、最快 |
| d 叉堆 | `O(n)` | `O(log_d n)` | `O(d log_d n)` | `O(log_d n)` | 层数更少，d=4 常见 |
| 左偏树 | `O(log n)` 最坏 | `O(log n)` | `O(log n)` | `O(log n)` | 存 `npl`，递归合并 |
| 斜堆 | 摊还 `O(log n)` | 摊还 `O(log n)` | 摊还 `O(log n)` | 摊还 `O(log n)` | 不存平衡信息，交换孩子 |
| 配对堆 | `O(1)` | `O(1)` | 摊还 `O(log n)` | 摊还 `O(log n)` | 儿子链表 + 两趟合并 |
| 斐波那契堆 | `O(1)` | `O(1)` 摊还 | `O(log n)` 摊还 | `O(1)` 摊还 | 理论最优，常数大 |
| 索引堆 | `O(n)` | `O(log n)` | `O(log n)` | `O(log n)` | 支持按 id 修改/删除 |

- **d 叉堆**：父亲 `(i-1)/d`，第 j 个孩子 `d*i+1+j`。树高 `log_d n`，插入只需每层 1 次比较（更快），删除堆顶要在这 d 个孩子里找最小（`d log_d n`，更慢）。d=4 在 Dijkstra 中常更快，因为层数少、4 个 `int` 孩子正好落在一条缓存行附近。
- **斐波那契堆**：一组堆序树组成的森林，用循环双向链表串起来；`decrease-key` 把节点剪到根链表，必要时级联剪切；`delete-min` 按度数合并根链表。摊还 `O(1)` 的 `insert/decrease-key` 让 Dijkstra 达到 `O(E + V log V)`，但每节点多个指针、内存大、cache miss 多。
- **配对堆/左偏树/斜堆**：可并堆，适合频繁合并两个优先队列（合并多个有序任务队列、Melding 多个 Dijkstra 子问题）。配对堆实现最简，`merge O(1)`；左偏树用「零路径长度」保证 `merge O(log n)` 最坏；斜堆不存平衡信息，靠摊还。
- **索引堆**：维护 `id → 堆下标` 与 `堆下标 → id` 两个映射，`swap` 时同步更新 `pos`，于是 `changePriority(id)`、`remove(id)` 都是 `O(log n)`。JDK 的 `ScheduledThreadPoolExecutor$DelayedWorkQueue` 是「半索引堆」：任务自带 `heapIndex`，`siftUp/siftDown` 通过 `setIndex` 维护，从而 `O(log n)` 取消。

**边界与代价**：可并堆的节点都是对象/指针，内存与常数比数组堆差；`merge` 的优势只有在「真的频繁合并」时才抵消这些成本；Java 标准库没有可并堆和索引堆。索引堆多维护一个 `pos` 数组，内存翻倍，且 `remove` 的「先下沉再上浮」容易写错。斐波那契堆在真实图规模下常输给二叉堆/四叉堆。更系统的结构演进见 [高级数据结构](advanced-data-structures.md)。

**实践与追问**：追问「`PriorityQueue` 能不能直接改元素优先级」——不能，改了字段堆不会重排，也没有 `pos` 映射，只能 `remove` 后重新 `offer`，而 `remove` 是 `O(n)`；这就是索引堆的刚需场景。追问「为什么 Java 不提供斐波那契堆」——标准库优先通用性、可维护性和实际常数，二叉堆在绝大多数场景足够。

---

## 9. 边界与翻车清单

### 9.1 k 的边界：0、负数、大于 n

**结论**：`k <= 0` 返回空；`k > n` 返回全部；`k < 1` 对「第 k 大」抛异常；用 `PriorityQueue` 时容量不能为 0，必须先处理 `k=0`。

**机制**：`new PriorityQueue<>(0)` 抛 `IllegalArgumentException`（构造器要求 `initialCapacity >= 1`）。所以 Top K 里 `int cap = Math.min(k, n)` 在 `k=0` 时是 0，必须先 `if (k <= 0) return new int[0];`。`k > n` 时 `Math.min` 把容量压到 n，堆自然只装 n 个元素，返回全部。

**边界与代价**：不同 API 对 `k` 越界的约定不同：LeetCode 通常保证 `1 <= k <= n`；生产代码应显式校验并给出明确异常，不要依赖数组越界。空数组 + `k=0`、空数组 + `k=1` 都要测。

**实践与追问**：写完 Top K 先跑四个用例：空数组、单元素、`k=0`、`k=n+1`。

### 9.2 比较器不满足传递性：堆会静默损坏

**结论**：比较器必须满足全序（自反、反对称、传递）。违反时 `PriorityQueue` **不会抛异常**，而是基于错误比较移动元素，导致 `poll` 结果不再是极值；这类 bug 极难排查。

**机制**：`siftUp/siftDown` 只做局部比较，没有全局校验；一旦比较器给出矛盾结果（`a < b`、`b < c` 但 `a > c`），元素可能被放到错误分支。常见来源：`(a,b) -> a-b` / `b-a` 的整数溢出；比较字段入堆后被修改；`double` 强转 `int` 比较；多字段比较漏字段；比较器依赖外部可变状态（当前时间、随机数）。

**边界与代价**：`Arrays.sort(Object[])` 的 TimSort 检测到违约时可能抛 `IllegalArgumentException: Comparison method violates its general contract!`，`PriorityQueue` 不做这个检测；所以「排序能过、堆却错」是存在的。

**实践与追问**：优先用 `Comparator.comparingInt(...).thenComparing(...)`，避免手写减法；多字段用 `thenComparing` 链式组合，天然满足传递性。

### 9.3 堆里存可变对象：改了字段就「失联」

**结论**：元素入堆后，如果修改了参与比较的字段，堆不会自动重排，元素会停在错误位置；`poll` 可能返回非极值，`remove` 也可能找不到。要么用不可变对象，要么先删除再插入，要么用索引堆。

**机制**：堆只存引用/值，不存「优先级快照」；`siftUp/siftDown` 只在插入/删除时运行。修改字段后父子关系可能被破坏，但没有任何机制触发修复。`PriorityQueue#remove(Object)` 用 `equals` 而不是比较器；如果 `equals` 基于可变字段，修改后连删除都可能失败。

**边界与代价**：用 `record` 或不可变类最安全；必须可变时，约定「先 `remove` 旧对象，再改字段，再 `offer`」，并接受 `remove` 的 `O(n)`。调度器里的任务对象如果会更新「下次执行时间」，用索引堆或「删除 + 重新插入」，不要直接改字段。`TreeMap` 同样怕可变 key，通用原则是「入容器的 key 必须不可变」。

### 9.4 「第 k 大」与「前 k 大」的口径差

**结论**：「第 k 大」是一个值，「前 k 大」是一个集合；重复元素是否计入、是否去重、输出是否有序，都会改变答案。`[5,5,3]`、`k=2` 时：第 2 大是 `5`，前 2 大是 `{5,5}`，去重后的第 2 大是 `3`。

**机制**：

| 问法 | 答案 | 解法 |
| --- | --- | --- |
| 第 k 大（重复计入） | `[5,5,3]`、k=2 → `5` | 小顶堆 `peek` / 快速选择 |
| 前 k 大（重复计入） | `{5,5}` | 小顶堆全部弹出 |
| 第 k 大（去重） | `3` | 先去重再选 |
| 前 k 大（去重） | `{5,3}` | `Set` + 堆 |
| 第 k 高频 | 按频次排序后的第 k 个 key | 哈希计数 + 堆/桶 |

**边界与代价**：如果题目说「前 k 个高频元素」，返回的是 key 列表，顺序通常要求按频次降序；频次相同怎么办（按 key 升序？任意？）也要确认。LeetCode 347 允许任意顺序，生产接口往往要求稳定排序。

**实践与追问**：面试用一句话锁定口径：「重复元素按出现次数计入，输出不要求有序，可以吗？」确认后再写代码。

### 9.5 并发下的锁竞争

**结论**：`PriorityQueue` 非线程安全，并发读写会出现丢失更新、`size` 错乱甚至堆结构破坏；`PriorityBlockingQueue` 用单锁保证安全，但生产者和消费者串行化，高吞吐时成为瓶颈。

**机制**：`PriorityQueue` 的 `offer` 是「读 size → 可能 grow → siftUp → 写 size」多步操作，没有原子性；两个线程同时 `offer` 可能覆盖同一槽位。`PriorityBlockingQueue` 用一把 `ReentrantLock` 包住 `offer/take`，`take` 在空队列时 `notEmpty.await()`；扩容的数组分配在 `allocationSpinLock` 下部分移出主锁，但拷贝仍在锁内。

**边界与代价**：单锁意味着 `offer` 与 `take` 不能并行，队列越长竞争越激烈；`grow` 的 `O(n)` 拷贝在锁内，会造成延迟毛刺。替代方案：每线程本地堆 + 定期归并、分段堆（striped heap）、时间轮（定时任务）、JCTools 无锁队列（若不需要优先级）。追问「`PriorityBlockingQueue` 为什么无界」——`offer` 不阻塞，容量只受内存限制；避免生产者阻塞，但消费跟不上时会 OOM。需要背压时在外面加信号量或改用有界队列 + 拒绝策略。

**实践与追问**：并发场景优先用 `PriorityBlockingQueue` 保证正确性，再用压测确认锁竞争是否可接受；不要自己用 `synchronized` 包 `PriorityQueue` 后忘记包住迭代。

---

## 高频追问集

**Q1：建堆为什么是 O(n)，而不是 O(n log n)？**
大部分节点在底层、下沉距离短。按高度分组，高度 h 的节点最多 `n/2^(h+1)` 个、每个最多下沉 h 层，总代价 `Σ h·n/2^(h+1) < n`（每层 2 次比较则上界 `2n`），求和收敛到常数。逐个插入才是每次 `O(log n)`，最坏 `O(n log n)`。

**Q2：大顶堆和小顶堆怎么选？Top K 为什么用小顶堆？**
看你要先拿最大值还是最小值。求「最大 k 个」要快速淘汰当前候选里最小的，所以用小顶堆，堆顶就是淘汰边界；求「最小 k 个」用大顶堆。

**Q3：`(a, b) -> b - a` 有什么问题？**
整数减法溢出会破坏比较器全序。例如 `0 - Integer.MIN_VALUE` 溢出为负数，导致 `Integer.MIN_VALUE` 被排到最后。用 `Integer.compare(b, a)` 或 `Comparator.reverseOrder()`。

**Q4：堆排序既然 `O(n log n)` 原地，为什么不用它做默认排序？**
实际常数差：比较次数约 `2n log n`（快排平均约 `1.39n log n`），`siftDown` 下标跳跃导致缓存不友好、分支预测差、远距离交换多；对近乎有序的输入也没有自适应性。它的价值在「最坏确定 + `O(1)` 空间」，常作内省排序兜底。

**Q5：堆排序稳定吗？举个例子。**
不稳定。`[3a, 3b, 1]` 建大顶堆后，堆顶 `3a` 与堆尾 `1` 交换、再下沉，最终得到 `[1, 3b, 3a]`，`3b` 跑到了 `3a` 前面。

**Q6：Top K 的堆法和快速选择怎么选？**
k 远小于 n、流式、不能改输入 → 小顶堆 `O(n log k)`；k 接近 n/2、数据在内存、可修改 → 快速选择期望 `O(n)`；k=n → 直接排序；值域有限 → 计数/桶。

**Q7：海量数据 Top K 一定要分片吗？**
不一定。单机顺序扫一个文件，一个大小 k 的堆、`O(k)` 内存就够。分片是为了多机并行、数据已分散、或需要按 key 聚合频次（Top K 高频）。分片后每片局部 Top K，再归并 `m×k` 个候选；正确性依赖「全局第 k 大一定在其所在片的局部 Top K 里」。

**Q8：数据流中位数怎么维护？滑动窗口为什么不能直接用两个堆？**
两个堆：大顶堆存小半、小顶堆存大半，保持 `lo.size == hi.size` 或 `lo.size == hi.size+1`；插入 `O(log n)`，中位数 `O(1)`。滑动窗口要删除离开窗口的值，堆不支持删除任意元素；要么用两个 `TreeMap` 计数当多重集（`O(log k)` 增删），要么用两个堆 + 延迟删除（哈希表记录待删值，取堆顶前清理）。

**Q9：Dijkstra 为什么用优先队列？惰性删除是什么？**
每次要取当前距离最小的未确定节点，正是小顶堆的 `peek`。`PriorityQueue` 不支持 `decrease-key`，松弛成功时直接插入新条目，堆里可能有旧条目；弹出时若 `d > dist[u]` 就跳过，这叫惰性删除。复杂度 `O((V+E) log V)`，空间 `O(V+E)`。

**Q10：定时器为什么用最小堆而不是排序链表/红黑树？**
只需要最早到期的任务，堆 `peek` 是 `O(1)`、插入 `O(log n)`、实现简单；排序链表插入 `O(n)`，红黑树虽然 `O(log n)` 但常数大且不需要有序遍历。大量任务/取消时改用时间轮或索引堆。

**Q11：斐波那契堆理论更优，为什么工程里少见？什么时候需要索引堆？**
`decrease-key` 摊还 `O(1)` 让 Dijkstra 达到 `O(E + V log V)`，但每节点多个指针、内存大、缓存不友好、常数大；真实规模下常输给二叉堆/四叉堆。需要「按 id 修改优先级」或「按 id 删除」时用索引堆，比如调度器取消任务、Dijkstra 真正做 `decrease-key`；JDK 的 `ScheduledThreadPoolExecutor` 用任务自带的 `heapIndex` 实现 `O(log n)` 取消。

**Q12：堆里存的对象改了比较字段会怎样？`k=0`、`k>n` 怎么处理？并发呢？**
改了字段堆不会自动重排，`poll` 可能返回非极值；用不可变对象，或「删除 + 修改 + 重新插入」，或索引堆。`k<=0` 返回空；`k>n` 返回全部；`k<1` 对「第 k 大」抛异常；`PriorityQueue` 容量不能为 0，所以 `k=0` 必须提前返回。并发下 `PriorityQueue` 会覆盖槽位、`size` 错乱，用 `PriorityBlockingQueue`（单锁）保证正确性，高并发再用本地堆 + 归并或时间轮。

---

## 参考资料

- OpenJDK 21 源码 `java.base/java/util/PriorityQueue.java`：`offer`、`poll`、`siftUpComparable`、`siftDownComparable`、`heapify`、`grow`、`removeAt`、构造器分派。
- OpenJDK 21 源码 `java.base/jdk/internal/util/ArraysSupport.java#newLength`：扩容的 `minGrowth/prefGrowth` 语义。
- OpenJDK 21 源码 `java.base/java/util/concurrent/PriorityBlockingQueue.java`：`ReentrantLock`、`notEmpty`、`tryGrow`、`take`。
- OpenJDK 21 源码 `java.base/java/util/Timer.java`：内部 `TaskQueue` 的 1-based 数组堆与 `fixUp/fixDown`。
- OpenJDK 21 源码 `java.base/java/util/concurrent/ScheduledThreadPoolExecutor.java`：`DelayedWorkQueue#siftUp/siftDown`、`ScheduledFutureTask#heapIndex`、`grow`。
- Thomas H. Cormen 等，《算法导论》（第 3 版）：第 6 章堆排序、第 8 章线性时间排序、第 9 章中位数与顺序统计量。
- R. W. Floyd, *Algorithm 245: Treesort*, Communications of the ACM, 1964：自底向上建堆 `O(n)` 的经典出处；J. W. J. Williams, *Algorithm 232: Heapsort*, Communications of the ACM, 1964：堆排序原始论文。
- M. L. Fredman, R. E. Tarjan, *Fibonacci Heaps and Their Uses in Improved Network Optimization Algorithms*, JACM, 1987。
- M. L. Fredman, R. Sedgewick, D. D. Sleator, R. E. Tarjan, *The Pairing Heap: A New Form of Self-Adjusting Heap*, Algorithmica, 1986。
- D. E. Knuth, *The Art of Computer Programming, Vol. 3*：外部排序、置换选择与多路归并。
- A. Metwally, D. Agrawal, A. El Abbadi, *Efficient Computation of Frequent and Top-k Elements in Data Streams*, ICDT, 2005：Space-Saving 算法。

---

## 附：一页速记

| 操作 / 结论 | 复杂度 / 要点 |
| --- | --- |
| 取堆顶 / 插入 / 删除堆顶 | `O(1)` / `O(log n)` / `O(log n)` |
| 建堆（自底向上 heapify） | `O(n)`，比较次数上界约 `2n`；逐个插入最坏 `O(n log n)`、随机输入期望 `O(n)` |
| 堆排序 | `O(n log n)`，原地 `O(1)`，不稳定 |
| 查找 / 删除任意元素、合并两个二叉堆 | `O(n)` |
| Top K（小顶堆） | `O(n log k)`，`O(k)` 空间，流式 |
| Top K（快速选择） | 期望 `O(n)`，最坏 `O(n²)`，会改数组 |
| 数据流中位数（双堆） | 插入 `O(log n)`，查询 `O(1)` |
| `PriorityQueue` 默认 | 小顶堆、容量 11、不允许 `null`、非线程安全、迭代器无序 |
| `PriorityQueue` 扩容 | `<64` 约翻倍（`2n+2`），否则 1.5 倍 |
| 大顶堆写法 | `Comparator.reverseOrder()` 或 `Integer.compare(b, a)` |

五句话记住这篇：

1. **堆 = 完全二叉树 + 父子偏序**，数组下标 `(i-1)/2`、`2i+1`、`2i+2` 把指针省掉。
2. **建堆 `O(n)`** 是因为一半节点是叶子、代价按 `h/2^(h+1)` 指数衰减；逐个插入才是 `O(n log n)`。
3. **求最大 k 个用小顶堆**，堆顶是淘汰边界；`O(n log k)` 且流式，k 接近 n 时换快速选择。
4. **海量数据 Top K**：单机顺序扫不需要分片；分布式才「分片 + 每片堆 + 归并」，Top K 高频还要先按 key 聚合。
5. **堆的坑**：比较器溢出/不传递、元素可变、`remove` 是 `O(n)`、迭代器无序、`k=0` 时容量不能为 0。
