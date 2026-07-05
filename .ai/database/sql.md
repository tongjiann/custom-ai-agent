# SQL 编写规范

## 1. 通用原则

### 1.1 可读性优先
- SQL 关键字统一使用大写（SELECT、FROM、WHERE、JOIN 等）
- 表名、字段名统一使用小写，单词间用下划线分隔
- 复杂查询适当换行和缩进，每个主要子句独占一行
- 多表 JOIN 时，每个 JOIN 独占一行并写明关联条件

```sql
-- 推荐写法
SELECT
    u.id,
    u.username,
    u.email,
    d.dept_name,
    r.role_name
FROM sys_user u
INNER JOIN sys_dept d ON u.dept_id = d.id
LEFT JOIN sys_user_role ur ON u.id = ur.user_id
LEFT JOIN sys_role r ON ur.role_id = r.id
WHERE u.status = 1
  AND u.deleted = 0
ORDER BY u.create_time DESC;
```

### 1.2 禁止 SELECT *
- 严禁在生产代码中使用 `SELECT *`
- 必须显式列出所需字段，即使需要所有字段也应逐一列出
- 原因：减少网络传输、避免表结构变更导致的问题、便于代码审查

```sql
-- 禁止
SELECT * FROM sys_user WHERE id = 1;

-- 推荐
SELECT id, username, email, phone, status, create_time
FROM sys_user
WHERE id = 1;
```

### 1.3 所有表必须具备基础字段
每张业务表必须包含以下标准字段：

| 字段名        | 类型          | 说明               |
|--------------|--------------|--------------------|
| id           | BIGINT       | 主键，自增或雪花ID  |
| create_time  | DATETIME     | 创建时间            |
| create_by    | BIGINT       | 创建人ID            |
| update_time  | DATETIME     | 更新时间            |
| update_by    | BIGINT       | 更新人ID            |
| deleted      | TINYINT      | 逻辑删除标记 0-正常 1-已删除 |

```sql
CREATE TABLE sys_user (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
    username VARCHAR(64) NOT NULL COMMENT '用户名',
    password VARCHAR(256) NOT NULL COMMENT '密码',
    email VARCHAR(128) DEFAULT NULL COMMENT '邮箱',
    phone VARCHAR(20) DEFAULT NULL COMMENT '手机号',
    status TINYINT NOT NULL DEFAULT 1 COMMENT '状态 0-禁用 1-启用',
    create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    create_by BIGINT DEFAULT NULL COMMENT '创建人ID',
    update_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    update_by BIGINT DEFAULT NULL COMMENT '更新人ID',
    deleted TINYINT NOT NULL DEFAULT 0 COMMENT '逻辑删除 0-正常 1-已删除',
    PRIMARY KEY (id),
    UNIQUE KEY uk_username (username),
    KEY idx_status (status),
    KEY idx_create_time (create_time)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='系统用户表';
```

---

## 2. 命名规范

### 2.1 表命名
- 统一小写，单词间用下划线分隔
- 使用前缀表示模块：`sys_`（系统）、`biz_`（业务）、`wf_`（工作流）、`qrtz_`（定时任务）
- 表名使用单数形式（如 `sys_user` 而非 `sys_users`）
- 关联表命名：`主表_从表` 或 `模块_关联含义`，如 `sys_user_role`
- 避免使用数据库关键字作为表名

```
✅ sys_user、biz_order、wf_process、sys_user_role、qrtz_job
❌ SysUser、biz_orders、user、table、order（关键字）
```

### 2.2 字段命名
- 统一小写，单词间用下划线分隔
- 布尔类型字段使用 `is_` 前缀：`is_deleted`、`is_enabled`、`is_verified`
- 外键字段命名：`关联表名_id`，如 `dept_id`、`user_id`
- 时间字段统一后缀：`_time`（create_time、update_time、expire_time）
- JSON 字段使用 `_json` 后缀：`extra_json`、`config_json`
- 避免使用数据库关键字：`status` 优于 `state`，无 `type` 冲突时可用

```
✅ is_active、dept_id、create_time、config_json、remark
❌ active、deptId、createTime、config、desc（关键字）
```

### 2.3 索引命名
- 主键：`PRIMARY KEY`
- 唯一索引：`uk_字段名` 或 `uk_字段1_字段2`
- 普通索引：`idx_字段名` 或 `idx_字段1_字段2`
- 全文索引：`ft_字段名`

