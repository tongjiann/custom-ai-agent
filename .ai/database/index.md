# 数据库索引设计规范

## 1. 索引设计原则

### 1.1 核心原则
- **选择性高的列优先建索引**：选择性 = DISTINCT 值 / 总行数，越接近 1 越好
- **最左前缀原则**：复合索引必须从最左列开始匹配才能生效
- **避免在索引列上使用函数或运算**：会导致索引失效
- **控制索引数量**：单表索引建议不超过 5 ~ 6 个
- **WHERE、JOIN、ORDER BY 列建索引**：高频查询条件列必须有索引

### 1.2 索引选择流程图
```
查询条件分析
  ├─ 是否有 WHERE 条件？ → 是 → 条件列是否高选择性？ → 是 → 建索引
  │                                     └─ 否 → 复合索引或位图索引（达梦）
  ├─ 是否有 JOIN？ → 是 → 关联列建索引
  ├─ 是否有 ORDER BY？ → 是 → 排序列建索引（注意排序方向）
  ├─ 是否有 GROUP BY？ → 是 → 分组列建索引
  └─ 是否有覆盖查询需求？ → 是 → 建覆盖索引
```

---

## 2. 何时创建索引

### 2.1 必须创建索引的场景
```sql
-- 1. 主键（自动创建聚簇索引）
PRIMARY KEY (id)

-- 2. 唯一约束列
UNIQUE KEY uk_username (username)
UNIQUE KEY uk_email (email)

-- 3. 外键关联列（逻辑外键）
KEY idx_dept_id (dept_id)       -- sys_user.dept_id -> sys_dept.id
KEY idx_user_id (user_id)       -- sys_user_role.user_id -> sys_user.id
KEY idx_role_id (role_id)       -- sys_user_role.role_id -> sys_role.id

-- 4. 高频 WHERE 条件列
KEY idx_status (status)          -- WHERE status = 1
KEY idx_create_time (create_time) -- WHERE create_time >= '2024-01-01'

-- 5. ORDER BY / GROUP BY 列
KEY idx_sort_order (sort_order)  -- ORDER BY sort_order
ALTER TABLE sys_dept ADD INDEX idx_parent_sort (parent_id, sort_order);

-- 6. 分页查询的排序字段
KEY idx_id (id)                  -- ORDER BY id DESC LIMIT ...
```

### 2.2 建议创建索引的场景
```sql
-- 1. 覆盖查询的复合索引
-- 查询：SELECT username, email FROM sys_user WHERE status = 1
-- 优化：覆盖索引避免回表
CREATE INDEX idx_status_cover ON sys_user(status, username, email);

-- 2. 范围查询列（放在复合索引最后）
-- 查询：WHERE dept_id = 1 AND create_time >= '2024-01-01' ORDER BY status
CREATE INDEX idx_dept_time_status ON sys_user(dept_id, create_time, status);

-- 3. 模糊查询前缀匹配（仅 LIMIT 少量数据时有效）
-- 查询：WHERE username LIKE 'admin%'
CREATE INDEX idx_username ON sys_user(username);
```

### 2.3 不需要创建索引的场景
```sql
-- 1. 低选择性列（如 gender: 男/女，比例接近 50/50）
-- 不建索引，全表扫描更快
-- 例外：达梦可使用位图索引

-- 2. 小表（< 1000 行）
-- 全表扫描比索引扫描更快

-- 3. 频繁更新的列
-- 索引维护成本高于查询收益

-- 4. 大字段列（TEXT、BLOB、长 VARCHAR）
-- 无法创建完整索引，可考虑前缀索引

-- 5. 查询条件中使用函数或运算的列
-- WHERE YEAR(create_time) = 2024 — 索引失效
-- 解决方案：创建函数索引（达梦）或生成列索引（MySQL 5.7+）
```

---

## 3. 复合索引设计规则

