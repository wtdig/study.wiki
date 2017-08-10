<h4>mybatis动态sql案例:jobId为AarrayList集合类型</h4>
<p>
   select </p>
<p>        * </P>
<p>         from student</P>
<p>     where status = 'NEW' </P>
<p>         and is_deleted = 'n'</P>
<p>         &lt;if test="null != jobIds and jobIds.size > 0"&gt;</P>
<p>            and id not in</P>
<p>             &lt;foreach collection="jobIds" open="(" close=")" separator="," item="ids"&gt;</P>
<p>                 #{ids,jdbcType=BIGINT}</P>
<p>             &lt;/foreach&gt;</P>
<p>         &lt;/if&gt;</P>
