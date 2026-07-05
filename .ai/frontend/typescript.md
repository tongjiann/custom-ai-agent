# TypeScript 开发规范

## 1. 编译配置

### tsconfig.json 严格模式
项目必须启用 TypeScript 严格模式，确保类型安全。

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,
    "isolatedModules": true,
    "resolveJsonModule": true,
    "esModuleInterop": true,
    "moduleResolution": "bundler",
    "target": "ESNext",
    "module": "ESNext",
    "lib": ["ESNext", "DOM", "DOM.Iterable"],
    "skipLibCheck": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src/**/*.ts", "src/**/*.tsx", "src/**/*.vue"],
  "exclude": ["node_modules", "dist"]
}
```

### 关键配置说明
| 配置项 | 作用 |
|--------|------|
| `strict: true` | 启用所有严格类型检查，包括 strictNullChecks、noImplicitAny 等 |
| `noUncheckedIndexedAccess` | 索引访问必须处理 undefined，如 `arr[0]` 可能为 undefined |
| `isolatedModules` | 确保每个文件可独立转译，与 Vite/esbuild 兼容 |
| `moduleResolution: "bundler"` | 支持 package.json exports 字段，适配现代打包工具 |

## 2. Interface vs Type

### 使用规则
- 描述对象形状、组件 Props、API 响应 → 优先使用 `interface`
- 联合类型、交叉类型、映射类型、元组 → 使用 `type`
- 需要声明合并的场景 → 使用 `interface`

```typescript
// ✅ interface：对象的形状定义
export interface User {
  id: string
  name: string
  email: string
  role: UserRole
  createdAt: string
}

// ✅ type：联合类型
export type Status = 'idle' | 'loading' | 'success' | 'error'

// ✅ type：组合类型
export type ApiResponse<T> = {
  code: number
  data: T
  message: string
}

// ✅ type：交叉类型
export type UserWithPermissions = User & {
  permissions: Permission[]
}

// ✅ type：函数签名
export type AsyncAction<T = void> = () => Promise<T>

// ✅ interface：可扩展的对象类型
export interface PaginatedResponse<T> {
  items: T[]
  total: number
  page: number
  pageSize: number
}

// 通过继承扩展
export interface UserResponse extends PaginatedResponse<User> {
  roleStats: Record<UserRole, number>
}
```

### 避免使用 `any`
禁止使用 `any`，优先使用 `unknown` 并在使用时做类型收窄。

```typescript
// ❌ 禁止
const data: any = JSON.parse(response)

// ✅ 使用 unknown + 类型守卫
const data: unknown = JSON.parse(response)
if (isUser(data)) {
  console.log(data.name)
}

// ✅ 使用泛型约束
function parseJSON<T>(raw: string, guard: (value: unknown) => value is T): T {
  const parsed: unknown = JSON.parse(raw)
  if (!guard(parsed)) {
    throw new Error('数据格式错误')
  }
  return parsed
}
```

## 3. 类型守卫

```typescript
// typeof 守卫
function formatValue(value: string | number): string {
  if (typeof value === 'number') {
    return value.toFixed(2)
  }
  return value.trim()
}

// instanceof 守卫
function handleError(error: Error | CustomError): string {
  if (error instanceof CustomError) {
    return `[${error.code}] ${error.message}`
  }
  return error.message
}

// 自定义类型守卫
export interface ApiError {
  status: number
  message: string
  errors?: Record<string, string[]>
}

export function isApiError(value: unknown): value is ApiError {
  return (
    typeof value === 'object' &&
    value !== null &&
    'status' in value &&
    typeof (value as ApiError).status === 'number' &&
    'message' in value
  )
}

// 使用
try {
  await someApiCall()
} catch (error: unknown) {
  if (isApiError(error)) {
    showToast(error.message) // 类型安全
  } else {
    showToast('未知错误')
  }
}

