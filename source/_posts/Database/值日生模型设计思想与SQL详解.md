---
title: 值日生模型：设计思想与 SQL 详解
date: 2026-11-24
updated: 2026-11-25
tags:
  - PostgreSQL
  - SQL
  - 窗口函数
  - 系统设计
categories:
  - 数据库
keywords: 派生状态, 事实状态, Gaps and Islands, LAG, DISTINCT ON, ON CONFLICT, FILTER, PostgreSQL
description: 以值日生排班为例讲两个可复用的设计思想——派生状态现算不存、自动化出默认值人工随时覆盖；并逐段详解涉及的 SQL 进阶语法（LAG、FILTER 累计计数、DISTINCT ON、多键 ORDER BY、ON CONFLICT），每段附运行结果。
top_img:
comments: true
cover: https://picsum.photos/id/350/800/450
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

本文分两部分：**设计思想**（可复用的通用思路）与 **SQL 进阶语法**（默认读者已会基础 CRUD，只讲非常用关键字；每段附运行结果表格）。

## 1. 设计思想

### 1.1 派生状态 vs 事实状态

把系统中的信息分成两类：

| 类型 | 定义 | 例子 | 处理方式 |
| --- | --- | --- | --- |
| **事实状态** | 用户/系统直接产生的事件，无法从别的数据推出来 | 谁预约了、谁哪周值了日 | **必须存** |
| **派生状态** | 可以由事实状态 + 规则计算出来的结论 | 谁在名单里、谁等得最久、下周该谁 | **不要存，每次现算** |

判断标准：**「如果把这个数据删了，还能从别的数据恢复出来吗？」** 能 → 派生；不能 → 事实。

派生状态一旦存下来就变成缓存，缓存的三大难题（何时失效、如何保证一致、出错以谁为准）会全部压过来。现算则没有这些问题：**数据变了结果自动跟着变，规则变了改一处查询全局生效。**

**「30 天自动移除」为什么不需要删除操作：**

```
名单 = 最近 30 天内预约过的人
```

「移除」不是一次 DELETE，而是**筛选条件随时间自然失效**：窗口滑动，不满足条件的人自然不在查询结果里。定时任务、清理脚本、过期字段全都不需要。

同类场景：

| 场景 | 事实（存） | 派生（算） |
| --- | --- | --- |
| 在线状态 | 最近一次心跳时间 | 「是否在线」（心跳在 5 分钟内） |
| 会员等级 | 消费记录 | 当前等级（按总额查表） |
| 未读消息 | 消息 + 已读记录 | 未读数（COUNT） |
| 排行榜 | 分数流水 | 排名（ORDER BY） |

### 1.2 自动化做默认值，人工随时覆盖

```
┌─────────────────────────────────────┐
│  duty_log（事实层，唯一落库）          │ ← 人工可随时写入/修改
│  「某仪器、某周、由谁值日」            │
└─────────────────────────────────────┘
              ↑ 查不到时才触发
┌─────────────────────────────────────┐
│  推导层（自动化，不写库）              │
│  从预约记录算出「默认值」              │
└─────────────────────────────────────┘
```

懒写入流程：请求本周值日生 → 先查 `duty_log` → 有记录直接用（无论是自动写的还是人工写的）→ 没有才跑推导并写入。

两个关键性质：

- **人工干预 = 抢先定案**。管理员提前写好某周的行（改人、或写 NULL 表示该周不值日），推导自动让位。例外情况（请假、放假）完全不需要编码进推导逻辑；
- **幂等防并发**。`UNIQUE(instrument_id, week_start)` + `INSERT ... ON CONFLICT DO NOTHING`，并发写入自然去重，不用加锁。

共同模式：**机器产出草稿，落库成为定案，人改定案而不是改机器的逻辑。** 例外永远层出不穷，每个例外都写成规则会让逻辑膨胀到无法维护；留一个人工覆盖的口子，系统反而更简单。

同类场景：审批流（规则自动通过，人工拦截）、推荐系统（算法默认排序，运营置顶）、自动排班（机器出底稿，人工拖拽）。

### 1.3 用「时间锚点」换取稳定性

