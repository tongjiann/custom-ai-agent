# Mapper 层设计规范（MyBatis-Plus）

## 1. 基础约定

### 1.1 依赖配置

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.7</version>
</dependency>
```

```yaml
# application.yml
mybatis-plus:
  mapper-locations: classpath*:/mapper/**/*.xml
  type-aliases-package: com.example.project.entity
  configuration:
    map-underscore-to-camel-case: true
    cache-enabled: false
    log-impl: org.apache.ibatis.logging.slf4j.Slf4jImpl
  global-config:
    db-config:
      id-type: auto
      logic-delete-field: deleted
      logic-delete-value: 1
      logic-not-delete-value: 0
      update-strategy: not_null
```

### 1.2 Mapper 接口

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {
    // 继承 BaseMapper 自动获得 CRUD：
    // selectById, selectBatchIds, selectList, selectPage,
    // insert, insertBatch,
    // updateById, update,
    // deleteById, deleteBatchIds, delete
}
```

### 1.3 Entity 定义

```java
@Data
@TableName("t_user")
public class User {
    @TableId(type = IdType.AUTO)
    private Long id;

    private String username;

    @TableField(value = "password_hash", fill = FieldFill.INSERT)
    private String password;

    private String email;

    private String phone;

    private Integer status;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createdAt;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updatedAt;

    @TableLogic
    @TableField(fill = FieldFill.INSERT)
    private Integer deleted;
}
```

### 1.4 自动填充处理

```java
@Component
public class MetaObjectHandler implements com.baomidou.mybatisplus.core.handlers.MetaObjectHandler {

    @Override
    public void insertFill(MetaObject metaObject) {
        this.strictInsertFill(metaObject, "createdAt", LocalDateTime.class, LocalDateTime.now());
        this.strictInsertFill(metaObject, "updatedAt", LocalDateTime.class, LocalDateTime.now());
        this.strictInsertFill(metaObject, "deleted", Integer.class, 0);
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        this.strictUpdateFill(metaObject, "updatedAt", LocalDateTime.class, LocalDateTime.now());
    }
}
```

## 2. 自定义 SQL 方法

### 2.1 Mapper 接口声明

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {

    // 单条查询
    User selectByUsername(@Param("username") String username);

    // 列表查询
    List<User> selectByRoleId(@Param("roleId") Long roleId);

    // 条件查询
    List<User> selectByCondition(@Param("condition") UserQueryDTO condition);

    // 统计
    Long countByRole(@Param("roleId") Long roleId);

    // 更新
    int updateStatus(@Param("id") Long id, @Param("status") Integer status);

    // 批量更新
    int updateStatusBatch(@Param("ids") List<Long> ids,
                          @Param("status") Integer status);
}
```

### 2.2 XML 映射文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
    "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.project.mapper.UserMapper">

    <!-- 基础结果映射 -->
    <resultMap id="BaseResultMap" type="com.example.project.entity.User">
        <id column="id" property="id"/>
        <result column="username" property="username"/>
        <result column="password_hash" property="password"/>
        <result column="email" property="email"/>
        <result column="phone" property="phone"/>
        <result column="status" property="status"/>
        <result column="created_at" property="createdAt"/>
        <result column="updated_at" property="updatedAt"/>
    </resultMap>

    <!-- 带关联的结果映射 -->
    <resultMap id="UserWithRoleMap" type="com.example.project.entity.User"
               extends="BaseResultMap">
        <collection property="roles"
                    ofType="com.example.project.entity.Role"
                    select="com.example.project.mapper.RoleMapper.selectByUserId"
                    column="id"/>
    </resultMap>

    <select id="selectByUsername" resultMap="BaseResultMap">
        SELECT * FROM t_user
        WHERE username = #{username}
          AND deleted = 0
    </select>

    <select id="selectByCondition" resultMap="BaseResultMap">
        SELECT * FROM t_user
        WHERE deleted = 0
        <if test="condition.keyword != null and condition.keyword != ''">
            AND (username LIKE CONCAT('%', #{condition.keyword}, '%')
                 OR email LIKE CONCAT('%', #{condition.keyword}, '%'))
        </if>
        <if test="condition.status != null">
            AND status = #{condition.status}
        </if>
        <if test="condition.startDate != null">
            AND created_at >= #{condition.startDate}
        </if>
        <if test="condition.endDate != null">
            AND created_at &lt;= #{condition.endDate}
        </if>
        ORDER BY created_at DESC
    </select>

    <update id="updateStatusBatch">
        UPDATE t_user
        SET status = #{status},
            updated_at = NOW()
        WHERE id IN
        <foreach collection="ids" item="id" open="(" separator="," close=")">
            #{id}
        </foreach>
    </update>
</mapper>
```

