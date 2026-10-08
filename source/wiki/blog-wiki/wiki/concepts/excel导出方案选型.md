---
type: concept
title: Excel 导出方案选型
created: 2026-09-07
updated: 2026-09-07
tags: [Excel, POI, EasyExcel, Hutool, 文件导出]
related: [ruoyi-vue, hutool, 统一响应封装]
sources: ["_posts/后端开发/若依脚手架-学习.md"]
---

# Excel 导出方案选型

## 来源中的选择框架

来源按复杂度、数据量和开发效率对 Excel 工具进行初步区分：

| 工具 | 来源中的定位 |
|---|---|
| `POI` | 定制灵活，适合复杂操作 |
| `EasyExcel` | 面向较大数据量和性能要求较高的场景 |
| `Hutool` `ExcelUtil` | 面向数据量较小且强调开发效率的场景 |

岗位导出接口直接向 `HttpServletResponse` 写入文件，因此返回类型为 `void`，而不是 `AjaxResult`。

## 来源示例

```java
@PostMapping("/export")
public void export(HttpServletResponse response, SysPost post) {
    List<SysPost> list = postService.selectPostList(post);
    ExcelUtil<SysPost> util = new ExcelUtil<SysPost>(SysPost.class);
    util.exportExcel(response, list, "岗位数据");
}
```

字段上的 `@Excel` 注解描述列名、数值类型和状态值转换。

## 证据边界

来源没有给出基准测试，未记录数据量、并发数、文件大小、JVM 内存或流式写入方式。因此“POI 占用内存大、不适合高并发”只能作为该笔记的经验性判断，不能作为普遍性能定律。实际选型应通过目标数据规模和导出方式测试。