### 3.1 最左前缀原则
```sql
-- 索引：(dept_id, status, create_time)
CREATE INDEX idx_dept_status_time ON sys_user(dept_id, status, create_time);

-- ✅ 可以命中索引
SELECT * FROM sys_user WHERE dept_id = 1;
SELECT * FROM sys_user WHERE dept_id = 1 AND status = 1;
SELECT * FROM sys_user WHERE dept_id = 1 AND status = 1 AND create_time > '2024-01-01';
SELECT * FROM sys_user WHERE dept_id = 1 AND create_time > '2024-01-01';  -- 仅前两列，range 后失效

-- ❌ 无法命中索引（WHERE 条件以 and 正常连接的话，优化器会调整顺序）
-- 实际上以下在大都数场景由于优化器优化也可以命中
-- 违反最左原则的极端场景：
SELECT * FROM sys_user WHERE status = 1;  -- 缺失 dept_id
SELECT * FROM sys_user WHERE create_time > '2024-01-01';  -- 缺失前两列
```

### 3.2 列顺序设计规则
```
规则 1：等值条件列在前，范围条件列在后
规则 2：选择性高的列在前（但需兼顾业务查询模式）
规则 3：JOIN 列优先（通常是等值条件）
规则 4：GROUP BY / ORDER BY 列放在最后

优先级：JOIN 列 > WHERE 等值列 > WHERE 范围列 > ORDER BY 列 > SELECT 覆盖列
```

```sql
-- 查询场景：
--   WHERE dept_id = ? AND status = ? AND create_time >= ? AND create_time <= ?
--   ORDER BY id DESC

-- 推荐索引顺序：
CREATE INDEX idx_dept_status_time ON sys_user(dept_id, status, create_time);

-- 为什么 create_time 放最后？
-- 因为 create_time 是范围查询，达到范围查询后不再使用后续索引列
-- 所以等值列(dept_id, status)在前，范围列(create_time)在后
```

### 3.3 复合索引 vs 单列索引
```sql
-- 查询：WHERE dept_id = 1 AND status = 1

-- 方案 A：单列索引 × 2（只能使用一个）
CREATE INDEX idx_dept_id ON sys_user(dept_id);
CREATE INDEX idx_status ON sys_user(status);
-- MySQL 通常只选择选择性最高的一个索引，可能仍需回表扫描

-- 方案 B：复合索引（推荐）
CREATE INDEX idx_dept_status ON sys_user(dept_id, status);
-- 一次索引扫描即可定位所有数据

-- 方案 C：当查询条件可能任意组合时
-- 查询：WHERE dept_id = 1（高频）
-- 查询：WHERE status = 1（中频）
-- 查询：WHERE dept_id = 1 AND status = 1（高频）
-- 推荐：idx_dept_status (dept_id, status) + idx_status (status)
-- 注意：idx_dept_id 可以被 idx_dept_status 覆盖（最左前缀）
```

---

## 4. 覆盖索引

### 4.1 概念
查询所需的所有列都包含在索引中，无需回表查询数据行。

```sql
-- 查询：只需要 username 和 email 两列
SELECT username, email FROM sys_user WHERE status = 1;

-- 普通索引
CREATE INDEX idx_status ON sys_user(status);
-- 执行过程：idx_status 找到主键 → 回表查 username, email → 返回

-- 覆盖索引（最优）
CREATE INDEX idx_status_cover ON sys_user(status, username, email);
-- 执行过程：直接扫描索引 → 返回结果（Using index）
-- 无需回表，减少磁盘 I/O
```

### 4.2 覆盖索引适用场景
```sql
-- 1. 列表分页查询（只查关键字段）
SELECT id, username, status, create_time
FROM sys_user
WHERE dept_id = 1 AND status = 1
ORDER BY create_time DESC
LIMIT 0, 20;

CREATE INDEX idx_dept_status_time_cover
ON sys_user(dept_id, status, create_time, id, username);
-- Extra: Using index

-- 2. 关联查询中的驱动表
SELECT u.id, u.username, d.dept_name
FROM sys_user u
INNER JOIN sys_dept d ON u.dept_id = d.id
WHERE u.status = 1;

-- 覆盖索引加速 sys_user 扫描
CREATE INDEX idx_user_status_cover
ON sys_user(status, dept_id, id, username);

-- 3. 统计聚合查询
SELECT dept_id, COUNT(*), MAX(create_time)
FROM sys_user
WHERE deleted = 0
GROUP BY dept_id;

CREATE INDEX idx_deleted_dept_cover
ON sys_user(deleted, dept_id, create_time);
```

