# 运行时内存区域与对象布局：堆栈元空间、对象创建与 TLAB、对象头与压缩指针

> 一句话概括：JVM 把内存划成「线程私有（PC / 虚拟机栈 / 本地方法栈）+ 线程共享（堆 / 方法区）」，方法区从 PermGen 演进到 Metaspace、字符串常量池搬进堆、对象头靠压缩指针省下 4 字节——本文讲清每一块内存**放什么、怎么分配、对象在里头长什么样、在哪里会溢出**，以及 JDK 25 紧凑对象头对布局的冲击。

预计阅读时间：大约 75 分钟

所属主题：[JVM 常见面试题总结](summary.md)

**版本基线**：以 **JDK 25 LTS**（HotSpot，OpenJDK `jdk25u` 仓库）为基线。Java 侧源码锚点用 `类名#方法名`；HotSpot C++ 侧用 `类名::方法名` 并给出 `src/hotspot/share/...` 文件路径；与 JDK 8/11/17/21 的差异单独注明。本机无 JDK 25 运行环境，凡「实测输出」均在 **JDK 23.0.2（arm64）** 上取得并标注版本；源码锚点与 JEP 归属已对照 `openjdk/jdk25u` 源码、openjdk.org/jeps 与 docs.oracle.com 核验。锁升级 / JMM 的并发语义细节归 [并发主题](../concurrency/summary.md)，本文只从 JVM 内存视角讲并交叉链接。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1、2.4、3.1、4.1、4.4、7 | 五大区域放什么、intern 判断题、对象创建五步、`new Object()` 为什么 16 字节、四类溢出怎么分 |
| 中级（1~3 年） | 1.4、2.2~2.3、3.3~3.6、4.2~4.3、6.1~6.2 | Metaspace 为什么搬本地内存、StringTable 弱引用、TLAB 分配源码、mark word 位布局、压缩指针 32GB、直接内存回收链路 |
| 高级（3 年+） | 3.4、3.6、4.3、5、6.3~6.4、7 | `MemAllocator::finish` 的 release store、TLAB refill/waste 权衡、narrow oop 四种解码模式、紧凑对象头边界、NMT 排查 |
| 选型/架构 | 1.4、4.3、5、6.4、7 | 堆 >32GB 要不要关压缩指针、COH 收益与限制、直接内存预算与 `-Xmx` 的关系、容器内存怎么算 |

目录：

1. 运行时内存区域全景
2. 常量池三兄弟与 `String#intern`
3. 对象创建全流程与 TLAB
4. 对象内存布局：对象头、压缩指针与访问定位
5. 紧凑对象头（JEP 450 → 519）对布局的影响
6. 直接内存与堆外
7. 边界与代价：四类溢出区分
8. 高频追问集
9. 参考资料

---

## 1. 运行时内存区域全景

### 1.1 五大区域速查

**结论**：JVMS §2.5 把运行时数据区分为五块——**程序计数器、虚拟机栈、本地方法栈**线程私有，**堆、方法区**线程共享。「方法区」是规范概念，HotSpot 在 JDK 7 及以前用 **PermGen（永久代）** 实现、JDK 8 起用 **Metaspace（元空间）** 实现（JEP 122）。

| 区域 | 归属 | 放什么 | 溢出 / 异常 | 关键参数 |
| --- | --- | --- | --- | --- |
| 程序计数器 PC | 线程私有 | 当前字节码指令地址（native 方法时为 undefined） | **唯一不会 OOM** 的区域 | — |
| 虚拟机栈 VM Stack | 线程私有 | 栈帧（局部变量表、操作数栈、动态链接、返回地址） | `StackOverflowError`；线程过多时 native OOM | `-Xss` |
| 本地方法栈 | 线程私有 | native 方法调用的栈 | `StackOverflowError` | HotSpot 与虚拟机栈合一 |
| 堆 Heap | 线程共享 | 对象实例、数组（GC 主战场） | `OutOfMemoryError: Java heap space` | `-Xms` / `-Xmx` |
| 方法区 Method Area | 线程共享 | 类元数据（Klass）、运行时常量池、字段与方法元数据 | `OutOfMemoryError: Metaspace` | `-XX:MetaspaceSize` / `MaxMetaspaceSize` |

```mermaid
flowchart TB
    subgraph priv["线程私有（每线程一份）"]
        PC["程序计数器<br/>字节码地址"]
        VS["虚拟机栈 -Xss<br/>栈帧：局部变量表 / 操作数栈"]
        NS["本地方法栈<br/>（HotSpot 与虚拟机栈合一）"]
    end
    subgraph shared["线程共享"]
        HEAP["堆 -Xmx<br/>对象实例 / 数组<br/>StringTable（JDK7+）<br/>Class 镜像与静态变量（JDK8+）"]
        META["方法区（规范）<br/>JDK8+ = Metaspace（本地内存）<br/>Klass 元数据 / 运行时常量池"]
    end
    VS -->|"引用指向"| HEAP
    HEAP -->|"klass 指针"| META
    META -->|"java.lang.Class 镜像"| HEAP
```

**追问：静态变量放哪？** JDK 7 及以前静态变量随类元数据在 **PermGen**；JDK 8（JEP 122）起 `static` 字段随 `java.lang.Class` 镜像在**堆**，类的元数据（Klass）在 Metaspace。版本要细分：**JDK 7（RFE 6962931）只把 interned 字符串移出永久代放入堆**，Oracle JDK 7 文档未提静态变量；**类静态变量是 JDK 8（JEP 122）才搬堆**——JEP 122 原文「move interned Strings and class statics to the Java heap」。常见资料把「字符串池 + 静态变量」一并说成 JDK 7 移出，与 JEP 122 原文不符。

### 1.2 线程私有：PC、虚拟机栈、本地方法栈

**结论**：这三块随线程生灭，不需要 GC，也不存在线程间竞争。

- **程序计数器**：线程切换后能恢复到正确执行位置，靠的就是它。执行 Java 方法时记录字节码地址，执行 native 方法时值为 undefined。它是 JVMS 中**唯一没有规定任何 `OutOfMemoryError`** 的区域。
- **虚拟机栈**：每个方法调用压入一个**栈帧**，帧里是局部变量表（以 slot 为单位，`long`/`double` 占 2 slot）、操作数栈、动态链接、方法返回地址。栈深度超过 `-Xss` 限制抛 `StackOverflowError`；栈可动态扩展时若申请不到内存则抛 OOM。
- **本地方法栈**：为 native 方法服务，HotSpot 直接把它和虚拟机栈合二为一。

```java
// 栈溢出最小复现（JDK 23 实测：默认 -Xss 下约数千~上万层递归后抛出）
public class StackOverflowDemo {
    private static int depth = 0;
    private static void recurse() { depth++; recurse(); }
    public static void main(String[] args) {
        try { recurse(); }
        catch (StackOverflowError e) { System.out.println("SOE at depth=" + depth); }
    }
}
```

**边界与代价**：`-Xss` 是**每线程**的栈上限（Linux x64 默认约 1MB，平台相关）。调小 → 单线程能递归更深？不，是**更容易 SOE**，但同样内存能开更多线程；调大 → 递归更深，但线程数受限，狂建线程时先撞 native OOM（`unable to create native thread`）而非堆 OOM。线程栈是**本地内存**，不计入 `-Xmx`——这是「堆没满进程却被 OOM Killer 杀掉」的常见原因之一（见 6.4、[虚拟内存与分页](../../../operating-system/virtual-memory-and-paging.md)）。

**追问：`StackOverflowError` 和堆 OOM 怎么区分？** SOE 是**单线程栈深度**超限（递归 / 死循环调用），栈帧还在；堆 OOM 是**对象总量**超限。前者看调用栈深度，后者看 GC 日志与存活对象。虚拟线程（JDK 21+）的栈在**堆上**（StackChunk），其「栈溢出」语义与平台线程不同，见 [虚拟线程与结构化并发](../concurrency/virtual-threads.md)。

### 1.3 线程共享：堆与方法区

**堆**是 GC 管理的主区域，几乎所有对象实例与数组都在这里（逃逸分析后标量替换的例外见 [JIT 编译与优化](jit-compilation-and-optimizations.md)）。堆可再分代（Young/Old）或分区（G1 Region、ZGC Page），分代/分区细节归 [GC 基础与算法](gc-fundamentals-and-algorithms.md)、[G1](g1-collector.md)。

