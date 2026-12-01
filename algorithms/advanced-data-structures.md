# 进阶数据结构：树状数组、线段树、LRU/LFU 与无锁结构

> 一句话概括：哈希表、堆、平衡树解决的是「点查、极值、有序」，而工程里真正难的是另外三类问题——**区间怎么聚合、动态排名怎么维护、缓存该淘汰谁**；树状数组和线段树用 `O(log n)` 换区间能力，LRU/LFU 用「哈希 + 链表」换 `O(1)` 淘汰，无锁结构用 CAS 换掉阻塞，但三者都有明确的适用边界，用错比不用更贵。

预计阅读时间：大约 90 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

版本基线：JDK 21 基线（JDK 25 为当前最新 LTS），示例代码使用 Java 21 编译验证；并发算法口径以原始论文为准，源码锚点对照 OpenJDK 21.0.6。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 | 1、2.1~2.3、5.1~5.3、8.1 | 区间查询为什么要额外结构，能手写 LRU |
| 中级 / 日常开发 | 2、3、5、6、7.1~7.3、8 | BIT/线段树模板、LRU/LFU 的四个动作、CAS 用法 |
| 高级 / 准备面试 | 2.4~2.7、3.3~3.6、5.5~5.6、7.4~7.7、9 | 懒标记时机、双 BIT 推导、W-TinyLFU、无锁代价 |
| 资深 / 做选型 | 1.2、4、7.7、8、10 | 什么时候不该自研，库与中间件怎么选 |

目录：

1. 三类需求与选型：基础结构缺什么
2. 树状数组：只做前缀和的极致精简
3. 线段树：能打懒标记的区间工具
4. 跳表：工程界的有序表
5. LRU：哈希 + 双向链表的标准答案
6. LFU：频次桶、老化与 TinyLFU
7. 并发数据结构：从 CAS 到无锁队列
8. 设计题模式：六道高频题
9. 边界与翻车清单
10. 选型结论：面试够用的三档
11. 高频追问集
12. 参考资料

---

## 1. 三类需求与选型：基础结构缺什么

### 1.1 三类需求，三种「基础结构做不到」

**结论**：面试里的进阶结构题九成可归为三类：**区间聚合**（多次查询一段连续区间的和/最值）、**动态排名**（边插入删除边问第 k 小）、**缓存淘汰**（容量满了淘汰谁）。它们的敌人不是「查找慢」，而是「更新会破坏已有的顺序或聚合结果」。

| 需求 | 典型问题 | 核心操作 | 基础结构为什么不够 |
| --- | --- | --- | --- |
| 区间聚合 | 区间和、区间加后求和、矩形求和 | 区间查询 + 单点/区间更新 | 前缀和查询 `O(1)` 但更新 `O(n)`；数组反之 |
| 动态排名 | 流式第 k 小、排行榜名次 | 插入/删除 + 按序定位 | 排序数组插入 `O(n)`；哈希无序；堆只看堆顶 |
| 缓存淘汰 | LRU、LFU、TTL 缓存 | 命中、写入、按策略淘汰 | 哈希不知道谁最旧；链表查找 `O(n)`；堆不能 `O(1)` 调任意元素 |

**边界与代价**：不是所有区间问题都值得上树。**静态无更新**用前缀和（`O(n)` 预处理、`O(1)` 查询）；**只有前缀查询**的求和，BIT 足够；**区间最值但只增不减**，BIT 也能改造；只有「区间修改 + 任意区间查询 + 任意合并」同时出现，才轮到线段树。

**实践与追问**：面试官问「区间查询怎么做」，先反问三件事：**有没有更新、更新是单点还是区间、查询可不可减**。这三问决定答案是前缀和、BIT 还是线段树，也决定复杂度能不能达标。

### 1.2 需求 → 结构 → 复杂度

**结论**：下面这张表是本文的「选型总纲」，后面每一节都是它的展开；基础结构的缺口可以概括为「数组赢连续内存、哈希赢点查、堆赢极值、平衡树赢有序，但没有一个同时赢在区间 + 更新」。

| 需求 | 首选结构 | 单次复杂度 | 备注 |
| --- | --- | --- | --- |
| 静态区间和 | 前缀和 | 预处理 `O(n)`、查询 `O(1)` | 不能更新 |
| 单点更新 + 区间和 | 树状数组 | `O(log n)` | 常数最小、代码最短 |
| 区间加 + 单点查 | 差分 + 树状数组 | `O(log n)` | 本质是差分数组的 BIT |
| 区间加 + 区间和 | 双树状数组 | `O(log n)` | 两个 BIT，公式见 2.5 |
| 区间加 + 区间最值 | 线段树 + 懒标记 | `O(log n)` | 最值不可减，BIT 不行 |
| 区间赋值 + 区间查询 | 线段树 + 赋值标记 | `O(log n)` | 标记要区分「有/无」 |
| 二维矩形求和 | 二维 BIT / 二维线段树 | `O(log² n)` | 空间 `O(nm)`，稀疏要离散化 |
| 动态第 k 小 | 值域 BIT + 二分 / 平衡树 | `O(log² n)` / `O(log n)` | 值域大时先离散化 |
| 有序插入、范围扫描、排名 | 跳表 / 平衡树 | 期望 `O(log n)` | Redis zset、`ConcurrentSkipListMap` |
| 按访问顺序淘汰 | 哈希 + 双向链表 | `O(1)` | LRU |
| 按访问频次淘汰 | 频次桶 / 堆 | `O(1)` / `O(log n)` | LFU；工程常用近似 |

**边界与代价**：`O(log n)` 不是免费的。BIT 的常数是「几次数组访问 + 位运算」，线段树是「递归 + 多次访问 + 懒标记」，同样 `O(log n)`，BIT 的常数通常明显更小（常见实测是数倍差距，随实现与数据而异）；跳表常数比平衡树略大，但并发读更好。先看操作分布，再看常数和内存。

**实践与追问**：最容易被追问的是「为什么区间最值不能用 BIT」。答案在 2.7：BIT 的区间查询靠「前缀相减」，要求运算有逆元；`max` 没有逆元，只能做「只增不减的前缀最值」。

---

## 2. 树状数组：只做前缀和的极致精简

### 2.1 从「前缀和数组」的瓶颈说起

**结论**：前缀和把区间查询压到 `O(1)`，代价是**单点更新要重建后缀**，`O(n)`。树状数组（Binary Indexed Tree，BIT，也叫 Fenwick Tree）把前缀和拆成 `O(log n)` 个块，让查询和更新都变成 `O(log n)`，代码只要十来行。

**机制**：`pre[i] = a[1] + … + a[i]`，改 `a[3]` 要改 `pre[3..n]`，查询 `[l, r]` 是 `pre[r] - pre[l-1]`。BIT 不再存完整前缀，而是让下标 `i` 只管一段长度为 `lowbit(i)` 的区间：`tree[i]` 管 `a[i - lowbit(i) + 1 .. i]`，长度正好是 `lowbit(i)`，于是任意前缀都能拆成不超过 `log₂x` 个不相交的块。以 `a = [1..8]` 为例，`tree` 为 `[1,3,3,10,5,11,7,36]`，其中 `tree[4]=a[1..4]`、`tree[8]=a[1..8]`。

**边界与代价**：BIT 内存是 `n+1`，比线段树 `4n` 省得多，常数也小；但它只擅长「前缀可加」的问题：求和、异或、计数可以，`max/min` 不行（2.7）。

### 2.2 lowbit：`i & -i` 取出了什么

**结论**：`lowbit(i) = i & -i` 取出 `i` 二进制中**最低位的 1** 对应的值。`i + lowbit(i)` 是「下一个管着我的块」，`i - lowbit(i)` 是「前缀拆分的下一块」。

**机制**：以 8 位补码为例，`i = 12 = 0000 1100`：

```
 i  = 0000 1100
-i  = 1111 0100      （取反加一）
&   = 0000 0100 = 4
```

设最低位 1 在第 `k` 位，低 `k` 位全是 0；取反后低 `k` 位全 1，加 1 一路进位到第 `k` 位并把它变回 1，更高位全部取反。按位与后，高于 `k` 的位互补为 0，低于 `k` 的位一个是 0，只剩第 `k` 位的 1，所以 `i & -i = 2^k`。

**边界与代价**：`lowbit(0)=0`。`for (; i > 0; i -= i & -i)` 在 `i=0` 时安全退出，但 `i += lowbit(i)` 且 `i=0` 会原地死循环——这就是 BIT **下标必须从 1 开始**的根本原因。

**实践与追问**：`i & (i-1)` 把最低位的 1 清掉，与 `i - (i & -i)` 等价；Java 负数用补码，所以位运算结果一致。`Integer.MIN_VALUE` 取负仍是自身，但 BIT 的 `n` 到不了那个量级。

### 2.3 查询、更新与区间和

**结论**：**前缀查询**从 `i` 开始不断 `i -= lowbit(i)`，累加沿途的 `tree[i]`；**单点更新**从 `i` 开始不断 `i += lowbit(i)`，把增量加到所有管着 `i` 的块。两条路径都最多 `O(log n)` 步，因为每步至少消掉/进一位一个二进制 1。区间和再用 `prefix(r) - prefix(l-1)`。

**机制**：查询 `[1..7]`：`7(111) → 6(110) → 4(100) → 0`，累加 `tree[7] + tree[6] + tree[4]`，正好覆盖 `a[7]`、`a[5..6]`、`a[1..4]`。更新 `a[3]`：`3(011) → 4(100) → 8(1000)`，改 `tree[3]`、`tree[4]`、`tree[8]`，正好是所有包含 `a[3]` 的块。

```java
// 树状数组：建树 O(n)，单点加/前缀和/区间和 O(log n)
public class Fenwick {
    private final int n;
    private final long[] tree;

    public Fenwick(long[] arr) {                    // O(n) 建树：把每个块推给父块
        n = arr.length;
        tree = new long[n + 1];
        for (int i = 1; i <= n; i++) tree[i] = arr[i - 1];
        for (int i = 1; i <= n; i++) {
            int j = i + (i & -i);
            if (j <= n) tree[j] += tree[i];
        }
    }

    public void add(int i, long v) { for (; i <= n; i += i & -i) tree[i] += v; }
    public long prefix(int i) {
        long s = 0;
        for (; i > 0; i -= i & -i) s += tree[i];
        return s;
    }
    public long range(int l, int r) { return prefix(r) - prefix(l - 1); }
}
```

**边界与代价**：建树也可以 `O(n log n)` 逐个 `add`，但上面的递推是 `O(n)`；运行期可以丢掉原数组。求和必须用 `long`，否则 `n` 大、值大时 `int` 溢出。`l=1` 时 `prefix(0)` 返回 0；`l>r` 返回 0。

