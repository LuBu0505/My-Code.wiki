文章“[【Azure Developer】在Azure Resource Graph Explorer中查看当前订阅下的所有资源信息列表并导出（如VM的名称，IP地址内网/公网，OS,区域等)](https://www.cnblogs.com/lulight/p/14342556.html) ”的另一个示例。

## 问题描述

使用Azure Resource Graph查询：把这订阅(Subscription ID)下的VM虚拟机和相关磁盘信息拉取一下数据（VM名字，VM的tag，VM的资源ID，硬盘名字，硬盘大小，磁盘的资源ID)

## 问题答案

根据Azure Resource Graph Explorer中提供的Resources表来查看VM的相关信息。而磁盘相关的信息处于 properties.storageProfile.osDisk 以及 properties.storageProfile.dataDisks中。

**示例查询语句为：**
 ``` 
resources
| where type =~ 'microsoft.compute/virtualmachines'
| extend  osDisk = properties.storageProfile.osDisk, disks = properties.storageProfile.dataDisks
| project  name, tags, id, osDisk.name, osDisk.diskSizeGB, osDisk.managedDisk.id, 
disks[0].name, disks[0].diskSizeGB, 
disks[1].managedDisk.id, disks[1].name, disks[1].diskSizeGB, disks[1].managedDisk.id,
disks[2].name, disks[2].diskSizeGB,disks[2].managedDisk.id
 ``` 

**查询结果示例：**
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-e434f01455795b56?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

参考文档：

Azure Virtual Machines : [https://docs.microsoft.com/en-us/azure/governance/resource-graph/samples/samples-by-category?tabs=azure-cli#azure-virtual-machines](https://docs.microsoft.com/en-us/azure/governance/resource-graph/samples/samples-by-category?tabs=azure-cli#azure-virtual-machines)

Query operators : [https://docs.microsoft.com/en-us/azure/data-explorer/kusto/query/queries](https://docs.microsoft.com/en-us/azure/data-explorer/kusto/query/queries)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure Developer】](https://www.cnblogs.com/lulight/category/1869662.html)

标签: [Graph Explorer资源查询类SQL语句](https://www.cnblogs.com/lulight/tag/Graph%20Explorer%E8%B5%84%E6%BA%90%E6%9F%A5%E8%AF%A2%E7%B1%BBSQL%E8%AF%AD%E5%8F%A5/), [Azure Developer](https://www.cnblogs.com/lulight/tag/Azure%20Developer/)
