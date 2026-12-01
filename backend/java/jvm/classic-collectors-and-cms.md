# 经典收集器：Serial、Parallel、CMS 与吞吐-暂停权衡

> 一句话概括：Serial、Parallel、CMS 代表了 HotSpot 分代收集器的三种取舍——**省资源、要吞吐、要低停顿**；
> CMS 已在 JDK 14 移除，但它暴露的四个代价（CPU 敏感、浮动垃圾、碎片、组合受限）正是理解 G1/ZGC 为什么长成那样的钥匙。

预计阅读时间：大约 60 分钟

所属主题：[JVM 常见面试题总结](summary.md)

版本基线：本文以 **JDK 25 LTS**（HotSpot，OpenJDK `jdk25u` 仓库）为基线讲「现状与选型」；CMS / ParNew 的历史机制按 **JDK 8**（`jdk8u` 仓库）行为讲清并注明版本归属——CMS 在 JDK 9 废弃（JEP 291）、JDK 14 移除（JEP 363）；JDK 8 服务器默认 Parallel Scavenge + Parallel Old，JDK 9+ 默认 G1（JEP 248）。Java 侧源码锚点用 `类名#方法名`，HotSpot C++ 侧用 `类名::方法名` 并给出 `src/hotspot/share/...` 路径；CMS 相关锚点来自 JDK 8/11 仓库（移除后为历史版本），均已对照 OpenJDK 源码或 JEP 原文核验。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、4.1、5.1~5.2、10 | 收集器有哪些、CMS 四阶段哪两个 STW、JDK 8/25 默认分别是什么 |
| 中级（1~3 年） | 全部，重点 4.2~4.3、5.3~5.4、6 | 自适应策略、增量更新、concurrent mode failure 与 promotion failure 的区分 |
| 高级（3 年+） | 5.4~5.5、6、7、9.1 | 触发阈值源码、退化路径、JEP 移除理由、ergonomics 的版本细节 |
| 选型/架构 | 1.2~1.3、8、9 | 吞吐-暂停-占用三角、JDK 25 决策树、JDK 8 遗留组合的迁移 |

目录：

1. 收集器全景：吞吐、暂停、占用的不可能三角
2. Serial / Serial Old：单线程为什么今天还活着
3. ParNew：为 CMS 而生的新生代收集器
4. Parallel Scavenge / Parallel Old：吞吐量优先的 JDK 8 默认
5. CMS 深度：四阶段与增量更新
6. CMS 的四个代价：CPU、浮动垃圾、碎片、组合受限
7. CMS 为什么被移除：JEP 291 → JEP 363
8. Epsilon：不做回收的「收集器」
9. 选型决策：JDK 25 视角
10. 高频追问集
11. 参考资料

---

## 1. 收集器全景：吞吐、暂停、占用的不可能三角

### 1.1 三个评价维度

**结论**：评价一个收集器只看三件事——**吞吐量、暂停时间、内存占用（footprint）**，三者构成不可能三角，任何收集器都是在三角形里选一个站位，而不是「全面更好」。

| 维度 | 定义 | 谁最在意 |
| --- | --- | --- |
| 吞吐量 | 运行用户代码时间 / (运行用户代码时间 + GC 时间) | 批处理、离线计算、科学计算 |
| 暂停时间 | STW（Stop-The-World）的时长与频率 | 交互式服务、交易链路、SLA 敏感系统 |
| 内存占用 | 堆大小 + GC 自身数据结构（卡表、记忆集、标记位图等）+ 线程栈 | 嵌入式、单核小容器、高密度部署 |

机制上为什么不能全得：

- 想**暂停短**，就要把标记/清理/转移拆成并发阶段与用户线程抢 CPU（吞吐下降），还要维护写屏障、记忆集等额外数据结构（占用上升）；
- 想**吞吐高**，就攒一批垃圾一次性多线程 STW 回收（Parallel 的路线），单位时间回收效率最高，但单次暂停长；
- 想**占用小**，就少开线程、少维护元数据（Serial 的路线），代价是回收速度和大堆下的暂停。

### 1.2 收集器总表（JDK 25 视角）

| 收集器 | 作用分代 | 算法 | 并发/并行 | JDK 25 中的状态 | 典型场景 |
| --- | --- | --- | --- | --- | --- |
| Serial（DefNew） | 新生代 | 复制 | 单线程 STW | 可用，`-XX:+UseSerialGC` | 单核、小堆、客户端/嵌入式 |
| Serial Old（TenuredGeneration） | 老年代 | 标记-整理 | 单线程 STW | 可用（SerialGC 的老年代部分） | 同上；历史上是 CMS 退化的兜底 |
| ParNew | 新生代 | 复制 | 多线程 STW | **已移除**（JDK 14 随 CMS 一起） | 历史上只为搭配 CMS |
| Parallel Scavenge | 新生代 | 复制 | 多线程 STW | 可用，`-XX:+UseParallelGC` | 吞吐量优先的批处理 |
| Parallel Old | 老年代 | 标记-整理 | 多线程 STW | 可用（ParallelGC 的老年代部分） | 同上 |
| CMS | 老年代 | 标记-**清除** | 并发 + 少量 STW | **已移除**（JDK 9 废弃 / JDK 14 移除） | 历史上的低延迟 Web 服务 |
| G1 | 整堆 Region 化 | 复制（Region 间）+ 标记-整理 | 并发标记 + 并行 STW 转移 | 可用，JDK 9+ 服务器默认 | 通用服务端，大堆 + 可控暂停 |
| ZGC | 整堆（JDK 23+ 默认分代） | 并发标记-整理（转移） | 几乎全并发 | 可用，`-XX:+UseZGC` | 超大堆、亚毫秒暂停 |
| Shenandoah | 整堆（分代模式 JDK 25 转正） | 并发标记-整理（转移） | 几乎全并发 | 可用，`-XX:+UseShenandoahGC` | 同 ZGC 定位，Red Hat 系发行版常见 |
| Epsilon | 无回收 | 只分配不回收 | 无 GC 周期 | 可用但仍是**实验选项** | 性能基准、内存压力测试、极短任务 |

版本归属速查（均核验自 JEP 原文）：

| 事件 | JEP | 版本 |
| --- | --- | --- |
| G1 成为服务器默认 | JEP 248 | JDK 9 |
| CMS 废弃 | JEP 291 | JDK 9 |
| 移除 JDK 8 废弃的 GC 组合（DefNew+CMS、ParNew+SerialOld、iCMS、CMS foreground 参数） | JEP 214 | JDK 9 |
| Epsilon 引入 | JEP 318 | JDK 11 |
| CMS 移除 | JEP 363 | JDK 14 |
| ParallelScavenge + SerialOld 组合废弃 | JEP 366 | JDK 14 |
| ZGC 引入（实验）→ 转正 → 分代默认 → 移除非分代 | JEP 333 / 377 / 474 / 490 | JDK 11 / 15 / 23 / 24 |
| Shenandoah 引入 → 转正 → 分代实验 → 分代转正 | JEP 189 / 379 / 404 / 521 | JDK 12 / 15 / 24 / 25 |
| G1 在**所有**环境成为默认（取消小机器选 Serial 的 ergonomics） | JEP 523 | JDK 27 |

### 1.3 「经典」与「现代」的分界

