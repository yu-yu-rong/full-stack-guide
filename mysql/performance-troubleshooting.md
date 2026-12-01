# MySQL 性能排查实战：从慢查询到实例级异常

> 一句话概括：性能排查的本质是「先定位段，再定位根因」——用 USE 看哪个资源饱和、用 RED 看哪类请求变慢，用慢查询日志与 performance_schema 钉住 SQL，用 data_locks / INNODB_TRX 钉住阻塞事务，最后才轮到配置与容量；每个结论都要有命令输出作证，每次修复都要对基线复测。

预计阅读时间：大约 95 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 MySQL 8.0（InnoDB）为基线，源码锚点采用「源码文件#函数名」或 performance_schema / sys 表名，均对照官方文档（dev.mysql.com，核验时使用其 Oracle 镜像 docs.oracle.com/cd/E17952_01/mysql-8.0-en/）与 mysql/mysql-server 8.0 分支源码；8.4 LTS / 9.x 差异在相关小节单独注明，9.x 未逐项核验。执行计划与优化器细节见 [查询优化与执行计划](query-optimization-and-explain.md)，锁规则与死锁机制见 [锁体系与死锁](locking-and-deadlock.md)，Buffer Pool 与刷脏机制见 [Buffer Pool 与内存](buffer-pool-and-memory.md)，复制原理见 [复制与高可用](replication-and-high-availability.md)；操作系统侧的 USE 方法通论见 [Linux 性能排查实战](../operating-system/linux-performance-troubleshooting.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 MySQL 运维 | 1.1~1.2、2.1~2.3、第 13 章 | 慢日志怎么开、PROCESSLIST 怎么看、常见现象对应哪些工具 |
| 中级 / 日常开发排障 | 全部，重点 2.4~2.6、第 3~9 章、第 10 章 | 七个典型案例的「现象 → 定位 → 根因 → 修复」全链路，可直接照抄的命令 |
| 高级 / 准备面试 | 1.4、3.1、4.2、5.2、10.2、第 12 章、第 13 章 | 计划突变的机制、刷脏 stall 的量化、history list 与 purge、工具边界与追问 |
| 选型 / 做容量与治理 | 第 11 章、第 12 章、5.3、6.4、9.3 | 压测方法、连接池 sizing、监控指标清单、参数取舍 |

目录：

1. 方法论：USE 看资源、RED 看请求、基线定异常
2. 工具链：六类武器与速查表
3. 案例一：突然慢查询——计划、缓存、锁、刷脏四种根因
4. 案例二：CPU 飙高
5. 案例三：IO 瓶颈与写入 stall
6. 案例四：连接打满
7. 案例五：内存失控与 OOM
8. 案例六：锁等待与死锁
9. 案例七：主从延迟
10. 锁与长事务定位深挖
11. 容量与压测
12. 边界与常见误区
13. 高频追问集
14. 参考资料

附：一页速记

---

## 1. 方法论：USE 看资源、RED 看请求、基线定异常

**结论**：排障的第一步不是打开慢查询日志，而是回答「慢在哪一段」。USE（Utilization / Saturation / Errors）从资源侧自底向上找饱和点，RED（Rate / Errors / Duration）从请求侧自顶向下找异常面；两者交叉，再与基线对比，才能把「感觉慢」变成「某资源在某时刻饱和」或「某类 SQL 的某统计量偏离基线」。

### 1.1 USE：把 MySQL 映射到四类资源

USE 方法对每一类资源问三个问题：利用率（ busy 的时间占比）、饱和度（排队/额外工作量）、错误。MySQL 场景的映射表：

| 资源 | Utilization（利用率） | Saturation（饱和度） | Errors（错误） | MySQL 侧观测点 |
| --- | --- | --- | --- | --- |
| CPU | `top` / `mpstat` 的 %usr+%sys | 运行队列长度（`vmstat` 的 r 列）、`Threads_running` 对比核数 | — | `performance_schema.events_waits_summary_global_by_event_name`（latch 等待） |
| 内存 | `free` 的 used、mysqld RSS | swap 的 si/so（`vmstat`）、缺页 | OOM killer（`dmesg`） | `sys.memory_global_by_current_bytes`、`/proc/<pid>/status` 的 VmSwap |
| 磁盘 | `iostat -x` 的 %util | await、avgqu-sz、InnoDB pending IO | error log 中的 IO 错误 | `Innodb_buffer_pool_wait_free`、SHOW ENGINE INNODB STATUS 的 FILE I/O 段 |
| 网络 | `sar -n DEV` 带宽占比 | TCP 重传、连接队列溢出 | `Aborted_connects`、连接超时 | `Threads_connected` 增速、客户端侧埋点 |

MySQL 还有几类「引擎内资源」，同样适用 USE 三问：

| 引擎内资源 | 利用率 | 饱和度 | 典型异常 |
| --- | --- | --- | --- |
| Buffer Pool | 命中率（`Innodb_buffer_pool_read_requests` vs `Innodb_buffer_pool_reads`） | 脏页比例、free page 不足（`Innodb_buffer_pool_wait_free`） | 冷缓存、刷脏 stall（第 3、5 章） |
| redo 容量 | checkpoint age / 容量 | 逼近容量触发同步刷脏 | 写入周期性抖动（5.2） |
| 连接 | `Threads_connected` / `max_connections` | 连接池排队、MDL 队列 | 1040 打满（第 6 章） |
| 行锁 | `Innodb_row_lock_current_waits` | 等待链长度、`Innodb_row_lock_time_avg` | 1205/1213（第 8 章） |

### 1.2 RED：把实例看作一个请求处理器

| 维度 | MySQL 口径 | 采集方式 |
| --- | --- | --- |
| Rate | QPS ≈ `Questions` 增量/秒；TPS ≈ (`Com_commit`+`Com_rollback`) 增量/秒；按语句细分用 `Com_select/insert/update/delete` | `SHOW GLOBAL STATUS` 两次采样求差 |
| Errors | `Slow_queries` 增速、1205（锁等待超时）/1213（死锁）计数、`Aborted_connects` | 状态变量 + error log + `innodb_print_all_deadlocks` |
| Duration | 客户端 P99（业务视角）；服务端按 SQL 指纹的均值/最大值（`events_statements_summary_by_digest`）、`sys.statements_with_runtimes_in_95th_percentile` | 客户端埋点 + performance_schema |

两个口径提醒：

- `Questions` 只计客户端发来的语句（不含存储程序内部语句），与 `Com_*` 之和的口径略有差异，做基线时固定用一种。
- performance_schema 的 digest 聚合是**自启动/上次 TRUNCATE 以来的累计值**，不是时间窗口值。要看「最近 5 分钟」的画像，要么定期采样求差，要么 `TRUNCATE TABLE performance_schema.events_statements_summary_by_digest` 后重新积累（会丢历史，生产慎用）。

### 1.3 建立基线：没有基线就没有「异常」

「CPU 80%」本身不是异常——大促时 80% 是常态，凌晨 80% 才是事故。基线要回答：正常时段这些指标是多少？

```sql
-- 一次性采集核心状态变量（间隔 10s 采两次，差值/10 即速率）
SHOW GLOBAL STATUS WHERE Variable_name IN (
  'Questions','Com_commit','Com_rollback','Com_select','Com_insert','Com_update','Com_delete',
  'Slow_queries','Threads_running','Threads_connected','Threads_created','Connections',
  'Aborted_connects','Max_used_connections',
  'Innodb_buffer_pool_reads','Innodb_buffer_pool_read_requests',
  'Innodb_buffer_pool_pages_dirty','Innodb_buffer_pool_wait_free',
  'Innodb_row_lock_waits','Innodb_row_lock_time_avg','Innodb_row_lock_current_waits',
  'Innodb_os_log_fsyncs','Created_tmp_disk_tables','Sort_merge_passes');
```

建议固化的基线清单：

| 指标 | 健康参考（需按业务校准） | 说明 |
| --- | --- | --- |
| QPS / TPS | 与昨日同时段 ±20% 内 | 突变先查流量与发布 |
| 客户端 P99 | 业务 SLO | 服务端均值正常不代表长尾正常 |
| Slow_queries 增速 | 接近 0 或稳定低值 | 突增即信号 |
| Buffer Pool 命中率 | >99%（OLTP） | 1 - reads/read_requests；**高命中率不等于健康**（12.6） |
| Threads_running | 个位数~核数量级 | 持续远高于核数说明在排队或等锁 |
| history list length | 数千以内 | 持续上万查长事务（10.2） |
| checkpoint age | 远小于 redo 容量 | 逼近容量即写入 stall 前兆（5.2） |

异常对比的两个坐标：**时间**（昨日同时段、上周同日，排除周期性任务）与**变更**（发布、DDL、统计信息重算、备份窗口、参数调整、扩缩容）。绝大多数「突然变慢」都能在这两条线上找到交点。

### 1.4 排查路径：现象 → 资源 → SQL → 锁 → 配置

```mermaid
flowchart TD
    A["现象：P99 升高 / 超时 / 报错"] --> B["USE 扫资源<br/>CPU / 内存 / 磁盘 / 网络"]
    B -->|"某资源饱和"| C["定位消耗者<br/>perf top / iostat / VmSwap"]
    B -->|"资源都正常"| D["RED 看请求<br/>digest 画像 + 慢日志"]
    C --> D
    D -->|"找到坏 SQL"| E["EXPLAIN ANALYZE / optimizer_trace<br/>→ 第 3、4 章"]
    D -->|"SQL 都正常但执行慢"| F{"在等什么?"}
    F -->|"行锁"| G["data_lock_waits → INNODB_TRX<br/>→ 第 8、10 章"]
    F -->|"MDL"| H["metadata_locks<br/>→ 第 6 章"]
    F -->|"IO / latch"| I["SHOW ENGINE INNODB STATUS<br/>→ 第 5 章"]
    F -->|"连接排队"| J["PROCESSLIST / 连接池<br/>→ 第 6 章"]
    E --> K["修复 → 对基线复测"]
    G --> K
    H --> K
    I --> K
    J --> K
```

路径的纪律：**每一层都要拿到证据再下沉**。资源层没有饱和证据，就不要急着调 `innodb_io_capacity`；SQL 层没有 digest/慢日志证据，就不要急着加索引。

### 1.5 边界

