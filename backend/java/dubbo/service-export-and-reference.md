# 服务暴露与服务引用：从注解到代理，Dubbo 如何把接口变成远程调用

> 一句话概括：服务暴露是「把实现类包装成 Invoker，挂到端口上，再把地址写进注册中心」，服务引用是「拿到地址，把地址包装成 Invoker，再用动态代理伪装成接口」；两条流水线只在一个坐标上相交——`group/interface:version` 组成的 serviceKey。

预计阅读时间：大约 80 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x** 为基线（最新 3.3.7）。逐行核对基于本地 3.2.6 源码树，3.3 差异单独注明。源码锚点写成 `类名#方法名`，未核验项另注。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.3、3.1、4.1、6.1、11.1 | 注解怎么写、怎么暴露、引用为什么是代理、注入为 null 怎么查 |
| 中级（1~3 年） | 2.4、3.2~3.5、4.2~4.5、5、6.2~6.6、7 | BeanDefinition 注册链、export/refer 逐跳、injvm 判定、包装链 |
| 高级（3 年+） | 3.4~3.6、4.6~4.7、5.3~5.4、7.1、8、12 | 懒代理与生命周期、部分成功、包装顺序、契约、停机 |
| 选型/架构 | 2.4、8、9.2、10.3、11、12 | 接入方式取舍、契约治理、泛化/stub/mock 边界 |

目录：1 两条流水线 · 2 三种接入方式 · 3 Spring 集成 · 4 服务暴露 · 5 injvm · 6 服务引用 · 7 包装链 · 8 契约 · 9 泛化 · 10 stub/mock · 11 常见坑 · 12 边界 · 13 追问 · 14 参考

---

## 1. 先把两条流水线对齐

先看 2.7 与 3.x 在暴露/引用入口上的关键差异（细节随文展开）：

| 维度 | 2.7 | 3.x（含 3.3） |
| --- | --- | --- |
| 注解 | `@Service` / `@Reference` | `@DubboService` / `@DubboReference`（旧注解兼容） |
| 暴露入口 | `export()` 一次完成导出与注册 | `export(RegisterTypeEnum)` + `register(boolean)` 可分阶段 |
| 引用实现 | `ReferenceConfig` 直接 `createProxy` | `ReferenceBean` 给懒代理；默认 `init=true` 由 deployer 启动期初始化，`init=false`/`lazy=true` 才推迟到首次调用 |
| yml 绑定 | 配置类导入后 `RelaxedDataBinder` 绑定 | Registrar 只初始化；绑定交给 Boot 的 `BinderDubboConfigBinder` |
| 本地调用 | `InjvmProtocol` 在引用期决定 | 无注册中心：`shouldJvmRefer`/`isInjvmRefer` 引用期判定；有注册中心：`ScopeClusterInvoker` 调用期判定（3.2 起默认启用） |

本地调用判定分两条路径：无注册中心在引用期，有注册中心在调用期；第 5 章展开。

**结论**：暴露端写「serviceKey → 地址」并在本进程留下 `exporterMap`；引用端读地址并生成代理。两侧对象镜像：

| 环节 | 暴露端 | 引用端 |
| --- | --- | --- |
| 配置对象 | `ServiceConfig` / `ServiceBean` | `ReferenceConfig` / `ReferenceBean` |
| 领域模型 | `ProviderModel` | `ConsumerModel` |
| 代理工厂 | `ProxyFactory#getInvoker`：实现类 → Invoker | `ProxyFactory#getProxy`：Invoker → 代理 |
| 协议动作 | `Protocol#export` | `Protocol#refer` |
| 产物 | `Exporter`（可反注册、可寻址） | `Invoker`（可调用） |
| 注册中心 | register（写地址） | subscribe（读地址） |
| 治理入口 | URL + Filter（PROVIDER） | URL + Cluster/Router/Filter（CONSUMER） |

三个必须记住的细节：

1. **`exporterMap` 是服务端寻址表**：请求到达后 `DubboProtocol#getInvoker` 用 `serviceKey` 反查，查不到就是 `Not found exported service`。「注册中心有地址」不等于「本机真有服务」。
2. **Cluster 可能不止一层**：注册中心路径下 `RegistryProtocol` 先为每个 provider 生成 Invoker，再 `Cluster#join`；多注册中心再套 `ZoneAwareCluster`。
3. **失败点分侧**：`check=true` 的失败在引用端；端口、注册失败在暴露端；「有地址但调不通」多半是 serviceKey 不一致。

---

## 2. 三种接入方式与选型

### 2.1 注解方式（Boot 主流）

依赖 `org.apache.dubbo:dubbo-spring-boot-starter:3.3.7`。

```java
@DubboService(version = "1.0.0", group = "order", timeout = 3000, retries = 0)
public class OrderServiceImpl implements OrderService {
    public OrderDTO findById(long id) { return new OrderDTO(id, "order-" + id); }
}
```

```yaml
dubbo:
  application: { name: demo-provider }
  registry:    { address: nacos://127.0.0.1:8848 }
  protocol:    { name: dubbo, port: 20880 }
  scan:        { base-packages: com.example.order }   # 只服务 @DubboService 扫描
```

```java
@Service
public class OrderFacade {
    @DubboReference(version = "1.0.0", group = "order", check = false, timeout = 1000)
    private OrderService orderService;
    public OrderDTO query(long id) { return orderService.findById(id); }
}
```

**闭环判据**：provider 日志出现 `Export dubbo service ... to url dubbo://...`，consumer 出现 `Refer dubbo service ...`，调用返回 `order-1`。

### 2.2 XML 方式

```xml
<dubbo:application name="demo-provider"/>
<dubbo:registry address="nacos://127.0.0.1:8848"/>
<dubbo:protocol name="dubbo" port="20880"/>
<bean id="orderServiceImpl" class="com.example.order.OrderServiceImpl"/>
<dubbo:service interface="com.example.order.OrderService" ref="orderServiceImpl"
               version="1.0.0" group="order"/>
<dubbo:reference id="orderService" interface="com.example.order.OrderService"
                 version="1.0.0" group="order" check="false"/>
```

`DubboNamespaceHandler` 把 `<dubbo:service>` 解析成 `ServiceBean` 定义，`<dubbo:reference>` 解析成 `ReferenceBean` 定义。**XML 与注解最终落到同一对 Config 类**，只是「谁创建 BeanDefinition」不同；混用时需加 `<dubbo:annotation package="..."/>`。优点是配置外置；缺点是弱类型、IDE 支持弱。

### 2.3 API 编程式

```java
// 提供方进程
ServiceConfig<OrderService> service = new ServiceConfig<>();
service.setInterface(OrderService.class);
service.setRef(new OrderServiceImpl());
service.setVersion("1.0.0");
service.setProtocol(new ProtocolConfig("dubbo", 20880));
service.setRegistry(new RegistryConfig("nacos://127.0.0.1:8848"));
DubboBootstrap.getInstance().application(new ApplicationConfig("demo-provider"))
        .service(service).start();
```

```java
// 消费方进程（另一个 JVM）
ReferenceConfig<OrderService> reference = new ReferenceConfig<>();
reference.setInterface(OrderService.class);
reference.setVersion("1.0.0");
reference.setCheck(false);
// reference.setUrl("dubbo://127.0.0.1:20880");   // 直连，绕过注册中心
DubboBootstrap.getInstance().application(new ApplicationConfig("demo-consumer"))
        .registry(new RegistryConfig("nacos://127.0.0.1:8848"))
        .reference(reference).start();
OrderService orderService = reference.get();
```

**边界**：API 不经过 Spring；ReferenceConfig 必须 `destroy()`。`DubboBootstrap.getInstance()` 是默认 ApplicationModel 的 JVM 单例，同 JVM 两套需 `newInstance(new FrameworkModel())`/独立 FrameworkModel，否则应用名/端口/注册中心互污染。

### 2.4 对比、属性与优先级