**结论**：分界线不在「并发与否」，而在**堆的组织方式与回收单位**。

- **经典收集器**（Serial/ParNew/Parallel/CMS）：堆被物理切成新生代/老年代两块连续空间，收集器以「代」为单位工作，新生代复制、老年代标记-清除或标记-整理。CMS 的并发只覆盖老年代的标记与清除，**并发周期全程不移动对象**——压缩只发生在 Full GC / 退化收集时（见 6.2、6.3）。
- **G1 起**：堆被切成等大的 Region，分代是逻辑的（Region 动态扮演 Eden/Survivor/Old），回收单位是「收益最高的一组 Region」（Garbage-First 名字由来），靠 Region 间复制天然整理内存。详见 [G1 收集器](g1-collector.md)。
- **ZGC/Shenandoah**：连「转移对象」都并发化（ZGC 用着色指针 + 读屏障；Shenandoah 的 Brooks 转发指针只用于 JDK 12，JDK 13 起改为加载引用屏障 LRB），STW 只剩根扫描等常数级操作，暂停与堆大小基本解耦。详见 [ZGC 与 Shenandoah](zgc-and-shenandoah.md)。

算法本身（复制、标记-清除、标记-整理、增量更新 vs SATB）见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)，本文只讲收集器层面的取舍。

---

## 2. Serial / Serial Old：单线程为什么今天还活着

### 2.1 结论与机制

**结论**：Serial 是**单线程、全程 STW** 的收集器——新生代用复制算法（DefNew），老年代用标记-整理（Serial Old / TenuredGeneration）。它不是「落后淘汰品」，而是**小资源场景的最优解**。

机制要点：

- GC 时停掉所有用户线程，由**一条** GC 线程完成全部工作，没有线程切换、任务分发、同步队列的开销；
- Serial 仍有卡表（`CardTableRS`，记录老年代指向新生代的引用），但**没有并发 refinement 线程**，也没有并发标记栈、转发指针等复杂元数据，**footprint 最小**；
- 新生代复制、老年代标记-整理，回收后内存紧凑无碎片。

源码锚点（jdk25u，`src/hotspot/share/gc/serial/`）：

| 锚点 | 文件 | 作用 |
| --- | --- | --- |
| `DefNewGeneration::collect` | `gc/serial/defNewGeneration.cpp` | 新生代单线程复制回收 |
| `SerialFullGC::invoke_at_safepoint` | `gc/serial/serialFullGC.cpp` | Serial 的整堆标记-整理 Full GC 入口 |

历史路径（JDK 8）：整堆 Full GC 由 `GenMarkSweep::invoke_at_safepoint`（`memory/genMarkSweep.cpp`）完成，与 JDK 25 的 `SerialFullGC` 同属单线程标记-整理。注意 JDK 25 的 `TenuredGeneration`（`gc/serial/tenuredGeneration.hpp`）只承担老年代空间管理与代际边界，**不提供 `collect` 入口**，不要把它当作 Full GC 的源码锚点。

### 2.2 为什么今天仍存在

**结论**：四个理由，任何一个都足以让它留在 JDK 25 里。

1. **单核/小内存下反而最优**：多核收集器的并行收益来自多核，单核上多线程 GC 只有调度开销没有加速；小堆下 Serial 的暂停本来就短，省下的元数据内存更值钱。
2. **ergonomics 自动选它**：JDK 9~26 的默认选择逻辑是——服务器级机器选 G1，但 **CPU ≤ 1 或物理内存 < 1792MB 的受限环境自动选 Serial**（JEP 523 原文回顾了这段历史）。JDK 25 仍在此区间；JDK 27 起 JEP 523 才把 G1 变成所有环境的默认。
3. **历史上的兜底**：JDK 8 的 CMS 发生 concurrent mode failure / promotion failure 时，退化为单线程标记-整理 Full GC（Serial Old 语义，见 6.2）；Serial Old 也是嵌入式/客户端时代的默认老年代收集器。
4. **简单即可靠**：代码路径最短，没有并发正确性问题，适合 CLI 工具、sidecar、函数计算冷启动等「跑一下就退」的进程。

**边界/代价**：暂停时间随堆大小近似线性增长——几百 MB 的堆可能停几十毫秒，几十 GB 的堆就是秒级甚至分钟级 STW。**大堆 + 交互服务绝不能用 Serial**。

### 2.3 实践与追问

```bash
# JDK 25：显式选择 Serial，观察统一 GC 日志
java -XX:+UseSerialGC -Xms256m -Xmx256m -Xlog:gc* -jar app.jar
# 日志中可见 "Pause Young (Allocation Failure)" 与 "Pause Full" 均为单线程
```

**追问：单核容器里 G1 和 Serial 选谁？**
期望答案：选 Serial（或什么都不配，JDK 25 的 ergonomics 在单核小内存下本来就会选 Serial）。G1 的并发标记线程、记忆集维护在单核上全是纯开销；JEP 523 也承认当年测试显示 Serial 在受限环境「吞吐和占用都有显著优势」。

---

## 3. ParNew：为 CMS 而生的新生代收集器

**结论**：ParNew 就是 **Serial 新生代的多线程版**（复制算法不变，把单线程复制换成多线程并行），它存在的唯一理由是**给 CMS 搭配一个能并行回收新生代的年轻代收集器**——CMS 本身只管老年代。

机制与版本归属：

- JDK 8 中 ParNew 与 CMS 都跑在 `GenCollectedHeap`（分代堆框架）上，ParNew 回收新生代时通过卡表/mod-union 表与 CMS 的并发标记协作；源码锚点 `ParNewGeneration::collect`（jdk8u `hotspot/src/share/vm/gc_implementation/parNew/parNewGeneration.cpp`）。
- **ParNew + SerialOld、DefNew + CMS** 这两个组合在 JDK 8 被废弃（JEP 173），JDK 9 移除（JEP 214）；`-XX:+UseParNewGC` 在 JDK 9 起不再有实际作用（ParNew 只能与 CMS 搭配，而 CMS 强制要求 ParNew）。
- JDK 11 中 ParNew 源码被挪进 `src/hotspot/share/gc/cms/parNewGeneration.cpp`（与 CMS 同目录，进一步说明它只是 CMS 的附属）。
- **JDK 14 JEP 363 移除 CMS 时清空了整个 `gc/cms` 目录，ParNew 随之消失**（已核验：`jdk12u`/`jdk13u` 仓库中该文件存在，`jdk14u` 起 404）。JDK 25 的 `src/hotspot/share/gc/` 下只有 `epsilon / g1 / parallel / serial / shared / shenandoah / z`，没有 parnew。

**边界/代价**：ParNew 不能与 Parallel Scavenge/Parallel Old 组合——后者跑在独立的 `ParallelScavengeHeap` 上，两套堆框架不兼容（这也是 6.4 「CMS 对新生代不友好」的根源）。

**追问：JDK 25 里 `-XX:+UseParNewGC` 会怎样？**
期望答案：该选项早已随 CMS 体系移除/失效，JVM 不会启用 ParNew；低延迟诉求应转向 G1/ZGC。能答出「ParNew 不是独立产品，是 CMS 的配套件，CMS 没了它就没意义」即算理解到位。

---

