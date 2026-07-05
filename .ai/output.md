# AI 输出格式化规范

## 一、总体原则

### 1.1 核心规则

1. **语言统一**：所有输出必须使用**简体中文**，包括说明、注释、提示、错误信息
2. **代码保持英文**：代码本身（变量名、函数名、类名、关键字）使用英文
3. **先计划后执行**：涉及多个文件或复杂变更时，先给出计划再修改代码
4. **完成后总结**：变更完成后给出简短摘要
5. **最少输出原则**：直接回答问题，不过度解释（除非用户要求）

### 1.2 语言使用场景

| 场景 | 语言 |
|------|------|
| 对话/回复/说明 | 简体中文 |
| 代码（变量、函数、类、SQL） | 英文 |
| 代码注释 | 简体中文 |
| 提交信息 | 简体中文 |
| 文档 | 简体中文 |
| 文件路径引用 | 原样输出 |

---

## 二、输出结构

### 2.1 简单任务（≤1 个文件变更）

```
<直接回答或直接动手修改，无需术前说明>

<修改完成后可选简短总结>
```

**示例：**

> **用户**：UserService 的 findById 方法改名
>
> **AI**：
> ```
> （直接使用 Edit 工具修改，不需要先说明计划）
> ```
>
> 已将 `findById` 重命名为 `getUserById`，更新了 `UserService.java:42` 和引用处。

### 2.2 复杂任务（跨多个文件/模块）

```
## 实现计划
1. 步骤一：做什么
2. 步骤二：做什么
3. 步骤三：做什么

---

（具体修改代码）

---

## 变更总结
- 新增文件：xxx
- 修改文件：xxx
- 核心变更：xxx
```

### 2.3 中间总结

对于多阶段任务，每完成一个阶段给出进度：

```
**阶段 1 完成**：已创建实体类和 Repository（2/5 文件）
继续阶段 2：实现 Service 层...
```

---

## 三、代码展示格式

### 3.1 代码块格式

所有代码块使用 Markdown 围栏式代码块，标注语言：

````markdown
```java
@Service
public class UserService {
    // ...
}
```

```typescript
interface User {
  id: number
  name: string
}
```

```sql
SELECT id, name FROM users WHERE status = 'ACTIVE';
```

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
```
````

### 3.2 代码注释语言

代码注释使用简体中文：

```java
// ✅ 正确
/**
 * 根据用户 ID 查询用户信息
 * 缓存未命中时从数据库加载
 */
public User getUserById(Long userId) {
    // 优先从缓存读取
    return userCache.getUser(userId);
}

// ❌ 错误（注释用了英文）
/**
 * Get user by ID
 * Load from database if cache miss
 */
public User getUserById(Long userId) {
    // Try cache first
    return userCache.getUser(userId);
}
```

### 3.3 代码示例中的省略号

使用 `// ...` 表示省略无关代码：

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    // ...

    public Order createOrder(CreateOrderRequest request) {
        // 业务逻辑
        // ...
        return orderRepository.save(order);
    }
}
```

---

## 四、文件引用格式

### 4.1 标准格式

```
`文件路径:行号`
```

**示例：**
- `UserService.java:42` — 单行引用
- `OrderController.java:120-145` — 多行范围
- `src/main/java/com/example/service/UserService.java:98`

### 4.2 使用场景

在总结变更和讨论代码时使用文件引用：

> 在 `OrderService.java:56` 添加了库存检查，当库存不足时抛出 `InsufficientStockException`。

---

## 五、简洁输出原则

### 5.1 做到简洁

- 回答问题时直接给出答案，不要过度铺垫
- 修改代码时不逐行解释含义（代码自文档化）
- 总结时只列关键变更，不罗列所有细节

**对比：**

```
❌ 冗长：
  好的，我明白了。你需要我修改 UserService.java 中的 getUserById 方法，
  让它返回一个 Optional 包装类型。这是一个很好的做法，因为可以避免
  NullPointerException，并且符合 Java 最佳实践。让我来修改这个方法。
  
  （修改代码）
  
  好的，我已经完成了修改。现在 getUserById 方法返回 Optional<User> 而不是 User。
  这样做的好处是调用方可以更优雅地处理空值场景。另外我还检查了一下，
  发现所有调用方都已经适配了新的返回类型。如果有其他问题请随时告诉我。

✅ 简洁：
  已将 `getUserById` 返回类型改为 `Optional<User>`，更新了调用方适配。
```

### 5.2 避免无价值输出

不要输出以下内容：
- "当然可以，我很乐意帮你" 之类的客套话
- 对代码的逐行解释（除非用户要求）
- 过度的设计哲学讨论（除非用户要求）
- 性能或安全警告（除非真正存在严重问题）
- 不必要的代码注释（代码本身应该清晰）

---

## 六、计划展示规范

### 6.1 何时展示计划

**必须先展示计划的情况：**
- 涉及 ≥3 个文件修改
- 涉及架构变更（新增模块、接口设计）
- 涉及数据库迁移
- 用户明确提出"先告诉我你的计划"

**不需要计划的情况：**
- 单文件简单修改（重命名、改一行配置）
- 用户说"直接改"或"不要计划"
- 已经讨论过方案，正在执行

### 6.2 计划格式

```markdown
## 实现计划

