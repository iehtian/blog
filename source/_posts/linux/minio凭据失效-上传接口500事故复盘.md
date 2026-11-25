---
title: 事故复盘：门户上传接口 500（MinIO S3 凭据失效）
date: 2026-11-24
updated: 2026-11-25
tags:
  - MinIO
  - S3
  - Docker
  - 事故复盘
  - 排障
categories: linux
keywords: MinIO, S3, InvalidAccessKeyId, 配置漂移, docker inspect, 裸 catch, 事故复盘
description: MinIO root 凭据因配置漂移失效导致上传接口全部 500、且裸 catch 吞掉错误详情的事故复盘：含证据链与时间线、排查推理链与命令实录、修复决策与教训。
top_img:
comments: true
cover: https://picsum.photos/id/250/800/450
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

- **日期**：2026-11-16（故障实际始于 2026-11-13，11-16 暴露）
- **影响**：门户 `POST /api/portal/upload` 全部 500，无法上传图片/视频；部分已上传媒体的读取同样失败
- **状态**：已修复并验证

## 1. 现象

用户在门户上传文件时，`POST /api/portal/upload` 持续返回 500：

```json
{"level":"info","request_id":"b6930307-82c5-47d2-ad8f-d9abacb4d9e1","route":"POST /api/portal/upload","status":500,"duration_ms":86,"db_queries":5,"msg":"request completed"}
```

日志中**没有任何错误详情**，只有一条「request completed」。

初步排查磁盘、inode、挂载、写权限全部正常——均为无效方向（见第 4 节）。

## 2. 根因

背景机制（只列事故相关）：

- 应用**自身不存文件**：文件在内存中直接 `PutObject` 进 MinIO 数据卷（本部署用社区维护分支 Silo，官方已停止发布镜像），不落本地磁盘——磁盘/挂载/权限类排查因此全无意义（见第 4 节）。
- **root 账号不存数据库，由容器创建时的环境变量 `MINIO_ROOT_USER/PASSWORD` 现场决定**——换环境变量重建容器 = 换管理员账号，旧账号立即失效。这是本次事故的关键机制。

**MinIO（Silo）里 `quackback` 这个 access key 已不存在，所有 S3 读写被 `InvalidAccessKeyId` 拒绝；上传路由的裸 `catch {}` 把异常吞成了无详情的 500。**

### 2.1 代码路径

`apps/web/src/routes/api/portal/upload.ts:36` → `uploadMediaFromFormData()`（`apps/web/src/lib/server/storage/s3.ts:1333`）：

- 所有「可预期」的失败（未登录 401、无权限 403、限流 429、S3 未配置 503、文件类型/大小/内容嗅探不符 400）都有明确状态码；
- 唯独 try 块内抛出异常时走到裸 catch（`s3.ts:1377-1379`）：

```ts
} catch {
  return Response.json({ error: 'Upload failed' }, { status: 500 })
}
```

`catch` 没有捕获参数，**原始异常被完全吞掉**，这就是日志里看不到任何错误原因的原因。

### 2.2 证据链

1. **未被吞掉的同款错误**：一条 `GET /api/storage/...` 的 500 日志带了完整异常——MinIO 返回
   `InvalidAccessKeyId: The Access Key Id you provided does not exist in our records`。
   （存储读取路径有日志，上传路径没有，所以只有这一条幸存。）

2. **容器内复现**：在 app 容器内用其自身 `S3_*` 环境变量直接向 MinIO 写入（`Bun.S3Client`）→
   同样报 `InvalidAccessKeyId`；改用 MinIO root 用户（`minioadmin`）→ 写入成功。
   网络、DNS、bucket、MinIO 服务本身全部健康，唯一坏的是 `quackback` 这个 access key。

3. **MinIO 持久化 IAM 为空**：数据卷 `.minio.sys/config/iam/` 下没有任何用户记录；运行中容器的
   root 用户是 `minioadmin`，从来不是 `quackback`。

4. **配置漂移**：`docker-compose.prod.yml` 的设计是把 app 的 `S3_ACCESS_KEY_ID/S3_SECRET_ACCESS_KEY`
   映射自 `.env` 的 `MINIO_ROOT_USER/MINIO_ROOT_PASSWORD`。但：
   - 运行中的 MinIO 容器：`MINIO_ROOT_USER=minioadmin`（+ 某密码 X）
   - `.env` 里：`MINIO_ROOT_USER=quackback`（+ 与 X 不同的密码 Y）
   - 运行中的 app 容器：`S3_ACCESS_KEY_ID=quackback`

   即 `.env` 与 MinIO 容器在 11 月 11–13 日间被不同步地修改过，app 拿到的凭据在 MinIO 里查无此用户。