## 4. Parallel Scavenge / Parallel Old：吞吐量优先的 JDK 8 默认

### 4.1 结论与机制

**结论**：Parallel Scavenge（新生代，多线程复制）+ Parallel Old（老年代，多线程标记-整理）是**吞吐量优先**的组合，**JDK 8 服务器级机器的默认收集器**；JDK 25 中仍可用（`-XX:+UseParallelGC`），是批处理场景的正当选择。

机制要点：

- 两个分代的回收都是**多线程并行 + 全程 STW**：把垃圾攒到一定量，开一组 GC 线程一次性收完，单位时间回收效率最高；
- 与 ParNew 的区别不在算法（都是新生代复制），而在**目标**：ParNew 追求缩短单次暂停以配合 CMS，Parallel Scavenge 追求「GC 时间占比最小」，并提供自适应策略自动调堆；
- 源码锚点（jdk25u）：`PSScavenge::invoke`（`src/hotspot/share/gc/parallel/psScavenge.cpp`，新生代回收入口，内部用 `PSPromotionManager` 做复制/晋升、工作窃取任务分发）、`ParallelScavengeHeap::collect` / `ParallelScavengeHeap::do_full_collection`（`gc/parallel/parallelScavengeHeap.cpp`）、`PSAdaptiveSizePolicy`（`gc/parallel/psAdaptiveSizePolicy.cpp`，自适应策略）。

JDK 8 默认选择的源码证据（jdk8u `hotspot/src/share/vm/runtime/arguments.cpp`）：

```cpp
void Arguments::select_gc_ergonomically() {
  if (os::is_server_class_machine()) {
    if (should_auto_select_low_pause_collector()) {
      FLAG_SET_ERGO(bool, UseConcMarkSweepGC, true);
    } else {
      FLAG_SET_ERGO(bool, UseParallelGC, true);
    }
  }
}
// set_parallel_gc_flags() 中：未显式关闭时默认开启 UseParallelOldGC
```

即：服务器级机器默认 Parallel Scavenge，且默认带上 Parallel Old；只有显式设置了足够小的 `MaxGCPauseMillis` 触发自动低延迟选择时才可能选 CMS。

### 4.2 三个核心参数

| 参数 | JDK 8 默认值（已核验 globals.hpp） | 含义 |
| --- | --- | --- |
| `-XX:MaxGCPauseMillis` | `max_uintx`（**未设置目标**） | 最大暂停**软目标**：自适应策略尽量让单次 STW 不超过它，代价是更频繁 GC、吞吐下降 |
| `-XX:GCTimeRatio` | `99` | 用户代码时间 : GC 时间 = 99 : 1，即 GC 时间占比目标 **1/(1+99) = 1%** |
| `-XX:+UseAdaptiveSizePolicy` | `true` | 自动调整 Eden/Survivor 比例、晋升年龄阈值与分代边界（新生代被 `-Xmn` 固定时主要调前两者），去逼近上面两个目标 |

**结论**：Parallel 的调优哲学是「**声明目标，让 JVM 自己调堆**」，而不是手工钉死每个分代大小。自适应策略的优先级是：暂停目标 > 吞吐目标 > 最小占用。

### 4.3 为什么开自适应后 -Xmn / -XX:SurvivorRatio 可能「失效」

**机制**：`-Xmn` 会**同时设置 `NewSize` 与 `MaxNewSize`**，把新生代**总量固定住**；但 `UseAdaptiveSizePolicy`（默认开）下，`PSAdaptiveSizePolicy` 仍会在每次 GC 后按暂停/吞吐统计调整新生代内部的 **Eden/Survivor 比例**与**晋升年龄阈值**。于是：

- `-Xmn` 通常有效——新生代总量被钉住，不会被策略缩放到别的值；
- `-XX:SurvivorRatio` 更容易被覆盖——它只是比例初值，策略会按实际存活率重新划分 Eden 与 Survivor；
- 老年代边界仍可能随整堆扩张而变化（未显式设 `-Xmx` 时尤其明显）。

所以「参数失效」的准确说法是：**被改写的是新生代内部布局与晋升阈值，而不是 `-Xmn` 定下的新生代总量**。

**边界/代价**：

- 想要完全固定分代布局（Eden/Survivor 大小、晋升阈值都可预期，比如已按对象分配速率算好），必须 `-XX:-UseAdaptiveSizePolicy` 关掉自适应，否则比例与阈值仍会被改写；
- `MaxGCPauseMillis` 设得极小（如 10ms）会逼策略把新生代缩得很小 → GC 频率暴涨 → 吞吐显著下降，甚至目标根本达不到。**它是软目标，不是硬保证**（高频追问，见 10）。

### 4.4 与 ParNew + CMS 的对比

| 维度 | Parallel Scavenge + Parallel Old | ParNew + CMS（JDK 8） |
| --- | --- | --- |
| 目标 | 吞吐量（GC 时间占比最小） | 老年代回收的最短停顿 |
| 老年代算法 | 标记-**整理**（无碎片） | 标记-**清除**（有碎片） |
| 老年代回收方式 | 多线程 STW | 并发标记/清除 + 两次短 STW |
| CPU 开销 | GC 时才用多核，平时零开销 | 并发阶段持续占用 CPU |
| 失败模式 | 暂停长但可预期 | concurrent mode failure 退化为单线程 Full GC |
| 适合 | 批处理、后台计算 | 当年的交互式 Web 服务 |

### 4.5 实践与追问

```bash
# JDK 25：吞吐优先批处理
java -XX:+UseParallelGC -Xms4g -Xmx4g -XX:GCTimeRatio=99 -Xlog:gc* -jar batch.jar

# 想要固定新生代布局时，关闭自适应
java -XX:+UseParallelGC -XX:-UseAdaptiveSizePolicy -Xmn1g -XX:SurvivorRatio=8 ...
```

一个可直接运行的对比 demo（同一程序换收集器跑，观察日志差异）：

```java
public class AllocPressure {
    public static void main(String[] args) throws InterruptedException {
        java.util.List<byte[]> hold = new java.util.ArrayList<>();
        for (int i = 0; i < 200_000; i++) {
            byte[] b = new byte[4 * 1024];          // 持续分配 4KB 对象
            if (i % 100 == 0) hold.add(b);          // 少量长寿对象 → 晋升压力
            if (hold.size() > 5_000) hold.remove(0);
        }
        System.out.println("done, held=" + hold.size());
    }
}
```

```bash
javac AllocPressure.java
java -XX:+UseSerialGC   -Xmx256m -Xlog:gc AllocPressure   # 单线程 Pause Young/Full
java -XX:+UseParallelGC -Xmx256m -Xlog:gc AllocPressure   # 多线程 Pause Young/Full
java -XX:+UseG1GC       -Xmx256m -Xlog:gc AllocPressure   # 并发标记周期 + 混合回收
```

**版本边界**：JDK 14 起 ParallelScavenge + **SerialOld** 组合被废弃（JEP 366，`-XX:UseParallelOldGC` 选项触发废弃警告）；JDK 25 的 `-XX:+UseParallelGC` 就是 PS + Parallel Old，无需也不应再单独配 `UseParallelOldGC`。

