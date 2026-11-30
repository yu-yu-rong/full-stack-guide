# DNS、CDN 与负载均衡：域名如何找到最近的服务器

> 一句话概括：从用户输入域名到请求落到某台后端，中间要穿过「递归解析 → 权威应答 → 就近调度 → 负载均衡」四道关卡；只有理解每一关的缓存、失效与故障模式，才能解释「为什么改了 DNS 还有用户访问旧 IP」「为什么 CDN 命中率 99% 源站还是被打满」这类线上问题。

预计阅读时间：大约 70 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

本文以 RFC 1034/1035（域名系统基础）、RFC 2308（负缓存）、RFC 6891（EDNS(0)）、RFC 8484（DoH）、RFC 7858（DoT）、RFC 9250（DoQ）以及 2026 年 11 月主流 CDN 与负载均衡实践为基线。文中 `dig` 与 `curl` 输出采集自 macOS arm64（Darwin 25.3.0）+ BIND dig 9.10.6，出口经企业内网递归解析器；不同网络下的 IP、TTL、`cf-ray` 节点都会不同，结论以机制为准。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 校招 | 1.1~1.3、2.1、3.1、5.1、6.1、第 9 章 | 一次解析经过谁、常见记录类型、四层与七层的区别 |
| 中级 / 业务开发 | 1.4~1.5、2.2~2.4、3.2~3.5、5.2~5.4、6.3~6.7 | TTL 与发布、CDN 缓存键、健康检查与会话保持 |
| 高级 / 面试冲刺 | 3.6、第 4 章、5.7、6.8、第 7 章、8.2 | 故障模型、DNSSEC 与加密 DNS、Anycast、切流代价 |
| 资深 / 架构选型 | 5.5、6.1、6.9、7.3~7.5 | 调度方式取舍、L4/L7 边界、多云容灾的 RTO 账本 |

目录：

1. 域名空间与解析体系
2. 记录类型、报文与 EDNS
3. 缓存、TTL 与一致性
4. 安全与隐私：劫持、DNSSEC 与加密 DNS
5. CDN：把内容搬到离用户更近的地方
6. 负载均衡：四层与七层
7. 边界与选型
8. 实践：命令、排查与验证
9. 高频追问集
10. 参考资料

---

## 1. 域名空间与解析体系

### 1.1 一句话结论

**结论**：DNS 是一个**层级委派、分布式权威、以缓存为主要性能手段**的命名系统。一次解析被切成两段：客户端到递归解析器是**递归查询**，递归解析器到根/TLD/权威是**迭代查询**。把这两段混为一谈，是大多数 DNS 面试翻车的起点。

### 1.2 五个角色

| 角色 | 典型实体 | 职责 | 是否缓存 |
| --- | --- | --- | --- |
| 存根解析器 stub | 操作系统 `getaddrinfo`、libc、Go net | 读 hosts、拼查询、把活交给递归器 | 依赖 OS，通常有 |
| 递归解析器 recursive | ISP DNS、`8.8.8.8`、`1.1.1.1`、企业 DNS | 代跑腿、缓存、DNSSEC 校验、ECS | 是，核心 |
| 根服务器 root | `a.root-servers.net` ~ `m.root-servers.net` | 只返回 TLD 的 NS 与 DS | 不缓存业务数据 |
| 顶级域 TLD | `.com` 由 Verisign 运营 | 返回二级域的 NS 与 DS | 不缓存业务数据 |
| 权威服务器 authoritative | Cloudflare、Route 53、自建 BIND | 返回本 zone 的最终记录，带 AA 位 | 不缓存，是数据源 |

根服务器只有 13 个**逻辑标识**，靠 Anycast 在全球部署了大量实例，所以「根服务器只有 13 台机器」是常见误解。

### 1.3 递归查询与迭代查询：谁替谁跑腿

| 维度 | 递归查询 | 迭代查询 |
| --- | --- | --- |
| 发起方期望 | 直接拿到最终答案 | 拿到「下一步问谁」的线索 |
| 报文标志 | `RD=1`（Recursion Desired） | `RD=0` |
| 工作量承担者 | 被问的递归解析器 | 发起方自己 |
| 典型链路 | stub → 递归解析器 | 递归解析器 → 根 → TLD → 权威 |
| 响应标志 | `RA=1` 表示对方支持递归 | 权威响应带 `AA=1` |

三个必须澄清的误解：

1. **「客户端向根服务器做迭代查询」是错的。** 客户端通常只知道本机配置的递归解析器地址，根本不会直接联系根。
2. **「递归解析器对权威服务器也是递归」是错的。** 纯权威服务器只回答自己 zone 内的数据；zone 外的名字通常直接返回 REFUSED，只有落在它持有的委派点下才返回 referral。它不替人跑腿，只有显式配置 forwarder 时才会出现「递归的递归」。
3. **「迭代一定比递归慢」不成立。** 递归解析器有缓存，命中时一次往返就返回；迭代只是它未命中时的内部工作方式。

`RD` 位在响应里会原样回显，`RA` 表示「我这台服务器愿意替你递归」。企业内网常见的配置是：终端只允许问内部递归器，递归器再按域名做条件转发或走根。

### 1.4 完整解析流程

```mermaid
sequenceDiagram
    autonumber
    participant App as 应用与 stub
    participant Host as 本机 hosts 与缓存
    participant Rec as 递归解析器
    participant Root as 根服务器
    participant Tld as com TLD 服务器
    participant Auth as example.com 权威服务器
    App->>Host: getaddrinfo www.example.com
    Host-->>App: 未命中 转交 DNS
    App->>Rec: 查询 A 记录 RD=1
    Rec->>Root: 查询 www.example.com A RD=0
    Root-->>Rec: 返回 com 的 NS 与 glue
    Rec->>Tld: 查询 www.example.com A RD=0
    Tld-->>Rec: 返回 example.com 的 NS 与 glue
    Rec->>Auth: 查询 www.example.com A RD=0
    Auth-->>Rec: 返回 A 记录与 TTL
    Rec-->>App: 返回答案 剩余 TTL
```

几个容易忽略的细节：

- **referral 不是答案。** 根返回的是 `AUTHORITY: com. NS ...` 加 `ADDITIONAL: a.gtld-servers.net A ...`。后者叫 **glue 记录**：当 NS 名字本身落在被委派的 zone 内时，必须由父区提供地址，否则会形成「找 NS 要先找 NS」的死循环。
- **bailiwick 检查。** 递归器只接受「属于当前委派层级」的记录作为线索，防止权威服务器塞入无关域的伪造记录，这是缓存投毒的第一道防线。
- **QNAME minimization（RFC 9156）。** 现代递归器不会把完整域名一次性告诉根，而是逐级问 `com.`、`example.com.`、`www.example.com.`，减少隐私泄露。
- **缓存逐级生效。** 任何一级命中都不会继续往下走；这也是「为什么有的用户很快、有的很慢」的根源。

### 1.5 本机解析顺序：hosts、nsswitch 与 systemd-resolved

应用调 `getaddrinfo` 后，Linux 的典型顺序是：

1. 应用或运行时自己的缓存（JVM、Go、浏览器各有实现）；
2. `/etc/nsswitch.conf` 中 `hosts:` 的第一个源，通常是 `files`，即 `/etc/hosts`；
3. `dns` 或 `resolve`：glibc 直接查 `/etc/resolv.conf` 的 nameserver，或交给 `systemd-resolved` 的 stub；
4. `systemd-resolved` 监听 `127.0.0.53:53`，先查自己的缓存，再向上游递归器查询，最后才走 LLMNR/mDNS。

一个真实的 macOS 环境可以说明「配置文件不等于实际行为」：

```text
$ cat /etc/resolv.conf
#
# macOS Notice
#
# This file is not consulted for DNS hostname resolution, address
# resolution, or the DNS query routing mechanism used by most
# processes on this system.
#
# To view the DNS configuration used by this system, use:
#   scutil --dns
nameserver 10.131.24.3
nameserver 10.131.24.2

$ scutil --dns | sed -n '1,10p'
resolver #1
  search domain[0] : <企业内网域，已脱敏>
  nameserver[0] : 10.131.24.3
  nameserver[1] : 10.131.24.2
  if_index : 12 (en0)
  flags    : Request A records
```

macOS 用 `mDNSResponder` 统一管理解析，`/etc/resolv.conf` 只是给兼容工具看的快照；真正的配置要用 `scutil --dns` 查，而且存在按域名分流的 scoped resolver（`order` 越小优先级越高）。Linux 上用 `resolvectl status`、`resolvectl query`。

还有两个工程细节：

- **`/etc/hosts` 只支持精确名字和别名，不支持通配符，也没有 TTL**，改了要等应用重读或重启。
- **search domain 与 `ndots`。** glibc 默认 `ndots:5`，Kubernetes Pod 里也是 5。查询 `api` 这种不带点的名字时，会先尝试 `api.<ns>.svc.cluster.local` 等一长串后缀，全部失败才查 `api.`，这是 K8s 内「DNS 解析慢」的经典原因。

---

## 2. 记录类型、报文与 EDNS

