---
title: 建立輪廓
description: 瞭解如何在Campaign網頁中建立設定檔。
exl-id: 0680b726-8f2f-45bf-8aa0-c1d4aa1c2990
TQID: 'https://experienceleague.adobe.com/2Drc20HXHEXs7hYFXa6IA9yfLoGI4bXpKeWGpUGC7pY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '639'
ht-degree: 43%
---
# 建立輪廓 {#profiles}

>[!CONTEXTUALHELP]
>id="acw_recipients_creation_details"
>title="基本詳細資料"
>abstract="此區段洞察輪廓的基本詳細資料。 若要修改任何資訊，請直接在對應欄位中進行變更，然後按一下螢幕右上角的「**儲存**」按鈕。"

>[!CONTEXTUALHELP]
>id="acw_recipients_creation_contactinformation"
>title="聯絡資訊"
>abstract="此區段洞察輪廓的聯絡資訊。 若要修改任何資訊，請直接在對應欄位中進行變更，然後按一下螢幕右上角的「**儲存**」按鈕。"

>[!CONTEXTUALHELP]
>id="acw_recipients_creation_address"
>title="地址"
>abstract="此區段洞察輪廓的郵寄地址和地址品質。 若要修改任何資訊，請直接在對應欄位中進行變更，然後按一下螢幕右上角的「**儲存**」按鈕。"

>[!CONTEXTUALHELP]
>id="acw_recipients_creation_account"
>title="帳戶詳細資料"
>abstract="此區段洞察輪廓的帳戶詳細資料。 若要修改任何資訊，請直接在對應欄位中進行變更，然後按一下螢幕右上角的「**儲存**」按鈕。"

>[!CONTEXTUALHELP]
>id="acw_recipients_creation_nolongercontact"
>title="不再聯絡"
>abstract="此區段洞察輪廓的聯絡偏好設定。 若要修改任何資訊，請直接在對應欄位中進行變更，然後按一下螢幕右上角的「**儲存**」按鈕。"

>[!CONTEXTUALHELP]
>id="acw_recipients_creation_customfields"
>title="自訂欄位"
>abstract="自訂欄位是根據您的需求量身打造且已設定在執行個體中的特定屬性。 若要修改任何資訊，請直接在對應欄位中進行變更，然後按一下螢幕右上角的「**儲存**」按鈕。"

>[!CONTEXTUALHELP]
>id="acw_recipients_creation_othersfields"
>title="其他"
>abstract="本區段提供額外的內建屬性。 若要修改任何資訊，請直接在對應欄位中進行變更，然後按一下螢幕右上角的「**儲存**」按鈕。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在Campaign Web中新增設定檔，方法是輸入基本詳細資料、連絡人資訊和郵寄地址，然後儲存記錄，以便設定檔儲存在資料庫中，供日後編輯使用。

>[!ENDSHADEBOX]

若要建立設定檔，請遵循下列步驟：

1. 導覽至&#x200B;**[!UICONTROL 客戶管理]** > **[!UICONTROL 設定檔]**，然後按一下畫面右上角的&#x200B;**[!UICONTROL 建立設定檔]**&#x200B;按鈕。

1. 設定檔可用的屬性清單隨即顯示，並組織成下表詳述的不同區段。

   ![熒幕擷圖顯示設定檔可用的屬性清單，並歸類到章節](assets/create-profile.png){zoomable="yes"}

   | 屬性區段 | 說明 |
   |  ---  |  ---  |
   | **基本詳細資料** | 設定檔的基本資訊，例如名稱或出生日期。<br/>依預設，設定檔儲存在&#x200B;**[!UICONTROL 收件者]**&#x200B;資料夾中。 您可以瀏覽至所需的位置來變更它。 [瞭解如何使用資料夾](../get-started/permissions.md#folders) |
   | **連絡資訊** | 設定檔的聯絡資訊，例如電子郵件地址或電話號碼。 |
   | **位址** | 設定檔的郵寄地址。 本節也提供位址品質的評估。 如果已指定「姓氏」、「城市」和「郵遞區號」欄位，則會將設定檔的位址視為有效。 |
   | **帳戶詳細資料** | 有關設定檔帳戶的資訊，例如其狀態或帳號。 |
   | **不再連絡** | 設定檔的聯絡人偏好設定。 選取這些選項中的任何一個時，設定檔都會位於封鎖清單上。<br/>例如，如果收件者按一下電子報中的取消訂閱連結，此資訊會新增至聯絡資料。 在選取的頻道上不再鎖定這類收件者。 在[Adobe Campaign v8檔案](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/quarantines.html?lang=zh-Hant){target="_blank"}中進一步瞭解隔離管理 |
   | **自訂欄位** | 如果自訂欄位已設定，則會顯示在此區段中。 自訂欄位是透過Adobe Campaign主控台新增到&#x200B;**[!UICONTROL 設定檔]**&#x200B;結構描述的其他屬性。 在[Adobe Campaign v8檔案](https://experienceleague.adobe.com/docs/campaign/campaign-v8/developer/shemas-forms/extend-schema.html?lang=zh-Hant){target="_blank"}中進一步瞭解 |
   | **其他** | 其他內建屬性。 |

1. 設定設定檔之後，按一下[建立]，將其儲存到資料庫中。**&#x200B;**

   儲存後，您可以隨時從設定檔清單中開啟設定檔來編輯設定檔。 [瞭解如何探索設定檔的詳細資料](profile-view.md)。