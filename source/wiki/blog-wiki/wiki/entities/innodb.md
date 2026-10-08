---
type: entity
title: InnoDB
created: 2026-09-07
updated: 2026-09-07
tags: [mysql, 存储引擎, 事务, 日志]
related: [mysql, mvcc, redo-log, undo-log, 缓冲池与数据页, binlog]
sources: ["_posts/后端开发/事务.md"]
---

# InnoDB

## 概述

InnoDB 是 MySQL 中负责事务型能力实现的存储引擎，也是文中 redo log、undo log、MVCC、缓冲池与数据页这些机制的实现主体。源文档语境下所有关于 ACID、隔离级别、版本链和锁的结论均以 InnoDB 为讨论对象。

## 各机制的实施角色

- **redo log**：记录数据页的物理变化，用于崩溃恢复与持久性保证（见 [[redo-log]]）。
- **undo log**：逻辑日志，提供回滚并承载 MVCC 版本链（见 [[undo-log]]）。
- **缓冲池与数据页**：buffer pool 缓存磁盘数据减少 IO；数据页是磁盘管理最小单元，默认 16KB（见 [[缓冲池与数据页]]）。
- **MVCC**：通过隐藏字段（`trx_id`、`roll_pointer`）、undo log 版本链与 ReadView 实现快照读（见 [[mvcc]]）。

## 与 MySQL 实体的关系

MySQL 实体页记录了 InnoDB 相关的默认配置，例如默认隔离级别 Repeatable Read、数据页 16KB 等（见 [[mysql]]）。redo log 位于 InnoDB 层，与 Server 层的 binlog 同属 MySQL 日志体系（见 [[binlog]]）。

## 备注

源文档中 "lnnoDB" 字样为 "InnoDB" 的笔误，本页按规范拼写处理。