# 字节码与执行引擎：class 文件结构、栈帧、invoke 指令与方法分派

> 一句话概括：class 文件是 JVM 的「机器码」，执行引擎靠**栈帧 + 操作数栈**解释它、靠**五条 invoke 指令 + vtable/itable**完成方法分派——看懂字节码，就能解释「重载为什么编译期定、重写为什么运行期定、lambda 为什么比匿名内部类省、字符串拼接为什么 JDK 9 换了指令」这一整串面试题。

预计阅读时间：大约 85 分钟

所属主题：[JVM 常见面试题总结](summary.md)

**版本基线**：以 **JDK 25 LTS**（HotSpot，OpenJDK `jdk25u` 仓库）为基线。Java 侧源码锚点用 `类名#方法名`，HotSpot C++ 侧用 `类名::方法名` 并给出 `src/hotspot/share/...` 路径；与 JDK 8/11/17/21 的差异单独注明。本文 `javap` 示例在 **JDK 23.0.2** 上实测生成（class 文件 major version 67），JDK 25 编译同一源码**仅 major version 变为 69**、指令序列一致，差异处已标注；HotSpot 锚点已对照 `jdk25u` 源码核验。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.3、3.1~3.2、4、5.1~5.2 | 字节码是什么、class 文件长什么样、栈帧怎么执行、五条 invoke 各调什么 |
| 中级（1~3 年） | 全部，重点 3.3、5.3~5.5、6、8 | slot 复用与 GC、静态/动态分派、vtable/itable、lambda 与字符串拼接、finally 复制 |
| 高级（3 年+） | 2.4、5.6、6.3、7、9 | 常量池与属性细节、方法表构建时机、invokedynamic 链接、模板解释器与 TOSCA、桥方法排查 |
| 选型/架构 | 5.5、6.4、7.3、9.3 | invokeinterface 代价、indy 的权衡、解释器与 JIT 边界、字节码增强生态 |

目录：

1. 为什么需要字节码
2. class 文件结构
3. 栈帧与执行模型
4. 指令分类速查
5. 五条 invoke 指令与方法分派（核心）
6. invokedynamic 与 Lambda
7. 解释器：模板解释器与执行循环
8. 异常表与 finally
9. 边界与实践：javap 排查与字节码增强
10. 高频面试追问集
11. 参考资料

---

## 1. 为什么需要字节码

**结论**：字节码是 JVM 的「平台中立 + 语言中立」中间表示——`javac` 把 `.java` 编译成 `.class`，任何实现了 JVM 规范的运行时都能执行它，**一次编译、到处运行**；而 Kotlin/Scala/Groovy 也编译成同样的 `.class`，**一套运行时、多种语言**。

### 1.1 两个「中立」

| 中立性 | 含义 | 代价 |
| --- | --- | --- |
| 平台中立 | class 文件不绑定 CPU/OS，x86/ARM、Linux/macOS 上的 JVM 都能加载同一份字节码 | 需要一层解释/JIT 把字节码翻译成机器码，冷启动比原生慢 |
| 语言中立 | JVM 只认 class 文件格式，不认 Java 语法；Kotlin/Scala/Groovy/Clojure 都编译到字节码 | 语言特性必须能映射到 JVM 指令集（如 Kotlin 的扩展函数编译成静态方法） |

class 文件就是 JVM 的「机器码」：它不是文本、不是 Java 源码，而是一套**紧凑的二进制指令 + 符号常量**。JVM 规范（JVMS）第 4 章定义 class 文件格式、第 6 章定义指令集——**这两章是「字节码」的全部法律依据**，HotSpot 只是其中一个实现。

### 1.2 javap 入门

`javap` 是 JDK 自带的反汇编器，把 class 文件翻译回可读的指令助记符：

```bash
javac Hello.java          # 编译出 Hello.class
javap -c Hello            # 反汇编：看每个方法的字节码指令
javap -v Hello            # verbose：连常量池、属性、栈深、局部变量表一起看
javap -p Hello            # 连 private 成员一起显示
```

**实践**：线上遇到「编译器到底生成了什么」的疑问（字符串拼接、lambda、泛型桥方法、finally），第一反应就是 `javap -v` 看真实字节码，而不是凭印象猜。本文所有示例都可这样复现。

**追问：字节码和机器码什么关系？** 字节码是 JVM 的指令集（平台中立），机器码是 CPU 的指令集（平台相关）。解释器逐条把字节码翻译成机器码执行；JIT 把热点字节码编译成机器码缓存起来。字节码 → 机器码的翻译细节见 [JIT 编译与优化](jit-compilation-and-optimizations.md)。

---

## 2. class 文件结构

**结论**：class 文件是一棵**严格顺序的二进制树**——魔数、版本、常量池、访问标志、类/父类/接口索引、字段表、方法表、属性表。所有「名字」都以符号形式存在常量池里，指令通过**常量池索引**引用它们，这正是「动态链接」的基础。

### 2.1 整体布局

```text
ClassFile {
    u4             magic;              // 0xCAFEBABE
    u2             minor_version;
    u2             major_version;      // 52=JDK8 ... 69=JDK25
    u2             constant_pool_count;
    cp_info        constant_pool[constant_pool_count - 1];
    u2             access_flags;       // ACC_PUBLIC / ACC_FINAL / ACC_INTERFACE ...
    u2             this_class;         // 指向常量池的 CONSTANT_Class
    u2             super_class;
    u2             interfaces_count;
    u2             interfaces[interfaces_count];
    u2             fields_count;
    field_info     fields[fields_count];
    u2             methods_count;
    method_info    methods[methods_count];
    u2             attributes_count;
    attribute_info attributes[attributes_count];
}
```

要点：`u2` 是 2 字节无符号整数、`u4` 是 4 字节；`constant_pool_count` 从 1 开始计数（第 0 项保留，表示「不引用任何常量」），所以常量池实际项数是 `count - 1`。**long/double 常量占两个槽位**（历史设计，JVMS §4.4.5 明确说明）。

### 2.2 版本号：major 号对照表

| JDK | major | JDK | major | JDK | major |
| --- | --- | --- | --- | --- | --- |
| 8 | 52 | 14 | 58 | 20 | 64 |
| 9 | 53 | 15 | 59 | 21 | 65 |
| 10 | 54 | 16 | 60 | 22 | 66 |
| 11 | 55 | 17 | 61 | 23 | 67 |
| 12 | 56 | 18 | 62 | 24 | 68 |
| 13 | 57 | 19 | 63 | **25** | **69** |

JVMS SE 25 §4.1 明确：符合 Java SE 25 的 JVM 支持 major 45~69。**高版本 JVM 能加载低版本 class（向下兼容），反之抛 `UnsupportedClassVersionError`**——这是「JDK 8 编译的 jar 能在 25 上跑、25 编译的 class 不能在 8 上跑」的根源。`major.65535`（如 69.65535）表示依赖预览特性，需 `--enable-preview` 才能加载。

### 2.3 常量池：主要 tag 速查

常量池是 class 文件的「符号仓库」，指令不直接写类名/方法名，而是写常量池索引。主要 tag（JVMS SE 25 表 4.4-A，已核验）：

| tag | 常量类型 | 内容 | 首次引入 |
| --- | --- | --- | --- |
| 1 | `CONSTANT_Utf8` | 字符串字面量（名字、描述符都靠它） | 1.0.2 |
| 3 / 4 / 5 / 6 | `Integer` / `Float` / `Long` / `Double` | 数值常量（long/double 占两槽） | 1.0.2 |
| 7 | `CONSTANT_Class` | 类/接口的符号引用（指向 Utf8 全限定名） | 1.0.2 |
| 8 | `CONSTANT_String` | 字符串常量（指向 Utf8） | 1.0.2 |
| 9 / 10 / 11 | `Fieldref` / `Methodref` / `InterfaceMethodref` | 字段/方法/接口方法的符号引用（Class + NameAndType） | 1.0.2 |
| 12 | `CONSTANT_NameAndType` | 名字 + 描述符（如 `add` + `(I)I`） | 1.0.2 |
| 15 | `CONSTANT_MethodHandle` | 方法句柄（引用 kind + 目标） | **7** |
| 16 | `CONSTANT_MethodType` | 方法类型（描述符） | **7** |
| 17 | `CONSTANT_Dynamic` | 动态计算常量（JEP 309） | **11** |
| 18 | `CONSTANT_InvokeDynamic` | invokedynamic 调用点（BSM 索引 + NameAndType） | **7** |
| 19 / 20 | `CONSTANT_Module` / `CONSTANT_Package` | 模块/包（模块化） | **9** |

**机制**：`Methodref` = `Class`（哪个类）+ `NameAndType`（哪个方法、什么签名），三者又都指向 `Utf8`。这种「层层索引」让相同的名字/描述符只存一份，class 文件非常紧凑。**描述符**是方法的类型签名：`(I)I` 表示「收一个 int、返回 int」，`(Ljava/lang/String;)V` 表示「收一个 String、返回 void」——`javap` 里到处是它。

