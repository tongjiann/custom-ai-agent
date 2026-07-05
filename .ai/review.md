# 代码审查规范

## 一、审查流程

### 1.1 基本流程

```
提交者                          审查者
  │                               │
  ├─ 创建 PR/MR                    │
  ├─ 填写 PR 描述模板               │
  ├─ 自检通过后标记 Ready           │
  │                               ├─ 收到通知
  │                               ├─ 阅读 PR 描述
  │                               ├─ 审查代码变更
  │                               ├─ 提出评论/问题
  │                               ├─ 决定：Approve / Request Changes
  │                               │
  ├─ 收到审查意见                   │
  ├─ 逐一回复/修复                  │
  ├─ 推送修复提交                   │
  │                               ├─ 再次审查
  │                               ├─ 确认修复 → Approve
  │                               │
  ├─ 合并代码                      │
```

### 1.2 审查时限

| PR 类型 | 首次审查 | 后续轮次 |
|---------|----------|----------|
| 常规功能 PR | 24 小时内 | 12 小时内 |
| 紧急修复 (hotfix) | 4 小时内 | 2 小时内 |
| 大型重构 | 48 小时内 | 24 小时内 |
| 文档/配置变更 | 12 小时内 | 6 小时内 |

---

## 二、后端审查清单

### 2.1 代码质量

- [ ] **命名规范**：类名、方法名、变量名是否清晰表达意图
  ```java
  // ❌ 模糊命名
  String s;
  int x;
  void proc() {}
  List<Map<String, Object>> list;

  // ✅ 清晰命名
  String userDisplayName;
  int remainingStockCount;
  void processRefund() {}
  List<OrderDto> orders;
  ```

- [ ] **方法长度**：单个方法是否超过 40 行？（考虑提取子方法）
- [ ] **类职责**：类是否遵循单一职责原则？
- [ ] **注释质量**：注释是否解释"为什么"而非"是什么"？
  ```java
  // ❌ 无意义注释
  // 设置用户名
  user.setUsername(username);

  // ✅ 有价值的注释
  // 支付宝回调时订单状态可能已被定时任务改为已过期，
  // 此处允许从已过期状态恢复为已支付
  user.setUsername(username);
  ```

### 2.2 空值处理

- [ ] 所有外部输入参数是否做 null 检查
- [ ] Optional 返回值是否正确处理
  ```java
  // ❌ 危险：可能 NullPointerException
  public String getUpperName(Long id) {
      User user = userRepository.findById(id).orElse(null);
      return user.getName().toUpperCase();  // user 可能为 null
  }

  // ✅ 安全：明确处理空值
  public String getUpperName(Long id) {
      return userRepository.findById(id)
              .map(User::getName)
              .map(String::toUpperCase)
              .orElseThrow(() -> new UserNotFoundException(id));
  }
  ```

### 2.3 异常处理

- [ ] 是否捕获了过于宽泛的异常（`catch (Exception e)`）？
- [ ] catch 块中是否有正确处理（日志 + 降级 + 告警）？
- [ ] 是否有"吞异常"（空 catch 块）？
  ```java
  // ❌ 吞异常
  try {
      paymentService.charge(order);
  } catch (Exception e) {
      // 什么都没做 - BUG 定位困难
  }

  // ✅ 正确处理
  try {
      paymentService.charge(order);
  } catch (PaymentException e) {
      log.error("支付失败，订单ID={}", order.getId(), e);
      order.setStatus(OrderStatus.PAYMENT_FAILED);
      throw new BusinessException("支付处理失败，请重试", e);
  }
  ```

- [ ] 是否在循环中抛出/捕获异常（影响性能）
- [ ] 是否使用了受检异常传递不可恢复的错误

### 2.4 事务与并发

- [ ] 事务边界是否合理（不宜过大，也不宜过小）
- [ ] 是否存在分布式事务场景（考虑最终一致性方案）
- [ ] 并发更新是否使用乐观锁/悲观锁保护
  ```java
  // ✅ 乐观锁示例
  @Entity
  public class Product {
      @Version
      private Long version;  // JPA 自动管理版本号

      @Column(nullable = false)
      private Integer stock;

      public void reduceStock(int quantity) {
          if (this.stock < quantity) {
              throw new InsufficientStockException();
          }
          this.stock -= quantity;
      }
  }

  // 重试处理版本冲突
  @Retryable(retryFor = OptimisticLockingFailureException.class,
             maxAttempts = 3, backoff = @Backoff(delay = 100))
  @Transactional
  public void reduceStock(Long productId, int quantity) {
      Product product = productRepository.findById(productId)
              .orElseThrow(() -> new ProductNotFoundException(productId));
      product.reduceStock(quantity);
      productRepository.save(product);
  }
  ```

