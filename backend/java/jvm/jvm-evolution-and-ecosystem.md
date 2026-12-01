# JVM 版本演进与生态：JDK 8→25 关键变更、紧凑对象头、Leyden、GraalVM 与 CRaC

> 一句话概括：JDK 9 之后 Java 进入「6 个月一版 + LTS 锚点」的时间驱动时代，JVM 层的演进沿三条主线展开——**GC 越来越并发、启动越来越 AOT、封装越来越严格**；
> 本文以 JDK 25 LTS 为基线讲清每条主线的机制与版本归属，并给出紧凑对象头、Leyden AOT 缓存、CRaC、GraalVM native image 四条启动/内存优化路线的边界与选型框架。

预计阅读时间：大约 105 分钟

所属主题：[JVM 常见面试题总结](summary.md)

版本基线：本文以 **JDK 25 LTS（2025-09 发布，HotSpot）** 为基线。JDK 26（2026-03-17 GA）与 JDK 27（2026-09，非 LTS）的 JVM 相关变更已对照官方来源核验并单独注明；JEP 544 目标为 JDK 28（尚未发布），只作方向性介绍。所有 JEP 编号与版本归属已逐一对照 `openjdk.org/jeps/<编号>` 核验；Oracle 支持周期与许可对照 Oracle 官方 Support Roadmap / JDK License FAQ（2026-10-20 更新版）核验；GraalVM、CRaC、OpenJ9、Azul Prime 对照各自官网核验。少数未逐字核实的细节在「参考资料」末尾单独列出，正文不臆造。GC 算法、JIT 优化、类加载等机制细节归兄弟专题，本文只讲「版本演进与生态」视角并交叉链接。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.4、2.1 大表、3.1、5.1、6.1、9.2 | 版本节奏与 LTS 是什么、各版本改了什么、紧凑头省在哪、GC 怎么选 |
| 中级（1~3 年） | 全部，重点 2.2、3.2~3.4、4.2~4.5、5.2、6.2~6.4 | 位布局与源码、AOT 训练工作流、CRaC 资源协调、封闭世界与反射配置 |
| 高级（3 年+） | 3.5、4.6~4.8、5.3、6.5、7、8、9.1 | 兼容约束与排查、Leyden 与 native image 路线差异、虚拟线程对 GC 的影响、迁移清单 |
| 选型/架构 | 1.2~1.4、4.7、5.5、6.6、7.1~7.2、9.3 | 许可与支持周期、四条启动加速路线对比、什么时候不该用 native image、该不该升 25 |

目录：

1. 版本与发布模型：6 个月一版、LTS 与发行版选择
2. JDK 8→25 JVM 关键变更时间线
3. 紧凑对象头（Project Lilliput）
4. Project Leyden 与 AOT 缓存
5. 启动加速生态：CDS、CRaC 与 Spring AOT
6. GraalVM 与 native image
7. 其他 JVM 实现与硬件适配
8. 虚拟线程对 JVM 内存与 GC 的影响
9. 升级与选型建议
10. 高频追问集
11. 参考资料
附：一页速记

---

## 1. 版本与发布模型：6 个月一版、LTS 与发行版选择

### 1.1 时间驱动发布（JEP 322）

**结论**：JDK 9 起 Java 改为**时间驱动发布**——每 6 个月一个 feature release（3 月 / 9 月），版本号编码「时间流逝」而非「变更重要性」；LTS 是厂商（主要是 Oracle）对特定版本提供的长期支持承诺，不是 JVM 的技术分级。

**机制**（JEP 322，JDK 10 交付，已核验原文）：

- 版本号格式 `$FEATURE.$INTERIM.$UPDATE.$PATCH`：`$FEATURE` 每 6 个月 +1（2018-03 是 JDK 10，2018-09 是 JDK 11）；`$INTERIM` 恒为 0（6 个月模型没有 interim release）；`$UPDATE` 在 feature 发布一个月后开始、每 3 个月 +1（安全与回归修复）。
- LTS 标记进版本串：`$OPT` 以 `LTS` 开头，`java --version` 会显示 `openjdk 11 2018-09-20 LTS` 这样的字样。
- 特性不够成熟就用 preview / incubator 机制跨版本迭代（如虚拟线程 19/20 preview → 21 转正），而不是推迟整个 release——这是「火车不等人」的发布哲学。

**边界/代价**：6 个月一版意味着**非 LTS 版本只有约 6 个月的更新窗口**，生产环境追新 feature release 等于给自己上「半年必升」的闹钟；preview 特性编译时绑定 `--enable-preview`，跨版本不保证兼容。

**追问：为什么 6 个月一版还要 LTS？** 见第 10 章 Q1。核心：特性交付节奏与企业「几年不动运行时」的稳定性诉求解耦——LTS 是支持承诺的锚点，不是特性多少的分界。

### 1.2 LTS 节奏与 Oracle 支持周期

**结论**：LTS 序列为 **8 → 11 → 17 → 21 → 25**；8（2014-03）到 11（2018-09）间隔约 **4.5 年**，11→17 才是 **3 年**（2018-09 → 2021-09）；**17 之后 Oracle 明确改为每 2 年一个 LTS**（17→21→25，下一个计划是 2027-09 的 Java 29）。

Oracle 官方 Support Roadmap（2026-10-20 更新，已核验）原文："Oracle intends to make future LTS releases every two years meaning the next planned LTS release is Java 29 in September 2027." 注意这是**前瞻性政策表述**，且 27~29 的 LTS/日期标注为 subject to change。

商业支持日期（仅适用于 Oracle JDK 商业支持客户，其他发行版各有自己的周期）：

| 版本 | GA | Premier Support 至 | Extended Support 至 |
| --- | --- | --- | --- |
| 8（LTS） | 2014-03 | 2022-03 | 2030-12 |
| 11（LTS） | 2018-09 | 2023-09 | 2032-01 |
| 17（LTS） | 2021-09 | 2026-09 | 2029-09（费用减免期 2026-10~2029-09） |
| 21（LTS） | 2023-09 | 2028-09 | 2031-09 |
| 25（LTS） | 2025-09 | 2030-09 | 2033-09 |
| 26（非 LTS） | 2026-03 | 2026-09 | 无 |
| 27（非 LTS） | 2026-09 | 2027-03 | 无 |

**实践**：面试说「我们用 JDK 17/21」时，要能顺带说出「为什么停在这个版本」——通常是依赖兼容（Boot 3 基线 17）、LTS 支持周期与升级成本三者的平衡，而不是「没听说过新版本」。

### 1.3 Oracle JDK 许可：NFTC vs OTN vs GPLv2+CE

**结论**：「Java 免费吗」取决于**哪个发行版、哪个版本、哪个时间点**。三条许可线（Oracle JDK License FAQ，2026-10-20 版，已核验）：

| 许可 | 适用 | 生产免费？ |
| --- | --- | --- |
| **NFTC**（No-Fee Terms and Conditions） | Oracle JDK 17/21/25 的限定窗口 + 全部非 LTS 版本（26~28）的整个 6 个月生命周期 | ✅ 所有用户免费（含生产） |
| **OTN**（Java SE OTN License） | Oracle JDK 8u211+、11 全部、17.0.13+、21.0.13+ | ❌ 仅个人/开发/测试等有限用途免费，生产需订阅 |
| **GPLv2 + Classpath Exception** | Oracle OpenJDK 构建（jdk.java.net）与各厂商 OpenJDK 发行版 | ✅ 永久免费，但 Oracle OpenJDK 构建只维护到下一版本发布前后 |

NFTC 的窗口规则：**LTS 免费更新到「下一个 LTS 发布后一年」**。已核验的具体切分：

- Oracle JDK 17：免费更新到 2024-09（17.0.12 为止），17.0.13 起转 OTN；
- Oracle JDK 21：免费更新到 2026-09（21.0.12 为止），**21.0.13 起（2026-10-20 CPU）转 OTN**——这是当前时间点（2026-11）正在发生的许可切换；
- Oracle JDK 25：免费更新计划到 **2028-09**（下一个 LTS 29 计划 2027-09 发布 + 一年）。

**边界/代价**：用 Oracle JDK 21 且没订阅的团队，2026-10 之后要么付费、要么升 25、要么换 OpenJDK 发行版——「Oracle JDK 21 还免费吗」是当下真实的合规问题。OpenJDK 发行版（Temurin 等）没有这个「许可 treadmill」，GPLv2+CE 下生产永久免费。

### 1.4 发行版选择（一句话版）

| 发行版 | 一句话定位 |
| --- | --- |
| Eclipse Temurin（Adoptium） | 社区中立、TCK 认证的 OpenJDK 构建，事实上的默认选择 |
| Amazon Corretto | AWS 维护的免费 OpenJDK 构建，LTS 支持周期长（如 21 到 2030-10），AWS 生态顺手 |
| Azul Zulu | 免费 OpenJDK 构建 + 商业支持选项；另有带 CRaC 的专门构建（见 5.2） |
| Red Hat build of OpenJDK | RHEL/OpenShift 生态内受支持的选择 |
| Alibaba Dragonwell | 阿里维护的 OpenJDK 下游，带 JWarmup 等阿里生产实践特性 |
| Oracle JDK | 与 Oracle OpenJDK 同源，差异主要在许可与支持（见 1.3）；另有 GraalVM 产品线 |
| IBM Semeru | OpenJDK 类库 + **OpenJ9 JVM**（不是 HotSpot），见 7.1 |

**追问：Oracle JDK 和 OpenJDK 有什么区别？** 源码同源（Oracle 把差异基本都上游化了），区别在许可、更新节奏与商业支持；「Oracle JDK 性能更好」在 modern JDK 上没有依据。

### 1.5 为什么面试要问「你们用哪个 JDK 版本」

这一个问题能串起整条知识链：版本 → 默认 GC（8 是 Parallel；9 起 server 环境 G1，27 起所有环境 G1）→ 可用特性（虚拟线程要 21+、synchronized 不 pin 要 24+）→ 调优参数形态（GC 日志 9 起换 `-Xlog`）→ 封装与迁移坑（16/17 强封装）→ 许可合规（1.3）。答「8」和答「21」的候选人，后面能聊的深度完全不同。**版本归属答错（如把分代 ZGC 说成 JDK 17 的特性）是高频扣分点**，本文第 2 章的大表就是为治这个病。

---

## 2. JDK 8→25 JVM 关键变更时间线

### 2.1 大表：版本 | JEP | 变更 | 对开发/调优的影响

下表所有 JEP 编号与版本归属已逐一核验（openjdk.org/jeps/<编号>）。只列 JVM/运行时层与强相关的语言特性，纯库类特性从略。

