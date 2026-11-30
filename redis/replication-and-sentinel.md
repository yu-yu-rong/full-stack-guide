# 主从复制与哨兵：PSYNC、repl_backlog、故障转移与脑裂

> 一句话概括：主从复制用「replid + offset + 复制积压缓冲区」把一次断线重连从"全量重传"降级成"补差量"，但它天生异步——写命令返回客户端的瞬间，数据可能还哪儿都没到；哨兵用「多数派 + 配置纪元」在主节点死亡时自动换主，代价是分区期间旧主可能还在写，恢复后这部分写入会被清空。这篇文档把两套机制的时序、判定源码、参数与脑裂残局一次讲透。

预计阅读时间：大约 70 分钟

所属主题：[Redis 常见面试题总结](summary.md)

本文以 Redis 7.4 为基线：参数默认值取自 7.4 分支的 `redis.conf` / `sentinel.conf`；源码锚点标注为 文件名#函数名（如 replication.c#syncCommand、sentinel.c#sentinelGetLeader）；涉及版本差异处均显式标注版本号。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Redis | 第 1 章、2.1~2.2、4.1、7.1~7.3 | 复制怎么建立、为什么说它是异步的、哨兵是什么 |
| 中级 / 日常开发运维 | 全文，重点第 2、5、6、8 章 | backlog 怎么调、全量还是增量、min-replicas、故障转移时序 |
| 高级 / 准备面试 | 2.3、3、4.2~4.3、第 9 章、高频追问集 | PSYNC 判定源码、PSYNC2 演进、脑裂时序与残留风险 |
| 资深 / 做技术选型 | 6.3、8.5、第 10 章、附：一页速记 | 拓扑与参数经验值、客户端接入、哨兵与 Cluster 的取舍 |

目录：

1. 复制建立全流程：从 REPLICAOF 到命令传播
2. replication buffer 与 repl_backlog：两个最容易混淆的缓冲区
3. PSYNC：全量还是增量的判定
4. 异步复制的本质与 WAIT
5. 心跳与半同步缓解：REPLCONF ACK 与 min-replicas
6. 从节点行为：只读、旧数据、级联与 priority
7. Sentinel 架构：三个定时任务与 SDOWN → ODOWN
8. Sentinel Leader 选举与故障转移
9. 脑裂专题：丢了哪些写、为什么、怎么补救
10. 运维与排障：同步风暴、不一致排查与调参
11. 高频追问集
12. 参考资料
13. 附：一页速记

---

## 1. 复制建立全流程：从 REPLICAOF 到命令传播

### 1.1 先记住两个身份标识：replid 与 offset

**结论**：`(replid, offset)` 这对二元组唯一标识了主节点数据集的一个"版本"，整个 PSYNC 机制都围绕它运转。

**机制**（官方文档口径）：

- 每个主节点持有一个**复制 ID（replication ID）**：一个大伪随机字符串，标记一段"数据集历史"；
- 主节点同时维护一个**复制偏移量（offset）**，每向复制流产出 1 字节就 +1——**即使没有任何从节点连接，offset 也在增长**（主节点在自己的命令传播流里记账）；
- 因此任意时刻，`(replid, offset)` 都能精确对应主节点数据集的一个状态。

主节点实际维护两个 replid：当前历史的 `master_replid` 和上一个历史的 `master_replid2`（后者是 PSYNC2 的关键，见 3.3）。`INFO replication` 里对应字段为 `master_replid`、`master_replid2`、`second_repl_offset`（replid2 有效的最大偏移）。

### 1.2 建立流程时序图

**结论**：建立复制 = TCP 握手（PING/AUTH/REPLCONF）→ PSYNC 请求 → 主节点判定全量或增量 →（全量）BGSAVE + 传 RDB + 补缓冲命令 → 进入命令传播稳态。

```mermaid
sequenceDiagram
    participant R as 从节点
    participant M as 主节点
    participant C as 客户端

    R->>M: ① REPLICAOF host port（或启动时加载 replicaof 配置）
    Note over R,M: TCP 握手：PING → AUTH（如配置 masterauth）→ REPLCONF listening-port → REPLCONF capa eof capa psync2
    R->>M: ② PSYNC ? -1（首次：replid 未知、offset 未知）
    Note over M: 判定为全量 → fork 子进程 BGSAVE（磁盘 / 无盘）
    M->>R: ③ +FULLRESYNC <replid> <offset>（延迟到 BGSAVE 启动时才回复）
    Note over M,C: BGSAVE 期间客户端写命令照常执行，缓冲进该从节点的 replication buffer
    M->>R: ④ RDB 全量数据（diskless 时由子进程直接写 socket）
    R->>R: ⑤ 清空旧数据集 → 加载 RDB
    M->>R: ⑥ 发送缓冲期间积压的命令流（RESP 格式）
    R->>M: ⑦ REPLCONF ACK <offset>（此后每秒一次，见第 5 章）
    Note over M,R: 进入稳态：主节点每执行一条写命令，异步传播给所有在线从节点
```

### 1.3 握手细节：REPLCONF 在谈什么

**机制**（replication.c#syncWithMaster，从节点视角）：

| 步骤 | 命令 | 作用 |
| --- | --- | --- |
| 1 | `PING` | 确认主节点可响应（期望 `+PONG`） |
| 2 | `AUTH <password>` / `AUTH <user> <password>` | 对应主节点 `requirepass` + `masterauth` / ACL 6.0+ 的 `masteruser` |
| 3 | `REPLCONF listening-port <port>` | 告知从节点监听端口，主节点用它填充 `INFO replication` 的从节点列表、供哨兵读取 |
| 4 | `REPLCONF capa eof capa psync2` | 声明能力：`eof` 支持无盘传输中以 EOF 标记 RDB 结束；`psync2` 支持 `+CONTINUE <replid>` 的新版增量响应 |
| 5 | `PSYNC <replid> <offset>` | 首次连接发 `PSYNC ? -1`，重连时带上自己记住的 replid/offset |

**边界**：`REPLICAOF` 是 5.0 对旧命令 `SLAVEOF` 的改名（旧名保留为别名）；主从复制默认不加密不压缩，跨公网应走 TLS（`tls-replication yes`）或 SSH 隧道。

### 1.4 全量同步：RDB 怎么来、怎么传

**结论**：全量同步的 RDB 与持久化共用同一套 fork + BGSAVE 机制，但它是**复制专用的一次性产物**——即使主节点关了持久化，收到同步请求时也会临时生成 RDB，并在完成后清理。

**机制**（replication.c#startBgsaveForReplication、replication.c#replicationSetupSlaveForFullResync）：

1. 主节点收到无法增量的 PSYNC 后，**不能立即回复**。源码注释写得很直白：回复必须携带"生成这份 RDB 时"的 offset，所以 `+FULLRESYNC` 被延迟到 BGSAVE 启动那一刻才发出；
2. 两种产出方式（`repl-diskless-sync`）：

| 方式 | 过程 | 适用 | 版本 |
| --- | --- | --- | --- |
| 磁盘（disk-backed） | fork 子进程把 RDB 写到磁盘 → 主进程再把文件分块发给从节点 | 磁盘快、网络一般 | 全版本 |
| 无盘（diskless） | fork 子进程**直接把 RDB 写进从节点的 socket**，不落盘（rdb.c#rdbSaveToSlavesSockets） | 磁盘慢、网络带宽大 | 2.8.18 引入；**默认值从 7.0 起翻转为 `yes`**（此前一直是 `no`） |

3. **并发同步合并**：多个从节点同时请求全量时，主节点只做**一次** BGSAVE 服务它们全部——这是缓解同步风暴的天然机制（见 10.1）；
4. BGSAVE 期间到达的新写命令进入该从节点的 replication buffer（从节点状态 `SLAVE_STATE_WAIT_BGSAVE_END`），保证 RDB 快照点之后的数据不丢；同时 `server.slaveseldb = -1`，强制命令流开头重新发送 `SELECT`；
5. RDB 生成时会顺手把主节点当前的 `replid/offset` 写进 RDB 头部（`rdbPopulateSaveInfo` 填充 repl-stream-db），从节点加载完成后据此"认领"这段复制历史——这是 3.3 节 PSYNC2 重启增量的物质基础。