### 2.3 时间线

| 时间 | 事件 |
| --- | --- |
| 11-08 | MinIO 数据卷初始化（`format.json` 时间戳） |
| 11-11 ~ 11-12 | 上传正常（日志中多次 200；22 次存储读取全 200） |
| 11-13 02:25 | MinIO 容器被重建（`Created: 2026-11-13T02:25:45`），此后凭据失效 |
| 11-13 ~ 11-16 上午 | 无人上传，故障潜伏 |
| 11-16 16:52 起 | 上传全部 500（至 19:09 共 30+ 次），重启容器无效 |
| 11-16 19:4x | 定位并修复（见第 3 节） |

## 3. 修复过程

采用方案 A：**对齐 compose 官方设计，让 app 直接使用 MinIO root 凭据**（替代方案 B 是在 MinIO 中重建 `quackback` IAM 用户，但它已莫名消失过一次，持久性存疑，未采用）。

执行：备份 `.env` 后，从运行中的 MinIO 容器读取真实 root 凭据写回 `.env` 的 `MINIO_ROOT_USER/MINIO_ROOT_PASSWORD`（全程不打印明文，哈希比对确认一致），再 `docker compose -f docker-compose.prod.yml up -d app` 重建 app 服务；MinIO 配置已与 `.env` 一致，未被重建，无数据风险。命令实录见 5.8。

验证：

- 容器内 `S3_ACCESS_KEY_ID=minioadmin`，用容器自身环境变量实测 S3 写入/删除 → 成功；
- 健康检查 `healthy`，迁移正常，启动日志无报错；
- 端口与反代配置未变（仍走 `docker-compose.prod.yml` 默认值）。

## 4. 排查中的无效方向（避免重蹈）

- ❌ 磁盘空间 / inode（`df -h` / `df -i`）：上传不落本地盘。
- ❌ 容器挂载缺失（`Mounts: []`）：S3 模式不需要卷。
- ❌ `/app/uploads` 写权限：该目录不在此请求路径上。
- ❌ `docker logs` 里的 `Stopping server gracefully` 与 500 同行：只是终端输出无换行恰好被 grep 一起匹配，无因果关系。

**有效信号**：`status:500` + `db_queries:4-5`（说明过了鉴权和 DB 查询）+ 短耗时（~86ms，典型的 S3 秒拒）→ 直接指向 S3 调用本身。

## 5. 排查方法论：六步推理链与命令实录

命令的顺序本身就是思路：每一步用最小的操作把故障域缩小一半。

### 5.1 错误码反推代码路径：先读代码，再看日志

**思路**：每个状态码都是代码里显式写出来的。不从日志瞎猜，先列出「哪一行能产生这个状态码」。

```bash
grep -rn "portal/upload" apps/web/src --include='*.ts' -l
```

读 `upload.ts` + `s3.ts` 得到状态码映射表（401/403/429/503/400 各有专属返回点），**500 的唯一来源是 `uploadMediaFromFormData` 的裸 catch**——故障域瞬间压缩到 try 块内的两件事：读文件进内存、S3 `PutObject`。日志旁证 `duration_ms:86`（秒级失败，排除超时类问题）进一步指向后者。

### 5.2 被吞的错误，找它的「传声筒」

**思路**：`catch {}` 吞掉的是这条路径的日志，不是错误本身。同一个 S3 调用栈还有别的调用方（`GET /api/storage` 读路径），它可能有自己的错误日志。带着**预先想好的 S3 错误签名清单**去 grep，而不是盲目翻日志：

```bash
docker logs quackback-app 2>&1 | grep -iE '"level":"(error|fatal|warn)"|ECONNREFUSED|SignatureDoesNotMatch|NoSuchBucket|AccessDenied|InvalidAccessKeyId'
```

命中一条存储读取错误，带完整 MinIO 错误体 `InvalidAccessKeyId`。

### 5.3 服务端错误码按字面采信

**思路**：MinIO 把三种认证失败分成不同错误码，语义精确，是对手方系统的权威陈述：

| 错误码 | 含义 |
| --- | --- |
| `InvalidAccessKeyId` | **access key 不存在**（密码根本没被检查） |
| `SignatureDoesNotMatch` | key 存在，密码错 |
| `AccessDenied` | 认证通过，权限不够 |