| 维度 | 注解 | XML | API |
| --- | --- | --- | --- |
| 配置外置 | yml / 配置中心 | 天然外置 | 自己读配置 |
| 类型安全 | 较好 | 弱（字符串） | 最好 |
| 运行期动态性 | 启动期固定 | 启动期固定 | **可创建/销毁** |
| 典型场景 | 业务服务 | 老系统、运维改配置 | 测试、网关、插件化 |

**选型**：常规业务用注解 + yml；需要不改包调超时/重试用 XML 或配置中心；网关泛化、点对点测试、动态编排用 API；同一服务不要混用两种声明方式。

| 属性 | 作用 | 备注 |
| --- | --- | --- |
| `interfaceClass` / `interfaceName` | 服务接口 | 泛化只能靠 `interfaceName` |
| `version` / `group` | 版本 / 分组 | 进入 serviceKey |
| `timeout` / `retries` | 超时 / 重试次数 | `retries` 不含首次，默认 2 |
| `check` / `init` | 启动检查 / 启动即初始化 | `check` 默认 true |
| `protocol` / `registry` | 指定协议 / 注册中心 | 按 id 引用 |
| `mock` / `stub` | 本地伪装 / 本地存根 | 消费端常用 |
| `url` / `methods` | 直连 / 方法级配置 | 方法级优先 |
| `async` / `injvm` | 异步 / 本地调用 | `injvm` 默认 true，3.x 已 `@Deprecated`；优先 `scope=local/remote` |

两个误区：`generic=true` 在 3.x 已废弃（按注入类型判断）；`retries=2` 是「最多 3 次」。

**优先级**（高 → 低，`Environment#getPrefixedConfiguration`）：系统属性/环境变量 > 外部化配置（配置中心）> 应用/模块配置 > 实例/API/注解/XML > 默认值；方法级参数在 URL 合并时优先；以 dump URL 为准。

```java
@DubboReference(timeout = 3000, methods = @Method(name = "findById", timeout = 500))
private OrderService orderService;   // findById 走 500ms，其余 3000ms
```

**边界**：方法级参数依赖 URL 的 `methods` 列表，`methods` 中没有的方法名会被静默忽略。

---

## 3. Spring 集成：注解如何变成 BeanDefinition

### 3.1 参与者与时机

| 组件 | 时机 | 做的事 |
| --- | --- | --- |
| `DubboAutoConfiguration` | Boot 自动装配 | 条件开启；`@EnableDubboConfig`；注册扫描器 |
| `DubboComponentScanRegistrar` | 解析 `@EnableDubbo` | 初始化基础设施；注册 `ServiceAnnotationPostProcessor` |
| `ServiceAnnotationPostProcessor` | BeanDefinition 注册期 | 扫描 `@DubboService`，注册 `ServiceBean` 定义 |
| `ReferenceAnnotationBeanPostProcessor` | BeanFactory 后处理 + 注入 | 为每个 `@DubboReference` 注册 `ReferenceBean` 定义并注入 |
| `ReferenceBean` | 单例创建期 | 建懒代理；默认 `init=true` 由 deployer 启动期初始化 ReferenceConfig，`init=false`/`lazy=true` 才推迟到首次调用 |
| `ServiceBean` | 单例创建期 | `afterPropertiesSet` 只登记到 `ConfigManager` |
| `DubboDeployApplicationListener` | `ContextRefreshedEvent` | `deployer.start()`：暴露、引用、check、注册 |

**记忆**：`@DubboService` 走「扫描 → ServiceBean 定义」；`@DubboReference` 走「后处理器 → ReferenceBean 定义 → 懒代理注入」；网络副作用都推迟到 `ContextRefreshedEvent`。

### 3.2 入口与提供方扫描

```java
// DubboComponentScanRegistrar#registerBeanDefinitions（3.2.6，简化）
DubboSpringInitializer.initialize(registry);
registerServiceAnnotationPostProcessor(getPackagesToScan(importingClassMetadata), registry);
```

包解析顺序：`@DubboComponentScan` 的 `basePackages/basePackageClasses/value` → `@EnableDubbo.scanBasePackages/...` → **当前配置类所在包**；Boot 场景按 `dubbo.scan.base-packages` 注册扫描器，`ServicePackagesHolder` 去重。

`buildServiceBeanDefinition` 用 `rootBeanDefinition(ServiceBean.class)` 建定义，把 `ref` 指向实现类 Bean（`addPropertyReference`），再写入 `interface`、`registryIds`、`protocolIds` 等属性。Bean 名由 `ServiceBeanNameBuilder` 生成（形如 `ServiceBean:com.example.OrderService:1.0.0:order`）。重复定义是**硬失败**：`registerServiceBeanDefinition` 发现同名且定义不同，打 `CONFIG_DUPLICATED_BEAN_DEFINITION` 后抛 `BeanDefinitionStoreException`。两个类实现同一接口、又没配不同 `group/version`，启动直接失败——这是「同接口多实现」最早期、最好排查的表现。

### 3.3 消费方：ReferenceAnnotationBeanPostProcessor

`postProcessBeanFactory` 阶段遍历所有 Bean 定义，找到字段/方法上的 `@DubboReference`，为每个注入点注册一个 `ReferenceBean` 定义：

`registerReferenceBean` 用 `RootBeanDefinition` 指定 `ReferenceBean`，把注解属性写入 `REFERENCE_PROPS`、接口类写入 `INTERFACE_CLASS`，再按字段名（或 `id`）注册。三个工程含义：

1. 注入点 = 一个 ReferenceBean 定义；同一接口不同 `group/version/timeout` 会生成多个，或按 `referenceKey` 复用；
2. 字段名与已有 Bean 冲突时自动改名 `xxx#2`；显式 `id` 则不能改名，直接抛 `BeanCreationException`；
3. 定义上挂 `decoratedDefinition`，让 Spring 按类型查找时看到**接口类型**，而不是 `FactoryBean` 类型。

注入时 `doGetInjectedBean` 直接 `getBean(referenceBeanName)`，拿到的就是 `ReferenceBean#getObject()` 的返回值——不是 `ReferenceConfig`，也不是 `Invoker`。

### 3.4 关键：注入的是「懒代理」

```java
// ReferenceBean#getObject / #getCallProxy（3.2.6，简化）
public T getObject() {
    if (lazyProxy == null) createLazyProxy();
    return (T) lazyProxy;
}
// 懒代理 target 解析（若 deployer 未提前初始化）：
if (referenceConfig == null) referenceBeanManager.initReferenceBean(this);
return referenceConfig.get();
```

`createLazyProxy` 生成 JDK/Javassist 代理，handler 为 `LazyTargetInvocationHandler`，target source 为 `DubboReferenceLazyInitTargetSource`。

**默认 `init=true` 不会等到首次调用**：deployer 在 `ContextRefreshedEvent` 的 `referServices` 里对 `shouldInit()` 为真的引用调 `referenceCache.get(rc, false)`，启动期就创建 `ReferenceConfig`、代理并订阅；`init=false`/`lazy=true` 才由首次调用触发。懒代理只解决注入时机，不是延迟所有引用。**「启动成功、首次调用才报 No provider」的主因是 `check=false`**：默认仍在启动期初始化，只跳过可用性检查。

**答案**：注入的是**代理**；代理的 `InvocationHandler` 里持有 `Invoker`（`InvokerInvocationHandler#invoker`），Invoker 从不暴露给业务代码。

### 3.5 yml 绑定：3.x 换了实现

**2.7**：`DubboConfigConfigurationRegistrar` 按 `multiple` 导入配置类，再由 `DubboConfigBindingRegistrar` 用 `RelaxedDataBinder` 绑定 `dubbo.*`。

**3.x**（3.2.6 与 3.3 均已核对）：该 Registrar 只剩一行 `DubboSpringInitializer.initialize(registry)`，不再导入配置类。真正的绑定在 Boot starter：

