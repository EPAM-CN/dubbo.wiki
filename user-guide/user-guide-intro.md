[**HOME**](Home) > **用户指南**

### 入门

#### 背景

随着互联网的发展，网站应用的规模不断扩大，常规的垂直应用架构已无法应对，分布式服务架构以及流动计算架构势在必行，亟需一个治理系统确保架构有条不紊的演进。
* With the development of the internet, the scale of the website application is continuously expanded, and the conventional vertical application architecture cannot be used, the distributed service architecture and elastic computing architecture are imperative, in order to governance a system to ensure that the architecture has an methodical evolution.

**单一应用架构** All in one

* 当网站流量很小时，只需一个应用，将所有功能都部署在一起，以减少部署节点和成本。
* When the website traffic is small, only one application is needed, all functions are deployed together to reduce deployment nodes and costs. 

* 此时，用于简化增删改查工作量的 数据访问框架(ORM) 是关键。
* At this point, it is critical that the data access framework (ORM) is for simplifying the addition and deletion of the search workload. 


**垂直应用架构** Vertical Application

* 当访问量逐渐增大，单一应用增加机器带来的加速度越来越小，将应用拆成互不相干的几个应用，以提升效率。
* When the access amount is gradually increased, the acceleration resulting from a single application increasing the machine is smaller and smaller, the application is detached into several applications which are not mutual relations, so that the efficiency is improved. 

* 此时，用于加速前端页面开发的 Web框架(MVC) 是关键。
* At this point, the web framework for accelerating the front-end page development is critical. 

**分布式服务架构**  Distributed Service

* 当垂直应用越来越多，应用之间交互不可避免，将核心业务抽取出来，作为独立的服务，逐渐形成稳定的服务中心，使前端应用能更快速的响应多变的市场需求。
  When the vertical application is more and more, the interaction between the applications is unavoidable, and the core service is extracted to serve as an independent service, the stable service center is gradually formed, so that the front-end application can respond to the variable market demand more quickly. 

* 此时，用于提高业务复用及整合的 分布式服务框架(RPC) 是关键。
  At this point, it is critical that distributed service framework is for improving traffic multiplexing and integration. 


**流动计算架构**  Elastic Computing

* 当服务越来越多，容量的评估，小服务资源的浪费等问题逐渐显现，此时需增加一个调度中心基于访问压力实时管理集群容量，提高集群利用率。
* When there are more and more service, capacity assessment, waste of small service resources and the other problems will appear gradually, at the moment,one dispatching center needs to be added to manage cluster capacity in real time based on the access pressure, so that the cluster utilization rate is increased. 

* 此时，用于提高机器利用率的 资源调度和治理中心(SOA) 是关键。
* At this point,it is critical that resource scheduling and the center of governance (SOA) is for increasing the machine utilization.

#### 需求 Requirement

[[/user-guide/images/dubbo-service-governance.jpg]]

在大规模服务化之前，应用可能只是通过RMI或Hessian等工具，简单的暴露和引用远程服务，通过配置服务的URL地址进行调用，通过F5等硬件进行负载均衡。
Prior to large-scale servicing, applications may be simply exposed and referenced remotely through tools such as RMI or Hessian, etc., Then making a call through the URL address of the configuration service,and load balancing is carried out through hardware of f5.ect

0. 当服务越来越多时，服务URL配置管理变得非常困难，F5硬件负载均衡器的单点压力也越来越大。
*  When there are more and more services, the service URL configuration management becomes very difficult, the single point pressure of the F5 hardware load equalizer is also increasingly large.

    此时需要一个服务注册中心，动态的注册和发现服务，使服务的位置透明。
    At the moment, a service registration center is needed, then dynamic registration and discovery services can make the position of the service transparent.
    并通过在消费方获取服务提供地址列表，实现软负载均衡和Failover，降低对F5硬件负载均衡器的依赖，也能减少部分成本。
    Address list provided by service is obtained through a consumer, and soft load balancing and Failover are achieved , the dependence on the f5 hardware load balancer is reduced, and also the part cost can be reduced.

0. 当进一步发展，服务间依赖关系变得错踪复杂，甚至分不清哪个应用要在哪个应用之前启动，架构师都不能完整的描述应用的架构关系。
* With the further development, the dependencies between services become complex, even confusing that the application is to be initiated before which application, the architects cannot completely describe the architectural relationship of the application. 

    这时，需要自动画出应用间的依赖关系图，以帮助架构师理清理关系
    So the dependency graph of the application needs to be automatically drawn to help the architecture to clarify the relationship. 