### 2.5 安全性

- [ ] 是否使用了参数化查询（防 SQL 注入）
- [ ] 是否正确使用了 `@PreAuthorize` 或方法级权限
- [ ] 用户输入是否经过验证和转义
- [ ] 是否有硬编码的密钥/密码/Token
- [ ] 日志中是否打印了敏感信息（密码、Token、身份证号）

### 2.6 性能

- [ ] 是否存在 N+1 查询
- [ ] 是否使用了 `SELECT *`（应使用 DTO 投影）
- [ ] 是否在循环中进行数据库操作
- [ ] 是否正确使用了 `@Transactional(readOnly = true)`
- [ ] 是否不必要地在事务中调用外部服务

---

## 三、前端审查清单

### 3.1 组件设计

- [ ] 组件是否遵循单一职责
- [ ] 是否存在过大的组件（>300 行考虑拆分）
- [ ] Props 和 Emits 是否有 TypeScript 类型定义
- [ ] 是否使用了 `shallowRef` / `markRaw` 优化大对象响应式

```vue
<!-- ❌ 缺少类型定义 -->
<script setup>
const props = defineProps(['user', 'editable'])
</script>

<!-- ✅ 完整类型定义 -->
<script setup lang="ts">
interface User {
  id: number
  name: string
  email: string
  role: 'USER' | 'ADMIN'
}

const props = withDefaults(defineProps<{
  user: User
  editable?: boolean
  readonly?: boolean
}>(), {
  editable: true,
  readonly: false
})

const emit = defineEmits<{
  'update:user': [user: User]
  'delete': [id: number]
}>()
</script>
```

### 3.2 状态管理

- [ ] 状态是否放对了位置（组件本地 vs Store）
- [ ] 是否避免了不必要地深层响应式
- [ ] API 调用是否有 loading/error 状态处理

```typescript
// ❌ 缺少错误状态
const user = ref(null)
onMounted(async () => {
  user.value = await userApi.getUser(id)
})

// ✅ 完整状态管理
const user = ref<User | null>(null)
const loading = ref(false)
const error = ref<string | null>(null)

const fetchUser = async (id: number) => {
  loading.value = true
  error.value = null
  try {
    user.value = await userApi.getUser(id)
  } catch (e) {
    error.value = e instanceof Error ? e.message : '加载失败'
  } finally {
    loading.value = false
  }
}
```

### 3.3 性能

- [ ] 是否对搜索输入做了防抖处理
- [ ] 是否对滚动事件做了节流处理
- [ ] 大数据列表是否使用虚拟滚动
- [ ] 是否使用路由懒加载分割代码
- [ ] 图片是否懒加载并使用合适尺寸

### 3.4 安全

- [ ] 是否避免使用 `v-html`（除非配合 DOMPurify）
- [ ] XSS 风险：直接渲染用户输入的内容是否转义
- [ ] Token 是否存储在 HttpOnly Cookie 而非 localStorage
- [ ] 是否有不必要的敏感数据暴露在控制台日志

### 3.5 可访问性

- [ ] 交互元素是否有合适的 ARIA 标签
- [ ] 表单是否有 label 关联
- [ ] 颜色对比度是否满足 WCAG AA 标准
- [ ] 键盘导航是否正常工作

```vue
<!-- ✅ 可访问表单 -->
<label for="email-input">邮箱地址</label>
<input
  id="email-input"
  v-model="email"
  type="email"
  aria-describedby="email-help"
  :aria-invalid="emailError !== null"
/>
<span id="email-help" class="help-text">请输入公司邮箱</span>
<span v-if="emailError" role="alert" class="error-text">{{ emailError }}</span>
```

---

## 四、数据库变更审查清单

### 4.1 表结构变更

