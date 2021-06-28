## 问题描述

在**Global**版本的Azure Key Vault 文档中，有一节介绍在Azure VM中使用标识获取访问令牌，调用Key Vault中的资源。但是在示例中，只有curl的命令执行，而没有代码部分。并且访问的resource都是azure.com，那对于中国区，有那些是需要修改的呢? 使用代码如何完成Token的获取呢？
![2021062401.png](https://upload-images.jianshu.io/upload_images/26015776-c9d1a52529d4cdac.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 问题解决

根据原文中curl的命令
```
curl -H Metadata:true "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fmanagement.azure.com/&client_id=<UAMI CLIENT ID>"
```

**把修改为C#代码：**
```
private static readonly string TokenUrl = @"http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fvault.azure.com/&client_id=<UAMI CLIENT ID>";

private static string GetToken(string tokenUrl)
        {
            var request = WebRequest.Create(tokenUrl);
            request.Headers.Add("Metadata", "true");
            var response = request.GetResponse();
            return ParseWebResponse(response, "access_token");
        }
```

**需要注意修改的地方为：**

1） Resource需要修改为中国区endpoint： https%3A%2F%2Fvault.azure.cn

2） Resource 参数值必须与 Azure AD 预期值完全一致。 如果使用资源管理器资源 ID，必须在 URI 的结尾添加斜线。

3）<CLIENT ID> 必须替换为VM中唯一的一个用户标记，当VM有多个用户标记的时候，会遇见400/403错误。
![2021062402.png](https://upload-images.jianshu.io/upload_images/26015776-4fe3d2aae654f484.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 参考资料

**使用 Azure 门户在虚拟机规模集 (VMSS) 上配置 Azure 资源的托管标识：**[https://docs.azure.cn/zh-cn/active-directory/managed-identities-azure-resources/qs-configure-portal-windows-vmss#user-assigned-managed-identity](https://docs.azure.cn/zh-cn/active-directory/managed-identities-azure-resources/qs-configure-portal-windows-vmss#user-assigned-managed-identity)

**使用 VM 标识获取访问令牌，并使用它调用资源管理器**： [https://docs.microsoft.com/zh-cn/azure/active-directory/managed-identities-azure-resources/msi-tutorial-linux-vm-access-arm#get-an-access-token-using-the-vms-identity-and-use-it-to-call-resource-manager](https://docs.microsoft.com/zh-cn/azure/active-directory/managed-identities-azure-resources/msi-tutorial-linux-vm-access-arm#get-an-access-token-using-the-vms-identity-and-use-it-to-call-resource-manager)

*[完]*

当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure Developer】](https://www.cnblogs.com/lulight/category/1869662.html)

标签: [Azure VM用户标识获取访问KeyVault的Token](https://www.cnblogs.com/lulight/tag/Azure%20VM%E7%94%A8%E6%88%B7%E6%A0%87%E8%AF%86%E8%8E%B7%E5%8F%96%E8%AE%BF%E9%97%AEKeyVault%E7%9A%84Token/), [Azure Developer](https://www.cnblogs.com/lulight/tag/Azure%20Developer/)
