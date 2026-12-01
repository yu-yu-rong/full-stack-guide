# ZGC 与 Shenandoah：着色指针、加载屏障、分代 ZGC 与低延迟选型

> 一句话概括：ZGC 与 Shenandoah 用「把 GC 元数据塞进指针 / 把转发信息藏进对象头」两条路线，解决了同一个难题——**在用户线程不停顿的前提下并发移动对象**；
> 本文讲清着色指针、加载屏障、自愈、分代 ZGC 的机制与版本演进，并给出「什么时候该选、什么时候不该选」的完整账本。

预计阅读时间：大约 75 分钟

所属主题：[JVM 常见面试题总结](summary.md)

**版本基线**：本文以 **JDK 25 LTS（HotSpot，OpenJDK `jdk25u` 仓库）** 为基线。JDK 25 中 ZGC **只有分代模式**（非分代已于 JDK 24 由 JEP 490 移除），`-XX:+UseZGC` 即分代 ZGC。非分代 ZGC 的经典机制（高位着色指针 + 多重映射）作为历史对照讲解，均标注适用版本（JDK 11~23）。源码锚点：HotSpot C++ 侧用 `类名::方法名` + 仓库路径；所有关键结论已对照 openjdk.org/jeps 与 GitHub openjdk 源码核验，未核验项会明确说明。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、3.1、4.1、7.1、9 | 低延迟收集器是什么、ZGC 怎么开启、暂停有多短、和 G1 怎么选 |
| 中级（1~3 年） | 2、3、4、5.1~5.3、6.1~6.3 | 着色指针位布局、加载屏障与自愈、回收流程、分代动机、Shenandoah 演进 |
| 高级（3 年+） | 2.2~2.3、3.2~3.4、5.4~5.6、6.4、8 | 多重映射的虚拟内存本质、分代位布局重定义、记忆集与写屏障、Allocation Stall 排查 |
| 选型/架构 | 1.3、5.1、7、8.4、9 | 吞吐/内存/CPU 三本账、发行版可用性、容器 CPU 冲突、什么场景不该用 |

目录：

1. 低延迟收集器的目标与难点
2. ZGC 着色指针（非分代经典机制，JDK 11~23）
3. 加载屏障与自愈
4. ZGC 回收流程：分代基线 + 非分代对照
5. 分代 ZGC（JDK 21+，核心章）
6. Shenandoah：同目标，不同路线
7. 对比与选型（核心章）
8. 边界与排查
9. 高频追问集
10. 参考资料

---

## 1. 低延迟收集器的目标与难点

### 1.1 G1 的暂停为什么仍随堆增长

**结论**：G1 已经把大部分标记工作并发化，但它的 STW 阶段仍然包含**根扫描**和**转移（evacuation）**，这两项的耗时随存活对象数量与根集合规模增长——堆越大、存活越多，暂停越长。百 GB 级堆上 G1 的混合回收暂停到几百毫秒并不罕见（JEP 333 给出的 SPECjbb2015 128G 对照数据：G1 平均暂停 156.8ms、最大 543.8ms）。

| G1 的 STW 工作 | 耗时随什么增长 |
| --- | --- |
| 初始标记 / 最终标记的根扫描 | 线程数、栈深度、全局根数量 |
| 转移（复制存活对象到 new region） | **存活对象量**——这是大头 |
| 引用处理、卡表/RSet 维护 | 跨 region 引用数量 |

G1 的缓解手段是「按暂停目标挑回收收益最高的 region」（Garbage-First 名字的由来），但这是**挑选**而不是**消除**：只要转移还在 STW 里做，暂停就不可能与堆规模无关。G1 的完整机制见 [G1 收集器](g1-collector.md)，三色标记与 SATB 的基础见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)。

### 1.2 核心难题：用户线程在跑，对象怎么搬？

低延迟收集器的目标是把「暂停与堆大小解耦」：ZGC 官方表述是 **亚毫秒级最大暂停，且暂停不随堆、存活集、根集合大小增长**（openjdk.org/projects/zgc/）；JDK 16（JEP 376）之后 ZGC 的 STW 目标明确为「典型机器上不超过 1ms」。

要达成这个目标，标记、转移、引用更新都必须并发化。其中最难的是**并发转移**：

```mermaid
flowchart LR
    A["GC 线程把对象 O<br/>从地址 A 复制到地址 B"] --> C{"此刻用户线程手里<br/>还拿着旧地址 A 的引用"}
    C -->|"直接读 A"| D["读到已释放/复用的内存<br/>→ 崩溃或数据错乱"]
    C -->|"必须有一种机制<br/>让旧引用安全地找到 B"| E["这就是低延迟 GC 的核心设计点"]
```

经典收集器（Serial/Parallel/CMS/G1）的答案是：**转移时把用户线程全停掉**，搬完再放行。ZGC 与 Shenandoah 的答案是：**不停用户线程，但给每次「引用访问」加一道关卡**，让拿着旧地址的线程自己找到新地址。两条路线：

| 路线 | 代表 | 核心思想 | 关卡位置 |
| --- | --- | --- | --- |
| 着色指针 + 加载屏障 | ZGC | 指针自带 GC 状态位，读引用时检查颜色，坏颜色走慢路径修正 | **读引用**时 |
| 转发指针（间接层）→ 加载引用屏障 | Shenandoah | 早期：每个对象前加一个转发字，访问先过一层间接；后期：只在「从堆里加载引用」时检查对象是否被转发 | 早期**每次对象访问**；后期**读引用**时 |

**边界/代价**：关卡不是免费的——它要么消耗每次读引用的几个指令（ZGC），要么消耗每个对象一个字（Shenandoah 早期）。低延迟的本质是**把 STW 的一次性大成本，摊薄成运行期的持续小成本**，再叠加并发 GC 线程抢 CPU。这就是第 7 章「三本账」的来源。

### 1.3 一句话定位

- **ZGC**：Oracle 主导，JDK 11 实验引入，JDK 15 生产可用，JDK 21 分代化，JDK 25 只有分代。大堆（TB 级）+ 亚毫秒暂停的标杆。
- **Shenandoah**：Red Hat 主导，JDK 12 实验引入（JEP 189），JDK 15 生产可用（**JEP 379**，注意不是 JEP 377——377 是 ZGC 的生产化 JEP，高频混淆点）。**Oracle 的任何构建（含 Oracle 版 OpenJDK）都不包含它**，要用 Red Hat / Temurin / Corretto / Zulu 等发行版（见 6.5）。
- 两者都不是默认收集器；JDK 25 的默认仍是 G1。版本演进全景见 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)。

---

## 2. ZGC 着色指针（非分代经典机制，JDK 11~23）

> 本节描述的是**非分代 ZGC** 的经典布局，适用于 JDK 11~23（`-XX:-ZGenerational`）。JDK 21+ 分代 ZGC 的位布局完全不同（元数据挪到了低 16 位、不再多重映射），见第 5 章。**拿本节口径描述 JDK 25 现状是错的**——这是旧文章最常见的坑。

### 2.1 结论：指针自带颜色，状态判断 O(1)

**结论**：非分代 ZGC 在 64 位指针中借 4 个高位存 GC 元数据，低 42 位存堆内偏移。对象「是否标记、是否已重定位」直接写在指针里，加载屏障只需一次位测试就能判断对象状态，不用查任何外部表——这就是 O(1) 的来源。

JDK 11 的布局（源码核验：`jdk11u` `src/hotspot/os_cpu/linux_x86/gc/z/zGlobals_linux_x86.hpp`）：

```text
 63      48 47 46 45 44 43 42 41                   0
+----------+--+--+--+--+--+--+---------------------+
|  未使用   |00|ff|rr|m1|m0|   对象偏移（42 位）     |
+----------+--+--+--+--+--+--+---------------------+
  ff = Finalizable(bit45)  rr = Remapped(bit44)
  m1 = Marked1(bit43)      m0 = Marked0(bit42)
```

| 位段 | 位号 | 含义 |
| --- | --- | --- |
| Object Offset | 0~41（42 位） | 堆内偏移，**4TB 地址空间上限** |
| Marked0 | 42 | 标记位 0（两个标记位交替使用，区分相邻两次标记周期） |
| Marked1 | 43 | 标记位 1 |
| Remapped | 44 | 已重映射：引用已指向转移后的新地址（或本轮无需转移） |
| Finalizable | 45 | 仅被 finalize 路径可达（等待 finalization 的对象） |

源码常量（`jdk11u` `zGlobals.hpp`，`ZAddressMetadataShift = 42`）：

```cpp
const uintptr_t ZAddressMetadataMarked0     = (uintptr_t)1 << (ZAddressMetadataShift + 0); // bit 42
const uintptr_t ZAddressMetadataMarked1     = (uintptr_t)1 << (ZAddressMetadataShift + 1); // bit 43
const uintptr_t ZAddressMetadataRemapped    = (uintptr_t)1 << (ZAddressMetadataShift + 2); // bit 44
const uintptr_t ZAddressMetadataFinalizable = (uintptr_t)1 << (ZAddressMetadataShift + 3); // bit 45
```

