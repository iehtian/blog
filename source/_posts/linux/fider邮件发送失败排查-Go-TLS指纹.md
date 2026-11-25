---
title: Fider 邮件发送失败排查：腾讯企业邮 WAF 拦截 Go TLS 指纹
date: 2026-11-24
updated: 2026-11-25
tags:
  - Docker
  - SMTP
  - TLS
  - Postfix
  - Fider
  - 排障
categories: linux
keywords: Fider, SMTP, 腾讯企业邮, JA3, TLS 指纹, Postfix 中继, Go, EOF
description: Fider 通过腾讯企业邮发送邮件时每次恰好 120 秒后 EOF 失败的排查记录：根因是 WAF 按 JA3 指纹静默丢弃 Go 客户端的握手包，解决方案是加一层 Postfix 内网中继换掉 TLS 指纹。
top_img:
comments: true
cover: https://picsum.photos/id/170/800/450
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

环境：Docker Compose（getfider/fider:stable ≈ v0.38.2）+ 腾讯企业邮箱（exmail）。

## 1. 现象

Fider 后台任务发送登录/注册验证邮件时 panic：

```
failed to send email with template signin_email (app/services/email/smtp/smtp.go:105)
- EOF
Task 'Send sign in email' finished in 120088ms (panicked)
```

每次任务恰好耗时 **120 秒**后以 `EOF` 失败，邮件发不出去，注册/登录流程卡死。

## 2. 排查过程（逐条排除）

| 假设 | 验证方法 | 结果 |
| --- | --- | --- |
| 网络不通 | 宿主机及 Docker 容器内用 openssl 测试腾讯企业邮 465/587 | ✅ 均秒连，TLS 握手正常 |
| 账号密码错误 | 容器内用 python smtplib 走 587 STARTTLS 登录 | ✅ `235 Authentication successful` |
| 465 隐式 TLS 不兼容 | 改 587 + `EMAIL_SMTP_ENABLE_STARTTLS=true` 重试 | ❌ 依然 120 秒后 EOF |
| Fider 客户端有 bug | 宿主机 2525 架设 SMTP 监听（honeypot）观察 Fider 行为 | ✅ EHLO/AUTH 对话瞬间完成，客户端行为正常 |

关键对照：**openssl 和 python（都基于 OpenSSL）从同一 Docker 网络连接腾讯全部成功；只有 Go 编写的 Fider 失败。**

## 3. 根本原因

**腾讯企业邮前置 WAF 对 TLS ClientHello 做指纹（JA3）识别，静默丢弃 Go 客户端的握手包。**

- Go 使用原生 TLS 栈，ClientHello 的指纹特征与 OpenSSL 不同；
- WAF 识别后**不 RST、不应答**，直接挂起连接；
- 双方互等 120 秒后服务端超时关闭 → 表现为 `EOF`。

注意：此结论未做抓包实证，但它是唯一与全部证据一致的解释；腾讯系服务对非 OpenSSL 指纹静默拦截是已知行为。最初 465 配置下的失败更直接：Fider 明文等服务端 banner，服务端等 ClientHello，双向死等——即上表第 3 行假设背后的机制。

## 4. 解决方案

不修改 Fider，改网络拓扑——在 docker-compose 中增加 **Postfix 内网中继**（`boky/postfix`）：

```
Fider ──明文, 仅 docker 内网──► relay (Postfix) ──587 STARTTLS + SASL 认证──► smtp.exmail.qq.com
```

```yaml
  fider:
    environment:
      EMAIL_SMTP_HOST: relay        # 指向内网中继
      EMAIL_SMTP_PORT: 25
      EMAIL_SMTP_ENABLE_STARTTLS: "false"
      # 不再需要 EMAIL_SMTP_USERNAME / PASSWORD

  relay:
    image: boky/postfix
    restart: unless-stopped
    environment:
      RELAYHOST: "[smtp.exmail.qq.com]:587"
      RELAYHOST_USERNAME: noreply@your-domain.com
      RELAYHOST_PASSWORD: <客户端授权码>
      ALLOWED_SENDER_DOMAINS: your-domain.com
      POSTFIX_smtp_tls_security_level: encrypt
```

为什么该方案能解决：

1. **换掉 TLS 指纹**：真正与腾讯服务器握手的是 Postfix（基于 OpenSSL），与验证成功的 python/openssl 指纹一致，WAF 放行；
2. **解耦客户端差异**：Fider 只和本网中继通信，无 TLS、无认证，隐式 TLS / STARTTLS 的模式差异由 Postfix 统一处理；
3. **凭据收敛**：SMTP 密码只存在于 relay 配置中，中继不暴露任何外网端口，攻击面反而更小。

## 5. 验证

```
postfix/smtp: to=<user@your-domain.com>, relay=smtp.exmail.qq.com[112.53.42.125]:587,
              dsn=2.0.0, status=sent (250 Ok: queued as ...)
fider: Task 'Send sign up email' finished in 97ms (committed)
```

验证邮件成功送达，站点注册流程恢复。

## 6. 备注

- relay 日志中 IPv6 `Network is unreachable` 和 `sasl-xoauth2` 警告为无害噪音；
- 本机无法直接访问 GitHub/raw.githubusercontent.com 时，Fider 源码可通过 goproxy.cn 下载模块 zip 获取（`https://goproxy.cn/github.com/getfider/fider/@v/<version>.zip`）；
- 排障期间产生的调试脚本（如 SMTP honeypot）用后记得停掉。
