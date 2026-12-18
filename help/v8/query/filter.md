---
audience: end-user
title: 篩選清單
description: 瞭解如何使用內建和自訂篩選器來篩選Adobe Campaign網路清單。
exl-id: 41c3c4c3-5991-4223-ad02-e2531d76fdda
TQID: 'https://experienceleague.adobe.com/a683b5CBnXIK41ltJJeX9cBgMh2drsjlzoAicypOLzA'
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
source-wordcount: '487'
ht-degree: 0%
---
# 篩選清單 {#filter-lists}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將內容篩選套用至Adobe Campaign Web清單，然後使用查詢模型工具建立自訂篩選規則，以便您可以使用自己的條件來調整清單中顯示的資訊。

>[!ENDSHADEBOX]

Adobe Campaign Web在每個物件清單中提供篩選器，可讓您根據特定的內容條件篩選資訊。 例如，您可以根據傳送的狀態、頻道、聯絡日期或資料夾來篩選傳送。 您也可以隱藏校樣。

>[!IMPORTANT]
>
>可以使用全新的查詢建模器介面。 全新的規則產生器擁有簡化的介面，讓您更輕鬆地建立查詢。 若要切換至此體驗，請按一下右上角的切換按鈕。 您可以隨時返回傳統查詢建模器，只要按回切換鍵以停用新介面即可。 您可以在此新介面中套用與查詢建模程式相同的原則。
>![顯示新規則產生器介面](assets/query-modeler-toggle.png){zoomable="yes"}切換的影像

## 套用篩選器 {#apply}

若要將篩選器套用至清單，請按一下搜尋列旁的清單左上角的&#x200B;**[!UICONTROL 顯示篩選器]**&#x200B;按鈕。

篩選器窗格隨即開啟，顯示所選清單的可用篩選器。 例如，您可以根據行銷活動的狀態、開始和結束日期或儲存資料夾來篩選行銷活動，而訂閱服務清單則可根據其頻道和儲存資料夾來篩選。

![篩選器窗格，顯示清單的可用篩選器](assets/filters-pane.png){zoomable="yes"}{width="70%" zoomable="yes"}

若要根據您自己的條件來篩選清單，請建立自訂篩選器。 若要這麼做，請瀏覽至篩選器窗格的底部，然後按一下&#x200B;**新增規則**&#x200B;按鈕。 [瞭解如何建立自訂篩選器](#custom)。

>[!NOTE]
>
>對於自訂結構描述，管理員可以在&#x200B;**新增規則**&#x200B;按鈕上方將自己的快速存取欄位新增到篩選器窗格。 如需詳細資訊，請參閱[新增自訂篩選器](../administration/schemas-custom-filters.md)。

篩選器一旦套用至清單，就會顯示在搜尋列下方。 您可以隨時移除個別篩選器，或按一下&#x200B;**全部清除**&#x200B;按鈕以移除所有篩選器。

## 建立自訂篩選器 {#custom}

自訂篩選器可讓您根據自己的特定條件來調整清單。 它們是使用Campaign查詢模型工具所設計。 若要建立自訂篩選器，請遵循下列步驟：

1. 開啟篩選器窗格，然後按一下窗格底部的&#x200B;**新增規則**&#x200B;按鈕。

1. 查詢建模器隨即開啟。 定義並結合您的篩選條件以符合您的需求。 有關如何使用查詢模型工具的詳細資訊，請參閱[本節](../query/query-modeler-overview.md)。

   以下範例顯示自訂篩選器，其設計旨在顯示在行銷活動清單中，由執行或瑜伽部門的操作者所執行的SMS行銷活動。

   ![自訂篩選器範例，顯示依部門](assets/filters-sample.png){zoomable="yes"}{width="70%" zoomable="yes"}篩選的SMS行銷活動

1. 設定自訂篩選器後，按一下&#x200B;**[!UICONTROL 確認]**&#x200B;以將其套用至清單。