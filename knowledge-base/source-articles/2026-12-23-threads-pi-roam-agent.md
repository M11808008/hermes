---
title: Pi Roam 多人自架 Agent：開源授權、雲端流量與分享風險
date: 2026-12-23
source: Threads / Earendil
author: daypost_xiao
topics:
  - AI Agent
  - 開源
  - 隱私
---

## 原文與查核範圍

[分享連結](https://www.threads.com/share/FdWzqhD5w)指向 [daypost_xiao 的貼文](https://www.threads.com/@daypost_xiao/post/DhQS3dsj9Nb)。公開頁面標題摘要稱 Pi Roam 公開 Alpha、免費開源，Mac 或 Linux 自架、多人分享連結，並宣稱對話、文件及憑證不進第三方雲；也提及 40 多家模型供應商及生成外掛。未登入只取得公開摘要，無法核對完整串文；供應商數量與全部訂閱適用性未獨立驗證。功能與隱私是宣稱，不是實測結果。

## 官方來源、授權與版本

[官方產品頁](https://pi.dev/roam)標示 Alpha、open source，描述自架伺服器、瀏覽器共同工作及 Viewer 至 Admin 角色；可自帶網路基礎設施，Radius 遠端服務為可選付費。官方連到 [Pi monorepo 的 apps/roam](https://github.com/earendil-works/pi/tree/main/apps/roam)，不是另一個同名插件。[倉庫 LICENSE](https://github.com/earendil-works/pi/blob/main/LICENSE) 為 MIT，須保留版權及授權聲明；第三方依賴、模型及服務各自授權，不因 MIT 一併免費。

查核當日 [main 的 package.json](https://github.com/earendil-works/pi/blob/main/apps/roam/package.json) 是 1.11.0，這是開發分支包版本，不等於已部署版本；官方 [stable manifest](https://dl.earendil.com/pi-roam/stable/manifest.json) 當時 build 202612211633、原始碼 SHA dadd95045c6902b9c05c4f19a0e35bd7c788c553，piEnv 為 1.10.0-build.202612211633。兩者不同且隨時間變動，勿將 build 或 piEnv 誤寫成 Roam 套件版本。

## 本機不是所有資料都不出機

[官方概念文件](https://docs.earendil.com/pi/latest/roam)說伺服器與資料保存在主機，模型來自 owner 登入的供應商，agent 能用讀寫、編輯與 bash，工作機器也可為 SSH 或 Radius。若選雲端模型，提示詞及任務所需內容可能傳送供應商；遠端連線、插件、搜尋、更新、遙測及外部服務也要逐項查核。自架不保證離線或零外流，未實測封包。第三方 API、雲主機、隧道、訂閱或 Radius 可能收費；既有訂閱是否允許該整合依各方政策。

## 分享、執行與安全

官方說被邀請者需透過邀請登入，並非必然需要註冊帳號。[Radius 分享設計文件](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/radius-sharing.md)說明無帳號訪客仍有 guest cookie 與 Pi 登入 token，邀請帶秘密且可設權限、撤銷與期限；拿到可用連結的人可能進入，勿公開或轉貼邀請、owner 登入連結與憑證。撤銷時檢查已建立的人員與登入狀態，別以為刪除訊息就等於撤權；實際版本行為應重新核實。文件亦描述 Radius 轉送請求，因此不能假設第三方中繼看不到資料。

[安全政策](https://github.com/earendil-works/pi/blob/main/SECURITY.md)指出 Pi coding agent 以啟動使用者權限運作，依賴可信插件、技能及倉庫，建議容器或 VM 隔離；不可信內容可提示注入。Roam 的實際工具及權限視配置而定，插件與生成程式可執行程式或操作資料，角色設定不是作業系統沙箱。使用前審查程式與供應鏈、建立獨立低權限帳號及隔離環境、限制網路和可存取資料、避免放入真實憑證，先確認角色與撤銷，勿直接公開暴露或讓不可信的人操作。Alpha 可能改變；[資料遷移文件](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/data.md)說明儲存格式升級無自動回滾，更新前停機備份並驗證還原。

## 查重、圖片與限制

以專案名稱與兩個 Threads 網址搜尋現有知識庫，未見重複。貼文瀏覽器可見圖片為頭像及不相關推薦內容，沒有可確認屬於原貼的合適配圖，故不挪用。僅靜態閱讀公開頁面及文件；未安裝、執行 Pi Roam，未連接模型、帳號或測試其隱私與安全性。
