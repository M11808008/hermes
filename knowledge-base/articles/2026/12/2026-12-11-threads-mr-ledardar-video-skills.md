# 三款影片技能：mr.ledardar 的另一則推薦（2026-12-11）

原始分享：https://www.threads.com/share/BBoLyp-LI3
2026-12-16 新分享（同一主帖）：https://www.threads.com/share/BAYpZ2E-Nt
固定網址：https://www.threads.com/@mr.ledardar/post/DgyphjgDfOS
作者續文：https://www.threads.com/@mr.ledardar/post/Dgyph_PDTb8 、 https://www.threads.com/@mr.ledardar/post/DgypikrjZDI

## 可見原文

### 主文
我做 AI 影片用的 3 個 Muse 插件，全部免費開源
1. muse-video-prompt-skill｜做影片的實戰工作流
作者：Mason Mosen
Muse 內建影片生成專用，從提示詞寫到成片的完整閉環。
六段式提示詞模板：時長畫幅／人物／場景／節拍時間軸／鏡頭語言／聲音／對白／限制清單，還有 POV、口播、多段長片三種變體。
單條 10 秒是硬上限？按節拍拆段，用 snapshot 接續保連貫，ffmpeg 無損拼成 30 秒以上。
每段自動抽幀自查，哪些吃進提示詞、哪些偏了，白紙黑字寫清楚。
誠實線：內建影片鎖臉弱、參考圖不一定像，動手前先說邊界。
適合：直接用 Muse 生影片、短影片、多段拼長片、提示詞打磨。

### 作者續文一
2. Muse-animated-short-film｜動畫短片整套流程
作者：Đặng Hữu Sơn（sonlovinbot）
介紹頁：app.danghuuson.com/Muse…
從一個想法做到一支完整 MP4 動畫短片：人物、劇本、圖片、影片、旁白、剪接，全套。
8 階段流程：角色表 → 故事聖經 → 關鍵幀 → Mega Prompt → 逐段生影片 → 旁白 → ffmpeg 剪接。
範例作品《The Last Lantern》8 個場景，2D Disney／Pixar 風格，附完整劇本、提示詞、旁白稿。
角色鎖定：多角度＋多表情角色表，人物才不會每段長不一樣。
適合：想做動畫短片、故事片、角色固定、有劇本的長片。

### 作者續文二
3. muse-video-skill｜影片前期策劃虛擬劇組
作者：LuoJiangYong
版本：v0.37.3
不直接生影片，是開拍前需要的全部策劃案：劇本、分鏡、美術方向、提示詞，編譯成下游影片模型可以直接執行的指令。
38 個標杆案例技法庫 × 六角色虛擬劇組：導演／編劇／攝影／美術／特效／聲音。
8+1 階段管線，每階段導演審核，產出全程可追溯。
下游支援 7 套模型：Seedance、Google Flow／Veo、可靈 Kling、通義萬相 Wan、MiniMax 海螺、Sand.ai MAGI-2、通用 Agent。
產出：好萊塢格式劇本、6／9 宮格分鏡卡、色調板、每鏡 image prompt、互動式交付控制台，一鍵複製。

## 查核與限制

2026-12-11 固定版本直接讀 README、SKILL.md 與 LICENSE，均為 MIT，須保留版權與許可聲明；三方素材、商標及生成內容權利另論。來源實際連結僅第二款介紹頁 https://app.danghuuson.com/Muse-animated-short-film/ ，重導至 studio.danghuuson.com，頁面連到 sonlovinbot/Muse-animated-short-film（GitHub API 重導 sonlovinbot-team）。第一、三款是依名稱、作者及既有案例辨識，不是主帖直接提供的 GitHub 外連。

- https://github.com/masonmosen/muse-video-prompt-skill/tree/e184502501b0c2599117d5b6d1540797922c9792 ：提示詞、分段、拼接與抽幀；README 明記 2026-12-01 當時上游地區 403，角色 snapshot 不保證鎖臉。10 秒與無損拼接是版本文件及作者工作流，不可泛化為所有模型目前上限或保證無縫。
- https://github.com/sonlovinbot-team/Muse-animated-short-film/tree/72561de52eb8e9ee240f5f79d0485e8d584912a8 ：輸入、角色、故事、關鍵幀、提示詞、影片、旁白與合成；角色表是連貫策略，不保證一致。範例與成片屬作者聲稱，本次未執行。
- https://github.com/LuoJiangYong/muse-video-skill/tree/5eca3a098a2bd25d989cdd3ffe614380c724b999 ：前期策劃、交付控制台與模型交接，不直接渲染。README 標 v0.37.3，SKILL.md frontmatter 標 0.37.0；七種列表含通用執行 Agent，非七個影片生成模型；各適配器 README 的實測／文件核實狀態不同。

「免費開源」不表示影片、圖像、TTS、模型 API、訂閱與運算無費用；實際額度、價格、地區與資格未查明。第三方技能可能含 agent 指令和腳本，作者安全聲明不等於獨立稽核；需自行審查權限與資料外傳。未安裝、執行、登入或生成測試。頁面載入主帖與兩則作者續文；其他回覆可能未載入。已載入圖僅見帳號頭像、其他相關串文影片縮圖及其連結預覽，未辨識獨立主帖圖；未鏡像，不能排除未載入的素材。介紹頁上的圖與原帖圖不同，未當作原帖圖。原文按渲染文字記錄，但未與 DOM 機器逐字比對，排版與不可見內容可能不完整。
