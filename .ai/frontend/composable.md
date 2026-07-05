# Vue 3 Composable 组合式函数规范

## 1. 核心原则

### 什么是 Composable
Composable 是利用 Vue 3 Composition API 封装和复用有状态逻辑的函数。它是 Vue 3 中替代 Mixin、组件内重复逻辑的主要手段。

### 基本原则
- 函数名必须以 `use` 开头
- 单一职责：一个 composable 只做一件事
- 无副作用地初始化，副作用由调用方通过返回值控制
- 返回的响应式状态必须清晰可预测
- 在 setup 期间同步调用（不可在异步回调中调用）

## 2. 命名规范

```typescript
// ✅ 正确的命名
useUserAuth()          // 用户认证
useFetch<T>()          // 数据获取
usePagination()        // 分页
useDebounce()          // 防抖
useForm<T>()           // 表单
useModal()             // 弹窗
useInfiniteScroll()    // 无限滚动
useWebSocket()         // WebSocket
useLocalStorage()      // localStorage
useMediaQuery()        // 媒体查询
useResizeObserver()    // 尺寸监听
useClipboard()         // 剪贴板
useCountdown()         // 倒计时

// ❌ 错误的命名
getUserAuth()          // 不以 use 开头
useauth()              // 不符合驼峰
FetchData()            // 不以 use 开头
```

## 3. 文件组织

```
src/composables/
├── useAuth.ts              # 认证相关
├── useFetch.ts             # 数据请求
├── usePagination.ts        # 分页
├── useDebounce.ts          # 防抖
├── useThrottle.ts          # 节流
├── useForm.ts              # 表单
├── useModal.ts             # 弹窗
├── useInfiniteScroll.ts    # 无限滚动
├── useWebSocket.ts         # WebSocket
├── useLocalStorage.ts      # 本地存储
├── useClipboard.ts         # 剪贴板
├── useCountdown.ts         # 倒计时
├── useResizeObserver.ts    # 元素尺寸监听
└── index.ts                # 统一导出
```

## 4. useFetch —— 数据请求

```typescript
// src/composables/useFetch.ts
import { ref, type Ref, type UnwrapRef, shallowRef } from 'vue'

interface UseFetchOptions<T> {
  immediate?: boolean
  onSuccess?: (data: T) => void
  onError?: (error: Error) => void
}

interface UseFetchReturn<T, P extends unknown[]> {
  data: Ref<T | null>
  loading: Ref<boolean>
  error: Ref<string | null>
  execute: (...args: P) => Promise<T>
  reset: () => void
}

export function useFetch<T, P extends unknown[] = []>(
  fetcher: (...args: P) => Promise<{ data: T }>,
  options: UseFetchOptions<T> = {}
): UseFetchReturn<T, P> {
  const { immediate = false, onSuccess, onError } = options

  const data = shallowRef<T | null>(null) as Ref<T | null>
  const loading = ref(false)
  const error = ref<string | null>(null)

  async function execute(...args: P): Promise<T> {
    loading.value = true
    error.value = null

    try {
      const response = await fetcher(...args)
      data.value = response.data as UnwrapRef<T>
      onSuccess?.(response.data)
      return response.data
    } catch (err) {
      const message = err instanceof Error ? err.message : '请求失败'
      error.value = message
      onError?.(err as Error)
      throw err
    } finally {
      loading.value = false
    }
  }

  function reset(): void {
    data.value = null
    loading.value = false
    error.value = null
  }

  return { data, loading, error, execute, reset }
}
```

```vue
<!-- 使用示例 -->
<script setup lang="ts">
import { useFetch } from '@composables/useFetch'
import { getUserList } from '@api/user'
import type { User } from '@types/user'

const { data: userList, loading, error, execute: fetchUsers } = useFetch<
  User[],
  [{ page: number; pageSize: number }]
>(getUserList, {
  immediate: false,
  onSuccess: (data) => console.log('用户数据:', data.length),
})

// 手动触发
fetchUsers({ page: 1, pageSize: 20 })
</script>
```

## 5. usePagination —— 分页

