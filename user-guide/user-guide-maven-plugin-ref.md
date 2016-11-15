[**HOME**](Home) > **用户指南**

### Maven插件参考手册　Maven Plugin Reference

#### mvn dubbo:registry
以缺省的9090端口启动一个简易注册中心 
A simple registry is initiated with the default 9090 port.

样例：以指定的9099端口启动一个简易注册中心
Pattern: A simple registry is initiated with the specified 9090 port.

```sh
mvn dubbo:registry -Dport=9099 
```

#### mvn dubbo:create
(尚未发布) (not yet released).

生成demo服务提供者应用 (Generating demo provider applications )

样例：生成指定接口和版本的服务提供者应用
Pattern: a provider application is generated that specifies an interface and a version.
```sh
mvn dubbo:create -Dapplication=xxx -Dpackage=com.alibaba.xxx -Dservice=XxxService,YyyService -Dversion=1.0.0 
```
