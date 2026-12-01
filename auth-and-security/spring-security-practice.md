# Spring Security 工程实践：过滤器链、认证架构与 JWT 落地

> 一句话概括：Spring Security 把「认证谁在访问」与「授权能做什么」拆成一条按固定顺序执行的过滤器链——
> 本文讲清这条链的三层骨架与顺序、认证/授权的源码管线、前后端分离下 CSRF/CORS/JWT 的落地取舍，以及那些「不报错但不生效」的配置坑。

预计阅读时间：大约 115 分钟

所属主题：[认证授权与安全常见面试题总结](summary.md)

本文以 Spring Security 6.x / Spring Boot 3.x 为基线，源码锚点用 `类名#方法名` 标注，版本差异单独说明；Spring Security 7 / Boot 4（2025-11 发布）的主要变化已对照官方 What's New 与迁移文档核实，集中在 2.4 与 10.3。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.3、4、6.4、9 | 为什么一加依赖全 401、过滤器链长什么样、登录时序、怎么自定义 401/403、放行接口怎么写 |
| 中级（1~3 年） | 全部，重点 3、5、6、7.1~7.3 | 认证源码管线、授权体系、STATELESS/CSRF/CORS 落地、JWT resource server |
| 高级（3 年+） | 2.4、3.1、5.4、7.5、9、10 | 版本演进、线程池上下文污染、注解失效清单、吊销过滤器位置、配置错误排查、动态授权 |
| 选型/架构 | 1.3、6.1~6.3、7.2、8、10.3 | 框架边界、CSRF 取舍、对称/非对称 JWT、OAuth2 登录路线、Security 7 升级清单 |

目录：

1. 从「一加依赖全部 401」讲起
2. 过滤器链架构：三层桥接与固定顺序
3. 认证架构源码走读
4. 一次表单登录的完整时序
5. 授权：GrantedAuthority、authorizeHttpRequests 与方法级安全
6. 前后端分离落地
7. JWT 集成：resource server 路线
8. OAuth2 client 登录：oauth2Login()
9. 配置错误清单与排查
10. 与业务权限结合及 Security 7 升级
11. 高频追问集
12. 参考资料

---

## 1. 从「一加依赖全部 401」讲起

### 1.1 默认行为的四件套

**结论**：引入 `spring-boot-starter-security` 后所有接口 401/403，不是 bug，而是 Boot 的**默认安全链**在起作用——只要你没有自己声明 `SecurityFilterChain` Bean，Boot 就装配一条「一切需认证」的链。

```java
// Boot 3.x：SecurityFilterChainConfiguration#defaultSecurityFilterChain（简化）
@Bean
@Order(SecurityProperties.BASIC_AUTH_ORDER)   // order = -100，排在用户自定义链之前
SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(requests -> requests.anyRequest().authenticated());
    http.formLogin(Customizer.withDefaults());
    http.httpBasic(Customizer.withDefaults());
    return http.build();
}
```

| 默认行为 | 来源 | 直接表现 |
| --- | --- | --- |
| 一切请求需认证 | `authorizeHttpRequests().anyRequest().authenticated()` | 未登录访问任意路径 → 授权失败 → 重定向或 401（见 6.4） |
| 默认表单登录 + HTTP Basic | `formLogin()` / `httpBasic()` | 浏览器被 302 到自动生成的 `/login` 页（`DefaultLoginPageGeneratingFilter`）；接口工具收到 `WWW-Authenticate: Basic` |
| 自动生成随机密码 | `UserDetailsServiceAutoConfiguration`：容器里没有任何 `UserDetailsService` / `AuthenticationManager` / `AuthenticationProvider` 时，自动装配 `InMemoryUserDetailsManager` | 启动日志打印 `Using generated security password: <uuid>`，用户名 `user`；可用 `spring.security.user.name/password` 覆盖 |
| CSRF 保护开启 | `CsrfFilter` 默认在链上 | 不带 token 的 POST/PUT/DELETE/PATCH 一律 403 |
| 会话固定防护开启 | `SessionManagementConfigurer` 默认 `changeSessionId` | 登录成功后 session id 会变（见 4） |
| 默认安全响应头 | `HeaderWriterFilter` | `X-Content-Type-Options: nosniff`、`X-Frame-Options: DENY`、`Cache-Control` 等自动写入 |

**机制**：这套默认全部来自自动装配（机制见 [Boot 自动配置](../backend/java/spring/boot-autoconfiguration.md)）——`@ConditionalOnDefaultWebSecurity` 等条件注解在「是 Web 应用 + 引入了 Security + 用户没写自己的 `SecurityFilterChain` Bean」时生效。**你自己声明任何一个 `SecurityFilterChain` Bean，默认链就让位**。

**边界与代价**：默认链对传统服务端渲染应用（表单 + session）体验友好；对前后端分离 API 是灾难——302 到 HTML 登录页、CSRF 403、Basic 弹窗全都和 JSON API 语义冲突。所以分离项目的第一件事就是重写这条链（见第 6 章）。

**追问：生成的随机密码每次重启都变吗？** 变。它是启动时随机生成的，打进日志只为了让你本地能登录调试，本质是「不给你一个可猜测的默认口令」。生产必须提供自己的用户体系，让这个自动装配退位。

### 1.2 默认行为在防御什么

这套「默认全关」的安全基线（secure by default）每一项都对应一类真实攻击：

| 默认行为 | 防御的攻击 | 细节章节 |
| --- | --- | --- |
| CSRF 开启 | 跨站请求伪造（借浏览器自动携带的 cookie 冒充用户发起写操作） | 6.2 与 [CORS 与 Web 网络安全](../network/cors-and-web-network-security.md) |
| 会话固定防护 | 攻击者预置 session id 诱导受害者登录后沿用 | 4，深入见 [认证基础与会话专题](auth-basics-and-session.md) |
| `DisableEncodeUrlFilter` | session id 写进 URL 被日志/Referer 泄漏 | 2.3 |
| 安全响应头 | MIME 嗅探、点击劫持、代理缓存敏感页 | 9 |
| 随机密码 | 弱默认口令被扫描利用 | — |

### 1.3 它解决什么、不管什么

**结论**：Spring Security 管的是**通用认证与授权的框架管道**——谁能证明身份、请求在哪个环节被拒绝、凭据怎么存取；它不管**你的业务权限模型**。

| 它管 | 它不管（去哪找） |
| --- | --- |
| 认证管线：凭据校验、上下文持有、会话联动 | RBAC/ABAC 等权限模型设计 → [权限模型与 RBAC 专题](access-control-and-rbac.md) |
| 授权管道：URL/方法/返回对象三级裁决 | 权限点怎么设计、数据行级权限 → [权限模型与 RBAC 专题](access-control-and-rbac.md) |
| 密码校验的接口（`PasswordEncoder`） | 哈希算法与强度选型 → [密码与凭据存储专题](password-and-credential-storage.md) |
| token 的解析与校验管道 | JWT 结构、签名、吊销方案对比 → [JWT 深入专题](jwt-deep-dive.md) |
| OAuth2/OIDC 客户端集成 | 协议流程细节 → [OAuth2 与 OIDC 专题](oauth2-and-oidc.md) |
| HTTP 层防：CSRF、安全头、会话固定 | SQL 注入/XSS 等服务端漏洞 → [OWASP 专题](owasp-and-server-side-security.md) |

**追问：面试官问「Spring Security 和 Shiro 怎么选」怎么答？** 从框架定位答：Spring Security 与 Spring 生态（过滤链、方法安全、OAuth2/JWT 生态）集成最深，功能全但概念多；Shiro 轻量易上手，但现代特性（OAuth2 resource server、SAML、响应式）支持薄弱。新 Spring 项目几乎默认前者——更重要的是能把本文的过滤器链与认证管线讲清楚。

---

## 2. 过滤器链架构：三层桥接与固定顺序

### 2.1 DelegatingFilterProxy → FilterChainProxy → SecurityFilterChain

**结论**：Spring Security 的所有能力都装在一条 Servlet Filter 里——容器只注册了一个 `DelegatingFilterProxy`，它把调用桥接给 Spring Bean `FilterChainProxy`，后者再按规则把请求交给若干条 `SecurityFilterChain` 之一。

```mermaid
flowchart TD
    C["Servlet 容器（Tomcat）"] -->|"容器级 Filter（Boot 由 DelegatingFilterProxyRegistrationBean 注册）"| D["DelegatingFilterProxy<br/>（代理 bean：springSecurityFilterChain）"]
    D --> P["FilterChainProxy<br/>（Spring Security 的统一入口）"]
    P -->|"按 order 排序，只挑第一条命中的链"| M{"RequestMatcher 匹配"}
    M -->|"命中"| C1["SecurityFilterChain 0<br/>（/api/**：STATELESS + JWT）"]
    M -->|"命中"| C2["SecurityFilterChain 1<br/>（/admin/**：表单登录 + session）"]
    M -->|"都不命中"| Cn["SecurityFilterChain n<br/>（兜底链）"]
    C1 --> O["沿链执行内部过滤器 → 放行后交回容器<br/>继续跑业务 Filter → DispatcherServlet"]
    C2 --> O
    Cn --> O
```

**机制**（三层各自的职责）：

| 层 | 类 | 职责与要点 |
| --- | --- | --- |
| 桥接 | `DelegatingFilterProxy#doFilter` | 标准容器 Filter，按 bean name `springSecurityFilterChain` **延迟查找** Spring Bean 再委托——解决「容器注册 Filter 时 Spring 上下文还没就绪」的时序问题 |
| 路由 | `FilterChainProxy#doFilterInternal` | ① 按 `RequestMatcher`（不只是 URL，可以是 header、method 任意请求特征）挑**第一条**命中的 `SecurityFilterChain`；② 执行前后**清空 `SecurityContext`**（防止线程复用污染）；③ 应用 `HttpFirewall`（默认 `StrictHttpFirewall`，拦截路径混淆类请求）；④ 它是排障的最佳断点 |
| 执行 | `SecurityFilterChain` | 一条链持有自己的过滤器列表，链与链**独立配置**、长度可以不同——包括**零个过滤器**的链（`web.ignoring()` 的本质就是给匹配请求返回零过滤器链，见 9） |

Spring Security 的过滤器在 **DispatcherServlet 之外**（Servlet Filter 层），这与编码/CORS 等横切逻辑该放哪一层的讨论一致，层次对比见 [MVC 请求流程](../backend/java/spring/mvc-request-flow.md)。

**边界与代价**：三层桥接换来了「配置全在 Spring 里、链可按请求特征路由」的灵活性，代价是多一层间接——栈帧里出现 `DelegatingFilterProxy → FilterChainProxy → 各安全 Filter`，且容器注册的名字固定是 `springSecurityFilterChain`，改它需要自己装配。

