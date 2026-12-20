---
title: Threads｜Google GNM Head：參數化 3D 人頭與商用授權查核
date: 2026-12-21
source: Threads
author: easyanythinghk / Google
type: social-post
topics: [3D, Google, 開源, 數位人, Threads]
original-url: https://www.threads.com/@easyanythinghk/post/DhKbWnfAJQy
---

## 原帖與可見範圍

分享網址 https://www.threads.com/share/GDrO95J5- 導向 easyanythinghk 的原帖。公開頁面中主文可從 Open Graph 中繼資料讀到，主張 Google 開源 GNM，從 3D 頭部模型開始，並稱 GitHub Trending 第一、當日增加 351 星、累積 3,312 星，可用於虛擬角色、臉部動畫與 AR/VR。熱度數字是貼文當時聲稱，並非獨立驗證，也不代表當前數字。未登入瀏覽器受登入對話框限制，續文及留言無法可靠讀取，不能宣稱已看過或沒有續文。歸檔日期是查核日，不等於貼文發布日。封面取自主帖公開預覽圖，版權屬原權利人，僅用於來源識別與評論；未確認另行商用授權。

## Google 官方與論文

GNM 是 Generative aNthropometric Model，不是生成式影片服務或完整可立即製作的人體工具。GNM Head 是統計式參數化 3D 頭部幾何模型：身分、表情、頭部姿態可分別調整，包含頸部、眼球、牙齒、舌頭；並非完整全身或自動生成貼圖、完整擬真角色。官方現另提供 GNM Prediction，可由單張 RGB 圖像／單目影片推估及擬合人頭網格；這是 2026-12-17 的後續更新，不應誤認是原帖當時內容。

論文 Ploumpis 等人《GNM Head: A Generative aNthropometric Model of the human head》，arXiv:2607.23687，初稿 2026-07-26、v3 2026-09-11，說明模型來自高解析 3D 掃描及藝術家製作的解剖樣本，報告下游擬合表現；成果為作者研究主張，不是本次獨立實測。

## 程式、模型與論文的授權分開看

- Google GNM GitHub 根目錄 LICENSE 為 Apache License 2.0；官方 README 明確說明其生態系可用於商業及非商業用途。Apache 2.0 並非無條件：重分發須遵守授權、保留適用版權／授權及 NOTICE 告示、修改註記等，亦有專利與免責條款。
- 官方 Hugging Face google/gnm-v4 模型卡明確寫模型權重與專案均為 Apache 2.0，適合商業應用；卡中列出的 head 與 OpenXR head v4 權重有獨立明示，不是只從程式碼授權推斷。另官方 GMR 預測權重模型卡亦明示 Apache 2.0。商用不代表所有第三方素材、模型或特定權利均自動獲得授權，請逐項核對依賴、輸入影像、肖像權、地區法規及目標平台條款。
- arXiv 論文頁顯示的是 arXiv 非專屬散布授權，不是 Apache 2.0 或可自由商業轉載全文的證明；若重製論文圖片、全文或本帖封面，須另行確認權利。原帖「不再需要買授權」不能推論整個專案零成本或不必遵守授權。
- 官方模型卡提醒訓練資料使用有限的性別與人口分類，不能涵蓋全球族群多樣性；擬真肖像或臉部影像應取得同意並處理個資、偏誤與冒用風險。運算、整合及營運仍有成本。

## 來源與驗證範圍

- 原帖：https://www.threads.com/@easyanythinghk/post/DhKbWnfAJQy
- Google GitHub 與授權：https://github.com/google/GNM 、https://github.com/google/GNM/blob/main/LICENSE
- Head 文件：https://github.com/google/GNM/blob/main/gnm/shape/README.md
- 官方 v4 權重及授權：https://huggingface.co/google/gnm-v4
- GMR 預測權重卡：https://github.com/google/GNM/blob/main/gnm/prediction/models/cards/gmr_head_v4_0.md
- 論文與論文頁權利連結：https://arxiv.org/abs/2607.23687
- 官方專案網站：https://google.github.io/GNM/

2026-12-21 查核；僅查閱公開文件及權利聲明，未下載、安裝或執行模型，不構成法律意見。
