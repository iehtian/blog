---
title: Fider 头像改造：容器内域名伪装反代
date: 2026-11-24
updated: 2026-11-25
tags:
  - Docker
  - nginx
  - TLS
  - 反向代理
  - Fider
  - Gravatar
categories: linux
keywords: Docker, extra_hosts, 域名劫持, 自签 CA, TLS 终结, nginx 反向代理, Gravatar, Fider
description: 不改 Fider 一行代码，在容器网络层用 extra_hosts 劫持写死的 gravatar.com 到本地 nginx，本地 CA 终结 TLS 后转发到国内可达的 weavatar.com，解决头像加载超时与中文豆腐块问题。含 NSS 解析机制、信任库注入与权限边界、nginx/Caddy 选型对比。
top_img:
comments: true
cover: https://picsum.photos/id/145/800/450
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

背景：Fider 把 `www.gravatar.com` 写死在二进制里，服务端代理拉取头像；国内网络不通导致每个头像请求挂 30 秒后返回空 200。方案：不改 Fider 一行代码，在容器网络层把 `www.gravatar.com` 偷梁换柱成一个本地 nginx，转发到国内可达、中文友好的 weavatar.com。

## 1. 最终架构

```
浏览器 → GET fider.example.com/static/avatars/gravatar/<id>/<name>
            │
            ▼  (Fider 服务端发起)
         GET https://www.gravatar.com/avatar/<md5(email)>?s=50&d=404
            │
            ▼  extra_hosts 劫持：www.gravatar.com → 172.21.0.10
         avatar-proxy (nginx:alpine)
            · 本地 CA 签的证书终结 TLS（fider 容器信任该 CA）
            · d=404 改写为 d=retro
            ▼
         weavatar.com（国内可达，QQ 邮箱自动匹配 QQ 头像）
```

效果：QQ 邮箱（`数字@qq.com`）用户 → 真实 QQ 头像；其余邮箱 → 几何图案（无字母、无中文豆腐块），除非用户去 weavatar.com 注册绑定；全链路 <300ms。

## 2. Fider 的头像机制（排障起点）

- `users.avatar_type`：1=letter（服务端 letteravatar 本地生成字母 PNG）、2=gravatar（**注册默认值**）、3=custom（用户上传，存 blobs 表）
- gravatar 类型是**服务端代理**：Fider 自己去拉 `https://www.gravatar.com/avatar/<md5>?s=<size>&d=404`，404 时回落字母头像，不是浏览器直连
- letteravatar 内嵌字体无 CJK 字形 → 中文名渲染为「方框带 ×」
- 排查命令：`docker logs fider-fider-1` 看请求耗时；二进制里可 `grep -a` 出 URL 模板和路由确认行为

## 3. Go 程序的两个「后门」

不写死可配置项的 Go 程序，仍有两个标准机制可利用：

1. **信任库目录**：Linux 上 Go `crypto/x509` 默认读 `/etc/ssl/certs/` 整个目录。把自签 CA 的 PEM 挂进去（compose 里一行 volume），程序就信任你签的任何证书——这是 TLS 伪装能成立的关键。
2. **代理环境变量**：`net/http.ProxyFromEnvironment` 认 `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`（本方案未使用，因为还要解决中文兜底问题）。

判断一个 Go 二进制是否支持：`grep -a` 二进制找 `httpproxy`、`/etc/ssl/certs` 字符串。

## 4. 域名劫持：compose 的 extra_hosts

### 4.1 为什么能生效：容器内的域名解析顺序

容器里一次 `getaddrinfo("www.gravatar.com")` 的实际路径（glibc NSS，配置在 `/etc/nsswitch.conf`，默认 `hosts: files dns`）：

```
1. 查 /etc/hosts（files）── 命中即返回，流程终止
2. 未命中才查 DNS ── 容器内是 docker 内嵌 DNS 127.0.0.11
   （它负责解析容器名/服务名，外部域名再转发给宿主机 DNS）
```

`extra_hosts` 就是往 `/etc/hosts` 里写一行。它在**第 1 步**就拦截了，程序全程无感知——对它来说这就是一次再正常不过的域名解析。**这是「劫持」的关键：不改代码、不改程序配置，只在解析层偷换答案。**

### 4.2 由此推出的三个约束