### 4.3 覆盖索引的代价
- 索引体积变大，占用更多磁盘和内存
- 对 INSERT / UPDATE 性能有额外开销
- 不适合频繁更新的表
- 不建议把 TEXT/BLOB 列放入覆盖索引

---

## 5. 索引类型详解

### 5.1 B-tree 索引（默认）
```sql
-- 适用场景：=, >, <, >=, <=, BETWEEN, LIKE 'prefix%', ORDER BY
-- 几乎所有场景的默认选择

CREATE INDEX idx_username ON sys_user(username) USING BTREE;
```

### 5.2 哈希索引（Hash）
```sql
-- MySQL MEMORY 引擎支持，InnoDB 不支持显式哈希索引
-- 达梦支持哈希索引
-- 适用场景：等值查询（=, IN），不适合范围查询

-- 达梦
CREATE HASH INDEX hi_username ON sys_user(username);
```

### 5.3 全文索引（Full-text）
```sql
-- MySQL InnoDB 全文索引
ALTER TABLE sys_log
ADD FULLTEXT INDEX ft_response_body (response_body);

-- 查询
SELECT * FROM sys_log
WHERE MATCH(response_body) AGAINST('错误信息' IN NATURAL LANGUAGE MODE);

-- 达梦
CREATE CONTEXT INDEX ctx_response_body ON sys_log(response_body);

-- 全文索引适用场景：
-- 大文本字段的模糊搜索
-- 替代 LIKE '%keyword%'（全表扫描）
```

### 5.4 空间索引（Spatial）
```sql
-- 地理空间数据索引
-- MySQL
CREATE TABLE sys_location (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    geo GEOMETRY NOT NULL,
    SPATIAL INDEX idx_geo (geo)
) ENGINE=InnoDB;
```

### 5.5 前缀索引
```sql
-- 对长字符串列取前缀建索引
-- 适用：VARCHAR(500) 以上的列，TEXT 列

-- 计算合适的前缀长度（选择性接近全列）
SELECT
    COUNT(DISTINCT LEFT(content, 10)) / COUNT(*) AS selectivity_10,
    COUNT(DISTINCT LEFT(content, 20)) / COUNT(*) AS selectivity_20,
    COUNT(DISTINCT LEFT(content, 30)) / COUNT(*) AS selectivity_30
FROM sys_log;

-- 创建前缀索引（假设 20 个字符选择性已足够）
CREATE INDEX idx_content_prefix ON sys_log(content(20));
```

---

## 6. 索引命名规范

### 6.1 命名格式
```
主键            : PRIMARY KEY（系统自动命名）
唯一索引         : uk_字段简写
普通索引         : idx_字段简写
全文索引         : ft_字段简写
空间索引         : sp_字段简写
前缀索引         : idx_字段简写_pre
```

```sql
-- 单列索引
UNIQUE KEY uk_username (username)
KEY idx_status (status)

-- 复合索引（列名用下划线连接，过长则缩写）
KEY idx_dept_status (dept_id, status)
KEY idx_create_time (create_time)

-- 前缀索引
KEY idx_content_pre (content(20))

-- 全文索引
FULLTEXT KEY ft_content (content)

-- 函数索引（达梦）
CREATE INDEX idx_lower_username ON sys_user(LOWER(username));
```

### 6.2 命名反例
```
❌ 无意义名称：index1, index2, index3
❌ 过长的名称：idx_department_identifier_and_status_flag_and_creation_timestamp
❌ 误导性名称：idx_name（实际索引在 email 列）
❌ 中文或拼音：idx_xingming, idx_bumen_zt
```

---

