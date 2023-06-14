# 问题描述

在VS Code中编写好 Azure Function App代码后，通过  func azure functionapp publish 部署失败，抛出 503 Service Unavailable 错误。
```
Getting site publishing info...
Creating archive for current directory...
Performing remote build for functions project.
Deleting the old .python_packages directory

Uploading 160.35 KB [##############################################################################]
Error Uploading archive... (ServiceUnavailable).

Server Response: 
<div style="display: block; margin: auto;  width: 600px; height: 500px; text-align: center; font-family: 'Courier', cursive, sans-serif;">
<h1 style="color: 747474">:( Application Error</h1>
<p style="color:#666">If you are the application administrator, you can access the 
<a style="color: grey"href="https://<yourfunctionappname>.scm.chinacloudsites.cn/detectors">diagnostic resources</a>.
</div>
```

# 问题解答

当通过 func azure functionapp publish 部署本地代码到Azure上的时候，使用的是zip部署，调用的是Kudu站点的  https://<yourfunctionappname>.scm.chinacloudsites.cn/`api/zipdeploy 接口。 `

当直接访问Function App的高级工具(kudu)站点时候，发现页面错误显示 Application Error。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-57966b2d9d81c9b9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

这表示当前Azure Function的Kudu站点坏了，由于Kudu站点时默认创建的，当它不可用时，只有想办法重启/重建站点。

所以，解决方法为：

首先：重启Function App，如果重启不能让Kudu站点恢复正常，则进行下一步。

然后：缩放 或 升级 Function App的定价层，切换到一个新的实例(vm)来运行当前的Function服务。 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-d9af0f2bc1eb31c2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
