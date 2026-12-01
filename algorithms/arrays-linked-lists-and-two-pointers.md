# 数组、链表与双指针：线性结构的真实代价

> 一句话概括：数组和链表的差别不在 Big-O 表里，而在「一次乘加寻址」与「一次依赖解引用」之间——把这条硬件事实想清楚，双指针、滑动窗口、前缀和这些「技巧」才会显出它们共同的前提：**线性结构上，能顺序扫的就别随机跳，能一次扫完的就别嵌套扫**。

预计阅读时间：大约 80 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

版本基线：JDK 21 为基线（JDK 25 为当前最新 LTS），示例代码与源码锚点对照 OpenJDK 21（Corretto 21.0.6）；Go 的切片扩容以 Go 1.18+ 的 `runtime.growslice` 为准。本文只讨论内存内的线性结构，外部排序、磁盘 B+ 树只在选型对比处一笔带过。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚刷题 | 1.1、2.1、3.1~3.2、4 全部、8 | 数组与链表长什么样、双指针四类模板、边界不写错 |
| 中级 / 日常开发 | 1.2~1.3、2.2~2.4、3.3~3.4、5、6 | 扩容与摊还、`LinkedList` 的真实成本、滑窗与前缀和的适用条件 |
| 高级 / 准备面试 | 1.2、2.2、3.3、4.2、5.3、7、8 | 缓存局部性的量化、环入口推导、单调性反例、溢出与失效 |
| 资深 / 做选型 | 1.3~1.4、2.3、3.5、6.4 | 内存账本、容量保留、什么时候不该用链表/前缀和 |

目录：

1. 内存布局：连续与链接的真实价差
2. 动态数组：扩容、摊还与容量预估
3. 链表：变体、哨兵与「O(1) 插入」的适用条件
4. 双指针四类：对撞、快慢、原地移除、合并
5. 滑动窗口：模板、单调性前提与反例
6. 前缀和与差分：把区间操作降到 O(1)
7. 典型题解构：六道题的边界拆解
8. 边界与翻车清单
9. 高频追问集
10. 参考资料
11. 附：一页速记

---

## 1. 内存布局：连续与链接的真实价差

### 1.1 两种存储模型

**结论**：数组把「第 i 个元素在哪」变成一次乘加，链表把「下一个在哪」变成一次必须等上一跳返回才能发起的解引用。前者可以被预取器和乱序执行流水化，后者是一条串行的依赖链——这是所有「数组比链表快」说法的物理来源。

**机制**：数组的地址公式是 `addr(i) = base + i * elementSize`，CPU 用一条 `load [base + i*4]` 就能取到；连续 64 字节的缓存行一次装载 16 个 4 字节引用，硬件预取器看到等步长访问会提前把后续行拉进 L1。链表的节点是独立对象：

```text
数组（引用数组，压缩指针）：
  [ header | len | ref0 | ref1 | ref2 | ref3 | ... ]   ← 一行 64B 装 16 个引用
                      │      │      │
                      ▼      ▼      ▼
                    Integer 对象散落在堆上（这一步仍要解引用）

双向链表：
  Node@0x100 ──next──▶ Node@0x9a0 ──next──▶ Node@0x2f8 ──▶ ...
       ▲                  ▲                   ▲
       └──── prev ────────┴──── prev ─────────┘
  每个 Node 自带 12B 对象头 + 3 个引用，地址由分配历史决定
```

注意一个常被忽略的层次：`ArrayList<Integer>` 只保证**引用数组**连续，元素对象本身仍在堆上；真正把「连续」吃到极致的是 `int[]`、`long[]` 这类原始类型数组。即便如此，引用数组依然有两大好处：遍历引用时的地址可预测（预取友好），以及不需要每步读取 `next` 指针（少一次依赖加载）。

**边界与代价**：

- 数组要求**连续虚拟内存**。分配一个 1 GB 的 `byte[]` 时，JVM 需要找到一段连续的 1 GB 空间；G1 下超过 region 一半的对象会走 humongous 分配，直接进老年代，分配和回收成本都更高（region 默认随堆大小在 1~32 MB 间浮动）。
- 数组扩容的瞬间要同时持有新旧两份数据：按旧数组算峰值约 2.5（1.5 倍增长）~3 倍（2 倍增长），按新稳态算约 1.5~1.67 倍；链表没有这个峰值，但每个节点都有固定开销。
- 链表的「下一个」依赖上一次加载的结果，CPU 的乱序窗口无法跨过它提前发起下一次访存，这叫 pointer chasing；在 DRAM 上每次跳跃约 70~120 ns，1 亿个节点就是秒级。

**实践与追问**：为什么 `ArrayList` 的 `for (int x : list)` 在 JDK 21 上比 `LinkedList` 快？先别背「缓存友好」，要能说出「连续引用 → 预取命中 + 无 next 依赖」。本机一组可复现的对照（JDK 21.0.6 Corretto、arm64、`-Xmx2g`，2M 个 `Integer`，预热 3 轮取 5 轮最小值，仅示意量级）：一行 for-each 求和，`ArrayList` 2.65 ms，`LinkedList` 8.58 ms，约 3.2 倍。

这里只有 3 倍而不是传说中的一个数量级，原因是 2M 个节点在年轻代里基本是顺序分配的，地址局部性还不算差；一旦经过几轮 GC 晋升、老年代碎片化，差距会继续拉大。**随机访问**的差距才是碾压性的：在 20 万元素上做 20 万次 `get(random)`，ArrayList 3.27 ms，LinkedList 26.3 s，约 8000 倍——因为每次 `get` 平均要走 5 万步指针。

### 1.2 缓存行与局部性：为什么顺序扫描值钱

**结论**：CPU 以缓存行为单位搬运数据（x86 典型 64 B），一次 DRAM 访问的固定延迟被整行有效载荷摊薄；顺序访问还能触发硬件预取。数组天然满足这两条，链表两条都违背。

**机制**：一次 L1 命中约 4~5 个周期（约 1 ns），L2 约 4~7 ns，L3 约 10~25 ns，DRAM 约 70~120 ns。数组顺序遍历时，每 16 个引用只付一次 miss；链表每跳一个节点都可能是一次新的 miss，而且 miss 之间无法重叠（下一次地址依赖当前节点的 `next`）。这就是「带宽问题」与「延迟问题」的区别：数组吃带宽，链表吃延迟，而延迟通常更难掩盖。

| 访问模式 | 每次迭代的访存次数 | 能否预取 | 典型瓶颈 |
| --- | --- | --- | --- |
| `int[]` 顺序 | 0.0625 次/元素（64B 装 16 个 int） | 能，等步长 | 内存带宽 |
| `Object[]` 顺序（只读引用） | 0.0625 次/元素 | 能 | 带宽 + 一次对象解引用 |
| `Object[]` 顺序（读字段） | 1 次/元素（对象分散） | 部分 | 延迟 + 带宽 |
| 链表顺序 | 1 次/元素（节点分散） | 不能（地址依赖） | 延迟，且难以流水化 |
| 链表随机 `get(i)` | O(n) 次/次调用 | 不能 | 延迟 × 步数 |

**边界与代价**：局部性的前提是**工作集**小于某层缓存。一个 64 MB 的数组在 4 MB 的 L3 上顺序扫一遍，每个元素仍然只从 DRAM 拿一次（流式），但如果你反复随机访问，命中率接近 0，此时数组相对链表的优势只剩「少一次指针解引用」。另外，Java 的对象布局受 GC 影响：压缩式 GC 会让对象移动，地址局部性在每次 Full GC 后重排。

**实践与追问**：如果 lag 来自「对象分散」，把 `List<Point>` 换成两个 `int[] xs, ys`（结构数组 SoA）往往比换容器更有效；这也是游戏引擎、时序数据库里 columnar layout 的动机。

### 1.3 对象头与指针压缩：链表每个节点的真实账单

**结论**：在 64 位 HotSpot、堆小于 32 GB（默认开启压缩指针）时，`LinkedList.Node` 每个约 24 字节，而 `ArrayList` 每个元素只摊到 4~6 字节——链表的「省插入」是用 4~6 倍内存和一次额外解引用换来的。

**机制**：HotSpot 对象布局为「mark word（8 B）+ klass pointer（压缩后 4 B）+ 实例字段 + 对齐填充」，对象起始地址按 8 字节对齐。`LinkedList.Node` 有 `item`、`next`、`prev` 三个引用，压缩后 3×4 = 12 B，加对象头 12 B 正好 24 B；关闭压缩指针则是 16 + 24 = 40 B。

| 项 | 压缩指针（堆 < 32 GB，默认） | 非压缩指针 |
| --- | --- | --- |
| 对象头（mark + klass） | 8 + 4 = 12 B | 8 + 8 = 16 B |
| `item` / `next` / `prev` | 3 × 4 = 12 B | 3 × 8 = 24 B |
| 对齐填充 | 0（已 8 字节对齐） | 0（40 已对齐） |
| **每节点合计** | **24 B** | **40 B** |
| `ArrayList` 每元素（含 1.5 倍扩容空闲） | 约 4~6 B | 约 8~12 B |

以上是按 HotSpot 对象布局的**理论估算**，未用 JOL 实测；不同 JVM、`-XX:ObjectAlignmentInBytes`、字段布局会带来差异。量级结论是稳的：100 万个元素，`ArrayList` 的引用数组约 4~6 MB，`LinkedList` 的节点约 24 MB，外加 100 万个独立对象的分配与 GC 扫描成本。