- [ ] 新表命名是否符合规范（小写、下划线分隔）
- [ ] 字段类型是否合理（`BIGINT` vs `INT`，`VARCHAR` 长度）
- [ ] 主键策略是否合适（自增 vs UUID vs 雪花算法）
- [ ] 是否有合适的默认值
- [ ] 是否使用了 `NOT NULL` 约束（必要的字段）
- [ ] 是否有合适的索引
  ```sql
  -- ❌ 缺少索引
  CREATE TABLE orders (
      id BIGINT PRIMARY KEY,
      user_id BIGINT NOT NULL,
      status VARCHAR(20) NOT NULL,
      created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
  );
  -- 常见查询：WHERE user_id = ? AND status = ? ORDER BY created_at DESC
  -- 缺索引将导致全表扫描

  -- ✅ 添加组合索引
  CREATE INDEX idx_orders_user_status_created
      ON orders(user_id, status, created_at DESC);
  ```

### 4.2 查询语句审查

- [ ] 是否使用了 `SELECT *`
- [ ] JOIN 是否必要且有索引支持
- [ ] WHERE 条件是否能利用索引
- [ ] 是否有隐式类型转换导致索引失效
  ```sql
  -- ❌ 隐式类型转换
  SELECT * FROM orders WHERE user_id = '12345';  -- user_id 是 BIGINT，'12345' 是 VARCHAR

  -- ✅ 类型一致
  SELECT * FROM orders WHERE user_id = 12345;

  -- ❌ 索引列使用函数
  SELECT * FROM orders WHERE YEAR(created_at) = 2026;

  -- ✅ 范围查询
  SELECT * FROM orders WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01';
  ```

### 4.3 数据迁移

- [ ] 是否有向前迁移脚本（UP）
- [ ] 是否有回滚脚本（DOWN）
- [ ] 大表 DDL 是否使用在线变更工具（pt-online-schema-change / gh-ost）
- [ ] 删除字段/表是否确认无依赖
- [ ] 迁移脚本是否可重复执行（幂等）

```sql
-- ✅ 幂等迁移示例
-- V1.2.3__add_user_dept_id.sql
ALTER TABLE users ADD COLUMN IF NOT EXISTS dept_id BIGINT;
CREATE INDEX IF NOT EXISTS idx_users_dept ON users(dept_id);
```

---

## 五、审查评论规范

### 5.1 评论等级

| 标记 | 含义 | 说明 |
|------|------|------|
| 🔴 **必须修改** | 阻塞合并 | 安全漏洞、逻辑错误、数据丢失风险 |
| 🟡 **建议修改** | 非阻塞但强烈建议 | 性能问题、可维护性、命名不规范 |
| 🟢 **可选建议** | 仅供参考 | 更好的写法、个人偏好、未来优化建议 |
| 💬 **提问** | 纯交流 | 不理解代码意图、想了解设计决策 |

### 5.2 评论格式

```markdown
🔴 **必须修改**：密码不应明文存储

`UserService.java:45`
```java
user.setPassword(request.getPassword());  // 密码明文入库
```

请使用 `passwordEncoder.encode()` 进行加密存储：
```java
user.setPassword(passwordEncoder.encode(request.getPassword()));
```
```

### 5.3 评论礼仪

**提交者：**
- 保持开放心态，审查是对代码不是对人
- 每条评论都要回复（已修改 / 不同意+理由 / 已了解+后续处理）
- 修改后及时推送，标注 "Fixed" 或 "Done"

**审查者：**
- 区分事实与观点（"这里可能导致空指针" vs "我觉得应该用另一种写法"）
- 提出问题而非命令（"这个 N+1 查询可以优化吗？" vs "这样写不对"）
- 认可好的实现（👍 好的设计）
- 关注重要问题，不要吹毛求疵
- 提供解决方案或参考资料，而非仅指出问题

### 5.4 不适当的评论示例

```
❌ "这代码写得不好"
   → 没有指出具体问题

❌ "你应该用我的方案"
   → 没有解释为什么更好

❌ "为什么要这样做？"
   → 语气可能被误解为质疑

✅ "这里使用 Synchronized 导致并发性能受限，建议考虑 ReadWriteLock 或 ConcurrentHashMap"
   → 指出问题 + 给出方案

✅ "这个设计的考量是什么？我想了解一下上下文，以便更好地审查"
   → 友善提问，表达合作意图
```

---

## 六、审查通过标准

### 6.1 必须满足

- [ ] 功能需求已实现且正确
- [ ] 无已知安全漏洞
- [ ] 无数据丢失或破坏性风险
- [ ] CI 流水线全部通过（编译、测试、Lint）
- [ ] 代码覆盖率不低于团队要求
- [ ] 无遗留的调试代码（`console.log`、`System.out.println`）

### 6.2 建议满足

