---
product: campaign
title: 存取傳遞內容
description: 瞭解如何在Campaign網頁中存取及管理您的傳遞
feature: Email, Push, SMS, Cross Channel Orchestration
role: User
level: Beginner
exl-id: 3afff35c-c15f-46f8-b791-9bad5e38ea44
TQID: 'https://experienceleague.adobe.com/P9OIAwfErA7-JDq-nlxKBelTAR0vn8QVVcghdIxyth4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: f4a1136890e690d81132a520fa2cbd957109a225
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 36%
---
# 存取傳遞內容 {#work-with-deliveries}

>[!CONTEXTUALHELP]
>id="acw_deliveries_list"
>title="傳遞"
>abstract="傳遞是指透過特定管道傳送給客群的通訊，例如電子郵件、簡訊或推播。 您可以在此畫面中編輯、複製和刪除現有的傳遞。 您也可以檢視已完成傳遞的報告。 按一下「**建立傳遞**」按鈕，即可新增傳遞。"

## 存取傳遞內容 {#access}

>[!CONTEXTUALHELP]
>id="acw_deliveries_additional_target"
>title="其他目標"
>abstract="這些規則只能在用戶端主控台變更。"

可從左側導覽的&#x200B;**[!UICONTROL 傳遞]**&#x200B;功能表存取傳遞。 從使用者端主控台或Web使用者介面建立的所有傳遞都會出現在此清單中。 您可以從此畫面監控所有現有傳送、複製或刪除傳送，或建立新傳送。

![介面中顯示的傳遞清單](assets/deliveries-list.png)

若要開啟傳遞，請從清單中按一下其名稱。 傳送隨即開啟，可讓您執行各種動作，例如編輯其引數、檢查其執行或使用專用報告監控其效能。

![傳遞詳細資訊畫面，顯示引數和報告](assets/delivery-details.png)

如果您開啟在使用者端主控台中建立的傳送，可能會針對對象顯示兩個新區段。 這些引數只能在主控台中修改。

* **[!UICONTROL 其他目標]**：表示已為此傳遞設定多個目標。

* **[!UICONTROL 其他校訂目標]**：表示已針對此傳遞中的校訂目標定義動態條件。

![有關其他目標組態的警告訊息](assets/target-warning-audience.png){zoomable="yes"}

## 複製傳遞 {#delivery-duplicate}

您可以從傳遞清單或傳遞儀表板建立現有傳遞的副本。

若要從傳遞清單複製傳遞，請依照以下步驟進行：

1. 按一下要複製的傳遞名稱右側的三個點按鈕。
1. 選取「**[!UICONTROL 複製]**」。
1. 確認複製。 新的傳送控制面板會在中央畫面中開啟。

若要從儀表板複製傳遞，請依照以下步驟進行：

1. 開啟傳遞，然後按一下畫面頂端的&#x200B;**[!UICONTROL ...更多]**&#x200B;按鈕。
1. 選取「**[!UICONTROL 複製]**」。
1. 確認複製。 新傳送會取代中央畫面中的目前傳送。

## 刪除傳遞 {#delivery-delete}

傳遞會從傳遞清單中刪除，無論是從左側邊欄中的主要傳遞專案還是從行銷活動的傳遞清單中刪除。

若要從傳遞清單刪除傳遞，請依照以下步驟進行：

1. 按一下要刪除之傳送名稱旁的右側的三個點按鈕。
1. 選取 **[!UICONTROL Delete]**。
1. 確認刪除。

![從傳遞清單介面刪除傳遞](assets/delete-delivery-from-list.png)

所有傳遞都可在這些清單中找到，但無法從那裡刪除在工作流程中建立的傳遞。 若要刪除在工作流程內容中建立的傳遞，請從工作流程中刪除傳遞活動。

若要從工作流程中刪除傳遞，請依照以下步驟進行：

1. Select傳遞活動。
1. 按一下右側面板上的&#x200B;**[!UICONTROL 刪除]**&#x200B;圖示。
1. 確認刪除。 如果傳送有子節點，請一併刪除或保留。

![在工作流程中刪除傳遞活動](assets/delete-delivery-from-wf.png)