**版本核验**：无盘复制于 **2.8.18** 引入（官方 replication 页原文）；`repl-diskless-sync` 默认值 **6.2 为 `no`、7.0 起为 `yes`**（对照 6.2/7.0 分支 redis.conf 逐行核验；7.0 发行说明条目："Config: repl-diskless-sync is now set to yes by default (#10092)"）。另有两个配套参数：`repl-diskless-sync-delay 5`（第一个从节点到达后再等 5 秒，凑更多从节点共享同一份 RDB）与 `repl-diskless-sync-max-replicas 0`（0 = 不限）。

**边界/代价**：全量同步 = fork（页表复制 + COW 内存放大）+ 一次全数据集传输。大实例（>10GB）的 fork 毛刺和传输带宽都是真实代价，这也是"单实例别超过 10~16GB"这一经验值的主要出处之一。RDB 本身的细节见 [持久化详解](persistence-rdb-and-aof.md)。

**实践/追问**：

```bash
# 主节点上观察同步状态
redis-cli INFO replication
# role:master / slave0:ip=...,port=...,state=online,offset=N,lag=0
# stats 里三个关键计数：
redis-cli INFO stats | grep sync_
# sync_full:总全量次数  sync_partial_ok:增量成功  sync_partial_err:增量失败转全量
```

**追问：从节点加载 RDB 期间，主节点写入会丢吗？** 不会。新写命令持续缓冲在 replication buffer 里，从节点加载完 RDB 后先收缓冲命令再进入稳态。但**从节点侧**这段时间对外是"旧数据"或"空数据"（取决于 `replica-serve-stale-data`，见 6.2），且加载期间会短暂阻塞该实例的新连接。

### 1.5 命令传播：稳态长什么样

**结论**：稳态下主节点把每条**影响数据集的命令**（客户端写、key 过期、淘汰、`FLUSHALL`……）按 RESP 协议原文广播，从节点收到的是与客户端协议完全相同的命令流。

**机制**：主节点执行完写命令后调用 replication.c#replicationFeedSlaves → 把命令序列化进共享复制缓冲（7.0 起的实现，见 2.3）→ backlog 记账 `master_repl_offset` → 各在线从节点异步从 socket 消费。从节点的写命令**不再二次传播给自己的从节点时会被拦截**：源码里若本机是 replica（`server.masterhost != NULL`）则直接 return，转而原样转发自己从主节点收到的字节流——保证级联复制下全链路复制流逐字节一致（见 6.3）。

---

## 2. replication buffer 与 repl_backlog：两个最容易混淆的缓冲区

### 2.1 结论先行

**replication buffer 是"每从节点一份的输出缓冲"，backlog 是"全局一份的环形历史窗口"**。前者撑爆会断开单个从节点连接；后者写满只是淘汰最旧历史，但一旦某从节点的 offset 跌出窗口，它重连时就只能全量同步。两者的容量语义完全不同，面试深挖几乎必考。

### 2.2 对比表

| 维度 | replication buffer（复制缓冲区） | repl_backlog（复制积压缓冲区） |
| --- | --- | --- |
| 归属 | 每个从节点一份（挂在 replica client 上） | 主节点全局一份 |
| 装什么 | 该从节点尚未发送/确认的写命令流 | 最近一段复制流的历史字节 |
| 何时存在 | 从节点连接期间 | 默认**至少有一个从节点连接时才分配** |
| 容量控制 | `client-output-buffer-limit replica 256mb 64mb 60`（hard 256MB / soft 64MB 持续 60s） | `repl-backlog-size 1mb`（默认）；`repl-backlog-ttl 3600`（无从节点 1 小时后释放，0 = 永不释放） |
| 满了的行为 | 触达 hard/soft 上限 → **断开该从节点** | 覆盖最旧历史；offset 落在窗口外 → **全量同步** |
| 谁会读它 | 只有它对应的从节点 | 任意断线重连的从节点（补差量） |
| 7.0 实现变化 | 与 backlog **共用同一份共享复制缓冲区块**（引用计数，见 2.3） | 由固定环形缓冲改为共享块链表 + rax 偏移索引 + 增量裁剪 |

观察手段：

```bash
redis-cli INFO replication | grep repl
# master_replid / master_replid2 / second_repl_offset：身份标识（在 replication 段，不在 clients 段）
# repl_backlog_active / repl_backlog_size
# repl_backlog_first_byte_offset：窗口内第一个字节的 offset
# repl_backlog_histlen：当前窗口实际长度
```

### 2.3 backlog "满"之后到底发生什么

**结论**：backlog 满不会报错、不会阻塞，只是**最旧的历史被淘汰**；判定一条从节点的 offset 还能不能增量恢复，只看它是否落在 `[repl_backlog_first_byte_offset, first_byte_offset + histlen]` 这个窗口内。

**机制**：≤6.2 的实现是经典**固定大小环形缓冲**（`repl-backlog-size` 一块连续内存，写满绕回头部覆盖）。7.0 重构后（发行说明条目："Replication backlog and replicas use one global shared replication buffer (#9166)"）：

- 所有复制数据写入一条**全局共享块链表** `server.repl_buffer_blocks`，backlog 和每个在线从节点的"复制缓冲"都只是对其中某些块的**引用（引用计数）**，不再各自拷贝一份（replication.c#feedReplicationBuffer 注释原文："replication backlog and all replica clients use replication buffers collectively"）；
- backlog 语义上仍是"以 `repl_backlog_size` 为目标长度的滑动窗口"：超长时由 replication.c#incrementalTrimReplicationBacklog **增量释放头部块**（一次全量释放大量块会卡主线程，所以分批）；
- 判定增量恢复的源码（replication.c#masterTryPartialResynchronization）：

```c
    /* We still have the data our slave is asking for? */
    if (!server.repl_backlog ||
        psync_offset < server.repl_backlog->offset ||
        psync_offset > (server.repl_backlog->offset + server.repl_backlog->histlen))
    {
        serverLog(LL_NOTICE,
            "Unable to partial resync with replica %s for lack of backlog ...");
        goto need_full_resync;
    }
```

**边界/代价**：一个容易被忽略的细节——如果有慢速从节点还引用着较旧的块，引用计数会让这些块**暂时无法释放，实际 backlog 可能超过 `repl-backlog-size`**（源码注释明确承认这一行为，目的是尽量让慢从节点仍可增量恢复）。所以 `repl-backlog-size` 是"目标值"而非硬上限；反过来，一个消费极慢的从节点会通过这条链路抬高主节点内存占用。另外，`client-output-buffer-limit` 的 replica 上限配置若小于 `repl-backlog-size`，会被**忽略并取 backlog 尺寸**（redis.conf 原文：否则会出现"增量同步刚成功又被踢断"的死循环）。

### 2.4 repl-backlog-size 怎么算

**结论**：`repl-backlog-size ≈ 平均写入速率 × 允许断线秒数 × 安全系数`。默认 1MB 只够低写入场景。

**机制与实例**：

| 平均写入速率 | 允许断线 | 安全系数 | 建议值 |
| --- | --- | --- | --- |
| 1 MB/s | 30 s | ×2 | 64MB |
| 5 MB/s | 60 s | ×2 | 600MB |
| 20 MB/s | 30 s | ×2 | ≈1.2GB（需评估主节点内存） |

反过来看默认值有多脆：10MB/s 的写入速率下，1MB backlog 只能覆盖 **0.1 秒**断线——网络抖一下、主节点发布一次全量同步慢一点，重连就从增量退化成全量。

**实践**：

```bash
CONFIG SET repl-backlog-size 256mb   # 运行时可调；调大不重建，影响可控
```

- 允许断线秒数取"你预期的故障恢复/网络抖动时长"，例如跨机房取 60s，同城机房取 30s；
- backlog 只在有从节点连接时分配，`repl-backlog-ttl`（默认 3600）控制最后一个从节点断开多久后释放；**从节点自己永不释放 backlog**（redis.conf 原文：它随时可能被提升为主节点，要保留供其他从节点增量同步的历史）；
- 主节点内存预算要把 backlog 与 replication buffer 峰值算进去，别只看数据集大小。

