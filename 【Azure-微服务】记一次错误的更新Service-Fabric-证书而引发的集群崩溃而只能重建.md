# 问题描述

错误的操作步骤：

1）更新Service Fabric 的证书，制定了次要证书(Secondary)，但是只修改了Service Fabric Cluster证书，而没有指定VMSS(虚拟机规模集）的证书

2）在Azure Service  Fabric 的门户中的Certificates页面，点击主从切换后，发现_Node_0就Down

3）[错误步骤] 为了解决#2的问题，把当前的SF通过ARM模板重新部署了一次，导致问题严重，所有Node都Down了，这时候，Service Fabric Explorer工具还是可以打开的

4)  重启了VMSS，发现问题更加严重，Service Fabric Explorer也无法打开

# 问题分析

面对以上的问题，因为集群已经损坏，无法连接到Service Fabric Explorer上查看Eorror/Waining信息，所以最快的办法就是**新建Service Fabric Cluster**，在新建Cluster的时候同时就选择新证书。

## 正确的替换证书的步骤

使用ARM Teamplate修改证书：（[Service Fabric, 使用ARM Template方式来更新SF集群的证书(Renew SF Certificate) ](https://www.cnblogs.com/lulight/p/14489641.html)）

使用PowerShell命令修改证书：（[因证书过期导致Service Fabric集群挂掉（升级无法完成，节点不可用）](https://www.cnblogs.com/lulight/p/13860633.html)）

## 如果替换证书后，打开Service Fabric Explorer出现“证书无效错误”
![image](https://upload-images.jianshu.io/upload_images/26015776-01afcb43bfb48007.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

出现该问题的原因是：

1.  本地安装的证书与Service Fabric Explorer的域名不一致所致，但是他们的签名Thumbprint (指证书中的Thumbprint 和在SF Cluster中配置的Thumbprint )一样。
2.  这个报错并不会影响Service Fabric 运行，可以忽略。
