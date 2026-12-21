---
title: Muse AI Generator 圖像與影片提示詞庫：使用、授權與隱私
date: 2026-12-21
source: Muse AI Generator
author: Muse AI Generator
type: resource
topics: AI, 提示詞, 圖像生成, 影片生成
---

## 網站與實測範圍

[繁中使用者可使用簡中提示詞庫](https://www.museaigen.com/zh/gallery)：頁面標示 126 則、影片 115、圖片 11，分 9 專題，可見搜尋、類型、模型、專題及標籤篩選設計。未登入直接開啟茶卡鹽湖案例，頁面確實可見完整提示詞和複製按鈕；頁面載入完成後，搜尋「茶卡」顯示 1 筆；清空後選圖片顯示 11 筆，實際互動有效。未測複製按鈕剪貼簿、未登入、未生成、未付款。數量會變動。

網站頁尾自述是獨立工作室，與 Meta 及其模型無關；網站稱可提供 Meta 模型，並不等同 Meta 官方服務、授權關係已驗證或優惠已核實。此為第三方服務，實際模型來源與執行品質未獨立驗證。

## 定價和隱私

[價格頁](https://www.museaigen.com/zh/pricing)標示一次性積分包 $10/500、$30/1600、$50/3000、$100/6000，無訂閱、積分不過期、生成失敗自動退回；購買需登入。頁面摘要圖片 2 積分/次、影片 15 積分起；首頁另列 Image2 1 積分起、Video2 2 積分/秒，依模型解析度和長度不同；價格和退款為網站自述，未付款驗證。[隱私政策](https://www.museaigen.com/zh/privacy)表示提示詞、參考圖、成品、任務、IP 等可能被收集與保留，生成資料可能送第三方模型或基礎設施供應商處理；保留期不固定，可聯繫要求刪帳，但備份、法定資料及第三方副本不一定即刻刪除。勿上傳機密、敏感個資或未獲授權影像。未發現該政策對所有第三方是否訓練及確切刪除期限的明確全面保證。

## 開源與完整案例

[GitHub 原始庫](https://github.com/museaigen/awesome-muse-prompts)及 [JSON 資料](https://github.com/museaigen/awesome-muse-prompts/blob/main/data/prompts.json)標示 MIT；以下保留中文提示詞原文、網站案例及資料集所記原始來源，供查證和改寫，效果與跨模型相容性未實測。第三方原帖及示例影像的權利是否均由資料庫提供者取得，無法獨立確認；重用前應自行確認相關權利，尤其人物肖像、商標與圖片。案例圖請透過案例頁瀏覽；本頁不再散布第三方圖片。

### 茶卡盐湖FPV追拍红火车（video，16:9）

[網站案例](https://www.museaigen.com/zh/gallery/chaka-salt-lake-fpv-red-train-chase) · [資料集列出的原始來源](https://x.com/DenboLeahy39518/status/2133460939139891622)

```text
真实户外实拍质感，搭载专业电影级运动相机的FPV穿越机第一人称超广角长镜头跟拍视频，完整30秒一镜到底，带有自然的超广角镜头轻微桶形畸变、真实快门动态模糊与细腻的空气透视感，无CG与塑料渲染感。

【0-7秒：极低贴水起飞与速度感建立】镜头以距水面仅半米的极低高度紧贴着清澈通透的碧蓝色茶卡盐湖浅水面高速向前滑翔，清亮的浅碧蓝湖水如平展明镜般倒映着翻涌的白云与清透蓝天，浅水下方清晰可见细密泛白的天然结晶盐层与细小盐粒，画面底部的碧蓝水面因极速飞行产生强烈的向后动态模糊，无人机下洗气流在澄净水面上吹出一道清晰扩散的细密涟漪。

【7-14秒：丝滑左倾压弯切入并行追车】无人机在开阔碧蓝的水面上流畅地向左侧大角度微倾压弯，以极具视觉冲击力的贴水低仰角精准切入左侧笔直延伸向盐湖深处的古老深色窄轨水上铁轨，与铁轨保持近距离并行加速跟拍，半浸在清澈碧蓝浅水中的深褐色风化枕木与微带锈迹的钢轨在镜头边缘飞速向后掠过。

【14-21秒：贴近车身高速推进与细节特写】笔直的水上铁轨上，一列鲜红色的茶卡盐湖复古全景观光小火车正平稳疾驰，鲜艳沉稳的绯红色金属车身带有简洁清晰的白色横向条纹与真实细微漆面反光，宽大的深色全景车窗清晰倒映着移动的白云与碧蓝湖面；镜头顺着车身侧面高速向前推进并贴近掠过一节节疾驰的车厢，车轮高速碾过浅水铁轨在两侧激起细密晶莹的雪白水花，整列绯红色火车在澄净的碧蓝浅水中拉出清晰晃动的鲜红倒影，充满极致的冲刺感与生机活力。

【21-26秒：丝滑超越车头并压低仰拍迎面冲刺】无人机在加速超越鲜红车头的瞬间，极其流畅地向右前方微弧甩尾并略微侧倾，在车头斜前方保持低空贴水倒飞仰拍，清晰捕捉复古圆润的鲜红车头劈开浅水、顶着高原清风全速迎面冲刺的震撼画面，水花在车轮下方持续飞溅，笔直的水上铁轨向后方无尽延伸。

【26-30秒：大幅拉升与大气圆弧全景收尾】镜头随即停止倒飞，顺势沿着优美的大圆弧轨迹向高空大幅度丝滑拉升，视野骤然宏大敞开：整片无边无际、由浅碧蓝向深碧蓝自然过渡的清澈盐湖如巨幅镜面铺展在天地之间，笔直纤细的水上铁轨与疾驰的鲜红小火车化作碧蓝湖面上极具冲击力的一抹亮色；正前方远景中，巍峨连绵、山体陡峭且沟壑纵横的灰褐色青藏高原巨型雪山拔地而起，险峻岩壁残留着斑驳积雪，厚重翻涌的白色低空云海紧紧缠绕在山顶与山腰之间，厚云上方与缝隙间透出大片清透湛蓝的高原天空。

青海高原多云间晴的明亮真实自然散射光，通透天光把整片盐湖照得清澈碧蓝而不发灰，远山背阴岩壁与深色铁轨枕木暗部扎实深沉，鲜红水上小火车、洁白翻涌云海与澄净碧蓝盐湖形成极具电影大片质感的实拍撞色对比。

全程30秒保持高速贴水与高空拉升衔接如丝般顺滑稳定，节奏张弛有度、临场沉浸感拉满，4K超清实拍画质，自然纪实调色，60fps流畅帧率。
```

### 瑞士雪夜驾车第一人称（video，9:16）

[網站案例](https://www.museaigen.com/zh/gallery/swiss-snowy-night-drive-pov) · [資料集列出的原始來源](https://x.com/sandmrk/status/2132688464944795998)

```text
竖版9:16，31.4秒分四段生成后拼接，电影级实景，真实摄影质感，画面无文字无水印。主题：瑞士采尔马特雪夜行车第一人称。
第一段：挡风玻璃视角，车在雪夜村庄街道缓行，两侧木屋挂满圣诞灯串，雪松披雪，湿润路面反光，雪花落在玻璃上，雨刮偶尔扫过。
第二段：继续穿行村庄，暖黄窗光与彩灯交替掠过，远处教堂尖顶，路面车辙反光，镜头随车身轻微晃动。
第三段：硬切俯瞰全景，整个雪镇灯火铺在山谷里，雪山轮廓压在夜空下，镜头缓慢横移。
第四段：回到挡风玻璃视角，车驶出村庄，路灯在雪雾里晕成光团，结尾只剩雪夜与远山。
```

### 傍晚卧室日系CCD复古人像抓拍（image，3:4）

[網站案例](https://www.museaigen.com/zh/gallery/evening-bedroom-japanese-ccd-retro-portrait) · [資料集列出的原始來源](https://x.com/zuohao144/status/2132565940298764450/history)

```text
傍晚昏暗卧室，成年亚洲女性，韩系长相，冷调超白皮肤，V型鹅蛋脸，狭长狐狸眼，淡妆豆沙唇，黑长发半干微卷拨到背后，整张脸露出。穿浅色连体泳衣，侧身靠浅米色墙，一只手臂高举扶墙，头靠在手臂下，下巴微压，眼神慵懒看镜头。背景深灰布艺沙发，房间深处暗影。窗户暖黄余晖斜照，闪光灯正面补光，皮肤冷白不发黄。竖幅近景，2000年代日系CCD卡片机抓拍，闪光直打，彩色颗粒噪点，偏冷偏青，JPEG压缩感，真实毛孔质感，无磨皮。
```

## MIT 授權全文（資料集）

以下為來源專案 LICENSE；授權聲明不構成對第三方素材權利的獨立查證。

```text
MIT License

Copyright (c) 2026 Muse AI Generator (https://www.museaigen.com)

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