**方法区**是规范里的「逻辑区域」，存放已加载类的元数据（Klass）、运行时常量池、字段与方法元数据。注意两样常被误列进来的东西：**静态变量随 `java.lang.Class` 镜像在堆**（JDK 8+），**JIT 编译后的代码在 Code Cache**（见 6.4），都不在方法区。方法区和堆一样线程共享，但**不需要连续内存、可以选择不实现 GC**。HotSpot 对方法区的实现经历了 PermGen → Metaspace 的演进（1.4）。

### 1.4 方法区是规范，PermGen → Metaspace 是实现演进

**结论**：「方法区」是 JVMS 的抽象；PermGen 和 Metaspace 都是 HotSpot 对它的**具体实现**，二者不是并列概念。JDK 8（JEP 122）移除 PermGen，把类元数据搬进**本地内存**的 Metaspace。

| 维度 | PermGen（JDK 7 及以前） | Metaspace（JDK 8+） |
| --- | --- | --- |
| 内存位置 | **堆内**一块固定区域 | **本地内存**（native，堆外） |
| 大小上限 | `-XX:MaxPermSize`（默认很小，易 OOM） | `-XX:MaxMetaspaceSize`（**默认不限**，受本机内存约束） |
| 存什么 | 类元数据 + interned 字符串 + 静态变量 | **仅类元数据**（interned 字符串 JDK 7 入堆、静态变量 JDK 8 随 Class 镜像入堆） |
| 回收 | 随 Full GC，条件苛刻 | 类加载器死亡时释放其元数据块 |
| 调优痛点 | 大小难估，`OOM: PermGen space` 频发 | 基本免调，但仍可能 `OOM: Metaspace` |

**为什么搬本地内存**（JEP 122 动机，已核验）：

1. **PermGen 大小难定**：固定上限要么浪费要么 OOM，而类元数据量与应用的类加载行为强相关，难以预估；搬到本地内存后「受可用 native 内存限制，而非固定的 `MaxPermSize`」。
2. **简化 GC**：PermGen 与堆耦合，回收要搭 Full GC 的便车；元数据按类加载器分块管理，加载器死亡即可显式释放。
3. **JRockit 融合**：JRockit 本就没有永久代，这是 HotSpot/JRockit 收敛的一部分。

**关键参数**（默认值取自本机 JDK 23 `-XX:+PrintFlagsFinal`，平台相关）：

| 参数 | 默认 | 含义 |
| --- | --- | --- |
| `-XX:MetaspaceSize` | ≈21MB（本机 22020096） | **初始高水位线**：元数据用量达到它触发一次 Metadata GC 阈值回收，之后水位动态升降。**不是初始分配大小，更不是上限** |
| `-XX:MaxMetaspaceSize` | 不限（本机为 uint64 最大值） | 元空间上限，默认无上限 |
| `-XX:CompressedClassSpaceSize` | 1GB（本机 1073741824） | 压缩类指针空间（Metaspace 中专门放 Klass 的一段，见 4.3） |

**Klass 元数据与 `java.lang.Class` 镜像的关系**（高频追问）：

- HotSpot 里一个 Java 类对应**两份表示**：C++ 侧的 `InstanceKlass`（在 Metaspace，存字段/方法/继承关系等元数据）与堆上的 `java.lang.Class` **镜像对象**（mirror，Java 代码能拿到的那个 `Class`）。
- 二者双向引用：`InstanceKlass` 持有 `_java_mirror`（指向堆镜像的 oop）；镜像对象的 klass 指针指回 `InstanceKlass`。`java_lang_Class::as_Klass` 就是从镜像反查 Klass 的入口（在 `InstanceKlass::allocate_instance(oop java_class, TRAPS)` 重载里可见）。
- 所以「`Class` 对象在堆、类元数据在 Metaspace」——反射拿到的 `Class` 是堆对象，它背后真正的元数据在本地内存。

源码锚点：`src/hotspot/share/memory/metaspace.cpp`（`Metaspace::allocate`）、`src/hotspot/share/oops/instanceKlass.hpp/.cpp`（`InstanceKlass`、`_java_mirror`）、`src/hotspot/share/classfile/javaClasses.cpp`（`java_lang_Class::as_Klass`）。类加载与链接的完整流程见 [类加载与链接](class-loading-and-linking.md)。

**边界与代价**：Metaspace 默认无上限不等于不会 OOM——动态生成大量类（CGLIB、Groovy、JSP、反射代理、OSGi 反复加载）仍会撑爆 `MaxMetaspaceSize` 或本机内存，报 `OOM: Metaspace` / `Compressed class space`。容器里要把 Metaspace 算进总内存预算（6.4）。

---

## 2. 常量池三兄弟与 `String#intern`

### 2.1 三种常量池对比

**结论**：「常量池」有三个不同层次的东西，面试最容易混：

| 名称 | 存在位置 | 生命周期 | 内容 |
| --- | --- | --- | --- |
| class 文件常量池 | `.class` 文件里（磁盘） | 静态、编译期确定 | 字面量 + 符号引用（类/字段/方法名与描述符） |
| 运行时常量池 | 方法区（JDK 8+ = Metaspace） | 类加载后，**每类一个** | class 常量池加载进内存后的表示，符号引用可解析为直接引用 |
| 字符串常量池 StringTable | **JDK 6：PermGen；JDK 7+：堆** | 全局一份（JVM 级） |  interned 字符串的引用表（`ConcurrentHashTable`） |

**追问：运行时常量池和 StringTable 什么关系？** 运行时常量池里的字符串字面量（`CONSTANT_String`）在 `ldc` 解析时，会去 **StringTable** 里 intern 出对应的 `java.lang.String` 对象。前者是「每类的符号表」，后者是「全局字符串去重表」，不是一回事。

### 2.2 StringTable 位置演进与弱引用

**结论**：StringTable 在 **JDK 7 从 PermGen 搬到堆**，JDK 8（JEP 122）移除 PermGen 时确认 interned 字符串在堆。JDK 25 的 StringTable 是一张 `ConcurrentHashTable`，表项存的是 **`WeakHandle`（弱引用）**，字符串对象本身在堆。

源码证据（`src/hotspot/share/classfile/stringTable.cpp`，jdk25u）：

```cpp
typedef WeakHandle Value;                       // 表项是弱引用
static ConcurrentHashTable<StringTableConfig, mtSymbol>* _local_table;
// do_intern 中：
WeakHandle wh(_oop_storage, string_h);          // 对堆上 String 对象建弱引用
if (_local_table->insert(THREAD, lookup, wh, &rehash_warning)) { ... }
```

**边界与代价**：弱引用意味着——若一个 interned 字符串**没有任何强引用**（既不被业务持有，也不被任何类的运行时常量池解析引用），它是**可以被 GC 回收**的，表项随之清理（`clean_dead_entries`）。这与「常量池里的东西永不回收」的直觉相反。字面量通常被类的运行时常量池强引用着，所以一般不死；但纯运行时 `intern()` 出来又没人持有的字符串会死。

### 2.3 `intern` 语义：JDK 6 复制 vs JDK 7+ 存引用

**结论**：`String#intern` 的契约是「池里有 equals 相等的就返回池里那个，没有就把字符串入池并返回」。差异在**「入池」入的是什么**：

| 版本 | 池中没有时 | 后果 |
| --- | --- | --- |
| JDK 6 及以前 | **复制**一份字符串进 PermGen，返回副本 | 堆对象与池对象是**两个**对象 |
| JDK 7+ | 直接存**堆对象的引用**（不复制），返回该引用 | 堆对象与池对象可以是**同一个** |

源码证据（jdk25u `StringTable::do_intern` → `handle_from_wrapped_string`）：

```cpp
Handle StringTable::handle_from_wrapped_string(const StringWrapper& wrapped_str, TRAPS) {
  switch (wrapped_str.type) {
  case StringType::OopStr:
    return wrapped_str.oop_str;                 // 传入的堆 String 原样返回，不复制
  case StringType::UnicodeStr:
    return java_lang_String::create_from_unicode(...);  // 这些路径才新建对象
  ...
  }
}
```

`String#intern`（Java 侧）走的就是 `OopStr` 路径：把当前堆对象交给 `StringTable::intern(oop, TRAPS)`，查不到就把**这个对象本身**弱引用入池。JDK 6 的 PermGen 实现则是复制——这是判断题结果随版本翻转的根因。

