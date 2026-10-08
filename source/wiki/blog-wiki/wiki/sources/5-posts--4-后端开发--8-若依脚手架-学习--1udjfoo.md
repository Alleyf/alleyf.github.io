---
type: source
title: 若依脚手架学习
authors: [fcs]
year: 2023
url: ""
venue: "个人学习笔记"
created: 2026-09-07
updated: 2026-09-07
tags: [RuoYi-Vue, Java, Spring Boot, Vue, MyBatis, Spring Security, 后端开发]
related: [ruoyi-vue, spring-security, jwt, mybatis-generator, 前后端分离, 统一响应封装, 数据字典, rbac, 方法级鉴权与组件级鉴权, 代码生成器驱动crud, excel导出方案选型, 开源项目阅读, mvc分层, 接口调试]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# 若依脚手架学习

## 来源概况

本文是关于 `RuoYi-Vue` 初始化、项目结构、岗位 CRUD、客户模块扩展、数据字典以及认证授权的个人实践笔记。原文发布日期为 2023-12-04，核心技术栈包括 Spring Boot、Vue、MyBatis、Maven、MySQL、Spring Security 和 JWT。

本文属于实践记录，不是 `RuoYi-Vue` 官方架构文档。文中的目录、配置类、前端语法和依赖版本可能对应特定分支或历史版本，阅读时应结合具体源码提交进行核对。

## 项目初始化

后端初始化步骤如下：

1. 从 Gitee 下载 `RuoYi-Vue`。
2. 创建默认的 `ry-vue` 数据库。
3. 导入 `ry_2021xxxx.sql` 和 `quartz.sql`。
4. 修改 `ruoyi-admin` 模块下 `application-druid.yml` 中的数据库配置。
5. 启动 admin 应用。

前端初始化步骤如下：

```sh
cd ruoyi-ui
npm install
npm install --registry=https://registry.npmmirror.com
npm run dev
```

页面端口可以在 `vue.config.js` 中调整。上述步骤没有记录源码版本、操作系统、完整依赖版本或可重复的构建结果，因此只能作为该笔记所对应环境的初始化参考。

## 模块与资源结构

原文将前四个模块视为基本模块，将定时任务和代码生成器视为可选模块。通过 Maven 执行 `package` 后，可以在 `ruoyi-admin/target` 下得到可部署的 JAR 包。

`ruoyi-admin/resources` 的目录结构如下：

```text
│  application-druid.yml
│  application.yml
│  banner.txt
│  logback-spring.xml
│
├─i18n
│      messages.properties
│      messages_en.properties
│
├─META-INF
│      spring-devtools.properties
│
├─mybatis
│      mybatis-config.xml
│
└─upload
    └─avatar
        └─2023
            └─12
                └─04
                    wallhaven-1pol63_20231204211235A001.png
```

原文的解释是：

- `application-druid.yml`：数据库配置、Druid 连接池和监控配置。
- `application.yml`：后台应用配置。
- `banner.txt`：程序启动横幅。
- `logback-spring.xml`：日志配置文件，原文认为改名后可以读取 Spring Boot 配置参数。
- `i18n`：国际化资源。
- `spring-devtools.properties`：热启动配置。
- `mybatis-config.xml`：MyBatis 配置。
- `upload/**`：文件上传目录。

`logback.xml` 与 `logback-spring.xml` 的加载顺序说明依赖具体 Spring Boot 与 Logback 集成版本，不应脱离版本背景推广为固定规则。

## 统一响应类型

原文将后端返回结果分为分页列表、文件导出或下载、普通增删改查三类：

- `TableDataInfo`：分页列表。
- `void`：导出或下载等直接写入 HTTP 响应的操作。
- `AjaxResult`：普通增删改查。

原文正文中曾将 `TableDataInfo` 拼写为 `TableDatalnfo`，代码中的正确类名是 `TableDataInfo`。