- 指标必须结合基线与采样窗口：累计值（如 `Innodb_row_lock_time_avg` 是自启动以来的平均）会被历史稀释，突变要看增量。
- 单指标不能定罪：命中率高可能只是请求量小；`Threads_running` 高可能是正常忙碌，也可能是锁堆积——区分靠 State 与等待事件。
- 客户端慢 ≠ 服务端慢：连接池排队、网络 RTT、结果集传输都在服务端统计之外，先对齐两侧时间线（与 Redis 排障的「四段延迟」同构，见 [Redis 性能排障](../redis/performance-and-troubleshooting.md) 第 1 章的思路）。

---

## 2. 工具链：六类武器与速查表

### 2.0 工具速查

| 工具 | 视角 | 回答什么问题 | 开销 | 入口 |
| --- | --- | --- | --- | --- |
| 慢查询日志 + mysqldumpslow / pt-query-digest | 语句 | 哪些 SQL 超阈值、长什么样 | 低（写文件） | `slow_query_log` |
| SHOW [FULL] PROCESSLIST / sys.session | 会话快照 | 现在谁在跑、卡在什么 State | 传统实现有全局 mutex；PFS 实现无 | `performance_schema_show_processlist` |
| SHOW ENGINE INNODB STATUS | 引擎快照 | 事务/锁/信号量/刷脏/日志的全景 | 生成有开销，输出限 1MB | `innodb_status_output` |
| performance_schema | 语句/等待/锁/内存 | 按指纹聚合、等待事件、锁等待图 | 百分之几量级，可配置 | `setup_instruments` / `setup_consumers` |
| sys schema | PFS 的可读封装 | 一条 SQL 拿到 Top SQL / 冗余索引 / 锁等待 | 同 PFS | `sys.statement_analysis` 等 |
| EXPLAIN ANALYZE / optimizer_trace | 单条 SQL | 估算 vs 实际、优化器为什么这么选 | **真实执行**；trace 有内存上限 | 见 2.6 |

### 2.1 慢查询日志：第一把尺子

配置语义（均为 8.0 官方口径）：

| 参数 | 默认 | 语义与要点 |
| --- | --- | --- |
| `slow_query_log` | OFF | 运行时 `SET GLOBAL slow_query_log=ON` 即开 |
| `long_query_time` | 10（秒） | 最小 0，**支持微秒精度**（如 0.1）；默认 10s 对 OLTP 太松，建议按目标 P99 的 1~2 倍设（如 0.1~0.5s） |
| `log_output` | FILE | FILE / TABLE（写 `mysql.slow_log` 表）/ NONE，可组合 |
| `log_queries_not_using_indexes` | OFF | 未用索引的查询也记录；**表少于 2 行时豁免**；噪声大，配合 throttle 用 |
| `log_throttle_queries_not_using_indexes` | 0（不限） | 每分钟限流：首条开启 60s 窗口，窗口内最多记 N 条，超出部分窗口结束时汇总一条 |
| `min_examined_row_limit` | 0 | 检查行数低于此值不记录，可过滤小表噪声 |
| `log_slow_admin_statements` | OFF | 开启后 ALTER/ANALYZE/OPTIMIZE 等管理语句也计入 |
| `log_slow_extra` | OFF（8.0.14+） | FILE 输出追加 Thread_id、Errno、Killed、Bytes_sent、Sort_rows、Created_tmp_disk_tables、Start/End 等字段；TABLE 输出不受影响 |
| `log_timestamps` | UTC | 日志时间戳时区；建议 SYSTEM 以便与业务日志对齐 |
| `log_slow_replica_statements` | OFF（8.0.26+，旧名 `log_slow_slave_statements`） | 从库回放语句是否记慢日志；ROW 格式下无效 |

一条典型记录：

```text
# Time: 2026-11-30T10:23:45.123456Z
# User@Host: app[app] @ 10.0.1.5 []  Id: 12345
# Query_time: 2.531204  Lock_time: 0.000112  Rows_sent: 20  Rows_examined: 1843201
SET timestamp=1796034225;
SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;
```

字段解读与一个高频误区：

- `Query_time` 是语句执行时间；`Rows_examined` 是 server 层检查的行数（不含引擎内部处理），`Rows_examined >> Rows_sent` 是坏 SQL 的第一信号。
- 官方明确：「The time to acquire the initial locks is not counted as execution time」——**`Lock_time` 只记录语句开始时的初始锁获取，InnoDB 行锁等待发生在执行期间，计入 `Query_time` 而不是 `Lock_time`**。所以「Lock_time 很小」不能排除行锁等待；Percona Server 的扩展慢日志专门增加 `InnoDB_rec_lock_wait` 字段补这个盲区，社区版要看行锁等待得靠 `data_lock_waits` / `Innodb_row_lock_*`（第 8 章）。
- 慢日志在**语句执行完且锁释放后**才写入，日志顺序不等于执行顺序；8.0.14 起 `SET timestamp` 记录的是语句开始执行的时间。

聚合分析：

```bash
# mysqldumpslow：按总耗时取 Top 10（-s t 总时间 / at 平均时间 / c 次数 / r 行数；-g 过滤）
mysqldumpslow -s t -t 10 /var/lib/mysql/host-slow.log
mysqldumpslow -s c -t 10 -g "orders" /var/lib/mysql/host-slow.log

# pt-query-digest：按指纹聚合，默认按 Query_time:sum 排序，--limit 默认 95%:20
pt-query-digest --order-by Query_time:sum --limit 10 /var/lib/mysql/host-slow.log
pt-query-digest --since '2026-11-30 10:00:00' --until '2026-11-30 11:00:00' slow.log
```

pt-query-digest 的 profile 表给每个指纹的总响应时间占比、调用次数、R/Call、V/M（方差/均值，识别毛刺型 SQL），并附最坏样本与 `SHOW CREATE TABLE` / `EXPLAIN` 快捷命令——比 mysqldumpslow 适合做正式报告。它还能分析 `SHOW PROCESSLIST` 输出与 tcpdump 抓包（`--processlist h=host1`），但不支持直接读 performance_schema。

### 2.2 SHOW PROCESSLIST 与 State 速查

```sql
SHOW FULL PROCESSLIST;   -- 不加 FULL 时 Info 只显示前 100 字符
```

| State | 含义（官方口径） | 排障指向 |
| --- | --- | --- |
| `Sending data` | 读取并处理 SELECT 的行、向客户端发送；常伴随大量磁盘读，是查询生命周期中最长的状态。**8.0.17 起不再单独显示，并入 `Executing`** | 大扫描/回表多；别被名字骗了，它不是「网络发送慢」 |
| `statistics` | 优化器正在计算统计以生成执行计划；长时间停留通常说明服务器被其他工作拖成 disk-bound | 计划生成慢：index dive 多、统计信息读盘（3.1） |
| `Copying to tmp table` | 结果正在拷入内存临时表 | GROUP BY/DISTINCT/UNION 物化 |
| `Copying to tmp table on disk` | 临时结果集过大，正从内存转磁盘格式 | 磁盘临时表（第 4、7 章） |
| `Creating sort index` | 用内部临时表解析 SELECT（排序物化） | filesort |
| `Waiting for table metadata lock` | 等 MDL（`Waiting for <lock_type> lock` 家族之一） | DDL 被堵/堵人（第 6 章） |
| `Waiting for table flush` | 等所有线程关闭表（FLUSH TABLES 或表结构变更通知） | FLUSH/DDL 连锁 |
| `System lock` | 请求内部/外部表锁的通用状态 | 结合引擎判断 |
| `Searching rows for update` | UPDATE 先找齐匹配行（要改的列正是查找用的索引时） | 二级索引更新 |
| `waiting for handler commit` | 等待事务提交（区别于查询处理其他阶段） | redo/binlog fsync 慢（第 5 章） |
| `Sleep` | 会话空闲 | 大量 Sleep + 连接打满 → 连接池泄漏/配置（第 6 章） |

三个工程要点：

1. **传统 SHOW PROCESSLIST 持有全局 mutex 遍历线程管理器**，繁忙实例上频繁执行本身会加重卡顿。8.0.22 起提供基于 `performance_schema.processlist` 表的替代实现：`SET GLOBAL performance_schema_show_processlist=ON`，无 mutex、性能更好（源码 `sql_show.cc` 中 `use_pfs()` 分支：走 PFS 查询，否则回落 `mysqld_list_processes`）。`mysqladmin processlist` 同样受益；`INFORMATION_SCHEMA.PROCESSLIST` 不走该实现且已废弃。
2. 更推荐 `sys.session`（过滤后台线程）/ `sys.processlist`：基于 PFS threads 表，额外给出 `statement_latency`、`trx_latency`、`trx_state`、`rows_examined`、`tmp_disk_tables`、`current_memory` 等列，一条 SQL 看清「谁在跑、跑多久、开了什么事务」。
3. 连接打满时仍能进实例：MySQL 为持有 `CONNECTION_ADMIN`（或旧 `SUPER`）权限的账号**保留一个额外连接**；8.0.14 起还有独立管理端口 `admin_port`。别把这个权限发给所有业务账号。

### 2.3 SHOW ENGINE INNODB STATUS：引擎听诊器

```sql
SHOW ENGINE INNODB STATUS\G
```

输出分段与排障用途（源码 `srv0srv.cc#srv_printf_innodb_monitor` 逐段渲染）：

| 段 | 关键内容 | 排障用途 |
| --- | --- | --- |
| BACKGROUND THREAD | srv_master_thread 循环计数 | 后台线程活跃度 |
| SEMAPHORES | mutex/rw-lock 的 spin/wait 统计、正在等信号量的线程栈 | **latch 竞争**（AHI、buf_pool 等），CPU 高但 SQL 不坏时看这里（4.2） |
| LATEST DETECTED DEADLOCK | 最近一次死锁的两个事务、各自持有/等待的锁、被回滚者 | 死锁复盘（8.3） |
| TRANSACTIONS | 活跃事务列表、锁等待、`History list length`、purge 进度 | 长事务、锁链、purge lag（第 10 章） |
| FILE I/O | IO 线程状态、pending IO、读写统计 | IO 饱和（第 5 章） |
| INSERT BUFFER AND ADAPTIVE HASH INDEX | change buffer 合并、AHI 命中率 | AHI 是否有效（4.2） |
| LOG | log sequence number、flushed up to、last checkpoint | **checkpoint age** 量化（5.2） |
| BUFFER POOL AND MEMORY | 命中率（`Buffer pool hit rate 1000 / 1000`）、脏页数、LRU、free | 冷缓存、刷脏压力（3.2、5.1） |
| ROW OPERATIONS | 行操作速率、InnoDB 内查询数/排队数 | 引擎内并发水位 |