**边界与代价**：压缩指针的 32 GB 门槛是**堆大小**而非物理内存；一旦 `-Xmx` 超过约 31 GB，引用变宽，链表节点从 24 B 涨到 40 B，缓存行能装的节点数进一步下降。另一个隐性成本是分配器元数据：每个对象在 TLAB 之外还有分配开销，短命节点会把 young GC 的频率推高。

**实践与追问**：需要「链式」关系又在意内存时，用**数组模拟链表**：`int[] next`、`int[] value`（或 `head[] + next[] + to[]` 的邻接表），把指针变成 32 位下标。图算法、并查集、跳表的工程实现常这么做；代价是删除节点后下标复用需要 freelist 管理。

### 1.4 数组什么时候反而慢

**结论**：数组的强项是「按下标读」和「顺序扫」，弱项是「中间插删」和「扩容瞬间」。当操作模式是高频头部插入、或元素对象很大而访问极稀疏时，数组的优势会被搬移成本和内存峰值吃掉。

**机制**：`ArrayList#add(int, E)` 与 `#remove(int)` 都要 `System.arraycopy` 搬移后缀，复杂度 O(n)；一次扩容要分配新数组并复制全部引用，峰值内存约为旧数组的 2.5 倍（1.5 倍增长时）。对于 1 万个元素的表，头部插入一次搬 1 万个引用——`arraycopy` 是 intrinsic，单次很快，但乘上调用次数就不便宜了。

**边界与代价**：`System.arraycopy` 对引用数组还要处理写屏障（G1 的记忆集/卡表），在分代 GC 下并非纯 `memcpy`；另外大数组分配可能直接触发 Full GC 或 humongous 回收。反过来，链表的中间插入虽然「只改指针」，但**找到位置**仍是 O(n)，且每次插入分配一个对象。

**实践与追问**：判断标准不是「插入多还是读多」，而是「**是否已持有位置**」。持有迭代器/节点引用时链表才真的 O(1)；只给下标时，两者都是 O(n)，而数组的常数通常更小。

---

## 2. 动态数组：扩容、摊还与容量预估

### 2.1 扩容策略：1.5 倍、2 倍与 Go 的 1.25 倍

**结论**：主流动态数组都采用**几何增长**（按比例而非固定步长），因为只有几何增长才能把 n 次追加的总搬移压到 O(n)；具体倍率是「搬移次数」与「空间浪费」的折中，Java 选 1.5，Go 在小切片翻倍、大切片降到约 1.25。

**机制**：JDK 21 的 `ArrayList#add(E)` 在 `size == elementData.length` 时调用 `grow()`，最终进入 `grow(int minCapacity)`：

```java
// OpenJDK 21: java.util.ArrayList#grow(int)，已核对 src.zip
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

关键在 `jdk.internal.util.ArraysSupport#newLength(int, int, int)`：它取 `max(minGrowth, prefGrowth)` 加到旧容量上，若结果落在 `(0, SOFT_MAX_ARRAY_LENGTH]` 就返回，否则交给冷路径 `hugeLength` 处理溢出；`SOFT_MAX_ARRAY_LENGTH = Integer.MAX_VALUE - 8`。所以普通 `add` 的 `prefGrowth = old >> 1` 给出 1.5 倍**向下取整**，容量序列是 10 → 15 → 22 → 33 → 49，而不是 10 → 15 → 22.5。

| 实现 | 增长策略 | 备注 |
| --- | --- | --- |
| Java `ArrayList` | 1.5 倍（`old + (old >> 1)`），首次 add 分配 10 | `addAll` 时若所需增长大于 1.5 倍，直接取 `minCapacity`，不浪费 |
| Java `Vector` | 2 倍，或构造时指定的 `capacityIncrement` 固定步长 | 固定步长会退化成 O(n²) 总搬移 |
| Java `ArrayDeque` | 环形数组；容量 < 64 时约 2 倍，之后约 1.5 倍（`grow(int)`） | 队列/栈首选，见 3.5 |
| Go `slice` | 旧容量 < 256 翻倍；≥ 256 按 `newcap += (newcap + 3*256) >> 2` 逼近，约 1.25 倍 | 最终按分配器 size class 向上取整，`cap` 常大于公式值（以 Go 1.18+ runtime 为准） |
| C++ `std::vector` | 实现定义；libstdc++ 约 2 倍，MSVC 约 1.5 倍 | 标准只要求均摊 O(1)，不规定倍率 |
| Python `list` | 约 1.125 倍 + 常数（`Objects/listobject.c#list_resize`） | 版本相关，倍率偏小以省内存 |

为什么 Java 选 1.5 而不是 2？一个常见的工程解释是**内存复用**：2 倍增长时，新容量恰好等于「之前所有已释放块之和 + 当前块」，旧块很难被后续分配复用；1.5 倍则有机会复用之前释放的块，降低碎片。这不是定理，具体分配器行为依赖实现，但方向是对的：倍率越大，空间浪费越多；倍率越接近 1，搬移越频繁。

**边界与代价**：

- `new ArrayList<>()` 是**懒分配**：构造时用共享空数组，第一次 `add` 才分配 10 个槽。`new ArrayList<>(0)` 则用另一个空数组常量，扩容走 `newLength(0, 1, 0) = 1`，之后 2、3、4、6、9……前几次几乎是线性增长。实测（反射读 `elementData.length`）：默认构造前 6 次 add 容量恒为 10；`new ArrayList<>(0)` 前 8 次为 1、2、3、4、6、6、9、9。批量写入时后者的复制次数远高于默认构造，是个真实的坑。
- `grow` 的溢出判断在 `newLength` 的 `prefLength < 0` 分支；`Integer.MAX_VALUE - 8` 是给某些 VM 留的头部空间，不是「最多只能存这么多」的硬限制。

**实践与追问**：能预估大小时一律 `new ArrayList<>(expectedSize)`；不能预估但知道下界时用 `ensureCapacity`。`ensureCapacity(n)` 在 `n <= 10` 且仍是默认空数组时什么都不做——不要指望它把容量「锁」在 n。

### 2.2 摊还 O(1)：聚合分析

**结论**：几何增长下，n 次尾部追加的总搬移量是 O(n)，所以**均摊**每次 O(1)；但**单次**最坏仍是 O(n)，并且扩容瞬间的延迟尖刺与内存峰值是真实存在的。

**机制（聚合分析）**：设倍率 r > 1，第 i 次扩容后的容量为 c_i = r^i·c_0，扩容时搬移 c_{i-1} 个元素。到容量 c_k 为止的总搬移为

```text
Σ_{i=1..k} c_{i-1} = c_0·(r^k - 1)/(r - 1) = (c_k - c_0)/(r - 1) ≤ c_k/(r - 1)
```

而 c_k ≤ r·n（n 为当前元素数），所以总搬移 ≤ n·r/(r-1)。r = 1.5 时上界约 3n（实测约 2.4n），r = 2 时约 2n；倍率越大总搬移越少、峰值内存越高，但无论 r 取常数，均摊都是 O(1)。若用固定步长 d，总搬移是 d·(1+2+…+n/d) = O(n²/d)，均摊 O(n)——这就是 `Vector(capacityIncrement)` 固定增量的风险。

按 JDK 21 公式模拟 100 万次尾插：扩容 29 次（不含首次分配），累计搬移约 243 万个引用，最终容量 1,215,487，均摊每次 add 搬移约 2.4 个引用。

**边界与代价**：摊还不等于「每次都快」。一次扩容要分配新数组 + 复制 + 旧数组等待回收，在 1 亿元素的表上是一次百毫秒级的停顿；对延迟敏感的服务（交易撮合、实时风控）应预分配或使用分块结构（chunked list），把 O(n) 的复制拆成多个 O(chunk) 的块分配。另外，摊还分析假设「只追加」；如果穿插删除，容量不会自动缩，均摊结论仍成立但内存账要另算。

**实践与追问**：面试里被问「ArrayList 添加元素的时间复杂度」，正确答法是「尾部追加均摊 O(1)，单次最坏 O(n)；中间插入 O(n)」，并主动补一句「扩容倍率决定均摊常数，1.5 倍的总搬移上界约 3n（实测约 2.4n）」。

### 2.3 缩容与内存保留

**结论**：`ArrayList` 删除元素**不会缩容**，只把被删槽位置 `null` 以便 GC 回收元素对象；容量会一直保留到显式 `trimToSize()` 或列表被回收。这是「内存泄漏」的常见来源，尤其是长生命周期的缓存/注册表。

**机制**：`ArrayList#fastRemove(Object[] es, int i)` 做两件事：`System.arraycopy` 把后缀左移一位，然后 `es[size = newSize] = null` 清空尾部槽。清空是必要的，否则数组仍强引用被删对象，GC 无法回收。但 `elementData.length` 不变——实测 1000 次 add 后容量 1234，删到只剩 10 个元素容量仍是 1234，`trimToSize()` 后才降到 10。

**边界与代价**：`trimToSize()` 会分配一个恰好大小的新数组并复制，O(n) 时间 + 一次分配；如果删完马上又长回来，这次复制纯属浪费。`subList` 的视图还持有父列表引用，长期缓存 `subList` 会导致整个大数组无法回收（详见 [List 深入](../backend/java/collections/arraylist-and-linkedlist.md)）。

