---
title: 控制資料的動作
description: 瞭解如何限制自訂結構描述記錄的建立、編輯和刪除動作。
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '460'
ht-degree: 11%
---
# 控制資料的動作 {#action-data}

>[!CONTEXTUALHELP]
>id="acw_schema_action_data"
>title="動作資料"
>abstract="設定可用於結構描述詳細資訊和清單畫面的動作。 啟用「**[!UICONTROL 唯讀]**」，將詳細資訊畫面設定為唯讀，並移除清單中的各項動作。 啟用「**[!UICONTROL 不允許刪除]**」，從詳細資訊和清單畫面中移除刪除動作。"

>[!BEGINSHADEBOX]

**在此頁面：**&#x200B;瞭解如何透過啟用[!UICONTROL 唯讀]、不允許刪除或複製，以及在清單和詳細資訊畫面中檢查結果，以限制對自訂結構描述記錄的動作，以便您可以控制哪些使用者可以變更。

>[!ENDSHADEBOX]

**[!UICONTROL 動作資料]**&#x200B;區段可讓您限制自訂結構描述記錄上的可用動作，無論個別資料夾上設定的[安全性規則](../get-started/work-with-folders.md)為何。 此限制會套用到每個資料夾的結構層級，適用於每個使用者，包括管理員。

>[!NOTE]
>
>本節僅適用於自訂結構描述。

如需有關熒幕定義畫面以及如何存取畫面的詳細資訊，請參閱[存取畫面定義](schemas-browse-access.md#screen-def)區段。

若要設定動作資料，請遵循下列步驟：

1. 瀏覽至&#x200B;**[!UICONTROL 結構描述]**&#x200B;功能表，並使用篩選器找到可編輯的結構描述。

1. Select清單中的結構描述名稱以開啟它，然後按一下結構描述詳細資料檢視中的&#x200B;**[!UICONTROL 畫面版本]**&#x200B;按鈕以存取畫面定義。

1. 向下捲動至熒幕定義底部的&#x200B;**[!UICONTROL 動作資料]**&#x200B;區段。

   畫面定義中的![動作資料區段](assets/schemas-action-data1.png)

1. Select一或多個可用選項：

   * **[!UICONTROL 唯讀]**：所有使用者的詳細資訊畫面會變成唯讀。 清單中沒有可用的建立、複製、更新或刪除動作，而且詳細資訊畫面中會隱藏刪除和複製動作。 選取此選項類似於設定檢視：使用者仍然可以開啟記錄並重複使用記錄，例如在定位傳送時，但無法修改記錄。

   * **[!UICONTROL 不允許刪除]**：刪除動作會從詳細資訊畫面和清單中移除，並位於每個資料夾中。 其他動作（例如建立、複製和更新）仍可使用。

   * **[!UICONTROL 不允許重複]**：重複動作會從詳細資訊畫面和清單中移除，並位於每個資料夾中。 其他動作（例如建立、刪除和更新）仍可使用。

     >[!NOTE]
     >
     >啟用&#x200B;**[!UICONTROL 唯讀]**&#x200B;也會自動涵蓋刪除和複製，因此在選取&#x200B;**[!UICONTROL 唯讀]**&#x200B;時，**[!UICONTROL 不允許刪除]**&#x200B;和&#x200B;**[!UICONTROL 不允許複製]**&#x200B;選項會停用。

1. 按一下「**[!UICONTROL 儲存]**」。

1. 瀏覽至此結構描述的記錄清單以檢查結果。

   在此範例中，**[!UICONTROL 唯讀]**&#x200B;已啟用：清單不再顯示重複和刪除動作。

   ![清單熒幕上的唯讀轉譯](assets/schemas-action-data2.png)

1. 開啟記錄以檢查詳細資訊畫面。 其欄位會顯示而不允許任何版本。

   ![詳細資訊熒幕上的唯讀轉譯](assets/schemas-action-data3.png)