## 7. 外键字段索引

### 7.1 强制规则
所有逻辑外键字段必须创建索引。

```sql
-- sys_user.dept_id 是逻辑外键 → 必须建索引
CREATE TABLE sys_user (
    id BIGINT PRIMARY KEY,
    dept_id BIGINT NOT NULL COMMENT '逻辑外键 -> sys_dept.id',
    KEY idx_dept_id (dept_id)  -- 必须有
);

-- sys_user_role 关联表 → 每个外键都建索引
CREATE TABLE sys_user_role (
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    PRIMARY KEY (user_id, role_id),  -- 复合主键也是索引
    KEY idx_role_id (role_id)         -- 还需给 role_id 单独建索引
);
```

### 7.2 为什么外键字段必须建索引
- JOIN 查询时避免全表扫描
- 级联删除/更新时避免全表扫描
- 保证引用完整性检查的性能

---

## 8. 索引监控与维护

### 8.1 MySQL 索引使用情况监控
```sql
-- 1. 查看表上的索引
SHOW INDEX FROM sys_user;

-- 2. 查看索引大小
SELECT
    table_name,
    index_name,
    ROUND(stat_value * @@innodb_page_size / 1024 / 1024, 2) AS size_mb
FROM mysql.innodb_index_stats
WHERE database_name = 'myapp' AND table_name = 'sys_user' AND stat_name = 'size'
ORDER BY size_mb DESC;

-- 3. 找出未使用的索引（MySQL 5.7+）
SELECT
    object_schema,
    object_name,
    index_name
FROM performance_schema.table_io_waits_summary_by_index_usage
WHERE index_name IS NOT NULL
  AND count_star = 0       -- 从未被使用
  AND index_name != 'PRIMARY'
  AND object_schema = 'myapp'
ORDER BY object_name;

-- 4. 找出重复索引
-- 如 idx_dept_id 已经被 idx_dept_status 覆盖
SELECT * FROM sys.schema_redundant_indexes
WHERE table_schema = 'myapp';
```

### 8.2 达梦索引使用情况
```sql
-- 查看索引信息
SELECT
    s.name AS schema_name,
    t.name AS table_name,
    i.name AS index_name,
    i.type$ AS index_type
FROM SYSOBJECTS t
INNER JOIN SYSOBJECTS i ON t.id = i.pid
INNER JOIN SYSOBJECTS s ON t.schid = s.id
WHERE t.subtype$ = 'UTAB'
  AND i.subtype$ = 'INDEX'
  AND s.name = 'MYAPP'
ORDER BY t.name, i.name;

-- 查看索引大小
SELECT
    TABLE_NAME,
    INDEX_NAME,
    SUM(BYTES) / 1024 / 1024 AS size_mb
FROM DBA_IND_COLUMNS
WHERE TABLE_OWNER = 'MYAPP'
GROUP BY TABLE_NAME, INDEX_NAME;
```

### 8.3 索引维护操作
```sql
-- MySQL
-- 重建索引（消除碎片）
ALTER TABLE sys_user ENGINE=InnoDB;
OPTIMIZE TABLE sys_user;

-- 分析索引统计信息
ANALYZE TABLE sys_user;

-- 达梦
-- 重建索引
ALTER INDEX idx_username REBUILD;

-- 更新统计信息
BEGIN
    DBMS_STATS.GATHER_TABLE_STATS('MYAPP', 'SYS_USER');
END;
```

---

## 9. 避免过度索引

### 9.1 过度索引的危害
| 危害           | 说明                                   |
|----------------|---------------------------------------|
| 写入性能下降    | INSERT/UPDATE/DELETE 时需要维护所有索引 |
| 磁盘空间浪费    | 每个索引占用独立存储                     |
| 内存占用增加    | 索引缓存挤占数据缓存                     |
| 优化器选错索引  | 索引过多导致优化器评估偏差                |

