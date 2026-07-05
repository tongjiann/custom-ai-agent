# Validation（参数校验）设计规范

> 基于 Jakarta Bean Validation 3.0+（Spring Boot 3 默认），配合 Hibernate Validator。

---

## 1. 基础校验注解

### 1.1 内置注解速查

| 注解 | 说明 | 适用类型 | 示例 |
|------|------|----------|------|
| `@NotNull` | 不能为 null | 任意 | `@NotNull Long id` |
| `@NotEmpty` | 不能为 null 且 size > 0 | String, Collection, Map, Array | `@NotEmpty List<Long> ids` |
| `@NotBlank` | 不能为 null 且 trimmed length > 0 | String | `@NotBlank String name` |
| `@Size(min, max)` | 长度/大小范围 | String, Collection, Map, Array | `@Size(min=1, max=50) String name` |
| `@Length(min, max)` | Hibernate 扩展，字符串长度 | String | `@Length(min=6, max=32) String password` |
| `@Min(value)` | 最小值 | 数值 | `@Min(0) Integer age` |
| `@Max(value)` | 最大值 | 数值 | `@Max(200) Integer limit` |
| `@DecimalMin` | 最小值（BigDecimal） | BigDecimal, BigInteger | `@DecimalMin("0.01") BigDecimal amount` |
| `@DecimalMax` | 最大值（BigDecimal） | BigDecimal, BigInteger | `@DecimalMax("999999.99")` |
| `@Positive` | 正数（>0） | 数值 | `@Positive Long id` |
| `@PositiveOrZero` | 非负数（≥0） | 数值 | `@PositiveOrZero Integer count` |
| `@Negative` | 负数（<0） | 数值 | `@Negative Double delta` |
| `@Digits(integer, fraction)` | 数字精度 | BigDecimal | `@Digits(integer=10, fraction=2)` |
| `@Email` | 邮箱格式 | String | `@Email String email` |
| `@Pattern(regexp)` | 正则匹配 | String | `@Pattern(regexp="^1[3-9]\\d{9}$")` |
| `@Past` | 过去的日期 | Date, LocalDate, LocalDateTime | `@Past LocalDate birthday` |
| `@PastOrPresent` | 过去或现在 | Date, LocalDate | `@PastOrPresent LocalDate startDate` |
| `@Future` | 未来的日期 | Date, LocalDate | `@Future LocalDate expireDate` |
| `@AssertTrue` | 必须为 true | boolean, Boolean | `@AssertTrue Boolean agreed` |
| `@AssertFalse` | 必须为 false | boolean, Boolean | `@AssertFalse Boolean isDeleted` |
| `@Range(min, max)` | Hibernate 扩展，数值范围 | 数值 | `@Range(min=1, max=120) Integer age` |
| `@URL` | Hibernate 扩展，URL 格式 | String | `@URL String website` |
| `@CreditCardNumber` | 信用卡号格式 | String | - |

### 1.2 Controller 层校验

```java
@Slf4j
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
@Validated  // 开启方法级别的校验（用于 @PathVariable / @RequestParam）
public class UserController {

    private final UserService userService;

    @PostMapping
    public R<Void> createUser(@Valid @RequestBody UserCreateDTO dto) {
        userService.createUser(dto);
        return R.ok();
    }

    @PutMapping
    public R<Void> updateUser(@Validated(Update.class) @RequestBody UserUpdateDTO dto) {
        userService.updateUser(dto);
        return R.ok();
    }

    @GetMapping("/{id}")
    public R<UserDetailVO> getUser(
            @PathVariable @NotNull(message = "ID不能为空")
            @Positive(message = "ID必须为正数") Long id) {
        return R.ok(userService.getUserById(id));
    }

    @GetMapping
    public R<List<UserItemVO>> listUsers(
            @Validated PageQuery query,
            @RequestParam(required = false) @Size(max = 50, message = "用户名最长50") String username) {
        return R.ok(userService.listUsers(query));
    }
}
```

---

