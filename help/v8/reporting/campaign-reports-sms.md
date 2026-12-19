---
audience: end-user
title: 簡訊頻道的行銷活動報告
description: 瞭解簡訊頻道的行銷活動報告
exl-id: 0df9b999-84c8-4e42-b5da-857b2ef0dd75
TQID: 'https://experienceleague.adobe.com/k-EClMV8DYeD3QZU3zb6fZU4eSy4qyDuw0XtGNMXHLo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '564'
ht-degree: 22%
---
# 簡訊頻道的行銷活動報告 {#campaign-reports-sms-channel}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何透過傳遞摘要量度、初始目標對象統計資料和執行統計資料來分析SMS行銷活動績效，以追蹤要傳遞的訊息、成功的傳遞、錯誤和新隔離。

>[!ENDSHADEBOX]

每個行銷活動報告都會分成不同的Widget，詳細說明行銷活動的成功和錯誤。 SMS頻道的報表和量度詳情如下。 在[此頁面](campaign-reports.md)瞭解如何存取您的行銷活動報告。

## 傳遞摘要 {#delivery-summary-sms}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_sms_deliveries_overview"
>title="傳遞概觀"
>abstract="**傳遞概觀**&#x200B;報告可提供關鍵績效指標 (KPI)，其中包含訪客參與 SMS 傳遞的詳細資訊。"

**[!UICONTROL 傳遞概觀]**&#x200B;報告可提供關鍵績效指標 (KPI)，其中包含訪客參與 SMS 傳遞的詳細資訊。 量度詳情如下。

顯示SMS量度的![傳遞概述報告](assets/campaign_report_sms_1.png){zoomable="yes"}

+++進一步瞭解簡訊行銷活動報告量度。

* **[!UICONTROL 已傳送總計]**：傳遞準備期間處理的訊息總數。

* **[!UICONTROL 已傳遞]**：與已傳送訊息總數相關的成功傳送訊息數。

* **[!UICONTROL 錯誤]**：傳遞與自動傳回處理期間累積的錯誤總數，與已傳送的訊息總數相關。

* **[!UICONTROL 不同點按次數]**：在傳遞中至少點選一次的不同收件者總數。

+++

### 初始目標對象統計資料 {#delivery-summary-sms-initial-target}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_sms_target"
>title="初始目標對象統計資料"
>abstract="**初始目標客群統計資料**&#x200B;表格會顯示與您的收件者相關的資料。"

**[!UICONTROL 初始目標客群統計資料]**&#x200B;表格會顯示與您的收件者相關的資料。 量度詳情如下。

![顯示收件者資料的初始目標對象統計資料表](assets/campaign_report_sms_2.png){zoomable="yes"}

+++進一步瞭解簡訊行銷活動報告量度。

* **[!UICONTROL 初始對象]**：目標收件者的總數。

* **[!UICONTROL 要傳遞的訊息]**：傳遞準備後要傳遞的訊息總數。

* **[!UICONTROL 被規則拒絕]**：套用規則時，分析期間忽略的地址總數，例如地址遺失、被隔離或列入封鎖清單。

+++

### 執行統計資料 {#delivery-summary-sms-exec-stats}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_sms_exec_stats"
>title="執行統計資料"
>abstract="**執行統計資料**&#x200B;資料表詳細說明您的傳遞成功：要傳遞的訊息、成功、錯誤和新隔離。"

**[!UICONTROL 執行統計資料]**&#x200B;資料表詳細說明您的傳送是否成功。 量度詳情如下。

![顯示傳遞成功量度的執行統計資料表](assets/campaign_report_sms_3.png){zoomable="yes"}

+++進一步瞭解簡訊行銷活動報告量度。

* **[!UICONTROL 要傳遞的訊息]**：傳遞準備後要傳遞的訊息總數。

* **[!UICONTROL 成功]**：已成功處理的訊息數目，與要傳遞的訊息數目相關。

* **[!UICONTROL 錯誤]**：在傳遞與自動復原處理期間累積的錯誤總數，與要傳遞的訊息數目相關。

* **[!UICONTROL 新隔離]**：在傳送失敗（使用者不明、網域無效）之後被隔離的地址總數，與要傳送的訊息數目相關。

  SMS錯誤型別列在[Adobe Campaign v8 （使用者端主控台）檔案](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=zh-Hant#sms-quarantines){target="_blank"}中。

+++

### 產生的點按資料流 {#delivery-summary-sms-click-streams}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_sms_click_streams"
>title="產生的點按資料流"
>abstract="**產生的點按資料流**&#x200B;資料表顯示收件者如何與您的傳遞互動的相關可用資料。"

**[!UICONTROL 產生的點按資料流]**&#x200B;表格會顯示收件者與傳遞互動的相關資料。 量度詳情如下。

![已產生顯示收件者互動資料的點按資料流表格](assets/campaign_report_sms_4.png){zoomable="yes"}

+++進一步瞭解簡訊行銷活動報告量度。

* **[!UICONTROL 不同點按次數]**：在傳遞中至少點選一次的不同收件者總數。

* **[!UICONTROL 點按]**：傳遞中連結的點按總數。

* **[!UICONTROL 反應性]**：已點按傳遞的目標收件者數目與已開啟傳遞的目標收件者預估數目之間的比率。

+++
