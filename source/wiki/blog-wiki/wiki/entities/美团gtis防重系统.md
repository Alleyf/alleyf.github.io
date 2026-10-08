---
type: entity
title: 美团 GTIS 防重系统
created: 2026-09-07
updated: 2026-09-07
tags: [美团, GTIS, 防重, 幂等性]
related: [接口幂等性, redis, seata]
sources: ["_posts/后端开发/分布式系统业务问题.md"]
---

# 美团 GTIS 防重系统

美团 GTIS 防重系统是来源笔记在讨论 [[接口幂等性]] 时引用的工业界框架防重功能参考。

按原文：GTIS 使用请求参数与用户 Token 或 URL 生成`全局业务 ID`，有效防止`同一个用户`在`限制时间`内对`同一个业务`提交`相同的数据`；底层基于 Redis 的 setnx 结构（见 [[redis]]）。

来源仅提供一句定位描述，未给出全局业务 ID 的组成规则、过期时间或异常恢复机制，本页从略，待补充可靠资料后再扩展。