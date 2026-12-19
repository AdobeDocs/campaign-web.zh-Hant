---
audience: end-user
title: 直接郵件頻道的行銷活動報告
description: 瞭解直接郵件頻道的行銷活動報告
exl-id: 7817d4c5-1f97-4b17-8a5f-f1a5b8701fe9
TQID: 'https://experienceleague.adobe.com/QKxR-bOuqjwx6Rmn0ncEESNE-A1-1yH2bDFPhzfDPXE'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '609'
ht-degree: 18%
---
# 外部傳遞管道的行銷活動報告 {#campaign-reports-direct-mail}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何透過傳遞總覽量度、初始對象統計資料和執行結果來分析直接郵件行銷活動績效，以及如何在客服中心和自訂外部管道中重複使用相同的報告。

>[!ENDSHADEBOX]

每個行銷活動報告都會分成不同的Widget，詳細說明行銷活動的成功和錯誤。 對於外部傳遞管道，報表和量度詳情如下。 在[此頁面](campaign-reports.md)中瞭解如何存取您的行銷活動報告。

下列報表會在直接郵件的內容中說明。 此外，它也可用於客服中心和自訂外部管道。

## 傳遞摘要 {#delivery-summary-direct}

### 傳遞概觀 {#delivery-overview-direct}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_delivery_overview_direct_mail"
>title="傳遞概觀"
>abstract="**傳遞概觀**&#x200B;提供了關鍵績效指標 (KPI)，可讓您深入了解訪客與每次直接郵件傳遞的互動情況。 這些量度概述如下。"

**[!UICONTROL 傳遞總覽]**&#x200B;提供關鍵效能量度(KPI)，提供深入分析訪客與每個直接郵件傳遞的互動。 這些量度概述如下。

![直接郵件行銷活動傳遞量度概觀](assets/direct-mail-campaign-overview.png){zoomable="yes"}{align="center"}

+++進一步瞭解傳遞概述量度。

* **[!UICONTROL 要傳遞的訊息]**：傳遞準備期間處理的訊息總數。

* **[!UICONTROL 已傳遞]**：與已傳送訊息總數相關的成功傳送訊息數。

* **[!UICONTROL 錯誤]**：傳遞與自動傳回處理期間累積的錯誤總數，與已傳送的訊息總數相關。

* **[!UICONTROL 點按總數]**：在傳遞中至少點按一次的不同收件者總數。

+++

### 初始目標對象統計資料 {#delivery-summary-direct-initial-target}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_target_audience_direct_mail"
>title="初始目標對象統計資料"
>abstract="收件者資料和訊息資訊顯示在&#x200B;**初始目標對象統計資料**&#x200B;表格中，反映了傳遞準備分析。"

**[!UICONTROL 初始目標對象統計資料]**&#x200B;表格會顯示與收件者相關的資料。 量度會在傳遞準備期間計算，並顯示初始對象、要傳送的訊息數，以及排除的收件者數。

![直接郵件行銷活動的初始目標對象統計資料](assets/direct-mail-campaign-target-audience.png){zoomable="yes"}

+++進一步瞭解初始目標對象統計量度。

* **[!UICONTROL 初始對象]**：目標收件者的總數。

* **[!UICONTROL 要傳遞的訊息]**：傳遞準備後要傳遞的訊息總數。

* **[!UICONTROL 被規則拒絕]**：在套用規則時，分析期間忽略的地址總數，例如遺失的地址、隔離的地址或封鎖清單上的地址。

+++

### 執行統計資料 {#delivery-summary-direct-exec-stats}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_execution_statistics_direct_mail"
>title="傳遞統計資料"
>abstract="**執行統計資料**&#x200B;表格詳細說明直接郵件傳遞成功以及發生的錯誤。"

![直接郵件行銷活動的執行統計資料](assets/direct-mail-campaign-exec.png)

**[!UICONTROL 執行統計資料]**&#x200B;表格提供每個直接郵件傳送成功的明細，其詳細度量如下所述。

+++進一步瞭解傳遞統計量度。

* **[!UICONTROL 要傳遞的訊息]**：傳遞準備後要傳遞的訊息總數。

* **[!UICONTROL 成功]**：已成功處理的訊息數目，與要傳遞的訊息數目相關。

* **[!UICONTROL 錯誤]**：在傳遞和自動復原處理期間累積的錯誤總數，與要傳遞的訊息數目相關。

* **[!UICONTROL 新隔離]**：與要傳送的訊息數目相關的傳送失敗後（例如，使用者不明、無效的網域）被隔離的地址總數。

+++

### 產生的點按資料流 {#click-streams}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_clicks_direct_mail"
>title="產生的點按資料流"
>abstract="**產生的點按資料流**&#x200B;資料表顯示收件者如何與您的傳遞互動的相關可用資料。"

![直接郵件行銷活動的點按資料流資料](assets/direct-mail-campaign-clicks.png){zoomable="yes"}{align="center"}

**產生的點按資料流**&#x200B;表格說明了無法從目標設定檔排除的使用者設定檔接收訊息的原因。

+++深入瞭解產生的點選串流測量結果。

* **[!UICONTROL 不重複點按]**：在傳遞中至少點選一次的不同收件者總數。

* **[!UICONTROL 點按總數]**：傳遞中連結的點按總數。

* **[!UICONTROL 反應性]**：點選傳遞的目標收件者數目與開啟傳遞的目標收件者預估數目之間的比率。

+++
