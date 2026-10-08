---
type: source
title: Source: _posts/后端开发/后端学习.md
authors: [fcs]
year: 2026
url: ""
venue: "How2J 学习笔记"
created: 2026-09-07
updated: 2026-09-07
tags: [Java, 后端开发, 学习笔记, How2J]
related: [java, java泛型, lambda表达式, stream管道, socket编程, java多线程, jdbc, java反射, java注解, 可重复注解, hutool]
sources: ["_posts/后端开发/后端学习.md"]
---
# 后端学习

## 内容范围

本文是基于 How2J 教程整理的 Java 后端学习笔记，覆盖 Java 基础、Java 中级和 Java 高级三个部分。全文已完成摄取，内容包括：

- Java 类型、变量、类、对象、继承、多态、接口、抽象类、内部类和常用 API；
- 异常处理、I/O 流、序列化、字符编码和集合框架；
- 泛型、Lambda 表达式、Stream、Socket 网络编程和多线程；
- JDBC、事务、ORM、DAO、数据库连接池；
- 反射、注解、元注解、可重复注解和注解分类；
- Hutool 工具类库及 How2J 参考资料。

本文不包含 MySQL、Redis 或 Linux 的系统性学习内容；这些主题由 Wiki 中的其他来源页面承担。

## Java 基础

笔记讨论了变量与类型提升、命名规则、`final`、数组、包、访问修饰符、`static`、单例模式、枚举、继承、对象转型、方法重写与隐藏、多态、`super`、`Object`、抽象类、接口、内部类、UML、封装类、自动装箱与拆箱、字符串和日期 API。

需要特别注意：

- 整数二元运算中，有 `long` 时结果提升为 `long`，否则通常提升为 `int`；
- 浮点运算中，有 `double` 时结果为 `double`，两个操作数均为 `float` 时结果为 `float`；
- 静态方法按引用类型在编译期确定调用目标，不表现出实例方法意义上的多态；
- `nextInt()` 后直接调用 `nextLine()` 可能先读到剩余的换行符；
- `==` 比较对象引用，`equals` 通常用于比较对象内容；
- 匿名类使用外部局部变量时，该变量必须是 `final` 或 effectively final。

## 异常、I/O 与编码

异常分为 Checked Exception、RuntimeException 和 Error。Checked Exception 必须捕获或继续声明抛出；运行时异常通常不要求显式捕获；Error 表示更严重的系统级问题。

I/O 部分介绍了字节流、字符流、缓存流、数据流和对象流。对象序列化要求对象实现 `Serializable`，可以通过 `serialVersionUID` 标识序列化版本。JDK 7 起，可以使用 try-with-resources 自动关闭实现 `AutoCloseable` 的资源。

字符编码部分涉及 ASCII、`ISO-8859-1`、GB2312、GBK、BIG5、Unicode 和 UTF-8。编码转换时必须明确字节序列所使用的字符集，不能仅依赖平台默认值。

## 集合、泛型与函数式 API

集合部分覆盖 `List`、`Set`、`Map`、`Queue`、`Deque`、`ArrayList`、`LinkedList`、`HashMap`、`HashSet`、`LinkedHashSet`、`TreeSet`、`Hashtable` 和 `Collections`。

`HashMap` 的键唯一而值可以重复；哈希值用于定位桶，发生冲突时再通过 `equals` 比较具体键。`HashSet` 基于 Map 实现，将元素作为键并使用内部占位值。

`Comparator` 表示外部比较策略，`Comparable` 表示类型自身的自然排序规则。比较实现必须遵守比较器契约：相等元素应返回 `0`，并保持自反性、对称性和传递性。

泛型具有不变性，`ArrayList<ADHero>` 不能直接赋值给 `ArrayList<Hero>`。`? extends Hero` 适合从容器中安全读取为 `Hero`；`? super Hero` 适合写入 `Hero` 及其子类，但读取结果通常只能安全视为 `Object`。

Stream 管道由数据源、中间操作和结束操作组成。中间操作通常是惰性的，结束操作触发实际遍历。

## 网络与并发

Socket 部分介绍 `InetAddress`、`Socket` 和 `ServerSocket`。连接建立后，双方通过输入流和输出流进行通信；双向聊天通常需要将发送和接收任务分配给不同线程。

多线程部分介绍 `Thread`、`Runnable`、线程生命周期方法、`synchronized`、`Lock`、线程池和 `AtomicInteger`。调用 `start()` 才会创建并启动新线程，直接调用 `run()` 只是普通方法调用。`i++` 包含读取、计算和写回多个步骤，不是原子操作；`AtomicInteger` 可用于提供原子更新。

