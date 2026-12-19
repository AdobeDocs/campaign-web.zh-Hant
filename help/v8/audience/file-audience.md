---
audience: end-user
title: 從檔案載入電子郵件客群
description: 瞭解如何從外部檔案載入設定檔，以建立您的電子郵件對象
exl-id: e6e0dd01-5573-4261-aace-fd173827c383
TQID: 'https://experienceleague.adobe.com/nYbaAG2fwqgnoE-Xnw-k5frpOAuD1bkHfUMC91LpXxc'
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
source-wordcount: '1051'
ht-degree: 17%
---
# 從檔案載入電子郵件客群 {#audience-from-file}

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_select"
>title="檔案選取"
>abstract="選取要上傳的本機檔案。 支援的格式為 TXT 和 CSV。 將您的檔案格式和以下連結的檔案範例保持一致。"

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_columns"
>title="欄定義"
>abstract="檢查外部檔案的欄格式。"

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_formatting"
>title="格式化參數"
>abstract="指定外部文件的格式，確保可正確匯入資料。"

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_preview"
>title="預覽您的檔案"
>abstract="檢查外部檔案的欄預覽。 此畫面最多僅顯示 30 筆記錄。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何符合從檔案載入設定檔的需求、選取並設定TXT或CSV輸入檔案，以及預覽和測試您的電子郵件，以便您能夠放心地傳送至外部設定檔。

>[!ENDSHADEBOX]

Adobe Campaign Web使用者介面可讓您定位儲存在外部檔案中的設定檔。 載入設定檔後，輸入檔案中的所有欄位都可用於個人化您的傳遞[瞭解如何個人化您的內容](../personalization/personalize.md)。

