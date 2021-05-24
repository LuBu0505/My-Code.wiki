**Hybrid Connection （混合连接）** 在两个联网应用程序之间启用了双向、请求-响应和二进制流通信以及简单的数据报流。通过**混合连接**，可以实现应用部署在公网环境中，而数据库保存在本地私网环境中，他们之间通过（HCM: 混合连接器）实现双向通信。

![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-9172d96bab694151?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 工作原理

混合连接要求将中继代理部署到可以同时到达所需终结点和 Azure 的位置。 中继代理混合连接管理器 (HCM) 通过端口 443 调用 Azure 中继。 在 Web 应用站点上，应用服务基础结构还代表应用程序连接到 Azure 中继。 通过已联接的连接，应用可以访问所需的终结点。 连接使用 TLS 1.2 来确保安全，使用共享访问签名 (SAS) 密钥进行身份验证和授权。

## 问题描述

在参照设置文档 “[Azure 应用服务混合连接](https://docs.azure.cn/zh-cn/app-service/app-service-hybrid-connections#hybrid-connection-manager)” 一步一步配置好HCM(**Hybrid Connection Manager: 混合连接管理器**)后，使用数据库的IP地址作为配置的Endpoint，在HCM中显示，状态为connected，但是应用中连接DB时，出现错误。无法动过HCM的方式成功连接到DB。

**配置显示成功截图：**

 ![No alt text provided for this image](https://upload-images.jianshu.io/upload_images/26015776-1307c305219cfd2e?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**应用错误消息：**

<pre class="ql-syntax" spellcheck="false" style="box-sizing: border-box; margin: 3.2rem 0px; padding: 3.2rem; border: 0px; font-size: 1.6rem; vertical-align: baseline; background: rgb(35, 36, 31); cursor: text; counter-reset: list-1 0 list-2 0 list-3 0 list-4 0 list-5 0 list-6 0 list-7 0 list-8 0 list-9 0; color: rgb(248, 248, 242); display: block; font-family: monospace; line-height: 1.6rem; white-space: pre-wrap; overflow: visible; border-radius: 3px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">an error occured: ('HYT00', '[HYT00] [Microsoft][ODBC Driver 17 for SQL Server]Login timeout expired (0) (SQLDriverConnect)')
</pre>

## 问题解答

**客户端无法连接到其终结点的主要原因是使用 IP 地址而不是 DNS 名称指定了终结点**。 

如果应用无法访问所需的终结点，而你使用了 IP 地址，**请改为使用在运行 HCM 的主机上有效的 DNS 名称。** 另请检查 DNS 名称是否能够在运行 HCM 的主机上正确解析。** 确认运行 HCM 的主机是否与混合连接终结点建立了连接。**

**If your status says Connected but your app cannot reach your endpoint then:**

*   **make sure you are using a DNS name in your Hybrid Connection.** If you use an IP address then the required client DNS lookup may not happen. If the client running in your web app does not do a DNS lookup, then the Hybrid Connection will not work
*   **check that the DNS name used in your Hybrid Connection can resolve from the HCM host.** Check the resolution using *nslookup EndpointDNSname* where EndpointDNSname is an exact match to what is used in your Hybrid Connection definition.
*   test access from your HCM host to your endpoint using the PowerShell command *Test-NetConnection EndpointDNSname -P Port* If you cannot reach the endpoint from your HCM host then check firewalls between the two hosts including any host-based firewalls on the destination host.

## 解决办法

把配置在HCM连接中的Endpoint中改为数据库的主机名，如果是域环境，必须是完整的，可解析的DNS。（安装HCM的机器和真实的DB机器之间可以成功nslookup 且 test-netconnection 成功）

### 参考文档

**Azure 应用服务混合连接：**[https://docs.azure.cn/zh-cn/app-service/app-service-hybrid-connections#troubleshooting](https://docs.azure.cn/zh-cn/app-service/app-service-hybrid-connections#troubleshooting)

**Using Azure App Services with Hybrid Connections：**[https://www.cnblogs.com/lulight/articles/14786533.html](https://www.cnblogs.com/lulight/articles/14786533.html)
