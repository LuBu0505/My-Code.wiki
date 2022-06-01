# 问题描述

通过设置Java Web项目，实现在App Service For Windows环境中达到自定义4XX/5XX的页面效果

# 问题解答

第一步：在本地项目文件中打开web.xml文件 （src -> mian -> webapp -> WEB-INF -> web.xml）
![image.png](https://upload-images.jianshu.io/upload_images/26015776-9a975a7441abdcea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


第二步：在web.xml中添加 <error-page> 内容
![image.png](https://upload-images.jianshu.io/upload_images/26015776-1cc6110ef47531e9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


第三步：编写自定义403,404,500页面并放置在src->main->webapp目录中
![image.png](https://upload-images.jianshu.io/upload_images/26015776-6ae208869ae0b0c2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


第四步：部署项目到App Service

#### 验证访问不存在的URL显示效果为：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-e647d9cc6e31ca96.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [Tomcat自定义4xx/5xx页面](https://www.cnblogs.com/lulight/tag/Tomcat%E8%87%AA%E5%AE%9A%E4%B9%894xx%2F5xx%E9%A1%B5%E9%9D%A2/)
