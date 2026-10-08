---
type: concept
title: IP 地址与子网划分
created: 2026-09-07
updated: 2026-09-07
tags: [网络层, IPv4, IPv6, CIDR, 子网]
related: [dns解析, tcp, udp, 云原生网络]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# IP 地址与子网划分

IP 地址用于网络层寻址。文章围绕 IPv4、IPv6、NAT、CIDR、VLSM 和 ARP 介绍寻址基础。

## IPv4 与 IPv6

IPv4 地址空间有限，NAT 可以缓解地址不足，但会削弱端到端连接。IPv6 提供海量地址、简化的协议头和 SLAAC 等能力。

IPv6 在标准层面支持 IPSec，但这不表示所有 IPv6 流量默认启用或自动获得 IPSec 保护，实际安全性仍由系统配置和网络策略决定。

## CIDR 与 VLSM

CIDR 使用前缀长度描述网络范围，VLSM 允许不同子网使用不同长度的掩码，从而按网络规模分配地址。子网划分需要结合网络号、广播地址和可用主机数计算。