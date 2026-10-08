---
type: entity
title: Logstash
created: 2026-09-07
updated: 2026-09-07
tags: [Logstash, ELK, 数据摄取, 日志处理, 插件架构]
related: [elk日志管道, elasticsearch, kafka, syslog-ng]
sources: ["_posts/后端开发/全栈+运维-技术架构成熟解决方案.md"]
---
# Logstash

Logstash 是开源的服务器端数据摄取与处理管道，可以从多种来源收集数据，进行动态转换，再发送到指定目标。

## 来源中的特性

- 支持系统日志、网站日志和应用服务器日志等来源；
- 提供预构建筛选器，用于常见数据类型转换；
- 支持 200 多个插件，并允许用户自行创建插件；
- 常被用作向 [[elasticsearch]] 加载和索引数据的管道。

在 [[elk日志管道]] 中，Logstash承担采集与转换职责，Elasticsearch负责存储和搜索，[[kibana]]负责可视化。