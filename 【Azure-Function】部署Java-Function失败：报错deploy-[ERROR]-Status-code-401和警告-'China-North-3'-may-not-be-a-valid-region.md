# 问题描述

部署Java Function App到中国区Azure上时，遇见了错误信息：

> 错误信息：deploy [ERROR] Status code 401, (empty body)
> 
> 警告信息：China North 3 may not be a valid region，please refer to [https://aka.ms/maven_function_configuration#supported-regions ](https://aka.ms/maven_function_configuration#supported-regions%20)for values.
![image.png](https://upload-images.jianshu.io/upload_images/26015776-d0791bf80c3d9244.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

在部署中，警告信息可以忽略，它并不会导致部署失败。

而主要的错误信息是：deploy [ERROR] Status code 401, (empty body)。也可以通过更新 pom.xml 中的<azure.functions.maven.plugin.version> 的版本至最新版本(1.36.0)后解决。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-5537aa7e2a482fdf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

Quickstart: Create a Java function in Azure from the command line : [https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-java?tabs=windows%2Cbash%2Cazure-cli%2Cbrowser](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-java?tabs=windows%2Cbash%2Cazure-cli%2Cbrowser)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
