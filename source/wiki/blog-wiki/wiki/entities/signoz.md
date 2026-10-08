---
type: entity
title: SigNoz
created: 2026-09-07
updated: 2026-09-07
tags: [SigNoz, OpenTelemetry, ClickHouse, 可观测性, 日志, 指标, 链路追踪]
related: [可观测性三支柱统一平台, clickhouse, kubernetes, 基于列存与对象存储的日志降本]
sources: ["_posts/后端开发/全栈+运维-技术架构成熟解决方案.md"]
---
# SigNoz

SigNoz 是日志、指标、追踪和异常的收集分析工具。来源强调其原生支持 OpenTelemetry，并将数据存储在 [[clickhouse]] 中，以减少供应商锁定并统一展示。

## 来源中的能力

- 支持查询生成器、PromQL 和 ClickHouse 查询；
- 可设置动态告警阈值；
- 通过 Slack、PagerDuty 等渠道发送通知；
- 可安装在 [[kubernetes]] 集群中；
- 自动计算错误率和 P99；
- 支持自定义保留期和采样率；
- 采用模块化架构以适应扩展需求。

来源列出的局限包括文档不够清晰、升级可能出现问题、统一仪表板当时不可用以及定制性有限。