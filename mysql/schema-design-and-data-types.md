# 表设计与数据类型：范式、字段选型与主键策略

> 一句话概括：表设计不是「把字段填进 CREATE TABLE」，而是在**行宽、索引体积、写入局部性、语义正确性**四个维度上做取舍——范式决定数据怎么拆，类型决定每个值占多少字节、怎么比较、怎么转换，主键决定整张表的物理排列和所有二级索引的体积；这篇文档把这三件事的机制、边界和源码证据一次讲透。

预计阅读时间：大约 90 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 MySQL 8.0（InnoDB）为基线，源码锚点统一用「源码文件#函数名」格式（如 `field.cc#Field_varstring::store`），均对照 mysql/mysql-server 仓库 8.0 分支（8.0.46）核实；版本结论对照 MySQL 8.0 Reference Manual 核实。8.4 LTS 差异已对照 8.4 手册注明（显示宽度/ZEROFILL 仍为弃用未移除、FLOAT/DOUBLE 的 AUTO_INCREMENT 在 8.4.0 移除、utf8mb3 在整个 LTS 系列继续支持）；9.x 创新版本未逐一核验，涉及时在文中说明。记录的物理结构见 [InnoDB 存储结构](innodb-storage-structure.md)，页分裂与索引结构见 [索引与 B+ 树](index-and-bplus-tree.md)，DDL 的在线变更见 [DDL 与在线表结构变更](ddl-and-online-schema-change.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触建表 | 1.1、2.1~2.2、3.1、3.5、5.1~5.2、6.3、8.1、9.1、10.1、第 11 章 | 三范式在消什么、类型字节速查、char/varchar 与 datetime/timestamp 的基本区别、为什么用自增主键 |
| 中级 / 日常开发 | 全部，重点 3.2~3.4、第 4 章、5.3、第 7 章、8.2~8.4、9.2~9.4、10.4 | 255 边界的真相、溢出页、时区转换、JSON 部分更新、索引长度限制、UUID 的问题与有序化 |
| 高级 / 准备面试深挖 | 3.2 源码口径、4.2、6.2、7.4、9.2 与 9.6 源码、10.4、第 11 章 | 记录层长度编码、DECIMAL 打包、AUTO-INC 锁模式、DB_ROW_ID 与复制风险、生成列实现 |
| 选型 / 架构 | 1.2~1.3、3.5、4.6、5.4、6.3、7.6、8.2、9.5 与 9.8、第 10 章 | 反范式的一致性成本、大字段拆分、金额方案、分布式主键、字段规范落地 |

目录：

1. 三范式与反范式
2. 整数类型：范围、字节与弃用的显示宽度
3. CHAR vs VARCHAR：定长与变长的存储账本
4. TEXT/BLOB vs VARCHAR：溢出页与三条限制
5. DATETIME vs TIMESTAMP：存储、范围与时区
6. DECIMAL vs FLOAT/DOUBLE：精确与近似
7. ENUM/SET 与 JSON：枚举、集合与半结构化
8. 字符集与排序规则：utf8mb4、collation 与索引长度
9. 主键策略：自增、UUID、雪花与隐式主键（重点）
10. 字段规范与生成列
11. 高频追问集
12. 参考资料
- 附：一页速记

---

## 1. 三范式与反范式

### 1.1 三范式各自消除什么

**结论**：1NF 消除「一个字段塞多个值」，2NF 消除「非主属性对联合主键的部分依赖」，3NF 消除「非主属性对主键的传递依赖」。三者层层递进，目标都是**让每个事实只存一份、只由它依赖的键决定**，从而消灭更新异常。

**机制**：用一张「订单明细」表演进过程：

| 范式 | 要求 | 反例 | 修正 |
| --- | --- | --- | --- |
| 1NF | 每列原子、不可再分 | `order_items` 列存 `"1001:2,1002:1"`（逗号分隔商品清单） | 拆成明细行，一行一个商品 |
| 2NF | 满足 1NF，且非主属性**完全依赖**整个主键 | 明细表主键 `(order_id, product_id)`，却存了 `product_name`——它只依赖 `product_id` | `product_name` 挪去商品表 |
| 3NF | 满足 2NF，且非主属性**不传递依赖**主键 | 订单表主键 `order_id`，存了 `user_id` 和 `user_phone`——电话依赖的是用户不是订单 | `user_phone` 挪去用户表 |

```sql
-- 3NF 的订单建模：每个事实只存一份
CREATE TABLE users (
  id        BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  phone     VARCHAR(20)     NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uk_phone (phone)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE orders (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id    BIGINT UNSIGNED NOT NULL,
  created_at DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  PRIMARY KEY (id),
  KEY idx_user_created (user_id, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE order_items (
  order_id   BIGINT UNSIGNED NOT NULL,
  product_id BIGINT UNSIGNED NOT NULL,
  quantity   INT UNSIGNED    NOT NULL,
  PRIMARY KEY (order_id, product_id)   -- 联合主键，数量完全依赖它
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

更新异常的直观理解：如果 `product_name` 冗余在每条明细里，商品改名要更新成千上万行，漏改一行就出现「同一商品两个名字」；范式化后只改商品表一行。

**边界/代价**：

- 范式化把数据拆到多张表，读取要 join；join 不是免费的（驱动表选择、回表、临时表），这是反范式存在的理由（1.2）。
- 3NF 之上还有 BCNF（主属性也不允许对键的部分/传递依赖），面试能说出「3NF 消除非主属性的传递依赖，BCNF 把约束扩展到主属性」即可，工程上绝大多数表到 3NF 就够。
- **JSON 列是 1NF 的「受控例外」**：一个 JSON 文档在关系模型里是一个原子值，但内部有结构。它用「放弃列级约束与索引」换「灵活结构」，代价见第 7 章。

**实践/追问**：

> **追问：范式是不是越高越好？**
> 期望答案：不是。范式是「消除冗余」的规范化手段，不是性能目标。OLTP 建模一般到 3NF，然后**有意识地、受控地**反范式（冗余字段、派生列）换查询性能；OLAP 宽表甚至刻意 star schema 化。判断标准是「这份冗余的一致性由谁维护、成本多大」，而不是范式等级。

### 1.2 反范式：用冗余换 join

**结论**：反范式不是「违反范式」，而是在范式化基础上**主动引入受控冗余**，用存储和一致性维护成本换 join 减少。常见三种形态：冗余字段、派生（汇总）列、垂直拆分。

**机制**：

| 形态 | 例子 | 省掉什么 | 一致性怎么维护 |
| --- | --- | --- | --- |
| 冗余字段 | 订单表存 `user_nick`（下单时快照） | 列表页 join 用户表 | 快照语义：下单后昵称变了也不改，**业务上接受不一致** |
| 派生列 | 订单表存 `item_count`、`total_amount` | 每次 `COUNT/SUM` 明细 | 应用层同事务双写 / 触发器 / binlog 订阅（Canal 等）+ 定时对账 |
| 垂直拆分 | 商品主表 + 商品详情表（大 TEXT） | 主表行宽，提高页密度 | 同库同事务写，或接受最终一致 |

**边界/代价**：

- 冗余字段分两类：**快照型**（订单里的成交价、昵称，本来就该定格）和**镜像型**（用户当前手机号）。前者无一致性问题；后者必须回答「谁负责同步、同步延迟多大、漏同步怎么兜底」。
- 双写不一致是反范式的第一事故源：两个 UPDATE 不在同一事务、或一个走缓存一个走库。兜底三件套：**同事务写、binlog 异步补偿、定时对账**。
- 强一致金额类数据不要做镜像冗余；要做就做「流水 + 余额」这种可由流水重算的派生结构。

**实践/追问**：

> **追问：订单列表要展示用户昵称，你怎么设计？**
> 期望答案：下单时把昵称作为快照冗余进订单表（`user_nick VARCHAR(64) NOT NULL DEFAULT ''`），列表页零 join；这是快照语义，用户改昵称不影响历史订单展示，业务可接受。若产品要求「历史订单也显示新昵称」，才需要 join 或镜像同步——先问清语义再选方案。

### 1.3 三个常见反模式

**结论**：EAV、逗号分隔列表、多态关联是「看起来灵活、实际上把关系数据库用成文件柜」的三大反模式，共同点是**放弃了类型约束、外键约束和索引能力**。

**机制与代价**：

| 反模式 | 典型结构 | 代价 | 替代 |
| --- | --- | --- | --- |
| EAV（实体-属性-值） | `entity_id, attr_name, attr_value VARCHAR` | 查一个实体的 5 个属性要 5 次自 join 行转列；值全是字符串无类型约束；无法对属性建有效索引；优化器无从估算 | 属性稳定 → 宽表；属性稀疏多变 → JSON 列 + 生成列索引（第 7 章）；属性按类目分化 → 分类目子表 |
| 逗号分隔列表 | `tags VARCHAR(255)` 存 `"java,mysql,redis"` | `FIND_IN_SET`/`LIKE '%x%'` 用不上索引；无法外键约束；增删标签要读改写整串，并发覆盖 | 关联表 `post_tags(post_id, tag_id)`；标签只读展示可冗余 JSON 数组 + 多值索引 |
| 多态关联 | `comments(target_type, target_id)` 同时指向文章/视频/商品 | 无法建外键（目标表不定）；join 要按 type 分支；`target_id` 无引用完整性，悬空引用无人发现 | 每类目标一张评论表；或一张评论表 + 多个可空外键列 + CHECK 保证恰好一个非空 |

**边界/代价**：EAV 并非一无是处——Magento 等商品属性极度动态的系统确实用它，但那是「用整个查询层的复杂度换 schema 灵活性」的明确交易，且通常配专门的索引表。面试要能说出「我知道它为什么存在，以及它的查询代价」。

**实践/追问**：

> **追问：为什么逗号分隔列表不能用索引？**
> 期望答案：B+ 树索引按「整个列值」排序，`FIND_IN_SET('mysql', tags)` 是对列值做函数运算，无法转成索引上的范围扫描；`LIKE '%mysql%'` 前导通配符同样用不上有序性。只有「以某标签开头」的 `LIKE 'mysql%'` 能走索引，但那不是包含语义。正解是把多值拆成行（关联表），让每个值成为独立的索引键。

---

## 2. 整数类型：范围、字节与弃用的显示宽度

### 2.1 字节与范围速查表

**结论**：五种整数类型只差字节数，选型原则是「**够用且最小**」——更小的类型意味着更窄的行、更小的索引、更高的页密度。

| 类型 | 字节 | 有符号范围 | 无符号范围 |
| --- | --- | --- | --- |
| TINYINT | 1 | -128 ~ 127 | 0 ~ 255 |
| SMALLINT | 2 | -32768 ~ 32767 | 0 ~ 65535 |
| MEDIUMINT | 3 | -8388608 ~ 8388607 | 0 ~ 16777215 |
| INT / INTEGER | 4 | -2147483648 ~ 2147483647 | 0 ~ 4294967295 |
| BIGINT | 8 | -9223372036854775808 ~ 9223372036854775807 | 0 ~ 18446744073709551615 |

（范围与字节数对照官方手册 Numeric Type Storage Requirements 核实。）

### 2.2 int(11) 不限制范围：显示宽度与 ZEROFILL 已弃用

**结论**：`INT(11)` 的 11 是**显示宽度**，不是取值范围也不是存储长度；`INT(4)` 照样能存 2147483647。显示宽度与 `ZEROFILL` 自 **8.0.17 起弃用**（8.4 仍接受、未移除），新代码不要再写。

**机制**：

- 显示宽度只配合 `ZEROFILL` 才有可见效果：`INT(4) ZEROFILL` 存 5 取出 `'0005'`（左补零到 4 位）；不配 ZEROFILL 时宽度对存取毫无影响。官方手册原话：「The display width does not constrain the range of values that can be stored in the column.」
- `ZEROFILL` 会自动附加 `UNSIGNED`；且列参与表达式或 UNION 时 ZEROFILL 被忽略。
- 8.0.17 同时弃用了三件事：整数显示宽度、ZEROFILL、**FLOAT/DOUBLE/DECIMAL 的 UNSIGNED**（改用 CHECK 约束）；FLOAT/DOUBLE 的 AUTO_INCREMENT 也在 8.0.17 弃用、**8.4.0 正式移除**（已对照 8.4 手册核实）。

```sql
CREATE TABLE t_int (a INT(4), b INT(4) ZEROFILL);
INSERT INTO t_int VALUES (12345, 5);
SELECT a, b FROM t_int;
-- a = 12345（完整存下，宽度不截断）, b = '0005'（补零显示）
-- 8.0.17+ 建表时两条 deprecation warning
```

**边界/代价**：唯一的「例外」是 `TINYINT(1)`——`BOOL`/`BOOLEAN` 是它的同义词，`TRUE`/`FALSE` 求值为 1/0；许多驱动（如 Connector/J 的 `tinyInt1isBit`）把 `TINYINT(1)` 映射成布尔。所以布尔列写 `TINYINT(1)` 或 `BOOLEAN` 都行，但**别用 TINYINT(1) 存 0/1 以外的状态**，驱动可能把它当布尔截断。

**实践/追问**：

> **追问：int(11) 和 int(4) 存的东西有区别吗？为什么老代码全是 int(11)？**
> 期望答案：存储和范围完全一样，都是 4 字节。11 是 INT 有符号最大值的十进制位数（含符号位），是历史客户端工具的显示习惯，不是约束。8.0.17 起显示宽度弃用，新表直接写 `INT`；需要补零展示用 `LPAD()` 在查询层做。

### 2.3 UNSIGNED：范围平移与减法下溢

**结论**：`UNSIGNED` 把范围整体平移到非负半轴（字节数不变），适合「天然非负」的量；但它带来一个经典坑：**无符号减法下溢**。

```sql
CREATE TABLE t_u (a INT UNSIGNED NOT NULL);
INSERT INTO t_u VALUES (1);
SELECT a - 2 FROM t_u;
-- ERROR 1690 (22003): BIGINT UNSIGNED value is out of range in '(`t_u`.`a` - 2)'
```

机制：无符号表达式结果仍按无符号解释，1-2 不是 -1 而是回绕成天文数字，MySQL 直接报错。规避：`CAST(a AS SIGNED) - 2`，或业务上保证不减成负数。

**边界/代价**：主键用 `BIGINT UNSIGNED` 还是 `BIGINT`？范围翻倍（9.2×10^18 → 1.8×10^19）对自增主键几乎无意义（有符号也够用到宇宙尽头），但 UNSIGNED 能表达「非负」语义、且与 Java `long` 交互时超过 2^63-1 的值会溢出——**跨语言系统里主键更推荐有符号 BIGINT**，把非负约束交给 CHECK 或业务。

### 2.4 选型与实践

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 状态/类型枚举（<128 种） | TINYINT UNSIGNED + CHECK 或字典表 | 1 字节；比 ENUM 更易演进（7.2） |
| 普通业务表主键 | BIGINT（自增或分布式 ID） | INT 上限 42.9 亿，大表/分库合并会撞；8 字节换长期安全 |
| 小表/字典表主键 | INT UNSIGNED 足够 | 行宽敏感时省 4 字节/行，且每个二级索引都省 |
| 金额（分为单位） | BIGINT | 见 6.3 |
| 布尔 | TINYINT(1) / BOOLEAN | 驱动兼容；别存多态状态 |
| 计数/数量 | INT UNSIGNED | 非负语义 + 42 亿上限 |

> **追问：为什么主键推荐 BIGINT 而不是 INT？**
> 期望答案：INT 有符号上限约 21 亿，自增主键在高频写入、历史归档复用、分库分表合并场景会耗尽；BIGINT 多 4 字节，但主键宽度会复制到每个二级索引（9.1），所以要权衡——小表 INT 足够，核心大表直接 BIGINT，避免日后 `ALTER TABLE` 改类型（只能 COPY，见 7.2）。

---

## 3. CHAR vs VARCHAR：定长与变长的存储账本

### 3.1 存储机制：定长填充 vs 长度前缀

**结论**：CHAR 定长右补空格存储、取出时去掉尾随空格；VARCHAR 按实际长度存「长度前缀 + 数据」，尾随空格原样保留。两者的差异不止存储，还影响比较语义和临时表内存。

**机制**（SQL 层与 InnoDB 记录层要分开看）：

- **SQL 层**：`VARCHAR(M)` 的长度前缀是 1 或 2 字节，取决于**列的最大字节长度**是否超过 255（`field.h#Field_varstring` 构造参数 `length_bytes_arg`；`field.cc#Field_varstring::store` 写入）。CHAR(M) 按 M×w 字节定长（w 为字符集单字符最大字节数）。
- **InnoDB 记录层**（COMPACT/DYNAMIC）：变长列的长度编码更精细，`rem0rec.cc` 的注释写得很清楚（已核实原文）：

