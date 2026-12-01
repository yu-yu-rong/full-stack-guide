# RabbitMQ 运维排查、版本演进与选型

> 一句话概括：RabbitMQ 的运维难点不是「把消息发出去」，而是队列堆到百万、连接涨到上万、内存或磁盘告警亮起时，你能在十分钟内判断「这是流控、资源告警、消费者不 ack，还是单队列到了吞吐上限」，并清楚 4.x 已经把哪些老方案判了死刑。

预计阅读时间：大约 80 分钟

所属主题：[RabbitMQ 常见面试题总结](summary.md)

版本基线：RabbitMQ **4.4**（4.4.0 2026-10-20，官方 Release Information；GitHub release 页 10-19；4.4.1 2026-11-16）；4.3.0 2026-04-23、4.2.0 2025-10-28、4.1.0 2025-04-15、4.0.0 2024-09。特性、默认值与升级前置以官方 Release Information、4.x Highlights、升级指南与 GitHub release notes 为准；Erlang 兼容矩阵以 which-erlang 为准。量级数据均注明口径，未核实项列在 11.3。

---

## 0. 阅读路线

| 读者 | 建议章节 | 读完应该能回答 |
| --- | --- | --- |
| 初级（刚接业务） | 2.2~2.3、4.1~4.2、10 的前 5 题 | 队列堆了看哪几个数、发布为什么被阻塞、消费者为什么不动 |
| 中级（日常开发/值班） | 1、2、3、4、5.1~5.4 | 指标怎么采、命令怎么用、prefetch/连接怎么调、故障怎么处置 |
| 高级（面试/架构） | 3.1、3.4、4.5~4.8、6、7、9 | 单队列为什么是瓶颈、quorum 写放大、升级硬前置、Khepri 迁移 |
| 选型/技术负责人 | 5.5、8、11.3 | 什么场景不该用 RabbitMQ、四套 MQ 的边界、双栈成本 |

目录：1 监控体系；2 常用运维命令；3 性能调优；4 常见故障与排查路径；5 容量规划；6 升级与迁移；7 生态与新特性；8 选型；9 线上一故障复盘；10 高频追问集；11 参考资料；附 一页速记。

**先建立坐标系**：RabbitMQ 的异常基本落在三个水位上——**队列水位**（ready + unacked）、**资源水位**（内存/磁盘/FD）、**共识水位**（quorum/stream 多数派）。队列堆高会推高资源水位，资源告警会反过来阻塞发布，共识水位掉下去则队列直接不可用；这三层是症状，根因通常在客户端、下游或变更。

---

## 1. 监控体系：先能看见，才谈运维

### 1.1 指标分层

**结论**：分五层看——流量、队列、连接、资源、共识。只看队列深度，会在「消费者全掉但队列还没堆起来」时无感知；只看资源，会在「单队列堆积但集群很闲」时误判。

| 层 | 指标 | 口径 | 典型异常 |
| --- | --- | --- | --- |
| 流量 | publish / deliver / ack 速率 | 管理 API `message_stats.publish_details.rate`、`deliver_get_details.rate`、`ack_details.rate` | 发布速率骤降（被阻塞）或 ack 远低于 deliver |
| 队列 | `messages_ready` | 等待投递的消息数，**深度主指标** | 持续单调上涨 |
| 队列 | `messages_unacknowledged` | 已投递未确认，**在途** | 长期高位不降 → 消费者慢/不 ack |
| 队列 | `consumers`、`consumer_utilisation` | 消费者数、活跃比例 | consumers=0 但 ready>0；utilisation 接近 1 |
| 连接 | `connections`、`channels` | 当前连接/通道数 | 单调上涨、远超实例数 → 泄漏 |
| 连接 | `fd_used / fd_total` | 文件句柄使用/上限 | >80% 预警，接近上限拒绝新连接 |
| 资源 | `mem_used / mem_limit` | 已用内存 / 高水位 | 达到 `mem_limit` 触发内存告警 |
| 资源 | `disk_free / disk_free_limit` | 数据目录剩余 / 低水位 | 低于 limit 触发磁盘告警 |
| 资源 | `proc_used / proc_total` | Erlang 进程数/上限 | 连接/通道/队列泄漏先涨这个 |
| 资源 | `run_queue`、GC | 调度器运行队列、GC 次数/回收字节 | run_queue 长期 >0、GC 频繁 |
| 共识 | quorum 成员、Raft term/index | `quorum_status`、`rabbitmq_raft_*` | 成员掉线、term 频繁变化、commit 停滞 |
| 流 | first/last offset、consumer lag | stream 位点与消费进度 | 落后超过保留窗口、位点越界 |

**机制与边界**：`messages_ready` 是「可投递未投递」，`messages_unacknowledged` 是「已推给消费者未 ack」；两者相加是「还没做完的事」，但只有 ready 高才直接代表消费能力不足。管理插件吃内存/CPU 且只保留数小时数据，1 秒一次全量轮询会让采集进程变热、监控本身成为故障源；官方建议生产 **30 秒**采集（15~30 秒可接受），开发最低 5 秒。

### 1.2 采集方式

| 方式 | 入口 | 优点 | 代价 |
| --- | --- | --- | --- |
| 管理插件 HTTP API | `15672`：`/api/overview`、`/api/queues`、`/api/nodes/{node}/memory` | 字段全、可下钻、适合排障 | 与被监控系统同进程，开销高；只留短期数据 |
| Prometheus 插件 | `15692`：`/metrics`、`/metrics/per-object`、`/metrics/detailed` | 开销低、长期存储、Grafana 生态，**生产首选** | 每节点只暴露本节点指标，聚合在 Prometheus 侧 |
| `rabbitmq_exporter`（社区） | 抓管理 API 转 Prometheus | 无 Prometheus 插件时的替代 | 多一层进程且走管理 API，开销不低于插件 |
| 主机指标 | node_exporter、`ss`、`lsof` | CPU、磁盘 IOPS/await、TCP、FD | 只能看机器，不能回答「哪个队列」 |
| 日志 | `log_tail`、集中日志 | 告警原因、连接关闭、分区/选主 | 非结构化，需日志平台 |

**机制与边界**：Prometheus 插件每节点暴露 `rabbitmq_` 前缀指标，集群总量由 Prometheus 对各节点求和；`/metrics/per-object` 带 `queue`/`vhost` label，适合单队列排障，但基数随队列数线性增长——几千队列时抓取体积和存储明显上升，`/api/queues` 全量返回也会变慢。排障按 vhost/队列精确查询，不要每次拉全量。

**实践**：常见指标名有 `rabbitmq_queue_messages_ready`、`rabbitmq_queue_messages_unacked`、`rabbitmq_queue_messages`、`rabbitmq_queue_consumers`、`rabbitmq_connections`、`rabbitmq_channels`、`rabbitmq_process_resident_memory_bytes`、`rabbitmq_disk_space_available_bytes`、`rabbitmq_alarms_*`、`rabbitmq_erlang_processes_used`、`rabbitmq_raft_*`；指标名随版本调整，以目标版本 `/metrics` 为准。

### 1.3 告警阈值

**结论**：不要用绝对值拍脑袋，用「趋势 + 相对水位 + 业务 SLA」。队列看连续上涨/追平时间；资源看距告警线的百分比；共识看成员数和 leader 变化。

| 信号 | 建议阈值 | 为什么 |
| --- | --- | --- |
| 单队列 ready | 连续 10~15 分钟上涨，或追平时间 > SLA | 大促绝对值高正常，趋势更准 |
| consumers | `=0` 且 ready>0 持续 5 分钟 | 消费者全掉，队列再短也没人处理 |
| unacked | 持续上涨，或 `unacked/(consumers×prefetch)>0.8` | 处理慢、prefetch 过大或 ack 丢失 |
| consumer utilisation | 持续 >0.9 | 消费者已打满，再加流量只会堆队列 |
| 内存 | `mem_used/mem_limit>0.8` 预警，1.0 告警 | 留处置时间，别等发布被阻塞 |
| 磁盘 | `<2×disk_free_limit` 预警，低于 limit 告警 | 默认 50MB 太低，先抬高再按倍数看 |
| FD | `fd_used/fd_total>0.8` | 接近上限时新连接被拒，表现为「连不上」 |
| Erlang 进程 | `proc_used/proc_total>0.8` | 连接/通道/队列泄漏的第一信号 |
| quorum | 成员数 < 复制因子、leader 变更突增、commit 停滞 | 共识异常会让队列直接不可用 |
| stream | consumer lag 接近保留窗口一半 | 再落后会被 retention 删掉，位点越界 |
| 不可路由 | `unroutable_dropped_total` 增长 | 没绑定/没开 mandatory，消息被静默丢弃 |

**边界**：阈值是起点不是标准，同样 10 万深度对 1KB 通知队列和 10MB 文件队列含义不同；告警必须带 `queue`/`vhost` label。内存/磁盘告警还是集群范围的：一个节点超限所有节点阻塞发布。

### 1.4 指标回答不了什么

指标不能回答「消息内容对不对」（看应用日志/DLX/trace）、「哪个消费者卡住」（unacked 是队列级聚合，要下钻 channel/consumer）、「是不是网络分区」（看 `cluster_status`/日志/`check_if_node_is_quorum_critical`），也不能替代压测：监控告诉你「现在多快」，压测告诉你「上限在哪」。

---

## 2. 常用运维命令

