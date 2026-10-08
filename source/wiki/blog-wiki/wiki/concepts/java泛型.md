---
type: concept
title: Java 泛型
created: 2026-09-07
updated: 2026-09-07
tags: [Java, 泛型, 类型安全, PECS]
related: [java, 集合框架, lambda表达式, stream管道]
sources: ["_posts/后端开发/后端学习.md"]
---
# Java 泛型

Java 泛型通过类型参数为集合、类、接口和方法提供编译期类型约束，减少显式类型转换并提高类型安全性。

## 泛型不变性

泛型参数具有不变性：

```java
ArrayList<ADHero> heroes = new ArrayList<>();
// ArrayList<Hero> allHeroes = heroes; // 不能直接赋值
```

即使 `ADHero` 是 `Hero` 的子类，`ArrayList<ADHero>` 也不是 `ArrayList<Hero>` 的子类型。

## 通配符

- `? extends Hero`：生产者场景，可安全读取为 `Hero`；通常不能写入具体的 `Hero` 对象，因为实际容器可能是某个更具体的子类型容器；
- `? super Hero`：消费者场景，可以写入 `Hero` 及其子类；读取时通常只能安全视为 `Object`；
- `?`：无界通配符，表示未知类型。

这对应常用的 PECS 原则：Producer Extends，Consumer Super。

## 自定义泛型栈

```java
public class MyStack<T> {
    private final LinkedList<T> list = new LinkedList<>();
    public void push (T t) {
        list. addLast(t);
    }
    public void pull () {
        list. removeLast ();
    }
    public T peek () {
        return list. getLast ();
    }
}
```

文章主要从集合使用角度介绍泛型，未展开类型擦除、泛型数组和反射中的泛型信息。
