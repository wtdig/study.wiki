## 远程debug设置

### 1、设置tomcat

在/tomcat/bin/catalina.sh 中添加：

CATALINA_OPTS='-server -Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=8000'

其中8000就是debug的端口