按字面采信，直接排除「密码错」「权限不足」「网络不通」三个方向。

### 5.4 控制变量实验：在容器内，每次只换一个变量

**思路**：推理至此仍是推理，用实验确证。两个前置原则：① **在 app 容器内做**——宿主机能通不代表容器能通；② 密钥全程不打印（`sed` 遮蔽或只比哈希）。

```bash
# 容器视角的凭据（遮蔽显示）
docker exec quackback-app env | grep -iE '^S3_' | sed -E 's/(KEY|SECRET)=.+/\1=***set***/'

# 变量一：网络/DNS —— 排除
docker exec quackback-app sh -c 'getent hosts minio && wget -q -O- --timeout=5 http://minio:9000/minio/health/live && echo HEALTH_OK'

# 变量二：用 app 自己的凭据写入 —— 复现故障
docker exec quackback-app bun -e '
const s3 = new Bun.S3Client({ endpoint: process.env.S3_ENDPOINT, bucket: process.env.S3_BUCKET,
  region: process.env.S3_REGION, accessKeyId: process.env.S3_ACCESS_KEY_ID,
  secretAccessKey: process.env.S3_SECRET_ACCESS_KEY })
try { await s3.file("diag/probe.txt").write("probe"); console.log("WRITE_OK"); await s3.file("diag/probe.txt").delete() }
catch (e) { console.log("WRITE_FAIL:", e.name, "-", e.message) }'
# → WRITE_FAIL: S3Error - The Access Key Id you provided does not exist in our records.

# 变量三：只把凭据换成 root，其余不动 —— 成功（root 密码从 minio 容器 env 经 shell 变量透传，不回显）
ROOT_PW=$(docker inspect quackback-minio --format '{{range .Config.Env}}{{println .}}{{end}}' | sed -n 's/^MINIO_ROOT_PASSWORD=//p')
docker exec -e ROOT_PW="$ROOT_PW" quackback-app bun -e '…同上，accessKeyId 用 "minioadmin"，secretAccessKey 用 process.env.ROOT_PW…'
# → ROOT_WRITE_OK
```

结论：故障域 = 「这一对凭据」，MinIO 服务本身无辜。

### 5.5 声明 vs 现实：配置漂移的标准诊断

**思路**：配置类故障的核心问题是「**系统实际在用什么**」与「**配置文件说应该用什么**」是否一致。容器环境变量在**创建时**烧录，重启不重读——所以要比的是各容器的创建时刻。

```bash
# 三个来源对比（声明 vs 两个现实）
docker inspect quackback-minio --format '{{range .Config.Env}}{{println .}}{{end}}' | grep '^MINIO_ROOT_USER='   # → minioadmin
docker inspect quackback-app   --format '{{range .Config.Env}}{{println .}}{{end}}' | grep '^S3_ACCESS_KEY_ID='   # → quackback
grep -nE '^MINIO_ROOT_' .env                                                                                       # → quackback（漂移点）

# 创建时间戳定先后：谁出生时读到了哪份 .env
docker inspect quackback-minio --format 'Created: {{.Created}}'   # 11-13（后出生，换了身份）
docker inspect quackback-app   --format 'Created: {{.Created}}'   # 11-11（早出生，持旧钥匙）

# 密码只比哈希，不打印
ENV_HASH=$(sed -n 's/^MINIO_ROOT_PASSWORD=//p' .env | sha256sum | cut -c1-12)
CTR_HASH=$(docker inspect quackback-minio --format '{{range .Config.Env}}{{println .}}{{end}}' | sed -n 's/^MINIO_ROOT_PASSWORD=//p' | sha256sum | cut -c1-12)
[ "$ENV_HASH" = "$CTR_HASH" ] && echo MATCH || echo DIFFER

# 反推 quackback 的身份：iam 目录为空 → 它从未是普通 IAM 用户，它就是当时的 root 账号
docker exec quackback-minio sh -c 'ls -la /data/.minio.sys/config/iam/'

# 定位部署来源（修复时要用哪个 compose 文件、哪个项目）
docker inspect quackback-app --format '{{index .Config.Labels "com.docker.compose.project.config_files"}}'
```

### 5.6 时间线闭环：找「最后一个正常」与「第一个异常」之间的变化

```bash
docker logs quackback-app 2>&1 | grep '"route":"POST /api/portal/upload"' \
  | sed -E 's/.*"time":([0-9]+).*"status":([0-9]+).*/\1 \2/' | sort -n \
  | while read ms st; do echo "$(date -d @$((ms/1000)) '+%F %T') status=$st"; done
```

