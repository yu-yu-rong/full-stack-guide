# JVM 性能排查工具链：jcmd、JFR、Arthas、async-profiler 与典型问题 SOP

> 一句话概括：JVM 排查的难点不是「记命令」，而是**把「现象」翻译成「某一层的问题」，再选对那一层开销最低的工具去证实**——
> 本文以 attach 机制为地基，把 jcmd / JFR / 线程 dump / async-profiler / Arthas / NMT 串成一条「CPU 飙高、线程卡死、堆外泄漏、RT 突增」都能照着走的工具链与 SOP。

预计阅读时间：大约 110 分钟

所属主题：[JVM 常见面试题总结](summary.md)

版本基线：以 **JDK 25 LTS（HotSpot）** 为基线。关键版本节点：**jcmd** JDK 7 起提供、JDK 8 排障指南正式推荐替代 jstack/jmap/jinfo；**JDK 9 工具模块化**——SA（Serviceability Agent）类能力统一收进 `jhsdb`，jinfo/jmap/jstack 的 attach 版本保留但标记 experimental/unsupported；**JFR** JEP 328（JDK 11 开源）、JEP 349（JDK 14 Event Streaming）、JDK 25 的 JEP 509/518/520（CPU-Time Profiling / Cooperative Sampling / Method Timing & Tracing）。第三方工具以当前稳定版为准：**Arthas 4.3.x**（4.x 支持 JDK 8~25）、**async-profiler 4.x**（最新 4.6，3.x 起入口脚本为 `asprof`，2.x 为 `profiler.sh`）、**Eclipse MAT 1.17.0**（运行需 Java 21）、**JDK Mission Control 9.1.x**（运行需 JDK 17+，单独下载）。源码锚点用 `类名#方法名` 或文件路径标注，已对照 OpenJDK 源码与官方文档核验；命令输出片段均为**示意**，字段按对应 man page 核对，未逐条实机采集。

分工边界：GC 参数、GC 日志解读、OOM 分类、堆 dump 的 MAT 分析、调优案例归 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)，本文涉及 heap dump 只给命令并链接过去；死锁的 Java 层机制归 [死锁与并发问题排查](../concurrency/deadlock-and-troubleshooting.md)，本文只讲 jstack 输出怎么读；OS 层工具（top/pidstat/perf/strace）细节归 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md)，本文交叉链接不重复。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.3、4.1~4.2、5.1、7.2、10 | 工具是干什么的、CPU 飙高四步、jstack 怎么读、Arthas 最忙线程 |
| 中级（1~3 年） | 全部，重点 2.1~2.2、3.1~3.4、5.2~5.5、6.1~6.5、8.1~8.4 | attach 原理、JFR 事件模型、火焰图、NMT 差值构成 |
| 高级（3 年+） | 2.4~2.5、3.7~3.8、6.2/6.6、8.3/8.6、9.2 | safepoint bias、JDK 25 采样演进、AGCT 风险、NMT 边界、TTSP |
| 选型/架构 | 1.3~1.4、3.8、6.7、7.5~7.6、8.3 | 命令行/在线/离线取舍、JFR vs async-profiler、生产开 Arthas 的风险 |

目录：

1. 工具全景与选型
2. attach 机制与 jcmd（核心）
3. JFR 与 JMC（核心）
4. 线程分析：jstack / Thread.print 输出怎么读
5. CPU 飙高 SOP（核心）
6. async-profiler 与火焰图（核心）
7. Arthas 在线诊断
8. NMT 与堆外/native 内存排查
9. 其他典型 SOP（RT 突增 / safepoint / Code Cache / 元空间）
10. 高频追问集
11. 参考资料
附：一页速记

---

## 1. 工具全景与选型

### 1.1 先分三类：命令行 / 在线 / 离线

**结论**：JVM 工具按「与目标进程的关系」分三类，**风险和适用场景完全不同**，选错类别比选错工具更致命。

| 类别 | 代表 | 与目标的关系 | 典型风险 | 适用 |
| --- | --- | --- | --- | --- |
| 命令行快照 | jps/jstat/jcmd/jstack/jmap/jinfo | attach 上去取一次数据即走 | dump 触发停顿（Thread.print/GC.heap_dump）；jmap -F 冻结进程 | 现场取证、脚本化巡检 |
| 在线持续诊断 | JFR、Arthas、async-profiler | 常驻目标进程内记录/增强 | 字节码增强开销、watch 大对象拖慢业务 | 不重启定位、生产常开录像 |
| 离线分析 | MAT、JMC、`jfr` 命令行 | 不碰目标进程，分析 dump/录制文件 | 无（但 dump 本身有采集代价） | 堆泄漏、事后复盘 |

**边界**：三类不是互斥而是接力——**在线工具采集（JFR/async-profiler/Arthas）→ 命令行取证（jcmd/jstack）→ 离线分析（JMC/MAT）**。一个常见错误是「线上直接 dump 几个 G 的堆」：`jmap -dump:live` 会先触发 Full GC，不带 `live` 的 `jmap -dump` 不触发 GC 但遍历/写盘仍有停顿；而 `jcmd GC.class_histogram` 默认统计存活对象、默认也会触发 Full GC。预检优先用 `jcmd GC.class_histogram -all`（不触发 GC，含不可达对象）或 JFR 分配采样看分布，确有必要再 dump，且尽量在摘流量的实例上做。

### 1.2 工具全景表

| 工具 | 来源 | 一句话定位 | 开销 | 本文位置 |
| --- | --- | --- | --- | --- |
| jps | JDK（experimental） | 列出 Java 进程 pid + 主类 | 极低 | 2.5 |
| jstat | JDK（experimental） | 读 perf counter 看 GC/类加载/编译统计 | 极低 | 2.5、5.3 |
| jcmd | JDK（推荐入口） | 统一诊断命令入口（线程/堆/JFR/NMT/flags） | 视命令 | 2.3 |
| jstack | JDK（experimental） | 线程 dump（官方推荐改用 jcmd Thread.print） | 中 | 4 |
| jmap | JDK（experimental） | 堆 histogram / heap dump | 高 | 2.4、8 |
| jinfo | JDK（experimental） | 查看/动态改 manageable flag | 低 | 2.4 |
| jhsdb | JDK 9+ | SA 工具统一入口（core dump / 强制模式） | 高（冻结） | 2.4 |
| JFR + JMC | JDK 内置 + 单独下载 | 低开销事件录像 + 图形分析 | default <1% | 3 |
| async-profiler | 第三方 | 采样火焰图（CPU/alloc/lock/wall/native） | 低 | 6 |
| Arthas | 第三方 | 在线交互诊断（反编译/watch/trace/profiler） | 视命令 | 7 |
| NMT | HotSpot 内置 | native 内存分类追踪 | 5%~10% | 8 |
| MAT | 第三方（Eclipse） | 离线堆 dump 分析（retained size/泄漏嫌疑） | 离线 | 链接 gc-tuning |
| top/pidstat/perf/strace | OS | 进程/线程/syscall/采样 | 视工具 | 链接 operating-system |

### 1.3 问题类型 → 首选工具速查表

**结论**：先按现象选「第一工具」，再用第二工具坐实。下表是实战使用频率最高的对照（OS 层细节见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md)）。

| 现象 | 第一工具 | 坐实工具 | 本文 |
| --- | --- | --- | --- |
| CPU 飙高（us 高） | `top -Hp` + jstack 定位 nid | async-profiler `-e cpu` 火焰图 | 5 |
| CPU 高但吞吐低（sy 高） | `pidstat -w` 看上下文切换 | `perf top`、`-e lock` | 5.2 |
| 请求卡死、CPU 闲 | jstack 连续多份 | Arthas `thread -b`、JFR 锁事件 | 4、7 |
| 死锁 | jstack 末尾死锁段 | `findDeadlockedThreads` 巡检 | 4.3 |
| 偶发慢、要事后复盘 | JFR 常开 default | JMC / `jfr view` | 3 |
| 方法级耗时、线上不能重启 | Arthas `trace`/`watch` | JFR Method Timing（JDK 25） | 7、3.7 |
| RSS 远大于 -Xmx | NMT summary.diff | pmap/smaps、async-profiler nativemem | 8 |
| 堆内泄漏 | jcmd GC.class_histogram | heap dump → MAT | 链接 gc-tuning |
| 频繁 GC 伪装成 CPU 问题 | jstat -gcutil | GC 日志 | 5.3 |
| 线程数暴涨 | jstack 按线程名分组 | 线程池指标 | 4.4 |
| RT 突增、 safepoint 长 | `-Xlog:safepoint` | JFR safepoint 事件 | 9.2 |
| Code Cache 满 | jcmd Compiler.codecache | JIT 日志 | 9.3 |
| 元空间持续涨 | jcmd VM.classloader_stats | VM.metaspace、类加载分析 | 9.4 |

### 1.4 观测层次与开销：先用便宜的缩小范围

**结论**：工具没有优劣，只有**观测层次**不同——procfs/perf counter 是原始计数，采样工具是聚合视图，事件追踪是事件级真相。**先用低成本工具缩小范围，再用高成本工具确认**，这与 OS 层的 USE 方法论同构（见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 第 1、6 章）。

| 层次 | JVM 侧 | OS 侧 | 开销 |
| --- | --- | --- | --- |
| 原始计数 | jstat（perf counter）、BufferPoolMXBean | /proc、cgroup | 极低 |
| 快照取证 | jcmd Thread.print / GC.class_histogram | ps、ss、lsof | 低~中 |
| 采样统计 | async-profiler、JFR ExecutionSample | perf record | 低~中 |
| 事件追踪 | JFR duration 事件、Arthas trace | bpftrace、strace | 中~高 |

**实践**：JVM 排查也要有「先取证再止损」的纪律——重启会销毁现场，`jstack`、`jcmd GC.heap_dump`、JFR dump 要在重启前做（OS 层取证清单见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 1.6）。

---

## 2. attach 机制与 jcmd（核心）

### 2.1 JDK 工具怎么连上目标 JVM

**结论**：jcmd/jstack/jmap/Arthas/async-profiler 之所以能「不重启就诊断运行中的进程」，靠的是 HotSpot 的 **Dynamic Attach 机制**——外部进程通过「**触发文件 + SIGQUIT 信号**」让目标 JVM 启动一个 AttachListener 线程，再经 **UNIX domain socket** 通信。这是 JDK 自带工具与第三方工具共用的地基。

**机制**（Linux，源码锚点已对照 OpenJDK）：

```mermaid
sequenceDiagram
    participant C as 客户端（jcmd/Arthas）
    participant T as 目标 JVM
    C->>C: 检查 /tmp/.java_pid<pid> 是否已存在
    C->>T: ① 创建触发文件 .attach_pid<pid><br/>（/tmp 或 /proc/<pid>/cwd/）
    C->>T: ② kill(pid, SIGQUIT)
    T->>T: ③ signal_thread_entry 收到 SIGQUIT<br/>检查 DisableAttachMechanism
    T->>T: ④ AttachListener::is_init_trigger()<br/>发现触发文件 → 启动 AttachListener 线程
    T->>T: ⑤ 创建 UNIX socket /tmp/.java_pid<pid>
    C->>C: ⑥ 轮询等待 socket 文件出现（超时则失败）
    C->>T: ⑦ connect(socket) → 写入命令 → 读响应
    C->>C: ⑧ 删除触发文件 .attach_pid<pid>
```

关键源码锚点：

