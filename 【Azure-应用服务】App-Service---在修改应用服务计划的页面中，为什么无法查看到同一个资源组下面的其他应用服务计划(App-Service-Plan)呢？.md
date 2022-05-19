# 问题描述
在App Service的门户上，可以通过“Change App Service Plan”来改变当前App Service所属的应用服务计划(App Service Plan)，在页面中，它会自动列举出来当前订阅下，同一个Resource Group的App Service Plan。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-ba5a7d5f47d4ecd3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

但是，为什么它显示不出来同一个资源组，同一个订阅号下面的，需要的**appplantest001**这一个App Service Plan呢？
![image.png](https://upload-images.jianshu.io/upload_images/26015776-889f2193970ffc41.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题分析

因为Azure门户上的所有内容都是调用REST API来获取的，所以只需要通过浏览器F12(开发者模式)下，找到在页面Change App Service Plan中获取有效的App Service Plan的API就可以进行下一步分析，查看为什么资源组里面显示的App Service Plan无法在页面中列举出来。

第一步：进入App Service 页面，点击F12,选择 Network Tab页。
第二步：进入Change App Service Plan页面，点开App Serivce Plan的下拉列表。
第三步：筛查所有的返回结果，在其中通过页面中的关键字进行过滤。如本次实验中使用的“ASP-apprg-8ff0”
第四步：通过返回结果，反向查看请求所发送的Payload。找出其中主要的过滤条件。如本实验中找出的条件如下：
```
where type == 'microsoft.web/serverfarms'
        | extend webspace = extract('.*', 0, tostring(properties.webSpace)) 
        | where webspace == 'app-rg-ChinaNorth2webspace'
        | project id, name, type, kind, properties, webspace, sku
```

以上四步的操作动画如下：
![find api conditions.gif](https://upload-images.jianshu.io/upload_images/26015776-ad2375440d0e8c35.gif?imageMogr2/auto-orient/strip)

当拿到第四步的过滤条件后，这里非常明显是一个 Azure Resource Graph的查询语句，可以通过Azure Resource Graph Explorer页面来进行验证：[Azure Resource Graph Explorer - Microsoft Azure 由世纪互联运营](https://portal.azure.cn/#blade/HubsExtension/ArgQueryBlade)

把webspace 放入到显示窗口中，发现确实看不见 **appplantest001** 这个App Service Plan。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-6c2253bbcc775961.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


放宽以上语句的Where条件，指过滤当前订阅号下的App Service Plan，对比看一看webspace是否相同：
```
where type == 'microsoft.web/serverfarms'
        | extend webspace = extract('.*', 0, tostring(properties.webSpace)) 
        | where subscriptionId =='your subscription id'
        //| where webspace == 'app-rg-ChinaNorth2webspace'
        | project id, name, type, kind, webspace, sku
```
执行结果：发现Webspace值不同，所以它无法被Change App Service Plan页面显示出来。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-e5b9c6a8afbde18c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


为什么同一个资源组下面的 WebSpace 会不一样呢？ 这是因为App Service Plan是可以在资源组间相互移动的，但是webspace的值确不会跟随移动的操作而改变。它是在最开始创建的时候就已经确定，无法继续修改。 的确，应用服务计划（appplantest001）是创建的时候选择了错误的资源组，然后把移动到正确的资源组的。这的确就是真相。

在发现问题根源后，并且无法移动到不同的webspace下，最后删除错误的App Service Plan，重新创建新的App Service Plan(appplantest001), 修改应用服务计划成功。达成目标！

## 参考资料

Azure Resource Graph Explorer：[https://portal.azure.cn/#blade/HubsExtension/ArgQueryBlade](https://portal.azure.cn/#blade/HubsExtension/ArgQueryBlade)

将应用移到另一个应用服务计划：[https://docs.azure.cn/zh-cn/app-service/app-service-plan-manage#move-an-app-to-another-app-service-plan](https://docs.azure.cn/zh-cn/app-service/app-service-plan-manage#move-an-app-to-another-app-service-plan)

当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [修改应用服务计划](https://www.cnblogs.com/lulight/tag/%E4%BF%AE%E6%94%B9%E5%BA%94%E7%94%A8%E6%9C%8D%E5%8A%A1%E8%AE%A1%E5%88%92/), [Azure Resource Graph Explorer](https://www.cnblogs.com/lulight/tag/Azure%20Resource%20Graph%20Explorer/)
