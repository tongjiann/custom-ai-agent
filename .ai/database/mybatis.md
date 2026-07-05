# MyBatis / MyBatis-Plus 使用规范

## 1. 框架选型与版本

### 1.1 推荐组合
| 组件              | 版本（推荐）    | 说明                      |
|-------------------|----------------|---------------------------|
| MyBatis-Plus      | 3.5.x          | 增强工具，简化 CRUD        |
| MyBatis Spring Boot Starter | 3.0.x | Spring Boot 3.x 配套   |
| PageHelper        | 6.x            | 分页插件（如未用 MP 分页） |
| MyBatis Generator | 1.4.x          | 代码生成器                 |

### 1.2 依赖配置
```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.5.5</version>
</dependency>
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-generator</artifactId>
    <version>3.5.5</version>
    <scope>test</scope>
</dependency>
```

---

## 2. XML Mapper 编写规范

### 2.1 文件命名与存放
- Mapper XML 文件与 Java Mapper 接口同名同路径
- 存放在 `src/main/resources/mapper/` 目录下，按模块分子目录

```
src/main/java/com/example/mapper/SysUserMapper.java
src/main/resources/mapper/system/SysUserMapper.xml
src/main/java/com/example/mapper/biz/OrderMapper.java
src/main/resources/mapper/biz/OrderMapper.xml
```

### 2.2 XML 基本结构
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.system.SysUserMapper">

    <!-- 基础字段列表（复用） -->
    <sql id="Base_Column_List">
        id, username, password, email, phone, dept_id,
        status, create_time, create_by, update_time, update_by, deleted
    </sql>

    <!-- 基础结果映射 -->
    <resultMap id="BaseResultMap" type="com.example.entity.system.SysUser">
        <id column="id" property="id"/>
        <result column="username" property="username"/>
        <result column="password" property="password"/>
        <result column="email" property="email"/>
        <result column="phone" property="phone"/>
        <result column="dept_id" property="deptId"/>
        <result column="status" property="status"/>
        <result column="create_time" property="createTime"/>
        <result column="create_by" property="createBy"/>
        <result column="update_time" property="updateTime"/>
        <result column="update_by" property="updateBy"/>
        <result column="deleted" property="deleted"/>
    </resultMap>

    <!-- 查询示例 -->
    <select id="selectById" resultMap="BaseResultMap">
        SELECT
        <include refid="Base_Column_List"/>
        FROM sys_user
        WHERE id = #{id} AND deleted = 0
    </select>

