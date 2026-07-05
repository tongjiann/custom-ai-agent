# 项目结构与环境配置规范

> 本文档定义项目的整体结构、模块划分、命名约定、多环境配置策略以及构建和部署的规范。
> 适用于所有基于本模板新建的项目。项目接入时需根据实际情况调整具体值。

---

## 规范标识

- **规范版本**：1.0.0
- **最后更新**：2026-07
- **适用范围**：所有 Java 21 + Spring Boot 3 + Vue 3 项目
- **前置规范**：[AGENTS.md](../AGENTS.md)

---

## 项目结构约定

### 顶级目录结构

```
{project-name}/
├── {project-name}-backend/          # 后端 Maven 项目（单模块或聚合父模块）
│   ├── pom.xml                      # Maven 父 POM（聚合模块时）
│   ├── {project-name}-common/       # 公共模块：常量、工具类、异常定义
│   ├── {project-name}-api/          # API 模块：Controller、DTO、VO（供前端消费）
│   ├── {project-name}-service/      # 服务模块：Service 层、Mapper、业务逻辑
│   ├── {project-name}-dao/          # 数据访问模块（可选独立）：实体、Mapper
│   └── {project-name}-starter/      # 启动模块：Spring Boot 启动类、配置文件
├── {project-name}-frontend/         # 前端 Vite + Vue 3 项目
│   ├── package.json
│   ├── vite.config.ts
│   └── src/
├── docs/                            # 项目文档
│   ├── api/                         # API 接口文档
│   ├── database/                    # 数据库设计文档、ER 图
│   └── architecture/                # 架构设计文档
├── scripts/                         # 构建、部署、数据库初始化等运维脚本
├── .gitignore
├── AGENTS.md                        # AI 编码智能体主规范
├── README.md                        # 项目说明
└── .ai/                             # AI 规范文件目录
```

### 单模块 vs 多模块

| 项目规模 | 推荐结构 | 说明 |
|----------|----------|------|
| 小型项目（< 20 个数据表） | 单模块 Maven 项目 | 代码量小，过度拆分反而增加复杂度 |
| 中型项目（20-80 个数据表） | 双模块（starter + 业务模块） | 启动类和配置分离，方便模块化测试 |
| 大型项目（> 80 个数据表） | 多模块聚合 | 按领域（common/api/service/dao）拆分 |
| 微服务项目 | 每个服务独立工程 | 共享的公共代码抽取为独立依赖 |

**推荐默认选择**：双模块结构，是一个良好平衡点。

### 双模块结构示例

```
project/
├── project-starter/                 # 启动模块
│   ├── pom.xml
│   └── src/main/java/com/example/project/
│       └── ProjectApplication.java  # @SpringBootApplication 启动类
│
└── project-module/                  # 业务模块
    ├── pom.xml
    └── src/main/java/com/example/project/
        ├── controller/
        │   └── UserController.java
        ├── service/
        │   ├── UserService.java     # 接口
        │   └── impl/
        │       └── UserServiceImpl.java
        ├── mapper/
        │   └── UserMapper.java
        ├── model/
        │   ├── entity/
        │   │   └── User.java
        │   ├── dto/
        │   │   └── UserCreateDTO.java
        │   ├── vo/
        │   │   └── UserVO.java
        │   └── query/
        │       └── UserPageQuery.java
        ├── config/
        │   └── MyBatisPlusConfig.java
        ├── common/
        │   ├── exception/
        │   │   ├── BusinessException.java
        │   │   └── GlobalExceptionHandler.java
        │   ├── constant/
        │   │   └── Constants.java
        │   └── result/
        │       └── R.java           # 统一响应体
        └── enums/
            └── UserStatusEnum.java
```

---

## 命名约定

### 项目与模块命名

| 元素 | 命名规则 | 示例 |
|------|----------|------|
| 项目代号 | 小写字母 + 连字符，英文词 | `customer-management`、`order-center` |
| Maven groupId | 反向域名格式 | `com.example.customer` |
| Maven artifactId | 项目代号 + 模块后缀 | `customer-management-starter`、`customer-management-module` |
| 前端工程目录 | 项目代号 + `-frontend` | `customer-management-frontend` |

### Java 包命名

包路径遵循以下约定：

```
com.{company}.{project}.{module}.{layer}
```

**示例**：

