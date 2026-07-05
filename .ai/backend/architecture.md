# 后端架构规范

## 1. 分层架构

本项目采用经典的三层架构模型，严格遵循单向依赖原则：

```
┌─────────────────────────────────────┐
│  Controller 层（控制器层）            │
│  - 接收 HTTP 请求                     │
│  - 参数校验 (@Valid)                  │
│  - 调用 Service                       │
│  - 返回统一响应格式                    │
└──────────────┬──────────────────────┘
               │ 依赖
┌──────────────▼──────────────────────┐
│  Service 层（业务逻辑层）              │
│  - 业务逻辑编排                        │
│  - 事务管理 (@Transactional)          │
│  - 调用 Mapper                        │
│  - 调用外部服务                        │
│  - DTO 与 Entity 转换                 │
└──────────────┬──────────────────────┘
               │ 依赖
┌──────────────▼──────────────────────┐
│  Mapper 层（数据访问层）               │
│  - 数据库 CRUD 操作                   │
│  - 自定义 SQL 查询                    │
│  - 批量操作                           │
└─────────────────────────────────────┘
```

### 1.1 依赖原则

- 上层可以依赖下层，下层**绝不能**依赖上层
- Controller 可以注入 Service，Service 可以注入 Mapper
- 禁止 Controller 直接注入 Mapper
- 跨层调用（如 Controller 调用其他模块的 Service）需通过本层 Service 转调
- 同层之间通过依赖注入调用，避免循环依赖（使用 `@Lazy` 或重构）

### 1.2 调用链示例

```java
// ✅ 正确：Controller → Service → Mapper
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {
    private final UserService userService;

    @GetMapping("/{id}")
    public Result<UserVO> getUser(@PathVariable Long id) {
        return Result.success(userService.getUserById(id));
    }
}

@Service
@RequiredArgsConstructor
public class UserService {
    private final UserMapper userMapper;

    public UserVO getUserById(Long id) {
        User user = userMapper.selectById(id);
        if (user == null) {
            throw new BusinessException("用户不存在");
        }
        return UserConvert.INSTANCE.toVO(user);
    }
}

@Mapper
public interface UserMapper extends BaseMapper<User> {
}
```

```java
// ❌ 错误：Controller 直接注入 Mapper
@RestController
@RequiredArgsConstructor
public class UserController {
    private final UserMapper userMapper; // 禁止！
}
```

## 2. 包结构规范

### 2.1 标准包结构

```
com.example.project
├── controller          // 控制器层
│   ├── admin/          // 管理端接口（按端拆分）
│   └── app/            // 用户端接口（按端拆分）
├── service             // 业务逻辑层（接口）
│   └── impl/           // 业务逻辑层（实现）
├── mapper              // 数据访问层
├── entity              // 数据库实体，对应表结构
├── model               // 数据传输对象
│   ├── dto/            // 数据传输对象（接收前端参数）
│   ├── vo/             // 视图对象（返回给前端）
│   ├── query/          // 查询条件封装
│   └── convert/        // 对象转换器（MapStruct）
├── config              // 配置类
├── common              // 公共模块
│   ├── exception/      // 自定义异常
│   ├── handler/        // 全局异常处理
│   ├── interceptor/    // 拦截器
│   ├── result/         // 统一返回结果
│   └── constant/       // 常量
├── helper              // 工具类（无状态静态方法）
├── enums               // 枚举类
├── job                 // 定时任务
└── Application.java    // 启动类
```

### 2.2 包命名规则

| 层级 | 包名 | 说明 |
|------|------|------|
| 控制器 | `controller` | 所有 Controller 使用 `@RestController` |
| 业务接口 | `service` | 接口放在 service 包 |
| 业务实现 | `service.impl` | 实现放在 impl 子包，命名 `XxxServiceImpl` |
| 数据访问 | `mapper` | MyBatis-Plus Mapper 接口 |
| 实体 | `entity` | 与数据库表一一对应 |
| 配置 | `config` | Spring 配置类 |
| 工具 | `helper` | 纯静态工具方法 |
| 异常 | `common.exception` | 业务异常 + 全局处理 |
| 枚举 | `enums` | 业务枚举 |

### 2.3 类命名规范

```java
// Controller：名词 + Controller
UserController.java
OrderController.java

// Service：名词 + Service（接口）/ ServiceImpl（实现）
UserService.java              // 接口
UserServiceImpl.java          // 实现

// Mapper：名词 + Mapper
UserMapper.java

// Entity：与表名对应（下划线转驼峰）
user表 → User.java
order_item表 → OrderItem.java

// DTO：名词 + 操作 + DTO
UserCreateDTO.java
UserUpdateDTO.java
UserQueryDTO.java

// VO：名词 + VO
UserVO.java
UserDetailVO.java

// Convert：原对象 + Convert
UserConvert.java

// Helper：名词 + Helper
DateHelper.java
StringHelper.java

// Config：名词 + Config
RedisConfig.java
ThreadPoolConfig.java

// Exception：异常名 + Exception
BusinessException.java
AuthException.java
```

