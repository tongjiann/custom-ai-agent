# Vue 3 开发规范

## 1. 组件脚本语法

### 必须使用 `<script setup>` 语法
所有新组件必须使用 `<script setup lang="ts">` 语法，享受更好的类型推断和更简洁的代码。

```vue
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()
const count = ref(0)
const double = computed(() => count.value * 2)

onMounted(() => {
  userStore.fetchProfile()
})
</script>
```

### 禁止混用 Options API
同一组件中不得混用 Options API 和 Composition API。新组件一律使用 Composition API。

```vue
<!-- ❌ 错误：混用两种 API -->
<script setup lang="ts">
const name = ref('')
</script>
<script lang="ts">
export default {
  data() { return { age: 0 } }
}
</script>
```

## 2. 组件命名规范

### 文件命名
- 组件文件使用 PascalCase（大驼峰）命名：`UserProfile.vue`、`DataTable.vue`
- 页面组件放在 `src/views/` 目录下，以 `View` 后缀结尾：`UserListView.vue`
- 公共组件放在 `src/components/` 目录下，按功能划分子目录

### 组件 name 属性
使用 `defineOptions` 设置组件名称，用于 Vue DevTools 调试和递归组件。

```vue
<script setup lang="ts">
defineOptions({ name: 'UserProfile' })
</script>
```

### 单文件组件结构顺序
```vue
<script setup lang="ts">
// 1. 类型导入
// 2. 第三方库导入
// 3. 项目内导入
// 4. Props / Emits 定义
// 5. 组合式函数调用
// 6. 响应式状态
// 7. 计算属性
// 8. 方法函数
// 9. 生命周期钩子
// 10. defineExpose
</script>

<template>
  <!-- 模板 -->
</template>

<style scoped lang="scss">
/* 样式 */
</style>
```

## 3. Props 类型定义

### 使用泛型语法定义 Props
推荐使用 TypeScript 泛型语法，类型更加直观。

```vue
<script setup lang="ts">
// ✅ 推荐：泛型语法
interface Props {
  userId: string
  title?: string
  status: 'active' | 'inactive' | 'pending'
  items: Array<{ id: number; label: string }>
  loading?: boolean
  onUpdate?: (id: string) => void
}

const props = withDefaults(defineProps<Props>(), {
  title: '默认标题',
  loading: false,
  status: 'pending',
})

// 解构 props 时注意会丢失响应性，需要配合 toRefs
import { toRefs } from 'vue'
const { userId, title } = toRefs(props)
</script>
```

### Props 命名
- 组件内部使用 camelCase（驼峰命名）
- 父组件传递时使用 kebab-case（短横线命名）

```vue
<!-- 父组件 -->
<UserProfile :user-id="userId" :is-active="true" />

<!-- 子组件 -->
<script setup lang="ts">
interface Props {
  userId: string
  isActive: boolean
}
const props = defineProps<Props>()
</script>
```

### Props 校验
对于复杂的 props 校验，使用 `validator` 函数。

```vue
<script setup lang="ts">
interface Props {
  size?: number
}
const props = withDefaults(defineProps<Props>(), {
  size: 16,
})

// 复杂校验逻辑放在单独的 composable 或 util 中
const validateSize = (value: number): boolean => {
  return [12, 14, 16, 20, 24, 32].includes(value)
}
</script>
```

## 4. Emits 类型定义

### 必须显式声明 emits 类型

```vue
<script setup lang="ts">
// ✅ 推荐：函数签名方式
const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
  (e: 'submit', payload: { name: string; age: number }): void
  (e: 'delete', id: string): void
  (e: 'close'): void
}>()

// 使用
const handleSubmit = () => {
  emit('submit', { name: '张三', age: 25 })
}
</script>
```

### v-model 双向绑定
Vue 3.4+ 支持 `defineModel` 宏，简化 v-model 实现。

```vue
<script setup lang="ts">
// ✅ Vue 3.4+ 推荐方式
const modelValue = defineModel<string>({ required: true })
const pageSize = defineModel<number>('pageSize', { default: 10 })

// 直接修改即可触发 emit
const handleChange = (val: string) => {
  modelValue.value = val
}
</script>

<template>
  <input v-model="modelValue" />
</template>
```

## 5. 模板最佳实践

