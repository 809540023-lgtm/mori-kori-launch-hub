# MORI KORI 森冰 GitHub 高關注 AI 行銷/爬蟲工具雷達

日期：2026-06-11  
資料來源：GitHub Public API 即時查詢。Stars 為查詢當下約數，會持續變動。  
判斷原則：不只看 stars，也看是否能接進 MORI KORI 的 AI OPC 系統、是否合規、是否能真正提升台灣行銷效率。

## 1. 結論：我們應該採用的工具組合

### 立即採用

1. n8n  
   用途：所有 agent 工作流自動化核心。

2. Firecrawl / Crawl4AI  
   用途：競品頁、社群素材、法規頁、KOC 網站資料抓取與整理。

3. PostHog  
   用途：商品頁漏斗、事件追蹤、A/B test、回放與轉換分析。

4. Chatwoot  
   用途：客服入口，後續可接 LINE、Email、網站聊天。

5. Mautic  
   用途：中後期 email / lead scoring / 行銷自動化替代 Klaviyo。

6. short-video-factory  
   用途：評估作為短影音批量工廠，不直接依賴，但值得研究。

### 只參考，不先部署

- Scrapy：成熟，但需要工程配置；適合後期大規模爬取。
- Scrapling：新一代 adaptive scraping，適合工程型 agent，但第一階段可先觀察。
- changedetection.io：非常適合監控競品頁與法規頁變動，可列 P1。
- n8n workflow template repos：可參考，不直接盲裝。

### 黑名單/高風險

- TikTok bot 自動按讚/留言
- YouTube view generator
- 自動私訊轟炸
- 反偵測/繞平台限制工具
- 假帳號互動工具

理由：這些可能短期有數字，但會傷品牌、違反平台規則，也不適合食品品牌。

## 2. 高關注工具雷達表

