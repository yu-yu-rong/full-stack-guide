# RabbitMQ 交换机类型与路由机制

> 一句话概括：RabbitMQ 的路由不是「生产者选队列」，而是 **exchange 持有一张由 binding 构成的命名路由表**——消息到达 exchange 后，由 exchange 类型决定用哪套匹配算法（精确查索引、全量广播、trie 通配、逐绑定谓词扫描）算出目标队列集合，算不出来时再由 alternate exchange、`mandatory` 或静默丢弃三条出路收尾；把这张表设计对、把「路由不到」监控起来，比背四种类型的定义重要得多。

预计阅读时间：大约 70 分钟

所属主题：[RabbitMQ 常见面试题总结](summary.md)

版本基线：本文以 **RabbitMQ 4.4.x** 为基线（4.4.0 于 2026-10-20 发布），路由语义对照官方文档（`exchanges`、`amqp-concepts`、`ae`、`publishers`、`sender-selected`）核实；实现细节对照 GitHub `rabbitmq/rabbitmq-server` **main 分支与 `v4.4.0` 标签**的 `deps/rabbit/src/rabbit_exchange_type_{direct,fanout,topic,headers}.erl`、`rabbit_exchange.erl`、`rabbit_router.erl`、`rabbit_db_binding.erl`、`rabbit_db_topic_exchange.erl` 逐行核对。**与常见资料口径不同的一处**：topic binding key 的 `#` 数量上限（最多两个）是 **4.4.0 才引入**的（4.4.0 release notes 与 `?MAX_HASH_WILDCARDS` 双向确认），不是 4.0.x 的修复。未核实项在文末单列。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 RabbitMQ | 1.1~1.4、2.1、3.1、4.1~4.2、5.1、10 的前 4 题 | 四种 exchange 各自的匹配规则、binding 怎么写、默认交换机怎么用 |
| 中级 / 日常开发 | 1.5、2.2~2.4、4.3~4.5、5.2~5.5、6.1~6.2、8.1~8.4、9.1~9.3 | 路由索引与 trie、AE 与 mandatory 兜底、拓扑设计与排查 |
| 高级 / 准备面试 | 1.2、4.3、5.4、6.3~6.6、7 全章、9.4~9.6 | 源码级路由路径、复杂度、大扇出与绑定爆炸的代价 |
| 选型 / 架构 | 2.4、3.4、4.5、5.5、6.4~6.6、8.1、8.6、10 | 什么时候用哪种 exchange、什么场景该换 MQ、拓扑演进策略 |

目录：

1. 路由模型：exchange 是路由表，binding 是订阅规则
2. direct：精确匹配与绑定索引
3. fanout：忽略 routing key 的广播
4. topic：通配符与 trie
5. headers：按消息头匹配
6. 高级路由：AE、mandatory、DLX、一致性哈希与 modulus hash、E2E、federation
7. 路由性能与边界
8. 实践：拓扑设计与示例
9. 边界与排查
10. 高频追问集
11. 参考资料

附：一页速记

---

## 1. 路由模型：exchange 是路由表，binding 是订阅规则

### 1.1 结论

一条消息的投递路径是 **producer → exchange →（binding 匹配）→ 0..N 个队列 → consumer**。exchange 自己不存消息，只持有一张「绑定表」；binding 是**队列（或另一个 exchange）对某个 exchange 的订阅规则**，由「源 exchange + 目标（队列或 exchange）+ binding key + 可选参数」描述，而不是队列自身的属性。官方文档的原话是：exchange 声明时「不感知任何队列」，「一个刚声明的 exchange 就是一张空的命名路由表」。

### 1.2 一次 publish 的路由决策链

```mermaid
flowchart TD
    P["basic.publish(exchange, routingKey, mandatory, headers)"] --> EX{"exchange 存在?"}
    EX -->|否| E404["channel 级 404<br/>channel 被关闭"]
    EX -->|是| R["rabbit_exchange:route/3<br/>按 type 分派 route/3"]
    R --> TY["direct 查索引 / fanout 取全部<br/>topic 走 trie / headers 扫描绑定"]
    TY --> SET{"目标集合为空?"}
    SET -->|否| DD["按队列去重 → 逐队列入队"]
    SET -->|是| AE{"配置了 alternate-exchange?"}
    AE -->|"是"| R2["把 AE 加入同一次路由的工作队列<br/>（不重新发布消息）"]
    R2 --> R
    AE -->|否| M{"mandatory=true?"}
    M -->|是| RET["basic.return 退回发布者"]
    M -->|否| DROP["静默丢弃<br/>unroutable 指标 +1"]
```

三个容易被忽略的点：

- **路由与投递是两件事**：`rabbit_exchange:route/3` 只返回目标队列名列表（并去重），真正的入队、持久化、副本复制由队列侧完成。exchange 不复制消息体。
- **绑定查询是「按源」的**：所有实现都以 exchange 名为入口查该 exchange 的绑定，队列完全不知道谁给它发消息。
- **默认交换机是特例**：它不走绑定表，直接把 routing key 当队列名（1.4）；exchange/queue/channel 在 AMQP 模型中的位置见 [AMQP 模型与架构](amqp-model-and-architecture.md)。

### 1.3 绑定不是队列属性

| 维度 | 绑定（binding） | 队列属性 |
| --- | --- | --- |
| 归属 | 挂在**源 exchange** 上，是路由表的一行 | 属于队列自身 |
| 内容 | 源、目标、目标类型（queue/exchange）、binding key、arguments | durable、auto-delete、TTL、DLX 等 |
| 生命周期 | 队列删除时其入站绑定一并删除；exchange 删除时其出站绑定删除 | 由声明/删除队列决定 |
| 持久性 | 继承源与目标的持久性（durable + durable 才是全持久） | 队列自己的 durable 标志 |
| 语义 | 「这个队列订阅什么样的消息」 | 「这个队列自己怎么存、怎么过期」 |

由此推出的工程事实：

- 同一个队列可以绑到多个 exchange、用多个 binding key 订阅，**不需要改队列**；
- 两条绑定可以指向同一个队列（不同 key），路由结果要去重，否则一条消息会在同一队列入队两次；
- **绑定是半持久概念**：durable exchange + 非持久队列 = semi-durable binding；节点停止时这类绑定会随临时队列消失，重启后应用重连时并发重建可能造成绑定状态不一致（官方 exchanges 文档明确警告，并说明未来会移除 semi-durable/transient 绑定支持）。

### 1.4 默认交换机与预声明交换机

**默认交换机**（AMQP 0-9-1 中名字是空串 `""`）是一个**特殊的 direct exchange**：

- 永远存在、无需声明，且**不允许 bind/unbind**（对它的绑定操作直接报错）；
- 每个队列声明时，broker 自动把它以「队列名 = routing key」绑到默认交换机——发布到 `""` 且 routing key 为 `q.order.created`，消息就进 `q.order.created`。

源码里这不是查表，而是直接构造目标：`rabbit_exchange:route/3` 对默认交换机有专门子句，把 `mc:routing_keys(Message)` 里每个 key 直接变成 `{VHost, queue, Key}`，`lists:usort` 去重后返回（`rabbit_exchange.erl` 第 413~420 行）。所以「像直接发给队列」是**代码层面的约定**，不是真的绕过 exchange。

每个 vhost 还预声明一组 `amq.*` 交换机：`amq.direct`、`amq.fanout`、`amq.topic`、`amq.headers`（另有 `amq.match`）、用于日志/事件/追踪的 `amq.rabbitmq.log`、`amq.rabbitmq.event`、`amq.rabbitmq.trace`。**注意：它们不会自动绑定任何队列**——唯一自动建立的绑定是「默认交换机 → 每个队列」。常见误区「amq.* 交换机自动绑同名队列」不成立。