```java
package com.example.customer.controller;       // 控制器层
package com.example.customer.service.impl;     // 服务实现层
package com.example.customer.mapper;           // MyBatis Mapper
package com.example.customer.model.entity;     // 实体类
package com.example.customer.model.dto;        // 数据传输对象
package com.example.customer.model.vo;         // 视图对象
package com.example.customer.model.query;      // 查询参数对象
package com.example.customer.config;           // Spring 配置类
package com.example.customer.common.exception; // 异常定义
package com.example.customer.common.constant;  // 常量定义
package com.example.customer.enums;            // 枚举类
```

### Java 类命名

| 类型 | 命名规则 | 示例 |
|------|----------|------|
| Controller | `{Entity}Controller` | `UserController`、`OrderController` |
| Service 接口 | `{Entity}Service` | `UserService`、`OrderService` |
| Service 实现 | `{Entity}ServiceImpl` | `UserServiceImpl`、`OrderServiceImpl` |
| Mapper 接口 | `{Entity}Mapper` | `UserMapper`、`OrderMapper` |
| 实体类 | 表名转帕斯卡命名 | `User`、`UserRole`、`OrderDetail` |
| DTO | `{Entity}{Action}DTO` | `UserCreateDTO`、`OrderUpdateDTO` |
| VO | `{Entity}VO` 或 `{Entity}{Context}VO` | `UserVO`、`UserListVO` |
| Query | `{Entity}{Param}Query` | `UserPageQuery`、`OrderStatQuery` |
| 枚举 | `{Entity}{Property}Enum` | `UserStatusEnum`、`OrderTypeEnum` |
| 配置类 | `{Technology}Config` | `MyBatisPlusConfig`、`RedisConfig` |
| 异常类 | `{Context}Exception` | `BusinessException`、`AuthException` |
| 常量类 | `{Domain}Constants` | `CacheConstants`、`RegexConstants` |
| 工具类 | `{Domain}Utils` | `DateUtils`、`StringUtils`（避免与 Apache 或 HuTool 重名） |

### 数据库表命名

| 元素 | 命名规则 | 示例 |
|------|----------|------|
| 表名 | `t_` 前缀 + 蛇形命名 | `t_user`、`t_order_detail`、`t_sys_config` |
| 关联表 | `t_{entity1}_{entity2}_rel` | `t_user_role_rel` |
| 主键列 | `id`（单表）或 `{entity}_id` | `id`、`user_id` |
| 外键列 | `{referenced_entity}_id` | `role_id`、`dept_id` |
| 创建时间 | `create_time` | DATETIME / TIMESTAMP |
| 更新时间 | `update_time` | DATETIME / TIMESTAMP |
| 逻辑删除 | `is_deleted` | TINYINT，0=未删除，1=已删除 |
| 版本号 | `version` | INT，乐观锁版本号 |
| 索引 | `idx_{table}_{column}` | `idx_t_user_username` |
| 唯一索引 | `uk_{table}_{column}` | `uk_t_user_email` |

### 前端文件命名

| 类型 | 命名规则 | 示例 |
|------|----------|------|
| 页面组件 | 帕斯卡命名 | `UserList.vue`、`UserDetail.vue` |
| 公共组件 | `App` 或 `Base` 前缀 | `AppTable.vue`、`BaseDialog.vue` |
| 组合式函数 | `use` 前缀 + 驼峰 | `useUserList.ts`、`usePermission.ts` |
| API 模块 | `{entity}Api.ts` | `userApi.ts`、`orderApi.ts` |
| 类型定义 | `{domain}.d.ts` 或 `types/{entity}.ts` | `user.ts`、`common.d.ts` |
| Store | `use{Entity}Store.ts` | `useUserStore.ts`、`useAppStore.ts` |
| 工具函数 | 驼峰命名 | `formatDate.ts`、`validatePhone.ts` |

---

## 环境配置

### 多环境策略

项目必须支持以下四种环境，使用 Spring Profile 进行区分：

| 环境 | Profile | 说明 | 数据库 | 日志级别 |
|------|---------|------|--------|----------|
| 本地开发 | `local` | 开发者本地环境 | H2 内存库 / 本地达梦 | DEBUG |
| 开发联调 | `dev` | 开发服务器，团队共享 | 开发达梦数据库 | DEBUG |
| 测试环境 | `test` | QA 测试环境 | 测试达梦数据库 | INFO |
| 生产环境 | `prod` | 线上正式环境 | 生产达梦数据库 | WARN |

### 配置文件组织

