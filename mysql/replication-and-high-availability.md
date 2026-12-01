# 复制与高可用：主从、半同步与 MGR

> 一句话概括：MySQL 复制的本质是「binlog 的搬运与重放」——三线程两日志完成数据同步；半同步与 MGR 在这条流水线上追加「提交确认」换取数据安全；高可用则是在主库倒下时，回答「谁来决策、如何补偿、怎么切流量、如何防脑裂」这四个工程问题。

预计阅读时间：大约 75 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

本文以 MySQL 8.0（InnoDB）为基线，源码锚点用「源码文件#函数名」（如 `rpl_slave.cc#handle_slave_io`）。术语说明：`CHANGE REPLICATION SOURCE TO` / `START REPLICA` / `SHOW REPLICA STATUS` 等新语法在 8.0.22 / 8.0.23 引入，旧 master/slave 语法在 8.0 中保留为弃用别名、**8.4 LTS 起彻底移除**；本文示例尽量使用新语法，8.4 / 9.x 的其他差异在文中单独注明。binlog 与 redo/undo 的协作细节见 [redo、undo 与 binlog](redo-undo-and-binlog.md)，本文不重复。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触复制 | 第 1、2 章，6.1、6.3，第 10 章 | 三线程两日志是什么、binlog 格式区别、延迟的常见原因 |
| 中级 / 日常开发 | 全部，重点第 3、4.1~4.2、5、6、7 章 | GTID 怎么用、半同步怎么配、并行复制参数、写后读一致性 |
| 高级 / 准备面试 | 1.3、4.2~4.3、5.2~5.4、6.2~6.3、8.2~8.3 | 源码级流程、after_sync 钩子位置、WRITESET 与 checkpoint、SBM 计算机制、fencing |
| 选型 / 做架构 | 4.4、7.1、8.1、8.5、第 9 章 | 三种复制模式的一致性/性能/可用性账本、HA 方案演进、切换丢数据分析 |

目录：

1. 复制原理：三线程与两日志
2. binlog 格式与复制
3. GTID：全局事务标识
4. 复制模式：异步、半同步与 MGR
5. 并行复制
6. 复制延迟
7. 读写分离与写后读一致性
8. 高可用与故障转移
9. 复制 ≠ 备份：与缓存一致性
10. 高频追问集
11. 参考资料
附：一页速记

---

## 1. 复制原理：三线程与两日志

### 1.1 结论

**MySQL 主从复制 = 主库把 binlog 推给从库，从库先落 relay log 再重放。** 默认是异步的：主库提交事务只保证自己的 binlog 落盘，不等任何从库确认。三个关键线程——主库 binlog dump 线程、从库 IO 线程、从库 SQL 线程；两份关键日志——主库 binlog、从库 relay log。

### 1.2 全流程

```mermaid
flowchart LR
    C["客户端 COMMIT"] --> OC["主库提交<br/>binlog.cc#MYSQL_BIN_LOG::ordered_commit<br/>flush → sync → commit 三阶段"]
    OC --> BL[("主库 binlog")]
    BL --> DT["dump 线程<br/>（每个从库连接一个）<br/>读取 binlog 并推送"]
    DT -->|"网络传输"| IO["从库 IO 线程<br/>rpl_slave.cc#handle_slave_io<br/>read_event → queue_event"]
    IO --> RL[("从库 relay log")]
    RL --> SQL["从库 SQL 线程<br/>rpl_slave.cc#handle_slave_sql<br/>单线程时为直接重放<br/>MTS 时为 coordinator 分发"]
    SQL --> W["worker 线程 × N<br/>（并行复制时）"]
    W --> D[("从库数据")]
```

注意两个「两」：**两日志**指 binlog 与 relay log；**三线程**是最小配置（dump + IO + SQL），开启并行复制后 SQL 线程变成 coordinator，再加 N 个 worker（见第 5 章）。

### 1.3 源码走读：每个线程在做什么

| 线程 | 所在端 | 源码锚点 | 职责 | 元数据存放 |
| --- | --- | --- | --- | --- |
| binlog dump | 主库 | `binlog.cc#MYSQL_BIN_LOG::ordered_commit`（sync 阶段后通知 dump 线程可读位点） | 响应从库的 dump 请求，从指定位置读 binlog 事件并推送；无新事件时阻塞等待 | 无持久状态 |
| IO（receiver） | 从库 | `rpl_slave.cc#handle_slave_io` → `queue_event` | 连接主库、请求 binlog、把收到的事件写入 relay log | `mysql.slave_master_info`（连接信息、已读位点） |
| SQL（applier） | 从库 | `rpl_slave.cc#handle_slave_sql` → `exec_relay_log_event` → `apply_event_and_update_pos` | 读 relay log 并重放事件 | `mysql.slave_relay_log_info`（已执行位点） |

几个值得展开的细节：

- **dump 线程何时知道「有新 binlog 可读」**：`ordered_commit` 的 SYNC 阶段按 `sync_binlog` 刷盘后，若 `sync_binlog=1` 会更新位点并广播信号，dump 线程由此感知新事务（`sync_binlog≠1` 时则在 FLUSH 阶段更新）。这解释了为什么 `sync_binlog` 设置会影响从库收到事件的时机。
- **IO 线程的主循环**：`handle_slave_io` 在 `while (!io_slave_killed(...))` 中反复 `read_event` + `queue_event`；`queue_event` 把事件追加进 relay log，并跳过 `server_id` 等于本机的事件（防环形复制回环，见 1.5）。
- **SQL 线程的重放**：`exec_relay_log_event` 取出一个事件，`apply_event_and_update_pos` 执行它并推进位点。行事件最终走到 `Rows_log_event::do_apply_event`（`log_event.cc`），按 before-image 定位行再应用变更——这是第 6 章「无主键表放大」的根源。
- **元数据为什么放表里**：8.0 默认 `master_info_repository=TABLE`、`relay_log_info_repository=TABLE`，位点更新与事务提交在同一个 InnoDB 事务里完成（crash-safe）；FILE 模式已弃用（8.0.23 起变量本身也弃用，8.3 移除）。崩溃恢复时不会出现「位点与数据不一致」。

### 1.4 为什么需要 relay log

`rpl_slave.h` 的注释直接回答了这个问题：relay log 让从库重启后**不必重新向主库拉取事件**，并把「接收」与「重放」解耦——主库可以继续发新事件，从库慢慢执行慢查询。换句话说：

- IO 线程的进度（`Read_Master_Log_Pos` / `Retrieved_Gtid_Set`）和 SQL 线程的进度（`Exec_Master_Log_Pos` / `Executed_Gtid_Set`）是**两个独立水位**，两者之差就是「已收到未重放」的积压；
- 从库崩溃重启后从 relay log 续放，主库无感知；
- 这也是延迟诊断的第一刀：先看积压在「网络/接收」还是「重放」（见 6.5）。

### 1.5 两个容易忽略的细节

- **server_id 防回环**：每个事件携带来源 `server_id`，`queue_event` 与 SQL 线程都会跳过本机产生的事件，所以双主（互为主从）不会无限循环。但双主**不解决写冲突**，两边同时写同一行仍会互相覆盖——这是「双主 ≠ 多主一致性」的原因。
- **log_replica_updates（旧名 log_slave_updates）**：从库重放的事务是否再写进自己的 binlog。8.0 默认 ON。级联复制（A→B→C）、MGR 的分布式恢复都依赖它；关掉它，B 的 binlog 里就没有来自 A 的事务，C 无法从 B 补齐数据。

### 1.6 边界与实践

**边界**：异步复制下，主库崩溃时**已提交但未传到任何从库的事务会丢失**——官方文档原话：failover 可能落到一个相对主库缺事务的服务器上。这不是 bug，是异步模式的定义。想不丢，看第 4 章。

**追问：IO 线程和 SQL 线程为什么要分开？合成一个线程行不行？**
期望答案：分开才能解耦接收与重放——重放慢（大事务、锁等待）时不影响继续接收，relay log 做缓冲；重启后从本地 relay log 续放，不给主库增加重传压力；两个水位独立可观测，延迟能定位到「接收侧」还是「重放侧」。合成一个线程则重放阻塞时连接可能超时断开，且无法区分两类延迟。

**追问：从库 relay log 损坏了怎么办？**
期望答案：开启 `relay_log_recovery=ON` 时，从库启动会丢弃损坏/未重放完的 relay log，重新向主库请求（GTID 模式下按 `gtid_executed` 自动定位缺口），代价是重新拉取一段 binlog。这也是 crash-safe 复制推荐配置的一部分。

---

## 2. binlog 格式与复制

### 2.1 三种格式对比

**结论**：8.0 默认 `binlog_format=ROW`（且 binlog 默认开启）；现代部署的标配是 **ROW + GTID**。

| 格式 | 记录内容 | 优点 | 风险/代价 |
| --- | --- | --- | --- |
| STATEMENT | 原始 SQL 语句 | 日志小、可读性好 | **主从不一致**：语句在从库重放时结果可能不同 |
| ROW（8.0 默认） | 每行变更的 before/after image | 确定性重放，最安全；支撑 WRITESET、MGR 冲突检测 | 日志量大（尤其大批量 DML）；不可直接读 |
| MIXED | 默认 STATEMENT，遇到不安全语句自动切 ROW | 折中 | 「哪些语句不安全」的判定是隐式的，排查问题时格式不直观 |