**为什么需要两个 Marked 位？** 标记是并发的，上一轮标记的「活」不能污染这一轮的判断。两个位交替翻转（flip），每轮只认其中一个，另一个自然作废——省去了每轮清空全堆标记位的开销。Remapped 同理：转移完成后引用被修正为「好颜色」，下一轮开始时好颜色定义翻转，旧引用又变成「坏颜色」，触发新一轮检查。

**版本演进（已核验）**：4TB 不是终值。JEP 377（JDK 15 生产化）明确回顾「Maximum heap size increased from 4TB to 16TB、Minimum heap size decreased to 8MB」。`jdk17u` 的实现是**动态**的：`ZPlatformAddressOffsetBits()` 按 `MaxHeapSize` 在 42~44 位之间取值（4TB~16TB），元数据位随之上移（`cpu/x86/gc/z/zGlobals_x86.cpp`）。所以「42 位 / 4TB」是 JDK 11 的初始口径，后续版本上限提升至 16TB（提升的确切版本未单独核验，JEP 377 回顾确认 JDK 15 时已是 16TB）。

### 2.2 多重映射：同一块物理内存的三个虚拟视图

**结论**：颜色位位于地址高位，意味着「带颜色的指针」本身就是一个不同的虚拟地址。ZGC 用 **mmap 别名**把同一块物理内存映射到三个虚拟地址区间（marked0 视图、marked1 视图、remapped 视图），让三种颜色的指针都能直接解引用到同一份数据。

JDK 11 x64 的地址空间划分（源码注释核验）：

```text
0x0000140000000000 (20TB)  ┬ remapped 视图结束
                           │ remapped 视图（16~20TB）
0x0000100000000000 (16TB)  ┼────────────────────────
                           │ （空洞）
0x00000c0000000000 (12TB)  ┼ marked1 视图结束
                           │ marked1 视图（8~12TB）
0x0000080000000000 (8TB)   ┼────────────────────────
                           │ marked0 视图（4~8TB）
0x0000040000000000 (4TB)   ┼────────────────────────
                           │ 偏移 0 起点（heap base = 4TB）
0x0000000000000000         ┴
```

```mermaid
flowchart TD
    P0["marked0 颜色指针<br/>0x0000_04xx_xxxx_xxxx"] --> V0["虚拟视图 0：4~8TB"]
    P1["marked1 颜色指针<br/>0x0000_08xx_xxxx_xxxx"] --> V1["虚拟视图 1：8~12TB"]
    P2["remapped 颜色指针<br/>0x0000_10xx_xxxx_xxxx"] --> V2["虚拟视图 2：16~20TB"]
    V0 -->|"mmap 别名"| PHY["同一块物理内存页"]
    V1 -->|"mmap 别名"| PHY
    V2 -->|"mmap 别名"| PHY
```

**机制**：三个视图的虚拟地址去掉颜色位后偏移相同，页表把它们映射到同一物理页。于是「换颜色」不需要改对象内容，只需要改指针的高位——而改指针可以由加载屏障在读取时顺手完成。这是着色指针方案能成立的操作系统地基：页表别名、TLB、缺页处理，详见 [虚拟内存与分页](../../../operating-system/virtual-memory-and-paging.md)。

**边界/代价**：

- **只支持 64 位**：32 位指针没有空闲高位可借，也没有足够地址空间开三个视图。ZGC 因此不支持压缩 oops（`UseCompressedOops` 被禁用），小堆场景内存占用比 G1 吃亏。
- **工具口径失真**：`ps`/RSS 类工具按虚拟映射统计，同一物理页被数三次，堆占用看起来约是实际的 3 倍（JEP 439 原文确认了这一现象）。看 ZGC 内存要用 GC 日志 / NMT / JFR，别信 `ps`。
- **地址空间消耗**：16TB 堆要预留约 3×16TB 虚拟地址空间（64 位下不是问题，但受限地址空间环境要留意）。
- **分代 ZGC 已取消多重映射**（JEP 439「No multi-mapped memory」），原因见 5.4。

### 2.3 为什么「指针自带颜色」会让屏障便宜

加载屏障要回答的问题是：「这个引用指向的对象，现在能不能直接用？」可能的答案有三种：能（好颜色）、不能但已搬家（查转发表）、不能且正在被标记（帮忙标记）。如果状态存在对象头或外部表里，每次判断都要**额外访存**；存在指针里，判断就是一条 `test` 指令——寄存器内完成，不碰缓存。这是 ZGC 敢在**每次引用加载**都插屏障的底气。

**追问：颜色位为什么放高位而不是低位？** 非分代布局里，高位同时充当「虚拟视图选择器」，颜色切换 = 视图切换，多重映射让任意颜色都能解引用；低位则必须留给偏移对齐。分代 ZGC 把元数据挪到低 16 位后，靠屏障显式掩码还原地址，不再需要视图切换——两种布局是两套自洽的设计，不能混着讲（见 5.4）。

---

## 3. 加载屏障与自愈

### 3.1 结论：读引用时检查颜色，坏颜色走慢路径并「自愈」

**结论**：ZGC 在每次**从堆中加载对象引用**时插入加载屏障（load barrier）。快路径一次位测试判断颜色；「坏颜色」进入慢路径：查转发表找到新地址（或协助标记），把引用修正为「好颜色」，**并写回原字段**——这一步叫自愈（self-healing）。同一个坏引用只会被修正一次，之后所有读取都走快路径。

```mermaid
flowchart TD
    A["用户线程：从字段 p 加载引用 o"] --> B{"快路径：o 的颜色<br/>是好颜色吗？<br/>（一次位测试）"}
    B -->|"是"| C["直接返回 o，零额外访存"]
    B -->|"否（坏颜色）"| D["慢路径：对象被转移了吗？"]
    D -->|"查 ZForwardingTable"| E["拿到新地址 new_addr"]
    D -->|"正在标记阶段"| F["协助标记对象为存活"]
    E --> G["自愈：CAS 把字段 p 从旧值改写为<br/>好颜色的 new_addr"]
    F --> G
    G --> H["返回好颜色引用"]
```

### 3.2 源码：快路径、慢路径与自愈 CAS（jdk25u 分代实现）

分代 ZGC 的屏障入口（`src/hotspot/share/gc/z/zBarrier.inline.hpp`，已核验）：

```cpp
inline zaddress ZBarrier::load_barrier_on_oop_field_preloaded(volatile zpointer* p, zpointer o) {
  auto slow_path = [](zaddress addr) -> zaddress { return addr; };
  return barrier(is_load_good_or_null_fast_path, slow_path, color_load_good, p, o);
}
```

自愈的核心是一次 CAS 写回（同文件 `ZBarrier::self_heal`，节选）：

```cpp
// A self heal must always "upgrade" the address metadata bits in ...
const zpointer prev_ptr = Atomic::cmpxchg(p, ptr, heal_ptr, memory_order_relaxed);
```

三个细节值得在面试里展开：

1. **CAS 而非普通写**：多个用户线程可能同时读到同一个坏引用并各自修正，CAS 保证只有一个成功，其余线程发现字段已被改好，直接复用——自愈是幂等的。
2. **relaxed 内存序**：自愈只是「把旧地址换成新地址」，两个地址指向同一份对象内容，不承载 happens-before 语义，无需 acquire/release。
3. **只升级、不降级**：源码注释明确 self-heal 必须「升级」元数据位（源码中还有 `assert_transition_monotonicity` 断言），且**绝不用 null 去自愈**（会与引用处理冲突）。这保证颜色状态单调前进，不会在两个 GC 阶段之间来回震荡。

相关锚点（均在 `jdk25u` `src/hotspot/share/gc/z/`）：

| 组件 | 职责 |
| --- | --- |
| `ZBarrier` / `ZBarrier::load_barrier_on_oop_field_preloaded` | 屏障模板：快路径判断 + 慢路径 + 自愈 |
| `ZBarrierSetRuntime::load_barrier_on_oop_field_preloaded` | 解释器 / 运行时慢路径入口 |
| `ZBarrierSetAssembler` | 解释器与 JIT（C1/C2）生成屏障汇编 |
| `ZForwardingTable::get` | 转发表查询：`ZGranuleMap<ZForwarding*>`，按页粒度索引 |
| `ZStoreBarrierBuffer` | 分代新增：写屏障缓冲（见第 5 章） |

注意：非分代时代（JDK 11~23）的对应类是 `ZLoadBarrier` / `ZBarrierSetRuntime` 等，类名与职责划分在分代重写中有调整；**引用旧文章类名时先确认版本**。

### 3.3 转发表：off-heap 的「搬家登记簿」

**结论**：并发转移期间，旧地址 → 新地址的映射记录在**堆外**的转发表（forwarding table）里，按页（ZPage）组织；转移完成、所有引用都被修正后，转发表释放。

