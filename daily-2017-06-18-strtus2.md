<h1>struts2</h1>
<h4>一、struts的核心配置文件</h4>
<ol>
<li>xml配置struts2的过滤器，filter== StrutsPrepareAndExecuteFilter</li>
<li>配置struts.xml文件：pakage action result</li>
<ol>
<hr/>
<h4>二、struts的ACTION书写形式</h4>
<ol>
<li>实现action的接口 implements Action</li>
<li>继承actionsupport基类 extends ActionSupport 手动覆写execute方法</li>
</ol>
<hr/>
<h4>三、struts的ACTION的执行方式的配置方法</h4>
<ol>
<li>没有metod,默认执行execute方法；通过struts.xml中的method方法指定执行方法</li>
<li>通过struts.xml中的method方法指定执行方法,不过使用通配符</li>
<li>动态方法调用， 效果类似通配符玩法，在配置action时无需配置method,需要开启动态方法调用的常量：DynamicMethodInvocation</li>
</ol>
<hr/>
<h4>四、Action使用Servlet相关API</h4>
<ol>
<li>间接调用:ActionContext 类====//静态方法获得上下问对象context  ActionContext context = ActionContext.getContext();</li>
<li>直接调用：implements ServletRequestAware实现接口，进行注入；private HttpServletRequest request;</li>
<li>直接调用：通过ServletActionContext 类的静态方法，直接获取Servlet API </li>
</ol>
<h4>五、result结果集的使用</h4>
