# RabbitMQ 流控、集群与高可用

> 一句话概括：RabbitMQ 的「集群」只保证**元数据与拓扑的强一致复制**，不保证队列内容的高可用——队列内容是否复制、复制到哪几个节点、故障时谁能继续写，取决于队列类型（classic / quorum / stream）以及它背后那个**独立 Raft 组**的多数派；本文把集群模型、三层流控、分区行为与 quorum 选主串成一条因果链，并给出 4.x 与 3.x 的全部口径差异。

预计阅读时间：大约 80 分钟

所属主题：[RabbitMQ 常见面试题总结](summary.md)

版本基线：**RabbitMQ 4.4**（2026-10-20 发布）。4.x 的四条主线是本文骨架：**经典镜像队列在 4.0 彻底移除**、**quorum queue 成为唯一推荐的复制队列**、**Khepri 取代 Mnesia（4.2 起新集群默认，4.3 起唯一支持）**、**4.4 引入 AZ-aware 成员放置**。默认值以 rabbitmq.com 4.4 文档为准（`clustering`、`flow-control`、`alarms`、`memory`、`disk-alarms`、`partitions`、`nettick`、`quorum-queues`、`streams`、`federation`、`shovel`、`metadata-store` 等页），3.x 行为单独标注为「3.x 口径」。源码锚点只给模块与职责，函数级签名未逐行核对，见第 10 章末尾「未核实项」。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 | 1.1~1.5、2.1~2.3、5.1、5.7、Q1/Q4/Q6 | 集群共享什么、不共享什么；为什么「3 节点集群」≠「队列高可用」 |
| 中级 | 全部，重点 1.6~1.7、2.4、3.2~3.7、5.2~5.5 | 队列 leader 与连接节点的关系、告警表现、quorum 能挂几台 |
| 高级 | 3.7、4.2~4.6、5.2~5.4、6.3~6.5、8 | 三层流控的区分、分区下 Raft 行为、镜像队列为什么必须死 |
| 选型/架构 | 5.7、6.2、6.5~6.7、7.1~7.5 | 跨机房用集群还是 federation/shovel；节点数与延迟预算；备份边界 |

目录：

1. 集群模型：共享元数据，不共享消息
2. 集群与客户端：连接任意节点，路由到队列 leader
3. 流控：credit flow、资源告警与队列级背压
4. 网络分区：从 `net_ticktime` 到 Raft 多数派
5. 高可用：镜像队列的死亡与 quorum 的接管
6. 跨集群与跨机房：federation、shovel 与备份
7. 容量与部署：节点数、资源、连接与吞吐
8. 运维与排查：症状、命令与升级路径
9. 高频追问集
10. 参考资料
11. 附：一页速记

---

## 1. 集群模型：共享元数据，不共享消息

### 1.1 结论

RabbitMQ 集群是**一组共享元数据、但各自持有队列进程的 broker**，不是「把队列切成多副本的分布式队列系统」。官方表述最准确：

> "All data/state required for the operation of a RabbitMQ broker is replicated across all nodes. An exception to this are message queues, which by default reside on one node, though they are visible and reachable from all nodes."

这句话包含两个层次，必须分开记：

| 层次 | 复制方式 | 故障后的结果 |
| --- | --- | --- |
| 元数据（vhost、用户、权限、策略、参数、交换机、绑定、队列目录项） | Khepri / Raft，**每节点一份完整副本**，写要多数派 | 少数派侧不能改元数据；多数派侧照常 |
| 队列内容 | 取决于类型：classic **不复制**；quorum/stream 复制到**该队列自己的成员子集** | classic 所在节点挂 = 数据不可用；quorum 丢多数派 = 队列不可用 |

所以「3 节点集群 + 默认 classic 队列」在 HA 上等价于 3 个独立单机 broker——这是 4.x 生产环境的一号坑（4.4 classic-queues 文档明确：只要没有为虚拟主机覆盖默认队列类型，经典队列就是默认的队列类型；即不传 `x-queue-type` 建出的就是非复制的 classic）。

### 1.2 节点类型与角色：disc / ram 的终结

3.x 有 disc 与 ram 节点之分：ram 节点把元数据（用户、策略、队列定义、集群成员）只放内存，重启即丢，唯一价值是省一点元数据写盘 IO。**4.0 起 RAM 节点被移除**（2021-08-21 官方弃用公告列入 "Removal of RAM nodes"，替代方案是「磁盘节点 + 快速存储」），理由很直白：ram 节点重启丢全部元数据，放在高可用集群里反而制造数据丢失风险。

4.4 里所有节点都是 disc（`cluster_status` 只打印 `Disk Nodes`）；「角色」不再是存储介质，而是**运行时角色**——谁持有某个队列的 leader、启用了哪些插件（management / federation / shovel / stream）、谁的 listener 对外开放；4.4 新增的**节点标签**（`node_tags.<key> = <value>`）是 AZ-aware 放置的载体（5.5），不是存储类型。

### 1.3 Erlang cookie 与节点命名

集群成员间走 Erlang 分布式协议，认证靠 cookie——本质是共享密钥，不是 TLS 证书。

| 项目 | 事实 |
| --- | --- |
| 内容 | 最长 255 个字母数字字符 |
| 位置 | 服务端 `/var/lib/rabbitmq/.erlang.cookie`；CLI 读 `$HOME/.erlang.cookie`（每个用户各一份，含 root） |
| 权限 | 仅属主可读（`600`） |
| 容器 / K8s | `RABBITMQ_ERLANG_COOKIE` 注入；K8s 下必须写进 StatefulSet Pod 模板 |
| 生成 | 缺失时 VM 启动随机生成——官方明确只适合开发环境，生产应在部署阶段统一注入 |
| 不推荐 | `-setcookie` 启动参数、`--erlang-cookie` 覆盖，官方称为「最不安全的选项」 |

节点名 = 前缀 + 主机名（默认前缀 `rabbit`，如 `rabbit@node1`）。同机多节点必须改前缀；用 FQDN 需 `RABBITMQ_USE_LONGNAME=true`，且**每个节点都要能解析所有对端主机名**——这是「集群加不进去」的第一大原因。排障命令：`rabbitmq-diagnostics erlang_cookie_sources`（打印生效用户、home、cookie 路径、权限、是否被环境变量或命令行覆盖）。

### 1.4 集群的组成方式

| 方式 | 做法 | 适用 |
| --- | --- | --- |
| 配置文件静态成员 | `cluster_formation.peer_discovery_backend = classic_config` + `nodes.N = rabbit@hostN` | 小规模固定拓扑 |
| DNS 发现 | `peer_discovery_backend = dns` | 有稳定 DNS 的云环境 |
| AWS / K8s / Consul / etcd 插件 | 各自 `peer_discovery_backend` | 生产推荐，节点可弹性伸缩 |
| 手工 `rabbitmqctl join_cluster rabbit@node1` | 加入目标节点所在集群 | 官方称「严格限于本地开发、测试或特定恢复场景」，手工加入「极易出现人为错误与竞态」 |

版本细节：**4.1 起**加入集群不再需要 `stop_app → reset → start_app`，`join_cluster` 自行完成必要准备（文档仍有旧段落残留）。加入是**破坏性**的：节点不能既保留原数据又加入另一个集群，跨集群迁移只能走 blue/green 或备份恢复。移除节点：`rabbitmqctl forget_cluster_node rabbit@node3`（可对离线节点执行）；被移除节点回到独立状态需 `stop_app → reset → start_app`，`reset` 会删掉它的成员信息、用户、vhost 与全部节点数据。

端口清单（排障与防火墙必背）：

| 端口 | 用途 |
| --- | --- |
| 4369 | epmd，Erlang 端口映射守护 |
| 25672 | Erlang 分布式（节点间通信，默认 = AMQP 端口 + 20000） |
| 35672–35682 | CLI 工具的 Erlang 分布式客户端端口 |
| 5672 / 5671 / 15672 | AMQP / AMQPS / management HTTP API |
| 6000–6500 | stream 复制端口 |

### 1.5 哪些是集群级，哪些是节点级

| 对象 | 范围 | 说明 |
| --- | --- | --- |
| vhost、用户、权限 | 集群级 | 任一节点创建，全集群可见；`reset` 删除 |
| 策略、运行时参数 | 集群级 | 策略决定队列参数；参数承载 federation upstream 等 |
| 交换机、绑定 | 集群级 | 声明即复制；**路由在每个节点本地执行**，不跨节点查表 |
| 队列「目录项」 | 集群级 | 名字、参数、所属节点/成员列表 |
| 队列内容 | **队列级**（不是集群级） | classic 在一个节点；quorum/stream 在成员子集 |
| 插件启用状态 | 节点级 | 每节点各自 `rabbitmq-plugins enable`；federation/shovel 要求所有节点启用 |
| 指标 / 统计 | 节点级 | 各节点自采；`cluster_status` 与 HTTP API 是「扇出 + 汇总」 |
| 连接 / channel / consumer | 节点级 | 归属于客户端连上的节点，节点挂则连接断 |

这张表解释一个高频误解：**「队列在集群随处可见」指目录项可见，不是消息可见**。客户端连 A 也能消费 B 上的队列，是因为 A 把请求转发给 B（2.2），不是因为 A 有副本。

### 1.6 元数据层：Khepri 与「声明也要付 RTT」

4.x 的元数据存储是 **Khepri**，与 quorum queue、stream 一样基于 Raft：

- **4.2.0 起**新部署默认使用 Khepri；**4.3 起 Khepri 是唯一支持的元数据存储**，Mnesia 被移除；
- 4.1 及更早创建的集群升级时必须显式开启特性开关：`rabbitmqctl enable_feature_flag khepri_db`（要求所有节点在线、集群健康）。

