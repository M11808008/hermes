---
title: Threads｜Meta Muse Glimmer 1.5 30B：32GB 本地運行與授權查核
date: 2026-12-20
source: Threads
author: gauravkhulway
type: social-post
topics: [Threads]
original-url: https://www.threads.com/share/FpKjBNIhs
links: [https://www.threads.com/@gauravkhulway/post/DhI5E85DoV9, https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B, https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md]
---

## 原帖與查核範圍

[分享網址](https://www.threads.com/share/FpKjBNIhs)導向 [Gaurav Khulway 原帖](https://www.threads.com/@gauravkhulway/post/DhI5E85DoV9)。原帖公開摘要稱：32GB RAM 就能免費運行 Meta 剛推出、開放權重的 Muse Glimmer 1.5 30B AI agent，在自己的 Mac 或 PC 使用，沒有 API 帳單或雲端；這是作者說法，並非對所有設備和工作負載的保證。未登入時受到登入遮罩限制，僅以頁面公開摘要和公開預覽圖為依據，無法確認後續串文全文。

![原帖公開預覽圖：Meta 模型名稱與 Hugging Face 標誌](../assets/images/threads-DhI5E85DoV9.png)

圖片為原帖 Open Graph 公開預覽圖，顯示 NVFP4 模型識別名稱，非效能證據；檢視未見私密帳戶內容，圖檔經格式驗證及重新輸出。版權仍屬原權利人。

## 官方證據：模型與能力

[Meta Superintelligence Labs 模型卡](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)標示 2026 年 12 月發布、約 29.6B 參數，支援文字、圖片與影片輸入及文字輸出；其用途包括本地 agent 與程式設計，不支援音訊。卡片宣稱 1M+ token 上下文和各項評測，這些是 Meta 的模型能力及評測說法，非本次實測，也不代表 32GB 可承載完整上下文。此官方模型卡及[官方入門指南](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md)即本次確認發行的第一手資料；未另外確認 Meta 新聞稿。

## 32GB：量化條件不是保證

官方指南列 BF16 全精度模型檔約 59.6 GB，另可選 drafter 5.5 GB；不宜把 32GB 當作全精度可用的保證。官方 GGUF 量化模型加視覺投影器約 17.4 GB，另可選 drafter 1.9 GB，這是磁碟檔案大小，不等於實際峰值 RAM 或 VRAM。模型卡稱 4-bit 版本針對 24/32 GB 消費級硬體優化；實際需求還取決於作業系統、執行引擎、量化、上下文長度與 KV cache、圖片影片、drafter、併發及 GPU 記憶體或 Mac 統一記憶體。未實測本機。第三方 [Unsloth 模型卡](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF)以 1.0 的短對話為基礎估算 4-bit 約 17 GB RAM 加 VRAM，並要求另留 KV cache 和視覺投影器空間；這不是 1.5 實測或所有版本通用門檻。

官方入門指南說明原生支援仍在與上游引擎協作中，暫時參照草案變更，速度未必最佳。NVFP4 加速對象是 NVIDIA Blackwell，並非所有 Mac/PC；Apple Silicon 與其他硬體須選相容格式及執行環境。

## 授權與 API

官方模型卡將發布的權重與配套構件標為 Apache 2.0，並將商業及研究列為預期用途；散布及修改仍須遵守授權的版權、授權與 NOTICE 等條件，且應閱讀[官方使用政策](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/USAGE_POLICY.md)。模型卡另稱不打算供未滿 18 歲人士下載或使用，部署者應評估未成年使用風險及適用法律；不將這些敘述混同於 Apache 條文。

官方模型卡稱 [muse-inference](https://github.com/meta-models/muse-inference) 可在本機啟動 HTTP 伺服器供應用程式連接；本地 HTTP API 是介面，不等於必須購買遠端商用 API。權重與相容軟體備妥後，可在本地推論而不必呼叫付費雲端推論 API；初次取得檔案通常需要網路，外部搜尋、工具或第三方服務仍可能連網或收費。電力、硬體與維護也不是零成本。不要以「本地」推定所有外掛或資料流都不出網。

## 查重與安全邊界

2026-12-20 以分享 ID、貼文 ID 與模型名稱搜尋發布庫，未見相同歸檔；不代表未索引資料不存在。本次只閱讀公開文字、查詢檔案清單與下載公開預覽圖片；未下載模型、未安裝套件、未執行推論，因此無法驗證實際記憶體峰值、速度、品質或完全離線狀態。agent 使用工具時應限制檔案和網路權限，敏感或不可逆操作需人工確認。
