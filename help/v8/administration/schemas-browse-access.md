---
title: 瀏覽和存取方案
description: 瞭解如何在介面中瀏覽和存取方案。
exl-id: deafd171-0a3f-4ba2-8fa4-09661d8cdb3e
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '564'
ht-degree: 3%
---
# 存取和設定結構描述 {#access}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在Adobe Campaign中瀏覽結構描述、檢查其概觀和資料庫記錄，以及開啟熒幕定義，以便您可以自訂結構描述資料在介面中的顯示方式。

>[!ENDSHADEBOX]

可從&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 方案]**&#x200B;功能表存取方案。

![顯示可用結構描述和篩選器的結構描述清單畫面](assets/schemas-list.png)

在此畫面中，您可以檢視所有現有結構。 您可以使用篩選器來調整清單顯示項目，例如僅顯示可編輯的結構描述。

若要開啟結構描述，請選取其名稱。 詳細結構檢視隨即顯示。

![顯示結構描述屬性和內容的結構描述詳細資訊畫面](assets/schema-details.png)

## 結構概觀 {#overview}

**[!UICONTROL 總覽]**&#x200B;標籤提供結構描述的一般檢視：

* **[!UICONTROL 屬性]**&#x200B;區段會顯示索引鍵資訊，例如結構描述名稱、名稱空間和相關聯的資料表名稱。

* **[!UICONTROL 結構描述定義]**&#x200B;區段顯示有關結構描述定義的詳細資訊，包括用於資料協調的主要金鑰及其與其他表格的連結。

  按一下&#x200B;**[!UICONTROL 結構描述預覽]**&#x200B;按鈕，以檢視構成結構描述的不同欄位和連結。 這可讓您檢查架構的完整結構。 如果結構描述已使用自訂欄位擴充，您可以將其所有擴充功能視覺化。

* **[!UICONTROL Content]**&#x200B;區段會顯示結構描述的XML內容，讓您在來源和產生的語法之間切換。

## 結構描述資料 {#data}

**[!UICONTROL Data]**&#x200B;索引標籤提供有關結構描述資料的資訊。

![顯示資料結構和屬性的結構描述資料標籤](assets/schemas-data.png)

## 自訂熒幕顯示 {#screen-def}

熒幕定義可讓您設定在介面中顯示及編輯綱要欄位的方式。 您可以設定清單檢視的預設欄、自訂在詳細畫面中顯示的自訂欄位、新增集合清單以顯示相關資料，以及使用分隔符號和可見性條件將欄位組織成區段。

若要存取熒幕定義：

1. 瀏覽至&#x200B;**[!UICONTROL 結構描述]**&#x200B;功能表，並使用篩選器找到可編輯的結構描述。

   ![顯示可用結構描述和篩選器的結構描述清單畫面](assets/schemas-list2.png)

1. Select清單中的結構描述名稱以開啟它，然後按一下結構描述詳細資料檢視中的&#x200B;**[!UICONTROL 畫面版本]**&#x200B;按鈕以存取畫面定義。

   ![顯示可用結構描述和篩選器的結構描述清單畫面](assets/schemas-list3.png)

   不同的清單可讓您使用向上和向下箭頭圖示，或拖放元素，以重新排列元素。 若要移除專案，請按一下特定列上的垃圾桶圖示，或從省略符號圖示中選取&#x200B;**[!UICONTROL 全部刪除]**。

   ![熒幕定義一般區段](assets/schemas-general.png)

從熒幕定義中，您可以：

* [設定預設清單欄](schemas-list-columns.md) — 設定清單檢視中預設顯示的欄。
* [新增自訂篩選器](schemas-custom-filters.md) — 在清單檢視的篩選器窗格中新增快速存取篩選器欄位。
* [編輯自訂欄位](schemas-custom-fields.md) — 設定哪些自訂欄位會顯示在詳細畫面中，並將它們組織成區段。
* [新增集合清單](schemas-collection-lists.md) — 新增集合清單，以在設定檔畫面中顯示相關資料。
* [控制資料動作](schemas-action-data.md) — 限制自訂結構描述的建立、編輯和刪除動作。

對於支援左側導覽中一或多個專案的結構描述，例如&#x200B;**nms:delivery**&#x200B;或&#x200B;**xtk:workflow**，熒幕定義也會顯示&#x200B;**[!UICONTROL 側邊導覽存取]**&#x200B;區段。 針對執行個體上的所有使用者（無論其個別存取許可權為何），Select與功能表專案相對應的&#x200B;**[!UICONTROL 移除]**&#x200B;功能表存取權核取方塊，以在左側導覽中隱藏該專案。 某些結構描述可支援數個功能表專案：例如，**nms:delivery**&#x200B;由&#x200B;**[!UICONTROL 傳送]**&#x200B;和&#x200B;**[!UICONTROL 異動訊息]**&#x200B;專案共用，因此每個專案都會顯示核取方塊。
