## 问题描述

Azure API Management 是否可以通过请求中的Path来限定其被访问的频率? 在系统Request中发现某个Path 在短时间内被频繁的调用，影响了后台服务的性能及安全，所以想限制在一定时间内允许被调用（Call）的次数，如1秒钟一次。如被限制的URL Path的格式为：/api/prodregist/00001。

而在Azure APIM的Policy设定文档中，可以通过设定” 按密钥限制调用速率 “ 来限制客户端的访问。**同理，可以根据该文档示例写出能限制URL Path的表达式。**

## 解决办法

在APIM中设定访问限制API 入站策略(**Inbound Policy**)。 如下的内容就是对URL = ”https://testapi.azure-api.cn/prodregist/sessions“ 进行了每一秒钟call一次的限制。renewal-period = “1” 表示一秒钟。

```
<rate-limit-by-key 
calls="1" 
renewal-period="1" 
counter-key="@(context.Request.OriginalUrl.ToString())" 
increment-condition="@(context.Request.OriginalUrl.ToString()=="https://testapi.azure-api.cn/prodregist/sessions")" 
/>
```

在API的策略设置页面添加的位置如下图所示：

 ![2021053001.png](https://upload-images.jianshu.io/upload_images/26015776-31e546d3c40384c0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


同理，如果需要对客户端的IP地址进行限制，可以使用如下表达式：
![2021053002.png](https://upload-images.jianshu.io/upload_images/26015776-058e1da9e616560c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

 

### 参考资料

**APIM管理访问限制策略(按密钥限制调用速率)** ：[https://docs.microsoft.com/zh-cn/azure/api-management/api-management-access-restriction-policies#limit-call-rate-by-key](https://docs.microsoft.com/zh-cn/azure/api-management/api-management-access-restriction-policies#limit-call-rate-by-key) 

**当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!**

分类: [【Azure API 管理】](https://www.cnblogs.com/lulight/category/1829104.html)

标签: [限制请求URL](https://www.cnblogs.com/lulight/tag/%E9%99%90%E5%88%B6%E8%AF%B7%E6%B1%82URL/), [限制IP地址策略](https://www.cnblogs.com/lulight/tag/%E9%99%90%E5%88%B6IP%E5%9C%B0%E5%9D%80%E7%AD%96%E7%95%A5/), [Azure API Management通过请求中的Path来限定其被访问的频率(如1秒一次)](https://www.cnblogs.com/lulight/tag/Azure%20API%20Management%E9%80%9A%E8%BF%87%E8%AF%B7%E6%B1%82%E4%B8%AD%E7%9A%84Path%E6%9D%A5%E9%99%90%E5%AE%9A%E5%85%B6%E8%A2%AB%E8%AE%BF%E9%97%AE%E7%9A%84%E9%A2%91%E7%8E%87%28%E5%A6%821%E7%A7%92%E4%B8%80%E6%AC%A1%29/), [APIM](https://www.cnblogs.com/lulight/tag/APIM/)
