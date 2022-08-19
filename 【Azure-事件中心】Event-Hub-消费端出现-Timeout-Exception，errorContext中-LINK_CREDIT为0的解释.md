# 问题描述

在使用Event Hub SDK消费数据过程中，出现大量的Timeout Exception，详细消息为：
com.microsoft.azure.eventhubs.TimeoutException: Entity(xxxxxx): Send operation timed out at 2022-08-15T00:50:12.346Z[Etc/UTC]., errorContext[NS: XXX-XXX.servicebus.chinacloudapi.cn, PATH: XXXXXX, REFERENCE_ID: 43E72AB75C05F043E92D9383B72E962A_G2, LINK_CREDIT: 0]  

# LINK_CREDIT解释
![image.png](https://upload-images.jianshu.io/upload_images/26015776-47c666c22ffb12c8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
（Source Link: [https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-amqp-protocol-guide#flow-control](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-amqp-protocol-guide#flow-control))

以上内容主要解释了 Event Hub使用AMQP协议时，客户端会根据AMQP的架构先创建Connection，然后时Session，最后是Link。而Send/Receive Message就发生在所建立的Link中。

**Network Connection：**
![image.png](https://upload-images.jianshu.io/upload_images/26015776-473404f325db2a96.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**Session & Link**
![image.png](https://upload-images.jianshu.io/upload_images/26015776-37a8ec03c6522ece.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

而在Link中，它通过LINK_CREDIT来进行流量控制：

*   在LINK上，传输只发生于发送者有足够的“LINK_CREDIT(链接信用额度)”时。
*   LINK_CREDIT是接收者使用*流程*行为原语所设置的计数器，其范围是链接。
*   将LINK_CREDIT分配给发送者时，将通过传递消息来尝试用完LINK_CREDIT额度。
*   每个消息传递使剩余的LINK_CREDIT减 1。 当LINK_CREDIT为0时，便会停止传递。

### 参考文档

**AMQP 1.0 in Azure Service Bus and Event Hubs protocol guide ：** [https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-amqp-protocol-guide#flow-control](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-amqp-protocol-guide#flow-control)

*[END]*

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 事件中心】](https://www.cnblogs.com/lulight/category/1829110.html)

标签: [事件中心 Azure Event Hub](https://www.cnblogs.com/lulight/tag/%E4%BA%8B%E4%BB%B6%E4%B8%AD%E5%BF%83%20Azure%20Event%20Hub/), [LINK_CREDIT](https://www.cnblogs.com/lulight/tag/LINK_CREDIT/)