### 2.2 多条链按 order 匹配：first-match

**结论**：`FilterChainProxy` 维护多条 `SecurityFilterChain`，按 order 升序遍历，**只执行第一条 `RequestMatcher` 命中的链**——没命中的链完全不参与。

```java
@Configuration
@EnableWebSecurity
public class MultiChainConfig {

    @Bean
    @Order(1)                                    // 数字小的先匹配
    SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
        http.securityMatcher("/api/**")          // 这条链只管 /api/**
            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
            .oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()))
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(AbstractHttpConfigurer::disable);
        return http.build();
    }

    @Bean
    @Order(2)
    SecurityFilterChain adminChain(HttpSecurity http) throws Exception {
        http.securityMatcher("/admin/**")
            .authorizeHttpRequests(auth -> auth.anyRequest().hasRole("ADMIN"))
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

**机制**：每条链用 `securityMatcher()` 声明自己的管辖范围；链内 `authorizeHttpRequests` 再对管辖范围内的每个请求做一次 first-match 授权裁决（见 5.2）——**注意是两层 first-match**：先选链，再选规则，两层的顺序错误是两类不同的典型事故（见 9）。

**边界与代价**：链一旦命中就独占请求，后面更细的链永远轮不到——所以「范围窄、要求严的链」要排前面。Boot 默认链 order 是 `SecurityProperties.BASIC_AUTH_ORDER`（-100）；一旦你声明了任何 `SecurityFilterChain` Bean，默认链整体让位——但多条自定义链之间仍靠 `@Order` 争抢，不写 order 的链排在最低优先级。

### 2.3 关键过滤器顺序表

**结论**：过滤器顺序由 `FilterOrderRegistration` 固定登记（数值决定先后，不可互换），理解顺序比记住全部类名更重要：**先做上下文与 exploit 防护 → 再认证 → 最后授权裁决**。

Boot 默认链（表单登录 + Basic + CSRF + 全请求认证）实际注册的 15 个过滤器（相对顺序已对照官方文档与 `FilterOrderRegistration` 源码核实；登记数值的版本口径见下方说明）：

| # | 过滤器 | 职责 |
| --- | --- | --- |
| 1 | `DisableEncodeUrlFilter` | 禁止把 session id 编码进 URL，防泄漏 |
| 2 | `WebAsyncManagerIntegrationFilter` | 把 `SecurityContext` 绑到 Servlet 异步机制（Callable 处理可用） |
| 3 | `SecurityContextHolderFilter` | 从 `SecurityContextRepository` 加载上下文放进 ThreadLocal（6.x 只读，见 3.1） |
| 4 | `HeaderWriterFilter` | 写默认安全响应头 |
| 5 | `CsrfFilter` | CSRF 校验（流程见 6.2） |
| 6 | `LogoutFilter` | 处理登出（默认 `POST /logout`） |
| 7 | `UsernamePasswordAuthenticationFilter` | 处理表单登录（默认 `POST /login`，流程见 4） |
| 8 | `DefaultLoginPageGeneratingFilter` | 自动生成 `GET /login` 页面 |
| 9 | `DefaultLogoutPageGeneratingFilter` | 自动生成登出确认页 |
| 10 | `BasicAuthenticationFilter` | HTTP Basic 认证 |
| 11 | `RequestCacheAwareFilter` | 重放认证前被保存的请求 |
| 12 | `SecurityContextHolderAwareRequestFilter` | 包装 request，暴露 Servlet 安全 API（`isUserInRole` 等） |
| 13 | `AnonymousAuthenticationFilter` | 兜底塞入匿名身份，让未登录请求也能被授权规则评估 |
| 14 | `ExceptionTranslationFilter` | 捕获 `AuthenticationException` / `AccessDeniedException` 转 HTTP 响应（见 6.4） |
| 15 | `AuthorizationFilter` | 链尾授权裁决（见 5.2） |

开启其它能力时，过滤器按登记顺序插入。**登记数值以 6.5/7.x 为准**——下表数值已对照 `FilterOrderRegistration` 的 6.5.x 分支与 main（7.x）源码逐一核实，两者完全一致；更早的 6.x 小版本数值不同（已实测 6.2.x：`CorsFilter`=900、`CsrfFilter`=1000、`BearerTokenAuthenticationFilter`=2500、`BasicAuthenticationFilter`=2600、`RememberMeAuthenticationFilter`=3000、`SessionManagementFilter`=3300、`SwitchUserFilter`=3700；6.3/6.4 未逐一核实，用时以对应版本源码为准），但**相对顺序始终稳定**——自定义过滤器的 `addFilterBefore`/`addFilterAfter` 按目标类定位，不受数值重排影响：

| 过滤器 | 登记序（6.5/7.x） | 何时出现 |
| --- | --- | --- |
| `CorsFilter` | 1000 | `cors()` 启用；在 `CsrfFilter`(1100) 之前，见 6.3 |
| `OAuth2AuthorizationRequestRedirectFilter` | 1300 | `oauth2Login()`；发起授权码重定向，见 8 |
| `OAuth2LoginAuthenticationFilter` | 1900 | `oauth2Login()`；处理回调 |
| `BearerTokenAuthenticationFilter` | 3000 | `oauth2ResourceServer()`；在 `BasicAuthenticationFilter`(3100) 之前，见 7 |
| `RememberMeAuthenticationFilter` | 3600 | 记住我功能 |
| `SessionManagementFilter` | 3900 | 6.x **默认不再注册**（职责收敛进认证机制），旧资料里它还在默认链是过时口径 |
| `SwitchUserFilter` | 4300 | 账号切换（simulate/impersonate） |

**边界与代价**：自定义过滤器通过 `addFilterBefore/addFilterAfter/addFilterAt` 按目标类的登记序插入——位置决定能力：想拦「认证之前」就插在认证 Filter 前，想复用「认证结果」就必须在其后。把 JWT 吊销检查插到 `BearerTokenAuthenticationFilter` 之后，被吊销的 token 已经完成认证，检查等于白做（见 7.5）。

**追问：为什么 CSRF 在认证之前、授权在最后？** CSRF 校验必须先于认证消费请求体（校验失败就该拒绝，不必先解析凭证）；授权必须最后——它是「所有认证、防护都完成后」的最终裁决，前面任何一环拒绝都不该轮到它。

### 2.4 版本演进：API 三次换代

**结论**：Spring Security 5→6→7 的主线是「配置类 → lambda DSL、MetadataSource → AuthorizationManager、Ant 匹配 → PathPattern」，三代 API 的对应关系是高频考点。

| 旧 API | 新 API | 版本节点 |
| --- | --- | --- |
| `WebSecurityConfigurerAdapter`（继承重写） | `SecurityFilterChain` Bean + lambda DSL | 5.7 弃用，**6.0 移除** |
| `SecurityContextPersistenceFilter`（读写一体） | `SecurityContextHolderFilter`（只读）+ 显式 `SecurityContextRepository#saveContext` | **6.0** 起（`requireExplicitSave=true`），旧过滤器弃用 |
| `SessionManagementFilter` 在默认链 | 默认不再注册，会话动作收敛进各认证机制 | **6.0** 起 |
| `FilterSecurityInterceptor` + `authorizeRequests` | `AuthorizationFilter` + `authorizeHttpRequests` | 5.8 弃用旧者，**6.x 默认**新者 |
| `AccessDecisionManager` / `AccessDecisionVoter` | `AuthorizationManager` | 5.8 起；**7.0** 旧 API 移入新模块 `spring-security-access` |
| `@EnableGlobalMethodSecurity` | `@EnableMethodSecurity` | 5.8 弃用旧者，7.0 清理弃用 API 时移除 |
| `AntPathRequestMatcher` / `MvcRequestMatcher` | `PathPatternRequestMatcher` | 6.5 可 opt-in，**7.0 默认且旧类移除**（`and()` 链式 DSL 也在 7.0 移除） |

**边界与代价**：网上资料大量停留在 5.x 口径（继承 `WebSecurityConfigurerAdapter`、`antMatchers`、`SecurityContextPersistenceFilter`），照抄会在 6.x 编译失败或在 7.x 直接失败——升级注意点集中在 10.3。

---

## 3. 认证架构源码走读

### 3.1 SecurityContextHolder：ThreadLocal 策略与线程池污染

**结论**：`SecurityContextHolder` 用**静态策略**持有「当前线程」的 `Authentication`，默认 `MODE_THREADLOCAL`（实现类 `ThreadLocalSecurityContextHolderStrategy`）；同线程任意层都取得到，跨线程必须显式传递，且 `FilterChainProxy` 保证请求结束清空。

**机制**：

- 三种策略：`MODE_THREADLOCAL`（默认）、`MODE_INHERITABLETHREADLOCAL`（子线程创建时继承）、`MODE_GLOBAL`（全局共享，独立客户端场景）。绝大多数应用不该改默认。
- 6.x 起 `SecurityContextHolderFilter#doFilter` **只负责读**：从 `SecurityContextRepository` 的 `loadDeferredContext` 拿上下文放入 holder；**保存是显式的**（认证成功时由机制自己调 `SecurityContextRepository#saveContext`）。这是 6.0 相对旧 `SecurityContextPersistenceFilter`（自动在响应提交前回写）最重要的行为变化。
- `FilterChainProxy#doFilterInternal` 在 finally 中 `SecurityContextHolder#clearContext`——Tomcat 工作线程是复用的，不清空会把上一个用户的身份带给下一个请求。
- 默认保存用 `DelegatingSecurityContextRepository`（组合 `RequestAttributeSecurityContextRepository` + `HttpSessionSecurityContextRepository`，请求属性优先、session 兜底）——该组合出自 6.0 迁移说明，本轮仅核实了「显式保存 + STATELESS 使用 `NullSecurityContextRepository`」两点的官方口径。

**坑：MODE_INHERITABLETHREADLOCAL + 线程池 = 身份污染。** `InheritableThreadLocal` 只在**线程创建的那一刻**从父线程复制值：

```java
// 反面教材：千万不要在生产改这个策略
SecurityContextHolder.setStrategyName(SecurityContextHolder.MODE_INHERITABLETHREADLOCAL);

// Tomcat 线程池的线程创建于容器启动期——继承不到任何登录态（永远为空）；
// 而应用自己 new 的短命线程池：若线程恰好在「带着 A 的登录态」时创建，
// 之后该线程被复用执行 B 的任务，B 一进来就是 A 的身份（越权事故）。
```

**实践：异步任务用委托执行器显式携带上下文**（机制与 ThreadLocal 通病见 [ThreadLocal 与上下文传递](../backend/java/concurrency/threadlocal.md)）：

