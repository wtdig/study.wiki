# 一、rocketmq安装

#### 1、环境要求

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

#### 2、安装rocketmq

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

#### 3、启动rocketmq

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

#### 4、关闭rocketmq

````
切换至distribution/target/apache-rocketmq/bin目录

停止name server命令:
./mqshutdown namesrv

停止broker命令:
./mqshutdown broker

````

#### 5、搭建rocketmq的控制台

1、下载控制台代码：https://github.com/apache/rocketmq-externals

2、进入rocketmq-externals\rocketmq-console\target\classes目录下，修改application.properties文件

namesrvAddr为安装rocketmq的ip地址
````
rocketmq.config.namesrvAddr=45.78.9.159:9876
#if you use rocketmq version < 3.5.8, rocketmq.config.isVIPChannel should be false.default true
rocketmq.config.isVIPChannel=true
````

3、在window下，在rocketmq-console目录下，使用cmd命令，进入dos命令中，输入mvn clean package -Dmaven.test.skip=true，打包完成后会在rocketmq-externals\rocketmq-console\target目录下生成rocketmq-console-ng-1.0.0.jar

4、新建一个文件夹rocketmq-console,将rocketmq-console-ng-1.0.0.jar复制进入，新建一个start.bat文件,内容如下：

````
@echo off    
java -jar rocketmq-console-ng-1.0.0.jar --server.port=12581 --rocketmq.config.namesrvAddr=45.78.9.159:9876  
@pause   
````

5、双击start.bat，等待启动完成即可（rocketmq-console是使用spring-boot的，启动使用内嵌的jetty服务器）

6、打开浏览器，输入127.0.0.1:12581即可进入网页控制台


# 二、rocketmq使用

#### 1、roketmq术语

````
Producer

消息生产者，负责产生消息，一般由业务系统负责产生消息。

Consumer

消息消费者，负责消费消息，一般是后台系统负责异步消费。

Push Consumer

Consumer 的一种，应用通常向 Consumer 对象注册一个 Listener 接口，一旦收到消息，Consumer 对象立刻回调 Listener 接口方法。

Pull Consumer

Consumer 的一种，应用通常主动调用 Consumer 的拉消息方法从 Broker 拉消息，主动权由应用控制。

Producer Group

一类 Producer 的集合名称，这类 Producer 通常发送一类消息，且发送逻辑一致。

Consumer Group

一类 Consumer 的集合名称，这类 Consumer 通常消费一类消息，且消费逻辑一致。

Broker

消息中转角色，负责存储消息，转发消息，一般也称为 Server。在 JMS 规范中称为 Provider。
````

#### 2、rocketmq的发送消息的三种方式

RocketMQ 以三种方式发送消息：可靠的同步，可靠的异步和单向传输

1）同步 

producer.send(msg);

2）异步

````
producer.send(msg, new SendCallback() {
                    @Override
                    public void onSuccess(SendResult sendResult) {
                        System.out.printf("%-10d OK %s %n", index,
                            sendResult.getMsgId());
                    }
                    @Override
                    public void onException(Throwable e) {
                        System.out.printf("%-10d Exception %s %n", index, e);
                        e.printStackTrace();
                    }
                });
````

3）单向传输

producer.sendOneway(msg);