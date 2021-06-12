## *问题背景*

### *什么是TCP timestamps(TCP 时间戳)？*

The remote host implements TCP Timestamps, as defined by [RFC1323](https://www.ietf.org/rfc/rfc1323.txt) ([https://www.ietf.org/rfc/rfc1323.txt](https://www.ietf.org/rfc/rfc1323.txt)). A side effect of this feature is that the uptime of the remote host can be sometimes be computed.

以前，TCP/IP 堆栈使用每个发送数据窗口的一个示例来计算 RTT 。 计时器 (发送) 时重新传输计时器报告，直到收到确认。TCP 时间戳选项现在可以在堆栈认为 (data 和 ACK) 使用，以执行如下操作：

*   RTT computation
*   PAWS check

使用TCP 时间戳，可以使用较大的窗口准确计算 RTT。 RTT 用于计算重新传输间隔。 要获得最佳吞吐量，需要准确的 RTT 和重新传输时间。

### *如何来解决呢？*

***禁用TCP timestamps。***

在Linux系统中，在 /etc/sysclt.conf 文件中添加一行 “net.ipv4.tcp_timestamps=0”, 然后再执行 “sysctl -p”指令把修改的设置附加到运行环境。

To disable TCP timestamps on linux add the line 'net.ipv4.tcp_timestamps=0' to /etc/sysclt.conf. Execute 'sysctl -p' to apply the settings at runtime.

再Windows系统中，执行 "netsh int tcp set global timestamps = disabled "

TO disable TCP timestamps on Windows execute ' netsh int tcp set global timestamps = disabled '

## 问题描述

在Azure App Service中部署的Web App应用，在进行安全扫描的时候，发现了TCP timestamps的问题，建议Disable TCP Timestamps。但是根据安全描述中提示的指令在App Service的Kudu(https://<yourwebapp>.scm.chinacloudsites.cn/)中执行时，提示Deny。如图：

![2021061201.png](https://upload-images.jianshu.io/upload_images/26015776-e9c1bcedc1aa67ab.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 问题解答

由于App Service是PaaS服务，用户没有权限禁用TCP Timestamp。在启用改属性后它带来的优点是能提升TCP的性能，它的弱点时被攻击者计算出系统远行的时间。

![2021061202.png](https://upload-images.jianshu.io/upload_images/26015776-0fa9b1006abbf512.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
 (Source：[Beyond Security | Finding and Fixing Vulnerabilities in TCP Timestamps Retrieval , a Low Risk Vulnerability](https://beyondsecurity.com/scan-pentest-network-vulnerabilities-tcp-timestamps-retrieval.html?cn-reloaded=1&cn-reloaded=1)）

而且，Azure App service实际上是在后端Worker上运行Web App的应用代码，而Worker前面有还有前端Front End和负载均衡Load Balancer来转发请求，所以客户端请求是不会直接到达Worker的。这也是Azure中PaaS服务的一种通常架构。而且在Azure中的服务天然受到Azure环境的保护。

同时，由于这是一个低等级的漏洞，考虑Web App运行在云环境中，而且如果禁用后也会影响性能等其他问题，所以它是可以忽略的。

> **安全性**

> Azure 采用一系列可靠的安全技术和实践，帮助确保 Azure 基础结构能够应对攻击，保护用户对 Azure 环境的访问，并通过加密通信、威胁管理和缓解实践 ( 包括定期渗透测试 ) 来帮助保障客户数据的安全。

### 附件一： TCP Timestamps扫描漏洞截图

![2021061203.png](https://upload-images.jianshu.io/upload_images/26015776-c5d15faeb33b06a2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 参考资料

TCP Windows说明：[https://docs.microsoft.com/zh-cn/troubleshoot/windows-server/networking/description-tcp-features#timestamps](https://docs.microsoft.com/zh-cn/troubleshoot/windows-server/networking/description-tcp-features#timestamps)

Finding and Fixing Vulnerabilities in TCP Timestamps Retrieval , a Low Risk Vulnerability：[https://beyondsecurity.com/scan-pentest-network-vulnerabilities-tcp-timestamps-retrieval.html?cn-reloaded=1&cn-reloaded=1](https://beyondsecurity.com/scan-pentest-network-vulnerabilities-tcp-timestamps-retrieval.html?cn-reloaded=1&cn-reloaded=1)

RFC1323 ：[https://www.ietf.org/rfc/rfc1323.txt](https://www.ietf.org/rfc/rfc1323.txt)

认识 Azure安全性：[https://www.trustcenter.cn/zh-cn/security/default.html](https://www.trustcenter.cn/zh-cn/security/default.html)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!

分类: [【Azure 应用服务】](https://www.cnblogs.com/lulight/category/1829103.html)

标签: [Access is Denied](https://www.cnblogs.com/lulight/tag/Access%20is%20Denied/), [netsh int tcp set global timestamps = disabled](https://www.cnblogs.com/lulight/tag/netsh%20int%20tcp%20set%20global%20timestamps%20%3D%20disabled/), [安全性](https://www.cnblogs.com/lulight/tag/%E5%AE%89%E5%85%A8%E6%80%A7/), [TCP Timestamps](https://www.cnblogs.com/lulight/tag/TCP%20Timestamps/), [App Service](https://www.cnblogs.com/lulight/tag/App%20Service/)
