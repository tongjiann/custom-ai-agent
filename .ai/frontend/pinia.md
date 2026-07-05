# Pinia 状态管理规范

## 1. 核心原则

- 所有全局共享状态必须通过 Pinia 管理
- 组件局部状态使用 ref / reactive
- Store 之间不直接互相引用，通过 actions 或组件层协调
- 异步操作统一在 actions 中处理
- 避免在 getters 中执行副作用

## 2. Store 定义方式

### 必须使用 Setup Store 语法
从 Pinia 2.0+ 开始，推荐使用与 Composition API 一致的 Setup Store 语法。

```typescript
// src/stores/user.ts
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'
import type { User, UserProfile } from '@types/user'
import { getUserProfile, updateUserProfile } from '@api/user'

export const useUserStore = defineStore('user', () => {
  // ==================== 状态 (state) ====================
  const currentUser = ref<User | null>(null)
  const profile = ref<UserProfile | null>(null)
  const token = ref<string>('')
  const loading = ref(false)

  // ==================== 计算属性 (getters) ====================
  const isLoggedIn = computed(() => !!token.value && !!currentUser.value)

  const userName = computed(() =>
    currentUser.value?.name ?? '未知用户'
  )

  const userRole = computed(() => currentUser.value?.role ?? 'guest')

  const permissions = computed(() =>
    currentUser.value?.permissions ?? []
  )

  const hasPermission = computed(() => {
    return (code: string) => permissions.value.includes(code)
  })

  // ==================== 方法 (actions) ====================
  async function login(username: string, password: string): Promise<void> {
    loading.value = true
    try {
      const res = await loginApi({ username, password })
      token.value = res.data.token
      currentUser.value = res.data.user
    } catch (error) {
      token.value = ''
      currentUser.value = null
      throw error
    } finally {
      loading.value = false
    }
  }

  async function fetchProfile(): Promise<void> {
    if (!isLoggedIn.value) return
    loading.value = true
    try {
      const res = await getUserProfile()
      profile.value = res.data
    } catch (error) {
      throw error
    } finally {
      loading.value = false
    }
  }

  async function updateProfile(data: Partial<UserProfile>): Promise<void> {
    loading.value = true
    try {
      const res = await updateUserProfile(data)
      profile.value = res.data
    } finally {
      loading.value = false
    }
  }

  function logout(): void {
    token.value = ''
    currentUser.value = null
    profile.value = null
  }

  function $reset(): void {
    token.value = ''
    currentUser.value = null
    profile.value = null
    loading.value = false
  }

  // ==================== 导出 ====================
  return {
    // 状态
    currentUser,
    profile,
    token,
    loading,
    // 计算属性
    isLoggedIn,
    userName,
    userRole,
    permissions,
    hasPermission,
    // 方法
    login,
    logout,
    fetchProfile,
    updateProfile,
    $reset,
  }
})
```

### 兼容 Options Store 风格（仅遗留代码）
```typescript
// 仅在维护遗留代码时使用此风格
export const useUserStore = defineStore('user', {
  state: () => ({
    currentUser: null as User | null,
    token: '',
    loading: false,
  }),

  getters: {
    isLoggedIn(state): boolean {
      return !!state.token && !!state.currentUser
    },
    userName(state): string {
      return state.currentUser?.name ?? '未知用户'
    },
  },

  actions: {
    async login(username: string, password: string) {
      this.loading = true
      try {
        const res = await loginApi({ username, password })
        this.token = res.data.token
        this.currentUser = res.data.user
      } finally {
        this.loading = false
      }
    },
  },
})
```

## 3. Store 命名规范

### 文件命名
- Store 文件名必须与 ID 一致
- 使用 `useXxxStore` 命名：`useUserStore`、`usePermissionStore`
- 文件路径：`src/stores/user.ts`、`src/stores/permission.ts`

### Store ID
```typescript
// ✅ Store ID 应清晰表达用途，与文件名对应
defineStore('user', () => { ... })        // src/stores/user.ts
defineStore('permission', () => { ... })  // src/stores/permission.ts
defineStore('app', () => { ... })          // src/stores/app.ts
defineStore('notification', () => { ... }) // src/stores/notification.ts
```

