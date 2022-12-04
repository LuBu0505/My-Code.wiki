# 问题描述
使用Service Bus，发现消息被重复消费。如果要查看某一条消息的具体消费情况，需要那些消息的属性呢？

# 问题解答
使用Azure Service Bus，当消费发送到服务端后，就会生产相关属性，如Partition Key，Message ID，Enqueued Time, Sequence Number等。这些信息可以直接在Server Bus的服务端海量日志中定位到一条消息的具体日志。

例如，发现一条消息ID为 **f10daa8d-193a-4dc1-b6a8-768a3f66fdaa**的消息，存在多次消费的情况。

查看日志就发现：
![image](https://upload-images.jianshu.io/upload_images/26015776-0201c889ed67d868.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

根据上图，确实存在消息从Service Bus服务端传输到消费端总次数为5次。只是前四次都在30秒的锁定时间中都没有收到消费端的Complete信号，所以都记录为放弃，未完成的状态，直到第五次消费后，状态为Completed。

这是因为客户端使用 [**PeekLock**](https://docs.azure.cn/zh-cn/service-bus-messaging/message-transfers-locks-settlement#peeklock) 模式消费时，会对当前消息启用排他锁（默认锁定时间30秒），当30秒内没有收到消费端的Compete状态时，则标记为Abandoned。 

### 参考资料

处置接收操作 PeekLock ：[https://docs.azure.cn/zh-cn/service-bus-messaging/message-transfers-locks-settlement#peeklock](https://docs.azure.cn/zh-cn/service-bus-messaging/message-transfers-locks-settlement#peeklock)

ServiceBusReceivedMessage Class ：[https://learn.microsoft.com/zh-cn/dotnet/api/azure.messaging.servicebus.servicebusreceivedmessage?view=azure-dotnet](https://learn.microsoft.com/zh-cn/dotnet/api/azure.messaging.servicebus.servicebusreceivedmessage?view=azure-dotnet)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 服务总线】](https://www.cnblogs.com/lulight/category/1829109.html)

标签: [Azure Service Bus](https://www.cnblogs.com/lulight/tag/Azure%20Service%20Bus/), [Receive Message PeekLock](https://www.cnblogs.com/lulight/tag/Receive%20Message%20PeekLock/), [Abandoned/Completed](https://www.cnblogs.com/lulight/tag/Abandoned%2FCompleted/)