```sql
-- 唯一索引
UNIQUE KEY uk_username (username)
UNIQUE KEY uk_user_email (user_id, email)

-- 普通索引
KEY idx_status (status)
KEY idx_dept_status (dept_id, status)
KEY idx_create_time (create_time)
```

---

## 3. 主键设计

### 3.1 主键选型策略
| 策略            | 适用场景                   | 优缺点                          |
|----------------|---------------------------|---------------------------------|
| BIGINT 自增     | 单机、中小规模系统         | 简单高效，不适合分布式            |
| 雪花算法（Snowflake） | 分布式系统           | 趋势递增，全局唯一，适合分库分表  |
| UUID（去除横线） | 分布式、需前端生成ID      | 无序导致页分裂，索引膨胀          |

### 3.2 推荐方案
- **MySQL**：优先使用 BIGINT AUTO_INCREMENT；分布式场景使用雪花ID
- **PostgreSQL**：使用 BIGSERIAL 或 UUID 类型
- **达梦**：使用 BIGINT IDENTITY 或序列 + 触发器

```sql
-- MySQL 自增
id BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键ID'

-- 雪花ID（应用层生成）
id BIGINT NOT NULL COMMENT '主键ID（雪花算法）'

-- PostgreSQL
id BIGSERIAL PRIMARY KEY

-- 达梦
id BIGINT IDENTITY(1,1) PRIMARY KEY
```

### 3.3 禁止事项
- 禁止使用业务字段作为主键（身份证号、手机号等可能变更）
- 禁止使用复合主键（除关联表外）
- 禁止使用随机 UUID 作为聚簇索引主键

---

## 4. 外键使用

### 4.1 生产环境策略
- **禁止在生产数据库中使用物理外键约束**
- 在应用层通过代码保证数据一致性
- 关联字段必须建立索引以提升 JOIN 性能
- 在 ER 图和文档中标注逻辑外键关系

### 4.2 逻辑外键规范
```sql
-- 物理外键（仅开发/测试环境可用，生产禁用）
-- CONSTRAINT fk_user_dept FOREIGN KEY (dept_id) REFERENCES sys_dept(id)

-- 生产推荐：仅索引 + 应用层约束
CREATE TABLE sys_user (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
    dept_id BIGINT NOT NULL COMMENT '部门ID（逻辑外键 -> sys_dept.id）',
    PRIMARY KEY (id),
    KEY idx_dept_id (dept_id)  -- 外键字段必须建索引
) ENGINE=InnoDB COMMENT='系统用户表';
```

### 4.3 禁止使用外键的原因
- 高并发下外键检查导致锁竞争
- 分库分表时无法使用外键
- DDL 操作受外键约束限制
- 数据迁移和归档困难

---

## 5. 数据类型选择指南

### 5.1 数值类型
| 场景                     | MySQL 类型       | PostgreSQL 类型    | 达梦类型          |
|-------------------------|------------------|--------------------|-------------------|
| 主键、ID                 | BIGINT           | BIGINT / BIGSERIAL | BIGINT            |
| 金额（精确）              | DECIMAL(18,2)    | NUMERIC(18,2)      | DECIMAL(18,2)     |
| 年龄、数量（小整数）       | INT / TINYINT    | INT / SMALLINT     | INT / TINYINT     |
| 百分比                   | DECIMAL(5,2)     | NUMERIC(5,2)       | DECIMAL(5,2)      |
| 状态标记                 | TINYINT          | SMALLINT           | TINYINT           |

### 5.2 字符串类型
| 场景                     | MySQL 类型       | 说明                           |
|-------------------------|------------------|--------------------------------|
| 定长编码（如身份证）       | CHAR(18)         | 固定长度，空格不敏感            |
| 用户名、标题（短文本）     | VARCHAR(64)      | 按需指定长度，不超过 255         |
| 描述、备注（中文本）       | VARCHAR(500)     | 按需指定                       |
| 长文本、富文本             | TEXT / MEDIUMTEXT | 不适合建索引                   |
| JSON 数据                | JSON / TEXT      | MySQL 5.7+ 优先用 JSON 类型     |