```cpp
// jdk25u src/hotspot/share/gc/z/zForwardingTable.hpp（已核验）
class ZForwardingTable {
  ZGranuleMap<ZForwarding*> _map;
public:
  ZForwarding* get(zaddress_unsafe addr) const;
  void insert(ZForwarding* forwarding);
  void remove(ZForwarding* forwarding);
};
```

**为什么放堆外？** 转发表本身若是堆内对象，它自己也要被 GC 管理，陷入递归；放堆外（C++ 内存）则完全由 GC 自己控制生命周期。**为什么按页组织？** 转移以页为单位选择（relocation set），一页一张表，页内对象用紧凑数组索引，查询是 O(1) 数组访问而非哈希。

**边界/代价**：转发表是 ZGC「内存换延迟」账本上的一笔——转移期间它额外占用堆外内存，大小与转移集存活对象量成正比。JFR 的 `jdk.ZRelocationSet` 事件与 GC 日志可以观察它。

### 3.4 加载屏障 vs 写屏障：成本位置不同

| 维度 | G1 / CMS 的写屏障 | ZGC 的加载屏障（非分代） |
| --- | --- | --- |
| 拦截动作 | **写引用**（SATB 记录旧值 / 卡表标脏） | **读引用**（检查颜色、修正地址） |
| 目的 | 保证并发标记不漏标（维持 SATB 不变式） | 保证并发转移后引用仍指向正确地址 |
| 快路径成本 | 一次判断 + 偶尔入队 | 一次位测试 |
| 慢路径触发 | 跨代/跨 region 写、标记期写 | 坏颜色（对象刚被转移 / 正在标记） |
| 转移是否 STW | **是**（G1 转移在 STW 内） | **否**（并发转移 + 屏障兜底） |

**为什么 ZGC 不需要 STW 转移？** 因为「引用 correctness」不再依赖「停下所有人统一改」，而是依赖「谁读到旧地址，谁负责修正」。转发表保证慢路径总能找到新地址，自愈保证修正只发生一次，加载屏障保证**任何**使用引用的路径都经过检查——三者合起来，转移就可以与用户线程完全并发。

**分代的关键差异（先剧透，详见 5.3）**：分代 ZGC 把「标记」从加载屏障挪到了**写屏障**，加载屏障只剩「去颜色 + 重定位」两件事；同时新增写屏障维护跨代记忆集。所以「ZGC 只有读屏障」这句话在 JDK 21+ 是**错的**。

**追问：读屏障成本一定比写屏障高吗？** 不一定，取决于负载的读写比。读多写少（典型业务代码）时读屏障触发次数多，但快路径极 cheap；写屏障方案（G1）的 SATB 入队、卡表维护也不免费。真正的差异是：ZGC 用屏障换来了**并发转移**，G1 的写屏障换不来——这是设计目标不同，不是单纯的屏障贵贱。JIT 会把屏障内联进热点代码，见 [JIT 编译与优化](jit-compilation-and-optimizations.md)。

---

## 4. ZGC 回收流程：分代基线 + 非分代对照

### 4.1 非分代经典周期（JDK 11~23 口径）

**结论**：一个完整的非分代 ZGC 周期 = 三次极短 STW + 中间全并发。STW 只做「翻转全局状态」这类 O(1)~O(根) 的工作，重活全在并发阶段。

```mermaid
flowchart TD
    A["Pause Mark Start（STW）<br/>扫描根、翻转标记颜色"] --> B["Concurrent Mark<br/>并发遍历对象图"]
    B --> C["Pause Mark End（STW）<br/>同步标记收尾、弱引用处理准备"]
    C --> D["Concurrent Process Non-Strong References<br/>并发处理弱/软/虚引用"]
    D --> E["Concurrent Select Relocation Set<br/>按收益挑选要转移的页"]
    E --> F["Pause Relocate Start（STW）<br/>转移根、翻转 remapped 颜色"]
    F --> G["Concurrent Relocate<br/>并发复制对象 + 加载屏障兜底修正引用"]
    G --> H["转发表释放，页回收复用"]
```

| 阶段 | STW? | 做什么 | 耗时随什么增长 |
| --- | --- | --- | --- |
| Pause Mark Start | 是 | 根扫描入口、颜色翻转 | JDK 16 前随线程栈规模；**JDK 16 后亚毫秒** |
| Concurrent Mark | 否 | 遍历存活对象图 | 存活集（但不暂停用户） |
| Pause Mark End | 是 | 标记收尾同步 | 极短 |
| Concurrent Select Relocation Set | 否 | 统计每页存活率，挑「垃圾最多」的页 | 页数 |
| Pause Relocate Start | 是 | 转移根集合 | 根数量（JDK 16 后线程栈已并发） |
| Concurrent Relocate | 否 | 复制对象、装转发表；用户线程读到旧地址由屏障重定位 | 转移集存活量 |

**JDK 16 的分水岭（JEP 376，已核验）**：此前 STW 里还剩「线程栈扫描」——它随线程数增长，几千线程的机器上能到几毫秒。JEP 376 引入**栈水位线（stack watermark）**：safepoint 只翻转一个全局 epoch，线程栈由 GC 线程**并发**处理；用户线程返回到未修复的栈帧时，通过 safepoint poll 的一个条件分支进入慢路径，自己修复需要的那几帧（`ZStackWatermark`，jdk25u 仍保留该机制）。从此「ZGC safepoint 内典型耗时 < 1ms」才真正成立。

**追问：ZGC 到底有没有 STW？** 有，三次，但每次只做根入口/状态翻转这类极短工作，且 JDK 16 后与线程数、堆大小基本解耦。「ZGC 完全无暂停」是错误表述；正确表述是「暂停亚毫秒且不随堆规模增长」。

### 4.2 分代基线（JDK 25 现状）

**结论**：分代 ZGC 有 young / old 两个独立的 `ZGeneration`，各自跑自己的标记-转移周期，由 `ZDriver` 统一调度。日志上体现为 **Minor Collection**（只收 young）与 **Major Collection**（young + old 一起收）——字符串可在 `jdk25u` `zStat.cpp` 中核验（`ZStatPhase(minor ? "Minor Collection" : "Major Collection", name)`）。

| 锚点（jdk25u `src/hotspot/share/gc/z/`） | 职责 |
| --- | --- |
| `ZDriver` / `ZDriver::minor()` / `ZDriver::major()` | GC 周期调度入口 |
| `ZGeneration` / `ZGenerationYoung` / `ZGenerationOld` | 两代各自的标记、转移、统计状态机 |
| `ZGlobalsPointers::flip_young_mark_start` 等 | 各代独立翻转颜色（位定义见 5.4） |
| `ZRemembered` / `ZRememberedSet` | old→young 记忆集（位图，双缓冲） |
| `ZPageAllocator::alloc_page_stall` | 分配停顿时触发异步 minor GC（见 8.1） |

young 周期频繁而便宜（大部分对象死在 young），old 周期稀少而昂贵——这正是分代假说在低延迟收集器上的兑现，动机与收益详见第 5 章。GC 日志怎么读、Allocation Stall 怎么排查见第 8 章与 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

---

## 5. 分代 ZGC（JDK 21+，核心章）

### 5.1 为什么需要分代

**结论**：非分代 ZGC 每轮都要标记**全堆**、为全堆做转移选择。高分配率场景下，为了追上分配速度只能频繁发起全堆周期，CPU 与内存开销大、浮动垃圾多，还容易 Allocation Stall。分代假说（绝大多数对象朝生夕死）对低延迟收集器同样成立——**只收 young 就能回收大部分垃圾**，何乐不为。

JEP 439 给出的目标（已核验原文）：更低的分配停顿风险、更低的堆内存开销、更低的 GC CPU 开销，且「相对非分代不显著降低吞吐」。标志性数据：**Apache Cassandra 基准下，分代 ZGC 用 1/4 的堆达到 4 倍吞吐，暂停仍 < 1ms**。

| 维度 | 非分代（JDK 11~23） | 分代（JDK 21+） |
| --- | --- | --- |
| 每轮标记范围 | 全堆 | young 周期只标 young；old 周期才标 old |
| 高分配率应对 | 频繁全堆周期，CPU 高 | 高频 minor + 低频 major |
| 浮动垃圾 | 全堆并发标记期间新垃圾都算浮动 | young 周期短，浮动窗口小 |
| 屏障 | 只有加载屏障 | 加载屏障 + **写屏障** |
| 多重映射 | 有（3 视图） | **无** |
| 堆外开销 | 转发表 | 转发表 + 记忆集位图 |

### 5.2 版本时间线（全部已核验）

