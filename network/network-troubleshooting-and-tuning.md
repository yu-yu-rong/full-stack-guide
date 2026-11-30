# 网络排查与调优：工具链、抓包与内核参数

> 一句话概括：网络问题难，不在于命令多，而在于**先证明问题在哪一层**；本文给出一套「分层缩小 → 计数器定性 → 定向抓包 → 参数与容量收口」的方法，并说清每个工具、每个内核参数的适用边界与副作用。

预计阅读时间：大约 90 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

本文以 Linux 6.x 网络栈、iproute2 6.x、tcpdump 4.99 / Wireshark 4.x、eBPF 工具链（bpftrace、bcc）为基线，2026 年 11 月核对。**内核默认参数随版本、发行版和云厂商镜像变化**，文中出现的默认值只作参照，落地前一律用 `sysctl` 查看实际值；示例输出标注了采集环境，数值仅用于说明格式。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接手线上 | 1、2、3 的症状表、10 | 遇到「连不上 / 很慢」能按顺序排除，不瞎改参数 |
| 中级 / 日常排障 | 3 全部、4、5 | 会用 tcpdump 和 `ss -ti` 把问题定位到具体一段 |
| 高级 / 疑难定位 | 4.5、5.4、6、7 | 能解释抓包为什么骗人、如何区分网络丢包与服务端慢 |
| 选型 / 资深 | 6.3、7、8、9 | 参数取舍、BDP 与连接模型、K8s 节点容量、可观测体系 |

目录：

1. 分层排查方法论
2. 工具地图与适用场景
3. 症状到定位
4. 抓包实战
5. TCP 指标解读
6. 内核参数与调优
7. 容器与 K8s 场景
8. 压测与容量
9. 可观测与告警
10. 边界与常见误区
11. 高频追问集
12. 参考资料
13. 附：一页速记

---

## 1. 分层排查方法论

### 1.1 先问三个问题，再敲命令

**结论**：排障的第一步不是抓包，而是把「现象」压缩成三个维度。维度决定怀疑对象，怀疑对象决定下一条命令。

| 问题 | 选项 | 指向 |
| --- | --- | --- |
| 全量还是部分 | 所有用户 / 单个地域 / 单个可用区 / 单个实例 / 单个客户端版本 | 全量指向 DNS、证书、LB、发布；部分指向单机、单链路、单运营商 |
| 持续还是间歇 | 一直失败 / 周期性 / 随机 / 只在高峰 | 持续指向配置与容量；间歇指向超时、重传、GC、连接复用竞态 |
| 单机还是多机房 | 同机房 / 跨可用区 / 跨地域 / 公网 | 跨域先怀疑 RTT、MTU、中间设备与运营商 |

紧接着问第四个问题：**最近改了什么**。发布、配置变更、证书续期、扩缩容、安全组调整、DNS 切换，能解释绝大多数「突然」出现的故障。

### 1.2 自顶向下，而不是自底向上

**结论**：从应用层往下逐层缩小，比从网卡往上碰运气快得多。每一层只回答一个是非题：这一层通不通、慢不慢。

```mermaid
flowchart TD
    A[现象] --> B{全量还是部分}
    B -->|全量| C[公共依赖 DNS 证书 LB 配置]
    B -->|部分| D{持续还是间歇}
    D -->|持续| E[发布 配置 容量 变更]
    D -->|间歇| F[超时 重传 GC 连接复用]
    C --> G[逐层定位]
    E --> G
    F --> G
    G --> H[应用层 状态码与耗时]
    H --> I[DNS 解析]
    I --> J[TLS 握手]
    J --> K[TCP 建连与传输]
    K --> L[IP 路由与链路]
```

每一层的「通过标准」要可观测，而不是靠感觉：

| 层 | 通过标准 | 一条命令 |
| --- | --- | --- |
| 应用 | 拿到预期 HTTP 状态码与响应体 | `curl -sS -o /dev/null -w '%{http_code} %{time_total}\n' URL` |
| DNS | 名字能解析成预期地址，耗时稳定 | `getent hosts api.example.com` |
| TLS | 证书链完整、协议与 SNI 正确 | `openssl s_client -connect host:443 -servername host -brief </dev/null` |
| TCP | 三次握手完成，重传率低 | `ss -tin`、`nstat -az` |
| IP 与链路 | 路由正确、无 MTU 黑洞、无中间设备丢包 | `ip route get`、`mtr -rwc 50 host` |

### 1.3 建立基线：没有「正常」就没有「异常」

**结论**：网络指标只有相对基线才有意义。平时采集不到的指标，故障时也解读不了。

| 指标 | 采集方式 | 用途 |
| --- | --- | --- |
| RTT p50 / p99 | `ss -ti` 的 `rtt`、`mtr`、应用埋点 | 判断是否跨域、是否排队 |
| 建连耗时 p99 | `curl -w '%{time_connect}'`、LB 日志 | 区分 DNS、TCP、TLS |
| 重传率 | `nstat -az` 的 `TcpRetransSegs / TcpOutSegs` | 无线与公网链路的关键指标 |
| accept 队列溢出 | `nstat -az` 的 `TcpExtListenOverflows` | 服务端过载的第一信号 |
| conntrack 使用率 | `nf_conntrack_count / nf_conntrack_max` | 节点级容量红线 |
| 网卡利用率与 drops | `sar -n DEV`、`ip -s link`、`ethtool -S` | 判断是带宽还是内核处理不过来 |
| 连接数与时序 | `ss -s`、`ss -tan state time-wait` | 连接模型是否健康 |

### 1.4 为什么不要一上来抓包

**结论**：抓包是「定向验证」工具，不是「发现」工具。先抓包通常同时付出四种代价：

- **数据量与性能**：万兆网卡全量抓包很容易把 CPU 打满，抓包进程自己丢包，得到的是残缺样本；
- **权限与位置**：容器、Serverless、托管数据库里根本没有抓包权限；抓错命名空间还会得出相反结论；
- **误导**：网卡 offload 会让 tcpdump 看到超过 MTU 的「巨包」和「校验和错误」，看起来像故障，其实正常（见 4.5）；
- **看不见**：TLS 1.3 流量没有密钥就是密文，抓了也读不出 HTTP 语义。

正确顺序是：**看计数器（`nstat`、`ss`）→ 看应用与 LB 日志 → 缩小到五元组 → 两端定向抓包**。

---

## 2. 工具地图与适用场景

### 2.1 一张总表

| 场景 | 工具 | 最常用的一条命令 | 看什么 / 局限 |
| --- | --- | --- | --- |
| 三层连通性 | `ping` | `ping -c 4 -M do -s 1472 10.0.0.5` | 通不代表 TCP 通；ICMP 常被限速或封禁 |
| 同网段二层 | `arping` | `arping -I eth0 -c 3 192.168.1.1` | 判断 ARP 是否可达、是否 IP 冲突 |
| 路径与逐跳丢包 | `mtr` | `mtr -rwc 100 -T -P 443 api.example.com` | 中间跳丢包不代表端到端丢包 |
| 路由路径 | `traceroute` | `traceroute -n -T -p 443 api.example.com` | `-T` 用 TCP 绕过 ICMP 过滤 |
| DNS 解析 | `dig` / `host` | `dig +short api.example.com` | 不读 `/etc/hosts`，不经过 NSS |
| 应用视角解析 | `getent` | `getent hosts api.example.com` | 走 NSS，和应用程序一致 |
| HTTP 耗时拆解 | `curl` | `curl -w '%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}\n' -o /dev/null -sS URL` | 分别对应 DNS、TCP、TLS、TTFB、总耗时 |
| TLS 握手与证书 | `openssl s_client` | `openssl s_client -connect host:443 -servername host -brief </dev/null` | 可指定 SNI、协议版本、CA |
| 连接与队列 | `ss` | `ss -lnt`、`ss -tin`、`ss -s` | 最接近内核真相，优先于 netstat |
| 端口占用 | `lsof` | `lsof -nP -iTCP:8080 -sTCP:LISTEN` | 按进程维度看监听 |
| 抓包 | `tcpdump` / `tshark` | `tcpdump -i any -nn -s 0 -w cap.pcap 'tcp port 443'` | 需要 CAP_NET_RAW；offload 会误导 |
| 流量排行 | `iftop` / `nload` | `iftop -i eth0 -n -P -B` | 只有总量，没有连接健康度 |
| 网卡与队列 | `ip -s link` | `ip -s -s link show dev eth0` | errors、dropped、overrun 分开看 |
| 系统级采样 | `sar` | `sar -n DEV,TCP,ETCP 1 5` | 历史回溯能力强 |
| 内核态追踪 | bpftrace / bcc | `bpftrace -e 'kprobe:tcp_retransmit_skb { @[comm] = count(); }'` | 无侵入、开销可控，但需 root 与内核支持 |
| 云网络 | VPC 流日志 | 控制台或 `aws ec2 describe-flow-logs` | 只有五元组与字节数，没有 payload |

### 2.2 连通性与路径

```bash
# 同时验证连通性和路径 MTU：1472 + 28 字节头 = 1500
ping -c 4 -M do -s 1472 10.0.0.5

# TCP 模式探测 443，绕开 ICMP 被限速的干扰
mtr -rwc 100 -T -P 443 api.example.com
```

`mtr` 的典型输出（Ubuntu 24.04，mtr 0.95）：

```text
HOST: ip-10-0-1-7                Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 10.0.0.1                  0.0%   100    0.4   0.5   0.3   1.2   0.1
  2.|-- 100.64.12.9               0.0%   100    1.1   1.3   0.9   4.8   0.6
  3.|-- 203.0.113.41             12.0%   100   18.2  19.0  17.5  35.1   2.8
  4.|-- 198.51.100.23             0.0%   100   19.4  19.8  18.9  31.0   1.9
```

第 3 跳 12% 丢包、第 4 跳 0%，说明**中间路由器对 ICMP 限速**，不是真实丢包。只有当丢包从某一跳开始并**持续到最后一跳**，才说明该段有问题。判断端到端丢包，最终看目标端的 `mtr` 或 TCP 重传，而不是中间跳。

