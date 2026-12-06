# JVM 常见面试题总结

> 一句话概括：JVM 面试考的从来不是"背参数"，而是"你能不能为 **内存管理 + 类加载 + 字节码执行 + 垃圾收集** 这套运行时体系说清楚每个设计**靠什么机制成立、在哪里会失效、代价是什么、真实项目里怎么选怎么查**"。

预计阅读时间：大约 95 分钟

本文按面试真实提问顺序组织：运行时内存区域 → 对象 → 类加载 → 字节码与执行 → GC 基础 → 垃圾收集器 → 调优与排查 → 版本演进与生态 → 快问快答。每题都给出**一句话结论 + 展开要点 + 追问方向**，方便临场组织语言。

**版本基线**：以 **JDK 25 LTS**（HotSpot，OpenJDK jdk25u）为基线，JDK 8/11/17/21 的差异均注明（PermGen→Metaspace、CMS 移除、偏向锁废弃、分代 ZGC、紧凑对象头等）；文中 JEP 编号与版本归属已逐一对照 openjdk.org/jeps 核验（清单见第 11 节）。**总结给结论与索引，机制细节与源码走读见各专题**——本文只点关键锚点，不复述专题的源码细节。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"永久代为什么被元空间取代"，答"因为永久代会 OOM"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> JDK 8 用 JEP 122 移除了永久代，类元数据改放**本地内存的 Metaspace**。**这么设计是因为永久代大小难调**——`-XX:MaxPermSize` 设小了频繁 `OOM: PermGen space`，设大了浪费；而类元数据的生命周期跟类加载器绑定，放本地内存按加载器分配、加载器死亡即回收，更自然。**但边界在于 Metaspace 不是无限**：默认上限是本地内存，动态生成类（CGLIB/Groovy）+ 加载器泄漏照样 OOM；JDK 16 的 Elastic Metaspace（JEP 387）才改善了内存归还。我们线上统一设 `-XX:MaxMetaspaceSize` 封顶 + 监控，并预配 `HeapDumpOnOutOfMemoryError`，出过一次 Groovy 脚本加载器泄漏，靠 MAT 分析加载器定位。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | `-Xms/-Xmx` 什么意思、jstack 怎么用 | 知道常用参数与工具 |
| 懂不懂原理 | 双亲委派为什么、G1 怎么做到可预测停顿 | 能讲清类加载、GC 算法、JIT 机制 |
| 能不能扛事 | 线上 Full GC 频繁 / OOM 怎么查 | 有 SOP（GC 日志 → dump → MAT）和工程预案 |
| 有没有判断力 | 这个场景该不该上 ZGC / native image | 能说"不该用"的理由与替代方案 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.1~2.4、5.1~5.2、9 快问快答 |
| 中级（1~3 年） | 3、4、5 全部，6.1~6.3 |
| 高级（3 年+） | 6.4~6.7、7 调优排查、8 版本演进 |
| 选型/架构 | 6.7 收集器选型、7.1、7.7 容器、8.3~8.5 启动加速、8.8 升级建议，重点看每节"边界"段落 |

### 0.4 专题目录

本主题按「一份总结 + 若干专题」组织，深入细节见下表（新增专题后请同步补充，并在专题文档开头加回本文的链接）：

| 文档 | 内容 |
| --- | --- |
| [运行时内存区域与对象布局](memory-areas-and-object-layout.md) | 堆栈元空间演进、对象创建与 TLAB、对象头/压缩指针、String 常量池与 intern、直接内存 |
| [类加载机制](class-loading-and-linking.md) | 加载/链接/初始化、clinit 时机、双亲委派与打破（SPI/Tomcat/热部署）、自定义 ClassLoader 与类卸载 |
| [字节码与执行引擎](bytecode-and-execution-engine.md) | class 文件结构、栈帧与操作数栈、五条 invoke 指令、静态/动态分派与 vtable/itable、invokedynamic 与 Lambda、解释器 |
| [JIT 编译与优化](jit-compilation-and-optimizations.md) | 分层编译、OSR、内联/逃逸分析/锁消除、去优化与 Code Cache、AOT 与 Leyden |
| [GC 基础与算法](gc-fundamentals-and-algorithms.md) | 可达性分析与 GC Roots、四种引用、三色标记与 SATB/增量更新、三大算法、分代假说与卡表、安全点与 STW |
| [经典收集器：Serial、Parallel、CMS](classic-collectors-and-cms.md) | 吞吐-暂停权衡、Serial/Parallel 机制、CMS 四阶段与失败模式、CMS 移除原因、Epsilon、选型 |
| [G1 收集器](g1-collector.md) | Region/Humongous、RSet 与卡表、Young/Mixed GC、IHOP、暂停预测、evacuation failure 与调优 |
| [ZGC 与 Shenandoah](zgc-and-shenandoah.md) | 着色指针/加载屏障、多重映射（非分代）、分代 ZGC 演进（JEP 439/474/490）、Shenandoah、低延迟选型 |
| [GC 调优与内存问题](gc-tuning-and-memory-issues.md) | 参数体系、GC 日志解读、OOM 分类、堆 dump 与 MAT、典型调优案例、容器内存 |
| [JVM 性能排查工具链](performance-tools-and-troubleshooting.md) | jcmd/attach 机制、JFR/JMC、线程分析、CPU 飙高 SOP、async-profiler 火焰图、Arthas、NMT 与堆外排查 |
| [JVM 版本演进与生态](jvm-evolution-and-ecosystem.md) | JDK 8→25 关键变更、紧凑对象头、Leyden AOT、GraalVM/native image、CRaC、OpenJ9、升级选型 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

### 0.5 本文目录

1. 运行时内存区域
2. 对象：创建、布局与访问
3. 类加载机制
4. 字节码与执行引擎
5. GC 基础：可达性、算法与安全点
6. 垃圾收集器：从 Serial 到分代 ZGC
7. GC 调优与内存问题排查
8. JVM 版本演进与生态
9. 快问快答 40 题
10. 面试答题模板与反问
11. 参考资料
附：一页速记

---

## 1. 运行时内存区域

### 1.1 分区全景：线程私有 vs 共享

**结论**：JVM 内存 ≠ 堆 + 栈。按 JVMS 分为**线程私有**的程序计数器、虚拟机栈、本地方法栈，与**线程共享**的堆、方法区；HotSpot 另有堆外的直接内存与 Code Cache。

| 区域 | 线程归属 | 存什么 | 异常 |
| --- | --- | --- | --- |
| 堆（Heap） | 共享 | 对象实例、数组 | `OOM: Java heap space` |
| 虚拟机栈 | 私有 | 栈帧（局部变量表/操作数栈/动态链接/返回地址） | `StackOverflowError` / OOM |
| 本地方法栈 | 私有 | native 方法调用 | SOF / OOM |
| 程序计数器（PC） | 私有 | 当前字节码行号 | **唯一未规定 OOM 的区域** |
| 方法区（HotSpot：元空间） | 共享 | 类元数据、运行时常量池 | `OOM: Metaspace` |
| 直接内存 | 堆外 | NIO 直接缓冲区 | `OOM: Direct buffer memory` |
| Code Cache | 堆外 | JIT 编译后的本地代码 | 满则停止编译（性能骤降，非 OOM） |

**追问：为什么程序计数器没有 OOM？**
它只存一个极小的行号/地址，生命周期随线程，空间需求恒定且可忽略，JVMS 是唯一没规定 OOM 的区域。

**追问：方法区是规范还是实现？**
方法区是 **JVMS 的抽象规范**；永久代（PermGen）是 HotSpot ≤ JDK 7 的实现，元空间（Metaspace）是 JDK 8+ 的实现。**"方法区 = 永久代"是错的**——其他 JVM（如 JRockit）从来没有永久代。

### 1.2 永久代 → 元空间：为什么（必考）

**结论**：JDK 8（JEP 122）移除永久代，类元数据移入**本地内存**的 Metaspace；字符串常量池 JDK 7 已移入堆，类静态变量随 JEP 122（JDK 8）移入堆。

- **永久代的问题**：固定大小难调（`MaxPermSize` 设小频繁 OOM、设大浪费）；类元数据回收条件苛刻、GC 效率低；JRockit 本无永久代。
- **JEP 122 去向**：类元数据 → 本地内存（按加载器分配，加载器死亡即释放）；interned strings 与类静态变量 → 堆。
- **参数语义**：`MetaspaceSize` 是**触发 Full GC 的初始高水位阈值**（非初始大小）；`MaxMetaspaceSize` 默认无上限（受本地内存限制）。
- **JDK 16 Elastic Metaspace（JEP 387）**：buddy 分配 + 按需 commit/uncommit，更及时归还空闲内存给 OS。
- **压缩类空间**：`UseCompressedClassPointers` 把类指针压缩进独立的 Compressed Class Space（`CompressedClassSpaceSize` 默认预留 1GB），与堆压缩指针是两套机制。

**追问：元空间还会 OOM 吗？**
会。默认上限是本地内存，动态生成类（CGLIB/Groovy/JSP）+ 加载器泄漏照样 `OOM: Metaspace`。生产建议设 `MaxMetaspaceSize` 封顶 + 监控 + OOM 自动 dump。深入见 [运行时内存区域与对象布局](memory-areas-and-object-layout.md)。

### 1.3 运行时常量池 vs 字符串常量池

**结论**：两者不是一回事——运行时常量池**每个类一份**、在方法区（元空间）；字符串常量池（StringTable）**全局一份**、JDK 7+ 在堆。

| 维度 | 运行时常量池 | 字符串常量池（StringTable） |
| --- | --- | --- |
| 位置 | 方法区（元空间） | 堆（JDK 6 在永久代，JDK 7+ 移入堆） |
| 粒度 | 每个类/接口一份 | 全局唯一 |
| 内容 | class 文件常量池：字面量 + 符号引用 | 驻留字符串的引用 |
| 回收 | 类卸载时回收 | 池中字符串可被 GC（在堆上） |

**追问：`String s = new String("a")` 创建几个对象？**
若池中无 "a"：2 个（常量池一个 + 堆一个）；若已有：1 个（仅堆）。`intern()` 的语义演进见 2.7。

### 1.4 直接内存

**结论**：直接内存不在堆内，但同样会 OOM；NIO 用它做零拷贝，回收依赖 Cleaner（虚引用）。

- `DirectByteBuffer` / `Unsafe.allocateMemory` 分配堆外内存，IO 时避免"堆 ↔ 原生"的一次拷贝（零拷贝）。
- `-XX:MaxDirectMemorySize` 不设时默认约等于 `-Xmx`。
- **回收链**：`DirectByteBuffer` 对象被 GC → 其 Cleaner（虚引用）触发 → 释放堆外内存。`System.gc()` 可促进回收；`-XX:+DisableExplicitGC` 禁掉显式 GC 后，直接内存可能迟迟不释放而 OOM（RMI 场景经典坑）。
- Netty 用 `PooledByteBufAllocator` 自管理池化堆外内存，不完全依赖这套机制。

**追问：直接内存为什么快？**
省掉堆内缓冲区到原生缓冲区的一次复制；但分配/释放比堆慢，适合长期复用的大缓冲区，不适合频繁小对象。深入见 [运行时内存区域与对象布局](memory-areas-and-object-layout.md)。

### 1.5 各区域 OOM 与 SOF 速查

| 异常 | 区域 | 常见原因 |
| --- | --- | --- |
| `Java heap space` | 堆 | 泄漏 / 大对象 / 堆太小 |
| `GC overhead limit exceeded` | 堆 | 98% 时间 GC 却回收不到 2% |
| `Metaspace` | 元空间 | 动态类生成 / 加载器泄漏 |
| `Compressed class space` | 压缩类空间 | 超过 `-XX:CompressedClassSpaceSize`（默认 1GB） |
| `Out of swap space?` | native 内存 | native 内存/交换空间耗尽 |
| `unable to create new native thread` | 原生 | 线程数超 OS 限制 / 栈太大 |
| `Direct buffer memory` | 直接内存 | NIO 缓冲区未释放 |
| `StackOverflowError` | 虚拟机栈 | 递归过深（`-Xss`） |