**实践与追问**：被问「为什么更新是 `i += lowbit(i)`」，答「`tree[j]` 管 `[j-lowbit(j)+1, j]`；若 `j` 管着 `i`，`j` 必须是 `i` 加某个 2 的幂，最小的就是 `i+lowbit(i)`，继续往上同理」。能用管辖区间解释，比背代码加分。

### 2.4 差分：区间加、单点查

**结论**：把原数组换成**差分数组** `d[i] = a[i] - a[i-1]`，区间加 `[l, r] += v` 就变成 `d[l] += v`、`d[r+1] -= v` 两个单点更新；`a[i]` 就是 `d[1..i]` 的前缀和。用 BIT 维护 `d`，区间加和单点查都 `O(log n)`。

**机制**：`a = [1,2,3,4,5]`，`d = [1,1,1,1,1,0]`；`[2,4] += 10` 后 `d = [1,11,1,1,1,-10]`，前缀和还原出 `[1,12,13,14,5]`。BIT 只需支持 `d` 的单点加和前缀和。

```java
// 差分 BIT：区间加 O(log n)，单点查 O(log n)
public class DiffBIT {
    private final int n; private final long[] tree;
    public DiffBIT(int n) { this.n = n; tree = new long[n + 2]; }
    private void add(int i, long v) { for (; i <= n; i += i & -i) tree[i] += v; }
    public void rangeAdd(int l, int r, long v) {
        add(l, v); if (r + 1 <= n) add(r + 1, -v);
    }
    public long point(int i) {
        long s = 0;
        for (; i > 0; i -= i & -i) s += tree[i];
        return s;
    }
}
```

**边界与代价**：`r+1` 可能等于 `n+1`，数组开到 `n+2` 或判越界。差分只支持「区间加、单点查」；还要区间和就得用双 BIT（2.5）。

### 2.5 双 BIT：区间加 + 区间和

**结论**：维护两个 BIT：`B1` 存 `d[i]`，`B2` 存 `i·d[i]`。前缀和 `S(x) = (x+1)·Σd[i] − Σi·d[i]`，区间和 `S(r) - S(l-1)`；区间加仍只改两个端点，每次 `O(log n)`。

**机制**：推导只有一行代数：`Σ_{i≤x} a[i] = Σ_{j≤x} d[j]·(x-j+1) = (x+1)Σd[j] − Σj·d[j]`。因此 `rangeAdd(l,r,v)` 做四次单点更新：`B1.add(l,v)`、`B1.add(r+1,-v)`、`B2.add(l,v*l)`、`B2.add(r+1,-v*(r+1))`。

```java
// 双 BIT：区间加 O(log n)，区间和 O(log n)
long prefixSum(long x) { return (x + 1) * b1.prefix(x) - b2.prefix(x); }
void rangeAdd(int l, int r, long v) {
    b1.add(l, v);       b1.add(r + 1, -v);
    b2.add(l, v * l);   b2.add(r + 1, -v * (r + 1L));
}
long rangeSum(int l, int r) { return prefixSum(r) - prefixSum(l - 1); }
```

**边界与代价**：`v*l`、`(x+1)*Σd` 都可能溢出 `int`，必须 `long`；`r+1` 越界要判；内存和常数是单 BIT 的两倍，但仍 `O(n)`。

**实践与追问**：只做加法/异或时，双 BIT 代码短、常数小、内存少；要最值、赋值、历史最值就无能为力。面试写双 BIT 体现推导能力，工程里更常见直接用线段树库。

### 2.6 二维 BIT：矩形求和

**结论**：二维 BIT 是「BIT 套 BIT」：`tree[i][j]` 管一个二维块，更新时 `i += lowbit(i)`、内层 `j += lowbit(j)`，查询两层都递减，单次 `O(log² n)`，空间 `O(nm)`，矩形用容斥。

```java
// 二维 BIT：两层 lowbit，单点加/前缀和 O(log² n)
void add(int x, int y, long v) {
    for (int i = x; i <= n; i += i & -i)
        for (int j = y; j <= m; j += j & -j) tree[i][j] += v;
}
// prefix(x,y) 同样两层递减；矩形用容斥：
// P(x2,y2) - P(x1-1,y2) - P(x2,y1-1) + P(x1-1,y1-1)
```

**边界与代价**：`n*m` 空间在坐标很大时不可接受；离线题先离散化，或用「每行一个 BIT / `TreeMap`」的稀疏写法。二维线段树空间更差（`16nm`），一般用二维 BIT 或扫描线 + 一维结构。

### 2.7 边界：BIT 的四个硬限制

**结论**：BIT 只在「下标从 1、运算可减、只做前缀、数据量可承受」四条同时成立时好用；任何一条破了，就该换结构。

| 限制 | 具体表现 | 正确做法 |
| --- | --- | --- |
| 下标从 1 开始 | `i=0` 时 `lowbit=0`，`i += 0` 死循环 | 输入坐标统一 `+1` |
| 只能做可减运算 | `max/min` 无逆元，前缀相减不成立 | 最值用线段树；只增前缀最值可特化 |
| 只直接支持前缀 | 区间查询靠两个前缀相减，区间修改靠差分 | 双 BIT / 线段树 |
| 值域不能太大 | 二维、值域 BIT 空间随坐标增长 | 离散化、动态开点、哈希 |

**机制**：`max` 的反例很直接：`a = [5,1,9]`，`prefix(3)=9`、`prefix(1)=5`，相减没有意义；`[2,3]` 的最大值是 9，也不是任何两个前缀最值的差。所谓「BIT 求区间最值」只能支持**单点变大**的前缀最值：更新 `tree[i]=max(tree[i],v)`，不能变小、不能任意区间。

**边界与代价**：BIT 的 `O(log n)` 是严格最坏（确定性跳转），但「可减」是数学前提，不是实现细节；前提破了，代码再对也没用。

**实践与追问**：BIT 求逆序对是经典应用：值域离散化后从右往左扫，查「比当前值小的个数」累加，每次 `add` 一个计数，`O(n log n)`。

---

## 3. 线段树：能打懒标记的区间工具

### 3.1 结构：每个节点管一段，数组开 4n

**结论**：线段树是一棵**分治二叉树**：根管 `[1,n]`，每个节点把区间对半分给孩子，叶子管单点；每个节点存这段的聚合值（和、最值、最大子段和……）。数组存储时节点 `p` 的孩子是 `2p`、`2p+1`，数组开到 `4n`。

**机制**：对 `n` 个叶子，树高约 `⌈log₂n⌉+1`；递归划分不保证完全二叉树，编号最坏会超过 `2n`，但可以证明 `< 4n`。`n=1` 时根就是叶子，`4n` 是够的（4 个槽位、根下标 1），**真正要特判的是 `n=0`（空数组）**：递归区间 `[1,0]` 会失效，工程上统一开 `4n+4` 并在 build 前判空。`n` 不是 2 的幂时最后一层有空洞，`4n` 仍是工程上最省心的上界。根管 `[1,8]`，对半分到 `[1,4]`、`[5,8]`，叶子是单点。

**边界与代价**：`n=10⁶` 时 `4n` 个 `long` 约 32MB；每个节点存多个字段（和、最大值、标记）要乘几倍。稀疏坐标或超大值域不要直接开 `4n`，用动态开点（3.5）；完全二叉树（如堆）可以 `2n`，但线段树按 `[l,r]` 递归划分，`n` 非 2 的幂时编号不连续，`2n` 会越界。

### 3.2 build / query / update 三件套

**结论**：三个基本操作都是递归：`build(p,l,r)` 自底向上建；`query` 只在**有交集**时递归，完全覆盖直接返回聚合值；`update` 同理，回溯时 `pull` 重算父节点。单次 `O(log n)`。

**机制**：`query` 分三种情况：无交集返回单位元（和为 0、最大值为 -∞）；完全覆盖返回 `sum[p]`；部分覆盖分别递归左右再合并。每层最多访问两个边界节点，总访问量 `O(log n)`。

```java
// 区间加 + 区间和：build O(n)，add/query O(log n)，空间 O(n)
public class RangeAddSumSegTree {
    private final int n;
    private final long[] sum, lazy;

    public RangeAddSumSegTree(long[] a) {
        n = a.length;
        sum = new long[4 * n + 4];
        lazy = new long[4 * n + 4];
        if (n > 0) build(1, 1, n, a);       // 空数组直接返回
    }
    private void build(int p, int l, int r, long[] a) {
        if (l == r) { sum[p] = a[l - 1]; return; }
        int m = (l + r) >>> 1;
        build(p << 1, l, m, a);
        build(p << 1 | 1, m + 1, r, a);
        pull(p);
    }
    private void pull(int p) { sum[p] = sum[p << 1] + sum[p << 1 | 1]; }
    private void apply(int p, int l, int r, long v) {   // 给整段打标记
        sum[p] += v * (r - l + 1L);
        lazy[p] += v;
    }

    private void push(int p, int l, int r) {            // 下推给两个孩子
        if (lazy[p] == 0 || l == r) return;
        int m = (l + r) >>> 1;
        apply(p << 1, l, m, lazy[p]);
        apply(p << 1 | 1, m + 1, r, lazy[p]);
        lazy[p] = 0;
    }
    public void add(int ql, int qr, long v) { if (n > 0) add(1, 1, n, ql, qr, v); }

    private void add(int p, int l, int r, int ql, int qr, long v) {
        if (ql <= l && r <= qr) { apply(p, l, r, v); return; }  // 完全覆盖，停
        push(p, l, r);                                          // 要下去，先下推
        int m = (l + r) >>> 1;
        if (ql <= m) add(p << 1, l, m, ql, qr, v);
        if (qr > m) add(p << 1 | 1, m + 1, r, ql, qr, v);
        pull(p);                                                // 回溯重算
    }
    public long query(int ql, int qr) { return n == 0 ? 0 : query(1, 1, n, ql, qr); }

    private long query(int p, int l, int r, int ql, int qr) {
        if (ql <= l && r <= qr) return sum[p];
        push(p, l, r);
        int m = (l + r) >>> 1;
        long res = 0;
        if (ql <= m) res += query(p << 1, l, m, ql, qr);
        if (qr > m) res += query(p << 1 | 1, m + 1, r, ql, qr);
        return res;
    }
}
```

**边界与代价**：递归深度 `O(log n)`，`n=10⁶` 约 20 层，不会爆栈；但 `4n` 的 `long[]` 要算内存。`query` 的空区间（`ql>qr`）不会进入递归，调用方用 `if` 过滤。

**实践与追问**：`query` 也必须 `push`：父节点的 `sum` 已含懒标记，孩子的 `sum` 还没有；查询落到孩子区间时不下推，就会漏掉增量。这是懒标记最容易漏的一步。

### 3.3 懒标记：三个时机，错一个就错

