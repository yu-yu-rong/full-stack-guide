# 幂等与去重：分布式系统的正确性防线

> 一句话概括：分布式系统里「超时 ≠ 失败、投递 ≠ 恰好一次」，重复请求不是异常而是常态；
> 幂等是操作对状态与副作用的承诺，去重是兑现这个承诺的识别手段——本文讲清从唯一索引、Token、状态机、版本号到 MQ 消费与 Idempotency-Key 的完整防线，以及每一层的边界与代价。

预计阅读时间：大约 75 分钟

所属主题：[分布式系统常见面试题总结](summary.md)

本文是模式级专题，以 **MySQL 8.0、Redis 7.x、RocketMQ 5.x、Spring Boot 3.x（Spring Framework 6.x）、HTTP RFC 9110 语义**为基线；源码锚点用 `类名#方法名` 标注，版本差异单独说明。HTTP 语义已对照 RFC 9110 原文、Redis 原子性已对照官方脚本文档、MQ 语义已对照 RocketMQ / Kafka 官方文档核验（见第 12 节）。文中 SQL / Java / Lua 示例按基线 API 编写，**未在本环境编译运行**；个别标注「工程经验」的条目未逐字核验官方页面，引用时请注意。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、3.1、4.1~4.2、5.1~5.2、11 的 Q1/Q5 | 为什么必须幂等、哪些操作天然幂等、唯一索引和 Token 怎么写 |
| 中级（1~3 年） | 全部，重点 3.2~3.4、4.4、5.4、6、8 | 同事务原子性、先删后删的取舍、状态机与版本号的分工、消费幂等 |
| 高级（3 年+） | 3.3、5.4、6.3、7、8.3~8.5、9、10 | upsert 边界、ABA、锁与幂等的组合、广播消费、结果缓存、排查 SOP |
| 选型/架构 | 1.4、2.3、3.4、7.3、9.3、10.2~10.3 | 去重存储选型、分片下的唯一键、键生成责任、重试预算、返回语义 |

目录：

1. 为什么分布式必须幂等
2. 天然幂等与非幂等操作分类
3. 唯一索引与去重表
4. Token 机制
5. 状态机幂等
6. 乐观锁版本号
7. 分布式锁 + 幂等组合
8. MQ 消费幂等
9. 接口层幂等键设计（Idempotency-Key）
10. 踩坑与排查清单
11. 高频追问集
12. 参考资料

---

## 1. 为什么分布式必须幂等

### 1.1 重复请求的四个来源

**结论**：只要系统跨进程、跨网络、跨存储，重复请求就不可消除——它不是 bug，而是分布式系统的正常工作状态。

| 来源 | 场景 | 为什么不可避免 |
| --- | --- | --- |
| 超时重试 | 调用支付接口超时，SDK / 网关 / 用户自动重试 | 超时只说明「没按时收到响应」，不说明「对方没执行」（见 1.2） |
| MQ at-least-once | 消费成功但 ack 丢失、rebalance 后分区重新分配、生产端重发 | 主流 MQ 默认语义就是「不丢但可能重」，详见 [Kafka 总结 §7](../kafka/summary.md) |
| 用户重复提交 | 双击按钮、刷新页面、浏览器回退重发、弱网下反复点击 | 客户端行为不受服务端控制 |
| 故障转移重放 | 主从切换后新主重放日志、消费者崩溃后从上次位点重读、运维重置位点回溯 | 恢复机制的本质就是「重做一段可能已做过的工作」 |

四类来源对应四类防线：接口层幂等键（第 9 节）、消费去重（第 8 节）、Token / 唯一键（第 3、4 节）、状态机与对账（第 5、10 节）。**没有任何一层能单独覆盖全部来源**，核心链路通常是组合拳。

### 1.2 超时 = 结果未知，而不是失败

一次 RPC 超时后，真实世界处于三种状态之一，调用方**无法区分**：

```mermaid
sequenceDiagram
    participant C as 调用方
    participant S as 服务端（扣款）
    C->>S: 扣款请求（orderNo=1001, 100元）
    Note over S: 情况A：请求根本没到（网络丢包）
    Note over S: 情况B：已扣款成功，响应在回程丢失
    Note over S: 情况C：还在执行，只是慢
    S--xC: 响应丢失 / 迟迟不回
    Note over C: 超时。三种情况在调用方看来一模一样
    C->>S: 重试同一请求
    Note over S: 情况B下：再扣 100 元 → 重复扣款事故
```

这就是分布式系统的基本困难：**失败检测不可靠**。调用方永远不能把「我没收到成功响应」当成「对方没执行」，于是只剩两条路——要么不重试（接受可能丢），要么重试并保证重复执行无害（幂等）。RFC 9110 把这一点写进了方法语义的设计动机（§9.2.2 原文）：

> "Idempotent methods are distinguished because the request can be repeated automatically if a communication failure occurs before the client is able to read the server's response."

失败模型与一致性模型的完整讨论见 [CAP 与一致性模型](cap-and-consistency-models.md)。本文只强调工程推论：**重试是可用性的必需品，幂等是重试的许可证**。

### 1.3 幂等的定义：对状态与副作用的承诺

数学上幂等指 `f(f(x)) = f(x)`。落到分布式系统，定义要拆成两个对象：

- **对系统状态**：同一操作执行一次和执行多次，数据库 / 缓存 / 下游服务的最终状态相同；
- **对外副作用**：短信只发一条、款只扣一次、券只发一张——副作用往往不可回滚，是幂等最硬的约束。

两个必须澄清的边界：

1. **「效果相同」不等于「响应相同」**。RFC 9110 §9.2.2 明确：幂等只约束用户请求的预期效果，服务端可以为每次请求单独记日志、保留修订历史（"a server is free to log each request separately, retain a revision control history"）；重复 DELETE 第一次返回 200、第二次返回 404，状态效果依然幂等。「每次都返回一模一样的响应体」是更强的**结果重放**要求，需要结果缓存（第 9 节），不是幂等的定义。
2. **幂等不等于并发安全**。两个重复请求**同时**到达时，「先查后写」的检查会双双通过（第 3.1 节），幂等实现本身必须是原子的。

### 1.4 幂等 vs 去重 vs 加锁

| 概念 | 定位 | 回答的问题 | 典型实现 |
| --- | --- | --- | --- |
| 幂等 | **操作的性质** | 重复执行是否无害？ | 绝对值赋值、DELETE by id、带唯一键的 INSERT |
| 去重 | **识别的手段** | 这个请求是不是已经处理过？ | 唯一索引、去重表、Redis SETNX、Token、结果缓存 |
| 加锁 | **并发的互斥** | 同一时刻是否只有一个执行者？ | 分布式锁、数据库行锁、synchronized |

三者关系一句话：**去重是让非幂等操作获得幂等效果的最通用手段；锁只解决「同时」，不解决「再次」**。把非幂等的 `INSERT` 加上业务唯一键，就把「识别重复」下沉给了数据库的原子约束；而「加了锁就幂等」是高频错误结论（第 7 节专门拆解）。

---

## 2. 天然幂等与非幂等操作分类

### 2.1 SQL 与常用命令分类表

**结论**：判断标准只有一条——**操作写的是「目标状态（绝对值）」还是「变化量（增量）」**。写绝对值的天然幂等，写增量的天然非幂等。

| 操作 | 示例 | 幂等？ | 说明 |
| --- | --- | --- | --- |
| SELECT | `SELECT * FROM orders WHERE id=1` | ✅ | 只读，不改状态；注意多次读之间数据可能被别人改（一致性是另一个问题） |
| DELETE（绝对值） | `DELETE FROM orders WHERE id=1` | ✅ | 删一次和删十次，终态都是「不存在」；响应可以不同（200→404） |
| UPDATE 绝对值赋值 | `UPDATE orders SET status='PAID' WHERE id=1` | ✅ | 重复执行终态相同 |
| UPDATE 增量 | `UPDATE account SET balance=balance-100 WHERE id=1` | ❌ | 执行两次扣两次 |
| INSERT（无唯一键） | `INSERT INTO orders(...) VALUES(...)` | ❌ | 执行两次产生两行 |
| INSERT（业务唯一键） | `INSERT ... uk_order_no` 冲突即跳过 | ✅（经去重改造） | 唯一索引把重复识别原子化（第 3 节） |
| Redis SET / SADD / DEL | `SET k v`、`SADD s m`、`DEL k` | ✅ | 写绝对值 / 集合语义 |
| Redis INCR / LPUSH / ZINCRBY | `INCR counter` | ❌ | 增量语义，重复执行累加 |

**实践**：评审写接口时先问「这条 SQL 是绝对值还是增量」。增量操作要么改造成绝对值（带版本号，第 6 节），要么配去重键（第 3 节），没有第三条路。

### 2.2 HTTP 方法语义（RFC 9110）

**结论**：RFC 9110 §9.2.2 定义——「多个相同请求对服务端的**预期效果**与单个请求相同」即幂等；本规范定义的方法中，**PUT、DELETE 和所有安全方法（GET/HEAD/OPTIONS/TRACE）是幂等的**。