**追问：SOF 和 OOM 的区别？**
SOF 是单线程栈深度超限（栈帧太多），OOM 是区域容量耗尽（申请不到内存）；栈区两者都可能（深度超限 SOF，扩展申请不到内存 OOM）。完整分类与排查见 7.4。

---

## 2. 对象：创建、布局与访问

### 2.1 对象创建五步

**结论**：`new` 一个对象经历 **类加载检查 → 分配内存 → 零值初始化 → 设置对象头 → 执行 `<init>`** 五步。

1. **类加载检查**：检查常量池符号引用，类是否已加载/解析/初始化，没有则先触发类加载（见第 3 章）；
2. **分配内存**：规整堆用**指针碰撞**（Serial/ParNew 等压缩收集器），不规整堆用**空闲列表**（CMS）；并发安全靠 **CAS + 失败重试** 或 **TLAB**（见 2.2）；
3. **零值初始化**：实例字段置零值（不含对象头），保证字段不赋初值也能用；
4. **设置对象头**：Klass 指针、hashCode、GC 分代年龄、锁标志等；
5. **执行 `<init>`**：构造器按代码赋值，对象才真正可用。

**追问：为什么零值初始化和构造器赋值分开？**
零值初始化是 JVM 保证的"字段默认值"语义（内存安全），构造器赋值是程序逻辑；分开后即使构造器抛异常，已分配内存的字段也是确定的零值。

### 2.2 TLAB（必考）

**结论**：TLAB（Thread Local Allocation Buffer）是**堆上 Eden 区**里每个线程私有的分配缓冲，"TLAB 在堆上"是对的；它把对象分配从"全局同步"变成"线程内指针碰撞"。

- 线程在自家 TLAB 内分配只需移动指针，**无需同步**；用完再申请新的（refill 才同步）。
- `-XX:+UseTLAB` 默认开启；占 Eden 一小部分，大小自适应；大对象可能绕过 TLAB 直接分配。
- **边界**：只优化分配速度，不改变对象在堆上的事实；refill 时旧 TLAB 尾部填 dummy 对象，有少量浪费。

**追问：为什么不用全局锁分配？**
对象分配是极高频操作，全局锁/CAS 竞争会成为瓶颈；TLAB 用"空间换同步"把竞争降到 refill 时刻。源码锚点 `ThreadLocalAllocBuffer`（HotSpot）。深入见 [运行时内存区域与对象布局](memory-areas-and-object-layout.md)。

### 2.3 对象布局：对象头、实例数据、对齐

**结论**：对象 = **对象头 + 实例数据 + 对齐填充**；64 位 HotSpot 开压缩指针时普通对象头 12B，`new Object()` 共 16B。

| 部分 | 大小（64 位 + 压缩指针） | 内容 |
| --- | --- | --- |
| Mark Word | 8B | identity hashCode、GC 分代年龄、锁标志（历史上含偏向线程 ID） |
| Klass Pointer | 4B（压缩）/ 8B | 指向元空间的类元数据（InstanceKlass） |
| 数组长度 | 4B（仅数组） | 数组元素个数 |
| 实例数据 | 按字段 | 各字段值（HotSpot 会重排字段填充空隙） |
| 对齐填充 | 补到 8B 倍数 | 压缩指针要求 8 字节对齐 |

- `new Object()`：12B 头 + 4B 填充 = **16B**；数组对象头 16B（多 4B 长度）。
- **紧凑对象头（热门）**：JEP 450（JDK 24 实验）→ JEP 519（JDK 25 产品化，**仍 opt-in**）→ JEP 534（JDK 27 默认），把压缩类指针并入 Mark Word，对象头 96~128 位 → **64 位（8B）**，详见 8.2。
- **偏向锁版本归属**：JDK 15（JEP 374）默认禁用并废弃，JDK 18 彻底移除——Mark Word 不再存偏向线程 ID，"锁升级"在 17+ 实际是 无锁 → 轻量级 → 重量级。

**追问：为什么 8 字节对齐？**
压缩指针用"32 位偏移 × 8"寻址（见 2.4），对象必须 8 字节对齐才能省掉低 3 位；同时对齐也利于 CPU 缓存行访问。源码锚点 `markWord`、`oopDesc`（HotSpot）。

### 2.4 压缩指针：为什么是 32GB（必考）

**结论**：压缩指针用 **32 位偏移 × 8 字节对齐 = 35 位地址 = 32GB** 寻址，把 8B 引用压成 4B；堆超过 32GB 压缩指针失效。

- `-XX:+UseCompressedOops` 默认开启（堆 < 32GB）；引用 8B→4B，省内存、提缓存命中。
- **扩展边界**：`ObjectAlignmentInBytes=16` 可扩到 64GB，代价是对齐填充浪费更多——32~64GB 之间要算"压缩省的空间 vs 对齐浪费"。
- **压缩类指针独立**（`UseCompressedClassPointers`，指向 Compressed Class Space）；**ZGC 不用压缩指针**（着色指针需完整 64 位，见 6.4）。

**追问：堆从 31GB 加到 33GB 会怎样？**
压缩指针失效，所有引用 4B → 8B，对象普遍变大，**实际能装的对象可能反而变少**——这就是"32GB 陷阱"，要么控制在 32GB 内，要么直接上更大堆并评估。

### 2.5 对象访问：句柄 vs 直接指针

**结论**：HotSpot 用**直接指针**（reference 即 oop，直接指向对象）；句柄访问多一层间接，GC 移动对象时更稳定但访问更慢。

| 维度 | 句柄访问 | 直接指针（HotSpot） |
| --- | --- | --- |
| reference 指向 | 句柄池（对象地址 + 类地址） | 对象本身 |
| GC 移动对象 | 只改句柄池，reference 不变 | 需更新所有 reference（或靠屏障自愈） |
| 访问速度 | 多一次间接定位 | 快 |
| 典型 | 部分其他 JVM / HotSpot 运行时内部 Handle | Java 层 reference |

**追问：ZGC 并发移动对象，直接指针怎么保证正确？**
靠**加载屏障**：读 reference 时检查颜色，发现对象已移动就"自愈"更新引用（见 6.4）——这是直接指针方案在并发压缩下的配套机制。

### 2.6 对象大小计算（示例）

**结论**：对象大小 = 头 + 字段（HotSpot 重排填充空隙）+ 对齐到 8B；用 JOL（Java Object Layout）实测最可靠。

```java
class Demo { int a; long b; Object c; }   // 64 位 + 压缩指针
// 头 12B → int a 填在偏移 12（4B）→ long b 偏移 16（8B）→ 引用 c 偏移 24（4B）
// 合计 28B → 对齐到 32B
```

- HotSpot 默认字段分配策略会**把小字段填进对象头后的空隙**，不是按声明顺序排。
- 数组：头 16B + 元素 × 元素大小，再对齐。

**追问：为什么面试要算这个？**
评估内存占用（百万对象 × 单个大小）、理解对齐与压缩指针的收益；生产用 JOL `GraphLayout.parseInstance(obj).toPrintable()` 实测，别手算上头。

### 2.7 String intern：JDK 6 vs 7+（经典必考）

**结论**：字符串常量池 JDK 7 从永久代移入堆，`intern()` 语义从"复制字符串进池"变为"池里没有就记录堆对象的引用"——同一道题两个版本答案相反。

```java
String s = new String("a") + new String("b"); // 堆上新对象 "ab"，池中此时无 "ab"
s.intern();
String s2 = "ab";
System.out.println(s == s2);   // JDK 6: false；JDK 7+: true
```

- **JDK 6**：池无 "ab" → 把字符串**复制**进永久代池，返回副本引用；`s2` 指向副本 ≠ `s`。
- **JDK 7+**：池无 "ab" → **记录 `s` 的引用**进池，返回 `s`；`s2` 从池取到的就是 `s`，故相等。
- **前提**："ab" 此前未入池。若先执行过 `String x = "ab";`，池里已有，两版本都 false。
- **Compact Strings（JEP 254，JDK 9）**：String 内部 `char[]` → `byte[] + coder` 标志，Latin-1 字符一字节存储，省一半内存。
- **G1 字符串去重（JEP 192，JDK 8u20）**：`-XX:+UseStringDeduplication`，GC 时让内容相同的 String **共享底层数组**（去重的是数组不是 String 对象），仅 G1 支持。

**追问：intern 该不该用？**
大量重复字符串（如解析出的字段名）可省内存，但 StringTable 有哈希桶开销、intern 本身有成本；现代做法更多用 Map 缓存或 G1 去重，别滥用 intern。深入见 [运行时内存区域与对象布局](memory-areas-and-object-layout.md)。

---

## 3. 类加载机制

### 3.1 七个阶段

**结论**：类的一生 = **加载 → 验证 → 准备 → 解析 → 初始化 → 使用 → 卸载**；验证/准备/解析合称**链接（Linking）**。

| 阶段 | 做什么 | 关键点 |
| --- | --- | --- |
| 加载 | 字节流 → 方法区运行时数据 → 堆中 Class 对象 | 来源：jar/网络/动态代理生成 |
| 验证 | 文件格式/元数据/字节码/符号引用校验 | 安全防线（`-Xverify:none` 自 JDK 13 废弃，勿用于生产） |
| 准备 | 静态变量分配内存并置**零值** | JVMS §5.4.2 只赋零值；`static final` 的 ConstantValue 在初始化首步按 §5.5 赋值（HotSpot 更早在加载期建 Class 镜像时写入） |
| 解析 | 符号引用 → 直接引用 | 可在初始化之后（动态绑定/invokedynamic） |
| 初始化 | 执行 `<clinit>`（静态块 + 静态变量赋值） | JVM 保证线程安全、仅一次 |
| 使用 / 卸载 | 实例化、访问 / 类元数据回收 | 卸载条件苛刻，见 3.6 |

**追问：准备阶段和初始化阶段的区别？**
准备**只置零值**（`static int x` → 0），初始化执行代码赋真值（`x = 1`）；`static final int Y = 2` 作为编译期常量，按 JVMS §5.5 在**初始化第一步**才赋 ConstantValue 值（准备阶段仍是 0），HotSpot 实现更早在加载期创建 Class 镜像时写入——三层口径别混。

### 3.2 clinit：时机与线程安全（必考）

**结论**：类初始化在**首次主动使用**时触发，JVM 保证 `<clinit>` **线程安全、只执行一次**；加载 ≠ 初始化。

**主动使用（JVMS 5.5，要能列全）**：
- `new` / `getstatic` / `putstatic` / `invokestatic`（读写字段、调静态方法，编译期常量除外）；
- 反射（`Class.forName`）；
- 初始化子类先触发父类；
- 启动主类（main 所在类）；
- MethodHandle / invokedynamic 解析到对应静态句柄；
- 接口含 default 方法时，实现类初始化会触发该接口初始化（JDK 8+）。

**被动引用（不触发初始化，经典三连）**：

```java
class Parent { static int x = 1; static { System.out.println("Parent init"); } }
class Child extends Parent { static { System.out.println("Child init"); } }

Child.x;                       // 只初始化 Parent（静态字段属于 Parent）
Parent[] arr = new Parent[10]; // 不初始化 Parent（生成的是数组类 [LParent;）
class Const { static final int Y = 2; }
Const.Y;                       // 编译期常量已内联进调用方常量池，不初始化 Const
```

- **`<clinit>` vs `<init>`**：前者类初始化（静态），后者对象构造（实例）。
- **线程安全**：JVM 对 `<clinit>` 加锁，多线程只一个执行、其余阻塞——**静态块里做耗时/加锁操作可能死锁**；静态内部类单例正是利用这个保证。

**追问：为什么静态内部类单例线程安全又懒加载？**
外部类加载不触发内部类初始化，首次 `getInstance()` 访问内部类静态字段才触发 `<clinit>`，JVM 锁保证只实例化一次。深入见 [类加载机制](class-loading-and-linking.md)。

