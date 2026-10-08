---
type: comparison
title: RDB 与 AOF 对比
created: 2026-09-07
updated: 2026-09-07
tags: [Redis, RDB, AOF, 持久化]
related: [redis, rdb持久化, aof持久化]
sources: ["_posts/后端开发/缓存场景.md"]
---
# RDB 与 AOF 对比

| 维度 | RDB | AOF |
|---|---|---|
| 保存内容 | 内存数据快照 | Redis 写命令日志 |
| 典型触发 | `save`、`bgsave`、定时配置 | `appendfsync` 刷盘策略 |
| 文件大小 | 通常较小 | 通常较大 |
| 恢复特点 | 直接恢复快照状态 | 重放写命令恢复状态 |
| 额外能力 | `bgsave` 使用 fork 和 copy-on-write | `bgrewriteaof` 或自动重写 |
| 主要权衡 | 快照之间可能存在数据丢失窗口 | 文件大、写入和重写开销更高 |

如果数据安全性要求较高，来源建议结合使用 RDB 与 AOF。具体恢复点目标、恢复时间目标和磁盘成本需要结合业务验证。