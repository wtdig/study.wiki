<h1>strtus2的参数封装</h1>
<h4>一、属性驱动</h4>
<p>1、jsp页面上定义数据名称；2、action中使用private String name ;提供set方法</p>
<p>1、jsp页面使用定义数据类型，使用ognl表达式，例如：user.name/user.sex;2、action中使用priavte User user对象进行接受，需要同时提供set和get方法</p>
<h4>二、模型驱动</h4>
<p>1、action实现ModelDriven接口;2、jsp页面定义数据名称，例如：name/sex；3、action中使用model对象,例如：User对象，里面包含private String name /private String sex,在action中使用private User user = new User(),提供获取User的get方法，一定要自己new一个对象</p>
<h5>注意：模型驱动优先于属性驱动封装数据,如果两种方式都存在，则只有在模型驱动无法封装数据的情况下，才会执行属性驱动封装。</h5>