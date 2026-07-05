# API 接口调用规范

## 1. Axios 实例配置

### 创建请求实例
```typescript
// src/api/request.ts
import axios, {
  type AxiosInstance,
  type AxiosRequestConfig,
  type AxiosResponse,
  type InternalAxiosRequestConfig,
} from 'axios'
import { useUserStore } from '@stores/user'
import { router } from '@/router'
import { showToast } from '@/utils/toast'

// 响应体结构
export interface ApiResponse<T = unknown> {
  code: number
  data: T
  message: string
  traceId?: string
}

// 创建 Axios 实例
const instance: AxiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json',
  },
  withCredentials: true, // 跨域请求携带 cookie
})

// ==================== 请求拦截器 ====================
instance.interceptors.request.use(
  (config: InternalAxiosRequestConfig) => {
    const userStore = useUserStore()

    // 添加 token
    if (userStore.token) {
      config.headers.Authorization = `Bearer ${userStore.token}`
    }

    // 添加请求时间戳（防止缓存）
    if (config.method === 'get') {
      config.params = {
        ...config.params,
        _t: Date.now(),
      }
    }

    return config
  },
  (error) => {
    return Promise.reject(error)
  }
)

// ==================== 响应拦截器 ====================
instance.interceptors.response.use(
  (response: AxiosResponse<ApiResponse>) => {
    const { data } = response
    const { code, message: msg } = data

    // 业务状态码处理
    if (code === 200 || code === 0) {
      return response
    }

    // 特定业务错误处理
    switch (code) {
      case 401:
        handleUnauthorized()
        break
      case 403:
        showToast('无权限访问', 'error')
        break
      case 404:
        showToast('请求的资源不存在', 'error')
        break
      case 500:
        showToast(msg || '服务器内部错误', 'error')
        break
      default:
        showToast(msg || '请求失败', 'error')
    }

    return Promise.reject(new ApiBusinessError(code, msg))
  },
  async (error) => {
    if (axios.isCancel(error)) {
      console.log('请求已取消:', error.message)
      return Promise.reject(error)
    }

    const { response, config } = error

    if (!response) {
      showToast('网络连接失败，请检查网络', 'error')
      return Promise.reject(new ApiNetworkError('网络连接失败'))
    }

    const { status } = response

    switch (status) {
      case 401:
        handleUnauthorized()
        break
      case 403:
        showToast('拒绝访问', 'error')
        break
      case 404:
        showToast('请求地址不存在', 'error')
        break
      case 408:
        showToast('请求超时', 'error')
        break
      case 500:
        showToast('服务器错误', 'error')
        break
      case 502:
        showToast('服务暂不可用', 'error')
        break
      default:
        showToast(`请求失败 (${status})`, 'error')
    }

    return Promise.reject(new ApiHttpError(status, response.statusText))
  }
)

// ==================== 自定义错误类 ====================
export class ApiBusinessError extends Error {
  code: number
  constructor(code: number, message: string) {
    super(message)
    this.name = 'ApiBusinessError'
    this.code = code
  }
}

export class ApiNetworkError extends Error {
  constructor(message: string) {
    super(message)
    this.name = 'ApiNetworkError'
  }
}

export class ApiHttpError extends Error {
  status: number
  constructor(status: number, message: string) {
    super(message)
    this.name = 'ApiHttpError'
    this.status = status
  }
}

// ==================== 未授权处理 ====================
let isRefreshing = false
let pendingRequests: Array<(token: string) => void> = []

function handleUnauthorized(): void {
  const userStore = useUserStore()
  userStore.logout()
  router.push({ path: '/login', query: { redirect: router.currentRoute.value.fullPath } })
  showToast('登录已过期，请重新登录', 'error')
}

// ==================== 导出请求实例 ====================
export { instance as request }
```

## 2. Token 刷新机制