**边界**：默认交换机适合「点对点、按队列名投递」的简单场景；官方明确建议不要把它当普通 direct exchange 去设计拓扑（它不能建绑定，也无法挂 alternate exchange）。需要自定义拓扑时声明独立的 direct exchange。

### 1.5 一条消息可以有多个 routing key

RabbitMQ 的 sender-selected distribution 允许消息 headers 带 `CC` / `BCC`（字符串数组），路由时与 `basic.publish` 的 routing key **一起**参与匹配，`BCC` 投递前被删除。源码对应 `mc:routing_keys/1` 返回列表，四种 `route/3` 都逐个匹配——这也是 `direct.route/3` 先取 `Routes` 再查索引的原因。

**代价**：命中多个 key 会产生更多目的地，confirm 要等所有目标队列接受；`CC/BCC` 是 RabbitMQ 扩展，不可移植。排查「一个 key 为何投了多个队列」时要想到它。

---

## 2. direct：精确匹配与绑定索引

### 2.1 结论

direct exchange 用 **binding key 与消息 routing key 的字符串精确相等**做匹配（`"abc"` 只匹配 `"abc"`），支持多队列同 key 的扇出。它是四种类型里路由成本最低的之一：每个 routing key 一次哈希索引查找，O(1)。

### 2.2 机制：route/3 与绑定索引

`rabbit_exchange_type_direct.erl` 的 `route/3` 只有两行核心逻辑：

```erlang
route(#exchange{name = Name}, Msg, _Opts) ->
    Routes = mc:routing_keys(Msg),
    rabbit_db_binding:match_routing_key(Name, Routes).
```

`rabbit_router:match_routing_key/2` 是对 `rabbit_db_binding:match_routing_key/2` 的薄封装；后者在 4.2+ 的 Khepri 元数据存储下查 ETS 投影表 `rabbit_khepri_route_by_source_key`，键是 `{SrcName, RoutingKey}`，值是 `#index_route.destination`（目标列表）：

```erlang
match_routing_key(Src, RoutingKeys) ->
    lists:foldl(
      fun(RK, Acc) ->
              Dst = ets:lookup_element(
                      ?KHEPRI_ROUTE_BY_SOURCE_KEY_PROJECTION,
                      {Src, RK}, #index_route.destination),
              Dst ++ Acc
      catch _:_:_ -> Acc
      end, [], RoutingKeys).
```

所以：

- **绑定写入时就在维护索引**：`queue.bind(exchange, key)` 不是给队列加字段，而是在 `{exchange, key}` 这个桶里追加一个目标；解绑则从桶里删除；
- **路由是按 key 的 O(1) 查找**，与绑定总数基本无关（只与本次消息的 key 数量、该 key 下的目标数有关）；4.2+ 的 Khepri 后端走该投影，更早或 Mnesia 后端走索引表，语义不变；
- 同一 key 下多个队列 → 返回列表含多个目标 → **每个队列各入队一份**（逻辑上的扇出，不是共享一条队列记录）。

### 2.3 边界与代价

| 边界 | 说明 |
| --- | --- |
| 无通配 | `order.*` 只是普通字符串，不会匹配 `order.created`；需要模式匹配就用 topic |
| 大小写敏感 | `Order.Created` 与 `order.created` 是两个 key |
| 空 routing key | 合法，能匹配 binding key 为空的绑定（fanout 常用空 key，direct 也可以） |
| 长度 | routing key 是 AMQP shortstr，协议上限 255 字节（文档未专门强调，属协议字段约束） |
| 大量 key/绑定 | 单 key 查找仍是 O(1)，但绑定总量会推高内存与拓扑恢复时间（第 7 章） |

### 2.4 实践

direct 适合**「命令/任务类型」这种有限枚举**的路由：`task.email`、`task.sms`、`task.report`，每个队列订阅一个或多个精确 key。不要用它做层级路由（`order.cn.created` 这类），那是 topic 的职责；也不要用它做「按用户 ID 分片」（key 数量爆炸，且无法动态扩缩）。

```java
ch.exchangeDeclare("tasks.direct", BuiltinExchangeType.DIRECT, true);
ch.queueDeclare("q.mail.worker", true, false, false, null);
ch.queueDeclare("q.mail.audit",  true, false, false, null);
ch.queueBind("q.mail.worker", "tasks.direct", "task.email");
ch.queueBind("q.mail.audit",  "tasks.direct", "task.email"); // 同 key 两队列 → 各一份
```

---

## 3. fanout：忽略 routing key 的广播

### 3.1 结论

fanout 把消息投给**所有绑定到它的队列/stream/exchange**，routing key 被完全忽略。它的路由查找是最便宜的：一次「按源取全部目标」的查找，没有匹配计算。

### 3.2 机制

```erlang
route(#exchange{name = Name}, _Message, _Opts) ->
    rabbit_router:match_routing_key(Name, ['_']).
```

`['_']` 是 `match_routing_key/2` 的特殊标记，表示「不按 key 过滤」——直接取 `rabbit_khepri_route_by_source` 投影里该 exchange 的全部目标。绑定时的 binding key 虽然仍要传（AMQP 字段必填，通常传 `""`），但**不参与任何比较**。

### 3.3 边界与代价

- **无法选择性订阅**：绑上就全收。要「按类型过滤」只能在消费端过滤（浪费带宽）或换成 topic/direct。
- **路由便宜不等于投递便宜**：N 个队列就是 N 次入队；持久化队列各自写盘，quorum queue 各自复制，confirm 要等所有目标队列接受。**大扇出的成本在队列侧，不在 exchange 侧**。
- **绑定数量线性影响结果集**：fanout 的路由结果大小 = 绑定数，结果构造与后续入队都是 O(N)；与 `#` 绑定的 topic 语义等价，但 topic 还要走 trie，纯广播场景 fanout 更直接。

### 3.4 实践

典型用途：**缓存失效广播**（每个实例一个队列，收到就清本地缓存）、**配置/状态推送**、**多下游事件通知**（同一事件给搜索、推荐、审计各一份）。设计时先问「未来会不会需要按维度筛选」——一旦需要，fanout 就得改成 topic，且消费端过滤逻辑要迁移。

---

## 4. topic：通配符与 trie

### 4.1 结论

topic exchange 用**点分隔的词序列**做模式匹配：binding key 里的 `*` 匹配恰好一个词，`#` 匹配零个或多个词；消息的 routing key 只做字面词匹配，不做通配解释。它用**trie**（前缀树）组织绑定，路由成本与路由 key 的词数、分支因子相关，而不是与绑定总数线性相关。

### 4.2 匹配规则

| 模式 | 匹配 | 不匹配 | 原因 |
| --- | --- | --- | --- |
| `order.*.created` | `order.cn.created`、`order.us.created` | `order.created`、`order.cn.paid.created` | `*` 恰好一个词 |
| `order.#` | `order`、`order.cn`、`order.cn.created` | `orders.cn` | `#` 零或多个词，但首词必须匹配 |
| `#.error` | `error`、`app.db.error` | `errors` | `#` 可吞零个词 |
| `#` | 任意 routing key | — | 等价于 fanout（但绑定仍走 trie） |
| `audit.events.#` | `audit.events`、`audit.events.users.signup` | `audit.users` | 第二段不匹配 |

三个细节：

- **`*` 不匹配零个词**：`regions.na.cities.*` 不匹配 `regions.na.cities`（官方文档明确举例）。
- **空段是真实的词**：`order..created` 分割出空词，与 `order.created` 不同；尾部 `order.` 也会产生空词。拼 key 时不要留下多余的点。
- **通配符只属于 binding key**：消息 routing key 里的 `*`/`#` 只是普通字符，不会被解释。