### 3.3 双亲委派：为什么（必考）

**结论**：加载请求**逐层向上委派**，父加载器能加载就交给父、加载不了子才自己来；目的是**核心 API 安全**与**类的唯一性**。

```mermaid
flowchart TD
    A["Application ClassLoader<br/>（classpath / 应用类）"] -->|委派| B["Platform ClassLoader<br/>（JDK 9+；JDK 8 是 Extension）"]
    B -->|委派| C["Bootstrap ClassLoader<br/>（C++ 实现，java.lang 等核心类）"]
    C -->|加载不了| B
    B -->|加载不了| A
```

- **JDK 8**：Bootstrap（C++，返回 null）/ Extension（`jre/lib/ext`）/ Application；**JDK 9+**：Bootstrap / **Platform**（取代 Extension，模块化）/ Application。
- **类的唯一性**：类身份 = **类加载器实例 + 全限定名**。同一份字节码被两个加载器加载就是两个类，`instanceof` 为 false、互转抛 `ClassCastException`。
- **为什么**：防止 `java.lang.Object` 被篡改（核心类永远由 Bootstrap 加载）；避免重复加载。

**追问：为什么 Bootstrap 返回 null？**
它是 C++ 实现、没有对应 Java 对象，`getClassLoader()` 返回 null 是约定；`String.class.getClassLoader() == null` 即此。

### 3.4 打破双亲委派（必考）

**结论**：双亲委派是**推荐模型不是强制规范**；SPI、Tomcat、热部署是三个经典打破场景。

| 场景 | 怎么打破 | 为什么 |
| --- | --- | --- |
| SPI（JDBC/JNDI） | Bootstrap 加载的 `DriverManager` 用**线程上下文加载器**（默认 App）反向加载 classpath 上的 Driver 实现 | 父加载器看不到子类加载器的类 |
| Tomcat | 每个 webapp 一个 `WebappClassLoader`，**webapp 类自己优先**，JDK 类仍委派 | webapp 隔离 + 同名类共存 |
| 热部署 | 每次重载 new 一个加载器，旧类卸载 | 类身份随加载器变化，旧类可回收 |
| OSGi | 网状委派（按包路由到不同 bundle 加载器） | 模块化热插拔 |

- **线程上下文加载器**：`Thread.setContextClassLoader()` 设置，默认继承父线程；`ServiceLoader` 用它加载实现——这是"父请求子"的标准通道。
- JDK 9 模块系统下 Platform/App 不再是 `URLClassLoader`，反射 hack 受限（见 8.7）。

**追问：Tomcat 为什么不能严格双亲委派？**
两个 webapp 可能依赖同一个类的不同版本，严格委派会让先加载的版本"赢"，另一个 webapp 出错；webapp 优先 + 共享类委派才能隔离。深入见 [类加载机制](class-loading-and-linking.md)。

### 3.5 Class.forName vs ClassLoader.loadClass

**结论**：`Class.forName(name)` **默认执行初始化**（跑 `<clinit>`）；`ClassLoader.loadClass(name)` **只加载、不初始化**。

| 维度 | Class.forName | ClassLoader.loadClass |
| --- | --- | --- |
| 默认初始化 | 是（initialize=true） | 否（仅加载，链接/初始化推迟到首次使用） |
| 可跳过初始化 | `forName(name, false, loader)` | — |
| 典型用途 | JDBC 驱动注册（靠静态块） | 框架预加载、类隔离 |

**追问：JDBC 为什么用 Class.forName？**
`Driver` 实现类的静态块里 `DriverManager.registerDriver(new Driver())`，必须触发初始化才注册；`loadClass` 不跑静态块，驱动注册不上。（JDBC 4+ 也可走 SPI 自动加载。）

### 3.6 类卸载与元空间泄漏

**结论**：类卸载需**三个条件同时满足**——该类所有实例被回收、加载器被回收、Class 对象无引用；内置加载器的类基本不卸载，自定义加载器可以。

- 类元数据被实例、其他类、加载器多方引用，回收条件苛刻；方法区 GC 收益低、成本高。
- **元空间泄漏常见来源**：CGLIB/Groovy/JSP/反射 inflation 动态生成类，加载器被缓存/静态集合持有无法回收 → 类越积越多。
- **排查**：`jmap -clstats <pid>` 看加载器与类数；`-Xlog:class+unload=info` 看卸载；MAT 分析加载器支配关系；`jcmd <pid> GC.class_stats`（需诊断选项）。

**追问：为什么热部署能卸载类？**
每次重载用新加载器，旧加载器及其类失去引用后可整体回收——这正是"类身份 = 加载器 + 类名"设计的用途。深入见 [类加载机制](class-loading-and-linking.md)。

---

## 4. 字节码与执行引擎

### 4.1 class 文件结构速览

**结论**：class 文件是严格格式的 8 位字节流，`javap -c -v` 可反汇编；核心是常量池 + 字段/方法表 + Code 属性。

| 组成 | 内容 |
| --- | --- |
| 魔数 + 版本 | `0xCAFEBABE` + minor/major 版本 |
| 常量池 | 字面量 + 符号引用（类/字段/方法名与描述符） |
| 访问标志 + this/super/接口 | 类元信息 |
| 字段表 / 方法表 | 名称、描述符、访问标志、属性 |
| Code 属性 | `max_stack`、`max_locals`、字节码指令、异常表 |

**追问：栈帧大小编译期就定了？**
是，`max_stack`/`max_locals` 在 Code 属性里写死，运行期据此分配栈帧——这是字节码可静态校验的基础。深入见 [字节码与执行引擎](bytecode-and-execution-engine.md)。

### 4.2 栈帧：局部变量表与操作数栈

**结论**：栈帧 = **局部变量表 + 操作数栈 + 动态链接 + 返回地址**；局部变量表以 slot（32 位）为单位，实例方法 slot 0 是 `this`。

- `long`/`double` 占 2 个 slot；其余占 1 个。
- **slot 复用**：出了作用域的局部变量，其 slot 可被后续变量复用——**大对象离开作用域后即使方法没结束也可能被 GC**（GC 只看活跃 slot）。
- 操作数栈是字节码的工作区：`iadd` 弹两个 int 压一个结果；`invokevirtual` 从栈上取参数与对象引用。
- 动态链接：指向运行时常量池的方法引用，支持多态解析。

**追问：为什么局部变量表线程私有？**
栈帧在虚拟机栈上，虚拟机栈线程私有——局部变量天然线程隔离，这是"局部变量线程安全"的根源。

### 4.3 五条 invoke 指令（必考）

**结论**：方法调用由五条指令完成，前两条编译期确定目标（非虚方法），后三条运行期分派。

| 指令 | 目标 | 分派 |
| --- | --- | --- |
| `invokestatic` | 静态方法 | 编译期确定 |
| `invokespecial` | 构造器 `<init>`、private、super 方法 | 编译期确定（非虚） |
| `invokevirtual` | 虚方法（普通实例方法） | 运行期 vtable |
| `invokeinterface` | 接口方法 | 运行期 itable 搜索 |
| `invokedynamic` | 动态调用点 | 引导方法决定（Lambda） |

**追问：private 方法为什么用 invokespecial？**
private 不能被重写，目标编译期唯一确定，无需运行期分派；构造器与 super 调用同理（版本唯一）。

### 4.4 重载 vs 重写：静态分派与动态分派（必考）

**结论**：**重载是静态分派**（编译期看声明类型），**重写是动态分派**（运行期看实际类型）。

```java
Human man = new Man();
service.sayHello(man);  // 重载：编译期按声明类型 Human 选 sayHello(Human)
man.sayHello();         // 重写：运行期按实际类型 Man 调 Man.sayHello（vtable）
```

- **vtable（虚方法表）**：每个类在方法区有一张虚方法表，存各虚方法的实际入口地址；`invokevirtual` 的索引在**解析期确定并缓存到 `ConstantPoolCache`**，运行期按接收者 klass 的 vtable 定长寻址——子类重写只改表项，索引不变。
- **itable（接口方法表）**：接口方法在不同实现类中索引不固定，`invokeinterface` 需**搜索** itable，比 invokevirtual 慢（JIT 用内联缓存优化）。

**追问：为什么接口调用更慢？**
一个类可实现多个接口，接口方法索引无法像 vtable 那样全局固定，运行期要搜索定位；热点接口调用靠内联缓存（inline cache）缓解。深入见 [字节码与执行引擎](bytecode-and-execution-engine.md)。

### 4.5 invokedynamic 与 Lambda（必考）

**结论**：Lambda **不是匿名内部类的语法糖**，字节码是 `invokedynamic` + `LambdaMetafactory`，实现类**运行期生成**。

- **首次调用**：执行引导方法 `LambdaMetafactory#metafactory`，生成实现函数式接口的类（JDK 15+ 用 hidden class，JEP 371；此前用匿名类），返回绑定了 MethodHandle 的 CallSite。
- **后续调用**：直接走 CallSite 的目标句柄，不再重复生成。
- **为什么这么设计**：避免匿名内部类"每个 Lambda 一个 class 文件"的爆炸；把实现策略留给 JVM，未来可优化而不改字节码。

**追问：和匿名内部类的本质区别？**
匿名内部类编译期生成 `Outer$1.class`；Lambda 编译期只留 invokedynamic 调用点 + 脱糖的私有静态方法，实现类运行期按需生成。源码锚点 `LambdaMetafactory#metafactory`（Java 侧）。深入见 [字节码与执行引擎](bytecode-and-execution-engine.md)。

### 4.6 JIT 为什么存在：分层编译一句话

**结论**：解释器启动快但执行慢，JIT 把**热点代码**编译成本地码缓存复用；HotSpot 用**解释器 + 编译器混合模式**，分层编译平衡启动与峰值性能。

- **热点探测**：方法调用计数器 + 回边计数器（循环），超阈值触发编译。
- **分层编译（JDK 8 默认开启）**：0 解释器 → 1/2/3 C1（客户端编译器，编译快、收集 profile）→ 4 C2（服务端编译器，激进优化）。
- **OSR（On-Stack Replacement）**：热循环回边触发编译，替换正在执行的栈帧，不必等方法重新调用。
- **C2 优化**：方法内联、逃逸分析（标量替换/锁消除）、死代码消除、公共子表达式消除、循环展开等——细节与源码见 [JIT 编译与优化](jit-compilation-and-optimizations.md)。
- **去优化（deoptimization）**：优化假设被打破（如类层次变化使内联失效）→ uncommon trap 退回解释器。
- **Code Cache**：JEP 197（JDK 9）分三段（non-method/profiled/non-profiled）；满了编译器禁用（"CodeCache is full" 告警），性能断崖。

**追问：逃逸分析 = 栈上分配吗？**
HotSpot 实际做的是**标量替换**（把不逃逸对象拆成局部标量），不是真的把对象放栈上；锁消除也依赖逃逸分析。"循环里加锁一定慢"不绝对。源码锚点 `CompileBroker`（HotSpot）。

---

## 5. GC 基础：可达性、算法与安全点

### 5.1 引用计数 vs 可达性分析（必考）

**结论**：Java 用**可达性分析**（从 GC Roots 出发标记存活），不用引用计数——后者解决不了**循环引用**。

- **引用计数**：对象被引用 +1、失效 -1，为 0 回收；A⇄B 互相引用计数永不为 0，泄漏；且每次赋值都要维护计数，开销大。
- **GC Roots 清单（要能列全）**：虚拟机栈局部变量（含参数）、方法区静态变量、方法区常量引用、本地方法栈 JNI 引用、活跃 Java 线程、synchronized 持有的 monitor 等。
- 不可达对象并非立即回收：还要经过 finalize（如有）与引用类型判定（见 5.2）。

**追问：为什么 GC Roots 选这些？**
它们是"程序当前必然在用"的引用起点（栈上活跃变量、全局静态、JNI），从它们出发可达即存活，是保守但正确的近似。深入见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)。

