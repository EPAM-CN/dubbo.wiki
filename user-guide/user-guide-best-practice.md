[**HOME**](Home) > **用户指南**

### 服务化最佳实践 Best Practices about services

#### 分包

* 建议将服务接口，服务模型，服务异常等均放在API包中，因为服务模型及异常也是API的一部分，同时，这样做也符合分包原则：重用发布等价原则(REP)，共同重用原则(CRP)
* The service interface, the service model, the service abnormality ect are put into the API packet, because the service model and abnormality are also part of the API, at the same time, it is also consistent with the subpackage principle:REP and CRP
* 如果需要，也可以考虑在API包中放置一份spring的引用配置，这样使用方，只需在Spring加载过程中引用此配置即可，配置建议放在模块的包目录下，以免冲突，如：com/alibaba/china/xxx/dubbo-reference.xml
* If necessary, a reference configuration for placement of the spring in the API packet may also be considered such that the configuration needs to be referenced in the spring loading process, and the configuration is advised to put in a packet directory of the module so as to avoid conflict,such as: com/alibaba/china/xxx/dubbo-reference.xml

#### 粒度 Granularity

* 服务接口尽可能大粒度，每个服务方法应代表一个功能，而不是某功能的一个步骤，否则将面临分布式事务问题，Dubbo暂未提供分布式事务支持。
* The service interface is as large as possible, and each service method should represent one function rather than one step of a certain function, otherwise, the distributed transaction problem is faced, and the DUBBO temporarily does not provide distributed transaction support. 
* 服务接口建议以业务场景为单位划分，并对相近业务做抽象，防止接口数量爆炸
* The service interface proposes that the service scene is divided into units, the similar services are abstracted so that the number of the interfaces is prevented from exploding 
* 不建议使用过于抽象的通用接口，如：Map query(Map)，这样的接口没有明确语义，会给后期维护带来不便。
* It is not proposed that the use of a too-abstract common interface, such as Map query (Map) )in this way, the interface does not have clear semantics, and inconvenience is brought to later maintenance. 

#### 版本 Version

* 每个接口都应定义版本号，为后续不兼容升级提供可能，如： `<dubbo:service interface="com.xxx.XxxService" version="1.0" />`
* Each interface should define a version number in order to  make subsequent non-compatibility upgrade possible. such as:<dubbo:service interface="com.xxx.XxxService" version="1.0" />`
* 建议使用两位版本号，因为第三位版本号通常表示兼容升级，只有不兼容时才需要变更服务版本。
* A two-bit version number is proposed because the third bit version number generally represents a compatible upgrade, the service version needs to be changed when not being compatible. 
* 当不兼容时，先升级一半提供者为新版本，再将消费者全部升为新版本，然后将剩下的一半提供者升为新版本。
* when it is not compatible, one half of the providers are upgraded to a new version, then all the consumers are all upgraded to be a new version, and at last the remaining half of the providers are upgraded to be new versions 


#### 兼容性 Compatibility

* 服务接口增加方法，或服务模型增加字段，可向后兼容，删除方法或删除字段，将不兼容，枚举类型新增字段也不兼容，需通过变更版本号升级。
* The service interface adds method, or the service model adds fields, which can be backward compatible,  if the method or the field is deleted , which will be without compatibility,  if the newly added fields of the enumeration type are not compatible,so the version number need to change to upgrade service.
* 各协议的兼容性不同，参见： [服务协议](user-guide-protocol-ref#协议参考手册) 
* The compatibility of each protocol is different,see "service agreements"


#### 枚举值 Enumeration Values

* 如果是完备集，可以用Enum，比如：ENABLE, DISABLE。
* If it is a complete set, enum may be used,such as ENABLE, DISABLE.
* 如果是业务种类，以后明显会有类型增加，不建议用Enum，可以用String代替。
* If it is the type of the business, the type is obviously increased, an ENUM is not recommended, and the string can be used to replace Enum. 
* 如果是在返回值中用了Enum，并新增了Enum值，建议先升级服务消费方，这样服务提供方不会返回新值。
* If the ENUM is used and added in the return value, and it is proposed that the consumer is upgraded firstly, such that the provider does not return a new value. 
* 如果是在传入参数中用了Enum，并新增了Enum值，建议先升级服务提供方，这样服务消费方不会传入新值。
* If the Enum is used and added in the incoming parameter,it is suggested that the provider is upgraded firstly, so that the service consumer does not transmit a new value. 

#### 序列化  Serialization
* 服务参数及返回值建议使用POJO对象，即通过set,get方法表示属性的对象。
* For the service parameter and the return value,the usage of a POJO object was suggested, that is, the object of the attribute is represented by the set and get method.
* 服务参数及返回值不建议使用接口，因为数据模型抽象的意义不大，并且序列化需要接口实现类的元信息，并不能起到隐藏实现的意图。
* For the service parameter and the return value,the usage of interface can be suggested. because the meaning of the data model abstraction is not large, and the meta information of interface implementation is needed by the serialization, but the intention of hiding implementation is not achieved; 
* 服务参数及返回值都必需是byValue的，而不能是byRef的，消费方和提供方的参数或返回值引用并不是同一个，只是值相同，Dubbo不支持引用远程对象。
* Both the service parameter and the return value are necessary to be byvalue and cannot be byref, the parameters of consumer and provider or return value references are not the same, only the values are the same, and the dubbo does not support to reference remote object. 

#### 异常 Abnormality

* 建议使用异常汇报错误，而不是返回错误码，异常信息能携带更多信息，以及语义更友好，
* The abnormal error report is recommended, rather than the error code, because the abnormal information can carry more information, and the semantic is more friendly. 
* 如果担心性能问题，在必要时，可以通过override掉异常类的fillInStackTrace()方法为空方法，使其不拷贝栈信息,
* If the performance problem is worried, an abnormal class of fillInStackTrace may be overridden when necessary so that the stack information does not be copied. 
* 查询方法不建议抛出checked异常，否则调用方在查询时将过多的try...catch，并且不能进行有效处理，
* For the query method, throwing the checked abnormality is not recommended,otherwise,the calling party will excessively try ...catch when query.and not capable of being effectively processed. 
* 服务提供方不应将DAO或SQL等异常抛给消费方，应在服务实现中对消费方不关心的异常进行包装，否则可能出现消费方无法反序列化相应异常。
* The service provider should not throw the DAO or SQL and other anomalies to the consumer., the anomalies that the consumer is not concerned is packaged in the service implementation, otherwise, it is possible that the consumer cannot reflect the corresponding abnormality． 

#### 调用　Calls

* 不要只是因为是Dubbo调用，而把调用Try-Catch起来。Try-Catch应该加上合适的回滚边界上。
* The Try-CATCH should be added to a suitable rollback boundary.Not only to call Try-Catch because of Dubbo calls.
* 对于输入参数的校验逻辑在Provider端要有。如有性能上的考虑，服务实现者可以考虑在API包上加上服务Stub类来完成检验。
* There is a validation logic for the input parameters on the Provider.If there is a consideration of performance, the service implementor may consider that the verification is completed on the API packet plus the service Stub class. 
