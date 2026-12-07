---
title: 加速场景
description: 了解工作线程池、方案设置和方案设计如何影响方案的运行速度，以及如何加快、减慢或控制它们。
author: Becky
feature: Workfront Fusion
exl-id: d0639d59-091d-42c1-8c9b-3bbc2ce9b7a1
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2235'
ht-degree: 4%
---
# 加速场景

方案共享工作线程池。 本文中的每个设置或模式都会沿一条线移动场景，从最快到最受控制。 速度取决于一个场景可以同时使用多少工作人员，以及每次运行持续多长时间。

![处理20条消息的五种方式，从并行工作进程到计划批处理](assets/speed-options-overview.gif)

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Adobe Workfront 包</td>
   <td>
   <p>任意 Adobe Workfront Workflow 包以及任意 Adobe Workfront 自动化和集成包</p>
   <p>Workfront Ultimate</p>
   <p>Workfront Prime 和 Select 包，且需额外购买 Workfront Fusion。</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Adobe Workfront 许可证</td>
   <td>
   <p>标准</p>
   <p>工作版或更高版本</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">产品</td>
   <td>
   <p>如果您的组织使用的 Workfront Select 或 Prime 包不包含 Workfront 自动化和集成，则必须单独购买 Adobe Workfront Fusion。</p>
   </td>
  </tr>
 </tbody>
</table>

有关此表中信息的更多详细说明，请参阅[文档中的访问权限要求](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)。

+++

## 方案如何共享工作人员

方案被分配给工作线程池，它们的Webhook将消息放入池的一个队列中。 泳池里有数十名员工，每个免费员工都会立即接收下一个消息。 消息并行运行，这是排空队列的最快方式。

![三种情况将消息放入一个共享队列，而空闲工作人员各自接收下一条消息](assets/speed-shared-queue-and-workers.gif)

有关辅助进程池的详细信息，请参阅[辅助进程池](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/worker-pools.md)。

## 提高速度的方法

您可以通过以下方式加快方案的速度：

* **使用并行工作程序：**&#x200B;这是正常流程，如[方案如何共享工作程序](#how-scenarios-share-workers)中所述。 每个自由工作者都会接受下一个信息。
* **关闭连续处理：**&#x200B;然后，一个方案可以使用尽可能多的空闲工作进程。 有关详细信息，请参阅[连续处理](#sequential-processing)。
* **获取更大的批次：**&#x200B;每次调用或每次运行处理更多消息。 有关详细信息，请参阅[按计划批处理](#batch-on-a-schedule)。
* **移除或缩短睡眠时间：**&#x200B;每次睡眠都会让工作人员无所事事。 有关详细信息，请参阅[睡觉](#sleeps)。

有关如何更改方案设置的详细信息，请参阅[配置方案设置](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md)。

### 按计划批处理

当API接受批量为5的文件时，计划每分钟导入一次文件5个的方案。 吞吐量是每个间隔的批次大小，尽管栈很大。

![方案每分钟运行一次，每次运行导入五个文件](assets/speed-scheduled-batching.gif)

有关计划的详细信息，请参阅[计划方案](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)。

## 减缓或控制场景的方法

### 顺序处理

通常，免费员工会并行处理消息。 基于webhook的场景可以按顺序运行。 在[!UICONTROL 连续处理]打开的情况下，方案最多保留一个工作进程，因此它一次按顺序处理一条消息，即使有许多工作进程空闲也是如此。 1,000条报文排队，最后一条报文等待前面的999条报文。

![由1,000个点组成的网格逐个填充以显示连续处理](assets/speed-sequential-processing.gif)

