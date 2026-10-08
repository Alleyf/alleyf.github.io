---
type: entity
title: Spring Cloud Alibaba
created: 2026-09-07
updated: 2026-09-07
tags: [Spring Cloud Alibaba, 微服务, Java, 分布式系统]
related: [微服务, rpc, 服务注册与发现, 分布式事务, 消息队列, 单体应用何时演进为微服务-2026-09-06-154626]
sources: ["_posts/后端开发/20250622_后端学习清单.md"]
---
# Spring Cloud Alibaba

Spring Cloud Alibaba 是来源推荐的微服务学习主线之一。来源建议重点关注相关方案和中间件的实际使用，而不是把 Spring Cloud API 本身作为孤立的记忆对象。

## 相关组件

- Dubbo：RPC 框架；
- Nacos：服务注册发现中心和配置中心；
- Redis：NoSQL 数据库与高速缓存；
- Seata：微服务事务管理；
- RocketMQ：消息队列，来源建议可以暂缓；
- Spring Cloud Gateway：API 网关，入门阶段先了解其作用和意义。

这条路线应建立在单体 Spring Boot 项目基础上，并结合项目规模、团队条件和服务治理需求决定是否进入微服务。