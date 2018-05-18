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

  到安装的redis目录下 输入  ./bin/redis.cli 即可，指定端口启动： ./bin/redis.cli -p 端口号

8、redis服务的关闭

  pkill -9 redis

## 二、redis的指令 [参考指令](http://www.redis.net.cn/)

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

12、flushdb  清空数据

## 2） redis的string操作

1、set key value [ex 秒数] / [px 毫秒数]  [nx] /[xx]

如: set a 1 ex 10 , 10秒有效

Set a 1 px 9000  , 9秒有效

注: 如果ex,px同时写,以后面的有效期为准

如 set a 1 ex 100 px 9000, 实际有效期是9000毫秒

nx: 表示key不存在时,执行操作

xx: 表示key存在时,执行操作


2、mset  multi set , 一次性设置多个键值

例: mset key1 v1 key2 v2 ....

get key 

作用:获取key的值

3、mget key1 key2 ..keyn

作用:获取多个key的值


4、setrange key offset value

作用:把字符串的offset偏移字节,改成value
````
redis 127.0.0.1:6379> set greet hello
OK
redis 127.0.0.1:6379> setrange greet 2 x
(integer) 5
redis 127.0.0.1:6379> get greet
"hexlo"
````

注意: 如果偏移量>字符长度, 该字符自动补0x00

````
redis 127.0.0.1:6379> setrange greet 6 !
(integer) 7
redis 127.0.0.1:6379> get greet
"heyyo\x00!"
````


5、append key value

作用: 把value追加到key的原值上

6、getrange key start stop

作用: 是获取字符串中 [start, stop]范围的值

注意: 对于字符串的下标,左数从0开始,右数从-1开始

````
redis 127.0.0.1:6379> set title 'chinese'
OK
redis 127.0.0.1:6379> getrange title 0 3
"chin"
redis 127.0.0.1:6379> getrange title 1 -2
"hines"
````

注意: 

1: start>=length, 则返回空字符串

2: stop>=length,则截取至字符结尾

3: 如果start 所处位置在stop右边, 返回空字符串



7、getset key newvalue

作用: 获取并返回旧值,设置新值

````
redis 127.0.0.1:6379> set cnt 0
OK
redis 127.0.0.1:6379> getset cnt 1
"0"
redis 127.0.0.1:6379> getset cnt 2
"1"
````

8、incr key

作用: 指定的key的值加1,并返回加1后的值

注意:

1:不存在的key当成0,再incr操作

2: 范围为64有符号

9、incrby key number

````
redis 127.0.0.1:6379> incrby age  90
(integer) 92
````

10、incrbyfloat key floatnumber

````
redis 127.0.0.1:6379> incrbyfloat age 3.5
"95.5"
````

11、decr key

````
redis 127.0.0.1:6379> set age 20
OK
redis 127.0.0.1:6379> decr age
(integer) 19
````

12、decrby key number

````
redis 127.0.0.1:6379> decrby age 3
(integer) 16
````

13、getbit key offset

作用:获取值的二进制表示,对应位上的值(从左,从0编号)

````
redis 127.0.0.1:6379> set char A
OK
redis 127.0.0.1:6379> getbit char 1
(integer) 1
redis 127.0.0.1:6379> getbit char 2
(integer) 0
redis 127.0.0.1:6379> getbit char 7
(integer) 1
````

14、setbit  key offset value

设置offset对应二进制位上的值

返回: 该位上的旧值

注意: 

1:如果offset过大,则会在中间填充0,

2: offset最大大到多少

3:offset最大2^32-1,可推出最大的的字符串为512M


15、bitop operation destkey key1 [key2 ...]

对key1,key2..keyN作operation,并将结果保存到 destkey 上。

operation 可以是 AND 、 OR 、 NOT 、 XOR

````
redis 127.0.0.1:6379> setbit lower 7 0
(integer) 0
redis 127.0.0.1:6379> setbit lower 2 1
(integer) 0
redis 127.0.0.1:6379> get lower
" "
redis 127.0.0.1:6379> set char Q
OK
redis 127.0.0.1:6379> get char
"Q"
redis 127.0.0.1:6379> bitop or char char lower
(integer) 1
redis 127.0.0.1:6379> get char
"q"
````

注意: 对于NOT操作, key不能多个

## 3)redis链表操作

1、 lpush key value 

作用: 把值插入到链接头部

2、 rpop key