| 组件 | 职责 |
| --- | --- |
| `DubboRelaxedBinding2AutoConfiguration` | 注册 `BinderDubboConfigBinder` 与 `dubboBasePackages` |
| `BinderDubboConfigBinder` | 用 Boot `Binder` 做松散绑定（`dubbo.registry.address` → `RegistryConfig#address`） |
| `DubboConfigurationProperties` | `@ConfigurationProperties("dubbo")`，聚合单例 Config 与 `Map<String, Config>` |
| `DubboConfigBeanInitializer` | 把绑定后的 Config 注册进 `ConfigManager`，`prepareReferenceBeans()` |

```yaml
dubbo:
  registry:    { address: nacos://127.0.0.1:8848 }        # 单例
  registries:  { backup: { address: zookeeper://... } }   # 多例
  protocol:    { name: dubbo, port: 20880 }
  protocols:   { tri: { name: tri, port: 50051 } }
```

**边界**：`dubbo.application.name` 没有 Map 形式；把 `dubbo.registries.address` 当单例写不会报错，只会「没绑定上」，最终表现为没有注册中心或用了默认值。

### 3.6 与 Spring 生命周期对照

**结论**：注解阶段（`invokeBeanFactoryPostProcessors`）只注册 `ServiceBean`/`ReferenceBean` 定义；`finishBeanFactoryInitialization` 创建 Config Bean 并注入懒代理；`ContextRefreshedEvent` 才 `deployer.start()`（export → refer → register → check）；`ContextClosedEvent` 触发 `unexportServices`。**Spring 启动成功 ≠ Dubbo 启动成功**。

---

## 4. 服务暴露全流程

### 4.1 暴露做了七件事

1. 合并并校验配置；2. 建 `ProviderModel`；3. 本地暴露 injvm；4. 远程暴露（URL → Invoker → Exporter → Server）；5. 注册；6. 发布完成信号；7. 保存 `Exporter`。**边界**：七件事不是事务，第 4 步成功、第 5 步失败会留下「端口已开、注册中心没有」的半成品。

### 4.2 时序

```mermaid
sequenceDiagram
    autonumber
    participant D as ModuleDeployer
    participant SC as ServiceConfig
    participant PF as ProxyFactory
    participant RP as RegistryProtocol
    participant DP as DubboProtocol
    participant REG as Registry

    D->>SC: export(registerType)
    SC->>SC: refresh() / checkAndUpdateSubConfigs()
    SC->>SC: init()：ServiceListener + ServiceMetadata
    alt delay > 0
        SC->>SC: doDelayExport() 延迟调度
    else
        SC->>SC: doExport() → doExportUrls()
    end
    SC->>SC: 注册 ServiceDescriptor、建 ProviderModel、loadRegistries()
    loop 每个 ProtocolConfig
        SC->>SC: buildAttributes() + buildUrl()
        SC->>SC: exportLocal()（injvm）
        SC->>PF: getInvoker(ref, interface, url)
        SC->>RP: export(registryURL + EXPORT_KEY)
        RP->>DP: doLocalExport → protocol.export(invoker)
        DP->>DP: openServer(url)
        RP->>REG: register(providerUrl)
        RP-->>SC: Exporter
    end
    SC->>SC: exported=true；ServiceListener / ServiceBeanExportedEvent
```

### 4.3 逐跳源码

| # | 锚点 | 关键动作 |
| --- | --- | --- |
| 1 | `ServiceConfig#export` | `exported` 短路；deployer `prepare/start`；`refresh`；`shouldExport`；`shouldDelay` |
| 2 | `ServiceConfig#checkAndUpdateSubConfigs` | 合并配置、`checkProtocol`、`checkRegistry`、接口/ref/stub/mock 校验 |
| 3 | `ServiceConfig#init` | 加载 `ServiceListener`；初始化 ServiceMetadata |
| 4 | `ServiceConfig#doExportUrls` | 注册 `ServiceDescriptor`；建 `ProviderModel`；`registerProvider`；`loadRegistries` |
| 5 | `ServiceConfig#buildAttributes` | 追加各级参数；生成 `methods` |
| 6 | `ServiceConfig#buildUrl` | 算 bind 与 registry 的 host/port；构造 `ServiceConfigURL` |
| 7 | `ServiceConfig#exportUrl` | `scope` 判定；`exportLocal`；`exportRemote` |
| 8 | `ServiceConfig#exportLocal` | `injvm://127.0.0.1:0`；`EXPORTER_LISTENER_KEY=injvm` |
| 9 | `ServiceConfig#exportRemote` | 遍历 registryURLs；`EXPORT_KEY`；`doExportUrl` |
| 10 | `ServiceConfig#doExportUrl` | `getInvoker`；`DelegateProviderMetaDataInvoker`；`protocolSPI.export` |
| 11 | `RegistryProtocol#export` | 订阅 override；`doLocalExport`；`register`；返回 `DestroyableExporter(ExporterChangeableWrapper)` |
| 12 | `RegistryProtocol#doLocalExport` | 按 `providerUrlKey + registryUrlKey` 复用本地导出 |
| 13 | `ProtocolFilterWrapper#export` | 非 registry URL：包 PROVIDER Filter 链 |
| 14 | `DubboProtocol#export` | 建 `DubboExporter`（构造器 `exporterMap.put`）；`openServer` |
| 15 | `DubboProtocol#openServer` | 按 `url.getAddress()` 复用 `serverMap` 中的 Server |
| 16 | `ServiceConfig#exported` | `exported=true`；应用级服务名映射；`onExported` |

`buildAttributes` 用 `AbstractConfig.appendParameters` 反射拍平各级 Config（application/provider/protocol/service/method），字段变成 URL query 参数；方法级参数 key 形如 `findById.timeout`。**「注解能配什么」等价于「Config 类有哪些可导出字段」**。

### 4.4 bind 地址、注册地址与多注册中心

`findConfiguredHosts` / `findConfiguredPort` 都区分「绑哪个」与「注册哪个」：`DUBBO_IP_TO_BIND` / `DUBBO_IP_TO_REGISTRY`、`DUBBO_PORT_TO_BIND` / `DUBBO_PORT_TO_REGISTRY`，默认 `hostToRegistry = hostToBind`。**边界**：只配 registry 不配 bind，K8s / 多网卡下会出现「注册地址可达但本机没监听」或反之；排障先对比 `bind.ip` 与注册中心地址。

| 组合 | 本地 Server | 注册动作 | Exporter |
| --- | --- | --- | --- |
| 1 协议 × 1 注册中心 | 1 个端口 | 1 次 | 1（+1 injvm） |
| 1 协议 × 2 注册中心 | **1 个端口** | 2 次 | 2 个注册句柄共享 1 个本地导出 |
| 2 协议 × 2 注册中心 | 2 个端口 | 4 次 | 4 个注册句柄 + 2 个本地导出 |

多注册中心不翻倍端口：`RegistryProtocol#doLocalExport` 用 `providerUrlKey` 与 `registryUrlKey` 两层 key 复用本地导出，每个注册中心只多一次 `register`。多注册中心不是「多活」——两个注册中心里是同一份地址。

### 4.5 延迟暴露与失败语义

`shouldDelay()` 只认 `delay > 0`，延迟的是**整个 doExport**：窗口内端口没开、注册中心没地址。`delay=-1` 是历史语义「等容器初始化完成」，3.x 由 deployer 时机满足。

| 配置 | 语义 |
| --- | --- |
| `delay=0` | 立即暴露 |
| `delay>0` | 延迟 N ms，等依赖就绪 |
| `delay=-1` | 等容器初始化（2.x 常见） |

**边界**：延迟期间 K8s readiness 可能已通过，流量打进来 `Connection refused`；延迟暴露失败只在调度线程打日志（`CONFIG_FAILED_EXPORT_SERVICE`），主启动仍会成功。

