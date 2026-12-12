## 问题描述

最近 Microsoft 披露了 CVE-2026-142748，这是一个影响经典 ASP.NET（.NET Framework）的远程代码执行漏洞，评级为 Critical，CVSS 3.1 基础分高达 9.8。

当受影响的应用使用 ASP.NET 运行时编译时，远程攻击者无需登录或用户交互，就可能直接以该 Web 应用的权限执行代码。纯 ASP.NET Core、.NET 5+ 和 App Service on Linux 不受此 CVE 影响，但混合部署场景仍需单独排查其中的经典 ASP.NET 应用。

看到这个公告时，很多在 Azure App Service for Windows 上跑业务的同学会立刻冒出两个疑问：

第一，App Service 不是 PaaS 吗，平台会自动打补丁，我们还需要自己动手吗？

第二，我怎么确认线上跑的实例已经真正打上补丁了，比如在 Azure 中国区（Mooncake）或独立环境（如 ASE）里，能不能只看公网的公告就放手不管了呢？

比如：[.NET Framework Security Updates on Azure App Service for Windows - Azure App Service](https://azure.github.io/AppService/2026/12/08/dotnet-framework-security-update-app-service-windows.html)

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261212103520950-1968166420.png)

## 问题解答

先说结论：**在 Azure Web App 中，部署了自己的应用代码，不等于部署了自己的 .NET Framework。**

真正决定修复方向的，是受影响的运行时或组件到底来自哪里：

1. App Service 内置运行时由平台提供方修补
2. 应用程序中包含的.NET Framework组件由代码应用提供商更新
3. 自定义 Windows 容器里的组件则必须通过更新镜像来修复(在Dockerfile文件中修改)

实际排查下来，最容易踩的坑就是把这三种情况混为一谈，或者只看公告时间而不去实例上核验——不同区域（如 Global Azure 与 Azure 中国区 Mooncake）及不同环境的平台补丁推送节奏可能存在差异，建议是**一律以目标实例的实际核验结果为准**。

先把三种部署形态的修复责任与核验位置放在一张表里对照：

| 部署形态 | 组件来源 | 修复责任方 | 正确动作 | 核验位置 |
| --- | --- | --- | --- | --- |
| 平台内置运行时 | App Service 宿主预装 `.NET Framework` | Azure 平台 | 通过 Kudu 逐个实例与槽位核验补丁是否生效 | 各实例与部署槽位的 `System.Web.dll` |
| 应用中包含.NET Framework组件 | 应用部署包自带受影响依赖 | 应用方 | 重新构建并部署 | 应用诊断与实际加载的程序集版本 |
| 自定义 Windows 容器 | 镜像内封装的 Windows 与 `.NET Framework` | 应用方（镜像维护方） | 更换基础镜像，重建并重新部署 | 业务容器内部的 `System.Web.dll` |

参考决策如下：

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261212104914939-143828157.png)

## 1. 应用自定义了.NET Framework组件：更新依赖，重新部署

如果项目文件或

`web.config`中设置

`targetFramework为 4.8.1`，不等于自带 .NET Framework，也不会安装补丁。

  
如果应用仍使用Azure App Service平台提供的DLL(如

`System.Web）`，就需要按照第二部分内容核验。如果应用确实随包发布了受影响的组件，按供应商公告升级到修复版本，重新构建和部署，再通过应用诊断确认加载的是新版本。如果这些组件仍依赖平台的 ASP.NET 运行时编译，也要核验平台补丁。

> 注：不要在标准 App Service 上通过 Kudu 安装 Windows 补丁或手工替换系统 DLL。

## 2. 使用App Service平台的.NET Framework运行时

### 如何判断自己的应用部署在Azure平台上是否受到影响：

打开目标 Web App 或部署槽位，进入 Settings **→ Configuration → Stack Settings**。查看.NET Version的值是否是ASP.NET V4.8 或 ASP.NET V3.5 。

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261212111119886-1898168831.png)

如何查看当前Web App是否已经打上了修复补丁呢？

打开目标 Web App 或部署槽位，进入 **Development Tools** **→ Advanced Tools → Go → Kudu → Debug console → PowerShell**。根据**业务进程**的位数选择目录：32 位用 `Framework`，64 位用 `Framework64`。

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261212111859853-246322877.png)

参考脚本：

```
$dir = 'Framework'  # 64 位应用改为 Framework64
$dll = Get-Item -LiteralPath "$env:windir\Microsoft.NET\$dir\v4.0.30319\System.Web.dll"
$dll.VersionInfo.FileVersion
$dll.LastWriteTime
```

- **看版本：** `4.8.9366.0` 是 .NET Framework **4.8.1** 的参考修复构建之一。**4.8** 的参考修复构建是 `4.8.4813.0`。例如，4.8.1 上读到 `4.8.9344.0`，说明查到的文件仍低于参考修复版本。
- **看日期：** 对于内置 Windows 运行时，App Service 团队指引中的 `System.Web.dll` 修改日期应为 **2026 年 12 月 4 日或之后**。这不是补丁安装日期。

### 3. 自定义 Windows 容器：更新基础镜像，重建并部署

将 Dockerfile **最终运行阶段**的基础镜像换成 App Service 支持、且已包含适用修复的版本。重新拉取基础镜像，构建和测试应用镜像，推送到仓库，再用新版本标签部署。

## 参考资料

CVE-2026-142748 安全更新指南 ： [https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748%20)  
ASP.NET 和 IIS 漏洞的利用情况与防护建议 : https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/  
Windows App Service 的 .NET Framework 安全更新与核验 ：https://azure.github.io/AppService/2026/12/08/dotnet-framework-security-update-app-service-windows.html  
Azure App Service 的操作系统与运行时修补 : https://learn.microsoft.com/en-us/azure/app-service/overview-patch-os-runtime  
CVE-2026-142748 更新与 Azure WAF 缓解指南 : https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-nemesiis-cve-2026-142748-upgrade-guidance-and-azure-waf-mitigations/4580359