**边界**：`ping` 走 ICMP，很多云安全组默认不放行；`mtr` 的 ICMP 模式同样可能被限速。`traceroute -T` 用 SYN 探测，更接近真实业务，但目标端口须可达。

### 2.3 DNS

```bash
dig +short api.example.com A
dig +trace example.com
dig @10.96.0.10 api.example.com +search +ndots=5
dig +tcp +short @10.96.0.10 api.example.com
getent hosts api.example.com
```

- `dig +short` 最快确认「有没有记录、是不是预期 IP」；
- `dig +trace` 从根开始迭代，用于判断是权威记录错、还是递归缓存错；
- `dig @server` 指定 DNS 服务器，用于对比「Pod 内 DNS」与「节点 DNS」；
- `dig +tcp` 强制 TCP，用于验证 UDP 截断后回退是否被阻断；
- `getent hosts` 走 NSS，会读 `/etc/hosts`、`nsswitch.conf`、systemd-resolved，**和 Java/Go 程序的解析路径更接近**。`dig` 不读 hosts 文件，这是「dig 很快但应用很慢」的常见原因之一。

`nslookup` 仍常见于旧文档，交互式看一眼可以；其输出与退出码不适合脚本，排障记录一律优先 `dig` 或 `host`。

### 2.4 HTTP 与 TLS

```bash
curl -sS -o /dev/null \
  -w 'dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total} code=%{http_code} ip=%{remote_ip}\n' \
  https://api.example.com/health
```

内网 API 的示例输出（Ubuntu 24.04，curl 8.5）：

```text
dns=0.003 tcp=0.021 tls=0.058 ttfb=0.081 total=0.082 code=200 ip=10.20.3.11
```

读法：`time_appconnect - time_connect` 是 TLS 握手耗时；`time_starttransfer - time_appconnect` 近似服务端首字节耗时；若 `time_namelookup` 异常大，先查 DNS，不必抓包。

```bash
# 绕过 DNS，直接验证某个后端；排查「DNS 与后端谁是瓶颈」
curl --resolve api.example.com:443:10.0.0.5 -sS -o /dev/null -w '%{http_code}\n' https://api.example.com/health

# wget 看响应头；httpie 更适合人工阅读
wget -S -O /dev/null https://api.example.com/health
http --print hHm https://api.example.com/health

# 看证书链与有效期
openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# 指定 IP + SNI：验证「是不是 SNI 或默认虚拟主机导致的证书错误」
openssl s_client -connect 10.0.0.5:443 -servername api.example.com -brief </dev/null
```

`openssl s_client -brief` 的输出（OpenSSL 3.0）：

```text
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Cipher: TLS_AES_128_GCM_SHA256
...
Verification: OK
```

**边界**：`curl` 用自己的 CA bundle，浏览器用系统/内置信任库；`curl` 通不代表浏览器通（见第 10 节）。

### 2.5 连接、队列与抓包

```bash
ss -lntp                      # 监听套接字：Recv-Q 是 accept 队列当前长度，Send-Q 是上限
ss -tin                       # 每个 TCP 连接的 tcp_info
ss -s                         # 全局汇总
ss -tan state time-wait | wc -l
lsof -nP -iTCP:8080 -sTCP:LISTEN

tcpdump -i any -nn -c 50 -tttt 'tcp port 443 and host 10.0.0.5'
tcpdump -i eth0 -nn -s 0 -w /tmp/cap.pcap 'tcp port 443'
```

`ss -lnt` 的示例（Ubuntu 24.04，iproute2 6.1）：

```text
State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
LISTEN 128    128    0.0.0.0:8080        0.0.0.0:*         users:(("java",pid=4321,fd=57))
```

`Recv-Q == Send-Q` 表示 accept 队列已满，新的握手完成连接无法入队。**注意**：LISTEN 状态的 `Recv-Q` 是已完成三次握手、尚未被 `accept()` 的连接数，`Send-Q` 是 `min(somaxconn, listen(backlog))`；不是 SYN 队列（内核 `tcp_diag.c` 中分别取 `sk_ack_backlog` 与 `sk_max_ack_backlog`）。

### 2.6 流量与系统视角

```bash
iftop -i eth0 -n -P -B          # 按连接看实时带宽
sar -n DEV 1 5                  # 网卡吞吐
sar -n EDEV 1 5                 # 网卡错误与丢包
sar -n TCP,ETCP 1 5             # 连接建立、重传
vmstat 1 5                      # r/b 队列、上下文切换、软中断线索
top -H -p "$(pidof java)"       # 线程级 CPU，排除 GC 与热点线程
ip -s -s link show dev eth0
ethtool -S eth0 | grep -Ei 'drop|err|miss|fifo'
```

`ip -s link` 输出（Ubuntu 24.04）：

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    RX:  bytes packets errors dropped  missed   mcast
   8234567890 6123456      0      12       0       0
    TX:  bytes packets errors dropped carrier collsns
   1234567890 1234567      0       0       0       0
```

`RX dropped` 增长要分三种情况：网卡 ring buffer 满（`ethtool -S` 的 `rx_no_buffer`/`rx_missed`）、内核软中断处理不过来（`/proc/net/softnet_stat` 第 2 列）、以及协议栈主动丢弃（如 conntrack 表满、listen 队列满）。

### 2.7 eBPF 与云网络

```bash
# 谁在重传
bpftrace -e 'kprobe:tcp_retransmit_skb { @[comm] = count(); }'

# 每秒新建连接数，按进程
bpftrace -e 'kprobe:tcp_v4_connect { @[comm] = count(); }'

# bcc 工具集：连接级视角
tcpretrans
tcpconnect
tcpaccept
```

云厂商的 VPC 流日志（以 AWS 为例）字段为 `srcaddr dstaddr srcport dstport protocol packets bytes start end action log-status`，`action` 为 `ACCEPT`/`REJECT`，还有 `NODATA`/`SKIPDATA` 表示采样窗口内无数据或丢样本。它能回答「安全组有没有放行」「流量有没有到达 ENI」，但**没有 payload、没有 TCP 状态**，不能替代抓包。

---

## 3. 症状到定位

### 3.1 症状总表

| 症状 | 首查工具 | 第一条命令 | 常见结论 |
| --- | --- | --- | --- |
| 完全连不上 | `getent` + `curl` | `curl -v --connect-timeout 3 URL` | DNS / 端口未监听 / 安全组 / 路由 |
| 连接超时 | `ss` + `tcpdump` | `ss -tn state syn-sent` | SYN 无响应：DROP 规则、中间设备、回程路由 |
| 连接被重置 | `tcpdump` | `tcpdump -nn -v 'tcp[tcpflags] & tcp-rst != 0'` | 无监听、REJECT、进程崩溃、空闲超时 |
| 时快时慢 | `ss -ti` + `nstat` | `ss -ti`、`nstat -az \| grep -i retrans` | 丢包重传、缓冲膨胀、GC、队头阻塞 |
| DNS 偶发慢 | `dig` + `getent` | `dig +stats api.example.com` | 5 秒超时、ndots 放大、UDP 截断、NSS |
| TLS 握手失败 | `openssl s_client` | `openssl s_client -connect host:443 -servername host` | 证书链、协议版本、SNI、时钟 |
| 502 / 504 | 网关日志 | 看 `upstream_response_time`、error log | 上游崩溃/协议错 vs 上游超时 |
| TIME_WAIT 多 | `ss` | `ss -tan state time-wait \| wc -l` | 短连接、主动关闭；多半不是故障 |
| CLOSE_WAIT 多 | `ss` | `ss -tan state close-wait` | 应用未 `close()`，连接泄漏 |
| 端口耗尽 | `ss` + sockstat | `cat /proc/net/sockstat` | 短连接过多、端口范围小 |
| 高负载下超时 | `ss -lnt` | `ss -lnt`、`nstat -az \| grep Listen` | accept 队列溢出 |

### 3.2 完全连不上：先分清 refused 与 timeout

**结论**：`Connection refused` 说明对方回了 RST，链路是通的；`Timeout` 说明包被静默丢弃，怀疑对象立刻变成安全组、路由和中间设备。

```mermaid
flowchart TD
    S[curl 连不上] --> D{getent hosts 能解析吗}
    D -->|否| D1[DNS 排查 见 3.6]
    D -->|是| C{connect 返回什么}
    C -->|Connection refused| R1[收到 RST 查监听与 REJECT 规则]
    C -->|Timeout| T1{对端抓到 SYN 了吗}
    T1 -->|对端抓到 SYN| T2[未回 SYN-ACK 查 SYN 队列与出向防火墙]
    T1 -->|对端没抓到| T3[路径 安全组 路由 中间设备]
    C -->|连上但无响应| A1[应用层 线程池 死锁 下游依赖]
```

```bash
getent hosts api.example.com
ss -lntp | grep ':8080'
curl -v --connect-timeout 3 http://10.0.0.5:8080/health
ip route get 10.0.0.5
iptables -S INPUT
nft list ruleset
```

| 行为 | 客户端表现 | 典型来源 |
| --- | --- | --- |
| 回 RST | `Connection refused`，毫秒级失败 | 目标无监听；`iptables -j REJECT --reject-with tcp-reset`；LB 主动拒绝 |
| 静默 DROP | `Timeout`，SYN 按退避间隔重传 | 云安全组默认 DROP；`iptables -j DROP`；中间设备策略 |
| 回 ICMP 不可达 | `No route to host` / `EHOSTUNREACH` | 防火墙 `REJECT --reject-with icmp-host-prohibited`；路由黑洞 |

### 3.3 连接超时：SYN 去了哪里

**结论**：客户端 `connect()` 卡住，只有三种可能——SYN 没到、SYN-ACK 没回、SYN-ACK 回了但客户端没收到。两端同时抓包，一次就能分辨。

```bash
# 客户端：看处于 SYN-SENT 的连接
ss -tn state syn-sent

