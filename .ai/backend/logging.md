# Logging（日志）设计规范

> 技术栈：SLF4J + Log4j2（Spring Boot 3 默认），排除 Logback。

---

## 1. 日志级别定义

| 级别 | 数值 | 用途 | 示例场景 |
|------|------|------|----------|
| `FATAL` | 100 | 致命错误，影响系统运行 | 配置加载失败、无法连接数据库 |
| `ERROR` | 200 | 错误，需要立即关注 | 远程调用失败、异常捕获、数据不一致 |
| `WARN` | 300 | 警告，潜在问题 | 业务数据异常、降级策略触发、重试执行 |
| `INFO` | 400 | 重要业务节点 | 请求响应、业务操作、定时任务执行 |
| `DEBUG` | 500 | 调试信息 | 方法入参/出参、SQL 日志、缓存命中 |
| `TRACE` | 600 | 最细粒度跟踪 | 循环内部状态、分支判断详情 |

### 1.1 环境级别默认配置

```yaml
# application.yml — 本地开发
logging:
  level:
    root: INFO
    com.example.project: DEBUG
    org.springframework.web: INFO
    org.springframework.security: DEBUG
    com.example.project.mapper: TRACE  # SQL 日志

---
# application-prod.yml — 生产环境
logging:
  level:
    root: WARN
    com.example.project: INFO
    org.springframework: WARN
```

### 1.2 日志级别选择原则

```java
// ERROR：干预/报警级别，需要人立即介入处理
log.error("订单支付回调签名验证失败, orderId={}", orderId, e);

// WARN：潜在问题，或自动恢复的场景
log.warn("Redis 连接失败，降级使用本地缓存, key={}", key);

// INFO：关键业务节点，请求/响应
log.info("用户登录成功, userId={}, ip={}", userId, clientIp);

// DEBUG：开发调试，排查问题时有用
log.debug("查询用户列表, query={}", pageQuery);
log.debug("SQL 执行耗时: {}ms, sql={}", elapsed, sql);

// TRACE：极其详细的跟踪
log.trace("进入方法: UserServiceImpl.getUserById({})", userId);
```

---

## 2. 日志格式标准

### 2.1 Log4j2 配置

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN" monitorInterval="30">
    <Properties>
        <Property name="LOG_PATTERN" value="[%d{yyyy-MM-dd HH:mm:ss.SSS}] [%level] [%t] [%X{traceId}] [%c{1.}:%L] - %msg%n%ex"/>
        <Property name="CONSOLE_LOG_PATTERN" value="%highlight{[%d{yyyy-MM-dd HH:mm:ss.SSS}] [%level] [%t] [%X{traceId}] [%c{1.}:%L] - %msg%n%ex}{FATAL=red, ERROR=red, WARN=yellow, INFO=green, DEBUG=cyan, TRACE=blue}"/>
        <Property name="LOG_HOME" value="/data/logs/myapp"/>
    </Properties>

    <Appenders>
        <!-- 控制台（开发环境） -->
        <Console name="Console" target="SYSTEM_OUT" follow="true">
            <PatternLayout pattern="${CONSOLE_LOG_PATTERN}" charset="UTF-8"/>
        </Console>

        <!-- 滚动文件追加器（所有日志） -->
        <RollingFile name="RollingFile" fileName="${LOG_HOME}/app.log"
                     filePattern="${LOG_HOME}/app-%d{yyyy-MM-dd}-%i.log.gz">
            <PatternLayout pattern="${LOG_PATTERN}" charset="UTF-8"/>
            <Policies>
                <TimeBasedTriggeringPolicy interval="1" modulate="true"/>
                <SizeBasedTriggeringPolicy size="256MB"/>
            </Policies>
            <DefaultRolloverStrategy max="15">
                <Delete basePath="${LOG_HOME}" maxDepth="2">
                    <IfFileName glob="app-*.log.gz"/>
                    <IfLastModified age="15d"/>
                </Delete>
            </DefaultRolloverStrategy>
        </RollingFile>

        <!-- 错误日志单独输出 -->
        <RollingFile name="ErrorFile" fileName="${LOG_HOME}/error.log"
                     filePattern="${LOG_HOME}/error-%d{yyyy-MM-dd}-%i.log.gz">
            <ThresholdFilter level="ERROR" onMatch="ACCEPT" onMismatch="DENY"/>
            <PatternLayout pattern="${LOG_PATTERN}" charset="UTF-8"/>
            <Policies>
                <TimeBasedTriggeringPolicy interval="1" modulate="true"/>
                <SizeBasedTriggeringPolicy size="128MB"/>
            </Policies>
            <DefaultRolloverStrategy max="30"/>
        </RollingFile>
    </Appenders>

    <Loggers>
        <AsyncLogger name="com.example.project" level="debug" additivity="false"
                     includeLocation="true">
            <AppenderRef ref="RollingFile"/>
            <AppenderRef ref="ErrorFile"/>
            <AppenderRef ref="Console"/>
        </AsyncLogger>

        <Root level="info">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="RollingFile"/>
            <AppenderRef ref="ErrorFile"/>
        </Root>
    </Loggers>
