# G1 收集器：Region、RSet、Mixed GC、暂停预测与调优

> 一句话概括：G1 把堆切成约 2048 个 Region，用「记忆集（RSet）+ 写屏障」把跨区引用记下来，从而能**只挑回收价值最高的一批 Region 做复制整理**，在 `MaxGCPauseMillis` 预算内凑出收集集合（CSet）——
> 它的全部能力（无碎片、可预测暂停、整堆收集）与全部的坑（RSet 内存、写屏障开销、Humongous、evacuation failure 退化 Full GC），都来自「Region 化 + 增量复制」这一次交换。

预计阅读时间：大约 95 分钟

所属主题：[JVM 常见面试题总结](summary.md)

本文以 **JDK 25 LTS（HotSpot，OpenJDK `jdk25u` 仓库）** 为基线。Java 侧源码锚点用 `类名#方法名`，HotSpot C++ 侧用 `类名::方法名` 并给出 `src/hotspot/share/...` 路径（G1 主体在 `gc/g1/`）。与 JDK 8/11/17/21 等的差异单独注明；凡未对照官方文档或源码核验的项，文中明确标注「未核验」。部分 flag 默认值与 GC 日志在本地 OpenJDK 23.0.2 上实测佐证（统一日志格式自 JDK 9 起稳定，与 JDK 25 一致），实测处会注明。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

> 阅读前提醒：G1 在 JDK 18 与 JDK 25 两次重写了记忆集实现，网上大量「sparse/fine/coarse 三级粒度」「`G1Policy::next_collection_set`」「8u40 eager reclaim」「Region 向下取 2 的幂」的说法**对应的是旧版本或本身有误**。本文以 jdk25u 源码为准，旧实现作为历史对照保留，版本归属逐一标注。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.2、4.1、4.3、8.1~8.2、9 | G1 是什么、Region/Humongous、Young/Mixed/Full 三种暂停、为什么默认、最小调优 |
| 中级（1~3 年） | 全部，重点 2.3、3、4.2、5、6、7 | RSet 与写屏障、并发标记五阶段、SATB、暂停预测、晋升与分配担保 |
| 高级（3 年+） | 3.3~3.5、4.4、6.2~6.3、7.3、8.3~8.4 | G1CardSet 容器与粗化、JEP 475 后期屏障展开、自适应 IHOP、evacuation failure 与 self-forwarding、日志排查 |
| 选型/架构 | 1.3、2.4、3.4、8.5、9 Q7 | G1 vs CMS/Parallel/ZGC 的本质差异、RSet 内存账、什么场景不该用 G1 |

目录：

1. G1 定位与设计目标
2. Region 与 Humongous
3. RSet 与卡表（核心）
4. GC 模式与完整流程（核心）
5. SATB 在 G1 中的落地
6. 暂停预测模型
7. 分配与晋升
8. 调优实践（JDK 25 视角）
9. 高频面试追问集
10. 参考资料

---

## 1. G1 定位与设计目标

### 1.1 Garbage First 这个名字从哪来

**结论**：G1（Garbage-First）是一款**面向服务端、整堆、分代、增量复制整理**的收集器，名字直译「垃圾优先」——它优先回收**垃圾最多（回收价值最大）的 Region**，而不是按地址顺序或按代际整片回收。

Oracle 官方文档对名字的解释：G1 先做并发全局标记确定整堆存活情况，然后「collects these regions first, which often yields a large amount of free space. This is why this method of garbage collection is called Garbage-First」——先收那些能腾出最多空间的区域。

三个定位关键词：

| 关键词 | 含义 |
| --- | --- |
| 整堆收集器 | 既管新生代也管老年代，不像 CMS 只管老年代、需要搭配 ParNew |
| 大堆 + 可控暂停 | 设计目标是几 GB 到几十 GB 堆、暂停目标几百毫秒量级，`-XX:MaxGCPauseMillis` 默认 **200ms** |
| 复制整理（evacuating） | 把存活对象**复制**到空 Region，天然无碎片，代价是要预留目的地空间 |

**JDK 9 起默认**：JEP 248「Make G1 the Default Garbage Collector」在 JDK 9 把 32/64 位 server 配置的默认收集器从 Parallel 换成 G1，理由是「Limiting GC pause times is, in general, more important than maximizing throughput」。注意这是 **server 配置**；客户端/小内存机器仍可能默认 Serial。

### 1.2 逻辑分代、物理不分代

**结论**：G1 仍然有 Eden / Survivor / Old 的**逻辑分代**，但物理上堆被切成等大的 Region，**每个 Region 的角色是动态的**——这一刻是 Eden，回收后可能变成 Old，再后来被清空回到空闲池。

```text
传统收集器（Parallel/CMS）：物理上连续的两/三大块
[ Eden | S0 | S1 |        Old（连续）        ]

G1：物理上是等大 Region 网格，角色动态贴标签
[E][E][S][O][O][H][H][ ][E][O][S][ ][O][E]...
 E=Eden S=Survivor O=Old H=Humongous 空=Free
```

Region 化的收益与代价是理解 G1 一切行为的钥匙：

| 收益 | 机制 |
| --- | --- |
| 增量整理、无碎片 | 每次只复制一部分 Region 的存活对象到空 Region，回收后原 Region 整块清空 |
| 暂停可预测 | 回收成本 ≈ 选中 Region 的存活对象量，可以「挑便宜的收」来凑预算 |
| 灵活分代 | 新生代大小不再固定，G1 按暂停目标动态增减 Eden Region 数量 |
| 大堆友好 | 不必一次整理整堆，避免 CMS 那种并发模式失败后的超长 Full GC |

| 代价 | 机制 |
| --- | --- |
| RSet 内存 | 每个 Region 要记「谁引用了我」，跨区引用越多开销越大（见第 3 章） |
| 写屏障开销 | 每次引用写入都要过 pre/post barrier，吞吐略低于 Parallel |
| 目的地预留 | 复制需要空 Region，预留不足会 evacuation failure（见 7.3） |
| Humongous 特殊处理 | 超大对象跨多个 Region，带来碎片与提前 GC（见 2.3） |

### 1.3 与 CMS 的本质区别

CMS 的机制与失效场景见 [经典收集器与 CMS](classic-collectors-and-cms.md)，这里只给对比结论：

| 维度 | CMS | G1 |
| --- | --- | --- |
| 管理范围 | 仅老年代（新生代需 ParNew） | 整堆 |
| 内存布局 | 连续分代 | Region 网格、逻辑分代 |
| 回收算法 | 标记-清除（**不整理**） | 复制整理（evacuation） |
| 碎片 | 有，累积后触发 Full GC 整理 | 基本无（复制即整理） |
| 并发标记漏标方案 | 增量更新（Incremental Update） | SATB（见第 5 章） |
| 暂停可控性 | 无显式暂停目标，靠经验调参 | `MaxGCPauseMillis` 软目标 + 预测模型选 CSet |
| 跨代引用记录 | 卡表（card table） | 每 Region 记忆集 RSet（卡表的升级形态） |
| 失败退化 | concurrent mode failure → Serial Old | evacuation failure / 分配失败 → Full GC（JDK 10 起并行） |
| 现状 | JDK 9 废弃（JEP 291）、**JDK 14 移除（JEP 363）** | JDK 9 起默认，持续演进 |

**一句话**：CMS 是「老年代并发标记清除」，G1 是「整堆 Region 化增量复制」。G1 用 RSet 内存和写屏障吞吐，换来了无碎片、可预测暂停和整堆统一管理——这正是它取代 CMS 的根本原因。

**追问：G1 既然能整堆回收，为什么还要分代？** 分代假说（绝大多数对象朝生夕死）依然成立。逻辑分代让 G1 把「每次必收的年轻代」和「按性价比挑收的老年代」分开处理：Young GC 频繁而便宜，Mixed GC 才碰老年代。不分代就会退化成每次扫整堆，得不偿失。

---

## 2. Region 与 Humongous

### 2.1 Region 大小怎么定（核验：向上取 2 的幂）

**结论**：堆被划分为约 **2048** 个等大 Region。Region 大小是 2 的幂，**ergonomics 自动决定时落在 1MB~32MB**，用户用 `-XX:G1HeapRegionSize` 手动指定时 JDK 18 起可达 **512MB**。

jdk25u 源码（`G1HeapRegion::setup_heap_region_size`，`src/hotspot/share/gc/g1/g1HeapRegion.cpp`）：

```cpp
void G1HeapRegion::setup_heap_region_size(size_t max_heap_size) {
  size_t region_size = G1HeapRegionSize;
  // G1HeapRegionSize = 0 means decide ergonomically.
  if (region_size == 0) {
    region_size = clamp(max_heap_size / G1HeapRegionBounds::target_number(),
                        G1HeapRegionBounds::min_size(),
                        G1HeapRegionBounds::max_ergonomics_size());
  }
  // Make sure region size is a power of 2. Rounding up since this
  // is beneficial in most cases.
  region_size = round_up_power_of_2(region_size);
  // Now make sure that we don't go over or under our limits.
  region_size = clamp(region_size, G1HeapRegionBounds::min_size(),
                      G1HeapRegionBounds::max_size());
  ...
}
```

边界常量（`G1HeapRegionBounds`，`gc/g1/g1HeapRegionBounds.hpp`）：

```cpp
static const size_t MIN_REGION_SIZE      = 1024 * 1024;       // 1M
static const size_t MAX_ERGONOMICS_SIZE  = 32 * 1024 * 1024;  // 32M（自动上限）
static const size_t MAX_REGION_SIZE      = 512 * 1024 * 1024; // 512M（手动上限）
static const size_t TARGET_REGION_NUMBER = 2048;
```

计算步骤（**注意是向上取整，不是向下**）：

1. `G1HeapRegionSize=0`（默认）→ `max_heap_size / 2048`，再 clamp 到 `[1M, 32M]`；
2. `round_up_power_of_2` **向上**取 2 的幂；
3. 再 clamp 到 `[1M, 512M]`。

| 最大堆 | 堆/2048 | clamp[1M,32M] | 向上取 2 的幂 | 最终 Region |
| --- | --- | --- | --- | --- |
| 512M | 256K | 1M | 1M | 1M |
| 4G | 2M | 2M | 2M | 2M |
| 8G | 4M | 4M | 4M | 4M |
| 16G | 8M | 8M | 8M | 8M |
| 32G | 16M | 16M | 16M | 16M |
| 64G | 32M | 32M | 32M | 32M |
| 128G | 64M | 32M | 32M | 32M（自动封顶 32M） |

flag 定义（`gc/g1/g1_globals.hpp`）：`G1HeapRegionSize` 默认 `0`，`range(0, LP64_ONLY(512*M))`，带约束函数 `G1HeapRegionSizeConstraintFunc`。Oracle JDK 25 文档表述一致：「calculated to render roughly 2048 regions, with a maximum ergonomically determined value of 32 MB. A size given by the user must be a power of 2, and valid values range from 1 to 512 MB」。

