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
<p>通过JSP的taglib指令把封装的Java代码的标签先进入到JSP页面:</p>
<p>&lt;%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%&gt;</p>
<p>在taglib指令中的属性：</p>
<p>uri：是当前标签对应的Java代码封装之后的名称空间，唯一</p>
<p>prefix：它是当前在页面上可以使用的标签的前缀</p>
<hr/>
<p>3、jsp的9大内置对象</p>
<p>JSP的内置对象9个：</p>
<p>这9个内置对象，可以在JSP翻译之后的对应的Java源代码的service方法中找到：</p>
<p>HttpServletRequest   request    请求---容器对象</p>
<p>HttpServletResponse  response  响应</p>
<p>HttpSession session   session  容器对象（会话内使用）</p>
<p>ServletContext       application     表示当前项目对象（全局的）---容器对象</p>
<p>ServletConfig config   专门获取当前这个Servlet（jsp）的配置信息</p>
<p>Object page = this  它表示的是当前那个JSP页面对象（翻译之后就是一个Servlet程序，这个page本身就是一个Servlet，但是由于在翻译之后赋值给了Object类型，导致不能使用使用Servlet中的功能）。后期把它当作（jsp）第四个容器使用。------不建议使用</p>
<p>PageContext pageContext  它表示的是当前jsp页面的上下文。它的主要功能之一就是可以获取到JSP页面上的其他八个内置对象。</p>
<p>Throwable exception  主要是表示当前JSP页面上的异常信息的----必须该页面标记了是错误页面。</p>
<p>JspWriter out  它相应于我们在Servlet中使用的response.getWrite</p>
<p>域对象的范围</p>
<p>page：代表当前（当前的jsp，或者servlet）数据范围，保存数据到当前页面。数据只能在当前页面使用。</p>
<p>其他的页面或者是servlet是不能够取出page中的数据的。</p>
<p>page  &gt;  request  &gt;  session  &gt; ServletContext(application)</p>
<p>page:最小只是自己可以使用</p>
<p>request：一次请求可以使用</p>
<p>session：一次回话可以使用</p>
<p>application：整个项目运行过程中可以使用</p>
<p>常用request。</p>