## Bean

### 线程安全性

严格来说：非线程安全
Spring bean 并没有可变的状态(比如 Service 类和 DAO 类)，所以在某种程度上说 Spring 的单例 bean 是线程安全的。

![image.png|500](http://img.fcs.cloudns.ch/pics/20260308000828000.png)

> Spring 框架中有一个@Scope 注解，默认的值就是 singleton，单例的。
> 因为一般在 spring 的 bean 的中都是注入无状态的对象，没有线程安全问题，如果在 bean 中定义了可修改的成员变量，是要考虑线程安全问题的，可以使用多例或者加锁来解决

### 生命周期

![image.png](http://img.fcs.cloudns.ch/pics/20260308135138344.png)

1. 通过 BeanDefinition 获取 bean 的定义信息
2. 调用构造函数实例化 bean（反射实例化对象）
3. bean 的依赖注入（bean 注入和非非 bean 属性的注入）
4. 处理 Aware 接口(BeanNameAware #getBeanName 、BeanFactoryAware #getBeanFactory 、ApplicationContextAware #getApplicationContext )
5. Bean 的后置处理器 BeanPostProcessor-前置（PostProcessorBeforeInitialization）
6. 初始化方法(InitializingBean、init-method)
7. Bean 的后置处理器 BeanPostProcessor-后置（PostProcessorAfterInitialization）
8. 销毁 bean（先执行@PreDestroy 注解的方法，再标记 bean 销毁，并不是立即销毁）

## AOP

AOP 称为面向切面编程，用于将那些与业务无关，但却对多个对象产生影响的公共行为和逻辑，抽取并封装为一个可重用的模块，这个模块被命名为“切面”（Aspect），减少系统中的重复代码，降低了模块间的耦合度，同时提高了系统的可维护性。

常见场景：
记录操作日志
缓存处理
Spring 中内置的事务处理

![image.png](http://img.fcs.cloudns.ch/pics/20260308002129182.png)

## Spring 事务

其本质是通过 AOP 功能，对方法前后进行拦截，在执行方法之前开启事务，在执行完目标方法之后根据执行情况提交或者回滚事务。

Spring 支持编程式事务管理和声明式事务管理两种方式。
- 编程式事务控制：需使用 TransactionTemplate/TransactionManager 来进行实现，对业务代码有侵入性，项目中很少使用
- 声明式事务管理：声明式事务管理建立在 AOP 之上的。其本质是通过 AOP 功能，对方法前后进行拦截，将事务处理的功能编织到拦截的方法中，也就是在目标方法开始之前加入一个事务，在执行完目标方法之后根据执行情况提交或者回滚事务。

![image.png](http://img.fcs.cloudns.ch/pics/20260308002705258.png)

### 事务失效

- 异常捕获处理
- 抛出检查异常
- 非 public 方法（无法被 AOP 动态代理）
- 内部调用（无法被 AOP 动态代理）
- 异步

## 循环引用

1. 循环依赖：循环依赖其实就是循环引I用，也就是两个或两个以上的bean互相持有对方，最终形成闭环。比如A依赖于B，B依赖于A
2. 循环依赖在spring中是允许存在，spring框架依据三级缓存已经解决了大部分的循环依赖
	- 一级缓存：单例池，缓存已经经历了完整的生命周期，已经初始化完成的bean对象
	- 二级缓存：缓存早期的bean对象（生命周期还没走完）
	- 三级缓存：缓存的是objectFactory，表示对象工厂，用来创建某个对象的

![image.png](http://img.fcs.cloudns.ch/pics/20260308141220143.png)

### 三级缓存解决循环依赖

```java
Spring解决循环依赖是通过三级缓存，对应的三级缓存如下所示：
//单实例对象注册器
public class DefaultSingletonBeanRegistry extends SimpleAliasRegistry implements SingletonBeanRegistry {
private static final int SUPPRESSED_EXCEPTIONS_LIMIT = 100;
private final Map<String, Object> singletonObjects = new ConcurrentHashMap(256); 一级缓存
private final Map<String, ObjectFactory<?>> singletonFactories = new HashMap(16); 三级缓存
private final Map<String, Object> earlySingletonObjects = new ConcurrentHashMap(16); 二级缓存
```

| 缓存名称 | 源码名称          | 作用                                                         |
| -------- | ----------------- | ------------------------------------------------------------ |
| 一级缓存 | singletonObjects  | 单例池，缓存已经经历了完整的生命周期，已经初始化完成的bean对象 |
| 二级缓存 | earlySingletonObjects | 缓存早期的bean对象（生命周期还没走完）                         |
| 三级缓存 | singletonFactories | 缓存的是ObjectFactory，表示对象工厂，用来创建某个对象的       |

### 二级缓存流程图

> 无法解决代理对象的循环依赖问题

![](https://raw.githubusercontent.com/Alleyf/PictureMap/main/blog/20260308152936966.png)

### 三级缓存流程图

![](https://raw.githubusercontent.com/Alleyf/PictureMap/main/blog/20260308151857287.png)

> 三级缓存可以解决**初始化中的循环依赖**，无法解决**构造器中的循环依赖**；
> 构造器循环依赖可以通过 **@Lazy懒/延迟加载** 解决，属性Bean被使用时再创建。



## SpringMVC

### 执行流程

