# CSS / SCSS 样式规范

> 适用 Vue 3 + TypeScript 项目，统一 SCSS/Less 写法、BEM 命名、响应式、暗黑模式等规范。

---

## 一、预处理与工具链

### 1.1 预处理器选择

本项目默认使用 **SCSS**。Vite 项目安装即可用，无需额外配置：

```bash
pnpm add -D sass
```

### 1.2 PostCSS 配置

`postcss.config.js`：

```js
export default {
  plugins: {
    // 自动添加浏览器前缀
    autoprefixer: {
      overrideBrowserslist: [
        'Android >= 4.4',
        'iOS >= 9',
        'Chrome >= 64',
        'Safari >= 12',
        'Edge >= 79',
        'Firefox >= 78'
      ]
    },
    // 移动端 px -> rem 转换（使用 postcss-pxtorem）
    // 'postcss-pxtorem': {
    //   rootValue: 37.5,  // 基于 375px 设计稿
    //   propList: ['*'],
    //   exclude: /node_modules\/(?!vant)/i
    // }
  }
}
```

### 1.3 全局 SCSS 变量注入

`vite.config.ts` 中配置：

```typescript
css: {
  preprocessorOptions: {
    scss: {
      additionalData: `
        @use "@/styles/variables" as *;
        @use "@/styles/mixins" as *;
      `,
      charset: false
    }
  }
}
```

> **注意**：`additionalData` 中只放变量、mixin 等不产生 CSS 输出的代码，避免在每个组件中重复输出样式。

---

## 二、样式作用域策略

| 方案 | 使用场景 | 优先级 |
|------|----------|--------|
| `<style scoped>` | 绝大多数组件样式 | 默认首选 |
| `<style module>` | 需要动态绑定类名的组件 | 次选 |
| 全局样式 `styles/` | 重置样式、全局工具类、主题变量 | 项目级基础 |

### 2.1 Scoped 样式

```vue
<template>
  <div class="user-card">
    <h3 class="user-card__title">{{ name }}</h3>
    <p class="user-card__desc">{{ bio }}</p>
  </div>
</template>

<style lang="scss" scoped>
.user-card {
  padding: 16px;
  border-radius: 8px;
  background-color: $bg-white;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);

  &__title {
    font-size: 16px;
    font-weight: 600;
    color: $text-primary;
    margin-bottom: 8px;
  }

  &__desc {
    font-size: 14px;
    color: $text-secondary;
    line-height: 1.5;
  }

  &:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  }
}
</style>
```

### 2.2 CSS Modules

```vue
<template>
  <div :class="$style.card">
    <h3 :class="$style.title">{{ name }}</h3>
  </div>
</template>

<style lang="scss" module>
.card {
  padding: 16px;
  border: 1px solid #e5e5e5;
}

.title {
  font-size: 18px;
  font-weight: 700;
}
</style>
```

> 使用 CSS Modules 时，在 TypeScript 中可以获得类型提示（需配置）。适合需要动态组合类名的场景。

### 2.3 深度选择器

穿透子组件样式（仅在必要时使用）：

```vue
<style lang="scss" scoped>
// 使用 :deep() 替代废弃的 >>> 和 /deep/
.container {
  :deep(.el-input__inner) {
    border-radius: 4px;
    font-size: 14px;
  }

  :deep(.van-cell__title) {
    color: $text-primary;
  }
}
</style>
```

---

## 三、BEM 命名规范（可选）

本项目推荐对**自定义组件**使用简化版 BEM：

```
.block {}                     // 块
.block__element {}            // 元素
.block--modifier {}           // 修饰符
.block__element--modifier {}  // 元素修饰符
```

```scss
// 示例：AI 智能体卡片
.agent-card {
  background: #fff;
  border-radius: 12px;

  &__avatar {
    width: 48px;
    height: 48px;
    border-radius: 50%;
  }

  &__name {
    font-weight: 600;
    font-size: 16px;
  }

  &__description {
    color: $text-secondary;
    font-size: 14px;
  }

  &--featured {
    border: 2px solid $primary-color;
    box-shadow: 0 0 12px rgba($primary-color, 0.15);
  }

  &--disabled {
    opacity: 0.5;
    pointer-events: none;
  }
}
```

> **UI 库组件（Element Plus / Vant）不强制 BEM**，直接使用库自身的类名覆盖即可。

---

## 四、CSS 变量与 Design Token

### 4.1 全局变量定义

`src/styles/variables.scss`：

