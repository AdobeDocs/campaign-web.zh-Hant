---
title: 管理外部帳戶
description: 瞭解如何設定外部帳戶
exl-id: 99648377-112b-428a-8faf-5268d730f19a
TQID: 'https://experienceleague.adobe.com/ZkfG6g4YYAkefJI1Pi7xsdulm1zS1BFJdXBTS37x2T8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '249'
ht-degree: 4%
---
# Adobe解決方案整合外部帳戶 {#integration-external-account}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何定義IMS連線設定、使用者端憑證和組織詳細資訊，以設定Adobe Experience Cloud外部帳戶，讓您能夠使用Adobe ID連線至Adobe Campaign主控台。

>[!ENDSHADEBOX]

根據您選取的Adobe解決方案整合外部帳戶型別，請依照下列步驟設定連線和帳戶設定，以與Adobe服務順暢整合。

## Adobe Experience Cloud

若要使用Adobe ID連線至Adobe Campaign主控台，您必須設定Adobe Experience Cloud (MAC)外部帳戶。

![顯示Adobe Experience Cloud MAC外部帳戶設定欄位的熒幕擷圖。](assets/external-MAC.png)

若要設定&#x200B;**[!UICONTROL Adobe Experience Cloud]**&#x200B;外部帳戶，請填寫下列欄位：

* **[!UICONTROL IMS伺服器]**

  IMS伺服器的URL。 確定中繼和生產執行個體都指向相同的IMS生產端點。

* **[!UICONTROL IMS範圍]**

  此處定義的範圍必須是IMS布建的範圍的子集。

* **[!UICONTROL IMS使用者端識別碼]**

  IMS使用者端的ID。

* **[!UICONTROL IMS使用者端密碼]**

  您的IMS使用者端密碼的認證。

* **[!UICONTROL 回呼伺服器]**

  存取Adobe Campaign執行個體的URL。

* **[!UICONTROL IMS組織ID]**

  您組織的ID。 若要尋找您的組織識別碼，請參閱[此頁面](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=zh-Hant){target=_blank}。

* **[!UICONTROL 關聯遮罩]**

  語法可讓Enterprise Dashboard中的設定名稱與Adobe Campaign中的群組同步。

* **[!UICONTROL 伺服器]**

  Adobe Experience Cloud執行個體的URL。

* **[!UICONTROL 租使用者]**

  您的Adobe Experience Cloud租使用者的名稱。