| 属性 | 含义 | 运维后果 |
| --- | --- | --- |
| 每节点一副本 | Khepri 在「每个已连接节点」上都有副本 | 不存在「元数据不在本节点」的分区场景 |
| 写要多数派 | 声明队列/交换机/绑定、建用户、改策略都是 Raft 写 | 少数派侧**无法声明拓扑**；声明延迟 = 多数派 RTT + fsync |
| 读默认走本地缓存 | 最终一致读，各节点都能服务 | 少数派侧仍能读元数据（可能陈旧） |
| 部分操作线性化读 | 需强一致的读走 leader | leader 选举窗口内暂停 |
| 启动要多数派 | 集群重启需多数节点在线才能选出 Khepri leader | K8s 滚动重启必须用 `Parallel` 策略，否则可能死锁 |

**边界**：集群的「一致性」只到元数据层。Khepri 保证所有节点对拓扑的看法最终一致且写入线性化，但**不复制消息**。面试说「RabbitMQ 集群是强一致的」必须补一句「指元数据，不是队列内容」。

### 1.7 队列进程到底在哪

| 类型 | 成员位置 | 谁负责写 | 节点故障的影响 |
| --- | --- | --- | --- |
| classic | **仅一个节点**（声明时所在节点，`client-local` 默认） | 该节点队列进程 | 节点挂 = 队列及其消息不可用 |
| quorum | 3 个（默认）成员，每节点最多一个 | leader 接收，复制给 followers，多数派 fsync 后确认 | 丢少数派不影响；丢多数派 = 队列不可用 |
| stream | 默认声明时「每个配置节点一个副本」，可用 `x-initial-cluster-size` 限制 | leader（primary writer）写入并复制 | 丢多数派 = 不可写；消费者可从存活副本读已复制数据 |

文档对 leader 的定义值得抄下来：

> "Every queue and stream in RabbitMQ has a primary replica (in case of classic queues, it is the only replica). That replica is called *the leader*. Publishes go through the leader then replicate to followers, to guarantee FIFO ordering."

即**classic 队列也有 leader——就是它自己**。这解释了为什么 queue leader locator 对 classic 也生效（决定队列落在哪个节点）。

### 1.8 边界与实践

- 集群不是「加节点就变快」：classic 队列吞吐仍受单节点限制，加节点只增加可放置队列数与连接容量；也不是「加节点就更可靠」——不复制内容的队列，节点故障就是数据不可用；
- 集群要求**低延迟全互联**：Erlang 分布式是全网状连接，跨机房组集群会把每次元数据写、每次 quorum 复制都变成跨 WAN 往返（6.2）；节点应保持**同一大版本 Erlang**（混用 25 与 26 可能破坏节点间协议）；
- 新集群第一件事：`default_queue_type = quorum`，或建 vhost 时 `--default-queue-type quorum`，否则默认拿到不复制的 classic；
- 追问：**「RabbitMQ 集群与 Kafka 集群的本质区别？」**——Kafka 的复制单位是分区，所有分区共享一套 controller/ISR；RabbitMQ 的复制单位是**每个队列各自一个 Raft 组**，成员与多数派可以不同，集群级只有元数据统一复制。这决定了 RabbitMQ 的故障是「按队列」而非「按分区」爆炸的。

---

## 2. 集群与客户端：连接任意节点，路由到队列 leader

### 2.1 结论

客户端可连任意节点，**但消息最终必须到达队列 leader 所在节点**。连接节点不是 leader 时，broker 内部通过 Erlang 分布式把请求转发一次——这是集群内跳数，客户端不可见。

### 2.2 路由机制

```mermaid
flowchart LR
    P["Publisher<br/>连接到 node A"] -->|AMQP publish| A["node A<br/>connection / channel 进程"]
    A -->|"本地路由（绑定表是元数据副本）"| R{"目标队列 leader 在哪？"}
    R -->|"就在 A"| QA["queue 进程（leader）"]
    R -->|"在 node B"| B["node B<br/>queue 进程（leader）"]
    QA -->|"Raft / 镜像复制"| C1["node C<br/>follower"]
    B -->|"Raft / 镜像复制"| C2["node C<br/>follower"]
    B -.->|"publisher confirm 原路返回"| A
    A -.->|"basic.ack"| P
```

三个要点：

- **绑定表在本地**：交换机与绑定是元数据，每节点一副本，路由决策不跨节点查询；
- **转发只发生一次**：A→B 走 Erlang 分布式，不再经 AMQP 协议栈；
- **confirm 要等复制**：quorum 的 `basic.ack` 要等多数派写入并 fsync，发布延迟 ≈ 客户端→A + A→B + B 的多数派复制。官方原文：「publisher confirms pay RTT to nearest other replica plus disk write time」「None of this can be tuned away」。

### 2.3 连接故障与重连

| 场景 | 客户端看到 | 服务端发生 |
| --- | --- | --- |
| 连接节点崩溃 | TCP 断开，按 hosts 列表重连其它节点 | 该节点的连接/channel/consumer 消失；未 ack 消息回队列 |
| 队列 leader 迁移 | 连接不受影响（除非正连着旧 leader 且它挂了） | 新 leader 接管，未确认投递重放（至少一次） |
| 网络分区 | 少数派侧客户端可能「连着但收不到投递」 | 无 leader 时投递暂停（4.5） |

工程要点：客户端必须配**多个 host**（`setHosts` / URI 列表）；开启**自动恢复**（Java 客户端默认 topologoy recovery + automatic recovery，重连后重建 topology 与 consumer）；重连风暴是真实风险（大量客户端同时重连会打满新节点 acceptor 与元数据写），用退避 + 连接数上限治理；**不要假设「连上 A 只影响 A 的队列」**——A 上的 consumer 消费的是 B 上的队列，A 挂后这些 consumer 要在别处重建。

### 2.4 queue leader locator：队列落在哪

| 入口 | 名称 | 优先级 |
| --- | --- | --- |
| 策略（推荐） | `queue-leader-locator` | 高 |
| 配置文件（推荐） | `queue_leader_locator` | 中 |
| 队列参数 | `x-queue-leader-locator`（文档不推荐） | 最高 |

4.x 只有两个有效值：

| 值 | 行为 | 适用 |
| --- | --- | --- |
| `client-local`（默认） | 选声明客户端所连的节点 | 声明连接分布均匀时最省一次转发 |
| `balanced` | 总队列数 < 1000 选 leader 最少的节点；≥ 1000 随机 | 声明连接集中（如运维脚本），避免 leader 全挤一台 |

**旧名字必须纠正**：`queue-master-locator`（策略）、`x-queue-master-locator`（参数）、`queue_master_locator`（配置）已废弃；旧值 `min-masters`、`random` 在 4.x 被**内部映射为 `balanced`**。面试答「min-masters / least-leaders」在 4.x 是过时口径。

一个易忽略的约束：对 quorum 与 stream，locator 只是**建议**——文档原文「选中的节点会放一个副本，但不一定是 leader」，因为 leader 最终由 Raft 选举产生，成员放置另有逻辑（5.5）。

### 2.5 边界与代价

- `client-local` 的代价是**leader 热点**：所有生产连接都经同一入口（负载均衡只挂一个 VIP）时，队列 leader 全落这一台，发布全部多一跳；
- 修法是「连接分散 + `balanced` + `rabbitmq-queues rebalance quorum`」三件套，但 `rebalance` **只迁 leader，不迁成员**——它平衡写路径，不改变副本布局；
- 4.4 的 Tanzu 版提供「按流量自动迁移 quorum leader」的插件（按各节点 ingress 字节数周期性转移，带 warm-up、冷却与限速），开源版没有，别在自建方案里假设它存在。

---

## 3. 流控：credit flow、资源告警与队列级背压

### 3.1 结论

RabbitMQ 的「流控」不是一个机制，而是**三层独立的背压**，触发条件、可见信号、处置方式完全不同：

| 层 | 触发者 | 可见信号 | 影响范围 | 是否可配 |
| --- | --- | --- | --- | --- |
| ① credit flow（连接级） | 下游进程（队列/通道）跟不上 | 连接状态 `flow`，客户端写入变慢 | 单条连接/通道 | 无配置项，自动 |
| ② 资源告警（节点级→集群级） | 内存超 `vm_memory_high_watermark` 或磁盘低于 `disk_free_limit` | `blocked` / `blocking`，`connection.blocked` 通知 | **整个集群的发布连接** | 水位可配 |
| ③ 队列级背压（队列类型内部） | quorum 的 Raft 未确认窗口、磁盘 fsync | 该队列发布速率下降，`quorum_status` 可见 | 单个队列 | 少量参数 |

排查「卡住了」的第一步，就是判断落在哪一层。三层混为一谈会得出完全错误的结论（比如把 credit flow 当「消费慢」，加消费者毫无效果）。

### 3.2 credit flow：不需要配置的自动刹车

**结论**：发布速度快过 broker 内部处理速度时，RabbitMQ 通过「信用（credit）」逐级回收，最终让发布连接变慢；官方明确「No configuration is required」。

**机制**：

1. 发布路径上每个进程（connection reader → channel → queue）都有有限信用额度，向下游投递消耗信用；
2. 下游处理完（入队/落盘）后归还信用；信用耗尽时上游暂停读取该连接 socket；
3. 效果逐级向上传播——官方原文：「Channels, queues and other parts of the system can apply flow control that eventually propagates back to publishing connections.」
4. 客户端侧表现为「网络带宽好像变低了」；AMQP 0-9-1 上服务端还可发 `channel.flow{active=false}` 通知暂停；`rabbitmqctl` / management UI / HTTP API 里连接状态显示 `flow`，含义是「每秒在 blocking 与 unblocking 间切换多次」。

