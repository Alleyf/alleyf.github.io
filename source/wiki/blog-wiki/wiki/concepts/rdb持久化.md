---
type: concept
title: RDB 持久化
created: 2026-09-07
updated: 2026-09-07
tags: [RDB, Redis, 持久化, 快照]
related: [redis, aof持久化, rdb与aof对比]
sources: ["_posts/后端开发/缓存场景.md"]
---
# RDB 持久化

RDB（Redis Database Backup file）是 Redis 的数据快照机制，将内存中的数据记录到磁盘。Redis 实例故障重启后，可以从快照文件恢复数据。

## 触发方式

`save` 由 Redis 主进程执行，会阻塞其他命令；`bgsave` 创建子进程执行备份，以减少对主进程命令处理的影响。

```bash
[root@localhost ~]# redis-cli
127.0.0.1:6379> save #由Redis主进程来执行RDB，会阻塞所有命令
ok
127.0.0.1:6379> bgsave #开启子进程执行RDB，避免主进程受到影响
Background saving started
```

Redis 可以通过配置定时执行 `bgsave`：

```bash
#900秒内，如果至少有1个key被修改，则执行bgsave
save 900 1
save 300 10 
save 60 10000
```

## copy-on-write

`bgsave` 开始时通过 `fork` 创建子进程。子进程初始时与主进程共享内存；主进程执行读操作时继续访问共享内存，执行写操作时复制对应数据后再修改，这种机制称为 copy-on-write。