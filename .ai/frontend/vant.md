# Vant UI 移动端组件规范

> 基于 Vant 4.x + Vue 3 + TypeScript，覆盖移动端核心组件的使用规范和最佳实践。

---

## 一、安装与适配

### 1.1 安装与按需引入

```bash
pnpm add vant
pnpm add -D @vant/auto-import-resolver unplugin-vue-components
```

`vite.config.ts` 配置自动按需引入：

```typescript
import vue from '@vitejs/plugin-vue'
import Components from 'unplugin-vue-components/vite'
import { VantResolver } from '@vant/auto-import-resolver'

export default defineConfig({
  plugins: [
    vue(),
    Components({
      resolvers: [VantResolver()]
    })
  ]
})
```

> 使用 `unplugin-vue-components` 后，无需手动注册 Vant 组件，直接在模板中使用即可，编译器会自动按需引入。

### 1.2 移动端视口适配

#### 方案一：rem 适配（推荐，兼容性最好）

```bash
pnpm add amfe-flexible
pnpm add -D postcss-pxtorem
```

`postcss.config.js`：

```js
export default {
  plugins: {
    'postcss-pxtorem': {
      rootValue: 37.5,               // 375px 设计稿基准
      propList: ['*'],
      selectorBlackList: ['.norem'], // 忽略该类名下的 px 转换
      exclude: /node_modules\/(?!vant)/i // 仅转换 vant 的 px
    }
  }
}
```

入口文件引入：

```typescript
// main.ts
import 'amfe-flexible'
```

#### 方案二：vw 适配（现代浏览器）

```bash
pnpm add -D postcss-px-to-viewport-8-plugin
```

```js
// postcss.config.js
export default {
  plugins: {
    'postcss-px-to-viewport-8-plugin': {
      viewportWidth: 375,    // 设计稿宽度
      unitPrecision: 5,      // vw 精度
      viewportUnit: 'vw',
      fontViewportUnit: 'vw',
      selectorBlackList: ['.ignore-vw'],
      minPixelValue: 1,
      mediaQuery: false,
      exclude: [],
      landscape: false
    }
  }
}
```

### 1.3 全局配置

```typescript
// main.ts
import { createApp } from 'vue'
import { setConfig } from 'vant'

// 全局组件配置
setConfig({
  // toast 默认 2 秒消失
  toast: {
    duration: 2000,
    position: 'middle'
  },
  // dialog 默认内容
  dialog: {
    confirmButtonColor: '#4f46e5',
    cancelButtonColor: '#999'
  },
  // 其他全局配置
  theme: 'light',
  // 国际化
  lang: 'zh-CN'
})
```

---

## 二、移动端布局模式

### 2.1 基础页面结构

```vue
<template>
  <div class="mobile-page">
    <!-- 顶部导航栏 -->
    <van-nav-bar
      :title="pageTitle"
      left-text="返回"
      left-arrow
      fixed
      placeholder
      @click-left="router.back()"
    >
      <template #right>
        <van-icon name="search" size="18" @click="handleSearch" />
      </template>
    </van-nav-bar>

    <!-- 主内容区 -->
    <div class="page-content">
      <!-- 下拉刷新 + 上拉加载 -->
      <van-pull-refresh
        v-model="refreshing"
        @refresh="onRefresh"
      >
        <van-list
          v-model:loading="loading"
          :finished="finished"
          finished-text="没有更多了"
          @load="onLoad"
        >
          <template v-for="item in dataList" :key="item.id">
            <!-- 列表项 -->
            <van-cell
              :title="item.name"
              :label="item.description"
              is-link
              @click="handleItemClick(item)"
            />
          </template>
        </van-list>
      </van-pull-refresh>
    </div>

    <!-- 底部 Tab 栏 -->
    <van-tabbar v-model="activeTab" route fixed placeholder>
      <van-tabbar-item name="home" icon="home-o" to="/mobile/home">首页</van-tabbar-item>
      <van-tabbar-item name="agent" icon="manager-o" to="/mobile/agent">智能体</van-tabbar-item>
      <van-tabbar-item name="mine" icon="user-o" to="/mobile/mine">我的</van-tabbar-item>
    </van-tabbar>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'
import { useRouter } from 'vue-router'
import { showToast } from 'vant'

const router = useRouter()
const pageTitle = ref('智能体列表')

const refreshing = ref(false)
const loading = ref(false)
const finished = ref(false)
const activeTab = ref('home')
const dataList = ref<AgentItem[]>([])
const pagination = reactive({ page: 1, size: 10 })

async function onLoad() {
  try {
    const { data, total } = await api.getAgentList(pagination)
    dataList.value.push(...data)
    pagination.page++
    loading.value = false
    if (dataList.value.length >= total) {
      finished.value = true
    }
  } catch {
    loading.value = false
    showToast('加载失败')
  }
}

async function onRefresh() {
  pagination.page = 1
  try {
    const { data, total } = await api.getAgentList(pagination)
    dataList.value = data
    pagination.page++
    finished.value = data.length >= total
  } finally {
    refreshing.value = false
  }
}

function handleItemClick(item: AgentItem) {
  router.push(`/mobile/agent/${item.id}`)
}
</script>

<style lang="scss" scoped>
.mobile-page {
  min-height: 100vh;
  background-color: var(--color-bg-page);
}

.page-content {
  padding-bottom: 50px; // tabbar 占位
}
</style>
```

