# 版本演进与生态选型：Dubbo 3.x 云原生路线、Mesh 与 Spring Cloud/gRPC 对比

> 一句话概括：Dubbo 的版本史不是「功能越堆越多」，而是三次定位切换——2.7 把 RPC 框架做成治理框架，3.0 把接口级注册换成应用级并押注 Triple，3.3 把 Triple 做成 HTTP/1/2/3 通吃的云原生协议；看懂这三次切换，升级、上 Mesh、做横向选型时才不会站错队。

预计阅读时间：大约 80 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x** 为基线（3.3.7，2026-10）。版本事实以 [GitHub Releases](https://github.com/apache/dubbo/releases) 与 [官方版本说明页](https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/versions/) 为准，但**官方版本页常滞后**：页面列出的「最新版本」往往落后实际发布若干个小版本，具体版本与特性归属请以 GitHub Release、Maven Central 元数据为准。**面试与文档里引用版本时，先看 Release note，再看版本页。** 源码锚点基于本地 3.2.6 源码树（携程分支），3.3 的差异单独标注，未核验项会写明「未核验」。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、3.1、6.1、7.1 | 各版本大概多了什么、项目该引哪些依赖、Dubbo 与 Spring Cloud 的直观差别 |
| 中级（1~3 年） | 2、3.2~3.8、4.1~4.3、6.2 | 兼容矩阵怎么查、双注册怎么收敛、K8s 下怎么发现、对比维度怎么展开 |
| 高级（3 年+） | 3.4、4.3~4.6、5.3、6.4、10 | 迁移状态机、Proxyless 的能力折损、跨语言治理损失、benchmark 的适用边界 |
| 选型/架构 | 2.1、4.6、6、7、8、9 | 决策树、成本账、安全合规、什么时候明确不该用 Dubbo |

目录：

1. 时间线：从 2.6 到 3.3.7
2. 兼容矩阵与依赖对齐
3. 2.7 → 3.x 的升级路径
4. 云原生路线：Kubernetes、xDS 与 Mesh
5. 多语言生态
6. 横向对比：Dubbo / Spring Cloud / gRPC / Thrift / SOFA RPC / Motan
7. 什么时候不该用 Dubbo
8. 安全与合规
9. 选型决策树
10. 边界：三个不能脱离场景的结论
11. 高频追问集
12. 参考资料

---

## 1. 时间线：从 2.6 到 3.3.7

### 1.1 一张总表

**结论**：Dubbo 的每个大版本都在回答同一个问题的不同版本——「服务变多、实例变多、语言变多之后，治理该放在哪」。2.x 把治理放进 XML/注解，3.0 把它和应用级注册绑定，3.3 把它和 HTTP 生态、Kubernetes 对齐。

| 版本 | 发布时间 | 一句话定位 | JDK（官方表） | 关键特性 | 面试价值 |
| --- | --- | --- | --- | --- | --- |
| 2.6.x | 2017 前后 | 阿里开源的经典 RPC 框架 | 6、7 | dubbo 私有协议、Hessian2、ZK 注册、XML/注解配置、dubbo-admin | 讲「老 Dubbo / HSF 血缘」时的起点；已停止维护 |
| 2.7.x | 2019 前后 | 从 RPC 走向「RPC + 治理」 | 8 | **异步调用（CompletableFuture）**、元数据中心与配置中心拆分、标签路由/条件路由、Spring Boot starter、应用级发现仅实验性可选 | 高频考点：2.7 的异步与「元数据/注册中心分离」 |
| 3.0.x | 2021-06 | 云原生重构第一版 | 8 | **应用级服务发现**、**Triple（HTTP/2 + Protobuf）**、新路由规则（StateRouter）、Kubernetes Service 集成、ScopeModel 域模型；早期版本默认双注册/双订阅 | 必答：为什么应用级发现、Triple 与 gRPC 的关系 |
| 3.1.x | 2022-08 | 补齐云原生外围 | 8、17 | **xDS Proxyless Mesh**、Sidecar Mesh、Fastjson2、端口复用、Reactor 响应式 | 讲「Dubbo 什么时候开始谈 Mesh」 |
| 3.2.x | 2023-04 | 可观测与原生镜像 | 8、17 | **内置 Metrics/Tracing**、GraalVM Native Image、**JDK 17 + Spring Boot 3**、REST 协议（beta）、服务粒度线程池隔离、P2C 自适应负载均衡（3.2.0 beta 线） | 高频：3.2 才支持 Boot 3，不是 3.0 |
| 3.3.x | 2024-09 | Triple X 与云原生收口 | 8、17、21（3.3.7 加 25） | **Triple X（HTTP/1、HTTP/2、HTTP/3）**、Native Image AOT、Loom 虚拟线程、零拷贝、内置 Metrics/Tracing 成熟 | 必答：3.3 与 3.2 的差别不只是「版本号 +1」 |

补丁版本里的特性同样常被考到，单独列一张小表：

| 版本 | 发布 | 值得记住的点 |
| --- | --- | --- |
| 3.3.3 | 2025-01 | 移除 `dubbo-dependencies-zookeeper-curator5` 与 `dubbo-zookeeper-spring-boot-starter`，统一用 `dubbo-zookeeper-curator5-spring-boot-starter`；WebSocket on Triple、Triple REST OpenAPI |
| 3.3.4 | 2025-03 | Native Image 支持泛化服务；`Invocation` 可携带 `SSLSession` 做权限校验 |
| 3.3.5 | 2025-05 | 虚拟线程池自动配置；Server-Sent Events 增强；Triple native image 修复 |
| 3.3.6 | 2025-10 | **Affinity Router**、**方法级 TPS 限流**、**Mutiny 响应式**、**`dubbo-spring6-security` 插件**、HTTP/2 连接前言处理、首选网卡配置 |
| 3.3.7 | 2026-10 | **JDK 25 支持**、Dubbo MCP 集成、Spring Boot 3 依赖检查自动配置、注册中心连接状态检查、区分超时与任务拒绝 |

> 说明：3.3.3/3.3.4/3.3.5/3.3.6/3.3.7 的条目均取自对应 GitHub Release note；「3.3.6 引入 Affinity Router、方法级 TPS、Mutiny、Spring 6 安全插件」与「3.3.7 支持 JDK 25」已逐条核对。

### 1.2 三个转折点

```mermaid
flowchart LR
    A["2.6 / 2.7<br/>XML + 注解<br/>接口级注册<br/>dubbo 私有协议"] -->|"2.7：治理化"| B["异步 API<br/>元数据中心 / 配置中心<br/>标签路由、条件路由"]
    B -->|"3.0：云原生化"| C["应用级服务发现<br/>Triple（HTTP/2）<br/>ScopeModel + K8s"]
    C -->|"3.2：可观测化"| D["Metrics / Tracing<br/>Native Image<br/>JDK 17 + Boot 3"]
    D -->|"3.3：协议统一"| E["Triple X<br/>HTTP/1、2、3<br/>AOT + Loom"]
```

| 转折 | 之前的世界 | 之后的世界 | 付出的代价 |
| --- | --- | --- | --- |
| **2.7 治理化** | RPC 只管「调通」，灰度靠多部署一套 | 配置中心下发路由/超时、标签路由做灰度、元数据与地址分离 | 配置项变多、治理语义需要团队统一理解 |
| **3.0 云原生化** | 接口级注册：一个接口一份地址，实例多了注册中心爆炸 | 应用级注册：一个应用一份实例列表，接口→应用靠元数据映射 | 需要元数据服务、应用名治理；老客户端不认新模型 |
| **3.3 协议统一** | dubbo 协议只适合东西向；Triple 只覆盖 gRPC 风格 | Triple X 同时覆盖南北向与东西向，HTTP/1/2/3 都能进 | 网关/Mesh 的 L7 能力依赖 HTTP 语义，老 dubbo 协议仍需保留 |

### 1.3 版本归属易错清单

面试里最常见的扣分不是「不知道」，而是「把新特性安到旧版本」：

| 易错说法 | 事实 | 依据 |
| --- | --- | --- |
| 「3.0 支持 Spring Boot 3」 | 错。**3.2.0 才官方支持 JDK 17 与 Spring Boot 3** | 3.2.0 Release note |
| 「应用级服务发现是 3.1 引入的」 | 错。**3.0.0 的核心功能之一** | 3.0.0 Release note |
| 「Metrics/Tracing 是 3.3 才有的」 | 错。**3.2.0 内置**，3.3 是成熟与补齐 | 3.2.0 Release note |
| 「Triple 是 3.3 才有的」 | 错。**3.0 就有 Triple**；3.3 是 Triple X（HTTP/1/2/3） | 3.0.0 / 3.3.0 Release note |
| 「3.3 才支持 JDK 17」 | 错。**3.2.0 起支持 JDK 17** | 3.2.0 Release note |
| 「3.3.7 官方认证 JDK 8–25 全版本」 | 不准确。官方矩阵列 8/17/21，3.3.7 Release 写的是 **Add JDK 25 support**；9–16、18–20、22–24 未逐一声明 | 版本页 + 3.3.7 Release note |
| 「3.x 默认只用应用级发现」 | 错。标准注册中心默认 `register-mode=all`，**双注册 + 双订阅** | 3.2.6 `CommonConstants.DEFAULT_REGISTER_MODE` |
| 「Affinity Router 是 3.2 的特性」 | 错。**3.3.6 引入** | 3.3.6 Release note |
| 「线程池隔离默认开启」 | 不准确。3.2 引入 `executor-management-mode`，官方博客明确「默认采用共享线程池」；不同文档对默认值表述不一致，以所用版本源码为准 | 3.2.0-beta.3 发布博客 |

### 1.4 查版本事实的正确姿势

**结论**：版本能力有三类证据源，可信度从高到低是 **GitHub Release note ≈ Maven Central 元数据 > 官方文档正文 > 博客/二手文章**。官方版本页会滞后，不能当作「最新版本」的唯一依据。

```bash
# 最新发布了哪些版本（最可靠）
curl -s https://repo1.maven.org/maven2/org/apache/dubbo/dubbo/maven-metadata.xml | tail -20

# 某个版本到底改了什么
curl -s https://api.github.com/repos/apache/dubbo/releases/tags/3.3.7 \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['body'])"
```

**边界**：Release note 是「改了什么」的清单，不是「保证兼容」的契约；`Highlights` 段落是人工总结，可能漏掉破坏性变更，破坏性变更要看同一版本的 compatibility guide。

---

## 2. 兼容矩阵与依赖对齐

### 2.1 JDK、Spring、Spring Boot

**结论**：Dubbo 的 JDK 基线长期是 **Java 8**，17/21/25 是逐版本追加的支持，不存在一条「8 到 25 全线认证」的官方声明。

| Dubbo 分支 | JDK（官方版本表） | Spring Boot | Spring Framework | 说明 |
| --- | --- | --- | --- | --- |
| 2.6.x | 6、7 | — | 3.x/4.x | 已停止维护 |
| 2.7.x | 8 | 2.x | 4.x/5.x | 已停止维护（最后 2.7.23） |
| 3.0.x | 8 | 2.x | 5.x | 停止维护（最后 3.0.15） |
| 3.1.x | 8、17 | 2.x | 5.x | 仅安全维护（最后 3.1.11） |
| 3.2.x | 8、17 | 2.x、3.x | 5.x、6.x | 长期维护（写作时 3.2.20） |
| 3.3.x | 8、17、21（3.3.7 加 25） | 2.x、3.x | 5.x、6.x | 推荐版本（写作时 3.3.7） |

三条容易踩的线：**Spring Boot 3 = Spring 6 = JDK 17+**（Spring 的门槛；Dubbo 3.2 起才有 Boot 3 适配 `dubbo-config-spring6`，3.3 起另有 `dubbo-spring-boot-starter3`）；**JDK 17 强封装**（老版本反射访问 JDK 内部类需 `--add-opens`）；**JDK 25**（3.3.7 才声明支持，Boot 3.x 是否支持取决于 Boot 版本，别把「Dubbo 能跑」当「整栈认证」）。

**实践**：升级时先定 JDK，再定 Boot，再定 Dubbo，最后定注册中心客户端；顺序反了会在依赖树上反复打架。

### 2.2 注册中心与配套组件

| 组件 | 推荐版本/用法 | 关键约束 | 依据 |
| --- | --- | --- | --- |
| Nacos | Nacos Server **2.x** + `dubbo-registry-nacos` / `dubbo-nacos-spring-boot-starter` | Server 必须 2.x；1.x 客户端不能直接配 3.x | 官方迁移指南 |
| ZooKeeper | **3.3.x：ZK 3.8.0+ + `dubbo-zookeeper-curator5-spring-boot-starter`**；旧 `dubbo-zookeeper-spring-boot-starter` 仅适用于 3.2 及以下、配 ZK 3.4.x | **3.3 起移除 ZK 3.4 支持**，Curator 必须升 5.x；3.3.3 起旧 `dubbo-dependencies-zookeeper-curator5` 也不再作为独立构件提供 | 3.2→3.3 兼容指南 §9、3.3.3 Release note |
| Kubernetes | 集群内 RBAC 允许 list/watch Service、Pod、Endpoints | 应用名要与 K8s Service 名对齐 | `KubernetesServiceDiscovery` 源码 |
| Istio（Proxyless） | `xds://istiod.istio-system.svc:15012` | 需要 `providedBy` 建立接口→应用映射 | 官方 Proxyless 示例 |

**边界**：这张表是「能跑起来的最低组合」，不是「已互相验证的矩阵」。Nacos 3.x、ZK 3.9.x 与 Dubbo 3.3.7 的组合官方未逐项声明（**未核验**），生产升级前要用自己的契约测试与灰度验证。

### 2.3 两个 BOM 不是一回事

很多人以为引了 `dubbo-bom` 就万事大吉，实际上 Maven Central 上同时存在两个 BOM，职责不同：

| BOM | 管什么 | 什么时候用 |
| --- | --- | --- |
| `org.apache.dubbo:dubbo-bom` | Dubbo 全部构件（`dubbo`、`dubbo-cluster`、`dubbo-registry-*`、`dubbo-rpc-*` 等）的版本 | 只想统一 Dubbo 自身版本 |
| `org.apache.dubbo:dubbo-dependencies-bom` | 在上一项基础上，还托管 Netty、Spring、gRPC、Micrometer 等第三方版本 | **官方迁移指南推荐**，适合整栈对齐 |

核对方式（3.3.7 发布物）：`dubbo-bom` 的 `dependencyManagement` 里列出了 `dubbo-cluster`、`dubbo-common`、`dubbo-config-*`、`dubbo-rpc-*`、`dubbo-registry-*` 等构件，并把 `dubbo-dependencies-bom` 作为一条受管条目；但它并没有以 `scope=import` 的方式把第三方 BOM 展开，所以**要第三方版本也统一，请显式 import `dubbo-dependencies-bom`**。

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.apache.dubbo</groupId>
      <artifactId>dubbo-dependencies-bom</artifactId>
      <version>3.3.7</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

### 2.4 一份可用的 3.3.7 依赖清单

```xml
<dependencies>
  <!-- Spring Boot 1.x~3.x 通用：官方 3.3.x starter 的兼容范围是 [1.x ~ 3.x) -->
  <dependency>
    <groupId>org.apache.dubbo</groupId>
    <artifactId>dubbo-spring-boot-starter</artifactId>
    <version>3.3.7</version>
  </dependency>

  <!-- Spring Boot 3.2 项目：可改用专用 starter3，与上一项二选一
  <dependency>
    <groupId>org.apache.dubbo</groupId>
    <artifactId>dubbo-spring-boot-starter3</artifactId>
    <version>3.3.7</version>
  </dependency>
  -->

  <!-- 使用 Nacos 注册中心 -->
  <dependency>
    <groupId>org.apache.dubbo</groupId>
    <artifactId>dubbo-nacos-spring-boot-starter</artifactId>
    <version>3.3.7</version>
  </dependency>

  <!-- 用 ZooKeeper 时改为引 dubbo-zookeeper-curator5-spring-boot-starter（ZK 3.8+） -->

  <!-- 需要 Triple + Protobuf 代码生成时，再加 dubbo-maven-plugin -->
</dependencies>
```

**边界**：`dubbo-spring-boot-starter` 3.2.x/3.3.x 官方兼容 Spring Boot 1.x~3.x；Boot 3.2 项目也可用 `dubbo-spring-boot-starter3`，核心依赖相同、仅做 Boot 3 适配，二者选一即可。

**实践**：引了注册中心 starter 后，**不要再单独引 `nacos-client`、`curator`、`zookeeper`**——版本冲突大多来自「starter 带一套、业务又引一套」。排查用 `mvn dependency:tree -Dincludes=org.apache.curator,com.alibaba.nacos`。

### 2.5 兼容矩阵的边界

兼容矩阵回答的是「能不能跑」，不回答「跑得好不好」：**字节码兼容 ≠ 行为兼容**（`com.alibaba.dubbo.*` 适配还在，但 SPI 行为、异常、线程模型可能变）；**依赖兼容 ≠ 生态兼容**（Boot 3.2 能跑，不等于 Sleuth/Sentinel/ShardingSphere 都适配了 Jakarta）；**官方矩阵 ≠ 你的组合**（你的项目是「这些版本 + 这堆二方库」的交集）。

---

## 3. 2.7 → 3.x 的升级路径

### 3.1 先判断值不值得升

| 现状 | 建议 | 理由 |
| --- | --- | --- |
| 2.7.x，实例数 < 100，无发现性能问题 | 可以只升到 3.2 LTS，不做应用级迁移 | 官方明确：应用级发现不是升级前置条件 |
| 2.7.x，大规模集群，注册中心推送压力大 | 升 3.x + 收敛到应用级发现 | 应用级发现就是为百万实例设计的 |
| 2.6.x 及以下 | 先升 2.7 再升 3.x，或直接重建 | GAV 从 `com.alibaba` 换到 `org.apache.dubbo`，一步到位风险高 |
| 已用 2.7 的应用级发现（实验特性） | **升级前先关掉** | 2.7 与 3.x 的应用级发现格式不保证互通 |
| 深度定制过源码 / javaagent 改字节码 | 慎重，先审计 | 官方不保证兼容，升级后要逐项验证 |

**结论**：升级的驱动力应该是「安全补丁 / 规模 / 可观测 / 协议互通」，而不是「新版本看起来更先进」。2.7 已停止维护，安全合规压力是最常见的真实驱动。

### 3.2 四阶段迁移

```mermaid
flowchart TD
    S0["阶段 0：盘点<br/>实例数、协议、注册中心、二方扩展"] --> S1["阶段 1：依赖替换<br/>换 GAV / 引 BOM / 对齐 Boot"]
    S1 --> S2["阶段 2：双注册 + 双订阅<br/>register-mode=all（默认）"]
    S2 --> S3["阶段 3：协议灰度<br/>dubbo 与 tri 并行暴露，消费端逐步切换"]
    S3 --> S4["阶段 4：收敛<br/>register-mode=instance<br/>migration=FORCE_APPLICATION"]
    S4 --> S5["阶段 5：清理<br/>下线接口级地址、移除旧依赖、回收端口"]
```

顺序不能反：**先让新老实例能互相发现（阶段 2），再谈协议（阶段 3），最后才收敛注册模型（阶段 4）**。反过来做，会出现「新消费者找不到老提供者」或「老消费者拿到 tri 地址却不会调」。

### 3.3 阶段一：依赖替换

**结论**：90% 的常规项目只改依赖就能升到 3.x；剩下 10% 是 SPI 扩展、源码定制、协议行为依赖。

```xml
<!-- 3.3 的写法：BOM 统一版本，业务只引 starter；2.7 的 dubbo + 多个子模块依赖全部删除 -->
<dependency>
  <groupId>org.apache.dubbo</groupId>
  <artifactId>dubbo-spring-boot-starter</artifactId>
</dependency>
```

**机制**：3.x 把协议、注册中心、序列化拆成独立构件，starter 通过条件装配按需拉起。`dubbo-spring-boot-starter` 在 3.x 归到 `dubbo-spring-boot-project` 下（2.7 时代是独立仓库/构件），构件坐标不变但内部依赖变了。

**边界**：如果项目之前是「手动引 `dubbo` + 手动引 `dubbo-registry-zookeeper` + 手动引 `curator`」，升级时要把这些全删掉，只留 starter；否则会出现两个版本的 `RegistryFactory` 同时被 SPI 加载。

### 3.4 阶段二：双注册与双订阅

**结论**：3.x 默认就是「双注册 + 双订阅」，这是官方设计的平滑迁移机制，不是需要你额外开启的开关。迁移的目标不是「打开它」，而是「在合适的时候关掉其中一半」。应用级发现本身的模型与推送机制见 [注册中心与服务发现](registry-and-service-discovery.md)，这里只讲迁移操作。

| 侧 | 默认行为 | 源码/配置依据 |
| --- | --- | --- |
| 提供者 | 向标准注册中心同时注册**接口级**与**应用级**地址（`register-mode=all`） | `CommonConstants.DEFAULT_REGISTER_MODE = "all"`；`ConfigValidationUtils#genCompatibleRegistries` 对普通 registry 取 `all` |
| 消费者 | 优先消费应用级地址；集群里没有应用级实例时回退接口级 | `MigrationRule` 默认 `APPLICATION_FIRST`；`MigrationInvoker` 按步骤切换 |
| 应用级专用注册协议 | `service-discovery-registry://` 下默认 `instance` | `ConfigValidationUtils` 分支 |

```yaml
dubbo:
  application:
    name: order-provider
    # interface：只注册接口级（兼容老客户端）
    # instance ：只注册应用级（新模型，需元数据服务）
    # all      ：双注册（默认，迁移期用）
    register-mode: all
  registry:
    address: nacos://127.0.0.1:8848
```

消费端的迁移步骤由 `MigrationStep` 控制，源码里只有三个值：

```java
public enum MigrationStep {
    FORCE_INTERFACE,     // 只走接口级：回滚/兜底
    APPLICATION_FIRST,   // 优先应用级，没有则回退接口级（默认）
    FORCE_APPLICATION    // 只走应用级：收敛完成
}
```

```yaml
dubbo:
  application:
    service-discovery:
      migration: FORCE_APPLICATION   # 也可用迁移规则动态下发
```

**机制**：`MigrationRule` 读取 `dubbo.application.service-discovery.migration` 作全局默认步骤（3.2.6 第 181 行），叠加注册中心规则；`MigrationInvoker` 在 `APPLICATION_FIRST` 下同时持有两套 Invoker，按可用性切换——所谓「消费者自动感应」，就是同时订阅两套后做选择。

**边界与代价**：

- 注册中心里地址数量**翻倍**，ZK 节点数、Nacos 服务数都涨；小集群无所谓，大集群要算容量；
- 应用级发现依赖**元数据服务**（MetadataService）和「接口 → 应用」映射，映射缺失时消费者会退化成接口级；
- 双订阅期间，同一实例可能同时出现在两套列表里，**必须去重**（3.3.5 有 `Remove duplicated invokers in registry notification` 修复，说明这曾是真实问题）；
- `FORCE_APPLICATION` 一旦下发，老版本消费者（只认接口级）会直接找不到地址——**收敛前必须确认集群里没有 2.x 消费者**。

**实践/追问**：面试问「双注册的原理」，答「提供者同时写两套地址 + 消费者同时订阅两套并按 `APPLICATION_FIRST` 决策」即可；再追「怎么判断能不能收敛」，答「看注册中心里接口级地址的订阅方是否只剩 3.x，或看 QOS/监控里 `migration` 步骤的分布」。

### 3.5 阶段三：协议灰度

**结论**：注册模型和协议是两条独立的迁移线。**应用级发现可以在 dubbo 协议上完成，Triple 也可以在接口级发现下跑**；但长期看，Triple + 应用级发现才是云原生的目标形态。

| 步骤 | 提供者 | 消费者 | 风险 |
| --- | --- | --- | --- |
| 1. 双协议暴露 | `dubbo` + `tri` 同端口或不同端口 | 仍用 `dubbo` | 端口/线程资源翻倍 |
| 2. 新消费者用 tri | 不变 | 新服务 `protocol=tri` | Triple 的序列化/异常语义与 dubbo 不同 |
| 3. 老消费者切 tri | 不变 | 改 `protocol=tri`，灰度 | 老客户端不支持 tri，必须同版本升级 |
| 4. 下线 dubbo | 移除 `dubbo` 协议 | 全部 tri | 回滚窗口关闭 |

```yaml
dubbo:
  protocols:
    dubbo:
      name: dubbo
      port: 20880
    tri:
      name: tri
      port: 50051
  provider:
    # 迁移期可让同一服务同时暴露两种协议
    protocol: dubbo,tri
```

**边界**：

- **Triple 不是「换个序列化」**：它改变了错误模型（HTTP status + grpc-status）、超时语义、流控与背压；老代码里依赖 `RpcException` 错误码的分支要重测；
- **Triple 的两种模式**（IDL/Protobuf 与 Java 接口）能力不同，跨语言必须走 IDL，细节见 [Triple 与跨语言](triple-and-cross-language.md)；
- **网关与 Mesh 只认 HTTP 语义**：老 dubbo 协议过 Envoy 只能做 L4 转发，享受不到 L7 路由/重试；要吃到 Mesh 红利，必须先上 Triple。

**实践**：先让**非核心、无状态、调用方少**的服务切 tri；核心交易链路放到最后。切换前用契约测试比对「同输入下 dubbo 与 tri 的返回/异常」。

### 3.6 阶段四：收敛与清理

收敛完成的标志：注册中心里该应用只剩应用级实例（`register-mode=instance`）；消费端 `migration=FORCE_APPLICATION` 且无回退日志；接口级地址的订阅方为 0；至少经过一个完整的发布周期与一次故障演练。

**回滚设计**：保留 `register-mode=all` 的能力一个版本周期；把 `FORCE_INTERFACE` 作为应急开关；不要在同一批次里同时改「注册模型 + 协议 + 序列化」。

### 3.7 3.3 的破坏性变更（3.2 → 3.3）

**结论**：从 3.2 升 3.3 多数项目只改依赖版本，但官方兼容指南列出六项会改变行为的变更，**不要和 2.x → 3.x 的迁移混为一谈**。

| 变更（3.2 → 3.3） | 影响 | 处理 |
| --- | --- | --- |
| **原 REST 协议移除** | 提供者需改用 `tri`；消费者仍要 REST 时加 `org.apache.dubbo.extensions:dubbo-rpc-rest` | 协议名改 `tri`，能力由 Triple REST 承接 |
| **ZooKeeper 3.4 支持移除** | Curator 必须升 5.x，旧 curator4 组合不可用 | 换 `dubbo-zookeeper-curator5-spring-boot-starter` + ZK 3.8+ |
| **JDK 序列化默认不支持** | 需显式加 `dubbo-serialization-jdk`，且要接受反序列化漏洞风险 | 优先 Protobuf / Hessian2 |
| **Nacos legacy 订阅默认关闭** | 不再订阅 2.7.3 及更早版本的兼容服务名 | `-Dnacos.subscribe.legacy-name=true` 恢复 |
| **`register=false` = 永不注册** | QoS `/online` 手工上线也失效 | `delay=-1` + `-Ddubbo.application.manual-register=true` |
| **`dubbo-native-plugin` 并入 `dubbo-maven-plugin`** | 原生镜像与 Protobuf 插件统一 | 只换 `artifactId`，配置不变 |

**边界**：这六项是「行为变化」，不是「编译错误」——升级后能启动，但 REST 消费者、ZK 3.4 集群、JDK 序列化调用方会在运行期才暴露；3.8 节的移除/改名表是接口与 SPI 层面的清单，两者互补。

### 3.8 移除与改名的 API / SPI

| 2.x | 3.x | 处理方式 |
| --- | --- | --- |
| `com.alibaba.dubbo.*` | `org.apache.dubbo.*` | 3.x 保留大部分适配，但新代码必须用新包名 |
| `@Reference` | `@DubboReference` | 旧注解仍可用，建议替换避免与 Spring 的 `@Reference` 冲突 |
| `@Service` | `@DubboService` | 同上，避免与 Spring `@Service` 混淆 |
| `EventDispatcher` / `EventListener` | **已移除** | 事件总线机制删除，改写为对应功能的扩展 |
| `Filter`（消费端） | `ClusterFilter`（可选迁移） | 方法签名一致；不依赖远端 IP 的逻辑建议迁到 `ClusterFilter`，大集群省内存 |
| `Router` | `StateRouter`（可选迁移） | 新路由抽象，性能与内存更好 |
| 2.7 的应用级发现 | 3.x 应用级发现 | **升级前先关闭 2.7 的实验特性**，格式不保证互通 |
| `dubbo-dependencies-zookeeper-curator5` | `dubbo-zookeeper-curator5-spring-boot-starter` | 3.3.3 起旧构件移除；3.3 起 ZK 3.4 也不再支持 |
| 原 REST 协议（`rest`） | **已移除**，由 `tri` 的 REST 能力承接 | 提供者改协议名；消费者需 `org.apache.dubbo.extensions:dubbo-rpc-rest` |
| JDK 序列化 | **默认不提供** | 需显式引 `dubbo-serialization-jdk`，且存在反序列化安全风险 |

**边界**：`Filter` → `ClusterFilter` 是「可选优化」，不是「必须迁移」；老 `Filter` 在 3.x 仍能工作，只是每个实例都持有一份带地址的 Invoker，大集群内存更高。

### 3.9 常见踩坑

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 启动报 `Duplicate registration` / 地址翻倍 | 同时引了 starter 和手动注册中心依赖 | 删掉手动依赖，只留 starter |
| 消费者拿不到新实例 | 应用名与 K8s Service 名不一致，或元数据服务端口不通 | 对齐应用名；检查 `metadataServicePort` 与网络策略 |
| `No provider available` 但注册中心有地址 | `FORCE_APPLICATION` 下应用级列表为空，且禁用了回退 | 临时切 `APPLICATION_FIRST` 或 `FORCE_INTERFACE` |
| 反序列化被拒 | 3.x 序列化白名单默认更严 | 配 `security/serialize.allowlist` 或调整 `serialize-check-status` |
| Spring Boot 3 启动报 `javax.*` 找不到 | 依赖里有未适配 Jakarta 的二方库 | 升级二方库或排除旧 servlet 依赖 |
| JDK 17 启动报 `InaccessibleObjectException` | 反射访问 JDK 内部 API | 加 `--add-opens`，并推动去掉反射 |
| Nacos 连不上 | Server 仍是 1.x | 先升 Nacos Server 到 2.x |
| ZK 启动报 curator 版本冲突 | 同时引了 curator4 与 curator5 | 统一用 curator5 starter，排除旧 curator |
| Native Image 启动报反射缺失 | 动态代理/反射未注册 | 用 `dubbo-maven-plugin` 生成 AOT 元数据，补充 `reflect-config` |

### 3.10 升级的工程节奏

**结论**：按「非核心提供者 → 核心提供者 → 消费者 → 应用级收敛 → 协议切 tri」五批推进，每批之间留一个完整流量高峰与一次回滚演练；**先升下游（提供者）再升上游**。批次间隔不是「等一天」，没有回滚预案的升级等于把生产当测试环境。

---

## 4. 云原生路线：Kubernetes、xDS 与 Mesh

### 4.1 三条部署形态

```mermaid
flowchart LR
    subgraph A["形态一：SDK + 注册中心"]
        A1["业务进程 + Dubbo SDK"] --> A2["Nacos / ZK / K8s API"]
    end
    subgraph B["形态二：Proxyless"]
        B1["业务进程 + Dubbo SDK<br/>内含 xDS client"] --> B2["istiod"]
    end
    subgraph C["形态三：Sidecar"]
        C1["业务进程"] --> C2["Envoy"]
        C2 --> C3["istiod"]
    end
```

| 形态 | 治理在哪 | 多语言 | 额外跳数 | 适用 |
| --- | --- | --- | --- | --- |
| SDK + 注册中心 | 进程内 | 差（每语言一套 SDK） | 0 | Java 为主、VM/K8s 均可 |
| Proxyless | SDK 内 + xDS 控制面 | 取决于各语言 SDK 的 xDS 实现 | 0 | K8s、性能敏感、已用 Istio |
| Sidecar | Envoy | 好（语言无关） | 2（进出各一跳） | 多语言、要统一治理、有平台团队 |

**结论**：三者不是替代关系，而是「治理能力放在哪」的三个位置。Dubbo 3.x 同时支持三者，但不代表每个团队都该走最右边。

### 4.2 Kubernetes 原生服务发现

**结论**：在 K8s 里，Dubbo 可以把「注册中心」换成 Kubernetes 本身——用 Service/Endpoints 表达实例列表，用 Pod 注解携带元数据，从而省掉 Nacos/ZK 一套中间件。

**机制**（3.2.6 源码）：

- `KubernetesRegistryFactory` 以 SPI 名 `kubernetes` 注册，`KubernetesRegistry` 负责注册；
- `KubernetesServiceDiscovery` 继承 `AbstractServiceDiscovery`，用 fabric8 的 `SharedIndexInformer` **watch `Service` 与 `Pod`**；
- 实例地址来自 `Endpoints` 的 `EndpointSubset`（address + port），元数据放在 Pod 的 `io.dubbo/metadata` 注解里（`KUBERNETES_PROPERTIES_KEY`）；
- 因此**应用名必须与 Service 名一致**，否则订阅方按应用名找不到 Endpoints。

```yaml
dubbo:
  application:
    name: order-provider        # 必须与 K8s Service 名一致
    register-mode: instance     # K8s 场景建议只注册应用级
  # 集群内由 dubbo-registry-kubernetes 通过 ServiceAccount 访问 API Server，
  # 通常不再配置 Nacos/ZK 地址；若同时配置，多个注册中心会并行工作。
```

**边界与代价**：需要 RBAC 授权 `get/list/watch` Service、Pod、Endpoints，权限不足时表现为「启动正常但看不到实例」；K8s 的 Service 是 L4 概念，**没有接口级语义**，多接口应用靠元数据映射，映射错了就是「调到了应用却找不到方法」；跨集群/跨命名空间需要 `ServiceExport`/MCS 或网格，Dubbo 原生 registry 不解决；本地开发没有 K8s API，必须准备直连或 Nacos 的 fallback。

**实践**：K8s 场景优先「应用级 + 元数据」，别再开接口级双注册；用 `dubbo.application.qos-accept-foreign-ip` 配合探针，让 K8s 正确判断存活。

### 4.3 Proxyless Mesh：SDK 直接说 xDS

**结论**：Proxyless 是「不要 Sidecar，但要让控制面统一管流量」——Dubbo SDK 内置 xDS 客户端，直接向 istiod 订阅 CDS/EDS/RDS，进程间仍然是点对点直连。

**机制**：

```yaml
dubbo:
  application:
    name: order-consumer
    metadata-service-port: 20885
    qos-accept-foreign-ip: true       # 让 K8s 探针能访问
  registry:
    address: xds://istiod.istio-system.svc:15012
    # secure: plaintext              # 默认走 TLS，调试时可显式明文
  protocol:
    name: tri
    port: 50052
```

```java
// 原生 xDS 只认「应用」，不认「接口」，必须显式告诉它接口来自哪个应用
@DubboReference(version = "1.0.0", providedBy = "order-provider")
private OrderService orderService;
```

机制上，`dubbo-xds` 模块实现 xDS 客户端，把 Endpoints 转成 Dubbo 的 `ServiceInstance`；路由规则来自 Istio 的 `VirtualService`/`DestinationRule`，Dubbo 侧只负责执行。官方明确 Proxyless 目前**只在 Kubernetes 环境**支持（示例文档原话），且 Istio 安装时要启用 `first-party-jwt` 或对应的认证配置。

**边界与代价**：**接口→应用映射要手工维护**（`providedBy` 是迁移期补丁）；**原生治理折损**（标签路由、方法级超时、参数级路由、泛化调用、隐式参数在 xDS 里没有对应表达）；**控制面上限**（Istio CRD 表达不了「按接口方法灰度」）；**排障链路长**（控制面 → xDS → SDK 三层）。

### 4.4 Sidecar Mesh：Dubbo 退化成 RPC 库

**结论**：Sidecar 模式下，服务发现、负载均衡、路由、mTLS 全部下沉到 Envoy，Dubbo 只保留「业务 API + RPC 通信」；这是多语言统一治理最彻底、也是运维最重的一条路。

```bash
# 开启命名空间自动注入
kubectl label namespace dubbo-demo istio-injection=enabled

# 验证 sidecar 是否注入
kubectl get pods -n dubbo-demo   # READY 应为 2/2
```

**机制**：Dubbo 进程与 Envoy 同 Pod；Envoy 拦截进出流量，按 xDS 下发的 Listener/Route/Cluster 做转发。Dubbo 侧的注册中心可以完全去掉（地址由 Envoy 解析），也可以保留做兜底。

**边界**：

- **只有 HTTP 系协议能吃到 L7**：Triple、gRPC、REST 过 Envoy 能做路由/重试/超时；**老 dubbo 私有协议只能当 TCP 代理**，Envoy 看不懂方法名，做不了按接口/方法的路由；
- **两跳延迟**：每个请求多两次 localhost 转发与一次用户态处理，P99 敏感场景要实测；
- **生命周期复杂**：Sidecar 启动顺序、就绪探针、优雅停机都要和业务进程编排；
- **资源成本**：每个 Pod 一份 Envoy 内存/CPU，实例多时是实打实的账单。

### 4.5 与 Istio 的关系与边界

| 维度 | Istio 提供 | Dubbo 提供 | 边界 |
| --- | --- | --- | --- |
| 控制面 | 服务发现、证书、流量规则、遥测 | 可用 Istio，也可用 Dubbo 定制控制面 | 二者选一，别同时下发冲突规则 |
| 数据面 | Envoy（Sidecar） | Dubbo SDK（Proxyless） | Proxyless 没有 Envoy |
| 服务模型 | K8s Service / 应用 | 接口 + 应用 + 方法 | Istio 不认识「接口方法」 |
| 治理粒度 | 应用/端口/Header | 接口/方法/参数/标签 | 细粒度治理是 Dubbo 的强项 |
| 多语言 | 语言无关 | 依赖各语言 SDK | Sidecar 更彻底 |

**一句话**：Istio 是「以应用为中心」的流量治理，Dubbo 是「以接口方法为中心」的服务治理。Proxyless 把两者拼在一起，**拼缝处就是能力折损发生的地方**。

### 4.6 什么时候 SDK 足够，什么时候要 Mesh

| 条件 | 结论 |
| --- | --- |
| 单语言 Java、服务 < 100、已有 Nacos/ZK | **SDK 足够**，Mesh 的收益兑现不了 |
| K8s、要复用 Istio 的证书/可观测、性能敏感 | **Proxyless** |
| 多语言（Go/Python/Node 混部）、要统一 mTLS 与流量规则 | **Sidecar** |
| 存量 dubbo 私有协议、短期不能改 Triple | 先迁 Triple，再谈 Mesh；否则只有 L4 |
| 没有平台团队、没人能排 istiod/xDS | **不要上 Mesh** |
| 服务 < 20、团队 < 10 人 | 模块化单体或 SDK，Mesh 是负债 |

---

## 5. 多语言生态

### 5.1 成熟度矩阵

**结论**：Dubbo 的多语言是「Triple 协议先行、治理能力后补」，Java 之外的 SDK 能跑通主链路，但**不要假设治理能力对齐**。

| SDK | 最新发行（写作时） | 成熟度 | 协议 | 治理能力 | 备注 |
| --- | --- | --- | --- | --- | --- |
| Java | 3.3.7 | **生产级** | dubbo、tri、rest | 全量 | 参考实现，新特性首发 |
| Go（dubbo-go） | v3.3.2（2026-08） | **生产可用**（社区口径） | tri、dubbo | 发现、路由、LB、Mesh 较好 | 要求 Go 1.25；v3.3.2 移除 legacy `config` 包 |
| Rust（dubbo-rust） | 0.2.0 | 早期 | tri | 基础调用 + Mesh 方向 | 定位高性能/Mesh 接入 |
| Python（dubbo-python） | 3.0.0b1 | **beta** | tri | 基础调用 | 3.0 是全新重写，面向 AI 场景优化 |
| Node.js | 下载页未列版本 | 不可用于生产 | — | — | 仓库存在，但无正式发行版可引用 |

> 数据来源：Java/Rust/Python 见官方 [版本发布页](https://dubbo.apache.org/zh-cn/download/)；Go 以 Go module proxy / GitHub Release 为准（v3.3.2，2026-08，官方下载页可能滞后）；Node.js 无可用发行版。

### 5.2 Triple 是互通的桥

**结论**：跨语言只走 Triple + Protobuf（IDL 模式）。Java 接口模式（无 IDL）是 Java 生态的便利，不是跨语言契约。

| 方式 | 契约 | 跨语言 | 适用 |
| --- | --- | --- | --- |
| Triple + Protobuf（IDL） | `.proto` | 是 | 多语言、对外、长期演进 |
| Triple + Java 接口 | Java 接口 | 否（需同构 SDK） | Java 内部快速接入 |
| dubbo 协议 + Hessian2 | Java 接口 | 弱（各语言 Hessian 实现不一） | 存量 Java 系统 |

**机制**：Triple 基于 HTTP/2，复用 gRPC 的 `application/grpc+proto` 帧格式与状态码，因此与 gRPC 在线路上兼容；gRPC 客户端可以直接调 Dubbo 的 tri 服务，反之亦然（受限于方法名/路径映射与元数据）。细节见 [Triple 与跨语言](triple-and-cross-language.md)。

### 5.3 跨语言的能力折损

| 能力 | Java | Go | Rust/Python | 折损说明 |
| --- | --- | --- | --- | --- |
| 接口级泛化调用 | 完整 | 部分 | 无/实验 | 泛化依赖 Java 反射与 `GenericService` |
| 标签路由/条件路由 | 完整 | 部分 | 无 | 规则解析与执行器各语言独立实现 |
| 方法级超时/重试 | 完整 | 部分 | 基础 | 跨语言时以接口级为主 |
| 隐式参数（attachment） | 完整 | 部分 | 有限 | 上下文透传依赖各 SDK 实现 |
| 序列化扩展（Hessian2/Fastjson2） | 完整 | 部分 | 仅 Protobuf/JSON | 非 Java 语言基本只认 Protobuf |
| Mesh/Proxyless | 完整 | 较好 | 实验 | Rust 定位 Mesh，Python 尚早 |
| 可观测（Metrics/Tracing） | 内置 | 部分 | 基础 | 跨语言统一要靠 OTel |

**边界**：跨语言项目最常见的错误，是「用 Java 的治理语义去要求 Go 服务」——标签路由在 Go 侧可能不生效，方法级限流可能只到接口级。**契约用 Protobuf，治理用控制面（Mesh）或最小公约数（接口级超时/重试）**。

---

## 6. 横向对比：Dubbo / Spring Cloud / gRPC / Thrift / SOFA RPC / Motan

### 6.1 一张总表

**结论**：这几个东西不在同一个抽象层——Dubbo 和 SOFA RPC/Motan 是「RPC + 治理」框架，Spring Cloud 是「HTTP 微服务组件集合」，gRPC 是「协议 + 代码生成」，Thrift 是「IDL + 协议」。**先分清层，再谈选型。**

| 维度 | Dubbo 3.3 | Spring Cloud（OpenFeign + LoadBalancer + Gateway） | gRPC | Apache Thrift | SOFA RPC / Motan |
| --- | --- | --- | --- | --- | --- |
| 契约 | Java 接口（jar）或 Protobuf | 注解 + OpenAPI（弱契约） | `.proto` IDL | `.thrift` IDL | Java 接口（SOFA） / IDL（Motan-go） |
| 默认协议 | dubbo 私有 TCP；tri = HTTP/2 | HTTP/1.1 + JSON | HTTP/2 + Protobuf | TBinary/TCompact over TCP | Bolt（类 dubbo）；Motan2 |
| 序列化 | Hessian2、Protobuf、Fastjson2 | JSON | Protobuf | Thrift Binary/Compact | Hessian2/Protobuf |
| 服务发现 | 内置（Nacos/ZK/K8s/xDS） | 组件拼装（Nacos/Eureka/Consul） | 不自带（xDS 或自定义 resolver） | 不自带（常配 ZK） | 自带（SOFARegistry / ZK） |
| 负载均衡 | 内置 6+ 策略 | Spring Cloud LoadBalancer | 客户端 pick_first/round_robin 或 xDS | 需自建 | 内置 |
| 治理 | 路由、灰度、限流、熔断、容错、方法级配置 | Resilience4j + Gateway 过滤器，偏 HTTP 层 | 几乎不管，交给 Mesh/自建 | 无 | 路由、灰度、限流（SOFA 较全） |
| 跨语言 | Java 为主，Triple 改善 | 任何语言可发 HTTP | 官方 10+ 语言 | 官方多语言 | SOFA 以 Java 为主；Motan-go 支持 Go |
| 可观测 | 内置 Metrics/Tracing/AccessLog | Micrometer + Micrometer Tracing | 拦截器 + OTel | 需自建 | SOFA 有 SOFATracer |
| 生态/社区 | Apache 顶级项目，国内大厂广泛 | Spring 官方 + Netflix/Alibaba 组件 | CNCF，语言中立 | Apache，活跃度下降 | 蚂蚁/微博主导，社区较小 |
| 学习/运维成本 | 中高（概念多、组件多） | 中（组件多但 HTTP 直观） | 低~中（协议简单，治理要另搭） | 中（IDL + 自建治理） | 中高（绑定自家生态） |
| 适用规模 | 中大型 Java 微服务 | 中小型、Spring 全家桶 | 多语言、流式、强契约 | 遗留系统、内部 RPC | 金融/互联网内部，已有生态 |

### 6.2 七个维度拆开看

**（1）协议与性能**

dubbo 协议是 TCP 长连接 + 私有头，开销在序列化与线程切换；Triple/gRPC 是 HTTP/2 多路复用，开销在 HPACK 与流控；Spring Cloud 的 HTTP/1.1 keep-alive 则有文本解析、头部冗余与队头阻塞。**边界**：跨方案比 QPS 的数字基本没有意义——序列化对象大小、连接数、线程模型、压测客户端都会改变结论。**要比就比「同一契约、同一 payload、同一并发」下的 P99 与 CPU。**

**（2）服务发现**

Dubbo 是应用级 + 接口级双模型，内置 Nacos/ZK/K8s/xDS；Spring Cloud 走 `DiscoveryClient` 抽象（Nacos/Eureka/Consul 都是插件，**没有接口级概念**）；gRPC 核心库不带注册中心，靠 xDS 或 `NameResolver`；Thrift 完全不管，通常配 ZK 自己写；SOFA 用 SOFARegistry，Motan 用 ZK/Consul。

**（3）负载均衡与治理**

Dubbo 内置客户端负载均衡、标签/灰度路由、方法级超时重试、限流熔断与泛化调用；Spring Cloud 靠 LoadBalancer + Gateway + Resilience4j，方法级能力弱；gRPC 只有调用级 deadline，治理靠 xDS/Mesh；Thrift 基本没有；SOFA 较全、Motan 部分。

**（4）跨语言**

Dubbo 的跨语言是「Triple 追上来」，gRPC/Thrift 是「生来跨语言」。**如果团队 60% 以上不是 Java，Dubbo 的治理优势会被 SDK 成熟度抵消。**

**（5）可观测**

Dubbo 3.2+ 内置 Metrics/Tracing/AccessLog；Spring Cloud 靠 Micrometer；gRPC/Thrift 要拦截器 + OTel。开箱即用 Dubbo 最高，跨语言统一仍靠 OTel。

**（6）生态与社区**

Dubbo 是国内金融/互联网使用最广的 Apache 顶级项目；Spring Cloud 组件最全，但 **OpenFeign 已进入维护模式**（官方推荐 HTTP Interface/RestClient）；gRPC 是 CNCF 云原生事实标准，治理靠 Mesh；Thrift 生态弱；SOFA/Motan 绑定自家技术栈，外部团队接手成本高。

**（7）学习与运维成本**

| 方案 | 学习曲线 | 运维面 | 排障难度 |
| --- | --- | --- | --- |
| Dubbo | 陡（十层、URL、SPI） | 注册中心 + 配置中心 + 控制台 | 中高（链路长） |
| Spring Cloud | 平缓（HTTP 直观） | 组件多但成熟 | 中（HTTP 可抓包） |
| gRPC | 平缓（协议简单） | 治理要另搭 | 中（二进制需工具） |
| Thrift | 中（IDL + 生成） | 自建多 | 高 |
| SOFA/Motan | 陡（生态绑定） | 自建/厂商 | 高 |

### 6.3 组合而非二选一

真实架构几乎不会「只选一个」：

```mermaid
flowchart LR
    C["浏览器 / 第三方"] --> G["Spring Cloud Gateway / APISIX"]
    G -->|"REST / HTTP"| S1["对外服务"]
    G -->|"Triple / gRPC"| S2["内部服务"]
    S2 -->|"Dubbo SDK 治理"| S3["Java 核心服务"]
    S2 -->|"Triple"| S4["Go / Python 服务"]
```

常见组合：**Dubbo 做东西向、Gateway 做南北向**（内部高频走 Dubbo，对外统一 HTTP）；**Dubbo + gRPC**（Triple 线缆兼容，Java 用 Dubbo 治理，非 Java 用 gRPC 客户端）；**Dubbo + Mesh**（SDK 保留方法级治理，Mesh 管 mTLS/流量）；**Spring Cloud + Dubbo**（Spring Cloud 管配置/网关/安全，Dubbo 管 RPC）。

### 6.4 对比的边界：benchmark 不能跨场景搬运

- 3.2.0 Release note 说「Dubbo 协议比 3.1 快最多 10 倍」「Triple 与 gRPC-Java 相当」——这是**特定基准下的官方口径**，不是「Dubbo 比 gRPC 快 10 倍」；
- HTTP/2 多路复用在高并发下优势明显，但单连接队头阻塞、流控窗口、连接数配置都会改变结果；Protobuf 的体积优势也取决于字段编号与数据分布。
- **面试里最稳的说法**：「性能差异主要来自序列化与连接模型，具体倍数必须同契约、同 payload、同并发实测；Dubbo 的优势在治理，不在绝对 QPS。」

---

## 7. 什么时候不该用 Dubbo

### 7.1 五类明确不该用的场景

| 场景 | 为什么不该用 | 更合适的选择 |
| --- | --- | --- |
| 服务数 < 5、团队 < 10 人 | RPC 把「方法调用」变成「网络问题」，治理收益为负 | 模块化单体、进程内调用 |
| 异构语言为主（Java 占比低） | Dubbo 治理能力在非 Java SDK 上折损，等于只用了个慢 HTTP | gRPC + Mesh，或 REST |
| Serverless / 冷启动极敏感 | JVM 启动 + 类加载 + 连接建立，native image 也难做到毫秒级 | HTTP 函数、Go/Rust 服务 |
| 团队没有治理诉求 | 只用「远程调用」，却要维护注册中心/配置中心/控制台 | OpenFeign/REST、gRPC |
| 只做对外 OpenAPI | 对方没有 Java jar，接口契约不成立 | REST/OpenAPI、Triple + 网关 |

### 7.2 成本账

| 成本项 | 具体内容 | 什么时候划算 |
| --- | --- | --- |
| 学习 | 十层架构、URL、SPI、路由/容错语义 | 团队要长期做微服务 |
| 升级 | 推动所有业务方升 SDK、双注册迁移 | 服务数多、统一平台 |
| 运维 | 注册中心、配置中心、控制台、监控 | 有平台团队 |
| 排障 | 20+ 帧调用栈、序列化/线程模型问题 | 有 SRE/中间件团队 |

**一句话**：Dubbo 买的是治理下限，付的是运维上限；规模与团队能力没到，这笔交易就是亏的。

### 7.3 替代方案对照

只要远程调用、不要治理 → gRPC/REST；多语言 + 流式 → gRPC（+ xDS/Mesh）；要 Spring 生态快速上线 → Spring Cloud；已有 SOFA/Motan 生态 → 沿用，别为「技术先进」迁移。

---

## 8. 安全与合规

### 8.1 传输安全：TLS 与 mTLS

**结论**：Dubbo 支持在协议层开启 TLS；mTLS 的双向认证在 Mesh 模式下由 Sidecar/控制面统一做，SDK 模式下要自己管证书。

```yaml
dubbo:
  protocol:
    name: tri
    port: 50051
    ssl-enabled: true
    # keystore / truststore 的具体参数按版本与实现配置
```

| 模式 | 谁做 TLS | 证书管理 | 适用 |
| --- | --- | --- | --- |
| SDK + TLS | Dubbo（`ProtocolConfig#ssl-enabled`） | 自建 CA / 证书轮转 | VM、内网 |
| Proxyless | SDK（xDS 下发证书） | Istio CA / SDS | K8s |
| Sidecar | Envoy（mTLS） | Istio CA 自动轮转 | K8s、多语言 |

**边界**：`ssl-enabled` 是**协议级**开关，开了之后该端口只接受 TLS；3.1 的端口复用允许同一端口跑多协议，3.2.18 新增了「端口复用时拒绝非 TLS 客户端」的能力（**是否默认启用未见官方说明，未核验**），升级前要实测老客户端。TLS 只保证链路加密与对端证书可信，**不解决「这个调用方有没有权限调这个方法」**——授权是另一层；证书轮转是事故高发区，Mesh 之外要自建轮转与告警。

### 8.2 认证：Token 与 JWT

| 机制 | 实现 | 强度 | 适用 |
| --- | --- | --- | --- |
| Token | `TokenFilter` + URL 参数 `token` | 弱：共享密钥，能防「未知调用方」，不能标识用户 | 内网基础隔离 |
| JWT / Spring Security | `dubbo-spring-security`；3.3.6 起 `dubbo-spring6-security` | 中：可携带身份与权限声明 | 需要按身份授权 |
| SSLSession 传递 | 3.3.4 起 `Invocation` 可带 `SSLSession` | 中：可做证书级权限判断 | 自定义鉴权 |

**机制**：`TokenFilter` 在提供端校验 `Invocation` 附件里的 token 是否等于 URL 上的 token；它不关心「谁在调」，只关心「有没有带对暗号」。要按用户/租户授权，得用 JWT 或 mTLS 身份，再把身份放进 `RpcContext` 的 attachment 往后传。

**边界**：Token 会出现在 URL 里，可能进注册中心/日志；**生产不要把 token 当唯一安全边界**，它只是「防误连」的护栏。

### 8.3 序列化白名单：Dubbo 最实际的安全战场

**结论**：Java 反序列化是 RPC 框架最大的攻击面。Dubbo 3.x 提供「允许列表 + 检查模式」两道闸，默认策略随版本收紧。

| 配置 | 作用 | 取值 |
| --- | --- | --- |
| `dubbo.application.serialize-check-status` | 检查模式 | `STRICT` / `WARN` / `DISABLE`（3.2.6 `DefaultSerializeClassChecker` 支持这三档） |
| `security/serialize.allowlist` | 类级允许列表文件 | 每行一个类/包 |
| `security/serialize.blockedlist` | 类级阻止列表 | 每行一个类/包 |
| `dubbo.security.serialize.blockAllClassExceptAllow` | 只允许白名单 | `true` 时最严 |
| `dubbo.security.serialize.allowedClassList` / `blockedClassList` | 动态允许/阻止列表 | 逗号分隔 |

```properties
# 最严模式：只允许白名单内的类反序列化
dubbo.application.serialize-check-status=STRICT
dubbo.security.serialize.blockAllClassExceptAllow=true
```

**机制**（3.2.6 / 3.3 源码）：`DefaultSerializeClassChecker` 在反序列化前校验类名；`AllowClassNotifyListener` 的 `DEFAULT_STATUS` 在 3.2.6 与 3.3 中都是 `STRICT`，**3.3 的基线因此是 hessian2 + STRICT 白名单**（3.3 兼容指南把默认序列化从 fastjson2 改回 hessian2），但早期版本的默认值有过 `WARN` 表述，**升级时不要依赖默认值，显式配置**。Hessian2 与 Fastjson2 各有自己的安全检查器（`Fastjson2SecurityManager`），白名单是共同入口。

**边界**：白名单太严会让「新增 DTO 忘登记」变成线上故障，要有启动期自检与灰度；`DISABLE` 等于关掉闸门，只应在完全可信的内网、且已用 Protobuf 的场景使用；**最彻底的做法是换 Protobuf/Triple**——schema 外置，不按类名实例化，攻击面天然小得多。

### 8.4 CVE 响应与升级策略

| 动作 | 做法 |
| --- | --- |
| 订阅 | Apache Dubbo security announcements、GitHub Security Advisories、`dev@dubbo.apache.org` |
| 分级 | 按 CVSS + 是否可达（是否暴露公网、是否用了受影响模块）定优先级 |
| 修复 | 优先升到当前维护线的最新补丁（3.3.x / 3.2.x），不要自己在旧版本上打补丁 |
| 验证 | 升级后用契约测试 + 回归 + 灰度；重点验证序列化、注册中心、协议兼容 |
| 兜底 | 短期无法升级时，用 WAF/网络策略/白名单降低可达性，并记录风险接受 |

**边界**：2.7/3.0 已停止维护，3.1 仅安全维护；**还在 2.7 的系统，安全合规本身就是升级的最强理由**。Dubbo 的 CVE 很多落在传递依赖（Fastjson、Netty、ZooKeeper），`dependency:tree` 与 SCA 要一起做。

### 8.5 合规检查清单

- [ ] 传输与认证：内网也开 TLS？跨信任域 mTLS？Token/JWT/mTLS 至少一层？token 是否进了日志/注册中心？
- [ ] 授权、序列化与依赖：方法级权限是否校验（而不是只靠网络可达）？是否开 `STRICT` + 白名单、还有没有 `DISABLE` 遗留？SCA 是否覆盖传递依赖与已知 CVE，AccessLog 是否脱敏？

---

## 9. 选型决策树

```mermaid
flowchart TD
    A["需要服务间调用"] --> B{"服务数 < 5<br/>且无治理诉求?"}
    B -->|是| B1["模块化单体 / 进程内调用"]
    B -->|否| C{"主要是对外 OpenAPI<br/>或浏览器直连?"}
    C -->|是| C1["REST / OpenAPI<br/>+ 网关"]
    C -->|否| D{"语言栈"}
    D -->|"Java 为主"| E{"部署形态"}
    D -->|"多语言"| F{"有平台团队<br/>且已用 K8s?"}
    E -->|"VM / 传统 IDC"| E1["Dubbo SDK<br/>+ Nacos / ZK"]
    E -->|"K8s"| E2{"要复用 Istio<br/>且性能敏感?"}
    E2 -->|是| E3["Proxyless Mesh<br/>xDS + Triple"]
    E2 -->|否| E4["Dubbo SDK<br/>+ K8s Service 发现"]
    F -->|是| F1["Sidecar Mesh<br/>Envoy + Triple"]
    F -->|否| F2["gRPC + 自建/轻量治理"]
    E1 --> G{"需要流式 / 跨语言?"}
    E4 --> G
    G -->|是| G1["Triple（IDL）"]
    G -->|否| G2["dubbo 协议或 Triple"]
```

决策树的三个判断轴，按优先级：**规模与治理诉求**（没到规模，任何 RPC 都是过度设计）→ **语言栈**（多语言优先 gRPC/Mesh，不要硬推 Java SDK）→ **部署形态与团队能力**（Mesh 的前提是 K8s + 平台团队，不是「想上就上」）。决策树给的是默认路径，迁移成本、组织架构、合规要求都会覆盖树上的结论。

---

## 10. 边界：三个不能脱离场景的结论

### 10.1 性能对比不能脱离场景

**结论**：「Dubbo 比 Spring Cloud 快 N 倍」只在「二进制 vs JSON、长连接 vs HTTP/1.1、同机压测」的特定组合下成立；「Triple 与 gRPC 相当」官方用的是「comparable」；「Native Image 启动快 10 倍」的代价是峰值吞吐、反射配置与构建时间。**正确姿势**：先定义 SLO（P99、吞吐、错误率），再用自己的契约与流量模型压测——没有场景的性能数字，都是营销数字。

### 10.2 Mesh 的延迟与运维成本

Proxyless 省掉两跳，但 SDK 内的 xDS 解析、连接池、线程模型仍有开销；Sidecar 的两跳在局域网是百微秒级，但 Envoy 的 CPU 争抢、连接数、TLS 握手会放大尾延迟；控制面故障时存量流量通常可继续（xDS 有缓存），但**变更停摆**，证书过期则是全量故障。**判断口径**：延迟敏感型业务优先 Proxyless 或纯 SDK；治理复杂、多语言多的业务优先 Sidecar。

### 10.3 跨语言场景下 Dubbo 治理能力的折损

**结论与一句话**：Java 侧完整的方法级路由/超时、泛化调用、隐式参数，在跨语言侧大多降级为接口级或不可用；Dubbo 的治理是「Java 优先」的治理，跨语言时**要么接受能力降级，要么把治理下沉到 Mesh**。

---

## 11. 高频追问集

**Q1：Dubbo 3 相比 2.7 到底改了什么？**
三件事：**注册模型**（接口级→应用级，解决百万实例的地址爆炸）、**协议**（Triple，HTTP/2 + Protobuf，兼容 gRPC）、**内部结构**（ScopeModel 替换静态单例，支持多应用/模块隔离）。另有 StateRouter、K8s 集成、可观测。答题要区分「3.0 引入」与「3.2/3.3 补齐」，别把 Boot 3 说成 3.0。

**Q2：为什么要有应用级服务发现？**
接口级发现是「一个接口一份地址」，服务和方法越多，注册中心数据量按「接口 × 实例」膨胀，推送和存储都扛不住。应用级发现是「一个应用一份实例列表」，接口→应用通过元数据映射，数据量按「应用 × 实例」增长，规模小一个数量级。代价是需要元数据服务、应用名治理，以及双注册过渡。

**Q3：双注册/双订阅是怎么工作的？默认开吗？**
默认开。标准注册中心下 `register-mode=all`（3.2.6 `CommonConstants.DEFAULT_REGISTER_MODE`），提供者同时写接口级与应用级地址；消费者同时订阅两套，`MigrationRule` 默认 `APPLICATION_FIRST`，优先应用级、没有则回退接口级。收敛时把提供者改 `instance`、消费者改 `FORCE_APPLICATION`。追问「会不会重复调用」：不会，地址会去重，但注册中心容量会翻倍。

**Q4：Dubbo 和 Spring Cloud 怎么选？**
看三件事：**语言**（Java 单语言、要方法级治理 → Dubbo；Spring 生态、快速上线 → Spring Cloud）、**治理位置**（SDK 内置 vs 组件拼装）、**团队能力**（Dubbo 要懂注册中心/SPI/线程模型）。不是二选一：常见是 Gateway 做南北向、Dubbo 做东西向。注意 OpenFeign 已进入维护模式，新项目要评估 HTTP Interface/RestClient 路线。

**Q5：Dubbo 和 gRPC 是什么关系？**
不是替代关系。Triple 在线路上兼容 gRPC（HTTP/2 + Protobuf），所以「Dubbo 可以调 gRPC 服务」。区别在定位：gRPC 是「协议 + 代码生成」，治理要另搭；Dubbo 是「RPC + 治理全家桶」，Triple 是它的协议之一。多语言、强契约、流式 → gRPC；Java 为主、要开箱治理 → Dubbo；二者可以共存。

**Q6：Proxyless Mesh 是什么？和 Sidecar 有什么区别？**
Proxyless 去掉 Envoy，Dubbo SDK 内置 xDS 客户端直接和 istiod 通信，进程间点对点直连；Sidecar 是业务进程旁边跑 Envoy，流量被拦截后由 Envoy 转发。Proxyless 少两跳、部署简单、性能好；Sidecar 语言无关、治理统一、升级业务无感。Proxyless 的代价是「接口→应用映射要手工 `providedBy`」「Dubbo 细粒度治理在 xDS 模型里表达不了」。

**Q7：3.2 和 3.3 的关键差别？**
3.2 是「可观测 + 原生镜像 + Boot 3」：内置 Metrics/Tracing、GraalVM Native Image、JDK 17/Spring Boot 3、REST beta。3.3 是「协议统一 + 云原生收口」：Triple X 支持 HTTP/1/2/3、AOT、Loom 虚拟线程、零拷贝；3.3.6 加 Affinity Router、方法级 TPS、Mutiny、Spring 6 安全插件；3.3.7 加 JDK 25。

**Q8：升级到 3.x 最大的坑是什么？**
不是编译，是「行为」：双注册地址翻倍、`FORCE_APPLICATION` 让老消费者失联、白名单收紧导致反序列化失败、Boot 3 的 Jakarta 命名空间、Nacos 1.x/ZK 3.4 版本不匹配。治理：先升提供者、灰度消费者、保留 `FORCE_INTERFACE` 回滚、契约测试覆盖序列化。

**Q9：什么时候不该上 Mesh？**
单语言 Java、服务少、已有 SDK 治理跑顺；团队没有 K8s 与平台能力；极致延迟敏感；规模没到「升级 SDK 推不动」的临界点。Mesh 买的是「治理与业务解耦 + 多语言统一」，付的是「每请求一跳 + 一套平台运维」。

**Q10：Dubbo 的跨语言能力到底怎么样？**
Java 是参考实现；Go 生产可用（v3.3.2，要求 Go 1.25）；Rust 0.2.0 早期；Python 3.0.0b1 beta；Node.js 官方下载页没有发行版。跨语言只走 Triple + Protobuf，治理能力按语言递减（泛化、方法级路由、隐式参数折损最明显）。多语言为主时，优先 gRPC/Mesh，而不是硬推 Dubbo SDK。

**Q11：Dubbo 的安全怎么做？**
四层：传输（TLS/mTLS）、认证（Token/JWT/mTLS 身份）、授权（方法级，结合 Spring Security）、序列化（白名单 + STRICT 检查）。最关键、也最容易被忽略的是序列化白名单——Java 反序列化是最大攻击面；最彻底的办法是用 Protobuf/Triple。CVE 响应要订阅 Apache 公告，优先升维护线最新补丁。

**Q12：为什么说「Dubbo 买的是治理下限，付的是运维上限」？**
因为它的价值在「开箱即用的发现/路由/容错/限流/可观测」，这些能力在服务多、团队大时才兑现；代价是注册中心、配置中心、控制台、SDK 升级、20+ 帧的排障链路。服务少、团队小的时候，这些成本是净负债。

---

## 12. 参考资料

**版本与发布**

- Dubbo 官方版本说明：<https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/versions/>
- GitHub Releases：<https://github.com/apache/dubbo/releases>（3.0.0、3.1.0、3.2.0、3.3.0、3.3.6、3.3.7 的变更条目均取自此处）
- Maven Central 元数据：<https://repo1.maven.org/maven2/org/apache/dubbo/dubbo/maven-metadata.xml>
- 官方下载页（多语言 SDK 版本）：<https://dubbo.apache.org/zh-cn/download/>

**升级与兼容**

- 升级到 Dubbo 3：<https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/upgrades-and-compatibility/migration/>
- 2.x → 3.x 兼容指南：<https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/upgrades-and-compatibility/version/2.x-to-3.x-compatibility-guide/>
- 升级到应用级服务发现：<https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/upgrades-and-compatibility/migration-service-discovery/>
- 升级到 Triple：<https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/upgrades-and-compatibility/migration-triple/>

**云原生与 Mesh**

- 服务网格总览：<https://dubbo.apache.org/zh-cn/overview/what/core-features/service-mesh/>
- Istio + Proxyless 示例：<https://dubbo.apache.org/zh-cn/overview/tasks/mesh/proxyless/>
- Dubbo Proxy Mesh（Envoy）示例：<https://dubbo.apache.org/zh-cn/overview/tasks/mesh/dubbo-mesh/>

**安全**

- Dubbo 安全（认证/鉴权/TLS）：<https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/security/>
- 反序列化安全检查（allowlist / check-status）：Dubbo 源码 `DefaultSerializeClassChecker`、`AllowClassNotifyListener`

**源码锚点**（除注明外按本地 3.2.6 源码核对）

- `CommonConstants.DEFAULT_REGISTER_MODE`、`RegistryConstants.REGISTER_MODE_KEY`
- `ConfigValidationUtils#genCompatibleRegistries`
- `MigrationStep`、`MigrationRule`、`MigrationInvoker`、`dubbo.application.service-discovery.migration`
- `KubernetesRegistryFactory`、`KubernetesRegistry`、`KubernetesServiceDiscovery`
- `ProtocolConfig`（`ssl-enabled`）、`TokenFilter`
- `DefaultSerializeClassChecker`、`AllowClassNotifyListener`、`Fastjson2SecurityManager`

**兄弟专题**：[架构与核心模型](architecture-and-core-model.md)、[SPI 与扩展机制](spi-and-extension.md)、[服务暴露与引用](service-export-and-reference.md)、[协议、传输与线程模型](protocol-transport-and-thread-model.md)、[序列化与编解码](serialization-and-codec.md)、[Triple 与跨语言](triple-and-cross-language.md)、[注册中心与服务发现](registry-and-service-discovery.md)、[集群、路由与负载均衡](cluster-routing-and-load-balancing.md)、[治理与可靠性](governance-and-reliability.md)、[可观测性与运维调优](observability-ops-and-tuning.md)

**未核验项**：Nacos 3.x 与 Dubbo 3.3.7 的组合；ZK 3.9.x 与 curator5 starter 的组合；Python/Rust SDK 的治理能力细节；「线程池隔离」默认值在不同版本文档中的差异（以源码为准）。

---

## 附：一页速记

1. **三次转折**：2.7 治理化（异步/元数据/配置中心/路由）→ 3.0 云原生（应用级发现/Triple/ScopeModel/K8s）→ 3.3 协议统一（Triple X/AOT/Loom）。
2. **版本归属**：Boot 3 是 3.2 不是 3.0；内置 Metrics/Tracing 是 3.2；JDK 17 是 3.2；JDK 25 是 3.3.7；Affinity Router/方法级 TPS 是 3.3.6。
3. **JDK 口径**：Java 8 是基线，官方矩阵列 8/17/21，3.3.7 加 25；不要说「官方认证 8–25 全版本」。
4. **两个 BOM**：`dubbo-bom` 管 Dubbo 构件，`dubbo-dependencies-bom` 还管第三方；整栈对齐用后者。
5. **默认双注册**：`register-mode=all`（源码 `DEFAULT_REGISTER_MODE`），消费者 `APPLICATION_FIRST`，收敛改 `instance` + `FORCE_APPLICATION`。
6. **迁移顺序**：依赖 → 双注册 → 协议灰度 → 收敛 → 清理；先升提供者，再升消费者。
7. **移除项**：`EventDispatcher`/`EventListener` 删除；`@Reference`/`@Service` 改 `@DubboReference`/`@DubboService`；`Filter` 可选迁 `ClusterFilter`。
8. **K8s 发现**：`KubernetesServiceDiscovery` watch Service/Pod/Endpoints；应用名 = Service 名；`register-mode=instance`。
9. **Proxyless**：SDK 直连 istiod（`xds://`），无 Envoy；必须配 `providedBy`；细粒度治理折损。
10. **Sidecar**：Envoy 拦截；只有 HTTP 系协议（Triple/gRPC/REST）吃 L7，老 dubbo 协议只有 L4。
11. **多语言**：Java 3.3.7、Go v3.3.2、Rust 0.2.0、Python 3.0.0b1、Node 无发行版；跨语言只走 Triple + Protobuf。
12. **对比口径**：Dubbo = RPC + 治理；Spring Cloud = HTTP 组件集合；gRPC = 协议 + 代码生成；Thrift = IDL + 协议。
13. **不该用**：服务 < 5、异构语言为主、Serverless、无治理诉求、纯对外 OpenAPI。
14. **安全四层**：TLS/mTLS、Token/JWT、方法级授权、序列化白名单（`STRICT` + allowlist）；CVE 优先升维护线补丁。
15. **边界**：性能数字不能跨场景搬运；Mesh 的收益要过「规模/语言/平台能力」三道门槛；跨语言治理一定会折损。

> 一句话：**Dubbo 3.x 的演进方向是「让治理从 Java 进程里走出来」——先走出来到应用级注册，再走出来到 HTTP/2 与 Kubernetes，最后走到 xDS 控制面；每走一步都换来规模与互通，也都交出一部分「方法级」的掌控力。选型就是判断这笔交换划不划算。**