1. **只能填 IP，不能填容器名。** `/etc/hosts` 是「名字 → IP」的静态映射，没有间接层；所以反代容器必须固定 IP，而固定 IP 的前提是 compose 显式声明网段（否则 docker 动态分配）：

```yaml
extra_hosts:
  - "www.gravatar.com:172.21.0.10"
networks:
  default:
    ipam:
      config:
        - subnet: 172.21.0.0/16
# avatar-proxy 服务侧：
    networks:
      default:
        ipv4_address: 172.21.0.10
```

2. **劫持的影响范围：仅限 fider 一个容器。** 每个容器有独立的 mount namespace，`/etc/hosts` 是容器私有文件——宿主机、其他容器各有自己的 hosts，不受影响（实测宿主机上直连 gravatar 依然超时）；浏览器也无感知，它解析的只有站点域名，头像本就是同站路径，被劫持的请求发生在 fider 服务端内部。**例外**：绕过系统解析、直接发原始 DNS 报文的程序（`dig`、自定义 DNS 客户端）不受 hosts 影响；Go 无此问题，cgo 与内置 resolver 都先查 `/etc/hosts`。

   这既是安全性（爆炸半径最小化）也是局限（想让全网生效得改用 DNS 层方案，如在路由器/内网 DNS 上配重写）。

3. **改 extra_hosts 要重建容器**（`/etc/hosts` 是创建时写入的），不是 restart。

注意：给已存在的 compose 项目加 IPAM 声明会触发网络重建；原地 `up -d` 可能让容器进 crash 循环（`lookup db on 127.0.0.11:53: server misbehaving`——旧容器挂在新旧网络的登记状态不一致）。`docker compose down && up -d` 整体重建即可恢复。

## 5. TLS 终结：为什么「假证书」能被真程序接受

### 5.1 本地 CA 为什么可行

TLS 客户端验证三件事：①域名在证书 SAN 列表里（现代 TLS 栈已忽略 CN，只看 SAN）；②证书链能回溯到信任库里的某个锚；③未过期、密钥用法合规。没有「IP 配不配得上域名」这一条——**TLS 的安全锚点是信任库，不是网络拓扑**。

关键在②：验证只问「这条链的顶端在不在我的信任库里」，**不问「这个 CA 是不是知名权威机构」**——Let's Encrypt 的根和自己刚生成的根，在库里地位完全平等。信任是配置出来的。所以「成为受信 CA」的操作定义就是：把自己 CA 的公钥放进对方的信任库；我们控制 fider 容器的文件系统（volume 挂载），我们就是这个容器世界里的权威 CA。（这同时解释了 TLS 为什么能防伪站——攻击者碰不到你的信任库；我们能做，是因为我们是这台机器的管理员。）

于是两块拼图分工明确：hosts 劫持（第 4 节）负责「流量到我这里」，本地 CA 负责「程序相信我就是 gravatar.com」，缺一不可、互不替代。

### 5.2 把 CA 放进目标程序的信任库

fider 是 Go 程序且未自定义 TLS 配置（二进制里可 `grep -a` 到 `/etc/ssl/certs/ca-certificates.crt` 佐证走默认路径），`RootCAs` 为 nil 时 `crypto/x509` 自动读 `SSL_CERT_FILE`/`SSL_CERT_DIR`，默认即 `/etc/ssl/certs/` 全目录——把 CA 公钥挂进去，零代码零配置生效：

```yaml
volumes:
  - ./avatar-proxy/ca.crt:/etc/ssl/certs/avatar-proxy-local-ca.crt:ro
```

- 目标路径必须绝对，放 `/etc/ssl/certs/` 下**新文件名**（不要覆盖已有文件）；`ro` 防止容器写入污染宿主机的原始证书；
- 挂载在容器创建时建立，改 volumes 后须 `up -d` 重建，`restart` 无效。

换目标程序时先确认它的 TLS 栈读哪份信任库（同 §3 的 grep 检测），注入方式因栈而异：

| 运行时 | 默认读 `/etc/ssl/certs`？ | 注入方式 |
| --- | --- | --- |
| Go | ✅ | 本方案的情形，挂文件即可 |
| C/OpenSSL 系（curl 等） | ✅ | 同上，挂文件即可 |
| Python requests | ❌ 用自带的 certifi 证书包 | 设 `REQUESTS_CA_BUNDLE` 环境变量指向 CA 文件 |
| Node.js | ❌ 根证书编译进了二进制 | 设 `NODE_EXTRA_CA_CERTS` 环境变量 |
| Java | ❌ 用自己的 keystore | `keytool -import` 导入 |

