##Get Start 快速开始
我们只需要参照下面这段普通的pom.xml文件。
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.axe</groupId>
    <artifactId>test</artifactId>
    <version>0.1</version>
    <packaging>war</packaging>
    
    <properties>
        <jetty.version>9.3.0.M1</jetty.version>
    </properties>

    <dependencies>
        <!-- Axe 核心依赖 0.1是版本 .7是jdk7 -->
        <dependency>
            <groupId>org.axe</groupId>
            <artifactId>axe</artifactId>
            <version>0.1.7</version>
        </dependency>
    	<!-- Apache DBCP 数据源(这是默认数据源，可以自我指定数据源)-->
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-dbcp2</artifactId>
            <version>2.0.1</version>
        </dependency>
    
    	<!-- jetty -->
    	<dependency>
			<groupId>org.eclipse.jetty</groupId>
			<artifactId>jetty-webapp</artifactId>
			<version>${jetty.version}</version>
		</dependency>


		<dependency>
			<groupId>org.eclipse.jetty</groupId>
			<artifactId>jetty-jsp</artifactId>
			<version>${jetty.version}</version>
		</dependency>


        <!-- ######################### java web ################################# -->
		<!-- cross domain 可选，如果不跨域可以去掉 -->

		<dependency>
			<groupId>com.thetransactioncompany</groupId>
			<artifactId>java-property-utils</artifactId>
			<version>1.9.1</version>
		</dependency>

		<dependency>
			<groupId>com.thetransactioncompany</groupId>
			<artifactId>cors-filter</artifactId>
			<version>2.4</version>
		</dependency>

		<!-- java web 基础包 -->
        <!-- Servlet -->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>3.1.0</version>
            <scope>provided</scope>
        </dependency>
        <!-- JSP -->
        <dependency>
            <groupId>javax.servlet.jsp</groupId>
            <artifactId>jsp-api</artifactId>
            <version>2.2</version>
            <scope>provided</scope>
        </dependency>
        <!-- JSTL -->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>jstl</artifactId>
            <version>1.2</version>
            <scope>runtime</scope>
        </dependency>
    </dependencies>

</project>
```
然后更新工程依赖即可。启动工程后，访问 /axe 直接进入控制台，建议线上环境自主配置参数，并关闭控制台访问。  

##IOC
axe的ioc(依赖注入)功能由BeanHelper实现，所有的注入实例也可以从BeanHelper中获取(后面讲到)。axe提供了如下的注解来方便ioc的使用。

- @Controller
- @Component
- @Service
- @Dao
- @Autowired  

具体用法下面会慢慢介绍。

##BeanHelper
可以对全局的ioc托管实例进行获取和操作  
| 方法        | 返回值               | 描述                      |  
| ----------- |:--------------------:| -------------------------:|  
| getBeanMap  | Map<Class<?>,Object> | 获取所有托管中的Bean实例  |  
| getBean     | T                    | 见注释                    |  
| setBean     |                      | 添加实例给BeanHelpler管理 |  
>注.返回类型根据方法传入的参数类型来匹配。可以获取的Bean类型包括@Controller、@Component、@Service、@Dao
注解标注的类，注意@Dao是接口注解并且在框架启动阶段，@Dao注解的实例并不能从BeanHelper中获取到，需要等待框架启动完成才可获取到。


##MVC

##Restful

##Controller Class

##Action Method

##Param

##FileParam

##Data

##View

##Filter
####有顺序的Filter链
####FuckOff

##Interceptor

##Listener

##RedirectorException


##Service

##Table
####Table自建
####主键、联合主键
####如果不需要持久化的方式
####用@ColumnDefine来自定义表字段

##Dao

##Sql and Entity

##Transaction Tns

##事务传播

##DataSourceFactory

##Proxy

##/axe

##Sign In

##Email

##Release Resources

##Aspect Proxy
####begin
####intercept
####before
####after
####error
####end

##框架启动顺序

##内嵌Captain
####axe.captain.captain_host
####axe.captain.my_host
####Captain 实现
####Man 实现
####CaptainHelper 注入
####ManHelper
####Captain 死掉
####组员死掉
####只剩Captain的时候
####只剩一个组员的时候
* 这时候如果有新的组员加入，并且以最后一个组员为Captain，那么最后一个组员会自动变成Captain。
* 如果重启Captain机器了，那么最后一个组员会与Captian失联，因为心跳线程已经停止，所以不会主动联系重启后的Captain，可以通过人工访问最后一个组员的/captain/monitor来激活他的心跳。
####修正Team表
* 正常情况下，如果我们希望修正大家的Team表，只需要修正Captain的就可以了
* 也有情况是，需要修改组员Team表来逼迫组员归属到指定Captain，那么修改具体组员的Team表即可
* 修改方式都是通过PUT方式访问 /captain/teamTable?host=host1&host=host2这样

