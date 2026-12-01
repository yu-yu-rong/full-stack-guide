# 可观测性、运维与性能调优：Metrics、Tracing、QoS 与故障排查

> 一句话概括：Dubbo 的可观测性不是「接一个 APM」就完事，而是**四个入口各司其职**——Metrics 回答整体水位、Tracing 回答这一次慢在哪、AccessLog 回答谁调了什么、QoS 回答不重启怎么挖现场；
> 本文按「开什么 → 采什么 → 怎么查 → 怎么调」把四者串成运维链路，给出可复制的 Prometheus 配置、QoS 命令与故障 SOP。

预计阅读时间：大约 80 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x** 为基线（写作时最新 3.3.7）。3.2 起 Metrics/Tracing 内置于框架，不再依赖 2.7 的 `dubbo-monitor` 与自写 Filter；3.3 继续补 OTLP 与线程池/Netty 指标。源码锚点用 `类名#方法名` 标注，逐行核对基于本地 **3.2.6 源码树（携程分支）**；3.3 的模块与配置项以官方 3.3 配置手册和 GitHub 3.3 分支核对，不一致处会写明。未核验项标注「未核验」，不编造指标名、类名与命令。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1~2.2、4.1、5.1~5.2、7.1 | 四个入口干什么、怎么开 Metrics/accesslog、QoS 怎么连 |
| 中级（1~3 年） | 2.3~2.4、3.2~3.3、5.3、7.2~7.9 | 指标怎么采、traceId 怎么透传、命令怎么用、故障怎么查 |
| 高级（3 年+） | 2.3~2.5、3.4~3.5、6.2、8 | 基数与采样代价、Admin 数据来源、线程池估算与压测 |
| 选型/架构 | 1.2、1.4、4.2、5.4、9.2 | 3.x 内置 vs 2.7 外挂、暴露面与权限、观测自身开销 |

目录：1 三大支柱与落点 · 2 Metrics · 3 Tracing · 4 Logging · 5 QoS · 6 Admin · 7 故障排查 SOP · 8 性能调优 · 9 3.3 增强与边界 · 10 高频追问 · 11 参考资料

---

## 1. 三大支柱与 Dubbo 的落点

### 1.1 四个入口，不是三个

**结论**：通用可观测性是 Logging/Metrics/Tracing 三支柱；Dubbo 多一个**控制面入口 QoS**——它不产生观测数据，而是让你在进程内查询与改变状态。

| 入口 | 回答的问题 | 数据形态 | 采集位置 | 消费者 |
| --- | --- | --- | --- | --- |
| Metrics | QPS/RT/错误率/线程池水位是否正常 | 低基数时间序列 | `MetricsFilter` + 采样器 | Prometheus、Grafana |
| Tracing | 这一次慢在哪个 span、断在哪个服务 | trace 树（采样） | 两端 Observation | Zipkin、SkyWalking、ARMS |
| Logging | 谁调了哪个方法、参数与异常栈 | 文本事件 | `AccessLogFilter`（提供端） | ELK/Loki |
| QoS | 现在有哪些服务/端口/连接，能否摘流 | 命令输出 | 进程内 22222 控制台 | 运维、探针 |

真实排障顺序常是「Metrics 报警 → QoS 看现场 → Tracing 定位 → 日志确认」。QoS 是唯一能在**不改配置、不重启、不依赖外部系统**时回答「这个进程现在暴露了什么、连了谁」的入口。

**边界**：四者都是旁路，但「旁路」不等于无风险——Metrics 丢了不影响调用，accesslog 会写满磁盘，QoS 端口暴露是安全事故。

### 1.2 3.x 内置 vs 2.7 外挂

| 能力 | 2.7 | 3.2/3.3 | 实质差异 |
| --- | --- | --- | --- |
| 调用统计 | `MonitorService` 分钟级聚合 | 事件总线 + Micrometer | 从外部拉变进程内实时 |
| Prometheus | 社区 Filter/自建 exporter | `dubbo-metrics-prometheus` 内置 20888 | 指标名与标签统一 |
| Tracing | 手写 Filter 塞 traceId 或挂 agent | Micrometer Observation + bridge | 埋点标准化、传播可配 |
| 线程池 | 无 | `ThreadPoolMetricsSampler` + 拒绝事件 | 打满从「猜」变「看」 |
| 注册中心 | 无 | `dubbo-metrics-registry` | 推送抖动可观测 |
| 运维 | QoS（2.6 起） | `metrics`/`getConfig`/`getAddress`/探针 | 控制面更完整 |

**边界**：内置不等于免费。2.7 是分钟级聚合、分辨率低；3.x 实时聚合分辨率高，但每个 `interface+method+group+version` 都是一组标签，全量开后最容易炸的是 Prometheus series 数，而非框架性能。

### 1.3 数据流总图

```mermaid
flowchart LR
    subgraph P["提供者进程"]
        INV["业务实现"] --> F1["Filter 链"]
        F1 --> MF["MetricsFilter<br/>RequestEvent"]
        F1 --> AF["AccessLogFilter"]
        F1 --> ORF["ObservationReceiverFilter<br/>SERVER span"]
        MF --> COL["DefaultMetricsCollector<br/>+ samplers"]
        COL --> REG["MeterRegistry"]
        ORF --> TR["Tracer / Exporter"]
        TP["线程池 / 注册中心"] -.-> COL
    end
    REG -->|"pull /metrics"| PROM["Prometheus"]
    TR -->|"OTLP / Zipkin"| BE["追踪后端"]
    PROM --> GRAF["Grafana / 告警"]
    AF --> LOG["日志 / ELK"]
    QOS["QoS 22222"] -.->|"查询 / 摘流 / 调用"| P
```

要点：Metrics 两端都采（`side=provider/consumer`），Tracing 的 SERVER span 只在提供端，AccessLog 只在提供端；QoS 不参与调用链，但 `offline` 会改注册中心状态。

### 1.4 先问「给谁看」

值班告警要应用/方法级聚合与 1~5 分钟窗口，不该用原始 trace 告警；性能优化要方法级 P99 + 线程池/连接水位，不能只看平均值；故障复盘要单条 trace + accesslog + 变更记录，别把 accesslog 当审计库；容量规划要历史趋势 + 单机上限，而不是瞬时峰值乘机器数。

**一句话**：可观测性第一个决策不是「装什么」，而是「每个使用方要多细、留多久、能接受多少开销」。没答案时先开少量核心 Metrics + QoS，比全量 Tracing 划算。

---

## 2. Metrics：从开关到告警

### 2.1 开启方式与依赖

**结论**：`dubbo-metrics-default` 负责采集，`dubbo-metrics-prometheus` 负责暴露；开启后在 **20888** 端口暴露 `/metrics`。

```xml
<dependency>
  <groupId>org.apache.dubbo</groupId>
  <artifactId>dubbo-metrics-prometheus</artifactId>
  <version>3.3.7</version>
</dependency>
```

```yaml
dubbo:
  metrics:
    protocol: prometheus          # 有 Prometheus 依赖时缺省取 prometheus，否则 default
    enable-jvm: true              # JVM 指标
    enable-threadpool: true       # 线程池（打满排查关键）
    enable-registry: true         # 注册/订阅/通知
    enable-metadata: true         # 元数据推送
    enable-rpc: true              # 调用指标，默认 true
    aggregation:
      enabled: true
      bucket-num: 5
      time-window-seconds: 120
    histogram:
      enabled: false              # 开了要算基数账
    prometheus:
      exporter:
        enabled: true
        metrics-port: 20888
```

**源码依据**（3.2.6）：`MetricsConfig` 字段即 `protocol/enableJvm/enableThreadpool/enableRegistry/enableMetadata/enableRpc/aggregation/histogram/prometheus`；`MetricsConstants` 定义 `PROMETHEUS_DEFAULT_METRICS_PORT = 20888`、`PROMETHEUS_DEFAULT_METRICS_PATH = "/metrics"`、`PROMETHEUS_DEFAULT_PUSH_INTERVAL = 30` 秒、`PROMETHEUS_DEFAULT_JOB_NAME = "default_dubbo_job"`。`ConfigManager#loadConfigs` 注释明确 `// load dubbo.metrics.xxx`。