**版本差异**：JDK 17 及更早，手动上限也是 32M；**JDK 18（JDK-8275056「Virtualize G1CardSet containers over heap region」）** 把用户可设上限放宽到 512M（自动 ergonomics 仍封顶 32M）。许多旧资料写「1M~32M」只对自动模式或旧版本成立。

**追问：为什么自动模式封顶 32M？** 源码注释给了理由：Region 太大，Cleanup 阶段「找到完全空 Region」的机会变少，回收效率下降。32M 是「Region 数量足够多」与「单 Region 管理开销」的折中。超大堆想减少 Humongous 碎片时才手动调大（见 8.3）。

### 2.2 Humongous 对象：判定与分配路径

**结论**：对象大小**超过半个 Region** 即为 Humongous，直接分配到老年代的**连续多个 Humongous Region**，不走 Eden、不走 TLAB。

判定源码（`G1CollectedHeap`，`gc/g1/g1CollectedHeap.hpp`）：

```cpp
static bool is_humongous(size_t word_size) {
  return word_size > _humongous_object_threshold_in_words;   // 严格大于
}
static size_t humongous_threshold_for(size_t region_size) {
  return (region_size / 2);                                  // 阈值 = 半个 Region
}
```

**边界细节（高频抠字眼）**：源码是 `word_size > 阈值`，即**恰好等于半个 Region 的对象不算 Humongous**。Oracle 文档措辞是「larger or equal the size of half a region」，与源码边界略有出入——**以源码 `>` 为准**。面试答「大于等于半区」是文档口径，答「严格大于半区」是源码口径，能指出这个差异是加分项。

分配路径（`G1CollectedHeap::attempt_allocation_humongous` → `humongous_obj_allocate`，`gc/g1/g1CollectedHeap.hpp`）：

- 需要 `ceil(对象大小 / Region大小)` 个**连续** Region；
- 对象起点固定在第一个 Region 的起始处；
- **最后一个 Region 的剩余空间被浪费**，直到整个对象被回收才能复用（内部碎片）；
- 不允许 Humongous 大小的 TLAB（源码注释：「We do not allow humongous-sized TLABs」）。

```mermaid
flowchart LR
    A["new byte[3M]<br/>Region=1M"] --> B{"size > 0.5 Region?"}
    B -->|是| C["attempt_allocation_humongous"]
    C --> D["找 3 个连续空闲 Region"]
    D --> E["标记为 StartsHumongous +<br/>2×ContinuesHumongous（属老年代）"]
    E --> F["末尾 Region 剩余空间浪费"]
    B -->|否| G["走 Eden / TLAB 正常分配"]
```

### 2.3 Humongous 的回收与 eager reclaim

**结论**：Humongous 对象一般**只在并发标记结束（Remark）或 Full GC 时回收**；但对「几乎没人引用」的 Humongous（典型是基本类型大数组），G1 会在**每次 Young GC 时机会性地提前回收**（eager reclaim），不必等标记周期。

为什么能提前收：G1 维护老年代之间的跨区引用（RSet），如果一个 Humongous Region **没有任何来自老年代的入引用**，那么唯一可能让它存活的就是年轻代里的引用——而 Young GC 本来就要扫描整个年轻代，顺带就能判定它是否还活着。没人引用 → 直接回收。

**版本归属（重要纠正）**：

| 说法 | 核验结果 |
| --- | --- |
| 「JDK 8u40 引入 humongous eager reclaim」 | **不准确**。Oracle **8u60** Release Notes 明确列出「G1 now collects unreachable Humongous objects during young collections」并引入 `G1EagerReclaimHumongousObjects` 等开关；JDK 9 新特性页同样列出。8u40 引入的是**并发标记类卸载**（`ClassUnloadingWithConcurrentMark`）与 `G1HeapWastePercent` 10→5、`G1MixedGCLiveThresholdPercent` 65→85 的默认值调整 |
| eager reclaim 开关现状 | jdk25u 的 `g1_globals.hpp` 中**已无 `G1EagerReclaimHumongousObjects`**（本地 JDK 23 `PrintFlagsFinal` 亦无），eager reclaim 成为无条件行为；仅保留 `G1EagerReclaimRemSetThreshold`（控制候选 Region 的 RSet 条目上限）。Oracle JDK 25 文档仍提及 `-XX:-G1EagerReclaimHumongousObjects`，属文档滞后。**移除的具体版本未核验** |
| 早期只回收基本类型数组 | 是。最初针对 `typeArray`（基本类型数组）；**JDK 26（JDK-8048180「Eager reclaim of humongous objects with references」）** 扩展到**含引用的 Humongous 对象**（`Object[]` 与普通大对象），在任意 GC 暂停回收无引用者。此为基线之后的演进，了解即可 |

相关锚点：`G1CollectedHeap::is_humongous_reclaim_candidate` / `set_humongous_is_live` / `free_humongous_region`（`gc/g1/g1CollectedHeap.hpp`），候选计数 `_num_humongous_reclaim_candidates`。

### 2.4 Humongous 分配失败与提前 GC

**结论**：Humongous 是 G1 的「麻烦制造者」——它既可能**提前触发 GC**，也可能**直接触发 Full GC**，还制造碎片。

两个关键行为（Oracle JDK 25 文档）：

1. **提前触发并发标记**：「G1 checks the Initiating Heap Occupancy threshold at every humongous object allocation and may force a Concurrent Start young collection immediately」——每次 Humongous 分配都检查 IHOP，超阈值且无标记在跑就立刻来一次 Concurrent Start。日志里会看到 `Pause Young (Concurrent Start) (G1 Humongous Allocation)`（本地实测见 8.4）。
2. **分配失败 → Full GC**：找不到足够连续 Region 时触发 Full GC。文档还描述了一个很慢的兜底：「Humongous objects only move in a last-resort collection effort after a first Full GC failed to free enough contiguous memory for another humongous object allocation in a second Full GC in the same pause」——第一次 Full GC 没腾出连续空间，才会在同一次暂停里的第二次 Full GC 中移动 Humongous 对象。即便如此，仍可能因末尾 Region 空间不可用而 OOM。

**实践**：频繁分配大数组（大缓冲区、序列化 byte[]、图片像素）的服务，Humongous 往往是暂停毛刺和 Full GC 的元凶。治理手段见 8.3（调大 Region、对象拆分/池化、避免短命大对象）。

**追问：为什么 Humongous 不参与正常复制整理？** 复制一个跨多 Region 的巨型对象成本极高，且需要同样大的连续目的地。G1 选择「只判存活、不移动」（除非 Full GC 兜底），用碎片风险换复制成本。这是 Region 化对超大对象的固有妥协。

---

## 3. RSet 与卡表（核心）

记忆集（Remembered Set）与卡表（Card Table）的通用概念——「为什么部分收集需要记录跨区引用」「points-into vs points-out」——见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)。本章只讲 **G1 的具体实现**，不重复推导。

### 3.1 RSet 解决什么：points-into

**结论**：G1 每个 Region 有一个 RSet，记录「**谁引用了我**」（points-into）。回收某个 Region 时，只需扫描它的 RSet 找到外部入引用，**不必扫整堆**——这是 G1 能「只收一部分 Region」的前提。

为什么是 points-into 而不是 points-out：回收 Region X 时，要找出「X 之外哪些地方指向 X 内的对象」，以便对象移动后修正这些引用。记「我指向谁」（points-out）对回收 X 没用，记「谁指向我」（points-into）才直接可用。

RSet 条目不是精确到每个引用，而是**精确到卡（card）**：G1 把堆按 **512 字节**（默认，`GCCardSizeInBytes` 可配 128/256/512/1024）切成卡，RSet 记录「哪些卡可能含有指向我的引用」。扫描时再在脏卡内定位具体对象。用「近似位置」换内存——相邻引用往往指向相邻对象，一张卡能覆盖多个引用。

### 3.2 写屏障 → 脏卡队列 → 并发 refinement

**结论**：RSet 不是 GC 时现算的，而是**应用运行时通过 post-write barrier 增量维护**的：引用写入 → 标记脏卡 → 入 dirty card queue → 并发 refinement 线程把脏卡更新进目标 Region 的 RSet。

```mermaid
flowchart TD
    A["应用线程：obj.field = other<br/>（引用写入）"] --> B["post-write barrier<br/>G1BarrierSet::write_ref_field_post"]
    B --> C{"对应卡已脏?"}
    C -->|否| D["标记卡为 dirty<br/>入本线程 G1DirtyCardQueue"]
    C -->|是| E["跳过（去重）"]
    D --> F["线程缓冲满 / 到阈值"]
    F --> G["全局 G1DirtyCardQueueSet"]
    G --> H["并发 refinement 线程<br/>G1ConcurrentRefineThread"]
    H --> I["扫描脏卡，找出跨区引用<br/>更新目标 Region 的 RSet（G1CardSet）"]
    G -.->|refinement 跟不上| J["应用线程自己帮忙 refinement<br/>（mutator refinement，吞吐下降）"]
```

源码锚点（均在 `gc/g1/`）：

| 环节 | 类/方法 | 文件 |
| --- | --- | --- |
| post barrier | `G1BarrierSet::write_ref_field_post` / `write_ref_field_post_slow` | `g1BarrierSet.hpp` |
| 线程级脏卡队列 | `G1DirtyCardQueue`（继承 `PtrQueue`） | `g1DirtyCardQueue.hpp` |
| 全局脏卡队列集 | `G1DirtyCardQueueSet` | `g1DirtyCardQueue.hpp` |
| 并发 refinement 控制 | `G1ConcurrentRefine` / `G1ConcurrentRefineThreadControl` | `g1ConcurrentRefine.hpp` |
| refinement 工作线程 | `G1ConcurrentRefineThread` | `g1ConcurrentRefineThread.hpp` |
| 线程数需求计算 | `G1ConcurrentRefineThreadsNeeded` | `g1ConcurrentRefineThreadsNeeded.hpp` |
| 卡去重缓存 | `G1FromCardCache` | `g1FromCardCache.hpp` |
| RSet 扫描/合并 | `G1RemSet` | `g1RemSet.hpp` |

并发 refinement 线程数由 `-XX:G1ConcRefinementThreads` 控制，默认 `0` 表示 ergonomics 决定（本地 JDK 23 实测为 8，与 `ParallelGCThreads` 同量级）。

**边界/代价**：

- refinement 是**并发**的，不占暂停，但占 CPU；写引用越密集，refinement 越忙。
- 如果 refinement 跟不上脏卡产生速度，**应用线程会被拉去自己做 refinement**（mutator refinement），直接拖慢业务吞吐——这是 G1 在「写多读少、跨区引用密集」负载下的典型代价。
- GC 暂停里仍要处理「来不及 refine 的剩余脏卡」（日志 `Log Buffers` / `Merge Heap Roots` 阶段），所以 RSet 维护质量直接影响暂停。

