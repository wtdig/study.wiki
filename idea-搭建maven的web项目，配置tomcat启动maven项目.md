[idea maven web tomcat 启动](https://www.cnblogs.com/1314wamm/p/7475771.html)

## 操作步骤

1、 创建完maven的web工程后，进行设置；

2、 选择 project structure、设置modules，选中modules，点击加号，添加一个web,设置web Resource Directories目录（注意是项目下的

   webApp）、在设置artifacts，选中artifacts，点击加号，添加一个web application:exploded，选择frommodules,选中该项目;

3、 配置tomcat，进行configurations设置，切换到deployment，将项目的artifacts添加上去即可;

4、 启动tomcat就会访问该项目下的index.jsp的页面


### idea搭建ssm工程

[idea ssm](https://www.cnblogs.com/hackyo/p/6646051.html)
