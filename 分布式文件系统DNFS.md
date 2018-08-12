## 分布式文件系统

### 一、分布式文件系统简介

### 关键字（Tracker server调度节点、Storage server存储结点）

FastDFS是用c语言编写的一款开源的分布式文件系统。FastDFS为互联网量身定制，充分考虑了冗余备份、负载均衡、线性扩容等机制，并注重高可用、高性能等指标，使用FastDFS很容易搭建一套高性能的文件服务器集群提供文件上传、下载等服务。

FastDFS架构包括 Tracker server和Storage server。客户端请求Tracker server进行文件上传、下载，通过Tracker server调度最终由Storage server完成文件上传和下载。

	Tracker server作用是负载均衡和调度，通过Tracker server在文件上传时可以根据一些策略找到Storage server提供文件上传服务。可以将tracker称为追踪服务器或调度服务器。

	Storage server作用是文件存储，客户端上传的文件最终存储在Storage服务器上，Storage server没有实现自己的文件系统而是利用操作系统 的文件系统来管理文件。可以将storage称为存储服务器。

#### 1）Tracker 集群
	FastDFS集群中的Tracker server可以有多台，Tracker server之间是相互平等关系同时提供服务，Tracker server不存在单点故障。客户端请求Tracker server采用轮询方式，如果请求的tracker无法提供服务则换另一个tracker。

#### 2）Storage集群
	Storage集群采用了分组存储方式。storage集群由一个或多个组构成，集群存储总容量为集群中所有组的存储容量之和。一个组由一台或多台存储服务器组成，组内的Storage server之间是平等关系，不同组的Storage server之间不会相互通信，同组内的Storage server之间会相互连接进行文件同步，从而保证同组内每个storage上的文件完全一致的。一个组的存储容量为该组内存储服务器容量最小的那个，由此可见组内存储服务器的软硬件配置最好是一致的。

	采用分组存储方式的好处是灵活、可控性较强。比如上传文件时，可以由客户端直接指定上传到的组也可以由tracker进行调度选择。一个分组的存储服务器访问压力较大时，可以在该组增加存储服务器来扩充服务能力（纵向扩容）。当系统容量不足时，可以增加组来扩充存储容量（横向扩容）。

#### 3）Storage状态收集
	Storage server会连接集群中所有的Tracker server，定时向他们报告自己的状态，包括磁盘剩余空间、文件同步状况、文件上传下载次数等统计信息。

#### 4)文件上传下载

#### 4-2)文件上传
````
客户端上传文件后存储服务器将文件ID返回给客户端，此文件ID用于以后访问该文件的索引信息。文件索引信息包括：组名，虚拟磁盘路径，数据两级目录，文件名。

group1/M00/00/00/wKgCM1twIXmAJAp1AA0HY2sWCxI.tar.gz

组名（group1）/虚拟磁盘路径（M00）/数据两级目录（00/00）/文件名（wKgCM1twIXmAJAp1AA0HY2sWCxI.tar.gz）

组名：文件上传后所在的storage组名称，在文件上传成功后有storage服务器返回，需要客户端自行保存。 

虚拟磁盘路径：storage配置的虚拟路径，与磁盘选项store_path*对应。如果配置了store_path0则是M00，如果配置了store_path1则是M01，以此类推。

数据两级目录：storage服务器在每个虚拟磁盘路径下创建的两级目录，用于存储数据文件。

文件名：与文件上传时不同。是由存储服务器根据特定信息生成，文件名包含：源存储服务器IP地址、文件创建时间戳、文件大小、随机数和文件拓展名等信息。
````

#### 4-2)文件下载过程：
````
tracker根据请求的文件路径即文件ID 来快速定义文件。
比如请求下边的文件：

1.通过组名tracker能够很快的定位到客户端需要访问的存储服务器组是group1，并选择合适的存储服务器提供客户端访问。  
2.存储服务器根据“文件存储虚拟磁盘路径”和“数据文件两级目录”可以很快定位到文件所在目录，并根据文件名找到客户端需要访问的文件。
```

##### 5)服务的使用

````
client请求tracker进行文件上传、下载、删除。
client可以通过java client API方式进行文件上传、下载、删除。
client可以通过http方式进行文件下载。tracker通过nginx提供http下载接口。

client也可以直接访问storage进行文件上传、下载、删除，但建议client通过tracker进行文件上传、下载、删除。

Tracker Server
	每个tracker server互相平等，tracker server上部署nginx是为了对外提供http文件下载接口，tracker上nginx只是起到负载均衡的作用。tracker的nginx会代理转发至storage上的nginx。
	tracker上的两个nginx可以采用主备方式实现高可用。nginx高可用参数nginx文档。 
Storage Server
	每台storage上也部署nginx，storage上的nginx与tracker上的nginx有区别，storage上的nginx需要安装FastDSF-nginx模块，此模块的作用是使用FastDFS和nginx进行整合，nginx对外提供http文件下载接口，注意：nginx只提供文件下载接口不提供上传接口。文件上传仍然通过java client API进行。
````

### 二、系统环境搭建

#### 1、单机版

#### 本次服务器192.168.2.50为tracker服务器、192.168.2.51为storage服务器

#### 1)准备需要的软件

````
在该路径下新建fastdfs文件夹

/usr/software/fastdfs

上传下面的3个软件到该目录下

libfastcommon-master.zip   fastdfs依赖的公共包

FastDFS_v5.05.tar.gz       fastdfs包

fastdfs-nginx-module_v1.16.tar.gz  nginx与fastdfs的整合包（使用http下载文件，例如使用http://192.168.2.51:8888/group1/M00/00/00/wKgCM1twIXmAJAp1AA0HY2sWCxI.tar.gz就可以下载文件）
````

#### 2）解压安装

事先新建解压安装的路径，本次安装的路径为/usr/wt/fast/

````

安装gcc。命令：yum install make cmake gcc gcc-c++

授权：chmod 777 libfastcommon-master.zip

解压到指定目录：unzip libfastcommon-master.zip -d /usr/wt/fast/

安装：
cd /usr/wt/fast/libfastcommon-master/

./make.sh

./make.sh install

libfastcommon默认安装到了/usr/lib64/这个位置。

建立软连接：
进行软件创建。FastDFS主程序设置的目录为/usr/local/lib/，所以我们需要创建/usr/lib64/下的一些核心执行程序的软连接文件

如果没有/usr/local/lib/，需要新建 mkdir /usr/local/lib/

ln -s /usr/lib64/libfastcommon.so /usr/local/lib/libfastcommon.so

ln -s /usr/lib64/libfastcommon.so /usr/lib/libfastcommon.so

````