### 5.3 为什么要 CA + 叶子两张证书，而不是一张自签证书

部分 TLS 栈要求信任锚必须具备 CA 资格（`basicConstraints CA:TRUE`），裸自签叶子（CA:FALSE）放进信任库可能被拒绝。标准做法：

```bash
# 1. 本地 CA（basicConstraints CA:TRUE 必须加）
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
  -subj "/CN=Fider Avatar Local CA" \
  -addext "basicConstraints=critical,CA:TRUE" -keyout ca.key -out ca.crt

# 2. 用 CA 签伪装域名的叶子证书（SAN 必须含目标域名，CN 已不够）
openssl req -newkey rsa:2048 -nodes -subj "/CN=www.gravatar.com" \
  -addext "subjectAltName=DNS:www.gravatar.com" -keyout gravatar.key -out gravatar.csr
openssl x509 -req -in gravatar.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 3650 -extfile <(printf 'subjectAltName=DNS:www.gravatar.com\nbasicConstraints=critical,CA:FALSE\n') \
  -out gravatar.crt
```

### 5.4 权限边界（这条最重要）

- fider 容器只挂 `ca.crt`（公钥，仅用于验证）；反代容器挂 `gravatar.crt` + `gravatar.key`（只能证明「我是 gravatar.com」）；
- **`ca.key` 只留在宿主机**——持有它就能签出任何域名的证书，且会被 fider 容器无条件接受，即对该容器**所有**出站 TLS 流量的中间人能力。它是本方案里唯一真正的敏感资产。

## 6. nginx 反代的三个坑

1. **`proxy_pass` 含变量时必须显式声明 `resolver`。** 静态 `proxy_pass https://upstream/;` 走启动时解析；一旦 URL 里有 `$arg_xxx` 等变量，改为运行时解析，没有 resolver 就直接 502：`no resolver defined to resolve ...`。容器内固定用 docker 内嵌 DNS：`resolver 127.0.0.11 valid=30s;`。
2. **重写查询参数用 `map`，不要碰 `rewrite`。** `rewrite` 处理的是路径不是 args；改单个参数的正解是 `map $arg_d $avatar_d {...}`，然后在 proxy_pass 里拼 `$uri?s=$arg_s&d=$avatar_d`。注意 proxy_pass 带变量后不会自动附加原始 query string，要手工拼全。
3. **转发到真实 HTTPS 上游时补 SNI 和 Host：**

```nginx
proxy_set_header Host weavatar.com;
proxy_ssl_server_name on;   # 没有它上游 CDN 拿不到正确证书
proxy_ssl_name weavatar.com;
```

## 7. 换成 Caddy 行不行？——可行

**结论：完全可行。** 因为这套方案的「伪装契约」只有三条——①占用固定 IP:443；②出示本地 CA 签的 www.gravatar.com 证书；③转发时改写 d 参数。nginx 只是满足契约的一种实现，换成 Caddy 时**宿主机证书、fider 容器配置、extra_hosts、网络定义一概不动**，只换反代容器本身。compose 改动只需替换 avatar-proxy 服务：

```yaml
  avatar-proxy:
    image: caddy:2-alpine
    restart: unless-stopped
    volumes:
      - ./avatar-proxy/Caddyfile:/etc/caddy/Caddyfile:ro
      - ./avatar-proxy/gravatar.crt:/etc/caddy/certs/gravatar.crt:ro
      - ./avatar-proxy/gravatar.key:/etc/caddy/certs/gravatar.key:ro
    networks:
      default:
        ipv4_address: 172.21.0.10
```

切换：`docker compose up -d`（compose 会自动替换容器），回滚改回 nginx:alpine 即可。

### 7.1 两个实现的关键差异（也是选型依据）

