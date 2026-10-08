---
type: query
title: Using index condition 是否等同于回表
created: 2026-09-07
updated: 2026-09-07
tags: [MySQL, EXPLAIN, 存疑]
related: [explain执行计划, 覆盖索引, 聚簇索引与二级索引]
sources: ["_posts/后端开发/调优.md"]
---
# Using index condition 是否等同于回表

## 问题

来源笔记将 EXPLAIN 的 Extra 值 `Using index condition` 解释为"查找使用了索引，但是需要回表查询数据"。但该 Extra 值在 MySQL 官方语义中对应 Index Condition Pushdown（索引下推，ICP）：存储引擎先在索引层用 WHERE 条件过滤，减少回表次数。"需要回表"更像是该场景下的伴随现象，而非该标志的定义。

需一并核查的相邻问题：

1. `Using index condition` 与回表的准确关系；
2. `const` 与 `eq_ref` 的官方界限（原文将"主键/唯一索引查询"同时归入两者；官方语义中 const 是常量级单行命中，eq_ref 是 join 时对被驱动表主键/唯一索引的探测）；
3. `type=all` 的标准表述为"全表扫描"（原文误写"全盘扫描"）。

## 依据

- 来源：[[sources/5-posts--4-后端开发--2-调优--1kdgbjn|MySQL 调优学习笔记]]（EXPLAIN 字段释义、type 排序）
- 相关概念：[[concepts/explain执行计划|EXPLAIN 执行计划分析]]、[[concepts/覆盖索引|覆盖索引]]、[[concepts/聚簇索引与二级索引|聚簇索引与二级索引]]

## 当前结论

待核查。建页时保留了原文释义但标注存疑，未按原文直接下结论；确认后应回写 [[concepts/explain执行计划|EXPLAIN 执行计划分析]] 页。