```sql
-- 推荐：精确控制长度
username VARCHAR(64) NOT NULL COMMENT '用户名'
email VARCHAR(128) DEFAULT NULL COMMENT '邮箱'
remark VARCHAR(500) DEFAULT NULL COMMENT '备注'

-- 禁止：无限制或过度分配
name VARCHAR(255) DEFAULT NULL  -- 不精确
description TEXT                -- 应评估是否真需要 TEXT
```

### 5.3 日期时间类型
| 场景         | MySQL 类型       | 说明                            |
|-------------|------------------|---------------------------------|
| 业务时间     | DATETIME         | 精确到秒，推荐默认值 CURRENT_TIMESTAMP |
| 高精度时间   | DATETIME(3)      | 精确到毫秒                      |
| 仅日期       | DATE             | 如生日、到期日                   |
| 时间戳       | BIGINT           | 仅与其他系统对接时使用           |

```sql
-- 推荐
create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间'
update_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间'

-- 禁止：使用 VARCHAR 存储日期
create_time VARCHAR(20)  -- 无法使用日期函数
```

---

## 6. SQL 注入防护

### 6.1 参数化查询（必须遵守）
所有 SQL 必须使用参数化查询，严禁字符串拼接用户输入。

```java
// 禁止：字符串拼接
String sql = "SELECT * FROM sys_user WHERE username = '" + username + "'";

// 推荐：MyBatis 参数化
@Select("SELECT id, username, email FROM sys_user WHERE username = #{username}")
SysUser selectByUsername(@Param("username") String username);
```

### 6.2 动态排序/分组字段校验
当需要动态 ORDER BY 或 GROUP BY 时，必须在应用层白名单校验：

```java
private static final Set<String> ALLOWED_SORT_COLUMNS = Set.of(
    "id", "username", "create_time", "update_time"
);

public List<SysUser> listByOrder(String orderColumn, String direction) {
    if (orderColumn == null || !ALLOWED_SORT_COLUMNS.contains(orderColumn)) {
        throw new IllegalArgumentException("Invalid sort column: " + orderColumn);
    }
    if (!"ASC".equalsIgnoreCase(direction) && !"DESC".equalsIgnoreCase(direction)) {
        throw new IllegalArgumentException("Invalid sort direction: " + direction);
    }
    return mapper.listByOrder(orderColumn, direction.toUpperCase());
}
```

### 6.3 LIKE 查询防护
```sql
-- MyBatis 中正确转义 LIKE
SELECT id, username FROM sys_user
WHERE username LIKE CONCAT('%', #{keyword}, '%')
-- 需要对 keyword 中的 % 和 _ 进行转义
```

---

## 7. CTE 与窗口函数

### 7.1 CTE（公共表表达式）
CTE 用于简化复杂查询，提高可读性；递归 CTE 用于树形结构查询。

```sql
-- 非递归 CTE：部门用户统计
WITH dept_user_count AS (
    SELECT
        dept_id,
        COUNT(*) AS user_count
    FROM sys_user
    WHERE deleted = 0
    GROUP BY dept_id
)
SELECT
    d.id,
    d.dept_name,
    d.parent_id,
    COALESCE(duc.user_count, 0) AS user_count
FROM sys_dept d
LEFT JOIN dept_user_count duc ON d.id = duc.dept_id
ORDER BY d.parent_id, d.sort_order;
```

```sql
-- 递归 CTE：查询部门树（MySQL 8.0+ / PostgreSQL / 达梦）
WITH RECURSIVE dept_tree AS (
    -- 锚点：根部门
    SELECT id, dept_name, parent_id, 0 AS level, CAST(dept_name AS CHAR(500)) AS path
    FROM sys_dept
    WHERE parent_id = 0 AND deleted = 0

    UNION ALL

    -- 递归：子部门
    SELECT d.id, d.dept_name, d.parent_id, dt.level + 1,
           CONCAT(dt.path, ' > ', d.dept_name)
    FROM sys_dept d
    INNER JOIN dept_tree dt ON d.parent_id = dt.id
    WHERE d.deleted = 0
)
SELECT * FROM dept_tree ORDER BY path;
```

### 7.2 窗口函数
窗口函数用于排名、行号、累计值等分析场景，避免自连接或子查询。

