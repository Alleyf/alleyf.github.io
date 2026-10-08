---
type: entity
title: Elasticsearch
created: 2026-09-07
updated: 2026-09-07
tags: [Elasticsearch, Apache Lucene, 搜索引擎, 日志分析, 分布式系统]
related: [elk日志管道, kibana, logstash, opensearch, 全文搜索引擎选型, 许可证驱动的开源分叉]
sources: ["_posts/后端开发/全栈+运维-技术架构成熟解决方案.md"]
---
# Elasticsearch

Elasticsearch 是基于 Apache Lucene 的分布式搜索与分析引擎，支持可扩展的数据分片、全文搜索、多语言搜索、RESTful API 和 JSON 文档。

## 来源中的定位

来源将 Elasticsearch 描述为近实时搜索平台，索引文档到文档可搜索的延迟通常约为 1 秒。它可用于全文搜索、日志处理、安全情报和业务分析，并与 [[kibana]] 紧密集成，构成 [[elk日志管道]] 的核心。

来源提到 GitHub、Gold Man Sachs 和 Netflix 采用 Elasticsearch，但没有提供具体版本、部署规模或验证材料。这一采用信息只能作为来源中的案例线索。

## 许可证事项

来源记录：2021 年 1 月 21 日，Elastic NV 宣布不再以 Apache License 2.0（ALv2）发布 Elasticsearch 和 Kibana 的新版本，转而使用 Elastic License 或 SSPL，并将 [[opensearch]] 描述为社区驱动的 ALv2 分支。该信息具有明确时间边界，当前许可状态见 [[elasticsearch许可证现状]]。