---
type: concept
title: Redis 主从复制与哨兵
created: 2026-09-07
updated: 2026-09-07
tags: [Redis, 主从复制, Sentinel, 哨兵, 高可用]
related: [redis, redis主从与哨兵, redis脑裂数据丢失怎么完全避免, 主从复制与读写分离]
sources: ["_posts/后端开发/缓存场景.md"]
---
# Redis 主从复制与哨兵

Redis 主从复制通过读写分离提高并发读取能力；Sentinel 则在主从集群之上提供监控、自动故障恢复和客户端通知。

## 主从复制

主从同步使用两个核心状态：

- `ReplicationId`（`replid`）：数据集标识。master 拥有唯一标识，slave 继承 master 的标识。
- `offset`：复制进度。slave 的 offset 小于 master 时，说明 slave 数据落后。

来源区分全量同步和增量同步：slave 初次同步或无法利用已有复制进度时进行全量同步；slave 重启或主节点后续发生数据变化时，在条件允许的情况下进行增量同步。

这与已有的 [[主从复制与读写分离]] 页面都涉及读写分离，但本文讨论的是 Redis 的复制标识和复制偏移量，不应与 MySQL 主从复制机制直接等同。

## Sentinel

Sentinel 的职责包括：

- 监控 master 和 slave。
- master 故障时执行故障转移并提升 slave。
- 向客户端通知新的实例信息。

Sentinel 每隔约 1 秒发送 ping。单个 Sentinel 认定实例故障称为主观下线；达到 `quorum` 数量的 Sentinel 都认定故障时称为客观下线。来源建议 `quorum` 超过 Sentinel 实例数的一半。

选主顺序为：从节点与主节点的断开时间、`slave-priority`（越小越优先）、复制 `offset`（越大越优先）、运行 id（越小越优先）。