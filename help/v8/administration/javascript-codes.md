---
title: 使用 JavaScript 程式碼
description: 瞭解如何使用JavaScript程式碼。
exl-id: 4f3b7fce-0373-4db1-8239-64b1bda0f14c
TQID: 'https://experienceleague.adobe.com/MEB6-W3pMbt97vozcG7sKjyFLHzLqTs3D0B9JjU44hw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '570'
ht-degree: 12%
---
# 使用 JavaScript 程式碼 {#javascript-codes}

>[!CONTEXTUALHELP]
>id="acw_javascript_codes_list"
>title="JavaScript 程式碼"
>abstract="JavaScript 程式碼是可以在不同工作流程之間重複使用的函式，與程式庫類似。 您可以從這個清單中建立、修改、複製或刪除 JavaScript 程式碼。"

>[!CONTEXTUALHELP]
>id="acw_javascript_codes_create"
>title="建立 JavaScript 程式碼"
>abstract="定義 JavaScript 程式碼的命名空間、名稱和標籤，然後使用可用於條件判斷和日期格式化的預先定義函式編寫其內容。 命名空間和名稱在建立完成後即無法修改。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用JavaScript程式碼作為可重複使用的函式、建立具有名稱空間和內容的程式碼，以及在工作流程中載入程式庫和參考函式，以便您可以跨工作流程重複使用邏輯。

>[!ENDSHADEBOX]

## 關於JavaScript程式碼 {#about}

JavaScript程式碼可讓您建立可重複使用的函式，這些函式可用於多個工作流程，類似程式庫。 這些函式儲存在左側導覽窗格中的&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL JavaScript程式碼]**&#x200B;功能表中。

![JavaScript程式碼清單介面顯示可用的選項](assets/javascript-list.png)

從JavaScript程式碼清單中，您可以：

* **複製或刪除代碼**：按一下省略符號按鈕，然後選取所要的動作。
* **修改程式碼**：按一下程式碼名稱以開啟其屬性、進行變更並儲存。
* **建立新的JavaScript代碼**：按一下&#x200B;**[!UICONTROL 建立JavaScript代碼]**&#x200B;按鈕。

>[!NOTE]
>
>雖然JavaScript程式碼功能表位置在Adobe Campaign主控台和網頁使用者介面之間有所差異，但清單仍相同，而且運作方式與映象類似。

## 建立JavaScript程式碼 {#create}

若要建立JavaScript程式碼，請依照下列步驟進行：

1. 導覽至&#x200B;**[!UICONTROL JavaScript程式碼]**&#x200B;功能表，然後按一下&#x200B;**[!UICONTROL 建立JavaScript程式碼]**&#x200B;按鈕。

1. 定義程式碼的屬性：

   * **[!UICONTROL 名稱空間]**：指定與自訂資源相關的名稱空間。 預設的名稱空間為「cus」，但可能會依您的實施而有所不同。
   * **[!UICONTROL 名稱]**：用來參考代碼的唯一識別碼。
   * **[!UICONTROL 標籤]**： JavaScript程式碼清單中顯示的描述性標籤。

   ![JavaScript程式碼建立介面顯示名稱空間、名稱和標籤欄位](assets/javascript-create.png)

   >[!NOTE]
   >
   >建立後，**[!UICONTROL 名稱空間]**&#x200B;和&#x200B;**[!UICONTROL 名稱]**&#x200B;欄位就無法修改。 若要進行變更，請復製程式碼並視需要更新。
   >
   >在Campaign主控台中，JavaScript程式碼名稱會顯示為這兩個欄位的串連。

1. 按一下&#x200B;**[!UICONTROL 建立代碼]**&#x200B;按鈕以定義JavaScript代碼。 左窗格提供兩個功能表，可讓您使用與條件和日期格式相關的預先定義函式。

   ![JavaScript程式碼編輯器介面顯示預先定義的函式](assets/javascript-code.png)

1. 按一下&#x200B;**[!UICONTROL 確認]**&#x200B;以儲存您的程式碼。

1. 當您的JavaScript程式碼準備就緒時，請按一下&#x200B;**[!UICONTROL 建立]**。 JavaScript程式碼現在可在所有工作流程中使用。

## 從工作流程使用JavaScript程式碼 {#workflow}

### 載入JavaScript程式碼程式庫 {#library}

您可以在工作流程中參考JavaScript程式碼，以避免重寫重複工作的程式碼。 若要使用這些程式碼，請在工作流程的初始化指令碼中載入對應的程式庫。 這可讓您載入包含您想在工作流程中使用的函式的所有程式庫一次。

若要載入程式庫，請執行下列步驟：

1. 開啟工作流程，然後按一下&#x200B;**[!UICONTROL 設定]**&#x200B;按鈕。
1. 瀏覽至&#x200B;**[!UICONTROL 初始化指令碼]**&#x200B;區段，然後按一下&#x200B;**[!UICONTROL 建立程式碼]**。

   ![工作流程初始化指令碼介面顯示程式碼建立選項](assets/javascript-initialization.png)

1. 在程式碼中使用下列語法載入程式庫：

   ```
   loadLibrary("/<namespace>/<name>")
   ```

   * 以JavaScript程式碼建立期間指定的名稱空間取代`<namespace>`。
   * 以JavaScript程式碼名稱取代`<name>`。

1. 按一下&#x200B;**[!UICONTROL 確認]**，然後儲存設定。

### 工作流程中的參考函式 {#reference}

載入JavaScript程式庫後，您可以直接在工作流程中參考JavaScript程式碼中定義的函式，通常使用&#x200B;**[!UICONTROL JavaScript程式碼]**&#x200B;活動。

![顯示JavaScript函式使用方式的工作流程介面](assets/javascript-function.png)