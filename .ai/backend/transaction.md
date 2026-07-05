# Transaction（事务）设计规范

> Spring 声明式事务 `@Transactional` 为主，编程式事务 `TransactionTemplate` 为辅。

---

## 1. @Transactional 基本用法

### 1.1 推荐配置

```java
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {

    private final UserMapper userMapper;
    private final UserRoleMapper userRoleMapper;

    /**
     * 标准写法：指定 rollbackFor，禁止用默认值
     */
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void createUserWithRoles(UserCreateDTO dto) {
        UserPO user = userConverter.toEntity(dto);
        userMapper.insert(user);

        if (dto.getRoleIds() != null && !dto.getRoleIds().isEmpty()) {
            List<UserRolePO> userRoles = dto.getRoleIds().stream()
                    .map(roleId -> new UserRolePO(user.getId(), roleId))
                    .toList();
            userRoleMapper.insertBatch(userRoles);
        }
    }
}
```

### 1.2 必须配置 rollbackFor

```java
// 错误：默认只在 RuntimeException 和 Error 时回滚
@Transactional  // 受检异常不会回滚！

// 正确：所有异常都回滚
@Transactional(rollbackFor = Exception.class)

// 更严格：仅指定异常回滚
@Transactional(rollbackFor = {SQLException.class, DataAccessException.class})
```

### 1.3 事务回滚规则

```java
@Service
public class OrderService {

    @Transactional(rollbackFor = Exception.class)
    public void createOrder(OrderCreateDTO dto) {
        orderMapper.insert(order);

        try {
            // 调用外部服务
            inventoryService.deductStock(dto.getProductId(), dto.getQuantity());
        } catch (RemoteCallException e) {
            log.error("扣库存失败", e);
            // 手动标记回滚
            TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
            throw new BusinessException(400, "库存不足");
        }

        paymentService.createPayment(order);
    }
}
```

### 1.4 指定不回滚的异常

```java
@Transactional(
    rollbackFor = Exception.class,
    noRollbackFor = {IllegalArgumentException.class}  // 参数错误不触发回滚（但通常不需要）
)
public void batchProcess(List<Item> items) {
    // ...
}
```

---

## 2. 事务传播行为

### 2.1 传播级别速查

| 传播级别 | 说明 | 使用场景 |
|----------|------|----------|
| `REQUIRED`（默认） | 有事务则加入，无则新建 | **最常用**，95% 场景 |
| `REQUIRES_NEW` | 总是新建事务，挂起当前事务 | 日志记录、审计、消息发送 |
| `SUPPORTS` | 有事务则加入，无则非事务执行 | 只读查询方法 |
| `NOT_SUPPORTED` | 总是非事务执行，挂起当前事务 | 不需要事务的操作 |
| `MANDATORY` | 必须有事务，否则抛异常 | 必须在事务中调用的方法 |
| `NEVER` | 必须无事务，否则抛异常 | 禁止在事务中执行 |
| `NESTED` | 嵌套事务，有 savepoint | 回滚到子事务 savepoint |

### 2.2 REQUIRES_NEW 典型场景

```java
@Service
public class OrderService {

    private final OrderMapper orderMapper;
    private final AuditLogService auditLogService;

    @Transactional(rollbackFor = Exception.class)
    public void createOrder(OrderCreateDTO dto) {
        // 主事务
        OrderPO order = orderConverter.toEntity(dto);
        orderMapper.insert(order);

        // 日志记录使用独立事务，主事务回滚不影响日志记录
        auditLogService.record("创建订单", order.getId().toString());

        // 可能抛出异常
        inventoryService.deduct(dto.getItems());
    }
}

@Service
public class AuditLogService {

    private final AuditLogMapper auditLogMapper;

    /**
     * 独立事务：即使调用方事务回滚，审计日志也会持久化
     */
    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
    public void record(String action, String detail) {
        AuditLogPO log = new AuditLogPO();
        log.setAction(action);
        log.setDetail(detail);
        log.setOperateTime(LocalDateTime.now());
        auditLogMapper.insert(log);
    }
}
```

### 2.3 NESTED 嵌套事务

