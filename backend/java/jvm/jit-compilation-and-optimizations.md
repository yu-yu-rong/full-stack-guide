# JIT 编译与优化：分层编译、内联与逃逸分析、去优化与 AOT

> 一句话概括：JIT 的本质是「用运行时信息换取静态编译拿不到的优化机会」——分层编译决定**何时编译**，内联与逃逸分析决定**优化多深**，去优化为激进优化兜底，AOT（Project Leyden）则把 JIT 放弃的启动成本重新捡回来；本文讲清这一连串交换的机制、边界与代价。

预计阅读时间：大约 70 分钟

所属主题：[JVM 常见面试题总结](summary.md)

**版本基线**：以 JDK 25 LTS（HotSpot，OpenJDK `openjdk/jdk25u` 仓库）为基线。Java 侧源码锚点用 `类名#方法名`，HotSpot C++ 侧用 `类名::方法名` 并给出 `src/hotspot/share/...` 文件路径；与 JDK 8/11/17/21 的差异单独注明。关键结论已对照 JEP 官方页面（openjdk.org/jeps/xxx）与 jdk25u 源码核验（2026-11），未验证项在文中明确说明。解释器与字节码执行的基础见 [字节码与执行引擎](bytecode-and-execution-engine.md)，本文聚焦「编译」这一半。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、2.4、3.1、5.1~5.2、10 | 混合模式是什么、热点怎么判定、分层五级、内联与逃逸分析的结论 |
| 中级（1~3 年） | 2.2~2.3、3.2~3.5、4、5 全部、6.1~6.3、7 | 阈值语义、OSR、编译队列、各优化手段的机制与源码锚点 |
| 高级（3 年+） | 2.2 动态阈值、6.4~6.5、7.3、8、9 | 去优化风暴、Code Cache 断崖、Leyden 工作流、长尾 RT 排查 |
| 选型/架构 | 4.2~4.3、8.5、9.4、10 Q5/Q10 | Graal 现状、AOT vs native image、什么场景不该依赖 JIT |

目录：

1. 为什么需要 JIT：混合模式的妥协
2. 热点探测：计数器、阈值与 OSR
3. 分层编译：五个执行级别
4. C1、C2 与 Graal：编译器家族
5. 关键优化手段
6. 激进优化与去优化
7. Code Cache：JIT 产物的仓库
8. AOT 与 Project Leyden
9. 边界与实践：预热、观测与选型
10. 高频追问集
11. 参考资料

---

## 1. 为什么需要 JIT：混合模式的妥协

### 1.1 解释的慢与纯编译的浪费

**结论**：HotSpot 默认采用**混合模式（mixed mode）**——字节码先解释执行，运行中探测热点，把热点代码编译成本地机器码并缓存复用。这是「启动速度」与「峰值性能」之间的工程妥协。

两个极端各自的问题：

| 方案 | 问题 | 机制 |
| --- | --- | --- |
| 纯解释执行 | 慢 | 每条字节码都要经历「取指 → 译码（dispatch 到对应处理例程）→ 执行 → 更新 PC」的循环；一次 `iadd` 在解释器里是十几条宿主指令，编译后可能只是一条 `add`。dispatch 开销与无法跨字节码优化是解释执行的固有成本 |
| 启动前全量编译（纯 AOT） | 启动慢且浪费 | 典型应用符合「二八定律」：大部分代码只执行一两次（初始化、异常分支、冷门功能），为它们付出编译成本毫无收益；而真正热的代码占比很小。全量编译把成本摊给了所有代码，启动时间不可接受 |

混合模式的思路：**让 99% 的代码便宜地解释执行，把编译预算集中花在 1% 的热点上**，并且利用解释执行期间收集的运行信息（profile）做静态编译做不到的激进优化（见第 5、6 章）。

### 1.2 三种执行模式

| 模式 | 参数 | 行为 | 适用 |
| --- | --- | --- | --- |
| 混合模式（默认） | `-Xmixed` | 解释执行 + 热点 JIT 编译 | 绝大多数场景 |
| 纯解释 | `-Xint` | 所有字节码只解释执行，不编译 | 排查「是否 JIT 编译引入的问题」、极短命进程；性能大幅下降 |
| 纯编译 | `-Xcomp` | 方法首次调用即编译，跳过解释预热 | 测试/诊断；**不推荐生产使用**：没有 profile 喂给 C2，编译质量差，启动时还会形成编译风暴 |

`-Xcomp` 在分层编译下的实际行为（jdk25u `CompilerConfig::set_compilation_policy_flags`，`src/hotspot/share/compiler/compilerDefinitions.cpp` 中的注释）：先编译 level 3（C1 完整 profiling）版本，执行一次后再编译 level 4（C2）——即便如此，profile 也远不如正常预热充分。

**边界与代价**：混合模式的代价是**预热期（warmup）**——进程刚启动时跑的是解释器和 C1 代码，性能远低于峰值；发布/扩容后的前几分钟 RT 偏高是正常现象，治理手段见第 9 章与第 8 章的 AOT。

**追问：为什么不用「启动时编译热点、其余解释」的静态方案？** 因为「哪些代码热」只有运行时才知道，且随负载变化；静态猜热点要么猜错（浪费），要么需要训练数据——这正是 Leyden AOT 在做的事（第 8 章），但它依然保留 JIT 兜底。

### 1.3 什么是热点代码

HotSpot 的「热点」有两类，对应两个计数器：

- **被多次调用的方法**：方法调用计数器（invocation counter）累计；
- **被多次执行的循环体**：回边计数器（back edge counter）累计——字节码中向后跳转的边（循环回跳）每执行一次计一次。

注意「热点」的粒度是**方法或循环体**，不是「类」或「代码行」；一个只调用一次但内部有亿次循环的方法，靠回边计数器照样成为热点（OSR，见 2.4）。

---

## 2. 热点探测：计数器、阈值与 OSR

### 2.1 两个计数器

**结论**：HotSpot 用**基于计数器的热点探测**——方法调用计数器 + 回边计数器，超过阈值就触发编译。计数器放在 `MethodCounters`（解释执行阶段）与 `MethodData`（MDO，profiling 阶段）中。

| 计数器 | 计什么 | 触发的编译 |
| --- | --- | --- |
| 方法调用计数器 | 方法被调用的次数 | 普通编译（整个方法） |
| 回边计数器 | 循环回跳的次数 | OSR 编译（从循环头进入的编译版本） |

计数器溢出不是「每次都检查」：解释器按 `Tier?InvokeNotifyFreqLog` / `Tier?BackedgeNotifyFreqLog` 控制的频率（2 的幂次）采样通知编译策略，避免每次调用都陷入 runtime（jdk25u `compilationPolicy.hpp` 头部注释）。

### 2.2 分层编译下阈值的实际语义（高频误传点）

**结论**：`-XX:CompileThreshold=10000`（x86 平台默认值，`src/hotspot/cpu/x86/c2_globals_x86.hpp`）是**非分层模式**的语义；**分层编译（默认开启）下，方法何时编译由 Tier3\*/Tier4\* 一族阈值决定**，「调用一万次才编译」的说法在默认配置下不成立。

jdk25u 中的实际默认值（`src/hotspot/share/compiler/compiler_globals.hpp`，已逐一核验）：

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `Tier3InvocationThreshold` | 200 | 调用数超过即触发 tier 3 编译 |
| `Tier3MinInvocationThreshold` | 100 | 与下一条配合的最小调用数 |
| `Tier3CompileThreshold` | 2000 | 调用数 + 回边数超过即触发 tier 3 |
| `Tier3BackEdgeThreshold` | 60000 | tier 3 OSR 的回边阈值 |
| `Tier4InvocationThreshold` | 5000 | 调用数超过即触发 tier 4 编译 |
| `Tier4MinInvocationThreshold` | 600 | 与下一条配合的最小调用数 |
| `Tier4CompileThreshold` | 15000 | 调用数 + 回边数超过即触发 tier 4 |
| `Tier4BackEdgeThreshold` | 40000 | tier 4 OSR 的回边阈值 |

触发谓词（jdk25u `compilationPolicy.hpp` 注释原文，i=调用数、b=回边数、s=缩放系数）：