**追问：backlog 调得越大越好吗？** 不是。它是纯内存成本，且写入速率恒定时窗口时长 = size / 速率，超过"能接受的全量同步成本平衡点"就是浪费。判断依据是 `INFO stats` 的 `sync_partial_err`：持续增长说明窗口不够。

---

## 3. PSYNC：全量还是增量的判定

### 3.1 判定流程

**结论**：增量恢复必须同时满足"历史对得上（replid）"和"差量还留着（offset 在窗口内）"两个条件，缺一即全量。

```mermaid
flowchart TD
    A["从节点发送 PSYNC replid offset"] --> B{"replid == 主节点当前 master_replid？"}
    B -->|是| D{"offset 落在 backlog 窗口内？"}
    B -->|否| C{"replid == master_replid2<br/>且 offset <= second_replid_offset？"}
    C -->|是| D
    C -->|否| F["+FULLRESYNC：全量同步"]
    D -->|是| E["+CONTINUE：增量同步，补差量"]
    D -->|否| F
```

对应源码（replication.c#masterTryPartialResynchronization，replid 匹配分支）：

```c
    if (strcasecmp(master_replid, server.replid) &&
        (strcasecmp(master_replid, server.replid2) ||
         psync_offset > server.second_replid_offset))
    {
        /* Replid "?" is used by slaves that want to force a full resync. */
        if (master_replid[0] != '?') { ... } else {
            serverLog(LL_NOTICE,"Full resync requested by replica %s", ...);
        }
        goto need_full_resync;
    }
```

增量成功时的响应（PSYNC2 能力协商后带新 replid）：

```c
    if (c->slave_capa & SLAVE_CAPA_PSYNC2) {
        buflen = snprintf(buf,sizeof(buf),"+CONTINUE %s\r\n", server.replid);
    } else {
        buflen = snprintf(buf,sizeof(buf),"+CONTINUE\r\n");
    }
```

首次连接的 `PSYNC ? -1` 中，`?` 显式表示"强制全量"（源码注释原话），`-1` 只是一个普通 offset 值；`?` 触发的全量不计入 `sync_partial_err` 统计。

### 3.2 2.8 引入 PSYNC 的意义

**结论**：PSYNC（2.8 引入）解决的问题是——**短暂断线不应付出全量同步的代价**。

| 阶段 | 断线重连行为 | 代价 |
| --- | --- | --- |
| 2.8 之前（SYNC） | 一律全量：fork BGSAVE + 全数据集传输 + 从节点清空重载 | 网络抖动一次就触发一次"同步风暴"，大实例可能连续雪崩 |
| 2.8 起（PSYNC） | replid/offset 都匹配 → 只补 backlog 里的差量 | 毫秒级恢复 |
| 2.8 时代局限 | 只有**同一个主节点活着**时才能增量：主重启（replid 换新）、故障转移（新主是新历史）都会退回全量 | 主节点一重启，所有从节点跟全量 |

### 3.3 PSYNC2：4.0 与 7.0 各自改了什么

**结论**：常说的"PSYNC2 改进"主体在 **4.0**——故障转移后仍可增量、从节点优雅重启后仍可增量；7.0 的贡献是把复制缓冲实现重构（第 2 章），语义上未改变判定规则。

**4.0 引入的三块能力**（对照官方 replication 页与 replication.c 源码）：

1. **主节点双 replid（secondary replication ID）**：从节点被提升为主节点时，执行 replication.c#shiftReplicationId——把当前 replid 存进 `replid2`，并记录 `second_replid_offset`，再生成全新 replid 开启新历史。这样旧主的从节点拿旧 replid 来 PSYNC，仍能在"有效偏移"内增量补差：

```c
void shiftReplicationId(void) {
    memcpy(server.replid2,server.replid,sizeof(server.replid));
    server.second_replid_offset = server.master_repl_offset+1;
    changeReplicationId();
}
```

2. **从节点优雅重启后增量**：从节点把主节点的 replid/offset 持久化进 **RDB 文件头部**（repl-stream-db 字段），重启加载 RDB 后带着旧历史向主节点 PSYNC，成功则只补差量。官方明确两点：要用 `SHUTDOWN` 这类"先 save 再退出"的方式关停才有效；**经 AOF 重启的实例无法增量**（AOF 不保存这份复制元数据）。
3. **全量同步后继承主节点历史**：从节点加载完 RDB 后直接采用主节点的 replid/offset（replication.c#readSyncBulkPayload 末尾）：

```c
    /* After a full resynchronization we use the replication ID and
     * offset of the master. The secondary ID / offset are cleared since
     * we are starting a new history. */
    memcpy(server.replid,server.master->replid,sizeof(server.replid));
    server.master_repl_offset = server.master->reploff;
    clearReplicationId2();
```

这条链路回答了任务里"主节点同步给从节点"的表述：是的——通过 RDB 头部元数据 + 全量完成后 replid 的直接继承，主节点把自己的复制历史完整交给从节点，所以从节点（尤其是将来可能升主的）随时携带可增量恢复的凭据。

**边界/追问**：

- replid2 只在 `second_replid_offset` 之前有效，跨越太远（差量已被淘汰）仍然全量；
- 一次故障转移后，新主接受旧主 replid 的增量窗口大小取决于它**从节点时期**攒下的 backlog——新主的 `repl_backlog_histlen` 同样受 `repl-backlog-size` 约束，所以"升主前就把 backlog 调大"是让故障转移后从节点免于全量的前提；
- 追问"为什么 AOF 重启不能增量"：PSYNC 需要精确的流式 offset，AOF 重放恢复出的 offset 不够可靠（官方文档原文承认此限制），所以 RDB 是唯一能携带复制元数据的恢复介质。

---

## 4. 异步复制的本质与 WAIT

### 4.1 结论

**Redis 复制是单向异步的：主节点执行完写命令立刻回复客户端 OK，传播在后台进行**。这意味着任意时刻主节点宕机，"已回复客户端但尚未到达任何从节点"的写入都可能永久丢失——这是整个第 9 章脑裂问题的根因。

### 4.2 传播路径与延迟来源

**机制**：主节点写命令执行 → replication.c#replicationFeedSlaves → 共享复制缓冲 → backlog 记账 + 从节点 socket 异步写出 → 从节点单线程加载执行 → 每秒 REPLCONF ACK 回报 offset。整条链路没有任何一步会让客户端等待。

**主从延迟的来源**（按常见程度排序）：

| 来源 | 表现 |
| --- | --- |
| 从节点单线程积压 | 从节点上混跑了大 key 读、慢查询，命令流消费变慢 |
| 网络带宽/质量 | 全量同步挤占带宽、跨机房 RTT |
| RDB 加载阶段 | 全量同步期间从节点对外服务旧数据，offset 停滞 |
| 级联复制叠加 | A→B→C 中 C 的延迟 = A→B 延迟 + B→C 延迟 |
| 大事务/大命令 | 一条几百 MB 的命令要整条传完才执行 |

**监控口径**：主节点 `INFO replication` 的 `master_repl_offset` 减去从节点的 `slave_repl_offset`，即为字节差；再除以平均写入速率即为秒级滞后：

```text
lag_bytes = master_repl_offset - slave_repl_offset
lag_sec  ≈ lag_bytes / 平均写入速率
```

从节点侧的 `master_link_status`、`master_last_io_seconds_ago`、`master_sync_in_progress` 是另外三个必看字段。

### 4.3 WAIT：有限度的"半同步"

**结论**：`WAIT numreplicas timeout` 让当前连接的**此前所有写命令**等待至少 numreplicas 个从节点上报 offset 确认后才返回（3.0 引入；timeout 单位毫秒，0 = 无限阻塞；返回值是实际确认的副本数，客户端必须自行核对是否达标）。它显著降低丢写概率，但**不构成强一致**。

**机制**：基于每秒一次的 REPLCONF ACK（见 5.1），所以 WAIT 的代价下限就是 ACK 周期——秒级。事务与 Lua 脚本内（7.0 起）不阻塞，直接返回当前确认数。