作用: 返回并删除链表尾元素

rpush,lpop: 不解释

3、lrange key start  stop

作用: 返回链表中[start ,stop]中的元素 查看全部  lrange key 0 -1

规律: 左数从0开始,右数从-1开始


4、lrem key count value

作用: 从key链表中删除 value值

注: 删除count的绝对值个value后结束

Count>0 从表头删除

Count<0 从表尾删除

5、ltrim key start stop

作用: 剪切key对应的链接,切[start,stop]一段,并把该段重新赋给key

6、lindex key index

作用: 返回index索引上的值,

如  lindex key 2

7、llen key

作用:计算链接表的元素个数

````
redis 127.0.0.1:6379> llen task
(integer) 3
redis 127.0.0.1:6379> 
````

8、linsert  key after|before search value

作用: 在key链表中寻找’search’,并在search值之前|之后,.插入value

注: 一旦找到一个search后,命令就结束了,因此不会插入多个value


9、rpoplpush source dest

作用: 把source的尾部拿出,放在dest的头部,

并返回 该单元值

场景: task + bak 双链表完成安全队列

Task列表                             bak列表
				
业务逻辑:

1:Rpoplpush task bak

2:接收返回值,并做业务处理

3:如果成功,rpop bak 清除任务. 如不成功,下次从bak表里取任务


10、brpop ,blpop  key timeout

作用:等待弹出key的尾/头元素, 

Timeout为等待超时时间

如果timeout为0,则一直等待

场景: 长轮询Ajax,在线聊天时,能够用到

## 4) 集合 set 相关命令

集合的性质: 唯一性,无序性,确定性

注: 在string和link的命令中,可以通过range 来访问string中的某几个字符或某几个元素
但,因为集合的无序性,无法通过下标或范围来访问部分元素.

因此想看元素,要么随机先一个,要么全选

1、sadd key  value1 value2

作用: 往集合key中增加元素

2、srem value1 value2

作用: 删除集合中集为 value1 value2的元素

返回值: 忽略不存在的元素后,真正删除掉的元素的个数

3、spop key

作用: 返回并删除集合中key中1个随机元素

随机--体现了无序性

4、srandmember key

作用: 返回集合key中,随机的1个元素.

5、sismember key  value

作用: 判断value是否在key集合中

是返回1,否返回0

6、smembers key

作用: 返回集中中所有的元素

7、scard key

作用: 返回集合中元素的个数

8、smove source dest value

作用:把source中的value删除,并添加到dest集合中

9、sinter  key1 key2 key3

作用: 求出key1 key2 key3 三个集合中的交集,并返回

````
redis 127.0.0.1:6379> sadd s1 0 2 4 6
(integer) 4
redis 127.0.0.1:6379> sadd s2 1 2 3 4
(integer) 4
redis 127.0.0.1:6379> sadd s3 4 8 9 12
(integer) 4
redis 127.0.0.1:6379> sinter s1 s2 s3
1) "4"
redis 127.0.0.1:6379> sinter s3 s1 s2
1)"4"
````
10、sinterstore dest key1 key2 key3

作用: 求出key1 key2 key3 三个集合中的交集,并赋给dest

11、sunion key1 key2.. Keyn

作用: 求出key1 key2 keyn的并集,并返回

12、sdiff key1 key2 key3 

作用: 求出key1与key2 key3的差集

即key1-key2-key3 


## 5） order set 有序集合

1、zadd key score1 value1 score2 value2 ..

添加元素

redis 127.0.0.1:6379> zadd stu 18 lily 19 hmm 20 lilei 21 lilei
(integer) 3

2、zrem key value1 value2 ..

作用: 删除集合中的元素

3、zremrangebyscore key min max

作用: 按照socre来删除元素,删除score在[min,max]之间的

````
redis 127.0.0.1:6379> zremrangebyscore stu 4 10
(integer) 2
redis 127.0.0.1:6379> zrange stu 0 -1
1) "f"
````
4、zremrangebyrank key start end

作用: 按排名删除元素,删除名次在[start,end]之间的

````
redis 127.0.0.1:6379> zremrangebyrank stu 0 1
(integer) 2
redis 127.0.0.1:6379> zrange stu 0 -1
1) "c"
2) "e"
3) "f"
4) "g"
````

5、zrank key member

查询member的排名(升续 0名开始)

6、zrevrank key memeber

查询 member的排名(降续 0名开始)

