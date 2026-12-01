# 类加载机制：加载、链接、初始化，双亲委派与打破，自定义 ClassLoader

> 一句话概括：类加载回答的是「一段字节流如何变成 JVM 里可用的类型」——**加载 → 验证 → 准备 → 解析 → 初始化**五步各有明确分工与触发时机；双亲委派是 Java 层的加载约定而非 JVM 铁律，SPI、Tomcat、热部署都在刻意打破它；理解「类的唯一性 = 加载器实例 + 全限定名」，就理解了隔离、热替换与 Metaspace 泄漏的全部根源。

预计阅读时间：大约 90 分钟

所属主题：[JVM 常见面试题总结](summary.md)

**版本基线**：JDK 25 LTS（HotSpot，OpenJDK jdk25u 仓库）。Java 侧源码锚点用 `类名#方法名`，HotSpot C++ 侧用 `类名::方法名` 并给出 `src/hotspot/share/...` 文件路径；与 JDK 8/11/17/21 的差异单独注明。示例代码使用 JDK 25 仍然有效的稳定 API，关键行为已在本地 JDK 21 实测验证（文中给出实测输出，这些行为在 JDK 25 保持一致）；规范依据为 JVMS SE 25 第 5 章与 JLS SE 25 §12.7。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、3.2、4.1~4.3、5.1~5.2、10 | 七阶段是什么、static 零值、初始化触发时机、三层加载器与双亲委派结论 |
| 中级（1~3 年） | 全部，重点 3、4.4~4.6、5.3~5.4、6.1~6.2、7.1~7.2 | 链接三阶段细节、`<clinit>` 线程安全、loadClass 源码、SPI/Tomcat、自定义加载器写法 |
| 高级（3 年+） | 2.2~2.3、4.5、5.4~5.5、6.3、7.3、8 | HotSpot 锚点、模块系统下的委派变化与强封装、类卸载条件、Metaspace 泄漏排查 |
| 选型/架构 | 6.4、7.3、9 | 隔离与热部署方案取舍、AOT cache 对类加载成本模型的改变 |

目录：

1. 类生命周期总览：七阶段与类的唯一性
2. 加载：字节流、运行时常量池与 Class 镜像
3. 链接：验证、准备、解析
4. 初始化：`<clinit>`、触发时机与线程安全
5. 双亲委派：三层加载器与 loadClass 源码
6. 打破双亲委派：SPI、Tomcat、热部署与模块层
7. 自定义 ClassLoader 实战与类卸载
8. 边界与排查：Metaspace 泄漏与类加载日志
9. 选型与权衡：什么时候值得造加载器
10. 高频追问集
11. 参考资料

---

## 1. 类生命周期总览：七阶段与类的唯一性

### 1.1 七个阶段

**结论**：一个类从「字节流」到「被卸载」经历 **加载（Loading）→ 验证（Verification）→ 准备（Preparation）→ 解析（Resolution）→ 初始化（Initialization）→ 使用（Using）→ 卸载（Unloading）** 七个阶段；其中验证、准备、解析合称**链接（Linking）**（JVMS §5.3~§5.5）。

```mermaid
flowchart LR
    A["加载<br/>字节流 → 方法区结构<br/>+ Class 镜像"] --> B["验证<br/>字节流合法且<br/>不危害 JVM"]
    B --> C["准备<br/>static 字段<br/>分配内存并赋零值"]
    C --> D["解析<br/>符号引用 →<br/>直接引用"]
    D --> E["初始化<br/>执行 &lt;clinit&gt;<br/>static 赋真值"]
    E --> F["使用<br/>实例化 / 访问<br/>静态成员"]
    F --> G["卸载<br/>定义加载器可回收<br/>时类才可卸载"]
    subgraph 链接 Linking
        B
        C
        D
    end
```

两个容易答错的顺序问题：

- **解析不一定在初始化之前完成**。JVMS §5.4 明确允许「惰性解析」：符号引用可以等到真正使用时才解析，因此解析可能发生在初始化**之后**。只要求「初始化前必须完成验证与准备」。
- **加载、链接、初始化都不是「一次性全局事件」**，而是按类、按需、可能并发发生的；JVM 启动时只加载少量核心类，其余在首次主动使用时才走完整流程。

### 1.2 类的唯一性 = ClassLoader 实例 + 全限定名

**结论**：JVM 里比较两个类是否「同一个类」，看的是**定义它的 ClassLoader 实例 + 全限定名**这个二元组。同一份 `.class` 字节码被两个不同加载器各定义一次，就是两个互不兼容的类型——`equals`、`isAssignableFrom`、`instanceof`、强转全部判否。

实测示例（JDK 21 运行，两个加载器用 `defineClass` 定义同一份字节码）：

```java
// BytesLoader：重写 findClass，从内存字节数组 defineClass（完整写法见第 7 章）
byte[] bytes = /* 同一份 IdDemo.class 字节码 */;
BytesLoader l1 = new BytesLoader("IdDemo", bytes, null);
BytesLoader l2 = new BytesLoader("IdDemo", bytes, null);
Class<?> c1 = l1.loadClass("IdDemo");
Class<?> c2 = l2.loadClass("IdDemo");

System.out.println(c1 == c2);                          // false
System.out.println(c1.getName().equals(c2.getName())); // true：名字相同
Object o1 = c1.getDeclaredConstructor().newInstance();
System.out.println(c2.isInstance(o1));                 // false：instanceof 判否
```

实测输出：

```text
c1==c2: false
same name: true
c2.isInstance(o1): false
```

**机制**：HotSpot 用 `SystemDictionary`（`src/hotspot/share/classfile/systemDictionary.cpp`）维护「类名 + 加载器 → Klass」的字典；`ClassLoaderData` 把每个加载器定义的类元数据挂在一起。这就是为什么跨加载器强转会抛出看起来像绕口令的 `ClassCastException: com.x.Foo cannot be cast to com.x.Foo`——两个 `Foo` 名字一样，身份不同。

**边界/代价**：这条规则是**隔离能力的来源，也是隔离事故的来源**。Tomcat 多 webapp 互不干扰、OSGi 模块共存、热部署新旧版本并存，全靠它；而「类明明在 classpath 里却 ClassCastException」几乎必然是两个加载器各加载了一份（排查见第 8 章与 [Spring Boot 可执行 jar 专题](../spring/boot-executable-jar.md)的类身份二元性一节）。

**追问：为什么数组类 `int[]` 的 getClassLoader() 是 null？** 见 1.3。

### 1.3 数组类由 JVM 直接创建，不经过 ClassLoader

**结论**：数组类没有外部二进制表示，**由 JVM 直接创建**（JVMS §5.3.3），不经过任何 ClassLoader 的 `loadClass`/`defineClass`；但它的「定义加载器」标记为**组件类型的定义加载器**——组件是引用类型就跟随组件，组件是基本类型就记为 Bootstrap。

实测（JDK 21）：

```java
System.out.println(int[].class.getClassLoader());      // null（基本类型组件 → bootstrap）
System.out.println(String[].class.getClassLoader());   // null（String 由 bootstrap 定义）
// 自定义加载器定义的类，其数组类跟随该加载器：
Object arr = java.lang.reflect.Array.newInstance(c1, 3);
System.out.println(arr.getClass().getClassLoader() == l1);  // true
```

**机制**：`SystemDictionary::resolve_array_class_or_null`（systemDictionary.cpp）处理数组类解析；引用组件会先递归加载组件类型，再创建 `ObjArrayKlass`/`TypeArrayKlass`。所以 `new Parent[10]` 只会**加载**（不初始化）`Parent`，数组类本身由 JVM 凭空构造——这也是第 4 章「数组定义不触发初始化」的机制基础。

---

## 2. 加载：字节流、运行时常量池与 Class 镜像

### 2.1 加载阶段做什么

**结论**：加载做三件事——① 通过全限定名获取定义类的**二进制字节流**；② 把字节流代表的静态存储结构转化为**方法区的运行时数据结构**（运行时常量池、字段/方法元数据，HotSpot 中位于 Metaspace）；③ 在堆中生成一个 `java.lang.Class` 对象，作为方法区这些数据的**访问入口**（镜像，mirror）。

字节流的来源远不止 classpath 上的 `.class` 文件：

| 来源 | 典型场景 |
| --- | --- |
| jar / 目录 / 模块（jimage） | 常规 classpath 与模块路径 |
| 网络 | Applet（历史）、远程类加载 |
| 运行时计算生成 | JDK 动态代理 `$ProxyN`、CGLIB/ByteBuddy 增强类、lambda 的 hidden class |
| 其他文件派生 | JSP 编译出的 Servlet、加密后解密的 class |
| 数据库 / 自定义协议 | 专有插件系统 |

**「字节流来源不限」正是自定义 ClassLoader 的存在意义**：JVM 不关心字节从哪来，只关心它是否合法（第 3 章验证）。

### 2.2 HotSpot 加载链路（源码锚点）

以 `ClassLoader#defineClass` 为入口的完整链路：

