# 问题描述

Service Fabric部署失败，错误信息： Provisioning of VM extension ConfigureVM has timed out.  Extension provisioning has taken too long to complete. The extension did not report a message. More information on troubleshooting is available at [https://aka.ms/VMExtensionCSEWindowsTroubleshoot](https://aka.ms/VMExtensionCSEWindowsTroubleshoot "Original URL: https://aka.ms/VMExtensionCSEWindowsTroubleshoot. Click or tap if you trust this link.")

# 问题解答

当VM Extension配置失败后，配置的日志会记录在虚拟机中的  `C:\WindowsAzure\Logs\Plugins\Microsoft.Compute.CustomScriptExtension 目录中。所以可以查看文件中详细的错误信息。`

只是，通常Timeout类错误可以通过重试的方式来缓解。所以本次错误，通过重新部署Service Fabric就可以缓解。

# 参考资料

Troubleshoot and support ：[https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows#troubleshoot-and-support](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows#troubleshoot-and-support)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
