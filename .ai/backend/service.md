# Service 层设计规范

## 1. 基本结构

### 1.1 接口 + 实现模式

```java
// Service 接口：定义业务契约
public interface UserService {

    UserVO getUserById(Long id);

    PageResult<UserVO> listUsers(UserQueryDTO query);

    Long createUser(UserCreateDTO dto);

    void updateUser(Long id, UserUpdateDTO dto);

    void deleteUser(Long id);
}

// Service 实现：实现业务逻辑
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {
    private final UserMapper userMapper;
    private final RoleService roleService;
    private final CacheManager cacheManager;

    @Override
    public UserVO getUserById(Long id) {
        // 业务实现
    }
}
```

### 1.2 接口 vs 无接口场景

| 场景 | 是否需要接口 |
|------|-------------|
| 有多个实现类（如支付渠道） | ✅ 必须定义接口 |
| 需要 AOP 代理 | ✅ 需要（JDK 动态代理基于接口） |
| 需要 Mock 测试 | ✅ 需要 |
| 简单的 CRUD Service | ⚠️ 可选（但推荐保留，便于扩展） |
| 纯工具类（Helper） | ❌ 不需要 |

## 2. 事务管理

### 2.1 事务声明

```java
@Service
@RequiredArgsConstructor
public class OrderServiceImpl implements OrderService {
    private final OrderMapper orderMapper;
    private final OrderItemMapper orderItemMapper;
    private final InventoryService inventoryService;

    @Override
    @Transactional(rollbackFor = Exception.class)
    public Long createOrder(OrderCreateDTO dto) {
        // 1. 创建订单
        Order order = OrderConvert.INSTANCE.toEntity(dto);
        order.setStatus(OrderStatus.PENDING);
        orderMapper.insert(order);

        // 2. 创建订单项
        List<OrderItem> items = dto.items().stream()
            .map(item -> {
                OrderItem entity = OrderItemConvert.INSTANCE.toEntity(item);
                entity.setOrderId(order.getId());
                return entity;
            })
            .toList();
        orderItemMapper.insertBatch(items);

        // 3. 扣减库存
        inventoryService.deductStock(order.getId(), items);

        return order.getId();
    }
}
```

### 2.2 事务传播行为

```java
// REQUIRES_NEW：始终新建事务（如日志记录，不受外层事务回滚影响）
@Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
public void logOperation(OperationLog log) {
    operationLogMapper.insert(log);
}

// NESTED：嵌套事务，回滚到 savepoint
@Transactional(propagation = Propagation.NESTED, rollbackFor = Exception.class)
public void processBatch() {
    for (BatchItem item : items) {
        try {
            processOne(item); // 单个失败不影响整体
        } catch (Exception e) {
            log.error("处理失败: {}", item.getId(), e);
        }
    }
}
```

### 2.3 事务注意事项

```java
// ❌ 错误：同类方法调用会绕过 AOP 代理，@Transactional 失效
@Service
public class UserServiceImpl implements UserService {

    public void register(UserCreateDTO dto) {
        saveUser(dto); // 事务不生效！因为是 this.saveUser()
    }

    @Transactional
    public void saveUser(UserCreateDTO dto) {
        userMapper.insert(user);
    }
}

// ✅ 正确方案一：注入自身（或使用 @Lazy）
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {
    @Lazy
    private final UserService self;

    public void register(UserCreateDTO dto) {
        self.saveUser(dto); // 通过代理调用，事务生效
    }

    @Override
    @Transactional
    public void saveUser(UserCreateDTO dto) {
        userMapper.insert(user);
    }
}

// ✅ 正确方案二：拆分到不同类
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {
    private final UserTransactionalService txService;

    public void register(UserCreateDTO dto) {
        txService.saveUser(dto); // 跨类调用，事务生效
    }
}

// ❌ 错误：事务方法中捕获异常而不抛出
@Transactional(rollbackFor = Exception.class)
public void dangerousMethod() {
    try {
        userMapper.insert(user);
        orderMapper.insert(order); // 失败
    } catch (Exception e) {
        log.error("错误", e); // 异常被吞掉，事务不会回滚！
    }
}
```

### 2.4 只读事务优化