**边界**：tag 2、13、14 至今未分配；`MethodHandle`/`MethodType`/`InvokeDynamic` 是 JDK 7 为 invokedynamic 引入的（JSR 292），`Dynamic` 是 JDK 11（JEP 309），`Module`/`Package` 是 JDK 9 模块化引入的——**版本归属是高频追问点**。

### 2.4 逐段解读：一段简单代码的 javap -v

```java
public class Calc {
    private int base = 10;
    public int add(int x) {
        int sum = base + x;
        return sum;
    }
}
```

`javac -g Calc.java && javap -v -p Calc`（JDK 23 实测，节选；JDK 25 仅 major 变 69）：

```text
public class Calc
  minor version: 0
  major version: 67                         // JDK 23；JDK 25 为 69
  flags: (0x0021) ACC_PUBLIC, ACC_SUPER
  this_class: #8                            // Calc
  super_class: #2                           // java/lang/Object
  interfaces: 0, fields: 1, methods: 2, attributes: 1
Constant pool:
   #1 = Methodref          #2.#3            // java/lang/Object."<init>":()V
   #2 = Class              #4               // java/lang/Object
   #3 = NameAndType        #5:#6            // "<init>":()V
   #7 = Fieldref           #8.#9            // Calc.base:I
   #8 = Class              #10              // Calc
   #9 = NameAndType        #11:#12          // base:I
  #13 = Utf8               Code
  #16 = Utf8               (I)I             // add 的描述符
  ...
  public int add(int);
    descriptor: (I)I
    flags: (0x0001) ACC_PUBLIC
    Code:
      stack=2, locals=3, args_size=2        // 操作数栈最深 2，局部变量表 3 槽
         0: aload_0                         // this 入栈（slot 0）
         1: getfield      #7                // 取 base 字段 → 栈顶
         4: iload_1                         // 取参数 x（slot 1）→ 栈顶
         5: iadd                            // 弹出两个 int，相加，结果压栈
         6: istore_2                       // 存到 sum（slot 2）
         7: iload_2                         // 取 sum
         8: ireturn                        // 返回栈顶 int
      LineNumberTable:
        line 5: 0                           // 源码第 5 行 ↔ 字节码偏移 0
        line 6: 7
      LocalVariableTable:
        Start  Length  Slot  Name   Signature
            0       9     0  this   LCalc;
            0       9     1     x   I
            7       2     2   sum   I
SourceFile: "Calc.java"
```

逐段对应：

| javap 片段 | 对应 class 文件结构 | 作用 |
| --- | --- | --- |
| `major version: 67` | `major_version` | 版本兼容性判定 |
| `Constant pool` | `constant_pool` | 符号仓库，`#7` 等索引指向这里 |
| `flags: ACC_PUBLIC, ACC_SUPER` | `access_flags` | `ACC_SUPER` 影响 invokespecial 的 super 调用语义 |
| `Code: stack=2, locals=3` | 方法的 `Code` 属性 | **编译期确定**操作数栈最大深度、局部变量表槽数 |
| `LineNumberTable` | `Code` 的子属性 | 字节码偏移 ↔ 源码行号，异常栈定位靠它 |
| `LocalVariableTable` | `Code` 的子属性 | slot ↔ 变量名/类型，调试器靠它（`-g` 才生成） |
| `SourceFile` | 类级属性 | 源文件名 |

**关键属性速查**：

| 属性 | 位置 | 作用 |
| --- | --- | --- |
| `Code` | 方法 | 字节码指令 + max_stack/max_locals + 异常表 + 子属性 |
| `LineNumberTable` / `LocalVariableTable` | Code 内 | 行号映射 / 局部变量调试信息 |
| `Exceptions` | 方法 | 声明的受检异常（throws） |
| `SourceFile` | 类 | 源文件名 |
| `InnerClasses` / `NestHost` / `NestMembers` | 类 | 内部类关系 / 嵌套宿主与成员（JDK 11，JEP 181） |
| `BootstrapMethods` | 类 | invokedynamic 的引导方法表（见第 6 章） |
| `StackMapTable` | Code 内 | 各分支目标的栈帧类型快照，供**验证器**做类型检查（JDK 7+ 强制） |
| `Signature` | 类/方法/字段 | 泛型签名（擦除后保留，供反射读取） |

**追问：StackMapTable 干什么的？** 类加载的**验证**阶段要确认「每条指令执行前操作数栈/局部变量表的类型都合法」。有了 StackMapTable，验证器只需在分支汇合点检查类型快照，而不必做全量数据流推导——这是 JDK 7 引入「类型检查验证」（split verifier）的产物，大幅加快验证。验证与链接的完整流程见 [类加载与链接](class-loading-and-linking.md)。

---

## 3. 栈帧与执行模型

**结论**：JVM 以**栈帧（Frame）**为单位执行方法——每调用一个方法就压一个栈帧，方法返回就弹出。栈帧 = **局部变量表 + 操作数栈 + 动态链接 + 返回地址**。字节码指令几乎全是「对操作数栈压入/弹出」的操作，所以 JVM 是**基于栈的虚拟机**（区别于 Android Dalvik/ART 的基于寄存器）。

### 3.1 栈帧四件套

```mermaid
flowchart TD
    subgraph Frame["当前方法的栈帧"]
        LV["局部变量表<br/>slot 数组：this/参数/局部变量"]
        OS["操作数栈<br/>指令的工作区（LIFO）"]
        DL["动态链接<br/>指向运行时常量池的方法引用"]
        RA["返回地址<br/>方法退出后回到调用者的位置"]
    end
    LV -->|"iload/aload 取值压栈"| OS
    OS -->|"istore/astore 弹栈存值"| LV
    DL -->|"invoke* 解析符号引用"| OS
```

| 组成 | 说明 |
| --- | --- |
| 局部变量表 | slot 数组，存方法参数与局部变量；大小编译期定（`max_locals`） |
| 操作数栈 | LIFO 工作区，指令从中取操作数、把结果压回；最大深度编译期定（`max_stack`） |
| 动态链接 | 指向**运行时常量池**中该方法的符号引用，支持把符号引用解析为直接引用（见 5.6） |
| 返回地址 | 方法正常/异常退出后，恢复调用者栈帧并回到调用点继续执行 |

**为什么 max_stack/max_locals 编译期确定？** 字节码是「静态可分析」的：javac 模拟每条指令对栈的影响，算出最大深度，写进 Code 属性。JVM 据此**一次性分配**栈帧空间，运行时无需动态扩容——这是基于栈模型的效率来源，也是「字节码可被验证」的前提。

### 3.2 局部变量表与 slot

**结论**：局部变量表以 **slot（槽）** 为单位，`this` 固定在 **slot 0**（实例方法），参数依次排布，`long`/`double` 占**两个连续 slot**，其余占一个。

```java
void m(long a, int b) { ... }
// slot 0 = this（实例方法）
// slot 1,2 = a（long 占两槽）
// slot 3 = b
// 之后是方法内局部变量
```

| 规则 | 说明 |
| --- | --- |
| this 在 slot 0 | 实例方法第一个参数恒为 this；静态方法没有 this，slot 0 是第一个参数 |
| long/double 占两槽 | 64 位类型用两个 32 位 slot 存（`lload`/`dload` 一次取两槽） |
| slot 复用 | 作用域结束的变量，其 slot 可被后续变量**复用**（省空间，但影响 GC，见 3.3） |
| 访问指令 | `iload_0`~`iload_3` 是单字节快捷指令；更大索引用 `iload n`；`wide` 前缀支持 16 位索引 |

### 3.3 slot 复用对 GC 的影响（高频坑）

**结论**：局部变量表里的 slot **仍然持有对象引用**时，即使该变量已离开作用域，对象也**不会被回收**——因为 GC 把局部变量表当作 GC Root 扫描。slot 被复用（写入新值）后，旧引用才断开。

《深入理解 Java 虚拟机》的经典例子（本文用 JDK 23 + SerialGC 实测）：

```java
static void a() {
    { byte[] placeholder = new byte[64 * 1024 * 1024]; }  // 离开作用域
    System.gc();   // 期望回收 64MB
}
static void b() {
    { byte[] placeholder = new byte[64 * 1024 * 1024]; }
    int x = 0;     // 关键：x 复用了 placeholder 的 slot 0
    System.gc();
}
```

字节码（`javap -c`）显示差异只在 `System.gc()` 前多了 `iconst_0 / istore_0`：

```text
a():  0: ldc 67108864 / 2: newarray byte / 4: astore_0 / 5: invokestatic System.gc / 8: return
b():  ... / 4: astore_0 / 5: iconst_0 / 6: istore_0 / 7: invokestatic System.gc / 10: return
```

