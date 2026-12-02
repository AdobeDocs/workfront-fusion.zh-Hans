---
title: Power BI模块
description: 使用 Adobe Workfront Fusion 需要在拥有 Adobe Workfront 许可的基础上另行购买 Workfront Fusion 许可。
author: Becky
feature: Workfront Fusion
exl-id: 73eb70e1-3f3d-419d-9cde-3ec3cda224f8
TQID: 'https://experienceleague.adobe.com/JYHqJHWDLrc6DDe6L8UwgKUCU0nxXib0ESCGYdMz4nQ'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e1f947788b59c7bc668bb5f751b8726ed2fd3177
workflow-type: tm+mt
source-wordcount: '3277'
ht-degree: 16%
---
# [!DNL Power BI]模块

[!DNL Power BI]是一个应用程序，它允许您可视化数据并向利益相关者展示数据。 它可以获取来自各种来源的数据。

>[!NOTE]
>
>Workfront Fusion不是数据源。 虽然Workfront Fusion可以创建和使用数据源，但它不会存储您的数据。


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
   <td role="rowheader">Adobe Workfront Fusion 许可证</td> 
   <td>
   <p>基于操作：适用于拥有基于操作的许可证的组织</p>
   <p>基于连接器（旧版）：Workfront Fusion for Work Automation and Integration </p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">产品</td> 
   <td>
   <p>如果您的组织使用的 Workfront Select 或 Prime 包不包含 Workfront 自动化和集成，则必须单独购买 Adobe Workfront Fusion。</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

有关此表中信息的更多详细说明，请参阅[文档中的访问权限要求](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)。

有关 Adobe Workfront Fusion 许可证的详细信息，请参阅 [Adobe Workfront Fusion 许可证](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md)。

+++

## Microsoft Power BI API信息

Microsoft Power BI连接器使用以下对象：

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">基本 URL</td> 
   <td> https://api.powerbi.com/v1.0</td> 
  </tr> 
  <tr> 
   <td role="rowheader">API 版本</td> 
   <td> v1.0 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">API 标记</td> 
   <td>v1.0.2</td> 
  </tr>
 </tbody> 
 </table>

## 将 [!DNL Power BI] 连接到 Workfront Fusion {#connect-power-bi-to-workfront-fusion}