**边界**：`enable-rpc` 默认 true，但真正采集取决于 `MetricsFilter` 是否激活（`MetricsFilter#setApplicationModel` 读的正是 `getMetrics().map(MetricsConfig::getEnableRpc).orElse(true)`）。还有一层容易忽略：只要 classpath 有 Micrometer，`DefaultApplicationDeployer#initMetricsReporter` 就会 `collector.setCollectEnabled(true)`，协议缺省时按「有没有 Prometheus 依赖」在 `prometheus`/`default` 间选——所以「没配 metrics」也可能已经在采。Pushgateway 适合短生命周期任务，常驻服务优先 pull——push 会丢「实例消失」信号，且默认 job 名相同会让多实例互相覆盖。

### 2.2 指标地图：源码里的真实指标名

指标名集中在 `MetricsKey` 枚举，形如 `dubbo.%s.requests.total`，`%s` 由 `side` 填成 `provider`/`consumer`。

| 分类 | 源码指标名 | 类型 | 用途 |
| --- | --- | --- | --- |
| 请求总量 | `dubbo.%s.requests.total` | Counter | QPS 分子 |
| 成功/失败 | `.succeed.total` / `.failed.total` | Counter | 成功率 |
| 业务失败 | `.requests.business.failed.total` | Counter | 区分业务异常与框架失败 |
| 超时/限流 | `.requests.timeout.total` / `.requests.limit.total` | Counter | 专项 |
| 网络/编解码 | `.failed.network.total` / `.failed.codec.total` | Counter | 连接、序列化 |
| 服务不可用 | `.failed.service.unavailable.total` | Counter | 无提供者、路由为空 |
| 处理中 | `.requests.processing.total` | Gauge | 在途并发 |
| QPS | `dubbo.%s.qps.total` | Gauge | 聚合后每秒请求 |
| RT | `dubbo.%s.rt.milliseconds.last/min/max/sum/avg` | Gauge | 基础延迟 |
| RT 分位 | `.rt.milliseconds.p50/p90/p95/p99` | Gauge | 长尾 |
| 直方图 | `.rt.milliseconds.histogram` | Histogram | 需 bucket 时 |
| 消费端无可用 | `dubbo.consumer.invoker.no.available.count` | Counter | `No provider` 直接证据 |
| 线程池 | `dubbo.thread.pool.active.size` / `queue.size` / `thread.count` / `max.size` / `core.size` / `largest.size` / `reject.thread.count` | Gauge/Counter | 打满与拒绝 |
| 注册 | `dubbo.registry.register.requests.*`、`.subscribe.num.*` | Counter | 注册/订阅失败 |
| 目录 | `dubbo.registry.directory.num.all` / `.valid.total` / `.to_reconnect.total` / `.disable.total` | Gauge | 地址健康度 |
| 通知 | `dubbo.registry.notify.requests.total` / `.notify.num.last` | Counter/Gauge | 推空/推送风暴 |
| 元数据 | `dubbo.metadata.push.num.total` 等 | Counter | 应用级发现通道 |
| 应用 | `dubbo.application.info.total` | Counter | 存活/版本标签 |

**Prometheus 命名**：Micrometer 把 `.` 转 `_`、Counter 加 `_total`，所以 `dubbo.provider.requests.total` 通常呈现为 `dubbo_provider_requests_total`。**以实例 `/metrics` 实际输出为准**，不要背死字符串再写告警。

标签（`TAG_*`）：`application.name`、`application.module.id`、`interface`、`method`、`group`、`version`、`ip`、`pid`、`hostname`。基数就来自 `interface × method × group × version`：50 方法 × 3 版本 = 150 组 series。

### 2.3 采集链路：事件总线而非同步埋点

**结论**：Filter 在调用前后各发一个事件，`MetricsDispatcher` 广播给 `DefaultMetricsCollector`，Collector 内存计数/聚合，Reporter 在 scrape 时导出快照。

```mermaid
sequenceDiagram
    participant B as 业务线程
    participant F as MetricsFilter
    participant EB as MetricsEventBus
    participant C as DefaultMetricsCollector
    participant R as PrometheusReporter
    B->>F: invoke(...)
    F->>EB: before(RequestEvent)
    EB->>C: 计数 +1，记录开始时间
    F->>B: invoker.invoke(...)
    B-->>F: Result / Throwable
    F->>EB: after() 或 error()
    EB->>C: 成功/失败/RT
    Note over R: scrape 时
    R->>C: collect()
    C-->>R: List<MetricSample>
```

**源码锚点**：`MetricsFilter#invoke` 里 `RequestEvent.toRequestEvent` → `MetricsEventBus.before` → `invocation.put(METRIC_FILTER_EVENT, event)`，`onResponse/onError` 取回再 `after/error`。整段包在 `try/catch (Throwable)` 中，异常只 `LOGGER.warn`——这是「观测不影响业务」的实现，代价是指标丢了只有一行 warn。`DefaultMetricsCollector#collect()` 先判 `isCollectEnabled()`，再遍历 samplers，最后 `super.export(MetricsCategory.REQUESTS)`。

**边界**：事件对象挂在 `Invocation` 上，不依赖 ThreadLocal，因此异步回调也能拿到；聚合在进程内完成，**多实例不聚合**，Grafana 必须 `sum by (application_name, method)`。

### 2.4 Prometheus 抓取、看板与告警

```yaml
scrape_configs:
  - job_name: 'dubbo-provider'
    metrics_path: '/metrics'
    scrape_interval: 15s
    static_configs:
      - targets: ['10.0.1.11:20888', '10.0.1.12:20888']
        labels: { env: 'prod', app: 'order-provider' }
  - job_name: 'dubbo-k8s'
    kubernetes_sd_configs: [{ role: pod }]
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_dubbo_metrics]
        action: keep
        regex: 'true'
      - source_labels: [__meta_kubernetes_pod_ip]
        target_label: __address__
        replacement: '${1}:20888'
```

| 面板 | PromQL 思路 | 读法 |
| --- | --- | --- |
| 流量/错误率 | `sum(rate(..._requests_total[1m])) by (application_name)` | 先确认是否真出问题 |
| RT 分位 | `dubbo_provider_rt_milliseconds_p99` 或 `histogram_quantile` | 均值正常但 P99 飙升 = 长尾/排队 |
| 线程池 | `active_size`、`queue_size`、`reject_thread_count` | active 贴 max = 即将拒绝 |
| 注册中心 | `notify_num_last`、`directory_num_valid_total` | 地址骤降 = 推空 |

```yaml
groups:
  - name: dubbo-rules
    rules:
      - alert: DubboHighErrorRate
        expr: sum(rate(dubbo_provider_requests_failed_total[5m])) by (application_name)
              / sum(rate(dubbo_provider_requests_total[5m])) by (application_name) > 0.05
        for: 5m
      - alert: DubboThreadPoolSaturation
        expr: dubbo_thread_pool_active_size / dubbo_thread_pool_max_size > 0.85
        for: 3m
      - alert: DubboThreadPoolReject
        expr: increase(dubbo_thread_pool_reject_thread_count[5m]) > 0
      - alert: DubboNoProvider
        expr: increase(dubbo_consumer_invoker_no_available_count[5m]) > 0
      - alert: DubboP99High
        expr: dubbo_provider_rt_milliseconds_p99 > 1000
        for: 5m
```

**边界**：不要对 Gauge 用 `rate()`（`qps.total` 本身已聚合）；低流量接口用错误**绝对值**而非比例；20888 是第二个监听端口，K8s NetworkPolicy/ServiceMonitor 要单独放行；容器里 `ip` 标签可能是 Pod IP，做实例下钻前先确认。

### 2.5 聚合与直方图：分辨率的代价

| 维度 | aggregation | histogram |
| --- | --- | --- |
| 输出 | `qps.total`、`rt.p99` 等 Gauge | bucket/le/sum/count |
| 算法 | 进程内 TDigest 近似 | 服务端 `histogram_quantile` |
| 跨实例合并 | **不能**（近似分位再平均是错的） | 能（bucket 可加） |
| 基数 | 每方法一组 | 每方法 × bucket 数 |
| 配置 | `bucket-num`、`time-window-seconds`、`qps-time-window-mill-seconds` | `buckets-ms`、`min/max-expected-ms`、`percentiles` |