```java
// 只读查询显式标记，数据库可做优化
@Override
@Transactional(readOnly = true)
public UserVO getUserById(Long id) {
    User user = userMapper.selectById(id);
    return UserConvert.INSTANCE.toVO(user);
}

@Override
@Transactional(readOnly = true)
public PageResult<UserVO> listUsers(UserQueryDTO query) {
    Page<User> page = new Page<>(query.getPageNum(), query.getPageSize());
    IPage<User> result = userMapper.selectPage(page, buildQueryWrapper(query));
    return PageResult.from(result, UserConvert.INSTANCE::toVO);
}
```

## 3. 业务逻辑组织

### 3.1 单一职责原则

```java
// ❌ 错误：Service 承担太多职责
@Service
public class MessyService {
    // CRUD + 缓存 + 短信 + 邮件 + 文件上传全在一起
}

// ✅ 正确：按职责拆分
@Service
public class UserCRUDServiceImpl implements UserService { }      // 基础 CRUD

@Service
public class UserAuthServiceImpl implements AuthService { }       // 认证

@Service
public class SmsServiceImpl implements SmsService { }             // 短信

@Service
public class EmailServiceImpl implements EmailService { }         // 邮件

@Service
public class FileServiceImpl implements FileService { }           // 文件
```

### 3.2 编排型 Service

```java
// 编排型 Service：协调多个子 Service
@Service
@RequiredArgsConstructor
public class UserRegistrationServiceImpl implements UserRegistrationService {
    private final UserService userService;
    private final AuthService authService;
    private final SmsService smsService;
    private final FileService fileService;

    @Override
    @Transactional(rollbackFor = Exception.class)
    public UserVO register(RegisterDTO dto) {
        // 1. 参数校验（业务级校验）
        if (userService.existsByPhone(dto.getPhone())) {
            throw new BusinessException("手机号已注册");
        }

        // 2. 创建用户
        UserCreateDTO createDTO = RegisterConvert.INSTANCE.toCreateDTO(dto);
        Long userId = userService.createUser(createDTO);

        // 3. 发送验证短信（非事务性，失败不回滚用户创建）
        try {
            smsService.sendVerificationCode(dto.getPhone());
        } catch (Exception e) {
            log.warn("注册短信发送失败: phone={}", dto.getPhone(), e);
        }

        // 4. 处理头像（异步）
        if (dto.getAvatar() != null) {
            fileService.uploadAvatarAsync(userId, dto.getAvatar());
        }

        return userService.getUserById(userId);
    }
}
```

### 3.3 策略模式（多实现）

```java
// 支付服务：不同渠道不同实现

// 策略接口
public interface PaymentStrategy {
    PayType getType();
    PaymentResult pay(PaymentRequest request);
}

// 支付宝实现
@Service
public class AlipayStrategy implements PaymentStrategy {
    @Override
    public PayType getType() { return PayType.ALIPAY; }

    @Override
    public PaymentResult pay(PaymentRequest request) {
        // 支付宝支付逻辑
    }
}

// 微信支付实现
@Service
public class WechatPayStrategy implements PaymentStrategy {
    @Override
    public PayType getType() { return PayType.WECHAT; }

    @Override
    public PaymentResult pay(PaymentRequest request) {
        // 微信支付逻辑
    }
}

// 支付路由器
@Service
@RequiredArgsConstructor
public class PaymentService {
    private final Map<String, PaymentStrategy> strategyMap;

    // Spring 自动将所有 PaymentStrategy Bean 注入到一个 Map 中
    // Key 为 Bean 名称，可通过 getType() 重映射
    @Autowired
    public PaymentService(List<PaymentStrategy> strategies) {
        this.strategyMap = strategies.stream()
            .collect(Collectors.toMap(
                s -> s.getType().name().toLowerCase(),
                Function.identity()
            ));
    }

    public PaymentResult pay(PayType type, PaymentRequest request) {
        PaymentStrategy strategy = strategyMap.get(type.name().toLowerCase());
        if (strategy == null) {
            throw new BusinessException("不支持的支付方式: " + type);
        }
        return strategy.pay(request);
    }
}
```

## 4. Service 间调用规范

### 4.1 调用层级

```
Controller → Service（门面）→ 子 Service → Mapper

禁止：
- Controller 直接调用 Mapper
- 子 Service 调用 Controller
- Service 同层循环依赖
```