**实践与追问**：长生命周期容器在「批量删除后长期不再增长」时 `trimToSize()`；短暂低谷不要裁。Go 里对应的是 `s = s[:0]` 保留底层数组、`slices.Clip(s)` 释放多余容量——语义与 Java 的 `clear()` / `trimToSize()` 一一对应。

### 2.4 初始容量与预估：省掉的是复制，不只是时间

**结论**：已知规模时预分配是最便宜的性能优化：它省掉 ⌈log₁.₅(n/10)⌉ 次数组复制与同样次数的数组分配，也避开扩容瞬间的双份内存峰值。

**机制**：从 10 增长到 n 需要的扩容次数是 ⌈log₁.₅(n/10)⌉；1000 个元素约 12 次，100 万元素 29 次。每次扩容复制当前全部元素，累计搬移约 2.4n（见 2.2 的实测口径）。写法上：一次拉 N 行用 `new ArrayList<>(N)`，已知下界用 `new ArrayList<>(lowerBound)`，复用长容器用 `clear()` + `ensureCapacity(N)`；流式收集注意 `stream.toList()` 返回不可变列表，需要可变实现时用 `Collectors.toCollection(ArrayList::new)`。

**边界与代价**：预分配是**立即分配**。`new ArrayList<>(1_000_000_000)` 会立刻尝试分配 4 GB 的引用数组（压缩指针），而不是等到装满；预估过大直接把内存打爆。另一个边界是 `ArrayList` 只存引用，`N` 个元素的实际内存是「数组 4N 字节 + N 个对象」，预分配只解决数组部分。

**实践与追问**：为什么 `HashMap` 的预分配要写 `new HashMap<>((int)(n / 0.75f) + 1)` 而 `ArrayList` 直接写 n？因为前者有负载因子，后者没有——这类「容量语义」问题在面试里常被用来区分「背过」和「想过」。

---

## 3. 链表：变体、哨兵与「O(1) 插入」的适用条件

### 3.1 三种基本变体

**结论**：单链表只有一个方向，双链表用两个指针换双向遍历与 O(1) 删除已知节点，循环链表把尾节点指回头部以消除「尾后为空」的特判。工程上选哪种，取决于「需不需要反向走」和「删除时是否只拿到当前节点」。

**机制**：

| 变体 | 节点字段 | 优点 | 代价 / 局限 |
| --- | --- | --- | --- |
| 单链表 | `val, next` | 每节点省一个指针；实现最简单 | 不能反向；删除节点需前驱 |
| 双链表 | `val, prev, next` | 可反向遍历；持有节点即可 O(1) 删除 | 每节点多一个指针（+4/8 B），维护两套链接 |
| 循环单链表 | `val, next`，尾指头 | 从任意节点可遍历全表；约瑟夫环天然 | 遍历需「回到起点」判停，易死循环 |
| 循环双链表 | `prev, next`，头尾互指 | 头尾操作都 O(1)，无 null 边界 | 同样要小心判停 |

**边界与代价**：双链表的 `prev` 不是免费的——它让「删除一个已知节点」从「找前驱 O(n)」变成 O(1)，但也让每次插入/删除多两次指针写、每个节点多 4~8 字节。单链表在「只追加、只正向扫」的场景（如日志、邻接表）更省。

**实践与追问**：Java 的 `LinkedList` 是**非循环双链表**，`first.prev == null`、`last.next == null`；Redis 的 `list` 早期是双链表（现在 quicklist 是 listpack 分块 + 双链表串联），正是为了兼顾「两端 O(1)」与「每元素内存开销」。

### 3.2 哨兵节点：把「头节点特判」从代码里删掉

**结论**：dummy（哨兵）节点的价值不是省一次判断，而是让「删除头节点」「在头前插入」「合并两条链」这些操作与其他位置**走同一段代码**，从而消灭一整类空指针与边界 bug。

**机制**：以「删除倒数第 N 个节点」为例，朴素写法要判断「删除的是不是头节点」；加一个 dummy 指向 head，快指针先走 N+1 步，再快慢同步，最后 `slow.next = slow.next.next`，头节点与其他节点完全同构：

```java
static Node removeNthFromEnd(Node head, int n) {
    Node dummy = new Node(0);
    dummy.next = head;
    Node fast = dummy, slow = dummy;
    for (int i = 0; i <= n; i++) fast = fast.next;   // fast 先走 n+1 步
    while (fast != null) { fast = fast.next; slow = slow.next; }
    slow.next = slow.next.next;
    return dummy.next;                                // 头可能被删，返回 dummy.next
}
// 时间 O(L)，空间 O(1)；n == L 时删的正是头节点，dummy 让这段代码无需特判
```

**边界与代价**：dummy 节点本身要分配一个对象（可忽略）；真正要小心的是**返回值**——必须返回 `dummy.next` 而不是 `head`，因为 `head` 可能已被删除。合并链表、分割链表、删除重复元素都用同一套路。哨兵还有「哨兵尾」变体：把 `tail.next` 指向一个哑节点，省掉「最后一段直接接上」的判断。

**实践与追问**：为什么很多实现用 `dummy = new ListNode(-1)` 而不是 `dummy = head`？因为后者在「删除 head」时会污染原链，且无法表达「空链表插入」。哨兵的核心是**让操作对象永远有前驱**。

### 3.3 Java `LinkedList` 的实现与「插入 O(1)」的真相

**结论**：「LinkedList 插入删除 O(1)」只在**已经持有节点引用**（迭代器、外部索引）或**操作两端**时成立；按索引 `add(i, e)` / `remove(i)` 要先 `node(i)`，定位 O(n) 把链接的 O(1) 抵消掉。

**机制**：`java.util.LinkedList` 用静态内部类 `Node<E> { E item; Node<E> next; Node<E> prev; }`，持有 `first`、`last`、`size`。`linkLast(E)` 在尾部接节点；`unlink(Node<E> x)` 改前驱的 `next` 与后继的 `prev`（头/尾则更新 `first`/`last`），并置空 `x.item/next/prev`（帮助 GC）。按索引取节点走 `node(int index)`：

```java
// OpenJDK 21: java.util.LinkedList#node(int)
Node<E> node(int index) {
    if (index < (size >> 1)) {          // 前半段从头走
        Node<E> x = first;
        for (int i = 0; i < index; i++) x = x.next;
        return x;
    } else {                            // 后半段从尾走
        Node<E> x = last;
        for (int i = size - 1; i > index; i--) x = x.prev;
        return x;
    }
}
```

`size >> 1` 的二分方向把平均步数从 n/2 降到 n/4，但仍是 O(n)。`LinkedList` 同时实现 `List` 与 `Deque`，所以 `addFirst/removeFirst/poll/offer` 都是 O(1)。

| 操作 | 真实复杂度 | 成立条件 |
| --- | --- | --- |
| `addFirst` / `addLast` / `offer` | O(1) | 总是 |
| `removeFirst` / `removeLast` / `poll` | O(1) | 总是 |
| `add(i, e)` / `remove(i)` | O(n) | `node(i)` 定位 O(n) |
| `remove(Object)` | O(n) | 先 `indexOf` 再 `unlink` |
| 迭代器 `it.remove()` / `it.add()` | O(1) | 迭代器已持有当前节点 |
| `get(i)` / `set(i, e)` | O(n) | `node(i)` |

**边界与代价**：JDK 21 起 `List` 通过 `SequencedCollection` 增加了 `addFirst/removeFirst/getFirst`，于是 `ArrayList` 也能调用 `addFirst`——但 `ArrayList#addFirst` 的实现就是 `add(0, element)`，O(n)。**接口统一了，复杂度没有统一**，这是 JDK 21 迁移代码时的新坑：`List<Integer> list = new ArrayList<>(); list.addFirst(1);` 编译通过，运行时却是一次头部搬移。

**实践与追问**：如果要按「值」快速删除，正确结构是 `HashSet` + 双链表（O(1) 定位 + O(1) 摘链），这正是 `LinkedHashMap`/LRU 的做法；如果只是队列，用 `ArrayDeque`（见 3.5）。

### 3.4 数组 vs 链表：完整对照

| 维度 | `ArrayList` | `LinkedList` |
| --- | --- | --- |
| `get(i)` / `set(i)` | O(1) | O(n)，平均 n/4 步 |
| 尾部 `add` | 均摊 O(1)，扩容时 O(n) | O(1)，每次分配节点 |
| 头部 `add` / `remove` | O(n) 搬移 | O(1) |
| 中间 `add(i)` / `remove(i)` | O(n) 搬移 | O(n) 定位 + O(1) 摘链 |
| 迭代器删除 | O(n)/次（搬移） | O(1)/次 |
| 顺序遍历 | 快，预取友好 | 慢 2~5 倍（本机 3.2 倍） |
| 随机访问 | 快（本机约 8000 倍于链表） | 极慢 |
| 每元素内存（压缩指针） | 约 4~6 B（含扩容空闲） | 约 24 B（含对象头） |
| 缓存局部性 | 好 | 差（指针追逐） |

**边界与代价**：这张表里最容易误读的是「中间插入」。`ArrayList` 的搬移是 `System.arraycopy`，常数极小；`LinkedList` 的「O(1) 摘链」前面还有一次 O(n) 定位。**只有当你已经站在那个位置（迭代器/节点引用）时，链表才赢**。而「按值删除」两者都是 O(n)，链表还要多一次随机访存。

