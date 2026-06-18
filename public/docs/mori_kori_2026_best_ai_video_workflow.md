# MORI KORI 森冰 2026 最新 AI 影片最高規格流程

更新：2026-06-13

目標：用目前最先進的 AI 影片工具，製作一支「茶包深度精品形象片」，讓效果接近高級品牌廣告，而不是一般模板短影音。

## 最新工具判斷

### 主力模型

1. Google Veo 3.1
   - 用途：最終高真實感鏡頭、光影、物理、4K/1080p 版本。
   - 適合：水、玻璃、冷凝、茶湯、自然光、產品廣告。
   - 特色：Google 官方文件標示 Veo 3.1 可生成高擬真影片，支援 720p/1080p/4K 與原生音訊。

2. Kling 3.0
   - 用途：Image-to-video、茶包入水、水泡、茶湯擴散、鏡頭連續性。
   - 適合：短片多鏡頭、原生音訊、細節運動。
   - 特色：Kling 官方標示 3.0 支援多模態指令、Native Audio、故事板與更高一致性。

3. Runway Gen-4 / Gen-4.5
   - 用途：產品 key frame 轉影片、保持風格一致、鏡頭運動。
   - 適合：精品形象片、商品廣告、風格穩定。
   - 特色：Runway 官方說 Gen-4 可用視覺參考加指令生成一致的風格、主體與場景。

4. CapCut
   - 用途：剪輯、字幕、音樂、平台輸出、封面、短版裁切。
   - 目前狀態：CapCut 網頁版可開，但需要 Google 驗證碼登入。

## 推薦最高規格工作流

### Phase 1：Key Frame 基準圖

已完成：

- `film01_keyframe_01_teabag_macro.png`
- `film01_keyframe_02_cold_water_diffusion.png`
- `film01_keyframe_03_finished_product_hero.png`
- `film01_storyboard_contact_sheet.png`
- `cover_01_title_bottom.png`
- `cover_02_title_top.png`
- `cover_03_clean_ad.png`
- `MK_FILM01_15s_preview.mp4`

這些素材作為 Runway / Kling / Veo 的 image-to-video 參考。

### Phase 2：高階 AI 影片生成

優先順序：

1. Kling 3.0 image-to-video
   - 先做茶包入水與茶湯擴散。
   - 原因：這段最吃水流、氣泡、茶包動態。

2. Runway Gen-4.5 image-to-video
   - 做茶包微距與成品 hero shot。
   - 原因：產品廣告感與鏡頭推拉較穩。

3. Veo 3.1
   - 做最終高質感版本或補鏡頭。
   - 原因：高擬真、原生音訊、光影最強，但通常需要額度/授權。

### Phase 3：剪輯與聲音

工具：

- CapCut：字幕、剪輯、封面、輸出 9:16
- ElevenLabs 或 CapCut TTS：旁白
- CapCut 音樂庫或授權 ambient track：背景音樂

### Phase 4：輸出版本

1. 15 秒社群版
2. 30 秒廣告版
3. 60 秒品牌完整版
4. 無字幕 clean version
5. 商品頁 hero version
6. Threads/IG/TikTok/Reels/Shorts 版本

## 最高規格生成設定

### Kling 3.0｜茶包入水鏡頭

Input：

`film01_keyframe_02_cold_water_diffusion.png`

Prompt：

Underwater cinematic macro shot of a Japanese sencha tea bag suspended in cold water inside a clear glass bottle. Tiny bubbles rise slowly, the tea bag gently moves downward, pale amber-green tea color begins diffusing softly into the water. Realistic water refraction, premium cold brew tea commercial, calm and elegant. Slow motion, luxury product advertising, natural physics, beautiful glass highlights.

Settings：

- Duration：5-8 seconds
- Aspect：9:16
- Quality：highest
- Camera：stable macro, very slow push-in
- Motion strength：low to medium
- Audio：water bubbles, subtle liquid ambience if supported

Negative：

No fantasy glow, no medicine, no dirty water, no tea leaves exploding, no cartoon, no fake text, no health claim, no plastic look.

### Runway Gen-4.5｜茶包微距鏡頭

Input：

`film01_keyframe_01_teabag_macro.png`

Prompt：

Slow cinematic macro push-in on a delicate Japanese sencha tea bag lying on a clean white surface. Fine paper fibers catch soft morning light. The tea leaves inside are subtly visible through the translucent paper. Minimal movement, premium beverage commercial, elegant, quiet, shallow depth of field, high-end Japanese minimalist style.

Settings：

- Duration：5 seconds
- Aspect：9:16
- Camera：slow push-in
- Motion：minimal
- Style：cinematic product commercial

Negative：

No cartoon, no medicine, no pills, no health claims, no text, no watermark, no deformed tea bag.

### Runway / Veo｜成品 Hero 鏡頭

Input：

`film01_keyframe_03_finished_product_hero.png`

Prompt：

Premium lifestyle product shot of a clear bottle of cold brew sencha tea on a modern Taiwan office desk in soft afternoon light. Condensation droplets sparkle gently, amber-green tea looks clear and refreshing, MORI KORI packaging sits behind the bottle as a refined brand object. Slow elegant camera pull-back, minimal movement, high-end beverage commercial, soft daylight, premium Japanese daily lifestyle.

Settings：

- Duration：5-8 seconds
- Aspect：9:16
- Camera：slow pull-back
- Motion：very subtle
- Output：1080p or 4K if available

Negative：

No unreadable text morphing, no messy desk, no bubble tea, no medical imagery, no cartoon, no deformed bottle.

## 旁白最高質感版本

60 秒版：

一包茶，在還沒遇見水以前，是安靜的。

它很輕，卻把一整杯下午的味道收在裡面。

不需要熱水，也不需要急著開始。

冷泡的味道，不是被逼出來的，是慢慢醒來的。

時間，是這杯茶的第二個原料。

MORI KORI 森冰。岡山冷泡煎茶包，讓一杯茶慢慢醒來。

15 秒版：

一包茶，在冷水裡慢慢醒來。

500ml 冷水，冰箱 4 小時。

MORI KORI 森冰。

## 目前阻塞

CapCut / Google 登入目前停在驗證碼頁：

- 帳號：`cia8885@gmail.com`
- Google 已寄送驗證碼
- 需要 Owner 輸入驗證碼並按下一步

在登入前，Codex 已可完成：

- 素材生成
- 分鏡板
- 封面圖
- 預覽 MP4
- prompt 與剪輯規格

登入後，Codex 可繼續：

- 開 CapCut 工作區
- 上傳素材
- 建立專案
- 排版字幕
- 加入音樂與旁白
- 匯出正式影片

## 品質標準

必須達到：

- 看起來像精品飲品廣告
- 茶包纖維清楚
- 水、玻璃、氣泡真實
- 茶湯顏色清透
- 沒有保健/療效暗示
- 字幕少而漂亮
- 品牌記憶點清楚

不接受：

- 像模板短影音
- 像手搖飲廣告
- 包裝亂碼太明顯
- 茶湯像咖啡或果汁
- 茶包變形
- 畫面過度 AI 科幻感