> 「If the maximum length of the field is up to 255 bytes, the actual length is always stored in one byte. If the maximum length is more than 255 bytes, the actual length is stored in one byte for 0..127. The length will be encoded in two bytes when it is 128 or more, or when the field is stored externally.」

即：最大字节长度 ≤255 → 恒 1 字节；>255 → 实际长度 ≤127 仍 1 字节，≥128 或列被外部存储（溢出页）时 2 字节。记录尺寸的计算入口是 `rem0rec.cc#rec_get_converted_size_comp`。

- CHAR 在 InnoDB 里也不是绝对定长：**≥768 字节的定长字段按变长编码**，可溢出页存储。`CHAR(255)` 配 utf8mb4 最大 1020 字节，就落进这个规则（官方手册明确举例）。

latin1 下 CHAR(4)/VARCHAR(4) 的存储对比（官方手册原表）：

| 存入值 | CHAR(4) 实际存 | 占用 | VARCHAR(4) 实际存 | 占用 |
| --- | --- | --- | --- | --- |
| `''` | `'    '` | 4B | `''` | 1B |
| `'ab'` | `'ab  '` | 4B | `'ab'` | 3B |
| `'abcd'` | `'abcd'` | 4B | `'abcd'` | 5B |
| `'abcdefgh'` | `'abcd'`（截断） | 4B | `'abcd'`（截断） | 5B |

（超长截断仅在非严格模式；严格模式下直接报错。CHAR 对「超出列长的尾随空格」静默截断，VARCHAR 对超出部分截断并告警。）

### 3.2 varchar(255) 边界的真相：按字节，不是按字符

**结论**：「255 是 1 字节/2 字节长度前缀的分水岭」这句话**只在单字节字符集下成立**。真正的判据是「列的最大字节长度 ≤255」，而 utf8mb4 下一个字符最多 4 字节。

| 声明 | 最大字节长度 | SQL 层长度前缀 |
| --- | --- | --- |
| `VARCHAR(255)` latin1 | 255 | 1B |
| `VARCHAR(255)` utf8mb3 | 765 | 2B |
| `VARCHAR(255)` utf8mb4 | 1020 | 2B |
| `VARCHAR(63)` utf8mb4 | 252 | 1B |
| `VARCHAR(64)` utf8mb4 | 256 | 2B |

所以「utf8mb4 下 varchar(63) 才是 1 字节前缀的极限」。再叠加 InnoDB 记录层规则：即使声明 varchar(255) utf8mb4（最大 1020B），**实际存的内容 ≤127 字节时记录里仍只用 1 字节长度**——SQL 层前缀按声明算，记录层编码按实际算，两层口径不同，这是深挖题的加分点。

**为什么历史上都写 varchar(255)**：两个原因叠加——① utf8mb3 时代 varchar(255) 最大 765 字节，恰好不超过旧版 InnoDB 的 767 字节索引前缀上限（8.3），可以整列建索引；② latin1 下 255 字节恰好是 1 字节长度前缀的极限。到了 utf8mb4 + DYNAMIC 行格式时代，索引上限已是 3072 字节（255×4=1020 仍够），但「255」作为习惯留了下来。**它不是魔法数字，按业务实际上限定声明才是正解**（3.4）。

### 3.3 尾随空格：存储、取出与比较三件事

**结论**：CHAR 取出时去掉尾随空格，VARCHAR 保留；但**比较时是否忽略尾随空格由 collation 的 pad 属性决定**，与类型无关。

**机制**：

- CHAR 存储右补空格到声明长度；取出时去掉尾随空格，除非开启 `PAD_CHAR_TO_FULL_LENGTH` SQL 模式（该模式 8.0.13 起弃用）。
- VARCHAR 不填充，尾随空格原样存取（标准 SQL 行为）。
- 比较：`PAD SPACE` collation（如 utf8mb4_general_ci、utf8mb4_unicode_ci、utf8mb4_bin）认为 `'a' = 'a '`；`NO PAD` collation（8.0 的 0900 系列，如 utf8mb4_0900_ai_ci、utf8mb4_0900_bin）认为 `'a' <> 'a '`。

```sql
CREATE TABLE t_pad (
  a VARCHAR(10) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci,
  b VARCHAR(10) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci,
  UNIQUE KEY uk_a (a), UNIQUE KEY uk_b (b)
);
INSERT INTO t_pad VALUES ('x', 'x');
INSERT INTO t_pad VALUES ('x ', 'x ');
-- uk_a: ERROR 1062 Duplicate entry 'x '（PAD SPACE 认为相等）
-- uk_b: 成功（NO PAD 认为不等）
```

**边界/代价**：唯一键 + PAD SPACE 的组合会让「只差尾随空格」的值撞唯一约束；NO PAD 下它们又是两行。做数据清洗、跨 collation 迁移时这是隐蔽的语义变化。

### 3.4 声明长度不是免费的：内存临时表按最大长度分配

**结论**：VARCHAR 的声明长度影响的不只是磁盘——**内存临时表、排序缓冲按声明的最大长度分配空间**，过度声明（如人人 varchar(4000)）会在 GROUP BY/UNION/子查询物化时放大内存数倍。

**机制**（官方手册 Internal Temporary Tables 原文核实）：

