# 达梦数据库（DM）使用规范

## 1. 达梦数据库概述

### 1.1 版本信息
| 版本          | 说明                           |
|--------------|--------------------------------|
| DM8          | 当前主流版本，对标 Oracle 12c   |
| DM8.1        | 增强版本，性能优化 + 新特性     |

### 1.2 核心特性
- 完全自主知识产权的关系型数据库
- 高度兼容 Oracle 语法（PL/SQL、包、存储过程等）
- 支持 ANSI SQL 标准
- 支持分布式集群（DSC）、主备集群（DataWatch）
- 支持行列混合存储（HUGE 表）

### 1.3 适用场景
- 央企/国企信创项目
- 政府、金融、能源等关键行业
- 需要国产化替代 Oracle/MySQL 的系统

---

## 2. 环境搭建与连接配置

### 2.1 JDBC 驱动
```xml
<!-- Maven 依赖：达梦 JDBC 驱动需要手动安装到本地仓库 -->
<!-- 驱动位于 DM 安装目录下的 drivers/jdbc/ -->
<dependency>
    <groupId>com.dameng</groupId>
    <artifactId>DmJdbcDriver18</artifactId>
    <version>8.1.2.192</version>
</dependency>

<!-- 安装到本地仓库 -->
<!-- mvn install:install-file -Dfile=DmJdbcDriver18.jar \
     -DgroupId=com.dameng -DartifactId=DmJdbcDriver18 \
     -Dversion=8.1.2.192 -Dpackaging=jar -->
```

### 2.2 Spring Boot 配置
```yaml
# application-dm.yml（达梦环境配置）
spring:
  datasource:
    driver-class-name: dm.jdbc.driver.DmDriver
    url: jdbc:dm://192.168.1.100:5236/MYAPP?schema=MYAPP&compatibleMode=oracle&useUnicode=true&characterEncoding=utf-8
    username: ${DM_USERNAME:MYAPP}
    password: ${DM_PASSWORD}

    # 达梦 Druid 连接池配置（推荐）
    druid:
      initial-size: 5
      min-idle: 5
      max-active: 20
      max-wait: 60000
      validation-query: SELECT 1 FROM DUAL
      test-on-borrow: false
      test-while-idle: true
      time-between-eviction-runs-millis: 60000

  # JPA / Hibernate 配置（如使用）
  jpa:
    database-platform: org.hibernate.dialect.DmDialect
    show-sql: false
    hibernate:
      ddl-auto: none  # 生产环境禁用自动建表

# MyBatis-Plus 达梦配置
mybatis-plus:
  global-config:
    db-config:
      db-type: dm    # 数据库类型设置为达梦
  configuration:
    log-impl: org.apache.ibatis.logging.slf4j.Slf4jImpl

# Liquibase 达梦配置（如使用）
spring:
  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog-master-dm.yaml
```

### 2.3 达梦 Dialect（Hibernate 扩展）
```java
// 如使用 Hibernate 需注册达梦方言
public class DmDialect extends Oracle12cDialect {

    public DmDialect() {
        super();
        registerColumnType(Types.VARCHAR, "VARCHAR2($l)");
        registerColumnType(Types.CLOB, "CLOB");
    }
}
```

---

## 3. 数据类型映射

