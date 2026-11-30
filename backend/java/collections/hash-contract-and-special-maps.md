# 哈希契约与键设计：equals/hashCode、碰撞攻击、IdentityHashMap 与 WeakHashMap

> 一句话概括：所有基于哈希的集合（HashMap / HashSet / WeakHashMap……）只认两件事——`hashCode()` 决定去哪个桶、`equals()` 决定是不是同一个键；**键设计错一步，集合就静默失效**（查不到、去重失败、留下删不掉的幽灵条目）；键设计对了，还要面对哈希碰撞的必然性与 HashDoS 攻击。本文把 equals/hashCode 契约、正确的键写法（含 record）、identity hash、碰撞攻击与 JDK 的两代应对，以及两个「有意不守契约」的特殊 Map——IdentityHashMap 与 WeakHashMap——讲到源码级。

预计阅读时间：大约 115 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 JDK 21（LTS）源码为主基线（本机 Corretto 21.0.6 的 `src.zip`，示例均在 JDK 21.0.6 上编译运行通过，输出原样贴出）；JDK 8 是集合实现的分水岭（HashMap 树化、alternative hashing 的移除都发生在这一版），JDK 7/8 行为差异单独注明；JDK 9+ 特性注明引入版本；JDK 25 为当前最新 LTS（2025-09 发布）。源码锚点用 `类名#方法名` 标注，版本归属均对照本机 JDK 8/11/21/23 源码或官方文档核实。总结文档给结论，本文给机制与证据：每个机制按「**结论** → **机制** → **边界/代价** → **实践/追问**」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1、3.2~3.3、4.1、4.4、6.1、7.1 | 五条契约、为什么必须同时重写、String/枚举的 hashCode、什么是 identity / weak Map、什么能当 key |
| 中级（1~3 年） | 全部，重点 2.2~2.4、3.1、4.2、5.1~5.3、6.2、7.2 | 继承对称性、record 的 ObjectMethods、可变 key 幽灵条目、碰撞攻击与 JDK 两代应对、两张特殊表的源码结构 |
| 高级（3 年+） | 2.3、4.3、5.4、6.3、7.3~7.4、8、9 | IDE 模板坑、compareTo 与 equals 一致性、树化缓解的边界、IdentityHashMap 的删除重排、WeakHashMap 泄漏链、排查思路 |
| 选型/架构 | 4.4、5.4、6.4、7.5、9 | 键类型选型表、Web 层防御清单、identity set 与对象图去重、weak key 与缓存框架边界 |

目录：

1. 哈希契约：equals 五条与 hashCode 三条
2. 正确重写：工具方法、继承陷阱与 record 键
3. identity hash 与常用键类型的 hashCode 实现
4. HashMap 如何消费契约：定位、比较与可变 key
5. 哈希碰撞与碰撞攻击（HashDoS）
6. IdentityHashMap：按 == 比较键的 Map
7. WeakHashMap：键被回收就自动消失的 Map
8. 哈希相关的性能细节
9. 排查：HashSet「重复」、get 不到、WeakHashMap「泄漏」
10. 高频追问集
11. 参考资料

---

## 1. 哈希契约：equals 五条与 hashCode 三条

### 1.1 equals 的五条与 Object 的默认实现

**结论**：`Object#equals` 的 Javadoc 把 `equals` 定义为非空引用上的**等价关系**（equivalence relation），五条缺一不可；`Object` 的默认实现是 `this == obj`——「最挑剔的等价关系」，每个等价类只有一个元素。

| 条款 | Javadoc 原文（JDK 21 `java.lang.Object`） | 含义 |
| --- | --- | --- |
| 自反 reflexive | for any non-null reference value `x`, `x.equals(x)` should return `true` | 自己等于自己 |
| 对称 symmetric | `x.equals(y)` should return `true` if and only if `y.equals(x)` returns `true` | 两个方向必须一致 |
| 传递 transitive | if `x.equals(y)` returns `true` and `y.equals(z)` returns `true`, then `x.equals(z)` should return `true` | 相等可以接力 |
| 一致 consistent | multiple invocations of `x.equals(y)` consistently return `true` or consistently return `false`, provided no information used in `equals` comparisons on the objects is modified | 不改信息结果不变——**这就是可变字段不该参与 equals 的契约根源**（4.2） |
| 非空 | for any non-null reference value `x`, `x.equals(null)` should return `false` | 对 null 永远 false，不抛 NPE |

```java
// Object#hashCode / #equals（JDK 21）
@IntrinsicCandidate
public native int hashCode();

public boolean equals(Object obj) {
    return (this == obj);
}
```

**边界**：契约每一条都是「should」，JVM 不检查；违反它的惩罚不是异常，而是**所有依赖等价关系的工具悄悄出错**——`HashSet.contains` 为 false、`HashMap.get` 为 null、`List.indexOf` 找不到、`containsAll` 判错。Javadoc 还点明等价关系的意义：同一等价类的成员「substitutable for each other」——HashMap 允许用一个**新构造**的键查到**老条目**，靠的正是这一点。

### 1.2 hashCode 的三条与「为什么必须同时重写」

| 条款 | Javadoc 原文 | 含义 |
| --- | --- | --- |
| 一致 | Whenever it is invoked on the same object more than once during an execution of a Java application, the `hashCode` method must consistently return the same integer, provided no information used in `equals` comparisons on the object is modified. This integer need not remain consistent from one execution of an application to another execution of the same application. | 同一对象、同一次运行 hash 不变；**跨运行不要求一致**（identity hash 不可持久化） |
| 相等 ⇒ 同 hash | If two objects are equal according to the `equals` method, then calling the `hashCode` method on each of the two objects must produce the same integer result. | 硬约束，违反它哈希表就找不到 |
| 不相等 ⇏ 不同 hash | It is *not* required that if two objects are unequal according to the `equals` method, then calling the `hashCode` method on each of the two objects must produce distinct integer results. However, the programmer should be aware that producing distinct integer results for unequal objects may improve the performance of hash tables. | 碰撞合法，只影响性能 |

`Object#equals` 的 `@apiNote` 把两份契约绑在一起：*It is generally necessary to override the `hashCode` method whenever this method is overridden, so as to maintain the general contract for the `hashCode` method, which states that equal objects must have equal hash codes.*

**机制**：HashMap 用 `(n - 1) & hash(key)` 定位桶（`hash(key)` 即 `key.hashCode()` 高 16 位异或进低 16 位，见 4.1），再在桶内比较 `hash` 字段与 `equals`。只重写 `equals` 的类，两个「相等」的对象拿到的是两个不同的 identity hash，大概率落在不同桶，`equals` 根本没机会被调用。可运行示例（JDK 21.0.6）：

```java
import java.util.*;

public class BrokenKeyDemo {
    static final class Point {
        final int x, y;
        Point(int x, int y) { this.x = x; this.y = y; }
        @Override public boolean equals(Object o) {
            if (!(o instanceof Point p)) return false;
            return p.x == x && p.y == y;
        }
        // 故意不重写 hashCode：沿用 Object 的 identity hash
        @Override public String toString() { return "(" + x + "," + y + ")"; }
    }

    public static void main(String[] args) {
        Point p1 = new Point(1, 2), p2 = new Point(1, 2);
        System.out.println("p1.equals(p2) = " + p1.equals(p2));
        System.out.println("p1.hashCode() = " + p1.hashCode() + ", p2.hashCode() = " + p2.hashCode());

        Set<Point> set = new HashSet<>();
        set.add(p1);
        set.add(p2);
        System.out.println("HashSet.size() = " + set.size() + " -> " + set);

        Map<Point, String> map = new HashMap<>();
        map.put(p1, "p1");
        System.out.println("map.get(p1) = " + map.get(p1));
        System.out.println("map.get(p2) = " + map.get(p2) + "  (p2.equals(p1) 为 true，却查不到)");
    }
}
```

```text
p1.equals(p2) = true
p1.hashCode() = 71587369, p2.hashCode() = 1169794610
HashSet.size() = 2 -> [(1,2), (1,2)]
map.get(p1) = p1
map.get(p2) = null  (p2.equals(p1) 为 true，却查不到)
```

**边界/代价**：这类 bug 的症状常是「偶尔查不到」而非「一直查不到」——两个 identity hash 碰巧落在同一个桶（默认 16 个桶，概率约 1/16）时 `equals` 会被调用、查找成功。小样本测试可能通过，数据量上去后稳定复现，是典型的「概率性数据丢失」。（输出中的两个 identity hash 每次运行都不同，3.1 会解释它是什么。）

### 1.3 反过来：hashCode 相等不要求 equals 相等

**结论**：hash 相同只意味着「可能在同一个桶」，是否同一个键由 `equals` 决定。`Integer.valueOf(1).hashCode()` 与 `Long.valueOf(1).hashCode()` 都是 1（见 3.3），把两者放进同一个 `HashSet` 得到 2 个元素——hash 相同、`equals` 为 false。

```text
HashSet 加入 Integer 1 与 Long 1: size = 2  (hash 相同、equals 不同 → 两条)
```

**追问：hash 相等、equals 不等的两个键在 HashMap 里会怎样？** 落在同一个桶，链表（或红黑树）里各占一个节点，查找时逐个 `equals` 排除。这是「碰撞」的常态，也是第 5 节攻击的入口。

---

## 2. 正确重写：工具方法、继承陷阱与 record 键

### 2.1 工具方法：Objects 与 Arrays

**结论**：手写 `equals`/`hashCode` 时，引用字段用 `Objects.equals`/`Objects.hashCode`（null 安全），浮点字段用 `Double.compare`/`Float.compare`，多字段组合用 `Objects.hash`（可读）或手写 31 多项式（性能），数组字段用 `Arrays.equals`/`Arrays.hashCode`。

| 场景 | 推荐写法 | 原因（源码锚点） |
| --- | --- | --- |
| 引用字段可能为 null | `Objects.equals(a.f, b.f)` | `(a == b) \|\| (a != null && a.equals(b))`（`Objects#equals`），自动处理 `x.equals(null)` |
| 引用字段 hash | `Objects.hashCode(f)` | `o != null ? o.hashCode() : 0`（`Objects#hashCode`） |
| 浮点字段 | `Double.compare(a.d, b.d) == 0`；hash 用 `Double.hashCode(d)` | `==` 对 NaN 永远 false、对 ±0.0 不区分；`Double#compare` 走 `doubleToLongBits` 位比较，`Double#hashCode` = `Long.hashCode(doubleToLongBits(value))`，两者口径一致 |
| 数组字段 | `Arrays.equals(a.arr, b.arr)` / `Arrays.hashCode(arr)` | 数组自身的 `equals`/`hashCode` 是 identity 版本（3.4）；多维数组用 `deepEquals`/`deepHashCode` |
| 多字段组合 | `Objects.hash(a, b, c)` | 直接 `return Arrays.hashCode(values)`（`Objects#hash` 源码）；`Arrays#hashCode(Object[])` 从 `result = 1` 起，对每个元素 `result = 31 * result + (element == null ? 0 : element.hashCode())` |
| 热点路径 | 手写 `31 * (31 * (31 + h(a)) + h(b)) + h(c)` | `Objects.hash` 是可变参数：每次调用分配一个 `Object[]` 并装箱基本类型 |

