# 问题描述

在App Service的TLS/SSL settings页面，切换到Private Key Certificates (.pfx)，通过Import Key Vault Certificate方式上传证书，提示成功，实际没有上传成功。通过Upload Certificate的方式上传证书，输入正确的密码，提示失败。使用Import Key Vault Certificate，导入Key Vault中的证书，也无法成功。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-71d0decc1b37ef30.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题解答

在查看App Service的操作日志后，发现问题原因是当前的App Service执行过Move Resource Group的操作，而上传证书的绑定到新的Resource Group所在的WebSpace，而不是App Service所在的WebSpace，因为WebSpace在最开始创建后，就无法修改。移动到其他资源组的时候也不会修改App Service的WebSpace。

**英文解释如下：**

Site 'app service name' was originally created in 'old group name xxx' resource group, but later moved to 'new group name ***' resource group. If you are trying to import certificate to this site, then the certificate will be in the WebSpace of 'new group name ***' resource group. But your website will still be in 'old group name xxx' resource group and hence will not be able to use the imported certificate.

Recommendation:
Try importing certificate from another site that is still in the original  'old group name xxx' resource group. Or upload this certificate to right WebSpace using this below CLI command:
```
• az webapp config ssl import --name WebsiteName --resource-group WebsiteRGName --key-vault MyKeyVault --key-vault-certificate-name MyCertificateName
• az webapp config ssl upload --name WebsiteName --resource-group WebsiteRGName --certificate-file MyPfx.pfx --certificate-password Mypassword
```

**如果不使用上面的指令，则可以使用如下的步骤来导入证书：**

1.  在旧的Resource Group 中新建一个App Service, 位于同样的区域中，并且和目标App Service使用同样的Operating System
2.  在新建的App Service中上传 Key Vault中的证书
3.  在目标App Service中确认可以看到证书
4.  删除新建的Web app
5.  再次在目标App Service中确认可以看到证书并正常使用

[END]

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [导入证书失败](https://www.cnblogs.com/lulight/tag/%E5%AF%BC%E5%85%A5%E8%AF%81%E4%B9%A6%E5%A4%B1%E8%B4%A5/), [Private Key Certificates (.pfx)](https://www.cnblogs.com/lulight/tag/Private%20Key%20Certificates%20%28.pfx%29/), [az webapp config ssl import](https://www.cnblogs.com/lulight/tag/az%20webapp%20config%20ssl%20import/), [az webapp config ssl upload](https://www.cnblogs.com/lulight/tag/az%20webapp%20config%20ssl%20upload/)