## 2. 分组校验（Group Validation）

### 2.1 定义分组接口

```java
package com.example.project.validation;

/**
 * 校验分组标记接口
 */
public interface ValidationGroups {

    /** 创建时校验 */
    interface Create {}

    /** 更新时校验 */
    interface Update {}

    /** 删除时校验 */
    interface Delete {}

    /** 查询时校验 */
    interface Query {}

    /** 导入时校验 */
    interface Import {}

    /** 默认分组（jakarta.validation.groups.Default） */
    // 已在 jakarta 包中预定义
}
```

### 2.2 DTO 中使用分组

```java
package com.example.project.dto.user;

import com.example.project.validation.ValidationGroups;
import jakarta.validation.constraints.*;
import lombok.Data;

@Data
public class UserDTO {

    @NotNull(message = "ID不能为空", groups = {ValidationGroups.Update.class, ValidationGroups.Delete.class})
    @Null(message = "创建时不允许传入ID", groups = {ValidationGroups.Create.class})
    private Long id;

    @NotBlank(message = "用户名不能为空", groups = {ValidationGroups.Create.class})
    @Length(max = 50, message = "用户名最长50个字符", groups = {ValidationGroups.Create.class, ValidationGroups.Update.class})
    private String username;

    @NotBlank(message = "密码不能为空", groups = {ValidationGroups.Create.class})
    @Null(message = "更新用户不需要传密码", groups = {ValidationGroups.Update.class})
    @Length(min = 8, max = 32, groups = {ValidationGroups.Create.class})
    private String password;

    @NotEmpty(message = "角色列表不能为空", groups = {ValidationGroups.Create.class, ValidationGroups.Update.class})
    private List<Long> roleIds;
}
```

### 2.3 Controller 中使用分组

```java
@PostMapping
public R<Void> createUser(@Validated(ValidationGroups.Create.class) @RequestBody UserDTO dto) {
    userService.createUser(dto);
    return R.ok();
}

@PutMapping
public R<Void> updateUser(@Validated(ValidationGroups.Update.class) @RequestBody UserDTO dto) {
    userService.updateUser(dto);
    return R.ok();
}

@DeleteMapping("/{id}")
public R<Void> deleteUser(@PathVariable @NotNull(groups = ValidationGroups.Delete.class)
                          @Positive Long id) {
    userService.deleteUser(id);
    return R.ok();
}
```

### 2.4 分组序列（Group Sequence）

```java
package com.example.project.validation;

import jakarta.validation.GroupSequence;
import jakarta.validation.groups.Default;

/**
 * 按顺序执行校验，遇到失败即停止后续校验
 */
@GroupSequence({Default.class, ValidationGroups.Create.class, ValidationGroups.Import.class})
public interface FullValidation {}
```

---

## 3. 自定义校验器

### 3.1 自定义注解

```java
package com.example.project.validation.annotation;

import com.example.project.validation.validator.EnumValueValidator;
import jakarta.validation.Constraint;
import jakarta.validation.Payload;

import java.lang.annotation.*;

@Documented
@Constraint(validatedBy = EnumValueValidator.class)
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
public @interface EnumValue {

    String message() default "枚举值无效";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};

    /** 允许的枚举值 */
    int[] intValues() default {};

    String[] strValues() default {};
}
```

### 3.2 自定义校验器实现

```java
package com.example.project.validation.validator;

import com.example.project.validation.annotation.EnumValue;
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

import java.util.Arrays;
import java.util.HashSet;
import java.util.Set;

public class EnumValueValidator implements ConstraintValidator<EnumValue, Object> {

    private Set<Integer> intValues;
    private Set<String> strValues;

    @Override
    public void initialize(EnumValue annotation) {
        intValues = new HashSet<>();
        for (int v : annotation.intValues()) {
            intValues.add(v);
        }
        strValues = new HashSet<>(Arrays.asList(annotation.strValues()));
    }

    @Override
    public boolean isValid(Object value, ConstraintValidatorContext context) {
        if (value == null) {
            return true; // null 交给 @NotNull 处理
        }
        if (value instanceof Integer i) {
            return intValues.isEmpty() || intValues.contains(i);
        }
        if (value instanceof String s) {
            return strValues.isEmpty() || strValues.contains(s);
        }
        return false;
    }
}
```