边界与用法：

- 输出是**快照**，per-second 均值基于「距上次打印的秒数」；两次执行对比才有速率意义。`SHOW ENGINE INNODB STATUS` 输出**限 1MB**（写 stderr 的周期输出不受此限）。
- 周期输出：`SET GLOBAL innodb_status_output=ON`（每 ~15s 写 error log/stderr，源码 `srv0srv.cc#srv_monitor_thread`）；`innodb_status_output_locks=ON` 追加每事务锁明细。官方警告：**生成输出有性能损耗，用完即关**，否则 error log 会暴涨。
- 需要历史趋势时，用 `information_schema.INNODB_METRICS` 计数器（2.4）或状态变量采集，而不是反复 SHOW。

### 2.4 performance_schema：按指纹与事件聚合

核心表速查：

| 表 | 内容 | 典型用法 |
| --- | --- | --- |
| `events_statements_summary_by_digest` | 按 SQL 指纹聚合：次数、总/均/最大耗时、rows_sent/examined、临时表、排序、无索引计数 | Top SQL 画像 |
| `events_statements_current` / `_history` / `_history_long` | 会话当前/最近/更长历史的语句 | 找 idle 会话最后执行的 SQL（8.2）；history_long 的 consumer 默认 NO |
| `events_waits_summary_global_by_event_name` | 按等待事件（latch/mutex/IO）聚合 | CPU 高时找 latch 热点（4.2） |
| `data_locks` / `data_lock_waits` | InnoDB 持锁明细 / 锁等待图 | 行锁阻塞定位（第 8 章）；**无需开启任何 instrument，服务器已有信息，无额外采集开销**；8.0.1 起取代已移除的 `INFORMATION_SCHEMA.INNODB_LOCKS/INNODB_LOCK_WAITS` |
| `metadata_locks` | MDL 持有与等待（PENDING/GRANTED） | DDL 阻塞（第 6 章）；instrument `wait/lock/metadata/sql/mdl` **8.0 默认开启** |
| `threads` / `processlist` | 线程/会话（含后台线程） | 与 PROCESSLIST_ID 互查；processlist 表 8.0.22+ |
| `table_io_waits_summary_by_index_usage` | 按表/索引的 IO 等待计数 | sys.schema_unused_indexes 的底表 |
| `memory_summary_global_by_event_name` | 按分配点的内存用量 | 内存账本（第 7 章） |
| `replication_applier_status_by_worker` | 并行回放各 worker 状态 | 主从延迟（第 9 章） |
| `innodb_redo_log_files`（8.0.30+） | 各 redo 文件的 LSN 区间 | checkpoint 推进观察（5.2） |

Top SQL 画像示例（PFS 计时单位是皮秒，除以 1e12 得秒）：

```sql
SELECT SCHEMA_NAME, DIGEST_TEXT, COUNT_STAR,
       ROUND(SUM_TIMER_WAIT/1e12, 2)  AS total_s,
       ROUND(AVG_TIMER_WAIT/1e9, 2)   AS avg_ms,
       ROUND(MAX_TIMER_WAIT/1e9, 2)   AS max_ms,
       SUM_ROWS_EXAMINED, SUM_ROWS_SENT,
       SUM_CREATED_TMP_DISK_TABLES, SUM_SORT_MERGE_PASSES, SUM_NO_INDEX_USED
FROM performance_schema.events_statements_summary_by_digest
ORDER BY SUM_TIMER_WAIT DESC LIMIT 10;
```

配置与开销边界：

- 采集由 `setup_instruments`（采集点）与 `setup_consumers`（落表）两级开关控制；`events_statements_history_long` 等 consumer 默认关闭，按需开。
- PFS 内存自动 sizing（启动时按 max_connections 等推算），**运行时不能改尺寸**，只能重启；高连接数实例 PFS 本身可占数百 MB（第 7 章）。
- 官方与社区经验：默认配置开销在百分之几量级；不要为了排障一次性开启全部 instrument——计数器本身有运行时开销（INNODB_METRICS 页原话：use counters conservatively on production servers）。

### 2.5 sys schema：一条 SQL 的排障入口

sys 是 PFS 的可读封装（视图名均经官方对象索引核验）：

| 视图 | 用途 |
| --- | --- |
| `sys.statement_analysis` | Top SQL：exec_count、total/avg/max_latency、rows_examined_avg、tmp_disk_tables、full_scan、digest |
| `sys.statements_with_full_table_scans` | 全扫描语句清单（no_index_used_pct） |
| `sys.statements_with_runtimes_in_95th_percentile` | 落在 P95 长尾的语句 |
| `sys.statements_with_temp_tables` | 临时表（尤其磁盘临时表）大户 |
| `sys.schema_unused_indexes` | 无 IO 事件的索引（object_schema/object_name/index_name） |
| `sys.schema_redundant_indexes` | 冗余索引 + 现成的 `sql_drop_index` 语句 |
| `sys.schema_index_statistics` | 按索引的读写行数/延迟 |
| `sys.innodb_lock_waits` | 行锁等待：waiting/blocking 双方 pid、query、trx 年龄、`sql_kill_blocking_query/connection` |
| `sys.schema_table_lock_waits` | MDL 等待：waiting/blocking pid 与锁类型（**无 blocking_query 列**，需回 threads 查） |
| `sys.session` / `sys.processlist` | 会话画像（前者过滤后台线程） |
| `sys.metrics` | 状态变量 + INNODB_METRICS 等的统一指标视图 |
| `sys.memory_global_by_current_bytes` | 按分配点的当前内存占用 |
| `sys.innodb_buffer_stats_by_table` | 各表占 Buffer Pool 的页数 |

```sql
-- 总耗时 Top 10（已格式化时间）
SELECT query, db, exec_count, total_latency, avg_latency,
       rows_examined_avg, tmp_disk_tables, full_scan
FROM sys.statement_analysis ORDER BY total_latency DESC LIMIT 10;

-- 冗余索引与删除语句
SELECT table_schema, table_name, redundant_index_name, sql_drop_index
FROM sys.schema_redundant_indexes;
```

边界：sys 视图的数据来自 PFS，**重启或 TRUNCATE 底表即清零**；`x$` 前缀版本给原始数值（便于程序处理），无前缀版本给格式化字符串。`schema_unused_indexes` 官方提醒：实例运行时间足够长、负载有代表性时才有意义（12.4）。

### 2.6 EXPLAIN ANALYZE 与 optimizer_trace

- `EXPLAIN ANALYZE`（8.0.18+）**真实执行语句**，按迭代器输出 actual time（毫秒）/rows/loops 与估算对比，只用 TREE 格式（FORMAT=JSON/TRADITIONAL 直接报错）；8.0.20 起可被 KILL QUERY 中断。对写语句慎用——它真的会写。
- `optimizer_trace` 记录优化器的决策过程（为什么选这个索引、这个连接顺序）：

```sql
SET optimizer_trace='enabled=on';
SELECT ...;   -- 目标语句
SELECT * FROM information_schema.OPTIMIZER_TRACE\G
SET optimizer_trace='enabled=off';
```

两者的字段级精读、统计信息机制与调优工作流见 [查询优化与执行计划](query-optimization-and-explain.md)，本文只在案例中引用其结论。

---

## 3. 案例一：突然慢查询——计划、缓存、锁、刷脏四种根因

**现象**：同一条 SQL、同样的流量，P99 从 5ms 跳到 500ms；慢日志条数突增，但代码没发布。

**定位总入口**：先做两个对比——

```sql
-- ① 计划是否变了：估算 vs 实际
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;

-- ② 资源是否变了：物理读与锁等待是否突增
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_reads';
SHOW GLOBAL STATUS LIKE 'Innodb_row_lock_current_waits';
SELECT * FROM sys.innodb_lock_waits;
```

按证据分流到四个根因：

| 证据 | 根因 | 小节 |
| --- | --- | --- |
| EXPLAIN 的 key/rows 与昨天不同，actual rows 远超估算 | 执行计划突变 | 3.1 |
| `Innodb_buffer_pool_reads` 突增、命中率骤降，时间点紧跟重启/切换 | Buffer Pool 冷 | 3.2 |
| `sys.innodb_lock_waits` 非空，State 大量锁等待 | 锁等待 | 3.3 |
| `Innodb_buffer_pool_wait_free` 增长、checkpoint age 逼近容量、写毛刺 | 刷脏 stall | 3.4 |

### 3.1 执行计划突变（统计信息）

**定位**：

```sql
SHOW INDEX FROM orders;                        -- Cardinality 是否异常
SELECT * FROM mysql.innodb_index_stats
WHERE table_name='orders';                     -- 持久化统计的采样值与更新时间
EXPLAIN FORMAT=TREE SELECT ...;                -- 与历史计划对比
```

**根因**：InnoDB 持久化统计默认采样 `innodb_stats_persistent_sample_pages=20` 页估算基数，`innodb_stats_auto_recalc=ON` 时**表变更超过 10% 行**触发后台重算——采样有随机性，大批量写入后重算可能让基数估算漂移，优化器在「索引扫描 + filesort」与「全表扫描」之间翻脸。另一类经典突变是 `ORDER BY ... LIMIT n` 场景：优化器误以为沿排序索引走很快就能凑够 n 行（8.0.21 起可用 `optimizer_switch='prefer_ordering_index=off'` 关闭该偏好）。等值区间估算还有 index dive 与统计信息的切换：IN 列表元素达到 `eq_range_index_dive_limit`（默认 200）时退回统计信息估算。机制详见 [查询优化与执行计划](query-optimization-and-explain.md)。

**修复**：

```sql
ANALYZE TABLE orders;                          -- 立即重算统计
-- 对倾斜列补直方图（8.0，按需生成，DML 不自动维护）
ANALYZE TABLE orders UPDATE HISTOGRAM ON user_id WITH 100 BUCKETS;
-- 计划仍不稳时用 hint 固定路径，或关闭 prefer_ordering_index 复测
```

**边界**：统计信息突变**非必现**——采样随机 + 触发阈值共同作用，复现要保留当时的 trace 与 `innodb_index_stats` 快照；ANALYZE TABLE 不是万灵药（12.5）。

### 3.2 Buffer Pool 冷（重启 / 主从切换 / 扩缩容）

**定位**：

