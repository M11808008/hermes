---
title: Threads｜Irodori-TTS 日語語音合成與 Muse 串接說法查核
date: 2026-12-18
source: Threads
author: firecat_studio
type: social-post
topics: [Threads]
original-url: https://www.threads.com/share/GpNzNFib6
links: [https://www.threads.com/@firecat_studio/post/DhCQ_x5CU1L, https://github.com/Aratako/Irodori-TTS, https://huggingface.co/Aratako/Irodori-TTS-v5-Small]
---

## 貼文說了什麼

firecat_studio 稱看到許多人把 Muse 與 Irodori-TTS 串接，自己下載試用後覺得聲音自然乾淨，可用文字描述聲音或以音訊參考，適合影片、遊戲配音。這是作者觀察和主觀聽感，沒有提供可核實的串接步驟、具體版本或實測繁中證據；不能因此認定 Meta Muse 官方支援外接、可替換語音或本帳號能串接。

![Threads 原帖 Irodori-TTS 標題圖](../assets/irodori-tts-firecat-20261218.jpg)

原圖來自上列 Threads 主帖，版權屬原權利人，僅供來源識別；圖片不代表官方支援。

## 官方文件與語言

查閱時 GitHub main 為 v5 專用；[v5 Small 模型卡](https://huggingface.co/Aratako/Irodori-TTS-v5-Small)標示日語，明言主要用於日語；少量英語資料訓練，英文輸出品質未評估、預期較日語低。聲音與風格描述可用日文或英文，不等於英語語音已達同等品質。沒有找到官方宣稱繁體中文或台灣華語支援，也未實測；漢字相似不能證明中文發音正確。

v5 可文字設計聲音、用參考音訊做零樣本克隆、調整風格及續接；單次最長 60 秒、參考音訊合計最多 120 秒。v5 的 emoji 不再是控制 token，使用標籤；MeanFlow 變體不支援文字聲音設計。版本會影響功能，不能把 v5 的規格直接套到貼文未指明版本。

## 硬體與授權

[官方 README](https://github.com/Aratako/Irodori-TTS)列 Python 3.12 以上、NVIDIA CUDA 12.8（Linux／Windows）、AMD ROCm（Linux／WSL）、Intel XPU（Linux／Windows），以及 CPU 或 macOS CPU／MPS 路徑。CUDA 另有低 VRAM 模式，仍須容納運作中的權重與中間張量；未見可普遍保證的最低 VRAM 數字，效能依模型、精度和長度而異。未在任何設備安裝或跑模型，不能保證本機相容或速度。

程式碼是 [MIT](https://github.com/Aratako/Irodori-TTS/blob/main/LICENSE)；v5 Small 模型卡也標示 MIT，需保留版權與許可聲明，但不可推定其他版本、codec 或相依元件均相同。模型卡另列倫理限制：未取得明確同意不得克隆或冒充任何人的聲音，不得生成意圖誤導或散播不實資訊的深偽語音；這些是模型卡另外列出的要求，勿混同為 MIT 原文。商用前應逐一檢查權利、模型卡、第三方元件與適用法律。水印模型不可用時官方文件稱仍可生成但會警告未加水印，不能假定所有輸出都有水印。

## 查證範圍

分享網址導向上列主帖；以網址、貼文 ID 及 Irodori 關鍵字查重，本地知識庫與部署索引無同一筆，故獨立建檔。Threads 登入遮罩可能限制續文；圖片為公開主帖 1080×1080 圖，未評估轉載授權以外的其他權利。未安裝、下載模型權重、執行、試聽或接入 Muse；未確認是否存在第三方整合，官方資料隨時可能更新。