**边界：`Objects.hash` 的单参数坑。** Javadoc 明确警告：*When a single object reference is supplied, the returned value does not equal the hash code of that object reference.* `Objects.hash("abc")` = `31 * 1 + "abc".hashCode()`，与 `"abc".hashCode()` 不同；单参数请用 `Objects.hashCode(o)`。这不违反契约（只是值不同），但会让只有一个字段的类的 hash 整体偏移 31，与直接调用 `hashCode` 的地方对不上。

```text
Objects.hash("abc") == "abc".hashCode(): false
Objects.hashCode("abc") == "abc".hashCode(): true
```

### 2.2 继承与对称性：Point / ColorPoint

**结论**：用 `instanceof` 实现 `equals` 的类一旦被继承、子类「加字段再重写 equals」，必然破坏对称性；改用 `getClass()` 则破坏「子类实例等于父类实例」的替换语义——两条路都不通，除非类是 `final`（或改用组合）。

```java
import java.util.*;

public class InheritanceEqualsDemo {
    static class Point {
        final int x, y;
        Point(int x, int y) { this.x = x; this.y = y; }
        @Override public boolean equals(Object o) {
            if (!(o instanceof Point p)) return false;
            return p.x == x && p.y == y;
        }
        @Override public int hashCode() { return 31 * x + y; }
    }

    static class ColorPoint extends Point {
        final String color;
        ColorPoint(int x, int y, String color) { super(x, y); this.color = color; }
        @Override public boolean equals(Object o) {
            if (!(o instanceof ColorPoint cp)) return false;
            return super.equals(o) && cp.color.equals(color);
        }
        // 不重写 hashCode：沿用 Point 的 31*x + y，保证父子对象落在同一个桶，才能暴露 equals 的不对称
    }

    public static void main(String[] args) {
        Point p = new Point(1, 2);
        ColorPoint cp = new ColorPoint(1, 2, "red");
        System.out.println("p.equals(cp)  = " + p.equals(cp));
        System.out.println("cp.equals(p)  = " + cp.equals(p) + "  <- 对称性被破坏");

        Set<Point> s1 = new HashSet<>(); s1.add(p); s1.add(cp);
        Set<Point> s2 = new HashSet<>(); s2.add(cp); s2.add(p);
        System.out.println("先 add p 再 add cp: size = " + s1.size() + "  (调用 cp.equals(p) = false，加入)");
        System.out.println("先 add cp 再 add p: size = " + s2.size() + "  (调用 p.equals(cp) = true，视为已存在)");
    }
}
```

```text
p.equals(cp)  = true
cp.equals(p)  = false  <- 对称性被破坏
先 add p 再 add cp: size = 2  (调用 cp.equals(p) = false，加入)
先 add cp 再 add p: size = 1  (调用 p.equals(cp) = true，视为已存在)
```

**机制**：`HashMap#putVal` 对「新 key vs 桶内已有 key」调用的是**新 key 的 `equals`**（`key.equals(k)`，见 4.1）。先 `add(p)` 再 `add(cp)` 时调用 `cp.equals(p)` = false → 加入；反过来调用 `p.equals(cp)` = true → 视为已存在。于是 `HashSet` 的结果取决于插入顺序——比「两个方向不一致」更隐蔽。

**边界**：这个坑在 JDK 里也有——`java.sql.Timestamp` 继承 `java.util.Date` 并增加 nanos：`Timestamp#equals(Object)` 对非 `Timestamp` 一律 false，而 `Date#equals` 只比较 `getTime()`，于是同一毫秒的两个对象 `date.equals(ts)` 为 true、`ts.equals(date)` 为 false（JDK 21 实测）。`getClass()` 版 `equals` 能保证对称与一致，代价是 `Point` 与 `ColorPoint` 永远不等——对值对象通常正是想要的，对需要多态比较的类则不可接受。

**实践**：Effective Java 的解法只有两条——① 类（或 `equals`）声明为 `final`，不允许继承；② 不继承，改用**组合**：`ColorPoint` 持有一个 `Point` 字段并提供 `asPoint()` 视图。

### 2.3 IDE 生成模板的坑

| 模板行为 | 坑 | 对策 |
| --- | --- | --- |
| 默认 `instanceof` 分支 | 继承对称性问题（2.2） | 类 `final`，或改 `getClass()` |
| 「选择所有字段」 | 可变字段、缓存字段、时间戳参与 equals：put 后一变就找不到（4.2）；派生字段让「逻辑相同」的对象不等 | 只纳入身份字段；key 类只放不可变字段 |
| 数组字段用 `==` 或 `Objects.equals` | 退化为引用比较 | `Arrays.equals` / `Arrays.hashCode` |
| 勾选「缓存 hash 字段」 | 可变类上字段变化后缓存过期 | 只对不可变类缓存（`String` 就是这么做的，见 3.2） |
| 调用 `super.equals(o)` | 父类是 `Object` 时 `super.equals` 就是 `==`，让一切比较为 false | 父类没重写 equals 就别调 super |
| `hashCode` 用 `Objects.hash(...)` | 热点路径分配数组 | 一般可接受；热点手写多项式 |
| 对 `double` 用 `Double.doubleToLongBits(a) == Double.doubleToLongBits(b)` | 正确但啰嗦 | `Double.compare(a, b) == 0` 等价且更清晰 |

### 2.4 record：编译器替你写对的 equals/hashCode（JDK 16，JEP 395）

**结论**：`record` 是不可变数据载体（组件字段 `final`），编译器生成的 `equals`/`hashCode`/`toString` 遵守契约，且 `equals` 对 `float`/`double` 组件用 `Float.compare`/`Double.compare`——天然是正确的 HashMap key，而且 record 隐式 `final`，不存在 2.2 的继承问题。

**机制**：record 不在字节码里生成逐字段比较的方法体，而是生成一个 `invokedynamic` 调用，由 `java.lang.runtime.ObjectMethods#bootstrap` 在**首次调用时**用 `MethodHandle` 组合出实现，并以 `ConstantCallSite` 固定下来：

```java
// ObjectMethods#bootstrap（JDK 21，节选）
public static Object bootstrap(MethodHandles.Lookup lookup, String methodName, TypeDescriptor type,
                               Class<?> recordClass, String names, MethodHandle... getters) throws Throwable {
    ...
    List<MethodHandle> getterList = List.of(getters);
    MethodHandle handle = switch (methodName) {
        case "equals"   -> { ...; yield makeEquals(recordClass, getterList); }
        case "hashCode" -> { ...; yield makeHashCode(recordClass, getterList); }
        case "toString" -> { ...; yield makeToString(lookup, recordClass, getters, nameList); }
        default -> throw new IllegalArgumentException(methodName);
    };
    return methodType != null ? new ConstantCallSite(handle) : handle;
}
```

- `makeEquals`：`this == that` → true；`that instanceof R` 否则 false；再对每个组件用 `equalator`：引用类型 `Objects.equals`，基本类型 `==`，`float`/`double` 用 `compare(...) == 0`（源码：`eq(float a, float b) { return Float.compare(a, b) == 0; }`）。
- `makeHashCode`：从 0 起，对每个组件 `hashCombiner(x, y) = x * 31 + y`；组件 hash 用 `hasher`：引用类型 `Objects.hashCode`，基本类型用包装类静态 `hashCode`。所以 `record Point(int x, int y)` 的 hash = `31 * x + y`（起点 0），而 `Objects.hash(x, y)` 起点 1 = `31 * (31 + x) + y`——两者不同但都合法。

```java
import java.util.*;

public class RecordKeyDemo {
    record Point(int x, int y) {}
    record WithArray(int[] a) {}
    record D(double v) {}

    public static void main(String[] args) {
        Map<Point, String> map = new HashMap<>();
        map.put(new Point(1, 2), "p");
        System.out.println("map.get(new Point(1,2)) = " + map.get(new Point(1, 2)));
        System.out.println("Point(1,2).hashCode() = " + new Point(1, 2).hashCode()
                + "，Objects.hash(1,2) = " + Objects.hash(1, 2));

        Map<D, String> dm = new HashMap<>();
        dm.put(new D(Double.NaN), "nan");
        dm.put(new D(0.0), "pos0");
        System.out.println("dm.get(new D(NaN)) = " + dm.get(new D(Double.NaN)));
        System.out.println("dm.get(new D(-0.0)) = " + dm.get(new D(-0.0)) + "  (record 的 equals 区分 ±0.0)");

        WithArray w1 = new WithArray(new int[]{1}), w2 = new WithArray(new int[]{1});
        System.out.println("w1.equals(w2) = " + w1.equals(w2) + "  (数组组件按引用比较，不能当内容键)");
    }
}
```

```text
map.get(new Point(1,2)) = p
Point(1,2).hashCode() = 33，Objects.hash(1,2) = 994
dm.get(new D(NaN)) = nan
dm.get(new D(-0.0)) = null  (record 的 equals 区分 ±0.0)
w1.equals(w2) = false  (数组组件按引用比较，不能当内容键)
```

**边界**：
- **数组组件**：record 的 `equals` 对引用组件用 `Objects.equals`，数组没有重写 `equals` → 引用比较；hash 用 `Objects.hashCode` → identity hash。带数组组件的 record **不是**内容键，改用 `List.copyOf(...)`（`List#hashCode` 与 `equals` 都是内容的）或手写 `equals`。
- 组件若本身可变（`StringBuilder`、`ArrayList`），record 只是「引用不可变」，内容仍可变 → 回到 4.2 的可变 key 问题。
- 首次调用 `equals`/`hashCode` 要走 bootstrap（反射查 getter、组合 MethodHandle），是一次性开销；之后与手写方法接近（第 8 节）。

### 2.5 一句话：不可变 key 的规范

字段 `final` + 不暴露可变内部状态（集合字段用 `List.copyOf`、数组防御性拷贝）+ `equals`/`hashCode` 只基于身份字段。`String`、枚举、`record`（无数组/可变组件）天然满足；Lombok 的 `@Value`、`@EqualsAndHashCode` 与 IDE 生成都需要人工检查 2.3 的清单。

---

## 3. identity hash 与常用键类型的 hashCode 实现

### 3.1 Object#hashCode 与 Mark Word

**结论**：`Object#hashCode` 是 native 方法，返回 **identity hash**——与对象内容无关、与内存地址也无直接对应、同一对象生命周期内不变；`System.identityHashCode(x)` 无论 `x` 是否重写了 `hashCode` 都返回这个值。

