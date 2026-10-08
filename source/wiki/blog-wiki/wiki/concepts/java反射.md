---
type: concept
title: Java 反射
created: 2026-09-07
updated: 2026-09-07
tags: [Java, 反射, Class, Method]
related: [java注解, 可重复注解, orm, 控制反转与依赖注入, bean装配]
sources: ["_posts/后端开发/后端学习.md"]
---
# Java 反射

Java 反射允许程序在运行时通过类对象检查类型信息，并动态创建对象、访问字段和调用方法。

## 核心 API

- `Class`：表示运行时类对象；
- `Constructor`：描述并调用构造方法；
- `Field`：访问字段；
- `Method`：调用方法。

同一 `ClassLoader` 下，同一种类通常对应一个 `Class` 对象。`Hero.class` 获取类字面量本身不会触发静态初始化，而其他获取类对象的方式可能触发初始化。

## 与注解的关系

通过 `Class` 或 `Method` 的注解读取 API，可以读取 `RUNTIME` 保留的注解。[[可重复注解]] 中的 `getAnnotationsByType` 就是反射读取注解的示例。

反射还需要考虑访问控制、性能、模块系统限制和安全边界。它是 [[控制反转与依赖注入]]、[[bean装配]] 和 ORM 等框架实现动态配置的基础机制之一。
