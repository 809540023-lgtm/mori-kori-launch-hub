# MORI KORI 森冰：全自動化 AI Agent Mode

日期：2026-06-11  
決策：專案預設改為「全部使用 AI agent / SaaS / 代辦服務 / 供應商流程完成」。Owner 不負責日常操作，只負責付款、必要授權與最後風險承擔。

## 1. 新原則

舊模式：AI 產出，人工在寄樣、拍攝、帳號、合規時介入。  
新模式：AI agent 全面接管，人工只作為付款者與授權者。

Owner 只做：

- 付款
- 授權登入
- 驗證碼/OTP
- 信用卡或平台訂閱
- 必須由本人同意的法律/商業責任

Owner 不做：

- 拍影片
- 剪影片
- 寫文案
- 發想策略
- 找 KOC
- 做商品頁
- 整理報表
- 客服初回覆
- 追物流
- 整理合規文件
- 手動排程

## 2. 全自動化架構

```mermaid
flowchart TD
  Owner["Owner: 付款與授權"]
  Codex["Codex Chief Operator"]
  AutoCEO["Autonomous CEO Agent"]
  Tool["Tool & SaaS Agent"]
  Store["Shopify Agent"]
  Video["AI-H Video Agent"]
  Social["Social Publishing Agent"]
  Ads["Ads Agent"]
  CRM["LINE/CRM Agent"]
  KOC["KOC Outreach Agent"]
  Compliance["Compliance Tracking Agent"]
  Vendor["Vendor Ops Agent"]
  Data["Data Agent"]

  Owner --> Codex
  Codex --> AutoCEO
  AutoCEO --> Tool
  AutoCEO --> Store
  AutoCEO --> Video
  AutoCEO --> Social
  AutoCEO --> Ads
  AutoCEO --> CRM
  AutoCEO --> KOC
  AutoCEO --> Compliance
  AutoCEO --> Vendor
  AutoCEO --> Data
```

## 3. 取代人工的方式

| 原本人工工作 | 新自動化處理 |
|---|---|
| 拍攝商品影片 | AI-H Video Agent 用 Runway / Pika / Kling / CapCut 生成 |
| 拍商品圖 | Image Agent 生成概念圖；若需真實圖，由日本供應商拍攝上傳 |
| 寄樣給 KOC | Vendor Ops Agent 建寄樣清單，供應商/代寄服務處理 |
| 客服回覆 | LINE/CRM Agent + FAQ knowledge base 初回覆 |
| 合規追蹤 | Compliance Tracking Agent 建清單、追文件、提醒專家確認 |
| Shopify 上架 | Shopify Agent 貼文案、建商品、設定頁面 |
| 廣告投放 | Ads Agent 產素材、建測試矩陣、給預算建議 |
| 報表 | Data Agent 每日自動輸出戰報 |
| 社群排程 | Social Publishing Agent 使用 Buffer / Metricool / Later 排程 |
| KOC 名單 | KOC Outreach Agent 搜尋、評分、產私訊、追狀態 |

## 4. Owner 唯一付款點

你只需要付款或授權以下工具：

### P0 必買

- Shopify：商店與結帳
- LINE 官方帳號：名單與客服
- Canva Pro：圖文素材
- CapCut Pro：短影音剪輯
- Runway 或 Pika：AI-H 影片生成
- Meta Ads：小額廣告
- Google Workspace 或 Gmail：品牌信箱

### P1 建議

- n8n Cloud：自動化中樞
- PostHog Cloud：漏斗與回放
- Firecrawl API：競品/法規/資料抓取
- Metricool / Buffer：社群排程
- Klaviyo 或 Mautic：CRM/email

### P2 放大

- Chatwoot：客服系統
- Airtable：KOC/內容/訂單資料庫
- 物流代寄/3PL：日本端寄樣與出貨
- 食品/報關顧問：正式放大前確認

## 5. Agent 選型

### Codex Chief Operator

總控所有任務、文件、prompt、SOP、排程與決策建議。