0. 接着，服务的调用量越来越大，服务的容量问题就暴露出来，这个服务需要多少机器支撑？什么时候该加机器？
*   And then, the volumes of service is increased and the capacity problem of the service is exposed, this service requires how many machines to support the machine and when machines will be added.


为了解决这些问题，第一步，要将服务现在每天的调用量，响应时间，都统计出来，作为容量规划的参考指标。
In order to resolve these issues, the first step is to count the call amount per day of service,response time to serves as a reference index for capacity planning.

其次，要可以动态调整权重，在线上，将某台机器的权重一直加大，并在加大的过程中记录响应时间的变化，直到响应时间到达阀值，记录此时的访问量，再以此访问量乘以机器数反推总容量。
Secondly, dynamically adjust weights may be needed, on the lines, the weight of a certain machine is increased all the time, and the variation in response time is recorded in the increased process, until the response time reaches the threshold value, recording the page view at the moment, and multiplying the page view by using the machine number to calculate total capacity. 

以上是Dubbo最基本的几个需求，更多服务治理问题参见：
The above is the most basic requirements about Dub bo, more issues about service governance as follows: 

http://code.alibabatech.com/blog/experience_1402/service-governance-process.html

#### 架构 Architecture 

[[/user-guide/images/dubbo-architecture.jpg]]

节点角色说明： The description about node role

* Provider: 暴露服务的服务提供方。Service provider for exposure service 
* Consumer: 调用远程服务的服务消费方。Service consumer for invoking a remote service 
* Registry: 服务注册与发现的注册中心。Registration center for service registration and discovery 
* Monitor: 统计服务的调用次调和调用时间的监控中心。Monitoring center for counting the call time and frequency
* Container: 服务运行容器。Container for service operating 

调用关系说明：The description of invoke relationship

* 服务容器负责启动，加载，运行服务提供者。
* The service container is responsible for starting, loading, and operating the service provider 
* 服务提供者在启动时，向注册中心注册自己提供的服务。
* When the service provider is started, the service provider registers the service provided by itself to the registration center 
* 服务消费者在启动时，向注册中心订阅自己所需的服务。 
* when the service consumer is started, the service consumer subscribes to the service required that it need to the registration center 
* 注册中心返回服务提供者地址列表给消费者，如果有变更，注册中心将基于长连接推送变更数据给消费者。
* The registration center returns the address list of the service provider to the consumer, if there is a change, the registration center sends the change data based on the long connection to the consumer 
* 服务消费者，从提供者地址列表中，基于软负载均衡算法，选一台提供者进行调用，如果调用失败，再选另一台调用。
* Based on a soft load balancing algorithm,one provider is selected by service consumers from the provider address list to call, and if the call fails, another call is selected 
* 服务消费者和提供者，在内存中累计调用次数和调用时间，定时每分钟发送一次统计数据到监控中心。
* Consumers and providers have accumulated call frequencies and call times in memory, and the data is sent once every minute to the monitoring center 

##### 连通性 Connectivity

* 注册中心负责服务地址的注册与查找，相当于目录服务，服务提供者和消费者只在启动时与注册中心交互，注册中心不转发请求，压力较小
* The registration center is responsible for registration and searching the address, and is equivalent to the directory service. Actually the service provider and the consumer only interact with the registration center when starting, the registration center does not forward the request, and the pressure is small.
* 监控中心负责统计各服务调用次数，调用时间等，统计先在内存汇总后每分钟一次发送到监控中心服务器，并以报表展示
* The monitoring center is responsible for counting all service calling frequencies, calling time and so on, before it is summarized in the memory,statistical data is sent to the monitoring center server once every minute, and the data are displayed in a report mode.
* 服务提供者向注册中心注册其提供的服务，并汇报调用时间到监控中心，此时间不包含网络开销
* The provider registers the services which is offered by the provider to the registration center, the call time is reported to the monitoring center, which does not contain the network overhead.
* 服务消费者向注册中心获取服务提供者地址列表，并根据负载算法直接调用提供者，同时汇报调用时间到监控中心，此时间包含网络开销
* The consumer acquires the address list of provider to the registration center and directly calls the provider according to the load algorithm, meanwhile the call time is reported to the monitoring center, which contains the network overhead 
* 注册中心，服务提供者，服务消费者三者之间均为长连接，监控中心除外
* The Registry, the provider and the consumer are a long connection mode, except the monitor.
* 注册中心通过长连接感知服务提供者的存在，服务提供者宕机，注册中心将立即推送事件通知消费者
* The registry perceives the exist of the provider by a long-connection, when a downtime occurs, and the registry will inform the consumer by pushing message. 
* 注册中心和监控中心全部宕机，不影响已运行的提供者和消费者，消费者在本地缓存了提供者列表
* If a downtime occurs in both registry and the monitor,the operated provider and consumer will not be affected, thus the consumer caches the provider list in local server.
* 注册中心和监控中心都是可选的，服务消费者可以直连服务提供者
* Both the registry and the monitor are optional, and the consumer can directly connect the provider.