实测 GC 日志（`java -XX:+UseSerialGC -Xmx200m -Xlog:gc`）：

```text
case a:  GC(0) Pause Full (System.gc()) 68M->65M(193M)   // 64MB 没回收！slot 0 仍引用它
case b:  GC(0) Pause Full (System.gc()) 68M->1M(193M)    // 回收了，slot 0 被 int x 覆盖
```

**机制**：a() 中 `placeholder` 出了作用域，但它的 slot 0 没有被任何新变量复用，局部变量表里那个引用还在，GC 扫描栈帧时认为对象仍可达。b() 中 `int x = 0` 复用了 slot 0，把对象引用覆盖成 int，引用断开，对象可回收。

**边界/代价**：这不是「内存泄漏」bug，而是**基于栈的 GC Root 扫描的固有行为**。实践中极少需要手动「置 null 帮助 GC」——现代 JIT 编译后的代码用**精确的 oop map**（只标记真正存活的引用槽），不受解释器 slot 复用影响；这个现象主要在**解释执行**（`-Xint`）或方法刚进入还没 JIT 时明显。真正要警惕的是**长生命周期方法里的大对象局部变量**（如一个跑很久的循环方法里 new 了大数组又一直不用）。GC Root 与可达性分析的完整讨论见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)。

**追问：手动 `obj = null` 能帮 GC 吗？** 在解释执行且 slot 未被复用的场景下能断开引用；但 JIT 后靠 oop map 精确标记，置 null 通常无意义。不要把它当常规优化手段。

### 3.4 i++ 与 ++i 的字节码差异

**结论**：`i++` 是「先取旧值、再自增」，`++i` 是「先自增、再取新值」——差异体现在 `iload` 与 `iinc` 的**顺序**。`iinc` 是少数**直接改局部变量表、不经过操作数栈**的指令。

```java
static int post(int i) { return i++; }
static int pre(int i)  { return ++i; }
```

`javap -c Inc`（实测）：

```text
static int post(int);          // i++
   0: iload_0                  // 先把旧值 i 压栈（作为返回值）
   1: iinc    0, 1             // 再把 slot 0 的 i 加 1（不影响栈顶的旧值）
   4: ireturn                  // 返回栈顶的旧值

static int pre(int);           // ++i
   0: iinc    0, 1             // 先自增 slot 0
   3: iload_0                  // 再取新值压栈
   4: ireturn                  // 返回新值
```

**实践/追问**：这解释了「`int i = 0; i = i++;` 之后 i 还是 0」——`i++` 把旧值 0 压栈，`iinc` 把 slot 改成 1，但赋值 `istore` 又把栈顶的旧值 0 写回 slot，覆盖成 0。也解释了并发里 `i++` 非原子：它是「读-改-写」多条指令，交错执行会丢更新（详见 [并发总结](../concurrency/summary.md) 的原子性讨论）。

### 3.5 字节码执行循环

```mermaid
flowchart TD
    A["取当前字节码（pc 指向）"] --> B["查分派表找到对应模板/处理逻辑"]
    B --> C{"需要解析符号引用?<br/>（首次 invoke*/getfield 等）"}
    C -->|是| D["调用 VM 运行时解析<br/>InterpreterRuntime::resolve_from_cache"]
    D --> E["把直接引用写回常量池缓存"]
    C -->|否| E2["直接执行指令语义<br/>（压栈/弹栈/算术/跳转）"]
    E --> E2
    E2 --> F{"方法返回?"}
    F -->|否| G["pc 前进到下一条指令"] --> A
    F -->|是| H["弹出栈帧，恢复调用者，回到返回地址"]
```

解释器就是这个循环的汇编实现；JIT 则把整段热点字节码编译成机器码，跳过逐条解释。两者的协作边界见第 7 章与 [JIT 编译与优化](jit-compilation-and-optimizations.md)。

---

## 4. 指令分类速查

**结论**：JVM 指令集按功能分七类，助记符带**类型前缀**：`i`=int、`l`=long、`f`=float、`d`=double、`a`=reference（对象引用）、`b`=byte、`c`=char、`s`=short。大多数指令只支持 int/long/float/double/reference，byte/char/short 运算时**先提升为 int**。

| 类别 | 代表指令 | 说明 |
| --- | --- | --- |
| 加载与存储 | `iload`/`lload`/`fload`/`dload`/`aload`、`istore`/`astore`、`iconst_0`~`5`、`bipush`/`sipush`、`ldc` | 局部变量表 ⇄ 操作数栈；`ldc` 从常量池取常量 |
| 算术 | `iadd`/`isub`/`imul`/`idiv`/`irem`、`iinc`、`lneg`、`dadd` | 弹栈计算、结果压栈；`iinc` 直接改局部变量 |
| 类型转换 | `i2l`/`i2f`/`i2b`/`i2c`/`i2s`、`l2i`、`d2i`、`checkcast` | 宽化/窄化；`checkcast` 做引用类型强转检查 |
| 对象与数组 | `new`/`newarray`/`anewarray`/`multianewarray`、`getfield`/`putfield`/`getstatic`/`putstatic`、`arraylength`、`instanceof` | 创建/字段读写/数组；字段访问走常量池符号引用 |
| 操作数栈管理 | `pop`/`pop2`、`dup`/`dup2`、`swap` | 直接操纵栈顶（`new` 后常跟 `dup` 复制引用给构造器） |
| 控制转移 | `ifeq`/`ifne`/`if_icmp*`、`goto`、`tableswitch`/`lookupswitch` | 条件/无条件跳转；switch 密集用 tableswitch、稀疏用 lookupswitch |
| 方法调用与返回 | `invokevirtual`/`invokespecial`/`invokestatic`/`invokeinterface`/`invokedynamic`、`ireturn`/`lreturn`/`areturn`/`return` | 见第 5 章；返回指令按返回类型分 |
| 异常与同步 | `athrow`、`monitorenter`/`monitorexit` | 抛异常；进入/退出 monitor |

几个值得单独说的形态：

- **`new` + `dup` + `invokespecial`**：`new` 分配对象并把引用压栈，`dup` 复制一份（因为构造器会消耗一个引用），`invokespecial <init>` 调构造器，栈顶留下初始化好的对象引用。第 5.2 节 `Dispatch` 的 `new Dog()` 正是这个三段式。
- **`tableswitch` vs `lookupswitch`**：case 值连续（如 1,2,3,4）用 `tableswitch`（索引直接跳转，O(1)）；case 值稀疏（如 1,100,10000）用 `lookupswitch`（键值对二分查找，O(log n)）。javac 自动选择。
- **`monitorenter`/`monitorexit`**：synchronized 块的字节码形态是「`monitorenter` … 正常路径 `monitorexit` … 异常路径也 `monitorexit` 再 `athrow`」，编译器生成**两份 monitorexit + 异常表**保证异常时也释放锁（实测 `Sync.m()` 的异常表有两条 `any` 项）。本文只讲字节码形态，**锁语义、对象头 Mark Word、锁升级、ObjectMonitor 全部归 [synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)**。synchronized 方法则不用这两条指令，而是靠方法访问标志 `ACC_SYNCHRONIZED` 隐式加锁。

**追问：为什么没有 byte/short 的加法指令？** JVM 指令集为紧凑起见，byte/char/short/boolean 在运算时统一提升为 int，用 `iadd` 等即可，结果再按需 `i2b`/`i2s` 截断。这减少了指令数量，也是「`byte b = 1; b = b + 1;` 编译报错（int 不能直接赋给 byte）」的底层原因。

---

## 5. 五条 invoke 指令与方法分派（核心）

**结论**：五条 invoke 指令对应五种调用语义——`invokestatic`/`invokespecial` 是**静态分派**（目标在解析期确定），`invokevirtual`/`invokeinterface` 是**动态分派**（运行时按接收者实际类型查表），`invokedynamic` 把链接逻辑**交给用户代码**（BootstrapMethod）。**重载（overload）是静态分派、重写（override）是动态分派**，这是整章的总纲。

### 5.1 五条指令速查

| 指令 | 调用目标 | 分派 | 解析产物 |
| --- | --- | --- | --- |
| `invokestatic` | 静态方法 | 静态 | 直接引用（Method*），无需接收者 |
| `invokespecial` | 构造器 `<init>`、本类 private 方法、super 调用、private 接口方法 | 静态 | 直接引用，**不走 vtable** |
| `invokevirtual` | 普通实例方法（public/protected/包可见，含 final） | 动态 | **vtable 索引**，运行时按接收者类型查表 |
| `invokeinterface` | 接口方法 | 动态 | **itable 索引**，运行时搜索接收者 itable |
| `invokedynamic` | 由 BootstrapMethod 动态决定 | 用户自定义 | CallSite（方法句柄），见第 6 章 |

