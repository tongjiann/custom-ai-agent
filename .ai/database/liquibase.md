# Liquibase 数据库版本管理规范

## 1. 概述与约定

### 1.1 为什么使用 Liquibase
- 数据库变更可追溯、可版本化
- 支持多环境一致性部署（开发、测试、生产）
- 支持自动生成回滚脚本
- 与 CI/CD 流程无缝集成
- 支持多种格式（SQL、XML、YAML、JSON）

### 1.2 推荐格式
**优先使用 SQL 格式**，原因：
- 团队成员对 SQL 更熟悉，无需学习 XML 语法
- 可直接在数据库工具中测试
- 适合复杂 DDL 和 DML 操作
- 支持数据库特有语法

```yaml
# application.yml
spring:
  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog-master.yaml
    default-schema: public
    drop-first: false  # 生产环境严禁开启
```

---

## 2. Changelog 目录结构

### 2.1 推荐目录组织
```
src/main/resources/db/
├── changelog/
│   ├── db.changelog-master.yaml          # 主入口（推荐 YAML，易读）
│   ├── release-1.0.0/
│   │   ├── 20240101-init-schema.sql      # 初始化表结构
│   │   ├── 20240105-add-sys-config.sql   # 新增系统配置表
│   │   └── 20240110-seed-sys-dict.sql    # 初始数据
│   ├── release-1.1.0/
│   │   ├── 20240201-alter-user-add-phone.sql
│   │   └── 20240205-create-biz-order.sql
│   └── release-1.2.0/
│       ├── 20240301-add-index-order.sql
│       └── 20240305-migrate-user-data.sql
```

### 2.2 主 Changelog（YAML 格式）
```yaml
databaseChangeLog:
  # 1.0.0 版本
  - include:
      file: db/changelog/release-1.0.0/20240101-init-schema.sql
      relativeToChangelogFile: false
  - include:
      file: db/changelog/release-1.0.0/20240105-add-sys-config.sql
      relativeToChangelogFile: false
  - include:
      file: db/changelog/release-1.0.0/20240110-seed-sys-dict.sql
      relativeToChangelogFile: false

  # 1.1.0 版本
  - include:
      file: db/changelog/release-1.1.0/20240201-alter-user-add-phone.sql
      relativeToChangelogFile: false
  - include:
      file: db/changelog/release-1.1.0/20240205-create-biz-order.sql
      relativeToChangelogFile: false

  # 1.2.0 版本
  - include:
      file: db/changelog/release-1.2.0/20240301-add-index-order.sql
      relativeToChangelogFile: false
  - include:
      file: db/changelog/release-1.2.0/20240305-migrate-user-data.sql
      relativeToChangelogFile: false
```

---

## 3. ChangeSet 命名与 ID 规范

### 3.1 ID 命名格式
```
格式：日期-序号-简短描述
示例：20240101-001-init-sys-user-table
     20240105-002-add-user-phone-column
     20240201-003-create-order-table
```

- `日期`：变更创建日期，格式 `YYYYMMDD`
- `序号`：同一天内的序号，格式 `001 ~ 999`
- `描述`：简短英文描述，用连字符分隔

### 3.2 SQL 格式 ChangeSet
```sql
-- liquibase formatted sql

-- changeset zhangsan:20240101-001-init-sys-user-table
-- comment: 初始化系统用户表
CREATE TABLE sys_user (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
    username VARCHAR(64) NOT NULL COMMENT '用户名',
    password VARCHAR(256) NOT NULL COMMENT '密码（加密）',
    dept_id BIGINT NOT NULL DEFAULT 0 COMMENT '部门ID',
    email VARCHAR(128) DEFAULT NULL COMMENT '邮箱',
    phone VARCHAR(20) DEFAULT NULL COMMENT '手机号',
    status TINYINT NOT NULL DEFAULT 1 COMMENT '状态 0-禁用 1-启用',
    create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    create_by BIGINT DEFAULT NULL COMMENT '创建人ID',
    update_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    update_by BIGINT DEFAULT NULL COMMENT '更新人ID',
    deleted TINYINT NOT NULL DEFAULT 0 COMMENT '逻辑删除 0-正常 1-已删除',
    PRIMARY KEY (id),
    UNIQUE KEY uk_username (username)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='系统用户表';

-- rollback DROP TABLE IF EXISTS sys_user;


-- changeset zhangsan:20240101-002-init-sys-dept-table
-- comment: 初始化部门表
CREATE TABLE sys_dept (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
    parent_id BIGINT NOT NULL DEFAULT 0 COMMENT '父部门ID',
    dept_name VARCHAR(100) NOT NULL COMMENT '部门名称',
    sort_order INT NOT NULL DEFAULT 0 COMMENT '排序',
    leader VARCHAR(64) DEFAULT NULL COMMENT '负责人',
    phone VARCHAR(20) DEFAULT NULL COMMENT '联系电话',
    status TINYINT NOT NULL DEFAULT 1 COMMENT '状态',
    create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    create_by BIGINT DEFAULT NULL COMMENT '创建人ID',
    update_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    update_by BIGINT DEFAULT NULL COMMENT '更新人ID',
    deleted TINYINT NOT NULL DEFAULT 0 COMMENT '逻辑删除',
    PRIMARY KEY (id),
    KEY idx_parent_id (parent_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='部门表';

-- rollback DROP TABLE IF EXISTS sys_dept;
```

