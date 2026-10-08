---
type: concept
title: HTTP 协议演进
created: 2026-09-07
updated: 2026-09-07
tags: [HTTP, HTTP/1.1, HTTP/2, HTTP/3, Web性能]
related: [http, quic, tls, 队头阻塞, http-1-1-http-2-http-3对比]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# HTTP 协议演进

HTTP 协议的演进体现了 Web 通信从短连接、连接复用，到二进制分帧、多路复用，再到基于 QUIC 的流级传输的变化。

- HTTP/1.0：典型请求需要重新建立 TCP 连接；
- HTTP/1.1：通过 Keep-Alive 复用连接，但仍可能出现请求排队；
- HTTP/2：引入二进制分帧、HPACK 和多路复用，缓解应用层队头阻塞；
- HTTP/3：基于 QUIC 和 TLS 1.3，降低 TCP 丢包造成的跨请求阻塞，并支持连接迁移。

HTTP/2 Server Push 已不再是现代浏览器普遍支持的核心能力，应在历史背景下理解。