| 版本 | 事件 | JEP |
| --- | --- | --- |
| JDK 11 | ZGC 实验引入（Linux/x64） | 333 |
| JDK 14 | macOS / Windows 支持（实验） | 364 / 365 |
| JDK 15 | ZGC 生产可用（JEP 回顾：上限已 4TB→16TB、最小堆降至 8MB） | 377 |
| JDK 16 | 并发线程栈处理，暂停进入亚毫秒 | 376 |
| JDK 21 | **分代 ZGC**（`-XX:+UseZGC -XX:+ZGenerational`） | 439 |
| JDK 23 | **分代成为默认**；非分代被废弃（`-XX:-ZGenerational` 仍可选但告警） | 474 |
| JDK 24 | **非分代代码移除**；`ZGenerational` 变为 obsolete | 490 |
| JDK 25 | 只有分代；`-XX:+UseZGC` 即分代 | — |

**`ZGenerational` 参数在 JDK 24/25 的确切行为（JEP 490 原文核验）**：`-XX:+ZGenerational` 与 `-XX:-ZGenerational` **都被接受但只打印 obsolete 告警，行为一律是分代**；该选项将在未来版本 expire，届时 JVM 直接拒绝启动。所以 JDK 25 上写 `-XX:-ZGenerational` 不会报错、也不会回到非分代——**旧调优脚本里的这个参数已无意义，应删除**。

### 5.3 写屏障与记忆集：与非分代的关键差异

**结论**：分代 ZGC 新增 store barrier（写屏障），承担三件事（JEP 439 原文）：**给引用加上颜色位、维护 old→young 记忆集、把对象标记为存活**。标记工作从加载屏障整体挪到了写屏障；加载屏障只剩「去掉元数据位」和「更新被转移对象的过期指针」。

**记忆集（remembered set）**：记录「old 代中哪些字段可能指向 young 代对象」，young 周期把它们当作额外的根，避免扫描整个 old 代。实现是**位图**，且**双缓冲**（JEP 439 原文核验）：

> 每个 old region 有一对位图：一个 active，由应用线程的写屏障填充；另一个是 GC 只读副本。每次 young 收集开始时两者原子交换。

```mermaid
flowchart LR
    subgraph 应用线程
        W["写引用字段：oldObj.f = youngObj"] --> SB["store barrier 慢路径<br/>（颜色位判断是否已记录）"]
        SB --> BM["active 位图：标记 oldObj.f 所在卡位"]
    end
    subgraph GC线程
        Y["young 收集开始"] --> SWAP["原子交换双缓冲位图"]
        SWAP --> SCAN["扫描只读位图<br/>把 old→young 引用当根"]
    end
    BM -.->|"下一轮"| SWAP
```

源码锚点：`ZRemembered`（`zRemembered.hpp`，内含双缓冲 `CHeapBitMap`）、`ZRememberedSet`、`ZStoreBarrierBuffer`（写屏障的线程本地缓冲，攒批处理降低开销）。

**两个精妙设计（JEP 439 原文）**：

1. **写屏障慢路径只按「字段所在地址」过滤，不按「写入的值」过滤**：只要字段在 old 代就记录，不管写进去的是 young 还是 old 引用——GC 使用记忆集时再检查字段当前值。这避免了在写屏障里判断值的代归属（那需要额外访存）。
2. **颜色位让写屏障更便宜**：指针里的 Remembered 位（见 5.4）记录「这个字段是否已被记入记忆集」，已记录的字段再写时快路径直接跳过——传统分代 GC 的写屏障做不到这一点，因为它们没有指针级元数据。

**追问：分代 ZGC 为什么必须加写屏障？** 两个独立需求：其一，跨代引用必须被记录，否则 young 收集会漏掉 old→young 的根（分代收集的通用需求，G1 用卡表 + RSet 解决）；其二，JEP 439 把标记挪到写屏障，让加载屏障更轻、且两代可以用各自的颜色位独立标记。答出「记忆集 + 标记职责迁移」两点才算完整。

### 5.4 着色指针位重新定义 + 多重映射取消（jdk25u 已核验）

**结论**：分代 ZGC 的元数据**不在高位，而在低 16 位**；地址位在其上。不再多重映射，屏障用显式掩码在「着色指针（zpointer）」与「无色地址（zaddress）」之间转换。

`jdk25u` `src/hotspot/share/gc/z/zAddress.hpp` 的布局注释（原文节选）：

```text
// RRRRMMmmFFrr0000
// ****               : Used by load barrier
// **********         : Used by mark barrier
// ************       : Used by store barrier
//             ****   : Reserved bits
```

| 位段 | 位号 | 名称 | 用途 |
| --- | --- | --- | --- |
| Reserved | 0~3 | `ZPointerReserved*` | 保留（全 0） |
| rr | 4~5 | `ZPointerRemembered0/1` | 记忆集：字段是否已记录（两位交替） |
| FF | 6~7 | `ZPointerFinalizable0/1` | finalizable 状态 |
| mm | 8~9 | `ZPointerMarkedYoung0/1` | young 代标记位（交替） |
| MM | 10~11 | `ZPointerMarkedOld0/1` | old 代标记位（交替） |
| RRRR | 12~15 | `ZPointerRemapped00/01/10/11` | 重映射状态（young/old 组合编码） |
| 地址 | bit16 起 | heap base 对齐位 + 偏移 | 低 16 位为元数据；地址位宽按 `MaxHeapSize` 在 42~44 位取值（`zAddress_x86.cpp`），故上限 16TB |

与旧布局的三点本质差异：

1. **每代独立的标记位**（MarkedYoung / MarkedOld 各两位交替）——两代可以独立标记、独立翻转，互不干扰。这是「分代」在指针层的直接体现。
2. **三套 good/bad 掩码**：`ZPointerLoadGoodMask/BadMask`（只看 Remapped 位）、`ZPointerMarkGoodMask/BadMask`（看 Remapped + Marked）、`ZPointerStoreGoodMask/BadMask`（再看 Remembered）。三种屏障各查各的位，互不牵连。
3. **Remapped 位的组合编码**：young/old 各自的重映射状态被编码进 4 个 Remapped 位中的**一个**（`RemappedYoungMask`/`RemappedOldMask` 交替取交集）。源码注释解释：加载屏障只兼容「操作位中恰好一个 0」的模式；x86 上还让地址位与元数据零位**重叠**，使「好颜色检查 + 去掩码」合并成一条投机移位指令（AArch64 不重叠，改用 3 好位 1 坏位的对偶编码）。

**为什么取消多重映射？** JEP 439 的「No multi-mapped memory」一节（原文核验）：非分代用多重映射是为了降低加载屏障开销（换颜色 = 换视图，无需掩码运算）；分代改用屏障中的显式代码。收益有二：

- **元数据位不再占用「可寻址地址位」**，于是可以放更多位（上面 12 个元数据位 vs 旧 4 个），也为未来突破 16TB 上限留了口子（JEP 原文：opens the possibility of increasing the maximum heap size beyond the 16 terabyte limit）；
- **工具口径恢复正常**：不再有三倍虚拟映射，`ps` 看到的堆占用不再是实际的约 3 倍。

另一个配套变化（JEP 439 原文）：**堆内字段存着色指针，JVM 栈与寄存器里存无色指针**，由加载/写屏障在两者之间翻译。栈上无色意味着栈扫描不需要理解颜色——这与 JEP 376 的并发栈处理是协同设计。

**追问：多重映射为什么在分代中取消？** 标准答案三层：① 分代需要更多元数据位（两代标记 + 记忆集），高位放不下（会吃掉地址空间）；② 挪到低位后必须显式掩码，多重映射的「换视图」技巧失效；③ 顺带消除了三倍虚拟内存的工具口径问题。只答「省内存」是不准确的——多重映射浪费的是**虚拟地址空间**而非物理内存。

### 5.5 分代的收益与代价

**收益**（JEP 439 目标 + Cassandra 数据）：更低 CPU（不必频繁全堆标记）、更低堆开销（浮动垃圾窗口小）、更高吞吐、扛更高分配率、更少 Allocation Stall。

**代价**（JEP 439 原文承认）：

- 更强的屏障（加载 + 写两套）——预期被「少收 old」的收益抵消；
- **两个 GC 同时并发运行**（young 周期与 old 周期可能重叠）——调度与 CPU 竞争更复杂；
- 记忆集位图的堆外内存与写屏障维护成本；
- JEP 474 提醒：少数「天然非分代」的负载（存活集均匀、无明显朝生夕死特征）切到分代可能轻微退化。

### 5.6 实践：开启与验证

```bash
# JDK 25：直接开启即分代
java -XX:+UseZGC -Xmx4g -Xlog:gc* -jar app.jar

# 验证 JDK 24/25 上 ZGenerational 已 obsolete（会打印告警，行为不变）
java -XX:+UseZGC -XX:+ZGenerational -version
# 预期输出包含：Ignoring option ZGenerational; support was removed in 24.0

# JDK 21~22 想体验分代（历史口径）
java -XX:+UseZGC -XX:+ZGenerational -Xlog:gc* -jar app.jar
```

一个能观察 minor/major 节奏的最小压测程序：