# 客户端抓包：默认配置下前几次重传间隔约 1 秒（tcp_syn_linear_timeouts=4）
tcpdump -i any -nn -tttt 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn and host 10.0.0.5'
```

客户端示例（Ubuntu 24.04）：

```text
14:02:11.120341 IP 10.0.1.7.51234 > 10.0.0.5.8080: Flags [S], seq 3912847201, win 64240, options [mss 1460,sackOK,TS val 88123 ecr 0,nop,wscale 7], length 0
14:02:12.128902 IP 10.0.1.7.51234 > 10.0.0.5.8080: Flags [S], seq 3912847201, win 64240, options [mss 1460,sackOK,TS val 89123 ecr 0,nop,wscale 7], length 0
14:02:13.137203 IP 10.0.1.7.51234 > 10.0.0.5.8080: Flags [S], seq 3912847201, win 64240, options [mss 1460,sackOK,TS val 90123 ecr 0,nop,wscale 7], length 0
```

**机制与默认值**：`tcp_syn_retries` 默认 6；`tcp_syn_linear_timeouts` 默认 4，前 4 次重传按线性 1 秒（上例间隔约 1 秒），之后才按 2、4、8 秒指数退避，因此最后一次重传在约 67 秒、`connect()` 最终失败在约 131 秒（旧资料常写 127 秒，是线性超时之前的算法）。Java 的 `Socket.connect()` 不带超时会一直等到内核返回，线程就被挂住两分钟。

**边界**：SYN 超时不等于服务端没收到。若对端抓到了 SYN 却没回 SYN-ACK，要看 SYN 队列是否满（`TcpExtTCPReqQFullDrop`、`TcpExtSyncookiesSent`）和出向防火墙；若对端压根没抓到，问题在去程路径。

### 3.4 连接被重置：RST 是谁发的

**结论**：RST 是「明确拒绝」，不是「丢包」。定位 RST 的关键是看它出现在握手的哪个阶段、以及 TTL 是否与对端一致。

| 阶段 | RST 来源 | 判据 |
| --- | --- | --- |
| SYN 之后立即 RST | 目标端口无监听；REJECT 规则 | 抓包里 SYN 后几毫秒内 RST，且对端 `ss -lnt` 无该端口 |
| SYN-ACK 之后 RST | 客户端不接受该连接（如客户端已放弃） | 少见，客户端侧 `ss` 已无该 socket |
| 请求发出后 RST | 服务端进程崩溃、被 OOM kill；`close()` 时接收缓冲区还有未读数据 | 服务端日志有异常退出；RST 前有数据包 |
| 空闲一段时间后 RST | LB/防火墙空闲超时；NAT 表项过期 | 间隔稳定（如 60s、350s、900s），与业务空闲时长相关 |
| 连接复用后立即 RST | 服务端已关闭旧连接，客户端仍复用 | 客户端连接池未校验存活；服务端 keep-alive 短于客户端 |

```bash
tcpdump -i any -nn -v 'tcp[tcpflags] & tcp-rst != 0'
```

输出里看 `ttl`：同机房对端通常 TTL 64（Linux 默认），经过若干跳会递减；若 RST 的 TTL 明显高于/低于数据包，可能来自中间设备而非主机。

**实践**：连接池必须处理「拿到连接后写失败」——要么请求前做存活探测（有成本），要么对幂等请求重试一次。服务端的 idle timeout 要**大于**客户端连接池的 idle timeout，否则服务端先关、客户端后写，必然撞 RST。

### 3.5 时快时慢

**结论**：把「慢」拆成「建连慢」「首字节慢」「传输慢」三段，再分别归因，比笼统看总耗时有效得多。

| 现象 | 高概率原因 | 验证 |
| --- | --- | --- |
| 建连慢，TTFB 正常 | DNS、TLS、SYN 重传 | `curl -w` 分段；`ss -ti` 看 `rtt` |
| 首字节慢，传输快 | 服务端排队、GC、下游依赖 | 服务端 `Recv-Q` 堆积；应用 trace |
| 传输慢且抖动 | 丢包重传、缓冲膨胀 | `ss -ti` 的 `retrans`、`rtt`；`nstat` |
| 周期性变慢 | 定时任务、连接池打满、GC | 与时间序列对齐 |
| 只有大响应慢 | 窗口/BDP 限制、MTU 黑洞 | `ss -ti` 的 `snd_wnd`、`cwnd`；`ping -M do` |

**缓冲膨胀（bufferbloat）**：发送缓冲区或中间队列过大时，RTT 会先升高、吞吐却不涨。`ss -ti` 上表现为 `cwnd` 很大、`rtt` 持续升高、`delivery_rate` 上不去；`tc -s qdisc` 能看到 backlog 堆积。修法是减小队列（`fq_codel` 默认就在做）或启用 BBR，而不是继续加缓冲区。

**队头阻塞**：HTTP/2 的多路复用共享一条 TCP，任何丢包都会让所有流一起等重传；keep-alive 连接池里一个慢请求占住连接，也会让后续请求排队。判断方法是看并发连接数与 P99 的相关性，而不是只看单请求耗时。

### 3.6 DNS 偶发慢

**结论**：DNS 的「偶发 5 秒」几乎都有固定套路，按下面四类查。

| 现象 | 原因 | 验证与修法 |
| --- | --- | --- |
| 每次失败固定 5 秒 | glibc 默认 `timeout:5`，第一个 nameserver 不可达后等超时再换 | `cat /etc/resolv.conf`；`dig @ns1` 逐个测 |
| 首次解析慢、后续正常 | 缓存未命中 + 递归链路长；容器内无缓存 | 对比 `dig` 两次的 `Query time` |
| 解析外部域名特别慢 | `ndots:5` + 3 个 search 域，单个名字放大成 8 次查询 | `cat /etc/resolv.conf`；`dig +search` 观察 |
| 大响应失败 | UDP 响应超过 EDNS 缓冲（常用 1232）触发 TC，回退 TCP 53 被拦 | `dig +bufsize=512` 复现；`dig +tcp` 验证 |
| 应用慢但 dig 快 | NSS：`/etc/hosts`、systemd-resolved、nscd、sssd；或 AAAA 查询超时 | `getent hosts`、`strace -f -e trace=network` |

```bash
cat /etc/resolv.conf
dig +stats api.example.com | grep -E 'Query time|SERVER'
dig +tcp +short @10.96.0.10 api.example.com
getent hosts api.example.com
```

**机制**：glibc 对每个 nameserver 的默认超时是 5 秒、最多尝试 2 次；`options timeout:2 attempts:1` 这类配置能显著缩短失败路径。Kubernetes 默认注入 `ndots:5` 与三个 search 域，任何点数少于 5 的外部域名都会先按 search 域拼一遍。解析放大不仅慢，还会把 CoreDNS 的 QPS 放大数倍。

### 3.7 TLS 握手失败

| 报错 / 现象 | 常见原因 | 验证命令 |
| --- | --- | --- |
| `unable to get local issuer certificate`（verify error 20） | 服务端没发中间证书 | `openssl s_client -showcerts` 看证书链数量 |
| `certificate has expired` / `not yet valid` | 证书过期；客户端时钟漂移 | `openssl x509 -noout -dates`；`date -u` |
| `wrong version number` | 明文 HTTP 打到了 TLS 端口；代理做了协议转换 | `curl -v`；抓包看首字节是否为 `0x16` |
| `unsupported protocol` / `protocol version` | 客户端/服务端只支持已淘汰的 TLS 版本 | `openssl s_client -tls1_2` 与 `-tls1_3` 对比 |
| `sslv3 alert handshake failure` | 加密套件不匹配、客户端证书缺失 | `openssl s_client -cipher`、`-cert` |
| 证书域名不匹配 | SNI 未传或传错，命中默认虚拟主机 | `-servername` 指定后重试 |
| `no application protocol` | ALPN 协商失败（如强制 h2） | `openssl s_client -alpn h2` |

```bash
openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

**边界**：`openssl s_client` 默认会校验证书链，但只打印结果、不中断握手；加 `-verify_return_error` 才会在校验失败时终止。`-brief` 输出里的 `Verification: OK` 才代表链完整。Java 客户端有自己的 truststore，和系统 CA 不一定一致，「curl 能通、Java 报 PKIX」多半是 truststore 缺根证书。

### 3.8 502 与 504：网关和后端谁的问题

**结论**：502 是「连上了但对话坏了」，504 是「没等到」。两者的分界线是网关有没有拿到合法的上游响应。

```mermaid
flowchart LR
    G[网关返回 5xx] --> S{拿到上游响应了吗}
    S -->|连接失败或响应非法| B[502]
    S -->|等到超时| T[504]
    B --> B1[端口未监听 上游崩溃 协议错 头部非法]
    T --> T1[后端慢 或 网关超时小于后端耗时]
```

```bash
# nginx 错误日志里最典型的两条
grep -E 'upstream' /var/log/nginx/error.log | tail -20
# 502: upstream prematurely closed connection while reading response header
# 504: upstream timed out (110: Connection timed out) while reading response header
```

判定步骤：

1. 网关 access log 的 `upstream_connect_time`、`upstream_response_time`、`upstream_status`；
2. 后端是否收到请求（应用日志、`ss -tn` 的 Recv-Q）；
3. 后端处理耗时是否超过网关超时（nginx `proxy_read_timeout` 默认 60s，Envoy 路由默认 15s，ALB 空闲超时默认 60s）。

若后端日志显示请求在 200ms 内完成，但网关 504，说明**网关到后端这一段**或网关自身排队有问题；若后端根本没有请求日志，看 502 的 connect 失败原因（`Connection refused` 还是 `no live upstreams`）。

### 3.9 大量 TIME_WAIT 与 CLOSE_WAIT

**结论**：TIME_WAIT 是主动关闭方的正常状态，持续 60 秒（`TCP_TIMEWAIT_LEN`），数量大本身不是错误；CLOSE_WAIT 持续增长才是应用 bug。

| 状态 | 谁进入 | 含义 | 处理 |
| --- | --- | --- | --- |
| TIME_WAIT | 主动关闭方 | 等 2MSL，处理旧连接的迟到报文 | 用长连接/连接池；客户端侧可 `tcp_tw_reuse=1`；扩端口范围 |
| CLOSE_WAIT | 被动关闭方 | 收到 FIN 并回 ACK，但应用没 `close()` | 查代码里的连接泄漏、线程池阻塞、响应流未关闭 |

