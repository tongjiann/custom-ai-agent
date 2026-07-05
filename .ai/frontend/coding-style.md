# Vue 3 前端编码规范

> 统一项目文件结构、命名、代码风格、工程化配置，确保团队协作一致性。

---

## 一、项目文件结构

```
src/
├── api/                    # 接口请求模块
│   ├── index.ts            # axios 实例 + 拦截器
│   ├── modules/            # 按业务模块拆分
│   │   ├── agent.ts        # 智能体相关 API
│   │   ├── user.ts         # 用户相关 API
│   │   └── conversation.ts # 对话相关 API
│   └── types.ts            # API 接口泛型类型
│
├── assets/                 # 静态资源
│   ├── images/             # 图片（推荐 SVG）
│   ├── icons/              # SVG 图标
│   └── fonts/              # 字体文件
│
├── components/             # 全局公共组件
│   ├── base/               # 基础组件（Button, Input 的二次封装）
│   ├── business/           # 业务组件（跨页面复用）
│   └── layout/             # 布局组件（Header, Sidebar, Footer）
│
├── composables/            # 组合式函数（Hooks）
│   ├── useAuth.ts          # 认证相关逻辑
│   ├── usePagination.ts    # 分页逻辑
│   ├── useTable.ts         # 表格通用逻辑
│   ├── useDarkMode.ts      # 暗黑模式
│   └── useClipboard.ts     # 剪贴板
│
├── directives/             # 自定义指令
│   ├── index.ts            # 指令入口
│   ├── permission.ts       # 权限指令 v-permission
│   ├── debounce.ts         # 防抖指令 v-debounce
│   └── loading.ts          # 加载指令 v-loading
│
├── layout/                 # 布局模板
│   ├── default.vue         # 默认布局（侧边栏+主内容）
│   ├── blank.vue           # 空白布局（登录页等）
│   └── mobile.vue          # 移动端布局
│
├── router/                 # 路由配置
│   ├── index.ts
│   ├── routes.ts
│   ├── guards.ts
│   └── modules/
│
├── stores/                 # Pinia 状态管理
│   ├── user.ts             # 用户状态
│   ├── app.ts              # 应用全局状态
│   ├── permission.ts       # 权限路由
│   └── settings.ts         # 设置
│
├── styles/                 # 全局样式
│   ├── variables.scss      # SCSS 变量
│   ├── mixins.scss         # SCSS Mixins
│   ├── reset.scss          # 浏览器重置
│   ├── transitions.scss    # 过渡动画
│   ├── utilities.scss      # 工具类
│   └── element-plus-override.scss  # Element Plus 变量覆盖
│
├── types/                  # 全局类型定义
│   ├── global.d.ts         # 全局类型（扩充 Window 等）
│   ├── router.d.ts         # 路由 meta 扩展
│   └── api.d.ts            # 通用接口响应类型
│
├── utils/                  # 工具函数
│   ├── auth.ts             # Token 管理
│   ├── http.ts             # Axios 封装
│   ├── message.ts          # 消息提示封装
│   ├── permission.ts       # 权限判断
│   ├── storage.ts          # localStorage / sessionStorage 封装
│   ├── format.ts           # 格式化函数（日期、金额）
│   └── validate.ts         # 校验规则
│
├── views/                  # 页面视图
│   ├── dashboard/          # 按功能模块划分
│   │   └── index.vue
│   ├── agent/
│   │   ├── list.vue
│   │   ├── detail.vue
│   │   └── components/     # 页面私有组件
│   │       └── AgentCard.vue
│   ├── login/
│   │   └── index.vue
│   └── error/
│       ├── 403.vue
│       └── 404.vue
│
├── App.vue                 # 根组件
└── main.ts                 # 入口文件
```

---

## 二、组件命名规范

### 2.1 文件命名

| 类型 | 命名规则 | 示例 |
|------|----------|------|
| 页面组件 | kebab-case / 带 index.vue | `views/agent/list.vue` |
| 公共组件 | PascalCase | `components/business/AgentCard.vue` |
| 布局组件 | PascalCase | `layout/DefaultLayout.vue` |
| 基础组件 | PascalCase + Base 前缀 | `components/base/BaseButton.vue` |

### 2.2 组件定义使用