- `MEMORY` 引擎的内存临时表用定长行格式：「VARCHAR and VARBINARY column values are padded to the maximum column length, in effect storing them as CHAR and BINARY columns.」varchar(4000) utf8mb4 的一列，哪怕只存 2 个字符，也按 16000 字节占位。
- 8.0 默认内存临时表引擎是 **TempTable**，它对 VARCHAR/VARBINARY 提供高效（变长）存储，8.0.13 起支持 BLOB 类。但声明长度仍影响优化器的行宽估算与溢出决策：`temptable_max_ram` 默认 1GiB（全局），8.0.28 起 `tmp_table_size`（默认 16MiB）限制单张内存临时表，超限转 InnoDB 磁盘临时表（mmap 过渡路径 `temptable_use_mmap` 8.0.16 引入、8.0.26 弃用，`temptable_max_mmap` 8.0.23 引入）。
- filesort 的排序元组（addon fields）空间也按列最大长度估算，宽声明放大 sort buffer 占用（排序细节见 [查询优化与 EXPLAIN](query-optimization-and-explain.md)）。

**边界/代价**：TempTable 缓解了「按最大长度填充」的问题，但**没有消除过度声明的代价**——行宽估算、磁盘临时表行格式、网络协议缓冲仍受声明影响。另外 VARCHAR 最大声明受 65535 字节行上限约束（所有列共享），utf8mb4 下理论极限约 varchar(16383)。

### 3.5 选型

| 场景 | 选择 | 理由 |
| --- | --- | --- |
| 定长短码：MD5 十六进制(32)、国家码(2)、手机号(11~20) | CHAR(N) | 长度恒定，无长度前缀，比较快 |
| 长度变化大：姓名、地址、URL | VARCHAR(N)，N 按业务上限 | 变长省空间 |
| 大文本（>几 KB） | TEXT 家族或拆表 | 见第 4 章 |
| 需要整列索引的字符串 | 控制 N×w ≤ 索引上限 | utf8mb4 DYNAMIC 下 N≤768（3072/4） |

> **追问：CHAR 一定比 VARCHAR 快吗？**
> 期望答案：不一定。定长省了长度前缀、行内偏移固定，更新不产生行迁移；但 InnoDB 的 COMPACT/DYNAMIC 对 CHAR 也按变长字符集优化存储，且 ≥768 字节的 CHAR 按变长处理。真正的决策点是「长度是否恒定」与「尾随空格语义是否可接受」，而不是笼统的快慢。

---

## 4. TEXT/BLOB vs VARCHAR：溢出页与三条限制

### 4.1 家族速查

**结论**：TEXT/BLOB 是「长度前缀更大、限制更多」的变长字符串/二进制家族，与 VARCHAR 的本质区别在**溢出页存储**和**三条使用限制**。

| 类型 | 最大长度 | 长度前缀 |
| --- | --- | --- |
| TINYTEXT / TINYBLOB | 2^8-1 (255B) | L+1 |
| TEXT / BLOB | 2^16-1 (64KB) | L+2 |
| MEDIUMTEXT / MEDIUMBLOB | 2^24-1 (16MB) | L+3 |
| LONGTEXT / LONGBLOB | 2^32-1 (4GB) | L+4 |

TEXT 与 BLOB 的唯一区别是 TEXT 有字符集/collation、BLOB 按二进制比较。

### 4.2 溢出页：长值怎么离开 B+ 树页

**结论**：InnoDB 的行必须放进 16KB 页（实际要求一页至少放两行），放不下的长列被挪到**溢出页（overflow page）**，行内只留指针——这是大字段拖慢查询的物理根源。

**机制**（官方手册 InnoDB Row Formats 原文核实，记录布局详见 [InnoDB 存储结构](innodb-storage-structure.md)）：

| 行格式 | 长列处理 | 行内残留 |
| --- | --- | --- |
| DYNAMIC（8.0 默认） | 长值**整体** off-page | 20 字节指针 |
| COMPACT / REDUNDANT | 前 768 字节 inline，其余 off-page | 768B + 20B 指针 |
| 所有格式 | ≤40 字节的 TEXT/BLOB 值 inline | 全值 |

- 哪些列 off-page 由页大小与整行长度决定：行太长时**从最长的列开始**挪出，直到行能放进页。
- 长 VARCHAR/VARBINARY 与 TEXT/BLOB 同等待遇——DYNAMIC 下 varchar 存 10KB 值一样整体 off-page。所以「VARCHAR 改 TEXT 就不会溢出」是误解。
- COMPACT 的 768 字节前缀 inline 是双刃剑：短 BLOB 省一次溢出页 IO，但大量中等长度列会把 B+ 树页塞满数据、挤掉键值，降低索引效率——这正是 DYNAMIC 成为默认的原因。

**边界/代价**：`SELECT *` 带出大字段 → 每行可能多读若干溢出页（随机 IO）；buffer pool 被大字段页污染；二级索引覆盖扫描也被迫回表读溢出页。

### 4.3 三条使用限制

**结论**：TEXT/BLOB ① 不能有字面量默认值（8.0.13 起可表达式默认）；② 建索引必须指定前缀长度；③ MEMORY 内存临时表不支持（8.0.13 起 TempTable 支持）。

**机制**：

1. **默认值**：8.0.13 之前 BLOB/TEXT/GEOMETRY/JSON 完全不能设默认值；8.0.13 起允许**表达式默认**，且字面量也必须写成表达式形式（官方手册原例）：

```sql
CREATE TABLE t_def (b BLOB DEFAULT ('abc'));   -- 8.0.13+ 合法
CREATE TABLE t_bad (b BLOB DEFAULT 'abc');     -- 任何版本都报错
```

2. **索引**：BLOB/TEXT 列建索引**必须**给前缀长度（`KEY idx_content (content(255))`），前缀上限 767/3072 字节按行格式（8.3）；前缀长度对非二进制串按**字符**计。前缀索引无法覆盖查询、无法用于 ORDER BY 消除排序（详见 [索引与 B+ 树](index-and-bplus-tree.md)）。
3. **临时表**：查询含 TEXT/BLOB 列时，MEMORY 引擎的内存临时表直接降级磁盘临时表；8.0 默认 TempTable 自 8.0.13 支持 BLOB，这条限制在默认配置下已大幅缓解，但 `internal_tmp_mem_storage_engine=MEMORY` 的实例仍受影响。

另外：65535 字节行上限中，TEXT/BLOB 只计 9~12 字节（指针+长度），所以「行放不下」的报错通常来自 VARCHAR 而不是 TEXT。

### 4.4 大字段垂直拆分

**结论**：把大 TEXT/BLOB 拆到副表，让主表行变窄，是比「换类型」更有效的治理手段。

```sql
-- 主表：高频访问的窄行
CREATE TABLE article (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  title      VARCHAR(200)    NOT NULL,
  author_id  BIGINT UNSIGNED NOT NULL,
  status     TINYINT UNSIGNED NOT NULL DEFAULT 0,
  created_at DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  PRIMARY KEY (id),
  KEY idx_author (author_id, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 副表：低频访问的大字段，与主表同主键
CREATE TABLE article_content (
  article_id BIGINT UNSIGNED NOT NULL,
  content    MEDIUMTEXT      NOT NULL,
  PRIMARY KEY (article_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**机制**：16KB 页下，200 字节窄行一页约放 70+ 行，2KB 宽行一页只放 7 行左右（量级估算，含页开销）。列表页扫主表时，同样读 100 个页能覆盖的行数差一个数量级；buffer pool 命中率、范围扫描 IO 同步受益。

**边界/代价**：拆表后「读全文」多一次按主键的点查（成本很低）；写入要维护两表（同事务）；`SELECT *` 的 ORM 习惯要改。若大字段访问频率与主表相当，拆分收益有限。

### 4.5 VARCHAR vs TEXT 选型

| 维度 | VARCHAR | TEXT/BLOB |
| --- | --- | --- |
| 默认值 | 字面量/表达式均可 | 仅表达式（8.0.13+） |
| 索引 | 可整列（受 3072B 限制） | 必须前缀 |
| 行内存储 | 短值 inline，长值同样 off-page | ≤40B inline，其余按行格式 |
| 内存临时表 | MEMORY 按最大长度填充 | MEMORY 不支持；TempTable 8.0.13+ 支持 |
| 行上限贡献 | 全额计入 65535 | 仅 9~12B |
| 适用 | 有界字符串（姓名/URL/摘要） | 无界大文档、二进制 |

> **追问：VARCHAR 和 TEXT 怎么选？为什么有人主张「全用 VARCHAR」？**
> 期望答案：有明确上限的字符串用 VARCHAR（默认值、整列索引、行宽可控）；真正无界的大文档用 TEXT 并考虑垂直拆分。「全 VARCHAR」的动机是避开 TEXT 的三条限制，但 varchar 声明过大同样有临时表/行宽代价，且超长值一样走溢出页——类型不是关键，**行宽和访问模式**才是。

---

## 5. DATETIME vs TIMESTAMP：存储、范围与时区

### 5.1 存储：5.6.4 之后都是「基础字节 + 小数秒」

**结论**：「DATETIME 8 字节、TIMESTAMP 4 字节」是 5.6.4 之前的老口径；5.6.4 起两者都支持小数秒（fsp 0~6），存储为「基础字节 + 0~3 字节小数部分」。

| 类型 | 5.6.4 前 | 5.6.4 起 | fsp=3 | fsp=6 |
| --- | --- | --- | --- | --- |
| DATETIME | 8B | 5B + fsp | 7B | 8B |
| TIMESTAMP | 4B | 4B + fsp | 6B | 7B |

小数秒存储表（官方手册核实）：fsp 0 → 0B；1~2 → 1B；3~4 → 2B；5~6 → 3B。所以 `DATETIME(3)` 比 `TIMESTAMP(3)` 只多 1 字节，「TIMESTAMP 省空间」的优势在小数秒时代已经很小。

### 5.2 范围与 2038 问题

| 类型 | 范围 |
| --- | --- |
| DATETIME | `'1000-01-01 00:00:00'` ~ `'9999-12-31 23:59:59'`（fsp=6 时上界 `.499999`） |
| TIMESTAMP | `'1970-01-01 00:00:01'` UTC ~ `'2038-01-19 03:14:07'` UTC（fsp=6 时上界 `.499999`） |

**机制**：TIMESTAMP 底层是 32 位有符号 Unix 秒（加小数秒扩展），上界 2^31-1 秒即 2038-01-19 03:14:07 UTC——这就是 **2038 问题**：2038 年之后的时间无法用 TIMESTAMP 表示。DATETIME 是「打包的日历字面量」（年月日时分秒各自编码），不依赖 epoch，无此问题。

**边界/代价**：新系统若用 TIMESTAMP 存「未来时间」（合同到期、有效期、预约），2038 前必须迁移；历史系统里 `TIMESTAMP` 列存 1970 年前或 2038 年后的值会直接报错或归零（取决于 SQL 模式）。

### 5.3 时区：TIMESTAMP 存 UTC，DATETIME 存字面量

**结论**：TIMESTAMP 写入时按会话 `time_zone` 转成 UTC 存储、读取时再转回会话时区；DATETIME 存什么是什么，不做任何转换。**同一行数据，换个会话时区查 TIMESTAMP 会得到不同的显示值**。

```sql
CREATE TABLE t_time (ts TIMESTAMP NULL, dt DATETIME NULL);
SET time_zone = '+08:00';
INSERT INTO t_time VALUES ('2026-11-30 12:00:00', '2026-11-30 12:00:00');
SET time_zone = '+00:00';
SELECT ts, dt FROM t_time;
-- ts = '2026-11-30 04:00:00'（UTC 显示）, dt = '2026-11-30 12:00:00'（原样）
```

**机制**：TIMESTAMP 的语义是「时间线上的一个瞬间（instant）」，时区只是显示投影；DATETIME 的语义是「墙上时钟读数（wall clock）」，不绑定瞬间。由此推出两类典型坑：

- **主从/跨机房时区不一致**：TIMESTAMP 物理值（UTC）复制后语义不变，但应用按本地时区解读 DATETIME 会错 8 小时。
- **夏令时**：DATETIME 存「2026-03-08 02:30:00」在美国时区可能是不存在的时刻；TIMESTAMP 转换时会规范化。

**边界/代价**：TIMESTAMP 的自动转换依赖会话变量，连接池里混用不同 `time_zone` 的连接会让同一列读出不同值；`explicit_defaults_for_timestamp` 关闭时（5.7 默认）第一个 TIMESTAMP 列还有「默认 CURRENT_TIMESTAMP、NOT NULL 隐式」等特殊行为，8.0 默认开启该变量、行为回归标准。8.0.19 起 INSERT 时允许带时区偏移的字面量（如 `'2026-11-30 12:00:00+08:00'`）。

### 5.4 选型

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 事件发生时刻（created_at、支付时间） | DATETIME(3) + 全链路 UTC 约定，或 TIMESTAMP(3) | 前者无 2038/时区歧义（靠约定），后者数据库自动归一 |
| 墙上时钟语义（每天 9 点开门、生日、日程） | DATETIME / DATE | 「9 点」不随观察时区变化 |
| 跨时区业务、未来时间 | DATETIME(3) | 避开 2038 与转换歧义 |
| 需要 ON UPDATE 自动刷新 | TIMESTAMP 或 DATETIME 均支持 `DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | 两者都可，别只记得 TIMESTAMP |

