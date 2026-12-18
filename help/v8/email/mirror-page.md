---
audience: end-user
title: 新增鏡像頁面連結
description: 了解如何新增和管理鏡像頁面連結
exl-id: 0c22357f-0465-4fdc-833e-5fda5805fe42
TQID: 'https://experienceleague.adobe.com/iigr3vwibRH-qRbWaTXszxTuJqgdFJG6QEC1T9Z487s'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '440'
ht-degree: 17%
---
# 鏡像頁面 {#mirror-page}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何插入內建連結來映象頁面個人化區塊，以新增電子郵件的線上版本，以及Adobe Campaign如何控制映象頁面的產生，讓收件者仍可在發生轉譯問題時檢視郵件。

>[!ENDSHADEBOX]

鏡像頁面是您電子郵件的線上版本。 在電子郵件行銷中，將連結新增至映象頁面是很好的做法。 例如，使用者在收件匣中檢視電子郵件時遇到轉譯問題或影像損毀時，可以存取該電子郵件的映象頁面。 也建議基於協助工具原因或鼓勵社交分享，提供線上版本。

Adobe Campaign產生的映象頁面包含所有個人化資料。

![電子郵件中的映象連結範例](assets/mirror-page-link.png){width="600"}

## 新增鏡像頁面連結 {#link-to-mirror-page}

在Adobe Campaign中，使用專用的&#x200B;**個人化區塊**，在電子郵件內容中插入映象頁面的連結。 內建的&#x200B;**鏡像頁面連結**&#x200B;個人化區塊會將以下程式碼插入電子郵件內容中：`<%@ include view='MirrorPage' %>`。

若要在電子郵件中新增映象頁面的連結，請執行下列步驟：

1. Select元素（文字或影像），然後按一下內容工具列中的「插入連結&#x200B;]**」。**[!UICONTROL 

   ![顯示[插入連結]選項的內容工具列](assets/message-tracking-mirror-page.png){zoomable="yes"}

1. 選取「**[!UICONTROL 新增個人化]**」圖示，以存取個人化選單。

   Adobe Campaign中的![Personalization功能表](assets/message-tracking-mirror-page_2.png){zoomable="yes"}

1. 從&#x200B;**[!UICONTROL 片段]**&#x200B;功能表選取&#x200B;**[!UICONTROL 映象頁面URL]**，然後按一下&#x200B;**[!UICONTROL 新增]**。 [瞭解如何使用運算式片段](../content/use-expression-fragments.md)

   ![片段功能表中的映象頁面URL選項](assets/message-tracking-mirror-page_3.png){zoomable="yes"}

鏡像頁面會自動建立。

傳送電子郵件時，按一下映象頁面連結的收件者會看到其預設網頁瀏覽器中顯示的電子郵件內容。

依預設，映象頁面的保留期間為&#x200B;**60天**。 在此期間後，將無法再使用映象頁面。

>[!CAUTION]
>
>* 映象頁面連結會自動產生，且無法編輯。 這些檔案包含轉譯原始電子郵件所需的所有加密個人化資料。 使用具有大型值的個人化屬性可能會產生過長的映象頁面URL，使得連結無法在URL長度上限的網頁瀏覽器中運作。
>
>* 在傳送給測試設定檔的校樣中，指向映象頁面的連結未啟用。 它只會在最終訊息中處於活動狀態。

## 鏡像頁面產生 {#mirror-page-generation}

根據預設，如果電子郵件內容不是空的，且包含映象頁面的連結（也稱為映象連結），Adobe Campaign會自動產生映象頁面。

透過傳遞屬性中可用的選項，控制電子郵件映象頁面的產生模式。 [了解更多](../advanced-settings/delivery-settings.md#mirror)