```text
i > TierXInvocationThreshold * s
  || (i > TierXMinInvocationThreshold * s && i + b > TierXCompileThreshold * s)
OSR：b > TierXBackEdgeThreshold * s
```

**阈值是动态的**：缩放系数 `s = queue_size_X / (TierXLoadFeedback * compiler_count_X) + 1`——编译队列越积压，阈值越高，让方法在解释器/C1 多跑一会儿，避免编译任务雪崩。另有 `CompileThresholdScaling`（默认 1.0）可整体缩放首次编译时机，分层与非分层都生效。

**边界与代价**：阈值调低 → 编译更早、预热更快，但 profile 不成熟、C2 优化质量差且编译任务多；调高 → 反之。生产上极少手调这些阈值，**需要快速预热时优先考虑 AOT cache（第 8 章）而不是拧阈值**。

**追问：怎么确认当前 JVM 的实际阈值？** `java -XX:+PrintFlagsFinal -version | grep -E 'Tier[34]|CompileThreshold'`，ergonomics 调整后的值以输出为准。

### 2.3 热度衰减：一个已经退场的机制

**结论**：老教材里的「热度衰减（counter decay）」——计数器随时间半衰，防止「曾经热、现在冷」的方法永远占据编译名额——**在 JDK 25 中已不存在**，且它从来只在非分层模式下生效。版本归属是高频扣分点：

| 版本 | 状态 | 依据 |
| --- | --- | --- |
| JDK 8/11 | 存在，但**仅非分层策略**（`NonTieredCompPolicy::do_safepoint_work`）在 safepoint 调用 `CounterDecay::decay()` 按半衰期衰减计数器 | jdk11u `src/hotspot/share/runtime/compilationPolicy.cpp` |
| JDK 17 | 随旧策略移除而**失效**（JDK-8251462 简化编译策略）；`UseCounterDecay` 成为无效果的空标志 | JDK-8320162 CSR 原文："The flag UseCounterDecay has no effect as of JDK-8251462" |
| JDK 22 | `UseCounterDecay` 被 obsolete、`CounterDecayMinIntervalLength` 被移除（JDK-8318480） | jdk22 起 globals.hpp 无此二标志 |
| JDK 24 | `CounterHalfLifeTime` 被移除（JDK-8340273） | jdk25u globals.hpp 已无任何 decay 标志（已核验） |

两个细节值得记住：`CounterHalfLifeTime`（默认 30 秒）与 `CounterDecayMinIntervalLength`（默认 500ms）在旧版本里是 **develop 标志**——product 构建根本不能改，「线上调 `-XX:CounterHalfLifeTime`」本身就是误传；分层编译时代，冷方法的淘汰靠的是 **nmethod flushing/去优化**与编译队列的动态阈值，而不是计数器衰减。

### 2.4 OSR：循环体执行中替换栈帧

**结论**：OSR（On-Stack Replacement，栈上替换）解决「方法只调用一次、但内部循环执行亿次」的场景——**不等方法返回，在循环执行过程中就把当前栈帧替换成编译版本**，从循环头继续跑机器码。

为什么需要它：`main` 方法或一个长循环方法，调用计数器永远到不了阈值；若只靠方法级编译，整个循环只能解释执行。回边计数器就是为这类「循环热、方法冷」的代码准备的。

机制（源码锚点）：

1. 解释器执行回边指令时计数，溢出后陷入 `InterpreterRuntime::frequency_counter_overflow`（`src/hotspot/share/interpreter/interpreterRuntime.cpp`）；
2. 编译策略判定后调用 `CompileBroker::compile_method(method, osr_bci, comp_level, ...)`（`src/hotspot/share/compiler/compileBroker.hpp`）——**`osr_bci` 就是循环头的字节码位置**，编译产物是一个「从 osr_bci 进入」的特殊 nmethod；
3. 编译完成后，解释器帧的局部变量/操作数栈被搬进 OSR 入口帧，从循环头继续执行编译代码。

```java
public class OsrDemo {
    public static void main(String[] args) {
        long sum = 0;
        for (int i = 0; i < 200_000_000; i++) { // 回边计数器触发 OSR
            sum += i;
        }
        System.out.println(sum);
    }
}
// java -XX:+PrintCompilation OsrDemo
// 输出中带 % 标记的记录即 OSR 编译，例如：
//   312  45  %  3  OsrDemo::main @ 12 (61 bytes)
//   320  46     4  OsrDemo::main (61 bytes)
//   325  45  %  3  OsrDemo::main @ 12 (61 bytes)  made not entrant
```

**边界与代价**：OSR 编译的入口在循环中间，编译器拿不到循环前的完整上下文，优化质量通常略低于普通编译；OSR 版本用完后会被普通编译版本取代（上面的 `made not entrant`）。

### 2.5 采样式热点探测：HotSpot 不用，但 profiling 工具用

HotSpot **不用**采样式热点探测（周期性抓所有线程栈、统计出现频率）——它需要额外线程与中断开销，且粒度粗。但 JFR 的 `jdk.ExecutionSample` 事件、async-profiler（`AsyncGetCallTrace` + perf_events）正是采样思路：**找「程序员视角的热点」用采样 profiler，找「JVM 视角的编译热点」用 `-XX:+PrintCompilation` / `jcmd Compiler.queue`**。工具链详见 [性能工具与排查](performance-tools-and-troubleshooting.md)。

---

## 3. 分层编译：五个执行级别

### 3.1 级别定义

**结论**：分层编译（Tiered Compilation，JDK 8 起默认开启）把执行分成 5 级，**用 C1 的「快」换启动速度，用 C2 的「激进」换峰值性能**，中间用 profiling 把两者接起来。

jdk25u `compilationPolicy.hpp` 头部注释的级别定义（已核验）：

| 级别 | 执行方式 | profiling | 定位 |
| --- | --- | --- | --- |
| 0 | 解释器 | MDO 可采集（`Tier0ProfilingStartPercentage` 控制起点） | 启动即跑，零编译成本 |
| 1 | C1 完整优化 | **无** | trivial 方法（getter 等）的终点，省去 profiling 开销 |
| 2 | C1 受限 profiling | 仅调用/回边计数器 | C2 队列积压时的「快车道」，比 level 3 快约 30%（源码注释原话） |
| 3 | C1 完整 profiling | 分支跳转、类型反馈等全部 MDO 信息 | 给 C2 喂数据的主力 |
| 4 | C2 激进优化 | 使用 profile，不再采集 | 峰值性能 |

### 3.2 为什么需要 3 级给 4 级喂数据

C2 的招牌优化几乎全是**投机优化**：按「这个调用点只见过一种类型」去虚化内联、按「这个分支从没走过」剪掉冷路径、按「这里从没出现过 null」省掉判空。这些假设的依据就是 level 0/3 采集的 **branch profile 与 type profile**。没有 profile，C2 只能保守编译，优化质量大打折扣——这也是 `-Xcomp` 不推荐的原因（1.2）。

**一句话**：level 3 不是「低配版 C2」，而是**侦察兵**——它跑得比 C2 快得多，边跑边记录「真实世界长什么样」，C2 拿着情报做激进优化。

### 3.3 转移路径与动态阈值

```mermaid
stateDiagram-v2
    [*] --> L0: 方法首次执行
    L0: level 0 解释器（MDO profiling）
    L1: level 1 C1 完整优化（无 profiling）
    L2: level 2 C1 受限 profiling（仅计数器）
    L3: level 3 C1 完整 profiling（分支/类型）
    L4: level 4 C2 激进优化
    L0 --> L3: 常规路径（C2 队列空闲）
    L0 --> L2: C2 队列积压（Tier3DelayOn/Off 滞回切换）
    L2 --> L3: C2 队列恢复
    L3 --> L4: profile 成熟
    L3 --> L1: trivial 方法直接以 level 1 为终点
    L4 --> L0: 去优化 uncommon trap 回退解释执行
```

图注：`L4 → L0` 不是流程终止，而是**去优化**——level 4 代码的投机假设失效时，退回解释器重新采集 profile，再经 level 2/3 升回 level 4（机制见第 6 章）。本图只画主路径，0→4 直编、OSR 编译等旁路略去。