| 版本 | JEP / 变更 | 内容 | 对开发/调优的影响 |
| --- | --- | --- | --- |
| **8**（2014-03，LTS） | JEP 122 | 移除 PermGen，类元数据改放**本地内存**（Metaspace）；interned String 与类静态变量移入堆 | `-XX:MaxPermSize` 作废，改 `-XX:MaxMetaspaceSize`；类加载器泄漏表现为 native OOM |
| 8 | （无 JEP，通行口径） | server 级机器默认 GC 为 Parallel Scavenge + Parallel Old；lambda 编译为 `invokedynamic`（indy 指令本身 JDK 7 引入） | 吞吐优先的默认值；lambda 不是匿名内部类的语法糖，调用点走 `LambdaMetafactory`（字节码视角见 [字节码与执行引擎](bytecode-and-execution-engine.md)） |
| **9**（2017-09） | JEP 248 | **G1 成为默认 GC**（server 配置） | 不显式指定 GC 时行为从 Parallel 变 G1，8→9 升级要重测停顿/吞吐 |
| 9 | JEP 261 | 模块系统（JPMS）：module path、强封装、`jlink` | 内部 API 反射受限的起点；`jlink` 可裁剪运行时 |
| 9 | JEP 271 | 统一 GC 日志（基于 JEP 158 的 `-Xlog` 框架） | `-XX:+PrintGCDetails` 等旧参数逐步作废，换 `-Xlog:gc*` |
| 9 | JEP 254 | Compact Strings：`String` 内部 `char[]` → `byte[]` + 编码标志（Latin-1 单字节） | 纯 Latin-1 字符串内存减半，GC 压力下降；纯实现变更，API 不变 |
| 9 | JEP 295 | 实验性 AOT 编译器 `jaotc`（Graal 后端，Linux x64） | 第一次官方 AOT 尝试；限制多、使用少，17 被移除（JEP 410） |
| 9 | JEP 197 | 分段 Code Cache：non-method / profiled / non-profiled 三段 | 清扫更快、碎片更少；`-XX:NonProfiledCodeHeapSize` 等分段参数 |
| **10**（2018-03） | JDK-8146115（非 JEP） | **容器感知**：默认从 cgroup 读 CPU/内存限额（`-XX:+UseContainerSupport`，Linux）；`-XX:ActiveProcessorCount`；`InitialRAMPercentage`/`MaxRAMPercentage`/`MinRAMPercentage`（JDK-8186248） | 容器里默认堆不再是宿主机内存的 1/4；**已回移到 8u191**；容器调优改用百分比参数 |
| 10 | JEP 310 | AppCDS：应用类也能进共享归档 | 启动提速、多 JVM 共享类元数据省内存（见 5.1） |
| 10 | JEP 307 | G1 Full GC 并行化 | G1 最坏情况（单线程 Full GC）大幅缓解 |
| 10 | JEP 317 | 实验性 Graal JIT（`-XX:+UseJVMCICompiler`，Linux x64） | JVMCI 生态入口；17 被移除，Graal 转往 GraalVM |
| **11**（2018-09，LTS） | JEP 333 | **ZGC 实验版**（Linux x64，目标停顿 <10ms） | 低延迟路线起点；着色指针 + 读屏障 |
| 11 | JEP 318 | Epsilon：无操作 GC（只分配不回收） | 性能测试基线、极短任务、GC 接口测试 |
| 11 | JEP 330 | 单文件源码直接运行（`java Foo.java`） | 脚本化、教学示例零编译 |
| 11 | JEP 335 | 废弃 Nashorn JavaScript 引擎 | 15 正式移除（JEP 372） |
| 11 | JEP 321 | HTTP Client API 转正（`java.net.http`） | 替代 HttpURLConnection 的标准选择 |
| **12**（2019-03） | JEP 189 | **Shenandoah 实验版**（Red Hat，并发疏散） | 与 ZGC 并行的低延迟路线（转发指针 vs 着色指针） |
| 12 | JEP 344 | G1 混合回收可中断（Abortable Mixed Collections） | 停顿目标更容易守住 |
| 12 | JEP 346 | G1 空闲时及时归还本已提交的内存给 OS | 容器/弹性场景 RSS 更友好 |
| **13**（2019-09） | JEP 350 | 动态 CDS 归档：`-XX:ArchiveClassesAtExit` | AppCDS 免 trial run，退出即归档（见 5.1） |
| **14**（2020-03） | JEP 363 | **移除 CMS** | `-XX:+UseConcMarkSweepGC` 失效；8 时代 CMS 调优经验整体作废 |
| 14 | JEP 358 | Helpful NPE：异常信息指明哪个变量为 null | 排障利器；引入时默认关，JDK 15 起默认开（见参考资料未核实项） |
| 14 | JEP 364 / 365 | ZGC 移植 macOS / Windows（实验） | ZGC 走出 Linux |
| **15**（2020-09） | JEP 377 | **ZGC 转正**（production，默认 GC 仍是 G1） | `-XX:+UseZGC` 不再需要 unlock 实验参数 |
| 15 | JEP 379 | **Shenandoah 转正** | `-XX:+UseShenandoahGC` 生产可用（注意：不是 JEP 377，377 只管 ZGC） |
| 15 | JEP 374 | **偏向锁默认禁用并废弃** | 无竞争 synchronized 不再走偏向路径；老应用升级要做锁性能回归 |
| 15 | JEP 372 | 移除 Nashorn | 依赖 jjs/nashorn 的脚本要迁 GraalVM JS 等 |
| 15 | JEP 378 | Text Blocks 转正 | 多行字符串字面量 |
| **16**（2021-03） | JEP 376 | ZGC 并发线程栈处理（stack watermark） | 栈扫描移出 safepoint，ZGC 停顿目标压到亚毫秒 |
| 16 | JEP 396 | 默认强封装 JDK 内部（`--illegal-access=deny` 成默认） | 反射内部 API 默认失败，`--add-opens` 成为迁移常客 |
| 16 | JEP 395 | Records 转正 | 不可变数据载体 |
| **17**（2021-09，LTS） | JEP 403 | 强封装彻底化：`--illegal-access` 作废（只打警告） | 只能 `--add-opens`/`--add-exports` 或 JAR manifest `Add-Opens` 显式开口 |
| 17 | JEP 410 | **移除实验 AOT（jaotc）与 Graal JIT**，保留 JVMCI | 官方 AOT 路线清零重来（后来的 Leyden）；Graal 去 GraalVM |
| 17 | JEP 409 | Sealed Classes 转正 | 受限继承 |
| 17 | JEP 391 | macOS/AArch64 端口 | Apple Silicon 原生 JDK |
| **18**（2022-03） | JDK-8256425（非 JEP） | **偏向锁支持退场**：`UseBiasedLocking` 及 5 个相关选项 obsolete——设置只打警告并被忽略，**无法再开启**（JEP 374 在 15 已默认禁用） | 想靠 `+UseBiasedLocking` 回到 8 的锁行为不再可能；无竞争锁的性能回归只能靠代码与算法解决 |
| 18 | JEP 416 | 核心反射改用 MethodHandle 实现（`Method`/`Constructor`/`Field`） | 纯实现变更、API 不变；字段访问不再依赖 Unsafe；反射性能特征变化（可常量折叠时更快），依赖 `MagicAccessorImpl` 的代码会坏 |
| **21**（2023-09，LTS） | JEP 439 | **分代 ZGC**（`-XX:+UseZGC -XX:+ZGenerational`） | Cassandra 基准：1/4 堆 + 4 倍吞吐，停顿仍 <1ms；非分代模式保留 |
| 21 | JEP 444 | **虚拟线程转正** | 堆上栈改变 GC 压力形态（见第 8 章）；synchronized 内阻塞会 pin |
| 21 | JEP 431 | Sequenced Collections | 有序集合统一首尾访问 API |
| **22**（2024-03） | JEP 423 | G1 **Region Pinning**：JNI critical region 期间不再禁用 GC | 消除「JNI 临界区卡住 GC」的长停顿/线程饿死；Netty、JavaCPP 等曾规避 critical region 的库受益 |
| 22 | JEP 454 | **FFM API 转正**（`java.lang.foreign`） | 替代 JNI 与 `sun.misc.Unsafe` 堆外访问的受支持方案；为 23/24 的 Unsafe 退场铺路 |
| **23**（2024-09） | JEP 474 | **ZGC 分代模式成默认**，非分代废弃 | `-XX:+UseZGC` 即分代；`ZGenerational` 参数开始打废弃警告 |
| 23 | JEP 471 | 废弃 `sun.misc.Unsafe` 的 79 个内存访问方法（terminal） | 替代：VarHandle（堆内）/ FFM API（堆外）；`--sun-misc-unsafe-memory-access` 引入（23 默认 allow） |
| **24**（2025-03） | JEP 450 | **紧凑对象头实验版**（Lilliput） | 对象头 12/16B → 8B（见第 3 章） |
| 24 | JEP 483 | **AOT 类加载与链接缓存**（Leyden 第一步） | 训练运行产出 AOT 缓存，启动提速（见第 4 章） |
| 24 | JEP 475 | G1 late barrier expansion：写屏障从 C2 IR 早期展开移到代码发射期 | C2 编译开销降约 10~20%，G1 屏障与 C2 解耦 |
| 24 | JEP 490 | **移除 ZGC 非分代模式** | `ZGenerational` 参数 obsoleted；ZGC 只剩分代实现 |
| 24 | JEP 491 | **虚拟线程 synchronized 不再 pin** | monitor 归属记到虚拟线程；`Object.wait` 同样修复；native 帧仍 pin |
| 24 | JEP 498 | Unsafe 内存访问方法首次调用即运行时警告（默认 warn） | 依赖库要升级；`--sun-misc-unsafe-memory-access=allow` 可暂回退 |
| 24 | JEP 479 | 移除 Windows 32-bit x86 端口 | 32 位 Windows 不再是支持平台 |
| **25**（2025-09，LTS） | JEP 519 | **紧凑对象头转正**（product，仍需显式开启） | `-XX:+UseCompactObjectHeaders`（见第 3 章） |
| 25 | JEP 514 | AOT 命令行简化：`-XX:AOTCacheOutput` 一步训练 | 训练 + 建缓存一条命令（见 4.3） |
| 25 | JEP 515 | AOT 方法 profiling：训练运行的 profile 进缓存 | JIT 启动即编译热点，warmup 显著提前（见 4.4） |
| 25 | JEP 506 | Scoped Values 转正 | 虚拟线程时代上下文传递首选（机制见 [虚拟线程专题](../concurrency/virtual-threads.md)） |
| 25 | JEP 512 | Compact Source Files & Instance Main Methods 转正 | `void main()` 极简入口 |
| 25 | JEP 513 | Flexible Constructor Bodies 转正 | 构造器 super() 前可写语句 |

> 表中省略 JDK 19/20（2022-09 / 2023-03）：这两个版本的 JVM 层变更以 preview 迭代为主（虚拟线程、结构化并发、FFM 等），没有改变默认行为的里程碑。

### 2.2 三条主线

把大表压缩成三条叙事线，面试讲版本演进时按线讲比按版本背更清楚：

```mermaid
flowchart LR
    subgraph GC["GC 主线：越来越并发"]
        A["8: Parallel 默认<br/>CMS 可选"] --> B["9: G1 默认<br/>(JEP 248)"]
        B --> C["11/12: ZGC/Shenandoah 实验<br/>(JEP 333/189)"]
        C --> D["14: CMS 移除<br/>(JEP 363)"]
        D --> E["15: 双双转正<br/>(JEP 377/379)"]
        E --> F["21: 分代 ZGC<br/>(JEP 439)"]
        F --> G["23: 分代默认(474)<br/>24: 非分代移除(490)"]
    end
    subgraph AOT["启动主线：越来越 AOT"]
        H["5: CDS"] --> I["10: AppCDS(310)<br/>13: 动态 CDS(350)"]
        I --> J["9: jaotc(295) → 17: 移除(410)<br/>第一次 AOT 失败"]
        J --> K["24: Leyden AOT 缓存(483)"]
        K --> L["25: 命令行简化(514)<br/>+ 方法 profile(515)"]
    end
    subgraph ENC["封装主线：越来越严格"]
        M["9: 模块系统(261)"] --> N["16: 默认强封装(396)"]
        N --> O["17: illegal-access 作废(403)"]
        O --> P["23/24: Unsafe 内存方法<br/>废弃(471)→警告(498)"]
    end
```

- **GC 主线**：从「吞吐优先、停顿秒级可接受」走向「并发标记 + 并发整理、停顿与堆大小解耦」。G1 的默认范围也在扩大：9 起 server 环境、**27 起所有环境**（JEP 523，见 2.3）。算法机制见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)、[G1](g1-collector.md)、[ZGC 与 Shenandoah](zgc-and-shenandoah.md)、[经典收集器与 CMS](classic-collectors-and-cms.md)。
- **启动主线**：jaotc 的失败（限制多、收益小、维护贵，JEP 410 原文承认 little use）证明「把 JIT 产物提前编译」这条路在开放世界里走不通；Leyden 换了思路——**不追求全量静态编译，而是把启动期最贵的工作（类加载链接、profile 收集）缓存下来**，JIT 仍在（见第 4 章）。
- **封装主线**：模块系统 → 默认强封装 → Unsafe 内存方法退场，方向是「默认完整性」（integrity by default）。迁移手段与排查见 9.1。

### 2.3 JDK 26 / 27 已核验的 JVM 动向（基线之外，单独注明）

JDK 26（2026-03-17 GA，非 LTS）JVM 相关 JEP（对照 openjdk.org/projects/jdk/26 与 Oracle 26 发布公告核验）：