### 2.1 记录类型与易错点

| 类型 | 用途 | 易错点 |
| --- | --- | --- |
| `A` | 域名 → IPv4 | 多条 A 记录是「多值」而非主备，客户端可能只用第一个 |
| `AAAA` | 域名 → IPv6 | 只有 AAAA 没有 A 时，纯 IPv4 客户端直接失败 |
| `CNAME` | 别名，指向另一个名字 | 不能与其它记录共存；不能放在 apex；每跳都增加一次查询 |
| `NS` | 委派某个 zone 给哪些权威服务器 | 子域 NS 必须配 glue，否则解析出现循环依赖 |
| `MX` | 邮件路由，数值越小优先级越高 | 目标必须是主机名，不能是 IP；目标不应是 CNAME |
| `TXT` | SPF、DKIM、DMARC、域名验证 | 单字符串最长 255 字节，超长要拆成多个字符串；SPF 有 10 次查询上限 |
| `SRV` | 服务发现，带优先级/权重/端口 | 名字格式固定为 `_service._proto.name`，客户端支持度不一 |
| `CAA` | 限制哪些 CA 可为该域签发证书 | CA 必须检查；`issuewild` 单独控制泛域名 |
| `PTR` | 反向解析，IP → 域名 | 在 `in-addr.arpa` / `ip6.arpa` 下，按网段反向委派，常被遗漏 |
| `SOA` | zone 元信息与负缓存 TTL | `MINIMUM` 不是「最小 TTL」，而是负缓存上限，见 3.3 |
| `SVCB` / `HTTPS` | 服务参数：ALPN、端口、IPv4 hint、ECH | RFC 9460；ECH 配置通过 `ech=` 参数下发 |

一个真实的多记录响应：

```text
$ dig gmail.com MX +noall +answer
gmail.com.  1088  IN  MX  5 gmail-smtp-in.l.google.com.
gmail.com.  1088  IN  MX  30 alt3.gmail-smtp-in.l.google.com.
gmail.com.  1088  IN  MX  40 alt4.gmail-smtp-in.l.google.com.

$ dig google.com CAA +noall +answer
google.com.  3219  IN  CAA  0 issue "pki.goog"

$ dig -x 8.8.8.8 +noall +answer
8.8.8.8.in-addr.arpa.  2394  IN  PTR  dns.google.
```

### 2.2 CNAME 的三个坑

**结论**：CNAME 是「别名」，不是「重定向」，它的限制来自 DNS 协议本身而不是厂商实现。

- **apex 冲突。** 一个名字如果是 CNAME，就不能再有任何其它类型的记录（RFC 1034）。而 zone apex 必须有 `SOA` 和 `NS`，所以 `example.com` 不能直接 CNAME 到 CDN。业界的绕法有三类：厂商私有的 `ALIAS`/`ANAME` 记录、权威侧做 CNAME flattening（把目标 A/AAAA 直接合成到 apex）、以及把业务放到 `www` 子域。
- **链路过长。** 每多一跳 CNAME 就多一次解析往返，部分递归器对链长有限制（常见 8~16 跳），配置错误还可能成环。CDN 场景常见 `www.example.com → example.com.cdn.net → node.cdn.net`，链越短越好。
- **TTL 逐跳独立。** `www` 的 CNAME TTL 与目标 A 的 TTL 分别缓存，所以「改目标 IP」和「改别名」是两次不同节奏的生效。

真实输出：

```text
$ dig www.github.com A +noall +answer
www.github.com.  3532  IN  CNAME  github.com.
github.com.       93   IN  A      20.205.243.166
```

这里看到的 `3532` 和 `93` 是各自缓存后的剩余 TTL，不是 zone 里配置的原始值。

### 2.3 DNS 报文结构与 `dig +trace` 逐段解读

DNS 报文头固定 12 字节：

| 字段 | 位数 | 含义 |
| --- | --- | --- |
| ID | 16 | 事务 ID，用于匹配请求与响应，也是投毒攻击的猜测目标 |
| QR | 1 | 0 查询，1 响应 |
| Opcode | 4 | 0 标准查询，5 动态更新 |
| AA | 1 | 权威应答 |
| TC | 1 | 响应被截断，需改用 TCP |
| RD | 1 | 期望递归 |
| RA | 1 | 服务器支持递归 |
| Z / AD / CD | 3 | 保留位；实际用作 AD（已验证）与 CD（禁用校验） |
| RCODE | 4 | 0 NOERROR、2 SERVFAIL、3 NXDOMAIN、5 REFUSED |
| QD/AN/NS/AR | 各 16 | 四个 section 的记录数 |

四个 section 分别是 Question（问题）、Answer（答案）、Authority（权威/否定信息）、Additional（附加，如 glue 和 OPT）。域名采用长度前缀的 label 编码，单 label 最长 63 字节，全名最长 255 字节，报文里用 `0xC0` 指针做名字压缩。

本地递归器的一次应答：

```text
$ dig example.com A +noall +answer +comments
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 30827
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; ANSWER SECTION:
example.com.  69   IN  A  172.66.147.243
example.com.  69   IN  A  104.20.23.154
```

`qr rd ra` 表示这是响应、客户端期望递归、服务器支持递归；`ADDITIONAL: 1` 就是那条 OPT 伪记录。没有 `aa`，因为答案来自缓存而不是权威。

再看一次从根开始的完整迭代（有删节）：

```text
$ dig +trace www.example.com A
.            3600000  IN  NS  L.ROOT-SERVERS.NET.
...
;; Received 239 bytes from 10.131.24.3#53(10.131.24.3) in 28 ms

com.         172800   IN  NS  a.gtld-servers.net.
...
com.         86400    IN  DS  19718 13 2 8ACBB0CD...71D7805A
com.         86400    IN  RRSIG  DS 8 1 86400 20261213050000 20261130040000 8763 . ...
;; Received 1175 bytes from 199.7.83.42#53(L.ROOT-SERVERS.NET) in 72 ms

example.com. 172800   IN  NS  hera.ns.cloudflare.com.
example.com. 172800   IN  NS  elliott.ns.cloudflare.com.
example.com. 86400    IN  DS  2371 13 2 C988EC42...C83D245A
example.com. 86400    IN  RRSIG  DS 13 2 86400 20261207013712 20261130002712 65344 com. ...
;; Received 510 bytes from 192.5.6.30#53(a.gtld-servers.net) in 304 ms

www.example.com. 300  IN  A     104.20.23.154
www.example.com. 300  IN  A     172.66.147.243
www.example.com. 300  IN  RRSIG A 13 3 300 20261201095334 20261129075334 34505 example.com. ...
;; Received 183 bytes from 172.64.35.228#53(elliott.ns.cloudflare.com) in 70 ms
```

逐段读：

| 跳 | 谁回答 | 返回了什么 | 教学点 |
| --- | --- | --- | --- |
| 1 | 本机递归器 `10.131.24.3` | 13 个根 NS | dig 9.10 的 `+trace` 先用系统解析器取根提示，之后才直连权威 |
| 2 | `L.ROOT-SERVERS.NET` | `com` 的 NS、DS、RRSIG | 根不返回最终答案，只做委派；响应 1175 字节，已超过 512 |
| 3 | `a.gtld-servers.net` | `example.com` 的 NS、DS、RRSIG | TLD 同样只委派；DS 是 DNSSEC 信任链的挂接点 |
| 4 | Cloudflare 权威 | A 与 RRSIG | 最终答案来自权威，TTL 300 |

注意第 2 跳的 **1175 字节**：如果不用 EDNS，UDP 上限只有 512 字节，这个响应会被截断并置 `TC=1`，客户端必须改用 TCP 重查。这就是 2.4 要讲的机制。

### 2.4 EDNS(0)、512 字节与 TCP 回退

**结论**：经典 DNS 的 UDP 载荷上限是 512 字节；EDNS(0) 通过 Additional 区里的 OPT 伪记录把上限协商到更大值，避免「截断 → TCP 重试」带来的额外往返。

OPT 伪记录的字段被复用得很巧妙：

| OPT 字段 | 普通 RR 含义 | EDNS 含义 |
| --- | --- | --- |
| NAME | 所有者名 | 必须是根 `.` |
| TYPE | 记录类型 | 41，表示 OPT |
| CLASS | 类 | 请求方声明的 UDP 载荷大小 |
| TTL | 缓存时间 | 扩展 RCODE、版本号、标志位（DO 表示要 DNSSEC 记录） |
| RDATA | 数据 | 各种 EDNS option |

工程上记住三个数：

| 数值 | 来源 | 说明 |
| --- | --- | --- |
| 512 | RFC 1035 | 不支持 EDNS 时的硬上限 |
| 1232 | DNS Flag Day 2020 推荐 | IPv6 最小 MTU 1280 − 40 字节 IPv6 头 − 8 字节 UDP 头，避免分片 |
| 4096 | 常见实现默认 | 能减少截断，但在 MTU 黑洞链路上容易丢包 |

真实差异：

