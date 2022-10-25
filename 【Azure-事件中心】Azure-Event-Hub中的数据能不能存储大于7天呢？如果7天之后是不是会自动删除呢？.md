# 问题描述

Event Hub中有个retention的设置为7天，有没有办法增大这个Retention的时间? 如果没办法，是不是超过7天的数据就会被删除？

# 问题解答

因为Azure Event Hub(事件中心)是一个实时事件流引擎，其**设计意图**并不是用于代替数据库以及/或者用作无限期保存的事件流的永久存储。

所以，如果当前创建的Event Hub为标准定价层，最大只能保存数据7天，超过7天后，会被自动删除。

> ### 事件保留
> 
> 根据可配置的基于时间的保留策略从事件中心删除已发布的事件。 下面是一些要点：
> 
> *   “默认”值和可能的“最短”保留期为“1 天(24 小时)” 。
> *   **对于事件中心“标准”层，最长保留期为“7 天” 。**
> *   **对于“高级”和“专用”事件中心，最长保留期为 90 天。**
> *   如果你更改保持期，更改后的设置将应用于所有事件，包括事件中心内已有的事件。

事件中心在配置的保留时间内保留事件，该时间适用于所有分区。 达到保持期后，事件自动被删除。 如果指定的保留期为一天，则该事件将在得到接受后的 24 小时后变为不可用。 无法显式地删除事件。

如果需要将事件存档到超过允许的保留期，可以通过打开“[事件中心捕获](https://learn.microsoft.com/zh-cn/azure/event-hubs/event-hubs-capture-overview)”功能将事件自动存储在 Azure 存储或 Azure Data Lake 中。

捕获介绍：[捕获流式处理事件 - Azure 事件中心 - Azure Event Hubs | Microsoft Docs](https://learn.microsoft.com/zh-cn/azure/event-hubs/event-hubs-capture-overview)

开启捕获：[事件中心 - 使用 Azure 门户捕获流式处理事件 - Azure Event Hubs | Microsoft Docs](https://learn.microsoft.com/zh-cn/azure/event-hubs/event-hubs-capture-enable-through-portal)

## 参考资料

事件保留：[https://learn.microsoft.com/zh-cn/azure/event-hubs/event-hubs-features#event-retention](https://learn.microsoft.com/zh-cn/azure/event-hubs/event-hubs-features#event-retention)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 事件中心】](https://www.cnblogs.com/lulight/category/1829110.html)

标签: [事件中心 Azure Event Hub](https://www.cnblogs.com/lulight/tag/%E4%BA%8B%E4%BB%B6%E4%B8%AD%E5%BF%83%20Azure%20Event%20Hub/), [事件保留期](https://www.cnblogs.com/lulight/tag/%E4%BA%8B%E4%BB%B6%E4%BF%9D%E7%95%99%E6%9C%9F/), [Retention Day](https://www.cnblogs.com/lulight/tag/Retention%20Day/)
