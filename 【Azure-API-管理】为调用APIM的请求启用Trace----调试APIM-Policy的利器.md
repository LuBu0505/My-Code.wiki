# 问题描述

在APIM中，通过门户上的 Test 功能，可以非常容易的查看请求的Trace信息，帮助调试 API 对各种**Policy**，在**Inbound**，**Backend**, **Outbound**部分的耗时问题，对其进行错误消息的排查。
![image](https://upload-images.jianshu.io/upload_images/26015776-98380229b1902f88.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

但是，当调用APIM 请求遇见错误，且不容易通过门户Test复现，需要在真实的请求中添加Trace，如何实现呢？

# 问题解答

问题的关键在于调用APIM请求时，Request Header 中必须包含的参数 **Ocp-Apim-Trace**， 并设置值为True。需要注意的是**Ocp-Apim-Trace **需要和 **Ocp-Apim-Subscription-Key** 配对出现，才能起效。 当请求发送后，请求从APIM的响应(Response)的Header中会包含 `**ocp-apim-trace-location**，它的值就是该请求的Trace文件在Stroage Account存储的URL，下载到本地后即可查看Trace内容。`

## **Request Header：**
```
Ocp-Apim-Subscription-Key: 【需要替换为您使用APIM的订阅Key，附录中介绍如何获取】
Ocp-Apim-Trace: true
```

## **Response Hader：**
```
ocp-apim-apiid: echo-api
ocp-apim-operationid: create-resource
ocp-apim-subscription-key: 1c29xxxxxxxxxxxxxxxxxx14
ocp-apim-subscriptionid: master
ocp-apim-trace-location: https://apimstxxxxxxxxxxxxxxxxxyes.blob.core.chinacloudapi.cn/apiinspectorcontainer/hgtE3oZBC-JQDrgxxxxx
```

## 动画展示通过Postman设置 Ocp-Apim-Trace 和获取Trace文件：
![image](https://upload-images.jianshu.io/upload_images/26015776-fe9187e3cf38cc96.gif?imageMogr2/auto-orient/strip)

### 附录一：如何从APIM门户中获取到 Ocp-Apim-Subscription-Key

登录Azure APIM门户 --> 进入左侧 Subscriptions目录，在Subscriptions 列表中选择与当前使用API对应的Subscription Key
![image](https://upload-images.jianshu.io/upload_images/26015776-8184ff8e68a04c89.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料

**教程：使用请求跟踪调试 API**：[https://docs.azure.cn/zh-cn/api-management/api-management-howto-api-inspector](https://docs.azure.cn/zh-cn/api-management/api-management-howto-api-inspector)

**Azure API 管理中的订阅：** [https://docs.azure.cn/zh-cn/api-management/api-management-subscriptions](https://docs.azure.cn/zh-cn/api-management/api-management-subscriptions)
