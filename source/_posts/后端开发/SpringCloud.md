---
title: SpringCloud
date: 2026-03-10 00:09:45
tags: 
sticky: 80
excerpt: 
author: fcs
index_img: https://picsum.photos/800/300.webp?random=202603100009
lang: zh-CN
number headings: auto, first-level 1, max 5, start-at 1, 1.1
---

## 0.1 组件

传统：
1. Eureka: 注册中心
2. Ribbon/LoadBalancer: 负载均衡
3. Feign：远程调用
4. Hystrix：服务熔断
5. Zuul/Gateway : 网关

Alibaba：
1. Nacos：注册、配置中心
2. Ribbon/LoadBalancer: 负载均衡
3. Dubbo: 远程调用
4. Sentinel：服务熔断
5. Gateway : 网关

![image.png](http://img.fcs.cloudns.ch/pics/20260310011717116.png)

![image.png](http://img.fcs.cloudns.ch/pics/20260310000932277.png)

## 0.2 服务注册和发现

常见的注册中心：**eureka、nocas、zookeeper**

![image.png|525](http://img.fcs.cloudns.ch/pics/20260310002658672.png)

1. 服务注册：服务提供者需要把自己的信息注册到eureka，由eureka来保存这些信息，比如服务名称、ip、端口等等
2. 服务发现：消费者向eureka拉取服务列表信息，如果服务提供者有集群，则消费者会利用负载均衡算法，选择一个发起调用
3. 服务监控：服务提供者会每隔30秒向eureka发送心跳，报告健康状态，如果eureka服务90秒没接收到心跳，从eureka中剔除

两者区别：

> Nacos，服务注册和发现同时支持推拉两种方式更新数据，服务监控分为临时实例（心跳模式）和非临时实例（主动检测），支持配置中心。
> Nacos集群默认采用AP方式，当集群中存在非临时实例时，采用CP模式；Eureka采用AP方式

![image.png|550](http://img.fcs.cloudns.ch/pics/20260310003804291.png)

## 0.3 负载均衡

当存在服务供给者存在多个服务实例时，消费者如何选择一个目标实例进行调用，保证负载均衡。

### 0.3.1 Ribbon Vs Spring Cloud LoadBalancer 策略对比

| 策略名称       | Ribbon（已维护）                                            | Spring Cloud LoadBalancer（推荐）                                              |
| ---------- | ------------------------------------------------------ | -------------------------------------------------------------------------- |
| **轮询**     | `RoundRobinRule`                                       | `RoundRobinLoadBalancer`（默认）                                               |
| **随机**     | `RandomRule`                                           | `RandomLoadBalancer`                                                       |
| **重试**     | `RetryRule`                                            | 需结合 Spring Retry 实现                                                        |
| **响应时间加权** | `WeightedResponseTimeRule`                             | 需自定义                                                                       |
| **最低并发**   | `BestAvailableRule`                                    | 需自定义                                                                       |
| **可用性过滤**  | `AvailabilityFilteringRule`                            | 需自定义                                                                       |
| **区域感知**   | `ZoneAvoidanceRule`（默认）                                | 可通过 `ZonePreferenceServiceInstanceListSupplier` 实现                         |
| **自定义策略**  | 实现 `IRule` 接口，注册为Bean                                  | 实现 `ReactorServiceInstanceLoadBalancer` 接口                                 |
| **配置方式**   | 服务粒度：`<clientName>.ribbon.NFLoadBalancerRuleClassName` | 全局/服务粒度：`spring.cloud.loadbalancer.configurations` 或 `@LoadBalancerClient` |

## 0.4 服务雪崩

“服务雪崩”指的是：一个下游服务出故障或变得很慢，引起其上游调用者大量阻塞、资源耗尽，进而层层传导，导致整条调用链乃至整个系统都不可用的连锁失败效应。

![image.png](http://img.fcs.cloudns.ch/pics/20260310011644952.png)

### 0.4.1 服务降级

### 0.4.2 服务熔断