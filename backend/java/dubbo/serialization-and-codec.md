# Dubbo 序列化与编解码：Hessian2 默认选择的代价、跨语言方案与反序列化安全

> 一句话概括：序列化是 Dubbo 里唯一「由业务对象结构直接决定线上兼容性与攻击面」的环节——Hessian2 用「写类名 + 写字段名」换来了 Java 零配置的透明调用，
> 也把双端类结构、JDK 版本和反序列化白名单焊死在了契约里；本文讲清这份交换的机制、九个高频坑、选型账本，以及 3.x 白名单体系到底拦住了什么、又误杀了什么。

预计阅读时间：大约 85 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x** 为基线（写作时最新 3.3.7）。序列化默认值在三个大版本里换过两次，这是最重要的一条时间线：**3.1.x 及以下默认 Hessian2 → 3.2.0 默认切到 Fastjson2（JSONB）→ 3.3.0 又切回 Hessian2**，同时把 `hessian-lite` 升级到 4.0.x 以支持 JDK 17/21（见 [3.2 升级 3.3 指南](https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/upgrades-and-compatibility/version/3.2-to-3.3-compatibility-guide/)）。源码锚点用 `类名#方法名` 标注：逐行核对基于本地 **3.2.6（携程分支）** 源码，3.3 的关键差异单独标注；JDK 23 + `hessian-lite 3.2.13` 上的实测结果会写「实测」，未核验项标「未核验」。协议头、Triple 帧格式分别见 [协议篇](protocol-transport-and-thread-model.md) 与 [Triple 篇](triple-and-cross-language.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1、3.1~3.3、11 | 默认序列化是什么、配置写在哪、金额/时间/枚举为什么不按预期 |
| 中级（1~3 年） | 2、3、4.1、5.1~5.2、7.1~7.2 | 引用表与字段匹配、九个坑、Fastjson2/Kryo 接入、接口演进 |
| 高级（3 年+） | 1.2、2.2、6、7.3、8、9 | 序列化次数与重试成本、gadget 链、白名单实现、扩展点 |
| 选型/架构 | 4、5.3、6.6~6.7、10 | 格式取舍、跨语言路线、升级与加固清单 |

目录：

1. 序列化在 Dubbo 里的位置
2. Hessian2 原理
3. Hessian2 的九个高频坑
4. 候选序列化对比
5. Fastjson2、Kryo 与 Protobuf 的接入方式
6. 反序列化安全
7. 序列化与接口演进
8. 性能与体积优化
9. 自定义序列化扩展
10. 边界
11. 高频追问集
12. 参考资料
13. 附：一页速记

---

## 1. 序列化在 Dubbo 里的位置

### 1.1 结论：策略、流、报文是三层

**结论**：`Serialization` 是「对象 ↔ 字节流」的策略 SPI；`ObjectInput` / `ObjectOutput` 是它在 Dubbo 协议里的读写面；`Codec2` 负责「消息 ↔ 字节缓冲」并把协议头里的 5 bit 序列化 ID 翻译成具体实现。

```mermaid
flowchart LR
    A["Invoker<br/>RpcInvocation"] --> B["ExchangeCodec#encodeRequest"]
    B --> C{"getSerialization(channel, req)"}
    C -->|"URL serialization / prefer-serialization"| D["Serialization SPI<br/>hessian2 / fastjson2 / ..."]
    D --> E["ObjectOutput"]
    E -->|"writeUTF：版本/path/方法名/参数描述"| F["body 字节"]
    E -->|"writeObject：每个参数、attachments"| F
    F --> G["ChannelBuffer<br/>16B header + body"]
    G --> H["Netty / TCP"]
```

| 角色 | 接口/类 | 关键方法 | 职责 |
| --- | --- | --- | --- |
| 序列化策略 | `Serialization` | `getContentTypeId()`、`serialize`、`deserialize` | 按名字被 SPI 加载；ID 写进协议头低 5 位 |
| 写/读流 | `ObjectOutput` / `ObjectInput` | `writeObject`、`writeUTF`、`readObject(Class, Type)` | `writeThrowable/writeAttachments` 默认退化成 `writeObject`；`Type` 被忽略 |
| 报文编解码 | `Codec2` | `encode`、`decode` | 消息边界与头字段；`decode` 可返回 `NEED_MORE_INPUT` |
| 协议实现 | `DubboCodec extends ExchangeCodec` | `encodeRequestData` / `decodeBody` | 写/读「版本、路径、方法名、参数描述、参数、附件」 |
| 延迟解码 | `DecodeableRpcInvocation/Result` | `decode()` | 推迟到业务线程，`hasDecoded` 保证只解一次 |

类层次是两条独立扩展线：`AbstractCodec implements Codec2` → `TransportCodec` → `TelnetCodec` → `ExchangeCodec` → `DubboCodec`；`Serialization` 是 `@SPI(scope = FRAMEWORK)`，主链路由 `CodecSupport#getSerialization(URL)` 先按 URL 选好扩展再调用。

**边界**：`Codec2` 只解决「一条消息到哪里结束」，`Serialization` 只管 body。序列化**既不是压缩，也不是加密**。排障先分段位：`SERIALIZATION_EXCEPTION` 在 Codec，`Unrecognized serialize type` 在 `CodecSupport`，`[Serialization Security]` 在类检查器。

### 1.2 一次请求里，参数和返回值各序列化几遍

**结论**：dubbo 协议下，**每个参数序列化一次、附件一次、返回值（或异常）一次**；方法名/参数类型描述是 `writeUTF` 字符串，不走对象序列化。重试会把「参数 + 附件」重新序列化，所以**次数 =（参数个数 + 1 份附件 + 1 个返回值）× 实际发送次数**。

| 阶段 | 写/读什么 | 次数 | 源码锚点 |
| --- | --- | --- | --- |
| 消费端编码 | dubboVersion、path、serviceVersion、methodName、parameterTypesDesc（UTF）+ attachments | 元数据各 1 次，附件 1 次 | `DubboCodec#encodeRequestData` |
| 消费端编码 | 每个实参 `out.writeObject(...)` | **每个参数 1 次** | 同上 `for (args)` |
| 提供端解码 | 与上对称（`hasDecoded` 守卫） | 1 次 | `DecodeableRpcInvocation#decode` |
| 提供端编码响应 | 返回值 flag + `writeObject(ret)`；或 `writeThrowable(th)` + attachments | 1 次 | `DubboCodec#encodeResponseData` |
| 失败重试 | 重新构造 `Request` 重新编码 | **每次重试再 1 遍** | `FailoverClusterInvoker#doInvoke` |
| Triple Wrapper | 每参数单独 `MultipleSerialization#serialize` + wrapper | 每参数 1 次 + 1 | `WrapRequestPack#pack` |

**机制**：`ExchangeCodec#encodeRequest` 先取 `Serialization`，把 `getContentTypeId()` 按位或进 `header[2]` 低 5 位（`SERIALIZATION_MASK = 0x1f`），再 `serialize(url, bos)` 拿 `ObjectOutput` 写 body，最后 `checkPayload` 校验长度并回填 `header[12..15]`。

**边界/代价**：
- **异常也是「返回值」**：`writeThrowable` 默认走 `writeObject`，Hessian2 会写异常类名、message、stackTrace、cause 链。200 帧栈可能比正常返回值大一个数量级——「接口很轻但错误率高时 RT 抖动」常是异常序列化。
- **重试放大成本**：`retries=2` 时最多编码 3 次，大对象时 CPU 与带宽按倍数涨。
- **Triple Wrapper 按参数分别序列化**：参数之间的引用关系不保留，同一个对象传两次会写两遍。

### 1.3 serialization 配置项与默认值矩阵

**结论**：`serialization` 是接口/协议级配置，最终由 **URL 参数**决定；3.2 起多了 `prefer-serialization` 作为「客户端优先列表」，3.3 把默认列表改回 Hessian2 优先。Triple 的 protobuf 不是靠 `serialization=protobuf` 配出来的，而是 IDL 生成的消息自动走 protobuf wire。

| 版本 | 默认序列化 | `prefer-serialization` 默认 | 说明 |
| --- | --- | --- | --- |
| 2.7.x | hessian2 | 无此参数 | 安全机制不完整 |
| 3.0.x / 3.1.x | hessian2 | 无此参数 | 3.1.6 起有完整类检查 |
| **3.2.x** | **fastjson2（JSONB）** | `fastjson2,hessian2` | 官方指南明确默认切换 |
| **3.3.x** | **hessian2** | `hessian2,fastjson2` | 官方指南明确切回 |
| Triple + IDL | protobuf wire | 不适用 | `.proto` 消息走 `PbArrayPacker` |
| Triple + Java 接口 | 同 dubbo 协议 | 同上 | Wrapper 模式，Hessian2 标记为 `hessian4` |

```yaml
dubbo:
  protocol:
    name: dubbo
    port: 20880
    serialization: hessian2                 # 显式指定，优先级最高
    prefer-serialization: fastjson2,hessian2 # 客户端按顺序挑交集
    payload: 8388608                        # 默认 8MB
  application:
    name: order-provider
    serialize-check-status: STRICT          # 3.2+ 类检查级别
    check-serializable: true
```

**机制**（3.2.6 核对）：`ProtocolConfig#checkDefault` 在 `preferSerialization` 为空时用 `serialization`，否则取 `PreferSerializationProvider`；3.2.6 的默认列表是 `fastjson2,hessian2`，3.3 改为 `hessian2,fastjson2`（已核对 3.3 源码），并过滤 classpath 里不存在的扩展。`UrlUtils#serializationOrDefault` 的顺序是 `prefer.serialization` → `serialization` → `DefaultSerializationSelector`（兜底 `hessian2`，可被 `DUBBO_DEFAULT_SERIALIZATION` 覆盖）。服务端把这两个参数写进注册 URL，消费端合并后按顺序选，请求头再带实际 ID。

**边界**：
- **接口级，不是方法级**：`UrlUtils` 只读接口级参数，`methods.xxx.serialization` 不生效。
- **消费端配置不总是赢**：dubbo 协议以服务端注册 URL 为主，本地配置只是候选——这是「改了 serialization 不生效」的常见原因。
- **默认值是 classpath 的函数**：3.2 的 aggregate `dubbo` 同时带 fastjson2，所以默认真是 fastjson2；排除了 fastjson2 就退回 hessian2。

---

## 2. Hessian2 原理

### 2.1 自描述二进制：类名、字段名与类型标签

**结论**：Hessian2 是「带类型标签的二进制、按 Java 类结构自描述」的格式。对象第一次出现时写一次类定义（类名 + 字段名），后续同类实例只写类型引用 + 字段值；基本类型用紧凑编码。

**机制**（`hessian-lite 3.2.13`）：
- `JavaSerializer#writeObject` 先 `out.addRef(obj)` 判重，再 `writeObjectBegin(cl.getName())`；首次遇到该类时 `writeDefinition20` 写字段个数与字段名，然后 `writeInstance` 按字段顺序写值。
- `JavaSerializer` 构造时从当前类向上遍历 `getSuperclass()`，收集**非 transient、非 static** 字段，最后 `Collections.reverse`（85~112 行）。这解释了「父类字段也序列化」与「字段顺序由类结构决定」。
- `JavaDeserializer#getFieldMap` 同样遍历父类，但**按字段名去重**（`if (fieldMap.get(...) != null) continue`）；反序列化按报文里的字段名查表，查不到就 `in.readObject()` 跳过（241~246、274~279 行）——这就是「加字段兼容、未知字段忽略」。
- 枚举走 `EnumSerializer`/`EnumDeserializer`：写 `name`，读时 `Enum.valueOf`。`BigDecimal` 是 `StringValueSerializer`；`BigInteger` 只有反序列化器，序列化落到 `JavaSerializer` 按内部字段写（见 3.1）；`java.time.*` 走 `java8/*Handle`。

一个 34 字节的自引用对象（实测）：

```java
class Node implements Serializable { public String name; public Node next; }
Node n = new Node(); n.name = "a"; n.next = n;
// 序列化后 34 字节；反序列化后 n2.next == n2 为 true
```

**边界**：每个新类要写一次类名 + 全部字段名，长包名/长字段名会放大报文——这是 Hessian2 比 Protobuf 体积大的主因。报文里的 `com.example.OrderDTO`、`items`、`amount` 是 Java 世界的名字，非 Java 端只能读成 Map/List。类定义按流缓存（`_classRefs`），一次请求一个 `ObjectOutput`，`cleanup()` 清空，不跨请求复用。

### 2.2 引用表：循环引用与重复对象

**结论**：Hessian2 用**按流的引用表**处理循环引用与重复对象：第一次写对象时登记 `identity → refId`，再次遇到同一对象（`==`，不是 `equals`）只写 `BC_REF` + refId；读端维护同样的 `ArrayList _refs`，按 id 取回已创建实例，因此 `n.next == n` 成立。

**机制**：写端 `Hessian2Output` 内部 `IdentityIntMap _refs`；`addRef(Object)` 命中就 `writeRef(ref)` 返回 `true`，否则登记并返回 `false`。`JavaSerializer#writeObject`、`CollectionSerializer#writeObject`、`MapSerializer#writeObject` 开头都会 `if (out.addRef(obj)) return;`。读端 `Hessian2Input` 用 `ArrayList _refs` + `addRef` 回填。`ExchangeCodec` 在 `flushBuffer()` 后调用 `Cleanable#cleanup()`，`Hessian2ObjectOutput#cleanup` → `reset()` 清空引用表与类定义表。

**边界**：
- **只解决「重复」，不解决「深度」**：10 万层递归仍会 `StackOverflowError`，Hessian2 没有内置最大深度限制。
- **身份语义是 `==`**：内容相等的两个实例会写两遍；同一个可变对象被两处引用，读端拿到同一实例，共享可变状态的坑要自己防。
- **跨参数不共享**：dubbo 协议在一个 `ObjectOutput` 里连续写所有参数，引用表跨参数有效；Triple Wrapper 每个参数单独 `serialize`，引用表按参数重置。

### 2.3 为什么「Java 友好」、为什么跨语言差

**Java 友好的四个来源**：① 零配置 POJO——写类名 + 字段名，反射读写，不要 IDL/注解；② 多态——写运行时类名，接口/抽象类按实际类型还原；③ 对象图——引用表处理循环/重复；④ 类型覆盖——集合/Map/枚举/异常/`java.time` 都有适配。**代价**：字段名进报文、类改名即不兼容、对端必须有类、白名单要覆盖子类、Handle 是私有实现。

跨语言差的根因是**契约是 Java 类而不是 schema**：Protobuf 的契约是 `.proto` 字段编号，任何语言都能生成；Hessian2 的契约是「`com.example.OrderDTO` 有哪些字段」，非 Java 端没有这个概念。多态依赖类名、`writeReplace`/`readResolve`/`transient` 等 Java 语义泄漏、非 Java 实现通常只覆盖基础类型 + List/Map，都让它无法承担公共契约。

---

## 3. Hessian2 的九个高频坑

| # | 坑 | 典型现象 | 一句话修法 |
| --- | --- | --- | --- |
| 1 | `BigDecimal` / `BigInteger` | BigDecimal：scale 影响 `equals`；BigInteger：JDK 17+ 内部字段反射抛 `InaccessibleObjectException` | BigDecimal 统一 scale；BigInteger 避免/升级 3.3 |
| 2 | `java.time` | 旧版本/跨语言读不了；时区语义丢 | 边界用 long/ISO 字符串；双端统一 hessian-lite |
| 3 | 枚举演进 | `No enum constant`；改名后旧数据读不出 | 不改名不删常量；新增常量先升读端 |
| 4 | 泛型擦除 | 空 `List<Foo>` 变 `ArrayList`；`Object` 还原成意外类型 | 契约不用 `Object`/接口/裸集合 |
| 5 | 字段增删/改类型 | 加字段没事，改名/改类型炸 | 只加不改；改类型用新字段迁移 |
| 6 | `serialVersionUID` | 加了也不生效 | Hessian2 不看它；用字段名规则 |
| 7 | `null`/空集合/不可变集合 | `List.of()` 失败；拆箱 NPE | 用 `ArrayList`；基本类型用包装类 |
| 8 | 循环引用/大对象/深嵌套 | 栈溢出、8MB 超限、IO 线程卡住 | 限深/限大小；拆批；慎调 payload |
| 9 | 父子类同名字段 | 父类字段值丢失 | 不要字段隐藏；改名或组合 |

### 3.1 BigDecimal 与 BigInteger：精度没丢，坑在别处

**现象**：`BigDecimal` 数值和 scale 通常原样往返（实测 `new BigDecimal("1.2300")` → `1.2300`、`scale=4`、`equals=true`），但 `1.2300` 与 `1.23` 的 `equals` 为 `false`，用 `equals` 比金额会误判。`BigInteger` 在 JDK 17+ 可能直接失败：实测 JDK 23 + `hessian-lite 3.2.13` 抛 `InaccessibleObjectException: ... java.math.BigInteger.signum ... module java.base does not "opens java.math"`。

**机制**：`BigDecimal` 是 `StringValueSerializer`，写类名 + 字段 `value`（`toString()`），读端用字符串重建，精度与 scale 都保留，代价是体积和跨语言「类型降级」。`BigInteger` 只注册了 `BigIntegerDeserializer`（继承 `JavaDeserializer`，用 `new BigInteger("0")` 绕过无参构造），**没有序列化器**，于是按 `signum`/`mag` 内部字段写；JDK 9+ 模块系统默认不 `open java.math`，反射失败。3.3 的 `hessian-lite 4.0.x` 才修复这类类可见性问题。**也就是说，`InaccessibleObjectException` 只属于 `BigInteger` 这条路径；`BigDecimal` 走字符串序列化，不会因模块系统抛该异常。**

**修法**：金额统一 `BigDecimal` 并约定 scale，比较用 `compareTo`；避免 `BigInteger`，必须用时升级 3.3 或转字符串；跨语言用 `int64 amountCents`；JDK 8 升 17 时把 Hessian2 回归列入清单。

### 3.2 `java.time`：能跑不等于能跨版本、跨语言

**现象**：`LocalDateTime` 在 3.2.13 上能往返（实测纳秒 `123456789` 保留），但旧 hessian-lite、非 Java 端、只实现基础类型的 Hessian 客户端读不出来；`LocalDateTime` 不带时区，双端时区不同会得到不同的「同一时刻」。

**机制**：`SerializerFactory` 注册 `LocalDateTimeHandle`，把值拆成 `date` + `time` 两个字段，`readResolve()` 调 `LocalDateTime.of(date, time)`。报文里出现的是 **hessian-lite 的私有 Handle 类名**，不是 `java.time.LocalDateTime`；老版本没有 `java8` 包就 `ClassNotFoundException`，跨语言实现基本不认识 Handle。

**修法**：边界用 `long epochMillis` 或 ISO-8601 字符串；必须用 `java.time` 时双端锁定同一 `hessian-lite` 大版本，并把 JDK 纳入兼容矩阵；跨时区契约优先 `Instant`/`OffsetDateTime`，`LocalDate` 只用于「日历日期」。

### 3.3 枚举演进：写的是 name，不是 ordinal

**现象**：新增常量后，新提供者把 `NEW` 发给旧消费者，旧消费者抛 `IllegalArgumentException: No enum constant com.example.Status.NEW`；改名后历史数据读不出。

**机制**：`EnumSerializer` 写成 `{name: "PAID"}`，`EnumDeserializer#readMap` 读 `name` 再 `Enum.valueOf`。与 ordinal 无关，所以「中间插入常量」不会错位，但新增/改名/删除都以读端是否认识这个名字为准。

| 变更 | 旧读新 | 新读旧 | 结论 |
| --- | --- | --- | --- |
| 新增常量 | **不兼容**（旧 `valueOf` 不认识） | 兼容 | 先升级所有读端，再产生新值 |
| 删除常量 | 兼容 | **不兼容**（历史数据含旧名） | 不要删；保留并 deprecated |
| 重命名 | 不兼容 | 不兼容 | 等价于删 + 加 |
| 调整顺序 | 兼容 | 兼容 | 按 name 不按 ordinal |

**修法**：契约留 `UNKNOWN`/`DEFAULT` 兜底；新增常量按「先读端、后写端」发布；不要重命名；跨语言用显式 `code` 字段。

### 3.4 泛型擦除：不是「变成 List」，而是「只按原始类型还原」

**现象**：`List<OrderItem>` 的元素通常是 `OrderItem`（Hessian2 给每个元素写了类名），但**空列表**只能还原成 `ArrayList`；`Object`/`Map<String,Object>` 字段拿到的是写端运行时类（可能是 `LinkedHashMap`、`BigDecimal`、内部类），强转就炸；接口/抽象类字段拿到子类实例，但白名单没覆盖子类时会被拦。

**机制**（关键证据）：`ObjectInput` 虽有 `<T> T readObject(Class<T> cls, Type type)`，但 3.2.6 的 `Hessian2ObjectInput#readObject(Class, Type)` 直接 `return readObject(cls);`，**完全忽略 `Type`**；`FastJson2ObjectInput#readObject(Class, Type)` 同样忽略。Dubbo 从不利用方法签名里的泛型信息，元素类型完全由报文里的类名决定。

**修法**：契约不用 `Object`、`Map<String,Object>`、裸 `List`/`Map`、接口/抽象类；泛型容器用具体 DTO 包一层（`OrderListDTO { List<OrderItem> items; }`）；必须用 `Object` 时在业务层做类型 + 字段校验；空集合无法携带元素类型，消费端按声明类型重新构造。

### 3.5 字段增删、顺序与 `serialVersionUID`

**结论**：Hessian2 **按字段名匹配**，不是按位置、也不是按 `serialVersionUID`。加字段天然兼容，删字段读端跳过，改名/改类型不兼容；字段顺序不影响正确性。

| 变更 | 兼容性 | 机制 |
| --- | --- | --- |
| 新增字段 | **双向兼容** | 旧读新跳过未知；新读旧保持默认值 |
| 删除字段 | 兼容（旧值被忽略） | 读端没有该字段 → 跳过；不要复用字段名 |
| 改字段名 | **不兼容** | 等价于删旧 + 加新，旧值丢失 |
| 改字段类型 | **不兼容** | `FieldDeserializer` 按声明类型读；不匹配抛 `HessianFieldException: ... cannot be assigned to 'int'` |
| 调整字段顺序 | 兼容 | 2.0 类定义带字段名；只影响字节布局 |
| 改 `serialVersionUID` / 父类加字段 | 无影响 / 兼容 | Hessian2 不读 UID；序列化/反序列化都遍历 `getSuperclass()` |
| 字段隐藏（父子同名） | **数据错乱** | 写两个同名 key，读端子类优先，父类值丢失（见 3.8） |

**修法**：只加字段、不改名、不改类型；改类型就新增字段、双写、迁移、最后删旧字段；删除前确认所有读端已升级，并把字段名加入「保留名单」；`transient` 用于派生/敏感字段，但要保证对端能重算。

### 3.6 `null`、空集合与不可变集合

**现象**：`null` 和空 `ArrayList` 能区分（前者 `N`，后者长度为 0 的 list），但 `List.of()`/`Collections.unmodifiableList()` 的运行时类在旧 hessian-lite 上可能无法反序列化；`Integer` 为 `null` 时对端拆箱 NPE；`Map<String,Object>` 的 `null` value 在部分实现里被丢掉（Fastjson2 需 `WriteNulls`，Dubbo 已显式开启）。

**机制**：不可变集合的类（`java.util.ImmutableCollections$ListN` 等）是 JDK 9+ 内部类；官方 3.3 升级说明把「支持 Record、ImmutableCollections 等 JDK9+ 特性」列为 hessian-lite 4.0.x 的改进。

**修法**：DTO 集合用 `ArrayList`/`LinkedHashMap` 等可变实现，或提供无参构造 + setter；基本类型字段用包装类表达「可空」；`List.of()` 只用于内部常量；对「没传」与「传了空」做明确业务约定。

### 3.7 循环引用、大对象与深嵌套

**现象**：循环引用能工作（见 2.2），但深链会 `StackOverflowError`；超过 `payload`（默认 8MB）被拒：`Data length too large: N, max payload: 8388608`；大对象在 IO 线程解码会阻塞同连接的其他请求。

**机制**：引用表只压缩重复对象，不做深度限制；`ExchangeCodec#checkPayload` 编码后检查 `len`，超过 `AbstractCodec#getPayload(channel)`（`Constants.DEFAULT_PAYLOAD = 8 * 1024 * 1024`）就返回 `CLIENT_ERROR`；解码侧 `finishRespWhenOverPayload` 对响应做同样检查。提供端是否在 IO 线程解码由 `decode.in.io.thread` 决定，线程池隔离模式下会被强制为 true（`DubboCodec#isDecodeDataInIoThread`）。

**修法**：契约限制集合大小/嵌套深度；大结果分页；大文件走对象存储传引用；`payload` 可以调大，但它是内存攻击面，调大前先确认有鉴权、限流、连接数限制；监控 `TRANSPORT_EXCEED_PAYLOAD_LIMIT`。

### 3.8 父子类同名字段：一个安静的丢值坑

**现象**（实测）：

```java
class Parent implements Serializable { public String name = "parent"; public int p = 1; }
class Child extends Parent { public String name = "child"; public int c = 2; }

Child c = new Child(); c.name = "child-set"; c.p = 7; c.c = 8;
Child c2 = (Child) read(write(c));
// 结果：c2.name = "child-set"，((Parent) c2).name = "parent"（父类值丢了），p = 7，c = 8
```

**机制**：`JavaSerializer` 收集父类字段时**不按名字去重**，`Parent.name` 与 `Child.name` 各写一个同名 key；`JavaDeserializer#getFieldMap` 按名字建 map 时子类先入（循环从子类开始），父类同名字段被 `continue` 跳过，于是父类字段永远保持默认值。

**修法**：不要在子类声明与父类同名的字段；需要覆盖语义就用不同字段名或组合（`Child { Parent base; String name; }`）；用静态检查（ErrorProne/SpotBugs 的 field shadow 规则）兜底。

### 3.9 非 `Serializable` 与 `transient`

**现象**：`Serialized class com.example.Foo must implement java.io.Serializable`；或字段明明有值，对端收到 `null`。

**机制**：`Hessian2SerializerFactory#checkSerializable` 在 `getDefaultSerializer/Deserializer` 里检查：类没实现 `Serializable` 且（`allowNonSerializable=false` 或 `checkSerializable=true`）就抛 `IllegalStateException`。`DefaultSerializeClassChecker#loadClass` 也会拒绝非 `Serializable` 类。`transient` 字段被 `JavaSerializer` 跳过，对端一定是默认值。

**修法**：DTO 实现 `Serializable`（只是标记，不用 `serialVersionUID`）；确实要传非 `Serializable` 类时同时设 `dubbo.hessian.allowNonSerializable=true` 与 `dubbo.application.check-serializable=false`（不推荐）；`transient` 只用于「对端可重算/不应传输」的字段。

---

## 4. 候选序列化对比

### 4.1 总表

（体积/速度为定性排序，具体倍数取决于消息结构与实现版本；本文不引用未复现的 benchmark 数字。）

| 维度 | Hessian2 | Fastjson2（JSONB） | Kryo | FST | Protobuf | Avro |
| --- | --- | --- | --- | --- | --- | --- |
| 形态 | 二进制、自描述（类名+字段名） | 二进制 JSONB、带类名 | 二进制、类注册/类名 | 二进制、Java 专用 | 二进制、schema 外置 | 二进制、schema 外置 |
| 体积 | 中（字段名重复） | 中（符号化字段名） | 小（注册后省类名） | 小 | **最小**（varint + 字段号） | 小 |
| 速度 | 中 | 较快 | 快 | 快 | 快 | 快 |
| 跨语言 | 差 | 一般 | 差 | 差 | **好** | 好 |
| Schema 演进 | 按字段名，较宽松 | 按字段名，宽松 | 弱（类结构/注册顺序） | 弱 | **强**（字段编号） | 强（reader/writer schema） |
| 安全 | 反序列化面大 | autoType/类名面大 | 反序列化面大 | 反序列化面大 | **小**（按 schema） | 小 |
| 注解/IDL | 不需要 | 不需要 | 注册类（可选） | 注册类 | **需要 .proto** | 需要 .avsc |
| Dubbo 3.3 默认 | 默认 | 内置候选 | 扩展 | 否 | Triple IDL | 否 |
| 典型场景 | Java 存量、零改造 | Java 内部、求快 | 缓存/大数据 | 历史项目 | 跨语言、强契约、流式 | 数据管道 |

### 4.2 选型结论

跨语言 → Protobuf + Triple IDL（字段编号即契约，删除要 `reserved`）；存量 Java 求稳 → 3.3 的 Hessian2 + `hessian-lite 4.0.x` + STRICT 白名单；存量 Java 想少踩坑 → Fastjson2（接受 autoType 面与升级协调）；极致性能/内部缓存 → Kryo（必须注册 + 自建安全）；FST/Avro 除非已有基础设施，否则新项目不引入。

### 4.3 为什么不用 JDK 原生序列化

JDK 序列化的四个硬伤：**安全**（任意 `Serializable` + gadget 链，RCE 重灾区）、**兼容**（`serialVersionUID` 不匹配直接 `InvalidClassException`，字段变更极易断）、**体积/性能**（完整类描述 + UID，通常比 Hessian2/Protobuf 大）、**跨语言**（只有 Java 能读）。官方从 3.3 起默认只提供 Hessian2/Fastjson2/Protobuf，**JDK 序列化不再默认提供**（[序列化安全通知](https://dubbo.apache.org/zh-cn/overview/notices/serialization/)）；确需使用时要额外引入 `org.apache.dubbo.extensions:dubbo-serialization-jdk`，并自行承担 gadget 风险，这与 [生态演进与选型](ecosystem-evolution-and-selection.md) 的版本策略一致。本地缓存、临时文件、测试夹具可以用；跨进程、尤其面向不可信来源，就不该用。

---

## 5. Fastjson2、Kryo 与 Protobuf 的接入方式

### 5.1 Fastjson2：JSONB 不是文本 JSON

**结论**：Dubbo 的 `fastjson2` 用的是 **JSONB（二进制 JSON）**。它写类名、支持引用检测、按字段读写，体积/速度快于文本 JSON，但**保留了 autoType 攻击面**，必须配合 `Fastjson2SecurityManager`。

**机制**（3.2.6 核对）：ID 23，content type `text/jsonb`。写端 `FastJson2ObjectOutput#writeObject` 调 `JSONB.toBytes(obj, WriteClassName, FieldBased, ErrorOnNoneSerializable, ReferenceDetection, WriteNulls, NotWriteDefaultValue, NotWriteHashMapArrayListClassName, WriteNameAsSymbol)`：`WriteClassName` 写 `@type`（多态能还原的原因，也是风险源），`ReferenceDetection` 支持循环，`FieldBased` 绕过 getter/setter，`NotWriteDefaultValue` 默认值不写，`WriteNameAsSymbol` 字段名符号化。读端 `JSONB.parseObject(bytes, cls, securityFilter, ..., IgnoreAutoTypeNotMatch, ...)`，最后 `ClassUtils.isMatch` 校验，不匹配抛 `deserialize failed. expected class: X but actual class: Y`。安全由 `Fastjson2SecurityManager.Handler extends ContextAutoTypeBeforeHandler` 按 STRICT/WARN 放行 `@type`。

**注意点**：不要开全局 `SupportAutoType`（等于绕过白名单）；`NotWriteDefaultValue` 让「显式 0/false」与「没传」不可区分，需要区分时用包装类型或 Protobuf `optional`；`FieldBased` 不执行 setter 里的校验，约束放业务层；3.2 默认 fastjson2、3.3 默认 hessian2，跨版本必须按 7.3 配 `prefer-serialization`。

### 5.2 Kryo：快，但对类结构最敏感

**结论**：Kryo 是 Java 专用高性能序列化，靠「类注册 + 紧凑 ID」省体积/提速。Dubbo 扩展 `dubbo-serialization-kryo`（`org.apache.dubbo.extensions`，3.3.0）提供 `kryo`（ID 8）与 `kryo2`（优化版，ID 25）。代价是**类结构/注册顺序强耦合**，且不走 Dubbo 的类检查体系。

**机制**：依赖 `kryo 5.4.0` + `kryo-serializers`，SPI 文件注册 `kryo`/`kryo2`。Kryo 实例**不是线程安全的**，`ThreadLocalKryoFactory` 用 `ThreadLocal.withInitial(this::create)` 保证每线程一个。`AbstractKryoFactory#create` 里 `setReferences(true)`、`setRegistrationRequired(...)`，预注册 `HashMap`/`ArrayList`/`BigDecimal`/`BigInteger`/`UUID` 等；业务类通过 `SerializationOptimizer#getSerializableClasses()` + URL 参数 `optimizer` 注册（`AbstractProtocol#optimizeSerialization`）。`CompatibleKryo#getDefaultSerializer` 对没有零参构造的非 JDK 类回退 `JavaSerializer`（打 warning），避免直接失败但性能下降；未注册类仍可写（带完整类名），体积优势消失，且反序列化可实例化任意类。

```yaml
dubbo:
  protocol:
    serialization: kryo
    optimizer: com.example.DubboSerializationOptimizer   # 实现 SerializationOptimizer#getSerializableClasses
```

`DubboSerializationOptimizer` 返回 `Arrays.asList(OrderDTO.class, OrderItem.class, PayResult.class)`，`AbstractProtocol#optimizeSerialization` 会把这些类注册进 `SerializableClassRegistry`。

**注意点**：类注册是契约，顺序/ID 变化会让旧数据读错；自定义 Kryo 工厂时建议 `registrationRequired=true`，启动即暴露遗漏；Kryo 默认 `FieldSerializer` 按字段顺序写，加/删/改字段容易断，需要 `CompatibleFieldSerializer` 但 Dubbo 工厂默认没配；官方类检查不覆盖 Kryo，安全靠「注册白名单 + 不暴露公网 + 鉴权」；不要用于跨语言/对外契约。

### 5.3 Protobuf：Triple 的两条路

**结论**：Protobuf 在 Dubbo 里有两用法，序列化行为完全不同：
1. **IDL 模式**：`.proto` 生成消息类，Triple 走标准 protobuf wire（字段编号，无类名），跨语言、安全、体积最小；细节见 [Triple 篇](triple-and-cross-language.md) 第 4 章。
2. **Java 接口 Wrapper 模式**：没有 `.proto`，参数包进 Dubbo 私有的 `TripleRequestWrapper`，每个参数用 `MultipleSerialization` 单独序列化，`serializeType` 记录在 wrapper 里；Hessian2 标记为 `hessian4`，`DefaultMultipleSerialization#convertHessian` 再映射回 `hessian2`。

**机制**：`ReflectionPackableMethod#init` 在 `needWrap(...)` 为 false（protobuf 生成类）时用 `PbArrayPacker`/`PB_PACK`，否则用 `WrapRequestPack`。`WrapRequestPack#pack` 写 `serializeType`、`argTypes`（每个参数的声明类名），再逐参数 `multipleSerialization.serialize(...)`。所以 **Triple + Java 接口的默认序列化仍是 `UrlUtils.serializationOrDefault`**（3.3 hessian2、3.2 fastjson2），不是「triple 就自动 protobuf」。

**边界**：IDL 需要 `.proto`、protoc/插件、生成代码，且不支持重载、泛型、多入参、`null`；Wrapper 只对 Java 友好，标准 gRPC 客户端解不了；从 Hessian2 切 Protobuf 是换契约、换生成代码，不是调参。

---

## 6. 反序列化安全

### 6.1 威胁模型：可控类名 + gadget + 一个被调用的回调

**结论**：反序列化 RCE 的本质是「**让远端字节流决定本端实例化什么类、填什么字段、触发什么回调**」。Hessian2 满足前两条，第三条由 gadget 链在「容器插入 / `readResolve` / `toString` / `equals`」等时机触发。

```mermaid
sequenceDiagram
    participant A as 攻击者
    participant N as Dubbo Provider
    participant H as Hessian2Input
    participant G as Gadget 类
    A->>N: 构造请求
    N->>H: decode body → readObject
    H->>H: 按报文类名 loadClass（白名单检查）
    H->>G: 反射实例化 + 填字段（可能绕过构造器）
    H->>G: 容器 put / readResolve / toString
    G-->>A: 触发 defineClass / JNDI / 命令执行
```

`JavaDeserializer` 用 `instantiate()` 创建实例再按字段名赋值；`MapDeserializer` 把键值 `put` 进 Map 时调用 key 的 `hashCode()`/`equals()`；`readResolve()` 在组装后调用；Hessian 在异常处理/日志里可能调用 `toString()`（CVE-2021-43297 的触发点）。常见 gadget 家族只列类型：`TemplatesImpl` + `defineClass`、JNDI `JdbcRowSetImpl`、`BadAttributeValueExpException#toString`、`ToStringBean`/`EqualsBean`、commons-collections 的 `InvokerTransformer` 链。**防御目标是让这些类根本进不来。**

### 6.2 Dubbo 相关 CVE 与修复版本

| CVE | 影响版本（以官方公告为准） | 触发点 | 修复版本 |
| --- | --- | --- | --- |
| [CVE-2019-17564](https://nvd.nist.gov/vuln/detail/CVE-2019-17564) | 2.7.0~2.7.4、2.6.0~2.6.7、2.5.x | 启用 HTTP remoting 时 POST body 被不安全反序列化 | 2.7.5 |
| [CVE-2020-11995](https://nvd.nist.gov/vuln/detail/CVE-2020-11995) | 2.5.x、2.6.0~2.6.8、2.7.0~2.7.7（描述写「2.7.5 及更早」，NVD CPE 记至 2.7.7） | Hessian2 反序列化 `HashMap` 时触发 key 的 `hashCode()`（如 rome `EqualsBean`） | 2.6.9 / 2.7.8 |
| [CVE-2020-1948](https://nvd.nist.gov/vuln/detail/CVE-2020-1948) | 2.7.0~2.7.6、2.6.0~2.6.7、2.5.x | Provider 对不可信参数反序列化，gadget 触发 | 2.7.7 |
| [CVE-2021-43297](https://nvd.nist.gov/vuln/detail/CVE-2021-43297) | 2.6.0~2.6.11、2.7.0~2.7.14、3.0.0~3.0.4 | `hessian-lite ≤3.2.11` 异常时输出信息，触发恶意 Bean 的 `toString()` | 2.6.12 / 2.7.15 / 3.0.5 |
| [CVE-2022-39198](https://nvd.nist.gov/vuln/detail/CVE-2022-39198) | `hessian-lite ≤3.2.12`；2.7.0~2.7.17、3.0.0~3.0.11、3.1.0 | hessian-lite 反序列化漏洞（恶意类/gadget 触发） | 2.7.18 / 3.0.12 / 3.1.1；`hessian-lite ≥3.2.13` |
| [CVE-2023-29234](https://nvd.nist.gov/vuln/detail/CVE-2023-29234) | 3.1.0~3.1.10、3.2.0~3.2.4 | 解码恶意包时绕过序列化检查（Bypass serialize checks） | 3.1.11 / 3.2.5（NVD 只写「升级到最新版本」，以官方公告为准） |

这些 CVE 覆盖「HTTP 入口」「Provider 参数」「异常日志」「HashMap key 回调」「类检查绕过」多个面，说明**攻击面不只在主链路**。修复版本之后 Dubbo 逐步引入类检查/白名单；3.2 起默认 STRICT，3.3 把 hessian-lite 升到 4.0.x。**但「有类检查」不等于「没有 CVE」**：3.1.6 起完整类检查、3.2 默认 STRICT，CVE-2023-29234 仍是「Bypass serialize checks」，CVE-2022-39198 则说明 hessian-lite 自身仍有反序列化洞——检查是纵深防御的一层，不是免死金牌。

### 6.3 六道防线

| 组件 | 作用 | 关键锚点 |
| --- | --- | --- |
| `SerializeSecurityManager` | 保存 allow/deny 前缀、级别、`checkSerializable`，通知监听器 | `#setCheckStatus`、`#addToAllowed`、`#addToDisAllowed` |
| `DefaultSerializeClassChecker` | Hessian2 类加载闸门：FNV-1a 哈希前缀匹配，STRICT 拒绝未命中 | `#loadClass`、`#loadClass0` |
| `Hessian2SerializerFactory` | 把 `loadSerializedClass` 委托给 checker；序列化/反序列化前预检查 | `#loadSerializedClass`、`#getDefaultSerializer` |
| `Fastjson2SecurityManager` | Fastjson2 的 `ContextAutoTypeBeforeHandler`，按级别放行 `@type` | `Handler#apply` |
| `PermittedSerializationKeeper` | 校验请求头里的序列化 ID 是否属于该服务允许的列表 | `#checkSerializationPermitted` |
| `SerializeSecurityConfigurator` | 加载配置；自动扫描接口相关类加入 allow | `#refreshStatus`、`#registerInterface` |

**机制细节**：`DefaultSerializeClassChecker#loadClass0` 的顺序是 `DISABLE` → 直接加载；否则先按允许前缀哈希匹配（命中即放行）；`STRICT` 未命中直接抛 `IllegalArgumentException("[Serialization Security] ... is not in allow list ...")`；`WARN` 再查拒绝前缀（命中即抛），最后放行并 warning。哈希前缀用 FNV-1a，`$` 替换为 `.`；`addToDisAllowed` 会先移除重叠的 allow（**deny 优先**）。`Hessian2FactoryManager` 另支持系统属性 `dubbo.application.hessian2.whitelist=true`（切 STRICT）、`.allow`、`.deny`（分号分隔），注意它们是 `System.getProperty`。`PermittedSerializationKeeper` 在提供端 `ProtocolSerializationWrapper#export` 时把 URL 的 `allSerializations` 注册成服务允许的 ID 集合，请求 ID 不在集合里就抛 `Unexpected serialization id:X received from network...`；开关是 `serialization.security.check`（默认 true）。Fastjson2 侧不走全局 autoType，而是每次 `JSONB.parseObject` 传入 `Fastjson2SecurityManager.Handler`（`ContextAutoTypeBeforeHandler`）+ `IgnoreAutoTypeNotMatch`；不要为了还原子类去开 `SupportAutoType`，那等于绕过白名单。

### 6.4 三种检查级别与默认值

| 级别 | 行为 | 默认版本 |
| --- | --- | --- |
| `STRICT` | 只允许白名单内的类；未命中直接拒绝 | **3.2 起默认** |
| `WARN` | 只拒绝黑名单；白名单外放行但 warning | 3.1 默认；3.2 升级时官方建议先设 WARN |
| `DISABLE` | 不做检查 | 仅排障/兼容，生产禁用 |

> 口径提醒：官方「序列化安全」通知页仍有「默认开启黑名单模式」的表述，而 [类检查文档](https://dubbo.apache.org/en/overview/mannual/java-sdk/tasks/security/class-check/) 与 3.2.6/3.3 源码都写「3.2 默认 STRICT」。以代码与类检查文档为准；这个文档口径不一致本身值得在面试中提一句。

同一个 `FrameworkModel` 下多个应用配不同级别时，最终以「最宽松」生效（一个 STRICT、一个 WARN，最终 WARN）。所以「我配了 STRICT」不等于进程内真的严格。

### 6.5 白名单配置：四种入口

```yaml
dubbo:
  application:
    serialize-check-status: STRICT       # STRICT / WARN / DISABLE
    check-serializable: true
    auto-trust-serialize-class: true     # 自动扫描接口参数/返回值/字段
    # trust-serialize-class-level: 默认 MAX_VALUE=全类名；调小会放宽到包前缀
```

```properties
# JVM -D 系统属性；资源文件 security/serialize.allowlist 用同格式，每行一个前缀
dubbo.security.serialize.allowedClassList=com.example.dto.,com.example.api.
dubbo.security.serialize.blockedClassList=com.sun.rowset.,org.apache.commons.collections.
```

`blockAllClassExceptAllow=true` 等价于强制 STRICT；`allowedClassList` 的优先级高于资源文件。**注意**：`SerializeSecurityConfigurator#refreshConfig` 只读 `System.getProperty`，另读 `security/serialize.allowlist` / `security/serialize.blockedlist` 资源文件；`dubbo.properties` 里的同名键不会进入这条路径。

**优先级**（官方文档）：用户自定义信任类 = 框架内置信任类 > 用户自定义不信任类 = 框架内置不信任类 > 自动扫描信任类。**自动扫描只覆盖接口签名能静态看到的类型**：参数、返回值、异常、字段、泛型实参、父类/接口；看不到「运行时子类」「`Map<String,Object>` 的值」「反射创建的类型」——这些必须手写 allowlist。

**审计**：QOS `serializeCheckStatus` 看当前级别与列表；`serializeWarnedClasses` 看「被警告但放行」的类——这是上线前补白名单的最佳输入。WARN 跑一段时间收全 warned classes，再切 STRICT。

### 6.6 生产加固清单

| 层面 | 措施 |
| --- | --- |
| 版本 | 升 3.3.x（`hessian-lite 4.0.x`）；至少升到修复 CVE-2021-43297 的 2.6.12 / 2.7.15 / 3.0.5 |
| 协议 | 对外/不可信来源用 Triple IDL（protobuf，不实例化任意类）；dubbo 协议只在内网 |
| 类检查 | `STRICT` + `auto-trust-serialize-class=true` + 显式 allowlist；先 WARN 收集 |
| 契约 | 不用 `Object`/`Map<String,Object>`/接口/抽象类；避免多态；枚举留 `UNKNOWN` |
| 序列化 | 禁用 `java`；Kryo 必须注册 + 鉴权；Fastjson2 不开全局 autoType |
| 网络与资源 | 端口不暴露公网；Token/鉴权、mTLS、限流、连接数限制；`payload`/集合大小/嵌套深度合理；大文件走对象存储 |
| 监控与日志 | `[Serialization Security]` 日志、`serializeWarnedClasses`、`TRANSPORT_EXCEED_PAYLOAD_LIMIT`、解码失败率；不要把不可信对象 `toString()` 打进日志 |

### 6.7 STRICT 会误杀什么

STRICT + 自动扫描的盲区，就是「白名单导致的线上兼容问题」：

| 场景 | 为什么扫描不到 | 处理 |
| --- | --- | --- |
| 接口声明 `BaseResult`，实际返回 `SubResult` | 只看 `BaseResult`，子类是运行时类型 | 把 `SubResult` 加入 allowlist，或契约改具体类型 |
| `Map<String,Object>` 的值 / `List<Foo>` 的元素是子类 | 只看 `Map`/`Object`/`Foo` | 避免该写法；必须用时把可能类加入 allowlist |
| 泛化调用（`GenericService`） | 参数是 `Map`，具体类运行时才出现 | 单独评估，allowlist 覆盖所有被调 DTO |
| 第三方库类型 / 反射代理 | 不在签名里、包名不在信任前缀、类名带 `$` | 加 allowlist 或放宽 `trust-serialize-class-level`；避免在 DTO 放代理对象 |

**排障顺序**：看异常 message 里的类名 → QOS `serializeWarnedClasses` → 确认「没扫描到」还是「被 deny」→ 加 allowlist（精确类名优先，包前缀慎用）→ 灰度验证 → 再收紧。不要一上来把级别改成 DISABLE，那等于把 CVE 防线关掉。

---

## 7. 序列化与接口演进

### 7.1 兼容规则总表

| 变更 | Hessian2 | Fastjson2 | Protobuf | 建议 |
| --- | --- | --- | --- | --- |
| 新增字段 | 兼容 | 兼容（默认值不写） | 兼容（新编号） | 先加字段，后使用 |
| 删除字段 | 兼容（旧值忽略） | 兼容 | 必须 `reserved` 编号 | 先停用，再删；编号永不复用 |
| 改字段名 | 不兼容 | 不兼容 | 等价于删+加 | 新增字段 + 双写迁移 |
| 改字段类型 | 不兼容 | 可能兼容（JSON 宽松） | 仅特定 wire-compatible 组合 | 新增字段，不要原地改 |
| 新增枚举常量 | 新→旧不兼容 | 新→旧不兼容 | 旧端忽略未知值（proto3） | 先升级读端 |
| 删除/改名枚举 | 不兼容 | 不兼容 | 不兼容 | 保留常量 |
| 新增方法参数 | 不兼容 | 不兼容 | 不兼容（request message 变更） | 新增方法/新版本接口 |
| 方法重载 | 支持 | 支持 | 不支持 | 跨语言契约避免重载 |

### 7.2 发布顺序：三条铁律

1. **先加字段，后使用**：提供者先发布「多一个字段」的版本，旧消费者忽略；确认消费者升级后再依赖该字段。
2. **新增能力先提供者、后消费者；删除能力先消费者、后提供者**：新字段/新枚举值由提供者产生，消费者必须先能读；删除字段则先让消费者停止依赖。
3. **序列化切换用 `prefer-serialization` 做双向兼容**：提供者先配 `prefer-serialization=新,旧` + `serialization=旧`，新消费者可选新协议、老消费者仍用旧协议；全集群升级后再删 `prefer-serialization`。

```text
阶段 1：Provider 3.3，prefer-serialization=fastjson2,hessian2，serialization=hessian2
        → 支持 fastjson2 的 Consumer（3.2+ 默认自带 fastjson2）选 fastjson2；
          不含 fastjson2 扩展的 Consumer（如 3.1-）按 serialization 回退 hessian2
阶段 2：全部 Consumer 升到 3.3（或至少都支持 fastjson2）
阶段 3：删除 prefer-serialization，统一 hessian2（或反过来统一 fastjson2）
```

`prefer-serialization` 只解决「双端都支持多种协议」；3.2 消费者本身支持 fastjson2，也会选 fastjson2；只有不含 fastjson2 扩展的消费者（3.1 及以下，或排除了该依赖）才回退 `serialization`，不会失败。真正的风险是「老消费者含 fastjson2 但版本有 bug」——灰度要按消费者版本分批。

### 7.3 3.2 升 3.3 的序列化迁移

官方最佳实践：
- **3.2.x → 3.3.x**：升级期间配 `prefer-serialization=fastjson2,hessian2`，全集群升级完再删除，回到 hessian2。
- **3.1.x 及以下 → 3.3.x**：不需要配，但避免「升 Dubbo 的同时升 JDK 17+」；必须升 JDK 时先把 hessian-lite 升到 4.0.x（即先升 3.3）。
- **3.3 Consumer ↔ 3.2 Provider**：默认走 3.2 的 fastjson2 优先，无兼容问题。
- **3.2 Consumer ↔ 3.3 Provider**：默认走 3.3 的 hessian2 优先；3.2 消费者带的 hessian-lite 较旧，JDK 17+ 下可能出问题——这正是要配 `prefer-serialization=fastjson2,hessian2` 的原因。

**实测补充**：JDK 23 + `hessian-lite 3.2.13` 跑 `BigInteger` 直接抛 `InaccessibleObjectException`；加 `--add-opens java.base/java.math=ALL-UNNAMED` 后可往返。这说明「3.2 + JDK 17+」不是理论风险，而是可复现的运行时错误。

### 7.4 跨版本联调方法

**跨版本联调**：① 消费者 `setUrl("dubbo://ip:port")` 直连单个提供者，验证双端序列化/协议是否匹配；② 同时起旧/新 Provider，分别验证新→旧、旧→新的字段/枚举兼容；③ 把旧版本产生的字节流存成 fixture，新版本反序列化断言（比跑一遍调用更严格）；④ 用 QOS `ls` 看 URL 的 `serialization`/`prefer.serialization`、`serializeCheckStatus` 看白名单是否真的生效。单元测试里「同进程序列化再反序列化」验证不了跨版本——类定义是同一份，必须用旧字节或两个进程。

---

## 8. 性能与体积优化

### 8.1 成本模型

| 成本项 | Hessian2 | Fastjson2 | Kryo | Protobuf |
| --- | --- | --- | --- | --- |
| 类元数据/字段名 | 每流一次类名 + 字段名 | 类名 + 符号化字段名 | 注册后仅 ID | 无（schema 外置） |
| 反射/生成代码 | 反射字段读写 | 生成式 reader/writer | 生成式/反射 | 生成代码 |
| 对象图 | 引用表 | `ReferenceDetection` | `setReferences(true)` | 无（树形） |
| 典型瓶颈 | 大对象字段名、异常栈 | 类名/`@type`、大 Map | 未注册类的类名 | 编解码 CPU 很低 |

内网 RTT 为 ms 级时，序列化差异通常是几十 µs 到几百 µs；只有「大 payload、高 QPS、深嵌套、异常率高」时才成为主成本。**先量再换**：用 JFR/async-profiler 看 `Hessian2Output#writeObject`/`JSONB.toBytes` 占比，再决定是否引入 IDL 或换序列化。

### 8.2 优化清单

**优化清单**：缩小 DTO（只传必要字段，体积/CPU 线性下降）；避免深嵌套/大集合；避免 `Map<String,Object>`（减少类名/多态开销与白名单问题）；`transient` 排除派生字段；批量接口 + 分页摊薄 RTT/头开销（单包不能超 payload）；异常降噪，避免 stackTrace 放大；换 Protobuf（体积/跨语言/安全三赢，代价是 IDL/生成代码）；Triple 压缩（大 payload 带宽下降，CPU 换带宽）。

### 8.3 压缩：dubbo 协议没有内置钩子

3.2.6 源码里，压缩 SPI `Compressor`/`DeCompressor` 位于 `org.apache.dubbo.rpc.protocol.tri.compressor`，由 `RequestMetadata`/`TriDecoder` 使用；dubbo 协议的 `ExchangeCodec` 只做序列化 + `checkPayload`，**没有内置压缩**。想在 dubbo 协议上压缩，只能在自定义 `Serialization` 的 `ObjectOutput` 里包一层 `GZIPOutputStream`，或在 Filter 里对特定字段压缩。压缩对「已压缩/随机」数据收益低，对文本/JSON 收益高；先确认瓶颈是带宽还是 CPU。

### 8.4 payload 上限与拆包

`payload` 默认 8MB（`Constants.DEFAULT_PAYLOAD = 8 * 1024 * 1024`），是**单条消息**的上限，不是连接上限。超限时：编码请求/响应时 `AbstractCodec#checkPayload` 抛 `ExceedPayloadLimitException`（继承 `IOException`），日志 `Data length too large: N, max payload: M`；提供端编码响应超限时，`ExchangeCodec#encodeResponse` 捕获后回 `Response.SERIALIZATION_ERROR`（25）；消费端解码响应超限时 `finishRespWhenOverPayload` 构造 `Response.CLIENT_ERROR`（90）；提供端解码请求超限时 `DecodeableRpcInvocation#checkPayload` 抛 `ExceedPayloadLimitException`。调大之前问三个问题：有没有鉴权？有没有限流？单连接会不会被一个大包堵住？三个都是「否」时，调大等于放大 DoS 面。

---

## 9. 自定义序列化扩展

### 9.1 三件套与 SPI 文件

要新增一种序列化：
1. 实现 `Serialization`：`getContentTypeId()`（1~31，且不与内置冲突）、`getContentType()`、`serialize(URL, OutputStream)`、`deserialize(URL, InputStream)`；
2. 实现 `ObjectOutput`/`ObjectInput`（或复用某个库的流适配器）；
3. 在 `META-INF/dubbo/org.apache.dubbo.common.serialize.Serialization` 注册 `名字=实现类`，然后 `dubbo.protocol.serialization=名字`。

**边界**：`getContentTypeId` 必须 ≤31（协议头只有 5 bit，`SERIALIZATION_MASK=0x1f`）；`CodecSupport` 启动时若发现重复 ID，会打 `has duplicate id ... ignore this Serialization extension` 并忽略后注册的。双端都必须有该扩展 jar，否则对端报 `Unrecognized serialize type from consumer: X`。

### 9.2 一个可运行的骨架（Jackson 版）

> 按 3.2.6 的接口签名编写，用 Jackson 做对象编解码，需要 `jackson-databind`；该骨架已在 JDK 23 + Jackson 2.15 上编译并往返通过。

```java
public class JsonSerialization implements Serialization {
    private static final ObjectMapper MAPPER = new ObjectMapper()
            .registerModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);

    @Override public byte getContentTypeId() { return 30; }   // 自定义，避开内置 ID
    @Override public String getContentType() { return "application/x-json"; }
    @Override public ObjectOutput serialize(URL url, OutputStream out) { return new JsonObjectOutput(out); }
    @Override public ObjectInput deserialize(URL url, InputStream in) { return new JsonObjectInput(in); }

    // DataOutputStream 已实现 writeInt/Long/Float/Double/UTF，需补 byte/short 的窄化重载
    static class JsonObjectOutput extends DataOutputStream implements ObjectOutput {
        JsonObjectOutput(OutputStream out) { super(out); }

        @Override public void writeObject(Object obj) throws IOException {
            byte[] bytes = MAPPER.writeValueAsBytes(obj);
            writeInt(bytes.length);               // 长度前缀：否则不知道对象到哪里结束
            write(bytes);
        }
        @Override public void writeBool(boolean v) throws IOException { writeBoolean(v); }
        @Override public void writeByte(byte v) throws IOException { writeByte((int) v); }
        @Override public void writeShort(short v) throws IOException { writeShort((int) v); }
        @Override public void writeBytes(byte[] b) throws IOException { writeInt(b.length); write(b); }
        @Override public void writeBytes(byte[] b, int off, int len) throws IOException { writeInt(len); write(b, off, len); }
        @Override public void flushBuffer() throws IOException { flush(); }
    }

    static class JsonObjectInput extends DataInputStream implements ObjectInput {
        JsonObjectInput(InputStream in) { super(in); }

        @Override public Object readObject() throws IOException { return readObject(Object.class); }
        @Override public <T> T readObject(Class<T> cls) throws IOException {
            byte[] bytes = new byte[readInt()];
            readFully(bytes);
            return MAPPER.readValue(bytes, cls);
        }
        @Override public <T> T readObject(Class<T> cls, Type type) throws IOException { return readObject(cls); }
        @Override public boolean readBool() throws IOException { return readBoolean(); }
        @Override public byte[] readBytes() throws IOException { byte[] b = new byte[readInt()]; readFully(b); return b; }
    }
}
```

```text
# src/main/resources/META-INF/dubbo/org.apache.dubbo.common.serialize.Serialization
myjson=com.example.serialize.JsonSerialization
```

**注意点**：JSON 默认不写类型，`Object`/接口字段会还原成 `LinkedHashMap`；要支持多态必须开 Jackson 的 `activateDefaultTyping`，但那会引入 autoType 风险——**自定义序列化不会自动接入 Dubbo 的 `SerializeSecurityManager`**（官方类检查只覆盖 Hessian2/Fastjson2/泛化调用），安全要自己做。长度前缀是必须的：Hessian2 靠自描述标签，Protobuf 靠 wire type，JSON 文本必须自己加长度。`getContentTypeId` 一旦发布就是协议的一部分，不要改。

---

## 10. 边界：四条硬约束

### 10.1 Hessian2 的跨语言不可用

报文带 Java 类名/字段名，非 Java 端只能读成 Map/List；`java.time` Handle、异常栈、`writeReplace` 等 Java 语义无法映射。**Hessian2 只适合「双端 Java + jar 共享契约」**；对外 API、多语言团队、浏览器直连都不要用。

### 10.2 Protobuf 需要 IDL 与生成代码

强契约来自 `.proto` + 代码生成，代价是工具链/学习成本；方法重载、泛型、多入参、`null`、抽象类型都不支持；动态类型要用 `Any`/`Struct`；字段编号不能复用，删除要 `reserved`。跨语言、强契约、流式 → 值得；纯 Java 内部、契约频繁变 → 先别上。

### 10.3 Kryo 对类结构的强依赖

注册顺序/字段顺序/类结构都是隐式契约；Dubbo 默认工厂没开 `CompatibleFieldSerializer`，加字段/改字段容易断；且不走 Dubbo 类检查，安全要自建。适合「内部、可控、追求极致性能」，不适合对外契约和长期演进的核心服务。

### 10.4 白名单导致的线上兼容问题

STRICT + 自动扫描的盲区会误杀「运行时子类、`Map<String,Object>` 的值、泛化调用参数、第三方类型、代理类」。典型报错：

```text
[Serialization Security] Serialized class com.example.SubResult is not in allow list.
Current mode is `STRICT`, will disallow to deserialize it by default.
Please add it into security/serialize.allowlist or follow FAQ to configure it.
```

处理：先 WARN 收集，再补 allowlist，再 STRICT；不要用 DISABLE 换兼容。白名单不是「配一次就完」的静态配置，而是随契约演进持续维护的资产。

### 10.5 版本矩阵与升级路径

2.7.x：hessian2、安全机制不完整，尽快升级并避开已知 CVE；3.0/3.1：hessian2、3.1.6 起完整类检查且默认 WARN，升 3.3 时注意 JDK 17+；3.2：fastjson2、默认 STRICT，升 3.3 配 `prefer-serialization=fastjson2,hessian2`；**3.3：hessian2、STRICT、hessian-lite 4.0.x，推荐基线，JDK 17/21 兼容**。

---

## 11. 高频追问集

**Q1：Dubbo 默认序列化是什么？**
3.3.x 默认 Hessian2；3.2.x 默认 Fastjson2（JSONB）；3.1.x 及以下默认 Hessian2。Triple IDL 走 Protobuf wire，Java 接口 Wrapper 模式沿用上面的默认。一定要带版本，单说「Hessian2」在 3.2 上就是错的。

**Q2：Hessian2 怎么处理循环引用？**
写端 `Hessian2Output` 用 `IdentityIntMap _refs` 登记对象身份，第二次遇到同一实例（`==`）只写 `BC_REF` + refId；读端 `Hessian2Input` 用 `ArrayList _refs` 按 id 取回已创建实例，所以 `n.next == n` 成立。引用表 per-stream，`cleanup()` 清空；它只解决重复，不限制嵌套深度。

**Q3：为什么不用 JDK 序列化？**
安全（任意 `Serializable` + gadget 链）、兼容（`serialVersionUID`/字段变更易断）、体积/性能（类描述冗余）、跨语言（只有 Java 能读）。3.3 起默认支持列表里已经没有 JDK 序列化。

**Q4：序列化不一致报什么错？**
对端不认识 ID：`Unrecognized serialize type from consumer: X`；服务端不允许：`Unexpected serialization id:X received from network...`；名字校验失败：`Unexpected serialization type:xxx received from network...`；类不匹配：Fastjson2 `deserialize failed. expected class: X but actual class: Y`、Hessian2 `HessianFieldException: ... cannot be assigned to 'int'`；白名单：`[Serialization Security] ... is not in allow list`；超包：`Data length too large: N, max payload: M`。

**Q5：如何防反序列化漏洞？**
升 3.3（hessian-lite 4.0.x）；STRICT + 自动扫描 + 显式 allowlist；契约不用 `Object`/`Map<String,Object>`/多态；禁用 JDK 序列化；对外用 Triple IDL；端口不暴露公网 + 鉴权/限流；不把不可信对象 `toString()` 进日志。

**Q6：Hessian2 为什么 Java 友好、跨语言差？**
Java 友好：不需要 IDL/注解、写类名支持多态、引用表处理对象图、覆盖集合/枚举/异常/`java.time`。跨语言差：契约是 Java 类而不是 schema、多态依赖 Java 类名、`transient`/`readResolve` 等语义泄漏、非 Java 实现通常只覆盖基础类型。

**Q7：`List<Foo>` 反序列化后元素类型还在吗？**
通常元素是 `Foo`，因为 Hessian2 给每个元素写了运行时类名；但 Dubbo 的 `readObject(Class, Type)` **忽略 `Type`**，泛型信息从不参与反序列化。空列表无法携带元素类型；`Object`/接口字段会还原成写端运行时类。

**Q8：加字段、改字段、加枚举的兼容性？**
按字段名匹配：加字段双向兼容；删字段读端跳过；改名/改类型不兼容；`serialVersionUID` 不参与。枚举写 `name`：新增常量对旧读端不兼容，删除/改名对历史数据不兼容；顺序调整兼容。

**Q9：Kryo 为什么要注册类？线程安全吗？**
注册后用紧凑 ID 代替完整类名，省体积/提速；未注册类仍可写但带类名，且可实例化任意类。Kryo 不是线程安全的，Dubbo 用 `ThreadLocalKryoFactory`/池保证每线程一个；业务类通过 `SerializationOptimizer` + `optimizer` 注册。

**Q10：3.2 升 3.3 序列化怎么平滑迁移？**
升级期间配 `prefer-serialization=fastjson2,hessian2`，全集群升完后删掉回到 hessian2；3.1 及以下升级不用配，但避免与 JDK 17+ 同时升。

**Q11：Triple 默认就是 Protobuf 吗？**
不是。只有 `.proto` 生成的 IDL 消息走 protobuf wire；Java 接口 Wrapper 模式的参数仍按 `UrlUtils.serializationOrDefault` 选（3.3 默认 hessian2，3.2 默认 fastjson2），只是包在 `TripleRequestWrapper` 里。

---

## 12. 参考资料

**官方文档**
- 序列化安全总览：<https://dubbo.apache.org/zh-cn/overview/notices/serialization/>
- 类检查机制（STRICT/WARN/DISABLE、allowlist、QOS 审计）：<https://dubbo.apache.org/en/overview/mannual/java-sdk/tasks/security/class-check/>
- 3.1 升级 3.2（默认切 fastjson2）：<https://dubbo.apache.org/en/overview/mannual/java-sdk/reference-manual/upgrades-and-compatibility/version/3.1-to-3.2-compatibility-guide/>
- 3.2 升级 3.3（默认切回 hessian2、hessian-lite 4.0.x）：<https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/upgrades-and-compatibility/version/3.2-to-3.3-compatibility-guide/>
- 序列化协议无损升级（`prefer-serialization`）：<https://dubbo.apache.org/en/overview/mannual/java-sdk/reference-manual/serialization/serialization-upgrade/>
- Dubbo 3.3 源码：<https://github.com/apache/dubbo/tree/3.3>

**CVE**
- [CVE-2019-17564](https://nvd.nist.gov/vuln/detail/CVE-2019-17564)：HTTP remoting 反序列化，修复 2.7.5
- [CVE-2020-1948](https://nvd.nist.gov/vuln/detail/CVE-2020-1948)：Provider 参数反序列化，修复 2.7.7
- [CVE-2021-43297](https://nvd.nist.gov/vuln/detail/CVE-2021-43297)：hessian-lite ≤3.2.11 异常日志触发 `toString`，修复 2.6.12/2.7.15/3.0.5

**源码锚点**（除注明外按 3.2.6 逐行核对）
- 编解码与 SPI：`Serialization`、`ObjectInput#readObject(Class, Type)`、`ExchangeCodec#encodeRequest`（241/269/284 行）、`DubboCodec#encodeRequestData`、`DecodeableRpcInvocation#decode`
- Hessian2：`Hessian2ObjectInput#readObject(Class, Type)`（忽略 Type，113~118 行）、`Hessian2SerializerFactory`、`JavaSerializer`（85~112 行）、`JavaDeserializer#getFieldMap`（324~336 行）、`Hessian2Output#addRef`（1219~1229 行）、`BigIntegerDeserializer`
- 安全：`DefaultSerializeClassChecker#loadClass0`、`SerializeSecurityManager`、`AllowClassNotifyListener.DEFAULT_STATUS`、`SerializeSecurityConfigurator#refreshStatus/registerInterface`、`PermittedSerializationKeeper`
- 其他实现：`FastJson2ObjectOutput#writeObject`、`Fastjson2SecurityManager.Handler#apply`、`AbstractKryoFactory#create`、`CompatibleKryo#getDefaultSerializer`、`ReflectionPackableMethod#init`、`WrapRequestPack#pack`

**未核验项**：3.3 的 `DefaultSerializeClassChecker`/`SerializeSecurityConfigurator` 与 3.2.6 的逐行差异（3.3 只核对了 `PreferSerializationProviderImpl` 与 `AllowClassNotifyListener.DEFAULT_STATUS`）；3.3 的 Triple 压缩与 `FastJson2ObjectOutput` features。实测环境 JDK 23 + `hessian-lite 3.2.13`，JDK 17/21 未逐一复现。

**兄弟专题**：[架构与核心模型](architecture-and-core-model.md)、[SPI 与扩展机制](spi-and-extension.md)、[服务暴露与引用](service-export-and-reference.md)、[协议、传输与线程模型](protocol-transport-and-thread-model.md)、[Triple 与跨语言](triple-and-cross-language.md)、[注册中心与服务发现](registry-and-service-discovery.md)、[集群、路由与负载均衡](cluster-routing-and-load-balancing.md)、[治理与可靠性](governance-and-reliability.md)、[可观测性与运维调优](observability-ops-and-tuning.md)、[生态演进与选型](ecosystem-evolution-and-selection.md)

---

## 附：一页速记

1. `Serialization` 是对象↔字节策略，`ObjectInput/Output` 是读写面，`Codec2` 是消息↔字节缓冲；协议头低 5 位（`SERIALIZATION_MASK=0x1f`）放序列化 ID。
2. dubbo 协议一次请求：每个参数 1 次、附件 1 次、返回值/异常 1 次；重试按次数翻倍；异常栈会放大报文。
3. 默认值时间线：3.1- → hessian2；3.2 → fastjson2（JSONB）；**3.3 → hessian2**。Triple IDL 才是 protobuf。
4. Hessian2 自描述：类名 + 字段名 + 类型标签，类定义每流一次；引用表（写 `IdentityIntMap`、读 `ArrayList`，`BC_REF`）解决循环/重复，per-stream 且不限制深度。
5. 字段按名匹配：加字段兼容、删字段跳过、改名/改类型不兼容；`serialVersionUID` 不参与。
6. 九个坑：BigDecimal scale/BigInteger JDK17+、java.time、枚举 name、泛型 Type 被忽略、字段演进、null/不可变集合、深链/大包、父子同名字段、非 Serializable。
7. 跨语言 → Protobuf + Triple IDL；Java 存量 → Hessian2（3.3）；追性能 → Kryo（注册 + 自建安全）；JDK 序列化禁用。
8. Fastjson2 = JSONB + `WriteClassName` + `ReferenceDetection`；autoType 走 `Fastjson2SecurityManager`。Kryo 非线程安全，靠 ThreadLocal/池，类注册是契约。
9. 反序列化 RCE = 可控类名 + gadget + 回调（`hashCode`/`readResolve`/`toString`）；CVE-2019-17564、CVE-2020-1948、CVE-2021-43297。
10. 3.2 起默认 STRICT；`SerializeSecurityManager` + `DefaultSerializeClassChecker`（哈希前缀）+ `Fastjson2SecurityManager` + `PermittedSerializationKeeper`。
11. 白名单先 WARN 收集、再 STRICT；自动扫描只覆盖签名可见类型，运行时子类/`Map<String,Object>`/泛化调用要手写 allowlist。
12. 3.2→3.3：`prefer-serialization=fastjson2,hessian2` 过渡，全集群升级后删除；3.1-→3.3 不必配，但别和 JDK 17+ 同时升。契约演进只加不改、先提供者后消费者、枚举先升读端。

> 一句话：**Hessian2 的「透明」是用「双端 Java 类结构必须一致」换来的；序列化的选型不是在选一个更快的库，而是在选你愿意把哪一部分契约（类、schema、还是注册表）交给谁来维护。**
