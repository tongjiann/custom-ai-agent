# Vue Router 路由规范

> 适用于基于 Vue 3 + TypeScript 项目，统一路由配置、命名、导航守卫等规范。

---

## 一、路由文件结构

```
src/router/
├── index.ts              # 路由主文件，创建 router 实例
├── routes.ts             # 所有路由配置（扁平或模块化导入）
├── guards.ts             # 全局导航守卫集合
├── modules/
│   ├── home.ts           # 首页模块路由
│   ├── user.ts           # 用户模块路由
│   └── settings.ts       # 设置模块路由
└── types.ts              # 路由类型扩展（如 meta 字段类型）
```

### 路由主文件 `index.ts`

```typescript
import { createRouter, createWebHistory } from 'vue-router'
import type { RouteRecordRaw } from 'vue-router'
import routes from './routes'
import { setupGuards } from './guards'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: routes as RouteRecordRaw[],
  // 滚动行为
  scrollBehavior(to, from, savedPosition) {
    if (savedPosition) {
      return savedPosition
    }
    if (to.hash) {
      return { el: to.hash, behavior: 'smooth' }
    }
    return { top: 0 }
  }
})

setupGuards(router)

export default router
```

---

## 二、路由命名规范

### 2.1 路径命名（path）

| 规则 | 示例 | 说明 |
|------|------|------|
| 全部小写 | `/user/profile` | 不使用大写字母 |
| 短横线分隔 | `/user-center/order-list` | 多个单词用 `-` 连接 |
| 以 `/` 开头 | `/dashboard` | 根路径起手 |
| 不使用尾部斜杠 | `/users` 而非 `/users/` | 保持整洁 |
| 不用动词 | `/orders` 而非 `/getOrders` | 资源导向 |

```typescript
// 正确
path: '/user-management/role-list'
path: '/ai-agent/conversation/:conversationId'

// 错误
path: '/userManagement/RoleList'
path: '/getUserList'
path: '/users/'
```

### 2.2 路由名称（name）

路由名称使用**大驼峰（PascalCase）**，层级之间用点分隔，确保唯一。

| 模式 | 示例 |
|------|------|
| 一级路由 | `Dashboard`, `Login`, `NotFound` |
| 父子路由 | `User.Profile`, `User.Settings` |
| 深层路由 | `AIAgent.Conversation.Detail` |

```typescript
// 推荐
{
  path: '/ai-agent',
  name: 'AIAgent',
  component: () => import('@/views/ai-agent/index.vue'),
  children: [
    {
      path: 'conversation/:id',
      name: 'AIAgent.Conversation',
      component: () => import('@/views/ai-agent/conversation.vue'),
      children: [
        {
          path: 'detail',
          name: 'AIAgent.Conversation.Detail',
          component: () => import('@/views/ai-agent/conversation/detail.vue')
        }
      ]
    }
  ]
}
```

---

## 三、Route Meta 字段规范

扩展 `RouteMeta` 类型定义：

```typescript
// src/router/types.ts
import 'vue-router'

declare module 'vue-router' {
  interface RouteMeta {
    /** 页面标题，用于 document.title 和面包屑 */
    title?: string
    /** 是否要求登录 */
    requiresAuth?: boolean
    /** 所需角色列表 */
    roles?: string[]
    /** 所需权限码 */
    permissions?: string[]
    /** 是否缓存页面（keep-alive） */
    keepAlive?: boolean
    /** 页面图标 */
    icon?: string
    /** 是否在侧边栏隐藏 */
    hidden?: boolean
    /** 是否固定标签页 */
    affix?: boolean
    /** 面包屑是否隐藏 */
    breadcrumb?: boolean
    /** 页面加载时的过渡动画名称 */
    transition?: string
    /** 是否隐藏导航栏（移动端场景） */
    hideNavBar?: boolean
    /** 是否为全屏页面 */
    fullscreen?: boolean
  }
}
```

### 使用示例

```typescript
const routes = [
  {
    path: '/dashboard',
    name: 'Dashboard',
    component: () => import('@/views/dashboard/index.vue'),
    meta: {
      title: '仪表盘',
      icon: 'dashboard',
      requiresAuth: true,
      keepAlive: true,
      breadcrumb: false
    }
  },
  {
    path: '/user-management/roles',
    name: 'UserManagement.Roles',
    component: () => import('@/views/user-management/roles.vue'),
    meta: {
      title: '角色管理',
      requiresAuth: true,
      permissions: ['user:role:view'],
      roles: ['admin']
    }
  }
]
```

---

## 四、导航守卫

### 4.1 全局守卫 `guards.ts`

