# 性能最佳实践

## 一、概述

### 1.1 性能目标

| 指标 | 目标值 | 容忍上限 |
|------|--------|----------|
| API 响应时间（P95） | <200ms | <500ms |
| API 响应时间（P99） | <500ms | <1000ms |
| 首页加载时间（FCP） | <1.5s | <2.5s |
| 页面完全可交互（TTI） | <3.0s | <5.0s |
| 数据库查询时间（单条简单查询） | <10ms | <50ms |
| 批量操作（1000条） | <5s | <10s |

### 1.2 性能优先级

```
正确性 > 可读性 > 性能
```

先保证逻辑正确、代码可维护，再进行有数据支撑的性能优化。不进行"过早优化"。

---

## 二、后端性能优化

### 2.1 数据库连接池（HikariCP）

```yaml
# application.yml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20          # 最大连接数（CPU核数 * 2 + 磁盘数）
      minimum-idle: 10               # 最小空闲连接数
      connection-timeout: 3000       # 连接超时 3s
      idle-timeout: 600000           # 空闲超时 10min
      max-lifetime: 1800000          # 最大生命周期 30min
      leak-detection-threshold: 60000 # 连接泄漏检测 60s
      pool-name: AppHikariPool
```

**连接池大小公式：**

```
连接数 ≈ (CPU 核心数 * 2) + 有效磁盘数
```

对于 4 核 8G 服务连接单个 MySQL：
```
最大连接数 = 4 * 2 + 1 = 9，向上取整为 10
```

### 2.2 缓存策略

#### Redis 缓存

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public RedisCacheManagerBuilderCustomizer redisCacheManagerBuilderCustomizer() {
        return builder -> builder
                // 默认缓存配置
                .withCacheConfiguration("default",
                        RedisCacheConfiguration.defaultCacheConfig()
                                .entryTtl(Duration.ofMinutes(10))
                                .serializeKeysWith(RedisSerializationContext.SerializationPair
                                        .fromSerializer(new StringRedisSerializer()))
                                .serializeValuesWith(RedisSerializationContext.SerializationPair
                                        .fromSerializer(new GenericJackson2JsonRedisSerializer()))
                                .disableCachingNullValues())
                // 用户信息缓存：30分钟
                .withCacheConfiguration("user",
                        RedisCacheConfiguration.defaultCacheConfig()
                                .entryTtl(Duration.ofMinutes(30)))
                // 字典数据缓存：2小时
                .withCacheConfiguration("dict",
                        RedisCacheConfiguration.defaultCacheConfig()
                                .entryTtl(Duration.ofHours(2)))
                // 验证码缓存：5分钟
                .withCacheConfiguration("captcha",
                        RedisCacheConfiguration.defaultCacheConfig()
                                .entryTtl(Duration.ofMinutes(5)));
    }
}

@Service
public class UserService {

    @Cacheable(value = "user", key = "#userId", unless = "#result == null")
    public UserDto getUserById(Long userId) {
        return userRepository.findById(userId)
                .map(this::toDto)
                .orElse(null);
    }

    @CacheEvict(value = "user", key = "#userDto.id")
    public UserDto updateUser(UserDto userDto) {
        User user = userRepository.save(toEntity(userDto));
        return toDto(user);
    }

    @CacheEvict(value = "user", allEntries = true)
    public void evictAllUserCache() {
        log.info("已清除所有用户缓存");
    }
}
```

#### Caffeine 本地缓存

```java
@Configuration
public class LocalCacheConfig {

    @Bean
    public Cache<String, DictData> dictCache() {
        return Caffeine.newBuilder()
                .maximumSize(1000)              // 最大条目数
                .expireAfterWrite(30, TimeUnit.MINUTES)  // 写入后过期
                .expireAfterAccess(10, TimeUnit.MINUTES) // 访问后过期
                .recordStats()                   // 开启统计
                .build();
    }
}

@Service
public class DictService {

    private final Cache<String, List<DictItem>> dictCache;

    public DictService() {
        this.dictCache = Caffeine.newBuilder()
                .maximumSize(500)
                .expireAfterWrite(1, TimeUnit.HOURS)
                .build();
    }

