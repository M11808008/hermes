---
title: MiniMax H3 Lite 商品短影音 Skill：價格、授權與風險
date: 2026-12-18
source: Threads
author: javaned
type: social-post
topics: [Threads, AI影片, Agent Skills]
importance: medium
status: archived
---

## 原文與續文

張耐德表示用 MiniMax H3 Lite 把西班牙商品影片結構改成台灣口語版，第一次成功；生成 8 秒後重播成約 15 秒，生成費約新台幣 10 元。這是作者主張，不是本次實測。其文章另記曾因 Windows 多行參數截斷而白花 0.20 美元；「第一次成功」不應解讀成沒有其他失敗成本。

- 貼文：https://www.threads.com/@javaned/post/DhEk6WLEWM5
- 續文：https://www.threads.com/@javaned/post/DhEk-1SnwGi
- 教學：https://nedc.tw/notes/minimax-h3-lite-product-video/
- 真正 Skill：https://github.com/nedctw/minimax-h3-lite-viral-product-video （檢視版本 ae64064；MIT 授權，需保留版權及許可聲明，不等於素材或模型免費授權）

## 官方核對與限制（2026-12-18）

MiniMax 官方價格文件列出 H3-Lite 視訊模型，768P 輸出每秒 0.04 美元，480P 每秒 0.025 美元；輸入媒體另有計費條件。WaveSpeed 圖轉影片頁也列出同樣價格，並提醒頁面可能過時、最終以任務實際收費為準。8 秒按 0.04 計為 0.32 美元；15 秒真正生成為 0.60 美元；重播不代表生成 15 秒。新台幣數額依匯率及費用變動，不包含重試、圖像生成、儲值、稅費等；品質及「最便宜」未獨立驗證。

- MiniMax：https://platform.minimax.io/docs/pricing/overview
- WaveSpeed：https://wavespeed.ai/models/minimax/h3-lite/image-to-video

## 安全與商用

Skill 指示在 WaveSpeed 使用個人金鑰及儲值，並在生成前報價要求同意；教學中的 WaveSpeed 註冊連結是推薦連結。金鑰不要貼入對話、專案或日誌；用自己的安全登入方式，限制額度，檢查實際報價再明確同意，避免自動重試及不必要的付費。額外影像編輯亦可能計費。作者提到的 Windows 多行參數截斷可造成錯誤輸出仍收費。

商用依服務商與模型提供者現行條款、地區法律和個案為準；公開 AI 生成內容應標示。不要未經授權使用原片畫面、音樂、台詞、品牌或真人肖像／聲音；即使重製鏡頭結構也不保證不侵權。避免不實代言與商品宣稱。Skill 稱可選虛構人物或只拍手，但須核對實際模型及平台規則。輸入商品照片亦可能傳往第三方處理。

- WaveSpeed 條款：https://wavespeed.ai/terms-of-service
- MiniMax 條款：https://platform.minimax.io/protocol/terms-of-service

本次僅閱讀公開原文、原始碼和價格頁；未安裝、執行 Skill、提交金鑰、生成影片或花費。文章封面為作者原圖，僅本地保留，重用授權未確認，不公開轉載。