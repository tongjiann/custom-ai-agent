# Spring Boot 3 使用规范

## 1. 版本要求

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.x</version>
</parent>
```

核心变更（相对 Spring Boot 2.x）：
- 最低 Java 17，推荐 Java 21
- Jakarta EE 替代 Java EE（`javax.*` → `jakarta.*`）
- 虚拟线程内置支持
- GraalVM 原生编译支持
- 全新的 AOT 引擎

## 2. Bean 配置

### 2.1 配置类声明

```java
@Configuration
public class AppConfig {

    @Bean
    public RestClient restClient(RestClient.Builder builder) {
        return builder
            .requestFactory(new JdkClientHttpRequestFactory())
            .build();
    }

    @Bean
    @ConditionalOnMissingBean
    public ObjectMapper objectMapper() {
        return JsonMapper.builder()
            .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false)
            .serializationInclusion(JsonInclude.Include.NON_NULL)
            .addModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
            .build();
    }
}
```

### 2.2 条件装配

```java
@Configuration
public class ConditionalConfig {

    @Bean
    @ConditionalOnProperty(name = "cache.type", havingValue = "redis")
    public CacheManager redisCacheManager(RedisConnectionFactory factory) {
        return RedisCacheManager.builder(factory).build();
    }

    @Bean
    @ConditionalOnProperty(name = "cache.type", havingValue = "caffeine", matchIfMissing = true)
    public CacheManager caffeineCacheManager() {
        return new CaffeineCacheManager();
    }

    @Bean
    @ConditionalOnMissingBean(name = "emailService")
    @ConditionalOnClass(name = "com.sendgrid.SendGrid")
    public EmailService sendGridEmailService() {
        return new SendGridEmailService();
    }

    @Bean
    @Profile("dev")
    public DataInitializer devDataInitializer() {
        return new DevDataInitializer();
    }
}
```

### 2.3 Bean 生命周期

```java
@Configuration
public class LifecycleConfig {

    @Bean(initMethod = "init", destroyMethod = "cleanup")
    public CustomService customService() {
        return new CustomService();
    }
}

@Component
public class CustomService implements InitializingBean, DisposableBean {

    @Override
    public void afterPropertiesSet() {
        log.info("Bean 初始化完成");
    }

    @Override
    public void destroy() {
        log.info("Bean 销毁");
    }
}
```

## 3. 属性绑定

### 3.1 @ConfigurationProperties（推荐）

```java
@Data
@ConfigurationProperties(prefix = "app.security")
@Component
public class SecurityProperties {

    private String jwtSecret;

    private Long jwtExpiration = 3600L; // 默认 1 小时

    private Long refreshExpiration = 604800L; // 默认 7 天

    private List<String> allowedOrigins = List.of("http://localhost:3000");

    private Cors cors = new Cors();

    @Data
    public static class Cors {
        private Boolean enabled = true;
        private String pathPattern = "/api/**";
    }