```typescript
// src/composables/usePagination.ts
import { ref, computed, type Ref } from 'vue'

interface PaginationConfig {
  page?: number
  pageSize?: number
  pageSizes?: number[]
}

export function usePagination(config: PaginationConfig = {}) {
  const { page = 1, pageSize = 20, pageSizes = [10, 20, 50, 100] } = config

  const currentPage = ref(page)
  const currentPageSize = ref(pageSize)

  const offset = computed(() => (currentPage.value - 1) * currentPageSize.value)

  const total = ref(0)

  const totalPages = computed(() =>
    Math.max(1, Math.ceil(total.value / currentPageSize.value))
  )

  const hasNext = computed(() => currentPage.value < totalPages.value)
  const hasPrev = computed(() => currentPage.value > 1)

  function goTo(targetPage: number): void {
    if (targetPage >= 1 && targetPage <= totalPages.value) {
      currentPage.value = targetPage
    }
  }

  function next(): void {
    if (hasNext.value) {
      currentPage.value++
    }
  }

  function prev(): void {
    if (hasPrev.value) {
      currentPage.value--
    }
  }

  function first(): void {
    currentPage.value = 1
  }

  function last(): void {
    currentPage.value = totalPages.value
  }

  function changePageSize(size: number): void {
    currentPageSize.value = size
    currentPage.value = 1 // 切换每页条数时重置页码
  }

  function setTotal(count: number): void {
    total.value = count
  }

  function reset(): void {
    currentPage.value = 1
    currentPageSize.value = pageSize
    total.value = 0
  }

  return {
    currentPage,
    currentPageSize,
    pageSizes,
    offset,
    total,
    totalPages,
    hasNext,
    hasPrev,
    goTo,
    next,
    prev,
    first,
    last,
    changePageSize,
    setTotal,
    reset,
  }
}
```

```vue
<!-- 使用示例 -->
<script setup lang="ts">
import { usePagination } from '@composables/usePagination'
import { useFetch } from '@composables/useFetch'
import { getUserList } from '@api/user'

const pagination = usePagination({ pageSize: 20 })
const { data, loading, execute: fetchUsers } = useFetch(getUserList)

const loadData = async () => {
  const result = await fetchUsers({
    page: pagination.currentPage.value,
    pageSize: pagination.currentPageSize.value,
  })
  pagination.setTotal(result.total)
}

watch([() => pagination.currentPage.value, () => pagination.currentPageSize.value], () => {
  loadData()
}, { immediate: true })
</script>
```

## 6. useForm —— 表单管理

```typescript
// src/composables/useForm.ts
import { reactive, ref, computed } from 'vue'

interface FormRule<T> {
  required?: boolean
  message?: string
  trigger?: 'blur' | 'change'
  validator?: (value: T[keyof T], model: T) => boolean | string
  pattern?: RegExp
  min?: number
  max?: number
}

type FormRules<T> = {
  [K in keyof T]?: FormRule<T>[]
}

export function useForm<T extends Record<string, unknown>>(
  initial: T,
  rules: FormRules<T> = {}
) {
  const model = reactive({ ...initial }) as T
  const submitting = ref(false)
  const touched = reactive<Partial<Record<keyof T, boolean>>>({})
  const errors = reactive<Partial<Record<keyof T, string>>>({})

  const isDirty = ref(false)

  function validateField(field: keyof T): boolean {
    const fieldRules = rules[field]
    if (!fieldRules || fieldRules.length === 0) return true

    const value = model[field]
    for (const rule of fieldRules) {
      if (rule.required && !value) {
        errors[field] = rule.message || `${String(field)} 不能为空`
        return false
      }
      if (rule.pattern && typeof value === 'string' && !rule.pattern.test(value)) {
        errors[field] = rule.message || '格式不正确'
        return false
      }
      if (rule.min !== undefined && typeof value === 'string' && value.length < rule.min) {
        errors[field] = rule.message || `长度不能少于 ${rule.min}`
        return false
      }
      if (rule.max !== undefined && typeof value === 'string' && value.length > rule.max) {
        errors[field] = rule.message || `长度不能超过 ${rule.max}`
        return false
      }
      if (rule.validator) {
        const result = rule.validator(value, { ...model })
        if (result !== true) {
          errors[field] = typeof result === 'string' ? result : (rule.message || '校验失败')
          return false
        }
      }
    }
    delete errors[field]
    return true
  }

  function validateAll(): boolean {
    let valid = true
    for (const key of Object.keys(rules) as Array<keyof T>) {
      if (!validateField(key)) {
        valid = false
      }
    }
    return valid
  }

  async function handleSubmit(
    onSubmit: (model: T) => Promise<void> | void
  ): Promise<void> {
    if (!validateAll()) return

    submitting.value = true
    try {
      await onSubmit({ ...model } as T)
    } finally {
      submitting.value = false
    }
  }

  function resetForm(): void {
    Object.assign(model, initial)
    Object.keys(errors).forEach(key => delete errors[key as keyof T])
    ;(Object.keys(touched) as Array<keyof T>).forEach(key => {
      touched[key] = false
    })
    isDirty.value = false
    submitting.value = false
  }

  function markTouched(field: keyof T): void {
    touched[field] = true
  }

  function setFieldValue<K extends keyof T>(field: K, value: T[K]): void {
    model[field] = value
    isDirty.value = true
    if (touched[field]) {
      validateField(field)
    }
  }

  return {
    model,
    errors,
    touched,
    submitting,
    isDirty,
    validateField,
    validateAll,
    handleSubmit,
    resetForm,
    markTouched,
    setFieldValue,
  }
}
```

