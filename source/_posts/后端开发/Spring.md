## Bean

### 线程安全性

严格来说：非线程安全
Spring bean 并没有可变的状态(比如 Service 类和 DAO 类)，所以在某种程度上说 Spring 的单例 bean 是线程安全的。

![image.png|500](http://img.fcs.cloudns.ch/pics/20260308000828000.png)

> Spring 框架中有一个@Scope 注解，默认的值就是 singleton，单例的。
> 因为一般在 spring 的 bean 的中都是注入无状态的对象，没有线程安全问题，如果在 bean 中定义了可修改的成员变量，是要考虑线程安全问题的，可以使用多例或者加锁来解决

### 生命周期

![image.png](http://img.fcs.cloudns.ch/pics/20260308135138344.png)

1. 通过BeanDefinition获取bean的定义信息
2. 调用构造函数实例化bean（反射实例化对象）
3. bean的依赖注入（bean注入和非非bean属性的注入）
4. 处理Aware接口(BeanNameAware#getBeanName、BeanFactoryAware#getBeanFactory、ApplicationContextAware#getApplicationContext)
5. Bean的后置处理器BeanPostProcessor-前置（PostProcessorBeforeInitialization）
6. 初始化方法(InitializingBean、init-method)
7. Bean的后置处理器BeanPostProcessor-后置（PostProcessorAfterInitialization）
8. 销毁bean（先执行@PreDestroy注解的方法，再标记bean销毁，并不是立即销毁）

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
- 编程式事务控制：需使用 TransactionTemplate/TransactionManager来进行实现，对业务代码有侵入性，项目中很少使用
- 声明式事务管理：声明式事务管理建立在 AOP 之上的。其本质是通过 AOP 功能，对方法前后进行拦截，将事务处理的功能编织到拦截的方法中，也就是在目标方法开始之前加入一个事务，在执行完目标方法之后根据执行情况提交或者回滚事务。

![image.png](http://img.fcs.cloudns.ch/pics/20260308002705258.png)

### 事务失效

- 异常捕获处理
- 抛出检查异常
- 非public方法（无法被AOP动态代理）
- 内部调用（无法被AOP动态代理）
- 异步


## 循环引用

![image.png](http://img.fcs.cloudns.ch/pics/20260308141220143.png)