```sql
-- 行号排名：各部门用户按创建时间排序
SELECT
    id,
    username,
    dept_id,
    create_time,
    ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY create_time DESC) AS rn
FROM sys_user
WHERE deleted = 0;

-- 聚合窗口：订单累计金额
SELECT
    order_no,
    user_id,
    amount,
    SUM(amount) OVER (PARTITION BY user_id ORDER BY create_time) AS cumulative_amount,
    RANK() OVER (PARTITION BY user_id ORDER BY amount DESC) AS amount_rank
FROM biz_order
WHERE deleted = 0;

-- LAG/LEAD：前后行对比
SELECT
    order_no,
    amount,
    LAG(amount, 1, 0) OVER (ORDER BY create_time) AS prev_amount,
    amount - LAG(amount, 1, 0) OVER (ORDER BY create_time) AS amount_diff
FROM biz_order
WHERE user_id = #{userId};
```

---

## 8. EXPLAIN 与查询优化

### 8.1 开发阶段必须执行 EXPLAIN
所有涉及多表 JOIN 或大数据量查询的 SQL，开发阶段必须使用 EXPLAIN 分析执行计划。

```sql
-- MySQL
EXPLAIN SELECT * FROM ...

-- 详细分析
EXPLAIN ANALYZE SELECT * FROM ...

-- PostgreSQL
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM ...

-- 达梦
EXPLAIN SELECT * FROM ...
```

### 8.2 EXPLAIN 关注指标
| 指标          | 期望值        | 问题信号               |
|--------------|--------------|------------------------|
| type         | const/eq_ref | ALL（全表扫描）        |
| key          | 有值          | NULL（未使用索引）      |
| rows         | 越小越好      | 接近全表行数           |
| Extra        | Using index  | Using filesort/temporary |
| filtered     | 越高越好      | 低于 10%               |

### 8.3 常见优化手段
```sql
-- 1. 避免在 WHERE 中对索引列使用函数
-- 禁止：DATE(create_time) = '2024-01-01'
-- 推荐：范围查询
SELECT * FROM sys_user
WHERE create_time >= '2024-01-01 00:00:00'
  AND create_time < '2024-01-02 00:00:00';

-- 2. 避免前导模糊查询
-- 禁止：LIKE '%keyword%'
-- 推荐：全文索引或 Elasticsearch
-- 如必须使用，确保前缀有具体值：LIKE 'keyword%'

-- 3. JOIN 关联字段类型必须一致
-- 禁止：t1.user_id VARCHAR(32) JOIN t2.user_id INT
-- 推荐：统一使用 BIGINT

-- 4. 大表分页优化
-- 禁止：LIMIT 100000, 20
-- 推荐：基于主键的延迟关联
SELECT u.* FROM sys_user u
INNER JOIN (
    SELECT id FROM sys_user
    WHERE deleted = 0
    ORDER BY id
    LIMIT 100000, 20
) tmp ON u.id = tmp.id;

-- 5. IN 列表不宜过长
-- 禁止：WHERE id IN (1,2,3,...,9999)
-- 推荐：分批查询或使用临时表 JOIN
```

---

## 9. 批量 DML 操作

### 9.1 批量插入
```sql
-- 推荐：单条 INSERT 多行（每批不超过 500 条）
INSERT INTO sys_log (user_id, action, target, create_time) VALUES
(1, 'LOGIN', '192.168.1.1', NOW()),
(2, 'LOGOUT', '192.168.1.2', NOW()),
(3, 'UPDATE_PROFILE', '192.168.1.3', NOW());
```

```java
// MyBatis-Plus 批量插入
userService.saveBatch(userList, 500);  // 每批 500 条
```

### 9.2 批量更新
```sql
-- CASE WHEN 批量更新
UPDATE sys_dict_data
SET sort_order = CASE id
    WHEN 1 THEN 10
    WHEN 2 THEN 20
    WHEN 3 THEN 30
END
WHERE id IN (1, 2, 3);

-- 大批量更新分批执行
UPDATE sys_user SET status = 0 WHERE dept_id = #{deptId} LIMIT 1000;
-- 循环执行直到 affected rows = 0
```

### 9.3 批量删除
```sql
-- 逻辑删除
UPDATE sys_user SET deleted = 1, update_time = NOW()
WHERE dept_id = #{deptId} AND deleted = 0;

-- 物理删除必须分批，防止长事务和锁表
DELETE FROM sys_log
WHERE create_time < #{expireDate}
LIMIT 1000;
```

---

