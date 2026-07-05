# Entity（实体）设计规范

> 适用范围：MyBatis-Plus 3.5+ 与 JPA/Hibernate 6+，两者方案并行提供，项目二选一。

---

## 1. MyBatis-Plus 实体方案（推荐）

### 1.1 基础实体模板

```java
package com.example.project.entity;

import com.baomidou.mybatisplus.annotation.*;
import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

@Data
@TableName("sys_user")
public class UserPO implements Serializable {
    private static final long serialVersionUID = 1L;

    @TableId(type = IdType.ASSIGN_ID)
    private Long id;

    @TableField("username")
    private String username;

    @TableField("password")
    private String password;

    @TableField("phone")
    private String phone;

    @TableField("email")
    private String email;

    @TableField("gender")
    private Integer gender;

    @TableField("birthday")
    private LocalDate birthday;

    @TableField("status")
    private Integer status;

    @TableField("dept_id")
    private Long deptId;

    @TableLogic
    @TableField("is_deleted")
    private Integer deleted;

    @TableField(value = "create_time", fill = FieldFill.INSERT)
    private LocalDateTime createTime;

    @TableField(value = "create_by", fill = FieldFill.INSERT)
    private String createBy;

    @TableField(value = "update_time", fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;

    @TableField(value = "update_by", fill = FieldFill.INSERT_UPDATE)
    private String updateBy;
}
```

### 1.2 主键策略

| 策略 | 枚举值 | 说明 | 适用场景 |
|------|--------|------|----------|
| 雪花算法 | `IdType.ASSIGN_ID` | 默认策略，Long 类型分布式 ID | **推荐**，通用场景 |
| UUID | `IdType.ASSIGN_UUID` | String 类型 UUID | 需要非数字主键的场景 |
| 自增 | `IdType.AUTO` | 数据库自增 | 单库小规模项目 |
| 手动输入 | `IdType.INPUT` | 手动设置 ID | 从其他系统导入数据 |
| 无主键 | `IdType.NONE` | 无主键 | 极少使用 |

```java
// 推荐配置
@TableId(type = IdType.ASSIGN_ID)
private Long id;

// 字符串主键
@TableId(type = IdType.ASSIGN_UUID)
private String id;

// 自增主键
@TableId(type = IdType.AUTO)
private Integer id;
```

### 1.3 字段映射注解

```java
// 字段名与数据库列名不一致时使用
@TableField("user_name")
private String username;

// 非数据库字段
@TableField(exist = false)
private String deptName;

// 查询时不返回该字段（大文本等）
@TableField(select = false)
private String remark;

// 插入时自动填充
@TableField(fill = FieldFill.INSERT)
private LocalDateTime createTime;

// 插入和更新时自动填充
@TableField(fill = FieldFill.INSERT_UPDATE)
private LocalDateTime updateTime;

// JSON 字段处理（MySQL 5.7+）
@TableField(typeHandler = JacksonTypeHandler.class)
private List<String> tags;

// 枚举字段
@TableField("status")
private UserStatus status; // 需配合 typeHandler 或枚举处理器
```

### 1.4 自动填充处理器

```java
package com.example.project.config;

import com.baomidou.mybatisplus.core.handlers.MetaObjectHandler;
import lombok.extern.slf4j.Slf4j;
import org.apache.ibatis.reflection.MetaObject;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;

@Slf4j
@Component
public class MyMetaObjectHandler implements MetaObjectHandler {

    @Override
    public void insertFill(MetaObject metaObject) {
        log.debug("自动填充 insert 字段");
        String currentUser = getCurrentUser();
        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());
        this.strictInsertFill(metaObject, "createBy", String.class, currentUser);
        this.strictInsertFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
        this.strictInsertFill(metaObject, "updateBy", String.class, currentUser);
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        log.debug("自动填充 update 字段");
        String currentUser = getCurrentUser();
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
        this.strictUpdateFill(metaObject, "updateBy", String.class, currentUser);
    }

    private String getCurrentUser() {
        try {
            // 从 SecurityContext 或自定义 ThreadLocal 获取当前用户
            return SecurityContextHolder.getContext().getUsername();
        } catch (Exception e) {
            return "SYSTEM";
        }
    }
}
```

### 1.5 逻辑删除

```java
// 全局逻辑删除配置（application.yml）
mybatis-plus:
  global-config:
    db-config:
      logic-delete-field: deleted
      logic-delete-value: 1      # 已删除
      logic-not-delete-value: 0   # 未删除

// 实体字段标注
@TableLogic
@TableField("is_deleted")
private Integer deleted;
```