### 5.2 四种引用类型（必考）

**结论**：强 > 软 > 弱 > 虚，回收时机依次激进；软引用做缓存有陷阱，虚引用必须配 ReferenceQueue。

| 引用 | 回收时机 | 用途 | 例子 |
| --- | --- | --- | --- |
| 强引用 | 永不（宁可 OOM） | 普通对象 | `Object o = new Object()` |
| 软引用 | 内存不足时（OOM 前） | 内存敏感缓存 | `SoftReference<byte[]>` |
| 弱引用 | 下次 GC 即回收 | 规范映射 | ThreadLocalMap 的 key、WeakHashMap |
| 虚引用 | 回收通知（`get()` 恒 null） | 跟踪回收，必须配 ReferenceQueue | Cleaner（DirectByteBuffer） |

- **软引用缓存陷阱**：回收时机不可控，内存紧张时批量清空 → 缓存雪崩；需要精确淘汰策略的缓存用 LRU/LFU（Caffeine/LinkedHashMap），别依赖软引用。
- **ThreadLocal 弱键**：key 弱引用、value 强引用，泄漏主因是 value 未 remove + 线程长生命周期（详见并发主题 [ThreadLocal 与上下文传递](../concurrency/threadlocal.md)）。
- **虚引用 vs finalize**：虚引用 + ReferenceQueue 是更灵活可控的回收通知机制，`Cleaner` 取代 `finalize` 做资源清理。**JDK 25 默认仍启用 finalization**（JEP 421 仅"deprecate for removal"，`--finalization=disabled` 仅供测试）；新代码用 Cleaner / try-with-resources。

**追问：软引用一定在 OOM 前回收吗？**
是，JVM 保证抛 OOM 前清理所有软引用——所以软引用缓存"最坏情况是缓存全失效"，不会直接导致 OOM，但会引发性能雪崩。

### 5.3 三色标记与对象消失（必考）

**结论**：并发标记时应用线程（mutator）仍在改引用，活对象可能被误标为死（"对象消失"），需**两个条件同时满足**；CMS 与 G1 用不同方案破坏其一。

- **白**：未访问（标记结束仍白即死）；**灰**：自身已访问、字段未扫完；**黑**：自身与字段都扫完。
- **对象消失两条件**：① 黑对象新增了指向白对象的引用；② 所有灰对象到该白对象的路径被删除。

| 方案 | 破坏条件 | 机制 | 使用者 |
| --- | --- | --- | --- |
| 增量更新（Incremental Update） | ① | 写屏障记录"黑→白"新增引用，remark 重新扫描黑对象 | CMS |
| SATB（Snapshot At The Beginning） | ② | 写屏障记录"被删除的引用"，以标记开始时的快照为准，remark 处理 | G1 |

- **ZGC 走另一条路**：着色指针 + 加载屏障；**分代下标记由写屏障（store barrier）记录**，加载屏障负责**重映射/自愈**，不靠 SATB 做标记（见 6.4）。
- 两种方案都要 **remark（STW）** 处理屏障记录，因为最终判定需要一致视图。

**追问：为什么 SATB 可能产生浮动垃圾？**
SATB 以快照为准，标记开始后"死掉"的对象仍按快照视为存活，本轮不回收——浮动垃圾留到下一轮，换来的是更短的 remark。深入见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)。

### 5.4 三大算法与分代假说（必掌握）

**结论**：标记-清除、标记-复制、标记-整理各有取舍；分代收集基于"绝大多数对象朝生夕死"的弱分代假说，年轻代用复制、老年代用清除/整理。

| 算法 | 原理 | 优点 | 缺点 | 典型 |
| --- | --- | --- | --- | --- |
| 标记-清除 | 标记存活后清除死对象 | 不移动对象 | 碎片、效率随对象数下降 | CMS 老年代 |
| 标记-复制 | 存活对象复制到另一半 | 无碎片、分配快 | 空间减半、存活率高时复制贵 | 年轻代 |
| 标记-整理 | 标记后存活对象向一端移动 | 无碎片、无额外空间 | 移动成本高 | Serial Old / Parallel Old |

- **年轻代复制**：存活率低，复制成本小；Eden:S0:S1 = 8:1:1（`-XX:SurvivorRatio=8`），每次用 Eden + 一块 Survivor，复制到另一块。
- **老年代清除/整理**：存活率高，复制不划算且没有多余空间做复制备份。
- **分代假说**：弱分代（多数对象早死）+ 强分代（熬过多次 GC 的对象更难死）——这是分代与"年龄晋升"（`MaxTenuringThreshold` 默认 15）的依据。

**追问：为什么不全用标记-复制？**
老年代存活率高，复制成本大且要预留一半空间，浪费；分代正是按存活率选算法。

### 5.5 卡表与记忆集

**结论**：跨代引用（老→年轻）必须记录，否则 Minor GC 要扫整个老年代；卡表（Card Table）是记忆集（Remembered Set）的经典实现。

- **卡表**：堆按 512B 分卡，用一个字节数组标记每卡是否"脏"（含跨代引用）；老→年轻赋值时写屏障置脏。
- **Minor GC**：只扫脏卡作为额外 Roots，不必遍历整个老年代。
- **G1 RSet**：每个 Region 一份"谁引用我"（points-into）的记忆集，**卡表思想、per-Region `G1CardSet` 实现（JDK 18 起重写为 ConcurrentHashTable + arena）**；"占堆 10%~20%"是 JDK ≤17 旧实现（sparse/fine/coarse）的经验值，JDK 18 重写后大幅下降，JDK 25 分组共享再降。

**追问：为什么 G1 要 per-region RSet？**
G1 按 Region 粒度选 CSet（回收集合），必须知道"哪些其他 Region 引用了候选 Region"才能正确回收；全局卡表不够细。深入见 [G1 收集器](g1-collector.md)。

### 5.6 安全点、STW 与 TTSP（必考）

**结论**：GC 需要一致的对象图快照 → **STW（Stop The World）**；线程必须跑到**安全点（Safepoint）**才能停下，"到达安全点的耗时"叫 TTSP。

- **安全点位置**：方法返回、循环回边、JNI 调用、monitor 阻塞等；安全点上用 **OopMap** 记录哪些栈槽/寄存器是引用，GC 才能精确扫描。
- **计数循环陷阱**：`int` 索引的 counted loop 默认不放安全点轮询，长循环会让其他线程在安全点**久等**（TTSP 飙高）——GC 日志暂停短但接口卡，可能是 TTSP 而非 GC 本身。
- **排查**：`-Xlog:safepoint*=info` 看 TTSP；`-XX:+UseCountedLoopSafepoints` 可在计数循环插轮询。
- **STW 不只 GC**：堆 dump、线程 dump、去优化、（历史上的）偏向锁撤销等都要安全点。

**追问：为什么 ZGC 暂停短？**
它的 STW 只做根扫描（见 6.4），不随堆/存活集增长；但**仍要所有线程到安全点**，TTSP 问题同样存在。源码锚点 `SafepointSynchronize`（HotSpot）。深入见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)。

### 5.7 Minor / Major / Full / Mixed GC（必考）

**结论**：按回收范围区分；"Major GC"术语有歧义，面试要主动澄清。

| 术语 | 范围 | 说明 |
| --- | --- | --- |
| Minor / Young GC | 年轻代 | 频繁、快 |
| Major GC | 老年代 | **术语歧义**：CMS 老年代收集常称 Major，有时又被等同 Full，需澄清上下文 |
| Full GC | 整堆 + 方法区 | 通常慢，要避免频繁 |
| Mixed GC | 年轻代 + 部分老年代 Region | G1 专属，并发标记后 |

- **"Full GC 一定回收新生代"——对**：Full GC 覆盖整堆（含新生代）+ 方法区。
- **Full GC 触发**：老年代空间不足、元空间达阈值、`System.gc()`（建议，可被 `DisableExplicitGC` 禁）、CMS concurrent mode failure、G1 evacuation failure。

**追问：System.gc() 一定触发 Full GC 吗？**
默认是"建议"，HotSpot 通常响应为 Full GC，但 `-XX:+DisableExplicitGC` 可忽略；RMI 等场景禁掉后要注意直接内存回收（见 1.4）。

---

## 6. 垃圾收集器：从 Serial 到分代 ZGC

### 6.1 Serial / Parallel：吞吐基线

**结论**：Serial 单线程 STW，Parallel 是其多线程版，都简单高效、吞吐优先；Parallel 是 JDK 8 默认。**注意 ergonomics**：JDK 9~26 在"≤1 CPU 或内存 <1792MB"时默认仍选 Serial（JEP 248 启发式），server-class 才默认 G1；JDK 27（JEP 523）起才一律 G1。

| 收集器 | 年轻代 | 老年代 | 线程 | 场景 |
| --- | --- | --- | --- | --- |
| Serial | Serial（复制） | Serial Old（标记-整理） | 单线程 STW | 客户端/嵌入式/小堆 |
| Parallel | Parallel Scavenge（复制） | Parallel Old（标记-整理） | 多线程 STW | 吞吐优先批处理（JDK 8 默认） |

- Parallel 关注吞吐：`-XX:GCTimeRatio`（默认 99 → GC 时间 ≤ 1%）、`-XX:MaxGCPauseMillis`、自适应大小策略（`UseAdaptiveSizePolicy`）。
- **兜底语义**：CMS 并发失败退化为**单线程 Full GC（Serial Old 语义）**，这是 JDK 8~13 的历史行为（CMS 已在 14 移除）；G1 自 JDK 10 起 Full GC **并行**（JEP 307），不存在 Serial 兜底。

**追问：JDK 8 为什么默认 Parallel 不是 CMS？**
服务端默认吞吐优先，Parallel 简单稳定；CMS 并发复杂、有碎片与失败模式，需显式开启。JDK 9 起默认改 G1（JEP 248）。深入见 [经典收集器：Serial、Parallel、CMS](classic-collectors-and-cms.md)。

### 6.2 CMS：四阶段与失败模式（必考）

**结论**：CMS（Concurrent Mark Sweep）以最短停顿为目标，并发标记-清除；但**碎片 + 并发失败**是固有问题，JDK 9 废弃（JEP 291）、**JDK 14 移除（JEP 363）**。

| 阶段 | STW？ | 做什么 |
| --- | --- | --- |
| 初始标记 | 是 | 标记 GC Roots 直接关联对象 |
| 并发标记 | 否 | 遍历对象图（增量更新，写屏障记录新增引用） |
| 重新标记 | 是 | 修正并发标记期间的变动（重扫黑对象） |
| 并发清除 | 否 | 清除死对象（**不整理**） |

- **两种失败模式**：
  - **concurrent mode failure**：并发回收期间老年代放不下新对象 → 退化为 **Serial Old** STW Full GC；
  - **promotion failed**：碎片导致晋升找不到连续空间 → 同样退化。
- **浮动垃圾**：并发清除期间新产生的垃圾本轮收不了，留到下一轮；所以要预留空间（`CMSInitiatingOccupancyFraction` 提前触发）。
- **为什么移除**（JEP 363）：不整理 → 碎片 → 失败兜底更差；废弃两年多无人维护；G1/ZGC/Shenandoah 已追平或超越。
- **JDK 14+ 行为**：`-XX:+UseConcMarkSweepGC` 被忽略 + 告警，回退默认收集器（G1）。

**追问：CMS 为什么不整理？**
并发整理要在应用线程运行时移动对象并修正所有引用，代价高（需句柄或屏障）；CMS 选择清除换并发，碎片问题留给 Full GC 兜底——这正是它被 G1（并发标记 + 复制整理）取代的原因。深入见 [经典收集器：Serial、Parallel、CMS](classic-collectors-and-cms.md)。

### 6.3 G1：Region、RSet 与暂停预测（必考）

**结论**：G1 是 **JDK 9+ 默认收集器**（JEP 248）；堆划分为 Region，并发标记 + 复制整理，用**暂停预测模型**在 `MaxGCPauseMillis` 预算内选回收集合，实现"可预测停顿"。

