---
type: entity
title: OpenObserve
created: 2026-09-07
updated: 2026-09-07
tags: [OpenObserve, Rust, 可观测性, 日志, 指标, 链路追踪, SQL, PromQL]
related: [可观测性三支柱统一平台, 基于列存与对象存储的日志降本, clickhouse, elasticsearch, grafana-loki]
sources: ["_posts/后端开发/全栈+运维-技术架构成熟解决方案.md"]
---
# OpenObserve

OpenObserve 是基于 Rust 的开源统一可观测性平台，来源将其定位为同时覆盖日志、指标、链路追踪、仪表板和告警的方案。

## 来源中的能力

- 可兼容 S3、GCS、MinIO 和 Azure Blob 等对象存储；
- 使用 SQL 查询日志和链路追踪，使用 PromQL 查询指标；
- 支持摄取或查询阶段的数据解析、敏感信息删除和字段裁剪；
- 提供告警、团队协作和基于角色的访问控制；
- 来源称免费计划每月提供 200GB 摄取量和 15 天保留期；
- 来源称其存储成本比 Elasticsearch 低 140 倍。

“低 140 倍”没有公开实验条件，属于未验证的来源或厂商式宣称。来源同时指出其日志和链路追踪支持比指标更成熟，因此不应仅凭统一定位断言其已经等价替代 Prometheus、Elasticsearch、Jaeger 和 Grafana。