```text
ClassLoader#defineClass(String, byte[], int, int)          [java.lang]
  → preDefineClass：包名/签名检查（java.* 禁止自定义加载器定义，见 5.3）
  → JVM_DefineClassWithSource                              [src/hotspot/share/prims/jvm.cpp]
  → SystemDictionary::resolve_from_stream / resolve_class_from_stream
                                                           [src/hotspot/share/classfile/systemDictionary.cpp]
  → ClassFileParser::parse_stream                          [src/hotspot/share/classfile/classFileParser.cpp]
      解析魔数/版本/常量池/字段/方法/属性，做文件格式验证
  → ClassFileParser::create_instance_klass：创建 InstanceKlass（元数据在 Metaspace）
  → java_lang_Class::create_mirror / initialize_mirror_fields
                                                           [src/hotspot/share/classfile/javaClasses.cpp]
      在堆中创建 Class 镜像；注意：ConstantValue 静态字段在这里就被赋值（见 3.2）
```

而「按名字找类」的入口是 `SystemDictionary::resolve_or_fail` → `resolve_instance_class_or_null`（普通类）或 `resolve_array_class_or_null`（数组类）；Java 侧 `ClassLoader#loadClass` 的委派骨架见第 5 章。

**边界/代价**：`Class` 镜像在**堆**、类元数据在 **Metaspace（本地内存）**——这个拆分决定了「类泄漏」表现为 Metaspace 涨而不是堆涨，排查思路完全不同（第 8 章）。内存区域划分详见 [内存区域与对象布局](memory-areas-and-object-layout.md)。

### 2.3 发起加载器 vs 定义加载器

**结论**：JVMS §5.3.4 区分两种角色——**发起加载器（initiating loader）**：最初被请求加载该类的加载器（可能只是委派链的起点）；**定义加载器（defining loader）**：真正调用 `defineClass` 把字节流变成类的加载器。类的唯一性由**定义加载器**决定。

**机制**：`ClassLoader#loadClass` 里，父加载器加载成功时，子加载器只是「发起者」；JVM 通过**加载约束（loading constraints）**保证同一个类在不同加载器视角下解析出的签名一致，否则抛 `LinkageError`。

**追问：`Class.getClassLoader()` 返回的是哪个？** 定义加载器。Bootstrap 定义的类返回 `null`（如 `Object.class.getClassLoader()`，实测为 null）。

---

## 3. 链接：验证、准备、解析

### 3.1 验证：为什么必须，验什么

**结论**：验证保证字节流「合法且不危害 JVM」。它是必要的，因为**字节流不一定来自 javac**——`defineClass` 可以加载任何来源的字节（2.1），甚至手工构造的恶意 class；Class 文件格式又足够复杂，任何一步解析出错都可能让 JVM 崩溃。

四个步骤（与 JVMS §5.4.1 的验证过程对应）：

| 步骤 | 验什么 | 例子 | 失败表现 |
| --- | --- | --- | --- |
| 文件格式验证 | 字节流是否符合 Class 文件格式 | 魔数 `0xCAFEBABE`、版本号在当前 JVM 支持范围内、常量池 tag 合法 | `ClassFormatError`（解析期即失败，`ClassFileParser::parse_stream`） |
| 元数据验证 | 语义是否符合 Java 语言规范 | 是否有父类（除 Object）、是否继承了 final 类、抽象方法是否实现 | `VerifyError` / `ClassFormatError` |
| 字节码验证 | 方法体数据流/控制流是否合法 | 操作数栈类型匹配、跳转指令不跳到方法体外、类型转换合法 | `VerifyError`（`Verifier::verify`，src/hotspot/share/classfile/verifier.cpp） |
| 符号引用验证 | 解析时能否找到并有权访问引用的目标 | 全限定名能找到类、字段/方法存在、访问权限足够 | `NoSuchFieldError`/`NoSuchMethodError`/`IllegalAccessError`（发生在解析期，见 3.3） |

**机制**：字节码验证是开销大头。JDK 7 起 HotSpot 默认用 **StackMapTable 类型检查验证器**（split verifier）：javac 在 Code 属性里预先生成栈映射帧，验证器只需按帧做类型检查，无需完整数据流推导。`-Xverify:none` 可跳过验证，但 **JDK 13 起已废弃**（实测 JDK 21 会打印 deprecation warning），生产不要使用。

**边界/代价**：验证是类加载耗时的重要组成，这也是 CDS/AOT cache 的价值来源之一——把验证/链接结果缓存起来复用（第 9 章）。符号引用验证被刻意推迟到解析期，意味着「引用了不存在的类」可以编译通过、加载通过，直到真正使用才炸。

### 3.2 准备：零值、ConstantValue 与编译期常量

**结论**：准备阶段为**静态字段**分配内存并赋**零值**（不是代码里写的初值）；实例字段不在此阶段（随对象实例化在堆中分配）。

| 类型 | 零值 | 类型 | 零值 |
| --- | --- | --- | --- |
| int / short / byte / char | 0 / 0 / 0 / '\u0000' | boolean | false |
| long | 0L | float / double | 0.0f / 0.0d |
| 引用类型 | null | — | — |

所以 `static int a = 123;` 在准备阶段后 `a == 0`，`123` 要等初始化阶段执行 `<clinit>` 才写入。

**但有一个例外：`ConstantValue` 属性。** 被 `static final` 修饰、且用**编译期常量表达式**初始化的基本类型/字符串字段（JLS §4.12.4 的 constant variable），javac 会为其生成 `ConstantValue` 属性（JVMS §4.7.2），不产生 `<clinit>` 赋值代码。它的赋值时机要分三层说清——这是高频追问的精确答案：

| 层次 | 口径 |
| --- | --- |
| JVMS §5.4.2（准备） | 只说「赋默认值」；明确「显式初始化属于初始化阶段，不属于准备」 |
| JVMS §5.5（初始化过程） | 初始化过程的第一步就是「按 ClassFile 中字段顺序，把 ConstantValue 赋给对应 static 字段」，然后才执行 `<clinit>` |
| HotSpot 实现 | 比规范更早：`java_lang_Class::initialize_mirror_fields`（javaClasses.cpp）在**创建 Class 镜像时**就调用 `do_local_static_fields(&initialize_static_field)` 写入 ConstantValue——即加载阶段就赋好了 |

```java
static final int A = 123;              // ConstantValue：无 <clinit> 代码，加载期即有值
static final String S = "hello";       // ConstantValue（字符串字面量）
static final Integer B = 123;          // 装箱 → 不是编译期常量 → 走 <clinit>
static final int C = new Random().nextInt(); // 运行期求值 → 走 <clinit>
```

**边界/代价**：编译期常量还会被**传播**——引用方的 javac 直接把常量值内联进自己的常量池（JLS §13.1），字节码里不再留下对声明类的引用。后果：改了常量值只重编译声明类、不重编译引用方，引用方拿到的还是旧值（经典「改了 static final 不生效」事故）。实测对比见 4.3。

### 3.3 解析：符号引用 → 直接引用

**结论**：解析把常量池里的**符号引用**（一组描述目标的字面量，如 `com/x/Foo.bar:()I`）替换为**直接引用**（可直接定位目标的指针/偏移/句柄）。符号引用与 JVM 内存布局无关；直接引用与具体 JVM 实现相关。

四类解析（JVMS §5.4.3.1~§5.4.3.4）：

| 解析对象 | 过程要点 | 典型失败 |
| --- | --- | --- |
| 类/接口 | 按全限定名加载目标类，检查访问权限 | `NoClassDefFoundError` / `IllegalAccessError` |
| 字段 | 先查本类，再按继承链自下而上查接口/父类 | `NoSuchFieldError` |
| 方法 | 先查本类，再父类链，再接口；涉及重写选择（§5.4.6） | `NoSuchMethodError` |
| 接口方法 | 查接口自身及其父接口 | `NoSuchMethodError` / `IncompatibleClassChangeError` |

**惰性解析与 invokedynamic**：JVMS §5.4 允许实现选择惰性（用到才解析）或积极（验证时一次解析完）策略，HotSpot 是惰性。两类特殊引用**必须**延迟：

- **动态计算常量（ldc 的 Dynamic 常量）与 invokedynamic 调用点**：只在对应指令首次执行时才解析（§5.4.3.6）；
- **invokedynamic 的解析结果按指令绑定**：bootstrap 方法只执行一次，结果缓存到该指令的调用点；同一条指令后续执行直接复用，**其他指令即使指向同一常量池项也要各自重新解析**。lambda 与方法引用的「首次调用才生成实现类」就建立在这套机制上，字节码与执行引擎侧的展开见 [字节码与执行引擎](bytecode-and-execution-engine.md)。

**实践/追问**：「为什么 `NoSuchMethodError` 在运行到那一行才抛，而不是启动时？」——因为解析是惰性的，且错误被规定在「程序执行到可能间接需要该链接的动作」时抛出。依赖冲突（编译期用 A 版本、运行期 classpath 是 B 版本）正是靠这个机制暴露的。

---

## 4. 初始化：`<clinit>`、触发时机与线程安全

### 4.1 `<clinit>` 是怎么来的

**结论**：初始化阶段执行**类构造器 `<clinit>()V`**——javac 把「static 字段赋值 + static 块」**按源码出现顺序**合并成一个方法。它与实例构造器 `<init>` 无关：`<clinit>` 每个类至多执行一次（JVM 保证），`<init>` 每次 new 都执行。