    public List<DictItem> getDictByType(String dictType) {
        return dictCache.get(dictType, key -> {
            log.info("缓存未命中，从数据库加载字典：{}", key);
            return dictRepository.findByType(key);
        });
    }

    public void refreshDict(String dictType) {
        dictCache.invalidate(dictType);
    }
}
```

### 2.3 批量处理

```java
@Service
public class OrderBatchService {

    private static final int BATCH_SIZE = 500;

    // ✅ 正确：批量插入
    @Transactional
    public void batchCreateOrders(List<Order> orders) {
        for (int i = 0; i < orders.size(); i += BATCH_SIZE) {
            int end = Math.min(i + BATCH_SIZE, orders.size());
            List<Order> batch = orders.subList(i, end);
            orderRepository.saveAll(batch);
            entityManager.flush();
            entityManager.clear();  // 防止持久化上下文膨胀
        }
    }

    // ❌ 错误：逐条插入
    public void badBatchCreate(List<Order> orders) {
        for (Order order : orders) {
            orderRepository.save(order);  // 每条都触发一次 SQL
        }
    }

    // ✅ 正确：批量 IN 查询
    public List<Order> getOrdersByIds(List<Long> ids) {
        if (ids.isEmpty()) return List.of();
        return orderRepository.findAllById(ids);  // 一次 IN 查询
    }

    // ❌ 错误：循环逐个查询（N+1）
    public List<Order> badGetOrders(List<Long> ids) {
        return ids.stream()
                .map(id -> orderRepository.findById(id).orElse(null))
                .filter(Objects::nonNull)
                .toList();
    }
}
```

### 2.4 虚拟线程 + 异步处理

```java
// application.yml
spring:
  threads:
    virtual:
      enabled: true   # Spring Boot 3.2+ 启用虚拟线程

@Configuration
public class AsyncConfig {

    @Bean(name = "taskExecutor")
    public AsyncTaskExecutor asyncTaskExecutor() {
        return new TaskExecutorAdapter(Executors.newVirtualThreadPerTaskExecutor());
    }
}

@Service
public class NotificationService {

    @Async("taskExecutor")
    public CompletableFuture<Void> sendOrderConfirmationAsync(Order order) {
        // 发送邮件（不阻塞主线程）
        emailSender.send(new OrderConfirmationEmail(order));
        // 发送短信
        smsSender.send(new OrderConfirmationSms(order));
        return CompletableFuture.completedFuture(null);
    }

    // 多个异步任务并行执行
    public OrderSummary buildOrderSummary(Long orderId) {
        CompletableFuture<Order> orderFuture =
                CompletableFuture.supplyAsync(() -> orderRepository.findById(orderId).orElseThrow());
        CompletableFuture<List<OrderItem>> itemsFuture =
                CompletableFuture.supplyAsync(() -> itemRepository.findByOrderId(orderId));
        CompletableFuture<Payment> paymentFuture =
                CompletableFuture.supplyAsync(() -> paymentRepository.findByOrderId(orderId));

        // 等待所有任务完成
        CompletableFuture.allOf(orderFuture, itemsFuture, paymentFuture).join();

        return OrderSummary.of(
                orderFuture.resultNow(),
                itemsFuture.resultNow(),
                paymentFuture.resultNow()
        );
    }
}
```

### 2.5 数据库查询优化

#### 索引策略

```sql
-- ✅ 单字段索引
CREATE INDEX idx_order_user_id ON orders(user_id);

-- ✅ 组合索引（最左前缀原则）
CREATE INDEX idx_order_user_status ON orders(user_id, status, created_at);

-- ✅ 覆盖索引（避免回表）
CREATE INDEX idx_order_cover ON orders(user_id, status, total_amount, created_at);

-- ❌ 避免：低基数（选择性差）字段单独索引
-- 以下索引几乎无用：
-- CREATE INDEX idx_is_deleted ON users(is_deleted);

-- ❌ 避免：索引字段使用函数
-- SELECT * FROM orders WHERE DATE(created_at) = '2026-07-05'; -- 不走索引
-- ✅ 改写为：
-- SELECT * FROM orders WHERE created_at >= '2026-07-05' AND created_at < '2026-07-06';
```

#### N+1 查询预防

```java
// ❌ N+1 查询
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByUserId(String userId);  // 默认 LAZY 加载
}

