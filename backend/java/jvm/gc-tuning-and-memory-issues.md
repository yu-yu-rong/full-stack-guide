# GC 调优与内存问题：参数体系、GC 日志、OOM 分类与调优案例

> 一句话概括：GC 调优的第一原则是「先证明这是 GC 问题，再动手」——多数线上慢不是 GC 的锅；
> 本文把**参数体系、GC 日志逐字段解读、OOM 分类（8 类 JVM OOM + 1 类内核 OOMKilled）、堆 dump 与 MAT、六个调优案例、容器内存**串成一条「监控 → 定位 → 单变量调整 → 验证」的可执行链路，每个结论都标注版本归属与边界。

预计阅读时间：大约 80 分钟

所属主题：[JVM 常见面试题总结](summary.md)

版本基线：**JDK 25 LTS（HotSpot）**。GC 日志与参数按 **JDK 9+ 统一日志（`-Xlog`，JEP 271）** 讲解，JDK 8 旧参数（`-XX:+PrintGCDetails`、`-Xloggc` 等）随文对照；容器内存感知按 **JDK 10+（`-XX:+UseContainerSupport` 默认开启，8u191+ 回移）**。源码锚点以 `openjdk/jdk`（含 `jdk25u` 更新仓库）为准，关键事实已对照官方文档（docs.oracle.com/en/java/javase/25/、openjdk.org/jeps）核验；**少数无法直接核验的项在文中明确标注**。收集器内部机制（G1 分区/并发标记、ZGC 着色指针、CMS 增量更新）不在本篇推导，分别链接 [G1 收集器](g1-collector.md)、[ZGC 与 Shenandoah](zgc-and-shenandoah.md)、[经典收集器与 CMS](classic-collectors-and-cms.md)；工具的系统性讲解（jcmd/JFR/Arthas/async-profiler/NMT/线程与 CPU 排查 SOP）见 [性能工具与排查](performance-tools-and-troubleshooting.md)，本篇用到 jstat/jmap/MAT 时只给命令与解读。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1~2.3、3.1、3.5、4.0~4.1、5.1、8 | 参数怎么配、日志长什么样、OOM 先看哪条消息、dump 怎么拿 |
| 中级（1~3 年） | 全部，重点 2.4~2.6、3.2~3.4、4.2~4.5、5.2~5.4、6 | GC cause 清单、吞吐计算、MAT 支配树、泄漏模式、案例定位 |
| 高级（3 年+） | 2.5、3.3、4.2、4.7~4.8、6.4~6.6、7 | System.gc() 边界、G1（25.0.0 及更早、未回移版本）不支持 overhead limit 的坑、evacuation failure、TTSP、RSS 核算 |
| 选型/架构 | 1.2~1.4、2.2、7、8 | 目标三角与优先级、容器参数策略、什么场景不该调 GC |

目录：

1. 调优方法论：先问「要不要调」
2. 参数体系：标准 / -X / -XX / -Xlog
3. GC 日志解读（核心）
4. OOM 分类全表（核心）
5. 堆 dump 与 MAT 分析（核心）
6. 六个典型调优案例
7. 容器与云原生内存
8. 高频追问集
9. 参考资料
附：一页速记

---

## 1. 调优方法论：先问「要不要调」

### 1.1 多数问题不是 GC 问题

**结论**：线上「慢」的来源有三类——**资源不够**（CPU/内存/IO）、**软件自己卡住**（锁、算法、序列化、连接池）、**外部依赖慢**（DB、下游 RPC）。GC 只是「软件卡住」里的一种。上来就调 `-Xmx`、换收集器，往往治错了病。

| 现象 | 先怀疑 | 证实手段 |
| --- | --- | --- |
| CPU 不高但 P99 高、线程都在 WAITING | 锁、连接池耗尽、下游慢 | 线程 dump、off-CPU（见 [性能工具与排查](performance-tools-and-troubleshooting.md)） |
| CPU 100%、QPS 不高 | 死循环、正则回溯、序列化、**GC 抢 CPU** | 火焰图；热点在 `GC Thread` 才转 GC 日志 |
| 周期性抖动 | 定时任务、日志切割、**Full GC** | GC 日志时间轴与抖动对齐 |
| 内存持续上涨、最终 OOMKilled | 泄漏、缓存无上限、堆外 | RSS 曲线 + dump/NMT（第 4、7 章） |

**判据**：只有当 **GC 日志显示暂停时间/频率与业务抖动在时间轴上对齐**，且 **GC 时间占比（1 - 吞吐）显著**时，才认定是 GC 问题。操作系统层的 USE 排查骨架见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md)，本篇不重复。

### 1.2 目标三角：吞吐 / 暂停 / footprint

**结论**：GC 调优是在三个互相拉扯的目标里做取舍，**没有免费的午餐**：

| 目标 | 含义 | 想要它，代价是 |
| --- | --- | --- |
| 吞吐（Throughput） | 应用时间 / 总时间，`1 - GC时间占比` | 大堆、少 GC → 单次暂停更长、footprint 更大 |
| 暂停（Latency） | 单次 STW 时长、P99 | 小堆、并发收集 → GC 更频繁、吞吐下降、CPU 开销 |
| 占用（Footprint） | 进程 RSS / 容器 limit | 小堆省内存 → GC 更频繁、吞吐下降 |

**优先级由业务定**：批处理/离线计算优先吞吐（Parallel）；在线接口优先暂停（G1/ZGC）；Serverless/密集部署优先 footprint（Serial/小堆 + CDS）。收集器选型的机制依据见 [经典收集器与 CMS](classic-collectors-and-cms.md)、[G1](g1-collector.md)、[ZGC 与 Shenandoah](zgc-and-shenandoah.md)。

### 1.3 调优流程

```mermaid
flowchart TD
    A["建立监控基线<br/>GC 日志 + jstat + RSS + P99"] --> B{"是 GC 问题吗？<br/>暂停与抖动时间轴对齐？"}
    B -- "否" --> C["转锁/IO/下游/算法排查<br/>（性能工具专题）"]
    B -- "是" --> D["定位瓶颈类型<br/>分配速率？晋升？泄漏？元空间？暂停？"]
    D --> E["单变量调整<br/>一次只改一个参数"]
    E --> F["同基准压测验证<br/>吞吐/P99/RSS 三指标对比"]
    F --> G{"达标？"}
    G -- "否" --> D
    G -- "是" --> H["灰度 1%→10%→50%→100%<br/>每步指标门禁 + 一键回滚"]
```

**纪律**：① 先取证再动手（重启会销毁现场）；② **一次只改一个变量**，否则无法归因；③ 用同一压测基准对比，防止「优化了 A，瓶颈转移到 B」；④ 灰度 + 回滚预案。

### 1.4 「不要抄参数」原则

网上流传的「万能 JVM 参数模板」几乎都有害：参数最优值取决于**堆大小、对象分配速率、存活集大小、CPU 核数、业务延迟目标**，这些在你的系统里各不相同。抄来的 `-XX:G1NewSizePercent=30 -XX:MaxGCPauseMillis=50` 可能恰好关掉 G1 的自适应、把暂停目标设成不可达，反而更差。**正确做法**：先用默认值跑，拿日志证明默认值哪里不满足目标，再针对性调一个参数。能说出「我先不调，先看日志」比背二十个参数更加分。

---

## 2. 参数体系：标准 / -X / -XX / -Xlog

### 2.1 三类参数

| 类别 | 形式 | 稳定性 | 例子 |
| --- | --- | --- | --- |
| 标准参数 | `-` 开头 | 所有 JVM 实现必须支持，向后兼容 | `-version`、`-cp`、`-Dkey=value`、`-jar` |
| 非标准参数 | `-X` 开头 | HotSpot 特有，**可能随版本变化** | `-Xms`、`-Xmx`、`-Xss`、`-Xmn`、`-Xlog` |
| 高级参数 | `-XX` 开头 | 实验性/诊断性，**不保证兼容** | `-XX:+UseG1GC`、`-XX:MaxGCPauseMillis=200` |

`-XX` 两种语法：**布尔开关** `-XX:+Flag`（开）/ `-XX:-Flag`（关）；**键值** `-XX:Key=value`。`-Xmx4g` 等价于 `-XX:MaxHeapSize=4g`，`-Xms` 等价 `-XX:InitialHeapSize`，`-Xss` 等价 `-XX:ThreadStackSize`。

**查看生效值**（排障第一步，确认参数真的生效了）：

```bash
java -XX:+PrintFlagsFinal -version | grep -Ei 'MaxHeapSize|UseG1GC|MaxRAMPercentage'
# 对运行中进程：jcmd <pid> VM.flags / VM.command_line
```

### 2.2 常用参数速查表