| 失败点 | 副作用 | 恢复 |
| --- | --- | --- |
| 配置校验 / buildUrl / getInvoker | 无网络副作用 | 修配置/重试 |
| `openServer` | 端口已绑定 | 换端口；重复 export 可能复用 Server |
| `register` | 本地已导出、注册中心无地址 | 可重试注册；`exported` 仍为 false |
| 第二个协议失败 / 监听器抛错 | 部分暴露；服务已可用 | 无自动回滚；监控日志 |

**关键**：`exported` 在 `doExportUrls` 全部完成后才置 true。中途失败后再次 `export()` 会重跑所有协议，**已成功的协议会被重复暴露**（`DubboExporter` 覆盖）。失败后重试前应先 `unexport`。

---

## 5. 本地暴露与 injvm

### 5.1 为什么本地暴露

`ServiceConfig#exportUrl` 先看 `scope`：`scope != none` 且 `scope != remote` 才 `exportLocal`；`scope != none` 且 `scope != local` 才 `exportRemote`。默认两者都做。`exportLocal` 把 URL 改成 `injvm://127.0.0.1:0`，并加 `EXPORTER_LISTENER_KEY=injvm` 后走 `doExportUrl`。

收益：省序列化、省网络 RTT、省线程池切换、支持同 JVM 事件回调。**边界**：本地调用会**掩盖远程问题**——序列化不兼容、DTO 不可序列化在本地全部正常，一上测试环境就炸。

### 5.2 三处判定

无注册中心时在**引用期**由 `shouldJvmRefer`/`isInjvmRefer` 决定；有注册中心时在**调用期**由 `ScopeClusterInvoker` 决定（3.2 起默认启用）。

| 位置 | 逻辑 |
| --- | --- |
| 暴露端 | `scope != none && scope != remote` 时 `exportLocal`；`scope=local` 不远程暴露 |
| 引用端（无注册中心） | `ReferenceConfig#shouldJvmRefer` → `InjvmProtocol#isInjvmRefer` |
| 调用端（3.2+，有注册中心） | `ScopeClusterInvoker#invoke` 每次调用检查本机是否已导出 |

```java
// InjvmProtocol#isInjvmRefer（3.2.6，简化）
if (SCOPE_LOCAL.equals(scope) || url.getParameter(LOCAL_PROTOCOL, false)) return true;
if (SCOPE_REMOTE.equals(scope)) return false;
if (url.getParameter(GENERIC_KEY, false)) return false;      // 泛化不走本地
if (getExporter(exporterMap, url) != null) {
    if (BROADCAST_CLUSTER.equalsIgnoreCase(url.getParameter(CLUSTER_KEY))) return false;
    return true;                                             // 本机有导出就走本地
}
return false;
```

`ScopeClusterInvoker#invoke` 的顺序：`broadcast` 或 `peer` 直接走原 Invoker；`isInjvmExported()` 为真则走 `injvmInvoker`；否则走原 Invoker。

`isInjvmExported()` 看 `injvmFlag` 与 `isExported`（由 `InjvmExporterListener` 维护）：**本机暴露前走远程，暴露后同进程调用自动切本地**，无需重启消费者。

| 配置/场景 | 是否本地 |
| --- | --- |
| `scope=local` / `injvm=true` | 强制本地；本机没导出则报错 |
| `scope=remote` | 强制远程 |
| 默认 | 本机有同 serviceKey 的 injvm 导出 → 本地；否则远程 |
| `generic=true` | 远程 |
| `cluster=broadcast` | 远程（要广播所有实例） |
| 显式 `url=...` 直连 | 远程（peer 标记） |

### 5.3 本地调用不是零成本

`InjvmInvoker#recreateInvocation` 在调用前按 provider 方法签名**深拷贝参数**并切换 TCCL；只有泛化 `$invoke` 与 `injvm.ignore.same-module=true` 的同模块调用会跳过。拷贝是为了保持值传递语义、ClassLoader 隔离与 TCCL 正确。**代价**：大对象深拷贝可能比远程还慢；跳过同模块拷贝会破坏值语义。

### 5.4 FrameworkModel 可见性与测试影响

`Protocol` 是 `@SPI(value = "dubbo", scope = ExtensionScope.FRAMEWORK)`，扩展实例挂在 FrameworkModel 级；`AbstractProtocol#exporterMap` 是实例字段。因此**同一 FrameworkModel 内所有 ApplicationModel/ModuleModel 共享同一个 `InjvmProtocol` 与 exporterMap**，本地导出天然可见；隔离边界是独立 `FrameworkModel` 或不同 ClassLoader。不要假设跨 FrameworkModel/ClassLoader 能本地调用，**同一 FrameworkModel 内反而会命中本地导出**。

| 测试类型 | 会发生什么 | 建议 |
| --- | --- | --- |
| 单元测试直接 `new` 实现类 | 不经过 Dubbo | 正常 |
| `@SpringBootTest` 同进程 provider + consumer | 默认走 injvm，绕过序列化/网络 | 想测远程配 `scope=remote` |
| 契约测试 | 本地调用掩盖 DTO 不兼容 | 强制远程 + 独立注册中心 |
| 故障演练 | 本地调用不触发网络异常 | 必须远程，或用 stub/mock |

---

## 6. 服务引用全流程

### 6.1 引用做了五件事

1. 合并校验配置；2. 确定地址来源（直连或订阅）；3. `Protocol#refer` 生成 Invoker；4. `ProxyFactory#getProxy` 生成代理；5. `check=true` 时做启动检查。

与暴露端最大的不同：引用端没有「打开端口」这种不可逆副作用，失败可重试；但多了「订阅」这种持续副作用，`destroy` 必须取消订阅、关闭连接。

### 6.2 时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 业务代码 / 懒代理
    participant RC as ReferenceConfig
    participant RP as RegistryProtocol
    participant DIR as RegistryDirectory
    participant CL as Cluster
    participant REG as Registry

    C->>RC: get() / 首次调用
    RC->>RC: refresh() / checkAndUpdateSubConfigs()
    RC->>RC: ConsumerModel + appendConfig()
    alt 显式 url
        RC->>RC: parseUrl()：直连或 registry URL
    else 无 url
        RC->>RC: aggregateUrlFromRegistry()
        RC->>REG: loadRegistries + subscribe
    end
    RC->>RP: refer(type, url)
    RP->>DIR: 建 Directory，setProtocol/setRegistry
    DIR->>REG: subscribe(consumerUrl)
    RP->>CL: cluster.join(directory)
    CL-->>RC: ClusterInvoker
    RC->>RC: proxyFactory.getProxy(invoker)
    RC->>RC: checkInvokerAvailable()（check=true）
```

### 6.3 逐跳源码

| # | 锚点 | 关键动作 |
| --- | --- | --- |
| 1 | `ReferenceConfig#get(boolean)` | `destroyed` 检查；deployer `prepare/start`；`init(check)` |
| 2 | `ReferenceConfig#init` | `refresh`；泛化类型推断；建 `ConsumerModel` |
| 3 | `ReferenceConfig#appendConfig` | interface、side=consumer、revision、methods、方法级参数 |
| 4 | `ReferenceConfig#createProxy` | mesh；`parseUrl` 或 `aggregateUrlFromRegistry`；`createInvoker`；`getProxy` |
| 5 | `ReferenceConfig#parseUrl` | 分号分隔多 URL；registry 加 `REFER_KEY`；普通 URL 加 `PEER_KEY` |
| 6 | `ReferenceConfig#aggregateUrlFromRegistry` | `checkRegistry`；`loadRegistries`；无 URL 时 `shouldJvmRefer` |
| 7 | `ReferenceConfig#createInvoker` | 单 URL：refer，非 registry 再包 Cluster；多 URL：有 registry 则 ZoneAware |
| 8 | `RegistryProtocol#refer` | group 多值走 `MergeableCluster`；否则按 `cluster` 参数 |
| 9 | `RegistryProtocol#doRefer` | 构造 consumerUrl；`getMigrationInvoker`；`interceptInvoker` |
| 10 | `RegistryProtocol#doCreateInvoker` | 建 `RegistryDirectory`；`buildRouterChain`；`subscribe`；`cluster.join` |
| 11 | `ProtocolFilterWrapper#refer` | 非 registry URL：包 CONSUMER Filter 链 |
| 12 | `DubboProtocol#protocolBindingRefer` | 建 `DubboInvoker`，按 `connections` 初始化客户端 |
| 13 | `Cluster$Adaptive#join` | 按 `cluster` 选实现；SPI Wrapper 先包 Mock、Scope |
| 14 | `StubProxyFactoryWrapper#getProxy` | 先取基础代理，再按 `stub` 包一层 |
| 15 | `JavassistProxyFactory#getProxy` | `Proxy.getProxy(interfaces).newInstance(new InvokerInvocationHandler(invoker))` |

