<h1>一、过滤器filter</h1>
<h4>参考资料：http://note.youdao.com/noteshare?id=cc6fbb5b3910aa82defe6c555cafe668</h4>
<p>快速入门小节:</p>
<p>1: 过滤器对象创建 容器一旦启动就会直接创建过滤器对象</p>
<p>2: 过滤器是否执行doFilter 方法 由web.xml 配置<url-pattern> 决定 (过滤器有效性)</p>
<p>3: 过滤器核心方法doFilter 默认拦截所有后续资源!</p>
<p>4: url -pattern  配置类似servlet url 配置 但是可以出现多个<url-pattern> 标签!</p>