| 区域 | 参数 | 默认/说明 |
| --- | --- | --- |
| 堆 | `-Xms` / `-Xmx` | 初始/最大堆；生产建议相等（2.3） |
| 年轻代 | `-Xmn` / `-XX:NewSize` / `-XX:MaxNewSize` | 固定年轻代大小；**G1 下会关闭暂停自适应**（6.1） |
| 栈 | `-Xss` | 平台相关：Linux/x64 1024KB、Linux/Aarch64 2048KB、macOS/Aarch64 2048KB（JDK 25 man page） |
| 元空间 | `-XX:MetaspaceSize` | 触发元空间 GC 的**初始阈值**（非初始大小），数十 MB 量级、平台相关 |
| 元空间 | `-XX:MaxMetaspaceSize` | 默认**无上限**（受 native 内存约束）；建议设上限防泄漏吃光 RSS |
| 压缩类空间 | `-XX:CompressedClassSpaceSize` | 默认 1GB（开启压缩类指针时） |
| 直接内存 | `-XX:MaxDirectMemorySize` | 不设则等于 `Runtime.maxMemory()`（即 `-Xmx`，见 4.4 源码） |
| Code Cache | `-XX:ReservedCodeCacheSize` | 分层编译默认 240MB（JIT 代码，见 [JIT 编译与优化](jit-compilation-and-optimizations.md)） |
| GC 选择 | `-XX:+UseG1GC` | **JDK 9+ 默认**（JEP 248） |
| GC 选择 | `+UseParallelGC` / `+UseSerialGC` | 吞吐优先 / 小内存单核 |
| GC 选择 | `+UseZGC` | JDK 15 生产可用（JEP 377）；**JDK 23 起分代默认**（JEP 474），JDK 24 移除非分代（JEP 490） |
| GC 选择 | `+UseShenandoahGC` | JDK 15 生产可用（JEP 379）；分代模式 JDK 24 实验（JEP 404）、**JDK 25 转产品**（JEP 521），默认仍单代 |
| GC 选择 | `+UseConcMarkSweepGC` | **JDK 14 已移除**（JEP 363），指定会被忽略并告警、回退默认收集器 |
| 日志 | `-Xlog:gc*:file=gc.log` | JDK 9+ 统一日志（2.6） |
| dump | `-XX:+HeapDumpOnOutOfMemoryError` | OOM 自动留现场（2.4） |
| dump | `-XX:HeapDumpPath=/path` | 默认 cwd 下 `java_pid<pid>.hprof` |
| OOM 行为 | `-XX:+ExitOnOutOfMemoryError` | 首次 OOM 即退出进程（8u92+） |
| OOM 行为 | `-XX:+CrashOnOutOfMemoryError` | 首次 OOM 崩溃并产 hs_err/core（8u92+） |
| 显式 GC | `-XX:+DisableExplicitGC` | 忽略 `System.gc()`（**有坑**，2.5） |
| 显式 GC | `-XX:+ExplicitGCInvokesConcurrent` | `System.gc()` 改触发并发周期而非 Full GC |
| 容器 | `-XX:MaxRAMPercentage=75` | 堆占容器内存百分比（第 7 章） |
| 预触 | `-XX:+AlwaysPreTouch` | 启动时把堆页全部触碰，减少运行期缺页抖动（代价：启动慢） |

### 2.3 为什么 -Xms = -Xmx

**结论**：生产环境把初始堆与最大堆设成相等，**避免运行期堆扩缩容带来的抖动与不可预测**。

**机制**：堆在 `-Xms` 与 `-Xmx` 之间按 `MinHeapFreeRatio`（默认 40）/`MaxHeapFreeRatio`（默认 70）自适应扩缩。扩容要 commit 新内存、可能触发额外 GC；缩容要 uncommit。**G1 只在 Remark 和 Full GC 暂停时调整堆大小**（JDK 25 GC 调优指南），扩容可发生在任意暂停——这意味着堆大小变化与 GC 暂停耦合，难以预测。设成相等后堆容量恒定，GC 行为更可复现，也便于容量规划。

**边界/代价**：① 启动即 commit 全部堆（配合 `AlwaysPreTouch` 会真正触碰物理页），**启动更慢、初始 RSS 更高**——Serverless 冷启动场景反而要权衡（7.5）；② 容器里若用 `MaxRAMPercentage`，设 `-Xms=-Xmx` 会**覆盖百分比**（百分比仅在未显式设堆时生效）；③ 小内存/多实例密集部署时，恒定大堆可能浪费 footprint。

### 2.4 OOM 行为三件套与它们的边界

```bash
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/data/dumps/   # 留现场
-XX:+ExitOnOutOfMemoryError                                    # fail-fast，让编排重启
```

| 参数 | 行为 | 适用 |
| --- | --- | --- |
| `HeapDumpOnOutOfMemoryError` | OOM 时自动写 hprof | **几乎所有生产服务都该开**，事后分析的唯一现场 |
| `ExitOnOutOfMemoryError` | 首次 OOM 即 `exit`（8u92+，JDK-8138745） | 容器/有编排：进程死了 K8s 会拉起，好过带病运行 |
| `CrashOnOutOfMemoryError` | 首次 OOM 崩溃，产 hs_err + core（8u92+） | 需要 native 现场（core）时；core 很大，慎用 |
| `OnOutOfMemoryError="cmd"` | OOM 时执行 shell（旧参数） |  legacy 逃生门，如 `kill -9 %p`；不如上面两个干净 |

**两个高频边界（高级考点）**：

1. **`HeapDumpOnOutOfMemoryError` 只对「Java 堆耗尽」类 OOM 生效**（JDK 25 java man page 明确）：`unable to create native thread`、`Direct buffer memory` 等**不会**触发堆 dump——因为它们不是堆满了。堆外问题要靠 NMT/RSS（第 7 章）。
2. **`Exit/CrashOnOutOfMemoryError` 对「创建 native 线程失败」的 OOM 不生效**（JDK-8155004，Won't Fix，影响所有版本）：线程创建失败走的是另一条路径，进程不会因此退出。所以「开了 ExitOnOOM 就万事大吉」是错的。

**容器 fail-fast 哲学**：OOM 后 JVM 状态已不可信（可能半死锁、缓存不一致），**让它快速死掉、由编排重启**比苟活更安全。但前提是 dump 已留（先 `HeapDumpOnOOM` 再 `ExitOnOOM`），否则重启即丢现场。

### 2.5 System.gc() 该不该禁：DisableExplicitGC 的风险

**结论**：`-XX:+DisableExplicitGC` 把 `System.gc()` 变成空操作，**看似避免 Full GC，实则可能引发堆外 OOM 与 RMI 泄漏**，不要无脑开。

`System.gc()` 默认触发一次 **Full GC**（STW、整堆）。两个正当依赖它的场景：

| 依赖方 | 机制 | 禁掉的后果 |
| --- | --- | --- |
| 直接内存回收 | `ByteBuffer.allocateDirect` 不足时，`java.nio.Bits.reserveMemory` **主动调 `System.gc()`** 触发 Reference 处理、回收不可达 DirectByteBuffer 的堆外内存（源码见 4.4） | `System.gc()` 变空操作 → 堆外内存回收不及时 → 更早抛 `Direct buffer memory` OOM |
| RMI DGC | 分布式 GC 周期性调 `System.gc()` 回收远程引用（间隔由 `sun.rmi.dgc.client.gcInterval`/`server.gcInterval` 控制，旧版官方调优指南记载默认约每分钟一次，可调至 `Long.MAX_VALUE` 实质关闭） | 远程对象引用得不到清理 → 泄漏 |

**更优解**：`-XX:+ExplicitGCInvokesConcurrent`——让 `System.gc()` 触发**并发周期**而非 STW Full GC（G1/CMS 支持；ZGC/Shenandoah 本就并发）。既保留回收语义，又避免长暂停。

**追问：那到底禁不禁？** 多数现代在线服务（不用 RMI、直接内存有 Netty 池化管理）可以禁，但**要先确认没有上面两个依赖**；拿不准就用 `ExplicitGCInvokesConcurrent` 折中，而不是 `DisableExplicitGC` 一刀切。

### 2.6 JDK 9+ -Xlog 与 JDK 8 旧参数对照

**结论**：JDK 9（JEP 271）把 GC 日志并入统一日志框架 `-Xlog`，旧 `PrintGC*` 参数被替代。语法：`-Xlog:what:output:decorators:output-options`。

```bash
# JDK 9+ 推荐：gc 所有 tag、info 级、写文件、带时间/运行时长/级别/tag 装饰、滚动
-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m
```

| JDK 8 旧参数 | JDK 9+ 等价 |
| --- | --- |
| `-XX:+PrintGC` | `-Xlog:gc` |
| `-XX:+PrintGCDetails` | `-Xlog:gc*` |
| `-XX:+PrintGCDateStamps` | 装饰器 `time` |
| `-XX:+PrintGCTimeStamps` | 装饰器 `uptime` |
| `-Xloggc:gc.log` | `:file=gc.log` |
| `-XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=20m` | `:filecount=5,filesize=20m` |
| `-XX:+PrintGCApplicationStoppedTime` | `-Xlog:safepoint` |
| `-XX:+PrintAdaptiveSizePolicy` | `-Xlog:gc+ergo` |

**边界**：① 旧参数在 JDK 9+ 多被标记 deprecated/obsolete，**JDK 25 上部分已不可用**，迁移时直接换 `-Xlog`；② `gc*` 是「gc 及所有子 tag（gc+heap、gc+phases…）」，`gc` 单独只有每次 GC 一行摘要；③ 运行期可用 `jcmd <pid> VM.log output=... what=gc*=debug` 动态开关，无需重启（工具细节见 [性能工具与排查](performance-tools-and-troubleshooting.md)）。

