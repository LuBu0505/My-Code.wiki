# 问题描述

使用微软API管理服务(Azure API Management)，简称APIM。 因为公司策略要求只能内部网络访问，所以启用了VNET集成。集成方式见： (**在内部模式下使用 Azure API 管理连接到虚拟网络：**[https://docs.azure.cn/zh-cn/api-management/api-management-using-with-internal-vnet?tabs=stv1](https://docs.azure.cn/zh-cn/api-management/api-management-using-with-internal-vnet?tabs=stv1))

当APIM配置好后，直接通过CURL命令访问APIM的网关接口(如：curl [https://bei3apim.azure-api.cn/httpbin/get](https://bei3apim.azure-api.cn/httpbin/get) -v )，请求响应成功。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-62a0e72484506019.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

但是，直接在门户上访问时，为什么一直都报错 “Could not complete the request. Please try again later.”
![image.png](https://upload-images.jianshu.io/upload_images/26015776-b86be74cb4301f2b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题分析

**首先，**请求通过APIM 网关已经能成功转发请求到后端服务器，并且返回状态为200。获得正确的返回结果。 

**然后，**这个问题，只发生在APIM门户的 Test 页面，并且当点击“Test” 按钮后，马上就触发了API 管理提示的错误。

**所以，**判断这个问题，就发生在APIM门户页面端，是JS的一些执行报错。所以可以通过浏览器开发模式(F12)查看，Console中的输出，检测JS执行的错误消息。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-c3eb38d69b7c4690.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**谜底揭晓：**因为APIM的Test功能是把请求先发送到一个代理服务器( https://apimanagement-cors-proxy-mc.azure-api.cn/ )上执行，而在内网中，这个代理服务器URL无法被解析。

**解决方法：**在虚拟网络的DNS服务器中，加上对域名(apimanagement-cors-proxy-mc.azure-api.cn)的解析。或者直接在当前的VM中修改windows host文件(C:\Windows\System32\drivers\etc)

# 解题步骤

1) 在公网中，通过 nslookup apimanagement-cors-proxy-mc.azure-api.cn 解析出它的IP地址
![image.png](https://upload-images.jianshu.io/upload_images/26015776-45cff211c52772b7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2) 进入VM 的Host文件，添加 IP 域名记录
![image.png](https://upload-images.jianshu.io/upload_images/26015776-5821f5a0415e4a3f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

 3) 刷新APIM Test页面，再次点击Test Send 按钮，请求发送成功!
![image.png](https://upload-images.jianshu.io/upload_images/26015776-3d8a9382f1145e4a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


*[END]*

### 参考资料

在内部模式下使用 Azure API 管理连接到虚拟网络：[https://docs.azure.cn/zh-cn/api-management/api-management-using-with-internal-vnet?tabs=stv1](https://docs.azure.cn/zh-cn/api-management/api-management-using-with-internal-vnet?tabs=stv1)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure API 管理】](https://www.cnblogs.com/lulight/category/1829104.html)

标签: [APIM](https://www.cnblogs.com/lulight/tag/APIM/), [https://apimanagement-cors-proxy-mc.azure-api.cn](https://www.cnblogs.com/lulight/tag/https%3A%2F%2Fapimanagement-cors-proxy-mc.azure-api.cn/), [APIM内网](https://www.cnblogs.com/lulight/tag/APIM%E5%86%85%E7%BD%91/), [Test 功能失败](https://www.cnblogs.com/lulight/tag/Test%20%E5%8A%9F%E8%83%BD%E5%A4%B1%E8%B4%A5/), [Could not complete the request.](https://www.cnblogs.com/lulight/tag/Could%20not%20complete%20the%20request./)