### 3.3 使用示例

```java
// 状态字段校验
@EnumValue(intValues = {0, 1}, message = "状态值无效：0-禁用, 1-启用")
private Integer status;

// 性别字段校验
@EnumValue(strValues = {"MALE", "FEMALE", "OTHER"}, message = "性别值无效")
private String gender;
```

### 3.4 手机号校验器

```java
@Documented
@Constraint(validatedBy = PhoneValidator.class)
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface Phone {
    String message() default "手机号格式不正确";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class PhoneValidator implements ConstraintValidator<Phone, String> {

    private static final Pattern PHONE_PATTERN = Pattern.compile("^1[3-9]\\d{9}$");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null || value.isBlank()) {
            return true; // 允许为空，@NotBlank 另行校验
        }
        return PHONE_PATTERN.matcher(value).matches();
    }
}
```

### 3.5 身份证号校验器

```java
@Documented
@Constraint(validatedBy = IdCardValidator.class)
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface IdCard {
    String message() default "身份证号格式不正确";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class IdCardValidator implements ConstraintValidator<IdCard, String> {

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null || value.isBlank()) {
            return true;
        }
        // 18位身份证验证（含校验码算法，此处简化）
        return value.matches("^[1-9]\\d{5}(18|19|20)\\d{2}(0[1-9]|1[0-2])(0[1-9]|[12]\\d|3[01])\\d{3}[0-9Xx]$");
    }
}
```

---

## 4. 跨字段校验

### 4.1 类级别校验注解

```java
@Documented
@Constraint(validatedBy = DateRangeValidator.class)
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
public @interface DateRange {

    String message() default "开始日期不能晚于结束日期";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};

    String startField();

    String endField();
}
```

### 4.2 跨字段校验器

```java
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;
import org.springframework.beans.BeanWrapperImpl;

import java.time.LocalDate;

public class DateRangeValidator implements ConstraintValidator<DateRange, Object> {

    private String startField;
    private String endField;

    @Override
    public void initialize(DateRange constraintAnnotation) {
        this.startField = constraintAnnotation.startField();
        this.endField = constraintAnnotation.endField();
    }

    @Override
    public boolean isValid(Object value, ConstraintValidatorContext context) {
        BeanWrapperImpl wrapper = new BeanWrapperImpl(value);
        Object start = wrapper.getPropertyValue(startField);
        Object end = wrapper.getPropertyValue(endField);

        if (start == null || end == null) {
            return true;
        }

        if (start instanceof LocalDate s && end instanceof LocalDate e) {
            return !s.isAfter(e);
        }
        return true;
    }
}
```

### 4.3 使用示例

```java
@Data
@DateRange(startField = "startDate", endField = "endDate", message = "开始日期不能晚于结束日期")
public class ActivityCreateDTO {

    @NotNull
    private LocalDate startDate;

    @NotNull
    private LocalDate endDate;

    @NotBlank
    private String name;
}
```

### 4.4 更实用的跨字段校验：字段必填依赖

