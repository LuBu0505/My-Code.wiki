# 问题描述
需要 App Service 访问开启防火墙的存储账号。存储账号中设置为允许选中的VNET访问，同时允许了信任的Azure服务的访问，但是仍然报错 “403 (This request is not authorized to perform this operation.)”
![image](https://upload-images.jianshu.io/upload_images/26015776-8555bf2a965316a0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

因为App Service 并没有与Stroage Account允许访问所选的VNET进行集成，所以App Service是通过Outbound IP地址与Storage Account进行通信。当Storage Account与App Service处于同一数据中心时，把App Service所有的出口IP地址都添加到Storage Account的 Firewall中，依然出现403问题。这是什么原因呢？

# 问题分析
查看Storage Account的IP网络规则文档，发现其中有一点 “*限制对与存储帐户部署在同一区域中的 Azure 服务的访问 *” 这是因为与存储帐户部署在同一区域中的**Azure服务**使用**专用的 Azure IP 地址**进行通信。 因此，不能基于特定的** Azure 服务的公共出站 IP（App Service的出口IP）** 地址范围来限制对其的访问。 

如何来避免这个问题呢？
1）当App Service 与 Stroage Account 都处于同一区域时，可以把App Service集成在Storage Account所允许访问的VNET中，使得App Service与Storage Account通过VNET进行通信。

2）当App Service 与 Storage Account 不在同一个区域时，在Storage Account的Firewall中添加 所有App Service的出口IP地址为允许访问即可。

### 参考文档

配置 Azure 存储防火墙和虚拟网络： [https://docs.azure.cn/zh-cn/storage/common/storage-network-security?toc=%2Fstorage%2Fblobs%2Ftoc.json&tabs=azure-portal#grant-access-from-an-internet-ip-range](https://docs.azure.cn/zh-cn/storage/common/storage-network-security?toc=%2Fstorage%2Fblobs%2Ftoc.json&tabs=azure-portal#grant-access-from-an-internet-ip-range)

将应用与 Azure 虚拟网络集成： [https://docs.azure.cn/zh-cn/app-service/web-sites-integrate-with-vnet#regional-vnet-integration](https://docs.azure.cn/zh-cn/app-service/web-sites-integrate-with-vnet#regional-vnet-integration)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html), [【Azure 存储服务】](https://www.cnblogs.com/lulight/category/1906904.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [Azure Storage](https://www.cnblogs.com/lulight/tag/Azure%20Storage/), [开启防火墙的存储账号](https://www.cnblogs.com/lulight/tag/%E5%BC%80%E5%90%AF%E9%98%B2%E7%81%AB%E5%A2%99%E7%9A%84%E5%AD%98%E5%82%A8%E8%B4%A6%E5%8F%B7/)
