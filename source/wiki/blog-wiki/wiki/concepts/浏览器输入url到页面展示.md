---
type: concept
title: 浏览器输入 URL 到页面展示
created: 2026-09-07
updated: 2026-09-07
tags: [URL, 浏览器, HTTP, 网络链路]
related: [dns解析, tcp三次握手, tls握手与https, 负载均衡, 网络故障排查]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# 浏览器输入 URL 到页面展示

浏览器输入 URL 后，页面展示通常经历以下链路：

1. 解析协议、域名和路径；
2. 查询浏览器、本地 Hosts 和 DNS 缓存；
3. 通过 DNS 获得 IP 地址；
4. 执行 TCP 三次握手；
5. HTTPS 场景执行 TLS 握手并验证证书；
6. 发送 HTTP 请求；
7. 请求经过负载均衡、Nginx 和应用服务器；
8. 服务端访问数据库并返回 HTTP 响应；
9. 浏览器解析 HTML、CSS 和脚本，构建 DOM、CSSOM 与渲染树；
10. 完成布局和绘制；
11. 连接关闭或由 Keep-Alive 复用。

该模型适合作为故障定位的分层框架，但实际请求还可能经过 CDN、代理、Service Mesh、缓存和多个微服务。