7、zrange key start stop [WITHSCORES]

把集合排序后,返回名次[start,stop]的元素

默认是升续排列 

Withscores 是把score也打印出来

8、zrevrange key start stop

作用:把集合降序排列,取名字[start,stop]之间的元素

9、zrangebyscore  key min max [withscores] limit offset N

作用: 集合(升续)排序后,取score在[min,max]内的元素,
并跳过 offset个, 取出N个

````
redis 127.0.0.1:6379> zadd stu 1 a 3 b 4 c 9 e 12 f 15 g
(integer) 6
redis 127.0.0.1:6379> zrangebyscore stu 3 12 limit 1 2 withscores
1) "c"
2) "4"
3) "e"
4) "9"
````
10、zcard key

返回元素个数

11、zcount key min max

返回[min,max] 区间内元素的数量

12、zinterstore destination numkeys key1 [key2 ...] 
[WEIGHTS weight [weight ...]] 
[AGGREGATE SUM|MIN|MAX]

求key1,key2的交集,key1,key2的权重分别是 weight1,weight2

聚合方法用: sum |min|max

聚合的结果,保存在dest集合内

````
注意: weights ,aggregate如何理解?
答: 如果有交集, 交集元素又有socre,score怎么处理?
 Aggregate sum->score相加   , min 求最小score, max 最大score

另: 可以通过weigth设置不同key的权重, 交集时,socre * weights

详见下例
redis 127.0.0.1:6379> zadd z1 2 a 3 b 4 c
(integer) 3
redis 127.0.0.1:6379> zadd z2 2.5 a 1 b 8 d
(integer) 3
redis 127.0.0.1:6379> zinterstore tmp 2 z1 z2
(integer) 2
redis 127.0.0.1:6379> zrange tmp 0 -1
1) "b"
2) "a"
redis 127.0.0.1:6379> zrange tmp 0 -1 withscores
1) "b"
2) "4"
3) "a"
4) "4.5"
redis 127.0.0.1:6379> zinterstore tmp 2 z1 z2 aggregate sum
(integer) 2
redis 127.0.0.1:6379> zrange tmp 0 -1 withscores
1) "b"
2) "4"
3) "a"
4) "4.5"
redis 127.0.0.1:6379> zinterstore tmp 2 z1 z2 aggregate min
(integer) 2
redis 127.0.0.1:6379> zrange tmp 0 -1 withscores
1) "b"
2) "1"
3) "a"
4) "2"
redis 127.0.0.1:6379> zinterstore tmp 2 z1 z2 weights 1 2
(integer) 2
redis 127.0.0.1:6379> zrange tmp 0 -1 withscores
1) "b"
2) "5"
3) "a"
4) "7"
````

## 6) Hash 哈希数据类型相关命令

1、hset key field value

作用: 把key中 filed域的值设为value

注:如果没有field域,直接添加,如果有,则覆盖原field域的值

2、hmset key field1 value1 [field2 value2 field3 value3 ......fieldn valuen]

作用: 设置field1->N 个域, 对应的值是value1->N

(对应PHP理解为  $key = array(file1=>value1, field2=>value2 ....fieldN=>valueN))


3、hget key field

作用: 返回key中field域的值

4、hmget key field1 field2 fieldN

作用: 返回key中field1 field2 fieldN域的值

5、hgetall key

作用:返回key中,所有域与其值

6、hdel key field

作用: 删除key中 field域

7、hlen key

作用: 返回key中元素的数量

8、hexists key field

作用: 判断key中有没有field域

9、hinrby key field value

作用: 是把key中的field域的值增长整型值value

10、hinrbyfloat  key field value

作用: 是把key中的field域的值增长浮点值value

11、hkeys key

作用: 返回key中所有的field

12、hvals key

作用: 返回key中所有的value

## 三、Redis支持简单的事务

````
Redis与 mysql事务的对比

	Mysql	                Redis
开启	start transaction	multi
语句	普通sql	                普通命令
失败	rollback 回滚	        discard 取消
成功	commit	                exec

注: rollback与discard 的区别
如果已经成功执行了2条语句, 第3条语句出错.
Rollback后,前2条的语句影响消失.
Discard只是结束本次事务,前2条语句造成的影响仍然还在

注:
在multi后面的语句中, 语句出错可能有2种情况
1: 语法就有问题, 
这种,exec时,报错, 所有语句得不到执行

