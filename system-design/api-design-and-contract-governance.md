# API 设计与契约治理：REST、gRPC、GraphQL 与版本演进

> 一句话概括：接口是系统里最贵的一份「合同」——一旦被调用方依赖，修改成本就随依赖数量指数上升；API 设计的本质不是选 REST 还是 gRPC，而是**把哪些东西写进合同、把哪些留在实现里，以及合同如何在不打断调用方的前提下演进**。

预计阅读时间：大约 70 分钟

所属主题：[系统设计常见面试题总结](summary.md)

本文基线：2026 年 11 月。规范以 **RFC 9110（HTTP Semantics）、RFC 9111（HTTP Caching）、RFC 9457（Problem Details，取代 RFC 7807）、RFC 8594（Sunset）、RFC 9745（Deprecation）** 为准；工具以 **OpenAPI 3.1 / 3.2（3.2.1 于 2026-09-10 发布）**、**gRPC（HTTP/2 + Protobuf）**、**GraphQL September 2026 版规范** 为基线；安全分类以 **OWASP API Security Top 10 – 2023** 为准。HTTP 报文、TLS 握手、RPC 序列化、幂等五板斧分别在 [HTTP 语义](../network/http-semantics-caching-and-cookies.md)、[HTTPS 与 TLS](../network/https-and-tls.md)、[RPC 与服务治理](../distributed-systems/rpc-and-service-governance.md)、[幂等与去重](../distributed-systems/idempotency-and-dedup.md) 展开，本文不复述，只讲契约怎么设计、怎么演进、怎么治理。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、3、4、5.1～5.2、6.1、7.1 | 资源路径、方法与状态码、统一错误体、分页选型 |
| 中级（1～3 年） | 全部，重点 2、5.3、6.1～6.2、8、9、11 | 风格选型、Problem Details、keyset、兼容规则、OpenAPI |
| 高级（3 年+） | 2.3、7、8.3～8.5、10.3、12、13、15 | GraphQL 代价、Stripe 式幂等、弃用流程、BOLA、流式错误、网关预算 |
| 选型/架构 | 1.2、2.1～2.2、8.1、9.5、13.2、14.2 | 内部 RPC + 外部 REST、版本策略、API 目录、P99 预算 |

目录：

1. 接口是系统的契约
2. 风格选型
3. 资源建模与命名
4. HTTP 语义的正确使用
5. 错误模型
6. 分页
7. 幂等与重试契约
8. 版本与兼容
9. 契约优先与治理
10. 认证与授权边界
11. 限流与配额契约
12. 流式与实时接口
13. 网关与 BFF 视角
14. 性能相关设计
15. 案例：订单 API 从 v1 到 v2
16. 高频追问集
17. 参考资料
18. 附：一页速记

---

## 1. 接口是系统的契约

**结论**：实现可以随时重构，接口不能——改接口的成本约等于「所有调用方改一遍 + 联调回归」。被 20 个页面、3 个合作方依赖的接口，改一个字段名就是一次跨团队项目。

| 依赖方 | 改接口的连带成本 |
| --- | --- |
| 自家前端 | 发版、回归、兼容旧版本 |
| 内部服务 | 改代码、重发、联调排期 |
| 合作方/开放平台 | 合同、公告期，往往以「月」计 |
| 移动端 | 旧版本长期在线，**无法强制升级** |
| 数据/报表 | 字段语义变化导致口径漂移 |
| 网关/监控 | 路由、限流、告警规则全要改 |

**机制**：接口同时冻结四样东西，任何一样变化都是契约变更：

| 维度 | 冻结内容 | 典型事故 |
| --- | --- | --- |
| 结构 | 字段名、类型、可空性 | `int` 改 `string`，前端解析崩溃 |
| 语义 | 状态码、幂等性、错误码、单位 | 金额从元改成分，静默算错 100 倍 |
| 时序 | 同步/异步、流式、回调 | 把 202 异步当成「返回即完成」 |
| 非功能 | 鉴权、SLA、配额、分页上限 | 配额从 1000 降到 100，批量任务失败 |

**边界/代价**：契约不是越细越好。把数据库字段、内部枚举全暴露成 API，会把实现自由度一起交出去——以后拆表、换存储都得先改接口。**契约应覆盖调用方真正需要的语义，而不是镜像内部模型。**

**先定接口再定实现**：契约优先（contract-first）把最贵的决策前置，买到三件事——并行（前端对着 Mock 开发）、评审（写代码前发现命名/分页/错误模型问题）、回归（schema diff 进 CI 拦破坏性变更）。

| 做法 | 顺序 | 好处 | 风险 |
| --- | --- | --- | --- |
| 契约优先 | OpenAPI/proto → 评审 → Mock/SDK → 实现 | 并行、可评审、可测试 | 前期慢，探索期易过度设计 |
| 代码优先 | Controller → 扫描生成文档 | 上手快、文档与实现一致 | 接口被实现绑架，评审滞后 |
| 无契约 | 口头约定 | 最快 | 成本全转到联调与线上事故 |

**实践/追问**：对外/跨团队接口契约优先，内部实验接口可代码优先，但转正前必须补契约。追问「为什么不能直接返回数据库实体？」——实体是内部模型，API 是对外承诺，生命周期不同。

---

## 2. 风格选型

### 2.1 四种请求-响应风格

| 维度 | REST（HTTP + JSON） | gRPC（HTTP/2 + Protobuf） | GraphQL | tRPC |
| --- | --- | --- | --- | --- |
| 传输/编码 | HTTP/1.1 或 2，JSON | HTTP/2 多路复用，二进制 | 通常 POST，JSON | HTTP，JSON（TS 类型推导） |
| Schema | OpenAPI（可选、弱约束） | `.proto`（强约束） | SDL（强约束） | 无独立 schema，靠 TS |
| 浏览器直达 | 原生 | 需 grpc-web + 代理 | 原生 | 原生（同栈 TS） |
| HTTP 缓存 | **最好**：GET + ETag/CDN | 基本不可用 | 差：单端点 POST | 差：多为 POST |
| 流式 | SSE/WebSocket 另配 | 原生四种模式 | Subscription（常走 WS） | 实验性 |
| 调试 | 最好：curl 即可 | 需 grpcurl | 中：需 GraphiQL | 好：同栈 |
| 代码生成 | OpenAPI Generator 可选 | 官方多语言，质量高 | codegen 客户端类型 | **零生成** |
| 适用 | 对外 API、Web/移动、要缓存 | 内部高频、多语言、流式 | 多端聚合、字段裁剪 | 全栈 TS 小团队 |

### 2.2 组合拳：内部 gRPC + 外部 REST

**结论**：成熟系统很少二选一，而是按边界分层：服务间 gRPC（强契约、高性能、流式），对外 REST（通用、可缓存、易调试）经网关横切后由 BFF 聚合/适配；网关不做业务聚合。

```mermaid
flowchart LR
    Web["Web / App"] -->|"REST + JSON"| GW["API Gateway"]
    Partner["合作方"] -->|"REST + API Key"| GW
    GW -->|"转发（认证/限流/路由/租户识别）"| BFF["BFF"]
    BFF -->|"gRPC 聚合/协议适配"| Order["Order Service"]
    BFF -->|"gRPC 聚合/协议适配"| Pay["Payment Service"]
    Order -->|"gRPC"| Inventory["Inventory Service"]
```

**职责边界**：网关只做横切（认证/限流/路由/租户识别）与转发，聚合、裁剪与协议适配在 BFF；GraphQL 可作为 BFF 的一种实现（见 2.3）。

**边界/代价**：每层转换多一份映射代码和一处可能不一致的契约。常见坑是时间格式、snake_case/camelCase 映射不统一——**转换层必须有契约测试**。

### 2.3 GraphQL：收益与三个硬难题

**结论**：GraphQL 解决「多端字段需求不一致、聚合接口爆炸」，代价是把复杂度从网络层搬到服务端。它适合读多写少、图状关系、多端差异大的场景，不适合简单 CRUD 与强缓存场景。

| 难题 | 机理 | 应对 |
| --- | --- | --- |
| **N+1** | 每个字段一个 resolver，列表关联字段逐个查库 | DataLoader 按 key 批量合并；resolver 批量查询；监控单请求 DB 调用数 |
| **鉴权粒度** | 单端点，权限却要细到字段/对象 | 字段级授权指令；对象级校验放 resolver；禁止「查到再过滤」 |
| **缓存** | 单端点 POST，URL 不区分查询，CDN 失效 | Persisted Queries（哈希化，可 GET + CDN）；客户端 normalized cache |

