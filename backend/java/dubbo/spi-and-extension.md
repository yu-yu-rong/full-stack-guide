# Dubbo SPI 与扩展点机制：从 ExtensionLoader 到 Adaptive、Activate 与 Wrapper

> 一句话概括：Dubbo 的「一切皆可替换」不是口号，而是 `ExtensionLoader` 用一张 `key=value` 文件、两层实例缓存和一次字节码生成撑起来的——
> `@SPI` 定义「可替换什么」，`@Adaptive` 决定「运行时按 URL 选谁」，`@Activate` 决定「谁自动进场、以什么顺序」，Wrapper 决定「谁偷偷套在最外面」。

预计阅读时间：大约 80 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x** 为基线（写作时最新 3.3.7），源码逐行核对基于本地 **3.2.6** 源码树（携程分支）；3.3 分支已单独核对 `ExtensionLoader` 的字段与 `createExtension` 主体，差异随文标注。2.7 的行为只在有本质变化时说明，未核验处会写明。架构分层、URL 模型与调用链见 [架构与核心模型](architecture-and-core-model.md)，本文不复述。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、3.1~3.2、8.1 | SPI 文件写在哪、`@SPI`/`@Adaptive` 各管什么、怎么加一个 Filter |
| 中级（1~3 年） | 全部，重点 2.3、4、5.1、6.2、7.1 | 缓存结构、加载时序、IOC 规则、Wrapper 顺序、生成代码长什么样 |
| 高级（3 年+） | 4.3~4.4、5.3~5.4、6.3、7.3、9 | 并发与双检、Scope 隔离、Wrapper 与 Filter 的层次差、缓存不可热加载 |
| 选型/架构 | 1.2、7.4、9、10 | 为什么不用 JDK SPI/Spring Bean、扩展点版本兼容、插件化边界 |

目录：1 问题起点 · 2 目录约定 · 3 三个注解 · 4 ExtensionLoader 内部结构 · 5 扩展点 IOC · 6 Wrapper · 7 Adaptive · 8 自定义扩展 · 9 边界与代价 · 10 高频追问 · 11 参考资料

---

## 1. 问题起点：JDK SPI 的四个缺陷

### 1.1 先跑一个 ServiceLoader

**结论**：JDK 的 SPI 只解决「实现由 jar 提供、调用方不写死类名」，把「选择、装配、排序」全留给了调用方。约定只有一个：文件名是接口全限定名，内容是实现类全限定名，一行一个。

```text
src/main/resources/META-INF/services/com.example.PayChannel
------------------------------------------------------------
com.example.AlipayChannel
com.example.WechatChannel
```

```java
public interface PayChannel { String name(); }
public class AlipayChannel implements PayChannel {
    public AlipayChannel() { System.out.println("AlipayChannel init"); }
    public String name() { return "alipay"; }
}   // WechatChannel 结构相同，构造器同样打印 "WechatChannel init"

for (PayChannel c : ServiceLoader.load(PayChannel.class)) System.out.println(c.name());
// 输出：AlipayChannel init → WechatChannel init → alipay → wechat
```

两行 `init` 说明了一切：**你只想要一个，它给你造了两个**。

### 1.2 四个缺陷与 Dubbo 的补丁

| # | 缺陷 | 具体表现 | Dubbo 的补丁 | 位置 |
| --- | --- | --- | --- | --- |
| 1 | **全量实例化** | 遍历 `ServiceLoader` 会把列出的实现全部 `new` 出来；构造器有副作用、依赖第三方库时直接放大成启动故障 | `key=value` 按名索引，`getExtension("random")` 只创建这一个 | 4.2 |
| 2 | **无命名** | 文件只有类名，选择只能靠「类型判断 + 遍历顺序」，同一接口两个实现无法用字符串指定 | 每行 `name=class`，名字成为配置值（`loadbalance=random`） | 2.2 |
| 3 | **无法按需/延迟** | 没有「按名字拿一个」的 API | 类扫描一次缓存，**实例**按名懒创建并缓存 | 4.2 |
| 4 | **无 IOC、无顺序** | 实现拿不到其他组件；没有分组、没有 `order`，链式扩展无法排序 | `injectExtension` + `@Activate(group, order)` | 5.1、3.3 |

**边界（别把 JDK SPI 说得一无是处）**：JDK 9+ 的 `ServiceLoader.stream()` 可以先看 `provider.type()` 再 `get()`，**不实例化也能筛类型**：

```java
ServiceLoader.load(PayChannel.class).stream()
    .filter(p -> p.type() == AlipayChannel.class).findFirst().orElseThrow().get();
```

这解决了缺陷 1 的一半，但仍无命名、无默认实现、无注入、无顺序。

### 1.3 Dubbo 要的是「运行时可选择」

**结论**：RPC 框架有一个 JDK SPI 天然满足不了的需求——**同一条调用链上，不同服务、不同方法要用不同实现**。

```text
同一个 JVM 里：
  OrderService → loadbalance=leastactive（写多读少，规避慢节点）
  UserService  → loadbalance=consistenthash（有状态缓存，要粘住）
  PayService   → serialization=protobuf（对接 Triple）
```

这些值来自 URL（注解/XML/配置中心/注册中心），**只有运行期才知道**，JDK SPI 的「一接口一组实现」表达不了这种参数化多态。Dubbo 因此补了命名（2.2）、两层实例缓存（4.1）、setter 注入（5.1）、`@Activate` 排序（3.3），再用 `@Adaptive` 把「选谁」推迟到调用时（第 7 章）。

---

## 2. 目录约定：三个 `META-INF` 目录

### 2.1 三个目录，三种来源

**结论**：描述文件路径是 `目录 + 接口全限定名`，目录由 `LoadingStrategy` 决定，内置三个：

| 目录 | LoadingStrategy | `getPriority()` | `overridden()` | 用途 |
| --- | --- | --- | --- | --- |
| `META-INF/dubbo/internal/` | `DubboInternalLoadingStrategy` | `MAX_PRIORITY` | `false` | **框架内置**实现，随 dubbo jar 发布 |
| `META-INF/dubbo/` | `DubboLoadingStrategy` | `NORMAL_PRIORITY` | `true` | **用户/第三方**扩展 |
| `META-INF/services/` | `ServicesLoadingStrategy` | `MIN_PRIORITY` | `true` | 兼容 JDK SPI 写法 |

有个容易读错的常量：`Prioritized.MAX_PRIORITY = Integer.MIN_VALUE`、`MIN_PRIORITY = Integer.MAX_VALUE`（**数值小的优先级高**）。`loadLoadingStrategies()` 用 `sorted()` 升序，所以加载顺序是 **internal → dubbo → services**；后两者 `overridden=true`，同名扩展会被**后者覆盖前者**。`loadExtensionClasses` 还会把 `org.apache` 换成 `com.alibaba` 再扫一遍，兼容 2.6 时代的旧包名（3.2.6 核对）。

**边界**：`META-INF/services/` 优先级最高（最后加载 + 可覆盖）。若老 jar 在该目录写了 `key=value`，JDK 侧当类名解析失败、Dubbo 侧却能读——同一文件两套语义，是混用时的经典坑。

### 2.2 文件格式：`key=value`，一行一个

```text
# META-INF/dubbo/org.apache.dubbo.rpc.Filter
# 注释用 #
costLog=com.example.dubbo.filter.CostFilter
cache,validation=com.example.dubbo.filter.ComboFilter
```

| 规则 | 说明 | 源码位置 |
| --- | --- | --- |
| `#` 之后是注释 | 整行读取后截断注释再 `trim`，空行丢弃 | `#getResourceContent` |
| `=` 左边是扩展名 | 逗号分隔可注册多个名字，每个都能取到同一个类 | `loadClass` → `NAME_SEPARATOR.split` |
| `=` 右边是类全限定名 | 也允许只写类名（无 `=`），名字由类名推导 | `#loadResource` |
| 名字不写时自动推导 | `@Extension` 优先；否则去掉接口简单名再全小写 | `#findAnnotationName` |

