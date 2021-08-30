## 问题描述

Azure Media Service Explorer 5.4.3.0 不能连接Media Service, 错误消息提示 BadRequest 和 Forbidden。

截图如下： **BadRequest**
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-c726c4148d394787?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**Forbidden**
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-44bea2c8206aef73?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 问题解决

BadRequest 和 Forbidden 是在操作中遇见的两个问题，所以需要分开单独分析：

1）分析BadRequest的问题，发现根源是Media Service Explorer 5.4.3.0的一个Bug，在连接的时候请求AAD认证时返回400 Bad Request错误。但是通过降低到5.4.2.1的版本时，能够正常连接到Azure媒体服务(Media Servcie).

2）分析Forbidden问题，这是因为在认证时候，401没有足够的权限而引起的。所以第一步就是检测当前使用的AAD 服务主体(Service Principal) 是否在Media Service的访问控制【Access Control(IAM)】 中被赋予了足够的权限。如：Media Services Account Administrator 
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-ee08569df794171f?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

注：使用Azure Media Service Explorer工具连接Media Service时候，需要注意时连接的V3, 或者是V2版本的媒体服务。因为它们的终结点是不一样的。如下的高亮部分：
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-73081175360e6926?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

关于如何从Azure Media Service中获取用于连接的JSON文件，完全不用担心，可以根据以下步骤获取：

**Azure Media Service 门户** --> **媒体服务 API访问权限** -->  **查看V3和V2的用于连接的JSON文件 **
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-91f32d947567e695?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考文档

**Azure 媒体服务浏览器**：https://docs.microsoft.com/zh-cn/azure/media-services/latest/media-services-apis-overview#azure-media-services-explorer

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 媒体服务】](https://www.cnblogs.com/lulight/category/1829117.html)

标签: [Azure Media Service Explorer 5.4.3.0 不能连接媒体服务](https://www.cnblogs.com/lulight/tag/Azure%20Media%20Service%20Explorer%205.4.3.0%20%E4%B8%8D%E8%83%BD%E8%BF%9E%E6%8E%A5%E5%AA%92%E4%BD%93%E6%9C%8D%E5%8A%A1/), [Azure 媒体服务](https://www.cnblogs.com/lulight/tag/Azure%20%E5%AA%92%E4%BD%93%E6%9C%8D%E5%8A%A1/)
