<h1>一、jsp</h1>
<p>1、错误页面，当程序出错时，可以跳转到错误页面，在jsp中引入errorPage标签，例如：errorPage="errorPageo1.jsp"</p>
<p>一般在项目开发中，会将所有的错误页面统一分配：在web-inf/web.xml中进行错误页面配置</p>
<p>&lt;error-page&gt;</p>
      &nbsp;<p>&lt;error-code&gt;</p>
<p>&lt;/error-page&gt;</p>