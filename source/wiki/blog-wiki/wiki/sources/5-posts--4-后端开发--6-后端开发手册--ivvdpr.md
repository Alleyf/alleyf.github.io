---
type: source
title: 后端开发手册
authors: [fcs]
year: 2023
url: ""
venue: 个人博客
created: 2026-09-07
updated: 2026-09-07
tags: [后端开发, Spring Boot, Java, Maven, 数据库设计, 微服务, 工程规范]
related: [数据库设计流程, er图, 数据库范式, 微服务工程结构, pojo-entity-model-vo-dto-domain, 接口调试, maven]
sources: ["_posts/后端开发/后端开发手册.md"]
---
# 后端开发手册

## 来源概览

《后端开发手册》是 fcs 于 2023 年整理的个人后端开发经验手册，内容覆盖 Spring 应用程序编码与命名规范、Maven 项目结构、数据库设计、微服务工程结构以及 IntelliJ IDEA 断点调试。文档中的公司仓库地址、包名和构建产物命名属于特定团队的实践约定，不应直接视为通用标准。

本文最具复用价值的内容集中在三部分：

- 以 E-R 图、关系模式转换和范式规范化为核心的数据库设计流程；
- POJO、Entity、Model、VO、DTO、Domain 的对象职责区分；
- 由 `xxx-common`、`xxx-api`、`xxx-service` 和 `gateway` 组成的微服务工程结构。

## Spring 项目规范

文档认为编码规范可以提高团队协作效率、降低维护成本、改善可读性并培养严谨的编码习惯。示例包结构包括：

- `config`：配置类；
- `startup`：服务启动相关类；
- `client`：客户端实现；
- `common`：公共类、常量和组件；
- `entity`：数据库实体类；
- `model`：参数模型和数据传输模型；
- `control`：控制层接口；
- `service`：服务层；
- `dao`：数据库访问层。

开发环境约定为 JDK8+、IntelliJ IDEA 2017、Maven 3.x 和 Git / TortoiseGit。命名约定为包名全部小写，类、接口、枚举和记录类型使用首字母大写的驼峰命名，方法、属性和局部变量使用驼峰命名，常量及记录类型属性使用大写字母和下划线。

## Maven 项目与仓库规范

公共组件被定义为提供特定问题处理能力的 Java 库，服务组件被定义为可以独立部署、运行和维护的服务程序包。原文给出的坐标示例如下：

```xml
<groupId>com.company.library</groupId>
<artifactId>name</artifactId>
<version>x.y.z</version>
```

服务组件示例：

```xml
<groupId>com.company.server</groupId>
<artifactId>data-warehouse-face</artifactId>
<version>1.0.0</version>
```

服务组件通常是 Maven 聚合项目，聚合项目下包含多个 Maven 模块。源码目录遵循 Maven 约定目录格式：

```text
src/main/
├── assembly       # 打包定义目录
├── java           # Java 源码目录
├── resources      # 资源目录
├── docs           # 文档目录
│   ├── db         # 数据库脚本归档
│   └── data       # 内部依赖数据归档
└── bin             # 脚本目录
```

原文将公共组件和服务组件分为两类仓库，并使用 `com.company.library` 与 `com.company.server` 作为固定 `groupId`。这些值带有公司内部定制属性，通用的可迁移经验是区分库组件与可部署服务，并为项目、模块和版本建立一致的 Maven 坐标。

## 对象模型分层

原文对 POJO、Entity、Model、VO、DTO 和 Domain 的对照如下：

| 特性 | POJO | Entity | Model | VO | DTO | Domain |
|---|---|---|---|---|---|---|
| 作用 | 表示数据 | 表示数据库中的表 | 表示业务数据 | 传输数据 | 传输数据 | 业务领域中的对象 |
| 特性 | 没有特殊的注解或功能 | 具有对应表中的所有字段，具有默认的构造方法和 getter/setter 方法，具有 equals()、hashCode() 和 toString() 方法 | 具有 Entity 的所有特性，可以包含业务逻辑 | 只包含业务数据，不包含业务逻辑 | 与 VO 类似，只包含业务数据，不包含业务逻辑 | 可以是 Entity、Model、VO 或 DTO 的组合，可以包含业务逻辑 |
| 使用场景 | 用于表示数据，例如用户、商品等 | 用于表示数据库中的表，通常用于持久化数据 | 用于表示业务数据，例如用户、商品等 | 用于传输数据，例如用于前端与后端的通信 | 用于传输数据，例如用于前端与后端的通信 | 用于表示业务领域中的对象，例如订单、商品等 |

