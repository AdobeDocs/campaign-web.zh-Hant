---
audience: end-user
title: 使用載入檔案工作流程活動
description: 瞭解如何使用載入檔案工作流程活動
exl-id: 230177e2-1926-451a-8a66-0db962ada514
TQID: 'https://experienceleague.adobe.com/-7DovWUpzIiPRL7E-qtcD5wZ6EHg1BUA9VwJwNQo9A4'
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
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1319'
ht-degree: 35%
---
# 載入檔案 {#load-file}

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile"
>title="載入檔案活動"
>abstract="**載入檔案**&#x200B;活動為&#x200B;**資料管理**&#x200B;活動。 使用此活動可以處理儲存在外部檔案中的資料。 設定檔和資料不會新增到資料庫中，但輸入檔中的所有欄位皆可用於個人化，或用於更新設定檔或任何其他表格。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_outboundtransition"
>title="拒絕管理傳出轉變"
>abstract="拒絕管理傳出轉變"

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_outboundtransition_reject"
>title="拒絕管理拒絕的傳出轉變"
>abstract="拒絕管理拒絕的傳出轉變"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何上傳範例來定義外部檔案匯入、選取目標檔案來源，以及指定如何處理載入錯誤以將外部資料帶入工作流程。

>[!ENDSHADEBOX]

**載入檔案**&#x200B;活動為&#x200B;**資料管理**&#x200B;活動。 使用此活動來處理儲存在外部檔案中的設定檔和資料。 設定檔和資料未新增至資料庫，但輸入檔案中的所有欄位都可用於[個人化](../../personalization/gs-personalization.md)，或更新設定檔或任何其他表格。

