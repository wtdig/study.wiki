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
<h1>二、el</h1>
<p>EL 全名为Expression Language。表达式语言。</p>
<p>EL主要作用：</p>
<p>获取数据：最常用的是从4个域对象获取数据（page,request,session,application(servletContext)）。</p>
<p>EL表达式主要用于替换JSP页面中的脚本表达式&lt;%= %&gt;，以从各种类型的web域 中检索java对象、获取数据。(某个web域 中的对象，
访问javabean的属性、访问list集合、访问map集合、访问数组)</p>
<p>主要替换&lt;%= %&gt;</p>
<p>执行运算：</p>
<p>利用EL表达式可以在JSP页面中执行一些基本的关系运算、逻辑运算和算术运算，以在JSP页面中完成一些简单的逻辑运算。${user==null}</p>
<p>获取web开发常用对象</p>
<p>EL 表达式定义了一些隐式对象，利用这些隐式对象，web开发人员可以很轻松获得对web常用对象的引用，从而获得这些对象中的数据。</p>
<p>调用Java方法</p>
<p>EL表达式允许用户开发自定义EL函数，以在JSP页面中通过EL表达式调用Java类的方法。</p>
<p>获取数据----重各个域对象中</p>
<p>EL表达式主要用于替换JSP页面中的脚本表达式，以从各种类型的web域 中检索java对象、获取数据。</p>
<p>替代掉&lt;%=  %&gt;</p>
<p>(某个web域 中的对象，访问javabean的属性、访问list集合、访问map集合、访问数组)</p>
<p>如果数据是null，把null输出给用户，用户不会理解null是什么意思。所以使用el表达式输出的空字符。</p>
<p>域对象是可以省略的。省略的时候，会自动从page，request，session，application去查询数据。</p>
<p>el的中括号和点的区别：</p>
<p>如果属性或者key出现了特殊字符。使用对象.属性名的时候，就会找不到数据。可以使用[]进行替代
把属性或者key放到中括号中加上双引号 引起来，可以取出数据。</p>