| 方法 | 安全（只读语义） | 幂等 | 规范出处 | 备注 |
| --- | --- | --- | --- | --- |
| GET / HEAD | ✅ | ✅ | RFC 9110 §9.3.1 / §9.3.2 | 安全方法都幂等 |
| OPTIONS / TRACE | ✅ | ✅ | RFC 9110 §9.3.7 / §9.3.8 | — |
| PUT | ❌ | ✅ | RFC 9110 §9.3.4 | 语义是「用请求体**整体创建或替换**目标资源的状态」 |
| DELETE | ❌ | ✅ | RFC 9110 §9.3.5 | 重复删除响应可不同（404），状态效果相同 |
| POST | ❌ | ❌ | RFC 9110 §9.3.3 | 「按资源自身语义处理请求体」，语义上不承诺幂等 |
| PATCH | ❌ | ❌（不保证） | RFC 5789 | 规范明确 PATCH 既不安全也不幂等；可以**设计成**幂等（如字段绝对值替换） |

三个高频误区：

1. **幂等是语义契约，不是实现保证**。PUT 的幂等来自「整体替换」语义；如果你把 `PUT /account/1` 实现成 `balance = balance + delta`，它既违反 PUT 语义也不幂等——「带增量语义的 PUT」是真实事故来源（追问 Q5）。方法名不替你兜底，实现才兜底。
2. **POST 不幂等 ≠ POST 不能做成幂等**。POST 是最常用的写入口，幂等要靠 Idempotency-Key（第 9 节）或业务唯一键补出来。RFC 9110 同时规定：客户端 **SHOULD NOT** 自动重试非幂等请求，除非有手段确认语义幂等或原请求从未被执行；代理 **MUST NOT** 自动重试非幂等请求。
3. **幂等与响应码无关**。DELETE 返回 404 不代表「不幂等」，只代表资源已不存在——状态效果仍然一致。

### 2.3 把非幂等改造成幂等的三条路

| 路线 | 做法 | 例子 | 适用 |
| --- | --- | --- | --- |
| 绝对值化 | 增量 → 目标值 + 并发控制 | `balance=balance-100` → 读余额算出目标值，`SET balance=900, version=version+1 WHERE version=旧值` | 金额、库存等可计算目标值的字段 |
| 唯一键化 | 给「创建」类操作加业务唯一键 | INSERT 订单带 `uk_order_no`；积分流水带 `uk(order_no, type)` | 一切「产生新记录」的操作 |
| 状态机化 | 任意更新 → 条件流转 | `UPDATE ... SET status='PAID' WHERE status='CREATED'` | 有明确生命周期的业务对象 |

三条路可以叠加：状态机推进 + 流水唯一键 + 版本号，是交易类系统的标准配置。

---

## 3. 唯一索引与去重表

### 3.1 业务唯一键 + INSERT 冲突捕获

**结论**：唯一索引是数据库送给你的**原子去重器**——它把「先查是否存在、再插入」两步合并成索引维护内部的一次原子判定，天然防住并发重复。这是所有去重手段里正确性最硬的一层。

```sql
-- MySQL 8.0：订单表直接用业务单号做唯一键
CREATE TABLE payment_order (
  id          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  order_no    VARCHAR(64)     NOT NULL COMMENT '业务单号，客户端/上游生成，重试间稳定',
  user_id     BIGINT UNSIGNED NOT NULL,
  amount      DECIMAL(12,2)   NOT NULL,
  status      VARCHAR(16)     NOT NULL DEFAULT 'CREATED',
  created_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_order_no (order_no)
) ENGINE=InnoDB;
```

```java
// Spring Boot 3.x + JdbcTemplate（示例未编译运行）
public PayResult createOrder(CreateOrderCmd cmd) {
    try {
        jdbc.update("INSERT INTO payment_order(order_no, user_id, amount) VALUES (?,?,?)",
                cmd.orderNo(), cmd.userId(), cmd.amount());
        return PayResult.created(cmd.orderNo());          // 首次：正常创建
    } catch (DuplicateKeyException e) {
        PaymentOrder existing = queryByOrderNo(cmd.orderNo());
        // 关键：确认是「同一笔业务的重复」，而不是撞了别人的唯一键
        if (!existing.getUserId().equals(cmd.userId())
                || existing.getAmount().compareTo(cmd.amount()) != 0) {
            throw new BizException("订单号冲突");          // 不同业务撞键，必须报错
        }
        return PayResult.created(existing.getOrderNo());   // 重复请求：幂等成功
    }
}
```

**机制（源码锚点）**：`DuplicateKeyException` 不是 JDBC 原生异常，是 Spring 异常翻译的产物：

- `JdbcAccessor#getExceptionTranslator`：**Spring 6.0 起**默认 `SQLExceptionSubclassTranslator`（5.x 默认 `SQLErrorCodeSQLExceptionTranslator`；classpath 根目录有用户自定义 `sql-error-codes.xml` 时仍走后者）；
- `SQLExceptionSubclassTranslator#doTranslate`：`SQLIntegrityConstraintViolationException` 且 `SQLStateSQLExceptionTranslator#indicatesDuplicateKey` 命中时翻译为 `DuplicateKeyException`——判定条件是 SQLSTATE `23505`，或 SQLSTATE `23000` 且错误码在 `{1, 301, 1062, 2601, 2627}` 中（**MySQL 1062 命中**）；
- MyBatis-Spring 路径：`MyBatisExceptionTranslator` 默认构造 `SQLErrorCodeSQLExceptionTranslator`，其 `sql-error-codes.xml` 中 MySQL 的 `duplicateKeyCodes=1062`，同样翻译为 `DuplicateKeyException`。

**边界/代价**：

- **捕获冲突 ≠ 无脑返回成功**。必须校验已存在记录与当前请求是同一笔业务（用户、金额、参数指纹），否则「不同请求撞了同一个键」会被误吞成幂等成功——这是静默数据错误，比报错危险得多。
- 唯一键要用**业务键**（订单号、请求 ID），不要用自增 id 或时间戳——重试之间必须稳定。
- 唯一索引有写放大与存储成本；冲突时 InnoDB 仍会消耗自增值（见 3.3），高冲突场景自增 id 会出现空洞。

**追问：为什么「先 SELECT 再 INSERT」防不住并发？** 两个事务同时 SELECT 都查到「不存在」，随后都 INSERT——检查与写入之间没有原子性。唯一索引把判定放进索引结构内部，并发 INSERT 同一键时只有一个成功，另一个收到 1062。**检查必须和写入在同一个原子操作里**，这是全文反复出现的主线。

### 3.2 去重表与业务操作同事务（原子性关键）

**结论**：独立去重表（记录「哪个请求已被处理」）必须与业务写入**在同一个本地事务里提交**——要么都在，要么都不在。任何「先标记、后业务」且两者不同事务 / 不同存储的方案，都存在崩溃窗口。

**反例：先写 Redis 去重，再做业务**

```mermaid
sequenceDiagram
    participant C as 消费者
    participant R as Redis
    participant D as MySQL
    C->>R: SETNX dedup:order1001 OK（抢占成功）
    C->>D: 执行业务写入……
    Note over C: 进程崩溃 / DB 提交失败
    Note over R: 去重键还在（TTL 未到）
    C->>R: 重试：SETNX dedup:order1001 → 失败
    Note over C: 判定「已处理」直接跳过<br/>但业务从未成功 → 消息被永久拒绝
```

这个窗口有两个方向的事故：**标记成功 + 业务失败 → 永久拒绝**（上图）；反过来**业务成功 + 标记失败 → 重复执行**。Redis 与 MySQL 之间没有事务，两个方向都堵不死。

**正确写法：去重记录与业务同库同事务**

```java
// Spring Boot 3.x：TransactionTemplate 编程式事务（示例未编译运行）
public ConsumeResult onMessage(PayMessage msg) {
    String bizKey = msg.orderNo() + ":" + msg.eventType();
    try {
        txTemplate.executeWithoutResult(status -> {
            dedupMapper.insert(bizKey, consumerGroup);   // 去重表唯一键 uk(group, biz_key)
            pointsService.grant(msg);                    // 业务写入（同一个 MySQL 事务）
        });
        return ConsumeResult.SUCCESS;
    } catch (DuplicateKeyException e) {
        return ConsumeResult.SUCCESS;                    // 已处理过：幂等成功
    } catch (Exception e) {
        return ConsumeResult.FAILURE;                    // 事务已回滚，去重记录也不存在，可安全重试
    }
}
```

崩溃在任何一步，事务回滚后去重记录与业务数据**同时消失**，重试可以完整重来；提交成功后两者**同时存在**，重试被唯一键挡住。这就是「同事务」的全部意义。

**边界/代价**：

