---
product: campaign
title: 使用傳遞
description: 了解如何在 Campaign Web 中建立您的第一個傳遞
feature: Email, Push, SMS, Cross Channel Orchestration
role: User
level: Beginner
exl-id: 803a20ac-e75f-45c6-af89-054b84eb3405
TQID: 'https://experienceleague.adobe.com/zYZcNQ5MrJD4uzlHbZCRcMN7kg6AIb9R-84yEhhCjfs'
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
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 46%
---
# 建立傳遞 {#create-delivery}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立獨立傳遞或工作流程傳遞、新增個人化、預覽和測試傳遞、排程傳送並追蹤追蹤追蹤記錄，讓您可以放心地傳送第一封郵件。

>[!ENDSHADEBOX]

<!-- /NEO-92684 / DOCAC-13767-->

>[!CONTEXTUALHELP]
>id="acw_deliveries_profile_enrichment_settings"
>title="啟用輪廓擴充"
>abstract="選取輪廓擴充的欄位。 只有具備索引的欄位才能選取為調和索引鍵。 不支援的欄位會顯示為灰色。"

您可以從「**[!UICONTROL 傳遞]**」左側選單建立獨立的傳遞，或在工作流程的內容中建立傳遞，無論是否在行銷活動之內。

瀏覽下面的標籤以了解如何建立傳遞：

>[!BEGINTABS]

>[!TAB 建立獨立傳遞]

若要建立獨立傳遞，請依照以下步驟進行：

1. 瀏覽至左側導覽上的「**[!UICONTROL 傳遞]**」選單，然後按一下「**[!UICONTROL 建立傳遞]**」按鈕。

   ![熒幕擷圖顯示[傳送]功能表中的[建立傳送]按鈕](assets/create-a-delivery.png){zoomable="yes"}

1. 選擇要用於傳遞的管道。
1. 定義主要目標和控制組的傳送對象。 [進一步瞭解對象](../audience/about-recipients.md)。

   ![顯示對象選取介面的熒幕擷圖](assets/select-audience.png){zoomable="yes"}{width="70%"}

1. 定義訊息內容。 在以下章節中進一步瞭解傳遞頻道，以及如何定義傳遞內容：

   * [電子郵件管道](../email/create-email.md)
   * [推播通知管道](../push/gs-push.md)
   * [簡訊管道](../sms/create-sms.md)

