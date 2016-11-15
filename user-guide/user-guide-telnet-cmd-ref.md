[**HOME**](Home) > **用户指南**

### Telnet命令参考手册　 Telnet Command Reference 

Dubbo2.0.5以上版本服务提供端口支持telnet命令，
Service providing ports support telnet commands on above Dubbo 2.0.5 version, 

使用如：examples:

```sh
telnet localhost 20880
```

或者：or

```sh
echo status | nc -i 1 localhost 20880
```

telnet命令可以扩展，参见：[扩展参考手册](dev-guide-spi-reference-manual#telnet命令扩展)。
*Telnet command can extend, see [扩展参考手册] (dev-guide-spi-reference-manual#telnet命令扩展)
status命令所检查的资源也可以扩展，参见：[扩展参考手册](dev-guide-spi-reference-manual#状态检查扩展)。
The resource of status command checking can also extend ,see the [扩展参考手册](dev-guide-spi-reference-manual#状态检查扩展)。
#### ls

(list services and methods)

* ls: 显示服务列表。Showing list of services
* ls -l: 显示服务详细信息列表。 Showing the detail information list of services.
* ls XxxService: 显示服务的方法列表。Showing the method lsit of services.
* ls -l XxxService: 显示服务的方法详细信息列表。 Showing the detail information method list of services.

#### ps

(print server ports and connections)

* ps: 显示服务端口列表。Showing the ports list of services.
* ps -l: 显示服务地址列表。Showing the address list of services
* ps 20880: 显示端口上的连接信息。Showing the connections information on ports.
* ps -l 20880: 显示端口上的连接详细信息。 Showing the detail connection information on ports

#### cd

(change default service)

* cd XxxService: 改变缺省服务，当设置了缺省服务，凡是需要输入服务名作为参数的命令，都可以省略服务参数。
* cd XxxService:The default service is changed, and the default service is set, in this way, the service parameter can be omitted as long as it needs to input service name as the command.
* cd /: 取消缺省服务。Canceling the default service. 

#### pwd

(print working default service)

* pwd: 显示当前缺省服务。Showing the current default service.

#### trace

* trace XxxService: 跟踪1次服务任意方法的调用情况。 Tracking one time calling of any service method 
* trace XxxService 10: 跟踪10次服务任意方法的调用情况。Tracking ten times calling of any service method 
* trace XxxService xxxMethod: 跟踪1次服务方法的调用情况 Tracking one time calling of service method
* trace XxxService xxxMethod 10: 跟踪10次服务方法的调用情况。Tracking ten times calling of service method

#### count

* count XxxService: 统计1次服务任意方法的调用情况。Counting one time calling of any service method
* count XxxService 10: 统计10次服务任意方法的调用情况。Counting ten times calling of any service method
* count XxxService xxxMethod: 统计1次服务方法的调用情况。Counting one time calling of service method
* count XxxService xxxMethod 10: 统计10次服务方法的调用情况。Counting ten times calling of service method

#### invoke

* invoke XxxService.xxxMethod({"prop": "value"}): 调用服务的方法。the method of invoking services.
* invoke xxxMethod({"prop": "value"}): 调用服务的方法(自动查找包含此方法的服务)。the method of invoking services( lookup the service including this method automatically)

#### status

* status: 显示汇总状态，该状态将汇总所有资源的状态，当全部OK时则显示OK，只要有一个ERROR则显示ERROR，只要有一个WARN则显示WARN。
* status: the status summaries are displayed, status of all the resources are summarized, and the ok is displayed when everything is ok, if there is one error, the error is displayed, and whenever there is a warn, the warn is displayed. 
* status -l: 显示状态列表。Showing the status list

#### log

2.0.6以上版本支持 Supporting above vision 2.0.6.

* log debug: 修改dubbo logger的日志级别 Modifying the log class of dubbo logger
* log 100: 查看file logger的最后100字符的日志 Checking the last 100 characters log of file logger

#### help

* help: 显示telnet命帮助信息。Showing telnet command help information 
* help xxx: 显示xxx命令的详细帮助信息。Showing xxx command detail help information.

#### clear

* clear: 清除屏幕上的内容。Clearing the contends on the screen 
* clear 100: 清除屏幕上的指定行数的内容。Clearing contends of the specify lines on the screen.

#### exit

* exit: 退出当前telnet命令行。 Exiting the current telnet command lines.