// in 操作符守卫
interface Dog { bark(): void; name: string }
interface Cat { meow(): void; name: string }

function makeSound(animal: Dog | Cat): void {
  if ('bark' in animal) {
    animal.bark()
  } else {
    animal.meow()
  }
}

// 辨识联合类型（Discriminated Union）
interface SuccessResult {
  status: 'success'
  data: User[]
  total: number
}

interface ErrorResult {
  status: 'error'
  message: string
  code: number
}

type SearchResult = SuccessResult | ErrorResult

function handleResult(result: SearchResult): void {
  switch (result.status) {
    case 'success':
      console.log(result.data.length) // User[].length
      break
    case 'error':
      console.error(result.code) // number
      break
  }
}
```

## 4. 泛型

### 基础泛型
```typescript
// 泛型函数
function firstElement<T>(arr: T[]): T | undefined {
  return arr[0]
}

const num = firstElement([1, 2, 3])     // number | undefined
const str = firstElement(['a', 'b'])    // string | undefined

// 泛型约束
interface HasId {
  id: string | number
}

function findById<T extends HasId>(items: T[], id: T['id']): T | undefined {
  return items.find(item => item.id === id)
}

// 泛型默认值
interface PageParams<T = Record<string, never>> {
  page: number
  pageSize: number
  sort?: string
  filter?: T
}

// 多个泛型参数
function mergeRecords<K extends string, V>(
  records: Record<K, V>,
  key: K,
  value: V
): Record<K, V> {
  return { ...records, [key]: value }
}
```

### 高级泛型模式
```typescript
// 条件类型
type IsString<T> = T extends string ? '是字符串' : '不是字符串'
type A = IsString<string> // '是字符串'
type B = IsString<number> // '不是字符串'

// infer 关键字
type ReturnOf<T> = T extends (...args: any[]) => infer R ? R : never
type FetchReturn = ReturnOf<typeof fetchUsers> // User[]

type PromiseType<T> = T extends Promise<infer U> ? U : never
type User = PromiseType<Promise<User>> // User

// 模板字面量类型
type EventName = `on${Capitalize<string>}`
type ClickEvent = `on${'click'}` // 'onClick'

// 映射类型（Mapped Types）
type ReadonlyUser = {
  readonly [K in keyof User]: User[K]
}

type Nullable<T> = {
  [K in keyof T]: T[K] | null
}

type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K]
}
```

## 5. 工具类型

### 内置工具类型
```typescript
interface User {
  id: string
  name: string
  email: string
  role: 'admin' | 'user'
  createdAt: string
}

// Partial：所有属性可选
type UserUpdate = Partial<User>

// Required：所有属性必填
type UserRequired = Required<User>

// Pick：选取部分属性
type UserBasic = Pick<User, 'id' | 'name'>

// Omit：排除部分属性
type UserWithoutId = Omit<User, 'id'>

// Readonly：所有属性只读
type ReadonlyUser = Readonly<User>

// Record：构建对象类型
type UserMap = Record<string, User>

// Extract：提取联合类型中符合条件的
type AdminRole = Extract<'admin' | 'user' | 'guest', 'admin'>

// Exclude：排除联合类型中符合条件的
type NonAdminRole = Exclude<'admin' | 'user' | 'guest', 'admin'>

// NonNullable：排除 null 和 undefined
type NonNullUser = NonNullable<User | null | undefined>

// ReturnType：获取函数返回值类型
type FetchResult = ReturnType<typeof fetchUsers>

// Parameters：获取函数参数类型
type FetchParams = Parameters<typeof fetchUsers>

// Awaited：获取 Promise 包裹的类型
type UserType = Awaited<ReturnType<typeof fetchUser>>

// InstanceType：获取类实例类型
type StoreInstance = InstanceType<typeof UserStore>
```

### 自定义工具类型
```typescript
// 深度 Partial
export type DeepPartial<T> = {
  [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K]
}

