# MySQL 架构与 SQL 执行流程：从连接器到存储引擎

> 一句话概括：MySQL 是「连接层 + Server 层 + 可插拔存储引擎层」的三层架构，一条 SQL 要经过连接器、解析器、预处理（prepare）、优化器、执行器五道关卡，最终通过 handler API 落到 InnoDB；
> 本文以 8.0 源码为证据走读这条链路，讲清每一层的职责边界、为什么查询缓存被移除、为什么 UPDATE 需要两阶段提交，以及 8.0 事务数据字典如何支撑原子 DDL。

预计阅读时间：大约 65 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

本文以 **MySQL 8.0（InnoDB）** 为基线，源码锚点用「源码文件#函数名」标注（如 `sql_parse.cc#dispatch_sql_command`），均已对照 mysql-server 官方仓库 8.0 分支源码核实。**版本提示**：① 流传甚广的锚点 `sql_parse.cc#mysql_parse` 是 **8.0.22 及以前**的函数名，**8.0.23 起更名为 `dispatch_sql_command`**（已对照 8.0.22 / 8.0.23 tag 核实）；② `JOIN::optimize` 位于 `sql_optimizer.cc`（5.7 与 8.0 均如此），不少资料写的 `sql_select.cc` 并不准确；③ 8.4 LTS 与 9.x innovation 的差异（`mysql_native_password` 退场、hypergraph 优化器进入社区版等）在正文单独注明。总结文档给「一句话结论 + 展开要点」，本文给机制与源码证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」组织。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.3、3.0~3.1、3.7、6 追问集 | 三层架构长什么样、一条 SELECT 经过谁、能跑通 EXPLAIN 示例 |
| 中级（1~3 年） | 全部，重点 1.3、2.1~2.2、3.3~3.6、4.1~4.2 | handler API 边界、解析/预处理/优化/执行的分工、UPDATE 写路径与两阶段提交位置 |
| 高级（3 年+） | 1.4、2.5、3.2、3.6 边界段、4.3、5.3~5.4、6 | 可插拔的代价、查询缓存移除的深层原因、崩溃恢复规则、原子 DDL 与事务 DDL 的区别 |
| 选型/架构 | 1.2、1.4、2.4、4.3、5、7 | 引擎选型、连接池 vs 线程池、双 1 配置的取舍、版本演进判断 |

目录：

1. 总体架构：三层划分与可插拔引擎
2. 连接管理：一个连接一个线程
3. 一条 SELECT 的完整旅程（本文核心）
4. 一条 UPDATE 的旅程骨架与两阶段提交
5. 8.0 事务数据字典：原子 DDL 的基础
6. 高频追问集
7. 参考资料
- 附：一页速记

---

## 1. 总体架构：三层划分与可插拔引擎

### 1.1 三层全景

**结论**：MySQL 自顶向下分三层——**连接层**（接入、认证、线程管理）、**Server 层**（连接器之后的解析、预处理、优化、执行，以及 binlog 等跨引擎公共能力）、**存储引擎层**（数据的实际存取，InnoDB / MyISAM / Memory 等可插拔）。**Server 层不关心数据怎么存，引擎层不关心 SQL 怎么解析**，两者之间靠 handler API 这一组虚函数契约通信。

```mermaid
flowchart TD
    C["客户端（mysql CLI / JDBC / ProxySQL）"]
    subgraph L1["连接层"]
        A["接入与认证：TCP / Unix socket<br/>one-thread-per-connection，每连接一个 THD"]
    end
    subgraph L2["Server 层（引擎无关）"]
        P["解析器：词法 + 语法 → parse tree"]
        PRE["预处理（prepare）：表/列存在性、名字解析、权限"]
        OPT["优化器：逻辑/物理优化 → 执行计划"]
        EXE["执行器：火山模型逐行拉取"]
        BL["binlog / 复制 / 权限 / 内置函数"]
    end
    subgraph L3["可插拔存储引擎层"]
        H["handler API（虚函数契约）"]
        IB["InnoDB：B+ 树、Buffer Pool、MVCC、行锁、redo/undo"]
        MY["MyISAM：表锁、无事务"]
        ME["Memory：哈希索引、内存表"]
    end
    C --> A --> P --> PRE --> OPT --> EXE --> H
    H --> IB
    H --> MY
    H --> ME
    EXE -.-> BL
```

| 层 | 组件 | 职责 | 关键源码 |
| --- | --- | --- | --- |
| 连接层 | 连接处理器、认证插件 | 接受连接、验证账号、分配/复用线程 | `connection_handler_per_thread.cc#handle_connection` |
| Server 层 | 解析器 | 词法/语法分析，产出 parse tree | `sql_lex.cc#MYSQLlex`、`sql_yacc.yy` |
| Server 层 | 预处理（prepare） | 语义检查：表/列是否存在、权限 | `sql_select.cc#Sql_cmd_dml::prepare` |
| Server 层 | 优化器 | 基于成本选择执行计划 | `sql_optimizer.cc#JOIN::optimize` |
| Server 层 | 执行器 | 按计划调用引擎接口，组装结果 | `sql_union.cc#Query_expression::ExecuteIteratorQuery` |
| Server 层 | binlog | 归档/复制日志，**属于 Server 层而非引擎** | `binlog.cc#MYSQL_BIN_LOG::ordered_commit` |
| 引擎层 | InnoDB 等 | 数据存取、事务、锁、崩溃恢复 | `ha_innodb.cc#ha_innobase::update_row` 等 |

一个容易记混的点：**binlog 在 Server 层，redo log 在 InnoDB 引擎层**。这个归属差异正是第 4 章两阶段提交存在的根本原因。

> 对照阅读：[MyBatis 核心架构与 SQL 执行全流程](../backend/java/mybatis/architecture-and-sql-execution.md) 讲的是**客户端框架层**如何把 Java 调用变成一条 SQL 发给服务器；本文讲的是这条 SQL **进入服务器之后**的旅程。两篇拼起来才是「一条 SQL 的完整一生」。

### 1.2 为什么 InnoDB 成为默认引擎

**结论**：MySQL 5.5 起默认引擎从 MyISAM 换成 InnoDB，核心原因是 InnoDB 提供**事务、行级锁、崩溃安全**这三件 OLTP 刚需，而 MyISAM 一件都没有。8.0 更进一步：连 mysql 系统库的权限表都从 MyISAM 换成了 InnoDB（见第 5 章）。

| 维度 | InnoDB | MyISAM | Memory |
| --- | --- | --- | --- |
| 事务 | 支持（ACID） | 不支持 | 不支持 |
| 锁粒度 | 行锁（+ 间隙锁） | 表锁 | 表锁 |
| 崩溃安全 | redo/undo + 崩溃恢复 | 崩溃后需 `REPAIR TABLE`，可能丢数据 | 重启即清空 |
| MVCC | 支持（一致性非锁定读） | 不支持 | 不支持 |
| 外键 | 支持 | 不支持 | 不支持 |
| `COUNT(*)` 无条件 | 需扫描（MVCC 下各事务可见行数不同，无法缓存一个全局值） | 缓存了行数，`O(1)` 返回 | 同 MyISAM |
| 索引结构 | 聚簇索引（B+ 树，叶子存整行） | 非聚簇（B+ 树，叶子存行指针） | 默认哈希索引 |
| 存储 | 表空间文件（`.ibd`） | `.MYD` 数据 + `.MYI` 索引 | 纯内存 |
| 典型场景 | 绝大多数 OLTP | 只读报表、日志归档（8.0 中已边缘化） | 临时中间结果 |

