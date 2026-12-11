# X｜單張 AI 雨巷照片變互動場景：three.js WebGPU 光影、雨霧技術筆記

## 摘要與來源

KANA｜東京AI映像（@KanaWorks_AI）於 2026-12-10 06:07:19 UTC 發布日文技術筆記，引用另一篇 50.2 秒作品；以 FxTwitter 公開第三方介面取得全文，並非直接讀取 X 官方 API。本文根據作者陳述整理，沒有原始碼、素材或可操作示範，亦未重現、量測或證實效果。引用貼文及其影片是另一作品，不等同本篇。

## 素材與光線分解

作者以 Gemini（Nano Banana 3）生成 2720×1530 雨巷，從初次生成的對話分支逐燈關閉，製作六張差分圖；同法生成法線圖及以公尺為單位的深度圖。原圖和單燈關閉圖轉線性色彩空間取差分，形成每盞燈的光層。phase_cross_correlation 的 upsample_factor=50 做亞像素對位；作者在此案例稱 OpenCV phaseCorrelate 對小位移高估約 1.7 倍，並稱每次編輯全圖變暗 3–5%，以未受該燈照射區的逐像素比例中位數校色，連通元件能量比過濾散點。這些數字是作者個案，非普遍模型規格。

## 合成公式與限制

P 為原圖、L 為各燈層、k 為亮度倍率：D = max(P + Σ min(k−1, 0)·L, 0)。關燈與減光在線性空間計算；僅增亮時以可逆 Reinhard（K=0.97）轉回 HDR 再加差分。作者稱 k 全為 1 時差 0/255，全關與離線無燈圖相差 ±1/255 以內；未獨立驗證。作者警告在 HDR 直接疊減會使重疊區過度扣光。單張生成的深度與法線不是經校準的真實測量；遮擋與重建誤差需要另行評估。

## 重打光、雨霧及相機

作者稱 three.js r181 WebGPURenderer + TSL、Vite 與 TypeScript 即時渲染，Python 使用 numpy、OpenCV、scikit-image 前處理。依深度反算 3D（35mm 等效、相機高 0.86m），用漫反射與 GGX（濕路粗糙度 0.09）及 18 步深度接觸陰影，路面加入縱向反射。雨分 8 層、快門 1/50 秒、雨絲長 11–19cm、焦距位置 6m；以 Henyey–Greenstein 相位函數表現背光，水窪波紋扭曲 UV；霧依距離增加並混合燈光暈。照片模式使用線性空間 shot noise（√訊號）及讀出雜訊、暗角和閾值 bloom；監視器模式 640×360、桶狀畸變、低飽和與掃描線。

## 燈具與影片製作

作者稱白熾燈調暗變紅、鈉燈約 3 秒從紅轉橙、螢光燈與招牌開啟時閃爍；遠方白色 LED 的發光體無法直接消除，改以消除光暈的圖加腳本壓暗發光體。以固定時間步長逐幀輸出 30fps、1080p 並用 ffmpeg 編碼；控制面板是真實 UI，只有游標行動依腳本，均屬作者自述。把貼文交給代理即可複製是作者期待，並非已驗證結果。

## 影片抽樣與權利

取得原帖 640×360 MP4，ffprobe 確認 39.7 秒；每 4 秒抽一格，抽樣看到燈光依序熄滅與恢復、光球重打光、雨霧、監視器風格和介面。抽格並非逐幀觀看；未核驗音訊內容或完整安全審查。未取得再公開影像、影片與音樂授權，故不公開複製，請看原帖；本機保留第三方 JSON、日文全文、影片及抽樣圖供查考。引用貼文的影片未檢視。

## 官方型號查核與執行界線

查核時 Anthropic 官方模型總覽列出 Claude Opus 5.5，API ID 為 claude-opus-5-5；Google Gemini API 官方文件列出 Nano Banana 3，模型 ID 為 gemini-nano-banana-3。名稱得到官方文件支持，不代表驗證作者實際用量或輸出。本次沒有安裝套件、執行貼文指令、生成影像、建立 WebGPU 專案或登入 X。

## 來源

- https://x.com/KanaWorks_AI/status/2130907191117062567
- https://x.com/KanaWorks_AI/status/2130677971526836716
- https://api.fxtwitter.com/status/2130907191117062567
- https://platform.claude.com/docs/en/models/overview
- https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3
- https://github.com/mrdoob/three.js/releases/tag/r181