**边界**（官方命令页原文）：WAIT "does not make Redis a strongly consistent store……it is possible to still lose a write synchronously replicated to multiple replicas"——因为故障转移时哨兵选的是 offset 最大的从节点，这是 best-effort，不是承诺。

```bash
SET key value
WAIT 1 1000        # 最多等 1 秒，要求至少 1 个从节点确认；返回 0 说明没等到
```

**实践/追问**：只在"删除缓存、扣库存回写"这类关键写上偶发使用 WAIT，而不是全量开启——全量开启等于把写延迟抬高一个 ACK 周期。追问"WAIT 能不能防脑裂丢写"：不能防旧主分区继续写（旧主根本不在新主的故障转移视野里），只能提高"新主恰好包含这条写"的概率。

---

## 5. 心跳与半同步缓解：REPLCONF ACK 与 min-replicas

### 5.1 REPLCONF ACK：每秒一次的 offset 汇报

**结论**：从节点每秒向主节点发送 `REPLCONF ACK <offset>`，这是主节点判断"从节点还活着、进度如何"的唯一心跳。

**机制**（replication.c#replicationSendAck）：ACK 携带从节点已处理到的 offset（7.4 还会在 AOF 已 fsync 到同一 offset 时附带 `FACK`）。主节点用它做三件事：

1. 更新每个从节点的 `repl_ack_time`，超过 `repl-timeout`（默认 60s）没收到 ACK 就判定从节点失联、断开；
2. 给 `min-replicas-*` 检查提供滞后数据（见 5.2）；
3. 支撑 WAIT 的副本数统计。

反向还有一条心跳：主节点每 `repl-ping-replica-period`（默认 10s）向从节点发 PING，同样受 `repl-timeout` 约束——所以配置上必须保证 `repl-timeout > repl-ping-replica-period`，否则低流量时段会被误判超时（redis.conf 原文警告）。

### 5.2 min-replicas-to-write / min-replicas-max-lag

**结论**：这对参数（2.8 引入）让主节点只在"至少 N 个从节点在线且滞后 ≤ M 秒"时才接受写入，本质是**限制丢写暴露窗口的 best-effort 机制，不是强一致**。

**机制**：默认 `min-replicas-to-write 0`（关闭）、`min-replicas-max-lag 10`。判定逻辑（replication.c#refreshGoodSlavesCount、replication.c#checkGoodReplicasStatus）：

```c
void refreshGoodSlavesCount(void) {
    ...
    time_t lag = server.unixtime - slave->repl_ack_time;
    if (slave->replstate == SLAVE_STATE_ONLINE &&
        lag <= server.repl_min_slaves_max_lag) good++;
    server.repl_good_slaves_count = good;
}

int checkGoodReplicasStatus(void) {
    return server.masterhost ||                    /* 从节点不做此检查 */
           !server.repl_min_slaves_max_lag ||
           !server.repl_min_slaves_to_write ||
           server.repl_good_slaves_count >= server.repl_min_slaves_to_write;
}
```

不满足时写命令返回 `NOREPLICAS Not enough good replicas to write` 错误。

**语义关键**（redis.conf 原文）："This option does not GUARANTEE that N replicas will accept the write, but will limit the window of exposure for lost writes … to the specified number of seconds."——只要写入被接受，就保证至少 N 个从节点在 M 秒内收到过它；但**不能保证故障转移时选出的新主恰好包含这条写**（那 N 个从节点可能之后才崩）。

**边界/代价**：

- **从节点全挂或全部超滞后时，主节点拒绝一切写入**——用可用性换数据安全性下界，必须和业务一起决策；
- 它只约束"主节点与从节点之间"的分区（脑裂缓解的一半，见 9.2）；
- 配 1 从 + min-replicas-to-write 1 的组合：从节点任何抖动都会导致主拒写，抖动敏感系统要慎用。

**实践**：常见取值 `min-replicas-to-write 1` + `min-replicas-max-lag 10`（容忍 10 秒滞后，分区时旧主最多"裸奔"到心跳超窗为止）。配套告警监控 `NOREPLICAS` 错误出现频率。

---

## 6. 从节点行为：只读、旧数据、级联与 priority

### 6.1 replica-read-only：只读是默认也是防线

**结论**：从节点自 2.6 起默认只读（`replica-read-only yes`），这是防误写的保护层，**不是安全边界**（CONFIG/DEBUG 等管理命令仍然可用，公网暴露照样危险）。

**边界/代价**：可写从节点（`replica-read-only no`）仅为历史兼容保留：4.0 起本地写**不再传播给子从节点**（级联链上各节点会分叉），官方明确"not recommended"；7.0 起官方提供了 `SUNION`/`ZINTER`、`SORT_RO`、`EVAL_RO` 等只读命令形态，替代"在从节点上跑聚合脚本"的老用法。

### 6.2 replica-serve-stale-data：同步期间答不答旧数据

**结论**：`replica-serve-stale-data yes`（默认）表示从节点在初始同步中、或与主节点断连时，**继续用旧数据响应请求**；设为 `no` 则对数据类命令统一报错 `MASTERDOWN Link with MASTER is down and replica-serve-stale-data is set to 'no'`（INFO/REPLICAOF/AUTH 等管理类命令除外）。

**实践**：读写分离场景若业务对"短暂陈旧"零容忍，把该值设 no，让"从节点不可信"显式失败，而不是静默返回脏读；代价是故障期间从节点读吞吐归零，需要客户端降级到主节点或本地缓存。

### 6.3 级联复制：从节点的从节点

**结论**：`A → B → C` 的级联拓扑让 B 替主节点承担"C 的全量同步 + 命令流转发"，是分摊同步风暴和跨机房带宽的标准手段。

**机制**：4.0 起所有子从节点收到**逐字节一致**的复制流——B 对 C 的转发不是"执行再广播"，而是原样转发自己从 A 收到的字节流（replication.c#replicationFeedSlaves 对非顶层 master 直接 return，走代理路径）。因此 B 对外广播与 A 相同的 replid 和 offset 体系，C 断线重连到 B 仍可 PSYNC 增量。

**代价**：

| 收益 | 代价 |
| --- | --- |
| 主节点 BGSAVE/带宽压力从 N 个从节点降为 1 个 | C 的延迟 = 两段链路延迟之和 |
| 适合跨机房中转（先到机房 B，再分发 C/D） | B 故障会连带影响 C/D 的复制链路 |
| 新从节点接入由中间层扛全量 | 故障转移时 C 依赖哨兵对新拓扑的感知，链路更长 |

### 6.4 replica-priority=0：永不升主的"工具人"

**结论**：`replica-priority` 默认 100，数值越小越优先被 Sentinel 提升；**设为 0 表示该从节点永不参与选主**，但故障转移后仍会被重新配置为新主的从节点。

**机制**：Sentinel 选新主时直接跳过 priority 为 0 的节点（sentinel.c#sentinelSelectSlave 过滤条件：`if (slave->slave_priority == 0) continue;`）。典型用途：给"跨机房弱网从节点""纯备份/数据分析专用节点"打标记，保证升主永远落在与主节点同机房、硬件对等的节点上。

### 6.5 过期与内存淘汰的从节点视角

**结论**：从节点**不主动删除过期 key**，也不执行内存淘汰，全部被动跟随主节点。

**机制**（官方 replication 页三原则）：key 过期由主节点决策，以 DEL/UNLINK 形式同步给从节点；从节点读请求遇到逻辑上已过期但未收到 DEL 的 key，会用自己的逻辑时钟把它"读作不存在"（但不删除）；Lua 脚本执行期间不触发过期。因此从节点内存可能短暂高于主节点（过期 key 还躺着）；另外从节点默认忽略 `maxmemory`（`replica-ignore-maxmemory no` 可改），避免复制流写入自己触发淘汰造成数据分叉。

---

## 7. Sentinel 架构：三个定时任务与 SDOWN → ODOWN

### 7.1 Sentinel 是什么