源码：`AggregationConfig` 与 `HistogramConfig` 字段如上；聚合底层是 `TimeWindowQuantile` + `DubboMergingDigest`，不是精确分位。

**边界**：进程内 P99 不能跨实例平均，要跨实例就开 histogram；TDigest 在低流量/小窗口下误差大；bucket 必须按业务量级设计，否则全落 `+Inf`；`enable-jvm` 带来的 `jvm_*` series 常比 Dubbo 自身还多。

**Metric 自身的三条边界**：采集开销是「每调用两次事件 + Map 读写 + 计数」，只开需要的类别；基数是 `interface × method × version` 的乘法，关方法级或先聚合；「静默丢失」最隐蔽——Filter 内异常只 warn，Collector 未初始化时 `collect()` 直接返回空，上线后先验证 `/metrics` 非空再谈看板。

---

## 3. Tracing：从 attachment 到 OTLP

### 3.1 只写 Dubbo 的落地

trace/span 模型、W3C `traceparent`、头采样 vs 尾采样、OTel 的 API/SDK/Collector 分层，已在 [分布式追踪](../../../distributed-systems/distributed-tracing.md) 讲透，本文不复述，只回答三个 Dubbo 特有问题：span 怎么产生、traceId 怎么穿过 attachment、异步/流式为什么丢。

### 3.2 接入：Micrometer Observation + Bridge

**结论**：Dubbo 3.2 起不自己实现 Tracer，而是借 Micrometer Observation 埋点，再用 bridge 导出到 Zipkin/OTLP。官方 tracing 文档原话：「Dubbo 借助 Micrometer Observation 完成 Tracing 的全部埋点工作，再通过 Micrometer 提供的各种 Bridge 适配」。

```xml
<dependency>
  <groupId>org.apache.dubbo</groupId>
  <artifactId>dubbo-spring-boot-tracing-otel-otlp-starter</artifactId>
  <version>3.3.7</version>
</dependency>
```

```yaml
dubbo:
  tracing:
    enabled: true                 # 默认 false
    sampling:
      probability: 0.1            # 默认 0.1
    propagation:
      type: W3C                   # W3C / B3，默认 W3C
    baggage:
      enabled: true
      remote-fields: [tenant-id]
    tracing-exporter:
      otlp-config:
        endpoint: http://otel-collector:4317
        timeout: 10s              # 默认 10s
        compression-method: none  # none / gzip
        headers: { auth: admin }
```

**依据**：`TracingConfig` 字段为 `enabled`（默认 false）、`sampling`、`baggage`、`propagation`、`tracingExporter`；`SamplingConfig.probability` 默认 `0.10f`；`PropagationConfig.type` 默认 `W3C`；`ExporterConfig` 含 `ZipkinConfig`（connect 1s/read 10s）与 `OtlpConfig`（timeout 10s、compression `none`、headers）。三者与官方配置手册一致。提供端埋点是 `ObservationReceiverFilter`：`@Activate(group = PROVIDER, order = -1)`，仅当 `tracing.enabled=true` 时取 `ObservationRegistry`，`invoke` 里 `SERVER.observation(...).start()` 并用 `observation.scoped(...)` 包住调用，`onResponse/onError` 里 `stop()`。

**边界**：`order=-1` 让 span 覆盖后续 Filter，但**不含 Netty 排队时间**（靠线程池指标补）；`enabled=false` 时直接透传、不报错，「接了依赖没数据」先查开关；starter artifact 名在小版本间调整过，别照抄旧坐标。

### 3.3 traceId 如何穿过 Dubbo：attachment 是载体

**结论**：消费端 inject 把 W3C `traceparent`（或 B3 多 header）写进 `RpcContext` 的 attachment，随 `Invocation` 序列化；提供端 extract 后作为 SERVER span 的父。

```mermaid
sequenceDiagram
    participant C as 消费者
    participant CX as 消费端 Observation
    participant N as 网络
    participant SX as ObservationReceiverFilter
    participant S as 提供端业务
    C->>CX: 发起调用
    CX->>CX: 创建 CLIENT span，inject 到 carrier
    CX->>N: Invocation（attachment 随请求发送）
    N->>SX: 到达提供端
    SX->>SX: extract → 远程 SpanContext
    SX->>SX: 创建 SERVER span，parent = 远程 span
    SX->>S: observation.scoped(业务)
    S-->>SX: 返回
    SX->>SX: stop()
```

| 环节 | 实现 | 注意 |
| --- | --- | --- |
| 载体 | `RpcContext` / `Invocation` attachment | 3.x 区分 Client/Server attachment，只读的别写回 |
| 注入/提取 | Micrometer `Propagator` | `propagation.type` 两端必须一致 |
| 业务读取 | `RpcContext.getServerAttachment()` | 自定义 Filter 重建 Invocation 时要保留 attachment |
| 日志关联 | bridge 写 `traceId`/`spanId` 进 MDC | pattern 用 `%X{traceId:-}` |

**边界**：attachment 不是无限 header 袋，塞大对象会撑大请求且跨语言只支持字符串；提供端自定义 Filter 若提前返回（缓存命中），span 仍建但业务时间变短，容易误判「变快」；`RpcContext` 是 ThreadLocal，异步回调读不到，要显式拷贝。

### 3.4 采样与导出

**结论**：Dubbo 是**头采样**（入口按 `probability` 决定，整链跟随），exporter 支持 Zipkin 与 OTLP，默认 10% 是「够看趋势、不够抓偶发错误」的折中。

日常容量/延迟分析用 1%~10% 头采样；错误必须可查时降采样 + Collector 尾采样；临时排障动态调 `probability`，事后调回；多语言混合用 `type=W3C` + OTLP。

**边界**：`probability` 每进程独立决策，配置不一致会出现「半条链路」；OTLP 的 gRPC 是 **4317**、HTTP 是 **4318**，填错端口是「导不出」的头号原因；Zipkin connect-timeout 仅 1s，Collector 抖动会造成「链路时有时无」的错觉。

### 3.5 异步与流式的三个丢 span 位置

| 位置 | 现象 | 原因 | 处理 |
| --- | --- | --- | --- |
| 业务线程池 | 子 span 变新 root | Context 在 ThreadLocal，池线程拿不到 | `Context.current().wrap(...)` 或框架传播 |
| CompletableFuture | `thenApply` 之后断链 | 换线程丢 Context | 每个异步跳板都包，别只包第一层 |
| Triple 流式 | 一个 SERVER span 覆盖不了整条流 | 流生命周期远长于单次调用 | 按「建流/每条消息/关流」分别建 span |

**边界**：`RpcContext` 的 ThreadLocal 与 Observation 的 Context 是两套机制，不要假设自动同步；自定义异步场景要么同时搬运，要么把业务字段放 baggage。

### 3.6 与 SkyWalking / ARMS 的集成

| 路线 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| agent 无侵入 | `-javaagent:skywalking-agent.jar` | 零改动、拓扑/告警一体 | 版本匹配、双 traceId 体系 |
| 内置 + OTLP | `dubbo.tracing.*` → Collector → 后端 | 标准协议、可换后端 | 自建 Collector、缺 APM 特性 |
| 商业 APM | ARMS 等 Java agent | 开箱即用 | 锁定、成本、合规 |

**边界**：agent 与内置**不要同时开**——两套埋点各自创建 traceId，后端看到两条互不关联的链路，甚至同一请求计两次。

---

## 4. Logging：accesslog 与动态日志级别

### 4.1 accesslog：谁来开、落到哪、长什么样

**结论**：accesslog 是提供端调用流水，由 `AccessLogFilter`（`@Activate(group = PROVIDER)`）实现，开启方式是给协议/服务加 `accesslog`。

```yaml
dubbo:
  protocol:
    name: dubbo
    port: 20880
    accesslog: true        # 或指定 logger 名
```

