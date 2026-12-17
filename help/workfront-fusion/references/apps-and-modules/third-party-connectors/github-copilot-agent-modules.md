---
title: GitHub Copilot代理模块
description: 在Adobe Workfront Fusion场景中，您可以向GitHub Copilot发送文本提示并在场景中使用其响应，还可以将其连接到多个第三方应用程序和服务。
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: f028260039043815e90f42a0ace4a3ba2b5a844f
workflow-type: tm+mt
source-wordcount: '2444'
ht-degree: 10%
---
# [!DNL GitHub Copilot Agent] 模块

在Adobe Workfront Fusion中使用[!DNL GitHub Copilot Agent]向[!DNL GitHub Copilot]发送文本提示并在场景中使用其响应。 应用程序通过您的[!DNL GitHub]帐户连接，可用的模型和访问权限取决于该帐户的[!DNL Copilot]资格和[!DNL GitHub]策略。

有关创建场景的说明，请参阅[创建场景：文章索引](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)中的相关文章。

有关模块的详细信息，请参阅[模块：文章索引](/help/workfront-fusion/references/modules/modules-toc.md)下的相关文章。

>[!NOTE]
>
>[!DNL GitHub Copilot Agent]连接器当前为Beta版。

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

* 您必须有权访问Workfront Fusion，并且有权配置要使用的场景和连接。
* 连接使用的[!DNL GitHub]帐户必须具有合格的[!DNL GitHub Copilot]访问权限。
* 要使用GitHub **执行模式上的**&#x200B;启动，[!DNL GitHub]帐户还必须具有对所选存储库的访问权限，以及使用GitHub托管的代理执行的权限。
* [!DNL GitHub]组织或企业规则、应用程序审批、单点登录(SSO)、令牌权限和使用限制可能会影响您的访问。
* 根据您的[!DNL GitHub]计划和使用规则，使用[!DNL Copilot]可能会产生费用。

>[!NOTE]
>
>连接测试成功验证您的[!DNL GitHub]身份。 它不会验证您是否具有[!DNL Copilot]权限或创建云任务的权限。 您的连接可用的模型列表不能证明您的帐户已授权每个执行模式。

## 将 [!DNL GitHub Copilot Agent] 连接到 Workfront Fusion {#connect-github-copilot-agent-to-workfront-fusion}

您可以使用[!DNL GitHub] OAuth连接或[!DNL GitHub]细粒度令牌将[!DNL GitHub Copilot Agent]连接到Workfront Fusion。

* [使用GitHub OAuth将GitHub Copilot代理连接到Workfront Fusion](#connect-github-copilot-agent-to-workfront-fusion-using-github-oauth)
* [使用细粒度令牌将GitHub Copilot代理连接到Workfront Fusion](#connect-github-copilot-agent-to-workfront-fusion-using-a-fine-grained-token)

### 使用GitHub OAuth将GitHub Copilot代理连接到Workfront Fusion

1. 将[!DNL GitHub Copilot Agent]模块添加到您的方案。
1. 在&#x200B;**[!UICONTROL 身份验证]**&#x200B;字段中，选择&#x200B;**[!UICONTROL GitHub OAuth]**。
1. 单击&#x200B;**[!UICONTROL 连接]**&#x200B;字段旁边的&#x200B;**[!UICONTROL 添加]**。
1. 根据需要填写以下字段：

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 连接名称]</td>
      <td>输入连接名称。</td>
     </tr>
     <tr>
      <td role="rowheader">[！UICONTROL允许访问专用存储库]</td>
      <td>
       <p>可选。 此选项默认处于关闭状态。 如果您只在Fusion</b>执行模式下使用<b>等待，则将其关闭。</p>
       <p>对于[!DNL GitHub] OAuth应用程序，启用此选项将请求广泛的<code>repo</code>范围。 它不会仅授予您在该模块中命名的存储库的访问权限。</p>
       <p>如果更改此选项，请在[!DNL GitHub]上重新连接并批准更改，以使更改生效。 关闭该选项不会撤销现有授权。 要删除授权，请在[!DNL GitHub]中撤销应用程序的授权。</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 客户端 ID]</td>
      <td>可选高级字段。 要使用自定义[!DNL GitHub] OAuth客户端，请在此处输入其客户端ID及其客户端密钥。 要使用Workfront Fusion OAuth客户端，请将此字段和客户端密钥留空。</td>
     </tr>
     <tr>
      <td role="rowheader">[！UICONTROL客户端密码]</td>
      <td>可选高级字段。 如果您输入了客户端ID，请输入自定义[!DNL GitHub] OAuth客户端的客户端密钥。 切勿在提示、示例、屏幕截图或支持消息中包含客户端密码。</td>
     </tr>
    </tbody>
   </table>

