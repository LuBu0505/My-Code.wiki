# 问题描述

使用China Azure，通过Azure CLI 创建AAD组报错，提示权限不足 Insufficient privileges to complete the operation
```
# 使用这个登录：
az login --service-principal --username xxx--password xxx--tenant xxx 

#执行 az ad group create
az ad group create --display-name GroupTestAdministrator --mail-nickname azuretest 
```
![image](https://upload-images.jianshu.io/upload_images/26015776-02fb063d8b313cba.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 问题解决

为了查看更完整的错误信息，在 az ad group create 命令中添加 --debug 参数，用于输出完整的日志信息：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-240f3bc94fbc519b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
查看以上错误日志，最主要的信息是在请求接口 **https://graph.chinacloudapi.cn** 时，报错403。而 graph.chinacloudapi.cn 是使用的旧的Azure AD Graph终结点。现在新的为 Microsoft Graph（**https://microsoftgraph.chinacloudapi.cn/**）。

> Azure Active Directory (Azure AD) Graph 已弃用，将于近期停用。 作为此弃用路径的一部分，现在已禁用通过Azure 门户向应用注册添加 Azure AD Graph 权限。
> 
> **为应用注册配置所需的 Azure AD Graph 权限：[https://learn.microsoft.com/zh-cn/graph/migrate-azure-ad-graph-configure-permissions](https://learn.microsoft.com/zh-cn/graph/migrate-azure-ad-graph-configure-permissions)**

![image.png](https://upload-images.jianshu.io/upload_images/26015776-57cf81c3ebc38c82.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
所以，根据此文的介绍，如要继续使用 az ad group create  创建AD Group，可以修改注册应用的**清单**权限，来实现赋权。详细步骤见：[https://learn.microsoft.com/zh-cn/graph/migrate-azure-ad-graph-configure-permissions#option-2-update-the-application-manifest-on-the-azure-portal](https://learn.microsoft.com/zh-cn/graph/migrate-azure-ad-graph-configure-permissions#option-2-update-the-application-manifest-on-the-azure-portal) 

### 第一步：获取到AAD应用 `Windows Azure Active Directory` 或 `00000002-0000-0000-c000-000000000000 下的所有Role ID。`

通过Azure CLI指令: **az ad sp show --id 00000002-0000-0000-c000-000000000000 , 过滤出结果zhozho能够的 Role ID。**

**![image](https://upload-images.jianshu.io/upload_images/26015776-c8e092ef67757c20.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)** 

### 第二步: 在AAD的注册应用中，通过清单，找到requiredResourceAccess，将 00000002-0000-0000-c000-000000000000 中获取的所有权限，以下表的方式 添加到当前 注册应用的清单中。
```
"requiredResourceAccess": [
        {
            "resourceAppId": "00000002-0000-0000-c000-000000000000",
            "resourceAccess": [
                {
                    "id": "a42657d6-7f20-40e3-b6f0-cee03008a62a",
                    "type": "Scope"
                },
                {
                    "id": "5778995a-e1bf-45b8-affa-663a9f3f4d04",
                    "type": "Scope"
                },
                {
                    "id": "78c8a3c8-a07e-4b9e-af1b-b5ccab50a175",
                    "type": "Scope"
                },
                {
                    "id": "6234d376-f627-4f0f-90e0-dff25c5211a3",
                    "type": "Scope"
                },
                {
                    "id": "970d6fa6-214a-4a9b-8513-08fad511e2fd",
                    "type": "Scope"
                },
                {
                    "id": "311a71cc-e848-46a1-bdf8-97ff7156d8e6",
                    "type": "Scope"
                },
                {
                    "id": "c582532d-9d9e-43bd-a97c-2667a28ce295",
                    "type": "Scope"
                },
                {
                    "id": "cba73afc-7f69-4d86-8450-4978e04ecd1a",
                    "type": "Scope"
                },
                {
                    "id": "5778995a-e1bf-45b8-affa-663a9f3f4d04",
                    "type": "Role"
                },
                {
                    "id": "78c8a3c8-a07e-4b9e-af1b-b5ccab50a175",
                    "type": "Role"
                }
            ]
        },
        {
            "resourceAppId": "00000003-0000-0000-c000-000000000000",
            "resourceAccess": [
                {
                    "id": "8b010b06-ce5b-41ce-bc8b-fa9acdb14371",
                    "type": "Scope"
                }
            ]
        }
    ],
``` 

## 参考资料

**更新Azure 门户上的应用程序清单 :** [https://learn.microsoft.com/zh-cn/graph/migrate-azure-ad-graph-configure-permissions#option-2-update-the-application-manifest-on-the-azure-portal](https://learn.microsoft.com/zh-cn/graph/migrate-azure-ad-graph-configure-permissions#option-2-update-the-application-manifest-on-the-azure-portal)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 环境】](https://www.cnblogs.com/lulight/category/1835088.html), [【Azure Developer】](https://www.cnblogs.com/lulight/category/1869662.html)

标签: [Timer Trigger不能多实例运行](https://www.cnblogs.com/lulight/tag/Timer%20Trigger%E4%B8%8D%E8%83%BD%E5%A4%9A%E5%AE%9E%E4%BE%8B%E8%BF%90%E8%A1%8C/), [az ad group create](https://www.cnblogs.com/lulight/tag/az%20ad%20group%20create/), [Azure AD Graph终结点](https://www.cnblogs.com/lulight/tag/Azure%20AD%20Graph%E7%BB%88%E7%BB%93%E7%82%B9/), [（https://microsoftgraph.chinacloudapi.cn/）](https://www.cnblogs.com/lulight/tag/%EF%BC%88https%3A%2F%2Fmicrosoftgraph.chinacloudapi.cn%2F%EF%BC%89/), [https://graph.chinacloudapi.cn](https://www.cnblogs.com/lulight/tag/https%3A%2F%2Fgraph.chinacloudapi.cn/)
