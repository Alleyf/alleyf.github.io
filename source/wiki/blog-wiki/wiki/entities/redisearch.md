---
type: entity
title: RediSearch
created: 2026-09-07
updated: 2026-09-07
tags: [RediSearch, Redis, 全文搜索, 内存数据库]
related: [redis, 全文搜索引擎选型, elasticsearch, meilisearch]
sources: ["_posts/后端开发/全栈+运维-技术架构成熟解决方案.md"]
---
# RediSearch

RediSearch 是构建在 [[redis]] 之上的全文搜索引擎。来源将其定位为利用 Redis 内存数据结构提供快速搜索的轻量方案。

## 来源中的特性

- 支持字符串、列表、集合、有序集合和哈希等 Redis 数据结构；
- 支持并集、交集和否定等复杂查询；
- 可以按字段定义自定义搜索索引；
- 来源声称文档添加或更新时可以即时更新索引；
- 可以与应用轻量集成。

与 [[elasticsearch]] 的近实时表述相比，来源对 RediSearch 使用了“即时更新索引”的说法，但没有给出版本、延迟指标或测试条件。两种实时性描述不宜直接进行定量比较，统一选型见 [[搜索引擎三方案对比]]。