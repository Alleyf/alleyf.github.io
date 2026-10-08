---
type: concept
title: MySQL TINYINT 与布尔映射
created: 2026-09-07
updated: 2026-09-07
tags: [mysql, tinyint, jdbc, 类型映射, 布尔类型]
related: [entities/mysql, concepts/事务, sources/5-posts--4-后端开发--6-开发踩坑日记--drppm6, queries/tinyint长度是否导致事务回滚与类型转换错误]
sources: ["_posts/后端开发/开发踩坑日记.md"]
---

# MySQL TINYINT 与布尔映射

## 概述

`TINYINT` 是 MySQL 中占用 1 字节的小整数类型。它有两类容易被混淆的属性：由类型本身与 `UNSIGNED` 决定的**存储值域**，以及声明中的显示宽度 `M`。此外，`TINYINT(1)` 在 MySQL 生态中存在被 JDBC 驱动 / ORM 自动映射为布尔类型的约定，这是整型字段出现 Boolean 语义错位的最常见来源。

## 取值范围

| 声明 | 存储值域 |
| --- | --- |
| `TINYINT`（有符号） | -128 ~ 127 |
| `TINYINT UNSIGNED`（无符号） | 0 ~ 255 |

## 显示宽度 M ≠ 值域

`TINYINT(M)` 中的 `M` 是**显示宽度**，并不限制可存储的数值范围：

- 某个值能否存下，由类型本身与 `UNSIGNED` 决定，与 `M` 无关；
- 写入超出值域的值时，行为取决于 SQL mode：严格模式下报错（并可能引发 [[concepts/事务]] 回滚），非严格模式下截断并告警；
- MySQL 8.0 起整数显示宽度已被标记弃用，仅 `TINYINT(1)` 因下游生态约定保留了特殊含义。

因此“把字段长度设置为业务值域最大值”**不能**作为通用的 MySQL 类型设计规范；正确做法是根据业务值域选择类型与是否 `UNSIGNED`，而不是调显示宽度。

## TINYINT(1) 的布尔映射约定

MySQL Connector/J 提供连接属性 `tinyInt1isBit`（默认开启），会把 `TINYINT(1)` 列映射为 `BIT`/`Boolean`；MyBatis、JPA 等据此常将对应 Java 属性推断为 `Boolean`。由此带来的风险：

- 若字段实际承载多状态枚举、计数或非 0/1 的整数值，读取时会被强制解释为布尔语义，产生类型错位；
- 写入侧同理，Java `Boolean` 属性与整型字段之间的回写可能出现映射不一致；
- 若字段只表示真假，应显式使用 `0/1` 约定并配合明确的类型映射（如 MyBatis 的 typeHandler），不要依赖隐式推断。

注意：具体映射行为随驱动版本与连接参数变化，落地前应对照所用 [[entities/mysql]] Connector/J 版本的官方文档确认。

## 数据库类型与应用层类型的分层核对

整型/布尔错位可能发生在多个层次，排查时应逐层核对，而不是仅凭列类型下结论：

1. MySQL 列定义（类型、`UNSIGNED`、显示宽度、SQL mode）；
2. JDBC 驱动映射（如 `tinyInt1isBit`、`transformedBitIsBoolean`）；
3. ORM 的 Java 类型映射（MyBatis / JPA 的字段类型推断与 typeHandler）；
4. 序列化 / 反序列化；
5. 业务代码中的状态值处理。

## 与踩坑案例的关联

[[sources/5-posts--4-后端开发--6-开发踩坑日记--drppm6]] 记录了一起疑似与 `tinyInt` 相关的事务回滚及整型/布尔类型异常。该记录未给出 DDL、驱动与堆栈信息，尚不能确认是否由 `TINYINT(1)` 布尔映射引起，也不能确认是否为越界写入；当前证据状态与验证计划见 [[queries/tinyint长度是否导致事务回滚与类型转换错误]]。