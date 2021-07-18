## 问题描述

在通知中心的页面中显示支持BaiDu，介绍一下支持的是百度(Baidu)的什么吗？Azure的这个功能在国内使用的时候是否可以保证国内安卓手机的信息送达率？
![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-e7434614309f765b?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 问题解答

通知中心的页面中的Baidu指的是支持百度推送平台，由于 Google Play 和 FCM (Firebase Cloud Messaging) 在中国不可用，必须使用其他的应用商店和推送服务。 百度就是其中的一个，也是通知中心目前所使用的。
![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-0cdbaa120813d6c1?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

应用程序开发者必须登录到百度门户，注册成为百度开发者，创建一个云推送项目并获得应用程序相应的标识符（UserId 和 ChannelId），然后从 Azure 管理门户将标识符插入 Azure Notification Hub。

此后，就可以使用其客户端应用程序中更新的 Notification Hub Android SDK 向此 Notification Hub 注册该设备，然后使用更新的 Service Bus/Notification Hub.NET SDK 来发送推送通知，该通知将通过百度云推送服务传递到注册的 Android 设备。

### 信息送达率？

由于推送通知取决于第三方平台通知系统（例如 Apple Push Notification 服务 (APNs)、百度云等），因此这些消息的传递没有 保证。 
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-194296d62e1ed590?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

由于平台通知服务非常强大，通知往往在几秒内即可抵达设备。 如果推送通知服务进行限制，通知中心会应用指数回退策略。 如果推送通知服务在 30 分钟之内都无法访问，会实施一个策略，让消息过期并永久删除它们。

### 参考资料

用百度云推送的介绍：[https://docs.azure.cn/zh-cn/notification-hubs/configure-baidu-cloud-push](https://docs.azure.cn/zh-cn/notification-hubs/configure-baidu-cloud-push)

通过百度开始使用通知中心:[https://docs.azure.cn/zh-cn/notification-hubs/notification-hubs-baidu-china-android-notifications-get-started](https://docs.azure.cn/zh-cn/notification-hubs/notification-hubs-baidu-china-android-notifications-get-started)

什么是通知中心 SLA？[https://docs.azure.cn/zh-cn/notification-hubs/notification-hubs-push-notification-faq#what-is-the-notification-hubs-sla](https://docs.azure.cn/zh-cn/notification-hubs/notification-hubs-push-notification-faq#what-is-the-notification-hubs-sla)

推送通知服务问题：[https://docs.azure.cn/zh-cn/notification-hubs/notification-hubs-push-notification-fixer#push-notification-service-issues](https://docs.azure.cn/zh-cn/notification-hubs/notification-hubs-push-notification-fixer#push-notification-service-issues)

 【END】

当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [百度推送服务](https://www.cnblogs.com/lulight/tag/%E7%99%BE%E5%BA%A6%E6%8E%A8%E9%80%81%E6%9C%8D%E5%8A%A1/), [微软通知中心](https://www.cnblogs.com/lulight/tag/%E5%BE%AE%E8%BD%AF%E9%80%9A%E7%9F%A5%E4%B8%AD%E5%BF%83/), [Azure Notification Hub](https://www.cnblogs.com/lulight/tag/Azure%20Notification%20Hub/)
