# 问题描述

很早之前，介绍了在 App Service for Linux中挂载 Storage Account共享文件，当时Windows无法实现这个功能。而现在，App Service For Windows也可以挂载Storage Account File Share了。以下内容未演示操作。

*### 前文引导：*

![image.png](https://upload-images.jianshu.io/upload_images/26015776-179601221ba97174.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题解答

进入App Service门户，选择 [ **Configuration ---- Path Mapping ---- Mount Storage** ], 然后设置Storage Account即可。
(操作步骤，非常简单) 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-dc7a2c30ed518bbd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

创建成功!

## 动态演示挂载成功后文件夹操作的效果：
![https://img2023.cnblogs.com/blog/2127802/202303/2127802-20230329212552841-1190217504.gif](https://img2023.cnblogs.com/blog/2127802/202303/2127802-20230329212552841-1190217504.gif)


# 参考资料

**将 Azure 存储装载为应用服务中的本地共享 ：** [https://learn.microsoft.com/zh-cn/azure/app-service/configure-connect-to-azure-storage?tabs=portal&pivots=code-windows#mount-storage-to-linux-container](https://learn.microsoft.com/zh-cn/azure/app-service/configure-connect-to-azure-storage?tabs=portal&pivots=code-windows#mount-storage-to-linux-container)

**App Service For Linux 中如何挂载一个共享文件夹呢？**[https://www.cnblogs.com/lulight/p/15596085.html](https://www.cnblogs.com/lulight/p/15596085.html)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service Mount 示例](https://www.cnblogs.com/lulight/tag/App%20Service%20Mount%20%E7%A4%BA%E4%BE%8B/)
