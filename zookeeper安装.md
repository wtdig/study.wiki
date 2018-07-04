# zookeeper使用

## 一、zookeeper的简介

[原理介绍](https://www.jianshu.com/p/eec133595c68)

[参考资料](https://www.cnblogs.com/felixzh/p/5869212.html)

#### 1、zookeeper的特性：

1.命名服务   2.配置管理   3.集群管理   4.分布式锁  5.队列管理
````
1.最终一致性：client不论连接到哪个Server，展示给它都是同一个视图，这是zookeeper最重要的性能。 

2.可靠性：具有简单、健壮、良好的性能，如果消息被到一台服务器接受，那么它将被所有的服务器接受。 

3.实时性：Zookeeper保证客户端将在一个时间间隔范围内获得服务器的更新信息，或者服务器失效的信息。但由于网络延时等原因，Zookeeper不能保证两个客户端能同时得到刚更新的数据，如果需要最新数据，应该在读数据之前调用sync()接口。 

4.等待无关（wait-free）：慢的或者失效的client不得干预快速的client的请求，使得每个client都能有效的等待。 

5.原子性：更新只能成功或者失败，没有中间状态。 

6.顺序性：包括全局有序和偏序两种：全局有序是指如果在一台服务器上消息a在消息b前发布，则在所有Server上消息a都将在消息b前被发布；偏序是指如果一个消息b在消息a后被同一个发送者发布，a必将排在b前面。
````

#### 2、实现原理：
Zookeeper 的核心是原子广播，这个机制保证了各个Server之间的同步。实现这个机制的协议叫做Zab协议。Zab协议有两种模式，它们分别是恢复模式（选主）和广播模式（同步）。当服务启动或者在领导者崩溃后，Zab就进入了恢复模式，当领导者被选举出来，且大多数Server完成了和 leader的状态同步以后，恢复模式就结束了。状态同步保证了leader和Server具有相同的系统状态。


## 二、zookeeper单机版的安装

1、下载zookeeper安装包

  wget https://mirrors.tuna.tsinghua.edu.cn/apache/zookeeper/zookeeper-3.4.10/zookeeper-3.4.10.tar.gz

2、解压安装包

  tar -zxvf zookeeper-3.4.10.tar.gz

3、修改配置文件

   将zookeeper-3.4.7/conf/目录下的文件zoo_sample.cfg 复制为zoo.cfg；

   修改zoo.cfg文件：

   dataDir=/usr/local/../data  data目录事先要创建好

   dataLogDir=/usr/local/../logs  logs目录事先要创建好

4、环境变量设置

为了方便运行zkServer.sh 脚本，我们将zookeeper 的bin 路径加入到/etc/profile 中，作为一个全局变量进行输出到PATH 中，记得修改完成之后运行source /etc/profile 使修改生效

````
export ZOO_HOME=/home/zookeeper-3.4.7
export PATH=$PATH:$ZOO_HOME/bin:$ZOO_HOME/conf
````

5、运行

进入zookeeper-3.4.7/bin 目录

启动zookeeper：./zkServer.sh start

停止zookeeper： ./zkServer.sh stop

查看状态： ./zkServer.sh status

zookeeper 客户端：zkCli.sh -server [IP]:12182 #[IP]为zookeeper 服务的IP 地址

## 三、zookeeper集群使用（3台集群示例，192.168.2.51，192.168.2.52，192.168.2.53）

1、分别在3台机器上的zoo.cfg配置文件中新增以下配置：

````
server.0=192.168.2.51:2888:3888
server.1=192.168.2.52:2888:3888
server.2=192.168.2.53:2888:3888

````

2、分别在3台机器上的data目录（单机版是已经配置的）下新建myid文件

````
192.168.2.51 的myid里面写上0

192.168.2.51 的myid里面写上1

192.168.2.51 的myid里面写上2

````

3、启动zookeeper(一台台启动)

./zkServer.sh start

## 四、zookeeper的api使用

#### 1)原生api

pom文件
````
<!--zookeeper原生api-->
    <dependencies>
        <dependency>
            <groupId>org.apache.zookeeper</groupId>
            <artifactId>zookeeper</artifactId>
            <version>3.4.6</version>
        </dependency>
    </dependencies>
````

java代码
````
package com.wtdig;

import org.apache.zookeeper.*;

import java.util.concurrent.CountDownLatch;

/**
 * @author wb-wt261136
 * @version 2018/7/3. 14:37
 */
public class ZookeeperDemo {
    private static final String CONNECT_STRING = "45.78.9.159:12181";
    private static final int SESSION_TIMEOUT = 3000;
    static final CountDownLatch connectedSemaphore = new CountDownLatch(1);

    public static void main(String[] args) throws Exception {
        ZooKeeper zk = new ZooKeeper(CONNECT_STRING, SESSION_TIMEOUT, new Watcher() {

            public void process(WatchedEvent watchedEvent) {
                if (watchedEvent.getState().equals(Event.KeeperState.SyncConnected)) {
                    if (watchedEvent.getType().equals(Event.EventType.None)) {
                        connectedSemaphore.countDown();
                        System.out.println("zk开始");
                    }
                }
            }
        });

        //进行阻塞
        connectedSemaphore.await();

        System.out.println("..");
        //创建父节点
        //zk.create("/testRoot", "testRoot".getBytes(), ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.PERSISTENT);

        //创建子节点，使用EPHEMERAL，主程序执行完成后该节点被删除，只在本次会话内有效，可以用作分布式锁。
        //zk.create("/testRoot/children", "children data".getBytes(), ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.EPHEMERAL);

        //获取节点信息
//		byte[] data = zk.getData("/testRoot", false, null);
//		System.out.println(new String(data));
//    	System.out.println(zk.getChildren("/testRoot", false));

        //修改节点的值，-1表示跳过版本检查，其他正数表示如果传入的版本号与当前版本号不一致，则修改不成功，删除是同样的道理。
//		zk.setData("/testRoot", "modify data root".getBytes(), -1);
//		byte[] data = zk.getData("/testRoot", false, null);
//		System.out.println(new String(data));

        //判断节点是否存在
//		System.out.println(zk.exists("/testRoot/children", false));
        //删除节点
//		zk.delete("/testRoot/children", -1);
//		System.out.println(zk.exists("/testRoot/children", false));

        zk.close();
    }
}

````

#### 2）zkClient的api

pom文件
````
<!-- https://mvnrepository.com/artifact/com.github.sgroschupf/zkclient -->
        <dependency>
            <groupId>com.github.sgroschupf</groupId>
            <artifactId>zkclient</artifactId>
            <version>0.1</version>
        </dependency>
````

java代码
````
package com.wtdig;

import org.I0Itec.zkclient.ZkClient;
import org.I0Itec.zkclient.serialize.SerializableSerializer;
import org.apache.zookeeper.CreateMode;
import org.apache.zookeeper.data.Stat;

/**
 * zookeeper的客户端api
 *
 * @author wb-wt261136
 * @version 2018/7/4. 10:07
 */
public class ZookeeperClientDemo {


    public static void main(String[] args) {
        String path = "45.78.9.159:12181";
        ZkClient zkClient = new ZkClient(path, 10000, 10000, new SerializableSerializer());
        System.out.println("zookeeper已经连接");
        User user = new User();
        user.setName("wt11");
        user.setCity("city111");

        // 创建节点
        String message = zkClient.create("/testUserNode5", user, CreateMode.PERSISTENT);
        zkClient.createPersistent("/testUserNode4", "1111122222");
        System.out.println(message);

        System.out.println(">>>>>>>>>>>>>>>>>>>");

        //读取节点数据
        Stat stat = new Stat();
        //User o = zkClient.readData("/testUserNode", stat);
        User o1 = zkClient.readData("/testUserNode/test");
        System.out.println(o1);
        System.out.println(stat);


        System.out.println(">>>>>>>>>>>>>>>>>>>");

        //判断节点是否存在
        boolean exists = zkClient.exists("/testUserNode");
        System.out.println(exists);

        //删除节点
        //删除单个节点
        boolean delete = zkClient.delete("/testUserNode");
        //删除含有子节点的节点
        boolean b = zkClient.deleteRecursive("/test");
        System.out.println(delete);
        System.out.println(b);
        System.out.println(">>>>>>>>>>>>>>>>>>>");
        //更新节点数据
        User user1 = new User();
        user.setName("wt1111");
        user.setCity("city1111");
        zkClient.writeData("/testUserNode/test", user1);
        User o2 = zkClient.readData("/testUserNode/test");
        System.out.println(o2.getCity());
        zkClient.writeData("/testUserNode3", "www1112223333");
        zkClient.close();


    }
}



package com.wtdig;

import org.I0Itec.zkclient.IZkChildListener;
import org.I0Itec.zkclient.ZkClient;
import org.I0Itec.zkclient.serialize.SerializableSerializer;

import java.util.List;

/**
 * 订阅节点的信息改变（创建节点，删除节点，添加子节点）
 */
public class SubscribeChildChanges {
    private static class ZKChildListener implements IZkChildListener {
        /** 
         * handleChildChange： 用来处理服务器端发送过来的通知 
         * parentPath：对应的父节点的路径 
         * currentChilds：子节点的相对路径 
         */  
        public void handleChildChange(String parentPath, List<String> currentChilds) throws Exception {
            System.out.println("节点变动了");
            System.out.println(parentPath);  
            System.out.println(currentChilds.toString());  
              
        }  
          
    }  
      
    public static void main(String[] args) throws InterruptedException {  
        //zk集群的地址  
        String ZKServers = "45.78.9.159:12181";
        ZkClient zkClient = new ZkClient(ZKServers,10000,10000,new SerializableSerializer());
        System.out.println("conneted ok!");  
        /** 
         * "/testUserNode" 监听的节点，可以是现在存在的也可以是不存在的 
         */  
        zkClient.subscribeChildChanges("/testUserNode3", new ZKChildListener());  
        Thread.sleep(Integer.MAX_VALUE);  
    }  
}  


package com.wtdig;

import org.I0Itec.zkclient.IZkDataListener;
import org.I0Itec.zkclient.ZkClient;
import org.I0Itec.zkclient.serialize.SerializableSerializer;

/**
 * 订阅节点的数据内容的变化
 */
public class SubscribeDataChanges {
    private static class ZKDataListener implements IZkDataListener {

        public void handleDataChange(String dataPath, Object data) throws Exception {
            System.out.println("节点数据变动了");
            System.out.println(dataPath + ":" + data.toString());
        }

        public void handleDataDeleted(String dataPath) throws Exception {
            System.out.println("节点数据移除了");
            System.out.println(dataPath);

        }


    }

    public static void main(String[] args) throws InterruptedException {
        //zk集群的地址  
        String ZKServers = "45.78.9.159:12181";
        ZkClient zkClient = new ZkClient(ZKServers, 10000, 10000, new SerializableSerializer());
        System.out.println("conneted ok!");

        zkClient.subscribeDataChanges("/testUserNode4", new ZKDataListener());
        Thread.sleep(Integer.MAX_VALUE);

    }
}  
````

#### 3) cuator框架api

## 五、zookeeper查看工具：

#### 1、Zookeeper数据查看工具ZooInspector
[参考文件](https://blog.csdn.net/liubowin/article/details/77966868?locationNum=6&fps=1)