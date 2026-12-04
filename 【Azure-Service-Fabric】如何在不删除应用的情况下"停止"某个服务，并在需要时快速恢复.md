# 问题描述

在 Service Fabric 群集中，一个 Application（如`fabric:/MySFApp02`）下通常包含一个或多个服务（如`fabric:/MySFApp02/MyStatelessType`）。在实际运维中，经常会遇到这样的需求：

- 想把 Application 下的**某一个服务暂时停掉**（例如暂停某个后台任务、临时下线某个接口、节省资源）；
- **不想删除整个 Application**，也不想重新上传、注册程序包；
- 希望在需要时能**快速把这个服务重新启动起来**。

那么问题来了：**Service Fabric 中有没有办法在不删除整个应用的情况下，把某个服务"停掉"，之后再"启动"它？**

# **问题解答**

## 一：Service Fabric 应用的三层结构

首先，一起来理解 Service Fabric 中应用的组成层次：

| 层级 | 说明 | 创建命令 | 删除命令 |
| --- | --- | --- | --- |
| ① 程序包（Image Store） | 上传到群集映像存储的应用程序包 | `Copy-ServiceFabricApplicationPackage` | `Remove-ServiceFabricApplicationPackage` |
| ② 应用类型 / 版本 | 已注册（Provision）的应用类型，如`myApp02Type 1.0.0` | `Register-ServiceFabricApplicationType` | `Unregister-ServiceFabricApplicationType` |
| ③ 应用实例 | 运行中的应用，如`fabric:/MySFApp02` | `New-ServiceFabricApplication` | `Remove-ServiceFabricApplication` |
| ④ 服务实例 | 应用中的具名服务，如`fabric:/MySFApp02/MyStatelessType` | `New-ServiceFabricService` | `Remove-ServiceFabricService` |

注意：**每一层的删除只影响该层本身**。删除服务（第 ④ 层）不会影响应用实例、应用类型和程序包；删除应用实例（第 ③ 层）也不会影响已注册的应用类型和程序包。

## 二：Service Fabric 没有原生的"停止/启动服务"操作

与 IIS 或 Windows 服务不同，Service Fabric**没有提供对服务的 Stop / Start 命令**。

Service Fabric 的设计理念是"声明期望状态"：只要服务存在，群集就会持续维持其期望的实例数或副本数，实例意外退出也会被自动拉起。

常见的几种思路对比如下：

| 思路 | 是否可行 | 说明 |
| --- | --- | --- |
| 删除整个 Application | 可行但影响范围大 | 应用下的所有服务都会被删除，粒度过粗 |
| 调整 InstanceCount | 不适合"停止" | 用于扩缩容，官方文档未提供将服务缩到 0 来"暂停"的方式 |
| 在节点上重启代码包 | 不适合 | 只会重启进程，群集会马上把服务重新拉起 |
| **删除单个服务，需要时重建** | **推荐** | 只移除该服务实例，应用、应用类型、程序包全部保留，可快速重建 |

## 三：删除单个服务 → 需要时基于已注册的服务类型重建

因为应用类型已经注册在群集中，应用 Manifest 中定义的**服务类型（Service Type）会一直保留**。

删除服务后，可以随时基于同一个服务类型重新创建一个同名服务，通常几秒到几十秒即可完成，无需重新上传或注册程序包。

由于服务一旦删除，其配置信息将无法再从群集中查到，**删除前必须先记录原服务的关键参数**。下面先给出重建前的参数检查表，再分别提供**SFX（图形界面）**和**PowerShell（命令行）**两个版本的操作步骤。

重建服务时，以下参数必须与原服务保持一致，否则服务的运行方式、实例分布或客户端访问可能发生变化。

其中**Partition Scheme、Instance Count、Service Package Activation Mode**三项最容易被忽略，请重点核对。