### 9.2 索引审视清单
```
□ 该索引是否被查询使用？（查 performance_schema）
□ 该索引是否可被其他复合索引覆盖？
□ 该索引的选择性是否足够高？（> 10% 才有意义）
□ 该索引的维护成本是否小于查询收益？
□ 是否有重复索引？（精确重复或左前缀覆盖）
□ 该表的使用场景以读为主还是写为主？
```

### 9.3 删除冗余索引示例
```sql
-- 冗余场景
CREATE INDEX idx_dept_id ON sys_user(dept_id);
CREATE INDEX idx_dept_status ON sys_user(dept_id, status);
-- idx_dept_id 可被 idx_dept_status 覆盖（最左前缀），应删除

-- 解决
-- 保留 idx_dept_status，删除 idx_dept_id
DROP INDEX idx_dept_id ON sys_user;
```

---

## 10. EXPLAIN 执行计划分析

### 10.1 MySQL EXPLAIN 输出解读
```sql
EXPLAIN SELECT u.username, d.dept_name
FROM sys_user u
INNER JOIN sys_dept d ON u.dept_id = d.id
WHERE u.status = 1 AND u.deleted = 0;

-- 关注的列：
-- type:  访问类型（const > eq_ref > ref > range > index > ALL）
-- key:   实际使用的索引
-- key_len: 使用的索引长度（字节）
-- rows:  预估扫描行数
-- Extra: 额外信息（Using index = 覆盖索引, Using filesort = 文件排序, Using temporary = 临时表）
```

### 10.2 常见执行计划问题与解决方案
```sql
-- 问题 1：type = ALL（全表扫描）
-- 原因：WHERE 条件列没有索引
-- 解决：添加索引
EXPLAIN SELECT * FROM sys_user WHERE phone = '13800138000';
-- key: NULL, type: ALL → 需要 idx_phone

-- 问题 2：type = index（索引全扫描）
-- 原因：可以使用索引但没有过滤条件
-- 解决：添加 WHERE 过滤或确认是否需要扫全表
EXPLAIN SELECT username FROM sys_user;
-- type: index（扫描整个索引）— 如果非必要，应优化

-- 问题 3：Extra = Using filesort
-- 原因：ORDER BY 列没有合适的索引
-- 解决：创建覆盖 ORDER BY 的索引
EXPLAIN SELECT * FROM sys_user WHERE dept_id = 1 ORDER BY create_time DESC;
-- 添加索引：idx_dept_time (dept_id, create_time)

-- 问题 4：Extra = Using temporary
-- 原因：GROUP BY / DISTINCT / UNION 使用了临时表
-- 解决：为 GROUP BY 列创建索引
EXPLAIN SELECT dept_id, COUNT(*) FROM sys_user GROUP BY dept_id;
-- 添加索引：idx_dept_id (dept_id)

-- 问题 5：key_len 比预期大
-- 原因：使用了复合索引的更多列，或字符集导致长度变大
-- utf8mb4 下 VARCHAR(64) 的 key_len = 64*4+2 = 258

-- 问题 6：possible_keys 有但 key 为 NULL
-- 原因：优化器认为全表扫描更快（小表或低选择性）
-- 解决：确认数据量，考虑使用 FORCE INDEX 或重新设计索引
```

### 10.3 EXPLAIN ANALYZE（MySQL 8.0.18+）
```sql
-- 实际执行并测量（注意：会真实执行 SQL）
EXPLAIN ANALYZE
SELECT u.* FROM sys_user u
WHERE u.dept_id = 1 AND u.status = 1
ORDER BY u.create_time DESC LIMIT 20;

-- 输出示例：
-- -> Limit: 20 row(s)
--     -> Sort: sys_user.create_time DESC, limit input to 20 row(s) per chunk  (cost=15.2 rows=100)
--         -> Filter: (sys_user.status = 1)  (cost=12.3 rows=50)
--             -> Index lookup on sys_user using idx_dept_time (dept_id=1)  (cost=10.1 rows=80)
--                      ↑ 每个步骤的实际耗时和行数
```

---

## 11. 不同数据库索引差异