```typescript
// src/api/tokenRefresh.ts
import { request, ApiBusinessError } from './request'
import type { AxiosRequestConfig } from 'axios'
import { useUserStore } from '@stores/user'

let isRefreshing = false
let refreshSubscribers: Array<(token: string) => void> = []

function subscribeTokenRefresh(callback: (token: string) => void): void {
  refreshSubscribers.push(callback)
}

function onTokenRefreshed(token: string): void {
  refreshSubscribers.forEach((callback) => callback(token))
  refreshSubscribers = []
}

async function refreshToken(): Promise<string> {
  const userStore = useUserStore()
  const refreshToken = localStorage.getItem('refresh_token')

  if (!refreshToken) {
    throw new ApiBusinessError(401, '无刷新令牌')
  }

  try {
    const response = await axios.post('/api/auth/refresh', null, {
      headers: { Authorization: `Bearer ${refreshToken}` },
    })

    const newToken = response.data.data.token
    userStore.token = newToken
    localStorage.setItem('refresh_token', response.data.data.refreshToken)
    return newToken
  } catch (error) {
    userStore.logout()
    throw error
  }
}

// request 实例的 token 刷新拦截器
request.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config as AxiosRequestConfig & { _retry?: boolean }

    if (error.response?.status === 401 && !originalRequest._retry) {
      if (isRefreshing) {
        // 正在刷新 token，将请求加入等待队列
        return new Promise((resolve) => {
          subscribeTokenRefresh((token: string) => {
            originalRequest.headers = originalRequest.headers || {}
            originalRequest.headers.Authorization = `Bearer ${token}`
            resolve(request(originalRequest))
          })
        })
      }

      originalRequest._retry = true
      isRefreshing = true

      try {
        const newToken = await refreshToken()
        onTokenRefreshed(newToken)

        originalRequest.headers = originalRequest.headers || {}
        originalRequest.headers.Authorization = `Bearer ${newToken}`
        return request(originalRequest)
      } catch (refreshError) {
        return Promise.reject(refreshError)
      } finally {
        isRefreshing = false
      }
    }

    return Promise.reject(error)
  }
)
```

## 3. 请求取消

```typescript
// src/api/request.ts 补充

import axios, { type Canceler } from 'axios'

/**
 * 获取一个新的取消令牌和取消函数
 */
export function createCancelToken(): { signal: AbortSignal; cancel: () => void } {
  const controller = new AbortController()
  return {
    signal: controller.signal,
    cancel: () => controller.abort('请求已取消'),
  }
}

/**
 * 可取消的请求包装器
 */
export function createCancellableRequest() {
  let controller: AbortController | null = null

  function request<T>(config: AxiosRequestConfig): Promise<T> {
    controller?.abort()
    controller = new AbortController()

    return instance({
      ...config,
      signal: controller.signal,
    }).then((res) => res.data)
  }

  function cancel(): void {
    controller?.abort('请求已取消')
    controller = null
  }

  return { request, cancel }
}
```

```vue
<!-- 组件中使用 -->
<script setup lang="ts">
import { onBeforeUnmount } from 'vue'
import { createCancellableRequest } from '@api/request'

const { request, cancel } = createCancellableRequest()

const loadData = async () => {
  const data = await request<ApiResponse<User[]>>({
    method: 'GET',
    url: '/api/users',
    params: { page: 1, pageSize: 20 },
  })
}

onBeforeUnmount(() => {
  cancel() // 组件卸载时取消正在进行的请求
})
</script>
```

## 4. 重试机制