### 2.4 经典 intern 判断题（JDK 23 实测）

```java
// 情形 A：先 intern，再取字面量
String s  = new String("a") + new String("b");  // 堆上产生 "ab"，此时池里没有 "ab"
s.intern();                                      // JDK7+：把 s 的引用入池
String s2 = "ab";                                // ldc 解析 → 命中池 → 返回 s
System.out.println(s == s2);                     // JDK 23 实测：true（JDK 6：false）

// 情形 B：先取字面量，再 intern（用 "cd" 避免与 A 的池状态串扰）
String t  = new String("c") + new String("d");  // 堆上 "cd"
String t2 = "cd";                                // ldc 先解析 → 池里新建一个 "cd" 对象
t.intern();                                      // 池里已有 → 返回池对象，t 不变
System.out.println(t == t2);                     // JDK 23 实测：false
```

本机 JDK 23.0.2 实测输出：

```text
case1 s==s2 : true
case2 t==t2 : false
```

**机制拆解**：

- `new String("a") + new String("b")` 在 JDK 9+ 经 `invokedynamic` + `StringConcatFactory` 生成一个**新堆对象** `"ab"`（JDK 8 是 `StringBuilder#toString`，同样新建），它**不在**池里；字面量 `"a"`、`"b"` 各自入池，但 `"ab"` 没有。
- 情形 A：`s.intern()` 时池里无 `"ab"` → 存 s 的引用 → 随后 `ldc "ab"` 命中 → `s2 == s`。**JDK 6 因为复制入池，`s2` 是 PermGen 副本，`s == s2` 为 false**。
- 情形 B：`ldc "cd"` 先执行，池里没有就**新建一个池对象**；之后 `t.intern()` 发现池里已有，返回池对象，`t` 仍是堆上那个 → `t != t2`。

**一个容易踩的坑（实测发现）**：网上流传的 `new String("1") + new String("1")` 配 `"11"` 版本，在某些环境（包括本机 jshell）里 `s3 == s4` 为 **false**，而换成 `"22"` 却为 true。原因是 **`"11"` 可能在你的代码执行前就已被运行环境（如 jshell 自身、某些框架）intern 入池**，于是 `intern()` 返回的是早已存在的池对象而非你的堆对象。**判断题的前提是「池里此前没有该字符串」**，不能想当然认为池是空的。本文用 `"ab"`/`"cd"` 这种不易被环境提前 intern 的组合，结论稳定。

**追问：`new String("ab") == "ab"` 为什么是 false？** `new String(...)` 强制在堆新建对象，字面量 `"ab"` 指向池对象，二者不同（实测 false）。`new String("ab").intern() == "ab"` 才是 true。

---

## 3. 对象创建全流程与 TLAB

### 3.1 五步流程

**结论**：`new` 一个对象在 JVM 里走五步——**类加载检查 → 分配内存 → 零值初始化 → 设置对象头 → 执行 `<init>`**。前三步由 JVM 完成，最后一步是字节码 `invokespecial` 调构造器。

```mermaid
flowchart TD
    A["new 指令：常量池符号引用"] --> B{"类已加载/解析/初始化?"}
    B -- 否 --> L["先触发类加载与链接<br/>（见 class-loading-and-linking.md）"]
    L --> C
    B -- 是 --> C["分配内存<br/>指针碰撞 / 空闲列表<br/>并发安全：CAS+重试 或 TLAB"]
    C --> D["零值初始化<br/>MemAllocator::mem_clear<br/>（TLAB 可 ZeroTLAB 提前清零）"]
    D --> E["设置对象头<br/>MemAllocator::finish<br/>mark word + release_set_klass"]
    E --> F["执行 <init><br/>invokespecial 构造器<br/>字段赋初值 / 构造逻辑"]
```

JDK 25 的 C++ 主链路（已核验）：

```text
InstanceKlass::allocate_instance(TRAPS)                 // oops/instanceKlass.cpp
  → Universe::heap()->obj_allocate(this, size, CHECK_NULL)
    → ObjAllocator::allocate()  (MemAllocator 子类)      // gc/shared/memAllocator.cpp
      → MemAllocator::mem_allocate(allocation)           // TLAB fast → slow → outside
      → ObjAllocator::initialize(mem) = mem_clear + finish
```

> 版本差异：JDK 8/11 的分配逻辑直接写在 `CollectedHeap::common_mem_allocate_init` / `mem_allocate` 等处；较新版本重构为 `MemAllocator`（`gc/shared/memAllocator.hpp/.cpp`）封装，`CollectedHeap::obj_allocate` 变成构造 `ObjAllocator` 再 `allocate()` 的薄包装（见 `collectedHeap.inline.hpp`）。`CollectedHeap::mem_allocate` 作为堆级虚函数仍在，由各 GC 实现（如 G1），是 TLAB 之外的兜底分配入口。

### 3.2 类加载检查

`new` 指令的操作数是常量池里的类符号引用。JVM 先检查它是否已被**加载、解析、初始化**，没有则先走类加载流程（加载 → 验证 → 准备 → 解析 → 初始化）。这一步保证「分配内存时类的元数据（Klass、对象大小）已就位」。细节见 [类加载与链接](class-loading-and-linking.md)。

### 3.3 分配内存：指针碰撞 vs 空闲列表，并发安全

**结论**：对象大小在类加载后即可确定（`size_helper()`），分配就是「划出一块这么大的内存」。两种划法取决于堆是否规整：

| 方式 | 适用堆 | 机制 | 典型收集器 |
| --- | --- | --- | --- |
| 指针碰撞 bump-the-pointer | **规整**（用过的一边、空闲一边，中间一个指针） | 指针向空闲侧挪「对象大小」即可 | Serial / ParNew 等带压缩的 |
| 空闲列表 free-list | **不规整**（已用/空闲交错） | 维护可用块列表，找一块够大的划出 | CMS 等标记-清除类 |

G1 按 Region 管理、ZGC 按 Page 管理，各自有分配缓冲（G1 的 PLAB 类似 TLAB 思路），细节见 [G1](g1-collector.md)、[ZGC 与 Shenandoah](zgc-and-shenandoah.md)。

**并发安全**：分配是高频操作，多线程同时挪指针/改列表会冲突。两条路：

1. **CAS + 失败重试**：对「分配指针」做原子更新，失败重试。简单但高并发下竞争烧 CPU。
2. **TLAB（Thread Local Allocation Buffer）**：给每个线程在 Eden 预分配一小块私有缓冲，线程内分配只是本地指针碰撞，**无需 CAS**；只有缓冲用完去「续领」时才需要同步。HotSpot 默认走 TLAB（`-XX:+UseTLAB`，本机实测默认 true）。

### 3.4 零值初始化与对象头安装（源码级）

**结论**：分到的内存先**清零**（保证字段不写也有默认零值），再**安装对象头**（mark word + klass 指针），且 klass 指针用 **release store** 最后写——这是为了让并发 GC 能安全地把对象识别为「已构造」。

`MemAllocator::finish`（jdk25u `gc/shared/memAllocator.cpp`，已核验）：

```cpp
oop MemAllocator::finish(HeapWord* mem) const {
  // Need a release store to ensure array/class length, mark word, and
  // object zeroing are visible before setting the klass non-null, for
  // concurrent collectors.
  if (UseCompactObjectHeaders) {
    oopDesc::release_set_mark(mem, _klass->prototype_header());  // COH：klass 已在 mark 里
  } else {
    oopDesc::set_mark(mem, markWord::prototype());               // 先装 mark word 原型
    oopDesc::release_set_klass(mem, _klass);                     // 再 release 写 klass 指针
  }
  return cast_to_oop(mem);
}
```

`ObjAllocator::initialize` = `mem_clear(mem)`（清零，含 klass gap）+ `finish(mem)`。数组路径 `ObjArrayAllocator::initialize` 还会在写 klass 前 `set_length`（注释明确：klass 非空即表示对象可被并发 GC 解析）。

