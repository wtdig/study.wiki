<h1>strtus2的参数封装</h1>
<h4>一、属性驱动</h4>
<p>1、jsp页面上定义数据名称；2、action中使用private String name ;提供set方法</p>
<p>1、jsp页面使用定义数据类型，使用ognl表达式，例如：user.name/user.sex;2、action中使用priavte User user对象进行接受，需要同时提供set和get方法</p>
<h4>二、模型驱动</h4>
<p>1、action实现ModelDriven接口;2、jsp页面定义数据名称，例如：name/sex；3、action中使用model对象,例如：User对象，里面包含private String name /private String sex,在action中使用private User user = new User(),提供获取User的get方法，一定要自己new一个对象</p>
<h5>注意：模型驱动优先于属性驱动封装数据,如果两种方式都存在，则只有在模型驱动无法封装数据的情况下，才会执行属性驱动封装。</h5>
<h4>三、集合类型参数的封装</h4>
<p>1、list类型参数的封装</p>
<p>jsp页面使用ognl表达式的形式,例如：userList[0].name</p>
<p>action中使用private List<User> userList ,在提供一个获取userList的get和set方法</p>
<p>2、map类型参数的封装</p>
<p>jsp页面使用ognl表达式的形式,例如：userMap['aa'].name</p>
<p>action中使用private Map<String,User> userMap ,在提供一个获取userMap的get和set方法</p>
<h4>四、内置转换器</h4>
<p>Struts2内置了常见数据类型多种转换器，如下：</p>
<p>boolean 和 Boolean</p>
<p>char和 Character</p>
<p>int 和 Integer</p>
<p>long 和 Long</p>
<p>float 和 Float</p>
<p>double 和 Double</p>
<p>Date 可以接收 yyyy-MM-dd格式字符串</p>
<p>数组  可以将多个同名参数，转换到数组中</p>
<p>集合  支持将数据保存到 List 或者 Map 集合</p>
<p>例如：爱好：input type="checkbox" name="hobby" value="唱歌" 唱歌</p>
	<p>input type="checkbox" name="hobby" value="游泳"游泳</p>
	<p>input type="checkbox" name="hobby" value="跳舞"跳舞</p>
	<p>input type="submit" value="提交"</p>
<p>可以使用数组接受；private String[] hobby;</p>
<h4>五、自定义的参数类型转换机制</h4>
<p>用户需要对特殊数据进行转换，需自定义转换器，就必须实现ognl.TypeConverter接口，可以采用的编写方式：</p>
<p>编写类 实现 TypeConverter 接口</p>
<p>编写类 继承 DefaultTypeConverter 类</p>
<p>编写类 继承 StrutsTypeConverter 类</p>
<br/>
<p>1、一般使用继承 DefaultTypeConverter 类</p>
<p>以日期格式转换为例子：</p>
<p>该方法有两个层面作用：</p>
<p>实现请求数据，到服务器端属性转换 （String -  Date）</p>
<p>Form数据回显 （需结合struts2 标签） （Date - String ）</p>
<br/>
<p>使用自定义转换器的步骤</p>
<p>1、自定义转换类extend DefaultTypeConverter  com.opensymphony.xwork2.conversion.impl.DefaultTypeConverter;</p>
<p>2、复写public Object convertValue(Object value,Class toType){return "";}方法；其中value为用户输入的内容：为一个String[]数组，toType为要转换的目标类型，使用时，要判断目标类型，在进行转换</p>
<p>3、注册和使用自定义转换器：根据转换器有效的范围，分为局部类型转换器和全局类型转换器两种。局部转换器注册 （只对当前Action生效 ）</p>
<p>局部转换器的配置方法：</p>
<p>在action类所在的包下放置ActionClassName-conversion.properties,ActionClassName为action的类名，后面的-conversion.properties为固定写法。properties文件中书写：要转换的字段的属性名称=类型转换器的全类名，例如：要转换birthday这个字段，那么要转换的字段的属性名称就是birthday</p>
<p>注意：局部转换器是针对属性名进行转换的。当你配置了局部转换期之后，再运行该action，则该属性的字段会自动使用自定义的转换器</p>
<p>全局转换器的配置方法：</p>
<p>在src下放置xwork-conversion.propreties文件，里面的内容为：要转换的类型=类型转换器的全类名。例如：要转换的字段为brithday,属性为Date类型，那么要转换的类型为：java.util.Date</p>
<p>注意：全局转换器是针对类型进行转换的。</p>
<hr/>
<p>转换器的调用优先级</p>
<p>先走自定义，再走默认</p>
<p>自定义转换器的调用优先级：</p>
<p>先局部---》再全局（反过来：局部覆盖了全局）</p>
