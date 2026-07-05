# Git 工作流规范

## 一、分支命名规范

### 1.1 分支类型前缀

| 前缀 | 用途 | 示例 |
|------|------|------|
| `feature/` | 新功能开发 | `feature/user-login` |
| `bugfix/` | 缺陷修复 | `bugfix/login-500-error` |
| `hotfix/` | 紧急线上修复 | `hotfix/sql-injection-patch` |
| `release/` | 发布分支 | `release/v2.3.0` |
| `refactor/` | 代码重构 | `refactor/user-service-cleanup` |
| `chore/` | 构建/依赖/工具 | `chore/upgrade-spring-boot-3.4` |
| `docs/` | 文档更新 | `docs/api-guide-update` |
| `test/` | 测试补充 | `test/add-integration-tests` |

### 1.2 分支命名规则

```
前缀/简短描述--JIRA编号（如有）
```

**正确示例：**

```bash
feature/user-oauth2-login--ABC-1234
bugfix/null-pointer-in-order-service--ABC-1235
hotfix/critical-memory-leak--ABC-1236
release/v2.4.0
refactor/extract-payment-module--ABC-1237
```

**错误示例：**

```bash
# 禁止：无意义名称
feature/mybranch
bugfix/fix-stuff

# 禁止：使用下划线
feature/user_login

# 禁止：全大写
FEATURE/USER-LOGIN

# 禁止：过长描述
feature/add-a-new-user-login-feature-with-oauth2-and-saml-support-for-enterprise-customers
```

---

## 二、提交信息格式（中文规范 + Conventional Commits）

### 2.1 基本结构

```
<类型>(<范围>): <简短描述>

<详细描述>
<关联 Issue 编号>
```

### 2.2 提交类型

| 类型 | 含义 |
|------|------|
| `feat` | 新功能 |
| `fix` | 缺陷修复 |
| `docs` | 文档变更 |
| `style` | 代码格式（不影响运行） |
| `refactor` | 重构（非修复也非功能） |
| `perf` | 性能优化 |
| `test` | 测试相关 |
| `chore` | 构建/工具/依赖 |
| `revert` | 回滚提交 |
| `ci` | CI/CD 变更 |

### 2.3 范围说明

常用范围：`auth`、`user`、`order`、`payment`、`api`、`db`、`ui`、`config`、`security`、`build`

### 2.4 提交信息示例

**简单提交（无详细描述）：**

```
feat(auth): 新增 OAuth2 微信登录支持

feat(order): 新增订单批量导出 CSV 功能

fix(payment): 修复支付宝回调验签失败问题

fix(ui): 修复移动端导航栏溢出问题

perf(user): 优化用户列表查询，添加索引

refactor(order): 提取订单状态机为独立模块

test(order): 补充订单取消流程集成测试

chore(deps): 升级 Spring Boot 至 3.4.1

docs(api): 补充支付接口文档示例
```

**详细提交（含说明和关联 Issue）：**

```
fix(payment): 修复并发退款导致金额重复扣减

问题：
当两个退款请求同时处理时，乐观锁版本号更新存在竞态条件，
导致同一笔订单的退款金额被重复扣减。

根因：
PaymentService.refund() 方法中，先查回执再更新的两步操作
未使用数据库行级锁保护，高并发下出现丢失更新。

修复：
- 将退款更新操作改为 UPDATE ... WHERE version = ? 的乐观锁模式
- 添加重试机制，版本冲突时最多重试 3 次
- 补充并发退款场景的集成测试

关联 Issue: ABC-2345
```

---

## 三、分支工作流（基于 Trunk-Based Development）

### 3.1 日常工作流

```
main
  │
  ├── feature/user-login--ABC-1001
  │     ├── 开发 commit 1
  │     ├── 开发 commit 2
  │     └── 开发 commit 3
  │           │
  │           └── 创建 Pull Request → 代码审查 → 合并到 main
  │
  ├── bugfix/order-null-pointer--ABC-1002
  │     ├── 修复 commit 1
  │     └── 创建 Pull Request → 代码审查 → 合并到 main
```

### 3.2 标准操作流程

```bash
# 1. 从 main 创建分支（始终保持 main 最新）
git checkout main
git pull origin main
git checkout -b feature/user-oauth2--ABC-1001

# 2. 日常开发（小步提交）
git add src/main/java/com/example/auth/OAuth2Service.java
git commit -m "feat(auth): 新增微信 OAuth2 授权服务"

# 3. 推送远端
git push -u origin feature/user-oauth2--ABC-1001

# 4. 创建 Pull Request（在 GitLab/GitHub 平台操作）

# 5. 代码审查通过后合并

# 6. 清理本地分支
git checkout main
git pull origin main
git branch -d feature/user-oauth2--ABC-1001
```

### 3.3 main 分支保护规则

- 禁止直接推送到 `main` 分支
- 必须通过 Pull Request 合并
- 至少需要 1 人 Approve（关键模块需 2 人）
- CI 流水线必须全部通过
- 合并前必须与 `main` 保持同步（无冲突）