---

## 3. GC 日志解读（核心）

### 3.1 一段 G1 Young GC 日志逐字段

下面是 JDK 25 格式（`-Xlog:gc*:file=gc.log:time,uptime,level,tags`，堆 4096M、region 2MB）的一次年轻代回收：

```text
[2026-11-30T19:00:01.120+0800][12.345s][info][gc,start    ] GC(42) Pause Young (Normal) (G1 Evacuation Pause)
[2026-11-30T19:00:01.120+0800][12.345s][info][gc,task     ] GC(42) Using 8 workers of 8 for evacuation
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,phases   ] GC(42)   Pre Evacuate Collection Set: 0.3ms
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,phases   ] GC(42)   Merge Heap Roots: 0.4ms
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,phases   ] GC(42)   Evacuate Collection Set: 10.2ms
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,phases   ] GC(42)   Post Evacuate Collection Set: 1.1ms
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,phases   ] GC(42)   Other: 0.2ms
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,heap     ] GC(42) Eden regions: 152->0(144)
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,heap     ] GC(42) Survivor regions: 12->20(20)
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,heap     ] GC(42) Old regions: 96->104
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,heap     ] GC(42) Humongous regions: 4->4
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,metaspace] GC(42) Metaspace: 51200K(52224K)->51200K(52224K) NonClass: 46080K(46592K)->46080K(46592K) Class: 5120K(5632K)->5120K(5632K)
[2026-11-30T19:00:01.132+0800][12.357s][info][gc          ] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 528M->256M(4096M) 12.234ms
[2026-11-30T19:00:01.132+0800][12.357s][info][gc,cpu      ] GC(42) User=0.09s Sys=0.01s Real=0.01s
```

| 字段 | 含义 |
| --- | --- |
| `[2026-...+0800]` | 墙钟时间（装饰器 `time`），与业务日志/监控对齐用 |
| `[12.345s]` | JVM 启动后运行时长（装饰器 `uptime`），算吞吐用 |
| `[info]` | 日志级别（装饰器 `level`） |
| `[gc,start]`/`[gc,heap]`… | tag（装饰器 `tags`）：start=开始、heap=分区变化、phases=阶段耗时、cpu=CPU 时间 |
| `GC(42)` | **GC id**，同一次 GC 的所有行共享，用于聚合 |
| `Pause Young (Normal)` | 年轻代暂停，Normal=普通年轻代回收（还有 Prepare Mixed/Mixed/Concurrent Start） |
| `(G1 Evacuation Pause)` | **GC cause**：疏散暂停（3.3） |
| `Using 8 workers of 8` | 并行 GC 工作线程数（`ParallelGCThreads`） |
| `Eden regions: 152->0(144)` | Eden：回收前 152 个 region → 回收后 0 → **下次目标 144**（G1 自适应调整年轻代） |
| `Survivor regions: 12->20(20)` | Survivor：12→20，目标 20 |
| `Old regions: 96->104` | 老年代：96→104（**晋升了 8 个 region**，存活对象从年轻代搬来） |
| `Humongous regions: 4->4` | 大对象区（≥region 50% 的对象，直接进老年代） |
| `528M->256M(4096M)` | **整堆**使用：回收前 528M→后 256M，总容量 4096M |
| `12.234ms` | 本次 STW 总耗时 |
| `User/Sys/Real` | GC 消耗的用户态/内核态/墙钟时间；**Real 远小于 User 说明多线程并行**；Sys 高警惕 swap/缺页 |

**读法**：先看摘要行 `528M->256M(4096M) 12.234ms`——回收掉 272M、暂停 12ms，健康。再看 `Old regions 96->104` 判断晋升量；`Eden 152->0(144)` 说明 G1 把下次 Eden 目标缩到 144（在朝暂停目标自适应）。region 2MB × (152+12+96+4)=528M，与摘要一致——**学会用 region 数反推内存，是核对日志的硬功夫**。

### 3.2 Mixed GC、并发周期与 Full GC

```text
# 并发标记周期（Concurrent Mark Cycle）：并发标记本身只有 Remark/Cleanup 两次 STW；开头的 Concurrent Start 是一次年轻代 STW（计入 YGC）
[...][info][gc] GC(57) Concurrent Mark Cycle
[...][info][gc] GC(57) Concurrent Scan Root Regions 2.345ms
[...][info][gc] GC(57) Concurrent Mark From Roots 45.678ms
[...][info][gc] GC(57) Pause Remark 300M->300M(4096M) 8.901ms        ← STW
[...][info][gc] GC(57) Concurrent Rebuild Remembered Sets 12.345ms
[...][info][gc] GC(57) Pause Cleanup 300M->300M(4096M) 0.456ms       ← STW
[...][info][gc] GC(57) Concurrent Mark Cycle 72.345ms

# 混合回收：年轻代 + 部分老年代 region 一起疏散
[...][info][gc] GC(58) Pause Young (Prepare Mixed) (G1 Evacuation Pause) 620M->340M(4096M) 18.456ms
[...][info][gc] GC(59) Pause Young (Mixed) (G1 Evacuation Pause) 340M->280M(4096M) 22.789ms

# Full GC：并行整堆压缩（JDK 10 / JEP 307 起），G1 的兜底，出现即异常
[...][info][gc] GC(60) Pause Full (G1 Compaction Pause) 3800M->1200M(4096M) 2345.678ms
```

**关键判断**：
- **G1 里任何 `Pause Full` 都是坏信号**——说明并发回收/混合回收没跟上，退化成整堆压缩（秒级暂停）。正常 G1 应该只有 Young/Mixed + 短暂 Remark/Cleanup。
- `Pause Young (Concurrent Start)` 表示这次年轻代回收**顺带启动了并发标记**（老年代占用达到 IHOP）。
- Full GC 的 cause 区分根因：`G1 Compaction Pause`（疏散失败/分配担保不足）、`System.gc()`（显式调用）、`G1 Humongous Allocation`（大对象）、`Metadata GC Threshold`（元空间）。
- 并发周期机制（SATB、Remembered Set、IHOP 自适应）见 [G1 收集器](g1-collector.md)，本篇只讲日志。

### 3.3 GC cause 清单表

cause 是「这次 GC 为什么发生」，是定位的第一线索：

| cause | 触发原因 | 常见收集器 | 指向 |
| --- | --- | --- | --- |
| `Allocation Failure` | 年轻代分配失败（Eden 满） | Serial/Parallel young | 正常年轻代回收；过频看分配速率 |
| `G1 Evacuation Pause` | G1 疏散暂停（young/mixed 统称） | G1 | 正常 |
| `G1 Humongous Allocation` | 大对象（≥region 50%）分配 | G1 | 大对象过多，调 region 大小或改代码（6.3） |
| `Allocation Stall` | G1 分配时找不到空闲 region，应用线程被迫等待 GC 腾空间 | G1 | 常与 Full GC 相邻；看分配速率与 IHOP（[G1 收集器](g1-collector.md)） |
| `G1 Preventive Collection` | 预防性收集（旧版 G1，已移除） | G1（旧） | 历史日志才见 |
| `Metadata GC Threshold` | 元空间达阈值，触发类卸载 | 所有 | 类加载多/元空间小（4.3） |
| `Last ditch collection` | 元空间「最后努力」，Threshold 后仍失败 | 所有 | 元空间即将 OOM |
| `System.gc()` | 显式调用 | 所有 | 查代码/RMI/直接内存（2.5） |
| `Ergonomics` | 自适应策略调整堆 | Parallel | 扩缩容触发 |
| `GCLocker Initiated GC` | JNI critical 区退出后补做 GC | 所有 | JNI 频繁，GC 被推迟后补偿 |
| `Heap Dump Initiated GC` | `jmap -dump:live` / `jcmd GC.heap_dump` | 所有 | **你自己触发的 Full GC**（5.1） |
| `Heap Inspection Initiated GC` | `jmap -histo:live` | 所有 | 同上 |
| `concurrent mode failure` | CMS 并发回收跟不上分配 | CMS（JDK 8） | 退化为 Serial Old Full GC（6.5） |
| `promotion failed` | CMS 晋升担保失败 | CMS（JDK 8） | 老年代碎片/空间不足 |
| `To-space exhausted` / `Evacuation Failure` | G1 疏散时目标空间不足 | G1 | 分配担保不足（6.4） |

**版本注**：G1 疏散失败的日志措辞随版本变化——JDK 8/11 时代显示 `To-space exhausted`；**JDK 25 官方示例为 `(Evacuation Failure: Allocation/Pinned)`**，reason 为 `Allocation`（分配）与/或 `Pinned`（region 被 pin 住，JDK 22+ G1 region pinning）。具体切换版本未逐一核验，读日志时两种措辞都要认识。

### 3.4 吞吐计算

**结论**：吞吐 = `1 - GC总时间 / 应用运行总时间`。GC 日志/jstat 都能算。