1. （選擇性）定義傳遞[排程](#gs-schedule)。 如果未定義排程，則會在按一下&#x200B;**[!UICONTROL 傳送]**&#x200B;按鈕後立即傳送訊息。
1. 按一下&#x200B;**[!UICONTROL 檢閱並傳送]**&#x200B;按鈕以檢查您的設定。
1. 使用&#x200B;**[!UICONTROL 模擬內容]**&#x200B;按鈕，測試您的傳遞和個人化設定。 若要了解訊息模擬的詳細資訊，請參閱[本章節](../preview-test/preview-test.md)。
1. 按一下&#x200B;**[!UICONTROL 準備]**&#x200B;按鈕以計算目標母體並產生訊息。 準備步驟可能需要幾分鐘的時間。 準備完成後，訊息即可用於傳送。 發生錯誤時，請瀏覽至&#x200B;**記錄檔**&#x200B;以檢查警示和警告。
1. 檢查結果，然後按一下&#x200B;**[!UICONTROL 傳送]**&#x200B;按鈕以開始傳送訊息。
1. 傳送訊息後，請瀏覽到「**報告**」章節，以存取關鍵量度。 若要了解傳遞報告的詳細資訊，請參閱[本章節](../reporting/delivery-reports.md)。

>[!TAB 建立工作流程中的傳遞]

若要在工作流程中建立傳遞，請依照以下步驟進行：

1. 建立一個工作流程或開啟一個現有的工作流程。 [進一步瞭解工作流程](../workflows/gs-workflow-creation.md#gs-workflow-steps)
1. 新增並設定[**[!UICONTROL 建置對象]**](../workflows/activities/build-audience.md)活動。
1. 按一下`+`圖示，然後選取傳遞活動： **[!UICONTROL 電子郵件]**、**[!UICONTROL 簡訊]**、**[!UICONTROL 推播通知(Android)]**&#x200B;或&#x200B;**[!UICONTROL 推播通知(iOS)]**。 在[本節](../workflows/activities/channels.md)中進一步瞭解工作流程中的傳遞通道活動，以及如何定義傳遞內容。

   ![熒幕擷圖顯示已在工作流程中新增傳遞活動](assets/add-delivery-in-wf.png){zoomable="yes"}

1. 啟動工作流程，並檢查記錄檔。

您還可以在不建立工作流程的情況下在行銷活動中新增傳遞。 若要這麼做，請瀏覽到行銷活動的「**[!UICONTROL 傳遞]**」標籤，然後按一下「**[!UICONTROL 建立傳遞]**」按鈕。

![在行銷活動中顯示傳遞建立的熒幕擷圖](assets/new-campaign-delivery.png){zoomable="yes"}

設定步驟類似於獨立傳送的步驟。

如需如何設定行銷活動及管理屬於行銷活動的傳遞的詳細資訊，請參閱[本節](../campaigns/gs-campaigns.md)。

>[!ENDTABS]

## 新增個人化 {#personalization}

Adobe Campaign 傳送的資訊可以透過多種方式實現個人化。 [深入了解個人化功能](../personalization/gs-personalization.md)。

使用 Campaign 建立動態內容並傳送個人化訊息。 可合併個人化功能以改善您的訊息並建立自訂的使用者體驗。

您可以透過以下方式個人化訊息內容：

* 插入動態&#x200B;**個人化欄位**

  個人化欄位用於訊息的第一層個人化。 您可以從個人化編輯器選取資料庫中的任何欄位。 對於傳遞，您可以選取與收件者、訊息或傳遞相關的任何欄位。 可將這些個人化屬性插入訊息的主旨行或內文中。 [了解更多](../personalization/personalize.md)

* 正在插入預先定義的&#x200B;**運算式片段**

  Campaign隨附一組運算式片段，其中包含您可以插入傳送中的特定轉譯。 例如，您可以新增標誌、問候訊息或訊息鏡像頁面的連結。 可在個人化編輯器中的專用專案中使用運算式片段。 此外，您可以建立自己的運算式片段以符合您的需求。 [瞭解如何使用運算式片段](../content/use-expression-fragments.md)

* 正在建立&#x200B;**條件式內容**

  例如，設定條件式內容，以根據收件者的設定檔新增動態個人化。 特定條件為真時，即可插入文字區塊及/或影像。 [了解更多](../personalization/conditions.md)

* 正在新增&#x200B;**個人化優惠**

  根據收件者的位置、目前天氣或上次的購買訂單，在您的訊息內容中插入個人化優惠。 [了解更多](../msg/offers.md)

## 預覽和測試您的傳遞

定義訊息內容後，您可以預覽該內容，以控制訊息的呈現，並使用測試設定檔檢查個人化設定。 [了解更多](../preview-test/preview-test.md)

## 排程傳遞傳送 {#gs-schedule}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_schedule"
>title="設定聯絡日期和時間"
>abstract="定義傳送傳遞的日期和確切時間。 為您的行銷訊息選擇最合適的時間，能將開啟率提升至最高。"

您可以設定傳送訊息的日期和確切時間。 為您的行銷訊息選擇最合適的時間，能將開啟率提升至最高。

若要排程傳送作業，請依照下列步驟進行：

1. 開啟您的傳遞，並瀏覽至&#x200B;**[!UICONTROL 排程]**&#x200B;區段。
1. 使用&#x200B;**[!UICONTROL 啟用排程]**&#x200B;切換以啟動它。
1. 在&#x200B;**[!UICONTROL 聯絡日期]**&#x200B;欄位中，按一下行事曆圖示並設定所要的傳送日期和時間。
1. 在&#x200B;**[!UICONTROL 時區]**&#x200B;欄位中，使用下拉式功能表來選取想要的時區。

傳送傳遞後，實際傳送將從您定義的聯絡日期開始。

![顯示傳遞排程介面的熒幕擷圖](assets/schedule.png){zoomable="yes"}

預設會選取「**[!UICONTROL 啟用傳送前確認]**」選項。 此選項會要求您在排程日期傳送傳遞前確認傳送，若您需要在排程日期及時間自動傳送傳遞，您可以停用此選項.me。

了解[本章節](../monitor/prepare-send.md#schedule-the-send)中傳送排程的傳遞步驟。

## 監視和追蹤記錄 {#gs-tracking-logs}

傳送傳遞後進行監視是確保行銷活動效率並觸及客戶的關鍵步驟。

您可以在傳送傳遞後進行監視，並瞭解傳送失敗和隔離的管理方式。

若要了解監視和追蹤功能的詳細資訊，請參閱[本章節](../reporting/gs-reports.md)。