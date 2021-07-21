## 问题描述

如何通过 API查看 Recovery Services Vaults(恢复保管库)的备份策略信息? 如备份中是否含有虚拟机的Disk。在Azure门户中可以通过查看Backup Item查看 （Home --> Recovery Services Vaults --> Backup Items --> Backup Items）

## 问题回答

查看Azure的REST API 文档，可以通过 [Backup Protected Items - List](https://docs.microsoft.com/en-us/rest/api/backup/backup-protected-items/list#extendedproperties) 接口来获取信息：接口的功能为提供保管库中备份的所有项的可分页列表。调用方式为：

**中国区微软云（China Azure)**
```
GET https://management.chinacloudapi.cn/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}
/providers/Microsoft.RecoveryServices/vaults/{vaultName}/backupProtectedItems?api-version=2021-02-10

##如果需要携带参数

GET https://management.chinacloudapi.cn/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}
/providers/Microsoft.RecoveryServices/vaults/{vaultName}/backupProtectedItems?api-version=2021-02-10&$filter={$filter}&$skipToken={$skipToken}
```

**国际版微软云（Global Azure）**

```
GET https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}
/providers/Microsoft.RecoveryServices/vaults/{vaultName}/backupProtectedItems?api-version=2021-02-10

##如果需要携带参数

GET https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}
/providers/Microsoft.RecoveryServices/vaults/{vaultName}/backupProtectedItems?api-version=2021-02-10&$filter={$filter}&$skipToken={$skipToken}
```

调用Backup Protected Items接口的返回JSON文件中，包含Extended Properties属性(Azure IaasVM 备份的扩展属性)。此内容中就包含了VM的备份项，如Disk信息。 

如测试结果中的IsInclusionList值：
![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-1747de68127d9745?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料

**Backup Protected Items - List**：[https://docs.microsoft.com/zh-cn/rest/api/backup/backup-protected-items/list#uri-parameters](https://docs.microsoft.com/zh-cn/rest/api/backup/backup-protected-items/list#uri-parameters)

**Azure China developer guide**：[https://docs.azure.cn/en-us/articles/guidance/developerdifferences?toc=%2fguides%2fdeveloper%2ftoc.json#check-endpoints-in-azure](https://docs.azure.cn/en-us/articles/guidance/developerdifferences?toc=%2fguides%2fdeveloper%2ftoc.json#check-endpoints-in-azure)

当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure Developer】](https://www.cnblogs.com/lulight/category/1869662.html)

标签: [如备份中是否含有虚拟机的Disk](https://www.cnblogs.com/lulight/tag/%E5%A6%82%E5%A4%87%E4%BB%BD%E4%B8%AD%E6%98%AF%E5%90%A6%E5%90%AB%E6%9C%89%E8%99%9A%E6%8B%9F%E6%9C%BA%E7%9A%84Disk/), [API查看 Recovery Services Vaults(恢复保管库)的备份策略信息](https://www.cnblogs.com/lulight/tag/API%E6%9F%A5%E7%9C%8B%20Recovery%20Services%20Vaults%28%E6%81%A2%E5%A4%8D%E4%BF%9D%E7%AE%A1%E5%BA%93%29%E7%9A%84%E5%A4%87%E4%BB%BD%E7%AD%96%E7%95%A5%E4%BF%A1%E6%81%AF/), [Azure REST API:](https://www.cnblogs.com/lulight/tag/Azure%20REST%20API%3A/)
