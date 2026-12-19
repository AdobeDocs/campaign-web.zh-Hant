---
audience: end-user
title: 直接郵件報表
description: 瞭解如何存取及使用直接郵件報告
exl-id: 268fe1e3-bd5c-40f1-8973-7671cd8c9960
TQID: 'https://experienceleague.adobe.com/1HplEC3KMsKLbAMeYgCLlFo5oIJI2gJUhksr2mmOv5o'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 18%
---
# 外部傳遞報告 {#direct-mail-report}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何讀取直接郵件傳遞概述量度、分析初始目標母體以及解譯傳遞統計資料，以便您瞭解外部傳遞的成功訊息和錯誤。

>[!ENDSHADEBOX]

**外部傳遞報告**&#x200B;提供您外部傳遞的特定全面見解和資料。 其中包含個別傳送的效能、成效和結果的詳細資訊，提供完整的概覽。

下列報表會在直接郵件的內容中說明。 此外，它也可用於客服中心和自訂外部管道。

## 傳遞摘要 {#delivery-summary-direct-mail}

### 傳遞概觀 {#delivery-overview-direct-mail}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_delivery_overview_direct_mail"
>title="傳遞概觀"
>abstract="**傳遞概觀**&#x200B;提供了關鍵績效指標 (KPI)，可讓您深入了解訪客與每次直接郵件傳遞的互動情況。 這些量度概述如下。"

**[!UICONTROL 傳遞總覽]**&#x200B;提供訪客與每個直接郵件傳遞互動的詳細深入分析，展示重要的關鍵績效量度(KPI)。 這些量度概述如下。

![傳遞總覽量度圖表，顯示直接郵件傳遞的關鍵績效指標。](assets/direct-overview.png){zoomable="yes"}{align="center"}

+++進一步瞭解傳遞概述量度。

* **[!UICONTROL 要傳遞的訊息]**：傳遞準備期間處理的訊息總數。
* **[!UICONTROL 目標]**：符合直接郵件訊息目標設定檔資格的使用者設定檔數目。
* **[!UICONTROL 排除]**：從目標設定檔中排除且不會接收直接郵件訊息的使用者設定檔數目。
+++

### 初始目標群體 {#direct-mail-delivery-targeted-population}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_initial_target_direct_mail"
>title="初始目標群體"
>abstract="**初始目標群體**&#x200B;圖表根據傳遞準備的結果顯示與收件者和訊息相關的資料。"

**[!UICONTROL 初始目標母體]**&#x200B;圖形會顯示與收件者相關的資料。 量度會在傳遞準備期間計算，並包含初始對象、要傳送的訊息數，以及排除的收件者數。

![顯示對象人數、要傳送的訊息和排除專案的初始目標母體圖表。](assets/direct-mail-delivery-targeted-population.png){zoomable="yes"}

將滑鼠移到圖表的一部分上以顯示確切的數字。

![具有暫留功能的初始目標母體圖形的詳細檢視。](assets/direct-mail-delivery-targeted-population_2.png){zoomable="yes"}

+++深入瞭解直接郵件傳遞報告度量。

* **[!UICONTROL 初始對象]**：目標收件者的總數。
* **[!UICONTROL 要傳遞]**：傳遞準備後要傳遞的訊息總數。
* **[!UICONTROL 排除]**：從目標母體排除的收件者總數。
+++

### 傳遞統計資料 {#direct-mail-delivery-stats}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_delivery_statistics_summary_direct_mail"
>title="傳遞統計資料"
>abstract="**傳遞統計資料**&#x200B;圖表詳細說明直接郵件傳遞成功以及發生的錯誤。"

**[!UICONTROL 傳遞統計資料]**&#x200B;圖表提供傳遞效能的概觀，提供測量成功與效率的詳細量度。

![顯示成功率、錯誤和隔離的傳遞統計資料圖表。](assets/direct-mail-delivery-stats.png){zoomable="yes"}

+++進一步瞭解直接郵件行銷活動報告度量。

* **[!UICONTROL 已傳送的郵件]**：準備傳遞後要傳遞的郵件總數。
* **[!UICONTROL 成功]**：已順利處理的訊息數目，與要傳遞的訊息數目比較。
* **[!UICONTROL 錯誤]**：傳送期間累積的錯誤總數，以及自動復原處理期間與要傳送的訊息數相較之下的累計錯誤數。
* **[!UICONTROL 新隔離]**：與要傳送的訊息數目相比，在傳送失敗後（例如，使用者不明、無效的網域）被隔離的地址總數。
+++

### 排除的原因 {#direct-mail-delivery-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_causes_exclusion_direct_mail"
>title="傳遞排除原因"
>abstract="**排除原因**&#x200B;圖表顯示傳遞準備期間被拒絕之郵件的分佈，依每個規則進行分類。"

**[!UICONTROL 排除原因]**&#x200B;圖表提供傳遞準備期間訊息拒絕原因的明細。 此劃分會依各種規則組織，提供造成訊息排除的因素詳細檢視。 排除規則在[Campaign v8 （主控台）檔案](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=zh-Hant#email-error-types){_blank}中有詳細說明。

![排除圖顯示依規則之拒絕訊息分佈的原因。](assets/direct-mail-delivery-exclusions.png){zoomable="yes"}{align="center" zoomable="yes"}

+++深入瞭解排除量度的原因。

* **[!UICONTROL 隔離中的地址]**：將地址置於隔離中時產生的錯誤型別。
* **[!UICONTROL 未指定地址]**：地址不存在時產生錯誤型別。
* **[!UICONTROL 品質不良的地址]**：當郵寄地址品質評等太低時產生的錯誤型別。
* **[!UICONTROL 已加入封鎖清單的地址]**：在傳遞期間將收件者加入封鎖清單時，會產生錯誤型別。
* **[!UICONTROL Double]**：收件者因非唯一索引鍵值而被排除時產生的錯誤型別。
* **[!UICONTROL 控制組]**：收件者的地址是控制組的一部分。
* **[!UICONTROL 目標大小受限]**：已達收件者的傳遞大小上限。
+++

### 排除 {#direct-mail-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_exclusions_direct_mail"
>title="排除"
>abstract="**[!UICONTROL 排除]**&#x200B;表格依規則顯示傳遞準備過程中被拒絕之郵件的詳細劃分。"

**[!UICONTROL 排除專案]**&#x200B;表格提供傳送準備期間遭拒絕之訊息的詳細劃分（依特定規則分類）。 此劃分清楚說明訊息排除的原因。

![排除資料表，顯示依規則拒絕訊息的詳細細目。](assets/direct-mail-exclusions.png){zoomable="yes"}{align="center" zoomable="yes"}

可用的量度與上述[排除原因](#direct-mail-delivery-exclusions)的量度相同。