### 2.2 详情页结构

```vue
<template>
  <div class="detail-page">
    <van-nav-bar
      title="智能体详情"
      left-arrow
      @click-left="router.back()"
    />

    <van-image
      :src="detail.avatar"
      width="100%"
      height="200px"
      fit="cover"
    />

    <van-cell-group inset class="info-group">
      <van-cell title="名称" :value="detail.name" />
      <van-cell title="创建人" :value="detail.creator" />
      <van-cell title="创建时间" :value="detail.createdAt" />
    </van-cell-group>

    <div class="desc-section">
      <h3>描述</h3>
      <p>{{ detail.description }}</p>
    </div>

    <div class="action-bar">
      <van-button type="primary" block round @click="handleStart">
        开始对话
      </van-button>
    </div>
  </div>
</template>
```

---

## 三、表单组件规范

### 3.1 标准移动端表单

```vue
<template>
  <van-form ref="formRef" @submit="handleSubmit">
    <van-cell-group inset>
      <!-- 文本输入 -->
      <van-field
        v-model="formData.name"
        name="name"
        label="智能体名称"
        placeholder="请输入名称"
        :rules="[{ required: true, message: '请输入名称' }]"
        maxlength="30"
        show-word-limit
        clearable
      />

      <!-- 文本域 -->
      <van-field
        v-model="formData.description"
        name="description"
        label="描述"
        type="textarea"
        placeholder="请输入描述"
        :rules="[{ required: true, message: '请输入描述' }]"
        rows="3"
        autosize
        maxlength="200"
        show-word-limit
      />

      <!-- 选择器 -->
      <van-field
        :model-value="typeLabel"
        is-link
        readonly
        name="type"
        label="类型"
        placeholder="请选择类型"
        :rules="[{ required: true, message: '请选择类型' }]"
        @click="showTypePicker = true"
      />
      <van-popup v-model:show="showTypePicker" position="bottom" round>
        <van-picker
          :columns="typeOptions"
          @confirm="onConfirmType"
          @cancel="showTypePicker = false"
        />
      </van-popup>

      <!-- 开关 -->
      <van-field name="enabled" label="启用">
        <template #input>
          <van-switch v-model="formData.enabled" />
        </template>
      </van-field>

      <!-- 单选组 -->
      <van-field name="level" label="级别">
        <template #input>
          <van-radio-group v-model="formData.level" direction="horizontal">
            <van-radio name="basic">基础版</van-radio>
            <van-radio name="pro">专业版</van-radio>
          </van-radio-group>
        </template>
      </van-field>

      <!-- 日期选择 -->
      <van-field
        :model-value="formData.scheduleDate"
        is-link
        readonly
        name="scheduleDate"
        label="计划日期"
        placeholder="选择日期"
        @click="showDatePicker = true"
      />
      <van-calendar
        v-model:show="showDatePicker"
        @confirm="onConfirmDate"
      />
    </van-cell-group>

    <div class="form-submit">
      <van-button
        type="primary"
        block
        round
        native-type="submit"
        :loading="submitting"
        loading-text="提交中..."
      >
        提交
      </van-button>
    </div>
  </van-form>
</template>

<script setup lang="ts">
import { ref, reactive, computed } from 'vue'
import { showToast, showSuccessToast } from 'vant'
import type { FormInstance } from 'vant'

interface AgentForm {
  name: string
  description: string
  type: string
  enabled: boolean
  level: string
  scheduleDate: string
}

const formRef = ref<FormInstance>()
const submitting = ref(false)
const showTypePicker = ref(false)
const showDatePicker = ref(false)

const formData = reactive<AgentForm>({
  name: '',
  description: '',
  type: '',
  enabled: true,
  level: 'basic',
  scheduleDate: ''
})

const typeOptions = [
  { text: '对话型', value: 'chat' },
  { text: '任务型', value: 'task' },
  { text: '数据分析型', value: 'analytics' }
]

const typeLabel = computed(() => {
  const found = typeOptions.find((item) => item.value === formData.type)
  return found?.text ?? ''
})

function onConfirmType({ selectedOptions }: { selectedOptions: Array<{ text: string; value: string }> }) {
  if (selectedOptions.length > 0) {
    formData.type = selectedOptions[0].value
  }
  showTypePicker.value = false
}

function onConfirmDate(date: Date) {
  const d = date as Date
  formData.scheduleDate = `${d.getFullYear()}-${d.getMonth() + 1}-${d.getDate()}`
  showDatePicker.value = false
}

async function handleSubmit() {
  submitting.value = true
  try {
    await api.createAgent(formData)
    showSuccessToast('创建成功')
  } catch {
    showToast('创建失败')
  } finally {
    submitting.value = false
  }
}
</script>
```

