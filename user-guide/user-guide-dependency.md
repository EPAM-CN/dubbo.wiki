[**HOME**](Home) > **用户指南**

### 依赖 Dependencies

Dubbo 采用全 Spring 配置方式，透明化接入应用，对应用没有任何 API 侵入，只需用 Spring 加载 Dubbo 的配置即可，Dubbo 基于 Spring 的 Schema 扩展进行加载。
* The Dubbo employs a full-spring configuration manner, the transparent access application, without any API intrusion., only the configuration of the Dubbo is loaded with the Spring, and the Dubbo is loaded on the basis of the Spring Schema extension. 

如果不想使用 Spring 配置，而希望通过 API 的方式进行调用（不推荐），请参见：[API配置](configuration#api-config)
* If the Spring configuration is not desired, it is desirable to call by API Config(not recommend). See the (API Config) (configuration#api-config)

#### 必需依赖  Required Dependencies

* JDK1.5+ 

    理论上Dubbo可以只依赖JDK，不依赖于任何三方库运行，只需配置使用JDK相关实现策略。
    DUBBO may rely on JDK theoretically, not dependent on the operating of any three-party library, and just the JDK-related implementation policy is required to configure and be used. 

#### 缺省依赖  Default Dependencies 

通过mvn dependency:tree > dep.log命令分析，Dubbo缺省依赖以下三方库：
The command analysis is made through mvn dependency:tree > dep.lo , and Dubbo default depends on the following three-party library: 

```
[INFO] +- com.alibaba:dubbo:jar:2.1.2:compile
[INFO] |  +- log4j:log4j:jar:1.2.16:compile 
[INFO] |  +- org.javassist:javassist:jar:3.15.0-GA:compile
[INFO] |  +- org.springframework:spring:jar:2.5.6.SEC03:compile
[INFO] |  +- commons-logging:commons-logging:jar:1.1.1:compile
[INFO] |  \- org.jboss.netty:netty:jar:3.2.5.Final:compile
```

这里所有依赖都是换照Dubbo缺省配置选的，这些缺省值是基于稳定性和性能考虑的。
The all dependencies here is selected according to Dubbo default config and these default values are based on stability and performance considerations.

* log4j.jar和commons-logging.jar日志输出包。    log4j.jar and commons-logging.jar log output package.
    * 可以直接去掉，dubbo本身的日志会自动切换为JDK的java.util.logging输出。
    * The log of the dubbo can be automatically switched to java.util.logging output of the JDK,so it can be removed directly. 
    * 但如果其它三方库比如spring.jar间接依赖commons-logging，则不能去掉。
    * If in other three-party libraries, for example, spring.jar indirectly relies on commons-logging, and it cannot be removed.
* javassist.jar 字节码生成。 javassist.jar code set generated.
    * 如果`<dubbo:provider proxy="jdk" />`或`<dubbo:consumer proxy="jdk" />`，以及`<dubbo:application compiler="jdk" />`，则不需要。
    * If it is <dubbo:provider proxy="jdk" />`or `<dubbo:consumer proxy="jdk" />`，and <dubbo:application compiler="jdk" />, so the code set is not need to be generated.
* spring.jar 配置解析。the configuration and parsing of spring.jar
    * 如果用ServiceConfig和ReferenceConfig的API调用，则不需要。
    * if it is an API call with ServiceConfig and ReferenceConfig. so the configuration and parsing of spring.jar not required.
* netty.jar 网络传输。the network transmission of netty.jar
    * 如果`<dubbo:protocol server="mina"/>`或`<dubbo:protocol server="grizzly"/>`，则换成mina.jar或grizzly.jar。
    * If it is <dubbo:protocol server="mina"/>`或`<dubbo:protocol server="grizzly"/>, so it needs to change mina.jar or grizzly.jar.
    * 如果`<protocol name="rmi"/>`，则不需要。
    * If it is <protocol name="rmi"/>, so it does not need to change anything.

#### 可选依赖  Optional Dependencies

以下依赖，在主动配置使用相应实现策略时用到，需自行加入依赖。
These dependencies are used when to active configuration using the corresponding implementation policy, and these dependencies is required to be added itself. 

* mina: 1.1.7
* grizzly: 2.1.4
* httpclient: 4.1.2
* hessian_lite: 3.2.1-fixed
* xstream: 1.4.1
* fastjson: 1.1.8
* zookeeper: 3.3.3
* jedis: 2.0.0
* xmemcached: 1.3.6
* jfreechart: 1.0.13
* hessian: 4.0.7
* jetty: 6.1.26
* hibernate-validator: 4.2.0.Final
* zkclient: 0.1
* curator: 1.1.10
* cxf: 2.6.1
* thrift: 0.8.0

JavaEE:

* servlet: 2.5
* bsf: 3.1
* validation-api: 1.0.0.GA
* jcache: 0.4