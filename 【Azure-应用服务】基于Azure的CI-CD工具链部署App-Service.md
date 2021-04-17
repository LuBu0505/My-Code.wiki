# 问题描述
在中国区Azure中，App Service是否支持CI/CD工具部署呢？ Windows 和Linux两个系统都是同样的方法吗？

# 问题解答
目前中国区Azure支持Windows 和 Linux。但是Linux目前的支持是基于容器，所以在部署时候需要先把镜像push到镜像市场中（如：ACR， Docker Hub等），可以参考 “[在 Azure 应用服务中使用自定义容器进行持续部署](https://docs.microsoft.com/zh-cn/azure/app-service/deploy-ci-cd-custom-container?tabs=acr&pivots=container-linux)” 文档中关于 _3.配置注册表设置_ 和 _4.启用 CI/CD_ 部分内容。

![https://raw.githubusercontent.com/LuBu0505/My-Code/main/wiki_pic/2021041701.png](https://raw.githubusercontent.com/LuBu0505/My-Code/main/wiki_pic/2021041701.png)
![https://raw.githubusercontent.com/LuBu0505/My-Code/main/wiki_pic/2021041702.png](https://raw.githubusercontent.com/LuBu0505/My-Code/main/wiki_pic/2021041702.png)

而Windows系统的App Service，在部署中心一页中，可以查看到支持的CI/CD方式有：本地Git，Azure Repos和外部Git （GitHub）
![https://raw.githubusercontent.com/LuBu0505/My-Code/main/wiki_pic/2021041703.png](https://raw.githubusercontent.com/LuBu0505/My-Code/main/wiki_pic/2021041703.png)

* 本地Git: https://docs.microsoft.com/zh-cn/azure/app-service/deploy-local-git?tabs=cli
* Azure Repos：https://docs.microsoft.com/zh-cn/azure/app-service/deploy-continuous-deployment?tabs=repos
* 外部Git（GitHub）: https://docs.microsoft.com/zh-cn/azure/app-service/deploy-continuous-deployment?tabs=github


注：目前并没有单独的针对中国区用户的Azure DevOps。但是Global的DevOps也是可以直接部署到中国区的Azure App Service应用的。