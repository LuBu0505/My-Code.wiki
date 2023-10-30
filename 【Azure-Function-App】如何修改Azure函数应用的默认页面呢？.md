# 问题描述

当在Azure中创建了一个函数应用(Function App)后，访问默认URL会得到一个默认的页面。是否有办法修改这个默认页面呢？
![image.png](https://upload-images.jianshu.io/upload_images/26015776-a9c179e8c5d99b3e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

在之前的博文中，介绍了修改App Service的默认页面。

**1：【Azure 应用服务】App Service 默认页面暴露Tomcat版本信息，存在安全风险** ：https://www.cnblogs.com/lulight/p/17464365.html

**2：【Azure 应用服务】部署Azure Web App时，是否可以替换hostingstart.html文件呢？ ：** [https://www.cnblogs.com/lulight/p/14751060.html](https://www.cnblogs.com/lulight/p/14751060.html)

**3：【Azure 应用服务】FTP 部署 Vue 生成的静态文件至 Linux App Service 后，访问App Service URL依旧显示Azure默认页面问题 ： **[https://www.cnblogs.com/lulight/p/15180884.html](https://www.cnblogs.com/lulight/p/15180884.html)

但是，在Function App，进入kudu站点，然后查看home/site/wwwroot目录下文件，发现没有hostingstart.html文件。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-247d4863203b0f98.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


所以无法修改Function App的默认Home页面。 但是，可以通过配置参数(AzureWebJobsDisableHomepage)来禁用Homepage。参考官网:[https://docs.azure.cn/zh-cn/azure-functions/functions-app-settings#azurewebjobsdisablehomepage](https://docs.azure.cn/zh-cn/azure-functions/functions-app-settings#azurewebjobsdisablehomepage)

> 值为 `true` 将禁用针对函数应用根 URL 显示的默认登陆页。 默认值为 `false`。

## 操作步骤

1）在Function App的配置页面添加参数 AzureWebJobsDisableHomepage = true
![image.png](https://upload-images.jianshu.io/upload_images/26015776-ac87065fc5a33f98.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


2）访问Function默认URL，对比配置前后差别。 返回代码204 No Content
![image.png](https://upload-images.jianshu.io/upload_images/26015776-8e918e8af4405fcb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

Azure Functions 的应用设置参考：[https://docs.azure.cn/zh-cn/azure-functions/functions-app-settings#azurewebjobsdisablehomepage](https://docs.azure.cn/zh-cn/azure-functions/functions-app-settings#azurewebjobsdisablehomepage)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
