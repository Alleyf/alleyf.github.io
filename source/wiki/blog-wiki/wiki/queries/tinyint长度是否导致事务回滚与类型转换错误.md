---
type: query
title: tinyInt 长度是否导致事务回滚与类型转换错误
created: 2026-09-07
updated: 2026-09-07
tags: [mysql, tinyint, 事务回滚, 类型转换, 待验证]
related: [sources/5-posts--4-后端开发--6-开发踩坑日记--drppm6, concepts/mysql-tinyint与布尔映射, entities/mysql, concepts/事务]
sources: ["_posts/后端开发/开发踩坑日记.md"]
---

# tinyInt 长度是否导致事务回滚与类型转换错误

## 背景

[[sources/5-posts--4-后端开发--6-开发踩坑日记--drppm6]] 中记录了一次实践观察（照录原文）：

> `tinyInt` 类型字段的长度最好设置为业务值域的最大值，否则可能出现事务回滚导致的类型转换错误（整形的值被回滚更新为布尔类型），具体原理需要进一步排查。

该观察缺少 DDL、版本、驱动与堆栈信息，原文隐含的因果链尚未成立，本页用于追踪验证进展。机制背景见 [[concepts/mysql-tinyint与布尔映射]]。

## 待验证问题

1. 实际异常是否来自数据库越界（写入值超出 `TINYINT` 值域触发严格模式报错），还是来自应用层类型映射？
2. 涉事字段是否声明为 `TINYINT(1)`？是否 `UNSIGNED`？
3. 是哪个 JDBC 驱动或 ORM 将整型映射成了 `Boolean`（Connector/J 的 `tinyInt1isBit`？MyBatis 的类型推断？）？
4. 回滚是数据库触发（报错导致），还是应用捕获异常后主动执行的？
5. 不同 MySQL 版本与 SQL mode 下行为是否一致？

## 排查所需资料

最小复现信息采集清单：

```sql
SHOW CREATE TABLE your_table;
```

并记录：

- MySQL 版本；
- 实际列定义（`TINYINT`、`TINYINT(1)`、`TINYINT UNSIGNED` 等）；
- 业务允许值及实际写入值；
- Java 属性声明是 `Integer`、`int`、`Boolean` 还是 `boolean`；
- JDBC 驱动版本；
- 使用的 ORM/Mapper 及字段映射配置；
- 完整异常堆栈；
- 事务开启、提交和回滚位置；
- 读取结果与数据库原始值的对照。

## 当前假设

**优先假设**：问题并非由“长度”本身造成，而是由 `TINYINT(1)` 或应用层驱动/ORM 的布尔映射语义造成，或者是实际值超出列的可存储范围。数据库产品背景见 [[entities/mysql]]，事务机制见 [[concepts/事务]]。取得复现证据后，应在本页记录结论并同步更新概念页。