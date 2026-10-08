---
type: entity
title: Canal
created: 2026-09-07
updated: 2026-09-07
tags: [Canal, MySQL, binlog, 缓存, 异步通知]
related: [mysql, 缓存双写一致性, 消息队列, redis]
sources: ["_posts/后端开发/缓存场景.md"]
---
# Canal

Canal 是来源中用于实现缓存异步更新的中间件。它通过伪装成 MySQL 从节点监听 binlog，在数据库发生变更后通知下游更新 Redis。

## 在双写一致性中的作用

Canal 将数据库写入和缓存更新解耦：

1. 应用修改 MySQL 数据。
2. MySQL 将 DDL、DML 变更写入 binlog。
3. Canal 以从节点身份订阅并解析变更。
4. 下游根据变更消息更新 Redis。

这种方式属于允许延迟的最终一致性方案，优点是对业务代码的侵入较少；代价是存在消息延迟、消费失败和重试等需要额外处理的问题。来源没有展开这些失败场景，也没有给出 Canal 版本和部署配置。