### 6.4 `check` 检查什么

`checkInvokerAvailable` 先看 `shouldCheck()`，再判断 `invoker.isAvailable()`；不可用则每 100ms 轮询直到截止时间，仍不可用就抛 `IllegalStateException("No provider available ...")`。三个要点：

1. 检查的是 `Invoker#isAvailable()`：ClusterInvoker 看 Directory 有没有可用地址；直连 DubboInvoker 看连接是否建立。
2. 失败抛 `IllegalStateException`，在 `ContextRefreshedEvent` 的 `moduleDeployer.start()` 冒泡，导致 Spring 启动失败。
3. `check=false` 只跳过启动检查，不改变「调用时没 provider 仍失败」。

| 配置 | 行为 |
| --- | --- |
| `init=true`（默认） | 启动时创建 ReferenceConfig 并建连 |
| `init=false` / `lazy=true` | 首次调用才初始化 |
| `check=false` | 启动不检查可用性 |

**异步例外**：`DefaultModuleDeployer#startSync` 在「无异步导出/引用」时同步 `checkReferences()`，异常抛出；若开了 `exportAsync`/`referAsync`，检查在后台执行，失败只打日志并标记模块失败，应用可能仍启动成功。

### 6.5 直连 vs 注册中心

| 维度 | 直连 `url=dubbo://...` | 注册中心 |
| --- | --- | --- |
| 地址来源 | 配置写死 | subscribe 推送 |
| 协议实现 | `DubboProtocol#refer` | `RegistryProtocol#refer` → Directory |
| Cluster | `ReferenceConfig` 再包 `StaticDirectory` | Directory 内动态列表 |
| 本地调用 | peer 标记，**不走 injvm** | 可由 `ScopeClusterInvoker` 命中本地 |
| 适用 | 测试、点对点、临时绕过 | 生产 |

直连时 `ReferenceConfig#createInvoker` 仍会包一层 `Cluster.getCluster(default).join(new StaticDirectory(curUrl, invoker), true)`，所以重试/容错仍生效；但 `url` 非空会短路 `shouldJvmRefer`，**直连永远走远程**。多 URL 时逐个 `refer`，有 registry URL 则外层用 `ZoneAwareCluster`，内层每个注册中心各自是一个 FailoverCluster。

### 6.6 代理生成

`JavassistProxyFactory#getProxy` 返回 `Proxy.getProxy(interfaces).newInstance(new InvokerInvocationHandler(invoker))`。handler 拦截 `Object` 方法，把 `Method + args` 转 `RpcInvocation`，同步模式 `recreate()` 取业务值。代理还实现 `EchoService`、`Destroyable`——强转即可做连通性测试或主动销毁，也是「注入的是代理」的证据。

---

## 7. Invoker 包装链：为什么一层套一层

**结论**：不是继承，而是装饰器 + SPI Wrapper；每层只解决一个问题，可独立开关/替换。代价是栈变长、排障要先「认出自己在哪一层」。

```mermaid
flowchart LR
    A["业务代码"] --> B["Stub 存根<br/>（可选）"]
    B --> C["ScopeClusterInvoker<br/>本地/远程判定"]
    C --> D["MockClusterInvoker<br/>force/fail"]
    D --> E["ZoneAwareClusterInvoker<br/>（多注册中心）"]
    E --> F["FailoverClusterInvoker<br/>容错 + 路由 + 负载均衡"]
    F --> G["Filter 链"]
    G --> H["DubboInvoker"] --> I["Exchange / Codec / Netty"]
```

| 层 | 类 | 职责 | 何时存在 |
| --- | --- | --- | --- |
| 存根 | `StubProxyFactoryWrapper` | 校验、缓存、降级、测试替身 | 配了 `stub`/`local` |
| 本地判定 | `ScopeClusterInvoker` | 每次调用判断本机是否导出 | 3.2+ 默认 |
| Mock | `MockClusterInvoker` | force 强制 / fail 兜底 | 总是存在（透传） |
| 多注册中心 | `ZoneAwareClusterInvoker` | 按 zone 选注册中心 | 多 URL 且含 registry |
| 容错 | `FailoverClusterInvoker` 等 | 选实例、重试、并行、广播 | 总是存在 |
| Filter | `ProtocolFilterWrapper` 织入 | 上下文、超时、限流、日志、异常 | 非 registry URL |
| 远程 | `DubboInvoker` / `TripleInvoker` | 构造 Request、发送、等 Response | 每个地址一个 |
| 迁移 | `ServiceDiscoveryMigrationInvoker` | 接口级/应用级发现迁移 | 3.x 注册中心路径 |

### 7.1 三个容易讲错的顺序

**① 消费端 Filter 在 Cluster 内还是外？** 常见说法是「Filter 在 ClusterInvoker 之外」，源码不准确：`ProtocolFilterWrapper#refer` 对 registry URL 直接 `protocol.refer`（不包 Filter），只对非 registry URL 包 `buildInvokerChain`；而 `RegistryDirectory` 先对每个 provider 调 `protocol.refer(dubbo://...)`，再交给 `Cluster#join`。所以 Filter 在 **Cluster 内、单地址 Invoker 外**，每次重试重新走一遍。`AbstractClusterInvoker` 没有 `buildFilterChain` 实现。

**② Mock 为什么在 Cluster 外？** `MockClusterWrapper#join` 返回 `MockClusterInvoker(directory, cluster.join(...))`；它需要看到「整个集群调用失败」的结果，放 Cluster 内会变成「单个地址失败就 mock」，语义就错了。

**③ Stub 为什么在最外层？** `StubProxyFactoryWrapper#getProxy` 先让底层 ProxyFactory 生成代理，再用 `new Stub(proxy)` 包一层。Stub 拿到的是完整代理，可以在调用远程前校验、失败后兜底，也可以完全不调远程；它比 Mock 更靠外，**能决定要不要让 Mock 有机会执行**。

---

## 8. 服务契约设计

### 8.1 接口粒度与 DTO

| 方案 | 优点 | 缺点 | 适用 |
| --- | --- | --- | --- |
| 一个接口聚合多方法 | 依赖少、连接复用 | 任一方法变更影响所有消费方 | 同领域、同生命周期 |
| 细接口（按用例拆） | 变更影响小、限流/权限细 | 类多、可能跨接口事务 | 大型组织、多团队 |
| 读写拆分（CQRS） | 读接口可独立扩容/缓存 | 一致性要额外处理 | 读多写少 |

**结论**：以「谁消费、谁变更」为边界拆，而不是以实体为边界。跨进程只传 DTO：不传 ORM 实体、`Map<String,Object>`、Spring `Page/Pageable` 或内部枚举。

```java
public class OrderDTO implements Serializable {
    private static final long serialVersionUID = 1L;   // Hessian2 忽略，仅 JDK 序列化使用
    private Long id;
    private String status;        // 用 String 而非 enum，新增状态不破坏老消费方
    private BigDecimal amount;
}
```

### 8.2 序列化兼容与异常契约

