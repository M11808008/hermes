---
title: Threads｜Muse 多代理 Slack 協作與多帳號額度風險
date: 2026-12-12
source: Threads
author: hank.huang0516
type: case-study
topics:
  - AI Agent
importance: medium
status: archived
links:
  - https://www.threads.com/share/BAabwPPPYI
  - https://www.threads.com/@hank.huang0516/post/Dg2LCV0Ef-M
  - https://muse.ai/terms
  - https://docs.slack.dev/authentication/tokens/
  - https://docs.slack.dev/apis/events-api/
---

# Muse 多代理 Slack 協作：額度、條款與安全界線

作者描述將多個 Muse 帳號和其他代理接進 Slack，由一個代理協調、交接工作，並聲稱藉週用量刷新及增開帳號取得「無限的用量」。截圖僅顯示其個案畫面，不能證明代理可靠互通、無限額度或服務允許此做法。

## 關鍵查核：官方條款與作者說法有衝突

作者在回覆表示 Muse 條款沒有一人只能一個帳號規定，並引用 Meta 帳號可多建之說；這不能推導為允許大量建立 Muse 帳號來擴大額度。2026-12-12 查閱 [Muse 附加服務條款](https://muse.ai/terms)（頁示生效 2026-11-17；其他地區可能適用不同版本），限制條款明列不得「涉及大量建立 Muse 帳號或以自動化方式建立」。條款未在該句定義大量門檻，不能據此斷言作者個案必然違規，但不宜照做或宣稱安全。若因違規遭停用 Muse 存取，條款另稱不得建立其他帳號或使用他人帳號。Meta 保留依條款限制或停用權限的可能，不能預言個別帳戶結果。

條款稱 Meta 可更改或停止免費提供服務；本次未取得官方固定週刷新數值、個人資格或多帳號共用額度規則。「無限」及具體刷新時間僅為作者主張，並非經驗證的保證。

## Slack 能力與風險

[Slack Tokens 文件](https://docs.slack.dev/authentication/tokens/)區分不同 token 與權限；[Events API 文件](https://docs.slack.dev/apis/events-api/)說明事件交付與授權範圍。這些文件不能證明作者的特定 Muse、Claude、Grok 或其他機器人已正確配置或彼此可靠收到訊息。工作區管理政策、每個服務的成本及使用條款需各自確認。

實務上採最小權限、個別憑證、秘密儲存與撤銷，避免把 token 貼在群組；用去識別資料先測試，設訊息來源檢查、迴圈防護、配額、失敗告警和人工確認。代理能寫訊息或 GitHub，不代表每次操作都經獨立人工核准；截圖裡的單次核准紀錄也不證明所有動作相同。避免將私人對話、程式碼或第三方資料交給沒有相應授權的代理。

## 原始可見主文

以下留存作者原文供辨識和查核，不構成建議操作：

> Muse 的強大之處是周用量免費刷新
> 所以喜歡一堆 Agent開Party的 建議可以這樣玩:
> 開N個 Muse的帳號
> 每創一個新的帳號都要用 Add chrome profile 才不會搶餅乾
> 然後全部讓Muse自己串 Slack
> (要個別申請 Bot token + App-level token,
> 可讓第一隻Muse一次申請個10套)
> 全部Muse都進來Slack後
> 再把 Dot, Claude, Grok bot 一起串進 Slack
> 每個 Agent 給個身份
> 這樣他們可以用@交流對話
> 選一個領導 例如 Claude duet
> 讓他去Slack寫規則, 只要Muse用量見底就工作交接
> 因為周用量免費刷新 所以隔幾天就又滿量了
> 用量要加大就再創N個 Muse帳號
> 這樣飛輪=無限的用量
> 因為門檻很低 不知道甚麼時候Muse會被玩壞😂

可見作者回覆：[「這應該是免費仔的終極玩法」](https://www.threads.com/@hank.huang0516/post/Dg2MP3XkQXb)；[作者的條款與封號主張](https://www.threads.com/@hank.huang0516/post/Dg2PEWCEYXe)：

> "Muse 自己的條款裡沒有「一人只能一個帳號」的規定。Muse 跑在 Meta 帳號上，而 Meta 的補充條款明寫可以建立多個不同的 Meta 帳號。"
> 正當帳號 何來封號?
> 跟那些去買假帳號刷邀請碼的不一樣欸

## 素材與限制

主帖媒體檢視器載入兩張截圖：Slack 工作區與多個聊天／GitHub 授權畫面，含工作對話、帳號及專案脈絡，基於隱私未公開鏡像。第二張已直接檢視完整公開圖；第一張已直接檢視 837×935 公開圖，部分背景被截圖自身視窗遮擋。未下載持久保存；未公開不代表不存在其他未載入素材。可見續文不代表已讀完全部回覆。未見可複製的獨立提示詞；未登入、留言、建立帳號、安裝、連接或實測案例。

原始分享：https://www.threads.com/share/BAabwPPPYI
主帖固定網址：https://www.threads.com/@hank.huang0516/post/Dg2LCV0Ef-M