2: 语法本身没错,但适用对象有问题. 比如 zadd 操作list对象
Exec之后,会执行正确的语句,并跳过有不适当的语句.

(如果zadd操作list这种事怎么避免? 这一点,由程序员负责)


思考: 
我正在买票
Ticket -1 , money -100
而票只有1张, 如果在我multi之后,和exec之前, 票被别人买了---即ticket变成0了.
我该如何观察这种情景,并不再提交

悲观的想法: 
世界充满危险,肯定有人和我抢, 给 ticket上锁, 只有我能操作. [悲观锁]

乐观的想法:
没有那么人和我抢,因此,我只需要注意,
--有没有人更改ticket的值就可以了 [乐观锁]

Redis的事务中,启用的是乐观锁,只负责监测key没有被改动.


具体的命令----  watch命令
例: 
redis 127.0.0.1:6379> watch ticket
OK
redis 127.0.0.1:6379> multi
OK
redis 127.0.0.1:6379> decr ticket
QUEUED
redis 127.0.0.1:6379> decrby money 100
QUEUED
redis 127.0.0.1:6379> exec
(nil)   // 返回nil,说明监视的ticket已经改变了,事务就取消了.
redis 127.0.0.1:6379> get ticket
"0"
redis 127.0.0.1:6379> get money
"200"


watch key1 key2  ... keyN
作用:监听key1 key2..keyN有没有变化,如果有变, 则事务取消

unwatch 
作用: 取消所有watch监听
````

## 四、消息订阅

````
使用办法:
订阅端: subscribe 频道名称  ; psubscribe 频道名称的正则，订阅配置该频道名称正则的所有频道；例如：psubscribe new* 
发布端: publish 频道名称 发布内容

客户端例子:
redis 127.0.0.1:6379> subscribe news
Reading messages... (press Ctrl-C to quit)
1) "subscribe"
2) "news"
3) (integer) 1
1) "message"
2) "news"
3) "good good study"
1) "message"
2) "news"
3) "day day up"

服务端例子:
redis 127.0.0.1:6379> publish news 'good good study'
(integer) 1
redis 127.0.0.1:6379> publish news 'day day up'
(integer) 1
````
## 五、Redis持久化配置

````
Redis的持久化有2种方式   1快照  2是日志

Rdb快照的配置选项

save 900 1      // 900内,有1条写入,则产生快照 
save 300 1000   // 如果300秒内有1000次写入,则产生快照
save 60 10000  // 如果60秒内有10000次写入,则产生快照
(这3个选项都屏蔽,则rdb禁用)

stop-writes-on-bgsave-error yes  // 后台备份进程出错时,主进程停不停止写入?
rdbcompression yes    // 导出的rdb文件是否压缩
Rdbchecksum   yes //  导入rbd恢复时数据时,要不要检验rdb的完整性
dbfilename dump.rdb  //导出来的rdb文件名
dir ./  //rdb的放置路径



Aof 的配置
appendonly no # 是否打开 aof日志功能

appendfsync always   # 每1个命令,都立即同步到aof. 安全,速度慢
appendfsync everysec # 折衷方案,每秒写1次
appendfsync no      # 写入工作交给操作系统,由操作系统判断缓冲区大小,统一写入到aof. 同步频率低,速度快,


no-appendfsync-on-rewrite  yes: # 正在导出rdb快照的过程中,要不要停止同步aof
auto-aof-rewrite-percentage 100 #aof文件大小比起上次重写时的大小,增长率100%时,重写
auto-aof-rewrite-min-size 64mb #aof文件,至少超过64M时,重写

注意：修改配置文件后，要先杀死redis： pkill -9 redis ，在启动服务，不然appendonly.aof文件可能没有

注: 在dump rdb过程中,aof如果停止同步,会不会丢失?
答: 不会,所有的操作缓存在内存的队列里, dump完成后,统一操作.

注: aof重写是指什么?
答: aof重写是指把内存中的数据,逆化成命令,写入到.aof日志里.
以解决 aof日志过大的问题.

问: 如果rdb文件,和aof文件都存在,优先用谁来恢复数据?
答: aof

问: 2种是否可以同时用?
答: 可以,而且推荐这么做

问: 恢复时rdb和aof哪个恢复的快
答: rdb快,因为其是数据的内存映射,直接载入到内存,而aof是命令,需要逐条执行
````

## 六、redis的主从备份