</Configuration>
```

### 2.2 格式字段说明

```
[2024-01-15 14:30:22.168] [INFO] [http-nio-8080-exec-1] [traceId:abc123] [UserController:42] - 用户登录成功, userId=1001, ip=192.168.1.1
```

| 字段 | 模式 | 说明 |
|------|------|------|
| 时间戳 | `%d{yyyy-MM-dd HH:mm:ss.SSS}` | 精确到毫秒 |
| 日志级别 | `%level` | 大写，如 INFO、ERROR |
| 线程名 | `%t` | 方便多线程问题排查 |
| 链路追踪ID | `%X{traceId}` | MDC 中的 traceId |
| 类名.行号 | `%c{1.}:%L` | 最后一级类名 + 行号 |
| 消息 | `%msg` | 日志内容 |
| 异常堆栈 | `%ex%n` | 完整异常信息 |

---

## 3. 敏感数据脱敏

### 3.1 脱敏工具类

```java
package com.example.project.util;

import java.util.regex.Pattern;

public final class MaskUtils {

    private MaskUtils() {}

    /**
     * 手机号脱敏：138****1234
     */
    public static String maskPhone(String phone) {
        if (phone == null || phone.length() != 11) {
            return "***";
        }
        return phone.substring(0, 3) + "****" + phone.substring(7);
    }

    /**
     * 身份证脱敏：3401****1234
     */
    public static String maskIdCard(String idCard) {
        if (idCard == null || idCard.length() < 8) {
            return "***";
        }
        return idCard.substring(0, 4) + "****" + idCard.substring(idCard.length() - 4);
    }

    /**
     * 邮箱脱敏：e***@example.com
     */
    public static String maskEmail(String email) {
        if (email == null || !email.contains("@")) {
            return "***";
        }
        int at = email.indexOf("@");
        return email.charAt(0) + "***" + email.substring(at);
    }

    /**
     * 银行卡脱敏：6222000****1234
     */
    public static String maskBankCard(String cardNo) {
        if (cardNo == null || cardNo.length() < 7) {
            return "***";
        }
        return cardNo.substring(0, 7) + "****" + cardNo.substring(cardNo.length() - 4);
    }

    /**
     * 字符串中间脱敏
     */
    public static String maskMiddle(String str, int prefix, int suffix) {
        if (str == null || str.length() <= prefix + suffix) {
            return "***";
        }
        return str.substring(0, prefix) + "****" + str.substring(str.length() - suffix);
    }
}
```

### 3.2 Log4j2 脱敏 Rewrite 策略

```java
package com.example.project.config;

import org.apache.logging.log4j.core.LogEvent;
import org.apache.logging.log4j.core.appender.rewrite.RewritePolicy;
import org.apache.logging.log4j.core.config.plugins.Plugin;
import org.apache.logging.log4j.core.config.plugins.PluginFactory;
import org.apache.logging.log4j.message.Message;
import org.apache.logging.log4j.message.SimpleMessage;

import java.util.regex.Pattern;

@Plugin(name = "SensitiveDataRewritePolicy", category = "Core", elementType = "rewritePolicy")
public class SensitiveDataRewritePolicy implements RewritePolicy {

    // 简单的正则脱敏（生产可用更严谨的方案）
    private static final Pattern ID_CARD_PATTERN =
            Pattern.compile("\\b(\\d{6})(\\d{8,10})(\\d{4})\\b");
    private static final Pattern PHONE_PATTERN =
            Pattern.compile("\\b(1[3-9]\\d)\\d{4}(\\d{4})\\b");

    @Override
    public LogEvent rewrite(LogEvent source) {
        Message msg = source.getMessage();
        String formatted = msg.getFormattedMessage();

        String masked = ID_CARD_PATTERN.matcher(formatted).replaceAll("$1****$3");
        masked = PHONE_PATTERN.matcher(masked).replaceAll("$1****$2");

        if (!masked.equals(formatted)) {
            return new LogEventReplacement(source, new SimpleMessage(masked));
        }
        return source;
    }

