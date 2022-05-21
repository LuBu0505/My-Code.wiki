# 问题描述

在使用App Service服务中，当多实例中，其中一个实例出现高CPU，高Memory的情况，为了尽可能少的影响正在运行的应用，需要单独重启某一个实例的情况下，如何手动操作呢？ 

# 问题解答
第一步：需要通过App Service Metrics找出是那些实例存在 High CPU 或 High Memory的情况。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-50c7d0293ee015eb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

第二步：进入高级工具(kudu)，通过切换实例，进入High CPU的实例中 （如第一步中选择的 dw1sdwk0000A4）
*   Kudu 入口，在Azure App Service的门户菜单中选择 高级工具( Advanced Tools)或通过URL: https://<your app Service Name>.scm.chinacloudsites.cn/
![image.png](https://upload-images.jianshu.io/upload_images/26015776-b78e5e4e58e621b8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


第三步：(Windows版本) 进入 Process Explorer 页面，找出应用的进程，右键点击选择Kill。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-9ba29cc29e2c26ab.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

PS: 如果需要调查为什么High CPU或High Memory的情况，可以使用Download Mmeory Dump文件，用于后续分析。

 （Linux版本）进入SSH中，ps查看进程，使用 kill +进程号。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-c315607701e2e274.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


 注意：这里以ASP.NET 和Java举例，如果使用不同的语言，则对于的进程名也会变动，如：dotnet， PHP, NodeJS等。

### 参考资料

Linux kill命令：[https://www.runoob.com/linux/linux-comm-kill.html](https://www.runoob.com/linux/linux-comm-kill.html)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [High CPU/High Memory](https://www.cnblogs.com/lulight/tag/High%20CPU%2FHigh%20Memory/), [重启实例](https://www.cnblogs.com/lulight/tag/%E9%87%8D%E5%90%AF%E5%AE%9E%E4%BE%8B/)
