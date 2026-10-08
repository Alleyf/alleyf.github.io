---
type: concept
title: JWT 无状态认证
created: 2026-09-07
updated: 2026-09-07
tags: [JWT, 无状态认证, Token, Spring Security]
related: [jwt, spring-security, ruoyi-vue, spring-security过滤器链]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# JWT 无状态认证

## 基本流程

来源中的认证流程可以概括为：

```text
登录请求
  → 数据库查询用户
  → 检查删除与停用状态
  → BCrypt 密码校验
  → 生成 Token
  → 客户端携带 Token 访问接口
  → JWT 过滤器建立认证上下文
```

安全配置使用：

```java
.sessionManagement()
    .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
```

这表示服务端不依赖传统 Session 保存登录状态。

## 与页面权限的关系

JWT 解决的是请求身份凭证的传递，不等于完成全部授权。接口仍需要通过 `@PreAuthorize`、权限服务和当前用户权限集合判断是否允许执行；前端 `v-hasPermi` 只负责页面组件可见性。

## 未覆盖问题

来源没有说明 Token 的过期时间、刷新机制、撤销策略、客户端存储方式和密钥轮换。这些内容需要结合具体 RuoYi 版本和部署方案单独核验。
