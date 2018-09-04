## 一、varnish的安装

````

1、下载vanish6.0.1版本

cd /usr/software/varnish/

wget http://varnish-cache.org/_downloads/varnish-6.0.1.tgz

2、解压文件

chmod 777 varnish-6.0.1.tgz

tar -zxvf varnish-6.0.1.tgz

3、安装（指定安装路径到/usr/local/varnish）

  安装需要的库

  yum -y install libedit-devel 

  yum -y install pcre-devel 

  yum -y install ncurses-devel

  cd varnish-6.0.1

  ./configure --prefix=/usr/local/varnish

如果出现报错：configure: error: rst2man is needed to build Varnish, please install python-docutils.

  yum install python-docutils

  继续执行./configure --prefix=/usr/local/varnish

如果报错：configure: WARNING: dot not found - build will fail if svg files are out of date.
checking for a Python interpreter with version >= 2.7... none
configure: error: Python >= 2.7 is required.

yum中最新的也是Python 2.6.6，只能下载Python 2.7.9的源代码自己编译安装。

需要安装python

1）安装devtoolset

yum groupinstall "Development tools"

2）安装编译Python需要的包包

yum install zlib-devel
yum install bzip2-devel
yum install openssl-devel
yum install ncurses-devel
yum install sqlite-devel

3）下载并解压Python 2.7.9的源代码

cd /usr/software/python/

wget --no-check-certificate https://www.python.org/ftp/python/2.7.9/Python-2.7.9.tar.xz

chmod 777 Python-2.7.9.tar.xz

tar xf Python-2.7.9.tar.xz

cd Python-2.7.9

4）编译与安装Python 2.7.9

./configure --prefix=/usr/local

make && make altinstall

5）将python命令指向Python 2.7.9

ln -s /usr/local/bin/python2.7 /usr/local/bin/python

6）检查Python版本

sh

sh-4.1# python -V

Python 2.7.9

安装完成之后，继续执行./configure --prefix=/usr/local/varnish

make && make altinstall


4、准备测试文件

cp etc/example.vcl /usr/local/varnish/default.vcl

修改文件

backend default {
    .host = "45.78.9.159";
    .port = "8080";
}

5、启动varnish服务

varnishd -f /usr/local/varnish/default.vcl -s malloc,50M -T 45.78.9.159:2000 -a 0.0.0.0:1111

-f 指定配置文件

-s 指定格式，分配大小为50M

-T 服务的ip和端口

-a 访问的ip和端口

6、启动tomcat进行测试，端口号为8080

7、访问测试：45.78.9.159:1111 访问到tomcat，说明已经反向代理了tomcat

````

参考资料：

[vanish 安装](https://www.cnblogs.com/betajj-blog/p/5549082.html)

[python 安装](https://blog.csdn.net/weinichendian/article/details/68482764)

