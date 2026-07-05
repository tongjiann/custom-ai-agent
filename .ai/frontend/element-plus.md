# Element Plus 桌面端组件规范

> 基于 Element Plus 2.x + Vue 3 + TypeScript，覆盖表单、表格、弹窗、消息等常用组件的最佳实践。

---

## 一、安装与全局配置

### 1.1 按需引入（推荐）

**推荐使用 unplugin-element-plus** 实现按需自动导入：

```bash
pnpm add -D unplugin-element-plus
```

`vite.config.ts` 配置：

```typescript
import ElementPlus from 'unplugin-element-plus/vite'

export default defineConfig({
  plugins: [
    vue(),
    ElementPlus({
      // 使用 scss 源文件，支持主题定制
      useSource: true
    })
  ]
})
```

> 配合 `unplugin-auto-import` 可以自动导入 `ElMessage` 等 API。无需手动 `import { ElMessage } from 'element-plus'`。

### 1.2 国际化

```typescript
// main.ts
import { createApp } from 'vue'
import ElementPlus from 'element-plus'
import zhCn from 'element-plus/dist/locale/zh-cn.mjs'
import 'element-plus/dist/index.css'

const app = createApp(App)
app.use(ElementPlus, { locale: zhCn })
```

### 1.3 全局尺寸设置

```vue
<!-- App.vue -->
<template>
  <el-config-provider :size="size" :z-index="3000" :locale="zhCn">
    <router-view />
  </el-config-provider>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useSettingsStore } from '@/stores/settings'
import zhCn from 'element-plus/es/locale/lang/zh-cn'

const settingsStore = useSettingsStore()
const size = computed(() => settingsStore.componentSize || 'default')
// 'default' | 'large' | 'small'
</script>
```

---

## 二、表单组件规范

### 2.1 基础表单结构

```vue
<template>
  <el-form
    ref="formRef"
    :model="formData"
    :rules="rules"
    label-width="120px"
    label-position="right"
    size="default"
    @submit.prevent="handleSubmit"
  >
    <el-form-item label="智能体名称" prop="name">
      <el-input
        v-model="formData.name"
        placeholder="请输入智能体名称"
        maxlength="50"
        show-word-limit
        clearable
      />
    </el-form-item>

    <el-form-item label="描述" prop="description">
      <el-input
        v-model="formData.description"
        type="textarea"
        :rows="4"
        placeholder="请输入描述信息"
        maxlength="500"
        show-word-limit
      />
    </el-form-item>

    <el-form-item label="类型" prop="type">
      <el-select
        v-model="formData.type"
        placeholder="请选择智能体类型"
        clearable
        style="width: 100%"
      >
        <el-option label="对话型" value="chat" />
        <el-option label="任务型" value="task" />
        <el-option label="数据分析型" value="analytics" />
      </el-select>
    </el-form-item>

    <el-form-item label="开关" prop="enabled">
      <el-switch v-model="formData.enabled" active-text="启用" inactive-text="禁用" />
    </el-form-item>

    <el-form-item>
      <el-button type="primary" :loading="submitting" @click="handleSubmit">
        保存
      </el-button>
      <el-button @click="handleReset">重置</el-button>
    </el-form-item>
  </el-form>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'
import type { FormInstance, FormRules } from 'element-plus'

interface AgentForm {
  name: string
  description: string
  type: string
  enabled: boolean
}

const formRef = ref<FormInstance>()
const submitting = ref(false)

const formData = reactive<AgentForm>({
  name: '',
  description: '',
  type: '',
  enabled: true
})

const rules: FormRules<AgentForm> = {
  name: [
    { required: true, message: '请输入智能体名称', trigger: 'blur' },
    { min: 2, max: 50, message: '长度在 2 到 50 个字符', trigger: 'blur' }
  ],
  description: [
    { required: true, message: '请输入描述', trigger: 'blur' }
  ],
  type: [
    { required: true, message: '请选择类型', trigger: 'change' }
  ]
}

async function handleSubmit() {
  const valid = await formRef.value?.validate().catch(() => false)
  if (!valid) return

  submitting.value = true
  try {
    await api.createAgent(formData)
    ElMessage.success('创建成功')
    emit('success')
  } catch (error) {
    ElMessage.error('创建失败，请重试')
  } finally {
    submitting.value = false
  }
}

function handleReset() {
  formRef.value?.resetFields()
}
</script>
```

