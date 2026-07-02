# 问题描述

当 Azure App Service 前端因 IP 访问限制（**Access Restrictions / IP Access Restrictions**） 而返回 403 响应时，响应头中会包含 X-Ms-Forbidden-Ip 字段。

![image](https://img2024.cnblogs.com/blog/2127802/202607/2127802-20260702212052790-641267704.png)

客户端应用程序希望通过该响应头来判断：这次 403 响应究竟是由 App Service 平台本身返回的，还是由应用程序代码逻辑主动返回的？

这在故障排查、访问控制审计及客户端重试策略中具有重要的实际意义。

由于该行为在任何公开文档中均未被描述，目前尚不明确这一行为在未来是否能够保持稳定，因此客户对于是否可以依赖此响应头存在疑虑。

# 问题解答

在 App Service 中，HTTP 403 可能来自多个层面：

- 平台层拒绝：例如 App Service Access Restrictions 根据来源 IP、服务标记、虚拟网络或请求头过滤规则拒绝请求。
- 应用层拒绝：应用代码自身根据身份、权限、业务规则或防护逻辑返回 403。
- 中间层拒绝：请求经过 Azure Front Door、Application Gateway、WAF、反向代理或其他网关时，被上游组件拒绝。

对客户端或运维系统来说，这三类 403 的处理方式通常不同：

- 平台层拒绝：应检查访问限制规则、来源 IP、虚拟网络配置和默认未匹配规则。
- 应用层拒绝：应检查认证授权、业务权限、Token、Cookie 或应用日志。
- 中间层拒绝：应检查网关、WAF、代理规则和转发头。

因此，能否通过响应特征快速判断 403 的来源，对排障和自动化诊断都很重要。

## X-Ms-Forbidden-Ip 能说明什么？

在已知行为中，当请求因 App Service IP 访问限制被平台前端拒绝时，响应中可能出现类似下面的响应头：

```
HTTP/1.1 403 Forbidden
X-Ms-Forbidden-Ip: <client-ip>
```

它的含义可以理解为：App Service 前端识别出当前请求来源 IP 不符合访问限制规则，因此拒绝了请求，并在响应头中给出了被拒绝的来源 IP 信息。

在排障时，这个响应头有两个实用价值：

- 定位拒绝层级：帮助判断 403 更可能来自 App Service 平台访问限制，而不是应用代码。
- 核对来源 IP：帮助确认平台看到的客户端 IP 是否符合预期，尤其是在请求经过代理、网关或 NAT 之后。

| 响应特征 | 可能含义 |
| --- | --- |
| `403`+`X-Ms-Forbidden-Ip` | 更可能是 App Service 访问限制触发 |
| `403`但没有该响应头 | 可能是应用层、其他平台机制或中间层返回 |

推荐按以下优先级综合判断：

- **响应状态码**：是否为 HTTP 403。
- **响应头**：是否存在`X-Ms-Forbidden-Ip`。
- **App Service 访问限制配置**：当前来源 IP 是否命中 Deny 规则，或是否落入默认未匹配规则。
- **App Service 诊断日志**：确认请求是否被平台访问限制拒绝。
- **Application Insights / 应用日志**：确认应用代码是否收到并处理了该请求。
- **上游网关日志**：如果使用 Azure Front Door、Application Gateway 或 WAF，应同步检查上游日志。

当响应返回状态码为 HTTP 403，且包含`X-Ms-Forbidden-Ip`。在应用与请求链路受控、且没有组件伪造该响应头的前提下，这通常表示请求被 App Service 平台访问限制拒绝。

## 总结

`X-Ms-Forbidden-Ip`是 Azure App Service 访问限制场景下非常有用的诊断线索。它可以帮助我们快速判断 HTTP 403 是否更可能由平台前端返回，并核对平台识别到的来源 IP。

但它的边界同样清晰：它不是签名头，也不是公开文档承诺的稳定 API。在自有应用和受控链路中，它可以作为实用依据；在第三方应用、不可控代理链路或强安全判断场景中，它只能作为辅助信号。

最稳妥的做法是：**把`X-Ms-Forbidden-Ip`与访问限制配置、App Service 诊断日志、Application Insights 和上游网关日志结合使用。**

# 参考资料

Azure 应用服务访问限制：[https://learn.microsoft.com/zh-cn/azure/app-service/overview-access-restrictions](https://learn.microsoft.com/zh-cn/azure/app-service/overview-access-restrictions)