STATEMENT 不安全的典型例子：

```sql
-- 无 ORDER BY 的 LIMIT：主从可能选中不同的行（索引选择、物理顺序差异）
UPDATE t SET status = 1 WHERE status = 0 LIMIT 100;
-- 非确定性函数：UUID()、RAND()、UDF 等在主从上产生不同值
INSERT INTO t VALUES (UUID(), NOW());
```

ROW 格式下这些都不再是问题：binlog 里记录的是「哪一行变成了什么」，与执行环境无关。MIXED 的自动切换规则（含 `UUID()`、可加载函数等触发条件）由服务器判定，面试能说出「MIXED 是语句级自动降级到 ROW」即可。

### 2.2 binlog_row_image：ROW 到底记多少

ROW 的每个行变更事件包含两个 image：用于**定位行**的 before-image 和携带**新值**的 after-image（DELETE 只有 before，INSERT 只有 after）。`binlog_row_image` 控制记多全：

| 取值 | before-image | after-image | 代价 |
| --- | --- | --- | --- |
| FULL（默认） | 所有列 | 所有列 | 日志最大，但主从表结构允许差异（列序一致即可） |
| MINIMAL | 仅定位行必需的列（有 PK 则只有 PK） | 仅被修改/自增生成的列 | 日志最小；**要求主从表结构、列类型、主键定义完全一致**，否则静默发散 |
| NOBLOB | 所有列，但未被修改且非定位必需的 BLOB/TEXT 除外 | 同左 | 折中，适合大字段多的表 |

binlog 与 redo/undo 的分工、两阶段提交中 binlog 的位置，见 [redo、undo 与 binlog](redo-undo-and-binlog.md)。

### 2.3 为什么 ROW + GTID 是标配

- MGR 强制 ROW（8.0.19 起复制通道自动加 `REQUIRE_ROW_FORMAT`），因为冲突检测要从行事件提取 writeset；
- WRITESET 并行复制依赖行级 writeset（第 5 章）；
- GTID 要求事务与标识一一对应，ROW 下事务边界最清晰（STATEMENT 的不安全语句还会触发 GTID 一致性限制，见 3.4）。

**边界**：ROW 的日志放大是真实代价——一条 `UPDATE t SET a=a+1`（千万行）在 STATEMENT 下是一行 SQL，在 ROW 下是千万个行事件。大事务治理（分批提交）因此同时是复制治理，见 6.4。

**追问：ROW 格式下 DDL 怎么记录？**
期望答案：DDL 仍以 Query 事件（语句形式）记录，只有 DML 走行事件。所以「ROW 格式」不意味着 binlog 里全是行事件；DDL 在从库是串行重放的单语句，这也是 DDL 引发延迟的原因（6.1）。

---

## 3. GTID：全局事务标识

### 3.1 格式与存储

**结论**：GTID = `server_uuid:sequence_number`，全局唯一标识一个已提交事务；从库不再需要「binlog 文件名 + 偏移量」这对易错坐标。

- `server_uuid` 来自实例的 `auto.cnf`，`sequence_number`（gno）在该实例上单调递增；
- GTID 在 `ordered_commit` 的 FLUSH 阶段为整组事务生成，随 `Gtid_log_event` 写入 binlog；
- `gtid_executed`：本实例已执行的全部 GTID 集合（内存 + `mysql.gtid_executed` 表持久化）；`gtid_purged`：binlog 已清除、无法再提供的那部分；
- 每个 binlog 文件头部的 `Previous_gtids_log_event` 记录「此文件之前」的 GTID 集合——这是 auto_position 快速定位的关键（3.2）。

GTID 集合的内存表示与状态维护在 `rpl_gtid.cc`（`Gtid_set` / `Gtid_state`）。

### 3.2 auto_position：主库怎么知道「从哪开始发」

开启 `SOURCE_AUTO_POSITION=1`（旧语法 `MASTER_AUTO_POSITION=1`）后，定位不再靠人肉指定 file+pos：

```mermaid
sequenceDiagram
    participant R as 从库 IO 线程
    participant S as 主库 dump 线程
    R->>S: 握手：发送 GTID 集合<br/>= gtid_executed ∪ 已接收未重放集合<br/>（replication_connection_status.RECEIVED_TRANSACTION_SET）
    S->>S: 从最新 binlog 文件向前逐个检查<br/>Previous_gtids_log_event，<br/>找到第一个「不含从库缺失事务」的文件作为起点
    S-->>R: 从该文件起推送事务，<br/>跳过从库集合中已有的 GTID
    R->>R: 重放时再按 gtid_executed 二次去重<br/>（已执行的事务自动跳过）
```

两个要点：

1. 从库发送的是 **executed ∪ received** 的并集——已收到但还没重放的事务也不会被重发，省带宽；
2. 主库按文件头部的 `Previous_gtids_log_event` **从新到旧**扫描，落后很多文件时也能快速定位，不需要逐事件比对。

### 3.3 优势：故障转移为什么变简单

传统位点复制下，把从库 B 挂到新主 A' 下面，必须算出「B 已执行的事务在 A' 的 binlog 里对应哪个 file+pos」——各实例 binlog 文件名和偏移量互不相同，这一步极易出错（MHA 等工具的大量代码就在做这件事）。GTID 下只需：

```sql
STOP REPLICA;
CHANGE REPLICATION SOURCE TO SOURCE_HOST='new-primary', SOURCE_AUTO_POSITION=1;
START REPLICA;
```

新主自动补发 B 缺失的 GTID，B 自动跳过已有的。**事务集合成为唯一坐标**，这是 GTID 对高可用最大的贡献。附带好处：重复事务天然幂等跳过，多源复制的菱形拓扑去重也靠它。

### 3.4 限制清单

| 限制 | 机制原因 | 版本/对策 |
| --- | --- | --- |
| 非事务引擎（MyISAM）不能与 InnoDB 混在同一语句/事务 | 一个事务可能产生多个 GTID，破坏一一对应 | `enforce_gtid_consistency=ON` 直接拒绝；统一 InnoDB |
| `CREATE TABLE ... SELECT` | 旧版本 ROW 下拆成「建表 + 插数」两个事务、两个 GTID，主从格式不同即出错 | **8.0.21 起**在支持原子 DDL 的引擎（InnoDB）上记为单事务，限制解除 |
| `sql_slave_skip_counter` 不可用 | GTID 下跳过必须按事务标识，不能按事件计数 | 注入空事务跳过（见下）；例外：通道开启 `ASSIGN_GTIDS_TO_ANONYMOUS_TRANSACTIONS` 时计数器可用 |
| 事务内 `CREATE/DROP TEMPORARY TABLE` | STATEMENT 下无法安全记 GTID | ROW/MIXED 且 `autocommit=1` 时 8.0.13 起允许，但不写 binlog、不复制 |

GTID 模式跳过事务的标准做法——给目标 GTID 注入一个空事务，让 `gtid_executed` 「认领」它：

```sql
STOP REPLICA;
SET GTID_NEXT = 'aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee:42';
BEGIN; COMMIT;              -- 空事务，仅登记 GTID
SET GTID_NEXT = 'AUTOMATIC';
START REPLICA;
```

### 3.5 两种典型故障

- **主库 binlog 被清除**：从库缺失的 GTID 落在 `gtid_purged` 里，主库报 `ER_MASTER_HAS_PURGED_REQUIRED_GTIDS`，复制无法启动且**不能自动恢复**。对策：从其他拥有该事务的实例补齐，或用新备份重建从库；预防：`binlog_expire_logs_seconds` 保留足够久（覆盖最慢从库的落后量 + 备份周期）。
- **errant transaction（游离事务）**：从库拥有主库没有的 GTID——典型来源是有人直接在从库写了数据，或主库 `sync_binlog≠1` 崩溃丢了 binlog 但事务已传给从库。auto_position 握手时主库发现后报 `ER_SLAVE_HAS_MORE_GTIDS_THAN_MASTER`。检测：`SELECT GTID_SUBTRACT(从库gtid_executed, 主库gtid_executed)`；处理：人工核对冲突，必要时重建。**纪律：从库必须 `super_read_only=ON`。**

### 3.6 实践与追问

实践基线：`gtid_mode=ON` + `enforce_gtid_consistency=ON` + `SOURCE_AUTO_POSITION=1` + 从库 `super_read_only=ON`。8.0 支持在线切换 GTID 模式（`OFF → OFF_PERMISSIVE → ON_PERMISSIVE → ON` 分步），存量集群可平滑迁移。

**追问：GTID 为什么能让故障转移变简单？**
期望答案：坐标从「各实例互不相同的 file+pos」变成「全局一致的事务集合」，新主按集合差集自动补发，无需人工换算位点；重复事务自动跳过，补偿逻辑幂等。

**追问：GTID 模式下怎么跳过一条复制报错的事务？**
期望答案：不能用 `sql_slave_skip_counter`；用 `SET GTID_NEXT='uuid:n'; BEGIN; COMMIT;` 注入空事务认领该 GTID，再恢复 AUTOMATIC。跳过后要评估数据差异，必要时用 pt-table-checksum 校验。

---