**边界/代价**：GraphQL 放大「一次请求打爆后端」的风险——客户端可构造极深嵌套或超宽查询。必须做深度/复杂度限制、超时、按复杂度计费。

**什么时候不该用**：接口少且字段固定（REST 更简单）；需要强 HTTP 缓存（REST + CDN 更直接）；文件上传/下载为主；团队没有 schema 治理与查询成本控制能力。GraphQL 是「客户端驱动的聚合层」，与 BFF 的「按端预定义聚合」是两种聚合实现；BFF 的职责边界见第 13 章。

### 2.4 实时接口

| 维度 | SSE | WebSocket | 长轮询 |
| --- | --- | --- | --- |
| 方向 | 服务端 → 客户端 | 双向 | 客户端拉、服务端 hold |
| 协议 | 普通 HTTP（`text/event-stream`） | HTTP Upgrade 后独立帧 | 普通 HTTP |
| 自动重连 | 内置，配合 `Last-Event-ID` | 自行实现 | 天然重试 |
| 代理友好 | 好（需关 buffering） | 中（需支持 Upgrade） | 最好 |
| 适用 | 通知、进度、LLM 流式 | 聊天、协同编辑 | 兼容兜底 |

机制与选型见 [WebSocket、SSE 与实时通信](../network/websocket-sse-and-realtime.md)，本文第 12 章只讲契约：事件格式、错误事件、断点续传。

### 2.5 选型决策

```mermaid
flowchart TD
    A["设计一个接口"] --> B{"调用方主要是浏览器/第三方？"}
    B -- 是 --> C{"需要 HTTP 缓存或简单调试？"}
    C -- 是 --> D["REST + OpenAPI"]
    C -- 否，多端差异大 --> E["GraphQL / BFF 聚合"]
    B -- 否，内部服务 --> F{"需要流式或极致性能？"}
    F -- 是 --> G["gRPC"]
    F -- 否 --> H{"全栈 TypeScript 小团队？"}
    H -- 是 --> I["tRPC"]
    H -- 否 --> J["gRPC 或 REST，按熟悉度"]
    D --> K{"需要实时推送？"}
    K -- 单向 --> L["SSE"]
    K -- 双向 --> M["WebSocket"]
```

---

## 3. 资源建模与命名

**结论**：路径表达**资源**，用名词复数 + 稳定标识符；层级嵌套 ≤2 层，更深的关联用查询参数，否则 URL 会变成数据库关系图的镜像。

| 模式 | 示例 | 评价 |
| --- | --- | --- |
| 集合 + 单项 | `GET /orders`、`GET /orders/{id}` | ✅ 标准 |
| 两层嵌套 | `GET /orders/{id}/items` | ✅ 从属关系明确时可用 |
| 三层以上 | `GET /customers/{cid}/orders/{oid}/items/{iid}/refunds` | ❌ 难读难缓存难鉴权，改用 `GET /refunds?orderId=` |
| 单数名词 | `GET /order/{id}` | ❌ 集合用复数 |
| 动词路径 | `POST /getOrder`、`POST /createOrder` | ❌ 丢失方法语义与缓存 |

**机制**：资源路径是标识符，不是函数调用；`/orders/{id}` 的语义是「订单 123 这个资源」，方法才决定动作。把动作写进路径等于放弃 HTTP 方法、状态码、条件请求与缓存。对外 ID 用不透明字符串（如 `ord_01J...`）而不是自增整数，避免枚举、容量泄露与分库不唯一。

**边界/代价**：不是所有操作都能自然映射成 CRUD。硬套 `PATCH` 会把复杂命令塞进语义模糊的补丁里，这时动作型子资源反而更清晰。

### 3.1 查询参数、批量与动作接口

| 参数 | 约定 | 示例 |
| --- | --- | --- |
| 过滤 | 字段名直接作参数，重复值表示 OR | `?status=PAID&status=SHIPPED` |
| 范围 | 显式后缀 | `?createdAtFrom=...&createdAtTo=...` |
| 排序 | `sort=-createdAt,id`（`-` 降序） | `?sort=-createdAt` |
| 字段裁剪 | `fields=id,status,total` | 见 13.2 |

复杂查询（任意布尔组合、join、聚合）不要塞进 query string——URL 变长、缓存键爆炸、注入面扩大。收敛成命名过滤器（`?view=active`）或独立搜索接口。

| 批量方案 | 语义 | 响应 | 适用 |
| --- | --- | --- | --- |
| `POST /orders/batch` | 全有全无 | 201 + 全部结果，任一失败回滚 | 强一致批量创建 |
| `POST /orders:batchCreate` | 逐项独立 | 200/`207` + 每项 status | 大批量导入，允许部分失败 |
| 客户端并发 N 次 | 各自独立 | 各自响应 | 量小、需独立重试 |

批量接口必须声明**单批上限**（如 `maxItems: 100`），并在契约里写清部分成功语义；`207 Multi-Status`（RFC 4918）常被误用，很多团队直接用 200 + 业务体更简单。

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 取消订单（校验状态、退款、通知） | `POST /orders/{id}/cancel` | 多步业务、独立权限、需审计 |
| 改收货地址 / 备注 | `PATCH /orders/{id}` | 纯字段更新 |
| 支付 / 发货 | `POST /orders/{id}/pay`、`/ship` | 独立渠道、风控、状态机 |

**边界/代价**：动作接口不是 RPC 回潮——它仍是资源（「取消操作」子资源），有 POST 语义、幂等键、状态码；滥用会退化成 `/doSomething`。动作接口默认不幂等，必须支持 `Idempotency-Key`；重复取消返回当前状态或 409，不要 500。

---

## 4. HTTP 语义的正确使用

> 方法的安全/幂等性质、状态码家族、条件请求与缓存头的完整机制见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)，本节只给设计视角的选型口径。

### 4.1 方法与状态码

| 操作 | 方法 | 关键约束 |
| --- | --- | --- |
| 查询 | `GET` | 安全、幂等、可缓存；不要把写伪装成 GET |
| 创建 | `POST` | 非幂等；用 `Idempotency-Key` 补幂等；201 + `Location` |
| 全量替换 | `PUT` | 幂等；客户端提供完整表示 |
| 局部更新 | `PATCH` | 默认不幂等；补丁格式在 `Content-Type` 声明 |
| 删除 | `DELETE` | 幂等；重复删除可 404，状态一致 |
| 复杂查询 | `QUERY`（RFC 10008）或 `POST /search` | 需要 body；OpenAPI 3.2 支持 `query` 操作 |

`PUT` 最常见的误用是「只传一个字段却清空了其他字段」——要么严格实现全量替换，要么改用 `PATCH` 并写清语义。

| 场景 | 状态码 | 备注 |
| --- | --- | --- |
| 查询成功 | 200 | 带表示 |
| 创建成功 | 201 + `Location` | 指向新资源 |
| 异步已接受 | 202 + 任务 URI | 配合轮询/webhook |
| 更新成功无返回 | 204 | 不带 body |
| 参数格式错误 | 400 | 字段级错误放 body |
| 未认证/凭证失效 | 401 + `WWW-Authenticate` | 不要用 403 代替 |
| 已认证但无权 | 403 | 重试无意义 |
| 不存在 | 404 | 慎用 410 |
| 状态/唯一键冲突 | 409 | 不要用 400 |
| 语义校验失败 | 422 | 与 400 边界团队统一 |
| 条件请求失败 | 412 | 配合 `If-Match` |
| 限流 | 429 + `Retry-After` | 见第 11 章 |
| 服务端错误 | 500/502/503/504 | 按网关/上游语义区分 |

**边界/代价**：「业务错误一律 200，body 放 code」是反模式——网关、监控、SDK 的重试与告警全部失效。HTTP 码给基础设施看，业务码给业务代码看，两者都要有。

### 4.2 Location、ETag 与 If-Match

**结论**：`Location` 解决「创建后去哪找」，`ETag` + `If-Match` 解决「并发更新不丢写」，是 REST 契约里最容易被省略、出事后才补的三件套。