### 4.3 机制：trie 结构与匹配算法

`rabbit_exchange_type_topic.route/3` 对每个 routing key 调 `rabbit_db_topic_exchange:match/3`，后者把 key 按 `.` 切词（`split_topic_key_binary/1`，用 `binary:compile_pattern` 缓存在 `persistent_term`），再在 trie 上游走。

trie 的主体是两张 ETS 表（`rabbit_db_topic_exchange.erl` 注释）：

```text
1) 边表（set）：{Key, ChildNodeId, ChildCount}
   Key = {XSrc, ParentNodeId, Word}
   用 ets:lookup_element/4 做 O(1) 边跳转

2) 叶子绑定表（ordered_set）：{{NodeId, BindingKey, Dest}}
   fanout 0~2 用 ets:next/2 快速取；fanout > 2 用 ets:select/2
   （O(log N) seek + O(F) 范围扫描）
```

游走逻辑（`trie_match1/8`）对每个剩余词尝试三条边：**字面词**、`*`、`#`；`#` 边特殊——它可以不消耗词（自环），也可以消费一个词后继续（`trie_match_skip_any/8`），从而表达「零或多个」。到达词尾时，收集当前节点上的全部绑定，并再尝试一次 `#` 自环（让 `order.#` 匹配到 `order` 本身）。

```mermaid
graph LR
    R["root"] -->|order| N1["order"]
    N1 -->|created| N2["created ✅ q.order.created"]
    N1 -->|"*"| N3["*"]
    N3 -->|created| N4["created ✅ q.order.any.created"]
    N1 -->|"#"| N5["# ✅ q.order.all"]
```

上图中 binding key 为 `order.created`、`order.*.created`、`order.#`。消息 `order.cn.created` 走 `order → * → created` 命中第二条，同时在 `order` 节点尝试 `#` 自环命中第三条；消息 `order.created` 命中第一条与第三条。**同一消息命中多个绑定是正常的，去重由 `rabbit_exchange:route/3` 负责**（topic 的 `route/3` 源码注释明确写着「可能返回重复目标，调用方负责去重」）。复杂度：trie 游走 `O(词数 × 3)`，每个命中叶子收集 `O(log N)`（fanout ≤ 2）或 `O(log N + F)`——路由成本主要由 key 长度和命中数决定，而不是绑定总数，这是 topic 相对 headers 的核心优势。

### 4.4 版本变化：`#` 数量上限（重要更正）

**结论**：从 **RabbitMQ 4.4.0** 起，一个 topic binding key 最多只能包含 **两个 `#` 通配符**；超过则在声明绑定时被拒绝。这不是 4.0.x 的修复，4.0/4.1/4.2/4.3 的 `rabbit_exchange_type_topic.erl` 里都没有该限制（逐标签核对）。

依据有两条：

```erlang
%% More than two '#' segments should not be necessary: MQTTv5, for example,
%% allows at most one per topic filter. Each additional one multiplies the
%% work the matcher does per routing key.
-define(MAX_HASH_WILDCARDS, 2).
```

`validate_binding/2` 统计 binding key 中 `#` 词的数量，超过返回 `{error, {binding_invalid, "Topic binding key '~ts' uses ~b '#' wildcards, at most ~b are allowed", ...}}`。4.4.0 release notes 的原话是：「A topic exchange binding key can now contain at most two multi-segment (`#`) wildcards.」（PR #17039）。

**为什么**：多个 `#` 会让 trie 在同一个 `{节点, 剩余词}` 状态上反复到达，重复次数随 routing key 长度组合爆炸；源码为此还加了「`#` 数 ≥ 2 时记录已访问状态」的备忘录（`trie_match/8` 的 `Seen` 集合）。把上限定为 2，是用「表达能力」换「可预测的路由延迟」。

**边界**：`#`、`a.#`、`a.#.b.#` 都合法（最多两个）；`#.#.#` 会在 `queue.bind` 时报错。升级到 4.4 前要扫一遍存量绑定，否则重连时声明失败、消费端起不来。

### 4.5 常见模式与选型

| 模式 | 语义 | 适用 |
| --- | --- | --- |
| `order.created` | 精确一类事件 | 事件类型固定、下游只关心一种 |
| `order.*.created` | 某层级任意值 | 区域/渠道维度（`order.cn.created`） |
| `order.#` | 该前缀下全部 | 聚合消费、审计 |
| `#.error` | 任意前缀的错误 | 全局错误收集 |
| `#` | 全部 | 临时排障、镜像/追踪，不要用于长期业务 |

**边界**：topic 的灵活性会诱导「一个 exchange 装下所有业务」，结果是绑定数量与 key 维度一起膨胀，任何一个维度的命名变更都会造成漏投。经验做法是**按域拆 exchange**（order、payment、inventory），域内再用 topic 表达层级（8.1）。

**实践**：`order.cn.created` 同时命中 `order.*.created`（对应队列）与 `order.#`（审计队列）时，一条 publish 产生两次入队、两个队列各存一份。声明与发布代码见 8.5 的同名 key 规则。

---

## 5. headers：按消息头匹配

### 5.1 结论

headers exchange **完全忽略 routing key**，按消息 headers 与绑定 arguments 的键值对匹配；`x-match` 决定「全部满足」还是「任一满足」。它适合**多维标签**路由（格式、类型、区域、优先级组合），代价是**每条消息、每个 headers exchange 都要线性扫描该 exchange 的全部绑定**。

### 5.2 机制：x-match 与匹配语义

`rabbit_exchange_type_headers.route/3` 先取消息头（`mc:routing_headers(Msg, [x_headers])`），再调 `rabbit_router:match_bindings/2`，对每个绑定执行谓词：

```erlang
case rabbit_misc:table_lookup(Args, <<"x-match">>) of
    {longstr, <<"any">>}       -> match_any(Args, Headers, fun match/2);
    {longstr, <<"any-with-x">>}-> match_any(Args, Headers, fun match_x/2);
    {longstr, <<"all-with-x">>}-> match_all(Args, Headers, fun match_x/2);
    _                          -> match_all(Args, Headers, fun match/2)
end
```

| x-match | 逻辑 | `x-` 前缀头 | 说明 |
| --- | --- | --- | --- |
| `all`（默认，含未设置） | 所有绑定参数都匹配 | 忽略 | AND；未写 x-match 时走这一支 |
| `any` | 至少一个绑定参数匹配 | 忽略 | OR |
| `all-with-x` | 所有参数匹配 | 参与 | 连 `x-*` 头也比 |
| `any-with-x` | 任一参数匹配 | 参与 | 同上 |

单个参数的匹配规则（`match/2`、`match_x/2`）：

- 绑定参数值为 `void`（只写 key 不写 value）→ **只要求消息头存在该 key**，值任意；
- 否则要求 `maps:get(K, Headers, undefined) =:= V`——**Erlang 严格相等**，类型必须一致；
- `all/any` 模式下，绑定参数名以 `x-` 开头的一律 `skip`（不参与、也不算失败）；`x-match` 自身永远跳过。

**类型严格相等是最大的坑**：AMQP 头里的 `1`（signedint）、`1`（long）、`1.0`（double）、`"1"`（longstr）是四个不同的 Erlang term。发布端用 `Map.of("type", 1)`、绑定端用 `Map.of("type", "1")`，看起来一样，实际永远匹配不上。

### 5.3 匹配示例

`x-match=all, format=pdf, type=report` 要求两个头同时匹配（只带 `format=pdf` 不投）；`x-match=any, format=pdf, type=log` 只要命中一个就投；`x-match=all, region`（void）则只要求 `region` 头存在、值任意。

