---
title: Acrobat模块中的Analyzer
description: 在Adobe Workfront Fusion场景中，您可以将文档上传到Acrobat中的Analyzer，搜索已处理的文档，并检索从这些文档提取的结构化见解。
author: Becky
feature: Workfront Fusion, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
source-git-commit: 9ac4e656c05bdb453f45bf1c3610d36e2fbbdeef
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 30%
---
# [!DNL Analyzer in Acrobat] 模块

在Adobe Workfront Fusion场景中，您可以将文档上传到[!DNL Analyzer in Acrobat]，搜索已处理的文档，并检索从这些文档提取的结构化分析。

[!DNL Analyzer in Acrobat]处理文档（PDF、DOC和DOCX）并从这些文档中提取结构化、可审核的分析。 您可以使用提取的值自动执行工作流。 例如，您可以填写附加到请求的合同中的表单。

有关创建场景的说明，请参阅[创建场景：文章索引](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)中的相关文章。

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
   <p>如果您的组织使用的 Workfront Select 或 Prime 包不包含 Workfront 自动化和集成，则必须单独购买 Adobe Workfront Fusion。</p>
   </td> 
  </tr>
 </tbody> 
</table>

有关此表中信息的更多详细说明，请参阅[文档中的访问权限要求](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)。

有关 Adobe Workfront Fusion 许可证的详细信息，请参阅 [Adobe Workfront Fusion 许可证](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md)。

+++

## 先决条件

要使用[!DNL Analyzer in Acrobat]模块，您必须在Adobe Developer Console中拥有技术帐户。 技术帐户使用OAuth服务器到服务器身份验证，因此连接不依赖于单个用户的登录。

要创建技术帐户，您必须具有开发人员访问权限，或成为组织的系统管理员。

有关创建技术帐户的说明，请参阅Adobe Acrobat开发人员文档中的[Adobe Acrobat Sign Analyzer REST API概述](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer)。

要上传文档，连接必须代表用户执行。 该用户必须与技术帐户位于同一帐户中，并且必须为其列入允许列表。 有关列入允许列表用户的信息，请参阅[Adobe Acrobat Analyzer REST API概述](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer)中的“启用X代表访问”。

## 将 [!DNL Analyzer in Acrobat] 连接到 Workfront Fusion {#connect-analyzer-in-acrobat-to-workfront-fusion}

要创建与[!DNL Analyzer in Acrobat]的连接，您需要在Adobe Developer Console项目中从OAuth服务器到服务器凭据获取客户端ID、客户端密钥和作用域。 有关信息，请参阅[先决条件](#prerequisites)。

1. 在任意[!DNL Analyzer in Acrobat]模块中，单击&#x200B;**[!UICONTROL 连接]**&#x200B;字段旁边的&#x200B;**[!UICONTROL 添加]**。
1. 填写以下字段：

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 连接名称]</td>
      <td>输入连接名称。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 环境]</td>
      <td>Select（无论您是连接到生产环境还是非生产环境）。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 类型]</td>
      <td>选择连接服务帐户还是个人帐户。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Adobe IMS环境]（高级）</td>
      <td>Select颁发凭据访问令牌的Adobe IMS环境。 默认值为<b>[!UICONTROL Production]</b>。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 代表用户]</td>
      <td>
       <p>以<code>email:{email}</code>或<code>userid:{userGuid}</code>的格式输入此连接所代表的用户。</p>
       <p>上载文档需要此字段。 对于其他操作而言，它是可选的。 用户必须与您的技术帐户使用相同的帐户，并且必须列入允许列表。 如果将此字段留空，则会从访问令牌中获取调用方。</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 客户端 ID]</td>
      <td>输入Adobe Developer Console凭据中的客户端ID。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 客户端密码]</td>
      <td>输入Adobe Developer Console凭据中的客户端密钥。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 范围]</td>
      <td>输入来自Adobe Developer Console凭据的逗号分隔范围。 默认值为 <code>openid,AdobeID,additional_info.projectedProductContext</code>。</td>
     </tr>
    </tbody>
   </table>

1. 单击&#x200B;**[!UICONTROL 继续]**&#x200B;以创建连接并返回模块。

## [!DNL Analyzer in Acrobat] 模块及其字段

在您配置 [!DNL Analyzer in Acrobat] 模块时，Workfront Fusion 会显示以下字段。 除这些字段外，根据您的应用程序或服务访问权限级别，可能会显示更多 [!DNL Analyzer in Acrobat] 字段。 模块中的加粗标题表示必填字段。

如果您看到字段或功能上方的映射按钮，可使用它为该字段设置变量和函数。 有关详细信息，请参阅[将信息从一个模块映射到另一个模块](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)。