要点（均出自 jdk25u `compilationPolicy.hpp` 注释与实现）：

- 0→2 还是 0→3 由 **C2 队列长度**决定，`Tier3DelayOn`/`Tier3DelayOff` 做滞回控制，避免在两条路径间抖动；
- C1 队列长度用于**动态调整阈值**（2.2 的缩放系数 s）；
- trivial 方法（如单行 getter）可能跳过 level 4，以 level 1 为终点——C2 编译它们得不偿失；
- `TieredStopAtLevel`（默认 4）可截断分层：`=1` 即「纯 C1」模式，启动快、峰值低，适合短命进程与诊断；
- 编译队列是**优先级队列**，按方法的「事件速率」（单位时间调用+回边数）排序，越热越先编译（`CompilationPolicy::select_task`）。

### 3.4 编译线程与编译队列

**结论**：编译是**异步**的——应用线程把编译任务丢进队列就继续跑旧代码，编译线程（compiler thread）在后台完成后原子替换入口。默认 `BackgroundCompilation` 开启，应用线程不阻塞等编译。

- `CompileBroker`（`src/hotspot/share/compiler/compileBroker.cpp`）维护 **C1、C2 两条独立队列**与对应编译线程池；
- 线程数由 `-XX:CICompilerCount` 控制，默认值经 ergonomics 按 CPU 数调整（`CICompilerCountPerCPU`），分层下 C1/C2 各至少 1 个线程；具体默认值随平台变化，用 `-XX:+PrintFlagsFinal` 查看；
- `UseDynamicNumberOfCompilerThreads`（默认开启）会在队列空闲时**缩减**编译线程，省 CPU（jdk25u `compileBroker.cpp` 中按队列深度动态调整 c1/c2 线程数）；
- 编译线程与 GC 线程、应用线程抢 CPU：**编译风暴期 CPU 偏高是正常现象**，容器 CPU limit 很紧时会放大预热期长尾（见 9.3）。

### 3.5 策略类的版本归属（高频误传点）

很多教材与博客引用的策略类名早已过时，面试报类名前先对版本：

| 版本 | 策略实现 | 位置 |
| --- | --- | --- |
| JDK 8 | `AdvancedThresholdPolicy`（分层）+ `SimpleThresholdPolicy`（非分层） | `hotspot/src/share/vm/runtime/`（jdk8u 已核验存在） |
| JDK 11 | `TieredThresholdPolicy` | `src/hotspot/share/runtime/tieredThresholdPolicy.hpp`（jdk11u 已核验存在） |
| JDK 17+ | **统一为 `CompilationPolicy`**（JDK-8251462 "Simplify compilation policy" 移除旧策略类层次），新增 `CompilationMode`（default / quick-only / high-only）模拟旧开关 | `src/hotspot/share/compiler/compilationPolicy.cpp/hpp`（jdk17u、jdk25u 均已核验） |

**在 jdk25u 中不存在 `TieredThresholdPolicy`、`SimpleThresholdPolicy`、`AdvancedThresholdPolicy` 这些类**（compiler 目录已核验无此文件）；分层逻辑全部在 `CompilationPolicy::event` / `::method_invocation_event` / `::method_back_branch_event` / `::select_task` 中。JDK 25 还新增了 `trained_transition*` 系列方法与 `MethodTrainingData`——这是 JEP 515 AOT 方法 profiling 的落地（第 8 章）。

---

## 4. C1、C2 与 Graal：编译器家族

### 4.1 C1 vs C2

| 维度 | C1（Client Compiler） | C2（Server Compiler） |
| --- | --- | --- |
| 定位 | 编译快、优化保守 | 编译慢、优化激进 |
| 典型优化 | 有限内联、常量折叠、死代码消除、线性扫描寄存器分配 | 深度内联、逃逸分析/标量替换、锁消除/粗化、循环展开与向量化、基于 profile 的投机优化 |
| 编译耗时 | 短（适合启动期大量方法） | 长（只给真正的热点） |
| 分层角色 | level 1/2/3 | level 4 |
| 单独使用 | `-XX:TieredStopAtLevel=1` 或 `CompilationMode=quick-only` | `CompilationMode=high-only`（模拟旧 `-XX:-TieredCompilation`） |

两者不是「新旧替代」关系，而是**分工**：C1 负责「尽快让代码脱离解释器」，C2 负责「把最热的代码榨干」。

### 4.2 Graal 的进与退

| 时间 | 事件 | 依据 |
| --- | --- | --- |
| JDK 9 | JEP 243 引入 JVMCI（Java-Level JVM Compiler Interface），允许用 Java 写 JIT 编译器 | JEP 410 背景章节引用 |
| JDK 10 | JEP 317 引入**实验性** Graal JIT（`-XX:+UnlockExperimentalVMOptions -XX:+UseJVMCICompiler`） | JEP 410 背景章节 |
| JDK 17 | **JEP 410 移除**实验性 AOT（jaotc）与 Graal JIT：删除 `jdk.aot`、`jdk.internal.vm.compiler`、`jdk.internal.vm.compiler.management` 三个模块；**JVMCI 本身保留** | JEP 410（已核验原文） |
| JDK 17+ | Graal 在 **GraalVM** 独立演进（GraalVM for JDK 17/21/25…），不再是 OpenJDK 内置组件 | JEP 410："Developers who wish to use the Graal compiler … can use GraalVM" |

移除原因（JEP 410 原文）："This compiler has seen little use since its introduction and the effort required to maintain it is significant."——使用少、维护成本高，且 Oracle 的 JDK 16 构建已不含该特性而无人抱怨。

### 4.3 JDK 25 中 JVMCI 的现状

jdk25u `src/hotspot/share/jvmci/jvmci_globals.hpp`（已核验）：`EnableJVMCI`、`UseJVMCICompiler`、`JVMCIThreads` 仍是 **EXPERIMENTAL** 标志。也就是说**接口还在、编译器本体不在**：标准 OpenJDK 构建不带 Graal 编译器，单独打开 `UseJVMCICompiler` 没有可用的 JVMCI 编译器实现；要用 Graal 做 JIT，需要 GraalVM 发行版或自行构建的外部 JVMCI 编译器。

**追问：Graal 相比 C2 强在哪？** 部分逃逸分析（partial escape analysis，比 C2 的逃逸分析更细）、更激进的内联与投机优化，且用 Java 编写易于扩展；代价是编译更慢、内存更高。它是 GraalVM native image 的编译引擎——生态选型见 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)，本篇不展开。

---

## 5. 关键优化手段

### 5.1 方法内联：优化之母

**结论**：内联（inlining）把被调用方法的字节码「摊开」到调用处，消除调用开销；更重要的是**为后续优化打开视野**——逃逸分析、常量传播、死代码消除都依赖「看见完整逻辑」，所以内联被称为「优化之母」。

优化前 → 优化后：

```java
static int square(int x) { return x * x; }

static int sumOfSquares(int[] a) {
    int s = 0;
    for (int v : a) s += square(v);   // 内联后等价于 s += v * v;
    return s;                          // 调用开销消失，循环体可进一步向量化
}
```

内联预算（jdk25u 已核验默认值）：

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `-XX:MaxInlineSize` | 35 字节码 | 冷方法的内联上限（`c2_globals.hpp`） |
| `-XX:FreqInlineSize` | 325 字节码（x86） | **热方法**的内联上限（`cpu/x86/c2_globals_x86.hpp`）——热方法值得更大的代码膨胀预算 |
| `-XX:MaxInlineLevel` | 15 | 内联嵌套深度上限 |
| `-XX:InlineSmallCode` | 1000（x86） | 已编译方法只有机器码小于该值才内联 |

**虚方法内联**需要额外条件：`invokevirtual`/`invokeinterface` 的目标运行时才确定，C2 靠两条路去虚化——

1. **类型 profile**：调用点只见过 1 种（monomorphic）或 2 种（bimorphic）接收者类型 → 内联 + 类型守卫（guard），守卫失败走 uncommon trap（第 6 章）；
2. **CHA（类层次分析）**：当前已加载类中该接口/抽象方法只有一个实现 → 直接当静态调用内联，并登记依赖（6.1）。