---

## 四、Pull Request / Merge Request 流程

### 4.1 PR/MR 标题格式

```
<类型>(<范围>): <描述> [关联JIRA编号]
```

**示例：**

```
feat(auth): 新增 OAuth2 微信登录支持 [ABC-1001]
fix(payment): 修复并发退款金额重复扣减 [ABC-2345]
refactor(order): 订单模块代码重构 [ABC-3001]
```

### 4.2 PR/MR 描述模板

```markdown
## 变更概述
简要说明本次变更的内容和目的

## 变更类型
- [ ] 新功能 (feat)
- [ ] 缺陷修复 (fix)
- [ ] 重构 (refactor)
- [ ] 性能优化 (perf)
- [ ] 文档 (docs)
- [ ] 其他

## 关联 Issue
ABC-XXXX

## 变更清单
- 新增类/文件列表
- 修改类/文件列表
- 删除类/文件列表

## 测试说明
- [ ] 单元测试已通过
- [ ] 集成测试已通过
- [ ] 手动测试通过
- [ ] 性能测试通过（如适用）

## 影响范围
- 影响的模块/服务
- API 变更（如有，请标注兼容性）
- 数据库变更（如有，请附迁移脚本）

## 截图/录屏（前端变更必须）
| 变更前 | 变更后 |
|--------|--------|
| 截图1  | 截图2  |

## 审查要点
- 重点审查的代码区域
- 需要注意的边界场景

## Checklist
- [ ] 代码符合团队编码规范
- [ ] 已添加/更新单元测试
- [ ] 已添加/更新 API 文档
- [ ] 无遗留的调试代码/注释
- [ ] 已自测通过
- [ ] 数据库迁移脚本已准备（如适用）
```

### 4.3 PR 生命周期

```
Draft (草稿) → Ready for Review (待审查) → Changes Requested (需修改) → Approved (已批准) → Merged (已合并) → Closed (已关闭)
```

- **Draft**: 开发进行中，不宜审查
- **Ready for Review**: 开发完成，等待审查
- **Changes Requested**: 审查发现需修改项
- **Approved**: 审查通过，等待合并
- **Merged**: 已合并到目标分支

---

## 五、代码审查要求

### 5.1 审查者职责

- 检查逻辑正确性和边界条件
- 检查是否符合编码规范
- 检查安全漏洞（SQL 注入、XSS、权限绕过等）
- 检查是否有适当测试覆盖
- 检查是否有潜在性能问题
- 检查是否有未处理的异常

### 5.2 审查时限

- 日常 PR：24 小时内完成初次审查
- 紧急修复：4 小时内完成
- 大型重构：48 小时内完成初次审查

### 5.3 审查通过标准

- 无需修改项时给出 **Approve**
- 有小问题但不阻塞合并时可 **Approve with Comments**
- 必须修改时可 **Request Changes**，说明具体原因

---

## 六、合并策略

### 6.1 策略选择

| 策略 | 适用场景 | 命令 |
|------|----------|------|
| Merge Commit | 功能分支合并到 main，保留完整历史 | `git merge --no-ff` |
| Squash and Merge | 多个琐碎提交合并为一个整洁提交 | `git merge --squash` |
| Rebase and Merge | 保持线性历史，适用于个人分支 | `git rebase main && git merge --ff-only` |

### 6.2 推荐策略

- `feature/` 分支 → `main`: **Squash and Merge**（将一组功能提交压缩为一个）
- `bugfix/` 分支 → `main`: **Squash and Merge** 或 **Merge Commit**（修复通常只有一个提交）
- `hotfix/` 分支 → `main`: **Merge Commit**（保留完整历史追溯）
- 同步 `main` 到功能分支: **Rebase**（`git rebase main`）

### 6.3 Rebase 黄金法则

```
永远不要 rebase 已经推送到远端的公共分支
```

正确做法：

```bash
# 场景：功能分支远落后于 main
git checkout feature/my-branch
git fetch origin
git rebase origin/main
# 解决冲突后
git push --force-with-lease origin feature/my-branch
```

---

## 七、Git Hooks

### 7.1 推荐 Hooks

| Hook | 触发时机 | 用途 |
|------|----------|------|
| `pre-commit` | 提交前 | 代码格式化检查、lint 检查 |
| `commit-msg` | 编辑提交信息时 | 校验提交信息格式 |
| `pre-push` | 推送前 | 运行单元测试 |
| `post-checkout` | 切换分支后 | 更新依赖 |

### 7.2 commit-msg Hook 示例脚本

