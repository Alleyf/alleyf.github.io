---
type: entity
title: ClickHouse
created: 2026-09-07
updated: 2026-09-07
tags: [ClickHouse, 列式数据库, 日志存储, 可观测性]
related: [signoz, highlight-io, 基于列存与对象存储的日志降本, seatunnel与clickhouse章节正文缺失]
sources: ["_posts/后端开发/全栈+运维-技术架构成熟解决方案.md"]
---
# ClickHouse

ClickHouse 在来源中作为日志和可观测性数据的列式存储后端出现。

## 来源中的关系

- [[signoz]] 将收集到的日志、指标和追踪数据存储在 ClickHouse；
- 来源随后称 [[highlight-io]] 使用 ClickHouse 进行数据存储和检索，但同一章节前文又称其后端为 Elasticsearch；
- 原文留下“Apache SeaTunne + ClickHouse”空标题，没有提供 [[Apache SeaTunnel]] 与 ClickHouse 的数据流或部署细节。

因此，现有来源只能确认 ClickHouse 被列为候选存储技术，不能据此补写具体表结构、性能或成本结论。