「崩溃安全」的机制一句话：InnoDB 修改数据前先写 redo log（WAL），崩溃重启后用 redo 重放已提交修改、用 undo 回滚未提交事务；MyISAM 直接改数据文件，写到一半断电就是坏表。页结构与 Buffer Pool 细节见 [InnoDB 存储结构](innodb-storage-structure.md) 与 [Buffer Pool 与内存](buffer-pool-and-memory.md)，索引细节见 [索引与 B+ 树](index-and-bplus-tree.md)。

**追问：InnoDB 的 `COUNT(*)` 为什么不能像 MyISAM 一样缓存？**
因为 MVCC：同一时刻不同事务的 ReadView 看到的行数可能不同，不存在一个对所有事务都正确的「总行数」，只能按当前事务的可见性逐行统计。这是「支持事务」换来的代价，不是实现偷懒。

### 1.3 handler API：Server 与引擎的边界

**结论**：Server 层通过 `handler` 抽象类（`sql/handler.h`）访问任何引擎。每个引擎实现一组虚函数（`rnd_next`、`index_read`、`update_row`……），Server 层的执行器只面向这组接口编程——**这就是「可插拔」在代码层面的落点**。

`sql/handler.h` 中的真实定义（8.0 分支，节选）：

```cpp
class handler {                       // sql/handler.h，所有引擎的基类
  ...
  int ha_rnd_next(uchar *buf);        // 非虚包装：统计、错误处理等公共逻辑
  int ha_index_read_map(uchar *buf, const uchar *key, key_part_map keypart_map,
                        enum ha_rkey_function find_flag);
  int ha_update_row(const uchar *old_data, uchar *new_data);
  ...
  virtual int rnd_next(uchar *buf) = 0;   // 纯虚：引擎必须实现「取下一行」
  virtual int update_row(const uchar *old_data, uchar *new_data);
  ...
};
```

注意两层结构：

- **`ha_*` 包装层**（非虚）：Server 侧统一做行数统计、错误码转换、性能计数，再调用引擎的虚函数；
- **虚函数层**：InnoDB 的实现是 `ha_innobase`（`storage/innobase/handler/ha_innodb.cc`），MyISAM 是 `ha_myisam`，各自翻译成本引擎的操作。

引擎通过 `handlerton`（handler singleton）向 Server 注册自己的能力，包括事务接口。例如 InnoDB 在初始化时把 prepare/commit 挂上去（`ha_innodb.cc`，真实代码）：

```cpp
innobase_hton->prepare = innobase_xa_prepare;   // 两阶段提交的 prepare 钩子
innobase_hton->commit  = innobase_commit;       // commit 钩子
```

一次全表扫描的完整调用链（每一环都已核实）：

```text
TableScanIterator::Read()                 sql/iterators/basic_row_iterators.cc
  → table()->file->ha_rnd_next(buf)       sql/handler.h（包装层）
    → ha_innobase::rnd_next(buf)          storage/innobase/handler/ha_innodb.cc
      → index_first / general_fetch       同上
        → row_search_mvcc(...)            storage/innobase/row/row0sel.cc（MVCC 可见性判断在这里）
```

### 1.4 可插拔的边界与代价

**边界/代价**：handler API 是**逐行**的窄接口——Server 层一次只要一行，引擎一次给一行。它换来了引擎可替换，代价是优化器无法直接利用引擎内部结构做深度优化（比如把过滤条件下推到页内批量处理），每行一次虚函数调用也有开销。MySQL 8.0 的应对是把更多能力做进引擎侧（ICP 索引条件下推、MRR 等），而不是打破接口。

**追问：为什么 MySQL 要设计成可插拔引擎？**
历史原因（早期 MyISAM 快但不安全，InnoDB 安全但当时性能有争议）+ 架构收益：SQL 解析、优化、权限、复制这些能力做一次全引擎共享；不同场景可以选不同存储策略。代价是接口必须取「最大公约数」，引擎独有能力（如 InnoDB 的 MVCC）很难被 Server 层充分利用——`COUNT(*)` 的差异就是典型。今天的现实是：**OLTP 场景几乎只有 InnoDB 一个选项**，可插拔的价值更多体现在架构解耦而非真的频繁换引擎。

---

## 2. 连接管理：一个连接一个线程

### 2.1 one-thread-per-connection 模型

**结论**：社区版 MySQL 默认采用 **one-thread-per-connection**：每个客户端连接独占一个操作系统线程，连接存活期间线程一直存在，连接内的所有语句串行执行。连接的会话状态（当前库、变量、事务、临时表）都挂在这个线程的 `THD` 对象上。

源码路径（`sql/conn_handler/connection_handler_per_thread.cc`）：

- `Per_thread_connection_handler::add_connection`：新连接到来，优先从 thread cache 取空闲线程，取不到才创建新线程；
- `handle_connection`：线程主函数，完成认证后进入循环——`do_command`（`sql_parse.cc`）读一个命令包、`dispatch_command` 分发、执行、再等下一个包；
- `Per_thread_connection_handler::block_until_new_connection`：连接断开后线程不销毁，阻塞等待被下一个连接复用（这就是 thread cache 的实现）。

**边界/代价**：

- 线程数 ≈ 连接数。几千个连接就是几千个线程，上下文切换与内存（每线程栈 + `THD` + 会话缓冲）开销显著；
- **连接多 ≠ 吞吐高**。真正干活的并发受 CPU 与磁盘限制，官方博客给出的经验法则是活跃连接数约为 CPU 核数的 4 倍量级，再多就是排队与切换损耗；
- 一个连接内语句串行：同一连接上发两条慢查询，第二条必须等第一条结束。

### 2.2 thread cache：线程复用

**结论**：`thread_cache_size` 控制「断开后保留多少个空闲线程等待复用」，避免短连接场景反复创建/销毁 OS 线程。8.0 默认值**自动计算**：`8 + max_connections / 100`，上限 100（`sql/mysqld.cc`，真实代码）：

```c
/* Calculate and update default value for thread_cache_size. */
if ((default_value = 8 + max_connections / 100) > 100) default_value = 100;
```

默认 `max_connections = 151`，所以默认 `thread_cache_size = 9`。观察命中率：

```sql
SHOW GLOBAL STATUS LIKE 'Threads_created';  -- 累计创建过的线程数
SHOW GLOBAL STATUS LIKE 'Connections';      -- 累计连接尝试次数
-- 命中率 ≈ 1 - Threads_created / Connections，持续偏低说明缓存不够
SHOW GLOBAL STATUS LIKE 'Threads_cached';   -- 当前缓存中的空闲线程
```

**边界**：长连接池场景（连接几乎不断开）thread cache 基本用不上；它只对**频繁建连断连**的短连接模式有意义。官方博客也直言：现代 OS 创建线程已经相对便宜，thread cache 的重要性不如从前。

### 2.3 关键参数速查

| 参数 | 默认值 | 含义 | 源码/依据 |
| --- | --- | --- | --- |
| `max_connections` | 151 | 最大并发连接数；实际允许 151+1，**额外 1 个留给有 `CONNECTION_ADMIN` 权限的管理账号** | `sys_vars.cc#Sys_max_connections`；官方 Connection Interfaces 文档 |
| `thread_cache_size` | 自动：`8 + max_connections/100`，上限 100 | 空闲线程缓存 | `mysqld.cc`（见 2.2） |
| `wait_timeout` | 28800（8 小时） | 非交互连接空闲多久被服务端断开 | `net_serv.cc`：`#define NET_WAIT_TIMEOUT 8*60*60` |
| `interactive_timeout` | 28800 | 交互连接（mysql CLI）的空闲超时 | 同上 |
| `back_log` | 自动（与 `max_connections` 相关） | TCP 监听队列长度，建连风暴时的缓冲 | 官方文档 |
| `max_connect_errors` | 100 | 某主机连续握手失败次数达到后被拉黑（`FLUSH HOSTS` 解除） | 官方文档 |