- **Region**：ergonomics 默认 1~32MB（目标约堆/2048、2 的幂），**手动指定 JDK 18+ 可到 512MB**；逻辑分代（Eden/Survivor/Old/Humongous），物理不连续。
- **Humongous**：对象**严格大于**半个 Region（源码 `word_size > threshold`；Oracle 文档写"≥"，边界以源码为准）→ 直接进 Humongous Region（属老年代）；大对象频繁分配易触发并发标记/Full GC。
- **RSet（per-Region CardSet）**记跨 Region 引用（5.5）；**SATB** 并发标记（5.3）。
- **收集模式**：Young GC（全 Eden+S）/ Mixed GC（年轻代 + 部分老年代 Region，并发标记后）/ Full GC（兜底，JDK 10+ 并行，JEP 307）。
- **IHOP**：老年代占用达 `InitiatingHeapOccupancyPercent`（默认 45%）触发并发标记；JDK 9+ 自适应（`G1UseAdaptiveIHOP`）。
- **暂停预测**：维护每 Region 回收成本模型，按 `MaxGCPauseMillis`（默认 200ms）预算选 CSet；JDK 12 可中止混合收集（JEP 344）分强制/可选两部分保暂停。
- **evacuation failure**：to-space 耗尽 → Full GC；调优加堆、降 IHOP、调暂停目标、查大对象。
- **版本改进**：JDK 12 空闲归还（JEP 346，`G1PeriodicGCInterval` 默认 0 关闭）、22 JNI Region Pinning（JEP 423）、24 屏障延迟展开（JEP 475）。

**追问：G1 为什么不做物理分代？**
Region 粒度让 CSet 可以"挑性价比最高的 Region 回收"，暂停可控；物理分代（整块年轻/老年）做不到这种细粒度选择。源码锚点 `G1CollectedHeap`（HotSpot）。深入见 [G1 收集器](g1-collector.md)。

### 6.4 ZGC：着色指针与加载屏障（必考 + 热门）

**结论**：ZGC 并发标记-整理，**STW 只做根扫描（亚毫秒级、不随堆增长）**，支持 TB 级堆；**JDK 25 只有分代 ZGC**（JEP 490 在 JDK 24 移除了非分代模式）。

**分代 ZGC（JDK 25 现状）**

- **着色指针**：元数据在指针**低 16 位**（`RRRRMMmmFFrr0000`），地址偏移动态 42~44 位（上限 16TB）；**不用压缩指针**（2.4），**不再多重映射**（单一地址空间）。
- **加载屏障**：读引用时检查并**自愈**（重映射）——并发访问已移动对象也拿到正确地址，是并发整理的关键。
- **store barrier（写屏障）**：承担**标记**与**跨代记忆集**维护（标记不再靠 SATB 写屏障）。
- **分代回收**：年轻/老年代分离，独立回收年轻代，降分配尖峰冲击、提吞吐。
- **STW**：Minor/Major 各有 Mark Start / Mark End，Major 另有 Relocate Start；都只扫根。

**非分代 ZGC（JDK 11~23，历史对照）**

- 64 位指针**高位** 4 色（finalizable/remapped/marked1/marked0），**42 位地址（4TB）**，**三重虚拟地址映射**（multi-mapping），**读屏障承担标记**；JDK 24 移除（JEP 490）。

- **版本链（必背）**：11 实验（JEP 333，目标 < 10ms）→ 15 生产（JEP 377）→ **21 分代**（JEP 439，`-XX:+ZGenerational`）→ **23 分代默认**（JEP 474）→ **24 移除单代**（JEP 490，`ZGenerational` obsolete）。

**追问：ZGC 没有 STW 吗？**
**错**。分代下 Minor/Major 各有标记开始/结束的根扫描 STW（Major 另有转移开始），亚毫秒且不随堆增长（非分代经典周期为三处）；"ZGC 零停顿"是错误说法。

**追问：ZGC vs G1 吞吐？**
ZGC 屏障开销使吞吐略低（JEP 333 目标吞吐损失 ≤ 15%），换亚毫秒暂停；小堆/吞吐优先场景 G1 或 Parallel 更合适。源码锚点 `ZBarrier`（HotSpot）。深入见 [ZGC 与 Shenandoah](zgc-and-shenandoah.md)。

### 6.5 Shenandoah：并发转移的另一条路

**结论**：Shenandoah（Red Hat 主导）同样并发标记-整理、暂停与堆大小无关；早期用 Brooks 转发指针，后演进为加载引用屏障。

- **并发转移**：对象移动与应用线程并发，靠转发机制处理"对象已移动"（早期每个对象加一个 Brooks 转发指针，后改为加载引用屏障）。
- **版本链**：JDK 12 实验（JEP 189）→ 15 生产（JEP 379）→ **24 分代实验**（JEP 404）→ **25 分代产品化**（JEP 521），但**单代仍是默认模式**。
- **生态边界**：Oracle JDK 官方构建**不含** Shenandoah，需 OpenJDK 下游构建（Red Hat、Adoptium 等）。

**追问：和 ZGC 怎么选？**
都低延迟；ZGC 着色指针 + 加载屏障、分代已默认，生态更广；Shenandoah 转发/屏障路线、分代刚产品化且默认仍单代。多数新项目低延迟选 ZGC，Shenandoah 在特定下游发行版有调优积累时可选。深入见 [ZGC 与 Shenandoah](zgc-and-shenandoah.md)。

### 6.6 Epsilon：无操作 GC

**结论**：Epsilon（JEP 318，JDK 11）只分配不回收，堆耗尽即 OOM；`-XX:+UseEpsilonGC`。

- 用途：性能/内存压力基线测试、VM-GC 接口测试、极短生命周期任务、最后一滴延迟/吞吐优化。
- 它不是"生产收集器"，而是把 GC 开销归零的对照组。

**追问：什么场景真用 Epsilon？**
验证"某性能问题是 GC 导致"的假设——关掉 GC 跑一遍对比；或确定任务在堆耗尽前必结束的批处理。深入见 [经典收集器：Serial、Parallel、CMS](classic-collectors-and-cms.md)。

### 6.7 收集器对比与选型（选型必考）

**结论**：默认 G1；低延迟大堆 ZGC；吞吐批处理 Parallel；小堆 Serial；CMS 已移除。**JDK 25 默认仍是 G1，但有 ergonomics**：JDK 9~26 在"≤1 CPU 或物理内存 <1792MB"时自动选 Serial（JEP 248 启发式），server-class 才默认 G1；**JDK 27 的 JEP 523 才一律 G1**。

| 收集器 | 分代 | 算法 | 并发度 | 暂停 | 吞吐 | 堆规模 | JDK 25 状态 | 场景 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Serial | 年轻+老 | 复制/整理 | STW 单线程 | 高 | 低 | 小 | 可用 | 嵌入式/客户端 |
| Parallel | 年轻+老 | 复制/整理 | STW 多线程 | 中 | 高 | 中 | 可用（8 默认） | 吞吐批处理 |
| CMS | 年轻+老 | 复制/清除 | 并发标记清除 | 中 | 中 | 中 | **14 移除** | 历史方案 |
| G1 | 逻辑分代 Region | 复制+整理 | 并发标记 | 低（可预测） | 中高 | 大 | **默认** | 通用 |
| ZGC | 分代（23+ 默认） | 并发标记-整理 | 并发 | 亚毫秒 | 中 | TB | 可用 | 低延迟大堆 |
| Shenandoah | 单代默认/分代可选 | 并发标记-整理 | 并发 | 亚毫秒 | 中 | 大 | 可用（非 Oracle 构建） | 低延迟 |
| Epsilon | 无 | 不回收 | 无 | 无 | 最高 | 受限 | 可用 | 测试/极短任务 |

**选型决策**：
- 没特殊诉求 → **G1**（默认即可，别盲目调参）；
- 暂停敏感 + 大堆 → **ZGC**（JDK 21+ 分代、23+ 默认）；
- 吞吐优先批处理 → **Parallel**；
- 小堆/嵌入式 → **Serial**；
- 还在 JDK 8 用 CMS → 升级 17/21/25，换 G1/ZGC。

**追问：为什么不全上 ZGC？**
吞吐代价（屏障开销）、不用压缩指针的空间代价、小堆收益不明显；G1 在多数业务堆规模下暂停已够用。选型是权衡不是追新。

---

## 7. GC 调优与内存问题排查

### 7.1 调优目标与流程

**结论**：调优三角是**延迟 / 吞吐 / 内存占用**，三者不可兼得；多数"GC 问题"其实是代码问题，先改代码再调参。

- **流程**：监控基线（GC 日志/JFR）→ 明确目标（P99 暂停？吞吐？容器内存？）→ 调参或改代码 → 压测验证 → 迭代。
- **优先级**：修代码（泄漏、大对象、不合理分配）> 调参数 > 换收集器。换收集器掩盖不了泄漏。
- 没有目标就别调——"调优"不是把参数抄一遍。

**追问：什么场景才需要调优？**
稳定低延迟诉求（交易/网关）、容器内存紧张、批处理吞吐瓶颈、GC 日志已显示异常（频繁 Full GC、晋升过快）。深入见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

### 7.2 核心参数速查

| 类别 | 参数 | 说明 |
| --- | --- | --- |
| 堆 | `-Xms` / `-Xmx` | 设相等避免运行期扩缩容抖动 |
| 年轻代 | `-Xmn` / `-XX:NewRatio=2` / `-XX:SurvivorRatio=8` / `-XX:MaxTenuringThreshold=15` | 年轻代大小与晋升年龄 |
| 元空间 | `-XX:MetaspaceSize` / `-XX:MaxMetaspaceSize` | 前者是初始 GC 阈值（非初始大小）；后者默认无上限 |
| 收集器 | `-XX:+UseG1GC` / `UseZGC` / `UseParallelGC` / `UseShenandoahGC` | 显式选择 |
| G1 | `-XX:MaxGCPauseMillis=200` / `-XX:InitiatingHeapOccupancyPercent=45` / `-XX:G1HeapRegionSize` | 暂停目标 / 并发标记阈值 / Region 大小 |
| ZGC | `-XX:SoftMaxHeapSize` | 软上限，引导更积极回收 |
| 日志 | `-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m` | JDK 9+ 统一日志（JEP 158/271） |
| Dump | `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=...` | OOM 自动留现场 |
| 容器 | `-XX:MaxRAMPercentage=75.0` | 堆占容器内存比例，默认 25 |
| 栈 | `-Xss` | 线程栈，默认 1MB（Linux x64） |

**追问：MetaspaceSize 是初始大小吗？**
不是，是触发元空间 Full GC 的初始高水位阈值；达到就 GC 并可能调整阈值。设太小会频繁 Full GC，设太大延迟回收。

### 7.3 GC 日志怎么读

**结论**：JDK 9+ 用统一日志 `-Xlog:gc*`；看**频率、暂停时长、回收量、晋升量、老年代趋势**五个维度。

JDK 17+ 示例（G1 Young GC）：

```text
[12.345s][info][gc] GC(12) Pause Young (Normal) (G1 Evacuation Pause) 512M->128M(2048M) 15.234ms
```

解读：第 12 次 GC / Young 类型 / 触发原因（G1 转移暂停）/ 堆 512M→128M（总 2048M）/ 暂停 15.234ms。

JDK 8 对照：`-XX:+PrintGCDetails -Xloggc:gc.log`（旧标志 JDK 9+ 移除，统一为 `-Xlog`）。

| 现象 | 怀疑 |
| --- | --- |
| Young GC 频繁 | 分配速率高 / 年轻代太小 |
| 暂停长 | 存活集大 / RSet 扫描 / TTSP（见 5.6） |
| 老年代持续增长 | 泄漏 / 晋升过快 |
| Full GC 频繁 | 老年代不足 / 元空间 / System.gc / 大对象 |

