# GC 基础与算法：可达性分析、引用类型、三色标记、分代假说与安全点

> 一句话概括：GC 的全部设计都在回答四个问题——**谁还活着**（可达性分析与四种引用）、**怎么在用户线程运行时标记**（三色标记与读写屏障）、**怎么回收才划算**（三大算法与分代假说）、**什么时候能安全地动手**（安全点与 STW）；本文把这四件事讲到机制与源码级，并讲清每个机制的边界与代价。

预计阅读时间：大约 85 分钟

所属主题：[JVM 常见面试题总结](summary.md)

**版本基线**：本文以 **JDK 25 LTS（HotSpot，OpenJDK `jdk25u` 仓库）** 为基线。Java 侧源码锚点用 `类名#方法名`，HotSpot C++ 侧用 `类名::方法名` 并给出 `src/hotspot/share/...` 路径，均已对照 GitHub openjdk/jdk25u 源码或官方文档核验；与 JDK 8/11/17/21 的差异单独注明（如 finalize 废弃 JEP 421、CMS 移除 JEP 363、Cleaner 引入 JDK 9）。各收集器的完整实现细节归兄弟专题：[经典收集器与 CMS](classic-collectors-and-cms.md)、[G1](g1-collector.md)、[ZGC 与 Shenandoah](zgc-and-shenandoah.md)，本文只讲它们共用的地基，不复述。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.2、3.1~3.5、5、8.1、10 | GC 收什么、对象怎么判活、四种引用怎么用、三大算法与 GC 分类 |
| 中级（1~3 年） | 2.3~2.4、3.6~3.7、4 全部、6、7.1~7.3 | 根扫描源码、ReferenceHandler、三色标记正确性、卡表、安全点机制 |
| 高级（3 年+） | 4.5~4.7、6.3~6.4、7.4~7.6、9 全部 | 浮动垃圾权衡、伪共享、TTSP 排查、软引用缓存陷阱、finalize 废弃始末 |
| 选型/架构 | 5.4、8.2、9.2~9.4 | 没有最优算法、并发/并行/STW 的取舍、什么时候不该指望 GC |

目录：

1. GC 要解决什么：哪些内存要回收，自动化的代价
2. 对象判活：引用计数 vs 可达性分析
3. 四种引用类型：强、软、弱、虚
4. 三色标记与并发标记的正确性
5. 三大回收算法：标记-清除、标记-复制、标记-整理
6. 分代假说与跨代引用：记忆集与卡表
7. 安全点与 STW
8. GC 术语与分类
9. 边界与代价：GC 不能做什么
10. 高频追问集
11. 参考资料
12. 附：一页速记

---

## 1. GC 要解决什么：哪些内存要回收，自动化的代价

### 1.1 哪些内存需要 GC，哪些不需要

**结论**：GC 管理的是**线程共享、生命周期不确定**的内存——主要是堆，其次是方法区（元空间）中的类卸载；线程私有的栈与程序计数器随线程消亡，不需要 GC。

| 区域 | 是否需要 GC | 原因 |
| --- | --- | --- |
| 堆（Heap） | **需要**，GC 的主战场 | 对象实例与数组在这里分配，何时死亡编译期不可知 |
| 方法区 / 元空间（Metaspace） | **需要**，但条件苛刻 | 类卸载要求：该类所有实例已回收、加载它的 ClassLoader 已回收、Class 对象无人引用。JDK 8 起永久代被元空间取代（JEP 122），元空间在本地内存 |
| 虚拟机栈 / 本地方法栈 | 不需要 | 栈帧随方法调用进出，线程死亡整块释放 |
| 程序计数器（PC） | 不需要 | 线程私有，随线程消亡 |
| 直接内存 / native 内存 | **GC 不直接管** | `ByteBuffer.allocateDirect` 的堆外内存靠 `Cleaner` 间接释放（见 9.1） |

各区域的完整布局见 [内存区域与对象布局](memory-areas-and-object-layout.md)，本文不展开。

### 1.2 手动管理的三类事故 → 自动 GC 的四项代价

C/C++ 手动 `malloc/free`（或 `new/delete`）把「谁还活着」的判断交给程序员，典型事故有三类：

- **悬垂指针（dangling pointer）**：释放后继续访问，行为未定义；
- **双重释放（double free）**：同一块内存释放两次，破坏分配器元数据，可被利用为安全漏洞；
- **内存泄漏（leak）**：忘记释放，进程内存只涨不降。

自动 GC 用「运行时统一判活 + 统一回收」消灭了这三类事故，但不是免费的：

| 代价 | 具体表现 |
| --- | --- |
| STW 停顿 | 判活与移动对象需要一致的内存视图，部分阶段必须暂停所有用户线程（见第 7 章） |
| CPU 开销 | 标记、复制、屏障代码都在消耗本可用于业务的 CPU；并发收集器尤甚 |
| 内存开销 | 复制算法要预留空闲区（见 5.2）、卡表/记忆集等元数据、GC 自身的队列与缓冲 |
| 不确定性 | 对象何时被回收不可预测，**不能把 GC 当资源释放的定时器**（finalize 被废弃的根因，见 9.3） |

**追问：GC 能彻底消灭内存泄漏吗？** 不能。它只消灭「忘记释放」这一类；**逻辑泄漏**——对象仍被可达引用持有但业务上已无用（静态集合只加不删、ThreadLocal 用完不 remove、监听器不注销）——GC 无能为力，因为从可达性看它们确实还活着。ThreadLocal 的泄漏链详见 [ThreadLocal 与上下文传递](../concurrency/threadlocal.md)。

---

## 2. 对象判活：引用计数 vs 可达性分析

### 2.1 引用计数法：简单，但循环引用无解

**结论**：引用计数（Reference Counting）给每个对象维护一个计数器，被引用 +1、引用失效 -1，归零即回收。它实现简单、回收及时，但**无法处理循环引用**，主流 JVM 都不用。

```java
// 循环引用示例（字段赋值仅为示意）
Object a = new Object();   // a 计数 1
Object b = new Object();   // b 计数 1
a.field = b;               // b 计数 2
b.field = a;               // a 计数 2
a = null;                  // a 计数 1
b = null;                  // b 计数 1
// 此时 a、b 已无人使用，但计数都不为 0 → 引用计数法永不回收
// 可达性分析：从 GC Roots 出发到不了 a、b → 判定可回收
```

引用计数并非一无是处：Python（CPython）以引用计数为主、辅以分代循环 GC 兜底；COM/Windows 的 `IUnknown`、Objective-C 的 ARC、C++ 的 `shared_ptr` 都是引用计数。它们的共同点是**愿意为「及时释放」付出额外代价**（Python 要再跑一个循环检测器，`shared_ptr` 循环引用要靠 `weak_ptr` 手动打破）。

**JVM 不用引用计数的原因**（面试要答全）：

1. **循环引用**需要额外的环检测机制，等于又造了一个 GC；
2. **计数器维护开销**：每次引用赋值都要原子增减计数器，高频赋值场景下这是持续的税，还会引发缓存行竞争；
3. **与分代/并发收集不兼容**：计数是「全局即时」视角，而 JVM 需要「分代 + 快照」视角（见第 4、6 章）；
4. 计数器本身占内存（每个对象多一个字）。

### 2.2 可达性分析与 GC Roots 完整清单

**结论**：可达性分析（Reachability Analysis）从一组 **GC Roots** 出发沿引用链遍历，能到达的对象存活，到达不了的判死。它天然免疫循环引用——环上的对象只要没有根可达，整环一起回收。

```mermaid
flowchart LR
    subgraph Roots["GC Roots"]
        R1["栈帧局部变量"]
        R2["静态字段"]
        R3["JNI 引用"]
    end
    R1 --> A["对象 A"]
    A --> B["对象 B"]
    R2 --> C["对象 C"]
    B --> C
    D["对象 D"] --> E["对象 E"]
    E --> D
    style D fill:#eee,stroke:#999
    style E fill:#eee,stroke:#999
```

D、E 互相引用形成环，但没有任何根可达 → 整体可回收。

GC Roots 不是「某个固定列表」，而是**一组必须存活的引用来源**。完整清单（对照《深入理解 Java 虚拟机》第 3 版口径 + HotSpot 实现）：

| GC Roots 类别 | 说明 | HotSpot 中的对应设施 |
| --- | --- | --- |
| 虚拟机栈中引用的对象 | 各线程栈帧的局部变量表、操作数栈中的引用 | 线程栈扫描（`JavaThread` 的帧遍历，依赖 OopMap，见 7.1） |
| 方法区中类静态属性引用的对象 | `static Object x = ...` | 类元数据扫描（`ClassLoaderDataGraph` / `InstanceKlass` 的 oop 迭代） |
| 方法区中常量引用的对象 | 如字符串常量池中的引用（**JDK 7 起字符串常量池已移入堆**） | `StringTable`（interned strings） |
| 本地方法栈中 JNI 引用的对象 | Native 方法持有的全局/局部引用 | `JNIHandles`（`src/hotspot/share/runtime/jniHandles.hpp`） |
| JVM 内部引用 | 基本类型对应的 Class 对象、常驻异常对象（NPE/OOM 等预分配实例）、系统类加载器 | `Universe::oops_do`（`src/hotspot/share/memory/universe.cpp`） |
| 被 synchronized 持有的对象 | 所有被线程当作 monitor 锁住的对象 | `ObjectSynchronizer`（`src/hotspot/share/runtime/synchronizer.cpp`） |
| JVM 内部设施持有的引用 | JVMTI（调试器/Profiler）注册的引用、JFR 等采样设施临时持有的对象 | JVMTI 的 `OopStorage` 等 |
| 临时性加入的根 | 局部回收时，其他区域指向回收区域的跨代引用（经记忆集/卡表找到，见第 6 章） | 卡表 / RSet |