````
主从备份：
redis进行主从备份时，主服务器发现有数据变化，将rdb的数据同步到从服务器，在此期间，如果还有新的数据变化，先存储在aof文件中，等待rdb数据同步完成，再将aof的数据同步到从服务器。

主从的配置修改：
port 6380 端口修改成指定端口；
pidfile /var/run/redis_6380.pid pid修改成指定pid;
slaveof 45.78.9.159 6379 指定主服务器的地址和端口号；
masterauth root 需要设置密码，可以设定指定密码;

启动客户端可以通过-p指定端口启动

````
## 七、redis运维指令

````
redis 服务器端命令
redis 127.0.0.1:6380> time  ,显示服务器时间 , 时间戳(秒), 微秒数
1) "1375270361"
2) "504511"

redis 127.0.0.1:6380> dbsize  // 当前数据库的key的数量
(integer) 2
redis 127.0.0.1:6380> select 2
OK
redis 127.0.0.1:6380[2]> dbsize
(integer) 0
redis 127.0.0.1:6380[2]> 


BGREWRITEAOF 后台进程重写AOF
BGSAVE       后台保存rdb快照
SAVE         保存rdb快照
LASTSAVE     上次保存时间

Slaveof master-Host port  , 把当前实例设为master的slave

Flushall  清空所有库所有键 
Flushdb  清空当前库所有键
Showdown [save/nosave]

注: 如果不小心运行了flushall, 立即 shutdown nosave ,关闭服务器
然后 手工编辑aof文件, 去掉文件中的 “flushall ”相关行, 然后开启服务器,就可以导入回原来数据.

如果,flushall之后,系统恰好bgrewriteaof了,那么aof就清空了,数据丢失.

Slowlog 显示慢查询
注:多慢才叫慢? 
答: 由slowlog-log-slower-than 10000 ,来指定,(单位是微秒)

服务器储存多少条慢查询的记录?
答: 由 slowlog-max-len 128 ,来做限制

Info [Replication/CPU/Memory..] 
查看redis服务器的信息

Config get 配置项  
Config set 配置项 值 (特殊的选项,不允许用此命令设置,如slave-of, 需要用单独的slaveof命令来设置)

Redis运维时需要注意的参数
1: 内存
# Memory
used_memory:859192 数据结构的空间
used_memory_rss:7634944 实占空间
mem_fragmentation_ratio:8.89 前2者的比例,1.N为佳,如果此值过大,说明redis的内存的碎片化严重,可以导出再导入一次.
2: 主从复制
# Replication
role:slave
master_host:192.168.1.128
master_port:6379
master_link_status:up

3:持久化
# Persistence
rdb_changes_since_last_save:0
rdb_last_save_time:1375224063

4: fork耗时
#Status
latest_fork_usec:936  上次导出rdb快照,持久化花费微秒
注意: 如果某实例有10G内容,导出需要2分钟,
每分钟写入10000次,导致不断的rdb导出,磁盘始处于高IO状态.


5: 慢日志
config get/set slowlog-log-slower-than
CONFIG get/SET slowlog-max-len 
slowlog get N 获取慢日志

运行时更改master-slave
修改一台slave(设为A)为new master 
1)命令该服务不做其他redis服务的slave 
   命令: slaveof no one 
2)修改其readonly为yes

其他的slave再指向new master A
1)命令该服务为new master A的slave
   命令格式 slaveof IP port
````

## 八、redis的集群部署

1、redis 3.0之前采用主从同步加上哨兵模式，哨兵就是一个脚本，监控redis的节点是否不可用，然后采取替代的措施;

2、redis 3.0之后，提出一个全新的集群方案，去中心化，采用哈希槽进行集群分布式，一般有16384个slot。集群一般需要3台或者以上的主节点，下面的案例是采用3主3从的模式。

