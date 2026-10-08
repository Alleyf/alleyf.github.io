---
type: entity
title: Redisson
created: 2026-09-07
updated: 2026-09-07
tags: [Redisson, Redis, Java, 分布式锁, 布隆过滤器]
related: [redis, 分布式锁, 缓存双写一致性, 布隆过滤器, redis锁的可靠性]
sources: ["_posts/后端开发/缓存场景.md"]
---
# Redisson

Redisson 是 Redis 生态中的 Java 客户端库。来源将其作为布隆过滤器、分布式锁和读写锁的实现载体。

## 来源中的能力

- 使用 Redisson 或 Guava 实现布隆过滤器。
- 使用 Redisson 分布式锁解决定时任务、抢券、幂等和其他共享数据并发操作。
- 使用 `RReadWriteLock` 提供共享读和独占写。
- 通过看门狗周期性续期，降低业务执行时间超过锁 TTL 后锁提前失效的风险。
- 通过 Lua 脚本将锁的获取、过期时间设置和释放组合为原子操作。
- 基于线程 id 标识实现可重入锁。

来源只提供面试向机制概述，没有给出 Redisson 版本、配置示例或完整 API 用法。RedLock 的可靠性和适用边界应单独结合官方文档与分布式系统理论核查。