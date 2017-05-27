<h4>一对多的分页查询</h4>
<p>1、表结构
one：id，name,city
more:id,name,city,one_id</p>
<p>2、select o.id,o.name,o.city,m.id,m.name,m.city</P> 
       <p>from (select a.id,a.name,a.city from one a where condition='' order by a.id limit begin,end) o</P>
       <p>left join (select b.id,b.name,b.city,b.one_id from more b where condition='' ) m</P>
       <p>on o.id=m.one_id</p>
<p>实例：mybatis</P>
<p><select id="querySubRuleByCond" resultMap="subRuleTest"></P>
    	<p>select</P>
    		<p>t.id temp_id,t.subject_rule_name,t.bt,t.creator,</P>
    		<p>r.id rule_id,r.accounting_rule_name,r.coa_code,r.rule_condition</P>
    	<p>from</P>
    		  <p>(select a.id,a.creator,a.bt,a.subject_rule_name</P>
    			<p>from sac_accounting_subject_rule a</P>
    			<p>where a.is_deleted = 'n'</P>
    				<p><if test="cond.bt != null"></P>
    					<p>and a.bt in</P>
    					<p><foreach collection="cond.bt" item="item" open="(" close=")" separator=","></P>
    						<p>#{item}</P>
    					<p></foreach></P>
    				<p></if></P>
    				<p><if test="cond.creator != null"></P>
    					<p>and a.creator = #{cond.creator,jdbcType=VARCHAR}</P>
    				<p></if></P>
    				<p><if test="cond.subjectRuleName != null"></P>
    					<p>and a.subject_rule_name = #{cond.subjectRuleName,jdbcType=VARCHAR}</P>
    				<p></if></P>
    				<p><if test="cond.accountingRuleName!=null or cond.coa != null"></P>
    					<p>and exists(select c.id</P>
    									<p>from sac_accounting_rule c</P>
    									<p>where c.is_deleted = 'n'</P>
    									<p>and a.id = c.subject_rule_id</P>
								    	<p><if test="cond.accountingRuleName != null"></P>
								    		<p>and c.accounting_rule_name = #</P>
                                                                         <p>{cond.accountingRuleName,jdbcType=VARCHAR}</P>
								    	<p></if></P>
								    	<p><if test="cond.coa != null"></P>
								    		<p>and c.coa_code = #</P>
                                                                           <p>{cond.coa,jdbcType=VARCHAR}</P>
								    	<p></if>)</P>
    				<p></if></P>
    				<p>order by a.id desc</P>
    				<p><if test="cond.begin != null and cond.pageSize != null"></P>
            			<p>limit #{cond.begin,jdbcType=BIGINT}, #{cond.pageSize,jdbcType=BIGINT}</P>
       				 <p></if>) t</P>
    	<p>left join</P>
    		<p>(select b.id,b.accounting_rule_name,b.coa_code,b.rule_condition,b.subject_rule_id</P>
    			<p>from sac_accounting_rule b</P>
    			<p>where b.is_deleted = 'n'</P>
		    	<p><if test="cond.accountingRuleName != null"></P>
		    		<p>and b.accounting_rule_name = #{cond.accountingRuleName,jdbcType=VARCHAR}</P>
		    	<p></if></P>
		    	<p><if test="cond.coa != null"></P>
		    		<p>and b.coa_code = #{cond.coa,jdbcType=VARCHAR}</P>
		    	<p></if>) r</P>
    	<p>on t.id = r.subject_rule_id</P>
    	<p>order by t.id desc</P>
    <p></select></P>
</P>
<hr>
<h4>cookie\session</h4>
<h4>1、获取cookie</h4>
<p>httpServletRequest  requst  httpServletResponse response</p>
        <p>// 获取cookie</p>
        <p>Cookie[] cookies = request.getCookies();</p>
        <p>for (Cookie cookie : cookies) {</p>
            <p>String name = cookie.getName();</p>
            <p>String value = cookie.getValue();</p>
        <p>}</p>
        <p>//新建一个cookie</p>
        <p>Cookie newCookie = new Cookie("name", "value");</p>
        <p>// 设置生命周期  60单位为秒</p>
        <p>newCookie.setMaxAge(60);</p>
        <p>response.addCookie(newCookie);</p>
<h4>2、获取session</h4>
        <p>//获取session session可以看成一个map的数据结构</p>
        <p>HttpSession session = request.getSession();</p>
        <p>//根据key获取seesion中的值</p>
        <p>session.getAttribute("");</p>
        <p>//向seesion中设置键和值</p>
        <p>session.setAttribute("", "");</p>
        <p>//根据key移除session中的值</p>
        <p>session.removeAttribute("");</p>
        <p>//判断该session是否是一个新的session</p>
        <p>boolean new1 = session.isNew();</p>
        <p>//获取session的key值，一般为JSESSIONID</p>
        <p>String id = session.getId();</p>
<h4>3、session的生效时间</h4>
   <p>session会在请求的时候由tomcat服务器自行创建，并创建一个唯一标识JSESSIONID=“.......”,保存在服务器上，通过cookie技术，将
          JSESSIONID回传到浏览器端，浏览器再次发生请求时，会携带cookie信息（JSESSIONID），去与服务器中的保存的id值去匹配，匹配到后
          取其值，这样就可以从session中获取到值了</p>。
   <p>session默认当没有请求时，超过30分钟就会自动销毁掉，或者服务器关闭，获取手动销毁</p>
  <p> 手动销毁session </p>
        <p>// 手动摧毁session</p>
        <p>session.invalidate();</p>
  <p> 设置session有效时间的方法：</p>
   <p>（1）web.xml中</p>
      <p><session-config> <session-timeout>30</session-timeout> </session-config></p>
   <p>（2）程序中设置</p>
       <p>session.setMaxInactiveInterval(30 * 60);//设置单位为秒，设置为-1永不过期</p>
   <p>（3）tomcat服务器中设置</p>
      <p>tomcat也可以修改session过期时间，在server.xml中定义context时采用如下定义：</p>
       <p><Context path="/livsorder" docBase="/home/httpd/html/livsorder" 　　defaultSessionTimeOut="3600"</p> 
          <p>isWARExpanded="true" 　　isWARValidated="false" isInvokerEnabled="true" 　　isWorkDirPersistent="false"/></p>
  
  <p>三种方式优先级：3<1<2</p>