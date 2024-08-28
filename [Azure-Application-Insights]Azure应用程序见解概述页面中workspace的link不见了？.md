# 问题描述

在Azure Application Insights 的概述页面中，可以直接点击 Workspace Link 进入到 Workspace 资源页面。但是，在下面的示例图中，Workspace Link不见了？ 这是什么原因呢？
![image.png](https://upload-images.jianshu.io/upload_images/26015776-b25326342b99754d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

这是因为 Workspace 的资源组发生了改变。 Application Insights 无法根据Worksapce Resource ID找到这个资源。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-65cb98ec356c529b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


解决这个办法也很简单，只要在Application Insights的Properties页面，修改“Change workspace”即可。

*PS: 在Azure发现此问题后，也进行了修复，当打开页面时，它会自动检测并显示警告信息 “**The workspace associated with this resource may be deleted. A valid workspace is needed to submit telemetry. To update the workspace, click here.**” 直接点击错误消息，也可以修改 workspace 来解决此问题！*

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