| JEP | 内容 | 要点 |
| --- | --- | --- |
| **516** | AOT 对象缓存支持任意 GC | AOT 缓存不再绑定 GC 特定格式，**ZGC 可用**；Spring PetClinic 启动快 41%（官方数字，见 4.8） |
| **522** | G1 减少同步提吞吐 | 双 card table：应用线程无同步更新第一张表，refinement 线程用第二张；x64 写屏障从约 50 条指令降到 12 条；引用写密集应用吞吐 +5~15%，其他应用至多 +5%；代价是每 GB 堆多约 2MB native 内存 |
| 500 | 为「final 名副其实」做准备 | 深度反射改 final 字段开始打警告（未来会限制）；依赖反射改 final 的库要适配 |
| 504 | 移除 Applet API | 历史包袱清理 |
| 525 | 结构化并发第六轮 preview | 仍未转正（见 [虚拟线程专题](../concurrency/virtual-threads.md)） |

另有非 JEP 的运行时改进（Oracle 26 Release Notes，JDK-8369238）：**虚拟线程等待其他线程执行类初始化器时不再 pin 住载体线程**——这是 JEP 491 留下的 future work 之一在 26 的落地（见第 8 章）。

JDK 27（2026-09，非 LTS）：**JEP 534 让紧凑对象头成为默认布局**（已核验 Release=27、Closed/Delivered），`-XX:-UseCompactObjectHeaders` 可关；旧 96-bit 布局暂保留、计划未来废弃。**JEP 523 让 G1 成为所有环境的默认收集器**（已核验 Release=27、Closed/Delivered）：取消「≤1 CPU 或物理内存 <1792MB 时自动选 Serial」的 ergonomics——不指定 GC 时一律 G1，Serial 仍可显式选择。另据 JEP 483 页面更新说明，JDK 27 起 `-XX:AOTMode=on` 更名为 `-XX:AOTMode=required`。

**实践**：LTS 用户（25）不需要追 26/27，但要知道「紧凑头默认开、AOT 支持 ZGC、G1 全环境默认」这些能力会在下一个 LTS（29，计划 2027-09）里汇合——这是 9.3 判断「该不该升 25」的时间背景。

---

## 3. 紧凑对象头（Project Lilliput）

### 3.1 结论与动机

**结论**：紧凑对象头把 64 位 HotSpot 的对象头从 **12~16 字节压到 8 字节**——mark word 与压缩 klass 指针合并进一个 64-bit 字。JDK 24 实验（JEP 450）→ JDK 25 转正为 product 特性（JEP 519，**仍需显式开启**）→ JDK 27 默认开启（JEP 534）。

**动机**（JEP 450/519 原文数字，已核验）：

- 典型对象平均大小只有 32~64 字节，而对象头占 12~16 字节——**堆里超过 20% 的存活数据是对象头**；
- 对象头是「每个对象都交一遍的税」：小对象越多（String、Integer、Map.Entry、虚拟线程栈块……），税越重；
- 早期采用者（Amazon 等）报告存活数据普遍下降 **10%~20%**（JEP 450 口径）。

对象头传统布局（mark word 8B + 压缩 klass 指针 4B + 对齐填充）的完整账见 [内存区域与对象布局](memory-areas-and-object-layout.md)，本文只讲「压缩后变成什么」。

### 3.2 机制：8 字节头的位布局

**结论**：新头部用一个 64-bit 字同时装下 klass 标识、identity hash、GC 年龄、锁状态与 GC 转发标记，**不再需要独立的 klass 指针字段**。

位布局（JEP 450 原文 + HotSpot `src/hotspot/share/oops/markWord.hpp` 源码注释，均已核验）：

```text
64                    42                             11   7   3  0
 [CCCCCCCCCCCCCCCCCCCCCCHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHVVVVAAAASTT]
  压缩 class 指针(22)        identity hash(31)        /age(4)^(lock:2)
                                          Valhalla 预留(4) 自转发(1)
```

| 位段 | 宽度 | 用途 | 源码常量（markWord.hpp，master 分支已核验） |
| --- | --- | --- | --- |
| 63~42 | 22 | 压缩 class 指针（narrow Klass*） | `klass_bits = 22`、`klass_shift = 42` |
| 41~11 | 31 | identity hash code | `hash_bits = 31`、`hash_shift = 11` |
| 10~7 | 4 | Project Valhalla 预留（value type / null-free array / flat array / reserved 各 1 位） | `valhalla_reserved_shift = 10` 等 |
| 6~3 | 4 | GC 分代年龄 | `age_bits = 4`、`age_shift = 3` |
| 2 | 1 | 自转发标记（GC 移动对象时用） | `self_fwd_bits = 1`、`self_fwd_shift = 2` |
| 1~0 | 2 | 锁状态 tag | `lock_bits = 2`、`lock_shift = 0` |

锁状态编码（源码常量已核验）：`01` = `lock_neutral_value`（未锁定）、`00` = `fast_locked_value`（轻量级锁定）、`10` = `monitor_value`（重量级，锁状态记录在独立 monitor 结构里）、`11` = `marked_value`（GC 标记，头部被换出）。

**与传统布局的关键差异**：

1. **klass 指针从 32 位压到 22 位**——可寻址的类数量上限约 400 万个（JEP 450 原文），对绝大多数应用绰绰有余，但这是硬约束；
2. **monitor 不再写进对象头**：重量级锁时头部只留 `10` tag，真正的锁状态在独立的 `ObjectMonitor` 结构（`src/hotspot/share/runtime/objectMonitor.hpp`）里——传统布局里「mark word 被替换成 monitor 指针」的戏法没有了；
3. **自转发只用 1 个 bit**，不再整个头部换出（ZGC 之外的收集器转发用低 42 位地址，见 3.5）。

### 3.3 对锁与 hashCode 的影响

**结论**：语义不变，实现换轨——identity hash 仍是 31 位、锁升级路径仍在，但**轻量级锁不再依赖「把 mark word 复制到线程栈」**的旧机制。

- **hashCode**：`System.identityHashCode` 语义不变，31 位空间不变；hash 一旦计算就存在头里，与锁状态共存（传统布局里 hash 与偏向锁/轻量级锁互斥的纠结大幅简化）。
- **synchronized**：JEP 450 明确紧凑头**与 legacy stack-locking 不兼容**——配置了旧式栈锁时紧凑头会被自动禁用。JDK 24+ 的轻量级锁走 lock tag + monitor table 路线，锁升级的完整机制与版本演进见 [synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)。
- **偏向锁**：JDK 15 已默认禁用（JEP 374），紧凑头设计时已无偏向锁包袱——这两件事是同一方向（简化对象头、降低锁实现复杂度）的先后两步。

**追问：为什么偏向锁先死、紧凑头后活？** 偏向锁的收益（无竞争锁快一点）在现代硬件上越来越小，维护成本（撤销风暴、safepoint 开销、占 mark word 位）却很高；JEP 374 把它废掉后，mark word 的位预算才腾得出来给 Lilliput。**先做减法再做压缩**，这是对象头演进的内在逻辑。

### 3.4 收益（官方数字，已核验）

JEP 519 引用的实测数字（注意各自口径）：

| 基准 | 收益 | 口径 |
| --- | --- | --- |
| SPECjbb2015（某配置） | **堆占用 -22%，CPU 时间 -8%** | Lilliput FOSDEM 2025 材料 |
| SPECjbb2015（另一配置） | **GC 次数 -15%**（G1 与 Parallel 均如此） | 同上 |
| 高并行 JSON 解析基准 | **耗时 -10%** | 社区基准 |
| 早期采用者存活数据 | 普遍 -10%~20% | JEP 450 口径 |

JEP 450 的性能目标：目标 64 位平台上吞吐/延迟开销**不超过 5% 且仅在少数场景**；非目标平台与关闭该特性时**无可测量开销**。JEP 519 的稳定性背书：Oracle 全量 JDK 测试 + **Amazon 数百个生产服务**（多数用回移到 JDK 21/17 的版本）+ SAP SapMachine 已默认开启。

**边界/代价**：这些是特定基准的数字，不是承诺。收益大小取决于**堆里小对象的占比**——对象平均 512B 的负载省不了多少；对象平均 32B 的负载（缓存、序列化中间对象、大量字符串）收益最大。GC 次数下降的机制很直白：同样的 `-Xmx` 下存活数据变小，触发回收的阈值更晚到达。

### 3.5 限制与兼容性（JEP 450 原文，已核验）

| 约束 | 内容 |
| --- | --- |
| 平台 | 仅 x64 与 AArch64；32 位平台头部本来就是 64 位，无变化 |
| 压缩类指针 | **必须开启** `UseCompressedClassPointers`；22 位 klass 上限约 400 万类 |
| 旧式栈锁 | 与 legacy stack-locking 互斥（同时配置时紧凑头被禁用） |
| 超大堆 | 非 ZGC 收集器的转发地址用低 42 位（8TB）；**堆 >8TB 且不用 ZGC 时紧凑头被禁用** |
| JVMCI | 实验阶段（JEP 450）x64 上 JVMCI 不支持压缩类指针，启用 JVMCI（Graal）时紧凑头被禁用；JEP 519/534 未重述此约束，25/27 的现状未逐字核验（见参考资料） |
| 头部无空余位 | 未来特性要加位只能再压 hash/klass（已预留 4 位给 Valhalla） |

### 3.6 实践与验证

```bash
# JDK 24（实验特性，需要 unlock）
java -XX:+UnlockExperimentalVMOptions -XX:+UseCompactObjectHeaders -jar app.jar

# JDK 25（product 特性，直接开；JEP 519 明确不是默认）
java -XX:+UseCompactObjectHeaders -jar app.jar

# JDK 27 起默认开启（JEP 534），要关才需要参数
java -XX:-UseCompactObjectHeaders -jar app.jar

# 确认参数生效
java -XX:+UseCompactObjectHeaders -XX:+PrintFlagsFinal -version | grep UseCompactObjectHeaders
```

用 JOL（`org.openjdk.jol:jol-core`，外部依赖）直接看对象头变化：

```java
// JDK 25，分别以默认参数和 -XX:+UseCompactObjectHeaders 运行对比
import org.openjdk.jol.info.ClassLayout;

public class HeaderDemo {
    static class Point { int x; int y; }
    public static void main(String[] args) {
        System.out.println(ClassLayout.parseInstance(new Point()).toPrintable());
        // 默认：对象头 12B（mark 8 + klass 4），Point 共 24B（含对齐）
        // 紧凑头：对象头 8B，Point 共 16B
    }
}
```

**实践清单**：① 先在压测环境开，对比 RSS、GC 频率、P99 与吞吐；② 小对象密集的服务（网关、缓存代理、序列化密集）优先试点；③ 用 JVMCI/Graal JIT 或超大堆（>8TB 非 ZGC）的场景先确认约束；④ 监控对象头相关的 JFR/日志无异常后灰度。**追问：省的是堆还是 RSS？** 直接省的是堆内存活数据；RSS 是否下降还取决于 `-Xms/-Xmx` 是否跟着调小、GC 是否归还内存（G1 的 JEP 346 行为）——只开紧凑头不动堆参数，收益体现为 GC 频率下降而非 RSS 下降。

---

## 4. Project Leyden 与 AOT 缓存

### 4.1 目标与演进路线

**结论**：Project Leyden 的目标是**「启动快、峰值早、footprint 小」**，路线是**渐进式 AOT**——不改变 Java 的开放世界语义（动态类加载、反射、JIT 都保留），把启动期最贵的工作提前做掉并缓存。与 GraalVM native image 的「封闭世界全量静态编译」是两条根本不同的路线（见 4.7）。

已交付的三步（全部核验）：

| 步骤 | JEP / 版本 | 缓存什么 | 解决什么 |
| --- | --- | --- | --- |
| ① AOT 类加载与链接 | JEP 483 / JDK 24 | 读取、解析、**加载、链接**后的类 | 启动期类加载成本（PetClinic 启动要加载链接约 2.1 万个类） |
| ② 命令行简化 | JEP 514 / JDK 25 | （同①，工作流简化） | 训练 + 建缓存一条命令 |
| ③ AOT 方法 profiling | JEP 515 / JDK 25 | 训练运行的**方法执行 profile** | JIT 不必从零收集 profile，启动即编译热点（warmup 提前） |
| ④（26 已交付）任意 GC 对象缓存 | JEP 516 / JDK 26 | GC 无关格式的预初始化对象 | AOT 缓存摆脱 GC 绑定，ZGC 可用 |
| ⑤（目标 28，未发布）AOT 代码编译 | JEP 544 / JDK 28 | 训练期 C1/C2 编译的**原生代码** | 启动与 warmup 进一步压缩 |