```http
POST /v1/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOi...
Idempotency-Key: 4b1c9f2e-7d3a-4c1b-9e2f-1a2b3c4d5e6f
Content-Type: application/json

{"sku":"A-1","count":2}

HTTP/1.1 201 Created
Location: /v1/orders/ord_01J8Z3
ETag: "v1"
Content-Type: application/json

{"id":"ord_01J8Z3","status":"PENDING_PAY","total":19900}
```

更新时带 `If-Match: "v1"`；若资源已被改成 `v2`，返回 `412 Precondition Failed`，客户端重读再改。这比在 body 里塞 `version` 更标准，也更难漏。

**边界/代价**：ETag 是表示级的；强 ETag 用于 `If-Match`，弱 ETag（`W/`）不能用于强比较。多实例要用内容哈希或版本号生成，不能用 `mtime`（见 HTTP 语义 §8.3）。

### 4.3 缓存头一句话

公开只读 GET 用 `public, s-maxage=60, stale-while-revalidate=30` + ETag；登录后数据用 `private, no-cache`；敏感数据用 `no-store`。完整规则见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) §5。

---

## 5. 错误模型

### 5.1 统一错误体

**结论**：错误体是调用方最常编程处理的部分，却最常被随手设计。好的错误体要同时满足：机器可分支（稳定 `code`）、人可读（`detail`）、可追踪（`traceId`）、可决策（`retryable`）。

```json
{
  "type": "https://api.example.com/problems/insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "SKU A-1 only has 2 units left, but 5 were requested.",
  "instance": "/v1/orders",
  "code": "ORDER_STOCK_INSUFFICIENT",
  "retryable": false,
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

| 字段 | 作用 | 约束 |
| --- | --- | --- |
| `type` | 问题类型的稳定 URI | 可解析到文档，缺省 `about:blank` |
| `title` | 短摘要 | 同类问题固定，不随实例变 |
| `status` | HTTP 码副本 | 与响应行一致 |
| `detail` | 本次实例说明 | 不泄露内部细节 |
| `instance` | 本次问题 URI | 便于日志关联 |
| `code` | 业务错误码 | 稳定、可枚举 |
| `retryable` | 是否值得重试 | 与 4xx/5xx 不总一致（429 可重试） |
| `traceId` | 链路 ID | 回传客户端，便于报障 |

### 5.2 业务码 vs HTTP 码

| 维度 | HTTP 状态码 | 业务错误码 |
| --- | --- | --- |
| 受众 | 网关、CDN、监控、通用 SDK | 业务前端、合作方 |
| 粒度 | 粗（401/403/409/422） | 细（`ORDER_STOCK_INSUFFICIENT`） |
| 稳定性 | RFC 定义，极稳定 | 团队维护，需版本化 |
| 用途 | 决定重试/告警/缓存 | 决定提示/补偿 |

**结论**：两者都要有，并有一一映射文档。只给 HTTP 码，前端分不清「库存不足」与「优惠券过期」；只给业务码，网关不知道该不该重试。

**边界/代价**：业务码对外发布即契约，**只能新增不能改语义**；不要把动态信息塞进 code（如 `"STOCK_2"`），否则不可枚举、前端无法穷举。

### 5.3 RFC 9457 Problem Details

**结论**：`application/problem+json` 是 IETF 标准错误体（RFC 9457，2023-07 发布，**取代 RFC 7807**），定义 `type`/`title`/`status`/`detail`/`instance` 五个标准成员，并允许扩展成员——上面的示例就是扩展用法。

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json
```

标准成员管通用语义，扩展成员（`code`/`retryable`/`traceId`）承载业务信息；通用网关能理解基础结构，业务客户端再读扩展字段。

**实现注**：Spring Boot 3 的 `ProblemDetail` 文档仍按 RFC 7807 命名，但序列化结构就是 RFC 9457（后者只是前者的修订），对接时不必因命名差异调整错误契约。

**边界/代价**：它不规定业务码体系，也不规定字段级校验错误列表怎么放，需要团队约定（如 `errors: [{field, code, message}]`）。`type` 是可解析 URI，不要指向不可达地址。

### 5.4 可重试标记、追踪 ID 与安全边界

`retryable` 与 `Retry-After` 是契约级重试许可，比让客户端猜状态码可靠；`traceId` 在网关入口生成并贯穿全链路。但 `retryable: true` 只表示「重试可能成功」，**不表示重试安全**——非幂等操作仍需 `Idempotency-Key`。

| 泄露内容 | 风险 | 正确做法 |
| --- | --- | --- |
| 堆栈、SQL、内部类名 | 暴露实现与攻击面 | 详情进日志，响应只给 `traceId` |
| 内部 host/依赖服务名 | 内网拓扑泄露 | 统一文案 |
| 用户是否存在 | 账号枚举 | 登录/找回统一「凭证无效」 |
| 资源是否存在（越权） | 对象枚举 | 无权与不存在统一 404 |
| 详细校验规则 | 构造绕过 | 只给字段提示 |

**实践**：4xx 可详细（调用方要修正），5xx 必须模糊（调用方无能为力）。追问「为什么越权返回 404 而不是 403？」——403 确认资源存在，404 不确认，高敏感资源更安全。

---

## 6. 分页

### 6.1 offset/limit 与 keyset

**结论**：`offset/limit` 简单、可跳页，但深分页代价 O(offset)——数据库要扫描并丢弃前 N 行；keyset 用「上一页最后一行的排序键」定位，走索引，代价与页码无关。

