---
type: concept
title: Redis 淘汰策略
created: 2026-09-07
updated: 2026-09-07
tags: [Redis, 内存淘汰, LRU, LFU, TTL]
related: [redis, redis过期策略, 高速缓存, 缓存雪崩]
sources: ["_posts/后端开发/缓存场景.md"]
---
# Redis 淘汰策略

内存淘汰策略用于 Redis 内存不足、继续写入新 key 时决定删除哪些已有 key。它不同于处理 TTL 到期 key 的 [[redis过期策略]]。

## 八种策略

| 策略 | 行为 |
|---|---|
| `noeviction` | 不淘汰 key；内存满时禁止写入，默认策略 |
| `volatile-ttl` | 在设置了 TTL 的 key 中优先淘汰剩余 TTL 较小的 key |
| `allkeys-random` | 在全部 key 中随机淘汰 |
| `volatile-random` | 在设置了 TTL 的 key 中随机淘汰 |
| `allkeys-lru` | 在全部 key 中按 LRU 淘汰 |
| `volatile-lru` | 在设置了 TTL 的 key 中按 LRU 淘汰 |
| `allkeys-lfu` | 在全部 key 中按 LFU 淘汰 |
| `volatile-lfu` | 在设置了 TTL 的 key 中按 LFU 淘汰 |

## LRU 与 LFU

- **LRU（Least Recently Used）**：最近最少使用，最近一次访问距离当前时间越久，淘汰优先级越高。
- **LFU（Least Frequently Used）**：最少频率使用，累计访问频率越低，淘汰优先级越高。

## 来源中的选择建议

- 业务冷热数据明显时，使用 `allkeys-lru`。
- 数据访问频率差别不大时，使用 `allkeys-random`。
- 需要置顶数据时，可考虑 `volatile-lru`，并让置顶数据不设置过期时间。
- 短时间内高频访问的数据，可考虑 `allkeys-lfu` 或 `volatile-lfu`。

来源原文中的 `volatile-Iru`、`volatile-Ifu` 和 `allkeys-Iru` 为大小写或拼写错误，按 Redis 正式策略名修正为 `volatile-lru`、`volatile-lfu` 和 `allkeys-lru`。