**边界**：credit flow 是**逐连接**的，不做全局公平（一条连接被压住，另一条仍可发布）；它只在 broker 内部处理不过来时出现——broker 处理得过来但消费者慢，触发的是队列积压而非 `flow`；它**不是错误**，客户端不应断连重试（重试只会更糟），官方口径是「对客户端而言应无明显差异」。看到大面积 `flow`，先看谁在拖后腿：queue 进程（磁盘慢、quorum fsync 慢）还是 channel 上的 confirm 窗口；源码锚点是 `rabbit_limiter`（信用记账与阻塞队列）与 `rabbit_reader`（连接读循环）。

### 3.3 内存告警与磁盘告警

| 项目 | 内存（`vm_memory_high_watermark`） | 磁盘（`disk_free_limit`） |
| --- | --- | --- |
| 默认 | 相对 `0.6`，即可用 RAM 的 60%（3.x 长期默认 0.4） | 绝对 **50 MB**（数据库所在分区） |
| 配置形式 | `relative` / `absolute`（`1024MiB`、`4Gi`）；绝对限制大于实际 RAM 时取较小者 | `absolute`（推荐，如 `1GB`）优先于 `relative` |
| 容器建议 | **必须用绝对值**（节点不一定识别 cgroup 限制） | 建议提到与内存同量级 |
| 检查 | 内存监控进程周期检查 | 至少每 10 秒一次，越接近越频繁（最密每秒 10 次） |
| 触发后 | 阻塞全部发布连接 | 阻塞全部发布，并**阻止内存消息换出到磁盘** |
| 范围 | 集群级：一节点告警，全集群阻塞 | 集群级，同上 |
| 其他 | 设 `0` 可全局停写；`set_vm_memory_high_watermark` 仅本次运行有效；这是限流点，**不是内存硬上限** | 50 MB 是危险默认值，压力下 10 秒内可能写满磁盘 |

内存统计口径：`vm_memory_calculation_strategy`（默认 `rss`）、`total_memory_available_override_value`；启动日志的 `Memory high watermark set to ... of ... total` 是核对基线最快的方式。

### 3.4 告警触发后到底发生什么

结论：**只阻塞「发布」连接，不阻塞「消费」连接**；阻塞是 TCP 背压式暂停读取，不是协议错误。

| 行为 | 细节 |
| --- | --- |
| 连接状态 | `blocked`（已尝试发布，被暂停）与 `blocking`（尚未发布，可继续） |
| 消费者 | 「Connections that only consume are not blocked by resource alarms; deliveries to them continue as usual.」 |
| 心跳 | 告警期间**连接心跳监测被停用**（避免把被阻塞连接误判为死连接） |
| 客户端通知 | 支持 `connection.blocked` 扩展的客户端会收到通知，可暂停业务写入、打日志、告警 |
| 发布结果 | 通过 TCP 背压最终表现为超时或失败；**必须用 publisher confirms 判断哪些消息真的被处理** |
| 恢复 | 内存靠消费+ack 释放、磁盘靠清理/扩容；告警清除后自动恢复 |
| 共享连接的坑 | 同一连接上既有生产又有消费 channel 时，「只阻塞生产者」必然不精确；生产与消费应用**不同连接** |

### 3.5 paging：classic 队列的换出

3.x 语义（4.x 文档已不再提，属历史机制）：第二道更低阈值 `vm_memory_high_watermark_paging_ratio`（3.x 默认 **0.5**）意味着「达到 watermark × 0.5 就开始把队列内容换出到磁盘」——watermark=0.4、ratio=0.5 时，RAM 用量到 20% 就 paging。对今天的影响：4.x 的 classic queue 已改为「消息默认不常驻内存」，该键不再作为调优项；面试被问时按 3.x 口径答 0.5，并补一句「4.x 已不适用，quorum/stream 也不适用」——quorum **从不把消息留在内存**（只有约 32 字节/条索引），stream 同理。

### 3.6 quorum 队列的流控：Raft 日志与磁盘

quorum 的背压来自 Raft 本身，三个关键参数（4.4 文档，`quorum_queue.*` 命名空间自 4.3 起可用；老资料里的 `raft.wal_max_size_bytes` 等 `raft.*` 存储键属早期写法，**不要与新键混用**）：

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `rabbit.quorum_commands_soft_limit` | **32** | 单 channel 允许的「未确认命令」上限，超过即进入 flow；多生产者写同一队列时默认值兼顾吞吐与稳定，单生产者场景可上调 |
| `quorum_queue.wal_max_size_bytes` | **512 MB** | 预写日志上限；达到后刷成 segment 文件并释放内存表 |
| `quorum_queue.segment_max_size_bytes` | **64 MB** | Raft 日志段大小；段是压缩/回收的基本单位 |

机制链：发布 → leader append 到 WAL（内存表 + 磁盘）→ 复制给 followers → 多数派 fsync → confirm；WAL 达上限 → 刷成 segment → 内存表释放（**这是内存占用锯齿形的来源**）；segment 在消费者 ack 后逐步压缩回收（4.3 起 Ra v3 的 minor/major compaction，乱序 ack 也能回收）；若 follower 磁盘慢，多数派确认被最慢者拖住 → 发布延迟上升 → channel 达到 `quorum_commands_soft_limit` → 进入 flow。

**内存规划公式（官方）**：节点至少分配 **3 倍有效 WAL 上限**的内存，高吞吐系统以 **4 倍**起步。默认 512 MB WAL 意味着单节点建议 1.5~2 GB 仅用于 WAL 缓冲，再加每队列索引（≥32 B/条，约 1 MB / 3 万条）。

### 3.7 怎么判断「卡住了」是流控而不是消费慢

| 现象 | 判据（命令/字段） | 结论 |
| --- | --- | --- |
| 连接状态 `flow`，写入慢但不断 | `rabbitmqctl list_connections name state` | credit flow：broker 内部处理不过来（磁盘/队列进程） |
| `mem_alarm` / `disk_free_alarm` 为 true | `rabbitmq-diagnostics alarms`、`rabbitmqctl status` | 资源告警：所有发布被阻塞，查磁盘与内存 |
| 客户端报 `connection.blocked` | 客户端回调 + 上述命令 | 资源告警（不是 credit flow） |
| `messages_ready` 不涨、publish rate 掉、CPU 不高 | `rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers` | 大概率 fsync/磁盘瓶颈或 quorum 多数派慢 |
| `messages_ready` 持续涨、`messages_unacknowledged` 高 | 同上 | 消费慢或 prefetch 太小，**不是** broker 流控 |
| quorum 队列 `quorum_status` 无 leader | `rabbitmq-queues quorum_status <queue>` | 多数派丢失或分区（第 4、8 章） |
| 单队列发布延迟高、其它队列正常 | `quorum_status` 看各成员状态 | 某个 follower 磁盘慢，拖住多数派确认 |

经验口径：**流控是「入口被压」，消费慢是「出口不畅」**。前者信号在 connection/queue 进程与告警上，后者信号在 ready/unacked 与 consumer 利用率上。三层流控还可能同时出现：磁盘告警会同时「阻止 paging」，让内存更快撞上 watermark，形成连锁；告警没有滞回（在阈值附近震荡会反复 blocked/unblocked），业务侧要能容忍。

---

## 4. 网络分区：从 `net_ticktime` 到 Raft 多数派

### 4.1 结论

4.x 处理分区的方式与 3.x **根本不同**：4.3 起分区处理策略被整体移除，`cluster_partition_handling` 等旧配置键仍被接受但**没有任何效果**，应从配置中删除。原因是 Mnesia 被移除、所有复制组件（Khepri、quorum queue、stream）都基于 Raft——Raft 本身就用「多数派」定义了分区下谁可以继续工作。

一句话：**4.x 的分区不是「策略问题」，而是「多数派问题」**。多数派侧继续服务（可能经历一次选主），少数派侧的复制队列不可用、元数据不可写，恢复后自动追赶。

### 4.2 Erlang 分布式的心跳与 `net_ticktime`

| 项目 | 事实 |
| --- | --- |
| 机制 | 节点间周期性交换 net tick；正常情况下每个 `net_ticktime` 窗口内交换 4 次 |
| 默认值 | **60 秒** |
| 判死条件 | 在 `net_ticktime`（±25%）内未收到对端任何通信，即认为节点 down，日志打印 `node ... down: net_tick_timeout` |
| 调低 | 检测更快，但**虚假分区风险上升** |
| 调高 | 更能容忍短抖动，但故障发现变慢；所有节点必须一致 |
| 4.x 官方建议 | 「**Do not lower `net_ticktime`**」——Raft 自适应失败检测器已能更快发现不可用，调低只会增加误判 |

Raft 组件（Khepri/quorum/stream）用**自适应失败检测器**（aten 库），与 net tick 是两套机制：检测器默认每 5 秒轮询一次（`raft.adaptive_failure_detector.poll_interval`，示例注释写「默认 5000 ms」），调大能把静默故障发现时间拉长到约 2 倍轮询间隔。排障信号：同一队列反复出现 `detected a new leader ... in term N` 而节点并未重启。因此检测是双层的——节点级 net tick（默认 60s 量级）+ 复制组件级 Raft 失败检测器（秒级），quorum 的 leader 切换通常比 Erlang 判定节点 down 更早发生。

### 4.3 怎么确认发生了分区

