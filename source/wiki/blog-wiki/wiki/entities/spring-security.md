---
type: entity
title: Spring Security
created: 2026-09-07
updated: 2026-09-07
tags: [Spring Security, Java, 认证, 授权, 安全]
related: [ruoyi-vue, jwt, rbac, 方法级鉴权与组件级鉴权, spring-security过滤器链, 控制反转与依赖注入]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# Spring Security

## 在 RuoYi-Vue 中的角色

来源笔记将 `Spring Security` 用作用户认证、请求鉴权和方法级权限控制的基础。典型配置包含：

- `UserDetailsService`：从数据库加载用户。
- `BCryptPasswordEncoder`：密码编码与校验。
- `AuthenticationManager`：认证管理。
- `JwtAuthenticationTokenFilter`：处理 Token。
- `SessionCreationPolicy.STATELESS`：采用无状态会话策略。
- `@PreAuthorize`：执行方法级权限检查。

## 用户认证流程

`UserDetailsServiceImpl` 查询 `SysUser`，然后依次检查用户是否存在、是否已删除、是否停用，并通过 `SysPasswordService` 校验用户状态和密码，最后创建包含用户信息与菜单权限的 `LoginUser`。

## 方法级鉴权

接口可以使用如下注解：

```java
@PreAuthorize("@ss.hasPermi('system:dict:list')")
@GetMapping("/list")
public TableDataInfo list(SysDictType dictType) {
    // ...
}
```

`@ss.hasPermi(...)` 调用权限服务检查当前登录用户是否拥有指定权限字符串。

## 版本限制

来源使用 `WebSecurityConfigurerAdapter` 和 `@EnableGlobalMethodSecurity`，这通常对应较早的 Spring Security 配置方式。较新版本可能使用不同的配置 API，因此不能将笔记中的配置代码直接复制到所有 Spring Security 版本。
