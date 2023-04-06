# 问题描述

使用Docker Compose方式合并多个镜像(Images)文件，然后部署到App Service中，结果失败。报错 Linux Version 太长，不能超过4000个字符。

**错误消息：**

{

"code":"DeploymentFailed",

"message":"At least one resource deployment operation failed. Please list deployment operations for details. Please see [https://aka.ms/arm-deployment-operations](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Faka.ms%2Farm-deployment-operations&data=05%7C01%7Cbulu%40microsoft.com%7C39b337e49ccc4266857b08db14255f43%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638125923025417065%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=hCaB5yTCYcapnxrJlTDQWCGJDNposwF3icB9eVCmo8k%3D&reserved=0) for usage details.",

"details":[

{"message":"Linux Version is too long. It cannot be more than 4000 characters."}

]

}

# 问题解答

这是因为App Service 会把 Docker compose.yml 文件中的内容以Base64格式编码后，赋值给Linux Version。而Linux Version的长度限制为4000个, 这是App Service For Linux平台限制，无法修改。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-e0201165ff707cbe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 代替方案

可以使用方案有：

1）精简 Docker Compose.yaml 文件，把其中App Service不支持的指令或无关紧要的内容移除。App Service不支持的选项有：[https://docs.azure.cn/zh-cn/app-service/configure-custom-container?pivots=container-linux&tabs=debian#docker-compose-options](https://docs.azure.cn/zh-cn/app-service/configure-custom-container?pivots=container-linux&tabs=debian#docker-compose-options)

2）使用 AKS(Azure Kubernetes Service) 服务 : [https://docs.azure.cn/zh-cn/aks/tutorial-kubernetes-prepare-app](https://docs.azure.cn/zh-cn/aks/tutorial-kubernetes-prepare-app)

3）使用 ACI (Azure Container Instance) 服务 ： [https://learn.microsoft.com/en-us/azure/container-instances/tutorial-docker-compose](https://learn.microsoft.com/en-us/azure/container-instances/tutorial-docker-compose)

# 参考资料

Create Docker Comose App: [https://learn.microsoft.com/en-us/azure/app-service/quickstart-multi-container#create-a-docker-compose-app](https://learn.microsoft.com/en-us/azure/app-service/quickstart-multi-container#create-a-docker-compose-app)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [Linux Version is too long.](https://www.cnblogs.com/lulight/tag/Linux%20Version%20is%20too%20long./), [It cannot be more than 4000 characters](https://www.cnblogs.com/lulight/tag/It%20cannot%20be%20more%20than%204000%20characters/), [App Service For Linux Docker Compose](https://www.cnblogs.com/lulight/tag/App%20Service%20For%20Linux%20Docker%20Compose/)