// 深度 Required
export type DeepRequired<T> = {
  [K in keyof T]-?: T[K] extends object ? DeepRequired<T[K]> : T[K]
}

// 至少包含一个属性
export type AtLeastOne<T, U = { [K in keyof T]: Pick<T, K> }> = Partial<T> &
  U[keyof U]

// 非空断言类型（用于 filter 后的数组）
export type NonNullableFields<T, K extends keyof T> = Omit<T, K> & {
  [P in K]-?: NonNullable<T[P]>
}

// 将指定字段变为必填
export type WithRequired<T, K extends keyof T> = Omit<T, K> &
  Required<Pick<T, K>>

// 表单错误记录类型
export type FormErrors<T> = Partial<Record<keyof T, string>>

// 分页参数
export interface PaginationParams {
  page: number
  pageSize: number
  sortField?: string
  sortOrder?: 'asc' | 'desc'
}

// 分页响应
export interface PaginationResult<T> {
  items: T[]
  total: number
  page: number
  pageSize: number
  totalPages: number
}
```

## 6. 枚举

### 优先使用联合类型代替 enum
在大多数场景下，联合类型比 const enum 更简单且没有额外的运行时开销。

```typescript
// ✅ 推荐：字符串联合类型
export type UserRole = 'admin' | 'user' | 'guest'

// 配合常量映射使用
export const USER_ROLE_MAP: Record<UserRole, string> = {
  admin: '管理员',
  user: '普通用户',
  guest: '访客',
} as const

// ✅ 推荐：常量数组 + 类型推导
export const STATUS_LIST = ['pending', 'processing', 'completed', 'failed'] as const
export type Status = (typeof STATUS_LIST)[number]

// 需要枚举值的双向映射时，可以使用 enum
export enum Permission {
  READ = 1,
  WRITE = 2,
  DELETE = 4,
  ADMIN = 8,
}

// 只有在明确需要 const enum 性能优化时才使用
// const enum 不会生成运行时代码
export const enum LogLevel {
  DEBUG = 0,
  INFO = 1,
  WARN = 2,
  ERROR = 3,
}
```

### 枚举替代模式
```typescript
// ✅ 使用 as const 对象替代 enum
export const ORDER_STATUS = {
  PENDING: 'pending',
  SHIPPED: 'shipped',
  DELIVERED: 'delivered',
  CANCELLED: 'cancelled',
} as const

export type OrderStatus = (typeof ORDER_STATUS)[keyof typeof ORDER_STATUS]

// 遍历所有状态
const allStatuses = Object.values(ORDER_STATUS) // readonly string[]

// 类型安全的状态文本映射
export const ORDER_STATUS_TEXT: Record<OrderStatus, string> = {
  [ORDER_STATUS.PENDING]: '待发货',
  [ORDER_STATUS.SHIPPED]: '运输中',
  [ORDER_STATUS.DELIVERED]: '已签收',
  [ORDER_STATUS.CANCELLED]: '已取消',
}
```

## 7. 路径别名

### Vite 配置
```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import { resolve } from 'path'

export default defineConfig({
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
      '@components': resolve(__dirname, 'src/components'),
      '@views': resolve(__dirname, 'src/views'),
      '@stores': resolve(__dirname, 'src/stores'),
      '@composables': resolve(__dirname, 'src/composables'),
      '@utils': resolve(__dirname, 'src/utils'),
      '@api': resolve(__dirname, 'src/api'),
      '@assets': resolve(__dirname, 'src/assets'),
      '@types': resolve(__dirname, 'src/types'),
    },
  },
})
```

### tsconfig 同步配置
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@views/*": ["src/views/*"],
      "@stores/*": ["src/stores/*"],
      "@composables/*": ["src/composables/*"],
      "@utils/*": ["src/utils/*"],
      "@api/*": ["src/api/*"],
      "@assets/*": ["src/assets/*"],
      "@types/*": ["src/types/*"]
    }
  }
}
```

