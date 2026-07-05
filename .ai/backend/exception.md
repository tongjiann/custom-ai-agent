# Exception（异常处理）设计规范

## 1. 异常层次结构

### 1.1 继承关系

```
Throwable
├── Error（不应尝试捕获）
│   ├── OutOfMemoryError
│   ├── StackOverflowError
│   └── ...
└── Exception
    ├── RuntimeException（非受检异常，项目异常基类）
    │   ├── BusinessException（业务异常基类）
    │   │   ├── EntityNotFoundException（实体不存在）
    │   │   ├── DuplicateEntityException（实体重复）
    │   │   ├── PermissionDeniedException（权限不足）
    │   │   ├── InvalidParameterException（参数校验失败）
    │   │   ├── RateLimitException（限流异常）
    │   │   └── BusinessStatusException（业务状态异常）
    │   ├── SystemException（系统异常基类）
    │   │   ├── RemoteCallException（远程调用异常）
    │   │   ├── CacheException（缓存异常）
    │   │   └── FileStorageException（文件存储异常）
    │   └── FrameworkException（框架异常基类）
    │       ├── ConfigException（配置异常）
    │       └── DataSourceException（数据源异常）
    └── IOException（受检异常，仅在 I/O 边界使用）
```

### 1.2 设计原则

1. **所有项目自定义异常继承 RuntimeException**（非受检异常，不强制 try-catch）
2. **业务异常**抛在 Service 层，Controller 层不做业务逻辑判断
3. **系统异常**表示基础设施故障（数据库连不上、Redis 挂了等）
4. **框架异常**表示项目配置/初始化问题

---

## 2. 异常基类定义

### 2.1 业务异常基类

```java
package com.example.project.exception;

import lombok.Getter;

@Getter
public class BusinessException extends RuntimeException {

    /**
     * 错误码
     */
    private final int code;

    /**
     * 错误消息（可国际化）
     */
    private final String message;

    /**
     * 是否记录日志
     */
    private final boolean loggable;

    /**
     * 异常携带的附加数据
     */
    private final Object data;

    public BusinessException(int code, String message) {
        super(message);
        this.code = code;
        this.message = message;
        this.loggable = true;
        this.data = null;
    }

    public BusinessException(int code, String message, boolean loggable) {
        super(message);
        this.code = code;
        this.message = message;
        this.loggable = loggable;
        this.data = null;
    }

    public BusinessException(int code, String message, Object data) {
        super(message);
        this.code = code;
        this.message = message;
        this.loggable = true;
        this.data = data;
    }

    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.code = errorCode.getCode();
        this.message = errorCode.getMessage();
        this.loggable = true;
        this.data = null;
    }
}
```

### 2.2 具体异常子类

```java
package com.example.project.exception;

import com.example.project.enums.ErrorCode;

/**
 * 实体不存在异常
 */
public class EntityNotFoundException extends BusinessException {
    public EntityNotFoundException(String entityName, Object id) {
        super(ErrorCode.ENTITY_NOT_FOUND.getCode(),
              String.format("%s 不存在: %s", entityName, id));
    }

    public EntityNotFoundException(String message) {
        super(ErrorCode.ENTITY_NOT_FOUND.getCode(), message);
    }
}

/**
 * 实体重复异常
 */
public class DuplicateEntityException extends BusinessException {
    public DuplicateEntityException(String field, String value) {
        super(ErrorCode.ENTITY_DUPLICATE.getCode(),
              String.format("%s 已存在: %s", field, value));
    }
}

/**
 * 权限不足异常
 */
public class PermissionDeniedException extends BusinessException {
    public PermissionDeniedException() {
        super(ErrorCode.PERMISSION_DENIED);
    }

    public PermissionDeniedException(String message) {
        super(ErrorCode.PERMISSION_DENIED.getCode(), message);
    }
}

/**
 * 参数校验异常
 */
public class InvalidParameterException extends BusinessException {
    public InvalidParameterException(String message) {
        super(ErrorCode.INVALID_PARAMETER.getCode(), message, false);
    }
}

/**
 * 限流异常
 */
public class RateLimitException extends BusinessException {
    public RateLimitException() {
        super(ErrorCode.RATE_LIMITED);
    }
}

/**
 * 业务状态异常（如订单不允许当前操作）
 */
public class BusinessStatusException extends BusinessException {
    public BusinessStatusException(String message) {
        super(ErrorCode.BUSINESS_STATUS_ERROR.getCode(), message);
    }
}
```