> **追问：datetime 和 timestamp 到底怎么选？**
> 期望答案：先答语义——timestamp 是「瞬间」，存 UTC 按会话时区转换，范围 1970~2038；datetime 是「字面量」，不转换，范围 1000~9999。再答工程——很多团队统一 DATETIME(3) + 应用层 UTC，把时区转换收口到展示层，同时规避 2038 和连接时区混乱；若依赖数据库自动归一化且时间都在 1970~2038 内，TIMESTAMP 也完全合理。存储差异（5B vs 4B 基础）在小数秒时代已不是决定因素。

---

## 6. DECIMAL vs FLOAT/DOUBLE：精确与近似

### 6.1 精确值 vs 近似值

**结论**：DECIMAL 是精确十进制（二进制打包存储），FLOAT/DOUBLE 是 IEEE 754 二进制浮点（近似）。**金额、计量等「差一分都不行」的场景必须 DECIMAL 或 BIGINT 分**；浮点只用于科学计算与可容忍误差的统计。

**机制**：二进制无法精确表示 0.1（如同十进制无法精确表示 1/3），FLOAT 约 7 位有效数字、DOUBLE 约 15~16 位，运算累积舍入误差。

```sql
CREATE TABLE t_f (f DOUBLE NOT NULL);
INSERT INTO t_f VALUES (0.1), (0.2);
SELECT SUM(f) = 0.3 FROM t_f;          -- 0（不相等！）
SELECT SUM(f) FROM t_f;                -- 0.30000000000000004
```

**一个容易答错的细节**：MySQL 里 `SELECT 0.1 + 0.2 = 0.3` 返回 **1**——因为带小数点的**字面量默认是 DECIMAL（精确）**，只有进入 FLOAT/DOUBLE 列或显式 CAST 后才产生浮点误差。面试时说「0.1+0.2 在 MySQL 里不等于 0.3」而不加限定，会被追问翻车。

**边界/代价**：浮点等值比较（`WHERE price = 0.3`）几乎必然漏行；浮点列上的 SUM/AVG 误差随数据量累积；浮点无序插入还会让「相同业务值」产生多个二进制表示。

### 6.2 DECIMAL 的存储：9 个数字打包 4 字节

**结论**：DECIMAL(M,D) 用二进制格式存储，**整数部分与小数部分分别打包：每 9 位十进制数字 4 字节，剩余位数按表折算**（源码 `strings/decimal.cc#decimal_bin_size`，已核实函数存在）。

| 剩余位数 | 字节 |
| --- | --- |
| 0 | 0 |
| 1~2 | 1 |
| 3~4 | 2 |
| 5~6 | 3 |
| 7~8 | 4 |

M ≤ 65（总位数），D ≤ 30（小数位）。算几个例子：

| 声明 | 整数部分 | 小数部分 | 合计 |
| --- | --- | --- | --- |
| DECIMAL(10,2) | 8 位 → 4B | 2 位 → 1B | 5B |
| DECIMAL(18,2) | 16 位 = 9+7 → 4+4 = 8B | 2 位 → 1B | 9B |
| DECIMAL(65,30) | 35 位 = 3×9+8 → 12+4 = 16B | 30 位 = 3×9+3 → 12+2 = 14B | 30B |

写入路径在 `field.cc#Field_new_decimal::store`（先转 `my_decimal` 再按上表打包）。DECIMAL 的运算是十进制精确运算，舍入规则确定（round half away from zero），聚合不丢精度。

### 6.3 金额选型

| 方案 | 写法 | 优点 | 代价 |
| --- | --- | --- | --- |
| DECIMAL | `amount DECIMAL(18,2) NOT NULL` | 精确、SQL 可直接运算/聚合、语义直观 | 变长存储、运算比整数慢（量级差异，常规业务无感） |
| BIGINT 分 | `amount_fen BIGINT NOT NULL` | 整数运算最快、跨语言无精度歧义 | 展示/换算要除以 100；多币种小数位不同（日元 0 位、第纳尔 3 位）要额外处理 |
| FLOAT/DOUBLE | ❌ | — | 舍入误差、等值比较失效，金额场景禁用 |

**边界/代价**：FLOAT/DOUBLE/DECIMAL 的 UNSIGNED 自 8.0.17 弃用（8.4 仍弃用未移除），非负约束改用 `CHECK (amount >= 0)`（CHECK 自 8.0.16 起真正强制执行）。跨系统传输金额推荐「最小单位整数 + 币种」或字符串 decimal，避免 JSON 数字被前端 JS 按 double 解析丢精度。

> **追问：金额用什么类型？为什么不能用 float？**
> 期望答案：DECIMAL(M,D) 或 BIGINT 存分。float/double 是二进制近似值，0.1 这类十进制小数无法精确表示，累加产生误差、等值比较失效；DECIMAL 按十进制打包（9 位 4 字节）精确存储与运算。能补一句「MySQL 字面量小数本身是 DECIMAL，误差发生在 FLOAT/DOUBLE 列」更佳。

---

## 7. ENUM/SET 与 JSON：枚举、集合与半结构化

### 7.1 ENUM/SET 的存储

**结论**：ENUM 存「序号」不存字符串（1~2 字节），SET 存位图（(N+7)/8 字节，最多 64 成员）；它们用「值域写死在 schema 里」换极小存储。

| 类型 | 存储 | 上限 |
| --- | --- | --- |
| ENUM | ≤255 个值 → 1B；256~65535 → 2B | 65535 个枚举值 |
| SET | (N+7)/8 向上取整到 1/2/3/4/8B | 64 个成员 |

```sql
CREATE TABLE t_enum (
  status ENUM('draft','paid','shipped','done') NOT NULL DEFAULT 'draft',
  flags  SET('vip','beta','internal') NOT NULL DEFAULT ''
);
INSERT INTO t_enum VALUES ('paid', 'vip,internal');
-- status 内部存 2（序号），flags 内部存 0b101
```

**机制**：ENUM 列在 `field.cc#Field_enum::store` 中把字符串映射为下标存储；排序/比较默认按**下标**而非字符串字典序（`ORDER BY status` 按定义顺序）。SET 的 `FIND_IN_SET`、位运算查询都基于这个位图。

### 7.2 修改成本与陷阱

**结论**：ENUM/SET **在列表末尾追加成员且存储字节数不变**时可以 INSTANT/INPLACE（仅改元数据）；在中间插入（引发重新编号）或字节数变化（如 SET 从 8 个成员加到 9 个，1B→2B）必须 COPY 重建表。**改列数据类型本身只能 ALGORITHM=COPY**（官方 Online DDL Operations 表核实，详见 [DDL 与在线表结构变更](ddl-and-online-schema-change.md)）。

```sql
ALTER TABLE t_enum MODIFY COLUMN status
  ENUM('draft','paid','shipped','done','refunded'), ALGORITHM=INSTANT;  -- 末尾追加，秒级
```

**边界/代价**（ENUM 的坑）：

- 枚举值长得像数字时（`ENUM('1','2','3')`），`INSERT ... VALUES (1)` 存的是**下标 1 对应的值**还是字符串 '1' 极易混淆；
- 值域演进频繁的业务（订单状态随业务扩张）用 ENUM 等于把 DDL 变成日常操作；
- 跨数据库迁移时 ENUM 不被多数系统支持。

**实践**：稳定小值域（性别、是否类）可用 ENUM；演进型状态推荐 `TINYINT UNSIGNED + CHECK/字典表`，把值域管理放到数据或配置层。SET 的多值语义大多应拆关联表（1.3）。

### 7.3 JSON 类型：二进制存储与规范化

**结论**：8.0 的 JSON 列把文档解析成**二进制格式**存储，按键/下标直接定位子元素，无需每次重新解析文本；代价是二进制元数据开销与「不能直接建索引」。

**机制**（官方手册 JSON 章节核实）：

- 二进制格式支持「不读前后元素、直接按 key 或数组下标跳转」，`JSON_EXTRACT`/`->>` 因此比 TEXT 上跑字符串函数快得多；写入路径 `field.cc#Field_json::store`。
- 存储量约等于 LONGBLOB/LONGTEXT 的文本量加二进制元数据开销；单文档大小受 `max_allowed_packet` 限制。
- **规范化**：去多余空白、对象键排序（顺序不保证跨版本稳定）、重复键「后者胜出」（8.0.3 起；之前是前者胜出）——存进去的 JSON 取出来可能「长得不一样」。
- 8.0.13 起可设表达式默认值：`attrs JSON NOT NULL DEFAULT (JSON_OBJECT())`。

### 7.4 部分更新（partial update）

**结论**：满足条件时，`JSON_SET/JSON_REPLACE/JSON_REMOVE` 可以**原地部分更新** JSON 列，不必整文档重写；diff 的序列化见 `sql/json_diff.cc#Json_diff::write_binary`（已核实）。

**机制**——官方手册列出的条件（全部核实）：

1. 列声明为 JSON，且 UPDATE 用三个函数之一（直接赋值整串不行）；
2. 输入列与目标列是**同一列**（`SET j1 = JSON_SET(j2, ...)` 不行），可嵌套调用；
3. 所有变更都是**替换已有元素**，不新增元素；
4. 新值不大于旧值；若之前的部分更新腾出过空间（`JSON_STORAGE_FREE()` 可查），可容纳更大的新值。

