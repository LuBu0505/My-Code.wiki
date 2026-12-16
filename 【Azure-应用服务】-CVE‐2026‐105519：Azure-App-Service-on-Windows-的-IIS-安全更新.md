## 问题描述：

CVE-2026-105519 是 Windows IIS 的路径等价性漏洞（CVSS 3.1：**8.1，高危**）。在某些配置下，未经身份验证的请求可能绕过访问限制，导致敏感信息泄露、受保护功能被访问、拒绝服务，甚至远程代码执行。使用经典 ASP.NET Forms 身份验证或 URL 授权规则的应用应优先核查；未使用 Forms 身份验证也不能据此排除风险。

微软确认该漏洞已遭实际利用，并于 2026 年 12 月 10 日发布带外安全更新。

## 问题解答：

据 [Azure App Service 团队 2026 年 12 月 11 日的公告](https://azure.github.io/AppService/2026/12/11/iis-security-update-app-service-windows.html#what-we-are-doing)，**Windows 托管平台已完成 IIS 补丁部署**，客户无需在托管工作实例上自行安装更新。HTTP 请求在到达应用实例前会经过 App Service 前端；平台已在这一层加设防护，以拦截利用尝试，但前端防护不能替代安全更新。

**为什么还要重启？** 补丁部署时仍在运行的应用可能继续使用已加载的旧组件。如果应用当时仍在运行，或无法确认部署完成后是否已重启，请按下表处理。

| 部署方式 | 需要做什么 |
| --- | --- |
| **内置 Windows 运行环境** | 在 Azure 门户分别打开正式站点和受影响的部署槽，选择 **概述 → 重启** 并确认。重启可能短暂中断服务；每次重启后检查健康状态、登录和关键业务流程。也可按[官方博客的 Azure CLI 示例](https://azure.github.io/AppService/2026/12/11/iis-security-update-app-service-windows.html#what-you-should-do)操作。 |
| **自定义 Windows 容器** | 平台补丁不会更新容器镜像。使用包含适用修复且仍受支持的 Windows 基础镜像，按需更新依赖，重新构建、测试并部署到应用和受影响的部署槽，确认新镜像已运行。仅重启旧容器不会更新镜像。 |
| **自管 IIS（含 Azure VM）** | 按 MSRC 指南安装适用的 Windows 安全更新，不适用 App Service 托管平台的处理流程。 |

**当前已修补，不代表修补前未受影响。** 如需排查历史异常，请回查修补前可用的 HTTP 和 WAF 日志。

## 参考资料：

- [Azure App Service 团队：Windows App Service 的 IIS 安全更新（2026 年 12 月 11 日）](https://azure.github.io/AppService/2026/12/11/iis-security-update-app-service-windows.html)
- [Microsoft MSRC：IIS 带外安全更新客户指南](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)
- [NIST NVD：CVE-2026-105519 漏洞条目](https://nvd.nist.gov/vuln/detail/cve-2026-105519)
