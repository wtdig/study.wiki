## Spring源码分析

[源码导入idea参考文档](https://blog.csdn.net/lj1314ailj/article/details/79648134)

注释：报错No such property: values for class: org.gradle.api.internal.tasks.DefaultTaskDependency 
Possible solutions: values 

解决方案：打开spring-beans\spring-beans.gradle  将下面的配置注释掉 

//compileGroovy.dependsOn = compileGroovy.taskDependencies.values - ‘compileJava’