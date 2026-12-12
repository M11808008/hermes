---
title: Threads｜發票存摺 MCP 與 Muse 消費分析：提示詞、查核與隱私
date: 2026-12-13
source: Threads
author: alexander810718
topics:
  - AI Agent
  - MCP
---

## 案例

作者自述使用 Muse 與發票存摺 MCP 生成個人消費儀表板，包含總額、月份趨勢、分類與店家排行。製作速度與分析成果屬作者個案，未獨立實測。分享網址指向作者續文，而非上層主帖。

## 作者續文完整可見文字

```text
在 Muse 中使用發票 MCP 提示詞：
發票存摺 MCP：讓 Muse 唯讀查你已歸戶的電子發票，含中獎、金額、品項。
1. 發票存摺 App 拿金鑰：個人設定＞隱私與通知＞我的金鑰，效期選 30/90/180 天。金鑰 inv_ 開頭，只顯示一次，別貼聊天室，用 Muse 安全輸入。
2. 貼給 Muse：
請幫我設定發票存摺 invoice-mcp 自訂連接器
來源：http://github.com/mdata-group/invoice-mcp
Streamable HTTP，Bearer 驗證
3. 驗證：設好會看到 2 個唯讀工具 get_current_invoice_period、list_invoices。期別 5 碼，如 11512＝115年11-12月。
設好直接問 Muse 查發票。唯讀、只能查自己的，金鑰過期會 401。
```

## 官方文件核對（2026-12-13）

發票存摺官方倉庫 faa72e4 為安裝與文件倉庫，不含服務端原始碼；README 說明需要帳號及已歸戶載具，金鑰為唯讀，30／90／180 天，最多五把，可在 App 刪除。不能由文件聲稱推論已完成伺服器安全稽核。README 列出的已實測客戶端不含 Muse；一般相容條件是 Streamable HTTP 與自訂 Bearer 標頭，本次沒有登入或連接 Muse，無法驗證其介面、帳號資格或端到端相容性。

## 期別與分頁

官方工具文件記載 get_current_invoice_period 無參數；list_invoices 有期別及頁碼，包含店家、品項、發票號碼與中獎資訊。期別以民國年加雙月的偶數結束月份表示：11512 為民國 115 年 11–12 月；跨期統計必須檢查每期各頁是否取完，避免漏算。

## 隱私與安全

唯讀不等於私密或資料不外流：發票項目可能揭露健康、生活與財務資訊，README 明述查詢結果會傳給所選 AI 工具的模型供應商。金鑰不要貼聊天、提交版本庫或寫入日誌；確認實際支援安全輸入、儲存、服務權限、資料留存與撤銷政策後，再由本人判斷是否授權。過期、錯誤或刪除的金鑰可能造成 401；截圖或文件不能證明帳號隔離及安全實作。

## 素材與限制

主帖圖為個人消費看板，含金額、消費習慣與提醒，雖公開可見，基於個人財務隱私不鏡像；已在公開媒體檢視器檢視，未下載、未公開。原帖可見回覆與素材可能未完全載入；未登入、安裝、建立金鑰、連接服務、留言或查詢個人發票。

## 來源

- https://www.threads.com/share/BBinz2jJN8
- https://www.threads.com/@alexander810718/post/Dg2liscjKSV
- https://www.threads.com/@alexander810718/post/Dg2lp1MEkWh
- https://github.com/mdata-group/invoice-mcp/tree/faa72e4
- https://github.com/mdata-group/invoice-mcp/blob/faa72e4/docs/tools.md
- https://muse.ai/
