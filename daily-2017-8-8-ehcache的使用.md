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
<p>		&lt;/dependency>                                                           </p>