### 2.3 系统异常基类

```java
package com.example.project.exception;

import lombok.Getter;

@Getter
public class SystemException extends RuntimeException {

    private final int code;
    private final Object data;

    public SystemException(int code, String message, Throwable cause) {
        super(message, cause);
        this.code = code;
        this.data = null;
    }

    public SystemException(int code, String message, Throwable cause, Object data) {
        super(message, cause);
        this.code = code;
        this.data = data;
    }
}

public class RemoteCallException extends SystemException {
    public RemoteCallException(String serviceName, Throwable cause) {
        super(ErrorCode.REMOTE_CALL_ERROR.getCode(),
              String.format("远程调用失败: %s", serviceName), cause);
    }
}

public class CacheException extends SystemException {
    public CacheException(String message, Throwable cause) {
        super(ErrorCode.CACHE_ERROR.getCode(), message, cause);
    }
}
```

---

## 3. 错误码枚举

### 3.1 ErrorCode 枚举

```java
package com.example.project.enums;

import lombok.AllArgsConstructor;
import lombok.Getter;

@Getter
@AllArgsConstructor
public enum ErrorCode {

    // ---- 通用错误 1000-1099 ----
    SUCCESS(200, "操作成功"),
    BAD_REQUEST(400, "请求参数错误"),
    UNAUTHORIZED(401, "未授权"),
    FORBIDDEN(403, "无权限"),
    NOT_FOUND(404, "资源不存在"),
    METHOD_NOT_ALLOWED(405, "请求方法不支持"),
    CONFLICT(409, "资源冲突"),
    INTERNAL_SERVER_ERROR(500, "服务器内部错误"),
    SERVICE_UNAVAILABLE(503, "服务暂不可用"),

    // ---- 业务异常 1100-1999 ----
    ENTITY_NOT_FOUND(1100, "实体不存在"),
    ENTITY_DUPLICATE(1101, "实体重复"),
    INVALID_PARAMETER(1102, "参数校验失败"),
    PERMISSION_DENIED(1103, "权限不足"),
    BUSINESS_STATUS_ERROR(1104, "业务状态异常"),
    DATA_INTEGRITY_ERROR(1105, "数据完整性异常"),
    RATE_LIMITED(1106, "请求过于频繁"),
    OPERATION_NOT_ALLOWED(1107, "操作不允许"),

    // ---- 用户模块 2000-2099 ----
    USER_NOT_FOUND(2000, "用户不存在"),
    USERNAME_EXISTS(2001, "用户名已存在"),
    PHONE_EXISTS(2002, "手机号已被注册"),
    EMAIL_EXISTS(2003, "邮箱已被注册"),
    PASSWORD_ERROR(2004, "密码错误"),
    ACCOUNT_DISABLED(2005, "账号已被禁用"),
    ACCOUNT_LOCKED(2006, "账号已被锁定"),
    LOGIN_EXPIRED(2007, "登录已过期"),
    VERIFICATION_CODE_ERROR(2008, "验证码错误"),
    OLD_PASSWORD_ERROR(2009, "原密码错误"),

    // ---- 角色/权限模块 2100-2199 ----
    ROLE_NOT_FOUND(2100, "角色不存在"),
    ROLE_CODE_EXISTS(2101, "角色编码已存在"),
    ROLE_IN_USE(2102, "角色已被用户使用，不能删除"),
    MENU_NOT_FOUND(2103, "菜单不存在"),

    // ---- 文件模块 3000-3099 ----
    FILE_NOT_FOUND(3000, "文件不存在"),
    FILE_UPLOAD_FAILED(3001, "文件上传失败"),
    FILE_SIZE_EXCEEDED(3002, "文件大小超过限制"),
    FILE_TYPE_NOT_ALLOWED(3003, "文件类型不允许"),
    FILE_DOWNLOAD_FAILED(3004, "文件下载失败"),

    // ---- 系统模块 9000-9999 ----
    SYSTEM_BUSY(9000, "系统繁忙，请稍后再试"),
    CONFIG_ERROR(9001, "系统配置错误"),
    REMOTE_CALL_ERROR(9002, "远程调用失败"),
    DATABASE_ERROR(9003, "数据库异常"),
    CACHE_ERROR(9004, "缓存异常"),
    MESSAGE_SEND_ERROR(9005, "消息发送失败");

    private final int code;
    private final String message;
}
```

