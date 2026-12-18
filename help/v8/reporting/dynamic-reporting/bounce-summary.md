---
title: 退回摘要
description: 使用彈回摘要現成可用報告，瞭解您傳送的行銷活動狀態及其可能遇到的錯誤。
audience: end-user
level: Intermediate
exl-id: b341edad-aa82-43d8-a5a1-b33a19973a1a
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 7%
---
# 退回摘要{#bounce-summary}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何尋找五個具有最多隔離的傳送、解譯退信原因，以及依收件者網域分析傳送問題，以便您調查已傳送行銷活動中的傳送錯誤。

>[!ENDSHADEBOX]

此報表詳細說明傳送期間遇到的整體硬式和軟式錯誤，以及自動處理退信。

![](assets/campaign_reports_bounces.png)

每個表格都由摘要數字和圖表表示。 您可以變更詳細資訊在其各自視覺效果設定中的顯示方式。

**失敗5重新分割**&#x200B;列出隔離數量最多的五個傳遞：

**退回原因**&#x200B;表格包含造成每個傳遞退回的錯誤型別的可用資料：

* **[!UICONTROL 使用者不明]**：傳送至無效電子郵件地址時產生的錯誤型別。
* **[!UICONTROL 無效的網域]**：傳送至網域錯誤或不再存在的電子郵件地址時，產生的錯誤型別。
* **[!UICONTROL 無法連線]**：在訊息傳遞字串中遇到的錯誤型別，例如暫時無法連線的網域。
* **[!UICONTROL 帳戶已停用]**：傳送至已不存在的電子郵件地址時，所產生的錯誤型別。
* **[!UICONTROL 信箱已滿]**：收件者的收件匣已滿時產生的錯誤型別。 在產生此錯誤之前，會嘗試五次傳遞訊息。
* **[!UICONTROL 未連線]**：收件者的行動電話已關機或傳送訊息時未連線至網路時產生的錯誤型別。

  >[!NOTE]
  >
  >這類錯誤只與行動裝置頻道上的傳遞有關。

* **[!UICONTROL 已拒絕]**：當網際網路服務提供者(ISP)拒絕位址時產生的錯誤型別。 例如，反垃圾郵件軟體已套用安全性規則時。

**網域重新分割**&#x200B;表格會顯示根據收件者網域進行傳遞時遇到的整體問題。
