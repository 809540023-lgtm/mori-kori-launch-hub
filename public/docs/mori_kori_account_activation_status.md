# MORI KORI 森冰帳號啟動狀態

更新：2026-06-12

## Owner 主帳號

- Email：`cia8885@gmail.com`
- 登入策略：優先 Google 登入；Shopify 目前導向 Email 密碼註冊流程

## Shopify

狀態：已登入後台，第一個 Shopify 商品已保存。

已完成：

- Shopify 註冊頁已開啟
- Email 已填入：`cia8885@gmail.com`
- 已確認 Shopify 當前流程未顯示 Google 登入按鈕
- Owner 已完成 Shopify 密碼建立
- 店鋪已建立：`MORI KORI Taiwan`
- Shopify Admin：`https://admin.shopify.com/store/mori-kori-taiwan`
- 第一個商品已建立並保存：
  - Shopify Product URL：`https://admin.shopify.com/store/mori-kori-taiwan/products/10282595221825`
  - Title：`MORI KORI Okayama Cold Brew Sencha Tea Bags`
  - Price：`390`
  - Weight：`0.05 kg`
  - Description：英文安全版商品說明，避免療效宣稱
  - Product visibility/status：`非公開`
- 中文完整商品文案與 CSV 匯入檔仍保留於 `outputs/`
- Taiwan Market 已建立：
  - Shopify Market URL：`https://admin.shopify.com/store/mori-kori-taiwan/markets/99564454209`
  - Market name：`Taiwan`
  - Target：`台湾`
  - Currency：`新台湾ドル`，Shopify 顯示為動態 FX
  - Status：`有効`

等待 Owner：

- 若 Shopify 出現付款、OTP、owner 驗證或本人確認，由 Owner 在瀏覽器完成
- 後續正式上架前，需補中文商品名、中文商品頁、圖片、物流、金流與合規文件
- Shopify 目前提示 Taiwan 尚未設定配送料，因此台灣顧客暫時不能 checkout

Codex 下一步：

- 繼續設定商品分類、SEO、商品圖片與變體
- 匯入 `mori_kori_shopify_product_import.csv` 或手動建立同等商品頁
- 建立 LINE OA welcome flow、GA4/GTM 事件規劃、Meta/TikTok Pixel 設定路徑
- 規劃 Taiwan shipping rates：首版建議建立付費運送與高單價免運門檻，但正式數字需依日本直送物流成本確認

## Shopify 後續設定優先序

1. 商品頁補齊：中文標題、中文商品頁、SEO title、SEO description、handle、SKU、tags、product type。
2. 商品圖片：先用 `mori_kori_product_concept_v1.png` 作為概念圖；正式上架前換成實拍或合規包裝 mockup。
3. 變體：建立 `7 日體驗包`、`20 入標準包`、`20 入 x 2 補貨組`。
4. 商店設定：市場 Taiwan 已建立；下一步是運送政策、退換貨政策、隱私權政策。
5. 付款與方案：由 Owner 完成 Shopify 方案、金流與本人確認。

## 可匯入素材

- Shopify 商品 CSV：`outputs/mori_kori_shopify_product_import.csv`
- 商品頁完整文案：`outputs/mori_kori_shopify_launch_copy.md`
- 產品概念圖：`outputs/mori_kori_product_concept_v1.png`
- LINE 自動訊息：`outputs/mori_kori_line_oa_automation.md`
- 廣告素材矩陣：`outputs/mori_kori_ads_matrix.md`
- AI-H 影片流程：`outputs/mori_kori_ai_h_video_marketing_pipeline.md`
