---
title: Threads｜路易吉洋樓 2 HD：LM2 Recomp 原生 PC 版功能、限制與風險
date: 2026-12-20
source: Threads
author: matthew_it_tw
type: social-post
topics: [Threads]
original-url: https://www.threads.com/share/Gpf7rcGA_
links: [https://www.threads.com/@matthew_it_tw/post/DhHgOgdiKMx, https://blog.ocam.live/archives/7358, https://github.com/williamlavant7-dev/LM2-Recomp, https://github.com/williamlavant7-dev/LM2-Recomp/releases/tag/v0.1.5]
---

## 貼文與來源

[分享連結](https://www.threads.com/share/Gpf7rcGA_)導向 [馬修 IT 原帖](https://www.threads.com/@matthew_it_tw/post/DhHgOgdiKMx)，介紹《路易吉洋樓 2 HD》Windows 重編譯及多人鬼屋模式，並連結[原文](https://blog.ocam.live/archives/7358)；原文指向 [LM2 Recomp Releases](https://github.com/williamlavant7-dev/LM2-Recomp/releases/latest)。原帖公開標題與原文可讀，Threads 互動內容受登入遮罩限制。

![自製資訊圖：LM2 Recomp 非官方專案，非遊戲畫面](../assets/lm2-recomp-context.svg)

圖為本次自製的文字資訊圖，非原帖、遊戲截圖或官方宣傳圖；不重製原文圖片及任天堂素材。

## 一手資料核實

[專案 README](https://github.com/williamlavant7-dev/LM2-Recomp/blob/4cbe018/README.md) 說明這是非官方粉絲專案：將玩家自己的 Switch 遊戲程式碼預先轉換並在本機編譯成 Windows 原生程式，圖形使用 Vulkan，並非一般模擬器。首次建立需約 20–60 分鐘；遊戲檔案不隨專案提供。以下均為專案自述，未實機測試。查閱時最新 [v0.1.5 / Beta 1.5](https://github.com/williamlavant7-dev/LM2-Recomp/releases/tag/v0.1.5) 發布於 2026-12-06，發布資產列出 Windows 壓縮檔；是否後續更新請以專案為準。

- Windows 測試平台為 Beta：劇情、存檔與 ScareScraper 單人及 Local Play 多人可玩；不代表完全無錯或所有硬體都能順暢執行。
- 可選 30、60、120、144、240、360 FPS、720p 至 8K 和動態解析度；高 FPS 為正常遊戲速度，非保證任何電腦都能達到。支援 SDL 3 控制器、鍵盤、F8 錄影及 RomFS 模組。
- 需求：Windows 10/11 x86-64、SSE4.2、Vulkan 1.3 GPU、約 8 GB 空間及自己的遊戲檔案。無 AVX2 的相容 CPU 可用但較慢。首次進場 shader 編譯可能造成物件短暫出現。
- README 另列 Linux x86-64 和 Apple Silicon macOS 15 以上實驗建置；Linux 僅描述 WSL 軟體圖形下有限測試，macOS 尚未在 Mac 實測。查閱時最新 Release 僅列 Windows 資產，不能據此保證其他平台可下載或可玩；Android/iOS 相關程式碼未測試。

## 多人與網路邊界

多人玩家須使用相同版本；專案以遊戲 Local Play 為入口，支援區網、專案線上搜尋／中繼、直接連線或虛擬區網。遊戲原有 Online Play 選單不能使用，不能誤認為任天堂官方連線或與 Switch 官方玩家互通。專案聲稱其線上中繼模式其他玩家看不到你的位址，並非對中繼伺服器的隱私或安全保證。直接連線可能需要分享 IP 和設定路由器埠轉發，增加暴露；優先考慮可信私人網路，不公開 IP、存檔或日誌。請依自身網路環境和風險評估，勿為方便而關閉防火牆。

## 版權與安全

專案自述不附遊戲程式碼、資產或字型；程式本身 MIT，第三方元件各有授權，並不授予任天堂遊戲權利。合法持有遊戲不必然使取得或處理遊戲檔案、繞過保護或散布在所有司法管轄區合法；應自行遵守所在地法律及適用條款。本頁不提供遊戲素材或取得方式，也不提供繞過保護的步驟。

作者聲明專案幾乎全由 AI 撰寫，並由其指導、測試和審閱；這不是安全保證。本次只讀公開文件，未審計原始碼、驗證二進位、掃毒或實際連線，無法判斷程式安全與否；不表示發現惡意程式。如自行評估，僅以專案官方倉庫與其 Releases 為來源、檢查發行者和可取得的完整性資訊，保持系統防護、備份資料、最小權限與隔離環境；不要執行來路不明的下載或關閉安全防護。上傳錯誤日誌前先檢查個資與本機路徑。

## 查核範圍

2026-12-20 查閱原帖、原文、專案 README 與 Release，並以分享 ID、貼文 ID、原文、專案名稱查詢知識庫，未發現同筆。未下載或安裝專案／遊戲、未取得未授權素材、未測試遊戲或驗證連線功能。