推导规则解释「为什么 `RandomLoadBalance` 不写名字也叫 `random`」：`getSimpleName()` 去掉接口简单名后缀再 `toLowerCase()`。**实践**：自定义扩展一律**显式写 key**，否则换个命名风格推导结果会很怪。

### 2.3 覆盖、冲突与「同名不同类」

**结论**：Dubbo 对同名扩展默认**不宽容**——同名不同类会记进 `unacceptableExceptions`，并在**第一次 `getExtension(name)` 时**抛出带 possible causes 的异常，而不是启动时失败。

```java
// ExtensionLoader#saveInExtensionClass（3.2.6）
Class<?> c = extensionClasses.get(name);
if (c == null || overridden) {
    extensionClasses.put(name, clazz);
} else if (c != clazz) {
    unacceptableExceptions.add(name);
    throw new IllegalStateException("Duplicate extension " + type.getName()
            + " name " + name + " on " + c.getName() + " and " + clazz.getName());
}
```

三个细节：

1. **同类同名不报错**（`c != clazz` 才报），所以同一个 jar 被打包两次不会炸；
2. 异常被 `loadResource` 的逐行 `catch (Throwable)` 捕获并存进 `exceptions`，**加载继续**——错误因此发生在首次使用而非启动；
3. `createExtension` 开头判断 `unacceptableExceptions.contains(name)`，命中就 `findException(name)`，把所有前缀匹配的失败行列成 possible causes。

**边界/代价**：启动更快，但问题推到第一个请求；灰度链路的扩展可能上线几小时后才爆。**排查**：日志搜 `Duplicate extension`（`logger.error` 必打），比等异常栈快。

---

## 3. 三个核心注解：@SPI、@Adaptive、@Activate

### 3.1 @SPI：标记「这是一个扩展点」

```java
public @interface SPI {
    String value() default "";                                  // 默认扩展名
    ExtensionScope scope() default ExtensionScope.APPLICATION;  // 3.x 新增
}
```

真实声明（3.2.6 核对）：

| 扩展点 | 声明 | 默认名 | Scope |
| --- | --- | --- | --- |
| `Protocol` | `@SPI(value = "dubbo", scope = FRAMEWORK)` | `dubbo` | FRAMEWORK |
| `Cluster` | `@SPI(Cluster.DEFAULT)`（`"failover"`） | `failover` | APPLICATION |
| `LoadBalance` | `@SPI(RandomLoadBalance.NAME)` | `random` | APPLICATION |
| `Filter` | `@SPI(scope = MODULE)` | 无 | MODULE |
| `Compiler` | `@SPI(value = "javassist", scope = FRAMEWORK)` | `javassist` | FRAMEWORK |
| `ExtensionInjector` | `@SPI(scope = SELF)` | 无 | SELF |

**机制**：默认名在 `cacheDefaultExtensionName` 读进 `cachedDefaultName`，且**只允许一个**——`@SPI("a,b")` 直接抛 `More than 1 default extension name`。

**边界/代价**：

- 没有默认名的扩展点（`Filter`、`Serialization`），`getDefaultExtension()` 返回 `null`，调用方必须显式给名字，否则 NPE 会在很远的地方出现；
- `@SPI` 是**接口**上的注解。给实现类加 `@SPI` 完全无效，是新手最常见的无效操作；
- Scope 不是装饰：`FRAMEWORK` 的实例全进程一份（`Protocol`），`MODULE` 的按模块各一份（`Filter`）。需要 `ModuleModel` 却声明成 `APPLICATION`，注入时拿不到（5.4）。

### 3.2 @Adaptive：类级与方法级是两回事

**结论**：`@Adaptive` 只有两种用法，语义完全不同：

| 位置 | 语义 | 实例化 | 一个接口能有几个 |
| --- | --- | --- | --- |
| **类上** | 「这个类就是自适应实现」 | 直接 `new`，不生成代码 | **最多一个**，多了抛 `More than 1 adaptive class found` |
| **方法上** | 「这个方法按 URL 分派」 | 生成 `接口名$Adaptive` 类 | 任意多个 |

以 `Protocol` 为例：`export(Invoker)` 与 `refer(Class, URL)` 标 `@Adaptive`，`destroy()` 不标。方法级 `@Adaptive` 有三条硬约束（`AdaptiveClassCodeGenerator`）：

1. **必须能从参数拿到 URL**：有 `URL` 类型参数，或某参数有 public 无参、返回 `URL` 的 getter（优先 `getUrl()`）。都没有，**生成期**抛 `not found url parameter or url attribute`。
2. `value()` 为空时用接口名推导 key：`camelToSplitName(type.getSimpleName(), ".")`，`Protocol` → `"protocol"`。所以 `LoadBalance` 显式写了 `@Adaptive("loadbalance")`——不写会变成 `load.balance`，URL 里永远没有这个 key。
3. 参数含 `Invocation` 时走**方法级** `url.getMethodParameter(methodName, key, default)`；否则走接口级 `url.getParameter(key, default)`。

**边界/代价**：没有 `@Adaptive` 的方法在生成类里是 `throw new UnsupportedOperationException("The method ... is not adaptive method!")`——**不是编译错误，是运行期错误**。给 SPI 接口加方法忘了标注，编译、启动都过，调用时才炸。

### 3.3 @Activate：自动进场与排序

**结论**：`@Activate` 解决「**一组**实现里哪些自动生效、以什么顺序生效」，与 `@Adaptive` 互补：Adaptive 选**一个**，Activate 选**一批**。

| 属性 | 含义 | 为空时（源码） |
| --- | --- | --- |
| `group()` | 分组匹配，约定 `provider` / `consumer` | `isMatchGroup` 返回 `true`，**任何 group 都激活** |
| `value()` | URL 参数 key，支持 `key:value` 精确匹配 | `isActive` 返回 `true`，**无条件激活** |
| `order()` | 升序，**小的在前**（链的外层） | `0` |
| `onClass()` | 所列类全部存在才加载该扩展 | 不限制 |
| `before()` / `after()` | 2.7.0 起 `@Deprecated`，仍被读取 | 空 |

`value()` 是「**任意一个 key 命中即激活**」，`key:value` 要求值相等；先查 `url.getParameter(key)`，为空再查 `url.getAnyMethodParameter(key)`（`#isActive`）。`onClass` 是「依赖探测」：所列类都在 ClassLoader 里，该扩展才参与加载（`#loadClassIfActive`）——依赖未引入时自动跳过。

**常见误用**：

| 写法 | 实际效果 | 正确做法 |
| --- | --- | --- |
| `@Activate` 无属性 | 所有 group、所有 URL 都激活 | 至少标 `group`，否则消费者侧也跑提供者逻辑 |
| `@Activate(group = "PROVIDER")` | 匹配不上（值是 `"provider"`） | 用 `CommonConstants.PROVIDER` |
| 以为 `order` 越大越先执行 | 反了：**小值在外层、先执行** | `ContextFilter` 用 `Integer.MIN_VALUE` 即为此 |
| 想用 `@Activate` 按开关关掉单个 Filter | Activate 只看 URL 参数 key | 用 `filter=-costLog`（8.3） |

---

## 4. ExtensionLoader 内部结构

### 4.1 缓存清单：每个字段回答什么