    // JSR-303 校验
    @NotBlank
    public String getJwtSecret() {
        return jwtSecret;
    }
}
```

```yaml
app:
  security:
    jwt-secret: ${JWT_SECRET}
    jwt-expiration: 7200
    allowed-origins:
      - http://localhost:3000
      - https://example.com
    cors:
      enabled: true
      path-pattern: /api/**
```

### 3.2 @Value 注入

```java
// 单属性注入
@Component
public class OssService {

    @Value("${oss.endpoint}")
    private String endpoint;

    @Value("${oss.access-key}")
    private String accessKey;

    @Value("${oss.secret-key}")
    private String secretKey;

    @Value("${oss.bucket:default-bucket}") // SpirngEL 默认值
    private String bucket;
}
```

### 3.3 启用属性处理器

```xml
<!-- 编译时生成 spring-configuration-metadata.json -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```

## 4. Profile 管理

### 4.1 Profile 分组

```yaml
# application.yml
spring:
  profiles:
    group:
      dev:
        - common
        - dev-db
        - dev-redis
      prod:
        - common
        - prod-db
        - prod-redis
```

### 4.2 条件 Bean（按 Profile）

```java
@Component
@Profile("dev")
public class ConsoleEmailService implements EmailService {
    @Override
    public void send(String to, String subject, String body) {
        log.info("[DEV] 模拟发送邮件: to={}, subject={}", to, subject);
    }
}

@Component
@Profile("prod")
public class SendGridEmailService implements EmailService {
    @Override
    public void send(String to, String subject, String body) {
        // 真实的 SendGrid API 调用
    }
}
```

### 4.3 环境注入

```java
@Service
@RequiredArgsConstructor
public class EnvAwareService {
    private final Environment environment;

    public String getActiveProfile() {
        return String.join(",", environment.getActiveProfiles());
    }

    public boolean isDev() {
        return environment.matchesProfiles("dev");
    }
}
```

## 5. 定时任务

### 5.1 启用调度

```java
@Configuration
@EnableScheduling
public class ScheduleConfig implements SchedulingConfigurer {

    @Override
    public void configureTasks(ScheduledTaskRegistrar taskRegistrar) {
        // 使用虚拟线程的线程池
        taskRegistrar.setScheduler(
            Executors.newScheduledThreadPool(
                Runtime.getRuntime().availableProcessors(),
                Thread.ofVirtual().factory()
            )
        );
    }
}
```

### 5.2 声明定时任务

```java
@Component
@RequiredArgsConstructor
public class ScheduledTasks {
    private final UserService userService;

    @Scheduled(cron = "0 0 2 * * ?") // 每天凌晨 2 点
    public void cleanExpiredTokens() {
        log.info("开始清理过期 Token");
        userService.cleanExpiredTokens();
        log.info("过期 Token 清理完成");
    }

    @Scheduled(fixedRate = 60000, initialDelay = 5000) // 每分钟
    public void syncDataFromExternal() {
        // ...
    }
}
```

### 5.3 Cron 表达式速查

```
秒 分 时 日 月 星期
0  0  2  * *  ?      每天凌晨 2 点
0  0  9  * *  MON-FRI 工作日 9 点
0  */10 *  * *  ?     每 10 分钟
0  0  0  1  *  ?      每月 1 号 0 点
```

## 6. 异步处理（虚拟线程）

### 6.1 启用异步

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {

    @Override
    public Executor getAsyncExecutor() {
        return Executors.newVirtualThreadPerTaskExecutor();
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) ->
            log.error("异步方法 {} 执行异常", method.getName(), ex);
    }
}
```

### 6.2 异步方法声明

```java
@Service
@RequiredArgsConstructor
public class NotificationService {

    @Async
    public CompletableFuture<Void> sendEmailAsync(String to, String subject, String body) {
        emailService.send(to, subject, body);
        return CompletableFuture.completedFuture(null);
    }

    @Async
    public CompletableFuture<String> generateReportAsync(ReportRequest request) {
        String result = reportEngine.generate(request);
        return CompletableFuture.completedFuture(result);
    }

    // 批量异步 + 聚合结果
    public List<String> batchProcess(List<Long> ids) {
        List<CompletableFuture<String>> futures = ids.stream()
            .map(id -> CompletableFuture.supplyAsync(
                () -> doProcess(id),
                Executors.newVirtualThreadPerTaskExecutor()
            ))
            .toList();

        return futures.stream()
            .map(CompletableFuture::join)
            .toList();
    }
}
```

### 6.3 虚拟线程注意事项

```java
// ❌ 虚拟线程中不要使用 synchronized（会导致 pinning）
private final Lock lock = new ReentrantLock(); // 用 ReentrantLock 替代

// ❌ 虚拟线程中不要使用 ThreadLocal 累积大量对象
// 如果必须使用，考虑作用域值 ScopedValue（Java 21 孵化）
```

## 7. AOP 使用

### 7.1 日志切面

```java
@Slf4j
@Aspect
@Component
public class LogAspect {

    @Pointcut("execution(* com.example..controller..*(..))")
    public void controllerPointcut() {}

    @Around("controllerPointcut()")
    public Object logAround(ProceedingJoinPoint joinPoint) throws Throwable {
        String method = joinPoint.getSignature().toShortString();
        Object[] args = joinPoint.getArgs();

        log.info("请求开始: {} 参数: {}", method, args);
        long start = System.currentTimeMillis();

        try {
            Object result = joinPoint.proceed();
            long elapsed = System.currentTimeMillis() - start;
            log.info("请求完成: {} 耗时: {}ms", method, elapsed);
            return result;
        } catch (Exception e) {
            long elapsed = System.currentTimeMillis() - start;
            log.error("请求异常: {} 耗时: {}ms 错误: {}", method, elapsed, e.getMessage());
            throw e;
        }
    }
}
```

### 7.2 缓存切面