```
src/main/resources/
├── application.yml                    # 公共配置（所有环境共享）
├── application-local.yml              # 本地开发环境
├── application-dev.yml                # 开发联调环境
├── application-test.yml               # 测试环境
├── application-prod.yml               # 生产环境
├── bootstrap.yml                      # Spring Cloud 引导配置（微服务时使用）
├── logback-spring.xml                 # 日志配置
└── mapper/                            # MyBatis XML 映射文件
```

### application.yml 公共配置示例

```yaml
spring:
  application:
    name: customer-management
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:local}
  jackson:
    date-format: yyyy-MM-dd HH:mm:ss
    time-zone: GMT+8
    serialization:
      write-dates-as-timestamps: false
  mvc:
    throw-exception-if-no-handler-found: true

server:
  port: ${SERVER_PORT:8080}
  servlet:
    context-path: /api

mybatis-plus:
  mapper-locations: classpath*:/mapper/**/*.xml
  type-aliases-package: com.example.project.model.entity
  global-config:
    db-config:
      id-type: auto
      logic-delete-field: isDeleted
      logic-delete-value: 1
      logic-not-delete-value: 0
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.slf4j.Slf4jImpl

logging:
  level:
    root: INFO
    com.example.project: DEBUG
```

### application-local.yml 开发环境配置示例

```yaml
spring:
  datasource:
    driver-class-name: dm.jdbc.driver.DmDriver
    url: jdbc:dm://localhost:5236/CUSTOMER_DEV
    username: customer_dev
    password: ${DB_PASSWORD:}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      idle-timeout: 300000
  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog-master.yaml
  redis:
    host: localhost
    port: 6379
    database: 0
    timeout: 3000ms

# 达梦数据库模式（Schema）配置
dameng:
  schema: CUSTOMER_DEV
```

### application-prod.yml 生产环境配置示例

```yaml
spring:
  datasource:
    driver-class-name: dm.jdbc.driver.DmDriver
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 50
      minimum-idle: 10
      idle-timeout: 600000
      max-lifetime: 1800000
      connection-timeout: 30000
      validation-timeout: 5000
  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog-master.yaml

logging:
  level:
    root: WARN
    com.example.project: INFO
  file:
    path: /var/log/customer-management
    name: ${logging.file.path}/application.log

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: when-authorized
```

### 环境变量的安全管理

生产环境敏感配置必须使用环境变量或配置中心管理，禁止写入配置文件：

| 配置项 | 环境变量名 | 示例 |
|--------|-----------|------|
| 数据库密码 | `DB_PASSWORD` | — |
| Redis 密码 | `REDIS_PASSWORD` | — |
| JWT 密钥 | `JWT_SECRET` | — |
| AK/SK | `OSS_ACCESS_KEY` / `OSS_SECRET_KEY` | — |
| 加密密钥 | `ENCRYPTION_KEY` | — |

---

## 构建规范

### Maven 配置

**POM 依赖版本管理**：使用 `<dependencyManagement>` 集中管理版本号。

```xml
<properties>
    <java.version>21</java.version>
    <spring-boot.version>3.3.3</spring-boot.version>
    <mybatis-plus.version>3.5.7</mybatis-plus.version>
    <mapstruct.version>1.5.5.Final</mapstruct.version>
    <lombok.version>1.18.34</lombok.version>
    <dameng.version>8.1.3.140</dameng.version>
    <hutool.version>5.8.29</hutool.version>
    <maven-compiler-plugin.version>3.13.0</maven-compiler-plugin.version>
</properties>
```

**编译插件配置**（Java 21 + Lombok + MapStruct）：

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <configuration>
                <excludes>
                    <exclude>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                    </exclude>
                </excludes>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### 前端构建

**pnpm 和 Node 版本约束**（`package.json`）：

```json
{
  "packageManager": "pnpm@9.12.0",
  "engines": {
    "node": ">=20.0.0",
    "pnpm": ">=9.0.0"
  }
}
```

**Scripts 约定**：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vue-tsc --noEmit && vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext .vue,.js,.ts,.jsx,.tsx --fix",
    "format": "prettier --write src/",
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

### CI/CD 构建流程

典型的 CI/CD 流水线阶段：

```
代码检出 → 代码检查 → 编译构建 → 单元测试 → 镜像打包 → 部署
```

**Maven 构建命令**：

```bash
# 本地开发跳过测试（快速构建）
mvn clean package -DskipTests

# 完整构建
mvn clean verify

# 指定环境打包
mvn clean package -Pprod -DskipTests

# 运行所有测试
mvn test

# 运行指定模块测试
mvn test -pl {project-name}-module
```