### 3.1 达梦 vs MySQL vs Oracle 类型对照
| 达梦类型            | MySQL 类型       | Oracle 类型      | 说明                      |
|--------------------|------------------|------------------|---------------------------|
| INT / INTEGER      | INT              | NUMBER(10)       | 32 位整数                  |
| BIGINT             | BIGINT           | NUMBER(19)       | 64 位整数                  |
| TINYINT            | TINYINT          | NUMBER(3)        | 8 位整数 (-128 ~ 127)      |
| DECIMAL(p,s)       | DECIMAL(p,s)     | NUMBER(p,s)      | 精确数值                   |
| DOUBLE / FLOAT     | DOUBLE           | FLOAT            | 浮点数                     |
| VARCHAR(n)         | VARCHAR(n)       | VARCHAR2(n)      | 可变长度字符串 (最大 8188)  |
| VARCHAR2(n)        | —                | VARCHAR2(n)      | Oracle 兼容可变长字符串     |
| CHAR(n)            | CHAR(n)          | CHAR(n)          | 定长字符串                 |
| TEXT / CLOB        | TEXT / LONGTEXT  | CLOB             | 大文本 (最大 2G)           |
| BLOB               | BLOB / LONGBLOB  | BLOB             | 二进制大对象               |
| DATE               | DATETIME         | DATE             | 日期时间（精确到秒）        |
| TIME               | TIME             | —                | 时间                      |
| TIMESTAMP          | TIMESTAMP        | TIMESTAMP        | 时间戳（精确到毫秒默认6位） |
| DATETIME           | DATETIME         | —                | MySQL 兼容日期时间         |
| BIT                | —                | —                | 位类型                     |
| BOOLEAN            | —                | —                | 布尔（PL/SQL 中可用）       |
| JSON               | JSON             | —                | JSON 类型（DM8.1+）        |

### 3.2 推荐的类型映射策略
```sql
-- MySQL 建表
CREATE TABLE sys_user (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
    username VARCHAR(64) NOT NULL COMMENT '用户名',
    age TINYINT DEFAULT NULL COMMENT '年龄',
    amount DECIMAL(18,2) NOT NULL COMMENT '金额',
    content TEXT COMMENT '内容',
    create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    deleted TINYINT NOT NULL DEFAULT 0 COMMENT '逻辑删除 0-正常 1-已删除',
    PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 达梦等价建表
CREATE TABLE sys_user (
    id BIGINT IDENTITY(1,1) NOT NULL,         -- 自增列（IDENTITY）
    username VARCHAR(64) NOT NULL,             -- 直接兼容
    age TINYINT,                               -- 直接兼容
    amount DECIMAL(18,2) NOT NULL,             -- 直接兼容
    content TEXT,                              -- 直接兼容
    create_time TIMESTAMP DEFAULT SYSDATE,     -- 默认系统时间
    deleted TINYINT DEFAULT 0 NOT NULL,        -- 直接兼容
    PRIMARY KEY (id)
);

-- 注释语法（达梦使用 COMMENT ON）
COMMENT ON TABLE sys_user IS '系统用户表';
COMMENT ON COLUMN sys_user.id IS '主键ID';
COMMENT ON COLUMN sys_user.username IS '用户名';
COMMENT ON COLUMN sys_user.create_time IS '创建时间';
```

---

## 4. 达梦与 MySQL 的关键差异

### 4.1 自增主键
```sql
-- MySQL 方式
id BIGINT NOT NULL AUTO_INCREMENT

-- 达梦方式 1：IDENTITY（推荐）
id BIGINT IDENTITY(1,1) NOT NULL

-- 达梦方式 2：序列 + 触发器（Oracle 兼容方式）
CREATE SEQUENCE seq_sys_user START WITH 1 INCREMENT BY 1;

CREATE OR REPLACE TRIGGER trg_sys_user_id
BEFORE INSERT ON sys_user
FOR EACH ROW
BEGIN
    IF :NEW.id IS NULL THEN
        SELECT seq_sys_user.NEXTVAL INTO :NEW.id FROM DUAL;
    END IF;
END;
```

### 4.2 获取自增主键值
```sql
-- MySQL
SELECT LAST_INSERT_ID();

-- 达梦（IDENTITY 方式）
SELECT IDENT_CURRENT('sys_user');

-- 达梦（序列方式）
SELECT seq_sys_user.CURRVAL FROM DUAL;
```

