---
type: concept
title: Stream 管道
created: 2026-09-07
updated: 2026-09-07
tags: [Java, Stream, 集合, 函数式编程]
related: [java, lambda表达式, java泛型, 集合框架]
sources: ["_posts/后端开发/后端学习.md"]
---
# Stream 管道

Stream API 为集合数据提供声明式处理方式。一个典型管道由源、中间操作和结束操作组成。

```java
heros
        .stream ()
        .filter (h -> h.getHp () > 100 && h.getArmor () < 50)
        .forEach (h -> System. out. println (h.getName ()));
```

## 三个组成部分

- 源：集合、数组或其他可生成元素的数据结构；
- 中间操作：例如 `filter`，返回新的 Stream，并通常具有惰性；
- 结束操作：例如 `forEach`，触发实际遍历并产生结果或副作用。

## 使用注意

Stream 通常不可复用；结束操作执行后不能再次把同一个 Stream 当作新的管道使用。实际设计还需考虑顺序、短路操作、并行 Stream、异常传播和副作用。文章主要说明基本管道模型，未系统展开这些边界行为。