| 事实 | 依据 |
| --- | --- |
| `Object#hashCode` 与 `System#identityHashCode` 都是 `@IntrinsicCandidate public native int` | JDK 21 `java.lang.Object` / `java.lang.System` 源码 |
| Javadoc 只承诺「尽可能让不同对象得到不同整数」 | `@implSpec` 原文：*As far as is reasonably practical, the `hashCode` method defined by class `Object` returns distinct integers for distinct objects.* |
| 值的生成与存放 | HotSpot 首次计算后写入对象头 Mark Word 的 `hash:31` 位（无锁态）并固化；对象处于锁定态时由 displaced header / ObjectMonitor 保存——布局与互斥细节见 [synchronized 与锁升级 §3.1~3.3](../concurrency/synchronized-and-lock-escalation.md) |
| 不是地址 | 对象会被 GC 搬迁，地址会变；identity hash 一旦生成不再变化 |
| 跨运行不一致 | Javadoc：*This integer need not remain consistent from one execution of an application to another* |

**版本边界（JEP 374）**：JDK 15 起偏向锁默认禁用并废弃（JEP 374，2020-09），JDK 18 移除实现（JDK-8256425）。在 JDK 8/11 上，对一个**已偏向**的对象首次计算 identity hash 会撤销偏向（可能触发 safepoint）；JDK 15+ 默认没有偏向锁，这条交互随之消失。它只影响 `System.identityHashCode` 与未重写的 `Object#hashCode`——重写过的 `hashCode()` 是普通方法调用，不碰 Mark Word。

**实践**：不要把 identity hash 持久化或跨进程比较；调试时用它来确认「两个对象是不是同一个实例」比打印 `toString` 可靠。

### 3.2 String：31 多项式与 hash 缓存

```java
// String#hashCode（JDK 21）
public int hashCode() {
    // The hash or hashIsZero fields are subject to a benign data race, ...
    int h = hash;
    if (h == 0 && !hashIsZero) {
        h = isLatin1() ? StringLatin1.hashCode(value)
                       : StringUTF16.hashCode(value);
        if (h == 0) {
            hashIsZero = true;
        } else {
            hash = h;
        }
    }
    return h;
}
```

JDK 8 的实现是逐 `char` 的 `for` 循环（`h = 31 * h + val[i]`），条件为 `h == 0 && value.length > 0`；JDK 21 改为按 Latin1 / UTF16 分派并增加 `hashIsZero` 标志，**计算结果完全相同**。

| 要点 | 说明 |
| --- | --- |
| 公式 | `s[0]*31^(n-1) + s[1]*31^(n-2) + … + s[n-1]`，即 `h = 31 * h + c` 迭代。JDK 21 的 Latin1 字符串走 `StringLatin1#hashCode` → `ArraysSupport#vectorizedHashCode`，循环体仍是 `result = 31 * result + (a[i] & 0xff)`，**结果与 JDK 8 完全相同**，只是实现向量化 |
| 为什么是 31 | 奇素数；`31 * h` 可被 JIT 优化为 `(h << 5) - h`；乘奇数让低位信息进入高位，减少「只有低位不同」的碰撞。这是经验性选择，不是安全设计 |
| 缓存 | `private int hash` 缓存，String 不可变所以安全。JDK 21 多了 `hashIsZero` 标志：hash 恰好为 0 的字符串不再每次重算；注释明说这是「benign data race」——无锁写缓存，靠「只写一个字段 + 幂等计算」保证正确性 |
| 跨 JVM 稳定 | Javadoc 写明公式，任何 JVM 结果相同——这正是 HashDoS 能「离线构造碰撞串」的前提（第 5 节） |
| 碰撞 | `"Aa".hashCode() == "BB".hashCode() == 2112`：`65*31+97 = 2112`，`66*31+98 = 2112` |

```text
"hello".hashCode() = 99162322, 手算 31 多项式 = 99162322
"Aa".hashCode() = 2112
"BB".hashCode() = 2112
```

### 3.3 包装类与 Enum：谁用内容、谁用 identity

| 类型 | hashCode 实现（JDK 21 源码） | equals | 备注 |
| --- | --- | --- | --- |
| `Integer` | `return value;`（`Integer#hashCode(int)`） | `obj instanceof Integer && value == ((Integer) obj).intValue()` | hash 就是数值本身 |
| `Long` | `(int)(value ^ (value >>> 32))` | 同理 | 高 32 位折叠进低 32 位；`Long.valueOf(1).hashCode()` 也是 1 |
| `Double` | `Long.hashCode(doubleToLongBits(value))` | `doubleToLongBits` 逐位比较 | NaN 有规范位模式；`0.0` 的 hash 是 0、`-0.0` 是 `-2147483648` |
| `Float` | `floatToIntBits(value)` | 同理 | |
| `Boolean` | `value ? 1231 : 1237` | 类型 + 值 | 两个历史沿用的奇素数 |
| `Enum` | **JDK 8~20**：`return super.hashCode();`；**JDK 21 起**：懒缓存字段——`int hc = hash; if (hc == 0) { hc = hash = System.identityHashCode(this); }` | `public final boolean equals(Object other) { return this == other; }` | **Enum 的 hashCode 就是 identity hash**；`equals`/`hashCode` 都是 `final`，不能重写；枚举常量每个类加载器唯一，identity 语义成立 |

> `Enum#hashCode` 的版本归属已对照 JDK 8/11/21/23 本机源码与 GitHub 上的 jdk17u / jdk20u 源码核实：17u、20u 仍是 `super.hashCode()`，21 起改为缓存。这是实现细节，不改语义。

```text
Enum.hashCode() == identityHashCode: true
Integer(1).hashCode() = 1, Long(1).hashCode() = 1, Boolean.TRUE = 1231, FALSE = 1237
Double(0.0).hashCode() = 0, Double(-0.0).hashCode() = -2147483648
Double.NaN.equals(Double.NaN) = true, Double.compare(NaN, NaN) = 0, (NaN == NaN) = false
```

**边界**：
- 枚举常量做 HashMap key 完全正确（`equals` 就是 `==`），但 `EnumMap` 用 `ordinal` 做数组下标，无哈希、无碰撞，性能与内存都更优——见 [Map 家族](map-family-and-navigation.md) 与 [Set 家族](set-family-and-dedup.md)。
- lambda / 匿名类实例没有重写 `hashCode`，是 identity hash；两个「代码相同」的 lambda 是不同实例、互不相等（非捕获 lambda 可能被 JVM 复用同一实例，不可依赖）。实测：同一实例 `get` 命中、新 lambda 实例 `get` 为 null。

### 3.4 数组：identity 的 equals/hashCode

**结论**：所有数组类型的 `equals`/`hashCode` 继承自 `Object`（identity），`new int[]{1,2}.equals(new int[]{1,2})` 为 false。按内容比较用 `Arrays.equals`，按内容哈希用 `Arrays.hashCode`；要当 key 用 `List.of(...)`/`List.copyOf(...)`——`AbstractList#hashCode` 定义为与 `Arrays.hashCode` 相同的 31 多项式。

**边界**：`Arrays.hashCode(Object[])` 对嵌套数组元素仍调用 `element.hashCode()` → identity；多维数组要用 `Arrays#deepHashCode`/`deepEquals`。

---

## 4. HashMap 如何消费契约

### 4.1 定位与比较：hash 扰动、== 快路径与 equals

```java
// HashMap#hash（JDK 21）
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}

// HashMap#putVal（JDK 21，节选）
if (p.hash == hash &&
    ((k = p.key) == key || (key != null && key.equals(k))))
    e = p;
```

```mermaid
flowchart LR
    K["key.hashCode()"] -->|"高 16 位异或进低 16 位（扰动）"| H["int hash"]
    H -->|"(n - 1) 与 hash 按位与"| B["定位到桶 tab[i]"]
    B -->|"桶空"| N["新建 Node（缓存 hash 字段）"]
    B -->|"桶非空"| C{"p.hash 等于 hash<br/>且 p.key 等于 key<br/>或 key.equals(p.key)"}
    C -->|"是"| E["命中：替换 value"]
    C -->|"否"| L["沿链表 / 红黑树继续比较"]
```

**结论**：HashMap 对契约的使用只有三步——① `hash(key)`：`hashCode()` 高 16 位异或进低 16 位（表长是 2 的幂，只有低位参与 `&`）；② `(n - 1) & hash` 定位桶；③ 桶内比较 `hash` 字段相等 **并且**（`==` 或 `equals`）。`getNode`（`get` 的实现）用完全相同的条件。

**机制**：`==` 是快路径——同一个引用直接命中，省掉 `equals` 调用；`p.hash == hash` 是先决条件，hash 不同直接跳过（所以 1.2 里只重写 `equals` 的键永远到不了 `equals`）。putVal / resize / 树化的完整走读见 [HashMap 源码深度](hashmap-source-deep-dive.md)，本文只强调契约视角：**HashMap 从不调用 key 的 `compareTo`，也不要求 key 实现 `Comparable`**；树化后若 key 不可比较，用 `tieBreakOrder`（先比类名，再比 identity hash，5.3）保证**一致的插入规则**（源码注释：*We don't require a total order, just a consistent insertion rule*；不保证全序，插入顺序由 next 链保持），查找仍是先 `hash` 再 `equals`。

**边界**：扰动函数只对「hashCode 不同但低位相同」的键有效；第 5 节构造的是 **hashCode 完全相同** 的键，扰动后依然相同——扰动防不了攻击，只能缓解劣质 hash 函数。

### 4.2 可变 key：幽灵条目

```java
import java.util.*;

public class MutableKeyDemo {
    public static void main(String[] args) {
        Map<List<String>, String> map = new HashMap<>();
        List<String> key = new ArrayList<>(List.of("a"));
        map.put(key, "value");
        System.out.println("put 后   get(key) = " + map.get(key) + ", key.hashCode() = " + key.hashCode());

        key.add("b");   // 同一个对象，hashCode 变了
        System.out.println("修改后   key.hashCode() = " + key.hashCode());
        System.out.println("修改后   get(key) = " + map.get(key));
        System.out.println("修改后   containsKey(key) = " + map.containsKey(key));
        System.out.println("修改后   remove(key) = " + map.remove(key));
        System.out.println("修改后   size = " + map.size() + "  <- 条目还占着位置");

        for (Map.Entry<List<String>, String> e : map.entrySet()) {
            System.out.println("遍历仍能看到: key=" + e.getKey() + ", value=" + e.getValue()
                    + ", entry 里重算的 hashCode=" + e.hashCode());
        }
        List<String> sameContent = new ArrayList<>(List.of("a", "b"));
        System.out.println("等值新 List get = " + map.get(sameContent));
    }
}
```

```text
put 后   get(key) = value, key.hashCode() = 128
修改后   key.hashCode() = 4066
修改后   get(key) = null
修改后   containsKey(key) = false
修改后   remove(key) = null
修改后   size = 1  <- 条目还占着位置
遍历仍能看到: key=[a, b], value=value, entry 里重算的 hashCode=111976083
等值新 List get = null
```