## 4. 复制模式：异步、半同步与 MGR

### 4.1 异步复制：丢数据发生在哪

**结论**：异步复制主库提交不等从库，性能最好，但主库崩溃可能丢已提交事务。

```text
t1  客户端 COMMIT → 主库 binlog 落盘、引擎提交 → 返回成功
t2  主库宕机（事务还没发到任何从库）
t3  从库提升为新主 —— 它没有 t1 的事务
t4  客户端拿着「成功」的回执，数据却没了
```

丢失量 = 主库已提交 − 从库已接收，取决于网络与从库接收速度。异步复制的 SLA 只能承诺「最终一致 + 可能丢尾部数据」。

### 4.2 半同步：提交确认，但只确认「收到」

**结论**：半同步让主库在提交路径上等待至少一个从库确认「事务事件已写入 relay log 并刷盘」，把「已提交」升级为「至少两份」。它解决丢失，**不解决延迟**——从库重放仍然是异步的。

**插件与安装**。半同步由插件实现（接口源自 5.5 时代的 WL#1720/WL#4398）。8.0.26 起提供新术语插件，新旧不能同时安装：

| 端 | 旧插件（≤8.0.25 常用，已弃用） | 新插件（8.0.26+） |
| --- | --- | --- |
| 主库 | `rpl_semi_sync_master`（semisync_master.so） | `rpl_semi_sync_source`（semisync_source.so） |
| 从库 | `rpl_semi_sync_slave`（semisync_slave.so） | `rpl_semi_sync_replica`（semisync_replica.so） |

```sql
-- 主库（8.0.26+ 新插件；旧插件把 source 换回 master 即可）
INSTALL PLUGIN rpl_semi_sync_source SONAME 'semisync_source.so';
SET GLOBAL rpl_semi_sync_source_enabled = 1;
-- 从库
INSTALL PLUGIN rpl_semi_sync_replica SONAME 'semisync_replica.so';
SET GLOBAL rpl_semi_sync_replica_enabled = 1;
STOP REPLICA IO_THREAD; START REPLICA IO_THREAD;  -- 重连后按半同步协议握手
```

变量名随之成对替换：`rpl_semi_sync_master_timeout` → `rpl_semi_sync_source_timeout` 等；装新插件只有新变量可见，装旧插件只有旧变量可见。下文用旧名（资料更常见），新名一一对应。

**ack 的精确语义**：官方文档明确——从库**只在事件写入 relay log 并 flush 到磁盘后**才确认；主库只需要配置数量的 ack（默认 1 个），**不等从库执行完**。所以半同步之后从库照样可能落后几秒，读从库照样可能读到旧数据。

**两个等待点：AFTER_SYNC 与 AFTER_COMMIT**。`rpl_semi_sync_master_wait_point` 控制主库在提交路径的哪个位置等 ack（5.7 引入该变量，AFTER_SYNC 即所谓「无损复制/增强半同步」）：

| 等待点 | 顺序 | 客户端可见性 | 崩溃后果 |
| --- | --- | --- | --- |
| AFTER_SYNC（默认） | binlog 写盘+sync → **等 ack** → 引擎 commit → 返回客户端 | 所有客户端同时看到该事务（都在 ack 之后） | 已返回成功的事务必然已在从库 relay log，failover **无损** |
| AFTER_COMMIT | binlog 写盘+sync → 引擎 commit → **等 ack** → 返回客户端 | **其他会话在 ack 前就能读到已提交数据** | 若此时主库崩溃且从库未收到，那些「已经读到过」的数据在新主上消失——社区俗称「幻读」 |

AFTER_COMMIT 的问题不是隔离级别意义上的幻读，而是**读到了可能丢失的数据**：引擎已提交，其他会话立即可见，但 ack 还没回来，主库此刻崩溃就出现「有人见过、新主没有」的事务。AFTER_SYNC 把可见性推迟到 ack 之后，保证「凡可见，必已复制」。

**源码钩子位置**（对照 `binlog.cc#MYSQL_BIN_LOG::ordered_commit` 的四阶段，8.0 源码）：

| ordered_commit 阶段 | 半同步插件动作（plugin/semisync/） |
| --- | --- |
| FLUSH 阶段末尾 `after_flush` 钩子 | `semisync_master_plugin.cc#repl_semi_report_binlog_update` → `ReplSemiSyncMaster::writeTranxInBinlog`：把本组事务的 binlog file+pos 登记进活跃事务链表，作为等待目标 |
| SYNC 阶段 | 按 `sync_binlog` 刷盘后通知 dump 线程可读位点 |
| SYNC 之后、引擎提交之前（`after_sync` 钩子，`process_after_sync_stage_queue`） | `repl_semi_report_binlog_sync`：若 wait_point=AFTER_SYNC，在此调用 `ReplSemiSyncMaster::commitTrx` 阻塞等 ack，**然后才** `ha_commit_low` 引擎提交 |
| COMMIT 阶段 `after_commit` 钩子 | `semisync_master_plugin.cc#repl_semi_report_commit`：若 wait_point=AFTER_COMMIT，在引擎提交后调用 `commitTrx` 等 ack |

发送路径上，dump 线程的 `before_send_event` 钩子调用 `updateSyncHeader`，给发往半同步从库的事件包打上 sync 标记（魔数 0xFE + 是否需要 ack），从库据此知道哪些事务要回 ack。

ack 的回收是另一条线程：dump 线程内 `ReplSemiSyncMaster::readSlaveReply` 读取从库回复并唤醒等待者；插件还有独立的 `semisync_master_ack_receiver.cc#Ack_receiver::run` 接收线程。等待发生在 `commitTrx` 的条件变量上，超时即返回。（8.0.26+ 新插件对应文件为 `semisync_source.cc` / `semisync_source_plugin.cc` 等，函数逻辑相同。）

**超时降级：半同步不是硬保证**。关键参数：

| 参数 | 默认 | 语义 |
| --- | --- | --- |
| `rpl_semi_sync_master_timeout` | 10000 ms | 等 ack 超过此时长 → **降级为异步**继续提交；有半同步从库追上后自动恢复半同步 |
| `rpl_semi_sync_master_wait_for_slave_count` | 1 | 需要几个从库 ack |
| `rpl_semi_sync_master_wait_no_slave` | ON | ON：超时窗口内从库数掉到阈值以下仍继续等；OFF：立即降级异步 |

这意味着：**从库全挂或网络抖动超过 10 秒，主库悄悄变回异步**，此窗口内提交的事务不再有两份保证。监控必须盯状态变量而不是开关：

```sql
SHOW STATUS LIKE 'Rpl_semi_sync_master_status';  -- 1=当前半同步生效；0=已降级异步
SHOW STATUS LIKE 'Rpl_semi_sync_master_no_tx';   -- 未被 ack 的提交数（降级期间增长）
SHOW STATUS LIKE 'Rpl_semi_sync_master_yes_tx';  -- 被 ack 的提交数
```

`rpl_semi_sync_master_enabled=1` 只代表插件开着，**不代表此刻是半同步**。

**边界与代价**：

- 每次提交至少多一个到从库的 TCP 往返，跨机房部署延迟放大明显——半同步适合低延迟网络内的从库；
- AFTER_SYNC 无损 failover 后，**旧主必须丢弃不能直接复用**：它的 binlog 里可能有「已写盘但未引擎提交」的事务，恢复后外部化会与新主冲突；
- 想要严格的崩溃安全，配套 `sync_binlog=1`、`innodb_flush_log_at_trx_commit=1`、从库 `sync_relay_log=1` + `relay_log_recovery=ON`；
- 半同步只保证「收到」，从库重放延迟照旧（第 6 章），读从库的旧读问题它管不了（第 7 章）。

### 4.3 MGR：多数派共识 + 冲突认证

**结论**：组复制（MGR，5.7.17 GA）用 Paxos 变体 XCom 做原子广播，事务提交前必须获得**多数派**对全局顺序的同意，再经各节点独立**认证（certification）**检测行级冲突；单主模式自动选主，多主模式冲突时后到者回滚。它是 MySQL 原生的「不丢已提交事务 + 自动故障转移」方案。

**提交流程**（对照官方文档与插件架构）：

```mermaid
flowchart TD
    A["事务在发起节点本地执行<br/>（乐观执行，持有本地行锁）"] --> B["COMMIT 时广播：<br/>writeset（行主键哈希）+ binlog 事件<br/>经 XCom 原子广播给所有成员（含自己）"]
    B --> C["多数派就全局投递顺序达成共识<br/>（全序：所有成员收到相同顺序）"]
    C --> D["每个成员独立认证：<br/>本事务 writeset 与并发事务是否冲突"]
    D -->|无冲突| E["发起节点：写 binlog + 引擎提交，返回客户端<br/>其他成员：按全序异步重放"]
    D -->|有冲突| F["全局顺序在后者：发起节点回滚<br/>其他成员丢弃该事务<br/>（first-commit-wins）"]
```

关键认知：**达成共识的是「投递顺序」，不是「应用完成」**。广播与多数派确认是同步的，各成员的重放是异步的——所以 MGR 默认（`group_replication_consistency=EVENTUAL`）从 secondary 读仍可能读到旧数据，这与半同步的「只确认收到」异曲同工，只是确认方从 1 个变成多数派。