```java
@Slf4j
@Aspect
@Component
public class CacheAspect {

    @Pointcut("@annotation(com.example.annotation.LocalCache)")
    public void cachePointcut() {}

    @Around("cachePointcut() && @annotation(localCache)")
    public Object cacheAround(ProceedingJoinPoint joinPoint, LocalCache localCache) throws Throwable {
        String key = buildCacheKey(joinPoint, localCache);
        Object cached = cacheManager.get(key);
        if (cached != null) {
            return cached;
        }

        Object result = joinPoint.proceed();
        cacheManager.put(key, result, localCache.ttl(), localCache.unit());
        return result;
    }
}
```

### 7.3 分布式锁切面

```java
@Aspect
@Component
@RequiredArgsConstructor
public class DistributedLockAspect {
    private final RedissonClient redissonClient;

    @Pointcut("@annotation(com.example.annotation.DistributedLock)")
    public void lockPointcut() {}

    @Around("lockPointcut() && @annotation(distributedLock)")
    public Object lockAround(ProceedingJoinPoint joinPoint, DistributedLock distributedLock) throws Throwable {
        String key = distributedLock.key();
        RLock lock = redissonClient.getLock(key);

        if (lock.tryLock(distributedLock.waitTime(), distributedLock.leaseTime(), distributedLock.unit())) {
            try {
                return joinPoint.proceed();
            } finally {
                lock.unlock();
            }
        }
        throw new BusinessException("获取分布式锁失败");
    }
}
```

## 8. 统一响应格式

### 8.1 响应体封装

```java
@Data
public class Result<T> {
    private int code;
    private String message;
    private T data;
    private long timestamp;

    private Result(int code, String message, T data) {
        this.code = code;
        this.message = message;
        this.data = data;
        this.timestamp = System.currentTimeMillis();
    }

    public static <T> Result<T> success(T data) {
        return new Result<>(200, "操作成功", data);
    }

    public static <T> Result<T> success() {
        return success(null);
    }

    public static <T> Result<T> error(int code, String message) {
        return new Result<>(code, message, null);
    }

    public static <T> Result<T> error(String message) {
        return error(500, message);
    }
}
```

### 8.2 全局响应包装

```java
@RestControllerAdvice
public class ResponseAdvice implements ResponseBodyAdvice<Object> {

    @Override
    public boolean supports(MethodParameter returnType, Class converterType) {
        // 不需要包装的情况：已返回 Result、文件下载、流式响应等
        Class<?> type = returnType.getParameterType();
        return type != Result.class
            && type != ResponseEntity.class
            && type != StreamingResponseBody.class;
    }

    @Override
    public Object beforeBodyWrite(Object body, MethodParameter returnType,
                                   MediaType selectedContentType,
                                   Class selectedConverterType,
                                   ServerHttpRequest request, ServerHttpResponse response) {
        return Result.success(body);
    }
}
```

## 9. 全局异常处理

```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Result<Void> handleBusinessException(BusinessException e) {
        log.warn("业务异常: {}", e.getMessage());
        return Result.error(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(AuthException.class)
    @ResponseStatus(HttpStatus.UNAUTHORIZED)
    public Result<Void> handleAuthException(AuthException e) {
        return Result.error(401, e.getMessage());
    }

    @ExceptionHandler(ForbiddenException.class)
    @ResponseStatus(HttpStatus.FORBIDDEN)
    public Result<Void> handleForbiddenException(ForbiddenException e) {
        return Result.error(403, "权限不足");
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Result<List<ValidationError>> handleValidation(MethodArgumentNotValidException e) {
        List<ValidationError> errors = e.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(fe -> new ValidationError(fe.getField(), fe.getDefaultMessage()))
            .toList();
        return Result.error(400, "参数校验失败").withData(errors);
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public Result<Void> handleException(Exception e) {
        log.error("系统异常", e);
        return Result.error(500, "服务器内部错误");
    }
}
```

## 10. 拦截器配置

```java
@Configuration
@RequiredArgsConstructor
public class WebMvcConfig implements WebMvcConfigurer {
    private final AuthInterceptor authInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(authInterceptor)
            .addPathPatterns("/api/**")
            .excludePathPatterns(
                "/api/auth/login",
                "/api/auth/register",
                "/api/public/**"
            );
    }
}

@Component
@RequiredArgsConstructor
public class AuthInterceptor implements HandlerInterceptor {
    private final JwtService jwtService;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                             Object handler) {
        String token = extractToken(request);
        if (!jwtService.validate(token)) {
            throw new AuthException("Token 无效或已过期");
        }
        UserContext.setCurrentUser(jwtService.parse(token));
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                                 Object handler, Exception ex) {
        UserContext.clear();
    }
}
```
