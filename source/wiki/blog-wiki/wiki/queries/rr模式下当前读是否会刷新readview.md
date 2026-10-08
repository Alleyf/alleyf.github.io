---
type: query
title: RR 模式下当前读是否会刷新 ReadView
created: 2026-09-07
updated: 2026-09-07
tags: [mysql, mvcc, 事务隔离级别, 并发控制]
related: [mvcc, 事务隔离级别, mysql]
sources: ["_posts/后端开发/事务.md"]
---

# RR 模式下当前读是否会刷新 ReadView

## 背景

MVCC 快照读的版本选择行为随隔离级别不同而不同：RC 每次快照读生成新 ReadView，RR 在事务内第一次快照读时生成并复用（见 [[mvcc]]）。原文断言「RR 仅在事务中第一次执行快照读时生成 ReadView，后续复用」——这是主流教程口径，但只覆盖了快照读路径，未讨论当前读。

## 开放问题

RR 隔离级别下，**当前读**（`select ... for update`、`update`、insert、delete 等加锁操作）是否会刷新 ReadView？

- 一种已知的边界细节认为：RR 下当前读会更新 ReadView 的相关边界状态，与纯快照读的「首次生成后复用」行为存在差异。
- 该问题影响对 RR「可重复读 + 大幅缓解幻读」机制的理解深度，也与 [[事务隔离级别]] 矩阵中 RR 幻读标记为 √ 的解释相关。

## 需要验证的方向

1. 对照 MySQL 8.0 官方文档关于 RR 下当前读与 ReadView 生成时机的说明。
2. 用两个会话 + 一个行级写锁事务构造实验，观察 RR 下第二次快照读与当前读的可见版本差异。
3. 区分「语句级 ReadView」与「事务级 ReadView」的口径，判断源文档断言在哪种口径下成立。

## 关联

依据 `_posts/后端开发/事务.md` 归纳；结论待实验与官方资料交叉验证后回写至 [[mvcc]]。