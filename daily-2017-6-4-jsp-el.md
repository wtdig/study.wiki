<h1>一、jsp</h1>
<p>详情链接：<a>http://note.youdao.com/noteshare?id=95fef99c1008c36c19a41a9e28942eeb</a></p>
<p>1、错误页面，当程序出错时，可以跳转到错误页面，在jsp中引入errorPage标签，例如：errorPage="errorPageo1.jsp"</p>
<p>一般在项目开发中，会将所有的错误页面统一分配：在web-inf/web.xml中进行错误页面配置</p>
<p>&lt;error-page&gt;</p>
<p>错误码</p>
<p>&lt;error-code&gt;500&lt;/error-code&gt;</p>
<p>跳转的错误页面路径</p>
<p>&lt;location&gt;/jsp/errorpage01.jsp&lt;/location&gt;</p>
<p>&lt;/error-page&gt;</p>
<hr/>
<p>2、taglib</p>
<p>通过JSP的taglib指令把封装的Java代码的标签先进入到JSP页面:&lt;%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%&gt;</p>