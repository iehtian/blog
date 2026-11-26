---
title: C++const对象
tags: [C++, const]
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
date: 2026-01-15 20:34:18
updated: 2026-01-15 20:34:18
categories: [C++]
keywords: C++, const 对象, const 成员函数, 常量正确性, 调用规则
description: const 对象与非 const 对象调用成员函数的规则速记：const 对象只能调用 const 成员函数。
top_img:
cover: https://picsum.photos/id/100/800/450
copyright_author_href:
copyright_url:
copyright_info:
---
```
非const对象 → 可以调用 const函数 ✓
非const对象 → 可以调用 非const函数 ✓

const对象 → 可以调用 const函数 ✓
const对象 → 不能调用 非const函数 ✗
```