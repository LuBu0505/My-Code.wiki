## 问题描述

使用 Azure 虚拟网络，Azure APIM 可以管理无法通过 Internet 访问的 API，达到以保护企业内部的后端API的目的。在虚拟网络中，启用网络安全组(**NSG：Network Security Group**)来控制出站，入站的端口，我们可以形象的把它比喻成一道门，需要满足条件的流量才能通过这道安全的大门。

通过安全大门以后，我们就需要有路，才能达到目的。而默认的网络路径由Azure的骨干网络控制，如果需要通过公司自己的防火墙（Azure Firewall或企业自己的防火墙）。在虚拟网络中，通过路由表(Route Table)来指定下一跳（Next Pod），通过使用**0.0.0.0/0**的配置方式(**UDRs:**user-defined routes)，把虚拟网络中的所有流量都导入并经过防火墙。实现企业级的安全保护。

以上两句总结起来就是：**NSG是门，UDR是路。解决方案架构图为：**
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-9aac44e3b8e4ad56.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

但是，在搭建APIM VNET时候，却遇见了各种各样的错误。

**1）因为NSG的缘故，必须的端口不通。导致APIM的网络连接状态“Network connectivity status”页面中状态显示为 Error**
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-f0b68c6ea7be0ae5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**2）因为配置了自定义路由(UDR), 导致了APIM页面中的APIs，Repository等页面错误，且门户一直弹出Failed to connect to management endpoint错误消息**
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-298b6736c3da1bcb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 问题分析

首先：以上的两个问题，都可以在" [**如何将 Azure API 管理与虚拟网络配合使用：常见网络配置问题**](https://docs.azure.cn/zh-cn/api-management/api-management-using-with-vnet#common-network-configuration-issues) "一文中找到答案。

### 问题一端口问题：添加上文档中所列出的所有必要端口，就可以实现网络连接状态全部Success的状态。

**API 管理所需的端口：**可以使用 [网络安全组](https://docs.azure.cn/zh-cn/virtual-network/network-security-groups-overview)控制其中部署了 API 管理的子网的入站和出站流量。 如果其中的任一端口不可用，API 管理可能无法正常工作且不可访问。 将 API 管理与 VNET 配合使用时，另一个常见的错误配置问题是阻止了这些端口中的一个或多个。

VNET 中托管 APIM服务实例时，将使用下表中的端口。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-61e14ca6f75bfb3a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

配置完成NSG后，一定要记住，在APIM中去**Apply Network Configration，**以实现网络配置双边同步。 
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-25c1029d9ed9f55a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 问题二自定义路由问题：情况要复杂一些。需要开启服务终结点，在路由表中放行所在中国区的IP地址（[控制平面 IP 地址](https://docs.azure.cn/zh-cn/api-management/api-management-using-with-vnet#control-plane-ip-addresses)）

> **使用 Express Route 或网络虚拟设备强制隧道流量发往本地防火墙：**客户的常用配置是定义自己的默认路由 (0.0.0.0/0)，强制来自 API 管理所委托子网的所有流量流经本地防火墙或流向网络虚拟设备。 此流量流一定会中断与 Azure API 管理的连接，因为出站流量会在本地被阻止，或者通过“网络地址转换”功能发送到不再与各种 Azure 终结点一起工作的一组无法识别的地址。

此解决方案要求执行以下三项操作：

**第一项：**在部署 API 管理服务的子网上启用服务终结点。 需为 Azure SQL、Azure 存储、Azure 事件中心和 Azure 服务总线启用[服务终结点](https://docs.azure.cn/zh-cn/virtual-network/virtual-network-service-endpoints-overview)。 直接从 API 管理委托的子网启用这些服务的终结点可以让它们使用 Azure 主干网络，为服务流量提供优化的路由。 如果将服务终结点与强制隧道 API 管理配合使用，则不会将上述 Azure 服务流量进行强制隧道传输。 其他 API 管理服务依赖项流量会通过强制隧道重定向，不能丢失，否则 API 管理服务会功能失常。
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-db8370df216f6a33.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**第二项：**所有控制平面流量（从 Internet 到 API 管理服务的管理终结点）都会通过特定的一组由 API 管理托管的入站 IP 进行路由。 当流量被强制进行隧道传输时，响应不会对称地映射回这些入站源 IP。 为了克服此限制，我们需要添加以下用户定义的路由 ([UDR](https://docs.azure.cn/zh-cn/virtual-network/virtual-networks-udr-overview))，通过将这些主机路由的目标设置为“Internet”来将流量传回 Azure。 用于控制平面流量的入站 IP 集是记录在案的[控制平面 IP 地址](https://docs.azure.cn/zh-cn/api-management/api-management-using-with-vnet#control-plane-ips)
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-b200e0dcea88689f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**第三项：**对于被强制进行隧道传输的其他 API 管理服务依赖项，*应该有一种方法来解析主机名并访问该终结点。 其中包括：*

*   **指标和运行状况监视**：到 Azure 监视终结点的出站网络连接，可在内网中解析，这些 URL 在 AzureMonitor 服务标记下表示，用于网络安全组。

1.  mooncake.warmpath.chinacloudapi.cn
2.  global.prod.microsoftmetrics.com（新增）
3.  shoebox2.prod.microsoftmetrics.com（新增）
4.  shoebox2-red.prod.microsoftmetrics.com
5.  shoebox2-black.prod.microsoftmetrics.com
6.  shoebox2-red.shoebox2.metrics.nsatc.net
7.  shoebox2-black.shoebox2.metrics.nsatc.net
8.  prod3.prod.microsoftmetrics.com（新增）
9.  prod3-red.prod.microsoftmetrics.com
10.  prod5.prod.microsoftmetrics.com
11.  prod5-black.prod.microsoftmetrics.com
12.  prod5-red.prod.microsoftmetrics.com
13.  gcs.prod.warm.ingestion.monitoring.azure.cn

*   **Azure 门户诊断**：若要在从虚拟网络内部使用 API 管理扩展时从 Azure 门户启用诊断日志流，需要允许在端口 443 上对 dc.services.visualstudio.com 进行出站访问。 
*   **SMTP 中继 ** ：在主机 smtpi-co1.msn.com、smtpi-ch1.msn.com、smtpi-db3.msn.com、smtpi-sin.msn.com、ies.global.microsoft.com 下解析的 SMTP 中继的出站网络连接
*   **开发人员门户验证码**：在主机 client.hip.live.com 和 partner.hip.live.com 下解析的开发人员门户 CAPTCHA 的出站网络连接。

## 问题解决

对比NSG列表，添加缺少的端口。特别是：1433，5671, 5672，12000，1886，25028， 6381 - 6383等不常配置的端口。

在Route Table中添加中国区两个被标记为全球的IP地址。这是必须的地址，也是在配置中常常忽略的问题。**也是产生此问题的根源。**
 ![image.png](https://upload-images.jianshu.io/upload_images/26015776-5de8ee8f8a0fceec.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 参考资料

**在内部虚拟网络中使用 Azure API 管理服务：**[https://docs.azure.cn/zh-cn/api-management/api-management-using-with-internal-vnet](https://docs.azure.cn/zh-cn/api-management/api-management-using-with-internal-vnet)

**APIM常见网络配置问题：**[https://docs.azure.cn/zh-cn/api-management/api-management-using-with-vnet#common-network-configuration-issues](https://docs.azure.cn/zh-cn/api-management/api-management-using-with-vnet#common-network-configuration-issues)