### 5.4 机制代价：线性扫描

`rabbit_router:match_bindings/2` → `rabbit_db_binding:match/2` 的实现是：

```erlang
Routes = ets:select(?KHEPRI_BINDINGS_PROJECTION,
                    [{#route{binding = #binding{source = SrcName, _ = '_'}}, [], [['$_']]}]),
[Dest || [#route{binding = ...}] <- Routes, Match(Binding)]
```

即**先取出该 exchange 的全部绑定，再逐条执行谓词**——O(B) 次比较，B 是该 exchange 的绑定数。direct 是 O(1) 索引，topic 是 O(词数) 游走，headers 没有任何可利用的索引。官方文档因此把它定位为「direct 的增强版」，而不是高性能路由器。

### 5.5 与 topic 的取舍

| 维度 | headers | topic |
| --- | --- | --- |
| 路由输入 | 消息 headers（任意类型） | routing key（字符串词序列） |
| 表达能力 | 多维、无序、类型丰富 | 层级、有序、仅字符串 |
| 路由成本 | O(绑定数) 线性扫描 | O(词数) trie 游走 |
| 绑定数量敏感 | 非常敏感（线性扫描） | 较弱（trie 深度） |
| 典型场景 | 内容格式 × 类型 × 区域的多维筛选；非字符串维度 | 事件层级、按域订阅；key 可读性更好 |

**结论**：能用 topic 表达就用 topic；只有当路由维度**无法压成一个有序字符串**（例如「格式 + 类型 + 优先级」的组合，且组合数远小于笛卡尔积）或需要非字符串比较时，才用 headers，并严格控制该 exchange 的绑定数。

### 5.6 实践

```java
Map<String, Object> args = Map.of("x-match", "all", "format", "pdf", "type", "report");
ch.queueBind("q.report.pdf", "docs.headers", "", args);
Map<String, Object> headers = Map.of("format", "pdf", "type", "report"); // 类型须与绑定一致
AMQP.BasicProperties props = new AMQP.BasicProperties.Builder()
        .headers(headers).deliveryMode(2).build();
ch.basicPublish("docs.headers", "", props, body);   // routing key 被忽略
```

Spring AMQP 里可用 `BindingBuilder.bind(q).to(headersExchange).where("format").matches("pdf")`；「存在即匹配」用 `.whereAll("region").exist()` / `.whereAny(...).exist()`，不同的 `where*` 映射到不同 `x-match`。发布端用 `MessageBuilder.setHeader(...)` 时注意 Spring 的默认类型转换（String → longstr，Integer → signedint），两侧必须能对上。

---

## 6. 高级路由

### 6.1 alternate exchange：路由不到时的兜底

**结论**：给 exchange 配一个 `alternate-exchange`（AE），当它**一个队列都路由不到**时，broker 把 AE 加入同一次路由过程继续算；AE 仍路由不到就沿 AE 链继续，直到成功、链结束或遇到已访问过的 exchange（防环）。

**机制**（`rabbit_exchange.erl`）：

```erlang
%% 简化摘录：省略了 decorator 与部分参数
route1(Message, Decorators, Opts,
       {[X = #exchange{type = Type} | WorkList], SeenXs, QNames}) ->
    ExchangeDests  = (type_to_route_fun(Type))(X, Message, Opts),
    AlternateDests = process_alternate(X, ExchangeDests),   % 仅当 ExchangeDests == []
    route1(..., lists:foldl(fun process_route/2, {WorkList, SeenXs, QNames},
                            AlternateDests ++ DecorateDests ++ ExchangeDests)).

process_alternate(#exchange{name = XName} = X, []) ->
    [rabbit_misc:r(XName, exchange, AName)];  % AName = policy 里的 alternate-exchange
process_alternate(_X, _Results) -> [].
```

关键事实：

- **不是重新发布**：AE 只是把目标 exchange 放进工作队列，同一条消息、同一份 headers/routing key 继续参与路由（这正是官方说的「routed only once」思路）；因此没有额外的 publish 开销，也不会产生新的消息副本。
- **只有「零目的地」才触发**：只要原 exchange 命中至少一个队列，AE 完全不参与。
- **递归与防环**：`process_route/2` 用 `gb_sets` 记录已访问 exchange；AE 链可以多层，但每个 exchange 在一次路由中最多被访问一次。
- **对 mandatory 的影响**：经 AE 成功路由的消息**算作已路由**，不会触发 `basic.return`（官方 AE 文档明确）。
- **声明方式**：客户端 `arguments` 的 `alternate-exchange`，或 policy 的同名键；两者同时存在时**客户端参数优先**（operator policy 又优先于两者）。官方建议用 policy，便于统一变更。
- **限制**：默认交换机不支持 AE；AE 不存在时只记 warning，不阻塞发布（消息最终可能仍被丢弃）；声明带 AE 的 exchange 需要对其有 `configure` + `read` 权限，并对 AE 有 `write` 权限。

```mermaid
flowchart LR
    P["producer"] --> X["orders.topic"]
    X -->|"order.*.created"| Q1["q.order.created"]
    X -->|"order.#.paid"| Q2["q.order.paid"]
    X -.->|"零匹配时"| AE["ae.unroutable (fanout)"]
    AE --> QA["q.unroutable"]
    QA --> ALERT["告警 / 补偿 / 人工处理"]
```

```bash
rabbitmqctl set_policy AE '^orders\.' '{"alternate-exchange":"ae.unroutable"}' \
  --apply-to exchanges
```

**边界**：AE 是「兜底」不是「重试」——AE 里的消息不会再回到原 exchange；如果 AE 也没有绑定，消息照样丢（只是多了一层可观测点）。不要用 AE 做业务分流（那应该在主 exchange 的绑定里表达）。

### 6.2 mandatory + basic.return

**结论**：`mandatory=false`（默认）时，路由不到的消息被静默丢弃（或交给 AE）；`mandatory=true` 时 broker 发 `basic.return` 把消息退回发布者，发布者必须注册 return 处理器，否则等于没开。

**机制**：`basic.publish` 的 mandatory 标志随消息进入 channel；路由结果为空且没有 AE 兜住时，channel 构造 `basic.return`（含 reply code/text、原 exchange、routing key、properties、body）。它与 publisher confirm 是**两条独立通道**：confirm 告诉你「broker 是否接手」，return 告诉你「接手后有没有路由出去」；只开 confirm 不开 mandatory，会把「无绑定」当成成功。对不可路由且 mandatory 的消息，官方 confirms 文档明确 `basic.return` 先于 `basic.ack` 发送（nack 同理）。

```java
ch.addReturnListener((ReturnCallback) returned ->
    log.warn("unroutable exchange={} rk={} reply={} {}",
             returned.getExchange(), returned.getRoutingKey(),
             returned.getReplyCode(), returned.getReplyText()));
ch.basicPublish("orders.topic", "order.cn.paid", true, null, body); // mandatory=true
```

Spring AMQP 对应 `RabbitTemplate#setMandatory(true)` + `setReturnsCallback(...)`。

**边界**：① return 是异步的，且只在「当前 channel」上回调；② 消息被 return 后不会进入任何队列，业务要自己决定重发/落库；③ AE 优先于 return——配了 AE 且 AE 能路由时，不会 return；④ 大量 unroutable 说明拓扑或 key 有系统性错误，靠 return 逐条补救不如修拓扑。

### 6.3 死信交换机：只是「又一个 exchange」

