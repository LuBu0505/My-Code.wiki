# 问题描述

Azure Logic App连接到SQL数据库后，执行存储过程并转换执行结果为JSON数据的步骤

# 问题解答

在Logic App Design页面中，添加 Execute stored procedure组件，然后转换结果为JSON。 设计图如下：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-29ec230daa4717ae.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


关键步骤：

1） 添加  Sql Server 连接器中的 Execute stored procedure（V2）
![image.png](https://upload-images.jianshu.io/upload_images/26015776-3f4c05610648570f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


2）配置服务器名称，数据库名称，以及存储过程
![image.png](https://upload-images.jianshu.io/upload_images/26015776-c294c504ba925f96.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


3）把上一步“Execute Stored Procedure”执行的结果表中的数据进行For each操作，然后把每一条记录放到一个JSON对象中
![image.png](https://upload-images.jianshu.io/upload_images/26015776-ba5f384d2e6a8077.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


执行Workflow后，可以通过历史记录中查看结果。

# 参考资料

从 Azure 逻辑应用中的工作流连接到 SQL 数据库 ： [https://docs.azure.cn/zh-cn/connectors/connectors-create-api-sqlazure?tabs=consumption](https://docs.azure.cn/zh-cn/connectors/connectors-create-api-sqlazure?tabs=consumption)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