1. 单击&#x200B;**[!UICONTROL 继续]**，登录到[!DNL GitHub]，并授权该应用程序。
1. Select您创建的连接。 模块会加载其剩余的字段。

默认情况下，连接请求<code>读取:user</code> 范围，它本身不授予对专用存储库的访问权限。 如果您使用[!DNL GitHub]应用用户令牌，请在[!DNL GitHub]中配置存储库权限和安装访问权限。 选择OAuth范围不会授予这些权限。

当[!DNL GitHub]发出可用的刷新令牌时，Workfront Fusion会尝试刷新过期的OAuth凭据。 如果刷新凭据缺失、过期或撤消，则必须重新连接。

### 使用细粒度令牌将GitHub Copilot代理连接到Workfront Fusion

1. 在[!DNL GitHub]中，创建一个细粒度个人访问令牌，该令牌具有适用于您要执行的操作且您的组织允许的存储库访问权限和权限。
1. 将[!DNL GitHub Copilot Agent]模块添加到您的方案。
1. 在&#x200B;**[!UICONTROL 身份验证]**&#x200B;字段中，选择&#x200B;**[!UICONTROL GitHub细粒度令牌]**。
1. 单击&#x200B;**[!UICONTROL 连接]**&#x200B;字段旁边的&#x200B;**[!UICONTROL 添加]**。
1. 请输入连接名称，然后在&#x200B;**[!UICONTROL GitHub细粒度令牌]**&#x200B;字段中输入您的令牌。
1. 单击&#x200B;**[!UICONTROL 继续]**，然后选择您创建的连接。

连接接受细粒度令牌（以<code>github_pat_开头）</code>). 它拒绝传统的个人访问令牌（以<code>ghp_开头）</code>).

您负责在细粒度令牌过期时替换它。 Workfront Fusion不会刷新您提供的令牌。

连接接受的细粒度令牌可能仍没有权限执行每个[!DNL Copilot]操作。 不要仅为了抑制授权错误而授予更广泛的权限。

## [!DNL GitHub Copilot Agent] 模块及其字段

在您配置 [!DNL GitHub Copilot Agent] 模块时，Workfront Fusion 会显示以下字段。 除这些字段外，根据您的应用程序或服务访问权限级别，可能会显示更多字段。 模块中的加粗标题表示必填字段。

如果您看到字段或功能上方的映射按钮，可使用它为该字段设置变量和函数。 有关详细信息，请参阅[将信息从一个模块映射到另一个模块](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)。