**机制**：所有 invoke 指令的操作数都是**常量池索引**（指向 Methodref/InterfaceMethodref/InvokeDynamic）。首次执行时把符号引用解析成直接引用并缓存（见 5.6），之后复用。`invokeinterface` 还多一个 count 操作数（参数槽数 + 1），`javap` 里显示为 `invokeinterface #42, 2`。

**边界**：`invokevirtual` 也用于 **final 实例方法**——javac 仍发 invokevirtual，但 JVM 知道 final 方法不可重写，可当作静态绑定优化（去虚化）。`invokespecial` 的「special」就在于它**绕过动态分派**：构造器、private、super 都不需要查 vtable。

### 5.2 静态分派：重载在编译期定

**结论**：重载（同名不同参）的目标在**编译期**按**参数的声明类型（静态类型）** 选定，写死进字节码的常量池索引——运行时不看实际类型。

```java
static class Animal {}
static class Dog extends Animal {}
static void feed(Animal a) { System.out.println("feed Animal"); }
static void feed(Dog d)    { System.out.println("feed Dog"); }

Animal a = new Dog();
feed(a);   // 输出 "feed Animal"！
```

`javap -c`（实测）显示 `feed(a)` 编译成 `invokestatic feed:(LDispatch$Animal;)V`——**签名里写死了 Animal**，因为 `a` 的声明类型是 Animal。尽管实际对象是 Dog，重载选择只看声明类型。

**经典歧义例题**（`null` 实参，实测验证）：

```java
static void f(Object o) {}
static void f(char[] c) {}
f(null);   // 选 f(char[])：char[] 比 Object 更具体（most specific）
```

编译器选「最具体」的重载：`char[]` 是 `Object` 的子类型，比 `Object` 更具体，故选 `f(char[])`（实测输出 `char[]`）。但**再加一个 `f(String)`**：

```java
static void f(Object o) {}
static void f(String s) {}
static void f(char[] c) {}
f(null);   // 编译错误：对 f 的引用不明确
```

`String` 和 `char[]` 互不为子类型，无法判断谁更具体 → **编译期报「reference to f is ambiguous」**（实测 javac 报错）。这正说明重载决议是**编译期**的静态行为。

**追问：为什么重载编译期定？** 因为重载候选的区分靠**参数类型签名**，而签名在编译期就完全已知；把选择推迟到运行时既无必要也增加开销。动态分派只用于「同一签名、不同实现」的重写场景。

### 5.3 动态分派：重写在运行期定

**结论**：重写（子类覆盖父类同签名方法）的目标在**运行时**按**接收者的实际类型**确定，靠 `invokevirtual` 查 **vtable（虚方法表）**。

```java
Animal a = new Dog();
a.speak();   // invokevirtual Animal.speak，但实际执行 Dog.speak → 输出 "dog"
```

`javap -c`（实测）：`a.speak()` 编译成 `invokevirtual Dispatch$Animal.speak:()V`——常量池里写的是**声明类型 Animal 的方法**，但运行时拿 `a` 的实际类型 Dog 去查表，命中 Dog 重写的版本。**「编译期看声明、运行期看实际」** 就是动态分派。

### 5.4 invokevirtual 的 vtable 查找

**结论**：每个类在**链接阶段**构建一张 vtable，子类继承父类表项、重写的方法**替换**对应表项（索引不变）。invokevirtual 解析时确定**固定的 vtable 索引**，运行时只需「接收者 klass → vtable[索引]」一步取到 Method*。

```mermaid
flowchart LR
    A["invokevirtual #32<br/>Animal.speak"] --> B["首次执行：解析出<br/>speak 在 vtable 的索引 i"]
    B --> C["缓存索引 i 到常量池缓存"]
    C --> D["运行时：取接收者实际 klass（Dog）"]
    D --> E["Dog.vtable[i] → Dog.speak 的 Method*"]
    E --> F["调用目标方法"]
```

**机制**（源码锚点，jdk25u 已核验）：

- vtable 是**嵌入在 InstanceKlass 里的变长数组**（`klassVtable` 注释：「abstracts the variable-length vtable that is embedded in InstanceKlass」）。
- 构建时 `klassVtable::initialize_from_super` 先拷贝父类表，`update_inherited_vtable`/`needs_new_vtable_entry` 判断重写：子类重写的方法**复用父类的索引**（替换 Method*），新增方法追加新索引。这保证「同一个方法在继承链上索引恒定」，是 invokevirtual 能用固定索引的前提。
- 解析由 `LinkResolver::resolve_invoke` → `resolve_invokevirtual` → `lookup_instance_method_in_klasses` 完成，找到方法后确定 vtable 索引，`CallInfo` 标记为 `vtable_call`。

**为什么快**：索引在**解析期一次性确定**，运行时是**定长偏移寻址**（klass + 固定 offset），O(1)，与继承深度无关。

### 5.5 invokeinterface 的 itable 搜索：为什么更慢

**结论**：接口方法用 **itable（接口方法表）**。一个类可实现多个接口，itable 是「**接口偏移表 + 各接口方法表**」的两级结构；invokeinterface 运行时必须**先在偏移表里搜索目标接口**，才能定位方法表——这个搜索是**变长的**，比 vtable 的定长寻址慢。

```mermaid
flowchart LR
    A["invokeinterface<br/>Greeter.greet"] --> B["解析出 itable 索引 + 目标接口"]
    B --> C["取接收者实际 klass"]
    C --> D["遍历 itable 偏移表<br/>逐个比对接口，找到 Greeter 的偏移"]
    D --> E["跳到 Greeter 的方法表<br/>按 itable 索引取 Method*"]
    E --> F["调用目标方法"]
```

**机制**（`klassItable`，jdk25u `klassVtable.hpp` 已核验）：itable 布局是 `itableOffsetEntry[]`（每项 = 接口 Klass* + 偏移）后跟各接口的 `itableMethodEntry[]`。运行时 `invokeinterface` 拿着目标接口，**线性扫描偏移表**找到匹配项，再按解析期确定的 itable 索引取方法。

**为什么比 invokevirtual 慢**：

| 维度 | invokevirtual（vtable） | invokeinterface（itable） |
| --- | --- | --- |
| 寻址 | 固定索引，一步偏移寻址 | 先**搜索接口**（变长，取决于实现的接口数），再索引 |
| 索引稳定性 | 同一方法在继承链索引恒定 | 同一接口在不同实现类的 itable 偏移**不同** |
| 复杂度 | O(1) | 搜索 O(接口数)，最坏线性 |

根因：**类是单继承**，vtable 索引可以全继承链统一；**接口是多实现**，同一个接口在不同类的 itable 里位置不固定，只能运行时搜索。

**边界/代价（高级）**：这是**解释器层面**的差距。JIT 编译后，invokeinterface 调用点会用**内联缓存（inline cache）** 记住「上次接收者类型 → 目标方法」，单态/双态调用点直接命中，**几乎抹平与 invokevirtual 的差距**；只有 megamorphic（接收者类型高度多样）调用点才退化。所以「invokeinterface 慢」要加限定：**解释执行或 megamorphic 场景下慢，热点单态调用经 JIT 后差距很小**。内联缓存与去虚化细节见 [JIT 编译与优化](jit-compilation-and-optimizations.md)。

**追问：接口方法能不能也用固定索引？** 有研究/实现尝试给接口方法全局统一索引，但会带来表膨胀与类卸载复杂性，HotSpot 主线仍用「偏移表搜索 + JIT 内联缓存」的组合。

### 5.6 解析时机与方法表构建

**结论**：invoke 指令的符号引用在**首次执行时惰性解析**（lazy resolution），解析结果缓存到**常量池缓存（ConstantPoolCache）**；而 **vtable/itable 在类加载的「链接」阶段构建**（验证 + 方法重写之后、初始化之前），**不是初始化阶段**。

**机制**（源码锚点，jdk25u 已核验）：

- 首次执行 invoke 时，模板解释器发现常量池缓存项未解析，陷入 VM 运行时 `InterpreterRuntime::resolve_from_cache`（`src/hotspot/share/interpreter/interpreterRuntime.cpp`）。它按字节码分派：`invokevirtual/invokespecial/invokestatic/invokeinterface` → `resolve_invoke` → `LinkResolver::resolve_invoke`（`src/hotspot/share/interpreter/linkResolver.cpp`）；`invokedynamic` → `resolve_invokedynamic`。
- 解析完成后 `InterpreterRuntime::update_invoke_cp_cache_entry` 按 `CallInfo::call_kind()` 写缓存：`direct_call`（static/special）、`vtable_call`（virtual，存索引）、`itable_call`（interface，存索引）。**之后同一调用点直接读缓存，不再解析**。
- vtable/itable 构建在 `InstanceKlass::link_class_impl`（`src/hotspot/share/oops/instanceKlass.cpp`）：

```cpp
// Initialize the vtable and interface table after
// methods have been rewritten since rewrite may
// fabricate new Method*s.
if (need_init_table) {
    vtable().initialize_vtable_and_check_constraints(CHECK_false);
    itable().initialize_itable_and_check_constraints(CHECK_false);
}
```

