---
title: 管理目標對應
description: 瞭解如何管理目標對應。
exl-id: 144d5650-9632-4af3-b64e-f6e81503a621
TQID: 'https://experienceleague.adobe.com/z1xVr4EklA-E-ftQfChptYCaC0zYrdY0Ykr-cDI8sM8'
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
source-wordcount: '952'
ht-degree: 9%
---
# 管理目標對應 {#target-mappings}

>[!CONTEXTUALHELP]
>id="acw_targetmapping_list"
>title="目標對應 "
>abstract="目標對應"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用將通訊通道連結至收件者資料的目標對應、檢查現有的對應，以及建立新的對應，以便您可以鎖定符合您需求的母體。

>[!ENDSHADEBOX]

## 關於目標對應 {#about}

每個通訊通道都會使用預設的目標對應來定位其收件者。 例如，根據預設，電子郵件和簡訊傳遞範本的目標為&#x200B;**[!UICONTROL 收件者]**。 因此，它們的目標對應使用&#x200B;**nms:recipient**&#x200B;資料表的欄位。 對於推播通知，預設的目標對應是連結到收件者資料表的&#x200B;**訂閱者應用程式(nms:appSubscriptionRcp)**。

目標對應可從&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 目標對應]**&#x200B;功能表存取。 您可以從此畫面存取每個目標對應的詳細資訊，或建立新的目標對應以符合您的需求。

![目標對應清單畫面顯示可用的對應](assets/target-mappings-list.png)

如需Adobe Campaign隨附的內建目標對應詳細資訊，請參閱[Campaign v8使用者端主控台檔案](https://experienceleague.adobe.com/docs/campaign/campaign-v8/audience/add-profiles/target-mappings.html?lang=zh-Hant){target="_blank"}。

## 建立目標對應 {#create-mapping}

>[!CONTEXTUALHELP]
>id="acw_targetmapping_properties"
>title="目標對應屬性"
>abstract="您可以利用「**[!UICONTROL 屬性]**」區段定義目標對應的一般設定以及目標群體。"

>[!CONTEXTUALHELP]
>id="acw_targetmapping_mapping"
>title="目標對應對應"
>abstract="您可以利用「**[!UICONTROL 對應]**」區段來確認目標對應的結構描述中有哪些屬性可在各個傳遞位址欄位中使用。"

>[!CONTEXTUALHELP]
>id="acw_targetmapping_denylist"
>title="目標對應封鎖清單"
>abstract="目標對應封鎖清單"

>[!CONTEXTUALHELP]
>id="acw_targetmapping_storage"
>title="目標對應儲存"
>abstract="您可以利用「**[!UICONTROL 儲存]**」區段來確認記錄必須儲存在什麼地方。"

若要建立新的目標對應，請存取&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 目標對應]**&#x200B;功能表。 按一下&#x200B;**[!UICONTROL 建立對應]**&#x200B;按鈕，然後遵循以下各節中詳述的步驟。

1. 在&#x200B;**[!UICONTROL 屬性]**&#x200B;區段中，輸入目標對應的&#x200B;**[!UICONTROL 標籤]**。

1. 展開&#x200B;**[!UICONTROL 其他選項]**&#x200B;區段以定義進階設定，例如目標對應的內部名稱、儲存資料夾和說明。

1. 如果您要定位行動應用程式收件者，請啟用行動應用程式的&#x200B;**[!UICONTROL 目標對應]**&#x200B;選項。

   ![顯示母體選項的目標對應屬性畫面](assets/target-mappings-properties0.png)

   然後，您可以：

   * 將現有訂閱者應用程式的&#x200B;**[!UICONTROL 結構描述]**&#x200B;欄位保留空白。 Adobe Campaign會根據收件者範本，自動產生您所需的儲存空間結構。 您可以使用&#x200B;**[!UICONTROL 指定其他欄位]**，將自訂欄位新增至產生的結構描述。
   * Select現有的訂閱者應用程式結構描述。 在此情況下，**[!UICONTROL 指定其他欄位]**&#x200B;已停用，因為結構描述已存在，且&#x200B;**[!UICONTROL 篩選維度]**&#x200B;和&#x200B;**[!UICONTROL 目標維度]**&#x200B;欄位會根據選取的結構描述自動填入。

   行動目標對應一律會使用專屬的儲存空間結構，並將排除記錄檔分開儲存。 以下&#x200B;**[!UICONTROL 儲存體]**&#x200B;區段中說明的&#x200B;**[!UICONTROL 排除專案]**&#x200B;選項不適用於行動目標對應。

   >[!NOTE]
   >
   >結構描述尾碼不能包含空格。

