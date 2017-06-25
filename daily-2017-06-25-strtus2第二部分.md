<h1>strtus2的参数封装</h1>
<h4>一、属性驱动</h4>
<p>1、jsp页面上定义数据名称；2、action中使用private String name ;提供set方法</p>
<p>1、jsp页面使用定义数据类型，使用ognl表达式，例如：user.name/user.sex;2、action中使用priavte User user对象进行接受，需要同时提供set和get方法</p>
<h4>二、模型驱动</h4>