**前端构建命令**：

```bash
# 安装依赖
pnpm install

# 开发模式
pnpm dev

# 生产构建
pnpm build

# 代码检查
pnpm lint

# 运行测试
pnpm test
```

---

## 部署规范

### 部署方式

| 部署方式 | 适用环境 | 说明 |
|----------|----------|------|
| 直接运行 JAR | 本地开发 | `java -jar xxx.jar` |
| Docker 容器 | 测试 / 生产 | Dockerfile + Docker Compose |
| Kubernetes | 生产（大规模） | Helm Chart 部署 |

### Dockerfile 规范

```dockerfile
# 多阶段构建
FROM eclipse-temurin:21-jre-alpine AS runtime

# 设置时区和语言
ENV TZ=Asia/Shanghai
ENV LANG=zh_CN.UTF-8

# 创建应用目录
RUN mkdir -p /opt/app && addgroup --system app && adduser --system --group app
WORKDIR /opt/app

# 复制 JAR
COPY target/*.jar app.jar

# 暴露端口
EXPOSE 8080

# 用户和启动
USER app:app
ENTRYPOINT ["java", \
    "-XX:+UseZGC", \
    "-XX:MaxRAMPercentage=75.0", \
    "-Djava.security.egd=file:/dev/./urandom", \
    "-jar", "app.jar"]
```

### 健康检查

所有服务必须暴露健康检查端点：

```
GET /api/actuator/health
```

响应示例：

```json
{
  "status": "UP",
  "components": {
    "db": {"status": "UP"},
    "redis": {"status": "UP"},
    "diskSpace": {"status": "UP"}
  }
}
```

---

## 技术版本要求

### 核心依赖版本矩阵

| 依赖 | 最低版本 | 推荐版本 | 备注 |
|------|----------|----------|------|
| JDK | 21 | 21 LTS | 禁止使用更旧版本 |
| Spring Boot | 3.2.0 | 3.3.x | 3.x 最低支持 JDK 17 |
| Spring Cloud | 2023.0.x | 2023.0.x | 与 Spring Boot 3.2/3.3 配套 |
| MyBatis-Plus | 3.5.5 | 3.5.7 | 3.5.x 正式支持 Spring Boot 3 |
| MyBatis | 3.5.13 | 3.5.16 | — |
| Liquibase | 4.24.0 | 4.29.x | 达梦需使用 XML 或 YAML 格式 |
| 达梦 JDBC 驱动 | 8.1.3.140 | 最新稳定版 | 版本号格式：DM{major}.{minor}.{patch}.{build} |
| HikariCP | — | — | Spring Boot 默认连接池，无需手动引入 |
| MapStruct | 1.5.5 | 1.6.x | 配合 Lombok 使用需注意注解处理顺序 |
| Lombok | 1.18.30 | 1.18.34 | — |
| Hutool | 5.8.x | 5.8.29 | 6.x 版 JDK 要求较高 |
| Vue | 3.4.0 | 3.5.x | — |
| TypeScript | 5.2.0 | 5.6.x | — |
| Vite | 5.0.0 | 5.4.x | — |
| Pinia | 2.1.0 | 2.2.x | — |
| Axios | 1.6.0 | 1.7.x | — |
| Node.js | 20.x | 20 LTS / 22 | — |
| pnpm | 9.0.0 | 9.x | — |

### JDK 版本管理

推荐使用 SDKMAN 或 jabba 管理 JDK 版本：

```bash
# SDKMAN 安装
curl -s "https://get.sdkman.io" | bash
sdk install java 21.0.4-tem
sdk default java 21.0.4-tem
```

### 达梦数据库驱动安装

达梦 JDBC 驱动不在 Maven 中央仓库，需手动安装到本地仓库：

```bash
# 安装达梦 JDBC 驱动到本地 Maven 仓库
mvn install:install-file \
  -Dfile=DmJdbcDriver18.jar \
  -DgroupId=com.dameng \
  -DartifactId=DmJdbcDriver18 \
  -Dversion=8.1.3.140 \
  -Dpackaging=jar
```

或在项目根目录创建 `lib/` 目录，通过 POM 的 `system` scope 引用：

```xml
<dependency>
    <groupId>com.dameng</groupId>
    <artifactId>DmJdbcDriver18</artifactId>
    <version>8.1.3.140</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/lib/DmJdbcDriver18.jar</systemPath>
</dependency>
```

**推荐**：搭建私有 Maven 仓库（如 Nexus），将达梦驱动上传到私有仓库统一管理。

