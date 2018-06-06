# zookeeper使用

## 一、zookeeper单机版的安装

1、下载zookeeper安装包

  wget https://mirrors.tuna.tsinghua.edu.cn/apache/zookeeper/zookeeper-3.4.10/zookeeper-3.4.10.tar.gz

2、解压安装包

  tar -zxvf zookeeper-3.4.10.tar.gz

3、修改配置文件

   将zookeeper-3.4.7/conf/目录下的文件zoo_sample.cfg 复制为zoo.cfg；

   修改zoo.cfg文件：

   dataDir=/usr/local/../data  data目录事先要创建好

   dataLogDir=/usr/local/../logs  logs目录事先要创建好

4、环境变量设置

为了方便运行zkServer.sh 脚本，我们将zookeeper 的bin 路径加入到/etc/profile 中，作为一个全局变量进行输出到PATH 中，记得修改完成之后运行source /etc/profile 使修改生效

````
export ZOO_HOME=/home/zookeeper-3.4.7
export PATH=$PATH:$ZOO_HOME/bin:$ZOO_HOME/conf
````

5、运行

进入zookeeper-3.4.7/bin 目录

启动zookeeper：./zkServer.sh start

停止zookeeper： ./zkServer.sh stop

查看状态： ./zkServer.sh status

zookeeper 客户端：zkCli.sh -server [IP]:12182 #[IP]为zookeeper 服务的IP 地址

## 二、zookeeper集群使用（3台集群示例，192.168.2.51，192.168.2.52，192.168.2.53）

1、分别在3台机器上的zoo.cfg配置文件中新增以下配置：

````
server.0=192.168.2.51:2888:3888
server.1=192.168.2.52:2888:3888
server.2=192.168.2.53:2888:3888

````

2、分别在3台机器上的data目录（单机版是已经配置的）下新建myid文件

````
192.168.2.51 的myid里面写上0

192.168.2.51 的myid里面写上1

192.168.2.51 的myid里面写上2

````

3、启动zookeeper(一台台启动)

./zkServer.sh start
