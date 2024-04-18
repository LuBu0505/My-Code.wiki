# 问题描述

**`mandatoryRetentionPeriodEnabled `**是Azure数据库的一个设置，用于启用或禁用强制保留期。

这是一种数据保护措施，确保在指定的保留期内，数据不能被删除或修改。

这个设置是为了满足某些行业或应用场景下的合规性需求，比如金融、医疗、政府等场景中，可能需要保留一段时间的数据记录，并在这段时间内，数据不能被修改或删除。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-f3696d178cf0030c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


一：使用 Azure PowerShell 登录。
```
Connect-AzAccount -Environment AzureChinaCloud
```

二：运行 Register-AzProviderFeature cmdlet 以注册订阅以使用强制保留期。（**启用后，就保持等待，或者向Azure团队开工单Push尽快处理**）
```
Set-AzContext -SubscriptionId <SubscriptionId> 

Register-AzProviderFeature -FeatureName mandatoryRetentionPeriodEnabled -ProviderNamespace Microsoft.Resources
```

三：查看注册状态
```
Set-AzContext -SubscriptionId <SubscriptionId> 
Get-AzProviderFeature  -FeatureName mandatoryRetentionPeriodEnabled -ProviderNamespace Microsoft.Resources 
```
![image.png](https://upload-images.jianshu.io/upload_images/26015776-132162b72cb215cf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

[https://learn.microsoft.com/en-us/purview/customer-key-set-up#register-azure-subscriptions-to-use-a-mandatory-retention-period](https://learn.microsoft.com/en-us/purview/customer-key-set-up#register-azure-subscriptions-to-use-a-mandatory-retention-period)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!