![映射切换](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [处理提示](#process-a-prompt)
* [获取执行状态](#get-execution-status)

### 处理提示

此模块向[!DNL GitHub Copilot]发送提示。 根据您选择的执行模式，模块会等待文本响应，或将任务提交到[!DNL GitHub]。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[！UICONTROL Authentication]</td>
   <td>Select要使用的连接类型： <b>[！UICONTROL GitHub OAuth]</b>（默认）或<b>[！UICONTROL GitHub细粒度令牌]</b>。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 连接]</td>
   <td>Select选定类型的[!DNL GitHub]连接。 有关将[!DNL GitHub Copilot Agent]连接到Workfront Fusion的说明，请参阅本文中的<a href="#connect-github-copilot-agent-to-workfront-fusion" class="MCXref xref">将GitHub Copilot代理连接到Workfront Fusion</a>。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL Prompt]</td>
   <td>
    <p>输入或映射要发送的文本。 提示不能为空白，并且不能大于32 KiB的UTF-8数据。 限制基于字节而不是字符。</p>
    <p>提示将发送至[!DNL GitHub]和[!DNL Copilot]。</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL模型]</td>
   <td>Select模型。 模型列表取决于您的[!DNL GitHub]帐户。 默认值为<b>[！UICONTROL Automatic]</b>。 如果选择<b>[！UICONTROL Automatic]</b>，则模块不会报告使用了哪个模型。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL执行模式]</td>
   <td>
    <p>Select您希望模块以何种方式运行：</p>
    <ul>
     <li><p><b>[！UICONTROL Wait in Fusion]</b>（默认）：模块将等待文本响应，以供后续模块使用。</p>
      <p>有关详细信息，请参阅<a href="#wait-in-fusion" class="MCXref xref">Fusion中的等待</a>。</p></li>
     <li><p><b>[！UICONTROL Start on GitHub]</b>：模块为[!DNL GitHub]存储库提交任务，并在[!DNL GitHub]确认提示后返回。 模块不会等待任务完成。</p>
      <p>有关详细信息，请参阅<a href="#start-on-github" class="MCXref xref">在GitHub上启动</a>。</p></li>
    </ul>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL GitHub存储库]</td>
   <td>如果已选择<b>[！UICONTROL Start on GitHub]</b>，请以<code>owner/repository</code>格式输入存储库。 请勿输入URL或GitLab存储库。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL Branch]</td>
   <td>如果已选择<b>[！UICONTROL Start on GitHub]</b>，请输入要与任务关联的[!DNL GitHub]分支的名称。 如果将此字段留空，则使用默认分支。 此字段不会创建分支。</td>
  </tr>
 </tbody>
</table>

#### 在Fusion中等待

模块将等待文本响应，并将它提供给场景中的后续模块。

* 响应仅为文本。 模块无法访问存储库文件、运行工具、创建分支或进行提交。
* 每个调用都是独立的。 您无法继续等待会话，或稍后使用&#x200B;**[!UICONTROL 获取执行状态]**&#x200B;模块查找该会话。
* 模块为此模式返回的执行ID并不表示存在[!DNL GitHub]云任务。

有关使用此模式的示例，请参阅[示例：在方案](#example-use-a-text-response-in-a-scenario)中使用文本响应。

#### 在GitHub上开始

模块为您选择的存储库提交提示，并在[!DNL GitHub]确认提交时返回。

* 状态为<code>的结果已提交</code> 并不表示任务已完成。 这也并不意味着创建了分支、提交或拉取请求。
* 根据您的[!DNL GitHub]权限和策略，[!DNL GitHub]的远程代理可以使用工具并更改存储库。 Fusion ]**中**[!UICONTROL &#x200B;等待的纯文本限制不适用于此模式。
* [!DNL GitHub]在提交后管理任务的运行时和保留。 停止Workfront Fusion场景不会取消远程任务。
* 没有用于取消远程任务的模块。 Workfront Fusion不会自动重试开始提交。

>[!IMPORTANT]
>
>如果提交模糊失败，则可能已存在[!DNL GitHub]任务。 在重试之前，请检查您的[!DNL GitHub]任务历史记录以及模块返回的任何执行ID或任务URL。 请勿为此模式配置自动重试。 不配置场景错误处理以重新提交“开始”操作而不首先检查。

要查看任务对话和结果，请使用[!DNL GitHub]。

#### 输出

模块在&#x200B;**[!UICONTROL 数据]**&#x200B;集合中返回其结果。 返回的字段取决于执行模式。

<table style="table-layout:auto">
 <col>
 <col>
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader"><b>字段</b></td>
   <td><b>在Fusion中等待</b></td>
   <td><b>在GitHub上开始</b></td>
   <td><b>描述</b></td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL执行ID]</td>
   <td>是</td>
   <td>是</td>
   <td>对于“Wait in Fusion”，为本地会话的ID。 对于在GitHub上启动，为已提交的[!DNL GitHub]任务的ID。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL连接器状态]</td>
   <td><code>completed</code></td>
   <td><code>submitted</code></td>
   <td>模块的结果。 这不是[!DNL GitHub]任务的最终状态。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL响应文本（等待）]</td>
   <td>是</td>
   <td>否</td>
   <td>[!DNL Copilot]生成的文本。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL请求的模型（等待）]</td>
   <td>是</td>
   <td>否</td>
   <td>所请求的模型的ID。 它可能是<code>auto</code>。 它不一定是[!DNL GitHub]使用的模型。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL GitHub存储库]</td>
   <td>否</td>
   <td>是</td>
   <td>您输入的存储库。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL GitHub任务URL（如果提供）]</td>
   <td>否</td>
   <td>有时</td>
   <td>任务的URL，当[!DNL GitHub]提供一个URL。 不要从执行ID构建任务URL。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL开始于]</td>
   <td>是</td>
   <td>否</td>
   <td>操作开始的时间。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL完成于（等待）]</td>
   <td>是</td>
   <td>否</td>
   <td>响应完成的时间。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL提交于（开始）]</td>
   <td>否</td>
   <td>是</td>
   <td>提交任务的时间。 这不是完成任务的时间。</td>
  </tr>
 </tbody>