```typescript
import type { Router } from 'vue-router'
import NProgress from 'nprogress'
import 'nprogress/nprogress.css'
import { useUserStore } from '@/stores/user'
import { getToken } from '@/utils/auth'

const whiteList = ['/login', '/404', '/401']

export function setupGuards(router: Router) {
  // 路由进度条
  NProgress.configure({ showSpinner: false })

  // 全局前置守卫
  router.beforeEach(async (to, from, next) => {
    NProgress.start()

    // 设置页面标题
    const title = to.meta.title as string
    if (title) {
      document.title = `${title} - 元知 AI 智能体`
    }

    const token = getToken()
    const userStore = useUserStore()

    if (token) {
      if (to.path === '/login') {
        // 已登录，重定向到首页
        next({ path: '/' })
        NProgress.done()
      } else {
        // 检查用户信息是否已加载
        if (!userStore.userInfo) {
          try {
            await userStore.fetchUserInfo()
            // 动态添加有权限的路由
            // await permissionStore.generateRoutes(userStore.roles)

            // 防止动态路由添加后未匹配，重试目标路径
            next({ ...to, replace: true })
          } catch (error) {
            // 获取用户信息失败，强制登出
            await userStore.logout()
            next({ path: '/login', query: { redirect: to.fullPath } })
            NProgress.done()
          }
        } else {
          // 检查权限
          if (to.meta.permissions && !checkPermission(to.meta.permissions as string[])) {
            next({ path: '/401' })
            NProgress.done()
          } else {
            next()
          }
        }
      }
    } else {
      // 未登录
      if (whiteList.includes(to.path)) {
        next()
      } else {
        next({ path: '/login', query: { redirect: to.fullPath } })
        NProgress.done()
      }
    }
  })

  // 全局后置守卫
  router.afterEach(() => {
    NProgress.done()
  })

  // 全局路由错误处理
  router.onError((error) => {
    console.error('Route error:', error)
    NProgress.done()
  })
}

function checkPermission(required: string[]): boolean {
  const userStore = useUserStore()
  const userPermissions = userStore.permissions ?? []
  return required.every((p) => userPermissions.includes(p))
}
```

### 4.2 路由独享守卫

```typescript
{
  path: '/admin',
  component: AdminLayout,
  beforeEnter: (to, from, next) => {
    const userStore = useUserStore()
    if (!userStore.userInfo?.roles?.includes('admin')) {
      next({ path: '/403', replace: true })
      return
    }
    next()
  },
  children: [
    // ...
  ]
}
```

### 4.3 组件内守卫

```typescript
import { onBeforeRouteLeave, onBeforeRouteUpdate } from 'vue-router'
import { ref } from 'vue'

// 离开前确认（防止表单内容丢失）
onBeforeRouteLeave((to, from, next) => {
  if (formDirty.value) {
    // 使用 ElMessageBox 确认
    ElMessageBox.confirm('有未保存的更改，确定要离开吗？', '提示', {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'warning'
    }).then(() => {
      next()
    }).catch(() => {
      next(false)
    })
  } else {
    next()
  }
})

// 路由参数变化时更新组件
onBeforeRouteUpdate(async (to) => {
  const nextId = to.params.id as string
  await fetchUser(nextId)
})
```

---

## 五、路由参数和查询

### 5.1 通过 `useRoute` 和 `useRouter` 获取

```typescript
import { useRoute, useRouter, onBeforeRouteUpdate } from 'vue-router'

const route = useRoute()
const router = useRouter()

// 路由参数
const userId = computed(() => route.params.id as string)

// 查询参数
const page = computed(() => Number(route.query.page) || 1)
const keyword = computed(() => (route.query.keyword as string) || '')

// 响应式监听参数变化
watch(
  () => route.query.keyword,
  (newVal) => {
    fetchData({ keyword: newVal })
  }
)

// 编程式导航
function navigateToDetail(id: string) {
  router.push({
    name: 'User.Detail',
    params: { id },
    query: { from: 'list' }
  })
}

// 替换当前路由（不会增加历史记录）
function updateFilters(filters: Record<string, string>) {
  router.replace({
    query: { ...route.query, ...filters }
  })
}

// 返回上一页
function goBack() {
  if (window.history.length > 1) {
    router.back()
  } else {
    router.replace({ name: 'Home' })
  }
}
```

### 5.2 Props 传参（推荐）

```typescript
// 路由配置
{
  path: '/user/:id',
  name: 'User.Detail',
  component: () => import('@/views/user/detail.vue'),
  props: true  // 将 params 作为 props 传递
}

// 组件中接收
// views/user/detail.vue
const props = defineProps<{
  id: string
}>()

// 使用 props.id 而非 route.params.id
```

