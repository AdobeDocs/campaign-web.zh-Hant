---
audience: end-user
title: 管理訂閱者
description: 瞭解如何在Adobe Campaign Web中管理服務並交付給訂閱者
exl-id: cf72d27e-365c-4edc-b661-a67c148f0eeb
TQID: 'https://experienceleague.adobe.com/4-ZuptAIqEcFECF-a-ocCGG8kImzn-OHp34UnSToF9c'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 0%
---
# 管理訂閱者 {#manage-subscribers}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何新增設定檔到現有的訂閱服務並傳送確認訊息，然後手動或自動移除訂閱者，以便您可以保持訂閱者清單的正確性。

>[!ENDSHADEBOX]

[建立服務](manage-services.md#create-service)之後，您可以新增訂閱者、取消訂閱收件者，以及傳送訊息給該服務的訂閱者。

此頁面詳細說明了訂閱者管理。 若要瞭解如何傳送訊息給訂閱者，請參閱[本節](../msg/send-to-subscribers.md)。

## 新增訂閱者至您的服務 {#add-subscribers}

若要手動新增訂閱者，請遵循下列步驟。

1. 從&#x200B;**[!UICONTROL 訂閱服務]**&#x200B;清單Select現有的服務。

1. 移至&#x200B;**[!UICONTROL 訂閱者]**&#x200B;標籤，然後按一下&#x200B;**[!UICONTROL 新增訂閱者]**。

   ![熒幕擷圖顯示[訂閱服務]介面中的[訂閱者]索引標籤。](assets/service-subscribers-tab.png){zoomable="yes"}

1. Select您要從清單新增的設定檔，然後按一下&#x200B;**[!UICONTROL 確認]**。

   ![熒幕擷圖顯示新增訂閱者的設定檔選取介面。](assets/service-subscribers-select-profiles.png){zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL 傳送]**<!--if you click cancel, does it mean that no message is sent but recipients are still subscribed, or they are not subscribed? it's 2 different actions in the console)-->，讓選取的收件者接收您在[建立服務](manage-services.md#create-service)時所定義的訂閱[確認訊息](manage-services.md#create-confirmation-message)。

   ![熒幕擷圖顯示新增訂閱者的確認訊息介面。](assets/service-subscribers-confirmation-msg.png){zoomable="yes"}

   >[!NOTE]
   >
   >如果您選取&#x200B;**[!UICONTROL 取消]**，將不會傳送確認訊息給選取的設定檔，但是它們已訂閱。

新增的設定檔會顯示在&#x200B;**[!UICONTROL 訂閱者]**&#x200B;索引標籤中。 他們現在已訂閱您的服務。

## 從您的服務移除訂閱者 {#remove-subscribers}

### 手動取消訂閱設定檔 {#manual-unsubscription}

一旦您[新增訂閱者](#add-subscribers)至您的服務後，您可以手動取消訂閱每個訂閱者。 請遵循下列步驟。

1. 從&#x200B;**[!UICONTROL 訂閱服務]**&#x200B;清單Select現有的服務。

1. 按一下所要收件者名稱旁的三點圖示，然後選取&#x200B;**[!UICONTROL 刪除]**。

   ![熒幕擷圖顯示取消訂閱設定檔的刪除選項。](assets/service-subscribers-delete.png){zoomable="yes"}

1. 確認刪除。

1. 按一下&#x200B;**[!UICONTROL 傳送]**，讓選取的收件者收到您在[建立服務](manage-services.md#create-service)時所定義的取消訂閱[確認訊息](manage-services.md#create-confirmation-message)。

   ![熒幕擷圖顯示取消訂閱設定檔的確認訊息介面。](assets/service-subscribers-delete-confirmation.png){zoomable="yes"}

收件者已從&#x200B;**[!UICONTROL 訂閱者]**&#x200B;索引標籤中移除，且不再訂閱您的服務。

### 自動取消訂閱收件者 {#automatic-unsubscription}

訂閱服務的持續時間有限。 當有效期到期時，設定檔會自動取消訂閱。

[建立服務](manage-services.md#create-service)時指定此期間。 從&#x200B;**[!UICONTROL 其他選項]**，停用&#x200B;**[!UICONTROL 無限有效期間]**&#x200B;選項，並定義服務的有效期間。

![顯示訂閱服務有效期間設定的熒幕擷圖。](assets/service-create-validity-period.png){zoomable="yes"}

指定的期間過期後，所有訂閱者都會自動取消訂閱該服務。