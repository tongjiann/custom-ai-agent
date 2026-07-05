# Java 21 编码规范

## 1. 语言版本

本项目统一使用 **Java 21 LTS**，启用虚拟线程预览功能。

```xml
<!-- pom.xml -->
<properties>
    <java.version>21</java.version>
</properties>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <source>21</source>
                <target>21</target>
                <compilerArgs>
                    <arg>--enable-preview</arg>
                </compilerArgs>
            </configuration>
        </plugin>
    </plugins>
</build>
```

## 2. Record（记录类）

### 2.1 适用场景

Record 是 Java 16 正式引入、Java 21 完善的语言特性，用于创建不可变数据载体。

| 适用场景 | 不适用场景 |
|---------|-----------|
| DTO 数据传输对象 | Entity（需要 JPA/MyBatis 代理） |
| 查询参数封装 | 需要可变字段的对象 |
| 返回值封装 | 需要继承的类 |
| 配置属性对象 | 字段超过 10 个（可读性） |
| 值对象（Value Object） | 需要自定义 getter/setter 逻辑 |

### 2.2 Record 声明规范

```java
// ✅ DTO 场景：请求参数
public record UserCreateDTO(
    @NotBlank(message = "用户名不能为空")
    @Size(min = 2, max = 20, message = "用户名长度2-20位")
    String username,

    @Email(message = "邮箱格式不正确")
    String email,

    @NotNull(message = "角色不能为空")
    Long roleId
) {}

// ✅ VO 场景：返回值
public record UserVO(
    Long id,
    String username,
    String email,
    List<String> roles,
    LocalDateTime createdAt
) {
    // 紧凑构造器：参数校验
    public UserVO {
        if (id == null) {
            throw new IllegalArgumentException("id 不能为 null");
        }
    }
}

// ✅ 查询条件封装
public record OrderQueryDTO(
    Long userId,
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    LocalDate startDate,
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    LocalDate endDate,
    Integer pageNum,
    Integer pageSize
) {
    // 派生方法
    public boolean hasUserFilter() {
        return userId != null;
    }
}
```

### 2.3 Record vs Class 对比

```java
// Record 方式（推荐用于 DTO）
public record Point(int x, int y) {
    public Point {
        if (x < 0 || y < 0) {
            throw new IllegalArgumentException("坐标不能为负");
        }
    }
}
// 编译后自动生成：equals、hashCode、toString、所有字段的访问器

// Class 方式（用于 Entity）
@Data
@TableName("t_user")
public class User {
    @TableId(type = IdType.AUTO)
    private Long id;
    private String username;
    private String email;
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createdAt;
    // Entity 必须使用 @Data，因为框架需要 setter 和无参构造
}
```

### 2.4 Record 使用注意事项

```java
// ❌ 错误：Record 不能作为 Entity
public record User(
    Long id,
    String username
) {}
// MyBatis-Plus 无法代理 Record，会抛出异常

// ❌ 错误：Record 中不应有可变集合引用
public record BadRecord(List<String> items) {} // items 可被外部修改

// ✅ 正确：防御性拷贝
public record GoodRecord(List<String> items) {
    public GoodRecord {
        items = List.copyOf(items); // 不可变副本
    }
}

// ✅ Record 的 with 模式（模拟不可变更新）
public record UserRecord(Long id, String name, String email) {
    public UserRecord withName(String newName) {
        return new UserRecord(this.id, newName, this.email);
    }

    public UserRecord withEmail(String newEmail) {
        return new UserRecord(this.id, this.name, newEmail);
    }
}
```

## 3. 模式匹配（Pattern Matching）

### 3.1 Switch 表达式 + 模式匹配

```java
// ✅ Java 21 增强的 switch：支持模式匹配 + when 子句
public String formatResponse(Object response) {
    return switch (response) {
        case null                 -> "空响应";
        case String s             -> s;
        case Integer i when i > 0 -> "正整数: " + i;
        case Integer i            -> "非正整数: " + i;
        case UserVO user          -> user.username();
        case List<?> list         -> "列表，共%d项".formatted(list.size());
        default                   -> response.toString();
    };
}

// ✅ Record 模式匹配（Java 21 正式特性）
public String describePoint(Object obj) {
    return switch (obj) {
        case Point(int x, int y) when x == 0 && y == 0 -> "原点";
        case Point(int x, int y) when x == y           -> "对角线上: (%d, %d)".formatted(x, y);
        case Point(int x, int y)                        -> "普通点: (%d, %d)".formatted(x, y);
        default                                          -> "不是坐标点";
    };
}
```

### 3.2 Instanceof 模式匹配

```java
// Java 16+ 简化语法（无需手动强转）
// ❌ 旧写法
if (obj instanceof UserVO) {
    UserVO user = (UserVO) obj;
    return user.username();
}

// ✅ 新写法
if (obj instanceof UserVO user && user.username() != null) {
    return user.username();
}

// ✅ 类型判断辅助方法
public static <T> Optional<T> tryCast(Object obj, Class<T> type) {
    if (type.isInstance(obj)) {
        return Optional.of(type.cast(obj));
    }
    return Optional.empty();
}
```