### 4.2 JEP 483 机制：缓存里到底有什么

**结论**：AOT 缓存（`.aot` 文件）在 CDS 归档「已读取、已解析」的基础上，追加了**已加载、已链接**的类——生产启动时这些类「instantly available」，跳过发现、加载、链接三步。

**机制**（JEP 483 原文要点）：

- 训练运行（`AOTMode=record`）记录应用实际加载链接了哪些类、类加载器约束、模块配置等，产出 AOT 配置；`AOTMode=create` 据此把类的加载链接结果写入缓存；生产运行（`-XX:AOTCache`）直接映射使用。
- 缓存失效或缺失时 HotSpot **打警告并继续正常运行**（`AOTMode=auto` 默认行为）——AOT 是纯优化，不是正确性依赖。
- 官方数字（JEP 483）：HelloStream 启动 0.031s → 0.018s（**快 42%**）；Spring PetClinic 3.2.0 启动 4.486s → 2.604s（**快 42%**，缓存 130MB，覆盖约 2.1 万个类）。

类加载/链接各阶段做什么见 [类加载与链接](class-loading-and-linking.md)；这里只强调：**验证（verification）在 CDS 时代已前置，Leyden 再把加载与链接也前置**。

### 4.3 JDK 25 训练工作流（可运行命令，已核验参数形态）

```bash
# ---- JDK 25 一步式（JEP 514）：训练运行 + 自动建缓存 ----
java -XX:AOTCacheOutput=app.aot -cp app.jar com.example.App
# 内部自动拆成两次子调用：先 AOTMode=record 训练，再 AOTMode=create 建缓存；
# AOT 配置用临时文件，结束即删。

# ---- 生产运行：带缓存启动 ----
java -XX:AOTCache=app.aot -cp app.jar com.example.App

# ---- 两步式（JEP 483 原始形态，仍然支持）----
java -XX:AOTMode=record -XX:AOTConfiguration=app.aotconf -cp app.jar com.example.App
java -XX:AOTMode=create -XX:AOTConfiguration=app.aotconf -XX:AOTCache=app.aot -cp app.jar
java -XX:AOTCache=app.aot -cp app.jar com.example.App

# ---- 只给「建缓存」子调用传参（不影响训练运行）----
JDK_AOT_VM_OPTIONS='-Xmx8g' java -XX:AOTCacheOutput=app.aot -Xmx4g -cp app.jar com.example.App
```

```mermaid
flowchart LR
    T["训练运行<br/>java -XX:AOTCacheOutput=app.aot<br/>（跑真实/代表性负载）"] --> R["record：记录加载链接的类、<br/>类加载器约束、方法 profile(25+)"]
    R --> C["create：写 app.aot<br/>（已加载链接的类 + profile）"]
    C --> P["生产运行<br/>java -XX:AOTCache=app.aot"]
    P --> J["JIT 照常工作：<br/>AOT profile 引导 + 在线 profile 修正"]
    P -.->|"缓存缺失/不一致"| W["警告并回退正常启动<br/>（AOTMode=auto 默认）"]
```

**边界/代价**（JEP 514 原文）：一步式的 create 子调用**自带一个与训练运行等大的堆**——`-Xms4g -Xmx4g` 的训练实际需要约 8GB 内存；资源受限环境用两步式，或训练在小机器、建缓存在大机器。

### 4.4 JEP 515：把训练运行的 profile 带进生产

**结论**：JDK 25 起 AOT 缓存还存**方法执行 profile**，生产启动时 JIT 立刻有数据可用，「runs earlier and with more accuracy」——这是「峰值早」的关键一步。

**机制**（JEP 515 原文要点）：

- 训练运行收集的方法 profile 写入缓存；生产启动时 JIT 直接据此编译热点，不必等在线计数攒够；
- **缓存 profile 不阻止在线 profiling**：生产行为与训练不一致时，JVM 继续收集、继续去优化/重优化——AOT profile 是「起点」不是「终点」；
- 无需改应用代码、无新工作流（复用 JEP 514 的命令）；
- 官方数字：HelloStreamWarmup 示例 90ms → 73ms（**快 19%**），缓存仅增大约 250KB（+2.5%）。

JIT 分层编译与 profile 的作用机制见 [JIT 编译与优化](jit-compilation-and-optimizations.md)，本文不重复。

**追问：训练运行要跑多久、跑什么？** JEP 的假设是「训练运行是生产行为的良好观察样本」。工程上：用代表性负载（真实流量回放或压测脚本）跑到热点方法充分执行；训练与生产的代码路径差异越大，AOT profile 收益越小（但不会出错——在线 profiling 兜底）。

### 4.5 与 CDS / AppCDS / 动态 CDS 的关系

**结论**：Leyden AOT 缓存是 CDS 家族的**第四代**，一脉相承、逐层加码：

| 代际 | 版本 / JEP | 归档内容 | 关键参数 |
| --- | --- | --- | --- |
| CDS | JDK 5 | bootstrap 类的元数据（已读取解析），多 JVM 共享映射 | `-Xshare:on`（默认归档随 JDK 发布） |
| AppCDS | JDK 10 / JEP 310 | **应用类**也能进归档 | `-XX:SharedArchiveFile`、class list 三步法 |
| 动态 CDS | JDK 13 / JEP 350 | 退出时自动归档已加载类（免 trial run），支持自定义加载器 | `-XX:ArchiveClassesAtExit=hello.jsa` |
| **AOT 缓存** | JDK 24+ / JEP 483/514/515 | 已**加载链接**的类 + 方法 profile（25）+ 预初始化对象（26） | `-XX:AOTCacheOutput` / `-XX:AOTCache` |

一句话：**CDS 省「读字节码 + 解析 + 验证」，Leyden 再省「加载 + 链接 + profile 收集」**。CDS 归档是 AOT 缓存的子集能力；`-XX:-AOTClassLinking` 可退化成「只读解析不加载链接」来对照测量（JEP 483 原文）。

### 4.6 边界与代价（JEP 483 一致性约束，已核验）

AOT 缓存是「训练与生产必须一致」的强约束优化，违反约束时缓存被拒用（auto 模式警告回退，`AOTMode=on`/27 起 `required` 直接报错退出）：

| 约束 | 内容 |
| --- | --- |
| 环境一致 | 同一 JDK 版本、同一 CPU 架构与 OS |
| classpath | 必须一致（生产可在尾部追加）；**只支持 JAR，不支持目录** |
| 模块参数 | `-m`/`-p`/`--add-modules` 等必须一致；**`--add-opens`/`--add-exports`/`--patch-module` 等直接不允许** |
| JVMTI | 不允许通过 `ClassFileLoadHook` 改写字节码的 agent（部分 APM/热部署 agent 中招） |
| 类加载器 | **只缓存内置加载器从 classpath/modulepath 加载的类**；用户自定义加载器的类不缓存 |
| 其他 | 签名类、需要旧版验证器的类不能 AOT 加载；GC 与主类可以不同 |

**两个高频工程坑**：

1. **Spring Boot fat jar**：嵌套 jar 由自定义 `LaunchedURLClassLoader` 加载（见 [Boot 可执行 JAR](../spring/boot-executable-jar.md)），按 JEP 483 的非目标，**这部分应用类不在 AOT 缓存覆盖范围内**——fat jar 直接 `-jar` 跑，AOT 缓存只能覆盖 JDK 类。要吃满收益需改用普通 classpath 形态运行（且 classpath 只能是 JAR）。
2. **`--add-opens` 与 AOT 互斥**：强封装迁移期大量应用靠 `--add-opens` 续命（9.1），而 AOT 缓存不允许这些参数——**封装债务会挡住 AOT 收益**，这是两条主线的真实交汇点。

### 4.7 与 GraalVM native image 的路线差异

| 维度 | Leyden AOT（HotSpot 渐进式） | GraalVM native image（封闭世界） |
| --- | --- | --- |
| 世界假设 | **开放世界**：运行时仍可加载新类、反射、生成代理 | **封闭世界**：构建期确定所有可达代码 |
| 缓存/产物 | `.aot` 缓存文件 + 完整 HotSpot | 独立原生可执行文件（含精简运行时） |
| JIT | 保留，AOT 与 JIT 互操作、可去优化 | 无 JIT（构建期编译完） |
| 失败模式 | 缓存不一致 → 警告回退，应用照常跑 | 缺元数据 → 运行时 `MissingReflectionRegistrationError` |
| 改造成本 | 零代码改动，加训练步骤 | 需要可达性元数据/框架 AOT 适配 |
| 收益形态 | 启动快 40%+、warmup 提前，峰值仍是 HotSpot 峰值 | 毫秒级启动、几十 MB RSS，峰值取决于 PGO |
| 适用 | 长运行服务也要启动收益、不想动代码 | serverless/CLI 等冷启动与内存敏感场景 |

**结论**：两者不是竞争替代，是**不同约束下的不同取舍**。Leyden 的哲学是「AOT 是优化，不是契约」；native image 的哲学是「用构建期确定性换运行时极简」。面试能说出这层哲学差异，比背参数更加分。

### 4.8 JDK 26 / 28 动向（已核验 / 目标版本注明）

- **JEP 516（JDK 26 已交付）**：此前缓存对象是 **GC 特定格式**（与堆对象按位兼容、直接内存映射），只支持 Serial/Parallel/G1；26 引入 **GC 无关的可流式格式**——对象引用存逻辑索引而非地址，后台线程顺序「物化」对象进堆，**ZGC 从此可用**。训练时按启发式选格式（用了 ZGC、关压缩指针或堆 >32GB → 流式；否则映射式），`-XX:+AOTStreamableObjects` 可强制。官方数字：PetClinic 启动快 41%。源码对应 `src/hotspot/share/cds/aotMappedHeap*.cpp` 与 `aotStreamedHeap*.cpp` 两套实现（目录已核验）。
- **JEP 544（目标 JDK 28，尚未发布）**：把训练期 C1/C2 编译的**原生代码**也缓存进 AOT cache，生产启动直接加载；负载变化时仍可去优化/重优化。JDK 28 early-access 数字：五个框架基准启动降幅从「仅缓存约 50~70%」提升到「含 AOT 代码约 65~80%」；javac 基准首轮迭代总改善约 75%。约束：同 CPU 架构**且同特性集**、同 GC，否则警告并只用类/profile。**注意这是未发布版本的 early-access 数据，不作生产承诺。**

---

## 5. 启动加速生态：CDS、CRaC 与 Spring AOT

### 5.1 CDS/AppCDS 原理一句话

**结论**：CDS 把类的元数据**预处理成归档文件**，启动时内存映射（mmap）进来，跳过字节码读取、解析、验证；多 JVM 映射同一归档还能共享物理页省内存。AppCDS（JEP 310）把范围从 bootstrap 类扩到应用类，动态 CDS（JEP 350）让归档在退出时自动生成。官方数字（JEP 310）：JEdit 启动快 20~30%，6 个 JVM 的 Java EE 服务器省约 340MB RAM。

```bash
# 动态 CDS（JDK 13+）：跑一次即归档，下次带归档启动
java -XX:ArchiveClassesAtExit=app.jsa -cp app.jar com.example.App
java -XX:SharedArchiveFile=app.jsa -cp app.jar com.example.App
```

CDS 与 Leyden AOT 的代际关系见 4.5；类元数据在 JVM 里放哪见 [内存区域与对象布局](memory-areas-and-object-layout.md)。

### 5.2 CRaC：checkpoint/restore

**结论**：CRaC（Coordinated Restore at Checkpoint）是 **OpenJDK 项目**（Azul 发起，HotSpot Group 赞助），思路与 CDS/AOT 完全不同——**不缓存「类」，直接快照「整个已暖机的进程」**：checkpoint 把运行中的 JVM（堆、JIT 代码、线程状态）写成进程镜像，restore 从镜像恢复，跳过启动与暖机，毫秒级进入服务状态。

**机制**（crac.org 与 Azul 官方文档，已核验）：