**实践与追问**：面试官问「什么时候用 LinkedList」，不要答「频繁插入删除」；要答「持有节点/迭代器位置的两端或中间增删，且不做随机访问；或者需要 Deque 语义但不愿承担数组搬移」——后半句还会被 `ArrayDeque` 打脸，所以更准确的答案是「几乎不用，除非 API 要求 `List` 且确实在迭代器位置增删」。

### 3.5 工程结论：默认 `ArrayList`，队列用 `ArrayDeque`

**结论**：绝大多数业务场景用 `ArrayList`；需要队列/栈用 `ArrayDeque`；`LinkedList` 只在「必须实现 `List` + 高频在已知位置增删」时才有存在感。JDK 自己的 `ArrayDeque` 类注释就写着：作为栈比 `Stack` 快，作为队列比 `LinkedList` 快。

**机制**：`ArrayDeque` 是**环形数组**，`head`/`tail` 下标循环移动，扩容时 `grow(int)` 分配更大的数组，并把「被环绕的第一段」整体滑到新数组末尾，拼成一段连续区间。它没有节点分配、没有指针追逐，两端操作均摊 O(1)，内存是一条连续引用数组。

| 需求 | 首选 | 理由 |
| --- | --- | --- |
| 随机访问、遍历、批量读 | `ArrayList` | 连续内存 + O(1) 下标 |
| 队列 / BFS / 滑动窗口 | `ArrayDeque` | 环形数组，两端 O(1)，无节点开销 |
| 栈 | `ArrayDeque` | 比遗留的 `Stack` 快，且不继承 `Vector` 的锁 |
| 按值 O(1) 查找 + 有序删除 | `LinkedHashMap` | 哈希定位 + 双链表顺序 |
| 有序集合 / 范围查询 | `TreeMap` / `ConcurrentSkipListMap` | 平衡树/跳表绕开链表 O(n) 查找 |
| 优先队列 | `PriorityQueue` | 数组存二叉堆，`peek` O(1)、`poll` O(log n) |
| 磁盘上的有序数据 | B+ 树（数据库） | 页式 I/O，节点大小匹配磁盘页 |

**边界与代价**：`ArrayDeque` 不允许 `null`，且没有 `get(i)`——它不是 `List`。`LinkedList` 的唯一不可替代场景是「需要 `List` 接口 + 在迭代器位置 O(1) 增删 + 不做随机访问」，例如某些编辑器缓冲区；即便如此，也要先证明 `ArrayList` 的搬移真的是瓶颈。

**实践与追问**：跳表、平衡树、B+ 树如何绕开链表弱点？它们都在链表之上加**索引**：跳表加多级指针（期望 O(log n)，见 [跳表与 Redis 有序集合](../redis/skiplist-and-sorted-set.md)），平衡树用旋转维持高度 O(log n)，B+ 树把节点做成「一页多个 key」以匹配磁盘 I/O。数组侧的对应技巧是**隐式树**：二叉堆用 `2i+1/2i+2` 下标寻址，不需要任何指针。

---

## 4. 双指针四类：对撞、快慢、原地移除、合并

双指针不是一种算法，而是四类「用两个下标/引用把 O(n²) 降到 O(n)」的模板。它们的共同前提是：**其中一个指针的移动方向可以被证明是安全的**——要么数据有序，要么目标函数单调，要么「已处理区间」不变式成立。

| 类型 | 指针初始化 | 移动规则 | 典型题 | 前提 |
| --- | --- | --- | --- | --- |
| 对撞 | `l=0, r=n-1` | 根据 `a[l]+a[r]` 或高度移动一侧 | 有序两数之和、盛水容器、接雨水 | 有序 / 单调性 |
| 快慢 | 同起点或 `slow=head, fast=head` | 快指针每次 2 步 | 判环、找中点、环入口、倒数第 N | 链表/序列可前进 |
| 原地移除 | `write=0` 扫 `read` | 满足条件才写 | 移除元素、去重、移动零 | 「写指针不越过读指针」 |
| 合并 | 两路各自 `i/j` | 取较小者 | 合并有序数组/链表、归并排序 | 两路有序 |

### 4.1 对撞指针：有序性给出「移动哪一侧」的证明

**结论**：对撞指针的正确性来自「排除法」——每次移动都能证明被排除的那一侧不可能产生更优解。两数之和靠有序性，盛水容器靠「短边决定高度」，接雨水靠「左右最大值中较小者决定当前格水位」。

**机制（有序两数之和）**：`l` 指向最小值、`r` 指向最大值。若 `a[l]+a[r] < target`，则 `a[l]` 与任何 `r' <= r` 相加都更小，`l` 可以安全右移；反之 `r` 左移。

```java
static int[] twoSumSorted(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l < r) {
        int s = a[l] + a[r];
        if (s == target) return new int[]{l, r};
        if (s < target) l++; else r--;
    }
    return new int[]{-1, -1};
}
// 时间 O(n)，空间 O(1)；要求数组升序且答案唯一或任取一组
```

**机制（盛水容器）**：面积 = `(r-l) * min(h[l], h[r])`。移动较高的一侧，宽度必然减小、高度受限于短边不会增大，所以不可能得到更优解；只有移动短边才可能提高 `min`。

```java
static long maxArea(int[] h) {
    int l = 0, r = h.length - 1;
    long best = 0;
    while (l < r) {
        best = Math.max(best, (long) (r - l) * Math.min(h[l], h[r]));
        if (h[l] < h[r]) l++; else r--;      // 移动短边
    }
    return best;
}
// 时间 O(n)，空间 O(1)；乘法必须用 long：1e9 * 1e9 = 1e18 > int
```

**机制（接雨水）**：维护 `leftMax`、`rightMax`。当 `h[l] < h[r]` 时，`l` 处的水位由 `leftMax` 决定（右侧一定有比 `h[l]` 高的柱子兜底），于是 `water += leftMax - h[l]` 后右移；对称处理右侧。

```java
static long trap(int[] h) {
    int l = 0, r = h.length - 1, leftMax = 0, rightMax = 0; long water = 0;
    while (l < r) {
        if (h[l] < h[r]) {
            leftMax = Math.max(leftMax, h[l]);
            water += leftMax - h[l];
            l++;
        } else {
            rightMax = Math.max(rightMax, h[r]);
            water += rightMax - h[r];
            r--;
        }
    }
    return water;
}
// 时间 O(n)，空间 O(1)；water 用 long，避免 n × 最大高度 超过 int；空数组返回 0（while 不进入）
```

**边界与代价**：对撞指针要求**有序**或**可比较的单调性**。无序数组的两数之和不能这样解，要改用哈希表（O(n) 空间）；`maxArea` 的证明依赖「高度取 min」，换成「高度取 max」就不成立。`trap` 的 `leftMax - h[l]` 在 `h[l]` 为负时会出现负水位，题目保证高度非负，工程数据要先校验。

**实践与追问**：为什么 `trap` 的双指针不需要额外数组，而单调栈需要 O(n) 空间？因为双指针只维护「两侧最大值」，而单调栈维护的是「尚未确定右边界的柱子」。两种解法都要会，面试追问常问「如果要求输出每格水量而不是总和」。

### 4.2 快慢指针：判环、中点与环入口的数学

**结论**：快慢指针把「是否存在环」变成「两个速度不同的点是否相遇」，把「环入口」变成一道一次方程；它不需要哈希表，空间 O(1)，是链表题的默认解法。

**机制（判环与找入口）**：设头到入口距离为 `a`，入口到相遇点距离为 `b`，环长为 `C`。慢指针走了 `a+b`，快指针走了 `a+b+kC`（多绕了 k 圈），且快指针速度是慢的 2 倍：

```text
2(a + b) = a + b + kC
=> a + b = kC
=> a = kC - b = (k-1)C + (C - b)
```

也就是说：**从头出发走 a 步**与**从相遇点出发走 C-b 步**会同时到达入口。于是相遇后把其中一个指针放回头部，两者同速前进，再次相遇处就是入口。

```mermaid
flowchart LR
    H["head"] -->|"a 步"| E["环入口"]
    E -->|"b 步"| M["相遇点"]
    M -->|"C-b 步"| E
    H -.->|"相遇后同速 a 步"| E
    M -.->|"同速 C-b 步"| E
```

```java
static Node detectCycle(Node head) {
    Node slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {                 // 第一次相遇
            Node p = head;
            while (p != slow) {             // 同速前进，必在入口相遇
                p = p.next;
                slow = slow.next;
            }
            return p;
        }
    }
    return null;                            // 无环
}
// 时间 O(n)，空间 O(1)；fast 先判 null 再取 next，缺一不可
```

**机制（找中点）**：`slow` 一步、`fast` 两步。按 `while (fast != null && fast.next != null)` 的写法，奇数长度时 `fast` 停在最后一个节点、`slow` 正好是中点；偶数长度时 `fast` 停在 `null`、`slow` 是后半段的第一个节点。若想要「前半段末尾」，把条件改成 `fast.next != null && fast.next.next != null`——写之前先明确要哪一个。

**边界与代价**：

- `while (fast != null && fast.next != null)` 的顺序不能反：先判 `fast != null` 才能安全访问 `fast.next`。
- 单节点自环：`head.next = head`，第一轮 `slow == fast == head`，入口就是 head，代码能正确处理。
- 环入口推导假设快指针速度恰为 2 倍；若是 3 倍，方程要重写成 `3(a+b) = a+b+kC`，不能直接套 `a=(k-1)C+(C-b)`——面试只考 2 倍，但别把结论当通用公式。

