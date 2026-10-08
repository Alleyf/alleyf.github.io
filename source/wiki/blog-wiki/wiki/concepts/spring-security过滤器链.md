---
type: concept
title: Spring Security 过滤器链
created: 2026-09-07
updated: 2026-09-07
tags: [Spring Security, 过滤器链, JWT, CORS]
related: [spring-security, jwt, jwt无状态认证, ruoyi-vue]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# Spring Security 过滤器链

## 来源中的配置

来源中的 `SecurityConfig` 在认证过滤器链中配置了匿名 URL、认证失败处理器、无状态 Session 策略、JWT 过滤器和 CORS 过滤器。

关键片段如下：

```java
httpSecurity
    .csrf().disable()
    .exceptionHandling()
    .authenticationEntryPoint(unauthorizedHandler)
    .and()
    .sessionManagement()
    .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
    .and()
    .authorizeRequests()
    .antMatchers("/login", "/register", "/captchaImage").permitAll()
    .anyRequest().authenticated();

httpSecurity.addFilterBefore(
    authenticationTokenFilter,
    UsernamePasswordAuthenticationFilter.class
);

httpSecurity.addFilterBefore(
    corsFilter,
    JwtAuthenticationTokenFilter.class
);
```

## 请求处理意义

- 匿名 URL 在认证之前被允许访问。
- 其他请求需要通过认证。
- JWT 过滤器在用户名密码过滤器之前处理 Token。
- CORS 过滤器处理跨域相关请求。
- `@PreAuthorize` 在方法调用层面进一步执行权限检查。

## 版本限制

来源使用 `WebSecurityConfigurerAdapter` 和链式 `HttpSecurity` 配置。不同 Spring Security 版本的配置入口和 API 可能不同，迁移时不能直接照搬代码。
