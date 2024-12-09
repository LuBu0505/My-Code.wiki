# 问题描述
Azure Function 从.NET6 升级到 .NET8 后 Function出现运行时版本错误 

# 问题解答
因为Azure Function在使用.NET6时，默认使用的为进程内模型（简单来讲：进程内模型就是应用运行在w3wp.exe 中，而独立进程模型是单独的 dotnet.exe 进程）。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-a10e2fa073038e7d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

而升级到.NET8之后，需要指定 FUNCTIONS_INPROC_NET8_ENABLED 值为 1。

根据以下操作步骤修改后，.NET 8 Function 运行正常。

> [**更新到以 .NET 8 为目标**](https://learn.microsoft.com/zh-cn/azure/azure-functions/functions-dotnet-class-library?tabs=v4%2Ccmd#updating-to-target-net-8)
> 使用进程内模型的应用可以按照本部分中概述的步骤以 .NET 8 为目标。 但是，如果选择执行此选项，则仍应在 2026 年 11 月 10 日结束对进程内模型的支持之前开始规划迁移到独立工作器模型。
> 
> 许多应用都可以在 Azure 中更改函数应用的配置，而无需更新代码或重新部署。 若要使用进程内模型运行 .NET 8，需要三个配置：
> 
> *   应用程序设置 FUNCTIONS_WORKER_RUNTIME 必须使用值“dotnet”进行设置。
> *   必须使用值“~4”设置应用程序设置 FUNCTIONS_EXTENSION_VERSION。
> *   必须使用值“1”设置应用程序设置 FUNCTIONS_INPROC_NET8_ENABLED。
> *   必须更新堆栈配置以引用 .NET 8。

# 参考资料

使用 Azure Functions 开发 C# 类库函数 : [https://learn.microsoft.com/zh-cn/azure/azure-functions/functions-dotnet-class-library?tabs=v4%2Ccmd#updating-to-target-net-8](https://learn.microsoft.com/zh-cn/azure/azure-functions/functions-dotnet-class-library?tabs=v4%2Ccmd#updating-to-target-net-8)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