- 底层依赖 Linux 的进程快照能力（CRIU，或 Azul 自研 Warp 引擎）；**仅 Linux**；
- Java 进程持有快照带不走的东西——打开的 socket、文件句柄、连接池、定时器。CRaC 的核心贡献是**机制无关的协调 API**（`org.crac:crac`，当前 1.5.0）：checkpoint 前通知应用释放资源，restore 后通知应用重建资源；
- 该 API 在无 CRaC 支持的运行时上退化为 no-op，应用可无条件依赖。

```mermaid
sequenceDiagram
    participant App as 应用（已暖机）
    participant JVM as CRaC JDK
    participant OS as CRIU / Warp 引擎
    Note over App: 部署到 canary，跑真实流量完成暖机
    App->>JVM: jcmd <pid> JDK.checkpoint
    JVM->>App: Resource.beforeCheckpoint()
    App->>App: 关连接池 / 关文件 / 停定时器
    JVM->>OS: 快照进程（堆 + JIT 代码 + 线程）
    OS-->>JVM: 镜像目录
    Note over OS: 镜像分发到 N 个实例
    App->>JVM: java -XX:CRaCRestoreFrom=image
    JVM->>OS: 恢复进程
    JVM->>App: Resource.afterRestore()
    App->>App: 重建连接池 / 重开文件
    Note over App: 毫秒级进入服务状态（JIT 代码已在镜像里）
```

```java
// org.crac:crac 1.5.0（在无 CRaC 的 JDK 上是 no-op，可安全依赖）
import org.crac.Context;
import org.crac.Core;
import org.crac.Resource;

public class ConnectionPoolResource implements Resource {
    private final HikariDataSource ds;
    public ConnectionPoolResource(HikariDataSource ds) {
        this.ds = ds;
        Core.getGlobalContext().register(this);   // 注册协调回调
    }
    @Override public void beforeCheckpoint(Context<? extends Resource> ctx) {
        ds.close();                               // 快照前释放连接
    }
    @Override public void afterRestore(Context<? extends Resource> ctx) {
        // 重建连接池（示意：实际需重新构造 DataSource）
    }
}
```

```bash
# 暖机后 checkpoint（也可 -XX:CRaCCheckpointTo=image 启动时指定）
jcmd <pid> JDK.checkpoint
# 从镜像恢复
java -XX:CRaCRestoreFrom=image
```

### 5.3 CRaC 现状与边界（2026-11，已核验）

**现状**：

- **仍未进入 mainline JDK**：上游代码在独立的 `openjdk/crac` 仓库（crac-dev 邮件列表 2026 年仍在做 `Merge jdk:jdk-27+xx` 的单向合并，即 mainline 不吸收 CRaC）；crac.org 自述仍是 research project。**面试说「JDK 25 内置 CRaC」是错误的。**
- 可用构建：OpenJDK crac 项目自有构建、**Azul Zulu with CRaC**（17/21/25/27，Linux x64/AArch64，含 Warp 引擎的商业版与 CRIU 社区版）、BellSoft Liberica 专门构建、Canonical Ubuntu 包；
- 框架支持：**Spring Boot 3.2+**（框架自动协调 Bean 生命周期）、Quarkus、Micronaut、Helidon 4.2+；
- 官方基准（crac.org，注意是旧 jdk14-crac 在笔记本上的测量，量级参考）：Spring Boot 恢复 38ms vs 冷启动 3898ms（103 倍）、Quarkus 33ms vs 980ms。

**边界/代价**：

| 边界 | 说明 |
| --- | --- |
| 仅 Linux | 依赖 CRIU/Warp；macOS/Windows 开发只能用模拟模式 |
| 资源协调是应用的义务 | 没实现 beforeCheckpoint/afterRestore 的资源（连接、文件、随机数种子、时钟）恢复后行为未定义；框架支持能覆盖大部分，自定义资源要自己写 |
| 镜像含敏感数据 | 镜像里有环境变量、堆内 secrets——Azul 商业版提供镜像加密；镜像分发要走安全通道 |
| 环境一致性 | 恢复机器与 checkpoint 机器的 CPU 特性、内核、文件路径要兼容（CRaC 有 CPUFeatures 校验机制） |
| 非 mainline | 用厂商构建意味着绑定厂商更新节奏；mainline 集成时间表未公布 |

**追问：CRaC 和 CDS 的区别？** CDS/AOT 缓存的是**类与 profile**（静态产物），每次启动仍要跑初始化、仍要 JIT 暖机；CRaC 快照的是**整个已暖机进程**（堆对象 + JIT 代码 + 线程），恢复即峰值。代价是 CRaC 要处理「活资源」的协调，CDS 完全无感。对比总表见 5.5。

### 5.4 Spring Boot 3 AOT 处理 + native image

**结论**：Spring Boot 3 起提供两条构建期优化：**AOT 处理**（在 JVM 上跑，把条件装配评估、Bean 定义解析提前到构建期，生成初始化代码与可达性元数据）与 **native image 支持**（把 AOT 产物交给 GraalVM 编译成原生可执行文件）。fat jar 的启动器与类加载机制见 [Boot 可执行 JAR](../spring/boot-executable-jar.md)，这里只讲与 JVM 生态的接口：

- Spring 的反射/动态代理/CGLIB 都是「运行时生成」，与 native image 封闭世界冲突——Spring AOT 在构建期生成代理类与 `reflect-config.json` 等元数据（配合 `RuntimeHints` API 补充自定义反射需求）；
- Boot 3.2+ 同时支持 CRaC（5.3）与虚拟线程开关——**同一个框架把四条启动/并发路线都接上了**，选型时按场景挑而不是按框架挑；
- 注意 Spring AOT（构建期处理 Bean 工厂）与 Leyden AOT（JVM 层缓存类加载链接）**名字相同、层次不同、可以叠加**：前者解决框架启动成本，后者解决 JVM 类加载成本。

### 5.5 四条路线对比总表

| 维度 | CDS/AppCDS | Leyden AOT 缓存 | CRaC | native image |
| --- | --- | --- | --- | --- |
| 缓存/产物 | 类元数据归档 | 已加载链接的类 + profile（+对象/代码，26/28） | 整个进程镜像 | 原生可执行文件 |
| 启动收益 | 20~30%（JEP 310 口径） | 40%+（JEP 483/516 口径） | 数量级（恢复即暖机完成） | 数量级（毫秒级，官方宣称至 100x） |
| 峰值性能 | 不变（HotSpot JIT） | 不变且 warmup 提前 | 恢复即峰值（JIT 代码在镜像里） | 无 JIT；PGO+G1 可逼近/持平 JVM（Oracle 口径） |
| 动态能力 | 完整保留 | 完整保留 | 完整保留（恢复后仍是完整 JVM） | 封闭世界，反射/代理/资源需元数据 |
| 改造成本 | 近零（加参数） | 低（训练步骤 + 一致性约束） | 中（资源协调回调 + 厂商 JDK + Linux） | 高（元数据/框架适配 + 构建链） |
| 内存收益 | 多 JVM 共享元数据 | 同左 + 启动 footprint 降 | 镜像恢复，无启动期膨胀 | RSS 几十 MB 级 |
| 成熟度（2026-11） | JDK 5/10/13 起，生产成熟 | 24/25 交付，26 补 ZGC，快速演进 | 非 mainline，厂商构建生产可用 | 生产成熟，框架生态已适配 |
| 典型场景 | 所有 Java 应用的免费午餐 | 长运行服务也要快启动、滚动发布频繁 | serverless/弹性伸缩、JVM 暖机贵的场景 | serverless/CLI/边车、极致内存密度 |

**实践**：四条路线不互斥——CDS 是默认底座，Leyden 在其上加码；CRaC 与 native image 才是「二选一」级别的路线决策（都要改造、都瞄准冷启动）。长运行高吞吐服务通常停在「CDS + Leyden」就够了。

---

## 6. GraalVM 与 native image

### 6.1 GraalVM 组成

**结论**：GraalVM 是基于 HotSpot 的高性能 JDK 发行版 + 一套编译技术栈，三个核心组件（graalvm.org 官方介绍，已核验）：

| 组件 | 是什么 | 与 HotSpot 的关系 |
| --- | --- | --- |
| **Graal 编译器** | Java 写的优化 JIT 编译器 | 通过 JVMCI 替换 C2 作为顶层 JIT（JDK 10 曾实验内置，JEP 317；17 移除，JEP 410） |
| **Truffle** | 语言实现框架 | 用解释器 + 部分求值自动派生 JIT，跑 JS/Python/Ruby 等多语言 |
| **Native Image** | AOT 编译工具 | 把 Java 应用编译成**独立原生可执行文件**，内含精简运行时（Substrate VM），不再需要 JVM |

### 6.2 封闭世界假设与可达性元数据

**结论**：native image 构建期做**静态分析**确定所有可达代码（closed-world assumption），运行时**不能加载构建期未知的类**；反射、动态代理、资源、序列化、JNI 这些「运行时才知道要什么」的特性必须**显式登记元数据**，否则运行时抛 `MissingReflectionRegistrationError`（官方文档原文，已核验）。

**为什么反射必须配置**：`Class.forName("com.foo.Bar")` 的参数是运行时字符串，静态分析无法推断要保留哪个类——构建期不登记，`Bar` 就被当不可达代码裁掉了。这不是 GraalVM 的缺陷，是封闭世界假设的必然代价。

元数据文件（官方文档已核验文件名）：

- 新统一格式：**`reachability-metadata.json`**（含 reflection / jni / resources 等段）；
- 传统分立文件（仍广泛使用，Spring 生态与 tracing agent 的产物）：**`reflect-config.json`、`proxy-config.json`、`resource-config.json`、`serialization-config.json`、`jni-config.json`**；
- 放置位置：classpath 的 `META-INF/native-image/<groupId>/<artifactId>/` 目录。

```json
// reflect-config.json 示例：登记反射访问的类、方法、字段
[
  {
    "name": "com.example.OrderDto",
    "allDeclaredConstructors": true,
    "allDeclaredMethods": true,
    "allDeclaredFields": true
  }
]
```

```bash
# tracing agent：跑一遍应用，自动收集执行到的反射/代理/资源访问
java -agentlib:native-image-agent=config-output-dir=./config -jar app.jar
# 产物放进 META-INF/native-image/ 后构建
native-image -jar app.jar
```

**边界/代价**：agent 只观察**执行到的代码路径**——测试覆盖不全，元数据就不全，线上才炸 `MissingReflectionRegistrationError`。官方建议人工审查生成的配置；第三方库的现成元数据在 `oracle/graalvm-reachability-metadata` 仓库。运行时生成类（CGLIB、ByteBuddy）原则上不支持，需构建期生成或 `predefined-classes-config.json` 的 best-effort 方案。

### 6.3 框架如何自动生成配置

Spring/Quarkus/Micronaut 的 AOT 处理在**构建期**替你做静态分析做不到的事：评估条件装配、确定实际注册的 Bean、生成代理类，并据此产出可达性元数据（Spring 的 `RuntimeHints`/`@RegisterReflectionForBinding` 是手工补充入口）。这是「框架适配 native image」的本质——**把运行时的动态决策提前到构建期**（Spring 侧细节见 5.4 与 [Boot 可执行 JAR](../spring/boot-executable-jar.md)；框架生成配置的具体机制为官方文档指引下的通行口径，见参考资料）。

### 6.4 收益与代价

**收益**（graalvm.org 官方口径）：

- 启动「至 100x 快」（官方宣称，依赖负载， marketing 口径）；无暖机，启动即峰值；
- 不花内存/CPU 在 JIT 上，RSS 几十 MB 级；二进制小、容器镜像轻；
- 攻击面缩小：不可达代码、JIT 基础设施都被裁掉；可内嵌 SBOM。

**代价**：

| 代价 | 说明 |
| --- | --- |
| 构建慢、吃内存 | 静态分析 + 全量编译，大应用构建分钟级、需要数 GB 内存；CI 成本上升 |
| 峰值吞吐可能低于 JIT | 无运行时 profile；CE 版无 PGO 时差距明显（Oracle 2021 年材料称 CE native 比 C2 JIT 慢约 50%，Oracle 版 PGO+G1 可持平——历史口径，量级参考） |
| 动态特性受限 | 反射/代理/资源/序列化/JNI 都要元数据；运行时类生成基本不行 |
| 调试与生态 | 无完整 HotSpot 工具链（JFR/JMX/heap dump 有支持但形态不同）；字节码增强类 agent 不可用 |
| 构建期初始化陷阱 | `--initialize-at-build-time` 的类，其静态状态被「冻结」进镜像——随机数种子、时间戳、环境相关状态要小心 |