```typescript
// src/api/retry.ts
import type { AxiosError } from 'axios'
import { request } from './request'

interface RetryConfig {
  /** 最大重试次数 */
  maxRetries?: number
  /** 重试间隔（毫秒）或计算函数 */
  retryDelay?: number | ((attempt: number) => number)
  /** 哪些 HTTP 状态码触发重试 */
  retryStatusCodes?: number[]
  /** 重试条件判断 */
  shouldRetry?: (error: AxiosError) => boolean
}

const defaultConfig: Required<Omit<RetryConfig, 'shouldRetry'>> & {
  shouldRetry?: RetryConfig['shouldRetry']
} = {
  maxRetries: 3,
  retryDelay: (attempt: number) => Math.min(1000 * Math.pow(2, attempt), 10000),
  retryStatusCodes: [408, 500, 502, 503, 504],
}

/**
 * 为请求实例添加重试拦截器
 */
export function setupRetryInterceptor(config: RetryConfig = {}): void {
  const { maxRetries, retryDelay, retryStatusCodes, shouldRetry } = {
    ...defaultConfig,
    ...config,
  }

  request.interceptors.response.use(
    (response) => response,
    async (error: AxiosError) => {
      const axiosConfig = error.config as import('axios').InternalAxiosRequestConfig & {
        _retryCount?: number
      }

      if (!axiosConfig) {
        return Promise.reject(error)
      }

      // 初始化重试计数
      if (axiosConfig._retryCount === undefined) {
        axiosConfig._retryCount = 0
      }

      // 判断是否需要重试
      const needRetry =
        axiosConfig._retryCount < maxRetries &&
        (shouldRetry?.(error) ??
          (error.response
            ? retryStatusCodes.includes(error.response.status)
            : true)) // 网络错误默认重试

      if (!needRetry) {
        return Promise.reject(error)
      }

      axiosConfig._retryCount++

      // 计算等待时间
      const delay =
        typeof retryDelay === 'function'
          ? retryDelay(axiosConfig._retryCount)
          : retryDelay

      console.warn(
        `请求失败，第 ${axiosConfig._retryCount} 次重试，等待 ${delay}ms`,
        error.message
      )

      await new Promise((resolve) => setTimeout(resolve, delay))

      return request(axiosConfig)
    }
  )
}

// main.ts 中调用
// setupRetryInterceptor()
```

## 5. API 模块组织

### 目录结构
```
src/api/
├── request.ts                   # Axios 实例、拦截器
├── tokenRefresh.ts              # Token 刷新
├── retry.ts                     # 重试逻辑
├── modules/                     # 按业务模块划分
│   ├── auth.ts                  # 认证模块
│   ├── user.ts                  # 用户模块
│   ├── agent.ts                 # Agent 模块
│   ├── knowledge.ts             # 知识库模块
│   ├── workflow.ts              # 工作流模块
│   ├── file.ts                  # 文件上传模块
│   └── common.ts                # 公共接口
├── types/                       # 接口类型定义
│   ├── auth.ts
│   ├── user.ts
│   ├── agent.ts
│   └── common.ts
└── index.ts                     # 统一导出
```

### 模块示例
```typescript
// src/api/modules/user.ts
import { request } from '@api/request'
import type { ApiResponse } from '@api/request'
import type {
  User,
  CreateUserParams,
  UpdateUserParams,
  UserQueryParams,
  PaginatedResult,
} from '@api/types/user'

export function getUserList(params: UserQueryParams): Promise<ApiResponse<PaginatedResult<User>>> {
  return request.get('/api/v1/users', { params }).then((res) => res.data)
}

export function getUserById(id: string): Promise<ApiResponse<User>> {
  return request.get(`/api/v1/users/${id}`).then((res) => res.data)
}

export function createUser(data: CreateUserParams): Promise<ApiResponse<User>> {
  return request.post('/api/v1/users', data).then((res) => res.data)
}

export function updateUser(id: string, data: UpdateUserParams): Promise<ApiResponse<User>> {
  return request.put(`/api/v1/users/${id}`, data).then((res) => res.data)
}

export function deleteUser(id: string): Promise<ApiResponse<void>> {
  return request.delete(`/api/v1/users/${id}`).then((res) => res.data)
}

export function batchDeleteUsers(ids: string[]): Promise<ApiResponse<void>> {
  return request.post('/api/v1/users/batch-delete', { ids }).then((res) => res.data)
}

export function getUserStatistics(): Promise<
  ApiResponse<{
    total: number
    active: number
    newThisMonth: number
    byRole: Record<string, number>
  }>
> {
  return request.get('/api/v1/users/statistics').then((res) => res.data)
}
```