```text
# 本机递归器通告 1232
; EDNS: version: 0, flags:; udp: 1232

# 直接问 8.8.8.8，响应里的 OPT 通告 512
$ dig @8.8.8.8 example.com A +noall +comments
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
; EDNS: version: 0, flags:; udp: 512
```

这说明 EDNS 缓冲区是**逐响应协商**的，不能假设对端一定给你 4096。排查时常用 `dig +bufsize=1232`、`dig +tcp`、`dig +ignore`（忽略 TC 强行看 UDP 内容）。

常见 EDNS option：

| Option | RFC | 用途 |
| --- | --- | --- |
| ECS | RFC 7871 | 携带客户端子网，让权威做更精确的就近调度 |
| Cookie | RFC 7873 | 抗伪造与轻量认证，缓解投毒 |
| NSID | RFC 5001 | 让解析器自报实例 ID，便于定位是哪台服务器 |
| EDE | RFC 8914 | 扩展错误码，DNSSEC 校验失败时能说明原因 |
| Padding | RFC 7830 | 补齐报文长度，降低加密 DNS 的流量分析价值 |

---

## 3. 缓存、TTL 与一致性

### 3.1 一句话结论

**结论**：TTL 是权威服务器给出的「最多可缓存多久」，但实际缓存时长由沿途每一级各自决定：可能被缩短（解析器设上限）、被忽略（浏览器自有策略）、被延长（客户端不遵守），所以 DNS 从来不是强一致系统，只是一个「最终会收敛」的系统。

### 3.2 缓存分布在哪些层

| 层级 | 位置 | 行为 | 怎么绕过 |
| --- | --- | --- | --- |
| 浏览器 | Chrome/Firefox 内部 host cache | 约 1 分钟量级，不完全按 TTL | 清缓存、隐私窗口、换域名 |
| 运行时 | JVM `InetAddress`、Go resolver | JVM 多数发行版正缓存 30 秒、负缓存 10 秒，可配置 | `networkaddress.cache.ttl` |
| 操作系统 | macOS mDNSResponder、Linux systemd-resolved | 遵循 TTL，带本地缓存 | `dscacheutil -flushcache`、`resolvectl flush-caches` |
| 递归解析器 | ISP、公共 DNS、企业 DNS | 遵循 TTL，常设最小/最大 TTL 夹逼 | 换 resolver 对比 |
| 权威服务器 | 不缓存 | 数据源头 | `dig @ns1` 直查 |

线上「改了记录但不生效」，九成要先问：改的是权威吗？递归器缓存过期了吗？客户端运行时是不是自己缓存了？

### 3.3 TTL 到期与负缓存

否定答案也会被缓存，否则一个不存在的域名会把权威打穿。RFC 2308 规定：负缓存 TTL 取 **SOA 记录自身的 TTL 与 SOA.MINIMUM 的较小值**。

真实的两类否定响应：

```text
# NODATA：名字存在，但没有 A 记录
$ dig nonexistent-abcxyz-123.example.com A
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 63290
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
nonexistent-abcxyz-123.example.com. 60 IN SOA elliott.ns.cloudflare.com. dns.cloudflare.com. (
        2421050422 10000 2400 604800 1800 )

# NXDOMAIN：整个名字不存在
$ dig no-such-domain-xyz-987654.com A
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 64419
com. 60 IN SOA a.gtld-servers.net. nstld.verisign-grs.com. (
        1796028808 1800 900 604800 900 )
```

第一条的 SOA TTL 是 60、MINIMUM 是 1800，负缓存 60 秒；第二条 SOA TTL 60、MINIMUM 900，同样缓存 60 秒。**看到 SOA 的最后一个数字不要直接当 TTL 用**，要取两者较小值。

SOA 各字段的含义：

| 字段 | 示例 | 含义 |
| --- | --- | --- |
| MNAME | `elliott.ns.cloudflare.com.` | 主权威服务器 |
| RNAME | `dns.cloudflare.com.` | 管理员邮箱，第一个点代表 `@` |
| SERIAL | `2421050422` | 区文件版本号，从库靠它判断是否更新 |
| REFRESH | `10000` | 从库刷新间隔 |
| RETRY | `2400` | 刷新失败重试间隔 |
| EXPIRE | `604800` | 从库多久没刷新就停止服务 |
| MINIMUM | `1800` | 负缓存上限，不是最小 TTL |

还有一个现象值得注意：同一分钟内多次查询 `example.com`，看到的 TTL 可能是 `69`、`244`、`19`。这不是 TTL 乱跳，而是**你看到的是上游缓存里的剩余值**：企业递归器往往是多实例集群，不同实例的缓存年龄不同；CDN 权威也会按节点返回不同值。判断「TTL 配了多少」应该直接问权威：

```bash
dig @hera.ns.cloudflare.com example.com A +noall +answer
```

### 3.4 缓存投毒

**结论**：投毒的本质是让递归器接受一条「不属于它所问委派链」的伪造记录；防御的核心是提高伪造难度（熵）和限制接受范围（bailiwick）。

经典攻击面是：事务 ID 16 位 + 源端口 16 位 + 问题名。2008 年的 Kaminsky 攻击通过大量随机子域查询制造竞争窗口，把「猜中一次」的概率放大到可操作。对应的防御演进：

| 防御 | 机制 | 现状 |
| --- | --- | --- |
| 源端口随机化 | 让攻击者多猜 16 位 | 默认开启，基础要求 |
| 0x20 编码 | 问题名大小写随机，响应必须原样回显 | 部分解析器支持 |
| DNS Cookie | RFC 7873，校验对端确实收到过请求 | 主流解析器支持 |
| bailiwick 检查 | 只接受当前委派层级内的记录 | 递归器必备 |
| DNSSEC | 密码学签名，伪造无法通过校验 | 见第 4 章 |

需要区分三个概念：**缓存投毒**是污染递归器缓存；**DNS 劫持**是链路中间人直接改写响应；**域名劫持**是注册商或 NS 被攻破，从源头换掉委派。三者的排查手段不同，但用户看到的现象都是「解析到了错的 IP」。

### 3.5 切换 IP 时 TTL 的工程影响

**结论**：DNS 切换不是「改完就生效」，而是「等所有缓存过期」。发布前提前降 TTL，是唯一能把切换窗口压到可控范围的手段。

一个可执行的切换剧本：

| 时间 | 动作 | 目的 |
| --- | --- | --- |
| T−2×旧 TTL | 把记录 TTL 从 3600 降到 60 | 让旧的长 TTL 缓存自然过期 |
| T−旧 TTL | 确认全网权威都返回新 TTL | 避免个别 NS 没同步 |
| T0 | 切到新 IP，新旧 IP 同时保留一段时间 | 双写过渡，防单点 |
| T0+5min | 观察新 IP 的 QPS、错误率、延迟 | 确认流量真的切过来 |
| T0+旧 TTL | 下线旧 IP | 必须等满一个旧 TTL，否则仍有用户打旧地址 |
| T+24h | TTL 恢复 300 或 3600 | 降低查询量 |

几个必须提前想到的坑：

- **递归器有最小 TTL 夹逼。** 你设 30 秒，某些 ISP 可能按 300 秒缓存，切换窗口随之拉长。
- **客户端有自己的缓存。** JVM、浏览器、HTTP 连接池都可能继续用旧 IP；长连接不断，DNS 改了也没用，需要应用侧设置连接最大存活时间或主动摘流。
- **负缓存会挡住新名字。** 如果新域名此前被查过且不存在，NXDOMAIN 可能还被缓存着，要等负 TTL 过期。
- **旧 IP 不能立刻关。** 至少保留「旧 TTL + 监控确认」的时长，并让旧集群继续服务，否则会看到一批无法归因的失败。

### 3.6 DNS 预取与连接复用

浏览器提供三档提示，代价依次上升：

| 指令 | 做什么 | 代价 | 适用 |
| --- | --- | --- | --- |
| `dns-prefetch` | 只做 DNS 解析 | 一次查询，可能泄露即将访问的域 | 第三方关键域 |
| `preconnect` | DNS + TCP + TLS 握手 | 占用连接与套接字 | 首屏必用的跨域资源 |
| `preload` | 预取具体资源 | 带宽与优先级竞争 | 关键字体、首图 |

```html
<link rel="dns-prefetch" href="//cdn.example.com">
<link rel="preconnect" href="https://api.example.com" crossorigin>
```

边界：`dns-prefetch` 对已经复用的 HTTP/2 连接没有收益；页面有几十个第三方域时全部预取反而增加开销。另外，DNS 预取只是提前解析，**不会改变 TLS SNI 仍然明文暴露**的事实，隐私收益有限。

HTTP 连接复用会「绕过」DNS 变化：keep-alive 连接池里的连接仍然指向旧 IP，即使 TTL 到期也不会自动迁移。这也是「DNS 已经切了，部分用户还是旧 IP」的常见原因，解法是给连接池设置 `max age`、`max requests`，或在摘流时主动关闭。

IPv4/IPv6 双栈场景还会遇到 Happy Eyeballs（RFC 8305）：客户端并行发起 AAAA 与 A，谁先连通用谁，先等约 250ms。所以「AAAA 配错」不一定全站不可用，但会稳定地增加延迟。

