---
title: Facebook｜KawaharaAgent：Google GNM 參數化 3D 人臉與商用授權
date: 2026-12-26
public: true
source: https://www.facebook.com/reel/2667184487080209
author: KawaharaAgent
type: social-post
category: AI 技術
tags:
  - Google
  - 3D
  - 開源
  - Facebook
links:
  - https://www.facebook.com/reel/2667184487080209
  - https://github.com/google/GNM
  - https://github.com/google/GNM/blob/main/gnm/shape/README_HEAD.md
  - https://google.github.io/GNM/
  - https://huggingface.co/google/gnm-v4
  - https://github.com/google/GNM/blob/main/LICENSE
summary: 查核 Google GNM Head 的參數化 3D 人臉、模型與程式商用授權及使用範圍。
---

# Facebook｜KawaharaAgent：Google GNM 參數化 3D 人臉與商用授權

## 使用者提供的貼文文字與來源範圍

KawaharaAgent：「改幾組參數，3D 人臉就換一張臉。Google 把 GNM 開源了：臉皮、眼球、牙齒、舌頭在同一個模型裡，商業用途也可以（Apache 2.0）。注意：它不是打字生影片的 AI，要會 Python。資料來源：Google GNM 官方 GitHub 與官網。部分畫面為示意。」

原始連結：https://www.facebook.com/reel/2667184487080209。上述文字由使用者提供；Facebook 未登入時僅顯示登入對話框，無法獨立核對貼文全文、發佈日期或影片、畫面及聲音，未下載影片或音樂。2026-12-26 是歸檔查核日而非貼文日期。

![Google GNM 官方 GitHub 專案示意圖](../assets/source-images/2026-12-26-facebook-kawahara-google-gnm-2667184487080209.png)

圖片取自 [Google GNM 官方 GitHub README 圖片](https://github.com/google/GNM/blob/main/assets/readme/gnm_logo.png)，並非 Reel 畫面；歸屬原權利人，使用時仍應核對素材與適用權利。專案採 Apache 2.0，不能據此推論 Reel 或其他第三方素材具有相同授權。

## 官方查核：模型能做什麼

Google 的 GNM Head 是參數化、統計式 3D 頭部幾何模型；官方文件確認同一模型整合臉部皮膚、眼球、上下牙齒與牙齦及舌頭，身分、表情、姿態可分別調整。改變身分參數可改變臉部幾何，但不是輸入文字就產生影片，也不保證自動提供完整擬真角色或貼圖。官方提供 Python 套件與 notebook；現行完整生態系安裝文件要求 Python 3.12 以上，實際整合通常需要程式與 3D 工作流知識。官方也列出瀏覽器互動展示，因此「一定要會 Python 才能看或試」不宜一概而論。

目前官方生態系另有 GNM Head Prediction，可從 RGB 圖片或單目影片推估、擬合 3D 人頭；GNM Body 則為預覽版本。這些不是文字生影片功能，也不表示 Reel 發佈時已有這些更新。

## 商用與授權

Google 官方 README 和根目錄 LICENSE 明示 Apache License 2.0，官方 google/gnm-v4 模型卡亦明示權重可供商業與研究用途，故貼文商用主張有官方依據；不是無條件放棄所有權利。重分發時須遵守適用條件，包括提供授權、保留相關版權聲明和 NOTICE（如有）、標示修改。第三方依賴、圖片、輸入素材、人物肖像與隱私權須各別確認；不構成法律意見。

## 相關資料及查核限制

- [原始 Facebook Reel](https://www.facebook.com/reel/2667184487080209)
- [Google GNM GitHub](https://github.com/google/GNM)、[官方授權](https://github.com/google/GNM/blob/main/LICENSE)、[GNM Head 文件](https://github.com/google/GNM/blob/main/gnm/shape/README_HEAD.md)
- [官方專案網站](https://google.github.io/GNM/)、[Google 官方 GNM v4 模型卡](https://huggingface.co/google/gnm-v4)
- [既有 Threads GNM 歸檔](../articles/2026-12-21-threads-google-gnm-head.html)

2026-12-26 查核官方文件、網站、模型卡與授權；未安裝或執行模型，未實測效果。
