[**HOME**](Home) > **用户指南**

### 推荐用法 Recommended Usage

#### 在Provider上尽量多配置Consumer端属性
* The consumer properties are configured as much as possible on the provider.

原因如下：Here is the reason:

* 作服务的提供者，比服务使用方更清楚服务性能参数，如调用的超时时间，合理的重试次数，等等
* The provider of service should clearer know the service performance parameters than the consumer., such as the time-out time of the call, the reasonable retry times, etc. 
* 在Provider配置后，Consumer不配置则会使用Provider的配置值，即Provider配置可以作为Consumer的缺省值。否则，Consumer会使用Consumer端的全局设置，这对于Provider不可控的，并且往往是不合理的。
* After the provider configuration, the consumer is not configured to use the configuration value of the provider,that is, the provider configuration may be a default value of the consumer. Otherwise, the consumer would use the global setting of the consumer side, which is not controllable for the provider and tends to be unreasonable． 

PS: 配置的覆盖规则：1) 方法级配置别优于接口级别，即小Scope优先 2) Consumer端配置 优于 Provider 配置 优于全局配置，最后是Dubbo Hard Code的配置值（见[Dubbo配置参考手册](user-guide-configuration-ref#配置参考手册)）
PS: Override rules of configuration: 1) The method level configuration is better than the interface level, that is, the small scope priority. 2) The Consumer configuration is superior to the global configuration and the provider configuration, and the last is the configuration value of the dubbo hard code (Dubbo Config Reference)

Provider上尽量多配置Consumer端的属性，让Provider实现者一开始就思考Provider服务特点、服务质量的问题。
The Provider configures the properties of the consumer as much as possible, so that the provider implementer thinks about the problem of the service characteristics and the service quality of the provider at the beginning.

示例：Examples:

```xml
<dubbo:service interface="com.alibaba.hello.api.HelloService" version="1.0.0" ref="helloService"
    timeout="300" retry="2" loadbalance="random" actives="0"
/>
 
<dubbo:service interface="com.alibaba.hello.api.WorldService" version="1.0.0" ref="helloService"
    timeout="300" retry="2" loadbalance="random" actives="0" >
    <dubbo:method name="findAllPerson" timeout="10000" retries="9" loadbalance="leastactive" actives="5" />
<dubbo:service/>
```

在Provider可以配置的Consumer端属性有：The properties of the consumer can be configured on the consumer:

0. `timeout` 方法调用超时 
* Method calling timeout
0. `retries` 失败重试次数，缺省是2（表示加上第一次调用，会调用3次）
* Times of retries, the default is 2 (plus the first call, and  calling 3 times) 
0. `loadbalance` 负载均衡算法（有多个Provider时，如何挑选Provider调用），缺省是随机（random）。还可以有轮询(roundrobin)、最不活跃优先（leastactive，指从Consumer端并发调用最好的Provider，可以减少的反应慢的Provider的调用，因为反应更容易累积并发的调用）
* Load Balancing Algorithm(when there are multiple providers, how to select a provider call),and the default is random.there may also be roundrobin, most inactive priority(leastactive, refer to the best provider from the consumer side is concurrent invoked, the call of the provider with slow response may be reduced since the slow response is easier to accumulate concurrent call)
0. `actives` 消费者端，最大并发调用限制，即当Consumer对一个服务的并发调用到上限后，新调用会Wait直到超时。
* The consumer side, maximum concurrency call limit, that is, when the consumer has a concurrent call to one service to the upper limit, the new call will wait until the timeout. 

在方法上配置（dubbo:method ）则并发限制针对方法，在接口上配置（dubbo:service），则并发限制针对服务。
The concurrency limit aims at the method if it is method config and the concurrency limit aims at the service if it is configured at interface

