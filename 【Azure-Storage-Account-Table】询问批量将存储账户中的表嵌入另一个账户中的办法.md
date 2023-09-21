# 问题描述

询问批量将存储账户中的表嵌入另一个账户中的办法？

# 问题解答

## 方式一：使用 AzCopy 

使用Az copy做表格的导入导出，注意您需要使用Azcopy 7.3版本来实现对Table的操作，可以选择导出到Blob中，这样导出的数据不会保存在本地，以及该指定支持并发导出。

**从表存储导出数据 : **[https://learn.microsoft.com/zh-cn/previous-versions/azure/storage/storage-use-azcopy#export-a-table](https://learn.microsoft.com/zh-cn/previous-versions/azure/storage/storage-use-azcopy#export-a-table)
```

AzCopy /Source:https://myaccount.table.core.windows.net/myTable/ /Dest:C:\myfolder\ /SourceKey:key

```

**将数据导入表存储 :** [https://learn.microsoft.com/zh-cn/previous-versions/azure/storage/storage-use-azcopy#import-data-into-table-storage](https://learn.microsoft.com/zh-cn/previous-versions/azure/storage/storage-use-azcopy#import-data-into-table-storage)
```

AzCopy /Source:C:\myfolder\ /Dest:https://myaccount.table.core.windows.net/mytable1/ /DestKey:key /Manifest:"myaccount_mytable_20140103T112020.manifest" /EntityOperation:InsertOrReplace

```


## 方式二：使用 Azure Data Factory服务

Azure Data Factory 可将数据从任一支持的源数据存储复制到表存储。 也可以将数据从表存储复制到任一支持的接收器数据存储。 

参考文档：[https://learn.microsoft.com/zh-cn/azure/data-factory/connector-azure-table-storage?tabs=data-factory](https://learn.microsoft.com/zh-cn/azure/data-factory/connector-azure-table-storage?tabs=data-factory)

## 方式三：第三方开源工具 or 编写代码实现

如： AzureStorageBackup: Backup utility for table and blob in Azure storage accounts (  [https://github.com/Luminis-Arnhem/AzureStorageBackup](https://github.com/Luminis-Arnhem/AzureStorageBackup))



> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