```java
public class TableDataInfo implements Serializable
{
    private static final long serialVersionUID = 1L;
    /** 总记录数 */
    private long total;
    /** 列表数据 */
    private List<?> rows;
    /** 消息状态码 */
    private int code;
    /** 消息内容 */
    private String msg;
}
```

```java
public class AjaxResult extends HashMap<String, Object>
{
    private static final long serialVersionUID = 1L;
    /** 状态码 */
    public static final String CODE_TAG = "code";
    /** 返回内容 */
    public static final String MSG_TAG = "msg";
    /** 数据对象 */
    public static final String DATA_TAG = "data";
}
```

字段默认值、错误码和序列化行为仍应以目标 `RuoYi-Vue` 版本中的实际实现为准。

## 岗位 CRUD 请求链路

岗位模块体现了典型的前后端调用链：

```text
浏览器页面
  → Vue 页面发起请求
  → Controller 接收请求
  → Service 处理业务
  → Mapper / 数据库
  → JSON 响应
  → 前端渲染结果
```

新增和修改接口示例如下：

```java
/** 新增岗位 */
@PreAuthorize("@ss.hasPermi('system:post:add')")
@Log(title = "岗位管理", businessType = BusinessType.INSERT)
@PostMapping
public AjaxResult add(@Validated @RequestBody SysPost post) {
    if (!postService.checkPostNameUnique(post)) {
        return error("新增岗位'" + post.getPostName() + "'失败，岗位名称已存在");
    } else if (!postService.checkPostCodeUnique(post)) {
        return error("新增岗位'" + post.getPostName() + "'失败，岗位编码已存在");
    }
    post.setCreateBy(getUsername());
    return toAjax(postService.insertPost(post));
}

/** 修改岗位 */
@PreAuthorize("@ss.hasPermi('system:post:edit')")
@Log(title = "岗位管理", businessType = BusinessType.UPDATE)
@PutMapping
public AjaxResult edit(@Validated @RequestBody SysPost post) {
    if (!postService.checkPostNameUnique(post)) {
        return error("修改岗位'" + post.getPostName() + "'失败，岗位名称已存在");
    } else if (!postService.checkPostCodeUnique(post)) {
        return error("修改岗位'" + post.getPostName() + "'失败，岗位编码已存在");
    }
    post.setUpdateBy(getUsername());
    return toAjax(postService.updatePost(post));
}
```

删除接口如下：

```java
/** 删除岗位 */
@PreAuthorize("@ss.hasPermi('system:post:remove')")
@Log(title = "岗位管理", businessType = BusinessType.DELETE)
@DeleteMapping("/{postIds}")
public AjaxResult remove(@PathVariable Long[] postIds) {
    return toAjax(postService.deletePostByIds(postIds));
}
```

原文将 JSON 请求体与 `@RequestBody`、表单编码参数与 `@RequestParam` 进行对应。这是入门级简化规则；实际 Spring MVC 中，单个查询参数常使用 `@RequestParam`，复杂表单对象也可能通过 `@ModelAttribute` 或对象绑定完成。

## Excel 导出

岗位导出接口如下：

```java
/** 导出岗位列表 */
@Log(title = "岗位管理", businessType = BusinessType.EXPORT)
@PreAuthorize("@ss.hasPermi('system:post:export')")
@PostMapping("/export")
public void export(HttpServletResponse response, SysPost post) {
    List<SysPost> list = postService.selectPostList(post);
    ExcelUtil<SysPost> util = new ExcelUtil<SysPost>(SysPost.class);
    util.exportExcel(response, list, "岗位数据");
}
```

实体字段通过注解描述导出列：

```java
public class SysPost extends BaseEntity
{
    private static final long serialVersionUID = 1L;

    @Excel(name = "岗位序号", cellType = ColumnType.NUMERIC)
    private Long postId;

    @Excel(name = "岗位编码")
    private String postCode;

    @Excel(name = "岗位名称")
    private String postName;

    @Excel(name = "岗位排序")
    private Integer postSort;

    @Excel(name = "状态", readConverterExp = "0=正常,1=停用")
    private String status;
}
```

