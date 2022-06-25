# 问题描述

如何查看创建 Azure Cloud Service 服务时，可以选择的VM型号吗？

# 问题解答

根据官网参考，可以通过PowerShell脚本 Get-AzComputeResourceSku 列出所有的VM SKU，并且根据所选区域参数 $location = 'ChinaNorth2' ，过滤出当前区域可选的VMlist。 

PowerShell代码如下：
```
#登录中国区Azure环境
Connect-AzAccount -Environment AzureChinaCloud

# Update the location
    $location = 'ChinaNorth2'

 # Get all Compute Resource Skus
    $allSkus = Get-AzComputeResourceSku
 
# Filter virtualMachine skus for given location
    $vmSkus = $allSkus.Where{$_.resourceType -eq 'virtualMachines' -and $_.LocationInfo.Location -like $location}
 
# From filtered virtualMachine skus, select PaaS Skus
    $passVMSkus = $vmSkus.Where{$_.Capabilities.Where{$_.name -eq 'VMDeploymentTypes'}.Value.Contains("PaaS")}

 # Optional step to format and sort the output by Family
    $passVMSkus | Sort-Object Family, Name | Format-Table -Property Family, Name, Size

```

以上脚本查看到的结果显示如下：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-a4b669b4b48644ea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如果想查看这个系列的CPU, Memory数据，可以获取 Capabilities 属性中的vCPUs 和 MemoryGB 数据。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-23753868ac680e8f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

Get-Member 查看PowerShell对象数据结构：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-8ac1767e57db4479.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 参考资料

Azure 云服务（外延支持）的可用大小 ： [https://docs.azure.cn/zh-cn/cloud-services-extended-support/available-sizes#get-a-list-of-available-sizes](https://docs.azure.cn/zh-cn/cloud-services-extended-support/available-sizes#get-a-list-of-available-sizes)

Resource Skus - List ： [https://docs.microsoft.com/zh-cn/rest/api/compute/resource-skus/list](https://docs.microsoft.com/zh-cn/rest/api/compute/resource-skus/list)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 云服务】](https://www.cnblogs.com/lulight/category/1837077.html)

标签: [Azure 环境](https://www.cnblogs.com/lulight/tag/Azure%20%E7%8E%AF%E5%A2%83/), [Cloud Service](https://www.cnblogs.com/lulight/tag/Cloud%20Service/), [查看Azure云服务在中国区域的VM型号大小列表](https://www.cnblogs.com/lulight/tag/%E6%9F%A5%E7%9C%8BAzure%E4%BA%91%E6%9C%8D%E5%8A%A1%E5%9C%A8%E4%B8%AD%E5%9B%BD%E5%8C%BA%E5%9F%9F%E7%9A%84VM%E5%9E%8B%E5%8F%B7%E5%A4%A7%E5%B0%8F%E5%88%97%E8%A1%A8/)