有关设置的信息，请参阅配置方案设置一文中的[顺序处理](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#sequential-processing)。

### 顺序批处理

并行webhook方案对于目标系统可能太快，而顺序方案可能太慢。 保持[!UICONTROL 连续处理]处于打开状态，但通过设置[!UICONTROL 最大循环数]，让每次运行都从队列中获取批次。 方案仍保留一个工作进程并每次进行一个调用，而批处理大小将设置速度。 目标系统不会一次看到多个调用。

在下面的示例中，当同时处理20条消息和4个调用时，需要10秒；当依次处理5和40秒时，需要16秒。

![20个消息并行处理，一次处理一个，连续批处理为5个](assets/speed-sequential-batching.gif)

有关设置的信息，请参阅配置方案设置一文中的[最大循环数](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#maximum-number-of-cycles)。

### 计划运行

计划的运行从不重叠。 如果当下一个勾号到达时，仍继续运行，则会跳过该勾号。 在当前执行完成之前，不会开始任何新的执行，下次运行将在下一刻开始。 一次长期运行需要花费整个周期。

![在长时间运行仍在执行时，计划刻度被延迟](assets/speed-scheduled-runs.gif)

有关计划的详细信息，请参阅[计划方案](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)。

### 数据存储中的公平队列

当目标系统（如DAM）每次接受一个写操作时，写入顺序是控制速度的唯一方法。 首先，先出使一个小项目等待一个先到的大项目的所有资产。 如果秩序良好，这两个项目就会轮流进行。

在以下示例中，项目A有1,000个资源，项目B有10个资源，每次写入持续10秒。 在先进先出方面，项目B将等待约2.8小时。 如果订单合理，项目B将等待3分钟20秒，项目A将延迟100秒。

![两个栏显示DAM写入的顺序，先入先出与公平顺序比较](assets/speed-fair-order.gif)

为了创建公平的顺序，请将工作放入数据存储中，并让一个连续场景每次都写入排名最低的项目。

![摄取场景填充排序的数据存储，调度程序将最低排名写入DAM](assets/speed-fair-queue-pattern.gif)

模式使用两种方案：

* **摄取场景：**&#x200B;以webhook开头的快速连续场景。 它会将每个资产的一个记录写入数据存储。 它不执行DAM调用并且不睡觉。
* **Dispatcher方案：**&#x200B;计划、顺序方案和写入DAM的唯一方案。 在每个周期中，它首先搜索按等级排序的待处理记录，然后搜索到达，限制为1。 它标记进行中的记录、写入记录并标记完成。

轮是调度程序最后获取的记录的排名。 新项目从当前轮开始，因此它将加入旋转，而不是跳转整行或在其后跟随。 使用以下公式计算每个记录的排名：

`rank = max(round, project's last rank) + 1`

有关如何创建数据存储区的详细信息，请参阅[创建和管理数据存储区](/help/workfront-fusion/create-scenarios/map-data/data-stores.md)。 有关如何添加、搜索和更新数据存储中的记录的详细信息，请参阅[数据存储模块](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md)。 有关如何计划Dispatcher方案的详细信息，请参阅[计划方案](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)。

### 睡觉

只能把睡眠当做最后的手段。 每条信息都要有人睡觉，员工什么都不做。

在连续情况下，只有一名工作人员，因此每次睡眠都会延迟整个队列。 在以下示例中，每条消息需要2秒的工作时间，而睡眠时间会增加3秒。 对于一个工作人员，1,000条消息需要33分钟（不进入睡眠状态）和83分钟（进入睡眠状态）。

![包含和不包含睡眠模块的顺序方案](assets/speed-sleeps-sequential.gif)

如果没有顺序处理，其他工作人员会继续工作。 对于相同的4个工作人员，队列的清除速度仍比正常情况慢2.5倍，用时20分50秒，而不是8分20秒。 每个休眠工作进程也不可用于池中的其他所有场景。

![使用多个工作程序（包含或不包含睡眠模块）的情况](assets/speed-sleeps-not-sequential.gif)

有关睡眠模块的信息，请参阅“工具”模块一文中的[睡眠](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md#sleep)。

## 拆分工作或调用其他方案的方法

### 使用HTTP调用子方案

父方案可以调用具有[!UICONTROL HTTP]模块的子方案。 子方案从自定义webhook开始。 父项是否等待取决于子项是否以[!UICONTROL Webhook响应]模块结束：

* **该子项没有Webhook响应模块：** webhook一次应答`200 Accepted`。 父方案将继续运行，但没有结果，而子方案则自行运行。
* **子进程以Webhook响应模块结束：**&#x200B;父进程的[!UICONTROL HTTP]模块等待并获取子进程的结果。 父级最多等待5分钟。 之后，通常由于没有辅助进程可用，因此它将获得`200 Accepted`并且没有结果。

等待是孩子的队列等待加上孩子的运行时间，最长5分钟。

![父方案调用包含和不包含Webhook响应模块的子方案](assets/speed-http-to-child-webhook.gif)

有关如何创建自定义webhook和添加Webhook响应模块的更多信息，请参阅[Webhook](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md)。 有关如何配置HTTP模块的详细信息，请参阅[HTTP模块](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md)。 有关5分钟webhook响应超时的详细信息，请参阅[Fusion性能护栏](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#webhooks)。

### 链条：等待或开火，然后忘记

[!UICONTROL 链]连接器调用子方案。 默认情况下，父方案会等待并获取子方案的输出，并且该等待不计入父方案的40分钟超时。 使用[!UICONTROL Fire和Forge]，父项会立即继续，但不会学习子项是否运行、成功或失败。 默认情况下，[!UICONTROL Fire and Forge]处于关闭状态。

子方案必须到达每个路由上的父]模块的[!UICONTROL 返回响应。 否则，父级将永远等待。

在以下示例中，父运行在等待子级并返回输出时耗时30秒，在[!UICONTROL Fire and Forge]且没有输出时耗时10秒。

![等待子方案的父方案与触发和忘记进行比较](assets/speed-chain-connector.gif)

有关链接方案如何工作的详细信息，请参阅[将多个方案链接在一起](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md)。 有关如何配置链模块的详细信息，请参阅[链模块](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md)。 有关方案超时的详细信息，请参阅[Fusion性能护栏](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#scenarios)。

### 迭代器和聚合器

迭代器将数组转换为单独的捆绑包。 之后的模块在同一工作程序上以每个捆绑运行一次，一个接一个。 聚合器将捆绑包聚集到一起，因此8个调用将变为1个批量调用或1个文件。

在以下示例中，每个项目一个调用需要8个项目花费16秒，而一个批量调用需要5秒。

![处理了八个项目，每个项目一个调用，一个聚合器和一个批量调用](assets/speed-iterator-and-aggregator.gif)

有关详细信息，请参阅[迭代器模块](/help/workfront-fusion/references/modules/iterator-module.md)和[聚合器模块](/help/workfront-fusion/references/modules/aggregator-module.md)。

### 扇出到子方案

仅迭代器一次处理一个项目。 相反，将每个项目发送到子方案，将[!UICONTROL Chain]设置为[!UICONTROL Fire and Forge]或者对webhook进行HTTP调用。 自由劳动者则同时管理这些孩子。 等待每个子进程会使该进程再次按顺序进行。

在下面的示例中，20个项目每个需要10秒。 一次运行迭代器需要3分20秒。 与4名免费工作人员一起使用仅需51秒即可完成火灾和忘记操作。 等待每个孩子需要3分25秒。

在一次运行中迭代器处理了![20个项目，扩展到了子方案，并等待每个子方案](assets/speed-fan-out.gif)

有关如何配置链和HTTP模块的更多信息，请参阅[链模块](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md)和[HTTP模块](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md)。

### Webhook优先级

池中的所有方案共享一个队列。 当许多自动化设备在争夺工人时，一个重要的信息可能会在其他设备后面。 给它的webhook一个更高的优先级，免费员工优先处理它的消息。 不会中断正在进行的运行。 您在[!UICONTROL Webhooks]页面的[!UICONTROL 优先级]列中设置优先级。 团队管理员、组织管理员和组织所有者可以对其进行更改。

在以下示例中，当来自webhook B的重要消息到达时，一个工作进程处于空闲状态，并且来自webhook A的6条消息被排入队列。 每条消息需要4秒钟。 具有相同优先级的B将等待23秒。 对于高优先级，B等待3秒。

![一个辅助进程从具有相同优先级且高优先级为webhook B的两个webhook接收消息](assets/speed-webhook-priority.gif)

有关如何设置webhook优先级的更多信息，请参阅“编辑webhook”一文中的[设置webhook的优先级](/help/workfront-fusion/manage-scenarios/edit-webhooks.md#set-a-webhooks-priority)。

## 设置速度的内容摘要

| 方法 | 作用 | 速度 |
| --- | --- | --- |
| 并行工作程序 | 方案共享一个工作线程池和一个队列，每个空闲工作线程都接收下一条消息。 睡眠使工作人员保持忙碌，因此它会计算每条消息的时间。 | 每条消息的每秒消息数≈空闲工作进程÷时间 |
| 顺序处理 | 最多保留一个工作人员，因此消息一次按顺序运行一个。 | 每秒消息数= 1 ÷（工作+睡眠） |
| 顺序批处理 | 每次保留一个工作进程和一个调用，但每次运行会占用一个批次。 | 每秒消息数=每次运行的批处理大小÷时间 |
| 批量计划 | 栈可以是任何大小。 速度由运行项数和运行开始频率来设置。 | 每分钟物料数=批次大小÷间隔 |
| 计划运行 | 运行从不重叠。 跳过了运行期间到达的刻度。 | 一次只运行一次 |
| 单线程目标 | 秩序是唯一的杠杆。 数据存储和一个顺序调度程序首先获得最低排名。 | 排名= max(round， project&#39;s last rank) + 1 |
| 子webhook的HTTP | 仅当子项具有Webhook响应模块时，父项才会等待子项的答案，最长为5分钟。 | 父等待=子队列等待+子运行时间，最多5分钟 |
| 链接 | 等待将返回子项的输出。 “Fire and Force”可立即释放父级，但隐藏子级的结果。 | 父运行=自己的工作+子运行（等待）或自己的工作（触发并忘记） |
| 迭代器和聚合器 | 迭代器为每个项目运行下一个模块一次。 聚合器将多个捆绑包转换为一个调用或文件。 | 调用=项目（迭代器）或1（具有聚合器） |
| 扇出 | 无需等待即可将每个项目移交给子方案。 | ≈项目时间×每个项目÷空闲工作线程的时间 |
| Webhook优先级 | 优先级较高的Webhook首先处理。 | 更高的优先级，先获得 |
| 睡觉 | 每封邮件都付费，而工作人员什么都不做。 | 每条消息的时间=工作+睡眠 |