---

## 4. 安全与隐私：劫持、DNSSEC 与加密 DNS

### 4.1 劫持与污染的识别

| 现象 | 可能原因 | 快速验证 |
| --- | --- | --- |
| 返回私网 IP、广告页 IP | 链路劫持、CPE 劫持、ISP 重定向 | 换公共 DNS / DoH 对比 |
| 特定域名稳定返回错误 IP | DNS 污染、注册商被改 | `dig @权威` 与本地对比 |
| 随机域名也解析成功 | 泛解析或劫持到落地页 | 查一个肯定不存在的随机名 |
| SERVFAIL 且换网络正常 | 本地解析器 DNSSEC 校验失败或被投毒 | `dig +dnssec` 看 AD/EDE |

最实用的对照法：同时问本地递归、公共递归、权威服务器，三者应一致。

```bash
dig www.example.com A @10.131.24.3 +short
dig www.example.com A @8.8.8.8 +short
dig www.example.com A @hera.ns.cloudflare.com +short
curl -s -H 'accept: application/dns-json' \
  'https://cloudflare-dns.com/dns-query?name=www.example.com&type=A'
```

本次采集环境里，本地递归与 `8.8.8.8` 对 `example.com` 返回的地址一致，但标志位不同：本地是 `flags: qr rd ra`，`8.8.8.8` 是 `flags: qr rd ra ad`。**AD 位说明后者做了 DNSSEC 验证并通过**，这正是 4.2 的入口。

### 4.2 DNSSEC：签名链与它防不住的事

**结论**：DNSSEC 用「父区给子区公钥做哈希背书」的方式，建立一条从根信任锚到目标记录的签名链，解决「答案是否被篡改」；它不加密、不隐藏查询、也不防 DDoS。

四类记录分工：

| 记录 | 作用 |
| --- | --- |
| `DNSKEY` | 发布 zone 的公钥，`flags=256` 通常是 ZSK，`257` 是 KSK/SEP |
| `DS` | 父区里存放子区 KSK 的摘要，信任链的挂接点 |
| `RRSIG` | 对某个 RRset 的签名，含有效期与签名者 |
| `NSEC` / `NSEC3` | 证明「某名字不存在」，NSEC3 用哈希抵抗 zone walking |

```mermaid
flowchart LR
    Root[根区 信任锚] -->|DS 记录| Com[com 区]
    Com -->|DS 记录| Example[example.com 区]
    Example -->|DNSKEY 验证| RRSIG[RRSIG 签名]
    RRSIG -->|覆盖| Answer[A 记录]
```

真实数据：

```text
$ dig example.com DS +noall +answer
example.com. 3600 IN DS 2371 13 2 C988EC423E3880EB8DD8A46FE06CA230EE23F35B578D64E78B29C3E1C83D245A

$ dig example.com DNSKEY +noall +answer +dnssec
example.com. 3600 IN DNSKEY 256 3 13 oJMRESz5E4gYzS/q6XDrvU1qMPYIjCWzJaOau8XNEZeqCYKD5ar0IRd8...
example.com. 3600 IN DNSKEY 256 3 13 kxipjoIbNZDsWqEKaYaGq6fM/XThrRp1ue6AV9R/n3eWxpGCeCWJb47P...
```

DS 的四个数字分别是 key tag `2371`、算法 `13`（ECDSAP256SHA256）、摘要类型 `2`（SHA-256）、摘要值。验证方的动作可以概括为五步：

1. 从根信任锚拿到根 DNSKEY；
2. 用根 DNSKEY 验证 `com` 的 DS 的 RRSIG；
3. 用 `com` 的 DS 校验 `example.com` 的 DNSKEY 摘要；
4. 用 `example.com` 的 DNSKEY 验证 A 记录的 RRSIG；
5. 全部通过才在响应里置 `AD=1`，否则返回 SERVFAIL（或按 CD 位放行）。

边界要讲清楚：

