---
type: entity
title: Redis Sentinel
created: 2026-09-07
updated: 2026-09-07
tags: [Redis, Sentinel, 哨兵, 高可用, 故障转移]
related: [redis, redis主从与哨兵, redis脑裂数据丢失怎么完全避免]
sources: ["_posts/后端开发/缓存场景.md"]
---
# Redis Sentinel

Redis Sentinel 是 Redis 主从集群的监控和自动故障恢复机制。本文中的 Sentinel 特指 Redis 哨兵，不是 Spring Cloud Alibaba 生态中的 Sentinel 限流与熔断组件。

## 来源中的职责

- **监控**：周期性检查 master 和 slave 是否正常工作。
- **自动故障恢复**：master 故障时将某个 slave 提升为新的 master。
- **通知**：向客户端提供故障转移后的最新实例信息。

Sentinel 使用心跳机制监控实例。单个 Sentinel 认为实例在规定时间内没有响应时，称为主观下线；达到 `quorum` 数量的 Sentinel 都认定故障时，称为客观下线。来源建议 `quorum` 最好超过 Sentinel 实例数量的一半。

选主时依次考虑从节点与主节点的断开时间、`slave-priority`、复制 `offset` 和运行 id。来源没有说明具体 Redis 版本及全部故障转移边界。