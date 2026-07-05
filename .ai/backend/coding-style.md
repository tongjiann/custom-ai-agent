# Coding Style（代码风格）设计规范

> Java 21 + Spring Boot 3 项目编码规范。目标：可读性 > 性能 > 简洁性。

---

## 1. 代码格式化

### 1.1 IntelliJ IDEA 格式化配置

#### 缩进
```
缩进风格: 空格（4个空格为一个缩进层级）
Tab 大小: 4
连续缩进: 4（方法参数换行时额外缩进）
```

#### 换行
```
最大行宽: 140 字符
方法参数: 超过宽度时自动换行，每行一个参数
链式调用: 超过宽度时每个 "." 前换行
数组/集合初始化: 超过宽度时每个元素一行
```

#### 空行
```
import 语句后: 1 个空行
类成员之间: 1 个空行
方法之间: 1 个空行
类内部逻辑块之间: 0-1 个空行（适度分隔）
文件末尾: 1 个空行
```

#### 空格
```
关键字后: 空格 (if, for, while, try, catch)
二元运算符两侧: 空格 (a + b, x = y)
逗号后: 空格 (List.of(1, 2, 3))
泛型尖括号: 不空格 (List<String>)
注解与声明: 不空格 (@Override\npublic)
方法调用: 不空格 (method(arg))
```

### 1.2 .editorconfig

```ini
# /Users/xiwang/IdeaProjects/agent/ai-agent-template/.editorconfig

root = true

[*]
charset = utf-8
end_of_line = lf
indent_style = space
indent_size = 4
insert_final_newline = true
trim_trailing_whitespace = true
max_line_length = 140

[*.md]
trim_trailing_whitespace = false

[*.yml]
indent_size = 2

[*.yaml]
indent_size = 2

[*.xml]
indent_size = 4

[*.sql]
indent_size = 2

[*.gradle]
indent_size = 4
```

### 1.3 IDE 格式化模板（Java）

在 IntelliJ IDEA 中导入此代码风格配置：

```
Settings → Editor → Code Style → Java

Wrapping and Braces:
   - Class count to use import with '*': 99
   - Names count to use static import with '*': 99
   - Braces placement: End of line (K&R style)

Blank Lines:
   - Before class body: 1
   - Before fields: 1
   - Before methods: 1
   - Before method body: 0

Tabs and Indents:
   - Use tab character: unchecked
   - Tab size: 4
   - Indent: 4
   - Continuation indent: 8

Spaces:
   - Before parentheses: method call/declaration: unchecked
   - Around operators: all checked
   - After comma: checked
```

---

## 2. 命名规范

### 2.1 命名总则

| 元素 | 规范 | 示例 |
|------|------|------|
| 包名 | 全小写，用 `.` 分隔 | `com.example.project.service.impl` |
| 类名 | 大驼峰，名词 | `UserService`, `OrderController` |
| 接口名 | 大驼峰，名词/形容词，不加 `I` 前缀 | `UserService`, `Auditable` |
| 方法名 | 小驼峰，动词开头 | `getUserById()`, `createOrder()` |
| 变量名 | 小驼峰，名词 | `userName`, `orderList` |
| 常量 | 全大写下划线 | `MAX_PAGE_SIZE`, `DEFAULT_STATUS` |
| 枚举 | 大驼峰，枚举值全大写 | `OrderStatus.PAID`, `Gender.MALE` |
| 泛型 | 单大写字母，推荐有意义的缩写 | `T`, `E`, `R`, `K, V`, `ID` |
| 异常类 | 以 `Exception` 结尾 | `EntityNotFoundException` |

### 2.2 方法命名模式

```java
// 查询
getUserById(Long id)          // 按ID单条查询
listUsers(UserPageQuery q)    // 列表查询
findByUsername(String name)   // 非主键字段查询
searchUsers(String keyword)   // 搜索（模糊/全文）

// 判断
existsByPhone(String phone)   // 是否存在
hasPermission(Long userId)    // 是否有权限
isAdmin(UserPO user)          // 是否为管理员

// 创建/更新/删除
createUser(UserCreateDTO dto) // 创建
updateUser(UserUpdateDTO dto) // 更新
deleteUser(Long id)           // 删除
batchDelete(List<Long> ids)   // 批量删除

// 状态变更
enableUser(Long id)           // 启用
disableUser(Long id)          // 禁用
approveOrder(Long orderId)    // 审批通过
rejectOrder(Long orderId)     // 审批拒绝
cancelOrder(Long orderId)     // 取消

// 转换/构建
toEntity(UserDTO dto)         // DTO → Entity
toVO(UserPO po)               // Entity → VO
buildResponse(UserPO po)      // 构建响应对象
```

