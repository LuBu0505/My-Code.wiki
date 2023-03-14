# 问题描述

当在Azure中成功创建一个Service Fabric Cluster 服务后，我们能够在它的Overview页面中发现 Service Fabric Explorer的终结点，但是打开后，因为不知道如何获取证书，所以直接报错403。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-49b272828c3a0d03.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


 那么，如何才能正确的访问 Service Fabric Explorer页面呢？

# 问题解答

因为Service Fabric集群都需要证书访问，可以在Service Fabric Security 页面中查看到 Cluster Certificates 的指纹信息。然后在对应的Key Vault服务中去下载PFX证书文件。最后安装在本地机器，通过浏览器打开Service Fabric Explorer 终结点时，选择安装的证书，即可成功打开SF Explorer了。

**详细的操作步骤如下：**

### 1） 查看Cluster Certificates证书指纹并导航到Key Vault中进行下载
![image.png](https://upload-images.jianshu.io/upload_images/26015776-4374a7520b09c5d9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
注意：如果不知道当前Service Fabric使用的是哪一个Key Vault服务，可以在资源组中查看创建Service Fabric的ARM模板，从模板文件中寻找Key Vault信息。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-3119035dde083f35.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 2）本地安装证书

双击第一步中下载的证书，然后在弹出框中一直下一步，中间数据密码部分为空(因为从Key Vault下载的证书都是无密码的），直到提示安装完成。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-b4f731b875f14310.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 3）浏览器中打开SF Explorer，在证书弹出框中选择第二步中安装的证书
![image.png](https://upload-images.jianshu.io/upload_images/26015776-610bba9097bcbf81.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 参考资料

使用 Service Fabric Explorer 可视化群集 ： [https://docs.azure.cn/zh-cn/service-fabric/service-fabric-visualizing-your-cluster](https://docs.azure.cn/zh-cn/service-fabric/service-fabric-visualizing-your-cluster)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure Fabric Service】](https://www.cnblogs.com/lulight/category/1829105.html)

标签: [Service Fabric](https://www.cnblogs.com/lulight/tag/Service%20Fabric/), [Service Fabric Explorer 如何打开](https://www.cnblogs.com/lulight/tag/Service%20Fabric%20Explorer%20%E5%A6%82%E4%BD%95%E6%89%93%E5%BC%80/)