    @PluginFactory
    public static SensitiveDataRewritePolicy createPolicy() {
        return new SensitiveDataRewritePolicy();
    }
}
```

### 3.3 日志打印脱敏示例

```java
@Slf4j
@Service
public class UserServiceImpl {

    // 错误：直接打印敏感信息
    log.info("用户注册成功, phone={}, idCard={}", phone, idCard);

    // 正确：脱敏后打印
    log.info("用户注册成功, phone={}, idCard={}",
             MaskUtils.maskPhone(phone),
             MaskUtils.maskIdCard(idCard));

    // 正确：整对象打印使用覆盖 toString()
    // UserPO 的 @ToString.Exclude 排除敏感字段
}
```

---

## 4. MDC 链路追踪

### 4.1 拦截器注入 traceId

```java
package com.example.project.web.interceptor;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.slf4j.MDC;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

import java.util.UUID;

@Slf4j
@Component
public class TraceInterceptor implements HandlerInterceptor {

    private static final String TRACE_ID = "traceId";
    private static final String SPAN_ID = "spanId";
    private static final String USER_ID = "userId";

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                             Object handler) {
        // 优先使用上游传递的 traceId
        String traceId = request.getHeader("X-Trace-Id");
        if (traceId == null || traceId.isBlank()) {
            traceId = generateTraceId();
        }
        MDC.put(TRACE_ID, traceId);
        MDC.put(SPAN_ID, generateSpanId());
        response.addHeader("X-Trace-Id", traceId);
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                                Object handler, Exception ex) {
        MDC.clear();
    }

    private String generateTraceId() {
        return UUID.randomUUID().toString().replace("-", "").substring(0, 24);
    }

    private String generateSpanId() {
        return UUID.randomUUID().toString().replace("-", "").substring(0, 12);
    }

    public static void setUserId(String userId) {
        MDC.put(USER_ID, userId);
    }
}
```

### 4.2 异步执行时传递 MDC

```java
package com.example.project.config;

import org.slf4j.MDC;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import java.util.Map;
import java.util.concurrent.Callable;
import java.util.concurrent.Executor;
import java.util.concurrent.FutureTask;

@Configuration
public class AsyncConfig {

    @Bean("taskExecutor")
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("async-task-");
        executor.setTaskDecorator(TraceTaskDecorator::new);
        executor.initialize();
        return executor;
    }

    /**
     * 包装任务，传递 MDC 上下文
     */
    private static class TraceTaskDecorator implements Runnable, Callable<Object> {

        private final Runnable runnable;
        private final Callable<Object> callable;
        private final Map<String, String> context;

        public TraceTaskDecorator(Runnable runnable) {
            this.runnable = runnable;
            this.callable = null;
            this.context = MDC.getCopyOfContextMap();
        }

        public TraceTaskDecorator(Callable<Object> callable) {
            this.runnable = null;
            this.callable = callable;
            this.context = MDC.getCopyOfContextMap();
        }

        @Override
        public void run() {
            if (context != null) MDC.setContextMap(context);
            try { runnable.run(); } finally { MDC.clear(); }
        }

        @Override
        public Object call() throws Exception {
            if (context != null) MDC.setContextMap(context);
            try { return callable.call(); } finally { MDC.clear(); }
        }
    }
}
```

---

## 5. 各层日志规范

### 5.1 Controller 层

```java
@Slf4j
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    @GetMapping("/{id}")
    public R<UserDetailVO> getUserById(@PathVariable Long id) {
        log.info("获取用户详情: userId={}", id);
        UserDetailVO vo = userService.getUserById(id);
        log.debug("获取用户详情成功: userId={}, username={}", id, vo.getUsername());
        return R.ok(vo);
    }

    @PostMapping
    public R<Void> createUser(@Valid @RequestBody UserCreateDTO dto) {
        log.info("创建用户: username={}, phone={}",
                 dto.getUsername(), MaskUtils.maskPhone(dto.getPhone()));
        userService.createUser(dto);
        log.info("创建用户成功: username={}", dto.getUsername());
        return R.ok();
    }
}
```

### 5.2 Service 层

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {

    private final UserMapper userMapper;
    private final UserConverter userConverter;

    @Override
    public UserDetailVO getUserById(Long id) {
        log.debug("查询用户: id={}", id);
        UserPO user = userMapper.selectById(id);
        if (user == null) {
            log.warn("用户不存在: id={}", id);
            throw new EntityNotFoundException("用户", id);
        }
        log.debug("查询用户成功: id={}, username={}", id, user.getUsername());
        return userConverter.toDetailVO(user);
    }

    @Override
    @Transactional(rollbackFor = Exception.class)
    public void createUser(UserCreateDTO dto) {
        log.debug("开始创建用户: username={}", dto.getUsername());
        if (userMapper.selectByUsername(dto.getUsername()) != null) {
            log.warn("用户名已存在: {}", dto.getUsername());
            throw new DuplicateEntityException("用户名", dto.getUsername());
        }
        UserPO user = userConverter.toEntity(dto);
        int rows = userMapper.insert(user);
        log.info("创建用户完成: username={}, rows={}", dto.getUsername(), rows);
    }
}
```

