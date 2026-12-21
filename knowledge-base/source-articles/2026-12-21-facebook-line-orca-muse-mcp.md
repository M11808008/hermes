---
title: LINE → Orca → Muse：AI Factory 實作、Webhook 與資料安全查核
date: 2026-12-21
source: Facebook / TaylorShiehUSI
author: Facebook 貼文作者未確認；GitHub TaylorShiehUSI
type: resource
topics:
- AI Agent
- LINE
- MCP
- 隱私
- 自動化
importance: medium
status: archived
---

# LINE → Orca → Muse：AI Factory 實作、Webhook 與資料安全查核

## 原文與可見性

[Facebook 貼文](https://www.facebook.com/groups/aigctw/permalink/3515980151919205/) 未登入時中繼資料可見「實戰，從 Line 打通至 Muse, by integrate Orca with Local MCP」及兩個 GitHub 網址；頁面有登入牆，未能完整核實作者、日期、留言、完整正文、原圖或社團是否公開。貼文 og:image 有縮圖網址，並不足以確定是貼文附圖。可見資料不等於有權重製，也不能推定貼文者就是 GitHub 擁有人。

[Series 03 原始專案](https://github.com/TaylorShiehUSI/ai-factory-line-orca-thsr/tree/53afe90a89d96041699c87af725a9c7cac5d972c) 與 [漫畫指南](https://github.com/TaylorShiehUSI/local-ai-factory/blob/bbb89206d37df9af24fa0063eb0c91de8594214b/docs/comic-guide.md) 出自 GitHub 帳號 TaylorShiehUSI。README 與程式版本可能更新。本次僅靜態閱讀，未安裝、執行、登入、串接或發訊；作者實測截圖、速度、成本、隔離與安全宣稱未獨立驗證。

![自行繪製的資料流概念示意，非原作者截圖](../images/line-orca-factory-flow.svg)

## 作者描述的資料流

LINE 官方帳號訊息經 Messaging API webhook 到 Google Apps Script，寫入 Google Sheet 佇列；本機 poller 主動拉取，再分流至公開高鐵時刻查詢或以無頭瀏覽器操作 Muse；結果經 LINE 回覆或推播。作者描述人工在 T-EX 付款取票。漫畫第 7、8 頁解說佇列與分流。這是作者演示，不保證每一步成功、免費、安全、準確或符合其他服務的條款。無對外 tunnel 不等於離線或沒有雲端：LINE、Google、Muse 都可能處理資料。

[官方 MCP 架構](https://modelcontextprotocol.io/docs/learn/architecture) 是 AI 應用與工具、資源互通的協定架構，不是權限或安全保證。標題提到 Local MCP；Series 03 README 的具體主要資料流則是 GAS／Sheet／poller 和 Muse 瀏覽器橋接，不能僅憑標題斷言每一步都透過 MCP，也不能把協定與 Orca、Muse 當成同一產品。

## 重要安全限制

[LINE 官方接收事件文件](https://developers.line.biz/en/docs/messaging-api/receiving-messages/) 與 [簽章驗證文件](https://developers.line.biz/en/docs/messaging-api/verify-webhook-signature/) 指出 webhook 應在處理事件前驗證 x-line-signature。靜態檢視 [固定版本 Code.gs](https://github.com/TaylorShiehUSI/ai-factory-line-orca-thsr/blob/53afe90a89d96041699c87af725a9c7cac5d972c/gas/Code.gs) 的 doPost，未見 LINE 簽章驗證；userId 白名單與 poll secret 不能取代來源驗證。README 提議 GAS 網頁應用程式對所有人開放，以及白名單可先留空，均應審慎，勿將示例原樣用於敏感資料或正式服務。未實測完整攻擊面；正式部署須先設計可驗簽的入口、拒絕未授權請求，並採取最小權限與人工審核。

程式將任務寫入 Sheet；群組內容、userId、reply token 等可能出現在資料或紀錄中，應限制存取、保存期限及備份，先取得群組成員知情同意。README 稱圖片記憶體處理，但生成賀卡程式會存入 Google Drive 並設為任何取得連結者可檢視，故不可稱全程不落盤或只有本人可見。訊息和圖可能送至 LINE、Google、Muse 及相關網站；不應提交機密、憑證或他人隱私。獨立瀏覽器不保證隔絕雲端與所有本機程式，網頁內容也可能夾帶提示注入；高權限工具及遠端核准應設限、人工核對。

費用、免費訊息額度、Reply token 時效、GAS 轉址與 webhook Verify 效果均依官方最新規範及實測確認，不採信專案對無限免費或 302 必然正常的概括。專案 MIT 授權適用於其列明的軟體與文件，須保留通知，並不自動授權 Facebook 素材或其他服務內容；本頁自繪圖，未複製原始截圖。