### 2.2 自定义校验规则

```typescript
// utils/form-rules.ts

/** 手机号校验 */
export const phoneRule = {
  pattern: /^1[3-9]\d{9}$/,
  message: '请输入正确的手机号',
  trigger: 'blur'
}

/** 异步校验：检查名称唯一性 */
export function createUniqueNameValidator(api: typeof apiService, excludeId?: string) {
  return async (_rule: unknown, value: string, callback: (err?: Error) => void) => {
    if (!value) {
      callback()
      return
    }
    try {
      const exists = await api.checkNameUnique(value, excludeId)
      if (exists) {
        callback(new Error('名称已存在，请更换'))
      } else {
        callback()
      }
    } catch {
      callback(new Error('校验失败，请稍后重试'))
    }
  }
}

// 使用
const rules: FormRules = {
  name: [
    { required: true, message: '请输入名称', trigger: 'blur' },
    { validator: createUniqueNameValidator(apiService), trigger: 'blur' }
  ]
}
```

### 2.3 ElForm 多列响应式布局

```vue
<template>
  <el-form :model="form" label-width="100px">
    <el-row :gutter="20">
      <el-col :xs="24" :sm="12" :md="8">
        <el-form-item label="姓名" prop="name">
          <el-input v-model="form.name" />
        </el-form-item>
      </el-col>
      <el-col :xs="24" :sm="12" :md="8">
        <el-form-item label="手机号" prop="phone">
          <el-input v-model="form.phone" />
        </el-form-item>
      </el-col>
      <el-col :xs="24" :sm="12" :md="8">
        <el-form-item label="邮箱" prop="email">
          <el-input v-model="form.email" />
        </el-form-item>
      </el-col>
    </el-row>
  </el-form>
</template>
```

---

## 三、表格组件规范

### 3.1 基础表格与分页