</mapper>
```

### 2.3 SQL 片段复用（<sql>）
```xml
<!-- 查询条件片段 -->
<sql id="Query_Condition">
    <where>
        deleted = 0
        <if test="query.username != null and query.username != ''">
            AND username LIKE CONCAT('%', #{query.username}, '%')
        </if>
        <if test="query.status != null">
            AND status = #{query.status}
        </if>
        <if test="query.deptId != null">
            AND dept_id = #{query.deptId}
        </if>
        <if test="query.createTimeStart != null">
            AND create_time &gt;= #{query.createTimeStart}
        </if>
        <if test="query.createTimeEnd != null">
            AND create_time &lt;= #{query.createTimeEnd}
        </if>
    </where>
</sql>

<!-- 使用片段 -->
<select id="listByCondition" resultMap="BaseResultMap">
    SELECT
    <include refid="Base_Column_List"/>
    FROM sys_user
    <include refid="Query_Condition"/>
    ORDER BY create_time DESC
</select>
```

---

## 3. 动态 SQL

### 3.1 <if> 条件判断
```xml
<select id="listUsers" resultMap="BaseResultMap">
    SELECT
    <include refid="Base_Column_List"/>
    FROM sys_user
    WHERE deleted = 0
    <if test="username != null and username != ''">
        AND username = #{username}
    </if>
    <if test="status != null">
        AND status = #{status}
    </if>
    <if test="deptIds != null and deptIds.size() > 0">
        AND dept_id IN
        <foreach collection="deptIds" item="deptId" open="(" separator="," close=")">
            #{deptId}
        </foreach>
    </if>
</select>
```

### 3.2 <choose> 多条件选择
```xml
<select id="listByOrder" resultMap="BaseResultMap">
    SELECT
    <include refid="Base_Column_List"/>
    FROM sys_user
    WHERE deleted = 0
    ORDER BY
    <choose>
        <when test="orderColumn == 'create_time'">create_time</when>
        <when test="orderColumn == 'username'">username</when>
        <when test="orderColumn == 'status'">status</when>
        <otherwise>id</otherwise>
    </choose>
    <choose>
        <when test="direction == 'ASC'">ASC</when>
        <otherwise>DESC</otherwise>
    </choose>
</select>
```

### 3.3 <foreach> 集合遍历
```xml
<!-- IN 查询 -->
<select id="listByIds" resultMap="BaseResultMap">
    SELECT
    <include refid="Base_Column_List"/>
    FROM sys_user
    WHERE id IN
    <foreach collection="ids" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
    AND deleted = 0
</select>

<!-- 批量插入 -->
<insert id="batchInsert" parameterType="java.util.List">
    INSERT INTO sys_user_role (user_id, role_id, create_time) VALUES
    <foreach collection="list" item="item" separator=",">
        (#{item.userId}, #{item.roleId}, NOW())
    </foreach>
</insert>
```

### 3.4 <set> 动态更新
```xml
<update id="updateSelective">
    UPDATE sys_user
    <set>
        <if test="username != null and username != ''">username = #{username},</if>
        <if test="email != null">email = #{email},</if>
        <if test="phone != null">phone = #{phone},</if>
        <if test="status != null">status = #{status},</if>
        update_time = NOW(),
        <if test="updateBy != null">update_by = #{updateBy},</if>
    </set>
    WHERE id = #{id}
</update>
```

---

## 4. ResultMap 定义

### 4.1 基础映射
```xml
<resultMap id="BaseResultMap" type="com.example.entity.system.SysUser">
    <id column="id" property="id"/>
    <result column="username" property="username"/>
    <result column="dept_id" property="deptId"/>
</resultMap>
```

### 4.2 关联映射 <association>（一对一）
```xml
<resultMap id="UserWithDeptResultMap" type="com.example.entity.system.SysUser"
           extends="BaseResultMap">
    <association property="dept"
                 javaType="com.example.entity.system.SysDept"
                 column="dept_id"
                 select="com.example.mapper.system.SysDeptMapper.selectById"/>
</resultMap>

<!-- 嵌套查询方式（N+1 问题，谨慎使用） -->
<resultMap id="UserWithDeptNested" type="com.example.entity.system.SysUser">
    <id column="id" property="id"/>
    <result column="username" property="username"/>
    <association property="dept" javaType="com.example.entity.system.SysDept">
        <id column="dept_id" property="id"/>
        <result column="dept_name" property="deptName"/>
        <result column="parent_id" property="parentId"/>
    </association>
</resultMap>

<!-- 嵌套查询 SQL（推荐，一次性 JOIN） -->
<select id="selectUserWithDept" resultMap="UserWithDeptNested">
    SELECT
        u.id, u.username, u.email, u.phone,
        d.id AS dept_id, d.dept_name, d.parent_id
    FROM sys_user u
    LEFT JOIN sys_dept d ON u.dept_id = d.id AND d.deleted = 0
    WHERE u.id = #{id} AND u.deleted = 0
</select>
```

### 4.3 集合映射 <collection>（一对多）
```xml
<resultMap id="DeptWithUsersResultMap" type="com.example.entity.system.SysDept">
    <id column="id" property="id"/>
    <result column="dept_name" property="deptName"/>
    <result column="parent_id" property="parentId"/>
    <collection property="users"
                ofType="com.example.entity.system.SysUser"
                column="id"
                select="com.example.mapper.system.SysUserMapper.listByDeptId"/>
</resultMap>

<!-- 嵌套结果映射（推荐，单次查询） -->
<resultMap id="DeptWithUsersNested" type="com.example.entity.system.SysDept">
    <id column="dept_id" property="id"/>
    <result column="dept_name" property="deptName"/>
    <collection property="users" ofType="com.example.entity.system.SysUser">
        <id column="user_id" property="id"/>
        <result column="username" property="username"/>
        <result column="email" property="email"/>
    </collection>
</resultMap>

<select id="selectDeptWithUsers" resultMap="DeptWithUsersNested">
    SELECT
        d.id AS dept_id,
        d.dept_name,
        u.id AS user_id,
        u.username,
        u.email
    FROM sys_dept d
    LEFT JOIN sys_user u ON d.id = u.dept_id AND u.deleted = 0
    WHERE d.id = #{id} AND d.deleted = 0
</select>
```

---

## 5. 分页查询

### 5.1 MyBatis-Plus 分页插件
```java
@Configuration
public class MybatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        PaginationInnerInterceptor paginationInterceptor = new PaginationInnerInterceptor();

        // 数据库类型
        paginationInterceptor.setDbType(DbType.MYSQL);
        // 单页最大限制（防止恶意查询）
        paginationInterceptor.setMaxLimit(500L);
        // 溢出后回到首页
        paginationInterceptor.setOverflow(false);

        interceptor.addInnerInterceptor(paginationInterceptor);
        return interceptor;
    }
}
```

```java
// Service 层使用
public IPage<SysUser> pageUsers(UserPageQuery query) {
    Page<SysUser> page = new Page<>(query.getPageNum(), query.getPageSize());

    LambdaQueryWrapper<SysUser> wrapper = new LambdaQueryWrapper<>();
    wrapper.eq(SysUser::getDeleted, 0)
           .eq(query.getStatus() != null, SysUser::getStatus, query.getStatus())
           .like(StringUtils.hasText(query.getUsername()), SysUser::getUsername, query.getUsername())
           .orderByDesc(SysUser::getCreateTime);

    return userMapper.selectPage(page, wrapper);
}
```

```xml
<!-- 自定义分页查询（复杂 JOIN） -->
<select id="pageUsersWithDept" resultMap="UserWithDeptNested">
    SELECT
        u.id, u.username, u.email, u.phone, u.status, u.create_time,
        d.id AS dept_id, d.dept_name
    FROM sys_user u
    LEFT JOIN sys_dept d ON u.dept_id = d.id AND d.deleted = 0
    <where>
        u.deleted = 0
        <if test="query.username != null and query.username != ''">
            AND u.username LIKE CONCAT('%', #{query.username}, '%')
        </if>
        <if test="query.deptId != null">
            AND u.dept_id = #{query.deptId}
        </if>
    </where>
    ORDER BY u.create_time DESC
</select>
```

### 5.2 分页查询规范
- 所有列表接口必须分页，禁止一次性返回全部数据
- 默认 `pageSize` 为 10 或 20，上限 500
- 分页参数统一使用 `pageNum`（当前页）和 `pageSize`（每页大小）
- 分页响应统一封装：`PageResult<T>` 包含 `total`、`list`、`pageNum`、`pageSize`

---

## 6. 批量操作

### 6.1 批量插入
```java
// MyBatis-Plus 内置方法（推荐，自动分批）
List<SysUser> userList = buildUserList();
userService.saveBatch(userList, 500);  // 每批 500 条

// 自定义 XML 批量插入
@Mapper
public interface SysUserMapper extends BaseMapper<SysUser> {
    int batchInsert(@Param("list") List<SysUser> list);
}
```

```xml
<insert id="batchInsert" parameterType="java.util.List">
    INSERT INTO sys_user (username, password, email, phone, dept_id, status, create_time)
    VALUES
    <foreach collection="list" item="item" separator=",">
        (#{item.username}, #{item.password}, #{item.email},
         #{item.phone}, #{item.deptId}, #{item.status}, NOW())
    </foreach>
</insert>
```

### 6.2 批量更新
```java
// MyBatis-Plus 内置
userService.updateBatchById(userList, 500);

// 自定义 CASE WHEN 批量更新
@Mapper
public interface SysUserMapper extends BaseMapper<SysUser> {
    int batchUpdateStatus(@Param("ids") List<Long> ids,
                          @Param("status") Integer status);
}
```

```xml
<update id="batchUpdateStatus">
    UPDATE sys_user
    SET status = #{status}, update_time = NOW()
    WHERE id IN
    <foreach collection="ids" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
    AND deleted = 0
</update>
```

---

## 7. Lambda 查询包装器

### 7.1 LambdaQueryWrapper（查询）
```java
// 基础查询
LambdaQueryWrapper<SysUser> wrapper = new LambdaQueryWrapper<>();
wrapper.eq(SysUser::getDeleted, 0)
       .eq(SysUser::getStatus, 1)
       .like(StringUtils.hasText(username), SysUser::getUsername, username)
       .ge(startTime != null, SysUser::getCreateTime, startTime)
       .le(endTime != null, SysUser::getCreateTime, endTime)
       .orderByDesc(SysUser::getCreateTime);

List<SysUser> users = userMapper.selectList(wrapper);

// in 查询
wrapper.in(SysUser::getDeptId, Arrays.asList(1L, 2L, 3L));

// 复杂条件
wrapper.and(w -> w.eq(SysUser::getStatus, 1)
                  .or()
                  .isNotNull(SysUser::getEmail));

// 子查询
wrapper.inSql(SysUser::getDeptId,
    "SELECT id FROM sys_dept WHERE parent_id = 0 AND deleted = 0");
```

### 7.2 LambdaUpdateWrapper（更新）
```java
LambdaUpdateWrapper<SysUser> updateWrapper = new LambdaUpdateWrapper<>();
updateWrapper.eq(SysUser::getId, userId)
             .eq(SysUser::getDeleted, 0)
             .set(SysUser::getStatus, 1)
             .set(SysUser::getUpdateTime, LocalDateTime.now());

userMapper.update(null, updateWrapper);
```

### 7.3 注意事项
- 所有 `eq` 方法第二参数如可能为 null，推荐使用条件重载 `eq(boolean, column, value)`
- 禁止在 `LambdaUpdateWrapper` 中忘记 WHERE 条件导致全表更新
- 优先使用 Lambda 方式（编译期类型安全），避免字符串字段名

---

## 8. 自定义类型处理器

### 8.1 JSON 字段类型处理器
```java
// 实体类
@TableName(value = "sys_user", autoResultMap = true)
public class SysUser {
    @TableField(typeHandler = JacksonTypeHandler.class)
    private Map<String, Object> extraJson;
}

// 通用 JSON 处理器
@MappedTypes({Map.class, List.class})
@MappedJdbcTypes(JdbcType.VARCHAR)
public class JsonTypeHandler<T> extends BaseTypeHandler<T> {

    private static final ObjectMapper MAPPER = new ObjectMapper();
    private final Class<T> type;

    public JsonTypeHandler(Class<T> type) {
        this.type = type;
    }

    @Override
    public void setNonNullParameter(PreparedStatement ps, int i, T parameter,
                                     JdbcType jdbcType) throws SQLException {
        ps.setString(i, MAPPER.writeValueAsString(parameter));
    }

    @Override
    public T getNullableResult(ResultSet rs, String columnName) throws SQLException {
        String json = rs.getString(columnName);
        return json == null ? null : MAPPER.readValue(json, type);
    }

    @Override
    public T getNullableResult(ResultSet rs, int columnIndex) throws SQLException {
        String json = rs.getString(columnIndex);
        return json == null ? null : MAPPER.readValue(json, type);
    }

    @Override
    public T getNullableResult(CallableStatement cs, int columnIndex) throws SQLException {
        String json = cs.getString(columnIndex);
        return json == null ? null : MAPPER.readValue(json, type);
    }
}
```

### 8.2 枚举类型处理器
```java
// 枚举类
public enum UserStatus {
    DISABLED(0, "禁用"),
    ENABLED(1, "启用");

    @EnumValue  // MyBatis-Plus 标记存储值
    private final int code;
    private final String desc;
}

// 配置枚举扫描
mybatis-plus:
  type-enums-package: com.example.enums
```

---

## 9. 拦截器与插件

### 9.1 自动填充拦截器
```java
@Component
public class AutoFillMetaObjectHandler implements MetaObjectHandler {

    @Override
    public void insertFill(MetaObject metaObject) {
        Long currentUserId = SecurityUtils.getCurrentUserId();
        LocalDateTime now = LocalDateTime.now();
        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, now);
        this.strictInsertFill(metaObject, "updateTime", LocalDateTime.class, now);
        this.strictInsertFill(metaObject, "createBy", Long.class, currentUserId);
        this.strictInsertFill(metaObject, "updateBy", Long.class, currentUserId);
        this.strictInsertFill(metaObject, "deleted", Integer.class, 0);
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        Long currentUserId = SecurityUtils.getCurrentUserId();
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
        this.strictUpdateFill(metaObject, "updateBy", Long.class, currentUserId);
    }
}
```

### 9.2 SQL 性能拦截器
```java
@Component
@Intercepts({
    @Signature(type = StatementHandler.class, method = "prepare", args = {Connection.class, Integer.class})
})
public class SqlPerformanceInterceptor implements Interceptor {

    private static final long SLOW_SQL_THRESHOLD = 1000L; // 慢 SQL 阈值：1秒

    @Override
    public Object intercept(Invocation invocation) throws Throwable {
        long startTime = System.currentTimeMillis();
        Object result = invocation.proceed();
        long duration = System.currentTimeMillis() - startTime;

        if (duration > SLOW_SQL_THRESHOLD) {
            StatementHandler handler = (StatementHandler) invocation.getTarget();
            MetaObject metaObject = SystemMetaObject.forObject(handler);
            String sql = metaObject.getValue("delegate.boundSql.sql").toString()
                    .replaceAll("\\s+", " ");
            log.warn("慢SQL [{}ms]: {}", duration, sql);
        }
        return result;
    }
}
```

---

## 10. 代码生成器

### 10.1 MyBatis-Plus Generator 配置
```java
public class CodeGenerator {

    public static void main(String[] args) {
        FastAutoGenerator.create(
                "jdbc:mysql://localhost:3306/db_name?useUnicode=true&characterEncoding=utf-8",
                "root",
                "password"
        )
        .globalConfig(builder -> builder
                .author("开发者")
                .outputDir("src/main/java")
                .disableOpenDir()
        )
        .packageConfig(builder -> builder
                .parent("com.example")
                .moduleName("system")
                .entity("entity")
                .mapper("mapper")
                .service("service")
                .serviceImpl("service.impl")
                .controller("controller")
                .xml("mapper")
        )
        .strategyConfig(builder -> builder
                .addInclude("sys_user", "sys_dept", "sys_role", "sys_menu")  // 指定表
                .addTablePrefix("sys_")  // 去除表前缀

                // Entity 策略
                .entityBuilder()
                .enableLombok()
                .enableTableFieldAnnotation()
                .enableFileOverride()  // 谨慎使用，会覆盖已有文件
                .logicDeleteColumnName("deleted")
                .logicDeletePropertyName("deleted")
                .formatFileName("%sEntity")

                // Mapper 策略
                .mapperBuilder()
                .enableBaseResultMap()
                .enableBaseColumnList()

                // Service 策略
                .serviceBuilder()
                .formatServiceFileName("%sService")
                .formatServiceImplFileName("%sServiceImpl")

                // Controller 策略
                .controllerBuilder()
                .enableRestStyle()
        )
        .templateEngine(new FreemarkerTemplateEngine())
        .execute();
    }
}
```

---

## 11. MyBatis 配置最佳实践

### 11.1 application.yml 配置
```yaml
mybatis-plus:
  # Mapper XML 路径
  mapper-locations: classpath*:/mapper/**/*.xml
  # 实体包路径
  type-aliases-package: com.example.entity
  # 枚举包路径
  type-enums-package: com.example.enums

  # 全局配置
  global-config:
    db-config:
      # 主键类型
      id-type: ASSIGN_ID  # 雪花算法
      # 逻辑删除字段
      logic-delete-field: deleted
      logic-delete-value: 1
      logic-not-delete-value: 0
      # 字段更新策略
      update-strategy: NOT_NULL

  # 执行器配置
  configuration:
    # 日志实现
    log-impl: org.apache.ibatis.logging.slf4j.Slf4jImpl
    # 下划线转驼峰
    map-underscore-to-camel-case: true
    # 缓存
    cache-enabled: true
    # 延迟加载
    lazy-loading-enabled: true
    # 积极加载（禁用）
    aggressive-lazy-loading: false
    # 允许 JDBC 自动生成主键
    use-generated-keys: true
    # 默认执行器类型
    default-executor-type: REUSE
    # 超时时间（秒）
    default-statement-timeout: 30

# 日志级别（开发时打印 SQL）
logging:
  level:
    com.example.mapper: DEBUG
```

### 11.2 开发规范总结
- Mapper 接口必须标注 `@Mapper` 或在启动类使用 `@MapperScan`
- 所有 SQL 查询必须包含逻辑删除条件 `deleted = 0`
- 禁止在 Mapper 中编写业务逻辑，只负责数据访问
- 复杂业务逻辑下沉到 Service 层
- LambdaQueryWrapper 优于字符串拼接字段名
- 所有查询均需考虑分页支持
- 批量操作默认每批 500 条，可根据实际情况调整
