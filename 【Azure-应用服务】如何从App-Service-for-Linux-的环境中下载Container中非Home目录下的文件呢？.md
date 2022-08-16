# 问题描述

在App Service for Linux的环境中，我们能通过SSH进入到Container的环境中，并且可以通过在kudu站点的URL后面添加 /newui 打开一个适用于Linux环境的Kudu图形化页面，在其中，可以通过File Manager来查看/Home目录下的文件，并且可以通过下载图标进行下载。如下：

新kudu的URL为：https://<your app service name>.scm.chinacloudsites.cn/newui
![image.png](https://upload-images.jianshu.io/upload_images/26015776-a2c7e187d2d76a96.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


但是，如果是Container运行时产生在非/home目录中的文件，在File Manager界面却无法显示？那么有什么办法可以把Container中的文件下载到本地呢？

# 问题解答

其实方法很简单，就是把文件复制到/home目录中，然后在通过 /newui 中的File Manager页面下载。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-d6715aed328f9d65.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如以上截图中，需要把一个json文件从 running/api中下载到本地。操作步骤为：

1） 首先，进入SSH窗口，在 /running/api目录中 cp 一个json文件到 /home/log目录下。 命令为： cp logic.auth.deps.json /home/log/logic.auth.deps.json

2） 然后，通过 ls /home/log/ 命令查看文件是否已经存在。 命令为： ls /home/log/

3） 最后，通过 NEWUI 页面，在 File Manager页面中找到log目录，然后点击左侧下载图标。

***[END]***

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/), [App Service for Container](https://www.cnblogs.com/lulight/tag/App%20Service%20for%20Container/), [App Service for Linux](https://www.cnblogs.com/lulight/tag/App%20Service%20for%20Linux/), [下载Container中的文件。SSH](https://www.cnblogs.com/lulight/tag/%E4%B8%8B%E8%BD%BDContainer%E4%B8%AD%E7%9A%84%E6%96%87%E4%BB%B6%E3%80%82SSH/)