**结论**：懒标记把整段修改暂存在节点上，等真正访问孩子时再下推。它只有三个时机：**完全覆盖时打标记**、**部分覆盖递归前 pushDown**、**递归返回后 pull 重算**。记住「打、推、拉」，顺序不能乱。

```mermaid
flowchart TD
    A["update/query 进入节点 p"] --> B{"p 的区间被完全覆盖？"}
    B -->|"是（update）"| C["apply：改 sum[p]，叠加 lazy[p]，立即返回"]
    B -->|"是（query）"| D["直接返回 sum[p]"]
    B -->|"否"| E["pushDown：把 lazy[p] 给孩子并清零"]
    E --> F["递归进入有交集的孩子"]
    F --> G["update 返回后 pull：sum[p] = 左 + 右"]
```

**机制**：`apply(p,l,r,v)` 做两件事：`sum[p] += v*(r-l+1)`（本段变了）和 `lazy[p] += v`（孩子还欠着）。`push` 把 `lazy[p]` 分别 `apply` 给孩子再清零。**完全覆盖不 push**，否则懒标记失去意义；**部分覆盖必须 push**，否则孩子用旧值。

**边界与代价**：三种常见错法：① 查询忘 `push`，结果偏小；② `push` 后忘清零，增量重复下推；③ 叶子也 `push`，越界或空操作。区间赋值还要多一个 `hasTag`，因为 `tag=0` 也可能是合法赋值。

**实践与追问**：区间赋值 + 区间加混用时，标记设计成二元组 `(set, add)`，表示「先赋值 `set`，再加 `add`」；下推时把父标记复合到孩子，赋值会清空孩子的 `add`。标记必须能复合且满足结合律，这是线段树标记设计的通用套路。

### 3.4 区间赋值与区间最值

**结论**：把「和 + 加法标记」换成「最值 + 赋值标记」，骨架不变，只是 `apply` 和 `pull` 变了：赋值时 `max[p]=v`、`tag[p]=v`、`has[p]=true`；`pull` 取两个孩子 `max` 的较大者。赋值标记不叠加，但需要「有无」标志。

```java
// 区间赋值 + 区间最大值：核心片段（完整骨架同 3.2）
private void apply(int p, long v) { max[p] = v; tag[p] = v; has[p] = true; } // 0 也是合法赋值
private void push(int p) {
    if (!has[p]) return;
    apply(p << 1, tag[p]); apply(p << 1 | 1, tag[p]);
    has[p] = false;
}
private void pull(int p) { max[p] = Math.max(max[p << 1], max[p << 1 | 1]); }
// query 的「无交集」返回 Long.MIN_VALUE，再对左右结果取 max
```

**边界与代价**：`Long.MIN_VALUE` 作为无交集的单位元，与真实值混合不出错；值域是 `int` 时用 `Integer.MIN_VALUE`。`has[]` 不能省，否则「赋值 0」被当成「没有标记」，查询返回旧值——这是赋值线段树最常见的 bug。

**实践与追问**：区间最值不能用差分，因为差分只对「可加」的量有效；最值不满足区间相减，这是 2.7 的结论在线段树侧的镜像。

### 3.5 动态开点与离散化

**结论**：坐标值域到 `10⁹`、操作只有 `10⁵` 次时，不要开 `4n`，用**动态开点**：节点只在被访问时创建，每个操作新建 `O(log C)` 个，总空间 `O(q log C)`。所有坐标能离线拿到时，更简单的是**离散化**：排序去重后把大坐标映射成 `1..m`；动态开点把 `sum/lazy/left/right` 改成按需 `new` 的节点，根管 `[1,C]`，进入不存在的孩子时创建。

**边界与代价**：动态开点常数更大（指针跳转、对象头），节点估少会频繁扩容；离散化是离线的，不能处理「查询从未出现过的值」。离散化做区间加时 `r+1` 也要收集，否则最后一个区间会丢。

**实践与追问**：动态开点的空间估法是「每次 update 最多 `O(log C)` 层，每层最多新建一个节点」；`q=10⁵`、`C=10⁹` 约 `3×10⁶` 个节点，每个几个 `int`，内存几十 MB。

### 3.6 线段树 vs 树状数组

**结论**：两者都是 `O(log n)`，定位不同：BIT 是「前缀可减运算」的特化，代码短、常数小、内存省；线段树是「任意可结合运算 + 区间修改」的通用工具，功能强、代码长、常数大。**能用 BIT 就用 BIT，需要懒标记或不可减运算才上线段树。**

| 维度 | 树状数组 | 线段树 |
| --- | --- | --- |
| 支持运算 | 可减/可逆（和、异或、计数） | 任意可结合（和、最值、gcd、矩阵） |
| 区间修改 | 差分 + 单/双 BIT，仅加法类 | 懒标记，加法/赋值/混合都行 |
| 区间查询 | 前缀相减 | 任意区间 |
| 复杂度 | `O(log n)`，常数小 | `O(log n)`，常数大 |
| 空间 | `n+1` | `4n`（动态开点另算） |
| 代码量 | 10~30 行 | 60~120 行 |
| 典型场景 | 逆序对、动态前缀和、二维计数 | 区间加/赋值、区间最值、矩形面积并 |

**边界与代价**：线段树递归常数在 `n=q=10⁶` 时可能成瓶颈；迭代版（自底向上 `2n` 数组）能压点更新 + 区间查询的常数，但**带懒标记的区间修改迭代版非常难写**，工程上一般仍用递归或 `LazySegTree` 库。BIT 的节点只存一段的和，线段树存聚合 + 标记；前者没有分支预测失败和函数调用开销，后者更灵活。

**实践与追问**：竞赛选手常用线段树，是因为它能覆盖最值、赋值、最大子段和、扫描线，一套模板通吃；BIT 只在和/异或/计数上更快。面试相反：能用 BIT 讲清「可减」前提，说明真理解。

---

## 4. 跳表：工程界的有序表

**结论**：跳表 = 有序链表 + 多级索引 + 随机层高，用额外指针把查找/插入/删除降到期望 `O(log n)`，天然支持范围扫描和排名；它在工程里比在面试题里更常见：Redis zset、LevelDB/RocksDB memtable、`ConcurrentSkipListMap` 都用它。

**机制**：第 0 层是完整有序链表，往上每层按概率 `p`（通常 1/2 或 1/4）抽节点做索引；查找从最高层出发，「能往右就往右，不能往右就下降」。插入先找每层前驱，再按随机层高挂链；删除逐层摘链。没有旋转，所以并发实现可以做到读无锁、写局部 CAS。

**边界与代价**：跳表是**概率平衡**，最坏 `O(n)`（所有节点层高为 1），但概率极低；指针内存比平衡树多（`p=1/2` 时平均约 2 个指针）。它不保证严格最坏 `O(log n)`，换来实现简单、范围查询自然、并发友好。Redis 的 `span` 让排名也是 `O(log n)`，比红黑树维护子树大小更直接。

| 系统 | 用途 | 选择理由 |
| --- | --- | --- |
| Redis | `zset` 有序集合 | 范围查询 + 排名 + 实现简单；`dict + skiplist` 双结构 |
| LevelDB / RocksDB | MemTable 内存写缓冲 | 单写多读；插入无需全局重平衡，顺序遍历方便刷盘 |
| Java `ConcurrentSkipListMap` | 并发有序 Map | 读路径无锁（volatile 指针），写用 CAS；`TreeMap` 的并发替代 |
| Lucene / HBase | 部分有序索引 | 有序、可合并 |

跳表的原理、`span` 设计、与红黑树的对比、手写实现，见 [跳表与 Redis 有序集合](../redis/skiplist-and-sorted-set.md)；`ConcurrentSkipListMap` 与 `ConcurrentHashMap` 的选型见 [线程安全集合选型](../backend/java/collections/thread-safe-collections-selection.md)。

---

## 5. LRU：哈希 + 双向链表的标准答案

### 5.1 两个 `O(1)` 缺一不可

**结论**：LRU 要求 `get` 和 `put` 都是 `O(1)`，需要两个能力同时成立：**按 key 找到节点**（哈希表）和**把节点移到最新端/淘汰最旧端**（双向链表）。只有哈希，不知道谁最旧；只有链表，查找 `O(n)`。

**机制**：`HashMap<K, Node>` 存 `key → 节点`；双向链表按访问时间排序，头部最旧、尾部最新。`get(k)` 命中后把节点摘下、接到尾部；`put(k)` 存在则更新并移到尾部，不存在则新建接到尾部，超容则删头部并同步从哈希表移除。

**边界与代价**：哈希和链表是两份索引，删除时**两边都要删**，否则留下僵尸节点；节点必须持有 `key`，因为淘汰时要按 key 删哈希表项。并发下 `get` 也改链表，所以 `LinkedHashMap` 即使只读也不线程安全。

**实践与追问**：为什么双向链表？删除已知节点需要前驱，单链表找前驱 `O(n)`。为什么不用数组？中间删除要搬移，`O(n)`。

### 5.2 四个动作：get 命中、get 未命中、put 更新、put 新增

**结论**：手写 LRU 只有四个动作：**get 命中→移到最新；get 未命中→返回 null；put 已存在→更新值并移到最新；put 不存在→新建、接到最新，超容则淘汰最旧。**

**机制**：用两个哨兵 `head`、`tail` 消掉「空链表」「只有一个节点」的边界：`head.next` 最旧，`tail.prev` 最新。`unlink(n)` 摘下节点，`linkLast(n)` 接到 `tail` 前面（最新端）；淘汰就是 `unlink(head.next)` 并从 `map` 删除。

**边界与代价**：容量为 0 时 `put` 必须直接返回，否则「先淘汰再插入」会让 `size=1>0`；`get` 未命中不能动链表；`put` 已存在时不要重复插入节点，否则哈希表出现两个同 key 节点。

**实践与追问**：`get` 算访问，这是 LRU 的定义；但有些缓存把 `get` 设计成不影响顺序（FIFO），要跟面试官确认语义。LRU 的命中率不一定高，见 5.5。

### 5.3 手写实现：`HashMap + 双向链表`