### 5.3 Mapper 层

> Mapper 层通常不开 debug 日志打印参数，因为 MyBatis-Plus 已能输出 SQL。

```java
@Mapper
public interface UserMapper extends BaseMapper<UserPO> {
    // 仅在复杂业务逻辑中需要打印 debug
}
```

```yaml
# 打印 MyBatis SQL 日志（仅开发环境）
logging:
  level:
    com.example.project.mapper: DEBUG
    com.baomidou.mybatisplus: DEBUG
```

---

## 6. 性能日志

### 6.1 方法耗时记录

```java
@Slf4j
@Component
public class PerformanceLog {

    /**
     * 记录耗时的函数式封装
     */
    public static void timed(String operation, Runnable action) {
        long start = System.nanoTime();
        try {
            action.run();
        } finally {
            long elapsed = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start);
            if (elapsed > 500) {
                log.warn("{} 执行耗时 {}ms", operation, elapsed);
            } else {
                log.debug("{} 执行耗时 {}ms", operation, elapsed);
            }
        }
    }

    public static <T> T timed(String operation, Supplier<T> action) {
        long start = System.nanoTime();
        try {
            return action.get();
        } finally {
            long elapsed = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start);
            if (elapsed > 500) {
                log.warn("{} 执行耗时 {}ms", operation, elapsed);
            } else {
                log.debug("{} 执行耗时 {}ms", operation, elapsed);
            }
        }
    }
}

// 使用示例
UserPO user = PerformanceLog.timed("查询用户[ID=" + userId + "]", () -> userMapper.selectById(userId));
```

### 6.2 AOP 自动记录

```java
package com.example.project.aop;

import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.stereotype.Component;

import java.util.concurrent.TimeUnit;

@Slf4j
@Aspect
@Component
public class ServiceLogAspect {

    @Pointcut("execution(* com.example.project.service..*(..))")
    public void serviceMethods() {}

    @Around("serviceMethods()")
    public Object logService(ProceedingJoinPoint pjp) throws Throwable {
        String method = pjp.getSignature().toShortString();
        log.debug("开始调用: {}", method);
        long start = System.nanoTime();
        try {
            Object result = pjp.proceed();
            long elapsed = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start);
            if (elapsed > 300) {
                log.warn("慢方法: {} 耗时 {}ms", method, elapsed);
            } else {
                log.debug("结束调用: {} 耗时 {}ms", method, elapsed);
            }
            return result;
        } catch (Exception e) {
            long elapsed = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start);
            log.error("调用失败: {} 耗时 {}ms, error={}", method, elapsed, e.getMessage(), e);
            throw e;
        }
    }
}
```

---

## 7. 日志最佳实践清单

### 7.1 必须遵守

- [ ] 使用 Lombok `@Slf4j`，禁止 `System.out.println`
- [ ] 使用参数化日志 `log.info("a={}, b={}", a, b)`，不用字符串拼接
- [ ] 所有 `log.error` 必须传入 Throwable 对象（`log.error(msg, e)`）
- [ ] 敏感信息必须脱敏后再打印
- [ ] 生产环境关闭 DEBUG 和 TRACE 日志

### 7.2 建议遵守

- [ ] INFO 级别只记录关键业务节点，不是每一步都 INFO
- [ ] 循环内不打印 INFO 日志（每条循环都输出会刷屏）
- [ ] 异常日志只记录一次（Service 层捕获记录后不继续向上层抛时记录在 Service）
- [ ] 工具类不要含有日志输出（交给调用方决定）
- [ ] 打印对象时确保 toString() 没有敏感字段

### 7.3 禁止事项

- [ ] 禁止用 `e.printStackTrace()` 替代日志
- [ ] 禁止在日志中打印密码、Token、完整的身份证号
- [ ] 禁止 `log.info("getUser request:" + request.toString())` 字符串拼接
- [ ] 禁止将大 JSON 无差别输出（如整张表数据）
- [ ] 禁止使用 `e.getMessage()` 作为唯一的异常信息（丢失堆栈）
