# linux常用操作指令

1、chmod 777 文件  给该问价赋予权限

2、vi 操作

   vi 打开的文件

   按下键盘上的 i     插入操作

   按下键盘上的esc    从编辑状态退出

   按下键盘上的 ：    进行指令的输入

   此时，输入q       进行退出操作，不保存

        输入wq      进行保存退出操作
3、查看软件进程

   ps aux|grep 进程名称  例如：  ps aux|grep nginx 可以查看nginx的进程信息

4、杀死进程

  kill -9  进程号

  pkill -9 进程号

5、查看端口占用

  netstat -tunlp              ：查看所有的端口占用

  netstat -tunlp|grep 端口号   ：查看指定的端口占用

6、日志查看命令

  tail -200f 日志文件名称

6、软件安装的一般命令

   yum 软件名称  可以一键安装软件

````
   下载软件：                   wget 软件下载地址

   解压软件：                   tar zxvf 软件名称

   编译软件，生成MakeFile文件：  ./configure

   执行MakeFile文件：            make

   安装软件                      make install
````
   

   