```vue
<!-- 使用示例 -->
<script setup lang="ts">
import { useForm } from '@composables/useForm'

interface LoginForm {
  username: string
  password: string
  remember: boolean
}

const {
  model,
  errors,
  submitting,
  handleSubmit,
  resetForm,
} = useForm<LoginForm>(
  { username: '', password: '', remember: false },
  {
    username: [
      { required: true, message: '请输入用户名' },
      { min: 3, max: 32, message: '用户名长度 3-32 位' },
    ],
    password: [
      { required: true, message: '请输入密码' },
      { min: 6, message: '密码长度不少于 6 位' },
    ],
  }
)

const onSubmit = async (data: LoginForm) => {
  await loginApi(data)
  resetForm()
}
</script>
```

## 7. useDebounce —— 防抖

```typescript
// src/composables/useDebounce.ts
import { ref, watch, onBeforeUnmount, type Ref } from 'vue'

/**
 * 对值进行防抖处理
 * @param source 源值
 * @param delay 延迟时间（毫秒）
 * @returns 返回防抖后的 ref
 */
export function useDebounce<T>(source: Ref<T>, delay = 300): Ref<T> {
  const debounced = ref(source.value) as Ref<T>

  let timer: ReturnType<typeof setTimeout> | null = null

  watch(source, (val) => {
    if (timer) clearTimeout(timer)
    timer = setTimeout(() => {
      debounced.value = val
    }, delay)
  })

  onBeforeUnmount(() => {
    if (timer) clearTimeout(timer)
  })

  return debounced
}

/**
 * 对回调函数进行防抖处理
 * @param fn 需要防抖的函数
 * @param delay 延迟时间
 * @returns 防抖后的函数和取消方法
 */
export function useDebouncedFn<T extends (...args: unknown[]) => unknown>(
  fn: T,
  delay = 300
): { run: (...args: Parameters<T>) => void; cancel: () => void } {
  let timer: ReturnType<typeof setTimeout> | null = null

  function run(...args: Parameters<T>): void {
    if (timer) clearTimeout(timer)
    timer = setTimeout(() => {
      fn(...args)
    }, delay)
  }

  function cancel(): void {
    if (timer) {
      clearTimeout(timer)
      timer = null
    }
  }

  onBeforeUnmount(cancel)

  return { run, cancel }
}
```

```vue
<!-- 使用示例 -->
<script setup lang="ts">
import { ref } from 'vue'
import { useDebounce } from '@composables/useDebounce'
import { searchUsers } from '@api/user'

const keyword = ref('')
const debouncedKeyword = useDebounce(keyword, 500)
const searchResults = ref<User[]>([])

watch(debouncedKeyword, async (val) => {
  if (val) {
    const res = await searchUsers({ keyword: val })
    searchResults.value = res.data
  }
})
</script>

<template>
  <input v-model="keyword" placeholder="搜索用户..." />
</template>
```

## 8. useThrottle —— 节流

```typescript
// src/composables/useThrottle.ts
import { ref, onBeforeUnmount } from 'vue'

export function useThrottleFn<T extends (...args: unknown[]) => unknown>(
  fn: T,
  interval = 200
): (...args: Parameters<T>) => void {
  let lastTime = 0
  let timer: ReturnType<typeof setTimeout> | null = null

  const throttled = (...args: Parameters<T>): void => {
    const now = Date.now()
    const remaining = interval - (now - lastTime)

    if (remaining <= 0) {
      if (timer) {
        clearTimeout(timer)
        timer = null
      }
      lastTime = now
      fn(...args)
    } else if (!timer) {
      timer = setTimeout(() => {
        lastTime = Date.now()
        timer = null
        fn(...args)
      }, remaining)
    }
  }

  onBeforeUnmount(() => {
    if (timer) clearTimeout(timer)
  })

  return throttled
}
```

