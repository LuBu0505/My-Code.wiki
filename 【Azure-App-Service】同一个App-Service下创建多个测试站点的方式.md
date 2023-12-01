# 问题描述

在一个App Service中，部署多个应用，每个应用相互独立，类似与IIS中在根目录下创建多个子应用的情况。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-f44ae4cd455e3ae2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

可以的。通过App Service Configuration页面，添加virtual application，站点链接即对应的virtual path， 在virtual path下上传应用部署包
![image.png](https://upload-images.jianshu.io/upload_images/26015776-c595f9a829df59bf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


具体操作可以参考：[https://learn.microsoft.com/en-us/archive/blogs/tomholl/deploying-multiple-virtual-directories-to-a-single-azure-website](https://learn.microsoft.com/en-us/archive/blogs/tomholl/deploying-multiple-virtual-directories-to-a-single-azure-website)



> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