**机制**：`HashMap.Node` 在插入时把 `hash` 存为 final 字段，之后所有查找都用调用方**当下**算出的 `hash(key)` 定位桶。`ArrayList` 的 `hashCode` 是内容多项式（`AbstractList#hashCode`），`add` 之后 hash 从 128 变成 4066，定位到别的桶，连 `==` 快路径都碰不到——即使传的是同一个引用。`remove(key)` 同理返回 null，条目永远留在表里，value 被强引用、无法 GC——这就是所谓「HashMap 内存泄漏」的真实含义：**不是 HashMap 漏，是 key 变了**。

**边界**：遍历 `entrySet` 仍能看到它（遍历不看 hash）；`entry.hashCode()` 用 key **当下**的 hash，与 Node 里存的旧 hash 不同；只有 `clear()` 或丢弃整张表才能释放。

**实践**：key 用不可变对象——`String`、`record`、final 字段 + 防御性拷贝的值对象（2.5）；需要「可变内容」就把不可变的业务键（如 `String id`）当 key、可变对象当 value。

### 4.3 TreeMap / TreeSet 不看 hashCode，看 compareTo

**结论**：`TreeMap`/`TreeSet` 用 `compareTo`/`Comparator` 判等（`compare == 0` 即同一键），`hashCode` 完全不参与。`Comparable` 的 Javadoc 要求自然序与 `equals` **一致**：*consistent with equals if and only if `e1.compareTo(e2) == 0` has the same boolean value as `e1.equals(e2)`*。不一致的著名反例是 `BigDecimal`（JDK 21 实测）：

```text
BigDecimal 1.0 vs 1.00: equals=false, compareTo=0
TreeSet size=1, HashSet size=2
```

**边界**：`BigDecimal` 的 `equals`/`hashCode` 包含 scale（`1.0` 与 `1.00` 不等），`compareTo` 忽略 scale；于是同一组元素在 `TreeSet` 里是 1 个、`HashSet` 里是 2 个，`TreeMap` 里的「重复 put」会覆盖而 `HashMap` 会新增。范围视图、TimSort 契约与红黑树细节见 [TreeMap 红黑树与排序体系](treemap-and-comparison.md)。

### 4.4 key 选型决策表

| 需求 | 推荐 key 类型 | 理由 |
| --- | --- | --- |
| 通用文本键 | `String` | 不可变、hash 缓存、契约天然正确；注意 5.x 的碰撞可构造性 |
| 有限枚举集合 | `EnumMap` / `EnumSet`（而不是 HashMap<Enum>） | `ordinal` 直接索引，无哈希无碰撞，见 [Map 家族](map-family-and-navigation.md) |
| 复合值键（坐标系、业务键） | `record`（无数组/可变组件） | 2.4：契约正确、不可变、代码量最少 |
| 多字段且需自定义比较 | 手写不可变类 + 2.3 清单 | record 无法表达「部分字段参与 equals」的需求 |
| 需要按引用区分实例 | `IdentityHashMap` 或把 identity hash 自己写进键 | 第 6 节 |
| 需要键随对象回收 | `WeakHashMap`（或缓存框架的 weakKeys） | 第 7 节 |
| 对象有可变状态 | 抽出不可变业务键做 key，对象做 value | 4.2 |
| 数组内容做键 | `List.copyOf(array)` | 3.4 |
| lambda / 匿名类实例 | 不要当内容键 | 3.3 |
| ORM 实体 | 基于业务 id 的 `equals`，或直接用 id 做 key | 代理子类会干扰 `getClass()`/`instanceof` 判断 |

---

## 5. 哈希碰撞与碰撞攻击（HashDoS）

### 5.1 碰撞是必然的，String 的碰撞是可构造的

**结论**：`int` 只有 2³² 个值，键空间无限——碰撞必然（鸽巢原理）。HashMap 用链表/红黑树兜底，但**同桶元素个数**决定退化程度。`String#hashCode` 确定、可离线计算、且是 31 多项式——三者叠加让它可以被**批量构造碰撞**。

**机制**：31 多项式对「等长子串替换」封闭：若 `s1` 与 `s2` 同 hash，则 `prefix + s1 + postfix` 与 `prefix + s2 + postfix` 同 hash（Klink & Wälde 称为 equivalent substrings）。`"Aa"` 与 `"BB"` 同为 2112，于是 n 个位置独立二选一，得到 **2ⁿ 个两两同 hash、互不相同**的字符串，每个只有 2n 个字符。

```java
import java.util.*;

public class CollisionDemo {
    public static void main(String[] args) {
        System.out.println("\"Aa\".hashCode() = " + "Aa".hashCode());
        System.out.println("\"BB\".hashCode() = " + "BB".hashCode());

        int n = 16;                                   // 每个位置二选一：Aa / BB
        List<String> keys = new ArrayList<>(1 << n);
        for (int i = 0; i < (1 << n); i++) {
            StringBuilder sb = new StringBuilder(2 * n);
            for (int b = 0; b < n; b++) sb.append(((i >>> b) & 1) == 0 ? "Aa" : "BB");
            keys.add(sb.toString());
        }
        Set<Integer> distinctHash = new HashSet<>();
        for (String k : keys) distinctHash.add(k.hashCode());
        System.out.println("碰撞键数量 = " + keys.size() + "，不同 hashCode 个数 = " + distinctHash.size());

        List<String> random = new ArrayList<>(keys.size());
        for (int i = 0; i < keys.size(); i++) random.add(UUID.randomUUID().toString());

        System.out.println("插入 " + keys.size() + " 个碰撞键: " + timePut(keys) + " ms");
        System.out.println("插入 " + random.size() + " 个随机键: " + timePut(random) + " ms");
    }

    static long timePut(List<String> keys) {
        Map<String, Integer> map = new HashMap<>();
        long t = System.nanoTime();
        for (int i = 0; i < keys.size(); i++) map.put(keys.get(i), i);
        return (System.nanoTime() - t) / 1_000_000;
    }
}
```

```text
"Aa".hashCode() = 2112
"BB".hashCode() = 2112
碰撞键数量 = 65536，不同 hashCode 个数 = 1
插入 65536 个碰撞键: 62 ms
插入 65536 个随机键: 8 ms
```

（JDK 21.0.6，Apple Silicon 笔记本，单次运行，只看量级。）65536 个全部碰撞的键只慢了不到一个数量级——这是树化的功劳（5.3）；在 JDK 7 的纯链表 HashMap 上，同一组键需要约 n²/2 ≈ 21 亿次字符串比较。

### 5.2 HashDoS：2011 年的「一个请求打满 CPU」

**结论**：2011-12-28，Alexander Klink 与 Julian Wälde 在 28C3（第 28 届 Chaos Communication Congress，柏林）发表《Efficient Denial of Service Attacks on Web Application Platforms》：几乎所有主流 Web 平台用的哈希函数都能廉价构造多重碰撞，攻击者只需一个 POST 请求就能让服务器「use 99% of CPU for several minutes to hours for a single HTTP request」。

| 要点 | 内容 |
| --- | --- |
| 攻击面 | Web 框架普遍把 HTTP POST 的**参数名**解析进哈希表（PHP 的 `$_POST`、Java Servlet 的 `getParameterMap`、ASP.NET 的表单集合等）；攻击者构造几万个同 hash 的参数名塞进一个约 1 MB 的请求 |
| 后果 | 哈希表插入退化为 O(n²)：单请求耗尽数分钟到数小时 CPU；与应用代码无关，框架层直接中招 |
| 历史脉络 | Crosby & Wallach 在 2003 年 Usenix Security 论文《Denial of Service via Algorithmic Complexity Attacks》已提出该类攻击并修了 Perl；Klink & Wälde 把它推广到几乎所有平台 |
| Java 侧 | 幻灯片演示中 Tomcat 6 约 6 kbit/s 即可让一个 i7 核心持续忙碌（GSS 技术文章转述的 28C3 数据）；研究者披露 Oracle 当时认为 Java 本身无需修复、将在后续 GlassFish 更新中处理，Tomcat 则在容器层加入了参数数量上限 |
| 容器防线 | Tomcat 9 文档：`maxParameterCount` 默认 **10000**（`application/x-www-form-urlencoded` 与 `multipart/form-data` 都受限，超出部分忽略，配合 `FailedRequestFilter` 直接拒绝）；`maxPostSize` 默认 **2097152（2 MiB）** |
| Java 的特殊性 | `String#hashCode` 是规范定义、跨 JVM 稳定、不含随机种子——攻击者在自己的机器上算一次，对所有 JVM 通用 |

### 5.3 JDK 的两代应对：7u6 alternative hashing → 8 树化

**结论**：JDK 7u6（2012-08）为 String 键引入**随机种子的 alternative hashing**，默认关闭；JDK 8（2014-03）把它整个移除，改为**桶内树化**，把最坏情况从 O(n) 压到 O(log n)。

**第一代：JDK 7u6 的 `HashMap.Holder`**（已对照 GitHub openjdk/jdk7u 的 `HashMap.java` 核实）：

```java
// JDK 7u HashMap（节选，省略异常处理）
/**
 * The default threshold of map capacity above which alternative hashing is
 * used for String keys. ... This value may be overridden by defining the system
 * property {@code jdk.map.althashing.threshold}. A property value of {@code 1}
 * forces alternative hashing to be used at all times whereas {@code -1} value
 * ensures that alternative hashing is never used.
 */
static final int ALTERNATIVE_HASHING_THRESHOLD_DEFAULT = Integer.MAX_VALUE;

// 嵌套类 Holder 的静态块：读取系统属性 jdk.map.althashing.threshold，缺省取上面的常量；
// 值为 -1 时改为 Integer.MAX_VALUE（永不启用），否则必须为正整数，否则抛 Error

final int hash(Object k) {
    int h = hashSeed;
    if (0 != h && k instanceof String) {
        return sun.misc.Hashing.stringHash32((String) k);
    }
    h ^= k.hashCode();
    h ^= (h >>> 20) ^ (h >>> 12);
    return h ^ (h >>> 7) ^ (h >>> 4);
}
```

| 要素 | 说明 |
| --- | --- |
| 触发条件 | `initHashSeedAsNeeded(capacity)`：VM 启动完成且 `capacity >= Holder.ALTERNATIVE_HASHING_THRESHOLD` 时生成随机 `hashSeed`（`sun.misc.Hashing.randomHashSeed(this)`） |
| 默认值 | `ALTERNATIVE_HASHING_THRESHOLD_DEFAULT = Integer.MAX_VALUE`——**默认永不触发**。JDK 7u6 release notes 原文：*Alternative hashing is DISABLED by default ... To enable the alternative hash function, set the `jdk.map.althashing.threshold` system property to a different value. The recommended value is 512.* |
| 保护范围 | 只保护 `String` 键（`hashSeed != 0 && k instanceof String` → `Hashing.stringHash32`，带随机种子的 MurmurHash3），对 `Integer` 等键无效 |
| 覆盖的实现 | release notes：*an important change is made to hash based Map implementations*——HashMap / LinkedHashMap / ConcurrentHashMap 的 String 键走 `stringHash32`；Hashtable（7u 源码）只把随机 `hashSeed` 异或进 `hashCode()`；HashSet 委托 HashMap |
| 副作用 | 同一组键在不同 JVM 里 hash 不同、桶序不同，迭代顺序不再跨进程稳定 |