| 变更 | 兼容性 | 说明 |
| --- | --- | --- |
| 新增字段 | 通常兼容 | 老消费方忽略，新消费方拿默认值 |
| 删除字段 | 通常兼容（线格式） | Hessian2 按字段名读写；旧/新端忽略或缺失，但会丢值、回滚可能丢数据，按业务契约判断 |
| 改字段类型/名字 | **不兼容** | 反序列化失败或语义丢失 |
| 改类名/包名 | **不兼容** | 按全限定名找类 |
| 新增方法 | 接口层面兼容 | 老提供方没实现，调用会 `NoSuchMethod` |
| 重载方法 | 高风险 | 泛化按方法名 + 类型匹配，易歧义 |

规则：DTO 尽量只增不改；删除字段要评估语义丢值与回滚风险，废弃字段保留并 `@Deprecated`，跨大版本再删；生产不用 JDK 原生序列化；金额用 `BigDecimal`/`String`；时间用时间戳或 ISO-8601。

| 异常 | 传输行为 | 建议 |
| --- | --- | --- |
| 受检异常（`Exception` 且非 `RuntimeException`） | 提供端 `ExceptionFilter#onResponse` **直接透传**，与接口是否声明无关 | 声明只是让消费方编译期可 catch |
| 未声明的 unchecked | 同 jar / JDK 异常 / `RpcException` 直接透传；跨 jar 且非 JDK 才包成 `RuntimeException` | 不要依赖自定义字段 |
| 自定义异常字段 | 需消费方有同名类 | 只传错误码 + message |

**边界**：受检异常直接透传，但消费方缺类仍会反序列化失败；unchecked 被包成 `RuntimeException` 后原始类型丢失；不要用异常做流程控制。

### 8.3 版本、分组与演进

| 维度 | 语义 | 用法 |
| --- | --- | --- |
| `version` | 接口契约版本 | 不兼容升级，v1/v2 同时暴露，逐步迁移 |
| `group` | 逻辑隔离 | 多租户、多环境、读写分离、灰度组 |
| `tag` / `weight` | 流量标签 / 实例权重 | 同 version/group 内按标签或比例灰度 |

```java
@DubboService(protocol = {"dubbo", "tri"}, version = "1.0.0", group = "gray")
public class OrderServiceImpl implements OrderService { /* ... */ }

@DubboReference(version = "1.0.0", group = "gray", protocol = "tri")
private OrderService orderService;   // 同一服务两个端口；消费方指定走 tri
```

```yaml
dubbo:
  protocols:
    dubbo: { name: dubbo, port: 20880 }
    tri:   { name: tri,   port: 50051 }
```

**要点**：每协议独立端口/Exporter，注册为不同 `protocolServiceKey`；消费方不配 `protocol` 时按默认/首个可用协议，跨语言或流式显式选 `tri`。

**边界**：version 不同就是两个服务，注册中心两条记录；group 不同默认不可见；灰度不要只靠 version，按比例/用户切流要用 tag 或权重。

**演进规则**：不删字段、不改类型/名字/方法签名；新增方法只加末尾并提供默认实现或新 version；不用重载表达同一语义；变更走「新增 version + 双跑 + 下线旧版」。**接口是发布出去的 API，要假设有无法升级的消费方还在调用**。

---

## 9. 泛化调用

### 9.1 用法与原理

```java
@DubboReference(interfaceName = "com.example.order.OrderService",
        version = "1.0.0", generic = true, check = false)
private GenericService orderService;

Object result = orderService.$invoke("findById",
        new String[]{"java.lang.Long"}, new Object[]{1L});
```

API 等价写法：`ReferenceConfig.setInterface("com.example.order.OrderService")` + `setGeneric("true")` + `get()`。

提供方两种写法：

1. **普通实现**：什么都不用改，`GenericFilter` 会把 `$invoke` 的 `Map` 参数按方法签名还原后调用实现类；
2. **实现 `GenericService`**：类 `implements GenericService`，在 `$invoke(method, types, args)` 里按方法名分派；`@DubboService(interfaceName = "com.example.order.OrderService")` 指定对外接口名。

`ServiceConfig` 对 `ref instanceof GenericService` 有分支：`interfaceClass = GenericService.class`，并自动 `generic=true`。**接口名仍是对外的业务接口名，方法分派由实现类自己做。**

| Filter | 端 | 作用 |
| --- | --- | --- |
| `GenericImplFilter` | 消费方 | 普通接口调用 → 转 `$invoke`（提供方声明 generic 时） |
| `GenericFilter` | 提供方 | `$invoke` → 按签名还原参数 → 调真实方法 |

`GenericFilter#invoke` 用 `ReflectUtils.findMethodByMethodSignature` 找方法，按 `generic` 序列化方式还原参数，再构造真实 `RpcInvocation`。

**边界**：`generic` 有多种序列化方式（hessian2/gson/nativejava/bean/protobuf）；`nativejava` 默认被安全屏障拦截（源码会抛「Trigger the safety barrier!」）；参数类型必须写全限定名并精确匹配，重载易错；返回值是 `Map/List` 基础类型，消费方自己做转换；泛化**不走本地调用**。

### 9.2 代价

泛化的主要成本：无编译期契约（方法名/参数写错运行期才报）、`Map` 序列化比强类型对象大、方法查找与参数 realize 的反射开销、数值类型可能被转成 `Integer`/`Long` 不一致、任意方法可调用的安全风险。缓解手段依次是网关 schema 校验、控制返回字段/分页、缓存方法元数据、明确类型约定、方法白名单 + 鉴权 + 禁用 nativejava。

**结论**：泛化是网关/测试工具，不是业务调用的捷径；有接口 jar 就用强类型引用。

---

## 10. 本地存根 stub 与本地伪装 mock

**执行位置**：`业务代码 → Stub（最外层，调用前） → Scope → Mock（Cluster 外，失败后/force） → Cluster → Filter → 远程`。

### 10.1 stub

```java
public class OrderServiceStub implements OrderService {
    private final OrderService remote;
    public OrderServiceStub(OrderService remote) { this.remote = remote; }

    public OrderDTO findById(long id) {
        if (id <= 0) throw new IllegalArgumentException("id must be positive");
        try { return remote.findById(id); }
        catch (RpcException e) { return OrderDTO.unknown(id); }
    }
}

@DubboReference(stub = "com.example.order.OrderServiceStub")
private OrderService orderService;
```

`stub="true"` 按 `接口全限定名 + Stub` 找类；`local` 是历史别名（找 `接口名 + Local`）。用途：参数校验、本地缓存、降级兜底、测试替身。

**边界**：构造器签名必须是 `public Stub(Interface)`，否则启动报 `No such constructor`；stub 创建失败默认被吞掉（只打日志），配置写错可能静默不生效；stub 是消费端本地的，不参与注册中心，也不感知提供方版本。

### 10.2 mock

```java
@DubboReference(mock = "return null", check = false)          // 失败返回 null
@DubboReference(mock = "force:return null", check = false)    // 强制 mock，不调远程
@DubboReference(mock = "com.example.order.OrderServiceMock")  // 失败时用 mock 类
```

mock 类实现接口 + **无参构造**（`MockInvoker#getMockObject` 用 `mockClass.newInstance()`），或注册成 Spring Bean。

`MockClusterInvoker#invoke` 的判定：无 `mock` 参数 → 直调 Cluster；值以 `force` 开头 → `doMockInvoke`；否则先调 Cluster，若结果是 `RpcException` 且 `!isBiz()`（或抛出非业务 `RpcException`）→ `doMockInvoke`；`isBiz()` 的业务异常原样抛出。`doMockInvoke` 会优先从 Directory 的 mock 列表选，否则用 `MockInvoker(url, interface)`。

**关键语义**：业务异常（`isBiz()`）不触发 mock——提供方明确抛出的业务失败应让消费方看到；`force` 用于「提供方没上线」「本地开发不连远程」；`fail`（默认）用于远程失败降级；mock 还可写 `throw xxx`。

### 10.3 对比

