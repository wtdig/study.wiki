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

另外，nginx也可以使用其他命令进行操作：

在nginx/sbin目录下输入  ./nginx -h 可以看到指令帮助

````
Usage: nginx [-?hvVtTq] [-s signal] [-c filename] [-p prefix] [-g directives]

Options:
  -?,-h         : this help
  -v            : show version and exit
  -V            : show version and configure options then exit
  -t            : test configuration and exit
  -T            : test configuration, dump it and exit
  -q            : suppress non-error messages during configuration testing
  -s signal     : send signal to a master process: stop, quit, reopen, reload
  -p prefix     : set prefix path (default: /usr/local/nginx/)
  -c filename   : set configuration file (default: conf/nginx.conf)
  -g directives : set global directives out of configuration file
````

./nginx -s stop 强制停止

./nginx -s quit 优雅停止

./nginx -s reload 重读配置文件启动

### 3、nginx的配置

````

// 全局区
worker_processes 1; // 有1个工作的子进程,可以自行修改,但太大无益,因为要争夺CPU,一般设置为 CPU数*核数

Event {
// 一般是配置nginx连接的特性
// 如1个word能同时允许多少连接
 worker_connections  1024; // 这是指 一个子进程最大允许连1024个连接
}

http {  //这是配置http服务器的主要段
     Server1 { // 这是虚拟主机段
       
            Location {  //定位,把特殊的路径或文件再次定位 ,如image目录单独处理
            }             /// 如.php单独处理

     }

     Server2 {
     }
}


例子1: 基于域名的虚拟主机

    server {
        listen 80;  #监听端口
        server_name a.com; #监听域名

        location / {
                root /var/www/a.com;   #根目录定位
                index index.html;
        }
    }

例子2: 基于端口的虚拟主机配置

    server {
        listen 8080;
        server_name 192.168.1.204;

        location / {
                root /var/www/html8080;
                index index.html;
        }
    }
````