## 9. useModal —— 弹窗控制

```typescript
// src/composables/useModal.ts
import { ref, type Ref, type UnwrapRef } from 'vue'

interface UseModalReturn<T = void> {
  visible: Ref<boolean>
  data: Ref<T | undefined>
  open: (payload?: T) => void
  close: () => void
  toggle: () => void
}

export function useModal<T = void>(): UseModalReturn<T> {
  const visible = ref(false)
  const data = ref<T | undefined>() as Ref<T | undefined>

  function open(payload?: T): void {
    data.value = payload as UnwrapRef<T>
    visible.value = true
  }

  function close(): void {
    visible.value = false
    data.value = undefined
  }

  function toggle(): void {
    visible.value = !visible.value
  }

  return { visible, data, open, close, toggle }
}
```

```vue
<!-- 使用示例 -->
<script setup lang="ts">
import { useModal } from '@composables/useModal'
import type { User } from '@types/user'

const editModal = useModal<User>()

const handleEdit = (user: User) => {
  editModal.open(user)
}
</script>

<template>
  <EditUserDialog
    v-model:visible="editModal.visible.value"
    :user="editModal.data.value"
    @saved="editModal.close()"
  />
</template>
```

## 10. useLocalStorage —— 本地存储

```typescript
// src/composables/useLocalStorage.ts
import { ref, watch, type Ref } from 'vue'

export function useLocalStorage<T>(
  key: string,
  defaultValue: T
): Ref<T> {
  const stored = localStorage.getItem(key)
  const data = ref<T>(
    stored !== null ? (JSON.parse(stored) as T) : defaultValue
  ) as Ref<T>

  watch(
    data,
    (val) => {
      if (val === null || val === undefined) {
        localStorage.removeItem(key)
      } else {
        localStorage.setItem(key, JSON.stringify(val))
      }
    },
    { deep: true }
  )

  return data
}
```

```vue
<script setup lang="ts">
import { useLocalStorage } from '@composables/useLocalStorage'

// 自动从 localStorage 恢复，修改时自动保存
const theme = useLocalStorage<'light' | 'dark'>('app:theme', 'light')
const userSettings = useLocalStorage('app:settings', {
  notifications: true,
  autoSave: false,
  fontSize: 14,
})
</script>
```

## 11. useInfiniteScroll —— 无限滚动

```typescript
// src/composables/useInfiniteScroll.ts
import { ref, onMounted, onBeforeUnmount } from 'vue'

export function useInfiniteScroll(
  loadMore: () => Promise<void>,
  options: {
    distance?: number
    interval?: number
    immediate?: boolean
  } = {}
) {
  const { distance = 100, interval = 0, immediate = true } = options

  const loading = ref(false)
  const finished = ref(false)
  const containerRef = ref<HTMLElement | null>(null)

  let canLoad = true

  function checkPosition(): void {
    if (!containerRef.value || !canLoad || loading.value || finished.value) return

    const { scrollTop, scrollHeight, clientHeight } = containerRef.value
    if (scrollHeight - scrollTop - clientHeight <= distance) {
      triggerLoad()
    }
  }

  async function triggerLoad(): Promise<void> {
    if (loading.value || finished.value) return

    loading.value = true
    try {
      await loadMore()
    } finally {
      loading.value = false
      if (interval > 0) {
        canLoad = false
        setTimeout(() => {
          canLoad = true
        }, interval)
      }
      // 加载完后重新检查（数据可能没填满视口）
      setTimeout(checkPosition, 100)
    }
  }

  function finish(): void {
    finished.value = true
  }

  function reset(): void {
    finished.value = false
    canLoad = true
  }

  onMounted(() => {
    if (containerRef.value) {
      containerRef.value.addEventListener('scroll', checkPosition, { passive: true })
      if (immediate) {
        triggerLoad()
      }
    }
  })

  onBeforeUnmount(() => {
    if (containerRef.value) {
      containerRef.value.removeEventListener('scroll', checkPosition)
    }
  })

  return { loading, finished, containerRef, reset, finish, triggerLoad }
}
```

## 12. useCountdown —— 倒计时

