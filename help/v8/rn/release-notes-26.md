---
title: Campaign v8 Web 使用者介面先前發行說明
description: 2026 Campaign Web 使用者介面版本
exl-id: 40735c57-94ae-4646-8c3d-68197569fbd4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '2286'
ht-degree: 98%
---
# 2026 年發行說明 {#2026-release}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用2026 Adobe Campaign網頁使用者介面更新，從核准工作流程活動、開啟追蹤控制項和專用程式清單檢視開始，以從每個版本受益。

>[!ENDSHADEBOX]

此頁面列出了 **2026 年版本**&#x200B;的所有變更和改進。 最新的發行說明請前往[此頁面](release-notes.md)查閱。

## 2026月 8 月版本 {#26-8-release}

_2026 年 8 月 18 日_

### 新功能 {#26-8-features}

<table>
<thead>
<tr>
<th><strong>核准工作流程活動</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p><strong>核准</strong>工作流程活動 (先前僅在用戶端主控台中提供) 現在已於 Campaign Web 使用者介面中推出。 將任務指派給群組或個別操作者，自訂通知標題和訊息，並定義可能的答案 (例如「是／否」) 作為輸出分支。</p>
<p>如需詳細資訊，請參閱<a href="../workflows/activities/approval.md">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

### 功能改進 {#26-8-improvements}