### 6.5 Oracle GraalVM vs Community Edition（已核验）

| 维度 | Oracle GraalVM | GraalVM Community Edition |
| --- | --- | --- |
| 许可 | **GFTC**（GraalVM Free Terms and Conditions）：所有用户免费含生产；再分发不得收费 | **GPLv2 + Classpath Exception**（与 OpenJDK 同条款） |
| native image GC | Serial（默认）+ **G1**（`--gc=G1`，仅 Linux）+ Epsilon | Serial + Epsilon；**G1 不可用**（官方文档原文 "not available in GraalVM Community Edition"） |
| PGO（profile-guided optimization） | ✅（`--pgo-instrument` 收集 → `--pgo` 重编译） | ❌（官方文档原文 "PGO is not available in GraalVM Community Edition"） |
| 定位 | 要峰值性能与低延迟的生产 native image | 开源免费、可审计、对峰值要求不极致的场景 |

另一个许可细节（Oracle Support Roadmap 原文）：**GraalVM for JDK 24 是最后一个作为 Oracle Java SE 产品一部分许可/支持的版本**——此后 GraalVM 走自己的 GFTC/OTN 许可线，不再随 Java SE 订阅。

### 6.6 什么时候选 / 不选 native image

**选**：

- **Serverless / scale-to-zero**：冷启动计费、按调用付费，毫秒启动 + 几十 MB RSS 直接省钱；
- **CLI 工具**：`java -jar` 的秒级启动对命令行不可接受，原生二进制即点即用；
- **边车 / 高密度部署**：内存密度决定单机能塞多少实例；
- 框架已适配（Boot 3/Quarkus/Micronaut）且团队愿意承担构建链成本。

**不选**：

- **长运行高吞吐服务**：JIT 的运行时 profile 优势随运行时间放大，native image 的启动收益摊薄到零；Leyden AOT + 紧凑头是更便宜的组合；
- **重反射/动态代理且未适配的遗留框架**：元数据补全成本可能超过收益；
- **依赖字节码增强 agent（APM/热部署）的运维体系**：native image 里 agent 机制不成立；
- **需要完整 JVM 动态能力的场景**：动态类加载、运行时编译、OSGi 等。

**追问：native image 一定比 JVM 快吗？** 启动与内存是，峰值吞吐不一定——CE 无 PGO 时通常低于 C2 JIT；Oracle 版 PGO+G1 官方宣称可持平或更好。**「快」要分清启动快、峰值快、内存省三个维度**，这是选型题的分水岭。

---

## 7. 其他 JVM 实现与硬件适配

### 7.1 Eclipse OpenJ9（IBM 贡献）

**结论**：OpenJ9 是 HotSpot 之外的另一套完整 JVM 实现（IBM 贡献给 Eclipse，IBM Semeru Runtimes 的引擎），主打**低 footprint + 快启动**，面向云/容器场景。当前 v0.63.0（2026-10）支持 OpenJDK 8/11/17/21/25/27（官网已核验）。

与 HotSpot 的关键差异（官方文档已核验）：

| 维度 | OpenJ9 | HotSpot |
| --- | --- | --- |
| JIT | 单一自适应编译器，多优化级别（cold/warm/hot/very hot/scorching）；**JITServer** 可把编译外包给独立进程 | C1/C2 分层 |
| 启动加速 | **Shared Classes Cache（SCC）**：跨进程共享类元数据 + AOT 代码 + JIT profile（`-Xshareclasses`），分层缓存对齐容器镜像层 | CDS/AppCDS/Leyden |
| GC | **策略式**：`-Xgcpolicy:gencon`（默认）/`balanced`/`optavgpause`/`optthruput`/`metronome`/`nogc` | 收集器式：G1/ZGC/Shenandoah/Parallel/Serial/Epsilon |
| 云调优 | `-Xtune:virtualized`（降空闲 CPU 与 footprint）、`-XX:+IdleTuningGcOnIdle` | 容器感知 + G1 归还内存（JEP 346） |
| 快照启动 | **InstantOn**（CRIU 路线，与 CRaC 同方向；官方 Quarkus 基准首响应约 300ms） | CRaC 需厂商构建（5.3） |

官方基准（Open Liberty on JDK 17，**厂商自报口径**）：启动时间为 HotSpot 的 70%、空闲 footprint 69%、负载 footprint 52%。**边界**：换 JVM 是大决策——工具链（jmap/jstack 参数不同）、GC 调优经验、agent 生态都要重验；Semeru 是「OpenJDK 类库 + OpenJ9 引擎」，应用代码无需改，但性能特征与 HotSpot 不同，必须实测。

### 7.2 Azul Prime（Zing）

**结论**：Azul Prime 是商业高性能 JVM（Zing 构建），三件套：**C4 无暂停收集器 + Falcon JIT + ReadyNow**（官网已核验）：

- **C4**（Continuously Concurrent Compacting Collector）：分代、并发标记/搬迁/重映射，靠 **Loaded Value Barrier（LVB，自愈式读屏障）** 实现几乎无 STW；2010 年起在 x86 生产可用（更早跑在 Azul 专用硬件上）。**关键差异：C4 在 JDK 8/11 等老 LTS 上就有**，而 HotSpot 的分代低延迟路线（分代 ZGC）要 21+——这是 ZGC 之前低延迟交易系统的经典选择；
- **Falcon**：基于 **LLVM** 的 JIT，替换 C2，利用现代硬件特性（向量化等）；
- **ReadyNow**：保存/复用 JIT profile，重启即峰值（与 Leyden JEP 515、OpenJ9 SCC 同方向，但早了多年）；Optimizer Hub 可把编译与暖机编排外包到集群服务。

**边界**：商业订阅；LVB 读屏障有常态开销（低分配率场景可用 Hybrid Mode 缓解）；「pauseless」是工程口径（极短 safepoint 仍在），不是字面零停顿。

### 7.3 Android ART 不是 JVM（一句话区分）

ART（Android Runtime）执行的是 **DEX 字节码**（d8 把 Java 源码编成 DEX，不是 JVM 的 class 字节码），Android 7 起采用 **AOT + JIT + 解释器混合**、profile 引导（dex2oat 在设备空闲充电时按 profile 重编译）；每个应用独立进程独立 ART 实例（Android 官方文档已核验）。它不实现 JVM 规范、没有 HotSpot 的 GC/JIT 体系——面试把 ART 当「另一种 JVM」是概念错误，正确说法是「另一个托管运行时，方向（AOT+JIT 混合、profile 引导）与 JVM 生态殊途同归」。

### 7.4 端口变化简表（已核验）

| 版本 | JEP | 端口变化 |
| --- | --- | --- |
| 17 | JEP 391 | 新增 macOS/AArch64（Apple Silicon 原生） |
| 24 | JEP 479 | 移除 Windows 32-bit x86 |

紧凑对象头只覆盖 x64/AArch64（3.5）、JEP 544 的 AOT 代码只支持 x64/AArch64——**64 位双架构是当代 JVM 优化的事实基线**，32 位与小众端口逐步退场。

---

## 8. 虚拟线程对 JVM 内存与 GC 的影响

虚拟线程的 M:N 调度、Continuation、pinning 机制细节归 [虚拟线程与结构化并发](../concurrency/virtual-threads.md)，本文只讲**它对 JVM 内存/GC 层意味着什么**。

### 8.1 栈块改变 GC 压力形态

**结论**：虚拟线程的栈以 **stack chunk 对象**形式放在 Java 堆上（JEP 444 原文），这改变了 GC 压力的「形状」：

| 维度 | 平台线程时代 | 虚拟线程时代 |
| --- | --- | --- |
| 栈内存位置 | OS 栈（堆外，`-Xss` 预留） | **堆内** stack chunk 对象 |
| GC 压力来源 | 业务对象分配 | 业务对象 + **海量小栈块**（挂载/卸载时复制栈帧） |
| 分配率 | 与请求处理相关 | 高并发 IO 下 mount/unmount 频繁，**分配率显著上升** |
| 存活对象形态 | 线程栈是 GC root | **虚拟线程栈不是 GC root**（JEP 444）——阻塞中且不可达的虚拟线程可被回收 |
| 深栈风险 | `-Xss` 触顶 | chunk 是大对象，受 **G1 半 region 限制**（可能小到 512KB 就 StackOverflowError） |

**对 GC 选型的启示**：

- 高并发 IO 服务开虚拟线程后，**年轻代分配率上升、对象更小更碎**——G1 要关注年轻代大小与停顿目标是否还守得住；分代 ZGC 的「低分配停顿风险 + 低堆开销」特性（JEP 439）在这类负载上更从容；
- 百万浅栈线程的 chunk 总量可控（几百字节~几 KB/线程），真正要防的是**每线程挂载昂贵资源**（ThreadLocal 缓存、每线程缓冲区）——那是内存爆炸的主因，不是栈本身；
- 深递归场景注意 G1 region 大小与半 region 限制（调 `-XX:G1HeapRegionSize` 或改算法）。

GC 调优与内存问题排查的完整方法论见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md) 与 [性能工具与排查](performance-tools-and-troubleshooting.md)。

### 8.2 pinning 版本线与监控（JVM 视角）

| 版本 | 事件 | JVM 层含义 |
| --- | --- | --- |
| 21（JEP 444） | synchronized/native 帧 pin 住载体线程 | monitor 归属记在 carrier 上，栈搬不走；pin **不补偿**并行度 |
| 24（JEP 491） | synchronized/Object.wait 不再 pin | monitor 归属改记虚拟线程，mount/unmount 做簿记；`jdk.tracePinnedThreads` 移除 |
| 24+ | `jdk.VirtualThreadPinned` JFR 事件**保留并增强**（携带 pin 原因与 carrier 身份） | **JDK 25 仍有该事件**（JEP 491 明确保留；截至基线未见移除）——监控统一走 JFR |
| 26（JDK-8369238） | 等待其他线程执行类初始化器时不再 pin | JEP 491 的 future work 落地（Oracle 26 Release Notes 已核验） |
| 所有版本 | native/FFM 帧仍 pin | 与 native 代码交互的固有要求 |

```bash
# JDK 21+ 通用：JFR 抓 pin 事件（默认开启，阈值 20ms）
jcmd <pid> JFR.start name=vt duration=60s filename=/tmp/vt.jfr
jfr print --events jdk.VirtualThreadPinned /tmp/vt.jfr
```

### 8.3 与紧凑头/AOT 的交汇

虚拟线程时代堆里多了海量小对象（栈块、Continuation、任务对象）——**正是紧凑对象头收益最大的负载形态**（3.4：小对象占比越高省得越多）。而 AOT 缓存对「虚拟线程 + 大量框架类」的启动收益也显著。三者是同一方向（降低海量轻量并发的单位成本）的不同抓手。

**追问：虚拟线程为什么改变 GC 压力？** 期望答案：栈从堆外 OS 资源变成堆内 chunk 对象，mount/unmount 复制栈帧产生额外分配；高并发 IO 下分配率上升、对象更小更碎；栈不再是 GC root，阻塞线程可被回收。所以 GC 选型要看分配率与停顿目标，而不是沿用平台线程时代的经验。

---

## 9. 升级与选型建议

### 9.1 JDK 8→17/21/25 迁移：JVM 层注意事项