```java
@Service
public class OrderService {

    private final OrderMapper orderMapper;
    private final OrderItemMapper orderItemMapper;

    @Transactional(rollbackFor = Exception.class)
    public void importOrders(List<OrderCreateDTO> dtos) {
        int success = 0, fail = 0;
        for (OrderCreateDTO dto : dtos) {
            try {
                importSingleOrder(dto);
                success++;
            } catch (Exception e) {
                log.warn("导入订单失败: {}", dto.getOrderNo(), e);
                fail++;
                // 仅回滚当前 savepoint，不影响已经成功的订单
            }
        }
        log.info("导入完成: 成功={}, 失败={}", success, fail);
    }

    /**
     * NESTED: 如果已存在事务则创建 savepoint，失败回滚到 savepoint
     * REQUIRES_NEW: 失败回滚整个独立事务
     */
    @Transactional(propagation = Propagation.NESTED, rollbackFor = Exception.class)
    public void importSingleOrder(OrderCreateDTO dto) {
        OrderPO order = orderConverter.toEntity(dto);
        orderMapper.insert(order);
        // 如果这里抛异常，只回滚当前订单
    }
}
```

### 2.4 自调用陷阱及解决方案

```java
@Service
public class UserService {

    // 问题：同一个类内部调用，@Transactional 不生效！
    public void methodA() {
        methodB(); // 直接调用，不走代理，事务不生效
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void methodB() {
        // 不会在新事务中执行！
    }
}

// 解决方案一：注入自身
@Service
@RequiredArgsConstructor
public class UserService {

    @Lazy
    private final UserService self; // 注入自身代理

    public void methodA() {
        self.methodB(); // 通过代理调用，事务生效
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
    public void methodB() {
        // 在新事务中执行
    }
}

// 解决方案二：拆分到不同 Service
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserLogService userLogService;

    @Transactional(rollbackFor = Exception.class)
    public void methodA() {
        // 主逻辑
        userLogService.methodB(); // 不同类调用，事务生效
    }
}

// 解决方案三：AopContext.currentProxy()
@Service
public class UserService {

    public void methodA() {
        ((UserService) AopContext.currentProxy()).methodB();
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void methodB() {
        // 在新事务中执行
    }
}

// 需要暴露代理
@SpringBootApplication
@EnableAspectJAutoProxy(exposeProxy = true)
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

---

## 3. 事务隔离级别

### 3.1 隔离级别对比

| 级别 | 值 | 脏读 | 不可重复读 | 幻读 | 性能 |
|------|-----|------|-----------|------|------|
| `READ_UNCOMMITTED` | 1 | 是 | 是 | 是 | 最高 |
| `READ_COMMITTED` | 2 | 否 | 是 | 是 | 高 |
| `REPEATABLE_READ` | 3 | 否 | 否 | 是 | 中（MySQL 默认） |
| `SERIALIZABLE` | 4 | 否 | 否 | 否 | 低 |

### 3.2 配置示例

```java
// 大部分场景不需要修改，用数据库默认即可
@Transactional(isolation = Isolation.READ_COMMITTED, rollbackFor = Exception.class)
public void transfer(Long from, Long to, BigDecimal amount) {
    // 扣款
    accountMapper.decrease(from, amount);

    // 模拟并发读取问题
    AccountPO fromAccount = accountMapper.selectById(from);
    if (fromAccount.getBalance().compareTo(BigDecimal.ZERO) < 0) {
        throw new BusinessException(400, "余额不足");
    }

    // 加款
    accountMapper.increase(to, amount);
}
```

### 3.3 隔离级别选择指南

| 场景 | 推荐级别 | 原因 |
|------|----------|------|
| 流水/日志记录 | `READ_UNCOMMITTED` | 不需要精确读取 |
| 一般 CRUD | `READ_COMMITTED` 或默认 | 防止脏读即可 |
| 资金交易 | `REPEATABLE_READ` 或 `SERIALIZABLE` | 防止幻读和不可重复读 |
| 报表/统计 | `REPEATABLE_READ` | 保证读取一致性 |

---

## 4. 只读事务

```java
@Service
public class UserQueryService {

    /**
     * 只读事务：
     * - 数据库可做优化（MySQL 不真正开启事务）
     * - 不允许 INSERT/UPDATE/DELETE
     * - 适合复杂多表查询需要保持一致性读的场景
     */
    @Transactional(readOnly = true)
    public UserDetailVO getUserDetail(Long userId) {
        UserPO user = userMapper.selectById(userId);

        // 如果只是简单的单表查询，不需要 @Transactional
        // 只有多表查询需要保持一致性读时才用 readOnly

        return userConverter.toDetailVO(user);
    }