```sql
UPDATE products SET attrs = JSON_SET(attrs, '$.stock', 99) WHERE id = 1;
SELECT JSON_STORAGE_SIZE(attrs), JSON_STORAGE_FREE(attrs) FROM products WHERE id = 1;
```

配合 `binlog_row_value_options=PARTIAL_JSON`，binlog 也只记 diff，显著降低大 JSON 高频小改的复制流量。注意区分：**存储层部分更新**与 **binlog 部分记录**是两个独立优化，条件不完全相同。

**边界/代价**：新增键、数组追加、整串赋值都退化为全文档重写（大 JSON 每次更新写几 MB undo/redo）；这是「JSON 列当宽表用」的隐性成本。

### 7.5 给 JSON 建索引：生成列与函数索引

**结论**：JSON 列不能直接建索引，标准解法是**生成列抽取标量 + 索引**；8.0.13 起可用函数索引一步到位，8.0.17 起 InnoDB 支持数组多值索引（索引细节见 [索引与 B+ 树](index-and-bplus-tree.md)）。

```sql
CREATE TABLE products (
  id    BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  attrs JSON NOT NULL,
  -- 虚拟生成列：不占行存储，读时计算
  channel VARCHAR(32) GENERATED ALWAYS AS (attrs->>'$.channel') VIRTUAL,
  PRIMARY KEY (id),
  KEY idx_channel (channel)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 函数索引（8.0.13+）：等价于隐式创建了一个隐藏的虚拟生成列
CREATE INDEX idx_price ON products ((CAST(attrs->>'$.price' AS DECIMAL(10,2))));

-- 多值索引（8.0.17+）：一个 JSON 数组的每个元素各是一条索引记录
CREATE INDEX idx_tags ON products ((CAST(attrs->'$.tags' AS CHAR(32) ARRAY)));
SELECT * FROM products WHERE 'flash-sale' MEMBER OF (attrs->'$.tags');
```

优化器能识别「查询表达式与生成列定义匹配」，即使 SQL 里写的是 `attrs->>'$.channel'` 也会走 idx_channel。

### 7.6 选型：JSON vs TEXT vs EAV vs 宽表

| 方案 | 约束 | 索引 | 更新成本 | 适用 |
| --- | --- | --- | --- | --- |
| 宽表（范式化列） | 类型/NOT NULL/CHECK 全有 | 任意 | 低 | 属性稳定、需要查询/聚合 |
| JSON | 文档合法性校验 | 生成列/函数/多值索引 | 满足条件可部分更新 | 属性稀疏多变、按 key 点查 |
| TEXT 存 JSON 串 | 无校验 | 只能前缀 | 全文档重写 | 只整体读写、不查内部（日志快照） |
| EAV | 无 | 极差 | 行级 | 极端动态属性（慎用，1.3） |

> **追问：JSON 列能建索引吗？部分更新什么时候失效？**
> 期望答案：不能直接建；用生成列抽取标量建索引（或 8.0.13 函数索引、8.0.17 多值索引）。部分更新要求 JSON_SET/REPLACE/REMOVE、同列、只替换不新增、新值不大于旧值（或有 freed 空间）；新增键或整串赋值就退化为全文档重写。

---

## 8. 字符集与排序规则：utf8mb4、collation 与索引长度

### 8.1 utf8（utf8mb3）vs utf8mb4

**结论**：MySQL 的 `utf8` 是 **utf8mb3 的弃用别名**，最多 3 字节/字符、只覆盖 BMP，**存不了 emoji 等增补字符**；utf8mb4 最多 4 字节、是 utf8mb3 的超集。8.0 起服务器默认字符集就是 utf8mb4，默认 collation 为 utf8mb4_0900_ai_ci。5.7 的服务器默认字符集是 latin1（默认 collation latin1_swedish_ci）；utf8mb4_general_ci 只是 5.7 下 utf8mb4 字符集的默认 collation，并非服务器默认。新应用一律 utf8mb4。

```sql
CREATE TABLE t_emoji3 (s VARCHAR(10)) DEFAULT CHARSET=utf8mb3;
INSERT INTO t_emoji3 VALUES ('😀');
-- ERROR 1366 (HY000): Incorrect string value: '\xF0\x9F\x98\x80' for column 's'
CREATE TABLE t_emoji4 (s VARCHAR(10)) DEFAULT CHARSET=utf8mb4;
INSERT INTO t_emoji4 VALUES ('😀');   -- OK，4 字节
```

**机制与版本口径**（官方手册核实）：

- BMP 字符在 utf8mb3/utf8mb4 下编码与字节数完全相同；增补字符 utf8mb4 用 4 字节、utf8mb3 根本存不下。所以 utf8mb3 → utf8mb4 转换**不会**让已有 BMP 数据膨胀。
- utf8mb3 已弃用，但官方承诺在 8.0.x 及后续 LTS 系列生命周期内继续支持，未来大版本移除；8.0.30 起 SHOW CREATE TABLE / INFORMATION_SCHEMA 显示 `utf8mb3` 名字（8.0.29 之前显示为 utf8）。
- 「utf8 将来会改成 utf8mb4 的别名」是社区长期预期，但 8.0/8.4 手册尚未给出时间表——**不要依赖别名语义，显式写 utf8mb4**。

### 8.2 collation：比较与排序的规则

**结论**：字符集决定「怎么编码」，collation 决定「怎么比较/排序」。名字结构 `字符集[_语言]_版本_敏感性`：`_ci` 大小写不敏感、`_cs` 敏感、`_ai` 口音不敏感、`_as` 敏感、`_bin` 按编码二进制比较。

| collation | 基准 | pad 属性 | 特点 |
| --- | --- | --- | --- |
| utf8mb4_0900_ai_ci（8.0 默认） | UCA 9.0.0 + CLDR v30 | NO PAD | 最新最准，`'a' <> 'a '`，ß=ss |
| utf8mb4_general_ci | 遗留简化算法 | PAD SPACE | 快但略不准：只做一对一比较，ß=s |
| utf8mb4_unicode_ci | UCA 4.0.0（部分支持） | PAD SPACE | 支持扩展/收缩：ß=ss；比 general_ci 慢 |
| utf8mb4_bin | 码点二进制 | PAD SPACE | 严格区分大小写/口音 |
| utf8mb4_0900_bin | 码点二进制 | NO PAD | 严格区分且尾随空格有意义 |

（以上全部对照官方手册 Unicode Collation Sets 章节核实，含 ß=s / ß=ss 原例。）

**边界/代价**：

- 8.0 的 0900 系列是 **NO PAD**：尾随空格参与比较（3.3 的唯一键例子）；从 5.7 的 general_ci（PAD SPACE）迁移到 8.0 默认 collation，`'a'` 与 `'a '` 从「相等」变「不等」，唯一约束与去重逻辑可能变化。
- 不同 collation 的列做 join/比较会触发隐式转换，**可能导致索引失效**（`WHERE utf8mb4_general_ci_col = utf8mb4_0900_ai_ci_col`），建表时统一 collation。
- 需要大小写敏感的业务（用户名、token）用 `_0900_as_cs` 或 `_bin`，别在应用层 `BINARY` 强转（同样废索引）。

### 8.3 索引长度限制：767 → 3072

**结论**：InnoDB 索引键前缀上限：**REDUNDANT/COMPACT 行格式 767 字节，DYNAMIC/COMPRESSED 行格式 3072 字节**（8.0 默认 DYNAMIC）。`innodb_large_prefix` 在 5.7.7 弃用并默认 ON，8.0 直接移除（WL#7703/WL#7704，已核实）。

| 列声明 | 最大字节 | COMPACT(767) | DYNAMIC(3072) |
| --- | --- | --- | --- |
| VARCHAR(255) utf8mb3 | 765 | ✅（历史原因） | ✅ |
| VARCHAR(255) utf8mb4 | 1020 | ❌ ERROR 1071/1709 | ✅ |
| VARCHAR(768) utf8mb4 | 3072 | ❌ | ✅（恰好） |
| 联合索引 3×VARCHAR(255) utf8mb4 | 3060 | ❌ | ✅ |

**机制**：限制按**字节**计；但 CREATE INDEX 里给非二进制串写前缀长度时按**字符**解释（`name(10)` 是 10 个字符，utf8mb4 下最多 40 字节）。超限行为：非唯一索引在严格模式报错、非严格模式截断并告警；唯一索引一律报错（截断会破坏唯一性语义）。

**边界/代价**：5.6 老库（large_prefix 默认 OFF）迁 utf8mb4 时整列索引 varchar(255) 会撞 767；解法是升行格式 DYNAMIC 或改前缀索引。8.0 里若仍见 767 报错，先查 `SHOW TABLE STATUS` 的 Row_format 是不是遗留 COMPACT。

### 8.4 连接字符集：乱码的完整链路

**结论**：一条 SQL 的字符集旅程是 `character_set_client → character_set_connection → 列字符集`，结果沿 `character_set_results` 返回；**任何一环声明错了，就会发生有损转换（乱码）**。

**机制**（官方手册 Connection Character Sets 核实）：

- 服务器按 `character_set_client` 理解客户端发来的字节，转成 `character_set_connection` 做解析/比较，再转成列字符集存储；返回时转成 `character_set_results`。
- `SET NAMES 'utf8mb4'` 等价于同时设置 client/connection/results 三个变量（connection 的 collation 取该字符集默认）。
- 经典乱码：客户端实际发 utf8mb4 字节，却声明 latin1 → 服务器把每个字节当 latin1 字符转成 utf8mb4 存储（「你好」变成「ä½ å¥½」式的膨胀串）；读时再反向转一次可能「负负得正」，但任何一环修正后数据就花了。
- 版本坑：8.0 客户端连 5.7 服务器时请求 utf8mb4_0900_ai_ci，5.7 不认识 → **回退 latin1**；需要连上后显式 `SET NAMES utf8mb4`。

**实践**：建库建表显式 `CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci`；JDBC URL 配 `characterEncoding=utf8`（Connector/J 8 映射 utf8mb4）并确认 `connectionCollation`；排查乱码先 `SHOW VARIABLES LIKE 'character_set%'` 对齐五元组（client/connection/results/server/database）。

> **追问：为什么必须 utf8mb4？utf8 不行吗？**
> 期望答案：MySQL 的 utf8 是 utf8mb3 别名，最多 3 字节，存不了 emoji 与增补汉字（4 字节），严格模式直接报 1366。utf8mb4 是超集，BMP 字符存储不变，8.0 默认即 utf8mb4。代价主要是索引长度按 4 字节/字符估算（255 字符=1020B，DYNAMIC 下仍小于 3072 上限）与内存临时表行宽估算变大。

---

## 9. 主键策略：自增、UUID、雪花与隐式主键（重点）

### 9.1 为什么推荐自增主键

**结论**：InnoDB 是索引组织表——**主键即数据的物理排列**。自增主键让插入永远落在 B+ 树最右页，顺序追加、极少分裂、页填充率高；同时主键短（BIGINT 8B），所有二级索引跟着小。这两点分别优化了**写入局部性**和**索引体积**。