### 类型定义
```typescript
// src/api/types/user.ts
export interface User {
  id: string
  username: string
  name: string
  email: string
  avatar?: string
  role: UserRole
  status: UserStatus
  department?: string
  createdAt: string
  updatedAt: string
}

export type UserRole = 'admin' | 'user' | 'viewer'
export type UserStatus = 'active' | 'inactive' | 'banned'

export interface CreateUserParams {
  username: string
  name: string
  email: string
  password: string
  role?: UserRole
  department?: string
}

export interface UpdateUserParams {
  name?: string
  email?: string
  role?: UserRole
  status?: UserStatus
  department?: string
}

export interface UserQueryParams {
  page: number
  pageSize: number
  keyword?: string
  role?: UserRole
  status?: UserStatus
  sortField?: string
  sortOrder?: 'asc' | 'desc'
}

export interface PaginatedResult<T> {
  items: T[]
  total: number
  page: number
  pageSize: number
  totalPages: number
}
```

## 6. 请求/响应类型定义规范

```typescript
// 所有 API 返回值必须明确标注类型
// ✅ 好的实践
function getUserList(
  params: UserQueryParams
): Promise<ApiResponse<PaginatedResult<User>>> {
  return request.get('/api/v1/users', { params }).then(res => res.data)
}

// ❌ 避免 any 或未知类型
function getUserList(params: any): Promise<any> {
  return request.get('/api/v1/users', { params })
}
```

## 7. 文件上传与下载

### 文件上传
```typescript
// src/api/modules/file.ts
import { request } from '@api/request'
import type { ApiResponse } from '@api/request'
import type { AxiosProgressEvent } from 'axios'

export interface UploadFileResult {
  id: string
  url: string
  name: string
  size: number
  mimeType: string
}

export interface UploadProgressCallback {
  (progress: number): void
}

/**
 * 单文件上传
 */
export function uploadFile(
  file: File,
  onProgress?: UploadProgressCallback
): Promise<ApiResponse<UploadFileResult>> {
  const formData = new FormData()
  formData.append('file', file)

  return request
    .post('/api/v1/files/upload', formData, {
      headers: { 'Content-Type': 'multipart/form-data' },
      timeout: 120000, // 上传超时 2 分钟
      onUploadProgress: (progressEvent: AxiosProgressEvent) => {
        if (progressEvent.total && onProgress) {
          const percent = Math.round(
            (progressEvent.loaded / progressEvent.total) * 100
          )
          onProgress(percent)
        }
      },
    })
    .then((res) => res.data)
}

/**
 * 多文件上传
 */
export async function uploadFiles(
  files: File[],
  onProgress?: (fileIndex: number, progress: number) => void
): Promise<ApiResponse<UploadFileResult[]>> {
  const formData = new FormData()
  files.forEach((file) => {
    formData.append('files', file)
  })

  return request
    .post('/api/v1/files/batch-upload', formData, {
      headers: { 'Content-Type': 'multipart/form-data' },
      timeout: 300000,
    })
    .then((res) => res.data)
}

/**
 * 分片上传（大文件）
 */
export interface ChunkUploadInitResult {
  uploadId: string
  chunkSize: number
}

export function initChunkUpload(
  fileName: string,
  fileSize: number,
  mimeType: string
): Promise<ApiResponse<ChunkUploadInitResult>> {
  return request
    .post('/api/v1/files/chunk/init', { fileName, fileSize, mimeType })
    .then((res) => res.data)
}

export function uploadChunk(
  uploadId: string,
  chunkIndex: number,
  chunk: Blob
): Promise<ApiResponse<{ index: number; etag: string }>> {
  const formData = new FormData()
  formData.append('uploadId', uploadId)
  formData.append('chunkIndex', String(chunkIndex))
  formData.append('chunk', chunk)

  return request
    .post('/api/v1/files/chunk/upload', formData, {
      headers: { 'Content-Type': 'multipart/form-data' },
    })
    .then((res) => res.data)
}

export function completeChunkUpload(
  uploadId: string
): Promise<ApiResponse<UploadFileResult>> {
  return request
    .post('/api/v1/files/chunk/complete', { uploadId })
    .then((res) => res.data)
}
```

