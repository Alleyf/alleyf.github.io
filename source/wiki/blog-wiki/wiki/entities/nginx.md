---
type: entity
title: Nginx
created: 2026-09-07
updated: 2026-09-07
tags: [Web服务器, 反向代理, 负载均衡]
related: [负载均衡, 网络故障排查, http, kubernetes]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# Nginx

Nginx 是文章中 URL 访问链路和负载均衡场景的 Web 服务器与代理组件示例。

## 网络层次

文章将 Nginx 同时放在 L4 和 L7 负载均衡的讨论中：

- 通过 Stream 等能力处理 TCP/UDP 流量；
- 作为 HTTP 代理，根据 URL、Header 等应用层信息转发请求；
- 位于负载均衡器与 Tomcat、Node 等应用服务器之间。

在“输入 URL 后发生了什么”的链路中，Nginx 可能承担反向代理、请求转发、TLS 终止或静态资源服务等职责，具体能力取决于部署配置。