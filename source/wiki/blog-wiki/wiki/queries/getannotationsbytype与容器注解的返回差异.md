---
type: query
title: getAnnotationsByType 与容器注解的返回差异
created: 2026-09-07
updated: 2026-09-07
tags: [Java, 注解, 反射, API语义]
related: [可重复注解, java注解, 元注解, java反射]
sources: ["_posts/后端开发/后端学习.md"]
---
# getAnnotationsByType 与容器注解的返回差异

## 问题

对于使用 `@Repeatable` 声明的注解，`getAnnotationsByType(FileType.class)` 与 `getAnnotation(FileTypes.class)` 在以下情形中的确切行为是否完全一致：

- 没有任何 `FileType` 注解时；
- 只有一个 `FileType` 注解时；
- 有多个 `FileType` 注解并由编译器组织为容器时；
- 注解直接写成容器形式时。

## 已知信息

`getAnnotationsByType(FileType.class)` 面向重复注解类型读取多个 `FileType` 实例；`getAnnotation(FileTypes.class)` 面向容器注解对象。文章给出了前者的完整示例，但没有系统说明空数组、`null` 和容器展开规则。

该问题需要结合目标 JDK 版本的 `AnnotatedElement` 和 `@Repeatable` API 文档或最小可运行测试确认。