- 去重表必须与业务表**同库**（至少同一数据源事务）。跨库就退化成跨存储一致性问题——此时要么把唯一键直接建在业务表上（3.1），要么走事务消息 / outbox，见 [分布式事务](distributed-transactions.md)。
- 去重表只增不减会膨胀：按 `created_at` 定期归档 / 删除，保留窗口必须覆盖最大重放窗口（第 10.1 节）。
- **Redis 的正确定位是快速路径过滤器，不是事实源**：SETNX 挡掉绝大多数重复、降低 DB 冲突压力，最终判定永远落在 DB 唯一键上（第 8.3 节模式 C）。

### 3.3 upsert 与 INSERT IGNORE 的边界

`INSERT ... ON DUPLICATE KEY UPDATE`（upsert）可以把「冲突捕获」变成一条 SQL，但边界很多：

```sql
-- 幂等 upsert：冲突时执行 no-op 更新，affected rows = 0 即「重复」
INSERT INTO payment_order(order_no, user_id, amount) VALUES ('O1001', 1, 100.00)
ON DUPLICATE KEY UPDATE order_no = order_no;
```

**affected rows 语义（MySQL 8.0 官方文档核验）**：

| 情形 | affected rows | 备注 |
| --- | --- | --- |
| 插入新行 | 1 | — |
| 更新了已有行（值有变化） | 2 | 不是 1！判断「是否首次」别用 `rows>0` |
| 已有行被设为当前值（no-op） | 0 | 连接指定 `CLIENT_FOUND_ROWS` 时变为 1 |

其余边界：

- **多唯一索引的表慎用 upsert**：官方明确「一般应避免在有多个唯一索引的表上使用 ON DUPLICATE KEY UPDATE」——冲突判定等价于 `UPDATE ... WHERE a=1 OR b=2 LIMIT 1`，可能更新到非预期的行。去重表只留一个业务唯一键。
- **自增空洞**：冲突时 INSERT 部分仍会推进 AUTO_INCREMENT 计数器，高重复率下 id 空洞明显（不影响正确性，影响容量预估与「id 连续」的隐含假设）。
- **`INSERT IGNORE` 会吞掉的不只是重复键**：数据截断、非空约束等错误也被降级为 warning，静默写入脏数据。去重场景优先「普通 INSERT + 捕获 DuplicateKeyException」或 no-op upsert，IGNORE 只在明确知道副作用时用。
- **`REPLACE INTO` 不是幂等 upsert**：它是 DELETE + INSERT，会改变自增 id、触发 delete 触发器、级联删除外键子表——去重场景禁用。
- **锁与死锁（工程经验，未逐字核验官方页面）**：RR 隔离级别下唯一键冲突检查会加 next-key 锁，并发插入相同键、或「插入冲突转更新」的路径可能产生死锁（MySQL 错误码 1213，SQLSTATE 40001）。注意 Spring 的翻译口径与 §3.1 一致：6.0 起默认的 `SQLExceptionSubclassTranslator` 把它归入 `SQLTransactionRollbackException` 分支，翻译为 `CannotAcquireLockException`（未命中锁状态判定时为 `PessimisticLockingFailureException`）；`DeadlockLoserDataAccessException` 只在 `SQLErrorCodeSQLExceptionTranslator` 路径出现（`sql-error-codes.xml` 的 `deadlockLoserCodes=1213`）。高并发去重写入要监控死锁率，必要时降低事务粒度。
- 版本注：MySQL 8.0.19 起支持行别名 `INSERT ... VALUES (...) AS new ON DUPLICATE KEY UPDATE col=new.col`；8.0.20 起 `VALUES(col)` 写法被标记废弃，新代码用行别名。

### 3.4 分库分表下的唯一键

**结论**：MySQL 的唯一索引是**单表（单分片）内**的约束。分库分表后，如果唯一键不包含分片键，同一个 `order_no` 路由到不同分片就能各插一条——全局唯一性静默失效。

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| 唯一键含分片键 | `UNIQUE KEY (user_id, order_no)`，按 user_id 分片 | 只保证「同用户内唯一」；order_no 全局唯一要靠生成规则（见 [分布式 ID 生成](distributed-id-generation.md)） |
| 按去重键路由 | 去重表 / 业务表直接按 order_no 分片 | 与按 user_id 查询的访问模式冲突，可能要异构索引表 |
| 全局二级索引 / 独立去重服务 | 中间件全局索引或集中式去重存储 | 多一次网络往返；去重服务与业务库又不同事务，回到 3.2 的原子性问题 |

**实践优先级**：能把唯一键建在业务表上、且业务表按该键路由，就不要引入独立去重表——独立去重表一旦与业务不同库，同事务原子性就没了。分片策略与路由的完整讨论见 [一致性哈希与分片](consistent-hashing-and-sharding.md)。

---

## 4. Token 机制

### 4.1 流程：申请 → 携带 → 原子校验并删除

**结论**：Token 是服务端发给客户端的「一次性提交许可证」。正确性来自**校验与删除的原子性**：同一个 token 只有一个请求能消费成功。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    participant R as Redis
    C->>S: ① GET /submit-token（进入表单页时）
    S->>R: SET token:{uuid} user:1001 NX EX 300
    S-->>C: 返回 uuid
    C->>S: ② POST /orders（携带 token=uuid）
    S->>R: GETDEL token:{uuid}（原子取走）
    alt 返回值 == 当前用户绑定
        S->>S: ③ 执行业务（创建订单）
        S-->>C: 成功
    else 返回 nil（已被消费 / 过期 / 伪造）
        S-->>C: 拒绝：重复提交或 token 失效
    end
```

### 4.2 Redis 实现：GETDEL 或 Lua

```bash
# 申请：NX 保证不覆盖已有 token，EX 300 覆盖用户填表时长
SET token:8f3a2c1e user:1001 NX EX 300

# 提交：GETDEL 一条命令原子地「取值 + 删除」（Redis 6.2+，基线 7.x 可用）
GETDEL token:8f3a2c1e
# 返回 "user:1001" → 校验绑定后执行业务；返回 nil → 拒绝
```

需要「校验绑定值再删除」的复合逻辑时用 Lua（原子性依据见 [Redis 总结 §8](../redis/summary.md)：脚本执行期间阻塞所有其他命令，官方文档原文 "Redis guarantees the script's atomic execution"）：

```lua
-- KEYS[1]=token:{uuid}  ARGV[1]=期望的绑定值（如 user:1001）
local v = redis.call('GET', KEYS[1])
if v == ARGV[1] then
    return redis.call('DEL', KEYS[1])   -- 返回 1：消费成功
end
return 0                                -- 不存在 / 绑定不符：拒绝
```

**机制与边界**：

- **并发**：两个请求同时 GETDEL 同一 token，Redis 单线程命令执行保证只有一个拿到值，另一个得到 nil——不需要额外加锁。
- **过期**：TTL 到期后 token 自动消失，提交被拒。这是**体验损失而非正确性损失**：用户重新进入页面拿新 token 即可。TTL 要覆盖「填表 + 弱网重试」的合理时长（常见 5~30 分钟）。
- **Cluster**：单 key 操作无跨槽问题；Lua 脚本访问的所有 key 必须显式经 `KEYS` 传入（官方 EVAL 文档要求），多 key 须同 hash tag。
- **Redis 不是事实源**：主从异步复制下故障转移可能丢 token（写入未同步），表现为「token 凭空消失 / 复活」。Token 挡的是体验层重复提交，资金级正确性仍要业务唯一键兜底（第 7.3 节同理）。
- 版本注：Lua 脚本复制在 Redis 5.0 起默认 effects replication，7.0 起不再支持 verbatim 复制（官方脚本文档）；脚本中途报错**不回滚**已执行的写命令，所以脚本要短、逻辑要简单。

### 4.3 DB 实现：DELETE 影响行数

token 存业务库时，用 DELETE 的影响行数做原子判定，且可以与业务同事务：

```sql
CREATE TABLE submit_token (
  token      VARCHAR(64) NOT NULL,
  user_id    BIGINT UNSIGNED NOT NULL,
  expire_at  DATETIME NOT NULL,
  PRIMARY KEY (token)
) ENGINE=InnoDB;

