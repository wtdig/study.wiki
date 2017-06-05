<h1>一、springmvc国际化案列</h1>
<p>详情链接：<a>http://blog.csdn.net/hj7jay/article/details/51383248</a></p>
<hr/>
<p>项目的访问路径（本地）：http://localhost:8080/springmvctest/hello.html?lang=zh_CN</p>
<p>springmvc的配置文件默认的命名方式和读取路径，web-infox下的 [servlet-name]-servlet.xml;例如：web.xml中配置的前段控制器的servlet-name为springtest;那么springmvc的配置文件名为：springtest-servlet.xml，在WEB-INFO的文件夹下面</p>
<p>如果要自定义springmvc配置文件的路径：需要在web.xml中添加contextConfigLocation，并且配置参数：classpath:自定义的文件名.xml</p>
<h4>1、jar包引入</h4>
<p>导入几个SpringMVC必需的几个jar包</p>
<ol>
 <li>spring-beans-3.2.7.RELEASE.jar</li>
 <li>spring-context-3.2.7.RELEASE.jar</li>
 <li>spring-aop-3.2.7.RELEASE.jar</li>
 <li>spring-core-3.2.7.RELEASE.jar</li>
 <li>commons-logging-1.1.1.jar</li>
 <li>spring-expression-3.2.7.RELEASE.jar</li>
 <li>spring-webmvc-3.2.7.RELEASE.jar</li>
 <li>spring-web-3.2.7.RELEASE.jar</li>
</ol>
<hr/>
<h4>2、配置web.xml</h4>
<p>&lt;web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"</p>
         <p>xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"</p>
         <p>xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee</p>
      <p>http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"</p>
        <p> version="3.1"&gt;</p>
    <p>&lt;servlet&gt;</p>
       <p> &lt;servlet-name&gt;springmvc&lt;/servlet-name&gt;</p>
        <p>&lt;servlet-class&gt;org.springframework.web.servlet.DispatcherServlet&lt;/servlet-class&gt;</p>
        <p>&lt;init-param&gt;</p>
	  <p>&lt;param-name&gt;contextConfigLocation&lt;/param-name&gt;</p>
	  <p>&lt;param-value&gt;classpath:springmvc.xml&lt;/param-value&gt;</p>
	<p>&lt;/init-param&gt;</p>
       <p> &lt;load-on-startup&gt;1&lt;/load-on-startup&gt;</p>
    <p>&lt;/servlet&gt;</p>
   <p> &lt;servlet-mapping&gt;</p>
        <p>&lt;servlet-name&gt;springmvc&lt;/servlet-name&gt;</p>
        <p>&lt;url-pattern&gt;*.html&lt;/url-pattern&gt;</p>
    <p>&lt;/servlet-mapping&gt;</p>  
    <p>&lt;filter&gt;</p>
        <p>&lt;filter-name&gt;characterEncodingFilter&lt;/filter-name&gt;</p>
        <p>&lt;filter-class&gt;org.springframework.web.filter.CharacterEncodingFilter&lt;/filter-class&gt;</p>
       <p> &lt;init-param&gt;</p>
           <p> &lt;param-name&gt;encoding&lt;/param-name&gt;</p>
            <p>&lt;param-value&gt;UTF-8&lt;/param-value&gt;</p>
       <p> &lt;/init-param&gt;</p>
    <p>&lt;/filter&gt;</p>
    <p>&lt;filter-mapping&gt;</p>
       <p>&lt;filter-name&gt;characterEncodingFilter&lt;/filter-name&gt;</p>
        <p>&lt;url-pattern&gt;/*&lt;/url-pattern&gt;</p>
    <p>&lt;/filter-mapping&gt;</p>
<p>&lt;/web-app&gt;</p>
<p></p>