[详细安装参考](https://www.cnblogs.com/kangoroo/p/7657616.html)

````
1、添加配置文件redis.conf

新建6个文件夹，6380-6385，将redis.conf的配置文件复制进去，进行修改；

port  6380                       //端口6380-6385      
bind 45.78.9.159                 //默认ip为127.0.0.1 需要改为其他节点机器可访问的ip 否则创建集群时无法访问对应的端口，无法创建集群
daemonize    yes                 //redis后台运行
pidfile  ./redis_6380.pid          //pidfile文件对应6380-6385
cluster-enabled  yes                   //开启集群  把注释#去掉
cluster-config-file  nodes_6380.conf   //集群的配置  配置文件首次启动自动生成 6380-6385
cluster-node-timeout  15000                //请求超时  默认15秒，可自行设置
appendonly  yes 

aof的文件名称和rdb的文件名称为了区分也可以进行相应的修改

2、启动着6个redis

./redis-server redis6380.conf

3、安装ruby，redis的集群需要使用ruby

yum -y install ruby ruby-devel rubygems rpm-build

gem install redis

如果ruby版本太低，需要升级:
curl -L get.rvm.io | bash -s stable
source /usr/local/rvm/scripts/rvm
rvm install 2.4.1
再次安装
gem install redis

yum install -y rubygems

Ruby和运行redis-trib.rb需要的环境安装完成了。

4、启动集群

到redis的安装包目录下，一般在src下有redis-trib.rb命令

执行该命令
./redis-trib.rb create --replicas 1 45.78.9.159:6380 45.78.9.159:6381 45.78.9.159:6382 45.78.9.159:6383 45.78.9.159:6384 45.78.9.159:6385

其中1的意思是主从比例1，主3：从3=1

5、连接集群的redis客户端

./redis-cli -c -h 45.78.9.159 -p 6380

6、查看集群信息

连接到客户端之后，
输入cluster info，查看集群信息

输入cluster nodes，查看节点信息

7、redis集群原理

redis cluster在设计的时候，就考虑到了去中心化，去中间件，也就是说，集群中的每个节点都是平等的关系，都是对等的，每个节点都保存各自的数据和整个集群的状态。每个节点都和其他所有节点连接，而且这些连接保持活跃，这样就保证了我们只需要连接集群中的任意一个节点，就可以获取到其他节点的数据。

Redis集群没有并使用传统的一致性哈希来分配数据，而是采用另外一种叫做哈希槽（hash slot）的方式来分配的，一致性哈希对向集群中新增和删除实例的支持很好，但是哈希槽对向集群新增实例或者删除实例的话，需要额外的操作，需要手动的将slot重新平均的分配到新集群的实例中。

redis cluster 默认分配了 16384 个slot，当我们set一个key时，会用CRC16算法来取模得到所属的slot，然后将这个key分到哈希槽区间的节点上，具体算法就是：CRC16(key)%16384。

Redis 集群会把数据存在一个master节点，然后在这个master和其对应的salve之间进行数据同步。当读取数据时，也根据一致性哈希算法到对应的master节点获取数据。只有当一个master 挂掉之后，才会启动一个对应的salve节点，充当master。

需要注意的是：必须要3个或以上的主节点，否则在创建集群时会失败，并且当存活的主节点数小于总节点数的一半时，整个集群就无法提供服务了。

````
## 九、java连接redis简单代码

1) pom.xml文件

````
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>cn.wt.redis</groupId>
    <artifactId>reidsdemo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <dependencies>
        <dependency>
            <groupId>redis.clients</groupId>
            <artifactId>jedis</artifactId>
            <version>2.9.0</version>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.5.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
````

2) java代码

````
package cn.wt.redis;

import redis.clients.jedis.Jedis;

/**
 * @author wb-wt261136
 * @version 2017年9月13日 下午5:06:56
 */
public class JedisPoolUtil {

    public static void main(String[] args) {
        Jedis jedis = new Jedis("45.78.9.159",6379);
        jedis.set("jedis", "jedisValue");
        String result = jedis.ping();// 测试连接
        String value = jedis.get("jedis");
        System.out.println(result);
        System.out.println(value);
        jedis.close();

    }
}

````

### 错误解决

   错误信息：Exception in thread "main" redis.clients.jedis.exceptions.JedisConnectionException: java.net.ConnectException: Connection refused: connect

   解决方案：打开 etc/sysconfig/iptables，在iptables中添加-A INPUT -p tcp -m state --state NEW -m tcp --dport 6379 -j ACCEPT 

            不让防火墙拦截6379端口，输入命令service iptables restart重启防火墙

            如果依然错误：将redis.conf文件的   bind 127.0.0.1 这一行注释掉，(这样所有的ip都可以访问了，不需要是127.0.0.1了)

            如果还是错误：将redis.conf文件的  protected-mode yes 改成no ,关闭保护模式

            每次修改后，都要重新启动redis的服务

            如果还是报错，重启服务器。

