# 数据库规范

> 适用场景：编写 SQL、Liquibase 变更集、MyBatis Mapper 时自动生效。
> 完整规范参见：`.ai/database/`

---

## 技术栈

- 达梦数据库 8.x
- MyBatis / MyBatis-Plus 3.5+
- Liquibase 4.x（数据库迁移）

---

## 表设计规范

### 命名

- 表名：小写下划线命名，如 `user_info`、`order_detail`
- 字段名：小写下划线命名，如 `create_time`、`user_id`
- 主键：统一使用 `id`
- 索引名：`idx_表名_字段名`
- 唯一索引：`uk_表名_字段名`

### 必备字段

每个业务表必须包含：

```sql
id          BIGINT        NOT NULL  PRIMARY KEY  COMMENT '主键ID',
create_time DATETIME      NOT NULL  DEFAULT CURRENT_TIMESTAMP  COMMENT '创建时间',
update_time DATETIME      NOT NULL  DEFAULT CURRENT_TIMESTAMP  COMMENT '更新时间',
is_deleted  TINYINT       NOT NULL  DEFAULT 0  COMMENT '逻辑删除标记：0-未删除 1-已删除'
```

### 字段规范

- 主键使用 BIGINT 类型，雪花算法生成
- 金额使用 DECIMAL(18,2)，禁止使用 FLOAT/DOUBLE
- 状态字段使用 TINYINT 且必须注释每个值的含义
- 字符字段根据实际长度选择 VARCHAR，不滥用 TEXT
- 布尔字段使用 TINYINT(1)，命名以 `is_` 开头
- 日期时间统一使用 DATETIME 类型

### 索引设计

- 高频查询字段必须建索引
- WHERE、JOIN、ORDER BY、GROUP BY 中的字段优先考虑索引
- 联合索引遵循最左前缀原则
- 避免在索引列上使用函数或表达式
- 定期分析慢查询日志，优化索引
- 避免冗余索引

---

## SQL 编写规范

### 基本要求

```java
// 正确示例
@Select("SELECT id, username, email, create_time FROM user_info WHERE id = #{id} AND is_deleted = 0")

// 错误示例
@Select("SELECT * FROM user_info WHERE id = ${id}")  // SELECT * + ${} 注入风险
```

- 禁止 `SELECT *`，明确列出所需字段
- 使用 `#{}` 参数化，禁止 `${}` 拼接用户输入
- INSERT 语句明确列出字段名
- UPDATE 语句必须带 WHERE 条件
- DELETE 优先使用逻辑删除（`is_deleted = 1`）

### 性能规则

- 大表查询必须使用分页
- 避免在循环中执行 SQL（用批量操作替代）
- 注意 N+1 查询问题，使用 `JOIN` 或批量查询替代
- 复杂统计使用聚合函数在数据库层完成
- LIMIT 查询配合 ORDER BY 确保结果一致

### MyBatis 规范

#### Mapper 接口

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {
    // 简单查询用注解
    @Select("SELECT id, username FROM user WHERE id = #{id}")
    UserVO selectById(Long id);

    // 复杂查询用 XML
    List<UserVO> selectByCondition(UserQuery query);
}
```

#### XML Mapper

- 文件路径与 Mapper 接口对应：`resources/mapper/UserMapper.xml`
- `<sql>` 标签提取公共字段列表
- 动态 SQL 避免过多 `<if>` 嵌套
- `<foreach>` 批量操作时注意集合大小限制

```xml
<sql id="baseColumns">
    id, username, email, phone, create_time, update_time
</sql>

<select id="selectByCondition" resultType="com.example.model.vo.UserVO">
    SELECT <include refid="baseColumns"/>
    FROM user_info
    WHERE is_deleted = 0
    <if test="username != null and username != ''">
        AND username LIKE CONCAT('%', #{username}, '%')
    </if>
    ORDER BY create_time DESC
</select>
```

---

## Liquibase 规范

### 变更集命名

```
db/changelog/
├── master.xml                    # 主配置文件
├── releases/
│   ├── 1.0.0/
│   │   ├── 001-create-user-table.xml
│   │   ├── 002-add-user-index.xml
│   │   └── changelog.xml         # 版本汇总
```

- 文件名格式：`序号-动词-描述.xml`
- 每个变更集只做一件事
- 必须设置 `id` 和 `author`
- 变更集不可修改，新增需求写新变更集

### 变更集模板

```xml
<changeSet id="001-create-user-table" author="developer">
    <comment>创建用户信息表</comment>
    <createTable tableName="user_info" remarks="用户信息表">
        <column name="id" type="BIGINT" remarks="主键ID">
            <constraints primaryKey="true" nullable="false"/>
        </column>
        <column name="username" type="VARCHAR(50)" remarks="用户名">
            <constraints nullable="false" unique="true"/>
        </column>
        <column name="create_time" type="DATETIME" defaultValueComputed="CURRENT_TIMESTAMP" remarks="创建时间">
            <constraints nullable="false"/>
        </column>
        <column name="update_time" type="DATETIME" defaultValueComputed="CURRENT_TIMESTAMP" remarks="更新时间">
            <constraints nullable="false"/>
        </column>
        <column name="is_deleted" type="TINYINT" defaultValueNumeric="0" remarks="逻辑删除">
            <constraints nullable="false"/>
        </column>
    </createTable>
</changeSet>
```

---

## 数据迁移原则

1. **向前兼容**：新增字段必须有默认值，不破坏现有代码。
2. **可分步回滚**：复杂的表结构变更拆分为多个可独立回滚的变更集。
3. **先改表后改代码**：结构变更先上线，代码变更后上线。
4. **禁止修改已有变更集**：所有变更通过新增变更集完成。
5. **生产环境谨慎**：删除列/表等破坏性操作需人工确认。

---

## 禁止事项

- 禁止在业务代码中拼接 SQL 字符串
- 禁止在循环中调用 Mapper 方法（使用批量操作）
- 禁止在生产环境直接执行 DDL（必须通过 Liquibase）
- 禁止修改已上线的 Liquibase 变更集
- 禁止在 Mapper XML 中使用 `${}` 拼接用户可控的值