| 环节 | 实现 | 关键数字 |
| --- | --- | --- |
| 日志 key | `url.getParameter("accesslog")` | `ACCESS_LOG_KEY` |
| 输出 logger | 默认 `dubbo.accesslog.<serviceName>`；非默认值则写指定文件 | `LOG_KEY = "dubbo.accesslog"` |
| 缓冲 | 每个 key 一个 `ConcurrentLinkedQueue` | `LOG_MAX_BUFFER = 5000` |
| 刷盘 | `AccesslogRefreshTask` 定时 | `5s` |
| 轮转 | 文件日期变化则 rename 成 `原文件.yyyyMMdd` | `FILE_DATE_FORMAT` |
| 行格式 | `[入参时间] -> [出参时间] remote:port -> local:port - group/service:version method(类型) 参数` | `AccessLogData#getLogMessage` |

```text
[2026-12-01 10:00:00.123] -> [2026-12-01 10:00:00.456] 10.0.2.7:51234 -> 10.0.1.11:20880 - gray/com.example.OrderService:1.0.0 findById(long) [1]
```

**「每天」与「按应用」的真相**：Dubbo 只做「跨天 rename」，真正按天切分靠日志框架；Dubbo 把日志发给 `dubbo.accesslog.<service>`，**文件路径与 appender 由 logback/log4j2 决定**。

```xml
<appender name="ACCESS" class="ch.qos.logback.core.rolling.RollingFileAppender">
  <file>${LOG_HOME}/dubbo-access.log</file>
  <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
    <fileNamePattern>${LOG_HOME}/dubbo-access.%d{yyyy-MM-dd}.log</fileNamePattern>
    <maxHistory>7</maxHistory>
    <totalSizeCap>5GB</totalSizeCap>
  </rollingPolicy>
  <encoder><pattern>%msg%n</pattern></encoder>
</appender>
<logger name="dubbo.accesslog" level="INFO" additivity="false">
  <appender-ref ref="ACCESS"/>
</logger>
```

**边界**：accesslog 会打印参数值（`ToStringUtils.printToString(args)`），手机号/token 原样落盘；缓冲满（5000）时在**业务线程**同步刷盘，会直接抬高 RT；每个 accesslog key 一个队列，开很多个会放大内存。

### 4.2 accesslog 的安全边界：路径可写是漏洞

**结论**：`accesslog` 允许配成文件路径，若可被外部改写就是任意文件写入。Dubbo 用 `accesslog.fixed.path`（默认 `true`）限制，试图改路径时打 `VULNERABILITY_WARNING`。

源码告警大意是「不允许修改 accesslog 文件路径，将写入默认位置；请通过 `accesslog.fixed.path=true` 开启该能力并重启；出于安全考虑，强烈不建议在生产开启」，另有 `be aware of possible vulnerabilities` 一句（源码该字符串的拼接本身有瑕疵，此处为语意转述，不是逐字原文）。含义略绕：默认 `true` 表示「固定路径、不允许运行期改成任意文件」；设 `false` 才允许自定义路径。

**实践**：生产不要把 `accesslog` 暴露到动态配置；按服务分文件用 logger 配置而非 `accesslog=<path>`；升级时检查是否有 `accesslog.fixed.path=false`。

### 4.3 动态日志级别：QoS 是唯一不改配置的入口

```text
$ telnet 127.0.0.1 22222
dubbo> loggerInfo
dubbo> switchLogLevel DEBUG
OK
dubbo> switchLogLevel INFO
OK
```

`SwitchLogLevel` 支持 `0=ALL`、`1=TRACE`、`2=DEBUG`、`3=INFO`、`4=WARN`、`5=ERROR`、`6=OFF`，也接受级别名（大小写不敏感）。

**边界**：改的是 Dubbo 的 `LoggerFactory.setLevel`，是否影响业务日志取决于日志适配；调试完必须调回，框架不会自动回滚；`loggerInfo` 不打印配置来源。

### 4.4 日志策略

启动/服务暴露用 INFO、留 7~30 天（「服务没起来」的第一现场）；调用异常 WARN/ERROR、留 30 天，`ExceptionFilter` 会打业务栈；accesslog 只在排障窗口开、留 1~7 天并脱敏配额；线程池打满 WARN、留 30 天（同时会 dump jstack）；注册中心通知 DEBUG，默认别开——推送风暴时日志会爆。

**边界**：Dubbo 有错误码体系（`LoggerCodeConstants`，如 `COMMON_THREAD_POOL_EXHAUSTED`），按码搜比按文本搜准，但错误码不保证跨大版本稳定。

---

## 5. QoS：不重启的运维控制台

### 5.1 启用、端口与默认安全姿态

**结论**：QoS 默认开启、监听 **22222**、默认只允许本机访问，支持 telnet 与 HTTP。

| 配置 | 默认值 | 源码依据 |
| --- | --- | --- |
| `qos.enable` | `true` | `QosProtocolWrapper#startQosServer` |
| `qos.port` | `22222` | `QosConstants.DEFAULT_PORT` |
| `qos.accept.foreign.ip` | `false` | `parseBoolean(url.getParameter(..., "false"))` |
| `qos.accept.foreign.ip.whitelist` | 空 | 支持单 IP 与 CIDR |
| `qos.anonymous.access.permission.level` | 3.2.6 源码 `PUBLIC`；3.3 手册写 `NONE` | 见下 |
| `qos.check` | `false` | 启动失败是否让应用失败 |

**版本差异**：3.2.6 的 `QosProtocolWrapper` 传 `PermissionLevel.PUBLIC.name()`，`QosConfiguration` 字段默认也是 `PUBLIC`；3.3 配置手册对 `qos-anonymous-access-permission-level` 的描述是「default is NONE, which means no access to any command」。默认安全姿态在演进（匿名从「可执行 PUBLIC 命令」收紧到「一律拒绝」），**方案按 NONE 规划，升级前用目标版本源码确认；运行期判定的代码默认值以 `QosProtocolWrapper` 为准**（它 `url.getParameter(..., PermissionLevel.PUBLIC.name())` 把默认值注入了 `QosConfiguration`，配置手册只是描述性文档）。

```bash
telnet 127.0.0.1 22222        # 最常用
nc 127.0.0.1 22222            # 无 telnet 时
curl -s "http://127.0.0.1:22222/ls"   # HTTP 方式
```

**边界**：QoS 端口不是业务端口，K8s Service/Ingress 都不要暴露；同一 JVM 多应用时 QoS 是 FrameworkModel 级单例，多应用用 `application_all` 等参数指定。

### 5.2 常用命令表

| 命令 | 作用 | 权限 | 典型用法 |
| --- | --- | --- | --- |
| `ls` | 列出提供者/消费者服务 | PROTECTED | 确认是否暴露成功 |
| `ps` | 端口与连接 | PROTECTED | 连接数异常、端口未监听 |
| `pwd` / `cd` | 当前默认服务/切换 | PROTECTED | 配合 `invoke`/`count` |
| `count` | 单方法计数 | PROTECTED | 看 total/failed/active/avg/max |
| `invoke` | 在线调用 | PROTECTED | 验证逻辑/连通性 |
| `select` | 选重载方法索引 | PROTECTED | 同名重载 |
| `online`/`offline` | 恢复/摘除注册 | PROTECTED | 摘流 |
| `onlineApp`/`offlineApp`、`onlineInterface`/`offlineInterface` | 按应用/接口粒度恢复/摘除 | PROTECTED | 灰度上下线 |
| `help`/`version`/`publishMetadata` | 帮助/版本/重报元数据 | PROTECTED | `help offline` |
| `getConfig` | 打印运行期配置 | **PRIVATE** | 查最终生效值 |
| `getAddress` | 查可用地址 | **PRIVATE** | 消费端地址列表 |
| `metrics`/`metrics_default` | 输出指标（Prometheus 文本） | PROTECTED | 不接 Prometheus 也能看 |
| `switchLogLevel`/`loggerInfo` | 动态改级别/列 logger | PROTECTED | 临时 DEBUG |
| `serializeCheckStatus`/`getRouterSnapshot` | 序列化检查状态/路由快照 | PROTECTED | 安全与路由排查 |
| `startup`/`ready`/`live` | 探针语义 | **PUBLIC** | K8s 探针 |
| `gracefulShutdown` | 优雅停机 | **PRIVATE** | 下线 |
| `shutdown` | 关闭应用 | PROTECTED | 慎用 |
| `quit` | 退出 QoS 会话 | **PUBLIC** | `quit` |