```java
// LRU：get/put 期望 O(1)，空间 O(capacity)
public class LRUCache<K, V> {
    static final class Node<K, V> {
        K key; V value; Node<K, V> prev, next;
        Node(K k, V v) { key = k; value = v; }
    }
    private final int capacity;
    private final Map<K, Node<K, V>> index = new HashMap<>();
    private final Node<K, V> head = new Node<>(null, null);  // 哨兵：head.next 最旧
    private final Node<K, V> tail = new Node<>(null, null);  // 哨兵：tail.prev 最新

    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail; tail.prev = head;
    }
    public V get(K key) {
        Node<K, V> node = index.get(key);
        if (node == null) return null;          // 未命中：不动链表
        unlink(node); linkLast(node);           // 命中：移到最新端
        return node.value;
    }
    public void put(K key, V value) {
        if (capacity == 0) return;              // 边界：容量 0
        Node<K, V> node = index.get(key);
        if (node != null) {                     // 已存在：更新 + 移最新
            node.value = value; unlink(node); linkLast(node); return;
        }
        if (index.size() == capacity) {         // 超容：淘汰最旧
            Node<K, V> oldest = head.next;
            unlink(oldest); index.remove(oldest.key);
        }
        node = new Node<>(key, value);          // 新增：接到最新端
        linkLast(node); index.put(key, node);
    }
    private void unlink(Node<K, V> n) { n.prev.next = n.next; n.next.prev = n.prev; }
    private void linkLast(Node<K, V> n) {
        n.prev = tail.prev; n.next = tail; tail.prev.next = n; tail.prev = n;
    }
}
```

**边界与代价**：`HashMap` 的 `get/put` 是期望 `O(1)`，链表操作严格 `O(1)`；整体期望 `O(1)`，最坏 `O(n)`（哈希退化）。`K` 必须不可变，否则改字段后 `get` 找不到。这个实现不是线程安全的；哨兵省掉空链表和头尾特判，节点存 `key` 是为了淘汰时能 `index.remove`。

### 5.4 `LinkedHashMap`：十行标准答案

**结论**：`LinkedHashMap` 本身就是「`HashMap` + 双向链表」；构造时传 `accessOrder=true` 按访问顺序排序，重写 `removeEldestEntry` 返回 `size() > capacity`，就得到线程不安全但足够面试用的 LRU，扩容、树化、链表维护全部由 JDK 完成。

```java
// 十行 LRU：get/put 期望 O(1)，非线程安全
public class LinkedLru<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    public LinkedLru(int capacity) {
        super(Math.max(16, (int) (capacity / 0.75f) + 1), 0.75f, true); // accessOrder=true
        this.capacity = capacity;
    }
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

**源码锚点（OpenJDK 21.0.6）**：

- `LinkedHashMap#get`（534）：命中后 `if (accessOrder) afterNodeAccess(e)`；`getOrDefault`（546）同样。JDK 21 里只有 `accessOrder=true` 才动链表，插入序模式下 `get` 不改 `modCount`。
- `LinkedHashMap#afterNodeAccess`（336）：把节点移到尾部（最新端）。JDK 21 新增 `putMode` 判断（339）：`putMode == PUT_LAST || (putMode == PUT_NORM && accessOrder)`，为 `SequencedMap` 的 `putFirst/putLast`（392、409）服务。
- `LinkedHashMap#afterNodeInsertion`（322）：`if (evict && (first = head) != null && removeEldestEntry(first)) removeNode(...)`，插入后拿最旧节点问策略。它由 `putVal`（`put`/`putIfAbsent`/`putAll` 都走这里）以及 `compute`/`computeIfAbsent`/`merge` 的插入路径调用，所以淘汰不只发生在 `put/putAll`。
- `LinkedHashMap#removeEldestEntry`（604）：默认 `return false`，普通 map 永不淘汰；重写即可。
- 类注释（66~85）：`get/getOrDefault/put/putIfAbsent/compute/computeIfAbsent/computeIfPresent/merge` 算访问；`replace` 仅在值真的被替换时算一次；`putAll` 为每个映射各算一次访问（按源 map 的迭代顺序）。`containsKey` **不算**，`keySet/values/entrySet` 的操作也不影响顺序。

**边界与代价**：`get/put` 也是期望 `O(1)`，但比 `HashMap` 略慢（维护链表）；迭代是 `O(size)` 而非 `O(capacity)`，这是相对 `HashMap` 的隐藏优势。`removeEldestEntry` 由 `afterNodeInsertion` 触发，覆盖 `put/putIfAbsent/putAll` 以及 `compute/computeIfAbsent/merge` 的插入路径；`get/getOrDefault` 只调 `afterNodeAccess`，**不会**触发淘汰。

**实践与追问**：`containsKey` 不刷新 LRU（源码注释明确只有列出的方法算访问）；若业务把「探测存在」也算访问，要自己调 `get`。`LinkedHashMap` 不能并发用：`accessOrder` 下 `get` 会改链表和 `modCount`，并发读也可能抛 CME。

### 5.5 LRU 的三种失效场景

**结论**：LRU 的假设是「最近用过的还会再用」，三种负载下不成立：**批量扫描**冲掉热数据；**突发流量**让一次性冷数据挤占缓存；**高并发**下单一链表成为锁竞争点。前两个是命中率问题，第三个是吞吐问题。

| 场景 | 现象 | 原因 | 缓解 |
| --- | --- | --- | --- |
| 批量扫描 | 全表扫描后命中率骤降 | 扫描数据只访问一次，却挤掉热数据 | TinyLFU 准入、扫描检测 |
| 突发流量 | 短时热点挤掉长尾，随后长尾全 miss | LRU 只看「最近」，不看「频率」 | LFU/W-TinyLFU、分段 LRU |
| 锁竞争 | 多线程 `get` 也要抢同一把锁 | 链表头尾是全局写点 | 分段锁、缓冲、异步维护 |

**边界与代价**：分段缓解竞争，但「全局最旧」变成「段内最旧」，淘汰精度下降；异步维护让顺序略滞后，对缓存通常可接受。Caffeine 用「读缓冲 + 写缓冲 + 异步清理」把锁竞争降到很低，代价是实现复杂度大增。扫描污染的本质是「访问一次和访问一万次在 LRU 眼里权重相同」，「最近」这个信号又太短视。

**实践与追问**：LRU 防扫描的工业答案是**准入控制**——新数据先进小窗口，频次足够高才允许进主缓存，这就是 W-TinyLFU 的思路（5.6）。

### 5.6 Caffeine 的 W-TinyLFU：为什么比 LRU 好

**结论**：Caffeine 用 **W-TinyLFU**：一个很小的 LRU 窗口（约 1%）吸收新数据，一个大的 SLRU 主缓存（约 99%，其中 80% protected、20% probation）留住长期热点；新数据要进主缓存，必须通过 **TinyLFU 频次准入**——估计频次高于被淘汰者才允许留下。既保留「新数据有机会」，又用频次挡住只访问一次的扫描。

**机制**：TinyLFU 用 **Count-Min Sketch**（4 位计数器、多个哈希）估计 key 频次，论文版还配 doorkeeper 布隆过滤器减少长尾噪声；采样量达到缓存容量的若干倍（Caffeine 默认约 10 倍）时全体计数器减半，实现**频次老化**。准入时比较候选者与牺牲者的频次，候选者更高才替换。

**边界与代价**：频次估计有误差（Count-Min 只高估不低估），4 位计数器会饱和；哈希冲突会让冷 key「蹭」到高频。`O(1)` 是摊还的，维护 sketch 和异步清理有额外 CPU；对「所有数据只访问一次」的负载，优势消失甚至略逊于 LRU。

**实践与追问**：纯 LFU 会被历史热点占死，新热点进不来；W-TinyLFU 用窗口 + 老化解决。新项目直接用 Caffeine（Guava 缓存已推荐迁移），命中率和并发吞吐都更好。实现细节见 [LinkedHashMap 与 LRU](../backend/java/collections/linkedhashmap-and-lru.md)。

---

## 6. LFU：频次桶、老化与 TinyLFU

### 6.1 结构：key→node、freq→链表、minFreq

**结论**：LFU 按访问频次淘汰，频次最低的先走，同频次内再按 LRU 打破平局。`O(1)` 实现需要三张表：`key → node`（定位）、`freq → 双向链表`（同频次按新旧排列）、`minFreq`（淘汰时直接取）。

**机制**：`get(k)`：找到节点，频次 `f → f+1`，把节点从 `f` 桶摘下、挂到 `f+1` 桶的最新端；如果 `f` 桶空了且 `f == minFreq`，`minFreq++`。`put(k)`：已存在则更新并提频；不存在则若满，从 `minFreq` 桶的最旧端淘汰一个，再插入频次 1 的桶，`minFreq=1`。

**边界与代价**：`minFreq` 最容易错：只有「最小频次桶被清空」时才递增，不能无脑 `minFreq++`；删除时三张表要同步。频次是 `int`，理论上会溢出（实际到不了 21 亿次），但工程上要设上限或定期衰减。

**实践与追问**：同频次内要 LRU，否则频次相同时无法区分新旧，刚插入的热数据可能被同频次的旧数据挤掉。

### 6.2 Java 实现：`LinkedHashSet` 当频次桶

**结论**：Java 里用 `Map<Integer, LinkedHashSet<Integer>>` 表示「频次 → 该频次的 key 集合」，`LinkedHashSet` 的迭代顺序就是插入顺序（头部最旧、尾部最新），`remove + add` 就完成「移到最新端」。代码比手写双向链表短，`get/put` 平均 `O(1)`。

```java
// LFU：get/put 平均 O(1)，同频次内按 LRU 淘汰
public class LFUCache {
    private final int capacity;
    private final Map<Integer, Integer> values = new HashMap<>();
    private final Map<Integer, Integer> freq = new HashMap<>();
    private final Map<Integer, LinkedHashSet<Integer>> buckets = new HashMap<>();
    private int minFreq;
    public LFUCache(int capacity) { this.capacity = capacity; }
    public int get(int key) {
        if (!values.containsKey(key)) return -1;
        touch(key);                                   // 频次 +1
        return values.get(key);
    }
    public void put(int key, int value) {
        if (capacity == 0) return;
        if (values.containsKey(key)) { values.put(key, value); touch(key); return; }
        if (values.size() == capacity) {              // 淘汰 minFreq 桶里最久未用的
            LinkedHashSet<Integer> bucket = buckets.get(minFreq);
            int victim = bucket.iterator().next();
            bucket.remove(victim);
            if (bucket.isEmpty()) buckets.remove(minFreq);
            values.remove(victim); freq.remove(victim);
        }
        values.put(key, value); freq.put(key, 1);
        buckets.computeIfAbsent(1, k -> new LinkedHashSet<>()).add(key);
        minFreq = 1;
    }
    private void touch(int key) {
        int f = freq.get(key);
        LinkedHashSet<Integer> bucket = buckets.get(f);
        bucket.remove(key);
        if (bucket.isEmpty()) {
            buckets.remove(f);
            if (minFreq == f) minFreq = f + 1;        // 只有最小桶空了才递增
        }
        freq.put(key, f + 1);
        buckets.computeIfAbsent(f + 1, k -> new LinkedHashSet<>()).add(key);
    }
}
```

**边界与代价**：`LinkedHashSet#remove` 平均 `O(1)`，但每个桶是一个对象，key 多时对象头和哈希表开销明显；生产级实现（如 Redis LFU）用「频次 + 概率递增 + 衰减」而非精确计数。淘汰后立即插入时 `minFreq` 必须重置为 1，否则下次淘汰找错桶。

