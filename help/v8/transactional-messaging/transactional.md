---
audience: end-user
title: 交易型訊息傳遞功能
description: 關於Adobe Campaign Web的交易式訊息傳送
exl-id: 90830dca-acff-4aa3-a88b-1005e349cf52
TQID: 'https://experienceleague.adobe.com/7PS3KXngsimgWdtbGMNbW6SR2XGB-hYYjkletiJR0nM'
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
source-wordcount: '294'
ht-degree: 11%
---
# 關於交易型傳訊 {#transactional-messaging}

>[!CONTEXTUALHELP]
>id="acw_transacmessages"
>title="交易型訊息傳遞功能"
>abstract="交易型傳訊是 Adobe Campaign 中專門用來處理觸發訊息的模組。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用資訊系統中的事件來觸發個人化訊息，以及在何處尋找異動訊息清單、範本和執行歷程記錄，以便傳送通知，例如訂單確認。

>[!ENDSHADEBOX]

<!--
>[!CONTEXTUALHELP]
>id="acw_transacmessages_exclusionlogs"
>title="Transactional messaging exclusion logs"
>abstract="Transactional messaging exclusion logs" 
-->

交易型傳訊是 Adobe Campaign 中專門用來處理觸發訊息的模組。 這些訊息會自動產生，以回應來自資訊系統的事件。 此類事件的常見範例包括按一下按鈕或連結、放棄購買、要求產品可用性警示、建立或修改帳戶。

交易式訊息用於傳送：

* 重要通知，例如訂單確認或密碼重設
* 即時回應客戶動作，例如建立帳戶或完成購買
* 對客戶互動至關重要的非促銷內容。

異動訊息模組可與您的資訊系統緊密整合。 事件（例如客戶動作）會推送至Adobe Campaign，以傳送相對應的個人化訊息。 這些訊息可透過各種通道（例如電子郵件、簡訊或推播通知）個別或批次傳送。

您可以在&#x200B;**[!UICONTROL 觸發訊息]**&#x200B;區段中找到&#x200B;**[!UICONTROL 交易式訊息]**&#x200B;模組。

![顯示觸發訊息及其狀態的異動訊息介面](assets/transactional.png){zoomable="yes"}

**[!UICONTROL 異動訊息]**&#x200B;頁面中有三個索引標籤：

* **[!UICONTROL 瀏覽]**，您會看到含有其狀態之交易式訊息清單，
* **[!UICONTROL 範本]**，您可在此尋找及建立異動訊息範本，
* **[!UICONTROL 歷程記錄]**，其中包含所有已執行之交易式訊息的詳細資料。

在本檔案中瞭解如何：

* [在範本的協助下建立異動訊息](create-transactional.md)，並學習所需的設定，
* [驗證交易式訊息的內容](validate-transactional.md)並模擬個人化，
* [監視您的異動訊息](monitor-transactional.md)。