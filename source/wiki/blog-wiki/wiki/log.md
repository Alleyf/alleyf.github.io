# Research Log

## 2026-09-06

- Project created

## [2026-09-06] ingest | 后端开发/20250622_后端学习清单.md
- 2026-09-06: Created 1 page from review: `单体应用何时演进为微服务-2026-09-06-154626.md`
## [2026-09-07] folder delete | 42 source files

Deleted 42 source files and 27 wiki pages.

Sources:
- 后端开发/20250622_后端学习清单.md
- 后端开发/Agent开发应知应会.md
- 后端开发/ArrayList-LinkedList-HashSet-TreeSet.md
- 后端开发/DDD-领域驱动设计.md
- 后端开发/DRF.md
- 后端开发/Dubbo 面试全攻略.md
- 后端开发/Elasticsearch.md
- 后端开发/HashTable-HashMap-TreeMap.md
- 后端开发/Java 八股.md
- 后端开发/Java常用新特性-Lambda-Optional-Stream.md
- 后端开发/Java设计模式.md
- 后端开发/Kafka.md
- 后端开发/MongoDB 面试全攻略.md
- 后端开发/MyBatis.md
- 后端开发/Neo4j 面试指南.md
- 后端开发/RabbitMQ.md
- 后端开发/RocketMQ.md
- 后端开发/Spring Cloud Alibaba 微服务原理与实战-阅读心得.md
- 后端开发/Spring.md
- 后端开发/SpringBoot+Vue项目实战.md
- 后端开发/SpringBoot.md
- 后端开发/SpringBoot启示录.md
- 后端开发/SpringCloud Alibaba-微服务进阶.md
- 后端开发/SpringCloud-微服务基础.md
- 后端开发/SpringCloud-微服务应用.md
- 后端开发/SpringCloud.md
- 后端开发/SpringSecurity.md
- 后端开发/Spring核心学习.md
- 后端开发/事务.md
- 后端开发/全栈+运维-技术架构成熟解决方案.md
- 后端开发/分布式系统业务问题.md
- 后端开发/后端学习.md
- 后端开发/后端开发手册.md
- 后端开发/开发踩坑日记.md
- 后端开发/站内信、活动、公告和推送技术调研.md
- 后端开发/缓存场景.md
- 后端开发/网页开发.md
- 后端开发/若依脚手架-学习.md
- 后端开发/计算机网络面试全攻略.md
- 后端开发/调优.md
- 后端开发/集群.md
- 后端开发/面试过程.md


## 2026-09-07 ingest | 十大经典排序算法总结

- 新增来源摘要页 `wiki/sources/十大经典排序算法总结-JavaGuide.md`，整理 JavaGuide 文章的元数据、十种排序算法、复杂度表、Java 代码证据、实现边界和待核查事项。
- 新增排序算法分类、十种算法及其核心方法与抽象概念页面。
- 新增十种排序算法复杂度对比，以及基数排序、计数排序、桶排序的分桶方式对比。
- 新增两个查询页，分别跟踪基数排序正文与实现的差异，以及面试复盘表遗漏希尔排序的问题。

## [2026-09-07] ingest | _posts/后端开发/20250622_后端学习清单.md


## [2026-09-07] ingest | _posts/后端开发/调优.md

- 重新入库曾在 2026-09-07 批量删除中移除的《调优》笔记，新增来源摘要页 `wiki/sources/5-posts--4-后端开发--2-调优--1kdgbjn.md`。
- 新增 9 个概念页：慢查询定位、explain执行计划、索引、聚簇索引与二级索引、覆盖索引、深分页优化、索引失效场景、主从复制与读写分离、分库分表。
- 新增比较页 B树与B+树；新增查询页 using-index-condition是否等同于回表，跟踪 `Using index condition` 释义与 const/eq_ref 边界的存疑点。
- 更新 entities/mysql.md：补充调优维度并互链全部新概念页。

## [2026-09-07] ingest | _posts/后端开发/分布式系统业务问题.md


## [2026-09-07] ingest | _posts/后端开发/分布式系统业务问题.md