```java
@Documented
@Constraint(validatedBy = FieldRequiredIfValidator.class)
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
public @interface FieldRequiredIf {

    String message() default "条件字段满足时，依赖字段必填";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};

    /** 条件字段名 */
    String conditionField();

    /** 条件字段值（满足此值时校验） */
    String conditionValue();

    /** 依赖需要校验的字段名 */
    String requiredField();
}

public class FieldRequiredIfValidator implements ConstraintValidator<FieldRequiredIf, Object> {

    private String conditionField;
    private String conditionValue;
    private String requiredField;

    @Override
    public void initialize(FieldRequiredIf annotation) {
        this.conditionField = annotation.conditionField();
        this.conditionValue = annotation.conditionValue();
        this.requiredField = annotation.requiredField();
    }

    @Override
    public boolean isValid(Object value, ConstraintValidatorContext context) {
        BeanWrapperImpl wrapper = new BeanWrapperImpl(value);
        Object condition = wrapper.getPropertyValue(conditionField);
        Object required = wrapper.getPropertyValue(requiredField);

        // 条件不满足，不校验
        if (condition == null || !condition.toString().equals(conditionValue)) {
            return true;
        }
        return required != null && !required.toString().isBlank();
    }
}

// 使用：当 type = "ENTERPRISE" 时，companyName 必填
@Data
@FieldRequiredIf(conditionField = "type", conditionValue = "ENTERPRISE",
                 requiredField = "companyName", message = "企业用户必须填写公司名称")
public class UserCreateDTO {

    @NotBlank
    private String type; // INDIVIDUAL, ENTERPRISE

    private String companyName;
}
```

---

## 5. 嵌套对象校验

### 5.1 @Valid 级联校验

```java
@Data
public class OrderCreateDTO {

    @NotNull
    private Long userId;

    @Valid  // 必须标注，否则内部的校验注解不生效
    @NotEmpty(message = "订单明细不能为空")
    private List<OrderItemDTO> items;

    @Valid
    @NotNull(message = "收货地址不能为空")
    private AddressDTO address;
}

@Data
public class OrderItemDTO {
    @NotNull
    private Long productId;

    @Positive(message = "数量必须大于0")
    private Integer quantity;

    @DecimalMin(value = "0.01", message = "单价必须大于0")
    private BigDecimal price;
}

@Data
public class AddressDTO {
    @NotBlank
    private String province;

    @NotBlank
    private String city;

    @NotBlank
    private String detail;
}
```

### 5.2 嵌套对象自定义 message

```java
@Data
public class AddressDTO {

    @NotBlank(message = "省份不能为空")
    private String province;

    @NotBlank(message = "城市不能为空")
    private String city;

    @NotBlank(message = "详细地址不能为空")
    private String detail;

    @Pattern(regexp = "^\\d{6}$", message = "邮编格式不正确")
    private String zipCode;
}
```

---

## 6. Service 层手动校验

### 6.1 注入 Validator

```java
package com.example.project.service.impl;

import com.example.project.dto.user.UserCreateDTO;
import com.example.project.exception.BusinessException;
import jakarta.validation.ConstraintViolation;
import jakarta.validation.Validator;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.util.Set;
import java.util.stream.Collectors;

@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {

    private final Validator validator;

    @Override
    public void createUser(UserCreateDTO dto) {
        // 手动校验
        Set<ConstraintViolation<UserCreateDTO>> violations = validator.validate(dto);
        if (!violations.isEmpty()) {
            String message = violations.stream()
                    .map(ConstraintViolation::getMessage)
                    .collect(Collectors.joining("; "));
            throw new BusinessException(400, message);
        }

        // 业务逻辑校验
        if (dto.getRoleIds() != null && dto.getRoleIds().size() > 10) {
            throw new BusinessException(400, "角色数量不能超过10个");
        }

        // 执行创建
        // ...
    }
}
```

### 6.2 分组手动校验

```java
// 使用分组的手动校验
Set<ConstraintViolation<UserDTO>> violations =
        validator.validate(dto, ValidationGroups.Update.class);
```

### 6.3 编程式校验 vs 声明式校验

| 场景 | 方式 | 说明 |
|------|------|------|
| Controller 入参 | `@Valid` / `@Validated` | **推荐**，让框架自动处理 |
| Service 层业务校验 | 手动 `validator.validate()` | 需要结合业务状态时使用 |
| 编程式创建的 DTO | 手动 `validator.validate()` | 非自动绑定场景 |
| 批量导入逐行校验 | 手动 `validator.validate()` | 需要逐条收集错误信息 |

---

## 7. 校验消息配置

### 7.1 默认消息文件