**两个高频坑**：

1. **连接池的 `maxLifetime` 必须小于 `wait_timeout`**。否则池里的连接已被服务端单方面断开，客户端下次借出就是 `Communications link failure`。HikariCP 默认 `maxLifetime` 30 分钟，对默认 8 小时的 MySQL 是安全的；但如果 DBA 把 `wait_timeout` 调到 600 秒，连接池不跟着调就会出事。
2. **`wait_timeout` 只杀「空闲」连接**，正在执行慢查询的连接不受影响——别指望它清理慢查询。

### 2.4 连接池与线程池：两个不同层面的东西

**结论**：**连接池在客户端**（HikariCP、Druid），复用 TCP 连接，避免建连/认证开销；**线程池在服务端**，把「一连接一线程」改成「少量工作线程服务大量连接」，解决的是服务端线程数爆炸。两者互补，不是二选一。

| 维度 | 客户端连接池 | 服务端线程池 |
| --- | --- | --- |
| 位置 | 应用进程内 | MySQL 服务端 |
| 解决什么 | 建连/认证开销、连接数失控 | 线程数 ≈ 连接数的内存与调度开销 |
| 典型实现 | HikariCP、Druid | MySQL 企业版 thread pool 插件、Percona Server、MariaDB 内置 |
| 模型 | 连接复用，服务端仍是一连接一线程 | 连接与线程解绑，语句级别调度工作线程 |
| 代价 | 池配置不当（过大/过小/超时不匹配） | 语句级调度增加复杂度；长事务/慢查询可能占住工作组 |

**版本与发行版说明**：thread pool 插件**不在社区版源码中**（企业版特性），Percona Server 与 MariaDB 有各自实现，本文此处依据官方/发行版文档描述，未做源码核验。8.0 社区版默认仍是 one-thread-per-connection。

**追问：有了客户端连接池，为什么还需要服务端线程池？**
连接池只控制「单个应用」的连接数。几十个微服务实例 × 每实例 20 连接 = 上千连接，每个应用都觉得自己很克制，服务端线程照样爆炸。线程池在服务端做全局收敛；另一条路是上 ProxySQL 这类代理做连接 multiplexing。

### 2.5 连接数打满的排查入口

**结论**：`Too many connections` 时普通账号已连不进去，但 MySQL 留了两条应急通道：

1. **保留连接**：`max_connections + 1` 的那个名额留给 `CONNECTION_ADMIN`（或旧版 `SUPER`）权限账号，用它连进去 `SHOW PROCESSLIST` 找元凶；
2. **管理端口**（8.0.14 起）：配置 `admin_address` / `admin_port` 后，管理连接走**独立监听端口**，不占 `max_connections` 名额（`sys_vars.cc` 中可查 `Sys_admin_port`）。

```sql
-- 连进去之后：谁占着连接、在干什么
SELECT user, host, db, command, time, state, LEFT(info, 80) AS sql_head
FROM performance_schema.processlist
WHERE command <> 'Sleep'
ORDER BY time DESC;
-- Sleep 连接堆积 → 连接池泄漏或池配置过大；大量活跃慢查询 → 先治慢查询
SHOW GLOBAL STATUS LIKE 'Connection_errors_max_connections';  -- 被拒次数
```

典型根因排序：慢查询/锁等待把连接拖住 → 连接池配置过大或泄漏 → 突发流量。系统化的排查方法（含 `performance_schema` 全景）见 [性能排查](performance-troubleshooting.md)，此处只给入口。

---

## 3. 一条 SELECT 的完整旅程

### 3.0 全流程图

**结论**：一条 `SELECT` 在 8.0 中的路径是：**连接器（认证/权限）→ 解析器（词法/语法）→ 预处理（语义检查）→ 优化器（成本决策）→ 执行器（调 handler API 逐行拉取）→ 返回结果**。查询缓存曾插在连接器之后，8.0 已整体移除（图中虚线）。

```mermaid
flowchart TD
    C["客户端发送 COM_QUERY"] --> A["连接器：认证、建立 THD、权限快照"]
    A -.-> QC["查询缓存（≤5.7）<br/>8.0 已移除"]
    QC -.->|"字节级命中直接返回"| C
    A --> DC["dispatch_command → dispatch_sql_command<br/>sql_parse.cc"]
    DC --> P["解析器 parse_sql → THD::sql_parser<br/>MYSQLlex 词法 + sql_yacc.yy 语法 → parse tree"]
    P --> PRE["预处理 Sql_cmd_dml::prepare<br/>open_tables_for_query / setup_tables / setup_fields / 权限检查<br/>子查询展开 flatten_subqueries（sql_resolver.cc）"]
    PRE --> OPT["优化器 JOIN::optimize（sql_optimizer.cc）<br/>条件化简 / 外连接简化 + 基于成本的物理优化 → AccessPath"]
    OPT --> EXE["执行器 Query_expression::ExecuteIteratorQuery<br/>迭代器树 Init() + 逐行 Read()"]
    EXE --> H["handler API：ha_rnd_next / ha_index_read_map ..."]
    H --> IB["InnoDB：B+ 树定位、Buffer Pool、MVCC 可见性"]
    IB -->|"一行（MySQL 行格式）"| EXE
    EXE -->|"结果集 / EOF"| C
```

下面逐层展开。入口源码：`sql_parse.cc#do_command` 读取命令包 → `dispatch_command` 按命令类型分发（`COM_QUERY` 走文本协议，`COM_STMT_PREPARE`/`COM_STMT_EXECUTE` 走预处理语句协议）→ `dispatch_sql_command` 驱动解析与执行。

### 3.1 连接器：认证与权限

**结论**：连接器负责 TCP 握手后的**账号认证**（用户名、密码、host 匹配）与**权限加载**。认证通过后，连接的全局权限被读进 `THD`；此后语句执行时再检查表/列级权限。

机制要点：

- 8.0 默认认证插件是 `caching_sha2_password`（5.7 是 `mysql_native_password`），首次认证走完整 SHA-2 交换，之后服务端缓存摘要加速——这也是老客户端/老驱动连 8.0 报 `Authentication plugin 'caching_sha2_password' cannot be loaded` 的原因；
- 权限检查分两处：**连接时**查 `mysql.user` 等 grant 表（全局级），**语句执行前**由 `check_table_access` / `check_grant` 查表/列级权限（`sql_select.cc` 中可见调用）。`FLUSH PRIVILEGES` 或 `GRANT` 语句会刷新缓存的权限；
- 连接建立后即使 DBA 收回权限，**已建立的连接不受影响**（权限快照在连接时加载），这是面试爱考的边界。

**版本注记（8.4 / 9.x）**：`mysql_native_password` 在 **8.0.34 标记废弃、8.4 默认禁用、9.0 彻底移除**（官方文档明确）。升级到 8.4+ 前必须确认所有账号与客户端驱动已迁移到 `caching_sha2_password`，否则直接连不上。

### 3.2 查询缓存：8.0 为什么把它删了

**结论**：查询缓存（Query Cache）缓存「SQL 文本 → 完整结果集」，命中则跳过解析/优化/执行直接返回。它在 **5.6 起默认关闭、5.7.20 标记废弃、8.0 整体移除**——不是小修小补，而是连代码都删了（5.7 源码有 `sql/sql_cache.cc`，8.0 源码树中该文件已不存在，已核实）。

