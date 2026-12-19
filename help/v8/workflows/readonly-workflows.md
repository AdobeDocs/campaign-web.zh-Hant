---
audience: end-user
title: 關於唯讀工作流程
description: 瞭解工作流程處於唯讀模式的原因
exl-id: 5eaffe2c-7a9c-4508-8dd1-495cfcf99c59
TQID: 'https://experienceleague.adobe.com/7yCq55pTgMBqdDxeRXmvHeVQLeGCFUIaxCUcdJlmYik'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '335'
ht-degree: 13%
---
# 關於唯讀工作流程 {#readonly-workflows}

>[!CONTEXTUALHELP]
>id="acw_wf_read_only_canvas"
>title="此工作流程為唯讀資料"
>abstract="因為您的權限或是工作流程類型，所以無法編輯此工作流程。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用唯讀行銷活動工作流程和內建的技術工作流程、尋找其存取限制，以及識別哪些暫停和停止動作仍可使用，讓您瞭解可以對每種型別做什麼。

>[!ENDSHADEBOX]

有些工作流程是唯讀的。 內建的技術工作流程一律為唯讀，但此限制也可套用至其他型別的工作流程。

Campaign使用者存取Adobe Campaign資料的能力可能受到限制。 Campaign管理員可以授予他們檢視特定功能的許可權，但不授予他們編輯或修改這些功能的許可權。 資料的使用者許可權是確保資料和流程安全性的基本要素。 在[本節](../get-started/permissions.md)中進一步瞭解Campaign的許可權管理。

當工作流程處於唯讀模式時：

* 提及&#x200B;**[!UICONTROL 唯讀]**&#x200B;出現在&#x200B;**[!UICONTROL 設定]**&#x200B;按鈕附近。
* 無法存取動作按鈕。

![唯讀工作流程介面，顯示設定按鈕和停用的動作按鈕。](assets/readonly-workflow.png){zoomable="yes"}

使用者無法在唯讀工作流程中編輯任何內容。 他們不可變更活動的設定。

![排程器介面處於唯讀模式，顯示已停用的設定選項。](assets/scheduler-readonly.png){zoomable="yes"}

使用者無法刪除工作流程。

![介面顯示刪除工作流程的限制許可權。](assets/readonly-rights.png){zoomable="yes"}

## 唯讀工作流程的型別 {#readonly-workflow-types}

視工作流程型別而定，唯讀模式可能會有所不同。

### 行銷活動工作流程 {#readonly-campaign-wf}

在唯讀行銷活動工作流程中，使用者無法存取監視按鈕。

![促銷活動工作流程介面處於唯讀模式，顯示停用的監視選項。](assets/readonly-campaign-workflow.png){zoomable="yes"}

### 技術工作流程 {#readonly-tech-wf}

所有Campaign使用者（包括管理員）的內建技術工作流程均為唯讀。 不過，使用者可視需要&#x200B;**暫停**&#x200B;或&#x200B;**停止**。 僅允許這些動作。

![技術工作流程介面處於唯讀模式，顯示暫停或停止工作流程的選項。](assets/readonly-technical-workflow.png){zoomable="yes"}

在[本節](https://experienceleague.adobe.com/zh-hant/docs/campaign/automation/workflows/introduction/wf-type/technical-workflows)中進一步瞭解技術工作流程。