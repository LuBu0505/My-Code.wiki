## 问题描述
使用Azure CLI指令部署Azure Spring Cloud项目失败，错误消息提示没有安装“azure.storage.blob”模块
![https://raw.githubusercontent.com/LuBu0505/My-Code/main/wiki_pic/2021051006.png](https://raw.githubusercontent.com/LuBu0505/My-Code/main/wiki_pic/2021051006.png)


 

## 问题分析
根据错误提示，是python的模块中没有安装“azure.storage.blob”模块。所以需要先通过python安装此模块后，即可成功部署。

可以通过 pip list 指令来查看已经安装的模块
![https://raw.githubusercontent.com/LuBu0505/My-Code/main/wiki_pic/2021051007.png](https://raw.githubusercontent.com/LuBu0505/My-Code/main/wiki_pic/2021051007.png)

 

 

## 其他解决方法
使用 Maven : https://docs.azure.cn/zh-cn/spring-cloud/spring-cloud-quickstart-deploy-apps?tabs=Maven#generate-configurations-and-deploy-to-the-azure-spring-cloud 

使用 Powershell : https://docs.azure.cn/zh-cn/spring-cloud/spring-cloud-howto-deploy-powershell

使用 Azure Toolkit for IntelliJ : https://docs.azure.cn/zh-cn/spring-cloud/quickstart-deploy-apps?tabs=IntelliJ#generate-configurations-and-deploy-to-the-azure-spring-cloud

 