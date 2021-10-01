**Azure Automation** ：The Azure Automation service provides a highly reliable and scalable workflow execution engine to automate frequently repeated management tasks. The processes are automated through runbooks, which are Windows PowerShell Workflows run in the Azure Automation execution engine. You can use this API to create, update, read, and delete automation resources, including runbooks and runbook jobs. In addition you can manage assets such as variables, schedules, Windows PowerShell modules, credentials, and certificates.

Azure 自动化服务提供了一个高度可靠和可扩展的工作流执行引擎，可以自动执行频繁重复的管理任务。 这些流程通过 runbook 自动完成，这些 runbook 是在 Azure 自动化执行引擎中运行的 Windows PowerShell 工作流。 可以使用此 API 来创建、更新、读取和删除自动化资源，包括 runbook 和 runbook 作业。 此外，还可以管理诸如变量、时间表、Windows PowerShell 模块、凭据和证书等资产。

**Source** ： [https://docs.microsoft.com/en-us/rest/api/automation/](https://docs.microsoft.com/en-us/rest/api/automation/)

## 问题描述

自动化账号( [*Automation Account*](https://docs.microsoft.com/en-us/rest/api/automation/automation-account))生成的时候怎么生成连接( [*Connection *](https://docs.microsoft.com/en-us/rest/api/automation/connection))与证书( [*Certificate *](https://docs.microsoft.com/en-us/rest/api/automation/certificate))?

## 问题回答

在中国区Azure中创建Connection时，需要修改为中国区的ARM Endpoint。比如Connection的Endpoint (终结点)应为：
 ``` 
https://management.chinacloudapi.cn
/subscriptions/<subscriptionid>
/resourceGroups/< resourceGroups >/providers/Microsoft.Automation
/automationAccounts/< automationAccounts name>
/connections/<connectionname>?api-version=2015-10-31
 ``` 

请求示例可参考：[https://docs.microsoft.com/en-us/rest/api/automation/connection/create-or-update#create-or-update-connection](https://docs.microsoft.com/en-us/rest/api/automation/connection/create-or-update#create-or-update-connection)

### Sample Request
 ``` 
PUT https://management.chinacloudapi.cn/subscriptions/subid/resourceGroups/rg/providers/Microsoft.Automation/automationAccounts
/myAutomationAccount28/connections/mysConnection?api-version=2015-10-31
 ``` 

### Request Body
 ``` 
{
  "name": "mysConnection",
  "properties": {
    "description": "my description goes here",
    "connectionType": {
      "name": "Azure"
    },
    "fieldDefinitionValues": {
      "AutomationCertificateName": "mysCertificateName",
      "SubscriptionID": "subid"
    }
  }
}
 ``` 

### Sample Response

*   Status code:201
 ``` 
{
  "id": "/subscriptions/subid/resourceGroups/rg/providers/Microsoft.Automation/automationAccounts/myAutomationAccount28/connections/mysConnection",
  "name": "mysConnection",
  "properties": {
    "creationTime": "2017-03-27T07:52:29.29+00:00",
    "lastModifiedTime": "2017-03-27T07:52:29.29+00:00",
    "description": "my description goes here",
    "fieldDefinitionValues": {
      "AutomationCertificateName": "mysCertificateName",
      "SubscriptionID": "subid"
    },
    "connectionType": {
      "name": "Azure"
    }
  }
}
 ``` 

*   Status code:200
 ``` 
{
  "id": null,
  "name": "mysConnection",
  "properties": {
    "creationTime": "2017-03-27T07:52:29.29+00:00",
    "lastModifiedTime": "2017-03-27T07:52:29.29+00:00",
    "description": "my description goes here",
    "fieldDefinitionValues": {
      "AutomationCertificateName": "mysCertificateName",
      "SubscriptionID": "subid"
    },
    "connectionType": {
      "name": "Azure"
    }
  }
}
 ``` 

对Automation Account创建证书，则和Connection接口相似。详情可见：[https://docs.microsoft.com/en-us/rest/api/automation/certificate](https://docs.microsoft.com/en-us/rest/api/automation/certificate)。

而如果是指在调用REST API时，需要在Header中携带 Authorization 值。基于Azure对授权的统一管理，需要在Azure AD中对客户端（REST API调用端）进行一个身份注册，然后可以在AAD中上传证书或者是通过密钥登录。

设置密钥(Secret)非常简单：打开Azure AD页面 --> 选择所注册的Applicaiton --> 选择“Certificates & secrets” --> "New client secret"
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-95693bad20de9b44?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

而设置证书方式，与密钥在同一个页面，只是上传证书需注意：要上传带有私钥的证书，不能为公钥证书。否则，会遇见“ The private key is not present in the X.509 certificate ”错误。

### 参考资料

**Automation REST API Reference**: [https://docs.microsoft.com/en-us/rest/api/automation/](https://docs.microsoft.com/en-us/rest/api/automation/)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure Developer】](https://www.cnblogs.com/lulight/category/1869662.html)

标签: [自动化账号生成的时候怎么生成连接 与证书 (Connection & Certificate)](https://www.cnblogs.com/lulight/tag/%E8%87%AA%E5%8A%A8%E5%8C%96%E8%B4%A6%E5%8F%B7%E7%94%9F%E6%88%90%E7%9A%84%E6%97%B6%E5%80%99%E6%80%8E%E4%B9%88%E7%94%9F%E6%88%90%E8%BF%9E%E6%8E%A5%20%E4%B8%8E%E8%AF%81%E4%B9%A6%20%28Connection%20%26%20Certificate%29/), [Azure Automation](https://www.cnblogs.com/lulight/tag/Azure%20Automation/)
