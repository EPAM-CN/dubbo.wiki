[**HOME**](Home) > **用户指南**

### 注册中心参考手册　Registry Reference Manual

推荐使用Zookeeper注册中心  It is recommended to use the zookeeper registry.

#### Multicast注册中心 Multicast Registry

不需要启动任何中心节点，只要广播地址一样，就可以互相发现。组播受网络结构限制，只适合小规模应用或开发阶段使用。组播地址段: 224.0.0.0 - 239.255.255.255
 Any central node is required to be started, and as long as the broadcast address is the same, mutual discovery can be achieved.. The multicast is limited by network structure, and the method is only suitable for small-scale application or development stage. The address block:224.0.0.0 - 239.255.255.255

[[/user-guide/images/multicast.jpg]]

0. 提供方启动时广播自己的地址。
* The provider broadcasts its address when started 
0. 消费方启动时广播订阅请求。
* When the consumer is started, the subscription request is broadcast
0. 提供方收到订阅请求时，单播自己的地址给订阅者，如果设置了unicast=false，则广播给订阅者。
* When the provider receives the subscription request, the address of the user is unicast to the subscriber, if the unicast=false is set, then broadcasting to the subscriber 
0. 消费方收到提供方地址时，连接该地址进行RPC调用。
* When the consumer receives the provider address, then connecting this address to perform RPC call.
```xml
<dubbo:registry address="multicast://224.5.6.7:1234" />
```

或

```xml
<dubbo:registry protocol="multicast" address="224.5.6.7:1234" />
```

为了减少广播量，Dubbo缺省使用单播发送提供者地址信息给消费者，如果一个机器上同时启了多个消费者进程，消费者需声明unicast=false，否则只会有一个消费者能收到消息：
In order to reduce the broadcast amount, the Dubbo default uses the unicast to send provider address information to the consumer, multiple consumer processes are simultaneously initiated on one machine, the consumer needs to claim unicast = false, and if not, only one customer can receive the message: 
```xml
<dubbo:registry address="multicast://224.5.6.7:1234?unicast=false" />
```

或 or 

```xml
<dubbo:registry protocol="multicast" address="224.5.6.7:1234">
    <dubbo:parameter key="unicast" value="false" />
</dubbo:registry>
```

#### Zookeeper注册中心 Zookeeper Registry