```java
public class ClinitOrder {
    static int a = 1;              // ①
    static { a = 2; b = 20; }      // ② 可以给它后面声明的 b 赋值（前向引用限制：只能写不能读）
    static int b = 10;             // ③ 最终 b == 10，不是 20
}
// <clinit> 等价于：a=1; a=2; b=20; b=10;
```

要点：

- **父类的 `<clinit>` 先于子类执行**（JVM 保证，无需手写 super 调用）；但**接口的初始化不触发父接口**，只有「声明了 default 方法的接口」会在实现类初始化时被连带初始化（4.2）。
- 类可以**没有 `<clinit>`**：没有 static 赋值/static 块，或只有 ConstantValue 常量（3.2）。
- `<clinit>` 抛异常 → 包装成 `ExceptionInInitializerError`，类被标记为 **initialization_error**；之后再访问这个类直接抛 `NoClassDefFoundError`（不是重新初始化）——「第一次异常才是根因」是排查铁律。

### 4.2 六类主动使用（触发初始化）

**结论**：JVMS §5.5 穷举了触发初始化的情形，只有这六类（「主动使用」），其余全是被动引用：

| # | 触发情形 | 精确口径 |
| --- | --- | --- |
| 1 | `new` / `getstatic` / `putstatic` / `invokestatic` | 实例化、读写静态字段、调用静态方法；后三条初始化的是**声明被解析字段/方法的类**（不一定是字节码里写的类，见 4.3） |
| 2 | 特定反射调用 | `Class.forName(name)`（initialize=true）、`Constructor.newInstance`、`Method.invoke` 调静态方法等 |
| 3 | 初始化子类 | 先初始化父类（接口不适用此条） |
| 4 | JVM 启动的初始类 | main 方法所在类（§5.2） |
| 5 | MethodHandle 首次调用 | 解析结果为 `REF_getStatic`(2) / `REF_putStatic`(4) / `REF_invokeStatic`(6) / `REF_newInvokeSpecial`(8) 的方法句柄，首次调用时初始化其声明类 |
| 6 | 接口 default 方法（JDK 8+） | 初始化一个类时，会连带初始化它（直接或间接）实现的、**声明了非抽象非静态方法**的接口 |

### 4.3 被动引用不触发：三个实测例子

```java
class Parent { static { System.out.println("Parent <clinit>"); } static int VALUE = 42; }
class Child extends Parent { static { System.out.println("Child <clinit>"); } }
class ConstHolder {
    static final int C = 100;          // 编译期常量
    static final String S = "hi";      // 编译期常量
    static final Integer BOXED = 100;  // 装箱，不是编译期常量
    static { System.out.println("ConstHolder <clinit>"); }
}

System.out.println(Child.VALUE);   // ① 子类引用父类静态字段
System.out.println(ConstHolder.C); // ② 编译期常量
Parent[] arr = new Parent[10];     // ③ 数组定义类
System.out.println(ConstHolder.BOXED); // ④ 对照：非编译期常量
```

实测输出（JDK 21）：

```text
Parent <clinit>          ← ① 只初始化 Parent，Child 没有初始化
Child.VALUE=42
ConstHolder.C=100 S=hi   ← ② 无任何 clinit：常量已内联进调用方常量池
array created, no clinit above   ← ③ new Parent[10] 不触发 Parent 初始化
ConstHolder <clinit>     ← ④ Integer 装箱走 getstatic，触发初始化
ConstHolder.BOXED=100
```

机制逐条对应：① 字段解析后 `getstatic` 的声明类是 `Parent`（4.2 第 1 条的精确口径）；② 常量传播后调用方字节码里是 `ldc`/`bipush`，根本没有对 `ConstHolder` 的符号引用；③ 数组类由 JVM 直接创建（1.3），`anewarray` 只要求组件类**加载**而非初始化。

### 4.4 初始化的线程安全：JVM 加锁

**结论**：`<clinit>` 的线程安全由 **JVM 保证**，不需要业务代码加锁——这是「静态内部类懒加载单例」（holder idiom）成立的根基。

**机制**（`InstanceKlass::initialize_impl`，src/hotspot/share/oops/instanceKlass.cpp）：

- 每个类有一个初始化锁 `init_lock()`（Class 镜像里的一个 Java 对象，`ObjectLocker` 加锁）；
- 类有初始化状态机：未初始化 → `being_initialized`（记录持有线程）→ `fully_initialized` / `initialization_error`；
- 其他线程发现 `is_being_initialized()` 且不是自己 → **阻塞等待**；
- **同一线程重入**（`is_reentrant_initialization`）→ 直接放行，不死锁——这允许 `<clinit>` 里递归引用自身；
- 初始化顺序：先 ConstantValue 字段，再父类与带 default 方法的父接口（`initialize_super_interfaces`），最后执行本类 `<clinit>`。

**边界/代价：JVM 只保证「同一个类不被并发初始化」，不保证「跨类初始化不死锁」。** 经典反例——两个类的 `<clinit>` 各自启动线程去触发对方初始化，并 join 等待：

```java
public class ClinitDeadlock {
    static class A {
        static {
            System.out.println("A clinit: " + Thread.currentThread().getName());
            Thread t = new Thread(() -> { int x = B.V; }, "trigger-B");
            t.start();
            try { t.join(); } catch (InterruptedException ignored) {}
        }
        static int V = 1;
    }
    static class B {
        static {
            System.out.println("B clinit: " + Thread.currentThread().getName());
            Thread t = new Thread(() -> { int x = A.V; }, "trigger-A");
            t.start();
            try { t.join(); } catch (InterruptedException ignored) {}
        }
        static int V = 2;
    }
    public static void main(String[] args) {
        int x = A.V;                 // main 持有 A 的初始化锁，等 trigger-B
        System.out.println(x);       // trigger-B 持有 B 的锁，等 trigger-A；trigger-A 等 A 的锁 → 死锁
    }
}
```

实测（JDK 21）：main 线程永远走不到打印行，6 秒看门狗确认卡死。线程栈特征：两个线程分别阻塞在 `A`/`B` 的初始化等待上（`InstanceKlass::initialize_impl` 的等待循环）。**实践规范：`<clinit>` 里不做耗时操作、不起线程、不拿业务锁**；死锁排查方法见 [死锁与并发问题排查](../concurrency/deadlock-and-troubleshooting.md)。

### 4.5 Class.forName vs ClassLoader.loadClass

**结论**：两者都能「拿到 Class」，但**初始化语义完全不同**：

| 维度 | `Class.forName(name)` | `Class.forName(name, false, loader)` | `ClassLoader#loadClass(name)` |
| --- | --- | --- | --- |
| 加载 | ✅ | ✅ | ✅ |
| 链接 | 触发（按需） | 不保证 | 不保证（resolve=false 时不主动链接） |
| **初始化** | **✅ 执行 `<clinit>`** | ❌ | ❌ |
| 用哪个加载器 | 调用者的加载器（caller-sensitive） | 显式传入 | this |
| 找不到时 | 抛 `ClassNotFoundException` | 同左 | 同左 |

实测（用第 7 章的 `BytesLoader` 加载一个 `<clinit>` 会抛异常的 `Boom` 类）：

```text
bl.loadClass("Boom")                 → 成功，无 clinit
Class.forName("Boom", false, bl)     → 成功，无 clinit
Class.forName("Boom", true, bl)      → ExceptionInInitializerError: java.lang.RuntimeException: boom-from-clinit
```

**机制**：`Class#forName` 底层是 native `forName0(name, initialize, loader, caller)`，initialize 参数直接决定是否触发初始化；`ClassLoader#loadClass` 的 javadoc 只承诺「加载」，链接/初始化留给首次主动使用（JVMS 允许惰性）。JDBC 老式写法 `Class.forName("com.mysql.jdbc.Driver")` 正是**利用 initialize=true 触发 Driver 的 static 块完成注册**；换成 `loadClass` 驱动就不会注册——这是两者差异最著名的工程案例（现代 JDBC 4 已改用 SPI，见 6.1）。

**版本补充**：JDK 9 新增 `Class#forName(Module, String)`——javadoc 明确「**不链接、不初始化**，找不到返回 null 而非抛异常」，用于模块内按名查类。

### 4.6 实践与追问

- **追问：为什么 holder 单例是懒加载且线程安全的？** 外部类初始化不触发静态内部类初始化（没有主动使用）；首次 `getstatic Holder.INSTANCE` 才触发 `Holder` 的 `<clinit>`，JVM 的初始化锁保证并发下只执行一次。比 DCL 简洁，且没有指令重排问题。
- **追问：接口里能有 `<clinit>` 吗？** 能——接口可以有非常量的 static 字段（JDK 8+ 还可以有 static 方法），初始化接口时执行；但接口初始化**不连带父接口**（4.1）。
- **实践**：框架启动慢时，用 `-Xlog:class+init=info` 看哪些类的初始化耗时/顺序异常（第 8 章）。

---

## 5. 双亲委派：三层加载器与 loadClass 源码

### 5.1 模型与三层加载器

**结论**：双亲委派（parent delegation）= 加载请求**先逐层向上委派给父加载器**，父加载器找不到才自己找。JDK 25 的内置三层：

