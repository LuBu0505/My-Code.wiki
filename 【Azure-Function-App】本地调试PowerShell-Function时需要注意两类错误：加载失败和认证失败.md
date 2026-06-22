# 问题描述

PowerShell Functions 项目本地调试时，很容易遇到两类错误：

*   第一类是运行时加载失败：按 `F5` 或执行 `func start` 后，终端直接报 `Unable to find type [HttpResponseContext]`。同一份代码在 Azure 云端跑得好好的，本地偏偏找不到这个类型。
*   第二类是认证失败：项目在云端用了 User-assigned Managed Identity 连接 Microsoft Graph，本地运行时却报 `Could not acquire access to file at '.mg\mg.context.json'`，Function 根本调不起来。

这两个错误的根本原因都不是代码问题，而是本地环境配置不到位，或者本地环境压根无法模拟云端的 Managed Identity 机制。

# 问题解答

## 一：解决加载失败错误： Unable to find type [HttpResponseContext] 

根本原因是本地 PowerShell Worker 未能正确加载 Azure Functions 内置模块。

排查顺序如下：

**1\. 检查 PowerShell 版本**

Azure Functions v4 要求 PowerShell 7.x，Windows 自带的 5.x 不兼容：`$PSVersionTable.PSVersion。 `如果是 5.x，需要单独安装 [PowerShell 7](https://learn.microsoft.com/zh-cn/powershell/scripting/install/install-powershell-on-windows?view=powershell-7.5#winget)。它和系统自带的 Windows PowerShell 5 并存，不会冲突。

**2\. 确认 VS Code 终端指向 PowerShell 7**

*   按 Ctrl+Shift+P  >>> 输入 Terminal: Select Default Profile   >>>  选择 **“****PowerShell 7”**（名称可能为 pwsh）
![image.png](https://upload-images.jianshu.io/upload_images/26015776-4da284142c811774.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### **3\. 确认 **local.settings.json 中的配置

确保 local.settings.json 中 FUNCTIONS_WORKER_RUNTIME 明确设为 powershell， 并添加这条配置："powershell.defaultProfile": "PowerShell 7"
```
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "powershell"
    "powershell.defaultProfile": "PowerShell 7"
  }
}
```

这个字段不设置或填错，本地运行时会加载默认 Worker，导致 `HttpResponseContext` 等 PowerShell 内置类型完全找不到——这是此类报错最常见的直接原因。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-5189d91580b81ec5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 二：解决认证失败问题：UMI（User-assigned Managed Identity）本地认证不支持

Managed Identity 是 Azure 托管环境专属机制，本地机器没有 MSI endpoint，无法模拟。在本地运行使用了 UMI 的 Function，必然报 Could not acquire access to file at '.mg\mg.context.json'。本地开发有三种替代方案：

**方案一：Service Principal + Client Secret**（推荐，行为最接近云端）

在 local.settings.json 中添加：

> ```
> "AZURE_CLIENT_ID": "<your-app-client-id>",
> "AZURE_CLIENT_SECRET": "<your-client-secret>",
> "AZURE_TENANT_ID": "<your-tenant-id>"
> ```

脚本中改用以下方式连接 Graph：
```
Connect-MgGraph -ClientId $env:AZURE_CLIENT_ID `
                -TenantId $env:AZURE_TENANT_ID `
                -ClientSecretCredential (
                    [System.Net.NetworkCredential]::new("", $env:AZURE_CLIENT_SECRET).SecurePassword
                )
```

**方案二：交互式登录**（适合临时本地调试，不适合 CI）
```
Connect-MgGraph -Scopes "User.Read.All","Group.Read.All"
```

**方案三：环境变量条件判断**（让同一份代码兼容本地和云端）
```
if ($env:MSI_ENDPOINT) {
    # 云端：使用 UMI
    Connect-MgGraph -Identity -ClientId $env:UMI_CLIENT_ID
} else {
    # 本地：使用 Service Principal
    Connect-MgGraph -ClientId $env:AZURE_CLIENT_ID -TenantId $env:AZURE_TENANT_ID `
                    -ClientSecretCredential (...)
}
```

方案三不需要修改业务代码就能同时在本地和 Azure 上运行 

# 参考资料

使用 Core Tools 在本地开发Azure Functions：[https://learn.microsoft.com/zh-cn/azure/azure-functions/functions-run-local?tabs=windows%2Cisolated-process%2Cnode-v4%2Cpython-v2%2Chttp-trigger%2Ccontainer-apps&pivots=programming-language-powershell](https://learn.microsoft.com/zh-cn/azure/azure-functions/functions-run-local?tabs=windows%2Cisolated-process%2Cnode-v4%2Cpython-v2%2Chttp-trigger%2Ccontainer-apps&pivots=programming-language-powershell)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