### 4.2 跨模块调用

```java
// ✅ 通过接口调用，禁止直接注入实现类
@Service
@RequiredArgsConstructor
public class OrderServiceImpl implements OrderService {
    private final UserService userService;        // 接口，非实现类
    private final InventoryService inventoryService; // 接口，非实现类
    private final PaymentService paymentService;     // 接口，非实现类
}
```

### 4.3 避免循环依赖的信号

```java
// 如果出现以下情况，说明设计有问题，需重构：
// AService 需要 BService，BService 又需要 AService

// ❌ 临时方案（不推荐）
@Service
@RequiredArgsConstructor
public class AServiceImpl {
    @Lazy
    private final BService bService; // @Lazy 掩盖设计问题
}

// ✅ 重构方案一：提取 SharedService
@Service
public class SharedService {
    public CommonResult sharedLogic() { ... }
}

// ✅ 重构方案二：使用事件机制
public class OrderPaidEvent extends ApplicationEvent {
    private final Long orderId;
    // ...
}

@Service
public class AServiceImpl {
    private final ApplicationEventPublisher publisher;

    public void handle() {
        publisher.publishEvent(new OrderPaidEvent(this, orderId));
    }
}

@Service
public class BServiceImpl {
    @EventListener
    public void onOrderPaid(OrderPaidEvent event) {
        // 处理订单支付后的逻辑
    }
}
```

## 5. 缓存策略

### 5.1 Spring Cache 注解

```java
@Service
@RequiredArgsConstructor
public class UserCacheService {
    private final UserMapper userMapper;

    @Cacheable(value = "user", key = "#id", unless = "#result == null")
    public UserVO getUserById(Long id) {
        User user = userMapper.selectById(id);
        return UserConvert.INSTANCE.toVO(user);
    }

    @CachePut(value = "user", key = "#result.id")
    public UserVO updateUser(Long id, UserUpdateDTO dto) {
        // 更新数据库后，同步更新缓存
        User user = userMapper.selectById(id);
        BeanUtil.copyProperties(dto, user);
        userMapper.updateById(user);
        return UserConvert.INSTANCE.toVO(user);
    }

    @CacheEvict(value = "user", key = "#id")
    public void deleteUser(Long id) {
        userMapper.deleteById(id);
    }

    @CacheEvict(value = "user", allEntries = true)
    public void refreshAllCache() {
        // 清除所有用户缓存
    }
}
```

### 5.2 多级缓存策略

```java
@Service
@RequiredArgsConstructor
public class MultiLevelCacheService {
    private final RedisTemplate<String, Object> redisTemplate;
    private final Cache<String, Object> localCache; // Caffeine

    public UserVO getUserById(Long id) {
        String cacheKey = "user:" + id;

        // L1：本地缓存
        UserVO cached = (UserVO) localCache.getIfPresent(cacheKey);
        if (cached != null) {
            return cached;
        }

        // L2：Redis
        cached = (UserVO) redisTemplate.opsForValue().get(cacheKey);
        if (cached != null) {
            localCache.put(cacheKey, cached);
            return cached;
        }

        // L3：数据库
        User user = userMapper.selectById(id);
        if (user == null) {
            // 缓存空值，防止缓存穿透
            redisTemplate.opsForValue().set(cacheKey, NullValue.INSTANCE, Duration.ofMinutes(5));
            return null;
        }

        UserVO vo = UserConvert.INSTANCE.toVO(user);
        redisTemplate.opsForValue().set(cacheKey, vo, Duration.ofHours(1));
        localCache.put(cacheKey, vo);
        return vo;
    }
}
```

### 5.3 缓存更新策略

| 策略 | 适用场景 | 实现 |
|------|---------|------|
| **Cache Aside** | 读多写少 | 读缓存→未命中→查DB→写缓存；更新时删除缓存 |
| **Write Through** | 数据一致性高 | 同时更新缓存和数据库 |
| **Write Behind** | 写多读少 | 先写缓存，异步批量写数据库 |

```java
// Cache Aside 模式（最常用）
@Override
@Transactional
public void updateUser(Long id, UserUpdateDTO dto) {
    User user = userMapper.selectById(id);
    BeanUtil.copyProperties(dto, user);
    userMapper.updateById(user);
    // 删除缓存，由下次读取时重建
    cacheManager.getCache("user").evict(id);
}
```

