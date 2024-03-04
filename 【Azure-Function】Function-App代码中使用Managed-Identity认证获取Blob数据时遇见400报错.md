# 问题描述

在Azure Function中，使用如下代码读取Blob内容：

 ```
try { 
// Retrieve the file from Azure Blob Storage
 BlobServiceClient bsclient = new BlobServiceClient(new Uri($"https://{SourceSA}.blob.core.chinacloudapi.cn"),new ManagedIdentityCredential(ClientID));
    BlobContainerClient containerClient = bsclient.GetBlobContainerClient(ContainerName);
    BlobClient sourceBlobClient = containerClient.GetBlobClient($"{sourcepathWithoutContainer}");
    MemoryStream SourceFileStream = new MemoryStream(); await sourceBlobClient.DownloadToAsync(SourceFileStream);
    SourceFileStream.Position = 0; // ... Process Logic Process ...
} catch (Exception ex)
{
    log.LogError(ex, "An error occurred while encrypting the file."); return new ObjectResult($"Error: {ex.Message}");
}
 ```

遇见了400(Bad Request)错误 **ManagedIdentityCredential authentication failed: Service request failed.**

在Azure Funciton所匹配的Application Insights分析页面中，发现在GET /msi/token 请求返回400。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-ad131fe0c2e0ba65.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

查看Function代码，发现**ClientID**参数取值是从Application Setting引用Azure Key Vault的Secret值来实现的。 而400的错误表示为客户端发起的请求URL有错误，所以怀疑是**ClientID**并不是正确的值。

进一步分析，在修改Key Vault Secret中的值后，Function App会缓存从Key Vault中获取的机密值，并且每24小时才会重新提取一次。

详见：[https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references?tabs=azure-cli#rotation](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references?tabs=azure-cli#rotation)
![image.png](https://upload-images.jianshu.io/upload_images/26015776-886f8487248251c1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


虽然文中说明重启Function App或 App Service 可以获取到新的值，但是，有时候重启应用并没有效，还需要更多的从Application Setting中修改一次才可以缓解它。

例如：KeyVault references - are returned values cached in the App Service  ： [https://github.com/MicrosoftDocs/azure-docs/issues/36650](https://github.com/MicrosoftDocs/azure-docs/issues/36650) 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-eb35c60f4b57fa6a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

1.  [KeyVault references - are returned values cached in the App Service · Issue #36650 · MicrosoftDocs/azure-docs · GitHub](https://github.com/MicrosoftDocs/azure-docs/issues/36650)
2.  [Use Key Vault references - Azure App Service | Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references?tabs=azure-cli#rotation)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
