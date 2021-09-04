## 问题描述

如何在Azure Media Service门户中使用HLS模式传输视频流，播放视频步骤

## 问题解决

### 第一步：在 Media Service 这边点击资产。上传本地视频资源作为Media Service的资产。上传视频文件存储在Azure Storage Account中(存储账号)。
![2021090201.png](https://upload-images.jianshu.io/upload_images/26015776-d584861740ff9e8e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 第二步：点击资产，选择“添加作业”，按照提示进行编码等设置。完成后可以在转换和作业页面查看Job的处理情况
![2021090202.png](https://upload-images.jianshu.io/upload_images/26015776-e9bf755dcb0d7858.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 第三步：Job 处理完之后。回到资产页面，选择添加“新流式处理定位符”。

按照提示进行添加，默认是3种流协议进行传输：**HLS**, **DASH**，**Smooth**
![2021090203.png](https://upload-images.jianshu.io/upload_images/26015776-2f67beac9812c8d1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


点击显示URL，可以看到3种协议的具体URL格式，复制后在播放器中即可用它进行播放视频。
![2021090204.png](https://upload-images.jianshu.io/upload_images/26015776-b909e73b27762ebf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


【完】

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 媒体服务】](https://www.cnblogs.com/lulight/category/1829117.html)

标签: [HLS协议播放视频流](https://www.cnblogs.com/lulight/tag/HLS%E5%8D%8F%E8%AE%AE%E6%92%AD%E6%94%BE%E8%A7%86%E9%A2%91%E6%B5%81/), [Azure媒体服务](https://www.cnblogs.com/lulight/tag/Azure%E5%AA%92%E4%BD%93%E6%9C%8D%E5%8A%A1/)