-- 提交时（与创建订单同一事务）：
DELETE FROM submit_token WHERE token = ? AND user_id = ? AND expire_at > NOW();
-- affected rows = 1 → 首次提交，继续业务；0 → 重复 / 过期 / 伪造，拒绝
```

**同事务是 DB 版的最大优势**：删 token 与写订单一起提交，崩溃则一起回滚——token 还在，重试可完整重来，不存在 4.4 的「先删后业务」窗口。代价是 token 读写都压到 DB，高并发表单场景不如 Redis 轻。

### 4.4 先删后执行 vs 先执行后删

Redis 版 token 的消费（GETDEL）与业务执行是两步，顺序是个真实取舍：

| 变体 | 顺序 | 崩溃窗口 | 后果与补救 |
| --- | --- | --- | --- |
| 先删后执行（常见） | GETDEL → 业务 | token 已删、业务未成 | 客户端重试被拒（token 没了）。**正确性无损**（业务没执行，不会重复），但用户被卡住：需要重新申请 token 再提交，或前端引导刷新 |
| 先执行后删 + 唯一键兜底 | 业务（带唯一键）→ DEL token | 业务已成、token 未删 | 重试会再次进入业务，但被**业务唯一键**挡住 → 幂等成功，然后补删 token。体验与正确性都顺 |

**结论**：先执行后删的变体把正确性责任从 token 转移到了业务唯一键——token 退化为「减少无效冲突的入场券」。这也暴露了 Token 机制的根本边界：

> **Token 防的是「同一 token 的重复提交」，防不住「同一业务换了新 token 的重复请求」。** 客户端超时后重新申请 token 再提交（很常见的 SDK 行为），token 校验全部通过——此时只有业务唯一键 / 状态机能挡住。所以 Token 适合表单防重，资金链路的最终防线永远是业务键。

### 4.5 前端防重只是体验层

按钮置灰、提交后跳转（PRG）、loading 遮罩，挡的是「正常用户的误操作」，挡不住：双击竞态（置灰生效前的第二次点击）、curl / 脚本直接调接口、代理层重放、弱网下浏览器自动重发。**前端防重值得做（减少无效请求），但正确性必须在服务端闭环**——面试把前端方案当幂等答案，是典型的层次错位。

---

## 5. 状态机幂等

### 5.1 订单状态流转

**结论**：有生命周期的业务对象，把「任意更新」收敛为「合法状态流转」，重复的流转请求会因为前置状态不匹配而自然失效——状态机是**带业务语义的去重**。

```mermaid
stateDiagram-v2
    [*] --> CREATED: 创建订单
    CREATED --> PAID: 支付成功
    CREATED --> CLOSED: 超时未支付 / 用户取消
    PAID --> SHIPPED: 发货
    PAID --> REFUNDED: 退款
    SHIPPED --> COMPLETED: 确认收货
    COMPLETED --> [*]
    CLOSED --> [*]
    REFUNDED --> [*]
```

### 5.2 条件更新 + 影响行数判断

```sql
-- 推进 CREATED → PAID：WHERE 里的前置状态就是 CAS 的期望值
UPDATE orders
SET status = 'PAID', pay_time = NOW(), pay_channel = ?
WHERE order_no = ? AND status = 'CREATED';
```

```java
// Spring Boot 3.x（示例未编译运行）
public PayResult pay(PayCmd cmd) {
    int rows = jdbc.update(
        "UPDATE orders SET status='PAID', pay_time=NOW() WHERE order_no=? AND status='CREATED'",
        cmd.orderNo());
    if (rows == 1) {
        // 首次推进成功：这里之后才做副作用（发通知、记账，见 5.4）
        return PayResult.paid(cmd.orderNo());
    }
    Order current = queryByOrderNo(cmd.orderNo());
    return switch (current.getStatus()) {
        case "PAID", "SHIPPED", "COMPLETED" -> PayResult.paid(cmd.orderNo()); // 已推进过：幂等成功
        case "CLOSED", "REFUNDED" -> throw new BizException("订单已关闭/退款，拒绝支付");
        default -> throw new BizException("状态异常: " + current.getStatus());
    };
}
```

**机制**：`rows == 0` 有两种成因——**重复请求**（状态已推进）或**非法请求**（状态已关闭），必须回查当前状态区分，不能一律当幂等成功。这是状态机方案比唯一索引多出来的一步，也是它携带业务语义的体现。

### 5.3 并发推进与状态回退

- **并发**：两个支付回调同时执行上面的 UPDATE，InnoDB 行锁让它们串行：第一个把 CREATED 改成 PAID（rows=1），第二个的 `WHERE status='CREATED'` 匹配不到行（rows=0）——**CAS 只有一个成功**，不需要分布式锁。
- **回退与环**：状态图一旦有环（如退款后重新上架），ABA 问题就会出现（第 6.3 节）。交易类状态机应设计成**单向无环**，回退用新状态表达（REFUNDED 而不是改回 CREATED）。
- **乱序消息**：SHIPPED 消息先于 PAID 到达时，条件更新 rows=0，应返回失败触发 MQ 重试（第 8 节），而不是跳过——状态机同时承担了「乱序防护」。

### 5.4 边界：状态机防不住「流转内的副作用」

**结论**：状态机只对**状态变更**去重，对「推进状态之前 / 之外执行的副作用」无能为力。

```java
// ❌ 错误顺序：副作用在 CAS 之前
public void pay(PayCmd cmd) {
    smsService.send(cmd.phone(), "支付成功");   // 两个并发请求都会执行到这里
    int rows = jdbc.update("UPDATE ... WHERE status='CREATED'", ...);
    // 只有一个 rows=1，但短信已经发了两条
}
```

正确姿势：**先 CAS 推进状态（或先落去重键），成功者才执行副作用**；副作用本身也要幂等（短信带业务去重键、记账走唯一流水），跨系统副作用用事务消息 / outbox 兜底，见 [分布式事务](distributed-transactions.md)。另外，副作用执行到一半崩溃时，状态已推进但副作用未完成——重试请求会被状态机判为「已处理」而跳过，副作用就永久丢了。所以**「状态推进 + 副作用」要么同事务（同库），要么走「状态推进 + 待办任务表」让副作用可补偿重做**。状态机不是免死金牌，它只是把重复识别做成了业务语义。

---

## 6. 乐观锁版本号

### 6.1 version 字段 CAS

**结论**：版本号是**通用的并发控制**手段——读时记版本、写时校验版本，防止丢失更新（lost update）。它解决「同时」，不解决「再次」。

```sql
ALTER TABLE account ADD COLUMN version INT NOT NULL DEFAULT 0;