```typescript
// src/composables/useCountdown.ts
import { ref, computed, onBeforeUnmount } from 'vue'

export function useCountdown(totalSeconds: number) {
  const remaining = ref(totalSeconds)

  const hours = computed(() => Math.floor(remaining.value / 3600))
  const minutes = computed(() => Math.floor((remaining.value % 3600) / 60))
  const seconds = computed(() => remaining.value % 60)

  const formatted = computed(() => {
    const h = String(hours.value).padStart(2, '0')
    const m = String(minutes.value).padStart(2, '0')
    const s = String(seconds.value).padStart(2, '0')
    return `${h}:${m}:${s}`
  })

  const isFinished = computed(() => remaining.value <= 0)

  let timer: ReturnType<typeof setInterval> | null = null

  function start(): void {
    if (timer) return
    timer = setInterval(() => {
      if (remaining.value > 0) {
        remaining.value--
      } else {
        stop()
      }
    }, 1000)
  }

  function stop(): void {
    if (timer) {
      clearInterval(timer)
      timer = null
    }
  }

  function reset(): void {
    stop()
    remaining.value = totalSeconds
  }

  onBeforeUnmount(() => stop())

  return { remaining, hours, minutes, seconds, formatted, isFinished, start, stop, reset }
}
```

## 13. Composable vs Pinia vs provide/inject 决策流程

```
是否需要跨多组件共享状态？
├── 否 → 使用组件内 ref/reactive
└── 是
    ├── 状态是否全局唯一？
    │   ├── 是 → 使用 Pinia Store
    │   └── 否
    │       ├── 状态有明确的作用域（如父组件子树）？
    │       │   ├── 是 → 使用 provide/inject
    │       │   └── 否 → 使用 Pinia Store
    │
    ├── 是否需要持久化或中间件？
    │   └── 是 → 使用 Pinia Store
    │
    └── 是否仅为逻辑复用（含状态）？
        └── 是 → 使用 Composable
```

### 决策示例
```typescript
// 场景 1：表单逻辑复用 → Composable
// 多个页面有相似的表单校验逻辑
export function useFormValidation<T>() { ... }

// 场景 2：认证状态 → Pinia
// 全局唯一的用户登录状态
export const useAuthStore = defineStore('auth', () => { ... })

// 场景 3：Table 列显示/隐藏 → provide/inject
// 只在特定表格及其子组件间共享
const columnContext = inject(TABLE_COLUMNS_KEY)
```

## 14. 常见错误与避免

```typescript
// ❌ 在 composable 外部修改 DOM
export function useAutoFocus() {
  onMounted(() => {
    document.querySelector('#input')?.focus() // 硬编码选择器
  })
}

// ✅ 通过 ref 或参数传递 DOM 引用
export function useAutoFocus(target: Ref<HTMLElement | null>) {
  onMounted(() => {
    target.value?.focus()
  })
}

// ❌ composable 中有隐式全局状态
const globalCache = new Map() // 模块级变量，多个组件共享

export function useCachedData(key: string) {
  // 不同组件实例会互相影响
}

// ✅ 明确管理状态作用域
export function useCachedData(key: string) {
  const cache = new Map() // 每个调用都有独立的缓存
}

// ❌ 不经清理的全局副作用
export function useGlobalEvent() {
  window.addEventListener('resize', handleResize)
}

// ✅ 在 composable 中清理副作用
export function useGlobalEvent() {
  window.addEventListener('resize', handleResize)
  onBeforeUnmount(() => {
    window.removeEventListener('resize', handleResize)
  })
}
```

## 15. 测试 Composable

```typescript
// src/composables/__tests__/useDebounce.spec.ts
import { describe, it, expect, vi } from 'vitest'
import { ref, nextTick } from 'vue'
import { useDebounce } from '@composables/useDebounce'

describe('useDebounce', () => {
  it('应该在延迟后更新值', async () => {
    vi.useFakeTimers()
    const source = ref('初始值')
    const debounced = useDebounce(source, 300)

    source.value = '新值'
    expect(debounced.value).toBe('初始值') // 还未更新

    vi.advanceTimersByTime(300)
    expect(debounced.value).toBe('新值') // 已更新

    vi.useRealTimers()
  })

  it('快速变化只触发最后一次', async () => {
    vi.useFakeTimers()
    const source = ref('a')
    const debounced = useDebounce(source, 300)

    source.value = 'b'
    vi.advanceTimersByTime(100)
    source.value = 'c'
    vi.advanceTimersByTime(100)
    source.value = 'd'
    expect(debounced.value).toBe('a')

    vi.advanceTimersByTime(300)
    expect(debounced.value).toBe('d')

    vi.useRealTimers()
  })
})
```