**追问：为什么 klass 指针要最后用 release store 写？** 并发收集器（G1/ZGC/Shenandoah）随时可能扫描堆。若先写 klass 再清零，GC 看到一个「有类型但内容还是垃圾」的对象会出错。release store 保证「清零 + 长度 + mark word」都可见之后，klass 才非空——**klass 非空 = 对象已可安全解析**。这与 JMM 的安全发布同源（见 [JMM 与 volatile](../concurrency/jmm-and-volatile.md)），但这里是 JVM 内部对 GC 的发布契约。

### 3.5 执行 `<init>`

对象头装好后，字节码层面 `new`（分配）+ `dup` + `invokespecial <init>` 才真正执行构造器：字段显式初始化、构造块、构造器体。`<init>` 之前对象已是「零值 + 有类型」的合法对象，这也是 DCL 单例里「半初始化对象」问题的物理基础——分配/装头与构造器赋值是两步，可被重排，需 volatile 禁止（见 [JMM 与 volatile](../concurrency/jmm-and-volatile.md)）。

### 3.6 TLAB 深入：为什么能减少竞争

**结论**：TLAB 把「每次分配都要原子操作」降为「线程内无锁指针碰撞 + 偶尔续领时同步」，是 HotSpot 分配快路径的核心。

**快路径就是裸指针碰撞**（jdk25u `gc/shared/threadLocalAllocBuffer.inline.hpp`，已核验）：

```cpp
inline HeapWord* ThreadLocalAllocBuffer::allocate(size_t size) {
  invariants();
  HeapWord* obj = top();
  if (pointer_delta(end(), obj) >= size) {   // 剩余够
    set_top(obj + size);                      // 挪 top，无 CAS、无锁
    invariants();
    return obj;
  }
  return nullptr;                             // 不够 → 走慢路径
}
```

注意注释「The memory is NOT initialized to zero」——TLAB 分配**不清零**，清零统一在 `initialize/mem_clear`（或续领时 `ZeroTLAB` 整块清零）。

**慢路径与 refill/waste 权衡**（`MemAllocator::mem_allocate_inside_tlab_slow`，已核验）：

```cpp
// 剩余空间还很大，舍不得丢 → 对象直接在共享 Eden 分配（记一次 slow allocation）
if (tlab.free() > tlab.refill_waste_limit()) {
  tlab.record_slow_allocation(_word_size);
  return nullptr;                             // 回到 mem_allocate_outside_tlab
}
// 剩余不多了 → 记录浪费、retire 旧 TLAB、申请新 TLAB
tlab.record_refill_waste();
_thread->retire_tlab();
size_t new_tlab_size = tlab.compute_size(_word_size);
mem = Universe::heap()->allocate_new_tlab(min_tlab_size, new_tlab_size, &allocation._allocated_tlab_size);
```

- **refill waste**：retire 旧 TLAB 时剩余空间被浪费（填 filler 对象保证堆可解析）。`refill_waste_limit` 控制「剩余多大就不值得丢」，由 `TLABWasteTargetPercent`（本机默认 1）等推算。
- **自适应大小**：`ResizeTLAB`（默认 true）让 TLAB 大小按线程分配速率动态调整；`TLABSize=0`（默认）表示自适应，设非 0 则固定。`MinTLABSize` 本机默认 2048 字节。
- **大对象绕过 TLAB**：超过 TLAB 容量的对象直接走共享 Eden（`mem_allocate_outside_tlab` → `CollectedHeap::mem_allocate`），避免反复续领。

| 参数 | 本机默认（JDK 23） | 作用 |
| --- | --- | --- |
| `-XX:+UseTLAB` | true | 启用 TLAB |
| `-XX:TLABSize` | 0（自适应） | 固定 TLAB 大小，0 表示按分配速率自适应 |
| `-XX:MinTLABSize` | 2048 | TLAB 最小值 |
| `-XX:TLABWasteTargetPercent` | 1 | 浪费目标占比，影响 refill_waste_limit |
| `-XX:+ResizeTLAB` | true | 是否自适应调整 TLAB 大小 |
| `-XX:+ZeroTLAB` | false | 续领时是否整块清零（否则逐对象清零） |

**追问：TLAB 为什么能减少竞争？** 竞争只发生在「向共享 Eden 续领 TLAB」这一刻（CAS 抢 Eden 顶指针），而续领频率远低于分配频率（一个 TLAB 能装成百上千个小对象）。绝大多数分配是线程私有的 `top += size`，**无原子指令、无缓存行争用**。代价是 refill waste（空间换时间）和每线程一块缓冲的内存占用。观测：JFR 的 `jdk.ObjectAllocationInNewTLAB` / `OutsideTLAB` 事件（`MemAllocator::Allocation::notify_allocation_jfr_sampler` 发出），排查见 [性能工具与排查](performance-tools-and-troubleshooting.md)。

---

## 4. 对象内存布局：对象头、压缩指针与访问定位

### 4.1 三段式布局

**结论**：HotSpot 里一个对象在堆中分三段——**对象头（Header）+ 实例数据（Instance Data）+ 对齐填充（Padding）**，整体按 **8 字节对齐**（`ObjectAlignmentInBytes` 默认 8）。

| 段 | 内容 | 大小（64 位，默认压缩） |
| --- | --- | --- |
| 对象头 | mark word + klass pointer（数组多一个 length） | 普通对象 12B；数组 16B |
| 实例数据 | 各字段值（含父类继承的），HotSpot 按宽度重排减少 padding | 视字段而定 |
| 对齐填充 | 补齐到 8 的倍数 | 0~7B |

### 4.2 mark word 位布局（JDK 25）

**结论**：mark word 是对象头里**可变的运行时状态**字（8B/64 位），存 identity hash、GC 分代年龄、锁标志等；klass pointer 是**不变的类型指针**。JDK 25 的位布局（`src/hotspot/share/oops/markWord.hpp`，已核验）：

```text
64 bits（默认，非紧凑头）:
unused:22  hash:31  unused_gap:4  age:4  self-fwd:1  lock:2
|<-------- 高位 ------------------------------------- 低位 ->|

64 bits（紧凑对象头，UseCompactObjectHeaders）:
klass:22   hash:31  unused_gap:4  age:4  self-fwd:1  lock:2
```

| 位段 | 位数 | 含义 |
| --- | --- | --- |
| lock | 2 | 锁标志：`01` 无锁、`00` 轻量级锁、`10` 重量级（monitor）、`11` GC 标记 |
| self-fwd | 1 | self-forwarded，GC 转发用 |
| age | 4 | 分代年龄（最大 15，故对象熬过 15 次 Minor GC 必晋升） |
| unused_gap | 4 | 预留（Valhalla） |
| hash | 31 | identity hashCode（`System.identityHashCode`，懒计算） |
| unused / klass | 22 | 默认布局空闲；紧凑头里放 22 位压缩类指针 |

锁标志常量（已核验）：`unlocked_value=1`、`locked_value=0`、`monitor_value=2`、`marked_value=3`。

> **版本差异**：JDK 8/11 的布局是 `unused:25 hash:31 unused_gap:1 age:4 biased_lock:1 lock:2`——多一个**偏向锁位**。偏向锁 JDK 15（JEP 374）默认禁用并废弃、JDK 18 彻底移除；**但移除后该位只是闲置**（jdk21u 源码仍是 `unused:25 … gap … age:4 … gap … lock:2` 的旧排布，没有 self-fwd）。`unused:22 + unused_gap:4 + self-fwd:1` 是 **JDK 24/25 紧凑对象头改造时才重排**出来的：空闲位收拢成 `unused:22`、`gap` 扩到 4 位（为 Valhalla 预留），并复用一位作 `self-fwd`。另：`LockingMode=2`（LM_LIGHTWEIGHT，新轻量级锁）**自 JDK 23 起为默认**（JDK 24 起该 flag 标记废弃），JDK 25 沿用，已无偏向锁。锁升级 / monitor / 新轻量级锁的完整机制归 [synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)，本文不展开。

**追问：对象头里为什么放 hash 而不是 klass？** 二者职责不同：**klass 指针是类型元数据入口，每次方法分派、GC、反射都要用，必须稳定且随时可取**；**identity hash 是按需计算、对象生命周期内可能才生成的身份标识**，和锁状态一样属于「运行时可变状态」，放 mark word 便于与锁标志复用位段、懒计算。把易变的 hash 与稳定的 klass 分开，正是「mark word（可变）+ klass word（不变）」两字划分的由来。紧凑对象头之所以能把 klass 压进 mark word，恰恰因为 klass 指针**不变且可压缩到 22 位**（见第 5 节）。