**追问：JDK 25 还该用 Parallel 吗？**
期望答案：该用的场景仍然存在——离线批处理、ETL、对暂停不敏感但对总耗时敏感的任务，Parallel 的吞吐通常优于 G1（G1 的记忆集与并发标记有额外开销）。JEP 248 也明确：需要最小化资源开销时应显式选择其他收集器。

---

## 5. CMS 深度：四阶段与增量更新

> 本章按 **JDK 8** 行为讲解。CMS 在 JDK 9 废弃（JEP 291）、JDK 14 移除（JEP 363），源码锚点来自 jdk8u / jdk11u 历史仓库。

### 5.1 结论

**结论**：CMS（Concurrent Mark Sweep）是以「**最短回收停顿**」为目标的**老年代**收集器，算法是**标记-清除——不整理**。它把最耗时的标记与清除做成与用户线程并发，只留两次短 STW；代价是碎片、浮动垃圾与 CPU 占用（第 6 章）。

### 5.2 四阶段流程

```mermaid
flowchart LR
    A["① 初始标记<br/>STW<br/>只标记 GC Roots 直连对象"] --> B["② 并发标记<br/>与用户线程并发<br/>遍历整个对象图"]
    B --> C["③ 重新标记<br/>STW<br/>修正并发期间变动<br/>（增量更新）"]
    C --> D["④ 并发清除<br/>与用户线程并发<br/>回收未标记对象<br/>不移动、不整理"]
    D --> E["并发重置<br/>等待下一次触发"]
```

| 阶段 | STW？ | 做什么 | 耗时特征 |
| --- | --- | --- | --- |
| ① 初始标记 | **是** | 仅标记 GC Roots **直接**关联的对象（不深入遍历） | 很快，与 Roots 数量相关 |
| ② 并发标记 | 否 | 从 Roots 出发遍历**整个对象图**，与用户线程并发 | 最耗时，但不停顿 |
| ③ 重新标记 | **是** | 修正并发标记期间因用户线程运行而变动的引用（增量更新写屏障记录的增量） | 比初始标记长，**远短于并发标记** |
| ④ 并发清除 | 否 | 清除未标记对象，回收空间放入空闲列表 | 与用户线程并发 |

注：图中的「并发重置（reset）」是并发周期收尾时的状态复位子阶段，**不计入面试常说的 CMS 四阶段**，答四阶段时不必展开。

细节补充（JDK 8）：并发标记与重新标记之间还有 **concurrent preclean / abortable preclean** 两个并发子阶段，提前处理一部分脏卡，目的是缩短重新标记的 STW；重新标记前可用 `-XX:+CMSScavengeBeforeRemark` 先做一次新生代回收，减少老年代扫描新生代引用的工作量。

**追问：四阶段哪两个 STW？** 初始标记与重新标记。能顺带说出「初始标记只标 Roots 直连所以快，重新标记要处理增量所以比它长」是加分项。

### 5.3 为什么用增量更新而不是 SATB

**结论**：CMS 用**增量更新（Incremental Update）**，G1 用 **SATB（Snapshot-At-The-Beginning）**，两者解决的都是「并发标记期间引用关系变化」的漏标问题，但记录的变更方向相反。

| 方案 | 写屏障记录什么 | 重新标记时怎么处理 | 语义 |
| --- | --- | --- | --- |
| 增量更新（CMS） | **黑对象新增了指向白对象的引用**（插入） | 把这些黑对象重新变灰再扫一遍，保证新引用的对象不被漏杀 | 关注「新增的可达性」 |
| SATB（G1） | **被删除的引用**（删除前的旧值） | 按「标记开始时的快照」继续遍历旧引用，宁可多留（浮动垃圾）不可漏杀 | 关注「开始时的存活快照」 |

机制上为什么 CMS 选增量更新：CMS 的并发清除**不移动对象**，只需保证「活对象不被误杀」，增量更新把并发期间新建立的引用补标即可，写屏障只需在引用**写入**时把所在卡页标脏（配合 mod-union 表记录老年代卡页变动），实现与已有的卡表机制天然契合。SATB 则与 G1 的 Region 复制/转移配合更自然。两种方案的完整推导（漏标两个必要条件、写屏障对比）见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)。

### 5.4 什么时候触发：92% 是怎么来的

**结论**：CMS 不能等老年代满了再收——并发周期执行期间用户线程还在晋升对象，必须**提前触发、预留余量**。默认触发阈值不是写死的 92，而是**算出来的约 92%**。

源码证据（jdk8u `hotspot/src/share/vm/gc_implementation/concurrentMarkSweep/concurrentMarkSweepGeneration.cpp`，`ConcurrentMarkSweepGeneration::init_initiating_occupancy`）：

```cpp
void ConcurrentMarkSweepGeneration::init_initiating_occupancy(intx io, uintx tr) {
  assert(io <= 100 && tr <= 100, "Check the arguments");
  if (io >= 0) {
    _initiating_occupancy = (double)io / 100.0;
  } else {
    _initiating_occupancy = ((100 - MinHeapFreeRatio) +
                             (double)(tr * MinHeapFreeRatio) / 100.0)
                            / 100.0;
  }
}
```

代入 JDK 8 默认值（globals.hpp 已核验）：`CMSInitiatingOccupancyFraction = -1`（表示走公式）、`MinHeapFreeRatio = 40`、`CMSTriggerRatio = 80`：

```text
(100 - 40) + 80 × 40 / 100 = 60 + 32 = 92  → 老年代占用约 92% 时启动并发周期
```

| 参数 | JDK 8 默认 | 作用 |
| --- | --- | --- |
| `-XX:CMSInitiatingOccupancyFraction` | `-1`（按公式 ≈92%） | 显式设置老年代占用触发阈值 |
| `-XX:+UseCMSInitiatingOccupancyOnly` | `false` | 设为 true 后**只按占用阈值触发**，禁用 JVM 基于晋升历史的自适应预测 |
| `-XX:CMSBootstrapOccupancy` | `50` | 启动初期没有统计数据时，占用到 50% 先收一次以「自举」统计 |

**边界**：默认模式下 JVM 会根据历史晋升速率动态预测触发时机（可能早于也可能晚于 92%）；生产上想要**确定性**，通常显式设 `CMSInitiatingOccupancyFraction=70`（按晋升速率留余量）并加 `UseCMSInitiatingOccupancyOnly`。阈值设太高 → concurrent mode failure；设太低 → GC 频繁、吞吐下降。

### 5.5 源码锚点与日志

| 锚点 | 位置 | 说明 |
| --- | --- | --- |
| `CMSCollector::collect` | jdk8u `hotspot/src/share/vm/gc_implementation/concurrentMarkSweep/concurrentMarkSweepGeneration.cpp`；jdk11u 移至 `src/hotspot/share/gc/cms/concurrentMarkSweepGeneration.cpp` | CMS 收集总入口，决定走并发还是前台 |
| `CMSCollector::collect_in_background` | 同上 | 后台并发周期（四阶段） |
| `CMSCollector::collect_in_foreground` | 同上（JDK 8） | 前台收集：STW 的**标记-清除**，不压缩 |
| `CMSCollector::do_compaction_work` | 同上（JDK 8） | Full GC 需要压缩时的整堆压缩路径：调用 `GenMarkSweep`（日志 `CMS:MSC`） |
| `ConcurrentMarkSweepGeneration::init_initiating_occupancy` | 同上 | 触发阈值计算（5.4 已引） |
| `GenMarkSweep::invoke_at_safepoint` | jdk8u `hotspot/src/share/vm/memory/genMarkSweep.cpp` | 单线程整堆**标记-整理**（移动对象），由退化后的 Full GC 走到 |

