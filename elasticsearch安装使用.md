## elasticsearch安装

### 一、软件安装

1、环境要求

jdk至少需要在1.8.0_73以上版本。

linux的内核版本需要在2.6以上(我用的是centos7.x)

2、下载软件

cd /usr/local

wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.7.tar.gz

tar -zxvf elasticsearch-5.6.7.tar.gz

mv elasticsearch-5.6.7 elasticsearch

3、在elasticsearch/config目录下修改jvm.options参数

-Xms512m

-Xmx512m

4、修改elasticsearch.yml文件  Memory\Network

````
# ----------------------------------- Memory -----------------------------------
#
# Lock the memory on startup:
#
#bootstrap.memory_lock: true
#
# Make sure that the heap size is set to about half the memory available
# on the system and that the owner of the process is allowed to use this
# limit.
#
# Elasticsearch performs poorly when the system is swapping the memory.
bootstrap.memory_lock: false
bootstrap.system_call_filter: false
#
# ---------------------------------- Network -----------------------------------
#
# Set the bind address to a specific IP (IPv4 or IPv6):
#
network.host: 0.0.0.0
#
# Set a custom port for HTTP:
#
#http.port: 9200
#
# For more information, consult the network module documentation.
````
退出保存后执行如下命令:

sysctl -p

5、修改vi /etc/security/limits.conf文件

````
# testes为登录服务器的用户名
testes soft nofile 65536
testes hard nofile 65536
testes soft nproc  4096
testes hard nproc  4096
````

6、不允许root用户登陆，新建一个非系统用户

useradd wtdig

7、错误提示：ERROR: [1] bootstrap checks failed
                  [1]: max number of threads [1024] for user [elasticsearch] is too low, increase to at least [2048]

vi /etc/security/limits.d/90-nproc.conf 在root用户下执行

将1024修改为2048

8、启动 ./bin/elasticsearch

访问网址  http://45.78.9.159:9200/