**机制**（≤5.7）：以 SQL 文本的**字节级精确匹配**为 key（大小写、空格、注释不同都算不同查询），缓存整个结果集；任何对某表的写操作（INSERT/UPDATE/DELETE）都会**失效所有引用该表的缓存条目**。

**为什么移除**（官方博客 *MySQL 8.0: Retiring Support for the Query Cache* 的口径）：

| 致命伤 | 说明 |
| --- | --- |
| 失效粒度太粗 | 表级失效：改一行，全表相关缓存全灭。写频繁的 OLTP 表上缓存不断被清空，白做维护 |
| 全局互斥锁 | 缓存的查找与失效都串行在一把全局锁上，多核高并发下**缓存本身成为瓶颈**，核越多越慢 |
| 命中条件苛刻 | 字节级匹配；含 `NOW()`、`RAND()`、用户变量、临时表等非确定性因素的查询根本不缓存 |
| 收益不可预期 | 只有命中的查询受益，性能抖动大；官方认为「降低性能方差比提高峰值吞吐更重要」 |
| 机会成本 | 与其修一个只惠及少数负载的缓存，不如把工程资源投给对所有负载有效的优化（优化器、执行器） |

官方给的替代方向：**把缓存往客户端方向移**——应用层缓存（Redis/Memcached，失效粒度自己控制）、ProxySQL 等代理缓存、Query Rewrite 插件。对照 [Redis 缓存三大问题](../redis/cache-patterns-and-consistency.md)：应用层缓存的穿透/击穿/失效策略虽然要自己设计，但**失效粒度是行级/key 级而非表级**，这正是查询缓存做不到的。

**追问：查询缓存和 Buffer Pool 是一回事吗？**
完全不是。查询缓存缓存的是**最终结果集**（Server 层，8.0 已删）；Buffer Pool 缓存的是**数据页/索引页**（InnoDB 引擎层，8.0 的核心组件）。前者省掉整条执行链路，后者省掉磁盘 IO，任何查询都受益且没有表级失效问题。

### 3.3 解析器：从文本到 parse tree

**结论**：解析器做两件事——**词法分析**（把字符流切成 token：关键字、标识符、常量、运算符）和**语法分析**（按 SQL 文法把 token 序列组装成 parse tree）。它只回答「这是不是一条语法合法的 SQL」，**不检查表/列是否存在**。

源码链路（均已核实）：

```text
dispatch_sql_command(thd, parser_state)      sql_parse.cc（8.0.23 前叫 mysql_parse）
  → parse_sql(thd, parser_state, nullptr)    sql_parse.cc
    → thd->sql_parser()                      sql_lex.cc#THD::sql_parser
      → MYSQLlex(...)                        sql_lex.cc：词法分析，逐 token 供给
      → MYSQLparse(...)                      由 sql/sql_yacc.yy（Bison 文法）生成：语法分析
```

产出是 `LEX` / `Query_expression` / `Query_block` 等结构组成的 parse tree（**8.0.24 起**类名从 `SELECT_LEX_UNIT`/`SELECT_LEX` 改为 `Query_expression`/`Query_block`，已对照 8.0.23 / 8.0.24 tag 核实；读不同时期源码时注意）。

**边界：语法错误 vs 语义错误，报错阶段不同**——这是「解析器不查表存在性」最直接的证据：

```sql
SELCT 1;
-- ERROR 1064 (42000): You have an error in your SQL syntax ...   ← 解析器阶段

SELECT * FROM test_db.no_such_table;
-- ERROR 1146 (42S02): Table 'test_db.no_such_table' doesn't exist ← 预处理阶段（语法完全合法）

SELECT no_such_col FROM real_table;
-- ERROR 1054 (42S22): Unknown column 'no_such_col' in 'field list' ← 预处理阶段
```

**追问：为什么解析器不顺手把表存在性查了？**
职责分离：语法分析是纯文本→结构的转换，不依赖任何运行时状态（字典、权限）；语义检查需要打开数据字典、拿 MDL 锁、查权限，是另一套机制。分开后，同一条 parse tree 可以被 prepare 一次、execute 多次（预处理语句协议 `COM_STMT_PREPARE`/`COM_STMT_EXECUTE` 正是利用这一点省掉重复解析）。

### 3.4 预处理（prepare）：语义检查与名字解析

**结论**：教科书里的「预处理器」在 8.0 源码中**不是一个独立组件**，而是 `Sql_cmd_dml::prepare`（`sql_select.cc`）承担的逻辑阶段：检查表/列是否存在、把名字绑定到真实对象、推导表达式类型、检查权限。

机制（`sql_select.cc#Sql_cmd_dml::prepare` 内的关键调用，均已核实）：

| 步骤 | 源码 | 做什么 |
| --- | --- | --- |
| 打开表 | `open_tables_for_query` | 从数据字典拿表定义、加 MDL 锁、打开引擎句柄 |
| 表引用解析 | `sql_resolver.cc#Query_block::setup_tables` | 建立表引用链，处理别名、派生表 |
| 字段解析 | `sql_base.cc#setup_fields` | 把 `SELECT`/`WHERE` 里的列名绑定到具体表的列（`Item::fix_fields` 系列），推导类型、检查聚合函数合法性 |
| 权限检查 | `check_table_access` / `check_grant` | 表级/列级 ACL 校验 |

**解析器 vs 预处理器对照**（高频考点）：

| 维度 | 解析器 | 预处理（prepare） |
| --- | --- | --- |
| 输入 | SQL 文本 | parse tree |
| 检查什么 | 语法是否合法 | 语义是否合法：对象存在性、名字歧义、类型、权限 |
| 依赖状态 | 无（纯文本处理） | 数据字典、权限表、MDL |
| 典型报错 | 1064 语法错误 | 1146 表不存在、1054 列不存在、1064 之外的权限错误 |
| 8.0 源码 | `MYSQLlex` + `sql_yacc.yy` | `Sql_cmd_dml::prepare` + `setup_fields` 等 |

**边界/代价**：prepare 阶段要拿 **MDL（元数据锁）**——这就是「一个长查询会阻塞 DDL」的起点：查询持有 MDL 读锁，`ALTER TABLE` 要 MDL 写锁，后面所有该表的查询再排队。MDL 与 DDL 的纠缠详见 [DDL 与 Online Schema Change](ddl-and-online-schema-change.md)。

### 3.5 优化器：从 parse tree 到执行计划

**结论**：优化器回答「怎么执行最便宜」——先做**逻辑变换**（不改变结果、让查询更好优化；注意它横跨 prepare 与 optimize 两个阶段，见下表），再做**物理优化**（基于成本模型选访问路径与连接顺序）。物理优化入口是 `sql_optimizer.cc#JOIN::optimize`（注意：不在 `sql_select.cc`，5.7 与 8.0 均已核实位于 `sql_optimizer.cc`）。

**逻辑优化横跨两个阶段**（常见误区是把它们全算在 `JOIN::optimize` 头上，与 [查询优化与 EXPLAIN](query-optimization-and-explain.md) 统一口径）：

| 阶段 | 源码位置 | 做什么 |
| --- | --- | --- |
| ① prepare（resolve）阶段 | `sql_resolver.cc#flatten_subqueries` | 子查询展开 / semi-join 扁平化（含物化策略的注册） |
| ② `JOIN::optimize` | `sql_optimizer.cc`（调用 `optimize_cond` 等） | 条件化简、等值/常量传播、外连接简化（WHERE 含拒绝 NULL 的条件时 outer→inner）、分区裁剪 |

物理优化举例：

