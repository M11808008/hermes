---
title: Threads｜Google Flow 第三方 CLI：42 工具、帳戶安全與免費額度查核
date: 2026-12-20
source: Threads
author: prompt_case
type: social-post
topics: [Threads]
original-url: https://www.threads.com/share/ERgSP7731
links: [https://www.threads.com/@prompt_case/post/DhCQiiJDdtO, https://github.com/Toolsai/Google-Flow-CLI, https://support.google.com/flow/answer/16526234?hl=en]
---

## 原帖與適合保存的畫面

[分享連結](https://www.threads.com/share/ERgSP7731)轉至 [Prompt Case 原帖](https://www.threads.com/@prompt_case/post/DhCQiiJDdtO)。作者宣稱 CLI 可供 Codex、Claude Code 等 Agent 以背景方式操作 Flow 的 42 款工具，展示海報拆成四層再做六秒視差影片，並稱登入 Google 後可用；以上是作者的描述，不是本次實測結果。

![Threads 原帖影片預覽圖，640×360，非原始影片](../assets/threads-DhCQiiJDdtO-preview.jpg)

這是原帖公開中繼資料提供的影片預覽縮圖，不是原始影片或高解析原圖；僅作來源辨識，不代表可任意重製。作者將下載連結放在留言，但未登入時留言受登入遮罩限制，未能直接確認該留言或其他回覆。

## 專案及 42 工具：相符但連結未直接證實

[Toolsai／Google-Flow-CLI](https://github.com/Toolsai/Google-Flow-CLI) 的公開 README 與帖文的 42 款工具、四層海報和 6 秒示範高度相符，可作高度可能的對應專案；由於未取得留言，不能確認作者實際提供的下載連結就是它，也不能確認帳號和倉庫擁有者的身份關係。專案自行明示獨立、非官方，並非 Google 官方 CLI 或已獲 Google 授權的證明。

README 宣稱 42 款工具、410 個欄位、17 種輸入類型；42 組範例僅通過 0.3.5 離線檢查，並未重新生成 42 件作品。功能例子包括 Image Extract 拆層、Parallax Poster 視差、Sticker Maker、Mask Magic。這些數字和功能是專案自述，不保證所有工具、帳號或地區均可用。本次靜態查閱版本：f89a2cc63698d701c9b98a9082cbb317e37aac03。

## 所謂 API 與登入風險

專案說明使用本人 Flow 帳戶及專用已登入瀏覽器；部分請求由網頁準備再以 HTTP 發送，另有畫筆等網頁操作。[本機 HTTP 說明](https://github.com/Toolsai/Google-Flow-CLI/blob/main/docs/HTTP.md) 是本機 CLI 服務，不等同 Google 公開、正式支援的 Flow 開發者 API。專案稱不需 Gemini 或 Vertex API 金鑰；這不等於不用帳戶憑證或獲得官方 API 授權。本次未找到 Google 正式公開提供此 CLI 使用之 Flow API 的證明；不可推論 Google 完全沒有任何生成式 AI API。Google 的 [Gemini API](https://ai.google.dev/gemini-api/docs) 與 [Vertex AI 文件](https://cloud.google.com/vertex-ai/generative-ai/docs) 是不同的官方介面，模型、計費和支援功能不能直接等同 Flow。

專案 [安裝文件](https://github.com/Toolsai/Google-Flow-CLI/blob/main/docs/INSTALL.md) 稱使用專用瀏覽器，不要求把密碼、驗證碼或 Cookie 交給 Agent；但本機程式能操作已登入工作階段，瀏覽器設定檔、Cookie、權杖、輸出與日誌仍屬敏感資料。文件說明本機服務採 Bearer token，工作記錄可能包含專案、文字和路徑；不應外網公開或分享 token、個人檔案與日誌。安裝會連 npm，並安裝 Skill；供應鏈及 Agent 執行權限仍需人工檢查。上述不是安全審計，也不代表發現竊取憑證。

## 免費點數與條款

[Google Flow 點數官方說明](https://support.google.com/flow/answer/16526234?hl=en) 本次顯示非訂閱者每天 50 點，訂閱者亦有每日點數及依方案不同的額外月點數；所需點數依模型而異，非訂閱者尖峰時段可能無法生成影片。政策、地區、帳戶和功能可變，實際以帳戶顯示和送出前報價為準。免費額度不代表無限免費，也不代表所有 42 種功能、圖片或影片都是 0 點。專案範例所謂報價 0 點是特定條件，不是普遍保證。

[Google 服務條款](https://policies.google.com/terms?hl=zh-TW) 要求遵守服務專屬附加條款，並限制例如違反網頁機器可讀指示的自動存取，以及為擷取商業機密等而逆向工程；實際情況與適用法律、介面及 Flow 專屬條款相關。未見 Google 對此專案授權或允許其自動化的證據，不能斷言必然違規或安全；正式使用前應自行確認官方條款與帳號風險。

## 本次範圍及查重

2026-12-20 以分享 ID、貼文 ID、倉庫網址查詢已部署索引，未發現同筆。未安裝、執行、登入或調用第三方工具，也未產生作品、讀取帳號、驗證扣點或審計完整程式。不要將未審核的安裝提示直接交給有完整電腦權限的 Agent。
