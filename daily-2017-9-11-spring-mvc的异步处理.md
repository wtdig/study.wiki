<h2>spring mvc的异步处理</h2>
<p>使用场景:1.web服务器能创建的最大线程数往往是有限制的，如果当前访问量比较大，而处理逻辑比较耗时，这时可用的web线程数就会减少，此时把处理交给其他非web线程来处理，就可以腾出更多可用的web线程供其他访问使用，也就是说可以增大吞掉量。2.还可以方便的模拟长连接，如long polling .</p>
<p>springmvc 3.2开始就支持servlet3.0的异步请求。平常我们请求一个controller一般都是同步的，如果在代码执行中，遇到耗时的业务操作，那servlet容器线程就会被锁死，当有其他请求进来的时候就会受堵了。</p>

<p>springmvc3.2之后支持异步请求，能够在controller中返回一个Callable或者DeferredResult。当返回Callable的时候，大概的执行过程如下：</p>

<p>当controller返回值是Callable的时候，springmvc就会启动一个线程将Callable交给TaskExecutor去处理</p>

<p>然后DispatcherServlet还有所有的spring拦截器都退出主线程，然后把response保持打开的状态</p>

<p>当Callable执行结束之后，springmvc就会重新启动分配一个request请求，然后DispatcherServlet就重新调用和处理Callable异步执行的返回结果，然后返回视图</p>

<p>DeferredResult的执行过程和Callable差不多，唯一不同的时候，DeferredResult是由应用程序其他线程执行返回结果，而Callable是由</p><p>TaskExecutor执行返回结果。</p>
<h4>使用步骤：</h4>
<p>1.需要在web.xml加上servlet3.0的scheme库，http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"
version="3.0"</p>
<p>2、在web.xml的servlet还有filter添加<asyncsupported>true</async-supported>子节点，注意servlet和filter都需要加上，否则报错</p>
<p>3、然后就可以在controller中执行异步请求了,利用Callable执行异步请求，并返回视图：代码如下：</p>
<p>@RequestMapping("/mvc25")</p>
public Callable&lt;String&gt; mvc25() {

    return new Callable<String>() {
        @Override
        public String call() throws Exception {
             Thread.sleep(2000);
             return "task/task";
        }
    };

}
<p>4、可以自定义客户端超时间</p>
<p>@RequestMapping("/mvc27")</p>
<p>@ResponseBody</p>
public WebAsyncTask&lt;String&gt; mvc27() {

    Callable<String> callable = new Callable<String>() {
        @Override
        public String call() throws Exception {
            Thread.sleep(10000);
            return "hello task";
        }
    };

    return new WebAsyncTask<String>(10000, callable);
}
<p>5、异常的处理：如果在线程的执行过程中，遇到异常，处理过程和普通请求的一样，你可以用@ExceptionHandler来处理或者定义全局的HandlerExceptionResolver来处理</p>
<p>@RequestMapping("/mvc28")</p>
<p>@ResponseBody</p>
public Callable&lt;String&gt; mvc28() {

    Callable<String> callable = new Callable<String>() {
        @Override
        public String call() throws Exception {
            Thread.sleep(2000);
            throw new RuntimeException();
        }
    };

    return callable;

}

<p>@ExceptionHandler(RuntimeException.class)</p>
<p>@ResponseBody</p>
public JSONObject handlerException(){

    JSONObject jsonObject = new JSONObject();
    jsonObject.put("aaa", 123);

    return jsonObject ;
}
<p>6、还可以通过返回DeferredResult返回，DeferredResult的作用是返回一个实例给其他线程来处理这个异步请求。</p>
<p>@RequestMapping("/mvc29")</p>
<p>@ResponseBody</p>
public DeferredResult&lt;String&gt; mvc29() {

    DeferredResult<String> deferredResult = new DeferredResult<String>();
    dealInOtherThread(deferredResult);
    return deferredResult;

}
<p></p>
private void dealInOtherThread(DeferredResult<String> deferredResult) {
    try {
        Thread.sleep(2000);
    } catch (InterruptedException e) {
        // TODO Auto-generated catch block
        e.printStackTrace();
    }

    deferredResult.setResult("hello task");
}
<p>dealInOtherThread处理完成，setResult的时候就会触发springmvc分配一个request到DispatcherServlet，然后DispatcherServlet处理DeferredResult的返回结果，并返回视图。</p>
<p>DeferredResult还提供了其他返回来处理线程请求，例如onTimeout(Runnable) 还有onCompletion(Runnable)，onTimeout可以注册一个线程回调，当请求延时的时候的回调函数，onCompletion可以注册一个请求完成的回调函数。</p>