## 问题描述

在Azure Redis的门户活动日志中，可以查看到的是对于Redis资源本身的操作。但是对于客户端连接到Redis服务后，对服务所做出的读写，或删除操作，是否有日志可以查看到呢？
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-80eddec488db2166?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 问题回答

Redis服务的日志中并不会记录客户端对于Redis服务本身所进行的每一次读写操作的日志，但是它会通过指标的形式来显示这一段时间Get/Set的统计数据，但是无法查看到删除错误的执行(Del)。操作方式为：

**Azure Redis Portal --> Metrics --> Get / Set.**
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-e8751138901e0546?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

其他可以查看的指标还有：[https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-how-to-monitor#available-metrics-and-reporting-intervals](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-how-to-monitor#available-metrics-and-reporting-intervals)

### 参考资料

**活动日志**: [https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-how-to-monitor#activity-logs](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-how-to-monitor#activity-logs)

**监视用于 Redis 的 Azure 缓存**：[https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-how-to-monitor#view-pre-configured-metrics-charts](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-how-to-monitor#view-pre-configured-metrics-charts)

当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure Redis 缓存】](https://www.cnblogs.com/lulight/category/1829107.html)

标签: [Redis Get/Set指标](https://www.cnblogs.com/lulight/tag/Redis%20Get%2FSet%E6%8C%87%E6%A0%87/), [Azure Redis](https://www.cnblogs.com/lulight/tag/Azure%20Redis/)