```mermaid
flowchart TD
    B["Bootstrap ClassLoader<br/>C++ 实现，Java 侧表现为 null<br/>java.base 等核心模块"]
    P["Platform ClassLoader<br/>ClassLoaders$PlatformClassLoader<br/>java.sql / java.xml.crypto 等平台模块"]
    A["Application ClassLoader<br/>ClassLoaders$AppClassLoader<br/>classpath / 模块路径上的应用类"]
    U["自定义 ClassLoader<br/>（可选，见第 7 章）"]
    B --> P --> A --> U
```

| 加载器 | JDK 25 实现 | 加载什么 | Java 侧获取 |
| --- | --- | --- | --- |
| Bootstrap | HotSpot C++（`SystemDictionary` 直接处理） | `java.base` 等核心模块（`java.lang.*` 等） | `Object.class.getClassLoader()` == **null** |
| Platform | `jdk.internal.loader.ClassLoaders$PlatformClassLoader` | 其余 Java SE 平台模块（如 `java.sql`、`java.net.http`） | `ClassLoader.getPlatformClassLoader()`（JDK 9+） |
| Application | `jdk.internal.loader.ClassLoaders$AppClassLoader` | classpath / 模块路径 | `ClassLoader.getSystemClassLoader()` |

实测（JDK 21，JDK 25 同）：`app.parent == PlatformClassLoader`，`platform.getParent() == null`。

**一个容易讲错的细节**：JDK 9+ 内部其实存在一个 `BootClassLoader` 对象（`ClassLoaders` 中，仅用于**资源查找**，「not used for class loading」），Platform 的内部 parent 字段指向它；但 `BuiltinClassLoader` 构造器刻意对外隐藏：

```java
// jdk.internal.loader.BuiltinClassLoader 构造器（jdk25u，简化）
BuiltinClassLoader(String name, BuiltinClassLoader parent, URLClassPath ucp) {
    // ensure getParent() returns null when the parent is the boot loader
    super(name, parent == null || parent == ClassLoaders.bootLoader() ? null : parent);
    this.parent = parent;   // 内部委派仍走 BootClassLoader
    ...
}
```

所以「Bootstrap 在 Java 侧表现为 null」是**对外 API 的约定**，内部委派链并没有断。

### 5.2 ClassLoader#loadClass 源码走读

`ClassLoader#loadClass(String, boolean)`（jdk25u 原文简化，省略 PerfCounter 统计）：

```java
protected Class<?> loadClass(String name, boolean resolve) throws ClassNotFoundException {
    synchronized (getClassLoadingLock(name)) {
        Class<?> c = findLoadedClass(name);          // ① 查「本加载器已定义」的类
        if (c == null) {
            try {
                if (parent != null) {
                    c = parent.loadClass(name, false);   // ② 委派父加载器
                } else {
                    c = findBootstrapClassOrNull(name);  // ③ parent==null → 查 Bootstrap（native）
                }
            } catch (ClassNotFoundException e) { /* 父加载器找不到，吞掉继续 */ }
            if (c == null) {
                c = findClass(name);                 // ④ 父的找不到，才自己找
            }
        }
        if (resolve) resolveClass(c);                // resolve=true 才主动链接
        return c;
    }
}
```

四个要点：

1. **双亲委派就是这段 if-else**，不是 JVM 机制，是 `ClassLoader` 里的 Java 代码——所以可以被重写（第 6 章）。
2. `findLoadedClass` 查的是**本加载器定义过**的类（native，查 SystemDictionary），保证同一加载器不重复定义。
3. `findClass` 是留给子类的扩展点：默认抛 `ClassNotFoundException`；`URLClassLoader` 在这里按 URL 找字节码并 `defineClass`。**自定义加载器推荐只重写 findClass**（7.1）。
4. `getClassLoadingLock(name)`：注册了 `registerAsParallelCapable()` 的加载器按**类名粒度**加锁（`parallelLockMap`），不同类可并行加载；未注册则锁整个加载器实例。JDK 7 引入，内置三层加载器都已注册。

### 5.3 为什么要双亲委派

**结论**：两个目的——**安全**（核心类不会被篡改）与**唯一性**（核心类只有一份，类型体系稳定）。

- **安全**：假设没有委派，用户往 classpath 放一个 `java.lang.Object`，应用就会加载伪造的 Object，整个类型体系被劫持。委派保证 `java.lang.*` 永远由 Bootstrap 加载。此外 `ClassLoader#preDefineClass` 还有一道硬检查（jdk25u 原文）：

```java
if ((name != null) && name.startsWith("java.")
        && this != getBuiltinPlatformClassLoader()) {
    throw new SecurityException("Prohibited package name: " + ...);
}
```

即**自定义加载器连 `defineClass("java.lang.Evil", ...)` 都做不了**——`java.*` 包只能由 Boot/Platform 定义。注意这是 Java 层检查，不是 JVM 层；JVM 层靠加载约束与访问控制兜底。

- **唯一性**：同一个类被不同加载器加载就是不同类型（1.2）。委派让「越基础的类越由上层统一加载」，避免 `Object` 出现 N 份导致任何对象都无法跨模块传递。

**边界/代价**：委派模型假设「上层看得见下层需要的类」，但**基础类回调用户代码**时这个假设不成立——SPI 就是典型（6.1）。另外委派链越深，首次加载的查找路径越长；类加载死锁（两个加载器互相委派 + 并发）也是真实风险，自定义加载器要注册 parallel-capable 并避免环形委派。

### 5.4 JDK 9 模块系统下的变化（版本归属高频考点）

| 维度 | JDK 8 | JDK 9+（含 11/17/21/25） |
| --- | --- | --- |
| 中间层 | Extension：`sun.misc.Launcher$ExtClassLoader`，加载 `lib/ext` | **Platform**：`ClassLoaders$PlatformClassLoader`；ext 机制整体移除（JEP 220），扩展类加载器「改名」为平台类加载器 |
| 实现基类 | Ext/App 都继承 `URLClassLoader` | 都继承 `BuiltinClassLoader`（→ `SecureClassLoader` → `ClassLoader`），**不再是 URLClassLoader**，强转 `(URLClassLoader) getSystemClassLoader()` 直接 ClassCastException |
| 类来源 | `rt.jar` + ext + classpath | 模块镜像（jimage）+ classpath；`sun.misc.Launcher` 移除 |
| 委派策略 | 纯 parent-first | **模块优先**：先按包名查所属模块，直接委派给该模块的加载器（见下） |
| 获取平台加载器 | 无公开 API | `ClassLoader.getPlatformClassLoader()`（JDK 9+） |

`BuiltinClassLoader#loadClassOrNull`（jdk25u 简化）展示了新策略：

```java
protected Class<?> loadClassOrNull(String cn, boolean resolve) {
    synchronized (getClassLoadingLock(cn)) {
        Class<?> c = findLoadedClass(cn);
        if (c == null) {
            LoadedModule loadedModule = findLoadedModule(cn);   // ① 包名 → 模块（boot 层全局映射）
            if (loadedModule != null) {
                BuiltinClassLoader loader = loadedModule.loader();
                if (loader == this) c = findClassInModuleOrNull(loadedModule, cn);
                else c = loader.loadClassOrNull(cn);            // ② 直接委派给模块所属加载器
            } else {
                if (parent != null) c = parent.loadClassOrNull(cn);   // ③ 无模块 → 传统 parent-first
                if (c == null && hasClassPath() && VM.isModuleSystemInited())
                    c = findClassOnClassPathOrNull(cn);         // ④ 再查 classpath
            }
        }
        if (resolve && c != null) resolveClass(c);
        return c;
    }
}
```

关键差异：**第 ② 步可以「向下」委派**——类 javadoc 原话：允许平台类加载器委派给应用类加载器，以支持 upgradeable modules（如把新版 `java.xml` 定义到平台加载器）。所以 JDK 9+ 的内置委派**不是严格的树形 parent-first**，而是「模块归属优先 + 其余 parent-first」。模块与层的概念见 JEP 261，6.4 简述。

### 5.5 强封装：模块系统对「反射式类加载」的约束

**结论**：模块系统不只改变委派结构，还给「按名反射访问 JDK 内部实现」加了一道逐年收紧的闸——JDK 9 模块化（JEP 220/261）先给过渡期；**JDK 16（JEP 396）把强封装变为默认**；**JDK 17（JEP 403）移除回退开关**，除关键内部 API 外一律强封装。

| 版本 | 默认行为 | 回退手段 |
| --- | --- | --- |
| JDK 9~15 | `--illegal-access=permit`：首次非法反射访问告警，之后放行 | `--illegal-access=deny` / `warn` |
| JDK 16（JEP 396） | 默认 `deny`：强封装成为默认行为 | `--illegal-access=permit` 仍可回退（告警） |
| JDK 17+（JEP 403） | 强封装固定；`--illegal-access` 已废弃，任何取值只告警不生效 | `--add-opens` / `--add-exports`（或 JAR 清单 `Add-Opens`）逐包开放 |

**与类加载的关系**：类照样能加载、`Class` 照样能拿到，但反射访问非 public 成员会抛 `InaccessibleObjectException`（直接引用非导出包则是 `IllegalAccessError`）；只有 `jdk.unsupported` 导出的 `sun.misc`/`sun.reflect` 等关键内部 API 例外（JEP 403 原文）。这对「靠深反射读写 JDK 内部字段」的序列化库、字节码工具、部分 ORM/JSON 库是硬约束。

