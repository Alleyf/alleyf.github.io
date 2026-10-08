---
type: entity
title: QUIC
created: 2026-09-07
updated: 2026-09-07
tags: [传输层, QUIC, HTTP/3, UDP]
related: [http, udp, tls, http协议演进, 队头阻塞, tls握手与https]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# QUIC

QUIC 是运行在 UDP 之上的现代传输协议，HTTP/3 使用 QUIC 作为传输基础。它将可靠传输、拥塞控制、加密握手和多路流组织结合在 UDP 之上。

## 关键能力

- 不同流之间可以独立传输；
- 单个流的丢包通常不会阻塞其他流；
- 支持连接迁移；
- 支持 0-RTT 早期数据；
- 与 TLS 1.3 深度集成。

“HTTP/3 彻底解决队头阻塞”是过于绝对的表述。QUIC 缓解的是跨流队头阻塞，单个流内部仍然需要按顺序交付。0-RTT 也存在重放风险，不能对所有具有副作用的请求无条件启用。