### 3.2 错误码使用方式

```java
// Service 层抛出业务异常
@Service
public class UserServiceImpl implements UserService {

    @Override
    public UserDetailVO getUserById(Long id) {
        UserPO user = userMapper.selectById(id);
        if (user == null) {
            throw new EntityNotFoundException("用户", id);
            // 或: throw new BusinessException(ErrorCode.USER_NOT_FOUND);
        }
        return userConverter.toDetailVO(user);
    }

    @Override
    public void createUser(UserCreateDTO dto) {
        // 检查重复
        if (userMapper.selectByUsername(dto.getUsername()) != null) {
            throw new DuplicateEntityException("用户名", dto.getUsername());
        }
        // 执行创建
        UserPO user = userConverter.toEntity(dto);
        userMapper.insert(user);
    }
}
```

---

## 4. 全局异常处理器

```java
package com.example.project.handler;

import com.example.project.dto.common.R;
import com.example.project.enums.ErrorCode;
import com.example.project.exception.BusinessException;
import com.example.project.exception.SystemException;
import jakarta.validation.ConstraintViolation;
import jakarta.validation.ConstraintViolationException;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.validation.BindException;
import org.springframework.validation.FieldError;
import org.springframework.web.HttpMediaTypeNotSupportedException;
import org.springframework.web.HttpRequestMethodNotSupportedException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.MissingServletRequestParameterException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;
import org.springframework.web.multipart.MaxUploadSizeExceededException;
import org.springframework.web.servlet.NoHandlerFoundException;

import java.util.stream.Collectors;

@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    // ==================== 业务异常 ====================

    @ExceptionHandler(BusinessException.class)
    public R<Void> handleBusinessException(BusinessException e) {
        if (e.isLoggable()) {
            log.warn("业务异常: code={}, message={}", e.getCode(), e.getMessage());
        }
        return R.fail(e.getCode(), e.getMessage());
    }

    // ==================== 参数校验异常 ====================

    /**
     * @Validated 校验 DTO 时抛出
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public R<Void> handleMethodArgumentNotValid(MethodArgumentNotValidException e) {
        String message = e.getBindingResult().getFieldErrors().stream()
                .map(FieldError::getDefaultMessage)
                .collect(Collectors.joining("; "));
        log.warn("参数校验失败: {}", message);
        return R.fail(ErrorCode.INVALID_PARAMETER.getCode(), message);
    }

    /**
     * @Validated 校验基本类型参数时抛出
     */
    @ExceptionHandler(ConstraintViolationException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public R<Void> handleConstraintViolation(ConstraintViolationException e) {
        String message = e.getConstraintViolations().stream()
                .map(ConstraintViolation::getMessage)
                .collect(Collectors.joining("; "));
        log.warn("参数校验失败: {}", message);
        return R.fail(ErrorCode.INVALID_PARAMETER.getCode(), message);
    }

    /**
     * 表单绑定校验
     */
    @ExceptionHandler(BindException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public R<Void> handleBindException(BindException e) {
        String message = e.getBindingResult().getFieldErrors().stream()
                .map(FieldError::getDefaultMessage)
                .collect(Collectors.joining("; "));
        log.warn("表单绑定校验失败: {}", message);
        return R.fail(ErrorCode.INVALID_PARAMETER.getCode(), message);
    }

    /**
     * 缺少请求参数
     */
    @ExceptionHandler(MissingServletRequestParameterException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public R<Void> handleMissingParameter(MissingServletRequestParameterException e) {
        log.warn("缺少请求参数: {}", e.getParameterName());
        return R.fail(ErrorCode.INVALID_PARAMETER.getCode(),
                "缺少必要参数: " + e.getParameterName());
    }

    /**
     * 参数类型转换失败
     */
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public R<Void> handleTypeMismatch(MethodArgumentTypeMismatchException e) {
        log.warn("参数类型错误: {} 应为 {}", e.getName(), e.getRequiredType());
        return R.fail(ErrorCode.INVALID_PARAMETER.getCode(),
                "参数类型错误: " + e.getName());
    }

    // ==================== 请求层面异常 ====================

    @ExceptionHandler(HttpMessageNotReadableException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public R<Void> handleMessageNotReadable(HttpMessageNotReadableException e) {
        log.warn("请求体解析失败: {}", e.getMessage());
        return R.fail(ErrorCode.BAD_REQUEST.getCode(), "请求体格式错误");
    }

    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    @ResponseStatus(HttpStatus.METHOD_NOT_ALLOWED)
    public R<Void> handleMethodNotSupported(HttpRequestMethodNotSupportedException e) {
        log.warn("不支持的请求方法: {}", e.getMethod());
        return R.fail(ErrorCode.METHOD_NOT_ALLOWED.getCode(), "不支持的请求方法");
    }

    @ExceptionHandler(HttpMediaTypeNotSupportedException.class)
    @ResponseStatus(HttpStatus.UNSUPPORTED_MEDIA_TYPE)
    public R<Void> handleMediaTypeNotSupported(HttpMediaTypeNotSupportedException e) {
        log.warn("不支持的媒体类型: {}", e.getContentType());
        return R.fail(ErrorCode.BAD_REQUEST.getCode(), "不支持的媒体类型");
    }

    @ExceptionHandler(NoHandlerFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public R<Void> handleNoHandlerFound(NoHandlerFoundException e) {
        log.warn("接口不存在: {} {}", e.getHttpMethod(), e.getRequestURL());
        return R.fail(ErrorCode.NOT_FOUND.getCode(), "接口不存在");
    }

    @ExceptionHandler(MaxUploadSizeExceededException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public R<Void> handleMaxUploadSize(MaxUploadSizeExceededException e) {
        log.warn("文件大小超过限制: {}", e.getMaxUploadSize());
        return R.fail(ErrorCode.FILE_SIZE_EXCEEDED.getCode(), "上传文件过大");
    }

    // ==================== 系统异常 ====================

    @ExceptionHandler(SystemException.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public R<Void> handleSystemException(SystemException e) {
        log.error("系统异常: code={}, message={}", e.getCode(), e.getMessage(), e);
        return R.fail(e.getCode(), "系统繁忙，请稍后再试");
    }

    // ==================== Spring Security 异常 ====================

    @ExceptionHandler(AccessDeniedException.class)
    @ResponseStatus(HttpStatus.FORBIDDEN)
    public R<Void> handleAccessDenied(AccessDeniedException e) {
        log.warn("权限不足: {}", e.getMessage());
        return R.fail(ErrorCode.FORBIDDEN.getCode(), "权限不足");
    }

    // ==================== 兜底异常 ====================

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public R<Void> handleUnknownException(Exception e) {
        log.error("未知异常", e);
        return R.fail(ErrorCode.INTERNAL_SERVER_ERROR.getCode(), "服务器内部错误");
    }
}
```