详细配置说明参见：[Dubbo配置参考手册](user-guide-configuration-ref#配置参考手册)
Details config reference ,please see ( Dubbo config reference manual)

#### Provider上配置合理的Provider端属性  
* The consumer properties are configured properly on the provider.

```xml
<dubbo:protocol threads="200" />
 
<dubbo:service interface="com.alibaba.hello.api.HelloService" version="1.0.0" ref="helloService"
    executes="200" >
    <dubbo:method name="findAllPerson" executes="50" />
</dubbo:service>
```

Provider上可以配置的Provider端属性有：The properties of the provider can be configured on the provider:

0. `threads` 服务线程池大小  Thread pool size
0. `executes` 一个服务提供者并行执行请求上限，即当Provider对一个服务的并发调用到上限后，新调用会Wait（Consumer可能到超时）。在方法上配置（dubbo:method ）则并发限制针对方法，在接口上配置（dubbo:service），则并发限制针对服务。
* `executes` means parallel execution　request upper limit for provider, that is, when the provider has a concurrent call to one service to the upper limit, the new call will wait until the timeout.So the concurrency limit aims at the method if it is method config and the concurrency limit aims at the service if it is configured at interface.

#### 配置上管理信息  Supervisory Information on Config

目前有负责人信息和组织信息（用于区分站点）。有问题时便于的找到服务的负责人，至少写两个人以便备份。负责人和组织的信息可以在注册中心的上看到。
There are currently principal and organizational information (for distinguishing sites), so it is convenient to find service principal when there is a problem, at least two people are written for backup.So the information of  principal and organizational can be found on the registration center. 

示例：Example:

**应用配置负责人、组织**  Application config owner, organization 

```xml
<dubbo:application owner=”ding.lid,william.liangf” organization=”intl” />
```

**service配置负责人** Service config owner

```xml
<dubbo:service owner=”ding.lid,william.liangf” />
```

**reference配置负责人** reference config owner

```xml
<dubbo:reference owner=”ding.lid,william.liangf” />
```

dubbo:service、dubbo:reference没有配置负责人，则使用dubbo:application设置的负责人。
If there is no config owner on dubbo:service、dubbo:reference, so it can use the application config owner.

#### 配置上Dubbo缓存文件  Config Dubbo Cache File

配置方法如下：the method as following:

**提供者列表缓存文件** The provider list cache file

```xml
<dubbo:registry file=”${user.home}/output/dubbo.cache” />
```

注意：

0. 文件的路径，应用可以根据需要调整，保证这个文件不会在发布过程中被清除。
* The file path and application can be adjusted as required, and it is guaranteed that the file is not cleared in the release. 
0. 如果有多个应用进程注意不要使用同一个文件，避免内容被覆盖。
* If there are multiple application processes, it notes that the same file is not used to prevent the contends from being covered. 

这个文件会缓存：This file can cache these:

0. 注册中心的列表 the list of registry.
0. 服务提供者列表 the list of providers

有了这项配置后，当应用重启过程中，Dubbo注册中心不可用时则应用会从这个缓存文件读取服务提供者列表的信息，进一步保证应用可靠性。
After this configuration, when the application restarts, and the Dubbo registry is not available, the Dubbo application can read the information of the provider list from the cache file, so that the application reliability is further ensured. 

#### 监控配置 Monitoring Config

0. 使用固定端口暴露服务，而不要使用随机端口
*  A fixed port is used to expose the service without using a random port.

    这样在注册中心推送有延迟的情况下，消费者通过缓存列表也能调用到原地址，保证调用成功。
    * Thus the push message is delayed in the registration center, the user can call the original address through the cache list, and it is guaranteed that the call is successful. 

0. 使用Dragoon的http监控项监控注册中心上服务提供方
* A provider on a registration center is monitored  through using a Dragoon's http monitoring item.

    Dragoon监控服务在注册中心上的状态：http://dubbo-reg1.hst.xyi.cn.alidc.net:8080/status/com.alibaba.morgan.member.MemberService:1.0.5 确保注册中心上有该服务的存在。
    * The status of Dragoon's monitoring service on the registry :http://dubbo-reg1.hst.xyi.cn.alidc.net:8080/status/com.alibaba.morgan.member.MemberService:1.0.5 ,it is guaranteed that there is the service in the registry.

0. 服务提供方，使用Dragoon的telnet或shell监控项 
* The provider uses a telnet or shell monitoring item of Dragoon

    监控服务提供者端口状态：`echo status | nc -i 1 20880 | grep OK | wc -l`，其中的20880为服务端口
    * The status of the provider'monitoring service port:echo status | nc -i 1 20880 | grep OK | wc -l, 20880 is the service port.

0. 服务消费方，通过将服务强制转型为EchoService，并调用$echo()测试该服务的提供者是可用
* The consumer transforms by force through the service into theEchoService, and invokes the$echo() and test that the service is available.

    如 `assertEqauls(“OK”, ((EchoService)memberService).$echo(“OK”));`
    
#### 不要使用dubbo.properties文件配置，推荐使用对应XML配置  Do not use dubbo.properties to config, the corresponding XML config is recommended.

Dubbo2中所有的配置项都可以Spring配置中，并且可以针对单个服务配置。
* All of the configuration items in Dubbo 2 May be in spring configurations and may be configured for a single service. 

如完全不配置使用Dubbo缺省值，参见 [Dubbo配置参考手册](user-guide-configuration-ref#配置参考手册) 中的说明。
* If the Dubbo default value is not configured completely, see the Dubbo Config Reference manual.

在Dubbo1中需要在dubbo.properties文件中的配置项，Dubbo2中配置示例如下：
It needs the configuration items of dubbo.properties in dubbo 1.the configuration example in the dubbo2 as following: 

0. 应用名 application name 

    ```xml
    <dubbo:application name="myalibaba" >
    ```
    对应dubbo.properties中的Key名`dubbo.application.name`
    
0. 注册中心地址 registry address
    
    ```xml
    <dubbo:registry address="11.22.33.44:9090" >
    ```
    对应dubbo.properties中的Key名`dubbo.registry.address`
    
0. 调用超时 the timeout of calling

    可以在多个配置项设置超时，由上至下覆盖（即上面的优先），示例如下：
    * when the timeout can be set in more than one configuration items, the override (ie, the above priority) from top to bottom as follows: 
    其它的参数（retries、loadbalance、actives等）的覆盖策略也一样。
    * Other parameters such as retries、loadbalance、actives, ect have the same override strategy.
    **提供者端特定方法的配置**  Specific method config of the provider
    
    ```xml 
<dubbo:service interface="com.alibaba.xxx.XxxService" >
    <dubbo:method name="findPerson" timeout="1000" />
</dubbo:service>
    ```
    
    **提供者端特定接口的配置**   Specific interface config of the provider
    
    ```xml
    <dubbo:service interface="com.alibaba.xxx.XxxService" timeout="200" />
    ```
    
    timeout可以在多处设置，配置项及覆盖规则详见： [Dubbo配置参考手册](user-guide-configuration-ref#配置参考手册)
    * The timeout may be set in multiple places, configuration items, and override rules ,please see Debbo Config Reference Manual.
    全局配置项值，对应dubbo.properties中的Key名`dubbo.service.invoke.timeout`
    Global config item value corresopnds to Key name (dubbo.service.invoke.timeout`)in dubbo.properties.
    
0. 服务提供者协议、服务的监听端口 the protocol and monitoring port of the provider.

    ```xml
<dubbo:protocol name="dubbo" port="20880" />
```
    对应dubbo.properties中的Key名`dubbo.service.protocol、dubbo.service.server.port`
    Corresponding to the key name('dubbo.service.protocol、dubbo.service.server.port )in dubbo.properties
0. 服务线程池大小 The siza of tread pool  

    ```xml
    <dubbo:protocol threads="100" />
    ```
    对应 dubbo.properties 中的Key名`dubbo.service.max.thread.threads.size`
    Corresponding to the key name(`dubbo.service.max.thread.threads.size) in dubbo.properties
0. 消费者启动时，没有提供者是否抛异常Fast-Fail  When the comsumer starts ,if no provider is thrown exceptions of Fast-Fail.

    ```xml
    <dubbo:reference interface="com.alibaba.xxx.XxxService" check="false" />
    ```
    对应 dubbo.properties 中的Key名`alibaba.intl.commons.dubbo.service.allow.no.provider`
     Corresponding to the key name( alibaba.intl.commons.dubbo.service.allow.no.provider) in dubbo.properties