## 4. 虚拟线程（Virtual Threads）

### 4.1 启用虚拟线程

```yaml
# application.yml
spring:
  threads:
    virtual:
      enabled: true
```

```java
@Configuration
public class VirtualThreadConfig {

    @Bean("virtualThreadExecutor")
    public ExecutorService virtualThreadExecutor() {
        return Executors.newVirtualThreadPerTaskExecutor();
    }

    @Bean("platformThreadExecutor")
    public ExecutorService platformThreadExecutor() {
        return Executors.newFixedThreadPool(
            Runtime.getRuntime().availableProcessors() * 2
        );
    }
}
```

### 4.2 使用虚拟线程

```java
// ✅ 直接使用
@Service
@RequiredArgsConstructor
public class TaskService {
    private final ExecutorService virtualThreadExecutor;

    public void processBatch(List<Long> ids) {
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            ids.forEach(id -> executor.submit(() -> process(id)));
        }
    }

    // Spring @Async 配合虚拟线程
    @Async("virtualThreadExecutor")
    public CompletableFuture<Integer> processAsync(Long id) {
        // 耗时操作，不阻塞平台线程
        return CompletableFuture.completedFuture(doHeavyWork(id));
    }
}
```

### 4.3 虚拟线程最佳实践

```java
// ✅ 每个任务一个虚拟线程，无需线程池
public List<String> fetchAll(List<String> urls) {
    try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
        return urls.stream()
            .map(url -> executor.submit(() -> httpClient.get(url)))
            .toList()
            .stream()
            .map(future -> {
                try {
                    return future.get();
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            })
            .toList();
    }
}

// ❌ 不要对虚拟线程做同步块（pinning）
// 虚拟线程在 synchronized 块内阻塞会 pin 底层平台线程
// 使用 ReentrantLock 代替 synchronized
private final Lock lock = new ReentrantLock();

public void safeBlocking() {
    lock.lock();
    try {
        // ...
    } finally {
        lock.unlock();
    }
}
```

## 5. 密封类（Sealed Classes）

```java
// ✅ 支付状态机：有限的状态集合
public sealed interface PaymentStatus
    permits PaymentStatus.Pending,
            PaymentStatus.Processing,
            PaymentStatus.Success,
            PaymentStatus.Failed {

    record Pending() implements PaymentStatus {}
    record Processing(String transactionId) implements PaymentStatus {}
    record Success(String transactionId, LocalDateTime completedAt) implements PaymentStatus {}
    record Failed(String reason) implements PaymentStatus {}
}

// 使用时编译器能检查所有分支
public String getStatusMessage(PaymentStatus status) {
    return switch (status) {
        case PaymentStatus.Pending()                  -> "待处理";
        case PaymentStatus.Processing(String tid)     -> "处理中: %s".formatted(tid);
        case PaymentStatus.Success(var tid, var time) -> "支付成功: %s".formatted(tid);
        case PaymentStatus.Failed(String reason)      -> "支付失败: %s".formatted(reason);
    };
    // 无需 default：编译器确保枚举了所有子类型
}
```

## 6. 文本块（Text Blocks）

```java
// ✅ SQL 语句
public static final String QUERY_USERS = """
    SELECT id, username, email, created_at
    FROM t_user
    WHERE deleted = 0
      AND created_at >= #{startDate}
      AND created_at <= #{endDate}
    ORDER BY created_at DESC
    """;

// ✅ JSON 模板
public String buildJsonTemplate(String name, int age) {
    return """
        {
            "name": "%s",
            "age": %d,
            "timestamp": "%s"
        }
        """.formatted(name, age, Instant.now());
}

// ✅ 多行日志
logger.info("""
    用户操作日志：
      用户ID: {}
      操作类型: {}
      操作结果: {}
      耗时: {}ms
    """, userId, action, result, elapsed);

// ✅ 代码生成提示词
public String buildSystemPrompt(String context) {
    return """
        你是一个专业的Java开发助手。

        编程规范：
        - 使用Java 21特性
        - 遵守Spring Boot最佳实践
        - 代码需要增加详细注释

        当前上下文：
        %s
        """.formatted(context);
}
```

### 6.1 文本块缩进规则

```java
// 文本块以 """ 结尾的位置决定公共缩进前缀
String html = """
        <html>       // ← 这行有 8 格缩进
            <body>
                <p>Hello</p>
            </body>
        </html>
        """;          // ← 结尾 """ 缩进 8 格
// 实际内容：以上所有行去掉公共的 8 格缩进
```

## 7. Stream API 最佳实践

### 7.1 优先使用不可变集合

```java
// ✅ 收集为不可变 List
List<String> names = users.stream()
    .map(User::getName)
    .toList(); // Java 16+ 返回不可变 List

// ✅ 收集为不可变集合
Set<Long> ids = orders.stream()
    .map(Order::getId)
    .collect(Collectors.toUnmodifiableSet());

// ❌ 避免直接用 .collect(Collectors.toList()) 再修改
```