**结论**：Sentinel 是独立于数据节点的进程（`redis-server --sentinel`，默认监听 26379），本质是一个"自带故障检测、Leader 选举和配置分发"的小型分布式系统。它可以同时监控多组主从（每个 `sentinel monitor <name> <ip> <port> <quorum>` 一组），但不做数据分片——容量问题见 [Cluster 分片](cluster-and-sharding.md)。

**机制**：从节点和其他 Sentinel 都靠**自动发现**接入——不需要手工登记：

- 从节点：定期向主节点发 `INFO`，从输出里抓 `slave0:ip=...,port=...` 列表；
- 其他 Sentinel：订阅每个主/从节点的 `__sentinel__:hello` 频道，收到未知 runid/ip 的 hello 消息即登记对方（含其完整配置版本）；配置版本号更高的自动胜出更新。Docker/NAT 环境必须配 `sentinel announce-ip/port` 和 `replica-announce-ip/port`，否则自动发现拿到的是内网地址。

**边界**：官方部署底线是**至少 3 个 Sentinel 且部署在独立故障域**——因为发起故障转移需要多数派授权，2 个节点挂 1 个就全局瘫痪，而"一侧擅自切主"正是脑裂的温床。

### 7.2 三个定时任务（+一个判定询问）

**结论**：Sentinel 的一切行为都由周期任务驱动。频率以 7.4 源码常量为准（sentinel.c#sentinelSendPeriodicCommands 及顶部常量）：

| 任务 | 频率（默认） | 源码锚点 | 作用 |
| --- | --- | --- | --- |
| PING 所有实例（主/从/Sentinel） | 每 1 秒（实际取 `min(down-after-milliseconds, 1s)`；常量 `SENTINEL_PING_PERIOD 1000`） | sentinel.c#sentinelSendPeriodicCommands | 可用性探测，喂给 SDOWN 判定 |
| PUBLISH `__sentinel__:hello` | 每 2 秒（`sentinel_publish_period 2000`） | 同上 | 携带自身 ip/port/runid + 当前配置版本：发现同伴、广播配置（版本号大者胜） |
| INFO 主节点与从节点 | 正常每 10 秒（`sentinel_info_period 10000`）；**特例：主节点处于 O_DOWN/故障转移中、或从节点报告与主断连时，对该从节点改为每 1 秒**，以便尽快感知角色变化与断连时刻 | 同上 | 发现从节点拓扑、角色漂移（主自称 replica）、offset 进度 |
| （判定询问）`SENTINEL is-master-down-by-addr` | 每 1 秒（`sentinel_ask_period 1000`） | 同上 | 向其他 Sentinel 询问"你觉得主挂了吗"，是 SDOWN→ODOWN 的输入 |

**以源码为准的一个易错点**（sentinel.c#sentinelSendPeriodicCommands，7.4 与 master 分支一致）：INFO 提频只作用于**从节点实例**（判定条件为 `ri->flags & SRI_SLAVE`），主节点自身在 O_DOWN/故障转移期间仍按 10 秒周期拉取 INFO——提频"变快"的是被监控从节点一侧的 INFO 流。

**边界**：任务频率是内置常量，不提供配置项（`SENTINEL SET` 只暴露 down-after-milliseconds、failover-timeout、parallel-syncs 等）；时钟异常时 Sentinel 进入 TILT 模式（正常定时器每秒约跑 10 次，若出现负时间差或 ≥2 秒的跳变即 TILT，30 秒正常后退出），期间拒绝执行故障转移这类依赖精确时间的操作。

### 7.3 SDOWN → ODOWN：两级故障判定

**结论**：SDOWN 是单个 Sentinel 的本地结论，ODOWN 是"quorum 个 Sentinel 都 SDOWN"的群体结论；**只有 ODOWN 才触发故障转移，且 ODOWN 只对主节点生效**。

| 维度 | SDOWN（主观下线） | ODOWN（客观下线） |
| --- | --- | --- |
| 判定者 | 单个 Sentinel | 达到 `quorum` 个 Sentinel 都处于 SDOWN |
| 判定依据 | `down-after-milliseconds` 内没有有效 PING 回复；有效回复仅 `+PONG`、`-LOADING`、`-MASTERDOWN` 三种 | 通过 `SENTINEL is-master-down-by-addr` 收集同伴反馈 |
| 适用对象 | 任何实例（主/从/其他 Sentinel） | **仅主节点** |
| 后果 | SDOWN 的从节点不会被选为新主；SDOWN 的 Sentinel 不可信 | 触发故障转移流程（第 8 章） |

**机制细节**：

- 判定窗口是"连续无有效回复"：30 秒窗口里每 29 秒回一次 PONG 就不算下线（官方文档原话举例）；
- 主节点在 INFO 里**自称是 replica**，也直接视为 down——这是故障转移后旧主降级、或人为误配的强信号；
- SDOWN→ODOWN 只用 gossip 式确认而非强共识算法（官方原文："no strong consensus algorithm is used, but just a form of gossip"），如果后续确认消失，ODOWN 会被清除；
- `down-after-milliseconds` 默认 30000，且会**向下传播**到该主节点下所有从节点实例（sentinel.c#sentinelPropagateDownAfterPeriod），即一个 master 配置一份判定参数。

### 7.4 为什么 ODOWN 只对主节点生效

**结论**：因为 Sentinel 对不同实例需要采取的"动作"只有一种——对主节点发起故障转移。从节点挂了无需任何人做决定（它本来就是替补，恢复后自动重连），Sentinel 自己挂了也不影响其余实例工作，所以对这两类实例只保留 SDOWN 用于**筛选**（不选 SDOWN 的从节点升主、不采纳 SDOWN 的 Sentinel 投票），而不需要群体确认流程。官方原文："The ODOWN condition only applies to masters. For other kind of instances Sentinel doesn't require to act, so the ODOWN state is never reached for replicas and other sentinels, but only SDOWN is."

---

## 8. Sentinel Leader 选举与故障转移

### 8.1 quorum 与 majority：两个不同的门槛

**结论**：`quorum` 只决定"要不要判定主节点客观下线"；真正执行故障转移需要**多数派（majority，50%+1）授权**，而且得票数还要 ≥ quorum。这是 Sentinel 防脑裂的第一道闸。

| 参数/概念 | 管什么 | 谁参与 |
| --- | --- | --- |
| quorum（每个 master 独立配置） | ODOWN 判定：几个 Sentinel 认为 SDOWN 才算"主真的挂了" | 全体 Sentinel |
| majority（固定 50%+1） | 授权某 Sentinel 执行故障转移 | 全体 Sentinel 中可达者 |
| 两者关系 | ODOWN 只由 quorum 触发；授权由 majority 完成——quorum 再小，少数派分区也**永远不切主** | — |

官方文档的例子：5 个 Sentinel、quorum=2 → 2 个认为挂了就 ODOWN 并有人尝试发起转移；但只有拿到 ≥3 票授权才能真的执行。源码注释（sentinel.c#sentinelGetLeader）把两个条件写在一起：

```c
    /* Check what's the winner. For the winner to win, it needs two conditions:
     * 1) Absolute majority between voters (50% + 1).
     * 2) And anyway at least master->quorum votes. */
```

### 8.2 选举流程：epoch + 先到先得

**结论**：选举是 Raft 的变体——用配置纪元（epoch）做任期编号，每个 Sentinel 对同一 epoch 只投一票、先到先得；拿到多数派 + quorum 票的 Sentinel 获得**唯一的 configuration epoch**，有权执行本次故障转移。

**机制**：

- 想发起转移的 Sentinel（通常是先判定 ODOWN 的那个）把 epoch +1，通过 `SENTINEL is-master-down-by-addr <ip> <port> <epoch> <myrunid>` 附带自己的 runid 拉票；收到请求的 Sentinel 若该 epoch 还没投过票，就投它（先到先得），已投则拒绝；
- 落选者退避重试：对同一 master 再次发起转移要等 `2 × failover-timeout`（sentinel.conf 原文），配合 10 秒的选举超时（sentinel.c 内 `sentinel_election_timeout`），保证"第一个拿到授权的先试，失败换人"；
- epoch 即配置版本：多数派同意"这个版本号归这个 Sentinel"，别人就不能复用，故障转移后的新配置以 epoch 为版本号全局广播，**版本号大者胜**——这是分区恢复后各 Sentinel 配置收敛的依据；
- 少数派分区的 Sentinel 无法获得多数派授权，永远不切主（官方："no failover in the minority partition"）。

