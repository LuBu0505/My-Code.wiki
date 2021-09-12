## 问题描述

当创建了一个App Service服务后，如何能判断服务自身网络链路路没有问题？

如果是用VM，通常用Ping可以判断。但是“网站应用App Service” 的Kudu高级管理工具以及开发工具中的Console都不能使用ping。(Unable to contact IP driver. General failure.)

### 1） Kudu Console：*https://<your app service name>.scm.chinacloudsites.cn/DebugConsole*
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-f9877d646c205289?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 2） App Servcie 门户页面中的Console
![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-349d2285b8dee736?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 问题答案

如创建App Service时，使用的是Windows系统，可以通过tcpping来进行网络连通性判断。如果是Linux系统，可以使用paping，当然，同样也可以使用tcpping。

### Windwos系统
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-202b3e10fbb0ad6a?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### Linux系统
![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-4fbfbb7842243a99?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**注意：**由于Azure Web 应用服务实例阻止 ICMP。所以不能使用 Ping 和 Tracert。

### 参考资料

App Service For Linux 中安装paping的操作步骤：[https://www.cnblogs.com/lulight/p/15067687.html](https://www.cnblogs.com/lulight/p/15067687.html)

Run tracert from an azure app service? https://stackoverflow.com/questions/38523640/run-tracert-from-an-azure-app-service

 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [tcping](https://www.cnblogs.com/lulight/tag/tcping/), [tcpping](https://www.cnblogs.com/lulight/tag/tcpping/), [判断自身网路没有问题？](https://www.cnblogs.com/lulight/tag/%E5%88%A4%E6%96%AD%E8%87%AA%E8%BA%AB%E7%BD%91%E8%B7%AF%E6%B2%A1%E6%9C%89%E9%97%AE%E9%A2%98%EF%BC%9F/)
