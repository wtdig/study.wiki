## Spring源码分析

[源码导入idea参考文档](https://blog.csdn.net/lj1314ailj/article/details/79648134)

注释：报错No such property: values for class: org.gradle.api.internal.tasks.DefaultTaskDependency 
Possible solutions: values 

解决方案：打开spring-beans\spring-beans.gradle  将下面的配置注释掉 

//compileGroovy.dependsOn = compileGroovy.taskDependencies.values - ‘compileJava’

## spring的初始化过程

tomcat启动容器时，会读取web.xml文件，然后调用ServletContextListener接口的contextInitialized；

ContextLoaderListener实现了ServletContextListener接口，ServletContextListener是Java EE标准接口之一，类似tomcat，jetty的java容器启动时便会触发该接口的contextInitialized；

当web容器解析web.xml文件时，会初始化ContextLoaderListener类，这个类继承了ServletContextListener，也就是Web容器监听器。并且实现了ServletContextListener接口中的contextInitialized和contextDestroyed方法。

## bean的创建

问题一：spring的循环依赖，依赖注入的三种方式（1、构造器；2、set方法（单例）；3、set方法（多例）），目前spring无法解决构造器、set方式

      （多例）的循环依赖问题，因为多例每次都会创建一个新的对象，无法使用提前加载的方法将bean存储起来，单例的话，现将bean存储起来，然

       后再将依赖的对象注入进去，用到哪个bean，从提前存储的集合中取出来，这样就解决了循环依赖的问题。

## ioc解析参考
 [ioc](https://blog.csdn.net/qq_22654611/article/details/52606960/)