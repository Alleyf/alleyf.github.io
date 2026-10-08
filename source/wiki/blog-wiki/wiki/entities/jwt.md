---
type: entity
title: JWT
created: 2026-09-07
updated: 2026-09-07
tags: [JWT, Token, 认证, 无状态认证]
related: [ruoyi-vue, spring-security, jwt无状态认证, spring-security过滤器链]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# JWT

## 来源中的使用方式

来源笔记将 JWT 作为 `RuoYi-Vue` 登录后的 Token 认证机制。登录接口接收用户名、密码、验证码和 UUID，调用登录服务生成 Token，并将 Token 放入 `AjaxResult`：

```java
@PostMapping("/login")
public AjaxResult login(@RequestBody LoginBody loginBody) {
    String token = loginService.login(
        loginBody.getUsername(),
        loginBody.getPassword(),
        loginBody.getCode(),
        loginBody.getUuid()
    );
    return AjaxResult.success().put(Constants.TOKEN, token);
}
```

请求处理过程中，`JwtAuthenticationTokenFilter` 被放置在 `UsernamePasswordAuthenticationFilter` 之前，用于处理认证 Token。

## 无状态策略

安全配置使用：

```java
.sessionManagement()
    .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
```

这表明该配置不依赖传统 HTTP Session 保存登录状态。无状态策略并不自动说明 Token 的过期、刷新、注销、存储和密钥管理方式，这些内容在来源中没有完整说明。

## 使用边界

这里记录的是若依笔记中的具体实现方式，不应将其概括为 JWT 标准的完整生命周期设计。部署时仍需核对 Token 签发、有效期、撤销和刷新策略。