```vue
<template>
  <div class="table-container">
    <!-- 工具栏 -->
    <div class="table-toolbar">
      <el-input
        v-model="searchKeyword"
        placeholder="搜索智能体名称"
        clearable
        style="width: 260px"
        @clear="handleSearch"
        @keyup.enter="handleSearch"
      >
        <template #prefix>
          <el-icon><Search /></el-icon>
        </template>
      </el-input>
      <el-button type="primary" @click="handleCreate">新建智能体</el-button>
    </div>

    <!-- 表格 -->
    <el-table
      v-loading="loading"
      :data="tableData"
      border
      stripe
      row-key="id"
      :header-cell-style="{ background: '#f5f7fa', color: '#333' }"
      @selection-change="handleSelectionChange"
      @sort-change="handleSortChange"
    >
      <el-table-column type="selection" width="50" align="center" />
      <el-table-column type="index" label="序号" width="60" align="center" />

      <el-table-column prop="name" label="名称" min-width="150" show-overflow-tooltip />

      <el-table-column prop="type" label="类型" width="120">
        <template #default="{ row }">
          <el-tag :type="typeTagMap[row.type]" size="small">
            {{ typeLabelMap[row.type] }}
          </el-tag>
        </template>
      </el-table-column>

      <el-table-column prop="status" label="状态" width="100" align="center">
        <template #default="{ row }">
          <el-switch
            :model-value="row.status === 'enabled'"
            @change="(val: boolean) => handleToggleStatus(row, val)"
          />
        </template>
      </el-table-column>

      <el-table-column prop="createdAt" label="创建时间" width="180" sortable="custom" />

      <el-table-column label="操作" width="220" fixed="right">
        <template #default="{ row }">
          <el-button type="primary" link size="small" @click="handleEdit(row)">编辑</el-button>
          <el-button type="primary" link size="small" @click="handleView(row)">查看</el-button>
          <el-popconfirm
            title="确定删除该智能体？"
            confirm-button-text="确定"
            cancel-button-text="取消"
            @confirm="handleDelete(row)"
          >
            <template #reference>
              <el-button type="danger" link size="small">删除</el-button>
            </template>
          </el-popconfirm>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <div class="table-pagination">
      <el-pagination
        v-model:current-page="pagination.page"
        v-model:page-size="pagination.size"
        :page-sizes="[10, 20, 50, 100]"
        :total="pagination.total"
        layout="total, sizes, prev, pager, next, jumper"
        background
        @size-change="handleSizeChange"
        @current-change="handlePageChange"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue'
import { ElMessage } from 'element-plus'
import type { TableInstance } from 'element-plus'

interface AgentItem {
  id: string
  name: string
  type: string
  status: string
  createdAt: string
}

const loading = ref(false)
const tableData = ref<AgentItem[]>([])
const searchKeyword = ref('')
const selectedRows = ref<AgentItem[]>([])

const pagination = reactive({
  page: 1,
  size: 10,
  total: 0
})

const typeTagMap: Record<string, string> = {
  chat: 'success',
  task: 'warning',
  analytics: 'info'
}

const typeLabelMap: Record<string, string> = {
  chat: '对话型',
  task: '任务型',
  analytics: '数据分析型'
}

async function fetchTableData() {
  loading.value = true
  try {
    const { data, total } = await api.getAgentList({
      keyword: searchKeyword.value,
      page: pagination.page,
      size: pagination.size
    })
    tableData.value = data
    pagination.total = total
  } finally {
    loading.value = false
  }
}

function handlePageChange(page: number) {
  pagination.page = page
  fetchTableData()
}

function handleSizeChange(size: number) {
  pagination.size = size
  pagination.page = 1
  fetchTableData()
}

function handleSearch() {
  pagination.page = 1
  fetchTableData()
}

function handleSelectionChange(rows: AgentItem[]) {
  selectedRows.value = rows
}

async function handleDelete(row: AgentItem) {
  await api.deleteAgent(row.id)
  ElMessage.success('删除成功')
  fetchTableData()
}

onMounted(() => {
  fetchTableData()
})
</script>
```

### 3.2 大数据表格性能优化

```vue
<template>
  <el-table-v2
    :columns="columns"
    :data="tableData"
    :width="1200"
    :height="500"
    fixed
  />
</template>

<script setup lang="ts">
import { ElTableV2 } from 'element-plus'
// Element Plus 虚拟化表格，适用于超过 1000 行的数据
// 不渲染 DOM 中的不可见行，大幅提升渲染性能

// 配合后端分页时，普通 el-table 即可
// 前端一次性展示大量数据时，使用 el-table-v2
</script>
```

### 3.3 表格自定义列排序和筛选

```vue
<el-table-column
  prop="createdAt"
  label="创建时间"
  sortable="custom"
  :sort-orders="['ascending', 'descending']"
  :filters="[
    { text: '最近七天', value: '7days' },
    { text: '最近一月', value: '30days' },
    { text: '全部', value: 'all' }
  ]"
  filter-multiple
  :filtered-value="dateFilter"
  @filter-change="handleFilterChange"
/>
```

---

## 四、对话框与抽屉

### 4.1 Dialog 表单封装模式