- 每张表选访问方式：`const` / `ref` / `range` / 索引全扫 / 全表扫，依据是**成本估算**（扫描行数 × 行评估成本 + IO 成本）；
- 多表连接顺序：搜索空间是阶乘级，8.0 用贪心 + `optimizer_search_depth` 剪枝，只枚举左深树；
- 成本参数可调：`mysql.server_cost` / `mysql.engine_cost` 两张表（8.0 引入的显式成本模型）。

**边界：优化器可能选错索引**。成本估算依赖**统计信息**（`innodb_stats_persistent_sample_pages` 默认采样 20 页），数据分布倾斜或大批量写入后统计过期，估算行数就会失真，进而选错索引甚至选错连接顺序。排查与干预手段（`ANALYZE TABLE`、optimizer trace、hint、`FORCE INDEX`）在 [查询优化与 EXPLAIN](query-optimization-and-explain.md) 展开，本文不重复。

**版本注记（9.x）**：8.0/8.4 社区版只有上述传统优化器。**9.7（2026-04）起 hypergraph 优化器进入社区版**（此前仅 HeatWave/企业版可用），基于 DPhyp 算法、支持 bushy tree，用 `SET optimizer_switch='hypergraph_optimizer=on'` 开启，**默认关闭**，官方明确它仍在演进、行数估算不准时传统优化器可能更优。面试谈「MySQL 优化器现状」时带上这条能体现版本跟进。

### 3.6 执行器：火山模型逐行拉取

**结论**：执行器按优化器产出的计划**驱动引擎干活**。8.0.18 起全面采用**迭代器执行器（iterator executor）**，即火山模型（Volcano）：计划是一棵迭代器树，每个节点实现 `Init()` / `Read()`，父节点每调一次 `Read()` 向子节点要**一行**，层层拉取直到数据源。

源码链路（均已核实）：

```text
Sql_cmd_dml::execute(thd)                       sql_select.cc
  → Query_expression::execute(thd)              sql_union.cc
    → Query_expression::ExecuteIteratorQuery    sql_union.cc（8.0.23 及以前名为 SELECT_LEX_UNIT::ExecuteIteratorQuery）
      → 迭代器树：JOIN::create_access_paths 构建  sql_executor.cc
        → 顶层迭代器 Read() 循环，逐行发给客户端
```

最底层的全表扫描迭代器（`sql/iterators/basic_row_iterators.cc`，真实代码节选）：

```cpp
int TableScanIterator::Read() {
  int tmp;
  if (table()->is_union_or_table()) {
    while ((tmp = table()->file->ha_rnd_next(m_record))) {
      if (tmp == HA_ERR_RECORD_DELETED && !thd()->killed) continue;
      return HandleError(tmp);
    }
    if (m_examined_rows != nullptr) {
      ++*m_examined_rows;      // EXPLAIN ANALYZE 的 actual rows 就是这类计数
    }
  ...
```

`ha_rnd_next` 进入 InnoDB 后（`ha_innodb.cc#ha_innobase::rnd_next`，真实代码节选）：

```cpp
int ha_innobase::rnd_next(uchar *buf) {
  ...
  if (m_start_of_scan) {
    error = index_first(buf);          // 第一行：定位到 B+ 树最左叶子
    ...
  } else {
    error = general_fetch(buf, ROW_SEL_NEXT, 0);  // 后续行：沿叶子链表前进
  }
  return error;
}
```

`general_fetch` 最终走到 `row0sel.cc#row_search_mvcc`：在 B+ 树上定位记录、按当前事务的 ReadView 做 **MVCC 可见性判断**、把 InnoDB 行格式转成 MySQL 行格式返回。可见性机制见 [MVCC 与 ReadView](mvcc-and-readview.md)。

**边界/代价**：

- **逐行拉取，不是批量**：每行一次虚函数调用链（迭代器 → handler → InnoDB），CPU 开销随行数线性放大。这是火山模型的固有代价，换来的是算子可任意组合、内存占用可控（流式，不需要物化中间结果）；
- 8.0 没有向量化执行（一次一批列式处理），分析型大扫描场景天然吃亏——这也是 HeatWave 这类列存旁路引擎存在的理由；
- 8.0.18 引入的 **hash join** 替代了 block nested loop（8.0.20 起 BNL 被移除），等值连接无索引时不再是最坏 `O(N×M)` 的嵌套循环。

**实践**：用 `EXPLAIN FORMAT=TREE`（8.0.16+）看迭代器树，用 `EXPLAIN ANALYZE`（8.0.18+）看**真实执行**的每算子耗时与行数——后者会真正执行语句，写语句慎用。

### 3.7 可运行示例：观察一条 SELECT 的旅程

```sql
CREATE TABLE journey (
  id INT PRIMARY KEY,
  k  INT NOT NULL,
  v  VARCHAR(64),
  KEY idx_k (k)
) ENGINE = InnoDB;

INSERT INTO journey VALUES (1, 10, 'a'), (2, 20, 'b'), (3, 20, 'c'), (4, 30, 'd');

-- 优化器决策的静态视图：走 idx_k 的 ref 访问
EXPLAIN SELECT v FROM journey WHERE k = 20;

-- 迭代器树视图（8.0.16+）：能直接看到执行器的算子结构
EXPLAIN FORMAT=TREE SELECT v FROM journey WHERE k = 20\G
-- -> Index lookup on journey using idx_k (k=20)  (cost=... rows=2)

-- 真实执行视图（8.0.18+）：actual time / rows / loops
EXPLAIN ANALYZE SELECT v FROM journey WHERE k = 20\G
```

把 `WHERE k = 20` 改成 `WHERE v = 'b'`（无索引列），`FORMAT=TREE` 会显示 `Table scan on journey` 加 `Filter`——对应 3.6 的 `TableScanIterator::Read()` 逐行拉取 + 上层过滤。两种计划的成本差异与统计信息的关系，见 [查询优化与 EXPLAIN](query-optimization-and-explain.md)。

---

## 4. 一条 UPDATE 的旅程骨架与两阶段提交

### 4.1 写路径骨架

**结论**：UPDATE 的前半程与 SELECT 完全相同（连接 → 解析 → prepare → 优化 → 执行器），差别在执行器驱动的是**写接口**：逐行读出旧值、调 `ha_update_row` 写新值。真正的持久化魔法发生在 InnoDB 内部与提交阶段。

```mermaid
sequenceDiagram
    participant EX as 执行器（Server 层）
    participant H as handler API
    participant IB as InnoDB
    participant BP as Buffer Pool
    participant RL as redo log（引擎层）
    participant BL as binlog（Server 层）
    EX->>H: ha_update_row(old_row, new_row)
    H->>IB: ha_innobase::update_row
    IB->>BP: buf_page_get_gen 加载/定位数据页
    IB->>IB: 写 undo log（回滚 + MVCC 用）
    IB->>BP: 在内存页上修改记录
    IB->>RL: 生成 redo 记录（先入 log buffer）
    Note over EX,BL: —— 提交阶段 ha_commit_trans（handler.cc）——
    IB->>RL: ① redo prepare（innobase_xa_prepare）
    EX->>BL: ② 写 binlog（ordered_commit：flush → sync）
    BL->>IB: ③ commit 阶段回调 innobase_commit
    IB->>RL: redo 标记 commit
    IB-->>EX: OK 包
```

源码锚点（均已核实）：