**第二代：JDK 8 的树化**（JDK 8/11/21 的 `HashMap.java` 均已无 `ALTERNATIVE_HASHING_THRESHOLD`、`Holder`、`hashSeed`）：

| 常量（JDK 21 `HashMap`） | 值 | 含义 |
| --- | --- | --- |
| `TREEIFY_THRESHOLD` | 8 | 桶内节点数达到 8 → 调用 `treeifyBin`（put 路径第 9 个、compute 路径第 8 个，binCount 口径见 [HashMap 源码深度 §4.3](hashmap-source-deep-dive.md)） |
| `MIN_TREEIFY_CAPACITY` | 64 | 表长不足 64 时 `treeifyBin` 只 `resize()`，不树化 |
| `UNTREEIFY_THRESHOLD` | 6 | resize 后节点数 ≤ 6 退回链表 |

```java
// HashMap.TreeNode#tieBreakOrder（JDK 21）：非 Comparable 键树化时的插入顺序
static int tieBreakOrder(Object a, Object b) {
    int d;
    if (a == null || b == null ||
        (d = a.getClass().getName().compareTo(b.getClass().getName())) == 0)
        d = (System.identityHashCode(a) <= System.identityHashCode(b) ? -1 : 1);
    return d;
}
```

树化的查找仍然先比 `hash` 再 `equals`；`Comparable` 键用 `compareTo` 在树里导航，非 `Comparable` 键用 `tieBreakOrder`（类名 → identity hash）保证一致的插入规则（非全序），查找时仍要遍历比较——这就是 5.1 实测「碰撞键 62 ms vs 随机键 8 ms」的来源：O(log n) 的比较次数，但每次比较都是字符串逐字符比较。

### 5.4 边界与防御清单

**树化只是缓解，不是根治**：

| 边界 | 说明 |
| --- | --- |
| 仍是退化 | 均匀 O(1) → 碰撞 O(log n)，差一个数量级以上；攻击者只是从「一台机器打满」变成「需要更多请求」 |
| 小表不树化 | 表长 < 64 时先扩容，攻击者在小表上仍能制造长链表（但表小意味着元素少，损害有限） |
| 不是所有哈希表都树化 | `Hashtable` 到 JDK 21 仍是纯链表（源码无 `TreeNode`/`treeify`）；`ConcurrentHashMap` 自 JDK 8 起与 HashMap 同样树化 |
| 覆盖面 | 树化对任意键类型生效（含劣质 `hashCode`，如恒返回常量 → 全部键挤进一个桶），但结果只是 O(log n)，且表会被撑到 n / 0.75 的容量却只有一个真正的桶；根本解法仍是让键的 hash 均匀 |
| 树化阈值不是安全参数 | `TREEIFY_THRESHOLD = 8` 来自泊松分布推导：源码注释给出装填因子 0.75 下桶长为 8 的期望概率 `0.00000006`（6×10⁻⁸）、超过 8「less than 1 in ten million」——它是为正常哈希分布设计的，不是为了对抗攻击 |

**工程防御**（按层次）：

| 层 | 措施 | 依据 |
| --- | --- | --- |
| 容器 | 限制参数个数：Tomcat `maxParameterCount`（默认 10000）+ `FailedRequestFilter`；限制请求体 `maxPostSize`（默认 2 MiB） | Tomcat 9 HTTP Connector 文档 |
| 网关 | WAF 识别大量参数名相同前缀 / 等长 / 同字符集的请求 | 5.1 的构造方式特征明显：等长、只含 `A`、`a`、`B`、`b` |
| 框架 | 不把用户输入直接当 key 批量 put；解析前校验参数白名单 | 缩小攻击面 |
| 代码 | 可枚举的键用 `EnumMap`；需要引用语义用 `IdentityHashMap`；不要用用户可控的原始字符串做大批量 put 的 key | 4.4、6.1 |
| 语言 | 其他语言采用随机化哈希（SipHash 由 Aumasson & Bernstein 于 2012 年提出；29C3 演讲《Hash-flooding DoS reloaded》由 Aumasson / Bernstein / Boßlet 合讲）；JDK 未随机化 `String#hashCode`，选择了树化路线 | 5.3 |

**追问：JDK 8 为什么移除 alternative hashing？** 期望答案：它只保护 String 键、默认关闭、随机种子让迭代顺序不再稳定，且需要所有基于哈希的实现同步维护一套「开关式」哈希；树化对**任意键类型**都生效、不依赖系统属性、与 `Comparable` 配合把最坏情况压到 O(log n)，是更通用的方案。代价是每个桶多了 `TreeNode` 的内存与维护复杂度（见 [HashMap 源码深度](hashmap-source-deep-dive.md)）。

---

## 6. IdentityHashMap：按 == 比较键的 Map

### 6.1 结论与最小示例

**结论**：`IdentityHashMap` 用 `System.identityHashCode` 定位、用 `==` 判等，完全不调用 `equals`/`hashCode`；两个「equals 相等」的对象在它里面是两个键。JDK 1.4 引入，Javadoc 开篇就声明它**有意违反 Map 契约**。

```java
import java.util.*;

public class IdentityHashMapDemo {
    public static void main(String[] args) {
        String a = new String("k"), b = new String("k");       // equals 相等，但不是同一个对象
        Map<String, String> hashMap = new HashMap<>();
        Map<String, String> idMap = new IdentityHashMap<>();
        hashMap.put(a, "A"); hashMap.put(b, "B");
        idMap.put(a, "A");   idMap.put(b, "B");
        System.out.println("HashMap.size()         = " + hashMap.size());
        System.out.println("IdentityHashMap.size() = " + idMap.size());
        System.out.println("idMap.get(new String(\"k\")) = " + idMap.get(new String("k")));
        System.out.println("idMap.get(a)                 = " + idMap.get(a));

        Set<String> identitySet = Collections.newSetFromMap(new IdentityHashMap<>());
        identitySet.add(a); identitySet.add(b);
        System.out.println("identity set size = " + identitySet.size());

        idMap.put(null, "NULL");
        System.out.println("idMap.get(null) = " + idMap.get(null) + ", size = " + idMap.size());
    }
}
```

```text
HashMap.size()         = 1
IdentityHashMap.size() = 2
idMap.get(new String("k")) = null
idMap.get(a)                 = A
identity set size = 2
idMap.get(null) = NULL, size = 3
```

`Collections.newSetFromMap` 要求传入的 map 为空（否则 `IllegalArgumentException`），这是 JDK 里得到「identity set」的标准写法。

### 6.2 机制：交替存 key/value 的 Object[] + 线性探测

**结论**：它不是「HashMap 换个比较方式」，而是一张**结构完全不同**的表：一个 `Object[]`，偶数下标放 key、奇数下标放 value，冲突用线性探测（开放寻址），删除后要重排同一段探测链。

```mermaid
flowchart LR
    H["hash(k)：h = System.identityHashCode(k)<br/>下标 = (2h − 256h) 与 (len − 1) 按位与<br/>结果必为偶数"] --> T
    subgraph T["Object[] table（长度 = 2 × capacity，capacity 为 2 的幂）"]
        direction LR
        s0["[0] key₁"] -->|"[1] 紧跟其 value"| s1["[2] key₂"]
        s1 -->|"[3] 紧跟其 value"| s2["[4] null"]
        s2 -->|"nextKeyIndex：i + 2，环形回到 0"| s3["[6] key₃"]
    end
```

| 要素 | 源码（JDK 21 `IdentityHashMap`） | 说明 |
| --- | --- | --- |
| 表结构 | `transient Object[] table;`，`init` 中 `table = new Object[2 * initCapacity]` | `@implNote`：*The array contains alternating keys and values, with keys at even indexes and values at odd indexes. (This arrangement has better locality for large tables than does using separate arrays.)* |
| 哈希 | `hash(x, len)`：`int h = System.identityHashCode(x); return ((h << 1) - (h << 8)) & (length - 1);` | 注释：*Multiply by -254 to use the hash LSB and to ensure index is even*——`-254 = 2 - 256`，乘 2 保证最低位为 0（偶数下标），高位扰进来 |
| 探测 | `nextKeyIndex(i, len)`：`(i + 2 < len) ? i + 2 : 0` | 每次跨一个「键值对」，环形 |
| 容量 | `MINIMUM_CAPACITY = 4`、`MAXIMUM_CAPACITY = 1 << 29`、`DEFAULT_CAPACITY = 32`（无参构造，对应期望最多 21 个元素） | `capacity(expectedMaxSize)`：`> MAX/3` 取 MAX；`<= 2*MIN/3` 取 MIN；否则 `Integer.highestOneBit(expected + (expected << 1))` |
| 装填因子 | 2/3：`put` 中 `int s = size + 1; if (s + (s << 1) > len && resize(len)) continue retryAfterResize;` | `s + (s << 1)` 即 `3 * s`；超过 `len` 就扩容并**重试**（label `retryAfterResize`） |
| null key | `NULL_KEY = new Object()` 哨兵：`maskNull` 存入、`unmaskNull` 读出 | 允许一个 null key |
| 删除 | `closeDeletion(d)`：*Adapted from Knuth Section 6.4 Algorithm R* | 删除留下的空槽会截断探测链，必须把同一段里「家槽在空槽之前」的元素前移 |
| 比较 | `get`：`if (item == k) return (V) tab[i + 1]; if (item == null) return null;` | 纯 `==` |

**机制拆解**：线性探测表的 `get` 只依赖「遇到 null 就停」——所以删除**不能**简单置 null（后面的元素会找不到），`closeDeletion` 把空槽之后、下一个 null 之前的元素逐个判断：若它的家槽 `r` 落在「空槽 d 之前且当前位置 i 之后」的环形区间里，就把它搬到 `d`，再把它的旧位置当作新的空槽继续。这是 Knuth Algorithm R 的直接实现，也是 IdentityHashMap 比 HashMap 删除逻辑更绕的原因。

**性能**：Javadoc `@implNote` 直言：*For many Java implementations and operation mixes, this class will yield better performance than `HashMap`, which uses chaining rather than linear-probing.* 原因是数组连续、缓存友好、没有 `Node` 对象头与 `next` 指针；代价是装填因子只能到 2/3、删除需要重排、且 `identityHashCode` 本身是 native 调用（JIT 可内联）。

