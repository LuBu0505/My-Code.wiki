## 问题描述

在Azure上部署一套VUE框架的单页面应用，有什么可以参考的文档呢？

## 问题回答

Azure官方上并没有VUE框架的实例代码，但是可以参考Node JS项目，来进行设置。
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-53f9c211908967cb?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**在 Azure 中创建 Node.js Web 应用：**[https://docs.azure.cn/zh-cn/app-service/quickstart-nodejs?pivots=platform-windows](https://docs.azure.cn/zh-cn/app-service/quickstart-nodejs?pivots=platform-windows)

**为 Azure 应用服务配置 Node.js 应用：**[https://docs.azure.cn/zh-cn/app-service/configure-language-nodejs?pivots=platform-windows](https://docs.azure.cn/zh-cn/app-service/configure-language-nodejs?pivots=platform-windows)

**也可以单独构建一个Docker Image，然后部署在App Service上（Container）。 Azure App Service 也是支持运行自定义容器的。**

**Docker--部署vue项目：** [https://www.cnblogs.com/zouzou-busy/p/11838524.html](https://www.cnblogs.com/zouzou-busy/p/11838524.html)

**在 Azure 中运行自定义容器: **[https://docs.microsoft.com/zh-cn/azure/app-service/quickstart-custom-container?tabs=dotnet&pivots=container-linux](https://docs.microsoft.com/zh-cn/azure/app-service/quickstart-custom-container?tabs=dotnet&pivots=container-linux) 和  [https://docs.microsoft.com/zh-cn/azure/app-service/configure-custom-container?pivots=container-linux](https://docs.microsoft.com/zh-cn/azure/app-service/configure-custom-container?pivots=container-linux)