```bash
ss -tan state time-wait | wc -l
ss -tan state close-wait | head
ss -s
cat /proc/net/sockstat
```

`ss -s` 示例（Ubuntu 24.04）：

```text
Total: 812
TCP:   436 (estab 120, closed 316, orphaned 0, timewait 280)

Transport Total     IP        IPv6
RAW       0         0         0
UDP       18        14        4
TCP       436       400       36
INET      454       414        40
FRAG      0         0         0
```

**边界**：`tcp_max_tw_buckets` 是防 DoS 的上限，超过后内核会销毁 TIME_WAIT 并打印 `TCP: time wait bucket table overflow`，可能引入 PAWS 问题。不要为了「好看」把上限调低。

### 3.10 端口耗尽

**结论**：客户端短连接过多时，会用尽 `ip_local_port_range`（默认 32768–60999，共 28232 个端口），表现为 `connect: Cannot assign requested address`。

```bash
cat /proc/net/sockstat
ss -tan state time-wait | wc -l
sysctl net.ipv4.ip_local_port_range
```

粗略上限：若每条连接都进入 TIME_WAIT 60 秒且不能复用，单个「源 IP + 目的 IP:Port」组合每秒最多约 `28232 / 60 ≈ 470` 条新连接。注意四元组里的目的地址不同可以复用同一源端口，所以瓶颈通常是**单个后端 + 单个源 IP**。

修法优先级：长连接/连接池 → 扩大端口范围（避开保留端口）→ 客户端 `tcp_tw_reuse=1`（需时间戳）→ 增加源 IP。不要用 `tcp_tw_recycle`，它已在 Linux 4.12 移除。

### 3.11 高负载下 accept 队列溢出

**结论**：服务端「能握手但请求超时」，先看 `ss -lnt` 的 Recv-Q 是否顶到 Send-Q，以及 `TcpExtListenOverflows` 是否增长。

```bash
ss -lnt
nstat -az | grep -E 'ListenOverflows|ListenDrops|TCPReqQFullDrop|SyncookiesSent'
```

**机制**：`listen(backlog)` 的有效队列长度是 `min(backlog, somaxconn)`。队列满时，内核默认丢弃客户端的最终 ACK 并重传 SYN-ACK（`tcp_abort_on_overflow=0`），客户端认为连接已建立，服务端却还没 `accept()`，第一个请求就会挂到超时。若 `tcp_abort_on_overflow=1`，则直接回 RST，客户端看到连接被重置。

**边界与代价**：调大 `somaxconn` 和 backlog 只能吸收突发，不能提升处理能力；队列越长，故障时的排队延迟越大。真正的修法是提高 `accept()` 速率（多线程/多进程、减少 accept 后的初始化工作）或限流。

---

## 4. 抓包实战

### 4.1 最小命令集

| 目的 | 命令 |
| --- | --- |
| 看某条连接 | `tcpdump -i any -nn -tttt 'host 10.0.0.5 and port 8080'` |
| 落盘供 Wireshark | `tcpdump -i eth0 -nn -s 0 -B 8192 -w /tmp/cap.pcap 'tcp port 443'` |
| 只看 SYN | `tcpdump -i any -nn 'tcp[tcpflags] & (tcp-syn\|tcp-ack) == tcp-syn'` |
| 只看 RST | `tcpdump -i any -nn 'tcp[tcpflags] & tcp-rst != 0'` |
| 看 DNS | `tcpdump -i any -nn -c 20 'udp port 53'` |
| 看大包/分片 | `tcpdump -i any -nn 'greater 1400'` |
| 看 ICMP 不可达 | `tcpdump -i any -nn -v 'icmp[icmptype] == icmp-unreach'` |
| 读回放 | `tcpdump -r /tmp/cap.pcap -nn -tttt -c 20` |

### 4.2 过滤表达式

```bash
# 只匹配 SYN（不含 SYN-ACK）
tcpdump -i any -nn 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn'

# 匹配带 RST 的包
tcpdump -i any -nn 'tcp[tcpflags] & tcp-rst != 0'

# 匹配 HTTP GET 的 payload（0x47455420 = "GET "）
tcpdump -i any -nn -A 'tcp port 80 and tcp[((tcp[12] & 0xf0) >> 2):4] = 0x47455420'

# 只抓入向，降低噪音
tcpdump -i eth0 -nn -Q in -c 100 'tcp port 443'
```

要点：

- `-s 0` 抓完整包（tcpdump 4.99 起默认 snaplen 262144，更老的版本默认 68 字节会截断）；
- `-nn` 不做 DNS 与端口名解析，避免抓包时反向解析拖慢甚至改变现象；
- `-tttt` 打印绝对时间，便于和另一方日志对齐；
- `-B` 调大 ring buffer，`--immediate-mode` 降低延迟但增加系统调用；
- `-i any` 使用 cooked capture（Linux SLL2），**没有以太网头**，`ether host` 之类的过滤会失效；需要链路层信息就指定具体网卡。

### 4.3 在抓包里看握手、重传、零窗口与 RST

正常三次握手（客户端 10.0.1.7 → 服务端 10.0.2.9:443）：

```text
14:02:11.120341 IP 10.0.1.7.51234 > 10.0.2.9.443: Flags [S], seq 3912847201, win 64240, options [mss 1460,sackOK,TS val 88123 ecr 0,nop,wscale 7], length 0
14:02:11.121002 IP 10.0.2.9.443 > 10.0.1.7.51234: Flags [S.], seq 2748102933, ack 3912847202, win 65160, options [mss 1460,sackOK,TS val 55120 ecr 88123,nop,wscale 7], length 0
14:02:11.121088 IP 10.0.1.7.51234 > 10.0.2.9.443: Flags [.], ack 1, win 502, length 0
```

重传与重复 ACK：

```text
14:02:12.331401 IP 10.0.1.7.51234 > 10.0.2.9.443: Flags [P.], seq 1:517, ack 1, win 502, length 516
14:02:12.534882 IP 10.0.2.9.443 > 10.0.1.7.51234: Flags [.], ack 1, win 501, length 0
14:02:12.621773 IP 10.0.1.7.51234 > 10.0.2.9.443: Flags [P.], seq 1:517, ack 1, win 502, length 516
```

最后一行 `seq` 与第一行完全相同，是**重传**；中间只回 `ack 1` 的是**重复 ACK**。通常要连续三个重复 ACK 才触发快速重传，上例只有一次重复 ACK，更可能是 RTO 到期后的重传——这也说明「看到重传」不等于「快速重传」，两者对拥塞窗口的影响不同。

零窗口：

```text
14:02:13.012441 IP 10.0.2.9.443 > 10.0.1.7.51234: Flags [.], ack 517, win 0, length 0
```

`win 0` 表示接收方缓冲区满，发送方必须停下等窗口更新。若持续零窗口，问题在接收端应用不读数据（`ss -tn` 的 Recv-Q 会很大），不是网络。

RST：

```text
14:02:13.104220 IP 10.0.2.9.443 > 10.0.1.7.51234: Flags [R], seq 2748103449, win 0, length 0
```

### 4.4 Wireshark 的关键视图

| 视图 | 路径 | 用途 |
| --- | --- | --- |
| Follow TCP Stream | 右键 → Follow → TCP Stream | 还原应用层对话（明文） |
| Expert Information | Analyze → Expert Information | 一次性列出重传、零窗口、RST、乱序 |
| TCP Stream Graphs | Statistics → TCP Stream Graphs | Time/Sequence（Stevens）、Throughput、RTT、Window Scaling |
| 显示过滤器 | 过滤栏 | `tcp.analysis.retransmission`、`tcp.analysis.zero_window`、`tcp.flags.reset == 1`、`http.response.code >= 500`、`tls.handshake.extensions_server_name` |

命令行等价物：

```bash
tshark -r cap.pcap -Y 'tcp.analysis.retransmission' \
  -T fields -e frame.number -e frame.time_relative -e ip.src -e tcp.seq -e tcp.len

tshark -r cap.pcap -q -z follow,tcp,ascii,0
tshark -r cap.pcap -q -z io,stat,1
```

**Time/Sequence 图**是判断吞吐问题最快的方式：斜率就是吞吐，阶梯状说明窗口受限，锯齿说明丢包后拥塞窗口回落，长时间水平说明应用没写数据或对端零窗口。

### 4.5 抓包的性能与权限边界

| 问题 | 表现 | 处理 |
| --- | --- | --- |
| ring buffer 溢出 | 结束时 `N packets dropped by kernel` | 加 `-B`、加过滤、`-s` 截断、分流到多网卡 |
| offload 误导 | 看到 64KB 的「包」、`bad tcp checksum` | 抓包点在网卡 offload 之前；测试机可 `ethtool -K eth0 tso off gso off gro off` |
| 容器里抓不到 | 只看到本 Pod 流量 | 确认 netns；通常 `CAP_NET_RAW` 足够，某些工具或场景可能还需 `CAP_NET_ADMIN` |
| hostNetwork | 看到节点全部流量，噪音大 | 必须加五元组过滤 |
| veth 双份 | 同一包在 Pod 与宿主机各出现一次 | 正常现象，注意时间戳与方向 |
| 加密 | 只有 TLS 记录层 | 用 `SSLKEYLOGFILE`（仅限自有流量） |

**offload 的机制**：TSO/GSO 让协议栈把大块数据交给网卡分段，tcpdump 在分段前抓，就看到超过 MTU 的「巨包」；校验和由网卡计算，抓包时尚未填充，Wireshark 就报 checksum 错误。这两种都**不是故障**，不要据此判断丢包或损坏。

### 4.6 HTTPS 解密

```bash
export SSLKEYLOGFILE=/tmp/sslkeys.log
curl -sS https://api.example.com/health -o /dev/null
```

然后在 Wireshark 的 Preferences → Protocols → TLS → (Pre)-Master-Secret log filename 选择该文件。Chrome、Firefox、curl（7.61+）都支持 `SSLKEYLOGFILE`。

**边界**：只能解密自己发起、能拿到会话密钥的流量；TLS 1.3 的前向保密使「事后用服务器私钥解密」不可行；生产环境导出密钥日志本身是高风险操作，必须限定在受控终端与自有域名。

