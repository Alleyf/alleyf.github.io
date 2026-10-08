---
type: concept
title: ORM
created: 2026-09-07
updated: 2026-09-07
tags: [Java, ORM, 数据库]
related: [jdbc, dao, 数据库连接池, java注解]
sources: ["_posts/后端开发/后端学习.md"]
---
# ORM

ORM（Object-Relational Mapping）把面向对象模型中的对象映射为关系数据库中的记录及其关系，减少业务代码直接处理表结构和 JDBC 细节的需要。

文章以概念和简化示例说明 ORM，并提到通过注解配置数据库访问。示例中的 SQL 字符串拼接和明文密码仅适合教学演示，不代表生产实现。

ORM 可以与 [[Java 注解]] 和 [[Java 反射]] 配合，根据字段或类上的元数据建立对象—记录映射。具体映射规则、事务边界和查询安全性取决于所使用的框架。