| 证据 | 命令/位置 |
| --- | --- |
| 节点不可达 | `rabbitmq-diagnostics cluster_status` 的 running nodes 列表缺节点 |
| Raft 选主日志 | 节点日志中的 leader election 记录 |
| 某队列 leader/followers 状态 | `rabbitmq-queues quorum_status <queue>`（4.4 起带 AZ 列） |
| 某 stream 的 leader/replicas | `rabbitmq-streams stream_status <stream>` |
| 下线是否会丢多数派 | `rabbitmq-diagnostics check_if_node_is_quorum_critical` |

最后一条是**变更前必跑检查**：滚动升级、缩容、换盘前跑一次，能避免「为了维护停一台，结果把某队列的多数派停没了」。

### 4.4 3.x 的三种模式（历史对照，4.3 起已移除）

面试仍高频问「pause_minority / autoheal / ignore 怎么选」，标准答法是「先说明这是 3.x 口径，4.x 已由 Raft 接管」。

| 模式 | 行为 | 后果 | 代价 |
| --- | --- | --- | --- |
| `ignore`（3.x 默认） | 不处理，两侧各自继续 | 两侧都可能认为自己是完整集群；镜像队列可能在少数派侧被提升，恢复时丢消息/分叉 | 需外部自动化兜底，数据风险最高 |
| `pause_minority` | 少数派侧节点**暂停**（关闭连接、停止服务），恢复后重新加入 | 避免脑裂写入；多数派侧正常服务 | 少数派侧业务中断；要求奇数规模、能判定多数派；2 节点不适用 |
| `autoheal` | 恢复时以「连接数最多」一侧为胜者，**重启另一侧并丢弃其状态** | 自动收敛，无需人工 | 被重启一侧的队列状态（含消息）丢失；恢复期间停机 |

`pause_minority` 长期被视为「配合 quorum 的正确选择」，但它解决的问题（防止少数派继续写）在 4.x 已由 Raft 从根上解决：少数派**没有 leader，写不进去**，不需要策略来「暂停」。

### 4.5 quorum 队列在分区下的行为

```mermaid
sequenceDiagram
    participant P as Publisher（连 node C）
    participant A as node A（原 leader）
    participant B as node B（follower）
    participant C as node C（follower，少数派侧）
    Note over A,B: 分区：{A,B} | {C}
    A->>B: AppendEntries（复制日志）
    B-->>A: 多数派确认
    A-->>P: 若 P 在多数派侧，confirm 正常
    Note over C: C 侧无 leader：<br/>publish 保留或超时/被 nack<br/>deliveries 暂停
    A--xB: 网络中断
    Note over A,B: 多数派侧重新选主（term+1）
    B->>B: 成为新 leader
    Note over C: C 恢复连接后向新 leader 追赶日志<br/>追赶完成前不能被选为 leader
```

具体语义（官方 4.4 分区文档）：

| 场景 | 行为 |
| --- | --- |
| leader 所在节点失联 | 多数派侧触发选主；**无 leader 窗口内写操作被拒绝**，在途 publisher confirm 可能收到 `basic.nack`；通常几秒恢复 |
| 发布到少数派侧 | 多数情况下消息被**保留**，新 leader 选出后转发；confirm 延迟到达或被 nack，应用可选择重发 |
| 消费到少数派侧 | 「deliveries always go through the leader」，无 leader 窗口内**没有新投递**；`basic.consume` / `basic.get` 阻塞到选出 leader 或客户端超时 |
| 已投递未 ack | 重新入队并由新 leader 重投——**可能重复**（至少一次语义） |
| follower 失联 | 多数派侧读写正常；少数派侧 quorum 投递暂停，Khepri 仍可本地读缓存，stream 仍可读已复制数据 |
| 非成员节点失联 | 只影响容量，不影响任何队列的数据安全；连在该节点的客户端需重连 |
| 消费者所在节点失联（队列成员健康） | quorum 等 `consumer_disconnected_timeout`（默认 **60000 ms**）后才把该消费者的消息放回队列 |

**这张表就是「quorum 在分区下多数派侧可用、少数派侧不可用」的完整展开**。面试至少要说清三件事：写被拒/延迟、投递暂停、未 ack 重投。

### 4.6 Khepri 在分区下的变化

| 能力 | 分区期间表现 |
| --- | --- |
| 元数据读（默认路径） | 各节点读**本地缓存**，少数派侧也能读，可能陈旧 |
| 元数据线性化读 | 走 Raft leader，leader 选举期间**暂停** |
| 元数据写（声明队列/交换机/绑定、建用户、改策略） | 需要多数派；少数派侧**失败或超时** |
| 集群成员变更 | 需要多数派；少数派侧 `forget_cluster_node` 不生效 |
| 恢复 | 自动重连 → 向 leader 拉缺失日志 → 追平前不能被选为 leader |
| `force_boot` | **不支持**（Khepri 要求多数派）；恢复手段是元数据存储故障恢复流程或移除节点 |

对运维的直接含义：**分区期间不要在少数派侧做任何拓扑变更**，会失败；也不要指望 `force_boot` 单机拉起整个集群。

### 4.7 边界与追问

- Raft 保证**不会双写**（少数派没有 leader），代价是少数派**完全不可用**——这是 CP 选择，不是 bug；
- 2 节点集群在任何分区下都没有多数派，**没有任何容错价值**（多节点只增加容量）；4 节点容忍 1 台，且只有多数派恰在同一侧时才容忍分区——偶数节点收益为零；
- 分区恢复的追赶期，回归节点「应被视为暂时不可用」，数据量大时追赶可能很久；
- 追问：**「4.x 还需要配 pause_minority 吗？」**——不需要，配了也没效果（4.3 起键被接受但忽略），升级时应从配置删除，避免误导后来人。

---

## 5. 高可用：镜像队列的死亡与 quorum 的接管

### 5.1 结论

4.x 只有两种「复制」数据结构：**quorum queue**（队列语义）与 **stream**（日志语义）。经典镜像队列在 4.0 被彻底移除；非复制的 classic queue 仍支持，但它不是 HA 方案。

### 5.2 经典镜像队列：原理与死因

**原理（3.x）**：一个队列有一个 master 与若干 mirror，分布在不同节点；mirror 组成 GM（guaranteed multicast）组，由组 leader 保证投递顺序一致；新 mirror 加入需**全量同步**（把队列现有内容整体传过去），同步期间队列阻塞；发布确认要等所有 mirror 落盘，消费与 ack 也要广播给所有 mirror。

**死因**（「为什么移除」的标准答案，四条缺一不可）：

| 死因 | 具体表现 |
| --- | --- |
| 过早确认导致丢数据 | 官方原文：「Certain failure scenarios can result in mirrored queues confirming messages too early, potentially resulting in a data loss.」——master 与 mirror 状态机在故障窗口内可能不一致，confirm 已发出但数据只在将要消失的一侧 |
| 分区下丢数据/分叉 | 少数派侧可能提升未同步 mirror，恢复时只能丢一侧；`autoheal` 的重启直接丢弃一侧状态 |
| 全量同步阻塞 | 新 mirror 加入要全量拷贝，同步期间队列不可用，扩容/恢复时间随队列长度线性增长 |
| 维护成本与语义模糊 | 失败语义难以推理（官方原话「difficult to provide comprehensible guarantees and clear failure handling semantics」），吞吐与延迟不如 Raft 稳定 |

4.0 的迁移路径只有两条：**blue/green 部署**，或同一 vhost 内新建 quorum 队列 + 用 shovel 把旧队列排空。队列类型**不可原地修改**，「改个 policy 就迁移」不存在。

### 5.3 quorum queue：每个队列一个 Raft 组

**结论**：quorum queue 是「持久化 + 复制 + FIFO」的队列，复制与选主全部由 Raft 负责；所有状态变更先到 leader，再复制给 followers，多数派写入并 fsync 后才对发布者确认。

| 性质 | 说明 |
| --- | --- |
| 确认条件 | 多数派成员写入**并 fsync**；这是它比 stream 更强的地方（stream 不 fsync） |
| 数据安全边界 | 多数派未永久失效时，**已被 confirm 的消息不会丢**；未 confirm 的不保证 |
| 失败恢复 | follower 重启后从断点续传（增量），不需全量同步，不影响 leader 可用性 |
| 成员管理 | 初始成员声明时确定，**默认不随集群加节点自动扩张**；扩缩容要显式 `add_member` / `delete_member` / `grow` / `shrink`，或启用 CMR（`target-group-size`）按目标成员数自动收敛 |
| 重启加速 | 4.0 起引入 checkpoint，重启只读最近 checkpoint + 之后日志（官方示例：千万级消息队列从约 30 秒降到不到 1 秒） |
| 磁盘回收 | 4.3 起 Ra v3 日志压缩支持乱序 ack、长保留、不同 ack 速率下的回收（minor + major compaction） |

### 5.4 leader 选举：Raft 的多数派投票

```mermaid
flowchart TD
    T["follower 在 election timeout 内<br/>未收到 leader 心跳"] --> C["转为 candidate<br/>term + 1，投自己一票"]
    C --> RV["向其它成员发 RequestVote<br/>（携带最后日志索引与 term）"]
    RV --> V{"获得多数派投票？"}
    V -->|"是（含自己）"| L["成为 leader<br/>开始 AppendEntries"]
    V -->|"否 / 超时"| T
    L --> H["周期性心跳维持权威"]
    H -->|"心跳超时"| T
    L --> R["多数派 fsync 后<br/>推进 commit index"]
    R --> A["对发布者发 confirm"]
```

两个「不会发生」的事，正是 Raft 相对镜像队列的价值：**不会选出数据更少的 leader**（RequestVote 拒绝日志不够新的 candidate，已 commit 数据不会因选主丢失）；**不会两边同时写**（少数派凑不齐多数票，无 leader 期间写被拒绝）。选举代价：无 leader 窗口通常「几秒」（官方：「Start to finish, this usually takes a few seconds, depending on node and network load」），期间发布被拒/延迟、投递暂停、未 ack 重投。