| # | 参数 | 含义 / 常见取值 | 在哪里查看（删除前） | 重建时如何填写 |
| --- | --- | --- | --- | --- |
| 1 | **Service Name** | 服务的完整名称，如`fabric:/MySFApp02/MyStatelessType` | SFX 左侧树 / 服务页标题 | 填写**完全相同**的名称，否则客户端或反向代理将无法按原名称访问 |
| 2 | **Service Type Name / 版本** | 服务类型名称及 Service Manifest 版本，如`MyStatelessType`1.0.0 | 服务**Essentials**页的 Service Type、Service Type Version | 在应用**Service Types**列表中选择同一类型点击**Create** |
| 3 | **Service Kind** | Stateless（无状态）或 Stateful（有状态） | 服务**Essentials**页 | 本方案仅建议用于 Stateless |
| 4 | **Partition Scheme（分区方案）**⭐ | **Singleton**：单一分区（无状态服务最常见）；**Int64Range**：按整数范围分区；**Named**：按名称分区 | SFX：服务**Details**页中的 PartitionDescription；或展开服务，点击分区 GUID 查看**Partition Kind**（服务下只有 1 个分区时通常为 Singleton）<br>PowerShell：`PartitionSchemeDescription`、`Get-ServiceFabricPartition`输出中的`PartitionKind` | 选择相同方案。Int64Range 需同时填写 Partition Count、Low Key、High Key；Named 需填写全部分区名称。**不要选择 Invalid** |
| 5 | **Instance Count（实例数）**⭐ | 固定数字（如 1、3）表示运行的实例个数；**-1**表示在每个可用节点上各运行一个实例 | SFX：服务**Essentials**页的 Instance Count，或**Details**页<br>PowerShell：`InstanceCount` | 填写原值；若原值为 -1，重建时也要填 -1 |
| 6 | **Minimum Instance Count / Percentage** | 升级或停用节点时需保持可用的最少实例数 / 比例 | SFX：服务**Essentials**页的 Minimum Instance Count<br>PowerShell：`MinInstanceCount`、`MinInstancePercentage` | 在**Show Advanced Options**中填写原值 |
| 7 | **Service Package Activation Mode**⭐ | **SharedProcess**（默认）：同一节点上的实例共用一个服务包进程；**ExclusiveProcess**：每个实例独立启动一份服务包，运行在各自的进程中 | SFX：服务**Details**页<br>PowerShell：`ServicePackageActivationMode` | 选择相同模式。**该值创建后无法修改**，选错只能删除后再重建 |
| 8 | **Placement Constraints（放置约束）** | 限制服务只能运行在符合条件的节点上，如`NodeType == FrontEnd` | 服务**Essentials**页的 Placement Constraints 卡片，或**Details**页<br>PowerShell：`PlacementConstraints` | 原样填写；原服务无约束则留空 |
| 9 | **Service DNS Name** | 通过 DNS 服务访问时使用的名称 | 服务**Details**页<br>PowerShell：`ServiceDnsName` | 如有，原样填写 |
| 10 | **Placement Policies / Service Correlations / Metrics** | 放置策略、服务关联、负载指标等高级配置 | 服务**Details**页 | 如有，在**Show Advanced Options**中逐项添加 |

## 四：删除/重建方案

### 1：使用 Service Fabric Explorer（SFX）删除服务

- 打开 Service Fabric Explorer（如`https://&lt;集群FQDN&gt;:19080/Explorer`），选择客户端证书登录。
- 在左侧树中依次展开**Applications**> 应用类型（如`myApp02Type`）> 应用（如`fabric:/MySFApp02`），选中要停用的服务（如`fabric:/MySFApp02/MyStatelessType`）。
- **重建前先记录参数**：按照**2.4 重建前参数检查表**逐项记录，重点是 Partition Scheme、Instance Count 和 Service Package Activation Mode。建议对服务的**Essentials**页和**Details**页截图存档。
- 点击右上角**Actions**>**Delete Service**。
- 在弹出的**Confirm Service Deletion**对话框中，输入完整的服务名称（如`fabric:/MySFApp02/MyStatelessType`），点击**Delete Service**。

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261204183540855-1044799114.png)

删除完成后，该服务从左侧树中消失，但应用`fabric:/MySFApp02`及应用类型`myApp02Type`仍然存在。

### 2：使用 Service Fabric Explorer（SFX）重建服务

- 在左侧树中选中应用（如`fabric:/MySFApp02`）。
- 在**Essentials**页面底部找到**Service Types**列表，可以看到服务类型`MyStatelessType`（Stateless，Manifest 版本 1.0.0）仍然存在。
- 点击该服务类型对应的**Create**按钮，打开**Create Service**对话框：

- **Service Name**：填写原来的服务名称，如`fabric:/MySFApp02/MyStatelessType`（保持名称不变，客户端才能继续通过原名称访问）；
- **Service Package Activation Mode**：按检查表第 7 项选择，与原服务保持一致（默认 SharedProcess）；
- 展开**Show Advanced Options**，按检查表第 4、5、6、8 项填写 Partition Scheme、Instance Count、Minimum Instance Count、Placement Constraints 等，与原服务保持一致。

- 点击**Create**完成重建。

![image](https://img2024.cnblogs.com/blog/2127802/202612/2127802-20261204183702786-1893934663.png)

重建后，在左侧树中可以重新看到该服务，等待其 Health State 变为**OK**即表示服务已恢复运行。

# 参考资料

使用 Azure Service Fabric Explorer 将群集可视化（Azure 中国）[https://docs.azure.cn/zh-cn/service-fabric/service-fabric-visualizing-your-cluster](https://docs.azure.cn/zh-cn/service-fabric/service-fabric-visualizing-your-cluster)

Visualizing your cluster using Azure Service Fabric Explorer[https://learn.microsoft.com/en-us/azure/service-fabric/service-fabric-visualizing-your-cluster](https://learn.microsoft.com/en-us/azure/service-fabric/service-fabric-visualizing-your-cluster)

Azure Service Fabric 托管模型（SharedProcess / ExclusiveProcess，Azure 中国）[https://docs.azure.cn/zh-cn/service-fabric/service-fabric-hosting-model](https://docs.azure.cn/zh-cn/service-fabric/service-fabric-hosting-model)