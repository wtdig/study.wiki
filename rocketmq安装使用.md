# 一、rocketmq安装

1、环境要求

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

2、安装rocketmq

````
#在usr/local下新建rocketmq文件
cd /usr/local
mkdir rocketmq
cd rocketmq
#下载rocketmq安装包
wget http://mirrors.shu.edu.cn/apache/rocketmq/4.2.0/rocketmq-all-4.2.0-source-release.zip
#解压rocketmq
unzip rocketmq-all-4.2.0-source-release.zip
#构建rocketmq
cd rocketmq-all-4.2.0/
mvn -Prelease-all -DskipTests clean install -U
````

3、启动rocketmq

````
cd distribution/target/apache-rocketmq
#启动Name Server
nohup sh bin/mqnamesrv &
tail -f ~/logs/rocketmqlogs/namesrv.log
  The Name Server boot success...
#启动borker
nohup sh bin/mqbroker -n localhost:9876 &
tail -f ~/logs/rocketmqlogs/broker.log 
  The broker[%s, 172.30.30.233:10911] boot success...

注意：其中~的路径，如果是root用户，指定是root目录下，
启动Name Server、borker要先修改下配置文件，否则会报内层不足

修改distribution/target/apache-rocketmq/bin目录下的runserver.sh和runbroker.sh文件

runserver.sh：
由
JAVA_OPT="${JAVA_OPT} -server -Xms4g -Xmx4g -Xmn2g -XX:MetaspaceSize=128m -XX:MaxMetaspaceSize=320m"
改为
JAVA_OPT="${JAVA_OPT} -server -Xms512m -Xmx512m -Xmn126m -XX:MetaspaceSize=128m -XX:MaxMetaspaceSize=320m"

runbroker.sh：
由
JAVA_OPT="${JAVA_OPT} -server -Xms8g -Xmx8g -Xmn4g"
改为
JAVA_OPT="${JAVA_OPT} -server -Xms512m -Xmx512m -Xmn126m"

````

4、关闭rocketmq

````
切换至distribution/target/apache-rocketmq/bin目录

停止name server命令:
./mqshutdown namesrv

停止broker命令:
./mqshutdown broker

````

# 二、rocketmq使用