### 7.2 方法引用优于 Lambda

```java
// ❌ 冗余 lambda
users.stream()
    .map(user -> user.getName())
    .filter(name -> name != null)
    .collect(Collectors.toList());

// ✅ 方法引用
users.stream()
    .map(User::getName)
    .filter(Objects::nonNull)
    .toList();
```

### 7.3 复杂操作提取方法

```java
// ✅ 复杂逻辑提取私有方法
public List<UserVO> getActiveVipUsers(List<User> users) {
    return users.stream()
        .filter(this::isActive)
        .filter(this::isVip)
        .map(this::toUserVO)
        .sorted(Comparator.comparing(UserVO::createdAt).reversed())
        .toList();
}

private boolean isActive(User user) {
    return user.getStatus() == Status.ACTIVE
        && user.getLastLoginAt().isAfter(LocalDateTime.now().minusDays(30));
}

private boolean isVip(User user) {
    return user.getVipLevel() != null && user.getVipLevel() > 0;
}
```

### 7.4 空值处理

```java
// ✅ 过滤 null 元素
List<String> valids = listOfNullable.stream()
    .filter(Objects::nonNull)
    .toList();

// ✅ Stream ofNullable（防止 map 返回 null）
List<String> names = users.stream()
    .map(User::getNickname)        // 可能返回 null
    .flatMap(Stream::ofNullable)   // 过滤掉 null
    .toList();

// ✅ 默认值处理
List<UserVO> vos = users.stream()
    .map(user -> new UserVO(
        user.getId(),
        Objects.requireNonNullElse(user.getNickname(), "未命名"),
        user.getEmail()
    ))
    .toList();
```

### 7.5 终止操作选择

```java
// 判断是否存在匹配：anyMatch > findAny (语义更清晰)
boolean hasAdmin = users.stream().anyMatch(u -> u.getRole() == Role.ADMIN);

// 精确计数
long count = orders.stream().filter(Order::isPaid).count();

// 分组
Map<Status, List<Order>> grouped = orders.stream()
    .collect(Collectors.groupingBy(Order::getStatus));

// 转 Map（注意去重）
Map<Long, User> userMap = users.stream()
    .collect(Collectors.toMap(
        User::getId,
        Function.identity(),
        (existing, replacement) -> replacement // 冲突策略
    ));
```

## 8. Optional 使用规范

```java
// ✅ 返回可能为 null 的值时，使用 Optional 包装
public Optional<UserVO> findUserByEmail(String email) {
    return Optional.ofNullable(userMapper.selectByEmail(email))
        .map(UserConvert.INSTANCE::toVO);
}

// ✅ 链式调用
public String getUserDisplayName(Long userId) {
    return Optional.ofNullable(userMapper.selectById(userId))
        .map(User::getNickname)
        .filter(n -> !n.isBlank())
        .orElse("匿名用户");
}

// ❌ 禁止：Optional 作为字段
public class User {
    private Optional<String> nickname; // 禁止！
}

// ❌ 禁止：Optional 作为方法参数
public void process(Optional<String> param) { } // 禁止！

// ❌ 禁止：Optional 作为集合元素
List<Optional<String>> list; // 禁止！

// ❌ 禁止：调用 optional.get() 而不检查
optional.get(); // 可能抛出 NoSuchElementException

// ✅ 正确：使用 orElseThrow
UserVO user = userService.findUserById(id)
    .orElseThrow(() -> new BusinessException("用户不存在"));
```

## 9. Null 处理

```java
// ✅ Java 9+ Objects.requireNonNullElse
String name = Objects.requireNonNullElse(input, "默认值");

// ✅ 链式 null 检查
public String getCityName(User user) {
    return Optional.ofNullable(user)
        .map(User::getAddress)
        .map(Address::getCity)
        .map(City::getName)
        .orElse("未知");
}

// ✅ 方法参数断言
public void updateUser(Long userId, UserUpdateDTO dto) {
    Objects.requireNonNull(userId, "userId 不能为 null");
    Objects.requireNonNull(dto, "更新参数不能为 null");
    // ...
}
```

## 10. String 增强（Java 21）

```java
// ✅ formatted 替代 String.format
String msg = "用户 %s 在 %s 执行了 %s".formatted(username, time, action);

// ✅ isBlank / strip
if (input.isBlank()) { }        // 空白判断
String trimmed = input.strip(); // Unicode 空白去重

// ✅ repeat
String separator = "-".repeat(50);

// ✅ lines
long lineCount = text.lines().count();

// ✅ indent / stripIndent
String indented = text.indent(4);
String stripped = text.stripIndent();
```

## 11. 异常处理

```java
// ✅ 不要 catch 后不做任何处理
try {
    // ...
} catch (IOException e) {
    log.error("文件读写失败: {}", e.getMessage(), e);
    throw new BusinessException("操作失败，请稍后重试", e);
}

// ✅ 使用 try-with-resources
try (InputStream in = new FileInputStream(file)) {
    // ...
}

// ✅ 不要捕获泛化的 Exception，精确捕获
// ❌ catch (Exception e) { ... }
```