**机制**：

- 聚簇索引选择顺序（官方手册核实）：显式 PRIMARY KEY → 第一个所有列 NOT NULL 的 UNIQUE 索引 → 隐藏 GEN_CLUST_INDEX（9.6）。
- 顺序插入：新记录总是追加到最右叶子页，页满才开新页（顺序写满时 InnoDB 留约 1/16 空间），IO 模式接近顺序写；随机主键则插入点散布全树，**页分裂**频繁——分裂后两个页各约半满，碎片化、随机 IO、buffer pool 命中率下降（分裂细节见 [索引与 B+ 树](index-and-bplus-tree.md)）。
- 二级索引的每条记录都携带主键值用于回表（官方手册：「each record in a secondary index contains the primary key columns」）。主键从 8B 涨到 36B/144B，**每个二级索引都按行数放大**。

```sql
-- 推荐：自增代理主键 + 业务唯一键
CREATE TABLE orders (
  id       BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  order_no VARCHAR(32)     NOT NULL,
  user_id  BIGINT UNSIGNED NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uk_order_no (order_no),
  KEY idx_user (user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**边界/代价**：自增不是银弹——分库冲突、业务泄露、锁与热点见 9.2；「顺序」也只保证单实例内趋势递增。

### 9.2 自增的机制与代价

**结论**：自增值分配由 `innodb_autoinc_lock_mode` 控制，8.0 默认 2（interleaved，无表级 AUTO-INC 锁）；自增值**不保证连续**，且 8.0 起计数器持久化。

**机制**（官方手册 AUTO_INCREMENT Handling 核实，锁的完整讨论见 [锁与死锁](locking-and-deadlock.md)）：

| 模式 | 名称 | 行为 | 复制安全性 |
| --- | --- | --- | --- |
| 0 | traditional | 所有 INSERT-like 语句持表级 AUTO-INC 锁到**语句结束** | SBR 安全，并发最差 |
| 1 | consecutive（5.7 默认） | 批量插入（INSERT...SELECT/LOAD DATA）持表级锁；简单插入用轻量 mutex 预分配 | SBR 安全 |
| 2 | interleaved（8.0 默认） | 完全不用表级锁，多语句并发分配 | **SBR 不安全**，需 ROW/MIXED |

8.0 默认改 2 的底气是默认复制格式从 STATEMENT 改为 ROW。写入路径 `ha_innodb.cc#ha_innobase::write_row` → `ha_innobase::get_auto_increment`（已核实）。

**计数器持久化**：5.7 计数器在内存，重启后首次插入执行等价 `SELECT MAX(ai_col) FROM t FOR UPDATE` 重新初始化——删掉最大行再重启会**复用旧 ID**；8.0 每次变更写 redo、checkpoint 落数据字典，重启不丢（`AUTO_INCREMENT=N` 也持久化）。注意官方口径：崩溃恢复场景下「不保证不复用已分配的值」。

**边界/代价清单**：

- **空洞**：事务回滚、INSERT IGNORE/ON DUPLICATE、模式 2 批量预分配（按 1,2,4,8… 翻倍预取）都会烧掉值。自增只保证唯一与趋势递增，**不保证连续**，别拿它当「序号」业务。
- **业务泄露**：连续订单号让竞对两天各下一单就能估算日单量；对外暴露的 ID 需要混淆（9.4/9.5 或独立 public_id）。
- **分库冲突**：各分片独立自增必然重复。缓解：`auto_increment_offset`/`auto_increment_increment` 错开步长（扩容麻烦），或直接换分布式 ID（9.5）。
- **最右页热点**：超高并发插入都抢最右叶子页的页锁；缓解靠分库分表摊薄，或业务上接受（多数场景远未到瓶颈）。

### 9.3 UUID 的问题

**结论**：随机 UUID（v4）做聚簇主键是「三宗罪」：**随机写入引发页分裂、字符串形态体积大、二级索引全面膨胀**。

**机制与账本**：

- 随机插入点 → 全树范围页分裂、页填充率约 50%、碎片与随机 IO（对比 9.1 的顺序追加）。
- 体积：UUID 字符串 36 字符，latin1/ascii 下 36B；utf8mb4 下 CHAR(36) **按最大 144B 估算（key_len/行宽口径），实际行内 36~144B**——COMPACT/DYNAMIC 行格式对多字节字符集的 CHAR(N) 按变长优化存储（N×1 ~ N×4 字节，官方 storage-requirements 口径），UUID 十六进制串全是 ASCII，实际约 36B，但索引 key_len 与优化器行宽估算按上限计；BIGINT 只要 8B。
- 二级索引放大账（量级估算）：1 亿行、3 个二级索引，主键部分从 8B 涨到 144B，仅主键冗余就多出约 (144-8)×3×10^8 ≈ 40.8GB——这还没算页分裂带来的半满浪费。
- 比较成本：字符串逐字节比较慢于 8 字节整数；buffer pool 里同样内存缓存的行数更少。

**MySQL UUID() 的额外细节**（官方手册核实）：`UUID()` 生成的是 **v1**（时间戳 + MAC/随机节点），不是 v4；但 v1 的时间低位排在字符串最前，**字符串序并不按时间有序**，直接当主键一样随机写。且 UUID() 对 SBR 不安全（非确定性），值含 MAC 有隐私问题、官方明确「不保证不可猜测」。

### 9.4 有序 UUID：UUID_TO_BIN 与 UUIDv7

**结论**：必须用 UUID 时，两个优化方向——**二进制化**（36 字符 → 16 字节）与**时间有序化**（把时间高位挪到前面，恢复顺序插入）。

**机制**：

- `UUID_TO_BIN(uuid, 1)`：swap_flag=1 交换 v1 的 time-low 与 time-high 段，让快速变化的部分靠右，索引效率显著改善（官方手册原话核实）；返回 **VARBINARY(16)**，存进 `BINARY(16)` 列。还原必须对称：`BIN_TO_UUID(id, 1)`。
- **UUIDv7**（RFC 9562）：前 48 位是 Unix 毫秒时间戳，天然时间有序，是分布式场景「UUID 形态 + 顺序写入」的当前最优解。MySQL 8.0/8.4 **没有内置 UUIDv7 生成函数**，需应用侧生成后以 BINARY(16) 存入。

```sql
CREATE TABLE t_uuid (
  id BINARY(16) NOT NULL,
  payload VARCHAR(100) NOT NULL,
  PRIMARY KEY (id)
) ENGINE=InnoDB;

INSERT INTO t_uuid VALUES (UUID_TO_BIN(UUID(), 1), 'x');   -- v1 时间交换，趋势有序
SELECT BIN_TO_UUID(id, 1) FROM t_uuid;                      -- 对称还原
-- UUIDv7：应用生成 16 字节直接写入，无需 swap
```

**边界/代价**：有序化只解决「写入局部性」，16B 仍是 8B 的两倍（二级索引体积账还在）；v1 依赖时钟与节点标识，时钟回拨/多节点 MAC 重复有理论碰撞风险；swap 只对 v1 格式有效，对 v4 无意义（官方手册明确）。

### 9.5 雪花与号段：分布式主键

**结论**：分库分表场景的主流是**趋势递增的 BIGINT 分布式 ID**：Snowflake（时间戳+机器位+序列号）或号段模式（批量从 DB/Leaf 取号），兼得「8 字节小主键 + 顺序写入 + 全局唯一」。

要点与取舍（完整推导见 [分布式 ID：Snowflake、号段与 UUID 的取舍](../distributed-systems/distributed-id-generation.md)，分片路由见 [分库分表与分布式](sharding-and-distributed.md)）：

| 方案 | 形态 | 优点 | 代价 |
| --- | --- | --- | --- |
| Snowflake | 64bit：41bit 毫秒 + 10bit 机器 + 12bit 序列 | 本地生成无中心、趋势递增 | 时钟回拨要处理；worker id 分配要治理 |
| 号段（Leaf-segment 等） | DB 批量发号，应用内缓存双 buffer | 对 DB 压力小、ID 紧凑 | 依赖发号服务可用性；重启丢一段（空洞） |
| 错开自增步长 | offset/increment | 改造最小 | 扩容要重排步长，运维脆弱 |
| 有序 UUID/UUIDv7 | BINARY(16) | 无需协调、可离线生成 | 16B 体积、二级索引放大 |

### 9.6 隐式主键 DB_ROW_ID：没有主键会发生什么

**结论**：不建主键时 InnoDB 依次退而求其次：第一个全 NOT NULL 的 UNIQUE 索引 → 隐藏聚簇索引 `GEN_CLUST_INDEX`（6 字节 DB_ROW_ID）。**隐藏主键不是免费午餐：全局计数器竞争 + 复制灾难**。

**机制**（官方手册 + 源码核实）：

- DB_ROW_ID 6 字节、单调递增，行按插入顺序物理排列；分配入口 `row0ins.cc#row_ins_alloc_row_id_step` → `dict_sys_get_new_row_id()`（已核实调用链），计数器挂在实例级 `dict_sys` 上——**所有无主键表共享一个计数器**，高并发插入互相竞争。
- 一个细节（官方 CREATE INDEX 手册核实）：含函数键部分的 UNIQUE NOT NULL 索引**不会**被提升为聚簇索引。

**复制风险**（8.0.13 release notes 原文核实）：ROW 格式复制按「行」回放，从库要用主键/唯一键定位目标行；无主键时「主库一次表扫描完成的批量 UPDATE/DELETE，在从库变成**每行一次全表扫描**」——大表上直接拖垮复制延迟。且 DB_ROW_ID 是各实例独立分配的，主从之间同一行的隐藏 row id 不同，不能跨实例当行标识。这正是 8.0.13 引入 `sql_require_primary_key`（开启后建无主键表直接报错 ER_TABLE_WITHOUT_PK）的动机；Group Replication 更是强制要求主键或非空唯一键。

**实践**：

```sql
SET GLOBAL sql_require_primary_key = ON;   -- 8.0.13+，建表必须有主键
```

规范层面：**每张表必须有显式主键**；没有天然唯一键就加自增/分布式代理键（官方手册原话：「If there is no logical unique and non-null column ... add an auto-increment column」）。

### 9.7 业务主键 vs 代理主键

**结论**：优先**代理主键（自增/分布式 ID）+ 业务唯一键**，而不是拿手机号、身份证号、订单号直接当聚簇主键。

**机制**：业务键当主键的三重代价——① 宽（VARCHAR 手机号 20 字符 → 每个二级索引都背 80B utf8mb4）；② 可变（用户换手机号 → 聚簇键变更 → **所有二级索引级联更新**，InnoDB 对聚簇键更新是 delete+insert 级别的代价）；③ 业务语义耦合（合并账号、修数据都动主键）。业务唯一性用 UNIQUE KEY 表达即可，两全。

### 9.8 选型总结

