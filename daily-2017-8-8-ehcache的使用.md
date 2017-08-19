<h2>一、ehcache的使用详解</h2>
<p>1、ehcache是java进程的缓存框架;</p>
<p>2、ehcache一般用作hibernate和mybatis的二级缓存</p>
<p>3、举例：mybatis与ehcache的整合</p>
<p>导入：
                &lt;!-- ehcache与spring集成 --&gt;
		<dependency>
			<groupId>org.mybatis</groupId>
			<artifactId>mybatis-ehcache</artifactId>
			<version>1.0.0</version>
		</dependency>
		<dependency>
			<groupId>net.sf.ehcache</groupId>
			<artifactId>ehcache-core</artifactId>
			<version>2.6.6</version>
		</dependency>
</p>