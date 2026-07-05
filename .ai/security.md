# 安全规范

## 一、认证与授权（Spring Security）

### 1.1 安全配置

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            // 禁用不必要的默认功能（如用 JWT 则禁用 CSRF）
            .csrf(AbstractHttpConfigurer::disable)
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            // 路由权限
            .authorizeHttpRequests(auth -> auth
                // 公开端点
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                // 角色权限
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers(HttpMethod.GET, "/api/orders/**").hasAnyRole("USER", "ADMIN")
                .requestMatchers(HttpMethod.POST, "/api/orders/**").hasRole("USER")
                // 其余需要认证
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint((request, response, authException) -> {
                    response.setStatus(HttpStatus.UNAUTHORIZED.value());
                    response.setContentType("application/json;charset=UTF-8");
                    response.getWriter().write("{\"code\":401,\"message\":\"未认证\"}");
                })
                .accessDeniedHandler((request, response, accessDeniedException) -> {
                    response.setStatus(HttpStatus.FORBIDDEN.value());
                    response.setContentType("application/json;charset=UTF-8");
                    response.getWriter().write("{\"code\":403,\"message\":\"无权限\"}");
                })
            )
            .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);  // 强度 12（推荐 10-12）
    }
}
```

### 1.2 方法级授权

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    // 角色检查
    @PreAuthorize("hasRole('USER')")
    @PostMapping
    public OrderDto createOrder(@RequestBody CreateOrderRequest request) {
        return orderService.createOrder(request);
    }

    // 所有者检查：只能操作自己的订单
    @PreAuthorize("hasRole('USER') and @orderSecurity.isOwner(#orderId, authentication)")
    @PutMapping("/{orderId}")
    public OrderDto updateOrder(@PathVariable Long orderId, @RequestBody UpdateOrderRequest request) {
        return orderService.updateOrder(orderId, request);
    }

    // 权限表达式
    @PreAuthorize("hasAnyRole('ADMIN', 'SUPERVISOR') or @orderSecurity.isOwner(#orderId, authentication)")
    @GetMapping("/{orderId}")
    public OrderDto getOrder(@PathVariable Long orderId) {
        return orderService.getOrder(orderId);
    }
}

@Component("orderSecurity")
public class OrderSecurity {

    private final OrderRepository orderRepository;

    public boolean isOwner(Long orderId, Authentication authentication) {
        String username = authentication.getName();
        return orderRepository.findById(orderId)
                .map(order -> order.getUserId().equals(username))
                .orElse(false);
    }
}
```

---

## 二、JWT Token 管理

### 2.1 Token 生成与验证

```java
@Component
public class JwtTokenProvider {

    @Value("${jwt.secret}")
    private String secret;

    @Value("${jwt.access-token-expiration:900000}")  // 15 分钟
    private long accessTokenExpiration;

    @Value("${jwt.refresh-token-expiration:604800000}")  // 7 天
    private long refreshTokenExpiration;

    private SecretKey getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(secret);
        return Keys.hmacShaKeyFor(keyBytes);
    }

    public String generateAccessToken(UserDetails userDetails) {
        return Jwts.builder()
                .subject(userDetails.getUsername())
                .claim("roles", userDetails.getAuthorities().stream()
                        .map(GrantedAuthority::getAuthority)
                        .toList())
                .issuedAt(new Date())
                .expiration(new Date(System.currentTimeMillis() + accessTokenExpiration))
                .id(UUID.randomUUID().toString())
                .signWith(getSigningKey())
                .compact();
    }

    public String generateRefreshToken(String username) {
        return Jwts.builder()
                .subject(username)
                .issuedAt(new Date())
                .expiration(new Date(System.currentTimeMillis() + refreshTokenExpiration))
                .id(UUID.randomUUID().toString())
                .signWith(getSigningKey())
                .compact();
    }

    public boolean validateToken(String token) {
        try {
            Jwts.parser()
                    .verifyWith(getSigningKey())
                    .build()
                    .parseSignedClaims(token);
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            log.warn("JWT 验证失败：{}", e.getMessage());
            return false;
        }
    }

    public String getUsernameFromToken(String token) {
        return Jwts.parser()
                .verifyWith(getSigningKey())
                .build()
                .parseSignedClaims(token)
                .getPayload()
                .getSubject();
    }
}
```

### 2.2 JWT 安全要点

