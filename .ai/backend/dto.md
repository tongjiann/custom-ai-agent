# DTO（数据传输对象）设计规范

## 1. 分层对象定义

### 1.1 概念区分

| 缩写 | 全称 | 用途 | 示例 |
|------|------|------|------|
| **DTO** | Data Transfer Object | 层间数据传输，主要用于 Controller ↔ Service | `UserCreateDTO` |
| **VO** | View Object | 视图层展示，直接返回给前端 | `UserDetailVO` |
| **BO** | Business Object | 业务逻辑层内部使用，封装复杂业务模型 | `OrderSummaryBO` |
| **PO** | Persistent Object | 持久层实体，与数据库表一一映射 | `UserPO` |
| **Query** | Query Object | 封装查询参数，用于分页/列表查询 | `UserPageQuery` |

### 1.2 职责边界

```
前端 → [VO] → Controller
Controller → [DTO] → Service
Service → [BO] → Service 内部
Service → [PO] → Mapper/Repository → 数据库
```

- **禁止** VO 直接出现在 Service 层
- **禁止** PO 直接暴露到 Controller 层
- **推荐** 不同场景使用不同 DTO，避免一个 DTO 复用多个接口

---

## 2. 命名约定

### 2.1 DTO 命名模式

```
{Entity}{Action}{DTO}
```

| 场景 | 命名 | 示例 |
|------|------|------|
| 创建 | `{Entity}CreateDTO` | `UserCreateDTO` |
| 更新 | `{Entity}UpdateDTO` | `UserUpdateDTO` |
| 列表查询 | `{Entity}PageQuery` | `UserPageQuery` |
| 详情查询 | `{Entity}Query` | `UserQuery` |
| 批量操作 | `{Entity}BatchDTO` | `UserBatchDeleteDTO` |
| 导出 | `{Entity}ExportDTO` | `OrderExportDTO` |
| 导入 | `{Entity}ImportDTO` | `ProductImportDTO` |

### 2.2 VO 命名模式

```
{Entity}{Scenario}VO
```

| 场景 | 命名 | 示例 |
|------|------|------|
| 详情 | `{Entity}DetailVO` | `UserDetailVO` |
| 列表项 | `{Entity}ItemVO` | `UserItemVO` |
| 下拉选项 | `{Entity}OptionVO` | `DeptOptionVO` |
| 统计 | `{Entity}StatVO` | `OrderStatVO` |

---

## 3. DTO 代码模板

### 3.1 创建 DTO

```java
package com.example.project.dto.user;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.*;
import lombok.Data;
import org.hibernate.validator.constraints.Length;

import java.time.LocalDate;

@Data
@Schema(description = "用户创建请求")
public class UserCreateDTO {

    @NotBlank(message = "用户名不能为空")
    @Length(min = 2, max = 50, message = "用户名长度为2-50个字符")
    @Schema(description = "用户名", example = "zhangsan", requiredMode = Schema.RequiredMode.REQUIRED)
    private String username;

    @NotBlank(message = "密码不能为空")
    @Pattern(regexp = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d).{8,32}$",
             message = "密码需包含大小写字母和数字，长度8-32位")
    @Schema(description = "密码", example = "Abc12345", requiredMode = Schema.RequiredMode.REQUIRED)
    private String password;

    @NotBlank(message = "手机号不能为空")
    @Pattern(regexp = "^1[3-9]\\d{9}$", message = "手机号格式不正确")
    @Schema(description = "手机号", example = "13800138000")
    private String phone;

    @Email(message = "邮箱格式不正确")
    @Schema(description = "邮箱", example = "zhangsan@example.com")
    private String email;

    @NotNull(message = "性别不能为空")
    @Schema(description = "性别: 0-未知, 1-男, 2-女", example = "1")
    private Integer gender;

    @Past(message = "生日必须为过去的日期")
    @Schema(description = "生日", example = "1990-01-01")
    private LocalDate birthday;

    @NotNull(message = "部门ID不能为空")
    @Schema(description = "所属部门ID", example = "1001")
    private Long deptId;

    @Schema(description = "角色ID列表", example = "[1, 2, 3]")
    private List<Long> roleIds;
}
```

### 3.2 更新 DTO

