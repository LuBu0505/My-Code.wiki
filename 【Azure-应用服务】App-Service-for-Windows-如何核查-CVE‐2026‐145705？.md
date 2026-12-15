## 问题描述

微软于 2026 年 12 月 9 日发布公告：[CVE-2026-145705](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705)是 Windows HTTP.sys 的信息泄露漏洞（CVSS 3.1：7.5）。

CERT-EU 指出，某些 IIS 配置下可能泄露 web.config 内容。如何核查 Azure App Service 的风险？哪些环节需要 Azure 确认，哪些由应用方负责？

## 问题解答

> **结论**： Azure App Service等托管在Azure平台的服务的修复由 Azure 确认。而应用维护或开发者负责核查访问入口、自定义镜像和自管后端。

## 如何判断目标 Web App 是否存在潜在攻击面？

在 Azure 门户打开目标 Web App，进入 Settings（设置）→ Configuration（配置）→ General settings（常规设置），核对以下两项(若使用了部署槽，也要分别检查)：

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261215205043188-686635748.png)

| 设置 | 示例值 | 含义 |
| --- | --- | --- |
| HTTP version | `1.1` | 未为此 Web App 启用客户端到 App Service 前端的 HTTP/2。 |
| HTTP 2.0 Proxy | `Off` | 未启用 App Service 前端向应用转发 HTTP/2。 |

## 根据请求的链路划分由谁来负责检查

| 组件 | 谁负责、怎么查 |
| --- | --- |
| App Service 托管前端和 Windows 工作实例 | 由 Azure 确认是否受影响、何时修复。重启应用、升级 .NET 或查看单个 Kudu 实例，都不能证明平台已修复。 |
| Linux 工作负载 | Linux 工作负载本身不运行 `HTTP.sys`；仍需核查托管前端和链路中的 Windows/IIS 组件。 |
| Windows 自定义容器 | Azure 负责宿主机；应用方负责镜像。若基础镜像适用安全更新，更新后重新部署，并核对实际运行的镜像摘要。 |
| 自管 Windows VM / IIS | 由维护方安装适用的 Windows 安全更新，并核对运行版本。 |

## 排查实际可达的入口

在 Azure Portal 的 网络 → 访问限制 中，分别检查生产站、各部署槽及 SCM/Kudu 的规则和默认动作，同时核对公网访问设置。

- 使用 Front Door 或 Application Gateway： 确认 App Service 默认域名和其他公网入口不会被直接访问，避免流量绕过代理。
- 使用专用终结点： App Service 访问限制不适用于这部分流量；另查虚拟网络的可达范围及网络安全组（NSG）规则。

收紧入口可以减少暴露，但不能替代补丁。

## 回溯历史暴露并留档

结合可用的 WAF、App Service HTTP 和自管 IIS 日志回溯，记录核查时间、云环境与资源范围、修复证据、待确认项及日志盲区。

当前已修复，不代表修复前未暴露，没有告警，也不能排除泄露。

若发现可信的泄露迹象，立即保全日志并通知安全团队，控制暴露并完成修复后，协调轮换可能泄露的密钥和密码。

## 参考资料

CVE-2026-145705漏洞公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705
HTTP 版本与 HTTP/2 代理 : https://learn.microsoft.com/en-us/azure/app-service/configure-grpc#configure-the-http-version-and-http-20-proxy
