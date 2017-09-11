<h2>spring mvc的异步处理</h2>
<p>springmvc 3.2开始就支持servlet3.0的异步请求。平常我们请求一个controller一般都是同步的，如果在代码执行中，遇到耗时的业务操作，那servlet容器线程就会被锁死，当有其他请求进来的时候就会受堵了。</p>

<p>springmvc3.2之后支持异步请求，能够在controller中返回一个Callable或者DeferredResult。当返回Callable的时候，大概的执行过程如下：</p>

<p>当controller返回值是Callable的时候，springmvc就会启动一个线程将Callable交给TaskExecutor去处理</p>

<p>然后DispatcherServlet还有所有的spring拦截器都退出主线程，然后把response保持打开的状态</p>

<p>当Callable执行结束之后，springmvc就会重新启动分配一个request请求，然后DispatcherServlet就重新调用和处理Callable异步执行的返回结果，然后返回视图</p>

<p>DeferredResult的执行过程和Callable差不多，唯一不同的时候，DeferredResult是由应用程序其他线程执行返回结果，而Callable是由</p><p>TaskExecutor执行返回结果。</p>