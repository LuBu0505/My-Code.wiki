在上一篇 .NET 10 + Microsoft Entra ID 登录示例中，我们通过 MSAL Browser 的 `loginRedirect()` 完成了用户登录。

从代码来看，登录似乎只是一次简单的页面跳转。但如果打开浏览器 F12，在 **Network** 中观察请求，会发现 MSAL 背后还完成了一套重要的安全机制：**PKCE（Proof Key for Code Exchange）**。

本文将讨论一个问题：

**PKCE 为什么需要 `code_verifier` 和 `code_challenge`，它们又是如何保护 Authorization Code 的？**

* * *

### 一、为什么 Authorization Code 还需要 PKCE？

Authorization Code 本身是短期且一次性的，但“一次性”并不能证明：

**第一个拿着 Authorization Code 去兑换 Token 的客户端，就是最初发起登录的客户端。**

对于传统服务端应用，可以通过 `client_secret` 证明客户端身份。

但 SPA 中的 JavaScript 运行在用户浏览器里，无法安全保存长期的 `client_secret`。

因此，PKCE 引入两个参数：

*   `code_verifier`：浏览器随机生成的原始值
*   `code_challenge`：根据 verifier 计算出的摘要

它们之间的关系是：

`code_verifier → SHA-256 → Base64URL → code_challenge`

MSAL 发起登录时先生成 verifier，然后计算 challenge。

关键点在于：

**`/authorize` 只发送 challenge；真正的 verifier 留在浏览器中，等 `/token` 阶段再提交。**

* * *

### 二、code_verifier 为什么是 43 个字符？

以本文使用的 `@azure/msal-browser 4.30.0` 为例，MSAL 会利用浏览器的：

`crypto.getRandomValues()`

生成 **32 bytes，也就是 256 bits** 的随机数据。

这些随机数据经过 Base64URL 编码并去掉 padding 后，最终形成 **43 个字符的 `code_verifier`**。

随后计算：

`code_challenge = Base64URL(SHA256(ASCII(code_verifier)))`

因此，challenge 可以由 verifier 计算出来，但不能通过 challenge 反推出随机生成的 verifier。

这正是后续验证能够成立的基础。

* * *

### 三、`/authorize`：先提交 code_challenge

调用：

`loginRedirect()`

时，MSAL 会自动生成 PKCE 参数，并构造 `/authorize` 请求。

打开浏览器 **F12 → Network → authorize → Payload**，可以看到：

*   `response_type=code`
*   `code_challenge=...`
*   `code_challenge_method=S256`

**图 1：`/authorize` 请求中的 PKCE 参数**

![image-3.png](https://upload-images.jianshu.io/upload_images/26015776-2f2e0c99c01bb730.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

注意，此时请求中**只有 `code_challenge`，没有 `code_verifier`**。

Entra ID 会保存这个 challenge，并将它与随后生成的 Authorization Code 关联起来。

用户完成身份验证后，Entra ID 将浏览器 Redirect 回应用，并返回一个短期有效的 Authorization Code。

接下来才进入 PKCE 最关键的验证阶段。

* * *

### 四、`/token`：使用 code_verifier 证明“我是原来的请求方”

MSAL 获得 Authorization Code 后，会调用 `/token` endpoint 兑换 Access Token。

打开：

**Network → token → Payload**

可以看到：

*   `grant_type=authorization_code`
*   `code=...`
*   `code_verifier=...`

**图 2：`/token` 请求中的 code_verifier**

![image-4.png](https://upload-images.jianshu.io/upload_images/26015776-aad77f17447fc52f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


对比两个请求，就能看清整个 PKCE 机制：

| 参数 | `/authorize` | `/token` |
| --- | --- | --- |
| `code_challenge` | ✓ |  |
| `code_challenge_method=S256` | ✓ |  |
| Authorization Code |  | ✓ |
| `code_verifier` |  | ✓ |
| `client_secret` |  |  |

收到 `/token` 请求后，Entra ID 会使用收到的 verifier **重新计算 challenge**：

`Base64URL(SHA256(ASCII(code_verifier)))`

然后将计算结果与 `/authorize` 阶段保存的 `code_challenge` 比较。

**匹配：**

说明当前客户端持有最初生成的 verifier，可以继续兑换 Token。

**不匹配：**

即使拿到了 Authorization Code，也无法完成 Token 兑换。

这就是 PKCE 的核心价值。

* * *

### 五、重新理解 loginRedirect()

现在再回到最开始的：

`loginRedirect()`

看起来只是一次登录跳转，但 MSAL 实际上已经自动完成：

1.  生成随机 `code_verifier`
2.  通过 SHA-256 计算 `code_challenge`
3.  `/authorize` 提交 challenge
4.  Entra ID 返回 Authorization Code
5.  `/token` 提交 `code + code_verifier`
6.  Entra ID 重新计算并验证 challenge
7.  验证通过后签发 Access Token

因此，如果只记住一句话：

**`/authorize` 交 challenge，`/token` 交 verifier。**

PKCE 解决的不是“用户是谁”，而是：

**拿着 Authorization Code 来兑换 Token 的客户端，是否仍然持有最初发起请求时生成的 verifier。**

这也是为什么 SPA 可以在不保存 `client_secret` 的情况下，安全地使用 Authorization Code Flow。

* * *

### 参考资料

*   [RFC 7636：Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636.html)
*   [Microsoft Learn：OAuth 2.0 Authorization Code Flow](https://learn.microsoft.com/zh-cn/entra/identity-platform/v2-oauth2-auth-code-flow)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
