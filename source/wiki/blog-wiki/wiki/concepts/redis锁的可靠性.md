---
type: concept
title: Redis 锁的可靠性
created: 2026-09-07
updated: 2026-09-07
tags: [Redis, 分布式锁, Redisson, RedLock, Lua]
related: [redis, redisson, 分布式锁, cap定理, base理论]
sources: ["_posts/后端开发/缓存场景.md"]
---
# Redis 锁的可靠性

Redis 分布式锁需要同时考虑互斥性、过期时间、释放原子性、持锁业务执行时间以及 Redis 实例故障。

## 基础锁

来源给出的基础命令为：

```bash
获取锁：
#添加锁，NX是互斥，EX是设置超时时间，一条命令保证原子性
SET lock value NX EX 10
释放锁：
#释放锁，删除即可
DEL key
```

`NX` 保证 key 不存在时才写入，`EX` 设置自动过期时间。来源将定时任务、抢券和幂等列为典型场景。实际释放锁时还需要确认锁的所有者，不能无条件删除其他线程持有的锁。

## Redisson

[[redisson]] 通过看门狗按锁过期时间的三分之一周期续期，并让未持锁线程等待重试。获取、设置过期时间和释放过程使用 Lua 脚本保证原子性；基于线程 id 标识支持可重入。

## RedLock

RedLock 尝试在多个独立 Redis 实例中获取锁，并以 `n / 2 + 1` 个实例成功作为多数派条件。来源指出该方案实际使用较少，并将其与 ZooKeeper 的强一致性取向对照。

Redis 与 ZooKeeper 的 CAP/一致性比较不能替代针对具体故障模型的安全性分析。RedLock 是否满足某一业务的锁安全要求，应结合时钟、网络分区、故障恢复、租约和客户端行为单独评估。