---
type: entity
title: UDP
created: 2026-09-07
updated: 2026-09-07
tags: [传输层, UDP, 数据报]
related: [tcp, quic, tcp与udp对比, dns]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# UDP

UDP 是无连接的传输层数据报协议，提供尽力而为的交付，不内置 TCP 那样的确认、重传、排序和流量控制机制。

## 文章中的角色

文章将 UDP 与 TCP 进行对比，并列举 DNS、视频直播、语音通话和 QUIC 等使用或承载 UDP 的场景。

UDP 头部和内置机制相对简单，并不意味着在所有应用中都必然比 TCP 更快。实际效果取决于应用是否自行实现可靠性、拥塞控制、消息处理，以及网络路径、丢包率和负载。

QUIC 运行在 UDP 之上，但在 UDP 之上实现了可靠传输、拥塞控制、加密握手和多路流。因而“QUIC 基于 UDP”不等于“QUIC 不可靠”。