**追问：RSet 和卡表到底什么关系？** 卡表是「堆按卡切分 + 每卡一个脏标记字节」的全局基础设施，回答「这张卡脏不脏」；RSet 是「按目标 Region 组织的 points-into 索引」，回答「哪些卡可能指向我」。G1 用卡表做粗粒度脏标记，用 RSet 做按 Region 的检索——**RSet 是卡表之上的、面向部分收集的第二层结构**。传统分代收集器只有卡表（老年代→新生代扫一遍脏卡即可），G1 因为要任意挑 Region 收，必须升级为 per-region RSet。

### 3.3 RSet 实现的两次重写（版本归属是高频考点）

这是网上资料最混乱的地方，务必分清三代实现：

**① 经典三级粒度（JDK 17 及更早）**

每个 Region 的 RSet 用三种容器按密度升级：

| 粒度 | 结构 | 记录内容 |
| --- | --- | --- |
| sparse | 哈希表：region → 卡索引数组 | 少量来源 Region 的少量卡 |
| fine | 哈希表：region → 卡位图 | 某来源 Region 的较多卡（每 Region 一个 bitmap） |
| coarse | 位图：region 集合 | 只记「哪些来源 Region 指向我」，扫描时整区扫 |

密度升高时 sparse → fine → coarse 粗化。问题（JDK-8017163 描述）：容器粒度不均衡（sparse 与 fine 之间内存跳变巨大）、各自管理内存难以归还 OS、加元素要全局锁。

**② G1CardSet 重写（JDK 18，JDK-8017163「G1: Refactor remembered sets」）**

jdk25u 中 `G1HeapRegionRemSet`（`gc/g1/g1HeapRegionRemSet.hpp`）内部持有一个 `G1CardSet*`（`card_set()`），不再是 sparse/fine/coarse 三表。`G1CardSet`（`gc/g1/g1CardSet.hpp`）用**一个 ConcurrentHashTable** 管理卡容器，容器类型按密度**无锁粗化**：

```text
// g1CardSet.hpp 中的粗化路径注释
ContainerInlinePtr -> ContainerArrayOfCards -> ContainerHowl -> Full
Free -> ContainerInlinePtr -> ContainerArrayOfCards -> ContainerBitMap -> Full
```

| 容器 | 含义 |
| --- | --- |
| inline（ContainerInlinePtr） | 极少卡（3~5 个）直接编码进指针，零额外内存 |
| ArrayOfCards | 卡索引数组 |
| Howl / BitMap | Howl 是「ContainerPtr 数组」元容器，把 Region 切成 chunk，每 chunk 一个位图 |
| Full | 整区全脏，GC 时整区扫描 |

内存由 `G1CardSetMemory` / `G1MonotonicArena`（`gc/g1/g1MonotonicArena.hpp`）按 arena 管理，可并发归还 OS。官方邮件列表称某些基准下 RSet 内存降到 JDK 16 的约 25%。**所以「G1 RSet 一定占堆 10%~20%」是旧实现的经验值，JDK 18+ 已大幅改善**（见 3.4）。

**③ 分组共享 CardSet（JDK 25，JDK-8343782）**

Oracle JDK 25 Release Notes：「G1 Reduces Remembered Set Overhead by Grouping Regions into Shared Card Sets」——Remark 之后，把**预计会被一起回收的多个老年代 Region 分成一组，共享一个 G1CardSet**，组内 Region 之间的互相引用**不再单独记录**（反正一起收）。收益是 RSet 内存与暂停中的 merge 时间进一步下降；代价是 evacuation 灵活性降低（共享 CardSet 的 Region 必须一起收）。

**④ 年轻代单一 RSet（JDK 22~24 之间，精确版本未核验）**

Oracle **JDK 24** G1 概览的 Remembered Set 节原文：「normally every region has its own remembered set, but young generation regions use a single remembered set for all young generation regions」（<https://docs.oracle.com/en/java/javase/24/gctuning/garbage-first-g1-garbage-collector1.html>）——因为 Young/Mixed GC 总是回收整个年轻代，没必要每个年轻 Region 各记一份。JDK 21 文档仍是 per-region；JDK 25 文档已改按「groups of regions」描述（见 ③）。因此引入版本落在 **JDK 22~24** 区间，精确版本**未单独核验**。

**追问：面试被问「RSet 三级粒度」怎么答？** 先答经典 sparse/fine/coarse 表明你懂原理，再补一句「这是 JDK 17 及更早的实现；JDK 18 用 G1CardSet（inline/array/bitmap/howl/full + ConcurrentHashTable）重写了，JDK 25 又做了分组共享」——版本意识是高级候选人的分水岭。

### 3.4 RSet 内存开销：为什么 G1 小堆不划算

**结论**：RSet 是 G1 最主要的额外内存开销，**与跨区引用密度正相关**。旧实现（JDK ≤17）在跨区引用密集的应用中可达堆的 **10%~20%**（社区经验值，JDK-8017163 描述确认了严重内存问题；**该百分比为经验估计，非官方精确数字**）；JDK 18 重写后显著下降，JDK 25 分组共享再降。

为什么小堆不划算：

- RSet、卡表、写屏障、refinement 线程都是**固定/半固定开销**，堆越小，这些开销占比越高；
- 小堆本来 Young GC 就快，G1 的「可预测暂停」优势不明显，反而白白背了 RSet 内存和屏障吞吐损失；
- 因此 **< 4G 且吞吐优先**的场景，Parallel（甚至 Serial）往往比 G1 更合适（见 8.5）。

**追问：怎么观测 RSet 占了多少内存？** 开 NMT（`-XX:NativeMemoryTracking=summary`）看 GC 类别下的 card set 子项（JDK 18 起 NMT 有 `mtGCCardSet`）；或 `-Xlog:gc+remset=debug` 看 RSet 统计。详细工具用法见 [性能工具与排查](performance-tools-and-troubleshooting.md)。

### 3.5 JEP 475：后期屏障展开（JDK 24）

**结论**：JDK 24 的 JEP 475「Late Barrier Expansion for G1」把 G1 写屏障的展开时机从 **C2 编译早期**挪到**代码发射（code emission）阶段**，降低 C2 编译开销、提升可维护性与正确性，**目标不是提升运行吞吐而是保持代码质量**。

旧模型的问题（JEP 原文）：

- 一个 G1 屏障在 C2 理想图（sea-of-nodes IR）里展开成 **100+ 个 IR 节点、约 50 条 x64 指令**，且要跟着整条优化流水线走，使 C2 编译开销增加 **约 10%~20%**；
- 屏障节点与应用节点混在一起，难以保证「内存访问/safepoint/屏障」的相对顺序，曾导致复杂 bug（如 8242115、8295066）；
- 维护 G1/C2 接口需要精通 C2 内部，GC 开发者难以入手。

新模型三步（复用 ZGC 自 JDK 14 起的成熟机制）：

1. **打标签**：字节码解析时给 IR 内存访问打上「生成屏障所需信息」的标签，不暴露给 C2 优化；
2. **指令选择**：替换为平台/GC 相关指令，屏障仍隐式，预留临时寄存器；
3. **代码发射**：按标签把每条 GC 内存指令展开成「平台内存指令 + 前后屏障代码」，复用解释器的屏障实现 + assembly stub。

候选优化（JEP 列出）：新对象写入免屏障（分配与写入间无 safepoint 时）、基于 null 信息简化（约 60% 的 post-barrier 可简化/移除）、消除冗余解压缩、屏障代码冷热分离布局。

源码锚点：`gc/g1/c2/g1BarrierSetC2.cpp`（jdk25u 中存在，已核验），平台侧 `G1BarrierSetAssembler`（`gc/g1/g1BarrierSetAssembler.hpp` + 各 CPU 目录实现）。

**边界**：JEP 明确**不保留早期展开作为遗留模式**（non-goal），切换对应用透明，唯一可见效果是 C2 开销下降。所以 JDK 24+ 上「G1 写屏障拖慢 JIT 编译」的老问题已结构性缓解。

---

## 4. GC 模式与完整流程（核心）

### 4.0 总流程

G1 在两个大阶段间交替（Oracle JDK 25 文档术语）：**Young-Only 阶段**（只收年轻代，老年代逐渐填满）→ 老年代占用达到 IHOP → **Space-Reclamation 阶段**（Mixed GC 增量收老年代）→ 回到 Young-Only。并发标记周期穿插其中，为 Mixed GC 提供存活信息。

```mermaid
flowchart TD
    subgraph Y["Young-Only 阶段"]
        N["Pause Young (Normal)<br/>复制 Eden+Survivor"] --> N2["反复 Normal Young GC<br/>对象晋升，老年代渐满"]
    end
    N2 --> IHOP{"老年代占用 ≥ IHOP?"}
    IHOP -->|是| CS["Pause Young (Concurrent Start)<br/>= 初始标记，借 Young GC 顺带"]
    CS --> RR
    subgraph CMK["并发标记周期"]
        RR["Root Region Scan（并发）<br/>扫 Survivor→Old 引用"] --> MK["Concurrent Mark（并发，SATB）"]
        MK --> RM["Pause Remark（STW）<br/>清空 SATB 队列、引用处理、类卸载、回收全空 Region"]
        RM --> CL["Pause Cleanup（STW）<br/>统计存活率、按收益排序候选、决定是否 Mixed"]
    end
    CL --> PM["Pause Young (Prepare Mixed)"]
    subgraph SR["Space-Reclamation 阶段"]
        MX["Pause Young (Mixed)<br/>Young + 部分 Old Region"] --> MX2["多轮 Mixed（目标 8 轮）<br/>直到可回收空间 < G1HeapWastePercent"]
    end
    PM --> MX
    MX2 --> N
    FG["Pause Full (G1 Compaction Pause)<br/>整堆标记-整理，JDK 10 起并行"]
    CL -.->|兜底，条件独立判断| FG
    MX2 -.->|兜底，条件独立判断| FG
    FG --> N
```

图中 Full GC 是**兜底路径**：触发条件（evacuation failure 后无空间 / Humongous 分配失败 / 元空间不足 / 标记跟不上分配）**与 IHOP 判定相互独立**，虚线与 IHOP 的「否」分支无关，仅示意它可能出现在任意暂停之后，详见 4.4。

下面分模式展开。注意**新旧术语映射**：旧资料的「初始标记 / 根区域扫描 / 并发标记 / 最终标记 / 清理」五阶段，对应 JDK 25 日志与文档的 `Concurrent Start / (Root Region Scan) / Concurrent Mark / Remark / Cleanup`；Mixed 前还多一个 `Prepare Mixed`。机制不变，名字变了。

### 4.1 Young GC（STW）