```
✅ 使用 HS256 或 RS256 签名，密钥长度 ≥256 位
✅ Access Token 有效期 ≤ 15 分钟
✅ Refresh Token 有效期 ≤ 7 天，使用 HttpOnly Cookie
✅ 不要在 JWT Payload 中存储敏感信息（密码、身份证号等）
✅ Token 过期时返回 401，前端自动刷新
✅ 黑名单机制：登出后将 Token jti 加入 Redis 黑名单
❌ 不要在 URL 参数中传递 Token
❌ 不要使用 "none" 算法
❌ 不要将 Token 存储在 localStorage（受 XSS 攻击）
```

### 2.3 Token 刷新流程

```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {

    @PostMapping("/refresh")
    public ResponseEntity<TokenResponse> refreshToken(
            @CookieValue(name = "refresh_token", required = false) String refreshToken) {

        if (refreshToken == null || !jwtTokenProvider.validateToken(refreshToken)) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }

        String username = jwtTokenProvider.getUsernameFromToken(refreshToken);
        UserDetails userDetails = userDetailsService.loadUserByUsername(username);

        String newAccessToken = jwtTokenProvider.generateAccessToken(userDetails);

        return ResponseEntity.ok(new TokenResponse(newAccessToken));
    }
}
```

---

## 三、CSRF 保护

### 3.1 前后端分离架构

前后端分离且使用 JWT 认证（Authorization Header）时，默认禁用 CSRF：

```java
.csrf(AbstractHttpConfigurer::disable)
```

### 3.2 传统 MVC（Session + Cookie）

如需 CSRF 保护，保持默认启用：

```java
.csrf(Customizer.withDefaults())  // 默认启用
```

前端需在每个请求头中携带 CSRF Token：

```html
<meta name="_csrf" content="${_csrf.token}" />
<meta name="_csrf_header" content="${_csrf.headerName}" />
```

---

## 四、XSS 防护

### 4.1 输出编码

```java
// ✅ 后端返回 JSON 时使用正确的 Content-Type
response.setContentType("application/json;charset=UTF-8");

// ✅ 前端使用 Vue/React 模板（默认转义）
<div>{{ userInput }}</div>     <!-- 自动 HTML 转义 -->
<div v-html="userInput"></div> <!-- ❌ 危险：绕过转义 -->

// ✅ 必须使用 v-html 时先消毒
import DOMPurify from 'dompurify'
const sanitized = DOMPurify.sanitize(userInput)
```

### 4.2 Content-Security-Policy

```java
@Configuration
public class SecurityHeaderConfig {

    @Bean
    public WebFilter securityHeadersFilter() {
        return (exchange, chain) -> {
            ServerHttpResponse response = exchange.getResponse();
            HttpHeaders headers = response.getHeaders();

            headers.set("Content-Security-Policy",
                "default-src 'self'; " +
                "script-src 'self' 'nonce-{random}' 'strict-dynamic'; " +
                "style-src 'self' 'unsafe-inline'; " +
                "img-src 'self' data: https:; " +
                "font-src 'self'; " +
                "connect-src 'self' https://api.example.com");

            return chain.filter(exchange);
        };
    }
}
```

### 4.3 输入消毒

```java
@Component
public class XssSanitizer {

    public String sanitize(String input) {
        if (input == null) return null;
        return input
                .replace("&", "&amp;")
                .replace("<", "&lt;")
                .replace(">", "&gt;")
                .replace("\"", "&quot;")
                .replace("'", "&#x27;")
                .replace("/", "&#x2F;");
    }
}

// 在 Controller 层或 Filter 层统一处理
@RestControllerAdvice
public class XssSanitizeAdvice {

    @InitBinder
    public void initBinder(WebDataBinder binder) {
        binder.registerCustomEditor(String.class, new PropertyEditorSupport() {
            @Override
            public void setAsText(String text) {
                setValue(text == null ? null : HtmlUtils.htmlEscape(text));
            }
        });
    }
}
```

---

## 五、SQL 注入防护

### 5.1 根本原则：使用参数化查询

```java
// ✅ JPA：方法命名查询（自动参数化）
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);  // 安全：参数化
    List<User> findByUsernameContaining(String keyword);  // 安全
}

// ✅ @Query 带参数
@Query("SELECT u FROM User u WHERE u.username = :username")
Optional<User> findByUsernameSafe(@Param("username") String username);

// ✅ 原生查询也要参数化
@Query(value = "SELECT * FROM users WHERE username = :username", nativeQuery = true)
Optional<User> findByUsernameNative(@Param("username") String username);

// ❌ 永远不要拼接 SQL
String sql = "SELECT * FROM users WHERE username = '" + username + "'";  // 危险！

// ✅ JDBC PreparedStatement
String sql = "SELECT * FROM users WHERE username = ?";
PreparedStatement ps = connection.prepareStatement(sql);
ps.setString(1, username);  // 安全

// ✅ JdbcTemplate
jdbcTemplate.query(
    "SELECT * FROM users WHERE username = ?",
    new Object[]{username},
    rowMapper
);
```

