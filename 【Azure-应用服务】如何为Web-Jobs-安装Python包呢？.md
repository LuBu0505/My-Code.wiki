# 问题描述
WebJobs 怎么安装Python包？

# 问题解答

### 第一步：登录到App Service的高级管理工具(Kudu：https://<webappname>.scm.chinacloudsites.cn）

### 第二步：点击Site Extension， 搜索 Python，选择需要的版本进行安装
![image](https://upload-images.jianshu.io/upload_images/26015776-6c6bc2e82c2aca44.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 第三步：第二步安装完成后，点击Kudu目录进入Debug Console页面(CMD), 如安装 tornado 包，使用 pip install tornado 执行安装
![image](https://upload-images.jianshu.io/upload_images/26015776-b78db9d23b3d49ea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 第四步：在当前目录 Lib\site-packages中检查 tornado 包是否存在

### 参考文档

**Running Python Webjob on Azure App Services using non-default python version：** [https://azureossd.github.io/2016/12/09/running-python-webjob-on-azure-app-services-using-non-default-python-version/](https://azureossd.github.io/2016/12/09/running-python-webjob-on-azure-app-services-using-non-default-python-version/)

**创建计划的 Web 作业：** [https://docs.microsoft.com/zh-cn/azure/app-service/webjobs-create#CreateScheduledCRON](https://docs.microsoft.com/zh-cn/azure/app-service/webjobs-create#CreateScheduledCRON)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [Azure Developer](https://www.cnblogs.com/lulight/tag/Azure%20Developer/), [Python Install Package](https://www.cnblogs.com/lulight/tag/Python%20Install%20Package/), [Web Jobs 安装Python包](https://www.cnblogs.com/lulight/tag/Web%20Jobs%20%E5%AE%89%E8%A3%85Python%E5%8C%85/)