```bash
#!/bin/bash
# .git/hooks/commit-msg

COMMIT_MSG_FILE=$1
COMMIT_MSG=$(cat "$COMMIT_MSG_FILE")

# 正则：匹配 conventional commit 格式
PATTERN='^(feat|fix|docs|style|refactor|perf|test|chore|revert|ci)(\([a-zA-Z0-9,._-]+\))?: .+'

if ! echo "$COMMIT_MSG" | head -1 | grep -qE "$PATTERN"; then
    echo "❌ 提交信息格式不符合规范！"
    echo ""
    echo "格式：<类型>(<范围>): <简短描述>"
    echo "类型：feat | fix | docs | style | refactor | perf | test | chore | revert | ci"
    echo ""
    echo "正确示例："
    echo "  feat(auth): 新增 OAuth2 微信登录支持"
    echo "  fix(payment): 修复并发退款金额重复扣减"
    echo "  refactor(order): 提取订单状态机为独立模块"
    exit 1
fi

echo "✅ 提交信息格式通过"
```

### 7.3 pre-push Hook 示例脚本

```bash
#!/bin/bash
# .git/hooks/pre-push

echo "⏳ 运行代码检查..."

# 运行 Spotless 检查
./gradlew spotlessCheck
if [ $? -ne 0 ]; then
    echo "❌ 代码格式检查未通过，请运行 ./gradlew spotlessApply 后重新推送"
    exit 1
fi

# 运行编译检查
./gradlew compileJava
if [ $? -ne 0 ]; then
    echo "❌ 编译失败"
    exit 1
fi

echo "✅ 检查通过，开始推送"
```

---

## 八、.gitignore 规范

### 8.1 标准忽略列表

```gitignore
# ── IDE ──
.idea/
*.iml
*.iws
*.ipr
.vscode/
.settings/
.project
.classpath

# ── 构建产物 ──
build/
target/
out/
*.class
*.jar
*.war

# ── 依赖 ──
node_modules/
.gradle/
.m2/

# ── 系统文件 ──
.DS_Store
Thumbs.db
*.swp
*.swo
*~

# ── 日志 ──
logs/
*.log

# ── 环境配置 ──
.env
.env.local
.env.production
application-local.yml
application-local.properties

# ── 凭证和密钥 ──
*.pem
*.key
*.jks
*.p12
credentials.yml

# ── 前端 ──
dist/
.cache/
coverage/

# ── 测试 ──
.h2/
test-output/

# ── AI 工具 ──
.claude/settings.local.json
.cursor/settings.local.json
.opencode/settings.local.json
```

---

## 九、Changelog 生成

### 9.1 自动生成命令

使用 conventional-changelog 自动生成：

```bash
# 安装（前端项目）
npx conventional-changelog -p angular -i CHANGELOG.md -s

# Gradle 插件方式
./gradlew gitChangelogTask
```

### 9.2 Changelog 手动示例

```markdown
## [2.4.0] - 2026-07-01

### 新增
- OAuth2 微信扫码登录
- 订单批量导出 CSV
- 仪表盘数据看板

### 修复
- 并发退款金额重复扣减
- 移动端导航栏溢出
- 支付宝回调验签失败

### 变更
- Spring Boot 升级至 3.4.1
- 订单模块代码重构

### 移除
- 废弃的 SOAP 接口 /legacy/api
```

---

## 十、版本标签

### 10.1 语义化版本

```
主版本号.次版本号.修订号  例如：2.4.1

主版本号：不兼容的 API 修改
次版本号：向下兼容的功能新增
修订号：  向下兼容的问题修复
```

### 10.2 打标签命令

```bash
# 创建带注释的标签
git tag -a v2.4.1 -m "发布 v2.4.1：修复退款Bug，优化性能"

# 推送标签到远端
git push origin v2.4.1

# 推送所有标签
git push origin --tags

# 删除本地标签
git tag -d v2.4.1

# 删除远端标签
git push origin --delete v2.4.1
```

### 10.3 标签命名规范

```
v<主版本>.<次版本>.<修订号>[-可选后缀]

例如：
v2.4.1          # 正式版
v2.4.1-rc1      # 候选发布版
v2.4.1-beta.2   # 测试版
v2.4.1-hotfix1  # 紧急修复版
```

---

## 十一、常见错误处理

### 11.1 撤销最后一次提交（未推送）

```bash
# 保留修改
git reset --soft HEAD~1

# 丢弃修改
git reset --hard HEAD~1
```

### 11.2 修改最后一次提交信息

```bash
git commit --amend -m "fix(payment): 修复并发退款金额重复扣减"
git push --force-with-lease origin feature/my-branch
```

### 11.3 暂存当前工作（切换紧急任务）

```bash
git stash push -m "WIP: 用户认证重构中"
# 切换完成任务后
git stash pop
```

### 11.4 回滚远端特定提交

```bash
git revert <commit-hash>
git push origin main
```

### 11.5 合并冲突解决流程

```bash
git checkout feature/my-branch
git rebase origin/main
# 出现冲突

# 1. 手动解决冲突文件
# 2. 标记为解决
git add <冲突文件>
# 3. 继续 rebase
git rebase --continue
# 4. 强制推送
git push --force-with-lease origin feature/my-branch
```