### 5.2 动态排序/分组/表名（特殊情况）

当参数化查询不适用（如动态 ORDER BY），必须白名单校验：

```java
public List<User> getUsersByOrder(String orderBy) {
    // ✅ 白名单验证
    Set<String> ALLOWED_COLUMNS = Set.of("id", "username", "email", "created_at");
    if (!ALLOWED_COLUMNS.contains(orderBy)) {
        throw new IllegalArgumentException("无效的排序字段：" + orderBy);
    }

    // orderBy 已通过白名单验证，相对安全
    return jdbcTemplate.query(
        "SELECT * FROM users ORDER BY " + orderBy,
        userRowMapper
    );
}
```

---

## 六、输入验证与消毒

### 6.1 Bean Validation

```java
public class CreateUserRequest {

    @NotBlank(message = "用户名不能为空")
    @Size(min = 3, max = 20, message = "用户名长度应在 3-20 之间")
    @Pattern(regexp = "^[a-zA-Z0-9_]+$", message = "用户名只能包含字母、数字和下划线")
    private String username;

    @NotBlank(message = "密码不能为空")
    @Size(min = 8, max = 64, message = "密码长度应在 8-64 之间")
    @Pattern(
        regexp = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]+$",
        message = "密码必须包含大小写字母、数字和特殊字符"
    )
    private String password;

    @NotBlank
    @Email(message = "邮箱格式不正确")
    @Size(max = 100)
    private String email;

    @NotBlank
    @Pattern(regexp = "^1[3-9]\\d{9}$", message = "手机号格式不正确")
    private String phone;

    @Min(value = 0, message = "年龄不能为负数")
    @Max(value = 150, message = "年龄超出合理范围")
    private Integer age;
}
```

### 6.2 Controller 层验证

```java
@RestController
@RequestMapping("/api/users")
@Validated
public class UserController {

    @PostMapping
    public ResponseEntity<UserDto> createUser(
            @Valid @RequestBody CreateUserRequest request) {
        // @Valid 触发验证
        UserDto user = userService.createUser(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(user);
    }

    // 路径参数验证
    @GetMapping("/{id}")
    public ResponseEntity<UserDto> getUser(
            @PathVariable @Min(1) @Max(999999999) Long id) {
        return ResponseEntity.ok(userService.getUser(id));
    }
}
```

### 6.3 全局异常处理

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        List<FieldError> fieldErrors = ex.getBindingResult().getFieldErrors();
        String message = fieldErrors.stream()
                .map(e -> e.getField() + ": " + e.getDefaultMessage())
                .collect(Collectors.joining("; "));

        return ResponseEntity.badRequest()
                .body(new ErrorResponse("VALIDATION_ERROR", message));
    }

    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ErrorResponse> handleConstraintViolation(ConstraintViolationException ex) {
        String message = ex.getConstraintViolations().stream()
                .map(v -> v.getPropertyPath() + ": " + v.getMessage())
                .collect(Collectors.joining("; "));

        return ResponseEntity.badRequest()
                .body(new ErrorResponse("VALIDATION_ERROR", message));
    }
}
```

---

## 七、敏感数据加密

### 7.1 数据库存储加密

```java
@Converter
public class SensitiveFieldEncryptor implements AttributeConverter<String, String> {

    private static final String ALGORITHM = "AES/GCM/NoPadding";
    private static final String KEY_ENV_VAR = "DB_ENCRYPTION_KEY";  // 256-bit Base64

    @Override
    public String convertToDatabaseColumn(String plainText) {
        if (plainText == null) return null;
        try {
            SecretKey key = getKey();
            Cipher cipher = Cipher.getInstance(ALGORITHM);
            byte[] iv = new byte[12];
            new SecureRandom().nextBytes(iv);
            GCMParameterSpec spec = new GCMParameterSpec(128, iv);
            cipher.init(Cipher.ENCRYPT_MODE, key, spec);
            byte[] encrypted = cipher.doFinal(plainText.getBytes(StandardCharsets.UTF_8));
            // 存储 IV + 密文（Base64 编码）
            byte[] combined = ByteBuffer.allocate(iv.length + encrypted.length)
                    .put(iv).put(encrypted).array();
            return Base64.getEncoder().encodeToString(combined);
        } catch (Exception e) {
            throw new RuntimeException("加密失败", e);
        }
    }

