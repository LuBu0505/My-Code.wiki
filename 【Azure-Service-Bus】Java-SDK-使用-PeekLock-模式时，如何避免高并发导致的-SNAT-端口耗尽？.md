## 问题描述

在使用 Azure Service Bus 的 Java 应用程序中，如果采用基于 REST/HTTP 的旧版 Service Bus SDK，并通过 PeekLock 模式接收和处理消息，在业务高峰期可能出现连接超时、消息处理失败等问题。

例如使用以下 Java SDK：`com.microsoft.windowsazure.services.servicebus，错误消息如图：`

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261208195250682-1864655987.png)

应用程序通过 PeekLock 模式消费消息，在高峰期出现以下现象：

- 连接超时：调用 Service Bus 接收或发送消息时出现连接超时。
- 消息确认失败：应用程序成功获取并处理消息，但调用 `deleteMessage` 时发生连接超时。
- 高峰期集中发生：多个队列同时处理大量消息时，连接异常明显增多。

这种情况可能与客户端的 SNAT（Source Network Address Translation）端口耗尽有关。

> 需要注意的是，连接超时并不一定意味着 SNAT 端口耗尽，还需要结合客户端网络环境、连接数量和异常日志进一步确认

## 问题解答

## 一：PeekLock模式的工作原理

Azure Service Bus 支持 PeekLock 消息接收模式。在该模式下，客户端接收消息时，Service Bus 不会立即删除消息，而是暂时锁定消息，等待客户端完成业务处理。

典型处理流程如下：

1. **接收消息（PeekLock）：**客户端从队列获取消息，Service Bus 为消息创建锁。
2. **处理消息：**应用程序执行相应的业务逻辑。
3. **完成消息（Complete）**：业务处理成功后，客户端通知 Service Bus 完成消息处理，消息随后从队列中移除。

在旧版 REST/HTTP Java SDK 中，通常使用以下操作：

1. **receiveMessage**：以 PeekLock 模式接收消息。
2. **deleteMessage**：完成消息处理并删除消息。

这意味着每处理一条消息，通常至少需要执行两次 HTTP 请求。

## 二：为什么REST/HTTP SDK可能导致SNAT端口耗尽？

SNAT 用于将客户端的私有 IP 地址和端口转换为出站连接使用的地址和端口。当应用程序设备访问 Azure Service Bus 时，出站 TCP 连接可能需要占用 SNAT 端口资源。

对于旧版 REST/HTTP SDK，如果应用程序频繁建立新的 HTTPS 连接，而不是有效复用现有连接，就可能产生以下问题：

### 1：大量 HTTP 请求

PeekLock 模式需要分别执行消息接收和完成操作。

假设应用程序每秒处理 500 条消息：

- 接收消息：500 次 HTTP 请求/秒。
- 完成消息：500 次 HTTP 请求/秒。
- 合计：约 1,000 次 HTTP 请求/秒。

这里需要区分：HTTP 请求数量不等于 TCP 连接数量。如果 HTTP Keep-Alive 和连接池能够有效复用连接，实际建立的 TCP 连接可能远少于请求数量。

### 2：频繁创建 TCP 连接

如果客户端连接复用效率较低，大量 HTTP 请求可能导致频繁建立和关闭 TCP 连接。这些连接可能持续占用 SNAT 端口资源，部分关闭后的连接也可能因为 TCP 状态管理而暂时无法立即释放相关资源。

### 3：SNAT 端口耗尽

当新建连接的需求超过可用 SNAT 端口资源时，客户端可能无法正常建立新的出站连接。

此时可能出现：

- Connection Timeout
- Socket Timeout
- TCP Connection Failure

最终导致消息接收、发送或完成操作失败。

因此，问题的关键并不是 PeekLock 模式本身，而是：旧版 REST/HTTP SDK 的连接使用方式，在高并发场景下可能增加 TCP 连接创建频率，从而提高 SNAT 端口耗尽的风险。

## 三：解决方案 -- 迁移到基于AMPQ的Java SDK

针对上述问题，建议使用 Azure Service Bus 新版 Java SDK：com.azure:azure-messaging-servicebus

新版 SDK 使用 AMQP 协议进行消息通信。与传统 REST/HTTP 请求模式相比，AMQP 具有以下优势：

| 对比项 | REST/HTTP SDK | AMQP SDK |
| --- | --- | --- |
| 通信方式 | HTTP 请求/响应 | AMQP 持久连接 |
| 消息接收 | HTTP 请求 | 通过 AMQP Link 接收 |
| 消息完成 | 独立 HTTP 请求 | 通过 AMQP 连接完成 |
| 连接复用 | 依赖 HTTP 连接管理 | 支持持久连接复用 |
| 高并发处理 | 可能产生较多连接开销 | 减少重复建立连接的开销 |
| 消息预提取 | 旧版接口能力受限 | 支持 Prefetch |

AMQP 的核心优势是通过持久连接复用网络资源，减少频繁创建 TCP 连接带来的 SNAT 端口压力。

例如，使用新版 Java SDK，可以通过以下方式接收消息：

```java
ServiceBusReceiverClient receiver =
    new ServiceBusClientBuilder()
        .connectionString(connectionString)
        .receiver()
        .queueName("myqueue")
        .receiveMode(ServiceBusReceiveMode.PEEK_LOCK)
        .buildClient();

for (ServiceBusReceivedMessage message : receiver.receiveMessages(10)) {
    try {
        // Process message
        receiver.complete(message);
    } catch (Exception ex) {
        receiver.abandon(message);
    }
}
```

上述代码通过 AMQP 连接完成消息接收和确认操作，不需要为每条消息分别建立新的 HTTP 连接。

实际生产环境中，还应注意：

1. **复用 SDK Client：**避免每处理一条消息就创建新的 Service Bus Client。
2. **合理配置 Prefetch：**根据消息处理能力设置预提取数量，避免过量预取导致消息锁过期。
3. **控制并发数量：**根据应用程序处理能力和网络资源合理设置并发度。
4. **监控客户端连接：**关注 TCP 连接数量、连接超时和 SNAT 端口使用情况。

需要强调的是，AMQP 可以降低频繁创建连接的风险，但并不意味着完全不会发生 SNAT 端口耗尽。如果应用程序持续创建大量 AMQP Client，或者存在其他高并发出站连接，仍然可能面临类似问题。

## 参考资料

Azure Service Bus client library for Java : https://learn.microsoft.com/java/api/overview/azure/messaging-servicebus-readme  
使用 Azure 服务总线 提高性能的最佳做法 : https://learn.microsoft.com/azure/service-bus-messaging/service-bus-performance-improvements  
PeekLock : https://learn.microsoft.com/azure/service-bus-messaging/message-transfers-locks-settlement  
排查 Azure 应用服务中的间歇性出站连接错误 : https://learn.microsoft.com/azure/app-service/troubleshoot-intermittent-outbound-connection-errors