JDK 8 典型启动参数与日志（日志为示意格式）：

```bash
# JDK 8 低延迟 Web 服务的经典配置（历史配置，JDK 14+ 不可用）
java -XX:+UseConcMarkSweepGC -XX:+UseParNewGC \
     -Xms4g -Xmx4g -Xmn1g \
     -XX:CMSInitiatingOccupancyFraction=70 -XX:+UseCMSInitiatingOccupancyOnly \
     -XX:+PrintGCDetails -XX:+PrintGCDateStamps -jar webapp.jar
```

```text
[GC (CMS Initial Mark) [1 CMS-initial-mark: 2936012K(3145728K)] ... 0.02 secs]
[CMS-concurrent-mark-start]
[CMS-concurrent-mark: 0.85/0.85 secs]
[GC (CMS Final Remark) ... 0.05 secs]
[CMS-concurrent-sweep-start]
[CMS-concurrent-sweep: 0.40/0.40 secs]
```

---

## 6. CMS 的四个代价：CPU、浮动垃圾、碎片、组合受限

### 6.1 代价一：CPU 敏感

**结论**：并发标记/清除阶段要占用 CPU 与用户线程抢资源，**吞吐量必然下降**；核数越少越痛。

**机制**：并发阶段线程数由 `ConcGCThreads` 控制，JDK 8 默认公式已核验（jdk8u `concurrentMarkSweepGeneration.cpp`，`CMSCollector` 构造处）：

```cpp
if (CMSConcurrentMTEnabled) {
  if (FLAG_IS_DEFAULT(ConcGCThreads)) {
    // just for now
    FLAG_SET_DEFAULT(ConcGCThreads, (ParallelGCThreads + 3)/4);
  }
  ...
}
```

即默认约为并行 GC 线程数的 **1/4**（向上取整）。举例：4 核机器 `ParallelGCThreads=4` → `ConcGCThreads=(4+3)/4=1`，并发阶段相当于**常驻占用 1/4 的 CPU**；核多时占比下降，但绝对线程数上升。

**边界/代价**：CPU 本就吃紧的服务（如 4 核跑满的业务），CMS 并发阶段会直接挤占业务吞吐；这也是「CMS 适合核数较多、CPU 有余量」说法的来源。

### 6.2 代价二：浮动垃圾 + concurrent mode failure

**结论**：并发清除期间用户线程还在产生新垃圾（**浮动垃圾**，本次周期收不掉，只能留给下次），所以必须预留空间；预留不足时老年代在并发周期中途被填满，触发 **concurrent mode failure**——CMS 放弃并发，**退化为单线程标记-整理 Full GC（Serial Old 语义）**，STW 从毫秒级跳到秒级甚至更长。

机制链条：

```mermaid
flowchart TD
    A["老年代占用达到触发阈值<br/>启动并发周期"] --> B["并发标记/清除进行中<br/>用户线程持续晋升对象"]
    B --> C{"老年代剩余空间<br/>够不够晋升?"}
    C -- 够 --> D["并发周期正常完成<br/>浮动垃圾留到下次"]
    C -- 不够 --> E["concurrent mode failure"]
    E --> F["STW：单线程 Mark-Sweep-Compact Full GC<br/>（do_compaction_work → GenMarkSweep 路径）"]
    F --> G["长停顿：几秒~几十秒<br/>大堆下尤其致命"]
```

- 退化路径：CMS 的前台收集（`CMSCollector::collect_in_foreground`）本身是 STW 的标记-**清除**、不压缩；需要压缩时由 `CMSCollector::do_compaction_work` 走 `GenMarkSweep::invoke_at_safepoint`（jdk8u `memory/genMarkSweep.cpp`），单线程整堆**标记-整理**、会移动对象。默认 `UseCMSCompactAtFullCollection=true` + `CMSFullGCsBeforeCompaction=0`，所以退化后的 Full GC 表现为标记-整理——与并发周期的「并发 + 不移动」是两条完全不同的路径。
- **版本归属**：JDK 9 JEP 214 移除了控制「CMS foreground 收集器」的参数（`-XX:+UseCMSCompactAtFullCollection`、`-XX:+CMSFullGCsBeforeCompaction`、`-XX:+UseCMSCollectionPassing`），但 JDK 9~13 中 CMS 失败后退化为单线程 MSC Full GC 的行为仍在（走 `GenCollectedHeap` 的整堆收集路径）。

**怎么避免**（高频追问）：

1. **提前触发**：调低 `CMSInitiatingOccupancyFraction`（如 70），给并发周期执行期间的晋升留足余量；
2. **锁定阈值**：`-XX:+UseCMSInitiatingOccupancyOnly`，不让自适应预测把触发时机推迟；
3. **留余量的定量思路**：余量 ≥ 并发周期时长 × 晋升速率 + 浮动垃圾估计；晋升速率可从 GC 日志统计；
4. 降低晋升速率本身：增大新生代/ Survivor、减少长寿对象分配（治本，见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)）。

### 6.3 代价三：碎片与 promotion failure

**结论**：标记-**清除**不移动对象，回收后的空间是**不连续的空闲块**（CMS 老年代用空闲列表 `CompactibleFreeListSpace` 管理）。碎片积累到「总空间够、但找不到一块连续空间容纳晋升对象」时，发生 **promotion failure**，同样退化为单线程 Full GC。

| 参数（仅 JDK 8 有效） | 默认 | 作用 |
| --- | --- | --- |
| `-XX:+UseCMSCompactAtFullCollection` | `true` | Full GC 时做压缩整理 |
| `-XX:CMSFullGCsBeforeCompaction` | `0` | 每 N 次 Full GC 才压缩一次（0 = 每次都压缩） |

**边界**：这两个参数只作用于**退化后的 Full GC**，不能让并发周期本身整理内存——压缩必须移动对象，而 CMS 的并发阶段没有转发指针/读屏障这类支撑并发转移的机制，**碎片在 CMS 的设计内无解**，只能靠 Full GC 定期「大扫除」，而大扫除又是长 STW。这两个参数在 JDK 9 被 JEP 214 移除。

### 6.4 代价四：对新生代不友好（组合受限）

**结论**：CMS 只管老年代，新生代必须搭配 **ParNew**（经典组合）或 Serial（DefNew+CMS，JDK 8 废弃、JDK 9 移除）；**不能与 Parallel Scavenge 组合**。

机制原因：CMS/ParNew/Serial 跑在 `GenCollectedHeap` 分代堆框架上，而 Parallel Scavenge 跑在独立的 `ParallelScavengeHeap` 上，两套堆的空间布局、卡表与晋升协议互不兼容。于是想要「新生代吞吐 + 老年代低延迟」的用户没有官方组合可用——这正是 G1 用一套 Region 化框架统一整堆的动机之一。

### 6.5 concurrent mode failure vs promotion failure 区分表

