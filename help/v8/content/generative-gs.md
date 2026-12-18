---
audience: end-user
title: 開始使用產生內容
description: 開始使用產生內容
exl-id: 0d00cb47-e740-407c-ac42-824f2fee44a6
TQID: 'https://experienceleague.adobe.com/jpw4u-Vy7M2Q9qRyQ2J3rJ-Mr8UKLUpxhw39tglbbNc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '968'
ht-degree: 21%
---
# 使用產生內容 {#generative-gs}

>[!CONTEXTUALHELP]
>id="acw_generation_settings"
>title="產生內容"
>abstract="在精心製作您的傳遞並進行個人化之後，使用 AI 來增強您的內容。 透過此功能，您只要描述想要產生的內容便可以進行微調，使個人化和內容改善的工作變得更簡單。"

>[!CONTEXTUALHELP]
>id="acw_generation_context"
>title="使用「在 Campaign 中產生內容」定義內容"
>abstract="若要將所選取的內容用作內容生成的輸入，請啟動「**使用目前的內容進行增強**」切換。 您也可以上傳您的品牌資產並用作內容來源。 如果您不使用所選取的內容，則必須上傳並選取品牌資產。"

>[!CONTEXTUALHELP]
>id="acw_emagica_generate"
>title="Adobe 生成式 AI 條款"
>abstract="若要存取此功能，您必須同意 Adobe Experience Cloud 生成式 AI 使用者準則。 檢查此功能的任何輸出以確保其準確性而且適合您的使用案例。"
>additional-url="https://www.adobe.com/tw/legal/licenses-terms/adobe-gen-ai-user-guidelines.html" text="Adobe 生成式 AI 使用者準則"

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何設定存取Adobe Campaign Web中「產生內容」所需的許可權、套用其護欄和限制，以及使用其功能，以便您可以快速以多種語言產生具影響力的內容。

>[!ENDSHADEBOX]

