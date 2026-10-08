---
type: entity
title: Xxl-job
created: 2026-09-07
updated: 2026-09-07
tags: [Xxl-job, 分布式任务调度, 定时任务]
related: [分布式任务调度, java, 微服务, 分片广播扩缩容后是否重不漏]
sources: ["_posts/后端开发/分布式系统业务问题.md"]
---

# Xxl-job

Xxl-job 是分布式任务调度框架。来源笔记列出它解决的问题：解决集群任务的重复执行问题、cron 表达式定义灵活、定时任务失败的重试和统计、任务量大时分片执行。整体属于 [[分布式任务调度]] 领域，示例代码使用 [[java]] 编写。

## 路由策略

当存在多个任务执行器时，如何选择执行器执行目标任务。原文列出十种路由策略：

1. FIRST（第一个）：固定选择第一个机器；
2. LAST（最后一个）：固定选择最后一个机器；
3. **ROUND**（轮询）
4. RANDOM（随机）：随机选择在线的机器；
5. CONSISTENT_HASH（一致性HASH）：每个任务按照 Hash 算法固定选择某一台机器，且所有任务均匀散列在不同机器上；
6. LEAST_FREQUENTLY_USED（最不经常使用）：使用频率最低的机器优先被选举；
7. LEAST_RECENTLY_USED（最近最久未使用）：最久未使用的机器优先被选举；
8. **FAILOVER**（故障转移）：按照顺序依次进行心跳检测，第一个心跳检测成功的机器选定为目标执行器并发起调度；
9. BUSYOVER（忙碌转移）：按照顺序依次进行空闲检测，第一个空闲检测成功的机器选定为目标执行器并发起调度；
10. **SHARDING_BROADCAST**（分片广播）：广播触发对应集群中所有机器执行一次任务，同时系统自动传递分片参数；可根据分片参数开发分片任务。

## 任务失败处理策略

故障转移 + 失败重试，查看日志分析 → 邮件告警。

## 分片广播与分片参数

执行器集群部署且路由策略选择分片广播时，一次任务调度将广播触发集群中所有执行器执行一次任务。分片参数：

- `index`：当前分片序号（从 0 开始），执行器集群列表中当前执行器的序号；
- `total`：总分片数，执行器集群的总机器数量。

### 原文示例代码（疑似伪代码，仅作教学参考）

```java
@XxlJob("shadingSample")
public void shardingJobHandler() throws Exception {
	//分片参数
	int shardIndex = xxlJobHelper.getshardIndex();
	int shardTotal = xxlJobHelper.getShardTotal();
	xxlJobHelper.Log("分片参数：当前分片序号=，总分片数={}"，shardIndex，shardTotal)；
	//业务逻辑
	List<Integer> list = getlist();
	for (Integer integer : list) {
		if(integer % shardTotal == shardIndex){
			System.out.println("第"+shardIndex+"分片执行，执行数据为："+integer);
		}
	}
}
```

疑误标注：`getshardIndex()`、`Log()`、`getlist()` 命名大小写与实际 API 疑不符；日志语句含中文标点，无法编译；占位符残缺。取模分片仅适用于可按整数键均匀分配的简单数据。执行器扩缩容后 `index`/`total` 变化是否导致重复或遗漏，见 [[分片广播扩缩容后是否重不漏]]。