# 问题描述
有何办法可以把原来老环境的Azure Service Bus 配置快速复制到新环境配置，而且原环境不删除

# 问题解答
在通常的做法中，是可以在Service Bus所在的资源组中，通过“移动”功能移动到其他订阅，资源组或者是区域。但这些功能会导致原服务删除，所以不满足需求。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-b18108b427f50539.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


 如果需要保留原来的Service Bus服务，则需要使用新方案：**ARM模板部署**。

1.  将当前区域中的服务总线命名空间导出到 Azure 资源管理器模板。
2.  更新模板中资源的位置。 此外，从模板中删除默认订阅筛选器，因为用户无法创建默认规则，系统会自动创建。
3.  使用该模板将服务总线命名空间部署到目标区域。
4.  验证部署，确保已在目标区域中创建命名空间、队列、主题和主题订阅。

详细步骤见：[https://docs.azure.cn/zh-cn/service-bus-messaging/move-across-regions](https://docs.azure.cn/zh-cn/service-bus-messaging/move-across-regions)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 服务总线】](https://www.cnblogs.com/lulight/category/1829109.html)

标签: [Azure Service Bus](https://www.cnblogs.com/lulight/tag/Azure%20Service%20Bus/), [资源移动](https://www.cnblogs.com/lulight/tag/%E8%B5%84%E6%BA%90%E7%A7%BB%E5%8A%A8/)