### 5.5 成员放置：默认、亲和与 4.4 的 AZ-aware

**默认放置**：声明时「最多 3 个成员，每个节点一个」（集群小于 3 节点按实际节点数），成员不会落在同一节点。

| 入口 | 名称 | 说明 |
| --- | --- | --- |
| 队列参数 | `x-quorum-initial-group-size` | 声明时指定初始成员数，须 >0 且 ≤ 集群节点数，实际下限 3 |
| 配置 | `rabbit.quorum_cluster_size` | 默认 **3**，可被队列参数覆盖 |
| CMR（持续成员协调） | `x-quorum-target-group-size` / `target-group-size` 策略 | 目标成员数，节点增减后自动收敛 |

（旧示例 `quorum_queue.initial_cluster_size = 3` 属历史配置名，新部署以 `rabbit.quorum_cluster_size` 为准。）

**4.4 的 AZ-aware 放置**（4.4 核心新特性）：7 节点集群分布在 3 个 AZ（3/2/2），3 成员队列可能把 2 个成员放进同一 AZ；该 AZ 故障就丢多数派——集群跨了 3 个 AZ，队列却没有。解法是节点打标签、队列按标签值均匀铺开：

```ini
# 每个节点的 rabbitmq.conf（az 的值因节点而异）
node_tags.az = az1
# 全局开启：用名为 az 的标签做放置
quorum_queue.member_placement_tag = az
```

三个入口与优先级（策略 > 队列参数 > 配置文件；运维策略 > 用户策略）：

| 入口 | 名称 |
| --- | --- |
| 策略 / 运维策略 | `member-placement-tag` |
| 队列参数 | `x-member-placement-tag` |
| 配置文件 | `quorum_queue.member_placement_tag` |

行为与陷阱：3 个 AZ（3/2/2）下每个 3 成员队列恰好一 AZ 一个成员，单 AZ 故障仍有 2 成员在线；**声明客户端所在节点不一定是成员**（与默认放置不同）；集群里没有任何节点带该标签时日志告警并回退默认放置；未打标签的节点被视为「单独一组」，可能被当成第四个 zone；`queue-leader-locator` 仍决定谁是 leader（`client-local` 下若客户端节点不是成员，会被 `balanced` 选出的节点替代）；标签是通用的，`dc`、`rack` 都可以，本质是「故障域」。

### 5.6 stream 的副本

| 项目 | 事实 |
| --- | --- |
| 复制因子 | 声明 `x-queue-type=stream` 时**默认在每个配置节点放一个副本**；可用 `x-initial-cluster-size` 限制初始副本数 |
| 成员管理 | 显式：`rabbitmq-streams add_replica / delete_replica / stream_status / restart_stream` |
| 写入 | 单一 primary writer（leader），复制到 replicas；confirm 在「复制到多数派」后发出 |
| 持久性 | 数据总是落盘，但**不主动 fsync**，依赖 OS 刷页缓存——弱于 quorum（后者 confirm 前 fsync） |
| 读取 | 非破坏性：任意副本可被多个消费者重复读，支持重放与偏移量 |
| 保留与扩展 | `max-age`（如 `7D`）+ `max-length-bytes`，按 segment 粒度回收；super streams（3.11+）把大 stream 分成多个分区 stream：`rabbitmq-streams add_super_stream invoices --partitions 3` |
| 不适用 | 无 TTL/DLX/优先级/排他；不响应内存告警（几乎不用内存） |

### 5.7 三种结构对比

| 维度 | classic | quorum | stream |
| --- | --- | --- | --- |
| 复制 | 无 | Raft，默认 3 成员 | Raft，默认每节点一个副本 |
| 确认前 fsync | 否 | **是** | 否 |
| 消费语义 | 破坏性 | 破坏性 | 非破坏性（可重放） |
| 顺序 | 单队列有序 | 单队列有序（全部经 leader） | 分区内有序 |
| 消息常驻内存 | 否（4.x） | 否（仅索引） | 否（页缓存） |
| 排他 / 临时队列 | 支持 | **不支持** | 不支持 |
| 全局 QoS | 支持 | **不支持** | **不支持** |
| 优先级 / TTL / DLX | 支持 | 支持（`reject-publish-dlx` 不支持） | 都不支持 |
| 百万级积压 | 不推荐 | 不推荐（500 万以上建议 stream） | 适合 |
| 典型用途 | 临时/高 churn/RPC 回复 | 订单、支付等不可丢的工作队列 | 扇出、重放、大积压、埋点 |

### 5.8 边界与追问

- **quorum 能容忍几个节点挂**：成员数 n，容忍 ⌊(n−1)/2⌋。3→1；5→2；**2→0**；4 与 3 一样只容忍 1，纯浪费；
- **不要超过 7 个成员**：官方「仲裁队列节点规模大于 5 时性能明显下降，不建议在 7 个以上节点运行」；
- quorum 延迟由**最慢的多数派成员**决定，跨 AZ 时 confirm 延迟 = 到最近副本 RTT + fsync；成员磁盘占用是**每成员一份完整数据**，3 成员 = 3 倍磁盘；
- 超过约 5000 个 quorum 队列时，官方建议审视拓扑，考虑用 classic/stream 替换一部分。

---

## 6. 跨集群与跨机房：federation、shovel 与备份

### 6.1 结论

**不要跨 WAN 组集群**。跨机房/跨地域的正确工具是 federation（松耦合、按需复制）与 shovel（单向搬运），它们用 AMQP 客户端连接工作，天生容忍断链，不要求低延迟全互联。

### 6.2 跨机房的延迟预算

| 节点间延迟 | 评价 |
| --- | --- |
| < 1 ms | 局域网，推荐部署模型 |
| 1–10 ms | 同地域跨 AZ 的典型值，默认配置即可工作 |
| 10–100 ms | 跨数据中心/跨地域「可行」 |
| > 100 ms 或有丢包 | **不建议组集群**，改用 shovel 或 federation |

同页拓扑建议：**两个数据中心不提供站点级容灾**（任一边整体故障，另一边只是「另一半」）；**三个数据中心是实践下限**（3 节点 1/1/1，或 5 节点 2/2/1）；跨站点组集群成本是刚性的——每次 publisher confirm 要付「到最近其它副本 RTT + 磁盘写」，每次元数据操作也付一次 RTT，「None of this can be tuned away」；跨站点要开节点间 TLS，并监控节点间通信缓冲区。

多机房拓扑三选一：**同地域跨 AZ 单集群**（3 节点 3 AZ + quorum + 4.4 AZ-aware，运维最简单、RPO=0）；**多集群 + federation**（松耦合、可双向、最终一致，可能重复）；**多集群 + shovel**（可控、适合一次性迁移，多一跳）。**不要**做跨地域单集群：一次 confirm 变成跨洋 RTT，一次元数据写也要跨洋，Khepri 的多数派会把整个集群的可用性绑在最远那条链路上。

### 6.3 federation：异步、松耦合、按需

**机制**：在「不属于同一集群」的 broker 之间复制或搬运消息。两种形态：

| 形态 | 行为 |
| --- | --- |
| exchange federation | 上游交换机的消息被「重放」到下游交换机，再路由到本地队列（本质是上游挂一个内部队列 + 下游拉取） |
| queue federation | 本地消费者从上游队列取消息，**仅当上游没有本地消费者时**；形成跨集群的「逻辑队列」，让消息流向有消费者的地方 |

核心参数（`federation-upstream` 参数）：

| 参数 | 默认 | 含义 |
| --- | --- | --- |
| `prefetch-count` | **1000** | 链路上未 ack 的最大投递数；调大提吞吐、增内存 |
| `ack-mode` | **`on-confirm`** | 下游确认后才向上游 ack（最慢、最安全）；另有 `on-publish`（可能丢）、`no-ack`（最快、可能丢） |
| `max-hops` | **1**（仅 exchange federation） | 消息最多经过几条链路；默认**不传递**，A→B→C 不会把 A 的消息带到 C |
| `expires` | `none` | 断链后上游内部队列的保留时长 |
| `queue-type` | `classic` | 上游内部队列类型，可设 `quorum`（3.13.1+） |
| `reconnect-delay` | 1 秒 | 重连间隔 |

设计性质：**完全异步**（官方「assumes that connections between clusters will fail from time to time」），不产生可用性耦合——上游挂了，下游照常服务本地消息；上下游可以是不同版本、不同用户/vhost、不同规模的集群；不要求 O(n²) 全互联；链接失败会无限重试，但「失败率过高（默认大约每几秒一次）」「源队列/交换机不存在」「策略变更导致链接不再需要」时会放弃。

### 6.4 shovel：单向搬运的「写得很好的客户端」

**机制**：一个 core 插件，从源（通常是队列）消费，再发布到目的（可以是交换机）。它「behaves like a well-written client application」：连源、消费、重发，两端都用 ack/confirm 保证不丢。

| 项目 | 事实 |
| --- | --- |
| 方向 | 永远单向 |
| 协议 | 支持 AMQP 0-9-1 与 AMQP 1.0，源与目的可不同协议 |
| 类型 | 静态（advanced.config，改动要重启）vs **动态**（运行时参数，推荐） |
| ack 语义 | 三档：「收到即 ack」「重发后 ack」「目的端 confirm 后 ack」；生产用最后一档 |
| 4.2 新增 | `local` shovel：不走 AMQP，用内部 API 直接读写本地队列，无连接、无 TLS |
| 运行位置 | 不一定在源或目的集群，任意节点均可 |
| 关键参数 | `src-uri`、`src-queue`、`dest-uri`、`dest-queue`、`src-protocol`、`dest-protocol` |
| 已知坑 | AMQP 1.0 目的端拒收的消息会**被丢弃**（0-9-1 与 local 会重新入队） |

