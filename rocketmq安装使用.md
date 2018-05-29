# rocketmq安装

一、环境要求

jdk 1.8
maven
git
64位系统

git安装：

````
# 安装git
$ yum install git
# 验证git安装成功
$ git --version
# 这样git即可安装成功
````

maven安装:

````
#在/usr下新建maven文件夹
cd /usr
mkdir maven
cd maven
# 下载maven:http://maven.apache.org/download.cgi
wget http://mirrors.shu.edu.cn/apache/maven/maven-3/3.5.3/binaries/apache-maven-3.5.3-bin.tar.gz
# 解压
tar -zxvf apache-maven-3.5.3-bin.tar.gz
# 进入更目录修正环境变量
vim etc/profile
# 在尾部添加环境变量如下
# maven
export MAVEN_HMOE=/usr/maven/apache-maven-3.5.3
export PATH=$PATH:$MAVEN_HMOE/bin
source etc/profile
# 验证maven安装成功
mvn -version

没有生效的化，可以重启服务器
````

# rocketmq使用