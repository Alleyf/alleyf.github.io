---
type: concept
title: Undo Log（回滚日志）
created: 2026-09-07
updated: 2026-09-07
tags: [mysql, innodb, 日志, 事务, mvcc]
related: [innodb, mysql, redo-log, binlog, mvcc, 事务]
sources: ["_posts/后端开发/事务.md"]
---

# Undo Log（回滚日志）

## 定义与作用

Undo Log（回滚日志）用于记录数据被修改前的信息，作用包含两个：**提供回滚** 与 **MVCC**（多版本并发控制）。

与 redo log 记录物理日志不同，undo log 是**逻辑日志**。undo log 可以实现事务的**一致性和原子性**：当事务回滚时，通过标准的逆操作恢复原来的数据。

## 逆操作机制

- 当 delete 一条记录时，undo log 中会记录一条对应的 insert 记录，反之亦然。
- 当 update 一条记录时，它记录一条对应相反的 update 记录。
- 执行 rollback 时，从 undo log 中的逻辑记录读取相应内容进行回滚。

## 与 MVCC 的关系

undo log 是 MVCC 的三大要素之一：它存储老版本数据，不同事务对同一行记录的多次修改会通过 `roll_pointer` 指针形成一条**版本链**（链头为最新记录、链尾为最早旧记录），是快照读选取可见版本的数据基础（见 [[mvcc]]）。

## 与 redo log 的分工

| | redo log | undo log |
|---|---|---|
| 日志类型 | 物理日志（数据页物理变化） | 逻辑日志（逆操作） |
| 保证特性 | 持久性 | 原子性、一致性 |
| 服务场景 | 服务宕机后同步数据、崩溃恢复 | 事务回滚、MVCC 阅读版本链 |

同属 MySQL 日志体系，可对照 [[binlog]] 与 [[redo-log]]。