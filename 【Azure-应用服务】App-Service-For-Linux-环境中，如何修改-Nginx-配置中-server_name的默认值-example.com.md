# 问题描述
在App Service for Linux环境中，部署PHP应用，使用Nginx服务器。因为PHP应用中所有静态资源的URL使用的默认域名为 https://example.com:8080 开头，所以需要在Nginx中配置域名转换，而如果使用Apache则免配置。 所以，当使用Nginx的时候，需要修改配置，在 /etc/nginx/sites-enabled/default 文件中添加 server_name : xxxxxxx.com # <对应域名>

通过添加在wwwroot根目录中添加一个测试Server Name的文件，验证发现，App Service For Linux的环境中，Server Name就是默认的example.com。

### 测试Server Name文件内容：
```
<?php 
$url = "https://" . $_SERVER['SERVER_NAME']; 
echo $url; 
header("location: $url");
```

# 解决方式

**1）自定义Nginx配置文件 ，自定server_name **
![image.png](https://upload-images.jianshu.io/upload_images/26015776-50f78772994f5ef6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


**2）把自定义Nginx配置文件上传到 /home/site/wwwroot ****文件中，可以通过FTP或者其他部署方式，也可以和PHP代码文件一起部署。**

**3）在Configuration 页面通过设置启动命令，把自定义Nginx文件复制到 `/etc/nginx/sites-enabled/default/home/default 目录中，重启Nginx服务。`**
```
cp /home/site/wwwroot/default  /etc/nginx/sites-enabled/default; service nginx restart
```
![image.png](https://upload-images.jianshu.io/upload_images/26015776-2ee169645fe3d845.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
访问站点即可得到正确的域名：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-47952503f8d7ef23.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [App Service for Linux](https://www.cnblogs.com/lulight/tag/App%20Service%20for%20Linux/), [Linux VM](https://www.cnblogs.com/lulight/tag/Linux%20VM/), [PHP Server_Name](https://www.cnblogs.com/lulight/tag/PHP%20Server_Name/), [example.com](https://www.cnblogs.com/lulight/tag/example.com/)