### 4.3 klass pointer 与压缩指针

**结论**：64 位 JVM 上引用本应 8B，但堆通常远小于 2^64，用 64 位存引用浪费。**压缩指针**用 32 位偏移 + 解码规则表示引用，省一半引用空间、提升缓存命中。两个独立开关：

| 开关 | 压缩什么 | 默认 |
| --- | --- | --- |
| `-XX:+UseCompressedOops` | **对象引用**（oop，字段/数组元素里的引用） | 堆 ≤ ~32GB 时 ergonomic 开启（本机实测 true） |
| `-XX:+UseCompressedClassPointers` | **对象头里的 klass 指针**（narrowKlass） | true（本机实测），依赖压缩类空间 |

**压缩 oop 原理与 32GB 边界**（`src/hotspot/share/oops/compressedOops.hpp`，已核验）：

- 对象按 8 字节对齐 → 任何对象地址的**低 3 位恒为 0**。把这 3 位省掉，32 位就能表示 `2^32 × 8B = 32GB` 的地址空间。解码：`真实地址 = base + (narrowOop << shift)`，`shift = LogMinObjAlignmentInBytes`（默认 3）。
- `narrowOop` 底层是 `uint32_t`（源码 `static_assert` 确认）。
- 四种编码模式（源码 `Mode` 枚举注释，已核验）：

| 模式 | 条件 | 解码 |
| --- | --- | --- |
| UnscaledNarrowOop | base + heap < 4GB | 直接用 32 位值，shift=0、base=0 |
| ZeroBasedNarrowOop | base + heap < 32GB | `oop = narrow << 3`，base=0 |
| DisjointBaseNarrowOop | base 32G 对齐且 >0 | `oop = (narrow << 3) \| base`（位不重叠，可用 OR） |
| HeapBasedNarrowOop | 一般情况 | `oop = base + (narrow << 3)` |

**突破 32GB**：Oracle 文档明确「heap size limit = `4GB × ObjectAlignmentInBytes`」。把 `-XX:ObjectAlignmentInBytes` 调到 16 → 可压缩到 64GB，但**对齐越大、对象间 padding 越多**，省下的引用空间可能被填充吃掉，未必划算。堆 >32GB 且不想加大对齐时，JVM 自动关压缩 oop（引用回到 8B）。

**压缩类指针**：klass 指针压成 32 位（narrowKlass），需要 Metaspace 里预留一段**压缩类空间**（`CompressedClassSpaceSize` 默认 1GB）放 Klass，解码同样 base+shift。所以对象头 = mark word 8B + 压缩 klass 4B = **12B**；关掉压缩类指针则 klass 8B、头 16B。

**边界与代价**：压缩指针不是「免费」——编解码多几条指令（JIT 通常能内联消除），且把堆上限绑在 32GB（默认对齐）。**堆刚过 32GB 是最亏的区间**：压缩失效、引用翻倍、存活对象表观变大。要么把堆压回 32GB 以内，要么评估加大对齐 / 直接上更大堆 + 关压缩。选型见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

### 4.4 对象大小计算练习

**结论**：默认配置（64 位 + 压缩 oop + 压缩 klass + 8 字节对齐）下：

| 对象 | 计算 | 大小 |
| --- | --- | --- |
| `new Object()` | 头 12B（mark 8 + klass 4）+ 无字段 → 补齐到 16 | **16B** |
| `new int[0]` | 数组头 16B（mark 8 + klass 4 + length 4）+ 0 元素 | **16B** |
| `new int[3]` | 头 16B + 3×4=12 → 28 补齐 | **32B** |
| `new long[1]` | 头 16B + 8 → 24 | **24B** |
| `class Point`（见下） | 头 12B + 4B 对齐填充（long 需 8 对齐）+ long 8 + int 4 + boolean 1 + 引用 4（对齐到 32）→ 36 补齐 | **40B** |

```java
// 字段对象示例（默认压缩配置）
class Point {
    long y;       // 8B，需 8 字节对齐
    int x;        // 4B
    boolean flag; // 1B
    Object ref;   // 4B（压缩 oop），HotSpot 把引用排在最后
}
// 头 12B → 为使 long 8 对齐补 4B（long 落在偏移 16）
// → int@24、boolean@28 → 引用 4B 对齐到 32 → 结束于 36 → 补齐到 8 的倍数 = 40B
```

HotSpot 会**按字段宽度重排**（long/double → int/float → short/char → byte/boolean → 引用）以减少 padding，所以声明顺序不等于内存顺序；精确偏移用 **JOL（Java Object Layout）** 实测：

```bash
# JOL 是 OpenJDK 工具，非 JDK 自带；引入 org.openjdk.jol:jol-core 后：
java -jar jol-cli.jar internals java.lang.Object
# 默认输出 Object 实例 16 字节（12B 头 + 4B padding）
```

> 说明：上表为按布局规则推算的结果（头 12B、对齐 8B 均已由源码常量与 flag 默认值核验）；JOL 输出为其官方工具的典型结果，本文未在本机运行 JOL（无该依赖），具体数值以你环境实测为准。关压缩 klass 时 `new Object()` 头 16B、整体仍 16B；关压缩 oop 时引用字段变 8B。

### 4.5 对象访问定位：句柄 vs 直接指针

**结论**：栈上的 reference 怎么找到堆对象、再找到类型数据？两种方案，**HotSpot 用直接指针**。

| 方案 | 机制 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 句柄访问 | 堆里放句柄池，reference 指向句柄，句柄含「对象数据指针 + 类型数据指针」 | GC 移动对象只改句柄，reference 不变 | 多一次间接寻址，慢 |
| **直接指针（HotSpot）** | reference 直接是对象地址，对象头里含 klass 指针 | **少一次寻址，访问快** | GC 移动对象要更新所有 reference（根扫描） |

HotSpot 的 oop 就是对象地址（`oopDesc`，`src/hotspot/share/oops/oop.hpp`），对象头第二个字即 klass 指针——访问对象数据零间接，访问类型数据一次间接。代价是移动式 GC 必须修正引用，这正是 GC 要扫描根、做重定位的原因（见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)）。

---

## 5. 紧凑对象头（JEP 450 → 519）对布局的影响

**结论**：紧凑对象头（Compact Object Headers，Project Lilliput）把对象头从 **96~128 位压到 64 位（8B）**——**取消 mark word / klass word 的分字，把压缩类指针并入 mark word**。JDK 24（JEP 450）实验引入，**JDK 25（JEP 519）转为 product 特性**，开关 `-XX:+UseCompactObjectHeaders`，**默认仍关闭**。

对布局的影响（本篇只讲布局，机制细节与收益数字见 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)）：

| 维度 | 默认头 | 紧凑头（COH） |
| --- | --- | --- |
| 对象头大小 | 12B（mark 8 + 压缩 klass 4） | **8B**（klass 压入 mark word） |
| mark word 高位 | unused:22 | **klass:22**（22 位压缩类指针） |
| 每对象节省 | — | **4B**（Oracle 文档：平均省 4 字节/对象） |
| `new Object()` | 16B | 头部 8B，无字段对象进一步缩小 |

mark word 紧凑布局（`markWord.hpp` 已核验，见 4.2）：`klass:22 hash:31 unused_gap:4 age:4 self-fwd:1 lock:2`。压缩类指针从 32 位缩到 **22 位**（仍可寻址约 400 万个类，JEP 450 核验）。

**收益量级**（JEP 官方数字，已核验）：平均对象 32~64B 时「**超过 20% 的存活数据是对象头**」；真实应用「存活数据通常减少 **10%~20%**」（JEP 450）；SPECjbb2015 某配置「**省 22% 堆 + 8% CPU**」、GC 次数减 15%（JEP 519）。

**边界与限制**（JEP 450 核验，选型必看）：

- **必须开压缩类指针**（`UseCompressedClassPointers`）；
- 与**旧式栈锁（legacy locking，`LockingMode=LM_LEGACY`）不兼容**——同时配置时 COH 被禁用（JDK 25 默认新轻量级锁，无此问题）；
- **堆 >8TB 且非 ZGC** 时禁用（转发指针编码低 42 位最多寻址 8TB）；
- **启用 JVMCI 时禁用**（x64 上 JVMCI 不支持压缩类指针）；
- JDK 24 需 `-XX:+UnlockExperimentalVMOptions -XX:+UseCompactObjectHeaders`；**JDK 25 起前者不再需要**（product 特性）。JEP 519 明确「不以默认开启为目标」，默认化由后续 JEP 534 跟踪。

