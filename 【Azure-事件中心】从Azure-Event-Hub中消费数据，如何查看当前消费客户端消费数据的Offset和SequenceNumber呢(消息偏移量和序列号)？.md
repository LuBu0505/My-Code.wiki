# 问题描述

当通过Azure Event Hub SDK消费Event Hub中的消息时，必须指定一个Storage Account（存储账号）用于保存 Checkpoint (检查点)。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-fe44be96fe011aba.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

比如在C#代码中，需要指定Storage Account Connection String 和一个Blob Container的名称。其他语言代码也是一样，都需要指定Storage Account。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-33fe31d9b7524374.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

那么，在Storage Account中如何查看Offest 和 Sequence Number的值呢？

# 解答如下
![image.png](https://upload-images.jianshu.io/upload_images/26015776-3143fcb1a4e0368b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
如上图，在Azure门户页面中，进入当前使用的Storage Account页面：

1.  在指定的Container中，SDK会自动创建一个以Event Hub Namespace主机域名为名的Folder
2.  然后是Event Hub -> 消费组（默认为 $default) --> Checkpint --> 分区号（从0开始，1，2 ...） 
3.  在以分区号为名称的Blob的元数据(Metadata)记录了sequencenumber 和 offset的值。

***PS: 当删除或修改这个值后，如果重启Event Hub的消费端，这会导致数据从新的OFFSET开始获取。***

## 参考资料

Checkpoint: [https://docs.azure.cn/zh-cn/event-hubs/event-processor-balance-partition-load#checkpointing](https://docs.azure.cn/zh-cn/event-hubs/event-processor-balance-partition-load#checkpointing)

向 Azure 事件中心发送事件及从 Azure 事件中心接收事件 - .NET (Azure.Messaging.EventHubs): [https://docs.azure.cn/zh-cn/event-hubs/event-hubs-dotnet-standard-getstarted-send#receive-events](https://docs.azure.cn/zh-cn/event-hubs/event-hubs-dotnet-standard-getstarted-send#receive-events)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 事件中心】](https://www.cnblogs.com/lulight/category/1829110.html)

标签: [Azure Developer](https://www.cnblogs.com/lulight/tag/Azure%20Developer/), [Azure 环境](https://www.cnblogs.com/lulight/tag/Azure%20%E7%8E%AF%E5%A2%83/), [事件中心 Azure Event Hub](https://www.cnblogs.com/lulight/tag/%E4%BA%8B%E4%BB%B6%E4%B8%AD%E5%BF%83%20Azure%20Event%20Hub/), [Storage Account checkpoint](https://www.cnblogs.com/lulight/tag/Storage%20Account%20checkpoint/), [offset + sequencenumber](https://www.cnblogs.com/lulight/tag/offset%20%2B%20sequencenumber/)