### 3.2 搜索表单

```vue
<template>
  <van-search
    v-model="keyword"
    shape="round"
    placeholder="搜索智能体"
    show-action
    @search="onSearch"
    @cancel="onCancel"
  >
    <template #action>
      <div @click="onSearch">搜索</div>
    </template>
  </van-search>
</template>

<script setup lang="ts">
import { ref, watchDebounced } from 'vue'

const keyword = ref('')
const emit = defineEmits<{
  (e: 'search', value: string): void
}>()

// 自动搜索（防抖 300ms）
watchDebounced(
  keyword,
  (val) => {
    if (val) emit('search', val)
  },
  { debounce: 300 }
)

function onSearch() {
  emit('search', keyword.value)
}

function onCancel() {
  keyword.value = ''
  emit('search', '')
}
</script>
```

---

## 四、Popup 和 ActionSheet

### 4.1 Popup 弹层模式

```vue
<template>
  <!-- 底部弹出菜单 -->
  <van-popup
    v-model:show="visible"
    position="bottom"
    round
    :close-on-click-overlay="true"
    :style="{ height: '60vh' }"
  >
    <div class="popup-content">
      <h3 class="popup-title">筛选条件</h3>
      <!-- 内容 -->
      <van-checkbox-group v-model="selectedFilters">
        <van-cell-group inset>
          <van-cell v-for="item in filterOptions" :key="item.value" :title="item.label">
            <template #right-icon>
              <van-checkbox :name="item.value" />
            </template>
          </van-cell>
        </van-cell-group>
      </van-checkbox-group>

      <div class="popup-footer">
        <van-button plain round @click="onReset">重置</van-button>
        <van-button type="primary" round @click="onConfirm">确定</van-button>
      </div>
    </div>
  </van-popup>
</template>

<style lang="scss" scoped>
.popup-content {
  padding: $spacing-base;
}

.popup-title {
  text-align: center;
  font-size: 16px;
  font-weight: 600;
  margin-bottom: $spacing-base;
}

.popup-footer {
  display: flex;
  gap: $spacing-base;
  padding: $spacing-base;
  position: sticky;
  bottom: 0;
  background: #fff;

  .van-button {
    flex: 1;
  }
}
</style>
```

### 4.2 ActionSheet 操作菜单