```text
例：jstat 显示 GCT = 1.335s，进程 uptime = 300s
吞吐 = 1 - 1.335 / 300 = 99.55%
```

| 吞吐 | 评价 |
| --- | --- |
| > 99% | 健康，GC 不是瓶颈 |
| 95%~99% | 可接受，关注暂停分布 |
| < 95% | GC 开销显著，值得调优 |
| < 90% | 严重，多半泄漏或堆太小 |

**边界**：① 吞吐是**平均值**，掩盖尾延迟——99% 吞吐也可能有秒级 Full GC 砸中 P99，必须同时看暂停分布；② 并发收集器（ZGC/Shenandoah）的并发阶段不算 STW，但**占 CPU**，吞吐口径要分清「STW 时间」与「GC 总 CPU 时间」；③ 用 uptime 做分母时，启动期 GC 密集会拉低早期吞吐，看稳态窗口。

### 3.5 jstat -gcutil 解读与采样

```bash
jstat -gcutil 12345 1000 5      # 每 1000ms 采样一次，共 5 次
```

```text
  S0     S1     E      O      M     CCS    YGC     YGCT    FGC    FGCT    CGC    CGCT     GCT
  0.00  98.44  63.21  45.67  95.12  92.33    120    1.234     0    0.000     6    0.089    1.323
  0.00  98.44  78.90  45.67  95.12  92.33    120    1.234     0    0.000     6    0.089    1.323
  0.00  98.44  94.55  45.67  95.12  92.33    120    1.234     0    0.000     6    0.089    1.323
 91.03   0.00   2.18  46.02  95.14  92.35    121    1.246     0    0.000     6    0.089    1.335
 91.03   0.00  17.80  46.02  95.14  92.35    121    1.246     0    0.000     6    0.089    1.335
```

| 列 | 含义 | 怎么用 |
| --- | --- | --- |
| `S0`/`S1` | 两个 Survivor 使用率（%） | 一次 YGC 后 S0/S1 互换（0↔91），正常 |
| `E` | Eden 使用率（%） | **看增速**：每秒涨多少 → 分配速率（6.1） |
| `O` | 老年代使用率（%） | 持续涨且 GC 后不降 → 泄漏（6.2） |
| `M`/`CCS` | 元空间/压缩类空间使用率（%） | 接近 100% 警惕 Metaspace OOM |
| `YGC`/`YGCT` | 年轻代 GC 次数/累计秒 | 频率 = ΔYGC/Δt；平均暂停 = ΔYGCT/ΔYGC |
| `FGC`/`FGCT` | **Full GC** 次数/累计秒 | G1 下 FGC>0 即异常 |
| `CGC`/`CGCT` | **并发 GC 的 STW 阶段**次数/累计秒 | 见下 |
| `GCT` | GC 总秒 = YGCT+FGCT+CGCT | 算吞吐 |

**CGC/CGCT 是高频误解点**：这两列 **JDK 11 才加入**（JDK-8196862），统计的是**并发收集器里 STW 阶段的次数与时间**，不是「并发周期数」：
- G1：每个并发周期有 **Remark + Cleanup 两次 STW**，所以 `CGC ≈ 2 × 并发周期数`（上例 CGC=6 → 3 个周期）；
- CMS：Initial Mark + Final Remark；ZGC：Mark Start/Mark End/Relocate Start 三次；
- **Parallel/Serial 没有并发阶段，这两列显示 `-`**。

**版本注**：JDK 25 的 jstat man page 仍只列 11 列（未更新 CGC/CGCT 文档），但实际 JDK 11+ 输出含这两列——**以实际输出为准**。man page 同时警告「不要写脚本解析 jstat 输出，格式可能随版本变化」，长期监控请用 GC 日志或 JMX/Micrometer，而非 parse jstat。

**采样脚本**：

```bash
# 带时间戳落盘，事后对齐业务抖动
jstat -gcutil -t 12345 1000 > /data/gcutil.log &
# 每 10 行重复表头，采 60 次
jstat -gcutil -h10 12345 1000 60
# 看年轻代细节（TT=当前晋升阈值, MTT=最大阈值, EU=Eden 已用 KB）
jstat -gcnew 12345 1000
# 看最近一次/当前 GC cause
jstat -gccause 12345 1000
```

### 3.6 日志分析工具

手工读日志适合定位单次问题；长期/大日志用工具：**GCeasy**（gceasy.io，上传 gc.log 在线出吞吐/暂停/分配速率报告）、**GCViewer**（本地开源，可视化暂停与堆变化）。一句话即可，工具原理与全景见 [性能工具与排查](performance-tools-and-troubleshooting.md)。

---

## 4. OOM 分类全表（核心）

### 4.0 总表：先看 detail message

`java.lang.OutOfMemoryError` 后面的**细节消息**直接指出哪块内存耗尽——**读消息再动手，`-Xmx` 只治堆，治不了元空间/线程/堆外**。

| detail message | 耗尽区域 | 第一手排查 | 修复方向 |
| --- | --- | --- | --- |
| `Java heap space` | Java 堆 | dump + MAT（第 5 章） | 修泄漏 / 加堆 |
| `GC overhead limit exceeded` | Java 堆（GC 空转） | GC 日志 + dump | 修泄漏 / 加堆（4.2） |
| `Metaspace` | 类元数据（native） | `jcmd VM.classloader_stats`、类加载日志 | 修类加载器泄漏 / 设上限（4.3） |
| `Compressed class space` | 压缩类空间 | 同上 | 调 `CompressedClassSpaceSize` |
| `Direct buffer memory`（JDK 8/11）/ `Cannot reserve ... direct buffer memory`（JDK 17+） | 直接内存（native） | NMT、Netty 泄漏检测 | 释放 ByteBuf / 调 `MaxDirectMemorySize`（4.4） |
| `unable to create new native thread`（JDK 8）/ `unable to create native thread: possibly out of memory or process/resource limits reached`（JDK 9+） | OS 线程 | `ulimit -u`、线程数、pids.max | 修线程泄漏 / 调限制 / 虚拟线程（4.5） |
| `Requested array size exceeds VM limit` | 数组长度上限 | 查代码数组长度 | 改算法分片（4.6） |
| `Out of swap space?` | native 堆（malloc 失败） | NMT、RSS、hs_err | 查堆外泄漏 / 加内存（4.7） |
| `Kill process or sacrifice child` | **OS OOM killer**（非 JVM OOM） | `dmesg`、cgroup memory.events | 容器 limit / 内存核算（4.8） |

> 注：表中最后一行 `Kill process or sacrifice child` 是内核 OOM killer 的日志，**不是 `java.lang.OutOfMemoryError`**（详见 4.8）；其余 8 行才是 JVM 抛出的 OOM，即「8 类 JVM OOM + 1 类内核 OOMKilled」。

### 4.1 Java heap space：泄漏 vs 容量不足

**典型原因**：① 内存泄漏（对象被无意持有，GC 回收不掉）；② 堆真不够（存活集 > 堆）；③ 一次性加载过多数据（大结果集、大文件）；④ finalizer 堆积。

**区分泄漏与容量不足（关键）**：

| 判据 | 泄漏 | 容量不足 |
| --- | --- | --- |
| Full GC 后老年代 | **仍高、且随时间单调上涨** | 回落到稳定基线 |
| 流量不变时堆曲线 | 持续爬升不回落 | 稳定锯齿 |
| dump 对比（间隔一段时间两次） | 某类对象实例数/Retained 持续增长 | 基本稳定 |

**第一手命令**：`jstat -gcutil` 看 O 列趋势 → `-XX:+HeapDumpOnOutOfMemoryError` 留现场 → MAT 找支配者（第 5 章）。
**修复**：泄漏修代码（5.4 模式清单）；容量不足加 `-Xmx` 或减存活集（缓存淘汰、分页）。**追问：为什么加堆只是推迟泄漏？** 泄漏速率不变，堆越大只是越晚满，根因还在。

### 4.2 GC overhead limit exceeded：GC 空转保护

**结论**：JVM 的「快死保护」——**连续 5 次 GC，每次回收后应用花 >98% 时间做 GC、却只回收 <2% 堆**，就抛此 OOM，避免进程在「几乎不前进」的状态空转烧 CPU（JDK 25 官方 troubleshooting 指南）。

```bash
-XX:-UseGCOverheadLimit   # 可关闭，但不建议：关掉只是把「快死」变「慢死」，最终仍 Java heap space
```

**高级边界（多数资料的错误点）**：这个检查实现挂在 `AdaptiveSizePolicy` 上——**Serial / Parallel / CMS 走这条路径**（Parallel 默认开启）；**G1 因不实例化 `AdaptiveSizePolicy`，`UseGCOverheadLimit` 长期是 no-op**——同样堆耗尽，G1 表现为**反复 Full GC「慢死」、最终抛 `Java heap space`**，而不是 overhead limit。补上 G1 支持的是 **JDK-8212084**（Fix Version **JDK 26**；回移 **25.0.3 / 21.0.12**，另有 Oracle 专属 17.0.19 / 11.0.33）。**ZGC / Shenandoah 不实现**此检查。

