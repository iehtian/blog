---
title: 分页查询 SQL 详解：窗口函数 COUNT(*) OVER () 取总数
date: 2026-11-24
updated: 2026-11-25
tags:
  - SQL
  - 窗口函数
  - 分页
  - MySQL
categories:
  - 数据库
keywords: 分页查询, 窗口函数, COUNT(*) OVER(), LIMIT OFFSET, LEFT JOIN, SQL 逻辑执行顺序
description: 用窗口函数 COUNT(*) OVER () 在分页查询中一次拿到当前页明细和全部记录总数：GROUP BY 与窗口函数的语义对比、执行顺序与 total 翻页不变的原理、LEFT JOIN 与 id 二级排序两个关键细节，及与查两次方案的取舍。
top_img:
comments: true
cover: https://picsum.photos/id/175/800/450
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

涉及表：`reagent_usage`（使用记录）、`users`（用户）。

## 1. 总览：这条 SQL 实现什么功能

**功能**：分页查询某个试剂的使用记录，**一次查询同时拿到「当前页明细」和「全部记录总数」**（total 给前端分页器算总页数）。

```sql
SELECT r.id,
       u.user_name,
       r.event_type,
       r.amount,
       r.remaining_after,
       r.usage_time,
       COUNT(*) OVER () AS total   -- 窗口函数：每行明细上附带总数
FROM reagent_usage r
LEFT JOIN users u ON u.id = r.user_id
WHERE r.reagent_id = %s
ORDER BY r.usage_time DESC, r.id DESC   -- id 二级排序，防止同一秒的记录顺序不稳定
LIMIT %s OFFSET %s
```

以 `reagent_id=1, page=2, page_size=2` 为例，返回前端：

```json
{
  "total": 5,
  "records": [
    {"id": 3, "user_name": "李四", "event_type": "use", "amount": 20, "remaining_after": 70, "usage_time": "2026-11-02 09:00:00"},
    {"id": 2, "user_name": "张三", "event_type": "use", "amount": 10, "remaining_after": 90, "usage_time": "2026-11-02 09:00:00"}
  ]
}
```

## 2. 窗口函数 vs GROUP BY：明细不折叠

| | `GROUP BY` + `COUNT(*)` | `COUNT(*) OVER ()` |
| --- | --- | --- |
| 输入 | 分组后的「组」 | 每行各自的「窗口」 |
| 输出行数 | = 组数（明细折叠） | = 明细行数（不折叠） |
| 求值时机 | GROUP BY 阶段 | 窗口阶段（LIMIT 之前） |
| 典型用途 | 报表汇总 | 在明细上附带统计量（总数、占比、排名、累计） |

`COUNT(*) OVER ()` 是「聚合函数 + `OVER` 子句」：`OVER` 为**每一行**定义一个「窗口」（行的集合），聚合在这个窗口上求值，结果**作为该行的一个附加列**返回——行数不变，一行不丢。三个成分全省略时的默认语义：

| 语法成分 | 省略时的默认语义 |
| --- | --- |
| `PARTITION BY` | 整个结果集 = 一个分区 |
| `ORDER BY` | 区内无序，帧默认覆盖整个分区 |
| frame | 默认 `RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`（全分区） |

若写 `COUNT(*) OVER (PARTITION BY r.event_type)`，每行带的是「同类型」的记录数——`PARTITION BY` 只决定窗口怎么切，**行不折叠**，这是它与 `GROUP BY` 的语义差异。

## 3. 执行顺序：total 为什么翻页不变

```
FROM → JOIN → WHERE → GROUP BY → HAVING → 窗口函数求值 → ORDER BY → LIMIT/OFFSET
```

窗口函数在 **LIMIT 之前**求值，却以「每行一列」的形式搭车穿过了 LIMIT——翻到哪一页 total 都是同一个值，这正是分页器需要的。明细和总数天然在同一个结果集里；`GROUP BY` 做不到（明细会被折叠），只能拆成两条 SQL，这是选窗口函数的原因。

## 4. 三个关键细节

### 4.1 为什么用 LEFT JOIN 而不是 INNER JOIN

user_id 可能为 NULL（旧数据或匿名操作），INNER JOIN 会丢掉这条使用记录，导致 total 也错；LEFT JOIN 保留记录，user_name 显示 NULL。统计型查询保明细的常见套路。

### 4.2 为什么必须加 id DESC 二级排序

同一秒的记录顺序不确定——示例中 id=2、3 同为 `2026-11-02 09:00:00`。没有二级排序，翻页时第 1 页末尾和第 2 页开头可能重复出现同一条记录（分页数据错乱的经典 bug）。按 `usage_time DESC, id DESC` 排序后（LIMIT 之前的全量序，total 已定型为 5）：

| r.id | u.user_name | r.usage_time | total |
| --- | --- | --- | --- |
| 6 | 张三 | 2026-11-04 14:00:00 | 5 |
| 5 | NULL | 2026-11-03 11:00:00 | 5 |
| **3** | 李四 | 2026-11-02 09:00:00 | 5 |
| **2** | 张三 | 2026-11-02 09:00:00 | 5 |
| 1 | 王五 | 2026-11-01 10:00:00 | 5 |

id=3 排在 id=2 前面即 `id DESC` 的效果；`LIMIT 2 OFFSET 2` 从这张表切出第 2 页（id=3、2），与开头 JSON 一致。

### 4.3 空结果与应用侧读取

结果集每一行都带同一个 total，取任意一行即可——注意它是**全部记录数**（本例 5），不是当前页行数（本例 2）。若该试剂无记录，结果集为空，窗口函数连求值的机会都没有——应用侧对空结果兜底返回 `total = 0`。前端拿 total 和 page_size 向上取整算总页数（5 / 2 → 3 页）。

## 5. 为什么这样写而不是查两次

传统套路是两条 SQL：

```sql
SELECT ... LIMIT %s OFFSET %s;   -- 查当前页明细
SELECT COUNT(*) ...;             -- 再单独查总数
```

窗口函数写法**一次查询**把明细和总数都带回来，少一次数据库往返；代价是每行多带一列冗余数据，分页场景完全可接受。
