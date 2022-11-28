# 问题描述

App Service中，如何通过 Application Setting 来配置 Key Vault中的值呢？

# 问题解答

首先，App Service服务可以直接通过引用的方式，无需代码的情况下，为Application Setting中的Key配置Key Vault中保存的值。参考官方文档：[https://docs.azure.cn/zh-cn/app-service/app-service-key-vault-references?tabs=azure-cli#source-application-settings-from-key-vault](https://docs.azure.cn/zh-cn/app-service/app-service-key-vault-references?tabs=azure-cli#source-application-settings-from-key-vault)

以下是具体的操作步骤：

1） 创建App Service资源 和 创建Key Vault资源

2） 在App Service 页面中启用系统分配的托管标识。当然，这一步也可以使用用户创建的托管标识： [https://learn.microsoft.com/zh-cn/azure/active-directory/managed-identities-azure-resources/overview#managed-identity-types](https://learn.microsoft.com/zh-cn/azure/active-directory/managed-identities-azure-resources/overview#managed-identity-types)
![image](https://upload-images.jianshu.io/upload_images/26015776-1391d89d33d7b3fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) 

3）在Key Vault的访问策略页面中，为第二步创建的标识赋予访问Key， Secret，Certificate的权限。
![image](https://upload-images.jianshu.io/upload_images/26015776-fa2a737fc282c5d9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
配置好权限后，进入机密页面，获取访问机密的URL（机密标识符）。如：https://<yourkeyvaultname>.vault.azure.cn/secrets/secret1/
![image](https://upload-images.jianshu.io/upload_images/26015776-d235309b01e991b0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) 

4）回到App Service 配置页面，在应用程序配置中添加与Key Vault 中机密对应的信息, 完整的引用语句为：
```
@Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.cn/secrets/mysecret/)
```

如下图所示
![image](https://upload-images.jianshu.io/upload_images/26015776-675e982c624359d5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

5）配置成功后可以看到**绿色对号图标**，然后在代码中的环境变量中就可以获取到这个key vault中机密的value了。 否则，会出现**红色叉叉图标**

**![image](https://upload-images.jianshu.io/upload_images/26015776-e17092eb4a71fe3a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)** 

### 参考资料

**使用应用服务和 Azure Functions 的 Key Vault 引用** ： [https://docs.azure.cn/zh-cn/app-service/app-service-key-vault-references?tabs=azure-cli#source-application-settings-from-key-vault](https://docs.azure.cn/zh-cn/app-service/app-service-key-vault-references?tabs=azure-cli#source-application-settings-from-key-vault)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [Key Vault](https://www.cnblogs.com/lulight/tag/Key%20Vault/), [@Microsoft.KeyVault()](https://www.cnblogs.com/lulight/tag/%40Microsoft.KeyVault%28%29/), [App Service Get Key Vault](https://www.cnblogs.com/lulight/tag/App%20Service%20Get%20Key%20Vault/)