```java
@Bean
ThreadPoolTaskExecutor taskExecutor() { /* 有界队列等配置，见线程池专题 */ }

// 提交任务时捕获提交者的身份，执行时恢复，执行完清理
@Bean
DelegatingSecurityContextAsyncTaskExecutor securityExecutor(TaskExecutor delegate) {
    return new DelegatingSecurityContextAsyncTaskExecutor(delegate);
}
// 纯 Executor 场景用 DelegatingSecurityContextExecutor，单任务用 DelegatingSecurityContextRunnable
```

**追问：为什么请求结束时框架要清空上下文？** 清空针对的是「线程复用 + 忘记清理」：FilterChainProxy 的 finally 清理是最后一道防线，但如果业务代码把 `SecurityContext` 传递到框架管辖之外的线程（比如自己 `new Thread`），防线就够不着——这是必须用委托执行器的原因。

### 3.2 Authentication：一张「已登录」的票

**结论**：认证的本质是把请求特征（表单密码、Bearer token、SAML 断言…）变成一个 `Authentication` 对象放进上下文。

| 接口方法 | 含义 | 表单登录场景取值 |
| --- | --- | --- |
| `getPrincipal()` | 身份本体 | 认证前是用户名字符串；认证后是 `UserDetails` |
| `getCredentials()` | 凭据 | 认证前是密码；**成功后凭据被擦除（`CredentialsContainer`）** |
| `getAuthorities()` | 权限集合 | `GrantedAuthority` 列表（见 5.1） |
| `isAuthenticated()` | 是否已认证 | 由构造器区分：`UsernamePasswordAuthenticationToken` 两个构造器分别产出未认证（两参）与已认证（三参带 authorities）版本 |

**边界与代价**：凭据擦除意味着认证成功后再 `getCredentials()` 是 null——这是设计而非 bug（防止密码滞留在 session 里）；但它连累了对 UserDetails 做**缓存**的场景：缓存里的对象凭据被擦后无法再用于重新认证，要么缓存前拷贝对象、要么关闭 `eraseCredentialsAfterAuthentication`（`ProviderManager` Javadoc 明确提示此坑）。

### 3.3 ProviderManager → DaoAuthenticationProvider → UserDetailsService 管线

**结论**：`AuthenticationManager` 是唯一入口接口（一个方法 `authenticate(Authentication)`）；默认实现 `ProviderManager` 把认证**委托给一组 `AuthenticationProvider` 策略**，每个 Provider 只认自己 `supports()` 的 token 类型；表单密码场景的默认 Provider 是 `DaoAuthenticationProvider`，它调用 `UserDetailsService` 查人、`PasswordEncoder` 验密码。

```text
认证 Filter（如 UsernamePasswordAuthenticationFilter#attemptAuthentication）
  → ProviderManager#authenticate：遍历 List<AuthenticationProvider>，跳过 supports() 为 false 的
  → AbstractUserDetailsAuthenticationProvider#authenticate（DaoAuthenticationProvider 的父类）
      → preAuthenticationChecks：账号是否锁定 / 过期 / 启用
      → DaoAuthenticationProvider#retrieveUser → UserDetailsService#loadUserByUsername
      → DaoAuthenticationProvider#additionalAuthenticationChecks → PasswordEncoder#matches
      → postAuthenticationChecks → createSuccessAuthentication（组装已认证 token + authorities）
  → ProviderManager#eraseCredentialsAfterAuthentication：凭据擦除
  → 全部 Provider 都不认这个 token → ProviderNotFoundException；都认但都失败 → 交给 parent AuthenticationManager 兜底
```

| 角色 | 类 | 职责 |
| --- | --- | --- |
| 门面 | `ProviderManager#authenticate` | 组合多个 Provider；可配 parent（多个链共享一套账号体系时常用）；默认擦除凭据 |
| 策略 | `AuthenticationProvider#authenticate / #supports` | 一类认证方式一个实现：`DaoAuthenticationProvider`（表单密码）、`JwtAuthenticationProvider`（Bearer token）、`RememberMeAuthenticationProvider` 等 |
| 查人 | `UserDetailsService#loadUserByUsername` | 只做「按用户名取 UserDetails」这一件事，与存储方式解耦 |
| 验密 | `DaoAuthenticationProvider#additionalAuthenticationChecks` | `PasswordEncoder#matches(rawPassword, userDetails.getPassword())` |
| 适配 | `UserDetails` | 容器里流转的用户模型：用户名、密码哈希、 authorities、账号状态四组开关 |

**机制**：你只要声明一个 `UserDetailsService` Bean 和一个 `PasswordEncoder` Bean，`InitializeUserDetailsBeanManagerConfigurer`（`AuthenticationConfiguration` 内的全局装配器）就会自动创建 `DaoAuthenticationProvider` 组装出全局 `AuthenticationManager`——这是「只写两个 Bean 就能登录」的原因。

**边界与代价**：

- `AbstractUserDetailsAuthenticationProvider` 默认 `hideUserNotFoundExceptions=true`：**用户不存在会被包装成 `BadCredentialsException`**，与密码错误的报错一致——防用户名枚举（见 [OWASP 专题](owasp-and-server-side-security.md)）。
- `DaoAuthenticationProvider` 的认证前后检查（锁定/过期/启用）发生在密码匹配**前后**，自定义 `UserDetails` 时这几个开关返回 false 会得到 `DisabledException` 等独立异常，排障时注意区分。
- 密码哈希算法与强度选型（BCrypt/Argon2/SCrypt 怎么挑）不在本文展开 → [密码与凭据存储专题](password-and-credential-storage.md)。

**追问：AuthenticationManager 怎么暴露成 Bean？** 两种：注入 `AuthenticationConfiguration#getAuthenticationManager()`（拿全局配置拼装的结果）；或在自定义认证 Filter 的装配器里 `AuthenticationManagerBuilder` 局部构建。前者简单，后者可以为不同链配不同的 Provider 组合。

### 3.4 实践：自定义 UserDetailsService 与两个坑

```java
@Service
public class DbUserDetailsService implements UserDetailsService {

    private final UserRepository repo;
    public DbUserDetailsService(UserRepository repo) { this.repo = repo; }

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        UserEntity user = repo.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("用户不存在: " + username));
        return org.springframework.security.core.userdetails.User
            .withUsername(user.getUsername())
            .password(user.getPassword())            // 存的是哈希摘要，不是明文
            .disabled(!user.isEnabled())
            .authorities(user.getRoles().stream()
                .map(r -> new SimpleGrantedAuthority("ROLE_" + r))
                .toList())
            .build();
    }
}

@Bean
PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }  // 强度选型见密码存储专题
```

**坑一：异常要抛 `UsernameNotFoundException`**，让框架去做防枚举包装；自己 catch 后返回 null 会 NPE，抛别的异常会绕过统一语义。
**坑二：别在这里做鉴权**。`UserDetailsService` 只管「这个人是谁、密码对不对的原料」；能不能访问 `/admin/**` 是 `AuthorizationFilter` 与方法安全的事，混在一起会让缓存策略、审计都说不清。

---

## 4. 一次表单登录的完整时序

**结论**：一次成功的登录 = CSRF 放行 → 组装未认证 token → ProviderManager 遍历验证 → 会话固定防护 → 写上下文 → 显式保存 → 成功处理器跳转。失败则清空上下文、统一报错。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant F as UsernamePasswordAuthenticationFilter
    participant PM as ProviderManager
    participant DP as DaoAuthenticationProvider
    participant UDS as UserDetailsService
    participant SAS as SessionAuthenticationStrategy
    participant SCH as SecurityContextHolder
    participant SUH as SavedRequestAwareAuthenticationSuccessHandler

    B->>F: POST /login（username、password、_csrf）
    Note over F: CsrfFilter（位置在登录 Filter 之前）已校验 _csrf
    F->>F: attemptAuthentication：取参组装「未认证」UsernamePasswordAuthenticationToken
    F->>PM: authenticate(token)
    PM->>PM: 遍历 providers，DaoAuthenticationProvider.supports() 命中
    PM->>DP: authenticate(token)
    DP->>UDS: retrieveUser → loadUserByUsername
    UDS-->>DP: UserDetails（密码哈希 + authorities）
    DP->>DP: additionalAuthenticationChecks → PasswordEncoder#matches
    alt 认证成功
        DP-->>PM: 已认证 token（principal=UserDetails，authorities 就位）
        PM->>PM: eraseCredentialsAfterAuthentication（凭据擦除）
        PM-->>F: Authentication
        F->>SAS: onAuthentication → 会话固定防护（默认 changeSessionId）
        F->>SCH: setContext(authentication)
        F->>F: SecurityContextRepository#saveContext（6.x 显式保存）
        F->>SUH: onAuthenticationSuccess → 重定向到登录前保存的请求
    else 认证失败
        DP-->>PM: BadCredentialsException（用户不存在也被包装成它）
        PM-->>F: AuthenticationException
        F->>SCH: clearContext()
        F->>F: RememberMeServices.loginFail → AuthenticationFailureHandler（默认跳 /login?error）
    end
```

**机制**（对应 `AbstractAuthenticationProcessingFilter#successfulAuthentication` / `#unsuccessfulAuthentication`）：

1. `UsernamePasswordAuthenticationFilter#attemptAuthentication`：`obtainUsername/obtainPassword` 读表单参数，组装**未认证** token，交给 `AuthenticationManager`——过滤器只管取参与委托，验证完全在 Provider 一侧。
2. 成功路径依次：`SessionAuthenticationStrategy#onAuthentication`（**会话固定防护：默认 `changeSessionId`，Servlet 3.1+ 下用 `HttpServletRequest#changeSessionId` 换 id 而不丢数据**；并发布 `SessionFixationProtectionEvent`）→ 写 `SecurityContextHolder` → `SecurityContextRepository#saveContext`（6.x 显式）→ `RememberMeServices.loginSuccess` → 发布 `InteractiveAuthenticationSuccessEvent` → `AuthenticationSuccessHandler`。
3. 默认成功处理器 `SavedRequestAwareAuthenticationSuccessHandler` 会回到「登录前想访问的 URL」——那个 URL 是 `ExceptionTranslationFilter` 在踢人去登录时存进 `RequestCache`、再由 `RequestCacheAwareFilter` 在后续请求重放的。
4. 失败路径：清空上下文 → `RememberMeServices.loginFail` → `AuthenticationFailureHandler`（默认 `SimpleUrlAuthenticationFailureHandler` 跳 `/login?error`，不区分用户不存在/密码错）。

**边界与代价**：`changeSessionId` 不复制属性、只换 id，代价最小；旧容器（Servlet 3.0-）默认 `migrateSession`（新 session + 拷贝属性）。会话固定攻击的完整攻防、session 生命周期工程（超时、并发控制、集群共享）归 [认证基础与会话专题](auth-basics-and-session.md)，Cookie/Session 语义见 [HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)。