-- 读：SELECT balance, version FROM account WHERE id = 1;  → (1000, 7)
-- 写：绝对值赋值 + 版本 CAS
UPDATE account SET balance = 900, version = version + 1
WHERE id = 1 AND version = 7;
-- rows=1 成功；rows=0 说明有人先改了 → 重读重算再试（有限次）
```

```java
// 有限重试的乐观锁扣减（示例未编译运行）
public void deduct(long accountId, BigDecimal amount) {
    for (int i = 0; i < 3; i++) {
        Account acc = queryAccount(accountId);
        BigDecimal target = acc.getBalance().subtract(amount);   // 绝对值化
        if (target.signum() < 0) throw new BizException("余额不足");
        int rows = jdbc.update(
            "UPDATE account SET balance=?, version=version+1 WHERE id=? AND version=?",
            target, accountId, acc.getVersion());
        if (rows == 1) return;
    }
    throw new BizException("并发冲突，请重试");   // 交给上层带幂等键重试
}
```

**关键边界（高频追问）**：两个**重复的扣款请求**先后到达，各自读版本、各自 CAS——第一个 version 7→8 成功，第二个重读后 version 8→9 **也成功**，款扣了两次。版本号防的是「两个写互相覆盖」，不是「同一笔业务执行两遍」。**乐观锁必须与去重键组合**（扣款流水表 `uk(order_no)`），才构成完整幂等。

### 6.2 与状态机的区别

| 维度 | 状态机条件更新 | 版本号 CAS |
| --- | --- | --- |
| 期望值 | 业务状态（`status='CREATED'`） | 通用计数器（`version=7`） |
| 语义 | 只允许合法流转，携带业务规则 | 只保证「我读之后没人改过」 |
| 去重能力 | 对「同一推进」天然去重（状态回不去） | **不去重**：重复请求可依次通过 |
| 失败处理 | 回查状态区分「重复 / 非法」 | 重读重算重试 |
| 适用 | 订单、审批、任务等有生命周期的对象 | 余额、库存、配置等无状态语义的字段 |

一句话：**状态机是业务语义的 CAS，版本号是无语义的 CAS**；前者能兼职去重，后者不能。

### 6.3 ABA 问题在幂等场景的体现

ABA：值从 A 变到 B 再变回 A，仅比较值的 CAS 无法区分「没变过」和「变过又回来」。版本号单调递增，天然免疫 ABA——这是它相对「裸状态比较」的优势。

但幂等场景里 ABA 以更隐蔽的形式出现：**状态绕了一圈回到原点，重复请求的条件更新再次成功**。例：库存券 `AVAILABLE → SOLD →（退款回补）→ AVAILABLE`，一条迟到的重复「购买」消息此时到达，`WHERE status='AVAILABLE'` 再次命中，又卖了一次。结论：**对带副作用的操作，不要只靠状态 CAS 去重**——状态可以合法地回到原点，「这个请求处理过没有」必须用独立的去重键记录（请求 ID / 业务流水号），它不随业务状态回退。

---

## 7. 分布式锁 + 幂等组合

### 7.1 锁只防并发，不防重复

**结论**：「加了分布式锁就幂等」是错误结论。锁的互斥窗口 = 持锁期间；超时重试恰恰发生在**锁释放之后**，畅通无阻。

| 时刻 | 事件 | 锁状态 |
| --- | --- | --- |
| t1 | 请求 A 拿锁，执行扣款，释放锁 | 空闲 |
| t2 | A 的响应丢失，客户端超时 | 空闲 |
| t3 | 重试请求 A′ 拿锁——**没有任何并发冲突**——再扣一次 | 空闲 |

锁回答的是「同一时刻谁在执行」，幂等回答的是「这件事是不是已经做过」。两个问题正交。

### 7.2 正确组合：锁内去重检查 + 同事务落键

```java
// Redisson + 去重表（示例未编译运行）
public PayResult payWithLock(PayCmd cmd) {
    RLock lock = redisson.getLock("pay:" + cmd.orderNo());
    lock.lock();
    try {
        DedupRecord r = dedupMapper.find(cmd.orderNo());
        if (r != null) return PayResult.from(r);          // 已处理：返回首次结果
        return txTemplate.execute(s -> {
            dedupMapper.insert(cmd.orderNo());            // 唯一键兜底
            return doPay(cmd);
        });
    } finally {
        lock.unlock();
    }
}
```

注意一个反直觉的事实：**有了唯一键兜底，这把锁在正确性上已经是多余的**——并发重复请求会在 INSERT 唯一键处被原子地挡住。锁的价值退化为**性能优化**：让重复请求在锁内「查一下就走」，减少唯一键冲突异常与事务回滚的开销，以及保护「查-算-写」多步复合逻辑。锁与幂等的分工、锁本身的实现与失效场景见 [分布式锁](distributed-locks.md)。

### 7.3 锁失效会放大对幂等的需求

分布式锁自身并不绝对可靠：锁 TTL 短于业务耗时导致提前释放、Redis 主从切换丢锁、客户端 GC 停顿后「持锁幻觉」——都可能出现两个请求同时进入临界区（Redlock 争议与 fencing token 的完整讨论见 [分布式锁](distributed-locks.md) §3、§8；[Redis 总结 §7](../redis/summary.md) 只是摘要）。此时锁内的「先查去重表再执行」也会双双通过检查。**最终判定必须落在存储层的原子约束上**（唯一索引 / 条件更新 / Lua），锁只是减少冲突的前置过滤。这就是「锁是优化，唯一键是底线」的完整含义。

---

## 8. MQ 消费幂等

### 8.1 at-least-once 是常态

**结论**：主流 MQ 的默认投递语义是 at-least-once——不丢但可能重。Kafka 官方设计文档原文："Kafka guarantees at-least-once delivery by default"；消费端「处理完成但位点未提交就崩溃」是重复的经典来源。RocketMQ 官方最佳实践同样明确：「RocketMQ 无法避免消息重复（Exactly-Once），所以如果业务对消费重复非常敏感，务必要在业务层面进行去重处理。」

重复的三个来源与 Kafka 侧的完整机制（幂等生产者、事务、端到端边界）见 [Kafka 总结 §7 消息语义与事务](../kafka/summary.md)，本节不重复，聚焦**消费端怎么做**。

### 8.2 消息唯一键：业务键优于 msgId

**结论**：去重键必须在**重试、重投、重放之间保持稳定**——只有业务键满足。

| 候选键 | 稳定性 | 问题 |
| --- | --- | --- |
| RocketMQ msgId / 5.x MessageId | ❌ | 官方最佳实践原文：「msgId 一定是全局唯一标识符，但实际使用中，可能会存在相同的消息有两个不同 msgId 的情况（消费者主动重发、因客户端重投机制导致的重复等）」——同一业务消息重投后 msgId 变化，去重失效 |
| Kafka offset | ❌ | 重放、跨集群复制、分区扩容后 offset 变化（见 [Kafka 总结 §8](../kafka/summary.md)） |
| 业务键（订单号 + 事件类型） | ✅ | 由业务语义决定，与投递通道无关；RocketMQ 发送时设置到 keys 字段（官方推荐订单 ID 等离散唯一标识），消费端 `MessageView#getKeys` 读取 |

去重键的完整形态通常是 **`consumerGroup + bizKey + eventType`**：同一订单的「支付」和「退款」是两条合法消息，不能互相去重；不同消费组各自消费同一条消息是合法行为（8.5）。

### 8.3 消费与去重的原子性：三种模式

| 模式 | 做法 | 原子性来源 | 适用 |
| --- | --- | --- | --- |
| A 同库事务 | 去重表 INSERT + 业务写入同一本地事务（3.2 代码） | DB 事务 | 通用，去重表与业务同库 |
| B 业务表自带唯一键 | 不建去重表，业务流水本身带 `uk(biz_key, type)`，冲突即跳过 | 唯一索引 | 积分流水、账务分录等「天然有流水表」的场景，最简洁 |
| C Redis 快速路径 + DB 兜底 | SETNX 挡大部分重复，DB 唯一键做最终判定 | DB 唯一索引 | 高吞吐、重复率高，想省 DB 冲突开销 |

模式 C 的窗口要认清：SETNX 成功但 DB 事务失败 → 键残留，TTL 内重试被误拒（**TTL 自愈**，或失败时主动删键）；DB 成功但 SETNX 失败/过期 → 重复请求穿透到 DB，被唯一键挡住。**Redis 只做过滤器，正确性永远由 DB 兜底**——顺序不能反（3.2 反例）。

RocketMQ 5.x PushConsumer 完整示例（按官方 5.x SDK API 编写，`MessageView` 接口已核验；示例未编译运行）：

```java
// RocketMQ 5.x：org.apache.rocketmq.client.apis.*
MessageListener listener = messageView -> {
    String bizKey = messageView.getKeys().stream().findFirst()
            .orElseThrow(() -> new IllegalStateException("消息缺少业务键"));
    // getDeliveryAttempt() 可观测投递次数，用于重试监控
    try {
        txTemplate.executeWithoutResult(s -> {
            dedupMapper.insert(consumerGroup + ":" + bizKey);  // 模式 A
            pointsService.grant(bizKey);
        });
        return ConsumeResult.SUCCESS;
    } catch (DuplicateKeyException e) {
        return ConsumeResult.SUCCESS;      // 重复消息：幂等成功，正常 ack
    } catch (Exception e) {
        return ConsumeResult.FAILURE;      // 事务回滚，触发服务端重试
    }
};
```

**纪律（官方消费者分类文档明确要求）**：PushConsumer 必须**同步消费、处理完再返回结果**；提前返回 SUCCESS 或把消息分发到自定义线程池异步处理，服务端无法感知失败，可靠性重试失效——「异步化提速」是消费端最常见的自毁操作。需要异步 / 批量时用 SimpleConsumer 自管 receive/ack。

### 8.4 消费失败重试与死信

**结论**：重试机制意味着「同一条消息会被多次投递」——**幂等是重试的前提**，没有幂等的重试就是重复事故放大器。

RocketMQ 5.x 重试策略（官方文档核验）：

| 消费者类型 | 重试间隔 | 最大重试次数 | 超限后 |
| --- | --- | --- | --- |
| PushConsumer（无序消息） | 阶梯递增：10s、30s、1m、2m、3m、4m、5m、6m、7m、8m、9m、10m、20m、30m、1h、2h；超过 16 次后每次 2h | 消费者分组元数据配置，默认 16 次 | 进死信队列（DLQ） |
| PushConsumer（顺序消息） | 固定间隔（默认 3000ms），本地重试保障顺序 | 同上 | 跳过 / 死信，避免阻塞后续 |
| SimpleConsumer | 重试间隔 = 不可见时间（invisibleDuration）− 实际处理时长；处理超时立即重投 | 消费者分组元数据配置 | 进死信队列 |

工程要点：

- **重试次数 × 重复投递**：一条消息最多被投递 17 次（1 次原始 + 16 次重试），每次都要过去重判定——去重键的保留窗口必须覆盖整个重试周期（RocketMQ 16 次阶梯重试间隔合计约 4 小时 45 分，加死信人工重放可能数天）。
- **死信不是终点**：DLQ 消息人工排查后重放，又是一轮重复投递，消费逻辑必须可重入。Kafka 原生无 DLQ、需自建的方案与防丢防重全清单见 [Kafka 总结 §8 工程可靠性](../kafka/summary.md)。
- **区分可重试与不可重试**：业务校验失败（参数非法）重试一万次也不会成功，应直接进死信 / 告警；只有瞬时故障（超时、连接断）才值得重试。

### 8.5 广播消费与集群消费的差异

**结论**：去重键的作用域必须与「谁应该消费这条消息」对齐——集群消费按**组**去重，广播消费按**实例**去重。

| 维度 | 集群消费（组内共享） | 广播消费 |
| --- | --- | --- |
| 语义 | 一条消息组内只需一个实例处理 | 每个实例都要处理全量消息 |
| RocketMQ 实现 | 默认模式；5.x PushConsumer/SimpleConsumer 为消息粒度负载均衡 | 4.x SDK `MessageModel.BROADCASTING`；5.x 领域模型推荐「消费组间广播」：每个分组只初始化一个消费者 |
| 失败重试 | 支持（8.4） | 4.x 广播模式**不提供失败重试**，失败仅记日志继续消费；位点由客户端本地保存 |
| 去重键作用域 | `group + bizKey`，全组共享去重表 | 必须**每实例独立**：本地存储，或键加 instanceId；否则实例 A 的标记会让实例 B 误判「已处理」而跳过 |
| Kafka 对应 | 同一 consumer group | 不同 consumer group 各自消费全量——去重键必须含 group，跨组不能互相去重 |