```vue
<script setup lang="ts">
import { showActionSheet, showToast } from 'vant'

function handleMoreActions() {
  showActionSheet({
    actions: [
      { name: '分享给好友', color: '#333' },
      { name: '复制链接', color: '#333' },
      { name: '添加到收藏', color: '#333' }
    ],
    cancelText: '取消',
    closeOnClickAction: true,
    callback(action) {
      switch (action.name) {
        case '分享给好友':
          handleShare()
          break
        case '复制链接':
          copyLink()
          break
        // ...
      }
    }
  })
}
</script>
```

---

## 五、Tab 和导航模式

### 5.1 顶部标签页

```vue
<template>
  <van-tabs
    v-model:active="activeTab"
    animated
    swipeable
    sticky
    offset-top="46"
    @change="handleTabChange"
  >
    <van-tab
      v-for="tab in tabs"
      :key="tab.key"
      :title="tab.title"
      :name="tab.key"
      :badge="tab.badge"
    >
      <!-- 每个 Tab 内容独立组件，使用 v-if/v-show 控制 -->
      <component :is="tab.component" :key="tab.key" v-if="activeTab === tab.key" />
    </van-tab>
  </van-tabs>
</template>

<script setup lang="ts">
import { ref, shallowRef, markRaw } from 'vue'

interface TabItem {
  title: string
  key: string
  badge?: number | string
  component: ReturnType<typeof markRaw>
}

const activeTab = ref('all')

const tabs: TabItem[] = [
  { title: '全部', key: 'all', component: markRaw(AllAgentList) },
  { title: '对话型', key: 'chat', component: markRaw(ChatAgentList), badge: 3 },
  { title: '任务型', key: 'task', component: markRaw(TaskAgentList) }
]

function handleTabChange(name: string | number) {
  console.log('切换 Tab:', name)
}
</script>
```

### 5.2 底部导航栏

```vue
<template>
  <van-tabbar
    v-model="active"
    :fixed="true"
    :placeholder="true"
    :route="true"
    :safe-area-inset-bottom="true"
  >
    <van-tabbar-item
      v-for="item in tabItems"
      :key="item.name"
      :icon="item.icon"
      :name="item.name"
      :to="item.to"
      :badge="item.badge"
    >
      {{ item.label }}
    </van-tabbar-item>
  </van-tabbar>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const active = ref('home')

const tabItems = [
  { name: 'home', label: '首页', icon: 'home-o', to: '/mobile/home' },
  { name: 'agent', label: '智能体', icon: 'label-o', to: '/mobile/agent', badge: 'NEW' },
  { name: 'discover', label: '发现', icon: 'search', to: '/mobile/discover' },
  { name: 'mine', label: '我的', icon: 'user-o', to: '/mobile/mine' }
]
</script>
```

---

## 六、List 和 Cell 模式

### 6.1 分组列表

```vue
<template>
  <van-cell-group inset title="基础信息">
    <van-cell title="用户名" :value="userInfo.name" />
    <van-cell title="手机号" :value="userInfo.phone" is-link @click="handleEditPhone" />
    <van-cell title="邮箱" :value="userInfo.email" is-link />
  </van-cell-group>

  <van-cell-group inset title="偏好设置">
    <van-cell title="语言" :value="languageLabel" is-link @click="showLangPicker = true" />
    <van-cell title="深色模式" center>
      <template #right-icon>
        <van-switch v-model="isDarkMode" @change="toggleDarkMode" />
      </template>
    </van-cell>
  </van-cell-group>

  <van-cell-group inset title="危险操作">
    <van-cell title="注销账号" is-link @click="handleDeleteAccount">
      <template #title>
        <span class="danger-text">注销账号</span>
      </template>
    </van-cell>
  </van-cell-group>
</template>

<style lang="scss" scoped>
.danger-text {
  color: $danger-color;
}
</style>
```

### 6.2 自定义卡片列表

```vue
<template>
  <div class="agent-cards">
    <van-card
      v-for="agent in agents"
      :key="agent.id"
      :title="agent.name"
      :desc="agent.description"
      :thumb="agent.avatar"
      :price="agent.price"
      :origin-price="agent.originPrice"
      :tag="agent.tag"
      @click="handleClick(agent)"
    >
      <template #footer>
        <van-button size="small" type="primary" round>立即使用</van-button>
      </template>
    </van-card>
  </div>
</template>
```

---

## 七、PullRefresh 和 List（下拉刷新、无限滚动）