```vue
<!-- 在模板中使用 PascalCase（Vue 自动转换） -->
<template>
  <AgentCard :data="agent" @click="handleClick" />
  <BaseButton type="primary">提交</BaseButton>
</template>
```

### 2.3 单文件组件内部顺序

```vue
<script setup lang="ts">
// 1. 类型导入
import type { PropType } from 'vue'

// 2. 库导入
import { ref, computed, watch, onMounted } from 'vue'
import { useRouter } from 'vue-router'

// 3. 项目内导入
import { useUserStore } from '@/stores/user'
import { showSuccess } from '@/utils/message'
import ChildComponent from './ChildComponent.vue'

// 4. Props & Emits
const props = defineProps<{
  id: string
  title?: string
}>()

const emit = defineEmits<{
  (e: 'update:title', value: string): void
  (e: 'submit', data: FormData): void
}>()

// 5. Composables / Hooks
const router = useRouter()
const userStore = useUserStore()

// 6. 响应式状态
const loading = ref(false)
const data = ref<AgentItem[]>([])

// 7. 计算属性
const isAdmin = computed(() => userStore.roles?.includes('admin'))

// 8. 侦听器
watch(() => props.id, (newId) => {
  fetchData(newId)
})

// 9. 方法
async function fetchData(id: string) {
  loading.value = true
  // ...
}

function handleClick() {
  emit('submit', { /* ... */ })
}

// 10. 生命周期
onMounted(() => {
  fetchData(props.id)
})
</script>

<template>
  <!-- 模板内容 -->
</template>

<style lang="scss" scoped>
/* 样式 */
</style>
```

---

## 三、TypeScript 编码约定

### 3.1 Props 类型定义

```typescript
// 方式一：直接字面量定义（推荐）
const props = defineProps<{
  id: string
  title: string
  count?: number
  status?: 'enabled' | 'disabled'
}>()

// 方式二：接口定义（复杂类型）
interface AgentProps {
  id: string
  data: AgentDetail
  options?: SelectOption[]
}

const props = withDefaults(defineProps<AgentProps>(), {
  options: () => []
})

// 方式三：defineProps + PropType（兼容性更好）
const props = defineProps({
  id: { type: String, required: true },
  data: { type: Object as PropType<AgentDetail>, required: true },
  count: { type: Number, default: 0 }
})
```

### 3.3 Emits 类型定义

```typescript
// 精确类型定义
const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
  (e: 'change', id: string, newValue: boolean): void
  (e: 'delete', row: AgentItem): void
  (e: 'submit'): void
}>()

// 或简化写法（不检查参数类型）
const emit = defineEmits(['update:modelValue', 'change', 'delete', 'submit'])
```

### 3.4 Ref 类型标注

```typescript
import type { Ref } from 'vue'

// 自动推断
const count = ref(0) // Ref<number>

// 显式标注
const user = ref<UserInfo | null>(null)
const list = ref<AgentItem[]>([])

// 组件实例 ref
const formRef = ref<InstanceType<typeof MyForm> | null>(null)
```

### 3.5 defineExpose 暴露

```typescript
// 子组件暴露方法
defineExpose({
  reset,
  validate,
  getFormData: () => formData
})

// 父组件调用
const childRef = ref<InstanceType<typeof ChildComponent>>()
childRef.value?.reset()
```

---

## 四、导入顺序

项目中导入语句按以下顺序排列（推荐使用 `simple-import-sort` 或 `eslint-plugin-import` 自动排序）：

```typescript
// 第一组：Vue 核心和其他框架依赖
import { ref, computed, watch, onMounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { storeToRefs } from 'pinia'

// 第二组：第三方 UI 库
import { ElMessage, ElMessageBox } from 'element-plus'
import { showToast } from 'vant'

// 第三组：第三方工具库
import dayjs from 'dayjs'
import { cloneDeep, debounce } from 'lodash-es'

// 第四组：类型导入
import type { FormInstance } from 'element-plus'
import type { AgentItem, PageResult } from '@/types'

// 第五组：项目内 alias 导入
import { useUserStore } from '@/stores/user'
import { showSuccess } from '@/utils/message'
import { api } from '@/api'

// 第六组：相对路径导入（组件、工具）
import ChildComponent from './components/ChildComponent.vue'
import { formatDate } from './utils'
```