DLX 不是独立类型，而是队列参数 `x-dead-letter-exchange`（可选 `x-dead-letter-routing-key`）指向的普通 exchange。消息因 TTL 过期、被 reject/nack 且不重回队列、超过长度限制等原因死信时，broker 把它**重新发布**到 DLX，用新的 routing key（指定值或原 key）走一遍完整路由。

路由视角记住两点：**DLX 的路由规则与普通 exchange 完全一样，DLX 没有匹配绑定消息同样会丢**（生产上给 DLX 也配 AE 或开 mandatory 监控）；死信是「重新发布」，headers 带 `x-death`，但原消息的 confirm/return 语义不延续。完整机制见 [TTL、死信、延迟与优先级](ttl-dlx-delay-and-priority.md)。

### 6.4 consistent-hash exchange：同 key 同队列的分片

**结论**：`rabbitmq_consistent_hash_exchange` 插件提供 `x-consistent-hash` 类型，按 routing key（或 `hash-header` 指定的头 / `hash-property` 指定的属性）做一致性哈希，把消息投到环上的一个队列；**拓扑不变时同 key 必落同队列**，增减队列只影响环上相邻区间。

**机制**（插件 README 核实）：

- 绑定 key 是**数字字符串**，表示该队列占多少个环上桶（weight），通常每个队列绑 `"1"`；weight 越高吞吐越差，官方建议全用 1；
- **一个队列在该 exchange 上只认第一条绑定**，多条绑定时只有第一条会更新环（代码强制）；每条消息**最多投一个队列**，这是「分片」的基础；
- 环存在内存里，节点重启后从绑定重建，**相对位置不保证与重启前一致**——「同 key 同队列」只在拓扑与节点状态不变期间成立；
- 哈希的是 routing key 的分布，不是消息内容：key 种类太少会倾斜（两个 key 可能都落同一个队列），key 越随机越均匀。

**扩缩容影响**：加一个队列，它接管环上的一段弧，只有落在这段弧里的 key 会迁移；删队列则反向。相比 `hash(key) % N`（N 一变几乎全量重映射）迁移面小得多，但**不是「零迁移」**，迁移期间的重复/乱序要靠业务兜底。对照 Kafka：key→partition 由客户端算、扩分区全量重映射；CHX 由 broker 算、增删队列只动局部，两者都不保证「扩缩容时同 key 严格不迁移」。

**对照：`x-modulus-hash`（4.4.0 起从 `rabbitmq_sharding` 移入 core）**：对 routing key 哈希后 `mod N`（N = 绑定的目标总数）选队列，binding key 被忽略；把同一队列绑 M 次即可获得 M/N 的权重。拓扑不变时同 key 恒同队列（跨重启也成立），但增删队列会改变 N，几乎全部 key 重新洗牌。与 `x-consistent-hash` 的取舍：前者内置、无需插件、实现简单，适合**分片数固定**且要求同 key 顺序（配合单活消费者 SAC）的场景；后者需插件、维护哈希环，适合队列数会动态变化的拓扑。

### 6.5 exchange-to-exchange binding（E2E）

**结论**：binding 的目标不一定是队列，也可以是另一个 exchange（`destination_type=exchange`）。发布到源 exchange 的消息，会继续用目标 exchange 的类型与绑定去路由，形成路由链/路由网。

**机制要点**（官方 exchanges 文档 + `rabbit_exchange:route1/4`）：

- **只路由一次**：源与所有下游 exchange 的绑定被视为「一个总的绑定集合」，消息不会被逐跳重新发布；目标 exchange 的 ingress 指标不增加，目标队列指标正常增加，多路径到达同一队列只入队一次；
- **每跳遵守各自类型**：源是 topic、目标是 fanout/direct 都合法，每一跳用该 exchange 自己的规则；
- **防环**：`route1` 用 `SeenXs` 记录访问过的 exchange，每个 exchange 一次路由内只展开一次；A→B→A 时第二圈的 A 被跳过，不无限循环但语义未必符合直觉；
- **用途与代价**：拓扑分层（`domain.topic` → `region.fanout` → 队列）、迁移期双路由；代价是多一层间接、排障要顺着 E2E 边看，删中间 exchange 会让下游整链失效。

**边界**：E2E 不是「消息复制」——不产生副本、不改变消息内容；要让同一消息进多个独立拓扑，本来就会在队列侧产生多份。

### 6.6 federation 中的 exchange

exchange federation 是「上游 exchange → 下游 exchange」的异步复制。下游 exchange 通过 policy 成为 federated 后，插件把**下游的绑定**分组、异步传播到上游，在上游声明一个内部 queue（upstream queue）并用这些绑定绑到上游 exchange；消息先进入该内部 queue，再被 republish 到下游 exchange，最后由**下游自己的绑定**投递到本地队列。

路由视角三个结论：复制集合由**下游绑定**决定（不是上游原有绑定，这正是「只在上游加队列不会多复制」的原因）；下游绑定既选择复制哪些消息，也决定本地投递；绑定传播是异步的，增删绑定「最终生效」，迁移期可能短暂不一致。联邦不是 E2E 的远程版本——E2E 在同 broker 内合并路由，federation 是跨 broker 消息复制。链路环路防护、上游集合、重连与积压见 [运维、选型与版本演进](operations-selection-and-version-evolution.md)。

---

## 7. 路由性能与边界

### 7.1 exchange 是路由表，不是存储

官方定义已经把边界说死：exchange 声明时是「empty named routing table」。**消息从不存放在 exchange**；路由结果为空就是没有队列接收，此时只有 AE / return / 丢弃三条路。因此：删 exchange 不删消息（删队列才删消息，并连带删它的入站绑定）；exchange 的 durable 只保证**路由表本身**重启后还在，不保证消息还在（要靠 durable queue + persistent message）；「消息发出去了」只代表 broker 接手（confirm），不代表有队列收到。

### 7.2 四种类型的路由复杂度

| 类型 | 查找结构 | 单条消息路由成本 | 结果规模 | 绑定数敏感性 |
| --- | --- | --- | --- | --- |
| direct | `{exchange, key}` 索引 | O(k)，k = routing key 数（通常 1） | 该 key 下队列数 | 低 |
| fanout | `exchange` → 全部目标 | O(1) 查找 | 全部绑定数 N | 高（结果线性） |
| topic | trie（边表 + 叶子表） | O(词数 × 3 + 命中叶子收集) | 命中绑定数 | 低~中（trie 深度） |
| headers | 全绑定扫描 | O(B)，B = 该 exchange 绑定数 | 谓词为真的绑定数 | 高（线性） |

注意「低成本」只描述**路由计算**；端到端成本还包括每个目标队列的入队、持久化、复制与 confirm。

### 7.3 绑定数量爆炸的真实代价

**没有协议层的「最大绑定数」**，但绑定不是免费的：每条绑定都要写入元数据存储并维护索引/投影（topic 还要维护 trie 边与叶子），占用内存；节点重启/拓扑恢复要重建全部绑定，绑定越多启动越慢；headers 的路由成本与绑定数线性相关；大量临时队列反复建绑/解绑造成 churn，管理 UI 与元数据写入抖动。

**经验值**（非官方硬指标）：单 exchange 万级绑定通常无感，十万级要专门评估内存与恢复时间；headers exchange 的绑定数应控制在百级。治理手段：按域拆 exchange、及时清理临时队列、避免把「用户 ID/订单 ID」做成 binding key。

### 7.4 大扇出的成本在队列侧

一条消息路由到 N 个队列，exchange 只做 N 个目的地的计算；真正的成本是：N 次入队（每个队列各自维护消息记录与索引）、持久化队列各自写盘（quorum queue 还要各自走 Raft 复制）、confirm 要等**所有**目标队列接受（最慢的决定延迟）、消费端各自 ack 且积压独立。所以「fanout 广播给 500 个队列」在 exchange 层很便宜，在存储与 confirm 层很贵。大扇出场景要评估：是否真的需要 500 个独立队列，能否用 shared queue + 消费端过滤，或改用 stream；各队列类型的存储与复制成本见 [队列类型与存储](queue-types-and-storage.md)。