**认证机制**：writeset 是事务修改的每一行的唯一标识哈希（库名+表名+键值）；每个成员维护 certification_info（行哈希 → 最后修改该行的已认证事务 GTID 版本）。新事务认证时逐行比对：若某行已被一个**本事务没看到**（快照版本 `gtid_executed` 不包含）的并发事务修改，则冲突。所有成员用相同输入跑相同算法，结论必然一致，无需中心协调。这也解释了 MGR 的硬性要求：**每表必须有主键或非空唯一键**（否则无法构造行标识），且只支持 InnoDB（冲突要能回滚）。

**单主与多主**：

| 模式 | 写入点 | 选主 | 冲突 |
| --- | --- | --- | --- |
| 单主（默认，`group_replication_single_primary_mode=ON`） | 仅 primary | primary 故障自动选举，`group_replication_member_weight`（默认 50）影响当选概率 | 不存在跨节点写冲突 |
| 多主 | 所有成员 | 无需选主 | 并发写同一行 → 认证失败，后到事务在发起节点回滚，**应用必须重试** |

**容错与多数派**：基于 Paxos，需要多数派存活才能决策，`n = 2f + 1`：

| 成员数 | 多数派 | 容忍瞬时故障 |
| --- | --- | --- |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |
| 9（上限） | 5 | 4 |

偶数成员不增加容错（4 个也只容忍 1），所以部署用奇数；超过 9 个成员的加入请求会被拒绝（官方测试得出的稳定边界）。

**故障检测与自愈**（8.0.21+ 默认行为）：

- 5 秒收不到某成员消息 → 产生怀疑；再等 `group_replication_member_expel_timeout`（默认 5 秒）→ 驱逐出组；
- 被驱逐成员自动尝试重新加入：`group_replication_autorejoin_tries` 默认 3 次，每次间隔 5 分钟；期间处于 super read-only；
- 重加入失败或未尝试 → 执行 `group_replication_exit_state_action`：8.0 默认 READ_ONLY（super_read_only），**8.4 起默认 OFFLINE_MODE**（断开普通连接）；
- 网络分区少数派：事务被**阻塞**（无法达到法定人数），默认留在组内等人工干预；`group_replication_unreachable_majority_timeout` 默认 0（永不超时），设置后超时即回滚挂起事务并进入 ERROR 状态，随后可触发自动重加入；
- 重新加入时的数据补齐走**分布式恢复**：优先从捐赠者 binlog 做状态传输，缺口太大时用 Clone 插件全量重建。

**流控**：成员间吞吐不均时，慢成员的认证队列/重放队列会堆积，导致读到很旧的数据、恢复上下文膨胀。流控（`group_replication_flow_control_mode=QUOTA`，默认开启）监控这两个队列，超过阈值（`group_replication_flow_control_applier_threshold` / `..._certifier_threshold`，默认均 25000 个事务）就对写得超份额的成员节流，把快慢成员拉回相近水位。

**一致性级别**：`group_replication_consistency`（8.0.14 引入，会话级可设）：

| 级别 | 语义 |
| --- | --- |
| EVENTUAL（8.0 默认） | 读写都不等前序事务应用完；新主可能在追平 backlog 前就接受读 |
| BEFORE_ON_PRIMARY_FAILOVER（**8.4 起默认**） | 仅约束故障转移：新主必须应用完旧主 backlog 才接受新事务，杜绝「切换后读到旧数据」 |
| BEFORE | 本事务执行前等待所有前序事务应用完（读也等） |
| AFTER | 本事务提交后等其他成员都应用完才返回（写后全局可读） |
| BEFORE_AND_AFTER | 两者叠加，最强 |

**限制清单**（面试高频）：仅 InnoDB；每表必须有 PK/非空唯一键；`binlog_format=ROW`、GTID 开启、`log_replica_updates=ON`；大事务受 `group_replication_transaction_size_limit`（默认约 143 MB）限制，超限回滚不广播；多主模式不支持 SERIALIZABLE、不支持级联外键、不支持同一对象上跨节点并发 DDL+DML；认证不考虑间隙锁/表锁/命名锁（多主下 `SELECT ... FOR UPDATE` 可能死锁）；官方建议多主用 READ COMMITTED（无间隙锁，与分布式冲突检测口径一致）。

### 4.4 三种模式对比

| 维度 | 异步 | 半同步（AFTER_SYNC） | MGR |
| --- | --- | --- | --- |
| 提交确认 | 无 | ≥1 个从库写入 relay log 并刷盘 | 多数派同意全局顺序 + 认证通过 |
| 主库崩溃丢数据 | 可能丢已提交尾部 | 正常态不丢；**超时降级窗口可能丢** | 已提交（多数派确认）不丢 |
| 从库读延迟 | 有 | 有（ack 不含重放） | 有（默认 EVENTUAL；可用一致性级别收紧） |
| 写性能 | 最好 | 每次提交 +1 RTT | 每次提交 + 共识往返 + 认证；跨机房敏感 |
| 故障转移 | 外部工具，可能丢数据 | 外部工具，正常态无损 | 内置自动选主（单主） |
| 脑裂防护 | 无（靠 fencing） | 无（靠 fencing） | 多数派天然防护，少数派阻塞写 |
| 成员规模 | 任意 | 任意（ack 数可配） | ≤9 |
| 复杂度 | 低 | 中（插件+监控降级） | 高（运维、网络、冲突重试） |
| 典型场景 | 读扩展、可容忍尾部丢失 | 同城双活、RPO≈0 的主从 | 金融级 RPO=0 + 自动切换 |

一句话立场：**异步买性能，半同步买「收到」，MGR 买「多数派同意」**；三者都不默认解决「从库读到最新」，那是第 7 章的课题。

### 4.5 追问

**追问：半同步和 MGR 的本质区别？**
期望答案：半同步是「1 个从库收到即确认」，无全局顺序、无冲突检测，降级后退回异步；MGR 是多数派共识 + 全序投递 + 行级认证，提交与否由组决定，少数派无法单方面提交。前者是主从架构的补丁，后者是复制协议的替换。

**追问：半同步能保证从库不延迟吗？**
期望答案：不能。ack 只表示 relay log 落盘，重放仍异步；半同步解决丢失不解决延迟，读从库的旧读要靠写后读策略（第 7 章）。

**追问：MGR 多主为什么有的事务提交时被回滚？**
期望答案：乐观执行 + 提交时认证。两个节点并发改同一行，全序在后的事务认证失败（它没看到先者的修改），在发起节点回滚、其他节点丢弃，保证各节点最终一致。应用要按「提交冲突」错误重试，或把易冲突事务路由到同一节点（单主模式天然规避）。

---

## 5. 并行复制

### 5.1 演进：并行度从哪里来

**结论**：并行复制的核心问题是「判定哪些事务可以在从库同时重放而不破坏一致性」。判定依据经历了三代：库 → 主库组提交 → 行级 writeset。

| 代际 | 策略 | 判定依据 | 局限 |
| --- | --- | --- | --- |
| 5.6 | DATABASE（库级） | 不同 schema 的事务可并行 | 单库业务等于没开 |
| 5.7 | LOGICAL_CLOCK | 主库同一组提交（能同时进入 prepare/commit）的事务可并行 | 并行度受主库并发与组大小限制；低并发主库喂不饱从库 |
| 5.7.22 / 8.0 | WRITESET | 事务修改行的哈希集合不相交即可并行，**与主库提交时机无关** | 热点行仍串行；DDL、外键等是串行化点 |
| 同上 | WRITESET_SESSION | WRITESET + 同一 session 的事务保持先后顺序 | 比 WRITESET 略保守 |

WRITESET 于 8.0.1 DMR 引入并回移到 5.7.22。8.0.27 起从库默认即多线程：`replica_parallel_workers=4`、`replica_parallel_type=LOGICAL_CLOCK`、`replica_preserve_commit_order=ON`。**8.4 移除 `binlog_transaction_dependency_tracking`，主库固定按 WRITESET 生成依赖信息**（`transaction_write_set_extraction` 也已在 8.3 移除，写集提取内置）；注意 8.4 起 writeset 依赖跟踪仅限 ROW 格式，MIXED 不再支持（8.4 nutshell 明确）。

### 5.2 LOGICAL_CLOCK：同组提交可并行

主库为每个事务在 binlog 中记录两个逻辑时间戳：`sequence_number`（本文件内递增序号）与 `last_committed`（最近一个与之冲突的事务的序号）。从库规则：**`last_committed` 相同的事务可以并行**。

为什么同组提交的事务一定不冲突？两阶段提交下，能同时到达 prepare 阶段的事务已经通过了锁冲突检验（持有全部行锁且互不等待）；它们在主库能并行提交，在从库自然也能并行重放。5.7 的实现进一步放宽为「prepare 区间重叠即可并行」（lock-based），比严格的「同一 commit 组」并行度更高。

工程旋钮：`binlog_group_commit_sync_delay`（微秒）与 `binlog_group_commit_sync_no_delay_count` 故意拉长 binlog 从 write 到 fsync 的窗口，攒更大的组——**用主库一点提交延迟换从库并行度**。这是 5.7 时代治理延迟的经典手段；WRITESET 普及后不再依赖它。

### 5.3 WRITESET：行级冲突检测

