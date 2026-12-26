---
title: Threads｜okie：Muse 接 LINE 群組，自架流程與計費邊界
date: 2026-12-26
source: Threads
author: okie.chat
type: social-post
topics:
  - Threads
links:
  - https://www.threads.com/@okie.chat/post/DhW3yUNjjFL
  - https://developers.line.biz/en/docs/messaging-api/pricing/
  - https://developers.line.biz/en/reference/messaging-api/#send-reply-message
summary: okie 分享 Muse 接入 LINE 群組的自架架構與代管選項；查核 LINE 回覆、推播計數與 reply token 時效。
---
# Threads｜okie：Muse 接 LINE 群組，自架流程與計費邊界

## 一句話摘要
okie.chat 分享兩條路：自行串接 LINE 官方帳號、接收站、佇列與 Muse，或使用其 okie 服務；這是作者介紹，並非獨立功能測試或官方 Muse 整合保證。

## 原貼文全文
把 Muse 接進 LINE 群組的做法，我們畫成一張圖了

群組有人 @ 它，訊息會先到 LINE 官方帳號，再到接收站存起來。哨兵每 15 秒看一次，有新訊息才叫醒 Muse，弄好再傳回群組。

最容易卡在最後一段：
・有人問才回，不扣則數，但 1 分鐘內要回
・時間到主動提醒，每月免費 200 則，4 人群組一次扣 4 則

會自己架的，照第一張圖做就好
不想架的看第二張，我們做的 okie 把中間都接好了，拉進群組就能用

作者另稱：想看信箱、管自己的行事曆，Muse 較適合；全家設提醒、記清單則可用群組。此為作者定位，未實測。

## 兩張原圖
![圖一：自架 LINE 群組、接收站、暫存、哨兵與 Muse 流程](../assets/source-images/2026-12-26-okie-muse-line-1.jpg)

圖一：官方帳號允許加入群組、接收站過濾 @、暫存訊息、每 15 秒巡查後喚醒 Muse，最後選擇回覆或推播。Cloudflare Worker 是圖示例，並非已驗證部署方案。

![圖二：okie 三步驟與用途比較](../assets/source-images/2026-12-26-okie-muse-line-2.jpg)

圖二：作者說明加好友、拉進群組、講一句，並稱中間環節由 okie 處理。圖中稱每週有免費額度，會讀取群組新訊息，可設為有 @ 才回；這些是業者宣稱，額度及隱私實作未實測，回覆條件不等於資料不被讀取。

兩張圖取自作者 Threads 貼文，為平台提供的 1080×1440 JPEG，非可確認的作者上傳母檔；逐張檢視未見明顯憑證或個資。重用授權未確認，署名不等於授權。

## LINE 官方查核與限制
- LINE Developers 說明 reply message 不計入方案訊息數；push 計入。計數依實際收件人，不依同一請求中的 message objects 數。四名可接收成員的群組推播一次可計四則；無法接收者不計。
- 官方文件的每月 200 則是日本免費方案範例，方案依國家／地區不同；不能據此斷言所有地區或帳號固定有 200 則。臺灣目前適用數量須以自己的 LINE 官方帳號方案為準，超額是否能加購也取決於方案。
- Reply token 只能用一次；官方寫明 webhook 接收後一分鐘內使用，超過一分鐘不保證有效，實際有效時間受網路等影響且可能變更，應盡快回覆，不能把一分鐘當作保證期限。重送 webhook 有另外限制。
- 15 秒輪詢、模型推理和網路延遲都佔用回覆時間；超時後若改 push，會涉及計數與方案限制。預算之外仍可能有代管、模型、儲存與網路費用。
- 群組訊息與日曆、信箱可能包含私密資料：先取得群組成員同意、確認資料保留與刪除政策、最小化權限，保護 webhook 簽章與 token；勿將憑證放入圖片或公開倉庫。

## 來源
- 原文：https://www.threads.com/@okie.chat/post/DhW3yUNjjFL
- LINE 計費：https://developers.line.biz/en/docs/messaging-api/pricing/
- LINE 回覆訊息：https://developers.line.biz/en/reference/messaging-api/#send-reply-message

查核日期：2026-12-26。未安裝服務、未登入或連接帳號、未實測產品。
