# 问题描述

在前两篇文章中，创建了Disk + PV + PVC + POD 方案后，并且进入POD中增加文件。

1.  [【Azure K8S | AKS】在AKS集群中创建 PVC(PersistentVolumeClaim)和 PV(PersistentVolume) 示例](https://www.cnblogs.com/lulight/p/17604441.html)
2.  [【Azure K8S|AKS】进入AKS的POD中查看文件，例如PVC Volume Mounts使用情况](https://www.cnblogs.com/lulight/p/17606966.html)

但是，当预定的文件夹已经被占用满之后，如何在不丢失旧文件，及不影响Pod的正常运行情况下，如何处理增加文件夹容量呢？
![image.png](https://upload-images.jianshu.io/upload_images/26015776-e75371b00dc857b3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
例如：在创建一个简单的 txt文件时，就出现了 sh: write error: No space left on device 错误消息。 

# 问题解答

在AKS的官方文档中，介绍了使用 kubectl patch pvc指令来修改Storage Size，此处根据文档指引进行修改。 引用文档地址：[https://docs.azure.cn/zh-cn/aks/azure-disk-csi#resize-a-persistent-volume-without-downtime](https://docs.azure.cn/zh-cn/aks/azure-disk-csi#resize-a-persistent-volume-without-downtime)

```
**##示例指令：** 
## Windows 窗口
kubectl patch pvc test-pvc-001 --type merge --patch '{\"spec\": {\"resources\": {\"requests\": {\"storage\": \"300Gi\"}}}}'
 
## 或其他：
kubectl patch pvc test-pvc-001 --type merge --patch '{"spec": {"resources": {"requests": {"storage": "300Gi"}}}}'
```

## 第一步：获取需要修改的PVC名称及当前状态
```
kubectl get pvc

kubectl get pv
```
![image.png](https://upload-images.jianshu.io/upload_images/26015776-70b4268173b67fd2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


PS: 需要查看挂载在POD后，文件夹的使用情况，请使用：kubectl exec -it <mypod-pv-pvc-test> -- df -h </mnt/testazure> 

## 第二步：执行 kubectl patch pvc 指令

执行：kubectl patch <pvc test-pvc-001> --type merge --patch '{\"spec\": {\"resources\": {\"requests\": {\"storage\": \"300Gi\"}}}}' 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-e9d192d0263a1617.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


 PS: 在没有对JSON内容中引号（"）进行转换时，报错：Error from server (BadRequest): error decoding patch: invalid character 's' looking for beginning of object key string

## 第三步：查看结果

查看PV, PVC中的Capacity（容量）是否修改为300Gi。并且查看AKS 门户上的Disk资源，是否已经修改到300Gi。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-f4531bf7b46ee6f0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


查看POD中，Mount目录的使用情况：kubectl exec -it <mypod-pv-pvc-test> -- df -h </mnt/testazure> 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-178735752f56a9dd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


修改成功。容量增大！

## 附录：修改PVC的容量只能增大，不能减小

目前不支持收缩PVC。 尝试修补大小小于当前大小的现有 PVC 会导致以下错误消息：`The persistentVolumeClaim "pvc-xxxxxxxx" is invalid: spec.resources.requests.storage: Forbidden: field can not be less than previous value.`

## 附录：在Linux中创建大Size文件的快速命令

#  dd if=/dev/zero of=500M.file bs=10M count=50

#  bs=10M表示每一次读写10MB数据，count=50表示读写 50次，这样就指定了生成文件的大小为500M。 
![image.png](https://upload-images.jianshu.io/upload_images/26015776-fed383ea57e7b687.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 参考资料

在不停机的情况下，调整永久性卷的大小 : [https://docs.azure.cn/zh-cn/aks/azure-disk-csi#resize-a-persistent-volume-without-downtime](https://docs.azure.cn/zh-cn/aks/azure-disk-csi#resize-a-persistent-volume-without-downtime)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