项目中使用 `@` 别名映射 `src/`：

```typescript
// vite.config.ts
resolve: {
  alias: {
    '@': fileURLToPath(new URL('./src', import.meta.url))
  }
}

// tsconfig.json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

---

## 五、ESLint 和 Prettier

### 5.1 依赖安装

```bash
pnpm add -D \
  eslint @eslint/js \
  eslint-plugin-vue \
  @typescript-eslint/parser @typescript-eslint/eslint-plugin \
  prettier eslint-config-prettier eslint-plugin-prettier \
  eslint-plugin-simple-import-sort
```

### 5.2 ESLint 配置

```javascript
// eslint.config.js
import js from '@eslint/js'
import tsPlugin from '@typescript-eslint/eslint-plugin'
import tsParser from '@typescript-eslint/parser'
import vuePlugin from 'eslint-plugin-vue'
import prettier from 'eslint-config-prettier'
import simpleImportSort from 'eslint-plugin-simple-import-sort'

export default [
  js.configs.recommended,
  ...vuePlugin.configs['flat/recommended'],
  prettier,

  {
    files: ['**/*.{ts,vue}'],
    plugins: {
      '@typescript-eslint': tsPlugin,
      'simple-import-sort': simpleImportSort
    },
    languageOptions: {
      parser: tsParser,
      parserOptions: {
        ecmaVersion: 'latest',
        sourceType: 'module'
      }
    },
    rules: {
      // TypeScript
      '@typescript-eslint/no-unused-vars': ['warn', {
        argsIgnorePattern: '^_',
        varsIgnorePattern: '^_'
      }],
      '@typescript-eslint/no-explicit-any': 'warn',
      '@typescript-eslint/consistent-type-imports': ['error', {
        prefer: 'type-imports',
        fixStyle: 'separate-type-imports'
      }],

      // Vue
      'vue/multi-word-component-names': 'off', // 允许单词组件名（如 Login）
      'vue/component-name-in-template-casing': ['error', 'PascalCase'],
      'vue/require-default-prop': 'off',
      'vue/no-v-html': 'warn',
      'vue/block-order': ['error', {
        order: ['script', 'template', 'style']
      }],

      // General
      'no-console': ['warn', { allow: ['warn', 'error'] }],
      'no-debugger': 'error',
      'no-unused-vars': 'off', // 使用 TS 版本
      'prefer-const': 'error',
      'no-var': 'error',

      // Import order
      'simple-import-sort/imports': [
        'error',
        {
          groups: [
            // Vue core
            ['^vue', '^vue-router', '^pinia'],
            // UI libs
            ['^element-plus', '^vant', '^@element-plus'],
            // Third-party
            ['^dayjs', '^lodash-es', '^axios'],
            // Types
            ['^type'],
            // Alias (src)
            ['^@/'],
            // Relative
            ['^\\.\\./', '^\\./']
          ]
        }
      ]
    }
  },

  {
    ignores: [
      'node_modules/',
      'dist/',
      '.vite/',
      '*.d.ts',
      'shims-vue.d.ts',
      'components.d.ts',
      'auto-imports.d.ts'
    ]
  }
]
```

### 5.3 Prettier 配置

```json
{
  "semi": false,
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "trailingComma": "none",
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf",
  "vueIndentScriptAndStyle": false,
  "singleAttributePerLine": false
}
```

### 5.4 package.json 脚本

```json
{
  "scripts": {
    "lint": "eslint . --ext .vue,.ts,.tsx --fix",
    "format": "prettier --write \"src/**/*.{vue,ts,tsx,scss,css,json}\"",
    "lint-staged": "lint-staged"
  },
  "lint-staged": {
    "*.{vue,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{scss,css}": [
      "prettier --write"
    ]
  }
}
```

---

## 六、Git Hooks

### 6.1 使用 Husky + lint-staged

```bash
pnpm add -D husky lint-staged
npx husky init
```

`.husky/pre-commit`：

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npx lint-staged
```

