---
title: Campaign Web中的同事
description: 瞭解什麼是Adobe同事、它如何與Adobe Campaign Web搭配使用以及如何開始使用
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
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
source-wordcount: '444'
ht-degree: 1%
---
# Campaign Web中的同事 {#ai-features}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解什麼是Adobe Co-worker、它如何與Adobe Campaign搭配使用以及如何開始使用。 然後尋找開啟Co-worker的位置、您可以要求它做什麼、會提示從何開始，以及哪些護欄可讓您掌控局面。

>[!ENDSHADEBOX]

Adobe同事是Adobe的客戶體驗工作對話體驗。 在Campaign Web中，您會以日常語言描述您需要的內容，而Co-worker會尋找、建置、檢查及報告真正的Campaign物件，例如工作流程、傳送、報告和您的資料模型。 它會先要求您核准，然後再變更任何專案。

同事會透過Campaign MCP伺服器連線至您的Campaign執行個體，並一律使用您自己的Adobe登入和Campaign許可權。

## 快速導覽 {#quick-navigation}

使用這些群組連結來跳至您需要的主題：

* **對話式AI和同事：** [關於同事](#about-cx-coworker)，[其運作方式](#how-it-works)，[開始使用](#get-started)，[存取同事](coworker-access.md)
* **技能：** [您可以做什麼](coworker-what-you-can-do.md)，[建議的提示](coworker-what-you-can-do.md#suggested-prompts)，[範例：從想法到提供電子郵件](coworker-what-you-can-do.md#example)
* **控制與安全性：** [內建護欄](coworker-guardrails.md#guardrails)，[目前的範圍](coworker-guardrails.md#scope)
* **說明：** [常見問題](coworker-guardrails.md#faq)

## 關於同事 {#about-cx-coworker}

同事是Adobe的對話式體驗，可與您的業務應用程式整合，協助您更有效率地工作，自動化客戶體驗和跨Adobe應用程式的行銷工作流程。 您不必一次執行一個手動設定步驟，而是以自然語言描述業務目標，然後由同事計畫、執行及驗證工作。

在Co-worker檔案中瞭解更多：

* [開始使用同事聊天](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/ui-guide){target="_blank"} — 如何存取和瀏覽同事聊天，以及每個體驗都可在何處使用。
* [同事聊天使用案例](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} — 所有行銷活動技能、其背後的工具以及範例提示。

## 運作方式 {#how-it-works}

Campaign MCP伺服器會將AI助理（例如同事）直接連線至您的Adobe Campaign執行個體。

1. 您以日常語言提出問題或描述任務。
1. 同事會將要求傳送至Campaign MCP伺服器，以便將其轉換為安全的Campaign動作。
1. Campaign MCP伺服器會在您的Campaign執行個體上執行這些動作（工作流程、傳送、報告、資料模型），並將結果傳回給同事。

一切都可以在您自己的執行個體上執行。 每項動作都需透過您的Adobe登入和自己的Campaign許可權來執行，因此您只能看見並執行在Campaign中已允許看見和執行的動作。

## 開始使用 {#get-started}

1. **連線：**&#x200B;同事顯示您可以存取的Campaign執行個體。
1. **探索：**&#x200B;開始提出以下問題：正在執行什麼、失敗了什麼、它如何執行？
1. **建置：**&#x200B;草稿工作流程和傳遞，並核准每個變更。