---

## 5. TCP 指标解读

### 5.1 `ss -ti` 逐字段

```bash
ss -tin dst 10.0.2.9
```

示例（Ubuntu 24.04，内核 6.8）：

```text
ESTAB 0 0 10.0.1.7:51234 10.0.2.9:443
	 cubic wscale:7,7 rto:204 rtt:0.85/0.02 ato:40 mss:1448 pmtu:1500 rcvmss:1392 advmss:1448
	 cwnd:10 bytes_sent:2841 bytes_acked:2842 bytes_received:0 segs_out:8 segs_in:7
	 data_segs_out:3 data_segs_in:0 send 136.3Mbps lastsnd:4321 lastrcv:4321 lastack:4321
	 pacing_rate 272.6Mbps delivery_rate 62.9Mbps busy:40ms unacked:0 retrans:0/0
	 dsack_dups:0 rcv_space:29200 rcv_ssthresh:29200 minrtt:0.05
```

部分字段（如 `notsent`、`lost`、`snd_wnd`）只在非零时打印。

| 字段 | 含义 | 异常解读 |
| --- | --- | --- |
| `cwnd` | 拥塞窗口（MSS 为单位） | 长期很小且不涨：丢包或受 `snd_wnd` 限制 |
| `ssthresh` | 慢启动阈值 | 频繁下探说明持续丢包 |
| `rtt:a/b` | 平滑 RTT / RTT 方差（毫秒） | RTT 方差大说明排队或链路抖动 |
| `rto` | 重传超时（毫秒） | 远大于 RTT 说明 RTT 估计不稳 |
| `retrans:a/b` | 当前在途重传段 / 连接累计重传段（`retrans_out/total_retrans`） | 累计值持续增长即真实重传 |
| `snd_wnd` | 对端通告的接收窗口 | 很小且 `cwnd` 大：受接收端限制 |
| `rcv_wnd` | 本端通告的接收窗口 | 为 0：应用不读数据 |
| `unacked` | 已发送未确认的段数 | 与 `cwnd` 同时顶满说明在等 ACK |
| `notsent` | 因窗口/拥塞限制未发出的字节 | 持续大于 0 说明发送受限 |
| `lost` | 被判定丢失的段数 | 与重传配合看 |
| `delivery_rate` | 内核估算的实际交付速率 | 远低于 `pacing_rate` 说明链路受限 |
| `minrtt` | 连接内最小 RTT | 与当前 `rtt` 比较可判断排队程度 |
| `busy` | 发送路径忙碌时间 | 用于判断应用是否 app-limited |
| `app_limited` | 是否受应用写入速度限制 | 为 1 时慢在应用，不在网络 |

**关键区分**：`cwnd` 顶满 + `snd_wnd` 很小 = 接收端窗口限制（应用读得慢）；`cwnd` 顶满 + `unacked` 顶满 + 重传增长 = 网络丢包；`cwnd` 很小 + `app_limited=1` = 应用写得慢。

### 5.2 计数器：`nstat` 与 `netstat -s`

```bash
nstat -az | grep -E 'TcpRetransSegs|TcpOutSegs|TcpExtTCPSynRetrans|TcpExtTCPLostRetransmit|TcpExtListenOverflows|TcpExtListenDrops|TcpExtTCPReqQFullDrop|TcpExtSyncookiesSent|TcpExtTCPTimeouts'
```

示例（Ubuntu 24.04）：

```text
TcpOutSegs                     4820134                 0.0
TcpRetransSegs                    1832                 0.0
TcpExtTCPSynRetrans                640                 0.0
TcpExtTCPLostRetransmit              0                 0.0
TcpExtTCPTimeouts                   97                 0.0
TcpExtListenOverflows                0                 0.0
TcpExtListenDrops                    0                 0.0
TcpExtTCPReqQFullDrop                0                 0.0
TcpExtSyncookiesSent                 0                 0.0
```

| 计数器 | 含义 | 异常信号 |
| --- | --- | --- |
| `TcpRetransSegs` | 重传段总数 | 与 `TcpOutSegs` 比值 > 1% 需关注（无线/公网阈值可放宽） |
| `TcpExtTCPSynRetrans` | SYN 重传 | 建连失败、安全组丢包 |
| `TcpExtTCPLostRetransmit` | 重传的包又丢了 | 链路质量差或严重拥塞 |
| `TcpExtTCPTimeouts` | RTO 超时次数 | 尾延迟的重要来源 |
| `TcpExtListenOverflows` | accept 队列溢出 | 服务端 accept 不过来 |
| `TcpExtListenDrops` | listen 相关丢弃总数 | 与 overflow 一起看 |
| `TcpExtTCPReqQFullDrop` | SYN 队列满且未启用 syncookies 导致的丢弃 | `tcp_max_syn_backlog` 不足或 SYN Flood |
| `TcpExtSyncookiesSent` | 发出的 syncookie | 说明 SYN 队列压力大 |

`nstat` 的数值是自启动以来的累计值。**测速率要两次采样相减**：

```bash
nstat -az | grep -E 'TcpRetransSegs|TcpOutSegs' > /tmp/n1
sleep 10
nstat -az | grep -E 'TcpRetransSegs|TcpOutSegs' > /tmp/n2
```

`netstat -s` 仍有人类可读输出，但 net-tools 在新发行版里常需单独安装，优先用 `nstat` 与 `ss -s`：

```text
    12345 times the listen queue of a socket overflowed
    12345 SYNs to LISTEN sockets dropped
```

### 5.3 队列与汇总

| 命令 | 字段 | 语义 |
| --- | --- | --- |
| `ss -lnt` | Recv-Q | LISTEN 时是 accept 队列**当前长度** |
| `ss -lnt` | Send-Q | LISTEN 时是队列**上限**（`min(backlog, somaxconn)`） |
| `ss -tn` | Recv-Q | 已收到但应用未读的字节数 |
| `ss -tn` | Send-Q | 已写入但未被对端确认的字节数 |
| `ss -s` | timewait / orphaned | TIME_WAIT 数量、无主套接字 |

**高级用法**：连接卡住时，在服务端执行 `ss -tnp`。若某连接 `Recv-Q` 持续很大且不下降，说明应用没在读（线程池满、锁等待、GC）；若 `Send-Q` 很大且 `ss -ti` 显示 `unacked` 顶满，说明对端不收或网络丢包。

### 5.4 区分网络丢包与服务端处理慢

**结论**：不要只看一方。两端同时抓包，用「请求到达时间 → 响应离开时间 → 响应到达时间」三段拆分，是唯一能定责的方法。

| 观测 | 结论 |
| --- | --- |
| 客户端发出请求到服务端收到的间隔大 | 去程网络问题 |
| 服务端收到请求到写出响应的间隔大 | 服务端处理慢 |
| 服务端写出响应到客户端收到的间隔大 | 回程网络问题 |
| 两端都显示重传 | 链路丢包 |
| 服务端 `Recv-Q` 堆积、应用 CPU 饱和 | 服务端消费不过来 |
| 服务端 `Send-Q` 堆积、`snd_wnd=0` | 客户端读得慢 |

前提是两端时钟同步（chrony/NTP，误差控制在毫秒级）。没有同步时钟时，改为看**单端内的相对时间**：服务端抓包里「收到请求 → 发出响应」的间隔不需要跨机对时。

案例：接口 P99 从 30ms 涨到 800ms。客户端 `ss -ti` 显示 `retrans:0/12`、`rtt` 从 0.3ms 涨到 40ms；服务端 `ss -tn` 的 `Recv-Q` 正常、应用日志显示处理 5ms。结论是链路排队而非应用；进一步查 `tc -s qdisc` 发现中间设备队列积压，属拥塞而非丢包。

---

## 6. 内核参数与调优

### 6.1 四条原则

1. **先观测再调参**：没有 `nstat`、`ss`、`sar` 的证据，不改参数；
2. **一次只改一个**：参数之间会互相影响（缓冲区、窗口、拥塞控制）；
3. **默认值不是敌人**：现代内核的自动调优（`tcp_moderate_rcvbuf`、窗口缩放）已经覆盖大多数场景；
4. **写清回滚**：用 `/etc/sysctl.d/99-net.conf` 持久化，改完 `sysctl --system`，并记录变更单。

```bash
sysctl net.ipv4.tcp_rmem net.ipv4.tcp_wmem net.core.somaxconn net.ipv4.tcp_max_syn_backlog
sysctl -a | grep -E 'tcp_(rmem|wmem|tw_reuse)|somaxconn'
```

### 6.2 连接建立

| 参数 | 解决什么 | 副作用 | 默认值与查看 |
| --- | --- | --- | --- |
| `net.core.somaxconn` | `listen()` backlog 的上限 | 只吸收突发，不提升处理能力；过长增加排队延迟 | 4096（Linux 5.4 起，之前 128）；`sysctl net.core.somaxconn` |
| `net.ipv4.tcp_max_syn_backlog` | SYN_RECV 队列长度 | 每个 request sock 约 304 字节；过大增加 SYN Flood 风险 | 内核按 ehash 规模推导，常见 4096、最小 128；以 `sysctl` 为准 |
| `net.ipv4.tcp_syncookies` | SYN 队列满时用 cookie 完成握手 | cookie 无法携带全部 SYN 选项，窗口缩放等能力会受限 | 1；`sysctl net.ipv4.tcp_syncookies` |
| `net.ipv4.tcp_fastopen` | 允许 SYN 携带数据（TFO） | 中间设备丢 SYN 数据会退化为普通握手；服务端需单独开启 | 1 表示仅客户端；服务端需 2 或 0x400；`sysctl net.ipv4.tcp_fastopen` |
| `net.ipv4.tcp_abort_on_overflow` | accept 队列满时回 RST 而不是丢 ACK | 让故障更快暴露，但会伤害正常突发流量 | 0；`sysctl net.ipv4.tcp_abort_on_overflow` |

**实践**：Java 服务的 `ServerSocket` 默认 backlog 只有 50，Tomcat `acceptCount` 默认 100，Nginx `listen ... backlog=511`。先把应用 backlog 调到与 `somaxconn` 匹配，再考虑调内核；只调 `somaxconn` 而应用 `listen(50)` 是无效的。