* [使用个人帐户将Power BI连接到Workfront Fusion](#connect-power-bi-to-workfront-fusion-using-a-personal-account)
* [使用服务主体将Power BI连接到Workfront Fusion](#connect-power-bi-to-workfront-fusion-using-a-service-principal)

### 使用个人帐户将Power BI连接到Workfront Fusion

有关使用个人帐户将您的[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅[创建与Adobe Workfront Fusion的连接 — 基本说明](/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md)。

### 使用服务主体将Power BI连接到Workfront Fusion

您可以创建使用服务主体（应用程序API连接）而不是个人帐户的连接。 当您希望连接作为应用程序或服务标识而不是作为特定人员运行时，这将很有用。 例如，如果某人离开公司或更改密码，则集成不会中断，这可能会很有用。

+++ 展开可查看有关使用服务主体将Power BI连接到Adobe Workfront Fusion的说明。

>[!IMPORTANT]
>
>此连接类型适用于[应用程序](#apps)类别中的模块之外的所有[!DNL Power BI]模块。 应用程序模块不支持服务主体身份验证。 要使用它们，请创建与个人帐户的连接。

* [使用服务主体将Power BI连接到Workfront Fusion的先决条件](#prerequisites-to-connecting-power-bi-to-workfront-fusion-using-a-service-principal)
* [在Microsoft Entra ID中创建应用程序注册](#create-the-app-registration-in-microsoft-entra-id-service-principal)
* [创建客户端密码](#create-a-client-secret-service-principal)
* [收集您的连接详细信息](#collect-your-connection-details-service-principal)
* [授予服务主体访问Power BI的权限](#give-the-service-principal-access-to-power-bi)
* [创建连接](#create-the-connection-service-principal)

#### 使用服务主体将Power BI连接到Workfront Fusion的先决条件

要创建此连接，您需要满足以下条件：

* 在Microsoft Entra ID中&#x200B;**全局管理员**&#x200B;或&#x200B;**应用程序管理员**&#x200B;访问权限，以注册应用程序。 如果您没有此访问权限，请让您的IT或身份团队中的某人为您完成该步骤。
* 管理员访问Power BI，为服务主体授予访问Power BI内容的权限。 此人通常与管理Microsoft Entra ID的人不同。

#### 在Microsoft Entra ID（服务主体）中创建应用程序注册 {#create-the-app-registration-in-microsoft-entra-id-service-principal}

1. 登录到[!DNL Microsoft Entra]管理中心。
1. 转到&#x200B;**[!UICONTROL 应用注册]** > **[!UICONTROL 新注册]**。
1. 为应用程序提供一个清晰且可识别的名称。 例如：`Workfront Fusion Power BI Integration`。
1. 将&#x200B;**[!UICONTROL 重定向URI]**&#x200B;保留为空。 此连接不涉及通过浏览器登录的任何人。
1. Select **[!UICONTROL 注册]**。
1. 继续[创建客户端密钥](#create-a-client-secret-service-principal)。

#### 创建客户端密码 {#create-a-client-secret-service-principal}

1. 在新应用注册中，转到&#x200B;**[!UICONTROL 证书和密钥]**。
1. Select **[!UICONTROL 新的客户端密钥]**，添加说明，并选择有效期。
1. Select **[!UICONTROL 添加]**。
1. 立即复制密码的&#x200B;**[!UICONTROL 值]**。 它只显示一次。 如果您在复制它之前导航离开，则必须创建一个新路径。
1. 继续[收集您的连接详细信息](#collect-your-connection-details-service-principal)。

#### 收集您的连接详细信息（服务主体） {#collect-your-connection-details-service-principal}

1. 在应用程序注册的&#x200B;**[!UICONTROL 概述]**&#x200B;页面中，注意以下值。 在模块中创建连接时输入这些参数。

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 租户ID]</td>
      <td>在概述页面上，标记为<b>目录（租户） ID</b>。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 客户端 ID]</td>
      <td>在概述页面上，标记为<b>应用程序（客户端） ID</b>。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 客户端密钥]</td>
      <td>您在<a href="#create-a-client-secret-service-principal" class="MCXref xref">中创建客户端密钥</a>中复制的值。</td>
     </tr>
    </tbody>
   </table>

1. 继续[授予服务主体访问Power BI](#give-the-service-principal-access-to-power-bi)的权限。

#### 授予服务主体访问Power BI的权限

在Microsoft Entra ID中注册应用程序只会创建其标识。 它尚未授予应用程序访问您的[!DNL Power BI]数据的任何权限。 您在[!DNL Power BI]中授予该访问权限。

有关说明，请参阅Power BI文档。

#### 创建连接 {#create-the-connection-service-principal}

1. 在[!DNL Power BI]模块中，单击[!UICONTROL 连接]字段旁边的&#x200B;**[!UICONTROL 添加]**&#x200B;以打开&#x200B;**[!UICONTROL 创建连接]**&#x200B;框。
1. 在[!UICONTROL 连接类型]字段中，选择&#x200B;**[!UICONTROL Microsoft Power BI （应用程序API）]**。
1. 填写以下字段：

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 连接名称]</td>
      <td>输入正在创建的连接的名称。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 租户ID]</td>
      <td>从应用程序注册的“概述”页面中输入<b>目录（租户） ID</b>。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 客户端 ID]</td>
      <td>在应用程序注册的“概述”页面中输入<b>应用程序（客户端） ID</b>。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 客户端密钥]</td>
      <td>输入您在<a href="#create-a-client-secret-service-principal" class="MCXref xref">中创建客户端密钥</a>中复制的客户端密钥值。</td>
     </tr>
    </tbody>
   </table>

1. 点击&#x200B;**[!UICONTROL 继续]**&#x200B;保存连接并返回模块。

   如果一切设置正确，连接验证成功。

+++

## [!DNL Power BI] 模块及其字段

在您配置 [!DNL Power BI] 时，Workfront Fusion 会显示以下字段。 除这些字段外，根据您的应用程序或服务访问权限级别，可能会显示更多字段。 模块中的加粗标题表示必填字段。

如果您看到字段或功能上方的映射按钮，可使用它为该字段设置变量和函数。 有关详细信息，请参阅[在Adobe Workfront Fusion中将信息从一个模块映射到另一个模块](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)。

![映射切换](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [仪表板](#dashboards)
* [报告](#reports)
* [数据集](#dataset)
* [应用程序](#apps)
* [其他](#other)

### 仪表板

* [创建功能板](#create-a-dashboard)
* [获取功能板](#get-a-dashboard)
* [获取功能板拼贴](#get-a-dashboard-tile)
* [列出功能板磁贴](#list-dashboard-tiles)
* [列出仪表板](#list-dashboards)

#### [!UICONTROL 创建仪表板]

此操作模块将创建一个新仪表板。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 名称]</td>
      <td>输入或映射功能板的名称。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>Select或映射将拥有新功能板的组的ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 获取仪表板]

此操作模块检索指定功能板的元数据。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 输入功能板ID]</td>
      <td>
        <p>Select或映射选项以选择要为其检索元数据的功能板。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 功能板ID]</td>
      <td>
        <p>输入或映射要为其检索元数据的仪表板的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>Select或映射拥有您要为其检索元数据的功能板的组的ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 获取仪表板磁贴]

此操作模块可检索指定功能板拼贴的元数据。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 输入功能板ID]</td>
      <td>
        <p>Select或映射选项以选择要检索的仪表板详细信息。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 功能板ID]</td>
      <td>
        <p>输入或映射要检索其详细信息的仪表板的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 拼贴ID]</td>
      <td>输入或映射要检索其详细信息的[!DNL Power BI]拼贴的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>Select或映射拥有您要检索的拼贴的组的ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出仪表板磁贴]

此搜索模块可检索功能板磁贴的列表。

<table>
<col/>
<col/>
<tbody>
  <tr>
    <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 输入功能板ID]</td>
    <td>
      <p>Select或映射选项以选择要列出其图块的仪表板。</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 功能板ID]</td>
    <td>
      <p>输入或映射包含要列出的图块的仪表板的ID。</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 组ID]  </td>
    <td>Select或映射拥有包含要列出的图块的功能板的组的ID。</td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 限制]  </td>
    <td>
      <p>输入或映射每次场景执行周期中该模块允许返回的最大记录数量。</p>
    </td>
  </tr>
</tbody>
</table>

#### [!UICONTROL 列出仪表板]

此搜索模块可检索功能板列表。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>
        <p>Select或映射拥有要列出的功能板的组的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>输入或映射每次场景执行周期中该模块允许返回的最大记录数量。</p>
      </td>
    </tr>
  </tbody>
</table>

### 报告

* [复制报告](#copy-a-report)
* [删除报告](#delete-a-report)
* [获取报表](#get-a-report)
* [列表报告](#list-reports)

#### [!UICONTROL 复制报告]

此操作模块复制现有报表。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 输入报表ID]</td>
      <td>
        <p>Select或映射选项以选择要复制的报表。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 报表ID]</td>
      <td>
        <p>输入或映射要复制的报表的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>Select或映射拥有要复制的报表的组的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 新复制的报表名称]</td>
      <td>输入或映射新报表的名称。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 删除报告]

此操作模块删除报表。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 输入报表ID]</td>
      <td>
        <p>Select或映射选项以选择要删除的报表。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 报表ID]</td>
      <td>
        <p>输入或映射要删除的报表的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>Select或映射拥有要删除的报表的组的ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 获取报表]

此操作模块检索指定报表的元数据。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 输入报表ID]</td>
      <td>
        <p>Select或映射选项以选择要为其检索元数据的报表。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 报表ID]</td>
      <td>
        <p>输入或映射要为其检索元数据的报表的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>Select或映射拥有您要为其检索元数据的报表的组的ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出报告]

