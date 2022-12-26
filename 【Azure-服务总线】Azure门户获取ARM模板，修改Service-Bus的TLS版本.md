# 问题描述

在Azure中创建Sverice Bus服务后，如果想修改服务的TLS版本，是否有办法呢？

# 问题解答

通过Service Bus的ARM模板，修改属性值中的 minimumTlsVersion，可以设置Service Bus服务最低支持的TLS版本，如1.0, 1.1, 1.2

## 操作步骤为：

1）进入Service Bus资源所在的资源组，选择部署，以查看其ARM模板
![image](https://upload-images.jianshu.io/upload_images/26015776-cead46b41cee3863.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2）点击模板页面上的“部署”案例，即可编辑当前生成的ARM模板后，直接部署。
![image](https://upload-images.jianshu.io/upload_images/26015776-3b0663007ce69db6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

3）编辑模板，如修改 minimumTlsVersion 为1.1后。保存并部署修改后的模板。
![image](https://upload-images.jianshu.io/upload_images/26015776-6f12cb8927523c9a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**PS:** 如果ARM 模板文件中没有 minimumTlsVersion属性，可以直接按照下图格式添加。 

## 参考资料

为服务总线命名空间配置最低 TLS 版本 : [https://docs.azure.cn/zh-cn/service-bus-messaging/transport-layer-security-configure-minimum-version](https://docs.azure.cn/zh-cn/service-bus-messaging/transport-layer-security-configure-minimum-version)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 服务总线】](https://www.cnblogs.com/lulight/category/1829109.html)

标签: [Azure Service Bus](https://www.cnblogs.com/lulight/tag/Azure%20Service%20Bus/), [最低TLS版本设置](https://www.cnblogs.com/lulight/tag/%E6%9C%80%E4%BD%8ETLS%E7%89%88%E6%9C%AC%E8%AE%BE%E7%BD%AE/), [ARM minimumTlsVersion](https://www.cnblogs.com/lulight/tag/ARM%20minimumTlsVersion/)
