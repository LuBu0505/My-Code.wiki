# 问题描述
在App Server的部署中心配置好本地Git 仓库 并推送 git push azure master 分支代码到服务器时，并未发生错误 ，但是服务异常，无法访问到正确的项目文件，始终打开的是App Service的默认首页：https://<your app service name>.chinacloudsites.cn/  

# 问题分析
因为使用Git部署Java时，App Service使用的默认部署路径为 site/wwwroot，而Java默认的根目录为 site/wwwroot/webapps/ 。所以最终的结果是Git部署没有把项目文件部署到正确的目录中。 

**解决办法是：**在 App Service的 配置页面 --> 应用程序设置 页面中添加 ”DEPLOYMNET_TARGET“，并设置值为：/home/site/wwwroot/webapps/
![image](https://upload-images.jianshu.io/upload_images/26015776-6d20e67c484f2eb6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 附录一:  部署War包时，使用ROOT.war为名，就可以使App Service的默认URL打开的项目为所部署war包的内容
![image](https://upload-images.jianshu.io/upload_images/26015776-bac0c766fcb23191.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料
如何在 Web 应用上部署 Spring Boot 项目： [https://docs.azure.cn/zh-cn/articles/azure-operations-guide/app-service-web/aog-app-service-web-howto-deploy-java-spring-boot-project](https://docs.azure.cn/zh-cn/articles/azure-operations-guide/app-service-web/aog-app-service-web-howto-deploy-java-spring-boot-project)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [Git部署Java项目](https://www.cnblogs.com/lulight/tag/Git%E9%83%A8%E7%BD%B2Java%E9%A1%B9%E7%9B%AE/), [DEPLOYMNET_TARGET](https://www.cnblogs.com/lulight/tag/DEPLOYMNET_TARGET/)