| 锚点 | 位置 | 职责 |
| --- | --- | --- |
| `com.sun.tools.attach.VirtualMachine#attach` | jdk.attach 模块 | 客户端统一入口，按平台选 AttachProvider |
| `sun.tools.attach.LinuxVirtualMachine` | `src/jdk.attach/linux/classes/sun/tools/attach/LinuxVirtualMachine.java` | 创建触发文件、发 SIGQUIT、轮询 socket、connect |
| `signal_thread_entry` | `src/hotspot/share/runtime/os.cpp` | Signal Dispatcher 线程处理 SIGQUIT，判断是否 attach 触发 |
| `AttachListener::init` / `is_init_trigger` | `src/hotspot/os/linux/attachListener_linux.cpp` | 检查触发文件、初始化监听、创建 `.java_pid<pid>` socket |
| `DisableAttachMechanism` | HotSpot `globals.hpp` | 为 true 时拒绝 attach |

两个文件的分工要分清（高频追问）：**`.attach_pid<pid>` 由客户端创建**，是「这是一次 attach 请求」的凭证；**`.java_pid<pid>` 由目标 JVM 创建**，是 UNIX domain socket 绑定的文件。为什么 SIGQUIT 还要配一个文件？因为 SIGQUIT 本身也是「打印线程 dump」的触发信号（`kill -3`），JVM 必须靠触发文件区分「用户要 thread dump」还是「工具要 attach」，同时也防止任意进程仅凭信号就注入 agent。

**边界/代价**：① attach 会在目标进程里**真的起一个线程**并加载 agent，不是零侵入；② 整个握手有超时（客户端轮询 socket，数百毫秒到数秒不等），目标若卡在长 safepoint 或信号被屏蔽就会超时失败；③ Windows 走 `CreateRemoteThread` + 命名管道，Solaris 走 Doors IPC，机制不同但「触发 + IPC」思路一致。

**追问：为什么 jstack 偶尔卡住、jcmd 却能用？** jstack 的 attach 路径与 jcmd 相同，卡住通常是目标在长 safepoint 或信号处理被阻塞；此时可用 `jstack -F`（强制模式，走 SA/ptrace，会冻结目标）或 `jhsdb jstack`。见 2.4 与 10。

### 2.2 为什么 attach 会失败

**结论**：attach 失败几乎都能归到「**身份不一致、机制被禁、命名空间隔离、目标无响应**」四类。下表是排查清单。

| 原因 | 表现 | 处理 |
| --- | --- | --- |
| 不同用户/组 | `AttachNotSupportedException` / permission denied | jcmd 要求与目标**相同 effective uid/gid**；用目标用户执行或 `sudo -u` |
| `-XX:+DisableAttachMechanism` | 所有 attach 工具失败 | 该 flag 关闭 attach；jps/jstat 仍可用（走 perf counter，见 2.5） |
| 容器 PID namespace | 宿主 pid 与容器内 pid 不一致，触发文件名对不上 | JDK 10 起修复（JDK-8179498）：解析 `/proc/pid/status` 的 NSpid、相对 `/proc/pid/root`；老 JDK 进容器执行 |
| 容器 mount namespace / chroot | socket 文件在目标 rootfs，客户端看不到 | 同上，相对 `/proc/pid/root` 解析；或 `nsenter` 进目标命名空间 |
| 目标在长 safepoint / 信号被屏蔽 | 轮询 socket 超时 | 等待或 `-F` 强制；查 TTSP（9.2） |
| 目标不是 HotSpot / 未加载 libjvm | "HotSpot VM not loaded" | 确认是 HotSpot；GraalVM native image 不支持传统 attach |
| /tmp 不可写或 noexec | 触发文件/socket 创建失败 | 检查 `/tmp` 权限；部分加固环境限制 |

**实践**：容器里排查优先「进目标容器执行工具」或 `kubectl debug` 临时容器（见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 6.4），而不是在宿主上对着宿主 pid 硬 attach。

### 2.3 jcmd 统一入口常用命令表

**结论**：`jcmd <pid> <command>` 是官方推荐的统一诊断入口——**一个工具覆盖线程、堆、JFR、NMT、flags、编译器**，且每个命令标注 Impact（Low/Medium/High），便于评估生产风险。`jcmd <pid> help` 列出目标支持的全部命令，`jcmd <pid> help <command>` 看某命令的参数。

| 命令 | 作用 | Impact | 备注 |
| --- | --- | --- | --- |
| `VM.flags` | 打印生效的 JVM flag 及当前值 | Low | 含动态改过的值 |
| `VM.command_line` | 打印启动命令行 | Low | 核对参数是否真生效 |
| `VM.system_properties` | 打印系统属性 | Low | 含 `jdk.jfr.repository` 等 |
| `VM.uptime` | VM 运行时长 | Low | 判断是否刚重启 |
| `VM.version` | JVM 版本 | Low | 确认基线 |
| `Thread.print [-l]` | 线程 dump（等价 jstack） | Medium | `-l` 打印 j.u.c 锁；线程上万有停顿 |
| `Thread.dump_to_file [-format=json] <file>` | 全量 dump 到文件（JDK 21+） | Medium | JSON 格式含虚拟线程；JDK 25 起含锁信息 |
| `GC.class_histogram [-all]` | 堆对象直方图 | High | 默认只统计存活对象（触发 Full GC）；`-all` 含不可达 |
| `GC.heap_dump [-all] <file>` | 生成 HPROF 堆 dump | High | **默认先请求 Full GC**；`-all` 才不触发且含不可达对象 |
| `GC.heap_info` | 堆概况 | Medium | 各代/region 用量 |
| `GC.run` | 调用 `System.gc()` | Medium | 显式触发 GC，生产慎用 |
| `JFR.start / JFR.dump / JFR.stop / JFR.check` | 控制飞行记录 | Low | 见第 3 章 |
| `VM.native_memory [summary|detail|baseline|summary.diff|detail.diff]` | NMT native 内存 | Medium | 需启动开 NMT，见第 8 章 |
| `Compiler.codecache` | Code Cache 布局与边界 | Low | 见 9.3 |
| `Compiler.codelist / Compiler.queue` | 已编译方法 / 编译队列 | Low/Medium | JIT 排查 |
| `VM.classloader_stats` | 各 ClassLoader 统计 | Low | 元空间/类加载器泄漏，见 9.4 |
| `VM.classloaders / VM.metaspace` | 类加载器层级 / 元空间统计 | Medium | JDK 25 元空间信息从 GC 日志移到 VM.metaspace |
| `ManagementAgent.start` | 启动 JMX 远程 agent | Low | 配合 jconsole/JMC |

```bash
jcmd 12345 help                       # 列出全部命令
jcmd 12345 VM.flags                   # 生效参数
jcmd 12345 Thread.print -l > t1.txt   # 线程 dump（含 j.u.c 锁）
jcmd 12345 GC.class_histogram | head  # 堆直方图（注意：触发 Full GC）
jcmd 12345 GC.heap_dump /tmp/heap.hprof   # 堆 dump（默认先 Full GC）→ 分析见 gc-tuning
jcmd 12345 JFR.start name=rec settings=profile duration=60s filename=/tmp/rec.jfr
```

**边界**：Impact=High 的命令（GC.heap_dump/GC.class_histogram）默认会触发 Full GC 并随堆大小产生停顿，**高峰期、大堆慎用**；heap dump 的 MAT 分析、OOM 分类与调优见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)，本文不展开。

### 2.4 jcmd vs jmap/jstack/jinfo/jhsdb：JDK 9 模块化

**结论**：jcmd 是推荐入口，但 jmap/jstack/jinfo **并没有在 JDK 9 被删除**——准确说法是：**JDK 9 把 SA（Serviceability Agent）类能力统一收进 `jhsdb`**，jinfo/jmap/jstack 的 attach 版本保留但标记 experimental/unsupported，core dump 分析必须用 jhsdb。

| 维度 | attach 版本（jcmd/jstack/jmap/jinfo） | SA 版本（jhsdb） |
| --- | --- | --- |
| 原理 | Dynamic Attach，目标进程内执行 | ptrace 读目标内存，**目标被冻结** |
| 目标状态 | 运行中 | 运行中（强制）或 core dump |
| 典型命令 | `jcmd Thread.print`、`jmap -histo` | `jhsdb jstack --pid`、`jhsdb jmap --heap`、`jhsdb jinfo` |
| 风险 | 停顿（视命令） | **冻结进程**，生产极慎用 |
| 官方态度 | jcmd 推荐；jstack/jmap/jinfo experimental | core dump / 强制模式专用 |

`jhsdb` 子命令：`clhsdb`（命令行调试器）、`hsdb`（GUI）、`debugd`（调试服务器）、`jstack`、`jmap`、`jinfo`、`jsnap`。

```bash
jstack -F 12345            # 强制模式（SA），目标卡死时用，会冻结进程
jhsdb jstack --pid 12345   # 等价强制 thread dump
jhsdb jmap --heap --pid 12345   # 堆概况（SA）
jhsdb jinfo --pid 12345    # 配置信息（SA）；core dump 用 --core
```

**版本归属（高频考点）**：① jcmd JDK 7 起提供，JDK 8 排障指南正式推荐替代 jstack/jmap/jinfo；② JDK 9 起 SA 工具归 jhsdb（JDK-8059038），jmap 依赖 SA 的 `-heap` 等选项移到 `jhsdb jmap --heap`，堆概况日常推荐 `jcmd GC.heap_info`；③ jstack/jmap/jinfo 的 man page 标注 **experimental and unsupported**，「未来版本可能移除」——所以脚本化巡检优先 jcmd。**追问：jinfo 能动态改什么 flag？** 只能改 **manageable** flag——当前可用如 `HeapDumpOnOutOfMemoryError`、`HeapDumpAfterFullGC`、`PrintClassHistogram`、`PrintConcurrentLocks`，`jinfo -flag +HeapDumpOnOutOfMemoryError <pid>`；`PrintGC*` 系列随 JDK 9 统一日志（`-Xlog:gc`）已退出，不能再动态切换；非 manageable flag 运行期一概不可改。

### 2.5 jps/jstat 走的是另一条路：perf counter，不是 attach

**结论**：`jps` 和 `jstat` **不依赖 attach 机制**，它们读的是 JVM 启动时映射到文件的**性能计数器共享内存**（`/tmp/hsperfdata_<user>/<pid>`）。这解释了一个反直觉现象：**即使 `-XX:+DisableAttachMechanism` 关了 attach，jps/jstat 仍然能用**。

| 工具 | 数据源 | 是否 attach | 限制 |
| --- | --- | --- | --- |
| jps | hsperfdata 文件列表 | 否 | 同用户、同 PID namespace 才看得到 |
| jstat | hsperfdata 里的 perf counter | 否 | 同上；`-J` 选项可传 JVM 参数 |
| jcmd/jstack/jmap | Dynamic Attach socket | 是 | 见 2.2 |

```bash
jps -l                          # pid + 主类/jar 全名
jstat -gcutil 12345 1000 5      # 每秒一次共 5 次 GC 利用率
jstat -gc 12345 1000            # 各代容量/用量（KB）
jstat -class 12345 1000         # 类加载/卸载计数
jstat -compiler 12345           # JIT 编译成功/失败/耗时
```

**边界**：① hsperfdata 默认在 `/tmp`，`-XX:+PerfDisableSharedMem` 会关掉它（此时 jstat 失效，但减少 /tmp IO 抖动）；② 容器里 jps 只能看到同命名空间同用户的进程；③ jstat 是**累计计数器**，看趋势要算增量（如 FGC 次数差），单次绝对值意义有限。GC 列含义与调优见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

---

## 3. JFR 与 JMC（核心）

### 3.1 JFR 是什么：生产可常开的低开销录像

**结论**：JFR（JDK Flight Recorder）是 **HotSpot 内置的事件记录器**，把 JVM/OS/JDK 库/应用的事件写进二进制 `.jfr` 文件，**default 配置开销 <1%（JEP 328 的 SPECjbb2015 成功指标），生产可常开**；JMC（JDK Mission Control）是配套的图形分析工具，单独下载。它回答 jstack 回答不了的问题：**「过去 60 秒里锁竞争发生了多少次、每次多久、在哪行代码」**。