| 步骤 | 锚点 |
| --- | --- |
| 单表 UPDATE 执行主体 | `sql_update.cc#Sql_cmd_update::update_single_table` |
| Server 侧写包装 | `handler.h#handler::ha_update_row` |
| InnoDB 写入口 | `ha_innodb.cc#ha_innobase::update_row` |
| InnoDB 行更新 | `row0mysql.cc#row_update_for_mysql` |
| 页加载 | `buf0buf.cc#buf_page_get_gen` |
| 提交总入口 | `handler.cc#ha_commit_trans` |
| InnoDB prepare | `ha_innodb.cc#innobase_xa_prepare` |
| binlog 组提交 | `binlog.cc#MYSQL_BIN_LOG::ordered_commit` |
| InnoDB commit | `ha_innodb.cc#innobase_commit` |

**此处只给骨架**：undo 的组织与回滚、redo 的 WAL 与刷盘策略、Buffer Pool 的脏页 flushing、行锁与间隙锁的加法，分别见 [redo/undo 与 binlog](redo-undo-and-binlog.md)、[Buffer Pool 与内存](buffer-pool-and-memory.md)、[锁与死锁](locking-and-deadlock.md)、[事务与隔离级别](transaction-and-isolation.md)。

### 4.2 两阶段提交的位置与机制

**结论**：因为 **redo log 在引擎层、binlog 在 Server 层**，两份日志必须对「事务是否提交」达成一致，否则崩溃恢复后主从数据会分叉。MySQL 用**内部 XA 两阶段提交**解决：binlog 充当协调者，InnoDB 是参与者。

`ha_commit_trans`（`handler.cc`）驱动的顺序：

1. **prepare**：调 `hton->prepare`（即 `innobase_xa_prepare`），InnoDB 把 redo 写入 prepare 状态并持久化（事务的 XID 写入 redo）；
2. **写 binlog**：`MYSQL_BIN_LOG::ordered_commit` 以**组提交**方式把一批事务的 binlog 落盘，内部三阶段——flush（各事务 binlog cache 写入文件）、sync（按 `sync_binlog` 策略 fsync）、commit（按序回调引擎 commit）；
3. **commit**：调 `hton->commit`（即 `innobase_commit`），InnoDB 在 redo 中标记 commit，事务对外可见。

**崩溃恢复规则**（重启时 InnoDB 扫描 redo 中处于 prepare 状态的事务，拿 XID 去 binlog 里找）：

| 崩溃时刻 | redo 状态 | binlog 状态 | 恢复动作 |
| --- | --- | --- | --- |
| prepare 之前 | 无/不完整 | 无 | 回滚 |
| prepare 之后、binlog 写入前 | prepare | 无 | 回滚 |
| binlog 完整落盘后、redo commit 前 | prepare | **完整**（事件组完整） | **提交**（补 commit） |
| redo commit 后 | commit | 完整 | 无需处理 |

判断「binlog 完整」的依据是事务的 XID event 是否写入**且事件组完整**（长度/checksum/Xid 标记，与 [redo/undo 与 binlog](redo-undo-and-binlog.md) §5.3 口径一致），而不是「文件里出现过 XID」就算数。这条规则保证了：**凡是 binlog 里有的事务（可能已发给从库），主库恢复后一定提交；binlog 里没有的，一定回滚**——主从一致性的根基。复制链路细节见 [复制与高可用](replication-and-high-availability.md)。

### 4.3 边界与代价：双 1 配置

**结论**：两阶段提交意味着一个事务至少两次关键 fsync（redo prepare + binlog sync），这是持久性的价格。两个参数决定「多安全」与「多快」：

| 参数 | 双 1 值 | 含义 | 放松的代价 |
| --- | --- | --- | --- |
| `innodb_flush_log_at_trx_commit` | 1 | 每次提交 redo 刷盘 | 0/2 时崩溃可能丢最近约 1 秒已提交事务 |
| `sync_binlog` | 1 | 每次组提交 binlog fsync | 0/N 时崩溃可能丢 binlog，主从分叉风险 |

**边界**：

- 双 1 是金融级默认，但高并发小事务场景 fsync 是瓶颈——组提交（binlog 三阶段、redo 的 group commit）正是为了摊薄 fsync 次数；
- 8.0 默认开启 binlog（5.7 默认关闭），所以「我没配 binlog 为什么还有两阶段提交」在 8.0 是常态；显式 `--skip-log-bin` 可关闭，此时提交退化为引擎单阶段，但复制与基于时间点的恢复也没了；
- 放松持久性的配置（如 `sync_binlog=1000` + `innodb_flush_log_at_trx_commit=2`）只适合可容忍丢数据的场景（日志、埋点），不要用在订单库。

**追问：为什么不能先写 binlog 再写 redo（或反过来），非要两阶段？**
无论哪种单顺序，崩溃点落在两份日志之间时都会出现「一份有一份没有」：先 binlog 后 redo，崩溃后主库无此事务、从库有；先 redo 后 binlog 则相反。两阶段提交用「prepare + binlog 完整性」作为唯一裁决依据，把两份日志的原子性绑定在一起。

---

## 5. 8.0 事务数据字典：原子 DDL 的基础

### 5.1 .frm 时代的双份元数据

**结论**：5.7 及以前，表的元数据存**两份**：Server 层的 `.frm` 文件（每表一个，存表结构）+ InnoDB 自己的系统表（`SYS_TABLES` 等，存引擎内部字典）。两份元数据**没有事务保护**，DDL 中途崩溃就可能出现 `.frm` 与引擎字典不一致的「幽灵表」；且 `.frm` 是文件操作，无法回滚。

### 5.2 8.0：元数据统一进 InnoDB

**结论**：8.0 移除 `.frm`，把全部元数据（表、列、索引、外键、存储过程、字符集……）集中到 **mysql 库下的一组 InnoDB 数据字典表（DD 表）**，物理上存放在数据目录中一个**名为 `mysql.ibd` 的独立表空间**——注意：**不是** `ibdata1` 系统表空间，官方文档明确 `mysql.ibd` 名字与位置都不可更改。

机制要点：

- **事务性**：DD 表就是 InnoDB 表，元数据修改与用户数据享受同样的 commit/rollback/崩溃恢复（官方 *Transactional Storage of Dictionary Data*）；
- **访问入口**：Server 层通过 `dd::cache::Dictionary_client`（`sql/dd/cache/dictionary_client.h`）读写字典，带共享字典缓存与 MDL 保护；第 3 章 prepare 阶段的 `open_tables_for_query` 拿表定义走的就是这里；
- **用户可见面**：DD 表本身隐藏，`information_schema` 的表信息改为 DD 之上的视图（查询不再打开 `.frm`，快得多）；
- **连带收益**：mysql 库的权限表（`mysql.user` 等）也从 MyISAM 换成 InnoDB，`CREATE USER` / `GRANT` 从此是原子的——要么全部成功要么全部回滚，不再出现「5 个用户建了 3 个」的中间态。

可运行观察：

```sql
-- DD 表空间确实存在且名为 mysql
SELECT NAME, SPACE_TYPE FROM information_schema.INNODB_TABLESPACES
WHERE NAME = 'mysql';
-- 数据目录下能看到 mysql.ibd；用户表则各自一个 .ibd（file-per-table）
```

### 5.3 原子 DDL：字典事务 + DDL log + binlog

**结论**：有了事务性字典，8.0 对 InnoDB 表的 DDL 实现**原子性**：一条 DDL 要么完整生效，要么完整回滚，崩溃也不会留下半成品。官方口径是「数据字典更新 + 存储引擎操作 + binlog 写入」三者绑定为一个原子事务。

机制骨架：