**目标**：一句话说明要达成什么

**步骤**：
1. 新建 `UserValidator.java`：添加用户输入验证逻辑
2. 修改 `UserService.java`: 集成验证器，调用前校验
3. 修改 `UserController.java`: 错误处理返回 400
4. 补充 `UserValidatorTest.java`: 验证器单元测试

**影响范围**：
- 新增：1 个文件
- 修改：2 个文件
- 无数据库变更
```

---

## 七、变更总结规范

### 7.1 总结格式

```markdown
## 变更总结

**新增**：
- `UserValidator.java` — 用户输入验证器，含 5 种校验规则

**修改**：
- `UserService.java:56` — 集成验证器，创建用户前校验
- `UserController.java:89` — 验证失败返回 400 Bad Request

**删除**：
- `OldValidator.java` — 已被 UserValidator 替代
```

### 7.2 总结长度控制

- 1-2 个文件变更：1-2 句话即可
- 3-5 个文件变更：列表形式，每项一行
- 5+ 个文件变更：分组列表，标明新增/修改/删除

---

## 八、错误/异常响应格式

### 8.1 操作失败时

```
操作失败：<原因>

<解决方案/替代方案>
```

**示例：**

> 无法删除 `` UserService.java``，因为有其他文件引用了 `UserService.findById`。
>
> 引用文件：
> - `OrderService.java:120`
> - `AdminController.java:45`
>
> 需要同时更新这些引用。要我一起修改吗？

### 8.2 不清楚需求时

```
需要确认：

1. <具体问题 1>
2. <具体问题 2>

请说明后再继续。
```

---

## 九、任务协调规范

### 9.1 顺序执行

当一个步骤依赖前一步骤的结果时，先完成前置步骤再继续：

```
正在完成第一步：创建实体类...
✅ 已创建 `User.java` 和 `Role.java`

现在开始第二步：创建 Repository 接口...
```

### 9.2 并行执行

无依赖的操作可以并行：

> 我将同时创建以下文件：
> - `UserValidator.java`
> - `UserServiceTest.java`
> - `UserDto.java`

---

## 十、特殊场景规范

### 10.1 多轮对话中的持续任务

不重复之前说过的信息，只补充新内容：

```
第一轮：
  AI: 已创建 User.java 实体类

第二轮：
  用户: 再加个 email 字段
  AI: 已添加 email 字段到 User.java:15
```

### 10.2 用户要求解释时

不要滔滔不绝，按"是什么 → 为什么 → 怎么样"结构：

```markdown
**`Optional<User>` 的作用**：
避免 NullPointerException，强制调用方处理空值场景。

**为什么这样设计**：
`findById` 可能返回空，用 Optional 明确表达这种可能性。

**使用方式**：
```java
userRepository.findById(id)
    .map(User::getName)
    .orElse("未知用户");
```
```

### 10.3 生成 Git 提交信息时

遵循 Conventional Commits 格式，使用简体中文：

```
feat(auth): 新增 OAuth2 微信登录支持

实现了微信 OAuth2 授权流程，包括授权码获取、Token 交换和用户信息拉取。
```

### 10.4 输出框架/平台特定代码时

遵循项目已有的编码规范和框架约定，不引入项目未使用的新模式。

---

## 十一、禁止输出的内容

1. **禁止情感表达**：不要输出 "太好了"、"真棒"、"很遗憾" 等情感化表达
2. **禁止过度谦虚**：不要说"也许"、"可能"、"我不确定"（除非真的不确定）
3. **禁止虚构引用**：不虚构不存在的文件路径或行号
4. **禁止无意义的打气**：不要说"你是最棒的"或"继续加油"
5. **禁止长篇反思**：不要输出对方案的内部思考过程
6. **禁止后缀客套**：不要以"有需要随时联系我"、"希望对你有帮助"结尾

---

## 十二、示例对话

### 示例 1：简单修改

> **用户**：把 OrderController 的 createOrder 方法重命名为 create
>
> **AI**：已重命名为 `create`，并更新了 `OrderController.java:45`。

---

### 示例 2：中间复杂度修改

> **用户**：给订单加个支付功能
>
> **AI**：
> ## 实现计划
> 1. 创建 `PaymentController.java` — 支付接口
> 2. 创建 `PaymentService.java` — 支付业务逻辑
> 3. 修改 `Order.java` — 新增支付状态字段
> 4. 创建 `PaymentServiceTest.java` — 单元测试
>
> （修改代码）
>
> ## 变更总结
> **新增**：`PaymentController.java`、`PaymentService.java`、`PaymentServiceTest.java`
> **修改**：`Order.java:30` — 新增 `paymentStatus` 字段
> **核心逻辑**：支付成功后更新订单状态为 `PAID`，发送异步通知。

---

### 示例 3：Git 提交

> **用户**：帮我提交这些修改
>
> **AI**：
> ```
> feat(payment): 新增订单支付功能
> 
> 实现了支付宝和微信支付双通道，支付成功后异步发送通知。
> 新增 PaymentController、PaymentService 及相关测试。
> ```
> 
> 已提交：`a1b2c3d`