### 4.3 字符串连接
```sql
-- MySQL
SELECT CONCAT('Hello', ' ', 'World');
SELECT CONCAT_WS(',', 'a', 'b', 'c');

-- 达梦（Oracle 兼容方式）
SELECT 'Hello' || ' ' || 'World' FROM DUAL;
SELECT WM_CONCAT(column_name) FROM table_name;  -- 行转列

-- 达梦 MySQL 兼容模式
SELECT CONCAT('Hello', ' ', 'World');
SELECT CONCAT_WS(',', 'a', 'b', 'c');
```

### 4.4 LIMIT 分页
```sql
-- MySQL
SELECT * FROM sys_user LIMIT 10 OFFSET 20;

-- 达梦（Oracle 兼容方式）
SELECT * FROM (
    SELECT t.*, ROWNUM rn FROM sys_user t WHERE ROWNUM <= 30
) WHERE rn > 20;

-- 达梦（MySQL 兼容模式）
SELECT * FROM sys_user LIMIT 10 OFFSET 20;

-- 达梦（推荐，使用窗口函数）
SELECT * FROM (
    SELECT t.*, ROW_NUMBER() OVER (ORDER BY id) rn FROM sys_user t
) WHERE rn BETWEEN 21 AND 30;
```

### 4.5 日期函数差异
```sql
-- MySQL
SELECT NOW();                              -- 当前日期时间
SELECT CURDATE();                          -- 当前日期
SELECT DATE_FORMAT(date_col, '%Y-%m-%d');  -- 格式化
SELECT DATEDIFF(date1, date2);             -- 日期间隔天数

-- 达梦
SELECT SYSDATE FROM DUAL;                  -- 当前日期时间
SELECT CURRENT_DATE FROM DUAL;             -- 当前日期
SELECT TO_CHAR(date_col, 'YYYY-MM-DD');    -- 格式化
SELECT date1 - date2 FROM DUAL;            -- 日期间隔天数（直接相减）

-- 达梦 MySQL 兼容模式
SELECT NOW();
SELECT CURDATE();
SELECT DATE_FORMAT(date_col, '%Y-%m-%d');
SELECT DATEDIFF(date1, date2);
```

### 4.6 字符串函数差异
```sql
-- MySQL
SELECT SUBSTRING('hello', 2, 3);          -- 结果: 'ell'
SELECT LOCATE('ll', 'hello');             -- 查找位置
SELECT GROUP_CONCAT(col SEPARATOR ',');   -- 分组拼接

-- 达梦（Oracle 兼容方式）
SELECT SUBSTR('hello', 2, 3) FROM DUAL;   -- 结果: 'ell'
SELECT INSTR('hello', 'll') FROM DUAL;    -- 查找位置
SELECT WM_CONCAT(col) FROM table_name;    -- 分组拼接（需排序）

-- 达梦（DM8.1+ 支持 LISTAGG）
SELECT LISTAGG(col, ',') WITHIN GROUP (ORDER BY col) FROM table_name;
```

### 4.7 IF 函数差异
```sql
-- MySQL
SELECT IF(status = 1, '启用', '禁用') AS status_name FROM sys_user;
SELECT IFNULL(phone, '未填写') FROM sys_user;

-- 达梦（Oracle 兼容方式）
SELECT CASE WHEN status = 1 THEN '启用' ELSE '禁用' END AS status_name FROM sys_user;
SELECT NVL(phone, '未填写') FROM sys_user;

-- 达梦（DM8.1+ 支持 DECODE）
SELECT DECODE(status, 1, '启用', 0, '禁用', '未知') AS status_name FROM sys_user;
```

---

## 5. Schema 管理

### 5.1 达梦 Schema 概念
- 达梦中 Schema（模式）等同于 MySQL 的 Database
- 一个用户默认拥有一个同名 Schema
- 跨 Schema 访问使用 `SCHEMA_NAME.TABLE_NAME`