逻辑删除效果：
- `mapper.deleteById(1L)` → UPDATE SET `is_deleted` = 1 WHERE id = 1
- `mapper.selectList(null)` → WHERE `is_deleted` = 0
- 需要物理删除时，使用 `DeleteWrapper` 或直接 XML 写 DELETE

### 1.6 通用 BaseEntity

```java
package com.example.project.entity;

import com.baomidou.mybatisplus.annotation.*;
import lombok.Data;

import java.io.Serializable;
import java.time.LocalDateTime;

@Data
public abstract class BaseEntity implements Serializable {
    private static final long serialVersionUID = 1L;

    @TableId(type = IdType.ASSIGN_ID)
    private Long id;

    @TableLogic
    @TableField("is_deleted")
    private Integer deleted;

    @TableField(value = "create_time", fill = FieldFill.INSERT)
    private LocalDateTime createTime;

    @TableField(value = "create_by", fill = FieldFill.INSERT)
    private String createBy;

    @TableField(value = "update_time", fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;

    @TableField(value = "update_by", fill = FieldFill.INSERT_UPDATE)
    private String updateBy;

    @Version
    @TableField("version")
    private Integer version;
}

// 使用时继承
@Data
@EqualsAndHashCode(callSuper = true)
@TableName("sys_user")
public class UserPO extends BaseEntity {
    @TableField("username")
    private String username;

    @TableField("phone")
    private String phone;
}
```

### 1.7 乐观锁

```java
// 实体字段
@Version
@TableField("version")
private Integer version;

// application.yml
mybatis-plus:
  global-config:
    db-config:
      logic-delete-field: deleted
      logic-delete-value: 1
      logic-not-delete-value: 0

// 配置插件
@Configuration
public class MybatisPlusConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor());
        return interceptor;
    }
}
```

---

## 2. JPA / Hibernate 实体方案

### 2.1 基础实体模板

```java
package com.example.project.entity;

import jakarta.persistence.*;
import lombok.Data;
import org.hibernate.annotations.Comment;
import org.hibernate.annotations.SQLDelete;
import org.hibernate.annotations.Where;

import java.io.Serializable;
import java.time.LocalDateTime;

@Data
@Entity
@Table(name = "sys_user",
       indexes = {
           @Index(name = "idx_username", columnList = "username"),
           @Index(name = "idx_phone", columnList = "phone"),
           @Index(name = "idx_dept_id", columnList = "dept_id")
       })
@SQLDelete(sql = "UPDATE sys_user SET is_deleted = 1 WHERE id = ?")
@Where(clause = "is_deleted = 0")
public class UserPO implements Serializable {
    private static final long serialVersionUID = 1L;

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Comment("主键ID")
    private Long id;

    @Column(name = "username", length = 50, nullable = false)
    @Comment("用户名")
    private String username;

    @Column(name = "password", length = 255, nullable = false)
    @Comment("密码")
    private String password;

    @Column(name = "phone", length = 20)
    @Comment("手机号")
    private String phone;

    @Column(name = "email", length = 100)
    @Comment("邮箱")
    private String email;

    @Column(name = "gender")
    @Comment("性别: 0-未知 1-男 2-女")
    private Integer gender;

    @Column(name = "status", nullable = false)
    @Comment("状态: 0-禁用 1-启用")
    private Integer status;

    @Column(name = "is_deleted", nullable = false)
    @Comment("逻辑删除: 0-未删除 1-已删除")
    private Integer deleted = 0;

    @Column(name = "create_time", nullable = false, updatable = false)
    @Comment("创建时间")
    private LocalDateTime createTime;

    @Column(name = "create_by", length = 50, updatable = false)
    @Comment("创建人")
    private String createBy;

    @Column(name = "update_time")
    @Comment("更新时间")
    private LocalDateTime updateTime;

    @Column(name = "update_by", length = 50)
    @Comment("更新人")
    private String updateBy;

    @Version
    @Column(name = "version")
    @Comment("乐观锁版本号")
    private Integer version;
}
```

### 2.2 主键生成策略

| 策略 | 说明 | 数据库 |
|------|------|--------|
| `GenerationType.IDENTITY` | 自增 | MySQL, SQL Server |
| `GenerationType.SEQUENCE` | 序列 | Oracle, PostgreSQL |
| `GenerationType.TABLE` | 键表 | 通用但不推荐 |
| `GenerationType.UUID` | UUID | 通用 |
| `GenerationType.AUTO` | 自动选择 | 默认 |

