## 问题描述

使用POST HTTP Request， 如何向Azure Storage Queue中写入Message呢？例如使用CURL发送POST指令是否可以呢？

*CURL -H "Content-Type: application/xml" -X POST -d "message body" "azure storage queue endpoint" *

## 问题解答

可以的，首先从Azure Storage Account中获取访问令牌，示例中使用的为SAS( Shared access signature : 共享访问签名）。然后直接发送POST请求。

### 第一步：获取SAS Token，进入Storage Account的 Shared access signature 页面，选择“Queue” ，Allow resource type全部选择，然后根据所需要的操作设置Allow Permissions。
![2021101501.png](https://upload-images.jianshu.io/upload_images/26015776-1dd03528fc5039e2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 第二步：拼接 Endpoint。把上一步的SAS Token复制出来，与Queue的地址进行拼接：
![2021101602.png](https://upload-images.jianshu.io/upload_images/26015776-344233201cb3d188.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**完整的Endpoint URL为：**https://xxxxxxxx.queue.core.chinacloudapi.cn/testpostmethod/messages?sv=2020-02-10&ss=bfqt&srt=sco&sp=rwdlacupx&se=2021-10-16T15:10:22Z&st=2021-10-16T07:10:22Z&spr=https&sig=f%2Fktxxxxxc8qNeeAM9izhpAZttlpGivTLc%3D

### 第三步：发送POST 请求，消息体为XML格式 <QueueMessage><MessageText>【message body】</MessageText></QueueMessage>
 ``` 
<QueueMessage>
<MessageText>Test the Azure Storage message 1016 -1</MessageText>
</QueueMessage>
 ``` 

*   **Postman VS CURL**
![2021101603.png](https://upload-images.jianshu.io/upload_images/26015776-fc5f0720d7d64e89.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


*   **CURL 示例：**
 ``` 
curl -H "Content-Type: application/xml" 
-X POST 
-d "<QueueMessage><MessageText>Test the Azure Storage message 1016 - 9</MessageText></QueueMessage>"
 "https://xxxxxxxx.queue.core.chinacloudapi.cn/testpostmethod/messages?sv=2020-02-10&ss=bfqt&srt=sco&sp=rwdlacupx&se=2021-10-16T15:10:22Z&st=2021-10-16T07:10:22Z&spr=https&sig=f%2FkttQxxxxxxxxAZttlpGivTLc%3D"
 -v
 ``` 

### 第四步：在Queue中查看数据
![2021101604.png](https://upload-images.jianshu.io/upload_images/26015776-cb4c8fff4f520b18.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 参考资料

 Azure Storage Account Queue - Put Message : [https://docs.microsoft.com/en-us/rest/api/storageservices/put-message](https://docs.microsoft.com/en-us/rest/api/storageservices/put-message)

*The Put Message operation adds a new message to the back of the message queue. A visibility timeout can also be specified to make the message invisible until the visibility timeout expires. A message must be in a format that can be included in an XML request with UTF-8 encoding. The encoded message can be up to 64 KiB in size for versions 2011-08-18 and newer, or 8 KiB in size for previous versions.*

*The Put Message request may be constructed as follows. HTTPS is recommended. Replace myaccount with the name of your storage account, and myqueue with the name of your queue:*

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 存储服务】](https://www.cnblogs.com/lulight/category/1906904.html)

标签: [CURL POST Example](https://www.cnblogs.com/lulight/tag/CURL%20POST%20Example/), [POST方式向Azure Storage Queue中插入Message](https://www.cnblogs.com/lulight/tag/POST%E6%96%B9%E5%BC%8F%E5%90%91Azure%20Storage%20Queue%E4%B8%AD%E6%8F%92%E5%85%A5Message/), [Azure Storage](https://www.cnblogs.com/lulight/tag/Azure%20Storage/), [Azure Developer](https://www.cnblogs.com/lulight/tag/Azure%20Developer/)
