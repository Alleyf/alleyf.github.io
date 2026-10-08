---
type: concept
title: Redis 哈希槽
created: 2026-09-07
updated: 2026-09-07
tags: [Redis, 分片集群, 哈希槽, CRC16]
related: [redis, redis主从与哨兵, 分布式锁]
sources: ["_posts/后端开发/缓存场景.md"]
---
# Redis 哈希槽

Redis 分片集群通过哈希槽将 key 分布到多个 master，解决单节点海量数据存储和高并发写入问题。

## 槽位计算

Redis 集群共有 **16384 个哈希槽**。每个 master 负责其中一部分槽位。客户端可以访问任意节点，节点再将请求转发到负责目标槽位的节点。

key 的有效部分遵循以下规则：

- key 不包含大括号时，整个 key 是有效部分。
- key 包含大括号时，大括号内的内容是有效部分。

有效部分经过 CRC16 校验后对 16384 取模，得到目标槽位。使用相同大括号内容的多个 key 可以被路由到同一槽位，从而支持相关 key 的集中访问。