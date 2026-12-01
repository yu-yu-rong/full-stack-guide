# 注册中心、元数据中心与服务发现：从接口级到应用级的演进

> 一句话概括：Dubbo 把「接口 + 地址 + 治理规则 + 接口元数据」从同一个 ZooKeeper 里拆成注册中心、配置中心、元数据中心三个角色，
> 为的是把注册数据量从 O(接口数 × 实例数) 压到 O(应用数 × 实例数)；拆开之后，多出来的是三个故障域、两层本地缓存和一套必须走完的迁移流程。

预计阅读时间：大约 80 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x（写作时最新 3.3.7）** 为基线。源码锚点基于本地 3.2.6 源码树（携程分支）逐行核对；3.3 只核对公开接口、SPI 注册与官方迁移文档，可能有差异处标注「未逐行核验」。分层架构与 Invoker 模型见 [架构与核心对象](architecture-and-core-model.md)，本文不重复；选址与容错见 [集群、路由与负载均衡](cluster-routing-and-load-balancing.md)，规则下发见 [治理与可靠性](governance-and-reliability.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、3.1、4.3、9.2 | 三个中心各存什么、ZK 里那棵树长什么样、注册中心挂了还能不能调 |
| 中级（1~3 年） | 2.2~2.4、5、6.1~6.4、8 | RegistryProtocol 干了什么、接口级为什么撑不住、应用级怎么把实例拼成 URL |
| 高级（3 年+） | 2.5、6.4~6.6、7、9、11 | 双注册/双订阅源码、revision 去重、缓存文件、推送风暴与失真场景 |
| 选型/架构 | 1、4.4、10、11 | 三中心拆分代价、ZK/Nacos/K8s 选型、迁移 SOP 与回滚 |

目录：1 三个中心 · 2 注册中心抽象 · 3 ZooKeeper · 4 Nacos · 5 接口级服务发现 · 6 应用级服务发现 · 7 迁移三阶段 · 8 订阅与通知链路 · 9 容错与可用性 · 10 多注册中心与 Kubernetes · 11 边界 · 12 高频追问集 · 13 参考资料

---

## 1. 三个中心：谁存什么，为什么 3.x 要拆

### 1.1 一句话分工

**结论**：注册中心回答「这个应用有哪些实例、在哪」，元数据中心回答「这个接口长什么样」，配置中心回答「这次调用按什么规则走」。三者变化频率、读取者、一致性要求都不同，所以 3.x 把它们当成三种数据。

| 维度 | 注册中心 | 元数据中心 | 配置中心 |
| --- | --- | --- | --- |
| 存什么 | 应用实例：IP、端口、健康状态、`revision` | 接口定义：接口名、版本、分组、方法签名、协议端口 | 治理规则：override、路由、迁移规则、限流阈值 |
| 数据量级 | O(应用数 × 实例数) | O(接口数 × 版本数)，按 `revision` 去重 | O(应用数 + 规则数)，很小 |
| 变化频率 | 高（扩缩容、发布、故障摘除） | 低（发版才变，整体替换） | 中（人工/平台推送） |
| 读取者 | 每个消费者、提供者 | 消费者首次订阅或 revision 变化时 | 所有实例，要求实时生效 |
| 一致性取向 | 偏 AP，容忍短暂过期 | 可最终一致，靠 revision + 本地缓存 | 可靠推送、可灰度、可回滚 |
| 典型实现 | ZK、Nacos、Consul、etcd、K8s | 自建 MetadataReport、Nacos、内嵌 `MetadataService` | Nacos、Apollo、ZK |

**一致性口径**：客户端视角是最终一致；存储层要分开看——ZK 是 CP（ZAB），Nacos 临时实例是 AP（Distro），etcd/Consul 是 CP。「偏 AP」指可见语义，不是所有实现的存储层。

```mermaid
flowchart LR
    P["Provider<br/>app + ip:port + revision"]
    C["Consumer"]
    R[("注册中心<br/>实例地址")]
    M[("元数据中心<br/>接口契约")]
    G[("配置中心<br/>治理规则")]
    P -->|"① 注册实例"| R
    C -->|"② 订阅应用"| R
    R -->|"③ 推送实例列表"| C
    C -->|"④ 按 revision 取元数据（有缓存）"| M
    G -->|"⑤ 推送路由/超时/迁移规则"| C
    C -->|"⑥ 直连调用"| P
```

第 ⑥ 步是全篇支点：**三个中心都只在「发现」路径上，不在「调用」路径上**——这是 9.2「注册中心全挂还能不能调」的答案前提。

### 1.2 2.6 及以前：一个 ZooKeeper 撑起三个中心

**结论**：2.6 及以前，Dubbo 只有注册中心：`providers`、`consumers`、`routers`、`configurators` 四类节点都在同一棵 ZK 树上，接口 URL 里塞着 `methods`、`timeout`、`serialization` 等全部参数。注册中心事实上同时承担了地址、元数据与规则三种职责。

| 数据 | 2.x 的载体 | 问题 |
| --- | --- | --- |
| 实例地址 | `/dubbo/<interface>/providers/<encoded URL>` | 一接口一份，实例数线性增长 |
| 接口元数据 | 同一条 URL 的 query 参数 | 与地址绑死，改元数据等于改地址 |
| 治理规则 | `configurators`、`routers` 子树 | 规则按接口存，改一条要重订整个接口 |
| 消费关系 | `consumers` 子树 | 纯展示用途，却占写入与 watch |

三个结构性代价：容量按接口数放大、语义耦合（规则与地址同生命周期）、消费者噪音（大量 `consumers` 写入）。

**2.7 开始拆分**：全量接口元数据迁到元数据中心（`MetadataReport`），路由与 override 规则迁到配置中心，注册中心只留精简地址；但注册粒度仍是接口级。**3.0 才把注册数据从「接口」改成「应用」**，这是第 5~7 章的主题。

### 1.3 3.0：为什么要把注册数据从接口级改成应用级

**结论**：3.0 的改造对象不是「三个中心」，而是注册数据模型：接口级 → 应用级。三个动因如下（此时元数据/配置中心已在 2.7 拆出，接口元数据才有地方安放）。

| 动因 | 说明 |
| --- | --- |
| 注册数据量按接口放大 | 接口级节点数 = 接口 × 实例，微服务拆分 + 扩容会平方级膨胀 |
| 需要「应用」这一层实体 | 注册中心只存「应用 + IP:Port + revision」，接口信息交给元数据中心 |
| 元数据可按 revision 去重 | 同一应用、同一批接口共享一份 `MetadataInfo`，100 个实例只传一次 |

### 1.4 边界与代价

| 代价 | 表现 | 缓解 |
| --- | --- | --- |
| 元数据中心成为新单点 | 实例拿到了，但取不到 `MetadataInfo` → 拼不出 URL | 本地 `.metadata` 缓存、内嵌 `MetadataService`、10s 重试 |
| 三套配置项 | `dubbo.registry.*`、`dubbo.metadata-report.*`、`dubbo.config-center.*` 各管一摊 | 统一由配置中心下发，启动日志打印三处地址 |
| 一致性窗口 | 实例先注册、元数据后上报 → 有 revision 无元数据 | 先上报元数据再注册；消费端重试；监控刷新失败日志码 |

**追问：3.x 必须部署独立元数据中心吗？** 不必须。默认每个应用内嵌 `MetadataService`，实例的 `dubbo.metadata-service.urls` 告诉别人去哪取；只有跨应用共享或不想让消费端直连提供者时，才配外部 `metadata-report`。这决定了小集群的迁移成本远低于想象。

## 2. 注册中心抽象：Registry 家族的契约

### 2.1 四个接口与一份推送契约

**结论**：`Registry` 是「可注册、可订阅」的节点，`RegistryFactory` 按 `protocol` 造它，`RegistryService` 定义注册/反注册/订阅/反订阅四个动作（外加一个拉取式 `lookup`），`NotifyListener` 规定推送语义。四者不到 200 行，却规定了所有实现的底线。

```java
// org.apache.dubbo.registry.Registry（3.2.6）
public interface Registry extends Node, RegistryService {
    default int getDelay() { return getUrl().getParameter(REGISTRY_DELAY_NOTIFICATION_KEY, DEFAULT_DELAY_NOTIFICATION_TIME); }
    default boolean isServiceDiscovery() { return false; }
}
```

| 接口 | 角色 | 关键点 |
| --- | --- | --- |
| `RegistryFactory` | SPI 工厂，`@SPI(scope = APPLICATION)`、`@Adaptive({protocol})` | 按 `zookeeper://`、`nacos://` 选实现；`check=false` 时连不上不抛异常 |
| `Registry` | 一个注册中心连接 | 标注 `Prototype, ThreadSafe` |
| `RegistryService` | `register`/`unregister`/`subscribe`/`unsubscribe`/`lookup` | 需支持 `dynamic=false` 持久化、`category` 分类、断线不丢数据 |
| `NotifyListener` | `notify(List<URL>)` | 五条推送契约见下 |

`NotifyListener` javadoc 的五条契约，是判断一个注册中心实现合不合格的标准：

1. 按「接口 + 数据类型」维度**整体推送**，不允许推某类型的一部分；
2. 订阅后的**首次通知必须是全量**；
3. 变更时允许按类型分别通知，但每个类型必须是全量而非增量；
4. 某类型为空时，必须推一条带 `category` 的 **`empty://` URL**，而不是不推；
5. **通知顺序由注册中心实现保证**（单线程、队列串行或版本号比较）。

**边界**：`lookup` 名义上是拉模式，但 `ServiceDiscoveryRegistry#lookup` 直接抛 `UnsupportedOperationException`（3.2.6 第 275~277 行）——**应用级只有订阅，没有拉取**。写通用工具不要假设它可用。

### 2.2 RegistryProtocol：装饰器，不是替代品

**结论**：`registry://` 是伪协议。`RegistryProtocol` 自己不传业务数据，只做三件事：从注册中心拿地址、把地址变 Invoker、把真实协议包在中间。

`#export` 六步（3.2.6 第 256~305 行）：

| # | 动作 | 锚点 | 说明 |
| --- | --- | --- | --- |
| 1 | 取注册中心 URL 与提供者 URL | `#getRegistryUrl` / `#getProviderUrl` | 后者来自 `originInvoker` 的 `EXPORT_KEY` 属性 |
| 2 | 订阅 override | 构造 `OverrideListener` | 提供者也可能是被治理对象 |
| 3 | 应用本地覆盖 | `#overrideUrlWithConfig` | Provider 级 + Service 级两层 |
| 4 | 本地暴露 | `#doLocalExport` → `protocol.export` | 真正开端口、建 `exporterMap` |
| 5 | 裁剪注册 URL | `#getUrlToRegistry` | 见 2.3 |
| 6 | 注册 | `registry.register` | `register=false` 时只暴露不注册 |

代码骨架就是「取 URL → 覆盖 → 本地暴露 → 裁剪 → 注册」，`doLocalExport` 里才是真正的 `protocol.export`。

**边界**：顺序是「先本地暴露、后注册」，存在毫秒级窗口——端口已开、注册中心还没有记录。**注册成功只代表地址可见，不代表依赖就绪**，自动化脚本不要把它当成就绪信号。

### 2.3 注册的 URL 有四种

| category | 谁写 | 谁读 | 作用 | 3.x 变化 |
| --- | --- | --- | --- | --- |
| `providers` | 提供者 | 消费者 | 选址的唯一依据 | 接口级仍在；应用级改为「实例 + revision」 |
| `consumers` | 消费者 | 控制台、监控 | 画拓扑、统计依赖 | 可关闭，建议关掉减少写入 |
| `routers` | 治理平台 | 消费者 | 条件/标签/脚本路由 | 3.x 推荐走配置中心 |
| `configurators` | 治理平台、提供者 | 双方 | override 超时、权重、序列化 | 3.x 由 `DynamicConfiguration` 承载 |

写进 `providers` 的 URL 是裁剪过的，`getUrlToRegistry` 删掉了只对本机有意义的参数：

```text
MONITOR_KEY, BIND_IP_KEY, BIND_PORT_KEY, QOS_ENABLE, QOS_HOST, QOS_PORT,
ACCEPT_FOREIGN_IP, VALIDATION_KEY, INTERFACES, REGISTER_MODE_KEY, PID_KEY,
REGISTRY_LOCAL_FILE_CACHE_ENABLED, EXECUTOR_MANAGEMENT_MODE, BACKGROUND_KEY, ANYHOST_KEY
```

`simplified=true` 时只保留 `DEFAULT_REGISTER_PROVIDER_KEYS` 白名单 + `extra-keys`，URL 体积小一个数量级。`path != interface` 会强制保留 `interface`，否则树会挂到 path 下——自定义 contextPath 时「ZK 里找不到服务」的经典原因。

### 2.4 RegistryDirectory：把 URL 列表变成 Invoker

**结论**：`RegistryDirectory` 是消费端的「地址 → 可调用对象」翻译器：收到 `notify(List<URL>)`，把 URL 集合 diff 成 Invoker 集合，再原子替换。

`notify` 先按 category 分组（过滤非法与 2.6 兼容数据），再把 `providers` 交给 `refreshOverrideAndInvoker`。刷新五步（`#refreshInvoker`，第 248~339 行）：

| 步 | 动作 | 关键点 |
| --- | --- | --- |
| 1 | 判断 `empty://` | 单条 `empty://` → `forbidden=true` + `destroyAllInvokers()`：真的没有提供者 |
| 2 | 空列表兜底 | 空但缓存非空 → 复用 `cachedInvokerUrls` 并打 `REGISTRY_EMPTY_ADDRESS`：**推空保护** |
| 3 | URL → Invoker | `#toInvokers` 以 URL 为 key 从旧 map `remove`，命中复用，未命中才 `protocol.refer` |
| 4 | 替换 + 重建路由 | `refreshRouter(finalInvokers.clone(), () -> setInvokers(...))` |
| 5 | 关闭废弃连接 | `destroyUnusedInvokers(old, new)` |

第 3 步的 `remove(url)` 是设计精髓：**URL 相等就复用 Invoker（连接不断），URL 变了才重新 refer**。所以「只改权重」也会导致连接重建——权重是 URL 参数。想避免抖动，就把权重放进配置中心的 override，让 `mergeUrl` 在本地合并。

**边界**：全量 diff 是 O(n)，一次推 5000 个地址会产生可观的 CPU 与临时对象；`destroyUnusedInvokers` 同步关连接，大集群缩容会拖慢通知线程。

### 2.5 三种 Registry 坐标

| 配置的地址 | 实际协议 | SPI 实现 | 消费端产物 | 语义 |
| --- | --- | --- | --- | --- |
| `zookeeper://` / `nacos://` | 包成 `registry://` | `InterfaceCompatibleRegistryProtocol` | `MigrationInvoker` | 兼容模式，双订阅 |
| 同上 + `register-mode=instance` | 复制出 `service-discovery-registry://` | `RegistryProtocol` | `ServiceDiscoveryMigrationInvoker` | 纯应用级 |
| 显式写 `service-discovery-registry://` | 原样 | `RegistryProtocol` | 同上 | 只订阅应用级 |

依据是 SPI 文件的两行：

```text
registry=org.apache.dubbo.registry.integration.InterfaceCompatibleRegistryProtocol
service-discovery-registry=org.apache.dubbo.registry.integration.RegistryProtocol
```

以及 `MigrationRuleHandler#doMigrate` 的第一个分支：invoker 是 `ServiceDiscoveryMigrationInvoker` 时直接 `refreshInvoker(FORCE_APPLICATION, 1.0f, rule)`，不再读规则。**这是「纯应用级」与「双订阅」在代码里的分界线**，比记配置项可靠。

---

## 3. ZooKeeper：树、临时节点与 watch

### 3.1 目录结构

**结论**：ZK 上的数据是一棵树，路径由 `接口 → category → 编码后的 URL` 三段拼成，根默认 `/dubbo`（可由 `group` 覆盖）。

```text
/dubbo
└── com.example.OrderService
    ├── providers/dubbo%3A%2F%2F192.168.1.10%3A20880%2Fcom.example.OrderService%3F...
    ├── consumers/consumer%3A%2F%2F10.0.0.7%2Fcom.example.OrderService%3F...
    ├── routers/condition%3A%2F%2F0.0.0.0%2Fcom.example.OrderService%3F...
    └── configurators/override%3A%2F%2F0.0.0.0%2Fcom.example.OrderService%3F...
```

`#toUrlPath` 的实现就是 `toServicePath + "/" + category + "/" + URL.encode(url.toFullString())`。节点名是**整条 URL 的 URLEncode**，不是服务名。`ls /dubbo/com.example.OrderService/providers` 看到的是 `dubbo%3A%2F%2F...`，要 decode 才能读。

### 3.2 临时节点与持久节点

**结论**：`dynamic` 参数决定节点类型，默认 `true` → 临时节点；`dynamic=false` → 持久节点。

```java
// ZookeeperRegistry#doRegister（第 157~165 行）
zkClient.create(toUrlPath(url), url.getParameter(DYNAMIC_KEY, true), true);
//                            ↑ ephemeral                        ↑ faultTolerant
```

| 类型 | 何时消失 | 用途 | 风险 |
| --- | --- | --- | --- |
| 临时节点（默认） | 会话超时或主动删除 | provider 实例、consumer | 会话误判 → 节点被删 → 消费端收到空 |
| 持久节点（`dynamic=false`） | 只有显式 `unregister` | 固定地址、部分规则节点 | 实例宕机后节点残留，需人工清理 |

**会话机制**：ZK 客户端靠心跳续期，超时后服务端删除该会话的所有临时节点；Dubbo 支持 `session=60000` 配置超时。**这是 ZK 方案最脆的一环**：一次长 GC、网络抖动或机房切换，都可能让 ZK 认为实例已死，把健康实例摘掉，触发下游全量重连。

### 3.3 watch：一次性触发 + 重新拉取

**结论**：ZK 是「通知 + 拉取」模型。watch 只告诉你「子节点变了」，不告诉你变成什么；回调里必须重新 `getChildren` 拿全量，并重新注册 watch。

`doSubscribe` 里注册 `ChildListener`，回调对每个子节点递归 `subscribe`，并在回调结束后重新挂 watch（第 186~224 行）。

| 特性 | 含义 | 对 Dubbo 的影响 |
| --- | --- | --- |
| 一次性 | 触发后失效，需重注册 | 回调不重注册，后续变更全丢 |
| 只通知「变了」 | 不带数据 | 每次变更全量拉子节点 → 大列表「一次变更 = 一次全量传输」 |
| 无合并 | 多次变更多次触发 | 滚动发布容易形成通知风暴（9.5） |
| 顺序不保证 | 不同 watch 无序 | 依赖 `NotifyListener` 契约 + `synchronized notify` 兜底 |

**边界**：`#fetchLatestAddresses` 在重连后主动重订阅并拉全量（第 341 行起），保证「会话恢复后地址不丢」；但重连期间地址变了又变回来，客户端只看到最终态，中间抖动不可见。

### 3.4 容量问题

| 约束 | 数值/机制 | 后果 |
| --- | --- | --- |
| 单节点数据 | `jute.maxbuffer` 默认 1MB | 超大 URL 可能写不进去 |
| 全量常驻内存 | ZK 把整棵树放堆内 | 节点数 × URL 大小直接吃堆 |
| 写走 ZAB 多数派 | 每次注册/摘除是一次事务 | 发布时写入放大，选举期不可写 |
| watch 数量 | 消费者 × 接口 × category | 消费者多时 watch 注册本身成负担 |
| 会话数 | 每实例至少一个 | 数千实例时连接与心跳压力显著 |

**算例**：50 个接口、每接口 20 实例、每条 URL 约 1.5KB：

```text
provider 节点数 = 50 × 20 = 1000 个
四类 category 合计 ≈ 4000 个 znode（含 consumers/routers/configurators）
数据量           ≈ 4000 × 1.5KB ≈ 6MB（全量常驻 + 每个消费者各存一份）
一次发布         = 该实例负责的 50 个接口各变更一次 → 50 次写事务 + 50 次推送
```

换成应用级：30 个应用 × 8 实例 = 240 个节点，一次发布只改 1 个节点。**量级差异是 10~20 倍，不是百分比优化。**

### 3.5 配置与验证

```yaml
dubbo:
  application:
    name: order-consumer
    register-mode: all            # interface | instance | all（默认 all）
  registry:
    address: zookeeper://127.0.0.1:2181
    session: 60000                # 会话超时（ms）
    file: /data/dubbo/registry-consumer.cache
```

```bash
zkCli.sh -server 127.0.0.1:2181
ls /dubbo/com.example.OrderService/providers     # 节点名是 encoded URL，要 decode
echo mntr | nc 127.0.0.1 2181                    # 连接数、znode 数、延迟
```

排障顺序：`ls /dubbo` 看接口在不在 → `ls .../providers` 看节点 → `get` 看 `version`/`group`/`application` 是否与订阅条件一致。**多数「注册了但发现不了」是 version/group 不匹配，不是 ZK 问题。**

**版本约束**：3.3 依赖 Curator 5.9 / ZK 3.7.2；Curator 5 不再支持 ZK 3.4.x，生产建议 ZK 3.5+（新集群 3.8+），见 [生态演进与选型](ecosystem-evolution-and-selection.md)。

---

## 4. Nacos：命名服务、长连接与推送

### 4.1 三代演进

| 版本 | 通信模型 | 变更通知 | 对 Dubbo 的影响 |
| --- | --- | --- | --- |
| 1.x | HTTP 短连接 + UDP 推送 | UDP 不可靠，10s 定时拉取兜底 | 变更延迟可达 10s 级；心跳 5s/15s/30s |
| 2.x | **gRPC 长连接**（客户端 9848、服务端间 9849、JRaft 7848） | 长连接推送，可靠；断连即终止实例生命周期 | 注册/订阅/心跳/推送共用一条连接；客户端 Redo 重连后重做 |
| 3.x | 2.x 基座 + 控制台独立部署（8080）+ MCP + xDS | 与 2.x 一致 | 注册发现模型不变，运维面收敛 |

**结论**：2.x 之后「连接状态」本身就是健康信号——连接断了临时实例就被摘除，不再依赖心跳超时。好处是判断直接，代价是**一次长连接抖动 = 一次实例摘除**，客户端必须快速重连并重做注册/订阅。

### 4.2 临时实例与一致性

| 维度 | 临时实例（默认） | 持久实例 |
| --- | --- | --- |
| 健康维持 | 客户端长连接/心跳 | 服务端主动探测（TCP/HTTP） |
| 存储 | 内存 | 持久化 |
| 一致性 | Distro（AP，按服务分片异步同步） | JRaft（CP，多数派） |
| 摘除 | 连接断开即终止生命周期 | 不健康只改状态，不摘除 |
| Dubbo 用途 | 业务 provider/consumer | 基础组件寻址（一般不用） |

Dubbo 默认注册临时实例，所以**可用性优先于一致性**：分区时各侧仍能注册自己负责的分片，代价是短暂不一致（详见 [RPC 与服务治理](../../../distributed-systems/rpc-and-service-governance.md) 4.3）。

### 4.3 Dubbo 在 Nacos 上的两层命名

**同一个 Nacos，接口级与应用级用完全不同的 serviceName**——这是最容易混淆的地方。

| 模式 | serviceName 格式 | 实例 metadata | 源码 |
| --- | --- | --- | --- |
| 接口级 | `providers:<interface>:<version>:<group>` | 整条 provider URL 的参数 | `NacosServiceName`（四段，分隔符 `:`） |
| 应用级 | 应用名，如 `order-provider` | `dubbo.metadata.revision`、`dubbo.endpoints`、`dubbo.metadata-service.urls` | `NacosServiceDiscovery` + `DefaultServiceInstance` |

```text
# 接口级：一个接口一个 Nacos 服务
providers:com.example.OrderService:1.0.0:gray
# 应用级：一个应用一个服务，实例 metadata 挂 revision
order-provider → 192.168.1.10:20880 metadata: { "dubbo.metadata.revision": "3f8a...",
  "dubbo.endpoints": "[{\"port\":20880,\"protocol\":\"dubbo\"}]" }
```

接口级 serviceName 带 version/group，**一个接口的多个版本是多个 Nacos 服务**；应用级把所有版本压进一个应用的 `MetadataInfo`，靠 `ServiceInfo` 区分。这是 6.5「一个实例派生多个 Invoker」的前提。

### 4.4 ZK 与 Nacos 对比

| 维度 | ZooKeeper | Nacos 2.x/3.x |
| --- | --- | --- |
| 数据模型 | 树形 znode，路径即坐标 | 服务 + 实例 + metadata |
| 一致性 | CP（ZAB），分区少数派不可写 | 临时实例 AP（Distro）/ 持久实例 CP（JRaft） |
| 健康判断 | session 心跳超时 | 长连接断即摘 |
| 通知 | 一次性 watch + 全量拉取 | 长连接推送（可靠） |
| 容量承载 | 节点 × URL，全量常驻内存 | 按服务聚合，天然省节点 |
| 配置中心 | 可兼任（不推荐） | 内置，与注册共用进程 |
| 典型故障 | 会话超时误摘、选举期不可写、节点膨胀 | 长连接抖动误摘、推送延迟、Distro 短暂不一致 |

**追问：ZK 能不能跑应用级发现？** 能。应用级是 Dubbo 的模型，不绑定注册中心——ZK 上同样可以只存「应用名 → 实例」的临时节点，只是树模型与「服务 + 实例」语义不完全贴合。**真正分水岭是注册模型，不是产品。**

### 4.5 配置示例

```yaml
dubbo:
  application:
    name: order-consumer
    register-mode: instance        # 纯应用级；灰度期用 all
  registry:
    address: nacos://127.0.0.1:8848
    group: DEFAULT_GROUP
    parameters: { namespace: dubbo-prod, username: nacos, password: ${NACOS_PASSWORD} }
  metadata-report: { address: nacos://127.0.0.1:8848 }
```

```bash
curl "http://127.0.0.1:8848/nacos/v1/ns/service/list?pageNo=1&pageSize=100&namespaceId=dubbo-prod"
```

**边界**：不配 `namespace` 时所有环境共用 `public`，测试实例会注册进生产可见的列表——Nacos 最常见的生产事故之一。`namespace` 与 `group` 都参与隔离，要一起规划。

---

## 5. 接口级服务发现：O(接口 × 实例) 的账

### 5.1 注册与订阅粒度

**结论**：接口级模型下注册单位是「接口 + 版本 + 分组」，订阅单位也是接口。一个应用暴露 50 个接口就留 50 份地址；一个消费者引用 30 个接口就订阅 30 棵子树。

一个实例暴露的每个接口各自在注册中心占一棵子树；消费者按引用关系订阅对应子树，未引用的接口不会出现在它的本地列表里。

### 5.2 数据量模型与放大效应

| 量 | 公式 | 算例（50 接口 / 20 实例） |
| --- | --- | --- |
| provider 节点数 | 接口数 × 实例数 | 50 × 20 = 1000 |
| 四类 category 合计 | providers + consumers + routers + configurators | 约 4000 个 znode |
| 单节点大小 | 整条 URL（含 methods、参数） | 约 1~3KB；极端方法数下可达数百 KB |
| 注册中心数据量 | provider 节点数 × 单节点大小，或按四类合计估 | 约 2~6MB（全量常驻） |
| 一次发布写入 | 该实例暴露的接口数 | 50 次注册/摘除 |
| 单消费者订阅量 | 引用接口数 × 每接口实例数 | 30 × 20 = 600 条 URL |
| 一次扩容推送 | 受影响接口数 × 订阅者数 | 50 × 30 = 1500 次通知 |

**放大效应的本质**：实例是「应用级」事实，接口是「代码级」事实，接口级模型把前者复制了 N 份。实例翻倍 → 数据翻倍；接口翻倍 → 再翻倍；两者同时增长（微服务拆分 + 扩容）→ **平方级压力**。

### 5.3 其它代价

| 代价 | 说明 |
| --- | --- |
| URL 膨胀 | 方法多、参数多时单条数 KB，极端方法数下数百 KB（低于 1MB，但抬高 ZK 内存与推送体积） |
| 全量推送 | ZK 每次变更拉全量子树；Nacos 接口级也是一服务一订阅 |
| 变更放大 | 一实例上下线要改它暴露的所有接口节点，写入量 = 实例数 × 接口数 |
| 消费者内存 | 每个引用持一份 Invoker 列表，接口多时占堆 |
| 治理耦合 | 改一个接口超时要动 configurator 子树并触发全量重推 |

**什么时候不成立**：接口数 < 50、实例数 < 20（四类节点约 4000）时，ZK 压力可忽略，迁移成本大于收益；没有元数据/配置中心运维能力时，拆开只多两个故障点；存量 2.x 稳定且无扩容计划时，不必为「3.x」迁移。触发点是发布导致注册中心 CPU/延迟尖刺，或 ZK 堆随接口数线性上涨。

## 6. 应用级服务发现：3.x 的核心改造

### 6.1 三个变化

| 变化 | 2.x（接口级） | 3.x（应用级） |
| --- | --- | --- |
| 注册内容 | 每个接口一条 provider URL | **每个应用实例一条记录**：IP、端口、`revision`、少量 metadata |
| 接口与应用关系 | 隐含在 URL 的 `interface` 参数里 | **显式映射**存元数据中心（`ServiceNameMapping`） |
| 订阅粒度 | 按接口订阅 | **按应用订阅**，拿到全部实例后按接口裁剪 |
| 数据量 | O(接口数 × 实例数) | O(应用数 × 实例数) |
| 元数据获取 | 解析 URL 自带参数 | 按 `revision` 取 `MetadataInfo`，可缓存去重 |

一句话：**注册中心从「接口地址簿」退化成「应用实例簿」，接口细节搬到元数据中心，靠 revision 关联。**

### 6.2 实例模型与关键 key

`ServiceInstance` 是 2.7.5 引入、3.x 复用的实例模型：`getServiceName()` 返回应用名，`getMetadata()` 返回下面这些约定 key，`getServiceMetadata()` 返回反序列化后的 `MetadataInfo`。

| key | 含义 | 消费端怎么用 |
| --- | --- | --- |
| `dubbo.metadata.revision` | 该实例全部接口元数据的版本号（内容哈希） | 按 revision 取 `MetadataInfo`，相同 revision 只取一次 |
| `dubbo.endpoints` | 协议与端口，如 `[{"port":20880,"protocol":"dubbo"}]` | 决定用哪个协议/端口建 Invoker |
| `dubbo.metadata-service.urls` | 内嵌 `MetadataService` 的 URL | 无外部元数据中心时直连提供者取元数据 |
| `dubbo.metadata.storage-type` | `local` / `remote` | 决定取元数据的路径 |
| `dubbo.metadata.cluster` | 元数据所属集群 | 多集群隔离 |

**边界**：`revision` 是内容哈希，接口签名、方法列表、参数类型任一变化都会变。「改了接口但 revision 没变」通常不是哈希算错，而是**元数据没重新上报**（上报失败、缓存了旧 `MetadataInfo`）。

### 6.3 接口 → 应用的映射

**结论**：应用级订阅的前提是「知道这个接口属于哪个应用」。映射不在注册中心，而在元数据中心：key 是接口名，group 是 `mapping`，value 是应用名列表（CSV）。

接口的 `map(URL)` 由提供者启动时调用，把 `interface → app` 写进元数据中心（group 固定 `mapping`）；`buildMappingKey` 直接用接口名，不再加 `mapping/` 前缀（源码注释保留了 issue #4671 的说明）。`ServiceDiscoveryRegistry#doSubscribe`（第 191~226 行）先查映射，查不到则加锁注册 `MappingListener` 等回调，拿到应用集合后 `subscribeURLs`；映射变化时 `DefaultMappingListener#onEvent` 重新订阅新应用、销毁旧监听器（第 362~437 行）。

**边界**：映射丢失的日志是 `Cannot find app mapping for service xxx, will not migrate`，表现为「服务在跑，消费者没有地址」；`provided-by` 参数可直接声明提供方应用名，适合灰度或应急，但要手工维护；一个接口被多个应用提供时映射返回多个应用名，消费端会全部订阅。

### 6.4 通知链路：revision 去重

```mermaid
sequenceDiagram
    participant P as Provider
    participant R as Registry
    participant L as ServiceInstancesChangedListener
    participant M as Metadata
    participant D as Directory
    P->>R: register(app, ip, port, revision)
    R-->>L: 实例列表变更
    L->>L: 按 revision 分组
    L->>M: getRemoteMetadata(revision)（本地 .metadata 优先）
    M-->>L: MetadataInfo
    L->>D: notify(List<URL>)：instance × ServiceInfo
    D->>D: toInvokers（按 ProtocolServiceKey + address 复用）
```

`ServiceInstancesChangedListener#doOnEvent`（第 122~217 行）四步：

| 步 | 动作 | 关键行为 |
| --- | --- | --- |
| 1 | 按 revision 分组 | `revisionToInstances.computeIfAbsent(revision, ...)` |
| 2 | 取元数据 | 实例自带 `getServiceMetadata()` 同 revision 则复用，否则 `getRemoteMetadata(revision, instances)` |
| 3 | 空则重试 | `hasEmptyMetadata` → 10s 后重试；**全部为空时本次通知直接 return，不生效** |
| 4 | 生成 URL | `instance × ServiceInfo`，按 `(protocol, port, revisions)` 缓存 URL 列表 |

第 4 步的 `revisionsToUrls` 是性能关键：100 实例 × 10 接口若每次重拼 1000 条 URL，CPU 会打满；按「协议 + 端口 + revision 集合」缓存后，只有 revision 变才重算。

**边界**：revision 把「元数据」与「实例」解耦，代价是**多了一次间接寻址**：查映射 → 拿实例 → 取元数据 → 拼 URL，四跳。任何一跳慢都拖慢启动，表现为「新 Pod 第一次调用明显变慢」。

### 6.5 ServiceDiscoveryRegistryDirectory：一个实例派生多个 Invoker

**结论**：应用级目录的 key 不是 URL，而是 `ProtocolServiceKeyWithAddress`（协议 + 接口 + 版本 + 分组 + 地址）。一个实例可能暴露多个接口/版本，必须拆成多个 Invoker。

```java
// ServiceDiscoveryRegistryDirectory#toInvokers（第 355~435 行，简化）
List<ProtocolServiceKey> matched = instanceAddressURL.getMetadataInfo()
        .getMatchedServiceInfos(consumerProtocolServiceKey)   // version/group/protocol 通配
        .stream().map(MetadataInfo.ServiceInfo::getProtocolServiceKey).collect(toList());
for (ProtocolServiceKey psk : matched) {
    ProtocolServiceKeyWithAddress key = new ProtocolServiceKeyWithAddress(psk, address);
    Invoker<T> invoker = old == null ? null : old.get(key);
    if (invoker == null || urlChanged(invoker, instanceAddressURL, psk)) {
        invoker = protocol.refer(serviceType, instanceAddressURL);    // 同一 URL，不同 psk
    }
    newUrlInvokerMap.put(key, invoker);
}
```

两个细节：`getMatchedServiceInfos` 支持 `version=*`/`group=*` 通配，一个实例的多个版本会全部匹配；`shouldWrap` 为真时用 `InstanceWrappedInvoker` 把 group/version 覆盖到 consumer URL 上——这是「应用级订阅、接口级调用」的桥。

**边界**：一个实例暴露 50 个接口、消费端全引用时，`toInvokers` 要做 50 次 `refer` 候选；底层连接会复用，但对象创建与 URL 合并仍有成本。**应用级不是零成本，而是把成本从注册中心搬到了消费端 CPU。**

### 6.6 三个角色

| 角色 | 职责 | 与发现的关系 |
| --- | --- | --- |
| `ApplicationModel` | 一个应用一份配置、一份 `ServiceRepository`、一份实例元数据 | 应用级发现的边界：一个 `ApplicationModel` 对应一个 serviceName 与一个 revision |
| `MetadataService` | 应用内嵌元数据服务，`getMetadataInfo(revision)` | 无外部元数据中心时消费端直连它；地址由 `dubbo.metadata-service.urls` 给出 |
| `ServiceIntrospection` | 3.x 服务内省：列出已暴露服务、方法签名、参数类型 | 元数据上报与 QOS 排查的数据源（3.3 包路径未逐行核验） |

**追问：为什么 revision 放在实例上？** 同一应用的实例可能版本不同（滚动发布新旧 Pod 并存），接口集合也可能不同；只有实例级 revision 才能按实例取元数据——这也是发布期同时存在两个 revision 的原因。

### 6.7 收益与代价

| 维度 | 接口级 | 应用级 |
| --- | --- | --- |
| 注册数据量 | 500 × 8 = 4000 节点 | 30 × 8 = 240 节点 |
| 一次发布写入 | 500 次 | 1 次 |
| 消费端内存 | 每引用一份 Invoker | 每应用一份实例 + 每接口一份 Invoker |
| 首次订阅延迟 | 1 跳 | 4 跳（映射 → 实例 → 元数据 → URL） |
| 新依赖 | 无 | 映射中心 + 元数据中心（可内嵌） |

**结论**：应用级用「一次间接寻址 + 两个新依赖」换「注册量降一个数量级」；接口数 × 实例数 > 数千时划算。

---

## 7. 迁移三阶段：双注册、双订阅与灰度

### 7.1 两个开关

| 开关 | 作用侧 | 取值 | 默认 | 含义 |
| --- | --- | --- | --- | --- |
| `dubbo.application.register-mode` | 提供者 | `interface` / `instance` / `all` | **`all`** | 注册接口级、应用级、或两者都注册 |
| `dubbo.application.migration.step` | 消费者 | `FORCE_INTERFACE` / `APPLICATION_FIRST` / `FORCE_APPLICATION` | **`APPLICATION_FIRST`** | 全局默认迁移步；旧键 `dubbo.application.service-discovery.migration` 仅作兼容回退 |

默认值：`CommonConstants.DEFAULT_REGISTER_MODE = "all"`；`MigrationRule#getDefaultStep`（第 177~184 行）先读主键 `dubbo.application.migration.step`，为空才回退旧键 `dubbo.application.service-discovery.migration`，都没有则 `APPLICATION_FIRST`。官方文档仍用旧键举例，落地以源码为准。

### 7.2 双注册的实现

**结论**：不是「注册两次」这么简单，而是配置层把一个注册中心 URL **复制成两个不同协议的 URL**，分别走接口级与应用级两条链路。

```java
// ConfigValidationUtils#genCompatibleRegistries（第 238~274 行，简化）
if (SERVICE_REGISTRY_PROTOCOL.equals(registryURL.getProtocol())) {      // 已指定应用级
    result.add(registryURL);
    if (ALL.equals(registerMode) && registryNotExists(registryURL, registryList, REGISTRY_PROTOCOL))
        result.add(URLBuilder.from(registryURL).setProtocol(REGISTRY_PROTOCOL).build());
} else {
    if (INSTANCE.equals(registerMode) || ALL.equals(registerMode))
        result.add(URLBuilder.from(registryURL).setProtocol(SERVICE_REGISTRY_PROTOCOL).build());
    if (INTERFACE.equals(registerMode) || ALL.equals(registerMode)) result.add(registryURL);
}
```

所以 `register-mode=all` 时，一个 `nacos://` 配置会变成 `service-discovery-registry://...?registry=nacos`（应用级）与 `registry://...?registry=nacos`（接口级）两条链路，各自 `export` 一次。**代价是迁移期注册写入翻倍**，切到 `instance` 后回落。

### 7.3 消费者双订阅与 MigrationInvoker

`InterfaceCompatibleRegistryProtocol#getMigrationInvoker` 返回的 `MigrationInvoker` 同时持有 `invoker`（接口级）、`serviceDiscoveryInvoker`（应用级）、`currentAvailableInvoker`（当前生效）三个引用。

```java
// MigrationInvoker#invoke（第 275~301 行，简化）
if (currentAvailableInvoker != null && step == APPLICATION_FIRST) {
    if (promotion < 100 && ThreadLocalRandom.current().nextDouble(100) > promotion) {
        return invoker.invoke(invocation);       // 灰度：按调用随机回落接口级
    }
    return decideInvoker().invoke(invocation);
}
switch (step) { ... }                            // 首次：按 step 选一个
```

| 规则字段 | 含义 | 源码默认 |
| --- | --- | --- |
| `step` | 三态 | `APPLICATION_FIRST` |
| `threshold` | 应用级地址数 / 接口级地址数 ≥ 该值才切 | 规则未配 → `-1`，比较器回退 `dubbo.application.migration.threshold`（兜底 `0.0`） |
| `proportion` | `APPLICATION_FIRST` 下走应用级的调用比例 | `100`（不按调用灰度） |
| `delay` | 等待首次地址通知的时间 | `0` |
| `force` | 无可用地址时是否强制切换 | `false` |
| `interfaces` / `applications` | 接口级/应用级子规则 | — |

`DefaultMigrationAddressComparator#shouldMigrate`（第 48~94 行）：只有一边有地址时直接选有地址的一边；都有则比较 `newAddressSize / oldAddressSize >= threshold`。

**边界**：默认阈值 0.0 意味着「应用级只要有一个地址就切」，滚动发布初期可能把流量全打到 1 个新实例——**生产应把 threshold 设为 1.0 或更高**；`proportion < 100` 是**每次调用**随机回落，同秒请求可能一半走接口级，排障时像「偶发连到旧版本」；两份地址**不混合**，`decideInvoker` 只在两个 `ClusterInvoker` 间选。

### 7.4 混布期谁能发现谁

| 消费端 \ 提供端 | 2.x（仅接口级） | 3.x `all` | 3.x `instance` |
| --- | --- | --- | --- |
| 2.x | ✅ 接口级 | ✅ 接口级 | ❌ |
| 3.x `FORCE_INTERFACE` | ✅ | ✅ | ❌ |
| 3.x `APPLICATION_FIRST` | ✅ 回退接口级 | ✅ 优先应用级 | ✅ |
| 3.x `FORCE_APPLICATION` | ❌ | ✅ | ✅ |

**这张表就是迁移顺序的依据**：提供端先全量升 `all`，消费端再升 `APPLICATION_FIRST`，确认没有 2.x 消费者后再切 `instance`。**反过来做（先切 instance）会让 2.x 消费者直接失联。**

### 7.5 不停机迁移 SOP

| 阶段 | 动作 | 验证 | 回滚 |
| --- | --- | --- | --- |
| 0 准备 | 注册中心升级、元数据中心就绪、网络打通 | 实例上报 `revision`，消费端能取 `MetadataInfo` | — |
| 1 双注册 | provider 全量 `register-mode=all` | 注册中心同时有应用节点与接口节点 | 改回 `interface` |
| 2 双订阅 | consumer 全量 `APPLICATION_FIRST` | 日志 `Succeed Migrated to APPLICATION_FIRST`；两套地址数接近 | 改回 `FORCE_INTERFACE`（热更新） |
| 3 观察 | 对比两套地址数、错误率、RT | 比较器日志 `newAddressSize ≈ oldAddressSize` | 同上 |
| 4 消费端纯应用级 | 规则 `FORCE_APPLICATION`，按应用灰度 | 无 `NO_INVOKER`，错误率不升 | 规则改回 `APPLICATION_FIRST` |
| 5 提供端纯应用级 | `register-mode=instance` | 确认无 2.x 消费者 | 改回 `all` 并重发 |

```yaml
# 配置中心：key = <应用名>.migration，group = DUBBO_SERVICEDISCOVERY_MIGRATION（MigrationRuleListener 常量）
key: order-consumer
step: APPLICATION_FIRST
threshold: 1.0          # 应用级地址数不少于接口级才切
delay: 0
force: false            # 无应用级地址时自动留在接口级
interfaces:
  - serviceKey: com.example.OrderService:1.0.0
    step: FORCE_APPLICATION   # 单接口先行
    threshold: 1.0
```

**实践要点**：先按接口灰度再按应用整体切，`force=false` 保证没有应用级地址时自动留在接口级；回滚只改规则不发版；切换窗口避开大促——`APPLICATION_FIRST` 期间消费端内存会上升（官方口径约 30%~40%，切完回落）。

---

## 8. 订阅与通知链路：从推送到下一次调用

### 8.1 端到端时序

```mermaid
sequenceDiagram
    participant P as Provider
    participant R as Registry
    participant RD as Directory
    participant F as Configurator
    participant CI as ClusterInvoker
    P->>R: register(URL / instance)
    RD->>R: subscribe(category=*)
    R-->>RD: notify(List<URL>)（首次全量）
    RD->>F: 合并 configurators（应用级 + 服务级）
    RD->>RD: toInvokers（复用未变化项）
    RD->>RD: refreshRouter：重建 RouterChain
    RD->>CI: setInvokers（原子替换，下一次 invoke 生效）
```

### 8.2 notify 之后的六步

| # | 动作 | 锚点 | 注意 |
| --- | --- | --- | --- |
| 1 | 按 category 分组 | `#judgeCategory` | 只处理 `providers`；其余走另一条路 |
| 2 | 过滤非法数据 | `#isValidCategory`、`#isNotCompatibleFor26x` | 2.6 兼容 URL、空 protocol 被丢弃 |
| 3 | 合并 override | `#refreshOverrideAndInvoker` | 配置中心与注册中心两条来源，后到者生效 |
| 4 | URL → Invoker | `#toInvokers` | URL 相等复用，不等重建 |
| 5 | 重建路由链 | `#refreshRouter` | **规则变了也要重建**，不只地址变了 |
| 6 | 原子替换 + 销毁废弃 | `#setInvokers`、`#destroyUnusedInvokers` | 在途调用持旧引用，不受影响 |

**关键结论：通知是「下一次调用生效」，不是「中断当前调用」。** `setInvokers` 替换的是 `volatile` 引用，正在执行的调用已拿到旧列表，会按旧列表完成。这保证推送不造成请求失败，但也意味着**被摘除的实例仍可能收到已发起的请求**——重试是最后一道防线。

### 8.3 RouterChain 为什么要重建

`refreshRouter` 不只换地址列表，还会重新构建 `RouterChain`：条件/标签路由规则来自 `configurators`/`routers`，规则变了必须重新解析；`Router` 内部可能缓存 tag→invoker 映射；应用级下 `ServiceInfo` 的 `group`/`version` 变化会改变 `ProtocolServiceKey`，匹配条件也要跟着变。

**边界**：重建是 O(路由数)，通常可忽略；但自定义 `Router` 若在构造时做重活（查 DB），会在每次推送时被放大。

### 8.4 推空保护：两种「空」必须区分

| 收到的数据 | 含义 | 行为 | 源码 |
| --- | --- | --- | --- |
| 单条 `empty://...?category=providers` | 该服务**确实没有**提供者 | `forbidden=true`，销毁所有 Invoker，快速失败 | `RegistryDirectory#refreshInvoker` 第 251~257 行 |
| 空列表 `[]` | 可疑：可能只是规则变更或注册中心异常 | 复用 `cachedInvokerUrls`，打 `REGISTRY_EMPTY_ADDRESS` | 同上 第 266~273 行 |
| 应用级元数据全为空 | 元数据服务不可用 | **本次通知不生效**，10s 后重试 | `ServiceInstancesChangedListener#doOnEvent` 第 174~198 行 |

**结论**：推空保护不是「永远不摘」，而是「**只在证据充分时摘**」。`empty://` 是注册中心明确告知「真的空了」，空列表可能是通知残缺。

**追问：为什么 ZK 上会出现空列表？** `AbstractRegistry#filterEmpty` 会把空结果转成 `empty://`，正常路径消费端看到的是 `empty://`；空列表多来自 3.x 的配置变更通知（只推 configurator）或实现不规范的注册中心。**自己实现 `Registry` 必须遵守 2.1 的五条契约**，否则会把「没数据」误判成「没实例」。

### 8.5 顺序、去重与批量

| 问题 | 框架做法 | 边界 |
| --- | --- | --- |
| 顺序 | `RegistryDirectory#notify` 是 `synchronized`；注册中心保证串行 | 跨 category 不保证，`routers` 可能比 `providers` 先到 |
| 去重 | `cachedInvokerUrls` 集合比较；应用级按 `(protocol, port, revisions)` 缓存 | 重复推送仍走一遍 diff，只是不重建 Invoker |
| 批量 | 一次推全量（契约要求），不做增量 | 大列表下每次都是全量序列化 + 全量 diff |
| 节流 | `registry.delay`、Nacos 侧合并推送 | 调大 delay = 变更感知慢，故障摘除也慢 |

---

## 9. 容错与可用性

### 9.1 三层缓存与缓存文件

| 层 | 位置 | 内容 | 失效条件 |
| --- | --- | --- | --- |
| 注册中心服务端 | ZK/Nacos | 全量实例与 URL | 实例下线/会话超时 |
| 消费端内存 | `urlInvokerMap` / `allInstances` | Invoker 列表、实例列表、`MetadataInfo` | 进程退出 |
| 消费端磁盘 | `~/.dubbo/dubbo-registry-*.cache`、`.metadata` | 上次成功通知的 URL 集合、元数据 | 文件被删/不可写 |

默认路径由 `user.home + "/.dubbo/dubbo-registry-" + application + "-" + address.replaceAll(":", "-") + ".cache"` 拼成（`AbstractRegistry` 构造器第 129~132 行）。

```text
~/.dubbo/dubbo-registry-order-consumer-127.0.0.1-2181.cache
```

文件是 `Properties` 格式，key 为 `serviceKey.category`，value 为空格分隔的 URL：

```properties
com.example.OrderService.providers=dubbo://192.168.1.10:20880/... dubbo://192.168.1.11:20880/...
```

写文件时用 `.lock` 做进程间互斥（`#doSaveProperties`，第 218~238 行）；同机多进程且没配 `file=` 会争锁，日志提示 `please config: dubbo.registry.file=xxx.properties`。**容器化要挂载 `~/.dubbo` 或显式配 `file`，否则重启后缓存丢失，注册中心不可用时无法冷启动。** `MetaCacheManager` 另有一份 `.metadata` 缓存（LRU 100 条，路径由 `dubbo.meta.cache.filePath` 指定），按 revision 索引。

### 9.2 注册中心全挂：分场景回答

| 场景 | 能否调用 | 原因 |
| --- | --- | --- |
| 已启动、内存有列表 | ✅ | 调用不经过注册中心，负载均衡与容错照常 |
| 重启、磁盘缓存存在 | ✅（有限） | 从 `.cache`/`.metadata` 恢复；**新扩容实例看不到** |
| 重启、无缓存 | ❌ | 首次订阅失败；`check=false` 能启动，但首次调用仍无地址 |
| 新服务首次上线 | ❌ | 没有历史缓存 |
| 实例下线/故障摘除 | ⚠️ | 收不到推送，死实例继续吃流量，靠重试/熔断兜底 |
| 接口元数据变更 | ⚠️ | 拿不到新 revision 的元数据，新方法调用报错 |

**结论**：注册中心挂了，**存量调用能继续，系统进入「盲飞」**；盲飞期间扩容、发布、摘除全部失效。注册中心高可用与客户端容错互补，不能互相替代（详见 [RPC 与服务治理](../../../distributed-systems/rpc-and-service-governance.md) 4.5）。

### 9.3 check=false 的真实代价

| 配置 | 语义 | 代价 |
| --- | --- | --- |
| `dubbo.consumer.check=false` | 启动时没有可用提供者也不报错 | 首次调用才炸，错误从「启动失败」推迟到「首个请求 500」 |
| `dubbo.registry.check=false` | 注册中心连不上也继续启动 | 进程起来了但订阅为空，日志只有连接失败警告 |
| `lazy=true` | 3.2.6 中 `AbstractReferenceConfig#getLazy()` 未见消费点；Spring 的 `lazyProxy` 是另一套机制 | 实际语义按版本核实，不要依赖它做启动优化 |

**实践**：`check=false` 应配合**就绪探针自检**，否则只是把故障从启动期挪到流量期。它是「允许启动」，不是「保证可用」。

### 9.4 启动顺序与优雅上下线

| 阶段 | 顺序 | 原因 |
| --- | --- | --- |
| 提供者启动 | 元数据上报 → 本地 export → 注册 | 消费端拿到地址时元数据已就绪 |
| 消费者启动 | 建 `RouterChain` → 注册 consumer URL（可选）→ subscribe | 首推到达前就有路由骨架 |
| 停机 | unregister → 广播只读事件 → 等连接关闭（或超时）→ 关端口/线程池 | `HeaderExchangeServer#close(timeout)` 等的是 `getChannels().anyMatch(Channel::isConnected)`，没有在途请求计数 |
| 发布 | 新实例预热后再接流量 | 避免「已注册但 JIT 未热」的慢请求 |

**边界**：`DubboBootstrap#stop()` 的 unregister 是尽力而为；注册中心不可用时 unregister 失败，节点会在会话超时后消失，这段时间是「幽灵实例」窗口。优雅停机的完整步骤（只读事件、`shutdown.wait`、线程池收敛）见 [治理与可靠性](governance-and-reliability.md) §7.2。

### 9.5 推送风暴与节流

风暴成因：滚动发布时 N 个实例依次上下线，每次变更触发一次全量推送，M 个消费者各收一份 → N × M 次全量序列化 + diff。

| 手段 | 机制 | 代价 |
| --- | --- | --- |
| `registry.delay` | 通知延迟合并 | 故障摘除也延迟 |
| 应用级发现 | 一次发布只改 1 个应用节点 | 需要迁移 |
| Nacos 长连接推送合并 | 服务端按服务聚合变更 | 仍受实例数影响 |
| 消费端缓存 | `revisionsToUrls`、`cachedInvokerUrls` | 首次仍要全量计算 |
| 分批发布 | 每批间隔大于推送收敛时间 | 发布变慢 |

**追问：滚动发布时消费端 CPU 为什么尖刺？** 每次推送都要全量 diff + 重建路由链，应用级还要按 revision 拼 URL——**实例/接口越多，单次推送越贵**。

---

## 10. 多注册中心、多集群与 Kubernetes

### 10.1 多注册中心：同区域优先

`ZoneAwareCluster`（`cluster=zone-aware`）把多个注册中心返回的 `ClusterInvoker` 当候选，按 `preferred` → 同 `zone` → 全量负载均衡三级选择。

`doInvoke` 分三层：先遍历所有 `ClusterInvoker`，命中 `preferred=true` 且可用就调用；否则从 `RpcContext` 取附件 `registry_zone`（`REGISTRY_ZONE`）与 `registry_zone_force`（`REGISTRY_ZONE_FORCE`），或经 `ZoneDetector` 推导，找注册中心 URL 上 `zone` 参数相同的一个；`registry_zone_force=true` 时无匹配直接抛错；最后按注册中心权重做一次负载均衡兜底（3.2.6 第 66~104 行）。

```yaml
dubbo:
  registries:
    bj: { address: nacos://nacos-bj:8848, parameters: { zone: bj, preferred: true } }
    sh: { address: nacos://nacos-sh:8848, parameters: { zone: sh } }
  consumer:
    cluster: zone-aware
```

| 配置 | 作用 | 边界 |
| --- | --- | --- |
| `preferred=true` | 本机房注册中心优先 | 本机房全挂才跨机房，避免跨机房 RT |
| `zone` | 注册中心所属机房 | 要与实例 zone 对齐，否则永远走兜底 |
| `registry_zone` / `registry_zone_force`（请求附件） | 指定本次调用期望的机房 / 同 zone 无可用时是否强制失败 | 不传则由 `ZoneDetector` 推导；`force` 开了就失去跨机房容灾 |

### 10.2 注册中心选型表

| 维度 | ZooKeeper | Nacos 2.x/3.x | Consul | etcd | Kubernetes |
| --- | --- | --- | --- | --- | --- |
| 一致性 | CP（ZAB） | 临时 AP / 持久 CP | CP（Raft） | CP（Raft） | 依赖 apiserver/etcd |
| 健康检查 | session | 长连接/心跳 | TTL + 脚本/TCP/HTTP | lease | readiness probe |
| 通知 | watch（一次性） | 长连接推送 | blocking query | watch（revision） | watch（Informer） |
| 配置中心 | 可兼任 | 内置 | 内置 KV | 可兼任 | ConfigMap |
| 容量 | 节点 × URL，内存常驻 | 服务 + 实例，聚合好 | 中等 | 不适合高频心跳 | 大规模（EndpointSlice） |
| Dubbo 适配 | 成熟（接口级） | 官方主推（双模式） | 社区实现 | 社区实现 | 3.x 原生 |

### 10.3 Kubernetes 原生服务发现

**结论**：3.x 提供 `kubernetes` 注册中心实现，直接读 K8s 的 `Pod` 与 `Endpoints`，不引入额外注册中心进程。

| 组件 | 作用 | 源码依据 |
| --- | --- | --- |
| `KubernetesServiceDiscovery` | fabric8 `SharedIndexInformer<Pod>` 监听 Pod，`Endpoints` 取就绪地址 | 3.2.6 第 79、185~202 行 |
| `KubernetesRegistry` | 接口级兼容层，把 URL 映射成 K8s 资源 | 58 行薄封装 |
| `KubernetesMeshEnvListener` | Mesh 环境从 Sidecar 环境变量取实例信息 | 同名类 |

```yaml
dubbo:
  registry:
    address: kubernetes://127.0.0.1:6443   # 集群内用 ServiceAccount
    parameters:
      namespace: order
```

**边界**：K8s `Service` 是 L4 负载均衡，与客户端发现并存会出现「双跳」，要直连 Pod 需 headless Service；Pod 的 readiness 才是真正的健康信号；多 K8s 集群需要网格或 xDS 打通，`kubernetes` 注册中心本身不解决跨集群。

### 10.4 跨机房注册

跨机房有三种做法：所有实例注册到同一集群（简单，但机房故障全局不可用、跨机房心跳延迟高）；每机房一套 + 异步同步元数据（隔离故障，但跨机房发现慢）；每机房一套 + 消费端 `zone-aware` 聚合（最灵活，配置最复杂）。**优先「同机房注册 + 同机房消费」，跨机房只做容灾兜底**——跨机房延迟是路由的职责，不是注册中心的。

## 11. 边界：八种失真与降级

| # | 现象 | 根因 | 表现 | 处置 |
| --- | --- | --- | --- | --- |
| 1 | 元数据中心不可用 | 外部 `MetadataReport` 挂/网络不通 | 有实例、拼不出 URL；`REGISTRY_FAILED_REFRESH_ADDRESS` | 本地 `.metadata`、内嵌 `MetadataService`、10s 重试 |
| 2 | 接口变更后 `NoSuchMethod` | 元数据上报失败，实例仍带旧 revision | 消费端按旧元数据建 Invoker | 查上报日志；重启触发重报；监控 revision 变化 |
| 3 | ZK 会话超时误判 | 长 GC/网络抖动/机房切换 | 健康实例被摘，流量瞬间集中 | 调大 `session`；监控 `Expired`；ZK 独立网络 |
| 4 | Nacos 推送丢失 | 长连接重连窗口/客户端 bug | 地址滞后，新实例收不到流量 | Redo 重连；升级客户端；对账 `getAllInstances` |
| 5 | 跨机房注册 | 实例注册到远端集群 | 跨机房 RT、带宽、故障扩散 | 就近注册 + `zone-aware`；禁止跨机房心跳 |
| 6 | `consumers` 噪音 | 每个消费者都注册 | 写入放大、watch 风暴 | 关闭 consumer 注册；用 metrics/链路替代 |
| 7 | 本地缓存陈旧 | 回滚后 `.cache` 未更新 | 重启后按旧地址调用 | 发布后校验缓存；`file=` 指向可清理目录 |
| 8 | 应用级 `group`/`version` 不匹配 | 消费端 `group` 写错或通配不当 | 实例在，但没有匹配的 `ServiceInfo`，即无可用 Invoker | 对齐 `group`/`version`；检查 `MetadataInfo.ServiceInfo` |

**追问：哪种最危险？** 第 3 种（ZK 会话误判）与第 2 种（revision 未更新）：前者导致健康实例被摘，后者让新方法调不通，且**日志都没有明显错误**，只能靠地址数突变、`NoSuchMethod` 计数发现。

## 12. 高频追问集

**Q1：注册中心挂了，服务还能调吗？**
能：调用不经过注册中心，消费端有内存列表 + 磁盘缓存（`~/.dubbo/dubbo-registry-*.cache`）。但不能扩容、感知不到下线、新服务首次订阅会失败；注册中心高可用与客户端容错互补。

**Q2：接口级和应用级的本质区别？**
注册单位从「接口+版本+分组」变成「应用实例」，接口元数据搬到元数据中心按 `revision` 去重；数据量从 O(接口×实例) 降到 O(应用×实例)。代价是首次订阅 1 跳变 4 跳，多两个依赖。

**Q3：为什么 3.x 一定要改应用级？**
接口级节点数是接口数与实例数的乘积，微服务拆分 + 扩容让注册中心平方级膨胀：内存、写事务、watch、推送全部承压。应用级把「接口数」换成「应用数」，量级下降约一个数量级，但仍是 O(应用数 × 实例数) 的乘积模型。

**Q4：本地缓存文件在哪？格式是什么？**
`~/.dubbo/dubbo-registry-<app>-<host>-<port>.cache`（`AbstractRegistry` 第 129~132 行），Properties 格式，key 是 `serviceKey.category`，value 是空格分隔的 URL；写时 `.lock` 互斥；可用 `dubbo.registry.file` 覆盖。

**Q5：check=false 的代价？**
启动不校验，故障从启动期推迟到首次调用；注册中心也不可用时进程能起来但订阅为空。它适合「允许先起、靠探针自检」，不适合掩盖注册中心故障。

**Q6：双注册和双订阅分别解决什么？**
双注册让 3.x 提供者同时出现在接口级与应用级两套坐标里，2.x 消费者仍能发现它；双订阅让 3.x 消费者同时持有两套地址，`APPLICATION_FIRST` 下优先应用级、无地址回退接口级。

**Q7：APPLICATION_FIRST 的决策依据？**
`MigrationAddressComparator`（默认 `DefaultMigrationAddressComparator`）：应用级/接口级地址数比值 ≥ threshold 就切；只有一边有地址时直接选有地址的一边。`proportion<100` 按调用随机回落，`delay` 控制等待首推。

**Q8：应用级下怎么知道接口对应哪个应用？**
`ServiceNameMapping`：key 是接口名，group 是 `mapping`，value 是应用名 CSV，存元数据中心；也可用 `provided-by` 直接声明。映射变化由 `MappingListener` 推送，消费端重新订阅。

**Q9：一个实例暴露 50 个接口，会建 50 个 Invoker 吗？**
只有消费端引用了这 50 个接口才会。目录按 `ProtocolServiceKeyWithAddress` 组织，一个实例对每个匹配的 `ServiceInfo` 派生一个 Invoker；未引用的接口不出现在消费端。

**Q10：推空保护是什么？**
区分「真的没有提供者」（`empty://` → 禁止调用）与「通知残缺」（空列表 → 复用缓存）。应用级多一层：元数据全空时本次通知不生效，10s 后重试。

**Q11：如何做不停机迁移？**
提供端先 `all` → 消费端 `APPLICATION_FIRST` → 观察两套地址数对齐 → 按接口/应用灰度切 `FORCE_APPLICATION` → 最后提供端 `instance`。全程用配置中心热更新，回滚只改 `step`。

**Q12：Nacos 2.x 的 gRPC 长连接意味着什么？**
注册、订阅、心跳、推送共用一条连接，连接状态即健康信号，断开即摘临时实例。好处是推送可靠、延迟低；代价是一次抖动可能被摘，客户端必须 Redo 重连并重做注册/订阅。

---

## 13. 参考资料

- Dubbo 3 应用级地址发现迁移指南：<https://cn.dubbo.apache.org/zh-cn/docs/migration/migration-service-discovery/>
- Dubbo 3 应用级服务发现迁移示例：<https://cn.dubbo.apache.org/zh-cn/blog/2024/05/13/应用级服务发现迁移示例/>
- Dubbo 3.x 源码（3.3 分支）：<https://github.com/apache/dubbo/tree/3.3>
- Nacos 官方文档：<https://nacos.io/docs/latest/>
- ZooKeeper 官方文档（session、watch、`jute.maxbuffer`）：<https://zookeeper.apache.org/doc/current/>

**本文源码锚点**（除注明外按本地 3.2.6 逐行核对）：`Registry`、`RegistryFactory`、`RegistryService`、`NotifyListener`、`RegistryProtocol#export` / `#doRefer`、`InterfaceCompatibleRegistryProtocol#getMigrationInvoker`、`RegistryDirectory#notify` / `#refreshInvoker` / `#toInvokers`、`ServiceDiscoveryRegistryDirectory#toInvokers`、`ServiceDiscoveryRegistry#doSubscribe` / `#subscribeURLs`、`ServiceInstancesChangedListener#doOnEvent`、`ServiceNameMapping`、`ServiceInstanceMetadataUtils`、`MetaCacheManager`、`MigrationInvoker#invoke`、`MigrationRuleHandler#doMigrate`、`MigrationRule#getStep` / `#getThreshold`、`DefaultMigrationAddressComparator#shouldMigrate`、`ConfigValidationUtils#genCompatibleRegistries`、`ZookeeperRegistry#doRegister` / `#doSubscribe` / `#toUrlPath`、`NacosServiceName`、`NacosServiceDiscovery`、`KubernetesServiceDiscovery`、`ZoneAwareClusterInvoker#doInvoke`、`AbstractRegistry` 构造器 / `#doSaveProperties`。

**未逐行核验项**：3.3 的 `ServiceDiscoveryRegistry`、`ServiceInstancesChangedListener`、`KubernetesServiceDiscovery` 与 3.2.6 的一致性；`ServiceIntrospection` 在 3.3 的包路径；Nacos 3.x 客户端与 Dubbo 3.3 的兼容矩阵。

**兄弟专题**：[架构与核心对象](architecture-and-core-model.md)、[SPI 与扩展机制](spi-and-extension.md)、[服务暴露与引用](service-export-and-reference.md)、[协议、传输与线程模型](protocol-transport-and-thread-model.md)、[序列化与编解码](serialization-and-codec.md)、[Triple 与跨语言](triple-and-cross-language.md)、[集群、路由与负载均衡](cluster-routing-and-load-balancing.md)、[治理与可靠性](governance-and-reliability.md)、[可观测性与运维调优](observability-ops-and-tuning.md)、[生态演进与选型](ecosystem-evolution-and-selection.md)

## 附：一页速记

1. 三个中心：注册中心存实例、元数据中心存接口（按 revision 去重）、配置中心存规则；都只在发现路径上，不在调用路径上。
2. 四件套：`RegistryFactory`（`@Adaptive(protocol)`）、`Registry`、`RegistryService`、`NotifyListener`；推送契约五条——全量、首推全量、按类型全量、空推 `empty://`、顺序由实现保证。
3. `RegistryProtocol` 是装饰器：伪协议 → 订阅 override → 真协议 `export` → 裁剪 URL → `register`；先暴露后注册。注册四类 URL：`providers`（选址）、`consumers`（拓扑，可关）、`routers`、`configurators`。
4. `RegistryDirectory` 五步：`empty://` 即禁调 → 空列表复用缓存 → URL diff 复用 Invoker → 重建 RouterChain → 销毁废弃连接。
5. ZK：`/dubbo/<interface>/<category>/<encoded URL>`；`dynamic` 默认 true = 临时节点；watch 一次性，回调要重拉全量；`jute.maxbuffer` 1MB。
6. Nacos：接口级 serviceName = `providers:interface:version:group`；应用级 = 应用名 + metadata（revision/endpoints）；2.x 起长连接推送、断连即摘。
7. 接口级账本：节点数 = 接口 × 实例；一次发布写入 = 接口数；扩容推送 = 接口 × 订阅者。
8. 应用级三变：注册实例、映射进元数据、按应用订阅；revision 是内容哈希，同 revision 只取一次元数据。
9. 应用级通知：实例按 revision 分组 → 取 `MetadataInfo`（本地 `.metadata` 优先）→ instance × ServiceInfo → URL → notify；元数据全空则本次不生效、10s 重试。
10. 迁移开关：`register-mode` = interface/instance/**all**；`dubbo.application.migration.step` = FORCE_INTERFACE/**APPLICATION_FIRST**/FORCE_APPLICATION（旧键 `service-discovery.migration` 仅兼容）；规则热更新可回滚。双注册由 `genCompatibleRegistries` 复制出 `registry://` + `service-discovery-registry://` 两条链路。
11. 决策：`MigrationAddressComparator` 比地址数比值 ≥ threshold；`proportion` 是每调用随机回落，不是一次决策；默认兜底 0.0，生产建议 1.0。
12. 容错：缓存文件 `~/.dubbo/dubbo-registry-*.cache` + `.metadata`；注册中心挂了存量能调、扩容/摘除失效；`check=false` 只保证启动，不保证可用。
13. 记忆句：**接口级是「一个接口一本地址簿」，应用级是「一个应用一份花名册 + 一本共享说明书」——地址簿按接口数复印，花名册只印一份。**

> 一句话：注册发现的演进不是换了个注册中心，而是把「谁在哪」和「长什么样」拆成两类数据——前者要新鲜，后者要省流量；拆开之后，复杂度从注册中心转移到了客户端的缓存、revision 与迁移规则上。
