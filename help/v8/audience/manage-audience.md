---
audience: end-user
title: 開始使用客群
description: 瞭解如何在Adobe Campaign Web中使用對象
exl-id: ce0785a0-6af5-4ea1-ace7-0ce9d3ff065f
TQID: 'https://experienceleague.adobe.com/KGSuhMYvY3J-PVy6xB-XLHyQOkOvYFen8Lzn4cS0nTQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '453'
ht-degree: 24%
---
# 開始使用客群 {#monitor-manage}

>[!CONTEXTUALHELP]
>id="acw_audiences_properties"
>title="屬性"
>abstract="您可以在此處找到客群屬性的摘要，例如其來源或其儲存資料夾。 按一下&#x200B;**上一個工作流程**&#x200B;區段中的連結，開啟用於建立對象的工作流程。"

>[!CONTEXTUALHELP]
>id="acw_audiences_count"
>title="對象規模"
>abstract="在此處可以找到對象當中的設定檔總數。 按一下「**計算**」按鈕，可更新並重新計算對象結果。"

>[!CONTEXTUALHELP]
>id="acw_audiences_targeting"
>title="目標定位"
>abstract="目標定位"

>[!CONTEXTUALHELP]
>id="acw_audiences_workflow_error_data_execution"
>title="對象錯誤"
>abstract="無法取得對象資料。 請等待工作流程執行結束。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在Campaign Web中瀏覽可用的對象及其來源、檢查對象屬性和設定檔計數，以及自訂資料檢視，以便您可以檢查誰屬於每個對象。

>[!ENDSHADEBOX]

對象是您傳送的主要目標：接收訊息的設定檔。 可從&#x200B;**[!UICONTROL 對象]**&#x200B;功能表存取Campaign網頁中可用的對象清單。

![熒幕擷圖顯示Campaign網頁上可用的對象清單。](assets/audiences-list.png){zoomable="yes"}

對象可以源自多個來源。 **[!UICONTROL Origin]**&#x200B;欄指出特定對象的建立位置：

* **[!UICONTROL Adobe Campaign]**：這些對象已在[Adobe Campaign Web使用者介面](create-audience.md)或[Adobe Campaign v8使用者端主控台](https://experienceleague.adobe.com/docs/campaign/campaign-v8/audience/create-audiences/create-audiences.html?lang=zh-Hant){target="_blank"}中建立。

* **[!UICONTROL Adobe Experience Platform：]**&#x200B;這些對象已在Adobe Experience Platform中建立，並已使用Adobe來源和目標整合整合功能整合至Campaign Web。 在[Campaign v8 （使用者端主控台）檔案](https://experienceleague.adobe.com/docs/campaign/campaign-v8/connect/ac-aep/ac-aep.html?lang=zh-Hant){target="_blank"}中瞭解如何設定這項整合。

  ➡️ [在影片中探索此功能](#video)

若要取得對象的其他資訊，請從清單中將其開啟。 畫面會顯示對象屬性，以及對象中包含的設定檔數量。 隨時使用&#x200B;**[!UICONTROL 計算]**&#x200B;按鈕重新整理受眾規模。

若要預覽對象的暫存結構描述，請按一下「屬性」區段下的&#x200B;**[!UICONTROL 結構描述預覽]**&#x200B;按鈕。

**[!UICONTROL 資料]**&#x200B;索引標籤可讓您以視覺化方式呈現屬於對象的設定檔。 新增其他欄或使用進階篩選器來調整顯示的資料，以自訂此檢視。

![熒幕擷圖顯示對象詳細資料，包括設定檔和自訂選項。](assets/audiences-details.png){zoomable="yes"}

若要複製或刪除對象，請按一下對象名稱旁的對象清單或對象詳細資訊畫面中可用的&#x200B;**[!UICONTROL 更多動作]**&#x200B;按鈕。

## 操作說明影片 {#video}

瞭解如何在Adobe Campaign網路使用者介面中建立目的地，以使用Experience Platform對象。

>[!VIDEO](https://video.tv.adobe.com/v/3427635?quality=12)

有關如何設定Adobe來源與目的地整合的詳細資訊，請參閱[Campaign v8 （使用者端主控台）檔案](https://experienceleague.adobe.com/docs/campaign/campaign-v8/connect/ac-aep/ac-aep.html?lang=zh-Hant){target="_blank"}。