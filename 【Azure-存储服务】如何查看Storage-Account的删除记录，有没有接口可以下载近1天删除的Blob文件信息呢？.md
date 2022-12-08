# 问题描述

如何查看Storage Account的删除记录，有没有接口可以下载近1天删除的Blob文件信息呢？因为有时候出现误操作删除了某些Blob文件，想通过查看删除日志来定位被删除的文件信息。

# 问题解答

如果没有启用Storage Account的软删除功能，则没有办法直接查看近期有删除的Blob文件。如果在Storage Account中开启了“诊断日志”，在记录了对Blob的删除操作日志后。则可以通过$logs 容器查看到相应的删除日志：
![image](https://upload-images.jianshu.io/upload_images/26015776-e6e000941d60515d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如开启了 Storage Account软删除功能后(默认已启用)，则可以在Stroage Account的Container Overview页面查看。如下图（通过点击“Show deleted objects”就可以查看到状态为Deleted的Blob）
![image](https://upload-images.jianshu.io/upload_images/26015776-17856bfdcbf6c350.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料

**查看已删除的 Blob**：[https://docs.azure.cn/zh-cn/storage/blobs/soft-delete-blob-manage?tabs=dotnet#view-deleted-blobs](https://docs.azure.cn/zh-cn/storage/blobs/soft-delete-blob-manage?tabs=dotnet#view-deleted-blobs)

**启用和管理 Azure 存储分析日志 :** [https://docs.azure.cn/zh-cn/storage/common/manage-storage-analytics-logs?toc=%2Fstorage%2Fblobs%2Ftoc.json&tabs=azure-portal](https://docs.azure.cn/zh-cn/storage/common/manage-storage-analytics-logs?toc=%2Fstorage%2Fblobs%2Ftoc.json&tabs=azure-portal)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 存储服务】](https://www.cnblogs.com/lulight/category/1906904.html)

标签: [Azure Storage Account](https://www.cnblogs.com/lulight/tag/Azure%20Storage%20Account/), [软删除](https://www.cnblogs.com/lulight/tag/%E8%BD%AF%E5%88%A0%E9%99%A4/), [诊断日志](https://www.cnblogs.com/lulight/tag/%E8%AF%8A%E6%96%AD%E6%97%A5%E5%BF%97/), [如何查看删除记录](https://www.cnblogs.com/lulight/tag/%E5%A6%82%E4%BD%95%E6%9F%A5%E7%9C%8B%E5%88%A0%E9%99%A4%E8%AE%B0%E5%BD%95/)