**结论**：Young GC 是 STW 的复制收集——把 Eden + Survivor 的存活对象复制到新 Survivor 或晋升到 Old，回收整个年轻代。它是 G1 最频繁的暂停。

机制（`G1YoungCollector::collect`，`gc/g1/g1YoungCollector.hpp`；JDK 25 已把 Young GC 主体从 `G1CollectedHeap` 拆到独立的 `G1YoungCollector`）：

1. **Pre Evacuate**：断开 mutator TLAB、选 CSet（年轻代 Region 必选）、准备；
2. **Merge Heap Roots**：把各 Region 的 RSet 合并成统一待扫卡集合，去重（JDK 18+ 阶段名；旧版叫 Update RS / Scan RS）；
3. **Evacuate**：从根出发复制存活对象。根分三类——外部根（VM 内部结构）、代码根（nmethod 里的引用）、堆根（RSet 记录的跨区入引用）；
4. **Post Evacuate**：引用处理、为下一个 mutator 阶段做准备。

日志子阶段（`-Xlog:gc+phases=debug`）：`Ext Root Scanning`、`Code Root Scan`、`Scan Heap Roots`、`Object Copy`。

**边界**：Young GC 的 CSet 里**年轻代 Region 是必选的**（不能挑），G1 只能通过**调整 Eden Region 数量**（即年轻代大小）来控制 Young GC 成本——这是 6.3「为什么不能定死 -Xmn」的根源。

### 4.2 并发标记周期（为 Mixed GC 备料）

**结论**：并发标记周期确定老年代哪些对象存活，产出「按回收价值排序的候选 Region」，供后续 Mixed GC 挑选。它由一次 Concurrent Start Young GC 触发，大部分工作并发完成。

五阶段（锚点 `G1ConcurrentMark`，`gc/g1/g1ConcurrentMark.hpp`；线程 `G1ConcurrentMarkThread`）：

| 阶段 | STW? | 做什么 | 锚点 |
| --- | --- | --- | --- |
| 初始标记（Concurrent Start） | **STW** | 借一次 Young GC 顺带标记 GC Roots 直接可达对象，**不单独暂停** | `G1Policy::need_to_start_conc_mark` / `decide_on_concurrent_start_pause` |
| 根区域扫描（Root Region Scan） | 并发 | 扫描初始标记留下的 Survivor Region 中指向老年代的引用；**必须在下一次 Young GC 前完成**（否则 Survivor 会被移动） | `G1ConcurrentMark::scan_root_regions` / `scan_root_region` |
| 并发标记（Concurrent Mark） | 并发 | 从根遍历整堆标记存活，SATB 写屏障保证漏标（见第 5 章） | `G1ConcurrentMark::mark_from_roots` |
| 最终标记（Remark） | **STW** | 清空 SATB 队列、引用处理、类卸载、回收全空 Region | `G1ConcurrentMark::remark` |
| 清理（Cleanup） | **STW** | 统计各 Region 存活率、按 gc efficiency 排序候选、决定是否进入 Space-Reclamation（Prepare Mixed） | `G1ConcurrentMark::cleanup` |

Remark 与 Cleanup 之间，G1 并发**重建候选 Region 的 RSet**（`G1ConcurrentRebuildAndScrub`，`gc/g1/g1ConcurrentRebuildAndScrub.hpp`），为 Mixed GC 的精确扫描备料。

**边界/代价**：

- 并发标记占 CPU（`ConcGCThreads`，默认约 `ParallelGCThreads` 的 1/4，按 `(ParallelGCThreads+2)/4` 量级取整），与业务争核；
- 若标记期间老年代涨太快、标记没跑完就满了 → 退化 Full GC；
- 初始标记虽「借」Young GC，但仍是一次 STW；Remark/Cleanup 也是 STW，只是通常很短；
- JDK 25 文档提到 `Concurrent Mark Undo`：Concurrent Start 后若发现没必要标记，会短暂撤销，不进 Remark/Cleanup。

**追问：为什么根区域扫描必须赶在下一次 Young GC 前？** 它扫的是 Survivor Region 里指向老年代的引用，而 Young GC 会移动 Survivor 对象。若扫描没完成就来 Young GC，引用位置就变了。所以 G1 会推迟 Young GC 等根区域扫描完成——这也是「并发标记期间 Young GC 可能变慢」的一个原因。

### 4.3 Mixed GC 与可中止收集（JEP 344）

**结论**：Mixed GC = 年轻代 Region + **一部分**老年代候选 Region 一起收。它**不是一次收完老年代**，而是分多轮（目标 `-XX:G1MixedGCCountTarget=8` 轮）增量回收，每轮在暂停预算内挑性价比最高的老年代 Region。

关键参数（默认值核验自 `gc/g1/g1_globals.hpp` + Oracle JDK 25 文档表）：

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `G1MixedGCCountTarget` | 8 | 一个标记周期后期望的 Mixed 轮数，把老年代回收摊到多轮 |
| `G1HeapWastePercent` | 5 | 可容忍浪费：候选可回收空间低于堆的 5% 时停止 Mixed（不值得再收） |
| `G1OldCSetRegionThresholdPercent` | 10（**experimental**） | 每轮 Mixed 老年代 Region 数上限（占堆 Region 数的百分比） |
| `G1MixedGCLiveThresholdPercent` | 85（**experimental**） | 存活率超过 85% 的老年代 Region 不进候选（收它不划算） |

注意后两个是 **EXPERIMENTAL** flag，设置需 `-XX:+UnlockExperimentalVMOptions`（jdk25u 源码标注 `EXPERIMENTAL`）。

候选排序（`G1CollectionSetChooser::build`，`gc/g1/g1CollectionSetChooser.hpp`）：「sorted by decreasing gc efficiency」——按 **gc efficiency（可回收字节 / 预测回收成本）降序**。垃圾多、RSet 小（跨区引用少）的 Region 排前面，优先收。

**JEP 344（JDK 12）可中止 Mixed**：当预测反复不准、Mixed 可能超预算时，G1 把 CSet 拆成**必选部分（mandatory，含年轻代）+ 可选部分（optional，纯老年代）**。先收必选部分，再在剩余时间内**以 Region 为粒度**逐步收可选部分，每收一块就判断要不要停（abort）。预测恢复准确后，可选部分逐渐缩小到零。

jdk25u 对应锚点（`G1CollectionSet`，`gc/g1/g1CollectionSet.hpp`）：

```cpp
double finalize_young_part(double target_pause_time_ms, G1SurvivorRegions* survivors);
void   finalize_old_part(double time_remaining_ms);
uint   select_optional_collection_set_regions(double time_remaining_ms);
bool   finalize_optional_for_evacuation(double remaining_pause_time);
void   abandon_optional_collection_set(G1ParScanThreadStateSet* pss);
```

`G1YoungCollector::evacuate_initial_collection_set` / `evacuate_optional_collection_set` / `evacuate_next_optional_regions`（`gc/g1/g1YoungCollector.hpp`）执行「先必选后可选、可选分批」的疏散。

**追问：Mixed GC 为什么不一次收完老年代？** 一次收完意味着 CSet 巨大、存活对象复制量巨大，暂停必然超标，违背 G1 的核心承诺。分多轮、每轮挑性价比最高的 Region，才能把每次暂停压在预算内。`G1HeapWastePercent` 则保证「剩下那点垃圾不值得再收」时及时停手，避免无谓暂停。

### 4.4 Full GC：兜底与触发条件清单

**结论**：Full GC 是 G1 的**失败兜底**——整堆 STW 标记-整理（in-place compaction），非常慢，正常调优下应尽量避免。JDK 10（JEP 307）起改为**并行**（此前是单线程 mark-sweep-compact，常被俗称 Serial Old 兜底）。

触发条件清单：

| 触发 | 说明 |
| --- | --- |
| evacuation failure 后仍无空间 | 复制时目的地不够（to-space exhausted），且本次 GC 没腾出任何空间 → 调度 Full GC |
| Humongous 分配失败 | 找不到足够连续 Region；可能触发同暂停内第二次 Full GC 移动 Humongous（见 2.4） |
| 并发标记跟不上分配 | 标记没完成老年代就满了（allocation rate 过高 / IHOP 太晚） |
| 元空间不足 | Metaspace 达到阈值触发 Full GC 卸载类（`Metadata GC Threshold`） |
| 显式 `System.gc()` | 默认触发 Full GC（可用 `-XX:+ExplicitGCInvokesConcurrent` 改为并发周期） |

JEP 307 要点（核验）：并行化 G1 原有的 mark-sweep-compact，线程数同 Young/Mixed，由 `-XX:ParallelGCThreads` 控制；JEP 也指出 Region 化使并行 Full GC「可能比单线程浪费更多空间」。锚点 `G1FullCollector`（`gc/g1/g1FullCollector.hpp`）及 `g1FullGCMarkTask` / `g1FullGCCompactTask` 等。

日志：`Pause Full (G1 Compaction Pause)`。

**边界**：Full GC 期间应用完全停顿，几 GB 堆可达秒级。**看到 Full GC 就该排查**，而不是当作正常现象。排查思路见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

### 4.5 IHOP：什么时候启动并发标记

**结论**：IHOP（Initiating Heap Occupancy Percent）是触发并发标记的老年代占用阈值，默认 `InitiatingHeapOccupancyPercent=45`；JDK 9 起默认开启**自适应 IHOP**（`G1UseAdaptiveIHOP=true`），根据分配速率与标记耗时动态调整，45% 只是「观测数据不足时的初始值」。

**语义核验（重要）**：jdk25u `gc/shared/gc_globals.hpp` 对 `InitiatingHeapOccupancyPercent` 的注释是「The percent occupancy (IHOP) of the **current old generation capacity**」——**按老年代容量占比**，不是整堆。Oracle JDK 21 与 JDK 25 文档均明确「a percentage of the old generation size」。早期（JDK 8 时代）资料多按整堆占比理解；**精确切换版本未核验**，但至迟 JDK 21 已是老年代口径。

自适应机制（`G1AdaptiveIHOPControl::get_conc_mark_start_threshold`，`gc/g1/g1IHOPControl.cpp`）：

```cpp
size_t G1AdaptiveIHOPControl::get_conc_mark_start_threshold() {
  if (have_enough_data_for_prediction()) {
    double pred_marking_time   = predict(&_marking_times_s);     // 预测标记耗时
    double pred_promotion_rate = predict(&_allocation_rate_s);   // 预测晋升/老年代分配速率
    size_t pred_promotion_size = (size_t)(pred_marking_time * pred_promotion_rate);
    // 阈值 ≈ 老年代容量 - (标记期间预计新增 + 年轻代缓冲 + 预留)
    ...
  }
  ...
}
```

类层次（`gc/g1/g1IHOPControl.hpp`）：`G1IHOPControl`（抽象）→ `G1StaticIHOPControl`（固定阈值）/ `G1AdaptiveIHOPControl`（自适应）；老年代分配追踪 `G1OldGenAllocationTracker`（`gc/g1/g1OldGenAllocationTracker.hpp`）。