**边界与代价**：内联导致代码膨胀（code bloat）——编译时间变长、Code Cache 占用变大、指令缓存命中率下降，所以有大小/深度预算；**方法太大（超过 FreqInlineSize）是热点代码不被内联的常见原因**，拆小热点方法是少数「对 JIT 友好的重构」。观察：`-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining`（`PrintInlining` 是 diagnostic 标志，jdk25u `compiler_globals.hpp` 已核验）。

### 5.2 逃逸分析与标量替换

**结论**：逃逸分析（Escape Analysis, EA）判断对象的作用域是否「逃出」方法/线程；对未逃逸对象，**HotSpot 实际做的是标量替换（scalar replacement），而不是把对象完整搬到栈上**——「逃逸分析 = 栈上分配」是流传最广的误传。

逃逸的两种程度：

| 级别 | 定义 | 例子 |
| --- | --- | --- |
| 方法逃逸 | 对象被方法外部访问 | 作为返回值、赋给静态字段/堆上对象的字段、传给未内联的方法 |
| 线程逃逸 | 对象被其他线程访问 | 赋给共享变量、发布到并发容器 |

机制（源码锚点，均已核验）：

- C2 在理想图上构建**连接图（ConnectionGraph）**做指针/逃逸分析：`src/hotspot/share/opto/escape.cpp/hpp`；
- 对调用目标做字节码级逃逸分析的是 **`BCEscapeAnalyzer`**（jdk25u 位于 `src/hotspot/share/ci/bcEscapeAnalyzer.hpp`，经 `ciMethod::get_bcea()` 按需构建，`src/hotspot/share/ci/ciMethod.cpp`）；
- 判定不逃逸后，`PhaseMacroExpand::eliminate_allocate_node`（`src/hotspot/share/opto/macro.cpp`）**把对象拆散成若干局部标量**（字段各自变成寄存器/栈上的独立变量），分配指令直接删除——对象从头到尾不存在，自然谈不上「在栈上分配一个对象」。

```java
public class EscapeDemo {
    static final class Point {
        double x, y;
        Point(double x, double y) { this.x = x; this.y = y; }
    }
    static double distance(double x1, double y1, double x2, double y2) {
        Point p1 = new Point(x1, y1);   // 未逃逸：标量替换后两次 new 消失
        Point p2 = new Point(x2, y2);   // 字段拆成 4 个标量，很可能全在寄存器
        double dx = p1.x - p2.x, dy = p1.y - p2.y;
        return Math.sqrt(dx * dx + dy * dy);
    }
}
```

开关：`-XX:+DoEscapeAnalysis`（默认 true）、`-XX:+EliminateAllocations`（默认 true，标量替换）、`-XX:+EliminateLocks`（见 5.3）——**都是 C2 优化，C1 不做逃逸分析**（jdk25u `c2_globals.hpp` 已核验）。

**边界与代价**：

- EA 是**过程内分析为主**：跨方法的逃逸判断依赖内联把调用摊开——方法没被内联，传进去的对象通常只能保守判为逃逸；
- 分析本身有编译期成本，对象图复杂时 C2 会放弃；
- 验证收益用 JMH 的 `-prof gc` 看分配速率（alloc.rate）是否下降，而不是猜「对象上栈了」。对象布局与分配路径见 [内存区域与对象布局](memory-areas-and-object-layout.md)。

**追问：为什么 HotSpot 不做完整的栈上分配？** 标量替换更彻底——对象直接消失，连栈空间都省了，还顺带使字段可寄存器化、锁可消除；完整栈上分配需要处理对象头、GC 扫描栈上对象等复杂问题，收益反而不如标量替换。

### 5.3 锁消除与锁粗化

**结论**：C2 对同步做两类优化——**锁消除**（escape analysis 证明锁对象不逃逸 → 直接删掉 monitorenter/monitorexit）与**锁粗化**（相邻的同一对象加锁/解锁合并成一次，减少反复切换）。开关 `-XX:+EliminateLocks`、`-XX:+EliminateNestedLocks`（默认均 true，jdk25u `c2_globals.hpp` 已核验，注释原文分别是 "Coarsen locks when possible" 与 "Eliminate nested locks of the same object when possible"）。

```java
// 锁消除的典型例子：StringBuffer 是同步的，但 sb 不逃逸
static String concat(String a, String b) {
    StringBuffer sb = new StringBuffer(); // 局部对象，无其他线程可见
    sb.append(a); sb.append(b);           // 每次 append 的 synchronized 被 C2 消除
    return sb.toString();
}
```

锁消除/粗化与 synchronized 的 monitor 机制、锁升级是同一枚硬币的两面，**完整展开见 [synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)**，本篇只强调 JIT 视角：它们都是 C2 优化，解释执行与 C1 代码里锁原样存在。

### 5.4 公共子表达式消除

**结论**：相同表达式已计算过且操作数未变，直接复用结果。

```java
// 优化前
int d = (a * b) * c + (a * b);
// 优化后（C2 理想图上天然共享节点）
int t = a * b;
int d = t * c + t;
```

C2 的理想图（Ideal Graph）以值为节点，公共子表达式在图构建阶段就自然合并，不需要单独的「消除 pass」——这是 IR 设计的红利。

### 5.5 范围检查消除

**结论**：数组访问的边界检查（`i >= 0 && i < a.length`）在能证明恒成立时被消除，循环内尤其重要。

```java
static int sum(int[] a) {
    int s = 0;
    for (int i = 0; i < a.length; i++) { // 归纳变量 i 的范围可证明 ⊂ [0, a.length)
        s += a[i];                        // 每次迭代的边界检查被消除
    }
    return s;
}
```

C2 的循环优化（loop predication / range check elimination）把检查提出循环或直接删除；配合隐式空指针检查（x86 `ImplicitNullChecks=true`，用 SIGSEGV 信号处理代替显式 cmp），热点循环里的「安全开销」几乎归零。**边界**：这些优化依赖可证明的范围关系，写法上「用增强 for、避免在循环内修改索引/数组引用」对 JIT 更友好。

### 5.6 Intrinsics：标准库方法的手写机器码

**结论**：对少数关键方法，JIT **不走字节码编译，而是直接替换为手写的高效 IR/机器码**——这些方法叫 intrinsics。清单定义在 `src/hotspot/share/classfile/vmIntrinsics.hpp`，C2 侧替换逻辑在 `LibraryCallKit`（`src/hotspot/share/opto/library_call.cpp`）。

| 方法 | intrinsic ID（vmIntrinsics.hpp，已核验） | 替换为 |
| --- | --- | --- |
| `Object#hashCode` | `_hashCode` | 直接读对象头 mark word 中的 identity hash（`inline_native_hashcode`） |
| `Math#sqrt` | `_dsqrt` | 单条硬件平方根指令（sqrtsd） |
| `System#arraycopy` | `_arraycopy` | 手写汇编级批量拷贝（`inline_arraycopy`，含屏障与类型检查特化） |
| `Unsafe`/VarHandle 的 get/put/CAS | `_getReference` 等一族 | 直接内存访问/lock 前缀指令（`inline_unsafe_access` 等） |

**边界与代价**：intrinsic 是「按方法签名精确匹配」的白名单，**自己写的同名逻辑不会享受**；包装一层（如自定义工具类调 `Math.sqrt`）通常仍可经内联后命中，但虚调用链太深会失效。判断某方法是否 intrinsic，查 `vmIntrinsics.hpp` 而不是背博客清单（例如 `String#hashCode` 本身并不在 intrinsic 清单里——清单里是 `Object#hashCode`、`System#identityHashCode` 与 `ArraysSupport#vectorizedHashCode`，已核验；这是常见误传）。

---

## 6. 激进优化与去优化

### 6.1 CHA：基于「当前只有一个实现」的假设

**结论**：CHA（Class Hierarchy Analysis）让 C2 在「接口/抽象方法当前只有一个实现类」时直接去虚化内联；**新类加载可能推翻假设**，HotSpot 用依赖登记 + 去优化保证正确性。

机制：

