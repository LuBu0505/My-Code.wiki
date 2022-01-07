# 问题描述
China Azure 上是否有Kakfa服务可以使用呢？


# 问题回答
China Azure并没有专门的Kafka服务，但是可以使用Azure Event Hub. 创建标准版及以上的Event Hub 默认是支持Kafka连接的，可以将事件从使用 Kafka 协议的应用程序流式传输到标准层事件中心。
![2022010701.png](https://upload-images.jianshu.io/upload_images/26015776-134fe313d2273c31.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**详细可以参考博文：**

[【Azure 事件中心】在微软云中国区 (Mooncake) 上实验以Apache Kafka协议方式发送/接受Event Hubs消息 (Java版)](https://www.cnblogs.com/lulight/p/14375190.html)