```java
public class ZgcAllocDemo {
    public static void main(String[] args) throws InterruptedException {
        java.util.List<byte[]> live = new java.util.ArrayList<>();
        for (int i = 0; i < 2_000_000; i++) {
            byte[] garbage = new byte[4096];   // 朝生夕死：喂 young 周期
            garbage[0] = (byte) i;
            if (i % 1000 == 0) live.add(new byte[64 * 1024]); // 长寿对象：喂 old 代
            if (i % 100_000 == 0) Thread.sleep(50);
        }
        System.out.println("live objects: " + live.size());
    }
}
```

```bash
javac ZgcAllocDemo.java
java -XX:+UseZGC -Xmx512m -Xlog:gc*:file=gc.log ZgcAllocDemo
# 观察 gc.log：高频 "Minor Collection (Allocation Rate)"，
# 偶发 "Major Collection"；堆吃紧时可见 "Allocation Stall"（见 8.1）
```

---

## 6. Shenandoah：同目标，不同路线

### 6.1 结论与定位

**结论**：Shenandoah 与 ZGC 目标一致（并发标记 + 并发转移 + 暂停与堆规模无关），但实现路线不同：早期靠 **Brooks 转发指针**（对象前加一个间接字），JDK 13 起转向 **加载引用屏障（LRB）**，转发信息藏进 mark word。它由 Red Hat 主导，**Oracle 官方构建不含**，是「Oracle JDK 用户想用低延迟 GC 时的替代选项」之一。

### 6.2 Brooks 转发指针时代（JDK 12，JEP 189）

**机制**：每个对象头**前面**额外放一个转发字（forwarding word），平时指向自己，转移时 CAS 指向新副本。**所有**对象访问都先过这一层间接：

```asm
; Shenandoah 提案文档中的读屏障指令（JDK 12 时代）
mov -0x8(%rsi), %rsi    ; 读对象前 8 字节的转发字，得到真实地址
```

转移协议与 G1 类似：先投机复制到 to-region，再 CAS 更新转发字；CAS 成功者成为「官方副本」，所有访问自动切到新副本——**对象搬家只需改一个转发字，所有引用原子地「跟过去」**，这是 Brooks 方案最漂亮的地方。

**边界/代价**：

- **每个对象多一个字**（8 字节）：小对象密集的堆上内存开销可观（一个 16 字节对象膨胀 50%）；
- **每次访问多一层间接**：即使不转移也要读转发字（通常 L1/L2 命中，但仍是成本）；
- 写屏障要保证「写发生在 to-space 副本上」，协议复杂。

### 6.3 LRB 时代（JDK 13 起，已核验）

**结论**：JDK 13 引入加载引用屏障（Load Reference Barrier, LRB），并**消除了独立转发字**——转发指针改存 mark word（低 2 位为 `0b11` 表示已转发，这是 mark word 的非法组合，可无歧义判别）。源码证据链：

- JDK 13 release notes：`JDK-8225516`「Load reference barriers for Shenandoah」、`JDK-8225530`「Shenandoah eliminated separate forwarding pointer slot」；
- `JDK-8224584`（shenandoah-dev 邮件列表 RFR）：转发字存 mark word、CAS 协议不变、SPECjbb2015 吞吐 +12% / 延迟 +9%；
- 代码核验：`jdk12u` 的 `shenandoahBarrierSet.hpp` 仍有 `read_barrier`；**`jdk13u`/`jdk14u`/`jdk15u`/`jdk17u` 均只剩 `load_reference_barrier`**——Brooks 式全量读屏障在 JDK 13 即已移除。

> 版本纠偏：不少资料（含本任务背景）猜测 Brooks 指针移除发生在 JDK 24/25 附近——**核验结果是 JDK 13**。JDK 24/25 附近发生的是另一件事：分代 Shenandoah（见 6.6）。

LRB 与 ZGC 加载屏障的思想趋同：**只在「从堆里加载引用」时检查对象是否被转发**，被转发则解析到新地址并自愈写回；平时访问对象不再过间接层。转发信息在 mark word 里，不需要额外字，也不需要指针颜色位——**Shenandoah 因此支持压缩 oops**，小堆内存占用比 ZGC 友好。

锚点（`jdk25u` `src/hotspot/share/gc/shenandoah/`）：`ShenandoahBarrierSet::load_reference_barrier`、`ShenandoahForwarding::get_forwardee` / `try_update_forwardee`（mark word CAS）、`ShenandoahHeap`。

### 6.4 回收流程：SATB 标记 + 并发转移 + 并发更新引用

**结论**：Shenandoah 用 **SATB**（Snapshot-At-The-Beginning，与 G1 同款）做并发标记，转移与引用更新都并发；STW 阶段只做根扫描与状态翻转。下图是**单代模式（JDK 25 默认）**的周期；分代模式（JEP 521）按 young/old 分别回收，阶段组合不同，不要直接套用这张单代流程图。阶段名（`shenandoahPhaseTimings.hpp` 核验）：

```mermaid
flowchart TD
    A["Pause Init Mark（STW）<br/>扫描根"] --> B["Concurrent Mark<br/>SATB 并发标记"]
    B --> C["Pause Final Mark（STW）<br/>标记收尾、清空 SATB 队列"]
    C --> D["Concurrent Cleanup<br/>回收无存活对象的 region"]
    D --> E["Concurrent Evacuation<br/>并发转移（LRB 兜底）"]
    E --> F["Pause Init Update Refs（STW）<br/>确保转移完成"]
    F --> G["Concurrent Update Refs<br/>+ Concurrent Update Thread Roots<br/>并发修正全堆引用"]
    G --> H["Pause Final Update Refs（STW）<br/>收尾、回收 from-space"]
    H --> I["Concurrent Cleanup"]
```

与 ZGC 的两个结构性差异：

1. **有独立的「并发更新引用」阶段**：ZGC 靠加载屏障自愈「懒修正」（谁读到谁修），Shenandoah 则**主动**并发遍历全堆修正引用（LRB 兜底保证修正前的访问也安全）。代价是多一遍全堆扫描的 CPU；收益是 from-space 能更早整体释放。
2. **SATB 写屏障**：标记期记录被覆盖的旧引用（`ShenandoahSATBMarkQueueSet`，诊断开关 `ShenandoahSATBBarrier` 默认 true），维持「快照不变式」——这点与 G1 同源，与 ZGC 的「标记在屏障里做」不同。

**退化与兜底**：并发阶段追不上分配时，Shenandoah 会退化为 **Degenerated GC**（STW 完成剩余工作）乃至 **Full GC**（`shenandoahPhaseTimings.hpp` 中有 `degen_gc` / `full_gc` 阶段，gcCause 有 "Upgrade To Full GC"）。这与 ZGC 的 Allocation Stall 是同一类「并发失败兜底」，但形态不同：Shenandoah 退化是**全局 STW**，ZGC stall 是**阻塞分配线程**（见 8.1）。历史上的 traversal GC 模式已移除（jdk25u 中 `shenandoahTraversalGC.hpp` 不存在，已核验）。

### 6.5 发行版可用性（选型硬约束，已核验）

Shenandoah wiki（wiki.openjdk.org/display/shenandoah）的厂商清单：

| 厂商 / 发行版 | 是否包含 Shenandoah |
| --- | --- |
| **Oracle（JDK 与 Oracle 版 OpenJDK）** | **任何版本都不含**（wiki 原文：Does not ship Shenandoah in any release, both OpenJDK builds and proprietary builds） |
| Red Hat build of OpenJDK | 含；Fedora 24+ / RHEL 7.4+ 起（早期为 Technology Preview） |
| Eclipse Temurin（AdoptOpenJDK/Adoptium） | 含，11.0.9+ |
| Amazon Corretto | 含，11.0.9+ |
| Azul Zulu | 含，11.0.9+ |
| SAP SapMachine | 含，17+ |
| Debian 等 Linux 发行版自带 OpenJDK | Debian 11.0.9+ 含 |

平台：Linux 为主目标（持续测试），Windows 次目标（持续测试），macOS/Solaris 社区测试。另有 8u/11u 下游 backport（Red Hat 等），这是「老 LTS 也要低延迟」场景选 Shenandoah 的理由。

**注意**：「Oracle 不含」的原因社区通常归结为 Oracle 不参与其维护/验证，而非 GPL 许可证问题（代码本身在 OpenJDK 主线，GPLv2+CE）；wiki 只陈述事实未解释动机，此处不做过度归因。**面试答「Oracle 构建没有，用 Temurin/Corretto/Red Hat 等」即可，别答成「许可证不允许」。**

### 6.6 分代 Shenandoah（JDK 24/25，加分项）

| 版本 | 事件 | JEP |
| --- | --- | --- |
| JDK 24 | 分代 Shenandoah 实验引入：`-XX:+UseShenandoahGC -XX:+UnlockExperimentalVMOptions -XX:ShenandoahGCMode=generational` | 404 |
| JDK 25 | 分代模式转为**产品特性**，不再需要 UnlockExperimentalVMOptions；**默认仍是单代** | 521 |
| 未来 | 分代成为默认（JEP 535，尚未交付到本文基线） | 535 |

