---
title: 新增自訂篩選器
description: 瞭解如何在清單檢視的篩選器窗格中將自訂篩選器新增為快速存取欄位。
exl-id: 2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '483'
ht-degree: 3%
---
# 新增自訂篩選器 {#custom-filters}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在清單篩選器窗格中選取結構描述屬性作為快速存取欄位，以及限制連結型別自訂篩選器的值，讓使用者更快找到記錄。

>[!ENDSHADEBOX]

**[!UICONTROL 詳細目錄清單組態]** > **[!UICONTROL 自訂篩選器]**&#x200B;區段可讓您選擇哪些屬性會在結構描述清單檢視的[篩選器窗格](../query/filter.md)中，於&#x200B;**[!UICONTROL 進階篩選器]**&#x200B;規則產生器上方，顯示為快速存取欄位。

如需有關熒幕定義畫面以及如何存取畫面的詳細資訊，請參閱[存取畫面定義](schemas-browse-access.md#screen-def)區段。

## 新增自訂篩選器 {#add}

1. 瀏覽至&#x200B;**[!UICONTROL 結構描述]**&#x200B;功能表，並使用篩選器找到可編輯的結構描述。

1. Select清單中的結構描述名稱以開啟它，然後按一下結構描述詳細資料檢視中的&#x200B;**[!UICONTROL 畫面版本]**&#x200B;按鈕以存取畫面定義。

1. 移至&#x200B;**[!UICONTROL 詳細目錄清單組態]**&#x200B;區段，然後按一下&#x200B;**[!UICONTROL 自訂篩選器]**&#x200B;表格上方的省略符號圖示，然後選擇&#x200B;**[!UICONTROL Select屬性]**。

   ![自訂篩選器選擇](assets/schemas-custom-filters1.png)

1. Select一或多個屬性，然後確認。

   您可以選擇：

   * 結構描述的直接屬性，例如程式碼或類別。
   * 連結屬性，例如連結至產品的品牌。 在此情況下，篩選器會使用僅限於連結結構描述的搜尋選擇器。
   * 連結的子屬性，例如連結資料夾的全名或連結收件者的電子郵件。

   ![屬性選擇器顯示直接屬性和連結子屬性](assets/schemas-custom-filters2.png)

1. 按一下「**[!UICONTROL 儲存]**」。 您可以使用上下箭頭或拖曳自訂篩選器來重新排序自訂篩選器。 若要移除篩選器，請按一下其列中的省略符號圖示，然後選取&#x200B;**[!UICONTROL 刪除]**。

1. 瀏覽至此結構描述的記錄清單，並開啟篩選器窗格。 您選取的屬性會顯示為&#x200B;**[!UICONTROL 自訂篩選器]**，在&#x200B;**[!UICONTROL 進階篩選器]**&#x200B;規則產生器上方。

   ![篩選窗格中顯示的自訂篩選器](assets/schemas-custom-filters3.png)

   >[!NOTE]
   >
   >根據日期或日期和時間屬性的自訂篩選器會顯示為日期範圍選取器。

1. 在其中一個自訂篩選條件中輸入或選取值，以調整清單。

## 限制連結型別自訂篩選器的值 {#settings}

對於根據連結屬性的自訂篩選器，您可以限制選取器中可用的值。

>[!NOTE]
>
>以下說明的&#x200B;**[!UICONTROL 編輯]**&#x200B;選項僅適用於以連結屬性為基礎的自訂篩選器。 基於其他屬性型別的自訂篩選器只能重新排序或移除。

1. 在連結型別自訂篩選的列上，按一下省略符號圖示並選取&#x200B;**[!UICONTROL 編輯]**。

   ![連結型別自訂篩選器上的編輯選項](assets/schemas-custom-filters4.png)

1. 在&#x200B;**[!UICONTROL 篩選器設定]**&#x200B;索引標籤中，按一下&#x200B;**[!UICONTROL 編輯篩選器]**，然後使用查詢模型工具來定義條件，以限制選取器中可用的值。 例如，使用電子郵件通道將傳送篩選條件限製為傳送。

   ![連結設定對話方塊中的篩選設定索引標籤](assets/schemas-custom-filters5.png)

1. 確認您的變更。
