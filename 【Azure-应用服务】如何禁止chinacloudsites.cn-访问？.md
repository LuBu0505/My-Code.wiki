# 问题描述
Azure App Service创建后，默认会有一个  Azure App Service创建后，默认会有一个 https://xxxxxxxxxxxxx.chinacloudsites.cn/ 的默认域名，因为中国区域名需要ICP备案，所以Azure平台要求对App Service进行自定义域名，如果使用默认域名访问，会被封堵。出现一个“温馨提示”页面。
![image](https://upload-images.jianshu.io/upload_images/26015776-663509f849ab93da.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

但是由于默认域名的封堵是由Azure 平台扫描到该请求后进行的封堵，并不能实现100%的封堵，所以有时候还是会被“有心人”利用。那么是否由办法禁止默认域名（https://xxxxxxxxxxxxx.chinacloudsites.cn/）的访问呢？

# 问题回答
由于Web App本身为PaaS架构设计，App Service的入口IP地址会发生变动，所以访问的入口都是通过域名来完成。所以结论是 **无法禁止*.chinacloudsites.cn域名的**。
