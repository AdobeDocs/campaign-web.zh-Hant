---
audience: end-user
title: 使用重複資料刪除工作流程活動
description: 瞭解如何使用重複資料刪除工作流程活動
exl-id: 8efdc140-6cae-430d-b585-ff581993ff60
TQID: 'https://experienceleague.adobe.com/gpvGRMzvpKR3yi3yUiUe9NJPt-FR2FO-qzbhFsBd6ms'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '869'
ht-degree: 34%
---
# 重複資料刪除 {#deduplication}

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_fields"
>title="用於識別重複項目的欄位"
>abstract="在&#x200B;**用於識別重複項目的欄位**&#x200B;區段，按一下「**新增屬性**」按鈕，指定其相同數值可用來識別重複項目的欄位，例如電子郵件地址、名字和姓氏。 欄位的順序會指定要先處理的項目。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication"
>title="重複資料刪除活動"
>abstract="**重複資料刪除**&#x200B;活動會刪除傳入活動結果中的重複項目。 其主要在目標選擇活動之後，以及使用目標資料的活動之前使用。 當存在多個傳入轉變時，請使用「**要連接的集合**」區段來選擇要連接到該活動的轉變。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_sets"
>title="要加入的集合"
>abstract="勾選您要連接的先前活動，作為&#x200B;**重複資料刪除**&#x200B;活動的傳入轉變。 所選活動接著會連接到&#x200B;**重複資料刪除**。 若有多個傳入轉變可以連接到該活動時，才會顯示此區段。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_complement"
>title="產生補集"
>abstract="您可以使用因重複而被排除的剩餘群體產生額外的傳出轉變。 為此，請開啟「**產生補集**」選項。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_settings"
>title="重複資料刪除 - 重複設定"
>abstract="若要刪除傳入資料中的重複項目，請在以下欄位中定義重複資料刪除方法。 預設只會保留一筆記錄。 根據運算式或屬性選取重複資料刪除模式。 預設情況下會隨機選取要避免重複的記錄。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用重複資料刪除從傳入母體中移除重複記錄、設定如何識別和保留重複專案，以及將排除的設定檔保留在可重複使用的對象中，如範例所示。

>[!ENDSHADEBOX]

**重複資料刪除**&#x200B;活動是&#x200B;**鎖定目標**&#x200B;活動。 此活動會刪除入站活動結果中的重複專案，例如收件者清單中的重複設定檔。 **重複資料刪除**&#x200B;活動通常用於目標定位活動之後，以及使用目標定位資料的活動之前。

活動支援多個入站轉變。 當有多個入站轉變可用時，請使用活動屬性中的&#x200B;**要聯結的集合**&#x200B;區段，以選取要連線到活動的轉變。 然後，選取的轉變會連結至工作流程畫布中的&#x200B;**重複資料刪除**。

## 設定重複資料刪除活動 {#deduplication-configuration}

請依照下列步驟設定&#x200B;**重複資料刪除**&#x200B;活動：

![工作流程重複資料刪除組態程式](../assets/workflow-deduplication.png)

1. 將&#x200B;**重複資料刪除**&#x200B;活動新增至工作流程。

1. 在&#x200B;**要加入**&#x200B;的集合區段中，檢查您先前要連線的活動，作為&#x200B;**重複資料刪除**&#x200B;活動的入站轉變。 接著選取的活動會連結至工作流程畫布中的&#x200B;**重複資料刪除**。 使用&#x200B;**主要集**&#x200B;欄位來定義參考入站轉變。 來自其他集的記錄會與主要集進行比對，以識別重複專案。

   >[!NOTE]
   >
   >只有在有多個入站轉變可用時，才會顯示此區段。

1. 在&#x200B;**用於識別重複項目的欄位**&#x200B;區段，按一下「**新增屬性**」按鈕，指定其相同數值可用來識別重複項目的欄位，例如電子郵件地址、名字和姓氏。 欄位的順序會指定要先處理的項目。 [瞭解如何選取屬性並將其新增至我的最愛](../../get-started/attributes.md)。

1. 在&#x200B;**重複資料刪除設定**&#x200B;區段中，選取要保留的不重複&#x200B;**重複專案數目**。 此欄位的預設值為 1。 值0會保留所有重複專案。

   例如，如果記錄A和B被視為記錄Y的重複專案，而記錄C被視為記錄Z的重複專案：

   * 如果該欄位的值為 1：僅保留 Y 和 Z 記錄。
   * 如果該欄位的值為 0：會保留所有記錄。
   * 如果欄位的值為2：會保留記錄C和Z，並保留A、B和Y中的兩條記錄，這是偶然的或取決於選取的重複資料刪除方法。

1. Select要使用的&#x200B;**重複資料刪除方法**：

   * **[!UICONTROL 隨機選取]**：隨機選取要保留在重複專案外的記錄。
   * **[!UICONTROL 使用運算式]**：保留指定運算式具有最小值或最大值的記錄。 輸入&#x200B;**[!UICONTROL 運算式]**，然後選擇&#x200B;**[!UICONTROL 排序]**&#x200B;順序： **[!UICONTROL 遞增（最小值優先）]**&#x200B;或&#x200B;**[!UICONTROL 遞減（最大值優先）]**。
   * **[!UICONTROL 非空白值]**：保留運算式不是空白的記錄。
   * **[!UICONTROL 依照值清單]**：比對屬性或運算式的一或多個值來定義記錄優先順序。 按一下&#x200B;**[!UICONTROL 新增屬性]**&#x200B;以新增屬性。 針對每個屬性：

     * 在&#x200B;**[!UICONTROL 屬性]**&#x200B;欄位中，選取屬性或建立運算式。
     * 按一下&#x200B;**[!UICONTROL 新增值]**&#x200B;以建立要優先處理的排序值清單。
     * 使用&#x200B;**[!UICONTROL 其他值的排序]**&#x200B;下拉式清單，選擇如何排序不在清單中的值，例如&#x200B;**[!UICONTROL Indifferent (random)]**。

     定義數個屬性時，會依序使用第一個屬性作為主要排序標準，而下列屬性會作為中斷連結。

1. 核取&#x200B;**產生補充**&#x200B;選項，以利用剩餘母體。 補充包含所有重複專案。 然後，會將額外的轉變新增至活動。

## 範例 {#deduplication-example}

在下列範例中，使用重複資料刪除活動，在傳送傳遞之前從目標中排除重複專案。 識別的重複設定檔會新增到專用受眾，必要時可重複使用。 選擇&#x200B;**電子郵件**&#x200B;地址以識別重複專案。 保留1個專案，並選取&#x200B;**隨機**&#x200B;重複資料刪除方法。

![工作流程中的重複資料刪除活動範例](../assets/workflow-deduplication-example.png)