```sql
-- offset：简单，但深分页越来越慢
SELECT id, order_no, status, total FROM orders
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 100000;

-- keyset：cursor 编码上一页最后一行的 (created_at, id)
-- orders.id 是 BIGINT 主键；order_no 是 VARCHAR 业务单号
SELECT id, order_no, status, total FROM orders
WHERE (created_at, id) < ('2026-11-30 10:00:00', 123456)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

```json
{
  "items": [
    {"id": "ord_01J8Z3", "status": "PENDING_PAY", "total": 19900}
  ],
  "nextCursor": "eyJjcmVhdGVkQXQiOiIyMDI2LTExLTMwVDEwOjAwOjAwWiIsImlkIjoxMjM0NTZ9",
  "hasMore": true
}
```

| 维度 | offset/limit | cursor/keyset |
| --- | --- | --- |
| 深分页性能 | 差（O(offset)） | 好（O(limit)） |
| 跳页 | 支持 | 不支持，只能上/下一页 |
| 数据漂移 | 有（插入/删除导致重复或漏项） | 基本没有 |
| 总数 | 可给，但 `COUNT(*)` 贵 | 通常不给，或异步/近似 |
| 适用 | 后台、小数据、需跳页 | 信息流、导出、大表遍历 |

**机制**：cursor 应是**不透明字符串**（base64 编码排序键 + 方向 + 版本），客户端不得解析；这样服务端能换排序字段、加签名、做兼容。本例 `orders.id` 是 BIGINT 主键、`order_no` 是 VARCHAR 业务单号；对外 `id` 是不透明串（映射 `order_no`，如 `ord_01J8Z3`），cursor 内部编码的 tie-breaker 是 BIGINT `id`，不对外暴露。

**边界/代价**：offset 有数据漂移；`COUNT(*)` 大表全扫描。keyset 不支持跳页，且要求排序键唯一。

### 6.2 确定性排序与导出

**结论**：任何分页接口都必须在契约里声明**完整排序**，且排序键组合唯一。只按 `created_at` 排序时，同毫秒多行顺序不确定，翻页必然重复/漏项——必须加唯一 tie-breaker（如 `id`）。

| 需求 | 方案 | 代价 |
| --- | --- | --- |
| 需要总数 | `COUNT(*)` 精确统计 | 大表全扫描，可缓存/近似 |
| 只要「还有下一页」 | 多取一条算 `hasMore` | 无总数 |
| 后台深分页 | 限制最大页 / 改 cursor / 异步导出 | 体验妥协 |
| 全量导出 | 202 + 任务 + 分片文件 + 签名 URL | 实现复杂，避免长连接超时 |
| 大数据遍历 | keyset + 稳定排序 + 批上限 | 不支持随机跳页 |

**追问**：「深分页加索引能解决吗？」不能——`OFFSET` 语义要求数据库「数过」前 N 行，索引只能加速定位，不能消除计数；keyset 才能把代价变成 O(limit)。

---

## 7. 幂等与重试契约

> 幂等的实现手段（唯一键、Token、状态机、版本号、结果缓存）见 [幂等与去重](../distributed-systems/idempotency-and-dedup.md)，本节只讲接口契约层。

### 7.1 Idempotency-Key：Stripe 式契约

**结论**：对 `POST` 这类语义上不幂等的写接口，事实标准是客户端携带 `Idempotency-Key`。以下行为按 Stripe 官方文档核验（API v1 语义）：

| 要素 | Stripe 行为 | 契约含义 |
| --- | --- | --- |
| 键来源 | 客户端生成，建议 UUIDv4 或高熵串，≤255 字符 | 重试之间必须复用同一键 |
| 键内容 | 不要用邮箱等敏感数据 | 键会进日志/存储 |
| 请求指纹 | 同键但参数不同 → 返回错误 | 防止键误用被当成幂等成功 |
| 结果缓存 | 端点开始执行后保存状态码 + 响应体（含 500），至少 24 小时 | 重试拿到与首次一致的响应 |
| 并发同键 | 与执行中请求冲突 → 不保存、返回冲突，可稍后重试 | 避免两个并发请求都执行 |
| GET/DELETE | 不需要键（本身幂等） | 不要给读接口加无意义键 |
| v2 差异 | 重试会续做未完成的工作，而非重放首次结果 | 采用哪种语义必须写进文档 |

**机制**：服务端按 `scope + key` 唯一约束抢占记录，执行业务后保存结果；重复请求命中记录则重放或返回冲突。作用域通常是「租户 + 端点」，避免不同接口的键互相碰撞；存储与并发骨架见 [幂等与去重 §9](../distributed-systems/idempotency-and-dedup.md)。

**边界/代价**：键有 TTL（Stripe 24h），过期后同键按新请求处理——**过期策略必须公开**。结果缓存占存储；并发冲突 409 时客户端要能区分「稍后重试」与「参数错误」。

**实践**：OpenAPI 里把写接口的 `Idempotency-Key` 声明为 `required`，把 409/422 语义写进 `description`；SDK 把键的生成放在**重试循环外**。追问「服务端能否自己生成键？」不能——服务端无法区分「重试」与「用户真的下了两单」。

### 7.2 可重试矩阵与重试预算

| 方法 | 可自动重试 | 前提 |
| --- | --- | --- |
| GET / HEAD | ✅ | 无副作用 |
| PUT | ✅ | 实现确实是整体替换 |
| DELETE | ✅ | 重复删除状态一致 |
| POST | ❌（默认） | 必须带 `Idempotency-Key` 或业务唯一键 |
| PATCH | ❌（默认） | 补丁格式幂等才可重试 |

**结论**：重试是契约的一部分。接口文档要声明建议超时、可重试状态码（429/503/504）；客户端要遵守指数退避 + 抖动 + 重试预算（如不超过总请求 10%）；网关对非幂等 POST 必须禁止自动重试。

超时分层、重试风暴与预算见 [RPC 与服务治理](../distributed-systems/rpc-and-service-governance.md) §6 与 [限流与熔断](../distributed-systems/rate-limiting-and-circuit-breaking.md)。

---

## 8. 版本与兼容

### 8.1 版本放在哪里

| 方式 | 示例 | 优点 | 缺点 |
| --- | --- | --- | --- |
| URI 版本 | `/v1/orders` | 直观、易路由、易缓存、易观测 | URL 变长，版本污染资源标识 |
| Header 版本 | `X-API-Version: 2026-11-30` | URL 稳定，可日期化 | 不直观，缓存需 `Vary`，调试多带头 |
| 媒体类型版本 | `Accept: application/vnd.example.v2+json` | 符合内容协商，同 URL 多表示 | 复杂，工具/网关支持差 |
| 查询参数 | `?version=2` | 简单 | 污染缓存键，不推荐 |

**结论**：对外 API 优先 **URI 版本**（最不易出错、最好观测）；同一资源多表示才用媒体类型版本；Header 版本适合内部或日期化 API（如 Stripe 的 `Stripe-Version`）。

**边界/代价**：URI 版本让同一资源有两个 URL，缓存/文档/SDK 都要维护两份；Header 版本忘记带头就落到默认版本，升级时容易「以为升了其实没升」。

### 8.2 语义化版本 vs 契约版本

| 概念 | 回答的问题 | 例子 |
| --- | --- | --- |
| SemVer | 这个**制品/库**是否兼容 | SDK `2.3.1`：major 破坏、minor 新增、patch 修复 |
| 契约版本 | 这个**接口**对调用方承诺了什么 | API `v2`：字段/语义/错误码的兼容集合 |
| 文档版本 | OpenAPI 文件本身的版本 | `info.version: 1.4.0` |

**结论**：不要用 SDK 的 SemVer 代替 API 契约版本。`v2` 是兼容承诺，不是「第二次发布」；`info.version` 可以频繁递增，`v2` 只在破坏性变更时变。

### 8.3 兼容性规则

| 变更 | 兼容？ | 说明 |
| --- | --- | --- |
| 新增可选字段 | ✅ | 旧客户端忽略未知字段 |
| 新增枚举值 | ⚠️ | 旧客户端穷举 switch 可能失败，需 default |
| 新增必填请求字段 | ❌ | 旧客户端不传会失败 |
| 删除/重命名字段 | ❌ | 等价于删旧加新 |
| 改字段类型 | ❌ | 解析/精度问题 |
| 改语义/单位 | ❌ | 最隐蔽的破坏（金额元→分） |
| 改默认值 | ⚠️ | 行为变化，需评估 |
| 改错误码语义 | ❌ | 客户端分支失效 |
| 放宽校验 | ✅（通常） | 旧请求仍合法 |
| 收紧校验 | ❌ | 旧请求可能被拒 |
| 新增端点/可选参数 | ✅ | 不影响存量 |

**结论**：黄金规则是「**只加不改**」：新增字段、端点、可选参数安全；删除、重命名、改类型、改语义破坏。**枚举扩展是灰区**——服务端可加，消费端必须防御。

**机制**：服务端在文档里声明「枚举可能扩展」，客户端必须有 `UNKNOWN`/default 分支并能容忍未知值。若业务上「未知状态」不可接受（如支付状态），就不能靠枚举扩展，必须版本化或能力协商。

### 8.4 弃用流程

**结论**：弃用不是「发公告然后删」，而是可观测、可协商、有截止日期的流程。标准头提供机器可读信号：

| 头 | 规范 | 作用 |
| --- | --- | --- |
| `Deprecation` | RFC 9745（2025-03） | 声明资源已/将弃用，值是日期（结构化字段，如 `@1688169599`） |
| `Sunset` | RFC 8594（2019-05，Informational） | 声明预计何时不可用（HTTP-date） |
| `Link: <...>; rel="deprecation"` | RFC 8288 | 指向弃用说明文档 |

```http
HTTP/1.1 200 OK
Deprecation: @1767225600
Sunset: Thu, 01 Jan 2026 00:00:00 GMT
Link: <https://developer.example.com/deprecation/v1>; rel="deprecation"; type="text/html"
```

RFC 9745 明确：**弃用本身不改变资源行为**，只是提示；`Sunset` 时间不得早于 `Deprecation` 时间。

**边界/代价**：这些头只是信号，很多客户端/网关会忽略。必须配合文档公告、邮件/站内信、**按调用方统计用量**、迁移指南、灰度下线。只发头不跟踪用量，等于没做弃用。

### 8.5 双版本并行

```mermaid
flowchart LR
    A["v1 在线"] --> B["v2 发布（新增字段/端点）"]
    B --> C["双版本并行：网关按路径/Header 分流"]
    C --> D["监控 v1 调用量与调用方"]
    D --> E{"v1 调用量降到阈值？"}
    E -- 否 --> F["通知未迁移方 + 提供迁移工具"]
    F --> D
    E -- 是 --> G["v1 分阶段返回 410 / 下线"]
    G --> H["归档 6 个月"]