JEP 521 未给出量化暂停/吞吐承诺，只声明经过 DaCapo、SPECjbb2015、SPECjvm2008、Heapothesys 等基准与生产负载验证。面试提到「Shenandoah 也在分代化，JDK 25 产品化」即可体现版本跟进。

---

## 7. 对比与选型（核心章）

### 7.1 三收集器对比总表

| 维度 | G1 | ZGC（JDK 25 分代） | Shenandoah |
| --- | --- | --- | --- |
| 暂停量级 | 几十~几百 ms，随堆/存活集增长 | **亚毫秒**，不随堆/存活集/根集增长（JDK 16+） | 毫秒级，目标与堆规模解耦 |
| 转移 | STW | 并发（加载屏障兜底） | 并发（LRB 兜底）+ 并发更新引用 |
| 标记 | SATB + 写屏障 | 分代：写屏障标记；非分代历史：加载屏障标记 | SATB + 写屏障 |
| 吞吐损失 | 基准 | 经验值约 10%~15% 量级（JEP 333 目标 ≤15%；ACM TOPLAS 2022 实测 SPECjbb 32G 约 -10%，堆越大差距越小） | 同量级，负载相关 |
| 内存开销 | RSet/卡表 | 转发表 + 记忆集位图（堆外）；**不支持压缩 oops**；历史多重映射 3× 虚拟地址 | mark word 转发（无额外字）；**支持压缩 oops**；连接矩阵等 |
| CPU 开销 | 中 | 并发阶段抢 CPU，核少时痛 | 同左，且多一遍并发引用更新 |
| 堆规模 | 几 GB~几十 GB 舒适 | **8MB~16TB**（官方口径） | 中小堆到大堆均可，压缩 oops 下小堆更省 |
| 版本可用性 | JDK 9+ 默认 | JDK 11 实验 / 15 生产 / 21 分代 / 25 仅分代 | JDK 12 实验 / 15 生产 / 25 分代产品化 |
| 发行版 | 全部 | 全部主流 | **Oracle 构建不含**；Temurin/Corretto/Zulu/Red Hat 等含 |
| 兜底形态 | Full GC（STW） | Allocation Stall（阻塞分配线程） | Degenerated / Full GC（STW） |

> 吞吐数字是**经验值**：JEP 333 的 15% 是设计目标上限，ACM TOPLAS《Deep Dive into ZGC》的 -10% 是 SPECjbb2015 32G 堆实测；不同负载（读写比、分配率、存活集）差异很大，面试引用时务必带「量级/基准相关」限定词。

### 7.2 什么时候选 ZGC

- **大堆 + 延迟敏感**：交易撮合、支付网关、实时竞价（RTB）、行情推送——P999 暂停是 SLA 硬指标，堆几十 GB 到 TB 级；
- **想摆脱 GC 调参**：ZGC 可调参数极少（核心就是 `-Xmx` 与 `ConcGCThreads`），没有 G1 那一堆 region/暂停目标参数的心智负担；
- **JDK 21+ 新项目**：分代 ZGC 已把 CPU/内存开销压下来，高分配率服务也能扛（JEP 439 Cassandra 数据）；
- **需要把空闲内存还给 OS**：`ZUncommit` 默认开启，容器/多租户环境友好（见 7.4）。

### 7.3 什么时候不该选

| 场景 | 原因 | 更优选 |
| --- | --- | --- |
| 吞吐优先的批处理/ETL | 并发 GC 抢 CPU + 屏障成本，吞吐不如 Parallel/G1 | Parallel / G1 |
| 小堆（<4GB）且内存紧张 | ZGC 无压缩 oops，元数据/转发表开销占比高 | G1 / Shenandoah（支持压缩 oops） |
| CPU 核数少（≤2~4 核） | 并发标记/转移线程与业务线程抢核，得不偿失 | Serial / G1 |
| 分配率极高但堆给得小 | 并发回收追不上分配 → Allocation Stall 频发 | 先加堆，或换分代收集器 |
| 锁定 Oracle JDK 又想要 Shenandoah | Oracle 构建不含 | 换发行版，或用 ZGC |

ACM TOPLAS 论文的实测佐证：32G 堆跑 SPECjbb 时 ZGC/Shenandoah 都出现大量 allocation stall（非分代、headroom 不足），**堆给够是低延迟收集器的前提**——「内存换延迟」不是修辞，是硬约束。

### 7.4 关键参数速查（默认值已对照 jdk25u `z_globals.hpp` 核验）

| 参数 | 默认 | 作用与调法 |
| --- | --- | --- |
| `-Xmx` | — | **最重要的参数**：堆 = 存活集 + 并发回收 headroom。宁可给大 |
| `-XX:SoftMaxHeapSize` | 未显式设堆时自动取 MaxHeapSize 的 90%（`ZArguments::initialize_heap_flags_and_sizes` 核验） | 软上限：尽量不超过，但为防 stall 允许突发到 Xmx。例：`-Xmx5g -XX:SoftMaxHeapSize=4g` |
| `-XX:ConcGCThreads` | 启发式自动 | 并发 GC 线程数 = GC 能吃多少 CPU。给多了抢业务，给少了追不上分配 |
| `-XX:ZCollectionInterval` | 0（关闭；是 `ZCollectionIntervalMajor` 的兼容别名） | 定时强制 GC（秒）。另有 `ZCollectionIntervalMinor/Major`（默认 -1） |
| `-XX:+ZProactive` | true | 主动 GC：空闲时也找机会回收，降低突发压力。吞吐极端敏感可关 |
| `-XX:+ZUncommit` | true | 归还未用物理内存给 OS；`Xms==Xmx` 时隐式失效 |
| `-XX:ZUncommitDelay` | 300 秒 | 内存闲置多久后才可归还 |
| `-XX:ZAllocationSpikeTolerance` | 2.0 | 分配尖峰容忍系数，影响启发式提前量 |
| `-XX:ZFragmentationLimit` | 5.0 | 允许的最大碎片率，影响转移集选择 |

```bash
# 延迟敏感网关的典型起步配置（JDK 25）
java -XX:+UseZGC \
     -Xms8g -Xmx8g \
     -XX:SoftMaxHeapSize=7g \
     -XX:ConcGCThreads=4 \
     -Xlog:gc*:file=gc.log:time,uptime,level,tags \
     -jar gateway.jar
```

### 7.5 ZGC 的「内存换延迟」账本

| 支出 | 换来了什么 |
| --- | --- |
| 更大的堆 headroom（存活集之外预留并发回收空间） | 转移/标记期间用户线程照常分配，不停顿 |
| 堆外转发表 + 记忆集位图 | 并发转移的正确性兜底、分代根扫描 |
| 每次读/写引用的屏障指令 | 把 STW 大成本摊薄成运行期小成本 |
| 并发 GC 线程的 CPU | 标记/转移/引用更新不占用户线程时间片 |
| （历史）3× 虚拟地址空间 | 非分代加载屏障的 O(1) 颜色切换 |

**一句话立场**：ZGC 不是「更先进的 G1」，而是**另一种成本结构**——用持续的内存与 CPU 支出，买断「暂停随堆增长」这个风险。延迟是 SLA 时这笔买卖划算；吞吐是 KPI 时不划算。

### 7.6 补：紧凑对象头（Compact Object Headers）与 ZGC 的边界

- ZGC **不使用压缩 oops**（`jdk25u` `zArguments.cpp`：`// CompressedOops not supported`，强制 `UseCompressedOops=false`），但它与**压缩类指针**是两回事：二者自 JDK 15 解耦（JDK-8241825，动机之一正是「ZGC 下每个对象浪费 32 位」），所以 ZGC 可以带压缩类指针。
- 紧凑对象头把 mark word 与压缩类指针（22 位编码）合成 **64 位**（原 96~128 位）：JEP 450（JDK 24 实验）→ JEP 519（JDK 25 产品特性，**默认关闭**，需 `-XX:+UseCompactObjectHeaders`，不再需要 unlock）→ JEP 534（JDK 27 默认）。
- 与 GC 的边界在「转发」：非 ZGC 收集器把转发指针编码进对象头低 42 位（寻址上限 8TB），因此 **>8TB 堆且非 ZGC 时紧凑头被禁用**；ZGC 用独立转发表、不覆写对象头，**不受该 8TB 限制**（JEP 450 原文）。紧凑头还要求压缩类指针，`Arguments::set_compact_headers_flags` 会在未显式关闭时强制打开它。
- 实践：JDK 25 上用 `-XX:+PrintFlagsFinal | grep -E 'CompactObjectHeaders|CompressedClassPointers'` 确认组合生效；收益需实测（JEP 519 引 SPECjbb2015：堆少 22%、CPU 少 8%）。对象布局见 [内存区域与对象布局](memory-areas-and-object-layout.md)，版本演进见 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)。

---

## 8. 边界与排查

### 8.1 Allocation Stall：ZGC 也会「卡」