**现状更新（超出 JDK 25 基线）**：JEP 534 已在 **JDK 27** 把紧凑对象头设为**默认**（可用 `-XX:-UseCompactObjectHeaders` 关闭）。本文以 JDK 25 为基线，JDK 25 上它仍是 opt-in、默认关闭，口径不变。

**追问：COH 为什么能省 4B 还不丢信息？** 默认头里 klass 指针独占一个 4B 字（压缩后），mark word 8B 里却有 22 位 unused。COH 把 22 位压缩类指针塞进这 22 位空闲，klass word 整个消失，头从 12B→8B。hash/age/lock 位段不变，信息无损。代价是 klass 指针位宽受限（22 位）、与旧锁方案互斥。

---

## 6. 直接内存与堆外

### 6.1 `ByteBuffer#allocateDirect` 与回收链路

**结论**：`ByteBuffer.allocateDirect(cap)` 在**堆外（native）**分配内存，堆上只留一个很小的 `DirectByteBuffer` 对象（持地址与容量）。它不受 `-Xmx` 约束，而受 `-XX:MaxDirectMemorySize` 约束；回收靠 **Cleaner（虚参考）+ Deallocator**，不是靠堆 GC 直接释放堆外内存。

回收链路（协作类均已对照 jdk25u 源码核验）：

```mermaid
flowchart LR
    A["DirectByteBuffer（堆上小对象）<br/>持 address / capacity"] -->|"Cleaner.create(this, Deallocator)"| B["jdk.internal.ref.Cleaner<br/>extends PhantomReference"]
    A -->|"引用不可达"| C["GC 判定 phantom-reachable"]
    C --> D["ReferenceHandler 线程<br/>执行 Deallocator.run()"]
    D --> E["Unsafe.freeMemory(address)<br/>+ Bits.unreserveMemory"]
```

- 构造时：`Bits.reserveMemory(size, cap)` 先「记账」预留额度，再 `Unsafe.allocateMemory` 真正分配，并 `Cleaner.create(this, new Deallocator(...))` 注册清理器（`java.nio.DirectByteBuffer` 构造器 / `DirectByteBuffer.Deallocator#run`）。
- `jdk.internal.ref.Cleaner` **extends `PhantomReference<Object>`**（已核验），`create(Object, Runnable)` 把清理 thunk 挂到虚参考上；referent 变为 phantom-reachable 后由 **reference-handler 线程**直接执行 thunk（类注释：比 finalization 更轻、更稳）。
- `Deallocator#run` 调 `Unsafe.freeMemory` 释放堆外内存 + `Bits.unreserveMemory` 归还额度。

> 透明度说明：撰写时 `DirectByteBuffer.java` 的 raw 源码抓取多次返回 404/503，故构造器/Deallocator 以**机制示意 + 锚点**给出；其协作类 `java.nio.Bits#reserveMemory`、`jdk.internal.misc.VM#maxDirectMemory`、`jdk.internal.ref.Cleaner#create` 均已逐字核验。

**两套 Cleaner 别混**（高频混淆）：

| 机制 | 类 | 用途 |
| --- | --- | --- |
| 内部 Cleaner | `jdk.internal.ref.Cleaner`（extends PhantomReference） | DirectByteBuffer 等 NIO 内部清理，ReferenceHandler 线程执行 |
| 公共 API（JDK 9） | `java.lang.ref.Cleaner` + `jdk.internal.ref.PhantomCleanable` | 用户可注册的通用清理；`PhantomCleanable extends PhantomReference implements Cleaner.Cleanable`，`clean()` 调 `performCleanup()`（已核验） |

二者都基于虚参考，但**不是同一个类**；`PhantomCleanable` 服务于公共 `java.lang.ref.Cleaner`，DirectByteBuffer 用的是内部 `jdk.internal.ref.Cleaner`。

### 6.2 `MaxDirectMemorySize` 与默认 ≈ `-Xmx`（实测）

**结论**：直接内存额度由 `java.nio.Bits` 记账，上限取 `jdk.internal.misc.VM#maxDirectMemory()`；**未显式设置 `-XX:MaxDirectMemorySize` 时，默认等于 `Runtime.getRuntime().maxMemory()`（约 `-Xmx`）**，但它是**独立于堆的另一份预算**。

源码证据（jdk25u `jdk/internal/misc/VM.java#saveProperties`，已核验）：

```java
String s = props.get("sun.nio.MaxDirectMemorySize");
if (s == null || s.isEmpty() || s.equals("-1")) {
    directMemory = Runtime.getRuntime().maxMemory();   // 未设置 → 取最大堆
} else { ... directMemory = l; }
```

`Bits#reserveMemory`（已核验）：`tryReserveMemory` 用 CAS 累加 `TOTAL_CAPACITY` 与 `MAX_MEMORY` 比较；超额则先等参考处理（`waitForReferenceProcessing`）重试，再触发一次 `System.gc()` 后做有限次退避重试，仍失败抛：

```text
Cannot reserve <size> bytes of direct buffer memory (allocated: <n>, limit: <max>)
```

**本机 JDK 23 实测**（`-Xmx256m -XX:MaxDirectMemorySize=16m`，循环 `allocateDirect(1MB)` 并持有引用）：

```text
maxHeap(MB)=256
OOM after 16 MB direct; message=Cannot reserve 1048576 bytes of direct buffer memory (allocated: 16777216, limit: 16777216)
```

**堆有 256MB 却只分到 16MB 直接内存就 OOM**——直接证明直接内存额度与 `-Xmx` 是两套独立预算。

**边界与代价**：

- 直接内存**不计入堆 GC 的存活对象**，堆 dump 里看不到那块 native 内存，只能看到一堆小 `DirectByteBuffer` 壳——排查要靠 NMT / `BufferPool` MXBean（`java.nio:type=BufferPool,name=direct`），见 [性能工具与排查](performance-tools-and-troubleshooting.md)。
- 回收**依赖 GC 触发虚参考处理**：若堆很空、迟迟不 GC，`DirectByteBuffer` 壳不被回收 → Deallocator 不执行 → 堆外内存不释放，可能先撞直接内存 OOM。`Bits.reserveMemory` 里的 `System.gc()` 正是为此兜底（所以**别加 `-XX:+DisableExplicitGC`**，否则这条兜底失效；要禁显式 GC 也应配 `-XX:+ExplicitGCInvokesConcurrent`）。
- Netty 等框架自建堆外池（`PlatformDependent`/`Unsafe`），绕过 `Bits` 记账，`MaxDirectMemorySize` 管不住它们，需另配 Netty 的堆外上限。

### 6.3 `Unsafe#allocateMemory` 与手动释放

**结论**：`Unsafe.allocateMemory(bytes)` 直接 malloc 一块 native 内存，**完全手动管理**：必须 `Unsafe.freeMemory(address)` 释放，否则泄漏；它**不走 `Bits` 记账、不受 `MaxDirectMemorySize` 限制**，也不受 `-Xmx` 限制。

```java
// 示意：Unsafe 堆外内存必须手动释放（JDK 23 仍可用 sun.misc.Unsafe；
// JDK 23+ 内存访问方法已标记废弃，推荐 java.lang.foreign.Arena + MemorySegment，JEP 454/442）
long addr = unsafe.allocateMemory(1024);
try { unsafe.putLong(addr, 42L); }
finally { unsafe.freeMemory(addr); }   // 忘 free = native 泄漏，NMT 才看得到
```

> 版本差异：JDK 9+ 推荐 `VarHandle` 替代 Unsafe 的原子/字段操作；JDK 22（JEP 454）FFM API 转正后，堆外内存推荐 `java.lang.foreign.Arena.ofConfined().allocate(...)`，由 Arena 生命周期自动释放，比 Unsafe 安全。Unsafe 的内存方法在 JDK 23 起终端废弃（JEP 471）。

### 6.4 直接内存 vs Metaspace vs 其他 native

**结论**：「堆外 / 本地内存」是个大筐，直接内存只是其中一类。容器里算总内存必须把它们都算上：

