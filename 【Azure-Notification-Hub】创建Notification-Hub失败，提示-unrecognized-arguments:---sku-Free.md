# 问题描述

用Azure CLI命令创建 Notification Hub，报错不识别的参数 --Free SKU
![image](https://upload-images.jianshu.io/upload_images/26015776-b97af07904ca16c2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题解答

经测试发现，在创建Notification Hub前，需要创建 Notification Hub Namespace，而在创建Namespace时候，需要指定资源的定价层（如： --sku Free），所以当在Namespace下创建Notification Hub时，就不在需要指定 --SKU参数。 

正确的创建 CLI命令为：

```
#1： 创建notification hub namespace 

az notification-hub namespace create --resource-group test --name testnhns001 --location chinaeast --sku Free 


#2： 创建notification hub

az notification-hub create --resource-group test --namespace-name testnhns001 --name testnhub01 --location chinaeast

```

![image](https://upload-images.jianshu.io/upload_images/26015776-baeef5ccd15bc214.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 参考文档

使用 Azure CLI 创建 Azure 通知中心 ： [https://docs.azure.cn/zh-cn/notification-hubs/create-notification-hub-azure-cli](https://docs.azure.cn/zh-cn/notification-hubs/create-notification-hub-azure-cli)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [Azure Notification Hub](https://www.cnblogs.com/lulight/tag/Azure%20Notification%20Hub/), [unrecognized arguments: --sku Free](https://www.cnblogs.com/lulight/tag/unrecognized%20arguments%3A%20--sku%20Free/)
