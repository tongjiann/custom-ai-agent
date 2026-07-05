# 测试规范

## 一、测试策略概述

### 1.1 测试金字塔

```
          ╱  E2E 测试  ╲
         ╱   (5%)       ╲
        ╱────────────────╲
       ╱   集成测试       ╲
      ╱    (15%)         ╲
     ╱────────────────────╲
    ╱    单元测试          ╲
   ╱     (80%)             ╲
  ╱──────────────────────────╲
```

### 1.2 各层职责

| 层级 | 目标 | 占比 | 执行时间 |
|------|------|------|----------|
| 单元测试 | 验证单个类/方法的逻辑 | 80% | <100ms/用例 |
| 集成测试 | 验证模块交互 | 15% | <2s/用例 |
| E2E 测试 | 验证完整业务流程 | 5% | <30s/用例 |

### 1.3 必须测试的场景

- **正常路径**：正常输入 → 预期输出
- **空值/空集合**：null、空字符串、空列表
- **异常路径**：业务异常、系统异常
- **边界值**：最大值、最小值、零、负数
- **并发场景**：幂等性验证

---

## 二、单元测试规范（JUnit 5 + Mockito）

### 2.1 基础示例

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderRepository orderRepository;

    @Mock
    private PaymentService paymentService;

    @InjectMocks
    private OrderService orderService;

    // 测试数据
    private Order sampleOrder;
    private CreateOrderRequest validRequest;

    @BeforeEach
    void setUp() {
        validRequest = new CreateOrderRequest("user-001", "PROD-001", 2, BigDecimal.valueOf(99.99));
        sampleOrder = Order.builder()
                .id(1L)
                .userId("user-001")
                .productId("PROD-001")
                .quantity(2)
                .totalAmount(BigDecimal.valueOf(199.98))
                .status(OrderStatus.PENDING)
                .build();
    }

    @Nested
    @DisplayName("创建订单")
    class CreateOrder {

        @Test
        @DisplayName("正常输入时应成功创建订单")
        void shouldCreateOrderSuccessfully() {
            // Arrange
            when(orderRepository.save(any(Order.class))).thenReturn(sampleOrder);
            when(paymentService.initiatePayment(any())).thenReturn("PAY-001");

            // Act
            Order result = orderService.createOrder(validRequest);

            // Assert
            assertThat(result).isNotNull();
            assertThat(result.getStatus()).isEqualTo(OrderStatus.PENDING);
            assertThat(result.getUserId()).isEqualTo("user-001");

            verify(orderRepository, times(1)).save(any(Order.class));
            verify(paymentService, times(1)).initiatePayment(any());
        }

        @Test
        @DisplayName("库存不足时应抛出异常")
        void shouldThrowExceptionWhenStockInsufficient() {
            // Arrange
            when(orderRepository.save(any(Order.class))).thenThrow(new InsufficientStockException("库存不足"));

            // Act & Assert
            assertThatThrownBy(() -> orderService.createOrder(validRequest))
                    .isInstanceOf(InsufficientStockException.class)
                    .hasMessageContaining("库存不足");

            verify(paymentService, never()).initiatePayment(any());
        }

        @Test
        @DisplayName("请求为 null 时应抛出参数异常")
        void shouldThrowExceptionWhenRequestIsNull() {
            assertThatThrownBy(() -> orderService.createOrder(null))
                    .isInstanceOf(IllegalArgumentException.class)
                    .hasMessageContaining("请求参数不能为空");
        }
    }
}
```

### 2.2 Mock vs Spy vs Real

| 方式 | 说明 | 使用场景 |
|------|------|----------|
| `@Mock` | 完全模拟，所有方法调用返回默认值 | 外部依赖、数据库、第三方服务 |
| `@Spy` | 部分模拟，未指定桩方法则走真实逻辑 | 需验证某方法被调用但保留其他逻辑 |
| `Real` | 使用真实对象 | 值对象、简单 POJO、配置类 |

```java
@Test
@DisplayName("Mock vs Spy 示例")
void mockVsSpyExample() {
    // Mock：不会真正执行 List.add()
    List<String> mockList = mock(List.class);
    mockList.add("item");
    assertThat(mockList.size()).isEqualTo(0);  // Mock 返回默认值 0
    verify(mockList).add("item");

    // Spy：部分真实执行
    List<String> spyList = spy(new ArrayList<>());
    spyList.add("item");
    assertThat(spyList.size()).isEqualTo(1);  // Spy 真实执行了 add
    verify(spyList).add("item");

    // Real：直接用真实对象
    UserDto userDto = new UserDto("张三", "zhangsan@example.com");
    assertThat(userDto.getName()).isEqualTo("张三");
}
```

### 2.3 Mockito 常用模式

```java
// 基本打桩
when(userRepository.findById(1L)).thenReturn(Optional.of(user));