### 变量命名
```typescript
// ✅ 实例变量命名
export const useUserStore = defineStore('user', () => { ... })

// 在组件中使用
const userStore = useUserStore()
const appStore = useAppStore()

// ❌ 不要使用其他命名
// const user = useUserStore()
// const store = useUserStore()
```

## 4. State 设计原则

### 状态规范化
避免嵌套和重复数据，参照数据库范式设计。

```typescript
// ❌ 深层嵌套，难以更新
export const useProjectStore = defineStore('project', () => {
  const projects = ref<Array<{
    id: string
    name: string
    members: Array<{
      id: string
      name: string
      tasks: Array<{
        id: string
        title: string
        comments: Array<{
          id: string
          content: string
        }>
      }>
    }>
  }>>([])
})

// ✅ 扁平化存储，通过 ID 关联
export const useProjectStore = defineStore('project', () => {
  const projects = ref<Record<string, Project>>({})
  const members = ref<Record<string, Member>>({})
  const tasks = ref<Record<string, Task>>({})
  const comments = ref<Record<string, Comment>>({})

  // projectId → memberIds
  const projectMemberMap = ref<Record<string, string[]>>({})
  // memberId → taskIds
  const memberTaskMap = ref<Record<string, string[]>>({})
  // taskId → commentIds
  const taskCommentMap = ref<Record<string, string[]>>({})
})
```

### 状态初始值
```typescript
export const useAppStore = defineStore('app', () => {
  // 基础类型：明确的默认值
  const sidebarCollapsed = ref(false)
  const currentTheme = ref<'light' | 'dark'>('light')
  const locale = ref('zh-CN')

  // 对象/数组：null 或空值，减少不必要的渲染
  const notifications = ref<Notification[]>([])
  const globalConfig = ref<AppConfig | null>(null)

  // 集合：使用 Record 而非数组，方便 O(1) 查找
  const userMap = ref<Record<string, User>>({})
})
```

## 5. Getters 最佳实践

### 纯计算逻辑
Getters 必须是无副作用的纯函数。

```typescript
export const useProductStore = defineStore('product', () => {
  const products = ref<Product[]>([])
  const searchKeyword = ref('')
  const currentCategory = ref<string | null>(null)
  const sortField = ref<'price' | 'name' | 'createdAt'>('createdAt')
  const sortOrder = ref<'asc' | 'desc'>('desc')

  // ✅ 单一职责的 getter
  const filteredByCategory = computed(() => {
    if (!currentCategory.value) return products.value
    return products.value.filter(p => p.category === currentCategory.value)
  })

  const filteredByKeyword = computed(() => {
    if (!searchKeyword.value) return filteredByCategory.value
    const kw = searchKeyword.value.toLowerCase()
    return filteredByCategory.value.filter(
      p => p.name.toLowerCase().includes(kw) || p.description.toLowerCase().includes(kw)
    )
  })

  // ✅ 组合已有 getter
  const sortedProducts = computed(() => {
    const list = [...filteredByKeyword.value]
    list.sort((a, b) => {
      const val = sortOrder.value === 'asc' ? 1 : -1
      if (a[sortField.value] < b[sortField.value]) return -val
      if (a[sortField.value] > b[sortField.value]) return val
      return 0
    })
    return list
  })

  const totalCount = computed(() => products.value.length)
  const filteredCount = computed(() => sortedProducts.value.length)

  const categoryOptions = computed(() => {
    const categories = new Set(products.value.map(p => p.category))
    return Array.from(categories).map(c => ({ label: c, value: c }))
  })
})
```

### 返回函数的 Getter
```typescript
export const useUserStore = defineStore('user', () => {
  const userMap = ref<Record<string, User>>({})

  // ✅ 返回工厂函数的 getter（不缓存结果）
  const getUserById = computed(() => {
    return (id: string): User | undefined => userMap.value[id]
  })

  const getUsersByRole = computed(() => {
    return (role: UserRole): User[] =>
      Object.values(userMap.value).filter(u => u.role === role)
  })
})

// 组件中使用
const userStore = useUserStore()
const admin = userStore.getUserById('user-123')
```