**追问：前后端分离下这段时序哪些环节需要调整？** 成功/失败处理器要换成「返回 JSON/token」（6.5）；会话固定防护在 STATELESS 下没有意义（无 session 可固定）；`saveContext` 是否执行取决于要不要 session 记忆（6.1）。

---

## 5. 授权：GrantedAuthority、authorizeHttpRequests 与方法级安全

### 5.1 GrantedAuthority vs Role

**结论**：`GrantedAuthority` 是授权的最小单元（一个字符串权限）；**Role 只是「带 `ROLE_` 前缀的 GrantedAuthority」的约定**——`hasRole` 自动补前缀，`hasAuthority` 严格字面匹配。

| API | 匹配对象 | 前缀规则 | 典型用途 |
| --- | --- | --- | --- |
| `hasRole("ADMIN")` | `ROLE_ADMIN` | 自动补 `ROLE_` | 角色 |
| `hasAnyRole("ADMIN", "USER")` | 二者其一 | 自动补 | 多角色任一 |
| `hasAuthority("user:read")` | 字面 `user:read` | 不补 | 细粒度权限点 |
| `hasAnyAuthority(...)` | 字面其一 | 不补 | 多权限点任一 |
| `hasAllAuthorities(...)`（7.0） | 字面**全部** | 不补 | 全部满足 |
| `hasAllRoles(...)`（7.0） | `ROLE_` 全部 | 自动补 | 全部角色 |

**机制**：表达式求值入口是 `SecurityExpressionRoot`，`#hasRole` 内部做前缀拼接后转调 `#hasAuthority`。6.3 起发布一个 `RoleHierarchy` Bean（如 `RoleHierarchyImpl.fromHierarchyString("ROLE_ADMIN > ROLE_USER")`）即可同时作用于 URL 授权与方法安全，`ROLE_ADMIN` 自动获得 `ROLE_USER` 的全部权限。

**边界与代价**：**前缀不匹配是最常见的「权限明明有却不生效」**——JWT claim、数据库字段、`SimpleGrantedAuthority` 三处的 `ROLE_` 前缀必须统一：要么全部带前缀然后只用 `hasAuthority`，要么只在 `hasRole` 处隐式补。大小写敏感，`hasRole("admin")` 匹配的是 `ROLE_admin`。

### 5.2 AuthorizationFilter 与 authorizeHttpRequests

**结论**：6.x 起 URL 授权由链尾的 `AuthorizationFilter` 完成，规则按 `authorizeHttpRequests` 的**声明顺序 first-match**——第一条命中的规则就是最终裁决。

```java
http.authorizeHttpRequests(auth -> auth
        .requestMatchers("/api/auth/**").permitAll()      // ① 越具体的规则必须越靠前
        .requestMatchers("/api/admin/**").hasRole("ADMIN")
        .requestMatchers("/api/**").authenticated()        // ② 兜底
        .anyRequest().permitAll());                        // ③ 静态资源等
```

**机制**：规则被注册进 `RequestMatcherDelegatingAuthorizationManager`，`AuthorizationFilter#doFilter` 对请求逐条匹配，命中即调用对应 `AuthorizationManager#authorize`（7.0 起统一为 `authorize`，旧的 `#check` 移除）；抛 `AccessDeniedException` 交给 `ExceptionTranslationFilter`。

**边界与代价**：

- **first-match 语义下，`anyRequest()` 之后的规则全部失效**——静态资源 401、接口放行不生效，一大半是顺序错误（见 9）。
- `permitAll` ≠ 不过滤器链：请求仍走完整条链（上下文加载、CSRF、安全头都在），只是授权放行；想彻底跳过链用 `web.ignoring()`，代价见 9。
- 链式授权（URL 粒度）与方法安全（方法粒度）是**两套独立裁决**：URL 放行但方法上 `@PreAuthorize` 拒绝 → 403；反之亦然。团队规范里应明确「URL 层粗粒度分区、方法层细粒度控制」，避免两边规则互相「互补」导致没人说得清最终策略。

### 5.3 方法级安全与 @EnableMethodSecurity

**结论**：方法级安全基于 AOP 代理：`@EnableMethodSecurity` 默认启用 `@PreAuthorize/@PostAuthorize/@PreFilter/@PostFilter`；**Boot starter 并不默认开启方法安全**——不加这个注解，`@PreAuthorize` 静默失效。

| 注解 | 时机 | 说明 |
| --- | --- | --- |
| `@PreAuthorize("hasRole('ADMIN') and #id == authentication.principal.id")` | 方法执行前 | SpEL，支持引用参数（`#id`）与认证对象 |
| `@PostAuthorize("returnObject.owner == authentication.name")` | 方法返回后 | 可引用返回值 `returnObject`；异常也照抛 |
| `@PreFilter` / `@PostFilter` | 入参 / 返回值过滤 | 按表达式剔除集合元素；支持集合、数组、Map、未关闭的 Stream |
| `@AuthorizeReturnObject`（6.3+） | 返回对象代理 | 返回的**对象本身**再包一层代理，其方法上的注解继续生效；配合 `@HandleAuthorizationDenied` 做字段级脱敏 |
| `@Secured` / `@RolesAllowed` | 方法执行前 | 需 `securedEnabled = true` / `jsr250Enabled = true` 显式开启 |

**机制**：每种注解对应一个拦截器，顺序由 `AuthorizationInterceptorsOrder` 固定（`@PreFilter` 100 → `@PreAuthorize` 200 → `@PostAuthorize` 300 → `@PostFilter` 400），多个注解之间是 **and 语义**。注解可标在方法、类或接口上：类级被方法级覆盖；同一方法重复标同一注解不支持；从两个接口继承到同一个注解会启动失败（官方文档明确）。

**边界与代价**：方法安全是 AOP，就有 AOP 的一切边界（见 5.4）；`@PostFilter` 是**内存过滤**——SQL 已经把全量数据查回来了，只是内存里剔除，量大时是性能事故（见 10.2）。官方原话：内存过滤代价高，优先考虑在数据层过滤。

### 5.4 注解失效场景：和事务失效同根源

**结论**：`@PreAuthorize` 失效清单与 `@Transactional` 失效几乎同根源——**一切绕过代理的调用都不被拦截**（机制与解法完全一致，见 [Spring 事务详解](../backend/java/spring/transaction.md) 与 [IoC & AOP](../backend/java/spring/ioc-and-aop.md)）。

| 场景 | 原因 | 修复 |
| --- | --- | --- |
| 没加 `@EnableMethodSecurity` | Boot starter 不默认开启方法安全 | 加注解（默认即启用 prePost 系） |
| 同类内自调用 `this.method()` | `this` 是原始对象不是代理 | 拆 Bean（首选）/ 自注入配 `@Lazy` |
| private 方法 | 代理无法拦截 | 改 public |
| protected / 包可见方法 | CGLIB 类代理可拦截，JDK 接口代理不可；依赖代理类型，行为不一致 | 统一 public，规避歧义 |
| final 方法 | CGLIB 无法覆写，**静默不增强**（仅启动 warning） | 去掉 final（评审检查项） |
| 注解标在被两个接口同时继承的接口上 | 歧义，启动失败 | 直接标注具体实现方法 |
| 未注解的方法 | 方法安全只看注解，**没注解就不保护** | 链式授权兜底 `anyRequest().authenticated()`；方法层做细粒度补充 |

**实践**：把「权限注解 + 自调用」列入评审清单，与事务失效共用同一套检查规则；排查时先确认 Bean 是不是代理（`AopUtils.isAopProxy`），再确认注解是否真的被读取（TRACE 日志里能看到方法级授权决策）。

---

## 6. 前后端分离落地

### 6.1 STATELESS 与 SessionCreationPolicy

**结论**：分离架构下用 JWT/自包含 token 时，把会话策略设为 `STATELESS`：框架不再创建 session 存上下文，`SecurityContextRepository` 换成 `NullSecurityContextRepository`——每个请求都要自带凭据。

| 策略 | 行为 |
| --- | --- |
| `ALWAYS` | 每个请求都先建 session（`ForceEagerSessionCreationFilter` 上场） |
| `IF_REQUIRED` | 默认值：需要时才建（登录后存上下文等场景） |
| `NEVER` | 框架不主动建，但**可能仍有 session**——比如认证前保存请求到 `RequestCache` 会触发创建 |
| `STATELESS` | 不创建也不使用：上下文仓储换 `NullSecurityContextRepository`，且不保存请求 |

**机制**：`sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))`。注意 STATELESS 管的是**框架**行为——业务代码自己调 `request.getSession()` 仍会创建 session。

**边界与代价**：STATELESS 后每次请求都要验证 token（验签 + 查吊销），是无状态换来的每请求开销；HTTP Basic 等 stateless 机制天然匹配 STATELESS。会话过期、续期、并发控制这些「有 session 时代的问题」整体转移成「token 生命周期问题」（见 7.5 与 [JWT 深入专题](jwt-deep-dive.md)）。

### 6.2 CSRF：何时可关、何时必须保留

**结论**：CSRF 防的是「浏览器自动携带 cookie 的跨站写请求」——所以**凭据完全走 `Authorization` 头、绝不放 cookie 时可以关；一旦认证 token 存进 cookie（包括 JSESSIONID 还在用），必须保留**。

| 认证载体 | CSRF 决策 | 理由 |
| --- | --- | --- |
| token 放 `Authorization` 头（localStorage/内存） | 可 `csrf.disable()` | 攻击者无法用 JS 之外的跨站请求伪造出请求头 |
| token 放 cookie | **必须保留** | 浏览器跨站请求会自动带 cookie，与 session 时代风险一致 |
| session（JSESSIONID cookie） | **必须保留** | 同上 |

**机制**：`CsrfFilter` 的流程——加载 `DeferredCsrfToken`（6.0 起延迟加载，未用到不读 session）→ 通过 `CsrfTokenRequestHandler` 把 token 放进请求属性 → 仅对不安全方法（POST/PUT/DELETE/PATCH）校验：客户端 token（默认从参数 `_csrf` 或头 `X-CSRF-TOKEN`/`X-XSRF-TOKEN` 解析）与服务端持久化 token 对比，失败抛 `AccessDeniedException`。6.x 默认处理器是 `XorCsrfTokenRequestAttributeHandler`：**每次请求给 token 编码进随机数（BREACH 防护）**，解析时再解码比对。

**SPA + cookie 的官方配方**（token 放 cookie 且 JS 要读它）：