原文的选型建议是：

- `POI`：定制灵活，适合复杂操作。
- `EasyExcel`：适合数据量较大且对性能有要求的场景。
- `Hutool` 的 `ExcelUtil`：适合数据量较小、强调开发效率的场景。

这些判断没有提供数据量、文件大小、JVM 堆大小、并发数、导出耗时或峰值内存等实测数据，不能将“POI 不适合高并发”视为脱离实现方式的普遍结论。

## 客户 CRUD 扩展

原文使用以下 DDL 创建客户表：

```sql
CREATE TABLE customer(
`id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT 'id',
`name` varchar(255) NOT NULL COMMENT '名称',
`phone` varchar(255) DEFAULT NULL COMMENT '手机号',
`age` int(11) DEFAULT NULL COMMENT '年龄',
PRIMARY KEY (`id`)
)ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='客户表';
SET FOREIGN_KEY_CHECKS = 1;
```

通过 `MyBatis Generator` 生成代码时使用的 Maven 插件配置如下：

```xml
<build>
    <plugins>
        <!--MyBatis的generator插件-->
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
    </plugins>
</build>
```

生成结果包括：

```text
main
├── java
│   └── com
│       └── ruoyi
│           └── system
│               ├── controller
│               │   └── CustomerController.java
│               ├── domain
│               │   └── Customer.java
│               ├── mapper
│               │   └── CustomerMapper.java
│               └── service
│                   ├── ICustomerService.java
│                   └── impl
│                       └── CustomerServiceImpl.java
└── resources
    └── mapper
        └── system
            └── CustomerMapper.xml

vue
├── api
│   └── system
│       └── customer.js
└── views
    └── system
        └── customer
            └── index.vue
```

另一种扩展方式是将 `customer` 表导入若依代码生成器，编辑生成配置，下载后端、前端代码和菜单 SQL，再复制到对应目录并重启前后端程序。

上述示例中的 `mybatis-generator-maven-plugin:1.3.2` 和 `mysql-connector-java:5.1.45` 属于历史版本示例。`bigint(20)`、`int(11)` 的显示宽度不等同于存储范围，`utf8` 也不等同于完整的 `utf8mb4` 字符集；实际项目应根据目标 MySQL 和 Java 版本重新检查兼容性、索引、唯一约束、字段长度及审计字段。

## 数据字典

若依通过两张表维护常用键值对：

- `sys_dict_type`：字典类型表。
- `sys_dict_data`：字典数据表。

相比将下拉框选项硬编码在页面中，或为每个下拉框单独创建业务表，两表模型可以集中维护常用状态和选项，并由前端动态读取。

前端字典读取逻辑如下：

```js
export function useDict(...args) {
    const res = ref({});
    return (() => {
        args.forEach((dictType, index) => {
            res.value[dictType] = [];
            const dicts = useDictStore().getDict(dictType);
            if (dicts) {
                res.value[dictType] = dicts;
            } else {
                getDicts(dictType).then(resp => {
                    res.value[dictType] = resp.data.map(p => ({
                        label: p.dictLabel,
                        value: p.dictValue,
                        elTagType: p.listClass,
                        elTagClass: p.cssClass
                    }));
                    useDictStore().setDict(dictType, res.value[dictType]);
                });
            }
        });
        return toRefs(res.value);
    })();
}
```

组件中可以按字典类型读取并渲染选项：

```js
const { proxy } = getCurrentInstance();
const { sys_normal_disable } = proxy.useDict("sys_normal_disable");
```

```vue
<el-form-item label="状态" prop="status">
  <el-select v-model="queryParams.status" clearable placeholder="岗位状态">
    <el-option
      v-for="dict in sys_normal_disable"
      :key="dict.value"
      :label="dict.label"
      :value="dict.value"
    />
  </el-select>