## 6. Actions 最佳实践

### 异步操作模式
```typescript
export const useDataStore = defineStore('data', () => {
  const items = ref<Item[]>([])
  const loading = ref(false)
  const error = ref<string | null>(null)
  const pagination = ref({ page: 1, pageSize: 20, total: 0 })

  async function fetchItems(params: QueryParams): Promise<void> {
    loading.value = true
    error.value = null
    try {
      const res = await fetchItemsApi(params)
      items.value = res.data.items
      pagination.value = {
        page: res.data.page,
        pageSize: res.data.pageSize,
        total: res.data.total,
      }
    } catch (err) {
      error.value = err instanceof Error ? err.message : '获取数据失败'
      throw err
    } finally {
      loading.value = false
    }
  }

  async function createItem(data: CreateItemParams): Promise<Item> {
    loading.value = true
    error.value = null
    try {
      const res = await createItemApi(data)
      items.value.unshift(res.data)
      return res.data
    } catch (err) {
      error.value = err instanceof Error ? err.message : '创建失败'
      throw err
    } finally {
      loading.value = false
    }
  }

  async function deleteItem(id: string): Promise<void> {
    loading.value = true
    error.value = null
    try {
      await deleteItemApi(id)
      items.value = items.value.filter(item => item.id !== id)
    } catch (err) {
      error.value = err instanceof Error ? err.message : '删除失败'
      throw err
    } finally {
      loading.value = false
    }
  }

  // 乐观更新模式（适用于高频操作）
  async function toggleItemStatus(id: string): Promise<void> {
    const item = items.value.find(i => i.id === id)
    if (!item) return

    const previousStatus = item.status
    // 乐观更新：先更新 UI
    item.status = item.status === 'active' ? 'inactive' : 'active'

    try {
      await toggleStatusApi(id)
    } catch (err) {
      // 回滚
      item.status = previousStatus
      error.value = '更新状态失败'
      throw err
    }
  }
})
```

### 批量操作
```typescript
export const useBatchStore = defineStore('batch', () => {
  const selectedIds = ref<Set<string>>(new Set())

  function toggleSelection(id: string): void {
    const newSet = new Set(selectedIds.value)
    if (newSet.has(id)) {
      newSet.delete(id)
    } else {
      newSet.add(id)
    }
    selectedIds.value = newSet
  }

  function selectAll(ids: string[]): void {
    selectedIds.value = new Set(ids)
  }

  function clearSelection(): void {
    selectedIds.value = new Set()
  }

  async function batchDelete(): Promise<void> {
    const ids = Array.from(selectedIds.value)
    if (ids.length === 0) return

    try {
      await batchDeleteApi(ids)
      clearSelection()
    } catch (error) {
      throw error
    }
  }
})
```

## 7. Store 间通信

### 方式一：在组件中协调（推荐）
```vue
<script setup lang="ts">
import { useUserStore } from '@stores/user'
import { usePermissionStore } from '@stores/permission'

const userStore = useUserStore()
const permissionStore = usePermissionStore()

// 在组件中协调两个 store 的交互
watch(
  () => userStore.currentUser,
  (user) => {
    if (user) {
      permissionStore.loadPermissions(user.role)
    } else {
      permissionStore.clearPermissions()
    }
  }
)
</script>
```

### 方式二：通过 action 参数传递
```typescript
// 不要在 Store A 中直接导入 Store B
// 通过组件层传递需要的数据
export const useOrderStore = defineStore('order', () => {
  async function createOrder(params: CreateOrderParams, userId: string): Promise<void> {
    await createOrderApi({ ...params, userId })
  }
})

// 组件中
const userStore = useUserStore()
const orderStore = useOrderStore()

const handleSubmit = async () => {
  await orderStore.createOrder(formData, userStore.currentUser.id)
}
```

