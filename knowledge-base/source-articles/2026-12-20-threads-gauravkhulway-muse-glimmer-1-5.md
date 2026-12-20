---
title: Threads｜Meta Muse Glimmer 1.5 30B：32GB 本地運行與授權查核
date: 2026-12-20
source: Threads
author: gauravkhulway
type: social-post
topics: [Threads]
original-url: https://www.threads.com/share/FpKjBNIhs
links: [https://www.threads.com/@gauravkhulway/post/DhI5E85DoV9, https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B, https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md, https://www.threads.com/share/M3B6Hu5HQ, https://www.threads.com/@paultkchan/post/DhG0gzfE-Zc, https://github.com/meta-models/muse-inference, https://www.threads.com/share/BrRZFD7Fcc, https://www.threads.com/@paultkchan/post/DhJpzfWI4d9, https://ollama.com/library/muse-glimmer-1.5, https://github.com/ollama/ollama/releases/tag/v0.40.25]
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

## 補充：paultkchan 貼文與引擎查核（2026-12-20）

[分享網址](https://www.threads.com/share/M3B6Hu5HQ)導向 [paultkchan 原帖](https://www.threads.com/@paultkchan/post/DhG0gzfE-Zc)。公開摘要稱官方跑分全面壓過 Qwen4-35B-A3B、原生多模態與 1M 上下文、提供 muse-inference 引擎及至少 24GB VRAM 或 32GB 統一記憶體才跑得順。未登入時有遮罩，僅核對公開摘要與預覽，無法保證看見整串。此為相同模型主題，補入原文而非新增重複文章；上方既有圖片仍為前一篇原帖預覽，不代表新貼文配圖或效能證據。

### Qwen 對照：不是全面領先

依 [Meta 模型卡 benchmark 表](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B#benchmarks)，Glimmer 1.5 與 Qwen4-35B-A3B 在表中均標示 xhigh；例如 DeepSWE 分別為 74.1 與 63.0，VideoMME v2 為 66.0 與 62.8。但 AA-Omniscience v1.1 是 Glimmer -5.9、Qwen 2.0，Qwen 較高，因此「官方跑分全面壓過 Qwen」不成立。不同任務指標方向不同，例如 Multiloko gap 越低越好；輸出 token 數是成本相關指標，不能直接當作能力分數。部分 Screenspot 項目則由表內另一模型 Inkling 2 Mini 領先。以上為 Meta 所列特定設定及測試結果，不是獨立重測，也不能外推到所有任務、語言、量化版本或實際速度；詳見[官方評測方法](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology)。

### muse-inference 與多模態限制

[官方引擎 README](https://github.com/meta-models/muse-inference)說明可提供本地 HTTP API、工具呼叫和 coding agent 整合，包括 OpenCode；但 agent 必須先安裝，三行快速啟動也預設環境和相容硬體已備妥，並包含下載權重，並非無條件一鍵即用。README 要求 Apple Silicon 的 macOS 26.2 以上，或有 NVIDIA／受 ROCm 10.0 支援 AMD GPU 的 Linux，以及 Python 3.11 以上，Linux GPU 驅動還有其他條件。模型卡描述推測解碼與可選 DFlash-2 drafter；是否啟用及能否加速依版本、模型與工作負載而定，不能保證加速幅度。

模型本身接受圖片與影片不代表所有引擎預設都開啟：官方 README 說 Apple Silicon 和 CUDA 的預設 checkpoint 僅文字，圖片須選 text-vision 變體；影片範例使用支援影片的 Glimmer 1.5 MLX artifact。工具鏈、版本與影像限制應以官方文件為準。模型卡的 1M+ 是模型宣稱的上下文能力，不代表所有引擎、量化或 24GB／32GB 硬體可用完整 1M；KV cache、視覺 token、併發都會增加記憶體占用。「至少 24GB VRAM 或 32GB 統一記憶體才跑得順」並非官方普遍最低門檻或流暢保證，實際需要依配置與速度目標量測。

## 補充：paultkchan 的 Ollama 與官方引擎比較（2026-12-20）

[分享連結](https://www.threads.com/share/BrRZFD7Fcc)導向 [paultkchan 測試貼文](https://www.threads.com/@paultkchan/post/DhJpzfWI4d9)。同一模型主題已存在，故補充而非新建重複條目。作者表示在 M4 Max 上比較：coding 任務 Ollama 生成速度快約 25–40%，低推理約 100、高推理近 80 tok/s；另一個 SVG 任務 Ollama 輸出 token 多約兩三成，可能反而延長總耗時。作者稱高推理圖細節較豐富，Ollama 載入後約 21–22 GB、比官方引擎多約 4 GB。這些均是單一作者、特定設定的觀察與主觀評價，非獨立重現或普遍保證；文章未充分交代全部測試設定、樣本及統計，不能外推。高 tok/s 不等於更短等待時間，也不能單以一張圖評估品質。

![paultkchan 原帖比較 Ollama 的 medium 與 high SVG 結果及設定](../assets/images/threads-DhJpzfWI4d9.jpg)

上圖是該帖公開圖片，非官方引擎對照圖；版權屬原權利人。圖上標示 Ollama 的 muse-glimmer-1.5，medium 為 4,758 completion tokens、總耗時 67.546 秒，high 為 10,758 tokens、171.788 秒；兩者 max_tokens 分別 6,000 和 12,000，且 prompt cache 分別為 0 與 149 tokens。圖示均為完成的 SVG；兩種設定、輸出長度及快取不同，不構成受控品質實驗。圖註說 Ollama usage 未另列 reasoning tokens；這是該次畫面所見，不應泛化為所有版本永遠沒有此功能。

[Meta 官方模型卡](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)確認模型名稱 Muse Glimmer 1.5 30B；[Ollama 官方模型頁](https://ollama.com/library/muse-glimmer-1.5)的識別名稱是 muse-glimmer-1.5；[Meta 官方引擎](https://github.com/meta-models/muse-inference)名稱是 muse-inference；[Ollama v0.40.25 發行頁](https://github.com/ollama/ollama/releases/tag/v0.40.25)確認該版本存在，並不能證明作者確實使用了該版本或效能結果正確。MLX runner 與版本屬作者測試敘述，本次未執行驗證。記憶體占用、tokens/s 和品質會受量化、推理設定、快取、工作負載及引擎版本影響。

未登入頁面可讀到主帖及一則其他用戶回覆，另顯示相關舊帖；登入遮罩限制瀏覽，無法確認是否還有未顯示的作者續文或其他圖片，因此不宣稱完整讀遍整串。未下載模型、未安裝或執行模型。

## 查重與安全邊界

2026-12-20 以分享 ID、貼文 ID 與模型名稱搜尋發布庫，未見相同歸檔；不代表未索引資料不存在。本次只閱讀公開文字、查詢檔案清單與下載公開預覽圖片；未下載模型、未安裝套件、未執行推論，因此無法驗證實際記憶體峰值、速度、品質或完全離線狀態。agent 使用工具時應限制檔案和網路權限，敏感或不可逆操作需人工確認。
