# 问题描述

是否有直接方法将Azure Key Vault中的机密名称/机密值导出，保存为一个文件呢？
![image.png](https://upload-images.jianshu.io/upload_images/26015776-9c6e4e67be7730ad.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答

Azure Key Vault 没有直接提供Secret 导出文件(如xlsx格式）的方式或者工具。不过可以通过SDK将Secret列举出来并获取到所有的密钥对，保存为所需要的文件格式。在Secrets页面即有各种语言的示例代码。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-7fc0e10393e43c1b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

Python Get/Set Secrets: [https://docs.azure.cn/zh-cn/key-vault/secrets/quick-create-python?tabs=azure-cli](https://docs.azure.cn/zh-cn/key-vault/secrets/quick-create-python?tabs=azure-cli)

listPropertiesOfSecrets ： [https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/keyvault/azure-security-keyvault-secrets/src/samples/java/com/azure/security/keyvault/secrets/ListOperations.java](https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/keyvault/azure-security-keyvault-secrets/src/samples/java/com/azure/security/keyvault/secrets/ListOperations.java)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
