---
type: entity
title: Highlight.io
created: 2026-09-07
updated: 2026-09-07
tags: [Highlight.io, 全栈监控, 日志, 会话重放, 错误监控]
related: [日志管理方案对比, clickhouse, elasticsearch, 可观测性三支柱统一平台]
sources: ["_posts/后端开发/全栈+运维-技术架构成熟解决方案.md"]
---
# Highlight.io

Highlight.io 是面向开发者和运维团队的开源全栈监控平台。来源描述其覆盖日志管理、会话重放和错误监控，并支持 Python、Golang、Node.js、React、Rails 等现代框架。

## 来源中的能力

- 收集、索引和分析日志；
- 搜索日志消息及属性；
- 设置按阈值触发的告警；
- 通过电子邮件、Slack、Discord 和 Webhook 通知；
- 提供免费计划、按量付费计划和自托管方式；
- 以较少代码即可接入应用。

## 存储后端疑点

来源同一章节先称 Highlight.io 使用 Elasticsearch 作为后端存储，后称其利用 ClickHouse 进行数据存储和检索。现有来源无法解决这一矛盾，不能将任一说法当作确定事实，详见 [[highlightio后端存储是elasticsearch还是clickhouse]]。