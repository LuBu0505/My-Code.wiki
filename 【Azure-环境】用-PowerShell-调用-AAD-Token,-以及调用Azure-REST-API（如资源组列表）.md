## 问题描述

PowerShell 脚本调用Azure REST API， 但是所有的API都需要进行权限验证。要在请求的Header部分带上Authorization参数，并用来对List Resource Group接口进行授权，然后显示Resource Group的Name，Location，和ID ...
![2021111401.png](https://upload-images.jianshu.io/upload_images/26015776-6559c7b4a6eb950e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 问题解答

**第一步：**在Azure AD中注册应用，该应用表示执行PowerShell Script的客户端拥有访问Subscription下资源的权限。如无，则会出现 AuthorizationFailed 错误，详见***附录一：权限问题***

1) 在浏览器上的新标签页中打开 Azure 门户。

2) 导航到“[应用注册](https://portal.azure.cn/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredAppsPreview)”以在 Active Directory 中注册应用。

3) 选择“新注册”。 在“注册应用程序”页上，将值设置如下：

*   将“名称”设置为一个有意义的名称。 例如，*powershell-client*
*   将“支持的帐户类型”设置为“仅限此组织目录中的帐户”。
*   选择“注册” 。

4) 注册应用程序之后，从“概述”页复制“应用程序(客户端) ID” 和 “ 目录(tenant) ID ”。

5) 在边侧菜单的“管理”部分下，选择“证书和机密” 。

6) 在“证书和机密”页中，选择“客户端机密”下的“新建客户端机密”按钮 。

*   输入“说明”。
*   为“过期”选择任一选项。
*   选择“添加” 。

7) 在离开页面之前复制客户端的“机密 ID”。 稍后脚本中需要用到此值。

**第二步：**在下面脚本中替换自己的 ***tenantId****， ****applicationId****，*和***secret***
 ``` 
#===============================================
# 2021-11-14 通过Azure AD中的注册应用获取Access Token
# 
# Azure AD App Registrations: https://portal.azure.cn/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps
# 【Azure Developer】使用Postman获取Azure AD中注册应用程序的授权Token，及为Azure REST API设置Authorization: https://www.cnblogs.com/lulight/p/14279338.html
#===============================================

$tenantId='xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
$applicationId='xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
$secret='-xxxx~xxxxxxxxxxxxxxxxxxxxxxxx'

$param = @{
    Uri ="https://login.chinacloudapi.cn/$tenantId/oauth2/token";
    Method = 'Post';
    Body = @{
        grant_type = 'client_credentials';
        resource = 'https://management.chinacloudapi.cn';
        client_id = $applicationId;
        client_secret = $secret
    }
}

Write-Host '调用Token接口 .. ' -ForegroundColor DarkYellow
$result = Invoke-RestMethod @param
$result

#===============================================
#
# 使用Token作为Authorization，调用Resource Groups - List: https://docs.microsoft.com/en-us/rest/api/resources/resource-groups/list
#
#===============================================

$subscriptionId = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
$token = $result.access_token

$param_rgList = @{
    Uri = "https://management.chinacloudapi.cn/subscriptions/$subscriptionId/resourcegroups?api-version=2020-06-01";
    ContentType = 'application/json';
    Method = 'GET'
    Headers = @{
        Authorization = "Bearer $token";
        host = "management.chinacloudapi.cn"
    }
}

Write-Host '调用 Resource Groups - List 接口 .. ' -ForegroundColor DarkYellow
$rgList =  Invoke-RestMethod @param_rgList
$rgList.value | Select-Object name, location, id
 ``` 

## 执行结果：
![powershell rest api.gif](https://upload-images.jianshu.io/upload_images/26015776-567fefd0fc738f24.gif?imageMogr2/auto-orient/strip)


### 附录一：权限问题

### 错误消息：
 ``` 
Invoke-RestMethod : {"error":{"code":"AuthorizationFailed","message":"The client '0b807bf1-40db-4e0c-888f-380b9b558cf1' with object id '0b807bf1-40db-4e0c-888f-380b9b558cf1' does not have authorization 
to perform action 'Microsoft.Resources/subscriptions/resourcegroups/read' over scope '/subscriptions/a9dc7515-7692-4316-9ad4-762f383eec10' or the scope is invalid. If access was recently granted, 
please refresh your credentials."}}
At line:49 char:12
+ $rgList =  Invoke-RestMethod @param_rgList
+            ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (System.Net.HttpWebRequest:HttpWebRequest) [Invoke-RestMethod], WebException
    + FullyQualifiedErrorId : WebCmdletWebResponseException,Microsoft.PowerShell.Commands.InvokeRestMethodCommand
 ``` 

### 错误截图：
![2021111402.png](https://upload-images.jianshu.io/upload_images/26015776-83c2d6f6f670ba8c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 解决办法：

在门户中进入Subscriptions页面，对注册应用赋予Reader权限即可。

1） 进入Azure Subscriptions页面：[https://portal.azure.cn/#blade/Microsoft_Azure_Billing/SubscriptionsBlade](https://portal.azure.cn/#blade/Microsoft_Azure_Billing/SubscriptionsBlade)

2） 选中订阅，在Access Control(iam)中对第一步中 AAD的注册应用赋予Reader权限。  

### 附录二：PowerShell中URL后携带参数的‘？’需要转义

因为PowerShell的变量名中后不能为符号，如 ? 等，需要添加 ` 作为转义字符(高亮部分)，改为 '?。

如：

*apiurl="https://management.chinacloudapi.cn/.../*

*apiurl="https://management.chinacloudapi.cn/.../CloudServiceName?api-version=2015-06-01"*

应修改为：

*apiurl="https://management.chinacloudapi.cn/.../*

*apiurl="https://management.chinacloudapi.cn/.../CloudServiceName`?api-version=2015-06-01"*

### 参考资料

**Resource Groups - List**：[https://docs.microsoft.com/en-us/rest/api/resources/resource-groups/list](https://docs.microsoft.com/en-us/rest/api/resources/resource-groups/list)

**Postman获取Azure AD中注册应用程序的授权Token，及为Azure REST API设置Authorization**：[https://www.cnblogs.com/lulight/p/14279338.html](https://www.cnblogs.com/lulight/p/14279338.html)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [Azure Developer](https://www.cnblogs.com/lulight/tag/Azure%20Developer/), [Azure 环境](https://www.cnblogs.com/lulight/tag/Azure%20%E7%8E%AF%E5%A2%83/), [PowerShell脚本调用获取到AAD Token](https://www.cnblogs.com/lulight/tag/PowerShell%E8%84%9A%E6%9C%AC%E8%B0%83%E7%94%A8%E8%8E%B7%E5%8F%96%E5%88%B0AAD%20Token/), [，然后Azure REST API如资源组列表](https://www.cnblogs.com/lulight/tag/%EF%BC%8C%E7%84%B6%E5%90%8EAzure%20REST%20API%E5%A6%82%E8%B5%84%E6%BA%90%E7%BB%84%E5%88%97%E8%A1%A8/)