```java
package com.example.project.dto.user;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.*;
import lombok.Data;

@Data
@Schema(description = "用户更新请求")
public class UserUpdateDTO {

    @NotNull(message = "用户ID不能为空")
    @Schema(description = "用户ID", example = "1", requiredMode = Schema.RequiredMode.REQUIRED)
    private Long id;

    @Length(max = 50, message = "用户名最大50个字符")
    @Schema(description = "用户名", example = "zhangsan_new")
    private String username;

    @Pattern(regexp = "^1[3-9]\\d{9}$", message = "手机号格式不正确")
    @Schema(description = "手机号", example = "13800138000")
    private String phone;

    @Email(message = "邮箱格式不正确")
    @Schema(description = "邮箱", example = "zhangsan@example.com")
    private String email;

    @Schema(description = "性别: 0-未知, 1-男, 2-女", example = "1")
    private Integer gender;

    @Schema(description = "所属部门ID", example = "1001")
    private Long deptId;

    @Schema(description = "角色ID列表", example = "[1, 2, 3]")
    private List<Long> roleIds;
}
```

### 3.3 分页查询对象

```java
package com.example.project.dto.common;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import lombok.Data;

import java.util.List;

@Data
@Schema(description = "分页查询基类")
public class PageQuery {

    @Min(value = 1, message = "页码最小为1")
    @Schema(description = "当前页码", example = "1", defaultValue = "1")
    private Integer pageNum = 1;

    @Min(value = 1, message = "每页数量最小为1")
    @Max(value = 200, message = "每页数量最大为200")
    @Schema(description = "每页数量", example = "10", defaultValue = "10")
    private Integer pageSize = 10;

    @Schema(description = "排序字段", example = "createTime")
    private String orderBy;

    @Schema(description = "是否升序", example = "false", defaultValue = "false")
    private Boolean asc = false;

    // 计算 MyBatis-Plus 分页所需要的起始偏移
    public int getOffset() {
        return (pageNum - 1) * pageSize;
    }
}
```

```java
package com.example.project.dto.user;

import io.swagger.v3.oas.annotations.media.Schema;
import lombok.Data;
import lombok.EqualsAndHashCode;

@Data
@EqualsAndHashCode(callSuper = true)
@Schema(description = "用户分页查询")
public class UserPageQuery extends PageQuery {

    @Schema(description = "用户名（模糊查询）")
    private String username;

    @Schema(description = "手机号（精确查询）")
    private String phone;

    @Schema(description = "状态: 0-禁用, 1-启用")
    private Integer status;

    @Schema(description = "部门ID")
    private Long deptId;

    @Schema(description = "创建时间范围-开始", example = "2024-01-01")
    private String createTimeStart;

    @Schema(description = "创建时间范围-结束", example = "2024-12-31")
    private String createTimeEnd;
}
```

---

## 4. VO 代码模板

### 4.1 列表项 VO

```java
package com.example.project.vo.user;

import io.swagger.v3.oas.annotations.media.Schema;
import lombok.Data;

import java.time.LocalDateTime;

@Data
@Schema(description = "用户列表项")
public class UserItemVO {

    @Schema(description = "用户ID")
    private Long id;

    @Schema(description = "用户名")
    private String username;

    @Schema(description = "手机号")
    private String phone;

    @Schema(description = "邮箱")
    private String email;

    @Schema(description = "性别描述")
    private String genderName;

    @Schema(description = "状态: 0-禁用, 1-启用")
    private Integer status;

    @Schema(description = "部门名称")
    private String deptName;

    @Schema(description = "创建时间")
    private LocalDateTime createTime;
}
```

### 4.2 详情 VO

```java
package com.example.project.vo.user;

import io.swagger.v3.oas.annotations.media.Schema;
import lombok.Data;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;

@Data
@Schema(description = "用户详情")
public class UserDetailVO {

    @Schema(description = "用户ID")
    private Long id;

    @Schema(description = "用户名")
    private String username;

    @Schema(description = "手机号")
    private String phone;

    @Schema(description = "邮箱")
    private String email;

    @Schema(description = "性别: 0-未知, 1-男, 2-女")
    private Integer gender;

    @Schema(description = "生日")
    private LocalDate birthday;

    @Schema(description = "状态: 0-禁用, 1-启用")
    private Integer status;

    @Schema(description = "部门信息")
    private DeptInfo dept;

    @Schema(description = "角色列表")
    private List<RoleInfo> roles;

    @Schema(description = "创建人")
    private String createBy;

    @Schema(description = "创建时间")
    private LocalDateTime createTime;

    @Schema(description = "更新人")
    private String updateBy;

    @Schema(description = "更新时间")
    private LocalDateTime updateTime;

    @Data
    @Schema(description = "部门信息")
    public static class DeptInfo {
        @Schema(description = "部门ID")
        private Long id;
        @Schema(description = "部门名称")
        private String name;
    }

    @Data
    @Schema(description = "角色信息")
    public static class RoleInfo {
        @Schema(description = "角色ID")
        private Long id;
        @Schema(description = "角色名称")
        private String name;
        @Schema(description = "角色编码")
        private String code;
    }
}
```

