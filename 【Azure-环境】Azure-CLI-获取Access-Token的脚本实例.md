# 问题描述

如何使用azure CLI命令获取到中国区的Access Token呢？

# 问题解答

首先，需要通过 az cloud set --name AzureChinaCloud 来设置登录中国区的环境

然后，通过 az login 登录成功

最后，就可以设定特定的订阅号(subscription id), 通过 az account get-access-token  获取到正确的Access Token

详细命令如下：
```
az cloud set --name AzureChinaCloud

az login 

az account set --subscription xxxxxxxx-8b0c-xxxx-1fb3-xxxxxxxxxxxx

az account get-access-token --subscription  xxxxxxxx-8b0c-xxxx-1fb3-xxxxxxxxxxxx
```

执行结果展示：
![image](https://upload-images.jianshu.io/upload_images/26015776-348a216931e1c529.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 参考资料

Get access token using Azure CLI or Azure PowerShell：[https://learn.microsoft.com/en-us/azure/healthcare-apis/get-access-token?tabs=azure-cli](https://learn.microsoft.com/en-us/azure/healthcare-apis/get-access-token?tabs=azure-cli)

az account get-access-token: [https://learn.microsoft.com/en-us/cli/azure/account?view=azure-cli-latest#az-account-get-access-token](https://learn.microsoft.com/en-us/cli/azure/account?view=azure-cli-latest#az-account-get-access-token)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [az account get-access-token](https://www.cnblogs.com/lulight/tag/az%20account%20get-access-token/)