`.husky/commit-msg`（可选：commitlint）：

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npx --no -- commitlint --edit $1
```

### 6.2 commitlint 配置

```javascript
// commitlint.config.js
export default {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      ['feat', 'fix', 'docs', 'style', 'refactor', 'perf', 'test', 'chore', 'ci', 'build', 'revert']
    ],
    'subject-max-length': [2, 'always', 72]
  }
}
```

---

## 七、代码评审前端检查清单

每次提交 CR（Code Review）时，请逐项确认：

### 功能性

- [ ] 功能是否完整满足需求
- [ ] 边界情况是否处理（空数据、超长文本、网络异常）
- [ ] 加载中、空状态、错误状态是否都有对应 UI
- [ ] 表单是否有正确的 validate 和 reset

### 性能

- [ ] 是否存在不必要的重复 API 调用
- [ ] 列表数据是否有分页或虚拟滚动
- [ ] 是否使用了 `keep-alive` 缓存高频页面
- [ ] 频繁触发的操作是否加了防抖/节流
- [ ] 图片是否使用懒加载

### 代码质量

- [ ] 组件拆分是否合理（单文件不超过 500 行）
- [ ] 是否存在硬编码的魔法数字和字符串
- [ ] 公共逻辑是否提取为 composable
- [ ] 类型定义是否完整（无 unnecessary `any`）
- [ ] 命名是否清晰、符合项目规范

### 安全性

- [ ] 用户输入是否经过校验（前端 + 后端双重）
- [ ] Token 是否安全存储
- [ ] 敏感信息是否暴露在 URL 参数中
- [ ] `v-html` 使用是否必要且已做 XSS 防护

### 可访问性

- [ ] 图片是否有 `alt` 属性
- [ ] 表单控件是否有 `label` 或 `aria-label`
- [ ] 可使用键盘（Tab/Enter/Esc）操作关键功能
- [ ] 颜色对比度是否满足 WCAG AA 标准

### 样式

- [ ] 是否遵循 BEM 命名或约定命名
- [ ] 是否在 scoped 样式中正确使用了 `:deep()`
- [ ] 响应式是否覆盖主流断点
- [ ] 暗黑模式下是否可正常显示

---

## 八、死代码清理

### 8.1 定期检查

```bash
# 使用 knip 检查未使用的文件、依赖、导出
npx knip

# 使用 unimported 检查未引用的文件
npx unimported
```

### 8.2 手动检查规则

1. **未使用的 import**：ESLint 已自动检测。
2. **未使用的组件**：Vetur/Volar 给出警告。
3. **未使用的 composable**：检查是否有地方调用。
4. **未使用的 store**：Pinia 的 store 若不被组件使用则移除。
5. **未使用的路由**：通过 `router.getRoutes()` 与菜单配置对比。
6. **console.log**：CI 中禁止 console.log 进入 master 分支。

### 8.3 Tree Shaking 确认

```typescript
// 确保按需引入
import { debounce } from 'lodash-es'   // 支持 Tree Shaking
// 而非
import _ from 'lodash'                  // 打全量包
```

---

## 九、打包体积关注

### 9.1 分析工具

```bash
# rollup-plugin-visualizer
pnpm add -D rollup-plugin-visualizer

# vite.config.ts
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    vue(),
    visualizer({
      open: true,
      gzipSize: true,
      brotliSize: true,
      filename: 'stats.html'
    })
  ]
})
```

### 9.2 体积优化措施

| 措施 | 说明 |
|------|------|
| 路由懒加载 | 每个路由独立 chunk |
| 按需引入 UI 库 | unplugin 自动处理 |
| 图片压缩 | SVG 优先，位图用 WebP |
| Gzip | Nginx 开启 gzip / brotli |
| CDN | 字体、大图走 CDN |
| 分包策略 | vendor chunk 大小合理 |

```typescript
// vite.config.ts 分包策略
build: {
  rollupOptions: {
    output: {
      manualChunks: {
        vue: ['vue', 'vue-router', 'pinia'],
        element: ['element-plus'],
        vant: ['vant'],
        utils: ['lodash-es', 'dayjs', 'axios']
      }
    }
  }
}
```

---

## 十、可访问性基础 (A11y)

### 10.1 基础要求

```vue
<template>
  <!-- 图片提供 alt -->
  <img :src="avatar" :alt="user.name + '的头像'" />

  <!-- 表单控件绑定 label -->
  <label for="agent-name">智能体名称</label>
  <input id="agent-name" v-model="name" />

  <!-- 或使用 el-form-item 自动关联 -->
  <el-form-item label="名称" prop="name">
    <el-input v-model="form.name" />
  </el-form-item>

  <!-- 图标按钮提供 aria-label -->
  <el-button :icon="Delete" circle aria-label="删除该条目" />

  <!-- Skip to content 链接 -->
  <a href="#main-content" class="skip-link">跳转到主要内容</a>

  <!-- 使用语义化 HTML -->
  <header>…</header>
  <main id="main-content">…</main>
  <nav aria-label="主导航">…</nav>
  <footer>…</footer>