| 维度 | concurrent mode failure | promotion failure |
| --- | --- | --- |
| 发生时机 | **老年代并发周期进行中** | **新生代 GC 晋升时** |
| 直接原因 | 老年代被填满，并发周期来不及收完（空间不足） | 老年代**找不到连续空间**放晋升对象（碎片，或空间不足） |
| 根因指向 | 触发太晚 / 晋升太快 / 余量不足 | 碎片积累（标记-清除的固有代价） |
| 日志关键字（JDK 8） | `concurrent mode failure` | `promotion failed` |
| 共同后果 | 都退化为单线程标记-整理 Full GC，长 STW | 同左 |
| 对策 | 调低触发阈值 + 锁定阈值 + 留余量 | 定期压缩（Full GC）、降低晋升速率；根治靠换整理型收集器 |

**追问：两者一定伴随出现吗？**
不一定。promotion failure 可以在没有并发周期时单独发生（纯碎片问题）；concurrent mode failure 也可以在没有碎片时发生（纯空间不足）。但两者都指向同一个事实：CMS 的并发回收「跑不赢」用户线程的分配/晋升。

---

## 7. CMS 为什么被移除：JEP 291 → JEP 363

**结论**：CMS 的移除不是「性能被全面超越」，而是**维护成本 + 设计缺陷无解 + 替代品成熟**三件事叠加。

| 时间 | 事件 | 关键内容 |
| --- | --- | --- |
| JDK 8 | JEP 173 废弃边缘组合 | DefNew+CMS、ParNew+SerialOld、iCMS 等被废弃 |
| JDK 9 | JEP 214 移除上述组合 | 相关参数直接失效 |
| JDK 9 | **JEP 291 废弃 CMS** | 命令行使用 `-XX:+UseConcMarkSweepGC` 打印废弃警告；官方理由：「降低 GC 代码库的维护负担，加速新收集器开发」，G1 是长期替代者 |
| JDK 14 | **JEP 363 移除 CMS** | 删除 `gc/cms` 目录与全部 CMS 专属参数（ParNew 随之消失） |

JEP 363 原文给出的理由（已核验）：

1. **无人维护**：JEP 291 废弃后两年多，「没有可信的贡献者站出来承担 CMS 的维护」；
2. **替代品已成熟**：期间 ZGC、Shenandoah 问世，G1 持续改进——「G1 自 JDK 6 起就是 CMS 的预期继任者」；
3. **开销已可接受**：现有收集器即使不全面超越 CMS，开销也小到可以安全移除 CMS。

而 CMS 自身的设计缺陷（第 6 章）在标记-清除框架内**无解**：碎片只能靠 STW 压缩、退化只能靠单线程 Full GC、并发转移需要读屏障/转发指针那套全新机制——等于重写。与其背着这套复杂代码阻碍 GC 接口演进（JEP 304），不如移除。

**JDK 25 中传 `-XX:+UseConcMarkSweepGC` 会怎样？**（JEP 363 原文行为）

```text
Java HotSpot(TM) 64-Bit Server VM warning: Ignoring option UseConcMarkSweepGC;
support was removed in 14.0
```

**打印警告后忽略该选项，用默认收集器（G1）继续启动**——不是报错退出。迁移时务必检查启动脚本：老参数「静默失效」比启动失败更危险，你以为在用低延迟配置，实际跑的是默认 G1。

**追问：有没有 CMS 仍比 G1 好的场景？**
JEP 291 自己承认「对某些应用 CMS 非常合适，甚至可能一直优于 G1」。但工程决策不只看单点性能：无维护者意味着安全修复与 bug 修复都没有保障，这才是移除的决定性因素。

---

## 8. Epsilon：不做回收的「收集器」

**结论**：Epsilon（JDK 11，JEP 318）是 **no-op GC**——只处理内存分配，**不做任何回收**；堆耗尽即 OOM/JVM 退出。它是测试与特殊场景工具，**不是生产收集器**。

机制（JEP 318 原文核验）：

- 在单块连续内存上做**线性分配**，发放无锁 TLAB；没有任何 GC 周期，**写屏障完全为空**（连其他收集器至少一次的引用写屏障都省了）；
- `System.gc()` 无事可做；堆耗尽时按常规路径抛 `OutOfMemoryError`（可配 `-XX:+HeapDumpOnOutOfMemoryError` 留现场）；
- **JDK 25 中仍是实验选项**（已核验 jdk25u `src/hotspot/share/gc/shared/gc_globals.hpp`：`UseEpsilonGC` 标记为 `EXPERIMENTAL`），启用必须带解锁参数。

用途（JEP 318 列举）：

| 场景 | 用法 |
| --- | --- |
| 性能基准排除 GC 干扰 | 同一负载分别用 Epsilon 与真实 GC 跑，差值即 GC 成本 |
| 内存压力测试 | 「这个任务不该分配超过 1GB」→ `-Xmx1g` + Epsilon，超了立刻 OOM 崩溃留 dump，而不是被 GC 掩盖 |
| 极短生命周期任务 | 进程跑完就退，堆反正随进程释放，GC 周期纯属浪费 |
| VM-GC 接口测试 | 验证最小 GC 接口实现（JEP 304 相关） |

```bash
java -XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC \
     -Xmx1g -Xlog:gc -XX:+HeapDumpOnOutOfMemoryError -jar short-job.jar
```

**边界/代价**：任何持续分配的程序最终必然 OOM；误开到生产就是定时炸弹——这正是它保持实验选项、需要显式解锁的原因。

**追问：Epsilon 什么时候用？**
期望答案：三类——差分性能测试（量化 GC 开销）、分配上限断言（内存压力测试）、跑完即退的极短任务。能说出「它把 GC 从系统里拿掉，用来证明 GC 值不值」即到位。

---

## 9. 选型决策：JDK 25 视角

### 9.1 先搞清楚「不配置时 JVM 选什么」

| JDK 版本 | 默认选择逻辑 |
| --- | --- |
| JDK 8 | 服务器级机器 → Parallel Scavenge + Parallel Old；客户端/小机器 → Serial |
| JDK 9 ~ 26（含 **JDK 25**） | 服务器级机器 → **G1**（JEP 248）；**CPU ≤ 1 或物理内存 < 1792MB → Serial** |
| JDK 27+ | **一律 G1**（JEP 523 取消小机器 ergonomics），显式指定的收集器始终优先 |

**追问：为什么 JDK 8 默认是 PS+PO 而不是 CMS？**
期望答案：当年的默认假设是「服务器 = 吞吐优先」，PS+PO 无并发开销、无碎片、行为可预期，适合作为无人调优时的保守默认；CMS 的 CPU 占用、碎片与退化风险需要用户显式承担，所以是 opt-in。JDK 9 JEP 248 把默认哲学反转了——原文：「**限制 GC 暂停时间通常比最大化吞吐量更重要**」，G1 在 8u40（JEP 156 并发类卸载）后功能完备，才接棒默认。

### 9.2 决策树与决策表

```mermaid
flowchart TD
    A["JDK 25 选收集器"] --> B{"单核 / 堆 < 100MB<br/>极致省内存?"}
    B -- 是 --> C["Serial<br/>-XX:+UseSerialGC"]
    B -- 否 --> D{"吞吐优先的批处理<br/>暂停不敏感?"}
    D -- 是 --> E["Parallel<br/>-XX:+UseParallelGC"]
    D -- 否 --> F{"超大堆 + 亚毫秒<br/>暂停硬指标?"}
    F -- 是 --> G["ZGC 分代<br/>-XX:+UseZGC"]
    F -- 否 --> H["G1（默认）<br/>-XX:+UseG1GC<br/>MaxGCPauseMillis 设目标"]
    G -. 备选 .-> I["Shenandoah<br/>-XX:+UseShenandoahGC"]
```