**代价**：`--add-opens java.base/java.lang=ALL-UNNAMED` 这类参数是常见补丁，但它是**逐包打洞**——每升一次 JDK 都要重新审计哪些洞还必要；`Add-Opens` 写进 JAR 清单则把「打洞」固化成交付物。面试里能说清「模块化 → 强封装 → add-opens 是权宜而非解法」，比背 JEP 号更有价值；模块系统的整体考点见 [JVM 常见面试题总结](summary.md)。

---

## 6. 打破双亲委派：SPI、Tomcat、热部署与模块层

### 6.0 为什么「能被打破」而不被禁止

**结论**：双亲委派是 `ClassLoader#loadClass` 里的**Java 代码约定**，不是 JVM 不变量。JVM 真正强制的只有：类身份二元组（1.2）、加载约束（2.3）、访问控制，以及 Java 层 `defineClass` 的 `java.*` 禁令（5.3）。只要不碰这些底线，重写 `loadClass` 改变查找顺序完全合法——**框架要隔离、要热替换，就必须打破它**。历史上「三次大规模打破」：SPI（JDK 1.2 引入 JDBC 时）、OSGi/热部署、Tomcat webapp 隔离。

### 6.1 SPI + 线程上下文类加载器（TCCL）

**结论**：SPI 的矛盾是「**基础类要回调用户代码**」——`DriverManager` 由上层加载器加载（JDK 8 是 Bootstrap，JDK 9+ 是 Platform，`java.sql` 模块），但驱动实现在 classpath 上，只有 Application 加载器看得见。按双亲委派，`DriverManager` 永远加载不到驱动。解法：**线程上下文类加载器（Thread Context ClassLoader, TCCL）**——让父加载器「借用」子加载器。

```mermaid
sequenceDiagram
    participant App as 应用代码（AppClassLoader）
    participant DM as DriverManager（Platform 加载）
    participant SL as ServiceLoader
    participant TCCL as TCCL = AppClassLoader
    App->>DM: getConnection(url)
    DM->>DM: ensureDriversInitialized()
    DM->>SL: ServiceLoader.load(Driver.class)
    SL->>TCCL: Thread.currentThread().getContextClassLoader()
    SL->>TCCL: getResources("META-INF/services/java.sql.Driver")
    TCCL-->>SL: 驱动实现类名（如 com.mysql.cj.jdbc.Driver）
    SL->>TCCL: Class.forName(name, false, cl) → 实例化
    Note over DM,TCCL: 上层加载的代码，借 TCCL 加载了下层的类——委派方向被反转
```

源码锚点（jdk25u 已核验）：

- `ServiceLoader#load(Class)`：`ClassLoader cl = Thread.currentThread().getContextClassLoader();`——**默认就用 TCCL**；
- `DriverManager#ensureDriversInitialized`：`ServiceLoader.load(Driver.class)` 遍历 `META-INF/services/java.sql.Driver`（JDBC 4 自动注册，不再需要 `Class.forName`）；
- `Thread#getContextClassLoader` / `#setContextClassLoader`：线程创建时**继承父线程**的 TCCL，可显式设置。

**边界/代价**：TCCL 是「全局可变状态」，破坏了加载器的层次确定性——线程池复用线程时 TCCL 可能残留旧值；异步/虚拟线程场景要显式传递。Spring Boot 启动器切换 TCCL 的必要性见 [Boot 可执行 jar 专题](../spring/boot-executable-jar.md) 3.3 节。JNDI、JAXB、Servlet 容器初始化等 SPI 场景同理。

### 6.2 Tomcat：child-first 的 WebappClassLoader

**结论**：Tomcat 为**每个 webapp 创建一个独立加载器**（`WebappClassLoader`），并采用 **child-first（webapp 优先）**：先查 `/WEB-INF/classes` 与 `/WEB-INF/lib`，再委派父加载器。目的：webapp 之间隔离、webapp 自带依赖版本优先于容器共享库。

Tomcat 10.1 官方文档的加载器架构：

```mermaid
flowchart TD
    B["Bootstrap（JVM 核心类）"] --> S["System（bootstrap.jar / tomcat-juli.jar）"]
    S --> C["Common（$CATALINA_BASE/lib：catalina.jar、servlet-api.jar…）"]
    C --> W1["Webapp1（/WEB-INF/classes + /WEB-INF/lib）"]
    C --> W2["Webapp2（/WEB-INF/classes + /WEB-INF/lib）"]
```

webapp 加载器的查找顺序（官方文档原文归纳）：

| 顺序 | 来源 | 说明 |
| --- | --- | --- |
| 1 | JVM 基础类 | **永远委派优先**，不可覆盖 |
| 2 | `/WEB-INF/classes` | child-first 主体 |
| 3 | `/WEB-INF/lib/*.jar` | child-first 主体 |
| 4 | System 加载器 | 兜底 |
| 5 | Common 加载器 | 兜底 |

**例外（仍然 parent-first）**：Tomcat 实现的 Jakarta EE API（Servlet、JSP、EL、WebSocket）**总是先委派**——webapp 不允许自带一份 Servlet API 覆盖容器的；XML 解析器等可通过 upgradeable modules 覆盖。配置 `<Loader delegate="true"/>` 可整体切回标准 parent-first（顺序变为 Bootstrap → System → Common → webapp）。

**为什么 child-first**：① Servlet 规范（2.4 §9.7.2）建议 webapp 加载器优先本地仓库；② 两个 webapp 依赖同一个库的不同版本时互不干扰（各自加载器各定义一份，1.2 的唯一性规则保证隔离）；③ webapp 重新部署 = 丢弃旧加载器、创建新加载器，旧类随旧加载器可回收而卸载（7.3）——这是 Tomcat 热部署的基础。

**与 Spring Boot 的对照（避免混淆）**：Boot 的 `LaunchedClassLoader` **没有打破双亲委派**——它仍是 parent-first，只是父加载器的 classpath 只有 fat jar 根部、看不见 `BOOT-INF`，业务类「自然」全归子加载器。Tomcat 是**刻意 child-first**，Boot 是**利用可见性差**，两者机制不同。嵌套 jar 读取、URL 协议等细节见 [Boot 可执行 jar 专题](../spring/boot-executable-jar.md)，本文不重复。

### 6.3 热部署 / OSGi：每个模块一个加载器，网状委派

**结论**：热部署的本质是「**用新加载器加载新版本类，让旧加载器整体不可达，旧类随之卸载**」——因为已定义的类无法被同一个加载器重新定义（`defineClass` 对同名类抛 `LinkageError: duplicate class definition`）。

OSGi 把这条路走成了完整体系（以下为框架架构描述，依据 OSGi Core 规范的模块层定义）：

- **每个 Bundle 一个 ClassLoader**，Bundle 通过 `Export-Package`/`Import-Package` 声明包的导出与依赖；
- 委派关系**不是树，而是网**：加载请求按包依赖图在 Bundle 加载器之间横向委派（java.* 仍委派给父加载器）；
- Bundle 更新/卸载 → 换加载器 → 旧类可卸载，实现不停机热替换；
- 代价：依赖图复杂、「uses 约束」冲突、类身份碎片化导致的 `ClassCastException` 排查困难。

同类思路的轻量实现：Spring Boot devtools 用「base 加载器（第三方库）+ restart 加载器（业务类）」双加载器，重启只换后者；各类插件框架（PF4J 等）同理。**JDK 9 的模块层（ModuleLayer）提供了官方版本的「多加载器共存」基础设施**，见 6.4。

### 6.4 ModuleLayer 简述（JDK 9+）

`ModuleLayer`（JEP 261）= 「一组模块 → 加载器」的映射配置。boot layer 由 JVM 启动时创建（核心模块到 Boot/Platform，应用模块到 App）；程序可以用 `ModuleLayer.defineModulesWithOneLoader` 等 API 创建**自定义层**，把插件模块定义到独立加载器，层与层之间按模块读取关系委派——相当于把 OSGi 的「网状加载」收编进了 JDK 标准 API。面试提到「JDK 9 之后官方也支持非树形加载结构」即可，不必展开 API 细节。

### 6.5 三种打破方式对比

| 场景 | 机制 | 打破了什么 | 代价 |
| --- | --- | --- | --- |
| SPI | TCCL 反向借用 | 委派方向（父借子） | 全局可变状态，线程间易错配 |
| Tomcat | child-first + 每 webapp 一个加载器 | 查找顺序（先己后父） | 类身份碎片化；共享库需放 Common |
| OSGi/热部署 | 每模块一个加载器 + 网状委派 | 树形结构本身 | 依赖图复杂、卸载条件苛刻 |

---

## 7. 自定义 ClassLoader 实战与类卸载

### 7.1 两种姿势：重写 findClass vs 重写 loadClass

| 姿势 | 做法 | 委派模型 | 适用 |
| --- | --- | --- | --- |
| **重写 `findClass`（推荐）** | 保留 `loadClass` 骨架，只实现「父的找不到时自己怎么找」 | **保持双亲委派** | 自定义字节来源：加密 class、非标路径、网络、数据库 |
| 重写 `loadClass` | 自己决定查找顺序（如先己后父） | **打破双亲委派** | 隔离/热部署（Tomcat、OSGi 式需求） |

