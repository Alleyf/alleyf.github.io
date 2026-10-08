---
type: concept
title: Lambda 表达式
created: 2026-09-07
updated: 2026-09-07
tags: [Java, Lambda, 函数式编程]
related: [java泛型, stream管道, java多线程]
sources: ["_posts/后端开发/后端学习.md"]
---
# Lambda 表达式

Lambda 表达式把一段行为作为参数传递，常用于实现函数式接口。它可以看作从普通方法、匿名类到简洁行为参数的逐步简化。

## 函数式接口

函数式接口只有一个抽象方法，可以使用 `@FunctionalInterface` 进行声明约束：

```java
@FunctionalInterface
public interface AD {
    public void adAttack();
}
```

## 方法引用与构造器引用

方法引用是 Lambda 的进一步简写形式，构造器引用则把对象创建行为作为函数值传递。它们要求目标类型能够提供相应的函数式接口上下文。

## 使用边界

Lambda 并不改变线程模型、异常传播或资源管理规则。将 Lambda 传给 Stream 操作时，还需要考虑操作的惰性执行、顺序和是否使用并行 Stream。