**两个易错点**：

- 「方法区中的常量」在 JDK 8+ 要按元空间 + 堆的实际布局理解：运行时常量池在元空间，字符串常量池在堆，别背成「都在永久代」；
- GC Roots 的「栈局部变量」指的是**引用类型的槽位**，且以安全点上的 OopMap 为准——不是把栈上每个字都当引用（见 7.1）。

### 2.3 HotSpot 怎么扫根：G1RootProcessor 与 OopStorage

以 G1 为例，根扫描收敛在 `G1RootProcessor`（`src/hotspot/share/gc/g1/g1RootProcessor.hpp`，jdk25u 已核验）：

```cpp
// G1RootProcessor（jdk25u，节选声明）
void process_strong_roots(OopClosure* oops, CLDClosure* clds, NMethodClosure* nmethods);
void process_all_roots(OopClosure* oops, CLDClosure* clds, NMethodClosure* nmethods);
void evacuate_roots(G1ParScanThreadState* pss, uint worker_id);
// private: process_java_roots / process_vm_roots / process_code_cache_roots
```

- `process_strong_roots` 只扫强根（并发标记的初始标记阶段用，弱引用留给后续参考处理）；`process_all_roots` 连弱根一起扫（需要处理全部引用的场景）；
- 内部按「Java 线程栈 → JVM 内部结构 → 代码缓存」分组并行扫描，`evacuate_roots` 在疏散暂停中把根指向的对象复制到新 Region。

**版本勘误（高频资料坑）**：很多面试资料引用 `G1CollectedHeap::process_roots` 作为根扫描入口——**该方法在 jdk25u 的 `g1CollectedHeap.hpp` 中已不存在**（本文核验），根处理统一收敛到 `G1RootProcessor`。引用旧锚点时注意版本归属。

JNI 引用、JVMTI 引用这类「VM 外部持有、生命周期不受栈约束」的根，HotSpot 用 **`OopStorage`**（`src/hotspot/share/gc/shared/oopStorage.hpp`）统一管理：按块分配的 oop 槽位数组，GC 时迭代其中非空槽位即得这批根。它替代了早期散落各处的裸根链表，是「根也可以工程化管理」的例子。

### 2.4 不可达 ≠ 立即回收：两次标记与 finalize 自救

**结论**：对象不可达后**最多经历两次标记**才可能被回收，中间还有一次（已废弃的）finalize 自救机会；真正回收的时机由 GC 策略决定，不可达只是「判了死刑，何时执行看排期」。

流程（以仍启用 finalization 的 JDK 25 默认配置为准）：

```mermaid
flowchart TD
    A["第一次标记：不可达"] --> B{"覆写了 finalize()<br/>且从未被执行过？"}
    B -- 否 --> C["直接回收"]
    B -- 是 --> D["放入 F-Queue<br/>由 FinalizerThread 执行 finalize()"]
    D --> E["第二次标记"]
    E --> F{"finalize 中把自己<br/>挂到可达引用上了？"}
    F -- 是 --> G["自救成功，移出回收集合<br/>（仅此一次机会）"]
    F -- 否 --> C
```

- 「自救」指在 `finalize()` 里把 `this` 赋给某个可达的静态字段等。第二次标记时它重新可达，于是逃脱回收；但 finalize 只会被执行一次，下次不可达就直接回收；
- 源码侧：`java.lang.ref.Finalizer`（继承 `FinalReference`）注册待终结对象，`FinalizerThread` 消费队列；HotSpot 侧参考处理有专门的 `KeepAliveFinalRefsPhase`（见 3.6 的处理顺序）；
- **这套机制正是 finalize 被废弃的原因之一**：它让「判死」变得不确定、让对象可能复活、让回收至少多拖一轮 GC（见 9.3）。

**版本归属（已核验 JEP 421 官方页面）**：

| 版本 | finalization 状态 |
| --- | --- |
| JDK 9 | `Object#finalize` 标记 `@Deprecated` |
| JDK 18（JEP 421） | **deprecate for removal**；提供 `--finalization=disabled` 命令行选项（官方明确「仅用于测试，不建议生产使用」） |
| JDK 25（本文基线） | **默认仍启用**，机制仍在；`--finalization=disabled` 可整体关闭（关闭后任何 finalize 都不会被调度，连 JDK 内部的也不） |
| 未来 | JEP 421 路线图：先默认禁用（需 `--finalization=enabled` 显式打开），再移除机制 |

注意：**不存在 `-XX:+FinalizeObjects` 这样的开关**（部分资料误传），真实的选项是 `--finalization=disabled/enabled`。新代码一律不要写 finalize，用 `Cleaner` 或显式 `close()`（见 3.7）。

---

## 3. 四种引用类型：强、软、弱、虚

### 3.1 可达性强度与总表

**结论**：JDK 1.2 起把引用分为四级，对应四种可达性强度（强 > 软 > 弱 > 虚），**本质是给 GC 提供「这个对象有多舍不得收」的分级信号**，而不是四种不同的指针。

| 引用类型 | 类 | 回收时机 | `get()` | 典型用途 |
| --- | --- | --- | --- | --- |
| 强引用（Strong） | 普通赋值 `Object o = new Object()` | **只要可达就永不回收**，宁可 OOM | 对象本身 | 日常代码 99% 的引用 |
| 软引用（Soft） | `SoftReference<T>` | 内存不足时（OOM 前保证清完）；内存充足时按 LRU 时钟策略尽量保留 | 对象或 null | 内存敏感缓存（有陷阱，见 9.2） |
| 弱引用（Weak） | `WeakReference<T>` | **下次 GC 发现即清除**，不管内存够不够 | 对象或 null | `WeakHashMap`、`ThreadLocalMap.Entry` 的 key |
| 虚引用（Phantom） | `PhantomReference<T>` | 对象被判定可回收后入队通知；**无法通过它访问对象** | **永远 null** | 回收通知、堆外资源清理（Cleaner 的底层） |

四种引用对象本身（`Reference` 实例）都是普通对象、被强引用持有；「强弱」说的是它对 **referent（被引用对象）** 的可达性贡献。`Reference` 的 `referent` 字段被 GC 特殊处理（源码注释原文：`/* Treated specially by GC */`），不纳入普通引用链遍历。

### 3.2 强引用：OOM 也不收

```java
Object o = new Object();  // 强引用
o = null;                 // 显式断开，帮助 GC（长生命周期方法里的局部大对象尤其有用）
```

**边界**：「强引用永不回收」的前提是**可达**。局部变量出了作用域、或 JIT 判定后续不再使用，对象就可能提前变得不可达——`Reference#reachabilityFence`（JDK 9+）的 javadoc 明确警告：优化可能让对象「在方法还在执行时」就不再被需要，从而与 Cleaner/finalize 发生竞态（见 3.7）。

### 3.3 软引用：内存不足才收，LRU 时钟策略

**结论**：软引用对象在**内存不足**时才被清除；JVM 规范只保证「抛 OOM 前所有软引用必被清完」，不保证清除顺序与时间。HotSpot 用「LRU 时钟 + 每 MB 空闲堆存活毫秒数」实现「尽量保留最近用过的」。

机制（`SoftReference` 源码，jdk25u 已核验）：

```java
// java.lang.ref.SoftReference
private static long clock;   // 时间戳时钟，由 GC 更新
private long timestamp;      // 每次 get() 时刷新为 clock

public T get() {
    T o = super.get();
    if (o != null && this.timestamp != clock)
        this.timestamp = clock;   // 最近访问过 → 时间戳刷新
    return o;
}
```

- GC 侧维护主时钟（`ReferenceProcessor::_soft_ref_timestamp_clock`，`src/hotspot/share/gc/shared/referenceProcessor.hpp`），每轮参考处理时推进；
- 清除策略在 `referencePolicy.hpp/cpp`：计算一个最大存活间隔，`timestamp` 落后于 `clock` 超过该间隔的软引用被清除。**间隔 ≈ 空闲堆 MB 数 × `-XX:SoftRefLRUPolicyMSPerMB`**（默认 **1000 ms/MB**，Oracle GC Tuning Guide 已核验）；Server VM 按 `-Xmx` 最大堆计算空闲空间——**堆越大，软引用活得越久**（4GB 空闲 ≈ 4000 秒）；
- 注意 javadoc 的措辞：LRU 只是「encouraged to bias」，**规范不保证 LRU 顺序**，这是实现策略而非契约。

可运行示例（软引用缓存骨架）：

```java
import java.lang.ref.SoftReference;
import java.util.HashMap;
import java.util.Map;

public class SoftCacheDemo {
    private final Map<String, SoftReference<byte[]>> cache = new HashMap<>();

    byte[] get(String key) {
        SoftReference<byte[]> ref = cache.get(key);
        byte[] value = (ref == null) ? null : ref.get();
        if (value == null) {                       // 未命中或已被清除：重新加载
            value = new byte[1024 * 1024];
            cache.put(key, new SoftReference<>(value));
        }
        return value;
    }

    public static void main(String[] args) {
        SoftCacheDemo demo = new SoftCacheDemo();
        demo.get("a");
        System.gc();                               // 仅为演示；生产不要依赖 System.gc()
        // 堆充足时输出 true：内存充足且刚访问过，软引用保留
        System.out.println(demo.cache.get("a").get() != null);
        // 以 -Xmx16m 运行：持续塞入软引用大对象，制造内存压力
        for (int i = 0; i < 64; i++) demo.get("k" + i);
        // -Xmx16m 下最早条目 "a" 被清除，输出 false（实测可复现）；大堆下仍输出 true
        System.out.println(demo.cache.get("a").get() != null);
    }
}
```