```scss
// ========== 颜色系统 ==========
$primary-color: #4f46e5;
$primary-light: #818cf8;
$primary-dark: #3730a3;
$success-color: #10b981;
$warning-color: #f59e0b;
$danger-color: #ef4444;
$info-color: #3b82f6;

// 文字颜色
$text-primary: #1f2937;
$text-regular: #374151;
$text-secondary: #6b7280;
$text-placeholder: #9ca3af;
$text-disabled: #d1d5db;

// 背景颜色
$bg-white: #ffffff;
$bg-page: #f3f4f6;
$bg-card: #ffffff;
$bg-hover: #f9fafb;
$bg-active: #e5e7eb;

// 边框颜色
$border-base: #e5e7eb;
$border-light: #f3f4f6;
$border-dark: #d1d5db;

// ========== 间距系统（4px 基准） ==========
$spacing-xs: 4px;
$spacing-sm: 8px;
$spacing-md: 12px;
$spacing-base: 16px;
$spacing-lg: 24px;
$spacing-xl: 32px;
$spacing-2xl: 48px;
$spacing-3xl: 64px;

// ========== 字体 ==========
$font-family-base: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
  'Helvetica Neue', Arial, 'Noto Sans SC', 'PingFang SC', 'Microsoft YaHei',
  sans-serif;
$font-size-xs: 12px;
$font-size-sm: 13px;
$font-size-base: 14px;
$font-size-md: 16px;
$font-size-lg: 18px;
$font-size-xl: 20px;
$font-size-2xl: 24px;
$font-size-3xl: 30px;

// ========== 圆角 ==========
$radius-sm: 4px;
$radius-base: 6px;
$radius-lg: 8px;
$radius-xl: 12px;
$radius-round: 50%;

// ========== 阴影 ==========
$shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.04);
$shadow-base: 0 2px 8px rgba(0, 0, 0, 0.06);
$shadow-lg: 0 4px 16px rgba(0, 0, 0, 0.08);
$shadow-xl: 0 8px 32px rgba(0, 0, 0, 0.1);

// ========== z-index ==========
$z-dropdown: 1000;
$z-sticky: 1020;
$z-fixed: 1030;
$z-modal-backdrop: 1040;
$z-modal: 1050;
$z-popover: 1060;
$z-tooltip: 1070;
$z-toast: 1080;
```

### 4.2 CSS 自定义属性（用于动态切换）

```scss
// src/styles/themes.scss
:root {
  // 颜色变量（可在 :root 中定义用于暗黑模式切换）
  --color-primary: #{$primary-color};
  --color-primary-light: #{$primary-light};
  --color-primary-dark: #{$primary-dark};

  --color-bg-page: #{$bg-page};
  --color-bg-card: #{$bg-card};
  --color-bg-hover: #{$bg-hover};

  --color-text-primary: #{$text-primary};
  --color-text-regular: #{$text-regular};
  --color-text-secondary: #{$text-secondary};

  --color-border-base: #{$border-base};
  --color-border-dark: #{$border-dark};

  --font-family: #{$font-family-base};
  --font-size-base: #{$font-size-base};
  --radius-base: #{$radius-base};
  --shadow-base: #{$shadow-base};
}
```

> 组件内部尽量使用 SCSS 变量（`$xxx`），仅在需要运行时切换的场景使用 CSS 自定义属性（`--xxx`）。

---

## 五、响应式设计

### 5.1 断点定义

```scss
// mixins.scss
// 断点：与 Element Plus 对齐
$breakpoints: (
  'xs': 0,
  'sm': 576px,
  'md': 768px,
  'lg': 992px,
  'xl': 1200px,
  'xxl': 1400px
);

// 移动端优先（min-width）
@mixin respond-to($breakpoint) {
  $width: map-get($breakpoints, $breakpoint);
  @if $width {
    @media (min-width: $width) {
      @content;
    }
  }
}

// 仅移动端
@mixin mobile-only {
  @media (max-width: #{map-get($breakpoints, 'md') - 1px}) {
    @content;
  }
}

// 仅桌面端
@mixin desktop-only {
  @media (min-width: #{map-get($breakpoints, 'lg')}) {
    @content;
  }
}
```

### 5.2 使用示例