```java
@Bean
CsrfTokenRepository csrfTokenRepository() {
    return CookieCsrfTokenRepository.withHttpOnlyFalse(); // cookie 默认名 XSRF-TOKEN，JS 需读取所以关 HttpOnly
}

@Bean
CsrfTokenRequestHandler spaCsrfTokenRequestHandler() {
    return new SpaCsrfTokenRequestHandler(); // 官方文档的自定义实现：写响应走 XOR（BREACH 防护），
                                             // 读「头」走普通 handler——cookie 里存的是原始 token
}
```

**边界与代价**：`csrf.disable()` 是**整条链**关闭——那些仍用 cookie 的端点（如有 session 的管理后台）一起裸奔；正确做法是按路径关闭或干脆分离链（2.2）。CORS/CSRF 的攻防原理与双提交、SameSite 等缓解手段见 [CORS 与 Web 网络安全](../network/cors-and-web-network-security.md)。Spring Security 7 直接内置了 `http.csrf(csrf -> csrf.spa())` 替代上面的手写配方（见 10.3）。

### 6.3 CORS 与安全链的顺序

**结论**：`CorsFilter` 登记在 `CsrfFilter` 之前（6.5/7.x 口径 1000 对 1100，各认证 Filter 更后，数值口径见 2.3）——Spring Security 特意让 **CORS 处理先于 CSRF 与认证**，否则 preflight 请求（OPTIONS，不带凭据）会被 401/403 拦下，浏览器只看到「CORS 失败」，真实原因被掩盖。

```java
http.cors(Customizer.withDefaults());  // 找名为 corsConfigurationSource 的 CorsConfigurationSource Bean

@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("https://app.example.com")); // 生产别用 *
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-XSRF-TOKEN"));
    config.setAllowCredentials(true);
    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", config);
    return source;
}
```

**边界与代价**：CORS 是浏览器单方面遵守的协议，不是服务端安全机制——非浏览器客户端完全无视它；`Access-Control-Allow-Origin: *` 与 `Allow-Credentials: true` 组合无效且危险。同源策略、预检、常见绕过误区的完整讨论见 [CORS 与 Web 网络安全](../network/cors-and-web-network-security.md)。

### 6.4 401/403 的 JSON 化：EntryPoint 与 AccessDeniedHandler

**结论**：分离架构必须自定义两个出口，否则前端拿到的是 302 到 HTML 登录页或 Basic 弹窗。二者由 `ExceptionTranslationFilter#doFilter` 分流：**已认证但无权限 → `AccessDeniedHandler`（403）；未认证（或匿名）→ 先保存请求再走 `AuthenticationEntryPoint`（401）**。

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http.exceptionHandling(e -> e
        .authenticationEntryPoint(restEntryPoint())        // 401
        .accessDeniedHandler(restAccessDeniedHandler()));  // 403
    return http.build();
}

static AuthenticationEntryPoint restEntryPoint() {
    return (request, response, authException) -> {
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.getWriter().write("{\"code\":\"UNAUTHENTICATED\",\"message\":\"请先登录\"}");
    };
}

static AccessDeniedHandler restAccessDeniedHandler() {
    return (request, response, accessDeniedException) -> {
        response.setStatus(HttpServletResponse.SC_FORBIDDEN);
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.getWriter().write("{\"code\":\"FORBIDDEN\",\"message\":\"无权访问\"}");
    };
}
```

**边界与代价**：`AccessDeniedException` 也可能从方法安全抛出并被 MVC 的 `@ExceptionHandler` 先截获（异常解析在 DispatcherServlet 内）——同一套 403 语义要保证两条出口一致。前端拿 401 后引导重新认证、403 后提示无权限的交互约定，属于 API 设计规范（见 [API 安全设计专题](api-security-design.md)）。

### 6.5 JSON 登录的两种实现与取舍

**结论**：JSON 登录有两条实现路线：自定义认证 Filter（在 Filter 层接管 `/login`）或 Controller 里手动 `authenticate`。**功能完整性选 Filter，可控性选 Controller**，但后者必须自己补齐上下文与会话策略。

| 维度 | 自定义 Filter（继承 `UsernamePasswordAuthenticationFilter`） | Controller 手动 authenticate |
| --- | --- | --- |
| 触发层级 | Servlet Filter，DispatcherServlet 之前 | Controller 方法内，享受统一异常处理 |
| 自动联动 | 成功/失败处理器、`SessionAuthenticationStrategy`（会话固定）、RememberMe 全部复用 | 全部要手动处理，漏一项就是会话固定漏洞 |
| 登录失败路径 | 走 `AuthenticationFailureHandler`，与 401 出口统一 | 返回自定义 JSON，需自行对齐语义 |
| 上手成本 | 需理解 Filter 插入位置与请求匹配器 | 十几行代码，直觉 |
| 适用 | 完整登录语义（含 session、RememberMe） | 纯 STATELESS + JWT 的轻量场景 |

```java
// 路线一：自定义 Filter，替换默认表单过滤器
public class JsonLoginFilter extends UsernamePasswordAuthenticationFilter {

    private final ObjectMapper mapper = new ObjectMapper();

    public JsonLoginFilter(AuthenticationManager am, AuthenticationSuccessHandler success,
                           AuthenticationFailureHandler failure) {
        super(am);
        setRequiresAuthenticationRequestMatcher(
                new AntPathRequestMatcher("/api/auth/login", HttpMethod.POST.name()));
        setAuthenticationSuccessHandler(success);
        setAuthenticationFailureHandler(failure);
    }

    @Override
    public Authentication attemptAuthentication(HttpServletRequest request,
                                                HttpServletResponse response) throws AuthenticationException {
        JsonLogin body = readBody(request);                       // 从 JSON body 读 username/password
        UsernamePasswordAuthenticationToken token =
                UsernamePasswordAuthenticationToken.unauthenticated(body.username(), body.password());
        setDetails(request, token);
        return getAuthenticationManager().authenticate(token);    // 之后的流程完全复用父类（见第 4 章）
    }
}

// 注册：占据默认表单过滤器的槽位
http.addFilterAt(jsonLoginFilter, UsernamePasswordAuthenticationFilter.class)
    .formLogin(AbstractHttpConfigurer::disable);
```

版本注记：上面匹配器用的 `AntPathRequestMatcher` 在 Spring Security 7.0 已移除，7.x 改用 `PathPatternRequestMatcher.withDefaults().matcher(HttpMethod.POST, "/api/auth/login")` 定位登录端点（见 10.3）。

```java
// 路线二：Controller 手动认证（STATELESS 场景）
@PostMapping("/api/auth/login")
public Map<String, Object> login(@RequestBody JsonLogin body, HttpServletRequest req,
                                 HttpServletResponse res) {
    Authentication auth = authenticationManager.authenticate(
            UsernamePasswordAuthenticationToken.unauthenticated(body.username(), body.password()));
    SecurityContext context = SecurityContextHolder.createEmptyContext();  // 别复用 getContext，避免竞态
    context.setAuthentication(auth);
    SecurityContextHolder.setContext(context);
    securityContextRepository.saveContext(context, req, res);  // 是否保存由会话策略决定（见 6.1）
    return Map.of("token", issueToken(auth));                  // 签发见 7.4
}
```

**边界与代价**：路线二漏掉 `SessionAuthenticationStrategy` 意味着有 session 的应用没做会话固定防护——有 session 就别用路线二。路线一要注意：`addFilterAt` 后默认的表单解析逻辑仍会被 `formLogin()` 配置争抢，二选一，别同时启用。

---

## 7. JWT 集成：resource server 路线

### 7.1 starter 与最小配置

**结论**：验证第三方签发的 JWT，用 **resource server** 路线（`spring-boot-starter-oauth2-resource-server`）而不是手写过滤器——解析、验签、时间校验、类型校验全部框架化，且自动接上认证管线与授权表达式。

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http.csrf(AbstractHttpConfigurer::disable)                       // token 走 Authorization 头，见 6.2
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/auth/**").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()))
        .exceptionHandling(e -> e.authenticationEntryPoint(restEntryPoint())
                                   .accessDeniedHandler(restAccessDeniedHandler()));
    return http.build();
}
```

```properties
# 二选一：issuer-uri 会读 OIDC 发现文档拿 JWK Set；jwk-set-uri 直接指定
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://auth.example.com
spring.security.oauth2.resourceserver.jwt.jwk-set-uri=https://auth.example.com/.well-known/jwks.json
```

**机制**：`BearerTokenAuthenticationFilter`（登记序 3000，6.5/7.x 口径、见 2.3；在 Basic 之前）提取 `Authorization: Bearer xxx` → `JwtAuthenticationProvider` → `JwtDecoder` 验签与校验 → `JwtAuthenticationConverter` 转 authorities → 认证完成，`Authentication` 的 principal 是 `Jwt` 对象。

### 7.2 JwtDecoder：HS256 与 RS256 的取舍

**结论**：HS256（对称）简单但**签名方与所有校验方共享同一密钥**；RS256（非对称）私钥签发、公钥校验，校验方只需从 JWK Set 端点取公钥——**多服务、第三方接入、密钥轮换，一律 RS256**。

| 维度 | HS256（`NimbusJwtDecoder.withSecretKey`） | RS256（`withIssuerLocation` / `withJwkSetUri`） |
| --- | --- | --- |
| 密钥形态 | 共享对称密钥，**至少 256 bit** | 私钥（签发方）/ 公钥（校验方，经 JWK Set 分发） |
| 谁能校验 | 知道密钥的任何一方（= 也能签发，**不能发给不可信方校验**） | 只有私钥方能签发，公钥方只能验 |
| 密钥轮换 | 全体同步换，风险窗口大 | 校验方拉取新 JWK Set 即完成，无感 |
| 适用 | 单体内聚服务、内部极简场景 | 微服务、开放平台、与 IdP 集成 |

```java
// HS256：密钥必须 ≥ 256 bit（32 字节），弱密钥直接被拒绝
@Bean
JwtDecoder hs256Decoder(@Value("${app.jwt.secret}") byte[] secret) {
    SecretKey key = new SecretKeySpec(secret, "HmacSHA256");
    return NimbusJwtDecoder.withSecretKey(key).build();
}

// RS256：issuer-uri 模式（Boot 自动配置）；手动模式如下
@Bean
JwtDecoder rs256Decoder() {
    return NimbusJwtDecoder.withJwkSetUri("https://auth.example.com/.well-known/jwks.json").build();
}
```

**边界与代价**：RS256 的校验方要能访问 JWK Set 端点（网络依赖 + 缓存刷新延迟——轮换后的新 token 在缓存刷新前可能验不过）；7.0 起 `NimbusJwtDecoder` 默认拉取 JWK Set 的连接/读取超时从 500ms 提到 30s（见 10.3）。密钥保管与算法选型细节见 [加密实践与避坑专题](crypto-practice-and-pitfalls.md)，JWT 结构与签名原理见 [JWT 深入专题](jwt-deep-dive.md)。

