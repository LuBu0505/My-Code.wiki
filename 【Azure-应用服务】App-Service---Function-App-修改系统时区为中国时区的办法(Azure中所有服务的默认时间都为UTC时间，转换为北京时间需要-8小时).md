## 问题描述

在Azure的 App Service / Function App 服务中，如果是在Windows系统中，可以通过添加Application Setting来转换为中国时间(WEBSITE_TIME_ZONE : China Standard Time)。
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-bcf5bca8d52344d9?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

但是如果系统是Linux的话，以上设置无效。那如何才能在Linux 系统中设置时区为中国时区呢？

## 解决办法

Linux的App Service / Function App 的WEBSITE_TIME_ZONE 配置需要遵循TZ命名规范，中国区的时间对应的值为：Asia/Shanghai.
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-16acaddbbd459b16?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如果使用的开发语言为Java。可以使用以下代码验证确认本地时间已经设置为中国区。
```
        String dt = LocalDateTime.now().toString();
        context.getLogger().info("local time: " + dt);
```

当Function App的执行日志中显示与北京时间相同即表示修改生效。
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-a7d48a4cb86b9ee6?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料

**如何修改网站默认时区** ：[https://docs.azure.cn/en-us/articles/azure-operations-guide/app-service-web/aog-web-apps-howto-set-default-utc](https://docs.azure.cn/en-us/articles/azure-operations-guide/app-service-web/aog-web-apps-howto-set-default-utc)

**How do I set the server time zone for my web app**? [https://docs.microsoft.com/en-us/azure/app-service/faq-configuration-and-management#how-do-i-set-the-server-time-zone-for-my-web-app-](https://docs.microsoft.com/en-us/azure/app-service/faq-configuration-and-management#how-do-i-set-the-server-time-zone-for-my-web-app-)

**Time zones** : [https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/default-time-zones?view=windows-11#time-zones](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/default-time-zones?view=windows-11#time-zones)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [Azure Function](https://www.cnblogs.com/lulight/tag/Azure%20Function/), [系统时区修改](https://www.cnblogs.com/lulight/tag/%E7%B3%BB%E7%BB%9F%E6%97%B6%E5%8C%BA%E4%BF%AE%E6%94%B9/), [WEBSITE_TIME_ZONE ： Asia/Shanghai](https://www.cnblogs.com/lulight/tag/WEBSITE_TIME_ZONE%20%EF%BC%9A%20Asia%2FShanghai/), [WEBSITE_TIME_ZONE ： China Standard Time](https://www.cnblogs.com/lulight/tag/WEBSITE_TIME_ZONE%20%EF%BC%9A%20China%20Standard%20Time/)