### 文件下载
```typescript
// src/utils/download.ts
import { request } from '@api/request'

/**
 * 文件下载（GET 方式）
 * @param url 下载 URL
 * @param filename 保存的文件名
 */
export async function downloadFile(url: string, filename?: string): Promise<void> {
  try {
    const response = await request.get(url, { responseType: 'blob' })

    const blob = new Blob([response.data])
    const downloadUrl = window.URL.createObjectURL(blob)

    const link = document.createElement('a')
    link.href = downloadUrl
    link.download = filename || extractFilenameFromResponse(response)
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)

    window.URL.revokeObjectURL(downloadUrl)
  } catch (error) {
    console.error('文件下载失败:', error)
    throw error
  }
}

/**
 * 文件下载（POST 方式，带请求体）
 */
export async function downloadFileByPost(
  url: string,
  data: Record<string, unknown>,
  filename?: string
): Promise<void> {
  try {
    const response = await request.post(url, data, { responseType: 'blob' })

    const blob = new Blob([response.data])
    const downloadUrl = window.URL.createObjectURL(blob)

    const link = document.createElement('a')
    link.href = downloadUrl
    link.download = filename || `export_${Date.now()}.xlsx`
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)

    window.URL.revokeObjectURL(downloadUrl)
  } catch (error) {
    console.error('文件下载失败:', error)
    throw error
  }
}

/**
 * 从响应头提取文件名
 */
function extractFilenameFromResponse(response: any): string {
  const disposition = response.headers?.['content-disposition']
  if (disposition) {
    const match = disposition.match(/filename\*?=(?:UTF-8'')?([^;]+)/i)
    if (match) {
      return decodeURIComponent(match[1].replace(/^["']|["']$/g, ''))
    }
  }
  return `download_${Date.now()}`
}
```

## 8. useFileUpload Composable

```vue
<script setup lang="ts">
import { ref } from 'vue'
import { uploadFile } from '@api/modules/file'
import type { UploadFileResult } from '@api/modules/file'

const uploading = ref(false)
const progress = ref(0)
const uploadedFile = ref<UploadFileResult | null>(null)
const error = ref<string | null>(null)

async function handleUpload(file: File): Promise<void> {
  uploading.value = true
  progress.value = 0
  error.value = null

  try {
    const res = await uploadFile(file, (percent) => {
      progress.value = percent
    })
    uploadedFile.value = res.data
  } catch (err) {
    error.value = err instanceof Error ? err.message : '上传失败'
  } finally {
    uploading.value = false
  }
}

function reset(): void {
  uploading.value = false
  progress.value = 0
  uploadedFile.value = null
  error.value = null
}
</script>
```

## 9. 环境与 Base URL 配置

```
# .env.development
VITE_API_BASE_URL=http://localhost:8080/api

# .env.production
VITE_API_BASE_URL=https://api.example.com/api

# .env.staging
VITE_API_BASE_URL=https://staging-api.example.com/api
```

```typescript
// src/api/request.ts —— baseURL 配置说明

const instance = axios.create({
  // 开发环境通过 Vite proxy 代理，避免跨域
  // 生产环境直接使用完整 API 地址
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 30000,
})
```