![映射切换](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [文档](#documents)
* [属性](#attributes)
* [其他](#other)

### 文档

* [查找文档](#find-documents)
* [获取提取的值](#get-extracted-values)
* [上传文档](#upload-a-document)

#### [!UICONTROL 查找文档]

此模块可搜索文档或检索其处理状态。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Analyzer in Acrobat]帐户连接到Workfront Fusion的说明，请参阅本文中的<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">将Acrobat中的Analyzer连接到Workfront Fusion</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 过滤器表达式]</td>
   <td>输入或映射筛选器表达式，作为[!DNL Analyzer in Acrobat] <code>FilterExpression</code>对象。 对象支持嵌套的<code>andExpressions</code>或<code>filter</code>。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 限制]</td>
   <td>输入或映射每个方案执行周期中您希望模块返回的最大文档数。 默认值为 <code>10</code>。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 文档ID]</td>
   <td>对于每个要查找的文档，单击<b>添加项</b>并输入或映射文档的ID。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 收藏集ID]</td>
   <td>输入或映射包含要查找的文档的集合的ID。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 连接器ID]</td>
   <td>输入或映射文档来源的连接器ID。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 属性ID]</td>
   <td>对于要按其筛选文档的每个属性，单击<b>添加项</b>并输入或映射该属性的ID。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 状态]</td>
   <td>对于要按其筛选文档的每个处理状态，单击<b>添加项</b>并选择状态。</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL 获取提取的值]

此模块可检索文档详细信息和提取的属性值。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Analyzer in Acrobat]帐户连接到Workfront Fusion的说明，请参阅本文中的<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">将Acrobat中的Analyzer连接到Workfront Fusion</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 文档 ID]</td>
   <td>输入或映射要检索其详细信息和提取值的文档ID。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 收藏集ID]</td>
   <td>输入或映射包含文档的集合的ID。</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL 上载文档]

此模块将文档上传到[!DNL Analyzer in Acrobat]进行处理。

>[!NOTE]
>
>要上传文档，需要连接中的&#x200B;**[!UICONTROL 代表用户]**&#x200B;字段。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Analyzer in Acrobat]帐户连接到Workfront Fusion的说明，请参阅本文中的<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">将Acrobat中的Analyzer连接到Workfront Fusion</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 来源文件]</td>
   <td>从上一个模块中选择源文件，或映射源文件的名称和数据。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 收藏集ID]</td>
   <td>对于要将文档添加到的每个集合，单击<b>添加项</b>并输入或映射集合的ID。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: The screenshot shows the Source file options (a file from an earlier module, or Map) and the Collection IDs field, with no help text. The Source file description uses the standard wording from other connectors. Confirm the fields that appear when Map is selected, and confirm that Collection IDs are the collections that the uploaded document is added to. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### 属性

* [查找相关属性](#find-relevant-attributes)

#### [!UICONTROL 查找相关属性]

此模块可检索可用于搜索的属性组。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Analyzer in Acrobat]帐户连接到Workfront Fusion的说明，请参阅本文中的<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">将Acrobat中的Analyzer连接到Workfront Fusion</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Include]</td>
   <td>对于每个要包含在响应中的属性源，单击<b>添加项</b>并输入或映射该源。 如果未添加任何模块，则模块默认为<code>user</code>。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 展开]</td>
   <td>对于每个要包含在响应中的附加字段，请单击<b>添加项</b>，然后输入或映射该字段。 如果不添加任何响应，则响应不会展开。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 排除]</td>
   <td>对于要从响应中排除的每个属性状态，单击<b>添加项</b>并输入或映射该状态。 如果不添加任何属性，则不会排除任何属性。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 收藏集ID]</td>
   <td>输入或映射集合的ID (UUID)，以按其筛选属性。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the values that can be added in the Includes, Expand, and Exclude fields, and add them to the descriptions above if users need them. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### 其他

* [发起自定义 API 调用](#make-a-custom-api-call)

#### [!UICONTROL 发起自定义 API 调用]

此模块对您组织的[!DNL Analyzer in Acrobat] API进行自定义API调用。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 连接]</td>
   <td> <p>有关将[!DNL Analyzer in Acrobat]帐户连接到Workfront Fusion的说明，请参阅本文中的<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">将Acrobat中的Analyzer连接到Workfront Fusion</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL URL]</p> </td> 
   <td> <p>输入相对于您的[!DNL Analyzer in Acrobat]基本URL的路径。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL 方法]</p> </td> 
   <td> <p>选择用于配置此 API 调用的 HTTP 请求方法。 有关更多信息，请参阅 <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP 请求方法</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 标头]</td> 
   <td> <p>以标准 JSON 对象的形式添加请求标头。</p> <p>例如， <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion 会自动添加授权标头。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 查询字符串]</td> 
   <td> <p>输入请求的查询字符串。 对于每个键/值对，单击<b>添加项</b>并输入键和值。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 正文]</td> 
   <td> <p>以标准 JSON 对象的形式添加 API 调用的正文内容。</p> <p>注意：  <p>在 JSON 中使用 <code>if</code> 等条件语句时，需将引号置于条件语句外部。</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

