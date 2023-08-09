# 问题描述

App Service 支持从ACR中直接拉取镜像，并且可以配置持续部署(Continuous Deployment), 它是通过在ACR中添加一个Webhook，然后发送POST请求到 <your app service name>.scm.chinacloudsites.cn/api/registry/webhook 接口，触发App Service从ACR中 pull 新的image。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-fcda05d1480b3d39.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
但是，为什么会出现401 Unauthorized的情况呢？

# 问题解答

从WebHook配置的URL中发现， ACR 发送请求中使用的请求格式如下：

https://$用户名:密码@<your app service name>.scm.chinacloudsites.cn/api/registry/webhook 

而这种用户名和密码的方式在App Service中是一种 Basic Auth的方式([https://github.com/projectkudu/kudu/wiki/Accessing-the-kudu-service#authentication--authorization](https://github.com/projectkudu/kudu/wiki/Accessing-the-kudu-service#authentication--authorization))。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-f368cb1e888868c2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


当创建App Service资源时，默认已经Disabled Basic Auth。所以无法通过用户名:密码完成认证。

## 解决办法

在App Service 的配置页面，启用Basic Auth。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-d10ab046cbf33b15.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

回到ACR页面，在Webhook中点击 ping 按钮, 当获得202响应状态，ACR Webhook 工作正常！
![image.png](https://upload-images.jianshu.io/upload_images/26015776-efe2ae7877dc37af.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 参考资料

App Service Basic Auth : [https://github.com/projectkudu/kudu/wiki/Accessing-the-kudu-service#authentication--authorization](https://github.com/projectkudu/kudu/wiki/Accessing-the-kudu-service#authentication--authorization)

为 Azure 应用服务配置部署凭据：[https://docs.azure.cn/zh-cn/app-service/deploy-configure-credentials?tabs=cli#disable-basic-authentication](https://docs.azure.cn/zh-cn/app-service/deploy-configure-credentials?tabs=cli#disable-basic-authentication)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
