# 问题描述

在使用 Azure Redis – List By Resource Group 的 API（例如：GET https://management.chinacloudapi.cn/subscriptions/xx-x-x-x-xxx/resourceGroups/xxx/providers/Microsoft.Cache/Redis/xxxxxxx?api-version=2024-11-01）时, 返回结果中缺少 systemData 字段，尤其是 createdTime（资源创建时间）。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-1690136edb0750da.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


如果有需求需要这个时间(createdTime)。是否有其它办法获取呢？

# 问题解答

尽管 Redis 资源的 GET API 不返回创建时间，但 Azure Resource Manager(ARM) 层面的 Resources List API 支持通过 `$expand=createdTime` 获取时间信息：

> *GET https://management.chinacloudapi.cn/subscriptions/{subid}/resources?*
> *$filter=resourceType eq 'Microsoft.Cache/Redis'*
> *&$expand=createdTime*
> *&api-version=2021-04-01*

注意：

*   可以返回 Redis 资源的 createdTime；
*   属于 ARM 统一层的能力，稳定性更好；
*   但若资源被迁移，则返回的时间为迁移完成时间，而不是原始创建时间。

测试截图：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-6bfa7916a6cdf9d6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 参考资料

ARM Resources - List ： [https://learn.microsoft.com/en-us/rest/api/resources/resources/list?view=rest-resources-2021-04-01](https://learn.microsoft.com/en-us/rest/api/resources/resources/list?view=rest-resources-2021-04-01)



> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
