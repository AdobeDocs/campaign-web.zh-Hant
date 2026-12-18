---
audience: end-user
title: 產生式內容
description: 瞭解如何在Journey Optimizer中使用AI產生完整的內容體驗。
exl-id: d9d35c1d-13db-4d2c-82f8-1629fd1e5848
TQID: 'https://experienceleague.adobe.com/nXCZiZL0nd7Jso0wMFrBCEZCzzcx83-c0BdI-PxCOp4'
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
source-wordcount: '1660'
ht-degree: 2%
---
# 產生完整內容 {#generative-full-content}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在Adobe Campaign Web中產生電子郵件和登入頁面的文字和影像、調整產生的變化，以及建立推播通知的標題、訊息和影像，跨頻道提供完整的品牌內內容體驗。

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>開始使用此功能之前，請先閱讀相關的[護欄和限制](generative-gs.md#generative-guardrails)。
></br>
>
>您必須先同意[使用者合約](https://www.adobe.com/tw/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html){target="_blank"}，才能使用AI在Adobe Campaign網頁中產生內容。 如需詳細資訊，請聯絡您的 Adobe 代表。

在Adobe Campaign Web中使用AI，跨電子郵件、登陸頁面和推播通知通道產生完整的內容體驗。 AI可建立與受眾產生共鳴的完整內容，協助您最佳化傳送影響。

## 適用於電子郵件與登陸頁面 {#email-web-channels}

使用AI為您的電子郵件傳送和登入頁面產生完整的內容體驗，產生文字和影像。 這項強大的功能可協助您建立吸引人的品牌內內容，連結所有數位接觸點的對象。

### 存取及設定 {#access-configure}

開始使用AI建立內容之前，您需要設定您的傳送並開啟內容編輯器。 使用下列步驟準備您的工作區並存取「產生內容」面板。

1. 建立及設定您的傳遞：

   * **電子郵件**：建立並設定您的電子郵件傳遞後，請按一下&#x200B;**[!UICONTROL 編輯內容]**。 [了解更多](../email/create-email-content.md)
   * **登陸頁面**：建立並設定您的登陸頁面後，請按一下&#x200B;**[!UICONTROL 編輯內容]**。 [了解更多](../landing-pages/create-lp.md)

1. 視需要個人化您的版面配置，並存取&#x200B;**[!UICONTROL 產生內容]**&#x200B;功能表。

   ![產生內容面板，顯示品牌選擇和提示欄位](assets/full-email-1.png){zoomable="yes"}

### 產生完整內容 {#generate-content}

開啟「產生內容」後，您現在可以設定產生設定，以建立符合您的品牌和促銷活動目標的內容。 自訂文字和影像引數、新增品牌資產，並提供提示以引導AI為您的受眾產生相關變數。

1. Select您的&#x200B;**[!UICONTROL 品牌]**，以確保AI產生的內容符合您的品牌規格。 [進一步瞭解](brands.md)品牌。

1. 說明您要在&#x200B;**[!UICONTROL 提示]**&#x200B;欄位中產生的內容，以微調內容。

   如果您需要製作提示的協助，請存取&#x200B;**[!UICONTROL 提示程式庫]**，它提供各種不同的提示概念，以改進您的傳遞。 [進一步瞭解提示最佳實務](ai-assistant-prompting-guide.md)

   ![顯示Adobe Campaign Web提示程式庫的熒幕擷圖](assets/full-email-2.png){zoomable="yes"}

1. **對於電子郵件**，您可以切換&#x200B;**[!UICONTROL 主旨列]**&#x200B;和&#x200B;**[!UICONTROL 預先標題]**&#x200B;選項以將其包含在變體產生中。

1. 使用&#x200B;**[!UICONTROL 文字設定]**&#x200B;選項量身打造您的提示：

   * **[!UICONTROL 通訊策略]**：選擇最適合您產生文字的通訊樣式。
   * **[!UICONTROL 語言]**：選擇您產生內容的語言。
   * **[!UICONTROL 語調]**：確定您的電子郵件語調可與您的對象產生共鳴。 無論您是要提供資訊、好玩或具有說服力，AI都會據以調整訊息。

     ![熒幕擷圖顯示Adobe Campaign Web中的文字設定選項](assets/full-email-4.png){zoomable="yes"}

1. 選擇您的&#x200B;**[!UICONTROL 影像設定]**：

   * **[!UICONTROL 內容型別]**：將視覺元素的本質分類，區分不同的視覺呈現形式，例如像片、圖形或藝術品。
   * **[!UICONTROL 視覺強度]**：調整影像的強度，控制影像的影響。 較低的設定(2)可建立較柔和的外觀，而較高的設定(10)則使影像更鮮豔。
   * **[!UICONTROL 色彩和色調]**：調整色彩的整體外觀以及傳達的氣氛或氣氛。
   * **[!UICONTROL 光線]**：修改影像中的光線，以調整其氣氛並反白顯示特定元素。
   * **[!UICONTROL 構成]**：在影像框架中排列元素。

1. 從&#x200B;**[!UICONTROL 參考內容]**&#x200B;功能表，按一下&#x200B;**[!UICONTROL 上傳檔案]**&#x200B;以新增任何品牌資產，該資產包含可提供額外內容AI的內容或選取先前上傳的內容。

   先前上傳的檔案可在&#x200B;**[!UICONTROL 已上傳的參考內容]**&#x200B;下拉式清單中使用。 只需切換您要納入產生代的資產。

   ![熒幕擷圖顯示Adobe Campaign Web中的品牌設定選項](assets/full-email-3.png){zoomable="yes"}

1. 提示就緒後，請按一下[產生]。**&#x200B;**

### 精簡並完成 {#refine-finalize}

產生內容變化後，您可以微調結果以確保它們符合您的確切要求。 檢閱品牌一致性、調整語調和語言，並準備內容以在傳送中啟用。

1. 產生之後，瀏覽&#x200B;**[!UICONTROL 變數]**。

1. 按一下百分比圖示可檢視您的&#x200B;**[!UICONTROL 品牌一致性分數]**，並識別與您的品牌之間的任何不一致性。

   深入瞭解[品牌一致性分數](brands-score.md)。

   ![](assets/full-email-7.png){zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL 預覽]**&#x200B;以檢視所選變數的全熒幕版本，或按一下&#x200B;**[!UICONTROL 套用]**&#x200B;以取代您目前的內容。

1. 導覽至&#x200B;**[!UICONTROL 預覽]**&#x200B;視窗中的&#x200B;**[!UICONTROL 調整]**&#x200B;選項，以存取其他自訂功能：

   * **[!UICONTROL 重新寫詞]**：重新寫入郵件，同時保留其意義。 此選項可協助您產生替代用語、改善流量或調整詞句，而不變更核心訊息。

   * **[!UICONTROL 使用較簡單的語言]**：使用AI編輯/調整您的語言，確保更廣大的受眾擁有清晰易懂的溝通方式。

   * **[!UICONTROL 翻譯]**：簡化您的語言，確保更廣大的受眾能清楚無誤地瞭解。

   * **[!UICONTROL 變更語調]**：調整訊息的語調，以更符合您的通訊風格，例如，讓訊息更友好、更專業、更緊急，或更具啟發性。

   * **[!UICONTROL 變更通訊策略]**：根據您的目標修改傳訊方式，例如建立緊急狀態或強調令人興奮的吸引力。

     ![調整功能表顯示選項](assets/full-email-5.png){zoomable="yes"}

1. 開啟&#x200B;**[!UICONTROL 品牌一致性]**&#x200B;標籤，檢視您的內容如何與您的[品牌指南](brands.md)一致。

1. 找到適當的內容後，請按一下&#x200B;**[!UICONTROL Select]**。

1. 插入個人化欄位，以根據設定檔資料自訂您的內容。 然後，按一下&#x200B;**[!UICONTROL 模擬內容]**&#x200B;按鈕以控制呈現，並使用測試設定檔檢查個人化設定。 [了解更多](../preview-test/preview-content.md)

1. 檢閱並啟用您的內容：
   * **電子郵件**：當您定義內容、對象和排程時，就可以準備電子郵件傳遞了。 [了解更多](../monitor/prepare-send.md)
   * **登陸頁面**：一旦您的登陸頁面準備就緒，您就可以發佈該頁面，以供訊息使用。 [了解更多](../landing-pages/create-lp.md)

## 適用於行動裝置頻道 {#mobile-channels}

「產生內容」也支援行動推播通知的內容產生，讓您為行動應用程式建立吸引人的標題、訊息和影像。 這可協助您在包括行動裝置在內的所有客戶接觸點維持一致的高品質通訊。

### 存取及設定 {#mobile-access-configure}

若要使用AI產生推播通知的內容，請先設定推播傳送並開啟內容編輯器。 下列步驟將引導您準備傳送內容並存取產生內容工具。

1. 建立及設定推播通知傳遞之後，請按一下[編輯內容]。**&#x200B;**

   如需設定推播傳遞的詳細資訊，請參閱[此頁面](../push/create-push.md)。

1. 視需要個人化您的推播通知。 [了解更多](../push/content-push.md)

1. 存取&#x200B;**[!UICONTROL 顯示產生內容]**&#x200B;功能表。

   ![顯示[產生內容]功能表的熒幕擷圖](assets/push-genai-1.png){zoomable="yes"}

### 產生完整內容 {#mobile-generate-content}

存取「產生推播通知內容」後，您可以進行產生設定，以建立吸引人的行動內容。 定義您的文字和影像偏好設定、選取品牌資產，並使用提示產生推播通知變化，以吸引您的行動使用者。

1. Select您的&#x200B;**[!UICONTROL 品牌]**，以確保AI產生的內容符合您的品牌規格。 [進一步瞭解](brands.md)品牌。

1. 說明您要在&#x200B;**[!UICONTROL 提示]**&#x200B;欄位中產生的內容，以微調內容。

   如果您正在尋求製作提示的協助，請存取&#x200B;**[!UICONTROL 提示程式庫]**，它提供各種提示概念，以改進您的傳遞。 [進一步瞭解提示最佳實務](ai-assistant-prompting-guide.md)

   ![產生包含提示欄位和選項的內容](assets/push-genai-2.png){zoomable="yes"}

1. 選擇要產生的欄位： **[!UICONTROL 標題]**、**[!UICONTROL 子標題]**、**[!UICONTROL 訊息]**&#x200B;和/或&#x200B;**[!UICONTROL 影像]**。

1. 使用&#x200B;**[!UICONTROL 文字設定]**&#x200B;選項量身打造您的提示：

   * **[!UICONTROL 通訊策略]**：選擇最適合您產生文字的通訊樣式。
   * **[!UICONTROL 語言]**：選擇您產生內容的語言。
   * **[!UICONTROL 音調]**：您的推播通知音調應該會對您的對象產生共鳴。 無論您是要提供豐富資訊、好玩或有說服力，AI都能據以調整訊息。

     推播通知的![文字設定面板](assets/push-genai-3.png){zoomable="yes"}

1. 選擇您的&#x200B;**[!UICONTROL 影像設定]**：

   * **[!UICONTROL 內容型別]**：將視覺元素的本質分類，區分不同的視覺呈現形式，例如像片、圖形或藝術品。
   * **[!UICONTROL 視覺強度]**：調整影像的強度，控制影像的影響。 較低的設定(2)可建立更柔和、更克制的外觀，而較高的設定(10)則可讓影像更生動、視覺效果更強大。
   * **[!UICONTROL 光線]**：調整影像中的光線，以調整其大氣的形狀，並反白顯示特定的元素。
   * **[!UICONTROL 構成]**：在影像框架中排列元素。

     ![推播通知的影像設定](assets/push-genai-4.png){zoomable="yes"}

1. 從&#x200B;**[!UICONTROL 參考內容]**&#x200B;功能表，按一下&#x200B;**[!UICONTROL 上傳檔案]**&#x200B;以新增任何品牌資產，該資產包含可提供額外內容AI的內容或選取先前上傳的內容。

   先前上傳的檔案可在&#x200B;**[!UICONTROL 已上傳的參考內容]**&#x200B;下拉式清單中使用。 只需切換您要納入產生代的資產。

1. 提示就緒後，請按一下[產生]。**&#x200B;**

### 精簡並完成 {#mobile-refine-finalize}

檢閱您產生的推播通知變化後，您可以改善內容以使其完美。 在啟動推播行銷活動之前，使用精簡工具來調整語言和語氣、驗證品牌一致性並個人化內容。

1. 瀏覽產生的&#x200B;**[!UICONTROL 變數]**。

1. 按一下百分比圖示可檢視您的&#x200B;**[!UICONTROL 品牌一致性分數]**，並識別與您的品牌之間的任何不一致性。

   深入瞭解[品牌一致性分數](brands-score.md)。

   ![產生推播通知變數，具有品牌一致性分數](assets/push-genai-6.png){zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL 預覽]**&#x200B;以檢視所選變數的全熒幕版本，或按一下&#x200B;**[!UICONTROL 套用]**&#x200B;以取代您目前的內容。

1. 導覽至&#x200B;**[!UICONTROL 預覽]**&#x200B;視窗中的&#x200B;**[!UICONTROL 調整]**&#x200B;選項，以存取其他自訂功能：

   * **[!UICONTROL 使用作為參考內容]**：使用選擇的變體作為參考內容來產生其他結果。
   * **[!UICONTROL 重述]**：以不同的方式重述您的訊息，讓您的寫作保持新鮮，並吸引不同受眾。
   * **[!UICONTROL 使用較簡單的語言]**：簡化您的語言，確保更廣大的受眾能夠清楚無誤地使用。
   * **[!UICONTROL 翻譯]**：簡化您的語言，確保更廣大的受眾能清楚無誤地瞭解。

   您也可以變更文字的&#x200B;**[!UICONTROL 音調]**&#x200B;和&#x200B;**[!UICONTROL 通訊策略]**。

   ![調整推播通知的選項](assets/push-genai-5.png){zoomable="yes"}

1. 開啟&#x200B;**[!UICONTROL 品牌一致性]**&#x200B;標籤，檢視您的內容如何與您的[品牌指南](brands.md)一致。

1. 找到適當的內容後，請按一下&#x200B;**[!UICONTROL Select]**。

1. 插入個人化欄位，以根據設定檔資料自訂您的電子郵件內容。 然後，按一下&#x200B;**[!UICONTROL 模擬內容]**&#x200B;按鈕以控制轉譯，並使用測試設定檔檢查個人化設定。 [了解更多](../preview-test/preview-content.md)

定義內容、對象和排程時，請準備推送傳送。 [了解更多](../monitor/prepare-send.md)

## 操作說明影片 {#video}

瞭解如何使用AI產生完整的電子郵件內容、文字和影像。

>[!VIDEO](https://video.tv.adobe.com/v/3505102?captions=chi_hant)