### 3.3 XML 格式 ChangeSet（备选格式）
```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
    xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
        http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-4.20.xsd">

    <changeSet id="20240201-001-alter-user-add-phone" author="zhangsan">
        <comment>用户表新增手机号字段</comment>
        <addColumn tableName="sys_user">
            <column name="phone" type="VARCHAR(20)" remarks="手机号"
                    afterColumn="email">
                <constraints nullable="true"/>
            </column>
        </addColumn>
        <rollback>
            <dropColumn tableName="sys_user" columnName="phone"/>
        </rollback>
    </changeSet>
</databaseChangeLog>
```

---

## 4. Preconditions 前置条件

### 4.1 常用 Preconditions
```sql
-- liquibase formatted sql

-- changeset zhangsan:20240201-001-add-phone-if-not-exists
-- precondition-sql-check expectedResult:0
-- SELECT COUNT(*) FROM information_schema.COLUMNS
-- WHERE TABLE_SCHEMA = DATABASE()
--   AND TABLE_NAME = 'sys_user'
--   AND COLUMN_NAME = 'phone'
-- comment: 如果 phone 列已存在则跳过
ALTER TABLE sys_user ADD COLUMN phone VARCHAR(20) DEFAULT NULL COMMENT '手机号' AFTER email;

-- rollback ALTER TABLE sys_user DROP COLUMN phone;
```

### 4.2 XML 格式 Preconditions
```xml
<changeSet id="20240201-002-create-biz-order" author="zhangsan">
    <preConditions onFail="MARK_RAN">
        <not>
            <tableExists tableName="biz_order"/>
        </not>
    </preConditions>
    <comment>创建订单表（如果不存在）</comment>
    <createTable tableName="biz_order" remarks="业务订单表">
        <column name="id" type="BIGINT" autoIncrement="true" remarks="主键ID">
            <constraints primaryKey="true" nullable="false"/>
        </column>
        <column name="order_no" type="VARCHAR(32)" remarks="订单号">
            <constraints nullable="false" unique="true"/>
        </column>
        <column name="user_id" type="BIGINT" remarks="用户ID">
            <constraints nullable="false"/>
        </column>
        <column name="amount" type="DECIMAL(18,2)" remarks="订单金额">
            <constraints nullable="false"/>
        </column>
        <column name="status" type="TINYINT" defaultValue="1" remarks="订单状态">
            <constraints nullable="false"/>
        </column>
        <column name="create_time" type="DATETIME" defaultValueComputed="CURRENT_TIMESTAMP" remarks="创建时间"/>
        <column name="update_time" type="DATETIME" defaultValueComputed="CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP" remarks="更新时间"/>
        <column name="deleted" type="TINYINT" defaultValue="0" remarks="逻辑删除"/>
    </createTable>
    <createIndex tableName="biz_order" indexName="idx_user_id">
        <column name="user_id"/>
    </createIndex>
    <createIndex tableName="biz_order" indexName="idx_order_no">
        <column name="order_no"/>
    </createIndex>
</changeSet>
```

### 4.3 onFail 策略
| 值             | 行为                           |
|----------------|-------------------------------|
| HALT           | 停止执行，抛出错误（默认）      |
| CONTINUE       | 跳过并继续，不记录到 DATABASECHANGELOG |
| MARK_RAN       | 跳过并在 DATABASECHANGELOG 中标记已执行 |
| WARN           | 输出警告但继续执行             |

---

## 5. 回滚策略

