---
type: entity
title: Syslog-ng
created: 2026-09-07
updated: 2026-09-07
tags: [Syslog-ng, Syslog, 日志采集, 日志传输, Kafka, Elasticsearch]
related: [消息队列, kafka, elasticsearch, graylog, 日志传输协议与格式]
sources: ["_posts/后端开发/全栈+运维-技术架构成熟解决方案.md"]
---
# Syslog-ng

Syslog-ng 是用于收集、处理和传输日志的开源解决方案。它可以从系统、网络设备和第三方应用收集日志，再进行解析、分类、重写和关联。

## 来源中的能力

- 可将日志传输至 [[kafka]]、[[elasticsearch]]、Redis 和 MongoDB；
- 支持 RFC3164、RFC5424、JSON 和 Journald 格式；
- 支持 UDP、TCP、TLS 和 RELP 传输协议；
- 支持用 C、Python、Java、Lua 和 Perl 编写插件；
- 可运行于 Linux、Solaris 和 BSD。

来源称其多线程处理结构在配置依赖条件下每秒可处理超过 500k 条日志消息。该数字没有配套基准环境，不能视为无条件吞吐量保证。其主要缺点是配置语法需要学习成本。