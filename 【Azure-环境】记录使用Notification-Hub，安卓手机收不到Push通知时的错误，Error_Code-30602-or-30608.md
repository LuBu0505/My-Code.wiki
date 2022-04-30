# 问题描述

使用Azure Notification Hub + Baidu 推送遇见的两次报错为：

1\. {"request_id":2921358089,"error_code":30602,"error_msg":"request params not valid. parameter user_id is not numeric"}

2\. {"request_id":2761069009,"error_code":30608,"error_msg":"bind relation not found. "}
![image.png](https://upload-images.jianshu.io/upload_images/26015776-426d31d644effda3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

因为错误消息是由百度推送返回到Azure Notification Hub，所以这个错误的解释需要从百度推送端进行分析。根据百度云推送的服务端错误码列表([https://push.baidu.com/doc/restapi/error_code](https://push.baidu.com/doc/restapi/error_code))查看 30602 和 30608。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-419d7a877edf8166.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


根据以上解释，错误原因为Userid和Channel ID参数问题，这两个值为用户，设备注册到百度云上后，回传的参数。所以需要检测这两个参数。

## 参考文档

通过百度开始使用通知中心：[https://docs.azure.cn/zh-cn/notification-hubs/notification-hubs-baidu-china-android-notifications-get-started#connect-your-app-to-the-notification-hub](https://docs.azure.cn/zh-cn/notification-hubs/notification-hubs-baidu-china-android-notifications-get-started#connect-your-app-to-the-notification-hub)

百度云推送服务端错误码：[https://push.baidu.com/doc/restapi/error_code](https://push.baidu.com/doc/restapi/error_code)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [Azure Notification Hub](https://www.cnblogs.com/lulight/tag/Azure%20Notification%20Hub/), [Azure 环境](https://www.cnblogs.com/lulight/tag/Azure%20%E7%8E%AF%E5%A2%83/), [百度推送服务](https://www.cnblogs.com/lulight/tag/%E7%99%BE%E5%BA%A6%E6%8E%A8%E9%80%81%E6%9C%8D%E5%8A%A1/)
