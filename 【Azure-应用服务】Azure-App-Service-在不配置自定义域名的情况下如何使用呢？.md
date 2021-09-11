## 问题描述

根据中国法律法规的规定及相关监管机构的要求，当使用**应用服务**创建应用时，须立即绑定一个已经完成**ICP备案的自定义域名**并通过该自定义域名访问该应用服务。任何通过Internet对应用服务默认域名的访问将被封堵。完成自定义域名绑定后，即可通过Internet对应用服务进行访问。 通告如下：
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-d1a841b127bd8ff8?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

那么， App Service在不配置自定义域名的情况下如何使用呢？

## 问题回答

根据 “任何通过Internet对应用服务默认域名的访问将被封堵” 所以，需要把App Service放置在内部虚拟网络中(VNET)就可以避免ICP的问题。如在外层使用 “应用程序网关（Application Gateway）”. 架构图如下：
![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-3c97221423ba8220?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**注： **

*   Application Gateway 对互联网暴露，需要绑定域名且ICP备案
*   App Service 只供 Application Gateway调用，所以不需要绑定自定义域名

### 参考资料

**教程：创建可改进 Web 应用程序访问的应用程序网关：**[https://docs.azure.cn/zh-cn/application-gateway/tutorial-autoscale-ps](https://docs.azure.cn/zh-cn/application-gateway/tutorial-autoscale-ps)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [自定义域名](https://www.cnblogs.com/lulight/tag/%E8%87%AA%E5%AE%9A%E4%B9%89%E5%9F%9F%E5%90%8D/), [Azure App Service 在不配置自定义域名的情况下如何使用呢？](https://www.cnblogs.com/lulight/tag/Azure%20App%20Service%20%E5%9C%A8%E4%B8%8D%E9%85%8D%E7%BD%AE%E8%87%AA%E5%AE%9A%E4%B9%89%E5%9F%9F%E5%90%8D%E7%9A%84%E6%83%85%E5%86%B5%E4%B8%8B%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E5%91%A2%EF%BC%9F/), [创建应用程序网关](https://www.cnblogs.com/lulight/tag/%E5%88%9B%E5%BB%BA%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F%E7%BD%91%E5%85%B3/), [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/)