```sql
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_read%';   -- reads 突增、命中率骤降
SHOW STATUS LIKE 'Innodb_buffer_pool_load_status';    -- 预热加载进度
SHOW STATUS LIKE 'Innodb_buffer_pool_dump_status';
```

**根因**：重启、故障切换或调整 `innodb_buffer_pool_size` 后缓存为空，所有读落到磁盘，P99 整体抬升一个数量级，直到热数据重新装填。

**修复**：8.0 默认已开 `innodb_buffer_pool_dump_at_shutdown=ON` + `innodb_buffer_pool_load_at_startup=ON`（dump 最近使用的 `innodb_buffer_pool_dump_pct=25`% 页），确认没被关掉；切换场景提前在从库预热（跑代表性查询）；容量规划上让热数据集 ≤ Buffer Pool（第 11 章）。机制见 [Buffer Pool 与内存](buffer-pool-and-memory.md)。

### 3.3 锁等待

**定位与修复**：见第 8 章完整链路。突然慢查询里它的特征是：SQL 本身 EXPLAIN 正常、资源不饱和，但 `Threads_running` 堆积、`Innodb_row_lock_current_waits` 非零。

### 3.4 刷脏 stall

**定位与修复**：见第 5 章。特征是**写路径**周期性抖动、`Innodb_buffer_pool_wait_free` 增长、LOG 段 checkpoint age 逼近 redo 容量。

---

## 4. 案例二：CPU 飙高

**现象**：`top` 显示 mysqld %usr 接近核数上限，`Threads_running` 高；QPS 可能没涨，P99 却恶化。

### 4.1 定位：CPU、SQL、latch 三角对照

```bash
top -H -p $(pgrep -n mysqld)        # 哪些线程吃 CPU
perf top -p $(pgrep -n mysqld)      # 热点函数（row_search_mvcc / btr_cur_search / filesort 等）
```

```sql
-- 服务端视角：总耗时 Top SQL（2.4 的查询）+ 全扫描/临时表/排序信号
SELECT query, db, exec_count, total_latency, rows_examined_avg, full_scan
FROM sys.statement_analysis ORDER BY total_latency DESC LIMIT 10;
SELECT * FROM sys.statements_with_full_table_scans LIMIT 10;

-- latch 视角：等待事件 Top（AHI 分区 latch 的 key 为 btr_search_latch_key）
SELECT EVENT_NAME, COUNT_STAR, ROUND(SUM_TIMER_WAIT/1e12,2) AS total_s
FROM performance_schema.events_waits_summary_global_by_event_name
WHERE EVENT_NAME LIKE 'wait/synch/%' ORDER BY SUM_TIMER_WAIT DESC LIMIT 15;
```

再对照 SHOW ENGINE INNODB STATUS 的 SEMAPHORES 段（大量线程等 `btr0sea.cc` 的 rw-latch 是 AHI 竞争的直接证据）与 INSERT BUFFER AND ADAPTIVE HASH INDEX 段（AHI 命中/回退 B+ 树的比例）。

### 4.2 根因分流与修复

| 根因 | 证据 | 修复 |
| --- | --- | --- |
| ① 坏 SQL：全扫描 / filesort / 磁盘临时表 | digest 的 SUM_NO_INDEX_USED、SUM_SORT_MERGE_PASSES、SUM_CREATED_TMP_DISK_TABLES 高；rows_examined >> rows_sent；perf 热点在 row_search / filesort | 加索引/改写 SQL（[索引与 B+ 树](index-and-bplus-tree.md)、[查询优化](query-optimization-and-explain.md)）；临时表治理见第 7 章 |
| ② AHI latch 竞争 | SEMAPHORES 段大量 btr0sea rw-latch 等待；`INNODB_METRICS` 的 `adaptive_hash_searches_btree` 高（哈希没命中、回退 B+ 树） | 高并发等值/join 撞同一分区时，基准测试后 `SET GLOBAL innodb_adaptive_hash_index=OFF`；8.0 默认 8 分区（`innodb_adaptive_hash_index_parts`），**8.4 起 AHI 默认 OFF** |
| ③ 高并发短查询 | QPS 突增、Com_select 增速高、单条 SQL 都很快 | 缓存前置、限流；连接风暴查 thread cache（6.2）；社区版无 thread pool（Enterprise/Percona 才有），靠控制并发 |
| ④ 死锁检测开销 | 热点行高并发、SEMAPHORES 有 lock 相关等待 | 8.0.20+ 检测已后台化；极端热点场景评估 `innodb_deadlock_detect=OFF` + 调小 `innodb_lock_wait_timeout`（[锁体系与死锁](locking-and-deadlock.md) 5.5） |

### 4.3 边界

AHI 不是「关掉就快」——热点等值查询它能把 B+ 树下降省成 O(1) 哈希查找，官方建议开关各跑一遍基准再决定；`perf top` 看到的是符号热点，最终定罪仍要回到 digest 与等待事件。

---

## 5. 案例三：IO 瓶颈与写入 stall

**现象**：`iostat -x 1` 的 %util 接近 100、await 升高；写 QPS 上不去或周期性掉零；读路径也可能被拖累。

### 5.1 定位：先分清读 IO 还是写 IO

```sql
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_reads';      -- 读：物理读次数（缓存未命中）
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_pages_dirty';
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_wait_free';  -- 写：等 free page 的次数（stall 信号）
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_fsyncs';          -- redo fsync 次数
SHOW ENGINE INNODB STATUS\G                              -- FILE I/O 段 pending IO；LOG 段 checkpoint
```

8.0.30+ 可以直接量化 checkpoint age（redo 写满风险的权威指标）：

```sql
SHOW GLOBAL STATUS LIKE 'Innodb_redo_log%';
-- checkpoint age ≈ Innodb_redo_log_current_lsn - Innodb_redo_log_checkpoint_lsn
-- 与 innodb_redo_log_capacity（默认 100MB）对比；Innodb_redo_log_logical_size 即在用 redo 量
SELECT FILE_NAME, START_LSN, END_LSN FROM performance_schema.innodb_redo_log_files;
```

### 5.2 根因分流

| 根因 | 机制 | 修复 |
| --- | --- | --- |
| ① 脏页刷新跟不上 | 后台刷脏速率受 `innodb_io_capacity`（默认 200）/`innodb_io_capacity_max`（默认 2000）约束；自适应刷脏（`innodb_adaptive_flushing=ON`）按 redo 生成速率与脏页率（`innodb_max_dirty_pages_pct_lwm=10` 起预刷、`innodb_max_dirty_pages_pct=90` 上限）调节。突发写入超过刷脏能力 → free page 耗尽 → 用户线程同步等刷（`Innodb_buffer_pool_wait_free` 增长） | 按盘的实测 IOPS 调 `SET GLOBAL innodb_io_capacity=1000~2000`（SSD；官方：一般不超过 20000）；`innodb_flush_neighbors=0`（8.0 默认，SSD 最优）；page cleaner 线程 `innodb_page_cleaners=4` |
| ② redo 太小 → checkpoint stall | checkpoint age 逼近 redo 容量时，必须停下推进 checkpoint（刷脏），写入抖动甚至 stall | 8.0.30+ `SET GLOBAL innodb_redo_log_capacity=4G`（在线生效，#innodb_redo 目录 32 个文件自动重组）；旧版本改 `innodb_log_file_size` 需重启。机制见 [redo/undo 与 binlog](redo-undo-and-binlog.md) |
| ③ 大事务 | 单事务产生海量 redo/undo，提交时 binlog cache（`binlog_cache_size` 默认 32KB）溢出落盘，fsync 集中 | 拆批（如每 1000 行一提交）；监控 `Binlog_cache_disk_use`；长事务治理见第 10 章 |
| ④ swap | 内存超卖，页被换出，访问即磁盘 IO | `grep VmSwap /proc/$(pgrep -n mysqld)/status` 确认；降 BP/连接内存、`vm.swappiness=1`（第 7 章） |
| ⑤ 双 1 刷盘策略的代价 | `innodb_flush_log_at_trx_commit=1` + `sync_binlog=1` 每次提交两次 fsync，组提交可以摊薄但高并发小事务仍受限 | 这是**持久性换性能**的取舍，不是 bug；非金融场景评估 2/100 等组合前先明确丢数据窗口（[redo/undo 与 binlog](redo-undo-and-binlog.md)） |

### 5.3 复测与参数边界

**修复后复测**：`Innodb_buffer_pool_wait_free` 增速归零、checkpoint age 稳定在容量 50% 以下、iostat await 回落。

**边界**：`innodb_io_capacity` 不是越大越好——官方明确设太高会让数据过早被刷出 Buffer Pool、缓存收益下降；「周期性吞吐下跌」才需要调大，刷脏没落后反而应调小（官方 Optimizing InnoDB Disk I/O 页的判据：history list 低、change buffer 合并接近插入量、脏页率持续远低于上限）。

---

## 6. 案例四：连接打满

**现象**：应用报 `ERROR 1040 (HY000): Too many connections`；新请求全部超时，实例「看起来死了」。

### 6.1 定位

用保留的 CONNECTION_ADMIN 连接或 admin_port 进入：

```sql
SHOW GLOBAL STATUS LIKE 'Threads_connected';
SHOW GLOBAL STATUS LIKE 'Max_used_connections';
SHOW VARIABLES LIKE 'max_connections';          -- 默认 151
SHOW GLOBAL STATUS LIKE 'Aborted_connects';

-- 连接都被谁占着：按用户/主机/State 聚合
SELECT USER, HOST, COMMAND, STATE, COUNT(*) AS cnt
FROM performance_schema.processlist GROUP BY USER, HOST, COMMAND, STATE
ORDER BY cnt DESC;

-- MDL 队列（DDL 堵车的直接证据）
SELECT * FROM sys.schema_table_lock_waits\G
```

### 6.2 根因分流