| # | 事项 | 版本归属 | 动作 |
| --- | --- | --- | --- |
| 1 | **CMS 没了** | 14 移除（JEP 363） | CMS 调优经验作废；默认 G1，低延迟需求评估 ZGC/Shenandoah |
| 2 | **GC 日志参数换新** | 9 起（JEP 271） | `-XX:+PrintGCDetails -Xloggc:...` → `-Xlog:gc*:file=gc.log:time,uptime,level,tags`；旧解析脚本要重写 |
| 3 | **强封装** | 16 默认 deny（396）、17 彻底（403） | `jdeps --jdk-internals` 扫内部 API 依赖；反射开口用 `--add-opens java.base/java.lang=ALL-UNNAMED` 等；`--illegal-access` 在 17 已作废 |
| 4 | **偏向锁没了** | 15 默认禁用（JEP 374）→ 18 选项 obsolete（JDK-8256425） | 无竞争 synchronized 密集的老代码做锁性能回归；18 之后连参数回退都不可能，多数应用无感、少数退化 |
| 5 | **PermGen 参数作废** | 8 起（JEP 122） | `MaxPermSize` → `MaxMetaspaceSize`；类加载器泄漏改查 native 内存（NMT） |
| 6 | **Unsafe 内存方法退场** | 23 废弃（471）、24 警告（498） | 依赖库升级到 VarHandle/FFM 实现；自研代码迁移；`--sun-misc-unsafe-memory-access=allow` 只是逃生门 |
| 7 | **Nashorn 没了** | 11 废弃（335）、15 移除（372） | 脚本引擎迁 GraalVM JS 等 |
| 8 | **容器感知** | 10 引入、8u191 回移 | 容器堆参数用 `-XX:MaxRAMPercentage=75` 形态；确认 cgroup v2 支持（较新更新版本） |
| 9 | **javax → jakarta** | 生态（Boot 3 / Jakarta EE 9+），**不是 JVM 变更** | 常与 JDK 升级一起踩：Boot 3 要 Java 17+ 且全量 jakarta 命名空间；两件事分开排期 |
| 10 | **preview 特性绑定** | 各版本 | 用了 `--enable-preview` 的代码跨版本不保证兼容；LTS 上生产只用转正特性 |

```bash
# GC 日志迁移示例（8 → 17/21/25）
# 旧：java -XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:gc.log -jar app.jar
java -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m -jar app.jar

# 强封装开口示例（迁移期续命，同时记债）
java --add-opens java.base/java.lang=ALL-UNNAMED \
     --add-opens java.base/java.util=ALL-UNNAMED -jar app.jar

# 容器内存百分比（10+ / 8u191+）
java -XX:MaxRAMPercentage=75.0 -XX:InitialRAMPercentage=50.0 -jar app.jar
```

**实践**：迁移顺序建议「先升运行时不改代码（17/21/25 对 8 的字节码向后兼容）→ 修强封装与废弃 API → 换 GC 与日志参数 → 最后才动语言特性」。封装债务（`--add-opens` 清单）要登记造册——它会挡住 AOT 缓存（4.6）与未来的完整性限制（JEP 500）。

### 9.2 GC 按版本选型表

| 运行版本 | 可选收集器 | 默认 | 选型建议 |
| --- | --- | --- | --- |
| JDK 8 | Parallel（PS+PO）、CMS、G1（需显式开）、Serial | Parallel（server） | 吞吐批处理 Parallel；低延迟 CMS（但 14 后没了，升级要换）；大堆 G1 |
| JDK 11 | + ZGC 实验、Shenandoah（12+ 实验）、Epsilon | G1 | 生产默认 G1；ZGC 实验只试点 |
| JDK 17 | G1、ZGC（非分代，production）、Shenandoah、Parallel、Serial、Epsilon | G1 | 默认 G1；低延迟大堆 ZGC/Shenandoah；**没有分代 ZGC** |
| JDK 21 | + **分代 ZGC**（opt-in `-XX:+ZGenerational`） | G1 | 低延迟优先分代 ZGC；虚拟线程高并发 IO 负载重点评估 |
| JDK 23 | 分代 ZGC 成默认（非分代废弃） | G1 | `-XX:+UseZGC` 即分代 |
| JDK 25 | G1、分代 ZGC（非分代已移除）、Shenandoah、Parallel、Serial、Epsilon | G1 | G1 + 紧凑头 + AOT 是通用组合；亚毫秒停顿需求上分代 ZGC |
| JDK 27 | 同 JDK 25 | G1（**所有环境**） | JEP 523 取消「≤1 CPU 或 <1792MB 内存选 Serial」的 ergonomics；受限环境默认值变化，升级要复测 footprint/吞吐 |

收集器机制与调优细节见 [G1](g1-collector.md)、[ZGC 与 Shenandoah](zgc-and-shenandoah.md)、[GC 调优与内存问题](gc-tuning-and-memory-issues.md)。**版本归属高频错点**：分代 ZGC 是 21（JEP 439）不是 17；ZGC 转正是 15（JEP 377）不是 11；Shenandoah 转正是 JEP 379 不是 377；CMS 移除是 14 不是 17。

### 9.3 「该不该升 25」的判断框架

**结论**：2026-11 这个时间点，**新项目直接 25，存量 17/21 按依赖兼容与支持周期排期升 25**。判断维度：

| 维度 | 升 25 的理由 | 暂缓的理由 |
| --- | --- | --- |
| 支持周期 | Oracle premier 到 2030-09；17 的 premier 2026-09 已到 | 依赖库还没宣布支持 25 |
| 许可 | Oracle JDK 25 NFTC 免费到 2028-09；**Oracle JDK 21 已于 2026-10 转 OTN** | 用 Temurin/Corretto 则无此压力，可按自己节奏 |
| JVM 收益 | 紧凑头（-22% 堆口径）、AOT 缓存（启动 -40%+）、JEP 491 虚拟线程不 pin、ScopedValue 转正 | 收益要实测；封装债务挡住 AOT |
| 生态 | Boot 3.x 支持 17/21/25，Boot 4 基线 17 + 支持 25 | 老框架/agent 未适配强封装与 Unsafe 退场 |
| 未来 | 26/27 的能力（AOT 任意 GC、紧凑头默认、G1 全环境默认）会在 29 LTS 汇合，25 是跳板 | 追非 LTS（26/27）生产不可取 |

**追问：21 升 25 的 JVM 层收益具体是什么？** 期望答案：① 紧凑对象头转正（官方 JDK 21 没有此特性，Amazon 等厂商有回移构建）；② AOT 缓存三步走（24 类加载链接 + 25 命令行简化与方法 profile）；③ 虚拟线程 synchronized 不 pin（24）+ 类初始化等待不 pin（26 方向）；④ G1 late barrier（24）降 C2 开销；⑤ Unsafe 退场路线明确（23/24）。语言层的 Sequenced Collections 之后还有 ScopedValue 转正等。**能按版本归属说出这五条，比「25 更新更快」有说服力得多。**

---

## 10. 高频追问集

**Q1：为什么 6 个月一版还要 LTS？**
期望答案：特性交付节奏与企业稳定性诉求解耦。6 个月一版让特性小步快跑（不成熟就 preview 迭代，不推迟火车）；LTS 是厂商对特定版本的长期支持承诺（Oracle 每 2 年一个：17/21/25），企业锚定 LTS 获得几年更新窗口。LTS 不是技术分级——21 和 22 的 JVM 没有「质的代差」，差的是支持周期。版本号编码时间（JEP 322），不编码重要性。

**Q2：native image 为什么反射要配置？**
期望答案：封闭世界假设——构建期静态分析确定所有可达代码，运行时不能加载未知类。`Class.forName(字符串)` 的目标运行时才知道，静态分析推断不出，不登记就被裁剪，运行时抛 `MissingReflectionRegistrationError`。所以要 reflect-config.json / reachability-metadata.json 显式登记，或用 tracing agent 跑一遍收集（只覆盖执行到的路径），框架（Spring AOT 等）在构建期自动生成。这是用构建期确定性换毫秒启动的必然代价。

**Q3：CRaC 和 CDS 的区别？**
期望答案：缓存对象不同。CDS/AppCDS/Leyden 缓存类元数据/加载链接结果/profile（静态产物），每次启动仍要初始化与 JIT 暖机；CRaC 快照整个已暖机进程（堆 + JIT 代码 + 线程），restore 即峰值，代价是要协调活资源（beforeCheckpoint/afterRestore 关连接、restore 重建）、仅 Linux、依赖厂商构建（截至 2026-11 未进 mainline JDK）。CDS 无感免费，CRaC 是改造换数量级。

**Q4：紧凑对象头省在哪？**
期望答案：对象头 12/16B → 8B（mark word 与压缩 klass 指针合并成一个 64-bit 字：22 位 class 指针 + 31 位 hash + 4 位 Valhalla 预留 + 4 位 GC 年龄 + 1 位自转发 + 2 位锁 tag）。堆里 20%+ 存活数据是对象头，小对象越多省越多；官方口径 SPECjbb2015 堆 -22%、CPU -8%、GC 次数 -15%。版本线：24 实验（450）→ 25 转正仍需显式开（519）→ 27 默认（534）。约束：x64/AArch64、必须压缩类指针（约 400 万类上限）、与旧式栈锁互斥、非 ZGC 堆 >8TB 禁用。

**Q5：Leyden 和 GraalVM 什么关系？**
期望答案：两条 AOT 路线，哲学不同。Leyden 是 HotSpot 内的渐进式 AOT：缓存类加载链接/profile（未来还有代码），开放世界保留、JIT 保留、缓存失效优雅回退，零代码改造。GraalVM native image 是封闭世界全量静态编译：构建期确定一切，产物是独立二进制，无 JIT，动态特性要元数据。历史上 Graal 编译器曾内置 JDK（10 实验 JIT、9 jaotc），17 移除（JEP 410）后 Graal 归 GraalVM、官方 AOT 归 Leyden 重启。两者可叠加的场景少，更多是按负载二选一。

**Q6：JDK 21 升 25 的 JVM 层收益？**
期望答案：见 9.3 追问——紧凑头转正、AOT 缓存（类加载链接 + 方法 profile + 一步训练）、虚拟线程 synchronized 不 pin（24）、G1 late barrier 降 C2 开销（24）、Unsafe 退场路线（23/24）。外加许可因素：Oracle JDK 21 的 NFTC 免费窗口 2026-09 已结束。

**Q7：虚拟线程为什么改变 GC 压力？**
期望答案：栈从堆外 OS 资源变成堆内 stack chunk 对象，mount/unmount 复制栈帧带来额外分配；高并发 IO 下分配率上升、对象更小更碎；虚拟线程栈不是 GC root，阻塞中不可达的线程可被回收。选型启示：关注年轻代分配率与停顿目标（G1 调参或分代 ZGC），防每线程昂贵 ThreadLocal 资源，深栈注意 G1 半 region 限制。监控用 JFR `jdk.VirtualThreadPinned`（24 起增强、25 仍在）。

**Q8：你们线上用哪个 JDK、哪个 GC、为什么？（开放题模板）**
期望答案结构：版本 + 发行版 + 许可理由（如「Temurin 21，GPLv2+CE 无许可压力，Boot 3.2 依赖 21 的虚拟线程」）→ GC 与理由（「G1 默认，P99 目标 200ms 够用；评估过分代 ZGC 但堆不大收益有限」）→ 升级计划（「25 的紧凑头与 AOT 在压测，封装债务清完就升」）。有数字讲数字，没数字讲判断框架——面试官要的是**你知道自己在用什么、为什么、边界在哪**。

---

## 11. 参考资料

### 官方 JEP（本文全部编号与版本归属的核验来源，openjdk.org）

