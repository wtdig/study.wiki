<h1>类加载器读取classpath路径下的资源文件（按行读取）</h1>
<h4>举例</h4>
               <p>//获取类加载器读取文件资源的方法演示</p>
		<p>ClassLoader classLoader = SpringFilter.class.getClassLoader();</p>
		<p>InputStream resourceAsStream = classLoader.getResourceAsStream("classpath路径下的资源位置");</p>
		<p>//按照行读取资源</p>
		<p>BufferedReader bufferedReader = new BufferedReader(new InputStreamReader(resourceAsStream));</p>
		<p>String line = null;</p>
		<p>try {</p>
		<p>	while((line=bufferedReader.readLine())!=null){</p>
		<p>		//处理
		<p>		System.out.println(line);</p>
		<p>	}</p>
	    <p>	} catch (IOException e) {</p>
		<p>	e.printStackTrace();</p>
	     <p>}finally {</p>
		<p>	try {</p>
		<p>		bufferedReader.close();</p>
		<p>	} catch (IOException e) {</p>
		<p>		// TODO Auto-generated catch block</p>
		<p>		e.printStackTrace();</p>
		<p>	}</p>
	     <p>}</p>