| 根因 | 特征 | 修复 |
| --- | --- | --- |
| ① MDL 阻塞队列 | 一个 DDL 等 `Waiting for table metadata lock`，其后**所有**该表 DML 排队（MDL 队列公平性：EXCLUSIVE 请求挡住后续 SHARED）；`metadata_locks` 里 PENDING 的 EXCLUSIVE 后面跟着一串 PENDING 的 SHARED_READ/WRITE | KILL 持锁的长事务（不是 KILL DDL 就能了事，见 10.4）；DDL 会话先 `SET SESSION lock_wait_timeout=5` 快速失败（默认 31536000s≈1 年！）；流程见 [DDL 与在线变更](ddl-and-online-schema-change.md) |
| ② 长事务/慢 SQL 占连接 | 少量 Query 状态连接 Time 极大，Sleep 连接也有未提交事务 | 第 10 章：INNODB_TRX 找 trx_started 最老者，推动提交或 KILL |
| ③ 连接池泄漏/配置过大 | 大量 Sleep 连接来自同一应用主机；池 size × 实例数 > max_connections；连接只增不减 | HikariCP `leakDetectionThreshold` 定位未归还连接；池 sizing 见 11.3；**先治池再调 max_connections** |
| ④ 连接风暴（短连接） | `Threads_created` 增速高、Connections 增速高 | 应用改长连接+池；`thread_cache_size`（默认自动 = 8 + max_connections/100）减少建线程开销；观察 Threads_cached |

### 6.3 修复

应急 KILL 阻塞源 + 临时 `SET GLOBAL max_connections=...`（注意每连接内存代价，第 7 章）；根治靠池治理与 MDL 流程。

### 6.4 边界

调大 max_connections 不是免费的——每连接都有 per-connection buffer 与线程栈（第 7 章），且更多并发线程可能让 CPU/锁竞争更糟（11.3 的「小池饱和」原则）。官方连接处理博客的经验法则是**最大连接数 ≈ 4 × 物理核数**量级，而不是「越大越保险」。

---

## 7. 案例五：内存失控与 OOM

**现象**：mysqld RSS 持续爬升，最终被 OOM killer 杀掉（`dmesg | grep -i oom`），或先出现 swap、延迟断崖。

**定位**：先算账，再看分配点：

```sql
-- PFS 视角：内存都花在哪些分配点
SELECT event_name, current_alloc
FROM sys.memory_global_by_current_bytes LIMIT 15;

-- TempTable 是否顶到全局预算（CURRENT_NUMBER_OF_BYTES_USED 非 0 的 physical_disk 说明发生过溢出）
SELECT EVENT_NAME, CURRENT_NUMBER_OF_BYTES_USED
FROM performance_schema.memory_summary_global_by_event_name
WHERE EVENT_NAME LIKE 'memory/temptable/%';
```

```bash
grep -E 'VmRSS|VmSwap' /proc/$(pgrep -n mysqld)/status
dmesg -T | grep -i -E 'oom|killed process' | tail
```

**内存账本**（估算模型）：

| 类别 | 组成 | 8.0 默认/量级 |
| --- | --- | --- |
| 全局 | `innodb_buffer_pool_size` | 默认 128MB；生产常设物理内存 50~80% |
| 全局 | redo log buffer（`innodb_log_buffer_size`）、字典缓存、AHI 独立内存 | 16MB / 数百 MB 量级 |
| 全局 | performance_schema 自动 sizing | 随连接数/表数增长，可达数百 MB |
| 全局 | TempTable 预算：`temptable_max_ram`（1GiB）+ `temptable_max_mmap`（1GiB，8.0.23+） | **全体会话共享**，不是每连接 |
| 每连接 | `sort_buffer_size`（256KB）、`join_buffer_size`（256KB，每个 join 可分配一份）、`read_buffer_size`（128KB）、`read_rnd_buffer_size`（256KB）、`binlog_cache_size`（32KB）、线程栈 | **按需分配**，但最坏情况要按「连接数 × 可能同时用到的 buffer」估 |
| 每连接 | 内部临时表（TempTable 单表上限 8.0.28 起为 `tmp_table_size`=16MB）+ 每线程 1MB 级 thread-local 块 | 大查询集中时是尖峰主力 |

**根因分流**：

1. **per-connection buffer × 连接数**：把 sort_buffer_size 调到 8MB「优化排序」，500 连接并发排序就是 4GB 尖峰——这类参数是**每连接按需分配**，调大前先乘连接数。修复：回调到 256KB~2MB 量级，靠索引消灭排序而不是靠 buffer 硬扛。
2. **Buffer Pool 过大**：BP 设了物理内存 90%，忘了 PFS、TempTable、连接 buffer、OS 页缓存都要活路。修复：专用机用 `--innodb-dedicated-server`（8.0，自动按内存推算 BP/redo/flush_method，仅限独占主机）；混部机手工留 20~30% 余量。
3. **TempTable 失控**：大量 GROUP BY/UNION 物化顶满 1GiB 后走 mmap 或 InnoDB 磁盘临时表。注意官方明确的监控盲区：**`Created_tmp_disk_tables` 不计 mmap 溢出的临时表**，要看 `memory/temptable/physical_ram` / `physical_disk` 两个 instrument。修复：优化 SQL 减少物化；8.4 起 `temptable_max_ram` 默认改为总内存 3%（1~4GiB）、`temptable_max_mmap=0`（默认关闭 mmap）。
4. **PFS/字典/AHI 等「账外内存」**：用 sys.memory_global_by_current_bytes 逐点确认，而不是只盯 BP。

**边界**：RSS 高于 BP 是正常的（上表全局+每连接项都叠加）；判断失控看**趋势与账本是否对得上**，而不是单个绝对值。机制细节见 [Buffer Pool 与内存](buffer-pool-and-memory.md)。

---

## 8. 案例六：锁等待与死锁

**现象**：应用收到 1205（Lock wait timeout exceeded）或 1213（Deadlock found）；`Threads_running` 堆积但 CPU 不高。

### 8.1 定位锁等待链

官方推荐链路，全部可运行：

```sql
-- ① 一眼看等待双方（sys 封装，按等待时长倒序）
SELECT wait_age_secs, locked_table_name, locked_index, locked_type,
       waiting_pid, waiting_query, blocking_pid, blocking_query,
       sql_kill_blocking_query, sql_kill_blocking_connection
FROM sys.innodb_lock_waits\G

-- ② 原始表版本：data_lock_waits ⋈ INNODB_TRX（官方文档示例）
SELECT r.trx_id waiting_trx_id, r.trx_mysql_thread_id waiting_thread, r.trx_query waiting_query,
       b.trx_id blocking_trx_id, b.trx_mysql_thread_id blocking_thread, b.trx_query blocking_query
FROM performance_schema.data_lock_waits w
JOIN information_schema.innodb_trx b ON b.trx_id = w.blocking_engine_transaction_id
JOIN information_schema.innodb_trx r ON r.trx_id = w.requesting_engine_transaction_id;

-- ③ 锁明细：锁在哪个索引、哪条记录、什么模式
SELECT ENGINE_TRANSACTION_ID, OBJECT_NAME, INDEX_NAME, LOCK_TYPE, LOCK_MODE, LOCK_STATUS, LOCK_DATA
FROM performance_schema.data_locks WHERE OBJECT_NAME='orders';
```

`data_locks` 的 LOCK_TYPE 为 RECORD/TABLE，LOCK_MODE 形如 `S`、`X`、`X,GAP`、`AUTO_INC`（GAP 后缀即间隙锁；LOCK_DATA 给出被锁记录的主键值，supremum 伪记录显示 `supremum pseudo-record`）。加锁规则与间隙锁机制见 [锁体系与死锁](locking-and-deadlock.md)。

### 8.2 blocking_query 为 NULL 的坑：idle 阻塞方追凶

阻塞方事务还开着、但会话已 idle（执行完语句没提交），此时 `blocking_query` 是 NULL。官方给出的追凶三步：

```sql
-- 1. 拿 blocking_pid（sys.innodb_lock_waits）→ 2. 映射 PFS 线程
SELECT THREAD_ID FROM performance_schema.threads WHERE PROCESSLIST_ID = <blocking_pid>;
-- 3. 查该线程当前/最近执行的语句
SELECT THREAD_ID, SQL_TEXT FROM performance_schema.events_statements_current WHERE THREAD_ID = <id>;
SELECT THREAD_ID, SQL_TEXT FROM performance_schema.events_statements_history
WHERE THREAD_ID = <id> ORDER BY EVENT_ID;
```

### 8.3 死锁复盘

`SHOW ENGINE INNODB STATUS` 的 LATEST DETECTED DEADLOCK 段只保留最近一次；开 `SET GLOBAL innodb_print_all_deadlocks=ON` 把每次死锁写进 error log 供事后分析。

### 8.4 根因与修复

**根因**：无索引 UPDATE 锁全表、RR 间隙锁互堵、大事务持锁久、热点行并发——机制与加锁明细见 [锁体系与死锁](locking-and-deadlock.md)，本文不重复。

**修复**：

```sql
KILL QUERY <blocking_pid>;       -- 只终止当前语句，连接保留（事务仍开着！）
KILL <blocking_pid>;             -- KILL CONNECTION：断连接并回滚其活跃事务
```

- 行锁等待超时 `innodb_lock_wait_timeout` 默认 50s，**默认只回滚当前语句**而非整个事务（`innodb_rollback_on_timeout=ON` 才回滚整个事务）——应用侧要意识到「语句失败但事务还在」。
- KILL 的回滚代价与风险见 10.3；死锁检测默认 ON，8.0.20+ 为后台批量分析，极端热点场景的取舍见 locking 专题。

---

## 9. 案例七：主从延迟

**现象**：`Seconds_Behind_Source` 持续上涨；读写分离业务读到旧数据。

### 9.1 定位与口径陷阱

```sql
SHOW REPLICA STATUS\G      -- 8.0.22+；旧写法 SHOW SLAVE STATUS 已废弃，8.4 移除
-- 看三件事：
-- Replica_IO_Running / Replica_SQL_Running 是否 Yes（接收 vs 回放）
-- Seconds_Behind_Source 数值
-- Exec_Source_Log_Pos 与源库 binlog 位点（SHOW BINARY LOG STATUS，8.0.22+；旧称 SHOW MASTER STATUS）的差距

-- 并行回放各 worker 在干什么
SELECT * FROM performance_schema.replication_applier_status_by_worker;
```

**Seconds_Behind_Source 的口径陷阱**（官方明确）：

- 回放线程未运行、或回放完 relay log 且接收线程未运行时为 **NULL**；relay log 已追平且接收线程在跑时为 **0**——「0」不代表源库没有新写入，只代表回放追上了已接收的部分。
- 它本质是「回放线程处理的事件时间戳 vs 当前时间」，**只在快网络下是好的近似**；慢网络下接收线程落后它也可能显示 0。
- 多线程回放时基于 Exec_Source_Log_Pos（低水位），可能不反映最新已提交事务；主从时钟偏移也会污染读数。

