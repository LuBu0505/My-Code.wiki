# 问题描述
App Service 的.NET Version选择为.NET6，是否可以同时支持运行ASP.NET V4.8的应用呢？
![image](https://upload-images.jianshu.io/upload_images/26015776-560db2438f60e3f9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题解答

答案是可以的，Azure App Service .NET可以同时支持多种.NET框架。因为在Azure App Service Window 环境中，已经安装了所有的版本SDK。

可以在Azure门户上的高级工具(Kudu:*https://<yourappservicename>.scm.chinacloudsites.cn/*)中的 Debug Console->CMD,  进入到D:\Program Files\dotnet\sdk目录 或者 D:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\ 目录，就可以查看到平台目前支持的版本号。
```
#查看 ASP.NET SDK版本文件
dir "D:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\"

#查看 .NET Core 版本信息
dir "C:\Program Files\dotnet\sdk"
#或者 dotnet --info
```
## 测试动画
![image](https://upload-images.jianshu.io/upload_images/26015776-560f8e91fde5e102.gif?imageMogr2/auto-orient/strip)

PS: 如果要同时部署多个应用，需要通过 *虚拟目录 *把不同的应用分别部署到不同目录下即可。*（参考以往博文：[https://www.cnblogs.com/lulight/p/15778747.html](https://www.cnblogs.com/lulight/p/15778747.html)）*
![image](https://upload-images.jianshu.io/upload_images/26015776-356853c4157268dd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考文档

**显示受支持的 .NET Core 运行时版本：**[https://docs.azure.cn/zh-cn/app-service/configure-language-dotnetcore?pivots=platform-windows#show-supported-net-core-runtime-versions](https://docs.azure.cn/zh-cn/app-service/configure-language-dotnetcore?pivots=platform-windows#show-supported-net-core-runtime-versions)

**显示受支持的 .NET Framework 运行时版本：**[https://docs.azure.cn/zh-cn/app-service/configure-language-dotnet-framework](https://docs.azure.cn/zh-cn/app-service/configure-language-dotnet-framework)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [.NET版本问题支持](https://www.cnblogs.com/lulight/tag/.NET%E7%89%88%E6%9C%AC%E9%97%AE%E9%A2%98%E6%94%AF%E6%8C%81/)
