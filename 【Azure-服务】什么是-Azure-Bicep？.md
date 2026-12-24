**Azure Bicep 是 Azure 原生的基础设施即代码（IaC）语言，**不是一个需要开通的 Azure 服务。

把需要的资源及其配置写进 `.bicep` 文件，而不是在 Azure 门户里逐项点选，或写一串创建命令。

**这叫****声明式部署：**描述想要的结果，Azure Resource Manager（ARM）负责部署。

## 一张图看懂：从代码到 Azure 资源

## ![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261224204112705-1242928214.png)

从左到右看：编写 Bicep 源文件，Bicep CLI 将它编译成 ARM JSON 模板，再由 Azure Resource Manager 执行部署，创建或更新存储账户。  
*(图中的 JSON 是编译产物，不需要另外手写或维护。)*  


## 同一个存储账户，Bicep 和 ARM JSON 怎么写？

下面两段代码定义的是同一个资源：账户名称在部署时传入，区域沿用资源组所在区域，冗余选项为 `Standard_LRS`。

## Bicep：

```
param storageName string

resource account 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: resourceGroup().location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
}
```

## 等价的 ARM JSON：

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storageName": { "type": "string" }
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-05-01",
      "name": "[parameters('storageName')]",
      "location": "[resourceGroup().location]",
      "kind": "StorageV2",
      "sku": { "name": "Standard_LRS" }
    }
  ]
}
```

对照 `name` 这一行就能看出区别：Bicep 直接引用 `storageName`，ARM JSON 则用 `"[parameters('storageName')]"`。

- Bicep 里的 `account` 只是供代码引用的符号名
- Azure 中真正的账户名由 `storageName` 决定

## 为什么要用 Bicep？

比如开发和生产环境都需要存储账户，团队可以审查和维护同一份 Bicep 文件，部署时传入不同的参数，而不必在门户里重复配置。

随着资源增多，还可以把常用配置封装成模块，并在部署前用 `what-if` 预览预计变更。

## 参考资料

What is Bicep? https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview
