---
title: 關於結構描述
description: 瞭解如何使用結構描述。
exl-id: 1433a441-1673-45a2-9fec-be9550fbba0d
TQID: 'https://experienceleague.adobe.com/D7gEyOdvyADCac9T3By3KKnx7kpN8LuE2-rnRBJDyMA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '342'
ht-degree: 19%
---
# 關於結構描述 {#schemas}

>[!CONTEXTUALHELP]
>id="acw_schema"
>title="結構描述"
>abstract="Adobe Campaign 使用 XML 型結構描述來定義應用程式內資料的物理和邏輯結構。 在此畫面中，您可以直接從 Web 使用者介面檢視所有現有結構描述、存取結構描述詳細資料、設定自訂表單，以及建立或擴充結構描述。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何讀取和解釋[!DNL Adobe Campaign]結構描述，這些結構描述會定義SQL資料表結構和XML資料結構，並描述資料物件之間的關係，以便您檢視應用程式資料的儲存方式。

>[!ENDSHADEBOX]

**[!DNL Adobe Campaign]** 使用 XML 型結構描述來定義應用程式內資料的物理和邏輯結構。 架構是連結至資料庫表格的XML檔案，其定義：

* SQL表格結構，包括表格名稱、欄位和關係。
* XML資料結構，包括元素、屬性、階層、型別、預設值和標籤。

結構描述在以下方面發揮著關鍵作用：

* 將應用程式資料對應至資料庫表格。
* 定義資料物件之間的關係。
* 指定每個欄位的結構和屬性。

Adobe Campaign中的每個實體都有專屬的結構描述，以確保資料一致性和組織。

結構介面可讓您：

* [存取和自訂結構描述](schemas-browse-access.md) — 檢視可用的結構描述、探索其詳細資訊並自訂熒幕顯示
* [設定清單欄](schemas-list-columns.md) — 設定清單檢視中預設顯示的欄。
* [新增自訂篩選器](schemas-custom-filters.md) — 在清單檢視的篩選器窗格中新增快速存取篩選器欄位。
* [編輯自訂欄位](schemas-custom-fields.md) — 設定哪些自訂欄位會顯示在詳細畫面中，並將它們組織成區段。
* [新增集合清單](schemas-collection-lists.md) — 新增集合清單，以在設定檔畫面中顯示相關資料。
* [控制資料動作](schemas-action-data.md) — 限制自訂結構描述的建立、編輯和刪除動作。
* [建立和管理結構描述](schemas-create-publish.md#create-schemas) — 建立新結構描述並擴充現有結構描述
* [發佈並同步結構描述](schemas-create-publish.md#publish) — 同步結構描述變更與資料庫結構。
* [使用自訂表單](schemas-custom-forms.md) — 使用資料輸入表單建立、編輯和管理自訂結構描述中的記錄。

>[!NOTE]
>
>您需要有管理員許可權才能管理結構描述。

有關綱要的詳細資訊，請參閱[Campaign主控台檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/developer/shemas-forms/schemas){target="_blank"}。