**结论**：只是「换个地方读字节码」就重写 `findClass`；需要「改变类的归属与可见性」才重写 `loadClass`。`defineClass` 是 `protected final`，**不可重写**——它是字节流进入 JVM 的唯一 Java 入口，内部做包名/签名检查（5.3）。

### 7.2 可运行示例：从自定义路径加载 XOR「加密」字节码

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

/** 从指定目录加载 .xclass（XOR 加密的 class 文件）；保持双亲委派：只重写 findClass */
public class XorClassLoader extends ClassLoader {
    static { registerAsParallelCapable(); }   // 按类名粒度加锁，支持并行加载

    private final Path dir;
    private final byte key;

    public XorClassLoader(Path dir, byte key, ClassLoader parent) {
        super(parent);                        // parent 决定委派链：传 app 加载器则 JDK 类照常向上
        this.dir = dir;
        this.key = key;
    }

    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        Path file = dir.resolve(name.replace('.', '/') + ".xclass");
        try {
            byte[] encoded = Files.readAllBytes(file);
            byte[] bytes = new byte[encoded.length];
            for (int i = 0; i < encoded.length; i++) {
                bytes[i] = (byte) (encoded[i] ^ key);   // 解密
            }
            // defineClass(String, byte[], int, int)：JDK 1.2 起的稳定签名，JDK 25 不变
            return defineClass(name, bytes, 0, bytes.length);
        } catch (IOException e) {
            throw new ClassNotFoundException(name, e);
        }
    }
}
```

使用（JDK 25 API；`Path.of` 为 JDK 11+，JDK 8 用 `Paths.get`）：

```java
ClassLoader loader = new XorClassLoader(Path.of("/opt/plugin"), (byte) 0x5A,
        ClassLoader.getSystemClassLoader());
Class<?> clazz = loader.loadClass("com.example.Plugin");      // 只加载，不初始化（4.5）
Object plugin = clazz.getDeclaredConstructor().newInstance(); // 反射实例化 → 触发初始化
```

要点与边界：

- **parent 的选择决定可见性**：传 `getSystemClassLoader()` → JDK 类与 classpath 类仍走委派，只有 classpath 没有的插件类才走 `findClass`；传 `null` → 只能看见 Boot 加载器定义的模块（如 `java.base`、`java.logging`、`java.xml`），`java.sql`、`java.net.http` 这类 Platform 模块类会直接 `ClassNotFoundException`（实测 `java.sql.DriverManager`、`java.net.http.HttpClient` 均不可见）。
- 同名类被两个 `XorClassLoader` 实例加载 → 两个类型（1.2 实测）；**热部署就是每次换一个新实例**。
- 加密只是混淆不是安全边界：密钥在进程内，`defineClass` 前字节终归是明文；真要防篡改用签名 jar + `ProtectionDomain`。
- 生成字节码的现代方式：JDK 24+ 的 **Class-File API**（JEP 484，`java.lang.classfile`）可替代 ASM 手工拼字节；本文实测 demo 即用内存字节数组直接 `defineClass` 验证了身份规则。

### 7.3 类卸载：三个条件与「为什么核心类不卸载」

**结论**：类卸载的规范判据只有一条（JLS SE 25 §12.7 原文）：

> A class or interface may be unloaded **if and only if its defining class loader may be reclaimed** by the garbage collector. … Classes and interfaces loaded by the bootstrap loader **may not be unloaded**.

工程上常表述为「三个条件同时满足」，它们是同一条判据的展开（引用链：实例 → Class 镜像 → 定义加载器 → 它定义的所有类）：

| 条件 | 含义 |
| --- | --- |
| 该类所有实例已被回收 | 实例引用着 Class 镜像 |
| 该类的 `java.lang.Class` 对象无引用 | 反射、静态字段缓存等都可能持有 |
| **定义它的 ClassLoader 已被回收** | 加载器活着，它定义的类就都可能被再次使用 |

**为什么 Bootstrap/Platform/Application 加载的类基本不卸载**：这三个内置加载器与进程同生命周期，永远可达 → 判据永远不满足（JLS 更是直接规定 Bootstrap 类不可卸载）。所以**类卸载只发生在自定义加载器场景**：Tomcat 重部署、OSGi Bundle 更新、插件系统。HotSpot 在 GC 时做类卸载（`-Xlog:class+unload=info` 可观测），各收集器的并发卸载细节见 [GC 基础与算法](gc-fundamentals-and-algorithms.md)。

**唯一的例外是 hidden class**（JDK 15+，JEP 371）：默认（非 `STRONG`）创建的 hidden class 与名义定义加载器只是「松耦合」——它存活期间会让加载器保持存活，但**最后一个实例/`Class` 引用消失后即可卸载，不要求加载器先被回收**；只有 `ClassOption.STRONG` 才恢复普通类「与加载器同生共死」的语义。所以上面的判据适用于普通类，hidden class 按 JEP 371 单独处理。

**边界/代价**：卸载对程序必须**透明**（JLS §12.7）——不能依赖「类被卸载」做任何语义；反过来，**任何一个隐蔽引用钉住旧加载器，整批旧类都卸载不掉**，这就是 Metaspace 泄漏（8.1）。

---

## 8. 边界与排查：Metaspace 泄漏与类加载日志

### 8.1 Metaspace 泄漏的典型来源

**结论**：Metaspace 涨 = 「类只增不减」。来源分两类：**不断生成新类**（动态字节码）与**旧加载器被钉住**（类卸载失败）。

| 来源 | 机制 | 版本归属（高频考点） |
| --- | --- | --- |
| JDK 动态代理 | 每种「接口组合 + 加载器」生成一个 `$ProxyN`；正常有弱引用缓存可复用，异常用法（每次新建加载器）会膨胀 | JDK 9+ 代理类定义在动态模块（jdk.proxy1/2…） |
| CGLIB / ByteBuddy | 每个被增强类生成子类；`Enhancer` 不缓存、或为每个对象新建加载器 → 类线性增长 | Spring 的代理有缓存，常规用法不泄漏 |
| Groovy / 脚本引擎 | `GroovyClassLoader.parseClass` 每次解析生成新类；脚本缓存不淘汰则持续增长 | — |
| 反射 inflation（核心反射，历史） | 反射调用超过阈值（默认 15 次）后生成 `GeneratedMethodAccessor` 字节码类 | **JDK ≤17**；JDK 18（JEP 416）核心反射改为 MethodHandle 实现，不再生成（`-Djdk.reflect.useDirectMethodHandle=false` 可临时回退旧实现） |
| 序列化构造器 accessor（历史） | `ReflectionFactory#newConstructorForSerialization` 生成 `GeneratedSerializationConstructorAccessor` 字节码类 | **JDK ≤21**；JDK 22（JDK-8315810）改为 MethodHandle 实现（旧实现仅留过渡开关）；JDK 24（JDK-8327624）清理旧生成器与 VM 对 `MagicAccessorImpl`/`DelegatingClassLoader` 的特殊支持；JDK 25 已无任何反射字节码生成 |
| ClassLoader 泄漏 | 旧 webapp 加载器被 ThreadLocal、注册到 DriverManager 的 JDBC Driver、静态缓存、shutdown hook、未停止的线程引用 → 整批类无法卸载 | Tomcat 反复重部署后 Metaspace OOM 的最常见根因 |

**hidden class 补充**（JDK 15+，JEP 371）：lambda/MethodHandle 的实现类是 hidden class——不可按名引用、不进 SystemDictionary 常规字典（`SystemDictionary::resolve_hidden_class_from_stream`）。它的卸载规则**不同于普通类**：默认（非 `STRONG`）模式下，最后一个实例/`Class` 引用消失即可卸载，即使定义它的加载器仍然存活；只有 `ClassOption.STRONG` 才要求加载器可回收。正常使用下不会累积，但若把它的 `Class`/实例缓存进长期存活的静态容器，同样会钉住不放。

### 8.2 观测命令：JDK 8 与 9+ 的分水岭

| 目的 | JDK 8 | JDK 9+ / 25（统一日志 -Xlog） |
| --- | --- | --- |
| 类加载日志 | `-XX:+TraceClassLoading` | `-Xlog:class+load=info`（或 `-verbose:class`） |
| 类卸载日志 | `-XX:+TraceClassUnloading` | `-Xlog:class+unload=info` |
| 初始化日志 | — | `-Xlog:class+init=info` |
| 各加载器加载类数 | `jmap -clstats <pid>` | `jcmd <pid> VM.classloader_stats` |
| 类明细统计 | `jcmd <pid> GC.class_stats`（需 `-XX:+UnlockDiagnosticVMOptions`） | 同左 |

版本三段式（deprecated → obsolete → removed）：**JDK 9** 引入统一日志（JEP 158）时，`-XX:+TraceClassLoading`/`TraceClassUnloading` 被废弃并映射为 `-Xlog:class+load=info`/`-Xlog:class+unload=info` 的别名——JDK 11 实测提示 `-XX:+TraceClassLoading is deprecated. Will use -Xlog:class+load=info instead.`；**JDK 16** 起标记为 obsolete（仅告警、不再生效，`arguments.cpp` 的 obsolete 表中 `obsolete_from = jdk(16)`、`removed_in = jdk(17)`）；**JDK 17** 彻底移除，JDK 21/23 实测报 `Unrecognized VM option 'TraceClassLoading'` 并拒绝启动。`-Xlog:class+load` 输出形如：