| 场景 | 推荐 | 理由与备注 |
| --- | --- | --- |
| 单核容器、堆 < 100MB、CLI/sidecar | Serial | 无并行开销、footprint 最小；JDK 25 ergonomics 本来就会这么选 |
| 离线批处理、ETL、吞吐优先 | Parallel | GC 时间占比最小；`GCTimeRatio` 声明目标即可 |
| 通用在线服务（几 GB ~ 几十 GB 堆） | **G1** | 默认即合理；暂停目标用 `MaxGCPauseMillis`（软目标），细节见 [G1 收集器](g1-collector.md) |
| 超大堆（几十 GB+）/ 亚毫秒暂停 | ZGC | 并发转移，暂停与堆大小解耦；JDK 23+ 默认分代，见 [ZGC 与 Shenandoah](zgc-and-shenandoah.md) |
| 同上，Red Hat 系生态 | Shenandoah | JDK 15 转正；分代模式 JDK 25 转正（JEP 521），但**默认仍是单代**，需 `-XX:ShenandoahGCMode=generational` |
| JDK 8 遗留低延迟服务（ParNew+CMS） | **升级到 G1/ZGC** | CMS 已移除，老参数在 JDK 14+ 静默失效（第 7 章）；无法升级时留在 JDK 8/11 并评估维护风险 |
| 性能基准 / 内存压力测试 / 极短任务 | Epsilon | 实验选项，绝不进生产 |

### 9.3 JDK 8 组合 → JDK 25 迁移对照

| JDK 8 组合 | JDK 25 替代 | 迁移注意 |
| --- | --- | --- |
| ParNew + CMS | G1（通用）或 ZGC（极致低延迟） | 删除全部 CMS/ParNew 参数；`CMSInitiatingOccupancyFraction` 的「提前触发留余量」思想对应 G1 的 `InitiatingHeapOccupancyPercent` |
| Parallel Scavenge + Parallel Old | Parallel（不变） | 删除 `-XX:+UseParallelOldGC`（JDK 14 起废弃）；JDK 8 的 `-XX:+PrintGCDetails` 换成 `-Xlog:gc*` |
| Serial / Serial Old | Serial（不变） | 小机器上 JDK 25 仍会自动选它（JDK 27 起需显式指定） |
| DefNew + CMS / ParNew + SerialOld | 无对应，直接 G1 | JDK 9 起这些组合已启动失败（JEP 214） |

调优方法论与 GC 日志解读见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)、[性能工具与排查](performance-tools-and-troubleshooting.md)；版本演进全貌见 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)。

---

## 10. 高频追问集

| # | 追问 | 期望答案要点 |
| --- | --- | --- |
| 1 | CMS 四阶段哪两个 STW？ | 初始标记、重新标记。初始标记只标 Roots 直连所以快；重新标记处理增量更新记录的变动，比初始标记长但远短于并发标记 |
| 2 | concurrent mode failure 怎么避免？ | 提前触发（调低 `CMSInitiatingOccupancyFraction`，如 70）+ `UseCMSInitiatingOccupancyOnly` 锁定阈值 + 按「并发周期时长 × 晋升速率」留余量；治本是降低晋升速率 |
| 3 | CMS 为什么有碎片而 G1 没有？ | CMS 标记-清除不移动对象，空闲列表管理不连续空间；G1 以 Region 为单位做**复制式回收**，活对象搬走后天然是连续空间，整体等价于标记-整理 |
| 4 | Parallel 的 MaxGCPauseMillis 是硬保证吗？ | 不是，软目标。自适应策略靠缩小新生代等手段逼近它，代价是 GC 更频繁、吞吐下降；设得过小可能完全达不到 |
| 5 | 为什么 JDK 8 默认不是 CMS？ | 默认假设服务器吞吐优先：PS+PO 无并发开销、无碎片、可预期；CMS 的 CPU/碎片/退化风险需显式 opt-in。JDK 9 JEP 248 才把默认哲学改为「暂停优先」 |
| 6 | Epsilon 什么时候用？ | 差分性能测试（隔离 GC 成本）、内存压力测试（分配上限断言）、极短生命周期任务；堆耗尽即 OOM，不是生产收集器 |
| 7 | concurrent mode failure 和 promotion failure 区别？ | 前者是并发周期中老年代**空间不足**，后者是晋升时**找不到连续空间**（碎片）；都退化为单线程 Full GC，但根因与对策不同（见 6.5 表） |
| 8 | 开了 UseAdaptiveSizePolicy，为什么 -Xmn / SurvivorRatio 没按预期生效？ | `-Xmn` 同时设 `NewSize` 与 `MaxNewSize`，一般能钉住新生代总量；被改写的是新生代内部的 Eden/Survivor 比例与晋升阈值（`SurvivorRatio` 最容易被覆盖）。要完全固定布局需 `-XX:-UseAdaptiveSizePolicy` |
| 9 | CMS 为什么用增量更新不用 SATB？ | 增量更新记录「黑→白新增引用」，重新标记补扫，保证不漏杀；与 CMS 不移动对象、复用卡表的设计契合。SATB 记录删除、保开始快照，与 G1 的 Region 转移配合更自然 |
| 10 | JDK 25 还有 ParNew 吗？ | 没有。ParNew 只是 CMS 的配套新生代收集器，JDK 14 JEP 363 清空 gc/cms 目录时一并移除（JDK 11 起它已挪进 gc/cms 目录） |
| 11 | JDK 25 传 UseConcMarkSweepGC 会报错吗？ | 不报错：打印「Ignoring option ... support was removed in 14.0」警告后用默认收集器继续跑。静默失效比报错更危险，迁移要清理启动脚本 |
| 12 | 单核小容器为什么 Serial 反而最优？ | 多线程 GC 在单核上只有调度开销没有加速；Serial 元数据最少、footprint 最小。JDK 9~26 ergonomics 在 ≤1 CPU 或 <1792MB 时自动选 Serial（JDK 27 JEP 523 才改为一律 G1） |
| 13 | CMS 退化后的 Full GC 为什么特别慢？ | 退化为**单线程**标记-整理（Serial Old 语义），大堆下秒级~几十秒 STW；并发收集器平时省下的停顿，一次退化全吐回去 |
| 14 | 吞吐量怎么算？GCTimeRatio=99 什么意思？ | 吞吐 = 用户代码时间 / (用户代码时间 + GC 时间)；GCTimeRatio 是用户时间:GC 时间的比值，99 → GC 占比目标 1/(1+99)=1% |

---

## 11. 参考资料

官方文档（均已核验）：