### 8.3 选哪个从节点当新主：过滤 + 排序

**结论**：先按"数据够新吗、还活着吗"过滤，再按 `replica-priority → 复制 offset → runid 字典序` 三级排序取第一名。

**过滤条件**（sentinel.c#sentinelSelectSlave）：

| 条件 | 含义 |
| --- | --- |
| 处于 SDOWN/O_DOWN、与 Sentinel 断连 | 状态可疑，直接排除 |
| 超过 5 秒（PING 周期 ×5）未响应 | 可能已死 |
| `replica-priority 0` | 永不升主（6.4） |
| INFO 刷新超时（主 SDOWN 时 5 秒、平时 30 秒未刷新，见下方注） | 数据太旧不可信 |
| **与主断连时间 > `down-after-milliseconds × 10` + 主 SDOWN 持续时间** | 断连太久、数据缺口太大的从节点不可靠 |

过滤常量以 7.4 源码为准（sentinel.c#sentinelSelectSlave）：主节点 SDOWN 时从节点 INFO 提频到每秒一次，INFO 刷新有效期取 5 × PING 周期 = **5 秒**；平时取 3 × INFO 周期 = **30 秒**（`info_validity_time = sentinel_info_period*3`）。官方 Sentinel 文档的历史口径写作「最近 5 × INFO 周期内回复过 INFO（约 50 秒）」，与 7.4 源码的 30 秒不一致，本文以源码为准。另有一条相邻检查：从节点超过 5 × PING 周期（5 秒）未回复 PING 也直接排除（`last_avail_time`）。

**排序规则**（sentinel.c#compareSlavesForPromotion，源码逐字核验）：

```c
    if ((*sa)->slave_priority != (*sb)->slave_priority)
        return (*sa)->slave_priority - (*sb)->slave_priority;   /* 1. priority 小者胜 */
    if ((*sa)->slave_repl_offset > (*sb)->slave_repl_offset) {
        return -1;                                              /* 2. offset 大者胜 */
    } else if ((*sa)->slave_repl_offset < (*sb)->slave_repl_offset) {
        return 1;
    }
    /* 3. runid 字典序小者胜（strcasecmp；NULL 视为最大） */
    return strcasecmp(sa_runid, sb_runid);
```

**追问：为什么第二优先级是 offset 最大？** 故障转移天然丢数据（异步复制），选 offset 最大的从节点是把损失压到最小——新主与旧主最后状态的差距就是这次转移的不可挽回数据量。

### 8.4 故障转移完整时序

```mermaid
sequenceDiagram
    participant S1 as Sentinel（当选者）
    participant SN as 其他 Sentinel
    participant B as 从节点 B（offset 最大）
    participant O as 其余从节点
    participant CL as 客户端

    Note over S1,SN: 主节点 O_DOWN（quorum 个 SDOWN）
    S1->>SN: is-master-down-by-addr 带 epoch+runid 拉票
    SN-->>S1: 每个 epoch 一票，先到先得
    Note over S1: 多数派授权 → 独占 configuration epoch（事件 +elected-leader）
    S1->>B: ⑴ REPLICAOF NO ONE（+failover-state-send-slaveof-noone）
    B-->>S1: 轮询 INFO，直到 role 变为 master
    S1->>O: ⑵ 逐批 REPLICAOF <新主>（每批 parallel-syncs 个，+failover-state-reconf-slaves）
    S1->>CL: ⑶ 订阅者收到 +switch-master（旧地址→新地址）
    S1->>SN: ⑷ 新配置（含 epoch）经 __sentinel__:hello 广播，版本号大者胜，全员收敛
    Note over S1: +failover-end；配置重写回 sentinel.conf 持久化
```

事件名（+try-failover、+elected-leader、+failover-state-select-slave、+failover-state-send-slaveof-noone、+failover-state-reconf-slaves、+failover-end、+switch-master）都是官方文档列出的可订阅/可观测事件，排障时盯日志看这些名字即可定位卡在哪一步。

### 8.5 parallel-syncs 与 failover-timeout

**结论**：这两个参数控制"转移完成后从节点追新主"阶段的节奏，默认 `parallel-syncs 1`、`failover-timeout 180000`（sentinel.c 内 `SENTINEL_DEFAULT_PARALLEL_SYNCS 1` 与 `sentinel_default_failover_timeout 60*3*1000`）。

| 参数 | 语义 | 调参取舍 |
| --- | --- | --- |
| `parallel-syncs`（默认 1） | 转移后**同时**重配多少个从节点去同步新主 | 从节点对外提供读服务时保持 1（避免所有从节点同时进入全量同步、读能力瞬间清零）；纯备份用途可调大加速收敛 |
| `failover-timeout`（默认 3 分钟） | 四条用途：① 同一 Sentinel 对同一 master 重试转移的间隔是 2×该值；② 强制"跟错主"的从节点改跟正确主的等待时长 = 该值；③ 取消一个尚未产生任何配置变更的转移的时限；④ 等待全部从节点重配完成的最大时长（超时后仍会继续重配，但不再按 parallel-syncs 节奏） | 太小 → 转移动辄超时取消；太大 → 卡住的转移拖太久。一般保持默认，只有跨机房慢链路才调大 |

---

## 9. 脑裂专题：丢了哪些写、为什么、怎么补救

### 9.1 完整时序：旧主还在写，新主已上线

```mermaid
sequenceDiagram
    participant M as 旧主 M1
    participant C as 客户端（M1 侧）
    participant SN as Sentinel 多数派（另一侧）
    participant R1 as 从节点 R1（另一侧）
    participant CL as 客户端（Sentinel 侧）

    Note over M,SN: 网络分区：M1 ↔ 哨兵/从节点 之间断开，两侧各自存活
    C->>M: 继续写入；M1 异步复制目标全部失联，但客户端照常收到 OK
    SN->>SN: PING M1 超时 → SDOWN → quorum 同意 → ODOWN
    SN->>SN: 多数派授权选出 Leader（epoch +1）
    SN->>R1: REPLICAOF NO ONE，R1 升主（选 offset 最大者）
    SN->>CL: +switch-master：写流量切到 R1
    C->>M: 分区期间写入 M1 的所有命令既没到 R1，也没到任何从节点
    Note over M,SN: 分区恢复
    SN->>M: 发现 M1 是"自称 master 的旧主" → 下发 REPLICAOF R1（降级）
    M->>M: 清空自身数据集
    M->>R1: PSYNC → 全量同步
    Note over C,M: 分区期间写入 M1 的命令永久丢失，且客户端无感知
```

**机制要点**：

- 旧主并不"知道自己被罢免"——它只是收不到从节点心跳（若配了 min-replicas 才会有感知）。写命令照常返回 OK，是异步复制的必然；
- 分区恢复后旧主降级为从节点必须**清空数据再全量同步**（数据集已与新主分叉，无法增量）——这就是"丢了写入"的确切时刻；
- Sentinel 侧不会出错：多数派授权 + epoch 版本号保证了只存在一个新配置；出错的是"旧主一侧还在服务写请求"这件事本身。Redis 复制在 CAP 里选了 AP，脑裂丢写是这一选择的固有代价。

### 9.2 min-replicas-to-write 的缓解与残留风险

**结论**：`min-replicas-to-write` 能把上图旧主的"裸奔写入"拦住大半——分区后旧主收不到 ACK，`good_slaves_count` 归零，写命令开始返回 `NOREPLICAS`。但它有三类残留风险，都源于异步复制的本质。