### 导入规范
```typescript
// ✅ 使用路径别名
import { useUserStore } from '@stores/user'
import UserCard from '@components/user/UserCard.vue'
import { formatDate } from '@utils/date'
import type { User } from '@types/user'

// ✅ 相对路径仅在同级或上一级目录使用
import { helper } from './helper'
import { constants } from '../constants'

// ❌ 避免深层相对路径
// import UserCard from '../../../components/user/UserCard.vue'
```

## 8. 类型导入

### type 关键字修饰
```typescript
// ✅ 仅用于类型的导入添加 type 关键字，有利于编译优化
import { ref, computed, type Ref, type ComputedRef } from 'vue'
import type { User, CreateUserParams } from '@types/user'
import { fetchUsers } from '@api/user'  // 值的导入不需要 type

// ✅ 导入语句分组排序
// 1. Vue 核心库
import { ref, onMounted, type Ref } from 'vue'

// 2. 第三方库
import { debounce } from 'lodash-es'
import type { AxiosResponse } from 'axios'

// 3. 项目内类型导入
import type { User, PaginationParams } from '@types/user'

// 4. 项目内模块导入
import { useUserStore } from '@stores/user'
import { fetchUserList } from '@api/user'
```

## 9. 声明文件

### 全局类型声明
```typescript
// src/types/global.d.ts

// 环境变量类型
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_APP_TITLE: string
  readonly VITE_API_BASE_URL: string
  readonly VITE_APP_VERSION: string
  readonly VITE_ENABLE_MOCK: string
}

interface ImportMeta {
  readonly env: ImportMetaEnv
}

// 全局类型扩展
declare global {
  interface Window {
    __APP_VERSION__: string
    __BUILD_TIME__: string
  }
}

export {}
```

### 模块补充声明
```typescript
// src/types/modules.d.ts

// 为缺失类型的第三方库补充声明
declare module '*.vue' {
  import type { DefineComponent } from 'vue'
  const component: DefineComponent<
    Record<string, unknown>,
    Record<string, unknown>,
    unknown
  >
  export default component
}

declare module '*.svg?component' {
  import type { DefineComponent } from 'vue'
  const component: DefineComponent
  export default component
}

declare module '*.scss' {
  const content: Record<string, string>
  export default content
}

declare module '*.css' {
  const content: Record<string, string>
  export default content
}
```

### 模块增强
```typescript
// src/types/vue-router.d.ts
import 'vue-router'

declare module 'vue-router' {
  interface RouteMeta {
    /** 页面标题 */
    title?: string
    /** 是否需要认证 */
    requiresAuth?: boolean
    /** 页面权限码 */
    permission?: string
    /** 是否缓存 */
    keepAlive?: boolean
    /** 页面图标 */
    icon?: string
    /** 隐藏在导航中 */
    hidden?: boolean
  }
}
```

## 10. satisfies 关键字

```typescript
// ✅ TypeScript 4.9+ 的 satisfies 关键字
// 既保留字面量类型，又进行类型检查

const routes = [
  { path: '/', name: 'Home', component: () => import('@views/HomeView.vue') },
  { path: '/user', name: 'User', component: () => import('@views/UserView.vue'), meta: { requiresAuth: true } },
] as const satisfies RouteRecordRaw[]

// routes 中的每个元素保留了字面量类型
// 同时保证了它们满足 RouteRecordRaw 类型

// 另一个常用场景：配置对象
const APP_CONFIG = {
  title: 'AI Agent Platform',
  version: '1.0.0',
  apiBaseUrl: 'https://api.example.com',
  features: {
    darkMode: true,
    notifications: true,
    export: false,
  },
} as const satisfies Record<string, unknown>
```

## 11. const 断言

