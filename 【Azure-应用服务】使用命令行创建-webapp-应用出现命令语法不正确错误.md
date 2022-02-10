# 问题描述

根据Azure App Service 入门文档 “[快速入门：在 Linux 上的 Azure 应用服务中创建 Python 应用](https://docs.azure.cn/zh-cn/app-service/quickstart-python?tabs=bash&pivots=python-framework-flask#deploy-the-sample)” 在创建App Service应用时候出现了命令语法不正确的提示!
![image](https://upload-images.jianshu.io/upload_images/26015776-3471c616ddbefdab.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题解答

是因为 App Service名称中带有 <> 不符合命名规则导致，所以如想创建的 App Service名称为 web-test，可以修改命令如下：
```
az webapp up --sku B1 --name web-test
```

通过Azure 门户创建App Service，就可以得到“无效字符”的错误提示
![image](https://upload-images.jianshu.io/upload_images/26015776-d998f35ea3888235.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料

**az webapp up 命令详细**：[https://docs.microsoft.com/en-us/cli/azure/webapp?view=azure-cli-latest#az_webapp_up](https://docs.microsoft.com/en-us/cli/azure/webapp?view=azure-cli-latest#az_webapp_up)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [命令语法错误](https://www.cnblogs.com/lulight/tag/%E5%91%BD%E4%BB%A4%E8%AF%AD%E6%B3%95%E9%94%99%E8%AF%AF/)
