**Azure Bot Service 是 Azure 提供的托管式机器人连接服务（Managed Bot Connectivity Service），**用于将你的 Bot、AI Agent 或 Backend Application 连接到 Microsoft Teams、Web Chat、Direct Line 等消息交互渠道。

从架构角度理解，它更像一个消息网关和渠道适配层（Channel Gateway），而不是运行 AI 模型或业务逻辑的计算服务。

## 1. Azure Bot Service 的架构

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261220104727066-753662502.png)

\[Azure Bot Service 在整个 Bot 应用架构中的位置示意图\]

Azure Bot Service 处于用户交互渠道和后端业务服务之间，负责双向消息传递。

## 2. Azure Bot Service 的核心功能

| 功能 | 具体作用 |
| --- | --- |
| Channel Integration | 连接 Teams、Web Chat、Direct Line 等渠道 |
| Message Routing | 将用户消息转发到 Backend Service，并将回复传递给用户 |
| Authentication | 支持 Bot 身份认证及服务间的安全通信 |
| Activity Protocol | 使用统一的消息协议处理不同渠道的交互 |
| Proactive Messaging | 支持 Bot 主动向用户发送通知 |

## 3. Azure Bot Service 不负责什么？

这是理解这个产品定位时非常重要的一点。

| 功能 | 实际负责的组件 |
| --- | --- |
| AI 推理 | Azure OpenAI / 其他 LLM |
| 业务逻辑 | Backend Application |
| 调用企业 API | Backend Application |
| Bot 代码运行 | App Service、Container Apps 等计算平台 |
| 知识库检索 | Azure AI Search / RAG Application |
| 消息渠道连接 | Azure Bot Service |

Azure Bot Service 本身并不需要 AI。即使只是一个简单的通知机器人，也可以使用它。

## 4. 以 Teams Agent 调用企业 API 为例

以 Teams Agent 与 Backend API 集成场景，假设已经有一个 Backend API，希望用户直接通过 Teams 与它交互。

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261220105045579-174404271.png)

需要注意的是，已有的 REST API 通常不能直接作为 Bot Messaging Endpoint 使用，需要增加一个能够处理 Bot Activity 协议的适配层(添加一段Microsoft.Agents.Builder代码)。

**以.NET为例**

```javascript
using Microsoft.Agents.Builder;
using Microsoft.Agents.Builder.State;
using Microsoft.Agents.Hosting.AspNetCore;
using Microsoft.Agents.Storage;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using System.Threading;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHttpClient();

// Register your bot.
builder.AddAgent<MyBot>();

// This is the same as in BF SDK and can be replaced with what you had in Startup.cs
builder.Services.AddSingleton<IStorage, MemoryStorage>();
builder.Services.AddSingleton<ConversationState>();
builder.Services.AddSingleton<UserState>();

// If you are using dialogs, copy your equivalent from Startup.cs
builder.Services.AddSingleton<MainDialog>();
// Add AspNet token validation for Azure Bot Service and Entra. Authentication is
// configured in the appsettings.json "TokenValidation" section.
builder.Services.AddControllers();
builder.Services.AddAgentAspNetAuthentication(builder.Configuration);

var app = builder.Build();

// Enable AspNet authentication and authorization
app.UseAuthentication();
app.UseAuthorization();

app.MapPost("/api/messages",
async (HttpRequest request,
       HttpResponse response,
       IAgentHttpAdapter adapter,
       IAgent agent,
       CancellationToken cancellationToken) =>
{
    await adapter.ProcessAsync(request, response, agent, cancellationToken);
}).RequireAuthorization(); ;

app.Run();
```

## 5. Azure Bot Service 与其他产品的区别

| 产品 | 产品定位 |
| --- | --- |
| Azure Bot Service | 消息连接与渠道管理 |
| Microsoft 365 Agents SDK | 用于开发 Agent 的 SDK |
| Copilot Studio | 低代码 Agent 构建平台 |
| Microsoft Foundry Agent Service | AI Agent 构建、编排与运行 |
| Azure App Service | 托管 Backend Application |
| Azure OpenAI | 提供大语言模型推理能力 |

## 6. 从 Azure 产品线理解它的定位

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261220105802899-301103124.png)

Azure Bot Service 的核心价值是让开发人员不必针对每个消息渠道分别实现完整的通信机制，而是专注于 Bot 自身的业务逻辑。

> **一句话总结：**Azure Bot Service 不负责让 Bot 变得聪明，而是负责让 Bot 与用户建立通信。

## 参考资料

官方参考资料：https://learn.microsoft.com/en-us/azure/bot-service/