**实践与追问**：找中点常用于归并排序链表版、回文链表（找中点 + 反转后半 + 比较）；判环常用于「检测重复状态」（如快乐数、函数图）。追问「为什么快指针不会跳过慢指针」：在环内两者距离每轮缩小 1，必然在有限步内相等。

### 4.3 原地移除：写指针永远不越过读指针

**结论**：原地删除类题目的统一模板是「读指针扫描、写指针只在保留时前进」，不变式是 `write <= read` 且 `[0, write)` 永远是已处理的正确答案。只要守住这个不变式，就不会写坏还没读的数据。

**机制（移除元素）**：

```java
static int removeElement(int[] a, int val) {
    int k = 0;
    for (int x : a) {
        if (x != val) a[k++] = x;    // 先读后写，k <= 当前下标
    }
    return k;                        // 前 k 个是保留元素，顺序不变
}
// 时间 O(n)，空间 O(1)；全等于 val 时 k=0，空数组也正确
```

**机制（去重，有序数组）**：`slow` 指向最后一个已保留元素，`fast` 扫描；`nums[fast] != nums[slow]` 时才 `nums[++slow] = nums[fast]`。返回 `slow+1`。**机制（移动零）**：先按「非零」做一次原地压缩，再把 `[k, n)` 填 0；或者用交换版保持非零元素的相对顺序。

**边界与代价**：

- 「移除元素」的交换版（把要删的与末尾交换）会打乱顺序，但只需 O(n) 且移动次数最少；稳定版必须用写指针压缩。题目若要求「保持相对顺序」，不能用交换版。
- 去重时若允许「最多重复两次」，把判断改成 `nums[fast] != nums[slow-1]`，模板不变。
- 原地算法最怕「写指针追上读指针之前就覆盖」：只要写指针只在读指针之后写入，且每次写的是已读过的值，就安全。反过来，从后往前写（合并两个有序数组）时要不变量反向：`write >= read`。

**实践与追问**：为什么 `moveZeroes` 不能直接 `for` 里 `swap` 到前面？可以，但交换版在「大量零」时交换次数多；写指针版每个元素只写一次。面试里两种都接受，要能说出取舍。

### 4.4 合并：从后往前，避免覆盖

**结论**：合并两个有序数组时，若目标数组就是其中一个（`nums1` 尾部有足够空位），必须**从后往前**写，否则会覆盖尚未比较的元素；合并两个链表则用 dummy 节点从前往后接，天然不覆盖。

**机制（数组，从后往前）**：

```java
static void mergeSorted(int[] nums1, int m, int[] nums2, int n) {
    int i = m - 1, j = n - 1, w = m + n - 1;
    while (j >= 0) {                       // nums2 先耗尽即可结束
        if (i >= 0 && nums1[i] > nums2[j]) nums1[w--] = nums1[i--];
        else nums1[w--] = nums2[j--];
    }
}
// 时间 O(m+n)，空间 O(1)；i < 0 时剩余的全是 nums2，继续搬
```

**机制（链表）**：dummy + `tail`，每次接较小的节点，最后把未耗尽的一条整段接上：

```java
static Node merge(Node a, Node b) {
    Node dummy = new Node(0), tail = dummy;
    while (a != null && b != null) {
        if (a.v <= b.v) { tail.next = a; a = a.next; }
        else            { tail.next = b; b = b.next; }
        tail = tail.next;
    }
    tail.next = (a != null) ? a : b;       // 剩余段直接接，无需逐个复制
    return dummy.next;
}
// 时间 O(m+n)，空间 O(1)（只改指针，不新建节点）
```

**边界与代价**：

- 数组版循环条件写 `while (j >= 0)` 而不是 `while (i >= 0 && j >= 0)`：`nums2` 耗尽后 `nums1` 剩余部分已在正确位置，不用再搬；反过来写会多一次判断甚至越界。
- 相等时取 `<=` 还是 `<` 决定稳定性：先取左边（`<=`）保持稳定。
- 链表合并若要求「不修改原链表」，必须新建节点，空间变 O(m+n)。
- k 路合并不能用两两双指针，要用最小堆（O(N log k)），见 [堆与 Top K](heap-and-top-k.md)。

**实践与追问**：归并排序的 `merge` 就是这套逻辑；区别是要先复制左半段到临时数组，再从后往前或从前往后合并。为什么归并排序稳定？因为相等时优先取左边。

---

## 5. 滑动窗口：模板、单调性前提与反例

滑动窗口是「双指针 + 区间聚合量」的特化：右指针负责扩张、左指针负责收缩，窗口内维护一个可增量更新的量（和、计数、最大频率）。它的正确性依赖一个前提：**窗口的可行性关于区间长度/端点单调**。这个前提不成立时，滑窗会给出错误答案——这是本节最值得记住的一句话。

### 5.1 定长窗口

**结论**：定长窗口最简单：先填满 k 个，然后每右移一步「进一个、出一个」，全程 O(n)。

```java
static int maxSumK(int[] a, int k) {
    int sum = 0;
    for (int i = 0; i < k; i++) sum += a[i];
    int best = sum;
    for (int i = k; i < a.length; i++) {
        sum += a[i] - a[i - k];
        best = Math.max(best, sum);
    }
    return best;
}
// 时间 O(n)，空间 O(1)；k > n 或 k <= 0 需调用方保证
```

**边界与代价**：`k > n` 时上面的 `for (int i = 0; i < k; i++)` 会越界，必须先校验；`k == 0` 返回 0 还是无意义，取决于题目。窗口和的增量更新对「加/减可逆」的聚合量成立，最大值/最小值不能这样增量（要用单调队列，见 [栈、队列与单调结构](stack-queue-and-monotonic-structures.md)）。

**实践与追问**：窗口和超过 `int` 时把 `sum` 换成 `long`；「字符串的排列」这类题把「和」换成「字符计数数组」，定长窗口的模板不变。

### 5.2 变长窗口：收缩条件写在 while 里

**结论**：变长窗口的模板是「右指针扩张 → while (窗口不满足/满足) 收缩左指针 → 更新答案」。收缩条件用 `while` 而不是 `if`，因为一次扩张可能需要连续收缩多次。

```java
// 长度最小的子数组：和 >= target（数组元素均为正）
static int minLenAtLeast(int[] a, int target) {
    int left = 0, sum = 0, best = Integer.MAX_VALUE;
    for (int right = 0; right < a.length; right++) {
        sum += a[right];
        while (sum >= target) {              // 满足条件就尽量缩
            best = Math.min(best, right - left + 1);
            sum -= a[left++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
// 时间 O(n)（每个元素进出窗口各一次），空间 O(1)；要求 target > 0 且元素为正，否则见 5.3
```

**机制**：每个元素最多被 `right` 加一次、被 `left` 减一次，所以总操作 O(n)。收缩用 `while` 保证「以当前 right 结尾的最短可行窗口」被完整枚举。

**边界与代价**：`left` 不能越过 `right`——当单元素就满足条件时，收缩后 `left == right+1`，下一轮 `right++` 前窗口为空；模板里 `sum` 同步减到 0，不会负。若在收缩后还要用 `a[left]`，必须先判 `left <= right`。`target <= 0` 时这个模板会一路减到数组越界（`0 >= 0` 恒真），必须在入口特判；含负数时滑窗本身也不成立，见 5.3。

### 5.3 单调性前提：有负数时为什么不能滑窗

**结论**：滑窗要求「右端点固定时，左端点越靠右，窗口越不可行」这类单调性。数组含负数时，扩张右端点可能让和**下降**，收缩左端点也可能让和**上升**，单调性被破坏，滑窗会漏掉最优解。

**机制（反例）**：`nums = [-2, 1, 2, -1, 2]`，求「和 ≥ 3 的最长子数组」。真实答案是下标 1~4，长度 4（和 = 4）。标准滑窗（收缩到「再缩就不满足」为止）会得到 3：

```java
static int longestSumAtLeastK(int[] a, int k) {   // 有负数时错误
    int left = 0, sum = 0, best = 0;
    for (int right = 0; right < a.length; right++) {
        sum += a[right];
        while (left <= right && sum - a[left] >= k) sum -= a[left++];
        if (sum >= k) best = Math.max(best, right - left + 1);
    }
    return best;
}
// a = [-2,1,2,-1,2], k = 3：返回 3，正确答案 4
```

错误根源：`-2` 让窗口和长期偏低，左指针一路右移；当右侧补回 `2` 时，窗口已经丢掉了左边的 `1`，无法再拼出 `[1,2,-1,2]`。**滑窗只记得「当前窗口」，不记得「历史最优前缀」**。

有负数时的正确解法：

| 目标 | 方法 | 复杂度 |
| --- | --- | --- |
| 最长子数组和 ≥ k（可负） | 前缀和 + 单调栈/二分（找最小前缀） | O(n log n) 或 O(n) |
| 最短子数组和 ≥ k（可负） | 前缀和 + 单调队列 | O(n) |
| 最大子数组和（可负） | Kadane / 前缀和最小前缀 | O(n) |
| 子数组和等于 k（可负） | 前缀和 + 哈希表计数 | O(n) |

**边界与代价**：即使元素全为正，滑窗也只能求「和/计数」这类可增量、单调的量；「窗口内最大值」需要单调队列，「窗口内不同元素个数」需要哈希计数。判断能否滑窗，先问「窗口收缩时，可行性是否只会变差（或只会变好）」。

