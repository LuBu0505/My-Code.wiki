# 问题描述

原来部署在VM 里的 Redis 能直接迁移到 Azure Cache for Redis？ 需要改动代码吗？

# 问题解答

以上问题需要从两个方面来解答。

## 第一：VM中Redis的数据转移到 Azure Redis？

可以通过多种方式从一个缓存数据转移到另一个缓存。 

1.  **通过 RDB 文件导出和导入数据**：在Azure Redis上需要高级版才支持导入数据。

2.  **以编程方式迁移数据**：需要自定义代码。[https://docs.microsoft.com/zh-cn/azure/azure-cache-for-redis/cache-migration-guide#migrate-programmatically](https://docs.microsoft.com/zh-cn/azure/azure-cache-for-redis/cache-migration-guide#migrate-programmatically)
![image](https://upload-images.jianshu.io/upload_images/26015776-440ab035818bdce8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 第二：如果不在意已有的数据，只是Redis客户端连接方式改动？是否需要改动代码呢？

对于之前连接到VM Redis的应用代码，需要从三个方面来对比: **Host Name**,** Port **和** Key**

**1) Host Name： ** VM 中自建的Redis，可以使用IP Address来连接，但Azure Redis为PaaS服务，所以IP地址不固定，需要使用Azure Redis的默认域名进行连接。

**2) Port：**端口根据需要 SSL 或 非SSL，使用6380或这6379端口。

**3) Key：**本地可以不使用Key，但是Azure Redis则必须使用Key连接。

同时，微软提供了各种语言的示例代码：[https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-web-app-howto](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-web-app-howto)

*   [编码 .NET Framework 应用](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-dotnet-how-to-use-azure-redis-cache)
*   [编码 .NET Core 应用](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-dotnet-core-quickstart)
*   [编码 ASP.NET Web 应用](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-web-app-howto)
*   [编码 Java 应用](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-java-get-started)
*   [编码 Node.js 应用](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-nodejs-get-started)
*   [编码 Python 应用](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-python-get-started)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure Redis 缓存】](https://www.cnblogs.com/lulight/category/1829107.html)

标签: [Azure Redis](https://www.cnblogs.com/lulight/tag/Azure%20Redis/), [Redis 能直接迁移到 Azure Cache for Redis](https://www.cnblogs.com/lulight/tag/Redis%20%E8%83%BD%E7%9B%B4%E6%8E%A5%E8%BF%81%E7%A7%BB%E5%88%B0%20Azure%20Cache%20for%20Redis/)
