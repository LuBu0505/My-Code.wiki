# 问题描述

在Hadoop集中中，使用ADLS 作为数据源，在执行PUT操作（上传文件到ADLS中），遇见 400错误【put: Operation failed: "An HTTP header that's mandatory for this request is not specified.", 400】

**启用Debug输出详细日志：**
![image.png](https://upload-images.jianshu.io/upload_images/26015776-e3b46da2aa946141.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

虽然在Hadoop 中执行的 PUT指令如下：
```
./hadoop fs -put a.txt abfs://yourcontainername@youradlsname.blob.core.chinacloudapi.cn/test.txt
```
但实质上，也时发送的REST API来操作ADLS资源。 所以参考PUT Blob的接口文档：[https://docs.microsoft.com/en-us/rest/api/storageservices/put-blob#request-headers-all-blob-types](https://docs.microsoft.com/en-us/rest/api/storageservices/put-blob#request-headers-all-blob-types)

它必须的Header参数有：x-ms-version，x-ms-blob-type，x-ms-lease-id，Authorization，x-ms-date,Content-Length等。但是在Hadoop的日志中，我们只发现了 x-ms-version为 2018-11-09，缺少了x-ms-blob-type。

基于这一发现，我们通过Postman复现了同样的错误：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-36c1d3798109c03b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**虽然找到了发生问题的根源，但是在Hadoop中，如何来解决呢？ 为什么使用 -put , -ls 等指令都会出现 HTTP Header miss 的问题呢？  按照Hadoop + ADLS 组合设计分析，不可能出现这样的严重错误而不进行修复。**

**回想 ADLS Gen 2专为大数据操作而设计。并且还特别启用了新的终结点(常规Blob操作终结点为：youradlsname.blob.core.chinacloudapi.cn ， ADLS操作的终结点为：youradlsname.dfs.core.chinacloudapi.cn)**

**是否时我们在指令中使用了错误的终结点呢？**

对比REST API 文档中，常规Blob的PUT操作和ADLS Create File的PUT操作，发现 ADLS PUT操作根本就不需要 x-ms-version，x-ms-blob-type 这两个Header 为必须。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-39bf06a74f44d518.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

根据以上发现，在Hadoop put指令中修改 ***blob ***为 ***dfs ***测试。 问题完美解决！
![image.png](https://upload-images.jianshu.io/upload_images/26015776-b16ff5f9f08810f2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

以此次的错误，得出一个深刻的教训：当使用ADLS进行大数据相关操作时（如hadoop，databricks）一定一定要使用ADLS专用终结点：

**xxxxxxx.dfs.core.chinacloudapi.cn**

### 参考资料

Filesystem - Create：[https://docs.microsoft.com/en-us/rest/api/storageservices/datalakestoragegen2/filesystem/create](https://docs.microsoft.com/en-us/rest/api/storageservices/datalakestoragegen2/filesystem/create)

Put Blob: [https://docs.microsoft.com/en-us/rest/api/storageservices/put-blob#request-headers-all-blob-types](https://docs.microsoft.com/en-us/rest/api/storageservices/put-blob#request-headers-all-blob-types)

[END]

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 存储服务】](https://www.cnblogs.com/lulight/category/1906904.html)

标签: [Azure Developer](https://www.cnblogs.com/lulight/tag/Azure%20Developer/), [Azure 环境](https://www.cnblogs.com/lulight/tag/Azure%20%E7%8E%AF%E5%A2%83/), [ADLS Gen 2 + Hadoop](https://www.cnblogs.com/lulight/tag/ADLS%20Gen%202%20%2B%20Hadoop/), [An HTTP header that's mandatory](https://www.cnblogs.com/lulight/tag/An%20HTTP%20header%20that%27s%20mandatory/), [for this request is not specified](https://www.cnblogs.com/lulight/tag/for%20this%20request%20is%20not%20specified/), [hadoop fs -put a.txt abfs://](https://www.cnblogs.com/lulight/tag/hadoop%20fs%20-put%20a.txt%20abfs%3A%2F%2F/), [dfs.core.chinacloudapi.cn](https://www.cnblogs.com/lulight/tag/dfs.core.chinacloudapi.cn/)
