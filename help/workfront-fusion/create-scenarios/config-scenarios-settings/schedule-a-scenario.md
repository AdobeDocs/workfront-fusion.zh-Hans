---
content-type: reference
title: 计划场景
description: 默认情况下，场景每15分钟运行一次。 您可以通过定义激活方案运行的时间和频率来更改此设置。 融合场景可以计划为每5分钟运行一次。
author: Becky
feature: Workfront Fusion
recommendations: noDisplay, noCatalog
exl-id: 9b74af0d-e7ff-4bf5-974e-0651d0d51f71
TQID: 'https://experienceleague.adobe.com/jWWR3vbD-ShhjTws5p3Gx24C2YfL-qYKHXyssnR-dFM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '599'
ht-degree: 17%
---
# 计划场景

默认情况下，场景每15分钟运行一次。 您可以通过定义激活方案运行的时间和频率来更改此设置。 融合场景可以计划为每5分钟运行一次。

方案的计划运行从不重叠。 有关详细信息，请参阅文章“加速方案”中的[计划的运行](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#scheduled-runs)和[按计划批处理](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#batch-on-a-schedule)。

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
   <p>如果您的组织使用的 Workfront Select 或 Prime 包不包含 Workfront 自动化和集成，则必须单独购买 Adobe Workfront Fusion。</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

有关此表中信息的更多详细说明，请参阅[文档中的访问权限要求](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)。

+++

## 计划场景

1. 单击左侧面板中的&#x200B;**方案**&#x200B;选项卡。
1. Select要计划的方案。
1. 在“方案详细信息”页面的右上角，单击&#x200B;**[!UICONTROL 选项]** > **[!UICONTROL 计划]**

   或

   单击方案触发器模块上的&#x200B;**[!UICONTROL 计划]**&#x200B;图标（时钟）。

1. 在下列字段中输入信息：

   <table style="table-layout:auto">   
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL 运行方案]</td> 
      <td> <p>Select您希望运行方案的频率，然后选择时间间隔。</p> 
       <ul> 
        <li> <p><strong>[!UICONTROL ，按固定间隔]</strong> </p> <p>输入两次执行之间的分钟数。 默认值为15分钟。</p> </li> 
        <li> <p><strong>[!UICONTROL 一次]</strong> </p> <p>输入您希望方案运行的日期和时间。 使用格式<code>MM/DD/YYYY h:mm A</code>。 示例：<code>06/25/2019 11:00 PM</code>。</p> </li> 
        <li> <p><strong>[!UICONTROL 每天]</strong> </p> <p>输入您希望方案运行的时间。 使用格式<code>h:mm A</code>。 示例：<code>11:00 PM</code>。</p> </li> 
        <li> <p><strong>[!UICONTROL 一周天数]</strong> </p> <p>天数：Select您希望方案在一周中运行的天数。 您可以选择一天或多天。</p> <p>时间：输入您希望方案在选定日期运行的时间。 使用格式<code>h:mm A</code>。 示例： <code>11:00 PM</code></p> </li> 
        <li> <p><strong>[!UICONTROL 每月日期]</strong> </p> <p>天数：Select您希望方案在一个月中运行的天数。 您可以选择一天或多天。</p> <p>时间：输入您希望方案在选定日期运行的时间。 使用格式<code>h:mm A</code>。 示例： <code>11:00 PM</code></p> </li> 
        <li> <p><strong>[!UICONTROL 指定日期]</strong> </p> <p>月：Select您希望运行方案的月。 您可以选择一个或多个月份。</p> <p>天数：Select您希望方案在一个月中运行的天数。 您可以选择一天或多天。</p> <p>时间：输入您希望方案在选定日期运行的时间。 使用格式<code>h:mm A</code>。 示例： <code>11:00 PM</code></p> </li> 
       </ul> <p>注：方案必须存在日期才能在该日期运行。 例如，仅安排在每月第31天的方案将不会在2月、4月、6月、9月或11月运行，因为这些月份没有第31天。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 高级计划]</td> 
      <td>您可以定义运行方案的特定时间间隔。 您可以指定一天中的时间间隔、工作日或月。 对于每个间隔，单击<strong>[!UICONTROL 添加]</strong>并按照[!UICONTROL 运行场景]字段中所述填写字段。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 开始]</td> 
      <td>输入您希望方案运行的日期和时间。 使用格式<code>MM/DD/YYYY h:mm A</code>。 示例：<code>06/25/2019 11:00 PM</code>。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 结尾]</td> 
      <td>输入您希望方案运行之前的日期和时间。 使用格式<code>MM/DD/YYYY h:mm A</code>。 示例：<code>06/25/2019 11:00 PM</code>。</td> 
     </tr> 
    </tbody> 
   </table>

1. 单击&#x200B;**[!UICONTROL 确定]**&#x200B;保存计划设置并返回方案。
