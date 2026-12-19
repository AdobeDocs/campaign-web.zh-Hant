---
audience: end-user
title: 編輯電子郵件內容
description: 瞭解如何在Campaign網頁使用者介面中編輯電子郵件內容
exl-id: b6316551-bebc-40e0-b75c-4408ce4d6c57
TQID: 'https://experienceleague.adobe.com/G--NwJZpg2lItNE9tWbJrqG83a8jMEzzfQ4MVfvXFyY'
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
source-wordcount: '777'
ht-degree: 32%
---
# 設定電子郵件內容 {#edit-content}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_content"
>title="定義電子郵件內容"
>abstract="您可以透過「**編輯內容**」畫面定義訊息的基本元素 (例如寄件者地址和主旨行)、執行其他操作 (例如新增附件或產品建議)，以及存取電子郵件設計工具來美化訊息的外觀。"

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_header"
>title="設定電子郵件屬性"
>abstract="「**基本詳細資料**」區段可讓您更新寄件者地址和回覆地址，並使用運算式編輯器定義主旨行。"

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_attachment"
>title="將檔案附加到電子郵件"
>abstract="選取一個或多個檔案插入訊息中。 為避免出現效能問題，建議每封電子郵件不要包含多個附件。"

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_options"
>title="編輯追蹤"
>abstract="預設會啟用傳遞追蹤，這表示系統會追蹤訊息內容中包含的所有連結。 您可以從此處停用此選項。"
>additional-url="https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/content/email-design/design-content/message-tracking" text="新增連結和追蹤訊息"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何從電子郵件傳遞儀表板設定寄件者詳細資訊和主旨列，然後開啟[電子郵件Designer]以建構和設計電子郵件內文，以便從單一位置設定和編輯您的電子郵件內容。

>[!ENDSHADEBOX]

電子郵件&#x200B;**[!UICONTROL 編輯內容]**&#x200B;畫面可讓您：

* 定義訊息的基本元素，例如寄件者的地址和主旨列
* 執行其他動作，例如新增附件或設定優惠方案
* 存取[電子郵件Designer](get-started-email-designer.md#start-authoring)以開始建立您電子郵件的適當內容
* 將語言變體新增至傳遞。 [閱讀更多](../msg/multilingual.md)

>[!NOTE]
>
>此畫面的所有可編輯文字欄位都可使用個人化欄位填入。 [了解如何個人化內容](../personalization/personalize.md)

## 設定傳遞

若要設定或編輯電子郵件內容，請遵循下列步驟。

1. 從[電子郵件傳遞儀表板](../email/create-email.md)畫面按一下&#x200B;**[!UICONTROL 編輯內容]**&#x200B;按鈕。

   ![在電子郵件傳遞控制面板上顯示[編輯內容]按鈕的熒幕擷圖。](assets/email-edit-content-button.png){zoomable="yes"}

1. 電子郵件內容版本畫面隨即開啟。

   ![顯示電子郵件內容版本儀表板的熒幕擷圖。](assets/email-edit-content-dashboard.png){zoomable="yes"}

   >[!NOTE]
   >
   >如果您正在設定新電子郵件，已填入&#x200B;**[!UICONTROL 寄件者姓名]**&#x200B;和&#x200B;**[!UICONTROL 寄件者電子郵件]**&#x200B;欄位。

1. **[!UICONTROL 寄件者名稱]**&#x200B;欄位已在電子郵件範本中定義。 若要修改它，請使用收件者可輕鬆辨識的名稱（例如您的品牌名稱），以提高傳遞的開頭率。

   >[!NOTE]
   >
   >若要進一步改善收件者的體驗，您可以新增個人名稱，例如「Eve from Luma」。

1. **[!UICONTROL 寄件者電子郵件]**&#x200B;位址列位也定義在電子郵件範本中。 請確定位址網域符合您委派給Adobe的子網域。

   >[!NOTE]
   >
   >您可以變更&#39;@&#39;之前的部分，但無法變更網域位址。

   >[!NOTE]
   >
   >管理員可以將此欄位限製為預先定義的寄件者地址清單。 在這種情況下，您可從下拉式清單中選取地址，而非輸入地址。 [了解更多](../administration/options.md#restrict-sender-address)

1. 展開&#x200B;**[!UICONTROL 回覆欄位]**&#x200B;區段。 預設會使用寄件者的姓名和地址進行回覆。 不過，Adobe建議使用現有的實際地址，例如您品牌的客戶服務。 在此情況下，如果收件者傳送回覆，客戶服務團隊將能處理。

   ![在電子郵件內容編輯器中顯示[回覆欄位]區段的熒幕擷圖。](assets/email-edit-content-reply-to.png){zoomable="yes"}

1. 定義電子郵件 **[!UICONTROL 主旨行]**。 直接在專用欄位中輸入您的主旨，或開啟運算式編輯器以使用各種屬性、運算式片段或選件來新增[個人化](../personalization/personalize.md)。

1. 如果要將檔案附加至電子郵件，請按一下&#x200B;**[!UICONTROL 新增附件]**&#x200B;按鈕，然後選取一或多個檔案。

   >[!NOTE]
   >
   >為避免出現效能問題，建議每封電子郵件不要包含多個附件。

   <!--limitation on size + number of files?-->

1. 如果您要以電子郵件傳送優惠方案，請使用&#x200B;**[!UICONTROL 設定優惠方案]**&#x200B;按鈕來選取優惠方案。

   然後，您可以使用個人化欄位將它們插入電子郵件中。 [了解如何傳送產品建議](../msg/offers.md)

## 編輯電子郵件內文

1. 按一下&#x200B;**[!UICONTROL 編輯電子郵件內文]**&#x200B;按鈕，使用[電子郵件Designer](get-started-email-designer.md#start-authoring)來建構和設計電子郵件內容。

   >[!NOTE]
   >
   >您也可以暫留在電子郵件預覽上，並選取&#x200B;**[!UICONTROL 開啟電子郵件設計工具]**。


   以下章節提供如何設計電子郵件內容的詳細資訊：

   * [從頭開始撰寫電子郵件](create-email-content.md)
   * [設定內容樣式](get-started-email-style.md)

1. 依預設，傳遞追蹤會啟用。 您可以從傳遞的&#x200B;**[!UICONTROL 設定]** > **[!UICONTROL 追蹤]**&#x200B;索引標籤停用或設定開啟追蹤。 [了解更多資訊](../advanced-settings/delivery-settings.md#tracking-tab)。 [了解如何新增連結和管理追蹤](message-tracking.md)

1. 定義好電子郵件內容後，請使用「**[!UICONTROL 模擬內容]**」按鈕在傳送前檢查其如何顯示。 您也可以驗證內容品質，以評估可讀性、CTA效能和整體品質。 [進一步瞭解內容品質驗證](../content/brands-score.md#validate-quality)

1. [瞭解如何預覽和測試您的電子郵件](../preview-test/preview-test.md)。