### 6.3 TIME_WAIT 与端口

| 参数 | 解决什么 | 副作用 | 默认值与查看 |
| --- | --- | --- | --- |
| `net.ipv4.tcp_tw_reuse` | 允许新的**出向**连接复用 TIME_WAIT | 需要时间戳；复用依赖 PAWS，极端情况下仍可能收到旧报文 | 2，含义是**仅 loopback 复用**；对外复用需设为 1；`sysctl net.ipv4.tcp_tw_reuse` |
| `net.ipv4.tcp_tw_reuse_delay` | TIME_WAIT 至少存活多久才可复用（毫秒） | 调小会增加旧报文串扰风险 | 较新内核新增（以 `sysctl` 是否存在为准），默认 1000 |
| `net.ipv4.tcp_max_tw_buckets` | TIME_WAIT 套接字总数上限 | 超限直接销毁并打警告，可能破坏 PAWS | 约为 TCP ehash 表项的一半（常见 262144），随内存变化 |
| `net.ipv4.ip_local_port_range` | 客户端临时端口范围 | 与保留端口冲突；过宽不利于排查 | `32768 60999` |
| `net.ipv4.tcp_fin_timeout` | FIN_WAIT_2 超时 | 调小会提前回收半关闭连接 | 60 秒 |

**必须澄清的一个常见错误**：很多资料写「`tcp_tw_reuse=2` 是自动模式，时间戳安全就复用」。按内核文档与 `tcp_twsk_unique()` 源码，`2` 的语义是**只对 loopback 流量启用复用**；非 loopback 的出向连接要复用 TIME_WAIT，必须设为 `1`。这也解释了为什么「默认已经是 2，为什么还有大量 TIME_WAIT」——因为默认并不覆盖公网/内网的非环回连接。

**该不该开**：客户端（尤其是短连接调用方）可以开 `1`，前提是启用 `tcp_timestamps`；服务端通常不需要，服务端更应该用长连接减少 TIME_WAIT 的产生。

### 6.4 缓冲区

| 参数 | 解决什么 | 副作用 | 默认值与查看 |
| --- | --- | --- | --- |
| `net.ipv4.tcp_rmem` | 接收缓冲区 min/default/max，自动调优 | max 过大会导致内存膨胀、bufferbloat | 常见 `4096 131072 6291456`，较新内核 max 可到 32MB；以 `sysctl` 为准 |
| `net.ipv4.tcp_wmem` | 发送缓冲区 min/default/max | 同上 | 常见 `4096 16384 4194304` |
| `net.core.rmem_max` / `wmem_max` | 其他协议与 `SO_RCVBUF` 的上限 | 应用显式 `setsockopt` 会关闭自动调优 | 常见 212992；`sysctl net.core.rmem_max` |
| `net.ipv4.tcp_moderate_rcvbuf` | 接收缓冲区自动调节 | 关闭后窗口固定，通常不应关闭 | 1 |
| `net.ipv4.tcp_notsent_lowat` | 控制未发送字节上限，降低排队延迟 | 可能降低单连接吞吐 | 默认 `UINT_MAX`（不限制）；`sysctl` 查看 |

**机制**：自动调优只在应用**没有**显式设置 `SO_RCVBUF`/`SO_SNDBUF` 时生效。很多框架为了「可控」写死了缓冲区，结果既失去自动调优，又把窗口锁死在小值上——这是「内核参数调了没用」的常见原因。

**边界**：盲目把 `tcp_rmem` 调到几十 MB，会让每个连接占用更多内存，并在高并发下放大排队延迟。只有当 BDP 明显大于默认窗口时才需要调（见 8.4）。

### 6.5 拥塞控制与队列

| 参数 | 解决什么 | 副作用 | 默认值与查看 |
| --- | --- | --- | --- |
| `net.ipv4.tcp_congestion_control` | 选择算法（cubic/bbr 等） | BBR 在浅缓冲链路上可能不公平；需配合 `fq` | 由内核配置决定，常见 `cubic`；`sysctl net.ipv4.tcp_congestion_control` |
| `net.core.default_qdisc` | 默认队列规则 | `fq_codel` 抗 bufferbloat；`pfifo_fast` 简单 | 常见 `fq_codel`；`sysctl net.core.default_qdisc` |
| `net.ipv4.tcp_slow_start_after_idle` | 空闲后是否重置拥塞窗口 | 长连接空闲后重新慢启动，短请求会变慢 | 1（启用重置） |
| `net.ipv4.tcp_mtu_probing` | 探测 MTU，绕过 PMTUD 黑洞 | 探测期吞吐下降 | 0（关闭）；1 为检测到黑洞后启用；`sysctl` 查看 |

拥塞控制算法本身的取舍见 [TCP 拥塞控制](tcp-congestion-control.md)，这里只强调：换 BBR 不是万能药，它解决的是**随机丢包链路上的吞吐**，不解决服务端排队和应用慢。

### 6.6 Keepalive

| 参数 | 含义 | 默认值 |
| --- | --- | --- |
| `net.ipv4.tcp_keepalive_time` | 空闲多久开始探测 | 7200 秒 |
| `net.ipv4.tcp_keepalive_intvl` | 探测间隔 | 75 秒 |
| `net.ipv4.tcp_keepalive_probes` | 探测次数 | 9 |

默认要 2 小时 11 分才发现死连接，对在线服务太慢。**优先在应用层保活与探测**（HTTP keep-alive 复用、WebSocket ping/pong、gRPC keepalive），因为 TCP keepalive 只探测链路，不探测进程是否健康，且需要应用开启 `SO_KEEPALIVE`。内核参数只作为兜底，常见调成 `time=600 intvl=15 probes=3`。

### 6.7 conntrack

| 参数 | 含义 | 默认与查看 |
| --- | --- | --- |
| `net.netfilter.nf_conntrack_max` | 连接跟踪表上限 | 由内存推导：>4GB 常见 262144，>1GB 常见 65536 |
| `net.netfilter.nf_conntrack_buckets` | 哈希桶数 | 默认由内核按内存推导；调大 max 时需评估桶数，否则哈希链变长 |
| `net.netfilter.nf_conntrack_tcp_timeout_established` | ESTABLISHED 表项超时 | 432000 秒（5 天） |
| `net.netfilter.nf_conntrack_tcp_timeout_time_wait` | TIME_WAIT 表项超时 | 120 秒 |
| `net.netfilter.nf_conntrack_tcp_timeout_close_wait` | CLOSE_WAIT 表项超时 | 60 秒 |
| `net.netfilter.nf_conntrack_udp_timeout` | UDP 表项超时 | 30 秒 |

```bash
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
conntrack -C
conntrack -S | head
dmesg -T | grep -i 'nf_conntrack'
```

表满时内核打印 `nf_conntrack: table full, dropping packet`，表现为**随机丢包、新连接超时**，而且 `ss` 看不出异常——这是最容易被误判为「网络抖动」的一类故障。容器节点、NAT 网关、高并发短连接服务要重点监控使用率。

### 6.8 文件描述符

```bash
ulimit -n
cat /proc/$(pidof java)/limits | grep 'open files'
ls /proc/$(pidof java)/fd | wc -l
sysctl fs.file-max
```

`fs.file-max` 是系统级上限，进程级还受 `ulimit -n`（soft/hard）与 systemd 的 `LimitNOFILE` 限制。常见坑：systemd 服务改了 `limits.conf` 却不生效，因为 systemd 不读 PAM 的 limits；要在 unit 里写 `LimitNOFILE=65535`。每个 TCP 连接占一个 fd，连接数上万时必须同步调。

### 6.9 分场景建议

| 场景 | 优先调整 | 不要做 |
| --- | --- | --- |
| 短连接 API 网关 | 应用 backlog 与 `somaxconn` 对齐；客户端 `tcp_tw_reuse=1`；扩端口范围 | 为降 TIME_WAIT 调小 `tcp_fin_timeout` |
| 长连接推送/IM | 应用层心跳；`tcp_wmem` 适度；`tcp_notsent_lowat` 降延迟 | 依赖 2 小时的 TCP keepalive |
| 大文件/跨地域传输 | 按 BDP 调 `tcp_rmem/wmem` max；评估 BBR | 无脑把缓冲区调到几百 MB |
| K8s 节点/NAT 网关 | `nf_conntrack_max`、缩短 established 超时、监控使用率 | 只加 conntrack 不查连接泄漏 |
| 高 PPS 网关 | `netdev_max_backlog`、RPS/RSS、检查软中断 | 只调 socket 参数不看网卡队列 |

---

## 7. 容器与 K8s 场景

### 7.1 数据路径

```mermaid
flowchart LR
    P[Pod eth0] --> V[veth pair]
    V --> B[网桥或 CNI]
    B --> N[iptables 或 IPVS 或 nftables DNAT]
    N --> E[Endpoint Pod]
```