### v-for 必须绑定 key
```vue
<template>
  <!-- ✅ 始终使用唯一 key，不要使用 index -->
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

### v-if 和 v-for 分离
不要在同一个元素上同时使用 v-if 和 v-for。先用 computed 过滤数据。

```vue
<script setup lang="ts">
import { computed } from 'vue'

interface Item { id: number; name: string; active: boolean }

const props = defineProps<{ items: Item[] }>()

const activeItems = computed(() =>
  props.items.filter(item => item.active)
)
</script>

<template>
  <!-- ✅ 使用 computed 过滤 -->
  <div v-for="item in activeItems" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

### 模板表达式简洁化
复杂逻辑必须提取为计算属性或方法，模板中只保留简单表达式。

```vue
<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{ status: number; amount: number }>()

// ✅ 计算属性
const statusText = computed(() => {
  const map: Record<number, string> = {
    0: '待处理',
    1: '处理中',
    2: '已完成',
  }
  return map[props.status] ?? '未知'
})

const formattedAmount = computed(() =>
  new Intl.NumberFormat('zh-CN', {
    style: 'currency',
    currency: 'CNY',
  }).format(props.amount)
)
</script>

<template>
  <span :class="['status', `status-${status}`]">{{ statusText }}</span>
  <span>{{ formattedAmount }}</span>
</template>
```

### 事件修饰符
```vue
<template>
  <!-- 阻止冒泡 -->
  <div @click.stop="handleClick">内容</div>

  <!-- 阻止默认行为 -->
  <form @submit.prevent="handleSubmit">...</form>

  <!-- 只触发一次 -->
  <button @click.once="doOnce">确定</button>

  <!-- 按键修饰符 -->
  <input @keyup.enter="handleSearch" />
  <input @keyup.escape="handleClose" />

  <!-- 精确修饰符 -->
  <input @keyup.exact="handleKey" />
</template>
```

## 6. 生命周期钩子

### 常用钩子及使用场景

```vue
<script setup lang="ts">
import {
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted,
  ref,
} from 'vue'

const el = ref<HTMLElement>()

// 组件挂载前 —— 极少使用，通常用 setup 代替
onBeforeMount(() => {})

// 组件挂载后 —— 适合初始化第三方库、获取 DOM 引用
onMounted(() => {
  if (el.value) {
    el.value.focus()
  }
})

// 组件销毁前 —— 清理副作用、移除事件监听
onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
})

// 组件销毁后 —— 极少使用
onUnmounted(() => {})

// 响应式数据变化导致的 DOM 更新前
onBeforeUpdate(() => {})

// 响应式数据变化导致的 DOM 更新后
onUpdated(() => {})
</script>
```

### 副作用清理
所有在组件内创建的副作用必须清理。

```vue
<script setup lang="ts">
import { ref, watch, onBeforeUnmount } from 'vue'

const keyword = ref('')

// watch 自动清理，无需手动处理
watch(keyword, (newVal) => {
  if (newVal) {
    fetchSearchResults(newVal)
  }
})

// 定时器需要手动清理
let timer: ReturnType<typeof setInterval>
onMounted(() => {
  timer = setInterval(() => {
    refreshData()
  }, 30000)
})

onBeforeUnmount(() => {
  clearInterval(timer)
})
</script>
```

## 7. ref vs reactive

### 使用规则
- ref 用于基本类型值和需要重新赋值的引用类型
- reactive 用于不需要整体替换的对象，适合表单数据

```typescript
import { ref, reactive } from 'vue'

// ✅ ref：基本类型
const count = ref(0)
const name = ref('')
const loading = ref(false)

// ✅ ref：需要整体替换的数组/对象
const items = ref<User[]>([])
const fetchUsers = async () => {
  items.value = await api.getUsers() // 整体替换
}

// ✅ reactive：表单数据（不需要整体替换）
const form = reactive({
  username: '',
  password: '',
  remember: false,
})
// 直接修改属性
form.username = 'admin'

// ✅ template 中自动解包，无需 .value
// <span>{{ count }}</span>
// <input v-model="form.username" />
```

### 注意事项
- reactive 对象解构会丢失响应性，需要配合 `toRefs`
- 优先使用 ref，心智负担更低

```typescript
import { reactive, toRefs } from 'vue'

// ❌ 解构丢失响应性
const state = reactive({ count: 0, name: '' })
const { count, name } = state // count 和 name 不再是响应式的

// ✅ 使用 toRefs 保持响应性
const { count, name } = toRefs(state)
```