```sql
-- 创建用户（同时创建同名 Schema）
CREATE USER myapp IDENTIFIED BY "MyApp@2024"
DEFAULT TABLESPACE main_ts
DEFAULT INDEX TABLESPACE index_ts;

-- 授权
GRANT DBA TO myapp;  -- 开发环境可用，生产需精细授权
GRANT CREATE TABLE, CREATE VIEW, CREATE PROCEDURE TO myapp;

-- 切换 Schema
SET SCHEMA myapp;

-- 跨 Schema 查询
SELECT * FROM myapp.sys_user;
```

### 5.2 表空间管理
```sql
-- 创建表空间
CREATE TABLESPACE main_ts
DATAFILE '/data/dm8/data/main_ts01.dbf' SIZE 1024M
AUTOEXTEND ON NEXT 256M MAXSIZE 10240M;

-- 指定表空间建表
CREATE TABLE sys_user (
    id BIGINT IDENTITY(1,1) NOT NULL,
    username VARCHAR(64) NOT NULL,
    PRIMARY KEY (id)
) STORAGE (ON main_ts);
```

---

## 6. 索引策略差异

### 6.1 达梦索引类型
```sql
-- B-tree 索引（默认，最常用）
CREATE INDEX idx_username ON sys_user(username);

-- 唯一索引
CREATE UNIQUE INDEX uk_email ON sys_user(email);

-- 位图索引（低基数列，如性别、状态）
CREATE BITMAP INDEX bmi_status ON sys_user(status);

-- 全文索引（CONTEXT 索引）
CREATE CONTEXT INDEX ctx_content ON sys_log(response_body);

-- 函数索引
CREATE INDEX idx_lower_username ON sys_user(LOWER(username));

-- 复合索引
CREATE INDEX idx_dept_status_time ON sys_user(dept_id, status, create_time);
```

### 6.2 达梦索引注意事项
- 达梦索引存储在独立的表空间中
- 大表创建索引时使用 `ONLINE` 选项避免锁表
- 定期重建索引（`ALTER INDEX idx_name REBUILD`）
- 位图索引不适合频繁更新的列

---

## 7. SQL 语法兼容模式

### 7.1 启动兼容模式
```sql
-- 数据库初始化参数：COMPATIBLE_MODE
-- 0 = 不兼容（默认）
-- 1 = 兼容 SQL92
-- 2 = 兼容 Oracle
-- 3 = 兼容 SQL Server
-- 4 = 兼容 MySQL

-- 查看当前兼容模式
SELECT PARA_NAME, PARA_VALUE FROM V$DM_INI WHERE PARA_NAME = 'COMPATIBLE_MODE';
```

```yaml
# JDBC URL 中指定兼容模式（推荐 Oracle 兼容模式）
spring:
  datasource:
    url: jdbc:dm://192.168.1.100:5236/MYAPP?schema=MYAPP&compatibleMode=oracle
```

### 7.2 兼容模式选择建议
| 原数据库    | 推荐达梦兼容模式 | 原因                          |
|------------|-----------------|-------------------------------|
| Oracle     | Oracle (2)      | 语法最接近，迁移成本最低        |
| MySQL      | MySQL (4)       | 保留 MySQL 语法习惯            |
| SQL Server | SQL Server (3)  | 保留 T-SQL 语法习惯            |
| 新建项目    | Oracle (2)      | Oracle 兼容最成熟、社区最广     |

---

## 8. 性能优化

### 8.1 达梦特有优化参数
```sql
-- 1. 统计信息更新（必须定期执行）
-- 表统计
BEGIN
    DBMS_STATS.GATHER_TABLE_STATS(
        ownname => 'MYAPP',
        tabname => 'SYS_USER',
        estimate_percent => 30,
        cascade => TRUE
    );
END;

-- Schema 级统计
BEGIN
    DBMS_STATS.GATHER_SCHEMA_STATS(
        ownname => 'MYAPP',
        estimate_percent => 30,
        cascade => TRUE
    );
END;

-- 2. HINT 提示（达梦支持 Oracle 风格 HINT）
SELECT /*+ INDEX(u idx_dept_status) */
    u.id, u.username
FROM sys_user u
WHERE u.dept_id = 1 AND u.status = 1;

-- 3. 并行查询
SELECT /*+ PARALLEL(t, 4) */
    COUNT(*) FROM sys_user t;

-- 4. 查看执行计划
EXPLAIN SELECT * FROM sys_user WHERE username = 'admin';
-- 详细执行计划
EXPLAIN ALL SELECT * FROM sys_user WHERE username = 'admin';
```