```

两版共享同一领域模型，差异放适配层（DTO 转换、字段映射、错误码转换）；数据库向前兼容：新增字段可空、旧字段保留到 v1 下线后再删。双版本成本是两套测试/文档/监控，**必须设定明确的 Sunset 日期并执行**。

**实践**：破坏性变更优先「新增 v2 端点」而不是「原端点改行为」；只新增字段直接在 v1 加，不必开 v2。追问「什么时候必须开新版本？」——删除/重命名字段、改语义、改鉴权模型、改错误码体系等无法兼容的变更。

---

## 9. 契约优先与治理

### 9.1 OpenAPI 作为单一事实源

**结论**：OpenAPI 应是接口的唯一事实源：文档、Mock、SDK、契约测试、网关配置都从它生成，而不是各自维护。

```yaml
openapi: 3.1.0
info: { title: Order API, version: 1.4.0 }
paths:
  /v1/orders:
    post:
      operationId: createOrder
      parameters:
        - { name: Idempotency-Key, in: header, required: true,
            schema: { type: string, maxLength: 255 } }
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/CreateOrder' }
      responses:
        '201':
          description: Created
          headers:
            Location: { schema: { type: string, format: uri } }
            ETag: { schema: { type: string } }
        '409': { $ref: '#/components/responses/Problem' }
components:
  responses:
    Problem:
      description: RFC 9457 problem details
      content:
        application/problem+json:
          schema: { $ref: '#/components/schemas/Problem' }
```

`operationId` 是 SDK 方法名来源；`components` 复用 schema；`responses` 声明所有错误码而不只是 200。OpenAPI 3.1 起 schema 对齐 JSON Schema 2020-12；3.2 新增 `query` 操作（HTTP QUERY，RFC 10008）、`in: querystring`、`$self` 等。

错误 schema 以 RFC 9457 为准；Spring Boot 3 的 `ProblemDetail` 文档仍按 RFC 7807 命名、结构一致，命名差异说明见 5.3。

**边界/代价**：OpenAPI 描述不了「幂等」「顺序保证」「SLA」这些运行时契约，需要 `description`/扩展字段或独立文档；代码扫描生成的 OpenAPI 常缺错误响应与示例，要人工补齐。

### 9.2 protobuf 的字段编号纪律

**结论**：Protobuf 兼容性完全建立在字段编号上：编号一旦使用，永不修改、永不复用；删除字段必须 `reserved`。序列化与 wire format 见 [RPC 与服务治理](../distributed-systems/rpc-and-service-governance.md) §2，这里只给契约纪律。

```proto
syntax = "proto3";
package order.v2;

service OrderService {
  rpc CreateOrder(CreateOrderRequest) returns (Order);
  rpc WatchOrder(WatchOrderRequest) returns (stream OrderEvent);
}

message CreateOrderRequest {
  string sku = 1;
  int32 count = 2;
  string idempotency_key = 3;
}

message Order {
  string order_id = 1;
  string status = 2;
  int64 amount_cents = 3;
  reserved 4;            // 原 string remark = 4，已删除，编号封存
  reserved "remark";
  string currency = 5;   // 新增：旧客户端忽略，新客户端读旧报文得空值
}
```

**边界/代价**：`reserved` 只防本文件内复用，防不住别的 proto 用了同一编号——跨团队共享编号空间要靠 registry/lint；「wire 兼容」也不等于「源码兼容」（给 enum 加值会让穷举 switch 编译失败）。

### 9.3 buf lint 与 breaking 检测

**结论**：契约治理要进 CI，而不是靠人肉 review。`buf` 提供 lint（命名/结构规范）与 breaking（与基线对比）两类检查，能在合并前拦住破坏性变更。

```bash
buf lint
buf breaking --against '.git#branch=main'
```

| 检查 | 拦什么 | 典型规则 |
| --- | --- | --- |
| `buf lint` | 命名、包结构、字段风格 | 包名与目录一致、字段 snake_case、enum 前缀 |
| `buf breaking` | 删字段、改类型、复用编号、改 RPC 签名 | `FIELD_NO_DELETE`、`FIELD_SAME_TYPE`、`MESSAGE_NO_DELETE` |

**边界/代价**：breaking 只能发现**结构**破坏，发现不了「语义变了但类型没变」（`amount` 从元改成分）；语义变更要靠 API Review 与契约测试。

### 9.4 契约测试、Mock 与 SDK

**结论**：契约测试验证「提供方是否仍满足消费方期望」，不是「内部逻辑对不对」。Pact 是消费者驱动契约（CDC）的代表。

```text
Consumer 测试 → 生成 pact（请求/响应对） → 上传 Pact Broker
Provider CI → 回放 pact，验证真实响应 → 不匹配则构建失败
```

| 产物 | 来源 | 价值 |
| --- | --- | --- |
| Mock server | OpenAPI/proto | 前端在实现完成前联调 |
| SDK | OpenAPI Generator / protoc / codegen | 消除手写客户端，统一重试/鉴权 |
| 文档站 | OpenAPI + Redoc/Scalar | 文档与代码同步 |
| 网关配置 | OpenAPI 路由/限流声明 | 减少手工漂移 |

**边界/代价**：契约测试不替代端到端测试；消费方期望过细会锁死提供方，过粗会漏关键字段。生成的 SDK 常「能用不好用」，需要薄封装；Mock 示例数据不维护会漂移。

### 9.5 API Review 清单与目录

| 类别 | 检查项 |
| --- | --- |
| 命名 | 名词复数、层级 ≤2、字段风格统一 |
| 方法/状态码 | 语义正确、错误码覆盖 4xx/5xx、201 带 Location |
| 错误模型 | Problem Details + 业务码 + traceId，5xx 不泄露细节 |
| 分页 | 确定性排序、深分页方案、上限声明 |
| 幂等 | 写接口有 Idempotency-Key 或业务唯一键 |
| 版本 | 破坏性变更走新版本、兼容规则检查 |
| 安全 | 对象级鉴权、字段级授权、不信任客户端 tenantId |
| 性能 | 批量上限、字段裁剪、缓存头、P99 预算 |
| 文档 | OpenAPI 可 lint、示例可运行、弃用策略明确 |

**结论**：接口多了以后，「谁负责、SLA 多少、配额多少」本身就是契约。API 目录（可搜索、避免重复造轮子）、Owner（故障认领/评审/下线决策）、SLA/SLO（调用方预期）、配额（防单租户打爆）、生命周期状态（实验/正式/弃用）都应登记在开发者门户，并从 OpenAPI 自动同步——目录建起来就过期是最常见的失败。

---

## 10. 认证与授权边界

### 10.1 认证机制对比

| 机制 | 适用 | 优点 | 代价 |
| --- | --- | --- | --- |
| OAuth2 授权码 + OIDC | 第三方登录、开放平台 | 标准、可委托、同意页 | 流程复杂、token 管理 |
| JWT（Bearer） | 服务间、前后端分离 | 无状态、跨域友好 | 吊销难、payload 不可放敏感数据 |
| mTLS | 服务间零信任 | 双向证书、强身份 | 证书轮转、运维复杂 |
| API Key | 合作方、简单开放 API | 简单、易计量 | 泄露风险高、粒度粗、需轮换 |

TLS 握手与证书链见 [HTTPS 与 TLS](../network/https-and-tls.md)；OAuth2/OIDC 与服务间身份见 [RPC 与服务治理](../distributed-systems/rpc-and-service-governance.md) §7。

### 10.2 scope 设计

**结论**：scope 按「资源 + 动作」设计，最小权限，与端点一一对应；不要 `admin` 万能 scope，也不要过粗的 `read/write`。

```text
orders:read       读取订单
orders:write      创建/修改订单
orders:cancel     取消订单（独立动作）
payments:refund   退款（高敏感，单独 scope）
```

| 反模式 | 问题 |
| --- | --- |
| `scope=all` | 一旦泄露全盘失守 |
| `scope=read` 覆盖所有资源 | 无法按资源授权 |
| scope 与端点不对应 | 授权检查漏端点 |
| 把租户 ID 放 scope | 租户多了 scope 爆炸 |

scope 是粗粒度授权；「这个用户能不能操作这个订单」必须在业务层做对象级校验，不能靠 scope 兜底。

### 10.3 BOLA/IDOR：API 安全第一风险

**结论**：OWASP API Security Top 10 – 2023 把 **API1: Broken Object Level Authorization（BOLA）** 列为第一风险：接口用客户端传来的对象 ID 直接查数据，却不校验「当前用户是否有权访问这个对象」。

```http
GET /v1/orders/ord_9988 HTTP/1.1
Authorization: Bearer <用户 A 的 token>
```

若服务端只校验 token 有效，然后 `SELECT * FROM orders WHERE order_no='ord_9988'`，用户 A 就能读到用户 B 的订单——这就是 BOLA（也叫 IDOR）。

| 防御 | 做法 |
| --- | --- |
| 每个带 ID 的入口做对象级鉴权 | 查询条件带 `owner_id = currentUser` 或租户条件 |
| 不信任客户端传的 tenantId/userId | 从 token/session 取身份，客户端传的只做交叉校验 |
| 统一 404 | 无权与不存在不区分，防枚举 |
| 自动化测试 | 两个用户交叉访问对方资源，断言 403/404 |

**多租户边界**：租户识别在网关完成——网关从 token 的 `tid` 解析出租户并写入内部可信上下文；BFF 不重新解析 token，只消费该上下文。业务层做双源校验：token 中的 `tid` 必须与路由/资源归属的租户一致，不一致按越权处理（404/403），不能只信客户端传的 `tenantId`。

**边界/代价**：对象级鉴权侵入每个查询，容易漏。工程上收敛到**数据访问层**（Repository 强制带租户/owner 条件）或**授权中间件**，而不是每个 Controller 手写。多租户方案见 [多租户与安全](multi-tenancy-security-and-cost.md)。

### 10.4 属性级授权与批量赋值

**结论**：OWASP API3:2023 合并了「过度数据暴露」与「批量赋值」：响应返回不该返回的字段，或请求把不该改的字段（`role`、`balance`）绑进实体。

| 问题 | 例子 | 防御 |
| --- | --- | --- |
| 过度暴露 | 返回用户对象带 `passwordHash` | 响应 DTO 白名单，不直接序列化实体 |
| 批量赋值 | `PATCH /users/me {"role":"admin"}` 被直接绑定 | 请求 DTO 白名单 + 字段级授权 |

对外响应永远用专门 DTO；字段级权限（如只有管理员能看 `internalNote`）在序列化层做，不是前端隐藏。追问「前端不显示就算安全吗？」不算——攻击者直接调接口。

---

## 11. 限流与配额契约

### 11.1 配额维度与 429

| 维度 | 例子 | 目的 |
| --- | --- | --- |
| 租户 | 每客户 1000 QPS | 防大客户挤占 |
| 用户 | 每用户 10 QPS | 防单用户刷 |
| 接口 | `/search` 5 QPS | 保护高成本端点 |
| 全局 | 集群总容量 | 保护下游 |
| 周期 | 每秒/每天/每月 | 与计费对齐 |

算法（令牌桶、滑动窗口、漏桶）与分布式限流实现见 [限流、熔断与降级](../distributed-systems/rate-limiting-and-circuit-breaking.md)。

**结论**：触发限流返回 `429 Too Many Requests`（RFC 6585），并带 `Retry-After`（秒数或 HTTP-date）；不带这个头，客户端只能盲目重试，反而加剧拥塞。

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/problem+json

{"type":"https://api.example.com/problems/rate-limited","title":"Rate limit exceeded","status":429,"retryable":true,"traceId":"..."}
```

