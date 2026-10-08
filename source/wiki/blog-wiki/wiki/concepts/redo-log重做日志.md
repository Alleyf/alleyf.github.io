---
type: concept
title: Redo Log（重做日志）
created: 2026-09-07
updated: 2026-09-07
tags: [mysql, innodb, 日志, 事务, 持久性]
related: [innodb, mysql, undo-log, binlog, 缓冲池与数据页, 事务]
sources: ["_posts/后端开发/事务.md"]
---

# Redo Log（重做日志）

## 定义与作用

Redo Log（重做日志）记录的是事务提交时**数据页的物理修改**，是**物理日志**，用来实现事务的**持久性**：服务（宕机）后可用它来同步数据——在刷新脏页到磁盘的过程发生错误时，用于进行数据恢复。

> 注意：redolog 记录数据页的物理变化，与 undo log 记录的"逻辑日志"相对（见 [[undo-log]]）。

## 日志的组成

重做日志文件由两部分组成：

1. **重做日志缓冲（redo log buffer）**：在内存中。
2. **重做日志文件（redo log file）**：在磁盘中。

事务提交之后会把所有修改信息都写入该日志文件。源文档附有一张 redo log 结构图（外链 `img.fcs.cloudns.ch`，未本地化）。

## 与 binlog 的区分

redo log 是 InnoDB 存储引擎层的日志；binlog 是 MySQL Server 层的日志，二者与 undo log 共同构成 MySQL 日志体系（见 [[binlog]]）。主从复制依赖该日志体系（见 [[主从复制与读写分离]]）。