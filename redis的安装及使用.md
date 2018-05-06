## 一、redis的安装

1、下载redis到指定服务器目录  [redis官网](https://redis.io/)  

   wget http://download.redis.io/releases/redis-4.0.9.tar.gz

2、到下载的目录，进行解压 

   tar -zxvf 指定redis文件

3、到指定目录下进行make操作

   输入make回车即可

4、进行安装

  make PREFIX=/uer/local/redis install  其中PREFIX=/uer/local/redis为指定的安装路径

5、进行安装目录的redis文件中，这时，只有一个bin目录，在源码中负责一份redis.conf的文件，将该配置文件里面的daemonize no改成 daemonize yes即可（可以进行后台运行）

6、redis服务端的启动

  到安装的redis目录下 输入   ./bin/redis-server ./redis.conf 即可启动

7、redis客户端的启动

  到安装的redis目录下 输入  ./bin/redis.cli 即可

## 二、redis的指令

注意：redis默认有16个数据库，从0-15进行编号，默认使用0号数据库

可以使用select 指定序号进行切换  select 1

可以将0号库的key移动到1号库  move 指定的key 指定的数据库 ，比如： move age 1,0号库的age没有了，跑到1号库了

## 1） redis的通用操作

1、 查询存储的所有key 

    keys *        keys * 之间有个空格

2、返回key的类型

   type 指定的key,返回key存储的类型

3、是否存在key

   exists 指定的key,存在返回1，不存在返回0

4、删除一个key

   del 指定的key，删除成功返回1

5、将一个key改成另一个名字

   remane 指定的旧的key 指定新的key,成功返回ok

   renamex 指定的旧的key 指定新的key

   区别：带x的，如果新的key存在，不会进行修改

6、设置一个key

  set 指定key的名称 key的值

7、获取key的值

  get 指定的key

8、查询key的生命周期

  ttl 指定的key,已过期的key/不过期的key,都返回-1，不存在的key,返回-2

9、设置key的生命周期

  expire 指定的key 指定过期的秒数   expire age 10

  10秒之后该key就不存在了

  如果需要设置毫秒  pexpire进行设置，使用pttl进行查询

10、设置key永久有效

   persist 指定key  

11、 randomkey

   随机返回一个key