### 7.5 durable exchange 与 auto-delete 的坑

| 特性 | 行为 | 坑 |
| --- | --- | --- |
| durable exchange | 元数据持久化，重启后仍在 | 不保证消息；与 durable queue 之间还要有持久绑定；transient exchange 重启即消失，4.x 文档提示未来会移除 |
| auto-delete exchange | **最后一个绑定移除时**删除自己 | 从未被绑定过的 exchange 不会因 auto-delete 被删；误删最后一个绑定会连带删 exchange，后续发布变 404 |
| semi-durable binding | durable exchange + transient queue | 节点停止时绑定消失，大规模重连并发重建可能不一致；删除 exchange 连带删出站绑定（不删队列，但队列从此收不到消息） |

**实践**：生产 exchange 一律 durable + 非 auto-delete；临时/测试拓扑才用 auto-delete，并确保发布端能在 exchange 被删后重建（否则 404）。升级/迁移时先建新 exchange 与绑定、再切发布、最后删旧 exchange。

**绑定 churn 与声明风暴**：应用每次重连都 `exchangeDeclare`/`queueBind` 是常态，但**参数必须与 broker 完全一致**，否则 406 PRECONDITION_FAILED 关 channel（类型、durable、AE、TTL 等任一处不同都算）。成百上千个绑定并发重建会推高元数据写入与 CPU，表现为管理 UI 卡顿、发布延迟抖动——这是拓扑恢复问题，不是路由算法问题。

---

## 8. 实践：拓扑设计与示例

### 8.1 一个 topic exchange 多队列 vs 多 direct exchange

| 方案 | 结构 | 优点 | 代价 |
| --- | --- | --- | --- |
| 单 topic + 多队列 | 一个 `orders.topic`，各队列用 `order.*.created`、`order.#.paid` 订阅 | 发布端只认一个 exchange；新增下游只加绑定；表达层级 | 绑定集中，一个 exchange 的绑定数增长；key 命名成为全局契约 |
| 多 direct | `order.created.exchange`、`order.paid.exchange`… 各自绑定 | 隔离好、单 exchange 绑定少、权限可分开 | 发布端要知道多个 exchange；新增事件类型要加 exchange；跨类型聚合困难 |
| 按域 topic + 域内 direct | `order.topic`、`payment.topic`，域内用 direct 做命令 | 兼顾隔离与表达 | 拓扑更复杂，需要治理规范 |

**建议**：**按业务域拆 topic exchange，域内用层级 key 表达事件**；命令/任务这类有限枚举用 direct；纯广播（缓存失效、配置推送）用 fanout；只有多维非字符串标签才用 headers。

### 8.2 routing key 命名规范

推荐 `domain.entity.action[.region][.version]`，例如 `order.order.created.cn.v1`：

- 全小写、点分隔、避免空格/中文/特殊字符，不要用用户输入直接拼 key；长度控制在几十字节内（协议上限 255 字节）；
- 维度顺序固定（域 → 实体 → 动作 → 区域 → 版本），动作放最后，便于 `order.#.created` 这类「跨实体、按动作」订阅；
- 版本段用于灰度/兼容（`v1`/`v2`），消费端按版本订阅；
- **不要**把高基数（订单号、用户 ID）放进 binding key，会绑定爆炸；需要分片用 CHX 或 direct + 固定分片数。

### 8.3 AE + 告警：把「路由不到」变成可观测

**拓扑**：所有业务 exchange 配同一个 `ae.unroutable`（fanout），绑定一个 `q.unroutable`，由独立消费者落库 + 告警。这样任何「key 拼错/绑定漏建/发布到错 vhost」都会留下痕迹，而不是静默消失。

**监控**：管理 UI / Prometheus 的 `unroutable dropped`（未开 mandatory、无 AE 时丢弃）与 `unroutable returned`（mandatory 退回）两个指标；前者持续 > 0 基本就是拓扑 bug。再加上 `q.unroutable` 的深度告警。

**命令**：

```bash
rabbitmqctl set_policy AE '^(order|payment|inventory)\.' \
  '{"alternate-exchange":"ae.unroutable"}' --apply-to exchanges
rabbitmqctl list_bindings --vhost / | grep unroutable
```

**边界**：AE 只兜「零目的地」，不兜「进了队列但没人消费」；后者要靠队列深度/消费者数监控。AE 自身也要有消费者，否则只是把丢弃换成了堆积。

### 8.4 灰度与多环境：用 vhost 隔离

vhost 是 exchange/queue/binding 的命名空间，**不同 vhost 的同名 exchange 完全独立**，权限也按 vhost 授予。因此：

- 环境隔离用 vhost（`/prod`、`/staging`、`/dev`），不要用 exchange 名前缀模拟环境；
- 灰度可以用「同 vhost 内新旧两个 exchange + 发布端双写」或「v2 后缀 key + 新队列」，确认后再切；
- 多租户场景每租户一个 vhost（强隔离）或共享 vhost + 命名前缀（弱隔离，需权限规范）；vhost 之间不能直接绑定，跨 vhost 复制要靠 shovel/federation。

### 8.5 声明与发布示例（Java client 5.x）

```java
ConnectionFactory cf = new ConnectionFactory();
cf.setHost("mq.internal");
try (Connection conn = cf.newConnection(); Channel ch = conn.createChannel()) {
    ch.exchangeDeclare("orders.topic", BuiltinExchangeType.TOPIC, true, false,
            Map.of("alternate-exchange", "ae.unroutable"));
    ch.exchangeDeclare("ae.unroutable", BuiltinExchangeType.FANOUT, true);
    ch.queueDeclare("q.order.created", true, false, false, null);
    ch.queueDeclare("q.unroutable",    true, false, false, null);
    ch.queueBind("q.order.created", "orders.topic", "order.*.created");
    ch.queueBind("q.unroutable",    "ae.unroutable", "");

    ch.addReturnListener((ReturnCallback) r ->
            log.warn("unroutable {} {} -> {} {}", r.getExchange(), r.getRoutingKey(),
                     r.getReplyCode(), r.getReplyText()));

    AMQP.BasicProperties props = new AMQP.BasicProperties.Builder()
            .deliveryMode(2).contentType("application/json").build();
    ch.basicPublish("orders.topic", "order.cn.created", true, props, body);
}
```

### 8.6 Spring AMQP 声明拓扑

```java
@Configuration
class TopologyConfig {
    @Bean Declarables topology() {
        Queue created = QueueBuilder.durable("q.order.created").build();
        Queue audit   = QueueBuilder.durable("q.order.audit").build();
        FanoutExchange ae = new FanoutExchange("ae.unroutable", true, false);
        TopicExchange topic = ExchangeBuilder.topicExchange("orders.topic").durable(true)
                .withArgument("alternate-exchange", "ae.unroutable").build();
        return new Declarables(topic, ae, created, audit,
                BindingBuilder.bind(created).to(topic).with("order.*.created"),
                BindingBuilder.bind(audit).to(topic).with("order.#"));
    }
}
```

`Declarables` 里的 exchange/queue/binding 会被 `RabbitAdmin` 在连接建立时统一声明；`RabbitTemplate` 开 `setMandatory(true)` + `setReturnsCallback(...)` 即可获得与 Java 示例相同的退回能力。

> 生产环境建议把拓扑收敛到「版本化定义 + 灰度发布」流程，而不是每个服务启动时各自声明，否则参数不一致导致的 406 会成为发布事故的常见来源。