Pod 访问 ClusterIP 时，kube-proxy 在节点上把目的地址 DNAT 成某个 Endpoint。截至 2026 年 11 月，[Kubernetes 1.37 文档](https://kubernetes.io/docs/reference/networking/virtual-ips/)仍默认 `iptables`，同时提供 `ipvs`、`nftables` 模式并说明未来默认切到 `nftables`；升级前应显式固定 `--proxy-mode`，避免代理模式被切换。

```bash
iptables -t nat -S KUBE-SERVICES | head
iptables -t nat -L KUBE-SVC-XXXX -n -v
ipvsadm -Ln
nft list ruleset | head -50
conntrack -L -p tcp --dport 8080 | head
```

**边界**：Service 的 DNAT 会消耗 conntrack；hairpin（Pod 访问自身 Service）和外部流量策略还会叠加 SNAT。一条连接通常对应一条 conntrack 记录，但跨 netns、二次 NAT 的场景要以 `conntrack -C` 实测为准。

### 7.2 Pod 内 DNS 与 ndots

```bash
kubectl exec api-0 -- cat /etc/resolv.conf
```

典型内容：

```text
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

`ndots:5` 意味着任何少于 5 个点的名字都先当相对名，依次拼接 3 个 search 域。`api.stripe.com` 只有 2 个点，于是先查 `api.stripe.com.default.svc.cluster.local`、`...svc.cluster.local`、`...cluster.local`，再查绝对名；每个名字还要 A 与 AAAA 各一次，合计 8 次查询。QPS 高时这会显著放大 CoreDNS 压力与解析延迟。

```bash
kubectl exec api-0 -- dig +search api.stripe.com
kubectl exec api-0 -- dig +short @10.96.0.10 kubernetes.default.svc.cluster.local
kubectl exec api-0 -- getent hosts api.stripe.com
```

应用镜像里通常没有 `dig`，改用 7.5 的临时容器执行。

修法：使用 FQDN（结尾带点）、调小 `dnsConfig.options.ndots`、部署 NodeLocal DNSCache、或让 CoreDNS 就近缓存。改 `ndots` 会影响集群内短名解析，需评估。

### 7.3 NetworkPolicy、hostNetwork 与 sidecar

| 机制 | 现象 | 排查 |
| --- | --- | --- |
| NetworkPolicy | 连接**超时**而不是 refused（策略默认 DROP） | 看 CNI 实现：Calico 查 `iptables-save`，Cilium 查 `cilium monitor` |
| hostNetwork | Pod 用节点网络，端口冲突、可看到节点流量 | `ss -lntp` 在节点上查；Service 不再是必需 |
| sidecar 代理 | 多一次本地转发与 TLS，P99 增加 | 对比注入前后；查 sidecar 日志与 `istioctl proxy-config` |
| Service 无 Endpoint | 连接 refused 或超时 | `kubectl get endpointslice`、就绪探针 |

NetworkPolicy 的丢包发生在 CNI 层，`ss` 与 `nstat` 可能都很正常，只能靠 CNI 的可观测性或两端抓包确认。

### 7.4 节点 conntrack 压力

```bash
conntrack -C
sysctl net.netfilter.nf_conntrack_max
conntrack -S | grep -E 'insert_failed|drop|early_drop'
```

`insert_failed` 增长说明表满或哈希冲突；`drop` 增长说明已经在丢包。K8s 节点上每个 Service 连接、每个 NodePort 连接都要过 conntrack，短连接多时消耗很快。治理顺序：先查连接泄漏（ESTABLISHED 长期不释放）、再缩短不必要的超时、最后才加 `nf_conntrack_max`（同时按比例加 buckets，否则哈希链变长、CPU 升高）。

### 7.5 容器里没有工具怎么办

```bash
# 临时容器：与业务容器共享网络命名空间
kubectl debug -it api-0 --image=nicolaka/netshoot --target=api -- bash

# 节点视角：进入节点的命名空间排查 CNI、conntrack、网卡
kubectl debug node/ip-10-0-1-20 -it --image=nicolaka/netshoot -- bash

# 在节点上进入某个容器 netns（PID 需在节点上查）
nsenter -t 4321 -n -p ss -lntp
```

注意：Pod 内所有容器天然共享网络命名空间，临时容器不需要 `--target` 也能看到同一网络；`--target` 的作用是共享**进程**命名空间，方便用 `nsenter` 或 `ps` 观察目标进程。

---

## 8. 压测与容量

### 8.1 建立网络基线

| 目标 | 工具 | 命令 |
| --- | --- | --- |
| 纯 TCP 吞吐 | iperf3 | `iperf3 -c 10.0.2.9 -t 30 -P 8` |
| 反向吞吐 | iperf3 | `iperf3 -c 10.0.2.9 -t 30 -R` |
| UDP 丢包与抖动 | iperf3 | `iperf3 -c 10.0.2.9 -u -b 200M -t 30` |
| HTTP 吞吐与延迟 | wrk | `wrk -t4 -c200 -d30s --latency http://10.0.2.9:8080/health` |
| 恒定速率压测 | vegeta | `echo "GET http://10.0.2.9:8080/health" \| vegeta attack -rate=500 -duration=30s \| vegeta report` |

压测时必须同时采集：客户端 CPU、服务端 CPU、`ss -s`、`nstat`、网卡利用率，否则无法判断瓶颈在哪一段。

### 8.2 三段瓶颈判定

| 瓶颈 | 表现 | 验证 |
| --- | --- | --- |
| 客户端 | 客户端 CPU 打满、端口耗尽、fd 不足 | `top`、`ss -s`、`/proc/net/sockstat` |
| 网络 | 带宽打满、RTT 升高、重传增加 | `sar -n DEV`、`ss -ti`、`mtr` |
| 服务端 | accept 队列满、应用 CPU 满、`Recv-Q` 堆积 | `ss -lnt`、`nstat`、应用 profile |

单流 iperf3 跑不满带宽时，先算 BDP：如果窗口小于 BDP，加并发流（`-P`）就能跑满，说明是**窗口限制**而不是链路故障。

### 8.3 连接池与长连接

由 Little 定律：`并发数 = QPS × 平均延迟`。QPS 2000、平均延迟 20ms，则平均只需要 40 个并发；但 P99 100ms 时要按尾延迟留余量，池子常取 2~3 倍。

| 模型 | 代价 | 适用 |
| --- | --- | --- |
| 每请求新建连接 | 1 RTT（TCP）+ 1~2 RTT（TLS）+ 端口消耗 | 极低频、跨域 |
| 长连接 + 连接池 | 需处理空闲超时、RST、负载均衡 | 绝大多数内网服务 |
| 多路复用（HTTP/2、gRPC） | 单连接队头阻塞、流控 | 高 QPS、小请求 |

**实践**：连接池的 idle timeout 必须小于链路上所有中间设备（LB、NAT、防火墙）的空闲超时，并且小于服务端的 keep-alive 超时；否则迟早撞上「复用了一个已被对端关闭的连接」。

### 8.4 BDP 与吞吐上限

公式：

```text
BDP（字节） = 带宽（bit/s） ÷ 8 × RTT（秒）
单连接吞吐上限 ≈ 窗口（字节） ÷ RTT（秒）
```

| 场景 | 带宽 | RTT | BDP | 说明 |
| --- | --- | --- | --- | --- |
| 同城 | 10 Gbps | 1 ms | 1.25 MB | 默认窗口即可跑满 |
| 跨可用区 | 1 Gbps | 3 ms | 375 KB | 默认 6MB 上限足够 |
| 跨地域 | 1 Gbps | 30 ms | 3.75 MB | 需较大窗口，单流可跑满 |
| 跨洲 | 1 Gbps | 150 ms | 18.75 MB | 默认窗口不够，单流被限速 |
| 跨洲 | 100 Mbps | 200 ms | 2.5 MB | 100Mbps 下单流需 2.5MB 窗口 |

反例：RTT 30ms、窗口只有 64KB 时，单流上限 `65536 / 0.03 ≈ 2.18 MB/s ≈ 17.5 Mbps`，与带宽无关。这就是「带宽充足但单流慢」的根因。

### 8.5 容量估算

| 指标 | 估算方式 |
| --- | --- |
| 所需并发连接 | `QPS × P99 延迟`，再乘 1.5~2 的安全系数 |
| 新建连接速率 | `QPS / 复用率`；短连接时接近 QPS |
| 端口需求 | 每个后端每秒新建连接数 × TIME_WAIT 60s |
| conntrack 需求 | 节点连接数 × 1.2（含 Service、NodePort 叠加） |
| 带宽 | `QPS × 平均响应字节 × 8`，再乘峰值系数 |

例：QPS 5000、平均响应 20KB、复用率 90%，则带宽约 `5000 × 20KB × 8 = 800 Mbps`，新建连接约 500/s。若全部短连接，单后端 500/s 就接近端口上限（约 470/s），必须改为连接池。

---

## 9. 可观测与告警

### 9.1 黄金指标在网络层的映射

| 黄金指标 | 网络层指标 | 采集 |
| --- | --- | --- |
| 延迟 | 建连耗时、TLS 耗时、TTFB、RTT | `curl -w`、LB 日志、`ss -ti` |
| 错误 | RST 数、5xx、DNS SERVFAIL、重传率 | 网关日志、`nstat`、DNS 日志 |
| 流量 | bytes/s、pps、新建连接/s | `sar -n DEV`、`ss -s` |
| 饱和度 | 网卡利用率、accept 队列、conntrack、fd、端口 | `ip -s link`、`ss -lnt`、conntrack |

### 9.2 eBPF 无侵入观测

| 需求 | 命令 |
| --- | --- |
| 谁在重传 | `bpftrace -e 'kprobe:tcp_retransmit_skb { @[comm] = count(); }'` |
| 新建连接 | `bpftrace -e 'kprobe:tcp_v4_connect { @[comm] = count(); }'` |
| 连接关闭分布 | `bpftrace -e 'tracepoint:sock:inet_sock_set_state /args->newstate == 7/ { @[args->dport] = count(); }'` |
| 连接级重传详情 | `tcpretrans`（bcc） |
| 内核计数 | `perf stat -a -e 'tcp:tcp_retransmit_skb' sleep 10` |

eBPF 的优势是**不停业务、不改代码**，代价是需要 root、内核开启 BTF 与相关 tracepoint，且脚本有开销，生产上要限制采样与时长。

### 9.3 日志里应该记什么

| 字段 | 为什么 |
| --- | --- |
| trace id / request id | 跨服务串联，区分「单个请求慢」与「整体慢」 |
| 上游地址与端口 | 定位具体实例，而不是「后端慢」 |
| `connect_ms`、`tls_ms`、`ttfb_ms`、`total_ms` | 直接对应网络各阶段 |
| 连接是否复用 | 区分建连成本与传输成本 |
| 重试次数与原因 | 识别 RST、超时、5xx |
| 客户端 IP、协议、状态码 | 区分地域/运营商/版本 |

### 9.4 告警规则示例

- `TcpExtListenOverflows` 速率 > 0 持续 1 分钟；
- `nf_conntrack_count / max > 0.8`；
- 网卡利用率 > 80% 持续 5 分钟，或 `rx_dropped` 增长；
- TCP 重传率 > 1% 持续 5 分钟；
- DNS 解析 P99 > 50ms 或 SERVFAIL 比例 > 0.1%；
- TIME_WAIT 数量突增 3 倍且伴随端口分配失败。

告警要带**可执行信息**：哪台机器、哪个进程、哪个五元组、哪条命令能继续查，否则值班只能从头再来。

---

## 10. 边界与常见误区

| 误区 | 为什么错 | 正确做法 |
| --- | --- | --- |
| 抓不到包就是没流量 | offload、命名空间、加密、ring buffer 丢包都会让抓包失真 | 先看 `N packets dropped by kernel`，确认 netns 与网卡 |
| `ping` 通就说明服务正常 | ICMP 与 TCP 是两套策略，端口可能被 DROP | 用 `nc -vz`、`curl` 验证端口 |
| `curl` 通浏览器就一定通 | 代理、PAC、系统 CA、HSTS、CORS 预检、HTTP/2 差异 | 用浏览器开发者工具对比 DNS、TLS、请求头 |
| TIME_WAIT 多就是故障 | 它是正常状态，只有端口耗尽或内存压力才是问题 | 看新建连接速率与端口使用，而非绝对值 |
| 调大缓冲区一定更快 | 超过 BDP 的缓冲只会增加排队延迟 | 按 BDP 计算，配合 `fq_codel` 或 BBR |
| 换 BBR 能解决所有慢 | BBR 只改善丢包链路的吞吐，不解决应用排队 | 先分段定位，再决定是否换算法 |
| `tcp_tw_reuse=2` 会自动复用公网连接 | 内核语义是仅 loopback | 对外复用需设为 1，并确认时间戳开启 |
| 服务端 `Recv-Q` 大就是网络丢包 | 它表示应用没读数据 | 查线程池、GC、锁 |
| 中间跳丢包就是链路故障 | 路由器常对 ICMP 限速 | 看端到端丢包与 TCP 重传 |
| 容器里 `tcpdump` 能看到节点全部流量 | 默认只看本 netns | 用 hostNetwork 或在节点上抓 |
| 公网和内网可以用同一套参数 | MTU、NAT 超时、中间设备、RTT 完全不同 | 分别建立基线，分别调参 |
| 502 一定是后端挂了 | 也可能是协议错误、响应头非法、连接被中间设备重置 | 看网关 error log 的具体原因 |

---

## 11. 高频追问集

**1. 线上接口慢，你怎么排查？**

先拆三段：`curl -w` 看 DNS、TCP、TLS、TTFB 各占多少；再看是单实例还是全部实例。单实例查该实例的 `ss -ti`（重传、RTT、`snd_wnd`）与 `Recv-Q`；全部实例查公共依赖（DNS、LB、下游）与最近变更。最后才两端抓包定责。期望答案要包含「先分段、再分实例、最后抓包」的顺序，而不是直接 `tcpdump`。

**2. TIME_WAIT 太多怎么办？**

先确认是不是问题：只有端口耗尽、`Cannot assign requested address`、或内存压力才算问题。若是客户端短连接导致，优先改连接池/长连接；其次把客户端 `tcp_tw_reuse` 设为 1（注意默认 2 只覆盖 loopback）；再扩 `ip_local_port_range`。不要调小 `tcp_fin_timeout`，更不要用已移除的 `tcp_tw_recycle`。

**3. 怎么证明是网络问题？**

三个证据链：一是两端抓包，用请求到达/响应离开的时间差把延迟分段；二是 `nstat` 的重传、`TcpExtTCPTimeouts` 与 `ss -ti` 的 `retrans` 同步增长；三是排除法——服务端处理耗时、`Recv-Q`、CPU 都正常，而客户端 RTT 升高。只有「客户端慢 + 服务端快 + 重传/ RTT 异常」同时成立，才能说是网络。

**4. K8s 里 DNS 解析慢怎么查？**

先 `cat /etc/resolv.conf` 看 `ndots` 与 search 域；用 `dig +search` 与 `dig +short @coredns` 对比；用 `getent hosts` 验证 NSS 路径；再看 CoreDNS 的 QPS、延迟与错误率，以及节点 conntrack 是否满（UDP 表项被丢会表现为 5 秒超时）。常见修法是 FQDN、NodeLocal DNSCache、调小 ndots。

**5. 502 和 504 的区别？**

502 是网关拿到无效响应或连接失败（上游拒绝、崩溃、响应头非法），504 是网关等上游超时。看 nginx error log 的关键词即可区分：`prematurely closed` 是 502，`upstream timed out` 是 504。再对齐网关超时与后端实际处理时长。

**6. 抓包为什么看不到流量？**

四个原因：抓错网卡或 netns；流量被 offload 合并/校验和未计算导致「看起来不对」；流量是加密的；ring buffer 溢出导致丢包。逐个排除：`-i any`、确认容器网络命名空间、看结束时的 dropped 计数、用 `SSLKEYLOGFILE`。

**7. 连接超时但服务看起来正常？**

服务「正常」通常指进程活着、端口在听。要区分：SYN 是否到达（两端抓包）、SYN 队列是否满（`TcpExtTCPReqQFullDrop`、`SyncookiesSent`）、accept 队列是否满（`ss -lnt` 的 Recv-Q 顶到 Send-Q）、安全组是否放行。进程活着不代表能 accept。

**8. 端口耗尽怎么确认和解决？**

`cat /proc/net/sockstat` 看 `tw` 与 `alloc`，应用报 `Cannot assign requested address`，`ss -tan state time-wait | wc -l` 接近端口范围。解决顺序：长连接/连接池 → 扩端口范围 → 客户端 `tcp_tw_reuse=1` → 多源 IP。计算上限时用「端口数 / TIME_WAIT 时长」。

**9. 调参能解决所有网络问题吗？**

不能。参数只能改变队列、缓冲和超时行为，不能修复路由错误、证书错误、应用连接泄漏、服务端处理慢。调参前必须有计数器证据，调参后要有对比数据；大多数「调了没用」是因为应用写死了 socket 缓冲区或 `listen` backlog。

**10. 如何建立网络基线？**

在正常时段采集：RTT p50/p99、建连与 TLS 耗时、重传率、accept 溢出、conntrack 使用率、网卡利用率与 drops、连接数分布。按机房/可用区/实例类型分组，保留至少两周历史。故障时用同一套查询对比，才能区分异常与常态。

**11. RST 一般从哪里来？**

目标无监听、防火墙 REJECT、服务端进程崩溃或被 OOM kill、`close()` 时还有未读数据、LB/NAT 空闲超时、连接池复用了已关闭连接、`tcp_abort_on_overflow=1`。抓包看 RST 出现在握手后多久、TTL 是否与数据包一致，再结合服务端日志判断。

**12. 为什么 ping 通但端口不通？**

ICMP 与 TCP 由不同策略处理：安全组可能放行 ICMP 却拒绝 443；中间设备可能只拦 TCP；服务可能只监听 127.0.0.1；也可能 SYN 到了但被 `DROP`。用 `nc -vz host port`、`curl`、两端抓包确认，不能拿 ping 当端口探活。

---

## 12. 参考资料

- man 手册：`tcpdump(8)`、`pcap-filter(7)`、`ss(8)`、`ip(8)`、`tc(8)`、`iptables(8)`、`nft(8)`、`conntrack(8)`、`ethtool(8)`、`sysctl(8)`、`sysctl.d(5)`、`dig(1)`、`curl(1)`、`openssl-s_client(1)`、`iperf3(1)`、`wrk(1)`
- 内核文档：[IP Sysctl](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)、[net.core sysctl](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/net.html)、[IP Sysctl 源码](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.rst)
- 内核源码：`net/ipv4/tcp_diag.c`（LISTEN 队列语义）、`net/ipv4/tcp_ipv4.c`（`tcp_twsk_unique`）、`net/netfilter/nf_conntrack_core.c`（conntrack 默认值）、`include/uapi/linux/tcp.h`（`tcp_info`）
- Wireshark 文档：[Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)、[Display Filter Reference](https://www.wireshark.org/docs/dfref/)
- Kubernetes 文档：[Virtual IPs and Service Proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)、[DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- AWS 文档：[VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- 相关专题：[TCP 三次握手与状态机](tcp-handshake-and-state-machine.md)、[TCP 可靠传输与流量控制](tcp-reliability-and-flow-control.md)、[TCP 拥塞控制](tcp-congestion-control.md)、[HTTPS 与 TLS](https-and-tls.md)、[DNS、CDN 与负载均衡](dns-cdn-and-load-balancing.md)

---

## 13. 附：一页速记

| 问题 | 一句话答案 |
| --- | --- |
| 排查顺序 | 应用 → DNS → TLS → TCP → IP/链路；先看计数器再抓包 |
| 三个范围问题 | 全量还是部分、持续还是间歇、单机还是多机房 |
| refused vs timeout | refused = 收到 RST，链路通；timeout = 被 DROP，查安全组/路由 |
| 超时的三种可能 | SYN 没到、SYN-ACK 没回、SYN-ACK 回了但没收到 |
| 抓包四坑 | offload、netns、加密、ring buffer 丢包 |
| LISTEN 的 Recv-Q/Send-Q | accept 队列当前长度 / 上限，不是 SYN 队列 |
| `ss -ti` 三看 | `cwnd`+`snd_wnd` 看窗口、`retrans` 看丢包、`app_limited` 看应用 |
| 网络丢包 vs 服务端慢 | 两端抓包拆「去程 / 处理 / 回程」三段 |
| TIME_WAIT | 主动关闭方正常状态，60 秒；只有端口耗尽才是问题 |
| `tcp_tw_reuse=2` | 只对 loopback 复用；对外要设 1 |
| accept 队列满 | `ss -lnt` Recv-Q 顶到 Send-Q，`TcpExtListenOverflows` 增长 |
| conntrack 表满 | 随机丢包、`ss` 看不出来，查 `nf_conntrack_count` 与 dmesg |
| 502 vs 504 | 502 对话坏了，504 没等到 |
| BDP | 带宽 ÷ 8 × RTT；单流吞吐 ≤ 窗口 ÷ RTT |
| 容器排查 | 临时容器共享 netns，节点排查用 `nsenter` 或 `kubectl debug node` |
| 调参前提 | 有基线、有计数器证据、一次一个、可回滚 |
