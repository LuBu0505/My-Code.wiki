# 问题描述

根据Azure Batch的入门文档（使用 Azure 门户创建 Batch 帐户并运行作业 : [https://docs.azure.cn/zh-cn/batch/quick-create-portal](https://docs.azure.cn/zh-cn/batch/quick-create-portal)），创建了Batch Account, Pool, Job, Task. 并且成功运行。
![image.png](https://upload-images.jianshu.io/upload_images/26015776-ea8c0af52917285c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


这时候，想要在Batch的Task中执行多个CMD指令，尝试写多行执行。类似如下:
```
cmd /c  "echo %date% %time%" 
cmd /c "set AZ_BATCH & timeout /t 90 > NUL" 
cmd /c "timeout /nobreak /t 50" 
cmd /c "echo 'what is your name?'" 
cmd /c "echo %date% %time%"

```

测试发现，只是执行了第一行指令。那么，如何在Task中执行多个CMD指令呢？
![image.png](https://upload-images.jianshu.io/upload_images/26015776-f43476805045bf7a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 问题解答 

其实就是要考虑如何让CMD执行多次指令，所以可以使用“ & ”连接符。

> 若要对 `<string>` 使用多个命令，请用命令分隔符 && 分隔它们。 例如：
> 
> <command1>&&<command2>&&<command3>

### 修改后的指令为：
```
cmd /c  "echo %date% %time% & set AZ_BATCH & timeout /t 90 > NUL & timeout /nobreak /t 10 & echo 'what is your name?' & echo %date% %time% & for %I in (1,2,3,4,5,6) do echo '%time%'   "

```

### 本地执行效果：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-7857df58b6eb5a3d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### Azure Batch Task执行效果：
![image.png](https://upload-images.jianshu.io/upload_images/26015776-72466a626cd71456.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


# 参考资料

cmd ： [https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/cmd#remarks](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/cmd#remarks)

快速入门：使用 Azure 门户创建 Batch 帐户并运行作业 : [https://docs.azure.cn/zh-cn/batch/quick-create-portal](https://docs.azure.cn/zh-cn/batch/quick-create-portal)


> 当在复杂的环境中面临问题，格物之道需：浊而静之徐清，安以动之徐生。 云中，恰是如此!
