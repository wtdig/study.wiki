# nginx

## 一、nginx的安装

下载地址: http://nginx.org/download/nginx-1.4.2.tar.gz

安装准备: nginx依赖于pcre库,要先安装pcre

1、安装插件库

yum install pcre pcre-devel

2、切换到指定目录下

cd /usr/local/src/

3、下载nginx的软件

wget http://nginx.org/download/nginx-1.4.2.tar.gz

4、解压nginx软件

tar zxvf nginx-1.4.2.tar.gz 

5、编译nginx软件

cd nginx-1.4.2

./configure --prefix=/usr/local/nginx

6、进行nginx的安装

make && make install

7、启动nginx
 
./nginx

备注:

````
cd /ulsr/local/nginx, 看到如下4个目录

 ....conf 配置文件  
 ... html 网页文件
 ...logs  日志文件 
 ...sbin  主要二进制程序
````

启动常见错误：

````
[root@localhost nginx]# ./sbin/nginx 
nginx: [emerg] bind() to 0.0.0.0:80 failed (98: Address already in use)
....
nginx: [emerg] bind() to 0.0.0.0:80 failed (98: Address already in use)
nginx: [emerg] still could not bind()
````
解决方法：

````
不能绑定80端口,80端口已经被占用
(有时是自己装了apache,nginx等,还有更多情况是操作系统自带了apache并作为服务启动)
解决: 把占用80端口的软件或服务关闭即可.
````

## 二、nginx信号量的使用

查看进程号  ps aux|grep nginx

````
Nginx的信号控制
TERM, INT	   Quick shutdown
QUIT	           Graceful shutdown  优雅的关闭进程,即等请求结束后再关闭
HUP	           Configuration reload ,Start the new worker processes with a new configuration Gracefully shutdown the 
                   old worker processes改变配置文件,平滑的重读配置文件
USR1	           Reopen the log files 重读日志,在日志按月/日分割时有用
USR2	           Upgrade Executable on the fly 平滑的升级
WINCH	           Gracefully shutdown the worker processes 优雅关闭旧的进程(配合USR2来进行升级)
````

例如：优雅的关闭nginx  kill -QUIT `cat logs/nginx.pid`  注意： `` 不是单引号

````	
具体语法:
Kill -信号选项 nginx的主进程号
Kill -HUP 4873
Kill -信号控制 `cat /xxx/path/log/nginx.pid`
Kil; -USR1 `cat /xxx/path/log/nginx.pid`
````