1. 编译时 C2 通过 `Dependencies::assert_unique_implementor`（`src/hotspot/share/code/dependencies.cpp`，已核验）登记「ctxk 的唯一实现是 uniqk」这条依赖；
2. 运行期加载了新实现类 → 类加载链路检查依赖，发现失效 → 把相关 nmethod 标记为 **not entrant**（不再进入），正在执行的代码在下一个安全检查点去优化；
3. 回退解释器后重新收集 profile，再编译时调用点已是多态，改用类型守卫或 vtable/itable 调用。

```java
interface Shape { double area(); }
final class Circle implements Shape {
    public double area() { return Math.PI * r * r; }
    // 预热期只有 Circle：C2 按 CHA 把 area() 当静态调用内联
}
// 运行期某插件加载了 Square implements Shape 并传入调用点
// → 依赖失效 → 去优化 → 重新编译为多态调用
```

类加载与链接的时机细节见 [类加载与链接](class-loading-and-linking.md)。

### 6.2 类型 profile 的投机优化

除 CHA 外，C2 还按 profile 做一族投机假设，每个假设对应一种去优化原因（jdk25u `src/hotspot/share/runtime/deoptimization.hpp` 的 `DeoptReason` 枚举，已核验）：

| 原因 | 假设 | 失效场景 |
| --- | --- | --- |
| `Reason_class_check` | 接收者/对象类型恒为 profile 所见类型 | 出现了新类型 |
| `Reason_unstable_if` | 某分支从未走过（预测恒 false） | 冷分支第一次被走到 |
| `Reason_null_check` | 此处不会出现 null/零除数 | 真的来了 null |
| `Reason_unloaded` | 引用的类/常量池项已解析 | 遇到未加载的类 |
| `Reason_profile_predicate` | 循环外提的 profile 谓词成立 | 谓词失败 |

**这就是「激进」的含义**：先按最乐观的情况生成机器码，把检查换成「失败就跳去优化」的 uncommon trap，而不是每次都保守检查。

### 6.3 uncommon trap 与栈帧重建

**结论**：去优化（deoptimization）= **把编译代码的栈帧还原成解释器栈帧，从触发点的字节码继续解释执行**。它不是异常，不是错误，而是激进优化的正常兜底。

```mermaid
sequenceDiagram
    participant N as C2 编译代码（nmethod）
    participant D as Deoptimization::uncommon_trap
    participant V as vframeArray
    participant I as 解释器
    participant C as CompileBroker
    N->>N: 投机假设失败（新类型/冷分支/null）
    N->>D: uncommon trap（reason + bci）
    D->>V: 把编译帧打包成 vframeArray（含内联展开的多层帧）
    V->>I: 解包重建解释器帧，从 bci 继续执行
    I->>I: 重新收集 profile（reprofile）
    I->>C: 热度再达标 → 带新 profile 重新编译
```

源码锚点：`Deoptimization::uncommon_trap`（`src/hotspot/share/runtime/deoptimization.cpp/hpp`）、`vframeArray`（`src/hotspot/share/runtime/vframeArray.cpp`）。注意内联会把多个 Java 方法摊进一个物理帧，去优化时要按 ScopeDesc 元数据**还原出逻辑上的多层调用栈**——这是 vframeArray 的核心工作。

### 6.4 去优化风暴与性能悬崖

**边界与代价**：单次去优化成本可控（微秒~毫秒级），但**反复「编译 → 假设失效 → 去优化 → 重编译」形成去优化风暴**时，热点代码长期跑在解释器里，RT 出现断崖。典型诱因：

- 预热流量与生产流量**类型分布不同**（预热只打了单一实现，上线后多态调用点爆炸）；
- 预热期没走到的异常/降级分支，高峰期集中触发（`unstable_if`）；
- 反射/动态代理/脚本引擎持续生成新类，反复击穿 CHA 依赖。

**实践**：预热要「像生产」（真实流量比例、真实参数分布）；对已知多态的调用点不要指望单态内联；排查时先看去优化日志（6.5），再看编译队列是否积压。

### 6.5 观察去优化

| 手段 | 命令 | 说明 |
| --- | --- | --- |
| 传统标志 | `-XX:+UnlockDiagnosticVMOptions -XX:+TraceDeoptimization` | jdk25u 中是 **diagnostic** 标志（`runtime/globals.hpp` 已核验），必须先解锁 |
| 统一日志 | `-Xlog:deoptimization=debug` | jdk25u `logging/logTag.hpp` 含 `deoptimization` 标签（已核验） |
| 编译侧印证 | `-XX:+PrintCompilation` | `made not entrant` / `made zombie` 记录与去优化对应 |

日志会给出 reason、bci、方法名——`unstable_if` 集中在某方法，基本可以锁定「预热没覆盖的分支」。

---

## 7. Code Cache：JIT 产物的仓库

### 7.1 存什么与默认大小

**结论**：Code Cache 是**堆外**的一块本地内存，存放 JIT 产物（nmethod）、解释器、stub、适配器等；它满了不是 OOM，而是**停止编译、退回解释执行**——一种更隐蔽的性能断崖。

默认大小（jdk25u 已核验的推导链）：x86 平台 pd 默认 `ReservedCodeCacheSize=48M`（`cpu/x86/c2_globals_x86.hpp`）；分层编译开启时 ergonomics 将其 **×5**（上限 `CODE_CACHE_DEFAULT_LIMIT`）→ **240M**（`CompilerConfig::set_compilation_policy_flags`，`src/hotspot/share/compiler/compilerDefinitions.cpp`）。这就是「默认 240M 量级」的出处；非分层或 C1-only 时小得多。

### 7.2 分段 Code Cache（JEP 197，JDK 9）

分层编译让编译产物数量膨胀 2~4 倍，且「带 profiling 的短命代码」与「fully optimized 的长命代码」混在一起会拖慢扫描、加剧碎片。JEP 197 把 Code Cache 分成三段：

| 段 | 内容 | 生命周期 |
| --- | --- | --- |
| non-nmethods | 解释器、stub、编译器缓冲等 JVM 内部代码 | 永久 |
| profiled nmethods | C1 带 profiling 的代码（level 2/3） | 短命，很快被 level 4 取代 |
| non-profiled nmethods | C2 代码与 level 1 代码 | 长命 |

大小规则（JEP 197 原文）：non-nmethods 段固定 3MB 基础 + 随编译线程数调整的缓冲，**剩余空间由 profiled 与 non-profiled 两段平分**。开关 `-XX:SegmentedCodeCache`：jdk25u 中标志默认 false，但 ergonomics 在「分层 && ReservedCodeCacheSize ≥ 240M && 足够页数」时自动置 true（`compilerDefinitions.cpp` 已核验）——所以默认配置下实际是分段的。相关参数：`NonNMethodCodeHeapSize` / `ProfiledCodeHeapSize` / `NonProfiledCodeHeapSize`。

### 7.3 满了会怎样

jdk25u `src/hotspot/share/code/codeCache.cpp` 的告警原文（已核验）：

```text
CodeCache is full. Compiler has been disabled.
Try increasing the code cache size using -XX:ReservedCodeCacheSize=
```

后果链：**编译禁用 → 新热点只能解释执行 → 吞吐断崖、RT 飙升**，且应用不报任何错误，极易被误判为「业务代码变慢」。缓解机制：

- `-XX:+UseCodeCacheFlushing`（默认 true，已核验）：空间紧张时**冲刷冷 nmethod**（先 made not entrant，再回收），腾出空间后恢复编译；
- 分段模式下某段满了会尝试**借用其他段**（jdk25u `codeCache.cpp` 的 fallback：NonNMethod → MethodNonProfiled → MethodProfiled）；
- `IncreaseFirstTierCompileThresholdAt`（默认 50）：Code Cache 用到 50% 时提高 C1 编译阈值，少编译「不那么热」的方法（`compiler_globals.hpp` 已核验）。

### 7.4 观察与调优

```bash
jcmd <pid> Compiler.codecache   # 各段大小/已用/最大可用，含 full 标记
jcmd <pid> Compiler.queue       # 编译队列积压（配合 9.3 长尾排查）
jcmd <pid> Compiler.codelist    # 已编译方法清单
```

（jcmd 诊断命令的完整用法见 [性能工具与排查](performance-tools-and-troubleshooting.md)。）

