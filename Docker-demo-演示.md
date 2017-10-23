# Docker demo

## 一、docker部署案例

### 1、部署spring boot项目

1）、编写spring boot项目

pom.xml文件编写

````
<modelVersion>4.0.0</modelVersion>
    <groupId>com.wt.springboot</groupId>
    <artifactId>springbootdemo4</artifactId>
    <version>0.0.1</version>
    <packaging>jar</packaging>
 <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>1.5.2.RELEASE</version>
        <relativePath />
    </parent>
    <properties>
        <project.build.sourceEncoding>UTF-8
        </project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8
        </project.reporting.outputEncoding>
        <java.version>1.8</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            <!-- tag::plugin[] -->
            <plugin>
                <groupId>com.spotify</groupId>
                <artifactId>docker-maven-plugin</artifactId>
                <version>0.4.13</version>
                <configuration>
                    <imageName>myimage</imageName>
                    <dockerDirectory>src/main/docker</dockerDirectory>
                    <resources>
                        <resource>
                            <targetPath>/</targetPath>
                            <directory>${project.build.directory}
                            </directory>
                            <include>${project.build.finalName}.jar
                            </include>
                        </resource>
                    </resources>
                </configuration>
            </plugin>
            <!-- end::plugin[] -->
        </plugins>
    </build>

````

spring boot入口文件

````
package cn.wt.springboot;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * @author wb-wt261136
 * @version 2017年10月23日 上午10:28:32
 */
@SpringBootApplication
@RestController
public class WtSpringBootApplication {

    @RequestMapping("/hello")
    public String home() {
        return "docker images bulid springboot";
    }

    public static void main(String[] args) {
        SpringApplication.run(WtSpringBootApplication.class, args);
    }
}

````

2）、编写Dockerfile文件，创建docker镜像

在该项目上创建目录src/main/docker,编写Dockerfile文件：

````
FROM frolvlad/alpine-oraclejdk8:slim
ADD springbootdemo4-0.0.1.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-Djava.security.egd=file:/dev/./urandom","-jar","/app.jar"]

注意：springbootdemo4-0.0.1.jar的添加，要和编译的结果一致，打包方式为jar包
解释：
#基础镜像：仓库是java，标签用8u66-jdk
FROM java:8u66-jdk
#当前镜像的维护者和联系方式
MAINTAINER duqi duqi@example.com
#将打包好的spring程序拷贝到容器中的指定位置
ADD target/bookpub-0.0.1-SNAPSHOT.jar /opt/bookpub-0.0.1-SNAPSHOT.jar
#容器对外暴露8080端口
EXPOSE 8080
#容器启动后需要执行的命令
CMD java -Djava.security.egd=file:/dev/./urandom -jar /opt/bookpub-0.0.1-SNAPSHOT.jar
因为目前的示例程序比较简单，这个dockerfile并没有在将应用程序的数据存放在宿主机上。如果你的应用程序需要写文件系统，例如日志，最好利用VOLUME /tmp命令，这个命令的效果是：在宿主机的/var/lib/docker目录下创建一个临时文件并把它链接到容器中的/tmp目录。

````

3）、执行maven的安装命令，运行eclipse中run as 的mvn install命令

4）、开启服务器远程链接，安装dokcer,执行docker version命令，检查docker是否可以使用

5）、在服务器的根目录下创建一个目录dokcertemp,将spring boot的整个工程（springbootdemo4）复制到改目录下

6）、cd springbootdemo4，进入该项目文件中，执行mvn package docker:build命令，如果没有安装maven，先安装一下，等待执行为successs

7）、执行dokcer images执行，查看该创建的镜像文件,执行该docker镜像命令：docker run -p 宿主端口：镜像端口 -t 镜像名称
比如：docker run -p 8098:8080 -t myimage ，打开浏览器，输入地址：http://服务器ip:8098/hello



## 二、

## 三、docker常见错误：

1） 问题：docker运行容器时，出现docker: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?.
See 'docker run --help'.

解决方法：su root # 先切换到root用户, 再执行以下命令

systemctl enable docker # 开机自动启动docker

systemctl start docker # 启动docker

systemctl restart docker # 重启dokcer