### 6.5 federation vs shovel：怎么选

| 维度 | queue federation | shovel |
| --- | --- | --- |
| 触发条件 | **仅当上游无本地消费者**时搬 | **无条件**搬 |
| 方向 | 可双向/多向 | 单向 |
| 拓扑要求 | 上下游需存在同名队列（或显式指定） | 只需源队列存在，目的可自动声明 |
| 典型场景 | 多地「就近消费」、双向灾备、把消息推向消费者所在机房 | 迁移/排空队列、跨版本跨产品搬运、单向汇聚、一次性搬迁 |
| 失败语义 | 断链期间消息留在上游（直到 `expires`） | 断链期间消息留在源队列（消费未 ack） |

一句话选型：**「消息跟着消费者走」用 federation；「把消息从 A 搬到 B」用 shovel**。镜像队列迁移到 quorum 的排空、跨集群迁移、跨协议桥接，都是 shovel 的活。

### 6.6 备份与恢复

| 对象 | 方法 | 边界 |
| --- | --- | --- |
| 元数据（vhost、用户、权限、交换机、队列定义、绑定、策略、参数） | **导出定义为 JSON**（`export_definitions` / `import_definitions`），官方称推荐备份方式 | 不含消息；可从任一节点导出，结果一致 |
| 消息（classic / quorum / stream） | **必须停节点**，复制数据目录（`msg_stores`、`quorum`、`stream` 子目录） | 运行中备份会产生不一致快照；恢复要求节点名与备份来源完全一致 |
| 整个数据目录 | 停机复制 | 恢复了定义后，未知 vhost/队列的消息不会被加载，甚至可能被删除 |
| quorum 集群 | 建议**整集群停机**一段时间 | 逐台停可能让队列累积重复项；快速停掉多数节点会让队列不可用并丢少量最近发布的消息 |

版本约束：3.8.0 起磁盘备份只能恢复到**节点名完全相同**的节点；使用 quorum/stream 时**不支持节点重命名**。跨机房灾备更现实的做法是独立备用集群 + federation/shovel 复制，而不是搬数据目录。Khepri 方面：4.4 的 backup 文档**没有**提供 Khepri 专用备份命令，仍以 definitions 导出为准；元数据存储的故障恢复另有专页（`metadata-store/failure-recovery`）。

### 6.7 边界与追问

- federation/shovel 都是**至少一次**：断链重连、confirm 超时重发都会产生重复，消费端必须幂等；
- federation 的 `max-hops=1` 意味着「链式转发」默认不成立，多级拓扑要显式调大并接受重复风险；
- shovel 吞吐受单链接 prefetch 与网络限制，搬大数据量要并行多个 shovel；
- 追问：**「federation 和集群复制有什么区别？」**——集群复制是同步、强一致、共享元数据与故障域的；federation 是异步、最终一致、彼此独立故障域。前者解决「同一系统内高可用」，后者解决「多个系统间数据流动」。

---

## 7. 容量与部署：节点数、资源、连接与吞吐

### 7.1 节点数与故障域

| 节点数 | 容忍故障 | 容忍分区 | 评价 |
| --- | --- | --- | --- |
| 1 | 0 | 不适用 | 仅开发 |
| 2 | 0 | **否** | 无 HA 价值，quorum 也无法工作 |
| 3 | 1 | 是 | **生产基线**：Khepri、quorum、stream 的最小可用拓扑 |
| 4 | 1 | 多数派同侧才行 | 与 3 等价但更贵 |
| 5 | 2 | 是 | 更高可用，quorum 可配 5 成员，复制成本上升 |
| 7 | 3 | 是 | 官方上限附近，quorum 性能已明显下降 |
| > 7 | — | — | 不建议承载 quorum 队列 |

**奇数原则**只对「多数派」有意义：偶数节点的第 N 台不增加任何容错能力。

### 7.2 资源规划

| 资源 | 规划口径 | 依据 |
| --- | --- | --- |
| 内存 | watermark（默认 60%）之上留 OS 余量；quorum 另需 **3~4 倍 WAL**（默认 512 MB）；每队列索引 ≥32 B/条（约 1 MB / 3 万条） | quorum 资源页 |
| 磁盘 | quorum：**每成员一份完整数据** + WAL + segment；stream：按 retention；`disk_free_limit` 不要用 50 MB | disk alarm 页 |
| 磁盘类型 | quorum/stream 都是 fsync/顺序写密集，NVMe 或本地 SSD 明显优于网络盘 | 「use the fastest disks possible」 |
| 文件句柄 | 连接、channel、队列、日志文件都占 FD；接近上限时**拒绝新连接** | alarms 文档 |
| Erlang 进程 | 每连接/队列/consumer 都是进程；大量短连接/高 churn 队列推高进程数与 atom 表压力 | 队列名会变成 atom，官方提示高 churn 风险 |
| CPU | quorum 的 Raft、TLS、压缩都吃 CPU；4 核是生产清单起点 | production checklist |

### 7.3 单队列吞吐与水平扩展

| 类型 | 量级（厂商口径，非普适） | 扩展方式 |
| --- | --- | --- |
| classic | 单队列约 10 万 msg/s | 多队列 + 多节点（每队列独占一个节点） |
| quorum | 厂商基准约 8 万 msg/s（单队列基准、通常按小消息测，官方未标消息大小；含复制与 fsync）；官方 3.13 迁移口径是「3 节点 / 1 KB / 约 3 万条/秒」 | 多队列；**不要**靠加成员提吞吐（成员越多越慢） |
| stream | 受磁盘与消息大小影响大 | super streams 分区 + 多消费者 |

**关键判断**：RabbitMQ 的扩展单位是**队列**，不是「队列内的分片」。单队列吞吐有天花板，突破方式是「拆队列」（按业务 key 拆成 N 个队列，或 stream 的 super stream 分区），而不是加副本或加节点。**口径提醒**：8 万/s 是官方对比文章的单一队列基准（未限定消息大小与客户端形态），3 万/s 是 3 节点 + 1 KB 消息的迁移文档口径，两者测的不是同一件事，不是互相矛盾；生产容量必须按自己的消息大小、publisher confirms 与消费 ack 实测。

### 7.4 连接数、TLS 与心跳

| 项目 | 要点 |
| --- | --- |
| 连接数上限与 churn | 受 FD、内存、Erlang 进程数共同约束；单节点数万连接可行，但要调 `ulimit -n` 与内核参数；短连接 + 自动恢复会造成重连风暴与元数据抖动，用连接池与长连接治理 |
| channel 复用 | 一个连接可开多个 channel，但 channel 不是并发单元（同一 channel 上的发布串行）；生产/消费分连接、分 channel |
| TLS 开销 | 握手 CPU + 每连接内存；节点间 TLS 在跨 AZ/DC 时建议开启；TLS 会让转发退化为用户态加解密（与 Kafka 的 SSL 破坏零拷贝同理） |
| 心跳 | 客户端 heartbeat 用于发现半开连接；**资源告警期间服务端停用心跳监测**，不要据此判断连接健康 |

### 7.5 部署检查清单

- [ ] 集群 ≥ 3 节点、奇数、跨 3 个故障域，节点间延迟 < 10 ms；所有节点启用相同插件，management 不对外暴露；
- [ ] `default_queue_type = quorum`（或按 vhost 设置），确认没有客户端硬编码 `x-queue-type: classic`；
- [ ] `vm_memory_high_watermark.absolute`（容器必须绝对值），`disk_free_limit.absolute` ≥ 内存量级；
- [ ] quorum 配 `x-delivery-limit`（4.0 起默认 20）与死信目标；跨 AZ 时按 4.4 配 `node_tags` + `member_placement_tag`；
- [ ] 变更/下线前执行 `check_if_node_is_quorum_critical`（一次性检查，不是持续指标）；持续监控队列 leader 分布、`flow`/`blocked` 连接数与磁盘水位；
- [ ] definitions 定期导出；消息备份走停机流程或独立灾备集群。

**边界**：容量规划不能只看平均值——quorum 延迟由最慢多数派决定，P99 磁盘延迟比平均吞吐更重要；「加节点」不会自动均衡已有 quorum 队列（默认成员固定，启用 CMR 才按目标收敛），也不会自动迁移 leader（要 `rebalance`）；stream 副本显式管理，新节点不会自动承载已有副本。

---

## 8. 运维与排查：症状、命令与升级路径

### 8.1 排查总图

| 症状 | 先跑什么 | 判据与下一步 |
| --- | --- | --- |
| 发布卡住/超时 | `rabbitmq-diagnostics alarms`、`rabbitmqctl list_connections name state` | 有告警→查内存/磁盘；大量 `flow`→查队列进程与磁盘；都正常→查网络与 confirm |
| 队列「没有消费者在收」 | `rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers` | consumers=0→消费端问题；ready 涨而 consumers>0→消费慢/prefetch |
| quorum 队列完全不可用 | `rabbitmq-queues quorum_status <q>` | 无 leader 且成员不足多数派→恢复节点或删成员重建 |
| 集群看不到某节点 | `cluster_status`、节点日志 | 查 net tick、DNS、cookie、25672 端口 |
| leader 频繁切换 | 日志 `detected a new leader ... in term N` | 查网络抖动、慢磁盘、失败检测器轮询间隔 |
| 集群加不进节点 | 8.6 清单 | cookie / 主机名解析 / 版本 / 端口 / Khepri 多数派 |

### 8.2 分区恢复步骤

