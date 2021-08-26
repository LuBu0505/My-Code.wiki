## 问题描述

如何定期自动重启 Azure App Service Plan(应用服务计划)？ 因一个App Service Plan 下包含多个应用服务，如果能统一通过应用服务计划来重启所有的应用，则有利于统一管理。

## 问题回答

应用服务计划( **Azure App Service Plan** )是没有办法手动重启的。但可以通过逐一重启应用服务计划下的所有应用来实现目的。通过REST API + 定时运行任务实现定期重启的需求。

**1 列出订阅下的所有应用服务计划：**[https://docs.microsoft.com/zh-cn/rest/api/appservice/app-service-plans/list](https://docs.microsoft.com/zh-cn/rest/api/appservice/app-service-plans/list)
![2021082501.png](https://upload-images.jianshu.io/upload_images/26015776-585fb5dc6802f013.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**2 列出应用服务计划下的所有应用：**[https://docs.microsoft.com/zh-cn/rest/api/appservice/app-service-plans/list-web-apps](https://docs.microsoft.com/zh-cn/rest/api/appservice/app-service-plans/list-web-apps)
![2021082502.png](https://upload-images.jianshu.io/upload_images/26015776-1d2e1289ae6cec8f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**3 重启webApp：**[https://docs.microsoft.com/zh-cn/rest/api/appservice/web-apps/restart](https://docs.microsoft.com/zh-cn/rest/api/appservice/web-apps/restart)
![2021082503.png](https://upload-images.jianshu.io/upload_images/26015776-ca64b1877cc203ae.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


由于以上是Global的文档，所以在中国区测试时(China Azure)，需要将 （**Endpoint**：https://management.azure.com/） 替换为 **中国区的**（**Endpoint** ： https://management.chinacloudapi.cn/）
