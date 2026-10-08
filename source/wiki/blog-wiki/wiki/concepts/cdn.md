---
type: concept
title: CDN
created: 2026-09-07
updated: 2026-09-07
tags: [CDN, 缓存, 内容分发]
related: [dns解析, 负载均衡, http, 网络故障排查]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# CDN

CDN 通过将内容缓存到靠近用户的边缘节点，减少用户到源站的网络距离和回源压力。

## 关键环节

- DNS 调度用户访问合适的边缘节点；
- 根据缓存策略处理静态资源；
- 使用 `Cache-Control`、`ETag` 等机制控制缓存；
- 缓存未命中时向源站回源；
- 通过 Anycast 或其他调度方式改善节点可达性。

CDN 主要优化内容分发距离，不能自动解决源站处理慢、DNS 配置错误或应用层故障。