### 2.3 注解方式（简单 SQL）

```java
// 简单 SQL 可直接写在接口上（无需 XML）
@Mapper
public interface UserMapper extends BaseMapper<User> {

    @Select("SELECT * FROM t_user WHERE email = #{email} AND deleted = 0")
    User selectByEmail(@Param("email") String email);

    @Select("SELECT COUNT(*) FROM t_user WHERE role_id = #{roleId} AND deleted = 0")
    Long countByRole(@Param("roleId") Long roleId);

    @Update("UPDATE t_user SET status = #{status} WHERE id = #{id}")
    int updateStatus(@Param("id") Long id, @Param("status") Integer status);
}
```

## 3. 条件构造器（Wrapper）

### 3.1 LambdaQueryWrapper（推荐）

```java
@Override
public List<User> searchUsers(UserQueryDTO query) {
    LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<>();
    wrapper
        .like(StringUtils.hasText(query.getKeyword()), User::getUsername, query.getKeyword())
        .or()
        .like(StringUtils.hasText(query.getKeyword()), User::getEmail, query.getKeyword())
        .eq(query.getStatus() != null, User::getStatus, query.getStatus())
        .eq(query.getRoleId() != null, User::getRoleId, query.getRoleId())
        .ge(query.getStartDate() != null, User::getCreatedAt, query.getStartDate())
        .le(query.getEndDate() != null, User::getCreatedAt, query.getEndDate())
        .orderByDesc(User::getCreatedAt);

    return userMapper.selectList(wrapper);
}
```

### 3.2 Wrapper 方法速查

```java
LambdaQueryWrapper<User> w = new LambdaQueryWrapper<>();

// 比较
w.eq(condition, User::getStatus, 1);          // = 
w.ne(condition, User::getStatus, 1);          // !=
w.gt(condition, User::getAge, 18);            // >
w.ge(condition, User::getAge, 18);            // >=
w.lt(condition, User::getAge, 60);            // <
w.le(condition, User::getAge, 60);            // <=

// 范围
w.between(condition, User::getAge, 18, 60);   // BETWEEN
w.in(condition, User::getId, idList);         // IN
w.notIn(condition, User::getId, idList);      // NOT IN

// 模糊
w.like(condition, User::getName, "张");        // LIKE '%张%'
w.likeLeft(condition, User::getName, "张");    // LIKE '%张'
w.likeRight(condition, User::getName, "张");   // LIKE '张%'

// 空值
w.isNull(condition, User::getEmail);          // IS NULL
w.isNotNull(condition, User::getEmail);       // IS NOT NULL

// 逻辑
w.and(sub -> sub.eq(...).or().eq(...));       // AND ( ... OR ... )
w.or(sub -> sub.eq(...).eq(...));             // OR ( ... AND ... )

// 排序
w.orderByAsc(User::getCreatedAt);
w.orderByDesc(User::getId);
w.orderBy(true, false, User::getSort);

// SQL 片段
w.apply("FIND_IN_SET({0}, tags)", tagId);     // 自定义 SQL 片段
w.exists("SELECT 1 FROM ...");                // EXISTS 子查询
w.notExists("SELECT 1 FROM ...");             // NOT EXISTS 子查询

// SELECT 指定列
w.select(User::getId, User::getUsername);     // 只查指定列
```

### 3.3 LambdaUpdateWrapper

```java
// 条件更新（不需要先查询）
LambdaUpdateWrapper<User> updateWrapper = new LambdaUpdateWrapper<>();
updateWrapper
    .set(User::getStatus, Status.DISABLED)
    .eq(User::getStatus, Status.INACTIVE)
    .lt(User::getLastLoginAt, LocalDateTime.now().minusDays(90));

userMapper.update(null, updateWrapper);
```

## 4. 批量操作

### 4.1 MyBatis-Plus 批量插入