**自适应解决什么问题**：固定 45% 在「分配速率波动大」的应用里两头不讨好——速率高时 45% 启动太晚，标记没完老年代就满 → Full GC；速率低时启动太早，白白做并发标记浪费 CPU。自适应根据「标记要多久 × 这段时间会晋升多少」反推「最晚什么时候必须开始」，让标记恰好在老年代填满前完成。

**实践**：多数情况保持自适应默认。若观测到标记启动太晚导致 Full GC，可临时 `-XX:-G1UseAdaptiveIHOP` + 调低 `InitiatingHeapOccupancyPercent` 固定提前启动，或增大堆/降低分配速率。`-Xlog:gc+ihop=debug` 可看阈值决策。

---

## 5. SATB 在 G1 中的落地

SATB（Snapshot-At-The-Beginning）与增量更新的通用推导、漏标问题的三色标记分析见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)，本章只讲 G1 的实现与取舍。

### 5.1 pre-write barrier 与 SATB 队列

**结论**：G1 用 **SATB** 解决并发标记漏标：并发标记开始时给堆拍一个「逻辑快照」，**快照时刻存活的对象一律算存活**；应用线程在**覆盖一个引用之前**，用 pre-write barrier 把**旧引用值**记进 SATB 队列，保证「快照里活着的对象」不会因为引用被改写而漏标。

```mermaid
sequenceDiagram
    participant M as 应用线程
    participant B as G1BarrierSet
    participant Q as SATBMarkQueue
    participant C as 并发标记线程
    participant R as Remark(STW)
    Note over C: 并发标记开始，逻辑快照成立
    M->>B: obj.field = newRef（写前触发 pre-barrier）
    B->>B: 读旧值 preVal = obj.field
    alt 标记活跃 且 preVal 非空
        B->>Q: enqueue_preloaded(preVal)（旧值入队）
    end
    M->>M: 完成写入 obj.field = newRef
    C->>Q: 并发消费队列，标记 preVal 可达对象
    R->>Q: Remark STW 清空剩余队列
    Note over R: 快照存活者全部标记完成
```

源码锚点：

| 环节 | 类/方法 | 文件 |
| --- | --- | --- |
| pre barrier | `G1BarrierSet::write_ref_field_pre` | `gc/g1/g1BarrierSet.hpp` |
| 旧值入队 | `G1BarrierSet::enqueue_preloaded` / `enqueue_preloaded_if_weak` | `gc/g1/g1BarrierSet.hpp` |
| 线程级 SATB 队列 | `SATBMarkQueue`（继承 `PtrQueue`） | `gc/shared/satbMarkQueue.hpp` |
| G1 队列集 | `G1SATBMarkQueueSet`（继承 `SATBMarkQueueSet`） | `gc/g1/g1SATBMarkQueueSet.hpp` |
| 队列过滤/处理 | `G1SATBMarkQueueSet::filter` / `handle_zero_index_for_thread` | `gc/g1/g1SATBMarkQueueSet.hpp` |
| 最终标记消费 | `G1ConcurrentMark::remark` | `gc/g1/g1ConcurrentMark.hpp` |

注意 SATB 队列基础设施在 `gc/shared/`（多收集器共用），G1 特化在 `gc/g1/g1SATBMarkQueueSet`。

### 5.2 浮动垃圾与最终标记

**结论**：SATB 的代价是**浮动垃圾（floating garbage）**——快照时刻存活、但标记期间变成垃圾的对象，本轮仍被当作存活保留，要到**下一个标记周期**才回收。Oracle 文档：「objects that become dead (unreachable) during marking are still considered live for the purpose of space reclamation... The too conservatively considered live objects during that marking will be reclaimed during the next marking」。

最终标记（Remark）是 STW 的，因为要**清空所有线程剩余的 SATB 队列**并完成标记，必须暂停应用以保证队列不再增长。但 SATB 的 Remark 通常比 CMS 增量更新的 Remark 短——增量更新要在 Remark 重新扫描脏卡指向的对象，SATB 只需处理队列里记录的旧值。

### 5.3 SATB vs CMS 增量更新

| 维度 | G1：SATB | CMS：增量更新 |
| --- | --- | --- |
| 记录什么 | 引用被覆盖前的**旧值** | 新增的引用（**新值**） |
| 屏障 | pre-write barrier | post-write barrier（配合卡表） |
| 快照语义 | 开始时存活者一律存活 | 结束时重新扫描被修改的对象 |
| 浮动垃圾 | 较多（快照后死的仍算活） | 较少 |
| Remark 成本 | 较低（处理队列） | 较高（重扫脏卡，可能较长） |
| 取舍 | 用更多浮动垃圾换更短 Remark | 用更长 Remark 换更少浮动垃圾 |

**追问：为什么 G1 选 SATB 而不是增量更新？** G1 的核心承诺是「可预测的短暂停」，Remark 是 STW 的，必须尽量短。SATB 把大部分漏标处理摊到并发阶段（消费队列），Remark 只收尾，暂停更可控；浮动垃圾留到下轮收，对大堆而言可接受。这与 G1「暂停优先」的设计目标一致。

---

## 6. 暂停预测模型

### 6.1 MaxGCPauseMillis 是目标，不是保证

**结论**：`-XX:MaxGCPauseMillis`（G1 默认 **200ms**）是一个**软目标**：G1 据此调整年轻代大小、挑选 CSet，**尽力**让暂停接近它，但**不保证**每次都不超。

默认值核验：`gc/shared/gc_globals.hpp` 中 `MaxGCPauseMillis` 全局默认 `max_uintx - 1`（不限），G1 初始化时设为 200ms（Oracle JDK 25 ergonomic defaults 表列 `-XX:MaxGCPauseMillis=200`；本地 JDK 23 `PrintFlagsFinal` 在 G1 下实测为 200）。

为什么不能保证：

- 预测基于历史统计，负载突变时预测失准；
- 年轻代 Region 必选，若存活对象突然暴增，复制量超预算也无法少收；
- RSet 扫描、引用处理、根扫描等成本有波动；
- 系统层面（CPU 争抢、safepoint 进入延迟、缺页）也会拉长暂停。

**追问：设成 1ms 会怎样？** G1 会把年轻代压到极小（甚至触及 `G1NewSizePercent` 下限），导致 Young GC 极其频繁、吞吐暴跌，且仍无法保证 1ms。亚毫秒暂停应选 ZGC（见 8.5），而不是把 G1 的目标拧到极限。

### 6.2 衰减平均与成本预测

**结论**：G1 用**衰减平均（decaying average）**统计历史 GC 各阶段耗时，预测「收一个 Region 大概要多久」，再在预算内凑 CSet。

机制：`G1Analytics`（`gc/g1/g1Analytics.hpp`）维护一组 `TruncatedSeq`（截断序列，长度 `TruncatedSeqLength = 10`），`TruncatedSeq` 继承自 `AbsSeq`，其 `_davg`（decaying average）对近期样本加权更高、旧样本指数衰减（`src/hotspot/share/utilities/numberSeq.hpp`）。相比简单平均，衰减平均更能跟上负载变化。

预测项（`G1Analytics` / `G1Policy`，`gc/g1/g1Policy.hpp`）：

| 预测 | 方法 |
| --- | --- |
| 对象复制时间 | `G1Analytics::predict_object_copy_time_ms` / `G1Policy::predict_region_copy_time_ms` |
| 卡扫描时间 | `G1Analytics::predict_card_scan_time_ms` |
| 卡合并时间 | `G1Analytics::predict_card_merge_time_ms` |
| 基础时间（根扫描等） | `G1Policy::predict_base_time_ms` |
| 分配速率 | `G1Analytics::predict_alloc_rate_ms` |
| Region 回收性价比 | `G1Policy::predict_gc_efficiency` |

### 6.3 CSet 选择与年轻代动态 sizing

**结论**：每次暂停前，G1 在预算内选 CSet——**年轻代 Region 必选**，老年代 Region 按 gc efficiency 降序选入直到预算用完；年轻代大小（Eden Region 数）由 G1 动态调整，**这正是不能手动定死 -Xmn 的原因**。

CSet 选择锚点（jdk25u）：`G1CollectionSet::finalize_young_part` / `finalize_old_part`（`gc/g1/g1CollectionSet.hpp`），`G1Policy::calc_min_old_cset_length` / `calc_max_old_cset_length` / `predict_gc_efficiency`（`gc/g1/g1Policy.hpp`）。

> 版本注意：旧资料常引 `G1Policy::next_collection_set` / `finalize_collection_set`——**jdk25u 的 `G1Policy` 中已无这两个方法**（已核验），CSet 最终化职责移到了 `G1CollectionSet`。引用旧锚点时注明版本。

年轻代 sizing（`G1Policy`，`gc/g1/g1Policy.hpp`）：

```cpp
void update_young_length_bounds();
uint calculate_desired_eden_length_by_pause(double base_time_ms,
                                            uint min_eden_length, uint max_eden_length) const;
uint young_list_target_length() const;
```

边界由 `G1NewSizePercent`（默认 5）与 `G1MaxNewSizePercent`（默认 60）限定——年轻代占当前堆的 5%~60% 之间动态浮动（两者均为 **EXPERIMENTAL** flag）。`G1YoungGenSizer`（`gc/g1/g1YoungGenSizer.hpp`）负责具体 sizing 策略。

**为什么不能设 -Xmn / -XX:NewRatio**：Oracle JDK 25 调优指南明确「Avoid limiting the young generation size to particular values by using options like -Xmn, -XX:NewRatio and others because the young generation size is the main means for G1 to allow it to meet the pause-time」。年轻代大小是 G1 调节暂停的**主旋钮**：定死它，G1 就失去了「暂停超了就缩小 Eden、暂停有余就放大 Eden」的能力，暂停目标形同虚设。

**追问：G1 里 -Xmn 和 G1NewSizePercent 什么关系？** `-Xmn`/`NewRatio` 是「硬定死」，G1 会据此关闭自适应年轻代 sizing（`use_adaptive_young_list_length` 返回 false）；`G1NewSizePercent`/`G1MaxNewSizePercent` 是「给自适应设上下限」，仍保留动态调整。前者破坏暂停目标，后者只是约束范围——一般两者都不该手动设。

---

## 7. 分配与晋升

### 7.1 TLAB 与 PLAB

**结论**：G1 用两级本地分配缓冲减少同步：**TLAB**（Thread-Local Allocation Buffer）给应用线程在 Eden 里分配对象；**PLAB**（Promotion Local Allocation Buffer）给 GC 工作线程在疏散时分配目的地（Survivor/Old）。