此搜索模块可检索报告列表。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>
        <p>Select或映射拥有要列出的报告的组的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>输入或映射每次场景执行周期中该模块允许返回的最大记录数量。</p>
      </td>
    </tr>
  </tbody>
</table>


### 数据集

* [在数据集表中添加/删除行](#add-or-delete-rows-in-a-dataset-table)
* [创建数据集](#create-a-dataset)
* [删除数据集](#delete-a-dataset)
* [获取数据集](#get-a-dataset)
* [列出数据集](#list-datasets)
* [刷新数据集](#refresh-a-dataset)

#### [!UICONTROL 在数据集表中添加或删除行]

此操作模块添加或删除指定推送数据集表的行。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 输入表]</td>
      <td>Select或映射选项以选择包含要调整的表的数据集。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 数据集ID]</td>
      <td>输入或映射包含要添加或删除的行的数据集的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 表名称]  </td>
      <td>
        <p>输入或映射包含要添加或删除的行的表的名称。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>输入或映射拥有数据集的组的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Select操作]</td>
      <td>
        <p>Select或映射您要执行的操作。</p>
        <ul>
          <li>
            <p>[!UICONTROL 添加行]</p>
          </li>
          <li>
            <p>[!UICONTROL Delete All Rows]</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 行]</td>
      <td>
        <p>添加行字段。</p>
        <ul>
          <li>
            <p><b>[!UICONTROL 键]</b>
            </p>
            <p>输入或映射密钥名称。</p>
          </li>
          <li>
            <p><b>[!UICONTROL 字段类型]</b>
            </p>
            <p>Select或映射字段类型：</p>
            <ul>
              <li>
                <p>布尔值</p>
              </li>
              <li>
                <p>日期</p>
              </li>
              <li>
                <p>文本</p>
              </li>
              <li>
                <p>数值</p>
              </li>
            </ul>
          </li>
          <li>
            <p>[!UICONTROL 值]</p>
            <p>输入或映射键值。</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 创建数据集]

