# 问题描述

Azure 流分析服务(Steam Analytics) 报出 OutputDataConversionError 错误引起延迟及超时。

**查看详细错误：**
![image.png](https://upload-images.jianshu.io/upload_images/26015776-93ab218697118f53.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

在错误消息中，有非常明确的提示：Cannot write event(s) to SQL Database due to issues in the data.

### **Detailed Error:**

1.  The given value of type SqlDecimal from the data source cannot be converted to type decimal of the specified target column. 数据源中 SqlDecimal 类型的给定值无法转换为指定目标列的十进制类型。
2.  By default, Azure Stream Analytics retries writing the event indefinitely until the write succeeds. 默认情况下，Azure 流分析会无限期地重试写入事件，直到写入成功。
3.  Consider choosing Drop Output Error Policy to skip such errors, so an error wouldn't block the job progress. 请考虑选择“**数据错误处理策略**”以跳过此类错误，使得错误不会阻止Azure流分析作业的进度。

**根据错误提示，在Azure Stream Analystic中选择“Drop”作为Error Policy的Action**。如下：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-3b3d2e48c10231a7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 参考资料

**Azure 流分析的输出错误策略** ： [https://docs.azure.cn/zh-cn/stream-analytics/stream-analytics-output-error-policy](https://docs.azure.cn/zh-cn/stream-analytics/stream-analytics-output-error-policy)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [Azure 环境](https://www.cnblogs.com/lulight/tag/Azure%20%E7%8E%AF%E5%A2%83/), [Azure流分析](https://www.cnblogs.com/lulight/tag/Azure%E6%B5%81%E5%88%86%E6%9E%90/), [Azure 流分析 错误处理策略](https://www.cnblogs.com/lulight/tag/Azure%20%E6%B5%81%E5%88%86%E6%9E%90%20%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86%E7%AD%96%E7%95%A5/), [OutputDataConversionError](https://www.cnblogs.com/lulight/tag/OutputDataConversionError/)