</el-form-item>
```

原文展示了前端 Store 缓存字典的做法，但没有给出后端查询接口、缓存失效策略和多实例部署下的一致性行为。

## 认证与授权

登录接口返回 Token：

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

`UserDetailsServiceImpl` 从数据库读取用户，检查用户是否存在、是否删除或停用，校验密码并加载权限：

```java
@Service
public class UserDetailsServiceImpl implements UserDetailsService
{
    @Autowired
    private ISysUserService userService;

    @Autowired
    private SysPasswordService passwordService;

    @Autowired
    private SysPermissionService permissionService;

    @Override
    public UserDetails loadUserByUsername(String username)
        throws UsernameNotFoundException
    {
        SysUser user = userService.selectUserByUserName(username);

        if (StringUtils.isNull(user)) {
            throw new ServiceException(MessageUtils.message("user.not.exists"));
        } else if (UserStatus.DELETED.getCode().equals(user.getDelFlag())) {
            throw new ServiceException(MessageUtils.message("user.password.delete"));
        } else if (UserStatus.DISABLE.getCode().equals(user.getStatus())) {
            throw new ServiceException(MessageUtils.message("user.blocked"));
        }

        passwordService.validate(user);
        return createLoginUser(user);
    }

    public UserDetails createLoginUser(SysUser user)
    {
        return new LoginUser(
            user.getUserId(),
            user.getDeptId(),
            user,
            permissionService.getMenuPermission(user)
        );
    }
}
```

安全配置的关键策略包括：

```java
.csrf().disable()
.sessionManagement()
    .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
```

JWT 过滤器被加入 `UsernamePasswordAuthenticationFilter` 之前：

```java
httpSecurity.addFilterBefore(
    authenticationTokenFilter,
    UsernamePasswordAuthenticationFilter.class
);
```

原文描述的授权关系为：

```text
用户 → 角色 → 菜单 → 权限
```

后端方法级鉴权示例：

```java
@PreAuthorize("@ss.hasPermi('system:dict:list')")
@GetMapping("/list")
public TableDataInfo list(SysDictType dictType)
{
    startPage();
    List<SysDictType> list = dictTypeService.selectDictTypeList(dictType);
    return getDataTable(list);
}
```

前端通过 `v-hasPermi` 控制按钮显示：

```vue
<el-button
    v-hasPermi="['system:post:add']"
    @click="handleAdd"
>
    新增
</el-button>
```

前端指令隐藏无权限的 DOM 元素，主要用于界面体验；真正的接口安全边界仍然是后端方法级鉴权和服务端权限检查，不能仅依赖隐藏按钮防止用户直接构造 HTTP 请求。

## 版本与待核验事项

原文同时出现 `vue.config.js`、`slot="footer"`、`app.config.globalProperties`、`getCurrentInstance`、`ElementPlus` 和 `v-model:showSearch` 等不同代际的前端写法，可能混合了 Vue 2 + Element UI 与 Vue 3 + Element Plus 的示例。

此外，`RuoYi-Vue`、`RuoYi-Vue-Plus` 及不同分支的模块结构、权限实现、代码生成器和 Spring Security 配置可能不同。以下内容需要结合源码版本进一步核验：

- 笔记对应的 `RuoYi-Vue` Git 提交或分支。
- 前端示例究竟对应 Vue 2 还是 Vue 3。
- 若依在线代码生成器与 `MyBatis Generator` 是否在同一项目中同时使用。
- `sys_dict_type` 与 `sys_dict_data` 的完整字段、索引和唯一约束。
- JWT 的签发、过期、刷新、注销、存储方式和密钥配置。
- `AjaxResult` 的实际状态码及错误响应格式。

## 关联页面

本文可与 [[ruoyi-vue]]、[[spring-security]]、[[jwt]]、[[mybatis-generator]]、[[前后端分离]]、[[统一响应封装]]、[[数据字典]]、[[rbac]]、[[方法级鉴权与组件级鉴权]]、[[代码生成器驱动crud]] 和 [[excel导出方案选型]] 联读，也可作为 [[开源项目阅读]]、[[mvc分层]] 与 [[接口调试]] 的实际案例。