此操作模块将创建新数据集。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 名称]</td>
      <td>输入或映射数据集的名称。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>Select或映射将拥有新数据集的组的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 默认模式]</td>
      <td>
        <p>Select或映射数据集的默认模式：</p>
        <ul>
          <li>
            <p><b>[!UICONTROL As Azure]</b>：与有实时连接的数据集 [!DNL Azure Analysis Service]</p>
          </li>
          <li>
            <p><b>[!UICONTROL As on Prem]</b>：与[!DNL On-premise Analysis]服务有实时连接的数据集</p>
          </li>
          <li>
            <p><b>[!DNL Push]</b>：允许以编程方式访问将数据推入的数据集 [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Push Streaming]</b>：支持数据流式传输并允许以编程方式访问将数据推入的数据集 [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Streaming]</b>：支持数据流的数据集</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 表]</td>
      <td>向数据集添加表。 有关字段，请参阅<a href="#Table" class="MCXref_0">表字段</a></td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Data sources]</td>
      <td>添加数据源。 有关字段，请参阅<a href="#Data" class="MCXref_0">数据源字段</a>。</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Default Retention Policy]  </td>
      <td>
        <p>Select或映射数据集的有意政策：</p>
        <ul>
          <li>
            <p>[!UICONTROL 无]</p>
          </li>
          <li>
            <p>[!UICONTROL 基本FIFO]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

##### 表格字段

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 名称]</td>
      <td>
        <p>  输入或映射表的名称。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 列]</td>
      <td>
        <p>添加列：</p>
        <ul>
          <li>
            <p><b>[!UICONTROL 名称]</b>
            </p>
            <p>输入（映射）列名。</p>
          </li>
          <li>
            <p><b>[!UICONTROL 数据类型]</b>
            </p>
            <p>Select或映射数据类型：</p>
            <ul>
              <li>
                <p>[!UICONTROL 字符串]</p>
              </li>
              <li>
                <p>[!UICONTROL 整数]</p>
              </li>
              <li>
                <p>[!UICONTROL Boolean]</p>
              </li>
              <li>
                <p>[!UICONTROL 日期时间]</p>
              </li>
            </ul>
          </li>
          <li>
            <p><b>[!UICONTROL 格式字符串]</b>
            </p>
            <p>输入（映射）格式字符串。</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 行]</td>
      <td>输入或映射行详细信息。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Measures]</td>
      <td>为表添加度量。</td>
    </tr>
  </tbody>
</table>

##### 数据源字段

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 数据库]  </td>
      <td>
        <p>输入或映射要使用的数据库。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Server]  </td>
      <td>
        <p>输入或映射要使用的服务器的名称。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL URL]  </td>
      <td>
        <p>输入或映射要使用的URL。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 数据源ID]</td>
      <td>
        <p>  输入或映射数据源的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 数据源类型]  </td>
      <td>
        <p>Select或映射数据源类型。 示例： SQL。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 网关ID]  </td>
      <td>输入或映射要使用的网关ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 删除数据集]

此操作模块删除数据集。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 输入报表ID]</td>
      <td>
        <p>Select或映射选项以选择要删除的数据集。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 报表ID]</td>
      <td>
        <p>输入或映射要删除的数据集的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>Select或映射拥有要删除的数据集的组的ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 获取数据集]

此操作模块检索指定数据集的元数据。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 输入报表ID]</td>
      <td>
        <p>Select或映射选项以选择要为其检索元数据的报表。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 报表ID]</td>
      <td>
        <p>输入或映射要为其检索元数据的数据集的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>Select或映射拥有要为其检索元数据的数据集的组的ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出数据集]

