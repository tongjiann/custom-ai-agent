# AI 编码智能体模板

> 一套面向企业级 Java + Vue 全栈项目的 AI 编码智能体规范模板。
> 定义编码风格、技术选型、项目结构、测试策略和 Git 工作流，让 AI 编码助手产出高质量、一致性的代码。

---

## 这是什么？

本项目的本质是一套**工程规范文件集合**，不是可运行的代码项目。它解决了以下问题：

在企业团队中使用 AI 编码助手（如 OpenCode、Cursor、Claude Code）时，由于 AI 不了解项目约定，产出的代码风格不一致、架构混乱、甚至引入安全漏洞。

本模板提供了一套精心设计的规范体系，包含：

- **主入口规范**（`AGENTS.md`）：智能体角色定义、通用编码规则、输出格式要求
- **子领域规范**（`.ai/` 目录下）：Java 后端、Vue 前端、MyBatis SQL、Liquibase 迁移、API 设计、测试规范等
- **项目结构规范**（`.ai/project.md`）：包组织、命名约定、环境配置、构建部署规范

---

## 覆盖的技术栈

| 类别 | 技术 | 版本 |
|------|------|------|
| **后端框架** | Spring Boot | 3.x |
| **编程语言** | Java | 21（虚拟线程、记录类、模式匹配等） |
| **ORM 框架** | MyBatis / MyBatis-Plus | 3.5+ |
| **数据库迁移** | Liquibase | 4.x |
| **数据库** | 达梦（Dameng） | 8.x |
| **缓存** | Redis | 7.x |
| **消息队列** | RabbitMQ / Kafka | 最新稳定版 |
| **对象映射** | MapStruct | 1.5+ |
| **前端框架** | Vue 3 + Composition API | 3.4+ |
| **前端语言** | TypeScript | 5.x |
| **构建工具** | Vite | 5.x |
| **状态管理** | Pinia | 2.x |
| **HTTP 客户端** | Axios | 1.x |
| **UI 组件库** | Element Plus / Naive UI | — |

---

## 文件结构

```
ai-agent-template/
├── AGENTS.md                    # 智能体主规范（入口文件）
├── README.md                    # 本文件，项目说明
└── .ai/                         # 子规范目录
    ├── project.md               # 项目结构与环境配置规范
    ├── backend-java.md          # Java 后端编码规范
    ├── frontend-vue.md          # Vue 3 + TypeScript 前端规范
    ├── liquibase.md             # Liquibase 数据库迁移规范
    ├── mybatis-sql.md           # MyBatis 与 SQL 编写规范
    ├── api-design.md            # RESTful API 设计规范
    ├── testing.md               # 测试规范
    └── git-commit.md            # Git 提交信息规范
```

### 文件说明

| 文件 | 内容概要 |
|------|----------|
| `AGENTS.md` | 智能体的角色定义、通用编码规则、子规范索引、输出格式要求、质量检查清单 |
| `.ai/project.md` | 项目结构约定、包名规范、模块划分、多环境配置、构建部署流程、版本要求 |
| `.ai/backend-java.md` | Java 类结构、分层职责、异常处理、日志规范、虚拟线程使用、配置管理 |
| `.ai/frontend-vue.md` | 组件设计原则、Composition API 使用、TypeScript 类型定义、状态管理、路由设计 |
| `.ai/liquibase.md` | 变更集命名、SQL 格式、回滚策略、版本管理、与达梦数据库兼容性注意事项 |
| `.ai/mybatis-sql.md` | SQL 编写规范、索引设计、分页查询、批量操作、达梦数据库特有语法 |
| `.ai/api-design.md` | RESTful URL 设计、HTTP 方法使用、响应格式统一、分页标准、错误码定义 |
| `.ai/testing.md` | 测试分层策略、单元测试写法、H2 内存数据库使用、Mock 规范、覆盖率要求 |
| `.ai/git-commit.md` | 提交信息格式、分支命名规范、代码审查流程 |

---

## 如何使用

### 方式一：作为新项目的模板

1. **克隆或复制模板文件**到新项目的根目录：

```bash
git clone https://your-repo/ai-agent-template.git
cp -r ai-agent-template/AGENTS.md ./your-project/
cp -r ai-agent-template/.ai/ ./your-project/.ai/
```

2. **根据项目实际情况调整** `.ai/project.md` 中的项目名称、包名、模块定义等。

3. **删除不需要的子规范**，只保留项目实际使用的部分。

4. **补充项目特有的规则**到相应文件中。

### 方式二：在 AI 编码工具中配置

#### OpenCode

在项目根目录放置 `AGENTS.md` 和 `.ai/` 目录，OpenCode 会自动识别。在对话中通过 `@` 引用加载：

```
根据 @.ai/backend-java.md 规范，帮我实现用户管理模块
```

也可以通过 OpenCode 的 `AGENTS.md` 配置文件，注册自定义的智能体指令：

> 详细配置方式参考 .opencode 目录下的文件。

#### Cursor

1. 在项目根目录创建 `.cursorrules` 文件，引用本模板的核心规则：

```
# Cursor Rules - 基于 AI 编码智能体模板

## 角色
你是一名资深全栈工程师，精通 Java 21、Spring Boot 3、Vue 3 和达梦数据库。

## 编码规范
请遵循以下项目规范文件：
- .ai/backend-java.md
- .ai/frontend-vue.md
- .ai/mybatis-sql.md
- .ai/api-design.md
```

2. 在 Cursor 设置中启用 Project Rules。

#### Claude Code (Anthropic)

1. 使用 `.claude/commands/` 目录定义自定义指令：

```markdown
<!-- .claude/commands/code-review.md -->
按照 AGENTS.md 中的规范审查以下代码，指出不符合规范的地方并给出修改建议。
```

