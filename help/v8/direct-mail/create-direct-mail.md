---
audience: end-user
title: 建立直接郵件傳遞
description: 瞭解如何使用Adobe Campaign Web建立直接郵件傳送
exl-id: 9b5172b2-1880-4768-a33b-8a20ec5a30ab
TQID: 'https://experienceleague.adobe.com/ae0IUbZBdla45dSwwODEJg0Dd8rvA1TyR-fuzx2X6Vg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 17%
---
# 建立直接郵件傳遞 {#create-direct-mail}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何選擇範本、輸入其屬性並選取對象，以建立獨立的直接郵件傳遞，讓您準備好設計擷取檔案內容。

>[!ENDSHADEBOX]

您可以在行銷活動工作流程的內容中，建立獨立直接郵件傳送，或建立直接郵件傳送。 以下步驟詳細說明獨立（一次性）直接郵件傳送的程式。 如果您在行銷活動工作流程的內容中工作，建立步驟將在[本節](../workflows/activities/channels.md#create-a-delivery-in-a-campaign-workflow)中詳細說明。

若要建立新的獨立直接郵件傳送，請遵循下列步驟：

1. 瀏覽至左側邊欄上的&#x200B;**[!UICONTROL 傳遞]**&#x200B;功能表，然後按一下&#x200B;**[!UICONTROL 建立傳遞]**&#x200B;按鈕。

1. 在&#x200B;**[!UICONTROL 管道]**&#x200B;區段下，選擇&#x200B;**[!UICONTROL 直接郵件]**&#x200B;作為管道，然後選取範本。 [進一步瞭解範本](../msg/delivery-template.md)

1. 按一下「**[!UICONTROL 建立傳遞]**」按鈕以確認。

   ![熒幕擷圖顯示直接郵件傳遞的建立](assets/dm-create.png){zoomable="yes"}

1. 輸入傳遞的&#x200B;**[!UICONTROL 標籤]**，並存取&#x200B;**[!UICONTROL 其他選項]**&#x200B;下拉式清單。 如果您的傳遞是以延伸結構描述為基礎，則可以使用特定的&#x200B;**自訂選項**&#x200B;欄位。

   ![熒幕擷圖顯示直接郵件傳遞的內容組態](assets/dm-properties.png){zoomable="yes"}

   +++根據您的需求設定下列設定。
   * **[!UICONTROL 內部名稱]**：指派唯一識別碼給傳遞。
   * **[!UICONTROL 資料夾]**：將傳遞儲存在特定資料夾中。
   * **[!UICONTROL 傳遞代碼]**：使用您自己的命名慣例整理您的傳遞。
   * **[!UICONTROL 說明]**：提供傳遞的說明。
   * **[!UICONTROL 性質]**：指定傳遞的性質，以進行分類。
   +++

1. 按一下「**[!UICONTROL 選取客群]**」按鈕，以選擇現有客群或建立您自己的客群。

   * [瞭解如何選取現有對象](../audience/add-audience.md)
   * [瞭解如何建立新受眾](../audience/one-time-audience.md)

   ![熒幕擷圖顯示直接郵件傳遞的對象選擇](assets/dm-audience.png){zoomable="yes"}

   >[!NOTE]
   >
   >直接郵件收件者必須至少包含其姓名和郵寄地址。 如果名稱、郵遞區號欄位和城鎮/城市欄位並非空白，則會將地址視為完整。 所有位址不完整的收件者都會從直接郵件傳遞中排除。

1. 開啟&#x200B;**[!UICONTROL 啟用控制群組]**&#x200B;選項，設定控制群組以測量傳遞的影響。 訊息不會傳送給該控制組，因此您可以將收到訊息的母體的行為與未收到訊息的連絡人的行為進行比較。 [了解如何使用控制組](../audience/control-group.md)

1. 按一下&#x200B;**[!UICONTROL 編輯內容]**&#x200B;以定義要匯出至擷取檔案的資訊（欄）。 [了解更多](content-direct-mail.md)

   ![熒幕擷圖顯示直接郵件傳遞的內容編輯](assets/dm-content.png){zoomable="yes"}

1. 若要將您的傳遞安排在特定的日期和時間，請開啟「**[!UICONTROL 啟用排程]**」選項。 啟動傳送後，擷取檔案會在您定義的確切日期和時間自動產生。 [瞭解如何排程傳遞](../msg/gs-deliveries.md#gs-schedule)。

   >[!NOTE]
   >
   >在工作流程內容中傳送傳遞時，您必須使用&#x200B;**排程器**&#x200B;活動。 深入瞭解[此頁面](../workflows/activities/scheduler.md)。

1. 按一下&#x200B;**[!UICONTROL 設定]**&#x200B;以存取與您的傳遞範本相關的進階選項。 [了解更多](../advanced-settings/delivery-settings.md)

   ![顯示直接郵件傳遞進階設定的熒幕擷圖](assets/dm-settings.png){zoomable="yes"}

1. 一旦您的直接郵件傳遞準備就緒，請按一下&#x200B;**[!UICONTROL 檢閱並傳送]**&#x200B;按鈕，以驗證並傳送您的傳遞並產生解壓縮檔案。 [瞭解如何預覽和傳送直接郵件傳遞](send-direct-mail.md)