### 6.3 边界：有意违反 Map 契约

Javadoc 原文：

> **This class is *not* a general-purpose `Map` implementation! While this class implements the `Map` interface, it intentionally violates `Map's` general contract, which mandates the use of the `equals` method when comparing objects. This class is designed for use only in the rare cases wherein reference-equality semantics are required.**

| 边界 | 说明 |
| --- | --- |
| 键的 `equals`/`hashCode` 被忽略 | 查找、替换、去重全按引用；两个内容相同的键各占一条；`putAll` 自普通 Map 复制时也不做任何合并 |
| 视图也是 identity 语义 | `keySet`/`values`/`entrySet` 的 `contains`/`remove` 都用 `==`；把它的 `keySet` 传给期待 `equals` 语义的代码会出错 |
| 自身的 `equals` | `IdentityHashMap#equals`：与另一个 `IdentityHashMap` 比较时用 `containsMapping`（`==`）；与普通 `Map` 比较时 `entrySet().equals(m.entrySet())`——条目的 `equals` 仍是引用比较 |
| 非线程安全 | 需要时 `Collections.synchronizedMap(new IdentityHashMap(...))`（Javadoc 示例） |
| fail-fast 迭代器 | 与 HashMap 一样基于 `modCount`，见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md) |

### 6.4 用途与选型

**JDK 内部的真实用法**（JDK 21 源码）：

| 位置 | 用法 | 为什么必须是 identity |
| --- | --- | --- |
| `Throwable#lockedPrintStackTrace` | `Set<Throwable> dejaVu = Collections.newSetFromMap(new IdentityHashMap<>());` | 注释：*Guard against malicious overrides of Throwable.equals by using a Set with identity equality semantics*——打印异常链时检测循环，不能信任用户重写的 `equals` |
| `java.lang.reflect.Proxy#validateProxyInterfaces` | `Map<Class<?>, Boolean> interfaceSet = new IdentityHashMap<>(interfaces.size());` | 接口列表去重，`Class` 对象本身就是 identity |
| `ApplicationShutdownHooks` | `private static IdentityHashMap<Thread, Thread> hooks;` | 关闭钩子按 `Thread` 实例去重 |
| `ObjectOutputStream` | **不是** IdentityHashMap：它有自己的内部类 `HandleTable`（`System.identityHashCode(obj) & 0x7FFFFFFF` 定位 `spine[]` 桶，`next[]` 链地址法，`objs[i] == obj` 判等） | 同样是引用语义，只是手写了更紧凑的表 |

**通用场景**：对象图遍历去重（序列化、深拷贝、图算法中的 visited 集）、需要「同一实例只处理一次」的场景、调试时判断两个对象是否同一实例。写法：`Set<T> visited = Collections.newSetFromMap(new IdentityHashMap<>());`。

| 维度 | IdentityHashMap | HashMap |
| --- | --- | --- |
| 键相等 | `==` | `equals`（先比 hash） |
| 哈希 | `System.identityHashCode` × -254 | `hashCode()` 高低异或 |
| 结构 | `Object[]` 交替 key/value，线性探测 | `Node[]` 链表 + 红黑树 |
| 装填因子 | 2/3 | 0.75 |
| 删除 | 需 `closeDeletion` 重排 | 链表/树直接摘除 |
| null key | 支持（`NULL_KEY` 哨兵） | 支持（hash 0，桶 0） |
| 契约 | 有意违反 Map 契约 | 遵守 |

**什么时候不该用**：业务语义需要「内容相同即同一键」时（几乎总是）；需要排序或范围查询时；键是 `String` 等值对象且希望两个相等的 `String` 命中同一条目时。

---

## 7. WeakHashMap：键被回收就自动消失的 Map

### 7.1 结论与最小示例

**结论**：`WeakHashMap` 的 key 被弱引用持有——当 key 在外部不再被强引用时，GC 可以回收它，对应条目在下一次访问表时被清除。它仍按 `equals`/`hashCode` 比较键，只是「键的生命周期」交给了 GC。

```java
import java.util.*;

public class WeakHashMapDemo {
    public static void main(String[] args) throws Exception {
        WeakHashMap<Object, String> map = new WeakHashMap<>();
        Object key = new Object();
        map.put(key, "meta");
        System.out.println("put 后 size = " + map.size());

        key = null;                 // 丢弃最后一个强引用
        gcAndSettle();
        System.out.println("GC 后 size = " + map.size() + ", entrySet().size() = " + map.entrySet().size());

        WeakHashMap<Object, List<Object>> leaky = new WeakHashMap<>();
        putLeakyEntry(leaky);       // value 内部强引用自己的 key
        gcAndSettle();
        System.out.println("value 回引 key 的表 GC 后 size = " + leaky.size() + "  <- 泄漏");
    }

    static void putLeakyEntry(WeakHashMap<Object, List<Object>> leaky) {
        Object k = new Object();
        List<Object> v = new ArrayList<>();
        v.add(k);                   // value -> key 的强引用
        leaky.put(k, v);
    }

    static void gcAndSettle() throws Exception {
        // System.gc() 只是「建议」，不保证立即回收；这里多试几次仅为示意
        for (int i = 0; i < 3; i++) {
            System.gc();
            Thread.sleep(50);
        }
    }
}
```

```text
put 后 size = 1
GC 后 size = 0, entrySet().size() = 0
value 回引 key 的表 GC 后 size = 1  <- 泄漏
```

（`System.gc()` 不保证立即回收，`-XX:+DisableExplicitGC` 下甚至无效；本示例只作示意，JDK 21.0.6 默认参数下稳定复现。）

### 7.2 机制：Entry extends WeakReference + ReferenceQueue

```java
// WeakHashMap.Entry（JDK 21）
private static class Entry<K,V> extends WeakReference<Object> implements Map.Entry<K,V> {
    V value;
    final int hash;
    Entry<K,V> next;

    Entry(Object key, V value, ReferenceQueue<Object> queue, int hash, Entry<K,V> next) {
        super(key, queue);          // referent = key，构造时就绑定队列
        this.value = value;
        ...
    }
}

private final ReferenceQueue<Object> queue = new ReferenceQueue<>();

// WeakHashMap#expungeStaleEntries（JDK 21；省略强制转换注解，内层 while 改写为等价的 for）
private void expungeStaleEntries() {
    for (Object x; (x = queue.poll()) != null; ) {
        synchronized (queue) {
            Entry<K,V> e = (Entry<K,V>) x;            // 被清空的 Entry 自己从队列里出来
            int i = indexFor(e.hash, table.length);
            Entry<K,V> prev = table[i];
            for (Entry<K,V> p = prev; p != null; prev = p, p = p.next) {
                if (p == e) {                           // 在桶链表里找到它并摘除
                    if (prev == e) table[i] = p.next; else prev.next = p.next;
                    // Must not null out e.next; stale entries may be in use by a HashIterator
                    e.value = null; // Help GC
                    size--;
                    break;
                }
            }
        }
    }
}
```

```mermaid
sequenceDiagram
    participant U as 调用方
    participant M as WeakHashMap
    participant E as Entry（WeakReference）
    participant Q as ReferenceQueue
    participant G as GC
    U->>M: put(key, value)
    M->>E: new Entry(key, value, queue, hash, next)
    U->>U: key = null（外部强引用消失）
    G->>E: 清空 referent
    G->>Q: 把 E 入队（Reference.enqueue）
    U->>M: get / size / put / 迭代…
    M->>M: getTable() → expungeStaleEntries()
    M->>Q: queue.poll() 拿到 E
    M->>M: 按 e.hash 找到桶，摘除 E，e.value 置 null，size 减一
    M-->>U: 干净的表
```

| 要素 | 说明（JDK 21 源码） |
| --- | --- |
| 谁是弱引用 | **只有 key**。`Entry extends WeakReference<Object>`，`super(key, queue)`；`value` 是 Entry 的普通强引用字段 |
| 清理触发点 | `expungeStaleEntries()` 被三处直接调用：`size()`、`getTable()`、`resize()`；而 `getTable()` 被 `get` / `containsKey` / `put` / `remove` / `containsValue` / `containsNullValue` / `resize` / 各视图迭代器调用——**几乎所有操作都会先清一遍** |
| 清理方式 | `queue.poll()` 轮询；被清空的 Entry 本身就是队列元素，所以不需要扫描整张表，O(已失效条目数) |
| 哈希 | `hash(k)` 仍是 JDK 7 的四位移位扰动：`h ^= (h >>> 20) ^ (h >>> 12); return h ^ (h >>> 7) ^ (h >>> 4);`（JDK 8/21 相同），没有改成 HashMap JDK 8 的 `h ^ (h >>> 16)` |
| 结构 | 与 JDK 7 HashMap 相同的「数组 + 链表」，无树化；装填因子 0.75 |
| null key | 支持：`NULL_KEY` 哨兵对象（`maskNull`/`unmaskNull`），哨兵永远强引用，永不过期 |
| 扩容回退 | `resize()` 把条目搬到新表后，若 `size < threshold / 2`（说明大量条目刚被清掉），再 `expungeStaleEntries()` 并搬回旧表——*avoids unbounded expansion of garbage-filled tables* |
| 工厂方法 | `WeakHashMap.newWeakHashMap(int numMappings)`，`@since 19`（JDK 19，与 `HashMap.newHashMap` 同批） |

### 7.3 边界：弱一致、泄漏与困惑

| 边界 | 说明 |
| --- | --- |
| `size` / `isEmpty` 弱一致 | Javadoc：*Because the garbage collector may discard keys at any time, a `WeakHashMap` may behave as though an unknown thread is silently removing entries.* `size` 只在非零时才 `expunge`；`isEmpty` 是快照 |
| **value 回引 key = 泄漏** | `Implementation note` 原文：*The value objects in a `WeakHashMap` are held by ordinary strong references. Thus care should be taken to ensure that value objects do not strongly refer to their own keys, either directly or indirectly, since that will prevent the keys from being discarded.* 7.1 的 `leaky` 表就是这个场景：`size` 永远是 1。间接回引同样致命（A 的 value 引用 B 的 key，B 的 value 引用 A 的 key） |
| 解法 | 官方建议：`m.put(key, new WeakReference(value))` 然后 `get` 时解包；或改用缓存框架（7.5） |
| 键的 `equals` 非 identity | Javadoc 说它 *is intended primarily for use with key objects whose `equals` methods test for object identity*；用 `String` 这类「可重建」的键时，一个被回收的 `"abc"` 和后来 `new String("abc")` 的 equals 相等却不是同一对象，自动清除会让人困惑——而且 **`String` 字面量被类常量池强引用，只要类没卸载就回收不掉** |
| 清理时机不确定 | 取决于 GC 何时运行、`ReferenceQueue` 何时被消费；两次 `get` 之间可能条目就消失（`get` 返回值后再 `get` 为 null） |
| 非线程安全 | `Collections.synchronizedMap` 包装；但「未知线程悄悄删条目」的语义不因同步而消失 |

