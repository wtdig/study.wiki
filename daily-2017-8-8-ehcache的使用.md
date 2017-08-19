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