| native 内存类别 | 来源 | 上限 / 约束 | NMT 分类 |
| --- | --- | --- | --- |
| 直接内存 | `ByteBuffer.allocateDirect` | `MaxDirectMemorySize`（默认 ≈ -Xmx） | `Other` / Internal |
| Metaspace | 类元数据 | `MaxMetaspaceSize`（默认不限） | `Class` |
| 线程栈 | 每线程 `-Xss` | 线程数 × Xss | `Thread` |
| Code Cache | JIT 编译码 | `ReservedCodeCacheSize` | `Code` |
| GC 结构 | 卡表 / 标记位图 / Region 元数据 | 随堆与收集器 | `GC` |
| Unsafe / JNI / FFM | 手动 malloc / native 库 | 无统一上限 | `Internal` / `Other` |

**进程总内存 ≈ 堆（-Xmx）+ Metaspace + 直接内存 + 线程栈 + Code Cache + GC 结构 + JNI/Unsafe + JVM 自身**。这就是「`-Xmx4g` 的容器被 4GB limit OOM Kill」的根因——堆没满，native 先爆。排查用 **NMT**（`-XX:NativeMemoryTracking=summary|detail` + `jcmd <pid> VM.native_memory`），完整流程见 [性能工具与排查](performance-tools-and-troubleshooting.md)、[GC 调优与内存问题](gc-tuning-and-memory-issues.md)。

---

## 7. 边界与代价：四类溢出区分

**结论**：栈、堆、元空间、直接内存的溢出**异常类型、消息、根因、排查手段都不同**，先分清区域再排查：

| 区域 | 异常 / 消息 | 典型根因 | 排查入口 |
| --- | --- | --- | --- |
| 虚拟机栈 | `StackOverflowError`（无消息或栈帧） | 递归过深 / 死循环调用 / `-Xss` 太小 | 看调用栈深度；调 `-Xss` 或修递归 |
| 堆 | `OOM: Java heap space` | 存活对象过多 / 内存泄漏 / 堆太小 | GC 日志、堆 dump + MAT 看 GC Root |
| 堆（GC 效率） | `OOM: GC overhead limit exceeded` | 98% 时间 GC 却回收 <2% | 同上，先查泄漏再调堆 |
| 元空间 | `OOM: Metaspace` / `Compressed class space` | 动态类爆炸（CGLIB/Groovy/JSP/反射代理）、类加载器泄漏 | `jcmd VM.metaspace`、NMT Class、查加载器 |
| 直接内存 | `OOM: Cannot reserve N bytes of direct buffer memory (allocated:…, limit:…)` | DirectByteBuffer 泄漏 / 额度太小 / 堆不 GC 致 Cleaner 不跑 | NMT、`BufferPool` MXBean、Netty 堆外监控 |
| 线程 / native | `OOM: unable to create native thread` / `Cannot allocate memory` | 线程数失控 / native 泄漏 / 容器内存不足 | `jstack` 数线程、NMT、`pmap`、容器 limit |

**区分要点**：

- **SOE ≠ OOM**：SOE 是单线程栈深度问题，对象可能很少；堆 OOM 是对象总量问题。
- **Metaspace OOM ≠ 堆 OOM**：类元数据在本地内存，堆 dump 看不出元空间压力，要 `jcmd VM.metaspace` / NMT。
- **直接内存 OOM 的消息带 allocated/limit**（实测见 6.2），一眼可辨；老版本可能是 `Direct buffer memory`。
- **native OOM 最隐蔽**：堆、元空间都正常，进程却被 OS/容器 OOM Killer 杀（dmesg 有 `Killed process`），必查 NMT 与总内存预算。

详细排查流程（堆 dump 分析、GC 日志解读、NMT 实战、泄漏定位）见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md) 与 [性能工具与排查](performance-tools-and-troubleshooting.md)。

---

## 8. 高频追问集

**Q1：为什么压缩指针上限约 32GB？**
期望答案：对象 8 字节对齐 → 地址低 3 位恒 0 → 省掉这 3 位，32 位偏移可表示 `2^32 × 8B = 32GB`。解码 `base + (narrow << 3)`。调大 `ObjectAlignmentInBytes`（如 16）可扩到 `4GB × 对齐值`，但 padding 增多未必划算；堆超 32GB 默认关压缩，引用回到 8B。

**Q2：TLAB 为什么能减少竞争？**
期望答案：每线程在 Eden 预领私有缓冲，线程内分配是裸指针碰撞 `top += size`，无 CAS 无锁；竞争只在「续领 TLAB」时发生（CAS 抢 Eden 顶），而续领频率远低于分配频率。代价是 refill waste（retire 时剩余空间浪费）与每线程缓冲占用。源码 `ThreadLocalAllocBuffer::allocate`（无原子操作）、`MemAllocator::mem_allocate_inside_tlab_slow`（refill_waste_limit 权衡）。

**Q3：intern 判断题 `new String("a")+new String("b")` 与 `"ab"` 的 `==`？**
期望答案：先 `s.intern()` 再取字面量 → JDK 7+ 为 **true**（池里存的是 s 的引用，ldc 命中返回 s），JDK 6 为 false（复制入池）；先取字面量再 intern → **false**（ldc 已新建池对象）。前提是池里此前没有该字符串；`"11"` 这类可能被环境提前 intern，结论会翻转。本文 JDK 23 实测 true/false 与源码 `StringTable::do_intern` 的 OopStr 不复制路径一致。

**Q4：对象头里为什么放 hash 而不是 klass？**
期望答案：mark word 存**可变运行时状态**（identity hash 懒计算、GC age、锁标志），klass 指针是**不变类型入口**，每次分派/GC 都要用、必须稳定独立。分开便于 hash 与锁位段复用、klass 快速取用。COH 能把 klass 压进 mark word，正因 klass 不变且可压到 22 位。

**Q5：直接内存为什么不受 `-Xmx` 限制？**
期望答案：`-Xmx` 只管 Java 堆；DirectByteBuffer 经 `Unsafe.allocateMemory` 在 native 分配，堆上只有小壳。额度由 `Bits` 记账、上限 `VM.maxDirectMemory()`（未设 `MaxDirectMemorySize` 时默认 ≈ `Runtime.maxMemory()`，但是**独立预算**）。实测 `-Xmx256m -XX:MaxDirectMemorySize=16m` 分到 16MB 即 OOM，堆仍空。回收靠 Cleaner 虚参考 + Deallocator，依赖 GC 触发。

**Q6：方法区、PermGen、Metaspace 什么关系？**
期望答案：方法区是 JVMS 规范；PermGen（JDK7-，堆内固定）与 Metaspace（JDK8+，本地内存）是 HotSpot 的两代实现。JEP 122 把类元数据搬本地内存，并明确 interned 字符串与类静态变量在堆（interned 字符串实际 JDK 7 已入堆，静态变量 JDK 8 随 Class 镜像入堆），解决 PermGen 大小难调与 Full GC 耦合。`MetaspaceSize` 是触发 Metadata GC 的初始高水位，不是上限；`MaxMetaspaceSize` 默认不限。

**Q7：`new Object()` 为什么 16 字节？数组为什么多 4 字节？**
期望答案：默认压缩配置下头 = mark 8 + 压缩 klass 4 = 12B，无字段，8 字节对齐补齐到 16B。数组头多一个 4B 的 length（`arrayOopDesc`），故 `int[0]` 头 16B。COH 下头降到 8B。精确值用 JOL 实测。

**Q8：零值初始化和设置对象头为什么这个顺序？klass 为什么 release store？**
期望答案：先清零保证字段默认值，再装头；klass 指针最后用 release store 写，保证「清零 + 长度 + mark」可见后 klass 才非空——并发 GC 以「klass 非空」判定对象可解析，避免看到半构造对象。源码 `MemAllocator::finish` 注释明确。

**Q9：句柄访问和直接指针怎么选？HotSpot 用哪个？**
期望答案：HotSpot 用直接指针（reference 即对象地址，头含 klass 指针），访问少一次寻址、更快；代价是移动 GC 要更新所有引用。句柄访问 GC 移动只改句柄、reference 稳定，但多一次间接。