**实践与追问**：Kadane 算法其实是「以 i 结尾的最大和」的 DP，`cur = max(a[i], cur + a[i])`；它不需要窗口，因为最优子结构是「要不要接上前一个」。面试常把「最大子数组和」和「最长子数组和 ≥ k」混着问，后者有负数时是前缀和 + 二分，不是滑窗。

### 5.4 最长无重复子串

**结论**：维护 `[left, right]` 内字符不重复；右端字符上次出现位置 `last[c] >= left` 时，`left` 跳到 `last[c]+1`。用长度 128 的数组代替 `HashMap`，常数更小。

```java
static int longestUnique(String s) {
    int[] last = new int[128];
    Arrays.fill(last, -1);
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (last[c] >= left) left = last[c] + 1;   // 只跳，不回退
        last[c] = right;
        best = Math.max(best, right - left + 1);
    }
    return best;
}
// 时间 O(n)，空间 O(字符集大小)；空串返回 0
```

**边界与代价**：`left` 只能单调右移，所以用 `if` 而不是 `while`——重复字符只可能有一个「冲突源」，跳到它之后即可。`char` 是 UTF-16 码元，对 BMP 之外的字符（emoji）会拆成两个代理项；若要按码点处理，用 `codePointAt` 并把数组扩到 65536 或用 `HashMap<Integer,Integer>`。

**实践与追问**：字符集固定且很小时（DNA 的 4 种碱基）数组比哈希快一个常数级；追问「最多替换 k 个字符得到最长重复子串」时，窗口内维护「最大频率」，收缩条件变成 `窗口长度 - maxFreq > k`。

### 5.5 最小覆盖子串：need / missing 两个计数器

**结论**：用 `need[128]` 记录目标字符缺口，`missing` 记录「还差多少个字符（含重复）」；右扩时缺口减到 0 就记录答案并左缩，左缩到缺口重新变正为止。完整推导与 Unicode/大规模字符集优化见 [字符串算法](string-algorithms.md)，这里只保留骨架。

**机制**：右扩时若 `need[c]-- > 0`（该字符原本还缺），`missing--`；当 `missing == 0` 时窗口已覆盖 `t`，记录长度并左缩，左缩时若 `need[c]++ == 0`（归还后从 0 变正），`missing++`。`need[c]` 为负数表示窗口内该字符「多余」，这是把「需求」与「富余」用同一个数组表达的关键技巧。

**边界与代价**：`t` 为空时 `missing == 0`，内层 `while` 会在第一个字符就记录长度 1 的窗口，语义上应返回空串——调用方要先判空。字符集大于 128（中文、emoji）时把数组换成 `HashMap<Character,Integer>`，或先做码点映射。

**实践与追问**：追问「`missing` 为什么记总数而不是种类数」——因为窗口收缩时要逐字符归还，按个数才能与 `need` 的增减严格对应；若要按种类计，得再维护一个「已满足种类数」，复杂度不变但常数更大。

---

## 6. 前缀和与差分：把区间操作降到 O(1)

### 6.1 一维前缀和

**结论**：预处理 `pre[i+1] = pre[i] + a[i]` 后，任意区间和 `sum(l..r) = pre[r+1] - pre[l]`，单次查询 O(1)；代价是 O(n) 预处理与 O(n) 额外空间，且**只适用于可逆运算**（加法、异或），不适用于最大值/最小值。

```java
static long[] prefix(long[] a) {
    long[] p = new long[a.length + 1];
    for (int i = 0; i < a.length; i++) p[i + 1] = p[i] + a[i];
    return p;
}
static long rangeSum(long[] p, int l, int r) {   // 闭区间 [l, r]
    return p[r + 1] - p[l];
}
// 预处理 O(n)，查询 O(1)，空间 O(n)；用 long 防溢出
```

**边界与代价**：下标要统一——`pre` 长度 `n+1`，`pre[0]=0` 是空前缀，这样 `l=0` 也不用特判。`int` 前缀和在 n × 值域超过 2³¹ 时溢出，必须 `long`；如果题目保证 `int` 范围，返回时再窄化。前缀和不能支持「边改边查」——那是树状数组/线段树的领域。

**实践与追问**：「子数组和等于 k」用 `HashMap<前缀和, 出现次数>`，边扫边查 `pre - k`；追问「为什么前缀和不能求区间最大值」见 6.4 的可逆性讨论。

### 6.2 二维前缀和

**结论**：二维前缀和用容斥原理：`pre[i+1][j+1] = pre[i][j+1] + pre[i+1][j] - pre[i][j] + m[i][j]`；查询子矩阵 `(r1,c1)..(r2,c2)` 是四个角的两加两减。

```java
static int[][] prefix2D(int[][] m) {
    int R = m.length, C = m[0].length;
    int[][] p = new int[R + 1][C + 1];
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++)
            p[i + 1][j + 1] = p[i][j + 1] + p[i + 1][j] - p[i][j] + m[i][j];
    return p;
}
static int rectSum(int[][] p, int r1, int c1, int r2, int c2) {
    return p[r2 + 1][c2 + 1] - p[r1][c2 + 1] - p[r2 + 1][c1] + p[r1][c1];
}
// 预处理 O(R*C)，查询 O(1)；同样注意 int 溢出，值大时换 long
```

**边界与代价**：四个角的下标最易错：`p[r2+1][c2+1] - p[r1][c2+1] - p[r2+1][c1] + p[r1][c1]`，减的是「上方整行」与「左侧整列」，加回重复减的左上角。空矩阵要提前返回，`m[0].length` 在 `m.length == 0` 时会抛异常。

**实践与追问**：只有「一次预处理、多次矩形查询」才值得建二维前缀和；查询次数是 1 时直接双重循环更快，也更省 O(R·C) 内存。

### 6.3 差分数组：区间加，最后还原

**结论**：差分数组把「区间 [l, r] 全体加 v」变成 `diff[l] += v; diff[r+1] -= v` 两次 O(1) 操作，最后做一次前缀和还原。适合「多次区间修改、最后一次查询」的场景；如果修改与查询交替，要用树状数组/线段树。

```java
static int[] rangeAdd(int n, int[][] ops) {   // ops: {l, r, v}，闭区间
    int[] diff = new int[n + 1];              // 多一个位置放 r+1
    for (int[] op : ops) {
        int l = op[0], r = op[1], v = op[2];
        diff[l] += v;
        diff[r + 1] -= v;
    }
    int[] a = new int[n];
    int cur = 0;
    for (int i = 0; i < n; i++) {
        cur += diff[i];
        a[i] = cur;
    }
    return a;
}
// 每次区间加 O(1)，还原 O(n)，空间 O(n)；r+1 == n 时写到 diff[n]，不会越界
```

**边界与代价**：`diff` 要开 `n+1`，否则 `r == n-1` 时 `r+1 == n` 越界。差分只支持「加法」这类可逆且可累加的修改；区间赋值、区间乘需要更复杂的数据结构。二维差分同理：四个角 `+v/-v`，最后二维前缀和还原。

**实践与追问**：差分与「前缀和的逆运算」是同一件事的两面：对 `a` 做差分得 `d`，对 `d` 做前缀和得 `a`。面试问「航班预订统计」「拼车」都是差分模板。

### 6.4 前缀积、前缀异或：可逆性决定能不能用

**结论**：前缀技巧的本质是「用可逆运算把区间聚合变成两个前缀的逆运算」。加法可逆（减）、异或可逆（再异或一次）、乘法在**无零且模意义下可逆**时可逆；最大值/最小值不可逆，所以不能用前缀 max 求任意区间 max（要用稀疏表/线段树）。

| 运算 | 区间公式 | 前提 | 失效场景 |
| --- | --- | --- | --- |
| 加法 | `pre[r+1] - pre[l]` | 无 | 溢出（用 long） |
| 异或 | `pre[r+1] ^ pre[l]` | 无（异或是自己的逆） | 无 |
| 乘法 | `pre[r+1] / pre[l]` | 无零，且除法精确 | 有 0 直接失效；模运算需逆元 |
| 最大值 | 不能由两个前缀相减得到 | — | 任意区间 max 要用 RMQ |

**机制（前缀异或）**：`pre[i+1] = pre[i] ^ a[i]`，因为 `x ^ x = 0`、`x ^ 0 = x`，所以 `a[l] ^ ... ^ a[r] = pre[r+1] ^ pre[l]`。这常用于「找出唯一出现奇数次的数」「子数组异或和等于 k」（配合哈希表计数）。

**边界与代价**：前缀积在有 0 时完全失效——0 之后的前缀全变 0，除法也无法还原；负数乘积的符号还要单独处理。模意义下的前缀积要求模数为质数且元素与模互质，否则逆元不存在。工程上遇到「乘积/最大值」的区间查询，直接上线段树，别硬套前缀。

**实践与追问**：「子数组异或和等于 k」是「前缀异或 + 哈希计数」的模板题，比前缀和更稳（异或没有溢出）；追问「有 0 的区间乘积」时，要维护零的个数和前缀非零积，不能直接除。

---

## 7. 典型题解构：六道题的边界拆解

每题只给「思路 → 复杂度 → 易错点」，不贴完整题面；代码均为可运行片段的核心逻辑（已在 JDK 21 下用断言自测）。

### 7.1 三数之和：排序 + 固定一位 + 对撞