### 7.1 标准组合模式

```vue
<template>
  <van-pull-refresh
    v-model="refreshing"
    success-text="刷新成功"
    success-duration="1000"
    @refresh="onRefresh"
  >
    <van-list
      v-model:loading="loading"
      :finished="finished"
      finished-text="—— 已经到底了 ——"
      error-text="加载失败，点击重试"
      :immediate-check="false"
      offset="50"
      @load="onLoad"
      @error="onLoadError"
    >
      <template v-for="item in list" :key="item.id">
        <slot name="item" :item="item" />
      </template>
    </van-list>

    <!-- 空状态 -->
    <van-empty v-if="!loading && !refreshing && list.length === 0" description="暂无数据" />
  </van-pull-refresh>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'

interface ListState {
  page: number
  size: number
  list: Array<Record<string, unknown>>
}

const refreshing = ref(false)
const loading = ref(false)
const finished = ref(false)

const state = reactive<ListState>({
  page: 1,
  size: 10,
  list: []
})

async function onLoad() {
  try {
    const { data, total } = await api.getList({ page: state.page, size: state.size })
    state.list.push(...data)
    state.page++
    loading.value = false

    if (state.list.length >= total) {
      finished.value = true
    }
  } catch {
    loading.value = false
  }
}

async function onRefresh() {
  state.page = 1
  try {
    const { data, total } = await api.getList({ page: 1, size: state.size })
    state.list = data
    state.page = 2
    finished.value = data.length >= total
  } finally {
    refreshing.value = false
  }
}

function onLoadError() {
  // 点击重试时触发 onLoad
}
</script>
```

---

## 八、Upload 组件

```vue
<template>
  <van-uploader
    v-model="fileList"
    :max-count="3"
    :max-size="10 * 1024 * 1024"
    :preview-full-image="true"
    accept="image/*"
    upload-icon="photograph"
    :before-read="beforeRead"
    :after-read="afterRead"
    :before-delete="beforeDelete"
    @oversize="onOversize"
  />
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { showToast } from 'vant'
import type { UploaderFileListItem } from 'vant'

const fileList = ref<UploaderFileListItem[]>([])

function beforeRead(file: File | File[]) {
  const f = Array.isArray(file) ? file[0] : file
  // 限制文件类型
  if (!['image/jpeg', 'image/png', 'image/webp'].includes(f.type)) {
    showToast('请上传 JPG/PNG/WebP 格式图片')
    return false
  }
  return true
}

async function afterRead(file: UploaderFileListItem | UploaderFileListItem[]) {
  const item = Array.isArray(file) ? file[0] : file
  // 上传到服务器
  const formData = new FormData()
  if (item.file) {
    formData.append('file', item.file)
  }
  try {
    const { url } = await api.uploadFile(formData)
    // 更新状态
    item.status = 'done'
    item.message = '上传成功'
    item.url = url
  } catch {
    item.status = 'failed'
    item.message = '上传失败'
    showToast('上传失败')
  }
}

function onOversize() {
  showToast('文件大小不能超过 10MB')
}

function beforeDelete() {
  return true // 或弹窗确认
}
</script>
```

---

## 九、轻提示与加载

```typescript
// 统一封装 vant 提示
import { showToast, showLoadingToast, showSuccessToast, showFailToast, closeToast } from 'vant'

// 加载中
function showLoading(msg = '加载中...') {
  showLoadingToast({
    message: msg,
    forbidClick: true,       // 禁止背景点击
    duration: 0,             // 持续显示，手动关闭
    loadingType: 'spinner'
  })
}

// 隐藏加载
function hideLoading() {
  closeToast()
}

// 成功提示
function showSuccess(msg: string) {
  showSuccessToast(msg)
}

// 失败提示
function showFail(msg: string) {
  showFailToast(msg)
}

// 带图标提示
function showInfo(msg: string) {
  showToast({
    message: msg,
    icon: 'info-o'
  })
}
```

---

## 十、与 TypeScript 集成