| 字段 | 类型 | 缓存什么 | 回答什么 |
| --- | --- | --- | --- |
| `cachedClasses` | `Holder<Map<String, Class<?>>>` | 名字 → 实现类 | 这个扩展点有哪些实现？ |
| `cachedNames` | `ConcurrentMap<Class, String>` | 类 → 主名字 | 这个类是哪个扩展？ |
| `cachedInstances` | `ConcurrentMap<String, Holder<Object>>` | 按 `name` 存**包装后**实例，按 `name+"_origin"` 存**裸实例** | 这个扩展的可用实例 / 原始实例？ |
| `extensionInstances` | `ConcurrentMap<Class, Object>` | 类 → **原始**实例 | 包装链的底是谁？ |
| `cachedAdaptiveClass` / `cachedAdaptiveInstance` | `volatile Class` / `Holder` | 类级 `@Adaptive` 的类 / 所在 Loader 内的单例 | 那个「总入口」是谁？ |
| `cachedWrapperClasses` | `Set<Class<?>>` | 所有 Wrapper 类 | 要套几层壳？ |
| `cachedActivates` + `cachedActivateGroups` + `cachedActivateValues` | 三个 `Map` | 注解、group 集合、`key[:value]` 数组 | 谁能自动进场？ |
| `exceptions` / `unacceptableExceptions` | `Map` / `Set` | 失败行、坏名字 | 为什么这个扩展不能用？ |

两个容易答错的点：

- **`cachedInstances` 有两个 key 空间**：`name` 是包装后的实例，`name + "_origin"` 是裸实例；`extensionInstances` 再按**类**存一份裸实例（`putIfAbsent`，既是包装链的底，也是并发去重的关口）。`getExtension(name, false)` 走 `_origin` 这一路，是排障时「看真实实现类」的后门。
- **`cachedActivates` 在 3.2.6 已拆成三个 map**。2.7 只有一个，每次 `getActivateExtension` 都重读注解、拆 `group()`/`value()` 字符串；3.x 预解析一次 group 集合与 `key:value` 数组。

### 4.2 入口 API

| API | 加载类 | 创建实例 | 用途 |
| --- | --- | --- | --- |
| `getExtensionClasses()`（private） | 是，首次全量扫描 | 否 | 内部用；`getSupportedExtensions()` 暴露名字集合 |
| `getExtension(name)` | 是 | 是，懒创建并缓存（含 Wrapper） | 按名取一个，最常用 |
| `getExtension(name, false)` | 是 | 是，**不套 Wrapper** | 排障、要原始实现 |
| `getDefaultExtension()` | 是 | 是 | `@SPI` 默认名；无默认名返回 `null` |
| `getAdaptiveExtension()` | 是 | 是，**该 ExtensionLoader（即该 Scope）内单例** | 「按 URL 选实现」的入口 |
| `getActivateExtension(url, key, group)` | 是 | 是，按 URL 过滤并排序 | 建 Filter 链 |

`getExtensionLoader(Class)` 在 3.x 已 `@Deprecated`，实现委托 `ApplicationModel.defaultModel().getDefaultModule().getExtensionLoader(type)`。**这是 2.7 → 3.x 最本质的一处变化**：2.7 的 `ExtensionLoader` 是「一个接口一个进程级单例」，静态 map 存在类里；3.x 把它挂到 `ExtensionDirector` 上，一个 Scope 一套 Loader。代码还能编译，但**语义已从「全局」变成「默认应用」**——多应用/多模块下继续用静态入口会拿到错的实例。

### 4.3 加载时序

```mermaid
flowchart TD
    A["getExtension(name)"] --> B{"cachedInstances 命中?"}
    B -->|是| Z["返回实例"]
    B -->|否| C["synchronized(holder) 双检"]
    C --> D["createExtension(name, wrap)"]
    D --> E["getExtensionClasses()"]
    E --> F{"cachedClasses 已加载?"}
    F -->|是| G["名 → 类 的 Map"]
    F -->|否| H["synchronized(cachedClasses) 双检"]
    H --> I["loadExtensionClasses()"]
    I --> J["cacheDefaultExtensionName()<br/>读 @SPI.value"]
    I --> K["按 LoadingStrategy 顺序<br/>internal → dubbo → services"]
    K --> L["loadDirectoryInternal()<br/>按 Scope 的 ClassLoader 找资源"]
    L --> M["loadResource()<br/>逐行解析 key=value"]
    M --> N{"类上有 @Adaptive?"}
    N -->|是| P["cachedAdaptiveClass"]
    N -->|否| Q{"isWrapperClass?<br/>单参构造器"}
    Q -->|是| R["cachedWrapperClasses"]
    Q -->|否| S["cachedNames + cachedActivates<br/>extensionClasses[name]=clazz"]
    P --> T["cachedClasses.set(map)"]
    R --> T
    S --> T
    T --> G
    G --> U["进入实例化"]
```

### 4.4 实例化时序、Wrapper 套壳与并发

```java
// ExtensionLoader#createExtension（3.2.6，保留结构）
private T createExtension(String name, boolean wrap) {
    Class<?> clazz = getExtensionClasses().get(name);
    if (clazz == null || unacceptableExceptions.contains(name)) {
        throw findException(name);                        // 带 possible causes
    }
    T instance = (T) extensionInstances.get(clazz);
    if (instance == null) {
        extensionInstances.putIfAbsent(clazz, createExtensionInstance(clazz));
        instance = (T) extensionInstances.get(clazz);      // 重新 get，保证单实例
        instance = postProcessBeforeInitialization(instance, name);
        injectExtension(instance);                         // ⑤ 扩展点 IOC
        instance = postProcessAfterInitialization(instance, name);
    }
    if (wrap) {                                           // ⑥ Wrapper 套壳（详见 6.2）
        // wrappers = cachedWrapperClasses 升序排序后反转
        for (Class<?> w : wrappers) {
            instance = injectExtension((T) w.getConstructor(type).newInstance(instance));
        }
    }
    initExtension(instance);                              // ⑦ Lifecycle.initialize()
    return instance;
}
```

**并发模型**：所有缓存都遵循「先无锁读 → 对缓存对象加锁 → 锁内再读一次」。`cachedInstances` 的锁粒度是 `Holder`（单个名字），`cachedClasses` 的锁是它自己的 `Holder`；3.3 新增了 `ReentrantLock loadExtensionClassesLock` 字段（已核对，用途未逐行追踪）。

**为什么不 `computeIfAbsent`**：`createExtension` 可能递归触发同一 Loader（A 注入 B），`ConcurrentHashMap#computeIfAbsent` 在同 key 递归时会死锁或抛 `IllegalStateException`；`Holder` 的粒度是单个名字，递归到别的名字不会自锁。

**边界**：裸实例是 `putIfAbsent` 后**重新 get**，保证一个类只有一个裸实例。构造器若有副作用（连注册中心、起线程），并发首取时被丢弃的那个实例**构造器已经执行过**。这就是 Dubbo 要求「构造器无副作用、初始化放 `Lifecycle#initialize`」的原因。

---

## 5. 扩展点 IOC

### 5.1 injectExtension：只认 public setter

```java
// ExtensionLoader#injectExtension（3.2.6，简化）
private T injectExtension(T instance) {
    if (injector == null) return instance;                 // ExtensionInjector 自身不注入
    for (Method method : instance.getClass().getMethods()) {
        if (!isSetter(method)) continue;                   // public + setXxx + 1 参数
        if (method.isAnnotationPresent(DisableInject.class)) continue;
        Class<?> pt = method.getParameterTypes()[0];
        if (ReflectUtils.isPrimitives(pt)) continue;       // String/int/... 跳过
        try {
            String property = getSetterProperty(method);   // setProtocol → "protocol"
            Object object = injector.getInstance(pt, property);
            if (object != null) method.invoke(instance, object);
        } catch (Exception e) {
            logger.error(COMMON_ERROR_LOAD_EXTENSION, "", "",
                "Failed to inject via method " + method.getName() + " ...", e);
        }
    }
    return instance;
}
```