所有时间计算锚定**本周一**而非「现在」：

- 周内任何时刻查询，窗口都是 `[本周一-30天, 本周一)`，结果不变（幂等）；
- 本周新预约落在窗口外，自然归入下周名单——「预约了下周生效」免费得到；
- 「下周预览」= 锚点换成「下周一」重跑同一查询，只算不写。

原则：**让计算在给定时间段内结果不变，最好的办法是让它的所有输入在该时间段内不变。**

### 1.4 小结

**先分清什么是事实，事实最小化存储；其余全部推导；推导给默认值，人改定案。**

## 2. SQL 进阶语法

完整查询由 4 个 CTE + 主查询组成。示例数据与参数全程一致：

**示例数据**（booking 表，`instrument_id = 'CellRoom'`）：

| user_id | booking_date |
| --- | --- |
| 张三(1) | 2026-08-03 |
| 张三(1) | 2026-08-07 |
| 张三(1) | 2026-11-02 |
| 李四(2) | 2026-10-20 |
| 李四(2) | 2026-11-09 |

**参数**（按 `%s` 出现顺序）：`'CellRoom'`、`30`、锚点周一 `'2026-11-16'`（两次）、`'CellRoom'`。

duty_log 中假设李四曾于 2026-11-09 那周值日，张三从未值日。

### 2.1 LAG 窗口函数：给每行附上「上一行」的值

```sql
WITH b AS (
  SELECT user_id, booking_date,
         LAG(booking_date) OVER (PARTITION BY user_id ORDER BY booking_date) AS prev_date
  FROM booking
  WHERE instrument_id = %s
)
```

- `LAG(col)`：取**同一分区内、按指定顺序的上一行**的 col；第一行得 NULL。配套有 `LEAD()`（下一行）；
- `PARTITION BY` 像 GROUP BY 一样分组，但**不压行**——每行保留，计算结果贴回该行。这是窗口函数与聚合的本质区别。

**本段结果**：

| user_id | booking_date | prev_date |
| --- | --- | --- |
| 1 | 2026-08-03 | NULL |
| 1 | 2026-08-07 | 2026-08-03 |
| 1 | 2026-11-02 | 2026-08-07 |
| 2 | 2026-10-20 | NULL |
| 2 | 2026-11-09 | 2026-10-20 |

### 2.2 累计条件计数（Gaps and Islands 分段）

```sql
s AS (
  SELECT user_id, booking_date,
         COUNT(*) FILTER (WHERE prev_date IS NULL
                           OR booking_date - prev_date > %s)   -- 参数：30
           OVER (PARTITION BY user_id ORDER BY booking_date) AS streak
  FROM b
)
```

三个语法点叠加：

- `FILTER (WHERE ...)`：聚合函数修饰语，只计入满足条件的行；
- 聚合 + `OVER (ORDER BY ...)`：从窗口开头**累计到当前行**，逐行递增；
- 计数条件设为「断档」（首条，或距上一条 > 30 天）→ 累计值每遇断档 +1，**天然成为段编号**。

这是 SQL 处理「连续区间分组」的标准套路（Gaps and Islands）：**打段编号 → 按 (分组键, 段编号) 聚合**。「连续签到天数」「在线时段合并」类需求都用它。

**本段结果**：

| user_id | booking_date | 距上一条 | streak |
| --- | --- | --- | --- |
| 1 | 2026-08-03 | 首条 → 断档 | 1 |
| 1 | 2026-08-07 | 4 天 | 1 |
| 1 | 2026-11-02 | 87 天 → 断档 | **2** |
| 2 | 2026-10-20 | 首条 → 断档 | 1 |
| 2 | 2026-11-09 | 20 天 | 1 |

顺带：两个 `DATE` 直接相减得天数（整数），如 `booking_date - prev_date > 30`。

### 2.3 段内聚合（普通 GROUP BY）

```sql
streaks AS (
  SELECT user_id, streak,
         MIN(booking_date) AS join_date,      -- 段首约 = 本次加入时间
         MAX(booking_date) AS last_booking    -- 段末约 = 最近活跃时间
  FROM s
  GROUP BY user_id, streak
)
```