**结论**：ZGC 没有传统意义的 Full GC，但有 **Allocation Stall**——当分配速率超过回收速率、堆 headroom 耗尽时，**分配线程被阻塞**等待 GC 腾出内存。这是 ZGC 的「Full GC 等价物」，但形态不同：它阻塞的是**正在分配的那个线程**，不是全局 STW。

jdk25u 源码路径（已核验，`zPageAllocator.cpp`）：

```cpp
bool ZPageAllocator::alloc_page_stall(ZPageAllocation* allocation) {
  ZStatTimer timer(ZCriticalPhaseAllocationStall);   // 关键阶段名 "Allocation Stall"
  EventZAllocationStall event;                       // JFR 事件 jdk.ZAllocationStall
  ...
  // Start asynchronous minor GC
  const ZDriverRequest request(GCCause::_z_allocation_stall, ZYoungGCThreads, 0);
  ZDriver::minor()->collect(request);
  // Wait for allocation to complete or fail
  const bool result = allocation->wait();
  ...
}
```

要点：

- 分代 ZGC（JDK 25）stall 时触发的是**异步 minor GC**（`GCCause::_z_allocation_stall`，日志 cause 字符串 "Allocation Stall"，`gcCause.cpp` 核验），分配线程在信号量上等待；
- 日志中可见 `Allocation Stall` 关键阶段（`-Xlog:gc+phases`）与 cause 为 "Allocation Stall" 的收集；JFR 有 `jdk.ZAllocationStall` 事件（含分配类型与大小）；
- 非分代历史日志的经典形态是 `Garbage Collection (Allocation Stall)`；分代日志体系改为 Minor/Major Collection + 关键阶段，**读旧文章日志样例时注意版本**；
- 持续 stall 的尽头是 OOM（`check_out_of_memory_during_initialization` / 分配失败路径）。

**排查与治理**（详见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)、[性能工具与排查](performance-tools-and-troubleshooting.md)）：

| 手段 | 说明 |
| --- | --- |
| 加 `-Xmx` / 调 `SoftMaxHeapSize` | headroom 不足是首因；先确认存活集到底多大（GC 日志的 live 数据） |
| 加 `ConcGCThreads` | 回收速率不够时给 GC 更多 CPU（前提是机器有余量） |
| 降分配率 | 对象池、减少临时对象、批处理改流式——治本 |
| 升级分代（JDK 21+） | 分代显著降低 stall 风险（JEP 439 目标之一） |
| 查内存泄漏 | 存活集持续增长时，加堆只是续命；用 JFR leak profiler / heap dump |

### 8.2 CPU 飙高与并发线程数

**现象**：切到 ZGC 后机器 CPU 使用率上升、业务吞吐下降。

**机制**：并发标记/转移/引用处理线程持续吃 CPU；`ConcGCThreads` 默认按可用处理器数启发式设定。核数少时 GC 与业务互相踩踏，stall 反而更多。

**排查**：`top`/`pidstat` 看 GC 线程占比——ZGC 工作线程名以 `Z` 开头（分代下为 `ZWorkerYoung` / `ZWorkerOld`，调度线程 `ZDirector`），**不含「ZGC」字样**，用 `jcmd <pid> Thread.print` 可确认；`-Xlog:gc+task` 或 JFR 看并发阶段耗时；对照 `ConcGCThreads` 实际值（`java -XX:+UseZGC -XX:+PrintFlagsFinal -version | grep ConcGCThreads`）。

### 8.3 容器 CPU limit 的冲突

**结论**：JVM 按 cgroup 配额推算可用核数，但**配额是「每周期上限」不是「独占核」**。ZGC 启发式按核数开并发线程，容器被限到 2 核却开了 4 个 GC 线程时，GC 与业务在同一个配额池里互相挤占，表现为：GC 周期变长 → headroom 耗尽 → stall → 业务线程阻塞 → 延迟毛刺。

**对策**：

- 显式设 `-XX:ActiveProcessorCount` 与 `-XX:ConcGCThreads`，让 GC 线程数与**真实可用配额**匹配；
- 延迟敏感服务给足 CPU request/limit，避免 GC 与业务抢同一池；
- 监控 throttling（`container_cpu_cfs_throttled_periods_total`）与 GC 日志互证。

### 8.4 日志解读速查

```bash
java -XX:+UseZGC -Xlog:gc*=info:file=gc.log:time,uptime,level,tags -jar app.jar
```

| 日志关键词 | 含义 | 动作 |
| --- | --- | --- |
| `Minor Collection (Allocation Rate)` | 正常：分配速率触发的 young 回收 | 无需处理 |
| `Major Collection (Allocation Rate/Proactive/...)` | young+old 全量回收 | 频率高则查存活集/泄漏 |
| `Warmup` / `Timer` / `Proactive` / `High Usage` | 其他 GC cause（`gcCause.cpp` 核验） | 了解触发源即可 |
| `Allocation Stall` | 分配线程被阻塞 | 按 8.1 治理 |
| `Major Collection (Metadata GC Threshold)` | 元空间压力触发的一次 non-urgent major GC（`ZCollectedHeap::collect` 核验） | 查类加载/动态代理泄漏 |

> 非分代旧日志（JDK 11~23）的收集行前缀是 `Garbage Collection (<cause>)`；JDK 25 只有分代，统一为 `Minor Collection (...)` / `Major Collection (...)`（`zStat.cpp` 的 `log_info(gc)("%s (%s)", name(), GCCause::to_string(cause))`）。读旧文章样例时先对版本。

---

## 9. 高频追问集

**Q1：着色指针为什么只能在 64 位上做？**
期望答案：需要空闲位存元数据 + 足够地址空间。非分代借高 4 位、留 42~44 位偏移（4~16TB），还要开多重映射视图；32 位指针既无空闲位也无地址空间。推论：ZGC 不支持压缩 oops。分代把元数据挪到低 16 位，同样需要 64 位宽度。

**Q2：加载屏障和写屏障的成本差异？**
期望答案：成本位置不同——读屏障拦「读引用」，写屏障拦「写引用」，快路径都是一次判断。真正差异是设计目标：ZGC 加载屏障兜底**并发转移**（G1 写屏障做不到，G1 转移仍 STW）；分代 ZGC 两者都有（写屏障管标记 + 记忆集）。读写比决定谁触发更频繁，JIT 内联后快路径成本都很低。

**Q3：ZGC 为什么吞吐低于 G1？**
期望答案：三笔持续成本——并发 GC 线程抢 CPU、每次引用访问的屏障指令、更大 headroom 带来的缓存/内存压力。量级约 10%~15%（JEP 333 目标 ≤15%，实测负载相关）。这是「买断暂停风险」的价格，不是实现缺陷。

**Q4：分代 ZGC 为什么要加写屏障？**
期望答案：① 记录 old→young 跨代引用（记忆集位图，双缓冲），young 收集不用扫全 old；② JEP 439 把标记职责从加载屏障挪到写屏障，加载屏障只剩去颜色 + 重定位，两代用独立颜色位独立标记。颜色位里的 Remembered 位让「已记录字段」的重复写走快路径。

**Q5：多重映射为什么在分代 ZGC 中取消？**
期望答案：分代需要更多元数据位（两代标记 + remembered + finalizable + remapped 共 12 位），高位放不下；挪到低 16 位后必须显式掩码还原地址，「换颜色 = 换视图」失效；顺带消除 3× 虚拟映射的工具口径问题。注意多重映射浪费的是虚拟地址空间，不是物理内存。

**Q6：ZGC 有没有 STW？**
期望答案：有，但数量与周期相关——非分代一轮固定三处（Pause Mark Start / Pause Mark End / Pause Relocate Start）；分代 ZGC 的 **Minor 与 Major 周期各自都有** Mark Start / Mark End / Relocate Start（`zGeneration.cpp` 中 young 与 old 各有一套 pause phase，Major 的 Mark Start 同时覆盖两代）。这些暂停只做根入口与状态翻转；JDK 16（JEP 376）把线程栈处理并发化（栈水位线）后，safepoint 典型 <1ms 且不随堆/线程数增长。「完全无暂停」是错误表述。

**Q7：Shenandoah 与 ZGC 怎么选？**
期望答案：先看硬约束——Oracle JDK 没有 Shenandoah；老 LTS（8u/11u）要低延迟看 Red Hat backport。再看技术：ZGC 大堆亚毫秒标杆、参数少、JDK 21+ 分代成熟；Shenandoah 支持压缩 oops、小堆内存友好、有独立并发引用更新阶段。两者吞吐成本同量级，延迟 SLA 极苛刻且堆大优先 ZGC。

**Q8：Allocation Stall 是什么？和 Full GC 什么关系？**
期望答案：分配速率 > 回收速率、headroom 耗尽时，分配线程被阻塞等 GC（jdk25u 中触发异步 minor GC，JFR `jdk.ZAllocationStall`）。它是 ZGC 的「Full GC 等价物」但**不是全局 STW**。治理：加堆、加 ConcGCThreads、降分配率、上分代、查泄漏。Shenandoah 的对应物是 Degenerated/Full GC（全局 STW），形态不同。