* **開啟追蹤**：您現在可以直接從 Campaign Web 使用者介面啟用或停用開啟追蹤。 這有助於您遵循資料保護法規。 [深入了解](../advanced-settings/delivery-settings.md#tracking-tab)
* **方案清單檢視**：方案現在會以專屬檢視列出，與行銷活動、即時傳遞和工作流程類似。 您可以從此檢視中瀏覽現有計畫並建立新方案。 [深入了解](../administration/plans-programs.md#create-program)
* **自訂結構描述設定**：在&#x200B;**動作資料**&#x200B;區段中，您現在可以禁止對自訂結構描述記錄執行&#x200B;**複製**&#x200B;動作。 [深入了解](../administration/schemas-action-data.md#action-data)
* **自訂篩選器**：在結構描述編輯器中，您現在可以使用新的&#x200B;**連結設定**&#x200B;對話方塊，限制連結類型自訂篩選器選擇器中可用的值。 [深入了解](../administration/schemas-custom-filters.md#settings)
* **結構描述驗證**：您現在可以直接從結構描述編輯器，使用新的&#x200B;**檢查**&#x200B;按鈕來驗證結構描述的結構。 [深入了解](../administration/schemas-create-publish.md#create-new)
* **資料夾安全性**：資料夾上可用的動作現在會一致地受操作員的權限控制，符合使用者端主控台的行為。 [了解更多資訊](../get-started/work-with-folders.md#about-folders)。
  <!--* **Workflow and delivery templates (only msf???)**: When creating a new workflow or delivery, you must now explicitly select a template. A default template is no longer applied automatically.-->

## 2026 年 7 月版 {#26-7-release}

_2026 年 7 月 28 日_

### 新功能 {#26-7-features}

<table>
<thead>
<tr>
<th><strong>產品建議管理</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>您現在可以直接從 Campaign Web 使用者介面端到端管理產品建議。 設定產品建議環境和產品建議空間，建立您的產品建議目錄和類別，建立具備資格規則和優先權重的產品建議，然後核准並部署，以便在您的即時傳遞中使用。 進階設定仍保留在用戶端主控台中。</p>
<p>如需詳細資訊，請參閱<a href="../offers/gs-offer-management.md">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>品牌設定</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>技術管理員現在可以直接從 Campaign Web 使用者介面建立和設定品牌，無需使用用戶端主控台。 所有品牌設定 (包括身分、子網域和通訊協定、電子郵件標頭參數，以及 URL 追蹤參數) 現在均可於 Web UI 中使用。</p>
<p>如需詳細資訊，請參閱<a href="../administration/branding/branding-configure.md">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>電子郵件設計工具中的公用資源</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>在電子郵件中新增影像時，您現在可以選取<strong>公用資源</strong>。 這讓您可以選擇 Adobe Campaign 執行個體上已有的影像，例如先前在電子郵件設計工具中匯入的檔案，或從用戶端主控台上傳的公用資源。</p>
<p>如需詳細資訊，請參閱<a href="../email/content-components.md#image">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>資料載入 (RDBMS) 工作流程活動</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>現在 Campaign Web 使用者介面中已提供<strong>資料載入 (RDBMS)</strong>活動。 使用此活動可將資料直接從外部關聯式資料庫載入到您的工作流程中。 所擷取的資料可在整個工作流程中使用，並可用於目標市場選擇、擴充或進一步資料處理。</p>
<p>如需詳細資訊，請參閱<a href="../workflows/activities/data-loading-rdbms.md">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>動態 JavaScript 頁面</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>您可以運用動態 JavaScript 頁面 (JSSP) 建置伺服器端頁面，這些頁面在透過 URL 存取時會產生動態內容，例如自訂 API、匯出或網頁應用程式邏輯。 您現在可以直接從 Campaign Web 使用者介面建立、修改、複製及刪除這些頁面。</p>
<p>如需詳細資訊，請參閱<a href="../administration/dynamic-javascript-pages.md">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

### 功能改進 {#26-7-improvements}

* 已針對&#x200B;**自訂結構描述設定**&#x200B;進行下列改善：
  * 新的&#x200B;**動作資料**&#x200B;區段可讓您限制自訂結構描述記錄上可用的動作，無論個別資料夾上設定的安全規則為何。 [深入了解](../administration/schemas-action-data.md)
  * 已在&#x200B;**庫存清單設定**&#x200B;區段中新增&#x200B;**自訂篩選器**。 這些篩選器可讓您選擇哪些屬性在清單檢視的篩選器窗格中顯示為快速存取欄位。 [深入了解](../administration/schemas-custom-filters.md)

* 已針對&#x200B;**工作流程**&#x200B;進行下列改善：
  * 刪除工作流程活動現在更具彈性：當活動具有後續活動時，您可以選擇全部刪除、僅刪除所選活動，或在保留其後續活動於新分支中的情況下刪除該活動。 [深入了解](../workflows/orchestrate-activities.md#delete-activity)
  * 您現在可以中斷兩個工作流程活動之間的轉換，而無需刪除其中任何一個。 這可讓您重新組織工作流程圖表，例如暫時將一組您想保留的活動擱置一旁，而無需刪除和重新建立它們。 [深入了解](../workflows/orchestrate-activities.md#disconnect-transition)
  * 工作流程畫布現在會顯示水平和垂直捲軸，讓您可以直接拖曳到要檢視的區域，以便瀏覽大型工作流程。 [深入了解](../workflows/orchestrate-activities.md)
  * 儲存或啟動／重新啟動工作流程時，若自您開啟後有其他使用者曾在 Web UI 或用戶端主控台中修改該工作流程，現在會顯示警告。 您可以選擇以您的變更覆寫其他變更、重新載入工作流程以取得最新版本，或取消操作。

* **寄件者電子郵件地址**：您現在可以使用 **NmsDelivery_senderAddressMask** 選項，將即時傳遞的&#x200B;**寄件者電子郵件**&#x200B;欄位限制為預先定義的地址清單。 [深入了解](../administration/options.md#restrict-sender-address)
* **登入錯誤訊息**&#x200B;已獲得改善：當登入嘗試失敗時，Web UI 現在會針對多種情境顯示更具體的錯誤訊息 (例如，當使用者未獲指派安全區域或其 IP 位址受到限制時)。

## 2026 年 6 月版 {#26-6-release}

_2026 年 6 月 16 日_

### 功能改進 {#26-6-improvements}

<!--
* Technical administrators can now create and configure brands directly from the Campaign Web User Interface, without using the Client Console. All brand settings, including identity, subdmain and protocols, email header parameters and URL tracking parameters, are now available in the Web UI. <!-- [Learn more](../administration/branding/branding-configure.md)
-->

* 您現在可以從任何清單畫面中匯出資料，包括追蹤記錄。 尋找您的清單，然後按一下匯出按鈕。 此匯出包含目前已載入的列，並會考慮畫面上顯示的欄以及任何作用中的搜尋或篩選條件。 [了解更多](../get-started/list-filters.md)

* 「**重複資料刪除**」和「**結束**」工作流程活動現在支援多個傳入轉變。 當有多個入站轉換時，請使用活動中的&#x200B;**要連接的集合**&#x200B;區段。
來選擇要連接哪些轉變。 如需詳細資訊，請參閱以下頁面：[重複資料刪除](../workflows/activities/deduplication.md)和[結束](../workflows/activities/end.md)

* 進階參數現在會顯示在「**建立客群**」(查詢類型) 的「**擴充資料**」區段和「**擴充**」工作流程活動中。 這些參數可讓您微調擴充資料的建立方式，包括分組、重複資料刪除、主索引鍵處理和傳入事件資料。 [了解更多](../workflows/activities/enrichment.md)

<!--
* Delivery templates now allow you to define a time zone in the Schedule settings.
-->

## 2026 年 4 月版 {#26-4-release}

_2026 年 4 月 29 日_

### 改進 {#26-4-improvement}

「**擴充資料**」區段現已在「**建立客群**」工作流程活動 (查詢類型) 中提供。 您可以直接從 Campaign Web 使用者介面中檢視、新增、編輯及移除&#x200B;**附加資料**。 如同在「**擴充**」活動中一樣，您可以新增單一擴充屬性、集合連結和運算式。

[了解更多](../workflows/activities/build-audience.md)

## 2026 年 3 月發行版本 {#26-3-release}

_2026 年 3 月 24 日_

### 新功能 {#26-3-features}

<table>
<thead>
<tr>
<th><strong>結構描述編寫 (正式推出)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>結構描述編寫功能現在可供所有客戶使用 (正式推出)。 此功能可以直接在 Campaign Web 使用者介面中建立和管理結構描述。 您可以建立新表格、擴充現有結構描述和建立自訂表單。 您可以定義自訂資料結構，不需要存取用戶端主控台，便能支援特定業務需求。</p>
<p>如需詳細資訊，請參閱<a href="../administration/schemas.md">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>電子郵件設計工具中的主題 (限制性開放)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>主題可以重複使用符合品牌指引的主題風格，改善電子郵件的製作體驗。 您現在可以在片段中使用主題變數，確保電子郵件範本中的風格一致。 此功能可讓您使用預先定義的模組更快速地建立電子郵件，這些模組可以摘要內容元素，例如標題、說明、影像和連結，同時維持品牌一致性。</p>
<p>注意：此功能目前僅開放給某些組織使用 (有限開放)，並將在未來版本中在全面推出。</p>
<p>如需詳細資訊，請參閱<a href="../email/apply-email-themes.md">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>整合自訂 Firefly 模型和第三方影像生成模型</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>啟用標準與自訂 Firefly 模型，以及經核准的第三方影像模型的緊密整合，以便在生成影像時提供更大的彈性、控制力及品牌一致性。</p>
<p>選擇符合您需求的正確模型：</p>
<ul><li> <strong>Adobe 模型</strong> (由 Firefly Image Model 4 提供技術支援) 可立即產生影像，無需額外設定</li><li> <strong>合作夥伴模型</strong> (由 Gemini 2.5 Flash 提供)，提供專門的功能</li><li><strong>自訂模型</strong> (在您自己的資產上訓練的品牌特定模型)，用於品牌產生，完全符合您的品牌識別、風格和視覺指引。</li></ul>
<p>如需詳細資訊，請參閱<a href="../content/generative-models.md">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>自動化傳遞活動</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>工作流程浮動面板現已提供<strong>自動化傳遞</strong>工作流程活動。 您可以使用此功能，直接在工作流程中建立或執行傳遞動作 (準備、傳送校訂、準備並開始等) 。 選取在工作流程外建立的重複執行使用的現有傳遞，或在每次活動執行時從範本建立新的傳遞。</p>
<p><img src="assets/do-not-localize/workflow-automated-delivery.gif"/></p>
<p>如需詳細資訊，請參閱<a href="../workflows/activities/automated-delivery.md">詳細文件。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>多個工作流程分支和「加入」活動</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>

<p>現已支援<strong>多個分支</strong>。 您可以在工具列按一下<strong>新增分支</strong>，無需使用<strong>分岔</strong>。 <strong>AND-連接</strong>活動同樣已改進。 它現在是通用的<strong>連接</strong>活動，可讓您在「AND」和「OR」加入選項之間選擇。</p>
<p><img src="assets/do-not-localize/workflow-branches-join.gif"/></p>
<p>如需詳細資訊，請參閱<a href="../workflows/orchestrate-activities.md#toolbar">協調活動</a>和<a href="../workflows/activities/join.md">連接</a>檔案頁面。</p>
</td>
</tr>
</tbody>
</table>

### 功能改進 {#26-3-improvements}

* 已新增&#x200B;**開始**&#x200B;工作流程活動，以改善與用戶端主控台的相容性。 此活動為選用，預設不會插入新工作流程中。 不過，會自動新增至現有的工作流程。
  [了解更多](../workflows/activities/about-activities.md#flow-control)
* 傳遞的&#x200B;**排程**&#x200B;設定中的時區選取欄位已移動到&#x200B;**聯絡日期**&#x200B;欄位下方。 [了解更多](../msg/create-deliveries.md#gs-schedule)

## 2026 年 2 月版 {#26-2-release}

_2026 年 2 月 17 日_

### 新功能 {#26-2-features}

<!--
table>
<thead>
<tr>
<th><strong>Delivery scheduling compute process</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>You can now use a delivery scheduling compute process similar to the one available in Adobe Campaign Standard. This feature allows you to calculate sending dates based on recipient timezones, enabling you to send communications at the optimal time for each recipient. This is particularly useful for organizations operating across multiple timezones, as it allows you to target regions with different timezones using a single delivery configuration.</p>
<p>For more information, refer to the detailed documentation.</p>
</td>
</tr>
</tbody>
</table
-->

<!--
table>
<thead>
<tr>
<th><strong>Themes in the Email Designer (Beta)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Themes provide an improved authoring experience for emails by allowing you to define reusable theme styles that fit your brand guidelines. You can now use theme variables in fragments, ensuring consistent styling across your email templates. This feature enables you to build emails faster with predefined modules that abstract content elements such as titles, descriptions, images, and links, while maintaining brand consistency.</p>
<p>For more information, refer to the detailed documentation.</p>
</td>
</tr>
</tbody>
</table
-->

<table>
<thead>
<tr>
<th><strong>行銷活動詳細目錄中的時間軸視圖</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>行銷活動詳細目錄現在包含時間軸視圖，可以視覺化並管理一段時間內的行銷活動：在清單和時間軸之間切換、依週、月或日導覽、使用「今天」按鈕跳至目前日期，以及在右側面板中開啟行銷活動詳細資訊 (狀態、工作流程、傳送)，與清單視圖使用相同的篩選器和搜尋。</p>
<p>如需詳細資訊，請參閱<a href="../campaigns/manage-campaigns.md#timeline">詳細文件</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>結構描述編寫 (有限開放)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>您現在可以直接在 Campaign Web 使用者介面中建立和管理結構描述。 此功能可以建立新表格、擴充現有結構描述和建立自訂表單。 您可以定義自訂資料結構，不需要存取用戶端主控台，便能支援特定業務需求。</p>
<p>注意：此功能目前僅開放給某些組織使用 (有限開放)，並將在未來版本中在全面推出。</p>
<p>如需詳細資訊，請參閱<a href="../administration/schemas.md">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

<!--

### Improvement {#26-2-improvements}

* Brand guidelines now include a Colors section that defines standards for your brand's color system, ensuring consistent use of primary, secondary, accent, and neutral colors across all experiences. 
[Learn more](../content/brands-personalize.md)
-->

## 2026 年 1 月版 {#26-1-release}

_2026 年 1 月 27 日_

### 新功能 {#26-1-features}

<table>
<thead>
<tr>
<th><strong>多語言傳遞功能 (正式推出)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>所有客戶現在都能使用多語言傳送功能 (正式推出)。 此功能可以在 Adobe Campaign 網頁使用者介面中，以不同語言傳送多則訊息。 多語言傳遞功能可選擇傳遞的預設語言，並以不同語言傳送傳遞。 您也可以使用您選擇的語言來預覽這些傳遞。 
<p>如需詳細資訊，請參閱<a href="../msg/multilingual.md">詳細文件</a>以瞭解詳情。</p>
<p>已為多語言推播通知進行下列改進：</p>
<ul>
<li>您現在可以上傳多語言內容的 CSV 檔案，快速填入您的所有語言變體。 <a href="../msg/multilingual.md#csv-upload">閱讀更多</a>
</li>
<li>現在支援富文字推播通知。</li>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>交易型訊息中的輪廓擴充 (正式推出)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>現在所有客戶都可以使用「交易型訊息」功能中的設定檔擴充 (正式推出)。 除了電子郵件之外，現在也支援簡訊和推播通知。 此功能可以把 Adobe Campaign 資料庫欄位連結至訊息內容，個人化交易型訊息。 您可以選取目標對應、擴充欄和調和索引鍵，以確保準確且即時的個人化，同時維持績效臨界值。</p>
<p>如需詳細資訊，請參閱<a href="../transactional-messaging/profile-enrichment.md">詳細文件</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Adobe Experience Manager 即時和語言副本</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Adobe Experience Manager 內容整合可以在建立傳遞內容時，直接在 Campaign 中存取在 Adobe Experience Manager 中建立的所有語言和即時副本。 您可以重新整理即時內容以擷取最新的 Adobe Experience Manager 版本。 此整合免除了 Adobe Experience Manager 與 Campaign 之間的內容手動同步，簡化多語言行銷活動工作流程。</p>
<p>如需詳細資訊，請參閱<a href="../integrations/aem-multilingual.md">詳細文件</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>內容實驗 - A/B 測試</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Adobe Campaign Web 的內容實驗能定義多個 A/B 測試傳遞變化版本，測量哪些變化版本最適合您的目標客群。 您可以變更傳遞內容、主旨或寄件者，測試不同版本並判斷哪個變化版本能產生最佳結果。 您可以對不同電子郵件元素進行 A/B 測試，像是，主旨列、寄件者名稱和電子郵件內文內容。</p>
<p>如需詳細資訊，請參閱<a href="../email/ab-testing.md">詳細文件</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>持續傳遞活動</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>「持續傳遞」活動可以將新收件者新增至現有傳遞。 此傳遞類型不需要每次都建立新的傳遞，對於少量的警示或依需求傳送的通知而言，能大幅提升效率。 一個持續傳遞建立一個傳遞實例。 所有傳遞記錄 (broadLog) 和追蹤記錄都參考這個傳遞，藉此簡化監控和報告。</p>
<p>如需詳細資訊，請參閱<a href="../workflows/activities/continuous-delivery.md">詳細文件</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>行銷活動核准管理</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>核准程序有助於協調多個利害關係人，並在傳送前確認品質管控。 當您的組織需要來自不同團隊的驗證時 (例如行銷經理審閱內容或資料分析師驗證目標客群)，請使用核准。</p>
<p>如需詳細資訊，請參閱<a href="../campaigns/campaign-approvals.md">詳細文件</a>以瞭解詳情。</p>
</td>
</tr>
</tbody>
</table>

### 功能改進 {#26-1-improvements}

* 動態報告現在支援推播通知和簡訊。 [了解更多](../reporting/dynamic-reporting/get-started-reporting.md)
* 預先定義的篩選器：新的「共用篩選器」選項可以向組織中的其他使用者提供預先定義的篩選器。 [了解更多](../get-started/predefined-filters.md#share-filter)
* 現在在使用內容範本時，可使用 Adobe Experience Manager 中已建立的個人化欄位，例如名稱、電子郵件、日期和地址。
* 內容品質評估現在會在品牌指南外，檢查易讀性、連貫性和有效性問題影響，找出不清楚的訊息、不一致的語調或結構性差距。 [了解更多](../content/brands-score.md)
