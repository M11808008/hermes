---
title: "Muse 串接 NotebookLM：非官方 notebooklm-py 與帳號安全"
date: "2026-12-15"
source: "Facebook"
author: "一人公司研究所"
type: "social-post"
topics: ["Facebook", "AI Agent"]
importance: "medium"
status: "archived"
links: ["https://www.facebook.com/share/1HeGC3YrmL/?mibextid=wwXIfr", "https://www.facebook.com/photo.php?fbid=122128556397270258&set=a.122106160011270258&type=3&mibextid=wwXIfr&rdid=nTP2yTvYawaJfhN2&share_url=https%3A%2F%2Fwww.facebook.com%2Fshare%2F1HeGC3YrmL%2F%3Fmibextid%3DwwXIfr#", "https://github.com/teng-lin/notebooklm-py", "https://pypi.org/project/notebooklm-py/", "https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/", "https://support.google.com/gemininotebook/answer/16213268?hl=en"]
---

# 一句話摘要

一人公司研究所分享以 Muse 和非官方 notebooklm-py 將來源生成音訊、簡報等內容；帳號工作階段風險高，生成內容仍需核對原始資料。

# 原文與取得範圍

原作者「一人公司研究所」，Facebook 顯示 2026-12-11 10:11。查閱日期 2026-12-15；展開原帖全文，作者可見留言指向 GitHub 與 PyPI。未取得完整留言，未見具體提示詞或可重現設定；不可據此補造。以下原文屬作者說法，並非獨立實測：

🎙️ 把Muse接上NotebookLM，幫你的資料變成一整套系統內容

NotebookLM 真正的好用的地方在這裡：它以你的資料為準。同一份 PDF、訪談逐字稿、網頁連結丟進去，一次生出播客、簡報、心智圖、測驗、閃卡、講解影片，內容有出處，不會天外飛來一句。

做法大概是這樣：讓Muse裝一套非官方的 NotebookLM 工具（請看留言區），用自己的 Google 帳號登入授權，之後在Muse對話裡下指令就能跑。

不過先講二個但書：
第一，這是非官方工具，走的是 Google 沒公開的介面，Google 一改就可能掛掉。
第二，要用自己的 Google 帳號登入，登入態等同你的 Google 工作階段，別在不熟的機器上跑。

一人公司可以拿來幹嘛，我想到四個場景：
1. 會議變播客：把訪談逐字稿丟進去，生一段摘要音訊，通勤聽完就掌握重點。

2. 資料變簡報：幾篇 PDF、網頁連結丟進去，自動生簡報大綱，提案不用從零排版。

3. 長文變心智圖：產品說明、競品資料一次攤開，生張圖快速抓結構，開會討論有圖可指。

4. 說明變講解片：把使用說明丟進去，生一支短講解片，直接當客服素材或社群內容。

你會想拿它來生哪一種？留言跟我說。

# 查核與界線

- Google 官方公告指出 NotebookLM 更名 Gemini Notebook；原貼文仍使用 NotebookLM 舊稱。官方說明不同方案的功能與配額不同，不能保證各帳戶均有相同額度。
- 作者留言所指 notebooklm-py 的專案 README 明確聲稱是非 Google 官方工具，使用未公開 API、可能變動失效；上游審閱 commit f72b808af26004b34bf2e350470bdb48450c4535。README 列出音訊、簡報、心智圖、影片等生成用途，這是專案宣稱，不是本次實測。
- 原文稱「不會天外飛來一句」過於絕對：AI 生成內容仍可能錯誤、歪曲或引用不當，應點開來源逐項核對，尤其是數字、法律與醫療資訊。
- 專案不是 Muse 原生官方整合證明；登入狀態與 cookie 如外洩可能讓他人操作帳號。勿貼上、傳送或提交 cookie、token；只在可信設備及隔離環境使用，先審查程式、服務條款、資料權限與撤銷方式，不放敏感資料。未安裝、登入、授權、執行或測試，亦未做完整安全稽核。

# 原帖圖片

原帖公開壓縮圖片由「一人公司研究所」發布；畫面為示意筆電介面，非功能實測證據，重用授權未確認。已檢視圖片，未見明顯個資或憑證。

![原帖示意圖](../assets/source-images/2026-12-15-facebook-muse-notebooklm.jpg)

# 來源

- https://www.facebook.com/share/1HeGC3YrmL/?mibextid=wwXIfr
- https://www.facebook.com/photo.php?fbid=122128556397270258&set=a.122106160011270258&type=3&mibextid=wwXIfr&rdid=nTP2yTvYawaJfhN2&share_url=https%3A%2F%2Fwww.facebook.com%2Fshare%2F1HeGC3YrmL%2F%3Fmibextid%3DwwXIfr#
- https://github.com/teng-lin/notebooklm-py
- https://pypi.org/project/notebooklm-py/
- https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/
- https://support.google.com/gemininotebook/answer/16213268?hl=en