SBM 的源码级机制（时间戳如何传递、依赖什么时钟假设）见 [复制与高可用](replication-and-high-availability.md) §6.3，本节只列排障用的口径判据，不复述机制。

### 9.2 根因分流

根因清单与解决手段的机制细节见 [复制与高可用](replication-and-high-availability.md) §6.1（原因清单）与 §6.4（解决手段），本表只保留「证据 → 方向」的分流，避免口径双写：

| 根因 | 本实例上的证据 | 方向 |
| --- | --- | --- |
| ① 单线程回放 | `replica_parallel_workers=0`，源库并发写、从库串行放 | 开启并行回放（8.0.27+ 默认 4 worker） |
| ② 并行度不够 | worker 都在忙但积压仍涨 | WRITESET 依赖追踪 + 调大 workers |
| ③ 大事务/大 DDL | 单个事务回放几分钟，worker 被独占 | 源库拆批；DDL 走在线变更流程（[DDL 与在线变更](ddl-and-online-schema-change.md)） |
| ④ 无主键表 | ROW 回放按行查找，无 PK 时退化为全表扫描 | 补主键（[表设计与数据类型](schema-design-and-data-types.md)）；行查找固定 HASH_SCAN,INDEX_SCAN（`--slave-rows-search-algorithms` 8.3 起移除、8.0.18 弃用，见 replication §6.2） |
| ⑤ 从库自身瓶颈 | 从库 IO/CPU 饱和（按第 1 章 USE 扫）、参数更保守 | 对齐硬件与双 1 策略评估；从库承载读流量时留回放余量 |

### 9.3 治理优先级

先治根因（拆大事务、补主键），再提并行度（WRITESET + workers），最后才是硬件对齐。`replica_preserve_commit_order=ON`（8.0.27+ 默认）保证从库提交顺序与源库一致，是「从库不出现源库未曾有过的状态」的前提，不要为并行度轻易关闭；8.4 起 MTA 下依赖追踪恒为 writeset，少一个可调参数也少一个配错的机会。

复制拓扑、GTID 与故障转移见 [复制与高可用](replication-and-high-availability.md)。

---

## 10. 锁与长事务定位深挖

### 10.1 INNODB_TRX：长事务的权威清单

`information_schema.innodb_trx` 关键字段（官方口径）：

| 字段 | 含义 | 排障用法 |
| --- | --- | --- |
| `trx_started` | 事务开始时间 | 算事务年龄 |
| `trx_state` | RUNNING / LOCK WAIT / ROLLING BACK / COMMITTING | ROLLING BACK 说明正在回滚（KILL 之后） |
| `trx_mysql_thread_id` | 对应 PROCESSLIST 的 Id | KILL 的入参 |
| `trx_query` | 正在执行的语句 | **idle 事务为 NULL**——事务开着但没在跑 SQL，最隐蔽的长事务 |
| `trx_rows_modified` | 修改/插入的行数 | 估算回滚代价 |
| `trx_rows_locked` | 近似锁行数（含 delete-marked） | 锁 footprint |
| `trx_requested_lock_id` / `trx_wait_started` | LOCK WAIT 时等待的锁与开始等待时间 | 关联 data_locks |
| `trx_isolation_level` / `trx_is_read_only` | 隔离级别 / 只读标志 | 判断事务性质 |

```sql
-- 找出开了超过 60 秒的事务（含 idle 长事务）
SELECT trx_id, trx_state, trx_started,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS age_s,
       trx_mysql_thread_id, trx_rows_modified, trx_query
FROM information_schema.innodb_trx
WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > 60
ORDER BY trx_started;
```

长事务的三宗罪：持锁阻塞别人（第 8 章）、持有老 ReadView 让 purge 停摆（10.2）、撑大 undo 与 binlog cache（第 5 章）。注意 PROCESSLIST 与 INNODB_TRX 是不同时刻的快照，官方提示两者可能有短暂不一致。

### 10.2 history list length：purge 欠账的量化

**它是什么**：已提交事务的 update undo 挂入 history list，等待 purge 线程在「没有任何 ReadView 还需要旧版本」后回收。`History list length` 就是这条链的长度——**purge 欠账**。

**为什么涨**：purge 的清理边界是「当前最老活跃 ReadView」（源码 `trx0purge.cc#trx_purge` 先 `clone_oldest_view`）。一个开了一小时的事务/一致性快照，会把边界钉在一小时前，期间所有提交的旧版本都不能清。机制见 [MVCC 与 Read View](mvcc-and-readview.md)。

**涨了的后果**：

- 二级索引查询命中 delete-marked 记录后要沿 undo 版本链回溯找可见版本——**history list 越长，普通查询越慢**（这是「没人改 SQL 却变慢」的隐蔽根因之一）；
- undo 表空间膨胀；源码内置告警：`rseg_history_len > 2000000` 时打印 "unusually high" 警告。

**观测**：

```sql
SHOW ENGINE INNODB STATUS\G      -- TRANSACTIONS 段：History list length N
-- 计数器版（trx_rseg_history_len 默认 enabled，可接入监控）
SELECT NAME, COUNT, STATUS FROM information_schema.INNODB_METRICS
WHERE NAME = 'trx_rseg_history_len';
-- 按需开启更多 trx 模块计数器
SET GLOBAL innodb_monitor_enable = 'module_trx';
```

**治理**：KILL/推动提交长事务（10.1）是治本；`innodb_purge_threads`（默认 4）与 `innodb_max_purge_lag`（默认 0=不限；设正值后 purge 落后超阈值会给 DML 加延迟，慎用）是辅助。

### 10.3 KILL：语法、语义与回滚代价

```sql
KILL [CONNECTION | QUERY] processlist_id;
```

- `KILL QUERY` 只终止当前语句，连接保留；`KILL CONNECTION`（裸 KILL 同义）断连接并终止其语句。权限：无 `CONNECTION_ADMIN`/`SUPER` 只能杀自己的会话；对持 `SYSTEM_USER` 权限的会话还需自己也持 SYSTEM_USER。
- **KILL 是异步的**：只设置线程的 kill 标志位，线程在特定检查点（每读一块行、每更新一行等）才响应；`KILL` 语句本身立即返回，清理还需要时间。
- **回滚代价**：KILL CONNECTION 会回滚活跃事务，回滚要逐条应用 undo，代价与 `trx_rows_modified` 成正比——改了一百万行的事务，回滚可能比正向执行还久（期间 trx_state=ROLLING BACK，锁仍持有）。**回滚本身不能被再次 KILL 取消**，杀一个正在回滚的事务不会让它更快。所以：优先 KILL QUERY 止损、推动业务提交；确要 KILL CONNECTION 前先看 trx_rows_modified 评估回滚时长。
- 对 MyISAM 的 REPAIR/OPTIMIZE 执行 KILL 会留下损坏表（官方警告）；InnoDB 的 copy 型 ALTER 被 KILL 会清理临时表。DDL 场景的完整取舍见 [DDL 与在线变更](ddl-and-online-schema-change.md)。

### 10.4 MDL 阻塞：找到「队首」

```sql
-- PENDING 的等待者 vs GRANTED 的持有者（同一对象）
SELECT w.OBJECT_TYPE, w.OBJECT_SCHEMA, w.OBJECT_NAME,
       w.LOCK_TYPE AS waiting_lock, t.PROCESSLIST_ID AS waiting_pid,
       g.LOCK_TYPE AS blocking_lock, tg.PROCESSLIST_ID AS blocking_pid
FROM performance_schema.metadata_locks w
JOIN performance_schema.threads t  ON t.THREAD_ID = w.OWNER_THREAD_ID
JOIN performance_schema.metadata_locks g
  ON g.OBJECT_TYPE = w.OBJECT_TYPE
 AND g.OBJECT_SCHEMA <=> w.OBJECT_SCHEMA
 AND g.OBJECT_NAME <=> w.OBJECT_NAME
 AND g.LOCK_STATUS = 'GRANTED'
JOIN performance_schema.threads tg ON tg.THREAD_ID = g.OWNER_THREAD_ID
WHERE w.LOCK_STATUS = 'PENDING';
```

典型剧本：长事务持 SHARED_WRITE → DDL 请求 EXCLUSIVE 排队 → 后续所有 DML 的 SHARED_READ/WRITE 也排队。**要杀的是队首的持锁长事务，而不是排队中的 DDL 或 DML**；instrument `wait/lock/metadata/sql/mdl` 8.0 默认开启，无需额外配置。

---

## 11. 容量与压测

### 11.1 sysbench：oltp_read_write

```bash
# 造数：10 张表 × 100 万行（默认 table-size=10000、tables=1，务必显式指定）
sysbench --db-driver=mysql --mysql-host=127.0.0.1 --mysql-user=root \
  --mysql-password=*** --mysql-db=sbtest \
  --tables=10 --table-size=1000000 oltp_read_write prepare

# 压测：16 线程 300 秒，每 10 秒输出区间统计
sysbench --db-driver=mysql --mysql-host=127.0.0.1 --mysql-user=root \
  --mysql-password=*** --mysql-db=sbtest \
  --tables=10 --table-size=1000000 --threads=16 --time=300 \
  --report-interval=10 --percentile=95 oltp_read_write run

sysbench ... oltp_read_write cleanup
```

读输出：transactions/s（TPS）、queries/s（QPS）、latency 95th percentile（`--percentile` 默认 95）。oltp_read_write 每事务默认 **18 条 SQL**：10 条点查 + 4 条范围类查询（simple/sum/order/distinct range）+ 2 条 UPDATE（索引列/非索引列）+ 1 DELETE + 1 INSERT，加上 BEGIN/COMMIT，经验上 QPS ≈ TPS × 20。

压测有效性边界：

- **数据量与 Buffer Pool 的关系决定你在测什么**：数据集 ≪ BP 测的是 CPU/内存路径；数据集 ≫ BP 才测得到 IO。两种都要跑，结论分开说。
- 默认 `--rand-type=special`（热点分布）比 uniform 更接近真实，但做容量上限对比时固定分布。
- 用 `--warmup-time` 排除冷缓存段；压测机与目标机分开，否则客户端先成瓶颈；`--report-interval` 的统计是区间值不是累计值。
- sysbench 数字是「标准负载的极限」，**不等于业务容量**——业务 SQL 形态、读写比、事务大小都不同，只能做相对比较与回归基线。

### 11.2 QPS/TPS 估算与容量外推

