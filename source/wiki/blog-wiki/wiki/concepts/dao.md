---
type: concept
title: DAO
created: 2026-09-07
updated: 2026-09-07
tags: [Java, DAO, 数据访问]
related: [jdbc, orm, 数据库连接池, 事务]
sources: ["_posts/后端开发/后端学习.md"]
---
# DAO

DAO（Data Access Object）是封装数据访问细节的架构模式。业务层通过 DAO 操作领域数据，而不必直接依赖 JDBC 的连接、SQL 执行和结果集处理代码。

DAO 通常与 [[JDBC]]、[[事务]] 和 [[数据库连接池]] 协作：

- JDBC 提供数据库访问 API；
- DAO 隔离数据访问实现；
- 事务定义一组操作的提交边界；
- 连接池负责连接的复用和生命周期管理。

文章只给出基础概念，未规定 DAO 的具体接口、异常策略或事务传播方式。