注释明确：在**方法重写（rewriting）之后**构建（因为重写可能造出新的 Method*），且 `initialize_impl`（初始化）会先 `link_class`——**所以方法表先于初始化就位**。

**边界/澄清（高频误区）**：很多资料说「方法表在初始化阶段构建」，**不准确**。准确顺序是：加载 → 验证 → 准备 → **链接完成（方法重写后构建 vtable/itable）** → 初始化（执行 `<clinit>`）；**解析是惰性的，可在初始化之后发生，与建表不是同一事件**。方法表属于链接产物。类加载各阶段的完整边界见 [类加载与链接](class-loading-and-linking.md)。

**追问：为什么惰性解析而不是加载时全解析？** 很多方法可能永远不被调用，提前解析浪费启动时间与内存；惰性解析把成本摊到首次调用，配合缓存后续零开销。这也是「动态链接」的含义——符号引用到直接引用的转换推迟到运行时。

---

## 6. invokedynamic 与 Lambda

**结论**：`invokedynamic`（JDK 7，JSR 292）把「调用目标如何确定」从 JVM 硬编码改为**用户代码（BootstrapMethod）决定**：首次执行时调 BSM，返回一个 `CallSite`（内含方法句柄），之后调用点绑定到该句柄。它是 **lambda 表达式**和 **JDK 9+ 字符串拼接**的底层机制。

### 6.1 链接流程与 BootstrapMethods 属性

```mermaid
sequenceDiagram
    participant BC as invokedynamic 指令
    participant VM as JVM 链接
    participant BSM as BootstrapMethod<br/>(LambdaMetafactory.metafactory)
    participant CS as CallSite
    BC->>VM: 首次执行，查 BootstrapMethods 属性
    VM->>BSM: 调用引导方法（Lookup, 名字, 类型, 静态参数...）
    BSM->>BSM: 生成/复用实现类，构造方法句柄
    BSM-->>VM: 返回 CallSite（绑定目标句柄）
    VM-->>BC: 缓存 CallSite，后续调用直接走句柄
```

class 文件里，`invokedynamic` 指令指向常量池的 `CONSTANT_InvokeDynamic`（tag 18），它记录 **BootstrapMethods 属性中的 BSM 索引 + NameAndType**。`BootstrapMethods` 是类级属性，每项 = 一个 `MethodHandle`（指向 BSM，如 `LambdaMetafactory.metafactory`）+ 一组静态参数。

### 6.2 lambda vs 匿名内部类：字节码差异

```java
static Runnable lambda()    { return () -> System.out.println("hi"); }
static Runnable anonymous() { return new Runnable() {
    public void run() { System.out.println("hi"); }
}; }
```

`javap -v -p Indy`（JDK 23 实测，节选）：

```text
static java.lang.Runnable lambda();
   0: invokedynamic #7,  0    // InvokeDynamic #0:run:()Ljava/lang/Runnable;
   5: areturn

static java.lang.Runnable anonymous();
   0: new           #11       // class Indy$1
   3: dup
   4: invokespecial #13       // Indy$1."<init>":()V
   7: areturn

private static void lambda$lambda$0();      // lambda 体被脱糖成这个方法
   flags: (0x100a) ACC_PRIVATE, ACC_STATIC, ACC_SYNTHETIC
   0: getstatic System.out / 3: ldc "hi" / 5: invokevirtual println / 8: return

BootstrapMethods:
  0: #55 REF_invokeStatic java/lang/invoke/LambdaMetafactory.metafactory:(...)Ljava/lang/invoke/CallSite;
    Method arguments:
      #49 ()V                                  // samMethodType：接口方法签名
      #50 REF_invokeStatic Indy.lambda$lambda$0:()V   // implMethod：脱糖后的实现
      #49 ()V                                  // instantiatedMethodType
```

| 维度 | lambda | 匿名内部类 |
| --- | --- | --- |
| 字节码 | 一条 `invokedynamic` | `new` + `dup` + `invokespecial` |
| 实现类生成时机 | **运行时**由 `LambdaMetafactory` 动态生成（隐藏类） | **编译期**就生成 `Indy$1.class` |
| lambda 体 | 脱糖成宿主类的 `lambda$xxx$0` 合成方法 | 写在匿名类的 `run()` 里 |
| 类文件数量 | 不额外产生 `$1.class`（运行时隐藏类） | 每个匿名类一个 `.class` |
| 无捕获实例 | 可缓存为**单例**（每次返回同一对象） | 每次 `new` 一个新对象 |

**机制**（Java 侧锚点，jdk25u 已核验）：`java.lang.invoke.LambdaMetafactory#metafactory`（`src/java.base/share/classes/java/lang/invoke/LambdaMetafactory.java`）接收 `MethodHandles.Lookup caller`、接口方法名/类型、实现方法句柄等，返回 `CallSite`。其 javadoc 明确推荐机制：「把 lambda 体脱糖成一个方法，用 invokedynamic 调用点描述函数式接口方法与脱糖实现方法，返回实现目标类型的对象」。生成的实现类是**隐藏类（hidden class，JDK 15 JEP 371）**，不能被其他类直接引用、可随宿主类卸载。

**边界/代价**：lambda 首次调用要付出 BSM 链接 + 类生成的成本（启动期略慢），但**之后调用点绑定句柄、可被 JIT 内联**，且无捕获 lambda 复用单例、不产生对象分配。匿名内部类每次 new 有分配开销，但链接成本在编译期已付。**热点路径上 lambda 通常更优**；「lambda 一定比匿名类快」不成立——冷启动/一次性调用场景差距可忽略甚至反转。

**追问：lambda 能访问 this 吗？** 能，lambda 不引入新的 this 作用域（匿名内部类的 this 指向匿名类自身）。捕获了外部变量的 lambda，其脱糖方法会带上捕获参数，BSM 生成的句柄绑定这些值。

### 6.3 JDK 9+ 字符串拼接改用 invokedynamic（JEP 280）

**结论**：JDK 8 把 `"hello " + name` 编译成 `StringBuilder.append` 链；**JDK 9 起（JEP 280）改为一条 `invokedynamic` 调用 `StringConcatFactory#makeConcatWithConstants`**，把「怎么拼接」的策略从字节码硬编码推迟到运行时决定。

JDK 8 实测（`javap -c`）：

```text
static String concat(String);
   0: new StringBuilder / 3: dup / 4: invokespecial <init>
   7: ldc "hello" / 9: invokevirtual append
  12: aload_0 / 13: invokevirtual append
  16: invokevirtual toString / 19: areturn
```

JDK 9+（JDK 23 实测）：

```text
static String concat(String);
   0: aload_0
   1: invokedynamic #14,  0   // makeConcatWithConstants:(Ljava/lang/String;)Ljava/lang/String;
   6: areturn

BootstrapMethods:
  1: #62 REF_invokeStatic java/lang/invoke/StringConcatFactory.makeConcatWithConstants:(...)
    Method arguments:
      #53 = String 常量，内容为 recipe："hello " + 一个参数占位符
```

那个 `#53` 字符串常量是**配方（recipe）**：固定文本 `hello ` 后跟一个**占位符**（class 文件里用控制字符 U+0001 标记，`javap` 会转义显示），每个占位符对应一个动态参数。`StringConcatFactory` 在链接时读 recipe，知道「哪些是常量、哪些位置插动态值、各是什么类型」，据此生成最优拼接逻辑。

**为什么改 invokedynamic（JEP 280 的动机，已对照官方 JEP 核验）**：

| 旧方案（StringBuilder 硬编码）的问题 | indy 方案如何解决 |
| --- | --- |
| 拼接策略焊死在字节码里，想优化必须改 javac、让用户重新编译 | 字节码只声明「我要拼接」的**意图**，具体策略运行时由 BSM 决定，**同一份字节码在新 JVM 上自动更快** |
| JIT 靠 `-XX:+OptimizeStringConcat` 识别 append 链做预分配，官方评价其「脆弱、难扩展维护」 | 策略集中在 `StringConcatFactory`，可独立演进、可切换多种实现，不依赖脆弱的模式识别 |
| 默认 StringBuilder 初始容量常不够，扩容拷贝浪费 | BSM 可按 recipe 精确预估长度、一次性分配，int 等原始类型**免装箱**直接拼 |

JEP 280 明确目标：「生成稳定、面向未来的字节码序列」「在不改动 javac 的前提下构建优化的拼接处理器」。默认策略（`MH_INLINE_SIZED_EXACT`）生成 MethodHandle 链，精确计算长度后一次性拷贝。

**边界/代价**：indy 拼接把成本从「每次调用 new StringBuilder」转移到「首次链接生成句柄」，**启动期略增开销**（JEP 280 自己也把 startup 列为风险），但热点调用更快、更省。对超高频短拼接收益明显；对一次性拼接差距可忽略。**不要为了「性能」手动把 `+` 改回 StringBuilder**——那等于放弃 JVM 的优化空间，是开倒车。