    @Override
    public String convertToEntityAttribute(String dbData) {
        if (dbData == null) return null;
        try {
            SecretKey key = getKey();
            byte[] combined = Base64.getDecoder().decode(dbData);
            ByteBuffer buffer = ByteBuffer.wrap(combined);
            byte[] iv = new byte[12];
            byte[] encrypted = new byte[combined.length - 12];
            buffer.get(iv).get(encrypted);
            GCMParameterSpec spec = new GCMParameterSpec(128, iv);
            Cipher cipher = Cipher.getInstance(ALGORITHM);
            cipher.init(Cipher.DECRYPT_MODE, key, spec);
            return new String(cipher.doFinal(encrypted), StandardCharsets.UTF_8);
        } catch (Exception e) {
            throw new RuntimeException("解密失败", e);
        }
    }

    private SecretKey getKey() {
        String keyStr = System.getenv(KEY_ENV_VAR);
        if (keyStr == null) {
            throw new IllegalStateException("未设置加密密钥环境变量 " + KEY_ENV_VAR);
        }
        byte[] keyBytes = Base64.getDecoder().decode(keyStr);
        return new SecretKeySpec(keyBytes, "AES");
    }
}

// 使用
@Entity
public class User {
    @Convert(converter = SensitiveFieldEncryptor.class)
    private String idCardNumber;  // 身份证号：存储加密，内存解密

    @Convert(converter = SensitiveFieldEncryptor.class)
    private String bankAccount;   // 银行卡号
}
```

### 7.2 日志脱敏

```java
@Component
public class SensitiveMasker {

    public static String maskPhone(String phone) {
        if (phone == null || phone.length() < 7) return "***";
        return phone.substring(0, 3) + "****" + phone.substring(7);
    }

    public static String maskEmail(String email) {
        if (email == null || !email.contains("@")) return "***";
        int at = email.indexOf("@");
        return email.charAt(0) + "***" + email.substring(at);
    }

    public static String maskIdCard(String idCard) {
        if (idCard == null || idCard.length() < 10) return "***";
        return idCard.substring(0, 4) + "****" + idCard.substring(idCard.length() - 4);
    }
}

// Controller 层日志
log.info("用户登录：phone={}", SensitiveMasker.maskPhone(loginRequest.getPhone()));
```

### 7.3 配置文件脱敏

```yaml
# ❌ 不要明文存储密钥
# spring.datasource.password=MyPassword123

# ✅ 使用环境变量
spring:
  datasource:
    password: ${DB_PASSWORD}
  data:
    redis:
      password: ${REDIS_PASSWORD}

jwt:
  secret: ${JWT_SECRET}  # 至少 256 位 Base64 编码

# ✅ 或使用 Jasypt 加密配置文件
# spring.datasource.password=ENC(encrypted_base64_string)

# ✅ 使用 Vault / AWS Secrets Manager 等密钥管理服务
```

---

## 八、安全头部

### 8.1 安全头配置

```java
@Configuration
public class SecurityHeaderConfig {

    @Bean
    public WebFilter securityHeadersFilter() {
        return (exchange, chain) -> {
            ServerHttpResponse response = exchange.getResponse();
            HttpHeaders headers = response.getHeaders();

            // 严格传输安全：仅 HTTPS
            headers.set("Strict-Transport-Security", "max-age=31536000; includeSubDomains");

            // 内容安全策略
            headers.set("Content-Security-Policy", "default-src 'self'; frame-ancestors 'none'");

            // MIME 嗅探防护
            headers.set("X-Content-Type-Options", "nosniff");

            // 点击劫持防护
            headers.set("X-Frame-Options", "DENY");

            // 关闭 XSS 过滤器（已由 CSP 代替）
            headers.set("X-XSS-Protection", "0");

            // Referrer 策略
            headers.set("Referrer-Policy", "strict-origin-when-cross-origin");

            // 权限策略：禁用不必要功能
            headers.set("Permissions-Policy",
                "camera=(), microphone=(), geolocation=(), payment=()");

            // 缓存控制（敏感内容）
            headers.set("Cache-Control", "no-cache, no-store, must-revalidate");
            headers.set("Pragma", "no-cache");
            headers.set("Expires", "0");

            return chain.filter(exchange);
        };
    }
}
```

---

## 九、CORS 配置

```java
@Configuration
public class CorsConfig {

