# 问题描述

通过Microsoft Graph的API如何来查看用户信息和登录记录呢？

# 问题解答

## 第一步：需要一个授权Token

比如一个拥有查看用户权限的Azure账号，通过Azure CLI 命令获取到一个Access Token
```
az cloud set --name AzureChinaCloud
az login
az account get-access-token --resource 'https://microsoftgraph.chinacloudapi.cn/'   
```

## 第二步：调用 Microsoft Graph Users接口查看用户信息

GET： https://microsoftgraph.chinacloudapi.cn/v1.0/users?$filter=userPrincipalName eq '<user name>' 

Authentication ：<第一步中获取的Access Token>
![image.png](https://upload-images.jianshu.io/upload_images/26015776-20303e1e4018e4cf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 第三步：调用Microsoft Graph signIns 接口查看登录信息

GET : https://microsoftgraph.chinacloudapi.cn/beta/auditlogs/signIns?$filter=userPrincipalName eq '<user name>' 

Authentication ：<第一步中获取的Access Token>
![image.png](https://upload-images.jianshu.io/upload_images/26015776-804824111ef69693.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


 PS: 返回值“createdDateTime”就是最后一次登录的时间

# 参考资料

Microsoft Graph REST API beta endpoint reference : [https://learn.microsoft.com/en-us/graph/api/overview?view=graph-rest-beta](https://learn.microsoft.com/en-us/graph/api/overview?view=graph-rest-beta)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