---

## 9. 边界与排查

### 9.1 消息「发出去了但没进队列」

按顺序排查，命中即止：

| 检查项 | 现象/证据 | 处理 |
| --- | --- | --- |
| exchange 名/拼写/vhost | 发布到不存在的 exchange → channel 404，连接日志有 `NOT_FOUND` | 对齐配置；用 `rabbitmqctl list_exchanges` 核对 |
| 绑定是否存在 | exchange ingress > 0，但目标队列 `messages` 不涨 | `rabbitmqctl list_bindings`；管理 UI exchange 页看绑定 |
| key 是否匹配 | 绑定在，但 key 拼错/大小写/多一段 | 用管理 UI exchange 页或 firehose trace 看实际 key |
| AE 配了没消费 / mandatory 未开 | `q.unroutable` 堆积；或无 return、unroutable dropped 上涨 | 检查 AE 绑定与消费者；开 `setMandatory(true)` + returns callback |
| exchange 被 auto-delete / 队列被 exclusive | 发布偶发 404；消费者断连后队列与绑定一起消失 | 去掉 auto-delete/exclusive，或保证最后一个绑定不被删 |

### 9.2 topic key 拼写与通配符误用

| 症状 | 原因 | 例子 |
| --- | --- | --- |
| `order.*.created` 收不到 `order.created` | `*` 不匹配零词 | 改 `order.#.created` 或 `order.created` 双绑 |
| `order.#` 收不到 `orders.cn` | 首词必须匹配 | key 拼写错误 |
| 尾部/连续点导致漏投 | 空词参与匹配 | `order..created`、`order.` |
| 消息 key 里写了 `*` 以为能通配 | routing key 不做通配解释 | 通配只能写在 binding key |
| 4.4 升级后绑定声明失败 | binding key 超过两个 `#` | 改写模式，降到 ≤2 个 `#` |

### 9.3 headers 相关

- **类型不匹配**：绑定 `type=1`（integer）而消息头是 `"1"`（longstr），永远不匹配；用管理 UI 看绑定参数类型、发布端打印实际类型。
- **`x-` 前缀被忽略**：`x-match=all/any` 下 `x-request-id` 这类头不参与匹配，要匹配就用 `all-with-x`/`any-with-x`；x-match 非法或不是 longstr 时声明绑定直接 `binding_invalid`。
- **routing key 写了也没用、绑定多了就慢**：headers 完全忽略 routing key（传 `""` 即可），且路由是线性扫描，绑定数上来延迟可见。

### 9.4 「绑定爆炸导致 channel 关闭」需要纠正

绑定数量本身**不会**让 channel 关闭。channel 级关闭的真实原因：

| reply code | 触发 | 典型场景 |
| --- | --- | --- |
| 404 NOT_FOUND | 发布/声明到不存在的 exchange 或 queue | exchange 被删、vhost 错、队列未声明 |
| 406 PRECONDITION_FAILED | 重复声明参数不一致 | exchange 类型/durable/AE 改了；queue 的 TTL/长度参数改了 |
| 403 ACCESS_REFUSED | 无权限 | vhost 权限、exchange configure 权限 |
| 405 RESOURCE_LOCKED | 排他队列被其他连接声明 | 误用 exclusive |

绑定爆炸的代价是**内存、恢复时间、路由延迟**，不是 channel 关闭。把这两件事分开讲，面试时反而是加分项。

### 9.5 E2E 循环

E2E 允许 A→B→A 这种环，`route1` 的 `SeenXs` 会阻止无限展开。但「不崩」不等于「对」：环上的队列可能收到消息但路径不再符合直觉，删除环中任一 exchange 会让下游整链失效；排查时用 `rabbitmqctl list_bindings` 看 `destination_type=exchange` 的边，画出有向图找环。

### 9.6 排查命令与指标

```bash
rabbitmqctl list_exchanges name type durable auto_delete arguments
rabbitmqctl list_bindings source_name destination_name routing_key arguments
rabbitmqctl list_queues name messages consumers
```

| 指标 | 含义 | 告警建议 |
| --- | --- | --- |
| `unroutable dropped` / `returned` | 无 AE 被丢弃 / mandatory 退回 | 持续 > 0 即拓扑 bug 或发布端 key 错 |
| exchange `publish_in` vs 队列 `publish` | 入口有量、出口无量 = 绑定/key 问题 | 对比看 |
| `q.unroutable` 深度 / binding 数量 | AE 兜住的消息 / 拓扑规模 | 前者 > 0 告警；后者突增突降告警（误删/风暴） |

---

## 10. 高频追问集

**Q1：四种 exchange 的区别？**
direct 精确等值、走 `{exchange,key}` 索引，O(1)；fanout 忽略 key、广播全部绑定，路由最便宜但结果最大；topic 按点分词的 `*`/`#` 模式匹配、走 trie；headers 忽略 routing key、按消息头键值对匹配、线性扫描。选型口诀：**能枚举用 direct，要广播用 fanout，要层级用 topic，要多维非字符串才用 headers**。

**Q2：topic 的 `*` 和 `#` 有什么区别？**
`*` 恰好匹配一个词，`#` 匹配零个或多个词。`order.*.created` 不匹配 `order.created`；`order.#` 匹配 `order` 本身。`#` 单独使用等价 fanout。两者只能出现在 binding key，不能出现在消息 routing key 里做通配。

**Q3：headers exchange 什么时候用？**
当路由维度是「多个无序、非字符串的标签组合」，用 topic 拼字符串很别扭时。例如 `format=pdf & type=report`、按整数优先级 + 区域 + 来源筛选。代价是 O(绑定数) 扫描，绑定要少；能用 topic 表达就别用 headers。

**Q4：消息路由不到怎么办？**
三层防线：① 拓扑层给 exchange 配 AE，把零目的地消息收进 `q.unroutable` 并告警；② 发布层开 `mandatory=true` + returns callback，至少让发布者知道；③ 监控 `unroutable dropped/returned`。默认行为是静默丢弃，什么都不做等于把 bug 藏起来。

**Q5：一个 exchange 能绑多少队列/绑定？**
没有协议上限。约束来自内存（每条绑定 + 索引/投影）、拓扑恢复时间、路由成本（headers 线性、fanout 结果线性）与运维可读性。经验上单 exchange 万级绑定无感，十万级要评估；headers 控制在百级；高基数不要做 binding key。

**Q6：consistent hash exchange 怎么选队列？扩缩容会怎样？**
对 routing key（或 `hash-header`/`hash-property`）做一致性哈希，落到环上某个桶，桶对应一个绑定队列；binding key 是 weight（数字字符串）。拓扑与节点不变时同 key 同队列；增加队列只接管环上一段弧，只迁移这段弧里的 key；节点重启后环重建，相对位置可能变，同 key 可能换队列。

**Q7：默认交换机为什么不能 bind？**
它是 broker 预声明的特殊 direct exchange，路由规则被硬编码为「routing key = 队列名」，每个队列声明时自动建立这条隐式绑定；允许显式 bind 会与这套约定冲突，所以协议层面直接拒绝。要自定义拓扑就声明独立 exchange。

**Q8：exchange 会存消息吗？**
不会。exchange 只是命名路由表，消息只存在队列里。路由结果为空时，消息被 AE 接走、被 return，或直接丢弃；exchange 的 durable 只保证路由表本身持久化。

**Q9：AE 和 mandatory 会不会重复投递？**
不会。AE 优先：AE 能路由时消息算已路由，不触发 return；只有 AE 也路由不到（或没配 AE）且 mandatory=true 才 return。两者不是叠加关系，是同一条兜底链上的先后。

