# 前端编码规范

> 适用场景：编写或修改 Vue/TypeScript 代码时自动生效。
> 完整规范参见：`.ai/frontend/`

---

## 技术栈

- Vue 3.4+ + TypeScript
- Vite 构建
- Pinia 状态管理
- Axios HTTP 请求
- 组件库：Element Plus / Ant Design Vue / Naive UI（按项目选定）

---

## 项目结构

```
src/
├── views/            # 页面级组件
├── components/       # 公共组件
├── composables/      # 组合式函数（Composition API）
├── api/              # API 请求层
├── router/           # 路由配置
├── store/            # Pinia 状态管理
├── types/            # TypeScript 类型定义
├── utils/            # 工具函数
├── assets/           # 静态资源
└── styles/           # 全局样式
```

---

## 编码规则

### Composition API

- 使用 `<script setup lang="ts">` 语法
- 使用 `ref` / `reactive` 管理响应式数据
- 逻辑复用抽离为 `composables/`
- Props 和 Emits 使用 TypeScript 类型定义

### 组件规范

- 组件名使用 PascalCase
- Props 定义使用 `defineProps` + TypeScript 泛型
- Emits 定义使用 `defineEmits` + TypeScript
- 组件文件名与组件名一致
- 公共组件放在 `components/`，页面私有组件放在页面目录下

### 类型定义

- 接口和类型放在 `types/` 目录
- API 请求/响应的类型与后端 DTO/VO 对应
- 使用 `interface` 定义对象类型，`type` 定义联合类型
- 避免使用 `any`，必要时使用 `unknown`

### CSS 规范

- 优先使用组件库内置样式
- 自定义样式使用 Scoped CSS 或 CSS Modules
- 全局变量放在 `styles/variables.css`
- 避免深层嵌套选择器（不超过 3 层）
- 颜色、间距等使用 CSS 变量统一管理

### API 请求

- 统一封装 Axios，配置请求/响应拦截器
- 请求基地址从环境变量读取
- 统一错误处理和 Token 刷新逻辑
- API 函数命名：`getXxx`、`createXxx`、`updateXxx`、`deleteXxx`

### 路由

- 使用 Vue Router 4
- 路由配置按模块拆分文件
- 需要权限的路由配置 `meta.requiresAuth`
- 懒加载页面组件：`() => import('...')`

### 状态管理

- 简单共享状态使用 `composables`
- 复杂全局状态使用 Pinia Store
- Store 按模块拆分

---

## 代码质量

### 命名规范

- 变量/函数：camelCase
- 组件：PascalCase
- 常量：UPPER_SNAKE_CASE
- 目录/文件名：kebab-case
- 类型/接口：PascalCase

### 最佳实践

- 避免在模板中编写复杂逻辑，抽离为计算属性或方法
- 列表渲染使用 `:key` 绑定唯一标识
- `v-if` 和 `v-for` 不要同时使用
- 合理使用 `computed` 和 `watch`，避免不必要的副作用
- 组件卸载时清理定时器、事件监听等资源（`onUnmounted`）

---

## 禁止事项

- 禁止直接修改 props
- 禁止在 `v-for` 中使用数组索引作为 `:key`（除非列表无增删重排）
- 禁止在 computed 中产生副作用
- 禁止在模板中使用复杂表达式
- 禁止在组件内硬编码 API 地址
- 禁止提交 `console.log` 调试代码

---

## 测试要求

- 核心组件和 composables 应有测试
- 使用 Vitest 作为测试框架
- 组件测试使用 Vue Test Utils