注意一个反直觉点：**只放一个 1MB 条目、即使 `-Xmx16m` 也不会看到清除**——它刚被访问（timestamp 新）、堆又没满，LRU 时钟策略会一直保它。软引用的清除需要「内存压力 + 时间戳老化」两个因素叠加，这正是它作为缓存不可控的缩影（见 9.2）。

**边界/代价**：软引用缓存没有容量上限、没有逐条淘汰控制、清除时机完全由 GC 决定——大堆下长期不清、一清就是雪崩式全清，还会把堆填满诱发频繁 Full GC（JDK-6912889 记录过这个最坏场景）。**它不是好缓存**，完整对比见 9.2 与 [LinkedHashMap 与 LRU](../collections/linkedhashmap-and-lru.md)。

### 3.4 弱引用：下次 GC 必收

**结论**：只要 GC 发现对象**只有弱引用可达**，无论内存是否充足都清除。它表达的是「有用就用，没了拉倒」的语义。

两个最著名的使用者：

- **`WeakHashMap`**：Entry 的 key 是弱引用。key 对象外部不再强引用时，下次 GC 后该 Entry 失效并被清理——适合「跟随 key 生命周期」的附属数据（如给外部对象挂元数据）。注意 **value 是强引用**，value 反向引用 key 会让 key 永远强可达，弱引用失效；
- **`ThreadLocalMap.Entry`**：`static class Entry extends WeakReference<ThreadLocal<?>>`，**key（ThreadLocal 实例）弱引用、value 强引用**。key 被回收后留下 `key == null` 的脏 Entry，value 仍被线程强持有——这就是 ThreadLocal 内存泄漏的引用链起点。泄漏的完整链条、启发式清理与 remove 规范归 [ThreadLocal 与上下文传递](../concurrency/threadlocal.md)，本文只强调机制：**弱引用只解决「key 死了 Entry 能被发现」，不解决「value 还活着」**。

```java
import java.lang.ref.WeakReference;

public class WeakDemo {
    public static void main(String[] args) {
        WeakReference<Object> weak = new WeakReference<>(new Object());
        System.out.println(weak.get() != null);  // true
        System.gc();                             // 仅为演示
        System.out.println(weak.get());          // 大概率 null：弱引用熬不过 GC
    }
}
```

### 3.5 虚引用：get 永远 null，只为回收通知

**结论**：虚引用是**最弱**的引用——`PhantomReference#get()` 永远返回 `null`（jdk25u javadoc 原文：*"The get method of a phantom reference always returns null"*），它唯一的作用是在对象被判定可回收后**通过 `ReferenceQueue` 收到通知**，做「收尸后」的清理（post-mortem cleanup）。

为什么设计成拿不到对象？javadoc 说得很直白：*"In order to ensure that a reclaimable object remains so"*——如果还能 `get()` 到对象，就能让它复活，「可回收」的保证就破了。虚引用是**单向的死亡证明**，不是访问通道。

可运行示例（观察回收）：

```java
import java.lang.ref.PhantomReference;
import java.lang.ref.Reference;
import java.lang.ref.ReferenceQueue;

public class PhantomWatchDemo {
    public static void main(String[] args) throws InterruptedException {
        ReferenceQueue<Object> queue = new ReferenceQueue<>();
        Object referent = new Object();
        PhantomReference<Object> phantom = new PhantomReference<>(referent, queue);
        System.out.println(phantom.get());        // 永远 null
        referent = null;                          // 切断唯一强引用
        System.gc();                              // 仅为演示；时机不保证
        Reference<?> ref = queue.remove(5_000);   // 阻塞等待入队，最多 5 秒
        System.out.println("收到回收通知: " + (ref == phantom));
    }
}
```

**边界与版本差异**：

- 虚引用**必须配合 `ReferenceQueue` 使用**才有意义（构造器允许传 null 队列，但那样永远不会入队，等于白建）；
- 当前规范下 referent 被判定虚可达后由 GC **原子地自动清除**；**JDK 8 时代需要手动 `clear()`** 才能让对象真正被回收，这是老代码里 `phantom.clear()` 的由来，迁移到新 JDK 后不再必要；
- 判断「某对象是否仍是 referent」用 `Reference#refersTo(Object)`，不要试图 `get()`；
- 面试按「强 > 软 > 弱 > 虚」的强度序回答即可。一个细节：`java.lang.ref` 包文档对「虚可达」的定义仍带着「已 finalize」前提（jdk25u `package-info.java` 原文：*"it has been finalized, and some phantom reference refers to it"*），答定义时按文档口径，讲机制时抓住「回收前最后一级、只做通知」即可。

### 3.6 ReferenceQueue 与 ReferenceHandler：通知是怎么送达的

**结论**：GC 清除引用后并不直接调用用户代码，而是把 Reference 对象挂到 **pending 链表**，由一个 JVM 内部的高优先级守护线程 **Reference Handler** 统一搬运到用户注册的 `ReferenceQueue`——**GC 与用户代码之间隔了一层异步解耦**。

机制（`java.lang.ref.Reference`，jdk25u 已核验）：

```java
// Reference.ReferenceHandler（内部类，Thread.MAX_PRIORITY 的守护线程）
public void run() {
    Unsafe.getUnsafe().ensureClassInitialized(Cleaner.class); // 预加载，避免内存紧张时懒加载出问题
    while (true) {
        processPendingReferences();
    }
}

// Reference#processPendingReferences（核心循环，简化）
waitForReferencePendingList();
pendingList = getAndClearReferencePendingList();   // native：取走 VM 挂上的 pending 链表
while (pendingList != null) {
    Reference<?> ref = pendingList;
    pendingList = ref.discovered;                  // pending 链表用 discovered 字段串联
    ref.discovered = null;
    if (ref instanceof Cleaner) {                  // 指 jdk.internal.ref.Cleaner
        ((Cleaner) ref).clean();                   // nio 直接内存用的内部 Cleaner：直接清理
    } else {
        ref.enqueueFromPending();                  // 其余：入用户的 ReferenceQueue
    }
}
```

要点：

- Reference 有四个状态：**Active**（referent 存活）→ **Pending**（等 Handler 搬运，链表用 `discovered` 字段串）→ **Enqueued**（已入用户队列，用 `next` 字段串）→ **Inactive**。`discovered` 与 `next` 分开，正是为了让「在 GC 发现列表里」和「在用户队列里」两种身份互不干扰；
- GC 侧的参考处理有固定顺序：**软 → 弱 → Final → 虚**（`ReferenceProcessor` 的 `RefProcPhases`：`SoftWeakFinalRefsPhase` → `KeepAliveFinalRefsPhase` → `PhantomRefsPhase`，jdk25u 已核验）。软引用先处理，才谈得上「弱引用对象是否真的只剩弱引用」；
- 用户侧消费队列用 `ReferenceQueue#remove()`（阻塞）或 `poll()`（非阻塞）。**入队 ≠ 对象内存已释放**：入队只表示「GC 已判定可回收并清除了引用」，物理回收可能更晚。

**追问：为什么不在 GC 里直接回调用户清理逻辑？** GC 停顿寸土寸金，用户代码耗时不可控、可能抛异常、可能再分配内存——放进独立线程异步执行，GC 只做「挂链表」这一件 O(1) 的事。Cleaner 的清理线程同理（见 3.7）。

### 3.7 Cleaner（JDK 9+）：finalize 的官方替代品

**结论**：`java.lang.ref.Cleaner`（JDK 9 引入）基于虚引用 + 独立清理线程，提供「对象不可达后执行清理动作」的能力，**没有 finalize 的复活问题**，是 JEP 421 官方推荐的迁移目标之一（另一个是显式 `close()` + try-with-resources）。

可运行示例（注意两个铁律）：

```java
import java.lang.ref.Cleaner;

public class CleanerDemo implements AutoCloseable {
    private static final Cleaner CLEANER = Cleaner.create();  // 通常全局共享一个

    // 铁律 1：清理动作必须是 static 类（或 lambda 不捕获 this），
    // 否则动作强引用对象自身 → 对象永远强可达 → 永远不会触发清理
    private static class State implements Runnable {
        private long nativeHandle;                 // 模拟 native 资源句柄
        State(long handle) { this.nativeHandle = handle; }
        @Override public void run() {
            System.out.println("释放 native 资源: " + nativeHandle);
            nativeHandle = 0;
        }
    }

    private final State state;
    private final Cleaner.Cleanable cleanable;

    public CleanerDemo(long handle) {
        this.state = new State(handle);
        this.cleanable = CLEANER.register(this, state);  // 注册：对象 + 清理动作
    }

    public void work() { /* 使用资源 */ }

    // 铁律 2：显式 close 优先，Cleaner 只是兜底；clean() 幂等，重复调用无害
    @Override public void close() { cleanable.clean(); }

    public static void main(String[] args) throws InterruptedException {
        CleanerDemo demo = new CleanerDemo(42);
        demo.work();
        demo = null;
        System.gc();                 // 仅为演示
        Thread.sleep(500);           // 给清理线程时间（仅演示）
    }
}
```

机制（`jdk.internal.ref.CleanerImpl`，jdk25u 已核验）：