主库维护一个「行哈希 → 最近修改事务的 sequence_number」的历史表（大小由 `binlog_transaction_dependency_history_size` 控制，默认 25000）。新事务提交时：

1. 对修改的每一行计算哈希（库名+表名+索引名+键值；每个唯一键各贡献一个哈希），组成 writeset；
2. 查历史表，取所有冲突行对应事务序号的最大值作为本事务的 `last_committed`；
3. 把自己的 writeset 更新进历史表。

于是**即使主库是单线程串行提交**，只要事务改的行不重叠，从库也能并行——并行度不再受主库并发限制。官方 sysbench 数据：低并发（8 会话）下 WRITESET 相比 COMMIT_ORDER 重放吞吐提升可达 300%。

边界（串行化点与回退）：

- DDL、外键父表更新、会话级写集提取设置与全局不一致、历史表写满（达到 history_size）都会设置**串行化点**：其后的事务视为与其前所有事务冲突；
- 无 PK/唯一键的表、writeset 为空的事务回退到 COMMIT_ORDER 判定；
- WRITESET_SESSION 额外保证同一会话事务的先后顺序（避免会话内因果倒置）。

### 5.4 MTS 执行架构：coordinator、worker 与 checkpoint

开启 `replica_parallel_workers > 0` 后，SQL 线程变为 coordinator：

```text
relay log → coordinator（原 SQL 线程）
              按 last_committed 判定可并行 → 分发给 worker
              worker：rpl_slave.cc#handle_slave_worker
                      → rpl_rli_pdb.cc#slave_worker_exec_job_group 执行事务
              GAQ（Slave_job_group 队列）记录分发顺序
              coordinator 定期做 checkpoint：rpl_rli.cc#mts_checkpoint_routine
```

**checkpoint 与 gap** 是 MTS 的核心机制：

- worker 并发执行，完成顺序与分发顺序不一致。GAQ 里已完成的事务形成「空洞」；
- `mts_checkpoint_routine` 周期性（`slave_checkpoint_period`，毫秒）或按事务数（`slave_checkpoint_group`）从队头扫描，把连续已完成的事务移出队列（`move_queue_head`），推进 **LWM（low water mark，低水位）**，更新 `mysql.slave_relay_log_info` 与 `last_master_timestamp`；
- LWM 之前的保证已提交，之后可能已提交也可能没有——所以 `Exec_Master_Log_Pos` 在 MTS 下是**低水位而非最新进度**，`SHOW REPLICA STATUS` 的延迟值也因此失真（6.3）；
- 位点复制下崩溃恢复需要补空洞：`START REPLICA UNTIL SQL_AFTER_MTS_GAPS` 只重放到补齐 gap 为止。**8.0.26 起 GTID + auto_position 场景不再需要 gap 恢复**（自动定位按事务集合补齐，该语句直接停而不找 gap）。

**preserve_commit_order 为什么重要**：worker 并行执行但**提交顺序**若乱序，从库会短暂呈现主库从未有过的中间状态（读从库可能看到「后事务已提交、前事务还没」），且从库 binlog 顺序与主库不一致会破坏级联复制与基于位点的工具。`replica_preserve_commit_order=ON`（8.0.27 起默认）通过 `Commit_order_manager` 在 `ordered_commit` 的 **Stage#0** 强制 worker 按 relay log 顺序进入提交队列——执行并行、提交串行。代价是提交阶段的排队等待，收益是从库对外行为与主库一致。

### 5.5 参数速查

| 参数（8.0.26+ 新名） | 旧名 | 默认（8.0.27+） | 说明 |
| --- | --- | --- | --- |
| `replica_parallel_workers` | `slave_parallel_workers` | 4（8.0.26 及以前为 0） | 0=单线程；1 反而比 0 慢（多一层分发）；上限 1024 |
| `replica_parallel_type` | `slave_parallel_type` | LOGICAL_CLOCK（此前 DATABASE） | 8.0.29 起弃用，未来只留 LOGICAL_CLOCK |
| `replica_preserve_commit_order` | `slave_preserve_commit_order` | ON（此前 OFF） | 要求 LOGICAL_CLOCK |
| `replica_pending_jobs_size_max` | `slave_pending_jobs_size_max` | 128 MB | worker 队列内存软上限；超大事务会等所有队列清空再处理 |
| `binlog_transaction_dependency_tracking`（主库） | — | COMMIT_ORDER | WRITESET / WRITESET_SESSION；8.0.35 弃用，8.4 移除（固定 WRITESET） |
| `transaction_write_set_extraction`（主库） | — | XXHASH64 | 8.0.26 弃用，8.3 移除 |
| `relay_log_recovery` | — | OFF | crash-safe 建议 ON |

### 5.6 边界与追问

**边界**：并行复制不是万灵药——热点行更新（writeset 相交）照样串行；DDL 是串行化点；单个大事务无法拆开并行；worker 过多会增加同步与内存开销。并行度上限由** workload 的冲突结构**决定，不是由 worker 数决定。

**追问：开了并行复制为什么还延迟？**
期望答案：按序排查——① 是否有大事务/DDL 占住单 worker；② 是否热点行集中（writeset 冲突）；③ 是否无主键表导致行定位放大（6.2）；④ 主库是否低并发且仍在 COMMIT_ORDER（换 WRITESET）；⑤ 从库硬件/负载是否弱于主库；⑥ worker 数与 pending_jobs 是否合理。

**追问：为什么要 preserve_commit_order？关掉会怎样？**
期望答案：保证从库提交顺序与 relay log 一致，避免从库出现主库没有的中间态、避免从库 binlog 乱序影响下游。关掉后执行仍并行但提交乱序，读从库可能看到因果倒置的数据；8.0.27 起默认开启。

---

## 6. 复制延迟

### 6.1 原因清单

| 原因 | 机制 | 对策方向 |
| --- | --- | --- |
| 历史单线程重放 | 5.6 前 SQL 线程单线程，主库并发写、从库串行放 | 并行复制（第 5 章） |
| 大事务 | 一个事务只能由一个 worker 完整执行；binlog 量大 | 分批提交（6.4） |
| DDL | 语句级串行重放，大表 ALTER 耗时长 | online DDL / gh-ost，见 [DDL 与在线变更](ddl-and-online-schema-change.md) |
| 无主键表 | ROW 重放按行定位退化为扫描（6.2） | 强制主键规范 |
| 从库硬件/负载弱 | 从库兼做报表、备份，IO/CPU 被抢 | 读写分离规划、专用从库 |
| 网络 | 接收侧积压（Read 位点落后） | 带宽/压缩（8.0.20+ binlog 事务压缩） |
| 主库突发流量 | 写入速率瞬时超过从库重放能力 | 限流、扩容从库 |

### 6.2 无主键表：ROW 重放的放大效应

**结论**：ROW 重放 UPDATE/DELETE 必须按 before-image 在从库表中**找到对应行**。没有主键/唯一键时，这个「找」会退化为扫描，且放大倍数惊人。

机制细节：

- InnoDB 无主键表虽有隐藏 6 字节 ROW_ID 作聚簇索引，但 **binlog 不记录 ROW_ID**，从库无法用它定位，只能靠用户列匹配；
- 8.0 的行查找算法（官方「Replication and Row Searches」）：优先 PK → 非空唯一键 → 其他索引，按索引逐行查找；**没有合适索引时**，把行事件中的行建成哈希表（key 为完整 before-image），然后**全表扫描一遍**去匹配；
- 5.7 默认 `slave_rows_search_algorithms=TABLE_SCAN,INDEX_SCAN`：无索引时**每一行事件都触发一次全表扫描**——一个删 10 万行的事务 = 10 万次全表扫描，O(N×M)；
- 8.0 默认 `INDEX_SCAN,HASH_SCAN`：一个行事件批次的行先入哈希表，全表只扫一遍，O(N+M)。该变量 8.0.18 弃用、8.3 移除（固定为最优组合）。

真实案例（爱可生社区）：50 万行无主键表的一条 DELETE，5.7 默认配置下从库重放超过 10 小时未完成；改为 `INDEX_SCAN,HASH_SCAN` 后数量级改善。**根治手段是给表加主键**——这也是 MGR 把主键列为硬性要求的原因。8.0.30+ 可用 `sql_generate_invisible_primary_key` 为无主键表自动生成不可见主键兜底。

### 6.3 Seconds_Behind_Master：机制与不可靠性

**结论**：这个值不是「主从数据差多少」，而是「从库当前时间 − 正在重放的事件在主库的时间戳」，多个环节会让它失真。8.0.22 起 `SHOW REPLICA STATUS` 中列名为 `Seconds_Behind_Source`（`SHOW SLAVE STATUS` 仍输出旧名 `Seconds_Behind_Master`）。

计算机制（源码级）：

- SQL 线程每执行一个事件，更新 `rli->last_master_timestamp = ev->when + ev->exec_time`（事件时间戳 + 主库执行耗时）；SBM = 从库当前时间 − 该值 − 时钟偏移；
- **时钟偏移只在 IO 线程启动时计算一次**（主从系统时间差），之后 NTP 校时、改系统时间都会让它失真；
- MTS 下 `last_master_timestamp` 不在每个事件执行时更新，而是 **checkpoint 推进 LWM 时**更新为 LWM 处事务的时间戳（`mts_checkpoint_routine` → `reset_notified_checkpoint`）——所以 SBM 随 checkpoint 周期跳动，且反映的是低水位进度（曾有 5.7.22~5.7.29 的 bug #99178：GAQ 清空后时间戳未归零导致 SBM 虚高）。

