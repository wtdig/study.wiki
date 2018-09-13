1.配置MongoDB的yum源

创建yum源文件：
vi /etc/yum.repos.d/mongodb-org-3.4.repo

添加以下内容：注意系统要是64位，不知道系统是多少位，可以通过指令getconf LONG_BIT查看
[mongodb-org-3.4]  
name=MongoDB Repository  
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.4/x86_64/  
gpgcheck=1  
enabled=1  
gpgkey=https://www.mongodb.org/static/pgp/server-3.4.asc

2、安装软件

yum install -y mongodb-org

3、vi /etc/mongod.conf

把bindIP改成 0.0.0.0所有的机器都可以访问

4、启动服务

centos7以下的启动、停止服务命令如下：

service mongod start //启动服务
service mongod stop  //停止服务

centos7以上的启动停止服务命令如下：

systemctl start mongod.service //启动服务
systemctl stop mongod.service  //停止服务
systemctl status mongod.service //查看服务状态




出现No package mongodb-org available. Error: Nothing to do错误，基本是mongodb的yum源出错，需要查看系统的版本


之前直接输入mongo命令进入脚本，是没有使用用户名和密码登录的。那么，我们要如何才能使用用户名密码来管理我们的mongodb

呢？
首先，我们得创建用户，同样我们先使用mongo命令进入脚本,并一次执行以下命令用以创建用户：
> mongo
> use admin
> db.createUser({
user:"root",
pwd:"123456",
roles:[{role:"root",db:"admin"}]
})


然后，我们在修改下配置文件，先在mongo脚本里输入exit退出mongo。之后再输入以下命令修改配置文件：
vim /etc/mongod.conf


参考资料：
https://blog.csdn.net/w05980598/article/details/80022168