### 6.4 invokedynamic 的选型视角

**结论**：invokedynamic 的价值是**把「调用目标的决定权」从 JVM 规范层下放到库作者层**，让语言实现者（Kotlin/Scala 的 invokedynamic 用法、Java 的 lambda/字符串拼接）能在**不改字节码格式、不增加新指令**的前提下演进调用语义。

| 对比 | 传统 invoke（static/special/virtual/interface） | invokedynamic |
| --- | --- | --- |
| 链接规则 | JVM 规范硬编码 | 用户 BSM 自定义 |
| 目标确定 | 解析期/运行期查表 | 首次执行调 BSM，返回 CallSite |
| 典型用途 | 普通方法调用 | lambda、字符串拼接、动态语言方法分派、字段访问代理 |
| 代价 | 无额外链接成本 | 首次链接成本 + 常量池/BootstrapMethods  footprint |

**实践**：业务代码几乎不直接写 invokedynamic（它是编译器/库的底层工具），但理解它能解释「为什么 lambda 不产生 `$1.class`」「为什么字符串拼接字节码 JDK 8 和 17 不一样」「为什么 GraalVM native image 要对 indy 做 AOT 处理」。动态语言在 JVM 上的分派优化见 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)。

---

## 7. 解释器：模板解释器与执行循环

**结论**：HotSpot 默认用**模板解释器（Template Interpreter）**——为每条字节码预生成一段**汇编模板**，执行时直接跳模板，比「C++ 循环逐条 switch」快得多。历史上还有个 **C++ 字节码解释器**，如今**只服务于 Zero VM**（无模板解释器的平台的兜底），已不在主流路径。

### 7.1 模板解释器 vs C++ 解释器

| 维度 | 模板解释器（默认） | C++ 字节码解释器 |
| --- | --- | --- |
| 实现 | 每条字节码 → 一段汇编模板，启动时生成 | 一个大 C++ 函数，`switch(bytecode)` 逐条解释 |
| 性能 | 高（模板是机器码，省去 switch 分派开销） | 低（每条指令走 C++ 分派） |
| 源码 | `TemplateTable` / `TemplateInterpreter` | `bytecodeInterpreter.cpp` |
| 现状（jdk25u） | 主流平台默认 | **已移到 `interpreter/zero/`，仅 Zero VM 使用** |

**机制**（源码锚点，jdk25u 已核验）：

- `TemplateTable`（`src/hotspot/share/interpreter/templateTable.hpp`）为每条字节码登记一个 `Template`，注释明确：「为每条字节码分配一个模板，用于按需生成该字节码的实现」。`TemplateTable::initialize` 用一组 `def(...)` 把字节码映射到生成函数（如 `iload()`、`invokevirtual(int)`、`tableswitch()`），`Template::generate(InterpreterMacroAssembler*)` 产出汇编。
- `TemplateInterpreter`（`src/hotspot/share/interpreter/templateInterpreter.hpp`）持有**分派表 `DispatchTable`**，本质是「字节码 → 模板入口地址」的跳转表，执行循环就是「取字节码 → 查表 → 跳模板 → 模板末尾再取下一条」。
- C++ 解释器 `bytecodeInterpreter.cpp` 在 jdk25u 里位于 `src/hotspot/share/interpreter/zero/`，配套 `zeroInterpreter.hpp`——**它现在是 Zero 解释器的实现**，不再是「-Xint 切换的那个解释器」。

**边界/澄清（高频误区）**：很多老资料说「`-Xint` 让 HotSpot 从模板解释器切到 C++ 解释器」——**对现代 HotSpot 不成立**。`-Xint` 只是**关闭 JIT、强制纯解释执行**，用的仍是模板解释器（只是不编译热点）。C++ 解释器只在 Zero 这种没有汇编模板的移植版本里出现。把「-Xint = C++ 解释器」当结论是版本过时的错误。

### 7.2 栈顶缓存（TOSCA）

**结论**：模板解释器用**栈顶缓存（Top-Of-Stack Caching，TOSCA）** 把操作数栈栈顶的一两个值缓存在**寄存器**里，减少「每条指令都读写内存栈」的开销。

**机制**：`TemplateInterpreter` 的分派表是二维的——`_table[number_of_states][length]`，源码注释「indexed by tosca and bytecode」：**按「栈顶缓存状态 × 字节码」索引**。每个 `Template` 记录 `_tos_in`/`_tos_out`（执行前/后栈顶缓存状态，`TosState`），`TemplateTable::transition` 负责状态衔接。例如 `iadd` 的模板知道两个操作数可能已在寄存器，直接相加，不必先存回内存栈再取出。

**边界**：TOSCA 是解释器层面的微优化，收益有限（解释执行本身就慢）；真正的性能大头在 JIT。理解它有助于读懂模板解释器源码，但面试不必展开寄存器分配细节。

### 7.3 为什么默认模板解释器 + 与 JIT 的边界

**结论**：模板解释器兼顾「启动即可执行」（无需等编译）与「比 C++ 解释快」；JIT 负责把**热点代码**编译成高质量机器码。两者是**分层协作**：解释器保底 + 收集 profiling，JIT 提速。

```mermaid
flowchart LR
    A["方法首次调用"] --> B["模板解释器执行<br/>+ 计数器/回边计数 profiling"]
    B --> C{"达到编译阈值?"}
    C -->|否| B
    C -->|是| D["JIT 编译成机器码<br/>（C1/C2 分层）"]
    D --> E["后续调用直接跑机器码"]
    E --> F{"假设失效?<br/>（类加载/去虚化失败）"}
    F -->|是| G["去优化 deopt<br/>回退解释器"] --> B
```

**边界**：解释器与 JIT 的切换、分层编译（Tiered）、内联缓存、去优化是 JIT 专题的核心，本文只给边界——**字节码是两者的共同输入**：解释器逐条解释它，JIT 把它编译成机器码。编译阈值、C1/C2 分工、逃逸分析等见 [JIT 编译与优化](jit-compilation-and-optimizations.md)。

**追问：为什么不一开始就全部 JIT？** 编译本身耗时耗内存，大量方法只执行一两次，编译它们得不偿失。「解释启动 + 热点编译」是启动速度与峰值性能的折中；GraalVM native image 则走另一条路——构建期 AOT 全编译，换启动速度、牺牲部分动态性。

---

## 8. 异常表与 finally

**结论**：JVM 的异常处理不靠指令跳转，而靠 Code 属性里的**异常表（exception_table）**——每条记录「`[from, to)` 范围内抛出 `type` 类型异常就跳到 `target`」。`finally` 的「无论如何都执行」语义，是编译器**把 finally 块复制多份 + 异常表兜底 rethrow** 实现的。

### 8.1 exception_table 四元组

| 字段 | 含义 |
| --- | --- |
| `from` / `to` | 监控的字节码范围 `[from, to)`（左闭右开） |
| `target` | 命中后跳转的处理器偏移 |
| `type` | 捕获的异常类型（常量池 Class 索引）；**0 表示 any**（捕获一切，用于 finally/synchronized） |

`catch (IOException e)` 编译成一条 `type = IOException` 的记录；`finally` 和 synchronized 块用 `type = 0`（any）兜住所有异常。

### 8.2 finally 为什么被复制多份

```java
static int f() {
    try { return 1; }
    finally { System.out.println("finally"); }
}
```

`javap -c FinallyDemo`（实测）：

```text
static int f();
   0: iconst_1            // try 体：准备返回值 1
   1: istore_0            // 暂存到 slot 0
   2: getstatic System.out
   5: ldc "finally"
   7: invokevirtual println     // ← finally 块（正常路径副本）
  10: iload_0
  11: ireturn             // 返回暂存的 1
  12: astore_1            // ← 异常路径：先存住异常对象
  13: getstatic System.out
  16: ldc "finally"
  18: invokevirtual println     // ← finally 块（异常路径副本，与上面重复）
  21: aload_1
  22: athrow              // 兜底 rethrow：把异常重新抛出去
Exception table:
   from    to  target type
       0     2    12   any       // try 体 [0,2) 抛任何异常 → 跳到 12
```

**机制**：finally 块在字节码里出现**两次**——正常返回路径一份（偏移 2~7）、异常路径一份（偏移 13~18）。异常表用 `any` 把 try 体的任何异常导向偏移 12，执行完 finally 副本后 `athrow` 把异常继续抛出。**「复制 + 兜底 rethrow」就是 finally 语义的全部实现**，JVM 本身没有 finally 指令。

**边界/代价**：多个 return/多个 catch 会让 finally 副本进一步增多，方法字节码膨胀。这也解释了一个经典坑——**finally 里 return 会吞掉 try 的返回值/异常**（因为 finally 副本的 return 直接覆盖了暂存值）。`try { return 1; } finally { return 2; }` 返回 2，且 try 里抛的异常会被 finally 的 return 吞掉。