| 行为 | 后果 |
| --- | --- |
| 注入失败**只记日志不抛** | 扩展照样创建，字段为 `null`，NPE 在首次调用爆发——比启动失败难查得多 |
| 只认 setter | 扩展里写 `@Autowired private Xxx xxx;` 不会生效 |
| 参数是基本类型就跳过 | 想注入 `int timeout` 只能自己从 `URL` 取 |
| `@DisableInject` 可关单个 setter | setter 是业务语义（`setName(String)`）时用它 |

### 5.2 注入从哪来：ExtensionInjector 的三种实现

**结论**：`injectExtension` 不知道资源从哪来，委托给 `ExtensionInjector`；这个扩展点本身是**类级 `@Adaptive`**——`AdaptiveExtensionInjector` 依次问所有实现，第一个非 `null` 的胜出。

| 实现 | 扩展名 | 取到什么 | 适用 |
| --- | --- | --- | --- |
| `ScopeBeanExtensionInjector` | `scopeBean` | 从 `ScopeBeanFactory` 按 `name` + `type` 取 | 3.x 内部注册的 Scope 级 Bean |
| `SpiExtensionInjector` | `spi` | **忽略 name**，返回该接口的 `getAdaptiveExtension()` | 注入另一个 SPI 扩展点 |
| `SpringExtensionInjector` | `spring` | 从 Spring 容器按 bean 名（= setter 属性名）取 | Spring 集成 |

`SpiExtensionInjector` 的逻辑只有三步：不是接口或没 `@SPI` → 返回 `null` 交给下一个；Loader 没有已注册扩展 → 返回 `null`；否则 `loader.getAdaptiveExtension()`。**这就解释了一个高频现象**：自定义 Filter 里写

```java
public void setLoadBalance(LoadBalance loadBalance) { this.loadBalance = loadBalance; }
```

注入进来的**不是** `RandomLoadBalance`，而是 `LoadBalance$Adaptive`。每次 `select(invokers, url, invocation)` 才按 URL 的 `loadbalance`（方法级优先）选真实例。推论有二：你不需要为不同服务注入不同实现；你**不能**对字段做 `instanceof RandomLoadBalance` 判断。

`SpringExtensionInjector` 相反，**跳过 SPI 类型**，只按 bean 名找 Spring Bean：`if (type.isInterface() && type.isAnnotationPresent(SPI.class)) return null;` 再 `getOptionalBean(context, name, type)`。

### 5.3 与 Spring 注入的区别

| 维度 | Dubbo `injectExtension` | Spring `@Autowired` |
| --- | --- | --- |
| 触发 | 扩展实例创建时，一次 | Bean 初始化时，一次 |
| 匹配 | 参数是 SPI → 该扩展点的 **Adaptive**；否则按 **setter 属性名** 找 Bean | 默认 byType，多候选取 `@Qualifier`/`@Primary`/`@Priority`/名字 |
| 注入点 | 仅 public setter | 构造器/字段/setter |
| 缺失依赖 | **静默**（error 日志 + null） | 默认抛 `NoSuchBeanDefinitionException` |
| 循环依赖 | 天然断开：注入的是 Adaptive，不持有真实例 | 需三级缓存或 `@Lazy` |
| 基本类型 | 不能 | 能（`@Value`） |

**「循环依赖天然断开」**：A、B 互 `setXxx`，注入的都是各自的 `Xxx$Adaptive`，真实例等首次 `getExtension(name)` 才创建，因此没有 Spring 那种构造期环；代价是真实例推迟创建，首个请求承担类加载与反射开销。

### 5.4 3.x 的隔离：ExtensionDirector + ScopeModel

`ExtensionDirector#getExtensionLoader` 的骨架是「本地 map → 若 `SELF` 则自建 → 回退父 Director → Scope 匹配才创建」，`ExtensionLoader` 构造函数里拿到的 `injector`、`scopeModel` 都来自这个 Director。

| 概念 | 作用 | 出问题的表现 |
| --- | --- | --- |
| 父子链 | 子 Scope 找不到回退父；`FRAMEWORK` 级扩展在根节点只有一份 | 「改了一个模块的配置，另一个模块也变了」 |
| `ExtensionScope.SELF` | 完全私有，不查父也不被查 | `ExtensionInjector` 用 SELF，避免被业务覆盖 |
| `isScopeMatched` | `@SPI.scope` 与当前 Director 不一致不创建 | `getExtensionLoader` 返回 `null` → 后续 NPE |
| `destroy()` | 遍历 Loader 销毁，清两层实例缓存 | 不销毁 → 线程池/连接在模块卸载后泄漏 |

**边界/代价**：

- 一个实现**创建几次**由 Scope 决定，不由代码决定。`Protocol` 是 `FRAMEWORK`，一个 JVM 只有一个 `DubboProtocol` 实例，端口监听进程级共享——这解释了「同一 JVM 起两个应用会抢端口」。
- Scope 声明错了，症状往往是「注入为 null」而不是报错：`injector` 拿不到时 `injectExtension` 直接返回原对象——**静默不注入**。

---

## 6. Wrapper：不需要注解的装饰器链

### 6.1 识别规则：一个单参构造器就够了

```java
// ExtensionLoader#isWrapperClass（3.2.6）
protected boolean isWrapperClass(Class<?> clazz) {
    for (Constructor<?> c : clazz.getConstructors()) {
        if (c.getParameterTypes().length == 1
                && c.getParameterTypes()[0] == type) return true;   // 注意是 ==
    }
    return false;
}
```

**边界（最容易踩的隐式行为）**：

- 你写了一个普通 `Protocol` 实现，顺手加了 `public MyProtocol(Protocol delegate)`，它**从名字表里消失了**——`loadClass` 先判 `@Adaptive`，再判 `isWrapperClass`，命中就进 `cachedWrapperClasses`，**不会**进 `extensionClasses`，`getExtension("my")` 报 `No such extension`。
- 反过来，Wrapper **不需要**在 SPI 文件里写名字，写了也被忽略。
- `@Wrapper` 注解是可选的，只在需要 `matches` / `mismatches` / `order` 时加：`@Wrapper(matches = {"dubbo", "tri"}, mismatches = {"injvm"})`。

### 6.2 包装顺序：排序后反转，小 order 在最外层

**结论**：顺序是「按 `WrapperComparator` 升序 → `reverse` → 依次 `new Wrapper(instance)`」，最后套上的在最外层，所以**`order` 小的在最外层**，与 Filter 链直觉一致。

`WrapperComparator` 的 order 来源有历史包袱：**先读 `@Activate.order`，再读 `@Wrapper.order`**。所以内置 Protocol Wrapper 都用 `@Activate(order = ...)`：

| Wrapper | 注解 | order | 作用 |
| --- | --- | --- | --- |
| `InvokerCountWrapper` | `@Activate(order = Integer.MIN_VALUE + 1000)` | 最小 | 最外层，按 URL 统计 Invoker 数量 |
| `ProtocolSerializationWrapper` | `@Activate`（默认） | 0 | 序列化检查/白名单 |
| `ProtocolFilterWrapper` | `@Activate(order = 100)` | 100 | `export`/`refer` 时织入 Filter 链 |
| `ProtocolSecurityWrapper` / `ProtocolListenerWrapper` / `QosProtocolWrapper` | `@Activate(order = 200)` | 200 | 鉴权 / Listener / 首个 export 启 QOS |

同 order 的三个（200）相对顺序**不保证**：`WrapperComparator` 相等时返回 `-1`（`return n1 > n2 ? 1 : -1;`，永不返回 0，避免在 `Set`/`TreeMap` 里被合并），结果取决于输入顺序与 TimSort 稳定性。

### 6.3 嵌套结果与 Filter 链同构

```mermaid
flowchart LR
    A["调用方"] --> B["InvokerCountWrapper<br/>MIN+1000 最外"]
    B --> C["ProtocolSerializationWrapper<br/>0"]
    C --> D["ProtocolFilterWrapper<br/>100"]
    D --> E["Security / Listener / Qos<br/>200（相对顺序不保证）"]
    E --> F["DubboProtocol / TripleProtocol<br/>真实实现"]
```

