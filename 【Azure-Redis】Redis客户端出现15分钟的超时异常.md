# 问题描述

客户端使用 Lettuce.io 连接 Azure Redis，出现了长达15分钟的Timeout异常。

# 问题解答

Azure Redis作为PaaS服务，由于一些平台的升级操作而引发的故障转移(Failover)。 如Redis的客户端时部署在Linux服务器上，则可能导致长达15分钟无法重新连接的问题。

> 某些 Linux 版本中的默认 TCP 设置可能会导致 Redis 服务器连接失败 13 分钟或更长时间。 默认设置可以防止客户端应用程序检测关闭的连接，并在连接未正常关闭的情况下防止自动还原这些关闭的连接。
> 
> 如果网络连接中断或 Redis 服务器脱机进行计划外维护，重新建立连接可能会失败。

目前Lettuce社区已知问题，在server端未发RST断开服务的场景下，Lettuce自恢复需要15+分钟的时间。[https://github.com/lettuce-io/lettuce-core/issues/2082](https://github.com/lettuce-io/lettuce-core/issues/2082)

目前已知有效的方式是修改linux tcp_retries参数，[https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-best-practices-connection#tcp-settings-for-linux-hosted-client-applications](https://docs.azure.cn/zh-cn/azure-cache-for-redis/cache-best-practices-connection#tcp-settings-for-linux-hosted-client-applications)

此外，Lettuce社区也有一些解决方案，[https://github.com/lettuce-io/lettuce-core/issues/2082#issuecomment-1407609439](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fclicktime.symantec.com%2F15tT96He2gtLdPDTJ716e%3Fh%3DwCu9nHCJt2iRpTgN15lDJDtt3WwsDJa6s-skarEOnwE%3D%26u%3Dhttps%3A%2F%2Fgithub.com%2Flettuce-io%2Flettuce-core%2Fissues%2F2082%2523issuecomment-1407609439&data=05%7C01%7Cbulu%40microsoft.com%7C026b55af6fc8459fa5aa08db4d311500%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638188645525671127%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=ygi%2FDk7IRt1syZXBNia8LlPgxR%2By20HoPinbd7pxyIU%3D&reserved=0)

## 附录： Connection does not re-establish for 15 minutes when running on Linux

> Connection stalls lasting for 15 minutes like this are often caused by very optimistic default TCP settings in some Linux distros (confirmed on CentOS so far). When a server stops responding without gracefully closing the connection, the client TCP stack will continue retransmitting packets for 15 minutes before declaring the connection dead and allowing the StackExchange.Redis reconnect logic to kick in.
> 
> With Azure Cache for Redis, it's fairly easy to reproduce this by rebooting nodes as mentioned above. In this case, the machine goes down abruptly and the Redis server isn't able to transmit a FIN packet to the client. The client TCP stack continues retransmitting on the same socket hoping the server will come back up. Even when the node has rebooted and come back, it has no record of that connection so it continues ignoring the client. If the client gave up and created a NEW connection, it would be able to resume communication with the server much sooner than 15 minutes.
> 
> As you found, there are TCP settings you can change on the client machine to force it to timeout the connection sooner and allow for reconnect. In addition to tcp_retries2, you can try tuning the keepalive settings as discussed here: [lettuce-io/lettuce-core#1428 (comment)](https://github.com/lettuce-io/lettuce-core/issues/1428#issuecomment-699992158). It should be safe to reduce these timeouts to more realistic durations machine-wide unless you have systems that actually depend on the unusually long retransmits.
> 
> An additional approach is using the ForceReconnect pattern recommended in the Azure best practices. If you're seeing issues like this, it's perfectly appropriate to trigger reconnect on RedisTimeoutExceptions in addition to RedisConnectionExceptions. Just don't be too aggressive with it because an overloaded server can also result in persistent RedisTimeoutExceptions. Recreating connections in that situation can cause additional server load and a cascade failure.
> 
> Unfortunately there's not much the StackExchange.Redis library can do about this situation, because the Linux TCP stack is hiding the lost connection. Detecting the stall at the library level would require making assumptions that would almost certainly lead to false positives in some scenarios. Instead, it's better for the client application to implement some detection/reconnection logic based on what it knows about its load and latency patterns.
