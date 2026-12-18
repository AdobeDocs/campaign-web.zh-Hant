---
audience: end-user
title: 開始使用 LINE 訊息
description: 瞭解如何使用Adobe Campaign網頁使用者介面建立和傳送LINE訊息
feature: Line App
topic: Content Management
role: User
level: Beginner
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: d9d413df-4e9e-4906-bbbc-28c06c2ccf59
    internal-label: LINE App
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: f4a1136890e690d81132a520fa2cbd957109a225
workflow-type: tm+mt
source-wordcount: '213'
ht-degree: 35%
---
# 開始使用 LINE 訊息 {#get-started-line}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn1"
>title="LINE 管道"
>abstract="Adobe Campaign 現在支援 LINE 管道。 使用文字、影像或視訊內容，在獨立傳遞或工作流程中，連同您的其他管道，建立並傳送 LINE 訊息。"
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=zh-hant" text="請參閱發行說明"

LINE 是免費應用程式，可傳送即時訊息、進行語音與視訊通話，適用所有行動裝置與個人電腦。 您可以使用Adobe Campaign傳送LINE訊息。 在獨立傳遞或工作流程中，與其他管道搭配使用LINE。

![在行動裝置上接收的LINE訊息範例](assets/line-message.png)

* **[!UICONTROL 傳遞]**：從左側邊欄上的&#x200B;**[!UICONTROL 傳遞]**&#x200B;功能表，建立獨立的LINE傳遞，類似SMS或推播。 [了解更多資訊](send-line.md)。

* **[!UICONTROL 工作流程]**：在工作流程畫布中新增&#x200B;**[!UICONTROL LINE]**&#x200B;頻道活動、選擇傳遞範本，然後在傳遞控制面板中定義內容和設定。 在[本節](../workflows/activities/channels.md)中進一步瞭解管道活動。

  >[!NOTE]
  >
  >在摘要您&#x200B;**[!UICONTROL LINE]**&#x200B;頻道活動的&#x200B;**[!UICONTROL 建立對象]**&#x200B;活動中，將目標維度變更為&#x200B;**[!UICONTROL 訪客訂閱]**。 請確定您已啟用側面板中的&#x200B;**[!UICONTROL 顯示所有結構描述]**。 只有在設定此目標維度後，才能使用傳遞範本選取器。