```scss
.search-panel {
  display: flex;
  flex-direction: column;
  gap: $spacing-md;
  padding: $spacing-base;

  @include respond-to('md') {
    flex-direction: row;
    align-items: center;
    padding: $spacing-lg;
  }

  @include respond-to('xl') {
    max-width: 1200px;
    margin: 0 auto;
  }
}

.dashboard-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: $spacing-base;

  @include respond-to('sm') {
    grid-template-columns: repeat(2, 1fr);
  }

  @include respond-to('lg') {
    grid-template-columns: repeat(3, 1fr);
  }

  @include respond-to('xl') {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

### 5.3 容器查询（现代浏览器）

```scss
// 基于父容器而非视口
.card-container {
  container-type: inline-size;
  container-name: card;
}

@container card (min-width: 360px) {
  .agent-card {
    flex-direction: row;
    align-items: flex-start;
  }
}
```

---

## 六、Flexbox 与 Grid 布局

### 6.1 Flexbox 公共 Mixins

```scss
// Flex 布局快捷 mixin
@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

@mixin flex-between {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

@mixin flex-column {
  display: flex;
  flex-direction: column;
}

@mixin flex-wrap {
  display: flex;
  flex-wrap: wrap;
}

@mixin inline-flex-center {
  display: inline-flex;
  align-items: center;
}
```

### 6.2 Grid 公共 Mixins

```scss
// 自适应网格（自动计算列数）
@mixin auto-grid($min-column-width: 280px, $gap: $spacing-base) {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax($min-column-width, 1fr));
  gap: $gap;
}
```

### 6.3 实际使用

```vue
<template>
  <div class="toolbar">
    <div class="toolbar__left">
      <slot name="left" />
    </div>
    <div class="toolbar__right">
      <slot name="right" />
    </div>
  </div>
</template>

<style lang="scss" scoped>
.toolbar {
  @include flex-between;
  padding: $spacing-base;
  border-bottom: 1px solid $border-base;

  &__left,
  &__right {
    @include inline-flex-center;
    gap: $spacing-sm;
  }
}
</style>
```

---

## 七、暗黑模式

### 7.1 使用 Element Plus 暗黑变量

```scss
// src/styles/dark.scss
html.dark {
  // 全局背景色
  --color-bg-page: #141414;
  --color-bg-card: #1f1f1f;
  --color-bg-hover: #2a2a2a;

  // 文字颜色
  --color-text-primary: #e5e7eb;
  --color-text-regular: #d1d5db;
  --color-text-secondary: #9ca3af;

  // 边框
  --color-border-base: #333;
  --color-border-dark: #444;

  // 阴影替换
  --shadow-base: 0 2px 8px rgba(0, 0, 0, 0.3);

  // 通过给 Element Plus 添加 dark class
  color-scheme: dark;
}

// 在组件中使用 CSS 变量实现自动适配
.page-container {
  background-color: var(--color-bg-page);
  color: var(--color-text-primary);
}
```

### 7.2 暗黑模式切换 Hook

```typescript
// composables/useDarkMode.ts
import { ref, watchEffect } from 'vue'

const isDark = ref(false)

export function useDarkMode() {
  // 从 localStorage 或系统偏好读取
  const stored = localStorage.getItem('theme')
  if (stored) {
    isDark.value = stored === 'dark'
  } else {
    isDark.value = window.matchMedia('(prefers-color-scheme: dark)').matches
  }

  watchEffect(() => {
    document.documentElement.classList.toggle('dark', isDark.value)
    localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
  })

  function toggle() {
    isDark.value = !isDark.value
  }

  return { isDark, toggle }
}
```

### 7.3 CSS prefers-color-scheme 降级方案

```scss
// 无 JS 时的基础适配
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg-page: #141414;
    --color-bg-card: #1f1f1f;
    --color-text-primary: #e5e7eb;
  }
}
```

---

## 八、动画与过渡

### 8.1 过渡类名

```css
/* src/styles/transitions.scss */

/* 淡入淡出 */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* 从下往上滑入 */
.slide-up-enter-active,
.slide-up-leave-active {
  transition: transform 0.3s ease, opacity 0.3s ease;
}
.slide-up-enter-from {
  transform: translateY(20px);
  opacity: 0;
}
.slide-up-leave-to {
  transform: translateY(-10px);
  opacity: 0;
}

/* 列表过渡 */
.list-enter-active {
  transition: all 0.5s ease;
}
.list-leave-active {
  transition: all 0.3s ease;
}
.list-enter-from {
  opacity: 0;
  transform: translateX(30px);
}
.list-leave-to {
  opacity: 0;
  transform: translateX(-30px);
}
.list-move {
  transition: transform 0.5s ease;
}
```

### 8.2 关键帧动画

```scss
@keyframes shimmer {
  0% {
    background-position: -200% 0;
  }
  100% {
    background-position: 200% 0;
  }
}