广播场景的典型事故：把集群消费的共享去重表直接搬给广播消费者，结果只有一个实例真正执行了本地缓存刷新 / 配置加载。**「合法的多份消费」与「非法的重复消费」要靠键的作用域区分**，这是去重键设计里最容易漏的一维。

---

## 9. 接口层幂等键设计（Idempotency-Key）

### 9.1 Stripe 风格四要素

**结论**：对 POST 这类语义上不幂等的写接口，工业界事实标准是客户端携带 `Idempotency-Key` 请求头，服务端按「键 + 指纹 + 结果缓存 + 并发处理」四要素实现（以下按 Stripe 官方文档核验，API v1 语义）：

| 要素 | Stripe 的做法 | 设计意图 |
| --- | --- | --- |
| 幂等键 | 客户端生成，≤255 字符，建议 UUIDv4 或足够熵的随机串；避免用敏感数据（邮箱等）做键 | 重试之间稳定，跨请求唯一 |
| 请求指纹 | 同键但参数不同 → 报错（"compares incoming parameters to those of the original request and errors if they're not the same"） | 防止键误用 / 碰撞被误吞成幂等成功 |
| 结果缓存 | 保存首次请求的**状态码 + 响应体**（端点开始执行后才保存，含 500），至少保留 24 小时；键过期清除后再用视为新请求 | 重试拿到与首次完全一致的响应（结果重放，强于状态幂等） |
| 并发处理 | 同键请求与正在执行中的请求冲突 → 不保存结果、返回冲突错误，客户端可稍后重试 | 避免两个并发请求都执行业务 |

两个细节：GET / DELETE 不需要幂等键（Stripe 原文："These requests are idempotent by definition"）；参数校验失败（端点尚未开始执行）不保存幂等结果，可以直接重试。另注意 Stripe API v2 语义有变（重试会续做未完成的工作而非重放首次结果），对外设计接口时要明确自己采用哪种语义并写进文档。

### 9.2 处理流程与结果缓存窗口

```mermaid
flowchart TD
    A["POST /payments<br/>Idempotency-Key: K"] --> B{"按 scope+K 查记录"}
    B -->|不存在| C["INSERT 记录 status=PROCESSING<br/>（唯一键 uk_scope_key）"]
    C -->|插入成功| D["执行业务"]
    D --> E["UPDATE status=DONE<br/>存响应码+响应体+指纹"]
    E --> F["返回首次结果"]
    C -->|唯一键冲突| B
    B -->|PROCESSING| G["返回 409 Conflict<br/>（或短暂等待后重查）"]
    B -->|DONE| H{"请求指纹一致？"}
    H -->|一致| I["重放缓存的响应"]
    H -->|不一致| J["返回 422：键复用但参数不同"]
```

**窗口设计**：结果缓存 TTL 必须 ≥ **最大重试窗口**——客户端 SDK 重试策略 + 网关重试 + 人工重放 + MQ 重投的最长跨度。Stripe 取 24 小时；窗口过期后同键再来按新请求处理，所以**过期策略要公开写进 API 文档**（IETF 草案同样要求资源方公布过期策略）。缓存窗口与去重表保留期是同一个问题的两个名字（第 10.1 节）。

**代价**：响应体可能很大（列表、聚合结果），全量缓存成本高——可以只缓存「创建类」接口的结果，或只存资源 ID 让重试方重新 GET；PROCESSING 记录要有超时清理（执行者崩溃后键会卡在 PROCESSING，需要 TTL 或定时任务释放，否则该键永久 409）。

### 9.3 幂等键生成责任：客户端 vs 服务端

**结论**：键必须由**发起重试的一方**生成并在重试间复用——通常是客户端。

- **服务端无法自行区分「重试」与「新请求」**：两个 body 完全相同的 POST 可能是同一笔业务的重试，也可能是用户合法地下了两单。只有客户端知道「这是同一次意图」，所以键由客户端生成（UUIDv4 即可，见 [分布式 ID 生成](distributed-id-generation.md)）。
- **客户端纪律**：重试逻辑必须复用同一个键；「每次重试重新生成 UUID」等于没有幂等键——这是接入方最常见的错误，SDK 要把键的生成放在重试循环**外面**。
- **服务端发 Token（第 4 节）是变体**：适合表单场景，服务端控制许可证的发放与消费；但它防不住「换新 token 的重复业务请求」（4.4），开放 API 场景仍以客户端键为主。
- 键要按**作用域**隔离：`scope = 租户/接口`，避免不同租户、不同接口的键互相碰撞；键值本身不要携带敏感信息。

### 9.4 实现骨架（Spring Boot 3.x）

```sql
CREATE TABLE idempotency_record (
  id             BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  scope          VARCHAR(64)  NOT NULL COMMENT '接口/租户维度',
  idem_key       VARCHAR(128) NOT NULL,
  fingerprint    CHAR(64)     NOT NULL COMMENT 'SHA-256(规范化请求参数)',
  status         VARCHAR(16)  NOT NULL COMMENT 'PROCESSING / DONE',
  response_code  INT          NULL,
  response_body  TEXT         NULL,
  created_at     DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
  expire_at      DATETIME     NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uk_scope_key (scope, idem_key),
  KEY idx_expire (expire_at)
) ENGINE=InnoDB;
```

```java
// HandlerInterceptor 或 AOP 环绕（简化骨架，示例未编译运行）
public Object aroundIdempotent(ProceedingJoinPoint pjp, String scope, String key, String fingerprint)
        throws Throwable {
    try {
        recordMapper.insertProcessing(scope, key, fingerprint);   // 唯一键抢占
    } catch (DuplicateKeyException e) {
        IdempotencyRecord r = recordMapper.find(scope, key);
        if (r.isProcessing()) throw new ConflictException("请求处理中，请稍后重试"); // 409
        if (!r.getFingerprint().equals(fingerprint)) throw new UnprocessableException("键复用但参数不同");
        return r.cachedResponse();                                // 重放首次结果
    }
    Object result;
    try {
        result = pjp.proceed();                                   // ① 执行业务
    } catch (Throwable bizError) {
        recordMapper.delete(scope, key);                          // 业务确定未成功：释放键，允许重试
        throw bizError;
    }
    try {
        recordMapper.markDone(scope, key, result);                // ② 存结果（与业务同事务更佳）
    } catch (Throwable markError) {
        // 业务已成功：绝不能删键，否则重试会再执行一遍已成功的业务。
        // 保留 PROCESSING 挡住重复执行，向客户端返回 5xx；
        // 残留键由 expire_at 过期清理，业务事实由对账兜底。
        throw markError;
    }
    return result;
}
```

三个实现要点：① **推荐把「业务写入 + 存结果」放进同一个本地事务**，崩溃后一起回滚，重试可完整重来（3.2 同理）——这是消除 ② 中窗口的根本手段。② 删键只发生在「业务执行抛出异常」这一种情况（确定未成功）；`markDone` 失败时业务**已经成功**，必须保留 PROCESSING 并返回 5xx，靠 `expire_at` 过期清理释放键，**绝不能删键**——删了键，客户端重试就会把已成功的业务再执行一遍，与全文「唯一键兜底、宁可误拒不可重放」的原则矛盾。反过来，删键动作本身失败无害：残留键让重试收到 409/ PROCESSING 拒绝，宁可误拒也不重复执行。③ 业务失败要释放键（或按 Stripe 语义缓存失败结果——两种语义选一种并写进文档，别混用）；`expire_at` 索引 + 定时清理 / 归档，防止表无限膨胀。

### 9.5 标准化状态

`Idempotency-Key` 目前是 **IETF Internet-Draft**（draft-ietf-httpapi-idempotency-key-header，截至本文撰写最新为 -09，2026-11），**尚未成为 RFC**，引用时只能作为「进行中的工作草案」（work in progress）。草案要点与 Stripe 实践一致：键必须唯一、不得以不同 payload 复用；建议 UUID（RFC 9562）；定义了指纹（fingerprint）与过期策略的概念。工程上按 Stripe 事实标准实现即可，不必等标准落地。

---

## 10. 踩坑与排查清单

### 10.1 踩坑清单

