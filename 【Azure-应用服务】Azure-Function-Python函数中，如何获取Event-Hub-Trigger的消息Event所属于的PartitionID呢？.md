# 问题描述

在通过Azure Function消费Event Hub中的消息时，我们从Function 的 Trigger Details 日志中，可以获得当前Funciton中处理的消息是哪一个分区(PartitionID), 偏移量Offset,序列号SequenceNumber 等信息。
![image](https://upload-images.jianshu.io/upload_images/26015776-6904259c749a84a3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

但是在Event的属性中，只发现由PartitionKey存在（该值由消息生产时复制，可以变动，可以为空），根据PartitionKey，无法在应用自己的日志中准确判断分区号（Partition ID).
![image](https://upload-images.jianshu.io/upload_images/26015776-4b2b6925b4190061.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

所以，在Function代码中，应该如何获取到Event的分区号信息呢？

# 问题解答

在Event的属性中，没有直接获取 **PartitionId **的属性，但是有 **PartitionContext** 属性。这个属性为一个JSON格式对象，它的内容中包含了当前的PartitionID，所以可以通过 **event.metadata["PartitionContext"]["PartitionId"] ** 来完成获取分区号的目标。

### 实例代码如下：
```
import logging
import azure.functions as func

def main(events: func.EventHubEvent):
    for event in events:
        logging.info(f'  Function triggered to process a message: {event.get_body().decode()}')
        logging.info(f'  EnqueuedTimeUtc = {event.enqueued_time}')
        logging.info(f'  SequenceNumber = {event.sequence_number}')
        logging.info(f'  Offset = {event.offset}')
        logging.info(f'  PartitionId = {event.metadata["PartitionContext"]["PartitionId"]}')
        #logging.info(f'  PartitionId = {event.metadata["PartitionContext"].PartitionId}')

        # Metadata
        for key in event.metadata:
            logging.info(f'Metadata: {key} = {event.metadata[key]}')
```

### 执行结果如图:
![image](https://upload-images.jianshu.io/upload_images/26015776-e9e3ec6eb23b3406.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 参考资料

**适用于 Azure Functions 的 Azure 事件中心触发器**:[https://docs.azure.cn/zh-cn/azure-functions/functions-bindings-event-hubs-trigger?tabs=in-process%2Cfunctionsv2%2Cextensionv5&pivots=programming-language-python](https://docs.azure.cn/zh-cn/azure-functions/functions-bindings-event-hubs-trigger?tabs=in-process%2Cfunctionsv2%2Cextensionv5&pivots=programming-language-python)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [Azure Function Python](https://www.cnblogs.com/lulight/tag/Azure%20Function%20Python/), [获取Event Hub Trigger的消息Event所属于的PartitionID](https://www.cnblogs.com/lulight/tag/%E8%8E%B7%E5%8F%96Event%20Hub%20Trigger%E7%9A%84%E6%B6%88%E6%81%AFEvent%E6%89%80%E5%B1%9E%E4%BA%8E%E7%9A%84PartitionID/), [event.metadata["PartitionContext"]["PartitionId"]](https://www.cnblogs.com/lulight/tag/event.metadata%5B%22PartitionContext%22%5D%5B%22PartitionId%22%5D/)