**追问：日志分析工具？**
GCEasy/GCViewer 可视化，JFR 看分配与 GC 事件；生产建议 GC 日志滚动落盘 + 采集。深入见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

### 7.4 OOM 分类（必考）

**结论**：OOM 不止"堆满了"，按区域分类才能定位；容器 OOMKilled 不是 JVM OOM。

| 错误 | 区域 | 常见原因 |
| --- | --- | --- |
| `Java heap space` | 堆 | 泄漏 / 大对象 / 堆太小 |
| `GC overhead limit exceeded` | 堆 | 98% 时间 GC 却回收不到 2%（"挣扎"检测） |
| `Metaspace` | 元空间 | 动态类生成 / 加载器泄漏 |
| `Compressed class space` | 压缩类空间 | 类元数据超 `-XX:CompressedClassSpaceSize`（默认 1GB） |
| `Out of swap space?` | native | native 内存/交换空间耗尽 |
| `unable to create new native thread` | 原生 | 线程数超 OS 限制 / 栈太大 |
| `Direct buffer memory` | 直接内存 | NIO 缓冲区未释放 |
| `Requested array size exceeds VM limit` | 堆 | 数组长度超 VM 限制 |
| `StackOverflowError` | 虚拟机栈 | 递归过深（`-Xss`） |

- **OOMKilled（exit 137）**：cgroup 内存超限被内核 OOM killer 杀，无 Java 异常、无 dump；与 JVM OOM 是两回事（见 7.7）。

**追问：GC overhead limit exceeded 和 heap space 区别？**
前者是"还在挣扎但几乎回收不到"的提前检测（默认开启），后者是"真的分配不到"；两者根因类似，前者更早暴露。

### 7.5 内存泄漏定位：dump 与 MAT

**结论**：拿 dump → MAT 找支配者 → 看 GC Root 引用链 → 定位代码持有者。

- **拿 dump**：预配 `-XX:+HeapDumpOnOutOfMemoryError`（推荐）；或 `jmap -dump:live,format=b,file=heap.hprof <pid>`（**触发 Full GC，线上慎用**）。
- **MAT 流程**：Leak Suspects 报告 → **Dominator Tree**（按 retained heap 排序找最大支配者）→ **Path to GC Roots**（排除弱/软引用）→ 找到谁持有它。
- **retained size vs shallow size**：shallow 是对象自身大小，retained 是"回收它能连带释放的总大小"——找泄漏看 retained。
- 快速预览：`jmap -histo:live <pid>` 看类实例数排行。

**追问：线上 dump 的影响？**
STW，大堆可达秒级；先用 JFR 存活集采样或 async-profiler alloc 火焰图缩小范围，再决定是否 dump。深入见 [JVM 性能排查工具链](performance-tools-and-troubleshooting.md)。

### 7.6 CPU 飙高 SOP（必考）

**结论**：标准四步——**top 定位进程 → top -Hp 定位线程 → 线程号转十六进制 → jstack 匹配 nid 找代码**。

```bash
top                          # 找到 CPU 高的 Java 进程 pid
top -Hp <pid>                # 找到进程内 CPU 高的线程 tid
printf "%x\n" <tid>          # 转十六进制（jstack 里 nid 是十六进制）
jstack <pid> | grep -A 30 <nid>   # 定位线程栈
```

- 更快：Arthas `dashboard` / `thread -n 3`（直接列最忙 3 个线程及栈）；async-profiler CPU 火焰图（采样无安全点偏差，聚合热点）。
- **区分根因**：GC 线程高 → `jstat -gcutil` / GC 日志（频繁 Full GC）；业务线程高 → 死循环、正则回溯、序列化热点、CAS 自旋。

**追问：async-profiler vs jstack？**
jstack 是瞬时快照（可能错过热点），async-profiler 是持续采样火焰图（CPU/alloc/lock/wall），更适合定位"偶发/分散"热点。深入见 [JVM 性能排查工具链](performance-tools-and-troubleshooting.md)。

### 7.7 容器内存：OOMKilled vs JVM OOM（热门）

**结论**：JDK 8u191+/10+ 容器感知（`UseContainerSupport` 默认开），读 cgroup 限制；但**堆 ≠ 进程内存**，预算要算全。

- `-XX:MaxRAMPercentage` 默认 25%（堆 = 容器限制 × 25%），容器里常设 50~75%。
- **进程内存 = 堆 + 元空间 + Code Cache + 线程栈 + 直接内存 + GC 结构 + native 库**；总和超 cgroup 限制 → **OOMKilled**（内核杀，exit 137，无 Java 异常无 dump）。
- **JVM OOM**：Java 层异常，可 dump 可捕获；两者排查路径完全不同。
- `-XX:ActiveProcessorCount` 修正 CPU 数（影响 GC 线程数、ForkJoinPool 并行度）。

**追问：容器 4G、堆设 1G 为什么还 OOMKilled？**
元空间、几百线程栈、直接内存、Code Cache 等加起来超了 4G；要按全口径预算，不是只看堆。深入见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

### 7.8 工具链速查

| 工具 | 用途 | 一句话 |
| --- | --- | --- |
| jps | 进程列表 | 找 pid |
| jstat -gcutil | GC 统计 | 看 GC 频率/各区占用 |
| jmap | dump / histo | 堆快照与实例排行 |
| jstack | 线程栈 | 死锁/CPU 定位 |
| jcmd | 瑞士军刀 | GC.run / VM.flags / JFR.start / VM.native_memory |
| JFR / JMC | 低开销持续记录 | JEP 328（JDK 11，8u262 回移），生产可用 |
| NMT | JVM 原生内存跟踪 | `-XX:NativeMemoryTracking=summary`，jcmd 看 diff |
| async-profiler | 火焰图 | CPU/alloc/lock/wall，无安全点偏差 |
| Arthas | 在线诊断 | dashboard/thread/watch/trace/profiler |
| MAT | 堆 dump 分析 | 支配树/GC Root 链 |
| JOL | 对象布局 | 实测对象大小 |

- **jcmd attach 机制**：Attach API 创建 `.attach_pid<pid>` 文件 + 发信号，目标 JVM 启动 Attach Listener 线程，经 socket 通信——这是 jcmd/jstack/JFR 远程控制的底层。细节见 [JVM 性能排查工具链](performance-tools-and-troubleshooting.md)。

**追问：JFR 开销多大？**
通常 < 2%，可生产常开；事件覆盖 GC、分配、锁、CPU 负载、安全点等，是"事后回溯"的首选。

---

## 8. JVM 版本演进与生态

### 8.1 JDK 8 → 27 关键变更速览（JDK 25 为本文基线）

| 版本 | JVM 相关变更 | JEP |
| --- | --- | --- |
| 8 | PermGen → Metaspace；默认 Parallel；Lambda（invokedynamic）；G1 字符串去重（8u20） | 122 / 192 |
| 9 | **G1 默认**；模块化 + 强封装起步；统一日志；Compact Strings；分段 Code Cache；jaotc AOT（实验）；CMS 废弃 | 248 / 158 / 271 / 254 / 197 / 295 / 291 / 261 |
| 10 | AppCDS 开源；G1 并行 Full GC；Graal 实验 JIT | 310 / 307 / 317 |
| 11 | ZGC 实验；Epsilon；JFR | 333 / 318 / 328 |
| 12 | Shenandoah 实验；默认 CDS 归档；G1 可中止混合收集 + 空闲归还 | 189 / 341 / 344 / 346 |
| 14 | **CMS 移除** | 363 |
| 15 | ZGC/Shenandoah 生产；**偏向锁废弃禁用** | 377 / 379 / 374 |
| 16 | Elastic Metaspace；强封装默认 deny | 387 / 396 |
| 17（LTS） | **强封装**（--illegal-access 失效）；jaotc/Graal JIT 移除 | 403 / 410 |
| 18 | 偏向锁彻底移除 | JDK-8256425 |
| 21（LTS） | **分代 ZGC**；**虚拟线程**；准备限制动态 agent 加载 | 439 / 444 / 451 |
| 22 | G1 Region Pinning（JNI）；FFM 转正 | 423 / 454 |
| 23 | **分代 ZGC 默认**；Unsafe 内存方法废弃 | 474 / 471 |
| 24 | **单代 ZGC 移除**；紧凑对象头实验；**Leyden AOT 缓存**；synchronized 不再 pin；分代 Shenandoah 实验；G1 屏障延迟展开；Unsafe 告警 | 490 / 450 / 483 / 491 / 404 / 475 / 498 |
| 25（LTS） | **紧凑对象头产品化（仍 opt-in）**；Leyden AOT 命令行简化 + 方法 profiling；分代 Shenandoah 产品化；ScopedValue 转正 | 519 / 514 / 515 / 521 / 506 |
| 27（超出本文基线） | **紧凑对象头默认（JEP 534）**；G1 一律默认（JEP 523，取消"≤1 CPU 或 <1792MB 选 Serial"的启发式） | 534 / 523 |

**能说清"CMS 9 废弃 14 移除""偏向锁 15 废弃 18 移除""分代 ZGC 21 引入 23 默认 24 删单代""紧凑对象头 24 实验、25 产品化、27 默认（534）"，版本题就稳了。**

### 8.2 紧凑对象头（热门）

**结论**：对象头 96~128 位 → **64 位（8B）**，堆占用显著下降；JDK 24 实验（JEP 450）→ JDK 25 产品化（JEP 519，**仍 opt-in**）→ **JDK 27 设为默认（JEP 534）**。

- **机制**：把压缩类指针并入 Mark Word（合成 64 位头），保留锁/hash/GC 年龄等信息。
- **收益**（JEP 519 数据）：SPECjbb2015 堆占用 -22%、CPU -8%、G1/Parallel GC 次数 -15%。
- **开关**：`-XX:+UseCompactObjectHeaders` 开（JDK 25 起无需 `UnlockExperimentalVMOptions`）；**JDK 27 默认开启**，`-XX:-UseCompactObjectHeaders` 关闭。
- **边界**：JEP 519 明确"非目标"就是设为默认，所以 25 仍需显式开启；为 Valhalla 预留了 4 个位，identity hash 空间被压缩。JDK 27 默认后旧 96 位布局仍保留，仅计划未来废弃。

**追问：为什么 25 还不默认、27 才默认？**
对象头布局牵动锁、GC、Valhalla 值类型等多方，JEP 519 先产品化让用户验证；JDK 27 的 JEP 534 才设为默认，并保留 `-XX:-UseCompactObjectHeaders` 回退。

### 8.3 Leyden AOT：从 CDS 到 AOT 缓存（热门）

**结论**：Project Leyden 目标是"把启动工作前移"；AOT 缓存把**已加载/链接的类**与**方法 profile** 存盘，启动与预热显著加速，且保留 JVM 完整语义。

- **演进**：CDS（JDK 5）→ AppCDS（10，JEP 310）→ 默认 CDS 归档（12，JEP 341）→ 动态 CDS（13）→ **Leyden AOT 缓存**（24，JEP 483）→ 一步创建（25，JEP 514，`-XX:AOTCacheOutput`）+ **AOT 方法 profiling**（JEP 515，缓存训练期 profile 让 JIT 启动即编译热点）。
- **JDK 25 用法**：

```bash
java -XX:AOTCacheOutput=app.aot -jar app.jar   # 训练运行 + 生成缓存（一步）
java -XX:AOTCache=app.aot -jar app.jar         # 生产用缓存启动
```

- **vs jaotc**：JDK 9 的 jaotc（JEP 295）把字节码编译成本地库，JDK 17 移除（JEP 410，使用少、维护成本高）；Leyden **缓存类加载/链接/profile**，保留动态特性。
- **JEP 544（AOT 代码编译，目标 JDK 28，JDK 25 基线不含）**：训练运行把热点方法编译成 AOT 原生码存入缓存，启动即用；与 JIT 并存，缓存失效/去优化时回退解释器与 C1/C2。

