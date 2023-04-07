# 问题描述

使用Azure Redis服务，客户端使用Redisson 3.X , 在近期Microsoft Azure对Redis服务进行大规模变动升级( Redis 版本由 4 升级到 6），对于这次升级的影响有以下的问题？

# 问题解释

## 问题一：Redis 6.0 和 Redisson 3.X 之间是否存在任何兼容问题，或任何性能问题？

Redis 版本 6 与版本 4 兼容，应用程序在版本升级后应继续无缝运行。这一点在Azure Redis的官网中有明确解答：[https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-retired-features#do-i-need-to-update-my-application-to-be-able-to-use-redis-version-6](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-retired-features#do-i-need-to-update-my-application-to-be-able-to-use-redis-version-6),

如果客户端Redis使用的是Redission，根据[Redisson](https://github.com/redisson/redisson#redisson---redis-java-clientwith-features-of-an-in-memory-data-grid)介绍，它完全支持Redis从3.0 到 7.0，所以4.0, 6.0都在Redission的支持范围内。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-6f303fce66fbf3b7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 问题二：数据结构从 Redis 4.0 更改为 6.0，是否存在任何兼容问题？

正确问题一所回答的，Redis 4 和Redis 6是完全兼容，存储在Redis 4的数据（如 String，Set，List等）都不会受到影响。见官方说明：[https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-retired-features#will-my-cache-be-available-during-the-upgrade-process](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-retired-features#will-my-cache-be-available-during-the-upgrade-process) 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-e70540e8ac6de2ca.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 问题三：如何从 Redis 4.0 导出/导入数据到 Redis 6.0，是否支持在线模式？

如果Azure Redis的定价层为高级，则支持导出RDB格式的数据到存储账号，当Redis服务升级到6.0后，也可以再次把数据从存储账号中导入。参考：[https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-how-to-import-export-data](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-how-to-import-export-data)

## 问题四：如果无法在截止日期前(2023 年 6 月 30 日)完成升级任务，是否有备份解决方案？

没有备份方案，如不采取手动升级操作，Redis服务将自动完成升级。答案见：[https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-retired-features#what-happens-to-my-cache-if-i-dont-upgrade-to-redis-version-6-by-june-30-2023](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-retired-features#what-happens-to-my-cache-if-i-dont-upgrade-to-redis-version-6-by-june-30-2023)

如果为缓存安排了维护时段，则升级将在维护时段内进行。使用高级缓存时不太可能发生数据丢失。以防万一, 可以通过导出数据并启用持久性来进一步防止数据丢失。

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure Redis 缓存】](https://www.cnblogs.com/lulight/category/1829107.html)

标签: [Redis 4 升级到 Redis 6 问题](https://www.cnblogs.com/lulight/tag/Redis%204%20%E5%8D%87%E7%BA%A7%E5%88%B0%20Redis%206%20%E9%97%AE%E9%A2%98/)