**权限默认值**：`@Cmd.requiredPermissionLevel()` 的默认是 `PROTECTED`，只有显式标注才变化——`PUBLIC` 仅 `live`/`startup`/`ready`/`quit`，`PRIVATE` 仅 `getConfig`/`getAddress`/`gracefulShutdown`；其余（含 `help`、`shutdown`、`version`、`switchLogger`、`publishMetadata`、`serializeCheckStatus`、`getRouterSnapshot`、`offlineApp` 等）都是默认的 `PROTECTED`。三档关系是 `PUBLIC(1) < PROTECTED(2) < PRIVATE(3)`，`NONE` 表示匿名一律拒绝；默认 `PROTECTED` 即「本机可用、匿名远程不可用」。

### 5.3 逐条命令：输出怎么读

```text
dubbo> ls
As Provider side:
+--------------------------------------+------------------+
|         Provider Service Name        |       PUB        |
+--------------------------------------+------------------+
| com.example.OrderService:1.0.0       | zookeeper://...  |
+--------------------------------------+------------------+
As Consumer side:
+--------------------------------------+------------------+
|         Consumer Service Name        |       NUM        |
+--------------------------------------+------------------+
| com.example.UserService:1.0.0        |        3         |
+--------------------------------------+------------------+
```

`PUB` 是注册状态（`ServiceCheckUtils#getRegisterStatus`），空/异常说明没注册成功；`NUM` 是消费端地址数，`0` 就是 `No provider available` 的第一现场。`ls` 列的是**服务**不是方法。

```text
dubbo> ps
20880
dubbo> ps -l
dubbo://10.0.1.11:20880
dubbo> ps -l 20880
10.0.2.7:51234 -> 10.0.1.11:20880
```

不带参数只列端口；`-l` 带协议地址；`-l <port>` 列该端口入站连接（远端→本地）。连接暴涨先看是否同一远端多条（泄漏），再看 `connections` 是否配大。

```text
dubbo> cd com.example.OrderService
dubbo> pwd
Current default service: com.example.OrderService
dubbo> count com.example.OrderService findById 3
method     total  failed  active  average  max
findById   120    0       1       3.2      18
```

`count` 走 `RpcStatus` 进程内统计，不是 Metrics 的持久化数据；`average/max` 单位毫秒；`times=3` 表示每秒采样一次共 3 次。重启即清零。

```text
dubbo> invoke com.example.OrderService.findById(1)
{"id":1,"status":"PAID"}
dubbo> cd com.example.OrderService
dubbo> invoke findById(2)
{"id":2,"status":"NEW"}
```

参数按 JSON 解析（`JsonUtils.toJavaList`），返回按 JSON 序列化。**这是生产高风险命令**：会真实执行业务逻辑，只用于只读/幂等方法或测试环境。重载先用 `select 0` 选签名。

```text
dubbo> offline com.example.OrderService
OK
dubbo> online com.example.OrderService
OK
```

机制（`BaseOffline#offline`）：按正则匹配 `ProviderModel`，对每个已注册的 `RegisterStatedURL` 调 `registry.unregister(providerUrl)` 并置 `registered=false`；`online` 反向注册。

**边界**：① `offline` **只反注册，不断连、不拒绝在途请求**，消费者要等推送后才停流量；② 无参数时 pattern 是 `.*`（摘全部），必须带服务名；③ `ls` 仍能看到服务，别用它判断是否已摘流；④ 正确顺序是 `offline` → 等流量归零 → `gracefulShutdown` → 停进程。

```text
dubbo> help offline
COMMAND NAME  offline
EXAMPLE       offline
              offline com.example.OrderService
dubbo> getConfig ApplicationConfig
dubbo> getAddress com.example.OrderService
dubbo> metrics
# HELP dubbo_provider_requests_total Total Requests
# TYPE dubbo_provider_requests_total counter
dubbo_provider_requests_total{application_name="order-provider",method="findById",} 120.0
dubbo> startup
OK
```

`getConfig` 打印运行期**合并后**的配置，是查「配置中心覆盖了什么」的利器；`getAddress` 直接回答「我看到了几个实例」；两者 PRIVATE。`metrics` 输出 Prometheus 文本（`PrometheusMetricsReporterCmd`），适合临时抓一把；`startup/ready/live` 是 PUBLIC 探针语义，能避免「端口通了但没注册好」被误判为就绪。

### 5.4 QoS 的安全边界

端口暴露是最直接的风险——22222 被安全组放出等于把摘流量、在线调用、改日志交给任何人，只绑 localhost 且 K8s 不建 Service；老版本可能允许匿名执行 PUBLIC 命令，显式配 `permission-level=NONE`；`invoke` 会真实执行写操作，只留给只读/测试环境；QoS 无强认证，靠跳板机 + IP 白名单 + 网络隔离；`getConfig` 可能打印连接串/token，仅 PRIVATE 并审计调用。

**一句话**：QoS 是「本机运维工具」，不是「远程管理 API」。

---

## 6. Dubbo Admin：治理面与控制面

### 6.1 Admin 提供什么

**结论**：Admin 是独立部署的治理控制台（Spring Boot 应用），不参与调用，只读注册/元数据中心、写配置中心。能力分五块：服务列表/详情（读注册中心，看提供者、消费者、方法与 QPS/RT 概览）、实例详情（注册中心 + 元数据，看 URL 参数/版本/协议）、配置管理（写配置中心，改超时/重试/线程数）、路由与流量治理（条件/标签路由、灰度、权重）、诊断工具（元数据 + 注册中心，服务测试与地址/配置查询）。

**边界**：Admin 的「诊断」不等于 QoS——QoS 是进程内、实时、可改变状态；Admin 是跨进程、读多写少、改持久化规则。Admin 看不到当前线程池 active/连接列表，QoS 看不到全量路由规则。

### 6.2 三中心一控制台

```mermaid
flowchart LR
    subgraph DATA["数据面"]
        P1["Provider"]
        P2["Provider"]
        C1["Consumer"]
    end
    subgraph CTRL["控制面"]
        ADMIN["Dubbo Admin"]
        CFG["配置中心"]
        REG["注册中心"]
        META["元数据中心"]
    end
    P1 -->|"注册/心跳"| REG
    P2 -->|"注册/心跳"| REG
    C1 -->|"订阅"| REG
    P1 -->|"元数据"| META
    ADMIN -->|"读服务/实例"| REG
    ADMIN -->|"读元数据"| META
    ADMIN -->|"写规则"| CFG
    CFG -->|"推送覆盖"| P1
    CFG -->|"推送覆盖"| C1
```

Admin 不直连业务进程（除少数诊断），规则生效依赖「配置中心推送 → 客户端合并 URL → 行为改变」。所以「Admin 改了没生效」通常是推送没到/没订阅，而不是 Admin 的 bug。

### 6.3 生产建议

部署上与业务隔离、独立命名空间；权限上值班只读、发布系统可写，并开启 Admin 自身登录/角色（版本差异大，以文档为准）；路由/权重变更走审批 + 灰度并记录变更人；观测上记住 Admin 的 QPS/RT 依赖外部数据源、不是自带 APM；需要实时进程内状态用 QoS，不要给 Admin 开高危命令通道。

---

## 7. 故障排查 SOP：现象 → 定位 → 处置

### 7.1 先定段位，再翻日志

异常类型已编码「故障在哪一层」，按段位查比一上来翻 Netty 日志快一个数量级。

| 现象/异常 | 段位 | 首查 |
| --- | --- | --- |
| `No provider available` / `NO_INVOKER` | Cluster（选址前） | 注册中心、group/version、路由 |
| `Not found exported service` | 提供端寻址 | version/group/path |
| `TIMEOUT_EXCEPTION` | Exchange/future | 线程池、下游耗时、timeout |
| `NETWORK_EXCEPTION` / `Connection refused` | Transport | 端口、连接数、防火墙 |
| `SERIALIZATION_EXCEPTION` / `ClassNotFoundException` | Codec | 白名单、jar 版本 |
| `Thread pool is EXHAUSTED` | 提供端线程池 | 线程数、慢方法、队列 |
| `Too many connections` | 连接管理 | 消费者数、connections |