### 2.3 包结构命名

```
com.example.project/
├── application/              # Application 启动类
├── config/                   # 配置类
├── controller/               # 控制器
│   └── user/
│       └── UserController.java
├── service/                  # 服务接口
│   ├── UserService.java
│   └── impl/
│       └── UserServiceImpl.java
├── mapper/                   # MyBatis Mapper 接口
│   └── UserMapper.java
├── repository/               # JPA Repository（如使用）
│   └── UserRepository.java
├── entity/                   # 持久层实体 (PO)
│   └── UserPO.java
├── dto/                      # 数据传输对象
│   ├── common/
│   │   ├── R.java            # 统一响应
│   │   ├── PageQuery.java    # 分页查询基类
│   │   └── PageResult.java   # 分页结果
│   └── user/
│       ├── UserCreateDTO.java
│       ├── UserUpdateDTO.java
│       └── UserPageQuery.java
├── vo/                       # 视图对象
│   └── user/
│       ├── UserItemVO.java
│       └── UserDetailVO.java
├── converter/                # MapStruct 转换器
│   └── UserConverter.java
├── enums/                    # 枚举
│   ├── ErrorCode.java
│   └── UserStatus.java
├── exception/                # 异常
│   ├── BusinessException.java
│   ├── EntityNotFoundException.java
│   └── SystemException.java
├── handler/                  # 全局异常处理
│   └── GlobalExceptionHandler.java
├── interceptor/              # 拦截器
│   └── AuthInterceptor.java
├── aop/                      # 切面
│   └── LogAspect.java
├── util/                     # 工具类
│   ├── MaskUtils.java
│   └── Assert.java
└── validation/               # 校验
    ├── ValidationGroups.java
    ├── annotation/
    │   └── Phone.java
    └── validator/
        └── PhoneValidator.java
```

### 2.4 项目文件命名

| 文件 | 命名 |
|------|------|
| MyBatis XML | `UserMapper.xml`（与 Mapper 接口同名） |
| SQL 迁移 | `V1.0.0__init_schema.sql`（Flyway） |
| 配置文件 | `application.yml`, `application-prod.yml` |
| 日志配置 | `log4j2.xml` |
| Dockerfile | `Dockerfile` |

---

## 3. 类组织顺序

### 3.1 标准类结构

```java
package com.example.project.service.impl;

// 1. JDK 导入
import java.time.LocalDateTime;
import java.util.List;

// 2. 第三方库导入
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

// 3. 项目内部导入
import com.example.project.mapper.UserMapper;

/**
 * 类的文档注释（如果类比较复杂）
 */
@Slf4j
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {

    // ==================== 静态常量 ====================
    private static final int MAX_RETRY = 3;
    private static final String DEFAULT_PASSWORD = "123456";

    // ==================== Bean 依赖 ====================
    private final UserMapper userMapper;
    private final UserConverter userConverter;
    private final PasswordEncoder passwordEncoder;

    // ==================== 实例字段 ====================
    // (通常没有，依赖都通过构造器注入)

    // ==================== 查询方法 ====================
    @Override
    public UserDetailVO getUserById(Long id) {
        // ...
    }

    @Override
    public PageResult<UserItemVO> listUsers(UserPageQuery query) {
        // ...
    }

    // ==================== 写操作方法 ====================
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void createUser(UserCreateDTO dto) {
        // ...
    }

    @Override
    @Transactional(rollbackFor = Exception.class)
    public void updateUser(UserUpdateDTO dto) {
        // ...
    }

    @Override
    @Transactional(rollbackFor = Exception.class)
    public void deleteUser(Long id) {
        // ...
    }

    // ==================== 私有辅助方法 ====================
    private void validatePassword(String password) {
        // ...
    }

    private UserPO getUserOrThrow(Long id) {
        // ...
    }
}
```

### 3.2 内部成员顺序（Oracle Java 规范）

1. 静态常量（`static final`）
2. 静态变量（`static`）
3. 实例常量（`final`）
4. 实例变量
5. 构造器
6. 静态方法
7. 公共方法
8. 受保护方法
9. 包级私有方法
10. 私有方法