| 场景 | 主键方案 |
| --- | --- |
| 单库常规业务 | BIGINT 自增（有符号，跨语言安全） |
| 分库分表 | Snowflake/号段 BIGINT；或 UUIDv7 BINARY(16) |
| 对外暴露、防遍历 | 内部自增 + 独立 public_id（有序 UUID/混淆串），或直接用 UUIDv7 |
| 离线/多端生成、无协调 | UUIDv7 BINARY(16)（别用裸 v4 字符串） |
| 任何场景 | 显式主键；无天然键就加代理键；开 sql_require_primary_key |

> **追问：为什么推荐自增主键？UUID 做主键有什么问题？**
> 期望答案：InnoDB 主键即物理排列，自增顺序追加最右页、少分裂、页填充率高、IO 顺序；主键短让所有二级索引小。随机 UUID 插入点散布全树引发页分裂与半满页，36 字符（utf8mb4 CHAR(36) 按最大 144B 估算）体积大，二级索引按行数放大几十 GB；且 UUID() 是 v1、字符串序不按时间。补救：UUID_TO_BIN(UUID(),1) 二进制化+时间交换，或 UUIDv7/雪花/号段拿回趋势递增。分库场景自增会冲突，要换分布式 ID。

---

## 10. 字段规范与生成列

### 10.1 NOT NULL + 默认值

**结论**：字段尽量 `NOT NULL` 并给默认值。NULL 不是「空」，是「未知」，它带来三值逻辑、聚合偏差、唯一约束特例和额外的存储/优化器成本。

**机制**：

- **三值逻辑**：`NULL = NULL` 结果是 NULL（不是 TRUE），判空必须 `IS NULL` 或 NULL 安全等号 `<=>`；`NOT IN` 子查询里混进一个 NULL，整个条件对任何值都不为 TRUE，**结果集直接为空**——经典事故。
- **聚合偏差**：`COUNT(col)` 跳过 NULL，`COUNT(*)` 数行；`AVG(col)` 的分母不含 NULL 行。同一张表两种口径能差出几倍。
- **唯一约束特例**：UNIQUE 索引允许多个 NULL（NULL 互不相等），「唯一手机号」若可空就形同虚设。
- **存储**：表含可空列时，记录头部有 NULL 位图，每个可空列占 1 bit（尺寸计算见 `rem0rec.cc#rec_get_converted_size_comp`，布局见 [InnoDB 存储结构](innodb-storage-structure.md)）；NULL 值本身不占数据空间，但位图与判断逻辑一直在。
- **优化器**：可空列让索引统计、范围估算与 ref 访问更复杂（key_len 含 null 标志字节、ref_or_null 等额外路径），一些 join 优化受 NULL 语义限制。

```sql
CREATE TABLE t_null (id INT PRIMARY KEY, a INT NULL, b INT NOT NULL DEFAULT 0);
INSERT INTO t_null VALUES (1, NULL, 0), (2, 5, 0);
SELECT COUNT(*), COUNT(a), COUNT(b) FROM t_null;   -- 2, 1, 2
SELECT * FROM t_null WHERE id NOT IN (SELECT a FROM t_null);  -- 空集！a 含 NULL
```

**边界/代价**：不是「NULL 一律禁用」——业务上「未填写」与「填了空串」确实是两种语义时（如可选手机号），允许 NULL 并写进文档；但要避免「用 NULL 表达默认值」的懒惰设计。默认值让 INSERT 省略列时有确定行为（严格模式下 NOT NULL 无默认且省略列会报错）。

### 10.2 选最小类型：行宽的复利效应

**结论**：类型选「够用且最小」，收益是复利的——行窄 → 16KB 页放更多行 → 范围扫描 IO 少 → buffer pool 缓存更多行 → 二级索引更小 → 内存临时表/排序更省。

量级感受：一行 100B 的表一页约 150 行，一行 1KB 的表一页约 15 行（含页开销的粗估）；同样的热数据，前者用 1/10 的页就能装下。但**别过度优化**：主键 INT→BIGINT 多 4B 换长期安全是值得的；为省 1 字节把状态塞进位运算反而牺牲可读性。

### 10.3 命名、保留字与约束

- **避开保留字**：`order`、`desc`、`key`、`group` 必须反引号；8.0 新增窗口函数保留字（`rank`、`row_number`、`groups` 等），老表升级后可能突然撞车。命名用 snake_case，后缀约定 `_id`（外键/主键）、`_at`（时间点）、`_count`（计数）。
- **显式声明**：引擎 InnoDB、字符集 utf8mb4、collation 统一；每列 COMMENT；表 COMMENT。
- **约束前置**：CHECK（8.0.16 起强制执行）表达值域（`status TINYINT UNSIGNED CHECK (status IN (0,1,2))`），UNIQUE 表达业务唯一，外键按团队规范（互联网高并发场景常放应用层，但要明确说出取舍）。
- **时间列**：`created_at`/`updated_at` 用 DATETIME(3) + `DEFAULT CURRENT_TIMESTAMP(3)` / `ON UPDATE CURRENT_TIMESTAMP(3)`（5.4）。

### 10.4 生成列与函数索引

**结论**：生成列把「表达式」变成「列」：`VIRTUAL`（默认）读时计算不占存储，`STORED` 写时计算占存储；InnoDB 支持在 VIRTUAL 列上建二级索引。函数索引（8.0.13+）本质是**隐藏的虚拟生成列 + 索引**（官方手册核实；字典层入口 `dict0mem.cc#dict_mem_table_add_v_col` / `dict_mem_table_add_s_col`，已核实）。

| 维度 | VIRTUAL | STORED |
| --- | --- | --- |
| 计算时机 | 读时（BEFORE 触发器之后） | INSERT/UPDATE 时 |
| 行存储 | 不占 | 占 |
| 二级索引 | InnoDB 支持（索引里物化值） | 支持 |
| 主键 | 不可（主键要求 STORED） | 可 |
| 外键引用 | 不可 | 可 |

**表达式限制**（生成列与函数索引共享）：只允许字面量、确定性内置函数、运算符；禁止子查询、变量、存储函数/自定义函数、非确定性函数（NOW()/RAND() 等）；可引用更早定义的生成列。函数索引额外限制：不能是纯列名、不能引用列前缀、不能进主键/外键、每个函数键部分计入列数上限（InnoDB 1017 列）。

```sql
-- 典型用法：JSON 抽取 + 索引（7.5）；或把计算列固化
CREATE TABLE order_stats (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  amount DECIMAL(18,2) NOT NULL,
  tax_rate DECIMAL(5,4) NOT NULL,
  tax DECIMAL(18,2) GENERATED ALWAYS AS (amount * tax_rate) STORED,
  KEY idx_tax (tax)
);
```

索引与表达式匹配、覆盖扫描的细节见 [索引与 B+ 树](index-and-bplus-tree.md)。

> **追问：NULL 有什么影响？为什么规范都要求 NOT NULL？**
> 期望答案：语义上 NULL 是未知，=NULL 不成立、NOT IN 含 NULL 返回空集、COUNT(col)/AVG 跳过 NULL、UNIQUE 允许多 NULL；存储上记录头 NULL 位图每可空列 1 bit；优化器上统计与访问路径更复杂。NOT NULL + 默认值让语义确定、口径统一、计划更简单。真正需要三态语义的列才允许 NULL，并显式文档化。

---

## 11. 高频追问集

**Q1：CHAR 和 VARCHAR 的区别？**
期望答案：① 存储——CHAR 定长右补空格（M×w 字节），VARCHAR 长度前缀（最大字节 ≤255 用 1B 否则 2B）+ 实际数据；② 取出——CHAR 去尾随空格，VARCHAR 保留；③ 比较——由 collation pad 属性决定（PAD SPACE 忽略尾随空格，NO PAD 不忽略）；④ 内存——MEMORY 临时表把 VARCHAR 按声明最大长度填充，别过度声明。选型：定长短码 CHAR，变长 VARCHAR，大文档 TEXT/拆表。

**Q2：DATETIME 和 TIMESTAMP 的区别？**
期望答案：语义（字面量 vs UTC 瞬间）、存储（5B+fsp vs 4B+fsp，5.6.4 起）、范围（1000~9999 vs 1970~2038）、时区（不转换 vs 按会话 time_zone 双向转换）。2038 问题只影响 TIMESTAMP。工程上常见统一 DATETIME(3)+UTC 约定。加分：MySQL 小数字面量是 DECIMAL、TIMESTAMP 的 ON UPDATE 行为与 explicit_defaults_for_timestamp。

**Q3：为什么用 utf8mb4 而不是 utf8？**
期望答案：utf8=utf8mb3 别名（弃用），3 字节上限存不了 emoji/增补字符（严格模式报 1366）；utf8mb4 是超集、BMP 存储不变、8.0 默认。代价：索引按 4B/字符估算（varchar(255)=1020B，DYNAMIC 3072 上限内）、临时表行宽估算变大。

**Q4：为什么推荐自增主键？UUID 有什么问题？**
期望答案：聚簇索引=物理排列；自增顺序追加最右页、少分裂、高填充、顺序 IO；短主键让二级索引小。UUID v4 随机写→页分裂+半满页，36 字符（utf8mb4 CHAR(36) 按最大 144B 估算）→二级索引膨胀几十 GB 量级；UUID() 是 v1 且字符串序不按时序。补救：UUID_TO_BIN(UUID(),1)、UUIDv7、雪花/号段。分库自增冲突要换分布式 ID。

**Q5：varchar(255) 的 255 有什么讲究？**
期望答案：不是魔法数。历史原因：utf8mb3 下 255×3=765≤767 旧索引上限、latin1 下 255B 恰好 1 字节长度前缀。真相：前缀 1B/2B 按**最大字节长度**是否 >255 判定，utf8mb4 varchar(255) 是 2B 前缀、varchar(63) 才是 1B 极限；InnoDB 记录层还按实际长度（≤127 用 1B）二次优化。现代做法按业务上限声明。

**Q6：NULL 有什么影响？**
期望答案：三值逻辑（=NULL 未知、NOT IN 含 NULL 空集）、聚合口径（COUNT(col)/AVG 跳过）、UNIQUE 多 NULL、记录头 NULL 位图、优化器统计与路径复杂化。规范 NOT NULL+默认值，真三态语义才允许 NULL。

**Q7：三范式与反范式怎么理解？**
期望答案：1NF 原子性、2NF 消部分依赖（联合主键）、3NF 消传递依赖；目标是每个事实存一份、消灭更新异常。反范式是受控冗余换 join：快照型冗余无一致性问题，镜像型必须回答同步与对账。反模式：EAV（查询地狱）、逗号列表（废索引）、多态关联（废外键）。

**Q8：金额用什么类型？**
期望答案：DECIMAL(M,D)（9 位十进制打包 4B，精确运算）或 BIGINT 存最小单位；禁用 FLOAT/DOUBLE（二进制近似、等值比较失效、聚合误差）。加分：MySQL 小数字面量本身是 DECIMAL，误差出现在浮点列；FLOAT/DOUBLE/DECIMAL 的 UNSIGNED 已弃用，用 CHECK。

**Q9：int(11) 的 11 是什么意思？**
期望答案：显示宽度，不限制范围与存储，仅配合 ZEROFILL 补零；8.0.17 起与 ZEROFILL 一同弃用（8.4 未移除）。TINYINT(1) 例外：BOOL/BOOLEAN 同义词，驱动可能映射布尔。

