# 问题描述

在VS Code中，创建好Function App后部署到Azure中，无法选择Subscriptions

# 问题解答

对于无法使用 VS Code 部署 Function App 到 Azure，最近有一个更新, 导致了Azure Resource 插件的 v0.8.0 版本不支持中国区登录

## 目前的解决办法是：

通过手动安装的方式把VS Code中的Azure Resource插件版本从v0.8.0 降到  v0.7.5。

## 手动安装低版本插件方法：

1）在Azure Resource页面中点击“Install Another Version” 并选择 0.7.5 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-19bffb5f9a6cc6e4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![image.png](https://upload-images.jianshu.io/upload_images/26015776-ee7207f6d6aa6595.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


2) 会提示无法自动下载，选择手动下载
![image.png](https://upload-images.jianshu.io/upload_images/26015776-d882c8a53e8d8341.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/26015776-b46e5997bef80433.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


3) 将下载好的vsix文件进行手动安装。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-997edf8143db1a62.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


4) 安装完成后就可以通过原来 Azure Account 的方式进行登录。

# 参考资料

Latest version (0.8.0) does not support Azure USGovCloud : [https://github.com/microsoft/vscode-azureresourcegroups/issues/768](https://github.com/microsoft/vscode-azureresourcegroups/issues/768)  

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