不可靠场景清单：

| 场景 | 表现 |
| --- | --- |
| 网络慢、接收积压 | SQL 线程追上了慢吞吞的 IO 线程，SBM=0，**实际落后主库很多**（官方原话：此列只对快网络有用） |
| IO 线程断开重连中 | 8.0：applier 未运行、或 relay log 耗尽且 receiver 未运行时为 NULL；relay log 耗尽但 receiver 在跑时为 0 |
| MTS | 基于 LWM，跳跃、低估 |
| 级联复制 | 中间节点既转发上游事件又接受本地写，时间戳来源混杂，SBM 随机波动 |
| 大事务 | 事务内事件时间戳是 BEGIN 时刻，长事务重放期间 SBM 持续增长，提交瞬间回落 |

### 6.4 解决手段

| 手段 | 说明 |
| --- | --- |
| 并行重放 | WRITESET + 合理 worker 数 + preserve_commit_order（第 5 章） |
| 拆大事务 | 大批量 DML 分批提交；同时缓解 binlog 膨胀与锁占用 |
| DDL 治理 | online DDL / gh-ost 切表，避免从库长时间单线程重放 |
| 主键规范 | 杜绝无主键表（6.2） |
| 从库资源 | 重放是 IO+CPU 密集，从库配置不应显著弱于主库；报表/备份分流 |
| 业务容忍 | 非关键读接受秒级旧数据（最终一致） |
| 关键读强制走主 | 写后读、资金类查询路由主库（第 7 章） |
| 半同步 | **只解决丢失，不解决延迟**——别指望它治延迟 |

### 6.5 监控：别只盯 SBM

- **pt-heartbeat**（Percona）：主库定期写心跳表（时间戳+server_id），从库读同一行算时间差——测的是「数据真正可见」的端到端延迟，不受 SBM 的计算缺陷影响；注意主从时钟需同步；
- **两个 GTID 集合的差**：`Retrieved_Gtid_Set`（已接收）与 `Executed_Gtid_Set`（已执行）之差 = 重放积压；主库 `gtid_executed` 与从库 `Executed_Gtid_Set` 之差 = 总落后事务数，可量化；
- **performance_schema**：`replication_applier_status_by_worker` 看每个 worker 在重放什么、卡在哪；`replication_connection_status` 看接收侧；
- 诊断第一刀：接收位点落后 → 网络/主库 dump 侧；接收跟上但执行位点落后 → 重放侧（大事务/热点/无主键/硬件）。

### 6.6 追问

**追问：主从延迟的排查思路？**
期望答案：先分接收侧/重放侧（两个水位、两个 GTID 集合）；重放侧看 worker 状态找大事务/DDL/锁等待；检查无主键表与并行配置；用 pt-heartbeat 复核真实延迟；最后才谈扩容。

**追问：为什么无主键表会让从库延迟爆炸？**
期望答案：ROW 重放靠 before-image 定位行，binlog 不含隐藏 ROW_ID；无索引时 5.7 默认每行一次全表扫描（O(N×M)），8.0 哈希扫描降为每批次一次（O(N+M)）；根治是加主键。

---

## 7. 读写分离与写后读一致性

### 7.1 代理层选型

| 方案 | 定位 | 读写分离能力 | 备注 |
| --- | --- | --- | --- |
| MySQL Router | 官方轻量路由 | 对 InnoDB Cluster/ReplicaSet bootstrap 后自动感知拓扑；默认 6446 读写口、6447 只读口 | 不做 SQL 解析级路由；故障转移随 MGR 自动 |
| ProxySQL | 功能型 SQL 代理 | 规则路由（query rules）、连接多路复用、事务粘滞、**GTID 因果读** | 需独立运维；binlog reader 组件支撑因果读 |
| ShardingSphere | JDBC/Proxy 双形态 | 读写分离 + 分库分表一体，事务内读默认走主 | Java 生态集成度高；规则在应用侧或代理侧 |
| 应用层多数据源 | 代码路由 | 完全自主（如 Spring `AbstractRoutingDataSource`） | 灵活但侵入；注意事务内连接已绑定、切换不生效 |

### 7.2 read-your-writes：问题与四种解法

**问题**：下单写主库成功，立刻查订单详情走了从库——从库还没重放，用户看到「订单不存在」。异步/半同步/MGR 默认都有这个窗口。

| 解法 | 机制 | 保证强度 | 代价 |
| --- | --- | --- | --- |
| 写后强制读主 | 关键读路由主库 | 强 | 牺牲读扩展；要识别「哪些读关键」 |
| 会话粘滞 | 写后 N 秒内该会话的读都走主 | 经验值，**不是证明** | N 取小了仍可能旧读，取大了主库压力 |
| GTID 等待 | 拿到写事务 GTID，在从库等它应用完再读 | 强（等到即一致） | 等待延迟；超时要回退主库 |
| 代理因果读 | ProxySQL 追踪每连接写 GTID + 各服务器已执行 GTID，只路由到已追平的从库 | 强 | 需 binlog reader 部署；无合格从库时等待/回退 |

GTID 等待的完整链路（8.0 可直接运行）：

```sql
-- 主库：让 OK 包携带本会话刚提交事务的 GTID
SET GLOBAL session_track_gtids = 'OWN_GTID';
-- 客户端写成功后从 OK 包取得 gtid，例如 'uuid:100'
-- 在从库上：
SELECT WAIT_FOR_EXECUTED_GTID_SET('uuid:100', 1);
-- 返回 0 = 已应用，可放心读；返回 1 = 超时，回退主库读
```

`WAIT_FOR_EXECUTED_GTID_SET` 监控**所有通道与本地客户端**应用的 GTID（不依赖某个复制通道在跑），默认超时 0 表示无限等，生产务必给超时。旧函数 `WAIT_UNTIL_SQL_THREAD_AFTER_GTIDS` 已弃用（8.0.18）并在 8.4 移除。

ProxySQL 因果读的原理：`session_track_gtids=OWN_GTID` 让它知道每个客户端连接最后写事务的 GTID；每台 MySQL 旁的轻量 binlog reader 以「推」的方式实时上报该服务器已执行的 GTID（比轮询拉取高效得多）；读请求只发给已覆盖该 GTID 的从库，没有合格从库则等待或按策略回退主库。要求 ROW + GTID（MySQL 5.7.5+）。

### 7.3 负载均衡与延迟感知路由

- 按权重分发读流量；ProxySQL `max_replication_lag` 超过阈值的从库自动摘除（注意它依赖的延迟指标本身可能失真，6.3）；
- `transaction_persistent=1`：事务内所有语句钉在同一后端（通常主库），避免事务内读到不同节点；
- `SELECT ... FOR UPDATE` / `FOR SHARE` 必须路由主库（从库 super_read_only 会直接拒绝，且锁语义只在主库有效）。

### 7.4 边界与追问

**边界**：因果读把「旧读」转化为「等待」，延迟大时表现为读变慢或超时回退——一致性没有免费午餐；会话粘滞的 N 秒是概率性缓解，不能当保证用。另外，**复制延迟还会放大缓存不一致窗口**：「更新 DB 后删缓存」若并发读从库旧值回填缓存，不一致会持续到下次失效，见 [缓存三大问题与双写一致性](../redis/cache-patterns-and-consistency.md)。

**追问：怎么保证写后读一致？**
期望答案：分级处理——资金/关键读直接走主；一般写后读用 GTID 等待或代理因果读（强保证）；会话粘滞只做体验优化；同时控制复制延迟本身（第 5、6 章），把等待窗口压小。

---

## 8. 高可用与故障转移

### 8.1 方案演进

| 方案 | 决策者 | 数据补偿 | 现状（2026） |
| --- | --- | --- | --- |
| MHA | Manager 单点进程（SSH 探测） | 对比各从库 relay log 差异，补齐到新主 | **已停止维护**（官方 showcase 标注 unmaintained），存量系统仍有使用 |
| Orchestrator | 多节点 raft 选主，自身无单点 | 拓扑自动发现 + GTID/位点修复 | 曾是最流行的开源方案；**仓库 2025-02 被归档**，不再活跃维护 |
| InnoDB Cluster | MGR 多数派（内置） | 共识保证 + 分布式恢复 | 官方推荐：MGR + MySQL Router + MySQL Shell AdminAPI |
| InnoDB ReplicaSet | 人工（AdminAPI 辅助） | GTID auto_position | 官方「主从复制的托管形态」，**无自动故障转移** |
| 云托管（RDS/PolarDB 等） | 厂商管控 | 厂商实现 | 多数互联网业务的现实选择 |

MHA 的历史贡献是「relay log 差异补偿」：主库宕机后各从库进度不一，MHA 找出最新从库、把其他从库多出来的 relay log 事件补到新主，再切流量——尽量不丢。它的短板同样清楚：Manager 单点、SSH 依赖、无共识防脑裂。Orchestrator 用 raft 解决了「监控者自身的高可用」，并支持复杂拓扑的在线重构，但数据层仍是异步/半同步复制，**它不改变复制本身的一致性上限**。

