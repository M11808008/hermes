---
title: Threads｜Muse Custom Connectors 社群連接器提示詞目錄
date: 2026-12-26
source: Threads
author: jaimin_brahmbhatt_
type: social-post
topics:
  - AI
  - MCP
  - Muse
  - 自動化
links:
  - https://www.threads.com/@jaimin_brahmbhatt_/post/DhYeTl0hip9
  - https://muse-custom-connectors.vercel.app/
  - https://github.com/JaiminBrahmbhatt/muse-custom-connectors
summary: 原帖稱 23 個社群連接器，查核時網站列 39 個；抽驗五個原始設定提示詞及風險。
---

## 來源與查核範圍

[原帖](https://www.threads.com/@jaimin_brahmbhatt_/post/DhYeTl0hip9)作者稱免費目錄有 23 個例子、不需註冊，選應用後以 Open in Muse 準備提示詞。2026-12-26 網站首頁實際顯示 39 個項目（含 Jellyfin、Home Assistant、n8n、Garmin、YouTube），不是原帖當時數字必然錯誤；目錄持續變動。網站搜尋與每項功能以當時頁面為準；未登入、未送出提示詞或安裝，也未測 Open in Muse 按鈕。原帖可見頭像與連結 favicon，未辨認到獨立貼文配圖，因此未保存圖片；登入遮罩限制完整核查。

## 是什麼、歸屬與費用

網站自稱獨立社群專案，非 Meta 或所列服務的官方清單，custom connector 未經 Meta 審核。它提供的是可複製的設定提示詞及來源配方，不代表 39 套已安裝軟體或即用官方整合；Muse 可能依提示建立連線，而部分配方另外需要自架第三方 MCP server、帳號、API 或 Worker。免費瀏覽目錄不代表第三方服務、運算、API 配額或部署永久免費。先檢查 Muse 的 Settings → Connectors 是否已有官方方案。網站聲稱密鑰應填在 Muse 安全表單，不放聊天；本次未驗證該表單或其安全性。

## 抽驗與風險

下列逐字提示詞取自 [GitHub 原始庫](https://github.com/JaiminBrahmbhatt/muse-custom-connectors) 2026-12-26 所讀 commit e1bf089daf9bf0d67251aa12447ebbb3df0a77b70c5fa78eec14725f6d71d175；配方與網站可更新。Jellyfin、Home Assistant、n8n、YouTube 在庫中標記 community unverified，Garmin 的 official project guide 指第三方 Garmin MCP 專案自有指南，並非 Garmin 官方；未進行安裝、功能或安全審計。尖括號為自行填入的主機等非密鑰佔位符，勿在聊天、公開文件、repo 或此處輸入密碼、token、API key。

- Jellyfin：作者警告 API key 接近管理員權限，Authorization 格式特殊；只讀意圖不會自動限制金鑰權限。
- Home Assistant：可操作實體及影響現實世界；只暴露必要設備，門鎖、車庫、警報不暴露，所有寫入事先確認。
- n8n：工作流程可能使用高權限憑證、執行外部動作；僅暴露少數必要流程，先列出，不執行；寫入需確認。
- Garmin：非 Garmin 官方第三方 Cloudflare 專案；健康資料敏感，作者稱資料留在自己 Cloudflare 帳號，但並未獨立驗證資料流或儲存政策。必須先自行部署；審查第三方程式、登入與權限。
- YouTube：依賴第三方 Worker 與 API key，預設示例稱讀取留言，寫入功能須特別授權；不要假設 read-only 完全無風險，帳號資料與 token 仍敏感。

先審查程式、來源、端點與權限，使用專用帳號與最低權限，避免將內網服務直接暴露公網；以適當身分驗證與私有安全網路保護，先做無害讀取驗證，任何控制、發信、花費或更動都要人工核准。不要直接執行未知指令。以下為來源的完整 setup prompt，不代表已測試或保證安全。

## 五個可重用的來源提示詞

### Jellyfin

[來源配方](https://github.com/JaiminBrahmbhatt/muse-custom-connectors/blob/e1bf089daf9bf0d67251aa12447ebbb3df0a77b70c5fa78eec14725f6d71d175/recipes/jellyfin.md)

```text
Build a custom connector to my Jellyfin server at https://<my-host>. REST API authenticated with an Authorization: MediaBrowser Token header using an API key from Dashboard, API Keys; ask for the key through the secure credential flow. Start read-only: list libraries and recently added items.
```

### Home Assistant

[來源配方](https://github.com/JaiminBrahmbhatt/muse-custom-connectors/blob/e1bf089daf9bf0d67251aa12447ebbb3df0a77b70c5fa78eec14725f6d71d175/recipes/home-assistant.md)

```text
Create a custom connector named home-assistant for the remote MCP server at https://<my-ha-host>/api/mcp using OAuth sign-in. After connecting, list tools and read the state of my exposed entities; do not control anything until I ask.
```

### n8n

[來源配方](https://github.com/JaiminBrahmbhatt/muse-custom-connectors/blob/e1bf089daf9bf0d67251aa12447ebbb3df0a77b70c5fa78eec14725f6d71d175/recipes/n8n.md)

```text
Create a custom connector named n8n for the remote MCP server at https://<my-n8n-host>/mcp-server/http using OAuth sign-in. List the workflows exposed to MCP; do not run or edit any workflow until I ask.
```

### Garmin

[來源配方](https://github.com/JaiminBrahmbhatt/muse-custom-connectors/blob/e1bf089daf9bf0d67251aa12447ebbb3df0a77b70c5fa78eec14725f6d71d175/recipes/garmin.md)

```text
Install garmin-mcp-app as a custom connector named garmin. I have already deployed my own copy from https://github.com/chenhunghan/garmin-mcp-app and my Worker is https://garmin-mcp-app.<you>.workers.dev. The MCP endpoint is that address plus /mcp, over streamable HTTP, with OAuth sign-in and dynamic client registration. Setup notes from the author: https://raw.githubusercontent.com/chenhunghan/garmin-mcp-app/main/docs/muse.md. Send me the secure sign-in link; never ask for my Garmin password or passphrase in this chat. Then show me today's briefing. Do not create or change workouts until I ask.
```

### YouTube

[來源配方](https://github.com/JaiminBrahmbhatt/muse-custom-connectors/blob/e1bf089daf9bf0d67251aa12447ebbb3df0a77b70c5fa78eec14725f6d71d175/recipes/youtube.md)

```text
Create a custom connector named youtube for my own remote MCP server at https://youtube-mcp-worker.<you>.workers.dev/mcp over streamable HTTP. I deployed it from https://github.com/dieguesmosken/youtube-mcp-worker-muse. Every request needs an Authorization: Bearer token header; ask me for the token through the secure credential flow, not in this chat. After connecting, list its tools, then show new comments on my recent videos grouped into questions, requests, praise, criticism, and spam. Do not reply to or moderate anything until I ask.
```

## 原始庫授權

原始專案採 MIT；以下為其 LICENSE，第三方服務、商標及其他程式另依各自條款。

```text
MIT License

Copyright (c) 2026 Muse Custom Connectors contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