// 条件打桩
when(userRepository.findById(anyLong())).thenReturn(Optional.of(user));
when(userRepository.findById(eq(999L))).thenReturn(Optional.empty());

// 抛出异常
when(userRepository.save(null)).thenThrow(new IllegalArgumentException());

// 多次调用返回不同值
when(counter.increment())
        .thenReturn(1)
        .thenReturn(2)
        .thenThrow(new RuntimeException("溢出"));

// void 方法打桩
doNothing().when(emailService).sendWelcomeEmail(any());
doThrow(new EmailException()).when(emailService).sendWelcomeEmail(null);

// 参数捕获
ArgumentCaptor<Order> captor = ArgumentCaptor.forClass(Order.class);
verify(orderRepository).save(captor.capture());
Order savedOrder = captor.getValue();
assertThat(savedOrder.getUserId()).isEqualTo("user-001");

// 验证调用次数
verify(orderRepository, times(1)).save(any());       // 恰好1次
verify(paymentService, atLeastOnce()).initiatePayment(any()); // 至少1次
verify(notificationService, never()).sendAlert(any());        // 0次
verify(cacheService, atMost(3)).get(anyString());             // 最多3次
```

---

## 三、Spring Boot 集成测试

### 3.1 @SpringBootTest（全量集成测试）

```java
@SpringBootTest(
    webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT,
    classes = {OrderApplication.class}
)
@ActiveProfiles("test")
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class OrderIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Autowired
    private OrderRepository orderRepository;

    @BeforeEach
    void setUp() {
        orderRepository.deleteAll();
    }

    @Test
    @Order(1)
    @DisplayName("完整下单流程：创建→支付→发货")
    void completeOrderFlow() {
        // 1. 创建订单
        CreateOrderRequest request = new CreateOrderRequest("user-001", "PROD-001", 2, BigDecimal.valueOf(99.99));
        ResponseEntity<OrderDto> createResponse = restTemplate.postForEntity(
                "/api/orders", request, OrderDto.class
        );
        assertThat(createResponse.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        Long orderId = createResponse.getBody().getId();

        // 2. 支付订单
        PayOrderRequest payRequest = new PayOrderRequest(orderId, "ALIPAY");
        restTemplate.put("/api/orders/{id}/pay", payRequest, orderId);

        // 3. 验证订单状态
        ResponseEntity<OrderDto> getResponse = restTemplate.getForEntity(
                "/api/orders/{id}", OrderDto.class, orderId
        );
        assertThat(getResponse.getBody().getStatus()).isEqualTo(OrderStatus.PAID);
    }
}
```

### 3.2 @WebMvcTest（Controller 层测试）

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private OrderService orderService;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    @DisplayName("POST /api/orders 创建订单成功应返回 201")
    void createOrderShouldReturn201() throws Exception {
        CreateOrderRequest request = new CreateOrderRequest("user-001", "PROD-001", 2, BigDecimal.valueOf(99.99));
        OrderDto expected = new OrderDto(1L, "user-001", OrderStatus.PENDING);
        when(orderService.createOrder(any())).thenReturn(expected);

        mockMvc.perform(post("/api/orders")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").value(1L))
                .andExpect(jsonPath("$.status").value("PENDING"));
    }

    @Test
    @DisplayName("POST /api/orders 请求体验证失败应返回 400")
    void createOrderWithInvalidBodyShouldReturn400() throws Exception {
        CreateOrderRequest request = new CreateOrderRequest(null, "", -1, null);

        mockMvc.perform(post("/api/orders")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isBadRequest());
    }

    @Test
    @DisplayName("GET /api/orders/{id} 订单不存在应返回 404")
    void getOrderNotFoundShouldReturn404() throws Exception {
        when(orderService.getOrder(999L)).thenThrow(new OrderNotFoundException("订单不存在"));

        mockMvc.perform(get("/api/orders/{id}", 999L))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.message").value("订单不存在"));
    }
}
```

