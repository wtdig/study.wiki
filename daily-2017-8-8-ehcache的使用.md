<h2>一、ehcache的使用详解</h2>
<p>1、ehcache是java进程的缓存框架;</p>
<p>2、ehcache一般用作hibernate和mybatis的二级缓存</p>
<p>3、举例：mybatis与ehcache的整合</p>
<p>导入：</p>
<p>                &lt;!-- ehcache与spring集成 --&gt;                                      </P>
<p>		&lt;dependency&gt;                                                         </p>
<p>			&lt;groupId&gt; org.mybatis&lt;/groupId&gt;                        </p>
<p>			&lt;artifactId&gt; mybatis-ehcache&lt;/artifactId&gt;              </p>
<p>			&lt;version&gt; 1.0.0&lt;/version&gt;                              </p>
<p>		&lt;/dependency&gt;                                                        </p>
<p>		&lt;dependency&gt;                                                         </p>
<p>			&lt;groupId&gt; net.sf.ehcache&lt;/groupId&gt;                     </p>
<p>			&lt;artifactId&gt; ehcache-core&lt;/artifactId&gt;                 </p>
<p>			&lt;version&gt; 2.6.6&lt;/version&gt;                              </p>
<p>		&lt;/dependency&gt;                                                           </p>
<p>配置ehcache.xml的文件，注意：excache.xml的内容要与ehcache引入的jar包一致</p>
<p>在mapper.xml中添加：</p>
<p> &lt;!-- 以下两个标签二选一,第一个可以输出日志,第二个不输出日志 --&gt;  <p>
<p>    &lt;cache type="org.mybatis.caches.ehcache.LoggingEhcache" /&gt;  <p>
<p>    &lt;cache type="org.mybatis.caches.ehcache.EhcacheCache" />&gt;  <p>
<hr/>
<h4>注释：</h4>
<p>mybatis的二级缓存的开关是否开启都不影响以上配置的缓存</p>
<p>以上配置的ehcache缓存，当使用select语句是会缓存，其他的语句都会清除缓存</p>
<p>验证配置的缓存是否有效:在同一个方法里面，2次调用查询语句(一个方法里面2次调用查询语句)；注意：当在一个方法里调用一次查询语句，在该方法再次执行该查询语句，是不会缓存，是会发出语句的，ehcache在本案例中，作为mybatis的二级缓存，只能在同一个sessionfactory中有效</p>