**Q10：E2E 会不会死循环？**
不会无限循环。`rabbit_exchange:route1/4` 用 `SeenXs` 记录本次路由访问过的 exchange，每个 exchange 只展开一次；成环时后一圈的 exchange 被跳过。但环本身仍是设计错误，应避免。

**Q11：binding 是队列的属性吗？**
不是。binding 存在源 exchange 的路由表里，描述「这个目标订阅什么」；队列删除时入站绑定被清理，exchange 删除时出站绑定被清理。同一个队列可以被多个 exchange、多个 key 订阅，队列本身不需要改。

**Q12：怎么做灰度/多环境隔离？**
用 vhost 做环境隔离（同名 exchange 在不同 vhost 完全独立，权限按 vhost）；灰度用同 vhost 内新旧 exchange/队列双写或 v2 key，确认后切流；跨 vhost 复制用 shovel/federation，不能直接 bind。

**Q13：一条消息投到多个队列，是复制消息体吗？**
逻辑上是「每个队列各有一份消息记录」：exchange 只返回目标列表，队列侧各自入队、各自持久化/复制、各自 ack。内存中可能共享底层二进制，但对使用者而言是独立副本；confirm 要等所有目标队列接受。

---

## 11. 参考资料

官方文档（4.4）：

- Exchanges（类型、绑定、默认交换机、E2E、AE、auto-delete、durability）：<https://www.rabbitmq.com/docs/exchanges>
- AMQP 0-9-1 模型（direct/fanout/topic/headers 的权威定义、x-match、默认交换机）：<https://www.rabbitmq.com/tutorials/amqp-concepts>
- Alternate Exchanges：<https://www.rabbitmq.com/docs/ae>
- Publishers（unroutable、mandatory、路由问题排查）：<https://www.rabbitmq.com/docs/publishers>
- Sender-selected distribution（CC/BCC 多 routing key）：<https://www.rabbitmq.com/docs/sender-selected>
- Exchange-to-exchange bindings：<https://www.rabbitmq.com/docs/e2e>
- Federation：<https://www.rabbitmq.com/docs/federation>
- Consistent Hash Exchange 插件 README：<https://github.com/rabbitmq/rabbitmq-server/tree/main/deps/rabbitmq_consistent_hash_exchange>
- 4.4.0 release notes（topic `#` 上限）：<https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.4.0.md>

源码锚点（`rabbitmq/rabbitmq-server` main / `v4.4.0`，均已对照）：

- `deps/rabbit/src/rabbit_exchange.erl`：`route/2` 委托 `route/3`；`route/3` 默认交换机特例（413~420 行，routing key 当队列名 + `lists:usort`）；`route1/4`（435~448 行，工作队列 + `SeenXs` 防环）；`process_alternate/2`（450~457 行，仅目的地为空时取 AE）；`process_route/2`（464~492 行，exchange/queue 去重）；`assert_args_equivalence/2`（239~245 行，只比较 AE）。
- `deps/rabbit/src/rabbit_exchange_type_direct.erl`：`route/3`（37~39 行）→ `mc:routing_keys/1` + `rabbit_db_binding:match_routing_key/2`。
- `deps/rabbit/src/rabbit_exchange_type_fanout.erl`：`route/3`（37~38 行）→ `match_routing_key(Name, ['_'])`。
- `deps/rabbit/src/rabbit_exchange_type_topic.erl`：`?MAX_HASH_WILDCARDS = 2`（30 行）、`route/3`（47~49 行）、`validate_binding/2`（54~64 行）。
- `deps/rabbit/src/rabbit_exchange_type_headers.erl`：`route/3`（36~52 行）、`match/2`、`match_x/2`（54~67 行）、`match_all/3`、`match_any/3`、`validate_binding/2`（89~107 行）。
- `deps/rabbit/src/rabbit_router.erl`：`match_bindings/2`、`match_routing_key/2`（24~31 行），均为 `rabbit_db_binding` 的薄封装。
- `deps/rabbit/src/rabbit_db_binding.erl`：`match/2`（633~644 行，ETS select 全部绑定 + 谓词）；`match_routing_key/2`（662~684 行，`['_']` 按源取全部，否则查 `{Src, RK}` 投影）；投影名常量（50~52 行）。
- `deps/rabbit/src/rabbit_db_topic_exchange.erl`：`match/3`（34~55 行）、`split_topic_key_binary/1`（61~73 行）、trie 结构与 `trie_match/8`（75~196 行）、两 `#` 以上的 `Seen` 备忘录（95~112 行）。
- `deps/rabbitmq_consistent_hash_exchange/README.md`：类型名、weight、单绑定约束、重启环重排、key 分布均匀性。

**未核实/需注意**：

- 4.2 之前 Mnesia 路由索引的具体表名、`?MAX_VOLATILE_QUEUES` 数值未查，正文只做定性描述；
- `binding_invalid` 最终映射的 AMQP reply code 未实测（正文只说 channel 级失败）；
- 「单 exchange 万级/十万级绑定」为工程经验，非官方硬指标；federation 环路防护细节属运维范围，未展开。

---

## 附：一页速记

1. **模型**：producer → exchange →（binding 匹配）→ 0..N 队列。exchange 是路由表不是存储；binding 挂在 exchange 上，不是队列属性。
2. **默认交换机**：名字 `""`，特殊 direct，routing key 即队列名，每个队列自动绑定；不能 bind/unbind，不支持 AE。`amq.*` 预声明但**不自动绑队列**。
3. **direct / fanout**：direct 精确等值、`{exchange, key}` 索引 O(1)，同 key 多队列各一份；fanout 忽略 key，一次「按源取全部」查找，路由最便宜但成本全在 N 个队列的入队/持久化/confirm。
4. **topic**：`.` 分词，`*` 一个词、`#` 零或多个词；trie 游走 O(词数×3)，与绑定总数弱相关；同消息可命中多绑定，由 `route/3` 去重。
5. **4.4 新限制**：binding key 最多两个 `#`（`MAX_HASH_WILDCARDS=2`），不是 4.0.x；升级前扫存量绑定。
6. **headers**：忽略 routing key，`x-match` = all（默认）/any/all-with-x/any-with-x；`x-` 头默认不参与；值比较是 Erlang 严格相等，类型必须一致；路由 O(绑定数) 线性扫描。
7. **AE / mandatory**：AE 在零目的地时加入同一次路由（不重发、不复制），可链式、防环、成功即算已路由；mandatory=true 时 `basic.return` 退回，默认 false 静默丢弃；confirm 与 return 是两条独立通道，且 return 先于 ack。
8. **DLX / CHX / modulus hash**：DLX 只是普通 exchange，无匹配绑定同样会丢，最好也配 AE；CHX 的 `x-consistent-hash` 以 binding key 为 weight、一队列一绑定、一消息一队列，拓扑稳定时同 key 同队列；`x-modulus-hash`（4.4.0 内置）按 `hash(routing key) mod N` 选队列、忽略 binding key，增删队列会全量洗牌。
9. **E2E / 性能边界**：E2E 的 binding 目标是 exchange，源+目标绑定合并路由一次、不重发，`SeenXs` 防环，目标 exchange ingress 指标不涨；direct O(1)、fanout O(1)+N、topic O(词数)、headers O(B)，绑定爆炸的代价是内存/恢复/延迟，不是 channel 关闭。
10. **兜底与一句话**：兜底链是 AE → mandatory return → 静默丢弃 + unroutable 指标，生产至少要监控后两者。RabbitMQ 路由的面试题，最终都在问「你知不知道消息是在哪一步被算进哪个队列的，以及算不出来时它去了哪里」。
