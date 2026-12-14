---
title: vue3 defineProps的使用
tags:
  - Vue3
  - defineProps
  - Composition API
  - TypeScript
comments: true
toc: true
toc_number: true
toc_style_simple: false
copyright: true
copyright_author: iehtian
mathjax: false
katex: false
aplayer: false
highlight_shrink: false
aside: true
abcjs: false
noticeOutdate: false
date: 2025-12-11 22:55:16
updated: 2026-11-25
categories:
  - 前端
  - Vue
keywords:
  - Vue3
  - defineProps
  - 运行时声明
  - 类型声明
description: "Vue 3 中 defineProps 的三种声明写法（数组、对象、类型声明）及核心区别对比，以及默认值、解构与响应式等使用要点。"
top_img:
cover: https://picsum.photos/id/119/800/450
copyright_author_href:
copyright_url:
copyright_info:
---

`defineProps` 用于在 `<script setup>` 中声明组件接收的 props，返回值是一个只读的响应式对象。

## 1. 三种声明写法

三种写法能力逐级递增：数组语法只能声明名字，对象语法提供完整的运行时校验，类型声明把校验提前到编译期。选择的核心依据是「是否用 TS」和「是否需要运行时校验」。当前主流：TS 项目用类型声明（Vue 3.5 起配合解构默认值，见 3.1），非 TS 项目用对象语法；数组语法基本只见于旧代码。

### 1.1 数组语法

最简形式，只声明 prop 名，类型、默认值、校验全部无法表达：

```js
const props = defineProps(['title', 'count'])
```

- 适用：快速原型、demo、纯展示组件等临时代码
- 局限：后续要加默认值或校验时必须整体改写为对象语法，无法渐进扩展，正式代码不建议使用

### 1.2 对象语法

运行时声明的完整形态，类型、必填、默认值、自定义校验都支持，校验发生在运行时（开发环境控制台告警）：

```js
const props = defineProps({
  title: { type: String, required: true },
  count: { type: Number, default: 0, validator: (value) => value >= 0 },
  tags: { type: Array, default: () => [] } // 对象/数组默认值必须用工厂函数
})
```

- 适用：不使用 TS 的项目；或需要 `validator` 在运行时校验枚举值、数值范围等类型系统表达不了的约束
- TS 下复杂类型用 `PropType<T>` 辅助：`user: { type: Object as PropType<UserInfo>, required: true }`

### 1.3 基于类型的声明

只传类型参数，编译期生成对应的运行时声明，校验提前到编译期，编辑器内即时报错。类型参数可直接内联类型字面量，无需先定义 interface：

```ts
const props = defineProps<{ title: string; count?: number }>()
```

字段较多或类型需要复用时，再单独定义 interface/type 传入，两者等价：

```ts
interface Props {
  title: string
  count?: number
}

const props = defineProps<Props>()
```

- 适用：TS 项目的默认选择，类型提示与可读性最好，是当前主流写法
- 可选字段用 `?` 标记
- 局限：不支持 `validator`，无法在运行时做自定义校验
- 演进：Vue 3.2 随 `<script setup>` 引入，最初类型参数只能写在本文件内；3.3 起支持导入的类型；3.5 起响应式解构稳定（见 3.1），默认值直接写在解构中，成为当前推荐的完整形态

## 2. 三种写法的核心区别

| 维度 | 数组语法 | 对象语法 | 类型声明 |
| --- | --- | --- | --- |
| 是否需要 TS | 否 | 否 | 是 |
| 校验能力 | 无 | 运行时校验 | 编译期类型检查 |
| 默认值 | 不支持 | `default` 选项 | 不支持 |
| 自定义校验 | 不支持 | 支持 `validator` | 不支持 |
| 复杂类型表达 | 无法表达 | 需 `PropType<T>` 辅助 | 直接用 interface/type |

注意：运行时写法（数组/对象语法）与类型声明不能在同一个 `defineProps` 中混用，要么传运行时参数，要么只传类型参数。

## 3. 使用 props

```vue
<script setup>
import { computed } from 'vue'

const props = defineProps({ message: String, count: Number })

const doubleCount = computed(() => props.count * 2)
</script>

<template>
  <!-- 模板中可直接使用 prop 名，无需 props. 前缀 -->
  <p>{{ message }}</p>
  <p>{{ doubleCount }}</p>
</template>
```

- 脚本中必须通过 `props.xxx` 访问

### 3.1 解构与响应式

- Vue 3.4 及之前：直接解构会丢失响应性，需用 `toRefs(props)`
- Vue 3.5+：响应式 props 解构（Reactive Props Destructure）已稳定，直接解构保持响应式，默认值可直接写在解构里

```ts
// Vue 3.4 及之前
const { title } = toRefs(props)

// Vue 3.5+：保持响应式，默认值直接写在解构里
const { title, count = 0 } = defineProps<{ title: string; count?: number }>()
```

- 需要完整 props 对象的场合（`watch(props)`、整体透传给子组件等）仍用不解构形态 `const props = defineProps<Props>()`

## 4. 常见注意事项

- `defineProps` 是编译器宏，无需从 Vue 导入，只能在 `<script setup>` 顶层使用
- `Boolean` 类型有特殊转换行为：父组件传空值 `<Comp disabled />` 等价于 `true`
