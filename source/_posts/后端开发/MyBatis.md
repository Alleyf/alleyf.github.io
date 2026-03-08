---
title: MyBatis
date: 2026-03-08 23:14:29
tags:
  - MyBatis
  - 后端
sticky: 80
excerpt: ""
author: fcs
index_img: https://picsum.photos/800/300.webp?random=202603082314
lang: zh-CN
number headings: auto, first-level 1, max 5, start-at 1, 1.1
---

## 0.1 执行流程

1. 读取 MyBatis 配置文件：`mybatis-config.xml` 加载运行环境和映射文件
2. 构造会话工厂 `SqISessionFactory`
3. 会话工厂创建 `SqISession` 对象(包含了执行 SQL 语句的所有方法)
4. 操作数据库的接口，`Executor` 执行器，同时负责查询缓存的维护
5. Executor 接口的执行方法中有一个 `MappedStatement` 类型的参数，封装了*映射信息*
6. 输入参数映射
7. 输出结果映射

![image.png](http://img.fcs.cloudns.ch/pics/20260309004228807.png)