@keyframes pulse-ring {
  0% {
    transform: scale(0.8);
    opacity: 0.8;
  }
  100% {
    transform: scale(2.4);
    opacity: 0;
  }
}

// 骨架屏闪烁
.skeleton {
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}
```

### 8.3 使用 `will-change` 优化性能

```scss
// 对频繁触发动画的元素添加 will-change
.animated-element {
  will-change: transform, opacity;
  transition: transform 0.3s ease;

  // 动画结束后移除，避免持续占用内存
  &:active {
    transform: scale(0.97);
  }
}
```

---

## 九、常用工具类

`src/styles/utilities.scss`（全局引入）：

```scss
// ========== 布局 ==========
.flex-center { @include flex-center; }
.flex-between { @include flex-between; }
.flex-column { @include flex-column; }
.flex-1 { flex: 1; }
.flex-grow { flex-grow: 1; }

// ========== 文字 ==========
.text-center { text-align: center; }
.text-left { text-align: left; }
.text-right { text-align: right; }
.text-primary { color: $text-primary; }
.text-secondary { color: $text-secondary; }
.text-danger { color: $danger-color; }
.text-success { color: $success-color; }

.font-bold { font-weight: 700; }
.font-semibold { font-weight: 600; }
.font-medium { font-weight: 500; }

.text-xs { font-size: $font-size-xs; }
.text-sm { font-size: $font-size-sm; }
.text-base { font-size: $font-size-base; }
.text-lg { font-size: $font-size-lg; }
.text-xl { font-size: $font-size-xl; }

.text-ellipsis {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.text-ellipsis-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

// ========== 间距 ==========
.m-auto { margin: 0 auto; }
.mt-sm { margin-top: $spacing-sm; }
.mt-base { margin-top: $spacing-base; }
.mt-lg { margin-top: $spacing-lg; }
.mb-base { margin-bottom: $spacing-base; }
.mb-lg { margin-bottom: $spacing-lg; }
.pt-base { padding-top: $spacing-base; }
.pb-base { padding-bottom: $spacing-base; }
.px-base { padding-left: $spacing-base; padding-right: $spacing-base; }
.py-base { padding-top: $spacing-base; padding-bottom: $spacing-base; }

// ========== 光标 ==========
.cursor-pointer { cursor: pointer; }
.cursor-not-allowed { cursor: not-allowed; }
.pointer-events-none { pointer-events: none; }

// ========== 显示 / 隐藏 ==========
.hidden { display: none !important; }

// 仅屏幕阅读器可见
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}

// ========== 滚动 ==========
.scrollbar-thin {
  &::-webkit-scrollbar {
    width: 6px;
    height: 6px;
  }
  &::-webkit-scrollbar-thumb {
    background: #c1c1c1;
    border-radius: 3px;
  }
  &::-webkit-scrollbar-track {
    background: transparent;
  }
}
```

---

## 十、性能注意事项

1. **避免过深的 CSS 选择器嵌套**：SCSS 嵌套不超过 3 层，降低匹配成本。
2. **优先使用 CSS 动画**：`transform` 和 `opacity` 动画性能最佳，避免对 `width`/`height`/`top`/`left` 做动画。
3. **减少全局样式污染**：非工具类不要写在全局 CSS 中，优先使用 scoped。
4. **避免 `@import` 在 SCSS 中**：使用 `@use` 和 `@forward`（Dart Sass）。
5. **构建时去除无用 CSS**：可配合 PurgeCSS 或 UnoCSS 做 Tree Shaking。
6. **图片和背景**：优先使用 CSS 渐变/阴影代替小图标/背景图，减少 HTTP 请求。
7. **`will-change` 谨慎使用**：仅对确实需要优化的元素添加，动画结束移除。

### 检查清单

- [ ] 所有组件样式使用 `<style scoped>`
- [ ] SCSS 变量从 `variables.scss` 统一导入
- [ ] 避免魔法数字，使用 `$spacing-*` 系列
- [ ] 响应式使用 `@include respond-to()` mixin
- [ ] 暗黑模式对关键页面进行适配
- [ ] 动画使用 `transform`/`opacity`
- [ ] 选择器嵌套不超过 3 层
- [ ] 避免使用 `!important`，除非覆盖第三方库样式
- [ ] 页面最小宽度 320px 下不坏掉
- [ ] 字体族包含中文字体回退方案
