---
type: entity
title: MyBatis Generator
created: 2026-09-07
updated: 2026-09-07
tags: [MyBatis Generator, MyBatis, 代码生成, Maven]
related: [ruoyi-vue, mybatis, maven, 代码生成器驱动crud, 数据库设计流程]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# MyBatis Generator

## 来源中的用途

来源使用 `MyBatis Generator` 根据 `customer` 表生成客户模块的持久层和领域代码，包括：

- `Customer.java`
- `CustomerMapper.java`
- `CustomerMapper.xml`

随后再补充 Service、Controller 和前端页面，形成基本 CRUD。

## 历史插件配置

```xml
<plugin>
    <groupId>org.mybatis.generator</groupId>
    <artifactId>mybatis-generator-maven-plugin</artifactId>
    <version>1.3.2</version>
    <configuration>
        <verbose>true</verbose>
        <overwrite>false</overwrite>
    </configuration>
    <dependencies>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>5.1.45</version>
        </dependency>
    </dependencies>
</plugin>
```

这是来源笔记中的历史版本示例。使用前应检查数据库驱动坐标、Java 版本、MySQL 版本、字符集和生成配置是否兼容。

## 与若依代码生成器的关系

来源还记录了若依在线代码生成器方案：导入数据库表，编辑生成配置，下载代码和菜单 SQL，再复制到前后端目录。该方案与直接使用 `MyBatis Generator` 的输入、生成范围和集成步骤不同，不能因为都能生成 CRUD 就视为同一个工具。
