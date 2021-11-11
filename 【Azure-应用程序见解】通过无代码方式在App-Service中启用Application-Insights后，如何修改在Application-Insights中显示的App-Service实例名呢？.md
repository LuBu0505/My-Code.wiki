## 问题描述

在App Service中，可以非常容易的启动Application Insights服务。默认情况中，在Application Insights中查看信息时候，其中的对象名称默认为App Service的URL。非常长，不便于查看。那如何修改为自定义的名称呢？如下图：
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-a48844de0ec6510e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 解题答案

在App Serice的配置页面，添加名为 **APPLICATIONINSIGHTS_ROLE_NAME** 的配置项，它的值就是需要显示在Application Insights中的内容。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-973dfeb1c9e44c0a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

保存添加的设置，App Service会自动重启当前站点。

返回到Applicaiton Insights页面，查看Applicaiton Map页面，即可看见实例名称已经修改成功。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-bfa4ce6a5855ad69.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料：

**Set or override cloud role name** ：[https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-map?tabs=net#set-or-override-cloud-role-name](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-map?tabs=net#set-or-override-cloud-role-name)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用程序见解】](https://www.cnblogs.com/lulight/category/1829116.html)

标签: [Application Insights](https://www.cnblogs.com/lulight/tag/Application%20Insights/), [设置Application Map中的role name](https://www.cnblogs.com/lulight/tag/%E8%AE%BE%E7%BD%AEApplication%20Map%E4%B8%AD%E7%9A%84role%20name/), [APPLICATIONINSIGHTS_ROLE_NAME](https://www.cnblogs.com/lulight/tag/APPLICATIONINSIGHTS_ROLE_NAME/)