---

## 六、路由懒加载

```typescript
// 标准懒加载
const Dashboard = () => import('@/views/dashboard/index.vue')

// 路由中使用
{
  path: '/dashboard',
  name: 'Dashboard',
  component: Dashboard
}

// 内联写法
{
  path: '/reports',
  name: 'Reports',
  component: () => import('@/views/reports/index.vue')
}

// 按模块分组打包（指定 chunkName）
{
  path: '/plan',
  name: 'Plan',
  component: () => import(/* webpackChunkName: "plan-module" */ '@/views/plan/index.vue')
}

// 多个路由共享同一 chunk
const AIModule = () => import(/* webpackChunkName: "ai-module" */ '@/views/ai-agent/index.vue')
const AIConversation = () => import(/* webpackChunkName: "ai-module" */ '@/views/ai-agent/conversation.vue')
```

---

## 七、动态路由

### 7.1 后端控制权限的动态路由添加

```typescript
// stores/permission.ts
import { defineStore } from 'pinia'
import type { RouteRecordRaw } from 'vue-router'
import router from '@/router'

interface PermissionState {
  routes: RouteRecordRaw[]
  addRoutes: RouteRecordRaw[]
}

export const usePermissionStore = defineStore('permission', {
  state: (): PermissionState => ({
    routes: [],
    addRoutes: []
  }),
  actions: {
    // 根据后端返回的菜单数据生成路由
    generateRoutes(roles: string[]) {
      return new Promise<RouteRecordRaw[]>((resolve) => {
        // 从后端获取菜单列表
        fetchMenuList().then((menuList) => {
          const accessedRoutes = filterAsyncRoutes(menuList, roles)
          this.addRoutes = accessedRoutes
          this.routes = [...constantRoutes, ...accessedRoutes]

          // 动态添加路由
          accessedRoutes.forEach((route) => {
            router.addRoute(route)
          })

          // 添加兜底路由（必须放在最后）
          router.addRoute({
            path: '/:pathMatch(.*)*',
            name: 'NotFound',
            component: () => import('@/views/error/404.vue')
          })

          resolve(accessedRoutes)
        })
      })
    },
    // 重置路由
    resetRoutes() {
      this.addRoutes.forEach((route) => {
        if (route.name) {
          router.removeRoute(route.name)
        }
      })
      this.routes = []
      this.addRoutes = []
    }
  }
})
```

### 7.2 递归过滤路由

```typescript
function filterAsyncRoutes(
  routes: MenuItem[],
  roles: string[]
): RouteRecordRaw[] {
  const result: RouteRecordRaw[] = []

  routes.forEach((menu) => {
    // 检查角色权限
    if (!hasPermission(menu, roles)) return

    const route: RouteRecordRaw = {
      path: menu.path,
      name: menu.name,
      redirect: menu.redirect,
      component: menu.component === 'Layout'
        ? Layout
        : loadView(menu.component),
      meta: {
        title: menu.title,
        icon: menu.icon,
        keepAlive: menu.keepAlive,
        hidden: menu.hidden
      }
    }

    // 递归处理子路由
    if (menu.children && menu.children.length > 0) {
      route.children = filterAsyncRoutes(menu.children, roles)
    }

    result.push(route)
  })

  return result
}

// 动态导入视图组件
function loadView(view: string) {
  if (!view) return null
  // 匹配 /src/views 下的 .vue 文件
  const modules = import.meta.glob('@/views/**/*.vue')
  const key = `/src/views/${view}.vue`
  return modules[key] || modules[key.replace('.vue', '/index.vue')]
}
```

---

## 八、嵌套路由

```typescript
// 典型后台管理布局：侧边栏 + 主内容区
{
  path: '/',
  component: Layout,
  redirect: '/dashboard',
  children: [
    {
      path: 'dashboard',
      name: 'Dashboard',
      component: () => import('@/views/dashboard/index.vue'),
      meta: { title: '仪表盘', icon: 'dashboard' }
    }
  ]
}

// 三级嵌套示例
{
  path: '/ai-agent',
  component: () => import('@/layout/agent-layout.vue'),
  redirect: { name: 'AIAgent.List' },
  children: [
    {
      path: 'list',
      name: 'AIAgent.List',
      component: () => import('@/views/ai-agent/list.vue'),
      meta: { title: '智能体列表' }
    },
    {
      path: ':id',
      name: 'AIAgent.Detail',
      redirect: { name: 'AIAgent.Detail.Overview' },
      component: () => import('@/views/ai-agent/detail-layout.vue'),
      children: [
        {
          path: 'overview',
          name: 'AIAgent.Detail.Overview',
          component: () => import('@/views/ai-agent/overview.vue'),
          meta: { title: '概览' }
        },
        {
          path: 'settings',
          name: 'AIAgent.Detail.Settings',
          component: () => import('@/views/ai-agent/settings.vue'),
          meta: { title: '设置' }
        }
      ]
    }
  ]
}
```