- 发布模型：JEP 322 Time-Based Release Versioning（JDK 10）— <https://openjdk.org/jeps/322>
- JDK 8/9：JEP 122（Remove PermGen）、248（G1 默认）、261（模块）、271（统一 GC 日志）、254（Compact Strings）、295（jaotc）、197（分段 Code Cache）— `https://openjdk.org/jeps/<编号>`
- JDK 10/11：JEP 310（AppCDS）、307（G1 并行 Full GC）、317（Graal 实验 JIT）、333（ZGC 实验）、318（Epsilon）、330（单文件运行）、335（Nashorn 废弃）、321（HTTP Client）
- JDK 12~16：JEP 189（Shenandoah 实验）、344（G1 可中断混合回收）、346（G1 归还内存）、350（动态 CDS）、363（CMS 移除）、358（Helpful NPE）、364/365（ZGC macOS/Windows）、377（ZGC 转正）、379（Shenandoah 转正）、374（偏向锁废弃）、372（Nashorn 移除）、378（Text Blocks）、376（ZGC 并发栈处理）、396（默认强封装）、395（Records）
- JDK 17：JEP 403（强封装）、410（移除实验 AOT/Graal JIT）、409（Sealed）、391（macOS/AArch64）
- JDK 18/22：JDK-8256425（偏向锁选项 obsolete，见 JDK 18 Release Notes）、JEP 416（反射改 MethodHandle）、JEP 423（G1 Region Pinning）、JEP 454（FFM API）
- JDK 21/23：JEP 439（分代 ZGC）、444（虚拟线程）、431（Sequenced Collections）、474（ZGC 分代默认）、471（Unsafe 内存方法废弃）
- JDK 24：JEP 450（紧凑头实验）、483（AOT 类加载链接）、475（G1 late barrier）、490（ZGC 非分代移除）、491（虚拟线程不 pin）、498（Unsafe 警告）、479（移除 Win32）
- JDK 25：JEP 519（紧凑头转正）、514（AOT 命令行）、515（AOT 方法 profiling）、506（Scoped Values）、512（Compact Source Files）、513（Flexible Constructor Bodies）
- JDK 26/27/28：JEP 516（AOT 任意 GC）、522（G1 减同步）、500（final 警告）、534（紧凑头默认，Release 27）、523（G1 全环境默认，Release 27）、544（AOT 代码编译，目标 28 未发布）；JDK 26 特性清单 — <https://openjdk.org/projects/jdk/26>

### 官方政策与文档

- Oracle Java SE Support Roadmap（LTS 节奏、支持日期、NFTC/OTN 切换，2026-10-20 更新）— <https://www.oracle.com/java/technologies/java-se-support-roadmap.html>
- Oracle JDK License FAQ（NFTC/OTN/GPLv2+CE 版本切分表）— <https://www.oracle.com/java/technologies/javase/jdk-faqs.html>
- JDK 10 Release Notes / JDK-8146115（容器感知、UseContainerSupport、RAMPercentage、8u191 回移）— <https://www.oracle.com/java/technologies/javase/10-relnote-issues.html>、<https://bugs.openjdk.org/browse/JDK-8146115>
- JDK 18 Release Notes（JDK-8256425：偏向锁选项 obsolete、只警告并被忽略）— <https://www.oracle.com/java/technologies/javase/18-relnote-issues.html>
- JDK 26 Release Notes（JDK-8369238 虚拟线程类初始化等待不 pin）— <https://www.oracle.com/java/technologies/javase/26all-relnotes.html>
- GraalVM 介绍（组件、GFTC/CE 许可、封闭世界、100x 宣称）— <https://www.graalvm.org/latest/introduction/>
- Native Image 可达性元数据（reachability-metadata.json、MissingReflectionRegistrationError）— <https://www.graalvm.org/latest/reference-manual/native-image/metadata/>
- Tracing Agent（config-output-dir、传统五个 config 文件名、META-INF/native-image）— <https://www.graalvm.org/latest/reference-manual/native-image/metadata/AutomaticMetadataCollection/>
- Native Image Build Output（G1 仅 Oracle 版、PGO 仅 Oracle 版、Serial 默认）— <https://www.graalvm.org/latest/reference-manual/native-image/overview/BuildOutput/>
- 第三方库元数据仓库 — <https://github.com/oracle/graalvm-reachability-metadata>
- CRaC 项目官网（API、jcmd JDK.checkpoint、CRaCRestoreFrom、厂商构建、框架支持、基准）— <https://crac.org/>
- Azul CRaC 产品页与 Zulu with CRaC 支持平台（17/21/25/27，Linux）— <https://www.azul.com/products/components/crac/>、<https://docs.azul.com/core/supported-platforms>
- Eclipse OpenJ9 官网（v0.63.0、SCC、GC 策略、InstantOn、官方基准）— <https://eclipse.dev/openj9/>；GC 策略与 -Xtune 文档 — <https://eclipse.dev/openj9/docs/xtune/>
- Azul Prime（C4/LVB、Falcon/LLVM、ReadyNow）— <https://www.azul.com/products/prime/>、<https://docs.azul.com/prime/c4-garbage-collection>
- Android ART（DEX、AOT+JIT 混合、dex2oat）— <https://source.android.com/docs/core/runtime/configure>、<https://developer.android.com/guide/platform>
- Spring Boot Native Images 章节 — <https://docs.spring.io/spring-boot/reference/packaging/native-image/index.html>

### 源码锚点（本轮核验）

- `src/hotspot/share/oops/markWord.hpp`（openjdk/jdk master，已核验）：紧凑头注释 `klass:22 hash:31 valhalla:4 age:4 self-fwd:1 lock:2`；`klass_bits=22`、`klass_shift=42`、`hash_bits=31`、`hash_shift=11`、`age_shift=3`、`self_fwd_shift=2`、`lock_bits=2`；锁状态 `fast_locked_value=0`、`lock_neutral_value=1`、`monitor_value=2`、`marked_value=3`
- `src/hotspot/share/cds/`（openjdk/jdk master 目录，已核验）：`aotClassLinker`、`aotCacheAccess`、`aotClassInitializer`、`aotMappedHeap*`（映射式）与 `aotStreamedHeap*`（流式，JEP 516）、`archiveBuilder` 等
- `src/hotspot/share/runtime/objectMonitor.hpp`（重量级锁独立结构，紧凑头 monitor tag 的落点）
- 虚拟线程侧锚点（`VirtualThread#mount/#unmount`、`Continuation#yield`、stack chunk）见 [虚拟线程专题](../concurrency/virtual-threads.md) 的核验清单，本文不重复

### 未逐字核实项（诚实声明）

1. **JDK 8 server 默认 Parallel Scavenge + Parallel Old、lambda→invokedynamic（indy 为 JDK 7 JSR 292）**：通行口径，无对应 JEP，本轮未抓取 JDK 8 官方文档原文。
2. **Helpful NPE「JDK 15 起默认开启」**：JEP 358 原文只说引入时默认关、计划后续默认开；15 这个确切版本为通行口径。
3. **JEP 450 的 JVMCI/x64 互斥约束在 JDK 25/27 的现状**：JEP 519/534 未重述，未逐字核验是否已解除；正文按实验阶段口径表述并注明。
4. **Spring AOT 构建期处理细节**（条件装配评估、生成初始化代码与 reflect-config.json）：Spring 官方文档指引下的通行口径，本轮只抓取 native-image 章节索引页。
5. **OpenJ9/Azul 的性能数字**：厂商自报基准，非第三方验证；Azul「C4 比 HotSpot 快 20~50%」等营销口径未采用为结论。
6. **CRaC crac.org 基准**（Spring Boot 38ms vs 3898ms 等）：项目自测、旧 jdk14-crac 硬件，量级参考。
7. **GraalVM「至 100x 启动」与 CE/Oracle 峰值差距**：官方宣称/历史材料口径，依赖负载，正文已标注。
8. **JEP 544 数字**：来自 JDK 28 early-access（未发布版本），不作生产承诺。
9. **Oracle JDK 21 转 OTN 的确切版本号切分**（21.0.12/21.0.12.1 与 21.0.13）：FAQ 表格与 roadmap 已核验到月份粒度（2026-09/2026-10-20），个别小版本号细节来自第三方解读，正文以官方月份口径为准。
10. **JDK 18 偏向锁的措辞**：Oracle JDK 18 Release Notes 的标题是 "Obsoleted Biased-Locking"（选项 obsolete、设置被忽略），正文按此表述；未逐字核实 JDK-8256425 补丁是否删除了全部 C++ 实现代码，「彻底移除」以「无法再开启」的工程口径表述。

---

## 附：一页速记

1. **发布模型**：JEP 322 时间驱动，6 个月一版（3/9 月），版本号编码时间；LTS = 8/11/17/21/25，17 起每 2 年一个（下一个 29，2027-09）。非 LTS 只有约 6 个月更新。
2. **许可**：Oracle JDK 走 NFTC（LTS 免费到下一个 LTS 后一年：17→2024-09、21→2026-09、25→2028-09），之后转 OTN；OpenJDK 发行版 GPLv2+CE 永久免费。**2026-10 起 Oracle JDK 21 更新已转 OTN**。
3. **GC 主线**：8 Parallel 默认 → 9 G1 默认（248）→ 11/12 ZGC/Shenandoah 实验（333/189）→ 14 CMS 移除（363）→ 15 转正（377/**379**）→ 21 分代 ZGC（439）→ 23 分代默认（474）→ 24 非分代移除（490）→ 27 G1 全环境默认（523）。
4. **启动主线**：CDS（5）→ AppCDS（10，310）→ 动态 CDS（13，350）→ jaotc 失败（9，295→17 移除 410）→ Leyden：24 类加载链接（483）→ 25 一步训练（514）+ 方法 profile（515）→ 26 任意 GC 对象缓存（516）→ 28 目标 AOT 代码（544，未发布）。
5. **封装主线**：9 模块（261）→ 16 默认 deny（396）→ 17 illegal-access 作废（403）→ 23/24 Unsafe 内存方法废弃（471）→ 警告（498）。`--add-opens` 是迁移逃生门，也是 AOT 缓存的拦路虎。
6. **紧凑对象头**：12/16B → 8B；位布局 klass:22 / hash:31 / Valhalla:4 / age:4 / self-fwd:1 / lock:2（markWord.hpp 已核验）；monitor 不再写头里。24 实验（450）→ 25 转正仍 opt-in（519，`-XX:+UseCompactObjectHeaders`）→ 27 默认（534）。官方口径：SPECjbb 堆 -22%、CPU -8%、GC 次数 -15%。约束：x64/AArch64、压缩类指针必须开（约 400 万类）、旧式栈锁互斥、非 ZGC >8TB 禁用。
7. **Leyden 工作流**：训练 `java -XX:AOTCacheOutput=app.aot -cp app.jar App` → 生产 `java -XX:AOTCache=app.aot ...`；缓存失效警告回退（auto）；一步式建缓存子调用双倍堆；classpath 只支持 JAR、禁 --add-opens、自定义加载器类不缓存（Boot fat jar 中招）。PetClinic 启动 -42%（483）/-41%（516）。
8. **CRaC**：快照整个已暖机进程（堆+JIT 代码），restore 毫秒级；`org.crac` Resource 协调活资源；`jcmd <pid> JDK.checkpoint` / `-XX:CRaCRestoreFrom`；仅 Linux；**未进 mainline JDK**，用 Azul Zulu/Liberica 等厂商构建；Boot 3.2+ 支持。
9. **native image**：封闭世界静态分析，反射/代理/资源/序列化要元数据（reachability-metadata.json 或传统 reflect-config.json 等，META-INF/native-image/）；tracing agent 只覆盖执行到的路径。Oracle 版 GFTC 免费含生产、独有 G1+PGO；CE GPLv2+CE、只有 Serial。选：serverless/CLI/边车；不选：长运行高吞吐、重反射未适配、依赖 agent。
10. **其他 JVM**：OpenJ9（SCC+AOT、-Xgcpolicy 策略式 GC、JITServer、InstantOn）；Azul Prime（C4 无暂停 + Falcon/LLVM + ReadyNow，老 LTS 也有低延迟）；ART 不是 JVM（DEX 字节码、AOT+JIT 混合）。端口：17 加 macOS/AArch64（391），24 删 Win32（479）。
11. **虚拟线程 × JVM**：栈是堆上 chunk（分配率上升、对象更碎、栈非 GC root、G1 半 region 限制）；pinning：21 synchronized/native pin → 24 JEP 491 修复 synchronized/Object.wait → 26 类初始化等待不 pin；native 仍 pin；监控 JFR `jdk.VirtualThreadPinned`（25 仍在）。
12. **升级清单**：CMS→G1/ZGC、GC 日志换 -Xlog、强封装 --add-opens、偏向锁回归测试、MaxPermSize→MaxMetaspaceSize、Unsafe 迁 VarHandle/FFM、javax→jakarta 是生态不是 JVM。
13. **选型一句话**：长运行服务 = G1/分代 ZGC + 紧凑头 + Leyden AOT；冷启动敏感 = CRaC 或 native image 二选一；CDS 是所有人的免费底座。

**一句话**
> JVM 的版本演进不是「新特性清单」，而是三条主线的持续交易：**用并发换停顿、用构建期工作换启动时间、用封装换完整性**——知道每个 JEP 在哪条线上、代价由谁承担，就知道该升哪个版本、该选哪条路线。