**边界**：429 是「你太快了」，503 是「我暂时不行」（过载/维护），两者都可带 `Retry-After`，监控告警要分开。

### 11.2 配额头与计费

| 头 | 状态 | 说明 |
| --- | --- | --- |
| `Retry-After` | RFC 9110（429 场景见 RFC 6585） | 标准，必须支持 |
| `RateLimit-Limit` / `Remaining` / `Reset` | IETF 草案 | 尚未成为 RFC，可作增强 |
| `X-RateLimit-*` | 厂商私有 | 兼容历史，不要当唯一契约 |

配额要写进契约文档（多少、按什么维度、超了怎么办、是否计费），响应头尽量暴露剩余量。计费口径要明确：**幂等重放不计费、4xx 客户端错误不计费、5xx 服务端错误不计费**，否则合作方会因重试被重复扣费而投诉。

---

## 12. 流式与实时接口

### 12.1 选型

| 维度 | SSE | WebSocket | gRPC streaming |
| --- | --- | --- | --- |
| 方向 | 单向（服务端→客户端） | 双向 | 四种模式 |
| 协议 | HTTP | Upgrade 后独立帧 | HTTP/2 |
| 浏览器 | 原生 EventSource | 原生 WebSocket | 需 grpc-web |
| 重连 | 内置 + `Last-Event-ID` | 自行实现 | 重启流 + resumeToken |
| 代理友好 | 好（关 buffering） | 中 | 中（需 HTTP/2 端到端） |
| 适用 | 通知、进度、LLM 输出 | 聊天、协同 | 服务间流式、大文件 |

协议细节见 [WebSocket、SSE 与实时通信](../network/websocket-sse-and-realtime.md)，本节只讲契约。

### 12.2 错误处理与断点续传

**结论**：流式错误分两阶段：**建流前**用 HTTP 状态码（401/403/429/5xx），**建流后**只能靠流内事件；契约必须定义错误事件格式与结束方式。

```text
event: message
id: 1024
data: {"type":"progress","percent":42}

event: error
data: {"code":"UPSTREAM_TIMEOUT","message":"...","retryable":true}

event: done
data: {"status":"COMPLETED"}
```

| 阶段 | 表达方式 | 注意 |
| --- | --- | --- |
| 建流前 | HTTP 状态码 + Problem Details | 还能返回正常错误体 |
| 建流后 | 流内 `error` 事件 + 关闭 | HTTP 已是 200，改不了 |
| gRPC | trailer 的 `grpc-status` | 即使已发部分消息，最终状态在 trailer |
| 结束 | 显式 `done` 或正常关闭 | 客户端要能区分「正常结束」与「断线」 |

**边界**：很多客户端只监听 `message`，不处理 `error`/`done`，流断了却以为还在跑；SDK 要封装好。

**断点续传**：可恢复的流必须给每个事件单调递增 ID，客户端重连时带上最后 ID，服务端从之后继续发。SSE 用 `id:` + `Last-Event-ID`；WebSocket/gRPC 用业务 `resumeToken`/`lastSeq`。

| 要素 | 契约要求 |
| --- | --- |
| 事件 ID | 单调、可比较、跨重连稳定 |
| 回放窗口 | 服务端保留多久（如 5 分钟），超窗口要求全量刷新 |
| 幂等 | 重放事件客户端按 ID 去重 |
| 心跳 | 定期 `ping`/注释行，防中间层空闲超时 |

**边界**：回放要缓存事件，窗口越大成本越高；跨实例重连要路由到有缓存的节点，或把事件放共享存储。

---

## 13. 网关与 BFF 视角

### 13.1 职责边界与聚合链路

**结论**：网关只做横切与转发（认证、限流、路由、租户识别、观测），不做业务聚合；BFF 负责按端聚合、裁剪与协议适配（REST ↔ gRPC）。两者都不承载核心业务逻辑；GraphQL 是聚合的另一种实现，取舍见 2.3。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant G as 网关
    participant B as BFF
    participant O as Order 服务
    participant P as Payment 服务
    C->>G: GET /home/orders
    G->>G: 认证 / 限流 / 路由 / 租户识别
    G->>B: 转发（不聚合）
    B->>O: gRPC ListOrders
    B->>P: gRPC GetPaymentSummary
    O-->>B: orders
    P-->>B: payment
    B->>B: 聚合成端需要的形状
    B-->>C: 200 + JSON
