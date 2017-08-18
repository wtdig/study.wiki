<h4>spring 的aop编程</h4>
<h5>一、spring aop编程术语</h5>
<p>1、连接点：目标类的方法</p>
<p>2、切入点：需要增强目标类的方法</p>
<p>3、通知：需要增强的具体功能实现，就是目标方法需要怎样增强</p>
<p>4、切面：将需要增强目标类的方法，进行怎样的增强，整合起来</p>
<p>5、织入：将切面放入需要代理的类里面，生成一个代理对象的过程</p>
<p>6、举例说明：小明吃早餐，上班。</p>
<p>目的对象：小明;连接点：吃早餐，上班；切入点：吃早餐（吃早餐进行增强，上班不进行增强，所有只有吃早餐是切入点）；通知：自定义增强的方法（比如：前置通知，先付钱的方法）；</p>
<p>这样之后，就是，小明在吃早餐这个方法之前会先去执行先付钱的方法</p>
<hr/>
<h5>二、spring 内部实现aop的方法，有两种</h5>
<p>1、一种是：采用jdk的动态代理;一种是：采用cglib的动态代理</p>
<p>2、spring在选择代理方式时，如果一个类有接口，那么spring优先采用jdk的动态代理去代理这个类，如果一个类没有接口，那么spring采用cglib的动态代理去代理这个类</p>
<p>3、因为，采用jdk的动态代理，是基于接口的动态代理,该类必须有接口才可以代理,目标对象和代理类都实现了该接口，目标对象和代理类是兄弟关系；采用cglib动态代理，是基于类的动态代理，该类无需有接口，生成的代理类是目标对象类的子类，也就是，目标对象与代理对象是父子关系</p>
<hr/>
<h5>三、切面编程的框架</h5>
<p>1、实现spring的aop的切面编程，有2个框架可以选择：一个是:采用传统的aop进行切面编程，使用的aop的aopalliance-1.0.jar和spring-aop-3.2.12.RELEASE.jar，就是aop联盟；另一个是：采用aspectj的框架进行切面编程,aspectjweaver-1.6.8.jar和spring-aspects-3.2.12.RELEASE.jar</p>
<p>2、区别：采用传统aop切面编程,想要进行前置、后置通知等其他的方式，必须实现相应的通知类型接口；而采用aspectj的切面编程，只需简单定义一个类就行，无需其他接口</p>
<hr/>
<h5>四、切入点语法表达式</h5>
<p>切入点表达式的语法整理如下：</p>
<p>1、bean(bean Id/bean name) </P>
<p>例如 bean(customerService) 增强customerService的bean中所有方法 </P>
<p>2、execution(&lt;访问修饰符&gt;?&lt;返回类型&gt;空格&lt;方法名&gt;(&lt;参数&gt;)&lt;异常&gt;?)</p>
<p>例如： </P>
<p>execution(* cn.itcast.spring.a_jdkproxy.CustomerServiceImpl.*(..)) 增强bean对象所有方法</P>
<p>execution(* cn.itcast.spring..*.*(..)) 增强spring包和子包所有bean所有方法</P>
<p>提示：最灵活的 </P>
<p>3、within(包.类) </P>
<p>例如： within(cn.itcast.spring..*) 增强spring包和子包所有bean“所有方法 ”</P>
<p>4、this(完整类型)/target(完整类型)</P>
<p>this对某一个类-（代理对象有效），target对代理对象无效(只对目标对象有效) </P>
<p>例如： this(cn.itcast.spring.a_jdkproxy.CustomerServiceImpl) 增强类型所有方法（对代理对象有效）</P>

<p>【AspectJ类型匹配的通配符】</P>
<p>*：匹配任何数量字符；</P>
<p>..：匹配任何数量字符的重复，如在类型模式中匹配任何数量子包；而在方法参数模式中匹配任何数量参数。</P>
<p>+：匹配指定类型的子类型；仅能作为后缀放在类型模式后边。</p>

<hr/>
<h5>配置步骤</h5>
<p>1、确定目标对象</p>
<p>2、配置通知方法</p>
<p>3、配置切面:切入点的规则,引入通知</p>