2. 在项目根目录的 `CLAUDE.md` 中引用本模板：

```markdown
# Claude 项目上下文

本项目遵循以下规范文件，请在编码时严格遵守：
- AGENTS.md
- .ai/project.md
- .ai/backend-java.md
```

#### GitHub Copilot

1. 在 VSCode 的 `.github/copilot-instructions.md` 中编写全局指令，引用本模板的核心规则：

```markdown
<!-- .github/copilot-instructions.md -->
你是一名资深全栈工程师。编码时请遵守以下规范：
- Java 代码遵循 Spring Boot 3 最佳实践
- 使用 Java 21 特性（虚拟线程、记录类、密封类）
- MyBatis-Plus 进行数据库访问，禁止拼接 SQL
- Vue 3 Composition API 编写前端组件
- 达梦数据库 SQL 语法兼容
```

2. 对于文件和代码块级别的指令，使用 Copilot 的 `// @copilot` 注释。

---

## 快速上手

### 前置条件

- Java 21+
- Maven 3.9+
- Node.js 20+ / pnpm 9+
- 达梦数据库 8.x（或使用 H2 进行本地开发测试）
- Git

### 初始化新项目（推荐）

按照以下步骤创建一个基于本规范模板的全新项目：

```bash
# 1. 创建项目目录
mkdir my-project && cd my-project

# 2. 复制模板文件
cp -r /path/to/ai-agent-template/AGENTS.md .
cp -r /path/to/ai-agent-template/.ai/ .
cp /path/to/ai-agent-template/README.md .

# 3. 修改项目信息
# 编辑 .ai/project.md，将示例项目名、包名替换为实际值

# 4. 初始化 Git
git init
git add AGENTS.md .ai/ README.md
git commit -m "chore: 初始化 AI 编码规范模板"

# 5. 创建后端项目
# 使用 Spring Initializr 或 Maven Archetype 创建 Spring Boot 3 项目
# 创建后按照 .ai/backend-java.md 组织代码

# 6. 创建前端项目
pnpm create vite my-project-frontend --template vue-ts
```

### 在已有项目中集成

```bash
# 假设已有项目目录为 existing-project/

cd existing-project/

# 复制规范文件
cp /path/to/ai-agent-template/AGENTS.md .
mkdir -p .ai
cp -r /path/to/ai-agent-template/.ai/* .ai/

# 如果有 CI/CD 流程，将规范检查加入构建步骤
# 例如在 GitHub Actions 中添加规范文档校验步骤
```

---

## 规范体系设计理念

### 层级化加载

规范文件按**通用 → 领域 → 项目**三层结构组织：

```
AGENTS.md （通用规则，始终加载）
  ├── .ai/project.md （项目级约定，始终加载）
  ├── .ai/backend-java.md （后端任务时加载）
  ├── .ai/frontend-vue.md （前端任务时加载）
  ├── .ai/mybatis-sql.md （数据库任务时加载）
  ├── .ai/liquibase.md （迁移任务时加载）
  ├── .ai/api-design.md （接口设计时加载）
  ├── .ai/testing.md （测试任务时加载）
  └── .ai/git-commit.md （提交时加载）
```

- **始终加载**：通用规则和项目约定，是所有操作的基线。
- **按需加载**：领域规范只在相关任务上下文时加载，避免 Token 浪费。

### 规范优先于惯例

当 AI 助手的"常识"与项目规范冲突时，**项目规范优先**。例如：

- AI 可能默认使用 JPA，但本规范要求使用 MyBatis-Plus。
- AI 可能默认使用 MySQL 语法，但本规范要求兼容达梦数据库。

---

## 贡献指南

### 添加新的子规范

1. 在 `.ai/` 目录下创建新的 `.md` 文件。
2. 在 `AGENTS.md` 的"子规范文件清单"表中添加新条目，注明适用场景和加载时机。
3. 在本文档的"文件说明"表中添加对应条目。
4. 保持与其他规范文件一致的格式和风格。

### 修改现有规范

1. 先在团队内讨论修改方案。
2. 修改后更新对应文件的版本历史。
3. 通知所有团队成员同步更新。

### 版本管理

- 规范文件使用语义化版本号（Semantic Versioning）。
- 主规范 `AGENTS.md` 的版本号代表整体规范体系的版本。
- 每次重要变更需记录在版本历史表中。

---

## 常见问题

### Q: 这套规范适用于纯后端或纯前端项目吗？

**A**：适用。如果项目只有后端，删除 `.ai/frontend-vue.md` 和前端相关的规范条目即可。规范体系设计为模块化，可自由裁剪。

### Q: 达梦数据库和 MySQL 的差异大吗？

**A**：在标准 SQL 层面差异不大，但在函数名（如 `GROUP_CONCAT` → `WM_CONCAT`）、分页语法（达梦使用 `LIMIT ? OFFSET ?` 或 `ROWNUM`）、自增主键策略等方面有差异。`.ai/mybatis-sql.md` 覆盖了这些差异。

### Q: 如何验证 AI 是否遵守了规范？

**A**：建议在 Code Review 环节中对照检查清单逐项审查。也可以在 CI/CD 中集成 Checkstyle、ESLint 等静态分析工具辅助检查。

### Q: 可以用于非 Java/Vue 项目吗？

**A**：`AGENTS.md` 中的通用规则和 `project.md` 中的环境配置规范与语言无关，可以直接使用。但 `backend-java.md`、`frontend-vue.md` 等技术栈特定规范需要重写。

---

## 许可证

MIT License

---

## 版本历史

| 版本 | 日期 | 变更说明 |
|------|------|----------|
| 1.0.0 | 2026-07 | 初始版本，覆盖 Java/Spring Boot/Vue/MyBatis/Liquibase/达梦数据库 |