1. **先确认哪侧是多数派**：`cluster_status` 看可达节点数；对关键队列 `quorum_status` 看是否有 leader；
2. **不要**在少数派侧做拓扑变更（会失败），也不要尝试 `force_boot`（Khepri 不支持）；
3. 恢复网络后节点自动重连并**增量追赶**；追赶期间不能被选为 leader，数据量大时应把回归节点视为「暂时不可用」；
4. 永久失联（机器报废）时在多数派侧 `forget_cluster_node` 移除并补成员；事后用 `check_if_node_is_quorum_critical` 与业务对账核对是否有未 confirm 的消息丢失。

### 8.3 quorum 队列不可用（多数派丢失）

- **判据**：`quorum_status` 显示成员在线数 < ⌈n/2⌉，无 leader，publish 全部失败/超时；
- **可恢复**：把失联成员拉回来（数据还在，增量追赶即可）；
- **不可恢复**（例如 3 成员永久丢 2）：官方口径是队列永久不可用，**只能强制删除重建**——已 confirm 的消息若只存在于丢失的两个成员上，就是真丢了；
- **预防**：3 成员跨 3 个故障域（4.4 AZ-aware）、把 `check_if_node_is_quorum_critical` 纳入发布前检查、不要为省磁盘把成员数降到 2。

### 8.4 leader 频繁迁移

| 原因 | 证据 | 处置 |
| --- | --- | --- |
| 网络抖动/跨 AZ 延迟毛刺 | 选主日志与网络监控对齐 | 修网络；必要时调大 `raft.adaptive_failure_detector.poll_interval`（代价是发现变慢） |
| 磁盘 fsync 慢 | `quorum_status` 成员状态反复变化；iostat | 换盘/降载；检查是否与其它 IO 密集服务混部 |
| 节点被反复重启（OOM、探针误杀） | 节点 uptime 短、K8s 事件 | 修 readiness/liveness 探针；Khepri 集群重启用 `Parallel` 策略 |
| 人为 `rebalance` 过频 | 操作记录 | 设冷却时间，按流量而非直觉迁移 |

### 8.5 流控导致的发布阻塞

处置顺序（从便宜到贵）：① 确认是**告警**还是 **credit flow**（3.7 表）；② 告警→扩磁盘/加内存，或消费积压释放内存，临时可 `set_vm_memory_high_watermark`（仅本次运行有效）；③ credit flow→定位慢队列（quorum 看 follower 磁盘、classic 看队列进程），**不要**靠加消费者解决；④ 业务侧接入 `connection.blocked` 回调，阻塞时暂停拉取上游、降级非核心流量；⑤ 长期靠缩短队列（`max-length`）、拆分热点队列、把大积压迁到 stream。

### 8.6 集群加入失败

| 检查项 | 命令/证据 |
| --- | --- |
| cookie 一致 | `rabbitmq-diagnostics erlang_cookie_sources`；常见错误「Authentication failed (rejected by the remote node), please check the Erlang cookie」 |
| 主机名可解析 | 每节点 `getent hosts` 对端 FQDN；容器里 CoreDNS 缓存 5–10 秒，注意启动顺序 |
| 节点名唯一 | 同机多节点必须不同前缀 |
| 端口可达 | 4369、25672（及 CLI 的 35672–35682） |
| 版本/Erlang 兼容 | 同一大版本 Erlang；4.x 全为 disc 节点 |
| Khepri 多数派 | 集群重启时多数节点必须在线，否则起不来；`force_boot` 不可用 |
| 目标节点已有数据 | 加入是破坏性的，必须先 `reset`（4.1 起 `join_cluster` 会做必要准备，但仍不能保留原数据） |

### 8.7 Khepri 迁移与升级问题

- **4.1 及更早创建的集群**升级到 4.3+ 前必须开启 `khepri_db`：要求**所有节点在线、集群健康**，不能有节点停机；
- 迁移**并行**进行，但资源消耗大，收尾阶段会短暂暂停其它活动——安排在低峰；
- 迁移失败会自动回滚到 Mnesia 并继续服务（不是「迁移一半卡死」）；
- 4.3 起 Mnesia 被移除，分区处理策略随之移除；`cluster_partition_handling`、`cluster_partition_handling.pause_if_all_down.*` 等键仍被接受但**无任何效果**，应从配置删除；
- 已知 Khepri 问题有专页（`metadata-store/known-issues`），升级前过一遍。

### 8.8 3.x → 4.x 的镜像队列升级路径

1. **先查**：`rabbitmq-diagnostics check_if_cluster_has_classic_queue_mirroring_policy`、`rabbitmq-diagnostics list_policies_with_classic_queue_mirroring`，确认哪些策略在启用镜像；
2. **迁移**（队列类型不可改，只能新建）：**blue/green**（新集群建 quorum、切流量、旧集群排空下线），或**同 vhost 内迁移**（新建 quorum → 绑定同一交换机/加 binding → shovel 排空旧队列 → 切消费者 → 删旧队列）；
3. **升级前**：RAM 节点替换为 disc（4.0 移除 ram）、移除 transient 队列依赖、移除全局 QoS、确认没有依赖 `ha-mode` 的策略；
4. **升级 4.3+**：先完成 Khepri 迁移（8.7）；
5. **升级后**：`default_queue_type = quorum`，用 `check_if_node_is_quorum_critical` 校验滚动升级顺序。

### 8.9 命令速查

| 目的 | 命令 |
| --- | --- |
| 集群状态 | `rabbitmqctl cluster_status` |
| 告警 | `rabbitmq-diagnostics alarms` |
| 节点健康 | `rabbitmq-diagnostics status` / `ping` |
| 连接流控状态 | `rabbitmqctl list_connections name state` |
| 队列积压 | `rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers` |
| quorum 状态 / 均衡 | `rabbitmq-queues quorum_status <q>` / `rabbitmq-queues rebalance quorum` |
| 成员增删 | `rabbitmq-queues add_member / delete_member / grow / shrink` |
| 下线安全检查 | `rabbitmq-diagnostics check_if_node_is_quorum_critical` |
| 移除节点 | `rabbitmqctl forget_cluster_node rabbit@node` |
| 开启 Khepri / 导出定义 | `rabbitmqctl enable_feature_flag khepri_db` / `rabbitmqctl export_definitions /tmp/defs.json` |

---

## 9. 高频追问集

**Q1：RabbitMQ 集群是哪种一致性？**
分层答：元数据层（Khepri/Raft）是**线性化写 + 多数派**的强一致；队列内容层取决于类型——classic 不复制（无一致性可言），quorum 是**每队列一个 Raft 组**的强一致（多数派 fsync 后确认），stream 是复制但不等 fsync。只说「RabbitMQ 集群强一致」是把元数据当成了消息。

**Q2：网络分区怎么办？**
4.x 不配策略：分区处理策略在 4.3 被移除，`cluster_partition_handling` 等键仍被接受但无任何效果（应从配置删除）。Raft 保证多数派侧选主继续服务、少数派侧不可写不可投递，恢复后自动增量追赶。3.x 才谈 `pause_minority`（停少数派防脑裂）、`autoheal`（合并时重启并丢弃一侧）、`ignore`（不处理）。

**Q3：镜像队列为什么被移除？**
四个理由：故障窗口内**过早 confirm 导致丢数据**；分区下提升未同步 mirror、`autoheal` 直接丢一侧；新 mirror 全量同步阻塞队列；失败语义难以推理且维护成本高。替代是 quorum（数据安全、语义清晰）与 stream（重放/大积压）。

**Q4：quorum 队列能容忍几个节点挂？**
n 个成员容忍 ⌊(n−1)/2⌋：3→1、5→2、2→0、4→1。默认 3 成员，所以默认只能挂 1 台；挂到多数派就永久不可用，只能重建。注意「集群 5 节点」≠「队列 5 成员」——默认成员上限仍是 3。

**Q5：federation 和 shovel 的区别？**
federation 是**条件触发**（queue federation 仅在上游无本地消费者时搬）、可双向、异步松耦合，适合「消息跟着消费者走」；shovel 是**无条件单向**搬运（consume-republish），适合迁移/排空/跨协议桥接。两者都是至少一次，都要幂等消费。

**Q6：内存告警后生产者会怎样？**
所有节点的**发布连接**被阻塞（`blocked`），消费不受影响；心跳监测暂停；支持 `connection.blocked` 的客户端会收到通知；发布最终超时/失败，必须用 publisher confirms 判断结果。内存靠消费 ack 释放，告警清除后自动恢复。

**Q7：3 节点集群挂 1 台，队列还在吗？**
看类型：quorum/stream 在（多数派 2/3 在线，选主后继续）；classic 若队列在那台上就不可用，且没有自动接管——集群只保证「目录项」还在，消息不在。

**Q8：客户端连 A，队列 leader 在 B，发布怎么走？**
A 本地路由（绑定表是元数据副本）后经 Erlang 分布式转发给 B 的队列进程；B 完成复制（quorum 要多数派 fsync）后 confirm 原路返回。客户端只看到一次 publish，但延迟包含两跳；优化手段是连接分散 + `balanced` + `rebalance`。

**Q9：集群能跨机房吗？**
同地域跨 AZ（1–10 ms）可以，配 3 节点 1/1/1 + quorum 3 成员 + 4.4 AZ-aware；跨地域（>100 ms 或丢包）不建议，改用 federation/shovel。两个 DC 不构成站点容灾，三个 DC 才是实践下限。

**Q10：Khepri 和 Mnesia 差在哪？**
Khepri 是 Raft 元数据存储：每节点一副本、写要多数派、支持快照与增量追赶、启动要多数派、`force_boot` 不支持；Mnesia 是 Erlang 自带分布式 DB，分区处理靠 `cluster_partition_handling` 这类策略。4.2 新集群默认 Khepri，4.3 唯一支持。

