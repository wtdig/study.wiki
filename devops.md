## devops持续集成

### 一、安装

````
wget https://pkg.jenkins.io/redhat/jenkins-2.154-1.1.noarch.rpm


rpm -ivh jenkins-2.154-1.1.noarch.rpm

vi /etc/sysconfig/jenkins

JENKINS_PORT="8000"

查看jdk安装路径  echo $JAVA_HOME

vi  /etc/rc.d/init.d/jenkins 

candidates后面增加jdk路径，/usr/java/jdk1.8.0_171/bin/java

service jenkins start 启动

输入网站 ：http://45.78.9.159:8000 配置密钥

查看密钥：vi /var/lib/jenkins/secrets/initialAdminPassword

将密钥填入网页中

````

### 二、使用

[参考资料](https://blog.csdn.net/u011781521/article/details/77914344)

### github与jenkins的集成

[参考资料](https://blog.csdn.net/u011904605/article/details/54590383)

webhock在每个仓库中有设置