**实践**：大型应用（类多、动态代理多、Graal/脚本引擎生成类多）建议 `-XX:ReservedCodeCacheSize=512m` 起步并监控 used 趋势；**Code Cache 使用率应纳入常规监控**，它是少数「满了不报错只变慢」的 JVM 资源。

---

## 8. AOT 与 Project Leyden

### 8.1 jaotc：第一代 AOT 为什么失败

JDK 9 的 JEP 295 引入 `jaotc`（基于 Graal 的提前编译工具），JDK 17 被 JEP 410 移除。失败原因（结合 JEP 410 与 JEP 483 的反思）：

- **动态类加载是 Java 的常态**：反射、动态代理、自定义类加载器让「编译期确定全部代码」的假设不成立，jaotc 产物需要复杂的类匹配与回退逻辑；
- **配置复杂、收益不稳**：要手工指定编译哪些类/方法，训练与运行环境稍有差异就失效；
- **使用少、维护成本高**（JEP 410 原文："little use … effort required to maintain is significant"）。

教训：**AOT 不能以牺牲 Java 的动态性为代价**——这正是 Leyden 与 GraalVM native image 的分野。

### 8.2 Leyden 的三类能力

Project Leyden 的目标是「在保留 Java 动态性的前提下，把启动/预热成本前移」。按能力分为三类（均对照 JEP 页面核验），其中前两类在 JDK 25 基线内已可用，第三类仍在未来版本：

| 分组 | JEP | 版本 | 内容 | 缓存里存什么 |
| --- | --- | --- | --- | --- |
| **JDK 24/25 已可用** | JEP 483 | JDK 24 | AOT 类加载与链接 | 已加载+已链接的类（CDS 的进化） |
| **JDK 24/25 已可用** | JEP 514 | JDK 25 | AOT 命令行 ergonomics | （不改内容，简化工作流） |
| **JDK 24/25 已可用** | JEP 515 | JDK 25 | AOT 方法 profiling | 方法执行 profile（**不是机器码**） |
| **目标 JDK 28（不在 JDK 25 基线内）** | JEP 544 | 目标 JDK 28（JEP 页面状态 Completed） | AOT 代码编译 | 训练运行产出的优化机器码，生产运行可回退 JIT |

**基线口径**：以 JDK 25 为基线时，AOT cache 只含「类」（已加载+链接）与「方法 profile」两类内容，**不含 AOT 机器码缓存**——后者是 JEP 544 的能力，目标 JDK 28，本文其余命令与收益均不依赖它。

JEP 515 的关键设计（原文要点）：缓存 profile 让 JIT **启动即有数据可用**，「JIT runs earlier and with more accuracy」；**缓存 profile 不阻止生产运行继续采集 live profile**——行为变了照样去优化重编译。官方示例 HelloStreamWarmup：90ms → 73ms（快 19%），代价仅约 250KB 缓存。jdk25u `compilationPolicy.hpp` 中的 `trained_transition*` / `MethodTrainingData` / `replay_training_at_init` 就是它的实现。

### 8.3 训练运行 → 生产运行工作流

JDK 25 推荐的一步式（JEP 514，命令已核验）：

```bash
# 训练运行：跑一遍应用（或冒烟测试），退出时自动生成 AOT cache
java -XX:AOTCacheOutput=app.aot -cp app.jar com.example.App

# 生产运行：带上 cache，类即时可用、JIT 提前开工
java -XX:AOTCache=app.aot -cp app.jar com.example.App
```

两步式（JEP 483 原始工作流，仍保留，适合「小机器训练、大机器造缓存」）：

```bash
java -XX:AOTMode=record -XX:AOTConfiguration=app.aotconf -cp app.jar com.example.App
java -XX:AOTMode=create -XX:AOTConfiguration=app.aotconf -XX:AOTCache=app.aot
java -XX:AOTCache=app.aot -cp app.jar com.example.App
```

```mermaid
flowchart LR
    A["训练运行<br/>-XX:AOTCacheOutput=app.aot"] --> B["AOT cache<br/>已加载+链接的类<br/>+ 方法 profile（JEP 515）"]
    B --> C["生产运行<br/>-XX:AOTCache=app.aot"]
    C --> D["JIT 照常工作<br/>凭缓存 profile 提前编译<br/>行为变化时去优化兜底"]
```

**边界与代价**（JEP 483/514 原文要点）：

- 一致性约束：训练与生产须**同 JDK 版本、同架构/OS**；classpath 只支持 JAR（不支持目录）；只覆盖内置类加载器加载的类，**自定义类加载器、字节码改写 agent 不在缓存范围**（这些类回退正常加载）；
- 一步式的缓存创建**子调用（sub-invocation，JEP 514 术语；实现上是独立 JVM 进程）**会**再占一份同等大小的堆**（`-Xms4g -Xmx4g` 需要约 8GB 环境），资源紧张用两步式；`JDK_AOT_VM_OPTIONS` 环境变量可单独给这次子调用传参；
- cache 不可用时默认**告警并继续**（`-XX:AOTMode=auto`）；`-XX:AOTMode=on` 严格校验失败即退出（JDK 27 起改名 `-XX:AOTMode=required`，JEP 483 页面更新注记）；
- 训练运行要「像生产」：官方建议用 mock 掉 IO/DB 的 `AppTrainer` 主类或冒烟测试，用 `-verbose:class` / JFR `jdk.ClassLoad` 检查覆盖率。

收益量级（JEP 483 实测）：Spring PetClinic（约 2.1 万类）启动 4.486s → 2.604s，**快 42%**，缓存 130MB。

### 8.4 与 CDS/AppCDS 的关系

AOT cache 是 **CDS（Class-Data Sharing）的自然进化**（JEP 483 原文）：CDS 把「读取+解析类文件」前移并跨进程共享内存映射；AOT cache 在此之上再做「加载+链接」前移，JDK 25 还加入 profile。`-XX:AOT*` 选项在当前实现里大多是既有 CDS 选项（`-Xshare`、`-XX:SharedArchiveFile` 等）的宏封装。面试表述：**AppCDS 解决「类元数据共享与解析成本」，Leyden AOT cache 进一步解决「加载链接成本 + JIT 预热成本」**。

### 8.5 与 GraalVM native image 的路线差异

| 维度 | Leyden AOT cache（JDK 24/25） | GraalVM native image |
| --- | --- | --- |
| 世界假设 | **开放世界**：动态类加载、反射照常，缓存只是加速 | **封闭世界**：构建期确定全部可达代码，反射/动态代理需配置 |
| 产物 | 数据缓存（类+profile，JDK 28 起含机器码），仍需 JVM | 独立可执行文件，无需 JVM |
| 峰值性能 | JIT 仍在，峰值不打折 | 无 JIT，峰值依赖构建期优化（PGO 可补） |
| 改造成本 | 零代码改动，加一条命令 | 框架需 AOT 适配（Spring Boot 3+ 等），构建慢 |
| 适用 | 常规服务启动/预热加速 | 极致冷启动与内存（Serverless、CLI） |

**JIT 视角的结论**：Leyden 不是「AOT 取代 JIT」，而是「AOT 给 JIT 喂数据、JIT 给 AOT 兜底」——JEP 515 原文："A partial AOT solution, where reasonable AOT code is gradually replaced by better-optimized JIT code, seems likely to be the best solution in the end." 生态选型（native image、CRaC、各框架支持）见 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)。

---

## 9. 边界与实践：预热、观测与选型

### 9.1 JIT 预热与基准测试