**Q9：Shenandoah 的 Brooks 指针什么时候移除的？**
期望答案：JDK 13——LRB 引入（JDK-8225516）+ 独立转发字消除（JDK-8225530/8224584），转发信息改存 mark word（低 2 位 0b11）。jdk12u 源码还有 read_barrier，jdk13u 起只剩 load_reference_barrier。答「JDK 24/25」是错的（那是分代 Shenandoah 的时间点）。

**Q10：JDK 25 上 `-XX:-ZGenerational` 会怎样？**
期望答案：打印 obsolete 告警，行为仍是分代（JEP 490：非分代代码已删，参数被忽略）；未来版本该参数 expire 后 JVM 拒绝启动。旧脚本应删除该参数。

---

## 10. 参考资料

**官方 JEP（全部已核验）**

- JEP 333: ZGC Experimental（JDK 11）：<https://openjdk.org/jeps/333>（10ms / ≤15% 吞吐目标、Linux/x64）
- JEP 364 / 365: ZGC on macOS / Windows（JDK 14）：<https://openjdk.org/jeps/364>、<https://openjdk.org/jeps/365>
- JEP 377: ZGC Production（JDK 15）：<https://openjdk.org/jeps/377>（4TB→16TB、8MB 最小堆、SoftMaxHeapSize）
- JEP 376: Concurrent Thread-Stack Processing（JDK 16）：<https://openjdk.org/jeps/376>
- JEP 439: Generational ZGC（JDK 21）：<https://openjdk.org/jeps/439>（无多重映射、写屏障、双缓冲记忆集、Cassandra 数据）
- JEP 474: Generational Mode by Default（JDK 23）：<https://openjdk.org/jeps/474>
- JEP 490: Remove Non-Generational Mode（JDK 24）：<https://openjdk.org/jeps/490>（ZGenerational obsolete 行为）
- JEP 189: Shenandoah Experimental（JDK 12）：<https://openjdk.org/jeps/189>
- JEP 379: Shenandoah Production（JDK 15）：<https://openjdk.org/jeps/379>
- JEP 404 / 521: Generational Shenandoah（JDK 24 实验 / JDK 25 产品）：<https://openjdk.org/jeps/404>、<https://openjdk.org/jeps/521>

**官方文档与项目页**

- ZGC 项目页（8MB~16TB、亚毫秒口径）：<https://openjdk.org/projects/zgc/>
- ZGC Wiki：<https://wiki.openjdk.org/display/zgc/Main>
- Shenandoah Wiki（厂商可用性清单）：<https://wiki.openjdk.org/display/shenandoah/Main>
- Oracle JDK 25 GC Tuning Guide · ZGC：<https://docs.oracle.com/en/java/javase/25/gctuning/z-garbage-collector.html>
- JDK 13 Release Notes（LRB / 转发字消除）：JDK-8225516、JDK-8225530；RFR JDK-8224584：<https://mail.openjdk.org/pipermail/shenandoah-dev/2019-May/009717.html>
- ACM TOPLAS 2022《Deep Dive into ZGC》（吞吐实测与 stall 观察）：<https://dl.acm.org/doi/full/10.1145/3538532>

**源码锚点（GitHub openjdk，已逐一核验）**

- 分代位布局与掩码：`jdk25u` `src/hotspot/share/gc/z/zAddress.hpp`（`RRRRMMmmFFrr0000`、`ZPointerLoadGoodMask` 等）、`zAddress.cpp`（`ZGlobalsPointers::initialize`）、`src/hotspot/cpu/x86/gc/z/zAddress_x86.cpp`（`ZPlatformAddressOffsetBits` 42~44 位）
- 屏障与自愈：`zBarrier.inline.hpp`（`ZBarrier::load_barrier_on_oop_field_preloaded`、`ZBarrier::self_heal`）、`zBarrierSetRuntime.cpp`、`zStoreBarrierBuffer.hpp`
- 转发表 / 记忆集 / 调度：`zForwardingTable.hpp`（`ZForwardingTable::get`）、`zRemembered.hpp`、`zGeneration.hpp`（`ZGenerationYoung/ZGenerationOld`）、`zDriver.hpp`
- 分配停顿：`zPageAllocator.cpp`（`ZPageAllocator::alloc_page_stall`）、`src/hotspot/share/gc/shared/gcCause.cpp`（"Allocation Stall"）
- 参数默认值：`z_globals.hpp`、`zArguments.cpp`（`ZArguments::initialize_heap_flags_and_sizes`，SoftMax 90% ergo）
- 非分代历史布局：`jdk11u` `src/hotspot/os_cpu/linux_x86/gc/z/zGlobals_linux_x86.hpp`（42 位 / 4TB / 三视图）、`jdk17u` `src/hotspot/cpu/x86/gc/z/zGlobals_x86.cpp`（动态 42~44 位）
- Shenandoah：`jdk25u` `src/hotspot/share/gc/shenandoah/shenandoahBarrierSet.hpp`（`load_reference_barrier`）、`shenandoahForwarding.hpp`（`ShenandoahForwarding::try_update_forwardee`）、`shenandoahPhaseTimings.hpp`（阶段名）、`shenandoah_globals.hpp`（`ShenandoahSATBBarrier`）；Brooks 移除对照 `jdk12u` vs `jdk13u` 同名头文件

**兄弟专题**

- [GC 基础与算法](gc-fundamentals-and-algorithms.md)、[G1 收集器](g1-collector.md)、[经典收集器与 CMS](classic-collectors-and-cms.md)
- [GC 调优与内存问题](gc-tuning-and-memory-issues.md)、[性能工具与排查](performance-tools-and-troubleshooting.md)
- [内存区域与对象布局](memory-areas-and-object-layout.md)、[JVM 演进与生态](jvm-evolution-and-ecosystem.md)、[JIT 编译与优化](jit-compilation-and-optimizations.md)
- 跨主题：[虚拟内存与分页](../../../operating-system/virtual-memory-and-paging.md)（多重映射的页表别名本质）

---

## 附：一页速记

**目标与路线**
1. G1 暂停随堆/存活集增长（根扫描 + STW 转移）；ZGC/Shenandoah 把转移也并发化，暂停与堆规模解耦。
2. 两条路线：ZGC 着色指针 + 加载屏障（读时自愈）；Shenandoah Brooks 间接层（JDK 12）→ LRB + mark word 转发（JDK 13 起）。

**ZGC 机制**
3. 非分代（JDK 11~23）：高 4 位颜色（marked0/1、remapped、finalizable），42 位偏移 4TB（后续版本动态至 44 位 16TB），三重 mmap 视图，ps 显示 3×。
4. 加载屏障：快路径位测试，坏颜色查 ZForwardingTable（堆外、按页），CAS 自愈写回，只升级不降级。
5. 三次极短 STW + 全并发；JDK 16 栈水位线（JEP 376）后亚毫秒。
6. 分代（JDK 21 JEP 439）：元数据在低 16 位（remembered/finalizable/markedYoung/markedOld/remapped），**无多重映射**；写屏障管标记 + 双缓冲位图记忆集；栈上无色指针。
7. 版本线：11 实验(333) → 14 mac/win(364/365) → 15 生产(377) → 16 亚毫秒(376) → 21 分代(439) → 23 默认分代(474) → 24 删非分代(490) → 25 仅分代；ZGenerational 在 24/25 是 obsolete 告警、行为不变。

**Shenandoah**
8. Red Hat 主导；12 实验(189) → 15 生产(**379**，不是 377)；Oracle 任何构建都不含；Temurin/Corretto/Zulu/Red Hat 11.0.9+ 含。
9. SATB 标记 + 并发转移 + **并发更新引用**（比 ZGC 多一遍主动扫描）；兜底是 Degenerated/Full GC（全局 STW）。
10. 支持压缩 oops（ZGC 不支持）；分代模式 JDK 24 实验(404) → 25 产品(521)，默认仍单代。

**选型与排查**
11. 大堆 + 延迟 SLA → ZGC；吞吐批处理 → Parallel/G1；小堆内存紧 → G1/Shenandoah；核少慎选并发 GC。
12. 吞吐损失约 10%~15% 量级（经验值）；堆 8MB~16TB；核心参数 Xmx、SoftMaxHeapSize（未显式设堆时 ergo 90%）、ConcGCThreads；ZUncommit 默认开、300s 延迟。
13. Allocation Stall = 分配线程被阻塞（触发异步 minor GC），不是全局 STW；治理：加堆、加 GC 线程、降分配率、上分代、查泄漏。
14. 容器 CPU limit 与 GC 线程数冲突 → 显式 ActiveProcessorCount/ConcGCThreads，监控 throttling。

**一句话**
> 低延迟 GC 的全部秘密，是把「停下来统一搬家」换成「边跑边搬、谁撞见旧地址谁负责修正」——你付出的每一分内存与 CPU，都是在为这个「不停」买单。