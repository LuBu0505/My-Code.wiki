# 问题描述

在Azure的门户页面上，因为Service Bus Topic中有很多dead-lettered message，而这些消息占用了大量的存储空间，通过门户上的Service Bus Explorer每次只能消费一条消息。

虽然可以通过修改代码来指定消费私信队列中消息，但是需要修改代码，需要一些工作量。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-28cb9dc564449d0e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


 有没有现成的工具可以批量清理死信队列中的消息呢？

# 问题解答

当然是有的。就是Service Bus Explorer工具，下载ZIP包解压或者安装版均可！ 这个版本提供强大的 Service Bus 的管理功能。

**下载地址：****[https://github.com/paolosalvatori/ServiceBusExplorer](https://github.com/paolosalvatori/ServiceBusExplorer)**

1: ”Dead-Letter“  - 可以用来查看或者消费在死信队列中的消息

2: “Purge DLQ”- 删除死信队列中的消息 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-55d542cf32487ffb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

Service Bus Explorer:[https://github.com/paolosalvatori/ServiceBusExplorer](https://github.com/paolosalvatori/ServiceBusExplorer)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