- `CleanerImpl implements Runnable`——它本身是清理线程的任务体，**不是** PhantomReference；真正继承虚引用体系的是 `CleanerImpl.PhantomCleanableRef extends PhantomCleanable<Object>`，持有 `Runnable action`；
- 每个 `Cleaner` 实例有自己的守护线程（`InnocuousThread`，不继承业务 ThreadLocal），循环 `queue.remove(60s)` 取出已入队的 Cleanable 执行 `clean()`；清理动作抛出的异常被吞掉（不影响后续清理）；
- `ReferenceHandler` 特判直接 `clean()` 的是 **`jdk.internal.ref.Cleaner`**（`DirectByteBuffer`/`java.nio.Bits` 用的内部实现，没有专属清理线程，见 3.6 源码注释「improves latency for nio.Bits waiters」）；公开 API `Cleaner.register` 注册的 `PhantomCleanableRef` 走正常入队路径，由 Cleaner 自己的线程消费；
- **竞态防护**：如果对象的方法还在执行、但 JIT 已判定对象不再被需要，GC 可能提前触发清理。用 `Reference.reachabilityFence(this)` 放在最后一次使用之后（通常 finally 块），保证「方法执行期间对象不被清理」。`DirectByteBuffer` 的堆外内存释放就依赖这套机制（见 9.1）。

**边界**：Cleaner 依然**不保证及时**——它只是比 finalize 更安全（无复活、独立线程、可显式触发），不是「确定性析构」。资源释放的第一选择永远是 `AutoCloseable` + try-with-resources，Cleaner 只做漏网兜底。

---

## 4. 三色标记与并发标记的正确性

### 4.1 三色抽象

**结论**：三色标记（Tri-color Marking）把对象按标记进度分成三类，是理解一切并发标记正确性问题的通用语言：

| 颜色 | 含义 | 标记结束时 |
| --- | --- | --- |
| 白色 | 尚未被标记器访问 | 仍为白 = 不可达 = 回收对象 |
| 灰色 | 自身已访问，但**它的引用字段还没扫完** | 不应存在灰色 |
| 黑色 | 自身与全部引用字段都扫完 | 存活，且**不会再被重新扫描** |

STW 标记下三色只是进度描述，不会出错——因为用户线程停了，引用图不变。**问题出在并发标记**：标记器在扫描的同时，用户线程（mutator）还在改引用。

### 4.2 「对象消失」的两个必要条件

**结论**：并发标记把活对象当垃圾回收（漏标），必须**同时满足两个条件**：

1. **黑色对象新增了指向白色对象的引用**（黑 → 白的新边）；
2. **灰色对象到该白色对象的所有路径被删除**（灰 ⇢ 白的旧路径全断）。

```mermaid
sequenceDiagram
    participant M as 标记线程
    participant U as 用户线程
    Note over M: A 已扫完（黑），B 正在扫（灰），C 未访问（白）<br/>引用链：A → B → C
    U->>U: ① A.field = C（黑 A 新增指向白 C）
    U->>U: ② B.field = null（灰 B 到白 C 的唯一路径断开）
    M->>M: 扫完 B：没有引用了，B 变黑
    Note over M: C 始终白色 → 被当垃圾回收<br/>但 A 还引用着 C → 程序崩溃
```

直观理解：黑色「不会再被扫描」，所以新挂到黑色下的白色对象没人管；灰色「还没扫完」本来是白色对象的救命通道，通道又被拆了——两个条件缺一不可。**只满足①**：白色对象仍可从灰色路径到达，会被正常标记；**只满足②**：没有黑色对象引用它，它确实该死。

### 4.3 增量更新（Incremental Update）：破坏条件①

**思路**：黑色对象新增指向白色的引用时，**把这个新增引用记下来**，并发标记结束后在重新标记（remark）阶段**以这些黑色对象为根再扫一遍**——黑色变回灰色，白色对象得以标记。

- **CMS 采用**（历史口径，CMS 已于 JDK 14 移除，JEP 363）：写后屏障把被修改的引用所在卡页标脏，配合 mod-union table 记录老年代到新生代的引用变化，remark 阶段 STW 重扫脏卡；
- 代价：**remark 停顿变长**——要重新扫描一部分已经标黑的对象，等于部分工作做了两遍。

### 4.4 SATB（Snapshot At The Beginning）：破坏条件②

**思路**：把标记开始瞬间的引用图当作**逻辑快照**，承诺「快照里活着的对象，本轮一定当它活着」。灰色到白色的路径要被删除时，**写前屏障（pre-write barrier）先把被覆盖的旧引用值入队**，后续按快照把它标记存活。

G1 的实现（`G1BarrierSet`，`src/hotspot/share/gc/g1/g1BarrierSet.hpp`，jdk25u 已核验，类注释原文：*"This barrier is specialized to use a logging barrier to support snapshot-at-the-beginning marking"*）：

```cpp
// G1BarrierSet::write_ref_field_pre 的语义（简化）
oop pre_val = *field;                    // 读取即将被覆盖的旧值
if (pre_val != nullptr && marking_active) {
    satb_mark_queue_set().enqueue(pre_val);  // 旧引用入 SATB 队列 → 按快照视为存活
}
// 然后才执行真正的字段写入
```

- 队列是线程本地的 `G1SATBMarkQueueSet`，满了才交全局处理，摊薄屏障开销；
- **G1 与 Shenandoah 的并发标记都用 SATB**；
- 代价：**浮动垃圾更多**（见 4.5），且屏障在**写之前**执行，每次引用写都要多读一次旧值。

### 4.5 两种方案对比与浮动垃圾

**浮动垃圾（Floating Garbage）**：并发标记期间**新产生**的垃圾——标记开始时活着、标记过程中死了的对象，本轮被当存活保留，只能等下一轮回收。两种方案都会产生，但程度不同：

| 维度 | 增量更新（CMS） | SATB（G1/Shenandoah） |
| --- | --- | --- |
| 破坏的条件 | ①（黑→白新边被记录） | ②（灰→白旧边被记录） |
| 屏障位置 | 写后（记录新值/脏卡） | 写前（记录旧值） |
| 正确性视角 | 关注「新增的引用」 | 关注「开始时的快照」 |
| remark 成本 | **较高**：重扫部分黑色对象 | 较低：只处理 SATB 队列残留 |
| 浮动垃圾 | 较少 | **较多**：快照后死亡的对象本轮一律保留 |
| 漏标风险 | 无（代价换正确） | 无（代价换正确） |

**追问：SATB 浮动垃圾多，为什么 G1 还选它？** 因为 G1 的目标是**可预测的停顿**：SATB 把重扫成本从 remark 停顿里挪到了并发阶段与下一轮回收，停顿更短更可控；浮动垃圾多占的内存，靠「垃圾优先」的 Region 选择策略在后续 Mixed GC 里消化。这是「用空间与吞吐换延迟确定性」的典型取舍。

### 4.6 读写屏障 ≠ 内存屏障（高频混淆）

**结论**：GC 语境里的 barrier 是「**在引用读/写操作前后插入的一小段代码**」，是纯软件逻辑；JMM 语境的 memory barrier（内存屏障/fence）是「**禁止特定指令重排、强制缓存可见性的 CPU 级指令**」。两者中文都叫「屏障」，但完全不是一个东西。

| | GC 读/写屏障 | JMM 内存屏障 |
| --- | --- | --- |
| 本质 | 编译器/解释器在引用访问处插入的代码片段 | LoadLoad/StoreStore 等 fence 指令（x86 的 lfence/sfence/mfence、lock 前缀） |
| 目的 | 维护 GC 不变式（SATB 快照、卡表脏标记、着色指针修正） | 维护 happens-before、可见性与有序性 |
| 开销 | 每次引用读/写多几条指令 | 流水线与缓存一致性开销 |
| 例子 | G1 pre/post-write barrier、ZGC load barrier | volatile 写后的 StoreLoad |

JMM 侧的完整机制见 [Java 内存模型与 volatile](../concurrency/jmm-and-volatile.md)。一个容易忽略的联系：GC 屏障代码自身也要遵守内存序（如 `SafepointMechanism::arm_local_poll_release` 显式带 release 语义），但那是屏障**实现内部**用了内存屏障，不改变两个概念的区分。

### 4.7 ZGC 的另一条路（本篇不展开）

ZGC 不用 SATB 写屏障，而是**加载屏障（load barrier）+ 着色指针（colored pointers）**：把标记/重定位信息编码在指针的元数据位里，每次**从堆中读取引用**时由加载屏障检查并「自愈」（self-healing）——引用指向旧地址就顺手修正。这样连对象移动都能并发做，STW 只剩根扫描等极短阶段。细节归 [ZGC 与 Shenandoah](zgc-and-shenandoah.md)。

---

## 5. 三大回收算法：标记-清除、标记-复制、标记-整理

### 5.1 标记-清除（Mark-Sweep）

**机制**：先标记存活对象，再清除未标记对象（或反过来记空闲链表）。

**边界/代价**：

- **碎片**：清除后空闲内存不连续，大对象分配时明明总量够却找不到连续空间，提前触发下一轮 GC；
- **效率**：标记与清除都要遍历，且清除阶段要维护空闲链表；分配时也要在链表里找合适块。

CMS 的老年代回收就是标记-清除（因此有碎片问题，最终靠 Full GC 整理兜底），见 [经典收集器与 CMS](classic-collectors-and-cms.md)。

### 5.2 标记-复制（Mark-Copy）与 Appel 式回收

**机制**：把内存分两块，每次只用一块；回收时把存活对象**整体复制**到另一块，然后一次性清空原块。无碎片、分配只需指针碰撞，但**可用内存缩水**。

**Appel 式回收**（HotSpot 新生代的标准做法）：不是对半分，而是 **Eden : Survivor0 : Survivor1 = 8 : 1 : 1**（`-XX:SurvivorRatio=8`，默认值）：

```mermaid
flowchart LR
    subgraph Before["回收前"]
        E1["Eden（8/10）<br/>新对象 + 垃圾"]
        S0["From（1/10）<br/>上轮幸存者"]
        S1["To（1/10）<br/>空闲"]
    end
    subgraph After["回收后"]
        E2["Eden<br/>已清空"]
        S0b["From<br/>已清空（角色互换为 To）"]
        S1b["To（1/10）<br/>Eden+From 的幸存者"]
    end
    E1 -->|"复制存活"| S1b
    S0 -->|"复制存活"| S1b
```