- 重建来源摘要页 `wiki/sources/5-posts--4-后端开发--9-分布式系统业务问题--1yplrqr.md`：整理 CAP/BASE 理论、Seata 三角色与 XA/AT/TCC 流程、MQ 事务方向、接口幂等三方案、Xxl-job 十种路由策略与分片广播，并逐字保留原文选型总结、HTTP 方法幂等表、路由策略与分片示例代码（标注为疑似伪代码）。
- 新增实体页：`entities/seata.md`（TC/TM/RM 与三模式）、`entities/xxl-job.md`（路由策略/失败策略/分片）、`entities/美团gtis防重系统.md`（一句定位，从略）。
- 新增概念页：cap定理、base理论、接口幂等性、分布式锁、分布式任务调度。
- 新增比较页 `comparisons/xa-at-tcc-mq分布式事务方案对比.md`：一致性/机制/性能/编码成本/适用业务四方案对比，标注 AP/CP 与性能排序为经验判断。
- 新增查询页：at模式补偿失败与脏写如何处理、分片广播扩缩容后是否重不漏。
- 更新 `concepts/分布式事务.md`：补 Seata 三角色与四方案对比，填补原“来源没有比较不同事务模型”空缺。
- 更新 `concepts/消息队列.md`：补事务消息方向与 MQ 消息重复这一幂等动机。
- 更新 `entities/redis.md`：补 SETNX/Token/分布式锁角色扩展。

## 2026-09-07

- ingest | 后端开发手册：新增来源摘要、Maven 实体、数据库设计流程、E-R 图、数据库范式、微服务工程结构、对象模型对比和接口调试页面。

## [2026-09-07] ingest | _posts/后端开发/后端学习.md


## 2026-09-07 ingest | 后端学习

## [2026-09-07] ingest | _posts/后端开发/缓存场景.md

## [2026-09-07] ingest | _posts/后端开发/集群.md


## 2026-09-07 ingest | 计算机网络面试全攻略

## [2026-09-07] ingest | 开发踩坑日记

- 新增来源页：[[sources/5-posts--4-后端开发--6-开发踩坑日记--drppm6]]（_posts/后端开发/开发踩坑日记.md，作者 fcs，2024-11-17）
- 新增概念页：[[concepts/mysql-tinyint与布尔映射]]（TINYINT 值域、显示宽度 M 与 TINYINT(1) 布尔映射约定）
- 新增查询页：[[queries/tinyint长度是否导致事务回滚与类型转换错误]]（追踪 tinyInt 踩坑记录的待验证因果链）
- 备注：原文“长度设为业务值域最大值”的说法与 MySQL 显示宽度语义存在张力，按待验证踩坑记录归档；待补齐 DDL、驱动版本与异常堆栈后回填结论

## [2026-09-07] ingest | _posts/后端开发/面试过程.md

- 新增来源摘要页 `wiki/sources/5-posts--4-后端开发--4-面试过程--tk68zb.md`。
- 新增概念页 `wiki/concepts/面试准备.md`，整理自我介绍、项目介绍、业务与技术双线准备、技术选型论证、八股场景化及方案式表达。
- 新增查询页 `wiki/queries/两张面试过程截图包含什么内容.md`，追踪原文两张外链截图的未知内容。

## [2026-09-07] ingest | _posts/后端开发/全栈+运维-技术架构成熟解决方案.md


## [2026-09-07] ingest | 全栈+运维-技术架构成熟解决方案

## 2026-09-07 ingest | 若依脚手架学习

## [2026-09-07] ingest | 事务

- 新增源码页 [[sources/5-posts--4-后端开发--2-事务--ejyi26|事务（MySQL 事务学习笔记）]]
- 新增实体页 [[entities/innodb|InnoDB]]
- 新增概念页 [[concepts/mvcc|MVCC（多版本并发控制）]]、[[concepts/redo-log|Redo Log]]、[[concepts/undo-log|Undo Log]]、[[concepts/事务隔离级别|事务隔离级别]]、[[concepts/缓冲池与数据页|缓冲池与数据页]]
- 新增查询页 [[queries/rr模式下当前读是否会刷新readview|RR 模式下当前读是否会刷新 ReadView]]