### Autonomous CEO Agent

每天自動決定：

- 今天主題
- 哪些素材停
- 哪些素材加碼
- 哪些客服問題要更新 FAQ
- 哪些任務交給供應商/代辦

### Tool & SaaS Agent

負責：

- 建立工具堆疊
- 追蹤付款狀態
- 管理帳號 SOP
- 判斷何時升級付費方案

### Shopify Agent

負責：

- 商品頁
- FAQ
- SEO
- 組合包
- 折扣碼
- 運送說明
- 像素事件設定檢查

### AI-H Video Agent

負責所有影片：

- TikTok
- Reels
- Shorts
- Meta ads
- 商品頁影片
- LINE 圖文影片
- KOC 招募影片

輸出：

- 腳本
- 分鏡
- prompt
- AI 影片版本
- 字幕
- 封面
- CTA

### Social Publishing Agent

負責：

- Threads
- IG
- TikTok
- YouTube Shorts
- 小紅書
- Dcard/PTT 透明文草稿

注意：不自動假裝路人，不做違規灌水。

### Ads Agent

負責：

- Meta 廣告素材
- Google 搜尋廣告
- TikTok 廣告素材
- 每日預算建議
- CAC / CTR / CVR 判斷

需要 Owner 的唯一動作：

- 付款
- 廣告帳號授權
- 若平台要求，手動確認投放

### CRM Agent

負責：

- LINE welcome flow
- 未購買提醒
- 出貨通知
- 到貨回饋
- 第 21 天回購
- 客服初回覆

### KOC Outreach Agent

負責：

- 找 KOC
- 評分
- 產私訊
- 建寄樣清單
- 追發布狀態
- 整理回饋

不做：

- 假帳號
- 假心得
- 自動騷擾式私訊

### Compliance Tracking Agent

負責：

- 食品文件清單
- 禁用宣稱
- HS code 待確認
- 物流禁寄追蹤
- 供應商資料追蹤
- 顧問待辦清單

注意：正式法律/報關判斷仍要專家確認，但你只需要付款聘請專家。

### Vendor Ops Agent

負責：

- 日本供應商文件追蹤
- 包裝規格追蹤
- 出貨/寄樣資料
- 物流追蹤
- 異常件提醒

真正碰實體的人不是 Owner，而是：

- 日本供應商
- 代寄服務
- 物流商
- 食品顧問
- 報關顧問

## 6. 全自動化工作流

### 每日自動

| 時間 | Agent | 自動輸出 |
|---|---|---|
| 08:00 | Trend Agent | 今日台灣話題 |
| 09:00 | Social Agent | Threads / IG / TikTok 發文包 |
| 10:00 | AI-H Video Agent | 今日 3 支 AI 影片 |
| 11:00 | Shopify Agent | 商品頁/FAQ 優化 |
| 12:00 | Ads Agent | 廣告素材與預算建議 |
| 15:00 | KOC Agent | KOC 名單與私訊 |
| 18:00 | CRM Agent | 客服與 LINE flow 更新 |
| 21:00 | CEO Agent | 明日作戰命令 |

### 每週自動

- 週一：CEO Agent 產本週作戰計畫
- 週三：Data Agent 產漏斗報告
- 週五：Compliance Agent 產風險追蹤
- 週日：OPC Template Agent 更新 SOP

## 7. 不能完全省略的授權點

以下不是「人工工作」，而是平台與法律要求：

- 輸入 Email/密碼
- OTP/驗證碼
- 信用卡付款
- Google / Facebook / LINE 授權
- 廣告帳戶付款確認
- Shopify 訂閱付款
- 食品/報關顧問委任付款

設計原則：你只在這些畫面付款或授權，其他都由 agent 準備好。

## 8. 新的一句話

MORI KORI 森冰是一個全 AI agent 驅動的跨境商品公司測試：Owner 只付款與授權，AI agent 負責品牌、內容、影片、商品頁、客服、數據、合規追蹤與營運協調。

