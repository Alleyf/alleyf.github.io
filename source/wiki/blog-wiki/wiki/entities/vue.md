---
type: entity
title: Vue
created: 2026-09-07
updated: 2026-09-07
tags: [Vue, 前端, 前后端分离, Element UI, Element Plus]
related: [ruoyi-vue, 前后端分离, 数据字典, 方法级鉴权与组件级鉴权, 接口调试]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# Vue

## 在来源中的角色

`Vue` 是 `RuoYi-Vue` 前端页面和接口调用的基础。来源展示了岗位列表、岗位表单、删除按钮、Excel 导出和数据字典下拉框等页面功能。

前端通过 API 向 Spring Boot 后端发起请求，接收 JSON 数据后进行渲染，构成 [[前后端分离]] 架构中的页面端。

## 版本混用迹象

来源同时出现以下写法：

- `vue.config.js`、`slot="footer"` 和 `:visible.sync`，更接近 Vue 2 / Element UI 风格。
- `app.config.globalProperties`、`getCurrentInstance`、`v-model:showSearch` 和 `ElementPlus`，更接近 Vue 3 / Element Plus 风格。

由于原文没有记录分支或提交，不能据此断定这些代码属于同一个前端版本。复现时应先确定目标项目版本。

## 权限指令

前端通过 `v-hasPermi` 根据登录用户权限数组控制按钮显示。这种控制主要改善界面体验，不能代替后端接口权限校验。