| 類別 | Repo | Stars 約數 | 用途 | MORI KORI 判斷 |
|---|---:|---:|---|---|
| 自動化核心 | [n8n-io/n8n](https://github.com/n8n-io/n8n) | 192k | 工作流自動化、AI workflow、串 API | 必用，作為 OPC 中樞 |
| AI 爬蟲 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 131k | 搜尋、爬取、網頁轉 Markdown | 必用，最適合 agent 讀網頁 |
| AI 爬蟲 | [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | 68k | LLM-friendly crawler/scraper | 必用候選，適合 AI research agent |
| 爬蟲框架 | [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) | 63k | adaptive scraping | P1 技術評估 |
| 爬蟲框架 | [scrapy/scrapy](https://github.com/scrapy/scrapy) | 62k | Python 大規模爬蟲 | P2，大量資料時用 |
| n8n 範本 | [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows) | 55k | n8n workflow 範本庫 | 參考模板，不盲裝 |
| 分析追蹤 | [PostHog/posthog](https://github.com/PostHog/posthog) | 35k | product analytics、session replay、A/B test | 必用候選，取代只看 GA4 |
| 客服 CRM | [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) | 30k | 開源客服、網站聊天、多渠道客服 | P1，等有訂單後接 |
| 變動監控 | [dgtlmoon/changedetection.io](https://github.com/dgtlmoon/changedetection.io) | 26k+ | 監控網頁變動 | 很適合監控競品/法規 |
| 行銷自動化 | [mautic/mautic](https://github.com/mautic/mautic) | 9.8k | 開源 marketing automation | P1/P2，等名單量起來 |
| 瀏覽器自動化 | [go-rod/rod](https://github.com/go-rod/rod) | 7k | Chrome DevTools 自動化 | 工程備案 |
| 商品短影音 | [YILS-LIN/short-video-factory](https://github.com/YILS-LIN/short-video-factory) | 4k | AI 批量商品短影片 | 可研究，短影音 agent 候選 |
| AI 行銷技能 | [ericosiu/ai-marketing-skills](https://github.com/ericosiu/ai-marketing-skills) | 2.5k | growth、SEO、outbound、finance automation skills | 拿來設計 agent prompt |
| Outreach | [eracle/OpenOutreach](https://github.com/eracle/OpenOutreach) | 2k | AI outbound / lead finding | 只參考，不做違規自動私訊 |

## 3. 每個 Agent 怎麼用

### Taiwan Trend Agent

工具：

- Firecrawl
- Crawl4AI
- changedetection.io

任務：

- 抓競品商品頁
- 抓日系茶/冷泡茶/無糖飲料內容
- 監控法規頁、物流公告、平台規則變化
- 把網頁轉成 Markdown，再交給 Codex 摘要

不可做：

- 爬私人資料
- 爬需要登入的封閉社群
- 繞過網站限制

### Threads Growth Agent

工具：

- Firecrawl
- ericosiu/ai-marketing-skills 作為 prompt 參考
- n8n 做每日產出流程

任務：

- 每天產 6 則 Threads
- 分析哪些角度留言率高
- 將勝出角度送給短影音 agent

不可做：

- 自動按讚
- 自動留言
- 假帳號互推

### Short Video Factory Agent

工具：

- short-video-factory
- CapCut / OpusClip / Runway / Pika，付費工具仍是第一優先
- n8n 做腳本到素材清單流程

任務：

- 把一個商品拆成大量短影音
- 批量產 hook、字幕、畫面、CTA
- 建立 7 秒、15 秒、30 秒模板

### Data & Experiment Agent

工具：

- PostHog
- GA4
- GTM
- Shopify reports

任務：

- 看商品頁漏斗
- 看 session replay 找卡點
- 做 A/B test
- 判斷廣告素材是否停掉

第一階段事件：

- PageView
- ViewContent
- AddToCart
- InitiateCheckout
- Purchase
- LINE click
- KOC click

### Customer Support Agent

工具：

- Chatwoot
- LINE OA
- Gmail

任務：

- 統一客服入口
- 標籤化問題
- 產 FAQ
- 觸發人工處理異常訂單

### CRM Agent

工具：

- Mautic
- Klaviyo，付費優先
- Shopify Email
- n8n

任務：

- Welcome flow
- 未購買提醒
- 到貨後問卷
- 第 21 天回購
- 名單分群

## 4. MORI KORI 的推薦導入順序

### 第 0 階段：現在就用，不需要部署

Codex + GitHub 雷達 + 手動整理。

用途：

- 產策略
- 產文案
- 產 agent prompt
- 產 SOP

### 第 1 階段：帳號開好後

必接：

- Shopify
- GA4/GTM
- LINE OA
- Meta Pixel

暫不部署開源系統，避免早期維運過重。

### 第 2 階段：開始有流量

導入：

- PostHog Cloud
- n8n Cloud
- Firecrawl API 或 Crawl4AI

用途：

- 商品頁漏斗
- 競品監控
- KOC 名單整理
- 每日 agent 自動報告

### 第 3 階段：開始有訂單與客服

導入：

- Chatwoot
- Mautic 或 Klaviyo
- changedetection.io

用途：

- 客服資料化
- 回購自動化
- 競品/法規監控

## 5. 不採用的工具類型

以下工具即使 GitHub 有 stars，也不放入 MORI KORI：

- YouTube view generator
- TikTok like/comment bot
- Instagram follow/unfollow bot
- LinkedIn mass DM bot
- CAPTCHA bypass
- anti-detection browser 用於繞平台限制
- 私人資料抓取工具

原因：

- 食品品牌需要信任，不適合灰色成長
- 平台封鎖風險高
- 容易污染數據
- AI OPC 模型要可複製，不應建立在違規能力上

## 6. 立即可執行的工具任務

### 任務 A：競品監控

Agent：Taiwan Trend Agent  
工具：Firecrawl / changedetection.io  
監控：

- 台灣冷泡茶品牌
- 日本茶品牌
- 無糖飲料品牌
- Shopify 茶品牌
- Pinkoi 日系食品品牌

輸出：

- 每週競品價格表
- 熱門文案角度
- 商品頁結構
- 優惠活動

### 任務 B：KOC 探勘

Agent：Community Seeding Agent  
工具：Firecrawl / Google Search / 手動確認  
輸出：

- Threads/IG/TikTok KOC 候選
- 內容分類
- 合作切入角度
- 私訊草稿

### 任務 C：商品頁漏斗

Agent：Data Agent  
工具：PostHog  
輸出：

- 轉換漏斗
- 熱點與卡點
- session replay 摘要
- A/B test 建議

### 任務 D：客服知識庫

Agent：Customer Support Agent  
工具：Chatwoot  
輸出：

- 客服標籤
- FAQ 自動更新
- 人工升級清單

## 7. 這份雷達要怎麼用

短期不要急著部署全部。  
MORI KORI 第一階段要「快賣、快測、快學」，所以先用 SaaS 和 Codex 跑起來。

真正需要工程部署的工具，等以下條件成立再上：

- 每週 50 單以上
- 每天客服超過 10 則
- 每週 KOC 接觸超過 50 人
- 廣告每天超過 NT$1,500
- 商品頁每週超過 3,000 visits

到那時，n8n + PostHog + Firecrawl/Crawl4AI + Chatwoot 就是 MORI KORI AI OPC 的技術底盤。

