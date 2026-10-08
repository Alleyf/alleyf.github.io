---
type: concept
title: Java 注解
created: 2026-09-07
updated: 2026-09-07
tags: [Java, 注解, 元数据]
related: [元注解, 可重复注解, 注解分类, java反射, spring-boot]
sources: ["_posts/后端开发/后端学习.md"]
---
# Java 注解

Java 注解是一种附着在程序元素上的元数据。注解本身通常不直接执行行为，其作用取决于编译器、注解处理器或运行时反射代码。

## 内置与自定义注解

文章提到：

- 内置注解：`@Override`、`@Deprecated`；
- 第三方注解：Hibernate、Struts 等框架提供的注解；
- 自定义注解：应用或教程根据需要声明的注解，例如数据库配置注解。

## 元注解

注解的行为由元注解描述：

- `@Target`：限制注解可使用的位置；
- `@Retention`：规定注解保留到源文件、Class 文件还是运行时；
- `@Inherited`：支持类级注解继承；
- `@Documented`：控制是否进入 Javadoc；
- `@Repeatable`：支持同一位置重复使用注解。

其中 `@Inherited` 不会使字段、方法或接口上的注解自动继承。`RUNTIME` 注解可以由 [[Java 反射]] 读取，并用于配置驱动的框架机制。
