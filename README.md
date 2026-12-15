## 電子書定位##
第一本線上電子書，定位是基礎R

## 網站流量分析（GA4）

本書透過 `_output.yml` 的 `includes.in_header: ga.html`，在每次 Build Book 時將 `ga.html` 的內容加入各章 HTML 的 `<head>`。

目前 `ga.html` 只有設定說明，尚未啟用追蹤。建立 GA4 後，依下列步驟啟用：

1. 在 [Google Analytics](https://analytics.google.com/) 建立 GA4 資源及「網站」資料串流；網站網址可先使用 `https://3mofstudy.github.io/basicRnotes/`。
2. 進入「管理 → 資料串流 → 選擇網站串流 → 查看代碼操作說明 → 手動安裝」，複製後台提供的完整 Google 代碼。
3. 用完整代碼取代專案根目錄 `ga.html` 的註解，保留原有的 `<script>` 標籤，不要額外包上 `<html>`、`<head>` 或 `<body>`。
4. 在 RStudio 執行 Build Book，再依原本流程將更新後的 `docs/` 發布到 GitHub Pages。
5. 開啟已發布的電子書，在 GA4「即時」報表確認資料，並從目錄切換章節，確認各章都能收到 `page_view`。

若章節使用動態換頁，請確認網站資料串流的「加強型評估 → 網頁瀏覽」已啟用根據瀏覽器歷程變更追蹤的選項。每頁只需安裝一份 Google 代碼，後續更新追蹤設定集中修改 `ga.html` 即可。

參考：[bookdown 自訂 HTML 標頭](https://pkg.yihui.org/bookdown/yaml-options)、[Google 代碼安裝說明](https://support.google.com/analytics/answer/15756615?hl=zh-Hant)。
