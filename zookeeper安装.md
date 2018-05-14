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
export PATH=$PATH:$ZOOKEEPER_HOME/bin:$ZOO_HOME/conf
````

5、运行

进入zookeeper-3.4.7/bin 目录

启动zookeeper：./zkServer.sh start

停止zookeeper： ./zkServer.sh stop

查看状态： ./zkServer.sh status

zookeeper 客户端：zkCli.sh -server [IP]:12182 #[IP]为zookeeper 服务的IP 地址