```java
@Service
@RequiredArgsConstructor
public class BatchService {
    private final UserMapper userMapper;
    private final SqlSessionTemplate sqlSessionTemplate;

    // 方式一：MyBatis-Plus 的 insertBatch（内置分批，推荐）
    @Transactional
    public void batchInsert(List<User> users) {
        userMapper.insertBatch(users, 500); // 每 500 条一批
    }

    // 方式二：手动批处理（精细控制）
    @Transactional
    public void batchInsertManual(List<User> users) {
        int batchSize = 500;
        for (int i = 0; i < users.size(); i += batchSize) {
            int end = Math.min(i + batchSize, users.size());
            List<User> batch = users.subList(i, end);

            // 逐条 insert，利用批量 SqlSession 提升性能
            SqlSession sqlSession = sqlSessionTemplate.getSqlSessionFactory()
                .openSession(ExecutorType.BATCH, false);
            try {
                UserMapper mapper = sqlSession.getMapper(UserMapper.class);
                for (User user : batch) {
                    mapper.insert(user);
                }
                sqlSession.commit();
            } catch (Exception e) {
                sqlSession.rollback();
                throw e;
            } finally {
                sqlSession.close();
            }
        }
    }
}
```

### 4.2 XML 批量操作

```xml
<!-- 批量插入 -->
<insert id="insertBatch">
    INSERT INTO t_user (username, email, phone, status, created_at)
    VALUES
    <foreach collection="list" item="user" separator=",">
        (#{user.username}, #{user.email}, #{user.phone},
         #{user.status}, NOW())
    </foreach>
</insert>

<!-- 批量更新（CASE WHEN 方式） -->
<update id="updateBatch">
    <foreach collection="list" item="user" separator=";">
        UPDATE t_user
        <set>
            <if test="user.status != null">status = #{user.status},</if>
            <if test="user.username != null">username = #{user.username},</if>
            updated_at = NOW()
        </set>
        WHERE id = #{user.id}
    </foreach>
</update>

<!-- 批量 Upsert（INSERT ... ON DUPLICATE KEY UPDATE） -->
<insert id="upsertBatch">
    INSERT INTO t_user (id, username, email, status)
    VALUES
    <foreach collection="list" item="user" separator=",">
        (#{user.id}, #{user.username}, #{user.email}, #{user.status})
    </foreach>
    ON DUPLICATE KEY UPDATE
        username = VALUES(username),
        email = VALUES(email),
        status = VALUES(status),
        updated_at = NOW()
</insert>
```

## 5. 复杂结果映射

### 5.1 关联查询（一对一）

```xml
<resultMap id="ProductDetailMap" type="com.example.project.entity.Product">
    <id column="id" property="id"/>
    <result column="name" property="name"/>
    <result column="price" property="price"/>
    <!-- 关联查询：嵌套 Select -->
    <association property="category"
                 javaType="com.example.project.entity.Category"
                 select="com.example.project.mapper.CategoryMapper.selectById"
                 column="category_id"/>
    <!-- 关联查询：嵌套 ResultMap -->
    <association property="inventory"
                 javaType="com.example.project.entity.Inventory"
                 resultMap="inventoryMap"/>
</resultMap>
```

### 5.2 关联查询（一对多）

```xml
<resultMap id="OrderDetailMap" type="com.example.project.entity.Order">
    <id column="order_id" property="id"/>
    <result column="order_no" property="orderNo"/>
    <result column="total_amount" property="totalAmount"/>

    <!-- 一对多：延迟加载 -->
    <collection property="items"
                ofType="com.example.project.entity.OrderItem"
                select="com.example.project.mapper.OrderItemMapper.selectByOrderId"
                column="order_id"
                fetchType="lazy"/>
</resultMap>
```

### 5.3 多表联查（JOIN）

```xml
<select id="selectOrdersWithUser" resultMap="OrderWithUserMap">
    SELECT
        o.id           AS order_id,
        o.order_no     AS order_no,
        o.total_amount AS order_total_amount,
        o.status       AS order_status,
        u.id           AS user_id,
        u.username     AS user_username,
        u.email        AS user_email
    FROM t_order o
    LEFT JOIN t_user u ON o.user_id = u.id
    WHERE o.deleted = 0
    <if test="userId != null">
        AND o.user_id = #{userId}
    </if>
    ORDER BY o.created_at DESC
</select>

<resultMap id="OrderWithUserMap" type="com.example.project.entity.Order">
    <id column="order_id" property="id"/>
    <result column="order_no" property="orderNo"/>
    <result column="order_total_amount" property="totalAmount"/>
    <result column="order_status" property="status"/>
    <!-- 关联用户信息 -->
    <association property="user" javaType="com.example.project.entity.User">
        <id column="user_id" property="id"/>
        <result column="user_username" property="username"/>
        <result column="user_email" property="email"/>
    </association>
</resultMap>
```