| 场景 | min-replicas 能否拦住 | 说明 |
| --- | --- | --- |
| 分区恰好隔离"旧主 ↔ 全部从节点" | ✅ 基本拦住 | 旧主 ACK 断流 → 拒写；已写入的仍在旧主里，恢复后丢——窗口 = 分区时长 − 心跳超窗，**有损但有限** |
| 分区只隔离部分从节点，旧主侧还有 1 个从节点活着 | ⚠️ 拦不住（N=1 时） | 旧主继续写并同步给同侧从节点，min-replicas 视其仍为 good 而不拒写；故障转移时哨兵选 offset 最大的从节点升主，若新主因主从延迟缺了旧主最后一段写入，这部分写随旧主降级清库永久丢失、不可恢复 |
| 写入被接受后才崩 | ⚠️ 本来就拦不住 | min-replicas 只保证"接受时 N 个从节点 ≤ M 秒收到"，不保证故障转移选中的新主包含它（redis.conf 原文："does not GUARANTEE that N replicas will accept the write"） |

残留风险的根因与 WAIT 相同：**"写入已确认"与"写入在故障转移后幸存"之间没有任何协议保证**。官方把这一定位说得很清楚：min-replicas 是 best-effort 数据安全机制，"有界的丢数据好过无界的丢数据"。

### 9.3 客户端如何配合

**结论**：脑裂丢写的另一半防线在客户端——旧主一侧的客户端要能发现"我连的已经不是主了"，新主一侧要能尽快接管流量。

**机制与实践**：

1. **接入哨兵协议**：客户端（或代理层）定期向 Sentinel 查询 `SENTINEL get-master-addr-by-name <name>`，并**订阅** `+switch-master` 事件主动感知地址变化，而不是等连接报错再猜；
2. **double-check**：切换瞬间对拿到的"新主"做一次复核（例如对其执行 `ROLE` 确认 role=master，或 `INFO replication` 看 `role`），避免写到分区另一侧的旧主上——这是工程上最常见的防写偏兜底；
3. **连接池感知**：主从切换后连接池里全是旧地址的死连接，需要整体重建（两个主流客户端的行为见 10.4）；
4. **读写分离的脏读窗口**：旧主在降级前的几秒内可能仍在响应读请求，读从节点的应用要有"读到略旧数据"的预期（与 [缓存三大问题与双写一致性](cache-patterns-and-consistency.md) 中主从延迟下的一致性问题同源）。

---

## 10. 运维与排障：同步风暴、不一致排查与调参

### 10.1 同步风暴

**结论**：大量从节点同时全量同步 = 主节点并发 fork + 网卡被打满 + 从节点集体清库重载，是最常见的复制侧事故形态。

**机制与缓解**：

| 手段 | 说明 |
| --- | --- |
| 调大 `repl-backlog-size` | 让断线尽量落在增量窗口内，从源头减少全量（10.2 的 `sync_partial_err` 是观测指标） |
| `repl-diskless-sync yes`（7.0+ 默认）+ `repl-diskless-sync-delay 5` | 延迟 5 秒凑齐一批从节点共享同一份 RDB；`repl-diskless-sync-max-replicas` 控制一份 RDB 最多服务几个从节点 |
| 级联复制 | 1 主 → 1 中间从 → N 叶从，主节点只为中间层出全量（6.3） |
| 错峰重启 | 滚动升级、扩容时分批重连从节点；主节点侧并发同步合并成一次 BGSAVE（官方机制），但要防 BGSAVE 时间跨度过长 |
| `repl-diskless-load on-empty-db` | 从节点端免落盘加载 RDB，减少本地 IO（默认 disabled，开启前评估丢 RDB 副本的代价） |

### 10.2 主从不一致排查：INFO replication 观察点

**结论**：主从不一致的排查入口就是 `INFO replication`，核心公式是字节差 lag。

主节点视角（role:master）：

| 字段 | 看什么 |
| --- | --- |
| `slaveN:ip=...,state=...,offset=...,lag=...` | state 是否 online、lag 是否持续 >0 |
| `master_repl_offset` | 与各 slave offset 相减即差量 |
| `repl_backlog_size / repl_backlog_histlen / repl_backlog_first_byte_offset` | 窗口是否装得下差量 |

从节点视角（role:slave）：

| 字段 | 看什么 |
| --- | --- |
| `master_link_status` | up/down；down 时看 `master_link_down_since_seconds` |
| `master_sync_in_progress` | 是否正在全量同步（此期间对外是旧数据，见 6.2） |
| `slave_repl_offset` | 与主节点 `master_repl_offset` 相减算 lag |
| `master_last_io_seconds_ago` | 超过 `repl-timeout` 的一半就要警觉 |

配合 `INFO stats` 的 `sync_full / sync_partial_ok / sync_partial_err`：`sync_full` 持续增长 = 频繁全量（backlog 不够或 replid 频繁失效）；`sync_partial_err` 增长 = offset 落在窗口外，调大 backlog 验证。主节点无持久化 + 自动重启是另一种极端不一致来源：主节点空数据重启后会把从节点**一起清空**（官方文档三步场景），因此要么开持久化，要么禁止自动重启。

### 10.3 哨兵误报调参：down-after-milliseconds 的权衡

**结论**：`down-after-milliseconds` 小了感知快但容易被网络抖动/主节点短暂卡顿误切（每次切换都是一次真金白银的写闪断 + 潜在全量同步），大了故障感知慢（停机时长 ≈ down-after + 选举 + 转移）。

| 取值方向 | 收益 | 代价 |
| --- | --- | --- |
| 小（如 3~5s） | 停机时间短 | 误切率高：主节点慢查询阻塞、GC/网卡抖动都可能触发；配合 parallel-syncs=1 时切换后写闪断明显 |
| 大（如 30s 默认） | 抗抖动 | 真故障要等更久才切 |

**机制细节**：`-LOADING` 是有效 PING 回复，所以**主节点重启后加载大 AOF/RDB 的"慢启动"默认不会被判死**——这是 Sentinel 对误报最重要的内置保护。7.0 起新增 `SENTINEL master-reboot-down-after-period`：默认 0 维持旧行为；设为正值后，主节点重启持续 `-LOADING` 超过该时长才允许切换（供"希望快速切走重启中的主"的场景使用）。另一个实用点：`down-after-milliseconds` 会自动传播给该 master 的所有从节点实例，调参改一处即可。

### 10.4 客户端接入：Lettuce / Jedis 哨兵模式

**结论**：主流客户端的哨兵模式都内建了"监听事件 + 重建连接"，但行为差异决定了切换瞬间的表现，选型时要明确验证。

| 客户端 | 哨兵模式 | 切换感知 |
| --- | --- | --- |
| Lettuce | `MasterReplica` + Sentinel URI（或 `RedisClient` 哨兵监听） | 订阅哨兵事件自动刷新拓扑；读写分离支持 `ReadFrom.REPLICA` 等策略；重连由 Netty 事件驱动，自动指数退避 |
| Jedis | `JedisSentinelPool` | 内部为每个 Sentinel 建监听线程，收到 `+switch-master` 后**销毁并重建**整个连接池；切换瞬间在途请求报错，需要业务重试 |
| 通用实践 | 哨兵地址列表配满 3 个以上；`+switch-master` 到连接池生效之间的写入会失败 | 业务层幂等/重试 + 前述 double-check（9.3） |

### 10.5 复制带宽与拓扑经验值

| 项 | 经验值 | 说明 |
| --- | --- | --- |
| 直连从节点数 | ≤ 2~4 | 更多用级联分摊；主节点网卡按"数据集大小 / 期望同步时长"预留带宽 |
| 全量同步带宽估算 | ≈ 数据集大小 ÷ 期望传输时间 | 10GB ÷ 60s ≈ 170MB/s：已超千兆网卡实际带宽（约 118MB/s），需万兆或压缩/级联分摊 |
| 跨机房复制 | 独立链路 + 限流 | 全量同步与命令流共享带宽，跨机房优先用级联 + 压缩 |
| 单实例内存 | ≤ 10~16GB | fork、全量同步、故障转移 RDB 传输都随内存线性恶化 |
| Sentinel 数量 | 3 或 5，奇数，独立故障域 | majority 授权的硬要求（7.1） |
| backlog + COB 内存预留 | 数据集的 5%~20% 视写入速率 | 别让 backlog 大小配置吃掉 maxmemory 空间 |