**实践与追问**：为什么不用 `PriorityQueue`？`get` 要改频次，堆里改任意元素 `O(n)`（或需索引堆）；频次桶是 `O(1)`。

### 6.3 频次老化：历史高频会「占坑」

**结论**：纯 LFU 的频次只增不减，一个曾热过、如今过气的 key 会因为频次高而永远不被淘汰，新热点进不来——**缓存污染**。解法是**老化**：定期减半、按窗口重置、或只统计滑动窗口内的访问。

**机制**：三种做法：① 周期性把所有计数 `>> 1`（Redis LFU 用 8 位对数计数器 + 概率递增 + 每分钟衰减）；② 采样窗口满时整体减半（TinyLFU/Caffeine）；③ 分代 LFU，把上一窗口频次按权重折算进当前窗口。

**边界与代价**：老化会「遗忘」真正的长期热点，窗口越短越灵敏、也越容易被突发带偏；对数计数器省内存但精度下降。Redis 用 `lfu-log-factor` 控制增长速度、`lfu-decay-time` 控制衰减，是近似 LFU 的典型折中。

**实践与追问**：Redis 的 LFU 和本文的区别：Redis 是近似实现，概率递增避免计数器快速饱和，时间衰减处理历史热点；本文是精确频次桶，适合面试手写，不适合直接上生产。

### 6.4 TinyLFU 与 Count-Min Sketch

**结论**：TinyLFU 不精确记录每个 key 的频次，而是用 **Count-Min Sketch** 估计：`d` 个哈希、`w` 个计数器，更新时每个哈希位置 `+1`，查询取最小值。它用 `O(w·d)` 固定空间估计海量 key，误差有上界，且只高估不低估。

**机制**：Count-Min 保证 `estimate(x) ≥ true(x)`，且以高概率 `≤ true(x)+εN`。TinyLFU 再加三件事：4 位小计数器省内存、doorkeeper 布隆过滤器挡长尾、采样满时全体减半做老化。Caffeine 的准入就是比较候选与 victim 的 estimate。

**边界与代价**：宽度和哈希个数决定误差；key 基数远大于 `w` 时冲突严重，冷 key 可能被高估；4 位计数器在 15 饱和，需要老化。它是「用一点命中率换固定内存」的近似结构，不适合精确计数。

**实践与追问**：为什么不用 `HashMap` 精确计数？key 可能千万级，内存不可控；Sketch 空间固定。概率数据结构的系统梳理见 [概率数据结构与大规模数据](probabilistic-and-large-scale-data.md)。

---

## 7. 并发数据结构：从 CAS 到无锁队列

### 7.1 CAS 与 ABA

**结论**：CAS（compare-and-swap）是「读旧值、比较、相等才写新值」的原子指令，Java 用 `AtomicInteger#compareAndSet`、`VarHandle#compareAndSet` 暴露。它有一个经典缺陷 **ABA**：值从 A 改成 B 又改回 A，CAS 看不出中间变化，可能做出错误决策。解法是给值配**版本号/时间戳**，即 `AtomicStampedReference`。

**机制**：CAS 在硬件层是原子指令（x86 的 `lock cmpxchg`），失败通常返回 false 而不阻塞，调用方自旋重试。ABA 的典型场景是链表：线程 1 读到栈顶 A、准备把栈顶改为 A.next；线程 2 把 A 弹出又压回，线程 1 的 CAS 仍成功，但 A.next 可能已指向被复用的节点。

```java
// ABA 演示：普通 CAS 看不出「改过去又改回来」，带戳 CAS 能看出（Java 21）
AtomicInteger plain = new AtomicInteger(1);
plain.compareAndSet(1, 2); plain.compareAndSet(2, 1);
System.out.println(plain.compareAndSet(1, 3));                  // true：中间变过也不知道

AtomicStampedReference<Integer> ref = new AtomicStampedReference<>(1, 0);
int stamp = ref.getStamp();
ref.compareAndSet(1, 2, stamp, stamp + 1);                      // 戳 0 → 1
ref.compareAndSet(2, 1, stamp + 1, stamp + 2);                  // 戳 1 → 2
System.out.println(ref.compareAndSet(1, 3, stamp, stamp + 1));   // false：戳已不是 0
```

**边界与代价**：`AtomicStampedReference` 每次读写都维护 `int` 戳，内存和 CPU 更高；`AtomicMarkableReference` 只维护布尔，适合「是否被标记删除」。Java 的 GC 让「节点回收后地址复用」的 ABA 不像 C++ 致命，但逻辑上的 ABA 仍存在（7.2）。

**实践与追问**：ABA 在 Java 里还会发生：GC 保证对象不被提前回收，但节点可以先弹出、再压入，CAS 依然成功，导致丢失其他线程的更新。CAS 原理与原子类家族见 [CAS 与原子类](../backend/java/concurrency/cas-and-atomic-classes.md)。

### 7.2 Treiber 无锁栈

**结论**：Treiber 栈（1986）是最简单的无锁结构：`push` 把新节点的 `next` 指向当前栈顶，CAS 把栈顶换成新节点；`pop` 读出栈顶和 `next`，CAS 把栈顶换成 `next`。读路径无锁，写路径 CAS 自旋。

```java
// Treiber 栈：push/pop 期望 O(1)，失败自旋
public class TreiberStack<T> {
    private static final class Node<T> { final T item; Node<T> next; Node(T i) { item = i; } }
    private final AtomicReference<Node<T>> top = new AtomicReference<>();
    public void push(T item) {
        Node<T> node = new Node<>(item), old;
        do { old = top.get(); node.next = old; } while (!top.compareAndSet(old, node));
    }
    public T pop() {
        Node<T> old, next;
        do {
            old = top.get();
            if (old == null) return null;
            next = old.next;
        } while (!top.compareAndSet(old, next));
        return old.item;
    }
}
```

**机制**：`push` 的 `node.next = old` 必须在 CAS 之前完成，否则 CAS 成功后别的线程会看到半个节点。`pop` 的 ABA 风险：线程 1 读到 `top=A, next=B`；线程 2 弹出 A、弹出 B、又压回 A；线程 1 的 CAS `A→B` 成功，但 B 可能已被改过 `next`，栈结构错乱。

**边界与代价**：无锁只保证**进度**（总有线程能完成），不保证**无饥饿**（某个线程可能一直失败）；高竞争下自旋浪费 CPU，反而不如加锁。C/C++ 还要解决「弹出后节点何时安全释放」，Java 靠 GC，但 GC 不解决逻辑 ABA。

**实践与追问**：CAS 失败说明栈顶变了，必须重新读、循环到成功或栈空。竞争激烈、操作耗时长、需要公平时，锁更合适（7.7）。

### 7.3 Michael-Scott 队列

**结论**：Michael-Scott 队列（1996）是 `ConcurrentLinkedQueue` 的算法基础：用**哑节点**让 `head` 指向「已出队的哨兵」，`tail` 指向最后一个节点；`enqueue` 先 CAS 把新节点挂到 `tail.next`，再 CAS 推进 `tail`；`dequeue` CAS 推进 `head`。`tail` 允许滞后一步，别的线程会「帮助」推进。

```java
// Michael-Scott 队列：enqueue/dequeue 期望 O(1)，无锁
public class MSQueue<T> {
    private static final class Node<T> {
        final T item; final AtomicReference<Node<T>> next = new AtomicReference<>();
        Node(T item) { this.item = item; }
    }
    private final AtomicReference<Node<T>> head, tail;
    public MSQueue() {
        Node<T> dummy = new Node<>(null);
        head = new AtomicReference<>(dummy); tail = new AtomicReference<>(dummy);
    }
    public void enqueue(T item) {
        Node<T> node = new Node<>(item);
        while (true) {
            Node<T> last = tail.get(), next = last.next.get();
            if (last != tail.get()) continue;                // tail 被换掉，重读
            if (next == null) {
                if (last.next.compareAndSet(null, node)) {
                    tail.compareAndSet(last, node);          // 失败也无妨，别人会帮
                    return;
                }
            } else tail.compareAndSet(last, next);           // 帮助推进滞后的 tail
        }
    }
    public T dequeue() {
        while (true) {
            Node<T> first = head.get(), last = tail.get(), next = first.next.get();
            if (first != head.get()) continue;
            if (next == null) return null;                    // 空队列
            if (first == last) { tail.compareAndSet(last, next); continue; }
            T item = next.item;
            if (head.compareAndSet(first, next)) return item;
        }
    }
}
```

**机制**：哑节点让 `head` 永远指向一个已出队节点，这样 `dequeue` 不需要在「队列只剩一个元素」时同时改 `head` 和 `tail`，把两个变量的原子更新降成一个 CAS。`tail` 滞后是允许的：`enqueue` 发现 `tail.next != null` 就帮忙推进，这是 lock-free 的「helping」模式。

**边界与代价**：队列长度要额外维护（`size()` 遍历或单独计数）；C/C++ 的内存回收是难题，Java 靠 GC 但仍要处理逻辑 ABA；高竞争下 CAS 失败率高，吞吐可能不如 `ArrayBlockingQueue` 的锁 + 条件队列。

**实践与追问**：`enqueue` 推进 `tail` 失败也能返回，因为节点已经挂上，`tail` 只是提示，别的线程会通过 `tail.next != null` 帮忙推进；逻辑正确性不依赖单个 CAS 成功。

### 7.4 MPSC 环形缓冲：Disruptor 的序号屏障

**结论**：Disruptor（LMAX，2011）是「单/多生产者 + 多消费者」的**有界环形缓冲**：数组预分配、序号单调递增、生产者 CAS 抢槽位、消费者按序号屏障等待；没有链表节点分配、没有锁，靠缓存行填充和批量处理拉高吞吐。JCTools 的 `MpscArrayQueue` 是同类思路的轻量实现。

**机制**：环大小是 2 的幂，`index = sequence & (size-1)`。生产者先「申请」一段序号（CAS 或 `getAndAdd`），再写槽位，最后发布 `cursor`；消费者维护自己的 `sequence`，通过 `SequenceBarrier` 等待「依赖的生产者/消费者都超过我」，再批量消费。槽位对象复用避免 GC；`Sequence` 左右各填 7 个 `long` 避免伪共享。

```
producer cursor ──▶ [0][1][2][3][4][5][6][7] ──▶ 覆盖写
                     ▲
consumer sequence ───┘   只能消费 cursor 之前的槽位
```

**边界与代价**：环大小固定，满了生产者要阻塞或自旋（背压）；慢消费者拖住整条流水线；序号是 `long`，按每秒 10 亿条算回绕也要约 292 年，实际不用担心。Disruptor 适合低延迟、高吞吐、可批量的事件，不适合任意长度、需要持久化的队列。