| 缓冲 | 谁用 | 在哪 | 作用 |
| --- | --- | --- | --- |
| TLAB | 应用线程（mutator） | Eden Region | 线程私有 bump-pointer 分配，免锁 |
| PLAB | GC 并行工作线程 | Survivor / Old Region | 疏散时各线程私有目的地，免锁、减少竞争 |

PLAB 锚点：`G1ParScanThreadState`（`gc/g1/g1ParScanThreadState.hpp`）；`ResizePLAB` 默认 `true`（`gc/shared/gc_globals.hpp`，动态调整 PLAB 大小），`PLABSize` 控制初始大小。对象年龄、mark word 布局见 [内存区域与对象布局](memory-areas-and-object-layout.md)。

### 7.2 对象年龄与动态晋升

**结论**：对象每熬过一次 Young GC 年龄 +1（记在 mark word 的 age 位），达到阈值晋升老年代；阈值取 `MaxTenuringThreshold`（默认 **15**）与**动态年龄判定**的较小者。

- `MaxTenuringThreshold` 默认 15（`gc/shared/gc_globals.hpp`，`range(0, markWord::max_age + 1)`，age 位上限决定最大 15）；
- **动态年龄判定**：`AgeTable::compute_tenuring_threshold(desired_survivor_size)`（`gc/shared/ageTable.hpp`）——若 Survivor 中**某年龄及以下对象总大小 > 期望 Survivor 容量**，则该年龄即为晋升阈值（不必等到 15）。期望 Survivor 容量由 `TargetSurvivorRatio`（默认 **50**，即 Survivor 的一半）决定；
- G1 侧：`G1Policy::desired_survivor_size` / `max_survivor_regions` / `update_survivors_policy` / `record_age_table`（`gc/g1/g1Policy.hpp`）。

**相关：紧凑对象头（Compact Object Headers）对 GC 的影响**：JEP 450（JDK 24，实验）把 Klass 指针压缩后并入 Mark Word，64 位平台对象头由 96/128 位降到 64 位（官方称可让存活数据减少 10%~20%）；JEP 519（JDK 25）转为 product 选项但仍**默认关闭**（需显式 `-XX:+UseCompactObjectHeaders`，不再需要 `UnlockExperimentalVMOptions`）；JEP 534（JDK 27）才改为默认布局。对 GC 的含义有三点：① Mark Word 布局变了，**age 位与 hash、锁标记、转发信息挤在同一个 64 位字**里，读 `markWord`/年龄相关源码必须按版本区分；② 转发指针不再整字覆写，self-forwarding 改为设置对象头某一位（tag），`handle_evacuation_failure_par` 的 self-forwarding 在紧凑头下走不同路径；③ JEP 450 列出互斥/限制——**非 ZGC 收集器堆 > 8TB 时禁用**、启用 JVMCI/Graal 时禁用、与 legacy locking 不兼容，且要求开启压缩类指针（压缩后 22 位）。布局细节见 [内存区域与对象布局](memory-areas-and-object-layout.md)，版本演进见 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)。

**边界**：`MaxTenuringThreshold=0` 会让对象**一次 Young GC 就晋升**（过早晋升），老年代迅速填满、Mixed/Full GC 频繁——这是常见错误调优（见 8.2）。Survivor 太小也会迫使对象提前晋升。

**追问：动态年龄判定解决什么？** 防止「一批同龄对象把 Survivor 撑爆」。若某年龄对象已经占满 Survivor 的一半以上，说明它们大概率会继续存活，与其让它们在 Survivor 里反复复制浪费空间，不如直接晋升。这是「空间换复制成本」的自适应。

### 7.3 分配担保与 evacuation failure

**结论**：G1 用 `-XX:G1ReservePercent`（默认 **10**）预留一部分堆作为「假天花板」，降低晋升时目的地不足（to-space exhausted）的概率；一旦预留仍不够，发生 **evacuation failure**，G1 用 self-forwarding 就地保留对象，最坏退化 Full GC。

分配担保：`G1Policy::_reserve_factor = G1ReservePercent / 100.0`（`gc/g1/g1Policy.cpp`），把这部分空间算作「不可用」，让 G1 提前触发 GC 而不是等到真没空间。

evacuation failure 处理（jdk25u）：

```cpp
// gc/g1/g1ParScanThreadState.cpp
oop G1ParScanThreadState::handle_evacuation_failure_par(oop old, markWord m, ...) {
  oop forward_ptr = old->forward_to_self_atomic(m, memory_order_relaxed); // self-forwarding
  ...
}
// gc/g1/g1HeapRegion.cpp
void G1HeapRegion::handle_evacuation_failure(bool retain) { ... }
```

- **self-forwarding**：复制失败时，把对象的转发指针指向**自己**，表示「就地保留、不移动」，其余引用照常调整；
- 失败 Region 被**保留为候选**（`G1EvacFailureRegions`，`gc/g1/g1EvacFailureRegions.hpp`），下次 GC 优先收（文档：失败 Region 往往存活对象很少，是很高效的候选）；
- 若本次 GC **完全没腾出空间** → 调度 Full GC（见 4.4）。

**版本差异**：JDK 22（JEP 423「Region Pinning for G1」）引入 Region 钉扎——JNI 临界区（`GetPrimitiveArrayCritical`）期间不再禁用 GC，而是**钉住对象所在 Region** 不移动。因此 evacuation failure 多了 `Pinned` 原因。JDK 25 日志格式为 `(Evacuation Failure: Allocation/Pinned)`（Oracle 文档示例 + 本地 JDK 23 实测 `(Evacuation Failure: Allocation)`）；**旧版本（JDK 8/11 时代）打印 `To-space exhausted`**，精确切换版本未核验，但 JDK 23 本地已是新格式。

**追问：to-space exhausted 一定触发 Full GC 吗？** 不一定。G1 先尝试 self-forwarding 就地保留、把失败 Region 留作下次候选，应用照常恢复；只有「这次 GC 一点空间都没腾出来」才升级 Full GC。所以偶发 evacuation failure 不必恐慌，但频繁出现说明预留不足或分配速率过高，要调 `G1ReservePercent`/堆大小/分配行为。

---

## 8. 调优实践（JDK 25 视角）

### 8.1 推荐起点：少即是多

**结论**：G1 的设计哲学是「自适应」，**推荐只设 `-Xms`/`-Xmx` + `MaxGCPauseMillis`，其余交给 G1**。Oracle 调优指南的 General Recommendations 核心就是「别手动定死年轻代」。

```bash
# 推荐起点（JDK 25）
java -Xms8g -Xmx8g \
     -XX:MaxGCPauseMillis=200 \
     -Xlog:gc*:file=gc.log:time,uptime,level,tags \
     -jar app.jar
```

- `-Xms=-Xmx` 避免堆伸缩抖动。JEP 346 的周期 GC **不会突破 `-Xms` 下限**——堆大小仍由既有配置（最小/最大堆、`MinHeapFreeRatio`/`MaxHeapFreeRatio`）决定，所以 `-Xms=-Xmx` 时堆依然固定；开启周期 GC 的副作用只是空闲期多出 `G1 Periodic Collection` 暂停（见 8.3）；
- `MaxGCPauseMillis` 按业务 SLA 设（延迟敏感 100~200ms，吞吐优先可放宽到 500ms 甚至不设）；
- 先跑、先看日志，**有证据再调参**，不要一上来堆十几个 flag。

### 8.2 常见错误调优

| 错误 | 后果 | 正确做法 |
| --- | --- | --- |
| 定死 `-Xmn` / `-XX:NewRatio` | 关闭年轻代自适应，暂停目标失效 | 删掉，让 G1 动态调 |
| 设 `-XX:SurvivorRatio` | 干扰 Survivor sizing，可能过早晋升 | 一般不设 |
| `MaxTenuringThreshold=0` | 对象一次 GC 就晋升，老年代爆涨 | 保持默认 15 |
| `MaxGCPauseMillis` 设极小（如 1ms） | 年轻代极小、GC 极频繁、吞吐暴跌 | 亚毫秒需求换 ZGC |
| 盲目调大 `G1HeapRegionSize` | Region 数变少，Cleanup 收空区机会下降 | 仅 Humongous 碎片严重时调 |
| 一上来就调 IHOP/Mixed 参数 | 掩盖真实问题（分配速率/堆大小） | 先看日志定位再调 |

### 8.3 关键参数速查表

默认值核验自 jdk25u `g1_globals.hpp` / `gc/shared/gc_globals.hpp` 与 Oracle JDK 25 文档；标 ⚗ 者为 EXPERIMENTAL（需 `-XX:+UnlockExperimentalVMOptions`）。

| 参数 | 默认 | 作用 | 何时调 |
| --- | --- | --- | --- |
| `MaxGCPauseMillis` | 200（G1） | 暂停软目标 | 按 SLA |
| `G1HeapRegionSize` | 0（ergo，1M~32M；手动≤512M） | Region 大小 | Humongous 碎片严重 |
| `InitiatingHeapOccupancyPercent` | 45 | 并发标记启动阈值（老年代占比） | 标记太晚致 Full GC |
| `G1UseAdaptiveIHOP` | true | 自适应 IHOP | 一般保持 |
| `G1MixedGCCountTarget` | 8 | Mixed 目标轮数 | Mixed 暂停过长可增 |
| `G1HeapWastePercent` | 5 | 可容忍浪费（停止 Mixed 阈值） | 老年代收不干净可降 |
| `G1OldCSetRegionThresholdPercent` ⚗ | 10 | 每轮 Mixed 老年代 Region 上限 | Mixed 暂停过长可降 |
| `G1MixedGCLiveThresholdPercent` ⚗ | 85 | 候选 Region 存活率上限 | 想收更满的 Region 可升 |
| `G1NewSizePercent` ⚗ | 5 | 年轻代下限（占堆%） | Object Copy 过长可降 |
| `G1MaxNewSizePercent` ⚗ | 60 | 年轻代上限（占堆%） | 一般不动 |
| `G1ReservePercent` | 10 | 晋升预留（防 to-space exhausted） | 频繁 evacuation failure 可升 |
| `MaxTenuringThreshold` | 15 | 最大晋升年龄 | 一般不动 |
| `ParallelGCThreads` | ergo（≤8 取核数，否则 8+(n-8)×5/8） | STW 并行线程 | CPU 受限可降 |
| `ConcGCThreads` | ergo（约 ParallelGCThreads/4，按 (ParallelGCThreads+2)/4 量级取整） | 并发标记线程 | 标记跟不上可升 |
| `G1ConcRefinementThreads` | 0（ergo） | 并发 refinement 线程 | 写密集可升 |
| `G1PeriodicGCInterval` | 0（禁用） | 空闲周期 GC 间隔（JEP 346） | 容器想空闲还内存 |