需要注意的是，原文同时将 Model 描述为面向 View 层的展示对象，以及面向 service 层的业务数据封装对象；VO 也同时使用了 View Object 和 Value Object 两种解释。实现层中 VO 与 DTO 的字段可能高度重合，但设计层面仍可按照展示层需要显示的数据与服务层需要接收、返回的数据进行区分。详见 [[pojo-entity-model-vo-dto-domain]]。

## 数据库设计

原文提出三步数据库设计流程：

1. 根据业务逻辑绘制 E-R 图，识别实体及其一对一、一对多和多对多关系；
2. 将 E-R 图转换为关系模式，确定实体表、关联表、主键和外键；
3. 按第一、第二、第三范式规范化表结构，必要时拆分字段、拆表或增加主键。

一对多关系中，“多”的一方通常包含“一”的一方的主键及交叉属性；多对多关系通常需要两张实体表和一张包含双方主键及交叉属性的关联表。外键通常用于一对一和一对多关系：一对一关系中外键可以放在任意一方，一对多关系中外键放在“多”的一方。详见 [[数据库设计流程]]、[[er图]] 和 [[数据库范式]]。

## 微服务工程结构

原文建议微服务项目由主项目统一管理依赖，并按职责拆分模块：

```text
主项目
├── gateway                    # 统一配置网关
├── 业务子项目
│   ├── xxx-api                # RPC / Feign 接口和数据传输对象
│   └── xxx-service            # 实际业务功能
└── xxx-common                 # 全局公共组件和配置
```

主项目的 `pom.xml` 需要在 `properties` 中统一依赖版本，在 `dependencyManagement` 中导入 Spring Cloud、Spring Boot 和 Spring Cloud Alibaba 的依赖，并根据实际环境配置私有 Maven 仓库和打包插件。业务模块只在需要被其他业务调用时额外抽取 `xxx-api` 模块。

`xxx-common` 可集中放置以下公共能力：

```text
util          # 工具组件
enums         # 枚举
constant      # 全局常量
json          # JSON 序列化和反序列化配置
config        # 接口文档、安全、跨域等配置
annotation    # 公共注解
aspect        # 公共切面
exception     # 公共异常和全局异常处理
filter        # 公共过滤器
interceptor   # 公共拦截器
wrapper       # 公共装饰器
domain        # 公共业务和视图类
```

`xxx-api` 主要包含 `domain`、`model/dto` 和 `service` 等跨服务调用所需的对象与接口；`xxx-service` 主要包含 `controller`、`mapper`、`service`、`domain/entity`、`domain/vo`、`manager` 以及业务侧的配置、异常、拦截器和工具类。详见 [[微服务工程结构]]。

## 代码控制与构建

文档建议每日开始工作时拉取代码，提交前再次拉取；提交前应确保代码构建成功、提交完整并忽略 `target`、`logs`、`.idea`、`*.iml` 和 `dist` 等临时文件。提交注释使用中文，并可使用以下前缀：

```text
[创建]
[新增]
[修改]
[删除]
[修复-number]
```

公共组件构建应输出组件包和源码包，并发布到私有仓库；服务组件构建产物示例为：

```text
{组件名称}-{版本号}-bin.zip
```

## 代码调试

原文列举了 IntelliJ IDEA 中的五类断点：

- 行断点：在指定代码行暂停；
- 详细断点（源断点）：在行断点基础上查看当前类、方法签名等详细信息；
- 方法断点：用于观察接口到实现类的方法调用；
- 异常断点：在指定异常出现时全局暂停；
- 字段断点：监控字段的读取和写入变化。

详见 [[接口调试]]。

## 参考来源

- [SpringBoot编码规范和命名规则 - Judy_Zhu - 博客园](https://www.cnblogs.com/zero-legend/p/14057772.html)
- [一个案例教你“走通”设计数据库的三个流程 - 哔哩哔哩](https://www.bilibili.com/video/BV1w44y1576p/?share_source=copy_web&vd_source=a003372ca81f3829d1ca954d2bb4ebf6)
- [深入了解数据库设计的三范式](https://baijiahao.baidu.com/s?id=1780708461518887980&wfr=spider&for=pc)
- [数据库三大范式包含哪些 - Worktile社区](https://worktile.com/kb/ask/30501.html)