```vue
<template>
  <el-dialog
    :model-value="visible"
    :title="isEdit ? '编辑智能体' : '新建智能体'"
    width="640px"
    :close-on-click-modal="false"
    :close-on-press-escape="false"
    destroy-on-close
    @close="handleClose"
  >
    <el-form
      ref="formRef"
      :model="formData"
      :rules="rules"
      label-width="120px"
    >
      <el-form-item label="名称" prop="name">
        <el-input v-model="formData.name" placeholder="请输入名称" />
      </el-form-item>
      <!-- 更多表单项 -->
    </el-form>

    <template #footer>
      <el-button @click="handleClose">取消</el-button>
      <el-button type="primary" :loading="submitting" @click="handleSubmit">
        确定
      </el-button>
    </template>
  </el-dialog>
</template>

<script setup lang="ts">
import { ref, reactive, watch } from 'vue'
import type { FormInstance, FormRules } from 'element-plus'

interface Props {
  visible: boolean
  editData?: AgentForm
}

const props = withDefaults(defineProps<Props>(), {
  visible: false
})

const emit = defineEmits<{
  (e: 'update:visible', value: boolean): void
  (e: 'success'): void
}>()

const isEdit = computed(() => !!props.editData?.id)
const formRef = ref<FormInstance>()
const submitting = ref(false)

const formData = reactive<AgentForm>({
  id: '',
  name: '',
  description: '',
  type: ''
})

// 打开时回填数据
watch(
  () => props.visible,
  (val) => {
    if (val && props.editData) {
      Object.assign(formData, props.editData)
    } else if (val) {
      Object.assign(formData, defaultFormData())
    }
  }
)

function handleClose() {
  formRef.value?.resetFields()
  emit('update:visible', false)
}

async function handleSubmit() {
  const valid = await formRef.value?.validate().catch(() => false)
  if (!valid) return

  submitting.value = true
  try {
    if (isEdit.value) {
      await api.updateAgent(formData)
    } else {
      await api.createAgent(formData)
    }
    ElMessage.success(isEdit.value ? '更新成功' : '创建成功')
    emit('success')
    handleClose()
  } finally {
    submitting.value = false
  }
}
</script>
```

### 4.2 Drawer 使用模式

```vue
<template>
  <el-drawer
    :model-value="visible"
    title="智能体详情"
    size="480px"
    direction="rtl"
    @close="emit('update:visible', false)"
  >
    <template #default>
      <el-descriptions :column="1" border>
        <el-descriptions-item label="名称">{{ detail.name }}</el-descriptions-item>
        <el-descriptions-item label="类型">
          <el-tag size="small">{{ detail.type }}</el-tag>
        </el-descriptions-item>
        <el-descriptions-item label="描述">{{ detail.description }}</el-descriptions-item>
        <el-descriptions-item label="创建时间">{{ detail.createdAt }}</el-descriptions-item>
      </el-descriptions>
    </template>
  </el-drawer>
</template>
```

> - **Dialog**：居中弹出，适合表单操作、确认提示
> - **Drawer**：侧边滑出，适合详情展示、筛选面板、设置面板

---

## 五、消息提示和通知

### 5.1 统一消息工具函数

```typescript
// utils/message.ts
import { ElMessage, ElNotification, ElMessageBox } from 'element-plus'
import type { MessageOptions, MessageBoxOptions } from 'element-plus'

/** 成功消息 */
export function showSuccess(msg: string) {
  ElMessage.success({ message: msg, duration: 3000, showClose: true })
}

/** 错误消息（支持从错误对象中提取） */
export function showError(msg: string | Error) {
  const message = msg instanceof Error ? msg.message : msg
  ElMessage.error({ message, duration: 5000, showClose: true })
}

/** 警告消息 */
export function showWarning(msg: string) {
  ElMessage.warning({ message: msg, duration: 4000 })
}

/** 确认对话框 */
export function showConfirm(
  message: string,
  options?: Partial<MessageBoxOptions>
): Promise<void> {
  return ElMessageBox.confirm(message, '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning',
    // 聚焦取消按钮，防止误操作
    cancelButtonClass: 'el-button--default',
    distinguishCancelAndClose: true,
    ...options
  }).then(() => undefined)
}

/** 删除确认（特殊样式） */
export function showDeleteConfirm(itemName?: string): Promise<void> {
  return showConfirm(
    itemName ? `确定删除「${itemName}」吗？删除后不可恢复。` : '确定要删除吗？删除后不可恢复。',
    {
      confirmButtonText: '删除',
      type: 'error',
      beforeClose: async (action, instance, done) => {
        if (action === 'confirm') {
          instance.confirmButtonLoading = true
          done()
        } else {
          done()
        }
      }
    }
  )
}

/** 通知（右上角弹出） */
export function showNotification(
  title: string,
  message: string,
  type: 'success' | 'warning' | 'info' | 'error' = 'info'
) {
  ElNotification({ title, message, type, duration: 4500, position: 'top-right' })
}
```

