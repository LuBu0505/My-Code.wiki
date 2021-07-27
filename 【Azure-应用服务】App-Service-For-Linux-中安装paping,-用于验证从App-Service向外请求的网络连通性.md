## 问题描述

App Service For Linux 中安装paping的操作步骤

## 解决步骤

1） 登录App Service的Kudu站点，点击Bash
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-8bfde9a682fb7997?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2）使用命令下载paping压缩文件：#wget [https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/paping/paping_1.5.5_x86-64_linux.tar.gz](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fstorage.googleapis.com%2Fgoogle-code-archive-downloads%2Fv2%2Fcode.google.com%2Fpaping%2Fpaping_1.5.5_x86-64_linux.tar.gz&data=04%7C01%7Cbulu%40microsoft.com%7C9ff98628550346294e0608d950131982%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637628865340945099%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=KIOVYrCyO2ibDgZV8Q8JsbB%2FECdOZhDPdZSP46UVtKA%3D&reserved=0)

3）解压并使用 #tar zxvf paping_1.5.5_x86-64_linux.tar.gz
```
wget https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/paping/paping_1.5.5_x86-64_linux.tar.gz

tar zxvf paping_1.5.5_x86-64_linux.tar.gz

###使用时注意的参数：
•  -p, --port N 指定被测试服务的 TCP 端口（必须）；
•  -t, --timeout   指定超时时长，单位为毫秒，默认值为 1000；
•  -c, --count N   指定测试次数。

###如：
./paping -p 80 -c 500 www.azure.cn
```
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-97e9c3f18fde30a3?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 附录一：App Service 默认安装了tcpping命令，所以也可以使用 tcpping 来验证一个 URL是否可以 ping通
 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-66914048657cc47e?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

tcpping www.cisco.com

### 参考资料

使用 PsPing & PaPing 进行 TCP 端口连通性测试：[https://docs.azure.cn/zh-cn/articles/azure-operations-guide/virtual-network/aog-virtual-network-tcp-psping-paping-connectivity#%E4%B8%8B%E8%BD%BD%E5%92%8C%E5%AE%89%E8%A3%85-1](https://docs.azure.cn/zh-cn/articles/azure-operations-guide/virtual-network/aog-virtual-network-tcp-psping-paping-connectivity#%E4%B8%8B%E8%BD%BD%E5%92%8C%E5%AE%89%E8%A3%85-1)

tcpping: [http://www.vdberg.org/~richard/tcpping.html](http://www.vdberg.org/~richard/tcpping.html)