| 维度 | stub | mock |
| --- | --- | --- |
| 配置项 | `stub` / `local` | `mock` |
| 位置 | 代理最外层 | Cluster 外层 |
| 时机 | **每次调用前** | 远程失败后，或 `force` 直接执行 |
| 能否短路远程 | 能 | `force` 能，`fail` 不能 |
| 用途 | 校验、缓存、测试替身 | 降级兜底、故障演练 |
| 实现要求 | 实现接口 + `public Stub(Interface)` | 实现接口 + 无参构造（或 Spring Bean） |

**组合建议**：参数校验放 stub，降级放 mock；不要在 stub 里做「远程失败返回默认值」，否则 mock 永远没机会执行；`mock=force` + stub 同时存在时 stub 先执行，可能先抛校验异常。

---

## 11. 常见坑

### 11.1 `@DubboReference` 注入为 null

| # | 原因 | 确认 | 解决 |
| --- | --- | --- | --- |
| 1 | 没有 `@EnableDubbo` / 自动装配被关 | 容器里没有 `referenceAnnotationBeanPostProcessor` | 加 `@EnableDubbo`；检查 `dubbo.enabled` |
| 2 | 字段所在类不是 Spring Bean | `new` 出来的、手写单例 | 交给容器管理 |
| 3 | 字段是 `static` | 日志有「not supported on static fields」 | 改实例字段 |
| 4 | 字段是 `final` | 反射注入失败/被跳过 | 去掉 `final` |
| 5 | 注解写成 2.7 的 `@Reference` 且没引兼容包 | import 是 `com.alibaba.dubbo...` | 统一 `@DubboReference` |
| 6 | `interfaceClass` 与字段类型不一致 | 启动报 interface 不一致 | 去掉 `interfaceClass`，按字段类型推断 |
| 7 | 在过早的 Bean 里注入 | BPP 尚未生效 | 延迟到上下文就绪后获取 |

**排查顺序**：先看容器里有没有 `ReferenceBean` 定义（搜字段名），再看字段有没有被 `InjectedElement` 覆盖，最后才怀疑注册中心。

### 11.2 `check=true` 导致启动失败

`Failed to check the status of the service ... No provider available ...`：消费方启动时注册中心没有匹配 `group/interface:version` 的提供者，`checkInvokerAvailable` 抛异常，`ContextRefreshedEvent` 监听器让应用启动失败。

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| 关检查 | `check=false` | 启动成功，首次调用才失败 |
| 调发布顺序 | 先 provider 再 consumer | 发布耦合 |
| 灰度/占位 | 先部署空实现或旧版本 | 需要额外服务 |

核心链路保留 `check=true`，边缘/异步链路用 `false`；K8s 用 `startupProbe` + 发布顺序，而不是全局关检查。

### 11.3 同接口多实现

| 场景 | 表现 | 解决 |
| --- | --- | --- |
| 两个实现 group/version 相同 | 启动 `BeanDefinitionStoreException`（ServiceBean 名冲突） | 配不同 group/version |
| group/version 不同，消费方没配 | `No provider available` | 消费方补齐 |
| 同字段需要两个不同配置的引用 | ReferenceBean 名冲突，自动改名 `#2` | 显式 `id` |
| 提供方按接口 `@Autowired` | `NoUniqueBeanDefinitionException` | `@Qualifier` |

**记忆**：提供方靠 group/version 区分服务，消费方靠 group/version 选择服务，Spring 靠 Bean 名区分 Bean。

### 11.4 多注册中心、延迟与重复暴露

| 坑 | 原因 | 规避 |
| --- | --- | --- |
| 只注册到一个 | `registry` 只配了一个 id | 对齐 `dubbo.registries.<id>` |
| 消费方订阅不到 | 两侧 `registry` 不一致 | 都显式配，或都用默认全量 |
| 一个注册中心挂 / 延迟暴露被判 ready | check 无地址；端口未开 | 容错或摘除；readiness 检查 Dubbo 端口 |
| 重复暴露 | XML 与注解、手动 export 与扫描、`protocols` 重复 | 同 URL 出现两次（多注册中心正常） |

`DubboExporter` 构造器直接 `exporterMap.put(key, this)`：同 key 后写覆盖先写，后暴露的接流量，先暴露的变「孤儿」；两次配置不同（超时、序列化）时实际生效的是后一个。

### 11.5 其他

| 坑 | 原因 | 解决 |
| --- | --- | --- |
| 端口冲突 | 同机多实例 | 每实例不同端口；`dubbo.protocol.port=-1` 随机分配（`DUBBO_PORT_TO_BIND=0` 会被 `parsePort` 判非法） |
| `Not found exported service` | version/group/path 不一致 | 对齐 serviceKey；检查 contextPath |
| 序列化失败 | DTO 不可序列化/类型不兼容 | 统一序列化；契约测试 |
| 超时不生效 / 重试重复写 | `methods` 未生成；非幂等 | 用注解 `methods`；写接口 `retries=0` |

---

## 12. 边界：部分成功与优雅停机

### 12.1 暴露失败的部分成功

`doExportUrls` 是普通 for 循环，没有 try/catch、没有回滚：

| 状态 | 本地端口 | 注册中心 | 消费方表现 |
| --- | --- | --- | --- |
| 全成功 | 已开 | 有地址 | 正常 |
| 本地成功、注册失败 | 已开 | 无地址 | `No provider available`；本机可直连 |
| 协议 1 成功、协议 2 失败 | 部分端口 | 部分地址 | 失败协议不可用 |
| 注册成功、元数据失败 | 已开 | 有地址无元数据 | 应用级发现可能找不到 |
| 监听器失败 | 已开 | 有地址 | 服务可用，监听方没收到通知 |

**工程建议**：启动失败就让进程退出，不在同 JVM 反复 `export`；多协议/多注册中心启动后做「注册地址数 vs 本机端口」对账。

### 12.2 注销与优雅停机

`ServiceConfig#unexport` 的顺序是：对每个 `Exporter` 先 `unregister()` 摘地址 → `waitForIdle()` 等在途 → 再 `unexport()` 关端口。

`waitForIdle` 用 `dubbo.service.shutdown.wait`（默认 10s）与 `providerModel.getLastInvokeTime()` 计算：空闲超 timeout 直接关，否则等空闲满 1/3～1 个窗口。先摘地址再关端口；等的是「最后调用时间」而非在途请求数，超长请求仍可能中断；shutdown wait 要大于最长业务耗时。

**边界**：消费端没有对称 drain；注册中心不可用时 `unregister` 失败只记 warn，端口仍关，消费方可能短暂拿到死地址。治理见 [治理与可靠性](governance-and-reliability.md)，注册中心见 [注册中心与服务发现](registry-and-service-discovery.md)。引用侧：`check=false` 只是推迟失败；地址为空抛 `NO_INVOKER_AVAILABLE_AFTER_FILTER`；订阅延迟、直连、泛化各有边界。

---

## 13. 高频追问集

**Q1：服务暴露到底做了哪些事？** 配置合并校验 → 建 ProviderModel → 本地暴露 → 远程暴露（URL → Invoker → Exporter → Server）→ 注册 → 发布事件 → 保存句柄。展开按 `ServiceConfig#export` 顺序说；半成功场景见 12.1。

**Q2：为什么要本地暴露？injvm 怎么判断？** 绕过序列化、网络、线程池切换。判断分两条路径：无注册中心时 `shouldJvmRefer` + `InjvmProtocol#isInjvmRefer` 在引用期判定；有注册中心时 `ScopeClusterInvoker`（3.2 起默认启用）在每次调用时检查本机是否已导出。泛化、broadcast、显式直连不走本地。边界：本地调用有参数深拷贝，且会掩盖序列化问题。