```text
[0.038s][info][class,load] java.lang.Object source: shared objects file
```

`source: shared objects file` 表示该类来自 CDS 归档而非现场解析——启动期大量核心类走这条快路径（第 9 章）。

### 8.3 Metaspace OOM 排查流程

```mermaid
flowchart TD
    A["Metaspace 持续增长 / OOM: Metaspace"] --> B["-Xlog:class+load 观察还在加载什么类"]
    B --> C{"类名特征？"}
    C -- "$Proxy / CGLIB / Groovy" --> D["动态类失控：检查代理/脚本缓存<br/>是否每次新建加载器"]
    C -- "业务类重复出现" --> E["加载器泄漏：jcmd VM.classloader_stats<br/>看加载器实例数是否只增不减"]
    E --> F["jmap -dump + MAT<br/>按 ClassLoader 查 GC Root 引用链"]
    F --> G["常见钉住点：ThreadLocal 未 remove、<br/>JDBC Driver 未 deregister、静态缓存、<br/>未停止的线程/定时器"]
    D --> H["修复：缓存复用 / 收敛加载器数量"]
    G --> H
```

参数速查：`-XX:MaxMetaspaceSize`（默认**无上限**，受本地内存约束，容器里建议显式设置）、`-XX:MetaspaceSize`（首次触发 Full GC 的阈值）、`-XX:CompressedClassSpaceSize`（压缩类空间，默认 1G）。完整的内存问题排查与调优见 [GC 调优与内存问题](gc-tuning-and-memory-issues.md)，工具链见 [性能工具与排查](performance-tools-and-troubleshooting.md)。

---

## 9. 选型与权衡：什么时候值得造加载器

### 9.1 决策表

| 需求 | 方案 | 不该做的 |
| --- | --- | --- |
| 插件隔离 / 多版本共存 | 每插件一个加载器（PF4J/OSGi/ModuleLayer） | 全塞一个 classpath 靠仲裁 |
| 热部署 | 换加载器 + 保证旧加载器不可达 | 试图同加载器重定义类（LinkageError） |
| 加密 / 非标字节来源 | 重写 findClass + defineClass | 重写 loadClass（没必要地打破委派） |
| 普通业务应用 | **用内置三层，什么都不做** | 自造加载器增加身份碎片与泄漏面 |

代价清单：类身份碎片化（跨加载器 ClassCastException）、泄漏风险（8.1）、调试复杂度（栈里多个加载器、`-verbose:class` 才能定位来源）、委派链查找开销。**隔离是有价格的，没有隔离需求就不要付。**

### 9.2 AOT cache 正在改变「类加载很贵」的前提

类加载的成本（读字节、解析、验证、链接）传统上每次启动都要付。演进路线：

| 技术 | 版本 | 缓存什么 |
| --- | --- | --- |
| CDS / AppCDS | JDK 5 / 10（JEP 310） | 类元数据的共享归档 |
| 默认 CDS 归档 / 动态归档 | JDK 12（JEP 341）/ 13（JEP 350） | 开箱即用的核心类归档 / 退出时自动 dump |
| **AOT cache** | **JDK 24（JEP 483）** | **类加载 + 链接的结果**（不止元数据） |
| AOT 命令行简化 / 方法 profiling | **JDK 25（JEP 514 / 515）** | 一步产出缓存 / 缓存方法 profile 供 JIT 复用 |

JDK 25 的用法（JEP 514 核验）：

```bash
java -XX:AOTCacheOutput=app.aot -cp app.jar com.example.App   # 训练跑：记录并产出缓存
java -XX:AOTCache=app.aot -cp app.jar com.example.App         # 正式跑：挂上缓存
```

对 Spring Boot 这类「启动期加载上万个类」的应用收益显著，Boot 3.3+ 已集成 CDS/AOT 流程（见 [Boot 可执行 jar 专题](../spring/boot-executable-jar.md) 6.3 节）；JVM 版本演进全景见 [JVM 演进与生态](jvm-evolution-and-ecosystem.md)。另一条路 GraalVM native image 则走向**封闭世界**：运行期不再加载新类，动态代理/反射需构建期登记——与「运行时类加载」是根本不同的取舍。

---

## 10. 高频追问集

**Q1：为什么双亲委派能被打破，JVM 不禁止？**
期望答案：双亲委派是 `ClassLoader#loadClass` 的 Java 代码约定，不是 JVM 不变量；JVM 强制的是类身份（加载器+名字）、加载约束、访问控制，Java 层另有 `defineClass` 的 `java.*` 禁令。SPI/Tomcat/OSGi 重写 loadClass 或借 TCCL 都合法。能说出「约定 vs 强制」的边界即满分。

**Q2：Class.forName 和 ClassLoader.loadClass 的区别？**
期望答案：forName(name) 默认 initialize=true，执行 `<clinit>`；loadClass 只加载不初始化（链接也不保证）。JDBC 老式 `Class.forName(driver)` 就是靠初始化触发 static 注册块。补充 JDK 9 的 forName(Module,String) 不链接不初始化、返回 null。

**Q3：静态内部类单例为什么懒加载且线程安全？**
期望答案：外部类初始化不触发内部类（无主动使用）；首次 getstatic INSTANCE 才触发 Holder 的 `<clinit>`；JVM 用初始化锁 + 状态机保证 `<clinit>` 并发下只执行一次（InstanceKlass::initialize_impl），无需业务加锁，也没有 DCL 的重排问题。

**Q4：Tomcat 为什么 child-first？哪些类例外？**
期望答案：webapp 隔离 + 自带依赖版本优先（Servlet 规范建议）；JVM 基础类与 Tomcat 实现的 Jakarta EE API（Servlet/JSP/EL/WebSocket）仍 parent-first；`<Loader delegate="true"/>` 可整体切回。对比 Boot：parent-first 但父看不见 BOOT-INF，机制不同。

**Q5：类卸载的条件？为什么核心类不卸载？**
期望答案：普通类按 JLS §12.7——当且仅当定义加载器可被 GC 回收；展开为实例全回收、Class 对象无引用、加载器无引用三条。内置三层加载器与进程同寿，Bootstrap 类规范明确不可卸载；所以卸载只发生在自定义加载器场景。补充例外：hidden class 默认（非 STRONG）不要求加载器可回收，最后一个引用消失即可卸载（JEP 371）。

**Q6：static final 字段一定不触发初始化吗？**
期望答案：不一定。只有「编译期常量表达式初始化的基本类型/String」（constant variable，有 ConstantValue 属性）会被内联传播、不触发；`static final Integer`、`new` 出来的对象都不是编译期常量，走 getstatic 触发初始化。实测对比见 4.3。

**Q7：`<clinit>` 会死锁吗？JVM 不是保证线程安全吗？**
期望答案：JVM 只保证同一个类不被并发初始化（同线程可重入），不保证跨类初始化无环。两个类的 clinit 互相触发对方并等待即死锁（4.4 实测复现）。规范：clinit 里不起线程、不拿业务锁、不做耗时操作。

**Q8：JDK 9 对类加载器改了什么？**
期望答案：ExtClassLoader → PlatformClassLoader（JEP 220 移除 ext 机制）；不再继承 URLClassLoader，改为 BuiltinClassLoader；委派变为「模块归属优先，可向下委派，其余 parent-first」；新增 getPlatformClassLoader()、ModuleLayer。强转 URLClassLoader 的代码会 ClassCastException。

**Q9：数组类为什么不走 ClassLoader？**
期望答案：数组类无外部二进制表示，由 JVM 直接创建（JVMS §5.3.3，SystemDictionary::resolve_array_class_or_null）；定义加载器标记为组件类型的加载器（基本类型组件 → bootstrap）。所以 new Parent[10] 不触发 Parent 初始化。

**Q10：Metaspace OOM 怎么排查？反射 inflation 还在吗？**
期望答案：先 -Xlog:class+load 看新增类特征（$Proxy/CGLIB/Groovy → 动态类失控；业务类重复 → 加载器泄漏），再 VM.classloader_stats + MAT 找钉住旧加载器的 GC Root（ThreadLocal/JDBC Driver/静态缓存）。版本点要分开报：**`GeneratedMethodAccessor`（核心反射）≤17**，JDK 18（JEP 416）改 MethodHandle；**`GeneratedSerializationConstructorAccessor`（序列化构造器）≤21**，JDK 22（JDK-8315810）改 MethodHandle；JDK 24（JDK-8327624）清理 VM 对 `MagicAccessorImpl`/`DelegatingClassLoader` 的特殊支持，JDK 25 已无任何反射字节码生成——答「accessor 泄漏」前先报 JDK 版本。

**Q11：同一个类被两个加载器加载，instanceof 为什么是 false？**
期望答案：类身份 = 定义加载器实例 + 全限定名；两个加载器各定义一份就是两个类型，isAssignableFrom/instanceof/强转全判否。这是隔离的根基，也是「X cannot be cast to X」的根因。

**Q12：准备阶段 static final int 到底是 0 还是常量值？**
期望答案：分三层——JVMS §5.4.2 准备只赋零值；§5.5 初始化过程第一步赋 ConstantValue；HotSpot 实际在创建 Class 镜像时（加载期）就写入（java_lang_Class::initialize_mirror_fields）。普通 static 字段准备后是零值，`<clinit>` 才赋真值。

