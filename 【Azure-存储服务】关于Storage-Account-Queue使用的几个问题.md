**1） 在消费S****torage Queue****中的数据的时候，如何只过滤出 S****ubject ****为”****message/{messageid}****”****这种，去掉****subject****为”****information/{infoid}****”这种数据呢？**

【答】：因为Storage Queue中并没有Filter功能，所以不能再获取消息时候，再Storage Queue服务端进行过滤。只能由客户端获取到全部消息后，对消息中数据进行解析并过滤处理。这需要在receiveMessages 代码块中处理。

**2） Storage Queue****侧如何设置数据的过期时间（目前看到过去时间为****7****天，希望可以设置的更久）**

【答】：在门户上添加消息时，现在只能设置7天或者是Never Expires。 但是在代码中，您可以设置更长的时间。如：Duration timeToLive = Duration.ofDays(11);
![image.png](https://upload-images.jianshu.io/upload_images/26015776-bbe8c5e4fa6a5e1e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**Java 示例代码片段**
```
    // Instantiate a QueueClient which will be // used to create and manipulate the queue
        QueueClient queueClient = new QueueClientBuilder()
                .connectionString(connectStr)
                .queueName(queueName)
                .buildClient(); // // Create the queue // queueClient.create();
        System.out.println("\nAdding messages to the queue..."); for (int i = 0; i < 10; i++) {
            Duration timeToLive = Duration.ofDays(11);
            Duration timeout =Duration.ofSeconds(20);
            queueClient.sendMessageWithResponse("messageText is " +i, null, timeToLive, timeout, null);
        } 

```
![image.png](https://upload-images.jianshu.io/upload_images/26015776-a7d280f93b6df0c5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**3） Storage Queue****侧有没有关于容量，费用等的一些限制呢？**

【答】单个Storage Queue容量的总限制在500TB，消息的大小为64KB，其他的限制见：[https://docs.azure.cn/zh-cn/storage/queues/scalability-targets#scale-targets-for-queue-storage](https://docs.azure.cn/zh-cn/storage/queues/scalability-targets#scale-targets-for-queue-storage) ，费用的计算可参考价格部分：[https://www.azure.cn/pricing/details/storage/queues/](https://www.azure.cn/pricing/details/storage/queues/)
![image.png](https://upload-images.jianshu.io/upload_images/26015776-5ef459c457728c3b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**4） 通过****Java code****是否可以直接从****Storage queue ****拉取数据到****mysql****数据库。**

【答】可以的，需要在接收代码块中，可以添加写入MySQL的代码，完成数据输入数据库。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-93a1229a0d315f24.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
Source: [https://docs.azure.cn/zh-cn/storage/queues/storage-quickstart-queues-java?tabs=powershell%2Cenvironment-variable-windows#receive-and-delete-messages-from-a-queue](https://docs.azure.cn/zh-cn/storage/queues/storage-quickstart-queues-java?tabs=powershell%2Cenvironment-variable-windows#receive-and-delete-messages-from-a-queue)


【END】

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 存储服务】](https://www.cnblogs.com/lulight/category/1906904.html)

标签: [Azure 环境](https://www.cnblogs.com/lulight/tag/Azure%20%E7%8E%AF%E5%A2%83/), [POST方式向Azure Storage Queue中插入Message](https://www.cnblogs.com/lulight/tag/POST%E6%96%B9%E5%BC%8F%E5%90%91Azure%20Storage%20Queue%E4%B8%AD%E6%8F%92%E5%85%A5Message/)
