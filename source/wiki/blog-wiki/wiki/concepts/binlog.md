---
type: concept
title: Binlog
created: 2026-09-07
updated: 2026-09-07
tags: [MySQL, Binlog, 二进制日志, 主从复制, 日志]
related: [mysql, relay-log, 主从复制与读写分离, 分库分表]
sources: ["_posts/后端开发/集群.md"]
---
# Binlog

Binlog（二进制日志）是 MySQL 主从复制的核心数据基础，记录了主库的全部数据变更历史。

## 记录范围

> 二进制日志（BINLOG）记录了所有的 **DDL**（数据定义语言）语句和 **DML**（数据操纵语言）语句，但不包括数据查询（SELECT、SHOW）语句。

即：凡是对数据/表结构产生变更的操作都会落入 Binlog，而纯查询（SELECT、SHOW）不会被记录——这是主从复制"从库能重放主库全部变更"的前提。

## 在复制流程中的角色

1. **Master 主库**在事务提交时，把数据变更记录在二进制日志文件 Binlog 中；
2. 从库读取主库的 Binlog，写入到自己的中继日志 [[concepts/relay-log|Relay Log]]；
3. slave 重做中继日志中的事件，将改变反映到它自己的数据。

可见 Binlog 是主从复制三步流程的第 1 步产物、第 2 步的读取对象，详见 [[concepts/主从复制与读写分离|主从复制与读写分离]]。