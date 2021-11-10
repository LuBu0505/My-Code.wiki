## 问题描述

下图中，指标里的每项聚合指标具体代表什么呢？
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-d187c4b43bdfb7af?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 问题解答

Azure Metrics 指标中提供了五种基本的聚合类型。 

*   Sum - 在聚合间隔内捕获的所有值的总和。 有时称为总聚合。
*   Count - 在聚合间隔内捕获的度量的数目。 Count 不会查看度量值，而只会查看记录数。
*   Average - 在聚合间隔内捕获的指标值的平均值。 对于大多数指标，此值为 Sum/Count。
*   Min - 在聚合间隔内捕获的最小值。
*   Max - 在聚合间隔内捕获的最大值。

聚合间隔内：表示图表中每个点的间隔时间，可以由下图方式进行设置：
![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-05ae6a7e7b38f485?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料

**Azure Monitor 指标聚合和显示说明** ： [https://docs.azure.cn/zh-cn/azure-monitor/essentials/metrics-aggregation-explained#aggregation-types](https://docs.azure.cn/zh-cn/azure-monitor/essentials/metrics-aggregation-explained#aggregation-types)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [Metrics 聚合类型](https://www.cnblogs.com/lulight/tag/Metrics%20%E8%81%9A%E5%90%88%E7%B1%BB%E5%9E%8B/), [Azure环境](https://www.cnblogs.com/lulight/tag/Azure%E7%8E%AF%E5%A2%83/)