- [ ] 命名清晰、表达意图
- [ ] 无明显的性能隐患
- [ ] 测试覆盖了正常、异常和边界场景
- [ ] 日志级别合适
- [ ] API 文档已同步更新

### 6.3 可以妥协

- 代码风格差异（个人偏好，不影响正确性）
- 公认的"WONTFIX"设计约束（如遗留系统限制）
- 在后续 PR 中跟进的优化

---

## 七、自动化检查（合并前门禁）

### 7.1 CI 检查项

```yaml
# PR 合并前必须通过的检查
checks:
  - 编译通过:
      - 后端: ./gradlew compileJava
      - 前端: npm run build
  - 代码格式化:
      - 后端: ./gradlew spotlessCheck
      - 前端: npm run lint
  - 单元测试:
      - 后端: ./gradlew test
      - 前端: npm run test:unit
  - 集成测试:
      - ./gradlew integrationTest
  - 覆盖率检查:
      - 新增代码覆盖率 ≥ 80%
  - 安全扫描:
      - OWASP Dependency Check 无高危漏洞
  - 类型检查:
      - 前端: npm run type-check
```

### 7.2 SonarQube / SonarCloud 质量门禁

| 指标 | 阈值 |
|------|------|
| 无新增 Bug | 0 |
| 无新增漏洞 | 0 |
| 新增代码异味 | ≤ 项目约定值 |
| 新增代码覆盖率 | ≥ 80% |
| 重复代码 | < 3% |
| 认知复杂度 | ≤ 15/方法 |

---

## 八、常见问题标记指南

### 8.1 后端常犯问题

| 问题 | 审查关键词 |
|------|-----------|
| N+1 查询 | `findAll` + 循环 `findById` |
| 缺少 `@Transactional(readOnly=true)` | 纯读操作带写事务 |
| 空指针风险 | `Optional.get()` 未检查、链式调用无空检查 |
| 资源泄露 | `Connection`/`Stream` 未关闭（try-with-resources） |
| 日志问题 | 敏感信息打印、`e.printStackTrace()` 而非 `log.error` |
| API 版本兼容 | 接口返回字段变更但未版本号升级 |

### 8.2 前端常犯问题

| 问题 | 审查关键词 |
|------|-----------|
| 内存泄露 | 未取消的定时器/订阅、事件监听未清理 `onUnmounted` |
| 竞态条件 | 快速切换导致的请求响应错乱（使用 AbortController） |
| 缺少 Loading 状态 | 异步操作无加载提示 |
| Props 直接修改 | 子组件修改了只读 props |
| 大体积依赖 | 引入 xx MB 的库但只用一个小函数 |

```typescript
// ✅ 防止竞态条件
let controller = new AbortController()

const fetchUser = async (id: number) => {
  controller.abort()  // 取消上一次请求
  controller = new AbortController()
  try {
    const data = await fetch(`/api/users/${id}`, { signal: controller.signal })
    user.value = await data.json()
  } catch (e) {
    if (e.name !== 'AbortError') {
      error.value = e.message
    }
  }
}

// ✅ 清理副作用
onUnmounted(() => {
  controller.abort()
  clearInterval(timer)
  window.removeEventListener('resize', handleResize)
})
```

### 8.3 数据库常犯问题

| 问题 | 审查关键词 |
|------|-----------|
| 缺少索引 | WHERE/JOIN/ORDER BY 字段未建索引 |
| 索引失效 | 函数包裹索引列、隐式类型转换、前导模糊查询 `LIKE '%xx'` |
| 大事务 | 事务内包含外部 API 调用 |
| 死锁风险 | 多表更新缺少固定顺序 |

---

## 九、审查技巧

### 9.1 渐进审查法

```
第 1 遍：看架构
  - 变更范围是否合理？
  - 新增的类/模块位置是否正确？
  - 依赖方向是否正确？

第 2 遍：看逻辑
  - 核心业务逻辑是否正确？
  - 边界条件和异常路径是否覆盖？
  - 并发场景是否安全？

第 3 遍：看细节
  - 命名、注释、日志
  - 测试是否充分
  - 代码风格是否一致
```

### 9.2 使用审查清单

审查时逐项确认清单，避免遗漏。清单不是教条，但遗漏了关键项必须回到清单检查。

### 9.3 不要审查的内容

- 不在此 PR 范围内的重构（建议另开 PR）
- 格式化差异（交给自动化工具）
- 个人代码风格偏好（只要符合团队规范）