**Q3：`@DubboReference` 注入的是代理还是 Invoker？** 注入的是**代理**：Spring 注入阶段拿到 `ReferenceBean` 的懒代理（`LazyTargetInvocationHandler`），默认 `init=true` 时 deployer 启动期就初始化 `ReferenceConfig` 并生成 Dubbo 代理（`InvokerInvocationHandler`），`init=false`/`lazy=true` 才等到首次调用。Invoker 藏在 handler 里。追问「为什么要懒代理」：解耦 Spring 创建时机与 Dubbo 初始化。

**Q4：泛化调用的原理和代价？** 消费方 `GenericService.$invoke`，URL 带 `generic=true`；提供方 `GenericFilter` 按方法签名还原参数并调用实现类，或自己实现 `GenericService`。代价：无编译期契约、`Map` 序列化开销、反射匹配、类型不安全、任意方法可调用的安全风险；泛化不走本地，`nativejava` 默认被拦截。

**Q5：stub 和 mock 有什么区别？** stub 在代理最外层、每次调用前，实现接口 + `public Stub(Interface)`，用于校验/缓存/测试替身，能决定是否调远程；mock 在 Cluster 外、失败后（或 force）执行，实现接口 + 无参构造，用于降级/演练。业务异常不触发 mock；两者可共存，stub 先执行。

**Q6：`check=true` 为什么会启动失败？什么时候该关？** deployer 在 `ContextRefreshedEvent` 调 `checkReferences`，`invoker.isAvailable()` 为 false 抛 `IllegalStateException`。关它的场景：消费方先于提供方发布、边缘链路、异步任务；核心链路保留，用发布顺序/startupProbe。

**Q7：消费端 Filter 在 Cluster 内还是外？** 按 3.2.6/3.3 源码：`ProtocolFilterWrapper#refer` 只对非 registry URL 包 Filter，而每个 provider 的 Invoker 是 `RegistryDirectory` 里 `protocol.refer(dubbo://...)` 生成的，然后才 `Cluster#join`。所以 Filter 在 **Cluster 内、单地址 Invoker 外**，每次重试重新走一遍。常见「Filter 在 Cluster 外」的说法不准确。

---

## 14. 参考资料

**官方文档**

- 服务定义与暴露/引用：<https://cn.dubbo.apache.org/zh-cn/overview/core-features/service-definition/>
- 注解配置：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/config/annotation/>
- XML 配置：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/config/xml/>
- 泛化调用：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/service/generic-reference/>
- 本地存根/伪装：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/service/local-stub/>
- 3.3 源码：<https://github.com/apache/dubbo/tree/3.3>

**源码锚点**（除注明外按本地 3.2.6 逐行核对；3.3 已核对 `ServiceConfig#export(RegisterTypeEnum)`、`DubboAutoConfiguration`、`DubboConfigConfigurationRegistrar`、`AbstractClusterInvoker`）

`ServiceConfig#export/checkAndUpdateSubConfigs/doExportUrls/buildAttributes/buildUrl/exportUrl/exportLocal/exportRemote/doExportUrl/exported/unexport/waitForIdle`；`RegistryProtocol#export/doLocalExport/refer/doRefer/doCreateInvoker`；`ProtocolFilterWrapper#refer/export`；`DubboProtocol#export/openServer`；`DubboExporter` 构造器；`JavassistProxyFactory#getProxy`；`InvokerInvocationHandler#invoke`；`ReferenceConfig#get/init/createProxy/parseUrl/aggregateUrlFromRegistry/createInvoker/checkInvokerAvailable`；`InjvmProtocol#isInjvmRefer`；`InjvmInvoker#recreateInvocation`；`ScopeClusterInvoker#invoke`；`ServiceAnnotationPostProcessor#scanServiceBeans/buildServiceBeanDefinition/registerServiceBeanDefinition`；`ReferenceAnnotationBeanPostProcessor#postProcessBeanFactory/registerReferenceBean/doGetInjectedBean`；`ReferenceBean#getObject/createLazyProxy/getCallProxy`；`ServiceBean#afterPropertiesSet/exported`；`DefaultModuleDeployer#startSync/exportServices/checkReferences`；`GenericFilter#invoke`；`MockClusterWrapper#join`；`MockClusterInvoker#invoke`；`MockInvoker#getMockObject`；`StubProxyFactoryWrapper#getProxy`。

**未逐行核验项**

- 3.3 `ServiceConfig#export()` 末尾有 `deployer.registerServiceInstance()`，本地 3.2.6 分支没有这一行；
- 3.3 的 `RegistryProtocol#export` 是否仍返回 `DestroyableExporter(ExporterChangeableWrapper)` 未逐行核验（3.2.6 已核对）；
- `ServiceConfigExportedEvent` 在 3.3 的 `dubbo-config-spring/context/event` 目录中**不存在**（该目录只有 `ServiceBeanExportedEvent` 等 6 个事件）；若团队代码里有同名类，可能是内部封装；
- 监控面板对「导出耗时」的采集口径未核验。

**兄弟专题**：[架构分层与核心对象模型](architecture-and-core-model.md)、[SPI 与扩展机制](spi-and-extension.md)、[协议、传输与线程模型](protocol-transport-and-thread-model.md)、[序列化与编解码](serialization-and-codec.md)、[Triple 与跨语言](triple-and-cross-language.md)、[注册中心与服务发现](registry-and-service-discovery.md)、[集群、路由与负载均衡](cluster-routing-and-load-balancing.md)、[治理与可靠性](governance-and-reliability.md)、[可观测性与运维调优](observability-ops-and-tuning.md)、[生态演进与选型](ecosystem-evolution-and-selection.md)

---

## 附：一页速记

1. **暴露**：配置校验 → ProviderModel → injvm → 每协议 buildUrl → `getInvoker` → `Protocol#export` → 注册 → `exported()`。七件事，不是事务。
2. **引用**：`ReferenceConfig#get` → 合并配置 → 直连或订阅 → `Protocol#refer` → `Cluster#join` → `getProxy` → 注入。
3. **交汇点**：`serviceKey = group/interface:version`；服务端靠它查 `exporterMap`，消费端靠它订阅。
4. **注解链**：`@DubboService` → `ServiceAnnotationPostProcessor` → `ServiceBean` 定义；`@DubboReference` → `ReferenceAnnotationBeanPostProcessor` → `ReferenceBean` 定义 → 懒代理注入。
5. **注入的是代理**：默认 `init=true` 时启动期初始化 ReferenceConfig/代理，`init=false`/`lazy=true` 才首次调用；Invoker 在 `InvokerInvocationHandler` 里。
6. **本地调用**：暴露端默认导出；无注册中心引用期判定，有注册中心由 `ScopeClusterInvoker`（3.2+）调用期判定；泛化/broadcast/直连不本地；有参数深拷贝。
7. **包装链**（外→内）：Stub → Scope → Mock → ZoneAware（多注册中心）→ Failover → Filter → DubboInvoker。Filter 在 Cluster 内、单地址 Invoker 外。
8. **check**：默认 true，检查 `Invoker#isAvailable()`，失败让启动失败；`check=false` 只把失败推迟到调用。
9. **多协议 = 多端口**；**多注册中心 = 一个本地导出 + 多次注册**。
10. **暴露不是事务**：本地成功、注册失败会留半成品；重复 export 会覆盖 `exporterMap`。
11. **停机**：先 `unregister` 摘地址 → `waitForIdle` 等在途 → `unexport` 关端口；消费端没有对称 drain。
12. **契约**：DTO 与实体分离；只增不改；异常是契约；version 管不兼容升级，group 管隔离，tag 管灰度。
13. **泛化**：网关/测试用，`$invoke` + `GenericFilter` 还原；无编译期契约、有安全风险、不走本地。
14. **stub vs mock**：stub 在代理最外层、调用前；mock 在 Cluster 外、失败后；业务异常不 mock。

> 一句话：**暴露是把实现「挂出去」并留下可反注册的句柄，引用是把地址「收进来」并伪装成接口；注解只是入口，真正的魔法在 Config → Invoker → Exporter/Proxy 这条链上。**