您可以選擇只載入此特定獨立電子郵件傳遞的設定檔，而不將其新增至資料庫，或將其匯入並調解至資料庫。 [了解更多資訊](#upload)。

>[!NOTE]
>
>此頁面說明在建立獨立電子郵件傳送時，如何從檔案載入外部設定檔。 若要從工作流程內容中的檔案載入資料，請參閱[此頁面](../workflows/activities/load-file.md)。

## 必讀 {#must-read}

* 此功能僅適用於&#x200B;**電子郵件傳遞**。
* 支援的檔案格式包括：文字 (TXT) 和逗號分隔值 (CSV)。
* 從外部檔案載入目標群體時，您不能使用[控制組](control-group.md)。

## Select並設定輸入檔案 {#upload}

若要從電子郵件中的檔案定位設定檔，請執行下列步驟：

1. 開啟現有的電子郵件傳遞，或[建立新的電子郵件傳遞](../email/create-email.md)。
1. 在&#x200B;**對象**&#x200B;區段中，按一下&#x200B;**Select對象**&#x200B;按鈕，然後從檔案&#x200B;**選擇** Select。

   ![顯示「對象」區段](assets/select-from-file.png){zoomable="yes"}中「來自檔案的Select」選項的熒幕擷圖

1. Select要載入的本機檔案。 檔案格式必須與[範例檔案](#sample-file)對齊。
1. 在畫面中央區段預覽並檢查資料的對應方式。

   ![顯示中央區段中資料對應預覽的熒幕擷圖](assets/select-from-file-map.png)

1. 從&#x200B;**位址列位**&#x200B;下拉式清單中指定包含電子郵件地址的欄。 如果輸入檔案中有這類資訊，您也可以選取封鎖清單欄。
1. 在&#x200B;**[!UICONTROL 欄]**&#x200B;區段中，展開欄以調整其設定並定義如何使用可用選項格式化資料。 對於要用於調解的每個資料行，請使用&#x200B;**[!UICONTROL Select目的地欄位]**&#x200B;將其對應到收件者結構描述屬性。

1. 使用&#x200B;**[!UICONTROL 不要將收件者匯入資料庫]**&#x200B;引數，以控制是否將檔案的設定檔匯入及調解到資料庫中。 如果您選擇匯入它們，則會顯示&#x200B;**[!UICONTROL 欄位對應與調解]**&#x200B;區段。 設定下列引數：

   ![顯示中央區段中資料對應預覽的熒幕擷圖](assets/select-from-file-map2.png)

   +++**[!UICONTROL 作業]**

   選擇要在資料庫上執行的動作：

   * **[!UICONTROL 更新或插入]**：如果記錄存在於資料庫中，則更新記錄，否則建立記錄。
   * **[!UICONTROL 插入]**：將記錄插入資料庫。
   * **[!UICONTROL 更新]**：僅更新現有記錄。
   * **[!UICONTROL 僅調解]**：在資料庫中尋找記錄，但未執行更新。
   * **[!UICONTROL 刪除]**：從資料庫刪除記錄。

   +++

   +++**[!UICONTROL 管理重複專案]**

   選擇如何處理同時存在於檔案和資料庫中的記錄：

   * **[!UICONTROL 更新]** （預設）：更新記錄。
   * **[!UICONTROL 拒絕實體]**：排除它並記錄錯誤。
   * **[!UICONTROL 忽略]**：排除它而不保留追蹤。

   +++

   +++**[!UICONTROL 雙人管理]**

   選擇如何處理在檔案本身中出現多次的記錄：

   * **[!UICONTROL 更新]** （預設）：沒有重複資料刪除；最後一個相符的記錄優先。
   * **[!UICONTROL 拒絕實體]**：排除額外的記錄並記錄錯誤。
   * **[!UICONTROL 忽略]**：排除多餘的記錄，但不保留追蹤。

   +++

   +++**[!UICONTROL 拒絕型別]**

   選擇在調解期間如何處理欄位層級錯誤：

   * **[!UICONTROL 忽略並記錄警告]**：匯入所有其他欄位並記錄錯誤。
   * **[!UICONTROL 拒絕父元素]**：拒絕整個記錄。
   * **[!UICONTROL 拒絕所有元素]**：停止匯入並拒絕所有專案。

   +++

   +++**[!UICONTROL 調解金鑰欄位]**

   在&#x200B;**[!UICONTROL 欄]**&#x200B;區段中，您已將某些欄對應到目的地欄位。 在此，選取這些對應欄位中應該使用哪些來識別記錄。

   +++

1. 在&#x200B;**[!UICONTROL 格式]**&#x200B;區段中，指定檔案使用的編碼、字串分隔符號和欄分隔符號。
1. 當設定正確時，按一下「**確認**」。

建立訊息內容時，運用輸入檔案中的欄位來新增個人化。 [了解如何個人化內容](../personalization/personalize.md)

![熒幕擷圖顯示使用輸入檔案中的欄位個人化選項](assets/select-external-perso.png){zoomable="yes"}

## 範例檔案 {#sample-file}

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_samplefile"
>title="從檔案載入客群"
>abstract="支援的檔案格式為 TXT 和 CSV。 使用第一行作為欄標題。 讓您的檔案格式符合以下連結所提供的檔案範例。"

載入外部檔案以定位傳送中的設定檔時，請確定輸入檔案符合以下建議：

* 支援的格式為 TXT 和 CSV。
* 檔案中的第一行是欄標題。
* 將檔案格式與下列範例檔案對齊：

  ```
  lastname,firstname,city,birthdate,email,denylist
  Smith,Hayden,Paris,23/05/1985,hayden.smith@example.com,0
  Mars,Daniel,London,17/11/1999,danny.mars@example.com,0
  Smith,Clara,Roma,08/02/1979,clara.smith@example.com,0
  Durance,Allison,San Francisco,15/12/2000,allison.durance@example.com,1
  ```

## 預覽和測試您的電子郵件 {#test}

使用從檔案上傳的對象時，Campaign Web可讓您預覽和傳送校樣。 要執行此操作，請依照下列步驟執行：

1. 從您的傳遞內容編輯畫面按一下&#x200B;**[!UICONTROL 模擬內容按鈕]**，然後按一下&#x200B;**[!UICONTROL 新增測試設定檔]**&#x200B;按鈕。

1. 上傳的檔案中包含的設定檔隨即顯示。 Select您要用來預覽內容的設定檔，然後按一下&#x200B;**[!UICONTROL Select]**。

1. 傳遞內容的預覽會顯示在畫面的右側窗格中。 個人化元素會取代為左側窗格中選取之設定檔的資料。 [進一步瞭解傳遞內容預覽](../preview-test/preview-content.md)

   ![熒幕擷圖顯示具有個人化元素的傳遞內容預覽](assets/file-upload-preview.png){zoomable="yes"}

1. 若要傳送校樣，請按一下&#x200B;**[!UICONTROL 傳送校樣]**&#x200B;按鈕。

1. 按一下&#x200B;**[!UICONTROL 上傳校訂設定檔]**&#x200B;按鈕，然後選取包含校訂收件者的.txt或.csv檔案。

   >[!CAUTION]
   >
   >確保檔案格式符合用來上傳對象的格式。 任何格式錯誤都會顯示警報。

1. 新增校訂設定檔且您已準備好傳送校訂時，請按一下&#x200B;**[!UICONTROL 傳送校訂]**&#x200B;按鈕，並確認傳送。

   ![顯示證明傳送程式的熒幕擷圖](assets/file-upload-test.png){zoomable="yes"}

1. 隨時使用&#x200B;**[!UICONTROL 檢視校樣]**&#x200B;按鈕監視校樣的傳送。 [進一步瞭解校訂監視](../preview-test/test-deliveries.md#access-test-deliveries)