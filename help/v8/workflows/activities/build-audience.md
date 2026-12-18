---
audience: end-user
title: 使用「建置客群」工作流程活動
description: 了解如何使用「建置客群」工作流程活動
exl-id: c07bb025-51b7-428e-ba00-cd552f0db9d4
TQID: https://experienceleague.adobe.com/6CerJ1hOBDDc3gAN-AQFuxkiBpbcxH-2YLPAXaBpanE
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '566'
ht-degree: 46%
---
# 建置客群 {#build-audience}

>[!CONTEXTUALHELP]
>id="acw_orchestration_build_audience"
>title="建置客群活動"
>abstract="「**建置客群**」活動可讓您定義會進入工作流程的客群。 在工作流程中傳送訊息時，訊息客群不會在管道活動中定義，而是在「**建置客群**」活動中定義。"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何定義與「建置」對象一起進入工作流程的母體、選擇現有對象或查詢式選擇，以及檢閱將對象與管道傳送結合以達成正確設定檔的範例。

>[!ENDSHADEBOX]

「**建置客群**」活動是一種「**目標定位**」活動。 此活動可讓您定義會進入工作流程的客群。 在工作流程中傳送訊息時，訊息客群不會在管道活動中定義，而是在「**建置客群**」活動中定義。

若要定義客群群體，您可以：

* 選取現有客群，在用戶端主控台中建立成清單。
* 選取 Adobe Experience Platform 客群。
* 定義並結合篩選條件，以使用查詢模型工具建立新對象。

>[!NOTE]
>
>使用「建立對象」活動無法鎖定從檔案載入的對象。 若要這麼做，您必須先使用&#x200B;**載入檔案**&#x200B;活動，然後再使用&#x200B;**調解**&#x200B;活動。 [了解更多](../../audience/about-recipients.md)

<!--
The **Build audience** activity can be placed at the beginning of the workflow or after any other activity. Any activity can be placed after the **Build audience**.
-->

## 設定建置客群活動 {#build-audience-configuration}

>[!CONTEXTUALHELP]
>id="acw_orchestration_build_audience_audienceselector"
>title="客群"
>abstract="選取您的客群，與您設計新傳遞時使用客群的方式相同。"

請按照以下步驟設定「**建置客群**」活動：

![顯示工作流程對象設定介面的熒幕擷圖。](../assets/workflow-audience.png)

1. 新增「**建置客群**」活動。
1. 定義標籤。
1. 定義客群類型：「**建立您自己的**」或是「**讀取客群**」。
1. 請依照下列標籤中詳述的步驟設定您的對象。

>[!BEGINTABS]

>[!TAB 建立您自己的（查詢）]

若要建立自己的查詢，請依照下列步驟進行：

1. 選取「**建立您自己的 (查詢)**」。
1. 選擇「**目標定位維度**」。 目標維度可讓您定義作業的目標母體，例如收件者、合約受益者、操作者或訂閱者。 依預設，目標是收件者維度。 [進一步瞭解目標維度](../../audience/targeting-dimensions.md#targeting)
1. 按一下目標維度旁的圖示，選擇&#x200B;**篩選維度**。 篩選維度可讓您參照相關條件，將篩選器套用至目標母體，而不變更主要目標維度。 [進一步瞭解目標維度](../../audience/targeting-dimensions.md#filtering)
1. 按一下&#x200B;**「繼續」**。
1. 使用查詢建模器來定義您的查詢，就像在設計新電子郵件時建立對象一樣。 [瞭解如何使用查詢模型工具](../../query/query-modeler-overview.md)
1. 使用&#x200B;**擴充資料**&#x200B;區段，以資料庫中的其他資訊（例如合約參考或電子報訂閱）來增強目標資料。 該資料會與工作流程&#x200B;**工作表格**&#x200B;中的對象一起儲存，並可供後續的活動使用。 您可以從外部資料庫新增單一擴充屬性、集合連結、運算式或欄位，並存取進階選項。 如需詳細步驟和範例，請參閱[新增擴充資料](enrichment.md#enrichment-add)和[使用外部資料庫資料擴充](enrichment.md#external-data)。

>[!TAB 讀取客群]

若要選取現有客群，請依照以下步驟進行：

1. 選取「**讀取客群**」。
1. 按一下&#x200B;**「繼續」**。
1. 選取您的客群，與您設計新傳遞時使用客群的方式相同。 請參閱本[章節](../../audience/add-audience.md)。

>[!ENDTABS]

## 範例 {#build-audience-examples}

以下範例是一個包含兩個「**建置客群**」活動的工作流程。 第一個目標是撲克玩家客群，然後是電子郵件傳遞。 第二個目標是 VIP 用戶端客群，然後是簡訊傳遞。

![熒幕擷圖顯示具有兩個以不同對象為目標的組建對象活動的範例工作流程。](../assets/workflow-audience-example.png)