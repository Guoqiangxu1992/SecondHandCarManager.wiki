jdbc.properties

jdbc.driverClassName=com.mysql.jdbc.Driver
jdbc.url=jdbc:mysql://localhost:3306/Second_hand?useUnicode=true&amp;characterEncoding=UTF8&amp;allowMultiQueries=true
jdbc.username=root
jdbc.password=563102
jdbc.initialSize=1
jdbc.maxActive=50
jdbc.filters: stat
jdbc.maxWait: 60000
jdbc.minIdle: 10
jdbc.maxIdle: 15
jdbc.timeBetweenEvictionRunsMillis: 60000
jdbc.minEvictableIdleTimeMillis: 300000
jdbc.validationQuery: SELECT 'x'
jdbc.testWhileIdle: true
jdbc.testOnBorrow: false
jdbc.testOnReturn: false
jdbc.maxOpenPreparedStatements: 20
jdbc.removeAbandoned: true
jdbc.removeAbandonedTimeout: 1800
jdbc.logAbandoned: true

<context:property-placeholder location="classpath:properties/jdbc.properties" ignore-unresolvable="true"/>
	<!-- 阿里 druid 数据库连接池 -->  
  <bean id = "dataSource" class = "com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method = "close" >    
       <!-- 数据库基本信息配置 -->  
       <property name = "url" value = "${jdbc.url}" />    
       <property name = "username" value = "${jdbc.username}" />    
       <property name = "password" value = "${jdbc.password}" />    
       <property name = "driverClassName" value = "${jdbc.driverClassName}" />    
       <property name = "filters" value = "${jdbc.filters}" />    
        <!-- 最大并发连接数 -->  
       <property name = "maxActive" value = "${jdbc.maxActive}" />  
       <!-- 初始化连接数量 -->  
       <property name = "initialSize" value = "${jdbc.initialSize}" />  
       <!-- 配置获取连接等待超时的时间 -->  
       <property name = "maxWait" value = "${jdbc.maxWait}" />  
       <!-- 最小空闲连接数 -->  
       <property name = "minIdle" value = "${jdbc.minIdle}" />    
       <!-- 配置间隔多久才进行一次检测，检测需要关闭的空闲连接，单位是毫秒 -->  
       <property name = "timeBetweenEvictionRunsMillis" value ="${jdbc.timeBetweenEvictionRunsMillis}" />  
       <!-- 配置一个连接在池中最小生存的时间，单位是毫秒 -->  
       <property name = "minEvictableIdleTimeMillis" value ="${jdbc.minEvictableIdleTimeMillis}" />    
       <property name = "validationQuery" value = "${jdbc.validationQuery}" />    
       <property name = "testWhileIdle" value = "${jdbc.testWhileIdle}" />    
       <property name = "testOnBorrow" value = "${jdbc.testOnBorrow}" />    
       <property name = "testOnReturn" value = "${jdbc.testOnReturn}" />    
       <property name = "maxOpenPreparedStatements" value ="${jdbc.maxOpenPreparedStatements}" />  
       <!-- 打开 removeAbandoned 功能 -->  
       <property name = "removeAbandoned" value = "${jdbc.removeAbandoned}" />  
       <!-- 1800 秒，也就是 30 分钟 -->  
       <property name = "removeAbandonedTimeout" value ="${jdbc.removeAbandonedTimeout}" />  
       <!-- 关闭 abanded 连接时输出错误日志 -->     
       <property name = "logAbandoned" value = "${jdbc.logAbandoned}" />  
  </bean>  


配置监控：
  <!-- 连接池 启用 Web 监控统计功能    start-->  
  <filter >  
     <filter-name >DruidWebStatFilter</filter-name >  
     <filter-class >com.alibaba.druid.support.http.WebStatFilter</filter-class >  
     <init-param >  
         <param-name >exclusions</param-name>  
         <param-value >*. js ,*. gif ,*. jpg ,*. png ,*. css ,*. ico ,/ druid /*</param-value >  
     </init-param >  
  </filter >  
  <filter-mapping >  
     <filter-name >DruidWebStatFilter</filter-name >  
     <url-pattern >/*</url-pattern >  
  </filter-mapping >  
  <servlet >  
     <servlet-name >DruidStatView</servlet-name >  
     <servlet-class >com.alibaba.druid.support.http.StatViewServlet</servlet-class >  
  </servlet >  
  <servlet-mapping >  
     <servlet-name >DruidStatView</servlet-name >  
     <url-pattern >/druid/*</url-pattern >  
  </servlet-mapping >  
  <!-- 连接池 启用 Web 监控统计功能    end--> 

访问界面：
http://localhost:8086/SecondHandCarManager/druid/index.html