**实践**：在 JDK 25 基线（**25.0.0 及更早、未回移该补丁的版本**）用 G1 时，**别指望 overhead limit 报警**，要监控 Full GC 频率与 GC 时间占比。根因仍是泄漏或堆太小，修法同 4.1。

### 4.3 Metaspace：动态类生成泄漏

**典型原因**：类元数据放在 native 的 Metaspace（JDK 8+ 取代 PermGen）。泄漏几乎都来自**动态生成类 + 类加载器无法卸载**：CGLIB/ByteBuddy 代理无缓存、Groovy/脚本引擎每次编译新类、反射 inflation 生成 `GeneratedMethodAccessor`、JSP 热编译、OSGi/热部署 ClassLoader 泄漏。类卸载的条件苛刻（加载器不可达 + 类无实例 + Class 对象不可达），详见 [类加载与链接](class-loading-and-linking.md)。

**第一手命令**：

```bash
jcmd 12345 VM.metaspace                # 元空间各分区（Non-Class/Class/压缩类）用量与容量
jcmd 12345 VM.classloader_stats        # 各加载器加载的类数/占元空间
jcmd 12345 VM.classloaders             # 类加载器层级（新版本提供）
jstat -gcutil 12345 1000               # M/CCS 列持续涨
-Xlog:class+load=info:file=class.log   # 看谁在不停加载新类
# GC.class_stats 为旧版诊断命令（需 -XX:+UnlockDiagnosticVMOptions），JDK 25 未必可用，以 jcmd <pid> help 为准
```

**修复**：缓存动态生成的类/代理（别每次 new Enhancer）；设 `-XX:MaxMetaspaceSize` 上限**让泄漏早暴露**而非吃光 RSS；修热部署加载器泄漏。内存区域划分见 [内存区域与对象布局](memory-areas-and-object-layout.md)。

### 4.4 Direct buffer memory：堆外内存

**典型原因**：`ByteBuffer.allocateDirect` 分配的堆外内存超限；Netty `PooledByteBufAllocator` 的 `ByteBuf` 未 `release()`（引用计数泄漏）。

**机制与源码（JDK 25）**：上限由 `-XX:MaxDirectMemorySize` 控制，**不设则等于 `Runtime.maxMemory()`（即 -Xmx）**——`jdk.internal.misc.VM#saveProperties` 里 `sun.nio.MaxDirectMemorySize` 为空/-1 时 `directMemory = Runtime.getRuntime().maxMemory()`。分配不足时 `java.nio.Bits#reserveMemory` 的处理：

```java
// java.nio.Bits#reserveMemory（JDK 25，简化）
if (tryReserveMemory(size, cap)) return;          // 乐观尝试
...
System.gc();                                       // 触发 Reference 处理，回收不可达 DirectByteBuffer
// 指数退避重试：sleep 1,2,4,...,256ms（MAX_SLEEPS=9，约 511ms）
...
throw new OutOfMemoryError("Cannot reserve " + size
    + " bytes of direct buffer memory (allocated: " + RESERVED_MEMORY.get()
    + ", limit: " + MAX_MEMORY + ")");
```

**两个版本要点**：① 消息随版本变——**JDK 8/11 是简短的 `Direct buffer memory`；JDK 17+ 已是 `Cannot reserve X bytes of direct buffer memory (allocated: Y, limit: Z)`**（切换点在 12~17 之间，至少 17 生效），读日志两种都要认识；② 这里**主动调 `System.gc()`**，正是 2.5 说的「DisableExplicitGC 会害了直接内存回收」的源码依据。

**第一手命令/修复**：

```bash
# 启动参数：打开 NMT（summary 或 detail）
-XX:NativeMemoryTracking=summary
# 运行期查看（按类别看 committed，重点 Internal/Other 段）
jcmd 12345 VM.native_memory summary
# Netty 泄漏检测：DISABLED/SIMPLE(默认)/ADVANCED/PARANOID
-Dio.netty.leakDetection.level=paranoid
```

修代码：`ByteBuf` 用 `try/finally` 或 `ReferenceCountUtil.release()`；池化 allocator 监控 `usedDirectMemory`；设 `MaxDirectMemorySize` 上限。堆外核算见第 7 章与 [性能工具与排查](performance-tools-and-troubleshooting.md)。

### 4.5 unable to create native thread：线程数超限

**典型原因**：线程泄漏（无界创建）、线程池配置错误（每任务新建线程）、OS/容器限制太低。每个平台线程要 native 栈（Linux/x64 默认 1MB），几千线程就吃几 GB RSS。

**第一手命令**：

```bash
jstack 12345 | grep 'java.lang.Thread.State' | wc -l   # 线程总数
cat /proc/12345/status | grep Threads                  # 同上
ulimit -u                                              # 用户最大进程/线程数（RLIMIT_NPROC）
cat /proc/sys/kernel/threads-max                       # 系统级线程上限
cat /sys/fs/cgroup/pids.max                            # 容器 pids 限制（cgroup v2）
```

JVM 日志会先告警：`Failed to start thread ... pthread_create failed (EAGAIN)`，再抛 OOM。

**修复**：修线程泄漏（用有界线程池，见 [线程池原理与工程实践](../concurrency/thread-pool.md)）；调 `ulimit -u`/`pids.max`/`threads-max`；**JDK 21+ 用虚拟线程**承载海量阻塞任务（平台线程数不再随任务线性增长，见 [虚拟线程与结构化并发](../concurrency/virtual-threads.md)）。**边界**：调小 `-Xss` 能省每线程栈内存，但线程数上限往往先卡在 `ulimit -u`/`pids.max` 而非内存——别只盯栈大小。线程分析 SOP 见 [性能工具与排查](performance-tools-and-troubleshooting.md)。

### 4.6 Requested array size exceeds VM limit

**典型原因**：申请的数组长度超过 JVM 上限，**与堆还剩多少无关**。常误传为「> Integer.MAX_VALUE-2」，**准确说法**：HotSpot 上限是 `arrayOopDesc::max_array_length` = `align_down(max_jint - 数组头字数, MinObjAlignment)`（`src/hotspot/share/oops/arrayOop.hpp`）——即 `Integer.MAX_VALUE` 减去数组头占的 word 数再向下对齐；「-2」只是 2-word 头（压缩指针下常见）的典型值，**不是普适常量**，且大元素类型在 32 位平台还受 size_t 换算约束。

**第一手排查**：查代码里 `new byte[n]`/`toArray`/`StringBuilder` 扩容的 n 来源（常是 `Integer.MAX_VALUE` 或溢出负数）。
**修复**：分片/流式处理，别一次性申请超大数组；检查长度计算溢出。

### 4.7 Out of swap space? / Compressed class space

- **`Out of swap space?`**（完整形如 `request size bytes for reason. Out of swap space?`）：**native 堆 malloc 失败**，JVM 产 hs_err 致命日志。不是 Java 堆，是进程 native 内存耗尽（堆外泄漏、线程栈、元空间、glibc arena、系统内存/swap 不足）。排查：NMT + RSS + `dmesg` + hs_err；修复：查堆外泄漏、加内存/swap。native 内存与分页机制见 [虚拟内存与分页](../../../operating-system/virtual-memory-and-paging.md)。
- **`Compressed class space`**：开启压缩类指针时，类元数据的压缩类空间超 `CompressedClassSpaceSize`（默认 1GB）。本质是 Metaspace 的子区，排查同 4.3。

### 4.8 Kill process or sacrifice child：这不是 JVM OOM

**结论（高频混淆）**：`Kill process or sacrifice child` 是 **Linux 内核 OOM killer 的日志**，**不是 `java.lang.OutOfMemoryError`**。进程被 SIGKILL（容器里退出码 **137** = 128+9），JVM 根本没机会抛异常或写 dump。

```bash
dmesg -T | grep -iE 'out of memory|killed process|oom'
cat /sys/fs/cgroup/memory.events        # oom / oom_kill 计数（cgroup v2）
kubectl describe pod ...                # Reason: OOMKilled, Exit Code: 137
```

**与 JVM OOM 的本质区别**：JVM OOM 是「某块受管内存到上限」（堆/元空间/直接内存），进程可能还活着；OOMKilled 是「**进程总 RSS 超过 cgroup limit**」，内核直接杀——**堆没满也会被杀**（堆外/元空间/线程栈/native 都算 RSS）。这正是第 7 章容器内存的核心。内核 OOM 选择机制（oom_score）见 [虚拟内存与分页](../../../operating-system/virtual-memory-and-paging.md) 与 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 3.6。

---

## 5. 堆 dump 与 MAT 分析（核心）

### 5.1 获取 dump：三种方式与代价

| 方式 | 命令 | 代价/边界 |
| --- | --- | --- |
| OOM 自动（**首选**） | `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/data/dumps/` | 零侵入留现场；**仅堆耗尽类 OOM 触发**（2.4） |
| jcmd（在线） | `jcmd 12345 GC.heap_dump /data/heap.hprof` | **默认先 Full GC 只导存活对象**；加 `-all` 导全部、不触发 GC |
| jmap（在线） | `jmap -dump:live,format=b,file=heap.hprof 12345` | **`live` 触发 Full GC**（STW，堆越大越久）；去掉 `live` 导全部 |

