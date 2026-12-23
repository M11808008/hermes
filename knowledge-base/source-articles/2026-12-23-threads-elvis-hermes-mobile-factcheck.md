---
title: Threads｜Hermes 手機 App：官方來源、遠端連線與費用邊界
date: 2026-12-23
source: Threads / Elvis Huang
author: Elvis Huang（@elvisy.t.huang）
type: social-post
topics:
  - Hermes Agent
original-url: https://www.threads.com/share/F-hRoI5PP
canonical-url: https://www.threads.com/@elvisy.t.huang/post/DhC6f5jEz73
status: archived
---

# 一句話摘要

Threads 作者介紹 Hermes 手機 App；官方文件和商店可確認產品存在，但模型位置、遠端網路及費用須按實際設定區分，不能一概說成全程本地或完全免費。

## 原帖與查核

[分享連結](https://www.threads.com/share/F-hRoI5PP)導向 [@elvisy.t.huang 原帖](https://www.threads.com/@elvisy.t.huang/post/DhC6f5jEz73)。作者稱 iOS、Android 手機可連接自家電腦上的 Hermes Agent，具通知、共用對話與記憶、切換模型等功能，也稱連線經 Tailscale、不對公網開放及 App 和連自家電腦免費；另稱自己已試用。這些是作者的描述，並非本次實測。

截至 2026-12-23，[Hermes 官方手機頁](https://hermesagent.com/mobile)與[手機文件](https://hermesagent.com/docs/user-guide/mobile)介紹 iOS、Android、遠端連接及同一 gateway 的 session、memory、skills 和 routines。官方原文件網域 hermes-agent.nousresearch.com 當次導向 hermesagent.com/docs。作者續文所連的 [Apple App Store](https://apps.apple.com/us/app/hermes-agent-by-nous-research/id6807440627) 顯示開發者 Nous Research，標示免費並有 App 內購；[Google Play](https://play.google.com/store/apps/details?id=ai.nousresearch.hermes.mobile)顯示 Nous Research Inc. 及應用程式內購。商店頁同時介紹需付費方案或點數的 Hermes Cloud，不能把下載免費當作所有雲端、模型及服務免費。自架連線實際條件與費率應以當前文件、商店及所用服務為準，本次未獨立核實自架全程費用。

## 連線、模型與隱私

官方文件列 Tailscale Serve 和 Cloudflare Tunnel 等不同選項；前者是私有 tailnet HTTPS，後者使用不同連線方式，不能把所有安裝都說成必然經 Tailscale 或絕不對外。文件警告勿把 gateway 的未加密 HTTP 直接轉發至公網。安全取決於實際網路、身分驗證、裝置和授權設定，不能保證外界絕對無法存取。

自架 agent 不代表模型一定在家中運算；作者也提到 Claude、GPT、Gemini 等選項，若採雲端模型或其他連接服務，資料可能傳至相應供應商，費用與留存依供應商條款。文件描述可配對通知，但推播與共用狀態須實際設定，不等於每次工作必然成功。重要操作應保留人工核准，避免把帳密及敏感資料交給不可信工具或來源。

## 取得範圍

原帖公開文字及作者兩則可見續文可讀；登入遮罩可能限制其他回覆。原帖媒體未逐張檢視或保存，故不描述畫面或公開鏡像。本次僅閱讀公開網頁，未登入、安裝、連線、授權、修改 gateway、測試 App 或驗證作者所稱效果。官方文件和商店內容可能隨時間或地區改變。
