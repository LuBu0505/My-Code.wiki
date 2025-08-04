# 问题描述

在 Azure 云服务平台上，某一实例无法成功启动，始终处于 `Starting` 与 `Aborted` 状态的循环中。

错误信息如下：
[0x80070070] Role could not be started. System is initializing.
Last exit time: [2025/05/08, 08:59:47.222]
Last exit code: 0

 

# 问题解答

错误代码 `0x80070070` 表示磁盘空间不足，导致实例无法启动。

通过RDP远程到云服务的实例上，可以查看到实例的“磁盘C”上的空间已经不足！
![image.png](https://upload-images.jianshu.io/upload_images/26015776-edcd806b0ee0d9d2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


PS: 可以使用 [`WinDirStat`](https://windirstat.net/download.html)工具分析磁盘空间占用情况，识别占用较大的文件夹，比如可以把日志文件夹进行定期清理，避免磁盘空间不足问题。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-08dc8ed286ceab54.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

Azure Cloud Service服务的日志路径如下，删除日志文件以释放磁盘空间！

C:\Logs\
C:\Resources\Directory\{DeploymentID}.{Rolename}.DiagnosticStore


# 参考资料

WinDirStat - Downloads ： [https://windirstat.net/download.html](https://windirstat.net/download.html)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
