---
type: concept
title: 代码生成器驱动 CRUD
created: 2026-09-07
updated: 2026-09-07
tags: [CRUD, 代码生成, MyBatis, RuoYi-Vue]
related: [ruoyi-vue, mybatis-generator, mybatis, 数据库设计流程, mvc分层]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# 代码生成器驱动 CRUD

## 基本流程

来源展示了以 `customer` 表为起点扩展业务模块的流程：

```text
设计并创建数据库表
  → 导入代码生成器
  → 配置字段、菜单和权限
  → 生成后端与前端代码
  → 导入菜单 SQL
  → 复制到项目目录
  → 重启前后端
  → 按业务补充逻辑
```

生成结果覆盖 Controller、Domain、Mapper、Service、Mapper XML、前端 API 和 Vue 页面。

## 两种方式

### 手写或复制扩展

先使用岗位模块作为模板，复制并修改 Service、Controller、前端页面，再补充客户查询逻辑和菜单。

### 代码生成器扩展

将 `customer` 表导入若依代码生成器，配置表注释、字段、菜单和权限，下载代码及 SQL 后接入项目。

`MyBatis Generator` 主要聚焦数据库映射代码，而若依在线代码生成器通常还涉及业务层、前端页面和菜单配置，两者的生成边界不同。

## 约束

生成代码只覆盖通用 CRUD 骨架。业务校验、并发唯一性、复杂查询、事务、审计和权限细节仍需人工设计与验证。
