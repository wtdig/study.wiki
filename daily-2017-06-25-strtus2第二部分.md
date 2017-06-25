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