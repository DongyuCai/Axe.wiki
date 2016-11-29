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

##IOC怎么支持
axe的ioc(依赖注入)功能由BeanHelper实现，所有的注入实例也可以从BeanHelper中获取(后面讲到)。axe提供了如下的注解来方便ioc的使用。

- @Controller
- @Component
- @Service
- @Dao
- @Autowired  

具体用法下面会慢慢介绍。

##BeanHelper的使用和注意
可以对全局的ioc托管实例进行获取和操作，一般很少用到。  

| 方法        | 返回值               | 描述                      |
| ----------- |:--------------------:| -------------------------:|
| getBeanMap  | Map<Class<?>,Object> | 获取所有托管中的Bean实例  |
| getBean     | T                    | 见注释                    |
| setBean     |                      | 添加实例给BeanHelpler管理 |

>注.返回类型根据方法传入的参数类型来匹配。可以获取的Bean类型包括@Controller、@Component、@Service、@Dao
注解标注的类，注意@Dao是接口注解并且在框架启动阶段，@Dao注解的实例并不能从BeanHelper中获取到，需要等待框架启动完成才可获取到。


##MVC在axe中长什么样
axe推荐的风格是前后端分离，也就是view是前台的事情，后台服务只提供数据，只负责MVC中的Model和Controller。
但是axe也支持完整的MVC，View层可以通过在Controller中返回的结果类型(View.class)来跳转，View.class对象的实例包含一个地址字符串，如果字符串以"/"开头，则表示sendRedirect浏览器端跳转，否则表示forward服务端跳转，同时支持携带参数给jsp页面。
```java
@Controller(basePath = "test")
public class TestController {
    
	@Autowired
	private TestService testService;
	
	@Autowired
	private TestDao testDao;
	
	@Request(value="/bestRequest",method=RequestMethod.GET)
	public Object bestRest(){
		//返回类型可以直接Object，也可以写明具体类型
		return "推荐的风格，可以是Map、List、Json、字符串等等数据格式";
	}
	
	@Request(value="/sendRedirect",method=RequestMethod.GET)
	public View sendRedirect(){
		//浏览器端跳转
		View v = new View("/someOneElse");
		return v;
	}
	
	@Request(value="/forward",method=RequestMethod.GET)
	public View forward(){
		//浏览器端跳转
		View v = new View("someOneElse");
		v.addModel("arg1", "val1");
		return v;
	}
}
```


##Restful
具体定义这里不做解释了，axe对rest请求url中的参数支持如下的解析方式。

- 如 /get/{id}_{name}  中id和name是参数 
- 如 /get_{id}/{name}  也是id和name表示参数
- 参数只能是数字和字母，url只能是数字、字母、下划线和$符

下面是一个比较完整的请求参数事例。
```java
@Request(value="/post{money}/4{id}_{name}",method=RequestMethod.POST)
    public Data postPathParam(
        	@RequestParam("money")Integer money,//如果money是整数，这里就有值，如果是别的，甚至是字符串，就会是null
    		
    		@RequestParam("file")FileParam file1,//单个文件，如果上传的是多文件，只会拿到最后一个
    		@RequestParam("file")Object file2,
    		@RequestParam("file")List<FileParam> filesList1,
    		@RequestParam("file")List<?> filesList2,
    		@RequestParam("file")List filesList3,
    		@RequestParam("file")FileParam[] filesAry1,
    		@RequestParam("file")Object[] filesAry2,
    		
    		@RequestParam("ids")Integer ids,//如果传递的参数是多个，只会拿到最后一个
    		@RequestParam("ids")List<String> idsList1,
    		@RequestParam("ids")List<?> idsList2,
    		@RequestParam("ids")List<Integer> idsList3,
    		@RequestParam("ids")List idsList4,
    		@RequestParam("ids")String[] idsAry1,//如果传递的参数是多个，会用","拼接
    		@RequestParam("ids")Integer[] idsAry2,
    		@RequestParam("ids")Double[] idsAry3,
    		@RequestParam("ids")Object[] idsAry4,
    		
    		@RequestParam("name")String name1,
    		@RequestParam("name")Object name2,
    		@RequestParam("name")List<String> nameList1,
    		@RequestParam("name")List<?> nameList2,
    		@RequestParam("name")List nameList3,
    		@RequestParam("name")String[] nameAry1,
    		@RequestParam("name")Object[] nameAry2,
    		
    		HttpServletRequest request,
    		HttpServletResponse response,
    		Param param,
    		Map<String,String> body,
    		String otherParam){//这里总是null，如果有人这么写，那只能在别的地方手工调用这个方法时候传值了，框架不会映射的。
    	System.out.println("postPathParam");
//    	Data data = analysisParam(param);
        return null;
    }
 
```
> 需要注意的是，不允许两条完全一样的url存在。

##Controller Class
略

##Action Method
目前支持POST、DELETE、PUT、GET四种。在其他场景下需要HEAD、OPTION等类型可以自行扩展。

##Param
略

##FileParam
略

##Data
略

##View
略

##Filter
过滤器用以过滤请求，在过滤的过程中判断是否需要继续往下跳转直至Controller。

| 方法          | 返回值               | 描述                                    |
| ------------- |:--------------------:| ---------------------------------------:|
| setLevel      | int                  | 过滤器层级，按递增排列，数字小的先执行  |
| setMapping    | Pattern              | 设置url匹配规则                         |
| setNotMapping | Pattern              | 设置url匹配的集合中，需要排除的url规则  |

> setMapping可以设置 "^.*$" 来匹配所有，再加一个setNotMapping设置 "login"来放开登录，就实现了简单的权限过滤。

####有顺序的Filter链
过滤器有顺序，框架启动后每个action上都有一个过滤器列表。
####FuckOff
上面说可以通过setNotMapping来排除不需要过滤的url(从需要过滤的url集合中)，这适合需要排除的url不止一个的情况。我们也可以在Controller的方法上直接使用@FilterFuckOff来排除指定的Filter，在有些场景下更方便。

##Interceptor
拦截器需要指定在Controller或者Controller方法上，才会工作。

##Listener
监听器在系统启动时候会被执行。

##RedirectorException
在系统的任何地方抛出这个异常给框架，框架会执行跳转命名，地址在异常对象中指定，并且可以携带参数。

##Service
Service在大部分情况下都与Component一样，但是@Tns事务控制只在@Service下有效。

##Table
####Table自建
可以配置参数jdbc.auto_create_table来自动创建表结构。如果表结构已经存在则不会创建，即便字段有变化，需先要手动删除表。
axe只会创建带有@Table注解的Entity表结构，并且可以指定数据库多个。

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