- 每次用 Eden + 一块 Survivor，回收时把两者的存活对象复制到另一块 Survivor，角色互换；
- **浪费的只有 10%**（一块 Survivor），而不是对半分的 50%——依据是弱分代假说：新生代绝大多数对象活不过第一轮（见第 6 章）；
- **Survivor 装不下怎么办？分配担保（promotion guarantee）**：存活对象直接晋升老年代。Minor GC 前会检查老年代可用空间是否大于新生代对象总量（或历次晋升的平均大小），不够则先触发 Full GC。JDK 6u24 后规则简化，不再依赖 `HandlePromotionFailure` 开关；
- 对象每熬过一次复制年龄 +1，达到 `-XX:MaxTenuringThreshold`（默认 15，年龄存在对象头 Mark Word 的 4 个 bit 里）晋升老年代；还有**动态年龄判定**：同龄对象总大小超过 Survivor 一半（`-XX:TargetSurvivorRatio=50`）时，该年龄及以上直接晋升。

### 5.3 标记-整理（Mark-Compact）

**机制**：标记存活对象后，把所有存活对象**向内存一端移动**，然后清理边界外的内存。无碎片、不浪费空间，但**移动对象必须同步更新所有指向它的引用**——这需要一致的内存视图，传统实现必须 STW。

老年代对象存活率高、复制成本大，适合整理而非复制（Serial Old、Parallel Old）。**并发移动**是现代收集器的突破点：ZGC/Shenandoah 靠加载屏障 + 转发指针让「移动与引用修正」并发进行，把整理的 STW 代价降到极低，见 [ZGC 与 Shenandoah](zgc-and-shenandoah.md)。

### 5.4 对比与「为什么没有最优算法」

| 算法 | 碎片 | 空间代价 | 移动成本 | 停顿特征 | 典型应用 |
| --- | --- | --- | --- | --- | --- |
| 标记-清除 | **有** | 无额外 | 不移动 | 清除可并发（CMS） | CMS 老年代 |
| 标记-复制 | 无 | **预留空闲区**（新生代 10%） | 复制存活对象，存活率高时成本爆炸 | 复制阶段 STW | 新生代、G1 的 Region 疏散 |
| 标记-整理 | 无 | 无额外 | **移动 + 全量更新引用** | 传统实现长 STW | 老年代（Serial Old/Parallel Old） |

**结论**：没有最优算法，因为三个目标互相冲突——**吞吐量**（少花 CPU）、**延迟**（短停顿）、**内存占用**（少预留）。复制算法用空间换无碎片与低延迟；整理算法省空间但付移动成本；清除算法省移动但留碎片。工程答案是**分代组合**：新生代朝生夕灭 → 复制划算；老年代存活率高 → 整理/清除划算。G1 更进一步：整体是标记-整理思想（Region 间疏散等价于复制），局部按 Region 收益挑选回收集——算法是手段，**分代与分区才是把代价摊到合适对象上的结构**。

---

## 6. 分代假说与跨代引用：记忆集与卡表

### 6.1 两条分代假说

**结论**：分代收集建立在两条经验假说上（是统计规律，不是定理）：

- **弱分代假说（Weak Generational Hypothesis）**：绝大多数对象朝生夕灭。→ 新生代用复制算法，每次只搬少量幸存者，回收频率高但单次便宜；
- **强分代假说（Strong Generational Hypothesis）**：熬过越多次 GC 的对象越难死。→ 老年代用整理/清除，回收频率低；对象按年龄晋升，避免把「老不死」反复复制。

**边界**：假说会被业务打破——大缓存、长生命周期集合让大量对象快速晋升，老年代膨胀、Full GC 频繁。此时调 GC 参数不如改对象生命周期设计（见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)）。

### 6.2 跨代引用问题：不能为收新生代扫全堆

**问题**：只收新生代时，老年代对象可能引用着新生代对象——这些引用也是根。难道每次 Minor GC 都遍历整个老年代找引用？那分代就白分了。

**结论**：跨代引用是**少数**（经验事实），用空间换时间——**记住「哪些地方可能有跨代引用」，回收时只查这些地方**。这就是记忆集。

### 6.3 记忆集（Remembered Set）与卡表（Card Table）

**记忆集是抽象概念**：记录「从非回收区域指向回收区域的引用」的集合，精度可粗可细（字长精度、对象精度、卡页精度）。**卡表是记忆集的一种具体实现**（卡页精度），G1 的 RSet 是另一种（更精细，细节归 [G1](g1-collector.md)）。

卡表机制（`CardTable`，`src/hotspot/share/gc/shared/cardTable.hpp/.cpp`，jdk25u 已核验）：

- 堆按 **512 字节**一个「卡页」（card）划分，卡表是一个 byte 数组，每个卡页对应一个字节：`clean_card = -1`、`dirty_card = 0`；
- 地址到卡表项的映射是纯移位：`byte_for(p) = &_byte_map_base[p >> card_shift]`（card_shift = 9）；
- 老年代对象引用字段被写入时，**写后屏障把该字段所在卡页标脏**；Minor GC 只扫脏卡页里的对象，找出其中指向新生代的引用当作根；
- 卡大小自 JDK 18 起可配（`-XX:GCCardSizeInBytes`，JDK-8272773 实现 / JDK-8277448 release note）：允许 128/256/512，64 位平台另允许 1024，**默认仍是 512**。更小的卡 → 定位更准、GC 扫描更少，但卡表更大、维护更贵。

```cpp
// 写后屏障的语义（简化）：field 是老年代对象中被写入的引用字段
CardValue* card = CardTable::byte_for(field);
*card = dirty_card;
// -XX:+UseCondCardMark 时改为：
// if (*card != dirty_card) *card = dirty_card;
```

**`-XX:+UseCondCardMark` 与伪共享**（默认关闭）：多线程同时写同一卡页覆盖的不同字段时，无条件写脏会让多核反复争夺同一缓存行（卡表一个字节一项，64 字节缓存行覆盖 64 个卡页）。先检查再写（conditional mark）让「已脏的卡不再写」，大幅减少缓存行失效——这是用一次读换一次写的优化，代价是已脏卡上的后续写入不再触发重复标脏（本来也不需要）。缓存行与伪共享的完整机制见 [存储层次与 CPU 缓存](../../../computer-fundamentals/storage-hierarchy-and-cache.md)。

### 6.4 G1 的 post-write barrier 与 refinement（细节归 G1 篇）

G1 的写后屏障不直接改全局卡表，而是把脏卡记入线程本地的 **dirty card queue**（`G1DirtyCardQueueSet`），再由 **refinement 线程**（`G1ConcurrentRefine`，`src/hotspot/share/gc/g1/g1ConcurrentRefine.hpp`，jdk25u 已核验）并发地把脏卡「精炼」成各 Region 的 RSet 条目：

- 类注释原文：*"Mutator threads produce dirty cards, which need to be examined for updates to the remembered sets (refinement)"*；
- 专用（dedicated）线程 + mutator 自助精炼两条路：`-XX:G1ConcRefinementThreads=0`（默认）表示由 ergonomics 决定并发 refinement 线程数（实际取 `ParallelGCThreads` 量级）；线程跟不上时 mutator 才被迫在写屏障里自助 refine（只有显式传非默认的 0 才意味着不启用专用线程）；
- 目标是让 GC 开始时积压的脏卡能在停顿预算（`-XX:G1RSetUpdatingPauseTimePercent`）内处理完。

**为什么要多这一层？** 直接改全局卡表/RSet 会有跨线程竞争；队列化把「记录」与「加工」解耦，写屏障只做 O(1) 入队，重活摊给并发线程。RSet 的结构、并发标记与 Mixed GC 的完整流程见 [G1](g1-collector.md)。

---

## 7. 安全点与 STW

### 7.1 为什么 GC 必须在安全点：OopMap

**结论**：GC 要枚举根，必须知道**栈上和寄存器里哪些位置是对象引用**——这个信息记录在 **OopMap** 里，而 OopMap 只在特定位置（安全点）生成且保证一致。线程只有跑到安全点，GC 才能精确、安全地扫描它的栈。

机制：

- 解释器与 JIT（C1/C2）在生成代码时，为每个安全点位置记录一份 OopMap：「此刻栈帧偏移 X、寄存器 Y 里是 oop」。HotSpot 是**准确式 GC**（accurate GC），靠 OopMap 区分引用与裸数值，而不是保守地把每个字都当引用猜；
- OopMap 相关结构在 `src/hotspot/share/compiler/oopMap.hpp`（`OopMap` / `OopMapSet`）；
- 如果在任意指令处都能停，就要为每条指令维护引用位置信息——空间与生成成本都不可接受。**安全点是「引用状态可精确描述的位置」与「停顿响应速度」之间的折中**。

这也回答了「GC Roots 为什么包含栈局部变量」：不是 GC 认识 Java 语义，而是**安全点上的 OopMap 告诉它哪些槽位是引用**。

### 7.2 安全点位置与 counted loop 问题

**安全点设在哪**：方法调用、循环回跳（backedge）、异常跳转——**不是每条指令**。原则是「执行流可能长时间停留的地方要有，短暂经过的地方不必有」。

**counted loop 的历史坑**（JDK 8/9 时代最经典的长停顿来源）：

