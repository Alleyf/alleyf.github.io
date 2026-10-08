---
type: query
title: Highlight.io 后端存储是 Elasticsearch 还是 ClickHouse
created: 2026-09-07
updated: 2026-09-07
tags: [Highlight.io, Elasticsearch, ClickHouse, 后端存储, 待核实]
related: [highlight-io, elasticsearch, clickhouse, 日志管理方案对比]
sources: ["_posts/后端开发/全栈+运维-技术架构成熟解决方案.md"]
---
# Highlight.io 后端存储是 Elasticsearch 还是 ClickHouse

来源在 Highlight.io 章节中给出了互相冲突的两种后端存储描述：

1. 使用 Elasticsearch 作为后端存储；
2. 利用 ClickHouse 进行数据存储和检索。

现有来源没有提供版本、部署形态、架构图或官方文档，无法判断这是产品演进、不同组件、不同部署模式，还是原文整理错误。

## 核实方向

应按文章发布时间和当前版本分别查阅 Highlight.io 的官方架构文档、部署配置、存储适配器和源代码，确认日志、会话重放及错误监控是否使用不同后端。核实完成前，[[highlight-io]] 页面不应把 Elasticsearch 或 ClickHouse 任一方记录为确定的唯一后端。