---

## 九、过渡动画

```typescript
// App.vue 或主布局组件
<template>
  <router-view v-slot="{ Component, route }">
    <transition
      :name="(route.meta.transition as string) || 'fade-transform'"
      mode="out-in"
      appear
    >
      <keep-alive :include="cachedViews">
        <component :is="Component" :key="route.fullPath" />
      </keep-alive>
    </transition>
  </router-view>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { useTagsViewStore } from '@/stores/tags-view'

const tagsViewStore = useTagsViewStore()
const cachedViews = computed(() => tagsViewStore.cachedViews)
</script>
```

---

## 十、类型安全编程式导航

```typescript
// 包装常用导航方法，提供类型安全
export function useTypedRouter() {
  const router = useRouter()

  return {
    /** 通过名称跳转 */
    goByName(name: string, options?: {
      params?: Record<string, string>
      query?: Record<string, string>
    }) {
      router.push({ name, ...options })
    },
    /** 前往登录页并记录来源 */
    goLogin(redirect?: string) {
      router.push({
        name: 'Login',
        query: { redirect: redirect || window.location.pathname }
      })
    },
    /** 返回上一页或跳转默认页 */
    goBackOrHome() {
      if (window.history.length > 1) {
        router.back()
      } else {
        router.replace({ name: 'Home' })
      }
    },
    /** 打开外部链接 */
    openExternal(url: string) {
      window.open(url, '_blank', 'noopener,noreferrer')
    }
  }
}
```

---

## 十一、常见模式与最佳实践

### 11.1 多 Tab 浏览器标题恢复

```typescript
// 使用 document.visibilitychange 同步多 Tab 标题
document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    document.title = '后台运行中…'
  } else {
    const route = router.currentRoute.value
    document.title = `${route.meta.title || '首页'} - 元知 AI`
  }
})
```

### 11.2 路由切换时取消未完成请求

```typescript
import { onBeforeRouteLeave } from 'vue-router'
import { AbortController } from '@utils/abort-controller'

let abortController: AbortController | null = null

async function fetchData() {
  abortController?.abort()
  abortController = new AbortController()
  try {
    const res = await api.get('/data', { signal: abortController.signal })
    // handle response
  } catch (err) {
    if ((err as Error).name !== 'AbortError') {
      console.error(err)
    }
  }
}

onBeforeRouteLeave((_to, _from, next) => {
  abortController?.abort()
  next()
})
```

### 11.3 路由过渡预加载

```typescript
// 鼠标悬停时预加载路由 chunk
import { useRouter } from 'vue-router'

const router = useRouter()

function preloadRoute(name: string) {
  const route = router.resolve({ name })
  // 预加载目标路由的组件
  if (route.matched.length > 0) {
    const lastMatch = route.matched[route.matched.length - 1]
    if (typeof lastMatch.components?.default === 'function') {
      ;(lastMatch.components.default as () => Promise<unknown>)()
    }
  }
}
```

---

## 十二、Vite 环境路由配置说明

```typescript
// 开发/生产环境配置
const router = createRouter({
  // history 模式需要在服务器做 fallback 配置
  history: createWebHistory(import.meta.env.BASE_URL),

  // 或使用 hash 模式（兼容性更好，无需服务端配置）
  // history: createWebHashHistory(),

  routes: [
    // 若使用 hash，所有 path 不变，URL 中自动添加 #
    // http://localhost:5173/#/user/profile
  ]
})
```

### 总结清单

- [ ] 路由名称使用 PascalCase 层级命名
- [ ] 路径使用全小写短横线分隔
- [ ] 需要权限的路由配置 `meta.requiresAuth`
- [ ] 大页面使用懒加载
- [ ] 同类路由使用 `webpackChunkName` 分组
- [ ] 在 `beforeEach` 中处理登录与权限检查
- [ ] 页面标题在守卫中统一设置
- [ ] 使用 `keep-alive` 缓存列表等高频页面
- [ ] 离开表单页面前检查是否有未保存数据
- [ ] 使用 `router-link` 替代手动路径拼接
- [ ] 动态路由添加时先检查是否已存在
- [ ] 404/403 等错误页面必须配置