- JEP 291: Deprecate the Concurrent Mark Sweep (CMS) Garbage Collector（JDK 9）：<https://openjdk.org/jeps/291>
- JEP 363: Remove the Concurrent Mark Sweep (CMS) Garbage Collector（JDK 14）：<https://openjdk.org/jeps/363>
- JEP 248: Make G1 the Default Garbage Collector（JDK 9）：<https://openjdk.org/jeps/248>
- JEP 523: Make G1 the Default Garbage Collector in All Environments（JDK 27）：<https://openjdk.org/jeps/523>
- JEP 214: Remove GC Combinations Deprecated in JDK 8（JDK 9）：<https://openjdk.org/jeps/214>
- JEP 366: Deprecate the ParallelScavenge + SerialOld GC Combination（JDK 14）：<https://openjdk.org/jeps/366>
- JEP 318: Epsilon: A No-Op Garbage Collector（JDK 11）：<https://openjdk.org/jeps/318>
- JEP 474 / 490（ZGC 分代默认 / 移除非分代）：<https://openjdk.org/jeps/474>、<https://openjdk.org/jeps/490>
- JEP 521: Generational Shenandoah（JDK 25 转正）：<https://openjdk.org/jeps/521>
- Oracle JDK 8 GC 调优指南（CMS/Parallel 章节）：<https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/>
- Oracle JDK 25 GC 调优指南：<https://docs.oracle.com/en/java/javase/25/gctuning/>
- Oracle JDK 迁移指南（JDK 8 → 后续版本的 GC 变更）：<https://docs.oracle.com/en/java/javase/25/migrate/migrating-from-jdk-8-later-jdk-releases.html>

源码锚点汇总（C++ 侧 `类名::方法名`；CMS 为历史版本锚点）：

| 锚点 | 仓库/路径 |
| --- | --- |
| `PSScavenge::invoke` | jdk25u `src/hotspot/share/gc/parallel/psScavenge.cpp` |
| `ParallelScavengeHeap::collect` / `::do_full_collection` | jdk25u `src/hotspot/share/gc/parallel/parallelScavengeHeap.cpp` |
| `PSAdaptiveSizePolicy` | jdk25u `src/hotspot/share/gc/parallel/psAdaptiveSizePolicy.cpp` |
| `DefNewGeneration::collect` | jdk25u `src/hotspot/share/gc/serial/defNewGeneration.cpp` |
| `SerialFullGC::invoke_at_safepoint` | jdk25u `src/hotspot/share/gc/serial/serialFullGC.cpp`（JDK 25 的 Serial 整堆 Full GC 入口；JDK 8 对应 `GenMarkSweep::invoke_at_safepoint`） |
| `UseEpsilonGC`（EXPERIMENTAL） | jdk25u `src/hotspot/share/gc/shared/gc_globals.hpp` |
| `Arguments::select_gc_ergonomically` / `set_parallel_gc_flags` | jdk8u `hotspot/src/share/vm/runtime/arguments.cpp`（JDK 8 默认选择） |
| `CMSCollector::collect` / `collect_in_background` / `collect_in_foreground` / `do_compaction_work` | jdk8u `hotspot/src/share/vm/gc_implementation/concurrentMarkSweep/concurrentMarkSweepGeneration.cpp`；jdk11u `src/hotspot/share/gc/cms/concurrentMarkSweepGeneration.cpp`（JDK 14 移除） |
| `ConcurrentMarkSweepGeneration::init_initiating_occupancy` | 同上（92% 触发阈值公式） |
| `ConcGCThreads = (ParallelGCThreads + 3)/4` | jdk8u 同上文件，`CMSCollector` 构造处 |
| `CompactibleFreeListSpace`（CMS 空闲列表） | jdk8u `hotspot/src/share/vm/gc_implementation/concurrentMarkSweep/compactibleFreeListSpace.cpp` |
| `ParNewGeneration::collect` | jdk8u `hotspot/src/share/vm/gc_implementation/parNew/parNewGeneration.cpp`；jdk11u~jdk13u `src/hotspot/share/gc/cms/parNewGeneration.cpp`（JDK 14 移除） |
| `GenMarkSweep::invoke_at_safepoint` | jdk8u `hotspot/src/share/vm/memory/genMarkSweep.cpp`（单线程整堆 MSC） |
| CMS/Parallel 参数默认值 | jdk8u `hotspot/src/share/vm/runtime/globals.hpp`（`CMSInitiatingOccupancyFraction=-1`、`CMSTriggerRatio=80`、`MinHeapFreeRatio=40`、`GCTimeRatio=99`、`UseAdaptiveSizePolicy=true`、`UseCMSCompactAtFullCollection=true`、`CMSFullGCsBeforeCompaction=0`） |

---

## 附：一页速记

**全景**
1. 吞吐、暂停、占用是不可能三角：Serial 站「省」、Parallel 站「吞吐」、CMS/G1/ZGC 站「暂停」，越往低延迟走，CPU 与元数据开销越大。
2. 经典 vs 现代的分界：G1 起 Region 化整堆、复制式回收；ZGC/Shenandoah 连转移都并发。

**Serial / ParNew**
3. Serial = 单线程 STW，新生代复制 + 老年代标记-整理；单核小堆最优，JDK 9~26 小机器 ergonomics 自动选它（JDK 27 JEP 523 改一律 G1）。
4. ParNew = Serial 多线程版，只为 CMS 存在；JDK 14 随 CMS 一起移除，JDK 25 无此收集器。

**Parallel**
5. JDK 8 服务器默认 PS+PO；吞吐优先，`GCTimeRatio=99` → GC 占比目标 1%。
6. `MaxGCPauseMillis` 是软目标；`UseAdaptiveSizePolicy` 默认开，`-Xmn` 能固定新生代总量，但 Eden/Survivor 比例（`SurvivorRatio`）与晋升阈值仍会被改写，要完全固定布局先关自适应。

**CMS（JDK 8 行为，JDK 14 移除）**
7. 四阶段：初始标记（STW）→ 并发标记 → 重新标记（STW）→ 并发清除；标记-**清除**不整理。
8. 增量更新写屏障记「新增引用」，重新标记补扫；G1 用 SATB 记「删除引用」。
9. 触发阈值默认 ≈92%（-1 → 公式 (100-40)+80×40/100）；生产常设 70 + `UseCMSInitiatingOccupancyOnly`。
10. 四代价：CPU 敏感（ConcGCThreads≈(ParallelGCThreads+3)/4）、浮动垃圾→concurrent mode failure、碎片→promotion failure、只能配 ParNew/Serial。
11. 两种 failure 都退化为**单线程** Full GC（默认压缩配置下即标记-整理），长 STW；前者空间不足、后者碎片，区分根因再谈对策。
12. 移除逻辑：JEP 291（9 废弃）→ JEP 363（14 移除）；无人维护 + 缺陷无解 + G1/ZGC 成熟；JDK 25 传老参数只警告不报错，静默回落默认收集器。

**Epsilon 与选型**
13. Epsilon = 只分配不回收，堆尽即 OOM；基准测试/压力测试/极短任务用，JDK 25 仍是实验选项。
14. JDK 25 选型：单核小堆 Serial；批处理 Parallel；通用 G1（默认）；亚毫秒大堆 ZGC/Shenandoah；JDK 8 的 CMS 配置升级后必须清理。

**一句话**
> 经典收集器的全部面试题，最终都指向同一个判断：**你知不知道自己在用 CPU、碎片和退化风险换停顿，以及这笔交易在什么条件下会崩盘——CMS 的崩盘方式，就是 G1/ZGC 的设计动机。**
