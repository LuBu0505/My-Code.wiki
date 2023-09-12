# 问题描述

Azure Function默认的Timeout时间是否可以调整呢？

# 问题解答

可以的，根据创建Function的时候选择的定价层不同，Function 默认的Timeout时间也不同。

*   消耗层的 functionTineout默认是5分钟，最大可修改为10分钟
*   高级和专用计划的默认值为30分钟，可以设置为-1表示无限制

所以如需要修改，就在Function的 host.json 文件中改动 functionTimeout的值。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-d0e4d84a4de7e021.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

Azure Functions 2.x 及更高版本的 host.json 参考 ： [https://learn.microsoft.com/zh-cn/azure/azure-functions/functions-host-json#functiontimeout](https://learn.microsoft.com/zh-cn/azure/azure-functions/functions-host-json#functiontimeout)



> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