### 5.2 接口层面统一错误处理

```typescript
// utils/http.ts 响应拦截器中
import { showError } from '@/utils/message'
import { useUserStore } from '@/stores/user'

// 响应拦截器
http.interceptors.response.use(
  (response) => response.data,
  (error) => {
    const { status, data } = error.response || {}
    switch (status) {
      case 400:
        showError(data?.message || '请求参数有误')
        break
      case 401:
        useUserStore().logout()
        break
      case 403:
        showError('没有操作权限')
        break
      case 404:
        showError('请求的资源不存在')
        break
      case 500:
        showError('服务器异常，请稍后重试')
        break
      default:
        showError('网络异常，请检查网络连接')
    }
    return Promise.reject(error)
  }
)
```

---

## 六、Icon 图标使用

### 6.1 Element Plus Icons

```bash
pnpm add @element-plus/icons-vue
```

```vue
<script setup lang="ts">
import { Search, Plus, Delete, Edit, ArrowDown } from '@element-plus/icons-vue'
</script>

<template>
  <el-button type="primary" :icon="Plus">新建</el-button>
  <el-input :prefix-icon="Search" />

  <!-- 单独使用 -->
  <el-icon :size="20" color="#409eff">
    <Edit />
  </el-icon>
</template>
```

### 6.2 全局注册常用图标（减少按需引入）

```typescript
// main.ts
import * as ElementPlusIconsVue from '@element-plus/icons-vue'

const app = createApp(App)
for (const [key, component] of Object.entries(ElementPlusIconsVue)) {
  app.component(key, component)
}
```

> 仅在项目图标使用频繁时全局注册。小型项目建议按需引入。

---

## 七、主题定制

### 7.1 SCSS 变量覆盖

```scss
// src/styles/element-plus-override.scss
// 在引入 Element Plus CSS 之前定义

// 主色
$--el-color-primary: #4f46e5;
$--el-color-primary-light-3: #818cf8;
$--el-color-primary-light-5: #a5b4fc;
$--el-color-primary-light-7: #c7d2fe;
$--el-color-primary-light-8: #e0e7ff;
$--el-color-primary-light-9: #eef2ff;
$--el-color-primary-dark-2: #3730a3;

// 成功色
$--el-color-success: #10b981;

// 警告色
$--el-color-warning: #f59e0b;

// 危险色
$--el-color-danger: #ef4444;

// 边框圆角
$--el-border-radius-base: 6px;
$--el-border-radius-small: 4px;

// 字体大小
$--el-font-size-base: 14px;

// 表单
$--el-form-label-font-size: 14px;

// 引入 Element Plus SCSS
@forward 'element-plus/theme-chalk/src/common/var.scss' with (
  $colors: (
    'primary': (
      'base': #4f46e5,
    ),
    'success': (
      'base': #10b981,
    ),
    'warning': (
      'base': #f59e0b,
    ),
    'danger': (
      'base': #ef4444,
    ),
  )
);
```

`vite.config.ts` 中配置：

```typescript
css: {
  preprocessorOptions: {
    scss: {
      additionalData: `@use "@/styles/element-plus-override" as *;`
    }
  }
}
```

---

## 八、常用布局模式

### 8.1 后台管理标准布局

