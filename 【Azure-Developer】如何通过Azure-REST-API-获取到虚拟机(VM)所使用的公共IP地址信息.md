## 问题描述

如何通过Azure REST API 获取到虚拟机(VM)所使用的公共IP地址信息
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-cb4ed0d3b2a6e0b8?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 问题解答

由于直接获取到的虚拟机信息([Virtual Machines - Get](https://docs.microsoft.com/en-us/rest/api/compute/virtual-machines/get))中，并不会包含虚拟机的公共IP信息，但是可以根据查询出的虚拟机网卡信息，来找到对应的关联的IP。

验证步骤：

1） 通过REST API获取虚拟机信息：
 ``` 
GET https://management.chinacloudapi.cn/{虚拟机Resource ID}?api-version=2021-03-01
 ``` 

*注：中国区 Azure REST API的终结点为：https://management.chinacloudapi.cn*

2） 从返回的消息体中，找到NetworkInterfaces中的ID信息
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-b029e8651ee08985?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

3） 根据第二步中的 NetworkInterfaces id，进行进一步查询Network Interfaces 信息:
 ``` 
GET https://management.chinacloudapi.cn/{networkInterfaces id}?api-version=2021-02-01&$expand=ipConfigurations/publicIPAddress,networkSecurityGroup
 ``` 

*注：中国区 Azure REST API的终结点为：https://management.chinacloudapi.cn*

4）从第三步的返回消息体中， *properties* 中的 *ipAddress* 就是需要的公共IP地址
![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-12a52211e9a9c1ad?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

参考资料

Virtual Machines - Get ：[https://docs.microsoft.com/en-us/rest/api/compute/virtual-machines/get](https://docs.microsoft.com/en-us/rest/api/compute/virtual-machines/get)

Network Interfaces - Get ：[https://docs.microsoft.com/en-us/rest/api/virtualnetwork/network-interfaces/get](https://docs.microsoft.com/en-us/rest/api/virtualnetwork/network-interfaces/get)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure Developer】](https://www.cnblogs.com/lulight/category/1869662.html)

标签: [Azure REST API](https://www.cnblogs.com/lulight/tag/Azure%20REST%20API/), [Network Interfaces - Get](https://www.cnblogs.com/lulight/tag/Network%20Interfaces%20-%20Get/), [Virtual Machines - Get](https://www.cnblogs.com/lulight/tag/Virtual%20Machines%20-%20Get/), [公共IP地址信息](https://www.cnblogs.com/lulight/tag/%E5%85%AC%E5%85%B1IP%E5%9C%B0%E5%9D%80%E4%BF%A1%E6%81%AF/), [Azure Developer](https://www.cnblogs.com/lulight/tag/Azure%20Developer/)
