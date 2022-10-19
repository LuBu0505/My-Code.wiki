# 问题描述

每一年到期更新域名证书，APIM会中断服务，请问如何不中断服务？

# 问题解答

Azure API 管理允许在受信任的根证书和中间证书存储中的计算机上安装 CA 证书，分配证书的过程可能需要 15 分钟或更久，这取决于部署规模。

*   开发人员 SKU 在此过程中有停机时间。
*   基本 SKU 和更高级别的 SKU 在此过程中没有停机时间。

## 参考资料

**如何在 Azure API 管理中添加自定义 CA 证书**：[https://docs.azure.cn/zh-cn/api-management/api-management-howto-ca-certificates#-upload-a-ca-certificate](https://docs.azure.cn/zh-cn/api-management/api-management-howto-ca-certificates#-upload-a-ca-certificate)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure API 管理】](https://www.cnblogs.com/lulight/category/1829104.html)

标签: [APIM](https://www.cnblogs.com/lulight/tag/APIM/), [APIM证书问题](https://www.cnblogs.com/lulight/tag/APIM%E8%AF%81%E4%B9%A6%E9%97%AE%E9%A2%98/)
