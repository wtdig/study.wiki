<h4>一、控制台监控连接数据库发出sql信息</h4>
<p>1、在log4j的日志配置文件中，配置以下信息:</p>
<p>log4j.rootLogger=DEBUG, stdout </p>
<p>log4j.logger.org.mybatis=DEBUG </p>
<p>log4j.appender.stdout=org.apache.log4j.ConsoleAppender</p> 
<p>log4j.appender.stdout.layout=org.apache.log4j.PatternLayout </p>
<p>log4j.appender.stdout.layout.ConversionPattern=%5p %d %C: %m%n</p>

<h4>二、mysql数据库开启log日志，查看日志</h4>
<p>1、打出mysql的按照路径，找到my.ini文件</p>
<p>2、打开my.ini文件，在文件后面添加以下内容：</p>
<p>#Enter a name for the binary log. Otherwise a default name will be used. </p>
<p>#log-bin= </p>
<p>#Enter a name for the query log file. Otherwise a default name will be used. </p>
<p>log="D:/logquery/my.log" </p>
<p>#Enter a name for the error log file. Otherwise a default name will be used. </p>
<p>#log-error= </p>
<p>#Enter a name for the update log file. Otherwise a default name will be used. </p>
<p>#log-update= </p>
<p>3、以上配置，是打开log的，在D:/logquery/my.log可以查看日志</p>
<p>4、桌面右击有的电脑，管理，打开服务及应用程序下的服务，找到mysql，重启下服务</p>