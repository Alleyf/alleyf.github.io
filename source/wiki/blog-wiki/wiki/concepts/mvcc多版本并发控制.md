---
type: concept
title: MVCC（多版本并发控制）
created: 2026-09-07
updated: 2026-09-07
tags: [mysql, innodb, 事务, 并发控制, 面试]
related: [innodb, mysql, 事务, 事务隔离级别, undo-log, redo-log, rr模式下当前读是否会刷新readview]
sources: ["_posts/后端开发/事务.md"]
---

# MVCC（多版本并发控制）

## 概述

MVCC 全称 Multi-Version Concurrency Control（多版本并发控制，源文档写作 "Multi-VersionConcurrencyControl" 缺空格，此处按规范补全）。指维护一个数据的多个版本，使得读写操作没有冲突。

它是 MySQL 事务隔离性的核心实现——需要说明的是，隔离性实际由「锁 + MVCC」共同保证，源文档只给出隔离性定义，未将这一环显式指派给任何机制。

## 三大实现要素

### 隐藏字段

- `trx_id`：事务 id，记录每一次操作记录的事务 id，是自增的。
- `roll_pointer`：回滚指针，指向上一个版本的事务版本记录地址。

### undo log 与版本链

undo log 存储老版本数据。不同事务或相同事务对同一条记录进行多次修改，会让该记录的 undo log 生成一条**记录版本链**：链表的头部是最新的记录，链表的尾部是最早的旧记录，各版本通过 `roll_pointer` 指针串成链表（详见 [[undo-log]]）。

### ReadView

ReadView（读视图）是快照读 SQL 执行时 MVCC 提取数据的依据，记录并维护系统当前活跃的事务（未提交）id。解决的问题是「一个事务查询时选择哪个版本的数据」，通过 ReadView 的匹配规则 + 当前的一些事务 id 判断该访问哪个版本。

## 不同隔离级别下的 ReadView 生成时机

- **RC（Read committed）**：每一次执行快照读时都生成一个新的 ReadView，因此同一事务内不同 select 可能看到不同版本。
- **RR（Repeatable Read）**：整个事务仅在第一次执行快照读时生成 ReadView，后续复用，从而保证同一事务内多次快照读结果一致（可重复读）。

这一差异是 RC 与 RR 在可重复读问题上行为不同的直接来源，与 [[事务隔离级别]] 矩阵中的 √/× 标记相互印证。

## 快照读与当前读

### 快照读

简单的 select（不加锁）就是快照读，读取的是记录数据的**可见版本**，有可能是历史数据；不加锁，是非阻塞读。

- Read Committed：每次 select 都生成一个快照读（新 ReadView）。
- Repeatable Read：开启事务后第一个 select 语句才是快照读的地方，之后复用首个 ReadView。

### 当前读

读取的是记录的**最新版本**，读取时还要保证其他并发事务不能修改当前记录，因此会对读取的记录进行加锁。日常操作中 `select ... lock in share mode`（共享锁）、`select ... for update`、update、insert、delete（排他锁）都属于当前读。

## 与锁的关系

- **排他锁**：一个事务获取了一个数据行的排他锁后，其他事务就不能再获取该行的其他锁。
- MVCC 负责无锁的快照读路径，锁负责当前读的互斥路径，两者协同实现隔离性。

## 进阶讨论

RR 隔离级别下「当前读是否会刷新 ReadView」存在被讨论的边界细节，见 [[rr模式下当前读是否会刷新readview]]。