### 7.3 JwtAuthenticationConverter：claim → authorities

**结论**：resource server 默认把 `scope`/`scp` claim 转成 `SCOPE_xxx` authorities（面向 OAuth2 scope 语义）；业务系统要用自己的 `roles` claim 就得自定义转换器——**前缀拼接由你自己负责**（见 5.1 的前缀坑）。

```java
@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {
    JwtGrantedAuthoritiesConverter roles = new JwtGrantedAuthoritiesConverter();
    roles.setAuthoritiesClaimName("roles");     // 读自定义 claim
    roles.setAuthorityPrefix("ROLE_");          // 自己拼前缀，与 hasRole 对齐
    JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(roles);
    return converter;
}
```

**边界与代价**：一个转换器只能产出一组 authorities——既要 scope 又要 roles 时，写一个组合 converter 把两组结果合并。`scope` 是「客户端能做什么」的 OAuth2 语义，`roles` 是「用户是谁」的业务语义，混在一个 claim 里会让 token 面向的受众混乱（受众/claim 设计见 [OAuth2 与 OIDC 专题](oauth2-and-oidc.md) 与 [API 安全设计专题](api-security-design.md)）。

### 7.4 自签发与端到端校验

**结论**：自签发用 `NimbusJwtEncoder`（spring-security-oauth2-jose），claim 至少含 `iss/sub/exp/jti`，角色放自定义 claim；校验端到端验证一次「签发 → 资源端验签 → 转换 → 授权」闭环。

```java
// 签发端（auth 服务）
@Bean
JwtEncoder jwtEncoder(RSAKey rsaKey) throws JOSEException {
    JWKSet jwkSet = new JWKSet(rsaKey);                    // rsaKey 同时含公私钥
    return new NimbusJwtEncoder(new ImmutableJWKSet<>(jwkSet));
}

public String issue(UserEntity user) {
    Instant now = Instant.now();
    JwtClaimsSet claims = JwtClaimsSet.builder()
        .issuer("https://auth.example.com")
        .subject(String.valueOf(user.getId()))
        .issuedAt(now)
        .expiresAt(now.plus(Duration.ofMinutes(15)))       // 短寿命 + refresh 流程，见 jwt-deep-dive.md
        .id(UUID.randomUUID().toString())                  // jti：吊销黑名单的主键（见 7.5）
        .claim("roles", user.getRoles())
        .build();
    return jwtEncoder.encode(JwtEncoderParameters.from(claims)).getTokenValue();
}
```

```java
// 资源端：验签由 JwtDecoder 完成；业务代码里 principal 就是 Jwt
@GetMapping("/api/me")
public Map<String, Object> me(@AuthenticationPrincipal Jwt jwt) {
    return Map.of("sub", jwt.getSubject(), "roles", jwt.getClaimAsStringList("roles"));
}
```

**边界与代价**：`Jwt` 的 principal 不是 `UserDetails`——`loadUserByUsername` 在这条链路里不会被调用；需要业务用户对象时在 `JwtAuthenticationConverter` 里查库合并（代价：每请求查库，考虑缓存）。JWT 的过期策略、refresh token、防篡改细节归 [JWT 深入专题](jwt-deep-dive.md)；传输层必须 HTTPS，见 [HTTPS 与 TLS](../network/https-and-tls.md)。

### 7.5 吊销黑名单过滤器的插入位置

**结论**：JWT 天然无状态，吊销要靠一个在**认证之前**执行的过滤器查黑名单——插到 `BearerTokenAuthenticationFilter` **之前**（`addFilterBefore` 按类引用定位，登记数值口径见 2.3）；若插到其后，token 已经完成认证，查了也拦不住本次请求。

```java
@Component
public class JwtRevocationFilter extends OncePerRequestFilter {

    private final TokenRevocationService revocationService;   // Redis set / 库表，方案对比见 jwt-deep-dive.md

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        String header = request.getHeader(HttpHeaders.AUTHORIZATION);
        return header == null || !header.startsWith("Bearer ");  // 无 token 请求直接放行，别多做任何事
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        if (revocationService.isRevoked(extractJti(request))) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("{\"code\":\"TOKEN_REVOKED\"}");
            return;                                             // 短路：不继续走链
        }
        chain.doFilter(request, response);
    }
}

// 注册：必须在资源服务器认证过滤器之前
http.addFilterBefore(jwtRevocationFilter, BearerTokenAuthenticationFilter.class);
```

**边界与代价**：黑名单等于把「无状态」往「有状态」拉回一半——每个请求多一次存储查询（Redis O(1)，仍要计入 P99）；`shouldNotFilter` 优化能省掉静态资源与匿名请求的查询。吊销的三方案对比（短 TTL + 黑名单 / 版本号 / refresh 轮换）及其取舍归 [JWT 深入专题](jwt-deep-dive.md)，本文只锁定「插入位置必须在认证之前」这一工程事实。

---

## 8. OAuth2 client 登录：oauth2Login()

### 8.1 两个过滤器与四个端点

**结论**：`oauth2Login()` 把应用变成 OAuth2 client：`OAuth2AuthorizationRequestRedirectFilter`（1300）负责跳转授权页，`OAuth2LoginAuthenticationFilter`（1900）处理回调完成授权码交换——协议细节（授权码、PKCE、state）见 [OAuth2 与 OIDC 专题](oauth2-and-oidc.md)，本节只讲集成与账号合并。

| 端点 | 处理者 | 作用 |
| --- | --- | --- |
| `GET /oauth2/authorization/{registrationId}` | `OAuth2AuthorizationRequestRedirectFilter` | 组装授权请求（含 state/PKCE）重定向到 IdP |
| `GET /login/oauth2/code/{registrationId}` | `OAuth2LoginAuthenticationFilter` | 接收回调，换 token、拉用户信息、完成认证 |
| `GET /login`（可自定义） | 默认登录页 | 多个 registrationId 时自动生成选择页 |
| 登录成功跳转 | `SavedRequestAwareAuthenticationSuccessHandler` | 回到登录前目标页 |

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          github:
            client-id: ${GITHUB_CLIENT_ID}
            client-secret: ${GITHUB_CLIENT_SECRET}
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
```

**边界与代价**：`oauth2Login()` 默认仍是有 session 的登录态——与 STATELESS JWT 体系并存时要分链（2.2），别在一条链里混两套会话语义；跨多系统的统一认证/登出属于 SSO 范畴，见 [SSO 与身份联邦专题](sso-and-identity-federation.md)。

### 8.2 自定义 OAuth2UserService 与 oidcUser vs oAuth2User

**结论**：IdP 返回的身份不等于本地账号——在自定义 `OAuth2UserService` 里做「远端身份 → 本地账号」的合并与首次建号，并把本地权限合并进 authorities；认证后的 principal 有两种类型，取决于 provider 是否启用了 OIDC（scope 含 `openid`）。

| 维度 | `OAuth2User` | `OidcUser` |
| --- | --- | --- |
| 产出者 | `DefaultOAuth2UserService` | `OidcUserService` |
| 额外能力 | 用户信息端点的属性 | 继承 OAuth2User，**多一个 ID Token**（`getIdToken()`，含 `sub/email/...` claims） |
| 判定条件 | scope 不含 `openid` | scope 含 `openid` |
| 取身份唯一键 | `getName()`（映射自 IdP 属性） | 推荐 ID Token 的 `sub` claim（跨客户端稳定） |

```java
@Service
public class MergingOAuth2UserService extends DefaultOAuth2UserService {

    private final UserRepository repo;
    public MergingOAuth2UserService(UserRepository repo) { this.repo = repo; }

    @Override
    public OAuth2User loadUser(OAuth2UserRequest request) throws OAuth2AuthenticationException {
        OAuth2User remote = super.loadUser(request);                       // 先拿远端身份
        String provider = request.getClientRegistration().getRegistrationId();
        String externalId = remote.getName();
        UserEntity local = repo.findByProviderAndExternalId(provider, externalId)
            .orElseGet(() -> repo.save(UserEntity.firstLogin(provider, externalId, remote.getName())));
        Set<GrantedAuthority> merged = Stream.concat(
                remote.getAuthorities().stream(),                          // IdP 给的
                local.getRoles().stream().map(r -> new SimpleGrantedAuthority("ROLE_" + r)))  // 本地的
            .collect(Collectors.toSet());
        return new DefaultOAuth2User(merged, remote.getAttributes(), externalId);
    }
}

http.oauth2Login(oauth2 -> oauth2
    .userInfoEndpoint(u -> u.userService(mergingOAuth2UserService)));