**机制**：JFR 不是「采样器」而是「事件框架」——线程把事件**无锁写入线程本地缓冲**，缓冲满后晋升到全局环形缓冲，再由后台线程写入磁盘 chunk 文件；栈帧、类名等昂贵数据写进**常量池**按 id 引用，避免重复。这套设计是低开销的来源（源码锚点 `src/hotspot/share/jfr/recorder/` 的 `JfrRecorder` / `JfrRecorderService`）。

**版本节点**：JFR 原是 Oracle JDK 商业特性（JDK 8/9/10 需 `-XX:+UnlockCommercialFeatures`），**JEP 328 在 JDK 11 开源**；OpenJDK 8u262 起回移、8u272 起默认构建启用。JMC 同期成为独立开源项目。

**边界/代价**：① 「<1%」是 default 配置在基准测试上的指标，**profile 配置开销更高（官方口径多数应用 <2%）**，事件全开 + 低阈值 + 高频栈采集会显著放大；② JFR 默认**不采集**（Non-Goal: enable data collection by default），要显式启动；③ 录制文件含栈与类名，**可能泄露业务信息**，外发要脱敏。

### 3.2 事件模型：四种事件 + 阈值过滤

**结论**：JFR 事件分四类，理解它们才能解释「为什么 JFR 里看不到某现象」。

| 事件类型 | 含义 | 例子 | 过滤方式 |
| --- | --- | --- | --- |
| instant | 瞬时发生 | `jdk.ClassLoad`、`jdk.ExceptionThrow` | enabled |
| duration | 有起止，可设阈值 | `jdk.JavaMonitorEnter`、`jdk.ThreadPark`、`jdk.GCPhasePause` | **threshold**（短于阈值不记录） |
| sampled | 周期采样 | `jdk.ExecutionSample`（方法 profiling） | period |
| periodic | 定时上报 | `jdk.CPULoad`、`jdk.ThreadAllocationStatistics` | period |

**关键边界（高频追问）**：duration 事件的 **threshold 在 `commit()` 时检查**——短于阈值的竞争/IO 被几乎零成本地丢弃。default.jfc 里锁事件（`jdk.JavaMonitorEnter`/`jdk.JavaMonitorWait`/`jdk.ThreadPark`）阈值 **20ms**（受 `locking-threshold` 控制）。**所以「JFR 看不到锁竞争」不等于「没有竞争」**——可能竞争都短于 20ms，但高频短竞争照样拖垮吞吐。调低阈值或用 async-profiler `-e lock`（见 6）。

### 3.3 default.jfc / profile.jfc 与 jcmd 控制

**结论**：JFR 用 `.jfc` 配置文件决定「开哪些事件、阈值多少、是否带栈、采样周期」。内置两套：`default.jfc`（低开销，常开）、`profile.jfc`（更全更低阈值，短时排障），位于 `src/jdk.jfr/share/conf/jfr/`。

| 配置 | 方法采样周期 | 锁阈值 | 开销 | 用途 |
| --- | --- | --- | --- | --- |
| default.jfc | 20ms | 20ms | <1% | 生产常开 |
| profile.jfc | 10ms | 更低 | 多数 <2% | 短时排障 |

```bash
# 启动即录制（生产常开，环形保留最近数据）
java -XX:StartFlightRecording=name=cont,maxage=1h,maxsize=256m,disk=true ...

# 运行中启动 60 秒 profile 录制
jcmd 12345 JFR.start name=rec settings=profile duration=60s filename=/tmp/rec.jfr
jcmd 12345 JFR.dump name=rec filename=/tmp/rec.jfr   # 提前导出（不停录制）
jcmd 12345 JFR.check                                  # 查看进行中的录制
jcmd 12345 JFR.stop name=rec

# 命令行分析（无需 GUI）
jfr summary /tmp/rec.jfr                              # 事件计数概览
jfr print --events jdk.JavaMonitorEnter,jdk.ThreadPark /tmp/rec.jfr
jfr view hot-methods /tmp/rec.jfr                     # JDK 21+ 的 view 子命令
```

**实践**：生产推荐「常开 default 环形录制 + 出问题再 dump」，而不是「出问题才临时 start」——后者会错过故障前的关键窗口。`JFR.start` 的 `path-to-gc-roots=true` 可在 dump 时附 GC root 路径（辅助泄漏分析，但有额外开销）。

### 3.4 Event Streaming：JEP 349（JDK 14）实时消费

**结论**：JDK 14 的 **JEP 349** 让 JFR 数据可以**边录边消费**，不必「停止→dump→解析」。`jdk.jfr.consumer.RecordingStream` 注册回调，事件到达即触发，适合做**进程内监控/指标导出**；JVM 约每秒把线程本地缓冲 flush 到磁盘仓库，streaming 线程解析最新文件推给订阅者，**只读被订阅的事件**以压低开销（目标 <1%）。

```java
import jdk.jfr.consumer.RecordingStream;
import java.time.Duration;

// 进程内实时监控：打印 CPU 负载与超过 10ms 的锁竞争
try (RecordingStream rs = new RecordingStream()) {
    rs.enable("jdk.CPULoad").withPeriod(Duration.ofSeconds(1));
    rs.enable("jdk.JavaMonitorEnter").withThreshold(Duration.ofMillis(10));
    rs.onEvent("jdk.CPULoad", e ->
        System.out.printf("jvmUser=%.2f jvmSystem=%.2f machineTotal=%.2f%n",
            e.getFloat("jvmUser"), e.getFloat("jvmSystem"), e.getFloat("machineTotal")));
    rs.onEvent("jdk.JavaMonitorEnter", e ->
        System.out.println("锁竞争 " + e.getDuration("duration").toMillis() + "ms @ "
            + e.getClass("monitorClass").getName()));
    rs.startAsync();
    Thread.sleep(60_000);
}
```

| API | 来源 | 用途 |
| --- | --- | --- |
| `RecordingStream` | JDK 14 | 进程内启动录制并消费 |
| `EventStream.openRepository(Path)` | JDK 14 | 跨进程消费磁盘仓库（仓库路径在系统属性 `jdk.jfr.repository`） |
| `EventStream.openFile(Path)` | JDK 14 | 消费已有 .jfr 文件 |
| `RemoteRecordingStream` | JDK 16 | 经 JMX 消费另一 JVM |

**边界**：streaming 是**异步**的，事件有约 1 秒延迟；`onFlush(Runnable)` 可在每次 flush 完成时聚合/推送外部系统。它适合监控，不适合「精确同步拦截每次调用」——那是 Arthas watch/trace 或 JFR Method Timing 的活。

### 3.5 自定义事件：把业务埋点接进 JFR

**结论**：继承 `jdk.jfr.Event` 即可定义业务事件，与 JVM 事件**同时间轴、同工具链**分析，开销与内置事件同级（阈值过滤 + 常量池）。这是「业务慢调用」与「GC/锁/IO」关联定位的关键手段。

```java
import jdk.jfr.*;

@Name("com.example.OrderQuery")
@Label("订单查询")
@Category({"Application", "Order"})
@Description("订单查询耗时")
public class OrderQueryEvent extends Event {
    @Label("订单 ID") public long orderId;
    @Label("命中缓存") public boolean cacheHit;
}

// 业务代码里
OrderQueryEvent e = new OrderQueryEvent();
e.begin();
try {
    e.orderId = id;
    e.cacheHit = cache.contains(id);
    return query(id);
} finally {
    e.end();
    if (e.shouldCommit()) e.commit();   // 阈值在 commit 时检查，短调用几乎零成本
}
```

**实践**：JDK 25 新增 `@Contextual` 注解（JDK-8356698），可标记「与同线程其他事件相关的上下文字段」（如 trace/span id），`jfr print` 会把它与锁/IO/异常事件并列展示——把分布式追踪的 trace_id 接进 JFR 后，能直接看到「某次请求 span 内发生了哪些锁竞争」。

### 3.6 JMC 分析视图

**结论**：JMC 把 `.jfr` 拆成多个视图，**按问题类型直接跳对应页**，比命令行翻事件高效。当前稳定版 JMC 9.1.x（运行需 JDK 17+，可分析 JDK 7u40+ 的录制）。

| 视图 | 看什么 | 对应问题 |
| --- | --- | --- |
| CPU / Method Profiling | ExecutionSample 聚合的热点方法/调用树 | CPU 飙高 |
| Memory | 分配速率、TLAB、GC 暂停、堆用量 | 频繁 GC、分配压力 |
| Lock Instances | JavaMonitorEnter/ThreadPark 按锁类聚合 | 锁竞争 |
| IO / Socket | 文件/网络读写耗时与栈 | IO 慢、下游慢 |
| Exceptions | 异常抛出计数与栈 | 异常风暴 |
| Latencies | 各类暂停/阻塞时间线 | RT 突增 |
| Flame Graph | 采样火焰图（JMC 9 起 Java Swing 实现） | 热点可视化 |

**边界**：JMC 是**离线分析**工具，不碰目标进程；它的方法 profiling 来自 JFR 的 ExecutionSample（采样），**精度受采样周期与 safepoint bias 影响**（见 3.7、6.2）。要更细的 native/内核栈，用 async-profiler（6）。

### 3.7 JDK 25 的三个 JFR 增强（基线重点）

**结论**：JDK 25 对 JFR 采样做了三处实质改进，直接改变了「JFR vs async-profiler」的取舍格局。

| JEP | 特性 | 机制 | 状态 |
| --- | --- | --- | --- |
| **518** | Cooperative Sampling | 采样线程只记录目标 PC/SP 入队，让目标**在下一个 safepoint 自己走栈**并发事件，**只在 safepoint 走栈但最小化 safepoint bias** | 正式 |
| **509** | CPU-Time Profiling | 用 Linux CPU 定时器（按 CPU 时间而非墙钟）采样，新事件 `jdk.CPUTimeSample`，含 `biased` 字段标记是否可能有偏；能追踪 native 代码消耗的 CPU | **Experimental，仅 Linux** |
| **520** | Method Timing & Tracing | 运行期**字节码插桩**统计指定方法的调用次数/平均耗时/栈，无需改代码或 agent | 正式 |

```bash
# JEP 509：启动时开启 CPU-Time 采样（事件标注 @Experimental，但无需解锁实验选项，直接启用）
java -XX:StartFlightRecording=jdk.CPUTimeSample#enabled=true,filename=cpu.jfr ...
```

**为什么重要**：① JEP 518 让 JFR 的方法采样**不再依赖危险的栈解析启发式**，稳定性提升、bias 降低——过去「JFR 采样不如 async-profiler 准」的论断在 JDK 25 被部分追平；② JEP 509 补上「按 CPU 时间采样 + native 代码」这块 async-profiler 的传统强项；③ JEP 520 让 JFR 也能做「方法级精确计时」，与 Arthas trace 形成竞争。**边界**：JEP 509 仍是实验性、仅 Linux；JEP 518 对**正在执行 native 代码**的线程仍沿用旧异步路径。

### 3.8 JFR vs 采样 profiler：准确的对比

**结论**：把 JFR 简单说成「事件驱动全量」、async-profiler 说成「采样统计」是**不准确的**——JFR 对开启的 duration 事件是「带阈值过滤的近全量记录」，但它的**方法 profiling（ExecutionSample）本身就是采样**。准确的区别在「数据模型」与「栈来源」。