| 点 | nginx | Caddy |
| --- | --- | --- |
| **上游 DNS 解析时机** | 静态 proxy_pass 启动时解析；含变量时必须手写 `resolver 127.0.0.11` | 天然运行时解析，**无此坑** |
| **上游 HTTPS 的 SNI** | 需显式 `proxy_ssl_server_name on` | 自动取 upstream 域名 |
| **Host 头** | 默认透传客户端 Host，需显式改 | 同样默认透传，需 `header_up Host weavatar.com`（两者一样） |
| **查询参数改写** | `map` 指令，声明式，适合这类场景 | 用匹配器 + `rewrite` 拼查询串，稍啰嗦；CEL 表达式里不能用 `{...}` 占位符语法，参数匹配用 `query d=404` 即可 |
| **自动 HTTPS** | 无此概念 | 默认想走 ACME；**显式 `tls <crt> <key>` 即关闭**，不会去申请证书 |

一句话：小规模伪装场景两者等价，Caddy 在上游解析和 SNI 上更省心，nginx 在参数改写（map）上更顺手；两者工作量相当，选熟悉的即可。

## 8. 头像服务选型与 d 参数语义

- Gravatar 兼容 API：`/avatar/<md5(email)>?s=尺寸&d=缺省策略`。`d=404` 表示「没注册就返回 404」（调用方借此判断回落）；`d=retro/identicon/monsterid/robohash` 表示按邮箱 hash 生成几何图案。
- 国内候选实测：weavatar.com（兼容 ✅）、cravatar.cn（返回 301 跳转，直接 pass）。
- **weavatar 的「QQ 头像」实现机制**（已实证，非推测）：仅对 `数字@qq.com` 这类邮箱生效——QQ 号就是邮箱前缀，weavatar 提取号码后代理腾讯公开接口 `https://q1.qlogo.cn/g?b=qq&nk=<QQ号>&s=<尺寸>` 取图（同一邮箱的 weavatar 结果与该接口返回逐像素一致，仅做了压缩/缩放）。它不需要任何注册，本质是把「QQ 号 ↔ 邮箱前缀」的巧合变成了数据源。
- **其他邮箱（163、Gmail、企业邮等）不享受这个待遇**：weavatar 对它们就是标准 Gravatar 模式——用户必须到 weavatar.com 注册并绑定该邮箱才有真实头像，否则返回 404 → 经改写得到几何图案。例如 163 邮箱没有可推导的公开头像源，没有任何服务能「自动」拿到用户的 163 头像。
- 推论：这套方案的真实覆盖率 = QQ 邮箱占比 + 愿意注册 weavatar 的用户占比；其余人都是几何图案。
- **把 `d=404` 改写成 `d=retro` 是本次中文友好的核心**：已注册用户照常返回真头像（d 只在缺失时生效），未注册用户得几何图案，彻底绕开字母渲染的 CJK 问题。

## 9. 故障兜底设计

- nginx 侧 `proxy_connect_timeout 5s; proxy_read_timeout 10s;` → weavatar 挂了最多拖 10s，随后 502；
- Fider 收到非 200 → 走自身 letter 回落（几十毫秒）；
- 整条链路的退化路径是「快失败 + 本地兜底」，而不是原来的「30s 挂起 + 空响应」。**给不可控的上游加超时，同时保证下游有本地兜底**，是这类伪装方案的必备设计。

## 10. 运维手册

| 操作 | 命令 |
| --- | --- |
| 看反代请求/报错 | `docker logs fider-avatar-proxy-1` |
| 看 fider 头像请求耗时 | `docker logs fider-fider-1 \| grep avatars` |
| 换默认头像风格 | 改 nginx.conf 里 `retro` → `identicon`/`monsterid` 等，`docker compose restart avatar-proxy` |
| 验证反代是否生效 | `curl -sv --resolve www.gravatar.com:443:172.21.0.10 https://www.gravatar.com/avatar/000?s=50`（CA 未装会报证书错，属预期，看是否连到 nginx） |
| 证书续期 | 重跑 5.3 的命令（10 年有效期，2036 年前不用管），然后 `docker compose up -d` |

## 11. 这套手法的复用边界

适用于：目标域名写死、走 HTTPS、且你能控制调用方容器的**信任库和 hosts** 的场景。三个条件缺一不可——能挂 CA 才能过 TLS 校验，能写 hosts 才能改路由，HTTP/明文协议则更简单（连证书都省了）。典型案例：替换被墙的字体/统计/头像等第三方服务、给写死域名的闭源程序做流量镜像。
