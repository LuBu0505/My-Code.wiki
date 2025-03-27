# 问题描述

App Service 如何配置私网域名以及证书呢？

# 问题解答

App Service 不支持私网域名，自定义域名必须位于公共DNS服务器上，关于自定义域名详细请参考：[映射现有的自定义 DNS 名称 - Azure App Service | Microsoft Learn](https://learn.microsoft.com/zh-cn/azure/app-service/app-service-web-tutorial-custom-domain?tabs=root%2Cazurecli) 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-311c5ae99a6ff23e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

映射现有的自定义 DNS 名称 : [https://learn.microsoft.com/zh-cn/azure/app-service/app-service-web-tutorial-custom-domain?tabs=root%2Cazurecli](https://learn.microsoft.com/zh-cn/azure/app-service/app-service-web-tutorial-custom-domain?tabs=root%2Cazurecli)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
