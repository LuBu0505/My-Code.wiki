# 问题描述

Nodejs Function，使用Blob Trigger用于处理上传到Storage Blob的文件，但是最近发现偶发报错：Exception while executing function: Functions.AzureBlobTrigger ---> Microsoft.Azure.WebJobs.Script.Workers.WorkerProcessExitException : node exited with code -1073740791 (0xC0000409)

# 问题解答

根据错误消息的编码[-1073740791 (0xC0000409)]，查到错误消息为 STATUS_STACK_BUFFER_OVERRUN，称栈缓冲区溢出异常，说明系统在此应用程序中检测到基于堆栈的缓冲区溢出。

从此错误中可以判断中，报错与函数在执行时所占用的内存大小有关，经过对成功和失败处理的结果对比，最终发现是触发函数的Blob文件大小相关。 

*   当上传文件小于50MB时，函数执行正常。
*   当上传文件大于50MB时，函数异常退出。

但是，根据对Blob Trigger的描述分析，它本身并没有对文件的大小由任何限制，所以无法通过修改配置/参数的方式缓解问题。同时，函数的后端实例的内存大小也是可能导致出现  STATUS_STACK_BUFFER_OVERRUN -1073740791 (0xC0000409) 的因素之一。  

最终，在没有好的办法之前，通过限制Blob 文件大小的方式临时缓解。

# 参考资料

Function App的并发和内存使用情况：[https://learn.microsoft.com/zh-cn/azure/azure-functions/functions-bindings-storage-blob-trigger?tabs=python-v2%2Cin-process&pivots=programming-language-javascript#concurrency-and-memory-usage](https://learn.microsoft.com/zh-cn/azure/azure-functions/functions-bindings-storage-blob-trigger?tabs=python-v2%2Cin-process&pivots=programming-language-javascript#concurrency-and-memory-usage)

STATUS_STACK_BUFFER_OVERRUN doesn’t mean that there was a stack buffer overrun : [https://devblogs.microsoft.com/oldnewthing/20190108-00/?p=100655](https://devblogs.microsoft.com/oldnewthing/20190108-00/?p=100655)

> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