---

## 11. 参考资料

**规范与官方文档**

- JVMS SE 25 · Chapter 5 Loading, Linking, and Initializing：<https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html>（§5.3.3 数组类、§5.4.2 准备、§5.4.3 解析、§5.5 初始化六类触发）
- JLS SE 25 · §12.7 Unloading of Classes and Interfaces：<https://docs.oracle.com/javase/specs/jls/se25/html/jls-12.html>
- JVMS SE 25 · §4.7.2 The ConstantValue Attribute：<https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.7.2>
- ClassLoader javadoc（JDK 25）：<https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ClassLoader.html>
- JEP 220 Modular Run-Time Images（ext 机制移除、扩展加载器改名平台加载器）：<https://openjdk.org/jeps/220>
- JEP 261 Module System：<https://openjdk.org/jeps/261>
- JEP 371 Hidden Classes（默认非 STRONG 可独立于加载器卸载）：<https://openjdk.org/jeps/371>
- JEP 396 Strongly Encapsulate JDK Internals by Default（JDK 16，--illegal-access 默认 deny）：<https://openjdk.org/jeps/396>
- JEP 403 Strongly Encapsulate JDK Internals（JDK 17，移除 --illegal-access 回退）：<https://openjdk.org/jeps/403>
- JEP 416 Reimplement Core Reflection with Method Handles（JDK 18）：<https://openjdk.org/jeps/416>
- JEP 483 Ahead-of-Time Class Loading & Linking（JDK 24）：<https://openjdk.org/jeps/483>
- JEP 484 Class-File API（JDK 24）：<https://openjdk.org/jeps/484>
- JEP 514 Ahead-of-Time Command-Line Ergonomics（JDK 25，-XX:AOTCacheOutput）：<https://openjdk.org/jeps/514>
- JEP 515 Ahead-of-Time Method Profiling（JDK 25）：<https://openjdk.org/jeps/515>
- JDK-8315810 Reimplement ReflectionFactory::newConstructorForSerialization with method handles（JDK 22，序列化构造器 accessor 改 MethodHandle）：<https://bugs.openjdk.org/browse/JDK-8315810>
- JDK-8327624 Remove VM implementation that bypass verification for core reflection（JDK 24，清理 MagicAccessorImpl/DelegatingClassLoader 特殊支持与旧生成器）：<https://bugs.openjdk.org/browse/JDK-8327624>
- Tomcat 10.1 Class Loader How-To（层次、child-first 例外、delegate 属性）：<https://tomcat.apache.org/tomcat-10.1-doc/class-loader-howto.html>
- OSGi Core Specification（模块层与 Bundle 类加载）：<https://docs.osgi.org/specification/osgi.core/8.0.0/>

**源码锚点（核对自 GitHub openjdk/jdk25u master）**

- Java 侧：`ClassLoader#loadClass` / `#getClassLoadingLock` / `#preDefineClass` / `#findBootstrapClassOrNull`、`BuiltinClassLoader#loadClassOrNull`（构造器隐藏 boot parent）、`ClassLoaders`（BootClassLoader/PlatformClassLoader/AppClassLoader）、`ServiceLoader#load`、`DriverManager#ensureDriversInitialized`、`Class#forName` / `#forName0` / `#forName(Module,String)`
- HotSpot 侧：`ClassFileParser::parse_stream` / `::create_instance_klass`（src/hotspot/share/classfile/classFileParser.cpp）、`SystemDictionary::resolve_or_fail` / `::resolve_instance_class_or_null` / `::resolve_array_class_or_null` / `::resolve_from_stream` / `::resolve_hidden_class_from_stream`（src/hotspot/share/classfile/systemDictionary.cpp）、`InstanceKlass::initialize_impl` / `::link_class_impl` / `::init_lock` / `::initialize_super_interfaces`（src/hotspot/share/oops/instanceKlass.cpp）、`Verifier::verify`（src/hotspot/share/classfile/verifier.cpp）、`java_lang_Class::initialize_mirror_fields`（src/hotspot/share/classfile/javaClasses.cpp，ConstantValue 赋值）、`JVM_DefineClassWithSource`（src/hotspot/share/prims/jvm.cpp）
- 实测环境：Corretto 21.0.6（加载器层次、被动引用、类身份、forName 初始化差异、clinit 死锁、-Xlog 开关均实测）；OSGi 网状委派为框架架构描述，未逐条核对源码

**兄弟专题**

- [内存区域与对象布局](memory-areas-and-object-layout.md)（Metaspace 与 Class 镜像的存放）
- [字节码与执行引擎](bytecode-and-execution-engine.md)（常量池、invokedynamic、MethodHandle）
- [GC 基础与算法](gc-fundamentals-and-algorithms.md)（类卸载与 GC）
- [GC 调优与内存问题](gc-tuning-and-memory-issues.md)、[性能工具与排查](performance-tools-and-troubleshooting.md)（Metaspace OOM 排查）
- [JVM 演进与生态](jvm-evolution-and-ecosystem.md)（CDS/AOT 路线）
- [Spring Boot 的 JAR 为什么可以直接运行？](../spring/boot-executable-jar.md)（嵌套 jar 类加载、TCCL、CDS 集成）
- [死锁与并发问题排查](../concurrency/deadlock-and-troubleshooting.md)（clinit 死锁的通用排查）

---

## 附：一页速记

**生命周期**
1. 七阶段：加载 → 验证 → 准备 → 解析 → 初始化 → 使用 → 卸载；验证+准备+解析 = 链接；解析可惰性，晚于初始化。
2. 类身份 = 定义加载器实例 + 全限定名；同字节码不同加载器 = 两个类型，instanceof 判否。
3. 加载三件事：字节流 → 方法区运行时结构（Metaspace）+ 堆中 Class 镜像；数组类由 JVM 直接创建，加载器跟随组件类型。

**链接与初始化**
4. 验证四步：文件格式 / 元数据 / 字节码 / 符号引用；defineClass 可加载任意字节，所以必须验。
5. 准备：static 字段零值；ConstantValue（static final 编译期常量）规范上属初始化第一步，HotSpot 在镜像创建时就赋值。
6. 初始化六类主动使用：new/静态读写/静态调用、反射、子类初始化、main 类、MethodHandle（REF_getStatic 等四种）、default 方法接口。
7. 被动引用不触发：子类引父类静态字段（只初始化父类）、数组定义、编译期常量内联；Integer 装箱不是常量。
8. `<clinit>` 由 JVM 加锁保证只执行一次（同线程可重入）；跨类互相触发可死锁；失败后类标记 error，再访问抛 NoClassDefFoundError。
9. forName(name) 初始化，loadClass 不初始化；JDBC 老写法靠前者触发 Driver 注册。

**委派与打破**
10. 双亲委派 = loadClass 的 Java 约定：findLoadedClass → parent → findClass；不是 JVM 铁律，可重写。
11. JDK 25 三层：Bootstrap（null）/ Platform / App，均 BuiltinClassLoader；JDK 8 的 Ext 继承 URLClassLoader，9 起 ext 移除（JEP 220）。
12. JDK 9+ 模块优先委派：包 → 模块 → 所属加载器（可向下），其余 parent-first。
13. 安全底线：java.* 只能 Boot/Platform 定义（preDefineClass 抛 SecurityException）。
14. SPI 靠 TCCL 反向委派（ServiceLoader.load 默认取 TCCL）；Tomcat child-first（JRE 基础类与 Jakarta EE API 例外）；OSGi 每 Bundle 一加载器、网状委派。
15. Boot fat jar 没打破委派：parent-first + 父看不见 BOOT-INF；与 Tomcat 机制不同。

**实战与排查**
16. 自定义加载器：换字节来源重写 findClass（保委派），要隔离/热部署才重写 loadClass；defineClass 是 final 不可重写。
17. 类卸载 ⇔ 定义加载器可回收（JLS §12.7）；内置加载器与进程同寿 → 核心类不卸载；热部署 = 换新加载器 + 旧的不可达。例外：hidden class 默认（非 STRONG）不要求加载器可回收。
18. Metaspace 泄漏两类：动态类失控（代理/CGLIB/Groovy）与加载器被钉住（ThreadLocal/JDBC Driver/静态缓存）；核心反射 inflation ≤17（18 JEP 416），序列化构造器 accessor ≤21（22 JDK-8315810），24（JDK-8327624）清理 MagicAccessorImpl。
19. 日志：JDK 9+ 用 -Xlog:class+load/unload/init；TraceClassLoading 三段式（9 废弃映射 → 16 obsolete → 17 移除，实测拒绝启动）；jcmd VM.classloader_stats + MAT 查加载器泄漏。
20. JDK 24/25 AOT cache（JEP 483/514/515）缓存加载+链接结果：-XX:AOTCacheOutput 训练、-XX:AOTCache 使用。

**一句话**
> 类加载的所有面试题，最终都指向同一个判断：**类的身份由「谁定义它」决定——双亲委派是为了让基础类的身份唯一，打破委派是为了让应用类的身份可隔离、可替换，而代价（ClassCastException、Metaspace 泄漏）都来自身份碎片化。**