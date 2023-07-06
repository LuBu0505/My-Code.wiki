# 问题描述

在使用Azure Service Bus的时候，我们可以根据Queue中目前存在的消息数来判断当前消息是否有积压的情况。![image.png](https://upload-images.jianshu.io/upload_images/26015776-0ec6531005989d57.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


但是，在Event Hub中，因为所有消息都会被存留到预先设定的保留时间(默认是7天)， 所以无法通过消息数来判断当前的消息是否有积压或者是有多余重复消费。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-c5e8aa37d8ac7ce3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


当消费端出现异常情况，在没有incoming的情况下，还是存在大量的outgoing，这种情况如何来提前预警呢？是否可以通过设置告警规则来及时通知运维人员呢？

**如下图这样Outgoing 大于 incoming的情况**
![image.png](https://upload-images.jianshu.io/upload_images/26015776-e377cc99cac86f90.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

在Azure服务中，PaaS资源都可以根据指标数据来设置告警，但是这是基于该服务有这类型指标的情况。

如现在Event Hub中 Outgoing Message 和Incoming Message不匹配的情况，由于Event Hub自身的指标中，并没有一个指标表示 Outgoing 与 Incoming 之间的差距值。 如果需要知道两个指标间的差值，就需要从收集的Metrics指标中进行自定义查询语句，并根据结果进行阈值设定。

## 主要的步骤有：

### 1）收集Event Hub Metrics指标到Log A中

*   设置诊断日志，日志发送到Log Analytics Workspace中
![image.png](https://upload-images.jianshu.io/upload_images/26015776-970cb672396eb682.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


详细步骤，可参考官网：[https://docs.azure.cn/zh-cn/event-hubs/monitor-event-hubs#log-analytics](https://docs.azure.cn/zh-cn/event-hubs/monitor-event-hubs#log-analytics)

### 2）自定义查询语句，在Kusto中进行行列转换，绝对值转换

示例Kusto语句
```
AzureMetrics 
| where ResourceProvider =="MICROSOFT.EVENTHUB" 
| where MetricName =="EHOUTMSGS" or MetricName =="EHINMSGS" 
| project  TimeGenerated, MetricName, Total, TimeGrain 
| evaluate pivot(MetricName,sum(Total)):(TimeGenerated:datetime, EHOUTMSGS:long, EHINMSGS:long,AlertValue:long) 
| project TimeGenerated,EHOUTMSGS, EHINMSGS, AlertValue = abs(EHOUTMSGS - EHINMSGS)

```

#### **说明：**

1： EHOUTMSGS 表示Event Hub Outgoing Messages 统计值

2： EHINMSGS表示 Event Hub Incoming Messages 统计值

3： pivot 函数执行把多行数据转换为多列。此处通过MetricsName的值的不同而转换为 EHOUTMSGS 和 EHINMSGS 两列，并且根据TimeGenerated时间值进行Total统计。在同一个时间点的数据归并为一行数据。

4：AlertValue = abs(EHOUTMSGS - EHINMSGS)， 计算差值并取绝对值，然结果显示为正

#### **PIVOT****使用的前后对比效果：**
![image.png](https://upload-images.jianshu.io/upload_images/26015776-0ea1c6992858c95a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



### 3）设置自定义指标

*   选择 Signal Name 为 Custom Log search
*   输入第二步中的Kusto Query 语句
*   在Measurement选择 AlertVaule， Average， 并以5分钟为一个时间周期进行判断
![image.png](https://upload-images.jianshu.io/upload_images/26015776-c4155097efd9e06e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 4）设置阈值

在Alert Logic 部分中，这是阈值即可。这里也是触发Alert的关键点，需要根据实际情况来决定一个合理的值。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-f58b07be467025b7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


*【结束】*



# 附录：为什么pivot 语句中特意的添加了 输出格式的结构体呢？

> | evaluate pivot(MetricName,sum(Total)):(TimeGenerated:datetime, EHOUTMSGS:long, EHINMSGS:long,AlertValue:long)
![image.png](https://upload-images.jianshu.io/upload_images/26015776-161bc92a94a80094.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


添加OutputSchema的目的就为了避免查询结构体中缺少了需要统计的字段值而报错（'project' operator: Failed to resolve scalar expression named 'EHINMSGS' I）。

如下效果对比：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-dce4158dd6390dd4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