---

## 5. 国际化（i18n）

### 5.1 消息资源配置

```properties
# messages.properties（默认）
error.user.not_found=用户不存在
error.user.username_exists=用户名「{0}」已存在
error.user.password_error=密码错误
error.user.account_disabled=账号已被禁用

# messages_en.properties（英文）
error.user.not_found=User not found
error.user.username_exists=Username "{0}" already exists
error.user.password_error=Password error
error.user.account_disabled=Account has been disabled
```

### 5.2 Spring 配置

```yaml
# application.yml
spring:
  messages:
    basename: i18n/messages
    encoding: UTF-8
    fallback-to-system-locale: false
```

### 5.3 工具类封装

```java
package com.example.project.util;

import lombok.RequiredArgsConstructor;
import org.springframework.context.MessageSource;
import org.springframework.context.i18n.LocaleContextHolder;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
public class MessageUtils {

    private final MessageSource messageSource;

    public String get(String code) {
        return messageSource.getMessage(code, null, LocaleContextHolder.getLocale());
    }

    public String get(String code, Object... args) {
        return messageSource.getMessage(code, args, LocaleContextHolder.getLocale());
    }
}
```

### 5.4 国际化异常

```java
public class I18nBusinessException extends BusinessException {

    public I18nBusinessException(ErrorCode errorCode, String i18nKey, Object... args) {
        super(errorCode.getCode(), i18nKey);
        // 实际 message 由异常处理器通过 MessageUtils 解析
    }
}

// 在全局异常处理器中解析
@ExceptionHandler(I18nBusinessException.class)
public R<Void> handleI18nException(I18nBusinessException e) {
    String message = messageUtils.get(e.getMessage());
    return R.fail(e.getCode(), message);
}
```