| 维度 | JFR | async-profiler |
| --- | --- | --- |
| 数据模型 | 类型化事件（duration/instant/sampled/periodic）+ 常量池 | 纯采样折叠栈 |
| 锁/IO/GC | **事件级近全量**（阈值过滤），有精确 duration | 采样统计（`-e lock` 计等待纳秒） |
| 方法热点 | ExecutionSample 采样（JDK 25 起 cooperative） | perf_events + AGCT/VM-structs 采样 |
| native/内核栈 | 弱（JEP 509 补 CPU-time，仍实验） | **强**，Java/native/kernel 同图 |
| 开销 | default <1%，可常开 | 低，短时排障 |
| 业务埋点 | **自定义事件 + @Contextual** | 弱（需 user events） |
| 输出 | .jfr（JMC/jfr 分析） | html 火焰图 / jfr / collapsed / OTLP |

**选型一句话**：**要「锁/IO/GC 精确事件 + 业务埋点 + 生产常开」选 JFR；要「CPU/wall/native 火焰图 + 快速热点定位」选 async-profiler**。两者可叠加：async-profiler 也能输出 .jfr 喂给 JMC。JDK 25 后 JFR 采样能力增强，但 native/内核混合栈仍是 async-profiler 的护城河。

---

## 4. 线程分析：jstack / Thread.print 输出怎么读

### 4.1 逐段解读

**结论**：`jcmd <pid> Thread.print`（等价 `jstack`）输出每个线程一段，**头部字段 + 状态行 + 栈帧 + 锁标注**四部分。读懂 nid 与锁标注是定位的关键。

```text
"order-worker-3" #45 prio=5 os_prio=0 tid=0x00007f8a1c0b2000 nid=0x3059 waiting for monitor entry [0x00007f89e8dfe000]
   java.lang.Thread.State: BLOCKED (on object monitor)
        at com.example.Transfer.transfer(Transfer.java:14)
        - waiting to lock <0x000000076ab62210> (a com.example.Account)
        - locked <0x000000076ab62208> (a com.example.Account)
        at com.example.Worker.run(Worker.java:30)
```

（输出为**示意**，地址/行号以实际为准。）

| 字段/行 | 含义 |
| --- | --- |
| `"order-worker-3" #45` | 线程名 + Java 层线程 id（`Thread.getId()`） |
| `prio=5 os_prio=0` | Java 优先级 / OS 优先级 |
| `tid=0x...` | JVM 内部线程结构地址（JavaThread*） |
| **`nid=0x3059`** | **native 线程 id，十六进制**——与 `top -Hp` 的十进制 tid 换算后对应（第 5 章的桥梁） |
| `waiting for monitor entry` | 头部描述：正等 synchronized 的 monitor |
| `java.lang.Thread.State: BLOCKED` | Java 层状态 |
| `- locked <地址>` | 该帧**已持有**的 monitor |
| `- waiting to lock <地址>` | 该帧**正在等待**的 monitor |
| `- parking to wait for <地址>` | 经 `LockSupport.park` 等待（AQS/ReentrantLock/Condition/队列） |

**实践**：**连续多份 dump 对比**是核心手法——间隔 5~10 秒抓 3 份，栈一直停同一帧的才是真卡住；单次 dump 只是快照，可能恰好路过。`Thread.print -l` 额外打印每线程的 `Locked ownable synchronizers` 清单，排查 ReentrantLock 必加。

### 4.2 Java 线程状态 ↔ OS 状态映射

**结论**：`Thread.State` 是 **Java 层语义**，与 OS 线程状态**不一一对应**——最大的坑是 **RUNNABLE 可能正在做 native IO（阻塞）**，OS 层面其实在睡眠。

| Thread.State | dump 头部 | OS 层面 | 典型场景 |
| --- | --- | --- | --- |
| RUNNABLE | `runnable` | 可能在跑，**也可能阻塞在 native IO** | 计算、`socketRead0`（显示 RUNNABLE 但在等网络） |
| BLOCKED | `waiting for monitor entry` | 挂起（futex） | 等 synchronized |
| WAITING | `in Object.wait()` / `parking` | 挂起 | `wait()`、`park()`、`take()` |
| TIMED_WAITING | 同上带超时 | 挂起 | `sleep(n)`、`wait(n)`、`poll(n)` |

**边界（高频追问）**：① 看到一片 RUNNABLE 别以为都在算——`socketRead0`/`epollWait` 都是 RUNNABLE，实际在等 IO，CPU 是闲的；② BLOCKED 专指等 **monitor**（synchronized），等 ReentrantLock 是 WAITING/TIMED_WAITING（parking），不是 BLOCKED；③ 线程状态映射的 OS 细节（R/S/D/futex）见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 与 [进程线程与 CPU 调度](../../../operating-system/process-thread-and-scheduling.md)。

### 4.3 死锁输出段怎么读

**结论**：jstack 末尾的 `Found one Java-level deadlock` 段是 JVM 在生成 dump 时做**环检测**的结果，按**对象地址**交叉配对 `waiting to lock` 与 `locked` 即可确认环。

```text
Found one Java-level deadlock:
=============================
"T2":
  waiting to lock monitor 0x... (object 0x000000076ab62208, a com.example.Account),
  which is held by "T1"
"T1":
  waiting to lock monitor 0x... (object 0x000000076ab62210, a com.example.Account),
  which is held by "T2"
Found 1 deadlock.
```

读法：T1 等的正是 T2 持有的，反之亦然，环成立。**monitor 死锁与 ownable synchronizer（ReentrantLock）死锁都能检出**。死锁的四条件、破解策略、`findDeadlockedThreads` 与 `findMonitorDeadlockedThreads` 的检测范围差异、活锁/饥饿的鉴别，全部归 [死锁与并发问题排查](../concurrency/deadlock-and-troubleshooting.md)，本文不重复——这里只强调：**死锁线程不耗 CPU**（BLOCKED/WAITING 挂起），所以「CPU 闲但请求全卡」才是死锁信号，「CPU 100%」要找自旋/GC/死循环（第 5 章）。

### 4.4 线程数暴涨排查

**结论**：线程数暴涨（逼近 `ulimit -u` 或耗尽虚拟内存）会抛 `OutOfMemoryError: unable to create new native thread`，**堆却是空的**。定位靠「按线程名分组统计」找出是谁在无限建线程。

```bash
# 按线程名前缀分组计数（示意）
jcmd 12345 Thread.print | grep '^"' | sed 's/-[0-9]*".*/"/' | sort | uniq -c | sort -rn | head
#  4096 "pool-
#   512 "http-nio-8080-exec-
#    64 "ForkJoinPool-
```

| 信号 | 指向 | 处理 |
| --- | --- | --- |
| `pool-N-thread-M` 暴涨 | 裸用 `Executors.newCachedThreadPool` 或反复 new 线程池 | 手工 ThreadPoolExecutor + 有界 + 复用 |
| 某业务线程名暴涨 | 每请求 new Thread / 未关闭的客户端 | 池化、复用连接 |
| 线程总数高但都 WAITING | 线程池 core 过大 / 队列堆积 | 调池参数、查下游 |

线程池参数、拒绝策略、队列堆积 OOM 的机制归 [线程池原理与工程实践](../concurrency/thread-pool.md)；`-Xss` 与 native 内存的关系见第 8 章。

### 4.5 虚拟线程 dump（JDK 21+）

**结论**：`Thread.print` 对虚拟线程的覆盖**随版本变化**，且「没有 nid」不等于「不会出现」——已挂载的虚拟线程本就以其**载体线程**的形式出现在 dump 里，只是没有独立的 OS 线程号。

| 版本 | `Thread.print`（jcmd）的虚拟线程覆盖 |
| --- | --- |
| JDK 21 | **不含虚拟线程**，只有平台线程 |
| JDK 25 | man page 表述为「Prints all threads」，实际覆盖有限，**未挂载的海量虚拟线程看不到** |
| JDK 26 | man page 明确「Print all platform threads, **and mounted virtual threads**, with stack traces」——只含**已挂载**的虚拟线程 |

要拿到**全部**虚拟线程（含未挂载的），用 `jcmd <pid> Thread.dump_to_file -format=json <file>` 导出新格式全量 dump；**JDK 25 起该 JSON dump 与 `HotSpotDiagnosticMXBean.dumpThreads` 都包含锁信息**（JDK-8356870）。线上虚拟线程动辄数十万时，`Thread.print` 只看到载体线程，**不能据此判断「没有虚拟线程」**。虚拟线程的 pinning、载体线程机制见 [虚拟线程与结构化并发](../concurrency/virtual-threads.md)。

---

## 5. CPU 飙高 SOP（核心）

### 5.1 四步定位：从进程到代码行

**结论**：标准链路是 **top 找进程 → top -Hp 找线程 → 十进制 tid 转十六进制 nid → jstack 按 nid 定位栈**，再按栈内容分流根因。这是面试必考场景题，也是实战第一反应。

```mermaid
flowchart TD
    A["top：找 CPU 高的 Java 进程 pid"] --> B["top -Hp pid：找 CPU 高的线程 tid"]
    B --> C["printf '%x' tid → 十六进制 nid"]
    C --> D["jstack pid | grep -A 30 'nid=0x...'"]
    D --> E{"连续多份 dump<br/>栈停在哪？"}
    E -- "业务代码同一帧" --> F["死循环 / 正则回溯 / 序列化<br/>审查算法与退出条件"]
    E -- "GC Thread / G1 / ZGC 线程名" --> G["jstat -gcutil 看 FGC 频率<br/>→ GC 日志（gc-tuning）"]
    E -- "CAS / 自旋帧，RUNNABLE 无进展" --> H["锁自旋 / 活锁<br/>-e lock 火焰图 + JFR"]
    E -- "CompilerThread" --> I["JIT 编译热点<br/>通常启动期短暂"]
    B -. "sy% 高 / 吞吐低" .-> J["pidstat -w 看上下文切换<br/>perf top 看内核符号"]
    F --> K["async-profiler -e cpu 火焰图坐实热点"]
```

```bash
top                          # ① 按 P 排序，找 Java 进程：PID=12345，%CPU=380
top -Hp 12345                # ② 展开线程，找 TID=12377，%CPU=99.8
printf '%x\n' 12377          # ③ 十进制 → 十六进制：3059
jstack 12345 | grep -A 30 'nid=0x3059'   # ④ 定位线程栈
```

**边界**：① macOS 没有 `top -Hp`，用 Arthas `thread -n 3`（7.2）或全量 dump 替代第②步；② 第④步要**连续抓多份**对比，单份可能恰好路过；③ 这一步只定位「哪个线程哪行代码」，**为什么热**要靠火焰图与代码审查。OS 层 top/pidstat/perf 的字段细节见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 第 2 章。

### 5.2 us 高 vs sy 高：先分流再深挖

**结论**：CPU 时间分用户态（us）与内核态（sy），**两者指向完全不同的根因**，混在一起查会走弯路。

| 分解 | 高了说明 | 下一步 |
| --- | --- | --- |
| **us 高** | 应用在算：业务代码 / JIT / GC 线程 | 火焰图找热点；区分业务线程 vs GC 线程（5.3） |
| **sy 高** | 内核态：syscall 多、上下文切换、锁、页错误 | `pidstat -w` 看自愿/非自愿切换、`perf top` 看内核符号、`strace -c` 看 syscall 排名 |

```bash
pidstat -w -p 12345 1     # cswch/s（自愿：等锁/IO）vs nvcswch/s（非自愿：被抢占）
vmstat 1                  # cs 列：每秒上下文切换
perf top -p 12345 -g      # 内核+用户态热点符号
```

**边界**：① 「CPU 高但吞吐低」+ sy 偏高 + cs 飙升，典型是**锁竞争**——大量线程在「短暂拿锁→阻塞→唤醒→再抢」间震荡，耗 CPU 的是自旋与切换，不是阻塞本身；② sy 高也可能是小包网络（每包一次 syscall）、频繁 mmap/页错误。OS 层 us/sy/wa/st 的完整判读见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 2.2。

### 5.3 GC 线程吃 CPU 的识别