**实践与追问**：Disruptor 快在：① 数组 + 序号，没有节点分配和指针追逐；② 无锁 CAS + 缓存行填充，减少伪共享；③ 批量消费、预分配对象，减少 GC；④ 序号屏障替代条件变量唤醒。Kafka 是持久化日志、面向吞吐和可靠性；Disruptor 是进程内内存队列、面向纳秒级延迟。

### 7.5 伪共享与 `@Contended`

**结论**：伪共享（false sharing）是「两个线程改同一缓存行里的不同变量」，缓存一致性协议让这行在核间来回失效，性能可能下降一个数量级。解法是**填充**：让热变量独占缓存行。JDK 内部用 `@Contended` 自动填充，但它不是公开 API。

**机制**：x86 缓存行通常 64 字节，ARM 可能 64 或 128 字节。`Sequence` 这类被频繁写的变量，如果和别的变量同行，每次写都会让对方副本失效。Disruptor 在变量左右各放 7 个 `long`（56 字节）+ 对象头凑满一行；JDK 的 `@Contended` 由 JVM 在字段前后插 padding，效果与手写 `long p0...p6; volatile long value; long q0...q6;` 等价。

**边界与代价**：JDK 21 的 `@Contended` 在 `jdk.internal.vm.annotation` 包里，**不是公开 API**，应用代码要用得加 `--add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED`，且 JVM 默认 `-XX:+RestrictContended` 只对 JDK 内部类生效，要加 `-XX:-RestrictContended` 才作用于用户类。手写填充浪费内存，缓存行大小因平台而异，**必须用 JMH 实测**。

**实践与追问**：验证伪共享用 JMH 对比「两个计数器放同一对象」和「各放一个填充对象」的吞吐；不要用 `System.nanoTime` 手写 benchmark，JIT 和 CPU 频率会骗你。缓存行与 MESI 的底层原理见「计算机基础」主题的存储层次专题。

### 7.6 `ConcurrentHashMap`：从分段锁到 CAS + synchronized

**结论**：JDK 7 用**分段锁**：默认 16 个 `Segment`，每个继承 `ReentrantLock`，锁的粒度是「一段桶」。JDK 8+ 改成**桶级锁**：空桶 CAS 插入，非空桶 `synchronized` 锁桶头，扩容时多线程 `helpTransfer`；`get` 基本无锁，`size` 用 `baseCount + CounterCell` 分散计数。

| 维度 | JDK 7 | JDK 8+（含 21） |
| --- | --- | --- |
| 锁粒度 | `Segment`（默认 16 段） | 桶头节点（`synchronized(f)`） |
| 空桶插入 | 段内加锁 | CAS（`casTabAt`） |
| 并发度 | 受段数限制 | 受桶数限制，近似无上限 |
| 扩容 | 段内 rehash | 多线程 `transfer` + `helpTransfer` |
| 计数 | `Segment.count` | `baseCount + CounterCell[]` |
| 读 | 段内 volatile | `tabAt` volatile，无锁 |

**源码锚点（OpenJDK 21.0.6 `ConcurrentHashMap.java`）**：

- `spread`（696）：`(h ^ (h >>> 16)) & HASH_BITS`，与 `HashMap` 扰动同源，只是去掉符号位。
- `tabAt`（759）/`casTabAt`（763）/`setTabAt`（768）：`Unsafe`/`VarHandle` 的数组元素原子访问；注释明确 `setTabAt` 只在锁内调用。
- `putVal`（1010）：`tab == null` 先 `initTable`；空桶 `casTabAt(tab, i, null, new Node(...))`（1019）无锁插入；`fh == MOVED`（1022，`MOVED=-1`）时 `helpTransfer`；否则 `synchronized (f)`（1031）锁桶头，再做链表/红黑树插入。
- `get`（934）：`tabAt` 读桶头，`e.hash == h` 直接比较，`eh < 0` 走 `e.find`（树/转发节点），全程无锁。
- `initTable`（2291）：`sizeCtl < 0` 表示别的线程在初始化，`Thread.yield()` 自旋；CAS `SIZECTL` 抢占初始化权。
- `addCount`（2324）：先 CAS `BASECOUNT`，失败再用 `CounterCell` 分散；`check` 触发扩容。
- `helpTransfer`（2363）：发现 `MOVED` 就帮着搬，扩容不是单线程的活。

**机制**：桶级锁的关键洞察是「大部分桶是空的或很短的」：空桶 CAS 一次完成，不需要锁；非空桶只锁桶头，不同桶完全并行；树化后的 `TreeBin` 有自己的读写锁。`get` 不加锁，是因为 `Node.val` 是 `volatile`，扩容时旧表仍可读（`ForwardingNode` 指向新表）。

**边界与代价**：`size()` 是近似值（`sumCount` 累加 `CounterCell`，并发下可能短暂不准）；不允许 `null` key/value；复合操作（`get` 后 `put`）仍要 `compute`/`merge` 保证原子；高竞争下同一桶的 `synchronized` 仍会阻塞。选型见 [线程安全集合选型](../backend/java/collections/thread-safe-collections-selection.md)。

**实践与追问**：JDK 8 放弃分段锁，是因为分段锁的并发度被段数锁死（16 段最多 16 个写线程），每段一个 `ReentrantLock` 内存开销大；桶级锁 + CAS 把并发度提到桶数，空桶插入还免锁。`get` 并非零成本：`tabAt` 是 volatile 读，有内存屏障开销；扩容时可能读到旧表，但不会读到半个节点。

### 7.7 什么时候「无锁」反而更慢

**结论**：无锁不等于更快。CAS 自旋在**高竞争**下空烧 CPU，缓存行在核间来回弹，吞吐可能低于一把轻量锁；无锁还放弃阻塞带来的**背压**和**公平性**，调试和内存回收也更难。选无锁的前提是「竞争可控、临界区短、需要避免线程挂起」。

| 场景 | 无锁的问题 | 更合适的选择 |
| --- | --- | --- |
| 高竞争、临界区长 | CAS 大量失败，CPU 空转 | `synchronized`/`ReentrantLock`，让线程挂起 |
| 需要背压 | 无锁队列满了只能自旋或丢弃 | 有界阻塞队列（`ArrayBlockingQueue`） |
| 需要公平性 | CAS 不保证先来先得 | 公平锁 |
| 需要复合原子操作 | 单个 CAS 不够，要多次 CAS + 版本号 | 锁 + 不可变对象 |
| 内存回收复杂 | 节点何时释放（C/C++） | Hazard Pointer / epoch；Java 靠 GC |
| 调试/可观测性 | 无锁 bug 难复现 | 先用锁，profile 证明瓶颈再换 |

**机制**：锁的「挂起/唤醒」有开销，但把竞争变成排队；CAS 的「重试」把竞争变成活锁风险。低竞争时 CAS 几乎一次成功，远快于锁；高竞争时失败率上升、重试次数指数增长，反而不如锁。

**边界与代价**：Java 的 `synchronized` 有锁升级优化（JDK 21 保留轻量级锁，JDK 15 起偏向锁默认禁用），低竞争下并不慢；不要为了「无锁」而无锁。Disruptor 也不是纯无锁，而是「无锁 + 有界 + 批量 + 背压」的组合。

**实践与追问**：先 profile，确认瓶颈是锁竞争而不是别的；再看临界区是否短、竞争是否可控；最后用 JMH 对比。Hazard Pointer 是安全内存回收机制：每个线程声明「我正在读哪些节点」，回收者只释放没人声明的节点；epoch 回收按时间片批量回收。

---

## 8. 设计题模式：六道高频题

### 8.1 一张表：题 → 结构 → 不变式

**结论**：设计题不是考背实现，而是考「选对结构 + 说清不变式」。下面六道题覆盖本文大部分结构，核心都是「哪个操作必须 `O(1)`/`O(log n)`，用什么结构保证」。

| 题目 | 核心结构 | 关键不变式 | 复杂度 |
| --- | --- | --- | --- |
| 设计限流器 | 令牌桶 / 滑动窗口 | 令牌数不超容量；窗口内计数准确 | `O(1)` 每请求 |
| 设计排行榜 | Redis zset / 跳表 | 分数有序；同分按成员字典序 | `O(log n)` 更新/查询 |
| 设计短链 | 哈希 + 冲突处理 | 短码唯一、可反查 | `O(1)` 生成/解析 |
| 设计定时器 | 最小堆 / 时间轮 | 堆顶最早到期；时间轮按 tick 分桶 | `O(log n)` / `O(1)` |
| 设计 LRU/LFU | 哈希 + 链表 / 频次桶 | 链表顺序 = 访问顺序；`minFreq` 准确 | `O(1)` |
| 设计 O(1) 随机集合 | 数组 + 哈希 | 数组连续、`pos[val]` 指向下标 | `O(1)` |

**边界与代价**：设计题要主动说「单机 vs 分布式」：单机用本地结构，分布式要考虑分片、一致性、时钟。排行榜单机用跳表、分布式用 Redis zset + 分片；限流单机用 `Semaphore`/令牌桶、分布式用 Redis + Lua。先问「哪些操作被调用得最多」——限流每请求计数、排行榜要实时 Top K、短链要生成解析快、定时器要取最早，结构由此而定。

**实践与追问**：设计 LRU 时先写 `HashMap + 双向链表`，再补 `LinkedHashMap` 十行；设计 LFU 时先给「key→node + freq→桶 + minFreq」，再补老化。设计排行榜先给 Redis zset，再补「数据量超大时按用户分片 + 各片 Top K 归并」。**先给能工作的简单方案，再给规模化方案**，比一上来堆组件加分。

### 8.2 设计限流器：令牌桶、滑动窗口日志、滑动窗口计数

**结论**：限流器本质是「单位时间最多放行 N 个请求」。常见实现有五种：**固定窗口**最简单但边界双倍突发；**滑动窗口日志**最精确但内存 `O(请求数)`；**滑动窗口计数**用当前 + 上一窗口加权，`O(1)` 且近似；**令牌桶**允许突发、按速率补充；**漏桶**强制匀速。工程最常用令牌桶。

| 算法 | 数据结构 | 精度 | 突发 | 内存 |
| --- | --- | --- | --- | --- |
| 固定窗口 | 计数器 + 窗口起点 | 边界可放行 2N | 允许 | `O(1)` |
| 滑动窗口日志 | 时间戳队列 | 精确 | 按队列长度 | `O(N)` |
| 滑动窗口计数 | 当前/上一窗口计数 | 近似 | 按权重 | `O(1)` |
| 令牌桶 | 令牌数 + 上次补充时间 | 精确 | 允许（桶容量） | `O(1)` |
| 漏桶 | 队列 + 恒定流出 | 精确 | 不允许 | `O(队列)` |

