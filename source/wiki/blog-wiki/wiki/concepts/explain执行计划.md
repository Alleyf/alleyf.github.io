---
type: concept
title: EXPLAIN 执行计划分析
created: 2026-09-07
updated: 2026-09-07
tags: [MySQL, 调优, EXPLAIN, 执行计划]
related: [mysql, 慢查询定位, 索引, 覆盖索引, 聚簇索引与二级索引, 索引失效场景, using-index-condition是否等同于回表]
sources: ["_posts/后端开发/调优.md"]
---
# EXPLAIN 执行计划分析

采用 EXPLAIN 或 DESC 命令获取 MySQL 如何执行 SELECT 语句的信息，是慢 SQL 分析的核心手段。前置步骤见 [[concepts/慢查询定位|慢查询定位]]。

## 关键字段

| 字段 | 含义 |
|---|---|
| possible_key | 当前 sql 可能会使用到的索引 |
| key | 当前 sql 实际命中的索引 |
| key_len | 索引占用的大小 |
| Extra | 额外的优化建议 |
| type | 这条 sql 的连接的类型 |

Extra 常见值：

- `Using where; Using index`：查找使用了索引，需要的数据都在索引列中能找到，不需要回表查询数据（即 [[concepts/覆盖索引|覆盖索引]] 的表现）。
- `Using index condition`：原文释义为"查找使用了索引，但是需要回表查询数据"。⚠ 存疑：该值在官方语义中对应 Index Condition Pushdown（索引下推），"需要回表"更像是伴随现象而非定义，见 [[queries/using-index-condition是否等同于回表|查询页]]。

## type 性能排序

性能由好到差：**NULL、system、const、eq_ref、ref、range、index、all**。

- system：查询系统中的表
- const：根据主键查询
- eq_ref：主键索引查询或唯一索引查询（原文"主键索引引查询"为笔误）
- ref：索引查询
- range：范围查询（经验规则：生产 SQL 最差不要低于该类型）
- index：索引树扫描
- all：全表扫描（原文两处误写为"全盘扫描"）

注意：原文将"主键/唯一索引查询"同时归入 const 与 eq_ref；官方语义中 const 指常量级单行命中，eq_ref 指 join 时对被驱动表主键/唯一索引的探测，界限待核对，见 [[queries/using-index-condition是否等同于回表|查询页]]。

## 三步判读法

1. 通过 key 和 key_len 检查是否命中了索引（索引本身存在、是否有失效的情况，失效场景见 [[concepts/索引失效场景|索引失效场景]]）；
2. 通过 type 字段查看 sql 是否有进一步的优化空间，是否存在全索引扫描或全表扫描；
3. 通过 extra 建议判断是否出现了回表的情况，如果出现了，可以尝试添加索引或修改返回字段来修复（回表机制见 [[concepts/聚簇索引与二级索引|聚簇索引与二级索引]]）。