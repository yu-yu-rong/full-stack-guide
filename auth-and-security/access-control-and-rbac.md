# 权限模型与访问控制：RBAC、ABAC 与越权防御

> 一句话概括：认证回答「你是谁」，授权回答「你能对什么做什么」——本文讲清 ACL/RBAC/ABAC/ReBAC 四种模型的机制与边界、经典五表与数据权限的落地方式，以及 OWASP A01 背后两种越权（垂直越权与水平越权/IDOR）为什么必须靠分层防御而不是一个注解解决。

预计阅读时间：大约 45 分钟

所属主题：[认证授权与安全常见面试题总结](summary.md)

本文以 ANSI INCITS 359（RBAC 标准）、OWASP Top 10（引用 2021 版官方数据，2025 版对照见 7.2 版本口径注）与 Google Zanzibar 论文（USENIX ATC 2019）为口径基线，标准与论文用「名称+编号」标注；代码示例为 Java/Spring + MyBatis 风格。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开；认证（登录、会话、密码）不在本文展开，见 [认证基础与会话管理](auth-basics-and-session.md)、[密码与凭证存储](password-and-credential-storage.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、4.1~4.3、7.1 | AuthN/AuthZ 分工、三种模型直觉、五表与权限点、越权长什么样 |
| 中级（1~3 年） | 全部，重点 3、4.4、5、7、8 | 模型族演进、三类权限映射、数据权限落地、越权防御编码 |
| 高级（3 年+） | 5.2~5.3、6、9、10 | 行级权限工程化、ABAC 与策略引擎、JWT 放权限的折中、ReBAC |
| 选型/架构 | 2、6.3、8.2、10 | 模型选型边界、策略引擎引入时机、防御分层、Zanzibar 系落地 |

目录：

1. 登录成功 ≠ 什么都能干：四元组与 AuthN/AuthZ 分工
2. 三种模型对比：ACL、RBAC、ABAC
3. RBAC 模型族：RBAC0/1/2/3 与 NIST 标准
4. 经典五表设计与权限判定
5. 数据权限：功能权限管不到的那一半
6. ABAC 与策略引擎：当角色不够用时
7. 越权攻防：A01:2021 的两种形态
8. 防御分层与归属校验编码模式
9. Token 与授权：JWT 里该不该放权限
10. ReBAC 与 Zanzibar：关系型授权
11. 高频面试追问集
12. 参考资料

---

## 1. 登录成功 ≠ 什么都能干：四元组与 AuthN/AuthZ 分工

### 1.1 四元组：授权的最小表达

**结论**：授权要回答的问题总可以拆成一个四元组——**主体（Subject）对资源（Resource）执行动作（Action）的效果（Effect）是允许还是拒绝**。所有授权模型（ACL/RBAC/ABAC/ReBAC）都是对「这四类信息存在哪、按什么比对」的不同设计。

| 要素 | 含义 | 例子 |
| --- | --- | --- |
| 主体 Subject | 谁在请求 | 用户 10001、服务账号、API Key |
| 资源 Resource | 对什么东西 | 订单 88002、报表菜单、`s3://bucket/key` |
| 动作 Action | 做什么 | read / write / export / approve |
| 效果 Effect | 允不允许 | allow / deny |

### 1.2 Authentication vs Authorization 的一句话分工

**结论**：Authentication（认证）回答「你是谁、凭证真不真」，Authorization（授权）回答「你能干什么」；认证是授权的前置，但认证通过 ≠ 任何授权。

- 认证怎么落地（Session、OAuth 登录、SSO）见 [认证基础与会话管理](auth-basics-and-session.md)、[OAuth 2.0 与 OIDC](oauth2-and-oidc.md)、[SSO 与身份联邦](sso-and-identity-federation.md)。注意 OAuth 里的 scope 是「客户端被授权做什么」，与「用户角色」是两个维度，别混为一谈。
- 本文只讲通过认证之后的这一半。

```mermaid
flowchart LR
    A["认证层 AuthN<br/>你是谁：登录态、Session/JWT"] --> B["功能授权 AuthZ<br/>能不能用：接口级权限点"]
    B --> C["数据授权 AuthZ<br/>能看到哪些行/列：归属与数据范围"]
    C --> D["资源层<br/>数据库 / 对象存储"]
```

**追问：为什么认证失败和授权失败要返回不同的状态码？** 认证失败 401（客户端该去登录或换凭证），授权失败 403（身份已确认但无权）——语义混淆会让客户端的重试策略与监控告警全部失真。

---

## 2. 三种模型对比：ACL、RBAC、ABAC

**结论**：三种模型是三种「权限数据放哪、按什么比对」的取舍——ACL 把权限挂在对象上（对象少时最省事），RBAC 把权限挂在角色上（人多对象多时用角色收敛），ABAC 把判断推给属性表达式（多维条件时不必穷举组合）。

| 维度 | ACL | RBAC | ABAC |
| --- | --- | --- | --- |
| 数据模型 | 每个对象挂一张主体列表（对象 → 主体 → 权限） | 用户 ↔ 角色 ↔ 权限点 | 主体/资源/动作/环境属性 + 策略表达式 |
| 判断方式 | 查该对象的 ACL 列表 | 查用户角色，再查角色权限 | 对策略表达式求值 |
| 适用规模 | 对象少且贵重（配置文件、金库账号） | 用户多、权限可归类（企业后台） | 条件多维（时间/地点/金额/风险） |
| 管理成本 | 对象一多列表爆炸（n 个对象 × m 个主体） | 角色设计不当会角色爆炸 | 策略写错难排查，属性治理成本高 |
| 典型产品/实现 | 文件系统权限位、S3 对象 ACL | 各类 Admin 后台、Spring Security 角色体系 | AWS IAM Policy、OPA/Rego、XACML |
| 一句话 | 给东西配权限 | 给人配角色 | 给规则配属性 |

**边界与代价**：三者不是替代关系。企业系统的常见组合是「RBAC 打底（功能权限）+ ABAC 补条件（数据权限/风控）+ 个别对象用 ACL（如文档协作共享，演进出第 10 节的 ReBAC）」。

---

## 3. RBAC 模型族：RBAC0/1/2/3 与 NIST 标准

### 3.1 RBAC0（核心）

**结论**：RBAC0 引入「角色」作为用户与权限之间的中间层——权限不再直接指派给人，而是先指派给角色，人通过扮演角色获得权限。

```mermaid
flowchart LR
    U["Users 用户"] -->|"UA 用户指派"| R["Roles 角色"]
    R -->|"PA 权限指派"| P["Permissions 权限<br/>Operations × Objects"]
    U -.->|"Session 激活角色子集"| R
```

**机制**：权限被定义为「操作 × 对象」（如 export × order）；用户指派（UA）与权限指派（PA）两张关系把三方连起来。会话（Session）允许用户登录后只激活部分角色——这是「按需授权」的雏形。

### 3.2 RBAC1（角色继承）

**结论**：RBAC1 = RBAC0 + 角色层次：高级角色自动继承低级角色的全部权限，用来对抗「一个人挂十个角色」的配置爆炸。

```mermaid
flowchart TD
    GM["总经理"] --> RM1["华东区经理"]
    GM --> RM2["华南区经理"]
    RM1 --> L["主管"]
    RM2 --> L
    L --> ST["专员"]
```

### 3.3 RBAC2（约束）

**结论**：RBAC2 = RBAC0 + 约束（Constraints）：对 UA/PA 施加规则，最重要的是职责分离（Separation of Duty, SoD）。

| 约束 | 含义 | 例子 |
| --- | --- | --- |
| 互斥角色 | 同一用户不能同时担任 | 会计与出纳；提单人与审批人 |
| 基数约束 | 角色人数 / 用户角色数的上下限 | 「总裁」角色最多 1 人 |
| 先决角色 | 担任 A 必须已担任 B | 先是「实习生」才能晋升「正式」 |

### 3.4 RBAC3 与 NIST 标准口径

RBAC3 = RBAC1 + RBAC2，即「层次 + 约束」的合并模型。这条谱系的出处要能说准：**Sandhu、Coyne、Feinstein、Youman 1996 年发表于 IEEE Computer 的《Role-Based Access Control Models》**提出了 RBAC0~3 模型族；NIST 侧的口径是 Ferraiolo 与 Kuhn 1992 年论文首次形式化 RBAC，2000 年 Sandhu/Ferraiolo/Kuhn 提出统一的 NIST 模型，**2004 年 2 月成为 ANSI 标准 ANSI INCITS 359-2004，现行版本 INCITS 359-2012**，标准由「RBAC 参考模型」与「系统与管理功能规范」两部分组成。

**实践/追问**：工程上绝大多数系统实现到「减配版 RBAC1」——角色继承常被简化成「把低级角色的权限点批量勾选给高级角色」（继承退化成复制）。复制丢掉了层级演进的自动性：低级角色后来新增权限时，高级角色不会自动获得。能主动说出这个差异是加分项。

---

## 4. 经典五表设计与权限判定

### 4.1 五张表

```sql
CREATE TABLE sys_user (
    id         BIGINT PRIMARY KEY AUTO_INCREMENT,
    username   VARCHAR(64)  NOT NULL UNIQUE,
    password   VARCHAR(255) NOT NULL,              -- 口令存储口径见 password-and-credential-storage.md
    status     TINYINT      NOT NULL DEFAULT 1,
    created_at DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE sys_role (
    id     BIGINT PRIMARY KEY AUTO_INCREMENT,
    code   VARCHAR(64)  NOT NULL UNIQUE,            -- ADMIN / OPS / AUDITOR
    name   VARCHAR(64)  NOT NULL,
    status TINYINT      NOT NULL DEFAULT 1
);

CREATE TABLE sys_permission (
    id        BIGINT PRIMARY KEY AUTO_INCREMENT,
    code      VARCHAR(128) NOT NULL UNIQUE,         -- order:export（资源:操作）
    name      VARCHAR(64)  NOT NULL,
    type      TINYINT      NOT NULL,                -- 1 菜单 2 按钮 3 接口
    parent_id BIGINT       NOT NULL DEFAULT 0,      -- 菜单树挂载点
    api       VARCHAR(128) NULL                     -- 接口权限映射：'POST /api/orders/export'
);

CREATE TABLE sys_user_role (
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    PRIMARY KEY (user_id, role_id)
);

CREATE TABLE sys_role_permission (
    role_id       BIGINT NOT NULL,
    permission_id BIGINT NOT NULL,
    PRIMARY KEY (role_id, permission_id)
);
```

### 4.2 判断某用户是否有某权限

```sql
-- 单点判断（MyBatis 参数用 #{} 占位符绑定，防注入细节见 ../backend/java/mybatis/dynamic-sql-and-injection.md）
SELECT COUNT(1)
FROM sys_user_role ur
JOIN sys_role r             ON r.id = ur.role_id AND r.status = 1
JOIN sys_role_permission rp ON rp.role_id = ur.role_id
JOIN sys_permission p       ON p.id = rp.permission_id
WHERE ur.user_id = #{userId}
  AND p.code     = #{permissionCode};

-- 拉取用户全部接口权限点（登录时一次性加载，进缓存）
SELECT DISTINCT p.code
FROM sys_user_role ur
JOIN sys_role_permission rp ON rp.role_id = ur.role_id
JOIN sys_permission p       ON p.id = rp.permission_id
WHERE ur.user_id = #{userId}
  AND p.type = 3;
```

### 4.3 权限点粒度与三类权限形态

**结论**：权限点按「资源:动作」定义（`order:export`、`order:audit`），一类资源一组动作；菜单、按钮、接口三类形态收敛到同一张 sys_permission，用 type 区分——前端渲染与后端强校验各取所需。

| 形态 | type | 粒度 | 下发与执行位置 | 是不是防线 |
| --- | --- | --- | --- | --- |
| 菜单权限 | 1 | 页面/目录 | 登录后返回菜单树，前端按权限渲染路由与侧边栏 | 不是——隐藏菜单只是体验 |
| 按钮权限 | 2 | 页面元素 | 前端自定义指令（如 v-permission）隐藏/禁用按钮 | 不是——同上 |
| 接口权限 | 3 | 方法级 | 网关/中间件白名单 + 注解强校验（见 8.2） | **是——服务端必须校验** |

**边界与代价**：

- 接口权限点的 code 与注解/网关白名单里的字符串是「隐形契约」，改名要全局搜——建议用枚举常量收口，并在启动期校验「注解引用的权限点在库里存在」。
- 权限点多到几百上千后，每次请求实时联表会拖慢接口：登录后一次性加载进 Redis，角色/权限变更时失效（见 9.3 的 pv 版本号）。

**追问：为什么判定查询要 join sys_role 并校验 status？** 禁用一个角色时如果只删 user_role 而不改 role.status，继承关系与缓存快照可能继续放行；把「角色当前有效」放进判定，语义才完整。同理，用户被禁用后应使会话失效——那是认证侧的问题（[认证基础与会话管理](auth-basics-and-session.md)）。

---

## 5. 数据权限：功能权限管不到的那一半

### 5.1 分层：功能权限 vs 数据权限

**结论**：功能权限回答「能不能调用这个功能」（布尔值），数据权限回答「同一个功能下能看到/能操作哪些数据」（集合与投影）。用户 A 和用户 B 都有 `order:list` 权限点，A 只能看本部门订单、B 能看全公司——这就是只有功能权限管不住的场景。

```mermaid
flowchart TD
    Q["GET /api/orders?page=1"] --> F["功能权限：有 order:list 权限点？<br/>没有 → 403"]
    F -->|有| D["数据权限：附加数据范围<br/>本人 / 本部门 / 本部门及下级 / 全部"]
    D --> S["改写后的 SQL：where 追加范围条件"]
```

### 5.2 行级数据权限的四种实现

| 实现 | 机制 | 优点 | 缺点与风险 | 适用 |
| --- | --- | --- | --- | --- |
| 手拼 where 条件 | 业务代码里手写 `owner_id = ?` / `dept_id IN (...)` | 直观、可控、好调试 | 散落在每个查询、新增查询易漏；拼字符串有注入风险 | 小项目、规则少 |
| MyBatis 拦截器 | Plugin 拦截 StatementHandler，统一改写 SQL 追加范围条件 | 业务零侵入、规则统一收口一处 | SQL 改写要正确处理 join/子查询/聚合，实现复杂；改写错了全库受影响 | 中大型、规则统一 |
| 应用层内存过滤 | 查全量后在 Service 里 filter | 实现最简单 | 拉全量有性能问题；分页/统计失真；数据已出库，泄露面变大 | 仅原型或极小数据集 |
| 数据库 RLS | PostgreSQL Row Level Security：表级策略 + 会话变量 | 数据库强制执行，应用层漏写也兜得住 | 依赖特定数据库；策略与业务规则双处维护；表 owner 默认绕过 | 强合规/兜底 |

手拼示例（参数必须占位符绑定，不得拼接）：

```java
@Select("SELECT * FROM t_order WHERE owner_id = #{userId} ORDER BY id DESC")
List<Order> listMine(@Param("userId") long userId);
```

MyBatis 拦截器示意（真实实现建议用 JSqlParser 解析 AST 后改写，而不是字符串拼接；插件机制详见 [MyBatis 插件机制与分页原理](../backend/java/mybatis/plugin-and-pagination.md)）：

```java
@Intercepts(@Signature(type = StatementHandler.class, method = "prepare",
        args = {Connection.class, Integer.class}))
public class DataScopeInterceptor implements Interceptor {
    @Override
    public Object intercept(Invocation invocation) throws Throwable {
        StatementHandler handler = (StatementHandler) invocation.getTarget();
        DataScope scope = DataScopeContext.current();          // ThreadLocal：当前用户的数据范围
        if (scope != null && scope.appliesTo(handler)) {
            String rewritten = scope.rewrite(handler.getBoundSql().getSql()); // AST 改写，追加范围条件
            MetaObject meta = SystemMetaObject.forObject(handler.getBoundSql());
            meta.setValue("sql", rewritten);
        }
        return invocation.proceed();
    }
}
```

**边界与代价（注入红线）**：拦截器追加的范围条件必须由服务端根据「角色的数据范围模板」生成，**绝不能拼接用户输入**——否则等于给 SQL 注入开了统一入口（SQL 层细节见 [MyBatis 动态 SQL 与注入防御](../backend/java/mybatis/dynamic-sql-and-injection.md)）。PostgreSQL RLS 示例：

```sql
ALTER TABLE t_order ENABLE ROW LEVEL SECURITY;

CREATE POLICY order_tenant_isolation ON t_order
    USING (tenant_id = current_setting('app.tenant_id')::bigint);

-- 从连接池取连接后执行（放在连接初始化回调里）
SET app.tenant_id = '9527';
```

表 owner 与带 BYPASSRLS 属性的角色默认绕过 RLS，要么 `FORCE ROW LEVEL SECURITY`，要么给应用配低权限账号；换数据库（如迁到 MySQL）RLS 直接失效——它只能是兜底，不能是唯一防线。

### 5.3 列级脱敏

**结论**：行级管「哪些行」，列级管「一行里的哪些字段原样可见」——手机号、身份证、银行卡通常按角色脱敏展示。

| 手段 | 机制 | 适用 |
| --- | --- | --- |
| 数据库视图 | `CREATE VIEW v_order AS SELECT id, concat(left(phone,3),'****',right(phone,4)) ...` | 多个消费方共享同一脱敏口径 |
| 序列化层注解 | 自定义 Jackson Serializer / 注解标记敏感字段 | 接口出参统一脱敏 |
| MyBatis TypeHandler | 结果映射时改写字段值 | 查询层统一，注意影响写回与统计口径 |

**追问：脱敏和加密是一回事吗？** 不是。脱敏是展示层降级（数据本身仍可被有权限的人从库中读出），加密是存储/传输层保护——口径见 [加密实践与常见坑](crypto-practice-and-pitfalls.md)。

---

## 6. ABAC 与策略引擎：当角色不够用时

### 6.1 属性模型四要素

**结论**：ABAC 不再维护「权限点列表」，而是用**四类属性 + 策略表达式**求值：主体属性、资源属性、动作、环境属性。

| 属性类别 | 例子 |
| --- | --- |
| 主体 Subject | 部门、职级、角色、是否通过 MFA |
| 资源 Resource | 归属部门、密级、订单金额、文档类型 |
| 动作 Action | read / write / export / approve |
| 环境 Environment | 时间、IP/地理围栏、设备、请求风险分 |

### 6.2 策略语言示例

OPA（Rego）——策略与代码分离，Java 服务经 HTTP 调用 OPA 求值：

```rego
package authz

default allow = false

allow {
    input.action == "export"
    input.resource.type == "order"
    input.subject.roles[_] == "ops"
    input.subject.department == input.resource.department
    input.env.hour >= 9
    input.env.hour < 18
}
```

AWS IAM 策略（属性条件写在 Condition 块）：

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::finance-report/*",
    "Condition": {
      "StringNotEquals": { "aws:RequestedRegion": "cn-north-1" }
    }
  }]
}
```

**机制**：这类引擎把「策略」变成可独立版本化、可测试的制品（策略即代码）：改规则不改代码、策略可单测、可审计。XACML 是同一思路的早期标准化产物（NIST RBAC 标准页亦提及可用 XACML RBAC Profile 承载 RBAC 模型元素）。

### 6.3 什么时候 RBAC 不够

**结论**：当判断条件开始「乘」起来，RBAC 就会组合爆炸——硬编码成角色会把角色表变成灾难现场。

| 需求 | RBAC 的挣扎 | ABAC 的表达 |
| --- | --- | --- |
| 工作日 9-18 点才可导出报表 | 每个时段 × 每个角色枚举一个组合 | 环境属性：时间条件 |
| 办公网外禁止敏感操作 | 按地点枚举角色 | 环境属性：IP/地理围栏 |
| 金额 > 10 万需总监审批 | 「大额审批员」等衍生角色不断膨胀 | 资源属性金额 × 主体职级比较 |

**边界与代价**：ABAC 的代价是把权限逻辑从「数据」变成「代码」（策略表达式）：出错不再是查表，而是调试求值链；属性来源（HR 系统、风控系统）的时效性与准确性也要治理。工程上最常见的是混合形态：**RBAC 管粗粒度功能权限，ABAC 只接管少数多维场景**（策略里把角色作为主体属性之一引用）。

---

## 7. 越权攻防：A01:2021 的两种形态

### 7.1 垂直越权 vs 水平越权

**结论**：越权只有两种几何方向——**垂直**（往权限高处打，缺接口级校验）与**水平**（往别人资源平移，缺对象级校验，即 IDOR）。

| 维度 | 垂直越权 | 水平越权 / IDOR |
| --- | --- | --- |
| 本质 | 低权限主体访问高权限功能（纵向穿透） | 同权限主体访问不属于自己的资源（横向平移） |
| 缺失的校验 | 接口级权限点校验 | 对象级归属校验 |
| 典型手法 | 普通用户直接调 `POST /api/admin/users/delete` | 把请求里的 `orderNo=88001` 改成 `88002` 查别人的订单 |
| 防御层 | 网关/中间件/注解统一鉴权（8.2） | 服务内归属校验、数据范围 where（8.3） |
| 框架能否根治 | 基本能：声明式注解 + 默认拒绝 | **不能**：归属规则是业务逻辑 |
| OWASP 措辞 | privilege escalation（权限提升） | insecure direct object references |

```java
// 水平越权的反面教材：接口没坏，归属没查
@GetMapping("/api/orders/{orderNo}")
public Order detail(@PathVariable String orderNo) {
    return orderRepository.findByOrderNo(orderNo);   // 任何登录用户都能查任何单号
}
```

### 7.2 为什么 OWASP Top 10 2021 把它排 A01

OWASP Top 10 2021 中 **Broken Access Control 列 A01**，从此前的第 5 位上升：该类别覆盖 34 个 CWE，94% 的被测应用被测试过此类问题，平均发生率 3.81%，出现次数超过 31.8 万——是贡献数据集中出现最多的一类，关联 CVE 达 19,013 个。OWASP 给出的关键防范条目：

- 除公开资源外 **deny by default**（默认拒绝）；
- 访问控制机制**一次实现、全应用复用**，并尽量收敛 CORS；
- 访问控制模型应**强制记录归属**（enforce record ownership），而非默认用户可操作任意记录；
- 记录访问控制失败日志并在必要时告警；对 API 限流（限流机制见 [限流、熔断与降级](../distributed-systems/rate-limiting-and-circuit-breaking.md)）；
- 有状态会话标识登出后在服务端失效；无状态 JWT 应短时效，长时效场景按 OAuth 标准走吊销；
- 把访问控制纳入功能级单元/集成测试。

其中一条原则值得单独记住：**访问控制只有实际生效在可信的服务端代码里才有意义**——前端隐藏按钮、菜单不渲染、接口文档不公开，都不构成防线（系统化清单见 [OWASP 与服务端安全](owasp-and-server-side-security.md)）。

**版本口径**：上文数据引自 2021 版官方页；2025 版 **Broken Access Control 仍列 A01 首位**，且 SSRF 已并入该类别——排名结论跨版本成立，引用时注明版本即可。

### 7.3 为什么越权难以靠框架统一根治

**结论**：框架看得见 URL、方法和角色，看不见「这条订单归谁」——**对象级归属是业务数据之间的关系，框架无法从注解里推导**。`@PreAuthorize("hasAuthority('order:detail')")` 能挡住垂直越权，但「88002 号订单是否属于当前用户」只有业务代码知道。

**边界与代价**：这解释了为什么 A01 高居榜首——接口级可以统一收口，对象级却要在每一个查询、每一条 update/delete 上逐个落实，漏一处就是一个 IDOR。工程对策不是找银弹，而是编码约定 + 测试前移：把归属校验写进集成测试，让改坏的权限在 CI 上炸掉，而不是被用户发现。

---

## 8. 防御分层与归属校验编码模式

### 8.1 deny by default

**结论**：默认拒绝是唯一可靠的初始状态——白名单放行公开资源，其余一律要求显式权限；黑名单（「屏蔽这几个接口」）永远比白名单慢一步。落地姿势：新接口默认要求权限点，登录/健康检查等公开路径显式列入白名单并走评审。

### 8.2 分层：谁管接口级，谁管对象级

```mermaid
flowchart LR
    C["客户端"] --> G["网关/中间件层<br/>接口级：认证 + 权限点校验（粗粒度）"]
    G --> S["业务服务内<br/>对象级：归属与数据范围校验（细粒度）"]
    S --> D["数据层<br/>行级 RLS / 列级脱敏（兜底）"]
```

| 层 | 管什么 | 典型实现 | 漏防什么 |
| --- | --- | --- | --- |
| 网关/中间件 | 接口级权限点、登录态 | 网关鉴权过滤器、Spring Security FilterChain | 对象归属（它不知道 ownerId） |
| 注解/方法级 | 单接口的权限点声明 | `@PreAuthorize`、自定义 `@RequiresPermission` | 同上（仍是接口级） |
| 服务内 | 对象归属、业务限额、数据范围 | 归属校验代码 + 数据权限改写（5.2） | 绕过服务直连数据库 |
| 数据层 | 行/列兜底 | RLS、视图、脱敏 | 授权语义（只认条件，不看业务） |

Spring 侧的过滤器链与方法级注解细节见 [Spring Security 实践](spring-security-practice.md)，接口/BFF 层整体设计见 [API 安全设计](api-security-design.md)。

```java
@PreAuthorize("hasAuthority('order:export')")      // 接口级：垂直越权防线
@PostMapping("/api/orders/export")
public void export(OrderExportReq req) {
    orderService.export(req, currentUser());       // 对象级：数据范围在服务内收口
}
```

### 8.3 两种归属校验模式

**结论**：对象级校验只有两种基本形态——把归属条件**压进查询**（where owner_id = ?），或**查出后比对**；选型的核心差异是「资源不存在」与「资源存在但不归你」这两种情况的语义与信息泄露。

| 维度 | 模式 A：查询条件带归属 | 模式 B：查出后比对 |
| --- | --- | --- |
| 写法 | `WHERE id = ? AND owner_id = ?` | 先 findById，再比对 ownerId |
| 不存在/不归属的表现 | 统一表现为「查无此单」→ 404 | 404 与 403 可区分 |
| 信息泄露 | 不泄露「资源存在但不归你」 | 403 隐式确认资源存在 |
| 性能 | 一次查询，索引过滤 | 一次查询 + 内存比对（近似；要区分 404/403 语义时需额外处理） |
| 适用 | 列表/详情常规查询；多租户硬隔离 | 需要精细语义（如提示「无权访问」）、复杂 join 难加条件时 |

```java
// 模式 A：归属压进查询，别人的单号表现为 404
@Select("SELECT * FROM t_order WHERE order_no = #{orderNo} AND owner_id = #{userId}")
Order findByOrderNoAndOwner(@Param("orderNo") String orderNo, @Param("userId") long userId);

// 模式 B：查出后比对，语义可区分
Order order = orderRepository.findByOrderNo(orderNo);
if (order == null) throw new NotFoundException("order not found");
if (!Objects.equals(order.getOwnerId(), currentUser.getId())) {
    throw new AccessDeniedException("order not owned");   // 视安全要求可降级为 404
}
```

**边界与代价**：模式 A 的边界在条件可组合性——列表查询很好加，但跨表 join、聚合报表里把归属条件塞进每一段 SQL 会很痛苦，这正是 5.2 拦截器/RLS 存在的理由；模式 B 的边界在依赖人的自觉——每个方法都要记得比对，漏一处就是 IDOR，建议把「先查再比对」封装成领域方法（如 `orderQueryService.getOwnedOrder(orderNo, userId)`）并纳入 code review 清单。

### 8.4 场景设计题：管理后台「角色-菜单-数据范围」的答题骨架

1. **先分层**：功能权限用 RBAC 五表（4.1），权限点分菜单/按钮/接口三类（4.3）；数据范围是角色的另一个维度——全部 / 本部门 / 本部门及下级 / 仅本人，作为角色属性或独立 data_scope 表挂载。
2. **组织树**：部门树用 parent_id 或闭包表；「本部门及下级」的子树集合用递归 CTE 或闭包表查询，别在应用层递归拼 IN 列表。
3. **执行分层**：前端菜单树渲染（体验）→ 网关/中间件接口级校验（防线一）→ 服务内数据范围条件（防线二，5.2）→ 敏感表 RLS（兜底）。
4. **变更生效**：权限与数据范围走缓存 + 版本号失效（9.3）；「本部门及下级」依赖组织树快照，调整部门树后记得失效。
5. **审计与回归**：权限变更留痕、访问控制失败日志告警（7.2 的 OWASP 条目）；访问控制写进集成测试——回归靠 CI，不靠用户报障。

---

## 9. Token 与授权：JWT 里该不该放权限

### 9.1 诱惑与代价

**结论**：把角色/权限塞进 JWT 的诱惑是「无状态校验，每个服务不用查库」；代价是授权数据被**冻结在签发时刻**——权限变更、吊销都要等 token 过期，权限一多 token 还会膨胀。授权的本质是「当前时刻的判定」，JWT 的本质是「签发时刻的声明」，两者天然错位。

| 问题 | 机制 | 后果 |
| --- | --- | --- |
| 权限变更不同步 | claims 在签发时固化 | 收回权限后旧 token 继续放行到过期；权限升级要等重新签发 |
| Token 膨胀 | 权限点列表塞进 claims | Header 过大会压垮某些网关/代理；每个请求重复传输 |
| 吊销复杂 | 无状态设计天然没有吊销 | 需要黑名单/版本号等有状态机制，等于放弃无状态的初衷 |

### 9.2 折中方案

**结论**：token 放「最小稳定集」，细粒度判断交给服务端的权限数据。

- **放**：userId、租户/组织、少数稳定不变的内置角色（如 `tenant-admin`），可加权限版本号。
- **不放**：全量细粒度权限点（几百个权限点既膨胀又容易过期失真）。
- **细粒度怎么办**：服务端查库或调权限服务，Redis 缓存权限点集合，变更时失效。

```json
{
  "sub": "10001",
  "tid": "9527",
  "roles": ["ops"],
  "pv": 17,
  "exp": 1764512345
}
```

### 9.3 版本号失效（pv 模式）

**机制**：用户/角色的权限集合变更时递增权限版本号（按用户或按角色维度）；鉴权时比对「token 里的 pv」与「服务端当前 pv」，不一致就丢弃缓存重新加载。改动生效延迟从「token 生命周期」降到「一次缓存刷新」。

**边界与代价**：pv 只解决「权限点缓存」的新鲜度，解决不了「token 里的角色声明」——真要即时吊销就要引入有状态校验（session 版本表、Redis 黑名单），本质上是在无状态与可控性之间买保险；JWT 结构、签名与吊销机制细节见 [JWT 深度解析](jwt-deep-dive.md)。OWASP A01 的建议与这里一致：无状态 JWT 保持短时效，长时效按 OAuth 标准走吊销（[OAuth 2.0 与 OIDC](oauth2-and-oidc.md)）。

---

## 10. ReBAC 与 Zanzibar：关系型授权

### 10.1 Zanzibar 一句话与论文口径

**结论**：ReBAC（Relationship-Based Access Control）把「权限」定义为**主体与资源之间的关系链**——「anne 是 document:new-roadmap 的 editor」「文件夹的编辑者自动是其子文档的查看者」；权限不再是对着权限点查表，而是在关系图上做推导。

Google Zanzibar（Pang 等，USENIX ATC 2019）是这一范式的工业级奠基：统一的数据模型与配置语言表达数百个服务（Calendar、Drive、Photos、YouTube 等）的 ACL，存储数万亿条 ACL，支撑每秒数百万次授权检查，p95 延迟低于 10ms，可用性 99.999%，论文发表时已在生产运行 3 年以上。注意一个常见混淆（SpiceDB 文档专门澄清过）：**Zanzibar ≠ ReBAC**——ReBAC 是授权模型，Zanzibar 是 Google 基于该模型的授权系统（含一致性协议与工程优化）。

### 10.2 关系元组与 Check

Zanzibar 的存储单元是**关系元组**（user, relation, object），OpenFGA 的 JSON 语法直接沿用论文口径：

```json
[{ "user": "user:anne", "relation": "editor", "object": "document:new-roadmap" }]
```

授权模型（authorization model）声明每种对象有哪些关系、关系如何推导。OpenFGA DSL 示例——文档查看权继承自父文件夹：

```text
model
  schema 1.1

type user

type folder
  relations
    define editor: [user]
    define viewer: [user] or editor

type document
  relations
    define parent: [folder]
    define viewer: [user] or viewer from parent
```

判定走 Check API：`check(user:anne, viewer, document:new-roadmap)`——anne 是 editor 而 editor 隐含 viewer，返回 `{ "allowed": true }`。OpenFGA 还支持在元组上挂条件（CEL 表达式，如限定 IP 段、金额上限），对应「关系 + 条件」的轻量 ABAC 能力；反向查询 `ListObjects` 直接回答「某用户能访问某类型的哪些对象」。

### 10.3 落地系统与一致性

| 系统 | 定位 | 关键概念 |
| --- | --- | --- |
| SpiceDB | 开源的 Zanzibar 数据库（自称「the Google Zanzibar way」） | 工作流：model schema → 写 relationship → 调 CheckPermission；术语对照 Tuple↔Relationship、Zookie↔ZedToken；LookupResources/LookupSubjects 反查关系两端 |
| OpenFGA | Auth0 发起的开源授权服务 | user/relation/object 三元组 + 可选条件（CEL）；Check / ListObjects / ListUsers；JSON 语法紧贴 Zanzibar 论文，另有更易用的 DSL |

Zanzibar 的独门难点是**一致性**：权限变更与资源变更的先后顺序处理不当，会出现「刚被移出 ACL 的用户仍能看到之后新增的内容」（论文的 new enemy problem，Zanzibar 给出了两个经典反例）。Zanzibar 用 **Zookie** 令牌把「资源写入时的 ACL 版本」与「权限检查的最低新鲜度」绑定（SpiceDB 对应 ZedToken）。这一层是自研授权模块最容易漏掉的部分，也是「直接用成熟系统」最有分量的理由。

### 10.4 什么时候引入

| 信号 | 判断 |
| --- | --- |
| 权限关系本身是业务数据（文档共享、文件夹树、组织树、协作空间） | ReBAC 契合；RBAC 五表要为每种关系建表并手写推导，成本失控 |
| 对象量大且共享关系复杂（类 Drive/协作文档产品） | 关系图推导 + 反向索引（ListObjects）是刚需 |
| 只是普通后台的功能权限 | 别引入——五表 + 注解足够；每请求多一次授权 RPC、多一套数据同步是纯成本 |

---

## 11. 高频面试追问集

**Q1：RBAC0/1/2/3 一句话说清区别？**
期望答案：RBAC0 是「用户-角色-权限」核心；RBAC1 加角色继承；RBAC2 加约束（互斥/基数/先决角色，核心是职责分离）；RBAC3 = 1+2。模型族出自 Sandhu 等 1996 年 IEEE Computer 论文；NIST 标准化为 ANSI INCITS 359（2004 年，现行 2012 版）。

**Q2：五表设计下，判断用户是否有某权限的 SQL 怎么写？要注意什么？**
期望答案：user_role → role_permission → permission 三段 join，role 和 user 的 status 一并校验；高频校验不实时联表，登录后加载进缓存、变更时失效。权限点 code 用「资源:动作」命名，接口权限与注解/网关白名单一一对应。

**Q3：菜单、按钮、接口三类权限怎么映射？哪个才是防线？**
期望答案：同一张权限表用 type 区分；菜单/按钮下发前端做渲染，只影响体验；接口权限在服务端注解/中间件强校验才是防线——前端隐藏的一切都可被绕过。

**Q4：功能权限和数据权限为什么必须分层？行级数据权限怎么选实现？**
期望答案：功能权限是布尔（能否调接口），数据权限是集合（能看哪些行/列），维度不同无法互相替代。行级按现状选：规则统一且查询多 → MyBatis 拦截器（AST 改写，防注入红线）；强合规 → 数据库 RLS 兜底；绝不内存过滤大数据集、绝不拼接用户输入进 where。

**Q5：垂直越权和水平越权的区别？各自防线在哪一层？**
期望答案：垂直 = 低权限调高权限接口（缺接口级校验，防线在网关/注解，可框架统一根治）；水平 = 访问不属于自己的资源对象（缺归属校验，即 IDOR，防线在服务内逐查询落实，框架根治不了——归属是业务逻辑）。这也是 Broken Access Control 居 OWASP Top 10 2021/2025 两版榜首（A01）的原因之一。

**Q6：为什么访问控制难靠框架统一根治？**
期望答案：框架看得见 URL/方法/角色，看不见「这条数据归谁」——对象级归属是业务数据间的关系，无法从注解推导；只能靠编码约定（归属压进查询或查后比对）+ 访问控制测试把漏洞前移到 CI。

**Q7：查询条件带 owner_id 和查出后比对怎么选？**
期望答案：压进查询——一次命中、不泄露资源存在性（统一 404），列表查询天然适配但复杂 join/聚合难写；查后比对——可区分 404/403 语义，但每个方法都要记得比对，漏一处即 IDOR。常见组合：常规查询用前者，语义精细的敏感操作用后者，并封装成统一领域方法。

**Q8：JWT 里放角色/权限有什么问题？怎么折中？**
期望答案：claims 冻结在签发时刻——权限变更不同步、权限点多了 token 膨胀、吊销复杂；折中是 token 只放最小稳定集（userId/租户/内置角色 + 权限版本号 pv），细粒度权限走服务端缓存，pv 比对失效；即时吊销需引入有状态校验，按安全等级决定买不买这份保险。

**Q9：ABAC 什么时候上？和 RBAC 怎么共处？**
期望答案：判断条件多维（时间/地点/金额分级）且组合爆炸时；策略引擎（OPA/Rego、IAM Policy）把策略变成可版本化、可测试的制品。共处方式：RBAC 管粗粒度功能权限，ABAC 接管少数多维场景，角色可作为 ABAC 策略里的主体属性。

**Q10：ReBAC/Zanzibar 解决什么问题？什么时候值得引入？**
期望答案：把权限表达为主体与资源的关系链并在关系图上推导，天然适配文件夹共享/组织树/协作空间这类「关系即权限」的场景；Zanzibar 的核心贡献还包括一致性（Zookie/new enemy problem）。引入信号是权限关系本身成了业务数据；普通后台功能权限不值得为此多付一次授权 RPC。

---

## 12. 参考资料

- NIST CSRC · Role-Based Access Control 项目页（标准沿革：ANSI INCITS 359-2004 / 359-2012）：<https://csrc.nist.gov/projects/role-based-access-control>
- Sandhu, Coyne, Feinstein, Youman. *Role-Based Access Control Models*. IEEE Computer, 1996（RBAC0~3 模型族原始论文；NIST CSRC 提供预印本：<https://csrc.nist.gov/CSRC/media/Projects/Role-Based-Access-Control/documents/sandhu96.pdf>）
- OWASP Top 10 2021 · A01:2021 Broken Access Control：<https://top10.owasp.org/2021/A01_2021-Broken_Access_Control/>（排名依据与防范条目均出自该页）
- OWASP Authorization Cheat Sheet：<https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html>
- Pang et al. *Zanzibar: Google's Consistent, Global Authorization System*. USENIX ATC 2019：<https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/>
- SpiceDB 文档 · Concepts / Google Zanzibar（术语对照与一致性口径）：<https://authzed.com/docs/>
- OpenFGA 文档 · Authorization Concepts（三元组、模型 DSL、Check API）：<https://openfga.dev/docs/concepts>
- PostgreSQL 官方文档 · Row Level Security：<https://www.postgresql.org/docs/current/ddl-rowsecurity.html>
- 兄弟专题：[认证基础与会话管理](auth-basics-and-session.md)、[JWT 深度解析](jwt-deep-dive.md)、[OAuth 2.0 与 OIDC](oauth2-and-oidc.md)、[SSO 与身份联邦](sso-and-identity-federation.md)、[密码与凭证存储](password-and-credential-storage.md)、[OWASP 与服务端安全](owasp-and-server-side-security.md)、[加密实践与常见坑](crypto-practice-and-pitfalls.md)、[API 安全设计](api-security-design.md)、[Spring Security 实践](spring-security-practice.md)
- 跨主题：[MyBatis 动态 SQL 与注入防御](../backend/java/mybatis/dynamic-sql-and-injection.md)、[MyBatis 插件机制与分页原理](../backend/java/mybatis/plugin-and-pagination.md)、[限流、熔断与降级](../distributed-systems/rate-limiting-and-circuit-breaking.md)

---

## 附：一页速记

**模型与标准**
1. 授权四元组：主体 × 资源 × 动作 × 效果；认证管「你是谁」，授权管「你能干什么」，401/403 语义要分开。
2. ACL 权限挂对象（对象少），RBAC 权限挂角色（人多可归类），ABAC 属性求值（多维条件）；三者是组合不是替代。
3. RBAC0 核心 / 1 角色继承 / 2 约束（互斥、基数）/ 3 = 1+2；NIST 口径：Ferraiolo & Kuhn 1992 形式化 → Sandhu 1996 模型族 → ANSI INCITS 359-2004（现行 2012 版）。
4. 工程实现多为「减配 RBAC1」：继承被简化成权限复制，低级角色加权限不会自动上浮——知道这一点是加分项。

**五表与数据权限**
5. 五表：user / role / permission / user_role / role_permission；判定 SQL 三段 join，role.status 别忘校验。
6. 权限点 = 资源:动作（order:export）；菜单/按钮/接口同一张表用 type 区分；前端渲染只是体验，接口强校验才是防线。
7. 功能权限是布尔，数据权限是集合；行级四实现：手拼 where / MyBatis 拦截器（AST 改写）/ 应用层过滤（慎用）/ DB RLS（兜底）；拦截器拼条件绝不能掺用户输入。
8. 列级靠脱敏（视图/序列化注解/TypeHandler）；脱敏是展示降级，不是加密。

**越权与防御**
9. 垂直越权缺接口级校验（防线在网关/注解），水平越权/IDOR 缺归属校验（防线在服务内）；后者框架根治不了，因为归属是业务逻辑。
10. OWASP A01:2021：34 个 CWE、31.8 万+ 出现次数居数据集之首；防范关键词：deny by default、机制一次实现全应用复用、强制记录归属、失败日志告警、限流、JWT 短时效。
11. 访问控制只在可信服务端代码里有效——前端隐藏按钮不是防线。
12. 归属校验两模式：压进查询（统一 404、不泄露存在性，复杂 join 难写）vs 查后比对（可分 404/403，漏写即 IDOR）；封装成领域方法 + CI 测试。

**Token 与演进**
13. JWT 放权限的代价：变更不同步、膨胀、吊销难；折中 = 最小稳定集 + 权限版本号 pv + 服务端缓存，即时吊销要买有状态的保险。
14. ReBAC：权限 = 关系链（anne 是 doc 的 editor）；Zanzibar（ATC 2019）= 关系元组 + Check + Zookie 一致性（new enemy problem）；SpiceDB/OpenFGA 落地；权限关系成为业务数据时才值得引入。

**一句话**
> 接口级权限框架能统一收口，对象级归属只有业务代码自己知道——权限系统的全部工程难点，都在「框架看不见的那一半」。