```typescript
import type {
  FormInstance,               // 表单实例
  PickerInstance,             // 选择器实例
  UploaderFileListItem,       // 上传文件列表项
  ActionSheetAction,          // 操作菜单项
  CalendarDayItem,            // 日历日期项
  /* 事件类型 */
  UploaderAfterRead,          // 上传后回调参数
  PickerConfirmEventParams,   // 选择器确认参数
  CalendarConfirmEventParams, // 日历确认参数
} from 'vant'

// 表单 ref
const formRef = ref<FormInstance>()
// 调用校验
const valid = await formRef.value?.validate()

// 选择器 ref
const pickerRef = ref<PickerInstance>()

// 上传文件列表类型
const fileList = ref<UploaderFileListItem[]>([])
```

---

## 十一、移动端常见陷阱与最佳实践

### 11.1 iOS 安全区域适配

```vue
<template>
  <!-- 顶部安全区域 -->
  <div class="safe-top" />

  <!-- 底部操作按钮需要适配安全区域 -->
  <van-button
    class="submit-btn"
    type="primary"
    block
    round
    safe-area-inset-bottom
  >
    提交
  </van-button>
</template>

<style lang="scss" scoped>
// 全局 CSS
body {
  // iOS 安全区域内边距自动适配
  padding: env(safe-area-inset-top) env(safe-area-inset-right)
           env(safe-area-inset-bottom) env(safe-area-inset-left);
}
</style>
```

### 11.2 输入框键盘遮挡

```vue
<template>
  <!-- Vant 自动处理键盘遮挡，但建议手动确认 -->
  <div class="form-page" :style="{ paddingBottom: `${keyboardHeight}px` }">
    <van-field v-model="text" @focus="onFocus" @blur="onBlur" />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const keyboardHeight = ref(0)

function onFocus() {
  // 延迟等待键盘弹出
  setTimeout(() => {
    keyboardHeight.value = 300 // 预估键盘高度
  }, 300)
}

function onBlur() {
  keyboardHeight.value = 0
}
</script>
```

### 11.3 点击延迟和 fastclick

Vant 已在内部处理移动端 300ms 延迟，无需额外引入 fastclick：
- `<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">`
- Vant 组件自带触摸优化

### 11.4 页面滚动穿透

弹窗打开时，固定背景页面防止滚动：

```vue
<template>
  <van-popup
    v-model:show="visible"
    :lock-scroll="true"
    @open="lockBodyScroll"
    @closed="unlockBodyScroll"
  >
    <!-- 内容 -->
  </van-popup>
</template>

<script setup lang="ts">
function lockBodyScroll() {
  document.body.style.overflow = 'hidden'
}

function unlockBodyScroll() {
  document.body.style.overflow = ''
}
</script>
```

### 11.5 密码输入安全

```vue
<template>
  <van-field
    v-model="password"
    :type="passwordVisible ? 'text' : 'password'"
    placeholder="请输入密码"
    :right-icon="passwordVisible ? 'eye-o' : 'closed-eye'"
    @click-right-icon="passwordVisible = !passwordVisible"
  />
</template>
```

---

## 十二、性能优化

1. **列表虚拟滚动**：超长列表（200+ 项）使用 `<van-virtual-list>` 替代普通列表。
2. **图片懒加载**：使用 `v-lazy` 指令（需引入 `@vant/lazyload`）。
3. **Tab 切换**：非当前 Tab 内容使用 `v-if` 销毁，或使用 `keep-alive` 缓存。
4. **预加载路由**：在首页空闲时预加载频繁访问的子页面 JS。
5. **Skeleton 骨架屏**：使用 `van-skeleton` 替代 loading spinner，提升感知性能。

### 检查清单

- [ ] 已配置 `postcss-pxtorem` 或 `postcss-px-to-viewport`
- [ ] 所有页面适配安全区域（`safe-area-inset-*`）
- [ ] 列表使用 `van-pull-refresh` + `van-list` 组合
- [ ] 弹窗开启 `lock-scroll` 防止穿透
- [ ] 表单使用 `van-form` + `rules` 校验
- [ ] 上传组件限制文件类型和大小
- [ ] iOS 输入框键盘遮挡已处理
- [ ] 底部操作按钮考虑 Tabbar 和安全区域高度
- [ ] 使用 `vant` 内置的 `showToast` 等 API，不引入第三方
- [ ] 对超过 200 项的列表使用虚拟滚动
