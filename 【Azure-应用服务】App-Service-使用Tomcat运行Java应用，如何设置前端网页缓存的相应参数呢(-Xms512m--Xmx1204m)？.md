# 问题描述

App Service 使用Tomcat运行Java应用，如何设置前端网页缓存的相应参数呢(-Xms512m -Xmx1204m)？

# 问题回答

App Service在Windows的环境中，支持两种方式配置Java应用的参数。

一：在App Service的配置页面，添加名为 JAVA_OPTS 和 CATALINA_OPTS的启动参数，应用服务在启动时，会将此设置作为环境变量传递给 Java 运行时。
![image](https://upload-images.jianshu.io/upload_images/26015776-aa980ee920444a93.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

二：进入App Service的高级管理工具（Kudu：https://<your app service name>.scm.chinacloudsites.cn/）页面，修改或添加Web.config。在文件中配置JAVA_OPTS 和CATALINA_OPTS 参数
![image](https://upload-images.jianshu.io/upload_images/26015776-0467875457082fc4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <handlers>
      <add name="httpPlatformHandler" path="*" verb="*" modules="httpPlatformHandler" resourceType="Unspecified" />
    </handlers>
    <httpPlatform processPath="% AZURE_TOMCAT90_HOME %\bin\startup.bat" arguments="">
      <environmentVariables>
 <environmentVariable name="CATALINA_OPTS" value="-Dport.http=%HTTP_PLATFORM_PORT%" />
        <environmentVariable name="JAVA_OPTS" value="-Djava.net.preferIPv4Stack=true -Xms512m -Xmx1024m -XX:PermSize=128m -XX:MaxPermSize=256m" />
      </environmentVariables>
    </httpPlatform>
  </system.webServer>
</configuration>
```

### 参考文档

**为 Azure 应用服务配置 Java 应用:** [https://docs.microsoft.com/zh-cn/azure/app-service/configure-language-java?pivots=platform-linux#customization-and-tuning](https://docs.microsoft.com/zh-cn/azure/app-service/configure-language-java?pivots=platform-linux#customization-and-tuning)