### Vite 代理配置（开发环境）
```typescript
// vite.config.ts
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
})
```

## 10. useRequest Composable（推荐封装）

```typescript
// src/composables/useRequest.ts
import { ref, onBeforeUnmount, type Ref, type UnwrapRef } from 'vue'
import { request, type ApiResponse } from '@api/request'
import type { AxiosRequestConfig, AxiosError } from 'axios'

interface UseRequestOptions<T> {
  immediate?: boolean
  onSuccess?: (data: T) => void
  onError?: (error: Error) => void
  onFinally?: () => void
}

interface UseRequestReturn<T> {
  data: Ref<T | null>
  loading: Ref<boolean>
  error: Ref<string | null>
  execute: () => Promise<void>
  cancel: () => void
  reset: () => void
}

export function useRequest<T>(
  config: AxiosRequestConfig,
  options: UseRequestOptions<T> = {}
): UseRequestReturn<T> {
  const { immediate = false, onSuccess, onError, onFinally } = options

  const data = ref<T | null>(null) as Ref<T | null>
  const loading = ref(false)
  const error = ref<string | null>(null)

  const controller = ref<AbortController | null>(null)

  async function execute(): Promise<void> {
    controller.value?.abort()
    controller.value = new AbortController()

    loading.value = true
    error.value = null

    try {
      const response = await request<ApiResponse<T>>({
        ...config,
        signal: controller.value.signal,
      })
      data.value = response.data.data as UnwrapRef<T>
      onSuccess?.(response.data.data)
    } catch (err) {
      const axiosError = err as AxiosError
      if (axiosError?.code !== 'ERR_CANCELED') {
        const message = axiosError?.message || '请求失败'
        error.value = message
        onError?.(axiosError)
      }
    } finally {
      loading.value = false
      onFinally?.()
    }
  }

  function cancel(): void {
    controller.value?.abort('用户取消请求')
  }

  function reset(): void {
    data.value = null
    loading.value = false
    error.value = null
    controller.value?.abort()
  }

  if (immediate) {
    execute()
  }

  onBeforeUnmount(() => {
    cancel()
  })

  return { data, loading, error, execute, cancel, reset }
}
```

```vue
<!-- 组件中使用 -->
<script setup lang="ts">
import { computed } from 'vue'
import { useRequest } from '@composables/useRequest'
import type { User } from '@api/types/user'

const {
  data: userList,
  loading,
  error,
  execute: fetchUsers,
  reset,
} = useRequest<User[]>(
  {
    method: 'GET',
    url: '/api/v1/users',
    params: { page: 1, pageSize: 20 },
  },
  {
    immediate: true,
    onSuccess: (data) => console.log('用户数量:', data.length),
  }
)

const isEmpty = computed(() =>
  !loading.value && userList.value && userList.value.length === 0
)
</script>
```

## 11. 错误处理最佳实践

```typescript
// src/api/errorHandler.ts
import { ApiBusinessError, ApiNetworkError, ApiHttpError } from './request'
import { showToast } from '@/utils/toast'

type ErrorHandler = (message: string, code?: number) => void

const handlers: Record<string, ErrorHandler> = {
  default: (message) => showToast(message, 'error'),
  silent: () => {}, // 静默处理
}

/**
 * 统一错误处理函数
 */
export function handleApiError(
  error: unknown,
  context: string = '操作'
): void {
  if (error instanceof ApiBusinessError) {
    handlers.default(`${context}失败：${error.message}`, error.code)
  } else if (error instanceof ApiNetworkError) {
    handlers.default('网络连接失败，请检查网络')
  } else if (error instanceof ApiHttpError) {
    handlers.default(`服务器异常 (${error.status})，请稍后重试`)
  } else if (error instanceof Error && error.message === 'canceled') {
    // 请求被取消，无需处理
  } else {
    handlers.default(`${context}失败，请稍后重试`)
    console.error(`[API Error] ${context}:`, error)
  }
}

/**
 * 带有自定义错误提示的请求包装器
 */
export async function withErrorToast<T>(
  promise: Promise<T>,
  errorMessage: string
): Promise<T> {
  try {
    return await promise
  } catch (error) {
    handleApiError(error, errorMessage)
    throw error
  }
}
```

