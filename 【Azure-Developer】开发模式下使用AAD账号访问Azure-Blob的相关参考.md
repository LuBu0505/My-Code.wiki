# 问题描述

开发模式下使用AAD账号访问Azure Blob的流程参考文件

# 问题解答

## 第一步：先在AAD中注册一个APP，步骤可参考：
将应用程序注册到 Microsoft 标识平台 ：[https://docs.azure.cn/zh-cn/active-directory/develop/quickstart-register-app#register-an-application](https://docs.azure.cn/zh-cn/active-directory/develop/quickstart-register-app#register-an-application) 

将应用程序注册到 Azure AD 租户 ：[https://docs.azure.cn/zh-cn/storage/common/storage-auth-aad-app?toc=%2Fstorage%2Fblobs%2Ftoc.json&tabs=dotnet#register-your-application-with-an-azure-ad-tenant](https://docs.azure.cn/zh-cn/storage/common/storage-auth-aad-app?toc=%2Fstorage%2Fblobs%2Ftoc.json&tabs=dotnet#register-your-application-with-an-azure-ad-tenant)
![image](https://upload-images.jianshu.io/upload_images/26015776-71d2297d8c800260.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 
第二步：在API Permissions界面中添加Azure 存储相关权限，可参考：
[https://docs.azure.cn/zh-cn/storage/common/storage-auth-aad-app?toc=%2Fstorage%2Fblobs%2Ftoc.json&tabs=dotnet#grant-your-registered-app-permissions-to-azure-storage；](https://docs.azure.cn/zh-cn/storage/common/storage-auth-aad-app?toc=%2Fstorage%2Fblobs%2Ftoc.json&tabs=dotnet#grant-your-registered-app-permissions-to-azure-storage%EF%BC%9B)

[![image](https://upload-images.jianshu.io/upload_images/26015776-77588df7f5de9ba0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)](https://docs.azure.cn/zh-cn/storage/common/storage-auth-aad-app?toc=%2Fstorage%2Fblobs%2Ftoc.json&tabs=dotnet#grant-your-registered-app-permissions-to-azure-storage%EF%BC%9B) 

## 第三步：在Certificates & Secrets 界面为APP添加凭据，凭据可以为证书或者客户端密码，可参考：

[https://docs.azure.cn/zh-cn/active-directory/develop/quickstart-register-app#add-credentials](https://docs.azure.cn/zh-cn/active-directory/develop/quickstart-register-app#add-credentials)

[![image](https://upload-images.jianshu.io/upload_images/26015776-a6a27a4949ae711e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)](https://docs.azure.cn/zh-cn/active-directory/develop/quickstart-register-app#add-credentials) 

## 第四步：在目标Storage Account资源为APP分配Azure角色以使APP能够访问Blob数据，可参考：

[https://docs.azure.cn/zh-cn/storage/blobs/assign-azure-role-data-access?tabs=portal](https://docs.azure.cn/zh-cn/storage/blobs/assign-azure-role-data-access?tabs=portal)

> 要使用 Azure AD 凭据访问 Azure 门户中的 blob 数据，用户必须具有以下角色分配：
> 
> *   数据访问角色，例如“存储 Blob 数据读取者”或“存储 Blob 数据参与者”
> *   至少分配 Azure 资源管理器“读取者”角色

## 
第五步：程序代码中获取用于授权的访问令牌

*   通过客户端密码获取可参考：[https://docs.azure.cn/zh-cn/storage/common/identity-library-acquire-token?toc=%2Fstorage%2Fblobs%2Ftoc.json#get-an-access-token-for-authorization](https://docs.azure.cn/zh-cn/storage/common/identity-library-acquire-token?toc=%2Fstorage%2Fblobs%2Ftoc.json#get-an-access-token-for-authorization)；
*   通过证书可参考：[https://docs.azure.cn/zh-cn/active-directory/develop/active-directory-certificate-credentials](https://docs.azure.cn/zh-cn/active-directory/develop/active-directory-certificate-credentials)；

![image](https://upload-images.jianshu.io/upload_images/26015776-17b56159858dd4c1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

*【END】*

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html), [【Azure Developer】](https://www.cnblogs.com/lulight/category/1869662.html), [【Azure 存储服务】](https://www.cnblogs.com/lulight/category/1906904.html)

标签: [开发模式下使用AAD账号访问Azure Blob的相关参考](https://www.cnblogs.com/lulight/tag/%E5%BC%80%E5%8F%91%E6%A8%A1%E5%BC%8F%E4%B8%8B%E4%BD%BF%E7%94%A8AAD%E8%B4%A6%E5%8F%B7%E8%AE%BF%E9%97%AEAzure%20Blob%E7%9A%84%E7%9B%B8%E5%85%B3%E5%8F%82%E8%80%83/)
