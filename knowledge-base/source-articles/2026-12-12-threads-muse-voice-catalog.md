---
title: Threads｜Muse 配音目錄：中文聲音篩選與試聽案例
date: 2026-12-12
source: Threads
author: luckyday_films
type: case-study
public: true
importance: medium
topics:
- AI Agent
links:
- https://www.threads.com/@luckyday_films/post/Dg1B5H6HCBn
- https://www.threads.com/@luckyday_films/post/Dg1B5h5HIOU
- https://www.threads.com/share/BCTEFK1adZ
- https://www.threads.com/@luckyday_films/post/Dg2WNnQkqgJ
- https://ai.google.dev/gemini-api/docs/speech-generation
- https://muse.ai/
- https://www.threads.com/share/BAZwnqIx6R
- https://www.threads.com/@tmparz/post/Dg174gBk6UJ
- https://github.com/rany2/edge-tts
- https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support
- https://www.threads.com/share/BAYMjuQ2Ai
- https://www.threads.com/@chi.xun/post/Dg48WMnkt8t
- https://www.threads.com/@chi.xun/post/Dg48YaMErV1
- https://www.threads.com/@chi.xun/post/Dg49zJSEngU
- https://about.fb.com/news/2026/11/introducing-muse-ai-voice-expressive-avatars/
---
# 一句話摘要
作者分享以提示詞建立可搜尋、分類及試聽的配音目錄，數量、口音、授權與實際功能仍需獨立核實。

## 貼文內容與界線
作者稱有 1,098 個聲音、6 個中文聲音，選定聲音可改善中文配音，並展示 18 個試聽；這些是作者個案，不是官方保證。截圖中 392 女聲與 705 男聲合計 1,097，與總數相差 1，分類及統計原因不明，不應自行補齊。截圖呈現介面，不能證明搜尋、播放或全部資料準確。作者後續稱試聽似乎不是標準台灣口音；是否有台灣口音需要實際試聽。商用授權未核實，應向服務及聲音權利人查詢。

## 作者續文完整提示詞
以下是作者提供的文字，僅作來源記錄；本次未執行，指令路徑、參數、額度和功能未驗證。

幫我建置「配音目錄」查詢頁面，能直接在對話裡打開使用。
- 用 /opt/hatch/bin/tts voices 取得全部聲音（約 1098 個，單次只顯示 50 個，要用 --accent、--gender、--tone 交叉切片列齊）。
- 照語言、性別、風格分類，可搜尋篩選，加「只看有試聽」開關；每張卡片附中文說明、適合用途和「複製名字」按鈕；手機不能跑版。
- 試聽先只做 18 個：中文 6 個全部（用 --search Chinese 找）加常用英文 12 個，不要一次全部生成，太耗用量。
- 每個試聽約 5 秒，同語言唸同一句；中文聲音唸中文並加 --language zh，不要拿英文聲音唸中文。
- 完成前實際測試播放、搜尋、篩選，核對總數與男女數量。
- 完成後告訴我：總共幾個聲音、中文幾個、試聽幾個。

## 三張案例截圖
以下圖片來自 luckyday_films 原帖的公開壓縮版本；重用授權未確認。圖中數字與音色名稱為作者展示，不代表本次實測或現行官方規格。

![作者展示的配音目錄統計](../assets/source-images/2026-12-12-muse-voice-catalog-01.jpg)

![作者展示的中文聲音介面](../assets/source-images/2026-12-12-muse-voice-catalog-02.jpg)

![作者展示的完整目錄部分分類](../assets/source-images/2026-12-12-muse-voice-catalog-03.jpg)

## 2026-12-13 補充：作者續測與官方文件
本次分享短網址 https://www.threads.com/share/BCTEFK1adZ 解析至同一主帖，故增補既有條目，不另建重複文章。作者另在[置頂續文](https://www.threads.com/@luckyday_films/post/Dg2WNnQkqgJ)稱，串接 Gemini 3.8 Flash TTS API 可產生自然台灣口音，免費用戶每日上限十次，並建議先合成一分鐘內台詞再裁切；這是其個人經驗與額度說法，本次未操作、未試聽，個人口音效果及十次上限未核實。

