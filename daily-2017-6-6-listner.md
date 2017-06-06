<h1>一、监听器 listner</h1>
<h4>参考资料：http://note.youdao.com/noteshare?id=cc6fbb5b3910aa82defe6c555cafe668</h4>
<p>监听器就是一个java程序，功能是监听另一个java对象变化（方法调用、属性变更）</p>
<p>监听的对象 ---> 服务器创建对象. request  response  servlet  session  servletContext  pageContext.....</p>
<p>Servlet监听器(接口)</p>
<p>第一类：监听三个数据范围对象（request、session、ServletContext）的创建和销毁监听器</p>
<p> ServletContextListener  监听ServletContext 对象的创建和销毁...</p>
 <p>HttpSessionListener    监听session 创建和销毁</p>
 <p>ServletRequestListener 监听request 对象创建和销毁 </p>

<p>第二类：监听三个数据范围对象中属性变更(增加、替换、删除)的监听器</p>
 <p> setAttribute()  removeAttribute()</p>
 <p>ServletContextAttributeListener, 监听ServletContext 对象属性的变更 </p>
 <p>HttpSessionAttributeListener   监听session  对象属性变更</p>
 <p>ServletRequestAttributeListener  监听request对象的属性变更</p>