// 调用代码：
List<Order> orders = orderRepository.findByUserId("user-001");
for (Order order : orders) {
    order.getItems().size();  // 每次循环触发一次 SELECT
}

// ✅ 解决方法 1：JOIN FETCH
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.userId = :userId")
List<Order> findByUserIdWithItems(@Param("userId") String userId);

// ✅ 解决方法 2：@EntityGraph
@EntityGraph(attributePaths = {"items", "items.product"})
List<Order> findByUserId(String userId);

// ✅ 解决方法 3：批量加载
List<Order> orders = orderRepository.findByUserId("user-001");
List<Long> orderIds = orders.stream().map(Order::getId).toList();
List<OrderItem> allItems = itemRepository.findByOrderIdIn(orderIds);
Map<Long, List<OrderItem>> itemsMap = allItems.stream()
        .collect(Collectors.groupingBy(OrderItem::getOrderId));
orders.forEach(o -> o.setItems(itemsMap.getOrDefault(o.getId(), List.of())));
```

---

## 三、前端性能优化

### 3.1 路由懒加载

```typescript
// router/index.ts
const routes = [
  {
    path: '/dashboard',
    name: 'Dashboard',
    component: () => import('@/views/Dashboard.vue'),  // 懒加载
    meta: { preload: true }  // 预加载标记
  },
  {
    path: '/orders',
    name: 'Orders',
    // 分组打包：所有 orders 下的页面打包到同一个 chunk
    component: () => import(/* webpackChunkName: "orders" */ '@/views/Orders.vue'),
    children: [
      {
        path: ':id',
        component: () => import(/* webpackChunkName: "orders" */ '@/views/OrderDetail.vue')
      }
    ]
  }
]
```

### 3.2 虚拟滚动（大数据列表）

```vue
<!-- ✅ 使用虚拟滚动，仅渲染可见区域 -->
<template>
  <div class="order-list">
    <RecycleScroller
      :items="orders"
      :item-size="80"
      key-field="id"
      v-slot="{ item }"
      :buffer="200"
    >
      <OrderItem :order="item" />
    </RecycleScroller>
  </div>
</template>

<script setup lang="ts">
import { RecycleScroller } from 'vue-virtual-scroller'
import 'vue-virtual-scroller/dist/vue-virtual-scroller.css'

const props = defineProps<{
  orders: Order[]
}>()
</script>
```

### 3.3 防抖与节流

```typescript
// composables/useDebounce.ts
export function useDebounce<T extends (...args: unknown[]) => unknown>(
  fn: T,
  delay = 300
): (...args: Parameters<T>) => void {
  let timer: ReturnType<typeof setTimeout> | null = null
  return (...args: Parameters<T>) => {
    if (timer) clearTimeout(timer)
    timer = setTimeout(() => fn(...args), delay)
  }
}

// composables/useThrottle.ts
export function useThrottle<T extends (...args: unknown[]) => unknown>(
  fn: T,
  interval = 300
): (...args: Parameters<T>) => void {
  let lastTime = 0
  return (...args: Parameters<T>) => {
    const now = Date.now()
    if (now - lastTime >= interval) {
      lastTime = now
      fn(...args)
    }
  }
}

// 使用示例
<script setup lang="ts">
import { ref } from 'vue'
import { useDebounce, useThrottle } from '@/composables'

const keyword = ref('')
const scrollTop = ref(0)

// 搜索输入：防抖
const onSearch = useDebounce((val: string) => {
  console.log('搜索：', val)
  fetchOrders({ keyword: val })
}, 500)

// 滚动加载更多：节流
const onScroll = useThrottle(() => {
  console.log('滚动加载')
  loadMore()
}, 200)
</script>
```

### 3.4 图片优化

```vue
<template>
  <!-- 懒加载 + WebP + 响应式 -->
  <img
    v-lazy="imageUrl"
    :srcset="`${imageUrl}?format=webp 1x, ${imageUrl}@2x?format=webp 2x`"
    :alt="product.name"
    loading="lazy"
    decoding="async"
    width="300"
    height="300"
  />
</template>

<script setup lang="ts">
import VueLazyLoad from 'vue-lazyload'