### 11.1 MySQL 特点
- InnoDB 聚簇索引：主键即数据，二级索引存主键
- 支持前缀索引
- 支持函数索引（8.0.13+）
- 支持不可见索引（8.0+）
- 支持降序索引（8.0+）

### 11.2 PostgreSQL 特点
- 支持 B-tree、Hash、GiST、GIN、SP-GiST、BRIN
- 支持部分索引（WHERE 子句过滤）
- 支持表达式索引
- 支持包含索引（INCLUDE 子句）
- 支持并行索引扫描

### 11.3 达梦特点
- 支持 B-tree、Hash、Bitmap、全文索引
- 支持函数索引
- 支持分区表的本地/全局索引
- Bitmap 索引适合低基数列
- 支持索引监控视图（V$INDEX_USAGE）

---

## 12. 索引设计实战案例

### 12.1 多条件组合查询索引设计
```sql
-- 查询场景：
-- Q1: WHERE username = ?                                    (高频)
-- Q2: WHERE dept_id = ? AND status = ?                      (高频)
-- Q3: WHERE dept_id = ? ORDER BY create_time DESC LIMIT 20   (中频)
-- Q4: WHERE status = ? AND create_time >= ? AND create_time <= ? (低频)

-- 索引设计：
-- uk_username (username)                       — 覆盖 Q1
-- idx_dept_status_time (dept_id, status, create_time)  — 覆盖 Q2、Q3
-- idx_status_create (status, create_time)              — 覆盖 Q4

-- 设计理由：
-- Q2 最左前缀 dept_id → status，使用 idx_dept_status_time
-- Q3 最左前缀 dept_id → create_time（range，status 部分失效），但索引仍有效
-- Q4 单独建 idx_status_create，避免与其他查询冲突
```

### 12.2 分页查询索引优化案例
```sql
-- 原始慢查询（深分页）
SELECT id, username, email, create_time
FROM sys_user
WHERE status = 1 AND deleted = 0
ORDER BY create_time DESC
LIMIT 100000, 20;
-- 时间：> 3 秒

-- 优化 1：覆盖索引
CREATE INDEX idx_cov ON sys_user(status, deleted, create_time, id, username, email);

-- 优化 2：延迟关联（超大偏移量）
SELECT u.id, u.username, u.email, u.create_time
FROM sys_user u
INNER JOIN (
    SELECT id
    FROM sys_user
    WHERE status = 1 AND deleted = 0
    ORDER BY create_time DESC
    LIMIT 100000, 20
) t ON u.id = t.id;
-- 时间：< 0.1 秒
```

### 12.3 JOIN 查询索引设计
```sql
-- 查询：用户及其部门信息
SELECT
    u.id, u.username,
    d.dept_name
FROM sys_user u
INNER JOIN sys_dept d ON u.dept_id = d.id
WHERE u.status = 1
  AND d.status = 1;

-- 索引规划
-- sys_user: idx_status_dept (status, dept_id, id, username) — 覆盖索引
-- sys_dept: idx_status_id_name (status, id, dept_name) — 覆盖索引

-- 执行计划
-- sys_user (驱动表): Index range scan on idx_status_dept
-- sys_dept: Index lookup on idx_status_id_name
-- 全程不需要回表
```

---

## 13. 索引检查清单

在代码审查时，对新增或变更的 SQL 检查以下项目：

- [ ] 所有外键字段是否都有索引？
- [ ] WHERE 条件列是否都有索引覆盖？
- [ ] ORDER BY / GROUP BY 列是否被索引覆盖？
- [ ] 是否避免了在索引列上使用函数或运算？
- [ ] 复合索引列顺序是否符合最左前缀原则？
- [ ] 是否有冗余索引可以删除？
- [ ] 大表是否有分页查询优化？
- [ ] EXPLAIN 输出中 type 是否 >= range？
- [ ] EXPLAIN 输出中 rows 是否合理（<< 总行数）？
- [ ] 是否有 Using filesort 或 Using temporary 需要优化？
- [ ] 索引命名是否符合规范？
- [ ] 新索引是否与现有索引重复？