    /**
     * 简单查询不需要事务注解
     */
    public UserItemVO getUserById(Long userId) {
        UserPO user = userMapper.selectById(userId);
        return userConverter.toItemVO(user);
    }
}
```

> **注意**：简单查询不需要 `@Transactional(readOnly = true)`，直接查即可。仅在需要多条查询保持一致性读时才使用。

---

## 5. 事务超时

### 5.1 全局配置

```yaml
# application.yml
spring:
  transaction:
    default-timeout: 30  # 全局默认超时30秒
```

### 5.2 方法级别配置

```java
@Transactional(timeout = 5, rollbackFor = Exception.class)  // 5秒超时
public void quickOperation() {
    // 5秒内必须完成，否则回滚
}

@Transactional(timeout = 60, rollbackFor = Exception.class) // 60秒超时
public void batchProcess() {
    // 批量处理
}
```

### 5.3 超时注意事项

- 超时时间指的是**事务开始到提交**的总时间
- 超时后 Spring 会调用 `Statement.cancel()` 取消 SQL
- **MySQL** 中 `REQUIRES_NEW` 子事务的超时独立计算
- 使用 `TransactionTemplate` 时也可设置超时：

```java
@RequiredArgsConstructor
public class BatchService {

    private final TransactionTemplate transactionTemplate;

    public void batchProcess(List<Item> items) {
        transactionTemplate.setTimeout(120);
        transactionTemplate.execute(status -> {
            for (Item item : items) {
                itemMapper.insert(item);
            }
            return null;
        });
    }
}
```

---

## 6. 编程式事务

### 6.1 TransactionTemplate

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final TransactionTemplate transactionTemplate;
    private final OrderMapper orderMapper;

    /**
     * 编程式事务：需要精细控制事务边界的场景
     */
    public void processOrders(List<OrderPO> orders) {
        for (OrderPO order : orders) {
            transactionTemplate.execute(status -> {
                try {
                    orderMapper.insert(order);
                    // 更细粒度的控制
                    if (order.getAmount().compareTo(new BigDecimal("10000")) > 0) {
                        // 大额订单，记录日志后手动回滚
                        log.warn("大额订单被拒绝: orderNo={}", order.getOrderNo());
                        status.setRollbackOnly();
                    }
                    return null;
                } catch (DataAccessException e) {
                    log.error("订单插入失败", e);
                    status.setRollbackOnly();
                    return null;
                }
            });
        }
    }

    /**
     * 带返回值的编程式事务
     */
    public Long createOrderAndGetId(OrderCreateDTO dto) {
        return transactionTemplate.execute(status -> {
            OrderPO order = orderConverter.toEntity(dto);
            orderMapper.insert(order);
            return order.getId();
        });
    }
}
```

### 6.2 TransactionTemplate 配置

```java
@Configuration
public class TransactionConfig {

    @Bean
    public TransactionTemplate transactionTemplate(PlatformTransactionManager transactionManager) {
        TransactionTemplate template = new TransactionTemplate(transactionManager);
        template.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRED);
        template.setIsolationLevel(TransactionDefinition.ISOLATION_DEFAULT);
        template.setTimeout(30);
        template.setReadOnly(false);
        return template;
    }
}
```

### 6.3 声明式 vs 编程式

| 特性 | `@Transactional` | `TransactionTemplate` |
|------|------------------|----------------------|
| 粒度 | 方法级别 | 代码块级别 |
| 简洁度 | 高，一行注解 | 较低，需要 try-catch |
| 灵活性 | 低，固定配置 | 高，可动态决定回滚 |
| 自调用 | 不生效 | 不依赖代理 |
| 推荐度 | **95% 场景** | 需要细粒度控制的场景 |

---

## 7. 事务使用注意事项

### 7.1 事务方法不要捕获异常不抛

```java
// 错误：try-catch 吞异常导致不回滚
@Transactional(rollbackFor = Exception.class)
public void createOrder(OrderCreateDTO dto) {
    try {
        orderMapper.insert(order);
        inventoryService.deduct(dto); // 这里抛异常
    } catch (Exception e) {
        log.error("创建订单失败", e);
        // 事务不会回滚！因为异常被吞了
    }
}

// 正确：捕获后重新抛出让事务回滚
@Transactional(rollbackFor = Exception.class)
public void createOrder(OrderCreateDTO dto) {
    try {
        orderMapper.insert(order);
        inventoryService.deduct(dto);
    } catch (InventoryException e) {
        log.error("扣库存失败", e);
        throw new BusinessException(400, "库存不足", e); // 重新抛出
    }
}
```

