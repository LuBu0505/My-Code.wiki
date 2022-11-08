# 问题描述

为App Service配置了健康检查，单独访问Health Check Path的路径，返回代码为200。但为什么在App Service的页面上，一直提示“实例运行不正常”呢？
![image.png](https://upload-images.jianshu.io/upload_images/26015776-b07a690beded3afc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

通过查看**Health Check Path**发送的请求，当使用**HTTPS**的时候，直接返回200，而当使用**HTTP**访问时，会先进行307跳转为HTTPS，然后返回200。 而运行状态检测为正常的返回范围为 200 ~ 299。所以，如果返回302就会导致实例状态被判断为不正常。

## 那为什么Health Check会通过HTTP方式访问而且会发生HTTPS的转换呢？ 

第一点：这是因为在App Service的配置页面中，设置了HTTPS Only 为Off，也就是说：当前App Service可以通过HTTP的方式访问。

第二点：在应用代码 **startup.cs** 中启用了中的 **app.UseHttpsRedirection()**; 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-2738d2dd61d8f778.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

因为第二点的存在，所以导致了HTTP 向 HTTPS的跳转。 如果能够注释掉 app.UseHttpsRedirection()，第一点就不需要修改。 那如果第二点修改代码不容易，就需要修改第一点【 **HTTPS Only设置为On】**。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-e1d092a37a03908f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


当修改HTTPS Only为On，只允许Health Check发送的请求为HTTPS后，问题解决。运行状态检测结果为正常！

## 参考资料

**使用运行状况检查监视应用服务实例 ： **[https://docs.azure.cn/zh-cn/app-service/monitor-instances-health-check?tabs=python](https://docs.azure.cn/zh-cn/app-service/monitor-instances-health-check?tabs=python)

> *   运行状况检查不遵循 302 重定向。
> *   每小时最多更换一个实例，每个应用服务计划每天最多更换三个实例。
> *   如果运行状况检查的状态为 `Waiting for health check response`，则检查可能会由于 HTTP 状态代码 307 而失败，如果已启用 HTTPS 重定向但禁用 `HTTPS Only`，就可能发生这种情况。

*[END]*

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [Azure 环境](https://www.cnblogs.com/lulight/tag/Azure%20%E7%8E%AF%E5%A2%83/), [Health Check](https://www.cnblogs.com/lulight/tag/Health%20Check/), [307引起 Instance unhealthy](https://www.cnblogs.com/lulight/tag/307%E5%BC%95%E8%B5%B7%20Instance%20unhealthy/)