### 5.1 自动回滚 vs 手动回滚
```sql
-- 有自动回滚的操作：CREATE TABLE, ADD COLUMN 等
-- 无需手动编写 rollback，Liquibase 可自动生成

-- 需要手动编写 rollback 的操作：自定义 SQL、DML
-- changeset zhangsan:20240301-001-update-user-status
-- comment: 批量更新用户状态
UPDATE sys_user SET status = 0 WHERE dept_id IN (SELECT id FROM sys_dept WHERE parent_id = 0);
-- rollback 无法自动恢复，需手动编写：
-- rollback UPDATE sys_user SET status = 1 WHERE status = 0 AND dept_id IN (SELECT id FROM sys_dept WHERE parent_id = 0);
```

### 5.2 回滚最佳实践
- 每个 ChangeSet 必须编写 `-- rollback` 注释（SQL 格式）
- DML 操作的 rollback 需要在执行前备份数据
- 严禁在生产环境使用 `dropFirst: true`
- 回滚前必须在测试环境充分验证

```sql
-- 数据备份式回滚
-- changeset zhangsan:20240305-001-migrate-user-data
-- comment: 用户数据迁移

-- 1. 创建备份表
CREATE TABLE sys_user_backup_20240305 AS SELECT * FROM sys_user;

-- 2. 执行数据迁移
UPDATE sys_user SET dept_id = 100 WHERE dept_id IS NULL OR dept_id = 0;

-- rollback
-- UPDATE sys_user u INNER JOIN sys_user_backup_20240305 b ON u.id = b.id
-- SET u.dept_id = b.dept_id;
-- DROP TABLE IF EXISTS sys_user_backup_20240305;
```

---

## 6. Context 上下文变更控制

### 6.1 基于 Context 的环境差异化
```sql
-- liquibase formatted sql

-- changeset zhangsan:20240115-001-seed-dev-data context:dev
-- comment: 开发环境测试数据
INSERT INTO sys_user (username, password, dept_id, email, status) VALUES
('admin', '$2a$10$xxxxx', 1, 'admin@dev.com', 1),
('test', '$2a$10$xxxxx', 2, 'test@dev.com', 1);
-- rollback DELETE FROM sys_user WHERE username IN ('admin', 'test');


-- changeset zhangsan:20240115-002-seed-prod-data context:prod
-- comment: 生产环境初始数据
INSERT INTO sys_user (username, password, dept_id, email, status) VALUES
('superadmin', '$2a$10$yyyyy', 1, 'superadmin@company.com', 1);
-- rollback DELETE FROM sys_user WHERE username = 'superadmin';
```

### 6.2 Maven / Gradle 中指定 Context
```xml
<!-- Maven Profile 配置 -->
<profile>
    <id>dev</id>
    <properties>
        <liquibase.contexts>dev</liquibase.contexts>
    </properties>
</profile>
<profile>
    <id>prod</id>
    <properties>
        <liquibase.contexts>prod</liquibase.contexts>
    </properties>
</profile>
```

```yaml
# Spring Boot application-dev.yml
spring:
  liquibase:
    contexts: dev

# application-prod.yml
spring:
  liquibase:
    contexts: prod
```

### 6.3 多重 Context 组合
```sql
-- 在 dev 和 test 环境执行，但不用于 prod
-- changeset zhangsan:20240120-001-load-sample-data context:dev,test

-- 始终执行（不指定 context）
-- changeset zhangsan:20240120-002-alter-table
```

---

## 7. 常见变更类型