### 8.3 try-with-resources 的字节码形态

```java
static void twr(InputStream in) throws IOException {
    try (InputStream r = in) { r.read(); }
}
```

`javap -c`（实测，节选关键指令）：

```text
   3: invokevirtual InputStream.read:()I
   ...
  12: invokevirtual InputStream.close:()V      // 正常路径关闭
  18: astore_2                                  // 异常路径：存住主异常
  24: invokevirtual InputStream.close:()V      // 异常路径也要关闭
  30: astore_3                                  // 存住 close 抛出的异常
  33: invokevirtual Throwable.addSuppressed:(Ljava/lang/Throwable;)V  // 关键
  37: athrow                                    // 抛主异常
Exception table:
   from    to  target type
       2     7    18   Class java/lang/Throwable   // 业务异常 → 关闭资源
      23    27    30   Class java/lang/Throwable   // close 异常 → addSuppressed
```

**机制**：try-with-resources 编译成「正常/异常两条路径都调 `close()`」+ 异常表。当**业务异常和 close 异常同时发生**时，用 `Throwable#addSuppressed` 把 close 异常挂到主异常的 suppressed 列表，再抛主异常——**主异常不被掩盖**。这是 JDK 7 引入的语法，字节码层面就是 addSuppressed 调用 + 双层异常表。

**追问：为什么不用 finally 手写关闭？** 手写 `finally { r.close(); }` 时，若 close 抛异常会**覆盖** try 里的业务异常（见 8.2 的吞异常坑），丢失真正的错误根因。try-with-resources 用 addSuppressed 保留两者，这是它优于手写 finally 的核心。

---

## 9. 边界与实践：javap 排查与字节码增强

### 9.1 用 javap 确认编译器行为

**结论**：遇到「这段代码到底生成了什么」的疑问，`javap -v` 是最终裁判——不要凭印象，看真实字节码。

| 疑问 | javap 看什么 |
| --- | --- |
| 字符串拼接用了 StringBuilder 还是 indy？ | 方法体是 append 链还是 `invokedynamic makeConcatWithConstants`（判断 JDK 版本行为） |
| lambda 生成了几个类？ | 有无 `invokedynamic` + BootstrapMethods；lambda 体脱糖成哪个 `lambda$xxx` 方法 |
| 泛型擦除后桥方法长什么样？ | `ACC_BRIDGE, ACC_SYNTHETIC` 的方法（见 9.2） |
| finally/try-with-resources 怎么展开？ | 异常表 + finally 副本 + addSuppressed（见第 8 章） |
| 内部类访问外部 private 成员？ | JDK 8 看 `access$000`；JDK 11+ 看直接调用 + NestMembers（见 9.2） |

**实践**：线上排查「为什么这个 jar 在新 JDK 上行为变了」「为什么反射拿到的方法和源码不一致」时，`javap -v -p` 目标类，对照常量池、方法标志、异常表，往往一眼定位。配合 [性能工具与排查](performance-tools-and-troubleshooting.md) 的 Arthas `jad`/`sc` 可在线反编译运行中的类。

### 9.2 桥方法、泛型擦除与 synthetic

**结论**：泛型擦除后，为了保持多态语义，编译器生成**桥方法（bridge method）**；凡是编译器自动合成、源码里没有的成员都标 `ACC_SYNTHETIC`。

```java
interface Repo<T> { T find(long id); }
class UserRepo implements Repo<User> {
    public User find(long id) { return new User(); }
}
```

擦除后接口方法是 `Object find(long)`，而实现是 `User find(long)`——签名不同，不构成重写。编译器生成一个桥方法补上：

```text
public java.lang.Object find(long);
   descriptor: (J)Ljava/lang/Object;
   flags: (0x1041) ACC_PUBLIC, ACC_BRIDGE, ACC_SYNTHETIC   // 桥 + 合成
   0: aload_0
   1: lload_1
   2: invokevirtual find:(J)LBridge$User;   // 转调真正的 User find(long)
   5: areturn
```

**机制**：`invokeinterface Repo.find` 按擦除签名 `Object find(long)` 分派，命中桥方法，桥方法再 invokevirtual 转调 `User find(long)`。**桥方法是泛型与多态共存的胶水**，`ACC_BRIDGE` 标志让反射/JVM 能识别它。

**nestmates 的版本差异（JEP 181，实测 JDK 8 vs 23）**：内部类访问外部类 private 成员，JDK 8 会生成合成的 `access$000` 桥接方法：

```text
JDK 8  Nest$Inner.peek():  invokestatic Nest.access$000:(LNest;)I   // 合成访问桥
JDK 23 Nest$Inner.peek():  invokevirtual Nest.reveal:()I            // 直接调用
```

JDK 11（JEP 181 嵌套访问控制）引入 `NestHost`/`NestMembers` 属性，同一 nest 内的类可**直接访问彼此 private 成员**，不再生成 `access$xxx` 合成方法。**所以「内部类访问外部 private 靠 access$000」是 JDK 8 时代的结论，JDK 11+ 已变**——这是高频版本归属考点。

**追问：synthetic 方法有哪些？** 桥方法、lambda 脱糖方法（`lambda$xxx$0`）、JDK 8 的 `access$xxx`、枚举的 `values()`/`valueOf()`、内部类的 `this$0` 字段等，都是编译器合成、标 `ACC_SYNTHETIC`。反射 `getDeclaredMethods` 会拿到它们，框架通常用 `isSynthetic()`/`isBridge()` 过滤。

### 9.3 字节码增强生态（一句话）

**结论**：既然 class 文件格式公开、指令集稳定，就能在**编译后/加载期/运行期**直接改字节码——这是 AOP、APM、热部署、Mock 的底层能力。

| 工具 | 层次 | 特点 |
| --- | --- | --- |
| ASM | 底层 | 直接操作字节码指令，性能高、API 偏底层（Visitor 模式） |
| Javassist | 中层 | 可用「类 Java 源码」字符串插入逻辑，易用 |
| ByteBuddy | 高层 | 流式 API 生成/重定义类，Mockito/Hibernate 在用 |
| CGLIB | 高层 | 基于 ASM 生成**子类**做方法代理（Spring AOP 的默认代理） |

Spring AOP 的 CGLIB 代理正是「运行期用 ASM 生成目标子类、覆写方法织入拦截」——字节码增强是代理的底层机制，详见 [IoC & AOP 详解](../spring/ioc-and-aop.md) 的 CGLIB 一节。加载期织入（LTW）则靠 `java.lang.instrument` + `-javaagent`，在类加载时改字节码。

**边界**：字节码增强强大但危险——改错指令会触发验证失败（`VerifyError`）或运行期崩溃；增强后的类与源码不一致，排查要回到字节码层面。StackMapTable 的存在意味着**改字节码必须同步维护栈帧类型快照**，否则过不了验证（ASM 的 `COMPUTE_FRAMES` 就是帮你重算它）。

---

## 10. 高频面试追问集

**Q1：为什么重载编译期定、重写运行期定？**
期望答案：重载靠**参数类型签名**区分候选，签名编译期完全已知，按**声明类型**选最具体的重载，写死进 invoke 指令的常量池索引（静态分派）；重写是**同签名不同实现**，必须按**接收者实际类型**运行时查 vtable/itable（动态分派）。前者是 invokestatic/invokespecial 语义，后者是 invokevirtual/invokeinterface 语义。

**Q2：invokeinterface 为什么比 invokevirtual 慢？**
期望答案：vtable 索引在继承链上恒定（单继承），解析期定好索引、运行时定长偏移寻址 O(1)；itable 是「接口偏移表 + 方法表」，接口多实现导致同一接口在不同类偏移不同，运行时须**线性搜索偏移表**定位接口。但要补一句：这是解释器层面差距，JIT 内联缓存让热点单态接口调用几乎抹平差距，megamorphic 才退化。

**Q3：slot 复用导致的「内存泄漏」是怎么回事？**
期望答案：局部变量表是 GC Root，变量出作用域但 slot 未被复用时，引用仍在、对象不回收；后续变量复用该 slot 才断开引用。实测 `System.gc()` 前加一句 `int x = 0` 复用 slot 就能回收。这不是 bug 而是栈扫描的固有行为，JIT 后用精确 oop map 不受影响，不必常规性手动置 null。

**Q4：lambda 和匿名内部类性能差异？**
期望答案：lambda 编译成 invokedynamic，实现类运行时由 LambdaMetafactory 生成（隐藏类），无捕获 lambda 可缓存单例、免分配，热点可被 JIT 内联；匿名内部类编译期生成 `$1.class`、每次 new 有分配。但 lambda 首次链接有成本，冷启动/一次性调用差距可忽略——「lambda 一定更快」不成立。

