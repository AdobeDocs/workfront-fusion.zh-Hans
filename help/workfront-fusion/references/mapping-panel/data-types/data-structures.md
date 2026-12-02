---
title: 数据结构
description: 数据结构是一个文档，它详细描述了要传输到Adobe Workfront Fusion的数据的格式。 根据此文档，场景编辑器能够确定哪个模块返回或接收哪种类型的数据。 数据结构文档最常用于序列化/解析数据格式，如JSON、XML、CSV等。
author: Becky
feature: Workfront Fusion
exl-id: 93abf8a5-a3a1-448e-834b-1cc81b88036b
TQID: 'https://experienceleague.adobe.com/e8cGFEEP3-wxExVZNNRG8bf-6CbpN56xGTGbHSV6MVg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 0af92f493d112c77e38ceab1cf131405def57c68
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 13%
---
# 数据结构

数据结构是一种文档或模式，用于详细描述Adobe Workfront Fusion中正在处理的数据的格式。 根据此文档，场景编辑器能够确定哪个模块返回或接收哪种类型的数据。 数据结构文档最常用于序列化/解析数据格式，如JSON、XML、CSV等。

您可以从“数据结构”页面或在需要数据结构规范的模块的设置中创建数据结构。

[数据类型](/help/workfront-fusion/references/mapping-panel/data-types/item-data-types.md)文章中介绍了支持的数据类型。


## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 包</td> 
   <td> <p>任意 Adobe Workfront Workflow 包以及任意 Adobe Workfront 自动化和集成包</p><p>Workfront Ultimate</p><p>Workfront Prime 和 Select 包，且需额外购买 Workfront Fusion。</p> </td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Adobe Workfront 许可证</td> 
   <td> <p>标准</p><p>工作版或更高版本</p> </td> 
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

## 查看和管理数据结构

“数据结构”页列出了您的团队拥有的数据结构。 对于每个结构，列表都显示该结构的名称、其ID以及是否启用了Strict模式。

要查看和管理数据结构，请执行以下操作：

1. 单击左侧面板中的&#x200B;**[!UICONTROL 数据结构]**。
1. （可选）要创建数据结构，请单击&#x200B;**创建数据结构**。

   有关创建数据结构的说明，请参阅创建和管理数据存储一文中的[设置数据结构](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure)。
1. （可选）要在列表中查找数据结构，请在&#x200B;**[!UICONTROL 搜索]**&#x200B;字段中输入其名称或ID。
1. （可选）要仅显示启用或禁用了Strict模式的结构，请单击&#x200B;**Strict**&#x200B;列标题中的下拉列表，然后选择要筛选的Strict状态来筛选列表。
1. （可选）要查看结构的字段和嵌套内容，请单击该结构的&#x200B;**[!UICONTROL 查看结构]**。
1. （可选）要查看结构的使用位置，请单击该结构的&#x200B;**[!UICONTROL 查看依赖项]**。

   引用结构的数据存储和方案将列出。 单击数据存储或方案以将其打开。

1. （可选）要更改结构的字段或严格设置，请单击该数据结构旁边的复选标记，然后单击屏幕底部栏中的&#x200B;**编辑**。

   如果现有数据存储或方案可能受此更改的影响，则在保存它之前会显示警告。

1. （可选）要删除结构，请单击该数据结构旁边的复选标记，然后单击屏幕底部栏中的&#x200B;**删除**。

   * 无法删除数据存储使用的结构。
   * 如果方案使用结构，则会显示警告。 要继续，请选择&#x200B;**[!UICONTROL 删除]**。
   * 如果Fusion无法检查结构是否正在使用中，则不会删除结构。

1. （可选）要一次删除多个结构，请单击要删除的数据结构旁边的复选标记，然后单击屏幕底部栏中的&#x200B;**删除**。

   Fusion会跳过无法删除的结构。 完成后，摘要会列出已删除的内容、跳过的内容以及失败的内容。

## 数据结构生成器

您并不总是需要创建数据结构。 Workfront Fusion可以从现有数据生成数据结构。 您可以提供一个数据示例，然后生成器会根据该数据示例自动创建一个数据结构。 之后，您可以根据需要手动修改创建的数据结构。

要生成数据结构，请参阅在项目数据存储中[设置数据结构](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure)。

![数据结构生成器](assets/data-structure-generator-350x341.jpg)
