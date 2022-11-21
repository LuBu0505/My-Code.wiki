# 问题描述

在Azure Function中，执行Powershell的Function脚本时，先后出现

1：[Error] ERROR: The term 'Connect-AzAccount' is not recognized as a name of a cmdlet, function, script file, or executable program. Check the spelling of the name, or if a path was included, verify that the path is correct and try again

2：[Error] ERROR: The term 'Set-AzApplicationGatewayAutoscaleConfiguration' is not recognized as a name of a cmdlet, function, script file, or executable program. Check the spelling of the name, or if a path was included, verify that the path is correct and try again
![image](https://upload-images.jianshu.io/upload_images/26015776-7e9bbbef500f5c82.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题解答

以上错误，和在本地执行Powershell命令一样，就是缺少命令对应的Powershell 模块。 只是PowerShell Function的module配置在文件 **requirements.psd1 **中, 这个文件在创建Powershell Function时候会自动生成在WWWROOT目录下，可以通过Kudu站点(https://<your function app name>.scm.chinacloudsites.cn/)，或者是 App Service Editer 页面进行修改。

***如下图：***
![image](https://upload-images.jianshu.io/upload_images/26015776-86204ed374027f72.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

而 Connect-AzAccount 对应的module为 az.Accounts,  Set-AzApplicationGatewayAutoscaleConfiguration 对应的module为 Az.Network。
![image](https://upload-images.jianshu.io/upload_images/26015776-7538abf65a8b384c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

只要把这两个Modul加入到 requirements.psd1文件中后，重启Function App即可(重启的目的是为了让Funciton App所在实例安装 Poweshell Module）。

## 参考资料

Connect-AzAccount : [https://learn.microsoft.com/en-us/powershell/module/az.accounts/connect-azaccount?view=azps-9.1.0](https://learn.microsoft.com/en-us/powershell/module/az.accounts/connect-azaccount?view=azps-9.1.0)

Set-AzApplicationGatewayAutoscaleConfiguration : [https://learn.microsoft.com/en-us/powershell/module/az.network/set-azapplicationgatewayautoscaleconfiguration?view=azps-9.1.0](https://learn.microsoft.com/en-us/powershell/module/az.network/set-azapplicationgatewayautoscaleconfiguration?view=azps-9.1.0)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [Azure Function](https://www.cnblogs.com/lulight/tag/Azure%20Function/), [Powershell module 修改](https://www.cnblogs.com/lulight/tag/Powershell%20module%20%E4%BF%AE%E6%94%B9/), [The term 'Connect-AzAccount' is not recognized](https://www.cnblogs.com/lulight/tag/The%20term%20%27Connect-AzAccount%27%20is%20not%20recognized/), [Set-AzApplicationGatewayAutoscaleConfiguration](https://www.cnblogs.com/lulight/tag/Set-AzApplicationGatewayAutoscaleConfiguration/)
