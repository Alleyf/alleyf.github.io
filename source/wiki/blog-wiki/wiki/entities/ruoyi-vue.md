---
type: entity
title: RuoYi-Vue
created: 2026-09-07
updated: 2026-09-07
tags: [RuoYi-Vue, 若依, 开源脚手架, Java, Vue]
related: [spring-boot, vue, mybatis, maven, mysql, spring-security, jwt, 前后端分离, 数据字典, rbac, 代码生成器驱动crud, 开源项目阅读]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# RuoYi-Vue

## 定位

`RuoYi-Vue` 是一个用于管理后台开发的开源脚手架。来源笔记围绕其项目初始化、模块结构、岗位 CRUD、客户模块扩展、数据字典以及认证授权展开。

它采用前后端分离形态，后端以 Spring Boot 为基础，前端使用 Vue，持久层使用 MyBatis，项目构建依赖 Maven，数据库使用 MySQL。

## 初始化流程

来源记录的初始化流程包括：

1. 从 Gitee 下载源码。
2. 创建 `ry-vue` 数据库并导入 `ry_2021xxxx.sql`、`quartz.sql`。
3. 修改 `ruoyi-admin` 下的 `application-druid.yml`。
4. 启动 admin 应用。
5. 在前端目录执行 `npm install` 和 `npm run dev`。

这些步骤没有绑定具体 Git 提交，不能视为所有 RuoYi 发行版的固定流程。

## 项目能力

来源将系统管理等模块视为基本能力，将定时任务和代码生成器视为可选模块。典型扩展流程是先设计业务表，再通过手写复制或代码生成器生成后端、前端和菜单配置。

## 安全边界

若依示例同时使用后端 `@PreAuthorize` 和前端 `v-hasPermi`：

- `@PreAuthorize` 负责服务端接口访问控制。
- `v-hasPermi` 主要控制按钮等组件的显示。
- 隐藏前端按钮不能代替后端权限校验。

## 版本注意事项

来源同时出现 Vue 2 / Element UI 风格和 Vue 3 / Element Plus 风格代码，且没有记录源码版本。阅读或复现时应先确认目标分支，再核对目录、配置类、前端 API 和权限实现。
