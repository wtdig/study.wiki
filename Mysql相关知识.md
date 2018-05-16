## 一、mysql的json解析用法

1. 插入SQL语句，注意info字段必须要是json类型，否则插入失败

````
INSERT  INTO `user`(`uid`,`info`) VALUES (1,'{\"mail\": \"jiangchengyao@gmail.com\", \"name\": \"David\", \"address\": \"Shangahai\"}'),(2,'{\"mail\": \"amy@gmail.com\", \"name\": \"Amy\"}');
2. 简单查询

SELECT uid,json_extract(info,'$.mail') AS 'mail',json_extract(info,'$.name') AS 'name' FROM USER;
结果是：

uid   mail                         name

1    jiangchengyao@gmail.com       David

2    amy@gmail.com                 Amy

````

三、说明
 对于某一列是json而言，需要使用内置的函数 json_extract(列名,'$.key') 这个函数有2个参数，第一个参数是json列的列名，第二个参数$.key 其中key为json字符串中某一个key。

## 二、mysql的IFNULL用法

IFNULL(expr1,expr2)

如果expr1不是NULL，IFNULL()返回expr1，否则它返回expr2。IFNULL()返回一个数字或字符串值

具体用法如：现有学生表（tbl_student）和分数表（score）,查询学生表的所有字段和学生相对于的英语成绩（english_score）sql如下：

select stu.*,IFNULL(score.english_score,0) from tbl_student stu,tbl_score score where 1=1 and stu.stu_id=score.stu_id

以上sql中，如果score表中的english_score有值，则IFNULL(score.english_score,0)就显示english_score，否则，显示0

## 三、mysql的group_concat用法

1.group_concat()，手册上说明:该函数返回带有来自一个组的连接的非NULL值的字符串结果。比较抽象，难以理解。

通俗点理解，其实是这样的：group_concat()会计算哪些行属于同一组，将属于同一组的列显示出来。要返回哪些列，由函数参数(就是字段名)决定。分组必须有个标准，就是根据group by指定的列进行分组。

 

group_concat函数应该是在内部执行了group by语句，这是我的猜测。

 

1.测试语句：

select group_concat(town) from players group by town
结果去查找town中去查找哪些值是一样的，如果相等，就全部列出来，以逗号分割进行列出，如下：

group_concat(town)
北京,北京
长沙

 

2.测试：select group_concat(town) from players

 
结果：

group_concat(town)

长沙,北京,北京,

上面是否可以证明，group_concat只有与group by语句同时使用才能产生效果? 下面进行了实际测验

 

结论：group_concat()函数需要与group by语句在一起使用，才能得到需要的效果。

原因可以这样理解：group_concat()得到是属于x组的所有成员(函数里面列参数指定需要显示哪些字段)。x组从哪里来？如果没有group by进行指定，那么根本不知道group_concat()根据哪个分组进行显示出成员。 所以，像上面没有group by子句的时候，就显示了长沙和北京。

实际中什么时候需要用到这个函数？

假如需要查询的结果是这样：左边显示组名，右边想显示该组别下的所有成员信息。用这个函数，就可以省去很多事情了。

另外，假如我这样使用：SELECT group_concat( name, sex ) FROM `players` town。意义不大。group_concat()指定一个列是最好的情况。如果指定了多个列。那么显示结果类似这样：

王滔,王小明男,刘惠女,舒明女

## 四、mysql报错

1、mysql命令gruop by报错this is incompatible with sql_mode=only_full_group_by

解决方案参考:[sql_mode](https://www.cnblogs.com/jim2016/p/6322703.html)