# MORI KORI Film 01 AI 影片生成執行表

影片：`一包茶，慢慢醒來`  
版本：Film 01 第一支主影片  
更新：2026-06-12

## 已生成 Key Frames

1. `film01_keyframe_01_teabag_macro.png`  
   用途：開場茶包微距，建立精緻感。

2. `film01_keyframe_02_cold_water_diffusion.png`  
   用途：茶包入水、氣泡、茶湯擴散核心畫面。

3. `film01_keyframe_03_finished_product_hero.png`  
   用途：成品英雄畫面、片尾與廣告封面。

## 影片版本

### 15 秒社群版

結構：

| 時間 | 畫面 | 素材 | 動態 |
|---:|---|---|---|
| 0-3s | 茶包安靜躺著 | keyframe 01 | 慢慢推近，微距呼吸感 |
| 3-7s | 茶包進入冷水 | keyframe 02 | 輕微下沉、水泡上升、茶色擴散 |
| 7-11s | 冰箱 4 小時意象 | keyframe 02 延伸 | 茶色加深、冷光、微水珠 |
| 11-15s | 成品與品牌 | keyframe 03 | 慢慢推遠，留出 CTA |

字幕：

一包茶。  
放進冷水。  
冰箱 4 小時。  
茶葉慢慢醒來。  
MORI KORI 森冰。

旁白：

一包茶，在冷水裡慢慢醒來。

### 30 秒廣告版

結構：

| 時間 | 畫面 | 素材 | 動態 |
|---:|---|---|---|
| 0-5s | 茶包微距 | keyframe 01 | 慢推近，纖維細節 |
| 5-10s | 手拿茶包 | keyframe 01 延伸 | 手部進畫面，輕拿起 |
| 10-16s | 入水擴散 | keyframe 02 | 下沉、氣泡、茶色流動 |
| 16-22s | 冷泡時間 | keyframe 02 延伸 | 茶色由淡變深，冷凝水 |
| 22-27s | 辦公桌日常 | keyframe 03 | 成品放桌上，下午光 |
| 27-30s | 品牌 CTA | keyframe 03 | 包裝與水瓶定格 |

字幕：

一包茶，在冷水裡慢慢醒來。  
不用熱水，不用茶具。  
500ml 冷水，冰箱 4 小時。  
MORI KORI 森冰。

旁白：

一包茶，在冷水裡慢慢醒來。不需要熱水，也不需要茶具。五百毫升冷水，冰箱四小時。MORI KORI 森冰，岡山冷泡煎茶包。

### 60 秒完整版

結構：

| 時間 | 畫面 | 素材 | 動態 |
|---:|---|---|---|
| 0-6s | 乾燥茶包 | keyframe 01 | 微距，光線滑過茶包纖維 |
| 6-12s | 被拿起 | keyframe 01 延伸 | 手輕拿茶包，茶包微晃 |
| 12-20s | 進入冷水 | keyframe 02 | 茶包落入，氣泡上升 |
| 20-28s | 茶葉醒來 | keyframe 02 | 茶葉吸水，茶色擴散 |
| 28-36s | 冰箱時間 | keyframe 02 延伸 | 冷光、時間感、茶色加深 |
| 36-45s | 取出冷泡茶 | keyframe 03 延伸 | 水珠、瓶身、手拿出 |
| 45-53s | 日常落點 | keyframe 03 | 辦公桌安靜擺放 |
| 53-60s | 品牌結尾 | keyframe 03 | 包裝與瓶子 hero shot |

旁白：

一包茶，在還沒遇見水以前，是安靜的。  
它很輕，卻把一整杯下午的味道收在裡面。  
不需要熱水，也不需要急著開始。  
冷泡的味道，不是被逼出來的，是慢慢醒來的。  
時間，是這杯茶的第二個原料。  
MORI KORI 森冰。岡山冷泡煎茶包，讓一杯茶慢慢醒來。

## Runway / Kling Image-to-Video Prompt

### Shot 01：茶包微距

Input image：`film01_keyframe_01_teabag_macro.png`

Prompt：

Slow cinematic macro push-in on a delicate Japanese sencha tea bag lying on a clean white surface. The paper fibers catch soft morning light, the tea leaves inside are subtly visible. Minimal movement, premium beverage commercial, elegant, quiet, shallow depth of field, no text, no logo distortion.

Motion：

- camera slow push-in
- very slight light movement
- no object deformation

Negative：

No cartoon, no medicine, no pills, no health claims, no text, no watermark, no deformed tea bag.

### Shot 02：茶包入水

Input image：`film01_keyframe_02_cold_water_diffusion.png`

Prompt：

Underwater cinematic macro shot of a Japanese sencha tea bag suspended in cold water inside a clear glass bottle. Tiny bubbles rise slowly, the tea bag gently moves downward, pale amber-green tea color begins diffusing softly into the water. Realistic water refraction, premium cold brew tea commercial, calm and elegant.

Motion：

- tea bag gently sinks
- bubbles rise
- pale green diffusion expands slowly
- camera remains stable

Negative：

No fantasy glow, no medicine, no dirty water, no tea leaves exploding, no cartoon, no fake text.

### Shot 03：冷泡完成英雄畫面

Input image：`film01_keyframe_03_finished_product_hero.png`

Prompt：

Premium lifestyle product shot of a clear bottle of cold brew sencha tea on a modern Taiwan office desk in soft afternoon light. Condensation droplets sparkle gently, amber-green tea looks clear and refreshing, MORI KORI packaging sits behind the bottle as a refined brand object. Slow elegant camera pull-back, minimal movement, high-end beverage commercial.

Motion：

- slow pull-back
- slight condensation highlight movement
- subtle afternoon light shift
- keep packaging stable

Negative：

No unreadable text morphing, no messy desk, no bubble tea, no medical imagery, no cartoon, no deformed bottle.

## CapCut 剪輯設定

- Canvas：9:16
- FPS：24 或 30
- 字幕：繁體中文，白色或深綠，細字重
- 字幕位置：下方 20%，最多兩行
- Logo/品牌字卡：最後 2-3 秒
- 音樂：minimal piano + water texture
- 音效：水滴、冰箱門、輕微玻璃聲

## 封面圖設計

首選封面：

`film01_keyframe_03_finished_product_hero.png`

封面文字：

一包茶，慢慢醒來

副標：

岡山冷泡煎茶包

版面：

- 文字放左上或下方留白區
- 不遮住水瓶與茶湯
- Logo 放右下

## 美編輸出規格

輸出檔案：

- `MK_FILM01_15s_vertical.mp4`
- `MK_FILM01_30s_ad.mp4`
- `MK_FILM01_60s_full.mp4`
- `MK_FILM01_cover_01.png`
- `MK_FILM01_cover_02.png`
- `MK_FILM01_cover_03.png`

## 品質審核

通過條件：

- 第一眼知道是冷泡茶包
- 茶包與水感真實
- 畫面高級乾淨
- 無療效、保健、減肥暗示
- 字幕不擁擠
- 品牌結尾清楚

重做條件：

- 茶包變形或變成塑膠
- 水色像咖啡或果汁
- AI 手部變形明顯
- 包裝文字亂跳
- 畫面太像普通庫存素材