```

**边界与代价**：合并逻辑在登录路径上，别做慢查询；「同邮箱多 provider」的账号关联策略（自动合并还是要求确认）是产品决策，实现上建议先存 `(provider, externalId)` 唯一键、合并走人工流程。安全侧还要验证回调 state、校验重定向 URL 白名单——细节见 [OWASP 专题](owasp-and-server-side-security.md)。

---

## 9. 配置错误清单与排查

**结论**：Spring Security 的配置错误几乎都是「不报错但不生效」或「报错但原因在别处」，以下清单按出现频率排序，配合 TRACE 日志能解决九成问题。

| # | 症状 | 根因 | 修复 |
| --- | --- | --- | --- |
| 1 | `permitAll` 的接口还是 401 | 规则写在 `anyRequest().authenticated()` **之后**——first-match 下永远不命中 | 越具体的规则越靠前；`anyRequest` 兜底放最后 |
| 2 | 静态资源 401 | `/css/**` 等没放行，或默认链被自定义链顶替后丢了静态资源规则 | `requestMatchers("/css/**", "/js/**").permitAll()`；注意与 ignoring 的差别（见 #7） |
| 3 | 更细的规则被吞 | `/api/**` 排在 `/api/admin/**` 之前，前者先命中 | 窄匹配在前，宽匹配在后 |
| 4 | POST 全部 403 | CSRF 没带 token / 认证走 header 却忘了关 CSRF | 按 6.2 的表格决策，别无脑 disable |
| 5 | `@PreAuthorize` 无效 | 没加 `@EnableMethodSecurity`（Boot 不默认开）/ 自调用 / private | 见 5.4 清单 |
| 6 | 关了 CSRF 但认证还在用 cookie | 决策看「凭据载体」而不是「嫌 CSRF 烦」 | token 放 header 才能关（6.2） |
| 7 | 想彻底跳过某些路径 | `permitAll` 仍走全链（性能敏感的极热路径） | `webSecurityCustomizer().ignoring()`：**零过滤器链**（无上下文、无 CSRF、无安全头）——快，但等于裸奔；官方口径是只用于静态资源且匹配必须收窄 |
| 8 | 接口返回 302 到 HTML | 默认 `formLogin` 的 EntryPoint 在工作 | 自定义 401 JSON 出口（6.4） |
| 9 | 自定义链没生效 | `securityMatcher` 没写（默认全匹配）→ 抢先吞掉其它链的请求；或 order 比 Boot 默认链大 | 每条链显式 `securityMatcher` + 显式 `@Order` |
| 10 | 权限明明有却 403 | `ROLE_` 前缀不统一（5.1）；或 URL 层与方法层规则「互补」打架（5.2） | 统一前缀；明确两层授权的分工 |

**排查三板斧**：

```properties
# 1) TRACE：启动时打印每条链的过滤器清单，请求时打印每个过滤器的命中与放行
logging.level.org.springframework.security=TRACE
```

- 启动日志看链：`DefaultSecurityFilterChain` 会输出 `Will secure any request with [DisableEncodeUrlFilter, ...]`——自定义过滤器没注册、顺序不对，在这里一眼看穿；
- 请求日志看位置：每个 Filter 打 `Invoking CsrfFilter (5/15)` 这样的序号，确认请求到底走了哪条链的第几个过滤器；
- 401/403 的真实原因**只在服务端日志**，响应体不带细节（防探测）——先查日志再猜配置。

---

## 10. 与业务权限结合及 Security 7 升级

### 10.1 动态 URL 权限：从库加载的取舍

**结论**：`authorizeHttpRequests` 是**编译期硬编码**；要运营人员可配的 URL 权限，就把链尾授权整体替换为自定义 `AuthorizationManager<RequestAuthorizationContext>`，从库里加载「路径 → 所需权限」并缓存。权限模型本身（RBAC 表设计）见 [权限模型与 RBAC 专题](access-control-and-rbac.md)。

```java
// 链尾全部交给自定义 manager：连 permitAll 的语义也由 manager 决定
http.authorizeHttpRequests(auth -> auth.anyRequest().access(requestAuthorizationManager));

@Component
public class RequestAuthorizationManager implements AuthorizationManager<RequestAuthorizationContext> {

    // 缓存：路径 → 所需权限。变更（后台改配置）时主动失效；注意 7.0 起接口方法是 authorize 而非 check
    @Override
    public AuthorizationDecision check(Supplier<Authentication> authentication,
                                       RequestAuthorizationContext context) {
        String path = context.getRequest().getRequestURI();
        Set<String> required = ruleCache.requiredAuthorities(path);
        boolean granted = required.isEmpty()                        // 无规则 = 拒绝（deny by default）
            || Optional.ofNullable(authentication.get())
                       .map(a -> a.getAuthorities().stream()
                           .anyMatch(g -> required.contains(g.getAuthority())))
                       .orElse(false);
        return new AuthorizationDecision(granted);
    }
}
```

| 维度 | DSL 硬编码 | 动态 AuthorizationManager |
| --- | --- | --- |
| 变更生效 | 改代码重发 | 配置生效（注意缓存失效与多实例同步） |
| 可审计 | 代码评审 | 需要操作日志与回滚手段 |
| 性能 | 内存匹配，最优 | 每请求一次缓存查询，注意 TTL 与热 key |
| 风险 | 低 | 配置错误可能全站放开——加「无规则默认拒绝」与发布审批 |

**边界与代价**：动态化把安全决策搬到数据库，换来灵活性、付出「正确性无法靠编译器保证」的代价——缓存失效延迟、多实例一致性、变更审计都要自己建；规模不大时 DSL + 定期评审往往更稳。

### 10.2 数据权限的代价：@PostFilter 不是行级权限

**结论**：`@PostFilter` 是**内存过滤**：SQL 已取回全量，再逐元素剔除——数据量大时是「查询 + 过滤」双重浪费；行级/字段级数据权限应该在 SQL 层（where 条件拼接、视图、MyBatis 拦截器）或用 `@AuthorizeReturnObject` 做展示脱敏，分层取舍见 [权限模型与 RBAC 专题](access-control-and-rbac.md)。

```java
// 反面教材：全量查回再过滤——十万行订单也全查
@PostFilter("filterObject.owner == authentication.name")
List<Order> allOrders() { return orderRepository.findAll(); }

// 正确姿势：过滤条件下沉到 SQL，Spring Security 只做入口授权
@PreAuthorize("hasAuthority('order:read')")
List<Order> myOrders(@AuthenticationPrincipal Long userId) { return orderRepository.findByOwner(userId); }
```

**边界与代价**：`@AuthorizeReturnObject` 给返回对象包代理（6.3+），配合 `@HandleAuthorizationDenied` 可实现「无权字段返回 null/掩码」——适合小对象脱敏；对大集合逐元素代理同样有开销。原则：**入口授权（URL/方法）在 Spring 层，数据过滤在数据层，展示脱敏在序列化层**，各司其职。

### 10.3 Security 7 / Boot 4 升级注意点（对照官方文档核实）

**结论**：Security 7.0（2025-11，随 Boot 4 / Framework 7 发布）是清理型大版本：**移除全部 6.x 弃用 API**，基线 Java 17，默认行为变化集中在匹配器与 CSRF。建议先升 6.5（6.x 末代，提供 7.0 式写法的 opt-in 开关）再升 7.0。

| 类别 | 变化 | 影响 |
| --- | --- | --- |
| 移除 | `and()` 链式 DSL、`authorizeRequests` | 统一 lambda DSL 与 `authorizeHttpRequests` |
| 移除 | `AntPathRequestMatcher` / `MvcRequestMatcher` | 一律 `PathPatternRequestMatcher`（7.0 默认）；DSL 要求绝对路径，servlet 前缀用 `PathPatternRequestMatcher.withDefaults().basePath("/mvc")` 显式声明 |
| 移动 | `AccessDecisionManager` / `AccessDecisionVoter` 等旧授权 API | 移入新模块 `spring-security-access`；业务代码应已用 `AuthorizationManager`（`#check` 也移除，统一 `#authorize`） |
| 移除 | OAuth2 password grant、OpenSAML 4、ApacheDS 容器 | 改授权码模式 + PKCE；OpenSAML 5；UnboundID |
| 默认 | `csrf.spa()` 内置（SPA + cookie 的官方配方，对应 6.2 的手写版） | 升级后可删自定义 `SpaCsrfTokenRequestHandler` |
| 默认 | `LoginUrlAuthenticationEntryPoint` 默认相对重定向 | 反代/多域名部署下检查跳转 URL |
| 默认 | Authorization Server 默认启用 PKCE；`JwtTypeValidator#jwt` 并入默认校验器集合（`typ` 头校验） | 自定义校验器链需复查 |
| 变更 | `NimbusJwtDecoder` 默认拉取 JWK Set 的连接/读取超时 500ms → 30s | 依赖「快速失败」的服务自行恢复短超时 |
| 生态 | Jackson 2 → Jackson 3（`SecurityJackson2Modules` → `SecurityJacksonModules`）；Spring Authorization Server 并入 Security；Kerberos 扩展并入 | 反序列化配置同步迁移 |
| 新能力 | 内置 MFA（一次性 token / Passkeys/WebAuthn 作第二因子）；`hasAllRoles`/`hasAllAuthorities`；`AuthorizationManagerFactory`；`Authentication.Builder`；Password4j 系列（Argon2/BCrypt/SCrypt/PBKDF2/Balloon Hashing） | 按需启用，不升级也有 6.x 等价物（Passkeys DSL 6.5 已有） |

上表「超时」与「typ 校验」两条的官方出处是 [OAuth 2.0 Migrations](https://docs.spring.io/spring-security/reference/migration/servlet/oauth2.html)（`NimbusJwtDecoder's Default Connect and Read Timeouts Are Now 30 Seconds`、`Validate typ Header with JwtTypeValidator` 两节）；「`basePath()`」一条出自 [Web Migrations（6.5 预备页）](https://docs.spring.io/spring-security/reference/6.5/migration-7/web.html)，其余条目见 [7.0 What's New](https://docs.spring.io/spring-security/reference/7.0/whats-new.html)。

Boot 4 侧还有代码库模块化（security 自动配置拆分）与 Jackson 3 基线的连带影响，升级清单方法见 [Boot 自动配置](../backend/java/spring/boot-autoconfiguration.md)与 Spring 主题的版本演进口径（[Spring 常见面试题总结](../backend/java/spring/summary.md) 第 10 节）。

---

## 11. 高频追问集

**Q1：为什么加了 Spring Security 依赖所有接口 401？**
期望答案：Boot 的 `SecurityFilterChainConfiguration#defaultSecurityFilterChain` 在你没有任何自定义 `SecurityFilterChain` Bean 时装配默认链：`anyRequest().authenticated()` + 表单登录 + Basic + CSRF 全开。自己声明一个 `SecurityFilterChain` Bean 即可接管；前 401 的具体形态（302 登录页 / `WWW-Authenticate: Basic`）取决于命中的认证机制。

**Q2：SecurityContextHolder 是 ThreadLocal，线程池下有什么问题？**
期望答案：默认策略 `MODE_THREADLOCAL`，跨线程拿不到；`MODE_INHERITABLETHREADLOCAL` 只在**线程创建时**复制，池化线程早创建拿不到、带身份创建的线程被复用会污染下一个任务的身份。正解是不改策略，用 `DelegatingSecurityContextExecutor/AsyncTaskExecutor` 显式携带与清理；框架自身的清理靠 `FilterChainProxy` 的 finally。

**Q3：AuthenticationManager、ProviderManager、AuthenticationProvider 的关系？**
期望答案：前者是接口（`authenticate`），ProviderManager 是默认实现，持有 `List<AuthenticationProvider>` 逐个 `supports()` 试；没人认抛 `ProviderNotFoundException`，全失败交给 parent。每个 Provider 是一类认证方式（表单密码/JWT/RememberMe…）的策略实现。

**Q4：DaoAuthenticationProvider 认证一次做了什么？**
期望答案：前置检查（锁定/过期/启用）→ `retrieveUser` 调 `UserDetailsService#loadUserByUsername` → `additionalAuthenticationChecks` 调 `PasswordEncoder#matches` → 后置检查 → 组装已认证 token。用户不存在默认被包装成 `BadCredentialsException`（防用户名枚举）；成功后凭据被 `ProviderManager` 擦除。

**Q5：hasRole 和 hasAuthority 区别？**
期望答案：`hasRole` 自动补 `ROLE_` 前缀后按 `hasAuthority` 字面匹配；Role 不是独立机制，只是带前缀的 `GrantedAuthority` 约定。前缀在数据、转换器、表达式三处不一致是权限失效的头号原因。

**Q6：@PreAuthorize 为什么不生效？**
期望答案：按代理失效清单查：没加 `@EnableMethodSecurity`（Boot starter 不默认开方法安全）→ 自调用 → private/final → JDK 接口代理下的非 public 方法。与 `@Transactional` 失效同根源——绕过代理的调用不被拦截。

**Q7：STATELESS 和 NEVER 有什么区别？**
期望答案：`NEVER` 只是框架不主动建 session，但认证前保存请求等机制仍可能建；`STATELESS` 换 `NullSecurityContextRepository`、不保存请求、每请求自带凭据。STATELESS 管的是框架行为，业务代码自己 `getSession()` 依然会建。

**Q8：前后端分离 CSRF 直接关掉行不行？**
期望答案：看凭据载体：token 走 `Authorization` 头、不接受 cookie 认证 → 可以关；token 或 session 在 cookie 里 → 必须关不掉（浏览器跨站自动带 cookie）。SPA + cookie 用官方配方 `CookieCsrfTokenRepository.withHttpOnlyFalse()` + `SpaCsrfTokenRequestHandler`（7.0 起 `csrf.spa()`）。

**Q9：JWT 吊销检查的过滤器该放哪？**
期望答案：`addFilterBefore(jwtRevocationFilter, BearerTokenAuthenticationFilter.class)`——必须在认证 Filter 之前，否则被吊销 token 已完成认证；过滤器里用 `shouldNotFilter` 跳过无 token 请求。吊销三方案对比在 JWT 专题。

**Q10：web.ignoring() 和 permitAll() 差在哪？**
期望答案：`ignoring` 给匹配请求返回**零过滤器链**——上下文加载、CSRF、安全头全部不执行，性能最好但等于裸奔，只适合收窄后的静态资源；`permitAll` 走完整条链只是授权放行。安全敏感路径绝不用 ignoring。

**Q11：SecurityContextPersistenceFilter 和 SecurityContextHolderFilter 区别？**
期望答案：前者读写一体、响应提交前自动回写上下文；后者（6.x 默认）只读，保存改为认证机制显式调 `SecurityContextRepository#saveContext`，避免不可预期的 session 写入。旧过滤器已弃用，两者不可同时存在。

**Q12：升级 Spring Security 7 会遇到什么？**
期望答案：`and()`、`authorizeRequests`、`AntPathRequestMatcher/MvcRequestMatcher`、`AuthorizationManager#check` 全部移除；旧授权 API 移入 `spring-security-access` 模块；匹配器默认 `PathPatternRequestMatcher` 且要求绝对路径；CSRF 有内置 `spa()`；先升 6.5 用 opt-in 开关消化弃用警告，再升 7.0。

---

## 12. 参考资料

- Spring Security 官方文档 · Servlet 架构（过滤器链、DelegatingFilterProxy/FilterChainProxy）：<https://docs.spring.io/spring-security/reference/servlet/architecture.html>
- Spring Security 官方文档 · 认证架构（SecurityContextHolder/ProviderManager/EntryPoint）：<https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html>
- Spring Security 官方文档 · 会话管理（会话固定、SessionCreationPolicy）：<https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html>
- Spring Security 官方文档 · CSRF（默认处理器、SPA 配方）：<https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html>
- Spring Security 官方文档 · 方法级授权：<https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html>
- Spring Security 7.0 What's New：<https://docs.spring.io/spring-security/reference/whats-new.html>（7.0 版：<https://docs.spring.io/spring-security/reference/7.0/whats-new.html>）
- Spring Security 迁移指南：[入口](https://docs.spring.io/spring-security/reference/migration/index.html)、[OAuth 2.0 Migrations](https://docs.spring.io/spring-security/reference/migration/servlet/oauth2.html)（`NimbusJwtDecoder` 30s 超时、`JwtTypeValidator`）、[Web Migrations（6.5 预备页）](https://docs.spring.io/spring-security/reference/6.5/migration-7/web.html)（`PathPatternRequestMatcher` 默认与 `basePath()`）
- 过滤器顺序登记源码：`FilterOrderRegistration`（spring-security-config）：[6.5.x 分支 raw](https://raw.githubusercontent.com/spring-projects/spring-security/6.5.x/config/src/main/java/org/springframework/security/config/annotation/web/builders/FilterOrderRegistration.java)、[GitHub 页面](https://github.com/spring-projects/spring-security/blob/6.5.x/config/src/main/java/org/springframework/security/config/annotation/web/builders/FilterOrderRegistration.java)、[main（7.x）raw](https://raw.githubusercontent.com/spring-projects/spring-security/main/config/src/main/java/org/springframework/security/config/annotation/web/builders/FilterOrderRegistration.java)——6.5.x 与 7.x 数值完全一致，更早 6.x 数值不同但相对顺序一致（见 2.3）
- 本文源码锚点：`DelegatingFilterProxy#doFilter`、`FilterChainProxy#doFilterInternal`、`SecurityContextHolderFilter#doFilter`、`CsrfFilter#doFilterInternal`、`UsernamePasswordAuthenticationFilter#attemptAuthentication`、`AbstractAuthenticationProcessingFilter#successfulAuthentication` / `#unsuccessfulAuthentication`、`ProviderManager#authenticate`、`AbstractUserDetailsAuthenticationProvider#authenticate`、`DaoAuthenticationProvider#retrieveUser` / `#additionalAuthenticationChecks`、`ExceptionTranslationFilter#doFilter`、`AuthorizationFilter#doFilter`、`SecurityExpressionRoot#hasRole` / `#hasAuthority`、`InitializeUserDetailsBeanManagerConfigurer`、Boot `SecurityFilterChainConfiguration#defaultSecurityFilterChain`、`UserDetailsServiceAutoConfiguration`
- 本主题兄弟专题：[认证基础与会话](auth-basics-and-session.md)、[JWT 深入](jwt-deep-dive.md)、[OAuth2 与 OIDC](oauth2-and-oidc.md)、[SSO 与身份联邦](sso-and-identity-federation.md)、[权限模型与 RBAC](access-control-and-rbac.md)、[密码与凭据存储](password-and-credential-storage.md)、[OWASP 与服务端安全](owasp-and-server-side-security.md)、[加密实践与避坑](crypto-practice-and-pitfalls.md)、[API 安全设计](api-security-design.md)
- 跨主题：[MVC 请求流程](../backend/java/spring/mvc-request-flow.md)、[Spring 事务](../backend/java/spring/transaction.md)、[ThreadLocal 与上下文传递](../backend/java/concurrency/threadlocal.md)、[HTTP 语义、缓存与 Cookie](../network/http-semantics-caching-and-cookies.md)、[CORS 与 Web 网络安全](../network/cors-and-web-network-security.md)、[HTTPS 与 TLS](../network/https-and-tls.md)

> 核验说明：过滤器相对顺序、7.0 移除/默认变化、CSRF 默认处理器与 SPA 配方、会话固定默认值、STATELESS 语义、`@EnableMethodSecurity` 默认行为均已对照官方文档/源码核实；登记数值在 6.5.x 与 main（7.x）源码逐一比对一致（更早 6.x 数值不同，见 2.3），`NimbusJwtDecoder` 超时与 `typ` 校验出自 OAuth 2.0 迁移指南、`basePath()` 出自 6.5 Web 迁移页（链接见参考资料）；`DelegatingSecurityContextRepository` 的默认组合、`JwtGrantedAuthoritiesConverter` 默认 claim 名、Boot 自动配置类内部细节为官方文档既有口径，未在本轮逐一复验，引用时以对应版本文档为准。

---

## 附：一页速记

**默认行为**
1. 一加依赖全 401 = Boot 默认链：`anyRequest().authenticated()` + formLogin + Basic + CSRF；自定义 `SecurityFilterChain` Bean 即接管。
2. 默认随机密码是防弱口令的临时身份；默认行为防御的是 CSRF、会话固定、session id 泄漏、点击劫持。

**过滤器链**
3. 三层桥接：容器 Filter → `DelegatingFilterProxy`（springSecurityFilterChain）→ `FilterChainProxy`（挑第一条命中链、清上下文、HttpFirewall）→ `SecurityFilterChain`。
4. 顺序主线：上下文加载 → exploit 防护（CORS/CSRF/头）→ 认证 → 异常翻译 → `AuthorizationFilter` 链尾裁决；位置决定能力，插入位置错了功能就错。
5. 三次换代：Adapter → lambda DSL（6.0）；`FilterSecurityInterceptor/authorizeRequests` → `AuthorizationFilter/authorizeHttpRequests`（5.8 弃用/6.x 默认）；Ant → `PathPatternRequestMatcher` + 移除 `and()`（7.0）。

**认证**
6. 上下文在 `SecurityContextHolder`（ThreadLocal 策略）；跨线程用 Delegating 系执行器，别碰 `MODE_INHERITABLETHREADLOCAL`（池化污染）。
7. 管线：Filter 组装未认证 token → `ProviderManager` 遍历 Provider → `DaoAuthenticationProvider`（查人 + 验密）→ 已认证 token；用户不存在包装成 BadCredentials（防枚举），成功后凭据擦除。
8. 登录时序五件套：CSRF 先校验 → 验证 → `changeSessionId` 防会话固定 → 写上下文 → 6.x 显式 `saveContext`。

**授权**
9. Role = `ROLE_` 前缀的 GrantedAuthority；`hasRole` 自动补前缀、`hasAuthority` 字面匹配，三处前缀必须统一。
10. `authorizeHttpRequests` first-match：窄规则在前，`anyRequest` 兜底在后；`permitAll` 仍走全链，`ignoring` 是零过滤器链的裸奔。
11. 方法安全：`@EnableMethodSecurity` 必须显式加（Boot 不默认开）；失效与事务同根源——自调用、private/final、绕过代理。

**分离与 JWT**
12. STATELESS = `NullSecurityContextRepository` + 不存请求；CSRF 只看凭据载体：header 可关，cookie 必留；CORS 在 CSRF/认证之前（preflight 无凭据）。
13. 401/403 自定义出口：`AuthenticationEntryPoint` + `AccessDeniedHandler`；JSON 登录：要完整语义用自定义 Filter，纯无状态可 Controller 手动 authenticate（自己补会话策略）。
14. JWT 用 resource server 路线；HS256 共享密钥不外发，RS256 私签公验 + JWK 轮换；converter 自己拼 `ROLE_` 前缀；吊销过滤器插在 `BearerTokenAuthenticationFilter` 之前。
15. 动态 URL 权限 = 自定义 `AuthorizationManager` + 缓存 + 默认拒绝；数据权限下沉 SQL，`@PostFilter` 只是小数据量的内存过滤。

**一句话**
> Spring Security 的一切能力都发生在那条有固定顺序的过滤器链上——知道每个请求在第几个过滤器被放行、被拒绝、被保存，就掌握了它所有的「不报错但不生效」。

（本页完）