| # | 坑 | 机理 | 对策 |
| --- | --- | --- | --- |
| 1 | 去重窗口过期后旧请求重放 | Redis TTL 几小时，但 MQ 重置位点 / 死信重放 / 客户端延迟重试可达数天 | 去重表保留期 ≥ 最大重放窗口（RocketMQ 消息默认保留 3 天，重置位点可回溯到保留期内任意时刻）；Redis 只做快速路径 |
| 2 | Redis 去重与 DB 不一致 | SETNX 成功 + DB 失败 → 键残留误拒；DB 成功 + Redis 失败 → 重复穿透 | DB 唯一键做事实源；残留键靠 TTL 自愈或失败主动删；穿透由 DB 兜住 |
| 3 | Token 过期 / 换新 token 绕过 | token 只管「同一 token」，超时后重新申请 token 再提交全部通过 | 业务唯一键兜底（4.4）；token 定位为体验层 |
| 4 | 把 msgId / offset 当幂等键 | 重投 / 重放后变化，去重失效 | 业务键（8.2） |
| 5 | 分片后唯一键失效 | 唯一索引只在单分片内生效 | 唯一键含分片键或按去重键路由（3.4） |
| 6 | 捕获冲突后无脑返回成功 | 不同业务撞键被误吞 | 校验已存在记录与请求参数一致（3.1、9.1 指纹） |
| 7 | 「加了锁就幂等」 | 锁释放后重试畅通无阻 | 锁内去重 + 唯一键底线（第 7 节） |
| 8 | 状态机推进前的副作用重复 | CAS 之前发的短信 / 调的支付无法去重 | 先 CAS 后副作用，副作用自身幂等（5.4） |
| 9 | 去重表无限膨胀 | 只插不删 | 按窗口归档；清理任务本身也要幂等 |
| 10 | INSERT IGNORE 吞脏数据 | 截断等错误一并降级为 warning | 用普通 INSERT + 捕获冲突（3.3） |
| 11 | 幂等返回「成功」但丢了首次结果 | 客户端拿不到订单号 / 流水号，无法对账 | 结果缓存重放（10.3） |
| 12 | 重试风暴 | 无退避、无预算的重试把故障放大成雪崩 | 指数退避 + 抖动 + 重试预算（10.2） |

### 10.2 重试风暴治理

**结论**：重试是幂等的「消费方」，也是故障的「放大器」。下游已经过载时，整齐划一的重试会把剩余容量吃光。三件套：

1. **指数退避 + 抖动**：`delay = min(base × 2^n, cap) + random(0, jitter)`。退避拉开时间，抖动打散同步性——没有抖动的退避会让所有客户端在同一时刻再次冲锋（惊群）。
2. **重试预算（retry budget）**：重试请求量不超过总请求量的固定比例（常见 10%）。预算耗尽就停止重试直接失败——「重试是特权不是权利」。gRPC 的 retry throttling、Envoy 的 retry budget 都是这个思路。
3. **只重试可重试错误**：超时、连接失败、5xx 可重试；4xx 业务拒绝（余额不足、参数非法）重试无意义。RFC 9110 的约束别忘了：非幂等请求不应自动重试——**先有幂等，再谈重试**。

```java
// 退避 + 抖动骨架（示例未编译运行）
long delay = Math.min(baseMs * (1L << attempt), capMs)
           + ThreadLocalRandom.current().nextLong(jitterMs);
```

重试与超时、熔断的协同配置见 [RPC 与服务治理](rpc-and-service-governance.md)、[限流与熔断](rate-limiting-and-circuit-breaking.md)：熔断打开时重试应直接短路，而不是继续给下游施压。

### 10.3 幂等返回首次结果 vs 返回成功

| 语义 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| 返回成功（状态幂等） | 重复请求确认「已处理」后返回通用成功 / 当前状态 | 实现简单，无需存响应体 | 客户端拿不到首次的订单号、支付流水号等关键数据，对账困难 |
| 重放首次结果（结果缓存） | 缓存首次响应码 + 响应体，重复请求原样返回（第 9 节） | 客户端体验与首次完全一致，可对账 | 存储成本、窗口管理、PROCESSING 并发处理 |

**选型**：创建类、有下游凭证的接口（下单、支付）优先结果缓存；纯状态推进、客户端只关心终态的接口（确认收货）返回当前状态即可。注意 Stripe v1 连 500 都缓存——同键重试拿到同样的 500，想真正重做要换新键；你的接口采用哪种失败语义，必须写进文档让接入方知道。

### 10.4 排查 SOP：以「重复扣款」为例

1. **定位重复实体**：拿到两笔扣款的流水号、时间戳、请求 ID，确认是「同一业务执行两次」还是「两笔独立业务」。
2. **串链路**：用 traceId 把两次请求的完整调用链拉出来（见 [分布式链路追踪](distributed-tracing.md)），判断来源——客户端重试？网关重试？MQ 重投？两个独立入口？
3. **查去重设施**：去重表 / 唯一索引里有没有对应键？键的设计是否覆盖该场景（作用域、分片、msgId 误用）？Redis 键是否过期 / 丢失？
4. **查重试配置**：SDK / 网关 / MQ 的超时与重试次数，超时是否短于下游 P99（「超时过短 → 下游其实成功了 → 重试」是最高频根因）。
5. **查一致性窗口**：Redis 与 DB 之间、去重标记与业务事务之间是否存在 3.2 / 8.3 的崩溃窗口。
6. **止血与根治**：先冲正 / 退款止血，再补唯一键或修正键作用域，最后加对账（每日核对流水与业务单）——**对账是幂等防线的最后一层，承认前面所有层都可能漏**。

---

## 11. 高频追问集

**Q1：幂等和加锁什么区别？**
期望答案：锁解决「同一时刻只有一个执行者」（并发互斥），幂等解决「同一件事执行多次效果如一次」（重复无害）。锁释放后的超时重试照样重复执行，所以「加锁 = 幂等」不成立；正确组合是锁内做去重检查、存储层唯一键 / CAS 做最终原子判定。锁是优化，唯一键是底线。

**Q2：Token 先删还是后删？**
期望答案：先删后执行——token 已删但业务失败时重试被拒，正确性无损但用户被卡，需重新申请 token；先执行后删 + 业务唯一键兜底——崩溃后重试被唯一键挡住，体验与正确性都顺，但正确性责任转移到了唯一键。更关键的边界：token 只防同一 token 的重复提交，防不住换新 token 的重复业务请求，资金链路必须有业务键。DB 版 token 与业务同事务则没有这个窗口。

**Q3：去重表为什么必须和业务同事务？**
期望答案：不同事务就有崩溃窗口——标记成功 + 业务失败 → 重试被永久拒绝；业务成功 + 标记失败 → 重复执行。同事务提交保证「要么都在、要么都不在」，重试语义才完整。Redis 与 MySQL 无事务，所以 Redis 只能当快速路径过滤器，DB 唯一键才是事实源；跨库场景用业务表自带唯一键或事务消息 / outbox。

**Q4：msgId 能当幂等键吗？**
期望答案：不能。RocketMQ 官方明确同一业务消息可能因重投产生不同 msgId；Kafka offset 在重放 / 跨集群后会变。去重键必须用重试间稳定的业务键（订单号 + 事件类型），并带消费组作用域。msgId 适合做日志追踪与消息查询，不适合做去重判定。

**Q5：PUT 一定幂等吗？**
期望答案：语义上幂等（RFC 9110：整体创建或替换），但幂等是契约不是实现保证——把 PUT 实现成增量累加（balance += delta）就既不幂等也违反 PUT 语义。另外幂等指状态效果，不指响应相同：DELETE 首次 200 再次 404 依然幂等；服务端记日志、留修订历史也不破坏幂等。

**Q6：为什么唯一索引能防并发重复，先 SELECT 再 INSERT 不能？**
期望答案：SELECT 与 INSERT 是两个操作，并发事务的检查会双双通过；唯一索引把「是否存在」的判定合并进索引维护的原子操作，并发插入同键只有一个成功，另一个收 1062。推论：一切「先查后写」的去重（Redis SETNX 前的 GET、锁内的 exists 检查）都必须有原子兜底，检查本身不构成保证。

**Q7：去重窗口 / TTL 怎么定？**
期望答案：窗口 ≥ 最大重放跨度 = 客户端重试策略 + 网关重试 + MQ 重试全程（RocketMQ 默认 16 次阶梯间隔合计约 4 小时 45 分）+ 消息保留期内的位点回溯（默认 3 天）+ 死信人工重放。Redis TTL 只做快速路径可以短，DB 去重表保留期要长并按窗口归档；窗口过期后同键按新请求处理，策略要写进 API 文档（Stripe 24h 同理）。

**Q8：广播消费怎么做幂等？**
期望答案：去重键作用域按实例隔离——本地去重存储或键加 instanceId；共享去重表会让一个实例的标记误杀其他实例的合法消费。RocketMQ 4.x 广播模式无失败重试、位点本地存；5.x 推荐「每组一个消费者」的组间广播建模。Kafka 不同 consumer group 各自全量消费，去重键必须含 group。

**Q9：Redis SETNX 去重可靠吗？**
期望答案：作为唯一手段不可靠：SETNX 与业务无事务（成功标记 + 失败业务 → 误拒；反之 → 重复）；TTL 过期后旧请求重放穿透；主从异步复制故障转移可能丢键。正确定位是快速路径过滤器，最终判定落 DB 唯一键；残留键靠 TTL 自愈或失败主动删除。