### 3.3 @DataJpaTest（Repository 层测试）

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class OrderRepositoryTest {

    @Autowired
    private OrderRepository orderRepository;

    @Autowired
    private TestEntityManager entityManager;

    @Test
    @DisplayName("根据用户 ID 分页查询订单")
    void findByUserIdWithPagination() {
        // Arrange
        for (int i = 0; i < 5; i++) {
            Order order = Order.builder()
                    .userId("user-001")
                    .productId("PROD-00" + i)
                    .quantity(i + 1)
                    .totalAmount(BigDecimal.valueOf(100.0 * (i + 1)))
                    .status(OrderStatus.PENDING)
                    .build();
            entityManager.persistAndFlush(order);
        }

        // Act
        Page<Order> page = orderRepository.findByUserId("user-001", PageRequest.of(0, 3));

        // Assert
        assertThat(page.getTotalElements()).isEqualTo(5);
        assertThat(page.getContent()).hasSize(3);
        assertThat(page.getTotalPages()).isEqualTo(2);
    }

    @Test
    @DisplayName("更新订单状态")
    void updateOrderStatus() {
        Order order = Order.builder()
                .userId("user-001")
                .status(OrderStatus.PENDING)
                .build();
        entityManager.persistAndFlush(order);

        int updated = orderRepository.updateStatus(order.getId(), OrderStatus.CANCELLED);
        entityManager.refresh(order);

        assertThat(updated).isEqualTo(1);
        assertThat(order.getStatus()).isEqualTo(OrderStatus.CANCELLED);
    }
}
```

---

## 四、测试命名规范

### 4.1 方法命名格式

```
方法名_测试场景_预期行为
```

**Java 推荐格式：**

| 方法 | 示例 |
|------|------|
| `@DisplayName` | `"库存不足时应抛出 InsufficientStockException"` |
| 方法名（英文） | `shouldThrowExceptionWhenStockInsufficient` |
| 方法名（中文） | `抛出异常当库存不足时`（不推荐，IDE兼容性差） |

```java
@Test
@DisplayName("正常输入时应成功创建订单")
void shouldCreateOrderSuccessfully() { ... }

@Test
@DisplayName("库存不足时应抛出异常")
void shouldThrowExceptionWhenStockInsufficient() { ... }

@Test
@DisplayName("请求参数为 null 时应抛出 IllegalArgumentException")
void shouldThrowIllegalArgumentExceptionWhenRequestIsNull() { ... }
```

### 4.2 测试类命名

```
目标类名 + Test  →  UnitTest
目标类名 + IntegrationTest  →  IntegrationTest
```

| 目标类 | 测试类 |
|--------|--------|
| `OrderService` | `OrderServiceTest` |
| `OrderController` | `OrderControllerTest` |
| `OrderRepository` | `OrderRepositoryTest` |
| 订单完整流程 | `OrderIntegrationTest` |

---

## 五、测试结构（AAA 模式）

```java
@Test
@DisplayName("正常输入时应成功创建订单")
void shouldCreateOrderSuccessfully() {

    // ── Arrange（准备）──
    CreateOrderRequest request = new CreateOrderRequest("user-001", "PROD-001", 2, BigDecimal.valueOf(99.99));
    Order expectedOrder = Order.builder()
            .id(1L)
            .userId("user-001")
            .status(OrderStatus.PENDING)
            .build();
    when(orderRepository.save(any(Order.class))).thenReturn(expectedOrder);

    // ── Act（执行）──
    Order result = orderService.createOrder(request);

    // ── Assert（断言）──
    assertThat(result).isNotNull();
    assertThat(result.getId()).isEqualTo(1L);
    assertThat(result.getStatus()).isEqualTo(OrderStatus.PENDING);

    // ── Verify（验证）──
    verify(orderRepository, times(1)).save(any(Order.class));
}
```

---

## 六、测试覆盖目标

| 指标 | 最低要求 | 推荐目标 |
|------|----------|----------|
| 行覆盖率 | 70% | 80%+ |
| 分支覆盖率 | 60% | 75%+ |
| 核心业务逻辑覆盖率 | 85% | 90%+ |
| 工具类覆盖率 | 90% | 95%+ |

**覆盖率排除项：**

```java
@Generated  // Lombok 生成代码
@ExcludeFromCoverage  // 自定义注解标记排除
// 忽略以下类型
- 配置类（@Configuration）
- DTO/POJO（仅 getter/setter）
- 启动类
- 常量类
```

---

## 七、前端测试（Vitest）

### 7.1 组件测试基础

```typescript
// UserProfile.spec.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { mount } from '@vue/test-utils'
import { createTestingPinia } from '@pinia/testing'
import UserProfile from '@/components/UserProfile.vue'