**结论**：测 Java 性能**必须预热**，否则测到的是解释器/C1 的性能，且结果不可复现。JMH 的 `@Warmup` 就是为此设计：

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5, time = 1)      // 让分层编译爬到 level 4、profile 稳定
@Measurement(iterations = 5, time = 1) // 预热后的数据才计入结果
@Fork(1)
public class SumBenchmark {
    @Benchmark
    public int sum(int[] a) { /* ... */ }
}
```

不预热的典型错误结论：「Java 比 C++ 慢 10 倍」（测的是解释器）、「某次重构提速 30%」（其实是编译时机波动）。**压测同理**：发布后先小流量预热再放量，把「预热期长尾」与「真实性能问题」分开。

### 9.2 观察编译

| 手段 | 命令 | 说明 |
| --- | --- | --- |
| 传统标志 | `-XX:+PrintCompilation` | product 标志（默认 false），输出每次编译/失效记录 |
| 统一日志 | `-Xlog:jit+compilation=debug` | jdk25u `logTag.hpp` 含 `jit`、`compilation` 标签（已核验） |
| 内联决策 | `-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining` | diagnostic 标志 |
| 队列/缓存 | `jcmd <pid> Compiler.queue` / `Compiler.codecache` | 见 7.4 |

`PrintCompilation` 输出解读：

```text
timestamp compile_id 属性 级别 方法名 (字节码大小)
  1234   567   %   3   com.example.Hot::loop @ 12 (85 bytes)   ← % = OSR，@ 后是循环头 bci
  1250   568       4   com.example.Hot::loop (85 bytes)        ← level 4 = C2
  1260   567   %   3   com.example.Hot::loop @ 12 (85 bytes)   made not entrant ← 被取代