`ProtocolFilterWrapper` 之所以能织入 Filter，靠它持有 `Protocol` 并改写 `export`/`refer` 的参数：`refer` 时 `builder.buildInvokerChain(protocol.refer(type, url), REFERENCE_FILTER_KEY, CONSUMER)`，`export` 时对 `SERVICE_FILTER_KEY` + `PROVIDER` 做同样的事（注册中心协议直接透传，不织 Filter）。而 `DefaultFilterChainBuilder#buildInvokerChain` 与 Wrapper 同构——**倒序套**，所以 `getActivateExtension` 返回的升序列表里第一个（order 最小）在最外层。

### 6.4 Wrapper 与 Filter 的区别（面试高频）

| 维度 | Wrapper | Filter |
| --- | --- | --- |
| 作用对象 | **扩展实例本身**（`Protocol`、`Registry`……） | **一次调用尝试**（`Invocation`） |
| 织入时机 | 扩展创建时，一次性 | 每条 Invoker 链建立时（`export`/`refer`） |
| 能否改变扩展行为 | 能，可改写 `export`/`refer` 的入参与返回值 | 只能包裹 `invoke` |
| 是否需要 key | 不需要（SPI 文件里可无名） | 需要（`@Activate` 或显式 `filter=`） |
| 能否被禁用 | **不能**（除非不引那个 jar） | 能（`filter=-xxx`） |

一句话：**Wrapper 给扩展点本身套壳，Filter 给每一次调用套壳**。`ProtocolFilterWrapper` 是交点：自己是 Wrapper，职责是装 Filter 链。

**位置关系常被说错**：Consumer Filter 由 `ProtocolFilterWrapper#refer` 织入，**在 Cluster 内、单个 provider Invoker 之外**——每次重试都重新进入同一条链，只看到「单次尝试」；要「含重试的总调用」得写 `ClusterFilter`（3.0+）或在代理/Cluster 外层埋点。

---

## 7. Adaptive：运行期按 URL 选实现的字节码

### 7.1 生成代码长什么样

**结论**：方法级 `@Adaptive` 在**第一次 `getAdaptiveExtension()`** 时由 `AdaptiveClassCodeGenerator` 拼出 Java 源码，再交给 `Compiler`（默认 javassist）编译。生成类形态高度固定：取 URL → 取扩展名 → 拿 Scope 的 Loader → `getExtension` → 委派。

以 `Protocol` 为例，生成结果**等价于**（按模板还原）：

```java
public class Protocol$Adaptive implements org.apache.dubbo.rpc.Protocol {

    public org.apache.dubbo.rpc.Exporter export(org.apache.dubbo.rpc.Invoker arg0) {
        if (arg0 == null) throw new IllegalArgumentException("...argument == null");
        org.apache.dubbo.common.URL url = arg0.getUrl();
        String extName = (url.getProtocol() == null ? "dubbo" : url.getProtocol());   // ← 关键
        if (extName == null) throw new IllegalStateException(
                "Failed to get extension (org.apache.dubbo.rpc.Protocol) name from url ("
                + url.toString() + ") use keys([protocol])");
        ScopeModel scopeModel = ScopeModelUtil.getOrDefault(
                url.getScopeModel(), org.apache.dubbo.rpc.Protocol.class);
        org.apache.dubbo.rpc.Protocol extension = (org.apache.dubbo.rpc.Protocol)
                scopeModel.getExtensionLoader(org.apache.dubbo.rpc.Protocol.class).getExtension(extName);
        return extension.export(arg0);                       // 委派
    }

    public void destroy() {
        throw new UnsupportedOperationException("The method public abstract void "
                + "org.apache.dubbo.rpc.Protocol.destroy() ... is not adaptive method!");
    }
}
```

三处值得逐字看：

1. **`url.getProtocol()` 特判**。当 key 恰好是 `"protocol"`（`PROTOCOL_KEY`）时，生成器不读 query，改读 scheme：
   `getNameCode = "( url.getProtocol() == null ? \"" + defaultExtName + "\" : url.getProtocol() )"`。
   这就是「`dubbo://` 选 `DubboProtocol`、`tri://` 选 `TripleProtocol`」的全部魔法——**协议名就是 URL 的 scheme**。
2. **`ScopeModelUtil.getOrDefault(url.getScopeModel(), ...)`**：3.x 从 URL 反查 Scope 再取 Loader；2.7 生成的是静态 `ExtensionLoader.getExtensionLoader(...)`（2.7 形态未在本地源码核对）。这一行是 3.x 多应用隔离在**最热调用路径**上的落点。
3. **没有 `@Adaptive` 的方法直接抛 `UnsupportedOperationException`**，且在**调用时**抛。

### 7.2 方法级参数的例子

`LoadBalance` 的 `@Adaptive("loadbalance")` + 含 `Invocation` 参数，生成的是方法级取值：

```java
public org.apache.dubbo.rpc.Invoker select(java.util.List arg0,
        org.apache.dubbo.common.URL arg1, org.apache.dubbo.rpc.Invocation arg2) {
    org.apache.dubbo.common.URL url = arg1;
    String methodName = arg2.getMethodName();
    String extName = url.getMethodParameter(methodName, "loadbalance", "random");   // ← 方法级优先
    // ... 取 extension，委派 select(arg0, arg1, arg2)
}
```

`getMethodParameter` 先查 `方法名.loadbalance`，回退接口级，再回退 `random`（详见 [架构与核心模型](architecture-and-core-model.md) 3.3）。**「@Adaptive 为什么能按方法选实现」的答案就是这一行**——它把 key 拼成了 `getMethodParameter(methodName, key, default)`。

### 7.3 三个真实的 Adaptive 实现

| 类型 | 例子 | 形态 | 为什么 |
| --- | --- | --- | --- |
| **生成的** | `Protocol$Adaptive`、`Cluster$Adaptive`、`LoadBalance$Adaptive` | 运行期字节码 | 接口方法多，每个都按 URL 分派，手写不现实 |
| **类级手写** | `AdaptiveCompiler` | `@Adaptive` 在类上，直接 `new` | 分派逻辑是「读静态开关 + 默认名」，不是读 URL 一个 key |
| **类级手写** | `AdaptiveExtensionInjector` | 同上 | 要「所有 injector 依次试」，不是单选 |

`AdaptiveCompiler#compile` 只有五行：`DEFAULT_COMPILER` 非空就 `getExtension(name)`，否则 `getDefaultExtension()`（`@SPI("javassist")`），再委派。

**一个重要修正**：大量资料写「`AdaptiveExtensionFactory` 是类级 `@Adaptive` 的典型」，但把删除版本记成 3.0。GitHub 核对结论：**3.0.0 仍存在**（`@Adaptive public class AdaptiveExtensionFactory implements ExtensionFactory`），**3.1.0 起删除**（该文件已 404），3.3 不存在；此后 `ExtensionFactory` 被标 `@Deprecated` 并改为继承 `ExtensionInjector`，自适应实现换成 `AdaptiveExtensionInjector`。面试时按「3.0 仍在、3.1 删除」表述，比笼统说「3.x 已删除」准确。

### 7.4 为什么 Dubbo 大量使用 Adaptive

| 方案 | 形态 | 问题 |
| --- | --- | --- |
| 调用方 `if ("dubbo".equals(scheme))` | 每个调用点判断 | 新增协议要改所有调用点；调用点拿不到 URL |
| 工厂 + 启动期配置 | 启动时决定 | 一个服务一个实现，方法级配置表达不了 |
| **Adaptive + URL** | 调用时读 URL 决定 | 每次一次参数解析 + Map 查找（有缓存），栈里多一层 `$Adaptive` |

**代价清单**：