### 7.4 与 ThreadLocalMap 的区别

| 维度 | `WeakHashMap` | `ThreadLocal.ThreadLocalMap` |
| --- | --- | --- |
| 角色 | 通用 Map，key 由用户决定 | `ThreadLocal` 的私有存储，key 固定是 `ThreadLocal` 实例 |
| 弱引用对象 | key（`Entry extends WeakReference<Object>`） | key（`Entry extends WeakReference<ThreadLocal<?>>`） |
| 过期检测 | **`ReferenceQueue`**，`expungeStaleEntries` 轮询队列 | **没有队列**，靠 `expungeStaleEntry` / `cleanSomeSlots` 在 `set`/`get`/`remove` 时启发式扫描 |
| 结构 | 数组 + 链表（JDK 7 风格） | 数组 + 线性探测（开放寻址） |
| 哈希 | `key.hashCode()` 四位移位扰动 | 构造时分配的 `threadLocalHashCode`（黄金分割常数 `0x61c88647` 累加） |
| 装填 | 0.75 | 2/3 触发 rehash，清完仍 ≥ 1/2 才扩容 |
| null key | 支持（`NULL_KEY` 哨兵） | 不支持（`ThreadLocal` 不能为 null） |
| 同步 | 无（需外部同步） | 无（线程封闭） |
| 泄漏模式 | value 回引 key | value 被线程强引用链持有 + 未 `remove` |

ThreadLocalMap 的探测、启发式清理与泄漏链见 [ThreadLocal 与上下文传递](../concurrency/threadlocal.md)；这里只强调一点：两者同名的方法 `expungeStaleEntry(s)` 解决同一类问题，但 WeakHashMap 有队列所以清理是**精确**的（只清已失效的），ThreadLocalMap 没有队列所以清理是**扫描**的。

### 7.5 用途与替代

**适用**：「按对象缓存元数据」且**不想延长对象生命周期**——例如给每个 `Class`/`Method`/节点对象挂附加信息，对象消失信息随之消失；规范化映射（canonicalizing map：存活期间复用等价实例）。

**替代与边界**：
- 需要容量上限、过期时间、命中率统计 → 用缓存框架（Caffeine 的 `weakKeys()`、Guava `CacheBuilder.weakKeys()`），它们同样用 identity 语义的弱键，但解决了 value 回引、并发与统计问题——本文不展开；
- 需要确定性地释放 → 显式 `remove()`，别把 GC 当资源管理器；
- key 是 `String` 字面量或被静态集合强引用 → 弱引用形同虚设；
- 需要并发 → `Collections.synchronizedMap` 或缓存框架，不要自己加锁后假设语义不变。

---

## 8. 哈希相关的性能细节

| 细节 | 事实 | 代价 / 建议 |
| --- | --- | --- |
| `String` hash 缓存 | `hash` 字段首次计算后复用（3.2） | 同一个 `String` 多次 `hashCode` 近乎免费；`new String(...)` 的副本会拷贝 `hash`（`String(String original)` 构造器复制 `hash`/`hashIsZero`） |
| `Objects.hash` | 可变参数 → 每次分配 `Object[]` + 装箱 | 可读性优先时用；热点 key（每秒百万次查找）手写多项式 |
| record 的 indy | 首次调用 `equals`/`hashCode` 触发 `ObjectMethods#bootstrap` | 一次性引导开销；之后是 `ConstantCallSite` 固定的 MethodHandle 链，与手写方法接近；JIT 可内联 |
| 枚举 key | `Enum#hashCode` 是 identity hash（JDK 21 起缓存到字段），经 HashMap 扰动后落桶 | 正确但浪费：`EnumMap` 用 `ordinal` 直接做数组下标，O(1) 无哈希、无碰撞，见 [Map 家族](map-family-and-navigation.md) |
| `Long` 展开 | `(int)(value ^ (value >>> 32))` | 高位折叠让 `1L` 与 `0x1_0000_0000L`（2³²）hash 都是 1（JDK 21 实测）；小 long 的 hash 就是本身，HashMap 靠扰动把高位混进桶下标 |
| identity hash 的代价 | 首次计算写 Mark Word；JDK 8/11 上对已偏向对象会撤销偏向（3.1） | 大量未重写 `hashCode` 的对象做 key 时，JDK 8/11 可能触发偏向撤销风暴；JDK 15+ 无此问题 |
| `WeakHashMap#hash` | 仍是 JDK 7 的四位移位扰动 | 比 JDK 8 的 `h ^ (h >>> 16)` 多三次移位，代价可忽略；但它从未树化，碰撞多了仍是 O(n) |

---

## 9. 排查：HashSet「重复」、get 不到、WeakHashMap「泄漏」

| 症状 | 可能根因 | 验证方法 |
| --- | --- | --- |
| `HashSet` 里出现「重复」元素 | ① 只重写了 `equals`（1.2）；② `hashCode` 没覆盖 `equals` 用到的全部字段；③ 继承体系里 `equals` 不对称（2.2） | 打印两个元素的 `hashCode()` 与 `System.identityHashCode()`；若 `hashCode` 不同、`equals` 为 true → 根因 ①；用 `new HashSet<>(List.of(a, b))` 与反序对照 → 根因 ③ |
| `HashMap.get` 对「相等的 key」返回 null | 同上；或 key 是可变对象且 put 后变了（4.2） | 在 put 前后各打一次 `key.hashCode()`；若变化 → 可变 key |
| `map.size()` 大于业务条目数，`remove` 删不掉 | 幽灵条目（4.2） | 遍历 `entrySet()` 找 `getKey()` 等于目标但 `map.containsKey(getKey())` 为 false 的条目 |
| `TreeSet` 与 `HashSet` 元素数不一致 | `compareTo` 与 `equals` 不一致（4.3） | 打印 `a.compareTo(b)` 与 `a.equals(b)` |
| `WeakHashMap` 「内存泄漏」 | value 回引 key（7.3） | Heap dump（MAT）查 `WeakHashMap$Entry` 的 value 到 GC Root 的强引用链；或临时把 value 换成 `WeakReference` 验证 |
| `WeakHashMap.size()` 不稳定 | 这是设计语义（7.3） | 不是 bug；若业务依赖精确 size，不该用它 |
| 碰撞导致 CPU 高 | 外部可控的 String 键批量 put（第 5 节） | 线程栈大量停在 `HashMap#putVal` / `TreeNode#find`；统计 key 的 `hashCode` 分布 |

**调试技巧**：

- **断点看 hash 与桶**：在 `HashMap#getNode` 断点，`hash` 局部变量即扰动后的值，`(tab.length - 1) & hash` 即桶下标；对比 `first.hash` 与 `hash` 是否相等，一步定位「hash 不同」还是「equals 为 false」。
- **打印 `hashCode` 与 identity hash**：`o.hashCode()` 与 `System.identityHashCode(o)` 不同说明类重写了 `hashCode`；若两者相等且类「应该」重写，说明重写没生效（例如子类未加 `@Override` 导致重载而非覆写）。
- **用 `IdentityHashMap` 做对照**：同一组对象放进 `IdentityHashMap` 与 `HashMap`，size 不同 → `equals`/`hashCode` 在起作用；相同 → 可能两者都是 identity 语义。
- **记录 put 时的 hash**：包装 key 或在 put 处打日志，后续查找失败时对比当下 hash，识别可变 key。
- **`@Override` 注解**：手写 `equals`/`hashCode` 必加，防止签名写错（如 `equals(Point p)`）变成重载。

---

## 10. 高频追问集

**Q1：为什么重写 equals 必须重写 hashCode？**
期望答案：契约要求 equals 相等的对象 hashCode 必须相等。HashMap/HashSet 先用 `hashCode` 定位桶、再比较 `equals`；只重写 `equals` 的两个相等对象拿到不同的 identity hash，大概率落在不同桶，`equals` 根本不会被调用——表现为 `HashSet` 出现「重复」、`HashMap.get` 返回 null。概率性复现（1/16 左右碰巧同桶），比确定性 bug 更隐蔽。

**Q2：hashCode 相等，equals 一定相等吗？**
期望答案：不一定，契约只要求「equals 相等 ⇒ hash 相等」，反向不成立。`Integer 1` 与 `Long 1` 的 hashCode 都是 1 但 `equals` 为 false，在 HashSet 里是两个元素。哈希表正是靠这一点用链表/树承接碰撞。

**Q3：String 的 hashCode 怎么算？为什么是 31？**
期望答案：`h = 31 * h + c` 的 31 多项式，结果缓存在 `hash` 字段（JDK 21 另有 `hashIsZero` 标志避免 0 值重算）。31 是奇素数，乘法可优化为 `(h << 5) - h`，让低位信息进入高位以减少低位差异的碰撞；这是经验性选择而非安全设计，且因为跨 JVM 确定，碰撞可离线构造（`"Aa"`/`"BB"` = 2112）。

**Q4：可变对象做 HashMap 的 key 会怎样？**
期望答案：put 后修改参与 `hashCode` 的字段，条目的旧 hash 存在 `Node.hash` 里，之后的 `get`/`containsKey`/`remove` 用新 hash 定位到别的桶，查不到也删不掉，value 被强引用无法回收——「内存泄漏」。修复是用不可变 key（String、record、不可变值对象）。

**Q5：IdentityHashMap 与 HashMap 的区别与用途？**
期望答案：IdentityHashMap 用 `System.identityHashCode` 定位、`==` 判等，完全不调用 `equals`/`hashCode`，Javadoc 明说有意违反 Map 契约；结构是 `Object[]` 交替存 key/value + 线性探测，装填因子 2/3，删除要 `closeDeletion` 重排。用途是对象图去重、按实例去重（JDK 里 `Throwable#printStackTrace` 的 dejaVu、`Proxy` 接口去重），`Collections.newSetFromMap(new IdentityHashMap<>())` 得到 identity set。

**Q6：WeakHashMap 什么时候用？和缓存框架的区别？**
期望答案：按对象缓存元数据且不想延长对象生命周期（key 弱引用、value 强引用、`ReferenceQueue` 驱动 `expungeStaleEntries`）。边界：value 回引 key 则永不回收；`size` 弱一致；String 字面量键回收不掉；清理时机不确定。缓存框架（Caffeine/Guava weakKeys）在此基础上提供容量、过期、并发与统计，生产环境优先。

**Q7：哈希碰撞攻击是什么？JDK 怎么应对的？**
期望答案：2011 年 28C3 Klink & Wälde：利用 String 等哈希函数可构造多重碰撞，一个含大量同 hash 参数名的 POST 请求让 Web 框架的哈希表退化到 O(n²)。JDK 7u6 引入默认关闭的 alternative hashing（`jdk.map.althashing.threshold`，随机种子只保护 String 键）；JDK 8 移除它，改为桶内树化（阈值 8、表长 ≥ 64），最坏 O(log n)。Tomcat 侧用 `maxParameterCount`（默认 10000）限制参数个数。树化是缓解不是根治，Hashtable 到 JDK 21 仍未树化。