## 3. 模块组织

### 3.1 单模块项目（中小型项目）

```
project/
└── src/main/java/com/example/project/
    ├── controller/
    ├── service/
    ├── mapper/
    ├── entity/
    └── ...
```

### 3.2 多模块项目（大型项目）

```
project/
├── project-common/          // 公共模块
│   └── com.example.project.common/
│       ├── exception/
│       ├── result/
│       ├── constant/
│       └── helper/
├── project-domain/          // 领域模块（实体、枚举）
│   └── com.example.project.domain/
│       ├── entity/
│       ├── enums/
│       └── model/
├── project-mapper/          // 数据访问模块
│   └── com.example.project.mapper/
│       ├── user/
│       └── order/
├── project-service/         // 业务逻辑模块
│   └── com.example.project.service/
│       ├── user/
│       └── order/
├── project-controller/      // 控制器模块
│   └── com.example.project.controller/
│       ├── admin/
│       └── app/
└── project-boot/            // 启动模块
    └── com.example.project/
        ├── config/
        └── Application.java
```

### 3.3 多模块 pom.xml 配置

```xml
<!-- 父 POM -->
<groupId>com.example</groupId>
<artifactId>project</artifactId>
<version>1.0.0</version>
<packaging>pom</packaging>

<modules>
    <module>project-common</module>
    <module>project-domain</module>
    <module>project-mapper</module>
    <module>project-service</module>
    <module>project-controller</module>
    <module>project-boot</module>
</modules>
```

```xml
<!-- 子模块依赖示例：project-service 依赖 project-mapper -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>project-mapper</artifactId>
    <version>${project.version}</version>
</dependency>
```

### 3.4 模块依赖关系

```
project-boot ──► project-controller ──► project-service ──► project-mapper
                    │                        │                    │
                    ▼                        ▼                    ▼
               project-common          project-domain         project-domain
               project-domain          project-common         project-common
```

## 4. 依赖注入规范

### 4.1 构造器注入（推荐）

```java
// ✅ 推荐：使用 Lombok @RequiredArgsConstructor 实现构造器注入
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {
    private final UserMapper userMapper;
    private final OrderService orderService;
    private final RedisTemplate<String, Object> redisTemplate;

    // Lombok 自动生成：
    // public UserServiceImpl(UserMapper userMapper,
    //                        OrderService orderService,
    //                        RedisTemplate<String, Object> redisTemplate) {
    //     this.userMapper = userMapper;
    //     this.orderService = orderService;
    //     this.redisTemplate = redisTemplate;
    // }
}
```

```java
// ❌ 禁止：字段注入
@Service
public class UserServiceImpl implements UserService {
    @Autowired
    private UserMapper userMapper; // 禁止！
}
```

### 4.2 构造器注入的优势

- 字段可以声明为 `final`，保证不可变性
- 注入的依赖在构造时即被检查，避免 NPE
- 便于单元测试（无需启动 Spring 容器即可注入 Mock）
- 解决循环依赖问题（编译时即可发现）

### 4.3 多个实现类的注入

```java
// 场景：同一接口有多个实现类

// 方式一：@Qualifier 指定 Bean 名称
@Service("alipayService")
public class AlipayServiceImpl implements PaymentService { }

@Service("wechatPayService")
public class WechatPayServiceImpl implements PaymentService { }

@Component
@RequiredArgsConstructor
public class PaymentRouter {
    @Qualifier("alipayService")
    private final PaymentService alipayService;

    @Qualifier("wechatPayService")
    private final PaymentService wechatPayService;
}

// 方式二：注入 List 或 Map（推荐）
@Component
@RequiredArgsConstructor
public class PaymentRouter {
    // 注入所有 PaymentService 的实现为一个 List
    private final List<PaymentService> paymentServices;

    // 注入为一个 Map，key 为 Bean 名称
    private final Map<String, PaymentService> paymentServiceMap;

    public PaymentService getService(PayType type) {
        return paymentServiceMap.get(type.getServiceName());
    }
}
```

### 4.4 循环依赖处理