- C2 把「int 索引、步长固定、边界已知」的循环识别为 **counted loop**，认为它「很快会结束」，**优化掉循环内的安全点轮询**以榨取性能；
- 一旦循环次数巨大（如 `for (int i = 0; i < Integer.MAX_VALUE; i++)`），线程长时间到不了安全点，**其他所有线程都在等它**——GC 本身只要 20ms，STW 总时长却超过 1 秒；
- **long 计数循环历史上反而安全**：C2 不把它识别为 counted loop，安全点轮询得以保留。所以老代码的 workaround 是「把 int 索引改成 long」——注意方向别记反：**被优化掉安全点的是 int 循环，不是 long 循环**。

```java
// JDK 8/9 + 未开 UseCountedLoopSafepoints：可能长时间不进安全点
for (int i = 0; i < Integer.MAX_VALUE; i++) { sum += data[i & mask]; }

// 历史 workaround：long 索引不被识别为 counted loop，保留安全点
for (long i = 0; i < Integer.MAX_VALUE; i++) { sum += data[(int)(i & mask)]; }
```

**修复：loop strip mining（JDK 10 引入）**。`-XX:+UseCountedLoopSafepoints` 把长计数循环拆成「外层循环（带安全点轮询）+ 内层循环（不带）」，每 `LoopStripMiningIter` 次迭代（默认 1000）进一次安全点——既保住循环优化，又给停顿响应兜底。

**版本归属（jdk25u `g1Arguments.cpp` 已核验，注意是按收集器分的）**：

| 收集器 | UseCountedLoopSafepoints 默认 | LoopStripMiningIter 默认 |
| --- | --- | --- |
| G1 / ZGC / Shenandoah | **true**（G1 在 `G1Arguments::initialize` 中显式设置） | 1000 |
| Parallel / Serial | **false**（吞吐优先，不为轮询付税） | 0（不 strip mine） |

所以「JDK 10+ 默认开启」只对 G1 等低延迟收集器成立；**用 Parallel/Serial 时这个坑在 JDK 25 依然存在**，需要手动 `-XX:+UseCountedLoopSafepoints`。JIT 侧的循环优化全貌见 [JIT 编译与优化](jit-compilation-and-optimizations.md)。

### 7.3 轮询机制：polling page 与 SafepointSynchronize

**结论**：线程不是被「杀停」的，而是**主动轮询**一个标志位，发现「该进安全点了」就自己阻塞。HotSpot 用「让一个内存页不可读」的技巧把轮询成本压到一条指令。

机制（`SafepointMechanism`，`src/hotspot/share/runtime/safepointMechanism.hpp`；`SafepointSynchronize`，`src/hotspot/share/runtime/safepoint.cpp`，jdk25u 已核验）：

- 每个 JavaThread 有本地 `ThreadData`：`_polling_word` 与 `_polling_page`。JIT 代码在安全点位置插入一条**对 polling page 的读指令**（或 poll word 的测试）；
- 平时页可读，这条指令几乎零成本；要进安全点时，VM 线程 `SafepointMechanism::arm_local_poll` 把页设为不可读（或置位 poll word）——线程下一次轮询**触发缺页/测试命中**，陷入 `SafepointSynchronize::block()` 阻塞；
- `SafepointSynchronize::begin()`（仅 VM 线程执行）的骨架：持 `Threads_lock` → `arm_safepoint()`（推进 safepoint 计数器、逐线程 arm 本地 poll）→ `synchronize_threads()` 轮询等待所有线程就位（`back_off` 先纳秒级自旋后毫秒级睡眠）→ 全部就位后执行 VM 操作 → `end()` 解除武装、唤醒线程；
- **哪些线程算「已就位」**（`safepoint_safe_with`，源码注释已核验）：`_thread_blocked`（阻塞中，栈已可 walk）直接算安全；`_thread_in_native`（执行 native 代码）只要没有 Java 栈帧或栈可 walk 也算安全——**VM 不等 native 线程**，它返回 Java 时再检查；解释执行与编译执行的线程必须自己跑到轮询点。

```mermaid
sequenceDiagram
    participant VM as VM 线程
    participant T1 as 用户线程 1
    participant T2 as 用户线程 2
    VM->>VM: SafepointSynchronize::begin()<br/>arm 各线程本地 poll
    T1->>T1: 执行到安全点，轮询命中 → block()
    T2->>T2: 还在长循环里…（TTSP 的主要来源）
    VM->>VM: synchronize_threads() 等待
    T2->>T2: 终于到安全点 → block()
    VM->>VM: 全部就位，执行 GC 等 VM 操作
    VM->>T1: end()：disarm + 唤醒
    VM->>T2: end()：disarm + 唤醒
```

### 7.4 安全区域（Safe Region）

**结论**：线程处于 Sleep/Blocked 状态时不可能跑到安全点，不能干等——这段「引用关系不变、GC 随时可以动手」的区间叫**安全区域**。HotSpot 的实现就是 7.3 的线程状态判定：`_thread_blocked` 的线程被视为已就位。线程被唤醒、要离开阻塞状态时，必须先检查当前是否有安全点正在进行，有就等到安全点结束再继续——**进安全区域免检，出安全区域要补检**。

### 7.5 TTSP 排查：GC 不慢，是等得慢

**TTSP（Time To Safepoint）**：从发起安全点请求到所有线程就位的耗时。GC 日志里的「GC 耗时」只是「At safepoint」部分，**用户感受到的停顿 = TTSP + GC 工作时间**。

观察与定位（JDK 11+ 统一日志；JDK 8 用 `-XX:+PrintSafepointStatistics`，已废弃）：

```bash
# 观察每次安全点的总耗时与到达耗时
java -Xlog:safepoint -jar app.jar
# 日志形如（JDK 17+ 格式）：
# [info][safepoint] Safepoint "G1CollectForAllocation", Time since last: ... ns,
#   Reaching safepoint: 143638100 ns, At safepoint: 22423000 ns, Total: 166061100 ns
#   ↑ Reaching safepoint 就是 TTSP：143ms 等线程，GC 本身才 22ms

# 找出是哪个线程拖后腿（超时打印未就位线程的栈）
java -XX:+SafepointTimeout -XX:SafepointTimeoutDelay=1000 -Xlog:safepoint -jar app.jar
```

常见元凶与对策：

| 元凶 | 特征 | 对策 |
| --- | --- | --- |
| int 长计数循环（Parallel/Serial 或 JDK 8） | 单线程 CPU 满、其他线程干等 | 升级 JDK 10+ 用 G1；或 `-XX:+UseCountedLoopSafepoints`；或改 long 索引 |
| 大数组复制/填充（`System.arraycopy`、`Arrays.fill`） | intrinsic 执行期间无安全点 | 拆小批次 |
| 频繁 JNI 长调用 | native 返回时才检查 | 缩短单次 native 执行 |
| 内存换页/缺页（进程被 swap） | Reaching 时间抖动巨大且无规律 | 关 swap、`-XX:+AlwaysPreTouch`，见 [虚拟内存与分页](../../../operating-system/virtual-memory-and-paging.md) |

完整工具链（JFR、async-profiler 的 safepoint 分析等）见 [性能工具与排障](performance-tools-and-troubleshooting.md)。

### 7.6 STW 的本质与「不是所有操作都要全局停」

**STW 的本质**：所有 Java 线程停在各自的安全点上，引用图冻结，VM 线程（与并行的 GC 工作线程）独占一致视图做根枚举、对象移动等「不能被打断」的操作。**停顿期间用户代码一行都不执行**——这是「并发收集器」也逃不掉的部分，区别只在停多久。

**资深加分点**：JDK 10 的 **JEP 312（Thread-Local Handshakes）** 让 VM 可以**只停单个线程**执行操作（如栈采样、去优化），不必发起全局安全点。`SafepointMechanism` 的 poll word 同时编码 handshake 请求与 ZGC 的 stack watermark（`compute_poll_word(bool armed, uintptr_t stack_watermark)`，jdk25u 已核验）——安全点机制从「全局广播」演进为「可寻址到线程」，这是低延迟收集器能把根扫描也摊薄的基础设施。

---

## 8. GC 术语与分类

### 8.1 Minor / Major / Full / Mixed

**结论**：这套术语是**历史口径**，不同收集器含义不完全一致，面试要按「范围 + 收集器」答，别背死定义。

| 术语 | 回收范围 | 典型语境 | 常见触发条件 |
| --- | --- | --- | --- |
| Minor GC / Young GC | 仅新生代 | Serial/ParNew/Parallel Scavenge/G1 | Eden 分配失败（满了） |
| Major GC | 常指**仅老年代** | CMS 语境（CMS 的老年代并发回收常被叫 Major GC） | 老年代占用达到阈值（如 `CMSInitiatingOccupancyFraction`） |
| Full GC | **整堆 + 方法区** | Serial Old/Parallel Old/G1 兜底 | `System.gc()`（建议）、老年代空间不足、晋升失败/分配担保失败、元空间不足、CMS concurrent mode failure |
| Mixed GC | 新生代 + **部分**老年代 Region | **G1 特有** | 并发标记完成后，按 IHOP（`InitiatingHeapOccupancyPercent`，默认 45%）与收益挑选 Region |

三个实践注记：