```typescript
// 组件中使用
import { withErrorToast } from '@api/errorHandler'
import { deleteUser } from '@api/modules/user'

const handleDelete = async (id: string) => {
  try {
    // 方式一：自行处理
    await deleteUser(id)
    showToast('删除成功', 'success')
  } catch (error) {
    handleApiError(error, '删除用户')
  }

  // 方式二：包装后处理
  // await withErrorToast(deleteUser(id), '删除用户')
  // showToast('删除成功', 'success')
}
```

## 12. 请求并发控制

```typescript
// src/api/concurrency.ts
import { request } from './request'

/**
 * 处理多个并发请求（全部成功才返回）
 */
export async function fetchAll<T extends unknown[]>(
  ...promises: { [K in keyof T]: Promise<T[K]> }
): Promise<T> {
  return Promise.all(promises)
}

/**
 * 处理多个并发请求（返回第一个成功的）
 */
export async function fetchRace<T>(promises: Array<Promise<T>>): Promise<T> {
  return Promise.race(promises)
}

/**
 * 处理多个并发请求（无论成功与否都返回结果）
 */
export async function fetchAllSettled<T>(
  promises: Array<Promise<T>>
): Promise<
  Array<
    | { status: 'fulfilled'; value: T }
    | { status: 'rejected'; reason: unknown }
  >
> {
  return Promise.allSettled(promises)
}

// 使用示例
const [users, projects, agents] = await fetchAll(
  getUserList({ page: 1, pageSize: 100 }),
  getProjectList({ page: 1, pageSize: 100 }),
  getAgentList({ page: 1, pageSize: 100 })
)
```

## 13. 请求缓存（简单场景）

```typescript
// src/api/cache.ts
interface CacheEntry<T> {
  data: T
  timestamp: number
  ttl: number
}

const cache = new Map<string, CacheEntry<unknown>>()

/**
 * 带缓存的请求
 * @param key 缓存键
 * @param fetcher 请求函数
 * @param ttl 缓存有效期（毫秒），默认 5 分钟
 * @param force 是否强制刷新
 */
export async function fetchWithCache<T>(
  key: string,
  fetcher: () => Promise<T>,
  ttl = 5 * 60 * 1000,
  force = false
): Promise<T> {
  if (!force) {
    const cached = cache.get(key) as CacheEntry<T> | undefined
    if (cached && Date.now() - cached.timestamp < cached.ttl) {
      return cached.data
    }
  }

  const data = await fetcher()
  cache.set(key, { data, timestamp: Date.now(), ttl })
  return data
}

/**
 * 清除指定缓存
 */
export function clearCache(key?: string): void {
  if (key) {
    cache.delete(key)
  } else {
    cache.clear()
  }
}
```

## 14. API 调用约定总结

| 规则 | 说明 |
|------|------|
| 统一从 `@api/request` 导入 request 实例 | 禁止直接使用 axios |
| 所有接口函数返回 `Promise<ApiResponse<T>>` | 确保类型安全 |
| 所有接口必须有完整的参数和返回值类型 | 不允许 any |
| 接口函数按业务模块分文件 | `src/api/modules/xxx.ts` |
| 类型定义与接口函数分离 | `src/api/types/xxx.ts` |
| 组件中不直接调用 request | 通过 API 模块函数间接调用 |
| 所有异步操作必须有错误处理 | try/catch 或 .catch() |
| 页面离开时取消进行中的请求 | onBeforeUnmount 清理 |
| 使用 useRequest composable 管理请求生命周期 | 推荐默认模式 |