1. Select目標母體。 您可以：

   * **[!UICONTROL 直接使用目標維度]**：從可用維度清單直接Select要定位的維度。
   * **[!UICONTROL 使用連結的資料]**：從目標維度（例如訂閱）開始，然後切換到您要鎖定的目標維度（例如收件者）。

   ![顯示母體選項的目標對應屬性畫面](assets/target-mappings-properties.png)

1. 如果選取的維度尚未由現有目標對應使用，則需要建立儲存記錄的結構描述。 **[!UICONTROL 儲存體]**&#x200B;區段中提供其他選項。 展開下列區段以取得詳細資訊。

   +++新目標維度的儲存選項

   1. **[!UICONTROL 名稱空間]**：識別將用於建立記錄的名稱空間。
   1. **[!UICONTROL 擴充功能結構描述的尾碼]**：提供新結構描述的尾碼。

      在下列範例中，broadlog名稱將是「cusbroadlogSupplier」。

      ![新目標維度的儲存選項範例](assets/target-mappings-new.png)

   1. **[!UICONTROL 傳遞記錄]**：啟用此區段中的選項，以區段代碼欄位或包含傳遞IP位址的欄位來擴充傳送記錄。 例如，將工作流程期間計算的區段代碼儲存到傳送記錄檔中，以便稍後調整目標。 這允許使用此特定區段代碼來定位設定檔。

   1. **[!UICONTROL 排除專案]**：指定如何儲存排除專案記錄檔。

   1. **[!UICONTROL 追蹤記錄]**：啟用&#x200B;**[!UICONTROL 產生追蹤的結構描述]**&#x200B;選項，以產生追蹤記錄的儲存結構描述。

   +++

1. 使用&#x200B;**[!UICONTROL 對應]**&#x200B;區段來識別目標對應結構描述中要用於每個傳遞位址列位的屬性。 對於每個欄位，選取要對應的所需屬性。 您也可以建立運算式來識別欄位。 例如，將下層函式套用至地址屬性。

   ![顯示傳遞位址列位屬性選擇的對應區段](assets/target-mappings-mapping.png)

1. 當目標對應準備就緒時，請按一下&#x200B;**[!UICONTROL 建立]**&#x200B;按鈕。 系統會自動建立記錄檔的目標對應和所有相關的結構描述。

建立目標對應後，畫面上會顯示兩個額外的區段：

* **[!UICONTROL 加入封鎖清單]**：此區段可讓您識別目標對應結構描述中要用於封鎖清單的屬性。

  ![顯示屬性選取範圍的封鎖清單區段](assets/target-mappings-denylisting.png)

* **[!UICONTROL 儲存體]**：此區段可讓您識別要用來儲存記錄檔的資料表。

  ![儲存區段，顯示記錄檔的資料表選項](assets/target-mappings-storage.png)

  * **[!UICONTROL 訊息結構描述]**：識別要用來儲存傳送記錄檔的結構描述。
  * **[!UICONTROL 已排除的郵件]**：指定如何管理傳遞和排除記錄儲存體。

    * **[!UICONTROL 將排除專案和訊息儲存在相同資料表中]**
    * **[!UICONTROL 僅儲存郵件]**：不儲存排除專案。
    * **[!UICONTROL 將排除專案和訊息儲存在不同的資料表]**： Select結構描述，用來在&#x200B;**[!UICONTROL 拒絕結構描述]**&#x200B;欄位中儲存排除記錄檔。

  * **[!UICONTROL 追蹤記錄]**：選擇儲存追蹤記錄和預設流量來源的位置。
  * **[!UICONTROL 其他欄位]**：指定要儲存在傳送記錄檔中的其他欄位清單。 這些欄位可永久儲存目標個別成員（例如`recipient/@firstName`）的資訊，或儲存工作流程期間計算的其他資料（例如`[targetData/@offeCode]`）。

    若要這麼做，請選取&#x200B;**[!UICONTROL 新增欄位]**。 識別要儲存在&#x200B;**[!UICONTROL Source]**&#x200B;欄位中的資訊，以及要用於傳送記錄檔的屬性，以將此資訊儲存在&#x200B;**[!UICONTROL 目的地]**&#x200B;欄位中。

    ![其他欄位區段，顯示儲存額外資料的選項](assets/target-mappings-additional.png){width="50%" zoomable="yes"}