### 方式三：全局协调 Store（复杂场景）
```typescript
// src/stores/coordinator.ts
// 仅在多个 store 需要复杂协调时才创建协调器
import { defineStore } from 'pinia'
import { useUserStore } from './user'
import { usePermissionStore } from './permission'
import { useMenuStore } from './menu'

export const useCoordinatorStore = defineStore('coordinator', () => {
  async function initApp(): Promise<void> {
    const userStore = useUserStore()
    const permissionStore = usePermissionStore()
    const menuStore = useMenuStore()

    await userStore.fetchProfile()
    if (userStore.currentUser) {
      await permissionStore.loadPermissions(userStore.currentUser.role)
      menuStore.buildMenu(permissionStore.permissions)
    }
  }

  function resetAll(): void {
    useUserStore().$reset()
    usePermissionStore().$reset()
    useMenuStore().$reset()
  }

  return { initApp, resetAll }
})
```

## 8. 持久化存储

```typescript
// src/stores/app.ts
import { defineStore } from 'pinia'
import { ref, watch } from 'vue'

export const useAppStore = defineStore('app', () => {
  // 从 localStorage 恢复初始值
  const storedTheme = localStorage.getItem('app:theme')
  const storedLocale = localStorage.getItem('app:locale')
  const storedSidebar = localStorage.getItem('app:sidebarCollapsed')

  const currentTheme = ref<'light' | 'dark'>(
    storedTheme === 'dark' ? 'dark' : 'light'
  )
  const locale = ref(storedLocale ?? 'zh-CN')
  const sidebarCollapsed = ref(storedSidebar === 'true')

  // 持久化：监听变化并写入 localStorage
  watch(currentTheme, (val) => {
    localStorage.setItem('app:theme', val)
  })

  watch(locale, (val) => {
    localStorage.setItem('app:locale', val)
  })

  watch(sidebarCollapsed, (val) => {
    localStorage.setItem('app:sidebarCollapsed', String(val))
  })

  function toggleSidebar(): void {
    sidebarCollapsed.value = !sidebarCollapsed.value
  }

  function setLocale(lang: string): void {
    locale.value = lang
  }

  function $reset(): void {
    currentTheme.value = 'light'
    locale.value = 'zh-CN'
    sidebarCollapsed.value = false
  }

  return {
    currentTheme,
    locale,
    sidebarCollapsed,
    toggleSidebar,
    setLocale,
    $reset,
  }
})
```

### 使用持久化插件
```typescript
// src/stores/plugins/persist.ts
import type { PiniaPluginContext } from 'pinia'

interface PersistOptions {
  key?: string
  storage?: Storage
  paths?: string[]
}

export function createPersistPlugin(
  options: PersistOptions = {}
): (context: PiniaPluginContext) => void {
  const { storage = localStorage } = options

  return ({ store }) => {
    const key = options.key ?? `pinia:${store.$id}`
    const savedState = storage.getItem(key)

    if (savedState) {
      try {
        store.$patch(JSON.parse(savedState))
      } catch {
        storage.removeItem(key)
      }
    }

    store.$subscribe((_, state) => {
      const toPersist = options.paths
        ? options.paths.reduce(
            (acc, path) => {
              acc[path] = state[path]
              return acc
            },
            {} as Record<string, unknown>
          )
        : state

      storage.setItem(key, JSON.stringify(toPersist))
    })
  }
}

// main.ts 中使用
import { createPinia } from 'pinia'
const pinia = createPinia()
pinia.use(createPersistPlugin({ storage: localStorage }))
```

## 9. Store 测试