---

## 6. 异常使用规范

### 6.1 何时使用受检异常（Checked Exception）

> 项目中**极少使用**受检异常。仅在以下场景考虑：

1. 明确的 I/O 边界（文件读写、网络通信）
2. 第三方 SDK 强制要求捕获
3. 调用方必须显式处理的场景

```java
// 受检异常仅在边界层使用，立即转换为非受检异常
public void exportFile(ExportDTO dto) {
    try {
        FileUtils.write(new File(path), content, StandardCharsets.UTF_8);
    } catch (IOException e) {
        throw new FileStorageException("文件导出失败", e);
    }
}
```

### 6.2 何时使用非受检异常（Unchecked Exception）

> 项目中**绝大多数**场景使用非受检异常：

1. 所有业务逻辑错误
2. 参数校验错误
3. 系统基础设施故障
4. 数据库/缓存/消息队列异常

### 6.3 异常传播规则

| 层级 | 可抛出的异常 | 禁止的行为 |
|------|------------|-----------|
| **Controller** | 仅参数校验异常（框架自动抛） | 不允许吞掉业务异常 |
| **Service** | BusinessException 及其子类 | 不允许抛 SQLException 等底层异常 |
| **Manager/Helper** | BusinessException | 不允许将数据库异常透传到上层 |
| **Mapper/Repository** | 不抛自定义异常 | 由 Service 层包装 catch |
| **工具类** | 由调用方决定 | 不应打印日志 |

```java
// 正确示例：Service 层包装底层异常
@Service
public class UserServiceImpl implements UserService {

    @Override
    public UserDetailVO getUserById(Long id) {
        try {
            UserPO user = userMapper.selectById(id);
            if (user == null) {
                throw new EntityNotFoundException("用户", id);
            }
            return userConverter.toDetailVO(user);
        } catch (DataAccessException e) {
            // 包装底层异常
            throw new SystemException(ErrorCode.DATABASE_ERROR.getCode(),
                    "查询用户失败", e);
        }
    }
}
```

### 6.4 异常抛出检查清单

- [ ] 不允许 `catch (Exception e)` 后什么都不做（吞异常）
- [ ] `catch` 后必须记录日志或重新抛出
- [ ] 不允许在 finally 块中 `return`
- [ ] 循环中异常要考虑是否影响后续迭代
- [ ] 异步线程异常必须捕获，不能跨线程传播
- [ ] 事务中的异常要注意回滚策略（见事务规范）
- [ ] 禁止将异常的 `printStackTrace()` 打印到控制台（用日志框架）

---

## 7. 断言工具

```java
package com.example.project.util;

import com.example.project.exception.BusinessException;
import com.example.project.exception.EntityNotFoundException;

import java.util.Objects;

public final class Assert {

    private Assert() {}

    public static void notNull(Object obj, String message) {
        if (obj == null) {
            throw new BusinessException(400, message);
        }
    }

    public static void notFound(Object obj, String entityName, Object id) {
        if (obj == null) {
            throw new EntityNotFoundException(entityName, id);
        }
    }

    public static void isTrue(boolean condition, String message) {
        if (!condition) {
            throw new BusinessException(400, message);
        }
    }

    public static void isFalse(boolean condition, String message) {
        if (condition) {
            throw new BusinessException(400, message);
        }
    }

    public static void equals(Object a, Object b, String message) {
        if (!Objects.equals(a, b)) {
            throw new BusinessException(400, message);
        }
    }
}

// 使用示例
Assert.notNull(userId, "用户ID不能为空");
Assert.notFound(user, "用户", userId);
Assert.isTrue(order.getStatus() == PAID, "仅已支付订单可发货");
```
