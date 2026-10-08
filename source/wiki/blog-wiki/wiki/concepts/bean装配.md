---
type: concept
title: Bean 装配
created: 2026-09-07
updated: 2026-09-07
tags: [Spring, Bean, 依赖注入, Java]
related: [控制反转与依赖注入, spring-boot]
sources: ["_posts/后端开发/20250622_后端学习清单.md"]
---
# Bean 装配

Bean 装配是通过注解或配置将对象注册到 Spring 容器，并由容器负责创建、管理和注入的过程。

来源建议初学阶段重点掌握注解式装配，了解 `@Resource`、`@Service` 等注解的基本使用。来源原文中的 `@Autowire` 可能需要核对是否 intended 为 `@Autowired`。