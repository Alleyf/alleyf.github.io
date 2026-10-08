---
type: source
title: Redis 缓存场景学习笔记
created: 2026-09-07
updated: 2026-09-07
tags: [Redis, 高速缓存, 分布式锁, 持久化, 集群, 面试]
related: [redis, 高速缓存, 缓存穿透, 缓存击穿, 缓存雪崩, 缓存双写一致性, rdb持久化, aof持久化, redis过期策略, redis淘汰策略, redisson, canal, io多路复用]
authors: []
year: 2026
url: ""
venue: ""
sources: ["_posts/后端开发/缓存场景.md"]
---
# Redis 缓存场景学习笔记

这是一篇面向 Redis 面试考点的整理型学习笔记，覆盖缓存失效问题、缓存与数据库一致性、持久化、过期与淘汰策略、分布式锁、集群方案以及 Redis 单线程网络模型。文章没有作者、发布日期、外部引用或实验数据，以下结论主要代表笔记作者对课程知识的转述，涉及版本行为和经验阈值的内容仍需结合 Redis 官方文档核查。

## 内容范围

- 缓存穿透、缓存击穿、缓存雪崩及其治理方式
- 缓存与数据库的双写一致性
- RDB 与 AOF 持久化
- 数据过期策略与内存淘汰策略
- `SET ... NX EX` 基础分布式锁与 Redisson
- 主从复制、Sentinel 哨兵和分片集群
- 网络分区导致的 Redis 脑裂
- I/O 多路复用与 Redis 单线程模型

## 三类缓存失效问题

缓存穿透发生在查询不存在的数据时。由于数据库返回空结果且不写入缓存，同一个请求会持续访问数据库。笔记给出的解决方式包括缓存空值和布隆过滤器。

缓存击穿发生在单个热点 key 过期的瞬间，大量并发请求同时访问数据库。互斥锁可以保证只有一个请求重建缓存；逻辑过期则允许请求先返回旧值，并异步刷新缓存。

缓存雪崩发生在大量 key 同时失效或 Redis 服务不可用时。笔记建议为 TTL 添加随机值、建设高可用 Redis 集群、增加降级限流策略，以及使用 Guava 或 Caffeine 构建多级缓存。降级限流被视为三类问题都适用的保底措施。

## 双写一致性

当数据库数据发生修改时，缓存也需要同步更新。笔记按照一致性要求列出三类方案：

1. 延迟双删：读请求在缓存未命中时查询数据库并写入带超时的缓存；写请求删除缓存、等待一段时间后再次删除缓存，以降低并发读写和主从同步造成脏数据的概率。
2. Redisson 读写锁：读锁允许多个读线程共享，写锁阻塞其他读写操作，强调强一致性，但会牺牲性能。
3. 消息队列或 Canal：数据库写入后通过异步通知更新 Redis，允许一定延迟并最终达到一致。

Canal 通过伪装成 MySQL 从节点监听 binlog，属于非侵入式异步通知方案。binlog 记录 DDL 和 DML 语句，但不记录 `SELECT`、`SHOW` 等查询语句。

## RDB 与 AOF

RDB 将内存中的数据保存为快照。`save` 由 Redis 主进程执行并阻塞其他命令，`bgsave` 则通过子进程执行备份。子进程创建时使用 `fork` 和 copy-on-write 技术共享内存，主进程发生写操作时再复制对应数据。

```bash
[root@localhost ~]# redis-cli
127.0.0.1:6379> save #由Redis主进程来执行RDB，会阻塞所有命令
ok
127.0.0.1:6379> bgsave #开启子进程执行RDB，避免主进程受到影响
Background saving started
```

```bash
#900秒内，如果至少有1个key被修改，则执行bgsave
save 900 1
save 300 10 
save 60 10000
```

AOF 记录每一条写命令，默认关闭。`appendfsync` 支持 `always`、`everysec` 和 `no` 三种刷盘策略，笔记将 `everysec` 作为常用默认方案。由于 AOF 记录命令，文件通常比 RDB 大，可使用 `bgrewriteaof` 或自动重写压缩命令历史。

```bash
#是否开启AOF功能，默认是no
appendonly yes
#AOF文件的名称
appendfilename "appendonly.aof"
```