| 工具 | 用途 | 常用子命令 |
| --- | --- | --- |
| `rabbitmqctl` | 集群/队列/连接/策略管理 | `list_queues`、`list_connections`、`list_channels`、`list_consumers`、`queue_info`、`list_policies`、`eval` |
| `rabbitmq-diagnostics` | 只读诊断 | `status`、`check_running`、`check_local_alarms`、`check_port_connectivity`、`memory_breakdown`、`observer`、`top`、`log_tail`、`runtime_thread_stats` |
| `rabbitmq-plugins` | 插件管理 | `list -e`、`enable rabbitmq_prometheus` |
| `rabbitmq-queues` | quorum 运维 | `quorum_status`、`rebalance all`、`add_member`、`shrink` |
| `rabbitmq-upgrade` | 升级辅助 | `drain`、`revive`、`await_online_quorum_plus_one` |
| `rabbitmq-streams` | stream 运维 | `add_super_stream`、`add_replica`、`delete_replica` |
| `rabbitmqadmin` v2 | HTTP API 风格 CLI | `definitions export/import`、队列/绑定/策略操作 |

部分命令在 4.x 有重命名/弃用（`node_health_check` 已变 no-op，用 `status` + `check_local_alarms` 等替代）；脚本写死前先 `--help` 对版本。

### 2.1 队列排查：先找「哪个队列堆了」

```bash
rabbitmqctl list_queues name type messages_ready messages_unacknowledged \
  messages consumers memory state --formatter pretty_table
rabbitmqctl queue_info order.fulfill
rabbitmqctl list_consumers queue_name channel_pid ack_required prefetch_count activity
```

| 输出信号 | 含义 | 下一步 |
| --- | --- | --- |
| ready 大、consumers 正常 | 消费能力不足 | 看消费速率/单条耗时，扩消费者或拆队列 |
| ready 大、consumers=0 | 没消费者 | 看应用掉线、绑定/vhost、队列是否被误删 |
| unacked 大、consumers 正常 | 拿了不 ack | 看 `list_channels` 的 prefetch、线程栈、下游耗时 |
| `state=down/stopped` | 队列/节点异常 | 看节点状态、quorum 成员、资源告警 |
| 单队列 memory 高 | 元数据/消息体占内存 | 看消息大小、长度限制、是否 classic |

**机制**：`messages` = ready + unacked；`memory` 是队列进程及存储的估算。classic 会在内存保留最多约 2048 条消息（取决于消费速率）和每消息至少约 32 字节元数据；quorum 不常驻消息体，但保留 Raft 索引与未确认元数据。

**边界**：队列上万时 `list_queues` 明显变慢且压管理库；加 `--vhost` 或按名字过滤。`queue_info` 对 quorum 展示成员/leader，对 classic 没有「副本」概念。

### 2.2 连接与通道：谁打满了、谁在漏

```bash
rabbitmqctl list_connections name user peer_host state channels send_pend recv_oct
rabbitmqctl list_channels connection number user consumer_count \
  messages_unacknowledged prefetch_count state
```

| 现象 | 可能原因 | 处置 |
| --- | --- | --- |
| connections/channels 单调涨 | 每请求新建、未关闭 | 连接池、`finally` 关闭、加告警 |
| 单连接 channels 上千 | 通道泄漏/每线程一个不回收 | 限制 `channel_max`、复用、监控通道数 |
| `state=flow` | 瞬态流控：队列/通道处理不过来 | 看队列进程、消费者、prefetch；通常自愈 |
| `state=blocked/blocking` | 内存/磁盘告警 | `check_local_alarms`、`memory_breakdown`、`df -h` |
| `send_pend` 持续高 | 发送缓冲积压、网络/服务端慢 | 查资源、RTT、大消息 |
| unacked 集中在少数通道 | 消费者慢/prefetch 过大 | 看线程栈、下游 RT、降 prefetch |

**机制与边界**：一个连接一条 TCP，通道是连接上的逻辑多路复用；每个连接/通道在 broker 侧都有 Erlang 进程。通道不线程安全，同一通道不能并发使用。连接不是越少越好：单连接通道过多时，大消息/慢操作会占满带宽形成队头阻塞；常见做法是每实例少量长连接（发布/消费分开）+ 每线程/消费者一个通道。

### 2.3 诊断命令

```bash
rabbitmq-diagnostics status
rabbitmq-diagnostics check_running
rabbitmq-diagnostics check_local_alarms      # 非零退出=有告警
rabbitmq-diagnostics check_port_connectivity
rabbitmq-diagnostics memory_breakdown --unit MB
rabbitmq-diagnostics observer                # 交互式 top
rabbitmq-diagnostics runtime_thread_stats
rabbitmq-diagnostics log_tail
```

| 命令 | 回答什么 | 注意 |
| --- | --- | --- |
| `status` | 节点健康、监听器、水位 | 先看 alarms 和 listeners |
| `check_local_alarms` | 本节点是否有内存/磁盘告警 | 只查本地，集群要每台查 |
| `memory_breakdown` | 内存被谁吃了 | `queue_procs` 高→队列多/消息多；`connection_*` 高→连接泄漏 |
| `observer`/`top` | 哪个进程/队列最热 | 短时间用，别长期挂 |
| `runtime_thread_stats` | 调度器/dirty IO 是否排队 | 结合 CPU 核数/容器 quota |
| `log_tail` | 告警、断连、分区、选主 | 窗口有限，最好有集中日志 |

**机制与边界**：`memory_breakdown` 把内存分到 `connection_readers`、`connection_writers`、`channel`、`queue_procs`、`plugins`、`mgmt_db` 等类别，回答「哪类对象占内存」而非「哪条消息」。`observer`/`top` 有采样开销，高峰别长时间开；`memory_breakdown` 是估算，看趋势和占比。

### 2.4 `eval` 与危险操作

```bash
rabbitmqctl eval 'erlang:memory(total).'
rabbitmqctl eval 'erlang:system_info(process_count).'
```

`eval` 绕过参数校验和权限模型，生产只允许只读表达式并走审批；以下操作比丢消息更容易造成事故，必须走变更流程：`delete_queue`、`purge_queue`、`set_policy`、`clear_policy`、`reset`、`force` 集群操作、`forget_cluster_node`。

### 2.5 一张排查路径图

```mermaid
flowchart TD
    A["告警 / 投诉"] --> B{"全局还是单队列"}
    B -->|全局| C["资源与共识：alarms、FD、网络、quorum/Khepri"]
    B -->|单队列| D["list_queues 看 ready/unacked/consumers"]
    D --> E{"有消费者吗"}
    E -->|否| F["list_consumers / 连接数 / 应用日志"]
    E -->|是| G{"unacked 高吗"}
    G -->|是| H["list_channels 看 prefetch / 下游耗时"]
    G -->|否| I["单队列进程瓶颈 / 发布速率 / 队列类型"]
    C --> J["check_local_alarms / memory_breakdown / df -h"]
    F --> K["恢复消费者 / 修连接 / 修绑定"]
    H --> L["降 prefetch / 扩消费者 / 修下游"]
    I --> M["多队列拆分 / 换 stream / 扩节点"]
```

---

## 3. 性能调优：瓶颈几乎总在「单队列单进程」

### 3.1 单队列吞吐上限

**结论**：一个队列在 broker 侧由一个 Erlang 进程负责入队、出队、ack 和状态维护，**单队列处理能力有上限**；quorum 还多一层 Raft leader 串行写日志。消费者加到超过上限后，只会让 unacked 变多、延迟变大。

**机制**：

- classic：队列进程串行处理 publish/deliver/ack，消息写 per-queue store；受磁盘读、索引、进程调度限制。
- quorum：写入先到 leader，leader 写本地 Raft 日志并并行复制，**多数派 fsync 后**才 confirm；leader 串行，成员越多复制越重。
- stream：追加写 segment，按 consumer offset 读；写入吞吐高，受 page cache 与拉取速度影响。

**边界**：官方 3.13 迁移文档口径是「3 节点 quorum、1KB、约 3 万条/秒」，经典镜像约为其 1/3；另有厂商基准给出 quorum 单队列约 8 万、classic 约 10 万 msg/s，但节点数/消息大小/持久化与 confirm 条件需按该基准原文核对，两者不能直接比较。这不是 4.4 基准，不能直接套；成员 >5 性能明显下滑，官方不建议 quorum 超过 7 个成员。

**实践/追问**：单队列到顶按顺序处理：① 按 key/租户/优先级拆队列；② 语义允许重复读就换 stream；③ 持续十万级以上就换 MQ。**不要**指望加消费者或调大 prefetch 突破单进程上限。

### 3.2 连接与 channel 复用

| 维度 | 连接 | 通道 |
| --- | --- | --- |
| 网络 | 一条 TCP，握手/TLS 成本高 | 复用连接，无独立 TCP |
| broker 资源 | 一个 Erlang 进程 + 缓冲 + FD | 一个 Erlang 进程 + 通道状态 |
| 线程安全 | 通常线程安全 | **不线程安全**，不能并发使用 |
| 故障影响 | 断连带走所有通道 | 单通道错误可只关该通道 |
| 建议 | 每实例少量长连接，发布/消费分开 | 每线程/消费者一个，池化复用 |

**机制**：通道是连接上的逻辑会话，帧可交错，但同一通道命令串行；慢消费者/大消息会占连接带宽，影响同连接其他通道。

**边界**：连接太少会队头阻塞，太多吃 FD/内存/进程。经验：每实例 1~4 条长连接，通道按线程/消费者；服务端心跳默认 60 秒，必须小于 LB/NAT idle timeout。

### 3.3 prefetch 与批量 ack

**结论**：prefetch 决定「一个消费者最多同时持有多少条未确认消息」。太小吞吐低，太大 unacked 暴涨、故障重投量大、快消费者吃不饱慢消费者撑死。

| 设置 | 效果 | 适用 |
| --- | --- | --- |
| 1 | 最公平、重投最少，往返多、吞吐低 | 单条很慢、严格公平 |
| 10~50 | 吞吐与公平的平衡，常规起点 | 多数业务 |
| 100~500 | 吞吐高，unacked 多、重投窗口大 | 处理很快、可容忍重复 |
| 0/无限 | 一个消费者可能吸干队列 | 单消费者/离线任务，生产慎用 |

