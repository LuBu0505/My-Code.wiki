# 问题描述

在Azure Logic App中，使用Transform XML组件进行XML内容的转换，但是最近这个组件运行始终失败。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-0ed424ad8f38754c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

点击Transform XML组件上的错误案例，并不能查看到详细的错误消息。

最后在Azure Logic App的产品团队确认下，发现这是Logic App自身升级后，当前 Logic App 依旧是旧版所引起的。

可以设置以下两个参数来修复问题： 

1.  **FUNCTIONS_EXTENSION_VERSION **改为 ~4
2.  **AzureFunctionsJobHost_extensionBundle_version **改回默认的 [1.*, 2.0.0)
![image.png](https://upload-images.jianshu.io/upload_images/26015776-93878f826fe13236.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


修改参数后，问题即可解决。

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