- DD 表的修改本身是 InnoDB 事务；
- 引擎侧的物理操作（建/删 `.ibd` 文件、B+ 树变更）通过 **DDL log**（`mysql.innodb_ddl_log` 表，源码 `storage/innobase/log/log0ddl.cc`）记录「打算做什么/已做什么」，崩溃恢复时据此重放或回滚物理操作，保证文件与字典一致；
- DDL 成功则 binlog 记录该语句，失败则不记录——主从看到的 DDL 结果一致。

可运行对比（8.0 vs 5.7 的行为差异）：

```sql
CREATE TABLE t_dup (id INT);
-- 8.0：一条语句建两张表，第二张重名 → 整条语句失败，t_new 也不会被创建
CREATE TABLE t_new (id INT), t_dup (id INT);
SHOW TABLES LIKE 't_%';   -- 只有 t_dup
-- 5.7 行为：t_new 会被创建成功，语句「部分成功」——这正是原子 DDL 消灭的状态
```

Online DDL 的算法选择（INPLACE/COPY/INSTANT）、MDL 排队与 gh-ost 等工具见 [DDL 与 Online Schema Change](ddl-and-online-schema-change.md)。

### 5.4 边界：原子 DDL ≠ 事务 DDL

**结论**：这是最容易被混为一谈的一对概念——

| 维度 | 原子 DDL（8.0 有） | 事务 DDL（MySQL 没有） |
| --- | --- | --- |
| 含义 | **单条** DDL 语句自身不可分割 | DDL 可以放进事务，随 `ROLLBACK` 撤销 |
| 崩溃 | 恢复后要么全有要么全无 | — |
| 用户事务中 | DDL 仍会**隐式提交**当前事务，且自身不可回滚 | 可回滚（PostgreSQL 支持） |

```sql
BEGIN;
INSERT INTO journey VALUES (99, 99, 'x');
CREATE TABLE t_side (id INT);   -- 隐式 COMMIT：上面的 INSERT 已被提交！
ROLLBACK;                     -- 回滚不了任何东西
```

其他边界：原子 DDL 只覆盖 **InnoDB**（及支持原子 DDL 的引擎），MyISAM 表的 DDL 仍可能部分成功；`DROP TABLE t1, t2` 中若 t2 不存在，8.0 整条语句失败且 **t1 不会被删除**（5.7 则会删掉 t1 再报错）——这是官方原子 DDL 文档给出的典型对比例。面试答到「InnoDB 单条 DDL 原子、跨语句不原子、DDL 隐式提交」这一层即可。

**追问：为什么 MySQL 不做事务 DDL？**
DDL 涉及文件系统操作（建删 `.ibd`）、字典缓存失效、MDL 升级，要支持事务内回滚需要把这些全部纳入事务边界，复杂度极高；8.0 的选择是先把「单语句原子 + 崩溃安全」做扎实。这是工程取舍，不是能力缺失的借口—— PostgreSQL 证明了另一条路可行，代价是它的 DDL 与 MVCC 耦合更深。

---

## 6. 高频追问集

**Q1：一条 SQL 发给 MySQL 后发生了什么？（必考，按层答）**
期望答案：连接器认证并加载权限 →（8.0 无查询缓存）→ 解析器词法/语法分析生成 parse tree → prepare 阶段检查表/列存在性、绑定名字、查权限 → 优化器基于成本选执行计划 → 执行器按火山模型逐行调 handler API，InnoDB 在 B+ 树上定位记录、做 MVCC 可见性判断后返回行 → 结果集发回客户端。若是 UPDATE，提交阶段还有 redo prepare → binlog → redo commit 的两阶段提交。能报出 `dispatch_sql_command`、`Sql_cmd_dml::prepare`、`JOIN::optimize`、`ExecuteIteratorQuery` 几个锚点更佳。

**Q2：查询缓存为什么被移除？**
期望答案：四个致命伤——表级失效粒度太粗（写一行灭全表缓存）、全局互斥锁导致多核下越并发越慢、字节级匹配命中率低、收益只惠及命中查询而维护成本全局摊派。5.6 默认关、5.7.20 废弃、8.0 删代码。替代是应用层缓存/代理缓存，把失效粒度做细。注意与 Buffer Pool 区分：后者缓存数据页，仍然健在。

**Q3：优化器和执行器分别做什么？**
期望答案：优化器是**决策者**——逻辑变换 + 基于成本选访问路径与连接顺序，产出计划，不碰数据；执行器是**执行者**——按计划构建迭代器树，逐行调引擎接口拉数据、做算子计算（过滤/连接/聚合/排序）、发结果。优化器可能因统计信息失真选错计划；执行器忠实执行计划，计划错了它不会纠正。

**Q4：解析器和预处理器有什么区别？**
期望答案：解析器管**语法**（文本→parse tree，不依赖运行时状态），预处理器管**语义**（表/列存在性、名字解析、类型推导、权限，需要查数据字典）。证据：`SELCT 1` 报 1064（语法），`SELECT * FROM 不存在的表` 报 1146（语义，语法合法）。8.0 中「预处理器」不是独立组件，对应 `Sql_cmd_dml::prepare` 阶段。

**Q5：为什么用可插拔存储引擎？代价是什么？**
期望答案：SQL 解析/优化/权限/复制等公共能力做一次全引擎共享，存储策略可按场景替换；边界是 handler API 这个逐行窄接口。代价：优化器难以利用引擎内部结构（成本模型只能按接口估算）、每行虚函数调用开销、引擎独有能力（MVCC）无法被 Server 层统一利用（`COUNT(*)` 差异）。现实中 OLTP 基本只有 InnoDB，可插拔更多是架构解耦价值。

**Q6：MySQL 为什么是一个连接一个线程？连接多了会怎样？**
期望答案：模型简单、会话状态（THD）天然隔离。代价是线程数≈连接数，内存与上下文切换开销大；活跃并发超过 CPU/IO 承载后吞吐不升反降。缓解：客户端连接池控总量、服务端线程池（企业版/Percona/MariaDB）解绑连接与线程、ProxySQL 做 multiplexing。

**Q7：thread cache 是什么？什么时候有用？**
期望答案：缓存断开连接后的空闲线程供复用，默认 `8 + max_connections/100` 上限 100。只对短连接风暴有用；长连接池场景基本用不上。用 `Threads_created / Connections` 评估命中率。

**Q8：UPDATE 为什么要两阶段提交？崩溃在中间怎么办？**
期望答案：redo 在引擎层、binlog 在 Server 层，必须保证两份日志对提交与否一致，否则主从分叉。顺序：redo prepare → binlog 落盘 → redo commit。崩溃恢复看 binlog 完整性：完整则补提交，不完整则回滚。双 1 参数控制两次关键 fsync 的强度。

**Q9：8.0 的数据字典存在哪？原子 DDL 和事务 DDL 什么区别？**
期望答案：`.frm` 移除，元数据进 InnoDB DD 表，物理在独立的 `mysql.ibd` 表空间（不是 ibdata1）。原子 DDL = 单条 DDL 不可分割、崩溃可恢复；事务 DDL = DDL 可随事务 ROLLBACK，MySQL 不支持，DDL 仍隐式提交。

**Q10：执行器是批量读数据吗？**
期望答案：不是。火山模型逐行拉取，每行一次 `Read()` 调用链；优点是算子可组合、流式省内存，代价是虚函数调用开销、无向量化。8.0.18 起迭代器执行器 + hash join 是主要改进，`EXPLAIN ANALYZE` 可观察每算子真实行数与耗时。

---

## 7. 参考资料

**官方文档与博客**（dev.mysql.com 在本环境直接抓取被 403 拦截，以下事实经搜索结果中的官方页面摘要与源码交叉核实）：