输出显示 11-12 16:04 最后一次 200，11-16 16:52 起全部 500；之间的系统状态变化只有一件：minio 容器 11-13 02:25 被重建。所有证据自洽，推理闭环。

### 5.7 旁证技法：把 db_queries 计数器变成位置信息

**思路**：`db_queries:5` 本身只是数字。变成证据靠三步——**代码审计**（列出 handler 每一行各产生几次查询、失败时在哪个状态码提前返回）→ **算术对账**（500 路径期望 session 1~2 + principal 1 + 限流 upsert 1 = 3~5 次，实测吻合）→ **差分对照**（同一日志里 `status:401, db_queries:1` 的请求是天然对照组：差出来的 ~4 次查询恰好是限流检查之后的部分，证明请求走到了 S3 调用前夜）。

这个计数器为何不受 handler 的裸 catch 影响：它由全局中间件在请求外层开启（`middleware/request-context.ts:84` 的 `openRequestMetrics`），由 Drizzle ORM 的 logger 钩子对每条 SQL +1（`request-metrics.ts:55` 的 `countingQueryLogger`，在 `db.ts:119` 注册），通过 AsyncLocalStorage 归属到具体请求。**观测面在设计时就独立于业务代码**——handler 吞得掉错误详情，吞不掉它脚下的计数。

```bash
grep -rn "db_queries" apps/web/src --include='*.ts' | grep -v test
```

### 5.8 修复执行与验证

```bash
cp .env .env.bak-20261116 && chmod 600 .env.bak-20261116        # 先备份
# 从运行中的 minio 读取真实 root 凭据写入 .env（不回显）
RUN_USER=$(docker inspect quackback-minio --format '{{range .Config.Env}}{{println .}}{{end}}' | sed -n 's/^MINIO_ROOT_USER=//p')
RUN_PW=$(docker inspect quackback-minio --format '{{range .Config.Env}}{{println .}}{{end}}' | sed -n 's/^MINIO_ROOT_PASSWORD=//p')
sed -i "s|^MINIO_ROOT_USER=.*|MINIO_ROOT_USER=${RUN_USER}|; s|^MINIO_ROOT_PASSWORD=.*|MINIO_ROOT_PASSWORD=${RUN_PW}|" .env
# 哈希比对确认 .env 与运行实例一致后，重建 app（minio 配置已与 .env 一致，不会被重建）
docker compose -f docker-compose.prod.yml up -d app
# 验证：重跑 5.4 的写探针 → WRITE_OK；docker inspect 健康状态；tail 启动日志
```

**排查用的实验同时就是修复后的验收测试**——同一支探针，修前 `WRITE_FAIL`、修后 `WRITE_OK`，构成完整证据闭环。

## 6. 教训与后续行动

### 6.1 流程教训

- **单一事实源被破坏**：compose 把凭据接线委托给 `.env`，意味着手改容器/手改 `.env` 都会造成漂移。今后修改 `MINIO_ROOT_*` 必须通过 `.env` + `docker compose up -d` 重建，而不是 `docker run`/手动重建容器。
- **潜伏故障**：13 日失效、16 日才暴露，因为中间无人上传。对象存储这类依赖宜加定期探活（例如健康检查里做一次 bucket `HeadObject`/写入探针）。

### 6.2 代码改进（建议，未实施）

- `s3.ts:1377` 的 `catch {` 改为 `catch (err)` 并记录 error 级日志（如 `msg: "media upload failed"` + `err`）。本次故障若上传路径有这条日志，几分钟即可定位，而不是靠一条碰巧未被吞的存储读取日志。
- 同理检查 `uploadImageFromFormData`（`s3.ts:1327`）的裸 catch。

### 6.3 遗留事项

- `.env.bak-20261116` 保留了旧凭据备查，确认无其他系统使用旧值后可删除。
- MinIO 启动日志有 `WARN: Detected default credentials 'minioadmin:minioadmin'`——运行实例使用的是**默认 root 密码**，建议尽快修改 `.env` 中 `MINIO_ROOT_PASSWORD` 为强密码并 `docker compose up -d` 重建（app 会随 `.env` 自动拿到新值，这正是本次修复验证过的接线方式）。
- 旧 `.env` 里的那个密码已确认对不上任何运行实例：若它来自密码管理器且被认为是「正确的」，说明 root 密码曾被改过，值得确认变更来源。