**结论**：CPU 飙高不一定是业务代码——**频繁 GC 会让 GC 线程占满 CPU，业务线程反而在等**。识别靠「高 CPU 线程的名字」+ jstat 的 GC 频率。

```bash
jstat -gcutil 12345 1000 5   # 每秒一次共 5 次（示意）
#  S0     S1     E      O      M     CCS    YGC   YGCT    FGC   FGCT     CGC    CGCT     GCT
#  0.00  99.8  87.3   99.1  95.2  92.1    412   8.31     67  142.5      12    0.85   143.3
```

（`-gcutil` 的列随 JDK 与收集器变化：JDK 11+ 在 G1 下多出 `CCS`（压缩类空间）、`CGC`/`CGCT`（并发 GC 次数/耗时）等列，此处为面向排障的简化示意，完整列定义见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md) §3.5。）

| 信号 | 判读 |
| --- | --- |
| 高 CPU 线程名是 `GC Thread#`、`G1 Young RemSet`、`ZGC` 等 | GC 在抢 CPU |
| O（老年代）居高不下 + FGC 持续增长 | 内存问题伪装成 CPU 问题 |
| YGC 频繁但每次短 | 分配速率过高（年轻代太小或对象太多） |

**到这里就转 GC 日志（`-Xlog:gc*`）与堆分析**——GC 算法、参数调优、OOM 分类、Full GC 根因全部归 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)，G1/ZGC 机制见 [G1 收集器](g1-collector.md)、[ZGC 与 Shenandoah](zgc-and-shenandoah.md)。本文止步于「识别出是 GC 问题」。

### 5.4 火焰图看热点

**结论**：jstack 只能看「瞬间在哪」，**火焰图看「一段时间里谁最耗 CPU」**。两条路：OS 层 `perf record` 出系统级火焰图（含内核），JVM 层 async-profiler 出 Java 友好火焰图（含 JIT 符号）。

```bash
# OS 层（需 perf 权限与符号，JIT 代码需 perf map）
perf record -F 99 -g -p 12345 -- sleep 30
perf script | stackcollapse-perf.pl | flamegraph.pl > cpu.svg

# JVM 层（推荐，Java/native/kernel 同图）
asprof -e cpu -d 30 -f cpu.html 12345
```

火焰图读法与 async-profiler 原理见第 6 章；perf 的权限、`-F 99` 避锁步、帧指针/DWARF 等细节见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 2.6~2.7。

### 5.5 四个典型案例

| 案例 | dump/指标特征 | 根因与修复 |
| --- | --- | --- |
| **正则回溯** | 业务线程 RUNNABLE，栈停在 `java.util.regex.Pattern$...match`，多份 dump 同一帧 | 病态正则（嵌套量词）指数回溯；改写法/加超时/预编译 |
| **死循环** | 业务线程 RUNNABLE，栈停在循环体同一行，us 高 | 退出条件错误/并发修改；审查循环 |
| **频繁 Full GC** | 高 CPU 是 GC 线程，O 区 99%、FGC 一分钟几十次 | 内存泄漏/大对象/缓存无上限；转 gc-tuning |
| **锁自旋** | RUNNABLE 但栈在 CAS/重试路径，吞吐不涨、sy 偏高 | 高竞争原子类/活锁；`-e lock` 火焰图 + 随机退避 |

**边界**：正则回溯与死循环都表现为「业务线程 RUNNABLE 停同一帧」，区别要看栈帧具体方法；锁自旋的「RUNNABLE 无进展」要与「正常计算」区分——前者吞吐不涨、后者吞吐随 CPU 涨。活锁/饥饿的完整鉴别见 [死锁与并发问题排查](../concurrency/deadlock-and-troubleshooting.md) 第 3 章。

---

## 6. async-profiler 与火焰图（核心）

### 6.1 采样原理：perf_events + AsyncGetCallTrace

**结论**：async-profiler 是**低开销采样 profiler**，CPU 模式靠 **Linux perf_events 定时中断 + AsyncGetCallTrace（AGCT）走 Java 栈**，能在**非 safepoint** 处采样，从而避开 safepoint bias；它把 Java/native/kernel 栈合在一张火焰图里。当前稳定版 4.x（最新 4.6），3.x 起入口脚本 `asprof`（2.x 为 `profiler.sh`）。

**机制**：① perf_events 按固定频率（如 99Hz）向线程发信号；② 信号处理器里调 **AGCT** 拿 Java 栈——AGCT 是 HotSpot 的**非标准内部扩展**（不是标准 JVMTI），能在任意代码位置走栈；③ native/kernel 栈用帧指针/DWARF/VM-structs 展开；④ 折叠栈按前缀合并成火焰图。源码锚点：AGCT 实现在 HotSpot `src/hotspot/share/prims/forte.cpp`。

**边界/代价（高级必知）**：AGCT **不是公开 API**，OpenJDK 对它测试不足，**曾在小版本更新里被改坏**（JDK-8307549、JDK-8178287），极端情况**可能崩溃 JVM**。正因如此，async-profiler **4.2 起默认栈展开改为 VM Structs（`vm` 模式）**——直接读 HotSpot 内部结构复刻走栈逻辑，用 `setjmp/longjmp` 做崩溃保护，不再依赖 AGCT（见 6.6）。

### 6.2 safepoint bias：为什么「只在安全点采样」会漏热代码

**结论**：**只在 safepoint 采样的 profiler 会系统性漏掉热代码**——因为 JVM 只在特定位置（方法返回、循环回边等）设置 safepoint 轮询，**一段高频执行但内部没有 safepoint 轮询的代码（如 counted loop）永远采不到**，火焰图上凭空消失。这就是 safepoint bias。

**机制**：HotSpot 解析栈帧依赖的元数据**只在 safepoint 处保证有效**。传统 JVMTI `GetStackTrace` 要求目标停在 safepoint，于是采样器只能采到 safepoint 处的栈；一个跑了几百万次的紧凑循环若没有 safepoint 轮询，就完全不在样本里。AGCT 的价值正是**能在非 safepoint 走栈**，async-profiler 因此得名。

**为什么重要**：① 它解释了「为什么有些老 profiler 的火焰图看不到明明很热的循环」；② 它是 JFR 与 async-profiler 长期精度差异的根源——**JDK 25 的 JEP 518 Cooperative Sampling 正是为消除 JFR 的 safepoint bias 而生**（让目标在下一个 safepoint 自己走栈，但通过采样请求队列最小化偏差，见 3.7）。**追问：那 JFR 现在还有 bias 吗？** JEP 518 是纯实现变更（协作采样把走栈限制在 safepoint、同时降低偏差），本身不新增字段；标记「可能偏差」的 `biased` 字段属于 **JEP 509 的 `jdk.CPUTimeSample` 事件**，不属于 ExecutionSample。对 native 代码线程仍走旧异步路径。

### 6.3 四种事件：cpu / alloc / lock / wall

**结论**：async-profiler 不止 CPU，**四种事件覆盖「在算 / 在分配 / 在等锁 / 在等一切」**，选错事件会看不到问题。

| 事件 | 命令 | 统计什么 | 适用 |
| --- | --- | --- | --- |
| **cpu** | `asprof -e cpu -d 30 -f cpu.html <pid>` | on-CPU 采样（perf_events） | CPU 飙高、计算热点 |
| **alloc** | `asprof -e alloc -d 30 -f alloc.html <pid>` | 分配采样（JVMTI SampledObjectAlloc/TLAB） | 分配压力、GC 频繁 |
| **lock** | `asprof -e lock -d 30 -f lock.html <pid>` | 进入锁的**等待纳秒**，顶帧是锁类 | 锁竞争 |
| **wall** | `asprof -e wall -t -i 10ms -d 30 -f wall.html <pid>` | 墙钟等间隔采样，Running/Sleeping/Blocked 一视同仁 | **CPU 不高但请求慢** |

**边界（高频）**：① **cpu 火焰图不含阻塞时间**——等锁/IO/sleep 完全不在 on-CPU 图里，「CPU 不高但慢」必须用 **wall**；② `-e lock` 的计数是**等待进入锁的纳秒数**（不是次数），可用 `--lock 5ms` 设阈值；③ alloc 是采样不是全量，小分配可能漏；④ wall 对所有线程等间隔采样，线程极多时开销上升，用 `-t` 按线程分组。锁竞争与 off-CPU 的 OS 视角见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 2.8。

### 6.4 两种用法与输出格式

**结论**：async-profiler 支持**启动加载（-agentpath）**与**运行中 attach（asprof）**两种用法，输出火焰图 html / JFR / 折叠栈等。

```bash
# 用法一：启动即加载（适合压测/复现环境，从第一行代码就采）
java -agentpath:/path/libasyncProfiler.so=start,event=cpu,file=cpu.html ...

# 用法二：attach 到运行中进程（生产短时排障）
asprof -e cpu -d 30 -f cpu.html 12345
asprof -e wall -t -i 10ms -d 30 -f wall.html 12345
asprof -e alloc -d 30 -f alloc.html 12345
asprof -o jfr -d 30 -f rec.jfr 12345     # 输出 JFR，喂给 JMC
asprof stop 12345                         # 停止
```

| 输出格式 | 选项 | 用途 |
| --- | --- | --- |
| html 火焰图 | `-f x.html` | 交互可视化（默认） |
| JFR | `-o jfr` | JMC/IDE 分析 |
| 折叠栈 | `-o collapsed` | 喂 flamegraph.pl / 差分 |
| text/tree | `-o text`/`tree` | 命令行 |
| OTLP | `-o otlp`（4.0+） | OpenTelemetry profiles（写成 `otel` 会报错） |

**边界**：① attach 用法依赖 attach 机制（2.1），容器/权限问题同样适用；② perf_events 需要 `kernel.perf_event_paranoid` 权限，受限容器可能不可用，此时回退 `itimer`（`-e itimer`，精度略低）；③ Linux/macOS 支持，**无 Windows 构建**。

### 6.5 火焰图怎么读

**结论**：火焰图把成千上万调用栈按相同前缀合并，**x 轴是样本占比（不是时间顺序），y 轴是栈深度，宽度 = 该栈出现的样本数**。

读图四条规则：① 找最宽的**「平顶」**——函数自身宽、下面没有更宽子调用，就是热点；② 「窄而深」的分支通常是冷路径/错误处理，不值得优化；③ 颜色无语义（默认按模块随机着色）；④ **on-CPU 火焰图宽的总和 ≈ CPU 时间，不是墙钟**；同层按字母序排列，不表示先后。

```mermaid
flowchart BT
    ROOT["all / 100%"] --> APP["java / 70%"]
    ROOT --> KERN["kernel / 20%"]
    ROOT --> GC["GC / 10%"]
    APP --> SVC["OrderService.handle / 70%"]
    SVC --> JSON["Jackson.serialize / 45%"]
    SVC --> REGEX["Pattern.match / 25%"]
    KERN --> FUTEX["futex / 12%"]
    KERN --> SYSCALL["syscall / 8%"]
```

（数值仅示意，各层加总保持一致：ROOT 100 = java 70 + kernel 20 + GC 10，SVC 70 = Jackson 45 + Pattern 25，kernel 20 = futex 12 + syscall 8；真实图中框宽与占比成正比。）**追问：火焰图 x 轴是时间吗？** 不是——是样本占比，左右顺序无时间含义；这是最高频的读图误区。火焰图的通用读法与 perf 版本见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 2.7。

### 6.6 4.x 演进：VM Structs 默认与 nativemem

**结论**：async-profiler 4.x 有两个影响排查能力的关键演进。