建议使用dubbo-2.3.3以上版本的zookeeper注册中心客户端。[Zookeeper](http://zookeeper.apache.org) 是Apacahe Hadoop的子项目，是一个树型的目录服务，支持变更推送，适合作为Dubbo服务的注册中心，工业强度较高，可用于生产环境，并推荐使用。安装方式参见: [Zookeeper安装手册](admin-guide-install-manual#zookeeper注册中心安装)，只需搭一个原生的Zookeeper 服务器，并将 [Quick Start](user-guide-quick-start#快速启动) 中Provider和Consumer里的conf/dubbo.properties中的dubbo.registry.addrss的值改为zookeeper://127.0.0.1:2181即可使用。
It suggests to use above dubbo-2.3 3 versions of zookeeper registry client.[Zookeeper](http://zookeeper.apache.org) is a sub-item of Apacahe Hadoop, is a tree-like directory service and supports to change pushing, the method is suitable for being used as a registry of the Dubbo service, is higher in industrial strength, can be used for the production environment and is recommended to be used.The installation method,please see [Zookeeper安装手册]. And a native zookeeper serve needs to be built,and change the value as zookeeper://127.0.0.1:2181.



##### 可靠性声明 Reliability Statements

阿里内部并没有采用Zookeeper做为注册中心，而是使用自己实现的基于数据库的注册中心，即：Zookeeper注册中心并没有在阿里内部长时间运行的可靠性保障，此Zookeeper桥接实现只为开源版本提供，其可靠性依赖于Zookeeper本身的可靠性。
* The interior of the Alibaba does not adopt zookeeper as a registry, but rather uses the own registry based on the database, that is,the zookeeper registry does not have reliability guarantee for long-time operation in the Alibaba, and the zookeeper bridging implementation just provide to the open source version  and the reliability of the zookeeper is dependent on the reliability of the zookeeper itself. 

##### 兼容性声明 Compatibility Statement

因2.0.8最初设计的zookeeper存储结构不能扩充不同类型的数据，2.0.9版本做了调整，所以不兼容，需全部改用2.0.9版本才行，以后的版本会保持兼容2.0.9。2.2.0版本改为基于zkclient实现，需增加zkclient的依赖包，2.3.0版本增加了基于curator的实现，作为可选实现策略。
* Because the storage structure of the initial designed zookeeper in vision 2.0.8 does not expand different types of data,it is adjusted in 2.0. 9 Versions , so that compatibility is not achieved, and all the parts need to be modified to 2.0.9 Version, the next versions would remain compatible.So the 2.2.0 version is changed to be based on the zkclient implementation and add the dependency packet of the zkclient.However the 2.3.0 version increases the curator-based implementation, as an optional implementation policy. 

[[/user-guide/images/zookeeper.jpg]]

##### 流程说明： Flowchart Explanation

* 服务提供者启动时: 向/dubbo/com.foo.BarService/providers目录下写入自己的URL地址。
* When the provider starts, its url address is written in /dubbo/com.foo.BarService/providers directory.
* 服务消费者启动时: 订阅/dubbo/com.foo.BarService/providers目录下的提供者URL地址。并向/dubbo/com.foo.BarService/consumers目录下写入自己的URL地址。
* When the consumer starts, its url address is subscribed to /dubbo/com.foo.BarService/providers directory and written itself address in this directory.
* 监控中心启动时: 订阅/dubbo/com.foo.BarService目录下的所有提供者和消费者URL地址。
* When the monitor starts, the address of all provider and consumer are written in /dubbo/com.foo.BarService directory.

##### 支持以下功能：Support the Below Functions:

* 当提供者出现断电等异常停机时，注册中心能自动删除提供者信息。
* The registry can automatically delete the information of the provider when abnormal shutdown such as power failure happens to the provider. 
* 当注册中心重启时，能自动恢复注册数据，以及订阅请求。
* When the registry is restarted, the registry data and the subscription request can be automatically recovered.
* 当会话过期时，能自动恢复注册数据，以及订阅请求。
* When the session expires, the registration data and the subscription request can be automatically recovered. 
* 当设置 `<dubbo:registry check="false" />` 时，记录失败注册和订阅请求，后台定时重试。
* When `<dubbo:registry check="false" />` is set, a failed registration and subscription request is recorded, and timing retry will be preformed in the background.
* 可通过 `<dubbo:registry username="admin" password="1234" />` 设置zookeeper登录信息。
* The zookeeper login information can be set through `<dubbo:registry username="admin" password="1234" />`.
* 可通过 `<dubbo:registry group="dubbo" />` 设置zookeeper的根节点，不设置将使用无根树。
* the root node of the zookeeper can be set through `<dubbo:registry group="dubbo" />`, if it is not set, the unrooted trees will be used. 
* 支持 `*` 号通配符 `<dubbo:reference group="*" version="*" />`，可订阅服务的所有分组和所有版本的提供者。
* Supporting the `*` wildcard `<dubbo:reference group="*" version="*" />, all packets of the subscription service and the providers of all versions are available.

在provider和consumer中增加zookeeper客户端jar包依赖：
Increasing the zookeeper client JAR packet dependency in provider and consumer: 

```xml
<dependency>
    <groupId>org.apache.zookeeper</groupId>
    <artifactId>zookeeper</artifactId>
    <version>3.3.3</version>
</dependency>
```

或直接下载：http://repo1.maven.org/maven2/org/apache/zookeeper/zookeeper
Or download directly:http://repo1.maven.org/maven2/org/apache/zookeeper/zookeeper

支持zkclient和curator两种Zookeeper客户端实现：
two zookeeper clients supporting zkclient and curator are implemented: 

##### ZKClient Zookeeper Registry

从2.2.0版本开始缺省为zkclient实现，以提升zookeeper客户端的健状性。ZKClient是Datameer开源的一个Zookeeper客户端实现，开源比较早，参见：https://github.com/sgroschupf/zkclient
From 2.2.0 version on, the default is zkclient implementation, so as to improve the robustness of the zookeeper client; ZKClient is a Zookeeper implementation by a Datameer open source, and the open source is earlier,please see: https://github.com/sgroschupf/zkclient.

缺省配置：the default config

```xml
<dubbo:registry ... client="zkclient" />
```

或：or 

```sh
dubbo.registry.client=zkclient
```

或：or

```sh
zookeeper://10.20.153.10:2181?client=zkclient
```

需依赖：dependencies needed

```xml
<dependency>
    <groupId>com.github.sgroschupf</groupId>
    <artifactId>zkclient</artifactId>
    <version>0.1</version>
</dependency>
```

或直接下载：http://repo1.maven.org/maven2/com/github/sgroschupf/zkclient
or download directly:http://repo1.maven.org/maven2/com/github/sgroschupf/zkclient

##### Curator Zookeeper Registry

从2.3.0版本开始支持可选curator实现。[Curator](https://github.com/Netflix/curator) 是Netflix开源的一个Zookeeper客户端实现，比较活跃。
From 2.3.0 version on, the selectable curator implementations are supported. [Curator](https://github.com/Netflix/curator) is implemented by a zookeeper client which is a netflix open source and is relatively active.

如果需要改为curator实现，请配置：
if it needs to be changed to curator implementation, configuration: 

```xml
<dubbo:registry ... client="curator" />
```

或：or

```sh
dubbo.registry.client=curator
```

或：or

```sh
zookeeper://10.20.153.10:2181?client=curator
```

需依赖：dependencies needed

```xml
<dependency>
    <groupId>com.netflix.curator</groupId>
    <artifactId>curator-framework</artifactId>
    <version>1.1.10</version>
</dependency>
```

或直接下载：http://repo1.maven.org/maven2/com/netflix/curator/curator-framework
or download directly:http://repo1.maven.org/maven2/com/netflix/curator/curator-framework

Zookeeper单机配置: stand-alone config 

```xml
<dubbo:registry address="zookeeper://10.20.153.10:2181" />
```

或：or

```xml
<dubbo:registry protocol="zookeeper" address="10.20.153.10:2181" />
```

Zookeeper集群配置：cluster configuration config

```xml

<dubbo:registry address="zookeeper://10.20.153.10:2181?backup=10.20.153.11:2181,10.20.153.12:2181" />
```

或：or

```xml
<dubbo:registry protocol="zookeeper" address="10.20.153.10:2181,10.20.153.11:2181,10.20.153.12:2181" />
```

同一Zookeeper，分成多组注册中心: 
The same zookeeper is divided into many groups of registries: 

```xml
<dubbo:registry id="chinaRegistry" protocol="zookeeper" address="10.20.153.10:2181" group="china" />
<dubbo:registry id="intlRegistry" protocol="zookeeper" address="10.20.153.10:2181" group="intl" />
```

#### Redis注册中心 Redis Registry 

[Redis](http://redis.io) 是一个高效的KV存储服务器。安装方式参见: [Redis安装手册](admin-guide-install-manual#redis注册中心安装)，只需搭一个原生的Redis服务器，并将 [Quick Start](user-guide-quick-start#快速启动) 中Provider和Consumer里的dubbo.registry.addrss中的dubbo.registry.addrss的值改为redis://127.0.0.1:6379即可使用。
[Redis](http://redis.io) is a high-efficiency KV storage server, the way of installation see:[Redis安装手册](admin-guide-install-manual#redis注册中心安装), just built a native Redis server and change the value of dubbo.registry.addrss in the provider and the consumer as redis://127.0.0.1:6379.

##### Redis过期数据 Stale Data

通过心跳的方式检测脏数据，服务器时间必须相同，并且对服务器有一定压力。
The dirty data is detected in a heartbeat mode, the time of the server must be the same, and thers is a certain pressure on the server.

##### 可靠性声明 Reliability Statements

阿里内部并没有采用Redis做为注册中心，而是使用自己实现的基于数据库的注册中心，即：Redis注册中心并没有在阿里内部长时间运行的可靠性保障，此Redis桥接实现只为开源版本提供，其可靠性依赖于Redis本身的可靠性。
The interior of the Alibaba does not adopt Redis as a registry, but rather uses the own registry based on the database, that is,the Redis registry does not have reliability guarantee for long-time operation in the Alibaba, and the Redis bridging implementation just provide to the open source version  and the reliability of the Redis is dependent on the reliability of the Redis itself. 
从2.1.0版本开始支持 From Vision 2.1.0 on supporting 

[[/user-guide/images/dubbo-redis-registry.jpg]]

##### 数据结构： Data Structure

使用Redis的Key/Map结构存储数据  The data is stored through using the redis Key/Map structure.

* 主Key为服务名和类型。The main key is the service name and type.
* Map中的Key为URL地址。The url address of Key in Map
* Map中的Value为过期时间，用于判断脏数据，脏数据由监控中心删除。(注意：服务器时间必需同步，否则过期检测会不准确)
* The value in the Map is the expiration time and is used for judging the dirty data, and the dirty data are deleted by the monitoring center( It is noted that the server time must be synchronized, otherwise stale detection is inaccurate) 

使用Redis的Publish/Subscribe事件通知数据变更 The data changes are notified through using Publish/Subscribe event of Redis.

* 通过事件的值区分事件类型：register, unregister, subscribe, unsubscribe。
* The event type is distinguished by the value of the event :register, unregister, subscribe, unsubscribe.
* 普通消费者直接订阅指定服务提供者的Key，只会收到指定服务的register, unregister事件。
* The common consumer directly subscribes to the key of the specified provider, and only the register, unregister event of the specified service are received.
* 监控中心通过psubscribe功能订阅/dubbo/*，会收到所有服务的所有变更事件。
* The monitoring center receives all changes events for all services through the psubscribe function subscription/dubbo/*. 

##### 调用过程：Calling Procedure

0. 服务提供方启动时，向Key:/dubbo/com.foo.BarService/providers下，添加当前提供者的地址。
*  When the provider is started, the address of the current provider is added to Key:/dubbo/com.foo.BarService/providers.
0. 并向Channel:/dubbo/com.foo.BarService/providers发送register事件。
*  And the register event will be sent to Channel:/dubbo/com.foo.BarService/providers
0. 服务消费方启动时，从Channel:/dubbo/com.foo.BarService/providers订阅register和unregister事件。
*  When the provider is started,the register and unregister event are subscribed from Channel:/dubbo/com.foo.BarService/providers.
0. 并向Key:/dubbo/com.foo.BarService/providers下，添加当前消费者的地址。
*  And the current provider is added under Key:/dubbo/com.foo.BarService/providers
0. 服务消费方收到register和unregister事件后，从Key:/dubbo/com.foo.BarService/providers下获取提供者地址列表。
*  After the consumer receives the register and unregister event,the provider address lists are obtained from Key:/dubbo/com.foo.BarService/providers.
0. 服务监控中心启动时，从Channel:/dubbo/*订阅register和unregister，以及subscribe和unsubsribe事件。
*  When the monitoring center is started,the registe,unregister and subscribe,unsubsribe event are subscribed from Channel:/dubbo/*.
0. 服务监控中心收到register和unregister事件后，从Key:/dubbo/com.foo.BarService/providers下获取提供者地址列表。
*  When the monitor receives the register and unregister event , the provider address lists are obtained from Key:/dubbo/com.foo.BarService/providers.
0. 服务监控中心收到subscribe和unsubsribe事件后，从Key:/dubbo/com.foo.BarService/consumers下获取消费者地址列表。
*  When the monitor receives the subscribe and unsubsribe event, the consumer address lists are obtained from Key:/dubbo/com.foo.BarService/consumers.

##### 选项： Options

* 可通过 `<dubbo:registry group="dubbo" />` 设置redis中key的前缀，缺省为dubbo。
* The prefix of the key in redis is set, the default is dubbo through `<dubbo:registry group="dubbo" />`. 
* 可通过 `<dubbo:registry cluster="replicate" />` 设置redis集群策略，缺省为failover。
* The cluster strategy of redis is set and the default is failover through `<dubbo:registry cluster="replicate" />` .
    * failover: 只写入和读取任意一台，失败时重试另一台，需要服务器端自行配置数据同步。
    * failover: Only writing and reading any one server, the other one is retried when failure occurs, and the server side is required to automatically configure the data synchronization.
    * replicate: 在客户端同时写入所有服务器，只读取单台，服务器端不需要同步，注册中心集群增大，性能压力也会更大。
    * replicate: All servers are written at the client at the same time, and only the single is read, the server side does not need to be synchronized, the cluster of the registration center is increased, and the performance pressure is larger. 

##### 配置 redis registry config

```xml
<dubbo:registry address="redis://10.20.153.10:6379" />
```

或 or 

```xml
<dubbo:registry address="redis://10.20.153.10:6379?backup=10.20.153.11:6379,10.20.153.12:6379" />
```

或 or 

```xml
<dubbo:registry protocol="redis" address="10.20.153.10:6379" />
```

或 or 

```xml
<dubbo:registry protocol="redis" address="10.20.153.10:6379,10.20.153.11:6379,10.20.153.12:6379" />
```

#### Simple监控中心 Simple Monitor 

监控中心也是一个标准的Dubbo服务，可以通过注册中心发现，也可以直连。[简易注册中心安装](admin-guide-install-manual#简易注册中心安装)
* The monitor is also a standard Dubbo service, and can be directly connected and find through a registry.[简易注册中心安装](admin-guide-install-manual#简易注册中心安装)

0. 暴露一个简单监控中心服务到注册中心: (如果是用安装包，不需要自己写这个配置，如果是自己实现监控中心，则需要)
*  A simple monitor is exposed to the registration center (if it is an installation package, it does not need to write this configuration itself, and if it implements the monitor center for itself, it is necessary).
    ```xml
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dubbo="http://code.alibabatech.com/schema/dubbo"
    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsdhttp://code.alibabatech.com/schema/dubbo http://code.alibabatech.com/schema/dubbo/dubbo.xsd">
     
    <!-- 当前应用信息配置 -->
    <dubbo:application name="simple-monitor" />
     
    <!-- 连接注册中心配置 -->
    <dubbo:registry address="127.0.0.1:9090" />
     
    <!-- 暴露服务协议配置 -->
    <dubbo:protocol port="7070" />
     
    <!-- 暴露服务配置 -->
    <dubbo:service interface="com.alibaba.dubbo.monitor.MonitorService" ref="monitorService" />
     
    <bean id="monitorService" class="com.alibaba.dubbo.monitor.simple.SimpleMonitorService" />
</beans>
```

0. 通过注册中心发现监控中心服务: Reference the simple monitor service from registry:

    ```xml
    <dubbo:monitor protocol="registry" />
    ```

    或 or 
    
    > dubbo.properties
    
    ```xml
    dubbo.monitor.protocol=registry
    ```
    
0. 暴露一个简单监控中心服务，但不注册到注册中心: (如果是用安装包，不需要自己写这个配置，如果是自己实现监控中心，则需要)
*  Export simple monitor service without registry:
    ```xml   
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dubbo="http://code.alibabatech.com/schema/dubbo"
    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsdhttp://code.alibabatech.com/schema/dubbo http://code.alibabatech.com/schema/dubbo/dubbo.xsd">
     
    <!-- 当前应用信息配置 -->
    <dubbo:application name="simple-monitor" />
     
    <!-- 暴露服务协议配置 -->
    <dubbo:protocol port="7070" />
     
    <!-- 暴露服务配置 -->
    <dubbo:service interface="com.alibaba.dubbo.monitor.MonitorService" ref="monitorService" registry="N/A" />
     
    <bean id="monitorService" class="com.alibaba.dubbo.monitor.simple.SimpleMonitorService" />   
</beans>
    ```
    
0. 直连监控中心服务  Reference the simple monitor service directly:

    ```xml
    <dubbo:monitor address="dubbo://127.0.0.1:7070/com.alibaba.dubbo.monitor.MonitorService" />
    ```
    
    或：or 
    
    ```sh
    <dubbo:monitor address="127.0.0.1:7070" />
    ```
    
    或：or
    
    **dubbo.properties**
    
    ```sh
    dubbo.monitor.address=127.0.0.1:7070
    ```


