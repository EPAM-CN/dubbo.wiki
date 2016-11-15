[**HOME**](Home) > **用户指南**

### 示例 Examples

想完整的运行起来，请参见：[快速启动](user-guide-quick-start)，这里只列出各种场景的配置方式。以下示例全部使用基于Spring的[Xml配置](user-guide-configuration#xml配置)作为参考，如果不想使用Spring，而希望通过API的方式进行调用，请参见：[API配置](user-guide-configuration#api配置)
* Want to operate completely , please refer to: [快速启动](user-guide-quick-start), here only list the configuration way of the different kinds of scenarios. All the following examples use[Xml配置](user-guide-configuration#xml配置) which is based on Spring as a reference, if you do not want to use Spring and want to call through the way of API instead, please refer to: [API配置](user-guide-configuration#api配置)

* [启动时检查](#启动时检查)
* [集群容错](#集群容错)
* [负载均衡](#负载均衡)
* [线程模型](#线程模型)
* [直连提供者](#直连提供者)
* [只订阅](#只订阅)
* [只注册](#只注册)
* [静态服务](#静态服务)
* [多协议](#多协议)
* [多注册中心](#多注册中心)
* [服务分组](#服务分组)
* [多版本](#多版本)
* [分组聚合](#分组聚合)
* [参数验证](#参数验证)
* [结果缓存](#结果缓存)
* [泛化引用](#泛化引用)
* [泛化实现](#泛化实现)
* [回声测试](#回声测试)
* [上下文信息](#上下文信息)
* [隐式传参](#隐式传参)
* [异步调用](#异步调用)
* [本地调用](#本地调用)
* [参数回调](#参数回调)
* [事件通知](#事件通知)
* [本地存根](#本地存根)
* [本地伪装](#本地伪装)
* [延迟暴露](#延迟暴露)
* [并发控制](#并发控制)
* [Load Balance 均衡](#Load Balance 均衡)
* [连接控制](#连接控制)
* [延迟连接](#延迟连接)
* [粘滞连接](#粘滞连接)
* [令牌验证](#令牌验证)
* [路由规则](#路由规则)
* [条件路由规则](#条件路由规则)
* [脚本路由规则](#脚本路由规则)
* [配置规则](#配置规则)
* [服务降级](#服务降级)
* [优雅停机](#优雅停机)
* [主机绑定](#主机绑定)
* [日志适配](#日志适配)
* [访问日志](#访问日志)
* [服务容器](#服务容器)
* [Reference Config缓存](#Reference Config缓存)
* [分布式事务](#分布式事务)

#### 启动时检查  Check On Startup

Dubbo缺省会在启动时检查依赖的服务是否可用，不可用时会抛出异常，阻止Spring初始化完成，以便上线时，能及早发现问题，默认 `check="true"`。如果你的Spring容器是懒加载的，或者通过API编程延迟引用服务，请关闭check，否则服务临时不可用时，会抛出异常，拿到null引用，如果 `check="false"`，总是会返回引用，当服务恢复时，能自动连上。
* Dubbo default will check whether the service is available at startup, when it is not available, throw an exception to stop the Spring initialization completion, so that the problem can be found as soon as possible when it comes online, the default  is check=true.If your Spring container is lazy loading, or delay the reference service through the API program, please close the check, otherwise the service is temporarily unavailable, an exception will be thrown and get a reference to null, if check=false ,it will always return reference, when the service is restored,it can automatically connected.
可以通过 `check="false"` 关闭检查，比如，测试时，有些服务不关心，或者出现了循环依赖，必须有一方先启动。
You can close inspection through `check="false"`, for example, when testing, some services do not care, or there is a cycle dependent, one of them must start first.

##### 关闭某个服务的启动时检查：Check when close the startup of a service:
> 没有提供者时报错  (Given an error message when there is no provider)

```xml
<dubbo:reference interface="com.foo.BarService" check="false" />
```

##### 关闭所有服务的启动时检查：Check when close the startup of all services:
> 没有提供者时报错 (Given errors message when there is no provider )

```xml
<dubbo:consumer check="false" />
```

##### 关闭注册中心启动时检查： Check when close the startup of registration center: 
> 注册订阅失败时报错 (Given errors message when registration subscription failed)

```xml
<dubbo:registry check="false" />
```

##### 也可以用dubbo.properties配置 
* It can also be configured by dubbo.properties
 
```sh
dubbo.reference.com.foo.BarService.check=false
dubbo.reference.check=false
dubbo.consumer.check=false
dubbo.registry.check=false
```

##### 也可以用-D参数
* D parameters can also used

```sh
java -Ddubbo.reference.com.foo.BarService.check=false
java -Ddubbo.reference.check=false
java -Ddubbo.consumer.check=false 
java -Ddubbo.registry.check=false
```

**注意区别** Notice the difference

* dubbo.reference.check=false，强制改变所有reference的check值，就算配置中有声明，也会被覆盖。
* Dubbo.reference.check=false, force to change all the check values of reference, even if the configuration has a declaration, it will be covered.
* dubbo.consumer.check=false，是设置check的缺省值，如果配置中有显式的声明，如：`<dubbo:reference check="true"/>`，不会受影响。
* Dubbo.consumer.check=false, is the default value of check, if there is explicit statement in the configuration, such as: `<dubbo:reference check="true"/>`,it will not be affected.
* dubbo.registry.check=false，前面两个都是指订阅成功，但提供者列表是否为空是否报错，如果注册订阅失败时，也允许启动，需使用此选项，将在后台定时重试。
* Dubbo.registry.check=false, the first two means subscription is successful, but whether it is necessary to report error if the provider list is empty , it also allows to start even if registering the subscription fails,and need to use this option to retry at the background.

引用缺省是延迟初始化的，只有引用被注入到其它Bean，或被getBean()获取，才会初始化。
* Quoting default is to delay initialization , and the initialization start only when the reference is injected to the other Bean or acquired by the getBean().
如果需要饥饿加载，即没有人引用也立即生成动态代理，可以配置：
* If hunger loading is needed, that is, dynamic proxy can be generated immediately even if no one refers to it, configuration can be:

```xml
<dubbo:reference interface="com.foo.BarService" init="true" />
```

#### 集群容错 Fault Tolerance

在集群调用失败时，Dubbo提供了多种容错方案，缺省为failover重试。
* Dubbo provides a variety of fault tolerance schemes when the cluster call fails,  the default is failover retrying.

[[/user-guide/images/cluster.jpg]]

各节点关系： Relationship of each node:

* 这里的Invoker是Provider的一个可调用Service的抽象，Invoker封装了Provider地址及Service接口信息。
* Invoker here is the abstraction of a Service which can be called by Provider, Invoker packaged Provider’s address and Service’s interface information.
* Directory代表多个Invoker，可以把它看成List<Invoker>，但与List不同的是，它的值可能是动态变化的，比如注册中心推送变更。
* Directory represents multiple Invokers, it can be regard as List<Invoker>, but the difference with List is that its value may dynamically change, such as the registration center’s pushing changed..
* Cluster将Directory中的多个Invoker伪装成一个Invoker，对上层透明，伪装过程包含了容错逻辑，调用失败后，重试另一个。
* Cluster disguise multiple Invokers as one Invoker,and is the transparent  for the upper layer, the camouflage process contains the fault tolerance logic,when the call fails, try another.
* Router负责从多个Invoker中按路由规则选出子集，比如读写分离，应用隔离等。
* Router is responsible for choosing the subset from multiple Invoker by the routing rules, such as the separation of reading and writing, application isolation, etc..
* LoadBalance负责从多个Invoker中选出具体的一个用于本次调用，选的过程包含了负载均衡算法，调用失败后，需要重选
* LoadBalance is responsible for the selection of a specific one from multiple Invokers for this call, the process includes load balancing algorithm,re-elect when the call failed.

##### 集群容错模式 Cluster fault tolerance model

可以自行扩展集群容错策略，参见：[集群扩展](dev-guide-spi-reference-manual#集群扩展)
Self expanding cluster fault tolerance strategy, refer to: [集群扩展](dev-guide-spi-reference-manual#集群扩展)

###### Failover Cluster 

* 失败自动切换，当出现失败，重试其它服务器。(缺省)
* Automatically switch when it fails,try other servers. (default)
* 通常用于读操作，但重试会带来更长延迟。
* Usually used for reading operation, but it will bring a much longer delay for retrying.
* 可通过 `retries="2"` 来设置重试次数(不含第一次)。
* Set the number of retry times by `retries="2"` (the first time is not included).

###### Failfast Cluster

* 快速失败，只发起一次调用，失败立即报错。
* Rapid failure, only initiate one call, the failure immediately causes the reporting of error.
* 通常用于非幂等性的写操作，比如新增记录。
* Usually used for non idempotent writing operationr, such as adding new records.

###### Failsafe Cluster

* 失败安全，出现异常时，直接忽略。
* Fail safe, when an exception occurs, ignore directly.
* 通常用于写入审计日志等操作。
* Usually used for writing audit logs and other operations.

###### Failback Cluster

* 失败自动恢复，后台记录失败请求，定时重发。
* Failure automatically restored, the background records failed request ,redial periodically..  .
* 通常用于消息通知操作。
* Usually used for message notification

###### Forking Cluster

* 并行调用多个服务器，只要一个成功即返回。
* Calling multiple servers in parallel , return as long as one succeed.
* 通常用于实时性要求较高的读操作，但需要浪费更多服务资源。
* Usually used for read operation which has a higher requirements for real-time, but need to waste more service resources
* 可通过 `forks="2"` 来设置最大并行数。
* The maximum parallel numbers can be set by`forks="2"`.

###### Broadcast Cluster

* 广播调用所有提供者，逐个调用，任意一台报错则报错。(2.1.0开始支持)
* Radio call all providers one by one, report error when any one of the them is wrong. (2.1.0 vision begins to support)
* 通常用于通知所有提供者更新缓存或日志等本地资源信息。
* Usually used to inform all providers to update the cache or log and other local resource information.

重试次数配置如: (failover集群模式生效)
* Number of retry configurations, such as: (failover cluster mode takes effect)

```xml
<dubbo:service retries="2" />
```

或 or 

```xml
<dubbo:reference retries="2" />
```

或 or 

```xml
<dubbo:reference>
    <dubbo:method name="findFoo" retries="2" />
</dubbo:reference>
```

集群模式配置如: Cluster mode configuration, such as:

```xml
<dubbo:service cluster="failsafe" />
```

或 or
 
```xml
<dubbo:reference cluster="failsafe" />
```

#### 负载均衡 Load Balance

在集群负载均衡时，Dubbo提供了多种均衡策略，缺省为random随机调用。可以自行扩展负载均衡策略，参见：[负载均衡扩展](dev-guide-spi-reference-manual#负载均衡扩展)
In the cluster load balancing, Dubbo provides a variety of balancing strategies, the default is random call of random.Self expanding load balancing strategy, refer to:[负载均衡扩展](dev-guide-spi-reference-manual#负载均衡扩展)

##### Random LoadBalance

* 随机，按权重设置随机概率。
* Random, set random probability according to the weight.
* 在一个截面上碰撞的概率高，但调用量越大分布越均匀，而且按概率使用权重后也比较均匀，有利于动态调整提供者权重。
* The probability of collision is high on a cross section, but the distribution is more uniform when the dosage is higher, it is relatively uniform when using the weight by probability, which is conducive to the dynamic adjustment of the provider's weight.

##### RoundRobin LoadBalance

* 轮循，按公约后的权重设置轮循比率。
* Set round robin ratio according to the weight after convention.
* 存在慢的提供者累积请求的问题，比如：第二台机器很慢，但没挂，当请求调到第二台时就卡在那，久而久之，所有请求都卡在调到第二台上。
* Slow provider cumulative request problem, for example: the second machine is very slow, but did not hang, the request is stuck when the it is transferred to the second one, in the course of time, all requests are stuck on the second one.

##### LeastActive LoadBalance 

* 最少活跃调用数，相同活跃数的随机，活跃数指调用前后计数差。
* Minimum number of active calls, random of the same active number , active number refers to the count difference before and after the call.
* 使慢的提供者收到更少请求，因为越慢的提供者的调用前后计数差会越大。
* Slow providers receive fewer requests, because there will be greater count difference for the slower provider before and after the call.

##### ConsistentHash LoadBalance

* 一致性Hash，相同参数的请求总是发到同一提供者。
* Consistent Hash, the same parameters of the request is always sent to the same provider.
* 当某一台提供者挂时，原本发往该提供者的请求，基于虚拟节点，平摊到其它提供者，不会引起剧烈变动。
* When one provider hung,request which is originally sent to this provider based on virtual nodes spread to other providers, it will not cause dramatic changes.
* 算法参见：http://en.wikipedia.org/wiki/Consistent_hashing。
* Algorithms refers to:http://en.wikipedia.org/wiki/Consistent_hashing.
* 缺省只对第一个参数Hash，如果要修改，请配置`<dubbo:parameter key="hash.arguments" value="0,1" />`
* The default is Hash only for the first parameter , if you want to modify, please configure the `<dubbo:parameter key="hash.arguments" value="0,1" />`
* 缺省用160份虚拟节点，如果要修改，请配置 `<dubbo:parameter key="hash.nodes" value="320" />`
* Default - with 160 virtual nodes, if you want to modify, please configure the `<dubbo:parameter key="hash.nodes" value="320" />`.

配置如：Configuration such as:

```xml
<dubbo:service interface="..." loadbalance="roundrobin" />
```

或 or 

```xml
<dubbo:reference interface="..." loadbalance="roundrobin" />
```

或 or 

```xml
<dubbo:service interface="...">
    <dubbo:method name="..." loadbalance="roundrobin"/>
</dubbo:service>
```

或 or 

```xml
<dubbo:reference interface="...">
    <dubbo:method name="..." loadbalance="roundrobin"/>
</dubbo:reference>
```

#### 线程模型  Threading Model

[[/user-guide/images/dubbo-protocol.jpg]]

事件处理线程说明 Event processing thread description

如果事件处理的逻辑能迅速完成，并且不会发起新的IO请求，比如只是在内存中记个标识，则直接在IO线程上处理更快，因为减少了线程池调度。
* If the logic of event processing can be quickly completed, and will not initiate a new IO request, such as just remember a logo in the memory, it is faster when it is directly processed on the IO thread as the reduction of the thread pool scheduling.
但如果事件处理逻辑较慢，或者需要发起新的IO请求，比如需要查询数据库，则必须派发到线程池，否则IO线程阻塞，将导致不能接收其它请求。
* But if the logic of event processing is slow, or need to initiate a new IO request, such as need to query the database, it must be distributed to the thread pool, or IO thread will be blocked, which will make other requests can not be received.
如果用IO线程处理事件，又在事件处理过程中发起新的IO请求，比如在连接事件中发起登录请求，会报“可能引发死锁”异常，但不会真死锁。
* If you handle the event with the IO thread, and initiate a new IO request in the event handling process to, such as a login request in the event of the connection, will be reported a "may cause a deadlock" exception, but not really deadlock.

##### Dispatcher

* `all` 所有消息都派发到线程池，包括请求，响应，连接事件，断开事件，心跳等。
* All -all messages are distributed to the thread pool, including the request, response, connection events, disconnection events, heartbeat, etc..
* `direct` 所有消息都不派发到线程池，全部在IO线程上直接执行。
* Direct-all messages are not distributed to the thread pool, all are directly executed on the IO thread.
* `message` 只有请求响应消息派发到线程池，其它连接断开事件，心跳等消息，直接在IO线程上执行。
* Message-only request the responding message could be distributed to the thread pool, the other connection disconnect events, heartbeat and other messages, directly executed on the IO thread
* `execution` 只请求消息派发到线程池，不含响应，响应和其它连接断开事件，心跳等消息，直接在IO线程上执行。
* Execution -only request message is distributed to the thread pool, responding is not included, responding and other disconnected events, heartbeat and other messages, directly executed on the IO thread
* `connection` 在IO线程上，将连接断开事件放入队列，有序逐个执行，其它消息派发到线程池。
* Connection -On the IO thread, put the connection disconnect events into a queue, execute orderly one by one, and other messages distributed to the thread pool.

##### ThreadPool

* `fixed` 固定大小线程池，启动时建立线程，不关闭，一直持有。(缺省)
* Fixed -fixed size of the thread pool, establish the thread when starting, does not close, has been held. (default)
* `cached` 缓存线程池，空闲一分钟自动删除，需要时重建。
* Cached- cache thread pool, automatically deleted if is free for one minute and need to be rebuilt if it is in demand.
* `limited` 可伸缩线程池，但池中的线程数只会增长不会收缩。(为避免收缩时突然来了大流量引起的性能问题)。
* Limited- flexible thread pool, but the number of threads in the pool will only increase but not shrink. (in order to avoid the performance problems caused by the sudden large flow when theyshrink)

配置如下:Configuration such as:

```xml
<dubbo:protocol name="dubbo" dispatcher="all" threadpool="fixed" threads="100" />
```

#### 直连提供者 Directly Provider

在开发及测试环境下，经常需要绕过注册中心，只测试指定服务提供者，这时候可能需要点对点直连，点对点直联方式，将以服务接口为单位，忽略注册中心的提供者列表，A接口配置点对点，不影响B接口从注册中心获取列表。
In the development and testing environment, it is often need to bypass the registration center, test only the specified service provider, it may need point to point connection at this time，for point to point direct connection mode, the service interface as a unit, ignore the registration center’s provider list.A interface’s configuration of point to point, does not affect the B interface to obtain a list from the registration center.
[[/user-guide/images/dubbo-directly.jpg]]

* 如果是线上需求需要点对点，可在 `<dubbo:reference>` 中配置url指向提供者，将绕过注册中心，多个地址用分号隔开，配置如下：
* if there is a point to point online requirement , can configure url pointing provider in the <dubbo:reference> ,and will bypass the registration center, the multiple addresses will be separated with the semicolon, the configuration is as follows: (1.0.6 and above support)
    > 1.0.6及以上版本支持 (1.0.6 and above supporting)

    ```xml
    <dubbo:reference id="xxxService" interface="com.alibaba.xxx.XxxService" url="dubbo://localhost:20890" />
    ```
    
* 在JVM启动参数中加入-D参数映射服务地址，如：add the -D parameter mapping service address into the JVM boot parameter (only used in the test period, please do not use this online), such as:

    > key为服务名，value为服务提供者url，此配置优先级最高，1.0.15及以上版本支持 
    * Key is the service name, Value is the service provider url, this configuration has the highest priority, support 1.0.15 and above version)

    ```sh
    java -Dcom.alibaba.xxx.XxxService=dubbo://localhost:20890
    ```

* 如果服务比较多，也可以用文件映射，如： If there is a lot of services , file mapping can be used (only in the test period, please do not use online), such as:

    > 用-Ddubbo.resolve.file指定映射文件路径，此配置优先级高于`<dubbo:reference>`中的配置，1.0.15及以上版本支持
    * Using -Ddubbo.resolve.file to specify the mapping file path, this configuration has a higher priority than the configuration of <dubbo:reference>, 1.0.15 and above version supporting.
    > 2.0以上版本自动加载${user.home}/dubbo-resolve.properties文件，不需要配置
    * Version 2.0 and above is automatically loaded ${user.home}/dubbo-resolve.properties files, no need to configure)

    ```sh
    java -Ddubbo.resolve.file=xxx.properties
    ```
    
    然后在映射文件xxx.properties中加入：(key为服务名，value为服务提供者url)
    *And then in the mapping file xxx.properties,add:(key is the name of the service, value is the service provider URL)
    
    ```sh
    com.alibaba.xxx.XxxService=dubbo://localhost:20890
    ```
    
**注意** 

为了避免复杂化线上环境，不要在线上使用这个功能，只应在测试阶段使用。 only in the test period, please do not use online

#### 只订阅 Subscribe Only

**问题** Question

为方便开发测试，经常会在线下共用一个所有服务可用的注册中心，这时，如果一个正在开发中的服务提供者注册，可能会影响消费者不能正常运行。
* In order to facilitate the development testing, often share a available registration center for all services offline, then, if a developing service provider register, it may affect consumers normal running.

**解决方案**  Solution

可以让服务提供者开发方，只订阅服务(开发的服务可能依赖其它服务)，而不注册正在开发的服务，通过直连测试正在开发的服务。
* You can let the service provider’s developer, only subscription service ( the developed service may depend on other services), but not register the developing services, and test the developing servicethrough direct connection.

[[/user-guide/images/subscribe-only.jpg]]

禁用注册配置  Disabled registration configuration:
 
```xml
<dubbo:registry address="10.20.153.10:9090" register="false" />
```

或者 or 

```xml
<dubbo:registry address="10.20.153.10:9090?register=false" />
```

#### 只注册 Register Only

**问题** Question

如果有两个镜像环境，两个注册中心，有一个服务只在其中一个注册中心有部署，另一个注册中心还没来得及部署，而两个注册中心的其它应用都需要依赖此服务，所以需要将服务同时注册到两个注册中心，但却不能让此服务同时依赖两个注册中心的其它服务。
* If there are two kinds of mirror image environment, two registration centers, there is a service deployed in only one of the registration center before it could be deployed in the other registration center, but other application in the two registration centers need to depend on this service, so the service needs to be registered to the two registration centers at the same time, but don't let this service depend on the other services of the two service registration center at the same time.

**解决方案**  Solution

可以让服务提供者方，只注册服务到另一注册中心，而不从另一注册中心订阅服务。
* Can make the service provider side, only register service to the other registration center, and do not subscribe service from the other registration center.

禁用订阅配置 Disabled subscription configuration:

```xml
<dubbo:registry id="hzRegistry" address="10.20.153.10:9090" />
<dubbo:registry id="qdRegistry" address="10.20.141.150:9090" subscribe="false" />
```

或者 or 

```xml
<dubbo:registry id="hzRegistry" address="10.20.153.10:9090" />
<dubbo:registry id="qdRegistry" address="10.20.141.150:9090?subscribe=false" />
```

#### 静态服务 Static Provider

有时候希望人工管理服务提供者的上线和下线，此时需将注册中心标识为非动态管理模式
* Sometimes there is desire to manually manage the service provider's online and offline, at this time it is necessary to mark the registration center as the non dynamic management model.

```xml
<dubbo:registry address="10.20.141.150:9090" dynamic="false" />
```

或者 or 

```xml
<dubbo:registry address="10.20.141.150:9090?dynamic=false" />
```

服务提供者初次注册时为禁用状态，需人工启用，断线时，将不会被自动删除，需人工禁用。
* When the service provider register for the first time ,it is in a disabled state and need to enable manually,  it will not be automatically deleted when it is connected and need to disable manually.

如果是一个第三方独立提供者，比如memcached等，可以直接向注册中心写入提供者地址信息，消费者正常使用：
* f it is an independent provider of third party, such as memcached, can write the provider’s address information into the registration center directly, the consumers use it normally:

> 通常由脚本监控中心页面等调用 (usually called by a script monitor center's page, etc.)

```java
RegistryFactory registryFactory = ExtensionLoader.getExtensionLoader(RegistryFactory.class).getAdaptiveExtension();
Registry registry = registryFactory.getRegistry(URL.valueOf("zookeeper://10.20.153.10:2181"));
registry.register(URL.valueOf("memcached://10.20.153.11/com.foo.BarService?category=providers&dynamic=false&application=foo"));
```

#### 多协议  Multi Protocol

可以自行扩展协议，参见：[协议扩展](dev-guide-spi-reference-manual#协议扩展)
* Expand their own protocol, refer to: [协议扩展](dev-guide-spi-reference-manual#协议扩展)

##### (1) 不同服务不同协议   The different protocols for different services

比如：不同服务在性能上适用不同协议进行传输，比如大数据用短连接协议，小数据大并发用长连接协议
* For example: different service is applicable for different protocols in performance for transmission, such as the short connection protocol for big data, the long connection protocol for big concurrent small data..

**consumer.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dubbo="http://code.alibabatech.com/schema/dubbo"
    xsi:schemaLocation="http://www.springframework.org/schema/beanshttp://www.springframework.org/schema/beans/spring-beans.xsdhttp://code.alibabatech.com/schema/dubbohttp://code.alibabatech.com/schema/dubbo/dubbo.xsd">
 
    <dubbo:application name="world"  />
    <dubbo:registry id="registry" address="10.20.141.150:9090" username="admin" password="hello1234" />
 
    <!-- 多协议配置 -->
    <dubbo:protocol name="dubbo" port="20880" />
    <dubbo:protocol name="rmi" port="1099" />
 
    <!-- 使用dubbo协议暴露服务 -->
    <dubbo:service interface="com.alibaba.hello.api.HelloService" version="1.0.0" ref="helloService" protocol="dubbo" />
    <!-- 使用rmi协议暴露服务 -->
    <dubbo:service interface="com.alibaba.hello.api.DemoService" version="1.0.0" ref="demoService" protocol="rmi" /> 
</beans>
```

##### (2) 多协议暴露服务 Multi protocols exposure services

比如：需要与http客户端互操作  For example: need to interoperate with the HTTP client

**consumer.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dubbo="http://code.alibabatech.com/schema/dubbo"
    xsi:schemaLocation="http://www.springframework.org/schema/beanshttp://www.springframework.org/schema/beans/spring-beans.xsdhttp://code.alibabatech.com/schema/dubbohttp://code.alibabatech.com/schema/dubbo/dubbo.xsd">
 
    <dubbo:application name="world"  />
    <dubbo:registry id="registry" address="10.20.141.150:9090" username="admin" password="hello1234" />
 
    <!-- 多协议配置 -->
    <dubbo:protocol name="dubbo" port="20880" />
    <dubbo:protocol name="hessian" port="8080" />
 
    <!-- 使用多个协议暴露服务 -->
    <dubbo:service id="helloService" interface="com.alibaba.hello.api.HelloService" version="1.0.0" protocol="dubbo,hessian" />
</beans>
```

#### 多注册中心  Multi Registry

可以自行扩展注册中心，参见：[注册中心扩展](dev-guide-spi-reference-manual#注册中心扩展)
Extend the registration center by yourself , refer to:[注册中心扩展](dev-guide-spi-reference-manual#注册中心扩展)

##### (1) 多注册中心注册 Register in multi registration centers

比如：中文站有些服务来不及在青岛部署，只在杭州部署，而青岛的其它应用需要引用此服务，就可以将服务同时注册到两个注册中心。
For example: some of Chinese staion’s services are too late to deploye in Qingdao, can only be deployed in Hangzhou,when Qingdao’s other applications need to reference this service, you can register the service into the two registration centers at the same time.

**consumer.xml** 

```xml

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dubbo="http://code.alibabatech.com/schema/dubbo"
    xsi:schemaLocation="http://www.springframework.org/schema/beanshttp://www.springframework.org/schema/beans/spring-beans.xsdhttp://code.alibabatech.com/schema/dubbohttp://code.alibabatech.com/schema/dubbo/dubbo.xsd">
 
    <dubbo:application name="world"  />
 
    <!-- 多注册中心配置 -->
    <dubbo:registry id="hangzhouRegistry" address="10.20.141.150:9090" />
    <dubbo:registry id="qingdaoRegistry" address="10.20.141.151:9010" default="false" />
 
    <!-- 向多个注册中心注册 -->
    <dubbo:service interface="com.alibaba.hello.api.HelloService" version="1.0.0" ref="helloService" registry="hangzhouRegistry,qingdaoRegistry" />
</beans>
```

##### (2) 不同服务使用不同注册中心   different services use different registration center

比如：CRM有些服务是专门为国际站设计的，有些服务是专门为中文站设计的。
For example: some of CRM’s services are designed specifically for the international station, and some services are designed specifically for the Chinese station.
**consumer.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dubbo="http://code.alibabatech.com/schema/dubbo"
    xsi:schemaLocation="http://www.springframework.org/schema/beanshttp://www.springframework.org/schema/beans/spring-beans.xsdhttp://code.alibabatech.com/schema/dubbohttp://code.alibabatech.com/schema/dubbo/dubbo.xsd">
 
    <dubbo:application name="world"  />
 
    <!-- 多注册中心配置 -->
    <dubbo:registry id="chinaRegistry" address="10.20.141.150:9090" />
    <dubbo:registry id="intlRegistry" address="10.20.154.177:9010" default="false" />
 
    <!-- 向中文站注册中心注册 -->
    <dubbo:service interface="com.alibaba.hello.api.HelloService" version="1.0.0" ref="helloService" registry="chinaRegistry" />
 
    <!-- 向国际站注册中心注册 -->
    <dubbo:service interface="com.alibaba.hello.api.DemoService" version="1.0.0" ref="demoService" registry="intlRegistry" />
</beans>
```

##### (3) 多注册中心引用 Multi registration center reference

比如：CRM需同时调用中文站和国际站的PC2服务，PC2在中文站和国际站均有部署，接口及版本号都一样，但连的数据库不一样。
For example: CRM need to call the PC2 service of the Chinese station and the international station at the same time, PC2 are deployed both in the Chinese and international stations,  the interfaces  and version numbers are the same, but the connecting databases are not the same.

**consumer.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dubbo="http://code.alibabatech.com/schema/dubbo"
    xsi:schemaLocation="http://www.springframework.org/schema/beanshttp://www.springframework.org/schema/beans/spring-beans.xsdhttp://code.alibabatech.com/schema/dubbohttp://code.alibabatech.com/schema/dubbo/dubbo.xsd">
 
    <dubbo:application name="world"  />
 
    <!-- 多注册中心配置 -->
    <dubbo:registry id="chinaRegistry" address="10.20.141.150:9090" />
    <dubbo:registry id="intlRegistry" address="10.20.154.177:9010" default="false" />
 
    <!-- 引用中文站服务 -->
    <dubbo:reference id="chinaHelloService" interface="com.alibaba.hello.api.HelloService" version="1.0.0" registry="chinaRegistry" />
 
    <!-- 引用国际站站服务 -->
    <dubbo:reference id="intlHelloService" interface="com.alibaba.hello.api.HelloService" version="1.0.0" registry="intlRegistry" />
</beans>
```

如果只是测试环境临时需要连接两个不同注册中心，使用竖号分隔多个不同注册中心地址：
* If there is a temporary need to connect two different registration center only for the testing environment, use the vertical number to separate multiple different registration center addresses:

**consumer.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dubbo="http://code.alibabatech.com/schema/dubbo"
    xsi:schemaLocation="http://www.springframework.org/schema/beanshttp://www.springframework.org/schema/beans/spring-beans.xsdhttp://code.alibabatech.com/schema/dubbohttp://code.alibabatech.com/schema/dubbo/dubbo.xsd">
 
    <dubbo:application name="world"  />
 
    <!-- 多注册中心配置，竖号分隔表示同时连接多个不同注册中心，同一注册中心的多个集群地址用逗号分隔 -->
    <dubbo:registry address="10.20.141.150:9090|10.20.154.177:9010" />
 
    <!-- 引用服务 -->
    <dubbo:reference id="helloService" interface="com.alibaba.hello.api.HelloService" version="1.0.0" />
</beans>
```

#### 服务分组 Multi Group

当一个接口有多种实现时，可以用group区分。
* When an interface has a variety of implementation, group could be used to distinguish.

**服务**  Service 

```xml
<dubbo:service group="feedback" interface="com.xxx.IndexService" />
<dubbo:service group="member" interface="com.xxx.IndexService" />
```

**引用** Reference 

```xml
<dubbo:reference id="feedbackIndexService" group="feedback" interface="com.xxx.IndexService" />
<dubbo:reference id="memberIndexService" group="member" interface="com.xxx.IndexService" />
```

任意组：Any group: (above 2.2.0 version supported, always call the implementation from an available group)

> 2.2.0以上版本支持，总是只调一个可用组的实现
* Above 2.2.0 version supported, always call the implementation from an available group

```xml
<dubbo:reference id="barService" interface="com.foo.BarService" group="*" />
```

#### 多版本 Multi Version

当一个接口实现，出现不兼容升级时，可以用版本号过渡，版本号不同的服务相互间不引用。
* When an interface implemention is compatible when upgrading, the version number is available for transitio services with different version numbers do not refer to each other.

在低压力时间段，先升级一半提供者为新版本，再将所有消费者升级为新版本，然后将剩下的一半提供者升级为新版本
* During the low pressure period, upgrade to a new version for half of the providers

**老版本服务** 

```xml
<dubbo:service interface="com.foo.BarService" version="1.0.0" />
```

**新版本服务**

```xml
<dubbo:service interface="com.foo.BarService" version="2.0.0" />
```

**引用老版本**

```xml
<dubbo:reference id="barService" interface="com.foo.BarService" version="1.0.0" />
```

**引用新版本**

```xml
<dubbo:reference id="barService" interface="com.foo.BarService" version="2.0.0" />
```

不区分版本：(2.2.0以上版本支持)   Do not distinguish the version: (2.2.0 above version supported)

```xml
<dubbo:reference id="barService" interface="com.foo.BarService" version="*" />
```

#### 分组聚合 Merge By Group

按组合并返回结果，比如菜单服务，接口一样，但有多种实现，用group区分，现在消费方需从每种group中调用一次返回结果，合并结果返回，这样就可以实现聚合菜单项。
* Returning the results according to the combination, such as menu service,the,interface is the same, but there are many implementations, distinguished by group, now the consumers need to call the returned results from each kind of group, and merge the results and return, so it can realize the polymerization of menu items.

从2.1.0版本开始支持, 代码参见：https://github.com/alibaba/dubbo/tree/master/dubbo-test/dubbo-test-examples/src/main/java/com/alibaba/dubbo/examples/merge
* Supported from 2.1.0 version ,The code refers to:https://github.com/alibaba/dubbo/tree/master/dubbo-test/dubbo-test-examples/src/main/java/com/alibaba/dubbo/examples/merge

配置如：Configuration ,such as: 

**搜索所有分组** (search for all groups)

```xml
<dubbo:reference interface="com.xxx.MenuService" group="*" merger="true" />
```

**合并指定分组** (merge the specified group)

```xml
<dubbo:reference interface="com.xxx.MenuService" group="aaa,bbb" merger="true" />
```

**指定方法合并结果，其它未指定的方法，将只调用一个Group**  Or specify the method to merge the results, other unspecified methods will only call one Group)

```xml
<dubbo:reference interface="com.xxx.MenuService" group="*">
    <dubbo:method name="getMenuItems" merger="true" />
</dubbo:service>
```

**某个方法不合并结果，其它都合并结果**  Or: (one method does not merge the results, the rest merger the result)

```xml
<dubbo:reference interface="com.xxx.MenuService" group="*" merger="true">
    <dubbo:method name="getMenuItems" merger="false" />
</dubbo:service>
```

**指定合并策略，缺省根据返回值类型自动匹配，如果同一类型有两个合并器时，需指定合并器的名称** 
* Or: specify the merge strategy,the default is automatically matched according to the returned value type, and if there are two merge devices for one type, the name of the merge device should be specified
参见：[合并结果扩展](dev-guide-spi-reference-manual#合并结果扩展)  See also: [合并结果扩展](dev-guide-spi-reference-manual#合并结果扩展)

```xml
<dubbo:reference interface="com.xxx.MenuService" group="*">
    <dubbo:method name="getMenuItems" merger="mymerge" />
</dubbo:service>
```

**指定合并方法，将调用返回结果的指定方法进行合并，合并方法的参数类型必须是返回结果类型本身** 
* Specifies the merging method, and will call the specified method of the returned result to merge, and the parameter type of the merge method must be the returned result’s type itself.

```xml
<dubbo:reference interface="com.xxx.MenuService" group="*">
    <dubbo:method name="getMenuItems" merger=".addAll" />
</dubbo:service>
```

#### 参数验证 Parameter Validation

参数验证功能是基于 [JSR303](https://jcp.org/en/jsr/detail?id=303) 实现的，用户只需标识JSR303标准的验证Annotation，并通过声明filter来实现验证。
* Parameter’s validation function is implemented based on [JSR303](https://jcp.org/en/jsr/detail?id=303) , users only need to mark validation Annotation of JSR303 standard and realize the verification through the declaration of filter.

2.1.0以上版本支持, 完整示例代码参见：https://github.com/alibaba/dubbo/tree/master/dubbo-test/dubbo-test-examples/src/main/java/com/alibaba/dubbo/examples/validation
* 2.1.0 above version supported, The complete example code refers to:https://github.com/alibaba/dubbo/tree/master/dubbo-test/dubbo-test-examples/src/main/java/com/alibaba/dubbo/examples/validation

验证方式可扩展，参见：[验证扩展](dev-guide-spi-reference-manual#验证扩展)
Verification methods can be extended, refer to: [验证扩展](dev-guide-spi-reference-manual#验证扩展)

##### 参数标注示例 Parameter annotation sample:

```java

import java.io.Serializable;
import java.util.Date;
 
import javax.validation.constraints.Future;
import javax.validation.constraints.Max;
import javax.validation.constraints.Min;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Past;
import javax.validation.constraints.Pattern;
import javax.validation.constraints.Size;
 
public class ValidationParameter implements Serializable {
     
    private static final long serialVersionUID = 7158911668568000392L;
 
    @NotNull // 不允许为空
    @Size(min = 1, max = 20) // 长度或大小范围
    private String name;
 
    @NotNull(groups = ValidationService.Save.class) // 保存时不允许为空，更新时允许为空 ，表示不更新该字段
    @Pattern(regexp = "^\\s*\\w+(?:\\.{0,1}[\\w-]+)*@[a-zA-Z0-9]+(?:[-.][a-zA-Z0-9]+)*\\.[a-zA-Z]+\\s*$")
    private String email;
 
    @Min(18) // 最小值
    @Max(100) // 最大值
    private int age;
 
    @Past // 必须为一个过去的时间
    private Date loginDate;
 
    @Future // 必须为一个未来的时间
    private Date expiryDate;
 
    public String getName() {
        return name;
    }
 
    public void setName(String name) {
        this.name = name;
    }
 
    public String getEmail() {
        return email;
    }
 
    public void setEmail(String email) {
        this.email = email;
    }
 
    public int getAge() {
        return age;
    }
 
    public void setAge(int age) {
        this.age = age;
    }
 
    public Date getLoginDate() {
        return loginDate;
    }
 
    public void setLoginDate(Date loginDate) {
        this.loginDate = loginDate;
    }
 
    public Date getExpiryDate() {
        return expiryDate;
    }
 
    public void setExpiryDate(Date expiryDate) {
        this.expiryDate = expiryDate;
    }
 
}
```

##### 分组验证示例 Group validation sample:

```java
public interface ValidationService { // 缺省可按服务接口区分验证场景，如：@NotNull(groups = ValidationService.class)
     
    @interface Save{} // 与方法同名接口，首字母大写，用于区分验证场景，如：@NotNull(groups = ValidationService.Save.class)，可选
    void save(ValidationParameter parameter);
    void update(ValidationParameter parameter);
}
```

##### 关联验证示例 Associated validation sample:

```java
import javax.validation.GroupSequence;
 
public interface ValidationService {
     
    @GroupSequence(Update.class) // 同时验证Update组规则
    @interface Save{}
    void save(ValidationParameter parameter);
 
    @interface Update{} 
    void update(ValidationParameter parameter);
}
```

##### 参数验证示例 Parameter validation sample:

```java
import javax.validation.constraints.Min;
import javax.validation.constraints.NotNull;
 
public interface ValidationService {
 
    void save(@NotNull ValidationParameter parameter); // 验证参数不为空
 
    void delete(@Min(1) int id); // 直接对基本类型参数验证
}
```

##### 在客户端验证参数  Verify parameters on the client side:

```xml
<dubbo:reference id="validationService" interface="com.alibaba.dubbo.examples.validation.api.ValidationService" validation="true" />
```

##### 在服务器端验证参数  Verify parameters on the server side:
 
```xml
<dubbo:service interface="com.alibaba.dubbo.examples.validation.api.ValidationService" ref="validationService" validation="true" />
```

##### 验证异常信息  Verifying exception information:

```java
import javax.validation.ConstraintViolationException;
import javax.validation.ConstraintViolationException;
 
import org.springframework.context.support.ClassPathXmlApplicationContext;
 
import com.alibaba.dubbo.examples.validation.api.ValidationParameter;
import com.alibaba.dubbo.examples.validation.api.ValidationService;
import com.alibaba.dubbo.rpc.RpcException;
 
public class ValidationConsumer {
     
    public static void main(String[] args) throws Exception {
        String config = ValidationConsumer.class.getPackage().getName().replace('.', '/') + "/validation-consumer.xml";
        ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext(config);
        context.start();
        ValidationService validationService = (ValidationService)context.getBean("validationService");
        // Error
        try {
            parameter = new ValidationParameter();
            validationService.save(parameter);
            System.out.println("Validation ERROR");
        } catch (RpcException e) { // 抛出的是RpcException
            ConstraintViolationException ve = (ConstraintViolationException) e.getCause(); // 里面嵌了一个ConstraintViolationException
            Set<ConstraintViolation<?>> violations = ve.getConstraintViolations(); // 可以拿到一个验证错误详细信息的集合
            System.out.println(violations);
        }
    } 
}
```

##### 需要加入依赖  Need to add dependency:

```xml
<dependency>
    <groupId>javax.validation</groupId>
    <artifactId>validation-api</artifactId>
    <version>1.0.0.GA</version>
</dependency>
<dependency>
    <groupId>org.hibernate</groupId>
    <artifactId>hibernate-validator</artifactId>
    <version>4.2.0.Final</version>
</dependency>
```
 
#### 结果缓存 Result Cache

结果缓存，用于加速热门数据的访问速度，Dubbo提供声明式缓存，以减少用户加缓存的工作量。
* The result cache is used to speed up accessing speed of the popular data, Dubbo provides a declarative cache to reduce the workload of the user adding the cache.

2.1.0以上版本支持, 示例代码：https://github.com/alibaba/dubbo/tree/master/dubbo-test/dubbo-test-examples/src/main/java/com/alibaba/dubbo/examples/cache
* 2.1.0 above version supported, Sample code: https://github.com/alibaba/dubbo/tree/master/dubbo-test/dubbo-test-examples/src/main/java/com/alibaba/dubbo/examples/cache

* `lru` 基于最近最少使用原则删除多余缓存，保持最热的数据被缓存。
* LRU- remove the excess cache based on least recently used principle to maintain the hottest data is cached.
* `threadlocal` 当前线程缓存，比如一个页面渲染，用到很多portal，每个portal都要去查用户信息，通过线程缓存，可以减少这种多余访问。
* ThreadLocal- the current thread cache, forexample， a page rendering needs lots of portals, each portal will go to check the user’s information, you can reduce the extra access through the thread cache.
* `jcache` 与 [JSR107](http://jcp.org/en/jsr/detail?id=107%27) 集成，可以桥接各种缓存实现。
* Jcache- The assembly of Jcache and  [JSR107](http://jcp.org/en/jsr/detail?id=107%27)can bridge variety of cache implementations.
 

缓存类型可扩展，参见：[CacheFactory扩展点](dev-guide-spi-reference-manual#缓存扩展)
* Cache type can be extended,refer to : CacheFactory extension point

配置如：Configuration such as:

```xml
<dubbo:reference interface="com.foo.BarService" cache="lru" />
```

或：

```xml
<dubbo:reference interface="com.foo.BarService">
    <dubbo:method name="findBar" cache="lru" />
</dubbo:reference>
```

#### 泛化引用  Generic Reference

泛接口调用方式主要用于客户端没有API接口及模型类元的情况，参数及返回值中的所有POJO均用Map表示，通常用于框架集成，比如：实现一个通用的服务测试框架，可通过GenericService调用所有服务实现。
* Generic interface call method is mainly used for the client without API interface and model class element, all POJO in the parameter and return values are represented by Map,and it is commonly used for integrated framework, such as: the implementation of a universal service testing framework can be implemented through GenericService calling all services.

```xml
<dubbo:reference id="barService" interface="com.foo.BarService" generic="true" />
```

```java
GenericService barService = (GenericService) applicationContext.getBean("barService");
Object result = barService.$invoke("sayHello", new String[] { "java.lang.String" }, new Object[] { "World" });
```

```java
import com.alibaba.dubbo.rpc.service.GenericService; 
... 
 
// 引用远程服务 
ReferenceConfig<GenericService> reference = new ReferenceConfig<GenericService>(); // 该实例很重量，里面封装了所有与注册中心及服务提供方连接，请缓存
reference.setInterface("com.xxx.XxxService"); // 弱类型接口名 
reference.setVersion("1.0.0"); 
reference.setGeneric(true); // 声明为泛化接口 
 
GenericService genericService = reference.get(); // 用com.alibaba.dubbo.rpc.service.GenericService可以替代所有接口引用 
 
// 基本类型以及Date,List,Map等不需要转换，直接调用 
Object result = genericService.$invoke("sayHello", new String[] {"java.lang.String"}, new Object[] {"world"}); 
 
// 用Map表示POJO参数，如果返回值为POJO也将自动转成Map 
Map<String, Object> person = new HashMap<String, Object>(); 
person.put("name", "xxx"); 
person.put("password", "yyy"); 
Object result = genericService.$invoke("findPerson", new String[]{"com.xxx.Person"}, new Object[]{person}); // 如果返回POJO将自动转成Map 
 
...
```

假设存在POJO如： 

```java
package com.xxx;

public class PersonImpl implements Person {
    private String name;
    private String password;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }
}
```

则POJO数据：

```java
Person person = new PersonImpl(); 
person.setName("xxx"); 
person.setPassword("yyy");
```

可用下面Map表示：

```java
Map<String, Object> map = new HashMap<String, Object>(); 
map.put("class", "com.xxx.PersonImpl"); // 注意：如果参数类型是接口，或者List等丢失泛型，可通过class属性指定类型。
map.put("name", "xxx"); 
map.put("password", "yyy");
```

#### 泛化实现  Generic Implementation

泛接口实现方式主要用于服务器端没有API接口及模型类元的情况，参数及返回值中的所有POJO均用Map表示，通常用于框架集成，比如：实现一个通用的远程服务Mock框架，可通过实现GenericService接口处理所有服务请求。
Generic interface call method is mainly used for the client without API interface and model class element, all POJO in the parameter and return values are represented by Map,and it is commonly used for integrated framework,  such as the implementation of a universal remote Mock service framework can handle all service requests through implementing the GenericService interface.
```xml
<bean id="genericService" class="com.foo.MyGenericService" />
<dubbo:service interface="com.foo.BarService" ref="genericService" />
```

```java
package com.foo;
public class MyGenericService implements GenericService {
 
    public Object $invoke(String methodName, String[] parameterTypes, Object[] args) throws GenericException {
        if ("sayHello".equals(methodName)) {
            return "Welcome " + args[0];
        }
    }
}
```

```java
... 
GenericService xxxService = new XxxGenericService(); // 用com.alibaba.dubbo.rpc.service.GenericService可以替代所有接口实现 
 
ServiceConfig<GenericService> service = new ServiceConfig<GenericService>(); // 该实例很重量，里面封装了所有与注册中心及服务提供方连接，请缓存
service.setInterface("com.xxx.XxxService"); // 弱类型接口名 
service.setVersion("1.0.0"); 
service.setRef(xxxService); // 指向一个通用服务实现 
 
// 暴露及注册服务 
service.export();
```

#### 回声测试  Echo Test

回声测试用于检测服务是否可用，回声测试按照正常请求流程执行，能够测试整个调用是否通畅，可用于监控。
* Echo test is used to detect whether the service is available, echo test is executed according to the normal request process ,it can test whether the whole call is  smooth or not, and can be used for monitoring.

所有服务自动实现EchoService接口，只需将任意服务引用强制转型为EchoService，即可使用。
* All services automatically implement the EchoService interface, only need a forced transition from the arbitrary service reference to EchoService, then it can be used.

```xml
<dubbo:reference id="memberService" interface="com.xxx.MemberService" />
```

```java
MemberService memberService = ctx.getBean("memberService"); // 远程服务引用
 
EchoService echoService = (EchoService) memberService; // 强制转型为EchoService
 
String status = echoService.$echo("OK"); // 回声测试可用性
 
assert(status.equals("OK"));
```

#### 上下文信息 Rpc Context

上下文中存放的是当前调用过程中所需的环境信息。
* The demanded environmental message in the current call process is stored in the context.

所有配置信息都将转换为URL的参数，参见 [配置项一览表](user-guide-configuration-ref) 中的“对应URL参数”一列。
* All configuration information will be converted to URL’s parameters, refer to the column"corresponding URL parameters"in the"configuration item list".

> **注意** Notice
RpcContext是一个ThreadLocal的临时状态记录器，当接收到RPC请求，或发起RPC请求时，RpcContext的状态都会变化。
*  RpcContext is a temporary state recorder of ThreadLocal, when receiving the RPC request, or initiate a RPC request, the state of RpcContext will change.
比如：A调B，B再调C，则B机器上，在B调C之前，RpcContext记录的是A调B的信息，在B调C之后，RpcContext记录的是B调C的信息。
* For example: A call B, B call C, then RpcContext recorded the information of B calling C on machine B before B calling C, after B called C, RpcContext  recorded information of  B calling C.

##### (1) 服务消费方  The consumer
 
```java
xxxService.xxx(); // 远程调用
boolean isConsumerSide = RpcContext.getContext().isConsumerSide(); // 本端是否为消费端，这里会返回true
String serverIP = RpcContext.getContext().getRemoteHost(); // 获取最后一次调用的提供方IP地址
String application = RpcContext.getContext().getUrl().getParameter("application"); // 获取当前服务配置信息，所有配置信息都将转换为URL的参数
// ...
yyyService.yyy(); // 注意：每发起RPC调用，上下文状态会变化
// ...
```

##### (2) 服务提供方 The provider 

```java
public class XxxServiceImpl implements XxxService {
 
    public void xxx() { // 服务方法实现
        boolean isProviderSide = RpcContext.getContext().isProviderSide(); // 本端是否为提供端，这里会返回true
        String clientIP = RpcContext.getContext().getRemoteHost(); // 获取调用方IP地址
        String application = RpcContext.getContext().getUrl().getParameter("application"); // 获取当前服务配置信息，所有配置信息都将转换为URL的参数
        // ...
        yyyService.yyy(); // 注意：每发起RPC调用，上下文状态会变化
        boolean isProviderSide = RpcContext.getContext().isProviderSide(); // 此时本端变成消费端，这里会返回false
        // ...
    } 
}
```

#### 隐式传参 Attachment Parameter

> 注：path,group,version,dubbo,token,timeout几个key有特殊处理，请使用其它key值。
* Notice: several keys such as path, group, version, Dubbo, token, timeout have special processing, please use other key value.

[[/user-guide/images/context.png]]

##### (1) 服务消费方 The comsumer 

```xml
RpcContext.getContext().setAttachment("index", "1"); // 隐式传参，后面的远程调用都会隐式将这些参数发送到服务器端，类似cookie，用于框架集成，不建议常规业务使用
xxxService.xxx(); // 远程调用
// ...
```

> 注: setAttachment设置的KV，在完成下面一次远程调用会被清空。即多次远程调用要多次设置。
* Notice: KV set by setAttachment will be emptied in the completion of a remote call. That multiple remote calls need multiple settings.

##### (2) 服务提供方 The consumer

```java
public class XxxServiceImpl implements XxxService {
 
    public void xxx() { // 服务方法实现
        String index = RpcContext.getContext().getAttachment("index"); // 获取客户端隐式传入的参数，用于框架集成，不建议常规业务使用
        // ...
    }
}
```

#### 异步调用 Async Call

基于NIO的非阻塞实现并行调用，客户端不需要启动多线程即可完成并行调用多个远程服务，相对多线程开销较小。2.0.6及其以上版本支持
* Parallel calls based on the NIO’s non blocking implementation, the client does not need to start multiple threads to complete calling a number of remote services in parallel, relatively has a low cost comparing to multiple threads.2.0.6 and above version supported　

[[/user-guide/images/future.jpg]]

配置声明：　Configuration statement:

**consumer.xml**

```xml
<dubbo:reference id="fooService" interface="com.alibaba.foo.FooService">
      <dubbo:method name="findFoo" async="true" />
</dubbo:reference>
<dubbo:reference id="barService" interface="com.alibaba.bar.BarService">
      <dubbo:method name="findBar" async="true" />
</dubbo:reference>
```

调用代码:　Code call:

```java
fooService.findFoo(fooId); // 此调用会立即返回null
Future<Foo> fooFuture = RpcContext.getContext().getFuture(); // 拿到调用的Future引用，当结果返回后，会被通知和设置到此Future。
 
barService.findBar(barId); // 此调用会立即返回null
Future<Bar> barFuture = RpcContext.getContext().getFuture(); // 拿到调用的Future引用，当结果返回后，会被通知和设置到此Future。
 
// 此时findFoo和findBar的请求同时在执行，客户端不需要启动多线程来支持并行，而是借助NIO的非阻塞完成。
 
Foo foo = fooFuture.get(); // 如果foo已返回，直接拿到返回值，否则线程wait住，等待foo返回后，线程会被notify唤醒。
Bar bar = barFuture.get(); // 同理等待bar返回。
 
// 如果foo需要5秒返回，bar需要6秒返回，实际只需等6秒，即可获取到foo和bar，进行接下来的处理。
```

你也可以设置是否等待消息发出：(异步总是不等待返回)　
* You can also set whether waiting for the message to be sent or not: (asynchronous always does not wait for the returning)

* `sent="true"` 等待消息发出，消息发送失败将抛出异常。
*  `sent="true"` means waiting for the message to be sent, if the message sent fails,throw an exception.
* `sent="false"` 不等待消息发出，将消息放入IO队列，即刻返回。
* `sent="false"` means does not wait for the message to be sent, put the message into the IO queue, and returned immediately.
```xml
<dubbo:method name="findFoo" async="true" sent="true" />
```

如果你只是想异步，完全忽略返回值，可以配置 `return="false"`，以减少Future对象的创建和管理成本：
* If you just want to be asynchronous, completely ignore the return value, you can configure the return " = false " to reduce the cost of creating and managing Future objects:

```xml
<dubbo:method name="findFoo" async="true" return="false" />
```

#### 本地调用  Local Call

本地调用，使用了Injvm协议，是一个伪协议，它不开启端口，不发起远程调用，只在JVM内直接关联，但执行Dubbo的Filter链。
* The local call, using the Injvm protocol, is a pseudo protocol, it does not open the port and initiate remote calls, and are direct related only in the JVM, but execute Dubbo’s Filter chain.

定义 injvm 协议:

```xml
<dubbo:protocol name="injvm" />
```

设置默认协议:

```xml
<dubbo:provider protocol="injvm" />
```

设置服务协议:

```xml
<dubbo:service protocol="injvm" />
```

优先使用 injvm:

```xml
<dubbo:consumer injvm="true" .../>
<dubbo:provider injvm="true" .../>
```

或

```xml
<dubbo:reference injvm="true" .../>
<dubbo:service injvm="true" .../>
```

> 注意：服务暴露与服务引用都需要声明 `injvm="true"`  Note: service exposure and service references are required to declare the true `injvm="true"`.

##### 自动暴露、引用本地服务  Automatic exposure,local service reference.

从 dubbo 2.2.0 开始，每个服务默认都会在本地暴露。在引用服务的时候，默认优先引用本地服务。如果希望引用远程服务可以使用一下配置强制引用远程服务。
* From dubbo 2.2.0 on,each service default may be exposed locally. When the service is referenced, the default priority references the local service. If a remote service is desired to be referenced, a remote service may be forced using a lower configuration.


```xml
<dubbo:reference ... scope="remote" />
```

#### 参数回调  Parameter Callback

参数回调方式与调用本地callback或listener相同，只需要在Spring的配置文件中声明哪个参数是callback类型即可，Dubbo将基于长连接生成反向代理，这样就可以从服务器端调用客户端逻辑。
* The parameter’s callback method is the same as calling the local parameters of callback or listener, which only needs to state which parameter belongs to the callback type in the Spring configuration file, Dubbo will generate a reverse proxy based on long connection, so the client logic can be called  from the server.

2.0.6及其以上版本支持，代码参见：https://github.com/alibaba/dubbo/tree/master/dubbo-test/dubbo-test-examples/src/main/java/com/alibaba/dubbo/examples/callback
* 2.0.6 and above version supported,Code refers to:https://github.com/alibaba/dubbo/tree/master/dubbo-test/dubbo-test-examples/src/main/java/com/alibaba/dubbo/examples/callback

##### (1) 共享服务接口 Shared service interface:

服务接口示例  Service interface example:

**CallbackService.java**

```java
package com.callback;
 
public interface CallbackService {
    void addListener(String key, CallbackListener listener);
}
```

**CallbackListener.java**

```java
package com.callback;
 
public interface CallbackListener {
    void changed(String msg);
}
```

##### (2) 服务提供者  Service providers:

服务提供者接口实现示例  Example of service provider’s interface implementation:

**CallbackServiceImpl.java**

```java
package com.callback.impl;
 
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
 
import com.callback.CallbackListener;
import com.callback.CallbackService;
 
public class CallbackServiceImpl implements CallbackService {
     
    private final Map<String, CallbackListener> listeners = new ConcurrentHashMap<String, CallbackListener>();
  
    public CallbackServiceImpl() {
        Thread t = new Thread(new Runnable() {
            public void run() {
                while(true) {
                    try {
                        for(Map.Entry<String, CallbackListener> entry : listeners.entrySet()){
                           try {
                               entry.getValue().changed(getChanged(entry.getKey()));
                           } catch (Throwable t) {
                               listeners.remove(entry.getKey());
                           }
                        }
                        Thread.sleep(5000); // 定时触发变更通知
                    } catch (Throwable t) { // 防御容错
                        t.printStackTrace();
                    }
                }
            }
        });
        t.setDaemon(true);
        t.start();
    }
  
    public void addListener(String key, CallbackListener listener) {
        listeners.put(key, listener);
        listener.changed(getChanged(key)); // 发送变更通知
    }
     
    private String getChanged(String key) {
        return "Changed: " + new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(new Date());
    }
}
```

服务提供者配置示例  Example of service provider’s configuration:

```xml
<bean id="callbackService" class="com.callback.impl.CallbackServiceImpl" />
<dubbo:service interface="com.callback.CallbackService" ref="callbackService" connections="1" callbacks="1000">
    <dubbo:method name="addListener">
        <dubbo:argument index="1" callback="true" />
        <!--也可以通过指定类型的方式-->
        <!--<dubbo:argument type="com.demo.CallbackListener" callback="true" />-->
    </dubbo:method>
</dubbo:service>
```

##### (3) 服务消费者 Service consumer

服务消费者配置示例  Example of service consumer’s configuration:

**consumer.xml**

```xml
<dubbo:reference id="callbackService" interface="com.callback.CallbackService" />
```

服务消费者调用示例  Service consumer’s call sample:

**CallbackServiceTest.java**

```java
ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext("classpath:consumer.xml");
context.start();
 
CallbackService callbackService = (CallbackService) context.getBean("callbackService");
 
callbackService.addListener("http://10.20.160.198/wiki/display/dubbo/foo.bar", new CallbackListener(){
    public void changed(String msg) {
        System.out.println("callback1:" + msg);
    }
});
```

#### 事件通知  Event Notify

在调用之前，调用之后，出现异常时，会触发oninvoke, onreturn, onthrow三个事件，可以配置当事件发生时，通知哪个类的哪个方法。支持版本：2.0.7之后
* When an exception occurs before and after the call, oninvoke, onreturn, onthrow these three events will be will triggered,configure certain method which belongs to certain event when the event occurs. Supporting version above 2.0.7.

##### (1) 服务提供者与消费者共享服务接口  Service provider and consumer sharing service interface:

**IDemoService.java**

```java
interface IDemoService {
    public Person get(int id);
}
```

##### (2) 服务提供者实现  Service provider and consumer sharing service interface:

**DemoServiceImpl.java**

```java

class NormalDemoService implements IDemoService {
    public Person get(int id) {
        return new Person(id, "charles`son", 4);
    }
}
```

##### (3) 服务提供者配置  Service provider configuration:

**provider.xml**

```xml
<dubbo:application name="rpc-callback-demo" />
<dubbo:registry address="http://10.20.160.198/wiki/display/dubbo/10.20.153.186" />
<bean id="demoService" class="com.alibaba.dubbo.callback.implicit.NormalDemoService" />
<dubbo:service interface="com.alibaba.dubbo.callback.implicit.IDemoService" ref="demoService" version="1.0.0" group="cn"/>
```

##### (4) 服务消费者Callback接口及实现   Service consumer ‘s Callback interface and implementation:

**Notify.java**

```java
interface Notify {
    public void onreturn(Person msg, Integer id);
    public void onthrow(Throwable ex, Integer id);
}
```

**NotifyImpl.java**

```java

class NotifyImpl implements Notify {
    public Map<Integer, Person>    ret    = new HashMap<Integer, Person>();
    public Map<Integer, Throwable> errors = new HashMap<Integer, Throwable>();
    public void onreturn(Person msg, Integer id) {
        System.out.println("onreturn:" + msg);
        ret.put(id, msg);
    }
    public void onthrow(Throwable ex, Integer id) {
        errors.put(id, ex);
    }
}
```

##### (5) 服务消费者Callback接口及实现  Service consumer’s  Callback interface and implementation:

**consumer.xml**

```xml
<bean id ="demoCallback" class = "com.alibaba.dubbo.callback.implicit.NofifyImpl" />
<dubbo:reference id="demoService" interface="com.alibaba.dubbo.callback.implicit.IDemoService" version="1.0.0" group="cn" >
      <dubbo:method name="get" async="true" onreturn = "demoCallback.onreturn" onthrow="demoCallback.onthrow" />
</dubbo:reference>
```

callback与async功能正交分解： Orthogonal decomposition of callback and async functions:

* async=true，表示结果是否马上返回.
* Async=true, means whether the result is returned immediately.
* onreturn 表示是否需要回调.
* Onreturn means if whether a callback is in demand.

组合情况：(async=false 默认) Combination: (async=false default)

* 异步回调模式：async=true onreturn="xxx"    Asynchronous callback mode: async=true onreturn="xxx"
* 同步回调模式：async=false onreturn="xxx"   Sync callback mode: async=false onreturn="xxx" 
* 异步无回调 ：async=true                    Asynchronous no callback: async=true
* 同步无回调 ：async=false                   Synchronization no callback: async=false

##### (6) TEST CASE

**Test.java**

```java
IDemoService demoService = (IDemoService) context.getBean("demoService");
NofifyImpl notify = (NofifyImpl) context.getBean("demoCallback");
int requestId = 2;
Person ret = demoService.get(requestId);
Assert.assertEquals(null, ret);
//for Test：只是用来说明callback正常被调用，业务具体实现自行决定.
for (int i = 0; i < 10; i++) {
    if (!notify.ret.containsKey(requestId)) {
        Thread.sleep(200);
    } else {
        break;
    }
}
Assert.assertEquals(requestId, notify.ret.get(requestId).getId());
```

#### 本地存根  Stub Proxy

远程服务后，客户端通常只剩下接口，而实现全在服务器端，但提供方有些时候想在客户端也执行部分逻辑，比如：做ThreadLocal缓存，提前验证参数，调用失败后伪造容错数据等等，此时就需要在API中带上Stub，客户端生成Proxy实例，会把Proxy通过构造函数传给Stub，然后把Stub暴露组给用户，Stub可以决定要不要去调Proxy。
* After remote service, only the interface is left for the client side , and the implementation are all in the server side, but sometimes the provider want to execute part of logic on the client, such as : do ThreadLocal cache, verify the parameters in advance, forge the fault data after the failure of the call and so on, at this point it is necessary to take Stub in API, the client generates Proxy and will pass Proxy to Stub  through the constructor function, then expose the Stub to the user, Stub can decide whether the Proxy would be called or not. 
Stub必须有可传入Proxy的构造函数。
* Stub must have a constructor function which Proxy can be passed into.

[[/user-guide/images/stub.jpg]]

```xml
<dubbo:service interface="com.foo.BarService" stub="true" />
```

或 or

```xml
<dubbo:service interface="com.foo.BarService" stub="com.foo.BarServiceStub" />
```

api.jar:

```sh
com.foo.BarService
com.foo.BarServiceStub // 在API旁边放一个Stub实现，它实现BarService接口，并有一个传入远程BarService实例的构造函数
```

```java
package com.foo;
public class BarServiceStub implements BarService {
 
    private final BarService barService;
 
    // 构造函数传入真正的远程代理对象
    public (BarService barService) {
        this.barService = barService;
    }
 
    public String sayHello(String name) {
        // 此代码在客户端执行
        // 你可以在客户端做ThreadLocal本地缓存，或预先验证参数是否合法，等等
        try {
            return barService.sayHello(name);
        } catch (Exception e) {
            // 你可以容错，可以做任何AOP拦截事项
            return "容错数据";
        }
    }
}
```

#### 本地伪装  Mock Proxy

Mock通常用于服务降级，比如某验权服务，当服务提供方全部挂掉后，客户端不抛出异常，而是通过Mock数据返回授权失败。
* Mock is commonly used for service degradation, such as right inspection service, when all the service provider hang up,the client does not throw an exception, but return authorization failed through the Mock data.
Mock是Stub的一个子集，便于服务提供方在客户端执行容错逻辑，因经常需要在出现RpcException(比如网络失败，超时等)时进行容错，而在出现业务异常(比如登录用户名密码错误)时不需要容错，如果用Stub，可能就需要捕获并依赖RpcException类，而用Mock就可以不依赖RpcException，因为它的约定就是只有出现RpcException时才执行。
* Mock is a subset of Stub, it can facilitate the service provider to perform fault tolerance logic on the client.side. there is a frequent need to carry out fault tolerance when a RpcException (such as network failure, timeout etc.) occurs,while there is no need to carry out fault tolerance when the business exception(such as  user name or password error of login) occurs. if Stub is used, you may need to capture and rely on RpcException class, as the agreement would be executed only when RpcException occurred.

```xml
<dubbo:service interface="com.foo.BarService" mock="true" />
```

或

```xml
<dubbo:service interface="com.foo.BarService" mock="com.foo.BarServiceMock" />
```

api.jar:

```sh
com.foo.BarService
com.foo.BarServiceMock // 在API旁边放一个Mock实现，它实现BarService接口，并有一个无参构造函数
```

```java
package com.foo;
public class BarServiceMock implements BarService {
 
    public String sayHello(String name) {
        // 你可以伪造容错数据，此方法只在出现RpcException时被执行
        return "容错数据";
    }
}
```

如果服务的消费方经常需要try-catch捕获异常，如：  If the service consumer side often requires try-catch to catch the exception, such as:

```java
Offer offer = null;
try {
    offer = offerService.findOffer(offerId);
} catch (RpcException e) {
   logger.error(e);
}
```

请考虑改为Mock实现，并在Mock中return null。
* Consider changing it to Mock implementation, and return null in Mock.

如果只是想简单的忽略异常，在2.0.11以上版本可用：
* If you just want to ignore the exception,above 2.0.11 version is available:

```xml
<dubbo:service interface="com.foo.BarService" mock="return null" />
```

#### 延迟暴露 Delay Export

如果你的服务需要warmup时间，比如初始化缓存，等待相关资源就位等，可以使用delay进行延迟暴露。
* If your service requires Warmup time, such as initialization cache, waiting for the relevant resources in place, you can use delay to delay exposure.

延迟5秒暴露服务  Delay 5 seconds to expose service:

```xml
<dubbo:service delay="5000" />
```

延迟到Spring初始化完成后，再暴露服务：(基于Spring的ContextRefreshedEvent事件触发暴露)
* Delay until Spring’s initialization is completed, and then expose services: (based on the ContextRefreshedEvent event is triggered and exposed)

```xml
<dubbo:service delay="-1" />
```

**Spring2.x初始化死锁问题**  Spring2.x initialization deadlock questions

在Spring解析到<dubbo:service />时，就已经向外暴露了服务，而Spring还在接着初始化其它Bean。
* The service is exposed out when the Spring analysis to <dubbo:service / >, while Spring continued the initialization of other Bean.
如果这时有请求进来，并且服务的实现类里有调用applicationContext.getBean()的用法。
* If there is a request coming in, and there is the method for calling applicationContext.getBean () in the service’s  implementation class,

1\. 请求线程的applicationContext.getBean()调用，先同步singletonObjects判断Bean是否存在，不存在就同步beanDefinitionMap进行初始化，并再次同步singletonObjects写入Bean实例缓存。
* Request thread’s applicationContext.getBean () call, first synchronize singletonObjects to judge whether Bean exists, if it does not exist , synchronize beanDefinitionMap for initialization, and synchronize singletonObjects again to write down the Bean instance cache.

[[/user-guide/images/lock-get-bean.jpg]]

2\. 而Spring初始化线程，因不需要判断Bean的存在，直接同步beanDefinitionMap进行初始化，并同步singletonObjects写入Bean实例缓存。
* While Spring’s initialization thread, there is no need to judge the existence of Bean, synchronize beanDefinitionMap for initialization directly, and synchronize singletonObjects to write down the Bean instance cache 

[[/user-guide/images/lock-init-context.jpg]]

这样就导致getBean线程，先锁singletonObjects，再锁beanDefinitionMap，再次锁singletonObjects。
* And it will lead to getBean thread lock, singletonObjects firstly, then beanDefinitionMap ,and then singletonObjects again.
而Spring初始化线程，先锁beanDefinitionMap，再锁singletonObjects。反向锁导致线程死锁，不能提供服务，启动不了。
* As for Spring initialization thread, lock beanDefinitionMap first, then singletonObjects,And reverse lock causes thread deadlock, service can not be provided and can not be started.

**规避办法**  Evasion Measures

1. 强烈建议不要在服务的实现类中有applicationContext.getBean()的调用，全部采用IoC注入的方式使用Spring的Bean。
* It is strongly recommended not to have a applicationContext.getBean () call in the service implementation class，use Spring’s Bean all the way in a IoC injection method .
2. 如果实在要调getBean()，可以将Dubbo的配置放在Spring的最后加载。
* If there is a strong demand to call getBean (),The configuration of the Dubbo can be placed in the final place of the Spring for loading. 
3. 如果不想依赖配置顺序，可以使用 `<dubbo:provider deplay=”-1” />`，使Dubbo在Spring容器初始化完后，再暴露服务。
* If you do not want to rely on the configuration order， you can use <dubbo:provider deplay= "-1" / >, make Dubbo to expose the service after the Spring container initialization finished.
4. 如果大量使用getBean()，相当于已经把Spring退化为工厂模式在用，可以将Dubbo的服务隔离单独的Spring容器。
* If getBean () is extensively used, it is equivalent to that the Spring has been reduced to be used in the factory model , you can separate the Dubbo’s service into isolated Spring container.

#### 并发控制 Concurrent Control

限制com.foo.BarService的每个方法，服务器端并发执行（或占用线程池线程数）不能超过10个：
* Each method for limiting com.foo.BarService , the servers for the concurrent execution (or the number of thread pool threads) can not be more than 10:

```xml
<dubbo:service interface="com.foo.BarService" executes="10" />
```

限制com.foo.BarService的sayHello方法，服务器端并发执行（或占用线程池线程数）不能超过10个：
* SayHello method for limiting com.foo.BarService , the servers for the concurrent execution (or the number of thread pool threads) can not be more than 10:

```xml
<dubbo:service interface="com.foo.BarService">
    <dubbo:method name="sayHello" executes="10" />
</dubbo:service>
```

限制com.foo.BarService的每个方法，每客户端并发执行（或占用连接的请求数）不能超过10个：
* Each method for limiting com.foo.BarService , the client for the concurrent execution (or the number of thread pool threads) can not be more than 10:

```xml
<dubbo:service interface="com.foo.BarService" actives="10" />
```

或 or 

```xml
<dubbo:reference interface="com.foo.BarService" actives="10" />
```

限制com.foo.BarService的sayHello方法，每客户端并发执行（或占用连接的请求数）不能超过10个：
* Each method for limiting com.foo.BarService , the client for the concurrent execution (or the number of thread pool threads) can not be more than 10:

```xml
<dubbo:service interface="com.foo.BarService">
    <dubbo:method name="sayHello" actives="10" />
</dubbo:service>
```

或 or

```xml
<dubbo:reference interface="com.foo.BarService">
    <dubbo:method name="sayHello" actives="10" />
</dubbo:service>
```

如果 `<dubbo:service>` 和 `<dubbo:reference>` 都配了actives，`<dubbo:reference>` 优先，参见：[配置的覆盖策略](user-guide-configuration#配置覆盖)。
* If <dubbo:service> and <dubbo:reference> are equipped with actives ,<dubbo:reference> is preferred, refer to: [配置的覆盖策略](user-guide-configuration#配置覆盖)。

#### Load Balance 均衡 

配置服务的客户端的loadbalance属性为leastactive，此Loadbalance会调用并发数最小的Provider（Consumer端并发数）。
* The loadbalance’s attribute of the client of the configuration service is leastactive,the Loadbalance will call the Provider with the least concurrent number (the concurrent  number of Consumer ends).

```xml
<dubbo:reference interface="com.foo.BarService" loadbalance="leastactive" />
```

或 or

```xml
<dubbo:service interface="com.foo.BarService" loadbalance="leastactive" />
```

#### 连接控制 Connection Control

限制服务器端接受的连接不能超过10个：（因为连接在Server上，所以配置在Provider上）
* The limited connection number which the server side can accept can not be more than 10: (as connection is on the Server, so the configuration is on the Provider)

```xml
<dubbo:provider protocol="dubbo" accepts="10" />
```

```xml
<dubbo:protocol name="dubbo" accepts="10" />
```

限制客户端服务使用连接连接数：(如果是长连接，比如Dubbo协议，connections表示该服务对每个提供者建立的长连接数)
* The limited connection number which the client service use : (if it is a long connection, such as the Dubbo protocol, connections means  the long connection number for each provider built  by the service)

```xml
<dubbo:reference interface="com.foo.BarService" connections="10" />
```

或 or 

```xml
<dubbo:service interface="com.foo.BarService" connections="10" />
```

如果 `<dubbo:service>`和 `<dubbo:reference>` 都配了connections，`<dubbo:reference>` 优先，参见：[配置的覆盖策略](user-guide-configuration#配置覆盖)
* If <dubbo:service> and <dubbo:reference> are both equipped with connections, <dubbo:reference>is preferred, refer to: [配置的覆盖策略](user-guide-configuration#配置覆盖).

#### 延迟连接  Lazy Connection

延迟连接，用于减少长连接数，当有调用发起时，再创建长连接。
* Delay connection, used to reduce the number of long connections, When there is a call  initiated, and then create the long connection again.

只对使用长连接的dubbo协议生效。
* Effect only on the Dubbo protocol using long connections.

```xml
<dubbo:protocol name="dubbo" lazy="true" />
```

#### 粘滞连接 Sticky Connection

粘滞连接用于有状态服务，尽可能让客户端总是向同一提供者发起调用，除非该提供者挂了，再连另一台。
* Sticky connection is used for stateful services,and make the client always initiate a call to the same provider as much as possible, connect to another one unless the provider hung up
粘滞连接将自动开启延迟连接，以减少长连接数，参见：[延迟连接](user-guide-sample#延迟连接)
* Sticky connection will automatically open the delay connection to reduce the number of long connections, refer to: [延迟连接](user-guide-sample#延迟连接)

#### 令牌验证  Token Verify

[[/user-guide/images/dubbo-token.jpg]]

* 防止消费者绕过注册中心访问提供者
* Preventing consumers from accessing provider bypassing the registration center
* 在注册中心控制权限，以决定要不要下发令牌给消费者
* Controlling permissions in the registration center to determine whether we should issue the token to customers or not.
* 注册中心可灵活改变授权方式，而不需修改或升级提供者
* The registration center could change the licensing mode flexibly without modifying or upgrading the provider.

可以全局设置开启令牌验证   You can set the global settings for token authentication:

```xml
<!--随机token令牌，使用UUID生成-->
<dubbo:provider interface="com.foo.BarService" token="true" />
```

```xml
<!--固定token令牌，相当于密码-->
<dubbo:provider interface="com.foo.BarService" token="123456" />
```

也可在服务级别设置： Can also be set at the service level:

```xml
<!--随机token令牌，使用UUID生成-->
<dubbo:service interface="com.foo.BarService" token="true" />
```

```xml
<!--固定token令牌，相当于密码-->
<dubbo:service interface="com.foo.BarService" token="123456" />
```

还可在协议级别设置： Can also be set at the protocol level:

```xml
<!--随机token令牌，使用UUID生成-->
<dubbo:protocol name="dubbo" token="true" />
```

```xml
<!--固定token令牌，相当于密码-->
<dubbo:protocol name="dubbo" token="123456" />
```

#### 路由规则  Router Rule

2.2.0以上版本支持, 路由规则扩展点：[路由扩展](dev-guide-spi-reference-manual#路由扩展)
* Above  2.2.0 version supported, routing rule extension point: [路由扩展](dev-guide-spi-reference-manual#路由扩展)

向注册中心写入路由规则：(通常由监控中心或治理中心的页面完成) 
* Write routing rules to the registration center: (usually done by the monitoring center or pages of the controlling center)

```java
RegistryFactory registryFactory = ExtensionLoader.getExtensionLoader(RegistryFactory.class).getAdaptiveExtension();
Registry registry = registryFactory.getRegistry(URL.valueOf("zookeeper://10.20.153.10:2181"));
registry.register(URL.valueOf("condition://0.0.0.0/com.foo.BarService?category=routers&dynamic=false&rule=" + URL.encode("http://10.20.160.198/wiki/display/dubbo/host = 10.20.153.10 => host = 10.20.153.11") + "));
```

其中：

* condition://
表示路由规则的类型，支持条件路由规则和脚本路由规则，可扩展，必填。
* condition://-  means the type of routing rules, support Condition Router Rule and Script Router Rule, extensible, required.
* 0.0.0.0
表示对所有IP地址生效，如果只想对某个IP的生效，请填入具体IP，必填。
* 0.0.0.0 - means take effect for all IP addresses, if you only want to take effect on a certain IP, please fill the required IP,required..
* com.foo.BarService
表示只对指定服务生效，必填。
* com.foo.BarService - that is effective only for the specified service required.
* category=routers
表示该数据为动态配置类型，必填。
* category=routers - the data is the dynamic configuration type, required.
* dynamic=false
表示该数据为持久数据，当注册方退出时，数据依然保存在注册中心，必填。
* dynamic=false - means the data is a kind of persistent data, when the registration party exit, the data is still stored in the registration center, required.
* enabled=true
覆盖规则是否生效，可不填，缺省生效。
* enabled=true - the coverage rule is effective or not,not required, the default take effect.
* force=false
当路由结果为空时，是否强制执行，如果不强制执行，路由结果为空的路由规则将自动失效，可不填，缺省为flase。
* force=false - when the routing results are empty, whether it is enforced or not, if not enforced, routing rules with the routing results being empty will automatically fail, not required ,the default is flase.
* runtime=false
是否在每次调用时执行路由规则，否则只在提供者地址列表变更时预先执行并缓存结果，调用时直接从缓存中获取路由结果。
* runtime=false - whether executing routing rules or not for every call, or only would be pre- executed when the provider address list changed and would cache the result,the routing results can be directly got from the cache
如果用了参数路由，必须设为true，需要注意设置会影响调用的性能，可不填，缺省为flase。
* if you use the parameter routing,it must be set as true, you need to pay attention that the setting will affect the performance of the call, can required, the default is flase.
* priority=1
路由规则的优先级，用于排序，优先级越大越靠前执行，可不填，缺省为0。
* priority=1- the priority of the routing rules ,for ranking,the priority is higher,  it will be implemented earlier, not required, the default is 0.
* rule=URL.encode("host = 10.20.153.10 => host = 10.20.153.11")
表示路由规则的内容，必填。
* rule=URL.encode("host = 10.20.153.10 => host = 10.20.153.11")  - means content of routing rules, required.

#### 条件路由规则  Condition Router Rule

基于条件表达式的路由规则，如：`host = 10.20.153.10 => host = 10.20.153.11`
* Routing rules based on conditional expressions, such as:host = 10.20.153.10 => host = 10.20.153.11`

规则： Rules:

* "=>"之前的为消费者匹配条件，所有参数和消费者的URL进行对比，当消费者满足匹配条件时，对该消费者执行后面的过滤规则。
* It is the consumer matching condition before "= >", all parameters are compared with the consumers’s URL, when consumers satisfied  the matching conditions,execute the filtering rules behind for the consumer.
* "=>"之后为提供者地址列表的过滤条件，所有参数和提供者的URL进行对比，消费者最终只拿到过滤后的地址列表。
* It is the filtering condition of the provider address list after the” = >" , all parameters are compared with the consumers’s URL,consumers would only get filtered address list.
* 如果匹配条件为空，表示对所有消费方应用，如：=> host != 10.20.153.11
* If the matching condition is empty, it means it is applicable for all consumers, such as: => host != 10.20.153.11
* 如果过滤条件为空，表示禁止访问，如：host = 10.20.153.10 =>
* If the filtering condition is empty,it means the access ia fobidden , such as: host = 10.20.153.10 = >

表达式： Expression：

* 参数支持：Parameter support
    * 服务调用信息，如：method, argument 等 (暂不支持参数路由)
    * Service call information, such as: argument, method, etc.(temporarily not support parameter routing)
    * URL本身的字段，如：protocol, host, port 等
    * The field of URL itself, such as: protocol, host, port, etc.
    * 以及URL上的所有参数，如：application, organization 等
    * And all the parameters on URL, such as: organization, application, etc.
* 条件支持：Condition support:
    * 等号 `=` 表示"匹配"，如：host = 10.20.153.10
    * - `=` sign means"matching", such as: host = 10.20.153.10
    * 不等号 `!=` 表示"不匹配"，如：host != 10.20.153.10
    * Inequality sign`!=` means"mismatch", such as: host! = 10.20.153.10
* 值支持：Value support:
    * 以逗号 `,` 分隔多个值，如：host != 10.20.153.10,10.20.153.11
    * Separate multiple values by Comma `,`, such as: host! = 10.20.153.10,10.20.153.11
    * 以星号 `*` 结尾，表示通配，如：host != 10.20.*
    * Ended with an asterisk `*` , means the wildcard, such as: host! = 10.20.*
    * 以美元符 `$` 开头，表示引用消费者参数，如：host = $host
    * Beginning with the dollar symbol `$`,means reference the consumer parameters, such as: host = $host

示例： Samples:

0. 排除预发布机： Exclusion of pre release:

    ```
    => host != 172.22.3.91
    ```
1. 白名单:
    注意：一个服务只能有一条白名单规则，否则两条规则交叉，就都被筛选掉了) 
    * White list: (Note: a service can only have a white list of rules, otherwise the two rules cross, have been screened out)
    ```
    host != 10.20.153.10,10.20.153.11 =>
    ```
2. 黑名单： Black list:

    ```
    host = 10.20.153.10,10.20.153.11 =>
    ```
3. 服务寄宿在应用上，只暴露一部分的机器，防止整个集群挂掉：
* Boarding service in application, only exposed part of the machine, to prevent the entire cluster:

    ```
    => host = 172.22.3.1*,172.22.3.2*
    ```
4. 为重要应用提供额外的机器：
* Provide additional machines for important applications:

    ```
    application != kylin => host != 172.22.3.95,172.22.3.96
    ```
5. 读写分离： Read and write separation:

    ```
    method = find*,list*,get*,is* => host = 172.22.3.94,172.22.3.95,172.22.3.96
    method != find*,list*,get*,is* => host = 172.22.3.97,172.22.3.98
    ```
    
6. 前后台分离：  Front and rear separation:

    ```
    application = bops => host = 172.22.3.91,172.22.3.92,172.22.3.93
    application != bops => host = 172.22.3.94,172.22.3.95,172.22.3.96
    ```
    
7. 隔离不同机房网段： Different network isolation room:

    ```
    host != 172.22.3.* => host != 172.22.3.*
    ```
    
8. 提供者与消费者部署在同集群内，本机只访问本机的服务： Providers and consumers are deployed in the same cluster, this machine only access to the local service:

    ```
    => host = $host
    ```
    
#### 脚本路由规则  Script Router Rule

支持JDK脚本引擎的所有脚本，比如：javascript, jruby, groovy 等，通过 type=javascript 参数设置脚本类型，缺省为javascript。
* SupportIing all scripts of the JDK scripting engine, such as: Javascript, jruby, groovy, etc., set the script type through  type=javascript parameter, the default is javascript.

脚本没有沙箱约束，可执行任意代码，存在后门风险
* There is not a sandbox constraint for the script, and could execute arbitrary code, there is a backdoor risk.

```
"script://0.0.0.0/com.foo.BarService?category=routers&dynamic=false&rule=" + URL.encode("function route(invokers) { ... } (invokers)")
```

基于脚本引擎的路由规则，如： Routing rules based on script engine, such as:
 
```javascript
function route(invokers) {
    var result = new java.util.ArrayList(invokers.size());
    for (i = 0; i < invokers.size(); i ++) {
        if ("http://10.20.160.198/wiki/display/dubbo/10.20.153.10".equals(invokers.get(i).getUrl().getHost())) {
            result.add(invokers.get(i));
        }
    }
    return result;
} (invokers); // 表示立即执行方法
```

#### 配置规则  Configurator Rule

2.2.0 以上版本支持  Above 2.2.0 version supported.

向注册中心写入动态配置覆盖规则：(通常由监控中心或治理中心的页面完成)
* Write dynamic configuration coverage rules to a registration center: (usually done by the pages of monitoring center or the controlling center)

```java
RegistryFactory registryFactory = ExtensionLoader.getExtensionLoader(RegistryFactory.class).getAdaptiveExtension();
Registry registry = registryFactory.getRegistry(URL.valueOf("zookeeper://10.20.153.10:2181"));
registry.register(URL.valueOf("override://0.0.0.0/com.foo.BarService?category=configurators&dynamic=false&application=foo&timeout=1000"));
```

其中：

* override:// 表示数据采用覆盖方式，支持override和absent，可扩展，必填。
*  override:// - means the adopted covering way of the data,support override and absent, can be extended, required.
* 0.0.0.0 表示对所有IP地址生效，如果只想覆盖某个IP的数据，请填入具体IP，必填。
* - means take effect for all IP addresses, if you only want to take effect on a certain IP, please fill the required IP,required..
* com.foo.BarService 表示只对指定服务生效，必填。
* - that is effective only for the specified service, required.
* category=configurators 表示该数据为动态配置类型，必填。
* - the data is the dynamic configuration type, required.
* dynamic=false 表示该数据为持久数据，当注册方退出时，数据依然保存在注册中心，必填。
* - means the data is a kind of persistent data, when the registration party exit, the data is still stored in the registration center, required.
* enabled=true 覆盖规则是否生效，可不填，缺省生效。
*  - The covering rule is effective or not,not required, the default take effect
* application=foo 表示只对指定应用生效，可不填，表示对所有应用生效。
* - means take effect only for the specified application effect,,not required, means it is effective for all applications.
* timeout=1000 表示将满足以上条件的timeout参数的值覆盖为1000。如果想覆盖其它参数，直接加在override的URL参数上。
* - Means the value of the timeout parameter that meet all the conditions above could be covered by 1000.If you want to cover other parameters on it, directly add to the URL parameters of the override.

示例： Sample:

1. 禁用提供者：(通常用于临时踢除某台提供者机器，相似的，禁止消费者访问请使用路由规则)
* Disable provider: (usually used for temporary kicking one single provider machine, similarly, please use the routing rules to prohibit consumers’ access)
    ```
    override://10.20.153.10/com.foo.BarService?category=configurators&dynamic=false&disbaled=true
    ```
    
2. 调整权重：(通常用于容量评估，缺省权重为100)
* Adjust the weight: (usually for capacity evaluation, the default weight is 100)

    ```
    override://10.20.153.10/com.foo.BarService?category=configurators&dynamic=false&weight=200
    ```
    
3. 调整负载均衡策略：(缺省负载均衡策略为random)
* Adjust load balancing strategy: (the default load balancing strategy is random)

    ```
    override://10.20.153.10/com.foo.BarService?category=configurators&dynamic=false&loadbalance=leastactive
    ```
    
4. 服务降级：(通常用于临时屏蔽某个出错的非关键服务)
* Service degradation: (usually used for temporary shielding of an error in the non critical services)

    ```
    override://0.0.0.0/com.foo.BarService?category=configurators&dynamic=false&application=foo&mock=force:return+null
    ```
    
#### 服务降级  Service Degradation

2.2.0以上版本支持, 参见：[配置规则](user-guide-sample#配置规则)
* Above 2.2.0 supporting, see: [配置规则](user-guide-sample#配置规则)

向注册中心写入动态配置覆盖规则：(通过由监控中心或治理中心的页面完成)
The dynamic configuration override rule is written in the registry: (through completion of the page of the monitor or the control center) 

```java

RegistryFactory registryFactory = ExtensionLoader.getExtensionLoader(RegistryFactory.class).getAdaptiveExtension();
Registry registry = registryFactory.getRegistry(URL.valueOf("zookeeper://10.20.153.10:2181"));
registry.register(URL.valueOf("override://0.0.0.0/com.foo.BarService?category=configurators&dynamic=false&application=foo&mock=force:return+null"));
```

其中:

```sh
mock=force:return+null
```

* 表示消费方对该服务的方法调用都直接返回null值，不发起远程调用。
* The consumer returns a null value for a method call of the service, and remote calling is not initiated. 
* 屏蔽不重要服务不可用时对调用方的影响。
* the affects are blocked which is for the caller when unimportant services is not available.

还可以改为：can also be modified as :

```sh
mock=fail:return+null
```

* 表示消费方对该服务的方法调用在失败后，再返回null值，不抛异常。
* After the method calls of the service fails by the consumer, returns the null value, and does not throw the exceptions. 
* 容忍不重要服务不稳定时对调用方的影响。
* Tolerating the influence of an unimportant service and unstable for the caller.

#### 优雅停机  Graceful Shutdown

Dubbo是通过JDK的ShutdownHook来完成优雅停机的，所以如果用户使用"kill -9 PID"等强制关闭指令，是不会执行优雅停机的，只有通过"kill PID"时，才会执行。
Dubbo complete graceful shutdown through the ShutdownHook of the JDK, if an user uses"kill -9 PID" ect forced-off instructions, it is not possible to perform an graceful shutdown, only with "kill PID", the execution is performed. 


**原理** Principle

服务提供方 The provider

* 停止时，先标记为不接收新请求，新请求过来时直接报错，让客户端重试其它机器。
* When the provider stops, the new request is marked as not to be received, when the new request is sent,given the error message directly, and the client is enabled to retry other machines. 
* 然后，检测线程池中的线程是否正在运行，如果有，等待所有线程执行完成，除非超时，则强制关闭。
* Then, whether the thread in the thread pool is running, if yes, waiting for all threads until executions completed, unless it is a timeout, the shutdown is forced. 

服务消费方 the consumer

* 停止时，不再发起新的调用请求，所有新的调用在客户端即报错。
* When the consumer stops, a new calling request is not initiated, and all new calls give the error message in the client.
* 然后，检测有没有请求的响应还没有返回，等待响应返回，除非超时，则强制关闭。
* Then, whether there is response of the request with no returns, and waiting the response and returns, and unless it is a timeout, the shutdown is forced. 

设置优雅停机超时时间，缺省超时时间是10秒：(超时则强制关闭)
Setting the time of graceful shutdown timeout, the default timeout is 10 seconds: (if timeout,forced shutdown) 


```xml

<dubbo:application ...>
    <dubbo:parameter key="shutdown.timeout" value="60000" /> <!-- 单位毫秒 -->
</dubbo:application>
```

如果ShutdownHook不能生效，可以自行调用： If the ShutdownHook cannot take effect, self-calling can be achieved: 

```java
ProtocolConfig.destroyAll();
```

#### 主机绑定 Host Binding

缺省主机IP查找顺序： default host IP lookup order: 

* 通过LocalHost.getLocalHost()获取本机地址。
* The address of the local host is obtained through LocalHost.getLocalHost()
* 如果是127.*等loopback地址，则扫描各网卡，获取网卡IP。
* If it is 127.* ect address,each network card is scanned, and the network card ip is obtained. 

注册的地址如果获取不正确，比如需要注册公网地址，可以：
* If the address of the registered address is not correct, for example, a registered public network address is required, you can :

1. 可以在/etc/hosts中加入：机器名 公网IP，比如：
*  the machine name, public network IP may be added in/etc/hosts, such as: 

    ```
    test1 205.182.23.201
    ```
    
2. 在dubbo.xml中加入主机地址的配置：
*  The configuration of the host address is added in dubbo.xml.

    ```xml
    <dubbo:protocol host="http://10.20.160.198/wiki/display/dubbo/205.182.23.201">
    ```

3. 或在dubbo.properties中加入主机地址的配置：
* The configuration of the host address is added in dubbo.properties.

    ```
    dubbo.protocol.host=205.182.23.201
    ```
    
缺省主机端口与协议相关：The default host port is associated with the protocol:

* dubbo: 20880
* rmi: 1099
* http: 80
* hessian: 80
* webservice: 80
* memcached: 11211
* redis: 6379

主机端口配置：Host port config 

1. 在dubbo.xml中加入主机地址的配置：
* The configuration of the host address is added in dubbo.xml.

    ```xml
    <dubbo:protocol name="dubbo" port="20880">
    ```

2. 或在dubbo.properties中加入主机地址的配置：
* The configuration of the host address is added in dubbo.properties.

    ```
    dubbo.protocol.dubbo.port=20880
    ```
    
#### 日志适配 Logger Adpater

2.2.1以上版本支持，扩展点：[日志适配扩展](dev-guide-spi-reference-manual#日志适配扩展)
Above 2.2.1 vision supporting ,extension points:[日志适配扩展](dev-guide-spi-reference-manual#日志适配扩展)

缺省自动查找： automatically lookup

* log4j
* slf4j
* jcl
* jdk

可以通过以下方式配置日志输出策略 
The log output policy may be configured by the following manner. 

```sh
java -Ddubbo.application.logger=log4j
```

**dubbo.properties**

```
dubbo.application.logger=log4j
```

**dubbo.xml**

```xml
<dubbo:application logger="log4j" />
```

#### 访问日志 Access Log

如果你想记录每一次请求信息，可开启访问日志，类似于apache的访问日志。
* If you want to record each request message, access logs may be opened, similar to the access log of apache. 

此日志量比较大，请注意磁盘容量。
* This log amount is large, and note disk capacity please. 

将访问日志输出到当前应用的log4j日志：the access log is output to the log 4j log of the current application: 

```xml
<dubbo:protocol accesslog="true" />
```

将访问日志输出到指定文件：the access log is output to the specified file: 

```xml
<dubbo:protocol accesslog="http://10.20.160.198/wiki/display/dubbo/foo/bar.log" />
```

#### 服务容器 Service Container

服务容器是一个standalone的启动程序，因为后台服务不需要Tomcat或JBoss等Web容器的功能，如果硬要用Web容器去加载服务提供方，增加复杂性，也浪费资源。
* The service container is a standalone starting procedure because the background services do not require the functions of the web containers such as Tomcat or JBoss, if the web container must be used to load with the service provider and increase complexity , so resources are wasted. 
服务容器只是一个简单的Main方法，并加载一个简单的Spring容器，用于暴露服务。
* The service container is only a simple Main method and loaded with a simple spring container for exposure of the service.
服务容器的加载内容可以扩展，内置了spring, jetty, log4j等加载，可通过Container扩展点进行扩展，参见：[Container](dev-guide-spi-reference-manual#容器扩展)。配置配在java命令-D参数或者dubbo.properties中
* The loading content of the service container can be expanded, and the spring  jetty, log4j ect loading is built in the service container, which can be expanded through a container extension point,see [Container](dev-guide-spi-reference-manual#容器扩展) ,Configure in java command -D parameter or dubbo.properties.

##### Spring Container 

* 自动加载 META-INF/spring 目录下的所有 Spring 配置。
* Automatically loading all spring config of META-INF/spring dictionary.
* 配置spring配置加载位置：`dubbo.spring.config=classpath*:META-INF/spring/*.xml`
* Configuring the Spring config and loading the location.

##### Jetty Container

* 启动一个内嵌Jetty，用于汇报状态。
* A embedded Jetty is initiated for a reporting state. 
* 配置：config 
    * dubbo.jetty.port=8080 ----配置jetty启动端口 
    * dubbo.jetty.port=8080 ---- Config Jetty starting port.
    * dubbo.jetty.directory=/foo/bar ----配置可通过jetty直接访问的目录，用于存放静态文件
    * dubbo.jetty.directory=/foo/bar ----the configuration may be used to store the static files through the jetty directly accessible the catalogs.
    * dubbo.jetty.page=log,status,system ----配置显示的页面，缺省加载所有页面
    * dubbo.jetty.page=log,status,system ----the displayed page is configured, and default and load all pages.
        
##### Log4j Container

* 自动配置log4j的配置，在多进程启动时，自动给日志文件按进程分目录。
* According to the method, the configuration of log4j is automatically configured, and when the multi-process is started, the log file is automatically divided into a directory according to the process; 
* 配置：config
    * dubbo.log4j.file=/foo/bar.log ----配置日志文件路径 configure the log files paths.
    * dubbo.log4j.level=WARN ----配置日志级别 configure the log class
    * dubbo.log4j.subdirectory=20880 ----配置日志子目录，用于多进程启动，避免冲突 configure log subdirectories of log for multi-process starting and avoiding conflict.

##### 容器启动  Container Starting 

如：(缺省只加载spring)  default only loading spring

```sh
java com.alibaba.dubbo.container.Main
```

或：(通过main函数参数传入要加载的容器) or the container to be loaded is transmitted through the Main function parameter. 

```sh
java com.alibaba.dubbo.container.Main spring jetty log4j
```

或：(通过JVM启动参数传入要加载的容器) or a container to be loaded is transmitted through the JVM starting parameter 

```sh
java com.alibaba.dubbo.container.Main -Ddubbo.container=spring,jetty,log4j
```

或：(通过classpath下的dubbo.properties配置传入要加载的容器) or (a container to be loaded is transmitted through dubbo.properties under classpath)

**dubbo.properties**

```
dubbo.container=spring,jetty,log4j
```

#### Reference Config缓存  Reference Config Cache

ReferenceConfig实例很重，封装了与注册中心的连接以及与提供者的连接，需要缓存，否则重复生成ReferenceConfig可能造成性能问题并且会有内存和连接泄漏。API方式编程时，容易忽略此问题。
The Reference config instance has a very heavy load, encapsulates the connection with the registry and the provider, and needs to be cached, otherwise, repeated generation of the reecconfig may result in performance issues and may have memory and connection leakage. When programming with the Api mode, this problem is easily ignored. 

Dubbo 2.4.0+版本，提供了简单的工具类ReferenceConfigCache用于缓存ReferenceConfig实例。
Dubbo2. 0 + Version, a simple utility classes Reference Config Cache is provided for caching ReferenceConfig instance.

使用方式如下：the usages as following:

```java
ReferenceConfig<XxxService> reference = new ReferenceConfig<XxxService>();
reference.setInterface(XxxService.class);
reference.setVersion("1.0.0");
......
 
ReferenceConfigCache cache = ReferenceConfigCache.getCache();
XxxService xxxService = cache.get(reference); // cache.get方法中会Cache Reference对象，并且调用ReferenceConfig.get方法启动ReferenceConfig
// 注意！ Cache会持有ReferenceConfig，不要在外部再调用ReferenceConfig的destroy方法，导致Cache内的ReferenceConfig失效！
 
// 使用xxxService对象
xxxService.sayHello();
```

消除Cache中的ReferenceConfig，销毁ReferenceConfig并释放对应的资源。
the ReferenceConfig in the cache is eliminated, and the ReferenceConfig is destroyed and the corresponding resource is released. 


```java
ReferenceConfigCache cache = ReferenceConfigCache.getCache();
cache.destroy(reference);
```

缺省ReferenceConfigCache把相同服务Group、接口、版本的ReferenceConfig认为是相同，缓存一份。即以服务Group、接口、版本为缓存的Key。
The default ReferenceConfigCache considers the same service group, interface, and version of ReferenceConfig to be the same, the cache is a key that is cached in the service group, the interface, and the version. 

可以修改这个策略，在ReferenceConfigCache.getCache时，传一个KeyGenerator。详见ReferenceConfigCache类的方法。
This policy may be modified, when ReferenceConfigCache.getCache. KeyGenerator is transmitted. details in the methods of  ReferenceConfigCache class 

```java
KeyGenerator keyGenerator = new ...
 
ReferenceConfigCache cache = ReferenceConfigCache.getCache(keyGenerator );
```

#### 分布式事务  Distributed Transaction

基于JTA/XA规范实现。 On the base of  JIA/XA specification implementation 

暂未实现。Temporary unrealized

两阶段提交：two-phase commit

[[/user-guide/images/jta-xa.jpg]]









    
