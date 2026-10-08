---
type: concept
title: JDBC
created: 2026-09-07
updated: 2026-09-07
tags: [Java, JDBC, 数据库, MySQL]
related: [mysql, 事务, orm, dao, 数据库连接池, java反射]
sources: ["_posts/后端开发/后端学习.md"]
---
# JDBC

JDBC 是 Java 访问关系数据库的标准 API。文章涉及 `Connection`、`Statement`、`PreparedStatement`、`ResultSet` 和 `DatabaseMetaData`，并介绍 CRUD、自增主键、元数据和事务。

## PreparedStatement

`PreparedStatement` 通过参数绑定执行预编译 SQL，可以改善参数处理和可读性，并避免直接拼接外部输入导致的 SQL 注入。

文章中的 ORM 示例仍使用字符串拼接，即使参数是整数，也不应将这种写法推广为通用数据库访问实践。

## 事务

JDBC 事务通常通过关闭自动提交、执行多个操作并显式 `commit()` 来表达“全部成功或全部失败”的目标。异常路径应显式 `rollback()`，并在清理阶段关闭资源、恢复自动提交和归还连接。

## 相关架构

- [[ORM]]：把对象与关系数据库记录映射；
- [[DAO]]：封装数据库访问细节；
- [[数据库连接池]]：复用和管理数据库连接。

示例中的 `com.mysql.jdbc.Driver` 是旧版 MySQL Connector/J 驱动类名，现代项目应根据依赖版本确认是否使用 `com.mysql.cj.jdbc.Driver`。
