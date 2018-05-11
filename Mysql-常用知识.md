# Mysql基本概念

## 一、

## 二、

## 三、

## 四、

## 五、mysql的多表查询

### 1、多表查询的语句关键字 :内连接，外连接 ；

> 内连接(inner join),外连接(left outer join,right outer join,full outer join)，其中outer可以省略,比如：left join

> inner join 在表关系的笛卡儿积的数据记录中，保留表关系中所有匹配的数据记录，舍弃不匹配的数据记录（比如有null的条件值）

> left join 在表关系的笛卡儿积的数据记录中，保留表关系中所有匹配到左表的数据记录（保证左表数据的完整性）

> right join 在表关系的笛卡儿积的数据记录中，保留表关系中所有匹配到右表的数据记录（保证右表数据的完整性）

> full join 在表关系的笛卡儿积的数据记录中，保留表关系中所有匹配的数据记录，不会舍弃不匹配的数据记录

## 六、linux下mysql数据库表结构及其数据的导出

````

1、配置：从centOS6.5系统，MySQL数据库

2、导出.sql文件的命令：

　　mysqldump -uroot -h116.228.90.147 -P18006 -p aimo > /home/aimo.sql

3、解释：

　　I、mysqldump是mysql用于转存储数据库的实用程序。它主要产生一个SQL脚本，其中包含从头重新创建数据库所必需的命令CREATE TABLE INSERT等。

　　II、-uroot -u后面紧跟用户名

　　III、-h116.228.90.147 -h后面紧跟IP地址，如果是本地则不需要编写这一项

　　IV、-P18006 -P后面紧跟端口号

　　V、-p代表数据库密码，可填可不填。不填的话按回车以后还是会让你填写的

　　VI、aimo需要导出的数据库名

　　VII、/home/aimo.sql 你要导出的文件的地址以及文件名

4、注意：这行命令填写IP和端口号等参数后以后可以导出任何地址的MySQL数据库。

````