## 问题描述

在Azure上部署一套VUE框架的单页面应用，有什么可以参考的文档呢？

## 问题回答

Azure官方上并没有VUE框架的实例代码，但是可以参考Node JS项目，来进行设置。
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-53f9c211908967cb?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**在 Azure 中创建 Node.js Web 应用：**[https://docs.azure.cn/zh-cn/app-service/quickstart-nodejs?pivots=platform-windows](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.azure.cn%2Fzh-cn%2Fapp-service%2Fquickstart-nodejs%3Fpivots%3Dplatform-windows&data=04%7C01%7Cbulu%40microsoft.com%7Ccbac902174ca4f6d988008d9b2f158a0%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637737572038594235%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=Mpg8Tq%2B%2FEWx0A4TKcynffPRW%2BfbQYF%2FPqjeTGP5lNnI%3D&reserved=0)

**为 Azure 应用服务配置 Node.js 应用：**[https://docs.azure.cn/zh-cn/app-service/configure-language-nodejs?pivots=platform-windows](https://docs.azure.cn/zh-cn/app-service/configure-language-nodejs?pivots=platform-windows)

也可以单独构建一个Docker Image，然后部署在App Service上（Container）。 Azure App Service 也是支持运行自定义容器的。

**Docker--部署vue项目：** [https://www.cnblogs.com/zouzou-busy/p/11838524.html](https://www.cnblogs.com/zouzou-busy/p/11838524.html)

**在 Azure 中运行自定义容器: **[https://docs.microsoft.com/zh-cn/azure/app-service/quickstart-custom-container?tabs=dotnet&pivots=container-linux](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.microsoft.com%2Fzh-cn%2Fazure%2Fapp-service%2Fquickstart-custom-container%3Ftabs%3Ddotnet%26pivots%3Dcontainer-linux&data=04%7C01%7Cbulu%40microsoft.com%7Ccbac902174ca4f6d988008d9b2f158a0%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637737572038594235%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=IBm4T3gtapV14ArBC6ouS1Xcf0kzK6diJ%2FHNYx%2BK3dQ%3D&reserved=0) 和  [https://docs.microsoft.com/zh-cn/azure/app-service/configure-custom-container?pivots=container-linux](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.microsoft.com%2Fzh-cn%2Fazure%2Fapp-service%2Fconfigure-custom-container%3Fpivots%3Dcontainer-linux&data=04%7C01%7Cbulu%40microsoft.com%7Ccbac902174ca4f6d988008d9b2f158a0%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637737572038594235%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=ZIAw%2Ftm3o1yQUNeiHr7J2VoGMMM2uxc%2FRl1kUEypPTQ%3D&reserved=0)
