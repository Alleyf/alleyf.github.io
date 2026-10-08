---
type: entity
title: Maven
created: 2026-09-07
updated: 2026-09-07
tags: [Maven, Java, 构建工具, 依赖管理]
related: [后端开发手册, 微服务工程结构, java, spring-boot]
sources: ["_posts/后端开发/后端开发手册.md"]
---
# Maven

## 定位

Maven 是 Java 项目的构建与依赖管理工具。在《后端开发手册》中，它承担项目目录约定、模块聚合、依赖版本管理、仓库配置和构建打包等职责。

## 文档中的使用规范

文档将项目分为两类：

- 公共组件：通常是提供特定能力的 Java 库，采用 Maven 普通项目；
- 服务组件：通常是可独立部署、运行和维护的程序包，采用 Maven 聚合项目，并在聚合项目下创建多个模块。

服务组件示例坐标为：

```xml
<groupId>com.company.server</groupId>
<artifactId>data-warehouse-face</artifactId>
<version>1.0.0</version>
```

该坐标中的 `com.company.server` 是原文所在团队的示例约定。通用原则是让 `groupId`、`artifactId` 和 `version` 能稳定表达组织、项目和版本信息。

## 微服务项目中的 `pom.xml`

主项目 `pom.xml` 的建议职责包括：

1. 在 `properties` 中统一维护全部依赖版本；
2. 在 `dependencyManagement` 中导入 `spring-cloud-dependencies`、`spring-boot-dependencies` 和 `spring-cloud-alibaba-dependencies`；
3. 将依赖导入声明为 `type=pom`、`scope=import`；
4. 按需配置 `repositories` 和 `pluginRepositories`；
5. 在 `build` 中配置打包插件。

这种安排将版本和构建策略集中到主项目，业务模块只声明自身需要的依赖，有助于保持多模块工程的一致性。其完整工程上下文见 [[微服务工程结构]]。