- **每次调用一次 URL 参数解析**：`getMethodParameter` 走方法参数表 + 回退，仍是 map 查询（ns 级，相对 RTT 可忽略）；
- **生成类不可读**：栈里出现 `Protocol$Adaptive.export`，IDE 跳不到源码；打开 `AdaptiveClassCodeGenerator` 的 DEBUG 日志可看生成源码（`logger.debug(code.toString())`），这是最实用的排障开关；
- **生成失败在运行期**：找不到 URL、没有 `@Adaptive` 方法，都是首次 `getAdaptiveExtension()` 才抛；
- **native image**：`createAdaptiveExtensionClass` 检测 `NativeUtils.isNative()` 时直接 `loadClass(type.getName() + "$Adaptive")`，要求构建期已生成。

---

## 8. 自定义扩展示例

### 8.1 自定义 Filter：六步，含生效验证

**目标**：消费端与提供端都打印「接口.方法 + 耗时」。**能力边界先说清**：普通 `Filter` 绑定单个 provider Invoker、在 Cluster 内，**每次重试都会重新进入**，所以只能统计**单次尝试**；要「含重试的总耗时」需实现 3.0+ 的 `ClusterFilter`（选址之前执行），或在代理/Cluster 外层埋点。order 取负值只决定它在这条链的最外层；「每次尝试都看到」是因为它挂在 provider Invoker 链上。

**第 1 步：实现接口**。`Filter` 带 `@SPI(scope = MODULE)`，实现类不需要 Dubbo 注解，只需 `@Activate` 决定是否自动进场。

```java
package com.example.dubbo.filter;

@Activate(group = {CommonConstants.PROVIDER, CommonConstants.CONSUMER}, order = -5000)
public class CostFilter implements Filter, Filter.Listener {

    private static final Logger log = LoggerFactory.getLogger(CostFilter.class);

    @Override
    public Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException {
        long start = System.nanoTime();
        Result result = invoker.invoke(invocation);           // 必须交给下一个节点
        if (result.hasException()) {                          // 同步异常这里就能看到
            log.warn("[cost] " + key(invoker, invocation) + " failed in "
                    + (System.nanoTime() - start) / 1_000_000 + "ms");
        }
        return result;
    }

    @Override
    public void onResponse(Result appResponse, Invoker<?> invoker, Invocation invocation) {
        log.info("[cost] " + key(invoker, invocation));        // 异步真正完成时才走到这里
    }

    @Override
    public void onError(Throwable t, Invoker<?> invoker, Invocation invocation) {
        log.warn("[cost] " + key(invoker, invocation) + " error: " + t.getMessage());
    }

    private String key(Invoker<?> invoker, Invocation invocation) {
        return invoker.getInterface().getSimpleName() + "." + invocation.getMethodName();
    }
}
```

**为什么同时实现 `Filter.Listener`**：3.x 调用是异步的，`invoke` 返回的可能是 `AsyncRpcResult`，**方法返回不等于调用结束**。只写 `invoke` 的计时在异步下只覆盖「发起」，会把 200ms 记成 0.1ms——这是最常见的错误。`onResponse`/`onError` 由 `CallbackRegistrationInvoker` 注册，真正完成时回调。

**第 2 步：写 SPI 文件**（业务代码用 `META-INF/dubbo/`，不要用 `internal`）：

```text
# src/main/resources/META-INF/dubbo/org.apache.dubbo.rpc.Filter
costLog=com.example.dubbo.filter.CostFilter
```

**第 3 步：确保 jar 在 classpath**，且在服务 expose/refer 之前已加载。

**第 4 步：不启动服务就验证**：

```java
var loader = ApplicationModel.defaultModel().getDefaultModule()
        .getExtensionLoader(Filter.class);                  // 3.x：别用已废弃的静态入口
System.out.println(loader.getSupportedExtensions());         // 应含 costLog

URL url = URL.valueOf("dubbo://127.0.0.1:20880/com.example.OrderService?side=consumer");
loader.getActivateExtension(url, REFERENCE_FILTER_KEY, CONSUMER)
      .forEach(f -> System.out.println(f.getClass().getName()));    // 断言出现 CostFilter
```

`getSupportedExtensions()` 证明「文件被读到」，`getActivateExtension` 证明「group/order 生效」。**建议固化成一个单元测试**，比启动服务看日志快得多。

**第 5 步：运行期确认**。看 `[cost]` 日志；或开 QOS（`telnet 127.0.0.1 22222`）用 `ls` 看 URL 上合并后的 `filter` 值。

**第 6 步：控制范围**。不改 `@Activate`，用显式列表：`@DubboReference(filter = "costLog")`（与自动激活取并集）、`@DubboReference(filter = "-costLog")`（禁用，`-` 是 `REMOVE_VALUE_PREFIX`）。

### 8.2 自定义 LoadBalance：继承 AbstractLoadBalance

**为什么不直接实现接口**：`AbstractLoadBalance#select` 是模板方法，已处理空列表、单实例、选中校验；只需实现 `doSelect`。

```java
public class GrayFirstLoadBalance extends AbstractLoadBalance {
    public static final String NAME = "grayfirst";

    @Override
    protected <T> Invoker<T> doSelect(List<Invoker<T>> invokers, URL url, Invocation invocation) {
        List<Invoker<T>> gray = invokers.stream()
                .filter(i -> "true".equals(i.getUrl().getParameter("gray")))
                .toList();
        List<Invoker<T>> candidates = gray.isEmpty() ? invokers : gray;   // 没有灰度实例就全量
        return candidates.get(ThreadLocalRandom.current().nextInt(candidates.size()));
    }
}
```

```text
# META-INF/dubbo/org.apache.dubbo.rpc.cluster.LoadBalance
grayfirst=com.example.dubbo.cluster.GrayFirstLoadBalance
```

| 方式 | 写法 | 粒度 |
| --- | --- | --- |
| 注解 | `@DubboReference(loadBalance = "grayfirst")` | 引用级 |
| XML | `<dubbo:reference loadbalance="grayfirst"/>` | 引用级 |
| 配置 | `dubbo.reference.loadbalance=grayfirst` | 引用级默认 |
| 方法级 | `dubbo.reference.<接口>.methods.<方法>.loadbalance=grayfirst` | 方法级 |

**关键点**：`LoadBalance` 接口自带 `@Adaptive("loadbalance")`，**不需要**给实现类加 `@Adaptive`。加了类级 `@Adaptive` 是严重误用——那个类会成为「自适应实现」并顶替生成类，整个扩展点的分派被你的类接管（且 `cachedAdaptiveClass` 只允许一个，会与框架冲突）。

### 8.3 扩展不生效排查清单（代价从低到高）

| 顺序 | 检查项 | 判定方法 | 典型原因 |
| --- | --- | --- | --- |
| 1 | 路径/文件名 | `jar tf app.jar \| grep META-INF/dubbo` | 放在 `META-INF/services/` 但内容是 `key=value` |
| 2 | key 与配置值一致 | 打印 `getSupportedExtensions()` | 文件写 `costFilter`，配置写 `costLog` |
| 3 | 是否被当成 Wrapper | `getExtension("costLog")` 是否 `No such extension` | 有 `(Filter)` 单参构造器 |
| 4 | `@Activate` 的 group | 断言 `getActivateExtension(url, key, CONSUMER)` | 只标 `PROVIDER` 却在消费端找 |
| 5 | 显式 `filter=` 是否挤掉自动激活 | 看 URL 最终 `filter` 值 | 写了 `filter=xxx` 没带 `default` |
| 6 | 是否被 `-` 禁用 | 搜 `-costLog` / `-default` | 配置中心残留 |
| 7 | 是否在 expose 前加载 | 启动顺序 / ClassLoader | 插件 jar 动态加载（9.1） |

第 5 条值得展开：`namesSet.contains("-default")` 为真时**所有自动激活的扩展都被跳过**；`filter=a,default,b` 里的 `default` 是占位符，表示「自动激活那批放这里」，`a` 在其前、`b` 在其后。