### 7.2 No provider available

**现象**：消费端 `RpcException: No provider available...`，提供者进程却活着。

**定位顺序**：① 提供者 QoS `ls` 的 `PUB` 是否注册成功、`ps` 是否监听；② 注册中心里 key 是否存在、地址是否为空，应用级发现还要看 `MetadataService`；③ 消费端 `ls` 的 `NUM`、`getAddress`；④ 坐标（`group/interface:version`、protocol）是否完全一致；⑤ 路由是否把实例全过滤（`isForce` 时直接抛）；⑥ `register-mode` 与订阅方式是否匹配。

处置：没注册上就查注册异常、连通性、鉴权与命名空间；坐标不匹配就统一 group/version 并用 `getConfig` 对齐；路由过滤空就临时禁用路由验证再修规则；注册中心推空时客户端保留最后地址（AP），先恢复注册中心再滚动重启消费端；元数据缺失查元数据配置与 `MetadataService` 端口。

**边界**：消费端有本地地址缓存，注册中心挂了不立刻报错，但重启后拿不到地址——「重启后全挂」往往暴露的是早就存在的注册问题。

### 7.3 启动连不上注册中心

| 检查项 | 方法 |
| --- | --- |
| 网络 | `nc -vz <host> <port>`、Nacos 健康接口 |
| 地址/协议 | `dubbo.registry.address` 的 scheme |
| 鉴权 | Nacos 账号密码、ZK ACL、命名空间 |
| 超时 | `dubbo.registry.timeout` |
| 启动阻塞 | `registry.check` / `config-center.check` |

**处置**：先临时 `check=false` 让应用起来（仅排障），再修网络/鉴权；生产不要长期关 check。**边界**：配置中心连不上会导致「参数全是默认值」而不是启动失败，看日志里的 config-center 关键字。

### 7.4 调用超时：先分清「谁慢」

```mermaid
flowchart TD
    A["调用超时"] --> B{"提供端有请求日志吗"}
    B -->|"没有"| C["网络/连接/发送阻塞"]
    B -->|"有且接近超时"| D["业务慢：DB/下游/锁"]
    B -->|"有但很快返回"| E["响应回不来：序列化/网络/消费端线程"]
    D --> F["线程池 active/queue + 慢方法栈"]
    C --> G["ps 连接 + NETWORK 指标"]
    E --> H["codec 失败指标 + 响应体大小"]
```

**定位**：`rt.p99` + `timeout.total` 定范围 → 慢 trace 看 span 分解 → `count` 看单方法 max → 线程池指标看排队。**处置**：业务慢就优化/加缓存，排队就扩线程/扩实例/限流，网络慢查连接与带宽。**不要第一反应调大 timeout**——那只是推迟失败，还会占住线程更久。

### 7.5 线程池打满/拒绝

**现象**：日志 `Thread pool is EXHAUSTED!`，客户端 `RejectedExecutionException`/`SERVER_THREADPOOL_EXHAUSTED`。

**机制**：默认 `fixed` 是 `core=max=200`，`queues=0` 时队列为 **`SynchronousQueue`**（`FixedThreadPool` 第 54~55 行），**没有缓冲**：第 201 个并发立即触发 `AbortPolicyWithReport#rejectedExecution`——拼 message → `logger.warn(COMMON_THREAD_POOL_EXHAUSTED)` → `dump.enable` 默认 true 时 `dumpJStack()` 写 `~/Dubbo_JStack.log.<yyyy-MM-dd_HH:mm:ss>`（每 10 分钟最多一次）→ 派发 `ThreadPoolExhaustedEvent`（Metrics 拒绝计数来源）→ 抛 `RejectedExecutionException`。

```bash
ls -lt ~/Dubbo_JStack.log.* | head
grep -A30 "pool-.*-thread" ~/Dubbo_JStack.log.2026-12-01_10:00:00 | head -80
telnet 127.0.0.1 22222   # 再用 count 看 active
```

| 根因 | 处置 |
| --- | --- |
| 慢方法占线程 | 优化下游、加超时、隔离线程池 |
| 流量突增 | 限流（`executes`/`actives`）、扩容 |
| 线程数配小 | 按 8.1 重算，但先确认不是慢 |
| 队列为 0 无缓冲 | 评估后设 `queues`（会掩盖问题，慎用） |

**边界**：调大 `threads` 只是用更多线程换更多排队；下游是瓶颈时，故障会从「拒绝」变成「全体超时」。

### 7.6 连接数异常

QoS `ps -l <port>` 数连接并按远端 IP 聚合；看消费端实例数 × `connections`。

| 根因 | 说明 | 处置 |
| --- | --- | --- |
| `connections` 配大 | 每消费者每提供者建 N 条 | 回默认共享连接 |
| 实例多 | 连接 = 实例 × 连接数 | 共享连接、合并部署 |
| 泄漏 | 异常路径没关连接 | 升级修复版本 |
| 频繁重连 | 心跳/网络抖动 | 查 heartbeat（默认 60s）、丢包 |

**边界**：`connections=0` 表示**共享连接**（`DEFAULT_SHARE_CONNECTIONS="1"`），不是「0 条连接」。

### 7.7 序列化失败

jar 版本不一致是最常见根因——对比 API jar 版本与方法签名，统一 API jar 并加契约测试；类不在白名单时用 `serializeCheckStatus` 确认，按策略加白名单而不是直接关检查；**Hessian2 走自己的 `JavaDeserializer`，按字段名匹配、不校验 `serialVersionUID`**，加字段兼容、删字段跳过、改名/改类型不兼容，正确做法是「新增字段 + 双写/默认值迁移」，而不是加 UID（`InvalidClassException` 是 JDK 原生序列化的语义，Hessian2 下不适用）；泛型擦除导致反序列化成 `Map` 要改成明确类型；Protobuf 不匹配就重新生成 stub。

**边界**：`NoSuchMethodException` 常被误判为序列化，实际是**接口版本不一致**（调了提供端不存在的方法），先比对 API jar。

### 7.8 注册中心推空

**现象**：地址列表突然变 0，大量 `No provider`，提供者正常。

**定位**：`notify.num.last` 骤降、`directory.num.valid` 归零；注册中心侧看节点是否误删/会话过期；提供者 `ls` 的 `PUB`。

**处置**：先分清是注册中心故障还是提供者集体掉线；靠 Directory 缓存保留最后地址；恢复注册中心后**滚动重启消费端**重建订阅；复盘会话超时、网络分区、集群健康。**边界**：推空比推错更危险——推错还有地址，推空会让所有消费端同时认为「没有提供者」。

### 7.9 负载不均 / 频繁重连

| 现象 | 根因 | 处置 |
| --- | --- | --- |
| 一台 QPS 远高 | 长连接 + 随机 LB 样本偏差 | `roundrobin`/`leastactive`、调连接与权重 |
| 频繁重连 | 心跳超时、GC 停顿、抖动 | 调 heartbeat、治 GC、查网络 |
| 新实例无流量 | 推送未到/缓存未更新 | `getAddress` 验证，等推送或重启消费端 |
| 灰度无流量 | tag 路由不匹配 | 修 tag/规则 |

**边界**：长连接 RPC 的负载不均是常态——连接建立后流量固定在连接上，只有重连才重分配。

---

## 8. 性能调优：从线程池到压测基线

### 8.1 线程池大小估算

提供端线程池是**业务执行池**（IO 线程只做编解码，`dispatcher` 默认 `all`，见 [协议与线程模型](protocol-transport-and-thread-model.md)）。

| 业务类型 | 公式 | 示例 |
| --- | --- | --- |
| CPU 密集 | `N ≈ CPU + 1` | 8 核 → 9~12 |
| IO 密集 | `N = CPU × 目标利用率 × (1 + 等待/计算)` | 8 核、80%、50ms 等待/5ms 计算 → ≈70 |
| 混合 | 按等待占比加权，分池隔离 | 快慢接口分开 |

```yaml
dubbo:
  protocol:
    threads: 100
    threadpool: fixed     # fixed / cached / limited / eager
    queues: 0             # 0 = SynchronousQueue，立即拒绝
    iothreads: 8          # 默认 min(CPU+1, 32)
```