原文 Socket 示例只接受一个连接，未完整处理多客户端管理、断开连接、超时、线程退出和资源释放，因此只能作为基础演示。

## JDBC 与数据库访问

JDBC 部分涵盖 `Connection`、`Statement`、`PreparedStatement`、`ResultSet` 和 `DatabaseMetaData`，包括 CRUD、自增主键、元数据、事务、ORM、DAO 和数据库连接池。

推荐使用 `PreparedStatement` 参数绑定，而不是拼接 SQL 字符串：

```java
JDBCConfig config = DBUtil.class.getAnnotation(JDBCConfig.class);
String ip = config.ip();
int port = config.port();
String database = config.database();
String encoding = config.encoding();
String loginName = config.loginName();
String password = config.password();
String url = String.format("jdbc:mysql://%s:%d/%s?characterEncoding=%s", ip, port, database, encoding);
return DriverManager.getConnection(url, loginName, password);
```

事务示例表达了关闭自动提交、显式 `commit()` 的基本目标，但异常分支还应显式执行 `rollback()`，并在清理阶段恢复连接状态。示例中的数据库密码仅适合教学演示，不应直接用于生产配置。`com.mysql.jdbc.Driver` 是旧版驱动类名，现代 Connector/J 通常使用 `com.mysql.cj.jdbc.Driver`，实际使用时应以依赖版本为准。

## 反射与注解

反射通过 `Class`、`Constructor`、`Field` 和 `Method` 在运行时获取类信息、创建对象、访问字段和调用方法。注解由 `@Target`、`@Retention`、`@Inherited`、`@Documented` 和 `@Repeatable` 等元注解描述其行为。

`RUNTIME` 保留策略使程序可以在运行期通过反射读取注解，从而形成注解驱动配置和框架扩展的基础。`@Inherited` 只对类级注解的继承有效，不会使字段、方法或接口上的注解自动继承。

## 可重复注解示例

```java
package annotation;
import static java.lang.annotation.ElementType.METHOD;
import java.lang.annotation.Repeatable;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
public class FindFiles {
    @Target( METHOD)
    @Retention( RetentionPolicy.RUNTIME )
    public @interface FileTypes {
        FileType[] value();
    }
    @Target(  METHOD )
    @Retention( RetentionPolicy.RUNTIME )
    @Repeatable( FileTypes.class )
    public @interface FileType {
        String value();
    };
    @FileType( ".java" )
    @FileType( ".html" )
    @FileType( ".css" )
    @FileType( ".js" )
    public void work(){
        try {
            FileType[] fileTypes= this.getClass().getMethod("work").getAnnotationsByType(FileType.class);
            System.out.println("将从如下后缀名的文件中查找文件内容");
            for (FileType fileType : fileTypes) {
                System.out.println(fileType.value());
            }
            System.out.println("查找过程略。。。");
        } catch (NoSuchMethodException | SecurityException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
    }
    public static void main(String[] args) {
        new FindFiles().work();
    }
}
```

`@Repeatable(FileTypes.class)` 指定容器注解，容器必须提供 `FileType[] value()` 方法。运行期使用 `getAnnotationsByType(FileType.class)` 可以直接读取多个 `FileType` 实例。

## Hutool

文章列举了 Hutool 的日期与字符串转换、文件操作、转码、随机数、压缩解压、编码解码、CSV、缓存、加密解密、定时任务、邮件、二维码、FTP 和图形验证码等能力。原文将 CSV 写作 “CVS”，这里按实际工具能力记为 CSV。

## 已知局限与校正提示

- 原文部分 `Comparator` 和 `Comparable` 示例在相等时返回 `1`，不符合通常比较契约；
- 原文把 `? super` 简化为“不能取数据”，更准确的说法是读取结果只能安全视为 `Object`；
- Socket 聊天示例没有实现完整的多客户端和资源生命周期管理；
- JDBC ORM 示例存在字符串拼接 SQL、明文密码、缺少回滚等教学代码问题；
- `work()` 方法只打印后缀名，没有真正执行文件内容查找；
- 关于时间原点时区和 Java 默认最大内存的部分表述可能过时或存在错误，应结合现代 JDK 文档复核。

## 参考

全文主要参考 How2J 教程：

- https://how2j.cn/
- https://how2j.cn/k/annotation/annotation-like-hibernate/1058.html#step4046

知乎参考文章：`万字长文详解Java lambda表达式`。