---

## 9. 边界与代价

### 9.1 缓存导致「不能热加载新 jar」

`resetExtensionLoader` 在 3.2.6 是**空方法**（`@Deprecated`），`cachedClasses` 一旦 `set` 就不再刷新。

| 手段 | 能否新增扩展 | 说明 |
| --- | --- | --- |
| 运行期往 classpath 加 jar | **不能** | `cachedClasses` 已固化，文件不会再扫 |
| `addExtension(name, clazz)` | 能，同名抛异常 | 需自己 `Class.forName`；仅测试合理 |
| `replaceExtension(name, clazz)` | 能覆盖 | **已废弃**，注释写明「only when test」 |
| 重启进程 | 能 | 唯一的生产手段 |

这是取舍：扫多 jar 的 `META-INF` 很贵（3.x 用 `special_spi.properties` 限制扫描范围）。插件化若需热加载，正确做法是**每个插件一个 ClassLoader + 一个 ModuleModel**，靠 Scope 隔离而非刷缓存。

### 9.2 扩展名冲突与覆盖

| 场景 | 行为 | 建议 |
| --- | --- | --- |
| 两个 `META-INF/dubbo/` 同名同 key、不同类 | 记入 `unacceptableExceptions`，首次使用时抛 `No such extension ... possible causes` | 自定义扩展加前缀（`x-team-`） |
| 用户 `META-INF/dubbo/` 覆盖 `internal` | 允许（后加载 + `overridden=true`），**静默**生效 | 不要覆盖内置扩展，升级时行为会漂移 |
| 两个 `internal` 同名、不同类 | 加载时记入 `unacceptableExceptions`，**首次 `getExtension(name)` 才抛**（`overridden=false`，与 §2.3 同一路径） | 框架自身问题，升级 |
| 同一个类注册多个名字 | 允许，`cachedNames` 只记第一个 | 兼容旧名可用，但增加混淆 |

**代价**：覆盖是静默的，没有任何日志提示「你覆盖了内置实现」，依赖里带旧版 `dubbo-spi-extensions` 时非常隐蔽。排查：`getExtensionName(instance.getClass())` 反查，或打印 `getSupportedExtensions()` 对照。

### 9.3 Adaptive 生成类难调试

| 症状 | 原因 | 手段 |
| --- | --- | --- |
| 栈里 `Xxx$Adaptive` 点不进去 | 运行期生成，无源码 | 开 `AdaptiveClassCodeGenerator` DEBUG 看源码 |
| `Failed to get extension (Xxx) name from url ...` | URL 无对应参数且接口无默认实现 | 打印 `url.toFullString()`，核对 key 拼写 |
| `The method ... is not adaptive method!` | 调了没标 `@Adaptive` 的方法 | 检查是否调了非核心方法 |
| native image 启动失败 | 构建期没生成 `$Adaptive` | 用 Dubbo 的 AOT 支持 |

**实践**：只给需要按 URL 分派的方法标 `@Adaptive`，其余用 `getExtension(name)` 拿真实例调用。

### 9.4 类加载器隔离

| 坑 | 机制 | 规避 |
| --- | --- | --- |
| 扩展从错误的 CL 加载 | `loadDirectoryInternal` 优先 `scopeModel.getClassLoaders()`，为空才用系统 CL | 保证扩展 jar 在 Scope 记录的 CL 里 |
| 用户实现冒充框架实现 | `LoadingStrategy#onlyExtensionClassLoaderPackages` + `special_spi.properties` | 别把自己的类放进 `org.apache.dubbo.*` |
| 服务端 TCCL 错乱 | 请求线程的上下文 CL 是 IO 线程的 | 框架在 `DubboProtocol#reply` 里 `setContextClassLoader`；扩展里用 `url.getScopeModel().getClassLoader()` |
| 静态缓存跨 CL 串味 | 按类缓存，不同 CL 同名类不相等 | 每个插件独立 Scope，销毁时 `destroy()` |

### 9.5 Wrapper 的隐式行为与版本兼容

- **单参构造器误判**（6.1）：最隐蔽，且无日志；**不在名字表里**，`getSupportedExtensions()` 看不到。
- **Wrapper 也会被注入**：包装后的实例再跑一遍 `injectExtension`，依赖缺失时同样静默为 null。
- **无法禁用**：只能不引 jar 或用 `@Wrapper(mismatches=...)`。
- **`Lifecycle` 可能失效**：源码注释明确写了「被 Wrapper 包过后可能不再是 `Lifecycle`，`initialize` 钩子不会被调用」。

| 变化 | 版本 | 影响 |
| --- | --- | --- |
| `@SPI` 增加 `scope()` | 3.0 | 2.7 的自定义扩展仍可用（默认 APPLICATION），但实例数变多 |
| `ExtensionFactory` → `ExtensionInjector` | 3.1 起 | `AdaptiveExtensionFactory` 3.0 仍在、3.1 删除；旧代码可编译（`@Deprecated` + 继承） |
| `ExtensionLoader.getExtensionLoader` 废弃 | 3.x | 语义变成「默认应用」，多应用下取错实例 |
| `Filter` 拆出 `ClusterFilter` + `Listener` | 3.0 | 消费端执行位置变了；只实现 `invoke` 的旧 Filter 在异步下计时不准 |

**一句话**：兼容很好（旧实现类基本能跑），但**语义**（实例数量、执行位置、回调时机）会变——升级时自定义 Filter/Wrapper 必须重验。

---

## 10. 高频追问集

**Q1：为什么不用 JDK SPI？**
全量实例化、无命名、无按需、无 IOC/顺序。Dubbo 需要「同一调用链上按 URL 参数选不同实现」，JDK 的「一接口一组实现」表达不了参数化多态。补充：JDK 9+ 的 `stream()` 可先看 `type()` 不实例化，但仍无命名/注入/排序。

**Q2：为什么不用 Spring 的 `@Autowired` / `spring.factories`？**
① `dubbo-common` 不依赖 Spring，SPI 要能脱离 Spring 运行；② `spring.factories` 是启动期全量装配，Dubbo 要运行期按 URL 逐方法选；③ Spring Bean 没有 `@Activate` 的 group + order 来构建有序链。Dubbo 是**借** Spring 容器（`SpringExtensionInjector` 按 setter 名注入 Bean），不是**用**它做扩展点。

**Q3：@Adaptive 为什么能按方法选实现？**
生成代码把 key 拼成方法级查询：含 `Invocation` 时是 `url.getMethodParameter(methodName, "loadbalance", "random")`，`URLParam#getMethodParameter` 先查 `方法名.key`，回退接口级，再回退默认值。`Protocol` 特例：key 为 `protocol` 时直接读 scheme。

**Q4：Wrapper 和 Filter 的区别？**
Wrapper 套在**扩展实例**上，创建时一次性织入，能改写 `export`/`refer` 本身，不需名字、不能禁用；Filter 套在**每次调用**上，`export`/`refer` 时建链，只能包裹 `invoke`，可用 `-name` 禁用。`ProtocolFilterWrapper` 是交点：自己是 Wrapper，职责是装 Filter 链。排序规则一致：order 小 = 外层 = 先执行。

**Q5：@Activate 什么时候生效？**
不是启动，而是**调用 `getActivateExtension(url, key, group)` 时**——对 Filter 就是每次 `export`/`refer` 建链时。判定顺序：group 匹配（空则全匹配）→ 名字不在显式列表、也没被 `-` 排除 → `value` 的 key 在 URL（或方法级参数）里存在（空则无条件）。启动时只扫描类 + 缓存注解。