**追问：AOT 缓存和 native image 区别？**
AOT 缓存仍跑在完整 JVM 上（反射/动态类加载都在），只是启动快；native image 是封闭世界编译成原生可执行文件，丢失动态特性（见 8.4）。深入见 [JVM 版本演进与生态](jvm-evolution-and-ecosystem.md)。

### 8.4 GraalVM native image：取舍（热门）

**结论**：native image 用**封闭世界假设**在构建期编译成原生可执行文件，启动毫秒级、内存几十 MB；代价是丢失 JVM 动态特性与峰值吞吐。

| 维度 | JVM（JIT） | native image |
| --- | --- | --- |
| 启动 | 秒级（需预热） | 毫秒级 |
| 内存 | 数百 MB+ | 几十 MB |
| 峰值吞吐 | JIT 激进优化，高 | 无运行期 JIT，较低 |
| 反射/动态代理 | 自由 | 构建期配置（reflection-config） |
| 动态类加载 | 支持 | 不支持 |
| 构建速度 | 快 | 慢（分钟级） |

- **适合**：Serverless/CLI/sidecar 等启动与内存敏感场景；**不适合**：重反射且未适配的框架、需要运行期动态性的应用。
- Spring Boot 3+ 的 AOT 处理会为 native image 生成反射/资源配置。

**追问：为什么峰值吞吐更低？**
没有运行期 profile 引导的激进 JIT 优化（内联/去虚化等），native image 是静态编译的折中。

### 8.5 CRaC：检查点恢复（热门）

**结论**：CRaC（Coordinated Restore at Checkpoint）是 OpenJDK 项目（非 JEP），把运行中的 JVM 检查点落盘、恢复时毫秒级启动；关键是**资源协调**。

- 基于 CRIU（Linux），把进程状态快照后在新进程恢复。
- **资源协调**：文件/socket/线程等需在检查点前注册、恢复时关闭/重开（CRaC API）——有状态资源必须框架适配。
- Spring Boot 3.2+ 支持；与 CDS/AOT（只缓存类数据）、native image（无 JVM）是不同路线。
- **落地状态（截至 2026-11）**：CRaC **仍未进 mainline JDK**，主要由 Azul Zulu / Liberica 等厂商构建提供。
- **边界**：仅 Linux、需内核支持、有状态资源适配成本高。

**追问：CRaC vs Leyden AOT？**
CRaC 保留完整运行期状态（堆、线程），恢复即"热"；AOT 只前移启动工作，恢复后仍需预热。两者可互补。深入见 [JVM 版本演进与生态](jvm-evolution-and-ecosystem.md)。

### 8.6 虚拟线程对 JVM 的影响（热门）

**结论**：虚拟线程（JDK 21，JEP 444）把栈从原生内存搬到**堆上（StackChunk）**，改变了 GC 的对象构成与内存模型。

- 百万虚拟线程 = 百万堆上栈块对象 → GC 压力构成变化（短命栈块增多，年轻代回收占比上升）。
- **pinning**：JDK 21 中 synchronized/native 内阻塞会钉住载体线程；**JDK 24（JEP 491）解决 synchronized pinning**（native/FFM 仍 pin）。
- **ThreadLocal 内存放大** → 用 ScopedValue（JDK 25 转正，JEP 506）；载体线程是 work-stealing 的 ForkJoinPool。

**追问：虚拟线程对 GC 友好吗？**
栈块短命、年轻代可回收，但堆上对象总量增加；海量虚拟线程场景要重新评估堆大小与 GC 选择，ThreadLocal 缓存复用模式也要改。详见并发主题 [虚拟线程与结构化并发](../concurrency/virtual-threads.md)。

### 8.7 强封装与 Unsafe 治理（热门）

**结论**：JDK 内部 API 从"默认可访问"走向"强封装"，Unsafe 内存方法逐步移除；老框架反射 hack 需要 `--add-opens` 或升级。

- **强封装**：JDK 9 模块化；JDK 16 默认 deny（JEP 396）；JDK 17 `--illegal-access` 失效（JEP 403），只能 `--add-opens` 显式开放。
- **Unsafe 治理**：JDK 23 内存访问方法废弃（JEP 471）→ JDK 24 首次使用告警（JEP 498，`--sun-misc-unsafe-memory-access=warn` 默认）→ 未来 deny/移除。
- **替代**：堆内用 VarHandle（JEP 193，JDK 9）；堆外用 FFM 的 MemorySegment/Arena（JEP 454，JDK 22）。

**追问：为什么治理 Unsafe？**
内存不安全（越界/释放后使用）、阻碍 Valhalla 对象布局演进；标准 API（VarHandle/FFM）提供等价能力且受 JVM 管控。

### 8.8 升级建议（选型）

**结论**：新项目 JDK 25 LTS；存量 8 → 17/21/25 分步走；LTS 节奏已改 2 年（17→21→25）。

| 检查项 | 风险 |
| --- | --- |
| GC 参数 | CMS 移除（14），`UseConcMarkSweepGC` 被忽略；偏向锁参数失效 |
| 反射 | 强封装，需 `--add-opens` 或升级依赖 |
| 依赖 | javax→jakarta（Spring 生态）、ASM/CGLIB 版本适配 |
| 字符串 | Compact Strings 内存变化（通常正向） |
| 监控 | GC 日志格式变化（JDK 9+ `-Xlog`），解析器要更新 |
| 验证 | 压测 + JFR 基线对比，灰度上线 |

**追问：为什么不该停在 8？**
安全更新、ZGC/分代、虚拟线程、容器感知、紧凑对象头等收益都在新版本；8 的 CMS/偏向锁/永久代知识要会，但生产应升级。深入见 [JVM 版本演进与生态](jvm-evolution-and-ecosystem.md)。

---

## 9. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | JVM 内存 = 堆 + 栈？ | **错**：还有方法区（元空间）、PC、本地方法栈、直接内存、Code Cache |
| 2 | 方法区 = 永久代？ | **错**：方法区是 JVMS 规范，永久代是 HotSpot ≤7 实现，JDK 8+ 是 Metaspace（JEP 122） |
| 3 | 线程私有的区域 | PC、虚拟机栈、本地方法栈；堆和方法区共享 |
| 4 | 永久代为什么换元空间 | 大小难调/易 OOM/GC 效率低；类元数据移本地内存，按加载器回收（JEP 122） |
| 5 | 字符串常量池位置与 intern | JDK 6 永久代、7+ 堆；intern 6 复制进池、7+ 记录堆引用 |
| 6 | TLAB 在堆上？ | **对**：Eden 里线程私有分配缓冲，避免分配同步（`UseTLAB` 默认开） |
| 7 | 对象创建五步 | 类加载检查 → 分配（TLAB）→ 零值 → 设对象头 → `<init>` |
| 8 | 对象头组成与 new Object() | Mark Word 8B + Klass 指针 4B（压缩）；new Object() = 16B（12+4 对齐） |
| 9 | 压缩指针为什么 32GB | 32 位偏移 × 8B 对齐 = 32GB；对齐 16 可扩 64GB 但浪费填充 |
| 10 | 紧凑对象头 25 默认了？ | **没有（25）**：JEP 519 产品化但仍 opt-in；**JDK 27 才默认（JEP 534，`-XX:-UseCompactObjectHeaders` 关闭）**，头 96~128 位→64 位 |
| 11 | 类加载一定触发初始化？ | **错**：加载 ≠ 初始化；首次主动使用才初始化；clinit JVM 保证线程安全仅一次 |
| 12 | 被动引用三例 | 数组 new A[10]、子类访问父类静态字段、static final 编译期常量 |
| 13 | 双亲委派为什么 + 类身份 | 核心 API 安全 + 避免重复加载；类身份 = 加载器实例 + 全限定名 |
| 14 | 怎么打破双亲委派 | SPI 线程上下文加载器、Tomcat webapp 优先、热部署新加载器 |
| 15 | Class.forName vs loadClass | forName 默认初始化，loadClass 只加载；JDBC 注册靠 forName |
| 16 | 类卸载条件与元空间泄漏 | 实例 + 加载器 + Class 全不可达；泄漏多因动态类生成 + 加载器被持有 |
| 17 | 五条 invoke 指令 | invokestatic / invokespecial / invokevirtual / invokeinterface / invokedynamic |
| 18 | 重载 vs 重写分派 | 重载静态分派编译期看声明类型；重写动态分派运行期看实际类型 |
| 19 | vtable vs itable | 虚方法表索引直命 vs 接口方法表搜索，invokeinterface 更慢 |
| 20 | Lambda = 匿名内部类？ | **错**：invokedynamic + LambdaMetafactory 运行期生成实现类（15+ hidden class） |
| 21 | JIT 为什么存在 / 分层 | 解释器慢，热点编译本地码；分层 0 解释 → 1-3 C1 → 4 C2；OSR 替换热循环栈帧 |
| 22 | 为什么可达性不用引用计数 | 引用计数解不了循环引用，且计数维护开销大 |
| 23 | GC Roots 有哪些 | 栈帧局部变量、静态变量、常量引用、JNI 引用、活跃线程、monitor 等 |
| 24 | 四种引用 | 强（不回收）软（内存不足）弱（下次 GC）虚（回收通知，配 ReferenceQueue） |
| 25 | 软引用适合做缓存？ | **有陷阱**：回收时机不可控，压力下清空致雪崩；精确缓存用 LRU/LFU |
| 26 | 三色标记对象消失两条件 | 黑→白新增引用 **且** 灰→白路径全删，同时满足才消失 |
| 27 | SATB vs 增量更新 | G1 记录被删引用（快照）vs CMS 记录新增引用（remark 重扫黑） |
| 28 | 分代与卡表 | 年轻复制老年整理（弱分代假说）；卡表记老→年轻引用，Minor GC 免扫全老年代 |
| 29 | 安全点 / TTSP | STW 需所有线程到安全点；int 计数循环默认无轮询致久等（TTSP） |
| 30 | Full GC 一定回收新生代？ | **对**：Full GC = 整堆 + 方法区；Minor 年轻、Major 术语歧义、Mixed G1 年轻+部分老 |
| 31 | CMS 四阶段与失败 | 初始标记 STW/并发标记/重新标记 STW/并发清除；碎片→concurrent mode failure 退化 Serial Old；9 废弃 14 移除 |
| 32 | G1 核心机制 | Region + RSet + SATB；Young/Mixed；IHOP 触发并发标记；暂停预测按 MaxGCPauseMillis 选 CSet |
| 33 | ZGC 没有 STW？ | **错**：分代按 Minor/Major 各有 Mark Start/End（Major 另有 Relocate Start）根扫描 STW，亚毫秒不随堆增长（非分代经典周期为三处）；着色指针 + 加载屏障重映射 + store barrier 标记/记忆集 |
| 34 | 分代 ZGC 版本链 | JDK 21 JEP 439 引入 → 23 JEP 474 默认 → 24 JEP 490 移除单代 |
| 35 | 收集器选型 | 默认 G1；低延迟大堆 ZGC/Shenandoah；吞吐 Parallel；小堆 Serial；短任务 Epsilon；CMS 已移除 |
| 36 | OOM 分类 + 容器 | 堆/元空间/直接内存/native 线程等；OOMKilled 是 cgroup 杀非 JVM OOM；MaxRAMPercentage 默认 25% |
| 37 | CPU 飙高 SOP + 泄漏定位 | top→top -Hp→十六进制→jstack nid；Arthas thread -n 3；泄漏用 MAT 支配树 + GC Root 链 |
| 38 | 虚拟线程对 JVM 影响 | 栈块上堆改变 GC 构成；JDK 24 JEP 491 解决 synchronized pinning；ThreadLocal→ScopedValue |
| 39 | 强封装与 Unsafe | 16 默认 deny（396）、17 illegal-access 失效（403）；Unsafe 23 废弃（471）24 告警（498），替代 VarHandle/FFM |
| 40 | 启动加速路线 | CDS/AppCDS → Leyden AOT 缓存（483/514/515）→ native image（封闭世界）→ CRaC 检查点恢复 |