```

**边界/代价**：每加一层多一跳延迟、一处故障点、一份契约。聚合失败要定义降级语义（部分缺失返回 200 + `partial: true`，还是整体 503），不能默认全有全无。

### 13.2 超时预算、字段裁剪与 BFF 所有权

**结论**：网关必须把总预算往下传（deadline propagation），而不是每层各设固定超时；否则上游已放弃，下游还在傻算。

| 层 | 预算示例 |
| --- | --- |
| 客户端 | 3s |
| 网关 | 2.5s（留 500ms 回传） |
| BFF | 2s |
| 服务 | 1.5s |
| DB/下游 | 1s |

重试会消耗预算：`总预算 ≥ 首超时 × (1 + 重试次数)`；**非幂等请求禁止网关自动重试**。

**字段裁剪**：`GET /v1/orders?fields=id,status,total` 让客户端只取需要的字段，降低带宽与序列化成本。字段裁剪会让缓存键变多，建议只对高频大响应开放，并限制可选字段集合。

**BFF 所有权**：按端（Web/App/小程序）或业务域拆分，由对应前端团队 owning；不要做「万能 BFF」——它会变成新的单体。与服务拆分的关系见 [可扩展与服务拆分](scalability-and-service-decomposition.md)。

---

## 14. 性能相关设计

### 14.1 批量、压缩与缓存友好

| 手段 | 效果 | 代价 |
| --- | --- | --- |
| 批量接口 | 治客户端循环调用 | 单请求资源放大，需上限 |
| 批量查询/DataLoader | 治服务端循环查库 | 代码复杂度 |
| gzip/br/zstd | 文本体积降 60%～90% | CPU、压缩炸弹风险 |
| 字段裁剪 | 只传需要的字段 | 缓存键变多 |
| 分页/流式 | 控制单响应大小 | 客户端要翻页/处理流 |

压缩算法与 BREACH 边界见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md) §4.4。

**缓存友好**：要 CDN/浏览器缓存，必须 **GET + 稳定 URL + 明确新鲜度 + 正确 `Vary` + ETag**；带用户身份的数据用 `private`，不要试图共享缓存。`POST /graphql` 需 persisted query 才能缓存；URL 带随机数/时间戳则永不命中。

### 14.2 P99 预算分配

**结论**：接口 P99 预算应自上而下分配，而不是「先写完再看多快」。先定端到端目标（如 300ms），再拆给网关、鉴权、服务、DB、下游。

| 环节 | 预算示例 | 优化手段 |
| --- | --- | --- |
| 网络 RTT | 50ms | CDN、就近接入、HTTP/2 |
| 网关 | 10ms | 轻量鉴权、连接复用 |
| BFF 聚合 | 20ms | 并行调用 |
| 业务服务 | 100ms | 缓存、批量、异步 |
| DB | 60ms | 索引、分页、读写分离 |
| 序列化/传输 | 30ms | 字段裁剪、压缩 |
| 余量 | 30ms | 抖动/重试 |

**边界**：预算是统计目标不是硬上限；P99 达标不代表没有长尾，要同时看 P99.9 与错误率，并把慢查询/慢下游单独打点。

---

## 15. 案例：订单 API 从 v1 到 v2

### 15.1 v1 的现状与问题

```http
GET /api/getOrders?page=1&size=20
POST /api/createOrder
```

```json
{"code": 0, "msg": "ok", "data": {"orderList": [{"orderNo": "O1001", "status": "待支付", "total": 19900}], "total": 10234}}
```

| 问题 | 后果 |
| --- | --- |
| RPC 风格路径 | 无法利用 HTTP 缓存/条件请求 |
| offset 分页 + `COUNT(*)` | 深分页慢、总数贵 |
| 所有响应 200 + `code` | 网关无法重试/告警 |
| 无 `Idempotency-Key` | 超时重试重复下单 |
| `status` 是中文/魔法值 | 难分支、无法扩展 |
| 无 ETag | 并发更新丢写 |

### 15.2 v2 的变更与兼容策略

| 变更 | 类型 | 兼容策略 |
| --- | --- | --- |
| `/v2/orders` 资源化路径 | 新增端点 | 与 v1 并行 |
| cursor 分页 | 破坏性（分页模型变） | v2 新契约 |
| `status` 改枚举 | 破坏性 | v2 新字段/端点 |
| `total` 从数字改为 `{amount,currency}` | 破坏性（金额结构变） | v2 新结构 |
| `Idempotency-Key` 必填 | 破坏性（请求契约变） | v2 强制，v1 保持可选 |
| RFC 9457 错误体 | 破坏性（错误结构变） | v2 启用 |
| ETag + `If-Match` | 新增能力 | v1 也可加（向后兼容） |
| `Deprecation`/`Sunset` 头 | 新增 | v1 响应加 |

```http
POST /v2/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer ...
Idempotency-Key: 4b1c9f2e-7d3a-4c1b-9e2f-1a2b3c4d5e6f
Content-Type: application/json

{"sku":"A-1","count":2}

HTTP/1.1 201 Created
Location: /v2/orders/ord_01J8Z3
ETag: "v1"

{"id":"ord_01J8Z3","status":"PENDING_PAY","total":{"amount":19900,"currency":"CNY"}}
```

### 15.3 迁移与下线时间线

```mermaid
flowchart LR
    T0["T0：发布 v2 + v1 加 Deprecation/Sunset 头"] --> T1["T0+1 月：文档/邮件/迁移指南"]
    T1 --> T2["T0+2 月：监控 v1 调用方，逐个触达"]
    T2 --> T3["T0+4 月：v1 写接口返回 410（读仍可用）"]
    T3 --> T4["T0+6 月：v1 全部 410，归档 6 个月"]
    T4 --> T5["T0+12 月：删除 v1 代码与文档"]
