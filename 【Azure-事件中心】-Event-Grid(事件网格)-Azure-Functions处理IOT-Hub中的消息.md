## 问题描述

使用IOT Hub的Events功能，使用Event Grid(事件网格)订阅IOTHub状态消息，发送到Azure Functions。那如何来创建Event Grid触发的Function呢？

### 方案的理论依据

 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-f399e8959b9e88a9?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 方案的实现

Azure支持多种方式来创建Azure Function（Event Grid触发）。最常见的方式有两种，在Azure Function 门户创建和通过Visual Studio 2019创建。

### 方式一：使用门户创建Event Grid触发的Azure Function
![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-75877fa597eb6139?imageMogr2/auto-orient/strip)

 PS: Fucntion 创建完成后，点击 “Get Function URL”后，把此URL配置在Event Grid(事件网格)。

### 方式二：使用VS 2019创建Event Grid触发的Azure Function

1.  本地创建，测试，发布。
2.  在Azure Function 门户中获取Get Function URL后，把此URL配置在Event Grid(事件网格)。
![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-a61c1358633469a0?imageMogr2/auto-orient/strip)

*PS: 点击F5开启本地调试Azure Function*

### 参考资料

**Azure 事件网格（Event Grid）文档: **[https://docs.microsoft.com/zh-cn/azure/event-grid/](https://docs.microsoft.com/zh-cn/azure/event-grid/) 

**Azure Functions 的 Azure 事件网格触发器：**[https://docs.azure.cn/zh-cn/azure-functions/functions-bindings-event-grid-trigger?tabs=csharp%2Cbash](https://docs.azure.cn/zh-cn/azure-functions/functions-bindings-event-grid-trigger?tabs=csharp%2Cbash)

**通过使用事件网格触发操作来响应 IoT 中心事件：**[https://docs.microsoft.com/zh-cn/azure/iot-hub/iot-hub-event-grid#limitations-for-device-connected-and-device-disconnected-events](https://docs.microsoft.com/zh-cn/azure/iot-hub/iot-hub-event-grid#limitations-for-device-connected-and-device-disconnected-events)

**[完]**