**生产慎用 `live`**：`jmap -dump:live` / `jcmd GC.heap_dump`（不带 -all）会先做一次 Full GC（日志 cause = `Heap Dump Initiated GC`），大堆可能暂停数秒——**等于人为制造一次故障**。优先用 OOM 自动 dump；必须在线导时，评估暂停影响、避开高峰，或导全量（不 live）事后在 MAT 里过滤。dump 文件 ≈ 堆使用量大小，注意磁盘空间与敏感数据（dump 含对象内容，可能泄露密码/密钥）。

### 5.2 MAT 核心概念

MAT（Eclipse Memory Analyzer）分析 hprof 的五个核心概念：

| 概念 | 定义 | 用途 |
| --- | --- | --- |
| **Shallow Heap** | 对象**自身**占的内存（不含引用的对象） | 看单个对象大小 |
| **Retained Heap** | 对象被回收后**能连带释放**的总内存（其支配集 shallow 之和） | **找泄漏的关键指标**——Retained 大才是真「占地方」 |
| **Dominator Tree（支配树）** | 按支配关系组织：A 支配 B = 到 B 的所有路径都经过 A | 一眼看出「谁持有最多内存」，根节点 Retained 最大 |
| **Path to GC Roots** | 某对象到 GC Root 的引用链 | 定位「为什么没被回收」；**排除弱/软引用**（exclude weak/soft）才看真正的强引用持有者 |
| **Leak Suspects** | 自动报告：按 Retained 占比给出可疑泄漏点 | 打开 dump 的第一站 |
| **Histogram** | 按类统计实例数/shallow/retained | 看哪类对象异常多（如百万个 `byte[]`） |

**Shallow vs Retained 是必考**：一个 `HashMap` 自身 shallow 可能几十字节，但它持有百万元素 → retained 几百 MB。**泄漏看 Retained，不是 Shallow**。

### 5.3 实战流程

```mermaid
flowchart TD
    A["打开 hprof<br/>（MAT 解析，大堆需调 MAT 自身 -Xmx）"] --> B["Leak Suspects 报告<br/>看最大可疑点"]
    B --> C["Dominator Tree<br/>按 Retained Heap 排序找大对象"]
    C --> D["Histogram 按类核对<br/>哪类实例异常多"]
    D --> E["Path to GC Roots<br/>（exclude weak/soft）找强引用持有者"]
    E --> F["定位代码：谁在持有？<br/>static 集合？ThreadLocal？缓存？"]
    F --> G["修复 + 回归压测验证<br/>对比修复前后 dump 的 Retained"]
```

**技巧**：① 两次 dump（间隔一段时间）对比 Histogram 增量，增长最快的类就是泄漏嫌疑；② `List objects → with incoming references` 看谁引用它；③ 大 `byte[]`/`char[]` 常是缓存/字符串/序列化缓冲，顺着支配树找持有者。

### 5.4 常见泄漏模式清单

| 模式 | 机制 | 修复 |
| --- | --- | --- |
| static 集合只增不减 | 静态字段是 GC Root，往里放对象永不释放 | 改用有界缓存/定期清理 |
| 缓存无淘汰 | HashMap 当缓存，无上限无过期 | Caffeine/Guava 带 maximumSize + expire |
| **ThreadLocal 未 remove** | 线程池线程复用，ThreadLocalMap 的 value 随线程长存 | `try/finally` remove（见 [ThreadLocal 与上下文传递](../concurrency/threadlocal.md)） |
| 监听器/回调未注销 | 注册到长生命周期对象后不反注册 | 注销 / 弱引用 |
| ClassLoader 泄漏 | 热部署/动态类，旧加载器被线程/静态字段持有无法卸载 | 修持有链（4.3，[类加载与链接](class-loading-and-linking.md)） |
| 资源未关闭 | 连接/流/ByteBuf 异常分支漏关 | try-with-resources / finally release |
| 内部类持有外部类 | 非静态内部类/匿名类隐式持外部引用 | 改静态内部类 + 弱引用 |

---

## 6. 六个典型调优案例

每个按「现象 → 定位 → 根因 → 调整 → 验证」。

### 6.1 频繁 Young GC

- **现象**：YGC 每秒多次，单次暂停不长但累计 GC 时间占比高，吞吐下降。
- **定位**：`jstat -gcutil` 看 **E 列增速**（分配速率）与 YGC 频率；`jstat -gcnew` 看 EC（Eden 容量）。GC 日志 `Eden regions` 目标值是否被压得很小。
- **根因**：① 分配速率过高（每请求 new 大量临时对象、自动装箱、字符串拼接、大 JSON 序列化）；② Eden 太小（堆小，或 G1 为凑暂停目标把年轻代压小）。
- **调整**：**先优化代码**（复用对象、StringBuilder、避免装箱、批量分页）降分配速率；再考虑加堆 / 调 `-XX:G1NewSizePercent`（默认 5）抬高年轻代下限。**边界**：G1 用 `-Xmn`/`NewSize` 固定年轻代会**关闭暂停时间自适应**（JDK 25 调优指南明确），慎用；优先调 `MaxGCPauseMillis` 让 G1 自己权衡。
- **验证**：同压测下 YGC 频率下降、吞吐回升、P99 不恶化。

### 6.2 Full GC 频繁，回收后老年代仍高 → 泄漏

- **现象**：FGC 频繁，每次 Full GC 后 O 列仍 80%+ 且逐次爬升，最终 OOM。
- **定位**：`jstat` 看 O 趋势 → dump（5.1）→ MAT Dominator Tree + Path to GC Roots（5.3）。
- **根因**：内存泄漏（5.4 模式），对象被强引用持有回收不掉。
- **调整**：**修代码**，不是加堆。加堆只推迟 OOM（4.1）。
- **验证**：修复后 Full GC 后老年代回落到稳定基线，长时间运行堆曲线平稳。

### 6.3 Full GC 频繁，但回收后老年代很低 → 晋升/元空间/humongous

- **现象**：Full GC 后 O 列很低（说明不是泄漏），但 Full GC 仍频繁。
- **定位**：看 Full GC 的 **cause**（3.3）：`Metadata GC Threshold`？`G1 Humongous Allocation`？还是年轻代晋升过快？`jstat -gcnew` 看 TT/MTT 与 Survivor。
- **根因与调整**：
  - **晋升过快**：Survivor 太小/对象年龄阈值低，短命对象过早进老年代 → 调 `-XX:MaxTenuringThreshold`（默认 15）、增大 Survivor（`SurvivorRatio`）；
  - **元空间阈值**：类加载多触发 `Metadata GC Threshold` → 调 `-XX:MetaspaceSize` 抬高初始阈值、设 `MaxMetaspaceSize`，查动态类泄漏（4.3）；
  - **humongous 分配**：大对象（≥region 50%）频繁直接进老年代 → 调 `-XX:G1HeapRegionSize`（ergonomics 默认落在 1~32MB；手动指定 JDK 18+ 可达 512MB，须为 2 的幂）让大对象不再 humongous，或改代码分片；
  - **System.gc()**：cause 是 `System.gc()` → 查代码/RMI，用 `ExplicitGCInvokesConcurrent`（2.5）。
- **验证**：Full GC 频率下降，cause 分布正常。

### 6.4 G1 To-space exhausted / Evacuation Failure

- **现象**：日志出现 `To-space exhausted`（旧）或 `(Evacuation Failure: Allocation/Pinned)`（JDK 25），随后往往跟一次 `Pause Full (G1 Compaction Pause)`，暂停飙升。
- **定位**：GC 日志看疏散失败前后的老年代占用、分配速率；是否并发标记/混合回收没跟上。
- **根因**：**分配担保不足**——疏散时找不到空闲 region 放存活对象（老年代太满、回收跟不上分配、或 region 被 pin）。
- **调整**：① 加堆；② 调 `-XX:G1ReservePercent`（默认 10）抬高预留空间「假天花板」；③ 降 `-XX:InitiatingHeapOccupancyPercent`（默认 45，自适应 IHOP 开启时是初始值）让并发标记更早启动；④ 降分配速率。机制见 [G1 收集器](g1-collector.md)。
- **验证**：不再出现 evacuation failure 与 Full GC。

### 6.5 CMS concurrent mode failure（JDK 8 遗留）

- **现象**：JDK 8 CMS 日志 `concurrent mode failure` / `promotion failed`，退化为 **Serial Old 单线程 Full GC**，秒级暂停。
- **定位**：CMS 并发回收还没完成，老年代就满了（分配/晋升太快），或碎片导致晋升担保失败。
- **根因**：并发回收触发太晚 / 老年代空间不足 / 碎片。
- **调整**：`-XX:CMSInitiatingOccupancyFraction=70 -XX:+UseCMSInitiatingOccupancyOnly` 提前触发并发回收；加堆；整理碎片。**边界**：**CMS 已在 JDK 14 移除（JEP 363）**，新项目不该再用；存量系统升级 G1/ZGC 才是根治。机制见 [经典收集器与 CMS](classic-collectors-and-cms.md)。
- **验证**：concurrent mode failure 消失；或迁移后无 Full GC。

