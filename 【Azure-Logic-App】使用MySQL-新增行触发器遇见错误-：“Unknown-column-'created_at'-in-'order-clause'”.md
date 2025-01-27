# 问题描述

使用Azure Logic App服务，用于监控MySQL数据库的数据新增后，触发后续的逻辑处理操作。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-b5c8fe44a261436c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

但是，当Workflow被触发Failed，并且无法执行Workflow中的动作。查看错误信息为 ：** Unknown column 'created_at' in 'order clause'**
![image.png](https://upload-images.jianshu.io/upload_images/26015776-326b4c8c2bc65889.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

这是什么情况呢?  为何Logic App的MySQL 触发器需要依赖源头表中的字段呢？

# 问题解答

这是因为 Azure MySQL 触发器，Logic App在设计时候，需要通过目标表中的字段，来跟踪在特定时间戳之后创建或更新的行。

*   created_at ：当使用新增行触发器，需要添加非空列“created_at”，默认值为“CURRENT_TIMESTAMP”，额外属性为“DEFAULT_GENERATED”
*   updated_at ：当使用修改行触发器，需要添加非空列“updated_at”，默认值为“CURRENT_TIMESTAMP”，额外属性为“DEFAULT_GENERATED on update CURRENT_TIMESTAMP”

对MySQL中表的修改语法参考如下：

 ```
### MySQL Syntax:

CREATE TABLE `<table name>` ( 

...

 `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP, 

  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

...

);

 ```


根据以上语句在MySQL表中增加 **created_at **字段后，新增一行数据测试，成功！
![image.png](https://upload-images.jianshu.io/upload_images/26015776-1c7db2fe4873b1ba.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* PS: 图中的Skipped状态表示触发器定时每分钟从MySQL表中获取新增的数据。如果没有新增数据，则标记为Skipped。*

# 参考资料

MySQL Connector: [https://learn.microsoft.com/en-us/connectors/mysql/#insert-row](https://learn.microsoft.com/en-us/connectors/mysql/#insert-row)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