### 7.1 表结构变更
```sql
-- 建表
-- changeset zhangsan:20240201-001-create-sys-log
CREATE TABLE sys_log (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
    user_id BIGINT COMMENT '用户ID',
    module VARCHAR(50) NOT NULL COMMENT '操作模块',
    action VARCHAR(50) NOT NULL COMMENT '操作类型',
    request_url VARCHAR(255) COMMENT '请求URL',
    request_method VARCHAR(10) COMMENT '请求方式',
    request_params TEXT COMMENT '请求参数',
    response_body TEXT COMMENT '响应体',
    execute_time BIGINT COMMENT '执行时长(ms)',
    ip VARCHAR(50) COMMENT 'IP地址',
    create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    PRIMARY KEY (id),
    KEY idx_user_id (user_id),
    KEY idx_module (module),
    KEY idx_create_time (create_time)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='系统操作日志表';
-- rollback DROP TABLE IF EXISTS sys_log;


-- 新增列
-- changeset zhangsan:20240205-001-add-remark-to-user
ALTER TABLE sys_user ADD COLUMN remark VARCHAR(500) DEFAULT NULL COMMENT '备注' AFTER email;
-- rollback ALTER TABLE sys_user DROP COLUMN remark;


-- 修改列
-- changeset zhangsan:20240210-001-modify-username-length
ALTER TABLE sys_user MODIFY COLUMN username VARCHAR(128) NOT NULL COMMENT '用户名';
-- rollback ALTER TABLE sys_user MODIFY COLUMN username VARCHAR(64) NOT NULL COMMENT '用户名';


-- 重命名列
-- changeset zhangsan:20240215-001-rename-phone-to-mobile
ALTER TABLE sys_user CHANGE COLUMN phone mobile VARCHAR(20) DEFAULT NULL COMMENT '手机号';
-- rollback ALTER TABLE sys_user CHANGE COLUMN mobile phone VARCHAR(20) DEFAULT NULL COMMENT '手机号';


-- 添加索引
-- changeset zhangsan:20240301-001-add-index-email
CREATE INDEX idx_email ON sys_user(email);
-- rollback DROP INDEX idx_email ON sys_user;
```

### 7.2 数据变更
```sql
-- 插入数据
-- changeset zhangsan:20240110-001-seed-sys-dict
INSERT INTO sys_dict_type (dict_name, dict_type, status, create_time) VALUES
('用户性别', 'sys_user_sex', 1, NOW()),
('系统状态', 'sys_normal_disable', 1, NOW());
-- rollback DELETE FROM sys_dict_type WHERE dict_type IN ('sys_user_sex', 'sys_normal_disable');


-- 更新数据
-- changeset zhangsan:20240220-001-fix-user-dept
UPDATE sys_user SET dept_id = 1 WHERE dept_id = 0 AND username = 'admin';
-- rollback 不可逆，需要手动恢复


-- 子查询 DML（谨慎）
-- changeset zhangsan:20240225-001-delete-inactive-users
-- precondition-sql-check expectedResult:0
-- SELECT COUNT(*) FROM sys_user WHERE status = 0 AND update_time < DATE_SUB(NOW(), INTERVAL 1 YEAR)
UPDATE sys_user SET deleted = 1, update_time = NOW()
WHERE status = 0 AND update_time < DATE_SUB(NOW(), INTERVAL 1 YEAR);
-- rollback 不可逆，需要手动恢复
```

---

## 8. 数据初始化（Seed Data）

### 8.1 Seed Data 规范
```sql
-- 种子数据文件：release-1.0.0/20240110-seed-sys-data.sql

-- changeset zhangsan:20240110-001-seed-sys-dept
INSERT INTO sys_dept (id, parent_id, dept_name, sort_order) VALUES
(1, 0, '总公司', 0),
(2, 1, '研发部', 1),
(3, 1, '市场部', 2),
(4, 1, '财务部', 3);

-- changeset zhangsan:20240110-002-seed-sys-user
INSERT INTO sys_user (id, username, password, dept_id, status) VALUES
(1, 'admin', '$2a$10$encrypted_password', 1, 1);

-- changeset zhangsan:20240110-003-seed-sys-role
INSERT INTO sys_role (id, role_name, role_code, status) VALUES
(1, '超级管理员', 'ROLE_ADMIN', 1),
(2, '普通用户', 'ROLE_USER', 1);
```

### 8.2 种子数据原则
- 使用固定的 ID，便于关联
- 密码使用加密后的固定值
- 与业务代码引用保持一致
- 种子数据在不同环境应当一致（dev/test/prod）
- Context 区分环境特有的测试数据

---

## 9. 版本管理策略

### 9.1 版本号约定
- 与项目版本号保持一致
- 每个版本一个子目录：`release-{major}.{minor}.{patch}`
- 每个 ChangeSet 独立文件，便于 Code Review 和合并

### 9.2 ChangeSet 不可变性
- **已执行的 ChangeSet 不可修改！**
- 如需修改已上线的表结构，新增一个 ChangeSet
- 如 ChangeSet 有误且未上线，修复后重新生成 checksum：
  ```bash
  # 清除错误的 checksum 记录（仅限开发环境）
  DELETE FROM DATABASECHANGELOG WHERE ID = '20240201-001' AND AUTHOR = 'zhangsan';
  ```

### 9.3 避免 ChangeSet 冲突
- 多人开发时，各自使用独立的 ChangeSet 文件
- 文件命名包含日期，降低合并冲突概率
- 同一日期的 ChangeSet 通过序号区分：
  ```
  20240301-001-zhangsan-alter-user.sql
  20240301-002-lisi-create-order.sql
  ```

