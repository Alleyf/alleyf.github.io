---
type: entity
title: Grafana Loki
created: 2026-09-07
updated: 2026-09-07
tags: [Grafana Loki, Loki, Promtail, LogQL, 日志管理, AGPLv3]
related: [仅索引标签的日志存储, elk日志管道, 可观测性三支柱统一平台]
sources: ["_posts/后端开发/全栈+运维-技术架构成熟解决方案.md"]
---
# Grafana Loki

Grafana Loki 是 Grafana 团队制作的日志管理系统，来源称其以 AGPLv3 许可证发布。

## 索引策略

Loki 只对日志流的标签和元数据建立索引，而不索引日志正文。这样可以减少存储空间和处理成本，但会使正文搜索不如传统全文索引系统直接，形成 [[仅索引标签的日志存储]] 的典型取舍。

Loki 使用 Promtail 通过 HTTP API 采集日志，使用 LogQL 查询，并与 Grafana 仪表板集成。告警规则可以发送给 Prometheus Alertmanager，再由 Alertmanager 路由到相应通知渠道。

## 部署方式

来源保留三种部署方式：

- 单机模式：适合小型部署和开发环境；
- 微服务模式：适合大型部署和生产环境；
- Grafana Cloud：由 Grafana 团队托管的 SaaS 方案。