**边界**：`queues=0` 快速失败不积压，但突发直接拒绝；有队列减少拒绝但 P99 更差。`cached` 会大量建线程，只适合突发短任务；`eager` 先建线程再入队，延迟优先但线程顶到 max；IO 线程调大只会增加上下文切换。

### 8.2 连接数、协议与序列化

| 维度 | 默认 | 建议 | 代价 |
| --- | --- | --- | --- |
| `connections` | 0（共享） | 高吞吐单服务可 2~4 | fd/内存涨 |
| 协议 | `dubbo`（TCP） | 跨语言/流式用 `tri` | 头部开销略大 |
| 序列化 | `hessian2` | Java 内 hessian2/fastjson2；跨语言 Protobuf | 安全配置成本 |
| payload | 8MB | 按业务调小 | 太小会异常 |
| heartbeat | 60s | 网络差调大，快发现调小 | 误判/发现慢 |

**边界**：序列化选型不只是性能，兼容性与安全更重要；JDK 序列化不要用于生产。详见 [序列化与编解码](serialization-and-codec.md)。

### 8.3 超时与重试：别把失败放大

| 配置 | 默认 | 建议 |
| --- | --- | --- |
| `timeout` | 1000ms | P99 × 1.5~2；长任务方法级单独设 |
| `retries` | 2 | 只对幂等读接口重试，写接口 0 |
| `cluster` | `failover` | 写接口 `failfast` |
| `actives` | 0 | 限单消费端并发 |
| `executes` | 0 | 限提供端并发，超了拒绝 |

`FailoverClusterInvoker#doInvoke` 循环 `retries+1` 次，**业务异常不重试**，每次重试前重新 `list`。所以「重试 2 次」最坏让下游承受 3 倍流量——超时雪崩的经典放大器。方法级 `timeout` 依赖 `methods` 列表包含该方法，否则静默忽略。

### 8.4 注册中心推送与元数据

3.x **默认是双注册**：`CommonConstants.DEFAULT_REGISTER_MODE = "all"`（接口级 + 应用级都注册，仅 `service-discovery` 注册协议分支缺省为 `instance`，见 `ConfigValidationUtils#genCompatibleRegistries`）；`register-mode=instance` 是**迁移完成后的收敛目标**，不是开箱默认。切到 `instance` 后地址量从「接口 × 实例」降到「应用 × 实例」，但要求元数据链路完整，否则会出现「有实例但不知道暴露了什么方法」；避免频繁上下线，每次发布都会触发全量推送；通知线程不要阻塞，业务慢不影响推送但会延迟生效。**边界**：元数据丢了就是「有实例但调用 404」，所以收敛前先保证元数据中心可用。

### 8.5 JVM、GC 与日志

堆按压测定、别照搬，大堆停顿长而 RPC 对 P99 敏感；GC 选 G1/ZGC，停顿会直接变成调用超时；GC 日志必开，是「周期性超时」的第一证据；日志级别生产用 INFO，DEBUG 的字符串拼接与 IO 会拖慢热点；accesslog 默认关（见 4.2）；`~/Dubbo_JStack.log.*` 配清理策略，线程池打满时会持续产生。

**边界**：RT 指标含「业务 + 等待」，GC 停顿会落在 `rt.max` 但不单独标记；「周期性 max 尖刺 + 平均正常」优先查 GC。

### 8.6 压测方法与基线

| 步骤 | 做法 | 产出 |
| --- | --- | --- |
| 基线 | 固定线程/连接/数据，压 10 分钟 | QPS、P50/P99、错误率 |
| 拐点 | 逐步加并发 | 吞吐拐点、开始拒绝的并发 |
| 长稳 | 拐点 70% 跑 1~2 小时 | 内存/连接/GC 泄漏 |
| 故障 | 杀实例、断网、下游慢 | 重试放大倍数、恢复时间 |
| 校验 | 对比压测期 Metrics/Tracing | 指标是否失真、采样是否够 |

**边界**：压测机自身可能先成瓶颈（端口耗尽、CPU 满）；重试放大按 `1 + failureRate × retries` 估——`retries=2` 时挂 1/3 实例约为 **1.67 倍**（1 + 1/3×2），1.5 倍对应的是挂 1/4；要区分冷启动（JIT 未预热）与稳态。

---

## 9. 3.3 的可观测性增强与边界

### 9.1 3.3 补了什么