```typescript
// as const 确保不可变性和字面量类型

export const ERROR_CODES = {
  NETWORK_ERROR: 10001,
  UNAUTHORIZED: 10002,
  FORBIDDEN: 10003,
  NOT_FOUND: 10004,
  VALIDATION_ERROR: 10005,
} as const

// 类型：{ readonly NETWORK_ERROR: 10001; readonly UNAUTHORIZED: 10002; ... }
// 而不是：{ NETWORK_ERROR: number; UNAUTHORIZED: number; ... }

// 从常量推导类型
export type ErrorCode = (typeof ERROR_CODES)[keyof typeof ERROR_CODES]
// 类型：10001 | 10002 | 10003 | 10004 | 10005

// 用对象值构建 Map
export const ERROR_MESSAGE_MAP = new Map<ErrorCode, string>([
  [ERROR_CODES.NETWORK_ERROR, '网络连接失败，请检查网络'],
  [ERROR_CODES.UNAUTHORIZED, '登录已过期，请重新登录'],
  [ERROR_CODES.FORBIDDEN, '无权限访问该资源'],
  [ERROR_CODES.NOT_FOUND, '请求的资源不存在'],
  [ERROR_CODES.VALIDATION_ERROR, '参数校验失败'],
])
```

## 12. 常用类型模式

### API 响应类型
```typescript
// 统一响应结构
export interface ApiResponse<T = unknown> {
  code: number
  data: T
  message: string
  traceId?: string
}

// 分页请求参数
export interface PageQuery {
  page: number
  pageSize: number
}

// 排序参数
export interface SortQuery {
  sortField?: string
  sortOrder?: 'asc' | 'desc'
}

// 完整查询参数
export interface QueryParams<T = Record<string, unknown>>
  extends PageQuery, SortQuery {
  keyword?: string
  filters?: T
  startTime?: string
  endTime?: string
}
```

### 表单类型
```typescript
export interface FormState<T = Record<string, unknown>> {
  model: T
  errors: FormErrors<T>
  submitting: boolean
  touched: Partial<Record<keyof T, boolean>>
}

export interface FormRules<T> {
  [K in keyof T]?: Array<{
    required?: boolean
    message?: string
    trigger?: 'blur' | 'change'
    validator?: (value: T[K]) => boolean | string
    pattern?: RegExp
    min?: number
    max?: number
  }>
}
```

### 工具函数类型
```typescript
// 深合并函数类型
export type DeepMerge<A, B> = {
  [K in keyof A | keyof B]: K extends keyof B
    ? K extends keyof A
      ? A[K] extends object
        ? B[K] extends object
          ? DeepMerge<A[K], B[K]>
          : B[K]
        : B[K]
      : B[K]
    : K extends keyof A
      ? A[K]
      : never
}
```

## 13. 类型命名约定

| 类别 | 命名规则 | 示例 |
|------|----------|------|
| Interface | PascalCase，可选 `I` 前缀（不推荐） | `User`, `ApiResponse<T>` |
| Type (对象) | PascalCase | `UserRole`, `Status` |
| Type (函数) | PascalCase, `Handler`/`Fn` 后缀 | `OnSubmit`, `ClickHandler` |
| Enum | PascalCase | `Permission`, `LogLevel` |
| 泛型参数 | 单字母大写，有意义的用 PascalCase | `T`, `K`, `V`, `TData` |

## 14. 避免模式

```typescript
// ❌ 使用 any
const data: any = getData()

// ❌ 使用类型断言绕过检查（除非有充足理由）
const user = data as User

// ❌ 使用 ! 非空断言（不安全）
const name = user!.name

// ❌ 函数返回类型不明确
function fetchData(params: any) {
  return axios.get('/api/data', params)
}

// ✅ 显式标注返回类型
async function fetchData(params: QueryParams): Promise<ApiResponse<User[]>> {
  return axios.get('/api/data', { params })
}

// ❌ 过度使用可选链
const value = obj?.prop1?.prop2?.prop3

// ✅ 提前校验或使用工具函数
if (!obj) return defaultValue
const value = obj.prop1.prop2.prop3
```