**Q10：TEXT 和 VARCHAR 怎么选？**
期望答案：有界字符串 VARCHAR（默认值/整列索引/行宽可控）；无界大文档 TEXT+垂直拆分。TEXT 三限制：表达式默认（8.0.13+）、索引必须前缀、MEMORY 临时表不支持（TempTable 8.0.13+ 支持）。长 VARCHAR 一样走溢出页，类型不是关键，行宽与访问模式才是。

**Q11：JSON 列怎么建索引？部分更新何时失效？**
期望答案：生成列抽标量+索引；8.0.13 函数索引（隐藏虚拟生成列）；8.0.17 多值索引。部分更新条件：JSON_SET/REPLACE/REMOVE、同列、只替换不新增、新值≤旧值（或 freed 空间足够）；否则全文档重写。binlog 侧 PARTIAL_JSON 是独立优化。

**Q12：索引报「max key length is 767 bytes」怎么回事？**
期望答案：行格式是 COMPACT/REDUNDANT（上限 767B），utf8mb4 varchar(255)=1020B 超限。8.0 默认 DYNAMIC 上限 3072B；改 ROW_FORMAT=DYNAMIC（重建表）或用前缀索引。innodb_large_prefix 5.7.7 弃用默认 ON、8.0 移除。

**Q13：无主键表有什么风险？**
期望答案：InnoDB 用隐藏 GEN_CLUST_INDEX（6B DB_ROW_ID，实例级全局计数器，多表竞争）；RBR 复制从库按行定位退化为每行全表扫描，批量 DML 拖垮延迟；隐藏 row id 主从不一致不能当行标识。8.0.13 起 sql_require_primary_key 可强制；Group Replication 必须有主键/非空唯一键。

**Q14：ENUM 加一个值要锁表吗？**
期望答案：末尾追加且存储字节数不变 → INSTANT/INPLACE 仅改元数据；中间插入（重编号）或字节数变化（SET 8→9 成员 1B→2B）→ COPY 重建。改列数据类型本身只能 COPY。演进型状态建议 TINYINT+CHECK/字典表。

---

## 12. 参考资料

官方文档（MySQL 8.0 Reference Manual，dev.mysql.com；本文核验经由 Oracle 镜像 docs.oracle.com/cd/E17952_01/mysql-8.0-en/ 同名页面完成）：

- 数值类型与属性：<https://dev.mysql.com/doc/refman/8.0/en/numeric-type-attributes.html>（8.0.17 弃用显示宽度/ZEROFILL/浮点 UNSIGNED）、<https://dev.mysql.com/doc/refman/8.0/en/numeric-type-overview.html>（BOOL/BOOLEAN=TINYINT(1)）
- 存储需求：<https://dev.mysql.com/doc/refman/8.0/en/storage-requirements.html>（整数/CHAR/VARCHAR/DECIMAL/日期/ENUM/SET/JSON 字节口径）
- CHAR/VARCHAR：<https://dev.mysql.com/doc/refman/8.0/en/char.html>；DECIMAL：<https://dev.mysql.com/doc/refman/8.0/en/fixed-point-types.html>、<https://dev.mysql.com/doc/refman/8.0/en/precision-math-decimal-characteristics.html>
- 日期时间：<https://dev.mysql.com/doc/refman/8.0/en/datetime.html>（范围/时区转换/8.0.19 偏移字面量）
- JSON：<https://dev.mysql.com/doc/refman/8.0/en/json.html>（二进制格式、部分更新条件、多值索引 8.0.17）
- 默认值：<https://dev.mysql.com/doc/refman/8.0/en/data-type-defaults.html>（8.0.13 表达式默认）
- 字符集：<https://dev.mysql.com/doc/refman/8.0/en/charset-unicode-utf8mb3.html>、<https://dev.mysql.com/doc/refman/8.0/en/charset-unicode-utf8mb4.html>、<https://dev.mysql.com/doc/refman/8.0/en/charset-unicode-utf8.html>、<https://dev.mysql.com/doc/refman/8.0/en/charset-unicode-sets.html>（collation/pad）、<https://dev.mysql.com/doc/refman/8.0/en/charset-connection.html>、<https://dev.mysql.com/doc/refman/8.0/en/charset-server.html>
- 索引与行格式：<https://dev.mysql.com/doc/refman/8.0/en/create-index.html>（函数索引 8.0.13、767/3072）、<https://dev.mysql.com/doc/refman/8.0/en/innodb-row-format.html>（溢出页/768/20B 指针）、<https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html>（聚簇选择/GEN_CLUST_INDEX/二级索引含主键）
- 自增：<https://dev.mysql.com/doc/refman/8.0/en/innodb-auto-increment-handling.html>（锁模式/8.0 默认 2/计数器持久化）
- UUID：<https://dev.mysql.com/doc/refman/8.0/en/miscellaneous-functions.html>（UUID()/UUID_TO_BIN swap_flag/VARBINARY(16)）
- 临时表：<https://dev.mysql.com/doc/refman/8.0/en/internal-temporary-tables.html>（MEMORY 填充/TempTable/temptable_*）
- 生成列：<https://dev.mysql.com/doc/refman/8.0/en/create-table-generated-columns.html>；在线 DDL：<https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html>（ENUM/SET 追加 INSTANT、改类型 COPY）
- NULL：<https://dev.mysql.com/doc/refman/8.0/en/problems-with-null.html>；CHECK：<https://dev.mysql.com/doc/refman/8.0/en/create-table-check.html>（8.0.16 起强制）
- 版本归属佐证：8.0.13 Release Notes（sql_require_primary_key/WL#11807、TempTable BLOB、表达式默认、函数索引）<https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-13.html>；WL#7703/WL#7704（innodb_large_prefix 5.7.7 弃用默认 ON、8.0 移除）<https://dev.mysql.com/worklog/task/?id=7703>、<https://dev.mysql.com/worklog/task/?id=7704>；8.4 手册 numeric-type-attributes（弃用未移除、FLOAT/DOUBLE AUTO_INCREMENT 8.4.0 移除）
- UUIDv7：RFC 9562 <https://www.rfc-editor.org/rfc/rfc9562>

源码锚点（mysql/mysql-server 仓库 8.0 分支，8.0.46，raw.githubusercontent.com 逐一核实）：

- `sql/field.cc#Field_string::store`（CHAR 写入）、`sql/field.cc#Field_varstring::store`（VARCHAR 写入）、`sql/field.h#Field_varstring`（length_bytes 构造参数）
- `sql/field.cc#Field_new_decimal::store`（DECIMAL 写入）、`strings/decimal.cc#decimal_bin_size`（9 位 4B 打包尺寸）
- `sql/field.cc#Field_enum::store`（ENUM 下标存储）、`sql/field.cc#Field_json::store`（JSON 二进制写入）、`sql/json_diff.cc#Json_diff::write_binary`（部分更新 diff 序列化）
- `storage/innobase/rem/rem0rec.cc#rec_get_converted_size_comp`（记录尺寸：NULL 位图+变长长度字节；文件内注释给出 ≤255/≤127 长度编码规则）
- `storage/innobase/handler/ha_innodb.cc#ha_innobase::write_row`、`ha_innodb.cc#ha_innobase::get_auto_increment`（自增分配）
- `storage/innobase/row/row0ins.cc#row_ins_alloc_row_id_step`（隐藏 row id 分配，调用 dict_sys_get_new_row_id）
- `storage/innobase/dict/dict0mem.cc#dict_mem_table_add_v_col` / `dict_mem_table_add_s_col`（虚拟/存储生成列字典登记）

书籍：Bill Karwin《SQL Antipatterns》（EAV/多态关联/逗号列表反模式出处）；《High Performance MySQL》4th（schema 与类型选型）；姜承尧《MySQL 技术内幕：InnoDB 存储引擎》（行格式与记录结构）。

未验证项说明：9.x 创新版本的相关行为未逐一核验（本文 8.4 差异已对照 8.4 手册）；「5.7 默认字符集 latin1」为 5.7 手册口径（本文未重新抓取 5.7 页面）；页填充率、行宽页密度等数字为量级估算，非精确测量。

---

## 附：一页速记

1. **范式**：1NF 原子、2NF 消部分依赖、3NF 消传递依赖；反范式是受控冗余换 join，快照型无一致性问题、镜像型必须配同步+对账；远离 EAV/逗号列表/多态关联。
2. **整数**：1/2/3/4/8 字节；int(11) 是显示宽度不限范围，8.0.17 与 ZEROFILL 同弃用；BOOL=TINYINT(1)；UNSIGNED 减法会下溢报错。
3. **CHAR/VARCHAR**：定长补空格 vs 长度前缀+数据；前缀 1B/2B 按**最大字节长度** 255 判（utf8mb4 varchar(63) 才是 1B 极限）；CHAR 取出去尾空格、VARCHAR 保留；比较看 collation pad；MEMORY 临时表按声明最大长度填充，别过度声明。
4. **TEXT/BLOB**：DYNAMIC 整体 off-page+20B 指针，COMPACT 768+20；≤40B inline；仅表达式默认（8.0.13+）、索引必须前缀、MEMORY 临时表不支持；大字段垂直拆分。
5. **时间**：5.6.4 起 DATETIME 5B+fsp、TIMESTAMP 4B+fsp；TIMESTAMP 存 UTC 按会话时区转换、范围 1970~2038；DATETIME 字面量 1000~9999；新系统倾向 DATETIME(3)+UTC。
6. **金额**：DECIMAL（9 位 4B 打包）或 BIGINT 分；禁 FLOAT/DOUBLE；小数字面量本身是 DECIMAL，误差在浮点列。
7. **ENUM/SET/JSON**：ENUM 存下标 1~2B、SET 位图；末尾追加 INSTANT、中间插入/改类型 COPY；JSON 二进制存储、部分更新四条件、生成列/函数/多值索引。
8. **字符集**：utf8=utf8mb3（3B、无 emoji、弃用别名）；utf8mb4 超集、8.0 默认 utf8mb4_0900_ai_ci（NO PAD）；索引前缀 767（COMPACT）/3072（DYNAMIC），large_prefix 8.0 移除；乱码查 client/connection/results 链路。
9. **主键**：自增=顺序追加最右页+短主键小二级索引；代价是空洞/泄露/分库冲突/AUTO-INC 锁（8.0 默认 mode 2）；UUID v4 随机写+体积大，UUID_TO_BIN(UUID(),1)/UUIDv7/雪花/号段补救；无主键→隐藏 DB_ROW_ID（全局计数器）+RBR 从库每行全表扫描；sql_require_primary_key（8.0.13）兜底；业务键做 UNIQUE 不做主键。
10. **规范**：NOT NULL+默认值（NULL 三值逻辑/聚合偏差/位图/优化器成本）；最小类型行宽复利；避保留字（8.0 新增 rank 等）；CHECK 8.0.16 强制；生成列 VIRTUAL 默认读时算、STORED 写时算，函数索引=隐藏虚拟生成列。

**一句话**：表设计的每个选择都在为「行宽 × 索引体积 × 写入局部性 × 语义正确性」付账——先算清账，再谈范式与习惯。
