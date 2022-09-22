# 问题描述

在创建App Service服务时，突然发现无法选择China North 3区域，如何来解决这个问题呢？
![image.png](https://upload-images.jianshu.io/upload_images/26015776-2cbce397a3933203.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题解答

根据Azure中服务都需要在订阅中注册的原理，因为China North 3区域是新区域，在最开始为订阅号下注册资源的时候，没有包含 China North 3 这个区域。 所以需要在这个订阅下，重新注册 “Microsoft.Web”后，就能够在App Service的创建页面中选择China North 3了。

### 解决问题步骤为：

**第一步**：从Azure门户中进入 Subscription 页面。然后选择 Resource Provide，搜索 **web**
![image.png](https://upload-images.jianshu.io/upload_images/26015776-31b55c61a83bad39.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**第二步**：选中 “Microsoft.Web”，然后点击 “re-register”按钮。虽然页面上没有任何反应，但可以通过F12（开发者工具）查看到发送了一个 POST请求，在请求的Response Body中，就可以看见China North 3了
![image.png](https://upload-images.jianshu.io/upload_images/26015776-0edc00df70adaf21.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**第三步**：在这个订阅下, 回到创建App Service资源的页面，在下拉列表中，就可以选择China North 3 （北三区）了

*【END】*

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [Re-Register Microsoft.Web](https://www.cnblogs.com/lulight/tag/Re-Register%20Microsoft.Web/), [China North 3 不能创建App Service](https://www.cnblogs.com/lulight/tag/China%20North%203%20%E4%B8%8D%E8%83%BD%E5%88%9B%E5%BB%BAApp%20Service/)