**机制**：broker 按通道 prefetch 计数投递，ack 一条释放一个配额；`basic.ack multiple=true` 一次确认多条，减少往返，但崩溃时批量确认前的消息全部重投。

**边界与追问**：全局 QoS（`global=true`）在 4.3 起弃用并默认禁用，必须用每消费者 QoS。prefetch 大不会直接丢消息，但会让 unacked 占内存、阻止 quorum 日志段截断、崩溃时重投放大；看到「unacked 高 + ack 速率低」，先怀疑 prefetch，而不是先加消费者。

### 3.4 消息大小、持久化与 quorum 代价

| 队列类型 | 何时落盘 | fsync | confirm 何时返回 |
| --- | --- | --- | --- |
| classic（持久） | 几毫秒内或缓冲满批量写 | 否 | 写盘后，或消息被消费并 ack 后 |
| classic（瞬态） | 内存紧张时可能 page out | 否 | 批量进内存后 |
| quorum | 立即写 Raft 日志 | 是，多数派 | 多数派写入并 fsync 后 |
| stream | 追加写 segment | 否（依赖 page cache） | 写入多数派后（不 fsync） |

**机制**：quorum 的 confirm 比 classic 强，代价是「leader 写日志 + 复制 + 多数派 fsync」，磁盘 IOPS 和网络 RTT 直接进入发布延迟。4.0 起 quorum 默认 `delivery-limit=20`，超过后进死信/丢弃流程，这是防毒消息，不是「消息丢了」。

**边界**：`max_message_size` 4.x 默认 **16 MiB**（4.0 起从 128 MiB 下调，最大 512 MiB），「能发」不等于「该发」；几 MB 消息会让内存、磁盘、网络、重投同时放大。生产建议几十 KB 到几百 KB，超过 1MB 走对象存储引用。

**实践/追问**：`persistent + durable` 不等于不丢，只保证「会写盘」，不保证「broker 在写盘前挂了你知道」；必须配合 publisher confirm（最好加 mandatory + DLX）。quorum 更强，但少数派故障、磁盘损坏、全副本掉电仍兜不住。队列类型与存储细节见 [队列类型与存储](queue-types-and-storage.md)。

### 3.5 Erlang 调度器、dirty IO、TLS 与磁盘

调度器默认按逻辑 CPU 创建；容器 CPU quota 小于宿主机核数时会过载，`run_queue` 高、延迟抖，用 `+S` 与 cgroup quota 对齐。文件读写走 dirty IO scheduler（OTP 默认 10 个），quorum/stream 压力大时会排队，先看磁盘 await/fsync 延迟，别盲目调大。

TLS 握手吃 CPU，长连接可摊薄；能终止在 LB 就终止，否则确认 AES-NI、会话复用并监控握手失败率。quorum 对 fsync 极敏感，优先 NVMe/本地 SSD、RAID10，避免 NFS/CIFS 跑 WAL；stream 依赖 page cache，内存要留给内核缓存。调 Erlang 参数是最后一公里，多数「慢」是单队列到顶、prefetch 不当、下游慢或磁盘 IOPS 不够。

### 3.6 压测方法与误区

1. 用官方 `rabbitmq-perf-test`，消息大小、队列类型、持久化、confirm、ack、TLS 与生产一致。
2. 先单队列单消费者，再多队列多消费者，再多节点；记录 publish TPS、P99、CPU、磁盘 IOPS/await、内存、unacked。
3. 消费端带真实业务逻辑（DB/RPC），否则测到的是「空消费上限」。
4. 打开 publisher confirm 和手动 ack；auto-ack 的数字没有参考价值。

| 误区 | 为什么错 | 正确做法 |
| --- | --- | --- |
| 单队列结果按队列数线性外推 | 单队列有进程上限，多队列才并行 | 分别测 1/4/16 队列找拐点 |
| auto-ack 压消费 | 丢了 ack 往返与重投成本 | 手动 ack |
| 不设/极大 prefetch | 测到的是客户端缓冲上限 | 用 10/50/100 各压一轮 |
| 忽略消息大小 | 1KB 与 100KB 曲线完全不同 | 按 P50/P99 大小分别压 |
| 压测时开管理 UI 轮询 | 监控本身吃 CPU/内存 | 降低采集频率 |
| 只看平均值 | 平均值掩盖长尾 | 看 P95/P99 与超时率 |

---

## 4. 常见故障与排查路径

### 4.1 发布阻塞：先分流控还是资源告警

**结论**：生产者变慢/超时常见三种状态：`flow`（瞬态流控，通常自愈）、`blocked/blocking`（内存或磁盘告警，集群范围）、连接建不上（FD/端口/网络）。三者处置完全不同。

| 现象 | 定位 | 处置 |
| --- | --- | --- |
| `state=flow`，无告警 | 队列/通道处理不过来，credit 限速 | 看队列进程、消费者、prefetch；消费恢复后自愈 |
| `state=blocked`，memory 告警 | 内存超过 `vm_memory_high_watermark`（默认 0.6） | `memory_breakdown` 找大类；消费排空、扩内存、停非核心生产 |
| `state=blocked`，disk 告警 | 磁盘低于 `disk_free_limit`（默认 50MB） | 清磁盘/扩盘/调保留策略；确认数据目录分区 |
| 报 `too many open files` | FD 耗尽 | 提高 `ulimit -n`、修泄漏、重启前先限流 |
| 端口不通 | 监听器/防火墙/LB | `check_port_connectivity`、`ss -lntp`、LB 健康检查 |

**机制与边界**：内存/磁盘告警后，节点暂停发布连接的读取（TCP 背压），客户端 publish 超时；消费连接不受影响，心跳在阻塞期间暂时停用。告警是集群范围的：一个节点超限，所有节点都阻塞发布。流控是 credit 机制：队列/通道 mailbox 或 credit 不足时，broker 降低读取速度，连接进入 `flow`，几秒内反复阻塞/放行。不要为了「先恢复」把水位调到 1.0 或磁盘 limit 调到 0，那只是把 OOM/写满风险推后；顺序是「止血 → 扩容 → 复盘」。

**实践/追问**：为什么内存告警会阻塞所有队列的发布？因为 broker 无法预知哪个连接继续吃内存，只能全按住；所以核心/非核心要分集群、vhost 或至少分连接。

```mermaid
flowchart TD
    A["生产者变慢/超时"] --> B{"连接状态"}
    B -->|flow| C["瞬态流控：队列/通道处理不过来"]
    B -->|blocked| D["check_local_alarms"]
    D -->|memory| E["memory_breakdown 找大类"]
    D -->|disk| F["df -h + 数据目录"]
    D -->|无告警| G["FD / 网络 / 客户端"]
    C --> H["扩消费者、降 prefetch、拆队列"]
    E --> I["消费排空 / 扩内存 / 停非核心生产"]
    F --> J["清磁盘 / 扩盘 / 调保留"]
    G --> K["lsof / ss / 线程栈"]
```

### 4.2 消费不动的五类原因

**结论**：按「有没有消费者 → 有没有拿到消息 → 拿到后有没有 ack → ack 后队列有没有推进 → 队列/集群是否可用」五步查。**prefetch 过大**和**ack 未发**最常见。

| 原因 | 现象 | 定位 | 处置 |
| --- | --- | --- | --- |
| ① 没有消费者 | consumers=0，ready 涨 | `list_consumers`、应用日志、连接数 | 恢复消费者、修绑定/vhost |
| ② prefetch 过大 | unacked 高，ready 不降，CPU 不高 | `list_channels` 的 prefetch/unacked、应用内存 | 降 prefetch、扩消费者、优化单条 |
| ③ ack 未发/丢失 | unacked 长期不动，业务未完成 | 线程栈、ack 调用路径、异常吞掉 | 修 ack、加超时/重试、consumer timeout 兜底 |
| ④ 单队列进程到顶 | 单队列 TPS 上不去，broker 单核高 | 单队列压测、`observer` | 拆队列、换 stream、扩节点 |
| ⑤ 网络/共识异常 | 消费者连着收不到，或队列不可用 | `cluster_status`、`quorum_status`、RTT | 恢复网络/多数派、处理分区 |

**机制**：②和③的区别是「消息有没有离开 broker」：prefetch 大时消息已投给客户端，unacked 高；ack 未发时消息也在客户端，但应用可能处理完却没 ack。④是消息还没投出去，ready 高、unacked 不高，队列进程是瓶颈。

**边界**：`consumer_timeout`（默认 30 分钟）会在长时间不 ack 时取消消费者并重投（4.3 起用 `basic.cancel`/`released`，不再直接关 channel），既能兜「忘了 ack」，也会误杀长任务；且 4.3 起只在 quorum/JMS 评估，classic/stream 不再评估。

**实践/追问**：消费者在线但队列不降，先看 unacked：高就是「拿了没 ack/处理慢」，不高就是「根本没投出去」（prefetch 配额满、队列进程卡住、通道流控）。两个分支处置完全不同。

### 4.3 消息丢失：生产 → broker → 消费

**结论**：默认不保证不丢；不丢是**配置组合 + 客户端纪律**：生产端 confirm + mandatory，broker 端 durable + quorum（或接受 classic 单点），消费端手动 ack + 处理成功后再 ack，再加 DLX/重试/对账。

