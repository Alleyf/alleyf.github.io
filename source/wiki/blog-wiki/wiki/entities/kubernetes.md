---
type: entity
title: Kubernetes
created: 2026-09-07
updated: 2026-09-07
tags: [云原生, Kubernetes, 容器网络]
related: [云原生网络, 负载均衡, 服务注册与发现, 微服务, nginx]
sources: ["_posts/后端开发/计算机网络面试全攻略.md"]
---
# Kubernetes

Kubernetes 是文章介绍云原生网络时的容器编排背景。其网络相关抽象包括 CNI、Service、Ingress、ClusterIP、NodePort 和 LoadBalancer。

## 网络生态

- Flannel、Calico 和 Cilium 可作为 CNI 实现或网络方案；
- Service 提供服务发现和访问抽象；
- Ingress 负责常见的 HTTP 路由与外部暴露；
- Istio 等 Service Mesh 可将部分流量治理能力下沉到代理基础设施；
- Cilium 使用 eBPF 等技术实现网络、可观测性和安全能力。

这些组件分别处于容器网络、服务访问和服务间治理等不同层次，不应将 CNI、Service 和 Service Mesh 视为同一种机制。