</table>

序列化结果（包括其元数据）不能超过1 MiB。 结果越大，模块将失败。 它不会被截断。

### 获取执行状态

此模块读取您在[!DNL GitHub]上启动的任务的状态。 它是只读的。 请将其用于&#x200B;**[!UICONTROL 在GitHub]**&#x200B;上启动且已提交的任务，而不是&#x200B;**[!UICONTROL 在Fusion]**&#x200B;会话中等待。

模块读取[!DNL GitHub]的远程会话目录。 它不会恢复任务、发送提示、取消任务或返回云任务的响应文本。 模块可以看到的任务取决于连接的[!DNL GitHub]标识。 它们不限于由此连接创建的任务。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[！UICONTROL Authentication]</td>
   <td>Select要使用的连接类型： <b>[！UICONTROL GitHub OAuth]</b>或<b>[！UICONTROL GitHub细粒度令牌]</b>。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 连接]</td>
   <td>Select [!DNL GitHub]连接。 [!DNL GitHub]标识必须能够查看任务和存储库。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL GitHub存储库]</td>
   <td>输入任务所在的存储库，格式为<code>owner/repository</code>。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL执行ID]</td>
   <td>输入或映射<b>[！UICONTROL进程启动任务时返回的prompt]</b>模块的执行ID。</td>
  </tr>
 </tbody>
</table>

模块在&#x200B;**[!UICONTROL Data]**&#x200B;集合中返回以下内容：

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[！UICONTROL执行ID]</td>
   <td>您请求的执行ID。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL GitHub存储库]</td>
   <td>您选择的存储库。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL提供程序状态可用]</td>
   <td><code>true</code> 如果[!DNL GitHub]提供了任务状态。 否则<code>false</code>。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL GitHub任务状态]</td>
   <td>任务状态，与[!DNL GitHub]所报告完全相同。 如果没有可用状态，则不会返回此字段。 缺少或空闲状态并不意味着任务已完成。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL开始于]</td>
   <td>[!DNL GitHub]报告任务开始的时间。</td>
  </tr>
  <tr>
   <td role="rowheader">[！UICONTROL更新于]</td>
   <td>[!DNL GitHub]报告任务上次修改的时间。</td>
  </tr>
 </tbody>
</table>

如果任务不可见，则模块返回<code>NOT_FOUND</code> 错误。 任务可能尚未编制索引、您的连接可能无法访问或不再保留。 该错误无法证明该任务从未存在。 要查看对话及结果，请使用&#x200B;**[!UICONTROL 处理返回提示]**&#x200B;的任务URL或您的[!DNL GitHub]任务历史记录。

## 示例：在场景中使用文本响应