</template>

<style lang="scss" scoped>
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: $primary-color;
  color: #fff;
  padding: 8px 16px;
  z-index: $z-sticky;
  transition: top 0.2s;

  &:focus {
    top: 0;
  }
}
</style>
```

### 10.2 焦点管理

```typescript
// Dialog 打开时聚焦到第一个可聚焦元素
watch(() => props.visible, (val) => {
  if (val) {
    nextTick(() => {
      const firstInput = document.querySelector<HTMLElement>(
        '.dialog-content input, .dialog-content button'
      )
      firstInput?.focus()
    })
  }
})

// 路由切换后聚焦页面标题
onMounted(() => {
  const heading = document.querySelector('h1')
  heading?.focus()
})
```

### 10.3 颜色对比度

- 正文文字与背景对比度 ≥ 4.5:1（WCAG AA）
- 大文字（≥18px 加粗 或 ≥24px）与背景对比度 ≥ 3:1
- 可用 Chrome DevTools → Elements → Styles → 颜色选择器 中的 "Contrast ratio" 检查

---

## 十一、常用 composable 模式

### 11.1 usePagination

```typescript
// composables/usePagination.ts
import { ref, reactive } from 'vue'

interface PaginationState {
  page: number
  size: number
  total: number
}

export function usePagination(fetchFn: (params: Record<string, unknown>) => Promise<PageResult>) {
  const loading = ref(false)
  const pagination = reactive<PaginationState>({
    page: 1,
    size: 10,
    total: 0
  })
  const list = ref<AgentItem[]>([])

  async function fetchList(extraParams: Record<string, unknown> = {}) {
    loading.value = true
    try {
      const result = await fetchFn({
        page: pagination.page,
        size: pagination.size,
        ...extraParams
      })
      list.value = result.records
      pagination.total = result.total
    } finally {
      loading.value = false
    }
  }

  function onPageChange(page: number) {
    pagination.page = page
    fetchList()
  }

  function onSizeChange(size: number) {
    pagination.size = size
    pagination.page = 1
    fetchList()
  }

  function reset() {
    pagination.page = 1
    fetchList()
  }

  return {
    loading,
    pagination,
    list,
    fetchList,
    onPageChange,
    onSizeChange,
    reset
  }
}
```

### 11.2 useDebounce

```typescript
import { ref, watch } from 'vue'

export function useDebounce<T>(value: T, delay = 300) {
  const debouncedValue = ref(value) as Ref<T>

  let timer: ReturnType<typeof setTimeout>
  watch(() => value, (newVal) => {
    clearTimeout(timer)
    timer = setTimeout(() => {
      debouncedValue.value = newVal
    }, delay)
  })

  return debouncedValue
}
```

---

## 十二、版本管理建议

- 严格按照 Semantic Versioning
- 新增功能 → 小版本号 +1
- Bug 修复 → 补丁版本号 +1
- Breaking Change → 大版本号 +1
- 每次构建自动生成 `CHANGELOG.md`：

```bash
pnpm add -D standard-version
# package.json
"release": "standard-version"
```

### 检查清单

- [ ] 文件结构遵循规范
- [ ] 组件单文件不超过 500 行
- [ ] 所有组件使用 `<script setup lang="ts">`
- [ ] TypeScript 类型无 `any`（特殊场景除外）
- [ ] Import 顺序遵循分组规则
- [ ] ESLint + Prettier 通过
- [ ] commit message 遵循 conventional commits
- [ ] 没有死代码和 console.log
- [ ] 打包体积在合理范围（首屏 JS < 300KB gzipped）
- [ ] 关键页面支持无障碍访问
