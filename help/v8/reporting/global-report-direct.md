---
audience: end-user
title: 直接郵件通道的全域報告
description: 深入瞭解直接郵件通道的全域報告
exl-id: a42536fe-375b-4169-8775-d47ed26692f8
TQID: 'https://experienceleague.adobe.com/KiKxS4DGB1G8je5lqmO8DGePSzSGXzqfaW--g7GLIII'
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
source-wordcount: '694'
ht-degree: 25%
---
# 直接郵件通道的全域報告 {#global-report-direct}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何讀取通道層級的直接郵件傳遞量度、分析目標對象資料以及解譯傳遞統計資料，以便您瞭解整個Campaign執行個體的成功傳遞和錯誤。

>[!ENDSHADEBOX]

直接郵件全域報表為使用者提供管道層級的流量和參與量度的完整總覽。

瀏覽至&#x200B;**[!UICONTROL 報表]**&#x200B;區段內的&#x200B;**[!UICONTROL 報表]**&#x200B;功能表。 您可以根據報表日期、資料夾或規則來篩選資料。 [了解更多](global-reports.md)

## 傳遞摘要 {#delivery-summary-direct}

### 傳遞概觀 {#delivery-overview-direct}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_delivery_overview_direct_mail"
>title="傳遞概觀"
>abstract="**傳遞概觀**&#x200B;提供了關鍵績效指標 (KPI)，可讓您深入了解訪客與每次直接郵件傳遞的互動情況。 這些量度概述如下。"

**[!UICONTROL 傳遞總覽]**&#x200B;提供關鍵效能量度(KPI)，提供深入分析訪客與每個直接郵件傳遞的互動。 這些量度概述如下。

![此影像顯示直接郵件傳遞的傳遞概述量度。](assets/global_report_direct_mail_delivery_overview.png){zoomable="yes"}{align="center"}

+++進一步瞭解傳遞概述量度。

* **[!UICONTROL 要傳遞的訊息]**：傳遞準備期間處理的訊息總數。

* **[!UICONTROL 已傳遞]**：與已傳送訊息總數相關的成功傳送訊息數。

* **[!UICONTROL 錯誤]**：傳遞與自動傳回處理期間累積的錯誤總數，與已傳送的訊息總數相關。

* **[!UICONTROL 取消訂閱]**：點按取消訂閱連結的收件者人數。

+++

### 目標對象 {#delivery-summary-direct-initial-target}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_target_audience_direct_mail_graph"
>title="目標對象"
>abstract="收件者資料和訊息資訊顯示在&#x200B;**目標對象**&#x200B;圖表中，反映了傳遞準備分析。"

>[!CONTEXTUALHELP]
>id="acw_global_reporting_target_audience_direct_mail_table"
>title="目標對象"
>abstract="**目標對象**&#x200B;表格根據傳遞準備程序的結果提供了收件者和對應訊息的詳細劃分。"

**[!UICONTROL 目標對象]**&#x200B;的表格和圖表會展示與收件者相關的資料，其詳細量度如下。

![此影像顯示直接郵件傳遞的目標對象量度。](assets/global_report_direct_mail_targeted_audience.png){zoomable="yes"}{align="center"}

+++深入瞭解鎖定目標對象量度。

* **[!UICONTROL 目標對象]**：目標收件者總數。

* **[!UICONTROL 要傳遞的訊息]**：傳遞準備後要傳遞的訊息總數。

* **[!UICONTROL 排除]**：套用規則時，如位址遺失、被隔離或加入封鎖清單時，分析期間忽略的位址總數。

+++

### 傳遞統計資料 {#delivery-summary-direct-exec-stats}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_delivery_statistics_summary_direct_mail_graph"
>title="傳遞統計資料"
>abstract="**傳遞統計資料**&#x200B;圖表可讓您深入了解直接郵件傳遞的有效性，包括成功傳遞和任何發生的錯誤。"

>[!CONTEXTUALHELP]
>id="acw_global_reporting_delivery_statistics_summary_direct_mail_table"
>title="傳遞統計資料"
>abstract="**傳遞統計資料**&#x200B;表格詳細說明直接郵件傳遞成功以及發生的錯誤。"

**[!UICONTROL 傳遞統計資料]**&#x200B;圖表和表格提供每個直接郵件傳遞成功的明細，明細量度概述如下。

+++進一步瞭解傳遞統計量度。

* **[!UICONTROL 要傳遞的訊息]**：傳遞準備後要傳遞的訊息總數。

* **[!UICONTROL 成功]**：已成功處理的訊息數目，與要傳遞的訊息數目相關。

* **[!UICONTROL 錯誤/退信]**：傳遞和自動復原處理期間累積的錯誤總數，與要傳遞的訊息數目相關。

* **[!UICONTROL 新隔離]**：與要傳送的訊息數目相關的傳送失敗後（例如，使用者不明、無效的網域）被隔離的地址總數。

+++

### 排除的原因 {#causes-exclusion}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_exclusions_direct_mail_table"
>title="排除"
>abstract="**排除原因**&#x200B;表格依規則顯示傳遞準備過程中被拒絕之郵件的詳細劃分。"

>[!CONTEXTUALHELP]
>id="acw_global_reporting_causes_exclusion_direct_mail_graph"
>title="排除的原因"
>abstract="**排除原因**&#x200B;圖表顯示傳遞準備期間被拒絕之郵件的分佈，依每個規則進行分類。"

![此影像顯示直接郵件傳遞排除量度的原因。](assets/global_report_direct_mail_exclusions.png){zoomable="yes"}{align="center"}

排除專案圖表和表格說明了從目標設定檔排除的使用者設定檔無法接收訊息的原因。

+++深入瞭解排除量度的原因。

* **[!UICONTROL 隔離中的地址]**：將地址置於隔離中時產生的錯誤型別。

* **[!UICONTROL 未指定地址]**：傳送傳遞時產生錯誤型別，指出地址不存在。

* **[!UICONTROL 品質不良的地址]**：當郵寄地址品質評等太低時，會產生錯誤型別。

* **[!UICONTROL 已加入封鎖清單的地址]**：執行傳遞時，收件者已加入封鎖清單時產生錯誤型別。

* **[!UICONTROL Double]**：收件者因索引鍵值不唯一而被排除時產生的錯誤型別。

* **[!UICONTROL 控制組]**：收件者的地址是控制組的一部分。

* **[!UICONTROL 目標大小受限]**：已達收件者的傳遞大小上限。

+++