**JEP 346（JDK 12）空闲还内存**：`G1PeriodicGCInterval`（默认 0 禁用）+ `G1PeriodicGCSystemLoadThreshold`（系统负载低于阈值才触发）+ `G1PeriodicGCInvokesConcurrent`（默认并发周期而非 Full GC）。适合「白天忙晚上闲」的容器服务，空闲时把**未使用**的已提交堆还给 OS。收缩仍受既有配置约束（`-Xms` 最小堆、`MinHeapFreeRatio`/`MaxHeapFreeRatio`）：若设了 `-Xms=-Xmx`，堆不会缩小（官方示例中堆到达最小值后周期 GC 不再继续收缩），此时唯一可见影响是空闲期多出周期 GC 暂停。日志 cause 为 `G1 Periodic Collection`。

**Humongous 治理**：频繁大对象分配导致暂停毛刺/Full GC 时——① 调大 `G1HeapRegionSize` 让大对象「相对变小」（如 32M Region 下 16M 数组才算 Humongous）；② 业务侧拆分/池化大对象、避免短命大数组；③ 增大堆降低 IHOP 压力。

**字符串去重**：`-XX:+UseStringDeduplication`（JEP 192，JDK 8u20 引入，默认 false）让 G1 在并发阶段去重 `String` 的底层数组，省内存；JDK 18 起 Serial/Parallel/ZGC 也支持。重复字符串多的应用可开。

### 8.4 GC 日志关键行解读

统一日志（`-Xlog:gc`）自 JDK 9 起格式稳定。下面是一次本地实测（OpenJDK 23.0.2，`-XX:+UseG1GC -Xms96m -Xmx96m -XX:G1HeapRegionSize=1m`，jshell 中保留 18 个 2MB 数组 + 大量 16KB 临时数组）捕获的真实序列（**节选，省略 GC(1)~(4) 的普通 Young GC**）：

```text
[2.162s][info][gc] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 25M->8M(96M) 19.961ms
[2.811s][info][gc] GC(5) Pause Young (Concurrent Start) (G1 Humongous Allocation) 67M->51M(96M) 6.477ms
[2.811s][info][gc] GC(6) Concurrent Mark Cycle
[2.830s][info][gc] GC(6) Pause Remark 87M->87M(96M) 1.379ms
[2.837s][info][gc] GC(6) Pause Cleanup 87M->87M(96M) 0.014ms
[2.859s][info][gc] GC(7) Pause Young (Prepare Mixed) (G1 Evacuation Pause) (Evacuation Failure: Allocation) 94M->89M(96M) 2.218ms
[2.861s][info][gc] GC(8) Pause Young (Mixed) (G1 Evacuation Pause) 93M->86M(96M) 1.279ms
```

逐行解读：

| 日志片段 | 含义 |
| --- | --- |
| `Pause Young (Normal)` | 普通 Young GC（Young-Only 阶段） |
| `(Concurrent Start)` | 这次 Young GC 顺带启动并发标记（= 旧「初始标记」） |
| `(G1 Humongous Allocation)` | 触发原因是 Humongous 分配检查 IHOP 超阈值（见 2.4） |
| `Concurrent Mark Cycle` | 并发标记周期开始/结束（含 Remark/Cleanup） |
| `Pause Remark` / `Pause Cleanup` | 最终标记 / 清理，两次短 STW |
| `(Prepare Mixed)` | 进入 Space-Reclamation 前的最后一次纯年轻代收集 |
| `(Evacuation Failure: Allocation)` | 疏散时目的地不足（旧版 `To-space exhausted`）；`Pinned` 表示 JNI 钉扎（JEP 423） |
| `Pause Young (Mixed)` | Mixed GC：年轻代 + 部分老年代 |
| `Pause Full (G1 Compaction Pause)` | Full GC 兜底，应排查 |
| `25M->8M(96M) 19.961ms` | 回收前→回收后(堆容量) 暂停时长 |

更细的阶段耗时用 `-Xlog:gc+phases=debug`（看 `Object Copy` / `Scan Heap Roots` / `Merge Heap Roots`），CSet 决策用 `-Xlog:gc+ergo+cset=debug`，IHOP 用 `-Xlog:gc+ihop=debug`。完整日志格式与排查流程见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

### 8.5 什么时候不该用 G1

能主动说出「不该用」比背参数更显判断力：

| 场景 | 更优选择 | 理由 |
| --- | --- | --- |
| 小堆（< 4G）+ 吞吐优先 | Parallel（`-XX:+UseParallelGC`）/ Serial | G1 的 RSet/屏障/refinement 固定开销占比高，小堆暂停本来就短，G1 优势不明显 |
| 亚毫秒~几毫秒暂停、超大堆 | ZGC（`-XX:+UseZGC`） | G1 暂停是几十~几百 ms 量级；ZGC 着色指针 + 读屏障做到亚毫秒，JDK 21 分代（JEP 439）、JDK 23 默认分代（JEP 474）后吞吐也大改善 |
| CPU 极度受限（1~2 核容器） | Serial / Parallel | G1 并发标记 + refinement + 写屏障都要吃 CPU，核少时不划算 |
| 批处理、只关心总吞吐 | Parallel | 无暂停目标约束，Parallel 吞吐最高 |
| 需要与 G1 类似的低暂停但开源/RedHat 系 | Shenandoah | 同样并发整理，JEP 189（JDK 12 实验）/ JEP 379（JDK 15 生产）；详见 [ZGC 与 Shenandoah](zgc-and-shenandoah.md) |

G1 的甜蜜点：**几 GB~几十 GB 堆、延迟与吞吐都要兼顾、不想精细调参**的通用服务端应用——这正是它成为默认的原因。收集器选型的完整决策见 [ZGC 与 Shenandoah](zgc-and-shenandoah.md) 与 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)。

---

## 9. 高频面试追问集

**Q1：G1 为什么没有碎片？**
期望答案：G1 是复制整理（evacuating）收集器——把选中 Region 的存活对象复制到空 Region，原 Region 整块清空复用，存活对象在目的地紧凑排列，天然无碎片。这与 CMS 的标记-清除（不整理、累积碎片）根本不同。代价是要预留目的地空间，预留不足会 evacuation failure。唯一例外是 Humongous 对象末尾 Region 的内部碎片，以及 Full GC 兜底前的临时状态。

**Q2：RSet 和卡表什么关系？**
期望答案：卡表是全局基础设施，堆按 512B 切卡、每卡一个脏标记，回答「这张卡脏不脏」；RSet 是按目标 Region 组织的 points-into 索引，回答「哪些卡可能指向我」。G1 用 post-write barrier 标脏卡 → dirty card queue → 并发 refinement 更新 RSet。传统分代收集器只有卡表（扫一遍老年代脏卡即可），G1 要任意挑 Region 收，必须升级为 per-region RSet。RSet 是卡表之上面向部分收集的第二层结构。

**Q3：Mixed GC 为什么不一次收完老年代？**
期望答案：一次收完 CSet 巨大、复制量巨大，暂停必然超标。G1 分多轮（G1MixedGCCountTarget 默认 8），每轮按 gc efficiency（可回收字节/预测成本）降序挑性价比最高的老年代 Region，在暂停预算内增量回收；G1HeapWastePercent（默认 5%）保证剩余垃圾不值得收时停手。JEP 344（JDK 12）还让 Mixed 可中止：必选部分先收，可选部分按 Region 粒度见缝插针、随时可停。

**Q4：G1 Full GC 触发条件清单？**
期望答案：① evacuation failure 后本次 GC 没腾出任何空间；② Humongous 分配找不到足够连续 Region（可能同暂停内二次 Full GC 移动 Humongous）；③ 并发标记跟不上分配速率，标记没完老年代就满；④ 元空间不足（Metadata GC Threshold）；⑤ 显式 System.gc()（默认）。JDK 10（JEP 307）起 Full GC 并行，此前单线程极慢。看到 Full GC 应排查而非视为正常。

**Q5：为什么 G1 不建议设 -Xmn？**
期望答案：年轻代大小是 G1 调节暂停的主旋钮——暂停超了就缩小 Eden、有余就放大。-Xmn/-XX:NewRatio 把年轻代定死，关闭自适应 sizing（use_adaptive_young_list_length=false），MaxGCPauseMillis 形同虚设。官方调优指南明确建议避免。要约束范围用 G1NewSizePercent/G1MaxNewSizePercent（给上下限而非定死），但一般也不设。

**Q6：自适应 IHOP 解决什么问题？**
期望答案：固定 InitiatingHeapOccupancyPercent（默认 45%，老年代占比）在分配速率波动大时两头不讨好：速率高时启动太晚→标记没完就满→Full GC；速率低时启动太早→浪费 CPU。自适应（G1UseAdaptiveIHOP，JDK 9 起默认）根据「预测标记耗时 × 预测晋升速率」反推最晚启动时机，让标记恰好在老年代填满前完成。45% 只是观测不足时的初始值。

**Q7：G1 与 ZGC 怎么选？**
期望答案：G1 甜蜜点是几 GB~几十 GB 堆、暂停几十~几百 ms、延迟吞吐兼顾、少调参的通用服务端。ZGC 用着色指针 + 读屏障 + 并发整理做到亚毫秒~几毫秒暂停、支持 TB 级堆，JDK 21 分代（JEP 439）、JDK 23 默认分代（JEP 474）后吞吐大幅改善，代价是更高 CPU/内存开销与略低吞吐。亚毫秒 SLA、超大堆选 ZGC；小堆吞吐优先选 Parallel；CPU 极受限选 Serial/Parallel。能说出「不该用 G1」的场景比背参数更重要。

**Q8：SATB 和增量更新的区别，G1 为什么选 SATB？**
期望答案：SATB 记引用被覆盖前的旧值（pre-barrier），快照时刻存活者一律算活，浮动垃圾多但 Remark 短（只处理队列）；增量更新记新增引用（post-barrier），Remark 重扫脏卡，浮动垃圾少但 Remark 长。G1 核心承诺是可预测短暂停，Remark 是 STW 必须短，所以选 SATB 把漏标处理摊到并发阶段，浮动垃圾留下轮收。

**Q9：Humongous 对象有什么坑？**
期望答案：① 超过半区即 Humongous，直接进老年代连续 Region，不走 Eden/TLAB；② 末尾 Region 剩余空间浪费（内部碎片）；③ 每次分配检查 IHOP，可能提前触发 Concurrent Start；④ 分配失败触发 Full GC；⑤ 一般只在 Remark/Full GC 回收，但无引用者可在 Young GC eager reclaim（8u60/JDK 9 引入，JDK 26 扩展到含引用对象）。治理：调大 Region、拆分/池化大对象、避免短命大数组。

**Q10：G1 的 RSet 一定占堆 10%~20% 吗？**
期望答案：不一定，那是 JDK 17 及更早旧实现（sparse/fine/coarse）在跨区引用密集应用中的经验值。JDK 18（JDK-8017163）用 G1CardSet（inline/array/bitmap/howl/full + ConcurrentHashTable + arena 内存）重写，某些基准降到 JDK 16 的约 25%；JDK 25（JDK-8343782）再让预计一起收的 Region 分组共享 CardSet，组内互引不再记录。所以开销与版本、跨区引用密度强相关，不能一概而论。

