---
type: concept
title: RBAC
created: 2026-09-07
updated: 2026-09-07
tags: [RBAC, 访问控制, 角色, 权限]
related: [ruoyi-vue, spring-security, jwt, 方法级鉴权与组件级鉴权]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# RBAC

## 来源中的权限关系

来源将若依权限关系表示为：

```text
用户 → 角色 → 菜单 → 权限
```

用户登录后，前端从后端获取用户信息和权限字符串数组。后端则在请求处理时根据当前登录用户的权限集合判断是否允许访问。

## 后端实现示例

```java
@Service("ss")
public class PermissionService
{
    public boolean hasPermi(String permission)
    {
        if (StringUtils.isEmpty(permission)) {
            return false;
        }

        LoginUser loginUser = SecurityUtils.getLoginUser();

        if (StringUtils.isNull(loginUser)
            || CollectionUtils.isEmpty(loginUser.getPermissions())) {
            return false;
        }

        PermissionContextHolder.setContext(permission);
        return hasPermissions(loginUser.getPermissions(), permission);
    }

    private boolean hasPermissions(
        Set<String> permissions,
        String permission)
    {
        return permissions.contains(Constants.ALL_PERMISSION)
            || permissions.contains(StringUtils.trim(permission));
    }
}
```

若依的具体菜单、角色和权限表结构属于实现细节。该页面记录的是来源中的实现方式，不等同于所有 RBAC 系统的唯一模型。
