# 问题描述
怎样关闭Azure Service Fabric服务呢？在Azure门户上没有找到 Stop 按钮。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-13129dd9ec6c3f91.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题回答
Azure Service Fabric 默认是无法停止的，可以删除。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-5a110bff2620c054.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

虽然可以在VMSS（运行Service Fabric的虚拟机集群中停止所有的VM，但是这样做很容易会导致Azure Service Fabric出问题，所以不建议轻易做这个操作的。

所以最好的办法是当不需要再使用时，删除整个Fabric服务。