**Q8：record 适合做 HashMap 的 key 吗？**
期望答案：适合，而且是首选：组件 `final`、编译器通过 `invokedynamic` + `ObjectMethods#bootstrap` 生成遵守契约的 `equals`/`hashCode`，`float`/`double` 组件用 `compare` 处理 NaN 与 ±0.0，record 隐式 `final` 没有继承对称性问题。例外：数组组件按引用比较（改用 `List.copyOf`），可变组件（如 `ArrayList`）仍是可变 key。

**Q9：Enum 的 hashCode 是什么？**
期望答案：identity hash。JDK 8~20 直接 `super.hashCode()`；JDK 21 起懒缓存到 `hash` 字段（为 0 时 `System.identityHashCode(this)`）。`Enum#equals` 是 `final` 的 `this == other`。枚举做 HashMap key 正确但不如 `EnumMap`（ordinal 直接索引）。

**Q10：`Objects.hash` 有什么坑？**
期望答案：可变参数每次分配 `Object[]` 并装箱，热点路径有分配开销；单参数时结果是 `31 * 1 + h(o)` 而不是 `o.hashCode()`（Javadoc 明确警告），单参数应用 `Objects.hashCode(o)`；数组参数按 `element.hashCode()` 即 identity 处理，嵌套数组需要 `Arrays.deepHashCode`。

**Q11：`System.identityHashCode` 与默认 `hashCode` 是地址吗？**
期望答案：不是地址（对象会被 GC 搬迁），是 HotSpot 首次计算后写入 Mark Word `hash:31` 位并固化的值；跨运行不一致，不可持久化。JDK 8/11 上对已偏向对象计算 identity hash 会撤销偏向；JDK 15 JEP 374 默认禁用偏向锁、JDK 18 移除后无此交互。重写过的 `hashCode()` 是普通方法调用，不碰 Mark Word。

**Q12：TreeMap 需要重写 hashCode 吗？**
期望答案：不需要。TreeMap/TreeSet 只用 `compareTo`/`Comparator`，`hashCode` 不参与；但 `Comparable` 契约要求 `compareTo == 0` 与 `equals` 一致，否则同一组元素在 `TreeSet` 与 `HashSet` 里数量不同（`BigDecimal("1.0")` 与 `"1.00"`：TreeSet 1 个、HashSet 2 个）。

**Q13：WeakHashMap 和 ThreadLocalMap 都用弱引用 key，有什么本质区别？**
期望答案：WeakHashMap 有 `ReferenceQueue`，`expungeStaleEntries` 精确清理已入队的 Entry，几乎所有操作前都先清；ThreadLocalMap 没有队列，靠 `set`/`get`/`remove` 时的启发式扫描（`expungeStaleEntry`/`cleanSomeSlots`），「表快满时才保证清掉」。结构上前者链表、后者线性探测；key 前者是任意对象、后者固定为 ThreadLocal 实例。

---

## 11. 参考资料

- JDK 21 API · `Object`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)>（`equals`/`hashCode` 契约原文）
- JDK 21 API · `IdentityHashMap`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/IdentityHashMap.html>
- JDK 21 API · `WeakHashMap`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/WeakHashMap.html>
- JDK 21 API · `java.lang.runtime.ObjectMethods`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/runtime/ObjectMethods.html>
- JDK 21 API · `Collections#newSetFromMap`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html#newSetFromMap(java.util.Map)>
- JDK 7u6 Release Notes · Alternative Hash Function：<https://www.oracle.com/java/technologies/javase/7u6-relnotes.html>
- OpenJDK jdk7u `HashMap.java`（`Holder` / `hashSeed`）：<https://github.com/openjdk/jdk7u/blob/master/jdk/src/share/classes/java/util/HashMap.java>
- JEP 395: Records（JDK 16）：<https://openjdk.org/jeps/395>
- JEP 374: Deprecate and Disable Biased Locking（JDK 15）：<https://openjdk.org/jeps/374>
- Klink & Wälde, *Efficient Denial of Service Attacks on Web Application Platforms*, 28C3, 2011-12-28：<https://fahrplan.events.ccc.de/congress/2011/Fahrplan/events/4680.en.html>；幻灯片：<https://fahrplan.events.ccc.de/congress/2011/Fahrplan/attachments/2007_28C3_Effective_DoS_on_web_application_platforms.pdf>
- Crosby & Wallach, *Denial of Service via Algorithmic Complexity Attacks*, Usenix Security 2003（背景）
- Tomcat 9 HTTP Connector 文档（`maxParameterCount` / `maxPostSize`）：<https://tomcat.apache.org/tomcat-9.0-doc/config/http.html>
- 本文源码锚点（JDK 21 除注明外）：`Object#equals` / `#hashCode`、`System#identityHashCode`、`String#hashCode`（JDK 8/21）、`StringLatin1#hashCode`、`ArraysSupport#vectorizedHashCode`、`Integer#hashCode` / `Long#hashCode` / `Double#hashCode` / `Double#compare` / `Float#hashCode` / `Boolean#hashCode`、`Enum#hashCode`（JDK 8/11/17u/20u/21）、`Objects#equals` / `#hashCode` / `#hash`、`Arrays#hashCode(Object[])` / `#equals(Object[],Object[])`、`AbstractList#hashCode`、`Record#equals` / `#hashCode`、`ObjectMethods#bootstrap` / `#makeEquals` / `#makeHashCode` / `#hashCombiner`、`HashMap#hash` / `#putVal` / `#getNode` / `#treeifyBin`、`HashMap.TreeNode#tieBreakOrder`、`HashMap.TREEIFY_THRESHOLD` / `UNTREEIFY_THRESHOLD` / `MIN_TREEIFY_CAPACITY`、JDK 7u `HashMap.Holder` / `#hash` / `#initHashSeedAsNeeded`、`IdentityHashMap#hash` / `#nextKeyIndex` / `#get` / `#put` / `#capacity` / `#closeDeletion` / `#equals`、`IdentityHashMap.MINIMUM_CAPACITY` / `MAXIMUM_CAPACITY` / `DEFAULT_CAPACITY` / `NULL_KEY`、`WeakHashMap.Entry`、`WeakHashMap#expungeStaleEntries` / `#getTable` / `#size` / `#hash` / `#resize` / `#newWeakHashMap`、`Throwable#lockedPrintStackTrace`、`Proxy#validateProxyInterfaces`、`ApplicationShutdownHooks`、`ObjectOutputStream.HandleTable`、`Hashtable`（无树化）、`Collections#newSetFromMap`、`java.sql.Timestamp#equals`、`java.util.Date#equals`
- 兄弟专题：[HashMap 源码深度](hashmap-source-deep-dive.md)（putVal / resize / 树化走读）、[Map 家族](map-family-and-navigation.md)（EnumMap 与 Map 选型）、[Set 家族与去重](set-family-and-dedup.md)（HashSet 底层、EnumSet）、[TreeMap 红黑树与排序体系](treemap-and-comparison.md)（compareTo 契约）、[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)、[集合框架全景](collection-framework-overview.md)；并发侧 [ThreadLocal 与上下文传递](../concurrency/threadlocal.md)、[synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)（Mark Word 与 identity hash）

---

## 附：一页速记

**契约**
1. equals 五条：自反、对称、传递、一致（不改信息）、`x.equals(null)` 为 false；默认实现是 `==`。
2. hashCode 三条：同对象一致（跨运行不要求）、equals 相等 ⇒ hash 相等、不等 ⇏ 不同 hash。
3. 只重写 equals：两个相等对象 identity hash 不同 → 不同桶 → `equals` 不被调用 → HashSet「重复」、get 为 null；约 1/16 概率碰巧同桶，所以概率性复现。
4. 工具：`Objects.equals/hashCode`（null 安全）、`Double.compare`（NaN、±0.0）、`Arrays.equals/hashCode`（数组）；`Objects.hash` 分配数组且单参数 ≠ `hashCode`。

**键设计**
5. 继承 + instanceof equals 必破坏对称；HashSet 结果取决于插入顺序（新 key 的 equals 被调用）。解法：final 类或组合。JDK 反例：`Timestamp` vs `Date`。
6. record（JDK 16，JEP 395）：indy → `ObjectMethods#bootstrap` 首次生成并 `ConstantCallSite` 固定；hash 用 `x*31+y` 从 0 起；float/double 用 compare；数组组件是引用比较。
7. 不可变 key：String / enum / record / 不可变值对象；可变 key、数组、lambda 不要当 key。

**identity 与实现**
8. `Object#hashCode` = identity hash，HotSpot 存 Mark Word `hash:31`，不是地址、跨运行不一致；JDK 15 JEP 374 后无偏向锁交互。
9. String hash = 31 多项式，缓存于 `hash`（JDK 21 另有 `hashIsZero`），跨 JVM 确定 → `"Aa"`/`"BB"` = 2112 可构造 2ⁿ 碰撞。
10. Integer = value，Long = 高低异或折叠，Double = 位折叠（0.0 → 0，-0.0 → -2147483648），Boolean = 1231/1237，**Enum = identity hash**（JDK 21 起缓存）。

**HashMap 与碰撞**
11. HashMap：`h ^ (h >>> 16)` → `(n-1)&hash` → `p.hash == hash && (== || equals)`；Node 缓存旧 hash，可变 key 变成幽灵条目（查不到、删不掉）。
12. HashDoS 2011（Klink & Wälde，28C3）：POST 参数名碰撞 → O(n²)。JDK 7u6 alternative hashing（默认关闭、只保护 String）→ JDK 8 移除改树化（阈值 8、表长 ≥ 64，最坏 O(log n)）；Hashtable 到 JDK 21 未树化。Tomcat `maxParameterCount` 默认 10000。

**特殊 Map**
13. IdentityHashMap：`Object[]` 交替 key/value、线性探测、hash ×(-254) 保偶数、装填 2/3、删除 `closeDeletion`（Knuth R）、有意违反 Map 契约；用途：对象图去重（Throwable/Proxy）、identity set。
14. WeakHashMap：`Entry extends WeakReference<Object>` + `ReferenceQueue`，`expungeStaleEntries` 在 `size`/`getTable`（几乎所有操作前）/`resize` 调用；value 强引用 → 回引 key 即泄漏；size 弱一致；未树化、仍是 JDK 7 式扰动。
15. ThreadLocalMap 对比：无队列、启发式扫描、线性探测；WeakHashMap 有队列、精确清理、链表。

**一句话**
> 哈希表只问两个问题——「你的 hash 是多少」「你和谁相等」；键设计就是让这两个问题的答案**稳定、一致、且不可被外部预测着放大**。
