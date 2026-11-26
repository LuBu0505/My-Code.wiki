# **问题描述：**

一个 .NET Framework 4.8 的 ASP.NET Web Forms 应用部署到 Azure App Service 后，通过 `Request.QueryString["Title"]` 读取中文参数时出现乱码。同一套代码在测试环境正常，在生产环境却会随着页面多次 PostBack，出现 URL 中中文参数编码变化、读取结果逐渐乱码的现象。

两个环境的请求与响应编码配置相同：

```
<globalization requestEncoding="gb2312" responseEncoding="gb2312" fileEncoding="utf-8" />

```

对比配置后发现，差异在于 `<httpRuntime>` 是否显式设置了 `targetFramework="4.8"`：

```
<!-- 生产环境 -->
<httpRuntime requestValidationMode="2.0" targetFramework="4.8" />

<!-- 测试环境 -->
<httpRuntime requestValidationMode="2.0" />

```

抓取 `Request.RawUrl` 可见，“这是一个测试数据”在生产环境后续请求中变成了 `%e8%bf%99%e6%98%af...`，测试环境则是 `%u8fd9%u662f...`。将 `targetFramework="4.8"` 加入测试环境后，相同乱码立刻复现，说明问题并非 App Service 平台差异，而是该配置触发了 ASP.NET 兼容行为变化。

* * *

# **问题解答：**

乱码的根源在于 **URL 生成编码与服务器解码字符集不一致**。`Request.QueryString` 返回的是 ASP.NET 解码后的字符串，读取前编码错配就已经发生。

**1\. 为什么会出现乱码**

以“这”（Unicode `U+8FD9`）为例，不同编码方式产生的结果完全不同：

| 编码方式 | “这”的结果 | 说明 |
| --- | --- | --- |
| UTF-8 百分号编码 | `%E8%BF%99` | UTF-8 字节 `E8 BF 99` 的 URL 表示 |
| GB2312 百分号编码 | `%D5%E2` | GB2312 字节 `D5 E2` 的 URL 表示 |
| 旧式 Unicode 转义 | `%u8fd9` | 直接表示码位，非 GB2312 字节编码 |

百分号编码本身不携带字符集信息。服务器收到 `%E8%BF%99` 后，会先还原出字节 `E8 BF 99`，再按 `requestEncoding="gb2312"` 解释，结果无法还原为“这”，从而产生乱码。

`<httpRuntime targetFramework="4.8">` 会启用新版 ASP.NET 运行时兼容行为并推导部分默认配置。本例启用该属性后，回发 URL 的中文表示从旧式 `%u...` 变为 UTF-8 的 `%XX`，但服务端仍按 `gb2312` 解码，编码冲突因此暴露。

**2\. 为什么 PostBack 后乱码会加重**

Web Forms 回发时，浏览器会向表单 `action` 提交请求。如果每次回发都重新处理 QueryString，就会形成“错误解码 → 重新生成回发 URL → 再次错误解码”的循环，导致 URL 和读取结果越变越乱。排查时建议直接对比首次请求与每次 PostBack 的 `Request.RawUrl` 和表单 `action`，不要只看浏览器地址栏。

**3\. 修复方案**

*   **固定表单回发地址（页面级修复）**：在页面加载时保留当前原始 URL，避免 PostBack 改写 QueryString：

```
protected void Page_Load(object sender, EventArgs e)
{
    form1.Action = Request.RawUrl;
}

```

该方法只防止回发过程破坏 URL，无法修复首次请求本身已乱码的情况；若页面涉及 URL 重写或跨页回发，需确认兼容性。

*   **恢复旧版兼容行为（最简配置修复）**：若历史系统短期无法改代码，可移除 `<httpRuntime>` 中的 `targetFramework="4.8"`（保留超时、请求大小等其他属性）。此操作不会降级 .NET Framework，但可能影响验证控件、异步请求等默认行为，发布前需做回归测试。

*   **注意**：本例中 `<add key="aspnet:UseLegacyEncoding" value="true" />` 未能解决乱码，不建议作为修复手段。

*   **长期建议**：全链路统一为 UTF-8（请求、响应、URL 编码与解码保持一致），并对原始参数只做一次编码。

* * *

# **参考资料：**

*   [All about](https://devblogs.microsoft.com/dotnet/all-about-httpruntime-targetframework/)
*   [GlobalizationSection.RequestEncoding 属性](https://learn.microsoft.com/en-us/dotnet/api/system.web.configuration.globalizationsection.requestencoding?view=netframework-4.8.1)
*   [HtmlForm.Action 属性](https://learn.microsoft.com/en-us/dotnet/api/system.web.ui.htmlcontrols.htmlform.action?view=netframework-4.8.1)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