```typescript
// src/stores/__tests__/user.spec.ts
import { setActivePinia, createPinia } from 'pinia'
import { describe, it, expect, beforeEach, vi } from 'vitest'
import { useUserStore } from '@stores/user'

// Mock API
vi.mock('@api/user', () => ({
  getUserProfile: vi.fn(),
  updateUserProfile: vi.fn(),
  loginApi: vi.fn(),
}))

describe('useUserStore', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
    vi.clearAllMocks()
  })

  it('初始状态：未登录', () => {
    const store = useUserStore()
    expect(store.isLoggedIn).toBe(false)
    expect(store.currentUser).toBeNull()
    expect(store.token).toBe('')
  })

  it('登录成功后更新状态', async () => {
    const { loginApi } = await import('@api/user')
    const mockUser = { id: '1', name: '测试用户', role: 'user' as const }
    const mockToken = 'mock-token-123'

    vi.mocked(loginApi).mockResolvedValue({
      code: 200,
      data: { token: mockToken, user: mockUser },
      message: 'ok',
    })

    const store = useUserStore()
    await store.login('admin', 'password')

    expect(store.isLoggedIn).toBe(true)
    expect(store.token).toBe(mockToken)
    expect(store.currentUser).toEqual(mockUser)
  })

  it('登录失败后状态不变', async () => {
    const { loginApi } = await import('@api/user')
    vi.mocked(loginApi).mockRejectedValue(new Error('密码错误'))

    const store = useUserStore()
    await expect(store.login('admin', 'wrong')).rejects.toThrow('密码错误')

    expect(store.isLoggedIn).toBe(false)
    expect(store.token).toBe('')
  })

  it('退出登录后重置状态', async () => {
    const store = useUserStore()
    store.$patch({
      currentUser: { id: '1', name: '张三', role: 'user' as const },
      token: 'xxx-token',
    })

    store.logout()

    expect(store.isLoggedIn).toBe(false)
    expect(store.currentUser).toBeNull()
    expect(store.token).toBe('')
  })

  it('计算属性 hasPermission 正确判断权限', () => {
    const store = useUserStore()
    store.$patch({
      currentUser: {
        id: '1',
        name: '张三',
        role: 'user',
        permissions: ['user:read', 'user:write'],
      },
    })

    expect(store.hasPermission('user:read')).toBe(true)
    expect(store.hasPermission('admin:delete')).toBe(false)
  })
})
```

## 10. 模块化 Store 设计

```
src/stores/
├── modules/                # 业务模块级的 store
│   ├── user.ts             # 用户相关
│   ├── permission.ts       # 权限相关
│   ├── project.ts          # 项目相关
│   ├── agent.ts            # Agent 相关
│   ├── knowledge.ts        # 知识库相关
│   └── workflow.ts         # 工作流相关
├── ui/                     # UI 状态 store
│   ├── sidebar.ts          # 侧边栏状态
│   ├── modal.ts            # 弹窗状态
│   └── global.ts           # 全局 UI 状态
├── app.ts                  # 应用级 store
├── notification.ts         # 通知 store
├── index.ts                # 统一导出
└── __tests__/              # 测试文件
```

### 统一导出
```typescript
// src/stores/index.ts
export { useUserStore } from './modules/user'
export { usePermissionStore } from './modules/permission'
export { useProjectStore } from './modules/project'
export { useAgentStore } from './modules/agent'
export { useKnowledgeStore } from './modules/knowledge'
export { useWorkflowStore } from './modules/workflow'
export { useSidebarStore } from './ui/sidebar'
export { useModalStore } from './ui/modal'
export { useAppStore } from './app'
export { useNotificationStore } from './notification'
```

## 11. 数据流向原则

```
组件 → dispatch(action) → store.action → API 调用
                                          ↓
组件 ← 响应式读取 ← store.state/getters ← API 响应
```

- 组件只调用 actions，不直接修改 state（除非是表单临时状态）
- Actions 负责所有副作用（API 调用、localStorage 操作等）
- Getters 负责数据派生和计算
- 组件通过 store 的响应式绑定自动更新，无需手动订阅

## 12. 性能优化

```typescript
// 使用 storeToRefs 保持响应式解构
import { storeToRefs } from 'pinia'

const userStore = useUserStore()
const { currentUser, isLoggedIn, userName } = storeToRefs(userStore)
// 现在可以使用 currentUser, isLoggedIn, userName 而不丢失响应性

// actions 可以直接解构（它们不是响应式的）
const { login, logout } = userStore
```

### 避免不必要的响应式转换
```typescript
// ❌ 整个 store 传给 toRefs
const allRefs = toRefs(userStore) // 过度

// ❌ 返回大型列表但不使用 shallowRef
const items = ref<Item[]>([]) // 响应式追踪所有元素

// ✅ 对大型列表使用 shallowRef
const items = shallowRef<Item[]>([])
// 更新时替换整个数组
items.value = [...items.value, newItem]
```