## 6. 异常传播

### 6.1 异常层次结构

```java
// 自定义异常基类
public class BaseException extends RuntimeException {
    private final int code;

    public BaseException(int code, String message) {
        super(message);
        this.code = code;
    }

    public BaseException(int code, String message, Throwable cause) {
        super(message, cause);
        this.code = code;
    }
}

public class BusinessException extends BaseException {
    public BusinessException(String message) {
        super(400, message);
    }
}

public class AuthException extends BaseException {
    public AuthException(String message) {
        super(401, message);
    }
}
```

### 6.2 异常抛出规范

```java
@Service
public class OrderServiceImpl implements OrderService {

    @Override
    @Transactional
    public void cancelOrder(Long orderId, Long userId) {
        Order order = orderMapper.selectById(orderId);

        // 防御性校验（每层校验，快速失败）
        Objects.requireNonNull(order, () -> "订单不存在: " + orderId);

        // 业务规则校验
        if (!order.getUserId().equals(userId)) {
            throw new BusinessException("无权取消他人订单");
        }

        if (!order.getStatus().canCancel()) {
            throw new BusinessException("当前状态不可取消: " + order.getStatus().getDesc());
        }

        // 依赖服务异常不捕获，向上抛出
        inventoryService.restoreStock(orderId); // 库存不足会抛异常，事务回滚

        order.setStatus(OrderStatus.CANCELLED);
        orderMapper.updateById(order);
    }
}
```

### 6.3 异常处理层次

```
┌─ Controller ──────────────────────────┐
│  不处理异常，交给 GlobalExceptionHandler  │
├─ Service（编排层）───────────────────────┤
│  捕获下级异常，转换为统一业务异常          │
├─ Service（逻辑层）───────────────────────┤
│  抛出 BusinessException 表达业务规则      │
├─ Mapper ──────────────────────────────┤
│  抛出 DataAccessException（框架处理）     │
└────────────────────────────────────────┘
```

```java
// 编排层捕获并转换
@Service
@RequiredArgsConstructor
public class OrderFacadeService {
    private final OrderService orderService;
    private final PaymentService paymentService;

    public PayResultVO payOrder(Long orderId, PayType type) {
        try {
            return paymentService.pay(orderId, type);
        } catch (PaymentException e) {
            log.error("支付失败: orderId={}, type={}", orderId, type, e);
            throw new BusinessException("支付失败: " + e.getMessage(), e);
        }
    }
}
```

## 7. DTO 转换

### 7.1 MapStruct 转换器

```java
@Mapper(componentModel = "spring")
public interface UserConvert {

    UserConvert INSTANCE = Mappers.getMapper(UserConvert.class);

    UserVO toVO(User user);

    List<UserVO> toVOList(List<User> users);

    User toEntity(UserCreateDTO dto);

    void updateEntity(@MappingTarget User user, UserUpdateDTO dto);
}
```

### 7.2 Service 中的转换规范

```java
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {
    private final UserMapper userMapper;

    @Override
    public UserVO getUserById(Long id) {
        User user = userMapper.selectById(id);
        if (user == null) {
            throw new BusinessException("用户不存在");
        }
        // 转换统一在 Service 层完成
        UserVO vo = UserConvert.INSTANCE.toVO(user);

        // 需要额外查询的数据在 Service 层补充
        vo.setRoleNames(roleService.getRoleNames(user.getId()));

        return vo;
    }

    @Override
    @Transactional
    public Long createUser(UserCreateDTO dto) {
        // DTO → Entity 转换在 Service 中进行
        User user = UserConvert.INSTANCE.toEntity(dto);
        user.setCreatedAt(LocalDateTime.now());
        userMapper.insert(user);
        return user.getId();
    }
}
```

### 7.3 转换位置约定

| 转换类型 | 发生位置 | 说明 |
|---------|---------|------|
| Request → DTO | Controller | `@Valid` 校验后直接使用 |
| DTO → Entity | Service | 业务逻辑执行前 |
| Entity → VO | Service | 数据返回前 |
| VO → Response | Controller | 封装进统一 Result |