---

## 10. 面试答题模板与反问

### 10.1 四段式套用示例

**例 1：问"收集器怎么选"**

> **结论**：默认 G1，低延迟大堆 ZGC，吞吐批处理 Parallel。**机制**：G1 用 Region + 暂停预测平衡延迟与吞吐；ZGC 并发标记-整理 + 加载屏障做到亚毫秒暂停；Parallel 多线程 STW 吞吐优先。**边界**：ZGC 有屏障吞吐代价、不用压缩指针，小堆 G1 足够；CMS 已在 JDK 14 移除，别再提。**实践**：我们订单服务 JDK 17 用默认 G1，P99 暂停 50ms 达标，没盲目上 ZGC；大堆缓存服务才评估分代 ZGC。

**例 2：问"线上接口偶发 2s 尖刺，怎么查"**

> **结论**：先区分 GC 暂停、安全点等待（TTSP）、业务代码三类。**机制**：GC 日志看暂停时长与原因；`-Xlog:safepoint` 看 TTSP（int 计数循环是经典元凶）；JFR/async-profiler 看业务热点。**边界**：GC 日志暂停短但接口慢，可能是 TTSP 或锁等待，不是 GC 本身——别只盯 GC。**实践**：遇到过 int 计数长循环导致 TTSP 秒级，开 `UseCountedLoopSafepoints` + 改 long 索引解决，沉淀了"长循环用 long 索引"的评审项。

**例 3：问"G1 为什么是默认收集器"**

> **结论**：JDK 9（JEP 248）G1 取代 Parallel 成默认，兼顾吞吐与可预测暂停，通用性最好。**机制**：Region + RSet + SATB 并发标记 + 复制整理无碎片；暂停预测模型按 `MaxGCPauseMillis` 选 CSet。**边界**：小堆吞吐场景 Parallel 仍更优；G1 RSet 有内存开销；evacuation failure 会退化 Full GC。**实践**：默认 G1 + `MaxGCPauseMillis=200` + 监控 IHOP 与晋升，多数服务无需换收集器。

### 10.2 万能结构：背景 → 方案 → 权衡 → 结果

问"你排查过什么 JVM 相关的线上问题"：

> **背景**：促销服务每 10 分钟一次 Full GC，P99 尖刺。
> **排查**：GC 日志显示老年代持续增长、Young GC 晋升量大；`jmap -histo` 发现 byte[] 占大头；MAT 支配树定位到一个无界本地缓存持有大数组。
> **方案**：缓存改 Caffeine 有界 + 过期；大对象拆分；预配 `HeapDumpOnOutOfMemoryError`；`-Xmx` 按容器预算重设。
> **权衡**：没盲目换 ZGC——问题是泄漏不是收集器，换收集器只会掩盖。
> **结果**：Full GC 从 10 分钟级降到天级，P99 稳定；沉淀"缓存必须有界"评审项。

### 10.3 不会答时怎么办

不要编。可以说：

- "这块我没在生产实践过，我的理解是……（讲机制），如果是我会先写个最小 demo + GC 日志验证。"
- 拉回熟悉的相邻领域："这和我们排查 Full GC 的思路类似，本质都是内存生命周期管理问题……"

面试官更怕"张口就来"，不怕"知道边界"——能说出"这个方案在 XX 条件下不成立"比背全参数更加分。

### 10.4 可以反问的问题

- 你们线上 JDK 版本是 8/17 还是 21/25？升级计划怎么推进？CMS 遗留参数清理了吗？
- GC 用的什么？G1 暂停目标怎么定？有没有评估过 ZGC？
- 可观测性怎么做？JFR 常开吗？GC 日志采集了吗？OOM dump 有预案吗？
- 容器内存预算怎么算？遇到过 OOMKilled 吗，怎么和 JVM OOM 区分排查的？

这些问题能让面试官感觉你真的维护过 JVM 工程，而不是只背过八股。

---

## 11. 参考资料

**规范与官方文档**

- JVMS（Java SE 25）：<https://docs.oracle.com/javase/specs/jvms/se25/html/index.html>（内存区域、类加载、字节码权威定义）
- JLS（Java SE 25）：<https://docs.oracle.com/javase/specs/jls/se25/html/index.html>
- Oracle JDK 25 文档：<https://docs.oracle.com/en/java/javase/25/>
- GC 调优指南（JDK 25）：<https://docs.oracle.com/en/java/javase/25/gctuning/>
- 故障排查指南（JDK 25）：<https://docs.oracle.com/en/java/javase/25/troubleshoot/>
- JFR 文档（JDK 25）：<https://docs.oracle.com/en/java/javase/25/jfr/>
- OpenJDK JEP 索引：<https://openjdk.org/jeps/0>
- HotSpot 源码（jdk25u）：<https://github.com/openjdk/jdk25u>；主线 <https://github.com/openjdk/jdk>

**关键 JEP（均已对照 openjdk.org/jeps 核验）**

- 内存与对象：JEP 122（移除永久代，8）、254（Compact Strings，9）、387（Elastic Metaspace，16）、450（紧凑对象头实验，24）、519（紧凑对象头产品化，25）、534（紧凑对象头默认，27）、192（G1 字符串去重，8u20）
- 类加载与封装：JEP 261（模块系统，9）、396（强封装默认 deny，16）、403（强封装，17）、371（Hidden Classes，15）、451（准备限制动态 agent 加载，21）、421（finalization 废弃，18）、471（Unsafe 内存方法废弃，23）、498（Unsafe 告警，24）、193（VarHandle，9）、454（FFM，22）
- 执行与 JIT：JEP 197（分段 Code Cache，9）、295（jaotc AOT，9）、317（Graal 实验 JIT，10）、410（移除 jaotc/Graal JIT，17）、483（AOT 类加载链接，24）、514（AOT 命令行 ergonomics，25）、515（AOT 方法 profiling，25）、544（AOT 代码编译，28）
- GC：JEP 248（G1 默认，9）、523（G1 一律默认，27）、291（CMS 废弃，9）、363（CMS 移除，14）、333（ZGC 实验，11）、377（ZGC 生产，15）、439（分代 ZGC，21）、474（分代 ZGC 默认，23）、490（移除单代 ZGC，24）、189（Shenandoah 实验，12）、379（Shenandoah 生产，15）、404（分代 Shenandoah 实验，24）、521（分代 Shenandoah 产品化，25）、318（Epsilon，11）、307（G1 并行 Full GC，10）、344（G1 可中止混合收集，12）、346（G1 空闲归还，12）、423（G1 Region Pinning，22）、475（G1 屏障延迟展开，24）
- 日志与工具：JEP 158（统一 JVM 日志，9）、271（统一 GC 日志，9）、328（JFR，11）、310（AppCDS，10）、341（默认 CDS 归档，12）
- 并发相关：JEP 374（偏向锁废弃，15）、444（虚拟线程，21）、491（synchronized 无 pinning，24）、506（ScopedValue，25）

**源码锚点（点到为止，深入走读见各专题）**

- Java 侧：`ClassLoader#loadClass`（双亲委派）、`Class#forName`（加载与初始化）、`LambdaMetafactory#metafactory`（Lambda 引导）
- HotSpot C++ 侧：`InstanceKlass::initialize`（类初始化）、`markWord` / `oopDesc`（对象头与布局）、`ThreadLocalAllocBuffer`（TLAB）、`G1CollectedHeap`（G1）、`ZBarrier`（ZGC 加载屏障）、`SafepointSynchronize`（安全点）、`CompileBroker`（JIT 编译）

**书籍**

- 《深入理解 Java 虚拟机（第 3 版）》周志明 —— 中文经典入门；注意其版本基线较早，新收集器与 Leyden 等进展以 JEP 为准
- 《The Garbage Collection Handbook》Jones / Hosking / Moss —— GC 算法权威

---

## 附：一页速记

**内存与对象**
1. 内存 ≠ 堆+栈：私有 PC/虚拟机栈/本地方法栈，共享堆/方法区，另有直接内存/Code Cache。方法区是规范，永久代（≤7）/元空间（8+，122）是实现。字符串池 7+ 在堆，intern 6 复制 7+ 记引用。
2. 创建：加载检查→分配（TLAB 在 Eden）→零值→对象头→`<init>`。头 = Mark Word 8B + Klass 4B，new Object() 16B；压缩指针 32 位×8=32GB；紧凑对象头 24 实验、25 产品化、27 默认（450/519/534，8B）。

**类加载**
3. 加载→验证→准备（零值）→解析→初始化→使用→卸载；加载 ≠ 初始化，clinit 首次主动使用触发、线程安全仅一次；被动引用（数组/父类静态字段/编译期常量）不触发。
4. 双亲委派为安全+唯一性，类身份 = 加载器+全限定名；打破：SPI 上下文加载器/Tomcat webapp 优先/热部署。forName 初始化、loadClass 不；卸载需实例+加载器+Class 全不可达。

**字节码与执行**
5. 栈帧 = 局部变量表（slot，this 在 0，可复用）+操作数栈+动态链接+返回地址。五 invoke：static/special 编译期，virtual（vtable）/interface（itable 搜索）/dynamic（引导）。
6. 重载静态分派（声明类型）、重写动态分派（实际类型）；Lambda = invokedynamic + LambdaMetafactory。JIT 分层 0→C1→C2 + OSR；逃逸分析做标量替换/锁消除。

**GC 基础**
7. 可达性（GC Roots）非引用计数（循环引用）；四引用强/软/弱/虚，软引用缓存有雪崩陷阱。三色消失：黑→白新增 且 灰→白全删；增量更新（CMS）破①、SATB（G1）破②。
8. 年轻复制老年整理（分代假说），卡表记跨代引用；STW 需安全点，int 计数循环致 TTSP 久等。Full GC 整堆+方法区（必含新生代），Major 歧义，Mixed 是 G1 年轻+部分老。

**收集器**
9. Serial 单线程/Parallel 吞吐（8 默认）；CMS 初标 STW/并发标/重标 STW/并发清，碎片→concurrent mode failure 退化 Serial Old，9 废弃 14 移除（291/363）。
10. G1（9+ 默认，248；27 起一律默认 523）：Region（>50% 为 Humongous，源码口径）+RSet+SATB，IHOP 45% 触发并发标记，暂停预测按 MaxGCPauseMillis 200ms 选 CSet，evacuation failure→Full GC。
11. ZGC 25 为分代：低 16 位元数据、加载屏障重映射、store barrier 标记，STW 仅根扫描亚毫秒；11 实验→15 生产→21 分代（439）→23 默认（474）→24 删单代（490）。Shenandoah 25 分代产品化（521）单代仍默认、Oracle 不含；Epsilon 不回收（318）。

**调优与排查**
12. 三角延迟/吞吐/占用，先改代码再调参；Xms=Xmx、MetaspaceSize 是 GC 阈值、MaxRAMPercentage 默认 25%。GC 日志看频率/暂停/回收量/晋升/老年代趋势。
13. OOM 分堆/元空间/直接/native 线程，OOMKilled（137）是 cgroup 杀非 JVM OOM。泄漏 dump→MAT 支配树→GC Root 链；CPU top→top -Hp→十六进制→jstack nid。

**版本与生态**
14. PermGen→Metaspace（122）、G1 默认（248）、CMS 移除（363）、偏向锁 15 废弃 18 移除（374）、强封装 16/17（396/403）、Unsafe 23/24 治理（471/498）。
15. 启动加速：CDS/AppCDS（310）→Leyden AOT 缓存（483/514/515，留 JVM 语义）→native image（封闭世界）→CRaC（检查点恢复）。虚拟线程栈块上堆，24 解 synchronized pinning（491），ScopedValue 25 转正（506）。

**一句话**
> JVM 的所有面试题，最终都指向同一个判断：**你知不知道自己正在用"自动内存管理 + 运行时编译"换取开发效率，并且清楚每个机制靠什么成立、在哪里失效、代价由谁承担、什么场景该换方案。**