### 6.6 暂停长但 GC 不频繁 → TTSP / 安全点

- **现象**：GC 日志里 GC 本身耗时不长，但应用「停顿」很久；或 `Real` 远大于 `User+Sys`。
- **定位**：开 `-Xlog:safepoint` 看 **TTSP（Time To Safepoint）**——从发起安全点请求到所有线程到达的耗时。
- **根因**：① 某线程长时间不到安全点（**counted loop**：int 计数循环内无安全点 poll、长 JNI 调用）；② **swap/缺页**让 GC 线程或应用线程卡住（Sys 高、Real≫User）；③ 安全点操作本身（deopt 去优化；历史版本上还有偏向锁撤销——JDK 15 废弃、JDK 18 移除，JDK 25 已无偏向锁）耗时。
- **调整**：修循环（JDK 10+ 已有 loop strip mining 缓解 counted loop）、禁 swap、查 JNI。**边界**：这往往不是 GC 算法问题，而是安全点/OS 问题——GC 调优治不了。线程/安全点/CPU 排查 SOP 见 [性能工具与排查](performance-tools-and-troubleshooting.md)，OS 层见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md)。
- **验证**：TTSP 下降，停顿与 GC 耗时解耦。

---

## 7. 容器与云原生内存

### 7.1 JVM 看到的内存 ≠ 容器 limit

**结论**：JVM 默认按「它看到的内存」算堆，而容器里它该看的是 **cgroup limit** 而非宿主机物理内存。

**版本归属**：**JDK 10**（JDK-8146115）引入容器感知，**回移到 8u191**；`-XX:+UseContainerSupport` **默认开启**（Linux），JVM 读 cgroup 的内存/CPU 限额。诊断：`-Xlog:os+container=trace`。

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `-XX:MaxRAMPercentage` | 25.0 | 最大堆 = 容器内存 × 25%（**未显式设 -Xmx 时生效**） |
| `-XX:InitialRAMPercentage` | 1.5625 | 初始堆百分比 |
| `-XX:MinRAMPercentage` | 50.0 | **不是最小堆**：物理内存 < ~250MB 时改用此百分比算最大堆 |
| `-XX:ActiveProcessorCount` | 自动 | 覆盖 CPU 核数探测（影响 GC 线程/线程池） |

**实践**：容器里用 `-XX:MaxRAMPercentage=75` 替代写死 `-Xmx`——改容器规格时堆自动跟随，无需改启动参数。**边界**：① 显式设了 `-Xmx` 会**覆盖**百分比；② 默认 25% 太保守（2GB limit 只给 512MB 堆），在线服务常调到 60~75%，**留 25~40% 给堆外**（7.3）；③ 重堆外应用（Netty 直接内存、mmap）要留更多，可能只给 50~60%。

### 7.2 OOMKilled vs JVM OOM

| 维度 | JVM OOM | 容器 OOMKilled |
| --- | --- | --- |
| 触发 | 某块受管内存到上限（堆/元空间/直接内存） | **进程 memory.current（含 anon + page cache + slab，不止 RSS）> memory.max** |
| 谁动手 | JVM 抛 `OutOfMemoryError` | 内核 OOM killer 发 SIGKILL |
| 堆满了吗 | 通常满了 | **不一定**——堆外涨也能触发 |
| 现场 | 可自动 dump（堆耗尽类） | 进程瞬死，**无 dump**，退出码 137 |
| 排查 | 第 4、5 章 | `memory.events`、RSS 核算（7.3） |

**核心认知**：`-Xmx` 只管堆，**容器 limit 要覆盖整个进程的内存占用（memory.current，不止 RSS）**。堆设到 limit 的 100% 必然 OOMKilled。

### 7.3 RSS 构成与 NMT 核算

```text
进程 RSS ≈ 堆 + 元空间 + 线程栈×线程数 + 直接内存 + Code Cache
         + GC 结构（卡表/Remembered Set）+ native（JNI/glibc arena）+ 符号/字符串表 + 页表
```

**核算工具**：`-XX:NativeMemoryTracking=summary`（或 detail）+ `jcmd 12345 VM.native_memory summary`，按类别（Java Heap/Class/Thread/Code/GC/Internal…）看 committed。**代价**：NMT 约 5%~10% 性能开销，生产按需短时开。NMT 原理与全景见 [性能工具与排查](performance-tools-and-troubleshooting.md)；RSS/PSS/smaps 的 OS 视角见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 3.3。

**追问：堆 dump 不大但 RSS 很高，去哪了？** 堆外：直接内存、元空间、线程栈、Code Cache、glibc arena（多线程 malloc 碎片，`MALLOC_ARENA_MAX` 可限）、页表。用 NMT 与 `smaps_rollup` 对照。

### 7.4 cgroup v2 的版本坑

**结论**：容器感知要 JDK 支持对应的 cgroup 版本。**cgroup v2 支持 JDK 15 引入（JDK-8230305），回移 11.0.16+ 与 8u372+**。在 cgroup v2 宿主机上跑**更老**的 JDK，JVM 读不到 v2 限额、**静默回退读宿主机内存**（无告警）→ 堆按宿主机算 → OOMKilled。

**实践**：现代 LTS（17/21/25）已完整支持 v2；老镜像升级到含回移的补丁版本；用 `-Xlog:os+container=trace` 确认 JVM 实际读到的 limit。cgroup 机制见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 与操作系统主题。

### 7.5 Serverless / 短生命周期的权衡

**结论**：短生命周期场景（Serverless、CLI、批处理短任务）的目标三角偏向 **footprint + 启动速度**，与在线服务相反：

- 大堆 + `AlwaysPreTouch` + `Xms=Xmx` 的「在线服务最佳实践」在这里**反而有害**（启动慢、初始 RSS 高）；
- 考虑 Serial GC（单核小内存开销低）、小堆、**CDS/AOT 缓存**加速启动、GraalVM native image 极致冷启动；
- 容器规格小（<250MB）时注意 `MinRAMPercentage` 生效（7.1）。

JVM 启动优化、CDS/AOT、CRaC、GraalVM 的演进与选型见 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)。

---

## 8. 高频追问集

**Q1：为什么生产建议 -Xms = -Xmx？**
期望答案：避免运行期堆扩缩容抖动——G1 只在 Remark/Full GC 时调堆大小，扩缩与暂停耦合、不可预测；恒定堆便于容量规划与复现。代价是启动即 commit、初始 RSS 高，Serverless 冷启动要权衡；容器里显式设堆会覆盖 MaxRAMPercentage。

**Q2：OOM 了进程为什么还活着？**
期望答案：`OutOfMemoryError` 是抛给**触发分配的那个线程**的 Error，不是进程退出指令。只要其他非守护线程还在跑、或异常被 catch，进程就继续（可能带病）。要 fail-fast 用 `-XX:+ExitOnOutOfMemoryError`（8u92+），让编排重启；但它对 native 线程创建失败的 OOM 不生效（JDK-8155004）。

**Q3：System.gc() 该不该禁？**
期望答案：不要无脑 `DisableExplicitGC`。直接内存回收（Bits.reserveMemory 主动调 System.gc()）和 RMI DGC 依赖它，禁掉可能引发堆外 OOM/远程引用泄漏。更优是 `ExplicitGCInvokesConcurrent` 把 Full GC 变并发周期。确认无这两个依赖时才禁。

**Q4：容器里 JVM 为什么被 OOMKilled 而堆没满？**
期望答案：OOMKilled 是内核因**总 RSS 超 cgroup limit** 杀进程，不是 JVM 堆 OOM。RSS = 堆 + 元空间 + 线程栈 + 直接内存 + Code Cache + GC 结构 + native + 页表，`-Xmx` 只管堆。堆设到 limit 100% 必被杀；用 MaxRAMPercentage=60~75 留堆外余量，NMT 核算。

**Q5：MAT 里 Shallow Heap 和 Retained Heap 区别？**
期望答案：Shallow 是对象自身大小；Retained 是它被回收后能连带释放的总内存（支配集之和）。泄漏看 Retained——一个 HashMap 自身几十字节但 retained 几百 MB。Dominator Tree 按 Retained 排序找持有者，Path to GC Roots（排除弱/软）定位强引用链。

**Q6：频繁 Young GC 一定有害吗？**
期望答案：不一定。年轻代回收是复制算法、暂停短，高频但每次几毫秒、吞吐仍 >99% 是正常的（高分配速率的必然）。有害的是「累计 GC 时间占比高」或「晋升过快引发 Full GC」。先看吞吐与暂停分布，别一见 YGC 多就调参；优先降分配速率。

**Q7：GC 调优第一原则是什么？**
期望答案：先证明这是 GC 问题（暂停与业务抖动时间轴对齐、GC 时间占比显著），再动手；多数慢是锁/IO/下游/算法。然后单变量调整 + 同基准压测 + 灰度，不抄参数模板。

**Q8：G1 出现 Full GC 正常吗？**
期望答案：不正常。G1 靠并发标记 + 混合回收避免整堆压缩，任何 `Pause Full` 都说明回收没跟上（疏散失败/分配担保不足/元空间/System.gc()）。看 cause 定位，调 IHOP/G1ReservePercent/堆，或修泄漏。

