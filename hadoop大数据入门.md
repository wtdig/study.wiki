# hadoop大数据知识简介

## 一、基本概念

````

1)hadoop数据的关注点：大数据的存储；并行计算模型====》分布式文件系统:HDFS;并行计算模型：mapreduce

2)hadoop的组成部分：commom模块，hdfs模块，mapreduce模块，yarn模块（调度功能）

3)hadoop有三种配置方式：1、本地模式；2、伪分布式；3、完全分布式

4)本地模式使用的文件系统是：本机的文件系统；伪分布式使用的文件系统：单一节点的hdfs文件系统；完全分布式使用的文件系统是：多个节点的hdfs文件系统

5)hdfs的高可用性，采取的方式是，一个文件会存储成三份副本，保证数据不丢失

6)hdfs的文件路径是虚拟的文件路径，具体的存储路径是根据实际存储在服务器节点的物理机的磁盘上

7)hadoop启动后的进程为5个进程：1、nameNode 名称节点 2、dataNode 数据节点 3、Secondary NameNode 辅助名称节点 4、ResourceManage 资源管理器 5、NodeManager 节点管理器

8)一般，情况下，hadoop进行集群时，将一台服务器作为名称节点（相当于一个目录），另一个不一样的服务器作为JObTracer（调度），前两台都是master，后面的机器作为数据节点，作为slave.

````

## 二、handoop的安装

#### 1、伪分布式

##### 1)、下载软件到指定目录,并解压到指定目录

````
wget http://mirror.bit.edu.cn/apache/hadoop/common/hadoop-2.7.7/hadoop-2.7.7.tar.gz 

tar -zxvf hadoop-2.7.7.tar.gz -C /usr/wt/hadoop/
````

##### 2)、配置环境变量，在hadoop的安装目录下/etc/hadoop

/usr/wt/hadoop/hadoop-2.7.7/etc/hadoop

````
在etc/profile文件夹下，配置

# hadoop
export HADOOP_HOME=/usr/wt/hadoop/hadoop-2.7.7
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
````

source /etc/profile  使其生效

##### 3）、配置相关参数

core-site.xml

指定hdfs的路径、hadoop初始化的名称节点的位置
````
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>
    <property>
	<name>hadoop.tmp.dir</name>
	<value>/var/tmp/hadoop/hadoop-${user.name}</value>
    </property>
````

hdfs-site.xml

配置备份数为1
````
  <property>
        <name>dfs.replication</name>
        <value>1</value>
   </property>
````

yarn-site.xml

指定使用的mapreduce
````
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
````

复制一个mapred-site.xml文件、配置指定的调度yarn

copy mapred-site.xml.template mapred-site.xml

````
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
````

修改hadoop运行时的jdk

hadoop-env.sh

````
export JAVA_HOME=/usr/wt/java/jdk1.8.0_171

````

##### 3)、配置免密登陆

````
ssh localhost

看是否需要密码，如果需要，使用如下命令

ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys

在次使用ssh localhost，看是否可以无需密码登陆
````

##### 4）、初始化名称节点

hdfs namenode -format

##### 5）、开启所以服务

start-all.sh

##### 6)、查看是否5个进行都启动

jps
````
2098 DataNode
2754 NodeManager
2293 SecondaryNameNode
2461 ResourceManager
50846 Jps
1951 NameNode
````
如果NameNode没有启动，在hadoop的logs中查看hadoop-root-namenode-hadoop0.log

如果错误是：org.apache.hadoop.hdfs.server.common.InconsistentFSStateException: Directory /tmp/hadoop-root/dfs/name is in an inconsistent state: storage directory does not exist or is not accessible.

在core-site.xml中加入

  <property>
	<name>hadoop.tmp.dir</name>
	<value>/var/tmp/hadoop/hadoop-${user.name}</value>
    </property>



[参考资料一](https://blog.csdn.net/erygreat/article/details/75947569)

[参考资料二](https://blog.csdn.net/shi1451042748/article/details/52892800)

[下载的文件winutils.exe](https://github.com/srccodes/hadoop-common-2.2.0-bin)

