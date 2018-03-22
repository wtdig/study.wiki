一、 导入源码到idea

   [参考文件：](http://blog.csdn.net/dalinsi/article/details/53493559)

二、 tomcat的运行流程

   tomcat启动入口是startup.bat文件，该文件会设置CATALINA_HOME,CATALINA_BASE等常见变量，并且调用catalina.bat文件，传递start参数。

catalina.bat文件，所做的事情就是检查关键文件是否存在，设置关键变量，例如CATALINA_HOME,CATALINA_BASE,classpath等等，最后新开一个窗口

调用Bootstrap类的main方法，传递参数start，并且将一大堆配置传递过去。

   源码中启动类：org.apache.catalina.startup.Bootstrap