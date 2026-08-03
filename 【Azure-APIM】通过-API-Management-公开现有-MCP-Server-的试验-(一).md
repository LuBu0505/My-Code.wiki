> 随着 GitHub Copilot、Claude、ChatGPT 等 AI 客户端逐渐支持 Model Context Protocol（MCP），企业需要以统一、可控的方式向这些客户端提供内部工具。
> 
> 对于已经存在的远程 MCP Server，如果直接让客户端访问，通常难以统一实施鉴权、限流、审计和网络访问控制。
> 
> Azure API Management（APIM）提供了 Expose an existing MCP server（公开现有 MCP Server） 功能。
> 
> 通过该功能，可以将一个外部 MCP Server 接入 APIM，由 APIM 作为代理入口对外公开其工具，并复用 APIM 的产品、订阅、策略和监控能力。

# 问题描述

本文将参考官方文档完成一次试验：将 Microsoft Learn MCP Server 通过 APIM 公开([https://learn.microsoft.com/zh-cn/azure/api-management/expose-existing-mcp-server#expose-an-existing-mcp-server](https://learn.microsoft.com/zh-cn/azure/api-management/expose-existing-mcp-server#expose-an-existing-mcp-server))，并在 Visual Studio Code 中由 GitHub Copilot 调用其工具。

本次试验的调用链路如下：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-ae6785125f309409.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
在本次实验中，使用“`https://learn.microsoft.com/api/mcp`” 作为一个可以访问的MCP Server。

# 操作步骤

登录 Azure 门户，进入目标 APIM 实例后，按以下步骤创建 MCP Server：

1.  在左侧菜单中选择 **APIs** > **MCP servers**。

2.  选择 **+ Create MCP server**。

3.  选择 **Expose an existing MCP server**。

4.  在 **Backend MCP server** 区域填写后端 MCP Server 的基础地址。本次试验填写：`https://learn.microsoft.com/api/mcp`

5.  在 **Transport type** 中选择 **Streamable HTTP**。该选项默认已选中，也是当前推荐的 MCP 远程传输方式。

6.  在 **New MCP server** 区域填写 APIM 中的 MCP Server 名称与基础路径。例如基础路径设为 `learn/api`。

7.  可选地将 MCP Server 加入一个 Product。这样客户端便可以通过该 Product 的订阅密钥访问服务。

8.  选择 **Create**，等待 APIM 创建完成。

## 动态展示图：
![apim mcp.gif](https://upload-images.jianshu.io/upload_images/26015776-588a91f0ea570520.gif?imageMogr2/auto-orient/strip)

创建完成后，复制页面中的“MCP Server URL”，作为下一步在VS Code中配置MCP Server的URL。

## 在VS Code中添加MCP配置

可以通过命令面板执行 **MCP: Add Server** 添加服务器，也可以直接在工作区的 `.vscode/mcp.json` 中配置。
![VSCODE mcp.gif](https://upload-images.jianshu.io/upload_images/26015776-b129c9204227da87.gif?imageMogr2/auto-orient/strip)


示例配置如下：

[[图片上传失败...(image-dc00ba-1785759777561)]](javascript:void(0); "复制代码") 

<pre style="margin: 0px; padding: 0px; transition-duration: 0.2s; transition-property: background, font-size, border-color, border-radius, border-width, padding, margin, color; overflow: auto; font-family: &quot;Courier New&quot;, serif; font-size: 12px; overflow-wrap: break-word;">        "my-mcp-server-apim-learn": { "url": "https://xxxxxx.azure-api.cn/learn/api/api/mcp", "type": "http", "headers": { "Ocp-Apim-Subscription-Key": "xxxxxxxxxxxxx" }
        }</pre>

[[图片上传失败...(image-43275d-1785759777561)]](javascript:void(0); "复制代码") 

这里需要注意：

*   type 设置为 http，用于连接 Streamable HTTP MCP 终结点。
*   APIM 产品启用订阅要求时，客户端需在 Ocp-Apim-Subscription-Key 请求头中携带订阅密钥。

配置保存后，可在 VS Code 中启动该 MCP Server。

## 测试MCP调用

在 GitHub Copilot Chat 中切换至 Agent 模式，打开 Tools，即可看到从 Microsoft Learn MCP Server 发现的工具，例如“*调用MCP服务来查看APIM的官方指导文档，如何配置api内容*”
![image.png](https://upload-images.jianshu.io/upload_images/26015776-aaa9a5081bd52358.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


实验成功。

> 本文讨论的是“公开已经存在的 MCP Server（Via Proxy）”模式。若要把 APIM 中已有的 REST API 直接转换为 MCP 工具，应使用“将 REST API 公开为 MCP Server”的功能，两者的适用场景不同。

# 参考资料

APIM 公开现有 MCP 服务器 : [https://learn.microsoft.com/zh-cn/azure/api-management/expose-existing-mcp-server#expose-an-existing-mcp-server](https://learn.microsoft.com/zh-cn/azure/api-management/expose-existing-mcp-server#expose-an-existing-mcp-server)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