```vue
<template>
  <el-container class="admin-layout">
    <el-aside :width="isCollapse ? '64px' : '220px'" class="admin-aside">
      <el-menu
        :default-active="activeMenu"
        :collapse="isCollapse"
        :collapse-transition="false"
        router
      >
        <el-menu-item index="/dashboard">
          <el-icon><HomeFilled /></el-icon>
          <span>仪表盘</span>
        </el-menu-item>

        <el-sub-menu index="agent">
          <template #title>
            <el-icon><User /></el-icon>
            <span>智能体管理</span>
          </template>
          <el-menu-item index="/agent/list">智能体列表</el-menu-item>
          <el-menu-item index="/agent/category">分类管理</el-menu-item>
        </el-sub-menu>
      </el-menu>
    </el-aside>

    <el-container>
      <el-header class="admin-header">
        <el-breadcrumb separator="/">
          <el-breadcrumb-item :to="{ path: '/' }">首页</el-breadcrumb-item>
          <el-breadcrumb-item v-if="route.meta.title">
            {{ route.meta.title }}
          </el-breadcrumb-item>
        </el-breadcrumb>
      </el-header>

      <el-main class="admin-main">
        <router-view />
      </el-main>
    </el-container>
  </el-container>
</template>
```

### 8.2 卡片列表布局

```vue
<template>
  <div class="card-list-page">
    <div class="page-header">
      <h2>智能体列表</h2>
    </div>

    <el-row :gutter="16">
      <el-col
        v-for="item in list"
        :key="item.id"
        :xs="24"
        :sm="12"
        :md="8"
        :lg="6"
      >
        <el-card class="agent-card" shadow="hover" @click="handleClick(item)">
          <template #header>
            <div class="card-header">
              <span>{{ item.name }}</span>
              <el-tag size="small" :type="item.status === 'enabled' ? 'success' : 'info'">
                {{ item.status === 'enabled' ? '已启用' : '已禁用' }}
              </el-tag>
            </div>
          </template>
          <p class="card-desc">{{ item.description }}</p>
          <div class="card-footer">
            <span class="card-time">{{ item.updatedAt }}</span>
          </div>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>
```

---

## 九、与 TypeScript 集成

```typescript
// 表单实例类型
import type { FormInstance, FormRules } from 'element-plus'
// 表格实例类型
import type { TableInstance, TableColumnCtx } from 'element-plus'
// 上传文件类型
import type { UploadProps, UploadUserFile } from 'element-plus'
// 树组件类型
import type Node from 'element-plus/es/components/tree/src/model/node'
import type { TreeOptionProps } from 'element-plus/es/components/tree/src/tree.type'

// 获取组件 ref 类型
const formRef = ref<FormInstance>()
const tableRef = ref<TableInstance>()

// 表格列动态渲染类型安全
interface TableColumn<T = Record<string, unknown>> {
  label: string
  prop: keyof T
  width?: number
  sortable?: boolean
}
```

---

## 十、常见陷阱与最佳实践

1. **不要在 `v-for` 中直接使用 `el-form-item` 的 `prop`**，需要确保对应的数据路径正确（如 `items.${index}.name`）。
2. **Dialog 的 `destroy-on-close`**：表单对话框务必开启，避免缓存引起的校验残留。
3. **Select 大数据量**：超过 500 条下拉选项时，使用远程搜索或虚拟滚动。
4. **DatePicker 时区问题**：前后端统一使用时间戳或 ISO 8601 字符串传输日期。
5. **Upload 组件**：设置 `limit` 和 `accept` 限制文件类型和数量，服务端进行二次校验。
6. **Tabs 组件**：切换 Tab 时确认是否有未保存数据。
7. **Menu 高亮**：使用 `router` 属性，让菜单项和路由自动关联。
8. **避免在 `el-table` 列模板中使用复杂计算**：使用 `computed` 预处理数据。

### 检查清单

- [ ] 表单使用 `el-form` + `rules` 校验，不使用手动校验
- [ ] Dialog 开启 `destroy-on-close`（表单场景）
- [ ] 表格大数据量使用后端分页
- [ ] 消息弹窗集中在 `utils/message.ts` 封装
- [ ] 主题变量在一个文件中统一覆盖
- [ ] 使用 `size` 全局控制组件尺寸
- [ ] Upload 组件限制文件类型和大小
- [ ] Select/DatePicker 等组件宽度设为 100%
- [ ] 操作按钮用 `link` 类型减少视觉干扰
- [ ] 工具条区域合理分组（搜索/筛选/操作按钮）
