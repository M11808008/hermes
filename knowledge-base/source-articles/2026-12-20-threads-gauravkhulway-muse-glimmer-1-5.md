---
title: Threads｜Meta Muse Glimmer 1.5 30B：32GB 本地運行與授權查核
date: 2026-12-20
source: Threads
author: gauravkhulway
type: social-post
topics: [Threads]
original-url: https://www.threads.com/share/FpKjBNIhs
links: [https://www.threads.com/@gauravkhulway/post/DhI5E85DoV9, https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B, https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md, https://www.threads.com/share/M3B6Hu5HQ, https://www.threads.com/@paultkchan/post/DhG0gzfE-Zc, https://github.com/meta-models/muse-inference, https://www.threads.com/share/BrRZFD7Fcc, https://www.threads.com/@paultkchan/post/DhJpzfWI4d9, https://ollama.com/library/muse-glimmer-1.5, https://github.com/ollama/ollama/releases/tag/v0.40.25, https://www.threads.com/share/FZ2-q55d4, https://www.threads.com/@lazy_automation_bot/post/DhMEOFdj9aD, https://www.youtube.com/watch?v=Dq2AO0RrYPc, https://huggingface.co/Qwen/Qwen4-35B-A3B, https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF, https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF, https://www.threads.com/share/EOqDvRqzU, https://www.threads.com/@la.zy9080/post/DhP-uPcj2kE, https://www.youtube.com/watch?v=pa_dnCWw1IA, https://gaojilingjuli.top/posts/windows-muse-glimmer-1-5-30b-locmodel-3d-a3507df4/, https://locmodel.com/]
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

## 補充：WorldofAI 比較 Qwen4（2026-12-21）

[分享連結](https://www.threads.com/share/FZ2-q55d4)導向 [lazy_automation_bot 貼文](https://www.threads.com/@lazy_automation_bot/post/DhMEOFdj9aD)，引用 [WorldofAI 的 25 分鐘影片](https://www.youtube.com/watch?v=Dq2AO0RrYPc)。貼文聲稱 Glimmer 在各種 AI 和 coding 評測更準確可靠、Qwen 較快、Glimmer 檔案更小且能在單張消費級 GPU 流暢執行；這是貼文概括，不是普遍結論。同主題已存在，故補入而非另建條目。

![WorldofAI 原影片縮圖，Muse Glimmer 與 Qwen 比較](../assets/images/youtube-Dq2AO0RrYPc.jpg)

圖為影片公開縮圖，非測試數據，版權屬原權利人。影片說明揭露 Firecrawl 贊助與推廣內容；作者使用 RTX 4090、64 GB RAM 和 llama.cpp，Glimmer 為 UD-Q4_K_XL，Qwen 為 UD-IQ4_XS 並將 n-gram 表映射至 CPU 記憶體。作者表示 Qwen 在基準短解碼約快 2.7 倍，數字為三次短解碼中位數；兩種量化和記憶體配置並不相同，不能當所有硬體、長上下文、總完成時間或品質的結論。說明稱部分未完成作品增加輸出額度重跑，也以兩者 UD-IQ4_XS、top-k 20 重複 planner 測試；未獨立重跑。影片章節涵蓋網頁生成、排程、工具、長上下文與程式修復，單一影片的示例不能證明全面更可靠。生成速度高不保證整體任務完成較快。

### 官方模型架構與授權

[Meta 模型卡](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)列 Glimmer 約 29.6B（含視覺編碼器）、dense causal Transformer；[Qwen 官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B)列 35B、每 token 啟用 3B 的 MoE，另有 20B n-gram embedding 與 2B MTP，256 experts、每次 8 個 routed 加 1 個 shared。不能以啟用 3B 當作全部權重或記憶體大小。兩份模型卡均標 Apache 2.0；散布仍須遵守授權、版權與 NOTICE 等條件，並分別查閱適用政策，不能直接推論所有第三方量化檔或服務授權一致。

### 容量與 benchmark 的邊界

依第三方 Unsloth 模型庫檔案中繼資料：[Glimmer UD-Q4_K_XL](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF)主檔約 15.69 GB；[Qwen UD-IQ4_XS](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)兩片合計約 32.04 GB（十進位）。這是影片所列不同量化格式的主權重檔案大小比較，不是同量化公平比較，也不是 VRAM 峰值；是否另需視覺投影器、drafter、KV cache、暫存、CPU offload 視設定而定，12GB 或 24GB 單卡能否跑、速度是否流暢不能一概保證。Qwen n-gram 放 CPU 的配置更不能稱全部放入單張 GPU。

Meta 模型卡特定 xhigh 評測中 DeepSWE v1.1 為 Glimmer 74.1、Qwen 63.0；AA-Omniscience v1.1 則分別 -5.9、2.0，Qwen 較高，故「各項均勝」不成立。這是 Meta 所報數據，評測流程、框架、量化、提示和任務不同均可能影響結果，並非獨立重現或所有場景的品質保證。

未登入 Threads 時可取得公開主帖摘要，但無法保證讀到完整串文。YouTube 頁面可取得標題、時長、說明及測試註記，英文自動字幕軌存在，但字幕端點回傳空內容，因此沒有聲稱逐字核對完整影片。未下載、安裝或執行模型。

## 補充：Windows、LocModel 與社群修改版（2026-12-23）

[分享連結](https://www.threads.com/share/EOqDvRqzU)指向 [la.zy9080 貼文](https://www.threads.com/@la.zy9080/post/DhP-uPcj2kE)，引用「搞机零距离」[影片](https://www.youtube.com/watch?v=pa_dnCWw1IA)（影片 ID：pa_dnCWw1IA，10 分 19 秒）。其標題提及 Windows、本機 LocModel、社群修改模型和 3D 互動網頁；這是同一模型家族的衍生案例，補在既有專題而不另建。

![搞机零距离影片公開縮圖](../assets/images/youtube-pa_dnCWw1IA.jpg)

縮圖為原影片公開圖片，版權屬原權利人，不是實測證據。YouTube 描述指向[作者文章](https://gaojilingjuli.top/posts/windows-muse-glimmer-1-5-30b-locmodel-3d-a3507df4/)，並包含 VPS 推廣連結；章節列出深海研究站、雨夜便利店與四缸引擎三個生成案例，均是作者展示，未獨立測試，不能推廣為品質或效能保證。

**模型與工具要分開看。** [Meta 官方模型卡](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)提供原版 1.5 30B；作者文章明言演示的是社群修改版，且明載完整 Hugging Face 倉庫名稱與網址「待補充」，因此無法核實其發布者、確切權重、修改方法、授權或完整性，不能把影片標題中的形容視為官方版本或安全性證明。[LocModel 網站](https://locmodel.com/)自述是本機模型管理介面，支援 Windows 並使用 llama.cpp 後端；它是第三方軟體，不是 Meta 官方推理引擎。產品的本地運行與隱私均屬廠商說法，不等於下載、更新、插件、模型、瀏覽器及所有流量必然離線；沒有審計程式或網路行為。

**硬體數字是作者自述，不是最低門檻。** 作者文章列 Windows、RTX 2080 Ti、22 GB 顯存、19 GB 可用記憶體，Q4_K_M 檔案 16.94 GB。顯示卡型號及 22 GB 組合需更多證據釐清，無法確認是改裝卡、多卡、辨識或轉述問題；不可據此推算標準規格。檔案大小不等於執行所需峰值 VRAM，還取決於 KV cache、上下文、引擎與 CPU 卸載等；文章未提供可獨立重現之完整量測。原版官方指南的 BF16 約 59.6 GB，官方量化加視覺投影器約 17.4 GB 是磁碟檔大小，亦不等同社群檔案或執行峰值。

**授權與安全。** 官方模型卡標 Apache 2.0，散布與修改須查 LICENSE、NOTICE 及適用政策；不能自動推定身分未明的衍生模型或 LocModel 的授權一致。優先核對官方來源、簽章與發布者；模型、執行程式、更新和第三方鏡像均有供應鏈風險。涉及本機 Agent、生成程式碼與網頁時，先審核程式碼，在隔離環境以最小權限測試，不要直接給予敏感資料、系統權限或開放網路；本節不提供移除防護的方法。

**查核限制。** Threads 未登入時僅可見公開標題摘要，無法確認完整串文。YouTube 頁面確認影片 ID、標題、作者、時長、描述與章節；顯示中文及英文自動字幕軌，但實際請求均回傳空內容，未能逐字核對影片。文章與影片作者敘述未獨立重跑；未下載、安裝或執行任何模型或未知軟體。

## 查重與安全邊界

2026-12-20 以分享 ID、貼文 ID 與模型名稱搜尋發布庫，未見相同歸檔；不代表未索引資料不存在。本次只閱讀公開文字、查詢檔案清單與下載公開預覽圖片；未下載模型、未安裝套件、未執行推論，因此無法驗證實際記憶體峰值、速度、品質或完全離線狀態。agent 使用工具時應限制檔案和網路權限，敏感或不可逆操作需人工確認。
