---
title: Muse.AI SNS PrivateAssistant：LINE／WeChat 訊息助理的權限與隱私
date: 2026-12-21
source: Morris Lu / TigerAI
author: Morris Lu / TigerAI
type: resource
topics: AI, LINE, WeChat, 隱私, 自動化
---

## 範圍與版本

[介紹網站](https://morrislu-taipei.github.io/Muse.AI-SNS-PrivateAssistant/)標示 v0.6.0；[GitHub 原始碼](https://github.com/MorrisLu-Taipei/Muse.AI-SNS-PrivateAssistant) 此次查閱 main 版 commit [62d4add](https://github.com/MorrisLu-Taipei/Muse.AI-SNS-PrivateAssistant/tree/62d4add6b7584613de250f47e1e9f97883516d64)，另有 v0.6.0-preview 標籤；兩者不應直接視為同一發布構建。此文依公開網站、文件及部分 Rust 原始碼靜態閱讀，不是安全稽核；沒有執行、安裝、登入、連結帳號或發訊，也未驗證作者的實機和 CI 結果。作者明言非 LINE、WeChat、Muse 官方或背書產品。正式支援 Windows，macOS 尚無官方實作。

![示意圖：本機 UI 擷取、遮罩、雲端分析與人工確認之資料流](../images/sns-privateassistant-flow.svg)

圖為本頁自行繪製的概念示意，非實機截圖；不含實際對話。箭頭代表文件描述的資料方向，並非驗證安全性。

## 運作方式與權限

作者描述，Windows Rust daemon 透過已登入桌面客戶端的 Windows UI Automation 讀取指定聊天室可見內容，而非官方 Messaging API、非直接解密資料庫；可見性、介面改版、視窗狀態均可能影響完整性。內容經白黑名單及規則遮罩後寫入本機事件，配對的 Muse Windows App 再讓雲端 Muse 讀取、分析並形成上下文及建議草稿。發送則透過桌面介面操作；作者列出聊天室身分、空輸入框、回讀等檢查，發送狀態不確定時不應自動重送。這些屬設計與作者宣稱，無法以本次靜態閱讀保證實際落實。

* hidden：不讀、不顯示；敏感聊天室應避免納入。
* read：只讀／提醒，不代發；也不等於資料不會交給雲端。
* confirm：建議稿須經使用者勾選並按送出；批次送出前應逐一核對收件者與全文。
* auto：可自動處理新訊息；詐騙警告可能自動引用並發送，錯判、誤送與對群組造成干擾的風險較高，並非人工逐則審核。

[風險文件](https://github.com/MorrisLu-Taipei/Muse.AI-SNS-PrivateAssistant/blob/62d4add6b7584613de250f47e1e9f97883516d64/docs/risk-and-consent.md)列出的預設為 dry-run、停用發送、詐騙自動警告及 MCP。四級權限不取代系統或通訊平台的存取授權。涉及他人訊息、群組及雲端分析，應先取得適當知情同意，遵守組織政策與當地法規，不得監看無權存取的對話。聊天內容亦可能包含對 AI 的惡意指令，不能當作授權。

## 隱私、保存與憑證

不經 GitHub 中繼不等於不上雲：README 明確描述配對裝置由雲端 Muse 讀檔並分析，所送遮罩欄位仍可能含個資與商業內容；未確認模型供應商、傳輸細節、訓練使用、備份或雲端保存與刪除期限，不能宣稱零留存。規則式遮罩不保證抓到所有變形、圖片或上下文；原始碼預設手機、Email 遮罩關閉。避免機密聊天室，並檢查當事人同意與服務條款。

網站稱全部訊息 14 天、建議及已回覆 90 天；README 同時出現 events 預設 90 天以及 CSV 匯出規劃，文件並不一致，不能保證 14 天後各副本均已刪除；CSV 尚列為規劃。資料夾與裝置備份、雲端副本應各自確認。文件建議用 Windows ACL 限制本機資料目錄；本次未核實加密或刪除實效。`.env`、API key、配對權限及其他憑證應視為敏感，避免交給不必要的代理、上傳或提交版本庫；雲端可讀寫的配對裝置及本機 dashboard／可選 MCP 均擴大信任邊界，僅限可信使用者，loopback 不代表能抵禦所有本機程式。

## 平台與授權

專案[風險說明](https://github.com/MorrisLu-Taipei/Muse.AI-SNS-PrivateAssistant/blob/62d4add6b7584613de250f47e1e9f97883516d64/docs/risk-and-consent.md)承認桌面自動化尤其代發可能不符合平台條款或造成帳號風險；是否違反依地區、帳號及實際使用方式而異，本文未取得平台就此工具的正式認定。請先查 [LINE 服務條款](https://terms.line.me/line_terms/) 與 [WeChat 條款](https://www.wechat.com/en/service_terms.html)，必要時詢問平台；官方 API 所提供的帳號及訊息範圍另有其限制，不應假定可讀個人私人聊天。

[LICENSE](https://github.com/MorrisLu-Taipei/Muse.AI-SNS-PrivateAssistant/blob/62d4add6b7584613de250f47e1e9f97883516d64/LICENSE) 是自訂條款，不是 MIT：允許個人或內部免費使用且無擔保；標誌、工作列 icon、作者連結與版權聲明受特別限制，商業再散布或改品牌須洽作者。公開可讀不等同無限制重製、改作或商用授權；條文對其他散布／修改授權範圍不明確時應詢問權利人。