> Spring Bean 中通常不需要构造器和实例字段，Bean 依赖直接 `final` 字段用 `@RequiredArgsConstructor`。

---

## 4. 方法设计规范

### 4.1 方法长度

- **推荐** ≤ 30 行（不含空行和单行注释）
- **硬限制** ≤ 80 行（超过必须拆分）
- 如果一个方法做了多件事，拆分为多个私有方法

```java
// 反例：一个方法做了太多事
public void createOrder(OrderCreateDTO dto) {
    // 校验参数 - 20 行
    // 查询用户 - 10 行
    // 校验库存 - 15 行
    // 创建订单 - 15 行
    // 创建订单明细 - 15 行
    // 扣库存 - 10 行
    // 发通知 - 15 行
    // ... 超过 80 行
}

// 正例：拆分职责
public void createOrder(OrderCreateDTO dto) {
    UserPO user = getUserOrThrow(dto.getUserId());
    validateStock(dto.getItems());
    OrderPO order = buildAndSaveOrder(dto, user);
    deductStock(dto.getItems());
    sendNotificationAsync(order);
}

private UserPO getUserOrThrow(Long userId) { /* ... */ }
private void validateStock(List<OrderItemDTO> items) { /* ... */ }
private OrderPO buildAndSaveOrder(OrderCreateDTO dto, UserPO user) { /* ... */ }
private void deductStock(List<OrderItemDTO> items) { /* ... */ }
private void sendNotificationAsync(OrderPO order) { /* ... */ }
```

### 4.2 方法参数

- 参数个数 ≤ 4 个
- 超过 4 个参数的，封装为 DTO
- 布尔参数避免传 `true`/`false`，使用枚举或拆成两个方法

```java
// 反例
public List<UserPO> findUsers(String name, String phone, Integer status,
                               LocalDateTime start, LocalDateTime end,
                               String orderBy, Boolean asc) { }

// 正例
public List<UserPO> findUsers(UserPageQuery query) { }

// 反例：布尔标志
public void disableUser(Long id, boolean sendNotification) { }
// 正例
public void disableUser(Long id) { }
public void disableUserAndNotify(Long id) { }
```

### 4.3 方法返回

- 集合类型永远不返回 `null`，返回空集合（`Collections.emptyList()`）
- Service 层不要返回 `null`，用 `Optional` 或在找不到时抛异常
- 返回值类型明确，避免 `Object`

```java
// 反例
public List<UserPO> findUsers(UserQuery query) {
    if (noResult) { return null; }
    return list;
}

// 正例
public List<UserPO> findUsers(UserQuery query) {
    if (noResult) { return Collections.emptyList(); }
    return list;
}

// 反例
public UserPO getUser(Long id) {
    return userMapper.selectById(id); // 可能返回 null
}

// 正例（选项一：抛异常）
public UserPO getUserOrThrow(Long id) {
    UserPO user = userMapper.selectById(id);
    if (user == null) { throw new EntityNotFoundException("用户", id); }
    return user;
}

// 正例（选项二：Optional）
public Optional<UserPO> getUser(Long id) {
    return Optional.ofNullable(userMapper.selectById(id));
}
```

---

## 5. Lombok 使用规范

### 5.1 推荐使用

| 注解 | 场景 |
|------|------|
| `@Data` | DTO、VO（简单数据容器） |
| `@Getter` | 仅需要 getter 的类 |
| `@Setter` | 仅需要 setter 的类 |
| `@Slf4j` | 所有需要日志的类 |
| `@RequiredArgsConstructor` | Spring Bean（final 字段构造器注入） |
| `@Builder` | 构造复杂对象（VO 构建、测试数据构建） |
| `@NoArgsConstructor` | MyBatis/JPA 实体（框架需要无参构造） |
| `@AllArgsConstructor` | 配合 `@Builder` 使用 |
| `@EqualsAndHashCode(callSuper = true)` | 继承父类的子类 |
| `@ToString.Exclude` | 排除懒加载字段、敏感字段 |

### 5.2 不推荐使用

| 注解 | 原因 |
|------|------|
| `@Data` on JPA Entity with `@OneToMany` | `toString` 触发懒加载 N+1 |
| `@EqualsAndHashCode` on Entity 默认所有字段 | 主键生成策略导致 equals 不稳定 |
| `@Builder` with default values | Builder 模式覆盖默认值 |
| `@SneakyThrows` | 隐藏受检异常，不利于理解代码 |
| `@Cleanup` | Java 21 有 try-with-resources，不再需要 |