```bash
#表示每执行一次写命令，立即记录到AOF文件
appendfsync always
#写命令执行完先放入AOF缓冲区，然后表示每隔1秒将缓冲区数据写到AOF文件，是默认方案
appendfsync everysec
#写命令执行完先放入AOF缓冲区，由操作系统决定何时将缓冲区内容写回磁盘
appendfsync no
```

```bash
#AOF文件比上次文件增长大小超过多少百分比则触发重写
auto-aof-rewrite-percentage 100
#AOF文件体积最小多大以上才触发重写
auto-aof-rewrite-min-size 64mb
```

笔记的总体建议是：数据安全要求较高时结合使用 RDB 与 AOF。

## 过期与淘汰

过期策略用于处理已经达到 TTL 的 key，笔记区分惰性删除和定期删除。惰性删除在访问 key 时检查并删除过期数据，CPU 开销较低但可能遗留未访问的过期 key。定期删除则周期性抽查随机 key，兼顾内存释放和 CPU 控制。Redis 实际采用惰性删除与定期删除配合的方式。

内存淘汰策略在 Redis 内存不足、需要写入新 key 时生效。笔记列出八种策略：

- `noeviction`
- `volatile-ttl`
- `allkeys-random`
- `volatile-random`
- `allkeys-lru`
- `volatile-lru`
- `allkeys-lfu`
- `volatile-lfu`

其中 `LRU` 按最近访问时间淘汰，`LFU` 按访问频率淘汰。

## 分布式锁

基础方案使用一条具有原子性的命令获取带过期时间的锁：

```bash
获取锁：
#添加锁，NX是互斥，EX是设置超时时间，一条命令保证原子性
SET lock value NX EX 10
释放锁：
#释放锁，删除即可
DEL key
```

笔记将其应用于定时任务、抢券和幂等控制。Redisson 在此基础上提供看门狗续期、线程等待重试、Lua 原子脚本和可重入能力。RedLock 通过在多个 Redis 实例上取得多数节点的锁来降低单实例故障影响，但笔记认为其实际使用较少，并将 Redis 的最终一致性取向与 ZooKeeper 的强一致性取向进行对照。

## 集群

Redis 集群方案分为主从复制、Sentinel 哨兵和分片集群。

主从复制通过读写分离提高并发能力。同步过程使用 `ReplicationId`（`replid`）标识数据集，使用 `offset` 表示复制进度，并区分全量同步与增量同步。

Sentinel 负责监控、自动故障恢复和通知。其通过心跳判断实例是否主观下线；当达到 `quorum` 数量的 Sentinel 都认定故障时，实例被判定为客观下线。选主时依次比较断开时间、`slave-priority`、复制偏移量和运行 id。

分片集群将数据分布到多个 master，使用 16384 个哈希槽。key 的有效部分经过 CRC16 计算后对 16384 取模，确定其所属槽位。key 包含大括号时，只有大括号内的内容参与计算。

脑裂发生在主节点、从节点和 Sentinel 被网络分区隔开时，可能暂时出现两个 master；网络恢复后旧主降为从节点并重新同步，旧主上的数据可能丢失。笔记给出以下用于减少数据丢失的配置：

```bash
min-replicas-to-write 1 表示最少的salve节点为1个
min-replicas-max-lag 5 表示数据复制和同步的延迟不能超过5秒
```

## Redis 单线程与 I/O 多路复用

笔记认为 Redis 快的原因包括纯内存操作、单线程避免上下文切换和竞态，以及使用非阻塞 I/O 多路复用。I/O 多路复用允许单个线程同时监听多个 Socket，并在 Socket 就绪时收到通知；Linux 环境下通常与 `epoll` 等机制结合。

Redis 网络模型可以概括为“ I/O 多路复用 + 事件派发”。Redis 6.0 之后，命令请求参数转换和命令回复处理可以使用多线程优化，但笔记强调命令执行本身仍为单线程。

## 证据边界与待核查事项

- “误判率一般控制在 5%”属于经验性表述，不能视为所有布隆过滤器配置的固定结论。
- Redis 6.0 后网络处理和命令执行的线程边界应按具体 Redis 版本和配置核查。
- RedLock 的安全性、活性和适用场景存在长期讨论，不能仅依据本文作出工程选型结论。
- `min-replicas-to-write` 和 `min-replicas-max-lag` 能减少脑裂造成的数据损失，但不能保证绝对不丢数据。
- 原文图片托管于 `img.fcs.cloudns.ch`，本页以文字整理为主，未将外链图片作为可靠证据。