| 版本 | 变化 | 意义 |
| --- | --- | --- |
| 4.0 | 新增 **nativemem** 模式 | 追踪 malloc/free（含 native 库），显示「分配了但没释放」的内存——**补 NMT 不追踪 JNI 的盲区**（8.3） |
| 4.0 | OTLP 输出、interactive heatmap | 接入 OpenTelemetry |
| 4.2 | **默认栈展开改为 VM Structs（vm）** | 不再依赖不稳定的 AGCT，崩溃保护更稳；`--cstack fp\|dwarf\|vm\|vmx\|no` 可选 |

`--cstack` 各模式：`fp`（帧指针，需 `-fno-omit-frame-pointer`）、`dwarf`（.eh_frame 展开，优化代码也可靠但稍慢）、`vm`（读 HotSpot 内部结构，4.2+ 默认，崩溃保护）、`vmx`（expert，Java/native 交错混合栈）、`no`（不采 native 栈）。

**边界**：vm 模式依赖 HotSpot 内部结构，**跨 JDK 版本要回归验证**；nativemem 有额外开销，短时排障用。AGCT 的历史问题（JDK-8307549 等）正是推动 vm 模式的动因——这是「为什么 async-profiler 不再单纯依赖 AGCT」的准确答案。

### 6.7 vs JFR 方法 profiling 的取舍

**结论**：两者都能出方法热点，取舍看「要不要 native/内核栈、要不要常开、要不要业务事件」。

| 场景 | 首选 | 理由 |
| --- | --- | --- |
| 生产常开 + 锁/IO/GC 精确事件 + 业务埋点 | JFR | 事件模型 + <1% + 自定义事件 |
| CPU 热点快速定位 + native/内核混合栈 | async-profiler | perf_events + 混合栈火焰图 |
| CPU 不高但慢（阻塞型） | async-profiler `-e wall` | JFR 锁事件有阈值，wall 全采 |
| 分配热点 | 两者皆可 | JFR ObjectAllocationSample / async-profiler alloc |
| JDK 25 想要更准的 CPU 采样 | JFR JEP 509（实验）或 async-profiler | 两者都按 CPU 时间采样 |

**一句话**：JFR 是「带采样能力的类型化事件框架」，async-profiler 是「纯采样火焰图工具」；**不是替代关系而是互补**，async-profiler 还能输出 .jfr 汇入 JMC 统一分析。

---

## 7. Arthas 在线诊断

### 7.1 定位与 attach 原理

**结论**：Arthas 是阿里开源的**在线交互诊断工具**，核心价值是「**不重启、不改代码就能看线上正在跑什么**」。当前稳定版 4.3.x（4.x 支持 JDK 8~25）。它通过 **Dynamic Attach**（2.1）连上目标，再用 **Instrumentation + ASM（bytekit）retransform 字节码**实现 watch/trace 等增强。

**机制**：`watch`/`trace`/`monitor` 不是「读快照」，而是**真的改写了目标方法的字节码**（在方法前后插入探针），通过 `Instrumentation.retransformClasses` 热替换。这决定了它的开销与风险（7.5）。`dashboard`/`thread`/`jad`/`sc` 等只读命令则不改字节码。

### 7.2 dashboard 与 thread

**结论**：`dashboard` 是实时总览（线程/内存/GC），`thread` 是线程分析——**`thread -n 3` 等价于把第 5 章的 CPU SOP 自动化**。

```bash
dashboard                  # 实时：线程状态/内存/GC 计数，按 q 退出
thread -n 3 -i 1000        # 采样 1000ms 内最忙的 3 个线程并打印栈（CPU 飙高首选）
thread -b                  # 找「持有锁且阻塞了别人」的元凶线程
thread --state BLOCKED     # 只看 BLOCKED
thread 45                  # 指定线程 id 的栈
```

两个必须知道的机制细节（官方口径）：① `thread -n` 的 cpuUsage 是**两次采样 `ThreadMXBean#getThreadCpuTime` 的增量 / 采样间隔**（默认 200ms，`-i` 可调），栈在第二次采样末尾抓取，**不保证整个区间都在执行该栈**，建议 `-i 1000` 起步；② **`thread -b` 只支持找 synchronized 阻塞的线程，j.u.c.Lock 不支持**——ReentrantLock 卡死要靠 dump 的 `parking to wait for` + ownable synchronizers 人工配对，或 JFR `jdk.ThreadPark`。

### 7.3 jad / watch / trace：确认代码与定位慢方法

**结论**：`jad` 反编译确认线上代码版本，`watch` 看方法入参/返回值/异常，`trace` 看调用链各段耗时——**三者是「线上不能重启加日志」时的核心手段**。

```bash
jad com.example.OrderService              # 反编译，确认线上跑的是哪个版本（排查 jar 冲突/发布未生效）
sc -d com.example.OrderService            # 类从哪个 jar/classloader 加载
watch com.example.OrderService query '{params, returnObj, throwExp}' -x 2 -n 5
trace com.example.OrderService query '#cost > 100' -n 5   # 只抓耗时>100ms 的调用链
stack com.example.OrderService query      # 谁调用了这个方法
monitor -c 5 com.example.OrderService query   # 每 5 秒统计 QPS/RT/成功率
```

| 命令 | 看什么 | 关键选项 |
| --- | --- | --- |
| watch | 入参/返回值/异常/调用前后 | `-x` 展开深度、`-n` 次数、条件表达式、`-b`/`-s` 前后 |
| trace | 调用链每段耗时 | `'#cost > 100'` 条件过滤、`-n` 限次 |
| stack | 反向调用栈 | 条件表达式 |
| monitor | QPS/RT/成功率统计 | `-c` 统计周期 |

**边界（生产必知）**：① watch/trace **改字节码**，有开销，**务必加条件表达式 + `-n` 限次**，不要无条件全量抓；② `-x` 展开深度越大、对象越大，`toString` 越慢——**watch 一个大集合的 returnObj 可能直接拖慢业务**（7.5）；③ trace 默认只展开一层 JDK 方法，`--skipJDKMethod false` 可展开但开销更大。

### 7.4 profiler / heapdump / vmtool

```bash
profiler start -e cpu          # 内置 async-profiler（Arthas 4.2 起内置 4.4）
profiler stop --format html    # 出火焰图
heapdump /tmp/heap.hprof       # 堆 dump（等价 jmap，触发 Full GC）→ 分析见 gc-tuning
vmtool --action getInstances --className com.example.OrderService --limit 5   # 拿堆里实例
vmtool --action forceGc        # 强制 GC
ognl '@com.example.Config@INSTANCE.timeout'   # 读静态字段/调方法
retransform /tmp/Fix.class     # 热替换 class（应急，慎用）
reset                          # 还原所有增强过的类
stop                           # 关闭 Arthas server（彻底退出）
```

**边界**：① `profiler` 就是内置 async-profiler，原理与限制同第 6 章；② `heapdump` 触发 Full GC + 写盘停顿，高峰期慎用；③ `vmtool getInstances` 遍历堆找实例，**大堆有开销**；④ `retransform` 热替换是应急手段，不能改方法签名/加字段，且要 `reset` 还原；⑤ **退出用 `stop` 而非 `exit`**——`exit` 只断当前连接，Arthas server 仍 attach 在目标上。

### 7.5 生产风险与边界

**结论**：Arthas 是「观察者」，官方承诺**不 suspend 业务线程**，但「不暂停」≠「零开销」。风险集中在字节码增强与对象渲染。

| 风险 | 机制 | 规避 |
| --- | --- | --- |
| watch/trace 增强开销 | retransform 改字节码，每次调用过探针 | 条件表达式 + `-n` 限次 + 用完 `reset`/`stop` |
| 大对象 toString 拖慢业务 | `-x` 深度展开触发递归 toString | 限制 `-x`、只取需要的字段、避免 watch 大集合 |
| 高频方法增强 | 热点方法每次调用都过探针 | 避免对超高频方法无条件 trace |
| 增强残留 | 退出未 reset，探针仍在 | `reset` 还原、`stop` 彻底退出 |
| attach 本身 | 起线程 + 加载 agent | 同 2.2 的身份/命名空间限制 |

**追问：Arthas 会像 IDE debug 那样挂起线程吗？** 不会——它不 suspend 线程，这是它能在生产用的前提；但字节码增强和对象渲染的开销真实存在，「能在线用」不等于「随便用」。

### 7.6 什么时候用 Arthas 而不是重启加日志

**结论**：Arthas 的适用判据是「**问题不可复现 / 重启会销毁现场 / 加日志要走发布流程太慢**」。

| 场景 | 用 Arthas | 理由 |
| --- | --- | --- |
| 偶发脏数据，重启就消失 | watch 抓入参/返回值 | 现场不可复现 |
| 怀疑线上代码不是预期版本 | jad + sc | 确认 jar 冲突/发布未生效 |
| 某接口慢但不知慢在哪段 | trace '#cost>100' | 无需加日志重新发布 |
| 线程卡死要立刻看栈 | thread -b / thread -n | 比重启快 |
| 稳定可复现的性能问题 | 优先 JFR/async-profiler + 压测 | Arthas 增强开销不适合长期 |

**边界**：Arthas 适合「**短时、 targeted、交互式**」排查；**长期常态监控用 JFR/指标，不用 Arthas 常开 watch**。需要团队规范：生产用 Arthas 要登记、限时、用完 reset/stop。

---

## 8. NMT 与堆外/native 内存排查

### 8.1 RSS 与 Java 堆的差值构成

**结论**：Java 进程 RSS 远大于 `-Xmx` 是**常态而非异常**——堆只是进程内存的一部分。`-Xmx4g` 的进程 RSS 6~8GB 很常见。差值由这些构成：

| 组成 | 说明 | 观测 |
| --- | --- | --- |
| Java 堆 | -Xmx 限定 | jcmd GC.heap_info |
| 元空间 Metaspace | 类元数据， native | NMT Class 段、VM.metaspace |
| 线程栈 | 每线程 -Xss（默认 1MB 量级）× 线程数 | NMT Thread 段 |
| Code Cache | JIT 编译产物 | NMT Code 段、Compiler.codecache |
| 直接内存 Direct Buffer | NIO/Netty 堆外 | BufferPoolMXBean、NMT Internal |
| GC 结构 | 卡表/记忆集/标记位图等 | NMT GC 段 |
| native 库 / JNI | 第三方 native 分配 | **NMT 看不到**（8.3），pmap/smaps |
| glibc malloc arena | 分配器碎片 | MALLOC_ARENA_MAX（8.4） |
| 页表 / 共享库 | OS 层 | smaps_rollup |

容器里「堆没满但 OOMKilled（退出码 137）」就是这些叠加超过 cgroup limit——容器内存预算与 `-Xmx` 比例见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md) 容器节；RSS/PSS/页表的 OS 视角见 [虚拟内存与分页](../../../operating-system/virtual-memory-and-paging.md) 与 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 3.3。

### 8.2 NMT 开启与 baseline diff

**结论**：NMT（Native Memory Tracking）是 HotSpot 内置的 **native 内存分类追踪**，按子系统统计 reserved/committed，**baseline + diff 是定位 JVM 内部 native 泄漏的标准手法**。

```bash
# 启动开启（summary 够用，detail 记分配栈）
java -XX:NativeMemoryTracking=summary ...
java -XX:NativeMemoryTracking=detail ...

jcmd 12345 VM.native_memory summary       # 分类汇总
jcmd 12345 VM.native_memory baseline      # 设基线（预热后）
jcmd 12345 VM.native_memory summary.diff  # 与基线的差值（找增长）
jcmd 12345 VM.native_memory detail.diff   # 带分配栈的差值
```

输出按类别（示意）：`Java Heap`、`Class`（含 Metadata + Class space）、`Thread`（含 stack）、`Code`、`GC`、`Compiler`、`Internal`、`Symbol`、`Native Memory Tracking`、`Arena Chunk` 等，每类给 reserved/committed。

