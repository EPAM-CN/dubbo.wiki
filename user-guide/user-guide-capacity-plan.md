[**HOME**](Home) > **用户指南**

### 容量规划　Capacity Planning

以下数据供参考：Below data, for reference:

#### 使用Dubbo的会员服务项目 Membership Service Item

* 每天接收4亿次远程调用  400 million remote calls were received everyday.
* 使用12台网站标配机器提供服务(8核CPU,8G内存) 12 web site standard machines are used to provide the services (8 core CPU, 8G memory).
* 平均负载在1以下(对于8核CPU负载很低)  The average load is below 1 (low in the 8-core CPU load).
* 平均响应时间2.3到2.5毫秒，网络开销约占1.5到1.6毫秒(和数据包大小有关)  The average response time is 2.3 to 2.5 ms, the network overhead is about 1.5 to 1.6 ms (these are related to the data packet size). 

#### 使用Dubbo的产品授权服务项目 Authorized Service Item

* 每天接收3亿次远程调用  300 million remote calls were received everyday
* 使用8台网站标配机器提供服务(8核CPU,8G内存)  8 web site standard machines are used to provide the services (8 core CPU, 8G memory).
* 平均负载在1以下(对于8核CPU负载很低) The average load is below 1 (low in the 8-core CPU load).
* 平均响应时间1.4到2.8毫秒，网络开销约占1.0到1.1毫秒(和数据包大小有关)  The average response time is 1.4 to 2.8 ms, the network overhead is about 1.0 to 1.1 ms (these are related to the data packet size)