### 7.2 事务中避免远程调用

```java
// 不好：事务中发短信、调第三方接口
@Transactional(rollbackFor = Exception.class)
public void createOrder(OrderCreateDTO dto) {
    orderMapper.insert(order);              // DB 操作
    inventoryService.deductStock(dto);      // 内部 RPC（可接受）
    smsService.sendNotification(dto);       // 第三方短信（不好！）
    thirdApi.pushMessage(dto);              // 外部 API（不好！）
}

// 正确：事务内只做 DB 操作，外部调用放事务外
public void createOrder(OrderCreateDTO dto) {
    // 先占库存（可能失败）
    inventoryService.reserveStock(dto);

    // 事务只包含 DB 操作
    createOrderInTransaction(dto);

    // 事务外发送通知（失败不影响订单创建）
    asyncNotifyService.sendOrderNotification(dto);
}

@Transactional(rollbackFor = Exception.class)
private void createOrderInTransaction(OrderCreateDTO dto) {
    orderMapper.insert(order);
    inventoryService.confirmDeduct(dto);
}
```

### 7.3 事务方法访问修饰符

```java
// Spring 默认基于 JDK 或 CGLIB 代理，只有 public 方法事务才生效
@Transactional(rollbackFor = Exception.class)
public void doSomething() { }  // 正确

@Transactional(rollbackFor = Exception.class)
protected void doSomething() { }  // 不生效（JDK 代理）

@Transactional(rollbackFor = Exception.class)
private void doSomething() { }  // 不生效

// 如果使用 AspectJ 编译期织入，则非 public 也生效（极少使用）
```

### 7.4 事务下多数据源

```java
@Configuration
public class MultiDataSourceConfig {

    /**
     * 当项目有多个数据源时，必须指定事务管理器
     */
    @Transactional(transactionManager = "orderTransactionManager", rollbackFor = Exception.class)
    public void createOrder(OrderCreateDTO dto) {
        // 使用 order 数据源
    }

    @Transactional(transactionManager = "logTransactionManager", rollbackFor = Exception.class)
    public void recordLog(AuditLogPO log) {
        // 使用 log 数据源
    }
}
```

---

## 8. 分布式事务简述

> Spring Boot 项目中，分布式事务方案推荐 Seata AT 模式。

```java
// Seata AT 模式：只需添加 @GlobalTransactional 注解
@Service
public class OrderService {

    @GlobalTransactional(name = "create-order", timeoutMills = 300000, rollbackFor = Exception.class)
    public void createOrder(OrderCreateDTO dto) {
        // 本地 DB 操作
        orderMapper.insert(order);

        // 远程调用库存服务
        inventoryFeignClient.deduct(dto.getProductId(), dto.getQuantity());

        // 远程调用支付服务
        paymentFeignClient.create(order.getId(), order.getAmount());
    }
}
```

### 分布式事务选型

| 方案 | 适用场景 | 性能 | 一致性 |
|------|----------|------|--------|
| **Seata AT** | 同构微服务、强一致性 | 中 | 强 |
| **消息最终一致性** | 异步解耦场景 | 高 | 最终 |
| **TCC（Try-Confirm-Cancel）** | 对一致性要求极高的资金交易 | 低 | 强 |
| **SAGA** | 长事务、异构系统 | 中 | 最终 |

> **原则**：尽量避免分布式事务，通过业务设计（如预占、幂等、补偿）减少跨服务事务。

---

## 9. 事务检查清单

- [ ] 所有 `@Transactional` 都配置了 `rollbackFor = Exception.class`
- [ ] 公开方法上的 `@Transactional`（private 不生效）
- [ ] 同类嵌套调用时报错或使用自注入方式
- [ ] `try-catch` 异常后抛出而不是吞掉
- [ ] 事务方法中无远程调用（短信、邮件、第三方 API）
- [ ] 只读查询不需要 `@Transactional`（除非多表需要一致性读）
- [ ] 事务边界尽量小（不要包裹非 DB 操作）
- [ ] 多数据源时指定了 `transactionManager`
- [ ] 批量处理时使用合适的事务粒度（逐条还是整体）
- [ ] 长时间任务设置 `timeout`，避免锁表