### 5.3 实体 Lombok 模板

```java
@Data
@Entity
@Table(name = "sys_user")
@EqualsAndHashCode(callSuper = true, onlyExplicitlyIncluded = true)
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class UserPO extends BaseEntity {

    @Id
    @EqualsAndHashCode.Include
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;

    @ToString.Exclude  // 密码不输出到日志
    private String password;

    @ManyToOne(fetch = FetchType.LAZY)
    @ToString.Exclude  // 懒加载字段
    private DeptPO dept;
}
```

### 5.4 DTO Lombok 模板

```java
@Data  // 包含 @Getter @Setter @ToString @EqualsAndHashCode @RequiredArgsConstructor
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class UserCreateDTO {
    @NotBlank
    private String username;

    @NotBlank
    private String password;
}
```

---

## 6. 注释规范

### 6.1 注释原则

- **代码即文档**：命名清晰的方法不需要注释
- **注释解释 Why 而非 What**：What 看代码就知道，Why 表示设计意图
- **TODO/FIXME 必须注明负责人和日期**
- **禁止注释掉的代码**：用 Git 管理历史版本

### 6.2 类注释

```java
/**
 * 用户服务实现
 *
 * <p>负责用户 CRUD、用户状态管理、密码策略。</p>
 *
 * @author zhangsan
 * @since 1.0.0
 */
@Service
public class UserServiceImpl implements UserService { }
```

### 6.3 方法注释

```java
/**
 * 根据手机号查询用户
 *
 * @param phone 手机号（已脱敏或加密）
 * @return 用户实体，不存在返回 {@code Optional.empty()}
 * @throws IllegalArgumentException 手机号为空时抛出
 */
public Optional<UserPO> findByPhone(String phone) {
    if (phone == null || phone.isBlank()) {
        throw new IllegalArgumentException("手机号不能为空");
    }
    // ...
}
```

### 6.4 行内注释

```java
// 设计决策类和业务逻辑类需要注释 Why

// 重要：订单已支付后不允许修改金额，防止数据篡改
if (order.getStatus() == OrderStatus.PAID && updatedAmount != null) {
    throw new BusinessStatusException("已支付订单不允许修改金额");
}

// 仅限管理员重置密码，避免绕过权限控制
if (!currentUser.isAdmin()) {
    throw new PermissionDeniedException();
}
```

### 6.5 禁止的注释

```java
// 反例：无意义的注释
UserPO user = new UserPO(); // 创建用户对象
user.setName(name);         // 设置名称
user.setAge(age);           // 设置年龄

// 反例：注释掉的代码
// if (user != null) {
//     user.setStatus(1);
// }

// 反例：注释和代码不一致
// 查询所有用户
public UserPO getUserById(Long id) { ... }
```

---

## 7. Import 组织规则

### 7.1 排序

```
1. 所有 static import（按字母）
2. java.* 包
3. javax.* / jakarta.* 包
4. org.* 包（Spring、Hibernate 等）
5. com.* 第三方库
6. com.example.project 项目内部
```

### 7.2 禁止通配符导入

```java
// 反例
import java.util.*;
import org.springframework.web.bind.annotation.*;

// 正例
import java.util.List;
import java.util.Map;
import java.util.Set;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
```

### 7.3 IDE 配置

```
Settings → Editor → Code Style → Java → Imports
   Class count to use import with '*': 999
   Names count to use static import with '*': 999
```

---

## 8. 异常处理补充规范

### 8.1 try-catch 格式

```java
// 简单捕获
try {
    doSomething();
} catch (SpecificException e) {
    log.error("执行操作失败, param={}", param, e);
    throw new BusinessException(400, "操作失败", e);
}

// 带 finally
FileInputStream fis = null;
try {
    fis = new FileInputStream("data.txt");
    // ...
} catch (IOException e) {
    log.error("文件读取失败", e);
    throw new BusinessException(500, "文件读取失败", e);
} finally {
    if (fis != null) {
        try {
            fis.close();
        } catch (IOException e) {
            log.warn("关闭文件流失败", e);
        }
    }
}

// try-with-resources（推荐）
try (FileInputStream fis = new FileInputStream("data.txt")) {
    // ...
} catch (IOException e) {
    log.error("文件读取失败", e);
    throw new BusinessException(500, "文件读取失败", e);
}
```