1. 将&#x200B;**[!UICONTROL GitHub Copilot代理]** > **[!UICONTROL 处理提示]**&#x200B;模块添加到您的方案。
1. Select身份验证类型和连接。
1. 将&#x200B;**[!UICONTROL 模型]**&#x200B;保留设置为&#x200B;**[!UICONTROL 自动]**，并在&#x200B;**[!UICONTROL 执行模式]**&#x200B;字段中选择&#x200B;**[!UICONTROL 在Fusion中等待]**。
1. 在&#x200B;**[!UICONTROL 提示]**&#x200B;字段中，输入不包含敏感信息的提示。 例如：`Rewrite this update as two concise sentences: The connector setup is complete. Documentation review is next.`
1. 运行模块。
1. 在下一个模块中，映射&#x200B;**[!UICONTROL 数据]** > **[!UICONTROL 响应文本（等待）]**。

答案措辞各异。 对于需要检查存储库或创建提交的请求，请勿在Fusion ]**中使用**[!UICONTROL &#x200B;等待。

## 超时

<!-- BECKY CHECK ME: The handoff says the 15-minute statement below is accurate only for a deployment whose administrator has set the module Common timeout to 900000 milliseconds. The QA value was confirmed, but the production value has not been verified. If the production timeout is absent, the code falls back to 20 seconds for Wait and Status, and 90 seconds for Start submission. Confirm the production value before publishing the statement. -->

模块的超时为15分钟。 超时包括连接验证和启动。 它不限制[!DNL GitHub]任务运行的时长。

增加超时无法修复权限错误，并且无法授予Fusion中的&#x200B;**[!UICONTROL 等待]**&#x200B;对存储库工具的访问权限。

## 故障排除

这些模块中的错误名为<code>CopilotAgentError</code>. 某些错误包括发生错误的阶段，例如会话创建或即时提交。 使用阶段区分访问失败和超时。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">连接已过期，或发生身份验证错误</td>
   <td>重新连接您的[!DNL GitHub] OAuth连接，或替换过期的细粒度令牌。 刷新无法恢复已撤消的访问。</td>
  </tr>
  <tr>
   <td role="rowheader">发生禁止的、策略或权利错误</td>
   <td>查看您帐户的[!DNL Copilot]资格、应用程序审批、令牌和存储库权限以及[!DNL GitHub]策略。 仅403错误无法识别原因。</td>
  </tr>
  <tr>
   <td role="rowheader">出现超时</td>
   <td>要求管理员验证模块超时。 超时包括启动和验证。 如果GitHub开始提交超时，请在重新提交之前检查您的[!DNL GitHub]任务历史记录。</td>
  </tr>
  <tr>
   <td role="rowheader">模型列表未加载</td>
   <td>验证您的连接以及您对该服务的访问权限。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>NOT_FOUND</code> 从获取执行状态</td>
   <td>验证存储库、执行ID和您的[!DNL GitHub]可见性。 任务可能尚未编入索引，或不再保留。</td>
  </tr>
  <tr>
   <td role="rowheader">发生速率限制错误</td>
   <td>检查您的[!DNL GitHub]使用情况和配额。 请勿在GitHub任务上自动重新提交不明确的“开始”任务。</td>
  </tr>
  <tr>
   <td role="rowheader">出现TLS或网络错误</td>
   <td>要求您的管理员检查证书、DNS、连接和代理要求。 请勿禁用TLS验证。</td>
  </tr>
  <tr>
   <td role="rowheader">提示或结果太大</td>
   <td>减少提示的内容或您请求的响应的大小。 这些限制基于字节而不是字符。</td>
  </tr>
 </tbody>
</table>

## 数据处理

* 提示将发送到[!DNL GitHub]和[!DNL Copilot]，结果可能会流入场景的后面模块。
* 远程任务可能会在[!DNL GitHub]的策略下保留存储库上下文和任务历史记录。 删除本地会话不会删除远程历史记录。
* 在Workfront Fusion连接中存储凭据。 切勿在提示、源代码、输出示例或屏幕截图中显示它们。