describe('UserProfile', () => {
  const mockUser = {
    id: 1,
    name: '张三',
    email: 'zhangsan@example.com',
    role: 'ADMIN'
  }

  const wrapperFactory = (props = {}) => {
    return mount(UserProfile, {
      props: { userId: 1, ...props },
      global: {
        plugins: [createTestingPinia({ createSpy: vi.fn })],
        stubs: {
          Avatar: true,
          Badge: true
        }
      }
    })
  }

  beforeEach(() => {
    vi.clearAllMocks()
  })

  it('正常加载时应显示用户姓名', async () => {
    vi.spyOn(userApi, 'getUser').mockResolvedValue(mockUser)

    const wrapper = wrapperFactory()
    await wrapper.vm.$nextTick()
    await flushPromises()

    expect(wrapper.text()).toContain('张三')
    expect(wrapper.text()).toContain('zhangsan@example.com')
  })

  it('用户数据加载中应显示骨架屏', () => {
    vi.spyOn(userApi, 'getUser').mockReturnValue(new Promise(() => {}))

    const wrapper = wrapperFactory()
    expect(wrapper.find('[data-testid="skeleton"]').exists()).toBe(true)
  })

  it('用户不存在时应显示错误提示', async () => {
    vi.spyOn(userApi, 'getUser').mockRejectedValue(new Error('用户不存在'))

    const wrapper = wrapperFactory()
    await flushPromises()

    expect(wrapper.find('[data-testid="error-message"]').exists()).toBe(true)
    expect(wrapper.text()).toContain('用户不存在')
  })

  it('点击编辑按钮应触发 emit', async () => {
    vi.spyOn(userApi, 'getUser').mockResolvedValue(mockUser)

    const wrapper = wrapperFactory()
    await flushPromises()
    await wrapper.find('[data-testid="edit-btn"]').trigger('click')

    expect(wrapper.emitted('edit')).toBeTruthy()
    expect(wrapper.emitted('edit')![0]).toEqual([mockUser])
  })
})
```

### 7.2 Composable 测试

```typescript
// usePagination.spec.ts
import { describe, it, expect, beforeEach } from 'vitest'
import { usePagination } from '@/composables/usePagination'

describe('usePagination', () => {
  it('初始化时页码应为 1', () => {
    const { currentPage } = usePagination({ totalItems: 100, pageSize: 10 })
    expect(currentPage.value).toBe(1)
  })

  it('总页数计算正确', () => {
    const { totalPages } = usePagination({ totalItems: 95, pageSize: 10 })
    expect(totalPages.value).toBe(10)
  })

  it('点击下一页页码应加 1', () => {
    const { currentPage, nextPage } = usePagination({ totalItems: 100, pageSize: 10 })
    nextPage()
    expect(currentPage.value).toBe(2)
  })

  it('在最后一页时不应继续翻页', () => {
    const { currentPage, goToPage } = usePagination({ totalItems: 30, pageSize: 10 })
    goToPage(3)
    expect(currentPage.value).toBe(3)

    // 尝试翻到第 4 页（不存在）
    goToPage(4)
    expect(currentPage.value).toBe(3)
  })

  it('切换每页数量时应重置为第一页', () => {
    const { currentPage, pageSize, goToPage } = usePagination({ totalItems: 100, pageSize: 10 })
    goToPage(5)
    pageSize.value = 20
    expect(currentPage.value).toBe(1)
  })
})
```

### 7.3 API Mock

```typescript
// setup.ts (vitest 配置)
import { server } from './mocks/server'

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

// mocks/handlers.ts
import { http, HttpResponse } from 'msw'