| 环节 | 丢失场景 | 为什么 | 对策 |
| --- | --- | --- | --- |
| 生产 | 不处理 confirm，异步失败被吞 | broker 没收到，客户端不知道 | 开 confirm，处理 nack/超时；关键链路同步确认或本地消息表 |
| 生产 | `mandatory=false`，不可路由 | 没绑定/DLX，broker 直接丢 | 开 mandatory + `basic.return`，或绑 DLX |
| broker | 队列/交换机非 durable、消息非 persistent | 重启后消失 | durable + persistent；核心用 quorum |
| broker | classic 单点故障 | 4.x classic 不复制 | 核心用 quorum/stream |
| broker | quorum 少数派 | 无多数派，无法确认写入 | 保证多数派、跨 AZ、监控成员 |
| 消费 | auto-ack | 投递即删除，处理失败回不来 | 关 auto-ack，手动 ack |
| 消费 | 先 ack 后处理 | 处理失败/崩溃，消息已删 | 处理成功后再 ack |
| 消费 | 异常被吞，没 nack | unacked 到超时重投或一直挂着 | 明确异常处理，配 DLX/重试 |

**机制与边界**：publisher confirm 是 broker 对「已按当前持久化级别处理」的确认；classic 持久消息写盘后 confirm（不 fsync），quorum 多数派 fsync 后 confirm。`basic.return` 只在 `mandatory=true` 且不可路由时触发，没有绑定也没有 DLX 时消息静默丢弃；消费端 ack 是「删除消息」指令，auto-ack 等于「投递即删除」。confirm + quorum 抬高延迟、降低吞吐，mandatory + return 要正确处理异步回调；**4.2 起 AMQP 1.0 的 `durable` 默认 false**，1.0 客户端不显式设置就可能不持久化。完整语义见 [可靠性与投递语义](reliability-and-delivery-semantics.md)。

**实践/追问**：持久化 + confirm 也不是绝对不丢：磁盘损坏、全副本掉电、文件系统 bug、confirm 后消费失败，都要业务对账/幂等兜底。目标是把概率压到业务可接受，不是数学上不丢。

### 4.4 重复消费

| 来源 | 机制 | 对策 |
| --- | --- | --- |
| 消费者崩溃/断连 | 未 ack 消息重新入队 | 业务幂等（唯一键/状态机） |
| ack 丢失 | broker 没收到，消息重投 | 幂等 + 去重表 |
| consumer timeout | 处理超时，消息重投 | 调大超时/异步/幂等 |
| nack/requeue | 主动放回 | 控制重试次数，进 DLX 前幂等 |
| 发布重试 | confirm 超时重发，第一次其实已写入 | 业务唯一 ID，消费端去重 |
| 分区/主备恢复 | 状态回退导致位点重复 | 幂等 + 对账 |

RabbitMQ 只承诺 at-least-once，重复是语义的一部分；不要在 MQ 层「消重」，要在业务层用唯一键/状态机/去重表。去重键必须来自业务，message-id 不保证跨重发唯一，不能用（broker 重投通常保留，发布侧重试/重放可能变化）。

### 4.5 集群分区与 quorum 不可用

**结论**：4.x 元数据存 Khepri（Raft），quorum/stream 也是多数派系统；少数派节点既不能写元数据，也不能让 quorum 队列可用。4.3 起 Mnesia 和 `pause_minority`/`autoheal`/`pause_if_all_down` 被移除，不能再靠自动愈合兜底。

| 现象 | 定位 | 处置 |
| --- | --- | --- |
| `cluster_status` 显示分区/节点不可达 | 网络、防火墙、DNS、分布式端口 | 恢复网络；确认多数派；不要急着重启少数派 |
| quorum `quorum_status` 成员不足 | 宕机/被移出/磁盘满 | 恢复节点或加成员；等选主；必要时备份恢复 |
| 元数据操作失败 | Khepri 无多数派 | 恢复多数派；少数派只读/不可管理 |
| leader 频繁切换 | 网络抖动、磁盘慢、过载 | 查 Raft 日志、磁盘 await、RTT |
| stream 不可用 | 副本不足多数派 | 恢复副本；`add_replica` 补 |

**机制与边界**：quorum 每次写入需多数派（3 副本中的 2 个）确认；少数派副本不能选主，客户端重连到多数派。Khepri 元数据写也走 Raft；stream 同样需多数派，且副本成员手动管理。不要用 `force`/`forget_cluster_node` 强行拉回少数派，那可能造成元数据/消息分叉；顺序是「恢复网络 → 确认多数派 → 让 Raft 收敛 → 检查状态 → 处理落后副本」，多数派永久丢失只能从备份恢复并接受丢失。流控与集群机制见 [流控、集群与高可用](flow-control-cluster-and-ha.md)。

**实践/追问**：3 节点 quorum 挂 2 台，队列不可用但不丢已确认数据；恢复 1 台后重新选主。挂 1 台仍可读写（2/3），再挂一台就不可用。

### 4.6 stream offset 过期

**结论**：stream retention 按**段**删除最旧数据，默认不设上限（`max-age`/`max-length-bytes` 都不设），不配就会长到磁盘满；配了保留期后，消费者落后太多就会位点越界。

| 现象 | 定位 | 处置 |
| --- | --- | --- |
| offset 越界 | 当前 offset < first offset | 重置到 first/next/时间戳；业务确认可丢/可重放 |
| 磁盘持续涨 | 没配 retention | 配 max-age/max-length-bytes，按保留窗口算容量 |
| 延迟越来越大 | lag 接近保留窗口 | 扩消费者/优化；必要时重置最新 |
| 新节点没副本 | stream 副本手动管理 | `rabbitmq-streams add_replica` |

**机制**：segment 默认 500,000,000 字节；retention 以段为单位，至少保留一个含消息的段。消费者用 `x-stream-offset` 指定 first/last/next/数字/时间戳，越界直接报错，不会自动跳。

**边界**：stream 没有 TTL、长度限制、DLX、优先级、全局 QoS；它不是队列，不能做逐条 ack 的任务队列。

### 4.7 Khepri 迁移失败

**结论**：Khepri 是 Raft 元数据存储，4.2 新集群默认、4.3 唯一；3.13 启用过 Khepri 的节点不能直接升 4.x，只能蓝绿。4.2 升 4.3 前必须先启用 `khepri_db` flag，否则 4.3 启动时自动迁移，时间和失败风险不可控。

| 现象 | 原因 | 处置 |
| --- | --- | --- |
| 4.3 启动卡迁移 | 升级前没启用 flag | 回滚 4.2，启用 flag，迁移完再升 |
| 迁移后元数据不一致 | 磁盘满/崩溃/分区 | 备份恢复；蓝绿重建 |
| 3.13 Khepri 无法升级 | 3.13 Khepri 与 4.x 不兼容 | 蓝绿：新集群 + 定义导入 + 切流 |
| 升级后建队列失败 | Khepri 无多数派 | 恢复多数派；查 `cluster_status` |

**机制与边界**：Khepri 用 Raft 复制队列、交换机、绑定、vhost、用户、权限，替代 Mnesia 分布式表；解决分区不一致、锁竞争高，但元数据写也要多数派。大集群（几万队列/绑定）迁移可能耗时，期间元数据操作变慢，要留窗口和回滚预案。

### 4.8 channel / connection 泄漏

| 根因 | 现象 | 处置 |
| --- | --- | --- |
| 每请求新建连接，异常路径没 close | 连接随 QPS 线性涨，年龄很短 | 连接池 + `finally` 关闭；加告警 |
| 每线程一个通道但线程池不回收 | 通道远多于连接 | 通道池/复用；限制 `channel_max` |
| 心跳缺失，NAT/LB 静默断连 | 半开连接，重连又建新 | 配心跳；LB idle timeout > 心跳 |
| 消费者反复崩溃 | 连接/通道短命但数量高 | 修异常；退避重连 |
| 管理 UI/脚本频繁建连 | 连接数周期性尖峰 | 长连接/连接池；降轮询 |

**机制与边界**：每个连接/通道都有 Erlang 进程和 FD；客户端只断 TCP 不发 `connection.close` 时，broker 要等心跳超时才发现，期间资源一直占着。不要用定期重启掩盖泄漏，先看连接年龄分布和客户端 IP，定位到实例再修客户端。

### 4.9 一页排查顺序

1. **范围**：所有队列慢 → 资源/集群/网络；单队列 → 消费者/队列类型/绑定。
2. **方向**：发布失败看 state + alarms + FD；消费不动看 ready/unacked/consumers/utilisation。
3. **共识**：quorum 成员、Khepri 多数派、stream 副本；少数派先恢复网络，别急重启。
4. **变更**：最近有没有发布、扩缩容、改策略、升级、调 prefetch——多数故障和变更相关。

---

## 5. 容量规划

### 5.1 四本账

| 账本 | 公式/口径 | 容易漏的点 |
| --- | --- | --- |
| 连接/通道 | 实例数 × 每实例连接；通道=线程/消费者 | 泄漏、短连接、监控/管理连接 |
| 队列数 | 业务 + 临时 + DLX/重试 | 按用户/租户建队列会爆炸；临时队列不 auto-delete |
| 消息内存 | 消息大小 × 在途 + 元数据 × 深度 | classic 最多 2048 条/队列在内存；quorum 元数据 |
| 磁盘 | 大小 × 速率 × 保留 × 副本 × 余量 | quorum/stream 副本、WAL、段碎片、DLX |

### 5.2 连接与通道

| 项 | 量级/建议 | 说明 |
| --- | --- | --- |
| 单节点连接 | 数千到数万（调优后） | 受 FD、内存、进程、CPU 限制 |
| 单连接内存 | 几十 KB 到上百 KB | 随 TLS/缓冲/通道数变化，是量级 |
| 单节点通道 | 数万到十万级 | 每通道一个 Erlang 进程 |
| FD 上限 | ≥65535，按「连接+队列文件」留 2 倍 | classic 每队列约 4~6 个句柄；quorum/stream 按段 |
| 心跳 | 服务端默认 60 秒 | 必须小于 LB/NAT idle timeout |

连接不是越大越好：每个连接都要内存和进程，TLS 还要加密状态；10 万连接需要压测、内核参数和 LB 配合。多数业务是「实例数 × 少量长连接」。