**Q10：紧凑对象头省在哪、有什么限制？**
期望答案：取消 mark/klass 分字，22 位压缩类指针并入 mark word 的 22 位空闲，头 12B→8B，每对象省 4B；平均对象 32~64B 时头部占比 >20%，存活数据省 10~20%（JEP 450），SPECjbb2015 省 22% 堆（JEP 519）。限制：需压缩类指针、与旧式栈锁互斥、>8TB 非 ZGC 禁用、JVMCI 禁用。JDK 24 实验（JEP 450）→ JDK 25 product（JEP 519），默认仍关。

---

## 9. 参考资料

**官方文档 / JEP（已核验）**

- JVMS §2.5 运行时数据区：<https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5>
- JEP 122（移除永久代，JDK 8）：<https://openjdk.org/jeps/122>
- JEP 450（紧凑对象头·实验，JDK 24）：<https://openjdk.org/jeps/450>
- JEP 519（紧凑对象头·product，JDK 25）：<https://openjdk.org/jeps/519>
- JEP 374（偏向锁废弃，JDK 15）：<https://openjdk.org/jeps/374>
- `java` 命令官方手册（UseCompressedOops / ObjectAlignmentInBytes / UseCompactObjectHeaders / MaxDirectMemorySize）：<https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html>
- `String#intern` javadoc：<https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html#intern()>
- JOL（Java Object Layout）：<https://github.com/openjdk/jol>

**HotSpot C++ 源码锚点（openjdk/jdk25u，`src/hotspot/share/...`）**

- 内存区域 / 元空间：`memory/metaspace.cpp`（`Metaspace::allocate`）、`oops/instanceKlass.hpp/.cpp`（`InstanceKlass`、`_java_mirror`、`InstanceKlass::allocate_instance`）、`classfile/javaClasses.cpp`（`java_lang_Class::as_Klass`）
- 字符串常量池：`classfile/stringTable.cpp`（`StringTable::intern` / `do_intern` / `handle_from_wrapped_string`，`WeakHandle` 表项）
- 对象分配：`gc/shared/memAllocator.hpp/.cpp`（`MemAllocator::allocate` / `mem_allocate` / `mem_allocate_inside_tlab_fast` / `_slow` / `mem_allocate_outside_tlab` / `mem_clear` / `finish`，`ObjAllocator` / `ObjArrayAllocator`）、`gc/shared/collectedHeap.inline.hpp`（`CollectedHeap::obj_allocate` / `array_allocate`）、`gc/shared/collectedHeap.cpp`（`CollectedHeap::mem_allocate` 堆级入口、`max_tlab_size`）
- TLAB：`gc/shared/threadLocalAllocBuffer.hpp` / `.inline.hpp`（`ThreadLocalAllocBuffer::allocate` / `compute_size` / `refill_waste_limit` / `retire`）
- 对象布局 / 压缩指针：`oops/markWord.hpp`（位布局与锁标志常量）、`oops/oop.hpp`（`oopDesc`）、`oops/compressedOops.hpp`（`narrowOop`、`Mode` 枚举、`base()` / `shift()`）

**Java 源码锚点（openjdk/jdk25u，`src/java.base/share/classes/...`）**

- `java.lang.String#intern`、`java.nio.DirectByteBuffer`（构造器 / `Deallocator#run`）、`java.nio.Bits#reserveMemory` / `#unreserveMemory` / `#tryReserveMemory`、`jdk.internal.misc.VM#maxDirectMemory` / `#saveProperties`、`jdk.internal.ref.Cleaner#create`（extends PhantomReference）、`jdk.internal.ref.PhantomCleanable#clean`（公共 `java.lang.ref.Cleaner` 的底层）

**兄弟专题（同主题）**

- [类加载与链接](class-loading-and-linking.md)、[字节码与执行引擎](bytecode-and-execution-engine.md)、[JIT 编译与优化](jit-compilation-and-optimizations.md)、[GC 基础与算法](gc-fundamentals-and-algorithms.md)、[经典收集器与 CMS](classic-collectors-and-cms.md)、[G1](g1-collector.md)、[ZGC 与 Shenandoah](zgc-and-shenandoah.md)、[GC 调优与内存问题](gc-tuning-and-memory-issues.md)、[性能工具与排查](performance-tools-and-troubleshooting.md)、[JVM 演进与生态](jvm-evolution-and-ecosystem.md)

**跨主题**

- [synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)（mark word 锁标志的并发语义）、[JMM 与 volatile](../concurrency/jmm-and-volatile.md)（安全发布 / 半初始化对象）、[虚拟内存与分页](../../../operating-system/virtual-memory-and-paging.md)（native 内存与进程地址空间）

---

## 附：一页速记

**区域**
1. 五大区：PC / 虚拟机栈 / 本地方法栈（线程私有）+ 堆 / 方法区（共享）。PC 唯一不 OOM；栈 `-Xss` 超限 SOE；堆 `-Xmx` 超限 `Java heap space`。
2. 方法区是规范；PermGen（JDK7-，堆内）→ Metaspace（JDK8+，本地内存，JEP 122）。interned 字符串 JDK7 入堆、静态变量 JDK8 随 Class 镜像入堆，Klass 元数据留 native；JIT 代码在 Code Cache。
3. `MetaspaceSize` 是初始高水位（触发 Metadata GC），非上限；`MaxMetaspaceSize` 默认不限。Klass（native）↔ `java.lang.Class` 镜像（堆）双向引用。

**常量池与 intern**
4. 三池：class 文件常量池（静态）/ 运行时常量池（方法区，每类一个）/ StringTable（全局，JDK6 PermGen → JDK7+ 堆）。
5. StringTable 是 `ConcurrentHashTable` + `WeakHandle`，interned 字符串无强引用可被 GC。
6. intern：JDK6 复制入池，JDK7+ 存堆引用。先 intern 再 ldc → true（JDK7+）；先 ldc 再 intern → false。前提是池里此前没有；`"11"` 可能被环境提前入池。

**对象创建与 TLAB**
7. 五步：类加载检查 → 分配（指针碰撞/空闲列表，CAS 或 TLAB）→ 零值初始化 → 装对象头 → `<init>`。
8. `MemAllocator::finish`：先 mark 后 `release_set_klass`，klass 非空 = 并发 GC 可解析。
9. TLAB 快路径 = 裸 `top += size` 无 CAS；竞争只在续领。refill_waste_limit 决定「丢 TLAB 续领」还是「共享 Eden 慢分配」。`UseTLAB` 默认开、`TLABSize=0` 自适应。

**布局与压缩指针**
10. 三段：对象头（mark 8 + 压缩 klass 4 = 12B，数组 +length 4）+ 实例数据 + 8 字节对齐填充。`new Object()` 16B。
11. mark word（JDK25）：`unused:22 hash:31 gap:4 age:4 self-fwd:1 lock:2`；锁标志 01 无锁/00 轻量/10 重量/11 标记。偏向锁 JDK15 废弃 18 移除（该位闲置到 JDK24/25 重排），默认 LockingMode=2（JDK23 起）。
12. 压缩 oop：32 位偏移 ×8 → 32GB；四模式 unscaled/zero-based/disjoint/heap-based。`ObjectAlignmentInBytes` 调大可扩范围但 padding 增多。压缩 klass 需 1GB 压缩类空间。
13. 访问定位：HotSpot 直接指针（快，GC 移动要改引用）；句柄访问多一次寻址但 reference 稳定。

**紧凑头与堆外**
14. COH（JEP 450@24 实验 → 519@25 product，`-XX:+UseCompactObjectHeaders` 默认关）：klass 22 位并入 mark，头 12→8B，每对象省 4B，存活数据省 10~20%。需压缩类指针、与旧栈锁互斥、>8TB 非 ZGC / JVMCI 禁用。
15. 直接内存：`allocateDirect` 堆外分配，`MaxDirectMemorySize` 管（默认 ≈ -Xmx 但独立预算），Cleaner 虚参考 + Deallocator 回收，依赖 GC 触发；别加 `DisableExplicitGC`。Unsafe.allocateMemory 手动 free、不受任何上限。
16. 总内存 = 堆 + Metaspace + 直接内存 + 线程栈 + CodeCache + GC 结构 + JNI/Unsafe；容器 OOM Kill 常因 native 先爆，NMT 排查。

**一句话**
> JVM 内存的所有面试题，最终都指向同一个判断：**你知不知道每块内存放什么、对象在里面怎么摆、分配靠什么避免竞争、溢出时该看哪个区域——而不是把「堆」当成 JVM 内存的全部。**