# 问题描述

使用Azure Service Bus SDK, 从生产端发送消息进入Service Bus中，频繁遇见如下错误，不知消息是否有成功发送到Service Bus中。

## 发送代码
```

public void sendMessage(String msg)
 { 
// create a Service Bus Sender client for the topic 
// send one message to the topic

        if(senderClient!=null)
        {
            senderClient.sendMessage(new ServiceBusMessage(msg));
        }
    }

```


## 错误消息
![image.png](https://upload-images.jianshu.io/upload_images/26015776-fa12f37a7b2258eb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

*   onTransportError hostname[xxx-xxx-xxx.servicebus.chinacloudapi.cn]...
*   Error is transient. Rescheduling authorization task at interval 1079000 ms. scopes[amqp://xxx-xxx-xxx.servicebus.chinacloudapi.cn] Connection reset by peer
*   Retry #1\. Transient error occurred.  Retrying after 4511 ms. 

# 问题解答

日志中记录的TransportError是SDK底层遇到数据传输错误时打出的日志。正常情况下SDK会自动恢复连接和链路，不会对应用或者业务层面造成影响。

 ... ... 

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