---

## 10. CI/CD 集成

### 10.1 Maven 插件配置
```xml
<plugin>
    <groupId>org.liquibase</groupId>
    <artifactId>liquibase-maven-plugin</artifactId>
    <version>4.25.1</version>
    <configuration>
        <changeLogFile>src/main/resources/db/changelog/db.changelog-master.yaml</changeLogFile>
        <driver>com.mysql.cj.jdbc.Driver</driver>
        <url>jdbc:mysql://localhost:3306/myapp?useUnicode=true&amp;characterEncoding=utf-8</url>
        <username>${env.DB_USERNAME}</username>
        <password>${env.DB_PASSWORD}</password>
        <contexts>${liquibase.contexts}</contexts>
    </configuration>
</plugin>
```

### 10.2 常用 Maven 命令
```bash
# 更新数据库
mvn liquibase:update -Plocal

# 查看待执行的 SQL
mvn liquibase:updateSQL -Plocal

# 回滚最近 N 个 ChangeSet
mvn liquibase:rollback -Dliquibase.rollbackCount=3 -Plocal

# 回滚到指定 tag
mvn liquibase:rollback -Dliquibase.rollbackTag=release-1.0.0 -Plocal

# 标记当前版本（tag）
mvn liquibase:tag -Dliquibase.tag=release-1.1.0

# 查看状态
mvn liquibase:status -Plocal

# 生成 diff 变更
mvn liquibase:diff -Plocal
```

### 10.3 Spring Boot 自动执行
```yaml
spring:
  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog-master.yaml
    contexts: ${LIQUIBASE_CONTEXTS:dev}
    # 失败时快速终止（生产环境必须为 true）
    drop-first: false
    # 数据源配置
    user: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    url: ${DB_URL}
```

### 10.4 CI/CD Pipeline 集成
```yaml
# GitLab CI 示例
deploy-dev:
  stage: deploy
  script:
    - echo "Running Liquibase for DEV..."
    - mvn liquibase:update -Dliquibase.contexts=dev
  environment: development
  only:
    - develop

deploy-prod:
  stage: deploy
  script:
    - echo "Running Liquibase for PROD..."
    - mvn liquibase:updateSQL -Dliquibase.contexts=prod > pending-changes.sql
    - cat pending-changes.sql
    - mvn liquibase:update -Dliquibase.contexts=prod
  environment: production
  only:
    - main
  when: manual
```

### 10.5 生产环境发布检查清单
- [ ] 所有 ChangeSet 在测试环境已充分验证
- [ ] 已执行 `liquibase:updateSQL` 并人工审查生成的 SQL
- [ ] 确认无 `dropFirst` 配置
- [ ] 大表变更前已评估锁表影响并安排低峰期执行
- [ ] 已准备回滚方案
- [ ] 数据库已备份
- [ ] 执行 ChangeSet 的作者和日期清晰可追溯

---

## 11. 常见问题与解决方案

### 11.1 Checksum 校验失败
```
# 错误信息
Caused by: liquibase.exception.ValidationFailedException:
Validation Failed:
  change sets check sums
    20240101-001-init-sys-user::zhangsan was: old_checksum but is now: new_checksum

# 解决方案（开发环境）
# 方案 A：清除错误的记录
DELETE FROM DATABASECHANGELOG WHERE ID = '20240101-001-init-sys-user' AND AUTHOR = 'zhangsan';

# 方案 B：使用 clearCheckSums（清除所有校验和）
# 不推荐，仅用于开发环境
mvn liquibase:clearCheckSums
```

### 11.2 锁未释放
```
# 方案 A：手动释放锁
UPDATE DATABASECHANGELOGLOCK SET LOCKED = 0, LOCKEDBY = NULL, LOCKGRANTED = NULL WHERE ID = 1;

# 方案 B：Maven 命令
mvn liquibase:releaseLocks
```

### 11.3 大表变更建议
- 使用 `pt-online-schema-change`（MySQL）进行在线 DDL
- 大表添加索引使用 `ALGORITHM=INPLACE, LOCK=NONE`
- 禁止在业务高峰期执行大表 DDL

```sql
-- MySQL 在线添加索引
ALTER TABLE sys_log
ADD INDEX idx_create_time (create_time),
ALGORITHM=INPLACE, LOCK=NONE;
```
