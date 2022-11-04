# 问题描述
打开云服务(Cloud Service)的Metrics页面，发现过去了指标不见了？ 以虚点构成无数据的图表。


# 问题解答

查看云服务的活动日志(Activity Logs)，发现最近执行的操作有：

1） 发布Staging 部署，把新版本应用先部署到预生产环境

2） 点击 Swap 按钮，切换 Production 和 Staging 环境

3） 先后停止应用


根据操作过程，推断出，旧的指标数据随着SWAP操作，由旧的Production环境转移到Staging环境，而因为原来的Staging环境是新部署的，没有历史指标数据。所以交换后，在新的Production环境看见的指标数据为空。这正是云服务By Design的行为。



> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 云服务】](https://www.cnblogs.com/lulight/category/1837077.html)

标签: [Cloud Service](https://www.cnblogs.com/lulight/tag/Cloud%20Service/), [Metrics数据去哪了?](https://www.cnblogs.com/lulight/tag/Metrics%E6%95%B0%E6%8D%AE%E5%8E%BB%E5%93%AA%E4%BA%86%3F/)