```

**机制**：先做加法（v2 端点、v1 弃用头），再做迁移（通知、工具、监控），最后做减法（分阶段 410）。数据库新增字段可空、旧字段保留到 v1 下线后再删，双写/适配层保证两版数据一致。

**边界**：下线最大阻力不是技术，是**不知道谁还在用**。必须按 `appId`/`token`/`User-Agent` 统计调用方并建立「调用方 → 负责人」映射，否则 Sunset 日期是空话。

### 15.4 复盘

| 做对的 | 可改进的 |
| --- | --- |
| 破坏性变更走新版本，v1 不动 | v1 的 `code` 体系拖太久才统一 |
| 先加弃用头再下线，给足 6 个月 | 早期没统计调用方，前两月通知靠猜 |
| ETag 在 v1 就补上（向后兼容） | `nextCursor` 一开始可解析，后来才改不透明 |
| 契约测试覆盖 v1/v2 关键路径 | 文档站与 OpenAPI 一度不同步 |

---

## 16. 高频追问集

**Q1：REST、gRPC、GraphQL 怎么选？**
按调用方与需求：对外/浏览器/要 HTTP 缓存 → REST；内部多语言/强契约/流式/高性能 → gRPC；多端字段差异大、图状聚合 → GraphQL（接受 N+1、鉴权、缓存三难题）；全栈 TS 小团队 → tRPC。成熟系统常组合：内部 gRPC + 外部 REST + BFF。

**Q2：为什么接口要先设计再实现？**
接口是最贵的契约，修改成本随依赖方上升。契约优先让前后端并行、Mock 先行、评审前置、schema diff 进 CI，避免实现绑架接口。探索期可例外，转正前必须补契约。

**Q3：GraphQL 的 N+1 怎么解决？**
每个字段一个 resolver 导致逐条查询；用 DataLoader 按 key 批量合并、resolver 批量查库、监控单请求 DB 调用数。还要防深层嵌套/超宽查询：深度限制、复杂度计费、超时。

**Q4：为什么错误体要同时有 HTTP 码和业务码？**
HTTP 码给网关/监控/SDK 决定重试、告警、缓存；业务码给前端/合作方做精细分支。只给 HTTP 码分不清业务原因，只给业务码基础设施无法决策。推荐 RFC 9457 Problem Details + `code`/`retryable`/`traceId`。

**Q5：offset 和 cursor 分页怎么选？**
offset 简单可跳页，但深分页 O(offset)、有数据漂移、`COUNT(*)` 贵；cursor/keyset 走索引、深分页稳定，但不支持跳页、通常不给总数。后台小数据用 offset，信息流/大表/导出用 cursor。无论哪种，排序键必须唯一确定。

**Q6：为什么分页必须有确定性排序？**
排序键不唯一时数据库对同值行顺序不确定，两次查询的「第 N 行」可能不同，导致重复/漏项。用业务排序键 + 唯一键（如 `created_at, id`）做 tie-breaker。

**Q7：Idempotency-Key 的关键设计点？**
客户端生成、重试间复用、≤255 字符、高熵；服务端按 scope+key 唯一约束，保存首次结果（Stripe 至少 24h），同键不同参数报错，并发同键返回冲突；GET/DELETE 不需要。作用域、TTL、失败语义要写进文档，SDK 把键生成放在重试循环外。

**Q8：新增枚举值算兼容吗？**
服务端算兼容（旧客户端应忽略未知值），但客户端把枚举当封闭集合穷举就会崩。契约要声明「枚举可扩展」，客户端必须有 `UNKNOWN`/default 分支；支付等不能容忍未知状态的场景改用版本化/能力协商。

**Q9：怎么优雅地下线一个 API 版本？**
先加 `Deprecation`（RFC 9745）与 `Sunset`（RFC 8594）头和 `Link rel="deprecation"`，再通知、给迁移工具、按调用方监控用量，最后分阶段 410。关键是知道「谁还在调」，否则 Sunset 没有执行力；双版本并行要有明确截止日期。

**Q10：BOLA 是什么，怎么防？**
Broken Object Level Authorization，OWASP API Top 10 2023 第一风险：接口用客户端传的对象 ID 查数据但不校验归属。防御：每个带 ID 的入口做对象级鉴权、从 token 取身份不信任客户端 tenantId、无权与不存在统一 404、双用户交叉测试；收敛到数据访问层/授权中间件。

**Q11：网关重试要注意什么？**
只对幂等请求自动重试；非幂等 POST 禁止或要求 Idempotency-Key；重试预算算进总超时（总预算 ≥ 单次超时 × (1+重试次数)）；指数退避 + 抖动 + 全局预算，并与熔断联动。

**Q12：流式接口怎么处理错误和断线？**
建流前用 HTTP 状态码 + Problem Details；建流后用流内 `error` 事件 + 显式 `done`；gRPC 用 trailer 的 `grpc-status`。可恢复流给每个事件单调 ID，SSE 用 `Last-Event-ID` 自动重连，WebSocket/gRPC 用业务 resumeToken；服务端要有回放窗口和心跳。

---

## 17. 参考资料

**规范（已核对标题与编号）**

- RFC 9110 · HTTP Semantics（2022-06）：<https://www.rfc-editor.org/rfc/rfc9110>
- RFC 9111 · HTTP Caching（2022-06）：<https://www.rfc-editor.org/rfc/rfc9111>
- RFC 9457 · Problem Details for HTTP APIs（2023-07，**obsoletes RFC 7807**）：<https://www.rfc-editor.org/rfc/rfc9457>
- RFC 8594 · The Sunset HTTP Header Field（2019-05，Informational）：<https://www.rfc-editor.org/rfc/rfc8594>
- RFC 9745 · The Deprecation HTTP Response Header Field（2025-03）：<https://www.rfc-editor.org/rfc/rfc9745>
- RFC 8288 · Web Linking（`Link`/`rel`）：<https://www.rfc-editor.org/rfc/rfc8288>
- RFC 6585 · Additional HTTP Status Codes（429）：<https://www.rfc-editor.org/rfc/rfc6585>
- RFC 6750 · Bearer Token Usage：<https://www.rfc-editor.org/rfc/rfc6750>
- RFC 6749 · OAuth 2.0：<https://www.rfc-editor.org/rfc/rfc6749>；RFC 7519 · JWT：<https://www.rfc-editor.org/rfc/rfc7519>
- RFC 10008 · The HTTP QUERY Method（OpenAPI 3.2 `query` 的依据）：<https://www.rfc-editor.org/rfc/rfc10008>

**契约与工具**

- OpenAPI Specification 3.1 / 3.2（3.2.1，2026-09-10）：<https://spec.openapis.org/oas/latest.html>
- gRPC 官方文档：<https://grpc.io/docs/>
- Protocol Buffers proto3 指南（字段编号、reserved）：<https://protobuf.dev/programming-guides/proto3/>
- GraphQL Specification（September 2026）：<https://spec.graphql.org/>
- Buf（lint / breaking）：<https://buf.build/docs/>
- Pact（消费者驱动契约测试）：<https://docs.pact.io/>

**设计指南与安全**

- Google API Design Guide：<https://cloud.google.com/apis/design>
- Microsoft REST API Guidelines：<https://github.com/microsoft/api-guidelines>
- Stripe API · Idempotent requests：<https://docs.stripe.com/api/idempotent_requests>
- OWASP API Security Top 10 – 2023：<https://api-security.owasp.org/editions/2023/en/0x11-t10>
- OWASP API1:2023 BOLA：<https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/>

**交叉链接**

- 同主题：[系统设计常见面试题总结](summary.md)、[面试方法论与需求澄清](interview-framework-and-requirement-clarification.md)、[可扩展与服务拆分](scalability-and-service-decomposition.md)、[数据建模与存储选型](data-modeling-and-storage-selection.md)、[高并发设计模式](high-concurrency-design-patterns.md)、[可靠性与 SLO](reliability-slo-and-observability.md)、[多租户与安全](multi-tenancy-security-and-cost.md)
- 跨主题：[HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)、[HTTP 版本演进与性能](../network/http-evolution-and-performance.md)、[WebSocket、SSE 与实时通信](../network/websocket-sse-and-realtime.md)、[HTTPS 与 TLS](../network/https-and-tls.md)、[同源策略、CORS 与 Web 安全](../network/cors-and-web-network-security.md)、[幂等与去重](../distributed-systems/idempotency-and-dedup.md)、[RPC 与服务治理](../distributed-systems/rpc-and-service-governance.md)、[限流、熔断与降级](../distributed-systems/rate-limiting-and-circuit-breaking.md)、[Spring MVC 请求处理流程](../backend/java/spring/mvc-request-flow.md)

---

## 18. 附：一页速记

1. **接口是契约**：冻结结构、语义、时序、非功能；改接口成本 ≈ 所有调用方成本之和。契约优先买并行、评审、回归。
2. **风格**：对外/缓存 → REST；内部/多语言/流式 → gRPC；多端聚合/裁剪 → GraphQL（N+1、鉴权、缓存）；全栈 TS → tRPC；组合：内部 gRPC + 外部 REST + BFF。
3. **命名**：名词复数、层级 ≤2、深层关系用查询参数；批量要定义部分成功；动作有独立语义/权限/审计才用 `/orders/{id}/cancel`。
4. **HTTP**：GET 查、POST 建、PUT 全替、PATCH 局部、DELETE 删；201 带 `Location`，ETag + `If-Match` 防丢写，缓存头按敏感度分级。
5. **错误**：HTTP 码给基础设施、业务码给业务代码；RFC 9457（取代 7807）+ `code`/`retryable`/`traceId`；5xx 不泄露细节，越权统一 404。
6. **分页**：offset 可跳页但深分页 O(offset)；cursor/keyset 稳定但不跳页；**排序键必须唯一确定**；总数贵，导出走异步。
7. **幂等**：写接口 `Idempotency-Key`（≤255、UUIDv4、24h、同键不同参报错、并发冲突、GET/DELETE 不需要）；非幂等 POST 禁止网关自动重试。
8. **版本**：对外优先 URI 版本；SemVer 是制品版本、契约版本是兼容承诺；只加不改；枚举可扩展但消费端要 default。
9. **弃用**：`Deprecation`（RFC 9745）+ `Sunset`（RFC 8594）+ `Link rel="deprecation"`；配通知、工具、用量监控、分阶段 410。
10. **治理**：OpenAPI/proto 单一事实源；buf lint/breaking 进 CI；Pact；Mock/SDK；Review 清单；目录 + owner + SLA + 配额。
11. **安全**：OAuth2/OIDC、JWT、mTLS、API Key 按场景选；scope 按资源+动作；**BOLA 是第一风险**——每个带 ID 的入口做对象级鉴权，不信任客户端 tenantId；响应 DTO 白名单。
12. **限流**：按租户/用户/接口配额；429 + `Retry-After`；`RateLimit-*` 仍是草案；幂等重放/4xx/5xx 通常不计费。
13. **流式**：建流前 HTTP 码，建流后 `error`/`done`；gRPC 用 trailer；事件单调 ID + 回放窗口 + 心跳，SSE 用 `Last-Event-ID`。
14. **网关/BFF**：网关管横切、BFF 管聚合裁剪；deadline 逐层传；sparse fieldsets 控体积；BFF 按端/域拆。
15. **性能**：批量治 N+1、压缩/裁剪/分页控体积、GET + ETag 换缓存；P99 预算自上而下分配。

**一句话**

> API 设计的全部功夫，可以压成一句话：**把调用方真正需要的东西写成稳定的契约，把实现细节留在契约之外，再用版本、弃用和治理让这份契约安全地长大**——风格是壳，契约是核。