```java
// 自增
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;

// 序列（PostgreSQL）
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "user_seq")
@SequenceGenerator(name = "user_seq", sequenceName = "seq_user_id", allocationSize = 1)
private Long id;

// UUID
@Id
@GeneratedValue(strategy = GenerationType.UUID)
private String id;
```

### 2.3 字段映射

```java
// 排除字段（不映射到数据库）
@Transient
private String extraInfo;

// 大文本
@Lob
@Column(columnDefinition = "TEXT")
private String content;

// 枚举
@Enumerated(EnumType.STRING)
@Column(name = "status")
private UserStatus status;

// 时间戳
@Temporal(TemporalType.TIMESTAMP)
private Date createTime;

// JSON 映射
@Column(columnDefinition = "JSON")
private String attributes; // 需手动序列化，或用 Hibernate Types 扩展

// 精度设置
@Column(precision = 10, scale = 2)
private BigDecimal amount;

// 唯一约束
@Column(unique = true)
private String username;
```

### 2.4 实体生命周期回调

```java
@Data
@Entity
@Table(name = "sys_user")
public class UserPO {

    @PrePersist
    public void prePersist() {
        this.createTime = LocalDateTime.now();
        this.updateTime = LocalDateTime.now();
        if (this.deleted == null) {
            this.deleted = 0;
        }
    }

    @PreUpdate
    public void preUpdate() {
        this.updateTime = LocalDateTime.now();
    }

    @PostPersist
    public void postPersist() {
        // 插入后的回调（如发消息、刷新缓存）
    }

    @PostUpdate
    public void postUpdate() {
        // 更新后的回调
    }

    @PostRemove
    public void postRemove() {
        // 删除后的回调
    }

    @PostLoad
    public void postLoad() {
        // 查询加载后的回调（一般不推荐加业务逻辑）
    }
}
```

### 2.5 JPA 审计（Auditing）

```java
// 启用 JPA 审计
@Configuration
@EnableJpaAuditing  // 或 @EnableJpaAuditing(auditorAwareRef = "auditorProvider")
public class JpaConfig {

    @Bean
    public AuditorAware<String> auditorProvider() {
        return () -> {
            try {
                return Optional.ofNullable(SecurityContextHolder.getContext().getUsername());
            } catch (Exception e) {
                return Optional.of("SYSTEM");
            }
        };
    }
}

// BaseEntity 审计基类
@Data
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class AuditableEntity {

    @CreatedDate
    @Column(name = "create_time", nullable = false, updatable = false)
    private LocalDateTime createTime;

    @CreatedBy
    @Column(name = "create_by", length = 50, updatable = false)
    private String createBy;

    @LastModifiedDate
    @Column(name = "update_time")
    private LocalDateTime updateTime;

    @LastModifiedBy
    @Column(name = "update_by", length = 50)
    private String updateBy;
}
```

### 2.6 关联映射

```java
// 多对一：多个用户属于一个部门
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "dept_id", foreignKey = @ForeignKey(ConstraintMode.NO_CONSTRAINT))
private DeptPO dept;

// 一对多：一个部门有多个用户
@OneToMany(mappedBy = "dept", fetch = FetchType.LAZY)
private List<UserPO> users;

// 多对多：用户和角色
@ManyToMany(fetch = FetchType.LAZY)
@JoinTable(
    name = "sys_user_role",
    joinColumns = @JoinColumn(name = "user_id"),
    inverseJoinColumns = @JoinColumn(name = "role_id"),
    foreignKey = @ForeignKey(ConstraintMode.NO_CONSTRAINT),
    inverseForeignKey = @ForeignKey(ConstraintMode.NO_CONSTRAINT)
)
private List<RolePO> roles;
```

> **注意**：生产环境建议使用 NO_CONSTRAINT 避免级联问题；复杂查询走 MyBatis-Plus XML 而非 JPA 关联。

---

## 3. 数据库表设计 DDL 示例

