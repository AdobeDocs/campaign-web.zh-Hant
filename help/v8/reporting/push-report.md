---
audience: end-user
title: 推播傳遞報告
description: 瞭解如何存取及使用推播傳遞報告
exl-id: 4187b553-8de7-40f4-8f30-f62e43323862
TQID: 'https://experienceleague.adobe.com/guXWmt9-cw6X5O897TQ9iZR4e7QccWG9iI-OK6XEIDQ'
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
source-wordcount: '611'
ht-degree: 37%
---
# 推播傳遞報告 {#push-report}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sending_push"
>title="報告傳送"
>abstract="報告中的「**傳送**」標籤可讓您深入了解訪客與您傳遞的互動，以及他們可能遇到的任何潛在錯誤。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何讀取推播傳遞概述量度、分析目標母體以及解譯整體統計資料，以便您可以追蹤個別傳遞的成功通知、錯誤和隔離。

>[!ENDSHADEBOX]

**推播傳遞報告**&#x200B;提供推播通道的完整概觀，提供廣泛的深入分析和特定資料。 它提供關於每個傳送的效能、有效性和結果的全面資訊。

## 推播摘要 {#push-summary}

### 傳遞概觀 {#push-delivery-overview}

>[!CONTEXTUALHELP]
>id="acw_push_report_overview"
>title="推播傳遞概觀"
>abstract="**推播傳遞概觀**&#x200B;呈現推播傳遞的全面概觀，提供廣泛的深入洞察和特定資料。 它提供有關傳遞的績效、成效和結果的全面資訊。"

**[!UICONTROL 傳遞總覽]**&#x200B;報告提供關鍵績效指標(KPI)，可提供訪客如何與您的推送訊息互動的詳細資訊。

![此熒幕擷圖顯示傳遞概述報告，該報告提供有關訪客參與推播訊息的KPI。](assets/reporting_push_3.png){zoomable="yes"}

+++進一步瞭解推播傳送報告量度。

* **[!UICONTROL 已傳送總計]**：傳遞準備期間處理的訊息總數。
* **[!UICONTROL 已傳遞]**：與已傳送訊息總數相關的成功傳送訊息數。
* **[!UICONTROL 點按]**：與推送訊息互動的收件者總數。
* **[!UICONTROL 錯誤]**：傳遞期間發生的錯誤總數，無法傳送給設定檔。

+++

### 目標群體 {#push-delivery-targeted-population}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_targeted_population"
>title="推播目標群體"
>abstract="**目標群體**&#x200B;圖表和資料表顯示與您的推播傳訊對象相關的資料：要傳遞的訊息和排除項目。"

**目標母體**&#x200B;圖表和表格會顯示與您的對象相關的資料：要傳送的訊息和排除專案。 量度詳情如下。

![此熒幕擷圖顯示目標母體圖形和表格，其中顯示要傳送和排除的訊息相關資料。](assets/reporting_push_4.png){zoomable="yes"}

+++進一步瞭解推播傳送報告量度。

* **[!UICONTROL 要傳遞]**：傳遞準備期間處理的訊息總數。
* **[!UICONTROL 排除專案]**：已從分析中排除的設定檔數目。

+++

### 整體統計資料 {#push-delivery-overall}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_overall_stats"
>title="推播整體統計資料"
>abstract="**整體統計資料**&#x200B;報告顯示已傳送的推播通知的資料：成功、錯誤和隔離。"

**整體統計資料**&#x200B;報告會顯示已傳送推播通知的資料：成功、錯誤和隔離。 量度詳情如下。

![此熒幕擷圖顯示整體統計報告，其中顯示已傳送推播通知的成功、錯誤和隔離的相關資料。](assets/reporting_push_5.png){zoomable="yes"}

+++進一步瞭解推播傳送報告量度。

* **[!UICONTROL 成功]**：已成功處理的訊息數。
* **[!UICONTROL 錯誤]**：傳遞期間發生的總錯誤數，無法將訊息傳送至特定設定檔。
* **[!UICONTROL 新隔離]**：已排除並新增至隔離的設定檔數目。

+++

### 排除 {#push-delivery-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_exclusions"
>title="推播排除"
>abstract="**「排除」**&#x200B;圖表和表格顯示多種原因，禁止從目標設定檔中排除的使用者設定檔接收訊息。"

**[!UICONTROL 「排除」]**&#x200B;圖表和表格顯示多種原因，禁止從目標設定檔中排除的使用者設定檔接收訊息。 排除規則在[Campaign v8 （主控台）檔案](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=zh-Hant#push-error-types){_blank}中有詳細說明。

![此熒幕擷圖顯示排除專案圖表和表格，這些圖表和表格會顯示排除的使用者設定檔無法接收訊息的原因。](assets/reporting_push_6.png){zoomable="yes"}

## 傳遞總處理能力 {#delivery-throughput}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_throughput_push"
>title="傳遞輸送量報告"
>abstract="傳遞輸送量報告提供有關特定期間內整個平台傳遞輸送量的詳細資訊。"

**傳遞輸送量**&#x200B;報告提供有關特定期間內整個平台傳遞輸送量的詳細資訊。 用於測量訊息傳遞速度的主要量度是每小時傳送的訊息數。

![此熒幕擷圖顯示傳遞輸送量報告，該報告提供指定時間範圍內平台訊息傳遞速度的詳細資料。](assets/reporting_push_2.png){zoomable="yes"}