## 6. 动态 SQL

### 6.1 条件判断

```xml
<select id="selectByDynamicCondition" resultMap="BaseResultMap">
    SELECT * FROM t_user
    WHERE deleted = 0
    <choose>
        <when test="condition.type == 'NAME'">
            AND username LIKE CONCAT('%', #{condition.value}, '%')
        </when>
        <when test="condition.type == 'EMAIL'">
            AND email = #{condition.value}
        </when>
        <when test="condition.type == 'PHONE'">
            AND phone = #{condition.value}
        </when>
        <otherwise>
            AND (username LIKE CONCAT('%', #{condition.value}, '%')
                 OR email LIKE CONCAT('%', #{condition.value}, '%'))
        </otherwise>
    </choose>
</select>
```

### 6.2 循环与遍历

```xml
<select id="selectByIds" resultMap="BaseResultMap">
    SELECT * FROM t_user
    WHERE id IN
    <foreach collection="ids" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
    ORDER BY FIELD(id,
    <foreach collection="ids" item="id" separator=",">
        #{id}
    </foreach>
    )
</select>
```

### 6.3 SQL 片段复用

```xml
<!-- 定义可复用片段 -->
<sql id="userColumns">
    id, username, email, phone, status,
    created_at, updated_at
</sql>

<sql id="userWhere">
    <where>
        deleted = 0
        <if test="keyword != null and keyword != ''">
            AND (username LIKE CONCAT('%', #{keyword}, '%')
                 OR email LIKE CONCAT('%', #{keyword}, '%'))
        </if>
        <if test="status != null">
            AND status = #{status}
        </if>
    </where>
</sql>

<!-- 使用片段 -->
<select id="selectList" resultMap="BaseResultMap">
    SELECT <include refid="userColumns"/>
    FROM t_user
    <include refid="userWhere"/>
    ORDER BY created_at DESC
</select>

<select id="count" resultType="long">
    SELECT COUNT(*) FROM t_user
    <include refid="userWhere"/>
</select>
```

### 6.4 动态表名 / 动态列名

```java
// 分表场景：按年份分表 t_order_2024, t_order_2025
// 方式一：表名动态传入
List<Order> selectByYearAndUserId(@Param("year") int year,
                                  @Param("userId") Long userId);
```

```xml
<select id="selectByYearAndUserId" resultMap="BaseResultMap">
    SELECT * FROM t_order_${year}
    WHERE user_id = #{userId}
      AND deleted = 0
</select>
<!-- 注意：${} 字符串拼接，有 SQL 注入风险，仅用于系统内部分表 -->
```

## 7. 分页

### 7.1 MyBatis-Plus 分页插件

```java
@Configuration
public class MyBatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();

        PaginationInnerInterceptor pagination = new PaginationInnerInterceptor(DbType.MYSQL);
        pagination.setMaxLimit(500L);               // 最大分页限制
        pagination.setOverflow(false);              // 溢出总页数则返回首页
        interceptor.addInnerInterceptor(pagination);

        // 乐观锁插件
        interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor());

        // 防全表更新/删除拦截器
        interceptor.addInnerInterceptor(new BlockAttackInnerInterceptor());

        return interceptor;
    }
}
```

### 7.2 标准分页查询

```java
@Override
public IPage<User> getUsersByPage(int pageNum, int pageSize, UserQueryDTO query) {
    Page<User> page = Page.of(pageNum, pageSize);

    LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<>();
    wrapper.like(StringUtils.hasText(query.getKeyword()),
                 User::getUsername, query.getKeyword());

    return userMapper.selectPage(page, wrapper);
    // page.getRecords()  → 当前页数据
    // page.getTotal()    → 总记录数
    // page.getPages()    → 总页数
    // page.getCurrent()  → 当前页码
}
```

### 7.3 自定义分页 SQL（多表 JOIN）

