# 问题描述

在部署War包到App Service时，参考文档：（使用 ZIP 或 WAR 文件将应用部署到 Azure 应用服务 ： [https://docs.azure.cn/zh-cn/app-service/deploy-zip#deploy-war-file](https://docs.azure.cn/zh-cn/app-service/deploy-zip#deploy-war-file)) ， 代码被部署到 wwwroot/webapps/root 下面，如何设置可以直接部署到wwwroot下面呢?
```
curl -X POST -u <username> --data-binary @"<war-file-path>" https://<app-name>.scm.chinacloudsites.cn/api/wardeploy
```

# 问题解决

通过在配置下的应用程序设置中添加了**DEPLOYMENT_TARGET **指定部署目录为 **/home/site/wwwroot**，实现部署目录的更改。
![image](https://upload-images.jianshu.io/upload_images/26015776-bb209a4d2587a93b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考文档

使用 ZIP 或 WAR 文件将应用部署到 Azure 应用服务 ： [https://docs.azure.cn/zh-cn/app-service/deploy-zip#deploy-war-file](https://docs.azure.cn/zh-cn/app-service/deploy-zip#deploy-war-file) 

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)
