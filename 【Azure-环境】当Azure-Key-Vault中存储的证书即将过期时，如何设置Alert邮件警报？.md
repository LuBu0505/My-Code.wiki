# 问题描述

当Azure Key Vault 中存储的证书即将过期时, 如何设置Alert邮件警报？

# 问题解答

首先，在创建完一个证书后，需要为证书添加一个“证书联系人”
![image.png](https://upload-images.jianshu.io/upload_images/26015776-fa7e0baabaf5d10f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

然后，点击证书，进入““颁发策略”设置页面，选择自动续订何警报操作。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-3ff37c4d6702eb77.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


以上两步，就可以实现Key Vault中证书过期的告警何自动轮换操作。 

### 参考资料

获取有关证书过期的通知：[https://docs.azure.cn/zh-cn/key-vault/certificates/overview-renew-certificate#get-notified-about-certificate-expiration](https://docs.azure.cn/zh-cn/key-vault/certificates/overview-renew-certificate#get-notified-about-certificate-expiration)

### 更新已存储证书的生命周期属性：[https://docs.azure.cn/zh-cn/key-vault/certificates/tutorial-rotate-certificates#update-lifecycle-attributes-of-a-stored-certificate](https://docs.azure.cn/zh-cn/key-vault/certificates/tutorial-rotate-certificates#update-lifecycle-attributes-of-a-stored-certificate)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html)

标签: [Azure Key Vault](https://www.cnblogs.com/lulight/tag/Azure%20Key%20Vault/), [Azure 环境](https://www.cnblogs.com/lulight/tag/Azure%20%E7%8E%AF%E5%A2%83/), [证书过期告警](https://www.cnblogs.com/lulight/tag/%E8%AF%81%E4%B9%A6%E8%BF%87%E6%9C%9F%E5%91%8A%E8%AD%A6/)
