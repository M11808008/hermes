---
title: Threads｜ElevenLabs、Fish Audio 情緒配音與對嘴：主張和官方查核
date: 2026-12-19
source: Threads
author: AI郵報 @aiposthub
type: social-post
topics: [Threads]
original-url: https://www.threads.com/share/Gnwc6eN3s
links: [https://www.threads.com/@aiposthub/post/DhGWw3YmHp_, https://elevenlabs.io/docs/creative-platform/voices/voice-cloning, https://elevenlabs.io/docs/best-practices/prompting/eleven-v3, https://elevenlabs.io/pricing, https://docs.fish.audio/features/voice-cloning, https://docs.fish.audio/developer-guide/core-features/emotions, https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro, https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits]
---

## 原帖主張與證據界線

AI郵報主帖稱 ElevenLabs 搭配 Fish Audio 可克隆自己的聲線、加入情緒標籤讓角色哭笑生氣或演戲，再接參考音檔與肢體提示詞讓虛擬角色精準對嘴。這是作者主張，不是本次實測。兩家都是語音服務，彼此搭配不代表必須同時使用、能直接轉移聲音模型，或本帖已證實具體串接方式。TTS 音檔和對嘴影片是不同步驟；精準度須看畫面、語言、模型與後製，不能由情緒標籤保證。

分享網址已重導至所列主帖。Threads 需要登入，僅能讀到公開頁面 metadata 的主帖文字；未取得可讀的續文、影片或貼文圖片，未觀看聆聽影片，也無法確認續文推薦哪個對嘴工具、使用順序、原始提示詞、品質或價格。公開 og:image 是帳號頭像而非教學圖，不當作教學素材保存；找不到合適可驗證的貼文圖，故沒有公開圖片。也不推測其續文工具。

## 官方核對：克隆與同意

[ElevenLabs 聲音克隆說明](https://elevenlabs.io/docs/creative-platform/voices/voice-cloning)區分 Instant 與 Professional；Professional Voice Clone 僅能建自己的聲音且需驗證，官方明言即使對方同意也不能替對方建 PVC；對方可在自己的帳號驗證後私下分享。Instant 是否能使用其他聲音仍須有明確權利及授權，不能把 PVC 限制誤套為所有模式。Fish 官方提供[聲音克隆](https://docs.fish.audio/features/voice-cloning)，上傳音檔前應取得聲音本人明確授權，並確認目的、期間、分享、撤回、資料使用與刪除方式；不要冒用或上傳未授權錄音。個人聲音也應先看服務條款與隱私政策。

## 標籤與模型不是通用語法

[ElevenLabs 提示文件](https://elevenlabs.io/docs/best-practices/prompting/eleven-v3)說 v3 可沿用 v4 的音訊標籤，例：[excited]、[whispers]、[laughs]；文件提醒 PVC 尚未針對 v3 完全最佳化，品質可能低於較早模型。標籤效果依聲音、上下文而異，並非必定忠實表演。

[Fish 情緒文件](https://docs.fish.audio/developer-guide/core-features/emotions)說 S2、S3 Pro 使用方括號如 [happy]、[sad]、[angry]；S3 Pro 也有成對範圍標籤如 <whisper>台詞</whisper>。舊 S1 採圓括號、已棄用，不要混為所有模型的語法。這些是官方文件示例，非本次實測或本帖續文已採用之語法。

## 價格與對嘴

查核時 [ElevenLabs 定價](https://elevenlabs.io/pricing)標示月繳 Starter 常價每月 6 美元、30k credits，含 Instant Voice Cloning；Creator 常價 22 美元、121k credits，含 Professional Voice Cloning；首月促銷和年繳另計，免費方案不等於包含聲音克隆與商用。以結帳頁與用途權利為準。

[Fish API 定價](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits)列 s3-pro 每百萬 UTF-8 bytes 15 美元、s3-pro-free 0 美元但受公平使用限制且供測試、原型、開發；中文通常每字 3 bytes，空白、標點和標籤也計費。API 與網頁訂閱、額外對嘴服務可能分別計價；方案、稅、額度及商用條款可能變動，不能宣稱整套流程免費。

兩家聲音合成的官方文件能支持情緒語音及克隆的存在，但不證明本帖所指影片對嘴由哪個工具完成或達到精準效果；工具名稱、輸入支援、費用及授權未能核實。本次沒有註冊、試用、生成、複製聲音或上傳音檔。

## 查重與延伸

以主帖 ID、分享網址及作者查本地與最新部署索引未見同帖；本庫已有相關但不同來源：[Fish Audio／Claude 聲音分身](https://m11808008.github.io/hermes/knowledge-base/articles/2026-09-06-facebook-s-ai-lab-claude-fish-audio-voice-clone.html)、[Fish S2.1 Pro 語音 API](https://m11808008.github.io/hermes/knowledge-base/articles/2026-07-29-threads-daizicheng8-fish-audio-s21-pro-voice-api.html)及 [Muse 接 Fish Audio](https://m11808008.github.io/hermes/knowledge-base/articles/2026-09-13-substack-meta-muse-agent-cloud-computer.html)，故另建此來源並交叉連結，而非覆寫既有文章。