**边界/代价（已核验官方口径）**：① **开启 NMT 有 5%~10% 性能下降**，且每个 malloc 加 2 个机器字的 header；② **只有 committed 是真正占用的**，reserved 是预留地址空间（64 位下几乎无限），看增长看 committed；③ detail 比 summary 开销更大（记分配栈 + 哈希表）；④ NMT 默认关闭，**不能运行中开启**，必须启动时加 flag。

### 8.3 NMT 的边界：不追踪 JNI / 第三方 native

**结论（高频追问）**：**NMT 只追踪 HotSpot VM 自身的内存分配，不追踪非 JVM 代码（第三方 native 库 / JNI）的分配，也不追踪内存映射文件**。所以「RSS 涨但 NMT committed 不涨」恰恰指向 **JNI/native 库泄漏**——这不是 NMT 失效，是它的设计边界。

| 泄漏位置 | NMT 能看到吗 | 用什么 |
| --- | --- | --- |
| HotSpot 内部（元空间/线程栈/Code/GC 结构） | 能 | NMT summary.diff |
| Direct ByteBuffer（JVM 管理） | 能（Internal 段） | NMT + BufferPoolMXBean |
| JNI / 第三方 native 库 malloc | **不能** | pmap/smaps 差分、async-profiler nativemem |
| 内存映射文件 | 不能 | pmap/smaps |

**机制**：NMT 钩住 HotSpot 的 `os::malloc/free` 与 `mmap/munmap` 做记账；native 库自己的 malloc 不经过这些钩子，JVM 无从知晓。**你的依赖库可能替你调 JNI**（如 zip/Inflater、加解密、图像处理），不需要你自己写 JNI 也会踩到这个盲区。

### 8.4 native 泄漏典型源

| 源 | 机制 | 排查/修复 |
| --- | --- | --- |
| **Inflater/Deflater 未 end()** | zlib native 内存，未 end 时依赖 GC/Cleaner 兜底，回收滞后 | try-with-resources / finally end()；zlib 的 malloc 不走 `os::malloc` 钩子，**NMT 通常看不到**，靠 RSS/smaps 差分或 async-profiler nativemem 定位 |
| **JNI 未释放** | native 库 malloc 后没 free | NMT 看不到，async-profiler nativemem / smaps 差分 |
| **Unsafe.allocateMemory** | 手动堆外分配，需 freeMemory | 代码审查配对；NMT 部分可见 |
| **glibc malloc arena 碎片** | 多线程每线程独立 arena，释放不归还 OS | `MALLOC_ARENA_MAX=2`、`malloc_trim(0)`；**这是分配器策略不是泄漏** |
| **Netty ByteBuf 未 release** | 引用计数堆外内存泄漏 | leakDetection（8.5） |

**边界**：glibc arena 问题表现为「RSS 高但没泄漏」——释放的内存留在 arena 不归还 OS，`MALLOC_ARENA_MAX`（64 位默认约 8×核数）限制 arena 数可缓解。这与真泄漏的判据不同：**真泄漏是无流量增长时单调涨、回收后不回落**。OS 层 malloc/arena 细节见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 3.7。

### 8.5 直接内存观察：BufferPoolMXBean 与 Netty leakDetection

**结论**：直接内存（Direct Buffer）有两条观察路径——**JMX 的 BufferPoolMXBean 看总量趋势，Netty leakDetection 定位未释放的 ByteBuf**。

```java
// java.lang.management.BufferPoolMXBean（JDK 7+）
for (BufferPoolMXBean pool : ManagementFactory.getPlatformMXBeans(BufferPoolMXBean.class)) {
    // pool.getName(): "direct" / "mapped"
    System.out.println(pool.getName() + " count=" + pool.getCount()
        + " used=" + pool.getMemoryUsed() + " capacity=" + pool.getTotalCapacity());
}
```

```bash
# Netty 泄漏检测级别（默认 SIMPLE）
-Dio.netty.leakDetection.level=ADVANCED    # 采样记录访问栈
-Dio.netty.leakDetection.level=PARANOID    # 全量记录，开销大，仅复现环境
```

| 级别 | 行为 | 用途 |
| --- | --- | --- |
| DISABLED | 关闭 | — |
| SIMPLE（默认） | 采样报告是否泄漏 | 生产 |
| ADVANCED | 采样 + 记录访问栈 | 定位 |
| PARANOID | 全量 + 栈 | 复现环境 |

**边界**：① BufferPoolMXBean 只统计 JVM 管理的 direct/mapped buffer，**Netty 自己管理的堆外（PooledByteBufAllocator）不一定全计入**，要结合 NMT Internal 与 Netty 指标；② `-XX:MaxDirectMemorySize` 限定直接内存上限，超限抛 `OutOfMemoryError`——JDK 8/11 旧消息为 `Direct buffer memory`，JDK 17+ 新消息为 `Cannot reserve ... bytes of direct buffer memory`；③ PARANOID 开销大，生产别开。直接内存 OOM 分类见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

### 8.6 pmap/smaps 与 async-profiler nativemem

**结论**：NMT 看不到 native 库泄漏时，用 **OS 层映射差分**定位「哪段 mapping 在涨」，再用 **async-profiler nativemem（4.0+）**抓「分配了没释放」的栈。

```bash
pmap -x 12345 | sort -k3 -rn | head     # 按 RSS 排序看映射
# 两次 /proc/12345/smaps 差分，找增长的匿名映射
asprof -e nativemem -d 60 -f nativemem.html 12345   # 追踪 malloc/free，显示未释放
```

**边界**：① pmap/smaps 是 OS 视角，看得到所有映射但**不知道是哪行 Java 代码分配的**；② nativemem 补上「Java 栈 + 未释放」这一环，但有开销，短时用；③ 三者接力：NMT 排除 JVM 内部 → smaps 定位 mapping → nativemem 抓分配栈。OS 层 smaps/泄漏工具（heaptrack/jemalloc prof）见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 3.7。

---

## 9. 其他典型 SOP（简表 + 关键命令）

### 9.1 接口 RT 突增

**结论**：RT 突增先分「**本机慢还是下游慢**」，再分「**计算慢还是等待慢**」。

| 步骤 | 工具 | 判读 |
| --- | --- | --- |
| ① 定位慢方法 | Arthas `trace '#cost>100'` / JFR Method Timing（JDK 25） | 哪段耗时 |
| ② 看是否 GC | jstat -gcutil、JFR GC 事件 | 暂停与 RT 尖峰同周期 → GC |
| ③ 看是否锁 | JFR JavaMonitorEnter/ThreadPark、`-e lock` | 等待型 → 锁竞争 |
| ④ 看是否下游 | trace 展开 RPC/SQL 段、调用链 | 下游慢 → 熔断/超时 |
| ⑤ 看是否 safepoint | `-Xlog:safepoint` | TTSP 长（9.2） |

「CPU 不高但 P99 高」优先 off-CPU 思路（锁/IO/下游/调度），见 [Linux 性能排查实战](../../../operating-system/linux-performance-troubleshooting.md) 2.8；分布式调用链见 [分布式追踪](../../../distributed-systems/distributed-tracing.md)。

### 9.2 频繁 safepoint / TTSP 长

**结论**：safepoint 是「所有线程停下来让 VM 做操作」的点，**TTSP（Time To Safepoint）= 从发起同步到所有线程到达的耗时**，长 TTSP 会放大所有请求的尾延迟。

```bash
-Xlog:safepoint*=debug          # 统一日志（JDK 9+），输出含 "Reaching safepoint: <ns> ns"
-XX:+SafepointTimeout -XX:SafepointTimeoutDelay=100   # 找出超时未到达的线程
```

| TTSP 长的典型原因 | 机制 |
| --- | --- |
| counted loop 无 safepoint 轮询 | 长循环内不检查 safepoint，迟迟不到达 |
| 大数组 copy / 大块 native | 长时间不可中断 |
| JNI critical region | GetPrimitiveArrayCritical 期间禁止 safepoint |
| 突发大量 Thread.start | 争 Threads_lock 延迟同步（JDK-8340547，JDK 21.0.9/24 修复） |

**边界**：① `-XX:+AbortVMOnSafepointTimeout` 能抓栈但**会崩溃进程，生产禁用**；② JFR 有 safepoint 相关事件（如 `jdk.TimeToSafepoint`）辅助定位；③ safepoint 与 GC 的关系、轮询机制见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)。日志里 `Reaching safepoint` 是到达耗时，`At safepoint` 是操作本身耗时，两者要分开看。

### 9.3 Code Cache 满

**结论**：Code Cache 存 JIT 编译产物，**满了会禁用编译、性能退回解释执行**，日志出现 `CodeCache is full. Compiler has been disabled`。

```bash
jcmd 12345 Compiler.codecache    # 布局与边界（JDK 9+ 分段：non-nmethods/profiled/non-profiled）
jcmd 12345 Compiler.codelist     # 已编译方法
jstat -compiler 12345            # 编译计数
```

| 信号 | 处理 |
| --- | --- |
| Code Cache 使用率逼近 ReservedCodeCacheSize | 调大 `-XX:ReservedCodeCacheSize`（默认 240MB 量级） |
| 大量方法被反优化/重编译 | 查 JIT 日志，见 jit 专题 |
| 编译被禁用 | 扩 Code Cache + 重启 |

JIT 编译层级、反优化、分段 Code Cache 机制见 [JIT 编译与优化](jit-compilation-and-optimizations.md)；执行引擎见 [字节码与执行引擎](bytecode-and-execution-engine.md)。

### 9.4 元空间增长

**结论**：元空间（Metaspace）存类元数据，**持续涨不回落通常是类加载器泄漏**（热部署、动态代理、OSGi、反复生成类）。

```bash
jcmd 12345 VM.classloader_stats   # 各 ClassLoader 加载类数（找异常多的）
jcmd 12345 VM.classloaders        # 类加载器层级
jcmd 12345 VM.metaspace           # 元空间统计（JDK 25 起从 GC 日志移来）
jstat -class 12345 1000           # 类加载/卸载计数趋势
```

| 信号 | 指向 |
| --- | --- |
| 某 ClassLoader 加载类数异常多 | 动态类生成泄漏（CGLIB/Groovy/反射） |
| 类只加载不卸载 | 类加载器被引用无法回收 |
| Metaspace 逼近 MaxMetaspaceSize | 调大上限 + 查泄漏 |

**版本注意**：元空间排查的主命令是 `VM.metaspace` / `VM.classloader_stats` / `VM.classloaders`（上面的三行）；`GC.class_stats` 是**旧版/需诊断选项**的命令——JDK 14 起已 deprecated（JDK-8235335，需 `-XX:+UnlockDiagnosticVMOptions`，Impact High），**JDK 25 的 jcmd man page 已不再列出**，不要把它当第一手命令。类加载机制、双亲委派、类卸载条件见 [类加载与链接](class-loading-and-linking.md)；元空间在内存区域中的位置见 [内存区域与对象布局](memory-areas-and-object-layout.md)。

---

## 10. 高频追问集

**Q1：jstack 为什么有时卡住？怎么办？**
期望答案：attach 握手要目标响应 SIGQUIT 并起 AttachListener，目标若卡在长 safepoint、信号被屏蔽或负载极高就会超时。可用 `jstack -F`（强制模式，走 SA/ptrace，**会冻结目标**）或 `jhsdb jstack`；容器里还要排除 PID/mount namespace 问题（JDK-8179498）。

**Q2：JFR 和 async-profiler 怎么选？**
期望答案：JFR 是类型化事件框架（锁/IO/GC 近全量 + 阈值过滤 + 自定义业务事件 + <1% 常开），方法 profiling 部分是采样；async-profiler 是纯采样火焰图，强在 CPU/wall/native/内核混合栈。要精确事件与常开选 JFR，要快速热点与混合栈选 async-profiler，两者互补（async-profiler 可输出 .jfr）。JDK 25 的 JEP 518/509 让 JFR 采样更准。