## 8. watch vs watchEffect

### watch —— 精确监听特定数据源

```typescript
import { ref, watch } from 'vue'

const userId = ref('')
const searchParams = reactive({ keyword: '', page: 1 })

// 监听 ref
watch(userId, (newVal, oldVal) => {
  if (newVal !== oldVal) {
    fetchUser(newVal)
  }
})

// 监听 ref —— 立即执行
watch(userId, (val) => {
  fetchUser(val)
}, { immediate: true })

// 监听 getter 函数
watch(
  () => searchParams.keyword,
  (newKeyword) => {
    handleSearch(newKeyword)
  }
)

// 监听多个数据源
watch(
  [() => searchParams.keyword, () => searchParams.page],
  ([keyword, page], [oldKeyword, oldPage]) => {
    handleSearch({ keyword, page })
  }
)

// 深度监听
watch(
  () => searchParams,
  (val) => {
    console.log('深层变化', val)
  },
  { deep: true }
)
```

### watchEffect —— 自动追踪依赖

```typescript
import { ref, watchEffect, watchPostEffect } from 'vue'

const userId = ref('')
const userInfo = ref(null)

// 自动追踪内部所有响应式依赖
const stop = watchEffect(() => {
  if (userId.value) {
    console.log(`当前用户 ID: ${userId.value}`)
    userInfo.value = fetchUserSync(userId.value)
  }
})

// 手动停止
stop()

// DOM 更新后触发（等价于 { flush: 'post' }）
watchPostEffect(() => {
  // 此时可以安全操作 DOM
})
```

### 选择指南
- 需要 `oldValue` 或精确控制监听源 → 使用 `watch`
- 需要自动追踪依赖，不关心旧值 → 使用 `watchEffect`
- 防抖场景优先使用 `watch` + `composable`，避免在 watchEffect 中做异步操作

## 9. provide / inject 模式

### 提供方组件

```typescript
// 在祖先组件中
import { provide, ref, readonly, type InjectionKey } from 'vue'

interface ThemeContext {
  theme: Ref<'light' | 'dark'>
  toggleTheme: () => void
}

// ✅ 推荐：使用 InjectionKey 保证类型安全
export const THEME_KEY: InjectionKey<ThemeContext> = Symbol('theme')

const theme = ref<'light' | 'dark'>('light')
const toggleTheme = () => {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
}

// 提供只读状态，通过方法修改
provide(THEME_KEY, {
  theme: readonly(theme),
  toggleTheme,
})
```

### 注入方组件

```typescript
import { inject } from 'vue'
import { THEME_KEY } from '@/components/ThemeProvider.vue'

// ✅ 类型安全的注入
const themeContext = inject(THEME_KEY)

if (!themeContext) {
  throw new Error('ThemeProvider 未正确提供主题上下文')
}

// ❌ 不要直接修改注入的 readonly 状态
// themeContext.theme.value = 'dark' // 类型错误

// ✅ 通过提供的方法修改
themeContext.toggleTheme()
```

### 使用场景
- provide/inject 适用于跨多层组件的数据传递
- 与 Pinia 的区别：Pinia 用于全局状态，provide/inject 用于局部作用域
- 适合容器组件 → 子组件的上下文传递（如表单上下文、列表选中状态）

```vue
<!-- 表单容器组件 -->
<script setup lang="ts">
import { provide, reactive, type InjectionKey } from 'vue'

interface FormContext<T> {
  model: T
  errors: Record<string, string>
  setField: (key: keyof T, value: T[keyof T]) => void
}

export const FORM_CONTEXT = Symbol() as InjectionKey<FormContext<any>>

const props = defineProps<{ initial: Record<string, any> }>()
const model = reactive({ ...props.initial })
const errors = reactive<Record<string, string>>({})

provide(FORM_CONTEXT, {
  model,
  errors,
  setField: (key, value) => {
    model[key as string] = value
  },
})
</script>
```

## 10. 组件通信模式

### 父 → 子：Props
```vue
<ChildComponent :data="parentData" :loading="isLoading" />
```

### 子 → 父：Emits
```vue
<script setup lang="ts">
const emit = defineEmits<{
  (e: 'confirm', result: boolean): void
}>()
emit('confirm', true)
</script>
```

### 兄弟组件：共享祖先状态
通过共同的父组件提升状态，或者使用 Pinia store。