    @Value("${cors.allowed-origins:http://localhost:5173}")
    private String allowedOrigins;

    @Bean
    public CorsFilter corsFilter() {
        CorsConfiguration config = new CorsConfiguration();

        // ✅ 明确允许的源（不要用 "*"）
        config.setAllowedOrigins(List.of(allowedOrigins.split(",")));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-Requested-With"));
        config.setExposedHeaders(List.of("Authorization"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);  // 预检请求缓存 1 小时

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);

        return new CorsFilter(source);
    }
}
```

---

## 十、限流

```java
@Configuration
public class RateLimitConfig {

    @Bean
    public RedisRateLimiter redisRateLimiter(RedisConnectionFactory factory) {
        return new RedisRateLimiter(factory);
    }
}

@Component
public class RateLimitInterceptor implements HandlerInterceptor {

    private final RedisRateLimiter rateLimiter;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                             Object handler) throws Exception {

        String key = getRateLimitKey(request);
        if (!rateLimiter.tryAcquire(key, 60, TimeUnit.SECONDS, 100)) {
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.setContentType("application/json;charset=UTF-8");
            response.getWriter().write("{\"code\":429,\"message\":\"请求过于频繁，请稍后再试\"}");
            return false;
        }
        return true;
    }

    private String getRateLimitKey(HttpServletRequest request) {
        // 优先使用用户 ID，回退到 IP
        String userId = SecurityContextHolder.getContext().getAuthentication() != null ?
                SecurityContextHolder.getContext().getAuthentication().getName() :
                request.getRemoteAddr();
        return "rate_limit:" + userId + ":" + request.getRequestURI();
    }
}
```

---

## 十一、密钥管理

### 11.1 配置清单

```yaml
# ❌ 绝对不要在代码中硬编码
# private static final String SECRET = "my-secret-key-12345";

# ❌ 绝对不要提交到 Git
# application-secret.yml 或包含 googling 密钥值的文件

# ✅ 使用环境变量
jwt:
  secret: ${JWT_SECRET}

# ✅ .gitignore 排除
# *.pem
# *.key
# application-local.yml
# credentials.yml

# ✅ 生产环境使用密钥管理服务
# - HashiCorp Vault
# - AWS Secrets Manager
# - Azure Key Vault
# - Kubernetes Secrets
```

### 11.2 Spring Vault 集成

```java
// application.yml
spring:
  cloud:
    vault:
      uri: https://vault.example.com
      token: ${VAULT_TOKEN}
      kv:
        enabled: true
        backend: secret
        default-context: application-name

// 使用
@Value("${database.password}")
private String databasePassword;  // 从 Vault 加载
```

---

## 十二、安全审计检查清单

### 12.1 开发阶段检查

- [ ] 所有 Controller 入口参数使用 `@Valid` 验证
- [ ] 所有数据库查询使用参数化查询
- [ ] 用户输入在输出到页面时做 HTML 转义
- [ ] 密码使用 BCrypt/SHA-256 存储
- [ ] JWT Secret 长度 ≥ 256 位
- [ ] Access Token 有效期 ≤ 15 分钟
- [ ] 敏感字段（身份证、银行卡）存储加密
- [ ] 日志输出脱敏（手机号、邮箱、密码）
- [ ] 无硬编码密钥/密码
- [ ] 无调试用后门接口

### 12.2 上线前检查

- [ ] HTTPS 已启用
- [ ] 安全头已配置（HSTS、CSP、X-Frame-Options）
- [ ] CORS 限制到具体域名
- [ ] Actuator 端点已保护或禁用
- [ ] 限流已配置
- [ ] 数据库账号仅最小权限
- [ ] 生产环境 `server.error.include-stacktrace=never`
- [ ] 已禁用不必要 HTTP 方法（TRACE、OPTIONS* 等）
- [ ] 依赖漏洞扫描（OWASP Dependency Check）无严重问题
- [ ] 文件上传有限制（大小、类型、病毒扫描）

### 12.3 运维阶段监控

- 记录所有认证尝试（成功和失败）
- 记录敏感操作（删除、导出、权限变更）
- 异常登录检测（新设备/新IP + 二次验证）
- 定期更换密钥（90 天周期）