**本段结果**：

| user_id | streak | join_date | last_booking |
| --- | --- | --- | --- |
| 1 | 1 | 2026-08-03 | 2026-08-07 |
| 1 | 2 | 2026-11-02 | 2026-11-02 |
| 2 | 1 | 2026-10-20 | 2026-11-09 |

价值：中途断档退出、又重新预约的人会产生新段（张三的 streak=2），`join_date` 自动以**新段首约**为准——「重新加入的时间」无需任何额外记录。

### 2.4 DISTINCT ON：每组取一行（PostgreSQL 特有）

```sql
pool AS (
  SELECT DISTINCT ON (user_id) user_id, join_date
  FROM streaks
  WHERE last_booking >= %s - INTERVAL '30 days'   -- 参数：2026-11-16
    AND last_booking <  %s
  ORDER BY user_id, streak DESC
)
```

- `DISTINCT ON (user_id)`：按 user_id 分组每组留一行，**留哪行由 ORDER BY 第一键决定**（`streak DESC` → 最新段）。MySQL 无此语法，等价写法是 `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY streak DESC)` 再过滤 `= 1`；
- 窗口为 `[2026-10-17, 2026-11-16)`。`last_booking >= 锚点-30天` 就是「30 天移除」的落地：不满足的行不进结果，没有 DELETE；`last_booking < 锚点` 使本周新预约下周才生效。

筛选过程：张三 streak=1 的段 `last_booking=08-07` 早于 10-17，淘汰；其余两段保留。DISTINCT ON 再为张三只留 streak=2 的段。

**本段结果**（当前值日生名单）：

| user_id | join_date |
| --- | --- |
| 1 | 2026-11-02 |
| 2 | 2026-10-20 |

### 2.5 标量子查询取「上次值日」

```sql
SELECT p.user_id, u.user_name, u.color, p.join_date,
       (SELECT MAX(week_start) FROM duty_log dl
         WHERE dl.user_id = p.user_id AND dl.instrument_id = %s) AS last_served
FROM pool p JOIN user_table u ON u.id = p.user_id
```

`last_served` 为 NULL = 从未值日 = 新人——**新老身份判别完全由这一个 NULL 承担**。

### 2.6 多键 ORDER BY + CASE 制造「分组打平」

```sql
ORDER BY (last_served IS NULL) DESC,                          -- 键1：新人(TRUE)在前
         CASE WHEN last_served IS NULL THEN join_date END,    -- 键2：新人间按加入先后
         last_served;                                         -- 键3：老人间按等待最久
```

- 多键是**字典序**：前键打平才看后键；`DESC` 只修饰左边一个表达式，不传染；
- 布尔可排序：`FALSE < TRUE`，故 `(x IS NULL) DESC` 把 NULL 行压到最前；
- 核心是键 2 的 CASE：让老人组该键恒为 NULL。ORDER BY 中 `NULL vs NULL` 视为打平（与 WHERE 中 `NULL = NULL` 不成立是两套规则），老人间的比较必然**穿透到键 3**。两个键各管一组、互不干扰；
- 若键 2 直接写 `join_date` 不加 CASE，老人会先按加入时间排，键 3 永远不生效。

**最终结果**：

| 名次 | user_name | join_date | last_served | 说明 |
| --- | --- | --- | --- | --- |
| 1 | 张三 | 2026-11-02 | NULL | 新人 → **本周值日生** |
| 2 | 李四 | 2026-10-20 | 2026-11-09 | 老人，排后 |

### 2.7 ON CONFLICT：并发安全的懒写入

```sql
INSERT INTO duty_log (instrument_id, week_start, user_id)
VALUES (%s, %s, %s)
ON CONFLICT (instrument_id, week_start) DO NOTHING;
```

- 前提：表上有 `UNIQUE (instrument_id, week_start)`；
- 撞唯一约束不报错、跳过。两个请求同时触发定案，只有一个写入，另一个重新 SELECT 即可——免锁并发；
- 变体 `DO UPDATE SET ...` = upsert（有则改无则插）。