##### 健状性  Robustness

* 监控中心宕掉不影响使用，只是丢失部分采样数据
* The downtime of monitor does not affect the use of the monitor, and only part of the sampling data is lost.
* 数据库宕掉后，注册中心仍能通过缓存提供服务列表查询，但不能注册新服务
* After the database are down, the registry can still provide a service list query through the cache but cannot register new services. 
* 注册中心对等集群，任意一台宕掉后，将自动切换到另一台
* When any one of the clusters is down, the other one is automatically switched to work. 
* 注册中心全部宕掉后，服务提供者和服务消费者仍能通过本地缓存通讯
* After the registry is completely down, the provider and the consumer can still communicate with the local cache.
* 服务提供者无状态，任意一台宕掉后，不影响使用
* When the provider is stateless, it does not influence the use after any one of the providers is down. 
* 服务提供者全部宕掉后，服务消费者应用将无法使用，并无限次重连等待服务提供者恢复
* After the provider is completely down, the consumer application will not be used,the unlimited reconnection and waits for the recovery of the provider. 

##### 伸缩性  Scalability

* 注册中心为对等集群，可动态增加机器部署实例，所有客户端将自动发现新的注册中心
* The registry center is a peer-to-peer cluster, and a machine deployment example can be dynamically increased, all clients will automatically discover a new registration center.
* 服务提供者无状态，可动态增加机器部署实例，注册中心将推送新的服务提供者信息给消费者
* When the provider is stateless, a machine deployment example can be dynamically increased,and the registry will push new services messages to the consumer.

##### 升级性 Upgrade

当服务集群规模进一步扩大，带动IT治理结构进一步升级，需要实现动态部署，进行流动计算，现有分布式服务架构不会带来阻力：
when the scale of the service cluster is further enlarged, the IT management structure is driven to be further upgraded, dynamic deployment needs to be achieved, flow calculation is carried out, and the existing distributed service architecture does not have resistance: 

[[/user-guide/images/dubbo-architecture-future.jpg]]

#### 用法 Usage

##### 本地服务：(Spring配置)  Local Server:(Spring Config)

**local.xml**:

```xml
<bean id=“xxxService” class=“com.xxx.XxxServiceImpl” />
 
<bean id=“xxxAction” class=“com.xxx.XxxAction”>
    <property name=“xxxService” ref=“xxxService” />
</bean>
```

##### 远程服务：(Spring配置)  Remote Service:(Spring Config)

在本地服务的基础上，只需做简单配置，即可完成远程化：
On the basis of a local service, only a simple configuration is required to complete the remote steps: 
* 将上面的 `local.xml` 配置拆分成两份，将服务定义部分放在服务提供方 `remote-provider.xml`，将服务引用部分放在服务消费方 `remote-consumer.xml`。
The above'local.Xml'configuration is split into two parts, then the service definition portion is placed in 'remote-provider. xml',and put the service reference portion in the 'remote-consumer. Xml ′. 
* 并在提供方增加暴露服务配置 `<dubbo:service>`，在消费方增加引用服务配置`<dubbo:reference>`。
And increasing the exposure service configuration'ltl at the provider<dubbo:service>`, the reference service configuration is added to the consumer<dubbo:reference>`. 
如下：

**remote-provider.xml**:

```xml
<bean id=“xxxService” class=“com.xxx.XxxServiceImpl” /> <!-- 和本地服务一样实现远程服务 -->
 
<dubbo:service interface=“com.xxx.XxxService” ref=“xxxService” /> <!-- 增加暴露远程服务配置 -->
```

**remote-consumer.xml**:

```xml
<dubbo:reference id=“xxxService” interface=“com.xxx.XxxService” /> <!-- 增加引用远程服务配置 -->
 
<bean id=“xxxAction” class=“com.xxx.XxxAction”> <!-- 和本地服务一样使用远程服务 -->
    <property name=“xxxService” ref=“xxxService” />
</bean>
```