```sql
-- 两次采样（间隔 Δt 秒）：
-- QPS = ΔQuestions/Δt；TPS = Δ(Com_commit+Com_rollback)/Δt
SHOW GLOBAL STATUS WHERE Variable_name IN ('Questions','Com_commit','Com_rollback');
```

容量外推的粗算法：单线程 sysbench 基线 × 核数 × 折扣系数（锁竞争、刷脏、网络，通常 0.5~0.8），再按业务读写比与事务复杂度修正——**只用于量级判断**，上线前用业务影子流量回归。单机容量不够时再谈分库分表（[分片与分布式](sharding-and-distributed.md)），别把分片当性能问题的第一解药。

### 11.3 连接池 sizing：小池饱和

HikariCP 官方 wiki 的公式（源自 PostgreSQL 社区基准）：

```text
connections = (core_count × 2) + effective_spindle_count
```

- `core_count` 是**物理核数，不含超线程**；`effective_spindle_count` 在数据集全缓存时为 0，随缓存命中率下降趋近实际盘数。
- 原理：超过核数的线程只增加上下文切换；**只有 IO 阻塞才给「多于核数」的线程以机会**。SSD 阻塞少，反而应该更接近核数——「SSD 更快所以可以开更多连接」恰好反了。
- 官方引用的 Oracle 案例：仅把连接数从 2048 降到 96，响应时间从 ~100ms 降到 ~2ms。目标是「小池 + 池外排队」，而不是把数据库连接数当并发能力。
- MySQL 官方连接博客的独立经验法则：最大连接数 ≈ 4 × 物理核数，与上式同量级。

工程预算：`Σ(应用实例数 × maximumPoolSize) + 管理/任务余量 ≤ max_connections`；嵌套取连接的场景用防死锁下限 `pool = Tn × (Cm - 1) + 1`（Tn 线程数、Cm 单线程同时持连接数）；`leakDetectionThreshold` 抓未归还连接。`thread_cache_size`（默认 8 + max_connections/100，自动）只影响建线程开销，官方直言其在现代 OS 上已属 legacy——**连接池才是主角**。

### 11.4 监控指标清单

| 指标 | 来源 | 含义 | 告警参考（需按基线校准） |
| --- | --- | --- | --- |
| `Innodb_buffer_pool_reads` / `Innodb_buffer_pool_read_requests` | SHOW STATUS | 物理读 / 逻辑读，命中率 = 1 - 前者/后者 | 命中率跌破基线（如 99%） |
| `Innodb_buffer_pool_wait_free` | SHOW STATUS | 等 free page 次数 | 增速 > 0 即刷脏压力 |
| `Innodb_buffer_pool_pages_dirty` | SHOW STATUS | 脏页数 | 结合 BP 总量看比例 |
| `Threads_running` | SHOW STATUS | 正在执行的线程 | 持续 > 核数 × 2 |
| `Threads_connected` / `max_connections` | SHOW STATUS/VARIABLES | 连接水位 | > 80% |
| `Aborted_connects` | SHOW STATUS | 建连失败 | 突增 |
| `Slow_queries` 增速 | SHOW STATUS 差分 | 慢查询速率 | 偏离基线 |
| `Innodb_row_lock_time_avg` / `Innodb_row_lock_current_waits` | SHOW STATUS | 平均锁等待时长 / 当前等待数 | current_waits 持续非零 |
| `Created_tmp_disk_tables` 增速 | SHOW STATUS 差分 | 磁盘临时表（**不含 mmap 溢出**） | 突增；配合 temptable instrument |
| history list length | INNODB_METRICS `trx_rseg_history_len` | purge 欠账 | 持续 > 数万 |
| checkpoint age | `Innodb_redo_log_current_lsn` - `Innodb_redo_log_checkpoint_lsn`（8.0.30+） | redo 写满风险 | > 容量 70% |
| `Seconds_Behind_Source` | SHOW REPLICA STATUS | 回放延迟（口径见 9） | 超业务容忍 |
| 客户端 P99 | 业务埋点 | 最终裁判 | 超 SLO |

采集纪律：**速率类指标一律差分**（累计值会被历史稀释）；PFS digest 定期快照留档；告警绑定基线与时段，而不是裸阈值。

---

## 12. 边界与常见误区

1. **performance_schema 不是免费的**：默认配置开销百分之几量级，但全量 instrument + history_long 全开会放大；内存自动 sizing 且运行时不可改。排障按需开、用完关（INNODB_METRICS 官方原话：生产上保守使用计数器）。
2. **SHOW PROCESSLIST 本身有 mutex 开销**：高并发实例用 `performance_schema_show_processlist=ON`（8.0.22+）或 sys.session，别写脚本每秒轮询传统实现。
3. **log_queries_not_using_indexes 是噪声放大器**：小表全扫描本来就是对的选择（<2 行官方直接豁免），长期开启会让慢日志充满「正确的全扫描」。临时排查开、配 throttle、用完关。
4. **不要盲目加索引**：每个二级索引都是写放大 + Buffer Pool 占用 + 优化器多一个可能选错的机会。先用 `sys.schema_unused_indexes`（需实例运行足够久）与 `sys.schema_redundant_indexes` 做减法，再谈加法；唯一索引可能仅用于约束而显示「未使用」，删除前人工确认。详见 [索引与 B+ 树](index-and-bplus-tree.md)。
5. **ANALYZE TABLE 不是万灵药**：采样统计有随机性，重算不保证计划稳定；直方图 8.0 需手动维护（8.4 起支持 `AUTO UPDATE` 自动更新）。计划漂移要留 trace 证据，而不是反复 ANALYZE 碰运气。
6. **高命中率 ≠ 健康**：命中率 99% 时，若逻辑读是每秒千万次，1% 的物理读仍是十万次磁盘 IO。命中率要与请求量一起看；同理 `Innodb_row_lock_time_avg` 是自启动累计平均，突发锁等待会被稀释。
7. **KILL 有回滚代价**：大事务 KILL 后回滚可能更久且持锁不放（10.3）；统计信息突变非必现，复现靠快照而非重试。
8. **EXPLAIN ANALYZE 真实执行**：对 UPDATE/DELETE 它真的会改数据（8.0.18 起支持多表写语句），生产上只对 SELECT 用，或做好事务回滚准备。
9. **工具输出是快照**：SHOW ENGINE INNODB STATUS 的 per-second 均值基于距上次打印的间隔；两次采样对比才有速率意义，单次输出不能下「趋势」结论。

---

## 13. 高频追问集

**Q1：一条慢查询怎么排查？**
期望答案：先慢日志/digest 确认它真的慢且慢在 Query_time（行锁等待也算在内）→ `EXPLAIN ANALYZE` 对比估算与实际行数 → 计划问题查统计信息/直方图/index dive（ANALYZE TABLE、optimizer_trace）→ 计划正常查等待：行锁（data_lock_waits）、MDL（metadata_locks）、IO（buffer pool reads、checkpoint age）→ 修复后对基线复测。强调「先分段再根因」，而不是上来就加索引。

**Q2：CPU 100% 怎么定位？**
期望答案：`top -H` + `perf top` 看热点函数 → digest/sys.statement_analysis 找总耗时 Top SQL（全扫描/filesort/临时表三信号）→ SQL 都不坏看 SEMAPHORES 段与 events_waits（AHI btr_search latch 竞争）→ 区分「坏 SQL」「latch 竞争」「纯流量高」三类，分别给索引优化、AHI 开关基准、缓存/限流。

**Q3：连接打满怎么办？**
期望答案：用保留的 CONNECTION_ADMIN 连接进实例 → 按 User/Host/State 聚合看连接被谁占 → 分四类：MDL 队列（杀队首长事务）、长事务占连接、连接池泄漏/过大、短连接风暴 → 应急 KILL + 临时调 max_connections，根治靠池 sizing（核数×2 量级）与 DDL 流程（小 lock_wait_timeout）。

**Q4：怎么找到阻塞别人的事务？blocking_query 是 NULL 怎么办？**
期望答案：sys.innodb_lock_waits 或 data_lock_waits ⋈ INNODB_TRX 拿 blocking_pid；NULL 说明阻塞方 idle（事务开着没跑 SQL），用 threads 映射 THREAD_ID 后查 events_statements_current/history 找它最后执行的语句。这是官方文档给出的标准三步。

**Q5：history list length 意味着什么？**
期望答案：已提交但未被 purge 回收的 update undo 版本数。长事务/老 ReadView 钉住 purge 边界导致堆积；后果是 undo 膨胀 + 二级索引查询沿版本链回溯变慢。观测用 SHOW ENGINE INNODB STATUS 或 INNODB_METRICS 的 trx_rseg_history_len（默认开启）；治本是处理长事务，而不是调 purge 参数。

**Q6：数据库突然变慢，可能原因有哪些？**
期望答案：按证据分流的清单——执行计划突变（统计重算/采样随机）、Buffer Pool 冷（重启/切换）、锁等待（新上的大事务/DDL）、刷脏 stall（写入突增/redo 太小）、资源层（swap/IO 饱和/宿主机争抢）、流量与变更（发布/大促/备份窗口）。先对齐时间线与变更线，再逐层拿证据。

**Q7：慢日志的 Lock_time 包含 InnoDB 行锁等待吗？**
期望答案：不包含。官方口径「初始锁获取时间不计入执行时间」，Lock_time 记的是语句开始的初始锁；行锁等待发生在执行期间，计入 Query_time。所以 Lock_time≈0 不能排除锁等待，要看 data_lock_waits / Innodb_row_lock_*；Percona 扩展慢日志的 InnoDB_rec_lock_wait 就是补这个盲区。

**Q8：Buffer Pool 命中率 99% 为什么还慢？**
期望答案：命中率是比值不是绝对量——逻辑读巨大时 1% 物理读依然可观；且慢可能根本不在读路径（锁、redo fsync、临时表、网络）。命中率要与请求量、等待事件一起看。

**Q9：KILL 一个事务有什么风险？**
期望答案：KILL 异步（标志位+检查点）；KILL CONNECTION 触发回滚，代价正比于 trx_rows_modified，回滚期间锁仍持有、不能再次 KILL 加速；优先 KILL QUERY 或推动提交。MyISAM REPAIR/OPTIMIZE 被 KILL 会损坏表。

**Q10：long_query_time 怎么设？**
期望答案：默认 10s 对 OLTP 太松，按业务 P99 目标的 1~2 倍设（如 0.1~0.5s），支持微秒；配合 min_examined_row_limit 过滤小表噪声；log_queries_not_using_indexes 临时开+throttle。阈值太低会让慢日志本身成为 IO 负担。

