# 问题描述

在使用App Service服务时，可以通过Azure 门户中的属性功能查看出站IP列表。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-28800e2e1db836ee.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
如果把App Service与虚拟网络(VNET)集成后，它就可以直接访问虚拟网络内部资源，那么如何来查看App Service实例访问VNET资源时，所使用的私网IP呢？ 

# 问题解答

当App Service集成VNET后，可以在Network页面查看到所加入子网IP地址范围。而App Service的实例所使用的私网IP地址必然是此范围中的某一个IP。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-765bd0083ab6f582.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

当需要查看当前实例使用的具体私网IP地址，可以通过 kudu 站点查看 环境变量 **WEBSITE_PRIVATE_IP** 的值。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-326dd3ce5a9cc48a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如上图中， WEBSITE_PRIVATE_IP 的值为 10.8.2.253\. 注意，这个值是必然会发生变化，如：实例数变动时。 会从VNET的子网中选择一个适合的Private IP地址
![image.png](https://upload-images.jianshu.io/upload_images/26015776-39aeb986b9f5b5c8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

App Service 管理虚拟网络集成 ： [https://docs.azure.cn/zh-cn/app-service/overview-vnet-integration#manage-virtual-network-integration](https://docs.azure.cn/zh-cn/app-service/overview-vnet-integration#manage-virtual-network-integration)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html), [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [VNET](https://www.cnblogs.com/lulight/tag/VNET/), [WEBSITE_PRIVATE_IP](https://www.cnblogs.com/lulight/tag/WEBSITE_PRIVATE_IP/)
