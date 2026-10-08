---
type: entity
title: HTTP
created: 2026-09-07
updated: 2026-09-07
tags: [应用层, HTTP, Web]
related: [http协议演进, quic, tls, dns, websocket与sse对比, 队头阻塞]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# HTTP

HTTP 是 Web 中使用的应用层协议。文章通过 HTTP/1.0、HTTP/1.1、HTTP/2 和 HTTP/3 的演进，说明连接复用、协议分帧、多路复用和传输层变化对 Web 性能的影响。

## 版本演进

- HTTP/1.0：典型场景下每次请求都需要建立新的 TCP 连接；
- HTTP/1.1：通过 Keep-Alive 复用连接，并引入 `Host` 等机制，但请求排队仍可能造成队头阻塞；
- HTTP/2：引入二进制分帧、HPACK 和多路复用，但仍受 TCP 丢包影响；
- HTTP/3：基于 QUIC，使用独立流降低跨流队头阻塞，并集成 TLS 1.3。

HTTP/2 Server Push 具有历史意义，但现代浏览器生态已普遍弱化或移除相关支持，不宜与多路复用、二进制分帧并列视为同等现实重点。