---

## 依赖管理规范

### 版本冲突处理

1. 使用 `mvn dependency:tree` 检查依赖树，定位冲突。
2. 在父 POM 的 `<dependencyManagement>` 中统一声明版本。
3. 使用 `<exclusions>` 排除传递依赖中的冲突版本。
4. 禁止在模块 POM 中重复声明版本号（应继承父 POM）。

### 禁止使用的依赖

| 依赖 | 原因 | 替代方案 |
|------|------|----------|
| `commons-logging` | 与 SLF4J 冲突 | 使用 `jcl-over-slf4j` |
| `log4j 1.x` | 已停止维护，有安全漏洞 | Logback 或 Log4j 2 |
| `fastjson` | 安全漏洞多 | Jackson（Spring Boot 默认） |
| `hibernate-validator`（单独引入） | Spring Boot 已包含 | 使用 `spring-boot-starter-validation` |

---

## Lombok 使用规范

### 推荐使用的注解

| 注解 | 用途 | 示例 |
|------|------|------|
| `@Data` | 实体、DTO、VO 等数据类 | 包含 `@Getter` `@Setter` `@ToString` `@EqualsAndHashCode` `@RequiredArgsConstructor` |
| `@Builder` | 复杂对象的构建 | 配合 `@AllArgsConstructor` 使用 |
| `@Slf4j` | 日志 | `log.info("user: {}", user)` |
| `@RequiredArgsConstructor` | 构造器注入 | Spring 管理的 Bean |
| `@NoArgsConstructor` / `@AllArgsConstructor` | 无参/全参构造器 | 配合 MyBatis 或 JSON 反序列化 |

### 禁止使用

- `@SneakyThrows`：隐藏受检异常，降低代码可读性和异常处理可见性
- `@Cleanup`：建议使用 try-with-resources（Java 7+ 标准）
- `@Synchronized`：要求开发者理解锁对象语义，易误用
- `val` / `var`：Java 21 推荐使用 `var` 关键字

---

## Git 工作流

### 分支策略

```
main (生产分支)
  └── develop (开发主线)
        ├── feature/xxx (功能开发)
        ├── bugfix/xxx (缺陷修复)
        ├── hotfix/xxx (紧急修复，从 main 拉取)
        └── release/x.y.z (发布分支)
```

### 分支命名规范

| 分支类型 | 命名格式 | 示例 |
|----------|----------|------|
| 功能分支 | `feature/{简述}` | `feature/user-login`、`feature/order-export` |
| 修复分支 | `bugfix/{简述}` | `bugfix/login-redirect-error` |
| 紧急修复 | `hotfix/{简述}` | `hotfix/sql-injection` |
| 发布分支 | `release/{版本号}` | `release/1.2.0` |

### 提交信息请参考

[`.ai/git-commit.md`](git-commit.md)

---

## 代码审查检查清单

### 后端代码审查

- [ ] 数据库操作是否使用参数化查询，避免 SQL 注入
- [ ] 敏感信息（密码、密钥）是否通过配置文件或环境变量注入
- [ ] 事务边界是否正确（`@Transactional` 使用是否合理）
- [ ] 异常处理是否恰当（是否有未处理的空指针、是否泄露敏感信息）
- [ ] 多线程环境下的线程安全性
- [ ] 数据库索引是否合理（新表是否有必要索引）
- [ ] 是否避免了 N+1 查询问题
- [ ] 大集合操作是否使用分页
- [ ] 日志级别是否恰当，是否包含敏感信息

### 前端代码审查

- [ ] 用户输入是否经过前端校验
- [ ] XSS 防护是否到位（v-html 使用是否安全）
- [ ] 敏感数据是否在前端存储（Token 存储在 httpOnly cookie）
- [ ] 大列表是否使用虚拟滚动
- [ ] 组件拆分是否合理（单一职责）
- [ ] TypeScript 类型定义是否完整
- [ ] API 请求是否处理了 loading/error/empty 状态

### 数据库变更审查

- [ ] Liquibase 变更集 ID 是否唯一
- [ ] 是否有对应回滚方案
- [ ] 表变更是否兼容现有代码
- [ ] 字段长度限制是否合理
- [ ] 默认值是否设置
- [ ] 非空约束是否正确

---

## 版本历史

| 版本 | 日期 | 变更说明 |
|------|------|----------|
| 1.0.0 | 2026-07 | 初始版本，定义项目结构、命名规范、环境配置、构建部署及版本要求 |
