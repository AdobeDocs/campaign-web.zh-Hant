---
title: 護欄和常見問答
description: 瞭解在Adobe Campaign中使用Adobe同事時可讓您控制的護欄、目前範圍和常見問題
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e0f68a8c-2c03-4305-bb89-19cd262f38c3
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: df4469c72d42165c5edc7cfe60d59a556322f2f4
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---
# 護欄和常見問答 {#coworker-guardrails}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解同事如何讓您掌控一切、目前支援哪些專案，並取得常見問題的解答。

>[!ENDSHADEBOX]

## 內建護欄 {#guardrails}

同事功能強大，您可以隨時掌控。

* **您核准每個變更：**&#x200B;寫入至Campaign的任何專案都會先要求您核准。
* **先預覽：**&#x200B;在真實之前會顯示草稿、模擬和資料庫預覽。
* **您的許可權適用：**&#x200B;您的Adobe登入與Campaign許可權決定允許的專案。
* **受保護的物件：**&#x200B;無法編輯內建範本和工作流程以及執行中的工作流程。 只能編輯草稿傳遞和已停止的工作流程。
* **沒有意外傳送：**&#x200B;同事可以準備傳遞，但無法傳送或排程傳遞。 傳送將保留在Campaign中。
* **安全編輯：**&#x200B;當您覆寫物件時，會保留備份，如果同時有其他人變更物件，則會拒絕編輯。
* **寫入前的驗證：**&#x200B;在儲存連結、參考、管道和結構描述定義之前，會先檢查這些連結、參考、管道和結構描述定義。
* **資料最小化：**&#x200B;記錄範例預設為關閉，因為記錄文字可以引用客戶資料。

## 目前範圍 {#scope}

**今日支援**

* 電子郵件、簡訊、iOS推播和Android推播傳遞。
* 行銷傳遞與範本。
* 您可以存取的任何Campaign執行個體。

**尚未支援，或依設計**

* 傳送和排程仍保留在Campaign中。
* 不支援直接郵件和社交頻道。
* 即將推出異動（訊息中心）訊息。
* 檢閱AI產生的草稿：複雜篩選器可能需要Campaign中的最終調整。

## 常見問答集 {#faq}

* **Co-worker支援哪些促銷活動版本？**

  同事技能與Adobe Campaign v8搭配使用。 不支援Campaign Classic v7和Campaign Standard。

* **同事可以傳送傳遞嗎？**

  沒有。 同事可以建立和準備傳遞，檢查目標定位和個人化，但傳送和排程仍保留在Campaign。

* **同事可以在未經我核准的情況下變更我的資料嗎？**

  沒有。 寫入Campaign的任何內容都會先要求您核准，而您的Campaign許可權會套用至每個動作。

* **我可以在哪裡找到Campaign技能和工具的完整清單？**

  檢視[同事聊天使用案例：行銷活動](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}。