```sql
CREATE TABLE `sys_user` (
    `id`             BIGINT       NOT NULL COMMENT '主键ID',
    `username`       VARCHAR(50)  NOT NULL COMMENT '用户名',
    `password`       VARCHAR(255) NOT NULL COMMENT '密码',
    `phone`          VARCHAR(20)  DEFAULT NULL COMMENT '手机号',
    `email`          VARCHAR(100) DEFAULT NULL COMMENT '邮箱',
    `gender`         TINYINT      DEFAULT 0  COMMENT '性别: 0-未知 1-男 2-女',
    `birthday`       DATE         DEFAULT NULL COMMENT '生日',
    `status`         TINYINT      NOT NULL DEFAULT 1 COMMENT '状态: 0-禁用 1-启用',
    `dept_id`        BIGINT       DEFAULT NULL COMMENT '部门ID',
    `is_deleted`     TINYINT      NOT NULL DEFAULT 0 COMMENT '逻辑删除: 0-未删除 1-已删除',
    `version`        INT          NOT NULL DEFAULT 0 COMMENT '乐观锁版本号',
    `create_time`    DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    `create_by`      VARCHAR(50)  DEFAULT NULL COMMENT '创建人',
    `update_time`    DATETIME     DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    `update_by`      VARCHAR(50)  DEFAULT NULL COMMENT '更新人',
    PRIMARY KEY (`id`),
    UNIQUE KEY `uk_username` (`username`),
    KEY `idx_phone` (`phone`),
    KEY `idx_dept_id` (`dept_id`),
    KEY `idx_create_time` (`create_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='系统用户表';
```

---

## 4. 类型映射对照表

### 4.1 核心类型

| Java 类型 | MySQL 类型 | 说明 |
|-----------|-----------|------|
| `Long` | `BIGINT` | 主键，推荐雪花算法 |
| `Integer` | `INT` / `TINYINT` | 状态、标识位 |
| `String` | `VARCHAR(n)` | 变长字符串 |
| `String` | `TEXT` / `LONGTEXT` | 大文本 |
| `Boolean` | `TINYINT(1)` | MyBatis-Plus 自动转换 |
| `BigDecimal` | `DECIMAL(M,D)` | 金额 |
| `LocalDate` | `DATE` | 日期 |
| `LocalDateTime` | `DATETIME(3)` | 时间戳 |
| `LocalTime` | `TIME` | 时间 |
| `byte[]` | `BLOB` | 二进制数据 |
| `Enum` | `VARCHAR / INT` | 配合 `typeHandler` 或 `@EnumValue` |

### 4.2 MyBatis-Plus 3.5+ 自动类型转换

MyBatis-Plus 3.5+ 默认支持 `LocalDate`、`LocalDateTime`、`LocalTime`，无需额外配置。

```java
// application.yml 中确认时区
spring:
  jackson:
    date-format: yyyy-MM-dd HH:mm:ss
    time-zone: GMT+8
```

---

## 5. Lombok 最佳实践

### 5.1 推荐组合

```java
// 实体：需要 setter / getter / toString
@Data

// 继承父类需加上
@Data
@EqualsAndHashCode(callSuper = true)
@ToString(callSuper = true)

// 需要建造者模式
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor

// 只需要 getter（如 VO）
@Getter
@Setter
```

### 5.2 避免使用

| 注解 | 原因 |
|------|------|
| `@Data` on JPA entity with associations | 可能触发懒加载，导致 `toString`/`equals`/`hashCode` 产生 N+1 查询 |
| `@EqualsAndHashCode` on entity with `SEQUENCE` generator | ID 在 persist 前为 null，导致 equals 失效 |
| `@Builder` on entity with default values | Builder 会覆盖默认值 |

### 5.3 实体推荐配置

```java
@Data
@Entity
@Table(name = "sys_user")
@EqualsAndHashCode(onlyExplicitlyIncluded = true) // 只用 ID 判等
public class UserPO {
    @Id
    @EqualsAndHashCode.Include  // 只基于 ID 判断相等
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @ToString.Exclude  // 排除懒加载字段
    private DeptPO dept;
}
```

---

## 6. 实体设计检查清单

- [ ] 实体类名以 `PO` 结尾（MyBatis-Plus 方案）
- [ ] 实现 `Serializable` 接口（缓存/序列化场景）
- [ ] 使用 `@TableName` 显式指定表名
- [ ] 主键使用 `@TableId(type = IdType.ASSIGN_ID)` 雪花算法
- [ ] 审计字段配置自动填充
- [ ] 逻辑删除字段配置 `@TableLogic`
- [ ] 敏感字段不输出到日志（`toString` 排除 `password`）
- [ ] 创建 `BaseEntity` 基类，避免重复代码
- [ ] 建立合理的数据库索引，并在实体上注明
- [ ] `BigDecimal` 不使用 `float` / `double` 映射
- [ ] 时间类型统一使用 `LocalDateTime`（Java 8+）