```java
// ❌ 错误：Service A 依赖 Service B，B 又依赖 A
@Service
@RequiredArgsConstructor
public class AServiceImpl implements AService {
    private final BService bService; // A 依赖 B
}

@Service
@RequiredArgsConstructor
public class BServiceImpl implements BService {
    private final AService aService; // B 依赖 A → 循环依赖！
}

// ✅ 方案一：提取公共逻辑到第三个 Service
@Service
@RequiredArgsConstructor
public class SharedService {
    // 将 A 和 B 都需要的逻辑抽取到这里
}

// ✅ 方案二：使用 @Lazy 延迟加载（不推荐，治标不治本）
@Service
@RequiredArgsConstructor
public class BServiceImpl implements BService {
    @Lazy
    private final AService aService;
}

// ✅ 方案三：使用事件机制解耦
@Service
@RequiredArgsConstructor
public class AServiceImpl implements AService {
    private final ApplicationEventPublisher eventPublisher;

    public void doSomething() {
        eventPublisher.publishEvent(new SomeEvent(this, data));
    }
}
```

## 5. 配置管理

### 5.1 配置文件层次

```
src/main/resources/
├── application.yml                 // 主配置，所有环境共享
├── application-dev.yml             // 开发环境
├── application-test.yml            // 测试环境
├── application-staging.yml         // 预发布环境
└── application-prod.yml            // 生产环境
```

### 5.2 application.yml 主配置

```yaml
spring:
  application:
    name: ai-agent-service
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}
  threads:
    virtual:
      enabled: true

server:
  port: 8080
  shutdown: graceful

mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.slf4j.Slf4jImpl
  global-config:
    db-config:
      logic-delete-field: deleted
      logic-delete-value: 1
      logic-not-delete-value: 0

logging:
  level:
    root: INFO
    com.example: DEBUG
```

### 5.3 环境特定配置

```yaml
# application-prod.yml
spring:
  datasource:
    url: jdbc:mysql://${DB_HOST:localhost}:${DB_PORT:3306}/ai_agent
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 50
      minimum-idle: 10

  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
      password: ${REDIS_PASSWORD:}
      lettuce:
        pool:
          max-active: 20
          max-idle: 10
```

### 5.4 自定义配置绑定

```java
// 方式一：@ConfigurationProperties（推荐）
@Data
@ConfigurationProperties(prefix = "app.ai")
@Component
public class AiProperties {
    private String provider = "openai";
    private String apiKey;
    private Integer timeout = 30;
    private Retry retry = new Retry();

    @Data
    public static class Retry {
        private Integer maxAttempts = 3;
        private Long backoff = 1000L;
    }
}

// 使用时注入
@Service
@RequiredArgsConstructor
public class AiService {
    private final AiProperties aiProperties;

    public String getProvider() {
        return aiProperties.getProvider();
    }
}
```

```yaml
# 对应的配置
app:
  ai:
    provider: openai
    api-key: ${AI_API_KEY}
    timeout: 60
    retry:
      max-attempts: 5
      backoff: 2000
```

```java
// 方式二：@Value 注入（适合单个属性）
@Service
public class OssService {
    @Value("${oss.endpoint}")
    private String endpoint;

    @Value("${oss.bucket:default-bucket}") // 带默认值
    private String bucket;
}
```

### 5.5 多模块配置管理

```java
// 每个模块定义自己的自动配置类
// project-oss 模块
@Configuration
@EnableConfigurationProperties(OssProperties.class)
@ConditionalOnProperty(prefix = "oss", name = "enabled", havingValue = "true")
public class OssAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public OssClient ossClient(OssProperties properties) {
        return new OssClient(properties);
    }
}
```

## 6. 设计原则速查

| 原则 | 说明 |
|------|------|
| **单向依赖** | Controller → Service → Mapper，禁止反向依赖 |
| **接口隔离** | Service 定义接口，Impl 实现 |
| **无状态** | Service 不持有请求级别状态，Helper 不持有任何状态 |
| **无循环依赖** | 发现循环依赖立即重构，不依赖 @Lazy 逃避 |
| **参数对象** | 超过 3 个方法参数时，封装为 DTO 对象 |
| **防御性编程** | 所有 public 方法对入参做必要校验 |
| **异常统一** | 使用项目统一的 BusinessException，不在 Controller 之外抛 RuntimeException |

## 7. 项目结构检查清单

- [ ] Controller 包下只有 `@RestController` 类
- [ ] Service 在 `service` 包声明接口，在 `service.impl` 包提供实现
- [ ] Mapper 接口使用 `@Mapper` 注解，继承 `BaseMapper<T>`
- [ ] Entity 类使用 Lombok `@Data`，`@TableName` 指定表名
- [ ] 所有依赖注入使用构造器方式（`@RequiredArgsConstructor`）
- [ ] 配置类统一放在 `config` 包
- [ ] 公共工具方法放在 `helper` 包，纯静态方法
- [ ] 自定义异常放在 `common.exception` 包
- [ ] 枚举类统一放在 `enums` 包
- [ ] 跨模块调用通过 Service 层，不直接调用 Mapper