**Q6：SPI 扩展如何排序？**
三层：① `@Activate(order)` 升序，小的在前/外层，同 order 按类简单名字典序（`ActivateComparator` 不返回 0）；② 已废弃的 `before`/`after` 仍被读取；③ Wrapper 用 `WrapperComparator`，先读 `@Activate.order` 再读 `@Wrapper.order`，排序后反转套壳。显式 `filter=a,default,b` 的 `default` 是位置占位符。

**Q7：如何禁用某个 Filter？**
`filter` 里加 `-` 前缀：`@DubboReference(filter = "-costLog")`；`-default` 禁用**所有**自动激活的 Filter（源码里 `namesSet.contains("-default")` 为真则整段跳过）。别指望「不写 SPI 文件」——那只影响新增。

**Q8：扩展点 IOC 与 Spring 注入有何不同？为什么不会循环依赖？**
只注入 public 单参 setter；参数是 SPI 就注入该扩展点的 **Adaptive 代理**，否则按 setter 名找 Spring/Scope Bean；失败只记 error 不抛。因为注入的是 Adaptive（不持有真实例），A↔B 互注不形成对象环——代价是真实例延迟到首次调用才创建。它不能注入基本类型，也不支持字段/构造器注入。

**Q9：3.x 的 ExtensionDirector 解决了 2.7 的什么问题？**
2.7 的 `ExtensionLoader` 是「一接口一进程级单例」，静态 map 存在类里：一个 JVM 跑多应用/多模块、并行测试、多 ClassLoader 插件时互相污染（实例、配置、销毁都不隔离）。3.x 把 Loader 挂到 `ExtensionDirector`（父子链 + `ExtensionScope` + `destroy`），每个 `ScopeModel` 一套；静态入口保留但语义变成「默认应用」。

**Q10：自定义扩展写了不生效，怎么查？**
按 8.3 七步：路径/文件名 → key 与配置值 → 是否被误判成 Wrapper（单参构造器）→ `@Activate` 的 group → 显式 `filter=` 是否挤掉 `default` → 是否有 `-name`/`-default` → 是否在 expose 前加载。最快是写 `getSupportedExtensions()` + `getActivateExtension(...)` 的单元测试。

---

## 11. 参考资料

**官方文档**

- Dubbo · 扩展点加载（SPI/Adaptive/Activate/Wrapper 官方说明）：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/spi/description/>
- Dubbo · 扩展点实现（自定义 Filter/LoadBalance 步骤）：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/spi/implementation/>
- Dubbo 3.x 文档与源码（3.3 分支）：<https://cn.dubbo.apache.org/zh-cn/overview/what/>、<https://github.com/apache/dubbo/tree/3.3>
- Java SE `ServiceLoader` API：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ServiceLoader.html>

**本文源码锚点**（除注明外按本地 3.2.6 逐行核对；3.3 已核对 `ExtensionLoader` 字段与 `createExtension` 主体）

- 核心：`ExtensionLoader#loadExtensionClasses`、`#loadDirectoryInternal`、`#loadResource`、`#loadClass`、`#saveInExtensionClass`、`#createExtension`、`#getExtension`、`#getAdaptiveExtension`、`#getActivateExtension`、`#injectExtension`、`#isWrapperClass`、`#findAnnotationName`、`#findException`
- 注解：`SPI#value/scope`、`Adaptive#value`、`Activate#group/value/order/onClass`、`Wrapper#matches/mismatches/order`
- 排序：`ActivateComparator#compare`、`WrapperComparator#compare`、`Prioritized`（`MAX_PRIORITY = Integer.MIN_VALUE`）
- 生成：`AdaptiveClassCodeGenerator#generate`、`#generateExtNameAssignment`、`AdaptiveCompiler#compile`
- 注入与 Scope：`ExtensionDirector#getExtensionLoader`、`SpiExtensionInjector#getInstance`、`AdaptiveExtensionInjector#initialize`、`SpringExtensionInjector#getInstance`
- Wrapper 与实际链：`ProtocolFilterWrapper#refer/#export`、`DefaultFilterChainBuilder#buildInvokerChain`
- 目录策略：`DubboInternalLoadingStrategy`、`DubboLoadingStrategy`、`ServicesLoadingStrategy`

**未核验项**：2.7 的 `AdaptiveClassCodeGenerator` 生成形态（文中「静态 `ExtensionLoader.getExtensionLoader`」按公开资料表述）；除 `ContextFilter`（`Integer.MIN_VALUE`）外各 Filter 的 order 数值未逐一列出；3.3 的 `getActivateExtension` 用 `Dubbo2ActivateUtils` 处理 Dubbo 2 注解兼容（已读到该差异，未逐行展开）。

**兄弟专题**：[架构与核心模型](architecture-and-core-model.md)、[服务暴露与引用](service-export-and-reference.md)、[协议、传输与线程模型](protocol-transport-and-thread-model.md)、[序列化与编解码](serialization-and-codec.md)、[集群、路由与负载均衡](cluster-routing-and-load-balancing.md)、[治理与可靠性](governance-and-reliability.md)

---

## 附：一页速记

1. JDK SPI 四缺陷：全量实例化、无命名、无按需、无 IOC/顺序；Dubbo 用 `key=value` + 两层实例缓存 + setter 注入 + `@Activate` 补齐。
2. 三目录：`internal`（框架内置，最先加载）、`dubbo`（用户，可覆盖）、`services`（JDK 兼容，最后加载、可覆盖）。**precedence：services > dubbo > internal**。
3. `@SPI` 标接口 + 默认名 + Scope；`@Adaptive` 类上=我就是自适应实现（唯一），方法上=生成 `Xxx$Adaptive`；`@Activate` 选一批 + 排序。
4. 缓存：`cachedClasses`（名→类）、`cachedInstances`（名→包装后实例）、`extensionInstances`（类→裸实例）、`cachedAdaptiveClass/Instance`、`cachedWrapperClasses`、`cachedActivates` 三兄弟、`exceptions`。
5. `getExtension(name)` 才创建实例；`createExtension` = 裸实例（`putIfAbsent`）→ 注入 → 排序反转套 Wrapper → `Lifecycle.initialize`。
6. 注入规则：public 单参 setter、非基本类型；SPI 类型注入 **Adaptive 代理**，其他按 setter 名找 Bean；**失败只记日志**。
7. Wrapper 识别 = 一个 public 单参构造器（参数类型 `==` 接口），不需注解；被识别后**不在名字表里**。
8. Wrapper 与 Filter 链同构：升序排序后**反转套壳**，`order` 小 = 外层 = 先执行；`ContextFilter` 用 `Integer.MIN_VALUE` 站在最外。
9. 生成代码三要素：取 URL（直接参数或 `getUrl()`）→ 取 extName（`getParameter` / `getMethodParameter(methodName, key, default)` / `protocol` 特判读 scheme）→ Scope 的 Loader `getExtension`。
10. `Protocol$Adaptive` 按 scheme 选协议；`LoadBalance$Adaptive` 按方法级参数选策略；`AdaptiveCompiler`、`AdaptiveExtensionInjector` 是类级手写；**`AdaptiveExtensionFactory` 3.0 仍在、3.1 起删除**。
11. 3.x 的 `ExtensionDirector` 给每个 Scope 一套 Loader，父子链回退，`SELF` 私有；静态 `getExtensionLoader` 语义已变。
12. 缓存不可热加载（`resetExtensionLoader` 空实现）；同名冲突延迟到首次使用才抛；覆盖静默；生成类难调试（开 DEBUG 看源码）。
13. 禁用 Filter 用 `-name`，`-default` 禁全部自动激活；`filter=a,default,b` 的 `default` 是位置占位符。

> 一句话：**Dubbo 的扩展性不是「有很多实现」，而是「同一个接口在同一条调用链上，按 URL 里的一个字符串决定用哪个实现」——`@SPI` 定义谁可替换，`@Adaptive` 把选择推迟到调用时，`@Activate` 编排一批，Wrapper 在不改实现的前提下套壳。**