### 5.3 队列数与消息内存

- **classic**：每队列一个进程 + 索引 + per-queue store（默认最多约 1MB 缓存）；内存最多约 2048 条消息，每消息元数据至少约 32 字节。
- **quorum**：每队列在 3 节点各一个 Raft 成员，消息体不常驻内存，但 Raft 索引、未确认元数据、WAL 缓冲占内存；4.3 起 ≤32KiB 消息内存开销减半。
- **stream**：消息全在磁盘，内存主要是 page cache 和少量缓冲；不响应内存告警，但吃磁盘和 page cache。

队列不要按用户/订单无限拆：每队列都有进程、元数据、文件句柄、监控基数。几千个常见，几万要谨慎，十万级基本要重新设计（stream/分片/多集群）。

### 5.4 磁盘与写放大

算例：1KB、10,000 条/秒、保留 3 天、3 副本：

```text
消息量 = 10,000 × 86,400 × 3 ≈ 25.9 亿条
消息体 = 25.9 亿 × 1KB ≈ 2.59 TB
3 副本 = 2.59 TB × 3 ≈ 7.8 TB
加 WAL/段碎片/索引/DLX，按 1.2~1.3 倍 ≈ 9.5~10 TB
```

| 放大项 | 倍数/说明 |
| --- | --- |
| quorum 副本 | 3 副本 = 3 倍磁盘 + 3 倍网络写 |
| quorum confirm | 多数派 fsync，P99 受最慢副本影响 |
| stream 副本 | 同样 3 倍；不 fsync，依赖 page cache |
| 大消息 | 消息体、内存、网络、重投全部放大 |
| 未 ack | quorum 段无法截断，磁盘只增不减 |
| DLX/重试 | 失败消息双份，重试风暴更明显 |

`disk_free_limit` 默认只有 50MB，生产至少抬到 1GB（或按等于内存的保守口径）；数据目录单独分区，80% 就告警。

### 5.5 集群规模经验值

| 规模 | 容忍故障 | 适用 | 注意 |
| --- | --- | --- | --- |
| 1 节点 | 0 | 开发/测试/可丢任务 | 无 HA，classic 单点 |
| 3 节点 | 1 | 生产最小 HA | quorum 默认 3 副本；跨 3 故障域 |
| 5 节点 | 2 | 核心业务/较高可用 | 5 副本写放大更大，性能下滑 |
| 7 节点 | 3 | 大型集群上限附近 | 不建议 quorum 成员 >7；运维复杂 |

量级参考（非承诺）：3 节点 quorum、1KB 约 **3 万条/秒**（官方 3.13 口径）；RabbitMQ 单节点整体 **万级/秒**；延迟同机房 **微秒到毫秒**，quorum+confirm+跨 AZ 抬到毫秒到几十毫秒。

---

## 6. 升级与迁移：3.13 → 4.x

### 6.1 硬性前置：先清旧时代遗产

| 前置项 | 3.13 | 4.x | 要做的事 |
| --- | --- | --- | --- |
| 镜像队列 | 弃用但可用 | **4.0 移除** | 迁 quorum 或蓝绿；清 `ha-*` 策略 |
| lazy | 3.12 起移除，参数被忽略 | 忽略 | 清 `x-queue-mode=lazy`，避免误导 |
| classic v1 | 3.10+ 可选 v2 | **4.0 只支持 v2**，启动自动迁 | 大队列会停机迁移；可先在 3.13 迁 |
| AMQP 1.0 | 插件可选 | **4.0 核心，始终启用**，插件 no-op | 确认 1.0/0-9-1 行为；4.2 起 1.0 durable 默认 false |
| Khepri | 3.13 实验 | 4.0 支持、4.2 新集群默认、4.3 唯一 | 3.13 启用过 Khepri **不能直接升**，只能蓝绿 |
| Erlang | 26.x | 4.0/4.1 最低 26.2；4.2.9 起最低 27.0；4.4 支持 OTP 29 | Erlang 与 RabbitMQ 一起升 |
| feature flag | 部分未开 | 升级前必须开齐 stable | 升级后再开新 flag |
| 集群健康 | — | — | 无告警、无副本同步、低峰、备份数据目录 |

**机制与边界**：4.0 删除镜像复制层，有 `ha-mode` 策略会失败或行为不可预期；CQv1 磁盘格式不同，启动时重写为 v2，转换期间队列不可用，大集群要留足窗口。镜像队列**不能原地转 quorum**（存储层不同），只有蓝绿（新集群 + 定义导入 + 队列联邦/Shovel + 切流）或同 vhost 逐队列迁移（停生产消费 → Shovel 到临时队列 → 删旧 → 建 quorum → Shovel 回来）；`rabbitmqadmin v2 definitions export -t prepare_for_quorum_queue_migration,drop_empty_policies` 可自动把镜像策略转 quorum 定义。

**实践/追问**：升级前跑 `check_if_cluster_has_classic_queue_mirroring_policy`（有镜像策略非零退出）和 `list_policies_with_classic_queue_mirroring`（列问题策略），把「有没有镜像队列」从猜测变成证据。

### 6.2 升级路径与滚动顺序

**结论**：3.13/4.0/4.1 **必须先到 4.2**，才能升 4.3/4.4，这是官方硬路径。滚动一次一个节点，升前 drain/查 quorum，升后验证，最后 rebalance leader。

| 阶段 | 动作 | 注意 |
| --- | --- | --- |
| 评估 | 客户端版本、镜像、lazy、Khepri、插件 | 社区插件单独确认 |
| 备份 | 数据目录 + definitions | 不支持降级，备份是唯一回滚 |
| 预检 | stable flag 全开、无告警、无同步 | 否则升级可能失败 |
| 滚动 | 逐节点停 → 升 Erlang+RabbitMQ → 启 → 验证 | 3 节点至少保持 2 节点可用 |
| 收尾 | 开新 flag、`rebalance all`、清 UI 缓存 | leader 可能不均 |
| 回滚 | 蓝绿/恢复备份 | 4.x 不支持降级 |

**机制**：滚动期间是混合版本，4.2 可与 4.1/4.0 共存，但新特性要全升完才可用。`rabbitmq-upgrade drain` 挂起监听器、关闭客户端、转移 quorum primary，适合 5~30 分钟窗口，重启自动退出。

**边界**：滚动不是零中断——被停节点的连接收到 `connection.close`，客户端要重连到其他节点；没有恢复/多 host 列表的客户端会报错。停节点前确认「停了还有多数派」，用 `check_if_node_is_quorum_critical` 或 `await_online_quorum_plus_one` 拦一道。

**实践/追问**：为什么不能 3.13 直接升 4.3？4.3 移除 Mnesia 和旧分区策略，元数据迁移要求先到 4.2；跳过 4.2 等于跳过 Khepri 迁移的可回滚台阶。

### 6.3 客户端兼容性

| 项 | 4.x 行为 | 影响 |
| --- | --- | --- |
| AMQP 0-9-1 | 继续支持，客户端无需改 | 老应用可以不动 |
| AMQP 1.0 | 4.0 原生、默认启用，性能高于 3.13 插件 | 注意 4.2 durable 默认 false |
| 连接恢复 | Java/.NET/Bunny 自动；Pika/Go 需自己重连 | 滚动/故障依赖它 |
| consumer timeout | 4.3 起只在 quorum/JMS 评估 | classic/stream 长任务不再被误杀 |
| delivery limit | quorum 默认 20（4.0 起） | 超过进 DLX/丢弃；毒消息策略要确认 |
| 管理 UI | 升级后清浏览器缓存/cookie | 否则 JS 报错，不是 broker 问题 |
| 指标 | 4.2 起 `rabbitmq_raft_*` 部分改名/删除 | 面板和告警同步更新 |

「能连」不等于「行为不变」：4.3 起全局 QoS 默认禁用、非 durable 非 exclusive classic 队列默认禁用，老代码依赖这些会报错，升级前要用测试环境跑核心链路。

### 6.4 4.x 默认值变化速查

| 项 | 3.13 | 4.x |
| --- | --- | --- |
| AMQP 1.0 | 插件可选 | 4.0 核心，始终启用 |
| 镜像队列 | 弃用但可用 | 4.0 移除 |
| classic 存储 | v1/v2 可选 | 4.0 只 v2，v1 自动迁 |
| classic 共享存储 | `.rdq`（v1） | 4.4 新文件用 `.sqs`（v2），存量 `.rdq` 保留不重写；有 `.sqs` 不能降 4.3 |
| lazy | 3.12 起忽略 | 忽略 |
| quorum delivery limit | 旧默认 | 4.0 起 20 |
| Khepri | 3.13 实验 | 4.0 支持；4.2 新集群默认；4.3 唯一 |
| AMQP 1.0 durable | 客户端默认 true | 4.2 broker 默认 false，需显式 true |
| 全局 QoS | 支持 | 4.3 弃用并默认禁用 |
| 非 durable 非 exclusive classic | 支持 | 4.3 弃用并默认禁用 |
| consumer timeout | 所有队列 | 4.3 只 quorum/JMS |
| quorum 优先级 | 无 | 4.0~4.2 两级相对；4.3 32 级严格 |
| 延迟重试 | 外部 TTL+DLX | 4.3 内置，默认 disabled |
| 延迟消息 | 插件/TTL+DLX | 4.4 quorum 原生 |
| STOMP | 经内部 0-9-1 | 4.4 原生 |

---

## 7. 生态与新特性：4.0 → 4.4

