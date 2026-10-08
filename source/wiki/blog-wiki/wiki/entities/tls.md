---
type: entity
title: TLS
created: 2026-09-07
updated: 2026-09-07
tags: [安全协议, TLS, HTTPS, 加密]
related: [http, quic, tls握手与https, tcp与udp对比]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# TLS

TLS 为网络通信提供身份认证、机密性和完整性保护。HTTPS 将 HTTP 与 TLS 结合，使用 CA 证书链验证服务端身份，并通过混合加密保护通信。

## TLS 1.3 的改进

文章将 TLS 1.3 的主要改进归纳为：

- 典型完整握手减少为 1-RTT；
- 会话恢复支持 0-RTT；
- 移除 RSA 密钥交换、SHA-1、RC4 等不再推荐的机制；
- 使用具备前向保密能力的密钥交换；
- 加密更多握手信息。

0-RTT 的早期数据可能被重放，因此不适合无幂等副作用的操作。TLS 1.3 的延迟优势还应与 TCP 建连、会话恢复和具体实现共同分析。