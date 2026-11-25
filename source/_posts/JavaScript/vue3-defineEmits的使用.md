---
title: Vue 3 defineEmits 的使用
date: 2026-11-24
updated: 2026-11-25
tags:
  - Vue3
  - defineEmits
  - Composition API
  - TypeScript
categories:
  - 前端
  - Vue
keywords: Vue3, defineEmits, 自定义事件, 调用签名语法, TypeScript
description: Vue 3 中 defineEmits 的三种声明写法、官方推荐的调用签名语法，以及 emit 多个参数、可选参数的常用技巧。
top_img:
comments: true
cover: https://picsum.photos/id/140/800/450
toc: true
toc_number: true
toc_style_simple: false
copyright: true
copyright_author: iehtian
copyright_author_href:
copyright_url:
copyright_info:
mathjax: false
katex: false
aplayer: false
highlight_shrink: false
aside: true
abcjs: false
noticeOutdate: false
---

`defineEmits` 用于在 `<script setup>` 中声明组件可触发的自定义事件，返回值即触发函数 `emit`。

## 1. 三种声明写法

### 1.1 运行时声明（Runtime Declaration）

最原始的方式，无类型支持：

```ts
// 数组形式
const emit = defineEmits(['add', 'delete'])

// 对象形式（可附带校验函数）
const emit = defineEmits({
  add: (parentId: number) => typeof parentId === 'number',
  delete: (id: number) => typeof id === 'number',
})
```

### 1.2 命名元组语法（Named Tuple Syntax）

Vue 3.3 之前的类型声明方式，仍兼容可用：

```ts
const emit = defineEmits<{
  add: [parentId: number]
  delete: [id: number]
}>()
```

### 1.3 调用签名语法（Call Signature Syntax）✅ 官方推荐

Vue 3.3 引入，属于「基于类型的声明（Type-based Declaration）」：

```ts
const emit = defineEmits<{
  (e: 'add', parentId: number): void
  (e: 'delete', id: number): void
}>()
```

官方推荐理由：

- 更简洁直观，参数列表写法与普通函数一致
- 与 `defineProps` 的类型声明风格统一
- 支持重载、可选参数等更复杂的场景

## 2. emit 多个参数

多参数在签名里顺次列出，触发与接收都按声明顺序：

```ts
const emit = defineEmits<{
  (e: 'add', parentId: number, name: string): void
  (e: 'delete', id: number, force: boolean): void
}>()

emit('add', props.id, '新空间')
emit('delete', 1, true)
```

```vue
<!-- 父组件 -->
<ZoneManageNode @add="(parentId, name) => ..." />
```

注意：触发时传参的数量、类型必须与声明一致，否则 TS 报错。

### 2.1 参数较多时打包成对象

后续加字段不影响已有代码：

```ts
const emit = defineEmits<{
  (e: 'add', payload: { parentId: number; name: string }): void
}>()

emit('add', { parentId: props.id, name: '新空间' })
```

### 2.2 可选参数

用 `?` 标记：

```ts
const emit = defineEmits<{
  (e: 'delete', id: number, reason?: string): void
}>()

emit('delete', 1)           // 合法
emit('delete', 1, '误操作') // 也合法
```