**机制**：令牌桶每次请求先按 `(now - last) * rate` 补令牌（上限 `capacity`），再尝试扣一个；扣不到就拒绝或排队。滑动窗口计数用 `当前窗口计数 + 上一窗口计数 * 上一窗口剩余比例` 估算，误差在边界附近。分布式限流把计数放 Redis，用 Lua 保证「读-改-写」原子。

**边界与代价**：固定窗口在切换时可能放行 `2N`；滑动窗口日志在 QPS 高时内存爆炸；令牌桶的 `capacity` 决定突发上限，太小退化成匀速；分布式还要考虑 Redis 往返和时钟偏差。完整方案见 [限流、熔断与降级](../distributed-systems/rate-limiting-and-circuit-breaking.md)。

**实践与追问**：令牌桶允许突发（桶里攒令牌），漏桶强制匀速（流出固定）；分布式限流用 Redis + Lua 或 `redis-cell`；限流是主动控制入口速率，熔断是下游故障时快速失败。

### 8.3 设计排行榜：Redis zset / 跳表

**结论**：排行榜要「按分数排序 + 查 Top K + 查名次 + 实时更新」。Redis `zset` 的「`dict` + 跳表」正好覆盖：`ZINCRBY` 更新 `O(log n)`，`ZREVRANGE` 取 Top K `O(log n + K)`，`ZREVRANK` 查名次 `O(log n)`；同分按成员字典序。

**机制**：`zset` 用 `dict` 存 `member → score`，用跳表按 `(score, member)` 排序；`span` 字段让排名不用遍历，直接 `O(log n)`。更新分数就是「删除旧节点 + 插入新节点」，两次 `O(log n)`。

**边界与代价**：单个 zset 过大会占内存、阻塞主线程；按业务分片（如按用户 ID 哈希到多个 zset）后再归并 Top K；同分排序依赖 member 字典序，member 设计要稳定；持久化和主从切换会影响实时性。跳表原理见 [跳表与 Redis 有序集合](../redis/skiplist-and-sorted-set.md)，Redis 侧的排行榜、限流、延时队列套路见该主题的「场景设计实战」。

**实践与追问**：本地实现用 `TreeMap<Score, Set<Member>>` + `Map<Member, Score>`，更新是「删旧、插新」`O(log n)`，或自己写跳表 + `span`；Top K 很大时只保留前 K，或分片 + 每片 Top K 归并。

### 8.4 设计短链：哈希 + 冲突处理

**结论**：短链要「长 URL → 短码」和「短码 → 长 URL」都 `O(1)`。两种生成方式：**自增 ID + Base62**（无冲突、可预测）和**哈希截断**（不可预测、有冲突）。7 位 Base62 约 `62⁷ ≈ 3.5×10¹²` 种，足够大多数业务。

**机制**：自增 ID 方案：全局发号器（Redis `INCR`/雪花算法）→ Base62 → 存 `短码 → 长 URL`；冲突为零，但短码连续可枚举，需要加随机盐或打乱字母表。哈希方案：`MD5/SHA-256(longUrl)` 取前 7 位，冲突时加盐重哈希或线性探测；要存 `长 URL → 短码` 做幂等。

**边界与代价**：哈希截断的冲突概率按生日悖论估算，`n` 个短码、空间 `M=62⁷` 时约为 `n²/(2M)`；`n=10⁵` 时约 0.14%，`n=10⁸` 时期望冲突数已远超 1，必须有冲突处理。自增 ID 依赖发号器高可用；301 永久重定向会被浏览器缓存、丢失统计，302 可统计但多一次请求。

**实践与追问**：短码加随机盐或不可预测哈希防遍历；解析前查黑名单/安全扫描防恶意跳转；同一长 URL 用反向索引复用短码，保证幂等。

### 8.5 设计定时器：最小堆 vs 时间轮

**结论**：定时器要「按到期时间取最早任务」。最小堆 `peek` 是 `O(1)`、插入/删除 `O(log n)`，实现简单，适合中等任务量；时间轮把时间分成固定 tick 的桶，插入/删除 `O(1)`，适合海量定时任务（Netty、Kafka 的延迟操作）。

**机制**：堆按 `deadline` 排序，工作线程 `peek` 堆顶、等到期、弹出执行；取消任务要 `O(log n)`（索引堆）或 `O(n)`（线性删除）。时间轮是环形数组，每个槽挂任务链表，指针每 tick 前进一格；长延迟用多层时间轮（时/分/秒）降级。

**边界与代价**：堆的 `O(log n)` 在百万级任务时仍有开销；时间轮精度受 tick 限制，空推进有开销，任务分布不均时某些槽很长。`java.util.Timer` 是单线程堆，一个任务抛异常会杀死整个定时器；生产用 `ScheduledThreadPoolExecutor`。堆定时器的 JDK 实现见 [堆与 Top K](heap-and-top-k.md)。

**实践与追问**：Kafka 用时间轮是因为延迟操作数量巨大，`O(1)` 插入/删除更合适；超长延迟用分层时间轮，或把任务挂到「到期时间」对应的上层轮。

### 8.6 设计 O(1) 随机集合

**结论**：要支持 `insert/remove/getRandom` 都是 `O(1)` 且 `getRandom` 等概率。用**数组 + 哈希**：数组存元素（连续、可随机下标），哈希存 `值 → 下标`；删除时把「最后一个元素」搬到「被删位置」，再删末尾，保证数组无空洞。`insert` 先查重、追加到末尾并写 `pos`；`remove` 先取末尾元素与 `i`：若 `i != size-1`，把末尾填到 `i` 并更新 `pos`，再统一删末尾；`getRandom` 直接 `nums.get(rnd.nextInt(nums.size()))`。

**机制**：删除的关键是「用末尾填洞」：数组中间删除会留空洞，`getRandom` 就不均匀；把末尾搬到被删位置，数组始终紧凑，`size` 就是元素个数，`nextInt(size)` 等概率。`pos` 先改 `nums`、再改 `pos`，最后删被删值的映射。

**边界与代价**：合法下标是 `0..size-1`，所以「被删的是末尾」应判 `i == size-1`；只有 `i != size-1` 时才把末尾元素搬到 `i`，然后统一 `remove(size-1)`。写成 `if (i < nums.size())` 是对合法 `i` 恒真的错误判断。`ArrayList#remove(int)` 删末尾 `O(1)`、删中间 `O(n)`，所以顺序必须是「先取末尾、填洞、再删末尾」。不允许重复元素，`insert` 要先查重。

**实践与追问**：允许重复用 `Map<val, Set<index>>` + 数组，删除时任取一个下标、同样用末尾填洞；加权随机用前缀和 + 二分，或别名法 `O(1)` 采样。

---

## 9. 边界与翻车清单

**结论**：这些结构本身不难，难的是边界。下面每一条都对应真实的 bug，面试时主动说出来，比背模板更能体现工程能力。

| 结构 | 翻车点 | 后果 | 正确做法 |
| --- | --- | --- | --- |
| 树状数组 | 下标从 0 开始 | `lowbit(0)=0`，更新死循环 | 统一 `+1`，内部 1-based |
| 树状数组 | 用 `int` 存和 | 大数组/大值溢出 | 用 `long` |
| 线段树 | 查询忘记 `pushDown` | 结果偏小/偏旧 | 部分覆盖递归前必须 push |
| 线段树 | `pushDown` 后忘清 `lazy` | 增量重复下推 | push 末尾清零 |
| 线段树 | 赋值标记用 0 表示「无」 | 赋值 0 失效 | 单独的 `has[]` |
| 线段树 | `n=0`/空数组未特判 | 递归区间 `[1,0]` 失效、越界 | 构造时判空，数组开 `4n+4` |
| LRU | 容量 0 未特判 | `size > capacity` | `put` 直接返回 |
| LRU | 淘汰只删链表不删哈希 | 内存泄漏/脏读 | 两边同步删 |
| LRU | 并发直接用 `LinkedHashMap` | CME/链表损坏 | 加锁或 Caffeine |
| LFU | `minFreq` 无脑递增 | 淘汰错桶 | 只有最小桶空了才递增 |
| LFU | 频次只增不减 | 历史热点占坑 | 定期衰减/窗口重置 |
| 无锁结构 | C/C++ 弹出节点立即释放 | use-after-free | Hazard Pointer/epoch |
| 无锁结构 | 高竞争下 CAS 自旋 | CPU 空转 | 退化为锁/有界队列 |
| 伪共享 | 两个热变量同一缓存行 | 吞吐骤降 | padding/`@Contended` + JMH |

**边界与代价**：边界处理会增加分支和常数，但不处理就是线上事故。更稳的做法是「用库」：`LinkedHashMap` 的 LRU、Caffeine 的 W-TinyLFU、JDK 并发容器、Redis zset，都经过大规模验证；自研只在面试或库满足不了时做。这些 bug 的共同点是「不变量被破坏」：BIT 的管辖区间、线段树的 `sum/lazy`、LRU 的链表与哈希一一对应、LFU 的 `minFreq`、无锁的 CAS 前后结构。

**实践与追问**：LRU 并发可以用「分段 LRU + 每段一把锁」，精度换吞吐；Caffeine 用「读缓冲 + 写缓冲 + 异步维护」接近无锁。LFU 频次爆炸用对数计数器 + 概率递增 + 定期衰减，Redis 的 8 位计数器就是例子。

---

## 10. 选型结论：面试够用的三档

**结论**：面试里的数据结构设计按实现成本分三档：**第一档哈希 + 链表**（LRU、O(1) 随机集合、短链、去重），**第二档堆**（Top K、定时器、多路归并），**第三档线段树/树状数组**（区间查询、动态排名）。90% 的题落在前两档，第三档是区分「背过模板」和「真懂」的分水岭。

| 档位 | 结构 | 能解决的题 | 面试要求 |
| --- | --- | --- | --- |
| 一档 | 哈希 + 双向链表 | LRU、LFU、O(1) 随机集合、短链 | 能手写、说清四个动作 |
| 二档 | 堆（+ 哈希/链表） | Top K、中位数、定时器、合并 K 链表 | 说清 `O(n log k)`、为什么不用排序 |
| 三档 | 线段树 / 树状数组 | 区间和/最值、区间加、动态第 k 小、逆序对 | 能推导、说清懒标记和可减性 |
| 加分 | 跳表、无锁队列 | 排行榜、并发有序表、Disruptor | 说清工程取舍，不要求手写完整无锁队列 |

**边界与代价**：**大多数业务不需要自研**。LRU 用 Caffeine/Guava，限流用 Sentinel/Redis，排行榜用 Redis zset，延迟队列用 Kafka/Redis，区间统计用数据库或专用引擎。自研的合理场景只有三种：面试、极致性能（Disruptor 这类）、现成库语义不匹配。三档对应「线性 → 树形 → 并发」的认知升级：一档考指针与哈希，二档考偏序，三档考分治与标记。