### 8.2 故障转移流程

```mermaid
flowchart TD
    A["检测：多路径探活<br/>（避免单链路抖动误判）"] --> B["选新主：GTID 最新 / 候选权重<br/>（MGR 由多数派自动选举）"]
    B --> C["数据补偿：<br/>GTID：其他从库指向新主 auto_position 自动补缺<br/>位点：对比 relay log 差异补齐（MHA 式）"]
    C --> D["切流量：VIP/DNS/代理路由更新<br/>新主关闭 super_read_only"]
    D --> E["fencing 旧主：隔离/关机/只读<br/>防止它复活后继续接受写"]
    E --> F["旧主修复后作为从库重新加入<br/>（GTID 分歧则重建）"]
```

GTID 让第 3 步从「人工换算位点」变成「声明式指向」：任何从库只要 `CHANGE REPLICATION SOURCE TO ... SOURCE_AUTO_POSITION=1` 指向新主，缺失事务自动补齐、已有事务自动跳过。这是现代 HA 方案（Orchestrator、InnoDB Cluster、云厂商）都以 GTID 为前提的原因。

### 8.3 脑裂与 fencing

**脑裂的根源**：异步/半同步复制**没有多数派概念**——网络分区时，「主库挂了」和「主库只是联系不上」无法区分。若监控误判并在另一侧提升新主，两侧同时接受写，数据永久分歧。

防护手段分两层：

- **共识层（治本）**：MGR 少数派无法达到法定人数，写被阻塞，天然不会选出第二个主。注意 `group_replication_force_members` 强制改组是**最后手段**：若被排除的成员其实活着且占多数，强制改组会制造人为脑裂——操作前必须确认对方真的死了；
- **fencing 层（治标但必需）**：提升新主前确保旧主不再接受写——STONITH（Shoot The Other Node In The Head：断电/关端口/存储隔离）、`super_read_only=ON`、代理层摘除。InnoDB ReplicaSet 的 `forcePrimaryInstance` 在旧主仍可达时会**直接失败**，就是把 fencing 责任显式交还给管理员。

半同步不防脑裂：它只保证「收到」，不决定「谁是主」。MGR 的 `exit_state_action`（READ_ONLY/OFFLINE_MODE/ABORT_SERVER）则是成员离组后的自我 fencing。

### 8.4 InnoDB ReplicaSet：托管的主从

AdminAPI（MySQL Shell）把「GTID 异步主从 + Router」打包成可管理对象，适合读扩展与计划内切换，**不适合无人值守 HA**：

- `rs.setPrimaryInstance('host:port')`：**安全切换**——旧主降级只读，新主先同步完旧主全部事务再提升，其他从库改指向；同步超时或不一致则中止切换；
- `rs.forcePrimaryInstance('host:port')`：**灾难强切**——旧主不可达时的最后手段，未传到新主的事务丢失；旧主被标记 invalid，日后只能移除重建；若旧主其实还活着，存在脑裂风险。

官方定位原话：ReplicaSet 本身不提供高可用，推荐尽可能用 InnoDB Cluster。跨 WAN 场景 ReplicaSet 反而合适：异步通道不需要共识，写性能不受广域网延迟影响（代价是从库落后更多）。

### 8.5 主从切换会不会丢数据：分场景结论

| 场景 | 会不会丢 | 原因 |
| --- | --- | --- |
| 异步复制，主库崩溃 | **可能** | 已提交未传出的事务随主库消失 |
| 半同步 AFTER_SYNC，正常态崩溃 | 不丢（已返回成功的） | 凡返回成功必已 ack 到从库 relay log |
| 半同步，降级窗口内崩溃 | **可能** | 超时降级异步期间提交的事务无两份保证 |
| 半同步 AFTER_COMMIT，崩溃 | **可能** | 引擎已提交、其他会话已可见，但 ack 未回 |
| MGR，主节点崩溃 | 不丢已提交 | 提交需多数派确认；新主可能有 backlog，用 BEFORE_ON_PRIMARY_FAILOVER 挡住读写直到追平 |
| 计划内切换（switchover） | 不丢 | 先停写/同步再切（ReplicaSet setPrimaryInstance、MGR 选主均如此） |

两个补充纪律：半同步无损切换后**旧主丢弃重建**（binlog 可能含未提交事务）；任何方案都要监控「降级/落后」状态，RPO=0 是运行态属性而不是配置属性。

### 8.6 追问

**追问：故障转移怎么选新主？怎么尽量不丢数据？**
期望答案：选 GTID 集合最新（或权重最高的候选）的从库；GTID 下其他从库 auto_position 自动补偿；切换前 fencing 旧主；半同步/MGR 把「不丢」前移到提交路径，而不是靠切换时抢救。

**追问：MGR 和 Orchestrator 都能自动切换，区别在哪？**
期望答案：Orchestrator 是外部编排者，数据层仍是异步/半同步，切换可能丢尾部数据，防脑裂靠 raft 决策 + fencing；MGR 把一致性做进复制协议，多数派提交保证不丢、少数派阻塞防脑裂，切换是协议内行为。前者灵活（任意拓扑），后者一致性强（≤9 成员、要求多）。

---

## 9. 复制 ≠ 备份：与缓存一致性

### 9.1 从库防不了误删

**结论**：复制是「变更的同步」，不是「数据的版本」。`DROP TABLE` 会被忠实地复制到所有从库——误操作、逻辑错误、勒索加密都会同步扩散。防误删靠：

- **备份 + binlog 时间点恢复**：全量备份恢复到误操作前，再用 binlog 重放到精确时刻，见 [备份与恢复](backup-and-recovery.md)；
- **延迟从库**：`CHANGE REPLICATION SOURCE TO SOURCE_DELAY = 3600`（秒）让一个从库故意落后 1 小时，误删发生后它还没重放，可作紧急数据源；
- 从库的唯一「备份价值」是提供不影响主库的备份源（物理备份在从库做），而不是替代备份。

### 9.2 复制延迟放大缓存不一致

「更新 DB → 删缓存」的 Cache Aside 模式假设读请求能看到最新 DB 值。读写分离下，并发读可能走**尚未重放的从库**，把旧值回填缓存，不一致窗口被复制延迟拉长。缓解：关键读走主、缓存回填加短 TTL、或基于 GTID 等待后再回填。完整讨论见 [缓存三大问题与双写一致性](../redis/cache-patterns-and-consistency.md)。

### 9.3 跨系统对照

- **Redis 哨兵**：同样是「监控 + 选主 + 切流量」，但 Redis 异步复制没有 GTID 式的事务坐标，故障转移可能丢尾部写入且无法精确补偿；哨兵解决的是「谁来决策」，不解决「数据补齐」。对照见 [Redis 主从复制与哨兵](../redis/replication-and-sentinel.md)；
- **MGR 的 Paxos 变体 vs Raft**：XCom 是多 proposer 的 Paxos 实现（每个成员可为自己的事务发起共识），Raft 是强 leader 模型；两者都靠多数派，工程取舍见 [共识算法：从 Paxos 到 Raft 与 ZAB](../distributed-systems/consensus-and-raft.md)。

---

## 10. 高频追问集

**Q1：讲讲 MySQL 复制原理。**
期望答案：三线程两日志——主库 dump 线程推 binlog，从库 IO 线程收下来写 relay log，SQL 线程（或 coordinator+workers）重放；默认异步，主库提交不等从库；位点/事务集合分别记录在 slave_master_info / slave_relay_log_info（8.0 默认 TABLE，crash-safe）。能补上「relay log 解耦接收与重放」「server_id 防回环」加分。

**Q2：主从延迟的原因和解决？**
期望答案：原因分接收侧（网络）与重放侧（单线程历史、大事务、DDL、无主键表、热点行、从库弱）；解决：WRITESET 并行重放、拆大事务、DDL 治理、主键规范、关键读走主；监控用 pt-heartbeat 而非只信 SBM；半同步不治延迟。

**Q3：异步、半同步、MGR 怎么选？**
期望答案：异步买性能（可能丢尾部）；半同步 AFTER_SYNC 买「至少两份」（超时降级窗口仍可能丢，旧主切换后须丢弃）；MGR 买多数派共识 + 自动选主 + 防脑裂（≤9 成员、要求 PK/ROW/GTID、多主冲突要重试）。按 RPO/RTO 与网络条件选，跨机房慎用半同步与 MGR。

**Q4：GTID 的优势和限制？**
期望答案：优势——全局事务坐标，auto_position 免 file+pos，故障转移声明式指向、自动补偿、幂等去重。限制——非事务引擎混用、8.0.21 前的 CREATE TABLE...SELECT、不能用 sql_slave_skip_counter（空事务跳过）、事务内临时表（STATEMENT）；运维上防 errant transaction 与 binlog 过早清除。

**Q5：怎么保证写后读一致？**
期望答案：关键读强制走主；一般场景 GTID 等待（session_track_gtids=OWN_GTID + WAIT_FOR_EXECUTED_GTID_SET，超时回退主库）或代理因果读（ProxySQL binlog reader）；会话粘滞只是概率缓解；同时压低复制延迟本身。

