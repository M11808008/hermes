---
title: 胡嘉璽分享 ego lite：供 AI Agent 使用的瀏覽器
source: Facebook
author: 胡嘉璽
date: 2026-12-20
status: archived
public: true
topics: [AI Agent, 瀏覽器自動化, 資安]
---

# ego lite：AI Agent 瀏覽器與登入資料風險

原貼文：https://www.facebook.com/story.php?story_fbid=122198394068977113&id=61579313407097
分享網址：https://www.facebook.com/share/p/19LHbAs2Z3/?mibextid=wwXIfr
官方專案：https://github.com/citrolabs/ego-lite
官方文件：https://lite.ego.app/document/
授權：https://github.com/citrolabs/ego-lite/blob/main/LICENSE

![ego lite 官方專案橫幅](https://raw.githubusercontent.com/citrolabs/ego-lite/main/docs/assets/banner.png)
圖片來源：CitroLabs 官方 GitHub README；採外部連結，不代表原貼文圖片或本機實測。

## 可見貼文整理

胡嘉璽介紹 ego lite：Agent 可以在背景 Space 工作、不干擾前景；可以匯入 Chrome 登入資料，使用多 Profile，遇到驗證時由人接手，之後交回 Agent。貼文稱 Chromium 引擎的語意 Snapshot 可處理多層及跨網域 iframe、Shadow DOM，並以 JavaScript 組合操作，支援透過 ego-browser skill 連接不同 Agent。以上是作者分享，效能及涵蓋範圍未獨立測試。作者提及 Orca，但亦說兩者沒有隸屬關係。

原帖顯示三張圖：Space 介面，以及 Chrome／ego lite 狀態比較表。畫面文字較小，無法確定原始大圖無敏感資料；不複製 Facebook 圖片，也不使用可能過期的 Facebook CDN 連結。以上圖示採官方穩定來源替代。

## 官方核對

官方名稱為 ego lite（GitHub 專案 citrolabs/ego-lite），ego-browser 是連接 Agent 的 skill／工具層，並非瀏覽器名稱。官方 README 說明 Space、結構化 Snapshot、JS 多步操作及人員接管；Chrome 資料遷移為初次啟動時選項。Spaces 是工作空間，不能單憑行銷文案推定不同空間是帳號或安全邊界。

官方提供 macOS Apple Silicon、Intel 和 Windows 下載，Linux 在 roadmap；支持版本請以官方當時資訊為準。README 說儲存庫內容使用 MIT，但瀏覽器程式是另行提供的免費下載，不能因此推論瀏覽器本體同樣開源或 MIT。官方性能比較與省 token 等數據是廠商自測，不是獨立評估；可重用經驗功能列為 coming soon。

## 安全與限制

匯入 cookies、登入狀態、密碼與擴充功能，可能讓代理取得帳號操作能力；被惡意網頁提示注入、過度授權、惡意擴充或本機程式入侵時，可能造成資料外洩或代替使用者執行操作。人機交接、背景運作和 Space 並不等於權限隔離。官方表示瀏覽資料保存在本機並有少量產品訊號；這是廠商聲明，未稽核，亦不代表 Agent、模型服務或網站不會接收內容。

若未來評估，使用獨立低權限測試帳號與乾淨測試環境，拒絕匯入主瀏覽器資料；敏感操作要求人工核准，確認資料流向、供應商政策與軟體更新。不要將正式密碼、Cookie 或高權限帳號交給 Agent。

查閱日期：2026-12-20。僅閱讀公開資料；未下載或安裝該瀏覽器、未執行其程式、未登入、未使用憑證，也未實測任何功能。Facebook 可能要求登入，原帖完整可見性、圖片細節及官方未揭示事項均有限制。