>[!NOTE]
>支援的檔案格式包括：文字 (TXT) 和逗號分隔值 (CSV)。 使用Web使用者介面控制檯，您可以載入大小上限為50MB的檔案。 在使用者端主控台中，資料載入活動具有150MB的限制。 [了解更多](https://experienceleague.adobe.com/docs/campaign-web/v8/wf/design-workflows/load-file.html?lang=zh-Hant){target="_blank"}

此活動可與[調解](reconciliation.md)活動搭配使用，以將未識別的資料連結至現有資源。 例如，如果您將非標準資料匯入資料庫中，**載入檔案**&#x200B;活動可以放在&#x200B;**調解**&#x200B;活動之前。

## 設定載入檔案活動 {#load-configuration}

**載入檔案**&#x200B;活動組態包含兩個步驟。 首先，透過上傳範例檔案來定義預期的檔案結構。 完成此操作後，請指定要匯入其資料的檔案來源。 請依照下列步驟設定活動。

![工作流程載入檔案活動設定熒幕擷圖](../assets/workflow-load-file.png)

### 設定範例檔案 {#sample}

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_samplefile"
>title="範例檔案"
>abstract="透過上傳範例檔案來選取所需的檔案結構。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_formatting"
>title="載入檔案活動的格式化"
>abstract="在「**格式化**」區段中，指定檔案設定格式的方式，以確保可正確匯入該資料。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_valueremapping"
>title="載入檔案活動的值重新對應"
>abstract="使用此選項可將載入檔案中的特定值與新值相對應。 例如，如果欄包含「真」或「假」值，您可以新增對應，自動將這些值取代為字元「0」或「1」。"

請依照下列步驟，設定用來定義預期檔案結構的範例檔案：

1. 新增&#x200B;**載入檔案**&#x200B;活動至您的工作流程。

1. Select用來定義預期檔案結構的範例檔案。 若要這麼做，請按一下&#x200B;**[!UICONTROL 範例檔案]**&#x200B;區段中的&#x200B;**Select檔案**&#x200B;按鈕，並選取要使用的本機檔案。

   >[!NOTE]
   >
   >範例檔案的資料用於設定活動，但不匯入。 使用包含少量資料的範例檔案。 檔案格式必須與此[範例檔案](../../audience/file-audience.md#sample-file)對齊。

1. 此時會顯示範例檔案的預覽，最多顯示30行。

1. 在&#x200B;**[!UICONTROL 檔案型別]**&#x200B;下拉式清單中，指定檔案是使用分隔欄還是固定寬度欄。

   ![範例檔案設定熒幕擷圖](../assets/workflow-load-file-sample.png)

1. 對於分隔欄檔案型別，請使用&#x200B;**欄**&#x200B;區段來設定每個欄的屬性。

   +++檔案欄的可用選項

   * **[!UICONTROL 標籤]**：要針對資料行顯示的標籤。
   * **[!UICONTROL 資料型別]**：資料行中包含的資料型別。
   * **[!UICONTROL 寬度]** （字串資料型別）：欄中可顯示的最大字元數。
   * **[!UICONTROL 資料轉換]** （字串資料型別）：將轉換套用至資料行中包含的值。
   * **[!UICONTROL 空白字元管理]** （字串資料型別）：指定如何管理資料行中包含的空格。
   * **[!UICONTROL 分隔符號]** （日期、時間、整數和數字資料型別）：指定要做為分隔符號使用的字元。
   * **[!UICONTROL 允許NULL]**：指定如何管理資料行中的空白值。 如果出現空值，「Adobe Campaign預設」選項會擲回錯誤。
   * **[!UICONTROL 處理]**&#x200B;時發生錯誤（字串資料型別）：請指定其中一行發生錯誤時的行為。
   * **[!UICONTROL 值重新對應]**：此選項可讓您將特定值與新值對應。 例如，如果欄包含「真」/「假」值，您可以新增對應以自動將這些值取代為「0」/「1」字元。

   +++

1. 在「**格式化**」區段中，指定檔案設定格式的方式，以確保可正確匯入該資料。

### 定義要上傳的目標檔案 {#target}

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_targetfile"
>title="載入檔案活動的目標檔案"
>abstract="在「**[!UICONTROL 目標檔案]**」區段中，指定如何擷取要上傳到伺服器上的檔案。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_nameofthefile"
>title="檔案名稱"
>abstract="指定要上傳到伺服器上的欄位名稱。 按一下「**[!UICONTROL 開啟個人化對話框]**」圖示以利用運算式編輯器 (包含事件變數) 來計算檔案名稱。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_targetdb"
>title="目標資料庫"
>abstract="如果您正在存取已在用戶端主控台中設定的「**[!UICONTROL 載入檔案]**」活動，則在您已設定將檔案上傳到外部資料庫的活動時，可使用額外的「**[!UICONTROL 目標資料庫]**」區段。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_command"
>title="載入檔案命令"
>abstract="我們是基於安全性考量而允許使用任意命令進行預處理。 停用安全性選項 XtkSecurity_Disable_Preproc，以強制使用預先定義的命令清單。"

>[!CAUTION]
>
>在載入目標檔案之前，請確定它符合範例檔案格式。 檔案格式、欄結構或欄數的任何差異都可能導致工作流程執行期間發生錯誤。

若要定義要上傳的目標檔案，請執行下列步驟：

1. 在&#x200B;**[!UICONTROL 目標檔案]**&#x200B;區段中，指定擷取要在伺服器上載的檔案時要執行的動作。

   * **[!UICONTROL 從本機電腦上傳檔案]**： Select要從您的電腦上傳的檔案。

   * **[!UICONTROL 已在轉變中指定]**：上傳從先前活動（例如&#x200B;**[!UICONTROL 傳輸檔案]**）即將到來的入站轉變中指定的檔案。

   * **[!UICONTROL 預先處理檔案]**：上傳在上一個轉換中指定的檔案，並套用預先處理命令至該檔案，例如&#x200B;**[!UICONTROL 解壓縮]**&#x200B;或&#x200B;**[!UICONTROL 解密]**。

   * **[!UICONTROL 已計算]**：上傳在&#x200B;**[!UICONTROL 檔案名稱]**&#x200B;欄位中指定的檔案。 按一下「**[!UICONTROL 開啟個人化對話框]**」圖示以利用運算式編輯器 (包含事件變數) 來計算檔案名稱。

   ![目標檔案設定熒幕擷圖](../assets/workflow-load-file-config.png)

   >[!NOTE]
   >
   >如果您正在存取已在使用者端主控台中設定的&#x200B;**[!UICONTROL 載入檔案]**&#x200B;活動，如果您已將活動設定為上傳檔案至外部資料庫，則會顯示額外的&#x200B;**[!UICONTROL 目標資料庫]**&#x200B;區段。 它可讓您指定要將檔案上傳至Campaign伺服器或外部資料庫。

### 其他選項 {#options}

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_rejectmgt"
>title="拒絕載入檔案活動的管理"
>abstract="在「**拒絕管理**」區段中，指定活動在發生錯誤時應有的行為。 您可以定義允許的最大錯誤數，並切換「**[!UICONTROL 將拒絕保留在檔案中]**」選項以在伺服器上下載包含匯入期間發生之錯誤的檔案。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_delete"
>title="匯入後刪除檔案"
>abstract="切換「**匯入後刪除檔案**」在匯入檔案後，從伺服器刪除原始檔案。"

1. 在&#x200B;**拒絕管理**&#x200B;區段中，指定活動在發生錯誤時的行為方式：

   * 在&#x200B;**[!UICONTROL 允許的錯誤數]**&#x200B;欄位中，指定處理要載入的檔案時授權的錯誤數上限。 例如，如果該值設定為「20」，則當載入檔案時出現超過20個錯誤時，工作流程執行將失敗。

   * 若要保留載入檔案時發生的錯誤，請開啟&#x200B;**[!UICONTROL 保留檔案中的拒絕]**&#x200B;選項，並在&#x200B;**[!UICONTROL 拒絕檔案]**&#x200B;欄位中指定檔案的所要名稱。

     啟用此選項後，會在活動後新增一個名為「補充」的額外輸出轉變。 匯入期間發生的任何錯誤都會儲存在伺服器上指定的檔案中。

1. 若要在執行工作流程後從伺服器刪除上傳的檔案，請切換&#x200B;**[!UICONTROL 匯入後刪除檔案]**&#x200B;選項。

   ![其他選項設定熒幕擷圖](../assets/workflow-load-file-options.png)

1. 當設定正確時，按一下「**確認**」。

## 範例 {#load-example}

[此區段](reconciliation.md#reconciliation-example)中有與&#x200B;**調解**&#x200B;活動搭配使用的外部檔案載入範例。
