# 问题描述
因为中国区的App Service对外(公网访问)需要进行ICP备案，所以很多情况下，Web应用部署到App Service后，都是通过Application Gateway(应用程序网关)来对外网暴露，提供公网访问。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-780bba25f220af18.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

上图列出了使用Application Gateway后，外网访问App Service的示意图。 如果直接访问，则会出现403的错误页面。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-1a5b16ec14fde500.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

那么，在这样的情况下，我们如何来实现通过公网暴露Git的URI，实现外网成功部署App Service的代码呢？

# 问题解答

当然，可以通过Application Gateway 来暴露 App Service默认的GIT Repository 地址 ：https://<appservicename>.scm.chinacloudsites.cn:443/<appservicename>.git

如何配置Application Gateway 与App Service的服务，参考官方文档：[使用应用程序网关配置应用服务(https://docs.azure.cn/zh-cn/application-gateway/configure-web-app?tabs=customdomain%2Cazure-portal)](https://docs.azure.cn/zh-cn/application-gateway/configure-web-app?tabs=customdomain%2Cazure-portal)

### 在配置的过程中，必须注意以下三点：

第一点：为Application Gateway  配置自定义域名 *（本次实验中只是短暂使用，所以使用**公网IP**地址进行解析**）*
![image.png](https://upload-images.jianshu.io/upload_images/26015776-a10f2c9a9c24e8ee.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


第二点：App Gateway 的后端池(Backend Pool) 不能直接选择App Service，需要选择 IP Address or FQDN，并输入SCM的域名。 如： <appservicename>.scm.chinacloudsites.cn
![image.png](https://upload-images.jianshu.io/upload_images/26015776-fc579cc65f50485e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


第三点：为App Gateway配置自定义健康探测(Health Probes),  Host 为SCM域名(<appservicename>.scm.chinacloudsites.cn)， Path 可以指向 /<appservicename>.git  或者是SCM的跟目录 / 。

由于SCM站点的访问时需要认证的，App Gateway发出的探测结果都是401 - Unauthorized 。所以就必须接受401是一个正确的探测结果才行。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-4dce3152f9d94a62.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


以上三点配置完成后，可以回到Application Gateway的Backend Health页面，查看后端池的健康状态，只有当后端池状态为Health时，才能成功访问到后端，否则这会得到502页面。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-0e8f0fef50607119.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


如果第三步中没有配置 401为一个匹配的返回状态，则 Backend Health的结果显示为：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-672830d751efe7b2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


> Received invalid status code: 401 in the backend server’s HTTP response. As per the health probe configuration, 200-399 is the acceptable status code. Either modify probe configuration or resolve backend issues.

当Application Gateway设置完成后，开始Local Git的部署验证：

首先，复制出App Service Local Git Repository 的地址，把 HTTPS 改为 HTTP, 并用 Application Gateway的IP地址代替域名

然后，使用 git clone http://<ip address>/<appservicename>.git，获取原始库中代码

最后，使用 git commit / git push / git remote -v 

### Clone/Push截图：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-3f632bd8e7b701c2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 参考资料

**使用应用程序网关配置应用服务**：[https://docs.azure.cn/zh-cn/application-gateway/configure-web-app?tabs=customdomain%2Cazure-portal](https://docs.azure.cn/zh-cn/application-gateway/configure-web-app?tabs=customdomain%2Cazure-portal)

**从本地 Git 部署到 Azure 应用服务**：[https://docs.azure.cn/zh-cn/app-service/deploy-local-git?tabs=cli#prerequisites](https://docs.azure.cn/zh-cn/app-service/deploy-local-git?tabs=cli#prerequisites)

[END]

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html), [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html), [【Azure Developer】](https://www.cnblogs.com/lulight/category/1869662.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [Azure Developer](https://www.cnblogs.com/lulight/tag/Azure%20Developer/), [Azure 环境](https://www.cnblogs.com/lulight/tag/Azure%20%E7%8E%AF%E5%A2%83/), [Local Git 外网部署App Gateway保护的App Service源代码](https://www.cnblogs.com/lulight/tag/Local%20Git%20%E5%A4%96%E7%BD%91%E9%83%A8%E7%BD%B2App%20Gateway%E4%BF%9D%E6%8A%A4%E7%9A%84App%20Service%E6%BA%90%E4%BB%A3%E7%A0%81/)
 