```xml
<select id="selectUserPage" resultMap="BaseResultMap">
    SELECT u.* FROM t_user u
    LEFT JOIN t_user_role ur ON u.id = ur.user_id
    WHERE u.deleted = 0
    <if test="query.roleId != null">
        AND ur.role_id = #{query.roleId}
    </if>
    <if test="query.keyword != null and query.keyword != ''">
        AND (u.username LIKE CONCAT('%', #{query.keyword}, '%')
             OR u.email LIKE CONCAT('%', #{query.keyword}, '%'))
    </if>
    ORDER BY u.created_at DESC
</select>
```

```java
// Mapper 接口：第一个参数必须是 Page
IPage<User> selectUserPage(Page<User> page, @Param("query") UserQueryDTO query);
```

## 8. 性能优化

### 8.1 避免 N+1 查询

```java
// ❌ N+1 问题：先查主表，再循环查子表
List<User> users = userMapper.selectList(null);
users.forEach(u -> u.setRoles(roleMapper.selectByUserId(u.getId())));

// ✅ 方案一：一次性 JOIN 查询
List<User> users = userMapper.selectAllWithRoles();

// ✅ 方案二：批量查询子表后内存组装
List<Long> userIds = users.stream().map(User::getId).toList();
List<Role> allRoles = roleMapper.selectByUserIds(userIds);
Map<Long, List<Role>> roleMap = allRoles.stream()
    .collect(Collectors.groupingBy(Role::getUserId));
users.forEach(u -> u.setRoles(roleMap.getOrDefault(u.getId(), List.of())));
```

### 8.2 避免 SELECT *

```java
// ✅ 指定需要的列
LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<>();
wrapper.select(User::getId, User::getUsername, User::getEmail);

// 或在 XML 中明确列出列名
<select id="selectIdAndName" resultMap="SimpleResultMap">
    SELECT id, username FROM t_user WHERE deleted = 0
</select>
```

### 8.3 索引友好的查询

```java
// ❌ 函数包裹字段会导致索引失效
wrapper.apply("DATE(created_at) = {0}", LocalDate.now());

// ✅ 使用范围查询利用索引
LocalDate today = LocalDate.now();
wrapper.ge(User::getCreatedAt, today.atStartOfDay())
       .lt(User::getCreatedAt, today.plusDays(1).atStartOfDay());
```

## 9. 分库分表（ShardingSphere 集成）

```java
// 分库分表后 MyBatis-Plus 用法不变，分片规则由 ShardingSphere 处理

@Entity
@TableName("t_order") // 逻辑表名
@Data
public class Order {
    @TableId(type = IdType.ASSIGN_ID) // 雪花算法 ID
    private Long id;
    private Long userId; // 分片键
    private BigDecimal amount;
}

// Service 代码不变，ShardingSphere 自动路由
@Override
public Order getOrderById(Long id) {
    return orderMapper.selectById(id);
}

@Override
public List<Order> getUserOrders(Long userId) {
    return orderMapper.selectList(
        new LambdaQueryWrapper<Order>().eq(Order::getUserId, userId)
    );
}
```

## 10. Mapper 编写检查清单

- [ ] Mapper 接口使用 `@Mapper` 注解
- [ ] 继承 `BaseMapper<T>` 获得基础 CRUD 能力
- [ ] 自定义方法放在 XML 或注解中
- [ ] XML 文件放在 `src/main/resources/mapper/` 下
- [ ] 复杂条件使用 `LambdaQueryWrapper`（类型安全）
- [ ] 动态 SQL 中 `#{}` 用于参数绑定，`${}` 仅用于表名/列名
- [ ] 多表关联优先使用 JOIN 而非嵌套 Select（避免 N+1）
- [ ] 查询时避免 `SELECT *`，明确列出需要的列
- [ ] WHERE 条件保证索引可用（避免函数包裹索引列）
- [ ] 批量操作使用 `insertBatch`，注意分批大小（500/批）
- [ ] 配置分页插件（PaginationInnerInterceptor）
- [ ] Entity 中使用 `@TableLogic` 标记逻辑删除字段
- [ ] Entity 中配置自动填充（`createdAt`、`updatedAt`）
- [ ] 禁止在循环中执行单个 insert/update（使用批量操作）
- [ ] 禁止在 Mapper 中编写业务逻辑（纯数据访问）
