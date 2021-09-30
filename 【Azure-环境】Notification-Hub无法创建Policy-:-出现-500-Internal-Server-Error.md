## 问题描述

Notification Hub出现问题,无法创建Policy(Rule)。 获得的错误消息：

Error: Error making Read request on Authorization Rule "notification-hub-auth-rule" (Notification Hub "nh-verify-notify" / Namespace "nh-verify-notify-namespace" / Resource Group "nh-state"): notificationhubs.Client#GetAuthorizationRule: Failure responding to request: StatusCode=500 -- Original Error: autorest/azure: error response cannot be parsed: "\"Internal Server Error\"" error: json: cannot unmarshal string into Go value of type azure.RequestError

当通过Azure Notification Hub门户，创建Policy时，遇见相同问题：
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-597366b1692a2b77?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 问题答案

在通过Azure Support的帮助定位后，证明这个问题是 Notification Hub服务升级后的Bug。由此，当Azure上的服务遇见问题，在初步排除使用的错误后，最快的解决办法就是找Azure Support来解决问题：
[https://support.azure.cn/zh-cn/support/support-azure ](https://support.azure.cn/zh-cn/support/support-azure%20)
![2021092902.png](https://upload-images.jianshu.io/upload_images/26015776-ad24763ed4c0ed71.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [在线提交工单](https://www.cnblogs.com/lulight/tag/%E5%9C%A8%E7%BA%BF%E6%8F%90%E4%BA%A4%E5%B7%A5%E5%8D%95/), [Azure Notification Hub](https://www.cnblogs.com/lulight/tag/Azure%20Notification%20Hub/)