此搜索模块可检索数据集列表。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>Select或映射拥有您要为其检索元数据的报表的组的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]</td>
      <td>
        <p>输入或映射每次场景执行周期中该模块允许返回的最大记录数量。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 刷新数据集]

此操作模块刷新指定的数据集。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 输入数据集]</td>
      <td>Select或映射选项以选择要刷新的数据集。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 数据集ID]</td>
      <td>输入或映射要刷新的数据集的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 表名称]  </td>
      <td>
        <p>输入或映射包含要添加或删除的行的表的名称。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 组ID]  </td>
      <td>输入或映射拥有数据集的组的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Notify选项]  </td>
      <td>
        <p>Select或映射选项以通知：</p>
        <ul>
          <li>
            <p>[!UICONTROL Mail On Completion]</p>
          </li>
          <li>
            <p>[!UICONTROL 失败时发送邮件]</p>
          </li>
          <li>
            <p>[!UICONTROL 无通知]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### 应用程序

>[!NOTE]
>
>应用程序模块不支持服务主体连接类型。 有关详细信息，请参阅[使用服务主体将Power BI连接到Workfront Fusion](#connect-power-bi-to-workfront-fusion-using-a-service-principal)。

* [获取应用程序](#get-an-app)
* [获取应用程序仪表板](#get-an-apps-dashboard)
* [获取应用程序的报表](#get-an-apps-report)
* [列出应用程序的控制面板](#list-apps-dashboards)
* [列出应用程序的报表](#list-apps-reports)
* [列出应用程序](#list-apps)
* [Watch应用程序](#watch-apps)

#### [!UICONTROL 获取应用]

此操作模块可检索指定应用程序的元数据。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 应用程序ID]  </td>
      <td>
        <p>Select或映射您要检索的应用程序的ID。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 获取应用程序的仪表板]

此操作模块可检索指定应用程序功能板的元数据。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 应用程序ID]  </td>
      <td>
        <p>Select或映射包含要检索的功能板的应用程序的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 报表ID]</td>
      <td>
        <p>  Select或映射要检索的功能板的ID。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 获取应用的报告]

此操作模块检索指定应用程序报表的元数据。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 应用程序ID]  </td>
      <td>
        <p>Select或映射包含要检索的报表的应用程序的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 报表ID]</td>
      <td>
        <p>  Select或映射要检索的报表的ID。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出应用]

此搜索模块可检索已安装的所有应用程序的列表。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>输入或映射每次场景执行周期中该模块允许返回的最大记录数量。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出应用的控制面板]

此搜索模块从指定的应用程序中检索功能板列表。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 应用程序ID]</td>
      <td>Select或映射您要从中列出功能板的应用程序的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>输入或映射每次场景执行周期中该模块允许返回的最大记录数量。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出应用的报告]

此搜索模块从指定的应用程序中检索所有报表的列表。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 应用程序ID]</td>
      <td>Select或映射您要从中列出报表的应用程序的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>输入或映射每次场景执行周期中该模块允许返回的最大记录数量。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 观看应用]

此触发器模块会在应用程序更新时启动方案。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>输入或映射每次场景执行周期中该模块允许返回的最大记录数量。</p>
      </td>
    </tr>
  </tbody>
</table>

### 其他

#### [!UICONTROL 进行API调用]

此操作模块对[!DNL Power BI] API执行API调用。

<table style="table-layout:auto"> 
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Power BI]帐户连接到Workfront Fusion的说明，请参阅<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">创建与Adobe Workfront Fusion的连接 — 基本说明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL 路径]</p>
      </td>
      <td>
        <p>输入相对于 <code>https://api.powerbi.com</code> 的路径。 示例：<code>/v1.0/myorg/datasets</code>。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL 方法]</p>
      </td>
      <td>
        <p>Select配置API调用所需的[!UICONTROL HTTP]请求方法。 有关更多信息，请参阅[!UICONTROL HTTP]请求方法。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 标头]</td>
      <td>
        <p>以标准 JSON 对象的形式添加请求标头。</p>
        <p>例如， <code>{"Content-type":"application/json"}</code></p>
        <p>Workfront Fusion会自动添加授权标头和x-api-key标头。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 查询字符串]  </td>
      <td>
        <p>输入请求的查询字符串。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 正文]</td>
   <td> <p>以标准 JSON 对象的形式添加 API 调用的正文内容。</p> <p>注意：  <p>在 JSON 中使用 <code>if</code> 等条件语句时，需将引号置于条件语句外部。</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td>     </tr>
  </tbody>
</table>