| 版本 | 日期 | 关键变化 | 面试价值 |
| --- | --- | --- | --- |
| 4.0 | 2024-09 | AMQP 1.0 核心化；镜像移除；CQv1 移除；Khepri 正式支持；quorum delivery limit=20；AMQP 1.0 峰值吞吐 >2× 3.13 | 「为什么是大版本」：复制模型换代 |
| 4.1 | 2025-04-15 | stream 的 AMQP 1.0 filter；quorum 内存/长队列性能；K8s peer discovery 重写；Tanzu 支持 AMQP 1.0 over WebSocket | 「4.1 的性能优化」 |
| 4.2 | 2025-10-28 | stream SQL 过滤；Khepri 新集群默认；1.0 durable 默认 false；Direct Reply-To 1.0；local shovel；拦截器；Ra 指标改名 | 「Khepri 何时默认」 |
| 4.3 | 2026-04-23 | Khepri 唯一，Mnesia/旧分区策略移除；32 级优先级；delayed retry；unlimited returns；consumer timeout 收敛；≤32KiB 内存减半；延迟插件 4.3 起不可用、2026-09-24 归档 | 「4.3 破坏性变更」 |
| 4.4 | 2026-10-20 | quorum delayed/deferred messages；AZ-aware 放置；Erlang 29 + 后量子 TLS；原生 STOMP；连接唯一性；Tanzu leader migration/JMS topics/federation v2 | 「延迟消息进 quorum」 |

### 7.1 4.0：复制模型换代

- **AMQP 1.0 核心化**：不再需要插件，峰值吞吐是 3.13 插件的两倍以上；0-9-1 仍支持，同 vhost 可互通。
- **镜像与 CQv1 移除**：classic 变非复制，HA 用 quorum/stream；CQv1 启动自动重写 v2，大队列有停机窗口。
- **Khepri 与 quorum 增强**：Khepri 正式支持（3.13 实验版不能直接升）；quorum 增加两级相对优先级、消费者优先级+SAC、delivery limit=20、长队列恢复更快。

**边界**：4.0 的 quorum 优先级只有 normal/high 两级且是相对比例，不是严格优先；32 级严格要等 4.3。延迟消息仍要 TTL+DLX/插件。

### 7.2 4.1：stream 过滤与性能

- **AMQP 1.0 filter expressions for streams**：多个消费者各订阅匹配消息，**保持顺序**，减少网络传输。
- **性能**：quorum 内存更低、长队列消费更快；WebSocket 连接性能提升；TCP 连接内存/吞吐优化。
- **AMQP 1.0 over WebSocket**：4.1 的 Tanzu 版本支持（OSS 以实际发布为准）。

**边界**：filter 只适用于 **stream**，普通队列仍靠 exchange/header/消费端过滤。

### 7.3 4.2：Khepri 默认与 SQL 过滤

- **Khepri 默认**：4.2 新集群默认；存量集群保留原存储，需 `enable_feature_flag khepri_db` 才迁移。
- **stream SQL 过滤**：比较、AND/OR/NOT、LIKE/IN/IS NULL、UTC 等；配合 Bloom filter，官方博客高选择性场景可超 400 万条/秒过滤。
- **AMQP 1.0 durable 默认 false**：4.2 最易忽略的破坏性变更，1.0 客户端不显式设 durable 可能不持久化。
- **其他**：Direct Reply-To 1.0（含跨协议）、local shovel、消息拦截器、HTTP/2 默认用于 WebSocket。
- **指标改名**：`rabbitmq_raft_log_*` → `rabbitmq_raft_*`，`term_total` → `term`；Grafana 同步。

**边界**：Khepri 默认只对新集群生效，存量不自动迁移；4.2 仍支持 Mnesia，但 4.3 移除，所以 4.2 是最后切换窗口。

### 7.4 4.3：Khepri 唯一与 quorum 能力补齐

| 变化 | 内容 | 升级影响 |
| --- | --- | --- |
| Khepri 唯一 | Mnesia 移除；`pause_minority`/`autoheal`/`pause_if_all_down` 移除 | 升 4.3 前必须启用 `khepri_db`；清旧分区配置 |
| 32 级严格优先级 | 严格先高后低；UI 显示每优先级计数 | 之前只有两级相对 |
| delayed retry | 内置；`delayed-retry-type` 默认 disabled；线性退避 `min(min×delivery-count,max)` | 替代 TTL+DLX 循环/重发插件；要显式开 |
| unlimited returns | `delivery-count` 只在失败投递时增加，普通 nack/requeue 不计入 | 毒消息判定变化 |
| consumer timeout | 只 quorum/JMS；classic/stream 不评估；用 `basic.cancel`/`released` 而非关 channel | 长任务/客户端兼容要回归 |
| 内存优化 | ≤32KiB 消息每消息内存减半 | 高堆积场景内存下降 |
| AMQP 1.0 | 拒绝返回队列名/原因；SAC 活动通知 | 多队列绑定排障更容易 |
| 插件 | `rabbitmq_delayed_message_exchange` 4.3 起不可用（Mnesia 移除），2026-09-24 仓库归档 | 迁 4.3 delayed retry、4.4 delayed messages 或 Tanzu Delayed Queue |

**边界**：unlimited returns 不是「永不进 DLQ」——客户端崩溃、连接丢失、`basic.reject`、`modified delivery-failed=true` 仍增加 `delivery-count`；只有「显式 nack/requeue 且非失败投递」不计入。这决定了毒消息策略是否还按预期工作。

### 7.5 4.4：延迟消息、AZ 放置与 Erlang 29

**结论**：4.4 把「延迟」做成 quorum 原生能力，并区分三种语义：**delayed message（生产者定投递时间）、delayed retry（消费者失败后延迟重投）、deferred message（消费者主动搁置，凭 token 取回）**；同时补 AZ-aware 放置、Erlang 29/后量子 TLS、原生 STOMP。

| 能力 | 谁决定 | 何时 | 等在哪 | 版本 |
| --- | --- | --- | --- | --- |
| delayed message | 生产者 | 发送时 | 队列内，到点可见 | 4.4 新增 |
| delayed retry | 消费者 | 失败/返回时 | 队列内，延迟后重投 | 4.3 起 |
| deferred message | 消费者 | 处理不了「现在」 | 队列内，凭 token 取回 | 4.4 新增 |

**机制**：

- **delayed message**：生产者设 `x-opt-delivery-time`（绝对 Unix 毫秒）；队列立即接收并复制，到点才投递。路由在发送时完成，不存在「到期时目标队列不可用」的二次发布丢失窗口；但消息已入队并计入 `max-length`，`overflow=drop-head` 仍可能提前丢弃未到期消息，需监控 `Delayed` 列与长度限制。不需要插件/exchange/队列参数，任何 quorum 都支持。
- **deferred message**：消费者用 `modified` 结算，带 `x-opt-deferral-token`（≤256 字节）和 `x-opt-delivery-time`（deadline）；之后任意消费者通过 `flow` 帧的 `rabbitmq:deferral-tokens` 取回，取回消息排在 backlog 前，多个按最旧优先。deferred 同样复制，节点故障不丢。
- **AZ-aware placement**：节点打 `node_tags.az=az1`，配 `quorum_queue.member_placement_tag=az`，成员尽量分散到不同 AZ 值；也可用 policy `member-placement-tag` 或参数 `x-member-placement-tag` 按队列开启。`quorum_status` 能看成员 zone。

**边界**：delayed 只支持 **quorum**，classic/stream 不支持；延迟消息占队列长度，可能挤满 `max-length`。deferred 的 token ≤256 字节，必须客户端生成且可推导；如果所有消息都处理不了（数据库全挂），应 **pause consumer**，不是逐条 defer。TTL/DLX/优先级细节见 [TTL、死信、延迟与优先级](ttl-dlx-delay-and-priority.md)。

**其他**：Erlang 29 + TLS 1.3 默认优先 `x25519mlkem768`（需 OpenSSL 3.5+）；STOMP 原生，不再经内部 0-9-1；AMQP 1.0 连接唯一性（同 container ID 集群内只允许一个连接，默认 `refuse-connection`）。

### 7.6 插件生态

| 插件 | 用途 | 4.x 状态/建议 |
| --- | --- | --- |
| `rabbitmq_management` | UI/HTTP API | 保留；生产监控优先 Prometheus |
| `rabbitmq_prometheus` | `/metrics` | 生产首选；注意 per-object 基数 |
| `rabbitmq_shovel` | 队列/集群搬消息 | 保留；4.2 起有 local shovel |
| `rabbitmq_federation` | exchange/queue 联邦 | 保留；4.4 Tanzu 有 v2，连接数大降 |
| `rabbitmq_consistent_hash_exchange` | 按 hash 路由 | 用于分片，不是复制 |
| `rabbitmq_delayed_message_exchange` | 延迟交换机 | **4.3 起不可用，2026-09-24 仓库归档**；用 4.3 delayed retry/4.4 delayed messages |
| `rabbitmq_stream` / `_management` | stream 协议/管理 | 保留；副本手动管理 |
| `rabbitmq_jms`（Tanzu） | JMS queue/topic | 4.3/4.4 商业版 |

bundled 插件随发行版升级；社区插件要单独验证 4.x 兼容。插件不是越多越好，每个都吃内存/进程。

---

## 8. 选型：RabbitMQ vs Kafka vs RocketMQ vs Pulsar

### 8.1 口径对齐

沿用 [Kafka 总结 9.5 节](../kafka/summary.md) 与 [RocketMQ 运维与选型第 10 章](../rocketmq/reliability-operations-and-selection.md)：Kafka 百万级/s（集群）、RocketMQ 十万级/s（单 Broker）、RabbitMQ 万级/s、Pulsar 高。需要更新的两点：

1. **RabbitMQ 延迟**：9.5 写「插件（TTL+DLX）」，那是 3.x/4.0~4.3 主流；4.4 起 quorum 原生 delayed message，4.3 起内置 delayed retry，但实现路径要更新。
2. **RabbitMQ 顺序**：9.5 写「单队列有序」；更准确是「单队列 + 单消费者时有序，重投递/多消费者会破坏」，SAC 可缓解。

### 8.2 详细对比表

