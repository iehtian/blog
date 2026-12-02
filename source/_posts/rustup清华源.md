---
title: 为 rustup 配置清华 TUNA 镜像源
date: 2026-12-03
updated: 2026-12-03
tags: [Rust, rustup, 镜像源]
categories: rust
keywords: rustup, RUSTUP_DIST_SERVER, RUSTUP_UPDATE_ROOT, 清华源, TUNA, 镜像加速
description: 用 RUSTUP_DIST_SERVER 与 RUSTUP_UPDATE_ROOT 把 rustup 的工具链下载和自身更新切到清华 TUNA 镜像，说明两个变量的分工、安装前后的配置时机，以及 crates.io 依赖不受其影响的原因。
top_img:
comments: true
cover: https://picsum.photos/id/1060/800/450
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

## 1. 两个变量的分工

| 变量 | 指向内容 | 受影响的命令 |
| --- | --- | --- |
| `RUSTUP_DIST_SERVER` | 工具链与组件的分发服务器：rustc、cargo、std、clippy、rustfmt、各 target 平台包 | `rustup update`、`rustup toolchain install`、`rustup target add`、`rustup component add` |
| `RUSTUP_UPDATE_ROOT` | rustup 自身安装包的服务器 | `rustup self update`、首次安装用的 `rustup-init` |

TUNA 把两者放在同一路径下，`RUSTUP_UPDATE_ROOT` 是 `RUSTUP_DIST_SERVER` 下的 `rustup` 子目录，不是照抄同一个值。

## 2. 配置

```bash
export RUSTUP_DIST_SERVER=https://mirrors.tuna.tsinghua.edu.cn/rustup
export RUSTUP_UPDATE_ROOT=https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup
```