---

## 5. DTO 与 VO 转换

### 5.1 MapStruct 依赖

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.5.5.Final</version>
</dependency>
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct-processor</artifactId>
    <version>1.5.5.Final</version>
    <scope>provided</scope>
</dependency>
```

### 5.2 Converter 接口

```java
package com.example.project.converter;

import com.example.project.dto.user.UserCreateDTO;
import com.example.project.dto.user.UserUpdateDTO;
import com.example.project.entity.UserPO;
import com.example.project.vo.user.UserDetailVO;
import com.example.project.vo.user.UserItemVO;
import org.mapstruct.*;
import org.mapstruct.factory.Mappers;

import java.util.List;

@Mapper(componentModel = "spring",
        unmappedTargetPolicy = ReportingPolicy.IGNORE,
        nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
public interface UserConverter {

    // DTO → PO
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "password", source = "password")
    @Mapping(target = "deleted", constant = "0")
    @Mapping(target = "createTime", ignore = true)
    @Mapping(target = "updateTime", ignore = true)
    UserPO toEntity(UserCreateDTO dto);

    // DTO → PO（更新，跳过 null）
    @Mapping(target = "password", ignore = true)
    @Mapping(target = "deleted", ignore = true)
    @Mapping(target = "createTime", ignore = true)
    @Mapping(target = "updateTime", ignore = true)
    void updateEntity(@MappingTarget UserPO target, UserUpdateDTO source);

    // PO → VO（列表）
    @Mapping(target = "genderName", expression = "java(convertGender(po.getGender()))")
    UserItemVO toItemVO(UserPO po);

    List<UserItemVO> toItemVOList(List<UserPO> poList);

    // PO → VO（详情）
    UserDetailVO toDetailVO(UserPO po);

    // 自定义方法
    default String convertGender(Integer gender) {
        return switch (gender) {
            case 1 -> "男";
            case 2 -> "女";
            default -> "未知";
        };
    }
}
```

### 5.3 组合转换

```java
@Mapper(componentModel = "spring",
        unmappedTargetPolicy = ReportingPolicy.IGNORE)
public interface UserConverter {

    @Mapping(target = "dept", source = "po", qualifiedByName = "buildDeptInfo")
    @Mapping(target = "roles", source = "roles")
    UserDetailVO toDetailVO(UserPO po, List<RolePO> roles);

    @Named("buildDeptInfo")
    default UserDetailVO.DeptInfo buildDeptInfo(UserPO po) {
        if (po.getDeptId() == null) {
            return null;
        }
        UserDetailVO.DeptInfo info = new UserDetailVO.DeptInfo();
        info.setId(po.getDeptId());
        return info;
    }
}
```

---

## 6. 统一响应包装

### 6.1 通用响应对象

```java
package com.example.project.dto.common;

import com.fasterxml.jackson.annotation.JsonInclude;
import io.swagger.v3.oas.annotations.media.Schema;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
@JsonInclude(JsonInclude.Include.NON_NULL)
@Schema(description = "统一响应")
public class R<T> {

    @Schema(description = "状态码", example = "200")
    private int code;

    @Schema(description = "消息", example = "操作成功")
    private String message;

    @Schema(description = "数据")
    private T data;

    @Schema(description = "时间戳")
    private long timestamp = System.currentTimeMillis();

    public static <T> R<T> ok() {
        return new R<>(200, "操作成功", null);
    }

    public static <T> R<T> ok(T data) {
        return new R<>(200, "操作成功", data);
    }

    public static <T> R<T> ok(String message, T data) {
        return new R<>(200, message, data);
    }

    public static <T> R<T> fail(String message) {
        return new R<>(500, message, null);
    }

    public static <T> R<T> fail(int code, String message) {
        return new R<>(code, message, null);
    }
}
```

### 6.2 分页响应

```java
package com.example.project.dto.common;