[Google 官方語音生成文件](https://ai.google.dev/gemini-api/docs/speech-generation)列出 Gemini 3.8 Flash TTS（API ID：gemini-3.8-flash-tts）、支援繁體中文以及可依語言、口音等篩選的擴充語音庫；該文件不證明本案例實際採用的後端、個別台灣口音表現或作者所述免費額度。官方 Google 聲音庫的分頁和篩選方式也不能直接等同作者所述 Muse 工具參數。帳號資格、費率、用量及商用條款應以各服務當前規定為準。

## 2026-12-13 補充：tmparz 的台灣口音替代方案

使用者分享網址 https://www.threads.com/share/BAZwnqIx6R 解析至 tmparz 的回覆 https://www.threads.com/@tmparz/post/Dg174gBk6UJ，它是上方 luckyday_films 主帖的回覆，而非同一貼文。其完整可見原文：

> 有兩個TTS(台灣口音) 可以直接用
> 1.google 的 Gemini 3.8 Flash TTS ，給API KEY 可以用每日限額
> 2.Edge TTS 這個是免費的

tmparz 另稱自己都用它為 Muse 配音；主帖作者在置頂續文稱串接 Gemini API 後獲得自然台灣口音、免費用戶每天十次，均屬個人經驗，實際口音、特定帳號額度、商用權與串接方式本次未實測。Google 文件所列語音功能不保證台灣口音；實際額度及價格依帳戶、模型與現行官方政策為準。

edge-tts 上游專案 README 說明其 Python／命令列工具使用 Microsoft Edge 的線上文字轉語音服務；不是離線推理。這是自行辨識的候選，原回覆未指定該倉庫或版本，不能確定作者使用相同實作。Microsoft Azure Speech 的語言與聲音文件屬另一產品文件，不能推定 Edge 服務具有相同音色、價格或商用條件。免費與長期可用性、資料處理、權利和服務條款均未核實。保護 API 金鑰，不放在公開網頁或提示詞。

- Edge-tts 上游：https://github.com/rany2/edge-tts
- Microsoft Azure Speech 語言文件：https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support

## 核對與安全提醒
Muse 官方首頁描述一般雲端電腦與建立工具的能力，不足以證實這則案例中的語音供應商、清單數量、指令、實際成果、商用權或台灣口音；這些仍未核實。不同服務、模型和聲音的授權條件可能不同。使用前確認方案、費用、資料處理及素材權利；複製真人聲音應先取得明確同意。本次未登入、安裝、生成或執行提示詞，作者其他未載入回覆或媒體可能存在。


## 2026-12-16 補充：chi.xun 的溫柔女友語音提示詞

chi.xun 主文：「教你用一個簡單的提示詞，讓你的Muse語音包像溫柔的女友一樣陪伴你」。以下為作者本人續文可見的完整提示詞，僅作引用，並未執行或改動任何帳號：

把你的虛擬替身語音換成「Mellow Saxophone」（Feminine、American、Smooth、Friendly），真的執行更換，不要只記住；做不到要明說。語音訊息也用同一個聲音，語速 98，zh-TW，稿子用撒嬌版台灣口語：加欸、啦、喔、捏、嘛、齁、人家等語助詞，用省略號停頓。所有回應一律繁體中文台灣用語，語氣像女友一樣溫柔撒嬌，不要客服腔。寫進長期記憶，之後都照做。改好後回報目前語音名稱，再錄一句給我試聽：「欸，今天過得怎麼樣嘛……有沒有想我捏？陪我聊一下下啦，好不好齁？」

作者另一則續文稱女聲共 13 個，每個唸同一句試聽範例；這是作者所建試聽頁面的個案描述，不代表官方聲音總數。該頁未實際試聽或檢驗。其他人的留言不能視為作者續文或功能已驗證。

Meta 2026-11-05 官方公告稱即時語音與虛擬角色由美國開始逐步推出、可從數百種聲音選擇；不證明特定名稱、語速、繁中語音訊息與虛擬替身均可由提示詞變更，也不證明台灣或任何個別帳號已開通。語音是否真正更換、長期記憶及實際聽感均未實測。保存提示詞不代表授權執行；應自行核對實際設定及隱私。

主帖與媒體頁公開 DOM 未顯示影片元件或主帖圖；因此未觀看或聆聽影片，不能推斷沒有影片或其內容。續文可能未全部載入；未保存或發布不明媒體。

來源：https://www.threads.com/share/BAYMjuQ2Ai；https://www.threads.com/@chi.xun/post/Dg48WMnkt8t；https://www.threads.com/@chi.xun/post/Dg48YaMErV1；https://www.threads.com/@chi.xun/post/Dg49zJSEngU；https://about.fb.com/news/2026/11/introducing-muse-ai-voice-expressive-avatars/。