>[!INFO]
>
>透過[我們的即時功能預覽](https://experienceleague.adobe.com/zh-hant/apps/journey-optimizer/ai-assistant-content-accelerator)，親身體驗親身體驗各種功能，讓您親身體驗各項功能，全面瞭解各項功能。

隨著行銷產業變得更具競爭力，品牌們開始尋求有效率的方式，以迅速產生具影響力的內容。 在Adobe Campaign Web中產生內容（由Microsoft Azure OpenAI和Adobe Firefly提供技術支援）是Adobe的AI內容產生功能，可轉變行銷人員如何跨電子郵件、SMS和推播通知等管道建立專業且品牌一致的內容。 透過進階GenAI模型和對品牌指導方針的深入瞭解，「產生內容」會根據行銷目標自動產生個人化、吸引人且有效的內容，針對品牌概述的樣式、版面、色調等最佳化內容。

「產生內容」支援以多種語言產生&#x200B;**&#x200B;**，讓您能夠觸及並吸引不同的全球對象。 產生內容提供下列語言版本：

<table style="table-layout:fixed; margin-top: 0px; margin-bottom: 0px;">
  <tbody>
    <tr style="border: 0;background-color: #FFFFFF;">
      <td>
        <ul>
          <li>中文（香港）</li>
          <li>中文 (簡體)</li>
          <li>中文（台灣）</li>
          <li>荷蘭文</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>法文</li>
          <li>德文</li>
          <li>義大利文</li>
          <li>日文</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>挪威文</li>
          <li>葡萄牙文</li>
          <li>西班牙文</li>
          <li>瑞典文</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

「產生內容」可簡化跨管道（例如電子郵件、簡訊和推播通知）行銷活動的建立與執行，節省時間、改善效率，並取得更好的結果。

>[!IMPORTANT]
>
>* 使用此功能之前，請先檢閱相關的[護欄和限制](#generative-guardrails)。
>
>* 您必須先同意[使用者合約](https://www.adobe.com/tw/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html)，才能使用AI在Adobe Campaign網頁中產生內容。 如需詳細資訊，請聯絡您的 Adobe 代表。

## 存取權產生內容 {#generative-access}

產生電子郵件、推播通知、登陸頁面和簡訊的內容現在為「一般可用性(GA)」，可供所有使用者使用。 授予使用者存取權的必要許可權和步驟詳述如下。

+++ 瞭解如何指派內容產生相關許可權

1. **存取[Admin Console](https://adminconsole.adobe.com/)**，瀏覽至&#x200B;**產品**&#x200B;功能表，然後選取&#x200B;**Adobe Campaign Managed Cloud**。

1. 存取您要授與許可權的執行個體，然後按一下&#x200B;**新增設定檔**，以使用下列特定產品設定檔名稱建立新的產品設定檔：

   `Campaign - <instance-name> - AIAssistant`

1. 設定具有「產生內容」存取許可權的產品設定檔。

1. **新增使用者或使用者群組**。 選擇下列其中一個選項：
   * **新增個別使用者**：將必要的使用者直接新增至產品設定檔。
   * **新增使用者群組**：建立使用者群組，將使用者新增至該群組，然後將使用者群組新增至產品設定檔。

在[本節](../get-started/permissions.md)中瞭解如何定義Campaign中的許可權。

+++

## 護欄和限制 {#generative-guardrails}

以下列出使用AI在Adobe Campaign Web中產生內容以產生電子郵件的一般准則：

* 產生內容的品質很大程度上取決於您定義的行銷目標或提示。 使用定義明確的提示讓GenAI模型正確解譯。
* 上傳品牌資產以確保準確的On-Brand內容。 否則，內容會以公開可得的資訊為基礎。 上傳的內容格式如下：PDF、JPEG、PNG或ZIP檔案（具有支援的檔案格式）。
* 已上傳品牌資產的大小上限為50MB。 大型檔案或大量影像可能會增加處理時間。
* 使用[內建電子郵件範本](../content/create-email-templates.md)、品牌特定範本或自訂範本，以使用AI建立您的電子郵件內容。 建議使用最多8至10個影像的電子郵件範本。
* 選擇變體時，使用向上縮圖、向下縮圖或標幟圖示，報告任何有問題的輸出。
* 您使用「產生內容」時，必須遵守Adobe Experience Cloud Generative AI使用准則。 [了解更多資訊](https://www.adobe.com/tw/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html)。
* 作為Adobe承諾在媒體建立中使用創作AI工具時提高透明度的其中一環，Adobe在下載或匯出內容或專案（包含Firefly產生的資產）時套用Content Credentials。 [了解更多資訊](https://helpx.adobe.com/tw/firefly/using/content-credentials.html)。

下列限制適用於Adobe Campaign網頁版中的產生內容：

* 目前僅支援在Adobe Campaign網頁版中產生內容。 非英文輸入可能會產生不一致或錯誤的結果。 非英文回覆所引起的問題目前無法解決或改善。
* 僅適用於電子郵件、推播和簡訊頻道。
* GenAI內容不一定都是準確的。 分享您的意見回饋，讓工程師可以調整模型。
* 您可以上傳多個品牌資產，但只能針對特定世代使用一個品牌資產。
* 指向AI產生之影像的連結是暫時性的，無法用於向收件者提供影像。 當您儲存傳送時，產生的影像會儲存至您的Campaign執行個體，且連結會被取代。 傳送傳遞前請先儲存傳遞。

## 產生內容功能 {#generative-features}

<table style="table-layout:fixed"><tr style="border: 0;">
<td>
<a href="generative-full-content.md">
<img alt="[使用「產生內容」產生完整內容]" src="assets/do-not-localize/text-genai.jpeg">
</a>
<div>
產生內容時產生<a href="generative-full-content.md"><strong>完整內容</strong></a>
</div>
<p>
</td>
<td>
<a href="generative-text.md">
<img alt="[使用產生內容產生文字內容]" src="assets/do-not-localize/image-genai.jpeg">
</a>
<div>產生含產生內容的<a href="generative-text.md"><strong>文字</strong>
</div>
<p>
</td>
<td>
<a href="generative-image.md">
<img alt="[使用產生內容產生影像]" src="assets/do-not-localize/email-genai.jpeg">
</a>
<div>
產生含產生內容的<a href="generative-image.md"><strong>影像</strong></a>
</div>
<p></td>
</tr></table>