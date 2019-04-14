## mysql的锁

[参考资料](https://www.cnblogs.com/chenqionghe/p/4845693.html)

#### 1、大量更新数据
````
大量更新数据的时候，有2点需要注意：

比如：update table_name set name = '' where sex = '' and name = '';

如果id和name没有建立索引，那么此时mysql的存储引擎为innodb的时候，此时就是表锁（因为mysql的行锁是通过索引进行控制的），当操作中，同时有大量查询数据，会造成堵塞；可以通过以下方式进行解决：

首先查询出所有符合条件的数据id,默认innodb的读数据是不加锁的；
select id where sex = '' and name = '';

查询出id后，在根据id进行更新数据，此时，主键id肯定是索引，此时采用的是行锁，不会锁定太多数据

update table_name set name = '' where id =''

````

#### 2、注意事项

````
MySQL查询只使用一个索引，因此如果where子句中已经使用了索引的话，那么order by中的列是不会使用索引的。
因此数据库默认排序可以符合要求的情况下不要使用排序操作；
尽量不要包含多个列的排序，如果需要最好给这些列创建复合索引。
````

#### 3、排除数据库死锁

[查看死锁情况的参考](https://blog.csdn.net/yabingshi_tech/article/details/46563227)

有时间，详细验证下

````
如果出现死锁，可以用SHOW INNODB STATUS命令来确定最后一个死锁产生的原因和改进措施。
````