| 能力 | 3.3 状态 | 来源 |
| --- | --- | --- |
| 指标模块拆分 | `dubbo-metrics-api/default/prometheus/otlp/netty/registry/metadata/config-center/event` | GitHub 3.3 `dubbo-metrics` 目录（已核对） |
| OTLP 指标 | `dubbo-metrics-otlp` | 同上 |
| Netty 指标 | `dubbo-metrics-netty` | 同上 |
| Tracing | `dubbo-metrics/dubbo-tracing` | 同上 |
| Affinity Router | 3.3.6 引入 | [3.3.6 发布说明](https://github.com/apache/dubbo/releases/tag/dubbo-3.3.6) |
| JDK 25 | 3.3.7 支持 | [3.3.7 发布说明](https://github.com/apache/dubbo/releases/tag/3.3.7) |

**Affinity 指标**：Affinity 是路由层能力，效果可从**每个提供者的 QPS/RT 分布**间接观察（同机房命中时 RT 更低、跨机房流量下降）；**3.3.6 是否内置专用 Affinity 命中率指标，本文未在 3.2.6 源码核验到**（3.2.6 无 Affinity Router）。不要编造 `dubbo.affinity.*`，正确说法是「通过路由结果 + 分实例 QPS/RT 观察，专用指标以目标版本文档为准」。

### 9.2 GraalVM native 下的可观测性

Metrics 基本可用（确认端点被打进镜像）；Tracing 的 Observation 可用但 `-javaagent` 不可用，要走 SDK/bridge；Javassist/CGLIB 不可用，动态代理得用 JDK 代理或 AOT 生成；QoS 的 Netty 控制台可用，但要确认端口与反射元数据；Hessian2 的反射需要 reflect-config，跨语言优先 Protobuf。

**边界**：native 的「观测缺失」通常是构建期元数据没配全，不是框架不支持；先看 native 构建日志的 reflection 警告。未在本文环境实测，属方向性结论。

### 9.3 观测层自身的边界

- **指标基数**：`interface × method × version` → Prometheus 内存/查询爆炸，关方法级或先用聚合。
- **采样漏报**：入口头采样决定命运，偶发错误查不到，用尾采样或临时提采样。
- **accesslog 磁盘**：参数全落盘 + 5000 缓冲，磁盘打满 → 业务写失败，必须配轮转、配额、脱敏。
- **QoS 暴露**：22222 无强认证，能摘流量、在线调用、改日志，只绑本机并设 NONE。
- **Admin 权限**：能写配置中心，误改路由/权重，用审批与只读账号。
- **观测反噬**：同步刷盘、上报阻塞会把观测故障放大成业务故障，原则是异步、有界、可关。

---

## 10. 高频追问集

**Q1：怎么定位一次慢调用？**
Metrics 的 `rt.p99`/`timeout.total` 定范围 → traceId 查 Tracing，看 CLIENT/SERVER 耗时差（网络/排队 vs 服务端）→ 服务端下钻 DB/缓存/锁子 span → accesslog/业务日志确认参数与异常。关键是区分「业务慢、排队慢、网络慢」，别一上来调 timeout。

**Q2：线程池打满怎么看？**
`active.size` 贴 `max.size`、`queue.size` 涨（若有队列）、`reject.thread.count` 增长；日志 `Thread pool is EXHAUSTED!`；框架自动 dump 栈到 `~/Dubbo_JStack.log.<时间>`（10 分钟一次）。拿到栈按线程名聚合，找占线程最多的方法。默认 200 线程 + `SynchronousQueue`，第 201 个并发直接拒绝。

**Q3：QoS 能做什么？**
查（`ls/ps/count/getConfig/getAddress/metrics`）、改（`switchLogLevel`、`offline/online`）、调用（`invoke`）、探针（`startup/ready/live`）、停机（`gracefulShutdown`）。默认 22222、仅本机，匿名权限在版本间收紧。它不是远程管理 API。

**Q4：traceId 怎么透传？**
消费端 CLIENT span 用 Micrometer `Propagator` 把 W3C `traceparent/tracestate` inject 到 `RpcContext` attachment（随 `Invocation` 序列化）；提供端 `ObservationReceiverFilter` extract 后作为 SERVER span 父。`dubbo.tracing.propagation.type` 两端一致。

**Q5：Dubbo 有哪些核心指标？**
四类：请求（`requests.total/succeed/failed/timeout/limit/network.failed/codec.failed`）、延迟（`rt.p50/p90/p95/p99/avg/max`）、资源（`thread.pool.active/queue/reject`）、注册中心（`notify/directory.num.valid/register.failed`），再加 `consumer.invoker.no.available.count` 与 `application.info.total`。源码在 `MetricsKey`。

**Q6：3.x Metrics 与 2.7 Monitor 的本质区别？**
2.7 是外部 `MonitorService` 分钟级聚合，分辨率低、要额外部署；3.x 是进程内事件总线 + Micrometer，实时、可对接 Prometheus/OTLP，还能采线程池/注册中心。代价是指标基数与采集开销要自己控。

**Q7：开了 tracing 为什么没数据？**
`enabled` 是否为 true（默认 false）、采样率是否过低、exporter endpoint/端口是否对（4317 vs 4318）、propagation 是否一致、异步/流式是否断链、是否被 agent 与内置双埋点覆盖。

**Q8：accesslog 能长期开吗？**
不建议：打印参数（合规风险）、缓冲满在业务线程刷盘（RT 风险）、文件增长快（磁盘风险）。排障窗口开、按服务开、配轮转与配额；路径别让动态配置改。

**Q9：线程池该设多大？**
CPU 密集 `CPU+1`；IO 密集 `CPU × 利用率 × (1 + 等待/计算)`。先确认不是慢方法占线程；分池隔离快慢接口比统一调大更有效。

**Q10：QoS 端口能对外开放吗？**
不能。无强认证，`offline/invoke/shutdown` 足以造成事故。只绑 localhost、跳板机、IP 白名单、匿名权限 NONE，K8s 不建 Service。

---

## 11. 参考资料

**官方文档与源码**

- Dubbo 3.3 源码：<https://github.com/apache/dubbo/tree/3.3>；`dubbo-metrics` 子模块：<https://github.com/apache/dubbo/tree/3.3/dubbo-metrics>
- 配置项手册（`dubbo.metrics.*`、`dubbo.tracing.*`、`dubbo.application.qos-*`）：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/config/properties/>
- Tracing 文档（Micrometer Observation + Bridge）：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/observability/tracing/>
- Metrics 文档：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/observability/metrics/>
- QoS 文档：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/service/qos/>
- Dubbo Admin：<https://github.com/apache/dubbo-admin>
- [3.3.6 发布说明](https://github.com/apache/dubbo/releases/tag/dubbo-3.3.6)、[3.3.7 发布说明](https://github.com/apache/dubbo/releases/tag/3.3.7)（两个 tag 命名确实不一致：3.3.6 带 `dubbo-` 前缀，3.3.7 不带）
- tracing 示例（OTLP）：<https://github.com/apache/dubbo-samples/tree/master/4-governance/dubbo-samples-tracing>

**本文源码锚点**（除注明外按本地 3.2.6 逐行核对）：`metrics.model.key.MetricsKey`（全部指标名）、`common.constants.MetricsConstants`（20888、`/metrics`、push 30s）、`config.MetricsConfig`/`TracingConfig`、`metrics.filter.MetricsFilter#invoke`（事件发布与 try/catch 隔离）、`metrics.collector.DefaultMetricsCollector#collect`、`metrics.observation.ObservationReceiverFilter`（SERVER span，order=-1）、`rpc.filter.AccessLogFilter#invoke/#writeLogSetToFile`（5000 缓冲、5s 刷盘、日期 rename、fixed.path 告警）、`rpc.support.AccessLogData#getLogMessage`、`qos.protocol.QosProtocolWrapper#startQosServer`（默认开启、22222、仅本机）、`qos.api.QosConfiguration`/`PermissionLevel`、`qos.command.impl.*`、`common.threadpool.support.fixed.FixedThreadPool`（core=max=200、`queues=0 → SynchronousQueue`）、`AbortPolicyWithReport#rejectedExecution`（日志、dump、事件、抛异常）、`remoting.Constants#DEFAULT_IO_THREADS`（`min(CPU+1, 32)`）、`rpc.protocol.dubbo.DubboProtocol#getClients`（共享连接、`DEFAULT_SHARE_CONNECTIONS="1"`）。

**未核验/需按版本确认**：3.3 是否新增 Affinity 专用指标；3.3 手册与 3.2.6 源码在 `qos-anonymous-access-permission-level` 默认值上的差异；native image 的具体可观测能力；Admin 各版本功能差异。

**兄弟专题**：[架构分层与核心对象](architecture-and-core-model.md)、[服务暴露与引用](service-export-and-reference.md)、[协议、传输与线程模型](protocol-transport-and-thread-model.md)、[序列化与编解码](serialization-and-codec.md)、[注册中心与服务发现](registry-and-service-discovery.md)、[集群、路由与负载均衡](cluster-routing-and-load-balancing.md)、[治理与可靠性](governance-and-reliability.md)；通用理论：[分布式追踪](../../../distributed-systems/distributed-tracing.md)。

---

## 附：一页速记

1. 四入口：Metrics 看趋势、Tracing 看单次、AccessLog 看谁调了什么、QoS 是进程内控制台；都是旁路，但 accesslog 能写满磁盘、QoS 能摘流量。
2. 3.2 起内置 `dubbo.metrics.*`/`dubbo.tracing.*`；2.7 靠 Monitor 服务 + 自写 Filter + agent。
3. 指标名看 `MetricsKey`：`dubbo.%s.requests.total`、`rt.milliseconds.p99`、`thread.pool.active.size`、`registry.notify.num.last`；`%s` 是 provider/consumer。
4. Prometheus 默认 20888 `/metrics`；Micrometer 把 `.` 转 `_`、Counter 加 `_total`，名字以实际输出为准。
5. Tracing = Micrometer Observation + OTel/Brave bridge；`enabled` 默认 false、采样 0.1、传播 W3C。
6. traceId 走 `RpcContext` attachment；提供端 `ObservationReceiverFilter`（order=-1）extract 建 SERVER span。
7. 断链三处：业务线程池、CompletableFuture 换池、Triple 流式；agent 与内置不要双开。
8. accesslog 只在提供端，logger `dubbo.accesslog.<service>`，5000 条/5s 刷盘，跨天 rename；参数会落盘，路径可写是漏洞。
9. QoS 默认开、22222、仅本机；`ls` 看注册、`ps -l` 看连接、`count` 看单方法、`getAddress` 看地址、`offline` 只反注册不断连。
10. `switchLogLevel` 动态改级别；`startup/ready/live` 给探针；`invoke/offline/shutdown` 高危。
11. 排障按异常定段位：`NO_INVOKER`→注册/路由，`TIMEOUT`→线程池/下游，`NETWORK`→连接，`SERIALIZATION`→jar/白名单，`Not found exported`→version/group/path。
12. 线程池默认 fixed 200 + SynchronousQueue，打满即拒绝；warn + dump `~/Dubbo_JStack.log.<时间>`（10 分钟一次）+ 派发事件。
13. 线程数：CPU 密集 `CPU+1`；IO 密集 `CPU×利用率×(1+等待/计算)`；`queues=0` 快速失败，有队列会积压。
14. 连接默认共享（`connections=0`、`share-connections=1`），不是 0 条；超时 1s、重试 2 次，写接口 0 重试。
15. 观测自身要防反噬：异步、有界、可关；防基数、防采样漏报、防磁盘、防暴露。

> 一句话：**可观测性的价值不在「能看到」，而在「能定位到段位、能安全地改变状态」——Metrics 说哪台机器不对，Tracing 说哪一段不对，QoS 让你不重启就验证判断，而调优的前提永远是先分清「慢、排队、还是网络」。**