export const handlers = [
  http.get('/api/users/:id', ({ params }) => {
    const { id } = params
    return HttpResponse.json({
      id: Number(id),
      name: '测试用户',
      email: 'test@example.com'
    })
  }),

  http.post('/api/orders', async ({ request }) => {
    const body = await request.json()
    return HttpResponse.json({ id: 123, ...body, status: 'PENDING' }, { status: 201 })
  }),

  http.get('/api/orders/:id', ({ params }) => {
    if (params.id === '999') {
      return HttpResponse.json({ message: '订单不存在' }, { status: 404 })
    }
    return HttpResponse.json({ id: 1, status: 'PAID' })
  })
]
```

---

## 八、API 测试

### 8.1 REST API 测试

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class OrderApiTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Autowired
    private OrderRepository orderRepository;

    @BeforeEach
    void setUp() {
        orderRepository.deleteAll();
    }

    @Test
    @DisplayName("完整 CRUD 流程")
    void completeCrudFlow() {
        // Create
        CreateOrderRequest request = new CreateOrderRequest("user-001", "PROD-001", 1, BigDecimal.valueOf(99.99));
        ResponseEntity<OrderDto> createResp = restTemplate.postForEntity("/api/orders", request, OrderDto.class);
        assertThat(createResp.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        Long id = createResp.getBody().getId();

        // Read
        ResponseEntity<OrderDto> readResp = restTemplate.getForEntity("/api/orders/{id}", OrderDto.class, id);
        assertThat(readResp.getStatusCode()).isEqualTo(HttpStatus.OK);

        // Update
        UpdateOrderRequest updateRequest = new UpdateOrderRequest(OrderStatus.CANCELLED);
        restTemplate.put("/api/orders/{id}", updateRequest, id);

        // Delete
        restTemplate.delete("/api/orders/{id}", id);
        ResponseEntity<Void> afterDelete = restTemplate.getForEntity("/api/orders/{id}", Void.class, id);
        assertThat(afterDelete.getStatusCode()).isEqualTo(HttpStatus.NOT_FOUND);
    }
}
```

### 8.2 契约测试（Spring Cloud Contract）

```groovy
// build.gradle
dependencies {
    testImplementation 'org.springframework.cloud:spring-cloud-starter-contract-verifier'
}

contracts {
    baseClassForTests = 'com.example.BaseContractTest'
}
```

---

## 九、测试数据管理

### 9.1 测试数据隔离

```java
@SpringBootTest
@ActiveProfiles("test")
class OrderServiceIntegrationTest {

    private static final String TEST_USER = "test-user-001";

    @BeforeEach
    void setUp() {
        // 使用唯一测试用户 ID 隔离数据
        orderRepository.deleteByUserId(TEST_USER);
    }

    @AfterEach
    void tearDown() {
        orderRepository.deleteByUserId(TEST_USER);
    }
}
```

### 9.2 @Sql 注解管理数据

```java
@SpringBootTest
@Sql(scripts = "/sql/order-test-data.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
@Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
class OrderRepositoryTest {
    // ...
}
```

### 9.3 测试数据工厂

```java
public class TestOrderFactory {

    public static Order pendingOrder() {
        return Order.builder()
                .id(null)
                .userId("test-user")
                .productId("PROD-TEST")
                .quantity(1)
                .totalAmount(BigDecimal.valueOf(99.99))
                .status(OrderStatus.PENDING)
                .createdAt(LocalDateTime.now())
                .build();
    }

    public static Order paidOrder() {
        Order order = pendingOrder();
        order.setStatus(OrderStatus.PAID);
        order.setPaymentId("PAY-TEST-001");
        paymentTime(LocalDateTime.now().minusHours(1));
        return order;
    }

    public static List<Order> multiplePendingOrders(int count) {
        return IntStream.range(0, count)
                .mapToObj(i -> {
                    Order order = pendingOrder();
                    order.setUserId("test-user-" + i);
                    return order;
                })
                .toList();
    }
}
```

---

## 十、CI 测试要求

### 10.1 CI 流水线测试阶段

```yaml
# .github/workflows/test.yml（示例）
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: 单元测试
        run: ./gradlew test

      - name: 集成测试
        run: ./gradlew integrationTest

      - name: 前端单元测试
        run: npm run test:unit

      - name: 上传覆盖率报告
        run: ./gradlew jacocoTestReport

      - name: 覆盖率检查
        run: |
          # 行覆盖率低于 70% 则失败
          ./gradlew jacocoTestCoverageVerification
```

### 10.2 PR 合并前置条件

- 所有新增代码覆盖率 ≥ 80%
- 所有单元测试通过
- 所有集成测试通过
- 无新增 SpotBugs / SonarQube 高优先级问题