**实践与追问**：被问「项目里用过什么进阶数据结构」，最稳的回答是「缓存用 Caffeine（W-TinyLFU），限流用 Redis + Lua 令牌桶，排行榜用 zset」，并说清「为什么不用 LRU」「为什么不用本地堆」。**能说清「不用什么」比「用了什么」更能体现判断力。**

---

## 11. 高频追问集

**Q1：`lowbit` 为什么是 `i & -i`？** A：补码下 `-i = ~i + 1`，最低位的 1 及其以下的 0 取反加一后回到原样，按位与只剩这个 1；它等于最低有效位对应的 2 的幂，也是 `tree[i]` 的管辖长度。

**Q2：BIT 能求区间最值吗？** A：普通 BIT 不行，区间查询依赖前缀相减，`max` 没有逆元；只能做「只增不减的前缀最值」特化，任意区间最值要用线段树。

**Q3：双 BIT 的公式怎么推？** A：`Σ_{i≤x} a[i] = Σ_{j≤x} d[j]·(x-j+1) = (x+1)Σd[j] − Σj·d[j]`，所以维护 `d` 和 `j·d` 两棵树，区间加只改两个端点。

**Q4：线段树的懒标记什么时候下推？** A：只在「当前节点被部分覆盖、需要递归孩子」时下推；完全覆盖直接打标记返回，回溯时 `pull`。查询也要下推，否则孩子返回旧值。

**Q5：区间赋值为什么需要 `has` 标记？** A：0 是合法赋值，不能用 `tag==0` 表示「没有标记」；必须用单独布尔区分「赋过 0」和「从未赋值」。

**Q6：线段树和 BIT 怎么选？** A：可减运算（和、异或、计数）+ 单点更新用 BIT；区间修改、最值、赋值、最大子段和等用线段树。BIT 代码短、常数小，线段树功能强。

**Q7：`LinkedHashMap` 怎么做 LRU？** A：`new LinkedHashMap<>(cap, 0.75f, true)` 开访问序，重写 `removeEldestEntry` 返回 `size() > cap`；`afterNodeAccess` 把命中节点移到尾部，`afterNodeInsertion` 调 `removeEldestEntry`。

**Q8：LRU 的缺点是什么？** A：扫描污染、突发流量不适应、单链表锁竞争；工业上用 W-TinyLFU（窗口 + SLRU + 频次准入）缓解。

**Q9：LFU 的 `minFreq` 怎么维护？** A：插入新 key 置 1；提频后如果原频次桶空了且等于 `minFreq`，才 `minFreq++`；淘汰后插入新 key 重置为 1。

**Q10：LFU 频次爆炸怎么办？** A：定期减半/衰减、对数计数器 + 概率递增（Redis 8 位计数器）、滑动窗口计数；核心是别让历史高频永久占坑。

**Q11：CAS 的 ABA 是什么？怎么解？** A：值从 A→B→A，CAS 看不出中间变化；用 `AtomicStampedReference` 带版本号，或 `AtomicMarkableReference` 带标记。

**Q12：`ConcurrentHashMap` JDK 7 和 8 的区别？** A：7 是分段锁（`Segment` 继承 `ReentrantLock`，默认 16 段）；8+ 是桶级锁（空桶 CAS、非空桶 `synchronized` 桶头、`helpTransfer` 协助扩容、`CounterCell` 计数），并发度从段数提升到桶数。

**Q13：无锁一定比锁快吗？** A：不一定。低竞争时 CAS 几乎一次成功，快于锁；高竞争时 CAS 大量失败、CPU 空转，可能不如锁。还要考虑背压、公平性、内存回收和调试成本。

**Q14：Disruptor 为什么快？** A：数组 + 序号避免节点分配和指针追逐；CAS + 缓存行填充减少伪共享；批量消费和预分配减少 GC；序号屏障替代条件变量唤醒。

---

## 12. 参考资料

**源码（本机 OpenJDK 21.0.6 `lib/src.zip` 解压核对）**：

- `java.base/java/util/LinkedHashMap.java`：`get`（534）、`getOrDefault`（546）、`afterNodeAccess`（336）、`afterNodeInsertion`（322）、`removeEldestEntry`（604）、`putMode`（330~333）、`putFirst`（392）、`putLast`（409）、`linkNodeAtEnd`（236）、`transferLinks`（259）、类注释的访问语义（66~85）。
- `java.base/java/util/concurrent/ConcurrentHashMap.java`：`spread`（696）、`tabAt`（759）、`casTabAt`（763）、`setTabAt`（768）、`get`（934）、`putVal`（1010）、`initTable`（2291）、`addCount`（2324）、`helpTransfer`（2363）、`MOVED`（591）。
- `java.base/java/util/concurrent/ConcurrentSkipListMap.java`：跳表的 CAS 插入与无锁读；`ConcurrentLinkedQueue.java`：Michael-Scott 队列的 JDK 实现。

**论文 / 标准 / 文章**：

- P. M. Fenwick, *A New Data Structure for Cumulative Frequency Tables*, Software: Practice and Experience, 24(3), 1994：树状数组原始论文。
- J. L. Bentley, *Solutions to Klee's Rectangle Problems*, 1977：线段树/区间树的经典出处（技术报告，常被引用）。
- W. Pugh, *Skip Lists: A Probabilistic Alternative to Balanced Trees*, Communications of the ACM, 1990：跳表原始论文。
- R. K. Treiber, *Systems Programming: Coping with Parallelism*, IBM Almaden Research Center, RJ 5118, 1986：Treiber 栈。
- M. M. Michael, M. L. Scott, *Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms*, PODC 1996：Michael-Scott 队列。
- M. M. Michael, *Hazard Pointers: Safe Memory Reclamation for Lock-Free Objects*, IEEE TPDS, 2004；K. Fraser, *Practical Lock-Freedom*, PhD thesis, University of Cambridge, 2004：安全内存回收与 epoch。
- M. Thompson, D. Farley, M. Barker, J. Gee, A. Stewart, *Disruptor: High Performance Alternative to Bounded Queues for Exchanging Data between Concurrent Threads*, LMAX Technical Paper, 2011。
- G. Einziger, R. Friedman, B. Manes, *TinyLFU: A Highly Efficient Cache Admission Policy*, ACM Transactions on Storage, 2017（会议版 2014）：频次准入与老化。
- T. H. Cormen 等，《算法导论》（第 3 版）：区间树、线段树相关章节；D. E. Knuth, *TAOCP Vol. 3*：排序与查找。

**工程文档**：

- Caffeine Wiki：*Efficiency*、*Design*（W-TinyLFU、窗口 + SLRU、Count-Min Sketch、doorkeeper）；LevelDB `doc/impl.md`：MemTable 的跳表实现与单写多读假设。
- JCTools 文档：`MpscArrayQueue`、`MpscUnboundedArrayQueue`、`SpScArrayQueue`；JEP 142, *Reduce Cache Contention on Specified Fields*：`@Contended` 的设计背景。
- Redis 文档：`ZADD`/`ZINCRBY`/`ZREVRANGE`/`ZREVRANK`、`lfu-log-factor`、`lfu-decay-time`。

**库内延伸阅读**：

- [哈希表原理与工程实现](hash-tables-and-design.md)、[堆与 Top K](heap-and-top-k.md)、[概率数据结构与大规模数据](probabilistic-and-large-scale-data.md)、[排序与选择](sorting-and-selection.md)。
- [跳表与 Redis 有序集合](../redis/skiplist-and-sorted-set.md)、[LinkedHashMap 与 LRU](../backend/java/collections/linkedhashmap-and-lru.md)、[CAS 与原子类](../backend/java/concurrency/cas-and-atomic-classes.md)、[线程安全集合选型](../backend/java/collections/thread-safe-collections-selection.md)。
- [限流、熔断与降级](../distributed-systems/rate-limiting-and-circuit-breaking.md)、[一致性哈希与数据分片](../distributed-systems/consistent-hashing-and-sharding.md)。

---

## 附：一页速记

| 主题 | 一句话 |
| --- | --- |
| 三类需求 | 区间聚合、动态排名、缓存淘汰；对应 BIT/线段树、跳表/平衡树、LRU/LFU |
| lowbit | `i & -i` 取最低位 1；`tree[i]` 管 `[i-lowbit+1, i]` |
| BIT 查询/更新 | `i -= lowbit` 查前缀、`i += lowbit` 改所有父块，`O(log n)` |
| BIT 区间和 | `prefix(r) - prefix(l-1)`，要求运算可减 |
| 差分 BIT | 区间加 = 两个端点单点改；单点查 = 前缀和 |
| 线段树 | `4n` 数组；build `O(n)`、query/update `O(log n)` |
| 懒标记 | 完全覆盖「打」、部分覆盖「推」、回溯「拉」 |
| 赋值标记 | 必须配 `has[]`，0 也是合法值 |
| 跳表 | 多级索引 + 随机层高；Redis zset、LevelDB、`ConcurrentSkipListMap` |
| LRU | 哈希定位 + 双向链表调序；四个动作 O(1) |
| `LinkedHashMap` | `accessOrder=true` + `removeEldestEntry`；`get` 算访问、`containsKey` 不算 |
| LRU 缺陷 | 扫描污染、突发流量、锁竞争；Caffeine W-TinyLFU |
| LFU | key→node、freq→桶、minFreq；同频次 LRU |
| 频次老化 | 定期减半/窗口重置/对数计数器；防历史热点占坑 |
| Treiber | CAS `top`；ABA 用带戳引用 |
| Michael-Scott | 哑节点 + `head`/`tail`；`tail` 滞后可帮助推进 |
| Disruptor | 环形数组 + 序号 + 屏障 + 缓存行填充；LMAX 2011 |
| CHM | JDK 7 分段锁 → JDK 8+ 空桶 CAS + 桶头 `synchronized` |
| 选型三档 | 哈希+链表、堆、线段树/BIT；业务优先用库 |

五句话记住这篇：

1. **区间查询的本质是「更新和查询都要 log」**：静态用前缀和，单点改用 BIT，区间改 + 不可减运算用线段树。
2. **BIT 的边界是「下标从 1 + 运算可减」**：破一条就换结构，`max` 是试金石。
3. **LRU 的边界是「最近 = 未来」**：扫描和突发会打脸，工业答案 W-TinyLFU；手写答案哈希 + 双向链表。
4. **LFU 的边界是「频次只增不减会占坑」**：必须有老化，TinyLFU 用 Count-Min Sketch + 定期减半。
5. **无锁不是银弹**：低竞争 CAS 赢，高竞争锁赢；先 profile，再决定要不要自研。