| 维度 | RabbitMQ 4.4 | Kafka 4.4 | RocketMQ 5.5 | Pulsar 4.0.x |
| --- | --- | --- | --- | --- |
| 定位 | 传统消息代理/企业集成 | 日志/事件流平台 | 业务消息中间件 | 云原生消息+流统一 |
| 架构 | Erlang 集群；queue+quorum Raft+stream；Khepri 元数据 | Broker + KRaft Controller；分区日志 | NameServer + Broker（CommitLog）+ Proxy/Controller | 无状态 Broker + BookKeeper + 元数据 |
| 存储 | classic 每队列索引/存储；quorum Raft 日志；stream 追加段 | 每分区日志段+稀疏索引 | 所有 Topic 混写 CommitLog + ConsumeQueue | topic → ledger → bookie 副本 |
| 吞吐（单节点） | 万级/s；QQ 3 节点 1KB 约 3 万/s | 十万级/s（批量更高） | 十万级/s | 高（受 bookie 限制） |
| 吞吐（集群） | 万级/s，随队列/节点扩展 | 百万级/s | 十万级/s（随 Broker） | 高（加 bookie） |
| 延迟 | 微秒~ms | ms~几十 ms | ms 级 | ms 级 |
| 路由 | **最强**：direct/topic/fanout/headers+binding | 无 exchange，topic/partition | Tag/SQL92 过滤 | 订阅过滤 |
| 顺序 | 单队列单消费者有序；重投递可能乱序；SAC 缓解 | 分区内有序 | 队列内有序；FIFO 按 MessageGroup | 分区内有序；Key_Shared 按 key |
| 延迟/定时 | 4.4 quorum 原生 delayed；4.3 delayed retry；旧 TTL+DLX/插件 | 无原生 | **原生**：5.x 任意时间（上限 24h）；4.x 18 级 | 原生 |
| 事务消息 | 无跨系统分布式事务；confirm+ack | 事务面向流处理 EOS | **原生半消息+回查** | 事务（PIP-31） |
| 死信/重试 | DLX；quorum delivery-limit=20；4.3 delayed retry | 自建；4.4 Share Groups 原生 DLQ | **原生** `%RETRY%`+`%DLQ%` | 原生 ack 超时/死信 |
| 回溯 | classic/quorum 消费即删；stream 可按 offset 重读 | offset 任意 seek | 按时间/位点重置（受保留期） | cursor+保留策略 |
| 消费模型 | push+pull；竞争消费者 | 消费组/Share Groups | Push（rebalance）/POP | 四种订阅 |
| 多语言 | AMQP 0-9-1/1.0 最广；MQTT/STOMP | Java 官方，社区多语言 | Java 为主，gRPC 多语言 | 官方多语言 |
| 运维 | 低~中；Erlang 门槛 | 中；KRaft 后降低 | 中；组件较多 | 高；Broker+Bookie+元数据 |
| 典型场景 | 复杂路由、企业集成、RPC/任务、低延迟小消息 | 日志、埋点、CDC、流处理、重放 | 订单/支付/库存、延迟/事务 | 多租户、海量 Topic、跨地域 |

> 注：Kafka 9.5 的「百万级/s」为**集群**口径；本表拆出的「单 Broker 十万级/s」是为对比补充的量级，Kafka 文档未拆分。RocketMQ 5.x 定时消息官方文档称上限 24h，但源码 `timerMaxDelaySec` 默认 `3600*24*3`（3 天），见 [延迟消息、重试与过滤](../rocketmq/delay-retry-and-filtering.md)。

### 8.3 分场景结论

```mermaid
flowchart TD
    A["消息/流需求"] --> B{"日志流、大数据、<br/>多下游重放、流处理?"}
    B -->|是| K["Kafka"]
    B -->|否| C{"复杂路由、多协议、<br/>RPC/任务、低延迟小消息?"}
    C -->|是| R["RabbitMQ"]
    C -->|否| D{"业务消息、定时/延迟、<br/>事务、重试/死信开箱即用?"}
    D -->|是| M["RocketMQ"]
    D -->|否| E{"多租户、海量 Topic、<br/>存算分离、跨地域?"}
    E -->|是| P["Pulsar"]
    E -->|否| K
```

- **复杂路由/企业集成/低延迟中小吞吐 → RabbitMQ**：exchange/binding、AMQP 多语言、quorum 的逐条 ack/DLX 是主场。
- **日志/埋点/CDC/流处理/重放 → Kafka**：吞吐、生态、分层存储、Share Groups 最完整。
- **业务消息+延迟/事务/重试死信 → RocketMQ**：半消息+回查、任意定时、`%RETRY%`/`%DLQ%` 原生。
- **多租户/海量 Topic/存算分离/跨地域 → Pulsar**：代价是三套组件运维。

### 8.4 什么时候不该用 RabbitMQ

| 场景 | 为什么不适合 | 更合适 |
| --- | --- | --- |
| 持续十万级以上、百万级日志管道 | 单队列单进程、quorum 写放大，扩展非线性 | Kafka/RocketMQ |
| 十亿级积压、长期保留、任意重放 | 队列消费即删；stream 重读但成本另算 | Kafka+分层存储/Pulsar |
| 分区顺序+重放 | 顺序只在单队列单消费者，重投递会乱序 | Kafka |
| 流处理/分析/多下游订阅 | 没有流处理生态，重放弱 | Kafka |
| 端到端 exactly-once | 只到 at-least-once，无跨系统事务 | 没有 MQ 能单独解决；Kafka 事务最接近 |
| 海量 Topic/多租户强隔离 | 每队列都有进程/文件/监控成本 | Pulsar |
| 团队没有 Erlang 运维能力、规模很小 | Erlang VM/集群排障是门槛 | 云 MQ/托管 RabbitMQ |

### 8.5 双栈成本

常见组合是「RabbitMQ 做接入/路由 + Kafka 做数据主干」。双栈代价是运维、人才、一致性三份账，只有路由/优先级/AMQP 协议确实是核心需求时才值得。

---

## 9. 线上一故障复盘（面试案例）

### 9.1 背景

订单履约系统，RabbitMQ **4.2**，3 节点（8C16G，容器 limit 8GB），核心队列 quorum，消息约 2KB，峰值 8,000 条/秒。通知消费者 6 实例 × 30 = 180 个消费者，prefetch=1000，手动 ack，下游是短信供应商 + 订单 DB。发布开 publisher confirm；内存高水位默认 0.6（约 4.8GB/节点），磁盘余量充足。

### 9.2 现象

- 20:12 起订单 API 大量超时/503，发布端日志 `connection blocked`。
- `order.fulfill` ready 从 60 万涨到 110 万，unacked 17 万；node-2 内存 4.9GB 触发 memory alarm；连接数 600→4,200，通道 3.1 万；消费速率 6,000/s→600/s，短信 P99 1.2s。

### 9.3 定位

| 时间 | 动作 | 发现 |
| --- | --- | --- |
| 20:14 | `status` / `check_local_alarms` | node-2 memory alarm=true；disk 正常 |
| 20:16 | `memory_breakdown --unit MB` | `connection_*` 1.8GB、`queue_procs` 1.5GB、`mgmt_db` 0.4GB |
| 20:17 | `list_connections` | 4,200 连接，大量来自通知服务，年龄 5~20 秒，state=blocked |
| 20:18 | `list_channels` / `list_queues` | 3.1 万通道；unacked 17 万；prefetch=1000；ready 110 万、consumers 180 |
| 20:20 | 应用日志/线程栈 | 短信 P99 1.2s；DB 连接池耗尽；重连未关旧连接 |

### 9.4 根因链

1. **下游变慢 + prefetch 过大**：短信 P99 20ms→1.2s，吞吐 6,000→600/s；1000×180=18 万条在途，ack 慢、quorum 段无法截断，磁盘/内存压力上升。
2. **重连泄漏**：消费者异常后新建连接、旧连接不 close；5 分钟内连接 600→4,200、通道 3.1 万，`connection_*` 吃 1.8GB，触发内存告警；告警集群范围，所有节点阻塞发布。
3. **爆炸半径**：订单核心与营销通知共用集群/vhost，通知问题把订单发布也阻塞。

### 9.5 处置

| 时间 | 动作 | 效果 |
| --- | --- | --- |
| 20:21~20:23 | 停营销/非核心生产；通知消费者 180→360、prefetch 1000→100 | 减少新增，提高并行、降低在途 |
| 20:25 | 滚动重启通知服务，修复「重连不关旧连接」 | 连接 4,200→800 |
| 20:28 | 内存降到 4.1GB，alarm 清除 | 发布恢复，订单 API 恢复 |
| 20:35~21:20 | 积压按 2,500/s 排空到 <1 万 | 重复约 0.4%，幂等表兜住 |

### 9.6 改进

- **prefetch 与重连**：按「目标吞吐×处理时间/消费者数」估算，常规 50~100；统一 SDK 连接池，异常路径 `finally` 关闭、退避重连，监控连接年龄分布。
- **隔离与背压**：核心/非核心分 vhost 或集群，发布与消费不同连接；通知队列加 `max-length` + `overflow=reject-publish` + DLX，满时快速失败而非无限堆积。
- **告警与演练**：内存预警提前到水位 70%，增加单队列 ready 连续上涨、consumers=0、unacked 持续上涨；压测注入下游 1s 延迟，把「发布被阻塞」写成 runbook。

---

