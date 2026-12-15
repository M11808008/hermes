---
title: Threads｜NB3 Pixel Character Craft：像素角色與動畫精靈圖工作流
date: 2026-12-15
source: Threads / GitHub
author: eliolee0925 / cayden970207
type: tool
topics:
  - AI Agent
  - Threads
importance: medium
status: archived
original-url: https://www.threads.com/share/_mObzlr4B
canonical-url: https://www.threads.com/@eliolee0925/post/Dg9mkxLGLUR
links:
  - https://github.com/cayden970207/nb3-pixel-character-craft
  - https://github.com/cayden970207/nb3-pixel-character-craft/tree/3a37fe5c6fab144d0a0f09b746d99e3a8a242684
---

# 一句話摘要
NB3 Pixel Character Craft 是結合 Nano Banana 3 與骨架範本、像素萃取和鏡像組裝的開源像素角色精靈圖工作流；Dg9mkxLGLUR 貼文介紹其角色與動作素材。

# 貼文與官方專案
Elio Lee 分享 12 種角色風格模板、橫向／四方向俯視／八方向等距視角和 14 種 NPC 日常動作，並稱可用手動模式；這些是社群介紹，不是本人實測。

2026-12-15 查閱作者專案 README 和 SKILL.md，固定版本 3a37fe5c6fab144d0a0f09b746d99e3a8a242684：README 標示 V2，含 side2 橫向的 idle、walk、run、jump，iso8 與 topdown4 動作，12 個風格起始範本及 14 種日常動作骨架；工具包括萃取、穩定與組裝。自動生圖或人工網頁接力均屬作者描述，不等於離線或免費。模型呼叫次數、品質數據和遊戲引擎可用性均為作者主張，未獨立驗證。

# 官方示例圖
![專案作者的 side2 三角色步行拆解圖](../assets/source-images/2026-12-15-nb3-side2-trio.png)

圖源為上游固定版本 samples/side2/showcase_side2_trio.png，為作者的示例圖，不是 Threads 貼文截圖；圖中是像素角色，未見明顯個資。上游 LICENSE 將 samples/ 與 mannequins/ 標為 CC0；角色風格、輸入參考圖、模型輸出及第三方素材的權利須分別確認。

# 實務與風險
先用單角色、單方向試驗，人工逐格檢查邊緣、透明背景、肢體、方向與動作銜接，再測試目標引擎；自行評估生圖費用、平台條款及參考圖權利。Mode B 仍使用外部生圖服務，私有圖片或人物照片不應未經同意上傳。技能文件與程式均屬第三方指令和程式碼，使用前應自行審核、限制權限；本次只讀取公開文件，未安裝、執行專案或做安全稽核。

# 授權範圍與來源
LICENSE 將 tools/、viewer/ 及 Markdown 文件列為 MIT，mannequins/ 與 samples/ 列為 CC0；README 亦稱 starters 為 CC0，但 LICENSE 清單未明列 starters，使用前宜向作者確認。MIT 和 CC0 均非安全或品質保證。

- https://www.threads.com/share/_mObzlr4B
- https://www.threads.com/@eliolee0925/post/Dg9mkxLGLUR
- https://github.com/cayden970207/nb3-pixel-character-craft
- https://github.com/cayden970207/nb3-pixel-character-craft/blob/3a37fe5c6fab144d0a0f09b746d99e3a8a242684/LICENSE
