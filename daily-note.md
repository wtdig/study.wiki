一、2017-6-1
<hr/>
<ol>
<li>jsp </li>
<li>jstl</li>
<li>el</li>
<li>ongl</li>
</ol>
https://zhuanlan.zhihu.com/p/22112669?refer=passer

http://edu.csdn.net/

我也推荐一个经常去的网站 http://www.javaxxz.com 。
<hr/> 
<ol>
<li>redis</li>
</ol>
<hr/> 
<ol>
<li>solr</li>
</ol>
<hr/> 
<ol>
<li>dubbo</li>
</ol>
<p>spring技术内幕：http://note.youdao.com/noteshare?id=1a8a747f0ef7868c383acd6c69a86d5c</p>
<p>缓存技术</p>
<hr>
<h4>编码规范-2017/07/17</h4>
<p>1、需要使用构造函数时，首先考虑能否使用静态工厂替代</p>
<p>2、判断语句，if里面的代码块为正常情况下的代码、else为不正常的代码</p>
<hr/>
<h4>抽象、接口</h4>
<p>抽象类和抽象方法：抽象类不能被实例化，需要继承的子类进行实例化；子类实现抽象类的抽象方法；一个类中有抽象方法，那么这个类而是抽象类；抽象类关注的是事物的共性，抽取出来；</p>
<p>例如：电视机、收音机、冰箱、空调；他们抽象的类为：电器类，抽象的电器类中定义抽象的显示方法，那么各自的子类继承抽象的电器类时，实现各自的抽象方法</p>
<p>接口：更关注操作：比如：一个人，他有很多行为：吃饭、抽烟，那么他就实现相应的接口，实现相应的方法</p>

<p>编码抽象类的规范：</p>
<p>(1)抽象类命名应以Abstract或Base开头;</p>
<p>(2)抽象方法必须使用javadoc注释。</p>