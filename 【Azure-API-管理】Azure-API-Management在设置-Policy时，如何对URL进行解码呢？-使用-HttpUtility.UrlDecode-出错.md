## 问题描述

Azure API Management在设置 Policy时，如何对URL进行解码呢？ 使用 HttpUtility.UrlDecode 出错，是否有其他可以对URL解码的方法呢？

## 使用HttpUtility.UrlDecode出错：The name 'HttpUtility' does not exist in the current context.
![image.png](https://upload-images.jianshu.io/upload_images/26015776-46d0b966d55326be.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 问题解决

因为APIM中的策略(Policy)定义可以自动允许使用.Net Framework中的类。而HttpUtility 的命名空间为 System.Web 不在此列表中。所以需要使用 **System.Net.WebUtility.UrlDecode ** 代替 ** HttpUtility.UrlDecode** 来解码 URL。 
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-48cdca55bbd7e1b9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

查看全部列表可参考：[https://docs.azure.cn/zh-cn/api-management/api-management-policy-expressions#net-framework-types-allowed-in-policy-expressions](https://docs.azure.cn/zh-cn/api-management/api-management-policy-expressions#net-framework-types-allowed-in-policy-expressions)

下表列出了策略表达式中允许的 .NET Framework 类型及其成员（*摘录部分与本文相关*）
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-22bb987a9a9fb06d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**修改后的结果为**：System.Net.WebUtility.UrlDecode 对于浏览器自动编码后的URL进行解码成功。

### 参考资料

策略表达式中允许的 .NET Framework 类型: [https://docs.azure.cn/zh-cn/api-management/api-management-policy-expressions#net-framework-types-allowed-in-policy-expressions](https://docs.azure.cn/zh-cn/api-management/api-management-policy-expressions#net-framework-types-allowed-in-policy-expressions)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure API 管理】](https://www.cnblogs.com/lulight/category/1829104.html)

标签: [HttpUtility.UrlDecode](https://www.cnblogs.com/lulight/tag/HttpUtility.UrlDecode/), [System.Net.WebUtility.UrlDecode](https://www.cnblogs.com/lulight/tag/System.Net.WebUtility.UrlDecode/), [URL解码](https://www.cnblogs.com/lulight/tag/URL%E8%A7%A3%E7%A0%81/), [APIM](https://www.cnblogs.com/lulight/tag/APIM/)