### 8.2 连接池优化
```yaml
spring:
  datasource:
    druid:
      # 连接池大小
      initial-size: 10
      min-idle: 10
      max-active: 50
      max-wait: 30000

      # 连接验证（达梦使用 DUAL 表）
      validation-query: SELECT 1 FROM DUAL
      validation-query-timeout: 5
      test-on-borrow: true
      test-while-idle: true
      test-on-return: false

      # 空闲连接回收
      time-between-eviction-runs-millis: 60000
      min-evictable-idle-time-millis: 300000
      max-evictable-idle-time-millis: 900000

      # 连接泄漏检测
      remove-abandoned: true
      remove-abandoned-timeout: 1800
      log-abandoned: true
```

### 8.3 SQL 优化建议（达梦专属）
```sql
-- 1. 避免全表扫描：确保 WHERE 条件使用索引
-- 2. 避免在索引列上使用函数
-- 禁止：
SELECT * FROM sys_user WHERE LOWER(username) = 'admin';
-- 推荐：建函数索引
CREATE INDEX idx_lower_username ON sys_user(LOWER(username));

-- 3. 大数据量分批处理
-- 使用 ROWNUM 伪列分批
DECLARE
    v_batch_size INT := 1000;
    v_total_processed INT := 0;
BEGIN
    LOOP
        UPDATE sys_user SET status = 0
        WHERE status = 1 AND ROWNUM <= v_batch_size;

        v_total_processed := v_total_processed + SQL%ROWCOUNT;
        COMMIT;
        EXIT WHEN SQL%ROWCOUNT < v_batch_size;
    END LOOP;
END;

-- 4. 绑定变量（防止硬解析）
-- MyBatis 中 #{param} 自动使用绑定变量 ✅
-- ${param} 字符串拼接，产生硬解析 ❌

-- 5. 分析慢 SQL
-- 查询近期最耗时的 SQL
SELECT
    SQL_TEXT,
    EXECUTIONS,
    AVG_ELAPSED_TIME,
    ELAPSED_TIME,
    PARSE_CALLS
FROM V$SQL_STATS
WHERE EXECUTIONS > 0
ORDER BY AVG_ELAPSED_TIME DESC
FETCH FIRST 20 ROWS ONLY;
```

---

## 9. MySQL 迁移到达梦的注意事项

### 9.1 迁移清单
| 检查项               | MySQL 写法                        | 达梦写法                          |
|---------------------|-----------------------------------|-----------------------------------|
| 反引号               | \`table\`                         | 去掉或使用双引号 "table"           |
| AUTO_INCREMENT      | AUTO_INCREMENT                    | IDENTITY(1,1)                     |
| ENGINE=InnoDB       | 必须指定                           | 不需要，去掉                       |
| CHARSET=utf8mb4     | 必须指定                           | 不需要，去掉                       |
| CURRENT_TIMESTAMP   | 可用                              | 可用，或使用 SYSDATE              |
| ON UPDATE CURR...   | 支持                              | 不支持，用触发器代替               |
| TINYINT(1) 布尔     | 支持                              | 使用 TINYINT 或 BIT               |
| ENUM 类型            | 支持                              | 不支持，用 VARCHAR + CHECK 约束    |
| TEXT COMMENT 'xxx'  | 行内注释                          | COMMENT ON 单独语句               |
| LIMIT m,n           | 支持                              | Oracle 模式不支持，用 ROWNUM       |
| REPLACE INTO        | 支持                              | 用 MERGE INTO 代替                |
| INSERT IGNORE       | 支持                              | 用 MERGE INTO 或 PL/SQL 异常处理  |
| ON DUPLICATE KEY    | 支持                              | 用 MERGE INTO 代替                |
| GROUP_CONCAT        | 支持                              | 用 WM_CONCAT 或 LISTAGG          |

### 9.2 不支持的 MySQL 语法
```sql
-- MySQL 才支持，达梦需改写：

