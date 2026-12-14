# Eric Socal 的五個內容創作 Agent 專案：影片抽查與安全界線

來源：[https://www.facebook.com/share/r/1FXPkajD9V/](https://www.facebook.com/share/r/1FXPkajD9V/)；[解析後 Reel](https://www.facebook.com/reel/1635109691032008)。查核日期：2026-12-14。

## 貼文可見原文

These five free repos give Claude real jobs in your content workflow, from watching videos to running your browser.

Save this for your setup and follow for more AI tips.

#claude #claudecode #aitools #contentcreator #agentskills

## 影片抽看與查核

作者稱五個免費儲存庫能讓 Claude 協助內容工作。以下僅根據播放器在 5、9、17、19、23、24、25、26、30 秒的畫面抽看及公開 README 核對，並非完整觀影或實測；影片 9 秒標示 Instagram Agent，但未能辨識完整倉庫，不能將同名搜尋結果當成作者來源。

- [Claude Eyes](https://github.com/moritzkremb/claude-eyes)（固定查核 commit `a5409613b2bfba96147efbebb6c92b400fe305c8`）：README 稱可在電腦上將影片索引成逐字稿、畫面文字及影格等材料；本次未執行。
- [Remotion Agent Skills](https://github.com/remotion-dev/skills)（固定查核 commit `95b307d6c8b2de01548b5c8f8a1e396c18c83bbd`）：Remotion 維護的 Agent Skills，供代理處理 Remotion 影片專案；軟體與運算費用應另查。
- [Browser Harness](https://github.com/browser-use/browser-harness)（固定查核 commit `7e378be413d4d16eefd72b7592453b8d5cafea17`）：README 描述代理透過 CDP 操作真實 Chrome，可能接觸登入狀態及網頁資料；新版稱其引擎已整合 Browser Use。
- [YouTube agent skill](https://github.com/Jakeschincariol/youtube-agent-skill)（固定查核 commit `a2feb2104981a375ffd4f87ee04f4f5344ac43c6`）：README 描述十一項影片製作技能，並稱由使用者自行上傳而非技能自行發布。

## 限制

留言按鈕觸發登入提示，未登入，因此未取得留言、作者續文或可能的提示詞；可見貼文正文未包含提示詞。未聆聽音訊、未逐字校訂或完整隱私審查，未保存／公開影片影格。抽看不代表全片、完整清單或作者成效已驗證。未安裝、登入、執行專案或連接帳號。

## 安全提醒

「免費」不代表模型 API、雲端運算或其他第三方服務免費。Claude Eyes 文件稱預設本機處理，但可選 ElevenLabs 上傳音軌轉錄。外部技能與瀏覽器代理可能讀取敏感頁面、執行命令或對外操作；先審查程式及權限，使用隔離測試資料，敏感與發布動作保留人工確認。README 是專案聲明，不是獨立安全稽核或結果保證。