**思路**：先排序；枚举 `i` 作为最小值，在 `i+1..n-1` 上用对撞指针找 `nums[l]+nums[r] = -nums[i]`。排序带来的单调性是对撞的前提。

**复杂度**：时间 O(n²)（外层 n × 内层 n），空间 O(log n)（排序栈）~O(n)（取决于排序实现）。

**易错点**：

- `i` 去重：`if (i > 0 && nums[i] == nums[i-1]) continue;`，不能写成 `nums[i] == nums[i+1]`（会漏解）。
- `l`/`r` 去重：命中后要跳过所有相同值，再同时移动；只跳一边会重复。
- 剪枝：`nums[i] > 0` 时后面全正，直接 `break`。
- 结果去重不能靠 `Set<List<Integer>>` 兜底：同一组数可能以不同顺序出现，`List.equals` 与顺序有关，必须先排序每组才能去重，反而更慢；正确做法是排序后用指针跳过。

```java
static List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> res = new ArrayList<>();
    for (int i = 0; i + 2 < nums.length; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        if (nums[i] > 0) break;
        int l = i + 1, r = nums.length - 1;
        while (l < r) {
            int s = nums[i] + nums[l] + nums[r];
            if (s < 0) l++;
            else if (s > 0) r--;
            else {
                res.add(List.of(nums[i], nums[l], nums[r]));
                while (l < r && nums[l] == nums[l + 1]) l++;
                while (l < r && nums[r] == nums[r - 1]) r--;
                l++; r--;
            }
        }
    }
    return res;
}
// 时间 O(n²)，空间 O(log n)（不含结果）
```

### 7.2 环形链表入口：快慢相遇 + 同速再走

**思路**：4.2 的数学推导；相遇后一个指针回头部，同速前进，相遇点即入口。

**复杂度**：时间 O(n)，空间 O(1)。

**易错点**：`fast`/`fast.next` 判空顺序；无环时返回 null；自环（`head.next == head`）时第一轮就相遇，入口是 head，代码天然正确。

### 7.3 合并两个有序链表：dummy + 尾指针

**思路**：dummy 节点统一「头插」与「空链」两种边界；每次接较小节点，最后整段接剩余。

**复杂度**：时间 O(m+n)，空间 O(1)（原地改指针）。

**易错点**：返回 `dummy.next` 而非 `head`；`tail.next = (a != null) ? a : b` 不能漏；相等时取 `<=` 保证稳定。

### 7.4 区间合并：按起点排序，维护当前区间右端

**思路**：按左端点升序排序；遍历时若 `cur[0] > last[1]` 则不相交、开新区间，否则 `last[1] = max(last[1], cur[1])`。

**复杂度**：时间 O(n log n)（排序），空间 O(n)（结果）/O(log n)（排序栈）。

**易错点**：

- 相交条件是 `cur[0] <= last[1]`，用 `<` 会把「端点相接」的区间当成不相交（题目通常认为 `[1,2]` 与 `[2,3]` 可合并）。
- 合并后右端要取 `max`，不能直接赋 `cur[1]`——当前区间可能被完全包含。
- 输入为空要返回空数组；Java 的 `int[][]` 排序用 `Comparator.comparingInt(x -> x[0])`。

```java
static int[][] mergeIntervals(int[][] in) {
    Arrays.sort(in, Comparator.comparingInt(x -> x[0]));
    List<int[]> out = new ArrayList<>();
    for (int[] cur : in) {
        if (out.isEmpty() || out.get(out.size() - 1)[1] < cur[0]) out.add(cur);
        else out.get(out.size() - 1)[1] = Math.max(out.get(out.size() - 1)[1], cur[1]);
    }
    return out.toArray(new int[0][]);
}
// 时间 O(n log n)，空间 O(n)（结果数组）
```

### 7.5 旋转数组：三次反转

**思路**：`k %= n` 后，整体反转 → 反转前 k 个 → 反转后 n-k 个。相当于把后 k 个搬到前面且保持各自顺序。

**复杂度**：时间 O(n)，空间 O(1)；额外数组法是 O(n) 空间但更直观。

**易错点**：`k` 可能大于 `n`（先取模）、可能为负（加 `n`）、`n == 0` 要直接返回（否则 `k %= 0` 抛异常）；反转区间是闭区间 `[i, j]`，循环条件 `i < j`。

```java
static void rotate(int[] a, int k) {
    int n = a.length;
    if (n == 0) return;
    k %= n;
    if (k < 0) k += n;
    reverse(a, 0, n - 1);
    reverse(a, 0, k - 1);
    reverse(a, k, n - 1);
}
static void reverse(int[] a, int i, int j) {
    while (i < j) { int t = a[i]; a[i++] = a[j]; a[j--] = t; }
}
// 时间 O(n)，空间 O(1)
```

### 7.6 螺旋矩阵：四条边界 + 单行/单列保护

**思路**：维护 `top/bottom/left/right`，按「右→下→左→上」走一圈后收缩边界；每走完一条边检查边界是否交叉，避免单行/单列时重复输出。

**复杂度**：时间 O(m·n)（每个元素访问一次），空间 O(1)（不含结果）。

**易错点**：

- 下边走完后 `top++`，此时若 `top > bottom` 不能再走「左」，否则单行矩阵会重复；左边同理要判 `left > right`。
- 空矩阵 `m.length == 0` 或 `m[0].length == 0` 要提前返回。
- 边界收缩的顺序固定：右→下→左→上，每段都是闭区间。

```java
static List<Integer> spiral(int[][] m) {
    List<Integer> res = new ArrayList<>();
    if (m.length == 0 || m[0].length == 0) return res;
    int top = 0, bottom = m.length - 1, left = 0, right = m[0].length - 1;
    while (top <= bottom && left <= right) {
        for (int j = left; j <= right; j++) res.add(m[top][j]);
        top++;
        for (int i = top; i <= bottom; i++) res.add(m[i][right]);
        right--;
        if (top <= bottom) {
            for (int j = right; j >= left; j--) res.add(m[bottom][j]);
            bottom--;
        }
        if (left <= right) {
            for (int i = bottom; i >= top; i--) res.add(m[i][left]);
            left++;
        }
    }
    return res;
}
// 时间 O(m*n)，空间 O(1)（不含结果）
```

---

## 8. 边界与翻车清单

这一节按「症状 → 根因 → 修法」组织，来自上面代码的实测断言与常见边界错误。

### 8.1 空数组 / 单元素 / 空链表

| 场景 | 症状 | 修法 |
| --- | --- | --- |
| `trap(new int[]{})` | 若先取 `h[0]` 会越界 | 双指针版本天然返回 0；其他版本先判 `n < 2` |
| `rotate(a, k)` 且 `n == 0` | `k %= 0` 抛 `ArithmeticException` | 先判 `n == 0` 返回 |
| `removeNthFromEnd(head, 1)` 单节点 | 结果为 null，调用方未判空会 NPE | dummy + 返回 `dummy.next`，调用方按可能为空处理 |
| 最小覆盖子串 `t` 为空 | 返回长度 1 的窗口而非空串 | 入口判 `t.isEmpty()` |
| 快慢指针单节点无环 | `fast.next` NPE | 循环条件 `fast != null && fast.next != null` |

### 8.2 int 溢出：mid、面积、前缀和

| 位置 | 错误写法 | 正确写法 | 说明 |
| --- | --- | --- | --- |
| 二分中点 | `(lo + hi) / 2` | `lo + (hi - lo) / 2` 或 `(lo + hi) >>> 1` | `lo+hi` 超过 2³¹-1 变负；JDK 的 `Arrays#binarySearch0` 用 `>>> 1` |
| 盛水面积 | `(r-l) * Math.min(h[l], h[r])`（int） | 先转 `long` | 1e9 × 1e9 = 1e18，int 溢出成负数 |
| 前缀和 | `int[] pre` | `long[] pre` | n × 值域 > 2³¹ 时溢出 |
| 数组长度 / 容量估算 | `n * m` 用 int | 先转 long 或先除后乘 | 例如 `m * n` 超过 2³¹ 时分配大小算错 |

实测 `lo = 1_500_000_000`、`hi = 2_000_000_000` 时，`(lo + hi) / 2` 得到 **-397,483,648**，`(lo + hi) >>> 1` 得到 **1,750,000,000**。注意 `lo + (hi - lo) / 2` 在 `lo` 为负、`hi` 很大时仍可能溢出（`hi - lo` 超界），所以更稳妥的是 `(lo + hi) >>> 1`（要求 `lo, hi` 非负）或 `long` 中转。

### 8.3 链表尾节点与哨兵

| 场景 | 症状 | 修法 |
| --- | --- | --- |
| 遍历到最后一个节点 | `cur = cur.next` 后访问 `cur.val` NPE | 循环条件 `while (cur != null)`；取 `next` 前判空 |
| 删除尾节点 | `prev.next = null` 忘了，尾还指着旧节点 | 用 `unlink` 式的「前驱 + 后继」同时改 |
| 合并链表剩余段 | 逐节点复制，末尾多一个 null | `tail.next = (a != null) ? a : b` |

### 8.4 窗口指针越界

