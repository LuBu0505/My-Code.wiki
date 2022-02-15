# 问题描述
如何关掉App Service/Function App的FTP部署, 使之变成FTPS方式呢？

# 问题解答
在应用服务/函数应用的**配置**下选择右边的**常规设置**，然后修改FTP状态为“**仅FTPS**”即可。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-4e75176a5d293280.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 参考资料
强制实施 FTPS：[https://docs.azure.cn/zh-cn/app-service/deploy-ftp#enforce-ftps](https://docs.azure.cn/zh-cn/app-service/deploy-ftp#enforce-ftps)