-- 1. REPLACE INTO → MERGE INTO
-- MySQL:
REPLACE INTO sys_user (id, username) VALUES (1, 'admin');

-- 达梦:
MERGE INTO sys_user t
USING (SELECT 1 AS id, 'admin' AS username FROM DUAL) s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.username = s.username
WHEN NOT MATCHED THEN INSERT (id, username) VALUES (s.id, s.username);

-- 2. ON DUPLICATE KEY UPDATE → MERGE INTO
-- MySQL:
INSERT INTO sys_user (id, username) VALUES (1, 'admin')
ON DUPLICATE KEY UPDATE username = 'admin';

-- 达梦：同上 MERGE INTO

-- 3. UPDATE ... JOIN → MERGE INTO
-- MySQL:
UPDATE sys_user u
JOIN sys_dept d ON u.dept_id = d.id
SET u.dept_name = d.dept_name;

-- 达梦:
MERGE INTO sys_user u
USING sys_dept d ON (u.dept_id = d.id)
WHEN MATCHED THEN UPDATE SET u.dept_name = d.dept_name;
```

### 9.3 达梦替代触发器（ON UPDATE CURRENT_TIMESTAMP）
```sql
-- MySQL: update_time 自动更新
update_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP

-- 达梦替代：自动更新触发器
CREATE OR REPLACE TRIGGER trg_sys_user_update
BEFORE UPDATE ON sys_user
FOR EACH ROW
BEGIN
    :NEW.update_time := SYSDATE;
END;
```

---

## 10. 常见问题与解决方案

### 10.1 关键字冲突
达梦有更多保留关键字（如 `TYPE`、`STATE`、`COMMENT`、`LEVEL` 等），建议所有表名和列名都用双引号包裹，或通过 MyBatis 配置自动处理。

```java
// MyBatis 列名自动加双引号
@TableName(value = "\"sys_user\"")
public class SysUser {
    @TableId(value = "\"id\"")
    private Long id;

    @TableField(value = "\"username\"")
    private String username;
}
```

### 10.2 大小写敏感
- 达梦默认大小写敏感
- 不加引号的标识符自动转大写
- 建议：表名和列名全部使用大写，或在初始化时设置 `CALC_AS_DECIMAL=0`

```sql
-- 查看大小写敏感状态
SELECT PARA_NAME, PARA_VALUE FROM V$DM_INI WHERE PARA_NAME = 'CASE_SENSITIVE';
```

### 10.3 连接数问题
```sql
-- 查看当前连接数
SELECT COUNT(*) FROM V$SESSIONS;

-- 查看最大连接数
SELECT PARA_NAME, PARA_VALUE FROM V$DM_INI WHERE PARA_NAME = 'MAX_SESSIONS';

-- 增加最大连接数（需重启）
ALTER SYSTEM SET 'MAX_SESSIONS' = 2000;
```

### 10.4 日志文件管理
```sql
-- 查看归档日志
SELECT * FROM V$ARCH_FILE;

-- 清理归档日志（生产需谨慎）
-- dmrman 工具清理
-- dmrman> BACKUP DATABASE '/data/dm8/data/DB_NAME/dm.ini' DELETE ARCHIVELOG;
```

### 10.5 备份恢复
```bash
# 全量备份
dmdimp USERID=myapp/MyApp@2024@192.168.1.100:5236 \
       FILE=full_backup.dmp LOG=backup.log FULL=Y

# 恢复
dmimp USERID=myapp/MyApp@2024@192.168.1.100:5236 \
      FILE=full_backup.dmp LOG=restore.log FULL=Y
```