- **Major 与 Full 经常混用**，很多资料把老年代回收统称 Major GC。严谨说法：Major 侧重「老年代」，Full 侧重「整堆 + 方法区」；HotSpot 日志里没有「Major GC」字样，G1 打的是 `Pause Young (Normal)/(Mixed)` 与 `Pause Full`；
- G1 的 Full GC 是**兜底失败路径**（并发回收赶不上分配速度），JDK 10 起已并行化（JEP 307），但仍是长停顿，调优目标就是避免它；
- 各收集器的触发细节与调优见 [经典收集器与 CMS](classic-collectors-and-cms.md)、[G1](g1-collector.md)、[GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

### 8.2 STW vs 并发（concurrent）vs 并行（parallel）

**结论**：三个词描述的是不同维度——**并发是 GC 与用户线程的关系，并行是 GC 内部线程的关系，STW 是用户线程的状态**。

| 术语 | 含义 | 例子 |
| --- | --- | --- |
| Stop-The-World | 所有用户线程暂停，GC 独占 | Serial/Parallel 的整个回收过程；G1 的疏散暂停 |
| 并发（concurrent） | GC 线程与用户线程**同时段运行**（单核靠时间片也能并发） | CMS 并发标记/清除、G1 并发标记、ZGC 几乎全程 |
| 并行（parallel） | **多条 GC 线程同一时刻一起干活**（需多核） | Parallel Scavenge 的多线程回收、G1 暂停内的并行工作线程 |

组合起来看收集器定位：Serial = 单线程 STW；Parallel = 多线程 STW（吞吐优先）；CMS/G1 = 并发标记 + STW 收尾（平衡）；ZGC/Shenandoah = 几乎全并发（延迟优先）。**「并发收集器没有停顿」是错误说法**——初始标记、最终标记、根扫描等阶段仍要 STW，只是短。

---

## 9. 边界与代价：GC 不能做什么

### 9.1 GC 管不到的内存

| 内存 | 谁负责 | 说明 |
| --- | --- | --- |
| native 内存（JNI `malloc`、`Unsafe.allocateMemory`） | 程序员显式释放 | GC 完全不知情；泄漏只能靠 NMT（`-XX:NativeMemoryTracking`）与系统工具排查 |
| 直接内存（`ByteBuffer.allocateDirect`） | **Cleaner 间接释放** | `DirectByteBuffer` 对象在堆上，注册了 Cleaner；堆外内存的释放绑定在「堆上壳对象被回收」这件事上——**壳对象迟迟不回收，堆外内存就一直占着**，`-XX:MaxDirectMemorySize` 超限照样 OOM |
| 栈帧、PC | 线程生命周期 | 见 1.1 |
| 元空间 | 类卸载条件苛刻 | 动态生成类的框架（CGLIB、Groovy）要警惕 ClassLoader 泄漏导致元空间只涨不降 |

**推论**：堆外资源（文件句柄、socket、native 句柄）绝不能等 GC——显式 `close()` 是第一选择，Cleaner 是兜底（见 3.7）。

### 9.2 软引用缓存为什么不是好缓存

**结论**：软引用缓存把「淘汰策略」外包给了 GC，而 GC 的目标是内存安全，不是缓存命中率。与手写 LRU 对比：

| 维度 | 软引用缓存 | LinkedHashMap LRU / Caffeine |
| --- | --- | --- |
| 容量控制 | **无上限**，堆填满才清 | 明确 maximumSize，可预测 |
| 淘汰粒度 | 内存压力下**批量清除**（可能全清） | 逐条淘汰最久未用 |
| 时机 | GC 决定，大堆下长期不清（默认 1000ms/MB × 空闲 MB） | 每次访问/写入即时维护 |
| 副作用 | 填满堆 → 频繁 Full GC → 吞吐崩塌（JDK-6912889） | 无 GC 副作用 |
| 命中率统计 | 无 | 可统计、可监控 |

LRU 的手写实现（accessOrder + removeEldestEntry）见 [LinkedHashMap 与 LRU](../collections/linkedhashmap-and-lru.md)；生产缓存优先 Caffeine 这类有界、可观测的库。**软引用适合的是「丢了无所谓、重建便宜」的附属数据**（如反射元数据的二级缓存），不是主缓存。

### 9.3 finalize 为什么被废弃（JEP 421）

四宗罪，面试按这个顺序答：

1. **不确定性**：执行时机、执行线程都不保证，FinalizerThread 优先级低，积压时对象迟迟不回收，甚至拖出 OOM；
2. **复活对象**：finalize 里 `this` 外泄让「判死」可被推翻（见 2.4），破坏 GC 与编译器对对象生命周期的假设；
3. **拖慢回收**：覆写 finalize 的对象要经过 F-Queue + 至少两轮标记才能回收，分配与回收路径都变贵；
4. **安全问题**：构造器抛异常时，恶意子类仍可能通过 finalize 拿到「半构造」对象（finalize attack）。

替代路线：**显式 close（AutoCloseable + try-with-resources）> Cleaner 兜底 > 什么都不写**。JDK 25 默认仍运行 finalize（兼容存量代码），但新代码写 finalize 会在编译期收到 deprecation for removal 警告；迁移期可用 `--finalization=disabled` 做兼容性测试（见 2.4）。

### 9.4 选型视角：什么时候不该指望 GC

- **延迟敏感服务**：先选对收集器（G1 起步，亚毫秒级诉求上 ZGC），再谈调参；但**分配速率失控时任何收集器都救不了**——先降分配（对象池要谨慎，见下），再调 GC；
- **不要对象池化一切**：HotSpot FAQ 明确反对给普通对象建池——池让对象活得更久、晋升更快，反而加重 GC；分代 GC 对「朝生夕灭」的对象几乎免费；
- **堆外资源**：GC 管不到，显式管理（9.1）；
- **调优是最后手段**：默认参数 + 合理堆大小能解决大多数问题；动参数前先用 GC 日志与 JFR 定位瓶颈，完整方法论见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

---

## 10. 高频追问集

**Q1：JVM 为什么不用引用计数？**
期望答案：循环引用无解（需额外环检测）；每次赋值维护计数器的持续开销与缓存竞争；与分代/并发标记的「快照」视角不兼容。Python/COM 用引用计数是因为它们愿意为及时释放另付代价（循环 GC / weak_ptr）。

**Q2：GC Roots 有哪些？为什么栈局部变量算根？**
期望答案：栈帧引用、静态属性、常量、JNI 引用、JVM 内部引用（基本类型 Class/常驻异常/系统类加载器）、synchronized 持有的对象、JVMTI/JFR 等持有的引用，外加局部回收时的跨代引用。「栈局部变量算根」的实现依据是安全点上的 OopMap——GC 靠它知道哪些槽位是引用，而不是理解 Java 语义。

**Q3：不可达对象一定被回收吗？**
期望答案：不一定。覆写了 finalize 且未执行过的对象进 F-Queue，finalize 中可自救一次（重新挂到可达引用）；且回收时机由 GC 决定。JDK 18 起 finalization 被 deprecate for removal（JEP 421），JDK 25 默认仍启用，新代码用 Cleaner/close。

**Q4：四种引用的区别与场景？**
期望答案：强（可达就不收，OOM 也不收）、软（内存不足才收，OOM 前保证清完，做内存敏感缓存但有陷阱）、弱（下次 GC 必收，WeakHashMap/ThreadLocalMap key）、虚（get 永远 null，只做回收通知，Cleaner 底层）。强弱说的是对 referent 可达性的贡献，Reference 对象本身都是普通强可达对象。

**Q5：软引用什么时候被回收？**
期望答案：规范只保证 OOM 前清完，不保证顺序。HotSpot 策略：存活间隔 ≈ 空闲堆 MB × SoftRefLRUPolicyMSPerMB（默认 1000ms/MB），timestamp 落后 clock 超过间隔才清；get() 刷新 timestamp 实现 LRU 倾向；Server VM 按 -Xmx 算空闲，堆越大活得越久。

**Q6：三色标记「对象消失」的两个条件？**
期望答案：① 黑色对象新增指向白色对象的引用；② 灰色对象到该白色对象的路径全部被删除。两者同时满足才漏标。增量更新破坏①（记录新增引用，remark 重扫），SATB 破坏②（写前屏障记录被删旧值，按快照存活）。

**Q7：SATB 和增量更新谁浮动垃圾多？为什么 G1 还选 SATB？**
期望答案：SATB 多——快照后死亡的对象本轮一律保留。G1 选它是为可预测停顿：重扫成本从 remark 挪到并发阶段，停顿更短；多占的内存靠后续 Mixed GC 按收益回收。

**Q8：GC 写屏障和 volatile 的内存屏障是一回事吗？**
期望答案：不是。GC 屏障是引用读写前后插入的软件代码（维护 SATB/卡表等着色不变式）；内存屏障是 CPU 级 fence，管重排与可见性。中文同名，机制完全不同。

**Q9：新生代为什么用复制算法？8:1:1 浪费多少？Survivor 装不下怎么办？**
期望答案：弱分代假说下幸存者极少，复制成本远低于整理；Appel 式 Eden: S0:S1 = 8:1:1，只浪费 10%（一块 Survivor）。装不下走分配担保直接晋升老年代；Minor GC 前检查老年代空间，不足先 Full GC。年龄到 MaxTenuringThreshold（默认 15）或动态年龄判定也会晋升。

**Q10：卡表解决什么问题？为什么是 512 字节？UseCondCardMark 干嘛的？**
期望答案：避免 Minor GC 扫全堆找跨代引用——写后屏障把老年代被修改引用所在的 512 字节卡页标脏，GC 只扫脏卡。512 是默认卡大小（JDK 18 起可经 GCCardSizeInBytes 配置）。UseCondCardMark 先查再写，避免多线程反复写脏同一缓存行造成伪共享。

**Q11：counted loop 为什么曾导致长 STW？怎么修？**
期望答案：C2 把 int 计数循环当「短循环」优化掉安全点轮询，超长循环让一个线程迟迟不进安全点，全体线程等它（TTSP 长）。long 循环不被识别为 counted loop 反而保留轮询（老 workaround）。JDK 10 起 loop strip mining：G1/ZGC/Shenandoah 默认开 UseCountedLoopSafepoints，每 1000 次迭代一个安全点；Parallel/Serial 默认仍关，需手动开。

**Q12：TTSP 长怎么排查？**
期望答案：`-Xlog:safepoint` 看 Reaching safepoint 与 At safepoint 的拆分；`-XX:+SafepointTimeout -XX:SafepointTimeoutDelay=N` 打印超时未就位线程的栈。常见元凶：int 长循环、大数组 intrinsic、长 JNI、swap 缺页。

**Q13：Minor/Major/Full/Mixed 的区别？**
期望答案：按范围答——新生代/老年代（CMS 语境）/整堆+方法区/G1 的新生代+部分老年代 Region。术语是历史口径，HotSpot 日志只有 Young/Mixed/Full；G1 Full GC 是兜底失败路径。

**Q14：Cleaner 和 finalize 的本质区别？用 Cleaner 要注意什么？**
期望答案：Cleaner 基于虚引用，清理动作拿不到对象（无复活）、独立线程执行、可显式 clean() 且幂等。两个铁律：清理动作不能引用对象自身（用 static 类）；显式 close 优先，Cleaner 只兜底。方法执行期间防提前清理用 Reference.reachabilityFence。

---

## 11. 参考资料

官方文档与 JEP（本文版本归属均已对照核验）：

- JEP 421: Deprecate Finalization for Removal（JDK 18，`--finalization=disabled` 选项与路线图）：<https://openjdk.org/jeps/421>
- JEP 312: Thread-Local Handshakes（JDK 10）：<https://openjdk.org/jeps/312>
- JEP 363: Remove the Concurrent Mark Sweep (CMS) Collector（JDK 14）：<https://openjdk.org/jeps/363>
- JEP 248: Make G1 the Default Garbage Collector（JDK 9）：<https://openjdk.org/jeps/248>
- JEP 307: Parallel Full GC for G1（JDK 10）：<https://openjdk.org/jeps/307>
- Oracle HotSpot GC Tuning Guide（JDK 25，软引用策略、SurvivorRatio、MaxTenuringThreshold 等默认值）：<https://docs.oracle.com/en/java/javase/25/gctuning/>
- Oracle JDK 25 java 命令手册（`--finalization` 等选项）：<https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html>
- `java.lang.ref` 包 javadoc（JDK 25，四种引用与 ReferenceQueue 契约）：<https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/package-summary.html>
- JDK-8272773（实现：Investigate making card table size configurable）/ JDK-8277448（Release Note: Configurable Card Table Card Size）：JDK 18 起 `-XX:GCCardSizeInBytes` 可配，默认仍 512 字节。Release note：<https://bugs.java.com/bugdatabase/view_bug?bug_id=8277448>
- JDK-6912889: SoftReferences cause worst-case garbage collection（软引用缓存的最坏场景）：<https://bugs.openjdk.org/browse/JDK-6912889>

源码锚点（OpenJDK jdk25u，<https://github.com/openjdk/jdk25u>）：

- Java 侧：`SoftReference#get`（clock/timestamp）、`Reference#processPendingReferences` / `Reference.ReferenceHandler#run` / `Reference#reachabilityFence`、`PhantomReference#get`、`java.lang.ref.Cleaner#register`、`jdk.internal.ref.CleanerImpl#run` / `CleanerImpl.PhantomCleanableRef`、`java.lang.ref.Finalizer`
- HotSpot 侧：`G1RootProcessor::process_strong_roots` / `::process_all_roots` / `::evacuate_roots`（`src/hotspot/share/gc/g1/g1RootProcessor.hpp`）、`OopStorage`（`src/hotspot/share/gc/shared/oopStorage.hpp`）、`ReferenceProcessor::process_discovered_references` / `::_soft_ref_timestamp_clock`（`src/hotspot/share/gc/shared/referenceProcessor.hpp`，策略在 `referencePolicy.hpp`）、`G1BarrierSet::write_ref_field_pre` / `::write_ref_field_post`（`src/hotspot/share/gc/g1/g1BarrierSet.hpp`）、`G1ConcurrentRefine`（`src/hotspot/share/gc/g1/g1ConcurrentRefine.hpp`）、`CardTable::byte_for` / `::initialize_card_size`（`src/hotspot/share/gc/shared/cardTable.hpp/.cpp`）、`SafepointSynchronize::begin` / `::end`（`src/hotspot/share/runtime/safepoint.cpp`）、`SafepointMechanism::arm_local_poll` / `::should_process`（`src/hotspot/share/runtime/safepointMechanism.hpp`）、`G1Arguments::initialize`（counted loop 默认值，`src/hotspot/share/gc/g1/g1Arguments.cpp`）、`OopMap` / `OopMapSet`（`src/hotspot/share/compiler/oopMap.hpp`）

**未验证项说明**：`Universe::oops_do`、`ObjectSynchronizer`、`StringTable`、`JNIHandles` 的具体方法签名未逐一抓取核验（文件路径与职责为 HotSpot 长期稳定结构）；JDK 8 虚引用需手动 clear 的历史行为来自旧版文档口径；「Parallel/Serial 默认关闭 UseCountedLoopSafepoints」经 jdk25u `g1Arguments.cpp`（G1 侧显式开启）与 JDK 21 PrintFlagsFinal 实测资料交叉印证，未直接抓取 c2_globals.hpp 的默认值声明。文中四个可运行示例（SoftCacheDemo/WeakDemo/PhantomWatchDemo/CleanerDemo）已在本地 OpenJDK 23 编译运行验证（`java.lang.ref` API 自 JDK 9 起稳定），未在 JDK 25 上复核；SoftCacheDemo 的清除行为在 `-Xmx16m` 下实测可复现。

兄弟专题：[内存区域与对象布局](memory-areas-and-object-layout.md)、[经典收集器与 CMS](classic-collectors-and-cms.md)、[G1](g1-collector.md)、[ZGC 与 Shenandoah](zgc-and-shenandoah.md)、[GC 调优与内存问题](gc-tuning-and-memory-issues.md)、[性能工具与排障](performance-tools-and-troubleshooting.md)、[JIT 编译与优化](jit-compilation-and-optimizations.md)、[ThreadLocal](../concurrency/threadlocal.md)、[JMM 与 volatile](../concurrency/jmm-and-volatile.md)、[LinkedHashMap 与 LRU](../collections/linkedhashmap-and-lru.md)、[存储层次与 CPU 缓存](../../../computer-fundamentals/storage-hierarchy-and-cache.md)

---

## 附：一页速记

**判活**
1. GC 收堆与元空间（类卸载），不收栈/PC；手动管理的悬垂指针/双重释放/泄漏被自动化消灭，代价是 STW、CPU、内存、不确定性。
2. 引用计数死于循环引用；可达性分析从 GC Roots 出发，环上无根可达整环回收。
3. GC Roots：栈引用、静态属性、常量、JNI、JVM 内部引用、synchronized 持有对象、JVMTI/JFR 引用、跨代引用（临时）。
4. 不可达 ≠ 立即回收：两次标记 + finalize 一次自救；JEP 421（JDK 18）废弃 finalize，JDK 25 默认仍启用，选项是 `--finalization=disabled`。

**引用**
5. 强（OOM 也不收）→ 软（内存不足才收，1000ms/MB × 空闲 MB）→ 弱（下次 GC 必收）→ 虚（get 永远 null，只收死亡通知）。
6. GC 清除 → pending 链表（discovered 串联）→ ReferenceHandler 线程 → 用户 ReferenceQueue；处理顺序软→弱→Final→虚。
7. Cleaner（JDK 9+）= 虚引用 + 独立线程；清理动作不能引用对象自身；显式 close 优先，reachabilityFence 防提前清理。

**并发标记**
8. 三色：白（未访问）灰（扫一半）黑（扫完不再看）。漏标两条件：黑新增指白 + 灰到白路径全断。
9. 增量更新（CMS）破坏条件①，remark 重扫、停顿长；SATB（G1/Shenandoah）破坏条件②，写前屏障记旧值、浮动垃圾多。
10. GC 屏障是插入的代码，JMM 内存屏障是 CPU fence，两回事。ZGC 走加载屏障 + 着色指针。

**算法与分代**
11. 清除有碎片；复制无碎片但预留空间（Appel 8:1:1 浪费 10%，装不下靠分配担保晋升）；整理无碎片但移动要 STW 更新引用。没有最优，只有分代组合。
12. 弱分代假说 → 新生代复制；强分代假说 → 老年代整理。跨代引用靠记忆集，卡表是其卡页精度实现：512B 卡页、写后屏障标脏、UseCondCardMark 防伪共享。

**安全点**
13. OopMap 只在安全点一致 → GC 必须等线程到安全点；位置在方法调用/循环回跳/异常跳转。
14. int counted loop 曾被 C2 优化掉轮询 → 长 TTSP；JDK 10 loop strip mining，G1/ZGC/Shenandoah 默认开（每 1000 次一个安全点），Parallel/Serial 默认关。
15. 轮询靠 polling page 不可读触发；blocked/native 线程算安全区域；STW = TTSP + GC 工作时间，`-Xlog:safepoint` 拆开看。

**术语与边界**
16. Minor（新生代）/ Major（老年代，CMS 口径）/ Full（整堆+方法区）/ Mixed（G1 特有）；并发 = GC 与用户线程同跑，并行 = 多条 GC 线程同跑。
17. GC 管不到 native/直接内存（靠 Cleaner）、管不了逻辑泄漏；软引用不是好缓存（无上限、批量清、诱发 Full GC），LRU/Caffeine 才是。

**一句话**
> GC 不是「自动免费」，而是一笔用停顿、CPU 与内存换来的交易——看懂可达性、三色、分代与安全点这四张账单，才知道每个收集器在替你省什么、又在收你什么。
