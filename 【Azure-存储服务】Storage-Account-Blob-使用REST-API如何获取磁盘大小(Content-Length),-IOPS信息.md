## 问题描述

1）关于使用Rest API获取非托管磁盘信息比如获取磁盘大小

2）关于使用Rest API获取非托管磁盘信息比如iops

## 问题答案

## #1:关于使用Rest API获取非托管磁盘信息比如获取磁盘大小

请求的URL为 ： blob URL + container name + “?restype=container&comp=list” (获取容器属性: [https://docs.microsoft.com/zh-cn/rest/api/storageservices/get-container-properties#request](https://docs.microsoft.com/zh-cn/rest/api/storageservices/get-container-properties#request))

请求的Header必须包含授权：Authorization 部分 (通过共享密钥进行授权: [https://docs.microsoft.com/zh-cn/rest/api/storageservices/authorize-with-shared-key](https://docs.microsoft.com/zh-cn/rest/api/storageservices/authorize-with-shared-key)）
![2021073110.png](https://upload-images.jianshu.io/upload_images/26015776-bdabcb28845a8022.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


如果使用C#, 可以参考博文：[https://www.cnblogs.com/threestone/p/4742214.html](https://www.cnblogs.com/threestone/p/4742214.html) ， 其中的Content-Length就是磁盘大小。 获取到的结果如下：
![2021073111.png](https://upload-images.jianshu.io/upload_images/26015776-f02b86f7bd5fb76c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## #2：关于使用Rest API获取非托管磁盘信息比如iops

这个IOPS值一个固定值，可以根据BlobType 和 Access Tier 在官网中查看到    
![2021073112.png](https://upload-images.jianshu.io/upload_images/26015776-227e95b6a289462d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


(Source : [https://www.azure.cn/pricing/details/storage/page-blobs/index.html](https://www.azure.cn/pricing/details/storage/page-blobs/index.html))

当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 存储服务】](https://www.cnblogs.com/lulight/category/1906904.html)

标签: [获取磁盘大小(Content-Length), IOPS信息](https://www.cnblogs.com/lulight/tag/%E8%8E%B7%E5%8F%96%E7%A3%81%E7%9B%98%E5%A4%A7%E5%B0%8F%28Content-Length%29%2C%20IOPS%E4%BF%A1%E6%81%AF/), [Azure Storage](https://www.cnblogs.com/lulight/tag/Azure%20Storage/), [Azure REST API:](https://www.cnblogs.com/lulight/tag/Azure%20REST%20API%3A/), [Azure Developer](https://www.cnblogs.com/lulight/tag/Azure%20Developer/)
