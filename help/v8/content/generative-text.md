---
audience: end-user
title: 產生式內容
description: 瞭解如何使用AI產生文字內容體驗
exl-id: da60d57e-d17f-40eb-9c24-0bfea940d236
TQID: 'https://experienceleague.adobe.com/yV28iGW0nS-R6ZgQnfOrpfZlCzQu-1Ng1TH6aWD8QOg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1490'
ht-degree: 2%
---
# 產生文字 {#generative-text}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在Adobe Campaign Web中設定電子郵件和登入頁面的提示和文字設定、調整產生的變化，以及產生符合您品牌和通訊目標的推播通知和SMS訊息文字。

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>開始使用此功能之前，請先閱讀相關的[護欄和限制](generative-gs.md#generative-guardrails)。
></br>
>
>您必須先同意[使用者合約](https://www.adobe.com/tw/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html){target="_blank"}，才能使用AI在Adobe Campaign網頁中產生內容。 如需詳細資訊，請聯絡您的 Adobe 代表。

在Adobe Campaign網頁中使用人工智慧來產生吸引人的文字，以引起觀眾的共鳴。 無論您是要增強電子郵件復本、製作說服力的登陸頁面內容、撰寫推播通知訊息，還是撰寫SMS文字，AI都能協助您提供清晰、具影響力的通訊。

## 適用於電子郵件與登陸頁面 {#email-web-channels}

使用AI為您的電子郵件傳送和登入頁面產生高品質的文字內容。 此功能可讓您建立引人入勝的品牌內傳訊功能，透過數位接觸點與您的對象連結。

### 存取及設定 {#access-configure}

開始使用AI產生文字內容之前，您需要設定傳遞並存取內容編輯器。 請依照下列步驟準備您的工作區，並開啟「產生內容」面板。

1. 建立及設定您的傳遞：

   * **電子郵件**：建立並設定您的電子郵件傳遞後，請按一下&#x200B;**[!UICONTROL 編輯內容]**。 [了解更多](../email/create-email-content.md)
   * **登陸頁面**：建立並設定您的登陸頁面後，請按一下&#x200B;**[!UICONTROL 編輯內容]**。 [了解更多](../landing-pages/create-lp.md)

1. Select **[!UICONTROL 文字元件]**&#x200B;以鎖定特定內容，並存取&#x200B;**[!UICONTROL 產生內容]**&#x200B;功能表。

   ![熒幕擷圖顯示Adobe Campaign Web中的文字元件選取專案](assets/text-genai-1.png){zoomable="yes"}

### 產生文字 {#generate-content}

瞭解如何使用AI製作清晰的提示、微調設定並產生量身打造的文字，以確保您的訊息符合您的品牌和溝通目標。

1. Select您的&#x200B;**[!UICONTROL 品牌]**，以確保AI產生的內容符合您的品牌規格。 [進一步瞭解](brands.md)品牌。

1. 描述您要在&#x200B;**[!UICONTROL 提示]**&#x200B;欄位中產生的內容，以微調內容。

   如果您需要製作提示的協助，請存取&#x200B;**[!UICONTROL 提示程式庫]**，它提供各種不同的提示概念，以改進您的傳遞。 [進一步瞭解提示最佳實務](ai-assistant-prompting-guide.md)

   ![熒幕擷圖顯示Adobe Campaign Web中的提示程式庫](assets/text-genai-2.png){zoomable="yes"}

1. 使用&#x200B;**[!UICONTROL 文字設定]**&#x200B;選項量身打造您的提示：

   * **[!UICONTROL 通訊策略]**：選擇最適合您產生文字的通訊樣式。
   * **[!UICONTROL 語言]**：選擇您產生內容的語言。
   * **[!UICONTROL 語調]**：確定您的電子郵件語調可與您的對象產生共鳴。 無論您是要提供資訊、好玩或具有說服力，AI都會據以調整訊息。
   * **文字長度**：使用滑桿來選取所要的文字長度。

     ![熒幕擷圖顯示Adobe Campaign Web中的文字設定選項](assets/text-genai-4.png){zoomable="yes"}

1. 從&#x200B;**[!UICONTROL 參考內容]**&#x200B;功能表，按一下&#x200B;**[!UICONTROL 上傳檔案]**&#x200B;以新增任何品牌資產，該資產包含可提供額外內容AI的內容或選取先前上傳的內容。

   先前上傳的檔案可在&#x200B;**[!UICONTROL 已上傳的參考內容]**&#x200B;下拉式清單中使用。 只需切換您要納入產生代的資產。

1. 提示就緒後，請按一下[產生]。**&#x200B;**

### 精簡並完成 {#refine-finalize}

瞭解如何檢閱產生的文字、進行微調並套用個人化來最終確定您的內容、建立經過微調並準備傳送的互動訊息。

1. 瀏覽產生的&#x200B;**[!UICONTROL 變數]**。

1. 按一下百分比圖示可檢視您的&#x200B;**[!UICONTROL 品牌一致性分數]**，並識別與您的品牌之間的任何不一致性。

   深入瞭解[品牌一致性分數](brands-score.md)。

   ![](assets/text-genai-6.png){zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL 預覽]**&#x200B;以檢視所選變數的全熒幕版本，或按一下&#x200B;**[!UICONTROL 套用]**&#x200B;以取代您目前的內容。

1. 導覽至&#x200B;**[!UICONTROL 預覽]**&#x200B;視窗中的&#x200B;**[!UICONTROL 調整]**&#x200B;選項，以存取其他自訂功能：

   * **[!UICONTROL 使用作為參考內容]**：選擇的變體作為參考內容以產生其他結果。
   * **[!UICONTROL 精心設計]**：展開特定主題，提供更多詳細資訊，以增進瞭解與參與。
   * **[!UICONTROL 摘要]**：將關鍵點濃縮為清晰、簡潔的摘要，以吸引注意並鼓勵進一步閱讀。
   * **[!UICONTROL 重述]**：以不同的方式重述您的訊息，讓您的寫作保持新鮮，並吸引不同受眾。
   * **[!UICONTROL 使用較簡單的語言]**：簡化您的語言，確保更廣大的受眾能夠清楚無誤地使用。
   * **[!UICONTROL 翻譯]**：簡化您的語言，確保更廣大的受眾能清楚無誤地瞭解。

   您也可以變更文字的&#x200B;**[!UICONTROL 音調]**&#x200B;和&#x200B;**[!UICONTROL 通訊策略]**。

   ![顯示Adobe Campaign Web精簡選項的熒幕擷圖](assets/text-genai-5.png){zoomable="yes"}

1. 開啟&#x200B;**[!UICONTROL 品牌一致性]**&#x200B;標籤，檢視您的內容如何與您的[品牌指南](../content/brands.md)一致。

1. 找到適當的內容後，請按一下&#x200B;**[!UICONTROL Select]**。

1. 插入個人化欄位，以根據設定檔資料自訂您的內容。 然後，按一下&#x200B;**[!UICONTROL 模擬內容]**&#x200B;按鈕以控制轉譯，並使用測試設定檔檢查個人化設定。 [了解更多](../preview-test/preview-content.md)

1. 檢閱並啟用您的內容：
   * **電子郵件**：當您定義內容、對象和排程時，就可以準備電子郵件傳遞了。 [了解更多](../monitor/prepare-send.md)
   * **登陸頁面**：一旦您的登陸頁面準備就緒，您就可以發佈該頁面，以供訊息使用。 [了解更多](../landing-pages/create-lp.md)

## 適用於行動裝置頻道 {#mobile-channels}

使用AI為您的推播通知和SMS訊息產生引人入勝的文字內容，協助您建立吸引人的行動通訊，在所有行動接觸點與您的對象連線。

### 存取及設定 {#mobile-access-configure}

在使用AI為行動裝置頻道產生文字之前，您必須設定您的傳送並存取產生內容。

1. 建立及設定您的行動傳送：
   * **推播通知**：建立並設定您的推播通知傳遞後，請按一下&#x200B;**[!UICONTROL 編輯內容]**。 [了解更多](../push/create-push.md)
   * **簡訊**：建立並設定您的簡訊傳遞後，請按一下&#x200B;**[!UICONTROL 編輯內容]**。 [了解更多](../sms/create-sms.md)

1. 視需要個人化您的訊息：
   * **推播通知**： [深入瞭解](../push/content-push.md)
   * **簡訊**： [深入瞭解](../sms/content-sms.md)

1. 存取&#x200B;**[!UICONTROL 顯示產生內容]**&#x200B;功能表。

   ![顯示[產生內容]功能表的熒幕擷圖](assets/sms-genai-1.png){zoomable="yes"}

### 產生文字 {#mobile-generate-content}

存取「產生內容」後，您可以進行產生設定，以建立符合您品牌和傳送目標的行動內容。 自訂文字引數、新增品牌資產，並提供提示以引導AI產生相關變數。

1. Select您的&#x200B;**[!UICONTROL 品牌]**，以確保AI產生的內容符合您的品牌規格。 [進一步瞭解](brands.md)品牌。

1. 說明您要在&#x200B;**[!UICONTROL 提示]**&#x200B;欄位中產生的內容，以微調內容。

   如果您正在尋求製作提示的協助，請存取&#x200B;**[!UICONTROL 提示程式庫]**，它提供各種提示概念，以改進您的傳遞。 [進一步瞭解提示最佳實務](ai-assistant-prompting-guide.md)

   ![產生包含提示欄位和選項的內容](assets/sms-genai-2.png){zoomable="yes"}

1. **針對推播通知**，選擇您要產生的文字欄位： **[!UICONTROL Title]**、**[!UICONTROL Subtitle]**&#x200B;和/或&#x200B;**[!UICONTROL 訊息]**。

1. 使用&#x200B;**[!UICONTROL 文字設定]**&#x200B;選項量身打造您的提示：

   * **[!UICONTROL 通訊策略]**：選擇最適合您產生文字的通訊樣式。
   * **[!UICONTROL 語言]**：選擇您產生內容的語言。
   * **[!UICONTROL 音調]**：音調應該會與您的對象產生共鳴。 無論您是要提供豐富資訊、好玩或有說服力，AI都能據以調整訊息。
   * **[!UICONTROL Length]**：使用範圍滑桿來Select內容的長度。

     ![文字設定面板](assets/sms-genai-3.png){zoomable="yes"}

1. 從&#x200B;**[!UICONTROL 參考內容]**&#x200B;功能表，按一下&#x200B;**[!UICONTROL 上傳檔案]**&#x200B;以新增任何品牌資產，該資產包含可提供額外內容AI的內容或選取先前上傳的內容。

   先前上傳的檔案可在&#x200B;**[!UICONTROL 已上傳的參考內容]**&#x200B;下拉式清單中使用。 只需切換您要納入產生代的資產。

1. 提示就緒後，請按一下[產生]。**&#x200B;**

### 精簡並完成 {#mobile-refine-finalize}

產生行動訊息的文字變化後，您可以微調結果以確保其符合您的確切要求。 檢閱品牌一致性、調整語調和語言，並準備內容以進行啟用。

1. 產生之後，瀏覽&#x200B;**[!UICONTROL 變數]**。

1. 按一下百分比圖示可檢視您的&#x200B;**[!UICONTROL 品牌一致性分數]**，並識別與您的品牌之間的任何不一致性。

   深入瞭解[品牌一致性分數](brands-score.md)。

   ![調整功能表](assets/sms-genai-4.png){zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL 預覽]**&#x200B;以檢視所選變數的全熒幕版本，或按一下&#x200B;**[!UICONTROL 套用]**&#x200B;以取代您目前的內容。

1. 導覽至&#x200B;**[!UICONTROL 預覽]**&#x200B;視窗中的&#x200B;**[!UICONTROL 調整]**&#x200B;選項，以存取其他自訂功能：

   * **[!UICONTROL 使用作為參考內容]**：選擇的變體將作為參考內容以產生其他結果。

   * **[!UICONTROL 重新寫詞]**：重新寫入郵件，同時保留其意義。 此選項可協助您產生替代用語、改善流量或調整詞句，而不變更核心訊息。

   * **[!UICONTROL 使用較簡單的語言]**：使用AI編輯/調整您的語言，確保更廣大的受眾擁有清晰易懂的溝通方式。

   * **[!UICONTROL 翻譯]**：簡化您的語言，確保更廣大的受眾能清楚無誤地瞭解。

   * **[!UICONTROL 變更語調]**：調整訊息的語調，以更符合您的通訊風格，例如，讓訊息更友好、更專業、更緊急，或更具啟發性。

   * **[!UICONTROL 變更通訊策略]**：根據您的目標修改傳訊方式，例如建立緊急狀態或強調令人興奮的吸引力。

     ![產生的文字變化與品牌對齊分數](assets/sms-genai-5.png){zoomable="yes"}

1. 開啟&#x200B;**[!UICONTROL 品牌一致性]**&#x200B;標籤，檢視您的內容如何與您的[品牌指南](brands.md)一致。

1. 找到適當的內容後，請按一下&#x200B;**[!UICONTROL Select]**。

1. 插入個人化欄位，以根據設定檔資料自訂您的內容。 然後，按一下&#x200B;**[!UICONTROL 模擬內容]**&#x200B;按鈕以控制呈現，並使用測試設定檔檢查個人化設定。 [了解更多](../personalization/personalize.md)

1. 檢閱並啟用您的內容：
   * **推播通知**：當您定義內容、對象和排程時，就可以準備推播通知傳遞。 [了解更多](../push/send-push.md)
   * **簡訊**：一旦您的簡訊準備就緒，您就可以發佈簡訊，以供訊息使用。 [了解更多](../sms/send-sms.md)