**Q10：支付、短信这类外部副作用怎么保证幂等？**
期望答案：事务回滚不了外部副作用，只能在源头去重：调用外部系统时携带稳定幂等键（支付渠道的 out_trade_no、短信平台的业务去重 ID），让**对方**也做幂等；本地先落「副作用任务表」（与业务同事务），执行成功后标记，失败可补偿重做；状态推进与副作用解耦（先 CAS 后副作用 / outbox），最后用对账兜底。Kafka 事务同样覆盖不了外部副作用（见 [Kafka 总结 §7](../kafka/summary.md)）。

---

## 12. 参考资料

**规范与官方文档（本文事实核验来源）**：

- RFC 9110 · HTTP Semantics §9.2.2 Idempotent Methods、§9.3 Method Definitions：<https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2>（幂等定义、PUT/DELETE/安全方法、自动重试约束均引自原文）
- RFC 5789 · PATCH Method：<https://www.rfc-editor.org/rfc/rfc5789>（PATCH 既不安全也不幂等）
- Redis · Introduction to Eval scripts：<https://redis.io/docs/latest/develop/programmability/eval-intro/>（脚本原子执行、阻塞语义、effects replication 5.0 默认 / 7.0 移除 verbatim、SCRIPT KILL 仅限未写脚本）
- Redis · EVAL：<https://redis.io/docs/latest/commands/eval/>（KEYS 显式传入、Cluster 多 key 约束）；GETDEL：<https://redis.io/docs/latest/commands/getdel/>（6.2.0 起）；SET：<https://redis.io/docs/latest/commands/set/>（NX/EX 原子选项）
- RocketMQ 5.x · 消费重试：<https://rocketmq.apache.org/zh/docs/featureBehavior/10consumerretrypolicy/>（PushConsumer 阶梯间隔、SimpleConsumer 不可见时间、死信）
- RocketMQ 5.x · 基本最佳实践：<https://rocketmq.apache.org/zh/docs/bestPractice/01bestpractice/>（消费幂等、msgId 重投变化、keys 用业务唯一标识）
- RocketMQ 5.x · 消费者分类：<https://rocketmq.apache.org/zh/docs/featureBehavior/06consumertype/>（同步消费纪律）；消费者负载均衡：<https://rocketmq.apache.org/zh/docs/featureBehavior/08consumerloadbalance/>（组间广播 / 组内共享、消息粒度负载均衡）；参数约束：<https://rocketmq.apache.org/zh/docs/introduction/03limits/>（消费重试默认 16 次、顺序投递重试间隔 3000ms）
- RocketMQ 4.x · Push 消费：<https://rocketmq.apache.org/zh/docs/4.x/consumer/02push/>（BROADCASTING 无重试、%RETRY% 主题）
- Kafka · Design（Message Delivery Semantics）：<https://kafka.apache.org/43/design/design/>（默认 at-least-once、消费端崩溃重复、外部系统 exactly-once 需协作）
- MySQL 8.0 · INSERT ... ON DUPLICATE KEY UPDATE：<https://dev.mysql.com/doc/refman/8.0/en/insert-on-duplicate.html>（affected rows 1/2/0、多唯一索引警告、自增推进；页面直接访问受限，affected rows 与多唯一索引结论经官方文档检索快照与 C API 文档 <https://dev.mysql.com/doc/c-api/8.0/en/mysql-affected-rows.html> 交叉核验）
- Stripe · Idempotent requests：<https://docs.stripe.com/api/idempotent_requests>（键长 255、UUIDv4、24h 结果缓存、指纹校验、并发冲突、v1/v2 语义差异）
- IETF · The Idempotency-Key HTTP Header Field（draft-ietf-httpapi-idempotency-key-header-09，2026-11，仍为 Internet-Draft）：<https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/>

**源码锚点（Spring Framework 6.1.x / mybatis-spring，已对照源码核验）**：

- `JdbcAccessor#getExceptionTranslator`：6.0 起默认 `SQLExceptionSubclassTranslator`（用户自定义 sql-error-codes.xml 时走 `SQLErrorCodeSQLExceptionTranslator`）
- `SQLExceptionSubclassTranslator#doTranslate`：`SQLIntegrityConstraintViolationException` → 条件翻译 `DuplicateKeyException` / `DataIntegrityViolationException`
- `SQLStateSQLExceptionTranslator#indicatesDuplicateKey`：SQLSTATE 23505，或 23000 + 错误码 ∈ {1, 301, 1062, 2601, 2627}
- `SQLErrorCodeSQLExceptionTranslator` + `sql-error-codes.xml`：MySQL `duplicateKeyCodes=1062`、`deadlockLoserCodes=1213`
- `MyBatisExceptionTranslator`（mybatis-spring）：默认 `SQLErrorCodeSQLExceptionTranslator`
- RocketMQ 5.x Java 客户端：`MessageView#getKeys` / `#getMessageId` / `#getDeliveryAttempt`、`MessageListener` / `ConsumeResult`（apache/rocketmq-clients）

**兄弟专题**：[分布式锁](distributed-locks.md)、[分布式事务](distributed-transactions.md)、[分布式 ID 生成](distributed-id-generation.md)、[一致性哈希与分片](consistent-hashing-and-sharding.md)、[RPC 与服务治理](rpc-and-service-governance.md)、[限流与熔断](rate-limiting-and-circuit-breaking.md)、[CAP 与一致性模型](cap-and-consistency-models.md)、[分布式链路追踪](distributed-tracing.md)；跨主题：[Kafka 总结 §7/§8](../kafka/summary.md)、[Redis 总结 §7/§8](../redis/summary.md)。

> 未验证项说明：文中 Java/SQL/Lua 示例未编译运行；3.3 的 RR 死锁条目为工程经验（官方页面访问受限，未逐字核验）；RocketMQ 5.x 示例按官方 SDK 文档风格编写，`MessageView` 接口已核验、Builder 装配细节以官方示例为准。

---

## 附：一页速记

**概念层**
1. 超时 = 结果未知 ≠ 失败；重试是可用性必需品，幂等是重试的许可证。
2. 幂等是操作性质（状态 + 副作用效果如一次），去重是识别手段，锁是并发互斥——三者正交。
3. 幂等 ≠ 响应相同（DELETE 200→404 仍幂等）；结果重放是更强的要求，靠结果缓存。

**分类层**
4. 绝对值幂等（SET / DELETE by id / UPDATE 赋值），增量非幂等（INCR / balance-100 / 裸 INSERT）。
5. RFC 9110：GET/HEAD/PUT/DELETE/OPTIONS/TRACE 幂等，POST 不幂等，PATCH（RFC 5789）不保证；幂等是语义契约，增量语义的 PUT 违约又不幂等。

**手段层**
6. 唯一索引 = 数据库送的原子去重器；捕获 DuplicateKeyException 转幂等成功，但要校验「同一笔业务」（MySQL 1062，Spring 6 两条翻译路径都命中）。
7. 去重表与业务**同库同事务**；Redis 只做快速路径，DB 唯一键是事实源；先标记后业务必有崩溃窗口。
8. upsert affected rows：1 插入 / 2 更新 / 0 no-op（CLIENT_FOUND_ROWS 变 1）；多唯一索引慎用、IGNORE 吞脏数据、REPLACE 是删插。
9. 分片下唯一键须含分片键或按去重键路由，否则全局唯一静默失效。
10. Token = 一次性许可证，GETDEL / Lua / DELETE 行数原子消费；只防同一 token，防不住换新 token；先执行后删 + 唯一键兜底更顺。
11. 状态机 = 业务语义 CAS：`WHERE status=期望`，rows=0 回查区分重复 / 非法；先 CAS 后副作用，副作用自身要幂等。
12. 版本号防丢失更新不防重复请求；状态回环有 ABA，去重键不随状态回退。
13. 锁只防并发不防重复；锁内去重 + 唯一键底线；锁失效（过期 / 切换 / GC）时唯一键兜底。

**MQ 与接口层**
14. 消费键 = group + 业务键 + 事件类型；msgId 重投会变、offset 重放会变，都不能当幂等键。
15. 消费与去重同事务 / 业务流水自带唯一键 / Redis 过滤 + DB 兜底；PushConsumer 同步消费处理完再返回。
16. RocketMQ 5.x：无序阶梯重试 10s→2h 默认 16 次进 DLQ，顺序固定 3s，SimpleConsumer 靠不可见时间；重试与死信重放都要求可重入。
17. 广播按实例去重，集群按组去重；合法多份消费与非法重复靠键作用域区分。
18. Idempotency-Key 四要素：键 + 指纹 + 结果缓存（Stripe 24h）+ 并发 409；客户端生成、重试间复用；IETF 仍是草案。

**工程层**
19. 窗口 ≥ 最大重放跨度；重试三件套：指数退避 + 抖动 + 重试预算；非幂等不自动重试。
20. 创建类接口重放首次结果，纯状态推进返回当前状态；对账是最后一层防线。

**一句话**
> 幂等的全部实现，归结为同一条主线：**把「这件事做过没有」的判定，放进一个原子操作里**——唯一索引、GETDEL、条件更新、Lua，都是这条主线的不同载体；锁、Token、前端防重都只是它的外围。