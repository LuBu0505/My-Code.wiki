## 问题一：Azure 文件提供的部署方式，云部署/本地部署？当前可用的是哪种方式

Azure文件存储可以用于替换或补充传统的本地文件服务器或连接到网络的存储（NSA）设备。

Azure文件是云服务，存储的文件都在Azure Cloud里，开通本地防火墙 445 端口 （运行在portal上自动生成的powershell 脚本），就可以无缝连接到Azure文件服务，并使用。

### *参考文档：*

*[Azure 文件简介 | Azure Docs](https://docs.azure.cn/zh-cn/storage/files/storage-files-introduction)*

*[规划 Azure 文件部署 | Azure Docs](https://docs.azure.cn/zh-cn/storage/files/storage-files-planning)*

## 问题二：客户端访问需要安装相关的应用程序吗？

Azure 文件共享可以通过行业标准的服务器消息块 (SMB) 协议和网络文件系统 (NFS) 协议进行访问。

可以在云或本地的 Windows、Linux 和 macOS 部署中同时装载 Azure 文件共享。

不需要安装特定的应用程序来访问 Azure File 上的文件，但可能需要确保客户端系统支持这些协议。

### *参考文档：*

*[在 Windows 上装载 Azure 文件共享 | Azure Docs](https://docs.azure.cn/zh-cn/storage/files/storage-how-to-use-files-windows)*

## 问题三：NFS共享和SMB共享指的是客户端还是服务端，两种类型是否可共存？

Azure 文件存储提供两种行业标准文件系统协议用于装载 Azure 文件共享：**服务器消息块 (SMB) 协议** 和 **网络文件系统 (NFS) 协议**。

尽管可以在同一 FileStorage 存储帐户中创建 SMB 和 NFS 文件共享，但 Azure 文件共享不支持同时使用 SMB 和 NFS 协议访问单个 Azure 文件共享。

### *参考文档：*

*[Azure 文件存储中的 NFS 文件共享 | Azure Docs](https://docs.azure.cn/zh-cn/storage/files/files-nfs-protocol)* 

## 问题四：.NET API查到的有一些下载和复制文件功能，是否还存在上传功能？

对于 .Net的应用程序开放，可以参考：*[使用 .NET 针对 Azure 文件进行开发 - Azure Storage | Azure Docs](https://docs.azure.cn/zh-cn/storage/files/storage-dotnet-how-to-use-files)*

## 问题五：文件上传和下载效率怎么样，例如第一步上传成功后，立即去下载是否可以下载成功？

通常，上传文件后立即下载是可行的，但具体效率可能会受到多种因素的影响，如网络带宽、文件大小、存储层的选择等。

### *参考文档：*

*[Azure 文件可伸缩性和性能目标 | Azure Docs](https://docs.azure.cn/zh-cn/storage/files/storage-files-scale-targets#azure-file-share-scale-targets)*

## 问题六：上传后的文件，是否支持文件快速搜索，可用于搜索的条件有哪些？

AzureFile不提供搜索功能。

## 问题七：如果要使用，相关的身份使用账号等信息如何申请？

如果已经有一个Azure订阅，可以参考：*[创建 SMB Azure 文件共享 - Azure Files | Azure Docs](https://docs.azure.cn/zh-cn/storage/files/storage-how-to-create-file-share?tabs=azure-portal)*

如果是有关身份验证的，可以参考：*[概述 - Azure 文件存储基于标识的身份验证 | Azure Docs](https://docs.azure.cn/zh-cn/storage/files/storage-files-active-directory-overview)*

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
