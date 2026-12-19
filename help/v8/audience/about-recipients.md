---
title: 開始使用輪廓
description: 瞭解如何在Campaign網頁中監視和管理設定檔。
exl-id: 0b28741a-28f6-4f46-8c4c-820c5036aeda
TQID: 'https://experienceleague.adobe.com/fY9Y7Fet1y7L09ELWUCEvlJNpPAFwx4dpMmAW6tOye0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '478'
ht-degree: 13%
---
# 開始使用輪廓 {#profiles}

>[!CONTEXTUALHELP]
>id="acw_recipients_list"
>title="輪廓"
>abstract="輪廓是專門接收 Adobe Campaign 所傳送之訊息的記錄。 在此清單中，您可以根據您的權限查看輪廓的詳細資料。 使用篩選選項瀏覽此清單。 您可以編輯和更新一小組輪廓屬性。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用設定檔來建立及個人化對象，並開啟設定檔清單以篩選記錄及檢閱詳細資料，以便您可以監視及管理您有權存取的資料。

>[!ENDSHADEBOX]

## 什麼是設定檔？ {#what}

**設定檔** （在使用者端主控台中也稱為「收件者」）代表儲存在Campaign資料庫中的記錄。 它可做為[建立傳遞的對象](create-audience.md)以及[新增個人化](../personalization/personalize.md)資料至您的內容的關鍵元件。 Adobe Campaign可讓您順暢管理設定檔，包括建立新專案，以及透過Campaign Web使用者介面存取所有設定檔屬性和服務訂閱的全面檢視。

此外，在使用者端主控台中識別為「種子設定檔」的&#x200B;**[!UICONTROL 測試設定檔]**&#x200B;允許鎖定不符合指定傳遞目標定位准則的其他收件者。 這些設定檔包含虛構的聯絡資訊或由寄件者控制的聯絡資訊。 測試設定檔是校樣收件者，用於透過傳送校樣來測試訊息。 [瞭解如何使用測試設定檔](test-profiles.md)

設定檔和測試設定檔都有助於在傳送到達預定對象之前對其進行測試。 這可讓您預覽訊息內容和個人化、傳送校樣以進行測試和驗證、評估各種平台和裝置間的電子郵件呈現，以及測試登入頁面。 [瞭解如何預覽和測試傳遞](../preview-test/preview-test.md)

➡️ [在影片中探索此功能](#video)

## 存取設定檔清單 {#access}

可從左側導覽邊欄中的&#x200B;**[!UICONTROL 客戶管理]** > **設定檔**&#x200B;專案，在Adobe Campaign網頁中存取及編輯設定檔。 也可以從&#x200B;**[!UICONTROL 設定檔和目標]** > **[!UICONTROL 收件者]**&#x200B;節點，在&#x200B;**[!UICONTROL 總管]**&#x200B;檢視中存取這些專案。 從那裡，瀏覽、建立和管理資料夾或子資料夾，以及檢查關聯的許可權。 [瞭解如何建立資料夾](../get-started/permissions.md#folders)。

>[!NOTE]
>
>根據您的許可權，您可能無法存取儲存在資料庫中的完整設定檔清單。 [進一步瞭解許可權](../get-started/permissions.md)

使用&#x200B;**顯示篩選器**&#x200B;按鈕提供的搜尋欄位或篩選器來篩選&#x200B;**[!UICONTROL 設定檔]**&#x200B;清單。 使用下拉式清單將結果限製為特定[資料夾](../get-started/permissions.md#folders)，或使用[查詢模型工具](../query/query-modeler-overview.md)新增規則。

![設定檔清單中可用的篩選器](assets/profiles-list-filters.png){zoomable="yes"}

若要存取設定檔的詳細資訊，請從清單中按一下其名稱。 設定檔的詳細檢視隨即開啟，可讓您探索其屬性以及設定檔訂閱的服務。 [瞭解如何探索設定檔的詳細資料](create-profile.md)

若要刪除設定檔，請從&#x200B;**[!UICONTROL 更多動作]**&#x200B;功能表中選取對應的選項。

## 操作說明影片 {#video}

瞭解如何使用Campaign網頁使用者介面存取、管理和探索設定檔。

>[!VIDEO](https://video.tv.adobe.com/v/3448375?captions=chi_hant&quality=12)