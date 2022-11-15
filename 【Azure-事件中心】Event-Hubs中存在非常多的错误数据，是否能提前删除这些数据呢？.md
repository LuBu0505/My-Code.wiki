# 问题描述

因为一些特殊原因，Event Hub 里面堆积了很多不需要的数据事件，正常要等事件中的过期时间到后才有Event Hub自动删除掉，但希望能够尽快马上删除，有没有什么手动的方法吗？

# 问题解答

Event Hub是一个数据事件处理服务，最主要的功能就是：接收和发送事件。它并不是一个数据存储服务，数据只是临时性存储在Event Hub中。而在Event Hub的事件临时存储期间(保留期限)之间，数据不可主动删除。
![image](https://upload-images.jianshu.io/upload_images/26015776-c2cf30ec9bb18c92.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料

事件保留  : [https://docs.azure.cn/zh-cn/event-hubs/event-hubs-features#event-retention](https://docs.azure.cn/zh-cn/event-hubs/event-hubs-features#event-retention)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 事件中心】](https://www.cnblogs.com/lulight/category/1829110.html)

标签: [事件中心 Azure Event Hub](https://www.cnblogs.com/lulight/tag/%E4%BA%8B%E4%BB%B6%E4%B8%AD%E5%BF%83%20Azure%20Event%20Hub/), [事件保留 Event retention](https://www.cnblogs.com/lulight/tag/%E4%BA%8B%E4%BB%B6%E4%BF%9D%E7%95%99%20Event%20retention/)
