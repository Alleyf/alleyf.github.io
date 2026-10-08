---
type: concept
title: DNS 解析
created: 2026-09-07
updated: 2026-09-07
tags: [DNS, 域名解析, 网络排查]
related: [dns, cdn, 网络故障排查, ip地址与子网划分]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# DNS 解析

DNS 解析是将域名转换为 IP 地址的过程，通常发生在 TCP 连接和 TLS 握手之前。

## 解析链路

浏览器通常先检查自身缓存，随后检查操作系统缓存和 Hosts 文件，再向本地 DNS 递归解析器请求结果。递归解析器可能依次访问根、顶级域名和权威域名服务器。

常见记录包括：

- `A`：IPv4 地址；
- `AAAA`：IPv6 地址；
- `CNAME`：别名；
- `MX`：邮件交换；
- `TXT`：验证和 SPF 等文本信息。

DNS 预取、HTTPDNS 和基于 DNS 的节点调度可优化访问，但也需要考虑 TTL、缓存失效和调度结果的准确性。