- Connection Interfaces（max_connections+1 保留连接、管理端口）：<https://dev.mysql.com/doc/refman/8.0/en/connection-interfaces.html>
- Too many connections：<https://dev.mysql.com/doc/refman/8.0/en/too-many-connections.html>
- MySQL Connection Handling and Scaling（线程模型、thread cache、连接数经验法则）：<https://dev.mysql.com/blog-archive/mysql-connection-handling-and-scaling/>
- MySQL 8.0: Retiring Support for the Query Cache：<https://dev.mysql.com/blog-archive/mysql-8-0-retiring-support-for-the-query-cache/>
- Transactional Storage of Dictionary Data（mysql.ibd）：<https://dev.mysql.com/doc/refman/8.0/en/data-dictionary-transactional-storage.html>
- The mysql System Schema（权限表 InnoDB 化）：<https://dev.mysql.com/doc/refman/8.0/en/system-schema.html>
- Atomic DDL：<https://dev.mysql.com/doc/refman/8.0/en/atomic-ddl.html>
- EXPLAIN（FORMAT=TREE / ANALYZE）：<https://dev.mysql.com/doc/refman/8.0/en/explain.html>
- Native Pluggable Authentication（mysql_native_password 8.0.34 废弃 / 8.4 禁用 / 9.0 移除）：<https://dev.mysql.com/doc/refman/8.4/en/native-pluggable-authentication.html>
- MySQL 9.7 Release Notes（hypergraph 进入社区版，WL #17265）：<https://dev.mysql.com/doc/relnotes/mysql/9.7/en/news-9-7-0.html>
- The hypergraph optimizer is now available in MySQL 9.7 Community Edition（2026-04-27，默认关闭）：<https://blogs.oracle.com/mysql/the-hypergraph-optimizer-is-now-available-in-mysql-9-7-community-edition>

**源码锚点汇总**（mysql-server 官方仓库 8.0 分支，<https://github.com/mysql/mysql-server>；行号为核实时快照，随版本漂移，以函数名为准）：

| 锚点 | 位置 | 用途 |
| --- | --- | --- |
| `sql_parse.cc#do_command / dispatch_command / dispatch_sql_command / parse_sql` | Server 层 | 命令读取、分发、解析入口（8.0.23 前名为 `mysql_parse`） |
| `sql_lex.cc#MYSQLlex / THD::sql_parser`、`sql_yacc.yy` | Server 层 | 词法/语法分析 |
| `sql_select.cc#Sql_cmd_dml::prepare / Sql_cmd_dml::execute` | Server 层 | 语义检查与执行入口 |
| `sql_resolver.cc#Query_block::setup_tables / flatten_subqueries`、`sql_base.cc#setup_fields` | Server 层 | 表/列名字解析；子查询展开在 prepare（resolve）阶段 |
| `sql_optimizer.cc#JOIN::optimize` | Server 层 | 优化器（5.7 亦在此文件） |
| `sql_executor.cc#JOIN::create_access_paths` | Server 层 | 构建迭代器树 |
| `sql_union.cc#Query_expression::ExecuteIteratorQuery` | Server 层 | 迭代器执行主循环（8.0.23 及以前名 `SELECT_LEX_UNIT::ExecuteIteratorQuery`） |
| `sql/iterators/basic_row_iterators.cc#TableScanIterator::Read` | Server 层 | 全表扫描迭代器 |
| `sql/handler.h#handler`（`ha_rnd_next` / `ha_update_row` / 虚函数） | 边界 | handler API 契约 |
| `sql/handler.cc#ha_commit_trans` | Server 层 | 提交总入口（两阶段提交驱动） |
| `sql/binlog.cc#MYSQL_BIN_LOG::ordered_commit / process_flush_stage_queue / process_commit_stage_queue` | Server 层 | binlog 组提交三阶段 |
| `sql/sql_update.cc#Sql_cmd_update::update_single_table` | Server 层 | 单表 UPDATE |
| `ha_innodb.cc#ha_innobase::rnd_next / general_fetch / update_row / innobase_xa_prepare / innobase_commit` | InnoDB | 引擎读写与事务钩子 |
| `row0sel.cc#row_search_mvcc`、`row0mysql.cc#row_update_for_mysql` | InnoDB | MVCC 读 / 行更新 |
| `buf0buf.cc#buf_page_get_gen` | InnoDB | 页加载 |
| `log0ddl.cc` | InnoDB | DDL log（原子 DDL 崩溃恢复） |
| `sql/dd/cache/dictionary_client.h#Dictionary_client` | Server 层 | 数据字典访问入口 |
| `connection_handler_per_thread.cc#add_connection / handle_connection / block_until_new_connection` | 连接层 | 一连接一线程与 thread cache |
| `mysqld.cc`（thread_cache_size 自动计算）、`net_serv.cc`（`NET_WAIT_TIMEOUT`）、`sys_vars.cc`（`admin_port` 等） | 连接层 | 默认值与参数 |

**未验证项说明**：① 线程池插件（企业版/Percona/MariaDB）不在社区版源码中，2.4 节依据官方与发行版文档描述；② 原子 DDL 的官方页面未能直接抓取，行为描述经官方 Labs 博客摘要与 `log0ddl.cc` 源码存在性交叉印证；③ hash join 引入（8.0.18）与 BNL 移除（8.0.20）为官方文档口径，未逐 tag 核验源码。

---

## 附：一页速记

1. **三层**：连接层（认证/线程）→ Server 层（解析/prepare/优化/执行 + binlog）→ 引擎层（InnoDB）。边界是 `handler.h#handler` 的虚函数契约；binlog 在 Server 层、redo 在引擎层。
2. **连接**：一连接一线程（THD）；`max_connections` 默认 151（+1 留给 CONNECTION_ADMIN）；`wait_timeout` 默认 28800；thread cache 默认 `8+max_connections/100` 上限 100；连接池在客户端、线程池在服务端（企业版/Percona）。
3. **SELECT 五关**：连接器（权限快照）→ 解析器（`MYSQLlex`+`sql_yacc.yy`，只管语法）→ prepare（`Sql_cmd_dml::prepare`，表/列存在性与权限）→ 优化器（`JOIN::optimize` 在 `sql_optimizer.cc`，成本决策）→ 执行器（`ExecuteIteratorQuery`，火山模型逐行 `Read()`）。
4. **查询缓存**：8.0 删净（`sql_cache.cc` 消失）。死因：表级失效 + 全局锁 + 字节级匹配 + 收益不可预期。Buffer Pool 是另一回事，别混。
5. **入口函数改名**：`mysql_parse` → `dispatch_sql_command`（8.0.23 起）。
6. **UPDATE**：执行器 `ha_update_row` → InnoDB 加载页、写 undo、改记录、生成 redo；提交时 **redo prepare → binlog（flush/sync/commit 组提交）→ redo commit**。崩溃恢复：binlog 完整则提交，否则回滚。双 1 = 两次关键 fsync。
7. **数据字典**：`.frm` 没了，DD 表在独立表空间 `mysql.ibd`（不是 ibdata1），事务性；权限表也 InnoDB 化。原子 DDL = 单条 DDL 不可分割（DDL log 兜底崩溃）；**不等于**事务 DDL，DDL 仍隐式提交。
8. **版本**：`mysql_native_password` 8.0.34 废弃 / 8.4 禁用 / 9.0 移除；hypergraph 优化器 9.7 进社区版、默认关。
9. **一句话**：MySQL 的所有架构题，最终都指向同一个判断——**你知不知道每一层的职责边界在哪：语法与语义的边界（解析器/prepare）、决策与执行的边界（优化器/执行器）、Server 与引擎的边界（handler API）、两份日志的边界（两阶段提交）。**