## 10. 高频追问集（15 题）

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | 消息堆积怎么排查？ | `list_queues` 看单队列 ready/unacked/consumers，`list_channels` 看 prefetch/unacked；区分无消费者、prefetch 过大/处理慢、单队列到顶、quorum/网络不可用 |
| 2 | 发布被阻塞，内存、磁盘还是流控？ | `flow` 是瞬态流控；`blocked` 查 `check_local_alarms`，memory 看 `memory_breakdown`，disk 看 `df -h`；都没有查 FD/端口/网络。告警集群范围 |
| 3 | prefetch 怎么设？全局 QoS 为何废弃？ | 按「目标吞吐×处理时间/消费者数」估算，10~50 起步压测；全局 QoS 让同通道消费者共享配额、慢消费者拖累所有人，4.3 起禁用 |
| 4 | quorum 为什么比 classic 慢？ | leader 写 Raft 日志、复制、多数派 fsync 后才 confirm；3 副本 = 3 倍磁盘/网络。官方 3 节点 1KB 约 3 万/s，成员 >5 下滑 |
| 5 | 3 副本 quorum 挂 2 台会怎样？ | 无多数派，队列不可用，但已 confirm 数据不丢；恢复 1 台后重新选主。挂 1 台仍可读写（2/3） |
| 6 | 怎么保证消息不丢？ | 生产 confirm + mandatory；broker durable + persistent + quorum；消费手动 ack、处理成功后再 ack；失败进 DLX/重试；加对账/幂等 |
| 7 | 能保证 exactly-once 吗？ | 不能。只到 at-least-once；重复来自重投、ack 丢失、timeout、发布重试；端到端靠业务幂等 |
| 8 | 延迟消息怎么做？ | 4.4 quorum 原生 `x-opt-delivery-time`，立即复制、到点投递、无二次发布；TTL+DLX 是过期死信，有二次写入/丢失风险；4.3 delayed retry 是失败重投 |
| 9 | Khepri 是什么？迁移坑？ | Raft 元数据存储，替代 Mnesia；3.13 实验、4.0 支持、4.2 新集群默认、4.3 唯一。3.13 Khepri 不能升 4.x；升 4.3 前必须启用 `khepri_db` |
| 10 | 3.13 升 4.x 的关键步骤？ | 清镜像/lazy/CQv1；确认 Erlang 26.2+；开齐 stable flag；备份；3.13/4.0/4.1 先到 4.2 再到 4.3/4.4；逐节点 drain→查 quorum→升→验证；不支持降级 |
| 11 | 集群分区怎么处理？ | 恢复网络→确认多数派→等 Raft 收敛；不要 force/forget 强拉少数派；4.3 起无 pause_minority/autoheal |
| 12 | stream 和 quorum 怎么选？ | 重复读/高吞吐用 stream；逐条 ack/DLX/优先级用 quorum；offset 越界只能重置 first/next/时间戳 |
| 13 | 连接/通道泄漏怎么发现？ | 连接/通道/FD/进程单调涨、年龄短、与 QPS 无关；查 `list_connections`、`memory_breakdown`、FD |
| 14 | RabbitMQ vs Kafka vs RocketMQ？ | 复杂路由/企业集成/低延迟小消息→RabbitMQ；日志流/重放/流处理→Kafka；业务消息+延迟/事务/重试死信→RocketMQ |
| 15 | 什么时候不该用 RabbitMQ？ | 持续十万级以上、十亿级积压/长期重放、分区顺序+重放、流处理、端到端 exactly-once、海量 Topic、无 Erlang 运维能力 |

---

## 11. 参考资料

### 11.1 官方文档

- 监控/Prometheus/管理 API/CLI：<https://www.rabbitmq.com/docs/monitoring>、<https://www.rabbitmq.com/docs/prometheus>、<https://www.rabbitmq.com/docs/management>、<https://www.rabbitmq.com/docs/cli>
- 内存/磁盘/告警/流控：<https://www.rabbitmq.com/docs/memory>、<https://www.rabbitmq.com/docs/disk-alarms>、<https://www.rabbitmq.com/docs/alarms>、<https://www.rabbitmq.com/docs/flow-control>
- quorum/classic/stream：<https://www.rabbitmq.com/docs/quorum-queues>、<https://www.rabbitmq.com/docs/classic-queues>、<https://www.rabbitmq.com/docs/streams>
- 升级/蓝绿/Erlang/Khepri/Release：<https://www.rabbitmq.com/docs/upgrade>、<https://www.rabbitmq.com/docs/blue-green-upgrade>、<https://www.rabbitmq.com/docs/which-erlang>、<https://www.rabbitmq.com/docs/metadata-store>、<https://www.rabbitmq.com/release-information>

### 11.2 4.x release blog、GitHub 与工具

- 4.4/4.3/4.1：<https://www.rabbitmq.com/blog/2026/10/20/rabbitmq-4.4-release>、<https://www.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release>、<https://www.rabbitmq.com/blog/2025/04/15/rabbitmq-4.1.0-is-released>
- Khepri 默认/stream SQL：<https://www.rabbitmq.com/blog/2025/09/01/6-khepri-default>、<https://www.rabbitmq.com/blog/2025/09/23/sql-filter-expressions>
- 镜像迁 quorum/AMQP 1.0/4.0 quorum/Releases：<https://www.rabbitmq.com/blog/2025/07/29/latest-benefits-of-rmq-and-migrating-to-qq-along-the-way>、<https://www.rabbitmq.com/blog/2024/08/05/native-amqp>、<https://www.rabbitmq.com/blog/2024/08/28/quorum-queues-in-4.0>、<https://github.com/rabbitmq/rabbitmq-server/releases>

### 11.3 未核实项与口径说明

- **日期**：4.0.0 在 2024-09（官方列 4.0.1 为 2024-09-18）；4.2.0 官方 release 页 2025-10-28、release notes 正文 27 Oct，以 2025-10-28 为准。
- **Erlang**：4.2.9 起最低 27.0 已核实；4.3/4.4 完整矩阵本轮未逐行读，4.4 Highlights 明确支持 OTP 29，生产前以 which-erlang 为准。
- **指标**：`rabbitmq_queue_*`、`rabbitmq_connections`、`rabbitmq_raft_*` 为常见名，4.2 起部分 Raft 指标改名；以目标版本 `/metrics` 为准。
- **容量**：3 节点 quorum 1KB 约 3 万/s 来自官方 3.13 迁移文档，不是 4.4 基准；单节点万级/s、微秒~ms 是工程量级，非承诺。
- **其他**：`rabbitmq_exporter` 开销未 benchmark；AMQP 1.0 事务语义未展开；stream 指标/位点 API 名随版本变化；`max_message_size` 默认 16 MiB、上限 512 MiB，`frame_max` 默认 128 KiB（已对 4.4 limits 页核实）；`disk_free_limit.relative` 官方未给默认值。

---

## 附：一页速记

**监控**
1. 五层：流量、队列（ready/unacked/consumers）、连接（connections/channels/FD）、资源（内存/磁盘/进程/GC）、共识（quorum/Raft/stream 位点）。
2. 生产用 Prometheus 插件（15692，`/metrics`、`/metrics/per-object`），30 秒采集；管理 API（15672）用于排障。
3. 告警看趋势和相对水位：ready 连续上涨、consumers=0、unacked 持续涨、内存到水位 80%、磁盘 <2×limit、FD/进程 >80%。

**命令**
4. 队列：`list_queues name type messages_ready messages_unacknowledged consumers`；连接：`list_connections state channels`；通道：`list_channels prefetch_count messages_unacknowledged`。
5. 诊断：`check_local_alarms`、`memory_breakdown`、`observer`、`runtime_thread_stats`；quorum：`rabbitmq-queues quorum_status`。
6. delete/purge/policy/force 走审批；`eval` 只读。

**性能**
7. 单队列 = 单 Erlang 进程；quorum 还有 leader 串行 Raft。加消费者不能突破，拆队列/换 stream/换 MQ 才是解。
8. 少量长连接，通道每线程/消费者；prefetch 10~100 起步，压测校准；全局 QoS 4.3 起禁用。
9. 大消息走对象存储；quorum confirm 等多数派 fsync；3 副本 = 3 倍磁盘/网络；成员 >5 下滑，不建议 >7。

**故障**
10. 发布阻塞：`flow` 是流控；`blocked` 查内存/磁盘告警；FD 耗尽则连不上。告警集群范围。
11. 消费不动五类：无消费者、prefetch 过大、ack 未发、单队列到顶、网络/共识异常。
12. 丢失三段：生产 confirm/mandatory、broker durable/quorum、消费手动 ack；重复靠业务幂等。
13. 分区/quorum 不可用：恢复网络和多数派，别 force；4.3 起无 pause_minority/autoheal。
14. stream offset 过期：retention 按段删，默认无上限；越界只能重置 first/next/时间戳。

**版本**
15. 4.0：AMQP 1.0 核心、镜像移除、CQv1 移除、Khepri 支持、delivery limit=20。
16. 4.1：stream filter、quorum 性能；4.2：SQL 过滤、Khepri 新集群默认、1.0 durable 默认 false。
17. 4.3：Khepri 唯一、32 级优先级、delayed retry、unlimited returns、consumer timeout 收敛。
18. 4.4：quorum delayed/deferred、AZ-aware、Erlang 29/后量子 TLS、原生 STOMP。
19. 升级：3.13→4.2→4.3/4.4；先清镜像/lazy/CQv1；逐节点 drain+查 quorum；不支持降级。

**选型**
20. 复杂路由/企业集成/低延迟小消息 → RabbitMQ；日志流/重放/流处理 → Kafka；业务消息+延迟/事务/重试死信 → RocketMQ；多租户/海量 Topic/存算分离 → Pulsar。
21. 不该用 RabbitMQ：持续十万级以上、十亿级积压/长期重放、分区顺序+重放、流处理、端到端 exactly-once、海量 Topic。

**一句话**
> RabbitMQ 的运维与选型，最终都落在同一个判断上：**你是在用「exchange 路由 + 单队列有序 + 逐条 ack」换灵活与低延迟，还是在用「日志/分区 + 批量 + 重放」换吞吐与规模；选错交换比，调参救不回来。**
