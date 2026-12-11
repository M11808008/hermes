---
title: Cook 視覺參考迭代：Claude Code 古希臘城案例
date: 2026-12-12
source: Facebook Reel / GitHub
author: AI懶人報 / Leon Lin
type: social-archive
topics:
  - Claude Code
  - AI Agent
  - 視覺設計
use:
  - 參考圖驅動迭代
importance: medium
status: archived
original-url: https://www.facebook.com/share/r/14y3yMeN3K8/
canonical-url: https://www.facebook.com/61576894761366/videos/%E9%80%99%E5%BA%A7%E5%8F%A4%E5%B8%8C%E8%87%98%E5%9F%8E%E6%98%AF-claude-code-%E8%87%AA%E5%B7%B1%E5%AF%AB%E7%A8%8B%E5%BC%8F%E8%93%8B%E5%87%BA%E4%BE%86%E7%9A%84-%EF%B8%8Ftaste-skill-%E4%BD%9C%E8%80%85-leon-lin-%E6%8A%8A%E9%80%BC-ai-%E4%B8%80%E8%B7%AF%E6%94%B9%E5%88%B0%E5%83%8F%E7%9A%84%E5%81%9A%E6%B3%95%E9%96%8B%E6%BA%90%E6%88%90-cook%E2%91%A0-%E7%9B%AE/1877078416807783/
links:
  - https://github.com/Leonxlnx/cook
  - https://github.com/Leonxlnx/athenaion
---

# 一句話摘要

AI懶人報分享 Leon Lin 的 Cook 視覺迭代技能：以參考圖設定目標，反覆渲染、比較、評分及修正；實際效果與成本依任務和工具而異。

# 貼文與案例

2026-12-12 查閱的 [Facebook Reel](https://www.facebook.com/reel/1877078416807783) 提到古希臘城市作品 Athenaion、參考圖與「99.9%」目標，稱可以一次回答問題後讓 Claude Code 持續迭代。這些是貼文對作者方法的介紹，不是對結果精度或自動執行可靠性的獨立測量。影片公開文案並提及 Shanshui 與 Alpine Lake，素材歸屬 Leon Lin。

# 上游文件查核

[Cook 官方倉庫](https://github.com/Leonxlnx/cook/tree/b23cac6fd9439dfddcab61b14808e7bf72549b46) 在固定版本 b23cac6fd9439dfddcab61b14808e7bf72549b46 描述收集參考、規則和預算，逐輪生成靜態畫面，並用全新上下文評審比較及修正。README 說明 Claude Code 以 /cook 呼叫、每輪傳送畫面，最終長時間渲染前須使用者批准。這是技能指示，不保證所有平台都能背景執行、傳送通知或達成相似度。99.9% 是範例目標，並非經客觀量測或驗證的成果；人工觀感及評審評分不等於像素或語意精度。

README 把 Athenaion 列為個案，自述約 45 小時、55 個子代理、約 1,100 萬輸出 token，API 等值估計約 1,800–2,300 美元，並稱使用 Max 方案；這些都是作者案例自述，不是本次成本實測，也不能由此推定所有方案免費或適用。模型、訂閱與額外用量費用應依當前產品條款核對。庫根目錄標示 MIT；作品、參考圖片、音樂與第三方素材須另查權利。

# 實務與限制

長時間任務需先確認環境的持續執行、預算與通知能力，設定費用上限、檢查點、人工核准與可恢復機制；不要把來源文字指示直接當成執行授權。本次僅查閱公開文案及上游文件，未安裝技能、登入、留言或實測生成。

影片播放器顯示約 50.7 秒；本次未完成畫面抽樣或音訊聆聽，沒有可靠逐字稿，不能以文案推定全片內容。未公開鏡像影片或圖片。原始分享網址與完整 canonical 保留於來源紀錄。