```properties
# ValidationMessages.properties
jakarta.validation.constraints.NotBlank.message={field} 不能为空
jakarta.validation.constraints.NotNull.message={field} 不能为null
jakarta.validation.constraints.Size.message={field} 长度必须在 {min} 到 {max} 之间
jakarta.validation.constraints.Positive.message={field} 必须为正数
jakarta.validation.constraints.Email.message=邮箱格式不正确
jakarta.validation.constraints.Pattern.message={field} 格式不正确
```

### 7.2 注解中使用

```java
// 直接写死消息（项目中最常见的做法）
@NotBlank(message = "用户名不能为空")
private String username;

// 引用 ValidationMessages.properties
@NotBlank  // 使用默认 key 查找
private String name;

// 混合使用：框架默认消息 + 自定义后缀
@Size(min = 2, max = 50, message = "用户名长度必须在 {min} 到 {max} 之间")
private String username;
```

### 7.3 消息包含字段名

```java
@Data
public class UserCreateDTO {

    @NotBlank(message = "用户名不能为空")
    private String username;

    @NotBlank(message = "手机号不能为空")
    private String phone;
}
```

> **最佳实践**：消息直接写在注解里，简洁明了。不推荐维护独立的 message properties 文件，减少间接性。

---

## 8. 校验配置与常见问题

### 8.1 启用快速失败模式

```java
package com.example.project.config;

import jakarta.validation.Validation;
import jakarta.validation.Validator;
import jakarta.validation.ValidatorFactory;
import org.hibernate.validator.HibernateValidator;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ValidationConfig {

    /**
     * 快速失败：遇到第一个校验错误就停止
     */
    @Bean
    public Validator validator() {
        ValidatorFactory factory = Validation.byProvider(HibernateValidator.class)
                .configure()
                .failFast(true)  // 快速失败
                .buildValidatorFactory();
        return factory.getValidator();
    }
}
```

### 8.2 常见问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| `@Valid` 不生效 | Controller 没有 `@Validated` / 参数没有 `@Valid` | 检查注解 |
| 嵌套对象不校验 | 嵌套属性没加 `@Valid` | 在嵌套字段上加 `@Valid` |
| `@PathVariable` 不校验 | Controller 类级别没 `@Validated` | 类上加 `@Validated` |
| 分组不生效 | `@Valid` 不支持分组 | 改用 `@Validated(Group.class)` |
| `null` 通过 `@NotBlank` | `@NotBlank` 对 null 返回 true | 加上 `@NotNull` |
| 自定义校验器不触发 | 没实现 `ConstraintValidator` | 检查泛型参数 |

### 8.3 校验异常处理

```java
// 全局异常处理器（见 exception.md）
@ExceptionHandler(MethodArgumentNotValidException.class)
@ResponseStatus(HttpStatus.BAD_REQUEST)
public R<Void> handleValidation(MethodArgumentNotValidException e) {
    String message = e.getBindingResult().getFieldErrors().stream()
            .map(error -> error.getField() + ": " + error.getDefaultMessage())
            .collect(Collectors.joining("; "));
    return R.fail(400, message);
}
```

---

## 9. 校验最佳实践

1. **Controller 只做格式校验**（`@NotBlank`、`@Size`、`@Pattern`），业务校验放 Service 层
2. **区分 Create 和 Update 的校验规则**，使用分组校验避免冗余 DTO
3. **先创建再更新**：Create 组校验严格，Update 组只校验必要字段
4. **自定义校验器要支持 null**：让 `@NotNull` 单独处理空值
5. **校验消息前不加字段名前缀**：前端已知是哪个字段
6. **跨字段校验用类级别注解**：写在注解中比 Service 中 if 判断更清晰
7. **不要过度校验**：枚举字段用 `@EnumValue` 校验，不要让 Controller 里写 `if (!List.of(0,1).contains(status))`
8. **校验逻辑不应依赖于数据库查询**：数据库检查放在 Service 层（如用户名唯一性）
