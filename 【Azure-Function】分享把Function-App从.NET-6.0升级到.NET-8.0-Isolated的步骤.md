# 问题描述

**.NET 6.0的生命周期**

> .NET 6.0 是微软推出的长期支持（LTS）版本，于 2021 年 11 月发布，生命周期为三年，至 2024 年 11 月结束。
> 
> 在此期间，微软为其提供安全更新、性能改进和关键修复。作为统一平台的一部分，.NET 6.0 支持跨平台开发，包括 Windows、Linux 和 macOS，并整合了原 .NET Core 和 Xamarin 的功能。
> 
> 它是首个实现 .NET 平台统一愿景的版本，适用于桌面、Web、移动和云应用开发。
> 
> 生命周期结束后，建议用户升级至更新的 LTS 版本以继续获得支持。

所以，目前需要把以前用.NET 6.0创建的Function App升级到新的.NET 8.0 Isolated， 本文将介绍升级的简单步骤！

# 问题解答

要把Azure Function App 从.NET 6 升级到.NET 8 Isolated，需要参考如下步骤：

一： 在您的开发环境中安装.NET 8 SDK，下载地址：[https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0)。

二： 同样，在开发环境中，升级[Azure Function ](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local?tabs=linux%2Cisolated-process%2Cnode-v4%2Cpython-v2%2Chttp-trigger%2Ccontainer-apps&pivots=programming-language-csharp#install-the-azure-functions-core-tools)[Core Tools ](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local?tabs=linux%2Cisolated-process%2Cnode-v4%2Cpython-v2%2Chttp-trigger%2Ccontainer-apps&pivots=programming-language-csharp#install-the-azure-functions-core-tools)到最新版本。

三： 在Function App的项目文件中，修改项目文件(.csproj)中的TargeFramework为net8.0。

四： 更新项目中所有依赖包(NuGet)包：确保所有 NuGet 包都与 .NET 8 兼容。如有必要，请将它们更新到最新版本。

五： 本地测试：在本地运行您的函数应用程序以确保一切按预期运行。 

六： 重新发布到Azure云中的Function App服务。

以上六步只是说明在升级过程中的主要操作，但更多具体的操作，还需要参考官方文档为准：[https://docs.azure.cn/zh-cn/azure-functions/migrate-dotnet-to-isolated-model?tabs=net8](https://docs.azure.cn/zh-cn/azure-functions/migrate-dotnet-to-isolated-model?tabs=net8)

# 参考资料

将 C# 应用从进程内模型迁移到独立辅助角色模型:[https://docs.azure.cn/zh-cn/azure-functions/migrate-dotnet-to-isolated-model?tabs=net8](https://docs.azure.cn/zh-cn/azure-functions/migrate-dotnet-to-isolated-model?tabs=net8)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