| 场景 | 症状 | 修法 |
| --- | --- | --- |
| 收缩到空窗口 | `left == right + 1` 后还访问 `a[left]` | 先判 `left <= right`；或保证 `sum` 同步归零 |
| `while (sum >= target)` 写成 `if` | 漏掉连续收缩，答案偏大 | 用 `while` |
| 定长窗口 `k > n` | 初始化循环越界 | 入口判 `k <= 0` 或 `k > n`，并返回 0 |
| 无重复子串 `left` 回退 | 用 `left = last[c] + 1` 而非 `max`，遇到旧位置会左移 | 只在 `last[c] >= left` 时跳，保证单调 |
| 负数数组套滑窗 | 答案偏小（见 5.3） | 换前缀和 + 单调结构 |

### 8.5 原地算法写坏数据

| 场景 | 症状 | 修法 |
| --- | --- | --- |
| 移除元素时先写后读 | 覆盖未读元素 | 写指针只在读指针之后写；`a[k++] = x` 的 `k <= i` |
| 合并数组从前往后 | 覆盖 `nums1` 未比较部分 | 从后往前，`w = m+n-1` |
| 旋转数组三次反转区间错位 | 结果部分旋转 | 明确 `[0,k-1]`、`[k,n-1]` 两个闭区间 |
| 去重时 `slow` 初值 | `slow=0` 却先 `++slow` | `slow` 指向最后一个已保留元素，返回 `slow+1` |

**一条通用自检**：写完原地算法，用「全满足 / 全不满足 / 单元素 / 空」四组输入各跑一遍；再检查「写指针是否可能超过读指针」「返回值是长度还是下标」。

---

## 高频追问集

**Q1：ArrayList 扩容为什么是 1.5 倍而不是 2 倍？**
要点：几何增长保证摊还 O(1)；1.5 倍空间浪费更小，且有机会复用之前释放的内存块（2 倍时新容量等于历史总和 + 当前块，旧块难复用）；2 倍总搬移上界更小（约 2n vs 3n），但峰值内存更高（约 3 倍 vs 2.5 倍旧数组）。没有唯一正确答案，是工程折中；`Vector` 用 2 倍、Go 大切片用约 1.25 倍就是不同取舍。

**Q2：摊还 O(1) 怎么证明？最坏单次是多少？**
要点：聚合分析，n 次追加总搬移 ≤ n·r/(r-1)：r=1.5 时约 3n（实测约 2.4n），r=2 时约 2n，均摊仍是 O(1)；单次扩容仍 O(n)，且伴随分配与 GC 停顿。对延迟敏感场景要预分配或分块。

**Q3：LinkedList 插入是 O(1) 吗？**
要点：只有已持有节点引用（迭代器/外部索引）或操作两端时才是；`add(i,e)`/`remove(i)` 要 `node(i)` 定位，O(n)。JDK 21 的 `ArrayList#addFirst` 是 `add(0,e)`，接口统一但复杂度没统一。

**Q4：为什么 ArrayList 遍历比 LinkedList 快？快多少？**
要点：连续引用可预取、无 `next` 依赖；本机 2M 元素顺序遍历约 3.2 倍，20 万随机 `get` 约 8000 倍。差距取决于堆布局与 GC 阶段，年轻代顺序分配时较小，老年代碎片化后更大。

**Q5：什么时候真的该用 LinkedList？**
要点：几乎不用。除非 API 强制 `List` 且确实在迭代器位置高频增删、不做随机访问；队列/栈用 `ArrayDeque`（JDK 注释明说比 `LinkedList` 快），有序结构用 `TreeMap`/跳表，LRU 用 `LinkedHashMap`。

**Q6：盛水容器为什么移动短边一定安全？**
要点：面积由宽度和短边决定；移动长边后宽度减小、短边不可能变大，所以不会得到更优解；只有移动短边才可能提高 `min`。这是「排除法」证明，不是贪心直觉。

**Q7：快慢指针找环入口的推导？**
要点：`a` 头到入口、`b` 入口到相遇、`C` 环长；`2(a+b)=a+b+kC` → `a=(k-1)C+(C-b)`；所以从头与从相遇点同速走，必在入口相遇。时间 O(n)，空间 O(1)。

**Q8：滑动窗口什么时候失效？**
要点：窗口可行性关于端点不单调时失效，典型是含负数的最长/最短子数组和；反例 `[-2,1,2,-1,2], k=3` 返回 3、正确答案 4。改用前缀和 + 单调栈/队列/二分，或哈希表。

**Q9：三数之和如何去重？为什么不用 Set？**
要点：排序后固定 `i`，`i` 与前一值相同则跳过；命中后 `l`/`r` 各自跳过重复值再同时移动；`nums[i]>0` 剪枝。`List` 的 `equals` 与顺序有关，用 `Set` 去重需要先排序每组或自定义 key，反而更慢且易错。

**Q10：100 万个 Integer 用 ArrayList 和 LinkedList 各占多少内存？**
要点：ArrayList 引用数组约 4~6 MB（压缩指针，含扩容空闲），LinkedList 节点约 24 MB（每节点 24 B）+ 100 万个对象的分配/GC 开销；元素对象本身两者相同。关闭压缩指针或堆 > 32 GB 时链表节点涨到 40 B。

---

## 参考资料

- OpenJDK 21 源码（`src.zip`，Corretto 21.0.6 核对）：
  - `java.util.ArrayList#grow(int)`、`#grow()`、`#fastRemove(Object[], int)`、`#addFirst(E)`、`#ensureCapacity(int)`、`#trimToSize()`
  - `jdk.internal.util.ArraysSupport#newLength(int, int, int)`、`#hugeLength(int, int)`（`SOFT_MAX_ARRAY_LENGTH = Integer.MAX_VALUE - 8`）
  - `java.util.LinkedList#node(int)`、`#linkLast(E)`、`#unlink(Node)`、内部类 `LinkedList.Node`
  - `java.util.ArrayDeque` 类注释（「faster than Stack… faster than LinkedList when used as a queue」）、`#grow(int)`（< 64 约 2 倍、之后约 1.5 倍）
  - `java.util.Arrays#binarySearch0(int[], int, int, int)`（`(low + high) >>> 1`）
- Go 源码：`runtime/slice.go#growslice`（Go 1.18+ 的 256 阈值与 `newcap += (newcap + 3*threshold) >> 2`）；`runtime/malloc.go` 的 size class 取整。
- CPython：`Objects/listobject.c#list_resize`（约 1.125 倍 + 常数，版本相关）。
- CLRS（《算法导论》第 3 版）：第 17 章「摊还分析」，17.4「动态表」；第 10 章「基本数据结构」，10.2「链表」；第 2.3 节「分治法」中归并的合并过程。
- Sedgewick & Wayne, *Algorithms* (4th ed.)：§1.3「背包、队列与栈」、§2.2「归并排序」。
- 库内交叉阅读：[List 深入：ArrayList 扩容与源码、LinkedList 链表实现、Vector/Stack 与选型](../backend/java/collections/arraylist-and-linkedlist.md)、[存储层次与 CPU 缓存](../computer-fundamentals/storage-hierarchy-and-cache.md)、[跳表与 Redis 有序集合](../redis/skiplist-and-sorted-set.md)、[栈、队列与单调结构](stack-queue-and-monotonic-structures.md)、[字符串算法](string-algorithms.md)、[复杂度与摊还分析](complexity-and-amortized-analysis.md)。

---

## 附：一页速记

| 主题 | 一句话记住 |
| --- | --- |
| 数组 vs 链表 | 数组吃带宽、链表吃延迟；连续引用可预取，`next` 是串行依赖 |
| 内存账单 | 压缩指针下 `Node` ≈ 24 B、`ArrayList` 每元素 ≈ 4~6 B；堆 > 32 GB 时 `Node` ≈ 40 B |
| ArrayList 扩容 | 懒分配 10；`grow` → `ArraysSupport#newLength`，1.5 倍向下取整；序列 10→15→22→33 |
| 摊还 | n 次尾插总搬移上界约 3n（1.5 倍，实测约 2.4n；2 倍约 2n），均摊 O(1)，单次最坏 O(n) |
| 缩容 | 删除只置 null 不缩容；`trimToSize()` 显式裁；`clear()` 保留容量 |
| `new ArrayList<>(0)` | 前几次容量 1→2→3→4→6→9，近似线性增长，批量写要避免 |
| LinkedList | `get(i)` 走 `node(i)`，从两端二分仍是 O(n)；O(1) 仅限两端/已持有节点 |
| 工程选型 | 默认 `ArrayList`；队列栈 `ArrayDeque`；有序 `TreeMap`/跳表；LRU `LinkedHashMap` |
| 对撞指针 | 每次移动都要能证明「被排除的一侧不可能更优」；前提是有序/单调 |
| 快慢指针 | 环入口：`a = (k-1)C + (C-b)`；相遇后一个回头部同速走 |
| 原地移除 | 写指针不越过读指针；`[0,k)` 永远是已处理答案 |
| 合并 | 数组从后往前写；链表 dummy + 尾指针；相等取左保证稳定 |
| 滑窗 | 收缩用 `while`；前提是可行性单调；有负数换前缀和 |
| 前缀和 | 可逆运算才能相减；`pre` 开 n+1、用 long；最大值不可逆 |
| 差分 | 区间加 `diff[l]+=v, diff[r+1]-=v`；最后前缀和还原；数组开 n+1 |
| 溢出 | `(lo+hi)/2` 会负；面积/接雨水/前缀和用 long；`(lo+hi)>>>1` 仅限非负 |
| 哨兵 | dummy 让头节点与普通节点同构；返回 `dummy.next` |
| 自检四组 | 空、单元素、全满足、全不满足；再查写指针与返回值语义 |