**Q9：jstat 的 FGC 和 CGC 有什么区别？**
期望答案：FGC 是 Full GC 次数；CGC（JDK 11+）是**并发收集器 STW 阶段**次数——G1 每并发周期有 Remark+Cleanup 两次，CGC≈2×周期数；Parallel 无并发阶段显示 `-`。GCT=YGCT+FGCT+CGCT。别把 CGC 当并发周期数。

**Q10：堆 dump 怎么拿才不影响生产？**
期望答案：首选 `-XX:+HeapDumpOnOutOfMemoryError` 自动留现场（零侵入，但仅堆耗尽类触发）。在线导用 jcmd GC.heap_dump，注意默认先 Full GC（live 语义），大堆暂停数秒；要免 GC 加 `-all` 导全量事后过滤。避开高峰、评估磁盘与敏感数据。

---

## 9. 参考资料

**官方文档（已核验）**
- JDK 25 GC 调优指南 · G1：<https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html>（G1 默认值表 7-1、evacuation failure 日志示例、堆仅在 Remark/Full GC 调整）
- JDK 25 java 命令：<https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html>（UseContainerSupport、HeapDumpOnOutOfMemoryError 仅堆耗尽、-Xss 平台默认）
- JDK 25 jstat：<https://docs.oracle.com/en/java/javase/25/docs/specs/man/jstat.html>（-gcutil/-gcnew/-gccause 列定义、勿解析输出的警告）
- JDK 25 故障排查 · 内存泄漏：<https://docs.oracle.com/en/java/javase/25/troubleshoot/troubleshooting-memory-leaks.html>（OOM 各 detail message、GC overhead limit 98%/2%/5 次）
- JEP 271（统一 GC 日志，JDK 9）：<https://openjdk.org/jeps/271>
- JEP 363（移除 CMS，JDK 14）：<https://openjdk.org/jeps/363>；JEP 474（分代 ZGC 默认，JDK 23）：<https://openjdk.org/jeps/474>；JEP 490（移除非分代 ZGC，JDK 24）：<https://openjdk.org/jeps/490>；JEP 521（分代 Shenandoah 转产品，JDK 25）：<https://openjdk.org/jeps/521>
- JDK 8u191 发布说明（容器感知回移）：<https://www.oracle.com/java/technologies/javase/8u191-relnotes.html>；JDK 8u92（Exit/CrashOnOutOfMemoryError）：<https://www.oracle.com/java/technologies/javase/8u92-relnotes.html>
- JDK-8196862（jstat CGC/CGCT，JDK 11）：<https://bugs.openjdk.org/browse/JDK-8196862>；JDK-8155004（OnOOM 开关对线程创建失败不生效）：<https://bugs.openjdk.org/browse/JDK-8155004>
- JDK-8212084（G1 支持 GC overhead limit；Fix Version JDK 26，回移 25.0.3 / 21.0.12）：<https://bugs.openjdk.org/browse/JDK-8212084>
- MAT：<https://eclipse.dev/mat/>

**源码锚点（openjdk/jdk 与 jdk25u）**
- `src/hotspot/share/oops/arrayOop.hpp` · `arrayOopDesc::max_array_length`（数组上限 = max_jint - 头字数再对齐）
- `src/java.base/share/classes/java/nio/Bits.java` · `reserveMemory`（System.gc() + 指数退避；JDK 17+ 的新 OOM 消息）
- `src/java.base/share/classes/jdk/internal/misc/VM.java` · `saveProperties`/`maxDirectMemory`（直接内存默认 = Runtime.maxMemory()）
- `src/java.rmi/share/classes/sun/rmi/transport/DGCImpl.java`（leaseValue 默认 600000ms、sun.rmi.dgc.checkInterval）
- GC 日志/参数实现：`src/hotspot/share/gc/shared/`（统一日志、GC cause）、`src/hotspot/share/gc/g1/`（G1）

**待主会话复核项（本次未直接核验）**
- G1 日志 `To-space exhausted` → `(Evacuation Failure: ...)` 的确切切换版本（仅核验 JDK 25 格式）。
- `G1ReservePercent=10`、`MaxTenuringThreshold=15` 为通行默认值，本次未逐一抓取官方页面确认。

**兄弟专题**：[内存区域与对象布局](memory-areas-and-object-layout.md)、[类加载与链接](class-loading-and-linking.md)、[GC 基础与算法](gc-fundamentals-and-algorithms.md)、[经典收集器与 CMS](classic-collectors-and-cms.md)、[G1 收集器](g1-collector.md)、[ZGC 与 Shenandoah](zgc-and-shenandoah.md)、[性能工具与排查](performance-tools-and-troubleshooting.md)、[JVM 演进与生态](jvm-evolution-and-ecosystem.md)、[JIT 编译与优化](jit-compilation-and-optimizations.md)
**跨主题**：[虚拟内存与分页](../../../operating-system/virtual-memory-and-paging.md)、[Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md)、[ThreadLocal](../concurrency/threadlocal.md)、[线程池](../concurrency/thread-pool.md)、[虚拟线程](../concurrency/virtual-threads.md)、[死锁与并发问题排查](../concurrency/deadlock-and-troubleshooting.md)

---

## 附：一页速记

**方法论**
1. 先证明是 GC 问题（暂停与抖动时间轴对齐 + GC 时间占比），多数慢是锁/IO/下游/算法。
2. 目标三角：吞吐/暂停/footprint 互相拉扯，优先级由业务定；不抄参数模板。
3. 流程：监控基线 → 定位 → **单变量**调整 → 同基准压测 → 灰度 + 回滚。

**参数**
4. 标准 `-` / 非标准 `-X` / 高级 `-XX`（布尔 +/-、键值）；`PrintFlagsFinal`/`jcmd VM.flags` 查生效值。
5. `-Xms=-Xmx` 避免扩缩容抖动（G1 仅 Remark/Full GC 调堆）；容器里显式设堆覆盖 MaxRAMPercentage。
6. OOM 三件套：HeapDumpOnOOM 留现场（**仅堆耗尽类**）+ ExitOnOOM fail-fast（8u92+，**对线程创建失败不生效**）。
7. 别无脑 DisableExplicitGC：直接内存回收（Bits.reserveMemory）与 RMI DGC 依赖 System.gc()；用 ExplicitGCInvokesConcurrent 折中。
8. JDK 9+ `-Xlog:gc*:file=gc.log:time,uptime,level,tags`；PrintGCDetails→gc*、Xloggc→file=。

**日志**
9. G1 摘要行 `前->后(总) 耗时`；region 数×region 大小反推内存；Old regions 涨=晋升。
10. **G1 任何 Pause Full 都是坏信号**；cause 定位根因（Humongous/Metadata/System.gc()/Evacuation Failure）。
11. 吞吐 = 1 - GCT/uptime；>99% 健康，但平均值掩盖尾延迟。
12. jstat：E 增速=分配速率，O 不降=泄漏；**CGC/CGCT（JDK 11+）= 并发 STW 阶段数**（G1 每周期 2 次），Parallel 显示 `-`；勿写脚本解析。

**OOM**
13. 读 detail message 再动手：heap space（泄漏 vs 容量，看 Full GC 后 O 是否回落）、Metaspace（动态类泄漏）、Direct buffer（JDK 17+ 消息为 Cannot reserve...）、native thread（ulimit -u/pids.max）、array size（max_jint-头字数）、Out of swap（native）。
14. **GC overhead limit（98%/2%/5 次）G1 长期不支持**（JDK-8212084 补，Fix JDK 26，回移 25.0.3/21.0.12）；**25.0.0 及更早、未回移版本仍不支持**，G1 表现为慢死 Full GC + Java heap space。
15. **Kill process or sacrifice child 是内核 OOM killer，不是 JVM OOM**；退出码 137，堆没满也会被杀。

**dump 与 MAT**
16. 首选 HeapDumpOnOOM；jmap -dump:live / jcmd GC.heap_dump 默认先 Full GC（生产慎用），-all 免 GC。
17. **Shallow=自身，Retained=连带释放**；泄漏看 Retained；Dominator Tree 找持有者，Path to GC Roots（排除弱/软）定位强引用链。
18. 泄漏模式：static 集合、无淘汰缓存、ThreadLocal 未 remove、监听器未注销、ClassLoader 泄漏、资源未关。

**容器**
19. JDK 10+/8u191+ UseContainerSupport 默认读 cgroup；MaxRAMPercentage=25 默认，在线调 60~75 留堆外；cgroup v2 需 JDK 15+/11.0.16+/8u372+。
20. **RSS = 堆 + 元空间 + 线程栈 + 直接内存 + Code Cache + GC 结构 + native + 页表**；NMT 核算（5~10% 开销）；OOMKilled ≠ JVM OOM。

**一句话**
> GC 调优不是背参数，而是**用日志和 dump 把「慢/满/死」收敛到唯一可验证的根因**——先分清是不是 GC 的锅，再单变量动手；容器里永远记住 `-Xmx` 只管堆，内核看的是整个 RSS。