### 跨层级：provide/inject 或 Pinia

### 事件总线替代方案
不推荐使用全局事件总线。替代方案：
- 父子通信：props + emits
- 兄弟通信：提升状态到共同父组件
- 跨组件通信：Pinia store
- 全局通信：使用 `mitt` 库（如有必要）

```typescript
// src/utils/eventBus.ts（仅在必要时使用）
import mitt from 'mitt'

type Events = {
  'global:loading': boolean
  'notification:show': { type: 'success' | 'error'; message: string }
}

export const eventBus = mitt<Events>()

// 使用
eventBus.emit('notification:show', { type: 'success', message: '操作成功' })
eventBus.on('global:loading', (loading) => {
  // 处理 loading 状态
})
```

## 11. 模板引用

```vue
<script setup lang="ts">
import { ref, onMounted, type ComponentPublicInstance } from 'vue'
import ChildComponent from './ChildComponent.vue'

// 单个元素
const inputRef = ref<HTMLInputElement>()
onMounted(() => {
  inputRef.value?.focus()
})

// 组件引用
const childRef = ref<InstanceType<typeof ChildComponent>>()

// v-for 中的 ref
const itemRefs = ref<HTMLDivElement[]>([])
const setItemRef = (el: HTMLDivElement | null, index: number) => {
  if (el) itemRefs.value[index] = el
}
</script>

<template>
  <input ref="inputRef" />
  <ChildComponent ref="childRef" />
  <div v-for="(item, index) in items" :key="item.id" :ref="(el) => setItemRef(el as HTMLDivElement, index)">
    {{ item.label }}
  </div>
</template>
```

## 12. 插槽使用

```vue
<script setup lang="ts">
// 子组件
defineSlots<{
  default(props: { item: Record<string, any> }): any
  header(): any
  footer(props: { total: number }): any
}>()
</script>

<template>
  <div class="container">
    <slot name="header" />
    <div v-for="item in items" :key="item.id">
      <slot :item="item" />
    </div>
    <slot name="footer" :total="items.length" />
  </div>
</template>

<!-- 父组件使用 -->
<DataList :items="users">
  <template #header>
    <h2>用户列表</h2>
  </template>
  <template #default="{ item }">
    <UserCard :user="item" />
  </template>
  <template #footer="{ total }">
    共 {{ total }} 条记录
  </template>
</DataList>
```

## 13. 动态组件

```vue
<script setup lang="ts">
import { computed, shallowRef, type Component } from 'vue'
import UserDetail from './UserDetail.vue'
import UserEdit from './UserEdit.vue'
import UserHistory from './UserHistory.vue'

const currentTab = ref<'detail' | 'edit' | 'history'>('detail')

const componentMap: Record<string, Component> = {
  detail: UserDetail,
  edit: UserEdit,
  history: UserHistory,
}

const currentComponent = computed(() => componentMap[currentTab.value])

// 使用 shallowRef 避免深层响应式（组件不需要响应式）
const dynamicComp = shallowRef(componentMap.detail)

const switchTab = (tab: 'detail' | 'edit' | 'history') => {
  currentTab.value = tab
  dynamicComp.value = componentMap[tab]
}
</script>

<template>
  <KeepAlive :include="['UserDetail', 'UserEdit']">
    <component :is="dynamicComp" />
  </KeepAlive>
</template>
```

## 14. 自定义指令

```typescript
// src/directives/focus.ts
import type { Directive } from 'vue'

export const vFocus: Directive<HTMLElement> = {
  mounted(el) {
    el.focus()
  },
}

// src/directives/clickOutside.ts
export const vClickOutside: Directive<HTMLElement, () => void> = {
  mounted(el, binding) {
    const handler = (event: MouseEvent) => {
      if (!(el === event.target || el.contains(event.target as Node))) {
        binding.value()
      }
    }
    // 存储 handler 引用用于清理
    ;(el as any).__clickOutsideHandler = handler
    document.addEventListener('click', handler)
  },
  unmounted(el) {
    document.removeEventListener('click', (el as any).__clickOutsideHandler)
  },
}
```

```vue
<script setup lang="ts">
import { vFocus } from '@/directives/focus'
import { vClickOutside } from '@/directives/clickOutside'

const show = ref(false)
</script>

<template>
  <input v-focus />
  <div v-if="show" v-click-outside="() => (show = false)">
    点击外部关闭
  </div>
</template>
```
