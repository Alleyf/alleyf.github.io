---
type: concept
title: Relay Log
created: 2026-09-07
updated: 2026-09-07
tags: [MySQL, Relay Log, 中继日志, 主从复制, 日志]
related: [mysql, binlog, 主从复制与读写分离]
sources: ["_posts/后端开发/集群.md"]
---
# Relay Log

Relay Log（中继日志）是 MySQL 从库（slave）上的中转日志，用于暂存从主库拉取到的复制事件。

## 在复制流程中的角色

主从复制三步流程中，Relay Log 位于第 2 步的产物、第 3 步的输入：

1. **Master 主库**在事务提交时，把数据变更记录在二进制日志文件 [[concepts/binlog|Binlog]] 中；
2. 从库读取主库的 Binlog，写入到从库的中继日志 Relay Log；
3. slave 重做中继日志中的事件，将改变反映到它自己的数据。

## 核心意义

从库不直接应用主库的 Binlog，而是先落地为 Relay Log 再重放，由此将"主库日志读取"与"本地数据应用"两个环节解耦，是主从复制的关键缓冲机制，详见 [[concepts/主从复制与读写分离|主从复制与读写分离]]。