**Q5：JDK 9 字符串拼接为什么改 invokedynamic？**
期望答案：JEP 280。StringBuilder 链把策略焊死在字节码，优化要靠脆弱的 JIT 模式识别（OptimizeStringConcat）且改策略需重新编译；indy 只声明拼接意图，策略运行时由 StringConcatFactory 决定，同一字节码在新 JVM 自动更快、可精确预分配、原始类型免装箱。代价是首次链接/启动开销略增。

**Q6：方法表（vtable/itable）什么时候构建？**
期望答案：类加载的**链接阶段**（`InstanceKlass::link_class_impl`），在验证 + 方法重写之后、初始化（`<clinit>`）之前。不是初始化阶段。invoke 指令的符号引用则是**首次执行时惰性解析**并缓存到 ConstantPoolCache。

**Q7：finally 为什么在字节码里有多份？**
期望答案：JVM 没有 finally 指令，编译器把 finally 块复制到每条正常返回路径，再用 `type=any` 的异常表兜住异常路径、执行 finally 副本后 athrow 重抛。所以 finally 里 return 会吞掉 try 的返回值/异常。try-with-resources 额外用 addSuppressed 保留 close 异常。

**Q8：-Xint 是切换到 C++ 解释器吗？**
期望答案：不是（现代 HotSpot）。-Xint 只关闭 JIT、仍用模板解释器纯解释执行。C++ 字节码解释器如今只在 Zero VM（interpreter/zero/）里用。模板解释器为每条字节码预生成汇编模板，配合 TOSCA 栈顶缓存，比 C++ switch 循环快。

**Q9：内部类访问外部类 private 成员，字节码层面怎么实现？**
期望答案：分版本。JDK 8 生成合成的 `access$xxx` 静态桥方法；JDK 11+（JEP 181）靠 NestHost/NestMembers 属性允许 nest 内直接访问 private，不再生成 access 桥。答出版本差异是加分项。

**Q10：泛型擦除后为什么需要桥方法？**
期望答案：擦除使接口方法签名（Object find）与实现签名（User find）不一致，无法构成重写；编译器生成 ACC_BRIDGE + ACC_SYNTHETIC 的桥方法，按擦除签名接收调用再转调真实方法，保住多态。反射使用 isBridge/isSynthetic 过滤。

---

## 11. 参考资料

**官方规范与 JEP**：

- JVMS SE 25 · class 文件格式（第 4 章，含常量池 tag 表 4.4-A、版本 §4.1）：<https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html>
- JVMS SE 25 · 指令集（第 6 章，invoke/异常/栈帧语义）：<https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-6.html>
- JVMS SE 25 · 加载/链接/初始化（第 5 章）：<https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html>
- JEP 280: Indify String Concatenation（JDK 9）：<https://openjdk.org/jeps/280>
- JEP 181: Nest-Based Access Control（JDK 11）：<https://openjdk.org/jeps/181>
- JEP 309: Dynamic Class-File Constants（JDK 11）：<https://openjdk.org/jeps/309>
- JEP 371: Hidden Classes（JDK 15）：<https://openjdk.org/jeps/371>

**HotSpot 源码锚点（OpenJDK jdk25u，已核验）**：

- `LinkResolver::resolve_invoke` / `resolve_invokevirtual` / `resolve_invokeinterface` / `lookup_instance_method_in_klasses` — `src/hotspot/share/interpreter/linkResolver.cpp`
- `InterpreterRuntime::resolve_from_cache` / `resolve_invoke` / `update_invoke_cp_cache_entry` — `src/hotspot/share/interpreter/interpreterRuntime.cpp`
- `klassVtable` / `klassItable`（`initialize_vtable_and_check_constraints` / `initialize_itable_and_check_constraints` / `initialize_from_super` / `update_inherited_vtable`）— `src/hotspot/share/oops/klassVtable.hpp`
- `InstanceKlass::link_class_impl`（链接期建 vtable/itable）— `src/hotspot/share/oops/instanceKlass.cpp`
- `TemplateTable`（`def` / `initialize` / `TosState _tos_in/_tos_out`）— `src/hotspot/share/interpreter/templateTable.hpp`
- `TemplateInterpreter`（`DispatchTable`，按 tosca × bytecode 索引）— `src/hotspot/share/interpreter/templateInterpreter.hpp`
- C++ 字节码解释器（仅 Zero）— `src/hotspot/share/interpreter/zero/bytecodeInterpreter.cpp`

**Java 侧源码锚点（jdk25u，已核验）**：

- `java.lang.invoke.LambdaMetafactory#metafactory` / `#altMetafactory` — `src/java.base/share/classes/java/lang/invoke/LambdaMetafactory.java`
- `java.lang.invoke.StringConcatFactory#makeConcatWithConstants` — `src/java.base/share/classes/java/lang/invoke/StringConcatFactory.java`
- `java.lang.invoke.MethodHandles.Lookup`（BSM 的 caller 参数、隐藏类定义）— `src/java.base/share/classes/java/lang/invoke/MethodHandles.java`

**兄弟专题**：[类加载与链接](class-loading-and-linking.md)、[JIT 编译与优化](jit-compilation-and-optimizations.md)、[内存区域与对象布局](memory-areas-and-object-layout.md)、[GC 基础与算法](gc-fundamentals-and-algorithms.md)、[性能工具与排查](performance-tools-and-troubleshooting.md)、[JVM 演进与生态](jvm-evolution-and-ecosystem.md)、[synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)、[IoC & AOP 详解](../spring/ioc-and-aop.md)

**实测说明**：本文字节码示例用 JDK 23.0.2 的 `javac`/`javap` 生成，GC 示例用 `-XX:+UseSerialGC -Xlog:gc` 实测；JDK 8 对照用 Corretto 1.8.0_452。JDK 25 编译同一源码指令序列一致，仅 class 文件 major version 由 67 变 69。

---

## 附：一页速记

**class 文件**
1. 魔数 CAFEBABE + 版本（52=8…69=25）+ 常量池 + 访问标志 + 类/父类/接口 + 字段表 + 方法表 + 属性表。
2. 常量池是符号仓库：Methodref = Class + NameAndType，层层指向 Utf8；指令用索引引用，这是动态链接的基础。
3. MethodHandle/MethodType/InvokeDynamic 是 JDK 7，Dynamic 是 JDK 11，Module/Package 是 JDK 9。
4. Code 属性编译期定 max_stack/max_locals；StackMapTable 供验证器做类型检查。

**栈帧与执行**
5. 栈帧 = 局部变量表 + 操作数栈 + 动态链接 + 返回地址；基于栈的虚拟机。
6. this 在 slot 0，long/double 占两槽；slot 复用断开旧引用——出作用域但 slot 没被复用，对象不回收（GC Root 扫描）。
7. i++ = iload→iinc→ireturn（返旧值）；++i = iinc→iload→ireturn（返新值）；iinc 直接改局部变量。

**方法分派（核心）**
8. 重载 = 静态分派，编译期按声明类型选最具体重载；重写 = 动态分派，运行时按实际类型查表。
9. invokestatic/invokespecial 静态（构造器/private/super 不走 vtable）；invokevirtual 查 vtable（定长索引 O(1)）；invokeinterface 搜 itable（变长，先找接口）。
10. itable 慢因接口多实现、偏移不固定；JIT 内联缓存抹平热点单态差距，megamorphic 才退化。
11. vtable/itable 在**链接阶段**建（重写之后、初始化之前）；invoke 符号引用首次执行惰性解析 + 缓存。

**invokedynamic**
12. indy 把链接交给 BSM，返回 CallSite；lambda 脱糖成 lambda$xxx 方法 + 运行时生成隐藏类，无捕获可缓存单例。
13. JDK 9 字符串拼接改 indy（JEP 280）：声明意图、策略运行时定、免装箱、可精确预分配；别手动改回 StringBuilder。

**解释器与异常**
14. 默认模板解释器（每字节码一段汇编模板 + TOSCA 栈顶缓存）；C++ 解释器仅 Zero；-Xint 只关 JIT 仍走模板。
15. 异常表 from/to/target/type（type=0 是 any）；finally = 复制多份 + 兜底 rethrow；try-with-resources 用 addSuppressed 保主异常。

**实践**
16. 桥方法 ACC_BRIDGE+ACC_SYNTHETIC 补泛型擦除的多态；内部类访问 private：JDK 8 access$xxx，JDK 11+ nestmates 直调。
17. 疑问就 javap -v；字节码增强 ASM/Javassist/ByteBuddy/CGLIB，改字节码要维护 StackMapTable 否则 VerifyError。

**一句话**
> 字节码是 JVM 的机器码，栈帧是它的执行单元，五条 invoke 指令 + vtable/itable 是它的方法分派引擎——**编译期定重载、运行期定重写，invokedynamic 把「定目标」的权力交给了库作者**。
