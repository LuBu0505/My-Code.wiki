## 问题描述

App Service 配置 Application Settings 访问Storage Account。如下:
```
 {
    "name": "WEBSITE_CONTENTAZUREFILECONNECTIONSTRING",
    "value": "[concat('DefaultEndpointsProtocol=https;AccountName=',parameters('storageName'),';AccountKey=',listKeys(variables('storageResourceId'), '2015-05-01-preview').key1)]"
 }
```
得到 Could not be resolved: '*.[file.core.windows.net](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Furldefense.com%2Fv3%2F__http%3A%2Ffile.core.windows.net__%3B!!M7dyoZOwuwF45AU!hxcpzd5-rBu6fY1XI2dfi7GSIev95O__HOC5lTgcMdoysABBC64nWia1DP-sIDY%24&data=04%7C01%7Cbulu%40microsoft.com%7Cf8167ee12bd54d5f265808d9271c5219%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637583824931764931%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=QcaOz%2BVN4mK05zz%2BjsB%2FwyR2B9%2B%2BOQPdIfXo9ZbOzNw%3D&reserved=0)'的报错

## 问题解决

因为应用部署在中国区的App Service上，访问的Storage Account也是中国区的资源，所以如果Host 需要为 file.core.chinacloudapi.cn。 而以上的配置方式默认自动后去的是Global获取的Endpoint。中国区的Endpoint需要加上EndpointSuffix。有两种配置方式：

## 方式一：直接写EndpointSuffix=core.chinacloudapi.cn
```
[concat('DefaultEndpointsProtocol=https;AccountName=', variables('storageAccountName'), ';EndpointSuffix=core.chinacloudapi.cn', ';AccountKey=',listKeys(resourceId('Microsoft.Storage/storageAccounts', variables('storageAccountName')), '2019-06-01').keys[0].value)]
```

## 方式二：使用 EndpointSuffix=environment().suffixes.storage
```
[concat('DefaultEndpointsProtocol=https;AccountName=', variables('storageAccountName'), ';EndpointSuffix=', environment().suffixes.storage, ';AccountKey=',listKeys(resourceId('Microsoft.Storage/storageAccounts', variables('storageAccountName')), '2019-06-01').keys[0].value)]
```

![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-45ff9cd902111515?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料

**Environment() [This function returns properties for the current Azure environment.]**：[https://docs.azure.cn/en-us/azure-resource-manager/templates/template-functions-deployment?tabs=json#environment](https://docs.azure.cn/en-us/azure-resource-manager/templates/template-functions-deployment?tabs=json#environment)
