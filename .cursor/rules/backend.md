# 后端编码规范

> 适用场景：编写或修改 Java 代码时自动生效。
> 完整规范参见：`.ai/backend/architecture.md`

---

## 技术栈

- Spring Boot 3.x
- Java 21（虚拟线程、记录模式、密封类）
- MyBatis / MyBatis-Plus 3.5+
- 达梦数据库 8.x
- Liquibase 4.x
- Redis 7.x
- Maven 构建

---

## 项目分层

```
src/main/java/com/example/project/
├── controller/       # 控制器：接收请求、参数校验、返回响应
├── service/          # 服务接口
│   └── impl/         # 服务实现
├── mapper/           # MyBatis Mapper 接口
├── model/
│   ├── entity/       # 数据库实体
│   ├── dto/          # 数据传输对象
│   ├── vo/           # 视图对象
│   └── query/        # 查询参数对象
├── config/           # 配置类
├── common/           # 公共工具、异常定义、常量
└── enums/            # 枚举类

src/main/resources/
├── mapper/           # MyBatis XML 映射文件
├── db/changelog/     # Liquibase 变更集
└── application*.yml  # 配置文件
```

---

## 编码规则

### Controller 层

- 使用 `@RestController` + `@RequestMapping`
- 参数校验使用 `@Valid` + Jakarta Validation 注解
- 统一使用项目定义的响应体包装类，不直接返回裸对象
- RESTful URL 设计：资源名用复数、层级不超过 3 层

### Service 层

- 接口 + 实现类分离
- 实现类使用 `@Service` 注解
- 使用构造器注入依赖，避免 `@Autowired` 字段注入
- 事务方法使用 `@Transactional(rollbackFor = Exception.class)`
- 复杂业务逻辑拆分为多个私有方法

### Mapper 层

- 接口使用 `@Mapper` 注解
- 简单 CRUD 使用 MyBatis-Plus BaseMapper
- 复杂查询使用 XML Mapper
- 参数超过 3 个时封装为 Query 对象
- 返回类型明确的 VO/DTO，避免直接返回实体

### Entity / Model

- 实体使用 Lombok：`@Data`、`@TableName`
- 主键策略：雪花算法或自增
- 日期字段使用 `LocalDateTime`
- 逻辑删除使用 `@TableLogic`
- 自动填充使用 `@TableField(fill = ...)`

### 异常处理

- 使用项目统一的异常类和全局异常处理器
- 业务异常使用自定义 `BusinessException`
- 异常信息包含足够上下文（操作对象、参数值等）
- 禁止空 catch 块

### 日志

- 使用 `@Slf4j` 注解
- 关键操作记录 info 级别
- 异常记录 error 级别并包含堆栈
- 调试信息记录 debug 级别

---

## 禁止事项

- 禁止使用 `java.util.Date`，统一使用 `java.time.*`
- 禁止字段注入（`@Autowired` 写在字段上）
- 禁止 `System.out.println` 调试
- 禁止硬编码配置值（使用 `@Value` 或 `@ConfigurationProperties`）
- 禁止在循环中调用数据库或远程服务
- 禁止在 Mapper XML 中拼接动态 SQL 时使用 `${}`（应使用 `#{}`）

---

## 测试要求

- Service 层核心方法必须有单元测试
- 使用 JUnit 5 + Mockito
- 测试类命名：`{ClassName}Test`
- 测试使用 H2 内存数据库