## 10. 事务管理

### 10.1 事务隔离级别选择
| 场景               | 推荐级别              | 说明                          |
|--------------------|----------------------|-------------------------------|
| 一般业务            | READ COMMITTED       | Oracle/达梦默认，MySQL 建议设置 |
| 金融、库存扣减       | REPEATABLE READ      | MySQL 默认，防止幻读           |
| 报表、数据导出       | READ UNCOMMITTED     | 谨慎使用                      |

### 10.2 事务使用规范
```java
// 声明式事务（推荐）
@Transactional(rollbackFor = Exception.class, propagation = Propagation.REQUIRED)
public void createOrder(OrderDTO dto) {
    orderMapper.insert(order);
    orderItemMapper.batchInsert(order.getItems());
    inventoryService.deduct(dto.getItems());
}

// 编程式事务（复杂场景）
transactionTemplate.executeWithoutResult(status -> {
    try {
        orderMapper.insert(order);
        inventoryService.deduct(dto.getItems());
    } catch (Exception e) {
        status.setRollbackOnly();
        throw e;
    }
});
```

### 10.3 事务要点
- 事务方法必须指定 `rollbackFor = Exception.class`（默认仅回滚 RuntimeException）
- 避免在事务中执行 RPC 调用、文件操作、发送消息等耗时操作
- 事务方法尽量简短，控制在秒级
- 避免嵌套事务和事务传播混乱
- 事务内不要捕获异常后吞掉

---

## 11. 存储过程与函数规范

### 11.1 使用原则
- **慎用存储过程**：优先在应用层实现业务逻辑
- 适合场景：复杂报表、数据清洗、定时批处理
- 禁止场景：高频 OLTP 场景的业务逻辑

### 11.2 编写规范
```sql
-- MySQL 存储过程示例
DELIMITER //

CREATE PROCEDURE sp_generate_report(
    IN p_start_date DATE,
    IN p_end_date DATE,
    IN p_dept_id BIGINT
)
COMMENT '生成部门统计数据报表'
BEGIN
    DECLARE v_total_users INT DEFAULT 0;
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        -- 记录错误日志
        INSERT INTO sys_error_log (proc_name, error_msg, create_time)
        VALUES ('sp_generate_report', '执行失败', NOW());
    END;

    START TRANSACTION;

    -- 业务逻辑
    SELECT COUNT(*) INTO v_total_users
    FROM sys_user
    WHERE dept_id = p_dept_id
      AND deleted = 0
      AND create_time BETWEEN p_start_date AND p_end_date;

    -- 插入报表
    INSERT INTO biz_report (dept_id, total_users, report_date)
    VALUES (p_dept_id, v_total_users, CURDATE())
    ON DUPLICATE KEY UPDATE total_users = v_total_users;

    COMMIT;
END //

DELIMITER ;
```

### 11.3 存储过程命名规范
- 前缀 `sp_` 表示存储过程，`fn_` 表示函数
- 名称使用小写 + 下划线：`sp_calculate_salary`
- 参数前缀：`p_` 输入参数，`o_` 输出参数，`io_` 输入输出参数
- 局部变量前缀：`v_`

---

## 12. 其他重要规范

### 12.1 COUNT 使用规范
```sql
-- 统计所有行（含 NULL）
SELECT COUNT(*) FROM sys_user WHERE dept_id = 1;

-- 统计某列非 NULL 行
SELECT COUNT(email) FROM sys_user WHERE dept_id = 1;

-- 推荐：使用 COUNT(*) ，优化器会自动选择最优索引
```

### 12.2 NULL 值处理
- 所有字段尽量设置 NOT NULL 并提供 DEFAULT 值
- 字符串类型统一用 DEFAULT '' 而非 DEFAULT NULL
- NULL 比较必须使用 `IS NULL` / `IS NOT NULL`，不能使用 `= NULL`

### 12.3 字符集统一
- MySQL：所有表和库统一使用 `utf8mb4` 字符集，`utf8mb4_general_ci` 排序规则
- 连接字符串必须指定 `characterEncoding=utf-8&useUnicode=true`

### 12.4 避免使用数据库特有语法
- 编写 SQL 时尽量使用标准 SQL 语法
- 使用 ORM 框架（MyBatis）以屏蔽数据库差异
- 如需使用特有语法，应在代码注释中标注数据库类型
