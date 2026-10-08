---
type: entity
title: Hutool
created: 2026-09-07
updated: 2026-09-07
tags: [Java, 工具库, Hutool]
related: [java, 高速缓存, 分布式任务调度, java注解]
sources: ["_posts/后端开发/后端学习.md"]
---
# Hutool

Hutool 是面向 Java 的工具类库，官网为 https://hutool.cn/，宣传语为 “A set of tools that keep Java sweet”。

## 能力范围

文章列举的能力包括：

- 日期与字符串转换；
- 文件操作；
- 转码与反转码；
- 随机数生成；
- 压缩与解压；
- 编码与解码；
- CSV 文件操作；
- 缓存处理；
- 加密解密；
- 定时任务；
- 邮件收发；
- 二维码创建；
- FTP 上传与下载；
- 图形验证码生成。

这些能力覆盖多个独立模块。Hutool 的缓存、定时任务和加密模块分别可与 [[高速缓存]]、[[分布式任务调度]] 等概念建立关联，但文章没有进一步比较它们与分布式基础设施的边界。

## 校对说明

原文把 CSV 写作 “CVS”，应视为笔误。工具库清单只说明能力范围，并不等同于对各模块 API、线程模型或生产适用性的完整评估。
