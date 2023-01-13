# 问题描述

在使用 Github Action  -**  Azure/login@v1** 的插件时候，登录中国区Azure遇见了问题。

![image](https://upload-images.jianshu.io/upload_images/26015776-2cead85bb1337207.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**Login YAML 内容：**
```
 - name: 'Login via Azure CLI'
      uses: Azure/login@v1.4.6
      with:
        creds: ${{ secrets.AZURE_CREDENTIALS }}
        environment: AzureChinaCloud
```

那么是否有其他的代替方案呢？

# 问题解答

**有的。可以通过直接使用 az login 命令来登录。 **

如果是使用 用户名和密码的方式登录，可以使用如下命令：
```
az login -u <user name> -p <password> 
```

如果是使用 Azure AD的注册应用方式登录，可以使用如下命令：
```
az login --service-principal -u 'Service Principal client id' -p ' Secret Value ' --tenant 'Tenant ID'
```

**完整的替代 Azure/login@v1.4.6 插件的 YAML内容为:**
```
  - name: 'azure login and set subscriptions'
      run: | az cloud set --name AzureChinaCloud
          az login -u <user name> -p <password>
          #az login --service-principal -u 'Service Principal client id' -p ' Secret Value ' --tenant 'Tenant ID'
          az account set --subscription "your subscription"
```

### 参考资料

**Set up Secrets in GitHub Action workflows: **[https://github.com/Azure/actions-workflow-samples/blob/master/assets/create-secrets-for-GitHub-workflows.md](https://github.com/Azure/actions-workflow-samples/blob/master/assets/create-secrets-for-GitHub-workflows.md)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html), [【Azure Developer】](https://www.cnblogs.com/lulight/category/1869662.html)

标签: [Azure/login@v1](https://www.cnblogs.com/lulight/tag/Azure%2Flogin%40v1/), [az login --service-principal -u](https://www.cnblogs.com/lulight/tag/az%20login%20--service-principal%20-u/), [az login -u <user name="" style="margin: 0px; padding: 0px;">-p <password style="margin: 0px; padding: 0px;"></password></user>](https://www.cnblogs.com/lulight/tag/az%20login%20-u%20%3Cuser%20name%3E%20-p%20%3Cpassword%3E/), [No Subscriptions found for ***](https://www.cnblogs.com/lulight/tag/No%20Subscriptions%20found%20for%20%2A%2A%2A/)