**Q6：主从切换会不会丢数据？**
期望答案：分模式——异步可能丢；半同步 AFTER_SYNC 正常态不丢但降级窗口可能丢、AFTER_COMMIT 可能丢「已可见」事务；MGR 已提交不丢。计划内切换先同步再切不丢；任何切换都要 fencing 旧主防脑裂。

**Q7：并行复制怎么提升吞吐？为什么开了还延迟？**
期望答案：判定依据从库级（5.6）到组提交（5.7 LOGICAL_CLOCK）到行级 writeset（5.7.22/8.0），不相交事务并行重放，preserve_commit_order 保证提交顺序。还延迟查：大事务/DDL 串行、热点行冲突、无主键表放大、COMMIT_ORDER 未换 WRITESET、从库资源。

**Q8：Seconds_Behind_Master 为什么不准？**
期望答案：它是「当前时间 − 正在重放事件的主库时间戳」，时钟偏移只在 IO 线程启动时算一次；网络慢时 SQL 追上 IO 显示 0；MTS 下基于 checkpoint 低水位跳动；NULL/0 各有特定条件。用 pt-heartbeat 与 GTID 集合差替代。

**Q9：MGR 多主为什么事务会被回滚？**
期望答案：乐观执行、提交时认证；全序在后的并发冲突事务在发起节点回滚、其他节点丢弃（first-commit-wins），应用需重试；单主模式无此问题。

**Q10：有了从库为什么还要备份？**
期望答案：复制同步一切变更包括误删；备份 + binlog 才能时间点恢复；延迟从库只是误操作的缓冲，不是备份体系。

---

## 11. 参考资料

官方文档（MySQL 8.0 Reference Manual，另有 8.4 对应章节）：

- Replication 总览与实现：<https://dev.mysql.com/doc/refman/8.0/en/replication.html>
- GTID 概念 / auto_position / 限制：<https://dev.mysql.com/doc/refman/8.0/en/replication-gtids.html>、<https://dev.mysql.com/doc/refman/8.0/en/replication-gtids-auto-positioning.html>、<https://dev.mysql.com/doc/refman/8.0/en/replication-gtids-restrictions.html>
- 半同步：<https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html>（安装/配置/监控三个子节）
- 组复制：<https://dev.mysql.com/doc/refman/8.0/en/group-replication.html>（要求、限制、流控、故障响应、网络分区、系统变量各子节）
- 复制选项与变量：<https://dev.mysql.com/doc/refman/8.0/en/replication-options-replica.html>、<https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html>
- SHOW REPLICA STATUS（SBM 语义）：<https://dev.mysql.com/doc/refman/8.0/en/show-replica-status.html>
- 行查找算法：<https://dev.mysql.com/doc/refman/8.0/en/replication-features-row-searches.html>
- GTID 函数：<https://dev.mysql.com/doc/refman/8.0/en/gtid-functions.html>
- 8.4 变更（术语移除、默认值变化）：<https://dev.mysql.com/doc/refman/8.4/en/mysql-nutshell.html>、<https://dev.mysql.com/doc/refman/8.4/en/added-deprecated-removed.html>
- InnoDB ReplicaSet / 强切：<https://dev.mysql.com/doc/mysql-shell/8.0/en/mysql-innodb-replicaset.html>、<https://dev.mysql.com/doc/mysql-shell/8.0/en/force-replicaset-primary.html>
- 官方博客：*Improving the Parallel Applier with Writeset-based Dependency Tracking*、*Performance Improvements in MySQL 8.0 Replication*（dev.mysql.com/blog-archive）
- ProxySQL 因果读：<https://proxysql.com/documentation/mysql-binlog-reader/>、<https://www.proxysql.com/blog/proxysql-gtid-causal-reads/>
- Percona pt-heartbeat：<https://docs.percona.com/percona-toolkit/pt-heartbeat.html>

源码锚点（MySQL 8.0，mysql/mysql-server 分支 8.0）：

| 锚点 | 内容 |
| --- | --- |
| `sql/binlog.cc#MYSQL_BIN_LOG::ordered_commit` | 组提交四阶段（Stage#0 提交顺序 / FLUSH / SYNC / COMMIT），半同步 after_flush / after_sync / after_commit 钩子位置 |
| `sql/rpl_slave.cc#handle_slave_io` / `#queue_event` | IO 线程主循环、写 relay log、server_id 过滤 |
| `sql/rpl_slave.cc#handle_slave_sql` / `#exec_relay_log_event` / `#apply_event_and_update_pos` | SQL 线程重放链路 |
| `sql/rpl_slave.cc#handle_slave_worker`、`sql/rpl_rli_pdb.cc#slave_worker_exec_job_group` | MTS worker 执行 |
| `sql/rpl_rli.cc#mts_checkpoint_routine`、`Relay_log_info::reset_notified_checkpoint` | GAQ 低水位推进、SBM 时间戳更新 |
| `sql/rpl_gtid.cc`（`Gtid_set` / `Gtid_state`） | GTID 集合与状态维护 |
| `plugin/semisync/semisync_master_plugin.cc#repl_semi_report_binlog_update` / `#repl_semi_report_commit`、`semisync_master.cc#ReplSemiSyncMaster::commitTrx` / `#writeTranxInBinlog` / `#readSlaveReply`、`semisync_master_ack_receiver.cc#Ack_receiver::run` | 半同步等待/登记/收 ack（8.0.26+ 新插件对应 semisync_source* 文件） |

**核验说明（未验证项）**：本文版本归属与参数默认值均对照官方文档/发布说明核实；源码锚点中 `ordered_commit`、`handle_slave_io/sql`、`mts_checkpoint_routine`、半同步插件函数经官方 doxygen、worklog（WL#1720、WL#4398、WL#6813、WL#14194）与官方 bug 报告堆栈交叉核实。两处未能触达一手源码逐行确认：① `rpl_gtid.cc` 的函数级锚点（文中仅引用到文件与类名）；② 8.4 中 `rpl_slave.cc → rpl_replica.cc`、`handle_slave_io → handle_replica_io` 的文件/函数重命名（依据 WL#14194 的重命名范围推断，未逐行核对 8.4 源码）。另：`slave_checkpoint_period` / `slave_checkpoint_group` 的默认值（社区资料常引 300ms / 512）未在官方页面核实，本文只引用参数名不引用默认值。

---

## 附：一页速记

1. **三线程两日志**：dump 推 binlog → IO 写 relay log → SQL 重放；默认异步，主库提交不等从库。
2. relay log 解耦接收与重放；两个水位（Read/Exec、Retrieved/Executed GTID）之差定位延迟在接收侧还是重放侧。
3. **ROW + GTID 是标配**：ROW 确定性重放（8.0 默认），binlog_row_image 控制 image 大小（MINIMAL 要求主从结构一致）。
4. GTID = uuid:gno；auto_position 发送 executed∪received 集合，主库按 Previous_gtids 定位补发；切换只需指向新主。
5. GTID 限制：非事务引擎混用、8.0.21 前 CREATE TABLE...SELECT、skip_counter 不可用（空事务跳过）；防 errant transaction 与 binlog 过早 purge。
6. **半同步只确认「收到」**（relay log 落盘），不确认重放；AFTER_SYNC（默认）无损，AFTER_COMMIT 有「读到可能丢的数据」窗口。
7. 半同步超时（默认 10s）**降级异步**；监控 Rpl_semi_sync_master_status/no_tx，enabled=1 ≠ 正在半同步；无损切换后旧主丢弃。
8. **MGR = XCom（Paxos 变体）多数派全序 + 行级认证**；广播同步、重放异步；单主自动选主，多主冲突后到者回滚。
9. MGR：n=2f+1、≤9 成员、必须 InnoDB+PK+ROW+GTID；少数派阻塞写防脑裂；流控 QUOTA 阈值 25000；8.4 默认一致性 BEFORE_ON_PRIMARY_FAILOVER。
10. **并行复制三代**：5.6 库级 → 5.7 LOGICAL_CLOCK（组提交）→ 5.7.22/8.0 WRITESET（行哈希不相交即并行）；8.0.27 起默认 4 worker + 保序提交；8.4 固定 WRITESET。
11. MTS：coordinator 分发、worker 执行、checkpoint 推 LWM；Exec 位点是低水位；preserve_commit_order 防从库出现主库没有的中间态。
12. **无主键表放大**：binlog 不含隐藏 ROW_ID；5.7 每行一次全表扫描，8.0 哈希扫描每批次一次；根治加主键。
13. **SBM 不可靠**：时间戳差 + 一次性时钟偏移 + MTS 低水位；慢网络显示 0；用 pt-heartbeat 和 GTID 集合差。
14. **写后读**：关键读走主；GTID 等待（OWN_GTID + WAIT_FOR_EXECUTED_GTID_SET）或 ProxySQL 因果读是强保证；粘滞窗口只是缓解。
15. **切换丢不丢看提交路径**：异步可能丢、半同步看等待点与降级窗口、MGR 已提交不丢；fencing 旧主防脑裂；MHA 已停维、Orchestrator 已归档，官方路线是 InnoDB Cluster（自动）/ ReplicaSet（手动）。
16. **复制 ≠ 备份**：误删会同步到所有从库；备份 + binlog 时间点恢复才是兜底，延迟从库是缓冲。