- **DNSSEC 不提供机密性**，查询名和响应仍然明文，旁观者一清二楚；隐私要靠 DoT/DoH/DoQ。
- **它防不住注册商/注册局被攻破**：攻击者换掉 DS，整条链对攻击者的密钥依然「验证通过」。
- **它防不住可用性攻击**，签名有效但服务器被打挂，照样解析不了。
- **部署率不高的原因**：运维复杂度高（密钥轮换、算法轮换、KSK 回滚）、多 CDN/多权威要协同签名、中间件对大于 1232 的响应不友好、校验失败会直接把站点打死、而普通用户感知不到收益。Cloudflare 等权威托管商开启 DNSSEC 后由平台签名并生成 DS（见 [DNSSEC 文档](https://developers.cloudflare.com/dns/dnssec/)），降低长尾域名的部署成本。

### 4.3 DoT、DoH、DoQ：加密传输的取舍

| 维度 | DoT | DoH | DoQ |
| --- | --- | --- | --- |
| RFC | RFC 7858（RFC 8310 更新） | RFC 8484 | RFC 9250 |
| 传输/端口 | TCP 853 | HTTPS 443 | QUIC/UDP 853 |
| ALPN | `dot` | `h2`、`http/1.1`（DoH3 走 `h3`） | `doq` |
| 报文格式 | 原生 DNS 长度前缀 | HTTP body 承载 `application/dns-message` | QUIC stream 承载 |
| 优点 | 实现简单、端口专用易管控 | 混在 HTTPS 里，难被针对性封锁 | 无队头阻塞、支持 0-RTT、延迟接近 UDP |
| 代价 | 853 常被防火墙拦 | 中心化信任、企业难审计 | 部署少、UDP 可能被限速 |

说明两点：

- DoH 的 JSON 接口（`application/dns-json`）是 Google/Cloudflare 的便利封装，不是 RFC 8484 的线格式；标准 DoH 用 `application/dns-message` 的二进制报文。
- 本次环境对 `1.1.1.1:853` 的 TCP 探测失败，DoT 未能实测，DoQ 也未实测；DoH 经 443 可用：

```text
$ curl -s -H 'accept: application/dns-json' \
    'https://cloudflare-dns.com/dns-query?name=example.com&type=A'
{"Status":0,"TC":false,"RD":true,"RA":true,"AD":true,"CD":false,
 "Question":[{"name":"example.com","type":1}],
 "Answer":[{"name":"example.com","type":1,"TTL":200,"data":"172.66.147.243"}, ...]}
```

`AD:true` 说明这个响应经过 DNSSEC 验证，`Status:0` 对应 NOERROR。

**加密不等于可信。** DoH/DoT 只保证「到解析器这一段」不被旁观和篡改，解析器本身仍然能看到完整查询，仍然可以记录、封锁或返回定制答案。把 DoH 指向公共解析器，等于把原本属于本地网络运营方的可见性交给第三方，这也是企业安全团队反对浏览器内置 DoH 的核心原因：它绕过了 split-horizon、内部域名、日志审计与内容过滤。

还有一个副作用是 **ECS 丢失**。公共 DoH 解析器通常不转发 EDNS Client Subnet，权威只能看到解析器所在位置，CDN 的就近调度精度下降，跨国用户可能被调度到错误的大洲。部分厂商提供 ECS 支持，但要以隐私换精度。

### 4.4 ECH 与 SNI 隐私

TLS 1.3 加密了证书，但 ClientHello 里的 **SNI 仍然明文**，旁观者能看出你要访问哪个域名——DNS 加密了，SNI 又漏了，隐私只做了一半。

ECH（Encrypted Client Hello）把 ClientHello 拆成 Outer 与 Inner：Outer 用真实 SNI 之外的「前台域名」，Inner 才是真实 SNI，用服务器公钥加密后塞进 `encrypted_client_hello` 扩展。客户端要先用 `HTTPS`/`SVCB` 记录里的 `ech=` 参数拿到配置。

时间线（截至 2026 年 11 月）：

- ECH 协议本身于 2026 年 3 月定稿为 **RFC 9849**；
- 通过 DNS 下发 ECH 配置的机制是 **RFC 9848**，依赖 RFC 9460 的 `HTTPS` 记录；
- Cloudflare 等 CDN 已提供默认开启能力，浏览器支持仍在推进，企业环境常用组策略关闭 ECH。

ECH 之后仍然暴露：目标 IP、端口、流量时序、以及（未加密 DNS 时的）DNS 查询本身。所以加密 DNS 与 ECH 要一起看，单点解决不了隐私。证书、SNI 与 TLS 握手的细节见 [HTTPS 与 TLS](https-and-tls.md)。

### 4.5 企业环境的 DNS 管控

- **split-horizon**：内部域名只在内部递归器可见，外部解析返回不同结果；浏览器 DoH 会直接破坏这套机制。
- **条件转发与 RPZ**：按域名把查询转给指定上游，或用 RPZ 做恶意域拦截。
- **出站限制**：只允许访问内部 DNS，封锁 53/853 到公网，443 上的 DoH 用域名/IP 名单或 TLS 检查阻断。
- **日志与审计**：递归器日志是终端行为分析的重要数据源，DoH 会让这部分数据消失。
- **Kubernetes**：CoreDNS 承担集群内解析，配合 `ndots`、`search` 与 NodeLocal DNSCache 降低延迟。

---

## 5. CDN：把内容搬到离用户更近的地方

### 5.1 为什么需要 CDN

| 驱动力 | 机制 | 代价 |
| --- | --- | --- |
| 时延 | 边缘节点离用户更近，减少 RTT 与丢包重传 | 节点覆盖与调度精度成本 |
| 带宽 | 边缘分担流量，回源比下降 | 回源链路仍要容量规划 |
| 可用性 | 多节点、多线路、故障自动切 | 多一层故障域与配置复杂度 |
| 抗 DDoS | 分散清洗，边缘吸收流量 | 清洗策略可能误伤 |

时延的物理下限很硬：光纤中光速约 20 万公里/秒，北京到法兰克福往返 1.6 万公里，理论 RTT 就超过 160ms，实际路由绕行常见 180~250ms。CDN 不能突破光速，只能把内容放到离用户更近的地方。

### 5.2 边缘、父层与回源

| 层 | 职责 | 命中后的行为 |
| --- | --- | --- |
| 边缘 edge/PoP | 直接服务终端，缓存热内容 | 命中直接返回，不回首屏 |
| 父层 shield/mid-tier | 收敛回源请求，提升边缘命中率 | 边缘未命中先问父层 |
| 源站 origin | 数据源头，执行业务逻辑 | 父层也未命中才回源 |
| 调度系统 GSLB | 按地理、运营商、健康度分配边缘 IP | 解析阶段完成 |
| 控制面 | 配置下发、刷新、日志、计量 | 异步，不在请求路径 |

多层缓存的价值在「回源收敛」：100 个边缘节点各自未命中，如果没有父层就是 100 次回源；有父层可能只回源 1 次。代价是未命中时多一跳。

### 5.3 缓存键：CDN 最容易配错的地方

**结论**：缓存键决定了「哪些请求被视为同一个对象」。键太粗会串内容，键太细会命中率暴跌。

默认缓存键通常由这些部分组成：

| 组成部分 | 是否默认入键 | 说明 |
| --- | --- | --- |
| scheme | 常见 | HTTP 与 HTTPS 可能分开缓存 |
| Host | 是 | 同一 IP 上的多域名必须区分 |
| path | 是 | 大小写、末尾斜杠、百分号编码都可能造成重复对象 |
| query | 常见 | 是否排序、是否忽略跟踪参数，必须显式配置 |
| `Vary` 指定的头 | 是 | 常见 `Accept-Encoding`；`User-Agent` 会造成碎片化 |
| Cookie / Authorization | 按配置 | 默认不缓存或回源，配置不当会串登录态 |
| 设备类型 / 地理 | 通常靠 `Vary` 或独立域名 | 不建议把 Geo 直接塞进键 |

三条实战规则：

1. **查询参数排序要显式开启。** `?a=1&b=2` 与 `?b=2&a=1` 语义相同，但默认可能是两个缓存对象；多数 CDN 提供「sort query string」开关。
2. **忽略无关参数。** `utm_source`、`gclid` 这类跟踪参数应列入忽略名单，否则每个广告链接都是一次回源。
3. **谨慎使用 `Vary: User-Agent`。** UA 种类成千上万，命中率会被打碎；需要区分设备时用少量归一化维度。

命中率要区分口径：**请求命中率**看次数，**字节命中率**看流量。一个站点请求命中率 99%，但剩下的 1% 全是超大视频分片，源站带宽照样打满。

真实响应头可以看到边缘在做什么：

```text
$ curl -sI https://www.cloudflare.com
cache-control: no-store
vary: accept-encoding
server: cloudflare
cf-ray: a6289fd35ebe4c1a-SIN
alt-svc: h3=":443"; ma=86400
```

`cf-ray` 后缀 `SIN` 表示这次请求落到新加坡节点；`cache-control: no-store` 说明首页本身不缓存；`alt-svc` 宣告 HTTP/3 可用。

### 5.4 预热、刷新与动态加速

| 操作 | 作用 | 注意点 |
| --- | --- | --- |
| 预热 prewarm | 活动前把热点对象推到边缘 | 按 URL 列表或热榜，避免全站预热 |
| 刷新 purge | 删除指定 URL/标签的缓存 | 有延迟，多级缓存要逐层生效 |
| 软刷新 soft purge | 标记过期但仍可服务，后台回源 | 配合 `stale-while-revalidate` 防雪崩 |
| TTL 覆盖 | 源站头之外单独设边缘 TTL | 两边不一致会造成「源站说 1 小时、边缘说 1 天」 |
| 动态加速 | 路由优化、连接复用、协议优化 | 不缓存内容，只优化传输，成本较高 |

`stale-while-revalidate` 与 `stale-if-error`（RFC 5861）是 CDN 场景最有用的两个扩展：前者让过期内容先顶着、后台刷新；后者让源站 5xx 时继续用旧内容，避免故障放大。与之配套的是**缓存雪崩**防护：给 TTL 加随机抖动，避免同一秒集体过期。

### 5.5 调度方式：DNS、Anycast 与 302

| 方式 | 原理 | 优点 | 缺点 |
| --- | --- | --- | --- |
| DNS / GSLB | 按地理、运营商、健康度返回不同边缘 IP | 粒度细，可按 ISP 调度，成本低 | 受 TTL 与递归缓存影响，切换慢 |
| Anycast | 同一 IP 在全球多节点宣告，BGP 按 AS 路径选最优 | 切换快（撤路由即生效），抗 DDoS | 粒度粗，路由变化可能中断连接 |
| 302 重定向 | 先用一个入口返回 302 到目标节点 | 最精确，可带签名与鉴权 | 多一次 RTT，URL 变化影响缓存与 CORS |

实际系统常是混合：接入层用 Anycast 抗攻击与快速收敛，业务层用 GSLB 做地理调度，个别大文件下载用 302 精确分配。ECS（RFC 7871）能让权威看到用户子网，显著提升 DNS 调度的准确度，但会泄露客户端网段，欧洲隐私监管下常被关闭或截断。

移动端还常用 **HTTPDNS**：App 不走系统 DNS，而是通过 HTTPS 直接向 HTTPDNS 服务查询，拿到 IP 列表与 TTL 后自己建连，同时保留原始 Host 与 SNI。它绕过了 LocalDNS 的缓存、劫持与污染，能按运营商和地域做更精确的调度、切换也更快；代价是缓存、降级、IPv6 与证书校验都要自己做，且只适用于可控的 App/SDK。

### 5.6 HTTPS 证书在边缘的部署

- **按 SNI 选证书。** 边缘一台机器承载成千上万个域名，TLS 握手时靠 ClientHello 的 SNI 选择对应证书；没有 SNI 或 SNI 不匹配就会返回默认证书，用户看到证书错误。
- **证书必须覆盖原始域名。** CNAME 到 CDN 不改变证书校验对象，`www.example.com` 的证书必须包含 `www.example.com`，而不是 CNAME 目标。
- **签发方式。** 泛域名证书、多域名 SAN、自动签发（ACME）。HTTP-01 验证在 CDN 后面可能拿不到 `/.well-known/acme-challenge`，常用 DNS-01。
- **回源 TLS。** 边缘终止 TLS 后重新加密回源，源站证书可以自签（边缘配置信任）或使用公有 CA；高安全场景启用 mTLS。
- **协议与优化。** TLS 1.3、OCSP stapling、HSTS、ALPN 协商 h2/h3。

本次用 `--resolve` 绕过 DNS 直连边缘，可以同时验证 IP、证书与协议：

```text
$ curl -sv --resolve example.com:443:104.20.23.154 https://example.com -o /dev/null
* Connected to example.com (104.20.23.154) port 443
* SSL connection using TLSv1.3 / AEAD-CHACHA20-POLY1305-SHA256
*  subject: CN=example.com
*  issuer: C=US; O=SSL Corporation; CN=Cloudflare TLS Issuing ECC CA 3
* using HTTP/2
```

证书链、SNI 与握手细节见 [HTTPS 与 TLS](https-and-tls.md)。

### 5.7 常见故障

| 现象 | 根因 | 排查 | 处置 |
| --- | --- | --- | --- |
| 用户看到别人的内容 | 缓存键缺 Host/Vary/Cookie | 对比不同用户响应头与键 | 修键、全量 purge |
| 源站带宽打满 | 命中率跌、大文件未预热、回源集中 | 看字节命中率与回源 QPS | 预热、限速、分层缓存 |
| 解析到很远节点 | GeoIP/ECS 不准、调度配置错 | `dig +subnet` 看返回 IP 归属 | 修调度库、开 ECS |
| 错误页被缓存 | 5xx 未排除在缓存外 | 看缓存状态头与 TTL | 配置不缓存 5xx、purge |
| 证书错误 | SNI 不匹配、证书过期、链不全 | `openssl s_client -servername` | 补证书、修链 |
| 刷新不生效 | purge 延迟、多级缓存、浏览器缓存 | 逐层查缓存状态 | 软刷新、等传播、改 URL |
| 首包慢但缓存命中 | 回源鉴权、Range 未命中、动态逻辑 | 看回源耗时分解 | 拆分静态与动态 |

一个容易忽略的点：**Range 请求**。视频拖动进度条会请求字节区间，如果边缘只缓存完整对象或未开启 Range 缓存，每次拖动都可能回源。

---

## 6. 负载均衡：四层与七层

### 6.1 一句话结论

**结论**：四层负载均衡在传输层按连接转发，快但「看不见 HTTP」；七层负载均衡代理到应用层，能做路由、重试、改写，但代价是性能与复杂度。选型的分水岭不是「哪个先进」，而是「你需要按什么粒度做决策」。

| 维度 | 四层 L4 | 七层 L7 |
| --- | --- | --- |
| 工作层 | TCP/UDP | HTTP/HTTPS/gRPC/WebSocket |
| 可见信息 | 五元组、TLS 外层 | URL、Header、Cookie、Body |
| 路由依据 | IP、端口、协议 | 路径、Host、Header、权重 |
| TLS | 通常透传 | 通常终止 |
| 性能 | 百万级并发、低延迟 | 万级 RPS 起，受解析与内存限制 |
| 典型产品 | LVS、DPDK、XDP/eBPF、NLB | Nginx、Envoy、HAProxy、ALB |
| 会话保持 | 源 IP 哈希 | Cookie 插入、Header 哈希 |

### 6.2 四层负载均衡：LVS 的三种模式与现代数据面

| 模式 | 转发方式 | 回包路径 | 限制 |
| --- | --- | --- | --- |
| NAT | 改目的 IP/端口 | 必须经过 LB | LB 成为带宽瓶颈 |
| DR | 改目的 MAC，真实服务器持有 VIP | 真实服务器直接回客户端 | 同一二层网络 |
| TUN | IP-in-IP 隧道 | 真实服务器直接回客户端 | 需支持隧道、跨网段 |
| FULLNAT | 双向都改 | 必须经过 LB | 可跨 VLAN，仍有瓶颈 |

DR 模式最常用：请求包只改 MAC，回包由真实服务器用自己的 VIP 直接发给客户端，LB 只承担入向流量。代价是 LB 与真实服务器必须在同一广播域，且真实服务器要把 VIP 配在 loopback 上并抑制 ARP。

现代高性能数据面基本绕开了传统内核转发：

- **DPDK**：用户态轮询网卡，绕过内核协议栈，适合超高 pps。
- **XDP/eBPF**：在网卡驱动层挂载程序，`XDP_DROP`/`XDP_TX` 做早期过滤与转发，Cilium、Katran 都用这条路。
- **IPVS**：内核态四层转发，Kubernetes `kube-proxy` 的一种模式。

代价是运维复杂度、可观测性和内核版本依赖都更高。

### 6.3 七层负载均衡：路由能力的来源

七层代理会终止 TLS、解析 HTTP，因此可以做：

| 能力 | 例子 |
| --- | --- |
| 按路径路由 | `/api/*` 到后端服务，`/static/*` 到对象存储 |
| 按 Host/Header 路由 | 灰度流量按 `x-canary: 1` 打到新版本 |
| 重写与重定向 | 去前缀、补斜杠、HTTP 跳 HTTPS |
| 重试与超时 | 只对幂等方法重试，连接超时与读超时分开配 |
| 限流与熔断 | 按路由、按租户限速 |
| 协议转换 | HTTP/1.1 到 gRPC、WebSocket 升级 |
| 可观测性 | 访问日志、trace、每路由指标 |

### 6.4 调度算法

| 算法 | 依据 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 轮询 RR | 依次分配 | 简单 | 不考虑负载差异 |
| 加权轮询 WRR | 权重 | 支持异构机器 | 权重需人工维护 |
| 最少连接 | 当前连接数 | 适合长连接 | 慢节点仍可能被选中 |
| 最短响应时间 | RTT/延迟 | 感知后端快慢 | 需要统计，可能滞后 |
| 源 IP 哈希 | 五元组 | 天然会话保持 | NAT 后分布不均 |
| 一致性哈希 | 请求键 | 缓存亲和、扩缩容影响小 | 热点键仍倾斜 |
| P2C | 随机选两个取较闲 | O(1)、抗 herd、接近最优 | 需要实时负载指标 |
| EWMA | 指数加权延迟 | 平滑抖动 | 参数敏感 |

**P2C（Power of Two Choices）** 值得展开：随机挑两台，选当前负载较低的那台。直觉上比纯随机好得多，又不需要全局最小值的开销；在大规模服务里能显著降低尾延迟，Envoy、Finagle 都有实现。它解决的是「所有请求同时涌向最闲节点」的羊群效应。

一致性哈希的价值在缓存类后端：同一个 key 尽量落到同一台，扩缩容时只迁移一部分。Maglev 是 Google 为 L4 大规模场景设计的一致性哈希，查表快、分布均匀。

### 6.5 健康检查：主动与被动

| 类型 | 机制 | 优点 | 风险 |
| --- | --- | --- | --- |
| 主动 | 定时探 `GET /healthz` 或 TCP 连接 | 可配置、可预期 | 探测本身增加负载；依赖外部时误判 |
| 被动 | 根据真实请求的 5xx、超时做摘除 | 零额外流量、反映真实质量 | 需要足够流量才能判断 |

关键参数：间隔、超时、失败阈值、恢复阈值。常见配置是 5 秒一次、2 秒超时、连续 3 次失败摘除、连续 2 次成功恢复。注意：

- **健康检查不要查外部依赖。** 数据库慢时所有实例一起「不健康」，负载均衡会把整个集群摘空。
- **区分 liveness 与 readiness。** 前者决定要不要重启，后者决定要不要接流量，混用会造成重启风暴。
- **被动摘除要有上限。** Envoy 的 outlier detection 有 `max_ejection_percent` 与 panic threshold，避免把全部实例摘掉。

### 6.6 会话保持

| 方式 | 层级 | 适用 | 问题 |
| --- | --- | --- | --- |
| Cookie 插入 | L7 | 传统 Web 会话 | 首次请求仍需分配；Cookie 可能被禁用 |
| 源 IP 哈希 | L4 | 无 HTTP 解析能力时 | NAT 后大量用户共享一个 IP，分布倾斜 |
| Header 哈希 | L7 | 按用户/租户粘滞 | 需要业务配合传键 |

会话保持是「把状态放在连接上」的妥协。扩缩容、故障切换、移动网络换 IP 都会让粘滞失效，正确方向是**应用无状态化**：会话放 Redis、JWT 自包含，粘滞只作为兼容手段。

### 6.7 优雅上下线

一个完整的摘流顺序：

1. 从服务发现/负载均衡摘除，停止接新请求；
2. 等待连接排空（draining），让在途请求完成；
3. 发送 `SIGTERM`，应用停止接收新连接；
4. 处理完在途请求后退出；
5. 超过宽限期仍未退出则强杀。

Kubernetes 里的对应关系：`readinessProbe` 失败先从 EndpointSlice 摘除，`preStop` 做 `sleep` 或主动摘流，`terminationGracePeriodSeconds` 给足排空时间。常见事故是「摘除与 SIGTERM 同时发生」，进程已经退出但 LB 还在转发，出现一批 502。长连接还要主动发 HTTP/2 `GOAWAY`、关闭 WebSocket，或设置连接最大存活时间。

### 6.8 连接数与长连接的影响

- **L4 按连接均衡，不按请求。** 一条长连接一旦建立就固定到一台后端，HTTP/1.1 keep-alive、WebSocket、gRPC 流都会造成连接级倾斜；大象流量（大文件、视频）尤其明显。
- **L7 可以按请求均衡，但 HTTP/2 多路复用又减少了连接数**，导致单连接承载大量请求，需要限制 `max requests per connection` 或定期重建连接。
- **容量指标不止 QPS**：并发连接数、新建连接速率、pps、带宽、conntrack 表大小都可能先到瓶颈。NAT 模式下还要关注端口耗尽与 `TIME_WAIT`。
- **L4 的会话表**（conntrack）在 DDoS 或扫描下会先爆，需要调大 `nf_conntrack_max` 或改用无状态转发。

### 6.9 Kubernetes 里的位置

| 资源 | 层级 | 作用 |
| --- | --- | --- |
| Service ClusterIP | L4 | 虚拟 IP + kube-proxy（iptables/IPVS）转发到 Pod |
| NodePort | L4 | 每个节点开端口暴露服务 |
| LoadBalancer | L4 | 云厂商 LB 接入，保留源 IP 或做代理 |
| Ingress | L7 | 按 Host/Path 路由到 Service |
| Gateway API | L7 | Ingress 的演进，角色分离、路由表达能力更强 |

Ingress 与 Gateway API 只是「配置模型」，真正的数据面仍是 Nginx、Envoy、云 LB。服务网格把 L7 能力下沉到 Sidecar，但会带来额外一跳与运维成本。细节不在本文展开。

---

## 7. 边界与选型

### 7.1 DNS 轮询为什么不可靠

| 原因 | 说明 |
| --- | --- |
| 缓存 | 递归器与客户端各自缓存，TTL 内看不到变化 |
| TTL 夹逼 | 解析器可能设最小值，实际切换窗口大于配置 |
| 客户端行为 | 有的只用第一条 A，有的按 RFC 8305 竞速，行为不可控 |
| 无健康感知 | 普通 DNS 不知道后端死活，坏 IP 照样返回 |
| 连接复用 | 长连接不会因为 DNS 变化而迁移 |
| NAT 聚合 | 一个出口 IP 代表大量用户，按 IP 调度会倾斜 |
| 权重粗放 | 多值记录没有精细权重，扩容只能靠加 IP |

DNS 轮询只适合「粗粒度、无状态、可容忍分钟级不一致」的场景，比如多地域静态站点入口。要精确流量分配，用专用 LB 或 GSLB + 健康检查。

### 7.2 Anycast 的收益与代价

**收益**：同一 IP 全球宣告，BGP 按 AS 路径等属性选最优路径，通常近似就近；节点故障撤路由，秒级收敛；攻击流量被分散到全球边缘。

**代价**：

- **连接可能被重置。** BGP 路由变化后，同一 TCP 连接的后继报文可能被送到另一个 PoP，五元组对不上，连接直接断。对长连接业务要谨慎。
- **调度粒度粗。** BGP 只看 AS 路径，不看你精心设计的地理权重；同一运营商内可能所有用户都落到一个 PoP。
- **容量与状态不同步。** 各 PoP 独立，会话状态不共享；需要把状态外置或做一致性哈希。
- **排障困难。** 同一个域名在不同网络解析到不同 IP，抓包对不上，需要按 Anycast 前缀定位。

DNS 自己就是 Anycast 的最大用户；QUIC 因为有连接迁移，对 Anycast 更友好；传统 TCP 长连接则要额外设计。

### 7.3 L4 与 L7 怎么选

| 场景 | 建议 | 理由 |
| --- | --- | --- |
| 纯 TCP/UDP、数据库代理、游戏 | L4 | 不解析应用层，延迟低 |
| TLS 透传、端到端加密 | L4 | LB 不解密，证书在服务端 |
| HTTP 按路径/Header 路由、灰度 | L7 | 需要应用层信息 |
| 需要重试、改写、限流 | L7 | L4 看不到请求 |
| 超高并发、短连接 | L4 + 内核优化 | 每连接成本低 |
| gRPC/WebSocket | L7 或 L4+连接保持 | 视是否需要按方法路由 |

常见架构是两层：边缘 L4（Anycast/LVS）做四层清洗与转发，内部 L7（Envoy/Nginx）做业务路由。不要用 L7 去扛它不擅长的海量短连接，也不要用 L4 去做它看不见的 HTTP 灰度。

### 7.4 CDN 什么时候不值得用

| 场景 | 为什么不适合 |
| --- | --- |
| 内网系统 | 用户本来就在内网，边缘节点无意义 |
| 强一致/事务型业务 | 缓存会返回旧数据，库存、支付不能这么干 |
| 高度个性化 | 每个用户内容不同，命中率接近 0，只剩回源开销 |
| 合规数据驻留 | 数据不能落到第三方边缘节点 |
| 低流量单地域 | 省下的延迟抵不上接入与配置成本 |
| 实时双向 | 长连接、状态同步不是 CDN 的强项 |
| 私有协议 | CDN 只优化标准 HTTP/HTTPS 栈 |

CDN 真正划算的是：静态资源、图片视频、软件下载、公共 GET API、全球分布的受众。判断标准不是「有没有 CDN」，而是「缓存能带来的回源下降是否覆盖接入成本」。

### 7.5 多云/混合云的解析与容灾

GSLB 故障切换的账要按 TTL 算：

| 环节 | 典型耗时 | 说明 |
| --- | --- | --- |
| 健康检查发现故障 | 10~30s | 间隔 × 失败阈值 |
| DNS 记录切换 | 秒级 | 控制面改记录 |
| 递归缓存过期 | 0~TTL | 最坏要等满一个 TTL |
| 客户端缓存/连接复用 | 0~数分钟 | JVM、浏览器、连接池 |
| 实际 RTO | 通常 1~5 分钟 | 取决于 TTL 与客户端 |

要把 RTO 压到 1 分钟内，TTL 必须设到 30~60 秒，并接受更高的查询量与递归器压力；同时旧集群要继续服务到确认无流量。更快的切换靠 BGP/Anycast 撤路由，但那是网络层能力，不是所有团队都有。

多云的额外问题：数据复制延迟（切过去读到旧数据）、证书与配置漂移、DNS 供应商本身成为单点（建议双供应商、隐藏主备）、以及 split-brain（两边都认为自己是主）。DNS 只负责「把人带到哪个入口」，不负责数据一致性。

---

## 8. 实践：命令、排查与验证

### 8.1 命令速查

| 目的 | 命令 |
| --- | --- |
| 看完整应答与标志位 | `dig example.com A +comments` |
| 只看答案 | `dig example.com A +short` |
| 从根迭代 | `dig +trace www.example.com` |
| 指定解析器 | `dig @8.8.8.8 example.com A` |
| 直接问权威 | `dig @hera.ns.cloudflare.com example.com A` |
| 只看委派 | `dig @a.gtld-servers.net example.com NS +norecurse` |
| 验证 DNSSEC | `dig example.com A +dnssec`，看 `ad` 标志 |
| 强制 TCP | `dig +tcp example.com` |
| 调整 EDNS 缓冲 | `dig +bufsize=1232 example.com` |
| 模拟 ECS | `dig +subnet=203.0.113.0/24 example.com` |
| 绕过 DNS 直连 | `curl --resolve example.com:443:1.2.3.4 https://example.com` |
| 用 DoH 解析 | `curl --doh-url https://cloudflare-dns.com/dns-query https://example.com` |
| 看证书与 SNI | `openssl s_client -connect 1.2.3.4:443 -servername example.com` |
| 看系统解析配置 | Linux `resolvectl status`；macOS `scutil --dns` |

### 8.2 两条线上排查路径

**路径一：域名解析慢**

1. `time dig example.com` 看总耗时，区分「解析慢」还是「连接慢」。
2. `dig +trace` 看每一跳的 RTT，定位是根、TLD、权威还是本地递归慢。
3. 检查是否先等 IPv6：`dig AAAA` 是否超时；必要时临时禁用 AAAA 验证。
4. 检查 search domain 与 `ndots`：不带点的名字是否在尝试一长串后缀。
5. 检查 DNSSEC：`+dnssec` 是否 SERVFAIL，EDE 是否提示签名过期。
6. 检查 TCP 回退：响应是否 `TC=1`，853/53 TCP 是否被拦。
7. 检查解析器可达性与限流：第一个 nameserver 不可达时，glibc 默认要等超时再换下一个，表现为稳定的数秒延迟。

**路径二：部分用户解析到旧 IP**

1. 直接问所有权威：`dig @ns1`、`dig @ns2`，确认是否都更新（从库同步延迟）。
2. 看权威返回的 TTL 是否已按计划降低。
3. 让用户侧 `dig` 对比本地递归与 `8.8.8.8`，判断是缓存还是劫持。
4. 检查客户端运行时缓存：JVM `networkaddress.cache.ttl`、浏览器、连接池。
5. 检查是否有 GSLB/CDN 的独立调度，未刷新。
6. 确认旧 IP 仍在服务，避免「解析已切但旧集群已下线」造成混合故障。
7. 若使用 HTTPDNS，检查 SDK 缓存与降级逻辑。

### 8.3 与其它专题的边界

- 报文封装与分片：见 [网络模型与封装](network-models-and-encapsulation.md)。
- IP 路由、NAT 与 Anycast 的网络层基础：见 [IP 地址、路由与 NAT](ip-addressing-routing-and-nat.md)。
- TCP 握手、连接复用与长连接：见 [TCP 握手与状态机](tcp-handshake-and-state-machine.md)。
- HTTP 缓存语义（`Cache-Control`、`Vary`、`stale-*`）：见 [HTTP 语义、缓存与 Cookie](http-semantics-caching-and-cookies.md)。
- TLS 证书、SNI 与 ECH：见 [HTTPS 与 TLS](https-and-tls.md)。
- 抓包与系统调优：见 [网络排查与调优](network-troubleshooting-and-tuning.md)。

---

## 9. 高频追问集

**Q1：DNS 用 UDP 还是 TCP？**

默认 UDP 53，因为查询小、无连接、省握手；响应超过 512 字节（或 EDNS 协商值）会置 `TC=1`，客户端改用 TCP 重查。区域传送（AXFR/IXFR）、动态更新和大响应也走 TCP。DoT 是 TCP 853，DoQ 是 UDP 853，DoH 是 HTTPS 443。面试要补一句：UDP 的无连接特性也让 DNS 容易被伪造，所以有端口随机化、Cookie 和 DNSSEC。

**Q2：递归查询和迭代查询的区别？**

递归是「你给我最终答案」，客户端置 `RD=1`，递归解析器负责跑腿；迭代是「告诉我下一步问谁」，递归器向根、TLD、权威逐个询问 referral，自己推进。客户端通常只做递归，迭代发生在递归器与权威之间。误解是「客户端向根迭代」和「权威替递归器递归」。

**Q3：为什么 DNS 默认 512 字节？EDNS 解决什么？**

RFC 1035 时代的保守上限，避免 UDP 分片。EDNS(0) 在 Additional 区放 OPT 伪记录，用 CLASS 字段声明更大的缓冲区（常见 1232/4096），还能携带 ECS、Cookie、EDE 等选项。1232 是 DNS Flag Day 2020 的推荐值，来自 IPv6 最小 MTU 1280 减去 40 字节 IPv6 头和 8 字节 UDP 头。

**Q4：TTL 和负缓存怎么工作？**

TTL 是权威允许的最大缓存时间，沿途每级可缩短或忽略。否定答案也缓存，负 TTL 取 `min(SOA TTL, SOA.MINIMUM)`（RFC 2308），防止 NXDOMAIN 洪水打到权威。排查「改记录不生效」要同时看正缓存、负缓存、客户端缓存与连接复用。

**Q5：为什么 CNAME 不能放在 apex？**

因为 CNAME 要求该名字不能有任何其它记录，而 apex 必须有 SOA 和 NS（否则 zone 不合法）。绕法是 ALIAS/ANAME、CNAME flattening，或把业务放到子域。CNAME 链还会增加解析往返，MX/NS 的目标也不应该是 CNAME。

**Q6：DNSSEC 能防什么，不能防什么？**

能防 DNS 响应被篡改或伪造：通过 DS→DNSKEY→RRSIG 的签名链验证来源与完整性，验证通过置 `AD=1`。不能提供机密性（查询仍明文）、不能防 DDoS、不能防注册商被攻破后换 DS，也不解决客户端到递归器之间的隐私。隐私要靠 DoT/DoH/DoQ。

**Q7：DoH 和 DoT 怎么选？企业为什么反对 DoH？**

DoT 用 853 专用端口，易识别易管控，适合企业出口统一策略；DoH 用 443，混在 HTTPS 里难封锁，适合绕过网络限制和隐私诉求，但把信任集中到解析器厂商。企业反对是因为浏览器内置 DoH 会绕过内部递归器，破坏 split-horizon、日志审计、恶意域拦截，且 ECS 丢失会影响 CDN 调度精度。

**Q8：CDN 如何判断是否回源？**

缓存未命中、已过期且不能再验证、请求方法不是可缓存方法、请求带 `Authorization`/`Cookie` 且配置为不缓存、响应 `Set-Cookie` 或 `Cache-Control: no-store/private`、`Vary` 维度不匹配、查询参数不在白名单、Range 未命中、主动刷新或预热未完成。工程上要能看懂 `X-Cache`、`CF-Cache-Status`、`Age` 这类头。

**Q9：四层和七层负载均衡的区别？**

四层看五元组，转发连接，不解 HTTP，性能高、适合 TLS 透传和任意 TCP/UDP；七层终止 TLS、解析 HTTP，能按路径/Header 路由、重试、改写、限流，但成本更高。典型组合是边缘 L4 + 内部 L7。L4 的会话保持靠源 IP 哈希，L7 可靠 Cookie。

**Q10：DNS 轮询为什么不可靠？**

缓存与 TTL 让切换有延迟，客户端可能只用第一个 IP，普通 DNS 没有健康检查，长连接不随 DNS 迁移，NAT 后按 IP 调度会倾斜。它只适合粗粒度多入口，精确流量分配要靠 GSLB/LB。

**Q11：Anycast 的原理和问题？**

同一 IP 在多节点宣告，BGP 按 AS 路径选最优路径，故障时撤路由快速收敛，天生抗 DDoS。问题是路由变化可能让同一 TCP 连接的后继报文落到另一个 PoP 导致重置，调度粒度受 AS 路径限制，各 PoP 状态不共享，排障要按前缀定位。

**Q12：HTTPDNS 是什么？**

客户端不走系统 DNS，而是用 HTTP/HTTPS 直接向 HTTPDNS 服务查询，拿到 IP 列表和 TTL 后自己连接（保留原 Host 与 SNI）。好处是绕过 LocalDNS 劫持与污染、按运营商/地域精确调度、切换快；代价是要自己实现缓存、降级、IPv6 与证书校验，且只适用于可控的 App/SDK，不适用于普通浏览器。

---

## 10. 参考资料

RFC 与标准：

- RFC 1034 / RFC 1035，Domain Names：<https://www.rfc-editor.org/rfc/rfc1034>、<https://www.rfc-editor.org/rfc/rfc1035>
- RFC 2308，Negative Caching of DNS Queries：<https://www.rfc-editor.org/rfc/rfc2308>
- RFC 6891，Extension Mechanisms for DNS（EDNS(0)）：<https://www.rfc-editor.org/rfc/rfc6891>
- RFC 7871，EDNS Client Subnet：<https://www.rfc-editor.org/rfc/rfc7871>
- RFC 7873，DNS Cookies：<https://www.rfc-editor.org/rfc/rfc7873>
- RFC 8484，DNS Queries over HTTPS（DoH）：<https://www.rfc-editor.org/rfc/rfc8484>
- RFC 7858，Specification for DNS over TLS：<https://www.rfc-editor.org/rfc/rfc7858>
- RFC 9250，DNS over Dedicated QUIC Connections：<https://www.rfc-editor.org/rfc/rfc9250>
- RFC 4033/4034/4035，DNSSEC：<https://www.rfc-editor.org/rfc/rfc4033>
- RFC 5155，NSEC3：<https://www.rfc-editor.org/rfc/rfc5155>
- RFC 8659，CAA：<https://www.rfc-editor.org/rfc/rfc8659>
- RFC 2782，SRV：<https://www.rfc-editor.org/rfc/rfc2782>
- RFC 9460，SVCB/HTTPS：<https://www.rfc-editor.org/rfc/rfc9460>
- RFC 9848，ECH 的 DNS 引导：<https://www.rfc-editor.org/rfc/rfc9848>
- RFC 9849，TLS Encrypted Client Hello：<https://www.rfc-editor.org/rfc/rfc9849>
- RFC 9156，QNAME Minimization：<https://www.rfc-editor.org/rfc/rfc9156>
- RFC 8767，Serving Stale Data：<https://www.rfc-editor.org/rfc/rfc8767>
- RFC 4786，Operation of Anycast Services：<https://www.rfc-editor.org/rfc/rfc4786>
- RFC 5861，stale-while-revalidate / stale-if-error：<https://www.rfc-editor.org/rfc/rfc5861>
- RFC 9111，HTTP Caching：<https://www.rfc-editor.org/rfc/rfc9111>

厂商与实践文档：

- Cloudflare Cache Keys：<https://developers.cloudflare.com/cache/how-to/cache-keys/>
- Nginx upstream 模块：<https://nginx.org/en/docs/http/ngx_http_upstream_module.html>
- Envoy Outlier Detection：<https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier>
- Kubernetes Gateway API：<https://kubernetes.io/docs/concepts/services-networking/gateway/>
- Linux Virtual Server：<http://www.linuxvirtualserver.org/architecture.html>

---

## 附：一页速记

| 层 | 关键问题 | 一句话答案 |
| --- | --- | --- |
| 解析 | 谁替谁跑腿 | stub 到递归是递归，递归到根/TLD/权威是迭代 |
| 报文 | 为什么会有 TCP | 超过 512/EDNS 协商值置 `TC`，改 TCP 重查 |
| 缓存 | TTL 为什么不可信 | 每级各自决定，客户端还可能有独立缓存 |
| 否定 | 不存在的名字怎么缓存 | `min(SOA TTL, SOA.MINIMUM)`，RFC 2308 |
| 安全 | DNSSEC 防什么 | 防篡改，不防窃听、不防 DDoS、不防注册商被攻破 |
| 隐私 | DoH/DoT/DoQ 端口 | 443、853/TCP、853/UDP；加密不等于可信解析器 |
| CDN | 什么时候回源 | 未命中、过期、不可缓存方法、Vary 不匹配、鉴权/Cookie |
| 调度 | DNS 与 Anycast 取舍 | DNS 细但慢，Anycast 快但粗且可能断连接 |
| LB | 四层还是七层 | 看五元组选 L4，看 URL/Header 选 L7 |
| 发布 | 切 IP 的关键动作 | 提前降 TTL，等满旧 TTL，旧 IP 保留到确认无流量 |

五句话收尾：

1. DNS 的性能来自缓存，问题也来自缓存；任何「不生效」先问缓存层级。
2. TTL 是上限不是承诺，切换窗口要按旧 TTL 而非新 TTL 计算。
3. DNSSEC 解决真实性，加密 DNS 解决机密性，两者不能互相替代。
4. CDN 的核心是缓存键与回源比，调度只决定「去哪」，不决定「快不快」。
5. 负载均衡的选型从「决策粒度」出发，而不是从产品名词出发。