---

## 11. 高频追问集

**Q1：PSYNC 和 SYNC 的区别？**
SYNC 是 2.8 之前的协议，断线重连一律全量；PSYNC 携带 replid/offset，匹配且差量还在 backlog 内就返回 `+CONTINUE` 只补差量，否则退回 `+FULLRESYNC` 全量。SYNC 保留只为兼容旧客户端。

**Q2：repl_backlog 默认多大？怎么定？**
默认 1MB。公式：平均写入速率 × 允许断线秒数 × 安全系数（一般 ×2）。10MB/s 写入下 1MB 只覆盖 0.1 秒，写入大的实例必须调大，依据是 `sync_partial_err` 是否持续增长。

**Q3：主从复制是同步的吗？WAIT 能变成同步吗？**
不是，写命令执行完立即返回客户端，传播异步进行。WAIT 能让当前连接此前的写等待 N 个从节点 ACK（代价秒级），但官方明确它"does not make Redis a strongly consistent store"——故障转移仍可能丢已确认写。

**Q4：min-replicas-to-write 是强一致吗？**
不是。它只限制丢写暴露窗口：写入被接受时至少 N 个从节点在 M 秒内收到过。它不保证这些从节点最终存活、更不保证新主包含该写；代价是从节点全挂时主节点拒绝写入。

**Q5：脑裂后旧主上的数据去哪了？**
分区恢复、旧主被降级时**整体清空**后从新主全量同步——因为两侧历史已分叉，无法增量。所以分区期间写入旧主的命令永久丢失。

**Q6：哨兵为什么要至少 3 个？quorum 和 majority 什么关系？**
发起故障转移需要多数派（50%+1）授权，2 个哨兵挂 1 个就瘫痪；quorum 只管 ODOWN 判定，授权由 majority 完成，且实际得票还要 ≥ quorum。少数派分区永远不切主。

**Q7：哨兵怎么选新主？为什么选 offset 最大的？**
先过滤（SDOWN、断连、priority=0、INFO 过期、与主断连超过 down-after×10），再按 priority 升序 → 复制 offset 降序 → runid 字典序排序。选 offset 最大是把异步复制固有的丢数据压到最小。

**Q8：主节点重启期间哨兵会误切吗？**
默认不会：`-LOADING` 属于有效 PING 回复，重启加载期间主节点不算 down。7.0 起可用 `master-reboot-down-after-period` 显式放宽"重启持续 LOADING 后允许切换"。

**Q9：7.0 在复制上改了什么？**
两件：① replication buffer 与 backlog 合并为一份共享复制缓冲（块链表 + 引用计数 + rax 索引 + 增量裁剪），节省每从节点一份的内存拷贝；② `repl-diskless-sync` 默认值从 no 翻转为 yes。判定语义未变。

**Q10：从节点重启后还能增量同步吗？**
优雅重启（`SHUTDOWN`，RDB 持久化了 replid/offset）可以，4.0 起 PSYNC2 支持；经 AOF 恢复不行。同样 4.0 起，被提升的新主用 replid2 接受旧主历史的增量请求。

**Q11：replica-priority=0 有什么用？**
该从节点永不参与升主（Sentinel 选主时直接跳过），但故障转移后仍会被重配为新主的从节点。用于给跨机房弱网、纯备份节点"禁止上位"打标记。

**Q12：主从 + 哨兵和 Cluster 怎么选？**
哨兵解决高可用不解决容量；Cluster 解决容量与分片、自带故障转移但不支持跨槽多 key。数据量单机内存装得下 → 哨兵方案（多 key 操作、事务、Lua 无约束）；需要水平扩展 → Cluster（代价见 summary 第 5.3 节）。

---

## 12. 参考资料

- Redis 官方文档：[Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)、[Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)（本文参数语义、流程与引文出处）
- Redis 7.4 示例配置：`redis.conf`、`sentinel.conf`（redis/redis 7.4 分支；默认值均从此核对）
- Redis 源码（redis/redis 7.4 分支）：`src/replication.c`（masterTryPartialResynchronization、replicationSetupSlaveForFullResync、feedReplicationBuffer、incrementalTrimReplicationBacklog、shiftReplicationId、readSyncBulkPayload、replicationSendAck、refreshGoodSlavesCount、checkGoodReplicasStatus、replicationCron）；`src/sentinel.c`（sentinelSendPeriodicCommands、sentinelCheckSubjectivelyDown、sentinelCheckObjectivelyDown、sentinelGetLeader、sentinelSelectSlave、compareSlavesForPromotion）
- [WAIT](https://redis.io/docs/latest/commands/wait/)、[INFO](https://redis.io/docs/latest/commands/info/)、[PSYNC](https://redis.io/docs/latest/commands/psync/) 命令页（语义、Available since、返回值口径）
- Redis 7.0 Release Notes（#10092 diskless 默认值翻转、#9166 共享复制缓冲）
- 《Redis 设计与实现》黄健宏 —— 主从复制与 Sentinel 章节的中文最佳入门
- 《Redis 开发与运维》付磊 —— 复制调参与故障案例

---

## 附：一页速记

**复制层**
1. 复制 = replid + offset：`(replid, offset)` 唯一标识数据集版本；offset 没有从节点连接也在增长。
2. 建立流程：握手（PING/AUTH/REPLCONF）→ PSYNC → 判定全量/增量 → RDB → 补缓冲命令 → 每秒 REPLCONF ACK。
3. 全量同步 = fork + BGSAVE + 传输 + 从节点清空重载；无盘复制 2.8.18 引入、7.0 起默认开启。

**缓冲区层**
4. replication buffer 每从节点一份（COB：256MB/64MB/60s，超限断连）；backlog 全局一份（默认 1MB，满了淘汰最旧）。
5. offset 落在 backlog 窗口外 → 全量；`repl-backlog-size ≈ 写入速率 × 允许断线秒数 × 2`。
6. 7.0 起两者共用共享复制缓冲（引用计数），慢从节点会让实际 backlog 超过设定值。

**判定层**
7. 增量条件：replid 匹配（或匹配 replid2 且 offset ≤ second_replid_offset）且 offset 在窗口内；PSYNC2（4.0）让"故障转移后""优雅重启后"也能增量。

**可用性层**
8. 复制异步：客户端拿到 OK 时数据可能哪儿都没到；WAIT 是 best-effort 半同步，秒级代价，不构成 CP。
9. min-replicas-to-write=1 + max-lag=10：丢写窗口从"无界"压到"有界"，代价是可能拒写（NOREPLICAS）。

**Sentinel 层**
10. 三个定时任务：PING 每秒、hello 每 2 秒、INFO 每 10 秒（特殊情形对从节点 1 秒）；is-master-down-by-addr 每 1 秒。
11. SDOWN（down-after-milliseconds，默认 30s）→ ODOWN（quorum 个同意，仅主节点）→ 多数派授权（50%+1 且 ≥ quorum）→ epoch 先到先得。
12. 选新主：过滤后按 priority ↑ → offset ↓ → runid 字典序；parallel-syncs 默认 1，failover-timeout 默认 180000。

**脑裂层**
13. 脑裂丢写 = 异步复制的固有代价：旧主降级时清空数据全量同步，分区期间写入永久丢失。
14. 防线：min-replicas（限窗口，拦不全）+ 客户端哨兵协议感知 + double-check（ROLE 确认新主）。

**运维层**
15. 同步风暴：调大 backlog、diskless+delay 凑批、级联复制、错峰重启；观测 `sync_full/sync_partial_err`。
16. 排查口诀：主看 `master_repl_offset − slave offset`，从看 `master_link_status / master_sync_in_progress`。
17. 哨兵调参：down-after 小了误切、大了感知慢；`-LOADING` 算活，重启慢启动默认不误切。

**一句话**
> 主从复制回答"数据怎么到副本"，哨兵回答"主挂了谁说了算"——前者靠 replid/offset 的版本对账，后者靠多数派与 epoch 的投票纪律；两者都建立在异步之上，所以每一层都要回答同一个问题：**故障发生的那一秒，你打算丢多少写，以及怎么让客户端比数据先活过来。**