// 或使用原生 loading="lazy"
</script>
```

### 3.5 关键 CSS 内联 / 非关键延迟

```html
<!-- index.html -->
<head>
  <!-- 关键 CSS：首屏渲染所需样式 -->
  <style>
    /* 首屏关键样式，内联在 HTML 中 */
    .header { height: 64px; background: #fff; }
    .skeleton { width: 100%; height: 200px; background: #f0f0f0; }
  </style>

  <!-- 非关键 CSS：异步加载 -->
  <link
    rel="preload"
    href="/assets/vendor.css"
    as="style"
    onload="this.onload=null;this.rel='stylesheet'"
  />
</head>
```

---

## 四、性能监控与分析

### 4.1 后端 APM（Micrometer + Prometheus）

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final MeterRegistry meterRegistry;
    private final Counter orderCreatedCounter;
    private final Timer orderCreateTimer;

    public OrderController(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
        this.orderCreatedCounter = Counter.builder("orders.created")
                .description("订单创建总数")
                .register(meterRegistry);
        this.orderCreateTimer = Timer.builder("orders.create.duration")
                .description("订单创建耗时")
                .register(meterRegistry);
    }

    @PostMapping
    public ResponseEntity<OrderDto> createOrder(@Valid @RequestBody CreateOrderRequest request) {
        return orderCreateTimer.record(() -> {
            OrderDto result = orderService.createOrder(request);
            orderCreatedCounter.increment();
            return ResponseEntity.status(HttpStatus.CREATED).body(result);
        });
    }
}
```

### 4.2 慢 SQL 监控

```yaml
# application.yml
spring:
  jpa:
    properties:
      hibernate:
        generate_statistics: true
        session.events.log.LOG_QUERIES_SLOWER_THAN_MS: 100  # 慢查询阈值

logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.stat: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE
```

### 4.3 前端性能监控（Web Vitals）

```typescript
// plugins/performance.ts
import { onLCP, onFID, onCLS, onINP, onTTFB } from 'web-vitals'

export function initPerformanceMonitoring() {
  onCLS(metric => {
    console.log('CLS:', metric.value)
    reportToAnalytics('CLS', metric.value)
  })

  onLCP(metric => {
    console.log('LCP:', metric.value)
    reportToAnalytics('LCP', metric.value)
  })

  onFID(metric => {
    console.log('FID:', metric.value)
    reportToAnalytics('FID', metric.value)
  })

  onTTFB(metric => {
    console.log('TTFB:', metric.value)
    reportToAnalytics('TTFB', metric.value)
  })
}

function reportToAnalytics(name: string, value: number) {
  // 发送到分析服务
  fetch('/api/analytics/web-vitals', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name, value, timestamp: Date.now() }),
    keepalive: true
  }).catch(() => {})
}
```

---

## 五、常见性能反模式

### 5.1 后端反模式

| 反模式 | 问题 | 正确做法 |
|--------|------|----------|
| `SELECT *` | 查询不需要的列 | 指定需要的列或使用 DTO 投影 |
| N+1 查询 | 循环内查询数据库 | JOIN FETCH / 批量查询 |
| 无索引查询 | 全表扫描 | 添加合适索引 |
| `@Transactional` 过长 | 锁持有过久 | 拆分事务，非必要逻辑移出 |
| 日志输出大对象 | 序列化开销 + IO | 仅输出关键 ID |
| `synchronized` 锁方法 | 串行化请求 | 使用 ReentrantLock 或分布式锁 |
| `String` 循环拼接 | 频繁创建对象 | 使用 `StringBuilder` |
| HTTP 请求无超时 | 资源泄露 | 设置 connectTimeout / readTimeout |

```java
// ❌ 反模式示例
@Service
public class BadPerformanceService {

    // ❌ 1. SELECT * + N+1
    public List<UserDto> getUsers() {
        List<User> users = userRepository.findAll();  // SELECT * FROM users
        return users.stream().map(user -> {
            List<Order> orders = orderRepository.findByUserId(user.getId()); // N+1
            return UserDto.from(user, orders);
        }).toList();
    }

    // ❌ 2. 长事务
    @Transactional
    public void processOrder(Long orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        order.setStatus(OrderStatus.PROCESSING);
        orderRepository.save(order);

        // 外部调用在事务内
        notificationService.sendSms(order.getPhone());  // 可能耗时 2s
        emailService.sendEmail(order.getEmail());       // 可能耗时 3s

        // 事务持续 5s+，持有数据库连接和锁
    }

    // ❌ 3. 逐条操作
    public void sendNotifications(List<User> users) {
        for (User user : users) {
            notificationService.sendNotification(user);  // 1000 条 = 1000 次调用
        }
    }
}
```

### 5.2 前端反模式

| 反模式 | 问题 | 正确做法 |
|--------|------|----------|
| 一次性渲染大量 DOM | 页面卡顿 | 虚拟滚动 / 分页 |
| 未防抖的搜索输入 | 每次按键都发起请求 | debounce 300-500ms |
| 未节流的滚动事件 | 高频触发回调 | throttle 100-200ms |
| 深层响应式大对象 | 追踪开销大 | `shallowRef` / `markRaw` |
| 未拆分的全局状态 | 不必要的重新渲染 | 拆分 store |
| 同步加载大依赖 | 首屏加载慢 | 懒加载 / 动态 import |
| 未压缩图片 | 传输体积大 | WebP + 响应式尺寸 |

---

## 六、JVM 调优

### 6.1 常用 JVM 参数

```bash
# 基础配置（2G 堆内存示例）
java \
  -Xms2g \                      # 初始堆
  -Xmx2g \                      # 最大堆（生产环境 -Xms == -Xmx）
  -XX:+UseG1GC \                # G1 垃圾回收器
  -XX:MaxGCPauseMillis=200 \    # GC 暂停目标 200ms
  -XX:+HeapDumpOnOutOfMemoryError \  # OOM 时 dump
  -XX:HeapDumpPath=/var/log/app/heapdump.hprof \
  -XX:+PrintGCDetails \         # GC 日志
  -XX:+PrintGCDateStamps \
  -jar app.jar
```

### 6.2 常见 OOM 场景

| 类型 | 原因 | 排查 |
|------|------|------|
| `java.lang.OutOfMemoryError: Java heap space` | 堆内存不足 | 检查大对象、缓存未限制 |
| `java.lang.OutOfMemoryError: GC overhead limit exceeded` | GC 频繁但回收效率低 | 增大堆或排查内存泄漏 |
| `java.lang.OutOfMemoryError: Metaspace` | 类加载过多 | 排查动态代理生成 |
| `java.lang.OutOfMemoryError: unable to create native thread` | 线程数超系统限制 | 排查线程池大小 |
```

---

## 七、压测方法

### 7.1 压测工具

- **JMeter**: 传统、功能全面、GUI 配置
- **K6**: 现代、代码化、CI 友好
- **wrk/wrk2**: 轻量、高性能

### 7.2 K6 示例

```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep, group } from 'k6';
import { Rate } from 'k6/metrics';

const errorRate = new Rate('errors');

export const options = {
  stages: [
    { duration: '1m', target: 50 },   // 1分钟爬升到 50 VU
    { duration: '3m', target: 50 },   // 保持 50 VU 3分钟
    { duration: '1m', target: 100 },  // 1分钟爬升到 100 VU
    { duration: '3m', target: 100 },  // 保持 100 VU 3分钟
    { duration: '1m', target: 0 },    // 1分钟下降到 0
  ],
  thresholds: {
    http_req_duration: ['p(95)<500', 'p(99)<1000'],  // P95<500ms, P99<1s
    errors: ['rate<0.01'],  // 错误率 <1%
  },
};

export default function () {
  group('订单创建', () => {
    const payload = JSON.stringify({
      userId: `user-${__VU}-${__ITER}`,
      productId: 'PROD-001',
      quantity: 1,
      amount: 99.99,
    });

    const params = {
      headers: { 'Content-Type': 'application/json' },
    };

    const res = http.post('http://localhost:8080/api/orders', payload, params);

    check(res, {
      'status is 201': (r) => r.status === 201,
      'response time < 500ms': (r) => r.timings.duration < 500,
    });

    errorRate.add(res.status !== 201);
  });

  sleep(1);
}
```
