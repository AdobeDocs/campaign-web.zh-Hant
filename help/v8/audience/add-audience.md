---
audience: end-user
title: 選取現有客群
description: 了解如何選取客群
exl-id: 76873315-a2eb-4936-bd10-6759bf603dd0
TQID: 'https://experienceleague.adobe.com/hYjYD7ofgUpXPUk21C-GqC6BFt-RwPNk3fi--s-iG6w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '416'
ht-degree: 17%
---
# 選取現有客群 {#add-audience}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_audience_select"
>title="選取現有客群"
>abstract="瀏覽清單以選取現有對象。 使用「顯示篩選器」圖示篩選清單，或選取特定資料夾。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何為傳遞選擇現有對象、使用資料夾選取和篩選器縮小清單範圍，以及檢閱目標母體，以便您定義接收訊息的人員。

>[!ENDSHADEBOX]

本節說明在定義傳送的目標母體時，如何選取現有的對象。 定義傳送的主要目標時，您也可以：
* [使用查詢模組化工具建置一次性對象](one-time-audience.md)。
* [從外部檔案載入對象](file-audience.md) （僅適用於電子郵件）。

可在傳遞中鎖定的對象可從&#x200B;**對象**&#x200B;左側功能表存取。 它們源自多個來源，例如使用者端主控台、Campaign Web對象工作流程或Adobe Experience Platform。 [了解更多關於客群](manage-audience.md)

若要為您的訊息選取現有客群，請依照以下步驟進行：

1. 從傳遞建立助理的&#x200B;**對象**&#x200B;區段中，按一下&#x200B;**[!UICONTROL Select對象]**&#x200B;按鈕，然後選擇&#x200B;**[!UICONTROL Select對象]**。

   [此熒幕擷圖顯示傳遞建立助理中的&#x200B;**Select對象**&#x200B;按鈕。](assets/create-audience.png){zoomable="yes"}

1. 此畫面會顯示目前資料夾的所有現有對象。

   [此熒幕擷圖顯示目前資料夾中的現有對象清單。](assets/create-audience2.png){zoomable="yes"}

   若要從Adobe Experience Platform選擇對象，請從熒幕的篩選區段瀏覽至`AEP Audiences folder`。 [進一步瞭解Adobe Experience Platform對象](manage-audience.md#monitor)

   [此熒幕擷圖顯示已選取AEP Audiences資料夾的篩選區段。](assets/select-audience-folder.png){zoomable="yes"}

1. 篩選區段可讓您存取篩選選項，以調整對象清單。 若要這麼做，請按一下[新增規則] **&#x200B;**&#x200B;以存取查詢模型工具，讓您為對象清單建立進階篩選器。 [瞭解如何使用查詢模型工具](../query/query-modeler-overview.md)

   例如，您可以定義規則以篩選對象的來源，如下所示：

   [此熒幕擷圖顯示根據對象來源套用至對象的篩選器。](assets/filter-on-aep-audience.png){zoomable="yes"}

1. 按一下&#x200B;**確認**，將您的對象新增為傳遞主要目標。 完成後，您可以按一下&#x200B;**編輯規則**&#x200B;按鈕，使用查詢建模器來調整對象。

   [此熒幕擷圖顯示&#x200B;**編輯規則**&#x200B;按鈕，以精簡對象。](assets/refine-audience.png){zoomable="yes"}

1. 您也可以設定控制組來測量行銷活動的影響。 控制組未收到訊息。 這可讓您比較收到訊息的母體的行為與未收到訊息的連絡人的行為。 [了解更多](control-group.md)