```

属性速记：`%` OSR、`s` synchronized 方法、`!` 含异常处理器、`n` native 包装。

### 9.3 长尾 RT 与编译子系统

发布/扩容后 P99 偏高，编译侧的常见原因与对策：

| 原因 | 现象 | 对策 |
| --- | --- | --- |
| 预热不足 | 前几分钟大量 level 3 编译记录 | 小流量预热、AOT cache（JEP 515 让 JIT 提前开工） |
| C2 队列积压 | `Compiler.queue` 持续非空，热点迟迟不到 level 4 | 容器 CPU limit 别太紧；必要时调 `CICompilerCount` |
| 去优化风暴 | `TraceDeoptimization` 刷屏、`made not entrant` 频繁 | 预热流量贴近生产（6.4） |
| Code Cache 满 | "CodeCache is full" 告警 | 调大 `ReservedCodeCacheSize`（7.4） |

### 9.4 什么场景不该依赖 JIT

| 场景 | 问题 | 替代 |
| --- | --- | --- |
| 短命 CLI / 脚本 | 进程退出时还没预热完，JIT 纯亏 | CDS/AOT cache；极致场景 native image |
| Serverless 冷启动 | 每次冷启动都重付预热成本 | Leyden AOT cache、native image、CRaC（见演进篇） |
| 极小内存容器 | 编译线程 + Code Cache 是固定开销 | `TieredStopAtLevel=1`（纯 C1）或 `-Xint` 评估；native image |
| 需要确定性延迟的基准 | JIT 引入不可复现波动 | JMH 预热 + 固定 fork；诊断时 `-Xint` 对照 |

---

## 10. 高频追问集

**Q1：为什么分层编译，而不是直接上 C2？**
期望答案：C2 编译慢且依赖 profile——启动期成百上千个方法都等 C2，启动时间不可接受，且没有 profile 的 C2 只能保守编译。分层用 C1 快速脱离解释器（level 1/2/3），level 3 边跑边采集分支/类型 profile，C2 拿成熟 profile 做激进优化；C2 队列积压时还有 0→2 快车道与动态阈值兜底。本质是「编译速度 × 优化质量 × 启动时间」的三方权衡。

**Q2：逃逸分析为什么不能把所有对象放栈上？**
期望答案：先纠正前提——HotSpot 做的是**标量替换**而非完整栈上分配，未逃逸对象被拆成标量后直接消失（`PhaseMacroExpand::eliminate_allocate_node`）。其次只有 C2 做 EA，且是过程内分析为主、依赖内联打开视野；对象一旦返回、赋给堆字段、传给未内联方法就判逃逸；复杂对象图分析成本高会放弃。所以「所有对象上栈」既不符合实现，也不符合分析的保守性原则。

**Q3：内联为什么受大小限制？**
期望答案：内联的收益是消除调用开销+打开优化视野，代价是代码膨胀——编译时间、Code Cache 占用、指令缓存压力都随膨胀上升。所以冷方法上限 35 字节码（MaxInlineSize）、热方法 325（FreqInlineSize，x86）、嵌套深度 15（MaxInlineLevel）；热方法预算大是因为收益确定。推论：拆小热点方法是对 JIT 友好的重构。

**Q4：去优化什么时候发生？**
期望答案：投机假设失效时——CHA 唯一实现被新加载类打破（依赖失效，nmethod made not entrant）、类型 profile 外的新类型出现（class_check）、从未走过的分支被走到（unstable_if）、意外的 null（null_check）、未加载类（unloaded）等。机制是 uncommon trap → vframeArray 重建解释器帧 → 从 bci 继续执行 → reprofile → 重编译。去优化是正常兜底，风暴才是问题。

**Q5：AOT 为什么没有取代 JIT？**
期望答案：Java 的动态性（动态类加载、反射、运行期行为变化）让纯 AOT 的封闭世界假设不成立——jaotc（JEP 295）因此失败并被 JEP 410 移除。Leyden 路线是 AOT 缓存类/profile（JDK 25 基线）乃至机器码（JEP 544，目标 JDK 28）来加速启动与预热，但保留 JIT 应对行为变化（JEP 515 明确 live profiling 继续、JEP 544 的 AOT 代码可回退 JIT）。峰值性能仍靠 JIT 的运行时信息，AOT 与 JIT 是互补不是替代。

**Q6：Code Cache 满了会怎样？怎么排查？**
期望答案：打印 "CodeCache is full. Compiler has been disabled."，停止编译退回解释执行，吞吐断崖但不报错。默认 flushing 会冲刷冷 nmethod 尝试恢复。排查用 `jcmd Compiler.codecache` 看各段使用率，`Compiler.queue` 看积压；治理调大 `ReservedCodeCacheSize`（默认 240M 量级，分层 ergonomics 由 48M×5 而来），并纳入监控。

**Q7：OSR 解决什么问题？为什么不能等方法返回再编译？**
期望答案：「方法冷、循环热」的代码（main 方法、亿次循环）调用计数器到不了阈值，等方法返回就永远编译不了。回边计数器溢出触发 OSR 编译（`CompileBroker::compile_method` 带 osr_bci），在循环执行中把解释器帧替换成编译帧、从循环头继续。代价是 OSR 入口上下文不全、优化质量略低，用完会被普通编译取代。

**Q8：`-XX:CompileThreshold=10000` 在分层编译下还生效吗？**
期望答案：不直接生效。分层下由 Tier3\*/Tier4\* 阈值决定（如 Tier3InvocationThreshold=200、Tier4InvocationThreshold=5000，且随编译队列负载动态缩放）；CompileThreshold 是非分层语义。想整体提前/推迟首次编译用 CompileThresholdScaling。另：热度衰减（CounterHalfLifeTime）只在旧非分层策略存在，JDK 17 起失效、JDK 22/24 标志陆续移除，JDK 25 已无此机制。

**Q9：C1 和 C2 的区别？为什么还保留 C1？**
期望答案：C1 编译快、优化保守（有限内联、常量折叠、线性扫描分配），C2 编译慢、优化激进（EA/标量替换、锁消除、循环向量化、投机优化）。保留 C1 是因为启动期需要「便宜地快速编译大量方法」，且 level 3 的 C1 profiling 代码是 C2 的数据来源；纯 C2（high-only）启动慢，纯 C1（quick-only/TieredStopAtLevel=1）峰值低。

**Q10：JDK 25 还能用 Graal 做 JIT 吗？**
期望答案：OpenJDK 内置的实验性 Graal 已在 JDK 17 被 JEP 410 移除（连同 jaotc），但 JVMCI 接口保留（jdk25u 中 EnableJVMCI/UseJVMCICompiler 仍是实验标志）。标准 OpenJDK 不带 Graal 本体，要用需 GraalVM 发行版或外部 JVMCI 编译器。Graal 的部分逃逸分析比 C2 更激进，它也是 native image 的编译引擎。

---

## 11. 参考资料

**JEP 与官方文档**

- JEP 197: Segmented Code Cache（JDK 9）：<https://openjdk.org/jeps/197>
- JEP 243: Java-Level JVM Compiler Interface（JDK 9）：<https://openjdk.org/jeps/243>
- JEP 295: Ahead-of-Time Compilation（JDK 9，jaotc）：<https://openjdk.org/jeps/295>
- JEP 317: Experimental Java-Based JIT Compiler（JDK 10，Graal）：<https://openjdk.org/jeps/317>
- JEP 410: Remove the Experimental AOT and JIT Compiler（JDK 17）：<https://openjdk.org/jeps/410>
- JEP 483: Ahead-of-Time Class Loading & Linking（JDK 24）：<https://openjdk.org/jeps/483>
- JEP 514: Ahead-of-Time Command-Line Ergonomics（JDK 25）：<https://openjdk.org/jeps/514>
- JEP 515: Ahead-of-Time Method Profiling（JDK 25）：<https://openjdk.org/jeps/515>
- JEP 544: Ahead-of-Time Code Compilation（目标 JDK 28）：<https://openjdk.org/jeps/544>
- Oracle JDK 25 `java` 命令文档（-Xmixed/-Xint/-Xcomp 等）：<https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html>
- JMH 官方示例：<https://github.com/openjdk/jmh>

**源码锚点（openjdk/jdk25u，2026-11 核验）**

- 编译策略：`CompilationPolicy::event` / `::select_task` / `::method_invocation_event` / `::method_back_branch_event` / `trained_transition*` —— `src/hotspot/share/compiler/compilationPolicy.cpp/hpp`（五级定义、阈值谓词、动态缩放均在 hpp 头部注释）
- 编译入口：`CompileBroker::compile_method`（含 osr_bci 参数）—— `src/hotspot/share/compiler/compileBroker.cpp/hpp`
- 计数器溢出：`InterpreterRuntime::frequency_counter_overflow` —— `src/hotspot/share/interpreter/interpreterRuntime.cpp`
- 编译模式与 Code Cache ergonomics：`CompilerConfig::set_compilation_policy_flags` —— `src/hotspot/share/compiler/compilerDefinitions.cpp`
- 标志定义：`src/hotspot/share/compiler/compiler_globals.hpp`（Tier3\*/Tier4\*、CompileThresholdScaling、CompilationMode、PrintInlining）、`src/hotspot/share/opto/c2_globals.hpp`（MaxInlineSize、DoEscapeAnalysis、EliminateAllocations/Locks）、`src/hotspot/cpu/x86/c2_globals_x86.hpp`（CompileThreshold=10000、FreqInlineSize=325、ReservedCodeCacheSize=48M）、`src/hotspot/share/runtime/globals.hpp`（CICompilerCount、PrintCompilation、TraceDeoptimization、UseCodeCacheFlushing）、`src/hotspot/share/jvmci/jvmci_globals.hpp`（EnableJVMCI/UseJVMCICompiler）
- 逃逸分析：`ConnectionGraph` —— `src/hotspot/share/opto/escape.cpp/hpp`；`BCEscapeAnalyzer` —— `src/hotspot/share/ci/bcEscapeAnalyzer.hpp`；`ciMethod::get_bcea` —— `src/hotspot/share/ci/ciMethod.cpp`；标量替换 `PhaseMacroExpand::eliminate_allocate_node` —— `src/hotspot/share/opto/macro.cpp`
- Intrinsics：`vmIntrinsics` —— `src/hotspot/share/classfile/vmIntrinsics.hpp`；`LibraryCallKit::inline_native_hashcode` / `inline_arraycopy` / `inline_unsafe_access` —— `src/hotspot/share/opto/library_call.cpp`
- 去优化：`Deoptimization::uncommon_trap` 与 DeoptReason 枚举 —— `src/hotspot/share/runtime/deoptimization.cpp/hpp`；`vframeArray` —— `src/hotspot/share/runtime/vframeArray.cpp`；CHA 依赖 `Dependencies::assert_unique_implementor` —— `src/hotspot/share/code/dependencies.cpp`
- Code Cache：`CodeCache::initialize_heaps` 与 full 告警 —— `src/hotspot/share/code/codeCache.cpp`
- 历史版本对照：jdk8u `hotspot/src/share/vm/runtime/advancedThresholdPolicy.hpp`、jdk11u `src/hotspot/share/runtime/tieredThresholdPolicy.hpp`、JDK-8251462（JDK 17 策略合并）、JDK-8318480（JDK 22 obsolete UseCounterDecay）、JDK-8340273（JDK 24 移除 CounterHalfLifeTime）

**兄弟专题**

- [JVM 常见面试题总结](summary.md)、[字节码与执行引擎](bytecode-and-execution-engine.md)、[内存区域与对象布局](memory-areas-and-object-layout.md)、[类加载与链接](class-loading-and-linking.md)、[性能工具与排查](performance-tools-and-troubleshooting.md)、[JVM 演进与生态](jvm-evolution-and-ecosystem.md)、[synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)

---

## 附：一页速记

**模式与热点**
1. 默认混合模式 `-Xmixed`：解释执行打底，热点编译成机器码；`-Xint` 纯解释、`-Xcomp` 纯编译（无 profile，不推荐）。
2. 热点 = 多次调用的方法（调用计数器）+ 多次执行的循环（回边计数器）；OSR 在循环执行中替换栈帧（`%` 标记）。
3. 分层下阈值是 Tier3\*/Tier4\*（200/5000 起），随编译队列负载动态缩放；CompileThreshold=10000 是非分层语义；热度衰减 JDK 17 起失效、JDK 25 已无。

**分层与编译器**
4. 五级：0 解释 → 1 C1 无 profiling → 2 C1 仅计数器（C2 拥堵快车道）→ 3 C1 完整 profiling → 4 C2；3 级是 4 级的侦察兵。
5. 编译异步（CompileBroker，C1/C2 双队列，优先级按热度速率）；策略类 JDK 17 起统一为 CompilationPolicy，旧类名 TieredThresholdPolicy 已过时。
6. C1 快而保守、C2 慢而激进；Graal JDK 10 实验引入（JEP 317）、JDK 17 移除（JEP 410），JVMCI 保留，Graal 在 GraalVM 演进。

**优化与兜底**
7. 内联是优化之母：冷方法 35 字节码、热方法 325（x86）、深度 15；虚方法内联靠类型 profile 或 CHA。
8. 逃逸分析 → **标量替换**（对象拆散消失），不是完整栈上分配；仅 C2，依赖内联打开视野。
9. 锁消除/粗化、CSE、范围检查消除、intrinsics（Object#hashCode、Math#sqrt、System#arraycopy、Unsafe）都是 C2 武器库。
10. 激进优化靠 uncommon trap 兜底：假设失效 → vframeArray 重建解释器帧 → reprofile → 重编译；去优化风暴 = 性能悬崖，预热要像生产。

**Code Cache 与 AOT**
11. Code Cache 存 nmethod/解释器/stub，默认 240M 量级（48M×5 ergonomics）；JDK 9 起分三段（JEP 197）；满了停编译退解释，"CodeCache is full" 不报错只变慢；jcmd Compiler.codecache 观察。
12. jaotc（JEP 295）因动态性与复杂度失败，JDK 17 移除；Leyden 三类能力：JEP 483（JDK 24 类加载链接）、JEP 514/515（JDK 25 一步式 + profile 缓存）已可用；JEP 544（AOT 机器码）目标 JDK 28，不在 JDK 25 基线。
13. 工作流：训练运行 `-XX:AOTCacheOutput=app.aot` → 生产 `-XX:AOTCache=app.aot`；约束同 JDK/架构、JAR classpath、内置加载器；PetClinic 启动快 42%。
14. AOT 不取代 JIT：缓存喂数据、JIT 兜底变化；native image 是封闭世界另一条路。

**实践**
15. 基准必须预热（JMH @Warmup），发布先小流量预热；长尾 RT 查编译队列、去优化日志、Code Cache。
16. 短命 CLI / Serverless 冷启动别指望 JIT：AOT cache、native image、CRaC。

**一句话**
> JIT 的所有面试题最终指向同一个判断：**你知不知道「运行时信息」是 Java 峰值性能的来源，而分层、内联、逃逸分析、去优化、AOT 都是围绕「何时拿到信息、拿信息换什么优化、假设错了谁兜底」展开的工程权衡。**
