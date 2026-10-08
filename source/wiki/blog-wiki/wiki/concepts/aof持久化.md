---
type: concept
title: AOF 持久化
created: 2026-09-07
updated: 2026-09-07
tags: [AOF, Redis, 持久化, 命令日志]
related: [redis, rdb持久化, rdb与aof对比]
sources: ["_posts/后端开发/缓存场景.md"]
---
# AOF 持久化

AOF（Append Only File）将 Redis 处理的写命令记录为追加日志。AOF 默认关闭，需要在配置文件中启用。

```bash
#是否开启AOF功能，默认是no
appendonly yes
#AOF文件的名称
appendfilename "appendonly.aof"
```

## 刷盘策略

```bash
#表示每执行一次写命令，立即记录到AOF文件
appendfsync always
#写命令执行完先放入AOF缓冲区，然后表示每隔1秒将缓冲区数据写到AOF文件，是默认方案
appendfsync everysec
#写命令执行完先放入AOF缓冲区，由操作系统决定何时将缓冲区内容写回磁盘
appendfsync no
```

`always` 的数据安全性更高但开销更大；`everysec` 在安全性与性能之间折中；`no` 将刷盘时机交给操作系统。

由于 AOF 记录命令，同一个 key 的多次写操作可能只有最后一次状态有意义，因此 AOF 文件通常比 RDB 大。可以使用 `bgrewriteaof` 以更少的命令重写出相同的数据状态，也可以配置自动重写：

```bash
#AOF文件比上次文件增长大小超过多少百分比则触发重写
auto-aof-rewrite-percentage 100
#AOF文件体积最小多大以上才触发重写
auto-aof-rewrite-min-size 64mb
```