**Q11：Threads_running 高一定是问题吗？**
期望答案：不一定。它是「正在执行」的线程数，正常忙碌也会高；区分靠 State 与等待事件——都在 Executing 且 CPU 饱和是流量/坏 SQL，大量等锁/等 MDL 才是阻塞。结合核数与基线判断。

**Q12：Seconds_Behind_Source 为 0 就没有延迟吗？**
期望答案：不是。0 只说明回放追上了已接收的 relay log；接收线程落后时它也可能显示 0（官方：只在快网络下是好的近似）。要对比源库 binlog 位点与从库 Exec_Source_Log_Pos 的差距，多线程回放时它还是低水位口径。

---

## 14. 参考资料

### 官方文档（dev.mysql.com，核验使用 Oracle 镜像 docs.oracle.com/cd/E17952_01/mysql-8.0-en/）

- The Slow Query Log：https://dev.mysql.com/doc/refman/8.0/en/slow-query-log.html （long_query_time 默认 10/微秒、初始锁不计入执行时间、throttle 窗口、log_slow_extra 8.0.14）
- mysqldumpslow：https://dev.mysql.com/doc/refman/8.0/en/mysqldumpslow.html
- pt-query-digest：https://docs.percona.com/percona-toolkit/pt-query-digest.html （fingerprint、--order-by Query_time:sum、--limit 95%:20）
- General Thread States：https://dev.mysql.com/doc/refman/8.0/en/general-thread-states.html （Sending data 8.0.17 并入 Executing、statistics、MDL 等待族）
- SHOW PROCESSLIST：https://dev.mysql.com/doc/refman/8.0/en/show-processlist.html ；Accessing the Process List：https://dev.mysql.com/doc/refman/8.0/en/processlist-access.html （mutex 开销、PFS 替代实现、保留连接）
- SHOW ENGINE：https://dev.mysql.com/doc/refman/8.0/en/show-engine.html ；InnoDB Monitors：https://dev.mysql.com/doc/refman/8.0/en/innodb-monitors.html （1MB 限制、15s 周期输出、开销警告）
- INNODB_TRX：https://dev.mysql.com/doc/refman/8.0/en/information-schema-innodb-trx-table.html
- Using InnoDB Transaction and Locking Information：https://dev.mysql.com/doc/refman/8.0/en/innodb-information-schema-examples.html （阻塞事务 join、idle 阻塞方追凶三步）
- data_locks / data_lock_waits：https://dev.mysql.com/doc/refman/8.0/en/performance-schema-data-locks-table.html 、https://dev.mysql.com/doc/refman/8.0/en/performance-schema-data-lock-waits-table.html （无 instrument 开销、8.0.1 取代 I_S 旧表）
- metadata_locks：https://dev.mysql.com/doc/refman/8.0/en/performance-schema-metadata-locks-table.html （instrument 默认开启）
- INNODB_METRICS：https://dev.mysql.com/doc/refman/8.0/en/information-schema-innodb-metrics-table.html ；InnoDB Metrics Table：https://dev.mysql.com/doc/refman/8.0/en/innodb-information-schema-metrics-table.html （trx_rseg_history_len 默认 enabled、innodb_monitor_enable 语法）
- sys Schema：https://dev.mysql.com/doc/refman/8.0/en/sys-schema.html （对象索引核验全部视图名；innodb_lock_waits / schema_table_lock_waits / schema_unused_indexes 各专页）
- KILL：https://dev.mysql.com/doc/refman/8.0/en/kill.html （语法、权限、异步标志位、MyISAM 警告）
- EXPLAIN：https://dev.mysql.com/doc/refman/8.0/en/explain.html （EXPLAIN ANALYZE 8.0.18、仅 TREE、8.0.20 可 KILL）
- Optimizer Tracing：https://dev.mysql.com/doc/refman/8.0/en/optimizer-tracing.html
- Configuring InnoDB I/O Capacity：https://dev.mysql.com/doc/refman/8.0/en/innodb-configuring-io-capacity.html （默认 200/2000、调优判据）
- Redo Log：https://dev.mysql.com/doc/refman/8.0/en/innodb-redo-log.html （8.0.30 innodb_redo_log_capacity、#innodb_redo、LSN 状态变量）
- Internal Temporary Tables：https://dev.mysql.com/doc/refman/8.0/en/internal-temporary-tables.html （TempTable 1GiB 全局预算、tmp_table_size 8.0.28、Created_tmp_disk_tables 不计 mmap）
- SHOW REPLICA STATUS：https://dev.mysql.com/doc/refman/8.0/en/show-replica-status.html （8.0.22、Seconds_Behind_Source 口径）
- Connection Handling and Scaling（官方博客）：https://dev.mysql.com/blog-archive/mysql-connection-handling-and-scaling/ （thread_cache 公式、最大连接 ≈ 4×核数）
- HikariCP About Pool Sizing：https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing （核数×2+spindle、2048→96 案例）
- sysbench：https://github.com/akopytov/sysbench （README 与 src/lua/oltp_common.lua 核验选项与每事务语句构成）
- 8.0.3 / 8.0.22 / 8.0.27 Release Notes（脏页默认值、PFS processlist、并行回放默认值）；8.3 Changes（`slave-rows-search-algorithms` 移除，行查找固定 HASH_SCAN,INDEX_SCAN）；8.4 Changes：https://dev.mysql.com/doc/refman/8.4/en/mysql-nutshell.html （AHI OFF、io_capacity 10000、SLAVE 语法移除、writeset 恒定、temptable 默认值）

### 源码锚点（mysql/mysql-server 8.0 分支）

| 锚点 | 内容 |
| --- | --- |
| `storage/innobase/srv/srv0srv.cc#srv_printf_innodb_monitor` | SHOW ENGINE INNODB STATUS 逐段渲染（已核验） |
| `srv0srv.cc#srv_monitor_thread` / `#srv_export_innodb_status` | 15s 周期输出；Innodb_row_lock_time_avg 等状态变量导出（已核验） |
| `sql/sql_show.cc`（SHOW PROCESSLIST 入口） | `use_pfs()` 分支走 performance_schema.processlist，否则 `mysqld_list_processes`（已核验调用点） |
| `buf/buf0flu.cc#buf_flush_page_coordinator_thread` / `#buf_flush_page_cleaner_thread` | 刷脏协调与 worker（兄弟专题 buffer-pool-and-memory.md 已核验） |
| `buf/buf0lru.cc#buf_LRU_get_free_block` | free page 获取与同步刷脏兜底（同上） |
| `trx/trx0purge.cc#trx_purge` | purge 主流程、history list 增减、>200 万告警（兄弟专题 mvcc-and-readview.md 已核验） |
| `log/log0chkp.cc#log_checkpointer` | checkpoint 推进（8.0.30+ redo 重构后；兄弟专题 redo-undo-and-binlog.md 已核验） |
| `btr/btr0sea.cc#btr_search_guess_on_hash` / `#btr_search_sys_create` | AHI 查找与分区 latch 创建（PSI key `btr_search_latch_key`，已核验） |
| `lock/lock0wait.cc` | 锁等待与后台死锁检测（兄弟专题 locking-and-deadlock.md 已核验） |

未逐项核验处已在正文标注（如 9.x 差异、QPS≈TPS×20 为经验近似）；AHI 的 PFS 完整 instrument 名以 `EVENT_NAME LIKE 'wait/synch/rwlock/innodb/btr_search%'` 模式匹配给出，避免对分区实例命名做未核验断言。

---

## 附：一页速记

**方法论**
1. USE 看资源（利用率/饱和度/错误），RED 看请求（QPS/错误/时延）；没有基线就没有异常，先对齐时间线与变更线。
2. 排查顺序：现象 → 资源 → SQL → 锁 → 配置；每层拿证据再下沉，修复后对基线复测。

**工具**
3. 慢日志：long_query_time 默认 10s 太松，按 P99 目标设；**Lock_time 不含行锁等待**（计入 Query_time）；mysqldumpslow 快查、pt-query-digest 出报告。
4. PROCESSLIST：Sending data 8.0.17 起并入 Executing；传统实现有 mutex，开 performance_schema_show_processlist（8.0.22+）或用 sys.session。
5. SHOW ENGINE INNODB STATUS：SEMAPHORES 看 latch、TRANSACTIONS 看 history list、LOG 看 checkpoint、BUFFER POOL 看命中率；输出限 1MB，周期输出用完即关。
6. PFS 四件套：digest 画像、events_waits 找 latch、data_locks/data_lock_waits 找行锁（零采集开销）、metadata_locks 找 MDL（默认开启）；sys 是它们的可读封装。

**案例**
7. 突然慢四根因：计划突变（统计采样/ANALYZE TABLE）、BP 冷（dump/load 默认 ON）、锁等待、刷脏 stall。
8. CPU 高三分法：坏 SQL（全扫描/filesort/临时表）、AHI latch 竞争（8.4 默认 OFF）、纯流量高；perf top + digest + SEMAPHORES 三角定位。
9. IO 瓶颈：io_capacity 默认 200 按盘调；checkpoint age 逼近 redo 容量（8.0.30+ innodb_redo_log_capacity 默认 100MB）即 stall；Innodb_buffer_pool_wait_free 是写 stall 信号。
10. 连接打满四根因：MDL 队列（杀队首长事务）、长事务、池泄漏/过大、连接风暴；lock_wait_timeout 默认 1 年，DDL 前设小。
11. 内存账本：全局（BP+PFS+TempTable 1GiB）+ 每连接 buffer × 连接数；Created_tmp_disk_tables 不计 mmap 溢出。
12. 锁等待：sys.innodb_lock_waits → blocking_pid；idle 阻塞方用 events_statements_current/history 追凶；KILL 有回滚代价，先看 trx_rows_modified。
13. 主从延迟：Seconds_Behind_Source 的 0/NULL 都有陷阱；8.0.27+ 默认 4 worker LOGICAL_CLOCK，WRITESET 提并行度（8.4 恒定）。

**容量与边界**
14. 连接池 ≈ 物理核数×2（+有效盘数），小池饱和优于大池；最大连接 ≈ 4×核数量级；sysbench 数据集与 BP 的相对大小决定你在测 CPU 还是 IO。
15. 工具都有开销：PFS 按需开、慢日志无索引记录配 throttle、不盲目加索引、EXPLAIN ANALYZE 真实执行、单指标不定罪。