---

## 10. 参考资料

**官方文档（已对照核验）**

- Oracle JDK 25 G1 概览：<https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html>（Heap Layout、Remembered Set、Garbage Collection Cycle、Evacuation Failure、Humongous、SATB、Ergonomic Defaults 表）
- Oracle JDK 25 G1 调优：<https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector-tuning.html>（General Recommendations、Mixed/ Merge Heap Roots 调优）
- Oracle JDK 21 G1 概览：<https://docs.oracle.com/en/java/javase/21/gctuning/garbage-first-g1-garbage-collector1.html>（IHOP 老年代口径、per-region RSet 对照）
- Oracle JDK 24 G1 概览：<https://docs.oracle.com/en/java/javase/24/gctuning/garbage-first-g1-garbage-collector1.html>（年轻代单一 RSet 原文出处）
- JEP 248（JDK 9，G1 默认）：<https://openjdk.org/jeps/248>
- JEP 307（JDK 10，并行 Full GC）：<https://openjdk.org/jeps/307>
- JEP 344（JDK 12，可中止 Mixed）：<https://openjdk.org/jeps/344>
- JEP 346（JDK 12，空闲还内存）：<https://openjdk.org/jeps/346>
- JEP 423（JDK 22，Region Pinning）：<https://openjdk.org/jeps/423>
- JEP 475（JDK 24，后期屏障展开）：<https://openjdk.org/jeps/475>
- JEP 450（JDK 24，紧凑对象头，实验）：<https://openjdk.org/jeps/450>
- JEP 519（JDK 25，紧凑对象头转为 product，仍 opt-in）：<https://openjdk.org/jeps/519>
- JEP 534（JDK 27，紧凑对象头默认）：<https://openjdk.org/jeps/534>
- JDK-8017163（JDK 18，RSet 重写）：<https://bugs.openjdk.org/browse/JDK-8017163>
- JDK-8275056（JDK 18，Region 上限 512M）：<https://bugs.openjdk.org/browse/JDK-8275056>
- JDK-8343782（JDK 25，分组共享 CardSet）：见 Oracle JDK 25 Release Notes <https://www.oracle.com/java/technologies/javase/25all-relnotes.html>
- Oracle 8u60 Release Notes（eager reclaim）：<https://www.oracle.com/java/technologies/javase/8u60-relnotes.html>
- Oracle 8u40 Release Notes（类卸载、Waste%/LiveThreshold% 默认值调整）：<https://www.oracle.com/java/technologies/javase/8u40-relnotes.html>
- JDK-8048180（JDK 26，含引用 Humongous eager reclaim）：<https://bugs.openjdk.org/browse/JDK-8048180>

**源码锚点（OpenJDK jdk25u，`src/hotspot/share/`）**

- Region：`gc/g1/g1HeapRegion.cpp` `G1HeapRegion::setup_heap_region_size` / `handle_evacuation_failure`；`gc/g1/g1HeapRegionBounds.hpp`（MIN/MAX/TARGET 常量）
- Humongous：`gc/g1/g1CollectedHeap.hpp` `G1CollectedHeap::is_humongous` / `humongous_threshold_for` / `attempt_allocation_humongous` / `humongous_obj_allocate` / `free_humongous_region`
- RSet：`gc/g1/g1HeapRegionRemSet.hpp` `G1HeapRegionRemSet`；`gc/g1/g1CardSet.hpp` `G1CardSet`（容器粗化）；`gc/g1/g1RemSet.hpp` `G1RemSet`；`gc/g1/g1FromCardCache.hpp`
- 写屏障与 refinement：`gc/g1/g1BarrierSet.hpp` `G1BarrierSet::write_ref_field_pre` / `write_ref_field_post` / `enqueue_preloaded`；`gc/g1/g1DirtyCardQueue.hpp` `G1DirtyCardQueue` / `G1DirtyCardQueueSet`；`gc/g1/g1ConcurrentRefine.hpp` / `g1ConcurrentRefineThread.hpp`；`gc/g1/c2/g1BarrierSetC2.cpp`（JEP 475）
- SATB：`gc/shared/satbMarkQueue.hpp` `SATBMarkQueue`；`gc/g1/g1SATBMarkQueueSet.hpp` `G1SATBMarkQueueSet`
- GC 流程：`gc/g1/g1YoungCollector.hpp` `G1YoungCollector::collect`；`gc/g1/g1ConcurrentMark.hpp` `G1ConcurrentMark::mark_from_roots` / `scan_root_regions` / `remark` / `cleanup`；`gc/g1/g1FullCollector.hpp`
- CSet 与预测：`gc/g1/g1CollectionSet.hpp` `G1CollectionSet::finalize_young_part` / `finalize_old_part` / `select_optional_collection_set_regions`；`gc/g1/g1CollectionSetChooser.hpp` `G1CollectionSetChooser::build`；`gc/g1/g1Policy.hpp` `G1Policy`；`gc/g1/g1Analytics.hpp` `G1Analytics`；`utilities/numberSeq.hpp` `AbsSeq::davg`
- IHOP：`gc/g1/g1IHOPControl.hpp` `G1IHOPControl` / `G1AdaptiveIHOPControl`；`gc/g1/g1IHOPControl.cpp` `get_conc_mark_start_threshold`；`gc/g1/g1OldGenAllocationTracker.hpp`
- 晋升与失败：`gc/shared/ageTable.hpp` `AgeTable::compute_tenuring_threshold`；`gc/g1/g1ParScanThreadState.cpp` `handle_evacuation_failure_par`（self-forwarding）；`gc/g1/g1EvacFailureRegions.hpp`
- flag 默认值：`gc/g1/g1_globals.hpp`、`gc/shared/gc_globals.hpp`

**兄弟专题**

- [GC 基础与算法](gc-fundamentals-and-algorithms.md)（卡表/记忆集/三色标记/SATB 通用推导）
- [经典收集器与 CMS](classic-collectors-and-cms.md)（CMS 机制与失效，对比基准）
- [ZGC 与 Shenandoah](zgc-and-shenandoah.md)（低暂停收集器选型）
- [GC 调优与内存问题](gc-tuning-and-memory-issues.md)（日志格式、排查流程）
- [内存区域与对象布局](memory-areas-and-object-layout.md)（mark word age 位、TLAB）
- [性能工具与排查](performance-tools-and-troubleshooting.md)（NMT、JFR、日志工具）
- [JVM 演进与生态](jvm-evolution-and-ecosystem.md)（版本演进全景）

**未核验项说明**：① IHOP 从整堆口径切换为老年代口径的精确版本（至迟 JDK 21 已是老年代）；② 年轻代单一 RSet 的精确引入版本（JDK 24 文档已明确描述、JDK 21 仍为 per-region，故落在 22~24 区间）；③ `G1EagerReclaimHumongousObjects` 开关的精确移除版本（jdk25u 与本地 JDK 23 均已无）；④ `To-space exhausted` → `Evacuation Failure: ...` 日志格式切换的精确版本（本地 JDK 23 已是新格式）；⑤ RSet「10%~20%」为旧实现社区经验值，非官方精确数字。以上均以 jdk25u 源码与 Oracle 文档可证部分为准。

---

## 附：一页速记

**定位**
1. G1 = 整堆、Region 化、逻辑分代物理不分代、增量复制整理；JDK 9 起默认（JEP 248）；MaxGCPauseMillis 默认 200ms 是软目标。
2. Garbage First = 优先收垃圾最多（gc efficiency 最高）的 Region；vs CMS：复制整理无碎片 + 可预测暂停 + 整堆管理。

**Region 与 Humongous**
3. 约 2048 个 Region；大小 = 堆/2048 clamp[1M,32M] 后**向上**取 2 的幂；手动 JDK 18 起可达 512M。
4. 对象**严格大于**半区即 Humongous，进老年代连续 Region，末尾空间浪费；分配查 IHOP 可提前 Concurrent Start，失败触发 Full GC。
5. eager reclaim：无引用 Humongous 在 Young GC 提前收（8u60/JDK 9，非 8u40；JDK 26 扩展含引用对象）。

**RSet 与屏障**
6. RSet 记 points-into（谁引用我），按 512B 卡近似；post-barrier → 脏卡队列 → 并发 refinement 更新 RSet。
7. 实现三代：JDK≤17 sparse/fine/coarse → JDK 18 G1CardSet（inline/array/bitmap/howl/full，JDK-8017163）→ JDK 25 分组共享（JDK-8343782）；年轻代单一 RSet（22~24）。
8. RSet 内存旧实现可达堆 10~20%（经验值），JDK 18+ 大降；小堆不划算。JEP 475（JDK 24）屏障后期展开降 C2 开销。

**GC 模式**
9. Young（Normal，STW 复制）→ Concurrent Start（初始标记借 Young）→ 根区域扫描 → 并发标记（SATB）→ Remark → Cleanup → Prepare Mixed → Mixed（多轮，目标 8）→ 回 Young。
10. Mixed 挑 gc efficiency 高的老年代 Region；G1HeapWastePercent=5 停手；JEP 344 可中止（必选+可选）。
11. Full GC 兜底：evacuation failure 无空间 / Humongous 失败 / 标记跟不上 / 元空间 / System.gc()；JDK 10（JEP 307）起并行。
12. IHOP 默认 45%（老年代占比），JDK 9 起自适应（标记耗时×晋升速率反推启动时机）。

**SATB 与预测**
13. SATB pre-barrier 记旧值入队，快照存活者算活，浮动垃圾留下轮；Remark 短，优于 CMS 增量更新。
14. 衰减平均（TruncatedSeq）预测 Region 成本，预算内选 CSet；年轻代必选、大小动态调 → 不能设 -Xmn。

**分配晋升与调优**
15. TLAB（mutator）/PLAB（GC 线程）；MaxTenuringThreshold=15 + 动态年龄（同龄和>Survivor 半）；G1ReservePercent=10 预留防 to-space exhausted。
16. evacuation failure：self-forwarding 就地保留 + 失败 Region 留候选，最坏 Full GC；JEP 423（JDK 22）Region Pinning 加 Pinned 原因。
17. 调优起点：-Xms=-Xmx + MaxGCPauseMillis，其余交给 G1；别设 -Xmn/SurvivorRatio/MaxTenuringThreshold=0。
18. 不该用 G1：小堆吞吐优先→Parallel/Serial；亚毫秒超大堆→ZGC；CPU 极受限→Serial/Parallel。

**一句话**
> G1 用「RSet 内存 + 写屏障吞吐」换来「无碎片 + 可预测暂停 + 整堆管理」；知道这次交换在哪里失效（Humongous、evacuation failure、小堆、亚毫秒需求），就知道什么时候该调参、什么时候该换收集器。