**Q3：火焰图 x 轴是什么？是时间吗？**
期望答案：不是时间，是**样本占比**；y 轴是栈深度，宽度 = 样本数，同层按字母序无时间含义。找最宽的「平顶」就是热点；on-CPU 图不含阻塞时间。

**Q4：attach 失败的常见原因？**
期望答案：不同用户/组（jcmd 要求同 effective uid/gid）、`-XX:+DisableAttachMechanism`、容器 PID/mount namespace 隔离、目标长 safepoint 无响应、/tmp 不可写、非 HotSpot。注意 jps/jstat 走 perf counter 不受 DisableAttachMechanism 影响。

**Q5：NMT 为什么查不出 JNI 内部泄漏？**
期望答案：NMT 只钩 HotSpot 自身的 malloc/mmap 记账，第三方 native 库/JNI 的 malloc 不经过这些钩子，设计上看不到。「RSS 涨但 NMT committed 不涨」正指向 native 库泄漏，用 pmap/smaps 差分 + async-profiler nativemem（4.0+）抓未释放栈。

**Q6：生产开 Arthas watch 有什么风险？**
期望答案：watch/trace 通过 retransform 改字节码，每次调用过探针有开销；`-x` 深度展开大对象触发递归 toString 可能拖慢业务。规避：条件表达式 + `-n` 限次 + 限制 `-x` + 用完 reset/stop。Arthas 不 suspend 线程，但「不暂停」≠「零开销」。

**Q7：us 高和 sy 高分别查什么？**
期望答案：us 高查业务计算/JIT/GC 线程（火焰图、jstat 区分 GC）；sy 高查 syscall/上下文切换/锁/页错误（pidstat -w 看自愿/非自愿切换、perf top 看内核符号、strace -c 看 syscall 排名）。「CPU 高但吞吐低 + sy 高 + cs 飙升」典型是锁竞争。

**Q8：什么是 safepoint bias？为什么重要？**
期望答案：只在 safepoint 采样的 profiler 会漏掉「高频执行但内部无 safepoint 轮询」的代码（如 counted loop），火焰图凭空消失热代码。AGCT 能在非 safepoint 走栈所以 async-profiler 避开它；JDK 25 JEP 518 用 cooperative sampling 让 JFR 也最小化 bias。

**Q9：jcmd 和 jmap/jstack/jinfo 什么关系？JDK 9 删了它们吗？**
期望答案：jcmd 是推荐统一入口。JDK 9 **没有删除** jmap/jstack/jinfo，而是把 SA（core dump/强制）能力收进 jhsdb；attach 版本保留但标记 experimental/unsupported。core dump 用 jhsdb jinfo/jmap/jstack，日常用 jcmd。

**Q10：GC.heap_dump 默认会触发 Full GC 吗？**
期望答案：会。`jcmd GC.heap_dump` 默认先请求 Full GC 再 dump（只含存活对象）；加 `-all` 才不触发 Full GC 且包含不可达对象。Impact High，大堆高峰期慎用，尽量摘流量后做。

**Q11：AsyncGetCallTrace 是标准 JVMTI 吗？为什么 async-profiler 4.2 改默认栈展开？**
期望答案：不是，AGCT 是 HotSpot 非标准内部扩展，测试不足、曾在小版本被改坏（JDK-8307549）、极端可崩溃 JVM。4.2 起默认改 VM Structs（vm 模式），读内部结构复刻走栈 + setjmp/longjmp 崩溃保护，更稳。

**Q12：RSS 远大于 -Xmx 是泄漏吗？**
期望答案：不一定。RSS = 堆 + 元空间 + 线程栈 + Code Cache + 直接内存 + GC 结构 + native 库 + glibc arena + 页表。先 NMT summary.diff 看 JVM 内部，再 smaps/nativemem 看 native；判据是「无流量增长时单调涨、回收后不回落」，glibc arena 碎片是分配器策略不是泄漏。

---

## 11. 参考资料

官方文档：

- jcmd man page（JDK 25，命令清单与 Impact、GC.heap_dump 默认 Full GC、同 uid/gid 要求）：<https://docs.oracle.com/en/java/javase/25/docs/specs/man/jcmd.html>
- jhsdb / jstack / jmap / jinfo man page 与 Troubleshooting Tools（experimental 标注、core file 用 jhsdb）：<https://docs.oracle.com/en/java/javase/25/docs/specs/man/jhsdb.html>、<https://docs.oracle.com/en/java/javase/11/tools/troubleshooting-tools-and-commands.html>
- HotSpot Serviceability（Dynamic Attach 机制：.attach_pid + SIGQUIT + UNIX socket）：<https://openjdk.org/groups/hotspot/docs/Serviceability.html>
- JDK-8179498（attach 容器 PID/mount namespace 感知，NSpid + /proc/pid/root）：<https://bugs.java.com/bugdatabase/view_bug?bug_id=JDK-8179498>
- JEP 328 Flight Recorder（JDK 11，≤1% 开销指标）：<https://openjdk.org/jeps/328>
- JEP 349 JFR Event Streaming（JDK 14，RecordingStream）：<https://openjdk.org/jeps/349>
- JEP 509 JFR CPU-Time Profiling（JDK 25，Experimental，jdk.CPUTimeSample）：<https://openjdk.org/jeps/509>
- JEP 518 JFR Cooperative Sampling（JDK 25，safepoint 走栈最小化 bias）：<https://openjdk.org/jeps/518>
- JEP 520 JFR Method Timing & Tracing（JDK 25，字节码插桩）：<https://openjdk.org/jeps/520>
- Oracle Troubleshooting Guide · Native Memory Tracking（5%~10% 开销、2 字 header、不追踪非 JVM 代码、baseline/diff）：<https://docs.oracle.com/en/java/javase/17/troubleshoot/diagnostic-tools.html>
- JDK-8235335（GC.class_stats JDK 14 废弃）：<https://bugs.openjdk.org/browse/JDK-8235335>
- JDK 25 Release Notes（Thread.dump_to_file 含锁信息 JDK-8356870、@Contextual JDK-8356698、元空间信息移到 VM.metaspace JDK-8356848）：<https://www.oracle.com/java/technologies/javase/25-relnote-issues.html>
- Arthas 官方文档（thread -n/-b、watch/trace、profiler、4.x 支持 JDK 8~25）：<https://arthas.aliyun.com/doc/>
- async-profiler 仓库与文档（ProfilingModes、StackWalkingModes：4.2 默认 vm、AGCT 问题 JDK-8307549/JDK-8178287）：<https://github.com/async-profiler/async-profiler>、<https://github.com/async-profiler/async-profiler/blob/master/docs/StackWalkingModes.md>
- Eclipse MAT（1.17.0，运行需 Java 21）：<https://eclipse.dev/mat/download/>
- JDK Mission Control 9 Release Notes（9.1.x，运行需 JDK 17+）：<https://www.oracle.com/java/technologies/javase/jmc9-release-notes.html>
- BufferPoolMXBean javadoc：<https://docs.oracle.com/en/java/javase/25/docs/api/java.management/java/lang/management/BufferPoolMXBean.html>

源码锚点（OpenJDK，已对照核验）：

- `com.sun.tools.attach.VirtualMachine#attach`、`sun.tools.attach.LinuxVirtualMachine`（`src/jdk.attach/linux/classes/sun/tools/attach/LinuxVirtualMachine.java`）——客户端 attach
- `AttachListener::init` / `is_init_trigger`（`src/hotspot/os/linux/attachListener_linux.cpp`）、`signal_thread_entry`（`src/hotspot/share/runtime/os.cpp`）、`DisableAttachMechanism`（`globals.hpp`）——目标侧 attach
- `JfrRecorder` / `JfrRecorderService`（`src/hotspot/share/jfr/recorder/`）、`jdk.jfr.Recording` / `jdk.jfr.Event` / `jdk.jfr.consumer.RecordingStream`、`default.jfc` / `profile.jfc`（`src/jdk.jfr/share/conf/jfr/`）——JFR
- `AsyncGetCallTrace`（HotSpot 非标准扩展，`src/hotspot/share/prims/forte.cpp`）——async-profiler 走栈
- `diagnosticCommand.hpp`（GC.class_stats 废弃标注）、`VM.classloader_stats` / `VM.metaspace` 诊断命令——jcmd
- `java.lang.management.BufferPoolMXBean`（direct/mapped 池统计）

未验证项说明：① 文中命令输出片段（jstack/jstat/NMT/火焰图百分比）均为**示意**，格式依据官方文档与工具惯例构造，未逐条实机采集；② jcmd 精确引入版本（通常记为 JDK 7u4）与 jmap `-heap` 选项移除的确切版本，本文按「JDK 7 起提供 / JDK 9 SA 能力归 jhsdb」表述，个别 minor 版本归属建议主会话再核；③ async-profiler alloc 模式底层（JVMTI SampledObjectAlloc/TLAB 采样）与 JFR `jdk.TimeToSafepoint` 事件的确切引入版本未逐条核验，按官方文档与社区口径表述；④ AGCT 实现文件路径 `forte.cpp` 为 OpenJDK 惯例位置，函数存在性已由 async-profiler 官方文档佐证。

---

## 附：一页速记

**地基**
1. attach = 客户端建 `.attach_pid<pid>` + 发 SIGQUIT → 目标起 AttachListener → 建 `.java_pid<pid>` UNIX socket → connect 通信。
2. attach 失败四类：不同用户、DisableAttachMechanism、容器 namespace、目标长 safepoint。jps/jstat 走 hsperfdata 不受 attach 禁用影响。
3. jcmd 是推荐入口；JDK 9 把 SA 能力收进 jhsdb，jmap/jstack/jinfo 未删但 experimental；core dump 用 jhsdb。

**JFR**
4. 事件框架（duration/instant/sampled/periodic），线程本地无锁缓冲 + 常量池；default <1% 可常开，profile <2%。
5. 锁事件阈值 20ms，「看不到竞争」≠「没有竞争」；JEP 349（JDK 14）RecordingStream 实时消费。
6. JDK 25：JEP 518 cooperative sampling 降 bias、JEP 509 CPU-time 采样（实验/Linux）、JEP 520 方法计时插桩。

**线程与 CPU**
7. jstack 看 nid（十六进制）对 top -Hp 的 tid；RUNNABLE 可能在 native IO；BLOCKED 专指 monitor。
8. CPU 四步：top → top -Hp → printf '%x' → jstack grep nid；us 高查计算/GC，sy 高查切换/syscall。
9. 死锁线程不耗 CPU；GC 线程吃 CPU 用 jstat -gcutil 识别后转 gc-tuning。

**火焰图与 Arthas**
10. async-profiler：perf_events + AGCT 避 safepoint bias；cpu/alloc/lock/wall 四事件；x 轴是占比不是时间；4.2 默认 vm 栈展开，4.0 nativemem。
11. Arthas：thread -n 自动化 CPU SOP（-b 只认 synchronized）；watch/trace 改字节码，条件 + 限次 + 防大对象 toString；退出用 stop。

**native 内存**
12. RSS = 堆 + 元空间 + 线程栈 + Code + 直接内存 + GC 结构 + native + arena + 页表；NMT 5%~10% 开销，baseline.diff 找增长。
13. NMT 不追踪 JNI/第三方 native（设计边界）；RSS 涨 NMT 不涨 → smaps 差分 + nativemem；glibc arena 是策略不是泄漏。

**一句话**
> JVM 排查的核心不是背命令，而是**先判断问题在哪一层（CPU/线程/堆内/堆外/native），再选那一层开销最低的工具去证实**——attach 是地基，JFR 是常开录像，火焰图是热点显微镜，NMT 是堆外账本，SOP 是把它们串起来的纪律。