import io.swagger.v3.oas.annotations.media.Schema;
import lombok.Data;

import java.util.Collections;
import java.util.List;
import java.util.function.Function;
import java.util.stream.Collectors;

@Data
@Schema(description = "分页结果")
public class PageResult<T> {

    @Schema(description = "总记录数")
    private long total;

    @Schema(description = "当前页码")
    private int pageNum;

    @Schema(description = "每页数量")
    private int pageSize;

    @Schema(description = "总页数")
    private int totalPages;

    @Schema(description = "数据列表")
    private List<T> records;

    public static <T> PageResult<T> empty(PageQuery query) {
        PageResult<T> result = new PageResult<>();
        result.setTotal(0);
        result.setPageNum(query.getPageNum());
        result.setPageSize(query.getPageSize());
        result.setTotalPages(0);
        result.setRecords(Collections.emptyList());
        return result;
    }

    public static <T> PageResult<T> of(long total, PageQuery query, List<T> records) {
        PageResult<T> result = new PageResult<>();
        result.setTotal(total);
        result.setPageNum(query.getPageNum());
        result.setPageSize(query.getPageSize());
        result.setTotalPages((int) Math.ceil((double) total / query.getPageSize()));
        result.setRecords(records);
        return result;
    }

    public <U> PageResult<U> map(Function<? super T, ? extends U> converter) {
        PageResult<U> converted = new PageResult<>();
        converted.setTotal(this.total);
        converted.setPageNum(this.pageNum);
        converted.setPageSize(this.pageSize);
        converted.setTotalPages(this.totalPages);
        converted.setRecords(this.records.stream().map(converter).collect(Collectors.toList()));
        return converted;
    }
}
```

---

## 7. 校验注解速查表

| 注解 | 说明 | 适用类型 |
|------|------|----------|
| `@NotNull` | 不能为 null | 任意类型 |
| `@NotEmpty` | 不能为 null 且 size > 0 | String, Collection, Map, Array |
| `@NotBlank` | 不能为 null 且 trimmed length > 0 | String |
| `@Size(min, max)` | 长度范围 | String, Collection, Map, Array |
| `@Length(min, max)` | Hibernate 扩展，字符串长度 | String |
| `@Min(value)` | 最小数值 | 数值类型 |
| `@Max(value)` | 最大数值 | 数值类型 |
| `@DecimalMin` | 最小 BigDecimal | BigDecimal |
| `@DecimalMax` | 最大 BigDecimal | BigDecimal |
| `@Positive` | 正数（>0） | 数值类型 |
| `@PositiveOrZero` | 非负数（≥0） | 数值类型 |
| `@Negative` | 负数（<0） | 数值类型 |
| `@Email` | 邮箱格式 | String |
| `@Pattern(regexp)` | 正则匹配 | String |
| `@Past` | 过去的日期 | Date, LocalDate, LocalDateTime |
| `@PastOrPresent` | 过去或现在 | Date, LocalDate, LocalDateTime |
| `@Future` | 未来的日期 | Date, LocalDate, LocalDateTime |
| `@Valid` | 级联校验嵌套对象 | 对象属性 |
| `@AssertTrue` | 必须为 true | boolean, Boolean |
| `@AssertFalse` | 必须为 false | boolean, Boolean |

---

## 8. 最佳实践

### 8.1 DTO 设计原则

1. **单一职责**：一个 DTO 只对应一个 API 场景，不要贪图复用混入多余字段
2. **字段精简**：只包含接口需要的字段，不把 PO 的几十个字段全部输出
3. **避免继承 PO**：PO 的字段不应通过继承泄露到 DTO
4. **使用组合而非继承**：公共字段抽取使用组合或基类继承
5. **敏感字段脱敏**：密码、身份证号等敏感字段不应出现在 VO 中
6. **日期格式化**：DTO 用 String 接收日期参数由 `@JsonFormat` 转换；VO 用 `LocalDateTime` 返回

### 8.2 禁止事项

- 禁止将 PO 直接返回给 Controller（绕过 Service 也不行）
- 禁止在 DTO 中使用 JPA 级联注解（`@OneToMany` 等）
- 禁止 MapStruct 循环引用映射
- 禁止 DTO 包含业务逻辑方法
- 禁止在不必要的情况下使用 `@Data` 生成 `equals/hashCode`（大量字段时性能差）