### 8.2 异常链

```java
// 包装异常时保留原始异常信息
try {
    remoteService.call();
} catch (RemoteException e) {
    throw new RemoteCallException("远程调用失败", e);  // 传入 cause
}
```

---

## 9. 其他补充规范

### 9.1 字符串拼接

```java
// 大量拼接时使用 StringBuilder
StringBuilder sb = new StringBuilder();
for (String part : parts) {
    sb.append(part);
}
return sb.toString();

// 少量拼接用 + 运算符（编译器会优化）
return "Hello, " + name;

// 格式化使用 String.format
return String.format("用户[%d]不存在", userId);

// SLF4J 日志不要拼接
log.info("user={}, id={}", user, userId);  // 正确
log.info("user=" + user + ", id=" + userId);  // 错误
```

### 9.2 集合初始化

```java
// Java 9+: List.of / Set.of / Map.of
List<String> WHITE_LIST = List.of("admin", "manager");
Set<Integer> ALLOWED_STATUS = Set.of(0, 1);
Map<String, String> MAPPING = Map.of("key1", "value1", "key2", "value2");

// 可变集合
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
```

### 9.3 null 处理

```java
// 推荐：Objects.requireNonNull
String name = Objects.requireNonNull(input, "名称不能为空");

// 推荐：Optional 避免 null
Optional<UserPO> user = Optional.ofNullable(userMapper.selectById(id));
user.ifPresentOrElse(
    u -> processUser(u),
    () -> log.warn("用户不存在: {}", id)
);

// 推荐：StringUtils (Apache Commons / Spring)
if (StringUtils.hasText(name)) { }

// 推荐：ObjectUtils
if (Objects.equals(a, b)) { }
```

### 9.4 switch 表达式（Java 21）

```java
// 推荐使用 switch 表达式（Java 14+）
String genderName = switch (gender) {
    case 1 -> "男";
    case 2 -> "女";
    default -> "未知";
};

// Pattern Matching for switch（Java 21）
String result = switch (obj) {
    case Integer i -> "整数: " + i;
    case String s  -> "字符串: " + s;
    case null      -> "空值";
    default        -> "未知类型";
};
```

### 9.5 Record（Java 21）

```java
// DTO 可以用 record 简化（不可变数据）
public record UserSummaryVO(
    Long id,
    String username,
    String email,
    Integer status
) {}

// 使用时需注意：record 不支持 @Data、无 setter、FieldError 绑定不友好
// 推荐：对外暴露的 VO 用 record，需要表单绑定的 DTO 用 @Data
```

### 9.6 Text Blocks（Java 15+）

```java
// 多行 SQL / JSON 推荐使用文本块
String sql = """
    SELECT u.id, u.username, u.phone,
           d.name AS dept_name
    FROM sys_user u
    LEFT JOIN sys_dept d ON u.dept_id = d.id
    WHERE u.is_deleted = 0
    ORDER BY u.create_time DESC
    """;

String json = """
    {
        "id": %d,
        "name": "%s",
        "status": %d
    }
    """.formatted(id, name, status);
```

### 9.7 Record Pattern（Java 21）

```java
// Pattern matching + record 解构
record Point(int x, int y) {}

void printSum(Object obj) {
    if (obj instanceof Point(int x, int y)) {
        System.out.println(x + y);
    }
}
```

---

## 10. 代码审查检查清单

### 10.1 提交前自查

- [ ] 删除了所有 `System.out.println`
- [ ] 删除了所有注释掉的代码
- [ ] 删除了无用的 import
- [ ] 格式化了代码（IDE 自动格式化）
- [ ] run 过编译（`./gradlew build` 或 `mvn compile`）
- [ ] 测试通过（`./gradlew test` 或 `mvn test`）
- [ ] 无 IDE 警告（黄色提示）
- [ ] 方法长度未超过 80 行
- [ ] 没有敏感信息硬编码（密码、密钥）

### 10.2 代码审查关注点

- [ ] 命名是否表意清晰
- [ ] 方法是否单一职责
- [ ] 是否有重复代码（DRY）
- [ ] 异常处理是否合理
- [ ] 日志级别是否正确
- [ ] 事务边界是否合理
- [ ] 是否有性能隐患（N+1、全表扫描）
- [ ] 注释是否解释了 Why