**Q11：quorum 吞吐为什么低？怎么扩？**
每次发布要「leader append + 复制 + 多数派 fsync + confirm」，延迟由最慢的多数派成员决定，成员越多越慢。扩展靠**拆队列**（多队列并行、super stream 分区），不是加成员或加节点。

**Q12：集群加节点后队列会自动均衡吗？**
默认不会。quorum 成员在声明时确定，新增集群节点不会被自动纳入成员——**只有启用 CMR（`x-quorum-target-group-size` / `target-group-size`）后，成员数才会按目标值自动收敛**。`rabbitmq-queues rebalance` 只迁 leader，不迁成员；未启用 CMR 时要均衡副本得 `add_member`/`delete_member` 手动调整。

**Q13：4.x 还有 RAM 节点吗？**
没有。RAM 节点在 4.0 被移除（重启丢元数据、制造数据丢失风险），所有节点都是 disc；「角色」体现为队列 leader 分布与插件，而不是存储介质。

**Q14：RabbitMQ 怎么备份？**
元数据用 definitions 导出/导入（JSON，可从任一节点导，不含消息）；消息必须停节点后复制数据目录（`msg_stores`/`quorum`/`stream`），恢复要求节点名一致；quorum 集群建议整集群停机备份，跨机房灾备更现实的是独立集群 + federation/shovel。

**Q15：为什么 2 节点集群没有 HA 价值？**
多数派是 ⌈n/2⌉：2 节点要 2 个在线才算多数派，挂任何一台都没有多数派，quorum/Khepri/stream 全部停摆，且无法容忍任何分区。要 HA 至少 3 节点。

---

## 10. 参考资料

官方文档（4.4 版本线）：

- 集群与元数据：[Clustering](https://www.rabbitmq.com/docs/clustering)、[Cluster Formation](https://www.rabbitmq.com/docs/cluster-formation)、[Net Tick Time](https://www.rabbitmq.com/docs/nettick)、[Metadata Store (Khepri)](https://www.rabbitmq.com/docs/metadata-store)、[How to Enable Khepri](https://www.rabbitmq.com/docs/metadata-store/how-to-enable-khepri)
- 流控与告警：[Flow Control](https://www.rabbitmq.com/docs/flow-control)、[Resource Alarms](https://www.rabbitmq.com/docs/alarms)、[Memory Alarms](https://www.rabbitmq.com/docs/memory)、[Disk Alarms](https://www.rabbitmq.com/docs/disk-alarms)、[Connection Blocked](https://www.rabbitmq.com/docs/connection-blocked)
- 分区与复制队列：[Clustering and Network Partitions](https://www.rabbitmq.com/docs/partitions)、[Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues)、[Streams](https://www.rabbitmq.com/docs/streams)
- 跨集群：[Federation](https://www.rabbitmq.com/docs/federation)、[Federation Reference](https://www.rabbitmq.com/docs/federation-reference)、[Shovel](https://www.rabbitmq.com/docs/shovel)
- 运维与版本：[Backup and Restore](https://www.rabbitmq.com/docs/backup)、[Definitions](https://www.rabbitmq.com/docs/definitions)、[Production Checklist](https://www.rabbitmq.com/docs/production-checklist)、[4.4 Highlights](https://www.rabbitmq.com/blog/2026/10/20/rabbitmq-4.4-release)、[4.0 Deprecation Announcements](https://www.rabbitmq.com/blog/2021/08/21/4.0-deprecation-announcements)、[3.13 Classic Queue Mirroring（历史）](https://www.rabbitmq.com/docs/3.13/ha)

源码锚点（模块级；函数签名与行号未逐行核对）：

| 模块 | 位置 | 本文对应机制 |
| --- | --- | --- |
| `rabbit_limiter` / `rabbit_reader` | `deps/rabbit/src/rabbit_limiter.erl`、`rabbit_reader.erl` | credit flow 的信用记账、阻塞/唤醒发布进程；连接读循环与 `flow` 状态来源 |
| `rabbit_vm_memory_monitor` | `deps/rabbit/src/rabbit_vm_memory_monitor.erl` | 内存水位计算、mem_alarm 触发 |
| `rabbit_disk_monitor` | `deps/rabbit/src/rabbit_disk_monitor.erl` | 可用磁盘检测、阈值自适应检查频率 |
| `rabbit_alarm` | `deps/rabbit/src/rabbit_alarm.erl` | 告警聚合与集群广播（一个节点告警→全集群阻塞） |
| `rabbit_node_monitor` / `rabbit_partition_detection` | `deps/rabbit/src/` | 节点上下线、net tick 超时、分区检测与恢复 |
| `rabbit_quorum_queue` | `deps/rabbit/src/rabbit_quorum_queue.erl` | quorum 声明、成员管理、leader 相关 API |
| `rabbit_queue_type` / `rabbit_amqqueue` / `rabbit_classic_queue` | `deps/rabbit/src/` | 队列类型分派、leader 定位、classic 单节点队列进程 |
| `rabbit_stream_queue` / `rabbit_stream_coordinator` | `deps/rabbit/src/` | stream 的 leader/replica 与成员管理 |
| `rabbit_federation_exchange_link` / `rabbit_federation_queue_link` | `deps/rabbitmq_federation/src/` | federation 链接、prefetch、ack-mode |
| `rabbit_shovel_worker` / `rabbit_shovel_dynamic_worker` | `deps/rabbitmq_shovel/src/` | shovel 的消费-重发循环与 ack 语义 |
| `rabbit_db_*` / `khepri` | `deps/rabbit/src/`、`deps/khepri` | 元数据读写路径与 Raft 实现 |

**未核实项**（引用前请二次确认）：

1. `vm_memory_high_watermark_paging_ratio`：3.x 默认 0.5（3.13 配置文档与社区口径一致），但 4.4 文档已不提该键，**4.x 是否仍生效未核实**，本文按「历史机制」处理；内存检查间隔同理（3.x `memory_monitor_interval` 默认 2500 ms，4.x 未核实）；
2. shovel 的 `ack-mode` 取值集合与默认值：4.4 shovel 页只描述三种 ack 时机、未列枚举名，本文按 `on-confirm`（默认）/`on-publish`/`no-ack` 叙述，建议对照 shovel reference 页；
3. Erlang 进程上限 262144：ERTS 常见默认值，未对 4.4 运行时配置核实（「默认队列类型是 classic」已由 4.4 classic-queues 文档核实；但该页未出现 `default_queue_type` 键名，键名以 vhost/队列文档为准）；
4. `forget_cluster_node` 在 4.3+ 是否自动移除该节点上的 quorum/stream 成员：未在官方文档核实，稳妥做法是先用 `rabbitmq-queues delete_member` 显式摘除；
5. 吞吐数字：classic ~10 万、quorum ~8 万 msg/s 来自官方对比文章（未限定消息大小与客户端形态）；3 节点 / 1 KB 约 3 万条/秒来自 3.13 迁移文档，两者口径不同、不是矛盾，均只作量级参考；
6. 源码锚点：模块路径与职责基于 rabbitmq-server 仓库结构，**函数级实现未逐行阅读**；4.x 部分逻辑已迁入 `rabbit_quorum_queue` 与 `khepri`，阅读时以 `main` 分支为准。

---

## 11. 附：一页速记

| 层 | 一句话记住 |
| --- | --- |
| 集群 | 共享元数据 + 各自持有队列；元数据走 Khepri/Raft（每节点副本、写要多数派），消息不走集群复制；4.x 无 RAM 节点（4.0 移除），Khepri 4.2 默认 / 4.3 唯一，启动要多数派，`force_boot` 不支持。 |
| 客户端 | 可连任意节点，请求最终到队列 leader，跨节点多一跳；`queue-leader-locator` 只有 `client-local`（默认）/`balanced`，旧值 `min-masters`/`random` 已映射为 `balanced`，对 quorum/stream 只是建议。 |
| 流控 | 三层：credit flow（连接级、自动、状态 `flow`）→ 资源告警（内存 0.6 / 磁盘 50MB、集群级、只阻塞发布）→ 队列级（quorum 32 条命令窗口、WAL 512MB）；告警时消费不受影响、心跳暂停、发 `connection.blocked`，必须用 confirms 判断结果。 |
| 分区 | 4.x 由 Raft 处理：分区策略 4.3 起被移除，`cluster_partition_handling` 键仍被接受但无任何效果；`net_ticktime` 默认 60s 且不要调低；多数派侧选主继续，少数派侧不可写无投递，恢复后增量追赶且不能被选为 leader；Khepri 少数派侧仍可本地缓存读。 |
| 高可用 | 镜像队列 4.0 移除；quorum = 每队列一个 Raft 组，默认 3 成员，多数派 fsync 后确认，n 成员容忍 ⌊(n−1)/2⌋（2 节点 0、4 节点 1）；4.4 AZ-aware 按 `node_tags` 铺成员；stream 默认每节点副本、confirm 复制多数派但**不 fsync**，super streams 分区扩展。 |
| 跨机房 | 延迟 <1ms LAN、1–10ms 跨 AZ、10–100ms 可行、>100ms 不要组集群，三个 DC 是容灾下限；federation 条件触发可双向、shovel 无条件单向，都是至少一次；备份靠 definitions + 停机复制消息目录，恢复要求节点同名。 |
| 一句话 | 高可用不是「集群有几个节点」，而是「这个队列有几个成员、分布在几个故障域、多数派还在不在」——集群只保证看得见队列，quorum 才保证用得上。 |
